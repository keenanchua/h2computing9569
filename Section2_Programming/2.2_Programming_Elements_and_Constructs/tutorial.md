# Unit 2.2 — Programming Elements and Constructs

**Syllabus refs:** 2.2.1–2.2.7
**Learning outcome:** Use programming language elements and constructs to write recursive and
non-recursive programs.

## 1. Data types and arrays (2.2.1)

Fundamental types: integer, real (float), char, string, Boolean.

```python
age = 17            # integer
height = 1.72        # real
grade = 'A'          # char (Python has no separate char type — a string of length 1)
name = "Alex"        # string
is_passing = True    # Boolean
```

Arrays (Python: lists) — 1D and 2D:

```python
scores = [65, 72, 58, 90]              # 1D array
grid = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]  # 2D array (list of lists)

print(scores[2])       # 58 — indexing is zero-based
print(grid[1][2])      # 6 — row 1, column 2
```

## 2. Common library functions (2.2.2)

```python
# I/O
name = input("Enter name: ")
print("Hello,", name)

# String functions
s = "Computing"
print(len(s))          # 9
print(s.upper())        # COMPUTING
print(s[0:4])            # Comp (slicing)
print(s.find("put"))     # index of substring

# Mathematical functions
import math
print(abs(-5))           # 5
print(round(3.678, 2))    # 3.68
print(math.sqrt(16))       # 4.0
print(max(3, 7, 2), min(3, 7, 2))  # 7 2
```

## 3. Fundamental programming constructs (2.2.3)

- **Sequence**: statements executed in written order.
- **Selection**: `if / elif / else`.
- **Iteration**: `for` (count-controlled) and `while` (condition-controlled).

```python
for i in range(5):        # count-controlled: runs exactly 5 times, i = 0..4
    print(i)

count = 0
while count < 5:            # condition-controlled: may run 0+ times
    print(count)
    count += 1
```

## 4. Functions and procedures (2.2.4)

Functions return a value; procedures (in Python, functions with no `return`, or returning `None`)
perform an action. Both support modular design (Unit 1.1.5) in real code.

```python
def calculate_average(scores):   # function — returns a value
    return sum(scores) / len(scores)

def display_report(name, average):  # procedure — performs an action, no meaningful return
    print(f"{name}'s average is {average:.1f}")

avg = calculate_average([70, 80, 90])
display_report("Alex", avg)
```

## 5. Recursion (2.2.5, 2.2.6, 2.2.7)

A recursive function calls itself with a smaller version of the problem, until reaching a **base
case** that stops the recursion. Every recursive function needs: (a) a base case, (b) a recursive
case that moves toward the base case.

```python
def factorial(n):
    if n == 0:                 # base case
        return 1
    else:
        return n * factorial(n - 1)   # recursive case
```

**Tracing recursion** (2.2.6) — for `factorial(4)`:
```
factorial(4) = 4 * factorial(3)
             = 4 * (3 * factorial(2))
             = 4 * (3 * (2 * factorial(1)))
             = 4 * (3 * (2 * (1 * factorial(0))))
             = 4 * (3 * (2 * (1 * 1)))
             = 4 * (3 * (2 * 1))
             = 4 * (3 * 2)
             = 4 * 6
             = 24
```

**Stacks in recursion (2.2.7):** each recursive call is pushed onto the *call stack* — the system
remembers where to "return to" after each call completes, exactly like the stack data structure
from Unit 1.3. When `factorial(0)` returns, the stack unwinds (pops) back up through each waiting
call, multiplying as it goes. This is why deep, unbounded recursion can cause a "stack overflow" —
too many nested calls waiting on the stack at once.

## Common pitfalls

- Recursive function with no base case (or an unreachable one) → infinite recursion → crash.
- Confusing `for` and `while` — using `while` where the repeat count is actually already known
  (should use `for`), or vice versa.
- Forgetting Python is 0-indexed when working with 2D arrays — a frequent source of off-by-one
  errors when translating pseudocode (which may use 1-indexing) to Python.
- Writing a function that both `print`s its result *and* returns it inconsistently across a
  program — decide whether a piece of logic is a function (returns) or procedure (acts/displays)
  and keep it consistent.
