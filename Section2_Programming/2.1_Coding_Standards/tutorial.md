# Unit 2.1 — Coding Standards

**Syllabus refs:** 2.1.1–2.1.3
**Learning outcome:** Use common coding standards for programming style.

## 1. Indentation and white space (2.1.1)

Python *enforces* indentation as syntax (unlike languages where it's just style), so this unit's
requirement is largely automatic if your code even runs — but consistency still matters:

- Use a consistent unit of indentation (4 spaces is the Python convention — PEP 8).
- Never mix tabs and spaces.
- Use blank lines to separate logical sections of a program (e.g. between function definitions, or
  between input-gathering and processing steps) to aid readability.

```python
# Poor spacing — hard to scan
def calc(a,b):
 x=a+b
 y=a-b
 return x,y

# Good spacing
def calc(a, b):
    x = a + b
    y = a - b
    return x, y
```

## 2. Naming conventions (2.1.2)

Use meaningful identifier names that describe what the variable holds or what the function does —
not single letters (except conventional loop counters like `i`, `j`) or cryptic abbreviations.

```python
# Poor
n = 10
d = []
def f(x): ...

# Good
num_students = 10
student_records = []
def calculate_average_score(scores): ...
```

Common conventions: `snake_case` for variables and functions in Python, `PascalCase` for class
names (see Unit 2.5), `UPPER_CASE` for constants. Exam mark schemes reward *any* meaningful naming
convention applied consistently — the specific casing style matters less than the meaningfulness
and consistency.

## 3. Comments (2.1.3)

The syllabus specifically calls out documenting: programmer name, date written, program
description, and version/book-keeping information. A typical header comment:

```python
# Program: Student Grade Calculator
# Author: [Programmer Name]
# Date: 25/07/2026
# Version: 1.0
# Description: Reads student scores, calculates the average, and classifies as pass/fail.
```

Inline comments should explain *why*, not restate *what* the code obviously does:

```python
# Poor — just restates the code
total = total + 1  # add 1 to total

# Good — explains intent
total = total + 1  # count this student as having passed
```

## Common pitfalls

- Treating comments as optional "extra" work — 9569 examiners can award marks specifically for
  documentation/commenting quality in Paper 2 lab tasks.
- Using inconsistent naming within the same program (e.g. `numStudents` in one place,
  `num_students` elsewhere).
- Comments that go stale — describing what the code used to do after it's been edited. Always
  update comments alongside code changes.
