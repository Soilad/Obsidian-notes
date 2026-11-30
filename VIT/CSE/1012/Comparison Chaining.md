---
course: CSE1012
module: 1
tags:
  - python
  - operators
---
# Comparison Chaining

All comparison operators (`== != < > <= >=`) share one [[Operator Precedence|precedence]] level. Python **chains** them instead of evaluating them left to right.

`a < b < c` means `a < b and b < c`

```python
1 < 2 < 3        # 1 < 2 and 2 < 3, so True
0 <= mark <= 100 # range check in one line
```

> [!warning] Trap
> `5 > 3 == True` gives **False**.
> It expands to `5 > 3 and 3 == True`, and `3 == True` is False.
> It does **not** mean `(5 > 3) == True`.

Related: [[Operator Precedence]], [[Logical Operator Precedence]]
