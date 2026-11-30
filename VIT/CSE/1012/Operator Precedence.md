---
course: CSE1012
module: 1
tags:
  - python
  - operators
  - fat
source: "[[module1_python_Presentation_VITAP.pdf]] slides 22–24, [[Module_1_Python_QBank_Answers.doc]] Q9"
---
# Operator Precedence

**Precedence** decides which operator Python applies first when an expression has more than one operator. Higher precedence goes first.

## The order (high → low)

| Rank | Operators | Name |
|---|---|---|
| 1 | `( )` | Parentheses |
| 2 | `**` | Power |
| 3 | `-x` `+x` | Unary minus / plus |
| 4 | `*` `/` `//` `%` | Multiply, divide, floor divide, remainder |
| 5 | `+` `-` | Add, subtract |
| 6 | `==` `!=` `<` `>` `<=` `>=` | Comparison |
| 7 | `not` | Logical NOT |
| 8 | `and` | Logical AND |
| 9 | `or` | Logical OR |
| 10 | `=` `+=` `-=` … | Assignment (always last) |

> [!warning] The slide simplifies two things
> Slide 23 lists only 6 levels. It skips **unary minus** and puts `not, and, or` on one line. They actually have three separate levels. See [[Unary Minus and Power]] and [[Logical Operator Precedence]].

## Mnemonic
**P E M A C L**: **P**arentheses, **E**xponent, **M**ultiply/divide, **A**dd/subtract, **C**ompare, **L**ogic (`not` → `and` → `or`).

## Same-level operators
When two operators have the same precedence, [[Associativity]] decides the order: left to right, except `**`.

## Atomic notes
- [[Associativity]]
- [[Unary Minus and Power]]
- [[Division Operators]]
- [[Logical Operator Precedence]]
- [[Comparison Chaining]]
- [[Evaluating Expressions Step by Step]]

> [!tip]
> When in doubt, add brackets. The prof's slide says: "Use brackets to make intent clear."

Related: [[CSE1012]]
