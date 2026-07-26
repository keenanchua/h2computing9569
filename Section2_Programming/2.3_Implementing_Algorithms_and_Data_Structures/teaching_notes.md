# Unit 2.3 — Teaching Notes

## Suggested pacing (~5 periods of 1hr)

1. **Period 1:** Recap — have students re-implement one sort and one search algorithm from memory,
   timed, to diagnose gaps from Section 1 before proceeding.
2. **Period 2:** Same recap for data structures (stack, queue, linked list, BST) — timed
   from-memory implementation.
3. **Period 3:** File I/O — reading/writing/appending, `with` statement, common mode mistakes.
4. **Period 4:** Serial vs sequential files, combining file I/O with sorting (Exercise 1).
5. **Period 5:** Combining data structures with file I/O (Exercises 3–5); consolidation.

## Common student misconceptions

- **Treating this unit as "new content."** It's mostly integration of Units 1.2/1.3/2.2 — frame it
  explicitly that way so students don't feel they're learning sort/search/data structures a second
  time; they're applying prior knowledge under file-I/O and Python-syntax constraints.
- **File mode confusion (`"w"` vs `"a"`).** A very common and destructive mistake — losing data by
  overwriting a file meant to be appended to. Have students deliberately trigger this once in a
  disposable test file so the consequence is memorable.
- **Forgetting `.strip()`** when reading lines, leading to trailing whitespace/newline bugs that are
  hard to spot (e.g. `"S1003\n" != "S1003"` failing a comparison silently).
- **Type conversion after reading from file.** Everything read from a text file is a string;
  students forget to convert scores/IDs back to `int` before doing numeric comparisons or
  arithmetic.

## Board-work tips

- Live-demo the difference between `"w"` and `"a"` mode by running the same append code twice with
  each mode, and showing the resulting file contents both times — a visible before/after is far more
  convincing than an explanation alone.
- When integrating a data structure with file I/O (Exercise 3–5), draw the pipeline explicitly on
  the board: File → list/records → data structure → traversal/output — students often lose track of
  which representation their data is in at each stage.

## Assessment/delivery notes

- This is the unit most directly rehearsing Paper 2 (lab-based exam) conditions — timed,
  file-I/O-plus-algorithm tasks. Consider running at least one full mock under exam time pressure
  (3 hours is the real exam length; even a 1-hour compressed mock helps).
- If students struggled with recursion tracing in Unit 2.2, revisit before attempting quicksort/
  merge sort/BST exercises here, since those depend on comfortable recursive thinking.
