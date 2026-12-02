---
topic:
date: "2026-12-02"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- Voltage across a current-carrying strip, perpendicular to both $I$ and $B$.
- **Synonyms**:
	- Hall emf
# Formula: $V_{H} = \frac{IB}{nqt}$
- $n$: carrier density, $t$: thickness along $B$
- With [[Hall Coefficient]]: $V_H = \frac{R_H IB}{t}$
- Given current density $J$: $V_H = R_H JBd$ ($d$ = dimension $V_H$ is measured across)
$$
\begin{align}
n &= \frac{IB}{e\,t\,V_H} \quad \text{(carrier concentration)} \\
v_d &= \frac{V_H}{Bw} \quad \text{(drift velocity, } w = \text{width)}
\end{align}
$$
# Tips
- Given **$I$**: divide by thickness $t$. Given **$J$**: multiply by the "thickness" in the question.
- $1\ \text{gauss} = 10^{-4}\ \text{T}$. Convert mm and mV too.
- Sign of $V_H$ gives carrier type (electrons vs holes).
# Uses
- Carrier density, [[Drift Velocity]], [[Hall Coefficient]]
# Example
- **PYQ ([[Sample PYQ - FAT]] Q3):** $I = 0.2\ \text{A}$, $t = 0.25\ \text{mm}$, $w = 4\ \text{mm}$, $V_H = 0.12\ \text{mV}$, $B = 2500\ \text{G} = 0.25\ \text{T}$.
$$
\begin{align}
\text{(a) } n &= \frac{IB}{e\,t\,V_H} = \frac{0.2\times0.25}{1.6\times10^{-19}\times0.25\times10^{-3}\times0.12\times10^{-3}} \approx 1.04\times10^{25}\ \text{m}^{-3} \\
\text{(b) } v_d &= \frac{V_H}{Bw} = \frac{0.12\times10^{-3}}{0.25\times4\times10^{-3}} = 0.12\ \text{m/s}
\end{align}
$$

- **PYQ ([[Sample PYQ - FAT 2]] Q4a):** n-type, $N_D = 10^{22}\ \text{m}^{-3}$, $J = 300\ \text{A/m}^2$, $B = 0.4\ \text{T}$, sample $2\ \text{mm}$.
$$
\begin{align}
R_H &= \frac{1}{ne} = 6.25\times10^{-4}\ \text{m}^3/\text{C} \\
V_H &= R_HJBd = 6.25\times10^{-4}\times300\times0.4\times2\times10^{-3} = 0.15\ \text{mV}
\end{align}
$$
