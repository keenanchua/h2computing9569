# Unit 3.3 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 4 marks).** Define primary key, foreign key, and composite key, giving one example of
each.

<details><summary>Answer</summary>

Primary key: a field (or fields) that uniquely identifies each record in a table, and cannot be
duplicated or blank (e.g. `StudentID`). (1.5 marks) Foreign key: a field in one table that refers to
the primary key of another table, creating a relationship between the two (e.g. `ClassID` in a
`Students` table referencing `Classes.ClassID`). (1.5 marks) Composite key: a primary key formed
from two or more fields combined, used when no single field is unique alone (e.g.
`(StudentID, SubjectCode)` in an enrolment table). (1 mark)
</details>

---

**Q2 (AO2, 5 marks).** The table below is not in 3NF. Identify the problem and redesign it into two
tables in 3NF, stating the primary and foreign keys.

| EnrolmentID | StudentName | CourseCode | CourseName | Grade |
|---|---|---|---|---|
| 1 | Alex | CS101 | Intro to CS | A |
| 2 | Alex | CS102 | Data Structures | B |

<details><summary>Answer</summary>

Problem: `CourseName` depends on `CourseCode`, not on `EnrolmentID` (the primary key) — a transitive
dependency, and `CourseName` would be repeated for every student taking that course (redundancy).
(2 marks)

```
Courses(CourseCode [PK], CourseName)
Enrolments(EnrolmentID [PK], StudentName, CourseCode [FK], Grade)
```
(3 marks: 1 for correctly separating course info, 1 for correct PK placement, 1 for correct FK
placement)
</details>

---

**Q3 (AO1, 3 marks).** Explain one advantage and one disadvantage of using a NoSQL database instead
of a relational (SQL) database for an application with rapidly changing data requirements.

<details><summary>Answer</summary>

Advantage: NoSQL databases don't require a fixed schema, so new fields/data shapes can be
introduced without restructuring the entire database — well suited to applications whose data
requirements evolve quickly. (1.5 marks) Disadvantage: NoSQL databases generally offer weaker
built-in support for enforcing relationships and consistency between different pieces of data
compared to a relational database's keys/constraints, which can make it harder to guarantee data
integrity across related records. (1.5 marks)
</details>

---

**Q4 (AO2, 4 marks).** Write a single SQL statement to retrieve the names and scores of all students
in the `Students` table who are in class `'C1'` and scored above 70, ordered by score descending.

<details><summary>Answer</summary>

```sql
SELECT Name, Score FROM Students
WHERE ClassID = 'C1' AND Score > 70
ORDER BY Score DESC;
```
Mark scheme: 1 mark for correct SELECT/FROM, 1 mark for correct compound WHERE condition (AND), 1
mark for correct comparison operator (`>` not `>=`, matching "above 70"), 1 mark for correct ORDER
BY DESC.
</details>

---

**Q5 (AO1, 3 marks).** Explain the difference between a backup and an archive, and state one reason
an organisation would need each.

<details><summary>Answer</summary>

A backup is a duplicate copy of currently active data, kept so the data can be restored if the
original is lost, corrupted, or damaged (e.g. due to hardware failure). (1.5 marks) An archive is a
copy of data that is no longer actively used in day-to-day operations but must be retained, often
for legal or compliance reasons, and is typically moved out of the live system rather than kept as
a duplicate alongside active data (e.g. retaining old financial records for a required number of
years). (1.5 marks)
</details>

---

**Q6 (AO3, 6 marks — extended).** A mobile app collects users' full names, phone numbers, and
location data to provide a food delivery service. (a) Explain, with reference to the PDPA, two
obligations the company has regarding this data. (b) Suggest two technical measures the company
should implement to protect this data.

<details><summary>Answer</summary>

(a) Any two of: the company must obtain consent from users before collecting their personal data
(with limited exceptions); the company may only use the data for purposes it has notified users of
(e.g. cannot repurpose delivery location data for unrelated advertising without fresh consent);
users must be allowed to access and request correction of their own personal data held by the
company; the company must not retain the data for longer than necessary for its stated purpose. (3
marks: 1.5 per correctly explained obligation)

(b) Any two of: encrypting stored and transmitted data (especially location and contact data);
implementing access controls/authentication so only authorised staff/systems can access personal
data; maintaining audit logs of who accessed or modified the data; using secure, regularly-tested
backup procedures. (3 marks: 1.5 per valid, clearly explained measure)
</details>
