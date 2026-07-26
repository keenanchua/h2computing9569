# Unit 1.2 — Lab Exercises

---

### Exercise 1 (Guided) — Trace insertion sort by hand

Trace insertion sort on `[9, 4, 7, 2, 8]`, showing the array state after each pass (after each `i`
in the outer loop completes).

<details><summary>Solution</summary>

- Start: [9, 4, 7, 2, 8]
- After i=1 (insert 4): [4, 9, 7, 2, 8]
- After i=2 (insert 7): [4, 7, 9, 2, 8]
- After i=3 (insert 2): [2, 4, 7, 9, 8]
- After i=4 (insert 8): [2, 4, 7, 8, 9]
</details>

---

### Exercise 2 — Implement bubble sort in Python

Implement bubble sort with the early-exit optimisation (stop if a pass makes no swaps). Test with
`[5, 1, 4, 2, 8]` and an already-sorted list `[1, 2, 3, 4, 5]` — confirm the optimised version does
fewer passes on the sorted list.

<details><summary>Solution</summary>

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        swapped = False
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
    return arr

print(bubble_sort([5, 1, 4, 2, 8]))
print(bubble_sort([1, 2, 3, 4, 5]))  # exits after first pass, no swaps
```
</details>

---

### Exercise 3 — Implement binary search and test its precondition

Implement binary search in Python. Then write a short test that shows what happens if you run it on
an **unsorted** array — demonstrate with an example where it gives a wrong/missed result.

<details><summary>Solution</summary>

```python
def binary_search(arr, target):
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

# Correct use: sorted array
print(binary_search([1, 3, 5, 7, 9, 11], 7))  # 3

# Misuse: unsorted array can miss an existing element
unsorted = [8, 1, 23, 4, 9, 2]
print(binary_search(unsorted, 4))  # likely -1, even though 4 is present at index 3
```
Discussion: binary search's halving logic assumes sorted order to decide which half to discard;
on unsorted data that assumption is invalid, so it can discard the half that actually contains the
target.
</details>

---

### Exercise 4 — Implement quicksort (recursive)

Implement quicksort using last-element-as-pivot partitioning. Trace it on `[3, 6, 2, 7, 1]` showing
the pivot and partition result at the top level of recursion only.

<details><summary>Solution</summary>

```python
def quicksort(arr, low, high):
    if low < high:
        pivot_index = partition(arr, low, high)
        quicksort(arr, low, pivot_index - 1)
        quicksort(arr, pivot_index + 1, high)

def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1

data = [3, 6, 2, 7, 1]
quicksort(data, 0, len(data) - 1)
print(data)
```
Trace at top level: pivot = 1 (last element). All other elements (3,6,2,7) are > 1, so none swap
left; pivot ends up at index 0. Partition result: `[1, 6, 2, 7, 3]` with pivotIndex = 0 — recursion
then continues on `[6, 2, 7, 3]` (indices 1–4).
</details>

---

### Exercise 5 (Independent) — Big-O identification

For each snippet below, state the worst-case time complexity in Big-O notation and justify briefly:

(a) A single loop `FOR i ← 0 TO n-1` with constant work inside.
(b) A nested loop, both `FOR i` and `FOR j` running 0 to n-1.
(c) Binary search on a sorted array of size n.
(d) A hash table lookup, assuming a well-designed hash function and low load factor.

<details><summary>Solution</summary>

(a) O(n) — single pass proportional to input size.
(b) O(n²) — inner loop runs n times for each of n outer iterations.
(c) O(log n) — search space halves each comparison.
(d) O(1) average case — direct index computation via hash function (though worst case with many
collisions is O(n), which should be mentioned as a caveat).
</details>

---

### Exercise 6 (Independent, harder) — Compare and justify

You have a dataset of 1 million *unsorted* student records that must be searched by ID **repeatedly**
(many searches will be performed against the same dataset). Would you use linear search directly,
or sort first and then use binary search? Justify quantitatively using Big-O, considering that
sorting is a one-time cost but searching happens many times.

*(No solution provided — this is a self-check discussion exercise. A strong answer should note: one
sort (O(n log n)) then many O(log n) searches beats many O(n) linear searches once the number of
searches is large enough to amortise the sort cost — a genuine trade-off analysis, not just "binary
is always better.")*
