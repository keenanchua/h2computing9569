# Unit 2.1 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers (see `Section2_Programming/00_Section_Overview.md`).

---

**Q1 (AO1, 3 marks).** State three elements that should be included in a program's header comment,
according to good coding standards.

<details><summary>Answer</summary>

Any three of: programmer's name, date written, program description, version/book-keeping
information (1 mark each).
</details>

---

**Q2 (AO2, 3 marks).** Identify three coding standard violations in this snippet and rewrite it
correctly.

```python
def x(a,b,c):
 if a>b:
  if b>c:
   return b
 return a
```

<details><summary>Answer</summary>

Violations: (1) inconsistent/insufficient indentation (single-space instead of a clear consistent
unit like 4 spaces); (2) non-meaningful parameter and function names (`x`, `a`, `b`, `c`); (3) no
comments explaining the function's purpose. (1 mark each, up to 3)

```python
# Finds the "median-like" middle value among three numbers under specific ordering conditions
def find_middle_value(first, second, third):
    if first > second:
        if second > third:
            return second
    return first
```
</details>

---

**Q3 (AO1, 2 marks).** Explain why "explains why, not what" is good guidance for inline comments,
using an example of a comment that violates this guidance and one that follows it.

<details><summary>Answer</summary>

Code itself already shows *what* it does line by line to anyone who can read the language; a
comment that just restates this (e.g. `x = x + 1  # add 1 to x`) adds no value and can even become
a maintenance burden if it goes out of sync with the code. (1 mark) A comment explaining *why* — the
reasoning, business rule, or intent behind the code (e.g. `x = x + 1  # increment retry count before
next attempt`) — gives information not otherwise visible from the code, which is genuinely useful
to a future reader. (1 mark)
</details>

---

**Q4 (AO2, 4 marks).** A colleague's function uses the parameter names `d1`, `d2`, and variable
`r`, and has no comments. Rewrite the function signature and add appropriate documentation, given
that the function calculates the number of days between two dates.

<details><summary>Answer</summary>

```python
# Program: Date Difference Calculator
# Author: [Your Name]
# Date: 25/07/2026
# Version: 1.0
# Description: Calculates the number of days between two given dates.

def calculate_days_between(start_date, end_date):
    days_difference = (end_date - start_date).days
    return days_difference
```
Mark scheme: 1 mark for meaningful function name, 1 mark for meaningful parameter names, 1 mark
for header comment with required elements, 1 mark for meaningful return-variable name.
</details>
