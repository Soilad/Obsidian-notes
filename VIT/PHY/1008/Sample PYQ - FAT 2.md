# PHY1008 Modern Physics: Sample FAT Paper 2

**Duration:** 120 min | **Total:** 60 marks | All questions compulsory, 10 M each

**Instructions:** Assume data wherever necessary and state any assumptions.

Constants: $h = 6.63\times10^{-34}$ J s, $e = 1.6\times10^{-19}$ C, $m_e = 9.11\times10^{-31}$ kg, $1\,\text{eV} = 1.6\times10^{-19}$ J, $k_B = 8.617\times10^{-5}$ eV/K, $\mu_0 = 4\pi\times10^{-7}$ H/m, $N_A = 6.023\times10^{23}$/mol, $\mu_B = 9.27\times10^{-24}$ A m².

---

**Q1.** An electron is confined in a 1D infinite potential well of width $L$. Find the probability of finding the electron between $x = 0$ and $x = 0.25L$ in its ground state and in its first excited state. (10 M) *[Module 3]*

**Q2.** A silicon PN junction at 300 K has acceptor concentration $5\times10^{16}$ cm⁻³ and donor concentration $2\times10^{15}$ cm⁻³. Find the built-in potential. Take $n_i = 1.45\times10^{10}$ cm⁻³. (10 M) *[Module 4]*

**Q3.** An intrinsic silicon thermistor has a resistance of 500 Ω at 300 K. Estimate its resistance at 360 K. Take $E_g = 1.12$ eV and assume the mobilities do not vary appreciably over this range. (10 M) *[Module 4]*

**Q4.** (a) An n-type semiconductor has donor concentration $10^{22}$ m⁻³. In a Hall experiment the current density is 300 A/m², the magnetic field is 0.4 T and the sample is 2 mm thick. Find the Hall voltage. (5 M)
(b) A rectangular photovoltaic module (1.5 m × 2 m) receives a solar insolation of 900 W/m². If the cell efficiency is 15%, find the power output. (5 M) *[Module 4]*

**Q5.** A magnetic material has a magnetization of 3000 A/m and produces a flux density of 0.004 Wb/m². Calculate the magnetizing field strength and the relative permeability of the material. (10 M) *[Module 5]*

**Q6.** The saturation induction of iron is 2.1 Wb/m². Given its density of 7870 kg/m³ and atomic mass of 55.85 g/mol, calculate the magnetic moment of an iron atom in Bohr magnetons. (10 M) *[Module 5]*

---

## Answer key

**A1.** $\psi_n^2 = \dfrac{2}{L}\sin^2\dfrac{n\pi x}{L}$, so $P = \dfrac{x}{L} - \dfrac{\sin(2n\pi x/L)}{2n\pi}\Big|_0^{0.25L}$.
Ground state ($n=1$): $P = 0.25 - \dfrac{\sin(\pi/2)}{2\pi} = 0.25 - 0.159 \approx 0.091$ (9.1%).
First excited ($n=2$): $P = 0.25 - \dfrac{\sin\pi}{4\pi} = 0.25$ (25%).

**A2.** $V_{bi} = \dfrac{kT}{e}\ln\dfrac{N_AN_D}{n_i^2}$. $kT = 0.02585$ eV. $\dfrac{N_AN_D}{n_i^2} = \dfrac{10^{32}}{2.1\times10^{20}} = 4.76\times10^{11}$, so $\ln = 26.89$. $V_{bi} \approx 0.695$ V.

**A3.** $n_i \propto T^{3/2}e^{-E_g/2kT}$ and $R \propto 1/n_i$.
$\dfrac{n_i(360)}{n_i(300)} = (1.2)^{3/2}\exp\!\left[\dfrac{1.12}{2(8.617\times10^{-5})}\left(\dfrac{1}{300}-\dfrac{1}{360}\right)\right] = 1.314\times e^{3.61} \approx 48.6$.
$R_{360} = 500/48.6 \approx 10.3\ \Omega$.

**A4.** (a) $V_H = R_H J B t$ with $R_H = \dfrac{1}{ne} = 6.25\times10^{-4}$ m³/C. $V_H = 6.25\times10^{-4}\times300\times0.4\times2\times10^{-3} = 1.5\times10^{-4}$ V $= 0.15$ mV.
(b) $P = \eta \times I \times A = 0.15\times900\times(1.5\times2) = 405$ W.

**A5.** $H = \dfrac{B}{\mu_0} - M = \dfrac{0.004}{1.2566\times10^{-6}} - 3000 = 3183 - 3000 \approx 183$ A/m.
$\mu_r = \dfrac{B}{\mu_0H} = \dfrac{3183}{183} \approx 17.4$.

**A6.** $N = \dfrac{7870\times6.023\times10^{23}}{0.05585} = 8.49\times10^{28}$ atoms/m³. Taking $B_s \approx \mu_0M_s$, $M_s = \dfrac{2.1}{1.2566\times10^{-6}} = 1.67\times10^{6}$ A/m. $\mu = \dfrac{M_s}{N} = 1.97\times10^{-23}$ A m² $\approx 2.12\,\mu_B$.
