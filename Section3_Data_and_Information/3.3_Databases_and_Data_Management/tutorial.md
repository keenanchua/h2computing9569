# Unit 3.3 — Databases and Data Management

**Syllabus refs:** 3.3.1–3.3.13
**Learning outcome:** Understand, create and use SQL and NoSQL databases; understand data privacy
and integrity protection. This is the heaviest unit in Section 3 and directly drives Paper 2's
database requirements (SQLite via Python).

## 1. Database attributes: table, record, field (3.3.1)

A **table** organises data into rows and columns. Each row is a **record** (one complete set of
data about one entity, e.g. one student). Each column is a **field** (one specific attribute shared
by all records, e.g. `name`, `score`).

## 2. Keys (3.3.2)

- **Primary key**: uniquely identifies each record in a table (e.g. `student_id`); cannot be
  duplicated or left blank.
- **Secondary key**: a field (not the primary key) commonly used to search/sort records (e.g.
  `surname`), speeding up lookups but not required to be unique.
- **Composite key**: a primary key made of two or more fields combined, used when no single field is
  unique alone (e.g. `(student_id, subject_code)` in an enrolment table, since one student takes
  many subjects and one subject has many students).
- **Foreign key**: a field in one table that refers to the primary key of another table, establishing
  a relationship between the two tables (e.g. a `class_id` field in a `Students` table referring to
  the `class_id` primary key in a `Classes` table).

## 3. Data redundancy and dependency (3.3.3–3.3.4)

**Data redundancy**: the same piece of data stored in more than one place unnecessarily — wastes
storage and risks inconsistency (updating one copy but not another). **Data dependency**: when
data/programs are tightly tied to a specific file/table structure, making changes to that structure
require changes elsewhere too.

**Normalisation** (3.3.4) reduces redundancy by progressively organising data:
- **1NF**: no repeating groups; each field holds a single (atomic) value.
- **2NF**: 1NF, plus every non-key field depends on the *whole* primary key (relevant when using a
  composite key) — removes partial dependency.
- **3NF**: 2NF, plus no non-key field depends on another non-key field (removes transitive
  dependency) — every non-key field depends only on the primary key, the whole key, and nothing but
  the key.

**Worked example** — an unnormalised table storing orders:

| OrderID | CustomerName | CustomerAddress | Product | Price |
|---|---|---|---|---|
| 1 | Alex | 12 Orchard Rd | Pen | 1.50 |
| 2 | Alex | 12 Orchard Rd | Ruler | 0.80 |

Problem: `CustomerAddress` depends on `CustomerName`, not on `OrderID` (the primary key) — a
transitive dependency, and it's repeated across every order Alex makes (redundancy). To reach 3NF,
split into two tables:

```
Customers(CustomerID [PK], CustomerName, CustomerAddress)
Orders(OrderID [PK], CustomerID [FK], Product, Price)
```
Now `CustomerAddress` is stored once per customer, not once per order.

## 4. Entity-relationship (ER) diagrams (3.3.5)

An ER diagram shows tables (entities) and how they relate. Notation convention (crow's foot or
simple 1/many labels are both acceptable — be consistent):

```
Customers (1) ────────< (many) Orders
   CustomerID [PK]              OrderID [PK]
   CustomerName                 CustomerID [FK]
   CustomerAddress               Product
                                 Price
```
This reads: "one customer can have many orders; each order belongs to exactly one customer" — a
**one-to-many** relationship, the most common type you'll be asked to model.

## 5. SQL vs NoSQL (3.3.6–3.3.7)

**SQL (relational)** databases store data in structured tables with a fixed schema (predefined
columns/types) and enforce relationships via keys — strong consistency, ideal for structured data
with clear relationships (e.g. banking, school records).

**NoSQL** databases (e.g. MongoDB, document-based) store data more flexibly — often as
JSON-like documents that don't require a fixed schema, making them well suited to rapidly changing
or unstructured/semi-structured data, and to scaling across many servers. NoSQL addresses SQL's
shortcomings when: data doesn't fit a rigid table structure well, the schema needs to change
frequently, or very large-scale/high-speed reads and writes are required across distributed
systems.

