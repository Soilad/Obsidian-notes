---
tags: [MAT1001, FAT, practice]
---
# MAT1001 Calculus for Engineers — Practice FAT

**Maximum Marks:** 100 · **Duration:** 3 Hours · **Closed Book** · fx-series non-programmable calculator permitted

> Modelled on [[MAT1001_2024_FAT.pdf]] and [[MAT1001_2025_FAT_Short1.pdf]]. Topics in [[Deleted syllabus]] are left out.

**Answer any TEN questions. Each question carries 10 marks (10 × 10 = 100 marks).**

---

**1.** (a) Verify the Mean Value Theorem for $f(x) = x^3 - 3x + 2$ on $[0, 2]$ and find the value(s) of $c$. **(4 M)**
(b) A packaging unit makes open-top trays from square metal sheets of side 12 cm by cutting equal squares of side $x$ from each corner and folding up the sides. Find the value of $x$ that maximises the volume, and confirm it is a maximum using the second derivative test. **(6 M)**

**2.** (a) Find the area of the region enclosed between the curves $y = x^2$ and $y = 2x - x^2$. **(5 M)**
(b) A flower vase is modelled by revolving the region bounded by $y = \sqrt{x}$, the $x$-axis and the line $x = 4$ about the $y$-axis. Find the volume of the vase. **(5 M)**

**3.** (a) Use Taylor's formula to find the quadratic approximation of $f(x, y) = e^{x}\ln(1 + y)$ near the origin. **(6 M)**
(b) If $u = x^2 - y^2$ and $v = 2xy$, find the Jacobian $\dfrac{\partial(u, v)}{\partial(x, y)}$. **(4 M)**

**4.** (a) The temperature of a metal plate is $z = f(x, y)$, where $x = r\cos\theta$ and $y = r\sin\theta$. Using the chain rule, show that
$$\left(\frac{\partial z}{\partial x}\right)^2 + \left(\frac{\partial z}{\partial y}\right)^2 = \left(\frac{\partial z}{\partial r}\right)^2 + \frac{1}{r^2}\left(\frac{\partial z}{\partial \theta}\right)^2.$$ **(6 M)**
(b) A particle moves so that $w = x^2 y + z^2$ with $x = \cos t$, $y = \sin t$, $z = t$. Using the chain rule, find $\dfrac{dw}{dt}$ at $t = 0$. **(4 M)**

**5.** The height of a terrain above a reference level is $h(x, y) = x^4 + y^4 - 4xy + 1$. Find all critical points and classify each as a local maximum, local minimum or saddle point. **(10 M)**

**6.** A rectangular storage tank with an open top must hold $32\ \text{m}^3$ of water. Using Lagrange's multiplier method, find the dimensions that minimise the sheet metal used (surface area). **(10 M)**

**7.** (a) Change the order of integration and evaluate $\displaystyle\int_0^1 \int_x^1 e^{y^2}\,dy\,dx$. **(5 M)**
(b) By changing to polar coordinates, evaluate $\displaystyle\int_0^a \int_0^{\sqrt{a^2 - x^2}} e^{-(x^2 + y^2)}\,dy\,dx$. **(5 M)**

**8.** (a) A satellite dish cover is the solid bounded below by the paraboloid $z = x^2 + y^2$ and above by the plane $z = 4$. Find its volume using cylindrical coordinates. **(6 M)**
(b) Using the substitution $u = \sin\theta$, evaluate $\displaystyle\int_0^{\pi/2} \sin^5\theta\,\cos^3\theta\,d\theta$. **(4 M)**

**9.** (a) Find the directional derivative of $\phi = x^2yz + 4xz^2$ at the point $(1, -2, -1)$ in the direction of $2\hat i - \hat j - 2\hat k$. In which direction is the rate of change maximum, and what is that maximum? **(5 M)**
(b) Show that $\vec F = (2xy + z^3)\hat i + x^2\hat j + 3xz^2\hat k$ is irrotational, find its scalar potential, and hence find the work done in moving a particle from $(1, -2, 1)$ to $(3, 1, 4)$. **(5 M)**

