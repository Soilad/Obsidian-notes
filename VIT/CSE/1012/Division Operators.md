---
course: CSE1012
module: 1
tags:
  - python
  - operators
  - fat
source: "[[Module_1_Python_QBank_Answers.doc]] Q9a"
---
# Division Operators

`/`, `//` and `%` all have the **same** [[Operator Precedence|precedence]] as `*`.

| Operator | Name | `17 ? 5` | Result type |
|---|---|---|---|
| `/` | True division | `3.4` | **always `float`**, so `10 / 5` gives `2.0` |
| `//` | Floor division | `3` | `int` if both sides are `int`; `7.0 // 2` gives `3.0` |
| `%` | Remainder (modulo) | `2` | same rule as `//` |

Check: 17 = (5 × **3**) + **2**. That's `//` and `%`.

> [!warning] Negatives
> `//` rounds **down** (toward −∞), not toward zero.
> `-7 // 2` gives **-4**, and `-7 % 2` gives **1**.

## Classic uses
- `n % 2 == 0` checks whether n is even
- `total // 3600` and `total % 3600` convert seconds to hours plus the leftover seconds (QBank Q2)

Related: [[Operator Precedence]]