Applications (3.3.7): SQL suits applications needing strict consistency and complex relationships
(e.g. financial transactions, student records systems). NoSQL suits applications needing flexible,
evolving data shapes and horizontal scalability (e.g. large-scale content feeds, IoT sensor logs,
product catalogues with varying attributes per item).

## 6. SQL statements (3.3.8) — the syllabus expects SQLite specifically

```sql
-- Create a table
CREATE TABLE Students (
    StudentID TEXT PRIMARY KEY,
    Name TEXT NOT NULL,
    Score INTEGER
);

-- Insert data
INSERT INTO Students (StudentID, Name, Score) VALUES ('S1001', 'Alex', 78);
INSERT INTO Students (StudentID, Name, Score) VALUES ('S1002', 'Bella', 85);

-- Query data
SELECT * FROM Students WHERE Score >= 80;
SELECT Name, Score FROM Students ORDER BY Score DESC;

-- Update data
UPDATE Students SET Score = 80 WHERE StudentID = 'S1001';

-- Delete data
DELETE FROM Students WHERE StudentID = 'S1002';

-- Join two related tables
SELECT Students.Name, Classes.ClassName
FROM Students
JOIN Classes ON Students.ClassID = Classes.ClassID;
```

Using SQL from Python via `sqlite3`:

```python
import sqlite3

conn = sqlite3.connect("school.db")
cursor = conn.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS Students (
        StudentID TEXT PRIMARY KEY,
        Name TEXT NOT NULL,
        Score INTEGER
    )
""")

cursor.execute("INSERT INTO Students VALUES (?, ?, ?)", ("S1001", "Alex", 78))
conn.commit()   # must commit to save changes to the database file

cursor.execute("SELECT * FROM Students WHERE Score >= ?", (75,))
results = cursor.fetchall()
for row in results:
    print(row)

conn.close()
```
Note: always use parameterised queries (`?` placeholders) rather than string-formatting values
directly into SQL — this avoids both bugs (e.g. quoting issues with names containing an apostrophe)
and SQL injection vulnerabilities (relevant again in Unit 4.3).

## 7. Privacy and integrity of data (3.3.9–3.3.13)

**Why privacy/integrity matter (3.3.9):** databases often hold sensitive personal data; unauthorised
access or corrupted/incorrect data can cause real harm (financial loss, identity theft, incorrect
decisions made from bad data).

**Methods to protect data (3.3.10):** access controls/passwords and user permission levels;
encryption of stored and transmitted data; regular backups; audit trails/logging of who accessed or
changed what; physical security of servers.

**Backup vs archive (3.3.11):** a **backup** is a copy of current data kept so it can be restored if
the original is lost/corrupted/damaged — it duplicates active data. An **archive** is a copy of data
that is no longer actively used but must be retained (e.g. for legal reasons) — it's typically moved
out of the live system rather than duplicated alongside it.

**Version control and naming conventions (3.3.12):** version control tracks changes to files/data
over time, allowing you to see history and revert to earlier versions if needed; naming conventions
(e.g. consistent date-stamped filenames) make it clear which version of a file is current and avoid
confusion between similar files.

**Singapore's Personal Data Protection Act, PDPA (3.3.13):** governs how organisations may collect,
use, and disclose personal data. Key obligations include: obtaining consent before collecting
personal data (with some exceptions), only using data for purposes that were notified to the
individual, allowing individuals to access/correct their own data, protecting data with reasonable
security measures, and not retaining data longer than necessary for its stated purpose.

## Common pitfalls

- Confusing a primary key (uniquely identifies) with a foreign key (references another table).
- Stopping normalisation at 1NF/2NF without checking for transitive dependencies (3NF).
- Believing NoSQL is simply "a worse/simpler" version of SQL rather than a different trade-off suited
  to different problems.
- Forgetting `conn.commit()` after INSERT/UPDATE/DELETE in `sqlite3` — changes won't be saved to
  the database file without it.
- Confusing backup (protects against data loss) with archive (retains inactive data long-term) —
  these serve different purposes and are frequently mixed up in written answers.
