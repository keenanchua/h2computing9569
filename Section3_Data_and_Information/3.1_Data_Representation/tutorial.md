# Unit 3.1 — Data Representation

**Syllabus refs:** 3.1.1–3.1.2
**Learning outcome:** Represent data in binary/hexadecimal; write programs to convert positive
integers between denary, binary and hexadecimal.

## 1. Why different bases? (3.1.1)

- **Denary (base 10)**: the number system humans use day to day, digits 0–9.
- **Binary (base 2)**: what computers natively use, digits 0–1 — each digit is a "bit," directly
  matching the on/off states of electronic circuits.
- **Hexadecimal (base 16)**: digits 0–9 then A–F (representing 10–15) — used as a compact,
  human-friendly shorthand for binary, since each hex digit maps exactly to 4 bits (a "nibble").

### Denary to binary
Repeatedly divide by 2, recording remainders, then read remainders bottom-to-top.

```
23 ÷ 2 = 11 remainder 1
11 ÷ 2 = 5  remainder 1
5  ÷ 2 = 2  remainder 1
2  ÷ 2 = 1  remainder 0
1  ÷ 2 = 0  remainder 1

Reading remainders bottom to top: 10111
So 23 (denary) = 10111 (binary)
```

### Binary to denary
Multiply each bit by its place value (powers of 2 from the right, starting at 2⁰) and sum.

```
10111 = (1×16) + (0×8) + (1×4) + (1×2) + (1×1) = 16+0+4+2+1 = 23
```

### Denary to hexadecimal
Repeatedly divide by 16, recording remainders (converting remainders ≥10 to A–F).

```
430 ÷ 16 = 26 remainder 14 (E)
26  ÷ 16 = 1  remainder 10 (A)
1   ÷ 16 = 0  remainder 1

Reading bottom to top: 1AE
So 430 (denary) = 1AE (hexadecimal)
```

### Hexadecimal to denary
Multiply each hex digit by its place value (powers of 16) and sum.

```
1AE = (1×256) + (10×16) + (14×1) = 256+160+14 = 430
```

### Binary ↔ hexadecimal (the shortcut)
Since 16 = 2⁴, each hex digit corresponds to exactly 4 binary bits — group binary digits into 4s
(from the right) and convert each group independently.

```
Binary: 1 0111 0101   → pad to full nibbles: 0001 0111 0101
Hex digit per nibble:    1    7    5
So binary 101110101 = hex 175
```

## 2. Writing conversion programs (3.1.2)

```python
def denary_to_binary(n):
    if n == 0:
        return "0"
    bits = ""
    while n > 0:
        bits = str(n % 2) + bits
        n = n // 2
    return bits

def binary_to_denary(binary_str):
    value = 0
    for bit in binary_str:
        value = value * 2 + int(bit)
    return value

def denary_to_hex(n):
    if n == 0:
        return "0"
    hex_digits = "0123456789ABCDEF"
    result = ""
    while n > 0:
        result = hex_digits[n % 16] + result
        n = n // 16
    return result

def hex_to_denary(hex_str):
    hex_digits = "0123456789ABCDEF"
    value = 0
    for char in hex_str.upper():
        value = value * 16 + hex_digits.index(char)
    return value

print(denary_to_binary(23))    # 10111
print(binary_to_denary("10111"))  # 23
print(denary_to_hex(430))         # 1AE
print(hex_to_denary("1AE"))        # 430
```

Note: Python also has built-ins (`bin()`, `hex()`, `int(s, 2)`, `int(s, 16)`) which are useful for
checking your own implementation's correctness, but the syllabus expects you to be able to
*implement* the conversion algorithm yourself, not just call a library function.

## Common pitfalls

- Reading remainders top-to-bottom instead of bottom-to-top (must reverse the order collected).
- Forgetting to pad binary digits to a multiple of 4 before grouping for hex conversion.
- Mixing up place values — binary place values are powers of 2 (1,2,4,8,16,32...), hex place values
  are powers of 16 (1,16,256,4096...) — a common slip is applying the wrong base's place values.
- Off-by-one in hex digit mapping (forgetting A=10, not 9, and F=15, not 16).
