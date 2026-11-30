---
course: CSE1012
module: 4
tags:
  - python
  - numpy
  - fat
source: "[[Python_Module_4_VITAP.pptx]] slides 27–36, [[Lab 6 LE QP (NumPy).pdf]]"
---
# NumPy

The syllabus line is "Matrix Operations using NumPy". In the slides that means making 2-D arrays and doing matrix maths on them. The Lab FAT also tests flattening.

```python
import numpy as np
```
If it isn't installed: `python -m pip install numpy`

## Creating arrays
```python
A = np.array([[1, 2], [3, 4]])   # 2-D array = matrix
Z = np.zeros((2, 3), dtype=int)  # [[0 0 0], [0 0 0]]
O = np.ones((2, 2))              # [[1. 1.], [1. 1.]]  (floats by default)
```
Pass the shape as a **tuple**: `np.zeros((2, 3))`, not `np.zeros(2, 3)`.

## Attributes
| Attribute | Meaning | `A` above |
|---|---|---|
| `A.shape` | `(rows, columns)` | `(2, 2)` |
| `A.ndim` | number of dimensions | `2` |
| `A.size` | total number of elements | `4` |

## Indexing: `A[row, column]` (zero-based)
```python
A[1, 0]   # 3        row 1, col 0
A[0, :]   # [1 2]    whole row 0
A[:, 1]   # [2 4]    whole column 1
```
A colon `:` means "everything along that axis".

## Arithmetic (element by element)
```python
B = np.array([[5, 6], [7, 8]])
A + B   # [[ 6  8] [10 12]]
B - A   # [[4 4] [4 4]]
2 * A   # [[2 4] [6 8]]    a scalar applies to every cell
```
Keep both arrays the **same shape**.

## Two kinds of multiplication
| | Operator | Result for A, B |
|---|---|---|
| Element-wise | `A * B` | `[[ 5 12] [21 32]]` |
| **Matrix product** | `A @ B` | `[[19 22] [43 50]]` |

> [!warning] Exam favourite
> `A * B` is **not** matrix multiplication. Use `@`.
> For `@` the **inner dimensions must match**: `(m × n) @ (n × p)` gives `(m × p)`. If they don't match, you get an error.

Check by hand: top-left of `A @ B` = 1·5 + 2·7 = **19**.

## Transpose and sums
```python
A.T            # [[1 3] [2 4]]   rows ↔ columns
A.sum()        # 10              everything
A.sum(axis=0)  # [4 6]           down the rows → one result per COLUMN
A.sum(axis=1)  # [3 7]           across the columns → one result per ROW
```
> [!tip] Remembering the axis
> **axis=0 collapses rows** (you get column totals). **axis=1 collapses columns** (you get row totals).
> `.mean(axis=…)` works the same way.

## Application: student marks matrix (slide 32)
Rows are students and columns are subjects.
```python
marks = np.array([[80, 70, 90],
                  [60, 75, 81]])
averages = marks.mean(axis=1)
print(averages)        # [80. 72.]
print(averages >= 75)  # [ True False]
```
A comparison on an array gives an array of True/False values.

## Flattening 2-D → 1-D (Lab FAT, Lab 6)
```python
X = np.array([[1, 2, 3], [4, 5, 6]])
X.flatten()            # [1 2 3 4 5 6]   row-major (reads across rows)
X.ravel()              # [1 2 3 4 5 6]   same result
X.flatten(order='F')   # [1 4 2 5 3 6]   column-major (reads down columns)
X.flatten().size       # 6
```

### Lab FAT solution: reading a matrix from input
```python
import numpy as np
rows = int(input())
cols = int(input())
data = []
for _ in range(rows):
    data.append(list(map(int, input().split())))
arr = np.array(data)

print("Array:")
print(arr)
print("Shape:", arr.shape)
print("Flatten (row-major):", arr.flatten())
print("Ravel:", arr.ravel())
print("Flatten (column-major):", arr.flatten(order='F'))
print("Flattened Size:", arr.flatten().size)
```
`list(map(int, input().split()))` turns one line like `1 2 3` into `[1, 2, 3]`. Memorise it for every matrix-input question.

## Common mistake (slide 33)
A matrix product error means the inner dimensions don't match. Check `.shape` on both arrays.

## Practice (slides 34–36)
- Which operator gives a matrix product? → `@`
- Make a 2×3 array and find the row totals:
  ```python
  A = np.array([[1, 2, 3], [4, 5, 6]])
  print(A.sum(axis=1))   # [ 6 15]
  ```

Related: [[CSE1012]]
