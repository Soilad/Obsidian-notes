# $n_{0} = N_{c}\exp{(-\frac{E_{C} - E_{F}}{kT})}$
- $N_{c}$: Effective density in conduction band
- $E_{C}-E_{F}$: Fermi energy with respect to conduction band
# $p_{0} = N_{v}\exp{(-\frac{E_{F} - E_{V}}{kT})}$
- $N_{v}$: Effective density in valence band
- $E_{F}-E_{V}$: Fermi energy with respect to valence band

## Tips
- If $T \neq 300\ \text{K}$, scale $N_v$ or $N_c$ first: [[Effective Density of States]]
- Recompute $kT$: [[Thermal Voltage]]

## Example (PYQ, [[Sample PYQ - FAT]] Q2)
Hole concentration in Si at 400 K, $E_F - E_v = 0.25\ \text{eV}$, $N_v(300\ \text{K}) = 1.04\times10^{19}\ \text{cm}^{-3}$.
$$
\begin{align}
N_v(400) &= 1.04\times10^{19}\left(\frac{400}{300}\right)^{3/2} = 1.60\times10^{19}\ \text{cm}^{-3} \\
kT &= 0.03447\ \text{eV} \\
p_0 &= 1.60\times10^{19}\,e^{-0.25/0.03447} \approx 1.13\times10^{16}\ \text{cm}^{-3}
\end{align}
$$
