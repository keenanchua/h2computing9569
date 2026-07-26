# Unit 1.1 — Lab Exercises

Work through these in order. Try each fully before checking the solution. Where a Python
translation is asked for, this maps to Paper 2 skills.

---

### Exercise 1 (Guided) — Pseudocode for a simple calculation

**Task:** Write pseudocode that inputs three test scores, calculates their average, and outputs
"Pass" if the average is ≥ 50, otherwise "Fail".

**Scaffold:**
```
BEGIN
  INPUT score1, score2, score3
  average ← ______________
  IF ________ THEN
    OUTPUT "Pass"
  ELSE
    OUTPUT ______
  ENDIF
END
```

<details><summary>Solution</summary>

```
BEGIN
  INPUT score1, score2, score3
  average ← (score1 + score2 + score3) / 3
  IF average >= 50 THEN
    OUTPUT "Pass"
  ELSE
    OUTPUT "Fail"
  ENDIF
END
```
</details>

---

### Exercise 2 — Flowchart to pseudocode

Convert this flowchart into pseudocode:

```
[Start] → [Input num] → [count ← 0] → <num > 0?>
   --Yes--> [count ← count + 1] → [num ← num - 1] → back to <num > 0?>
   --No--> [Output count] → [End]
```

<details><summary>Solution</summary>

```
BEGIN
  INPUT num
  count ← 0
  WHILE num > 0
    count ← count + 1
    num ← num - 1
  ENDWHILE
  OUTPUT count
END
```
(This is a deliberately roundabout way of outputting the original value of `num` — a good
discussion point: what does this algorithm actually compute, and how would you simplify it?)
</details>

---

### Exercise 3 — Decision table

A library charges fines as follows: if the book is overdue AND is a reference book, charge $5/day.
If overdue and NOT a reference book, charge $1/day. If not overdue, no charge regardless of type.

Build the full decision table (2 conditions → 4 columns), then write the equivalent `IF` pseudocode.

<details><summary>Solution</summary>

| Condition | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Overdue? | Y | Y | N | N |
| Reference book? | Y | N | Y | N |
| $5/day | X | | | |
| $1/day | | X | | |
| No charge | | | X | X |

```
IF overdue THEN
  IF isReference THEN
    fine ← 5 * daysOverdue
  ELSE
    fine ← 1 * daysOverdue
  ENDIF
ELSE
  fine ← 0
ENDIF
```
</details>

---

### Exercise 4 — Modular decomposition

**Task:** Decompose "a program that manages a simple to-do list: add a task, remove a task, mark a
task done, and display all tasks" into modules. List each module name, its inputs, and its output/
effect. Then draw a simple structure diagram (module names + arrows showing what calls what).

<details><summary>Solution (sample decomposition)</summary>

- `AddTask(taskList, newTask)` → returns updated taskList
- `RemoveTask(taskList, taskIndex)` → returns updated taskList
- `MarkDone(taskList, taskIndex)` → returns updated taskList with status changed
- `DisplayTasks(taskList)` → prints each task and its status
- `MainMenu()` → calls the above based on user choice, loops until user exits

Structure diagram: `MainMenu` sits at the top and calls each of the four modules based on menu
choice; each module operates on the shared `taskList` data structure.

Discussion: note how each module has a single, clear responsibility — this is what makes each one
independently testable.
</details>

---

### Exercise 5 (Independent, Python translation) — From pseudocode to code

Translate this pseudocode into Python, then test it with n = 5 and n = 1:

```
BEGIN
  INPUT n
  IF n <= 0 THEN
    OUTPUT "Invalid input"
  ELSE
    result ← 1
    FOR i ← 1 TO n
      result ← result * i
    ENDFOR
    OUTPUT result
  ENDIF
END
```

<details><summary>Solution</summary>

```python
n = int(input("Enter n: "))
if n <= 0:
    print("Invalid input")
else:
    result = 1
    for i in range(1, n + 1):
        result = result * i
    print(result)
```
Note: this pseudocode computes n! (factorial). n=5 → 120, n=1 → 1.
</details>

---

### Exercise 6 (Independent, harder) — Design your own

**Task:** A car park charges $2 for the first hour, then $1 for each additional hour, capped at a
maximum of $15/day. Design a decision table AND pseudocode that, given the number of hours parked,
outputs the charge. Consider edge cases: 0 hours, exactly 1 hour, very long stays.

*(No solution provided — this is a self-check exercise. Compare your answer against the
self_assessment_QA.md answers for grading criteria on edge-case handling.)*
