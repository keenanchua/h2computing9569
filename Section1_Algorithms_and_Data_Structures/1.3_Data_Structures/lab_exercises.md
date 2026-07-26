# Unit 1.3 — Lab Exercises

---

### Exercise 1 (Guided) — Implement a stack in Python

Implement a stack using a Python list, with `push`, `pop`, and `peek` methods, and handle
underflow/overflow (assume a max size of 5).

<details><summary>Solution</summary>

```python
class Stack:
    def __init__(self, max_size=5):
        self.items = []
        self.max_size = max_size

    def push(self, item):
        if len(self.items) >= self.max_size:
            print("Stack overflow")
        else:
            self.items.append(item)

    def pop(self):
        if not self.items:
            print("Stack underflow")
            return None
        return self.items.pop()

    def peek(self):
        if not self.items:
            return None
        return self.items[-1]

s = Stack()
s.push(1); s.push(2); s.push(3)
print(s.pop())   # 3
print(s.peek())  # 2
```
</details>

---

### Exercise 2 — Implement a circular queue

Implement a circular queue of fixed size 5 with `enqueue`/`dequeue`, correctly detecting full vs
empty (use the "reserve one slot" convention: queue is full when `(rear+1) % size == front`).

<details><summary>Solution</summary>

```python
class CircularQueue:
    def __init__(self, size=5):
        self.size = size
        self.queue = [None] * size
        self.front = 0
        self.rear = 0  # points to last used slot; empty when front == rear

    def enqueue(self, item):
        if (self.rear + 1) % self.size == self.front:
            print("Queue full")
            return
        self.rear = (self.rear + 1) % self.size
        self.queue[self.rear] = item

    def dequeue(self):
        if self.front == self.rear:
            print("Queue empty")
            return None
        self.front = (self.front + 1) % self.size
        return self.queue[self.front]

q = CircularQueue()
for i in range(1, 5):
    q.enqueue(i)
print(q.dequeue())  # 1
q.enqueue(5)
q.enqueue(6)  # should report full (only 1 free slot after one dequeue, reserved slot convention)
```
</details>

---

### Exercise 3 — Implement a singly linked list

Implement a linked list class with `insert_at_head`, `insert_after(node, value)`, `delete(value)`
and `search(value)`.

<details><summary>Solution</summary>

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def insert_at_head(self, data):
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def insert_after(self, target_data, data):
        current = self.head
        while current and current.data != target_data:
            current = current.next
        if current is None:
            print("Target not found")
            return
        new_node = Node(data)
        new_node.next = current.next
        current.next = new_node

    def delete(self, data):
        current = self.head
        previous = None
        while current and current.data != data:
            previous = current
            current = current.next
        if current is None:
            print("Value not found")
            return
        if previous is None:
            self.head = current.next
        else:
            previous.next = current.next

    def search(self, data):
        current = self.head
        index = 0
        while current:
            if current.data == data:
                return index
            current = current.next
            index += 1
        return -1

    def display(self):
        vals = []
        current = self.head
        while current:
            vals.append(current.data)
            current = current.next
        print(vals)

ll = LinkedList()
ll.insert_at_head(3)
ll.insert_at_head(2)
ll.insert_at_head(1)
ll.display()          # [1, 2, 3]
ll.insert_after(2, 99)
ll.display()          # [1, 2, 99, 3]
ll.delete(99)
ll.display()          # [1, 2, 3]
print(ll.search(3))   # 2
```
</details>

---

### Exercise 4 — Build a BST and perform in-order traversal

Implement a binary search tree with `insert` and `in_order_traversal`. Insert
[8, 3, 10, 1, 6, 14, 4, 7] and confirm the in-order traversal is sorted ascending.

<details><summary>Solution</summary>

```python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

class BST:
    def __init__(self):
        self.root = None

    def insert(self, data):
        if self.root is None:
            self.root = TreeNode(data)
        else:
            self._insert(self.root, data)

    def _insert(self, node, data):
        if data < node.data:
            if node.left is None:
                node.left = TreeNode(data)
            else:
                self._insert(node.left, data)
        else:
            if node.right is None:
                node.right = TreeNode(data)
            else:
                self._insert(node.right, data)

    def in_order(self):
        result = []
        self._in_order(self.root, result)
        return result

    def _in_order(self, node, result):
        if node:
            self._in_order(node.left, result)
            result.append(node.data)
            self._in_order(node.right, result)

bst = BST()
for val in [8, 3, 10, 1, 6, 14, 4, 7]:
    bst.insert(val)
print(bst.in_order())  # [1, 3, 4, 6, 7, 8, 10, 14]
```
</details>

---

### Exercise 5 (Independent) — Pre-order and post-order by hand

Draw the BST built by inserting `[50, 30, 70, 20, 40, 60, 80]`, then write out the pre-order and
post-order traversal sequences by hand (no code — this checks conceptual understanding).

<details><summary>Solution</summary>

Tree structure:
```
              50
            /    \
          30      70
         /  \    /  \
       20   40  60   80
```
Pre-order (node, left, right): 50, 30, 20, 40, 70, 60, 80
Post-order (left, right, node): 20, 40, 30, 60, 80, 70, 50
(In-order, for comparison: 20, 30, 40, 50, 60, 70, 80 — sorted ascending)
</details>

---

### Exercise 6 (Independent, harder) — Stack-based expression check

Using a stack, write pseudocode (or Python) that checks whether a string of brackets `()[]{}` is
balanced (every opening bracket has a matching, correctly-nested closing bracket).

*(No solution provided — self-check exercise. Hint: push opening brackets; on a closing bracket,
pop and check it matches the expected type; string is balanced if the stack is empty at the end.)*
