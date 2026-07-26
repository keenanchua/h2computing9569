# Unit 2.1 — Lab Exercises

---

### Exercise 1 (Guided) — Rewrite for readability

Rewrite this code applying proper indentation, naming and a header comment:

```python
def f(l):
 t=0
 for i in l:
  t=t+i
 return t/len(l)
```

<details><summary>Solution</summary>

```python
# Program: Average Calculator
# Author: [Your Name]
# Date: 25/07/2026
# Version: 1.0
# Description: Calculates the average of a list of numbers.

def calculate_average(numbers):
    total = 0
    for number in numbers:
        total = total + number
    return total / len(numbers)
```
</details>

---

### Exercise 2 — Add meaningful comments

Add a header comment block and inline comments (only where they add value, not for every line) to
this program, which validates that a password is at least 8 characters and contains a digit:

```python
def check(p):
    if len(p) < 8:
        return False
    has_digit = False
    for c in p:
        if c.isdigit():
            has_digit = True
    return has_digit
```

<details><summary>Solution</summary>

```python
# Program: Password Validator
# Author: [Your Name]
# Date: 25/07/2026
# Version: 1.0
# Description: Checks whether a password meets minimum length and digit requirements.

def is_valid_password(password):
    if len(password) < 8:
        return False  # too short to be valid regardless of digit content

    has_digit = False
    for char in password:
        if char.isdigit():
            has_digit = True  # found at least one digit — password meets that requirement

    return has_digit
```
Note the function and parameter renamed to meaningful names as part of the fix.
</details>

---

### Exercise 3 (Independent) — Audit your own past code

Find (or write fresh) a short program you wrote in Unit 1.1's lab exercises translated to Python.
Rewrite it applying all three standards from this unit: indentation, naming, comments. Compare your
before/after side by side and note at least two concrete improvements.

*(No solution provided — self-audit exercise. When teaching this, ask students to swap code with a
partner and identify readability issues in each other's work before rewriting their own.)*
