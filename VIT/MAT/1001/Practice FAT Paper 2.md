---
tags: [MAT1001, FAT, practice]
---
# MAT1001 Calculus for Engineers — Practice FAT 2

**Maximum Marks:** 100 · **Duration:** 3 Hours · **Closed Book** · fx-series non-programmable calculator permitted

> Follow-up to [[Practice FAT Paper]]: two questions each in the style of its Q2, Q4, Q5, Q7, Q11 and Q12.

**Answer any TEN questions. Each question carries 10 marks (10 × 10 = 100 marks).**

---

## Area and volume of revolution

**1.** (a) Find the area of the region enclosed between the parabola $y = x^2$ and the line $y = x + 2$. **(5 M)**
(b) A nozzle is formed by revolving the region bounded by $y = x^2$, the $x$-axis and the line $x = 2$ about the $x$-axis. Find its volume. **(5 M)**

**2.** (a) Find the total area enclosed between the curves $y = \sin x$ and $y = \cos x$ from $x = 0$ to $x = \dfrac{\pi}{2}$. **(5 M)**
(b) A bowl is modelled by revolving the region bounded by $y = 2x - x^2$ and the $x$-axis about the $y$-axis. Find the volume of the bowl. **(5 M)**

## Chain rule

**3.** (a) If $u = f(x - y,\ y - z,\ z - x)$, show that $\dfrac{\partial u}{\partial x} + \dfrac{\partial u}{\partial y} + \dfrac{\partial u}{\partial z} = 0$. **(6 M)**
(b) A drone's battery drain is $w = xy + z$, where its position is $x = \cos t$, $y = \sin t$, $z = t$. Using the chain rule, find $\dfrac{dw}{dt}$ at $t = \dfrac{\pi}{4}$. **(4 M)**

**4.** (a) If $z = f(x, y)$ with $x = e^{u} + e^{-v}$ and $y = e^{-u} - e^{v}$, show that
$$\frac{\partial z}{\partial u} - \frac{\partial z}{\partial v} = x\frac{\partial z}{\partial x} - y\frac{\partial z}{\partial y}.$$ **(6 M)**
(b) The curve $x^3 + y^3 = 6xy$ (folium of Descartes) defines $y$ implicitly as a function of $x$. Using partial derivatives, find $\dfrac{dy}{dx}$ at the point $(3, 3)$. **(4 M)**

## Critical points and classification

**5.** The potential energy of a system is $f(x, y) = x^3 + y^3 - 3x - 12y + 20$. Find all critical points and classify each as a local maximum, local minimum or saddle point. Find the extreme values. **(10 M)**

**6.** A start-up's profit (in lakhs) from selling $x$ thousand units of product A and $y$ thousand units of product B is $P(x, y) = 3xy - x^2y - xy^2$. Find all critical points, classify them, and state the maximum profit. **(10 M)**

## Double integrals: order of integration and polar coordinates

**7.** (a) Change the order of integration and evaluate $\displaystyle\int_0^{\pi} \int_x^{\pi} \frac{\sin y}{y}\,dy\,dx$. **(5 M)**
(b) By changing to polar coordinates, evaluate $\displaystyle\iint_R \frac{dA}{x^2 + y^2}$, where $R$ is the annular region between the circles $x^2 + y^2 = 1$ and $x^2 + y^2 = 4$. **(5 M)**

**8.** (a) Change the order of integration and evaluate $\displaystyle\int_0^1 \int_y^1 x^2 e^{xy}\,dx\,dy$. **(5 M)**
(b) By changing to polar coordinates, evaluate $\displaystyle\int_0^2 \int_0^{\sqrt{2x - x^2}} x\,dy\,dx$. **(5 M)**

## Full-range Fourier series

**9.** A sawtooth voltage over one period is $f(x) = x$, $-\pi < x < \pi$.
(a) Find its Fourier series and deduce that $1 - \dfrac13 + \dfrac15 - \dfrac17 + \cdots = \dfrac{\pi}{4}$. **(6 M)**
(b) Using Parseval's identity, deduce $\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^2}$. **(4 M)**

**10.** A triangular wave is given by $f(x) = |x|$, $-\pi < x < \pi$.
(a) Find its Fourier series and deduce that $\dfrac{1}{1^2} + \dfrac{1}{3^2} + \dfrac{1}{5^2} + \cdots = \dfrac{\pi^2}{8}$. **(6 M)**
(b) Using Parseval's identity, deduce $\dfrac{1}{1^4} + \dfrac{1}{3^4} + \dfrac{1}{5^4} + \cdots$. **(4 M)**

## Half-range series and RMS value

**11.** The current from a half-wave rectifier over one half-cycle is $f(x) = \sin x$, $0 < x < \pi$.
(a) Find the half-range Fourier cosine series of $f(x)$. **(7 M)**
(b) Find the RMS value of $f(x)$ over $(0, \pi)$. **(3 M)**

**12.** The deflection of a 2 m beam is modelled by $f(x) = x$, $0 < x < 2$.
(a) Find the half-range Fourier sine series of $f(x)$. **(7 M)**
(b) Find the RMS value of $f(x)$ over $(0, 2)$. **(3 M)**

