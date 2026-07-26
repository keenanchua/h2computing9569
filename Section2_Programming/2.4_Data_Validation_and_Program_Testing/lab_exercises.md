# Unit 2.4 — Lab Exercises

---

### Exercise 1 (Guided) — Implement multiple validation checks

Write a function `validate_password(password)` that applies: length check (8–20 chars), presence
check (not blank), and format check (must contain at least one digit and one letter).

<details><summary>Solution</summary>

```python
def validate_password(password):
    if password == "":
        return False, "Password cannot be blank"
    if not (8 <= len(password) <= 20):
        return False, "Password must be 8-20 characters"
    has_digit = any(c.isdigit() for c in password)
    has_letter = any(c.isalpha() for c in password)
    if not (has_digit and has_letter):
        return False, "Password must contain at least one letter and one digit"
    return True, "Valid"

print(validate_password(""))            # blank
print(validate_password("short1"))       # too short
print(validate_password("alllettersnodigits"))  # no digit
print(validate_password("Valid1Password"))  # valid
```
</details>

---

### Exercise 2 — Identify the error type

For each snippet, state whether it contains a syntax, logic, or runtime error, and fix it:

```python
# (a)
if x > 10
    print("big")

# (b)
def average(numbers):
    return sum(numbers) / len(numbers)
print(average([]))

# (c)
def is_even(n):
    return n % 2 == 1
```

<details><summary>Solution</summary>

(a) Syntax error — missing colon after the `if` condition. Fix: `if x > 10:`

(b) Runtime error — dividing by `len([])` which is 0, causing `ZeroDivisionError`. Fix: check for
an empty list before dividing, e.g. `if not numbers: return 0`.

(c) Logic error — the function runs without crashing but returns the wrong result (checks for odd,
not even). Fix: `return n % 2 == 0`.
</details>

---

### Exercise 3 — Design test cases for a range check

A program accepts a percentage discount between 0 and 50 (inclusive). Design a full test case table
(normal, abnormal, extreme — covering both boundaries) for the validation function, then implement
the validation function itself.

<details><summary>Solution</summary>

| Test | Type | Input | Expected |
|---|---|---|---|
| 1 | Normal | 25 | Valid |
| 2 | Abnormal | -5 | Invalid |
| 3 | Abnormal | "abc" | Invalid (not numeric) |
| 4 | Extreme | 0 | Valid |
| 5 | Extreme | 50 | Valid |
| 6 | Extreme | -1 | Invalid |
| 7 | Extreme | 51 | Invalid |

```python
def validate_discount(value):
    try:
        discount = float(value)
    except ValueError:
        return False, "Discount must be numeric"
    if not (0 <= discount <= 50):
        return False, "Discount must be between 0 and 50"
    return True, "Valid"
```
</details>

---

### Exercise 4 (Independent) — Check digit

Research (or recall) how a simple check digit works: pick a scheme (e.g. summing digits and taking
mod 10), implement a function that computes the check digit for a given number string, and a second
function that verifies whether a number-with-check-digit is valid.

*(No solution provided — self-check exercise. A simple valid scheme: sum all digits, check digit =
sum mod 10; verifying means re-computing the sum of the original digits and confirming it matches
the supplied check digit.)*

---

### Exercise 5 (Independent, harder) — Full validation + testing pipeline

Write a program that validates a student's exam score (0–100), classifies it into a grade (per
Unit 1.1's grading scheme), and includes: (a) all four required validation techniques where
applicable, (b) a full test case table with normal/abnormal/extreme cases, (c) at least one
deliberately-seeded bug for a partner to find using your test cases (a good exercise if teaching
this in a classroom setting — swap code and test cases with a partner).

*(No solution provided — open-ended design exercise.)*
