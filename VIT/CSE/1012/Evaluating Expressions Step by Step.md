---
course: CSE1012
module: 1
tags:
  - python
  - operators
  - fat
source: "[[module1_python_Presentation_VITAP.pdf]] slide 24, [[Module_1_Python_QBank_Answers.doc]] Q9b"
---
# Evaluating Expressions Step by Step

The method the exam (QBank Q9b, 8 marks) expects:
1. Do anything inside **brackets** first.
2. Then `**` (right → left).
3. Then `* / // %` (left → right).
4. Then `+ -` (left → right).
5. Show **one line per step**.

## Slide 24 example
```python
result = 2 + 3 * 4 ** 2 - 10 / 5
```
| Step | Work | Expression now |
|---|---|---|
| `**` | 4 ** 2 = 16 | `2 + 3 * 16 - 10 / 5` |
| `*` | 3 × 16 = 48 | `2 + 48 - 10 / 5` |
| `/` | 10 / 5 = 2.0 | `2 + 48 - 2.0` |
| `+ -` | 2 + 48 − 2.0 | **`48.0`** |

The result is a float because `/` always returns a float. See [[Division Operators]].

## QBank Q9b answers
| Expression | Evaluation | Result |
|---|---|---|
| `8 + 4 * 3` | multiply first: 8 + 12 | `20` |
| `(8 + 4) * 3` | brackets first: 12 × 3 | `36` |
| `2 ** 3 + 10 // 3` | 8 + 3 | `11` |
| `18 - 7 % 4 * 2` | `%` and `*` are equal, so left → right: 3 × 2 = 6, then 18 − 6 | `12` |

## Self-test
Cover the answers:
- `2 ** 3 ** 2` → `512` ([[Associativity]])
- `-3 ** 2` → `-9` ([[Unary Minus and Power]])
- `20 // 6 * 2` → `6`
- `True or False and False` → `True` ([[Logical Operator Precedence]])
- `x = 5; x += 2 * 3` → `11` (assignment happens last)

Related: [[Operator Precedence]]
