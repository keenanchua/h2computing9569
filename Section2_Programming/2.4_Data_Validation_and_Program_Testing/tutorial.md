# Unit 2.4 — Data Validation and Program Testing

**Syllabus refs:** 2.4.1–2.4.4
**Learning outcome:** Use data validation techniques and design test cases.

## 1. Validation vs verification (2.4.1)

- **Validation**: an automated check that data satisfies certain rules (e.g. is it in range, the
  right length, the right format?). Validation does **not** guarantee the data is correct — only
  that it's *plausible*. Example: a validation check might accept "35" as a valid age even if the
  person's real age is actually 42 (a typo that still passes validation).
- **Verification**: checking that data has been entered/transferred/copied accurately, typically by
  comparison (e.g. double-entry — typing a password twice and comparing; or a human proofreading
  a printed form against the original).

Exam-favourite distinction: validation checks *plausibility of the data itself*; verification checks
*accuracy of data entry/transfer*.

## 2. Validation techniques (2.4.2)

| Technique | What it checks | Example |
|---|---|---|
| Range check | Value falls within an acceptable range | Age must be 0–120 |
| Format check | Data follows a required pattern | Postal code must be 6 digits |
| Length check | Data has an acceptable number of characters | Password must be ≥ 8 characters |
| Presence check | A required field is not left empty | Name field must not be blank |
| Check digit | A calculated digit confirms other digits weren't mistyped | Last digit of an ISBN or NRIC |

```python
def validate_age(age_str):
    if age_str == "":                         # presence check
        return False, "Age cannot be blank"
    if not age_str.isdigit():                  # format check
        return False, "Age must be numeric"
    age = int(age_str)
    if not (0 <= age <= 120):                  # range check
        return False, "Age must be between 0 and 120"
    return True, "Valid"
```

## 3. Error types (2.4.3)

- **Syntax error**: violates the rules of the programming language (e.g. missing colon, mismatched
  brackets) — caught by the interpreter/compiler before the program runs.
- **Logic error**: the program runs without crashing but produces the wrong result, because the
  algorithm/logic itself is flawed (e.g. using `<` instead of `<=` in a boundary check).
- **Runtime error**: the program crashes *during* execution because of an operation that's invalid
  given the actual data at that moment (e.g. dividing by zero, accessing an out-of-range index).

```python
# Syntax error
# if x > 5           <- missing colon, won't even run

# Logic error
def is_adult(age):
    return age > 18       # should be >= 18 — an 18-year-old is wrongly excluded

# Runtime error
scores = [70, 80, 90]
print(scores[5])          # IndexError — index out of range, crashes at run time
```

## 4. Test case design (2.4.4)

Design test data of three kinds for every input:

- **Normal data**: valid, typical, expected input the program should handle correctly.
- **Abnormal data**: invalid input the program should reject/handle gracefully (not crash).
- **Extreme data**: valid input at the very edges of the acceptable range (boundary values).

Example — testing `validate_age` (accepts 0–120):

| Test case | Type | Input | Expected result |
|---|---|---|---|
| 1 | Normal | "35" | Valid |
| 2 | Abnormal | "abc" | Invalid — not numeric |
| 3 | Abnormal | "" | Invalid — blank |
| 4 | Extreme | "0" | Valid (lower boundary) |
| 5 | Extreme | "120" | Valid (upper boundary) |
| 6 | Extreme | "121" | Invalid (just outside upper boundary) |
| 7 | Extreme | "-1" | Invalid (just outside lower boundary) |

Good test design always probes boundaries on *both* sides (just inside and just outside), not just
the boundary value itself.

## Common pitfalls

- Confusing validation with verification (validation ≠ "the data is definitely correct").
- Only testing normal/typical data and skipping abnormal/extreme cases — this is exactly what exam
  questions probe for, since it mirrors real bugs.
- Testing only *one side* of a boundary (e.g. testing 120 is valid, but forgetting to test 121 is
  invalid).
- Mislabelling error types — e.g. calling a logic error a "runtime error" because the *symptom*
  (wrong output) was noticed while the program was running; the distinction is about *cause*, not
  when it's noticed.
