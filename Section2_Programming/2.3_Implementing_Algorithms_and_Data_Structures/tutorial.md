# Unit 2.3 — Implementing Algorithms and Data Structures

**Syllabus refs:** 2.3.1–2.3.4
**Learning outcome:** Use programming language elements and constructs to implement sort/search
algorithms and stacks/queues/linked lists/BSTs; store and retrieve data from text files.

This unit is largely a direct application of Section 1 (design) combined with Unit 2.2 (Python
constructs). If you've completed Section 1's lab exercises, you've already implemented most of the
code referenced here — this unit's tutorial focuses on what's *new*: file I/O (2.3.4), and treating
the earlier code as production-quality (proper structure, naming, comments per Unit 2.1).

## 1. Sort and search implementations (2.3.1, 2.3.2)

See Section 1's Unit 1.2 lab exercises for full working implementations of insertion sort, bubble
sort, quicksort, merge sort, linear search, binary search. The exam expectation at this level is
that you can write these **from memory**, correctly, under time pressure — not just read and
understand them. Practice writing each one without notes until you can do so reliably.

## 2. Data structure implementations (2.3.3)

See Section 1's Unit 1.3 lab exercises for full stack, circular queue, linked list and BST
implementations. Exclusions carried over from Unit 1.3.6/1.3.5 apply here too: doubly-linked list,
circular linked list, and BST node editing/deletion are out of scope.

## 3. Serial and sequential text files (2.3.4)

**Serial file**: records stored in the order they were written (e.g. a simple append-only log) —
no particular ordering by key. **Sequential file**: records stored and processed in order of a key
field (e.g. sorted by student ID) — allows more efficient sequential processing but insertion may
require rewriting the file to maintain order.

```python
# Writing to a text file (serial — simple append)
with open("students.txt", "w") as f:
    f.write("S1001,Alex,78\n")
    f.write("S1002,Bella,85\n")
    f.write("S1003,Chris,62\n")

# Reading all records from a text file
with open("students.txt", "r") as f:
    for line in f:
        line = line.strip()               # remove trailing newline
        student_id, name, score = line.split(",")
        print(student_id, name, score)

# Appending a new record
with open("students.txt", "a") as f:
    f.write("S1004,Dana,91\n")
```

Reading/writing sequential (key-ordered) files typically means reading all records, inserting the
new one in the correct position, then rewriting the whole file:

```python
def insert_sequential(filename, new_record):
    """new_record is a tuple (student_id, name, score); file kept sorted by student_id."""
    records = []
    with open(filename, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            records.append((parts[0], parts[1], int(parts[2])))

    records.append(new_record)
    records.sort(key=lambda r: r[0])   # keep sorted by student_id — reuses Unit 1.2 sort concepts

    with open(filename, "w") as f:
        for r in records:
            f.write(f"{r[0]},{r[1]},{r[2]}\n")
```

`with open(...) as f:` is the standard Python idiom — it automatically closes the file even if an
error occurs partway through, which matters for exam-quality code (an unclosed file can lose
unwritten data).

## Common pitfalls

- Forgetting `.strip()` when reading lines — leaves a trailing `\n` in the last field, causing
  subtle bugs (e.g. comparisons failing).
- Opening a file in `"w"` mode when you meant `"a"` (append) — `"w"` overwrites/erases existing
  content.
- Not closing files (forgetting `with`, or forgetting `.close()` if not using `with`) — can lose
  data that was buffered but not yet flushed to disk.
- Re-implementing Section 1 algorithms from a half-remembered template rather than truly knowing
  them — this unit is where gaps from Section 1 become visible under exam conditions.
