# Unit 3.2 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Explain why Unicode was developed, given that ASCII already existed.

<details><summary>Answer</summary>

ASCII only defines 128 characters (using 7 bits), which is sufficient for English but cannot
represent the vast majority of the world's writing systems (e.g. Chinese, Tamil, Arabic scripts) or
symbols like emoji. (1 mark) Unicode was developed to assign a unique code point to essentially
every character used in human writing systems, enabling software to represent and process text in
any language, not just English. (1 mark)
</details>

---

**Q2 (AO1, 2 marks).** Give two examples of where or how Unicode is used in real applications.

<details><summary>Answer</summary>

Any two of: multilingual websites/apps displaying text in several languages simultaneously;
messaging apps supporting emoji; databases/file systems storing text in any script; programming
languages (e.g. Python 3) using Unicode as their default string representation. (1 mark each)
</details>

---

**Q3 (AO2, 3 marks).** Given that `ord('A') = 65` and `ord('a') = 97`, write an expression (in
Python or pseudocode) to convert an uppercase letter to its lowercase equivalent using ASCII
arithmetic only.

<details><summary>Answer</summary>

```
lowercase_char ← CHR(ORD(uppercase_char) + 32)
```
or in Python: `chr(ord(uppercase_char) + 32)`. (2 marks for correct formula, 1 mark for correctly
identifying the offset as 32, i.e. 97 - 65)
</details>

---

**Q4 (AO1, 2 marks).** State the relationship between ASCII and Unicode in terms of their code
points.

<details><summary>Answer</summary>

ASCII is effectively a subset of Unicode: the first 128 Unicode code points (0–127) are defined to be
identical to the corresponding ASCII values, so any valid ASCII text is automatically valid Unicode
text with the same code points, ensuring backward compatibility. (2 marks)
</details>

---

**Q5 (AO2/AO3, 5 marks — extended).** Write a Python function `is_all_ascii(text)` that returns
`True` if every character in a string has a code point within the ASCII range (0–127), and `False`
otherwise. Test it on `"Hello"` and `"Héllo"` (note the accented é).

<details><summary>Answer</summary>

```python
def is_all_ascii(text):
    for char in text:
        if ord(char) > 127:
            return False
    return True

print(is_all_ascii("Hello"))   # True
print(is_all_ascii("Héllo"))    # False — 'é' has a code point beyond 127
```
Mark scheme: 2 marks for correct loop and boundary check (`> 127`, not `>= 127` — 127 itself is the
last valid ASCII code point), 1 mark for correct return logic, 2 marks for correct test results on
both example strings, demonstrating understanding that accented/non-English characters fall outside
ASCII's range.
</details>