**10.** (a) Using Green's theorem, evaluate $\displaystyle\oint_C (xy + y^2)\,dx + x^2\,dy$, where $C$ is the closed curve of the region bounded by $y = x$ and $y = x^2$ (positively oriented). **(5 M)**
(b) Using the Gauss divergence theorem, find the outward flux of $\vec F = 4xz\,\hat i - y^2\,\hat j + yz\,\hat k$ across the surface of the cube $0 \le x, y, z \le 1$. **(5 M)**

**11.** The output of a full-wave signal generator over one period is $f(x) = x^2$, $-\pi < x < \pi$.
(a) Find the Fourier series of $f(x)$ and deduce that $\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}$. **(6 M)**
(b) Using Parseval's identity, deduce $\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^4}$. **(4 M)**

**12.** A guitar string of length $\pi$, fixed at both ends, is plucked into the shape $f(x) = x(\pi - x)$, $0 < x < \pi$.
(a) Find the half-range Fourier sine series of $f(x)$. **(7 M)**
(b) Find the RMS value of $f(x)$ over $(0, \pi)$. **(3 M)**

---

> [!success]- Answer key (try the paper first)
> 1. (a) $\frac{f(2)-f(0)}{2} = 1$, $3c^2 - 3 = 1 \Rightarrow c = \frac{2}{\sqrt3} \approx 1.155 \in (0,2)$ (b) $V = x(12-2x)^2$, $x = 2$ cm, $V_{\max} = 128\ \text{cm}^3$, $V''(2) = -48 < 0$
> 2. (a) $\frac13$ (b) Shell method: $\int_0^4 2\pi x\sqrt x\,dx = \frac{128\pi}{5}$
> 3. (a) $f \approx y + xy - \frac{y^2}{2}$ (b) $4(x^2 + y^2)$
> 4. (a) $z_r = z_x\cos\theta + z_y\sin\theta$, $z_\theta = -r z_x\sin\theta + r z_y\cos\theta$; square and add $z_r^2 + \frac{1}{r^2}z_\theta^2 = z_x^2 + z_y^2$ (b) $\frac{dw}{dt} = -2\cos t\sin^2 t + \cos^3 t + 2t$, which is $1$ at $t = 0$
> 5. $(0,0)$ saddle ($D = -16$); $(1,1)$ and $(-1,-1)$ local minima, $h = -1$ ($D = 128$, $h_{xx} = 12 > 0$)
> 6. $4\ \text{m} \times 4\ \text{m} \times 2\ \text{m}$ (height 2 m), $S_{\min} = 48\ \text{m}^2$
> 7. (a) $\int_0^1\int_0^y e^{y^2}dx\,dy = \frac{e-1}{2}$ (b) $\frac{\pi}{4}\left(1 - e^{-a^2}\right)$
> 8. (a) $\int_0^{2\pi}\int_0^2 (4 - r^2)\,r\,dr\,d\theta = 8\pi$ (b) $\int_0^1 u^5(1-u^2)\,du = \frac16 - \frac18 = \frac{1}{24}$
> 9. (a) $\nabla\phi = (8, -1, -10)$, directional derivative $= \frac{37}{3}$; max along $8\hat i - \hat j - 10\hat k$, value $\sqrt{165}$ (b) $\nabla\times\vec F = \vec 0$, $\phi = x^2y + xz^3$, work $= 201 - (-1) = 202$
> 10. (a) $\iint (x - 2y)\,dA = -\frac{1}{20}$ (b) $\nabla\cdot\vec F = 4z - y$, flux $= \frac32$
> 11. (a) $x^2 = \frac{\pi^2}{3} + 4\sum \frac{(-1)^n}{n^2}\cos nx$; put $x = \pi$ (b) $\frac{\pi^4}{90}$
> 12. (a) $b_n = \frac{4(1 - (-1)^n)}{\pi n^3}$, so $f(x) = \frac{8}{\pi}\sum_{n\ \text{odd}} \frac{\sin nx}{n^3}$ (b) $\text{RMS} = \frac{\pi^2}{\sqrt{30}}$
