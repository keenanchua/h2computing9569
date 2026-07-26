# H2 Computing (9569) — Full Teaching & Self-Study Pack

**Syllabus:** Singapore-Cambridge GCE A-Level H2 Computing, Syllabus 9569 (first examined 2026)
**Source:** Built from the official MOE/Cambridge syllabus document provided.

This pack covers all 4 sections and 12 units of the syllabus, organised for both self-study (to
build your own proficiency) and teaching delivery (to run lessons from). Every unit folder follows
the same structure:

- **tutorial.md** — concept explained from scratch, worked examples, common pitfalls
- **lab_exercises.md** — guided-to-independent hands-on exercises with solutions
- **self_assessment_QA.md** — original exam-style questions with full worked answers
- **teaching_notes.md** — pacing, misconceptions, board-work tips, delivery notes

## Structure

```
Section1_Algorithms_and_Data_Structures/
    00_Section_Overview.md
    1.1_Algorithmic_Representation/
    1.2_Fundamental_Algorithms/
    1.3_Data_Structures/

Section2_Programming/
    00_Section_Overview.md
    2.1_Coding_Standards/
    2.2_Programming_Elements_and_Constructs/
    2.3_Implementing_Algorithms_and_Data_Structures/
    2.4_Data_Validation_and_Program_Testing/
    2.5_Fundamentals_of_OOP/

Section3_Data_and_Information/
    00_Section_Overview.md
    3.1_Data_Representation/
    3.2_Character_Encoding/
    3.3_Databases_and_Data_Management/
    3.4_Social_Ethical_Legal_Economic_Issues/

Section4_Computer_Networks/
    00_Section_Overview.md
    4.1_Fundamentals_of_Computer_Networks/
    4.2_Web_Applications/
    4.3_Network_Security/
```

## Exam structure this pack targets

- **Paper 1** (written, 3 hours, 60%): 6–8 structured questions across all 4 sections, AO1–AO3.
- **Paper 2** (lab-based, 3 hours, 40%): 4 structured questions, hands-on in Python/HTML/CSS with
  SQLite (and Flask for web apps), AO2–AO3. Required lab software: Python 3 (Flask, PyMongo,
  Jupyter), DB Browser for SQLite, MongoDB Community Server, Notepad++.

## Recommended overall sequence

1. **Section 1 (Algorithms and Data Structures)** — the conceptual foundation everything else
   builds on. Don't skip to Section 2 until you can write pseudocode fluently and trace sort/search/
   data-structure operations by hand.
2. **Section 2 (Programming)** — turns Section 1 into real Python code, adds testing discipline and
   OOP. Unit 2.3 explicitly loops back to re-implement Section 1's content — treat any struggle
   there as a signal to revisit Section 1 first.
3. **Section 3 (Data and Information)** — shifts to data representation and databases. Unit 3.3 is
   the heaviest unit in the whole syllabus and has direct Paper 2 weight (SQLite via Python) —
   budget the most time here.
4. **Section 4 (Computer Networks)** — the natural capstone. Unit 4.2 (web applications) combines
   Section 2's Python/OOP skills and Section 3's database skills into a single working Flask
   application, and is the single most Paper-2-representative unit in the syllabus.

## If you're using this to teach

Every unit's `teaching_notes.md` includes suggested pacing (in 1-hour periods), common student
misconceptions specific to that unit, board-work/demonstration tips, and notes on how the unit
connects to others. A rough total pacing guide across the whole syllabus:

| Section | Approx. periods (1hr each) |
|---|---|
| 1. Algorithms and Data Structures | ~15–17 |
| 2. Programming | ~22 |
| 3. Data and Information | ~14 |
| 4. Computer Networks | ~16 |

Adjust based on your students' prior programming experience — Section 2 in particular can compress
significantly for students already comfortable with Python.

## A note on the self-assessment questions

9569 is a new syllabus (first examined 2026), so there is no bank of official past-year papers to
draw from yet. Every self-assessment question in this pack is an **original, exam-style question**
written to match the syllabus's stated learning outcomes, command words, and AO1–AO3 mark-scheme
conventions described in the Scheme of Examination — none are taken from real past papers. Once
MOE/Cambridge release specimen or actual past papers for 9569, use them alongside this pack for
additional practice, particularly to calibrate against real mark schemes.

## Verification note

All Python, SQL, and Flask code samples in this pack were executed and verified to produce the
outputs shown before being included.
