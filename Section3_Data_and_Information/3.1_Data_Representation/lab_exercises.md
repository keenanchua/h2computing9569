# Unit 3.1 — Lab Exercises

---

### Exercise 1 (Guided) — Convert by hand

Convert the following by hand, showing your working: (a) 45 (denary) to binary; (b) 11010 (binary)
to denary; (c) 200 (denary) to hexadecimal.

<details><summary>Solution</summary>

(a) 45 ÷2=22 r1, 22÷2=11 r0, 11÷2=5 r1, 5÷2=2 r1, 2÷2=1 r0, 1÷2=0 r1 → reading bottom-up: 101101

(b) 11010 = (1×16)+(1×8)+(0×4)+(1×2)+(0×1) = 16+8+0+2+0 = 26

(c) 200÷16=12 r8, 12÷16=0 r12(C) → reading bottom-up: C8
</details>

---

### Exercise 2 — Implement all four conversion functions

Implement `denary_to_binary`, `binary_to_denary`, `denary_to_hex`, `hex_to_denary` (from the
tutorial) and test each against Python's built-ins (`bin()`, `int(s,2)`, `hex()`, `int(s,16)`) for
at least 5 different values each.

<details><summary>Solution</summary>

```python
# (functions as in tutorial.md)
test_values = [0, 1, 15, 16, 255, 1000]
for v in test_values:
    assert denary_to_binary(v) == bin(v)[2:], v
    assert denary_to_hex(v) == hex(v)[2:].upper(), v
    assert binary_to_denary(denary_to_binary(v)) == v
    assert hex_to_denary(denary_to_hex(v)) == v
print("All conversions verified correct")
```
</details>

---

### Exercise 3 — Binary to hex shortcut

Write a function `binary_to_hex(binary_str)` that converts directly using the 4-bit grouping
shortcut (pad with leading zeros so the length is a multiple of 4, then convert each group of 4
bits to one hex digit), without going through denary as an intermediate step.

<details><summary>Solution</summary>

```python
def binary_to_hex(binary_str):
    # Pad on the left so length is a multiple of 4
    padding = (4 - len(binary_str) % 4) % 4
    padded = "0" * padding + binary_str

    hex_digits = "0123456789ABCDEF"
    result = ""
    for i in range(0, len(padded), 4):
        nibble = padded[i:i+4]
        value = int(nibble, 2)   # convert just this 4-bit group
        result += hex_digits[value]
    return result

print(binary_to_hex("101110101"))  # 175
print(binary_to_hex("11111111"))    # FF
```
</details>

---

### Exercise 4 (Independent) — Round-trip conversion program

Write a menu-driven program that lets a user choose a conversion direction (denary→binary,
binary→denary, denary→hex, hex→denary), input a value, and see the result — with input validation
(Unit 2.4) rejecting invalid digits for the chosen base.

*(No solution provided — self-check exercise combining Units 2.4 and 3.1.)*

---

### Exercise 5 (Independent, harder) — Two's complement (extension, beyond syllabus scope)

The syllabus only requires conversion of **positive** integers. As an optional extension (not
examinable under 9569, but useful general computing knowledge), research how negative integers are
represented in binary using two's complement, and implement a function that converts a negative
denary integer to its 8-bit two's complement binary representation.

*(No solution provided — explicitly an optional extension beyond the syllabus's examinable scope;
included for genuine interest/depth, not exam preparation.)*
