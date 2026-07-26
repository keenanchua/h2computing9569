# Unit 1.3 — Data Structures

**Syllabus refs:** 1.3.1–1.3.7
**Learning outcome:** Understand concept and write algorithms for stack, queue (linear and
circular), linear linked list and binary tree (including binary search tree).

## 1. Static vs dynamic memory allocation (1.3.1, 1.3.2)

- **Static allocation**: memory size is fixed at compile time / when the structure is declared
  (e.g. a fixed-size array). Simple and fast, but wastes space if under-used, and can't grow if
  more space is needed.
- **Dynamic allocation**: memory is allocated/released at run time as needed (e.g. via linked
  nodes). More flexible — grows and shrinks with actual data — but has overhead (each node needs
  extra memory for pointers/references) and access isn't always as fast as direct array indexing.

This distinction underlies why linked lists (dynamic) are often preferred over arrays when the
number of elements is unpredictable, while arrays (static) are preferred when fast random access is
needed and the size is known.

## 2. Stack (1.3.3)

LIFO (Last In, First Out). Two core operations: `PUSH` (add to top) and `POP` (remove from top).
Real-world uses: undo functionality, function call stacks (see Unit 2.2.7), expression evaluation.

```
PROCEDURE Push(stack, item)
  IF stack is full THEN
    OUTPUT "Stack overflow"
  ELSE
    top ← top + 1
    stack[top] ← item
  ENDIF
ENDPROCEDURE

PROCEDURE Pop(stack)
  IF top < 0 THEN
    OUTPUT "Stack underflow"
  ELSE
    item ← stack[top]
    top ← top - 1
    RETURN item
  ENDIF
ENDPROCEDURE
```

## 3. Queue — linear and circular (1.3.3)

FIFO (First In, First Out). `ENQUEUE` (add to rear), `DEQUEUE` (remove from front).

**Linear queue problem:** once `rear` reaches the end of the array, the queue reports "full" even
if there's free space at the front (from earlier dequeues) — wasted space.

**Circular queue fix:** wrap `rear` and `front` around using modulo arithmetic, reusing freed space
at the start of the array.

```
PROCEDURE Enqueue(queue, item, size)
  IF (rear + 1) MOD size = front THEN
    OUTPUT "Queue full"
  ELSE
    rear ← (rear + 1) MOD size
    queue[rear] ← item
  ENDIF
ENDPROCEDURE

PROCEDURE Dequeue(queue, size)
  IF front = rear THEN
    OUTPUT "Queue empty"
  ELSE
    front ← (front + 1) MOD size
    RETURN queue[front]
  ENDIF
ENDPROCEDURE
```
(Convention varies: some implementations reserve one empty slot to distinguish full from empty —
be consistent and state your convention if asked to design one from scratch.)

## 4. Free space list (1.3.4)

When nodes are deleted from a dynamic structure, their memory can be tracked in a "free space
list" (itself a linked list, or a separate array of available slots) so it can be reused for future
insertions instead of requesting new memory each time. This is a conceptual bridge to how real
memory managers/garbage collectors work.

## 5. Linear linked list (1.3.5)

Each node holds data plus a pointer/reference to the next node. A `head` pointer marks the start;
the last node's pointer is null/empty.

- **Insert** (e.g. at head): new node's pointer ← current head; head ← new node.
- **Insert after a given node**: new node's pointer ← given node's pointer; given node's pointer ←
  new node.
- **Delete**: change the previous node's pointer to skip over the node being removed (bypass it);
  its memory can go to the free space list.
- **Search**: traverse from head, following pointers, comparing each node's data until found or end
  reached — O(n), unlike array indexing.

*(Excluded from this syllabus: doubly-linked list, circular linked list.)*

## 6. Binary tree / binary search tree (1.3.6, 1.3.7)

A binary tree: each node has at most two children (left, right). A **binary search tree (BST)**
adds the ordering property: for every node, all values in its left subtree are smaller, and all
values in its right subtree are larger.

- **Insert**: starting at root, compare the new value to the current node; go left if smaller, right
  if larger; repeat until reaching an empty spot, then attach the new node there.
- **Search**: same comparison logic — go left/right based on comparison, until found or reaching an
  empty spot (not found). O(log n) average, O(n) worst case (a "degenerate"/skewed tree).

*(Excluded: editing/deleting nodes from a BST — you are only expected to create/insert and
search.)*

### Tree traversals (1.3.7)

- **Pre-order**: visit node → traverse left → traverse right
- **In-order**: traverse left → visit node → traverse right
- **Post-order**: traverse left → traverse right → visit node

Key exam point: **in-order traversal of a BST visits nodes in ascending sorted order** — this is
the specific application the syllabus calls out (1.3.7). Example: BST built from inserting
[5, 3, 8, 1, 4, 7, 9] in-order gives 1, 3, 4, 5, 7, 8, 9.

## Common pitfalls

- Confusing linear queue's "full" condition with circular queue's modulo-based condition.
- Attempting to delete/edit BST nodes (explicitly excluded from this syllabus — know insert/search
  only).
- Mixing up pre-order and post-order (remember: "pre" = node comes first; "post" = node comes
  last; "in" = node comes in the middle, between left and right).
- Forgetting that linked list search/insert-in-middle requires traversal from the head — you can't
  jump directly to an index like an array.
