# Unit 2.4 — Teaching Notes

## Suggested pacing (~4 periods of 1hr)

1. **Period 1:** Validation vs verification, the five validation techniques with examples.
2. **Period 2:** Error types (syntax/logic/runtime) — use deliberately broken code snippets as
   spot-the-error activities.
3. **Period 3:** Test case design — normal/abnormal/extreme, boundary testing on both sides.
4. **Period 4:** Combine into full validation-function-plus-test-table exercises; consolidation.

## Common student misconceptions

- **"Validation means the data is correct."** This is the single most important distinction to
  drill — validation only checks plausibility. Use a concrete counter-example repeatedly (e.g. a
  valid-looking age of "25" that's actually a typo for "52") until it sticks.
- **Only testing one side of a boundary.** Students will test that 100 is valid for a 0–100 range
  but forget to test that 101 is invalid — treat "did you test both sides of every boundary?" as a
  standing checklist item.
- **Misclassifying error types by symptom rather than cause.** Students often call any error that
  "shows up when I run the program" a runtime error, even if it's really a logic error that just
  happens to produce visibly wrong output rather than a crash. Reinforce: syntax = never runs;
  logic = runs, wrong result; runtime = runs, then crashes partway through.
- **Under-designing test tables.** Students often submit only 2–3 test cases when a boundary-value
  table for a single range check genuinely needs 5–7 to be thorough (as in self-assessment Q5).

## Board-work tips

- For error types, keep a running "gallery" on the board/slide across the unit — as new example bugs
  come up in any unit's lab exercises, briefly classify them as syntax/logic/runtime to reinforce
  the taxonomy continuously rather than only in this unit's dedicated lessons.
- For test case tables, always build them as an actual table on the board (not a list) — the
  columns (test #, type, input, expected result) mirror exactly what Paper 1 answers expect, so
  practising the format itself has exam value.

## Assessment/delivery notes

- This unit is frequently under-revised by students because it feels "less technical" than
  algorithms — but it is heavily represented in Paper 1 written questions and often appears
  embedded inside otherwise-algorithmic questions (e.g. "design test cases for the sort function you
  just wrote"). Treat it as cross-cutting, not a standalone topic to be studied once and forgotten.
- Link forward: Unit 4.2 (web applications) will require validating web form input — remind
  students these same techniques transfer directly.
