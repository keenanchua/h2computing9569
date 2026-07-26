# Unit 1.1 — Algorithmic Representation

**Syllabus refs:** 1.1.1–1.1.5
**Learning outcome:** Write algorithms in pseudo-code and flowchart for given problems.

## 1. Why represent algorithms before coding them?

An algorithm is a precise, ordered sequence of steps that solves a problem in finite time. Before
writing code in any language, computing professionals express the logic in a language-neutral form
so that: (a) the logic can be checked for correctness without worrying about syntax, and (b) anyone
—regardless of which programming language they use—can implement it. In 9569, you'll be asked to
produce pseudocode or flowcharts, or to read one and convert it to the other, or convert it to
Python.

## 2. Pseudo-code (1.1.1, 1.1.3)

Pseudo-code is structured English that mirrors programming constructs closely enough to translate
directly into code, but without strict syntax rules. There's no single official pseudocode
"standard" for 9569, but conventions expected are:

```
BEGIN
  INPUT n
  total ← 0
  FOR i ← 1 TO n
    total ← total + i
  ENDFOR
  OUTPUT total
END
```

Conventions to use consistently:
- `←` or `=` for assignment (pick one and stay consistent within an answer)
- `INPUT` / `OUTPUT` for I/O
- `IF ... THEN ... ELSE ... ENDIF`
- `FOR ... TO ... ENDFOR` and `WHILE ... ENDWHILE` / `REPEAT ... UNTIL`
- Indentation to show nesting — examiners read indentation as structure, so get it right

## 3. Flowcharts (1.1.2)

9569 restricts you to five symbols:

| Symbol | Shape | Meaning |
|---|---|---|
| Terminator | Rounded rectangle/oval | Start / End |
| Input/Output | Parallelogram | Reading input or displaying output |
| Process | Rectangle | An assignment or computation |
| Decision | Diamond | A branching condition (yes/no, true/false) |
| Flow line | Arrow | Direction of control flow |

Rules examiners look for: exactly one arrow leaving a process/IO box, two arrows leaving a decision
box (each labelled Yes/No or True/False), and a single clearly marked Start and End.

A flowchart for "output whether a number is even or odd":

```
[Start] → [Input n] → <n MOD 2 = 0?> --Yes--> [Output "Even"] → [End]
                                |
                                No
                                v
                          [Output "Odd"] → [End]
```

## 4. Control structures (1.1.3)

Every algorithm is built from three constructs, combined and nested:

- **Sequence** — steps executed one after another.
- **Selection** — `IF/ELSE`, or multi-way `IF/ELSEIF` chains, choosing a path based on a condition.
- **Iteration** — `FOR` (count-controlled), `WHILE` (pre-tested, may run zero times), `REPEAT...UNTIL`
  (post-tested, always runs at least once).

Exam tip: examiners often test whether you pick the *right* loop type. If the number of repetitions
is known in advance, use `FOR`. If it depends on a condition that might already be false, use
`WHILE`. If the loop body must run at least once regardless (e.g. "keep asking until valid input"),
use `REPEAT...UNTIL`.

## 5. Decision tables (1.1.4)

A decision table lists every combination of up to three Boolean conditions and the action for each
combination — useful when an `IF` chain would become unreadable. Example: a rule "give a discount if
the customer is a member AND spends over $100; also give a small discount if they spend over $100
but are not a member."

| Condition | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|
| Is a member? | Y | Y | N | N |
| Spend > $100? | Y | N | Y | N |
| **Action: 20% discount** | X | | | |
| **Action: 5% discount** | | | X | |
| **Action: No discount** | | X | | X |

With *n* conditions there are 2ⁿ combinations (up to 3 conditions = 8 columns, per the syllabus
note). Always check your table covers all combinations and that exactly one action fires per
column (unless the question allows overlapping actions).

## 6. Modular design (1.1.5)

Decomposition means breaking a large problem into smaller, independent sub-problems (modules),
each solvable and testable on its own, then composed to solve the whole. Benefits examiners expect
you to state: easier to design, implement, test and debug in isolation; enables reuse; allows
different people/teams to work on different modules; easier to maintain (a bug is localised to one
module).

Worked example — "Compute exam statistics for a class": decompose into modules such as
`ReadScores()`, `CalculateAverage()`, `CalculateHighestLowest()`, `DisplayReport()`. Each becomes a
function/procedure later in Section 2.

## Common pitfalls

- Mixing pseudocode and real programming-language syntax inconsistently within one answer.
- Flowcharts with a decision box that has only one exit arrow (must always have two).
- Decision tables missing rule combinations (forgetting 2ⁿ).
- Treating decomposition as "just splitting code into functions" without explaining *why* it helps
  (testability, reuse, maintainability, parallel work).
