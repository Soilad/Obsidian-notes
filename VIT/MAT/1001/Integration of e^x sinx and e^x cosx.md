---
topic: Integration
date: "2026-11-24"
course: MAT1001
tags:
  - formula
---
> [[Fourier Series]]
# Meaning:
- Integrals of an exponential times a sine or cosine. Needed for Fourier coefficients of $e^{ax}$
- **Synonyms**:
	- Cyclic integration by parts
- Parts twice gives back the original integral. Solve for it like an equation
# Formula: $\int e^{ax}\sin bx\,dx=\frac{e^{ax}}{a^2+b^2}\left(a\sin bx-b\cos bx\right)$
$$
\begin{align}
\int e^{ax}\sin bx\,dx &= \frac{e^{ax}}{a^2+b^2}\left(a\sin bx - b\cos bx\right) + C\\
\int e^{ax}\cos bx\,dx &= \frac{e^{ax}}{a^2+b^2}\left(a\cos bx + b\sin bx\right) + C
\end{align}
$$
Special case $a=b=1$:
$$
\begin{align}
\int e^{x}\sin x\,dx &= \frac{e^{x}}{2}\left(\sin x - \cos x\right) + C\\
\int e^{x}\cos x\,dx &= \frac{e^{x}}{2}\left(\sin x + \cos x\right) + C
\end{align}
$$
Derivation for $I=\int e^x\sin x\,dx$ (parts twice, $u=\sin x$ then $u=\cos x$):
$$
\begin{align}
I &= e^x\sin x - \int e^x\cos x\,dx\\
  &= e^x\sin x - e^x\cos x - I\\
2I &= e^x(\sin x-\cos x)
\end{align}
$$
# Tips
- Both integrals together: $\int e^{ax}(\cos bx + i\sin bx)\,dx=\frac{e^{(a+ib)x}}{a+ib}$. Take real part for cos, imaginary part for sin
- Definite limits $0$ to $\pi$ or $0$ to $2\pi$: $\sin n\pi=0$, $\cos n\pi=(-1)^n$, $\cos 2n\pi=1$
- Same pattern: sin integral has $a\sin - b\cos$, cos integral has $a\cos + b\sin$
- Using [[Fourier Series]] formulas: $a=\alpha$, $b=\frac{n\pi}{L}$
- Check by differentiating the answer
# Uses
- Fourier coefficients of $e^{ax}$ in [[Fourier Series]]
- Laplace transforms and ODE particular solutions
# Example
- $\int_0^{\pi} e^x\sin x\,dx=\frac{e^x}{2}(\sin x-\cos x)\Big|_0^\pi=\frac{e^\pi}{2}(0+1)-\frac12(0-1)=\frac{e^\pi+1}{2}$
- $\int e^{2x}\cos 3x\,dx=\frac{e^{2x}}{13}(2\cos 3x+3\sin 3x)+C$
