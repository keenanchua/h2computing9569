# Unit 4.2 — Web Applications

**Syllabus refs:** 4.2.1–4.2.4
**Learning outcome:** Understand concepts and techniques for developing web applications using
HTML, CSS (client) and Python/Flask (server), storing/retrieving data via SQL, and testing on a
local server. This is the most hands-on unit in the whole syllabus and a core Paper 2 skill.

## 1. Web applications vs native applications (4.2.1)

A **web application** runs inside a web browser, is accessed via a URL, and typically requires only
a browser to use (no separate installation) — but generally needs an internet/network connection to
the server. A **native application** is installed directly on a device (e.g. a phone or PC) and is
built specifically for that device's operating system — it can often run offline and access
device hardware more directly, but must be separately installed/updated per platform.

## 2. Usability principles (4.2.2)

Common principles to state and apply when designing a web application's interface: consistency
(similar elements behave the same way throughout); clear navigation and feedback (the user always
knows where they are and what happened after an action, e.g. a confirmation message after form
submission); simplicity/minimal clutter; accessibility (readable font sizes/contrast, working with
different devices/screen sizes); error prevention and clear error messages (connects to Unit 2.4's
validation).

## 3. Building a web application: HTML + CSS + Flask + SQLite (4.2.3)

**Project structure** (a minimal Flask app):
```
app.py
templates/
    form.html
    result.html
static/
    style.css
school.db
```

**HTML form (`templates/form.html`)** — accepts user input:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
    <h1>Register a Student</h1>
    <form method="POST" action="/register">
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required>
        <label for="score">Score:</label>
        <input type="number" id="score" name="score" min="0" max="100" required>
        <input type="submit" value="Register">
    </form>
</body>
</html>
```

**CSS (`static/style.css`)** — for clients (visual styling):
```css
body {
    font-family: Arial, sans-serif;
    margin: 40px;
    background-color: #f4f4f4;
}
h1 {
    color: #2c3e50;
}
form {
    background: white;
    padding: 20px;
    border-radius: 8px;
}
```

**Flask server (`app.py`)** — accepts input, processes it, stores/retrieves via SQL, displays output:
```python
from flask import Flask, render_template, request
import sqlite3

app = Flask(__name__)

def get_connection():
    conn = sqlite3.connect("school.db")
    conn.execute("""
        CREATE TABLE IF NOT EXISTS Students (
            StudentID INTEGER PRIMARY KEY AUTOINCREMENT,
            Name TEXT NOT NULL,
            Score INTEGER
        )
    """)
    return conn

@app.route("/")
def index():
    return render_template("form.html")

@app.route("/register", methods=["POST"])
def register():
    name = request.form["name"]           # accept user input (text)
    score = int(request.form["score"])

    # process the input: classify grade (reusing Unit 1.1's grading logic)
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

if __name__ == "__main__":
    app.run(debug=True)
```

**Result page (`templates/result.html`)** — displays formatted output:
```html
<!DOCTYPE html>
<html>
<head><title>Registration Result</title></head>
<body>
    <h1>Registration Successful</h1>
    <p>Name: {{ name }}</p>
    <p>Score: {{ score }}</p>
    <p>Grade: {{ grade }}</p>
    <a href="/">Register another student</a>
</body>
</html>
```

**Image file uploads** (the syllabus specifically mentions accepting image file uploads):
```html
<form method="POST" action="/upload" enctype="multipart/form-data">
    <input type="file" name="photo" accept="image/*">
    <input type="submit" value="Upload">
</form>
```
```python
@app.route("/upload", methods=["POST"])
def upload():
    photo = request.files["photo"]
    photo.save(f"static/uploads/{photo.filename}")
    return "Photo uploaded successfully"
```

## 4. Testing on a local server (4.2.4)

Running `app.py` starts Flask's built-in development server (by default at `http://127.0.0.1:5000`),
which you access via a normal web browser on the same machine to test the application exactly as an
exam or real deployment would use it. Test methodically: does the form validate input correctly
(Unit 2.4)? Does data actually persist in the SQLite database after a restart? Does the output page
display correctly for both normal and edge-case input (e.g. an empty name, a boundary score)?

## Common pitfalls

- Forgetting `methods=["POST"]` on a route that should accept form submissions — Flask defaults to
  GET only.
- Mismatched `name` attributes between the HTML form's `<input name="...">` and the Flask route's
  `request.form["..."]` — these must match exactly.
- Not creating the database table if it doesn't exist (`CREATE TABLE IF NOT EXISTS`), causing errors
  on first run.
- Forgetting to validate/convert input types (`request.form` values are always strings — a score
  needs explicit `int()` conversion, and should be validated per Unit 2.4 before use).
- Confusing client-side (HTML/CSS, runs in the browser) with server-side (Python/Flask, runs on the
  server) — CSS only affects appearance in the browser and has no access to the database or
  server-side logic.
