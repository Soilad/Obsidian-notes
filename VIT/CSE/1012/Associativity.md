---
course: CSE1012
module: 1
tags:
  - python
  - operators
---
# Associativity

**Associativity** is the tie-breaker for operators with the **same** [[Operator Precedence|precedence]]. It decides which one runs first.

| Operators | Direction |
|---|---|
| `*` `/` `//` `%` `+` `-` and most others | **Left → right** |
| `**` | **Right → left** |

## Left → right
```python
100 / 10 / 2    # (100 / 10) / 2 = 10.0 / 2 = 5.0
18 - 7 % 4 * 2  # % and * are equal: (7 % 4) * 2 = 6, then 18 - 6 = 12
```

## Right → left (`**` only)
```python
2 ** 3 ** 2     # 2 ** (3 ** 2) = 2 ** 9 = 512
(2 ** 3) ** 2   # 8 ** 2 = 64
```

> [!warning] Exam trap
> `2 ** 3 ** 2` is **512**, not 64. Power stacks from the top down, the same way it does in maths: $2^{3^2}$.

Related: [[Operator Precedence]]
