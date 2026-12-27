# AI Research Trajectory

This repository contains the solution package for OpenPhysics Commons problem **PC-3096** (*Operator-level validity bounds for the narrow-bandwidth negative-frequency approximation in quantum optics*), produced with assistance from the **GPT-6 series** models under human supervision by Bo Chen (University of Hong Kong).

## Summary of Workflow

1. **Sharp worst-case law-error theorem (`PROOF.md`)**: Formulated the exact unbounded-operator comparison between $Q_+(g)/|W(\omega_0)|^2$ and $Q_{\mathrm{nb}}(g)$ under the Fourier $L^1$ and first-moment budgets, proved the scale-by-scale transport upper bound $O(\min(1, m\delta + m^{1/4}\sqrt{r}))$, and constructed matching lower-bound witnesses proving sharpness of both terms.
2. **Fixed-profile short-exposure limit (`SHORT.md`)**: Proved the uniform short-exposure Poisson limit for every fixed nonzero nonnegative Schwartz window $g$, including entangled multi-photon inputs and large $m$.
3. **Audit & packaging**: Independently audited operator domains, matching lower bounds, and short-window limits, compiled `paper.pdf` with stripped metadata, and sanitized `trace/session_trace.jsonl` (28 events).
