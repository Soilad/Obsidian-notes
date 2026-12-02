---
topic:
date: "2026-12-03"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- Voltage across a PN junction at equilibrium.
- **Synonyms**:
	- Barrier potential
# Formula: $V_{bi}=\frac{kT}{e}\ln{\frac{N_{D}N_{A}}{n_{i}^2}}$
- $\frac{kT}{e}$: [[Thermal Voltage]]
- $n_i$: [[Intrinsic Carrier Concentration]]
# Tips
- $\frac{kT}{e}$ should already be in Volts ($0.02585\ \text{V}$ at 300 K)
- $N_A$, $N_D$, $n_i$ just need the same units (all cm⁻³ or all m⁻³).
- Si answers are usually $0.6$ to $0.8\ \text{V}$.
# Uses
- 
# Example
- **PYQ ([[Sample PYQ - FAT 2]] Q2):** Si at 300 K, $N_A = 5\times10^{16}$, $N_D = 2\times10^{15}$, $n_i = 1.45\times10^{10}\ \text{cm}^{-3}$.
$$
\begin{align}
\frac{N_AN_D}{n_i^2} &= \frac{10^{32}}{2.1\times10^{20}} = 4.76\times10^{11} \\
V_{bi} &= 0.02585\times\ln(4.76\times10^{11}) = 0.02585\times26.89 \approx 0.695\ \text{V}
\end{align}
$$
