# Unit 1.1 — Self-Assessment Questions

**Format note:** These are original, exam-style questions written to match the 9569 syllabus's
learning outcomes and command-word conventions (define/explain/describe = AO1; apply/construct =
AO2/AO3). They are not taken from real past papers — see the note in `00_Section_Overview.md`.
Suggested timing: ~1.5 minutes per mark (Paper 1 pacing).

---

**Q1 (AO1, 2 marks).** State the five flowchart symbols permitted in this syllabus and what each
represents.

<details><summary>Answer</summary>

1. Terminator (rounded rectangle/oval) — start/end of the algorithm
2. Input/Output (parallelogram) — reading input or displaying output
3. Process (rectangle) — an assignment or calculation
4. Decision (diamond) — a branching condition with two exits
5. Flow line (arrow) — shows the direction of control flow

(1 mark for naming symbols correctly, 1 mark for correct meanings — accept any 4/5 correctly
paired for full credit if examiner is lenient, but aim to know all 5.)
</details>

---

**Q2 (AO2, 4 marks).** A school wants to classify a student's grade based on their score `s`:
A if s ≥ 80, B if 65 ≤ s < 80, C if 50 ≤ s < 65, F otherwise. Write pseudocode for this.

<details><summary>Answer</summary>

```
BEGIN
  INPUT s
  IF s >= 80 THEN
    grade ← "A"
  ELSEIF s >= 65 THEN
    grade ← "B"
  ELSEIF s >= 50 THEN
    grade ← "C"
  ELSE
    grade ← "F"
  ENDIF
  OUTPUT grade
END
```
Mark scheme: 1 mark for correct INPUT/OUTPUT, 1 mark for correct boundary logic (using ELSEIF
correctly avoids re-checking lower bounds — accept nested IF/ELSE too), 1 mark for all four
branches present, 1 mark for correct boundary values (80, 65, 50 as inclusive lower bounds).
Common error: writing `s >= 65 AND s < 80` when using ELSEIF is unnecessary (redundant condition,
not wrong, but loses no marks — just less elegant).
</details>

---

**Q3 (AO1, 3 marks).** Explain what a decision table is and describe **one** situation where using
one is preferable to writing nested `IF` statements.

<details><summary>Answer</summary>

A decision table is a table that lists all possible combinations of a set of conditions (each
condition being true/false) together with the action(s) to be taken for each combination. (1 mark)

It is preferable to nested `IF` statements when there are multiple (e.g. three) independent
conditions to check, because nested `IF` chains become deeply indented and hard to read/verify, and
it's easy to accidentally omit a combination; a decision table forces you to systematically list
all 2ⁿ combinations so none are missed. (2 marks — 1 for the "multiple conditions get hard to read"
point, 1 for the "systematic, avoids missing combinations" point)
</details>

---

**Q4 (AO3, 5 marks).** A vending machine dispenses a snack if: the user has inserted enough money
AND the selected slot is not empty. If money is insufficient, it should return the money and show
"Insufficient funds". If the slot is empty (but money was enough), it should return the money and
show "Out of stock". If both conditions fail, show "Out of stock" and return money (out-of-stock
takes priority in messaging).

Construct a decision table (2 conditions, 4 combinations) and pseudocode for this.

<details><summary>Answer</summary>

| Condition | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Enough money? | Y | Y | N | N |
| Slot has stock? | Y | N | Y | N |
| Dispense snack | X | | | |
| "Out of stock" + return money | | X | | X |
| "Insufficient funds" + return money | | | X | |

```
BEGIN
  INPUT enoughMoney, slotHasStock
  IF NOT slotHasStock THEN
    OUTPUT "Out of stock"
    RETURN money
  ELSEIF NOT enoughMoney THEN
    OUTPUT "Insufficient funds"
    RETURN money
  ELSE
    DISPENSE snack
  ENDIF
END
```

Mark scheme: 2 marks for a correct, fully-filled table (all 4 rules, correct actions); 1 mark for
correctly identifying that "out of stock" must be checked/prioritised per the question's tie-break
rule; 2 marks for correct pseudocode implementing the same logic (1 for structure, 1 for correct
condition ordering/negation).

Teaching point: this question tests whether students notice the tie-break rule stated in the
question (R4 = both fail → "out of stock" wins) — a classic way exam questions test careful reading.
</details>

---

**Q5 (AO1, 3 marks).** Give **three** benefits of decomposing a large problem into smaller modules
before writing code.

<details><summary>Answer</summary>

Any three of (1 mark each): easier to design and understand a smaller, focused sub-problem; each
module can be tested independently, making it easier to locate and fix errors; modules can be
reused in other parts of the program or in other programs; different people/teams can work on
different modules at the same time; easier to maintain and modify in future since changes are
localised to specific modules.
</details>

---

**Q6 (AO2/AO3, 6 marks — extended).** Design an algorithm (pseudocode or flowchart, your choice)
that reads in exam scores for a class one at a time (terminated by entering -1), and outputs the
number of students who passed (score ≥ 50) and the number who failed. State the control structure(s)
you used and justify your choice of loop type.

<details><summary>Answer</summary>

```
BEGIN
  passCount ← 0
  failCount ← 0
  INPUT score
  WHILE score <> -1
    IF score >= 50 THEN
      passCount ← passCount + 1
    ELSE
      failCount ← failCount + 1
    ENDIF
    INPUT score
  ENDWHILE
  OUTPUT passCount
  OUTPUT failCount
END
```

Justification: a `WHILE` loop (pre-tested) is appropriate because the number of scores is not known
in advance, and it's possible the very first input could be -1 (no scores at all) — a `WHILE` loop
correctly handles this by not executing the body at all, whereas a `REPEAT...UNTIL` would
incorrectly process at least one iteration even with no real data. (Accept a `REPEAT...UNTIL`
design too, provided the student explicitly discusses/handles the zero-scores edge case, e.g. by
checking the sentinel before adding to counts.)

Mark scheme: 2 marks for correct sentinel-controlled loop structure, 2 marks for correct
pass/fail counting logic, 2 marks for justification of loop type referencing the "may run zero
times" property.
</details>
