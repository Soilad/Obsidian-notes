---
topic: Maxima & Minima of f(x, y)
date: 2026-11-22
course: MAT1001
tags:
  - formula
---
> [[Hessian Matrix]] · [[Gradient]] · [[Concavity]] · [[Lagrange Multiplier]]

# Second Derivative Test (two variables)

## Step 1: Find the critical points
Solve both equations at once:
$$
f_x = 0, \qquad f_y = 0
$$
> [!danger] Common mistakes
> - Watch out buddy bcuz dividing by variables to factor stuff out can also happen here

## Step 2: Find the second partials
$f_{xx},\ f_{yy},\ f_{xy}$, and build the discriminant ($\det$ of the [[Hessian Matrix]]):
$$
D = f_{xx}f_{yy} - f_{xy}^2
$$

## Step 3: Classify each critical point $(a, b)$

| $D(a,b)$ | $f_{xx}(a,b)$ | Result                             |
| -------- | ------------- | ---------------------------------- |
| $D > 0$  | $f_{xx} > 0$  | **Local minimum**                  |
| $D > 0$  | $f_{xx} < 0$  | **Local maximum**                  |
| $D < 0$  | —             | **Saddle point**                   |
| $D = 0$  | —             | **Test fails**, use another method |

> [!tip] Memory trick
> - $D > 0$ means you can treat $f_{x x}$ like a second derivative test for 1 variable
> - $D < 0$ means it curves up in one direction and down in another, which is a saddle.

> [!danger] Common mistakes
> - Check the sign of $D$ **first**. Looking only at $f_{xx}$ is wrong.
> - When solving $f_x = 0,\ f_y = 0$, don't divide by a variable. Factor instead (same rule as in [[Lagrange Multiplier]]), or you lose solutions like $x = 0$.
> - Plug each critical point in **separately**. $D$ usually changes from point to point.
## One-variable version (for comparison)
For $f(x)$ with $f'(c) = 0$: $f''(c) > 0$ gives a min, $f''(c) < 0$ gives a max, and $f''(c) = 0$ means the test fails. (Used in Q1(b) of [[Practice FAT Paper]].)

# Example: Q5 from [[Practice FAT Paper]]
> The height of a terrain is $h(x, y) = x^4 + y^4 - 4xy + 1$. Find all critical points and classify each.

## Step 1: Critical points
$$
\begin{align}
h_x &= 4x^3 - 4y = 0 \implies y = x^3 \\
h_y &= 4y^3 - 4x = 0 \implies x = y^3
\end{align}
$$
Substitute $y = x^3$ into $x = y^3$:
$$
x = (x^3)^3 = x^9 \implies x^9 - x = 0 \implies x(x^8 - 1) = 0
$$
$$
\implies x(x^4-1)(x^4+1) = 0 \implies x = 0,\ 1,\ -1 \quad (x^4 + 1 \neq 0)
$$
Then $y = x^3$ gives:

| $x$ | $y = x^3$ | Critical point |
| --- | --- | --- |
| $0$ | $0$ | $(0, 0)$ |
| $1$ | $1$ | $(1, 1)$ |
| $-1$ | $-1$ | $(-1, -1)$ |

## Step 2: Hessian
$$
h_{xx} = 12x^2, \qquad h_{yy} = 12y^2, \qquad h_{xy} = -4
$$
$$
H = \begin{bmatrix} 12x^2 & -4 \\ -4 & 12y^2 \end{bmatrix},
\qquad D = (12x^2)(12y^2) - (-4)^2 = 144x^2y^2 - 16
$$

## Step 3: Classify

| Point | $h_{xx}$ | $D = 144x^2y^2 - 16$ | Result | $h$ value |
| --- | --- | --- | --- | --- |
| $(0, 0)$ | $0$ | $0 - 16 = -16 < 0$ | **Saddle point** | $1$ |
| $(1, 1)$ | $12 > 0$ | $144 - 16 = 128 > 0$ | **Local minimum** | $1 + 1 - 4 + 1 = -1$ |
| $(-1, -1)$ | $12 > 0$ | $144 - 16 = 128 > 0$ | **Local minimum** | $1 + 1 - 4 + 1 = -1$ |

> [!success] Answer
> - $(0, 0)$ is a **saddle point** ($D = -16$).
> - $(1, 1)$ and $(-1, -1)$ are **local minima** with $h_{\min} = -1$ ($D = 128 > 0$, $h_{xx} = 12 > 0$).
>
> In terrain terms, there are two valleys at $(\pm1, \pm1)$ and a mountain pass (saddle) at the origin between them.

# Uses
- Classifying critical points of $f(x, y)$ as max, min or saddle
- Optimisation problems without a constraint (with a constraint, use [[Lagrange Multiplier]])
