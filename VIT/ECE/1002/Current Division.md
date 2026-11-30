---
date: "2026-11-30"
course:
tags:
  - ece
---
> 
# Statement
- $R_1$ and $R_T$ are in parallel across a source $V$, and the total current is $I_T$. $R_T$ is the equivalent resistance of the other branches. Find the current $I_1$ through $R_1$ and $I_{RT}$ through $R_T$.
# Circuit
```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[scale=0.8, transform shape]
% Nodes
\coordinate (A) at (0,3);
\coordinate (B) at (4,3);
\coordinate (C) at (4,0);
\coordinate (D) at (0,0);
\coordinate (E) at (8,3);
\coordinate (F) at (8,0);

% Components
\draw (D) to[battery1, l=$V$] (A);
\draw (A) -- (B);
\draw (B) to[R, l=$R_1$, *-*] (C);
\draw (B) -- (E);
\draw (E) to[R, l=$R_T$, *-*] (F);
\draw (C) -- (D);
\draw (F) -- (C);

% Node labels
\node[above] at (A) {$A$};
\node[above] at (B) {$B$};
\node[above] at (E) {$E$};
\end{circuitikz}
\end{document}
```
# Formulae
- Ohm's law: $V = IR$, so $I = V/R$
- Two resistors in parallel, total current $I_T$ entering the junction:
  - $I_1 = I_T \cdot \dfrac{R_T}{R_1 + R_T}$
  - $I_{RT} = I_T \cdot \dfrac{R_1}{R_1 + R_T}$
- General case: $N$ branches in parallel, total current $I_T$ entering the junction, conductance $G_k = 1/R_k$:
  - $I_k = I_T \cdot \dfrac{G_k}{G_{eq}} = I_T \cdot \dfrac{R_{eq}}{R_k}$
  - $G_{eq} = \sum_{j=1}^{N} G_j = \sum_{j=1}^{N} \dfrac{1}{R_j}$
  - $R_{eq} = \dfrac{1}{G_{eq}} = \left(\sum_{j=1}^{N} \dfrac{1}{R_j}\right)^{-1}$
- Two branches, $R_1$ and $R_T$: $R_{eq} = \dfrac{R_1 R_T}{R_1 + R_T}$, which gives the two-branch form above.
- Generalized: for any branch $k$ with resistance $R_k$ and the rest of the network reduced to $R_T$, $I_k = I_T \cdot \dfrac{R_T}{R_k + R_T}$ when there are only two branches.
- AC circuits: replace each $R$ with impedance $Z$ and each conductance with admittance $Y = 1/Z$, so $I_k = I_T \cdot \dfrac{Y_k}{Y_{eq}}$.
- Check: $I_1 + I_2 = I_T$

# Analysis
- Current divides between parallel branches. Each branch has the same voltage across it, so $V = I_1 R_1 = I_{RT} R_T$.
- Current splits in proportion to conductance, so the branch with the **smaller** resistance takes **more** current.
- The current divider formula only applies to branches in parallel. Series elements carry the same current, so there is nothing to divide.
- Check the answer: the branch currents must sum to $I_T$, and $I_1 R_1 = I_{RT} R_T$.

# Examples
- $I_T = 6\,\text{A}$, $R_1 = 3\,\Omega$, $R_T = 6\,\Omega$
  - $I_1 = 6 \cdot \dfrac{6}{3+6} = 4\,\text{A}$
  - $I_{RT} = 6 \cdot \dfrac{3}{3+6} = 2\,\text{A}$
  - Check: $I_1 + I_{RT} = 6\,\text{A}$ and $4 \cdot 3 = 2 \cdot 6 = 12\,\text{V}$

# Uses
- Finding branch currents without solving the full mesh or nodal equations
- Ammeter shunts, where a small resistor takes most of the current so the meter only sees a fraction of it
- Splitting load current between parallel loads or LED strings
