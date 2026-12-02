---
topic:
date: "2026-12-03"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- Probability of finding a particle in part of a 1D box of width $L$.
- **Synonyms**:
	- Wavefunction of a particle in a box
- Energy levels: see [[Particle in a box]].
# Formula: $\psi = \sqrt{\frac{2}{L} }\sin{\frac{n\pi x}{L}}$
$$
\begin{align}
\psi^2 &= \frac{2}{L}\sin^{2}{\frac{n\pi x}{L}} \\
P_{n} &= \int_{x_1}^{x_2} \psi^2\, dx = \left[\frac{x}{L} - \frac{1}{2n\pi}\sin{\frac{2n\pi x}{L}}\right]_{x_1}^{x_2} \\
P_{0 \to L/4} &= 0.25 - \frac{\sin(n\pi/2)}{2n\pi}
\end{align}
$$
# Tips
- Memorise the final bracket form so you can skip the integration.
- Calculator in **radians**.
- Ground state is $n = 1$, first excited state is $n = 2$.
# Uses
- FAT Q1
# Example
- **PYQ ([[Sample PYQ - FAT 2]] Q1):** probability between $x = 0$ and $x = 0.25L$ in the ground state and first excited state.
$$
\begin{align}
n = 1:\quad P &= 0.25 - \frac{\sin(\pi/2)}{2\pi} = 0.25 - 0.159 \approx 0.091\ (9.1\%) \\
n = 2:\quad P &= 0.25 - \frac{\sin\pi}{4\pi} = 0.25\ (25\%)
\end{align}
$$
