# Unit 2.2 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Distinguish between a function and a procedure, giving an example of each.

<details><summary>Answer</summary>

A function performs a computation and returns a value to the caller (e.g. `calculate_average`
returning a number). A procedure performs an action (such as displaying output) without necessarily
returning a meaningful value (e.g. `display_report` printing to the screen). (1 mark for correct
distinction, 1 mark for valid examples)
</details>

---

**Q2 (AO2, 4 marks).** Trace the following recursive function call `power(2, 4)` step by step and
state the final result.

```python
def power(base, exponent):
    if exponent == 0:
        return 1
    return base * power(base, exponent - 1)
```

<details><summary>Answer</summary>

```
power(2, 4) = 2 * power(2, 3)
            = 2 * (2 * power(2, 2))
            = 2 * (2 * (2 * power(2, 1)))
            = 2 * (2 * (2 * (2 * power(2, 0))))
            = 2 * (2 * (2 * (2 * 1)))
            = 2 * 2 * 2 * 2 = 16
```
Final result: 16. Mark scheme: 1 mark for correctly identifying the base case triggers at
exponent=0, 2 marks for correct unwinding of the multiplication chain, 1 mark for correct final
answer (16).
</details>

---

**Q3 (AO1, 3 marks).** State two conditions every correctly-designed recursive function must
satisfy, and explain what happens if one of them is missing.

<details><summary>Answer</summary>

(1) A base case that stops the recursion without making a further recursive call. (2) A recursive
case that moves the problem measurably closer to the base case with each call. (2 marks — 1 each)
If the base case is missing (or unreachable), the function will call itself indefinitely, leading
to infinite recursion, and typically a "stack overflow" / "maximum recursion depth exceeded" error
as the call stack keeps growing until the system runs out of resources to track further calls. (1
mark)
</details>

---

**Q4 (AO2, 4 marks).** Write a function `count_vowels(s)` that returns the number of vowels
(a, e, i, o, u — case-insensitive) in a string, using a `for` loop and appropriate library string
functions.

<details><summary>Answer</summary>

```python
def count_vowels(s):
    vowels = "aeiou"
    count = 0
    for char in s.lower():
        if char in vowels:
            count += 1
    return count

print(count_vowels("Computing"))  # 3 (o, u, i)
```
Mark scheme: 1 mark for correct loop structure, 1 mark for case-insensitivity handling (e.g.
`.lower()`), 1 mark for correct vowel-membership check, 1 mark for correct return.
</details>

---

**Q5 (AO2/AO3, 6 marks — extended).** Explain why the recursive Fibonacci function
`fib(n) = fib(n-1) + fib(n-2)` is inefficient for larger values of n, referring to repeated
computation. Then rewrite it as an iterative function that avoids this inefficiency, and state its
time complexity.

<details><summary>Answer</summary>

The naive recursive Fibonacci re-computes the same sub-problems many times — for example, computing
`fib(5)` requires computing `fib(3)` twice and `fib(2)` three times, and this duplication grows
exponentially as n increases, since each call branches into two further calls. This gives an
exponential (roughly O(2ⁿ)) time complexity, which becomes impractically slow for even moderately
large n. (3 marks: 1 for identifying repeated sub-computation, 1 for a concrete example, 1 for
naming the exponential growth)

```python
def fib_iterative(n):
    if n <= 1:
        return n
    prev, curr = 0, 1
    for _ in range(2, n + 1):
        prev, curr = curr, prev + curr
    return curr

print(fib_iterative(10))  # 55
```
This iterative version computes each Fibonacci number exactly once in a single pass, giving O(n)
time complexity — a significant improvement over the recursive version's exponential time. (3
marks: 2 for correct iterative implementation, 1 for correct complexity statement)
</details>
