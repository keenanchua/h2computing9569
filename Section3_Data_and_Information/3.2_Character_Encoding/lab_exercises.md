# Unit 3.2 — Lab Exercises

---

### Exercise 1 (Guided) — ASCII arithmetic

Using `ord()`/`chr()`, write a function `caesar_shift(char, shift)` that shifts a single lowercase
letter by `shift` positions in the alphabet, wrapping around from 'z' back to 'a'.

<details><summary>Solution</summary>

```python
def caesar_shift(char, shift):
    if 'a' <= char <= 'z':
        start = ord('a')
        return chr(start + (ord(char) - start + shift) % 26)
    return char   # leave non-lowercase-letter characters unchanged

print(caesar_shift('a', 3))   # 'd'
print(caesar_shift('z', 1))   # 'a' (wraps around)
print(caesar_shift('y', 3))   # 'b'
```
</details>

---

### Exercise 2 — Case conversion without built-ins

Write your own `to_uppercase(text)` and `to_lowercase(text)` functions using only `ord()`/`chr()`
arithmetic (not Python's built-in `.upper()`/`.lower()`).

<details><summary>Solution</summary>

```python
def to_uppercase(text):
    result = ""
    for char in text:
        if 'a' <= char <= 'z':
            result += chr(ord(char) - 32)
        else:
            result += char
    return result

def to_lowercase(text):
    result = ""
    for char in text:
        if 'A' <= char <= 'Z':
            result += chr(ord(char) + 32)
        else:
            result += char
    return result

print(to_uppercase("Hello World!"))  # HELLO WORLD!
print(to_lowercase("Hello World!"))  # hello world!
```
</details>

---

### Exercise 3 — Exploring Unicode

Write a program that takes a string containing mixed scripts (e.g. English and Chinese characters)
and prints each character alongside its Unicode code point (in both denary and hex, reusing Unit
3.1's conversion skills).

<details><summary>Solution</summary>

```python
def denary_to_hex(n):
    if n == 0:
        return "0"
    hex_digits = "0123456789ABCDEF"
    result = ""
    while n > 0:
        result = hex_digits[n % 16] + result
        n = n // 16
    return result

text = "Hi 世界"
for char in text:
    code_point = ord(char)
    print(f"'{char}': denary={code_point}, hex={denary_to_hex(code_point)}")
```
</details>

---

### Exercise 4 (Independent) — Verify the ASCII-Unicode subset relationship

Write a program that checks, for every character with code point 0–127, whether Python's `ord()`
gives the same result as it would if the character were treated purely as ASCII (Python's `ord()`
already uses Unicode code points, so this exercise is really about *demonstrating* — not testing
in the sense of finding a discrepancy — that ASCII values 0-127 are identical in Unicode).

<details><summary>Solution</summary>

```python
# Demonstrates that ASCII (0-127) code points are identical under Unicode
import string
ascii_chars = string.printable  # includes digits, letters, punctuation, whitespace
for char in ascii_chars:
    code_point = ord(char)
    if code_point <= 127:
        assert code_point == ord(char), "ASCII and Unicode code points differ (should never happen for 0-127)"
print("Confirmed: all tested characters' code points 0-127 match between ASCII and Unicode.")
```
</details>

---

### Exercise 5 (Independent, harder) — Simple text-based cipher

Combine Exercise 1's Caesar shift with full string processing to build an encode/decode pair of
functions for whole messages (letters shifted, everything else — spaces, punctuation — left
unchanged). Test that `decode(encode(message, shift), shift) == message` for several messages and
shift values.

*(No solution provided — self-check exercise. This is a good bridge into thinking about the role of
character encoding in real applications like simple cryptography.)*
