# Unit 2.2 — Teaching Notes

## Suggested pacing (~6 periods of 1hr)

1. **Period 1:** Data types + 1D/2D arrays, with plenty of indexing practice (0-based indexing is
   the biggest early stumbling block).
2. **Period 2:** Library functions (string, math, I/O) — a scavenger-hunt style exercise works well
   ("find the function that does X in the Python docs").
3. **Period 3:** Control constructs — sequence/selection/iteration, `for` vs `while` decision
   practice.
4. **Period 4:** Functions vs procedures, parameter passing, return values.
5. **Period 5:** Recursion introduction — base case/recursive case, tracing by hand before running
   code.
6. **Period 6:** Recursion + call stack connection back to Unit 1.3; consolidation and
   self-assessment.

## Common student misconceptions

- **0-indexing errors**, especially in 2D arrays — students count rows/columns as 1-based out of
  habit from pseudocode. Drill this explicitly with grid diagrams labelled from index 0.
- **"For loops are just for counting."** Students under-use `for` for iterating directly over
  collections (`for row in grid`) and instead default to index-based loops even when unnecessary —
  show both styles and when each is clearer.
- **Recursion without a base case.** The most common recursion bug by far. Make "what's your base
  case?" the first question you ask whenever a student proposes a recursive solution.
- **Believing recursion is always less efficient / always more efficient.** Use the Fibonacci
  example (self-assessment Q5) to show recursion *can* be inefficient due to repeated
  sub-computation — but this isn't inherent to recursion itself, it's specific to this
  formulation (contrast briefly with well-designed recursive algorithms like merge sort from
  Unit 1.2, which don't suffer this problem).

## Board-work tips

- For recursion, always draw the call stack growing (as a vertical stack of boxes) and then
  unwinding, in sync with tracing the code — this is the single highest-value visual for this
  topic, and ties directly back to the stack data structure from Unit 1.3.
- Use the Fibonacci call tree (lab Exercise 4) as a board diagram — physically crossing out
  repeated `fib(2)`/`fib(1)` calls makes the inefficiency argument concrete rather than abstract.

## Assessment/delivery notes

- This unit is foundational for Unit 2.3 (implementing Section 1's algorithms) — do not move on
  until students can confidently trace recursive calls by hand, since quicksort and merge sort
  (Unit 1.2/2.3) are both recursive.
- Recursion tracing questions (self-assessment Q2) are a very common AO2 question type in this
  syllabus's style — prioritise practice here over additional recursive coding exercises if time
  is short.
