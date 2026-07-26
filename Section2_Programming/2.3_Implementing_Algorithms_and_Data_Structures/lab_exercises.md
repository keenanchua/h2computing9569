# Unit 2.3 — Lab Exercises

---

### Exercise 1 (Guided) — Write student records to a file, then read and sort them

Write a program that: (1) writes 5 student records (id, name, score) to `students.txt`; (2) reads
them back; (3) sorts them by score descending using insertion sort (from Unit 1.2); (4) prints the
sorted ranking.

<details><summary>Solution</summary>

```python
def write_records(filename, records):
    with open(filename, "w") as f:
        for student_id, name, score in records:
            f.write(f"{student_id},{name},{score}\n")

def read_records(filename):
    records = []
    with open(filename, "r") as f:
        for line in f:
            student_id, name, score = line.strip().split(",")
            records.append((student_id, name, int(score)))
    return records

def insertion_sort_by_score_desc(records):
    for i in range(1, len(records)):
        key = records[i]
        j = i - 1
        while j >= 0 and records[j][2] < key[2]:
            records[j + 1] = records[j]
            j -= 1
        records[j + 1] = key
    return records

data = [
    ("S1001", "Alex", 78), ("S1002", "Bella", 85), ("S1003", "Chris", 62),
    ("S1004", "Dana", 91), ("S1005", "Evan", 70),
]
write_records("students.txt", data)
records = read_records("students.txt")
ranked = insertion_sort_by_score_desc(records)
for rank, (sid, name, score) in enumerate(ranked, start=1):
    print(f"{rank}. {name} ({sid}) - {score}")
```
Expected ranking: Dana(91), Bella(85), Alex(78), Evan(70), Chris(62).
</details>

---

### Exercise 2 — Binary search a file-backed dataset

Read student records from a text file, sort them by student ID, then implement binary search to
look up a student by ID and print their name and score (or "Not found").

<details><summary>Solution</summary>

```python
def binary_search_by_id(records, target_id):
    low, high = 0, len(records) - 1
    while low <= high:
        mid = (low + high) // 2
        if records[mid][0] == target_id:
            return records[mid]
        elif records[mid][0] < target_id:
            low = mid + 1
        else:
            high = mid - 1
    return None

records = read_records("students.txt")   # from Exercise 1
records.sort(key=lambda r: r[0])          # must be sorted for binary search
result = binary_search_by_id(records, "S1003")
if result:
    print(f"Found: {result[1]}, score {result[2]}")
else:
    print("Not found")
```
</details>

---

### Exercise 3 — Stack-backed linked list combo

Using your linked list implementation from Unit 1.3, write a function that reads all records from
`students.txt`, inserts them into a linked list, then uses a stack to reverse the order of the
linked list's contents and print them.

<details><summary>Solution</summary>

```python
# Assumes Node/LinkedList classes from Unit 1.3 lab_exercises.md are available
def reverse_via_stack(linked_list):
    stack = []
    current = linked_list.head
    while current:
        stack.append(current.data)
        current = current.next
    reversed_order = []
    while stack:
        reversed_order.append(stack.pop())
    return reversed_order

ll = LinkedList()
for sid, name, score in read_records("students.txt"):
    ll.insert_at_head((sid, name, score))   # insert_at_head naturally reverses insertion order

print(reverse_via_stack(ll))  # restores original file order
```
Discussion: `insert_at_head` already reverses the file's order once; pushing everything through a
stack and popping reverses it again — a good exercise in tracking cumulative order changes across
combined data structures.
</details>

---

### Exercise 4 (Independent) — Sequential file maintenance

Implement `insert_sequential(filename, new_record)` (from the tutorial) fully, then test it by
inserting a new student in the middle of an existing sorted file and confirming order is preserved.

<details><summary>Solution</summary>

See the tutorial's `insert_sequential` function. Test:
```python
write_records("seq_students.txt", [("S1001","Alex",78), ("S1003","Chris",62), ("S1004","Dana",91)])
insert_sequential("seq_students.txt", ("S1002", "Bella", 85))
print(read_records("seq_students.txt"))
# Expect order by ID: S1001, S1002, S1003, S1004
```
</details>

---

### Exercise 5 (Independent, harder) — Build a small file-backed BST index

Read student records from a file, insert them into a BST keyed by score, then use in-order
traversal (Unit 1.3) to print students in ascending score order without ever explicitly sorting the
list.

*(No solution provided — self-check exercise combining Units 1.3 and 2.3. Hint: your BST insert
function needs to store the whole record, not just the score, comparing on `record[2]` for
ordering.)*
