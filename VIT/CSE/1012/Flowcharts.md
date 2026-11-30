---
course: CSE1012
module: 1
tags:
  - flowcharts
  - fat
source: "[[module1_python_Presentation_VITAP.pdf]] slides 8–9, [[Module_1_Python_QBank_Answers.doc]] Q3"
---
# Flowcharts

A **flowchart** is a graphical representation of an algorithm. Draw it *after* you've worked out Input → Process → Output, and *before* you write any Python.

> [!warning] Exam reality
> The Module 1 question bank has a whole 20-mark flowchart question (Q3): **symbols (6) + draw a flowchart (9) + trace both paths (5)**. Expect the same on the FAT.

## The 5 symbols

| Shape | Name | Used for | Example |
|---|---|---|---|
| Oval / rounded box | **Terminator** | Start and Stop | `Start`, `Stop` |
| Parallelogram (slanted) | **Input / Output** | Reading or displaying data | `Read A, B`, `Print A` |
| Rectangle | **Process** | A calculation or assignment | `sum = a + b` |
| Diamond | **Decision** | A Yes/No condition | `A > B ?` |
| Arrow | **Flow line** | Direction of flow | → |

> [!tip] Answer-key wording (memorise for the 6 marks)
> The **oval** marks the start or end. A **parallelogram** represents input or output. A **rectangle** represents a processing step such as addition. A **diamond** contains a decision with **labeled exits**. **Arrows** show the order of execution and which step follows each outcome.

## How to build one

1. Find the **Input → Process → Output** (tip from slide 5).
2. Write the algorithm as numbered steps: `Start`, …, `Stop`.
3. Turn each step into its shape:
   - `Read …` / `Print …` → parallelogram
   - `x = …` → rectangle
   - `If …` → diamond
4. Connect the shapes with arrows, top to bottom.

### Rules people lose marks on
- There's exactly **one Start** and **one Stop**.
- Label **both** diamond exits **Yes** and **No**.
- Both branches must **rejoin** and reach Stop. No dangling arrows.
- Printing output goes in a **parallelogram**, not a rectangle.

## Example 1: Largest of two numbers (slide 9)

**Algorithm**
1. Start
2. Read A and B
3. If A > B, print A
4. Otherwise, print B
5. Stop

```mermaid
flowchart TD
    S([Start]) --> R[/Read A, B/]
    R --> D{A > B ?}
    D -- Yes --> PA[/Print A/]
    D -- No --> PB[/Print B/]
    PA --> E([Stop])
    PB --> E
```

**Trace:** A = 15, B = 9 → 15 > 9 is true → prints 15.

## Example 2: Pass / Fail with grace marks (QBank Q3)

Read a mark, add 5 grace marks, then pass if the revised mark is ≥ 50.

```mermaid
flowchart TD
    S([Start]) --> R[/Read mark/]
    R --> P[revised = mark + 5]
    P --> D{revised ≥ 50 ?}
    D -- Yes --> Y[/Print Pass/]
    D -- No --> N[/Print Fail/]
    Y --> E([Stop])
    N --> E
```

> [!note]
> The answer key's diagram image didn't come through in the email. This chart is rebuilt from the key's trace table.

**Trace both paths (5 marks):**

| Input | Revised mark | Decision → Output |
|---|---|---|
| 44 | 44 + 5 = 49 | 49 ≥ 50 is false → **Fail** |
| 45 | 45 + 5 = 50 | 50 ≥ 50 is true → **Pass** |

The `≥` includes equality, so exactly 50 takes the **Yes** branch. Pick your test inputs on either side of the boundary like this.

## Same problem, three ways

| Algorithm | Flowchart | Pseudocode |
|---|---|---|
| Numbered English steps | Shapes + arrows | `BEGIN` / `READ` / `IF … THEN` / `ELSE` / `END IF` / `END` |

```
BEGIN
  READ A, B
  IF A > B THEN
    PRINT A
  ELSE
    PRINT B
  END IF
END
```

```python
a = int(input("A: "))
b = int(input("B: "))
if a > b:
    print(a)
else:
    print(b)
```

Related: [[CSE1012]]
