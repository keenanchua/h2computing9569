# Unit 3.3 — Teaching Notes

## Suggested pacing (~8 periods of 1hr — this is the heaviest unit in Section 3)

1. **Period 1:** Tables/records/fields, key types (primary, secondary, composite, foreign) — use a
   relatable multi-table scenario (school records: Students, Classes, Subjects) throughout the whole
   unit for continuity.
2. **Period 2:** Data redundancy and dependency — build up to normalisation conceptually before
   naming 1NF/2NF/3NF.
3. **Period 3:** Normalisation to 3NF — worked examples, then guided practice (Exercise 4 style).
4. **Period 4:** ER diagrams — drawing convention, relationship types (focus on one-to-many, the
   dominant case in this syllabus).
5. **Period 5:** SQL vs NoSQL — conceptual comparison, applications of each.
6. **Period 6–7:** Hands-on SQL in DB Browser for SQLite, then via Python `sqlite3` — CREATE,
   INSERT, SELECT, UPDATE, DELETE, JOIN.
7. **Period 8:** Privacy/integrity, backup vs archive, version control, PDPA; consolidation.

## Common student misconceptions

- **Normalisation stopping short.** Students often correctly spot 1NF issues (repeating groups) but
  miss transitive dependencies for 3NF — teach the explicit test: "does every non-key field depend
  on the key, the whole key, and nothing but the key?" as a mechanical check to run on every table.
- **NoSQL as "the worse SQL."** Reframe explicitly as a trade-off: schema flexibility and horizontal
  scale vs strong relational consistency — neither is universally "better."
- **Forgetting `conn.commit()`** when using `sqlite3` from Python — a very common practical bug
  where students insert data, see no error, but find the database unchanged on reopening because
  changes were never committed.
- **Backup/archive confusion.** Students often use these terms interchangeably in written answers —
  drill the distinction (backup = restore active data if lost; archive = retain inactive data long
  term) as a standing pair of terms to never blur.
- **Treating PDPA questions as generic "privacy is important" answers.** Push students toward the
  syllabus's specific PDPA principles (consent, purpose limitation, access/correction rights,
  retention limits) rather than vague statements.

## Board-work tips

- Keep one running example database (e.g. a school system: Students, Classes, Subjects, Enrolments)
  across the *entire* unit — normalisation, ER diagrams, SQL practice, and even the PDPA discussion
  can all reference the same familiar dataset, reducing cognitive load from constantly switching
  contexts.
- For normalisation, physically cross out and redraw tables on the board as you split them — showing
  the "before" table with redundancy highlighted (e.g. circled repeated values) before the "after"
  split makes the benefit visually obvious.

## Assessment/delivery notes

- This unit has the most direct Paper 2 (lab-based) weight of anything in Section 3 — ensure
  students get real hands-on time with DB Browser for SQLite and Python's `sqlite3`, not just
  paper-based SQL questions, since the actual exam requires working code.
- Budget real classroom/lab time for students to make and recover from mistakes with `sqlite3`
  (e.g. forgetting `commit()`, a malformed SQL statement) — these practical debugging experiences
  transfer directly to exam readiness in a way that reading about SQL syntax does not.
- The PDPA sub-topic (3.3.13) is a strong candidate for combining with Unit 3.4's ethics content in
  a single lesson if time is tight, since both are discursive/written-response skills rather than
  hands-on coding.
