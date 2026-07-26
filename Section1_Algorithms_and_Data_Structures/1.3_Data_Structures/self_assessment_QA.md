# Unit 1.3 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers (see `00_Section_Overview.md`). Suggested timing:
~1.5 minutes per mark.

---

**Q1 (AO1, 2 marks).** Explain the difference between static and dynamic memory allocation, giving
one example structure for each.

<details><summary>Answer</summary>

Static allocation reserves a fixed amount of memory at the time a structure is declared/compiled,
and this size cannot change (example: a fixed-size array). Dynamic allocation reserves memory at
run time as needed, and can grow or shrink (example: a linked list, where each new node is
allocated when needed). (1 mark for correct distinction, 1 mark for two correct/valid examples)
</details>

---

**Q2 (AO2, 4 marks).** A linear queue of size 5 has `front = 2` and `rear = 4`, with elements
already dequeued from indices 0 and 1. Explain why this queue would report "full" even though there
is unused space, and explain how a circular queue solves this problem.

<details><summary>Answer</summary>

In a linear queue, `rear` only ever moves forward toward the end of the array as items are added,
and never wraps back to reuse space freed at the front by dequeues. (1 mark) So once `rear` reaches
the last index (4, the highest valid index for size 5), the queue reports full even though indices
0 and 1 are free from earlier dequeues — the space is wasted. (1 mark) A circular queue solves this
by treating the array as logically circular: after incrementing `rear` (or `front`), it wraps
around using modulo arithmetic (`(rear + 1) MOD size`), so freed space at the front can be reused by
new insertions. (2 marks)
</details>

---

**Q3 (AO2, 5 marks).** Given the linked list `1 → 2 → 4 → 5` (head pointing to 1), write pseudocode
to insert the value 3 so the list becomes `1 → 2 → 3 → 4 → 5`.

<details><summary>Answer</summary>

```
PROCEDURE InsertAfterValue(list, targetValue, newValue)
  current ← list.head
  WHILE current <> NULL AND current.data <> targetValue
    current ← current.next
  ENDWHILE
  IF current = NULL THEN
    OUTPUT "Target not found"
  ELSE
    newNode ← CreateNode(newValue)
    newNode.next ← current.next
    current.next ← newNode
  ENDIF
ENDPROCEDURE

CALL InsertAfterValue(list, 2, 3)
```
Mark scheme: 2 marks for correctly traversing to find the target node (2), 2 marks for correct
pointer reassignment order (new node's next set BEFORE current's next is overwritten — reversing
this order would lose the rest of the list), 1 mark for handling the not-found case.
</details>

---

**Q4 (AO1, 3 marks).** State the order in which nodes are visited for pre-order, in-order and
post-order traversal, and state which one produces ascending sorted output for a binary search
tree.

<details><summary>Answer</summary>

Pre-order: node, then left subtree, then right subtree.
In-order: left subtree, then node, then right subtree.
Post-order: left subtree, then right subtree, then node.
In-order traversal produces ascending sorted output for a BST. (1 mark per correct order
description, all bundled as up to 3 marks; the "in-order = sorted" fact is essential — a question
may ask this alone for 1 mark)
</details>

---

**Q5 (AO3, 6 marks — extended).** A BST is built by inserting the following values in this order:
`40, 20, 60, 10, 30, 50, 70`.

(a) Draw the resulting tree structure (describe it in words: root, left child, right child, etc.,
since this is a text-based answer).
(b) Give the pre-order traversal sequence.
(c) Explain, with reference to this tree, why searching for the value 30 requires visiting 3 nodes,
and state the algorithm's time complexity for search in terms of tree height.

<details><summary>Answer</summary>

(a) Root = 40. 40's left child = 20, right child = 60. 20's left child = 10, right child = 30. 60's
left child = 50, right child = 70. (2 marks for correct structure)

(b) Pre-order: 40, 20, 10, 30, 60, 50, 70 (2 marks)

(c) Searching for 30: start at root 40 — 30 < 40, go left to 20 — 30 > 20, go right to 30 — found.
That's 3 node visits (40, 20, 30), matching the depth of node 30 in the tree. (1 mark) In general,
BST search visits at most h+1 nodes where h is the height of the tree, giving O(log n) time
complexity for a balanced tree (since height ≈ log₂n), but O(n) in the worst case for a skewed/
degenerate tree where height approaches n. (1 mark)
</details>

---

**Q6 (AO1, 3 marks).** Explain the purpose of a "free space list" in the context of dynamically
allocated data structures such as linked lists.

<details><summary>Answer</summary>

When a node is deleted from a dynamic structure, its memory is not always immediately returned to
the general memory pool; instead, it can be added to a free space list — a record of currently
unused memory locations available for reuse. (1 mark) When a new node needs to be created, the
system can first check the free space list and reuse a freed location instead of requesting brand
new memory. (1 mark) This makes memory management more efficient, reducing fragmentation and the
overhead of repeatedly requesting/releasing memory from the underlying system. (1 mark)
</details>
