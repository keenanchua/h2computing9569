# Unit 1.3 — Teaching Notes

## Suggested pacing (~6 periods of 1hr)

1. **Period 1:** Static vs dynamic memory (short conceptual intro) + stack (concept, push/pop,
   real-world analogy: stack of plates, undo button, browser back button).
2. **Period 2:** Linear queue → its limitation → circular queue as the fix. Use a physical analogy
   (people in a circular buffet line) to make the modulo wraparound intuitive.
3. **Period 3:** Free space list (brief) + linked list concept and insert-at-head.
4. **Period 4:** Linked list insert-after, delete, search — implement in Python.
5. **Period 5:** Binary tree / BST concept, insertion.
6. **Period 6:** Tree traversals (pre/in/post-order), with heavy emphasis on the in-order = sorted
   property. Consolidation + timed self-assessment.

## Common student misconceptions

- **Circular queue full/empty ambiguity.** When `front == rear`, students often can't tell if the
  queue is empty or completely full (both conditions can look the same without care). Teach the
  "reserve one slot" convention explicitly as one clean way to disambiguate, and mention that some
  implementations instead use a separate counter — as long as students are consistent and can
  justify their chosen convention, that's fine.
- **Pointer reassignment order in linked lists.** The single most common bug: setting
  `current.next = newNode` *before* `newNode.next = current.next`, which overwrites the link to the
  rest of the list before it's copied. Drill this order explicitly with a diagram.
- **Confusing binary tree with binary search tree.** Students sometimes think any tree with two
  children per node is automatically "searchable" like a BST. Stress the ordering property
  (left < node < right) as what specifically enables efficient search.
- **Traversal order names.** "Pre/in/post" refer to *when the node itself is visited relative to its
  children* — not the direction of traversal. A simple mnemonic: pre = node comes before children in
  the output; post = node comes after; in = node is sandwiched in between.

## Board-work tips

- For circular queues, physically draw the array as a circle (not a line) once, to permanently fix
  the "wraparound" intuition — a linear drawing reinforces the very misconception you're trying to
  remove.
- For linked lists, always draw boxes-and-arrows on the board before writing any code; have
  students narrate pointer changes step-by-step ("now node A's arrow points to node C instead of
  node B") before translating to `current.next = ...` syntax.
- For BSTs, build the tree "live" on the board by inserting values one at a time called out by
  students — this reinforces that insertion order determines tree shape.

## Assessment/delivery notes

- This unit connects directly to Unit 2.3 (implementing these structures in Python) and Unit
  2.2.7 (stacks in recursion) — remind students the stack they learn here is the same concept
  underlying how recursive function calls are tracked.
- Exam questions on this unit frequently combine "explain the concept" (AO1) with "trace/complete
  an operation" (AO2/AO3) in the same multi-part question — structure practice questions the same
  way rather than testing concept and application separately.
