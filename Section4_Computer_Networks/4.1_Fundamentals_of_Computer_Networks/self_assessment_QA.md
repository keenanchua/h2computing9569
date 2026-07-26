# Unit 4.1 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Distinguish between a LAN and a WAN.

<details><summary>Answer</summary>

A LAN (Local Area Network) covers a small physical area such as a single building or campus, and is
typically owned/managed by one organisation. (1 mark) A WAN (Wide Area Network) covers a much
larger geographic area, often connecting multiple LANs across different sites, cities, or countries.
(1 mark)
</details>

---

**Q2 (AO1, 3 marks).** Explain the role of DNS in the process of accessing a website, and explain
why it is needed.

<details><summary>Answer</summary>

DNS (Domain Name System) translates human-readable domain names (e.g. www.example.com) into the
numerical IP addresses that computers actually use to locate and connect to servers. (1.5 marks) It
is needed because domain names are far easier for humans to remember and use than IP addresses,
while computers/network infrastructure require the actual IP address to route traffic correctly —
DNS bridges this gap. (1.5 marks)
</details>

---

**Q3 (AO1, 3 marks).** Explain how packet-switching works and state one advantage it has over
sending data as a single continuous stream over one dedicated path.

<details><summary>Answer</summary>

In packet-switching, data is broken into smaller units called packets, each labelled with
addressing information, and each packet may be routed independently across the network,
potentially via different paths, before being reassembled in the correct order at the destination.
(2 marks) Advantage: network resources are shared efficiently among many users/data streams rather
than being dedicated exclusively to one connection, and the network is more resilient — if one path
fails, packets can be rerouted via alternative paths. (1 mark)
</details>

---

**Q4 (AO2, 4 marks).** Given the following iterative server, write the matching client code that
sends the string `"ping"` and prints the server's response.

```python
import socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(("localhost", 6000))
server.listen(1)
conn, addr = server.accept()
msg = conn.recv(1024).decode()
conn.send(f"Received: {msg}".encode())
conn.close()
```

<details><summary>Answer</summary>

```python
import socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("localhost", 6000))
client.send("ping".encode())
response = client.recv(1024).decode()
print(response)   # "Received: ping"
client.close()
```
Mark scheme: 1 mark for correct socket creation, 1 mark for correct `connect()` call matching the
server's address/port, 1 mark for correctly encoding the sent message, 1 mark for correctly
decoding and printing the received response.
</details>

---

**Q5 (AO2/AO3, 6 marks — extended).** Explain client-server architecture using a web browsing
example, and explain why an "iterative" server (as opposed to one that could serve multiple clients
simultaneously) might cause a delay for a second user if the first user's request takes a long time
to process.

<details><summary>Answer</summary>

In client-server architecture, a client (e.g. a web browser) sends a request to a server, which
processes that request and returns a response; the server is typically a centrally-managed machine
that can handle requests from many different clients, but clients do not communicate directly with
each other — all interaction is mediated through the server. (3 marks: 1 for correct client role, 1
for correct server role, 1 for the "no direct client-client communication" point)

An iterative server processes one client connection completely — accepting the connection,
handling the request, sending the response, and closing the connection — before accepting the next
client's connection. (1.5 marks) This means if the first client's request takes a long time to
process, the server cannot even begin accepting or handling a second client's connection during
that time, so the second user experiences a delay waiting for the first to finish, purely due to
the server's sequential, one-at-a-time handling model rather than any issue with their own request.
(1.5 marks)
</details>
