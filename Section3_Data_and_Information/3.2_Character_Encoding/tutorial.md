# Unit 3.2 — Character Encoding

**Syllabus refs:** 3.2.1–3.2.2
**Learning outcome:** Understand and use ASCII code and Unicode to represent characters.

## 1. ASCII (3.2.2)

ASCII (American Standard Code for Information Interchange) assigns each character a unique number
(0–127, needing only 7 bits) — covering uppercase/lowercase English letters, digits, punctuation,
and control characters (e.g. newline, tab).

```python
print(ord('A'))     # 65 — get the ASCII/Unicode code point of a character
print(ord('a'))     # 97
print(chr(65))       # 'A' — get the character for a given code point
print(chr(97))       # 'a'
```

Useful patterns that rely on ASCII's structured layout: uppercase and lowercase letters are each a
contiguous block, so you can convert case or check letter ranges using arithmetic on code points.

```python
def to_uppercase(char):
    if 'a' <= char <= 'z':
        return chr(ord(char) - 32)   # 'a' is 97, 'A' is 65 — difference is 32
    return char

print(to_uppercase('h'))  # 'H'
```

## 2. Unicode (3.2.1)

ASCII's 128 characters can't represent most of the world's writing systems (Chinese, Tamil, Arabic,
emoji, etc.). **Unicode** solves this by assigning a unique code point to every character across
essentially all human writing systems (over 140,000 characters as of recent versions), using more
bits than ASCII allows.

Examples of where/how Unicode is used (3.2.1):
- Displaying multilingual text on websites and apps (e.g. a Singapore government site supporting
  English, Chinese, Malay and Tamil in the same document).
- Emoji support in messaging apps.
- File names and text documents that need to support any language, not just English.
- Databases and programming languages (Python 3 strings are Unicode by default) storing/processing
  text from any script.

```python
print(ord('学'))     # a Chinese character's Unicode code point (a large number, beyond ASCII's 127)
print(chr(0x5B66))    # convert a Unicode code point (in hex) back to its character

s = "Hello 世界 🎉"    # Python 3 strings handle Unicode natively, mixing scripts and emoji
print(len(s))          # counts each character correctly, including non-ASCII ones
```

Key relationship for the exam: **ASCII is a subset of Unicode** — the first 128 Unicode code points
(0–127) are defined to be identical to ASCII, ensuring backward compatibility with older
ASCII-only systems.

## Common pitfalls

- Thinking ASCII and Unicode are unrelated/competing standards — Unicode was designed to be
  backward-compatible, incorporating ASCII as its first 128 code points.
- Assuming every character takes the same amount of storage — different Unicode encodings (like
  UTF-8) use a variable number of bytes per character, though the specific encoding schemes (UTF-8,
  UTF-16) are beyond what 9569 requires you to implement.
- Forgetting that `ord()`/`chr()` work the same way conceptually for both ASCII and Unicode
  characters in Python — there's no separate "ASCII-only" function needed.
- Confusing "Unicode" (the standard defining code points) with "a Unicode encoding" (a specific way
  of storing those code points as bytes) — 9569 focuses on the former (representing characters via
  code points), not encoding schemes.
