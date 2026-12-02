---
topic:
date: "2026-12-02"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- Energy levels of a particle in a 1D infinite well of width $L$.
- **Synonyms**:
	- Infinite potential well
- Probability questions: see [[Particle in a line]].
# Formula: $E_{n}=\frac{n^2h^2}{8mL^2}$
$$
\begin{align}
E_n &= n^2E_1 \quad (E_2 = 4E_1,\ E_3 = 9E_1) \\
E\,(\text{eV}) &= \frac{E\,(\text{J})}{1.6\times10^{-19}}
\end{align}
$$
- $n = 1, 2, 3, \dots$
# Tips
- $E_{n}$ comes out in joules. Divide by $1.6\times10^{-19}$ to get eV.
- Convert $L$ to metres first: $1\ \text{Å} = 10^{-10}\ \text{m}$, $1\ \text{nm} = 10^{-9}\ \text{m}$.
- Find $E_1$ once, then multiply by $n^2$.
- Ground state is $n = 1$. "First excited state" is $n = 2$.
# Uses
- FAT Q1
# Example
- **PYQ ([[Sample PYQ - FAT]] Q1):** first three energy levels of an electron in a well of width $4\ \text{Å}$.
$$
\begin{align}
E_1 &= \frac{(6.63\times10^{-34})^2}{8(9.11\times10^{-31})(4\times10^{-10})^2} \\
&= 3.77\times10^{-19}\ \text{J} = 2.36\ \text{eV} \\
E_2 &= 4E_1 = 9.42\ \text{eV} \\
E_3 &= 9E_1 = 21.2\ \text{eV}
\end{align}
$$
