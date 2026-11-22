---
topic:
date: "2026-11-22"
course:
tags:
  - formula
---
> [[Fourier Series]]
# Meaning:
- Link between the energy of a function and the sum of squares of its Fourier coefficients
- **Synonyms**:
	- Parseval's theorem
	- Parseval's relation
- Mean square value of $f$ over one period equals the sum of mean square values of each harmonic
# Formula: $\frac{1}{L}\int_{c}^{c+2L}[f(x)]^2dx=\frac{a_0^2}{2}+\sum_{n=1}^{\infty}(a_n^2+b_n^2)$
For $f(x)$ with period $2L$ on $(c,\,c+2L)$:
$$
\begin{align}
\frac{1}{L}\int_{c}^{c+2L}[f(x)]^2\,dx &= \frac{a_0^2}{2}+\sum_{n=1}^{\infty}\left(a_n^2+b_n^2\right)\\
\text{Mean square} = \frac{1}{2L}\int_{c}^{c+2L}[f(x)]^2\,dx &= \frac{a_0^2}{4}+\frac{1}{2}\sum_{n=1}^{\infty}\left(a_n^2+b_n^2\right)\\
\text{RMS} &= \sqrt{\text{Mean square}}
\end{align}
$$
Half-range on $(0,L)$:
$$
\begin{align}
\text{Cosine series: } & \frac{2}{L}\int_0^L [f(x)]^2dx=\frac{a_0^2}{2}+\sum_{n=1}^{\infty}a_n^2\\
\text{Sine series: } & \frac{2}{L}\int_0^L [f(x)]^2dx=\sum_{n=1}^{\infty}b_n^2
\end{align}
$$
Complex form, $f(x)=\sum c_n e^{in\pi x/L}$:
$$
\frac{1}{2L}\int_{-L}^{L}|f(x)|^2dx=\sum_{n=-\infty}^{\infty}|c_n|^2
$$
# Tips
- Derive: multiply the series by $f(x)$, integrate over the period. Orthogonality kills cross terms
	- $\int \cos\frac{m\pi x}{L}\cos\frac{n\pi x}{L}dx=0$ for $m\ne n$
	- $\int \cos^2\frac{n\pi x}{L}dx=\int \sin^2\frac{n\pi x}{L}dx=L$
	- $\int \frac{a_0^2}{4}dx=\frac{a_0^2}{2}L$. This is why $a_0$ term has $\frac{1}{2}$
- Use $a_0$ as defined, with $\frac{a_0}{2}$ in the series. Wrong convention gives wrong constant term
- Even $f$: drop $b_n$. Odd $f$: drop $a_0$ and $a_n$. See [[Even&Odd Functions]]
- Pick $f$ so that $\int f^2$ is easy
# Uses
- Sum infinite series of $\frac{1}{n^2}$, $\frac{1}{n^4}$ type
- Find RMS value of a periodic signal
- Energy conservation between time domain and frequency domain
# Example
- $f(x)=x$ on $(-\pi,\pi)$, $L=\pi$. Odd, so $a_0=a_n=0$, $b_n=\frac{2(-1)^{n+1}}{n}$
- LHS: $\frac{1}{\pi}\int_{-\pi}^{\pi}x^2dx=\frac{2\pi^2}{3}$
- RHS: $\sum_{n=1}^{\infty}\frac{4}{n^2}$
- So $\sum_{n=1}^{\infty}\frac{1}{n^2}=\frac{\pi^2}{6}$
