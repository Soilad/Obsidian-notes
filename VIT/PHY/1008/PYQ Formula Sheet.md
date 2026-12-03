---
date: "2026-12-03"
course: PHY1008
tags:
  - formula
  - pyq
---
# PHY1008 Modern Physics: Most Repeated PYQ Formulas

> [!info] Source
> Tallied from every paper in `PYQs/` (69 unique papers, Fall 2021-22 to Winter 2022-23; `PHY1008 (5)` and `(13)` are duplicates of `(1)` and `(3)`). The counts are how many papers used the formula, give or take a couple.

> [!tip] Exam pattern
> - **CAT-1:** Modules 1–2 (interference, diffraction)
> - **CAT-2:** 1 question from Module 2 (resolving power/grating), then Module 3 (quantum)
> - **FAT:** Q1 = Module 3 (box), Q2–Q4 = Module 4 (semiconductors), Q5–Q6 = Module 5 (magnetism)

## Ranking at a glance

| Tier | Formula                                                                                                                                                         | ~Papers  |     |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --- |
| ★★★  | Particle in a box $E_n = \frac{n^2h^2}{8mL^2}$                                                                                                                  | 35       |     |
| ★★★  | $M = \chi H$, $B = \mu_0(H+M)$, $\mu_r = 1+\chi$                                                                                                                | 30       |     |
| ★★★  | Newton's rings $D_n^2 = 4n\lambda R/\mu$                                                                                                                        | 27       |     |
| ★★★  | de Broglie $\lambda = h/\sqrt{2mK}$                                                                                                                             | 24       |     |
| ★★★  | Uncertainty $\Delta x\,\Delta p \ge \hbar/2$                                                                                                                    | 21       |     |
| ★★★  | Group velocity $v_g = v_p - \lambda\frac{dv_p}{d\lambda}$                                                                                                       | 21       |     |
| ★★★  | Grating $(a+b)\sin\theta = n\lambda$                                                                                                                            | 20       |     |
| ★★★  | Conductivity $\sigma = e(n\mu_e + p\mu_h)$                                                                                                                      | 20       |     |
| ★★   | Thin film $2\mu t\cos r$                                                                                                                                        | 17       |     |
| ★★   | Saturation magnetization $M_s = N n_B \mu_B$                                                                                                                    | 16       |     |
| ★★   | Hall effect $R_H = 1/ne$                                                                                                                                        | 14       |     |
| ★★   | Probability in a box                                                                                                                                            | 13       |     |
| ★★   | Single slit $a\sin\theta = n\lambda$                                                                                                                            | 13       |     |
| ★★   | Thermistor / $n_i$ at two temperatures                                                                                                                          | 13       |     |
| ★★   | Intrinsic concentration $n_i = \sqrt{N_cN_v}\,e^{-E_g/2kT}$                                                                                                     | 12       |     |
| ★★   | YDSE fringe width $\beta = \lambda D/d$                                                                                                                         | 12       |     |
| ★    | Photon from box transition, Rayleigh criterion, intrinsic Fermi level, $n_0/p_0$ from $E_F$, solar cell, B–H curve, LED, grating resolving power, normalisation | 5–9 each |     |

---

## Module 1: Interference (CAT-1)

### ★★★ Newton's rings → [[Newton Rings]]
$$
\begin{align}
\text{Dark (reflected): } D_n^2 &= \frac{4n\lambda R}{\mu} \qquad \text{Bright: } D_n^2 = \frac{2(2n-1)\lambda R}{\mu} \\
\lambda &= \frac{D_{n+p}^2 - D_n^2}{4pR} \\
\mu_{\text{liquid}} &= \frac{D_{\text{air}}^2}{D_{\text{liquid}}^2} \quad\text{(same ring)} \\
t &= \frac{r^2}{2R} = \frac{D^2}{8R} \quad\text{(air film thickness)}
\end{align}
$$
- In air, $\mu = 1$. Immersing in a liquid shrinks the rings: $D \propto 1/\sqrt{\mu}$.
- "Ring $n$ for $\lambda_1$ coincides with ring $n+1$ for $\lambda_2$" gives $n\lambda_1 = (n+1)\lambda_2$.