---

> [!success]- Answer key (try the paper first)
> 1. (a) Intersect at $x = -1, 2$: $\int_{-1}^{2}(x + 2 - x^2)\,dx = \frac92$ (b) Disk: $\pi\int_0^2 x^4\,dx = \frac{32\pi}{5}$
> 2. (a) Curves cross at $\frac{\pi}{4}$: $(\sqrt2 - 1) + (\sqrt2 - 1) = 2\sqrt2 - 2$ (b) Shell: $2\pi\int_0^2 x(2x - x^2)\,dx = \frac{8\pi}{3}$
> 3. (a) With $p = x - y$, $q = y - z$, $r = z - x$: $u_x = u_p - u_r$, $u_y = -u_p + u_q$, $u_z = -u_q + u_r$; add them to get $0$ (b) $\frac{dw}{dt} = \cos^2 t - \sin^2 t + 1 = \cos 2t + 1$, which is $1$ at $t = \frac{\pi}{4}$
> 4. (a) $z_u = e^{u}z_x - e^{-u}z_y$, $z_v = -e^{-v}z_x - e^{v}z_y$; subtract: $(e^u + e^{-v})z_x - (e^{-u} - e^{v})z_y = xz_x - yz_y$ (b) $\frac{dy}{dx} = -\frac{F_x}{F_y} = -\frac{3x^2 - 6y}{3y^2 - 6x} = -\frac{9}{9} = -1$
> 5. Critical points $(\pm1, \pm2)$; $D = 36xy$. $(1, 2)$: local min, $f = 2$. $(-1, -2)$: local max, $f = 38$. $(1, -2)$ and $(-1, 2)$: saddle points
> 6. $P_x = y(3 - 2x - y)$, $P_y = x(3 - x - 2y)$. Critical points $(0,0), (3,0), (0,3), (1,1)$. The first three are saddles ($D = -9$); $(1,1)$ is a local max ($D = 3 > 0$, $P_{xx} = -2 < 0$), $P_{\max} = 1$ lakh
> 7. (a) $\int_0^{\pi}\int_0^{y}\frac{\sin y}{y}\,dx\,dy = \int_0^{\pi}\sin y\,dy = 2$ (b) $\int_0^{2\pi}\int_1^2 \frac{1}{r^2}\,r\,dr\,d\theta = 2\pi\ln 2$
> 8. (a) $\int_0^1\int_0^x x^2e^{xy}\,dy\,dx = \int_0^1 x(e^{x^2} - 1)\,dx = \frac{e - 2}{2}$ (b) Region is the upper half of $(x-1)^2 + y^2 = 1$, i.e. $r \le 2\cos\theta$, $0 \le \theta \le \frac{\pi}{2}$: $\int_0^{\pi/2}\int_0^{2\cos\theta} r^2\cos\theta\,dr\,d\theta = \frac83\int_0^{\pi/2}\cos^4\theta\,d\theta = \frac{\pi}{2}$
> 9. (a) Odd function, $a_n = 0$, $b_n = \frac{2(-1)^{n+1}}{n}$: $x = 2\sum \frac{(-1)^{n+1}}{n}\sin nx$; put $x = \frac{\pi}{2}$ (b) $\frac{2\pi^2}{3} = 4\sum\frac{1}{n^2} \Rightarrow \frac{\pi^2}{6}$
> 10. (a) Even function, $\frac{a_0}{2} = \frac{\pi}{2}$, $a_n = -\frac{4}{\pi n^2}$ ($n$ odd), $0$ ($n$ even): $|x| = \frac{\pi}{2} - \frac{4}{\pi}\sum_{n\ \text{odd}}\frac{\cos nx}{n^2}$; put $x = 0$ (b) $\frac{2\pi^2}{3} = \frac{\pi^2}{2} + \frac{16}{\pi^2}\sum_{\text{odd}}\frac{1}{n^4} \Rightarrow \frac{\pi^4}{96}$
> 11. (a) $\frac{a_0}{2} = \frac{2}{\pi}$, $a_1 = 0$, $a_n = -\frac{4}{\pi(n^2 - 1)}$ ($n$ even), $0$ ($n$ odd): $\sin x = \frac{2}{\pi} - \frac{4}{\pi}\left(\frac{\cos 2x}{3} + \frac{\cos 4x}{15} + \frac{\cos 6x}{35} + \cdots\right)$ (b) $\sqrt{\frac{1}{\pi}\int_0^{\pi}\sin^2 x\,dx} = \frac{1}{\sqrt2}$
> 12. (a) $l = 2$, $b_n = \int_0^2 x\sin\frac{n\pi x}{2}\,dx = \frac{4(-1)^{n+1}}{n\pi}$: $x = \frac{4}{\pi}\sum\frac{(-1)^{n+1}}{n}\sin\frac{n\pi x}{2}$ (b) $\sqrt{\frac12\int_0^2 x^2\,dx} = \frac{2}{\sqrt3}$
