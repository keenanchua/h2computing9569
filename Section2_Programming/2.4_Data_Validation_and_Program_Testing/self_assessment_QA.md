# Unit 2.4 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Distinguish between data validation and data verification.

<details><summary>Answer</summary>

Validation is an automated check that data satisfies certain plausibility rules (e.g. range,
format, length) but does not guarantee the data is factually correct. (1 mark) Verification checks
that data has been accurately entered or transferred, typically by comparison (e.g. double-entry of
a password, or proofreading against an original document). (1 mark)
</details>

---

**Q2 (AO1, 4 marks).** For each scenario, name the validation technique being used: (a) rejecting a
6-digit postal code entered as 5 digits; (b) rejecting an age of 200; (c) rejecting an empty name
field; (d) confirming an NRIC's last letter matches a calculation on the preceding digits.

<details><summary>Answer</summary>

(a) Length check (b) Range check (c) Presence check (d) Check digit — 1 mark each.
</details>

---

**Q3 (AO2, 3 marks).** Classify each error as syntax, logic, or runtime, and briefly justify:

```python
# (a)
print("Total: " + 100)

# (b)
def calculate_bonus(sales):
    if sales > 1000
        return sales * 0.1
```

<details><summary>Answer</summary>

(a) Runtime error — the code is syntactically valid and will start executing, but Python cannot
concatenate a string and an integer with `+`, causing a `TypeError` at the point this line
executes. (b) Syntax error — missing colon after the `if` condition, which the interpreter rejects
before the program can run at all. (Marks: 1 for each correct classification, 1 for a correct
justification distinguishing "runs then fails" from "never runs.")
</details>

---

**Q4 (AO2, 4 marks).** A field accepts marks between 0 and 100 inclusive. Design four test cases —
one normal, one abnormal, and two extreme (testing both boundaries correctly, i.e. just inside and
just outside each boundary is not required for only 2 extreme cases — choose the two most
informative boundary tests) — with expected outcomes.

<details><summary>Answer</summary>

| Test | Type | Input | Expected |
|---|---|---|---|
| 1 | Normal | 75 | Valid |
| 2 | Abnormal | -10 | Invalid |
| 3 | Extreme | 0 | Valid (lower boundary) |
| 4 | Extreme | 100 | Valid (upper boundary) |

(1 mark per correctly-typed and justified test case. A stronger answer for full marks on "extreme"
would ideally also test 101 and -1 as invalid boundary cases — accept this as an enhancement.)
</details>

---

**Q5 (AO3, 6 marks — extended).** A booking system accepts a number of tickets between 1 and 10 per
transaction. (a) Write a validation function in Python covering presence, format and range checks.
(b) Design a full test case table with at least 6 test cases spanning normal, abnormal and extreme
categories, testing both sides of each boundary.

<details><summary>Answer</summary>

(a)
```python
def validate_ticket_count(value):
    if value == "":
        return False, "Cannot be blank"
    if not value.isdigit():
        return False, "Must be a whole number"
    count = int(value)
    if not (1 <= count <= 10):
        return False, "Must be between 1 and 10"
    return True, "Valid"
```
(3 marks: 1 per validation technique correctly implemented)

(b)
| Test | Type | Input | Expected |
|---|---|---|---|
| 1 | Normal | "5" | Valid |
| 2 | Abnormal | "" | Invalid — blank |
| 3 | Abnormal | "abc" | Invalid — not numeric |
| 4 | Extreme | "1" | Valid (lower boundary) |
| 5 | Extreme | "10" | Valid (upper boundary) |
| 6 | Extreme | "0" | Invalid (just below lower boundary) |
| 7 | Extreme | "11" | Invalid (just above upper boundary) |

(3 marks: 1 for correct normal/abnormal coverage, 2 for correctly testing both sides of both
boundaries)
</details>