### ★★ Thin film → [[Thin Film]]
$$
\begin{align}
\text{Path difference} &= 2\mu t\cos r, \qquad \cos r = \sqrt{1 - \frac{\sin^2 i}{\mu^2}} \\
\text{Reflected, film in air: bright } 2\mu t\cos r &= \left(n+\tfrac12\right)\lambda, \quad \text{dark } 2\mu t\cos r = n\lambda
\end{align}
$$
- At normal incidence, $\cos r = 1$.
- **Common trap:** count the phase reversals. When the film sits on a denser medium (MgF₂ 1.38 on glass 1.5, or oil 1.25 on water 1.33), **both** surfaces reverse, so the conditions **swap** (bright $= n\lambda$, dark $= (n+\frac12)\lambda$).
- "Which visible wavelengths are reflected or missing?" Solve for $\lambda$ with $n = 1, 2, 3, \dots$ and keep the values between 400 and 700 nm.

### ★★ Young's double slit → [[Fringe Width]], [[Path & Phase Difference]]
$$
\begin{align}
\beta &= \frac{\lambda D}{d}, \qquad y_{\text{bright}} = \frac{n\lambda D}{d}, \qquad y_{\text{dark}} = \frac{(2n-1)\lambda D}{2d} \\
\text{Path difference} &= \frac{yd}{D} \qquad (\text{or } d\sin\theta) \\
\text{Same spot, two }\lambda\text{: } n_1\lambda_1 &= n_2\lambda_2 \quad (\text{fringes in a fixed segment} \propto 1/\lambda)
\end{align}
$$

### ★ Thin sheet in one beam (≈5)
$$
\text{Shift} = \frac{(\mu-1)tD}{d}, \qquad \text{central fringe moves to the } n^{\text{th}}\text{: } (\mu-1)t = n\lambda
$$

### Rare (2–4 papers each)
$$
\begin{align}
\text{Intensity: } I &= a_1^2 + a_2^2 + 2a_1a_2\cos\phi, \qquad \frac{I_{max}}{I_{min}} = \left(\frac{a_1+a_2}{a_1-a_2}\right)^2, \qquad \frac{a_1}{a_2} = \sqrt{\frac{I_1}{I_2}} \\
\text{Air wedge: } \beta &= \frac{\lambda}{2\theta},\ \theta = \frac{t}{L} \implies t = \frac{\lambda L}{2\beta} \quad \text{or } t = \frac{N\lambda}{2}\ (N \text{ dark bands}) \\
\text{Michelson: } d &= \frac{N\lambda}{2}
\end{align}
$$
→ [[Michelson Interferometer]]

---

## Module 2: Diffraction and resolution (CAT-1, and 1 question in CAT-2)

### ★★★ Diffraction grating → [[Diffraction Grating]]
$$
\begin{align}
(a+b)\sin\theta &= n\lambda, \qquad a+b = \frac{1}{N} \quad (N = \text{lines per metre}) \\
n_{max} &= \frac{a+b}{\lambda} \quad (\text{round down}) \\
\text{Overlapping orders: } n\lambda_1 &= (n+1)\lambda_2 \\
\text{On a screen: } \tan\theta &= \frac{x}{D}
\end{align}
$$
- Convert lines/cm to lines/m first (×100). For lines/inch, 1 inch = 2.54 cm.
- Na doublet angular separation: find $\theta$ for 5890 Å and 5896 Å, then subtract.

### ★★ Single slit (Fraunhofer) → [[Single Slit]]
$$
\begin{align}
\text{Minima: } a\sin\theta &= n\lambda \\
\text{Central max: angular width} &= \frac{2\lambda}{a}, \qquad \text{linear width} = \frac{2\lambda D}{a} \\
\text{Secondary maxima: } a\sin\theta &\approx \left(n+\tfrac12\right)\lambda \\
\text{Total number of minima} &= 2\left\lfloor \frac{a}{\lambda} \right\rfloor
\end{align}
$$

