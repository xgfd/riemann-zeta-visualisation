# Riemann Zeta & Dirichlet Series — Interactive Visualisation

Interactive visual notes exploring Dirichlet series multiplication, the divisor-sum operator $\times\zeta(s)$, Euler's totient divisor identity, and the logarithm of the Euler product $\ln\zeta(s)$.

## Live demo

**[https://xgfd.github.io/riemann-zeta-visualisation/](https://xgfd.github.io/riemann-zeta-visualisation/)**

## What's inside

- **Definitions:** Interactive cards for Dirichlet series $D_f(s)$, the Riemann zeta function $\zeta(s)$, divisor count $d(n)$, divisor sum $\sigma(n)$, and Euler's totient $\varphi(n)$ — hover to spotlight how each definition connects to the diagram.
- **Divisor buckets proof ($\sum_{k\mid n}\varphi(k) = n$):** Groups $1 \dots n$ by $g = \gcd(m, n)$ into divisor buckets $k = n/g$, showing why $D_\varphi(s)\cdot\zeta(s) = \zeta(s-1)$ and $D_\varphi(s) = \zeta(s-1)/\zeta(s)$.
- **Multiplying by $\zeta(s)$ (divisor-sum operator):** Animated hyperbola multiplication tables ($ab = n$) for:
  - $f(k) = 1 \implies d(n)$ ($\zeta(s)^2$)
  - $f(k) = k \implies \sigma(n)$ ($\zeta(s)\zeta(s-1)$)
  - $f = \varphi \implies n$ ($D_\varphi(s)\zeta(s) = \zeta(s-1)$)
- **Taking $\ln\zeta(s)$ (isolating prime powers):** 3-stage morph from the Euler product ($\times$) through $\ln$ ($\times \to +$) to the Taylor expansion $-\ln(1 - p^{-s}) = \sum_{k \ge 1} \frac{1}{k} p^{-ks}$, showing why mixed composites drop out and only prime powers $p^k$ remain with weight $1/k$.

## Usage

Open `index.html` directly in any browser, or visit the live demo above. No build step required.
