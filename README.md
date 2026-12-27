# PC-3096: Sharp Uniform Law-Error Bounds and Short-Exposure Limit for the Narrow-Bandwidth Approximation in Quantum Optics

Complete resolution of **PC-3096** (*Operator-level validity bounds for the narrow-bandwidth negative-frequency approximation in quantum optics*).

## Main Results

1. **Sharp two-sided uniform law-error theorem (`PROOF.md`, Part I of `paper.pdf`)**: For normalized states with at most $m$ photons supported in $[\omega_0 - \Delta, \omega_0 + \Delta]$ ($\delta = \Delta/\omega_0 < 1$), let $d_g(m,\delta)$ be the bounded-Lipschitz distance ($\|f\|_\infty, \operatorname{Lip} f \le 1$) between the probability laws of the rescaled exact time-smeared Glauber intensity $Q_+(g)/|W(\omega_0)|^2$ and its flat-weight all-frequency narrow-bandwidth approximation $Q_{\mathrm{nb}}(g)$. Across all nonnegative Schwartz windows (and finite Fourier measures with finite first absolute moment) satisfying $\int |k(\nu)|\,d\nu \le 1$ and $r(g) = \omega_0^{-1}\int |\nu k(\nu)|\,d\nu \le r$,
   $$\sup_{g:\ \int |k|\le 1,\ r(g)\le r} d_g(m,\delta) \asymp \min\bigl\{1,\ m\delta + m^{1/4}\sqrt{r}\bigr\}$$
   with absolute constants. Both the upper bound (handling unbounded-operator domains directly via scale-by-scale transport estimates) and matching lower bounds are proved.
2. **Sharp short-exposure limit for fixed profiles (`SHORT.md`, Part II of `paper.pdf`)**: For each fixed nonzero nonnegative Schwartz profile $g$ (handling entangled multi-photon inputs and arbitrarily large photon numbers $m$), establishes uniform convergence of the flat-operator law to an explicit Poisson-type law in the short-exposure regime where the error remains appreciable.

## Contents

- `paper.pdf`, `paper/main.pdf`, `paper/main.tex` — Compiled self-contained manuscript (11 pages).
- `PROOF.md` — Part I: Sharp uniform law error for a first Fourier moment constraint.
- `SHORT.md` — Part II: Sharp short-exposure limit for each fixed profile.
- `AI_TRAJECTORY.md`, `trace/session_trace.jsonl` — Sanitized research trajectory and session trace.
- `CITATION.cff`, `SHA256SUMS` — Citation metadata and SHA-256 checksums.

## Reproduction

```bash
shasum -a 256 -c SHA256SUMS
```
