# Multithreaded Text Conferencing System

A client-server text conferencing (chat) system written in C. A multithreaded server accepts many clients over TCP. Users register, log in, create or join named sessions, talk to everyone in their session, and send private messages to any online user. Client and server speak a small custom text protocol with ACK/NAK control packets.

Built as a two-person project with [rmns1](https://github.com/rmns1). I wrote the client (`client.c`) and my partner wrote most of the server (`server.c`).

## Features

- **Multithreaded server**: one detached POSIX thread per client connection, with the shared user and session tables protected by a mutex.
- **Sessions**: create, join and leave named conference sessions. A session disappears when its last member leaves.
- **Multicasting**: a message is relayed to every other member of the sender's session.
- **Private messaging**: `/pmessage` delivers to any online user, whether or not they share a session.
- **Registration**: accounts are saved to `users.txt` and loaded again when the server starts.
- **Custom protocol**: typed control packets with ACK/NAK replies for login, join, session creation, queries, registration and private messages.
- **Responsive client**: a dedicated receive thread prints incoming messages while the main thread reads the keyboard.

## Build

Requires Linux, `gcc` and `make` (the client includes Linux-specific headers).

```sh
make          # builds ./client and ./server
make clean    # removes the binaries and object files
```

## Run

Start the server on a port of your choice:

```sh
./server 5000
```

Start a client in another terminal. It takes no arguments and prompts for a login or registration command:

```sh
./client
```

The server address must be a dotted IPv4 address, so use `127.0.0.1` on the same machine.

## Client commands

| Command | What it does |
| --- | --- |
| `/register <client ID> <password> <server-IP> <server-port>` | Create an account. Log in with `/login` afterwards |
| `/login <client ID> <password> <server-IP> <server-port>` | Connect to the server and log in |
| `/createsession <session ID>` | Create a session and join it |
| `/joinsession <session ID>` | Join an existing session |
| `/leavesession` | Leave the current session |
| `/list` | Show online users and active sessions |
| `/pmessage <client ID> <text>` | Send a private message to an online user |
| `/logout` | Log out and return to the login prompt |
| `/quit` | Log out and exit the client |
| any other text | Sent as a message to everyone in your session |

## Example

Alice registers, logs in and creates a session:

```text
$ ./client
Welcome User to the Text Conferencing application
Login or Register by following the format (/login (/register) <client ID> <password> <server-IP> <server-port>): /register alice pw1 127.0.0.1 5000
SUCCESS: You have successfully registered into the system
Welcome User to the Text Conferencing application
Login or Register by following the format (/login (/register) <client ID> <password> <server-IP> <server-port>): /login alice pw1 127.0.0.1 5000
SUCCESS: Login was successful.

/createsession lab
SUCCESS: you have successfully created a session with ID lab
hello everyone
(pMessage) From User bob: hi from bob
/list
List of online users are: alice, bob,
 List of all active sessions are: lab,
```

Bob, already registered and logged in from a second terminal, joins and replies privately:

```text
/joinsession nosuch
ERROR: nosuch, Session ID not valid

/joinsession lab
SUCCESS: You have successfully joined the session with ID lab
From User alice: hello everyone
/pmessage alice hi from bob
```

## Protocol

Every packet is a single colon-separated text record:

```text
<type>:<size>:<source>:<data>
```

`type` is the numeric value of the `PacketType` enum in `utils.h`, `size` is the length of `data`, and `source` is the sender's client ID. For example, `/createsession lab` typed by alice is sent as `8:3:alice:lab`.

| Packet | Direction | Purpose |
| --- | --- | --- |
| `LOGIN` | client to server | Log in with client ID and password |
| `LO_ACK`, `LO_NAK` | server to client | Login accepted, or refused with a reason |
| `EXIT` | client to server | Log out |
| `JOIN` | client to server | Join a session |
| `JN_ACK`, `JN_NAK` | server to client | Join accepted, or refused with a reason |
| `LEAVE_SESS` | client to server | Leave the current session |
| `NEW_SESS` | client to server | Create a session |
| `NS_ACK` | server to client | Session created |
| `MESSAGE` | both | Session message, relayed to the other members |
| `QUERY` | client to server | Ask for online users and active sessions |
| `QU_ACK` | server to client | The list of users and sessions |
| `REGISTER` | client to server | Create an account |
| `REGISTER_ACK`, `REGISTER_NACK` | server to client | Account created, or the name is taken |
| `PRIVATE_MSG` | both | Private message, forwarded to the recipient |
| `PRIVATE_MSG_ACK`, `PRIVATE_MSG_NACK` | server to client | Delivered, or the recipient is unknown or offline |

## Design

**Server (`server.c`).** The main thread binds a TCP socket and loops on `accept`. Each accepted connection gets its own detached thread running `client_handler`, which parses a packet and dispatches on its type. Registered users and active sessions live in two fixed-size global tables guarded by a single mutex. Limits are set in `utils.h`: 100 users, 10 sessions and 10 clients per session, with a client in one session at a time.

**Client (`client.c`).** The main thread reads commands from the keyboard, builds packets and sends them. A second thread blocks on `recv` and prints whatever arrives, so incoming messages show up while the user is typing. For commands that expect a reply, the main thread waits on a semaphore that the receive thread posts when the matching ACK or NAK arrives, which keeps output in order.

**Shared code (`utils.c`, `utils.h`).** Packet types, the `message`, `client` and `session` structures, and the parser that splits a received record into its four fields.

| File | Contents |
| --- | --- |
| `server.c` | Accept loop, per-client handler thread, session and user management |
| `client.c` | Command parsing, packet construction, receive thread |
| `utils.c`, `utils.h` | Packet parser, shared types and limits |
| `makefile` | Builds `client` and `server` with `-Wall -Wextra -pthread` |

## Limitations and next steps

- Passwords are stored in plain text, and login only checks that the account exists and is not already active. Hashing and verifying passwords is the first thing to add.
- Each `recv` is treated as one packet. Length-prefixed framing would make the protocol robust to TCP splitting or merging records.
- A single global mutex and fixed-size tables keep the server simple but cap its scale.
