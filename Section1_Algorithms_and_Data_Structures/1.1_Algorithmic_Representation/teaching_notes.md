# Unit 1.1 — Teaching Notes

## Suggested pacing (for a class delivery, ~4–5 periods of 1hr)

1. **Period 1:** Pseudocode conventions + sequence/selection/iteration, with live coding of small
   examples on the board. End with Exercise 1–2.
2. **Period 2:** Flowcharts — symbols, rules (why decision boxes need 2 exits), converting between
   pseudocode and flowchart both directions. Exercise 2–3 in class.
3. **Period 3:** Decision tables — build up from 1 condition (trivial) to 2 to 3, showing the 2ⁿ
   pattern explicitly on the board. Exercise 3–4.
4. **Period 4:** Modular design/decomposition — use a relatable example (e.g. "plan a birthday
   party") before a computing one, to build intuition before formalising. Exercise 4.
5. **Period 5:** Consolidation + timed self-assessment (Q1–Q6), review common mistakes.

## Common student misconceptions

- **Decision box with one exit.** Students often draw a diamond with only one arrow leaving it
  (forgetting the "No" branch), especially when the "No" case is "do nothing." Emphasise: even
  "do nothing" needs a visible branch that rejoins the main flow.
- **Confusing `WHILE` and `REPEAT...UNTIL`.** Many students treat these as interchangeable. Drill
  the zero-iterations case explicitly (as in self_assessment Q6) — it's a favourite trick in exam
  questions.
- **Decision tables: missing combinations.** When conditions aren't independent in the student's
  head (e.g. they assume "if overdue then obviously has a type"), they under-populate the table.
  Have them count 2ⁿ *before* filling in actions, as a mechanical check.
- **Decomposition as "just splitting into functions."** Students often give a shallow answer like
  "so it's shorter" without linking to testability, reuse, or team collaboration — the actual
  mark points. Push them to always name a *reason*, not just describe the act of splitting.

## Board-work tips

- Draw flowcharts and decision tables from scratch in front of students rather than presenting them
  finished — the *process* of building a decision table row-by-row (binary counting pattern: from
  0/0/0 up to 1/1/1) is more instructive than the final artifact.
- When translating pseudocode ↔ flowchart, do it live both directions in the same lesson so
  students see it's a genuine equivalence, not two unrelated skills.

## Assessment/delivery notes

- If teaching this to a class, treat Exercise 6 (car park charge) as a short in-class
  problem-solving task with discussion of edge cases (0 hours — should this even be a valid input?
  exactly at the cap boundary) — this mirrors how 9569 exam questions often hide the real
  difficulty in boundary/edge cases rather than the main logic.
- Link forward explicitly to Unit 2.1–2.2: tell students that everything here becomes real Python
  syntax in the next unit, so investing in clean pseudocode habits now pays off directly.
