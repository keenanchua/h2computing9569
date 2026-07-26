# Unit 4.2 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** State two differences between a web application and a native application.

<details><summary>Answer</summary>

Any two of (1 mark each): a web application runs inside a browser and is accessed via a URL, while a
native application is installed directly on the device; a web application generally requires an
internet/network connection to function, while a native application can often run offline; a native
application is built specifically for one operating system/platform, while a web application can
typically run on any device with a compatible browser without separate per-platform builds.
</details>

---

**Q2 (AO1, 2 marks).** State two usability principles that should be applied when designing a web
application's interface, with a brief example of each.

<details><summary>Answer</summary>

Any two of (1 mark each, with valid example): consistency (e.g. buttons behave the same way across
every page); clear feedback (e.g. showing a confirmation message after a form is submitted);
simplicity (e.g. avoiding cluttered pages with too many competing elements); error prevention/clear
error messages (e.g. highlighting exactly which form field failed validation, per Unit 2.4).
</details>

---

**Q3 (AO2, 4 marks).** A Flask route is defined as follows but does not work when a form is
submitted. Identify the bug and correct it.

```python
@app.route("/submit")
def submit():
    value = request.form["data"]
    return f"You submitted: {value}"
```

<details><summary>Answer</summary>

Bug: the route does not specify `methods=["POST"]`, so Flask only accepts GET requests by default —
submitting a form (which sends a POST request) to this route will fail. (2 marks)

```python
@app.route("/submit", methods=["POST"])
def submit():
    value = request.form["data"]
    return f"You submitted: {value}"
```
(2 marks for the corrected route)
</details>

---

**Q4 (AO3, 5 marks).** Write a complete Flask route `/lookup` that accepts a student ID via a POST
form field named `student_id`, queries an SQLite database table `Students(StudentID, Name, Score)`
for a matching record, and returns the student's name and score, or "Student not found" if no match
exists.

<details><summary>Answer</summary>

```python
@app.route("/lookup", methods=["POST"])
def lookup():
    student_id = request.form["student_id"]
    conn = sqlite3.connect("school.db")
    cursor = conn.execute(
        "SELECT Name, Score FROM Students WHERE StudentID = ?", (student_id,)
    )
    result = cursor.fetchone()
    conn.close()

    if result:
        name, score = result
        return f"Name: {name}, Score: {score}"
    else:
        return "Student not found"
```
Mark scheme: 1 mark for correct route/method, 1 mark for correctly reading the form field, 2 marks
for correct parameterised SQL query (using `?` not string formatting), 1 mark for correctly
handling the not-found case.
</details>

---

**Q5 (AO2/AO3, 6 marks — extended).** A web application accepts an uploaded photo and a score (0–100)
via a single form, stores both to disk/database, and displays a confirmation page showing the photo
and a pass/fail message (pass if score ≥ 50). Write the Flask route handling this, including basic
validation of the score.

<details><summary>Answer</summary>

```python
import os
from flask import Flask, request, render_template
import sqlite3

UPLOAD_FOLDER = "static/uploads"
os.makedirs(UPLOAD_FOLDER, exist_ok=True)

@app.route("/submit_result", methods=["POST"])
def submit_result():
    score_str = request.form["score"]
    photo = request.files["photo"]

    if not score_str.isdigit() or not (0 <= int(score_str) <= 100):
        return "Invalid score"

    score = int(score_str)
    status = "Pass" if score >= 50 else "Fail"

    filepath = os.path.join(UPLOAD_FOLDER, photo.filename)
    photo.save(filepath)

    conn = sqlite3.connect("school.db")
    conn.execute(
        "INSERT INTO Results (Score, Photo, Status) VALUES (?, ?, ?)",
        (score, photo.filename, status)
    )
    conn.commit()
    conn.close()

    return render_template("confirmation.html", photo=photo.filename, status=status)
```
Mark scheme: 1 mark for correct route/method, 1 mark for validating score before use, 1 mark for
correctly saving the uploaded photo, 2 marks for correct parameterised SQL insert including all
required fields, 1 mark for correctly rendering a confirmation page with both photo and status.
</details>
