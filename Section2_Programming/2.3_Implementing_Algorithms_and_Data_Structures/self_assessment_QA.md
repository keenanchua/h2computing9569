# Unit 2.3 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Explain the difference between a serial file and a sequential file.

<details><summary>Answer</summary>

A serial file stores records in the order they were written, with no particular ordering by key —
new records are simply appended. (1 mark) A sequential file stores records in order of a key field
(e.g. sorted by ID), which supports more efficient sequential processing but generally requires
rewriting the file (or careful insertion) to maintain that order when adding new records. (1 mark)
</details>

---

**Q2 (AO2, 4 marks).** Write Python code to open a file `"log.txt"` in append mode, write a new
line containing the text `"Event recorded"`, and ensure the file is properly closed even if an
error occurs while writing.

<details><summary>Answer</summary>

```python
with open("log.txt", "a") as f:
    f.write("Event recorded\n")
```
Mark scheme: 1 mark for correct mode (`"a"` for append, not `"w"` which would erase existing
content), 1 mark for correct write call including a newline, 2 marks for using `with` (which
guarantees the file is closed automatically even on error — an explicit `try/finally` with
`.close()` is also acceptable for full credit).
</details>

---

**Q3 (AO3, 5 marks).** A text file `scores.txt` contains one score per line. Write a program that
reads all scores into a list, sorts them using any sort algorithm from Unit 1.2 (state which one
you used), and writes the sorted scores back to a new file `sorted_scores.txt`, one per line.

<details><summary>Answer</summary>

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr

scores = []
with open("scores.txt", "r") as f:
    for line in f:
        scores.append(int(line.strip()))

sorted_scores = bubble_sort(scores)

with open("sorted_scores.txt", "w") as f:
    for score in sorted_scores:
        f.write(f"{score}\n")
```
(Bubble sort used here for simplicity; any correctly implemented sort from Unit 1.2 earns full
credit.) Mark scheme: 1 mark for correct file reading with type conversion, 2 marks for correctly
applying a valid sort algorithm, 2 marks for correct file writing in the new file.
</details>

---

**Q4 (AO2/AO3, 6 marks — extended).** A program stores student records `(id, name, score)` in a
linked list (Unit 1.3). Write a function that traverses the linked list and writes all records to a
text file, one record per line in CSV format (`id,name,score`). Then write a second function that
reads that file back and rebuilds an equivalent linked list.

<details><summary>Answer</summary>

```python
def linked_list_to_file(linked_list, filename):
    with open(filename, "w") as f:
        current = linked_list.head
        while current:
            student_id, name, score = current.data
            f.write(f"{student_id},{name},{score}\n")
            current = current.next

def file_to_linked_list(filename):
    ll = LinkedList()
    records = []
    with open(filename, "r") as f:
        for line in f:
            student_id, name, score = line.strip().split(",")
            records.append((student_id, name, int(score)))
    for record in reversed(records):        # insert in reverse so final order matches file order
        ll.insert_at_head(record)
    return ll
```
Mark scheme: 2 marks for correct traversal and file-writing logic, 2 marks for correct file-reading
and type conversion (score must be converted to int), 2 marks for correctly rebuilding the linked
list in the same order as the original file (recognising that `insert_at_head` reverses order
unless records are inserted in reverse, or an `insert_at_tail`-style approach is used).
</details>