### ★ Resolving power
$$
\begin{align}
\text{Grating: } \frac{\lambda}{d\lambda} &= nN_{\text{total}}, \qquad N_{\text{total}} = (\text{lines per cm}) \times (\text{width in cm}) \\
\text{Telescope / eye (Rayleigh): } \theta &= \frac{1.22\lambda}{D}, \qquad \text{separation} = \theta \times \text{distance}, \qquad \text{RP} = \frac{1}{\theta} \\
\text{Microscope: } d_{min} &= \frac{0.61\lambda}{NA}
\end{align}
$$
→ [[Rayleigh's Criterion]], [[Telescope Resolution]], [[Microscope Resolution Formula]]
- For a radio telescope, $\lambda = c/f$.

### Rare
- Double-slit missing orders: $\frac{a+b}{a} = \frac{n}{m}$. Interference fringes inside the central diffraction maximum: $\frac{2(a+b)}{a} - 1$. → [[Double Slit]]
- [[Bragg's Law]] $2d\sin\theta = n\lambda$ (older 2021-22 papers only)

---

## Module 3: Quantum mechanics (CAT-2, and FAT Q1)

### ★★★ Particle in a 1D box → [[Particle in a box]]
$$
\begin{align}
E_n &= \frac{n^2h^2}{8mL^2} = n^2E_1 \\
\text{Electron shortcut: } E_1 &\approx \frac{37.7\ \text{eV}}{(L\text{ in Å})^2} = \frac{0.377\ \text{eV}}{(L\text{ in nm})^2} \\
E &\propto \frac{n^2}{mL^2} \quad \text{(for "mass } 2m\text{, width } L/2\text{" ratio questions)} \\
\text{Width from } E_1\text{: } L &= \frac{h}{\sqrt{8mE_1}}
\end{align}
$$
- **Ground = $n=1$, first excited = $n=2$, second excited = $n=3$, fourth excited = $n=5$.** Papers test this wording a lot.
- Convert eV to J: $\times 1.6\times10^{-19}$.

**★ Photon from a transition (≈9):**
$$
\Delta E = (n_i^2 - n_f^2)E_1 = h\nu = \frac{hc}{\lambda}, \qquad \lambda(\text{nm}) = \frac{1240}{\Delta E(\text{eV})}
$$
**★ de Broglie wavelength in the box (≈6):** $\lambda_n = \dfrac{2L}{n}$

### ★★★ de Broglie wavelength → [[De Broglie Wavelength]], [[Electron Accelerated Through Potential]]
$$
\begin{align}
\lambda &= \frac{h}{p} = \frac{h}{mv} = \frac{h}{\sqrt{2mK}} = \frac{h}{\sqrt{2meV}} \\
\text{Electron: } \lambda &= \frac{12.27}{\sqrt{V}}\ \text{Å} \\
\text{From } \psi = Ae^{ikx}\text{: } \lambda &= \frac{2\pi}{k}, \quad p = \hbar k, \quad K = \frac{p^2}{2m}
\end{align}
$$
- Ratio questions: $\lambda \propto \dfrac{1}{\sqrt{mK}}$. For a proton and a deuteron with the same $K$: $\lambda_p/\lambda_d = \sqrt{2}$.
- Big objects (ball, person) give a tiny $\lambda$, so quantum effects aren't noticeable. Questions often ask for this conclusion.

### ★★★ Heisenberg uncertainty
$$
\begin{align}
\Delta x\,\Delta p &\ge \frac{\hbar}{2} = \frac{h}{4\pi} \\
\text{Given \% accuracy: } \Delta p &= m\,\Delta v = m v \times \frac{\%}{100} \\
\text{Given } \Delta E \text{ of KE: } \Delta p &= \frac{m\,\Delta E}{p} = \frac{\Delta E}{v} \\
\text{Confined in width } L\text{: } \Delta x = L,\ \ \Delta p &\ge \frac{\hbar}{2L},\ \ K \approx \frac{(\Delta p)^2}{2m}
\end{align}
$$

### ★★★ Phase and group velocity → [[Phase Velocity]], [[Group Velocity]]
$$
\begin{align}
v_p &= \frac{\omega}{k} = \nu\lambda, \qquad v_g = \frac{d\omega}{dk} = v_p - \lambda\frac{dv_p}{d\lambda}
\end{align}
$$
| Given | Result | ~Papers |
| --- | --- | --- |
| Ripples $v_p = \sqrt{\dfrac{2\pi S}{\lambda\rho}}$, or $\omega^2 = \dfrac{S}{\rho}k^3$ | $v_g = \dfrac32 v_p$ | 8 |
| Gravity waves $v_p = \sqrt{\dfrac{g\lambda}{2\pi}}$, or $\omega = \sqrt{gk}$ | $v_g = \dfrac12 v_p$ | 6 |
| Plane wave $\psi = A\sin(kx - \omega t)$ | $v_p = \omega/k$, $v_{\text{particle}} = \hbar k/m$, $v_g = v_{\text{particle}}$ | 2 |
| Matter wave $\nu = \frac{mv^2}{2h}$, $\lambda = \frac{h}{mv}$ | prove $v_g = v$ | 1 |

> [!warning] Fix for [[Group Velocity]] and [[Random ahh formulas]]
> Those notes say $v_g = 1.6\,v_p$. For ripples it is $v_g = \frac{3}{2}v_p = 1.5\,v_p$.

### ★★ Probability in a box → [[Particle in a line]]
$$
\begin{align}
\psi_n &= \sqrt{\frac{2}{L}}\sin\frac{n\pi x}{L} \\
P_{x_1\to x_2} &= \left[\frac{x}{L} - \frac{1}{2n\pi}\sin\frac{2n\pi x}{L}\right]_{x_1}^{x_2}
\end{align}
$$
- Calculator in **radians**.
- For a very narrow range (like $0.45L$ to $0.55L$), the shortcut $P \approx \psi^2\Delta x$ works, but the bracket form is exact.

### ★ Normalisation: $\int|\psi|^2dx = 1$ (≈8 total)
| $\psi$ | $A$ |
| --- | --- |
| $Ae^{-\alpha\lvert x\rvert}$, all $x$ (asked ~5 times) | $\sqrt{\alpha}$ |
| $Ax(L-x)$, $0 \le x \le L$ | $\sqrt{30/L^5}$ |
| $A\sin(n\pi x/L)$, $0 \le x \le L$ | $\sqrt{2/L}$ |
| $Ax$, $0 \le x \le 1$ | $\sqrt{3}$ |
| $A\cos^2 x$, $-\pi/2 < x < \pi/2$ | $\sqrt{8/3\pi}$ |

---

## Module 4: Semiconductors (FAT Q2–Q4)

> [!tip] Constants
> $kT = 0.02585$ eV at 300 K (using $k = 8.617\times10^{-5}$ eV/K). Celsius → K: add 273. → [[Thermal Voltage]]

### ★★★ Conductivity → [[Electrical Conductivity]], [[Mass Action Law]], [[Doping]]
$$
\begin{align}
\sigma &= e(n\mu_e + p\mu_h), \qquad \rho = \frac{1}{\sigma}, \qquad R = \frac{\rho L}{A} \\
\text{Intrinsic: } \sigma_i &= n_ie(\mu_e + \mu_h) \\
\text{n-type: } n &\approx N_D,\ p = \frac{n_i^2}{N_D} \qquad \text{p-type: } p \approx N_A,\ n = \frac{n_i^2}{N_A}
\end{align}
$$
- "Intrinsic, n-type or p-type?" Find the missing carrier with $\sigma$ or $n_i^2 = np$, then compare $n$ and $p$.
- "1 dopant per million Si atoms": $N_D = N_{Si}\times10^{-6}$.
- Convert cm⁻³ to m⁻³ (×10⁶) and cm²/V s to m²/V s (×10⁻⁴).

### ★★ Intrinsic carrier concentration → [[Intrinsic Carrier Concentration]], [[Effective Density of States]]
$$
\begin{align}
n_i &= \sqrt{N_cN_v}\;e^{-E_g/2kT} \\
N_c(T) &= N_c(300)\left(\frac{T}{300}\right)^{3/2} \quad (\text{same for } N_v) \\
N_c &= 2\left(\frac{2\pi m_e^* kT}{h^2}\right)^{3/2}, \qquad N_v = 2\left(\frac{2\pi m_h^* kT}{h^2}\right)^{3/2}
\end{align}
$$

### ★★ Thermistor / ratio at two temperatures (≈13)
$$
\frac{n_i(T_2)}{n_i(T_1)} = \frac{\sigma_2}{\sigma_1} = \frac{R_1}{R_2} = \left(\frac{T_2}{T_1}\right)^{3/2}\exp\!\left[\frac{E_g}{2k}\left(\frac{1}{T_1} - \frac{1}{T_2}\right)\right]
$$
- To find $E_g$, rearrange: $E_g = \dfrac{2k\,\ln\!\left[\frac{R_1}{R_2}\left(\frac{T_1}{T_2}\right)^{3/2}\right]}{\frac{1}{T_1} - \frac{1}{T_2}}$
- If the question says $n \propto e^{-E_g/2kT}$, drop the $T^{3/2}$ factor.
- Same formula for "ratio of electron densities in Si vs Ge" (use different $E_g$, same $T$).

### ★ Equilibrium concentration from $E_F$ (≈8) → [[Equilibrium Concentration]], [[Fermi Level]]
$$
n_0 = N_c\,e^{-(E_c - E_F)/kT}, \qquad p_0 = N_v\,e^{-(E_F - E_v)/kT}
$$
- Reverse: $E_c - E_F = kT\ln\dfrac{N_c}{n_0}$, $E_F - E_v = kT\ln\dfrac{N_v}{p_0}$.
- At $T \ne 300$ K, scale $N_c$/$N_v$ by $(T/300)^{3/2}$ first.

### ★ Intrinsic Fermi level (≈9) → [[Intrinsic Fermi Level]]
$$
E_{Fi} - E_{\text{midgap}} = \frac{3}{4}kT\ln\frac{m_h^*}{m_e^*} \qquad (= \tfrac12 kT\ln\tfrac{N_v}{N_c})
$$
- Positive means above midgap. At $T = 0$ K, $E_F$ is exactly at midgap $= \frac{E_c + E_v}{2}$.

### ★★ Hall effect (≈14, mostly Fall FATs) → [[Hall Coefficient]], [[Hall Voltage]], [[Drift Velocity]]
$$
\begin{align}
R_H &= \frac{1}{ne} \quad (\text{negative} \Rightarrow \text{n-type, electrons}) \\
V_H &= \frac{IB}{net} = \frac{R_H IB}{t} \quad (t = \text{thickness along } B) \\
V_H &= R_H J B d \quad (\text{given } J\text{; } d = \text{the "thickness"/width in the question}) \\
n &= \frac{IB}{e\,t\,V_H}, \qquad v_d = \frac{V_H}{Bw}, \qquad \mu = \sigma R_H = \frac{R_H}{\rho}
\end{align}
$$
- 1 gauss $= 10^{-4}$ T.

### ★ LED (≈7)
$$
\lambda = \frac{hc}{E_g}, \qquad \lambda(\mu\text{m}) = \frac{1.24}{E_g(\text{eV})}, \qquad P_{out} = \eta_{int}\,\frac{I}{e}\,\frac{hc}{\lambda}
$$
- Colour bands: red 620–750, orange 590–620, yellow 570–590, green 495–570, blue 450–495 nm.

### ★ Solar cell (≈8) → [[Solar Cell Efficiency]]
$$
\eta = \frac{P_{out}}{I_s A} = \frac{V I}{I_s A}, \qquad P_{out} = \eta\,I_s A, \qquad FF = \frac{V_m I_m}{V_{oc} I_{sc}}
$$
($I_s$ = insolation in W/m², $A$ = area in m²)

### Rare
$$
\begin{align}
\text{Built-in potential: } V_0 &= \frac{kT}{e}\ln\frac{N_AN_D}{n_i^2} \\
\text{Drift: } v_d &= \mu E,\ E = \frac{V}{L},\ J = nev_d = \sigma E
\end{align}
$$
→ [[Built-in Potential]], [[Drift Velocity]]

---

## Module 5: Magnetism (FAT Q5–Q6)

### ★★★ $M$, $H$, $B$, $\chi$, $\mu_r$ → [[Magnetization]], [[Magnetic Susceptibility]], [[Permeability]], [[Magnetic Field Strength]], [[Magnetic Flux Density]]
$$
\begin{align}
M &= \chi H, \qquad B = \mu_0(H + M) = \mu_0\mu_r H \\
\mu_r &= 1 + \chi, \qquad \mu = \mu_0\mu_r = \frac{B}{H} \\
\text{Given } B, M\text{: } H &= \frac{B}{\mu_0} - M \\
\text{Given } B, H\text{: } \chi &= \frac{B}{\mu_0 H} - 1
\end{align}
$$
- **Identify the material** ([[Magnetic Materials Classification]]):
	- $\chi$ small and negative ($\mu_r < 1$): diamagnetic
	- $\chi \approx 10^{-5}$ to $10^{-3}$, positive: paramagnetic
	- $\chi \gg 1$ (like $M/H \sim 10^3$–$10^4$): ferromagnetic
- "Which is easier to magnetise?" The one with the larger $\chi$.
- Solenoid: $H = nI = \dfrac{NI}{L}$, $B_0 = \mu_0 H$ (≈6 papers) → [[Toroid and Solenoid]]

### ★★ Saturation magnetization → [[Saturation Magnetization]], [[Atomic Number Density]], [[Bohr's Magneton]]
$$
\begin{align}
N &= \frac{\rho N_A}{A} \quad (\rho \text{ in kg/m}^3,\ A \text{ in kg/mol}) \\
M_s &= N\,n_B\,\mu_B, \qquad B_s = \mu_0 M_s \\
\text{Reverse: } n_B &= \frac{M_s}{N\mu_B} = \frac{B_s}{\mu_0 N \mu_B}
\end{align}
$$
- g/cm³ × 1000 = kg/m³, and g/mol ÷ 1000 = kg/mol.
- Ni ($n_B = 0.6$) and Fe ($n_B = 2.2$) come up again and again.

### ★ B–H curve / hysteresis (≈8) → [[Hysteresis Loop]]
- Retentivity $B_r$ = $B$ where $H = 0$. Coercivity $H_c$ = $H$ where $B = 0$.
- Read $B$ at the given $H$ from the graph, then use $\mu = B/H$, $\mu_r = \mu/\mu_0$, $\chi = \mu_r - 1$, $M = \chi H$.
- Sketch questions give $B_r$, $H_c$, $B_{sat}$ and $H_{sat}$. Plot all four points symmetrically and label both axes with a scale.

### Rare
$$
\begin{align}
\text{Curie's law: } \chi &= \frac{C}{T} \implies \chi_1T_1 = \chi_2T_2 \quad (T \text{ in K}) \\
\text{Orbital moment: } \mu &= IA = e f \pi r^2, \qquad \mu_B = \frac{e\hbar}{2m} = 9.27\times10^{-24}\ \text{A m}^2
\end{align}
$$
→ [[Curie's Law]], [[Bohr's Magneton]]

---

## Constants given in most papers
$h = 6.63\times10^{-34}$ J s, $e = 1.6\times10^{-19}$ C, $m_e = 9.11\times10^{-31}$ kg, $m_p = m_n = 1.67\times10^{-27}$ kg, $c = 3\times10^8$ m/s, $k_B = 1.38\times10^{-23}$ J/K $= 8.617\times10^{-5}$ eV/K, $\mu_0 = 4\pi\times10^{-7}$ H/m, $N_A = 6.023\times10^{23}$/mol, $\mu_B = 9.27\times10^{-24}$ A m², $hc = 1240$ eV nm
