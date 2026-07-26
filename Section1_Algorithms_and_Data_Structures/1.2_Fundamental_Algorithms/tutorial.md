# Unit 1.2 — Fundamental Algorithms

**Syllabus refs:** 1.2.1–1.2.5
**Learning outcome:** Understand and explain sort/search algorithms; compare efficiencies using
Big-O (worst case, time only — space complexity excluded).

## 1. Sort algorithms (1.2.1, 1.2.2)

### Insertion sort
Idea: build up a sorted section at the front of the array one element at a time, inserting each new
element into its correct position among those already sorted.

```
FOR i ← 1 TO n-1
  key ← A[i]
  j ← i - 1
  WHILE j >= 0 AND A[j] > key
    A[j+1] ← A[j]
    j ← j - 1
  ENDWHILE
  A[j+1] ← key
ENDFOR
```
Trace on [5, 2, 4, 6, 1, 3]: sorted section grows [5] → [2,5] → [2,4,5] → [2,4,5,6] → [1,2,4,5,6] →
[1,2,3,4,5,6]. Good for nearly-sorted data; simple to implement.

### Bubble sort
Idea: repeatedly step through the array, swapping adjacent elements that are out of order; largest
unsorted element "bubbles" to the end each pass.

```
FOR i ← 0 TO n-2
  FOR j ← 0 TO n-2-i
    IF A[j] > A[j+1] THEN
      SWAP A[j], A[j+1]
    ENDIF
  ENDFOR
ENDFOR
```
Optional optimisation examiners like to see: a flag to stop early if no swaps occur in a pass
(array is already sorted).

### Quicksort
Idea: pick a pivot, partition the array so smaller elements are left of the pivot and larger are
right, then recursively sort each side.

```
PROCEDURE Quicksort(A, low, high)
  IF low < high THEN
    pivotIndex ← Partition(A, low, high)
    Quicksort(A, low, pivotIndex - 1)
    Quicksort(A, pivotIndex + 1, high)
  ENDIF
ENDPROCEDURE
```
Partition typically picks the last element as pivot and swaps elements less than it to the left
side. Worst case (already sorted array with a poor pivot choice) degrades to O(n²); average case is
O(n log n).

### Merge sort
Idea: divide the array in half recursively until each piece has 1 element (trivially sorted), then
merge sorted halves back together in order.

```
PROCEDURE MergeSort(A)
  IF length(A) > 1 THEN
    mid ← length(A) / 2
    left ← MergeSort(A[0:mid])
    right ← MergeSort(A[mid:end])
    RETURN Merge(left, right)
  ELSE
    RETURN A
  ENDIF
ENDPROCEDURE
```
Guaranteed O(n log n) even in the worst case, at the cost of needing extra space for merging
(space complexity is excluded from this syllabus, but worth knowing conceptually).

## 2. Search algorithms (1.2.3, 1.2.4)

### Linear search
Check each element in turn until found or the list ends. Works on unsorted data. O(n) worst case.

```
FOR i ← 0 TO n-1
  IF A[i] = target THEN
    RETURN i
  ENDIF
ENDFOR
RETURN -1
```

### Binary search
Requires a **sorted** array. Repeatedly halve the search range by comparing the target to the
middle element.

```
low ← 0
high ← n-1
WHILE low <= high
  mid ← (low + high) / 2   (integer division)
  IF A[mid] = target THEN
    RETURN mid
  ELSEIF A[mid] < target THEN
    low ← mid + 1
  ELSE
    high ← mid - 1
  ENDIF
ENDWHILE
RETURN -1
```
O(log n) worst case — dramatically faster than linear search for large sorted datasets.

### Hash table search
Idea: use a hash function to map a key directly to an index (bucket) in an array, giving O(1)
average-case lookup. Collisions (two keys hashing to the same index) are handled via techniques
like chaining (each bucket holds a list) or open addressing (probe for the next free slot).
Worst case (many collisions) can degrade to O(n), but average case is O(1) — a key point examiners
test: "why is hash search usually fast but not guaranteed to be?"

## 3. Big-O comparison (1.2.5) — worst-case time complexity only

| Algorithm | Worst-case time |
|---|---|
| Insertion sort | O(n²) |
| Bubble sort | O(n²) |
| Quicksort | O(n²) |
| Merge sort | O(n log n) |
| Linear search | O(n) |
| Binary search | O(log n) |
| Hash table search | O(n) worst case (O(1) average) |

Key exam point: quicksort's *average* case is O(n log n), same as merge sort, but its *worst* case
is O(n²) (e.g. already-sorted input with naive pivot choice) — merge sort guarantees O(n log n)
regardless. Students should be able to explain *why*, not just recite the table.

## Common pitfalls

- Confusing bubble sort's nested-loop bound (off-by-one in the inner loop range).
- Forgetting binary search requires sorted input — a classic "explain why this fails" question.
- Saying quicksort is "always" O(n log n) — it is the average case, not worst case.
- Mixing up hash search's average vs worst case complexity.
