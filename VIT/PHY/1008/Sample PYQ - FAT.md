# PHY1008 Modern Physics: Sample FAT Paper

**Duration:** 120 min | **Total:** 60 marks | All questions compulsory, 10 M each

**Instructions:** Assume data wherever necessary and state any assumptions.

Constants: $h = 6.63\times10^{-34}$ J s, $e = 1.6\times10^{-19}$ C, $m_e = 9.11\times10^{-31}$ kg, $1\,\text{eV} = 1.6\times10^{-19}$ J, $k_B = 8.617\times10^{-5}$ eV/K, $\mu_0 = 4\pi\times10^{-7}$ H/m, $N_A = 6.023\times10^{23}$/mol, $\mu_B = 9.27\times10^{-24}$ A m².

---

**Q1.** Calculate the first three energy levels (in eV) of an electron confined in a one-dimensional infinite potential well of width 4 Å. (10 M) *[Module 3]*

**Q2.** Calculate the thermal-equilibrium hole concentration in silicon at $T = 400$ K. Assume the Fermi level is 0.25 eV above the valence  band edge. $N_v$ for silicon at 300 K is $1.04\times10^{19}$ cm⁻³. (10 M) *[Module 4]*

**Q3.** In a Hall effect experiment, a current of 0.2 A flows through a metal strip of thickness 0.25 mm and width 4 mm. The Hall voltage is 0.12 mV when a magnetic field of 2500 gauss is applied.
(a) What is the carrier concentration?
(b) What is the drift velocity of the carriers? (10 M) *[Module 4]*

**Q4.** Intrinsic germanium has $n_i = 2.4\times10^{19}$ m⁻³ at room temperature, with $\mu_e = 0.39$ and $\mu_h = 0.19$ m²/V s. Boron acceptors ($N_A = 3\times10^{22}$ m⁻³) are then added. Find the conductivity before and after doping. (10 M) *[Module 4]*

**Q5.** A paramagnetic material has a magnetic field intensity of $5\times10^{3}$ A/m. If its susceptibility at room temperature is $3.8\times10^{-5}$, calculate the magnetization and the flux density in the material. (10 M) *[Module 5]*

**Q6.** Nickel has a net magnetic moment of 0.6 $\mu_B$ per atom, density 8.90 g/cm³ and atomic mass 58.69 g/mol. Calculate its saturation magnetization and saturation flux density. (10 M) *[Module 5]*

---

## Answer key

**A1.** $E_n = \dfrac{n^2h^2}{8mL^2}$. $E_1 = \dfrac{(6.63\times10^{-34})^2}{8(9.11\times10^{-31})(4\times10^{-10})^2} = 3.77\times10^{-19}$ J $= 2.36$ eV. So $E_1 = 2.36$ eV, $E_2 = 4E_1 = 9.42$ eV, $E_3 = 9E_1 = 21.2$ eV.

**A2.** $N_v(400) = 1.04\times10^{19}\,(400/300)^{3/2} = 1.60\times10^{19}$ cm⁻³. $kT = 0.03447$ eV. $p = N_v\,e^{-(E_F-E_v)/kT} = 1.60\times10^{19}\,e^{-7.25} \approx 1.13\times10^{16}$ cm⁻³.

**A3.** $B = 0.25$ T.
(a) $n = \dfrac{IB}{e\,t\,V_H} = \dfrac{0.2\times0.25}{1.6\times10^{-19}\times0.25\times10^{-3}\times0.12\times10^{-3}} \approx 1.04\times10^{25}$ m⁻³.
(b) $v_d = \dfrac{V_H}{B\,w} = \dfrac{0.12\times10^{-3}}{0.25\times4\times10^{-3}} = 0.12$ m/s.

**A4.** Before: $\sigma = n_i e(\mu_e+\mu_h) = 2.4\times10^{19}(1.6\times10^{-19})(0.58) \approx 2.23$ (Ω m)⁻¹.
After: $p \approx N_A = 3\times10^{22}$, $n = n_i^2/p = 1.92\times10^{16}$ m⁻³. $\sigma \approx p e\mu_h = 3\times10^{22}(1.6\times10^{-19})(0.19) \approx 9.1\times10^{2}$ (Ω m)⁻¹. The electron term is negligible.

**A5.** $M = \chi H = 3.8\times10^{-5}\times5000 = 0.19$ A/m. $B = \mu_0(H+M) = 4\pi\times10^{-7}\times5000.19 \approx 6.28\times10^{-3}$ Wb/m².

**A6.** $N = \dfrac{\rho N_A}{M_A} = \dfrac{8900\times6.023\times10^{23}}{0.05869} = 9.13\times10^{28}$ atoms/m³. $M_s = N\mu = 9.13\times10^{28}\times0.6\times9.27\times10^{-24} \approx 5.08\times10^{5}$ A/m. $B_s = \mu_0 M_s \approx 0.64$ Wb/m².

---

*Pattern notes from past FATs: Q1 is usually a box/probability or wavefunction question, Q2 to Q4 are semiconductor numericals (carrier concentration, Hall effect, conductivity, PN junction, solar cell), and Q5 to Q6 are magnetism (susceptibility, saturation magnetization, B-H curve reading).*
