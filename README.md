# Riemann Zeta & Riemann Hypothesis — Interactive Visualisation

Interactive visual notes covering all 24 mathematical functions, 5 chapters, and a synchronized 10-beat narrative walkthrough from [漫士沉思录's Riemann Hypothesis walkthrough](https://www.youtube.com/watch?v=oFX1JteHx5E), connecting prime counting, Dirichlet series multiplication, prime-power logarithms, analytic continuation, nontrivial zeros, and random matrix GUE spacing.

## Live demo

**[https://xgfd.github.io/riemann-zeta-visualisation/](https://xgfd.github.io/riemann-zeta-visualisation/)**

## What's inside

### Definitions Glossary (24 Functions)
- **4 Core Series:** Dirichlet Series $D_f(s) = \sum_{n \ge 1} f(n)/n^s$, Riemann Zeta $\zeta(s) = \sum_{n \ge 1} 1/n^s = \prod_p(1-p^{-s})^{-1}$, Log-Derivative $-\zeta'(s)/\zeta(s) = \sum_{n \ge 1} \Lambda(n)/n^s$, and Dirichlet L-Function $L(s, \chi) = \sum_{n \ge 1} \chi(n)/n^s$ (with a **Compact** toggle to collapse the glossary grid and a **Story ↓** jump shortcut).
- **20 Peer Function Cards:** Hover any card to spotlight it across the active diagram, or click to jump straight to its chapter and visualization.

### 5 Interactive Chapters (14 Views)
1. **Primes & Basel**
   - $\pi(x)$ vs $\operatorname{Li}(x)$, $x/\ln x$, and Legendre's $x/(\ln x - 1.08366)$ up to $x = 500$.
   - Basel Zero Factorization: $\frac{\sin(\pi x)}{\pi x} = \prod_{n \ge 1}\left(1 - \frac{x^2}{n^2}\right) \implies \zeta(2) = \frac{\pi^2}{6}$.
2. **$\times\zeta(s)$ Divisors (Divisor-Sum Operator)**
   - Animated hyperbola multiplication tables ($a \cdot b = n$) for $d(n) = \sum_{k \mid n} 1$ ($\zeta(s)^2$), $\sigma(n) = \sum_{k \mid n} k$ ($\zeta(s-1)\zeta(s)$), and $\varphi(n)$ ($D_\varphi(s)\zeta(s) = \zeta(s-1)$).
   - Divisor Buckets Proof: groups $1 \dots n$ by $\gcd(m, n)$ to visualize $\sum_{k \mid n} \varphi(k) = n$.
3. **$\ln\zeta(s)$, Chebyshev $\psi(x)$ & Fourier**
   - 3-stage morph from Euler product ($\times$) through $\ln$ ($\times \to +$) to the Taylor series leaving weight $1/k$ on pure prime powers $p^k$.
   - Chebyshev staircase $\psi(x) = \sum_{n \le x}\Lambda(n) = \sum_{p^k \le x}\ln p = \ln\operatorname{lcm}(1 \dots \lfloor x \rfloor)$.
   - Fourier Prime-Power Spectrum along $s = 2 + it$ ($\omega = \ln p^k$), Mellin / Laplace volume-slicing bridge $-\frac{\zeta'(s)}{s\zeta(s)} = \int_1^\infty \psi(x)x^{-s-1}\,dx = \int_0^\infty \psi(e^u)e^{-su}\,du$, and **Real $e^{-su}$ vs Complex Waves** showing why positive monotonic real decays blur together while complex waves isolate any target point $u_0$.
4. **$\eta(s)$ & Complex $\zeta(s)$**
   - Analytic continuation via alternating $\eta(s) = (1 - 2^{1-s})\zeta(s)$ and flipped sigmoid Abel regulator $g(u) = 1/(1 + e^u)$ proving $\zeta(0) = -\frac{1}{2}$, $\zeta(-1) = -\frac{1}{12}$, and trivial zeros $\zeta(-2k) = 0$.
   - Complex Spiral $\zeta(\sigma + it)$ showing how only the critical line $\sigma = \frac{1}{2}$ pierces $(0, 0)$ at the nontrivial zeros $\rho_1 \dots \rho_{10}$, alongside the $s$-plane critical strip map.
5. **Zeros, $L(s, \chi)$ & GUE**
   - Riemann Explicit Formula wave reconstruction $\psi(x) = x - \sum_{\rho}\frac{x^\rho}{\rho} - \ln(2\pi) - \frac{1}{2}\ln(1 - x^{-2})$ with up to 100 exact nontrivial zeros and a toggle comparing $\beta = \frac{1}{2}$ (RH) vs off-line $\beta = 0.75$.
   - Dirichlet $L(s, \chi)$ equidistribution of primes ending in $1, 3, 7, 9 \pmod{10}$ and $L(s, \chi_4)$ mod $4$.
   - Montgomery–Dyson GUE Pair Correlation $R_2(u) = 1 - \left(\frac{\sin \pi u}{\pi u}\right)^2$, Robin's criterion $\sigma(n) < e^\gamma n \ln\ln n$ ($n > 5040$), and Mills' prime-generating chain $\lfloor A^{3^n} \rfloor$.

### Synchronized 10-Beat Video Narrative
- Interactive timeline (`0. Prologue` through `9. 2026 Proof`) synchronized bidirectionally with the live canvas above, plus a **Full Story (10)** mode displaying the complete narrative essay with one-click action chips.

## Usage

Open `index.html` directly in any browser, or visit the live demo above. No build step required.
