---
topic:
date: "2026-12-03"
course:
tags:
  - formula
---
> [[]]
# Meaning:
- **Synonyms**:
	- $n_i$
# Formula: $n_i \propto T^{3/2}e^{-E_g/2kT}$
$$
\begin{align}
\frac{n_i(T_2)}{n_i(T_1)} &= \left(\frac{T_2}{T_1}\right)^{3/2}\exp\left[\frac{E_g}{2k}\left(\frac{1}{T_1} - \frac{1}{T_2}\right)\right] \\
R &\propto \frac{1}{n_i} \implies R_2 = R_1\,\frac{n_i(T_1)}{n_i(T_2)} \quad \text{(thermistor)}
\end{align}
$$
# Tips
- Don't forget the **2** in $2kT$.
- $k = 8.617\times10^{-5}\ \text{eV/K}$ with $E_g$ in eV.
- 300 K values: Si $1.45\times10^{10}\ \text{cm}^{-3}$, Ge $2.4\times10^{19}\ \text{m}^{-3}$.
# Uses
- Thermistor questions
# Example
- **PYQ ([[Sample PYQ - FAT 2]] Q3):** intrinsic Si thermistor is $500\ \Omega$ at 300 K. Find $R$ at 360 K, $E_g = 1.12\ \text{eV}$.
$$
\begin{align}
\frac{E_g}{2k} &= \frac{1.12}{2(8.617\times10^{-5})} = 6499\ \text{K} \\
\frac{1}{300} - \frac{1}{360} &= 5.56\times10^{-4} \\
\frac{n_i(360)}{n_i(300)} &= (1.2)^{3/2}e^{3.61} = 1.314\times36.97 \approx 48.6 \\
R_{360} &= \frac{500}{48.6} \approx 10.3\ \Omega
\end{align}
$$
