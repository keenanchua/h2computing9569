# Unit 3.1 — Teaching Notes

## Suggested pacing (~2 periods of 1hr)

1. **Period 1:** Denary↔binary and denary↔hex conversion by hand (division-remainder method),
   plenty of repetition until fast.
2. **Period 2:** Binary↔hex shortcut (4-bit grouping), then implement all conversions in Python;
   consolidation.

## Common student misconceptions

- **Reading remainders in the wrong order.** The single most common error — students read the
  remainders top-to-bottom instead of reversing them. Have students physically write remainders in
  a vertical column and draw an arrow showing the reading direction (bottom to top) every time
  until it's automatic.
- **Not padding to a full nibble before binary→hex grouping.** E.g. converting "101" without
  padding to "0101" first, leading to incorrect groupings for longer binary strings.
- **Confusing place values across bases** — using powers of 2 when converting hex, or vice versa.
  A quick board mnemonic: "binary doubles, hex times 16."
- **A=10 confusion.** Some students think hex A=9 (an off-by-one from confusing "the 10th value" vs
  "value 10 itself" — digits 0-9 are already 10 values, so A is the 11th value = 10). Drill the
  full A–F = 10–15 mapping explicitly.

## Board-work tips

- Do the division-remainder method as a running vertical table on the board every time, rather than
  in prose — this is exactly the working format expected in exam answers, so practising the
  presentation format has direct exam value.
- For binary↔hex, use colour-coding (e.g. underline each group of 4 bits in alternating colours)
  to make the grouping visually unambiguous.

## Assessment/delivery notes

- This is a short, mechanical unit — don't over-allocate time, but do insist on speed and accuracy,
  since these conversions often appear as quick sub-parts within larger multi-topic questions (e.g.
  a networking question involving IP addresses in Unit 4.1, or a character-encoding question in
  Unit 3.2) rather than as standalone questions.
- Link forward explicitly to Unit 3.2 (character encoding) — ASCII/Unicode code points are commonly
  given in hex or denary, so fluency here directly supports that unit.
