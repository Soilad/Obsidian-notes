---
topic: Maxima & Minima of f(x, y)
date: 2026-11-22
course: MAT1001
aliases:
  - Hessian
tags:
  - formula
---
> [[Gradient]] · [[Taylor's Series]] · [[Second Derivative Test]]

# Hessian Matrix
The matrix of all second-order partial derivatives of $f(x, y)$:
$$
H = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}
$$
- For nice (smooth) functions $f_{xy} = f_{yx}$, so $H$ is symmetric.
- Its determinant is the **discriminant**:
$$
D = \det H = f_{xx}\,f_{yy} - \left(f_{xy}\right)^2
$$

> [!info] Why it matters
> Near a critical point the gradient is zero, so the [[Taylor's Series]] of $f$ is
> $f(a+h, b+k) \approx f(a,b) + \tfrac12\left(f_{xx}h^2 + 2f_{xy}hk + f_{yy}k^2\right)$.
> The Hessian decides the sign of that quadratic part: always positive (bowl up), always negative (bowl down), or mixed (saddle).

# Example: Q5 from [[Practice FAT Paper]]
For $h(x, y) = x^4 + y^4 - 4xy + 1$:
$$
h_{xx} = 12x^2, \qquad h_{yy} = 12y^2, \qquad h_{xy} = h_{yx} = -4
$$
$$
H = \begin{bmatrix} 12x^2 & -4 \\ -4 & 12y^2 \end{bmatrix},
\qquad D = 144x^2y^2 - 16
$$
At $(1, 1)$: $H = \begin{bmatrix} 12 & -4 \\ -4 & 12 \end{bmatrix}$, $D = 128$.

The full classification of the critical points is in [[Second Derivative Test]].

# Uses
- The [[Second Derivative Test]] for max, min and saddle points
- The second-order terms of the [[Taylor's Series]] in two variables
