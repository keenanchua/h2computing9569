# Unit 1.2 — Teaching Notes

## Suggested pacing (~6 periods of 1hr)

1. **Period 1:** Insertion sort — trace by hand first (physical cards/tiles help), then pseudocode,
   then Python.
2. **Period 2:** Bubble sort — same sequence; discuss the early-exit optimisation as a "why bother"
   discussion (best case becomes O(n) with the flag).
3. **Period 3:** Quicksort — this is the hardest for most students because of recursion + in-place
   partitioning. Use a visual partitioning walkthrough (two pointers moving) before code.
4. **Period 4:** Merge sort — contrast directly against quicksort (divide-first vs partition-first,
   guaranteed vs variable worst case).
5. **Period 5:** Linear/binary/hash search — emphasise binary search's sorted-data precondition and
   hash's collision handling.
6. **Period 6:** Big-O comparison table + consolidation, timed self-assessment.

## Common student misconceptions

- **"Quicksort is always O(n log n)."** This is the single most common error — students memorise
  the average case and forget the worst case exists. Always ask "what input makes quicksort slow?"
  as a check question (answer: already-sorted/reverse-sorted data with naive pivot selection).
- **Binary search on unsorted data.** Some students apply binary search reflexively to any "search"
  question without checking the precondition. Make "is the array sorted?" a standing first
  question whenever search is mentioned.
- **Off-by-one errors in bubble/insertion sort loop bounds.** Very common when students write code
  from memory under time pressure. Have them trace the loop bounds against a small (n=3) example
  before trusting the general form.
- **Hash search: conflating average and worst case.** Students often state hash search is "always
  O(1)" — correct them by asking what happens if every key collides into the same bucket.

## Board-work tips

- For quicksort, physically act out partitioning with a row of numbered cards and two "pointers"
  (rulers or fingers) — students find the abstract array-index version much easier after seeing it
  physically.
- For merge sort, draw the recursion as an upside-down tree (divide going down, merge coming back
  up) — this visual maps directly to how students will later analyse recursive time complexity.

## Assessment/delivery notes

- Big-O questions are AO1 (recall) but comparison/justification questions (like self-assessment Q4
  and Q5) are AO2 — make sure students practice *justifying*, not just stating, complexities, since
  Paper 1 rewards explanation over bare answers.
- Link forward: these algorithms get implemented in real Python code in Unit 2.3 — if students
  struggled with the pseudocode here, revisit before moving on, since 2.3 assumes this is solid.
