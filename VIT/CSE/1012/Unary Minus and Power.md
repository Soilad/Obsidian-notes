---
course: CSE1012
module: 1
tags:
  - python
  - operators
---
# Unary Minus and Power

`**` binds **tighter** than a minus sign written in front of a number. So Python applies the power first, then the minus.

```python
-2 ** 2      # -(2 ** 2) = -4
(-2) ** 2    # 4
```

When the minus is on the **right** side of `**`, it applies to the exponent:
```python
2 ** -1      # 2 ** (-1) = 0.5
```

> [!warning]
> `-2 ** 2` gives **-4**. If you want to square a negative number, bracket it: `(-2) ** 2`.

This level isn't on the prof's slide 23 table. Unary minus sits between `**` and `* / // %`.

Related: [[Operator Precedence]], [[Associativity]]
