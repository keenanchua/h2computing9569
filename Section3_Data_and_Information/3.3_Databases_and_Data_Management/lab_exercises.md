# Unit 3.3 — Lab Exercises

Use DB Browser for SQLite or Python's `sqlite3` module (both are part of the official 9569 lab
software list) to complete these.

---

### Exercise 1 (Guided) — Create tables and insert data via Python

Using `sqlite3`, create two related tables — `Classes` (ClassID PK, ClassName) and `Students`
(StudentID PK, Name, Score, ClassID FK) — and insert sample data.

<details><summary>Solution</summary>

```python
import sqlite3

conn = sqlite3.connect("school.db")
cursor = conn.cursor()

cursor.execute("DROP TABLE IF EXISTS Students")
cursor.execute("DROP TABLE IF EXISTS Classes")

cursor.execute("""
    CREATE TABLE Classes (
        ClassID TEXT PRIMARY KEY,
        ClassName TEXT NOT NULL
    )
""")

cursor.execute("""
    CREATE TABLE Students (
        StudentID TEXT PRIMARY KEY,
        Name TEXT NOT NULL,
        Score INTEGER,
        ClassID TEXT,
        FOREIGN KEY (ClassID) REFERENCES Classes(ClassID)
    )
""")

cursor.execute("INSERT INTO Classes VALUES ('C1', '4A Computing')")
cursor.execute("INSERT INTO Classes VALUES ('C2', '4B Computing')")

students = [
    ("S1001", "Alex", 78, "C1"),
    ("S1002", "Bella", 85, "C1"),
    ("S1003", "Chris", 62, "C2"),
]
cursor.executemany("INSERT INTO Students VALUES (?, ?, ?, ?)", students)

conn.commit()
conn.close()
print("Database created and populated")
```
</details>

---

### Exercise 2 — Query with JOIN and filtering

Write and run a query that lists each student's name, score, and class name, for students scoring
70 or above, ordered by score descending.

<details><summary>Solution</summary>

```python
import sqlite3
conn = sqlite3.connect("school.db")
cursor = conn.cursor()

cursor.execute("""
    SELECT Students.Name, Students.Score, Classes.ClassName
    FROM Students
    JOIN Classes ON Students.ClassID = Classes.ClassID
    WHERE Students.Score >= 70
    ORDER BY Students.Score DESC
""")

for row in cursor.fetchall():
    print(row)
conn.close()
# Expected: [('Bella', 85, '4A Computing'), ('Alex', 78, '4A Computing')]
```
</details>

---

### Exercise 3 — Update and delete

Update Chris's score to 68, then delete any student scoring below 65, and confirm the final state
of the table with a SELECT.

<details><summary>Solution</summary>

```python
import sqlite3
conn = sqlite3.connect("school.db")
cursor = conn.cursor()

cursor.execute("UPDATE Students SET Score = 68 WHERE StudentID = 'S1003'")
cursor.execute("DELETE FROM Students WHERE Score < 65")
conn.commit()

cursor.execute("SELECT * FROM Students")
for row in cursor.fetchall():
    print(row)
conn.close()
# Chris's updated score (68) still >= 65, so he remains; anyone scoring below 65 is removed.
```
</details>

---

### Exercise 4 — Normalisation practice

Given this unnormalised table, identify the normalisation problems and redesign it to 3NF (write
out the resulting table structures with primary/foreign keys):

| BookingID | GuestName | GuestPhone | RoomType | RoomRate | Nights |
|---|---|---|---|---|---|
| 1 | Alex | 91234567 | Deluxe | 200 | 3 |
| 2 | Alex | 91234567 | Suite | 350 | 2 |

<details><summary>Solution</summary>

Problems: `GuestPhone` depends on `GuestName`, not on `BookingID` (transitive dependency) and is
repeated for every booking Alex makes (redundancy). `RoomRate` depends on `RoomType`, not on
`BookingID` (also transitive/redundant if many bookings share a room type).

3NF redesign:
```
Guests(GuestID [PK], GuestName, GuestPhone)
RoomTypes(RoomType [PK], RoomRate)
Bookings(BookingID [PK], GuestID [FK], RoomType [FK], Nights)
```
</details>

---

### Exercise 5 (Independent) — Draw an ER diagram

Draw (describe in text) an ER diagram for the 3NF design from Exercise 4, labelling the
relationship types (one-to-many) between each pair of tables.

*(No solution provided — self-check exercise using the ER diagram notation from the tutorial.)*

---

### Exercise 6 (Independent, harder) — PDPA scenario analysis

A school app collects students' names, contact numbers, and health declarations for an overseas
trip, and later wants to reuse this data for a marketing newsletter about future trips. Discuss,
with reference to the PDPA, whether this reuse is appropriate and what the school should have done
when originally collecting the data.

*(No solution provided — discursive exercise. A strong answer references: the PDPA requires data to
be used only for purposes notified/consented to at collection; using health/contact data collected
for a trip for an unrelated marketing purpose without fresh consent would likely breach this
principle; the school should have stated all intended purposes, including any future marketing use,
at the point of collection, or seek fresh consent before repurposing the data.)*
