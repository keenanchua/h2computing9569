# Unit 4.1 — Lab Exercises

Run the server script first in one terminal, then the client script in another (or use the
provided combined test scripts).

---

### Exercise 1 (Guided) — Build and run a basic echo server/client

Run the server and client code from the tutorial. Confirm the client receives the correct echoed
message. Then modify the server so it echoes the message in uppercase.

<details><summary>Solution</summary>

```python
# server.py — modified to uppercase the echo
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(("localhost", 5000))
server.listen(1)
print("Server listening on port 5000...")

while True:
    client_conn, client_address = server.accept()
    data = client_conn.recv(1024).decode()
    client_conn.send(f"Echo: {data.upper()}".encode())
    client_conn.close()
```
Test with the unmodified client from the tutorial — you should see the uppercase echo.
</details>

---

### Exercise 2 — Given server code, write matching client code

Given this server that expects a name and replies with a greeting, write the matching client:

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(("localhost", 5001))
server.listen(1)

client_conn, client_address = server.accept()
name = client_conn.recv(1024).decode()
client_conn.send(f"Hello, {name}! Welcome.".encode())
client_conn.close()
```

<details><summary>Solution</summary>

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("localhost", 5001))
client.send("Alex".encode())
response = client.recv(1024).decode()
print(response)   # "Hello, Alex! Welcome."
client.close()
```
</details>

---

### Exercise 3 — Given client code, write matching server code

Given this client that sends two numbers separated by a comma expecting their sum back, write the
matching iterative server:

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("localhost", 5002))
client.send("7,3".encode())
result = client.recv(1024).decode()
print(f"Sum: {result}")
client.close()
```

<details><summary>Solution</summary>

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(("localhost", 5002))
server.listen(1)

while True:
    client_conn, client_address = server.accept()
    data = client_conn.recv(1024).decode()
    num1, num2 = data.split(",")
    total = int(num1) + int(num2)
    client_conn.send(str(total).encode())
    client_conn.close()
```
Test: client sends "7,3" → server replies "10".
</details>

---

### Exercise 4 (Independent) — Tic-tac-toe move protocol (design only)

Design (in pseudocode or as a written protocol description, not full code) a simple message format
for a two-client tic-tac-toe game via a server: how a client sends a move, how the server
represents/responds with the board state, and how a win/draw is communicated. You do not need to
implement the full game logic — focus on the protocol design.

*(No solution provided — self-check design exercise. Consider: how do you distinguish player 1 from
player 2's messages? What happens if a move is sent to an already-occupied cell?)*

---

### Exercise 5 (Independent, harder) — DNS/IP conceptual trace

Without writing code, trace step by step what happens between a user typing `www.example.com` into
a browser and the web page appearing, referencing DNS, IP addressing, client-server architecture,
and packet-switching, all in one connected explanation.

*(No solution provided — self-check exercise connecting all of Unit 4.1's concepts into a single
narrative, good extended-response practice.)*
