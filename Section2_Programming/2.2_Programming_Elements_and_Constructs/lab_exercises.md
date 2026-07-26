# Unit 2.2 — Lab Exercises

---

### Exercise 1 (Guided) — 2D array processing

Given a 3x3 grid of exam scores (`grid = [[65,70,80],[90,55,60],[75,85,95]]`), write a function that
returns the average score of the entire grid.

<details><summary>Solution</summary>

```python
def average_of_grid(grid):
    total = 0
    count = 0
    for row in grid:
        for value in row:
            total += value
            count += 1
    return total / count

grid = [[65, 70, 80], [90, 55, 60], [75, 85, 95]]
print(average_of_grid(grid))  # 75.0
```
</details>

---

### Exercise 2 — Functions vs procedures

Write (a) a function `is_prime(n)` that returns `True`/`False`, and (b) a procedure
`display_primes_up_to(n)` that uses `is_prime` to print all primes up to `n`.

<details><summary>Solution</summary>

```python
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

def display_primes_up_to(n):
    for number in range(2, n + 1):
        if is_prime(number):
            print(number)

display_primes_up_to(20)  # 2 3 5 7 11 13 17 19
```
</details>

---

### Exercise 3 — Recursive vs iterative

Write both a recursive and an iterative version of a function that sums the integers from 1 to n.
Trace the recursive version by hand for n=4 before running it.

<details><summary>Solution</summary>

```python
def sum_recursive(n):
    if n == 0:
        return 0
    return n + sum_recursive(n - 1)

def sum_iterative(n):
    total = 0
    for i in range(1, n + 1):
        total += i
    return total

print(sum_recursive(4))  # 10
print(sum_iterative(4))  # 10
```
Trace: sum_recursive(4) = 4 + sum_recursive(3) = 4 + (3 + sum_recursive(2))
= 4 + (3 + (2 + sum_recursive(1))) = 4 + (3 + (2 + (1 + sum_recursive(0))))
= 4 + (3 + (2 + (1 + 0))) = 4 + 3 + 2 + 1 = 10
</details>

---

### Exercise 4 — Recursive Fibonacci with tracing

Implement a recursive Fibonacci function (`fib(0)=0, fib(1)=1, fib(n)=fib(n-1)+fib(n-2)`). Trace
the calls made for `fib(4)` as a call tree (write out every call made, including repeated ones).

<details><summary>Solution</summary>

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(4))  # 3
```
Call tree for fib(4):
```
fib(4)
├── fib(3)
│   ├── fib(2)
│   │   ├── fib(1) → 1
│   │   └── fib(0) → 0
│   └── fib(1) → 1
└── fib(2)
    ├── fib(1) → 1
    └── fib(0) → 0
```
Total: fib(4) = (fib(2)+fib(1)) + fib(2) = ((1+0)+1) + (1+0) = 2+1 = 3. Discussion point: notice
`fib(2)` and `fib(1)` are computed multiple times — this naive recursion is inefficient (exponential
time) compared to an iterative approach.
</details>

---

### Exercise 5 (Independent) — Choose the right loop

For each scenario, decide whether `for` or `while` is more appropriate, and implement it: (a) print
the first 10 square numbers; (b) keep asking the user for a positive number until they enter one.

<details><summary>Solution</summary>

```python
# (a) for — count known in advance
for i in range(1, 11):
    print(i ** 2)

# (b) while — repetition depends on a condition, count unknown in advance
number = int(input("Enter a positive number: "))
while number <= 0:
    number = int(input("Invalid. Enter a positive number: "))
print("You entered:", number)
```
</details>

---

### Exercise 6 (Independent, harder) — Recursion and the call stack

Write a recursive function to reverse a string (no using Python's built-in slicing shortcut
`s[::-1]` — implement the recursive logic yourself). Then explain, in your own words, how the call
stack is used to "remember" each partial result until the base case is reached.

*(No solution code provided — self-check. Hint: base case is an empty or single-character string;
recursive case combines the last character with the reversal of the rest.)*
