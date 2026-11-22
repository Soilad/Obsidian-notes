---
topic:
date: "2026-11-22"
course:
tags:
  - formula
---
> [[Taylors series]]
# Meaning:
- Express a periodic function as an infinite sum of sines and cosines
- **Synonyms**:
	- Fourier expansion
- Needs Dirichlet conditions: single-valued, finitely many maxima/minima and discontinuities in one period
# Formula: $f(x)=\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(a_n\cos\frac{n\pi x}{L}+b_n\sin\frac{n\pi x}{L}\right)$
For $f(x)$ with period $2L$ on $(c,\,c+2L)$:
$$
\begin{align}
f(x) &= \frac{a_0}{2} + \sum_{n=1}^{\infty}\left(a_n\cos\frac{n\pi x}{L} + b_n\sin\frac{n\pi x}{L}\right)\\
a_0 &= \frac{1}{L}\int_{c}^{c+2L} f(x)\,dx\\
a_n &= \frac{1}{L}\int_{c}^{c+2L} f(x)\cos\frac{n\pi x}{L}\,dx\\
b_n &= \frac{1}{L}\int_{c}^{c+2L} f(x)\sin\frac{n\pi x}{L}\,dx
\end{align}
$$
Period $2\pi$ ($L=\pi$), interval $(0,2\pi)$ or $(-\pi,\pi)$:
$$
\begin{align}
a_0 &= \frac{1}{\pi}\int f(x)\,dx\\
a_n &= \frac{1}{\pi}\int f(x)\cos nx\,dx\\
b_n &= \frac{1}{\pi}\int f(x)\sin nx\,dx
\end{align}
$$
Even / odd functions on $(-L,L)$:
$$
\begin{align}
\text{Even: } & b_n=0,\quad a_n=\frac{2}{L}\int_0^L f(x)\cos\frac{n\pi x}{L}\,dx\\
\text{Odd: } & a_0=a_n=0,\quad b_n=\frac{2}{L}\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx
\end{align}
$$
Half-range on $(0,L)$: cosine series (extend even), sine series (extend odd), use formulas above.
# Tips
- Check [[Even&Odd Functions]] first. Kills half the integrals
- At a discontinuity $x=x_0$ the series converges to $\frac{f(x_0^-)+f(x_0^+)}{2}$
- $\sin n\pi=0$, $\cos n\pi=(-1)^n$ for integer $n$
- $a_0$ is the $n=0$ case of $a_n$ but keep separate. Compute $a_0$ on its own
- Integrate by parts, use Bernoulli's rule: $\int u\,dv = uv_1 - u'v_2 + u''v_3-\dots$
# Uses
- Signal analysis, heat conduction, vibrations
- Sum infinite series: put a chosen $x$ in the expansion
- [[Parseval's identity]]: $\frac{1}{L}\int_{c}^{c+2L}[f(x)]^2dx=\frac{a_0^2}{2}+\sum_{n=1}^{\infty}(a_n^2+b_n^2)$
# Example
- $f(x)=x$ on $(-\pi,\pi)$. Odd, so $a_0=a_n=0$
- $b_n=\frac{2}{\pi}\int_0^\pi x\sin nx\,dx=\frac{2(-1)^{n+1}}{n}$
- $x=2\left(\sin x-\frac{\sin 2x}{2}+\frac{\sin 3x}{3}-\dots\right)$
