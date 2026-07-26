# Unit 1.2 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers (see `00_Section_Overview.md`). Suggested timing:
~1.5 minutes per mark.

---

**Q1 (AO1, 2 marks).** Explain, using an example, how insertion sort works.

<details><summary>Answer</summary>

Insertion sort divides the array into a sorted section (initially just the first element) and an
unsorted section. It repeatedly takes the first element of the unsorted section and inserts it into
its correct position within the sorted section, shifting larger elements right to make room. (1
mark) Example: for [5, 2, 4]: start with [5] sorted; take 2, shift 5 right, insert 2 → [2, 5]; take
4, shift 5 right, insert 4 → [2, 4, 5]. (1 mark for correct worked example)
</details>

---

**Q2 (AO2, 4 marks).** Trace merge sort on the array `[8, 3, 5, 1]`, showing the divide steps down
to single elements and the merge steps back up.

<details><summary>Answer</summary>

Divide: [8,3,5,1] → [8,3] and [5,1] → [8],[3] and [5],[1]

Merge: [8],[3] → [3,8]; [5],[1] → [1,5]

Final merge: [3,8] and [1,5] → compare 3 vs 1 (take 1) → compare 3 vs 5 (take 3) → compare 8 vs 5
(take 5) → take remaining 8 → [1,3,5,8]

Mark scheme: 2 marks for correct divide steps, 2 marks for correct merge steps producing final
sorted array [1,3,5,8].
</details>

---

**Q3 (AO1, 3 marks).** State the worst-case time complexity, in Big-O notation, of: (a) bubble
sort, (b) merge sort, (c) binary search.

<details><summary>Answer</summary>

(a) O(n²)  (b) O(n log n)  (c) O(log n)  — 1 mark each.
</details>

---

**Q4 (AO1/AO2, 4 marks).** A student claims "Quicksort is always faster than merge sort because its
average time complexity is the same, O(n log n), but it needs less memory." Evaluate this claim,
referring to worst-case behaviour.

<details><summary>Answer</summary>

The claim is not fully correct. (1 mark) While quicksort's *average*-case time complexity is
O(n log n), matching merge sort, its *worst*-case time complexity is O(n²) — this occurs, for
example, when the input is already sorted (or reverse-sorted) and the pivot is chosen naively
(e.g. always the last element), leading to highly unbalanced partitions at every recursive step.
(2 marks) Merge sort guarantees O(n log n) even in the worst case, because it always splits the
array exactly in half regardless of the data's order. (1 mark) So quicksort is not "always" faster
— it depends on the input and pivot choice, though it is often faster in practice due to lower
constant-factor overhead. (Space-complexity discussion is outside this syllabus's assessed scope
but the time-complexity trade-off is the examinable point here.)
</details>

---

**Q5 (AO2, 3 marks).** A programmer wants to search for a specific student's record in an array of
10,000 records that is not sorted, and this search will only be performed once. Which search
algorithm should they use, and why? Would your answer change if the search needed to be performed
1,000 times?

<details><summary>Answer</summary>

For a single search on unsorted data: use linear search — O(n). (1 mark) Sorting first just to do
one binary search would cost O(n log n) for the sort alone, which is worse than a single O(n)
linear scan. (1 mark) If the search needs to be performed 1,000 times, it becomes worth sorting once
(O(n log n)) and then performing binary search (O(log n)) each time, since the one-time sorting cost
is amortised across many fast searches, giving a much better total cost than 1,000 linear searches.
(1 mark)
</details>

---

**Q6 (AO2/AO3, 6 marks — extended).** A hash table implementation stores student ID numbers, using
`hash(id) = id MOD 100` as the hash function, with 100 buckets (indices 0–99). (a) Explain what a
collision is in this context and give an example using two student IDs. (b) Describe one method to
handle collisions. (c) Explain why average-case lookup is O(1) but worst-case is not.

<details><summary>Answer</summary>

(a) A collision occurs when two different keys hash to the same bucket index. Example: IDs 1023
and 1123 both give `id MOD 100 = 23`, so both map to bucket 23. (2 marks: 1 for definition, 1 for
valid example)

(b) Chaining: each bucket holds a list (or linked list) of all records that hash to that index; on
a collision, the new record is simply appended to that bucket's list. (Accept open addressing:
probe to the next available bucket instead.) (2 marks)

(c) With a good hash function and a low load factor (few records per bucket on average), each
bucket typically holds very few (often 0 or 1) items, so lookup is close to a single direct-index
access — O(1) on average. However, in the worst case, many keys could collide into the same bucket
(e.g. if IDs are not well distributed by the hash function, or the table is overloaded), turning
that bucket into a list that must be searched linearly — degrading to O(n) in the extreme case
where all keys hash to one bucket. (2 marks)
</details>
