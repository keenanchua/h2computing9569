# Unit 4.1 — Fundamentals of Computer Networks

**Syllabus refs:** 4.1.1–4.1.6
**Learning outcome:** Understand computer network technology.

## 1. LAN, WAN, intranet, and the structure of the internet (4.1.1)

- **LAN (Local Area Network)**: a network confined to a small physical area (e.g. one building or
  campus), typically owned/managed by a single organisation.
- **WAN (Wide Area Network)**: a network spanning a large geographic area (e.g. connecting offices
  across different countries), often made up of multiple interconnected LANs.
- **Intranet**: a private network, using internet technologies (web browsers, HTTP), accessible only
  to an organisation's own members — not publicly accessible.
- **The internet**: a global WAN of interconnected networks, using a common set of protocols
  (notably TCP/IP) so that devices on entirely different networks worldwide can communicate.

## 2. IP addressing and DNS (4.1.2)

An **IP address** uniquely identifies a device on a network (e.g. `192.168.1.5` for IPv4). Since
humans find memorising IP addresses impractical, the **Domain Name System (DNS)** translates
human-readable domain names (e.g. `www.example.com`) into their corresponding IP addresses,
functioning conceptually like a phone book for the internet.

```
User types: www.example.com
   → DNS lookup → resolves to an IP address (e.g. 93.184.216.34)
   → browser connects to that IP address to request the actual web page
```

## 3. Communication protocols (4.1.3)

A protocol is an agreed set of rules governing how devices communicate — covering things like data
format, timing, error handling, and how a connection is established/terminated. Without shared
protocols, devices built by different manufacturers/vendors could not reliably exchange data.
Examples: HTTP (web pages), TCP/IP (routing and reliable delivery), FTP (file transfer).

## 4. Packet-switching (4.1.4)

Rather than sending data as one continuous stream over a dedicated connection, packet-switching
networks break data into small, independently-routed **packets**. Each packet is labelled with
addressing information and may travel a different physical path to reach the same destination,
where they are reassembled in the correct order. This makes efficient use of shared network
infrastructure and provides resilience — if one path fails, packets can be rerouted via another.

## 5. Client-server architecture (4.1.5)

A **client** (e.g. a web browser or mobile app) sends requests to a **server**, which processes the
request and returns a response. The server is typically a more powerful, centrally-managed machine
handling requests from many clients simultaneously; clients don't communicate directly with each
other. This underpins how the web application in Unit 4.2 works: your Python/Flask code is the
server; a user's browser is the client.

## 6. Socket programming (4.1.6)

A **socket** is an endpoint for network communication, identified by an IP address plus a port
number. The syllabus expects you to implement an **iterative server** (handles one client
connection fully before accepting the next) using Python's `socket` module, and to be able to write
a matching client given server code (or vice versa).

```python
# Iterative server (server.py)
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(("localhost", 5000))
server.listen(1)
print("Server listening on port 5000...")

while True:
    client_conn, client_address = server.accept()
    print(f"Connected to {client_address}")
    data = client_conn.recv(1024).decode()
    print(f"Received: {data}")
    client_conn.send(f"Echo: {data}".encode())
    client_conn.close()   # iterative: fully finishes this client before accepting the next
```

```python
# Client (client.py)
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("localhost", 5000))
client.send("Hello, server!".encode())
response = client.recv(1024).decode()
print(f"Server replied: {response}")
client.close()
```

Example application (as the syllabus mentions): a tic-tac-toe game, where the server tracks the
game state and each client sends a move (e.g. `"3,1"` for row 3, column 1), receiving back the
updated board state or a win/loss/draw message.

## Common pitfalls

- Confusing LAN and WAN scale (LAN = small/local; WAN = large/geographically distributed).
- Thinking DNS *is* the internet's addressing system — DNS translates names to IP addresses; IP
  addresses are the actual addressing system.
- Describing packet-switching as sending "the whole message at once" — the defining feature is
  breaking data into independently-routed packets.
- In socket programming, forgetting to `.encode()`/`.decode()` between strings and the bytes that
  sockets actually send/receive — a very common runtime error (`TypeError`) for students new to
  this.
- Forgetting an iterative server handles clients one at a time, sequentially — it will not accept
  a second client until it finishes with (closes the connection to) the first.
