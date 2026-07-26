# Unit 3.1 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO2, 2 marks).** Convert 58 (denary) to binary, showing your working.

<details><summary>Answer</summary>

58÷2=29 r0, 29÷2=14 r1, 14÷2=7 r0, 7÷2=3 r1, 3÷2=1 r1, 1÷2=0 r1 → reading bottom-up: 111010
(1 mark for correct method/working shown, 1 mark for correct final answer 111010)
</details>

---

**Q2 (AO2, 2 marks).** Convert 11001 (binary) to hexadecimal, showing your working.

<details><summary>Answer</summary>

Pad to full nibbles: 0001 1001 → 1 (0001) and 9 (1001) → hexadecimal: 19
(Alternative correct method: convert to denary first — 11001 = 16+8+1 = 25, then 25÷16=1 r9 → 19
— either method earns full marks.) 1 mark for correct method, 1 mark for correct answer (19).
</details>

---

**Q3 (AO1, 2 marks).** Explain why hexadecimal is a convenient shorthand for binary values.

<details><summary>Answer</summary>

Because 16 = 2⁴, each hexadecimal digit corresponds to exactly 4 binary bits, so a binary number can
be converted to a much shorter hexadecimal representation by grouping bits into 4s and converting
each group independently — this makes long binary values (e.g. memory addresses) more compact and
readable for humans. (2 marks: 1 for the 16=2⁴ relationship, 1 for the readability/compactness
benefit)
</details>

---

**Q4 (AO2, 4 marks).** Write pseudocode for a function that converts a positive denary integer to
its binary representation, without using any built-in conversion function.

<details><summary>Answer</summary>

```
FUNCTION DenaryToBinary(n)
  IF n = 0 THEN
    RETURN "0"
  ENDIF
  bits ← ""
  WHILE n > 0
    bits ← STR(n MOD 2) + bits
    n ← n DIV 2
  ENDWHILE
  RETURN bits
ENDFUNCTION
```
Mark scheme: 1 mark for correct loop condition, 1 mark for correct use of MOD to get each bit, 1
mark for correct use of integer division (DIV) to reduce n, 1 mark for building the result string in
the correct order (prepending, not appending).
</details>

---

**Q5 (AO2/AO3, 5 marks — extended).** A programmer wants to convert hexadecimal colour codes (e.g.
"FF" representing 255) to denary in a Python program. Write a complete function `hex_to_denary`
that does this without using Python's built-in `int(s, 16)`, and test it with "FF", "A0", and "1AE".

<details><summary>Answer</summary>

```python
def hex_to_denary(hex_str):
    hex_digits = "0123456789ABCDEF"
    value = 0
    for char in hex_str.upper():
        value = value * 16 + hex_digits.index(char)
    return value

print(hex_to_denary("FF"))    # 255
print(hex_to_denary("A0"))    # 160
print(hex_to_denary("1AE"))   # 430
```
Mark scheme: 2 marks for correct place-value accumulation logic (`value * 16 + digit`), 1 mark for
correctly mapping each character to its numeric value (including letters A–F), 1 mark for handling
both upper/lowercase input correctly, 1 mark for all three test cases producing correct results.
</details>
