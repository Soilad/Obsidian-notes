---
topic:
date: "2026-11-19"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- the closed [[Line Integrals]] on a function = enclosed [[Surface Integral]] of [[Curl]]
# Formula: $\oint_{C} \vec{F}\cdot d\vec{r} = \iint (\nabla \times \vec{F}) dA$
$$
\begin{align}
\oint_{C} \vec{F}\cdot d\vec{r} = \iint (\nabla \times \vec{F}) dA\\
\implies \oint Pdx+Qdy = \iint (Q_{x}-P_{y})dA
\end{align}
$$
## Tangential Form (Circulation–Curl)
- measures **circulation** of $\vec{F}=\langle P,Q\rangle$ *along* $C$ (counterclockwise, positively oriented)
$$
\oint_{C} \vec{F}\cdot\hat{T}\,ds = \oint_{C} P\,dx+Q\,dy = \iint_{R} \left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right) dA
$$
- $(\nabla\times\vec{F})\cdot\hat{k} = Q_{x}-P_{y}$ is the circulation density (curl)
## Normal / Flux Form (Flux–Divergence)
- measures **flux** of $\vec{F}$ *across* $C$ (outward normal $\hat{n}$)
$$
\oint_{C} \vec{F}\cdot\hat{n}\,ds = \oint_{C} P\,dy-Q\,dx = \iint_{R} \left(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}\right) dA
$$
- $\nabla\cdot\vec{F} = P_{x}+Q_{y}$ is the flux density (divergence)
# Tips
- don't take $\hat{i}$ or $\hat{j}$ when computing curl
- if they ask for verification just compute both $\oint Pdx+Qdy, \iint (Q_{x}-P_{y})dA$
- the surface integral's components are ordered by the differentiating variable
# Uses
- 
# Example
- 