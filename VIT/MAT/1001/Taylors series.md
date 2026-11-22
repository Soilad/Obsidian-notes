---
topic:
date: "2026-11-22"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- Polynomial approximation of a function
# Formula:
$$
\begin{align}
f(x, y) &\approx f(a,b) \\
&+ \frac{1}{1!}((x-a)\cdot f_{x}(a,b) + (y-b)\cdot f_{y}(a,b)) \\
&+ \frac{1}{2!}((x-a)^2\cdot f_{xx}(a,b) + (y-b)^2\cdot f_{yy} + 2(x-a)(y-b)\cdot f_{xy}(a,b)) \\
\end{align}
$$
# Tips
- The derivatives are only calculating the coefficient of the polynomials
# Uses
- 
# Example
- 