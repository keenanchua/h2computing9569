# Unit 3.2 — Teaching Notes

## Suggested pacing (~2 periods of 1hr)

1. **Period 1:** ASCII structure, `ord()`/`chr()`, case-conversion arithmetic (Exercise 1–2).
2. **Period 2:** Unicode's purpose and relationship to ASCII, multilingual examples, consolidation.

## Common student misconceptions

- **Treating ASCII and Unicode as unrelated/competing systems.** The exam specifically tests the
  "ASCII is a subset of Unicode" relationship (self-assessment Q4) — emphasise this explicitly, more
  than once.
- **Assuming `ord()`/`chr()` behave differently for "ASCII mode" vs "Unicode mode" in Python.** They
  don't — Python 3 strings are always Unicode, and ASCII characters are simply Unicode characters
  with code points ≤ 127. This can be confusing for students who've heard "ASCII" and "Unicode" as
  separate buzzwords without understanding the containment relationship.
- **Off-by-one at the 127/128 boundary** when writing range checks (e.g. self-assessment Q5) —
  drill that 127 is the *last* valid ASCII code point, so the check for "beyond ASCII" is `> 127`,
  not `>= 127`.

## Board-work tips

- Show a live Python REPL session running `ord()` on a Chinese character, an emoji, and a plain
  ASCII letter side by side — the contrast in code point *size* (small vs very large numbers) makes
  the ASCII/Unicode relationship concrete rather than abstract.
- Draw a simple Venn-style diagram (or just a labelled number line 0 → 127 → much larger) showing
  ASCII's range sitting entirely inside Unicode's much larger range.

## Assessment/delivery notes

- This is a short unit, but the case-conversion arithmetic (Exercise 1–2) is genuinely useful
  practice for general programming fluency, not just this topic — don't rush past it even though
  the exam weight for this unit alone is small.
- Link back to Unit 3.1 (hex/denary conversion) — code points are often given in hex, so encourage
  students to practice converting these using Unit 3.1 skills rather than treating hex code points
  as unfamiliar.
