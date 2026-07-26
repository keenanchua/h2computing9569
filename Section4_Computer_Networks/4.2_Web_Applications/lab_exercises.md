# Unit 4.2 — Lab Exercises

Set up the project structure shown in the tutorial (`app.py`, `templates/`, `static/`) before
starting. Run each app with `python app.py` and test in a browser at `http://127.0.0.1:5000`.

---

### Exercise 1 (Guided) — Build and run the student registration app

Build the exact app from the tutorial (form → Flask → SQLite → result page). Confirm: (a) the form
loads; (b) submitting valid data shows the correct grade; (c) the record persists in `school.db`
after restarting the app (check with DB Browser for SQLite or a `sqlite3` query).

<details><summary>Solution</summary>

Use the tutorial's `app.py`, `templates/form.html`, `templates/result.html`, and
`static/style.css` exactly as given. To verify persistence:
```python
import sqlite3
conn = sqlite3.connect("school.db")
cursor = conn.cursor()
cursor.execute("SELECT * FROM Students")
print(cursor.fetchall())
conn.close()
```
Run this in a separate script *after* stopping and restarting `app.py` at least once, to confirm
data survives across server restarts (proving it's genuinely persisted to disk, not just held in
memory).
</details>

---

### Exercise 2 — Add input validation

Extend the `/register` route to validate the score is between 0–100 (Unit 2.4's range check) and
the name is not blank (presence check). If validation fails, re-render the form with an error
message instead of processing the registration.

<details><summary>Solution</summary>

```python
@app.route("/register", methods=["POST"])
def register():
    name = request.form["name"].strip()
    score_str = request.form["score"]

    errors = []
    if name == "":
        errors.append("Name cannot be blank")
    if not score_str.isdigit() or not (0 <= int(score_str) <= 100):
        errors.append("Score must be a whole number between 0 and 100")

    if errors:
        return render_template("form.html", errors=errors)

    score = int(score_str)
    if score >= 80:
        grade = "A"
    elif score >= 65:
        grade = "B"
    elif score >= 50:
        grade = "C"
    else:
        grade = "F"

    conn = get_connection()
    conn.execute("INSERT INTO Students (Name, Score) VALUES (?, ?)", (name, score))
    conn.commit()
    conn.close()
    return render_template("result.html", name=name, score=score, grade=grade)
```
Add to `form.html`, near the top of `<body>`:
```html
{% if errors %}
  <ul style="color: red;">
  {% for error in errors %}
    <li>{{ error }}</li>
  {% endfor %}
  </ul>
{% endif %}
```
</details>

---

### Exercise 3 — Display all stored records

Add a new route `/students` that queries all records from the `Students` table and displays them
in an HTML table.

<details><summary>Solution</summary>

```python
@app.route("/students")
def list_students():
    conn = get_connection()
    cursor = conn.execute("SELECT Name, Score FROM Students ORDER BY Score DESC")
    students = cursor.fetchall()
    conn.close()
    return render_template("students.html", students=students)
```
`templates/students.html`:
```html
<!DOCTYPE html>
<html>
<head><title>All Students</title></head>
<body>
    <h1>Registered Students</h1>
    <table border="1">
        <tr><th>Name</th><th>Score</th></tr>
        {% for name, score in students %}
        <tr><td>{{ name }}</td><td>{{ score }}</td></tr>
        {% endfor %}
    </table>
</body>
</html>
```
</details>

---

### Exercise 4 — Image upload

Add an upload form and route (as shown in the tutorial) that accepts an image file, saves it to
`static/uploads/`, and displays the uploaded image back to the user on a confirmation page.

<details><summary>Solution</summary>

```python
import os
UPLOAD_FOLDER = "static/uploads"
os.makedirs(UPLOAD_FOLDER, exist_ok=True)

@app.route("/upload", methods=["GET", "POST"])
def upload():
    if request.method == "POST":
        photo = request.files["photo"]
        filepath = os.path.join(UPLOAD_FOLDER, photo.filename)
        photo.save(filepath)
        return render_template("upload_result.html", filename=photo.filename)
    return render_template("upload_form.html")
```
`templates/upload_form.html`:
```html
<form method="POST" action="/upload" enctype="multipart/form-data">
    <input type="file" name="photo" accept="image/*" required>
    <input type="submit" value="Upload">
</form>
```
`templates/upload_result.html`:
```html
<h1>Upload Successful</h1>
<img src="{{ url_for('static', filename='uploads/' + filename) }}" width="300">
```
</details>

---

### Exercise 5 (Independent, harder) — Full mini-application

Build a small web application (combining everything above) that: (a) accepts a student's name,
photo, and 3 subject scores via a form; (b) processes the scores to compute an average (Unit 1.1
logic); (c) stores the record (including photo filename) in SQLite; (d) displays a results page
listing all students with their average, sorted descending, including their photo thumbnail.

*(No solution provided — this is the syllabus's own described capstone-style task, combining HTML/
CSS/Flask/SQLite/file-upload/data-processing. Building this end-to-end is excellent direct practice
for Paper 2.)*
