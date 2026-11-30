---
course: CSE1012
module: 1
tags:
  - python
  - operators
---
# Logical Operator Precedence

The three logical operators are **not** on the same level:

**`not` > `and` > `or`**

All three sit **below** arithmetic and comparison. So `2 + 3 > 4 and x` evaluates as `((2 + 3) > 4) and x`.

```python
True or False and False     # True or (False and False) = True or False = True
(True or False) and False   # True and False = False

not True or True            # (not True) or True = False or True = True
not (True or True)          # not True = False
```

> [!tip]
> Think of `and` as multiplication and `or` as addition. `and` binds tighter, just like `*` beats `+`.

> [!warning]
> The prof's slide 23 writes "not, and, or" on one line. That's the **order** they bind in, not one shared level.

Related: [[Operator Precedence]], [[Comparison Chaining]]
