---
date: "{{date}}"
course:
tags:
  - ece
---
> 
# Statement
- 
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

% Components
\draw (D) to[battery1, l=$V$] (A);
\draw (A) to[R, l=$R_1$, *-*] (B);
\draw (B) to[R, l=$R_2$, -*] (C);
\draw (C) -- (D);

% Node labels
\node[above] at (A) {$A$};
\node[above] at (B) {$B$};
\end{circuitikz}
\end{document}
```
# Formulae
- $V = IR$
# Analysis
- 
# Examples
- 
# Uses
- 
