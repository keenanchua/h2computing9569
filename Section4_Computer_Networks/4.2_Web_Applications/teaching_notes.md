# Unit 4.2 — Teaching Notes

## Suggested pacing (~8 periods of 1hr — the most hands-on unit in the syllabus)

1. **Period 1:** Web vs native applications, usability principles — discussion-based, low-code.
2. **Period 2:** HTML basics — forms, inputs, structure (no Flask yet — just static pages viewed
   directly in a browser).
3. **Period 3:** CSS basics — styling the same static pages; emphasise client vs server separation.
4. **Period 4:** Introduce Flask — routes, `render_template`, running the local dev server.
5. **Period 5:** Connecting forms to Flask routes — `request.form`, processing input.
6. **Period 6:** Integrating SQLite — storing and retrieving submitted data (ties directly to Unit
   3.3).
7. **Period 7:** Input validation (Unit 2.4) + file uploads.
8. **Period 8:** Full mini-project (Exercise 5 style) combining everything; consolidation.

## Common student misconceptions

- **Forgetting `methods=["POST"]`.** By far the most common Flask bug students hit — treat the
  resulting error message as a teaching moment about HTTP methods rather than just a fix to apply.
- **Mismatched form field `name` attributes.** Students change an HTML `<input name="...">` without
  updating the corresponding `request.form["..."]` key (or vice versa) and get a `KeyError` —
  reinforce that these two strings must match character-for-character.
- **Believing CSS can access or process data.** Some students conflate "makes the page look nice"
  with actual application logic — repeatedly distinguish client-side (HTML structure, CSS
  appearance, runs in browser) from server-side (Python/Flask logic, database access, runs on
  server).
- **Skipping validation because "the HTML form already has `required`/`min`/`max`."** HTML
  attributes are a client-side convenience, not a security/reliability guarantee — a request could
  still arrive without them (e.g. sent directly, not via the form). Server-side validation (Unit
  2.4) is still necessary and is specifically what 9569 tests.
- **Not testing after every small change.** Given how many small moving parts a Flask app has (HTML
  field names, route paths, SQL column names), encourage running and testing after every single
  addition rather than writing a large chunk of untested code at once.

## Board-work tips

- Physically diagram the request/response flow for every new feature added: browser → HTTP
  request → Flask route → (SQLite query) → rendered template → HTTP response → browser. Repeating
  this diagram across the unit reinforces the client-server model from Unit 4.1 concretely.
- Live-debug at least one deliberately broken app in front of the class (e.g. missing `methods=`,
  mismatched field name) — watching the actual error message and fixing it together is more
  valuable than only showing working code.

## Assessment/delivery notes

- This unit requires the most lab/computer time of anything in the syllabus — protect this time in
  scheduling; rushing it undermines Paper 2 readiness more than any other single unit.
- Ensure students have practiced with the exact required software stack (Python 3, Flask, DB
  Browser for SQLite, Notepad++) as listed in the syllabus's centre infrastructure requirements —
  familiarity with the actual tools matters as much as conceptual understanding here.
- Exercise 5 (the combined mini-application) is close in spirit to what a Paper 2 question might
  ask — use it (or something similar) as a mock exam task under timed conditions before the real
  exam.
