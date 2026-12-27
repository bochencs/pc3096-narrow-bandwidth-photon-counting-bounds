# A sharp short-exposure limit for each fixed profile

This complements the worst-case Fourier estimate in PROOF.md for PC-3096. Use the same travelling-channel convention and nonnegative observables \(A,B\). Write \(T=\omega_0 T_{\rm phys}\), \(\delta=\Delta/\omega_0\), and take \(g(t)=g_0(t/T_{\rm phys})\) with \(g_0\) a fixed nonzero, nonnegative Schwartz function. The normalization keeps the height fixed. Define
\[
 a=\frac{\delta T}{\pi},\qquad \alpha=ma=\frac{m\Delta T_{\rm phys}}{\pi},\qquad H(u)=\min(2,u)\quad(u\ge0).
\]
For a homogeneous Poisson random measure on the line of intensity \(\alpha\,dy\), set
\[
 P(\alpha)=\mathbb E\,H\left(\int_{\mathbb R} g_0(y)\,N_\alpha(dy)\right).
\]
The random integral is finite almost surely by integrability.

For every \(0<\eta<1\), as \(T\downarrow0\) we have
\[
 \boxed{\displaystyle d_g(m,\delta)=P(\alpha)+
 O_{g_0,\eta}\!\left(\min(1,\alpha)\,T^{1-\eta}\right).}
 \tag{S1}
\]
The bound is uniform over all \(m\ge1,\ 0<\delta<1\), including entangled inputs. In particular
\[
 d_g(m,\delta)\asymp_{g_0}\min(1,m\Delta T_{\rm phys})
 \qquad (0<T<T_0(g_0)).
\]
If \(\alpha\to0\), the leading term is \(\alpha\int\min(2,g_0(y))\,dy\). For \(\alpha\to\alpha_0>0\) finite there is a strictly positive limit \(P(\alpha_0)\). For \(\alpha\to\infty\) the limit is two. All three statements assume \(T\to0\). The maximal law error requires only product inputs for these asymptotics. In the third case we can use fewer than \(m\) photons.

## 1. The exact reading is typically small

Use normalized time \(x=-\omega_0t\) as in PROOF.md and relabel the reflected profile \(g_0(-\,\cdot\,)\) by \(g_0\). This preserves \(P\) and every displayed profile integral. In the one-photon sector \(A_1=S(D)g_0(x/T)S(D)\), with \(S(p)=\sqrt{(1+p)_+}\). We claim that for each positive integer \(q\), every normalized incident photon satisfies
\[
 \langle H(A_1)\rangle\le C_{q,g_0}\,\delta T^{2-1/(q+1)}
 \qquad(0<T\le1).
 \tag{S2}
\]
The spectral theorem gives
\[
 \langle\psi,H(A_1)\psi\rangle
 \le3\langle\psi,A_1(1+A_1)^{-1}\psi\rangle
 \le3\left(\|\theta\|^2+\int g_0(x/T)|S(D)(\psi-\theta)(x)|^2 dx\right)
\]
for any bounded-frequency trial correction \(\theta\). The second inequality follows by minimizing the quadratic expression over the form domain.

Put \(u=S(D)\psi\). With the unitary Fourier transform, Cauchy–Schwarz on the incident band gives
\(
 \|u^{(j)}\|_\infty\le\delta^j\sqrt{\delta/\pi}
\)
for each integer \(j\ge0\). For \(U\ge1\) choose a polynomial \(p_*\) of degree less than \(q\) so that
\[
 \int_1^2 z^j p_*(z)\,dz=(iU)^{-j}u^{(j)}(0)\qquad(0\le j<q).
\]
The coefficient matrix is the positive definite moment matrix of \(1,z,\ldots,z^{q-1}\) on \([1,2]\). Hence \(\|p_*\|_{L^\infty[1,2]}\le C_q\sqrt\delta\). Define the trial vector in frequency by
\[
 \widehat\theta(p)=\frac{\sqrt{2\pi}}{U S(p)}p_*(p/U)
 \quad(U\le p\le2U),
\]
zero elsewhere. Its squared norm is at most \(C_q\delta/U^2\). The function \(v=S(D)\theta\) is \(\int_1^2 e^{ixUz}p_*(z)\,dz\). Its first \(q\) Taylor coefficients agree with those of \(u\). Its derivative of order \(q\) has supremum at most \(C_q U^q\sqrt\delta\), whence
\(
 |u(x)-v(x)|\le C_q\sqrt{\delta}\,(U|x|)^q
\)
for all \(x\). The trial cost is bounded by
\[
 C_{q,g_0}\delta\big(U^{-2}+T(UT)^{2q}\big).
\]
Taking \(U=T^{-1+1/(2q+2)}\) gives (S2). The trial vector need not be incident-band limited. It enters only the variational inequality for the exact operator.

On an \(l\)-photon sector, subadditivity of \(H\) and strong commutation of the individual positive observables give
\[
 \langle H(A)\rangle\le C_{q,g_0}\,la\,T^{1-1/(q+1)}.
 \tag{S3}
\]
Indeed each one-particle marginal is supported on the incident band. This proof controls the clipped law even when the mean alone has the larger order \(la\).

## 2. Flat readings and Poisson integrals

The flat operator is multiplication by \(\sum_{j=1}^l g_0(x_j/T)\). We prove
\[
 \sup_\psi \langle H(B)\rangle=P(la)+O_{g_0}(laT)
 \tag{S4}
\]
on this sector. The product of photons with normalized constant Fourier amplitude on \([-\delta,\delta]\) achieves the same estimate.

Let \(Y=x/T\) for one coordinate. Conditional on all the other coordinates, the density of \(Y\) for an arbitrary incident vector is bounded by \(a\). Indeed almost every section is bandlimited in that coordinate, and after normalization pointwise Cauchy–Schwarz bounds its squared amplitude by \(\delta/\pi\) before rescaling. For the constant Fourier amplitude the unconditioned density is
\(
 a\,\operatorname{sinc}^2(\delta T y)
\)
where \(\operatorname{sinc}(z)=\sin(z)/z\). Consequently, for any fixed nonnegative reading \(s\) from the remaining coordinates,
\[
 \mathbb E H(s+g_0(Y))\le H(s)+a\,J(s),
 \qquad J(s)=\int\big(H(s+g_0(y))-H(s)\big)\,dy.
\]
For the constant Fourier amplitude this inequality has slack at most \(C_{g_0} a T^2\), uniformly in \(s\), since \(1-\operatorname{sinc}^2 z\le C z^2\).

If \(Z_a=\int g_0\,dN_a\), then
\[
 |\mathbb E H(s+Z_a)-H(s)-aJ(s)|\le
 \frac{a^2}{2}\iint\min(2,g_0(y),g_0(z))\,dy\,dz .
 \tag{S5}
\]
For a bounded spatial interval, differentiate the Poisson series twice in the intensity. The second derivative integrates the expected second difference with increments \(g_0(y),g_0(z)\). Its absolute value is bounded by the displayed double integral, since the first differences are nonnegative and bounded by the smaller of two and the increment. Taylor's theorem gives (S5). Let the interval increase to the line, using dominated convergence for the first difference. The double integral is finite since its integrand is at most \(\sqrt{g_0(y)g_0(z)}\).

Replace the coordinates successively by independent copies of \(Z_a\) in the sum of readings. Conditional on the unreplaced coordinates other than the one being replaced and on the independent Poisson variables, the same density bound holds. Integrating out previously discarded coordinates merely takes mixtures of conditional laws. Each replacement can decrease the expectation by at most \(C_{g_0}a^2\). For the constant-spectrum product input the absolute change is at most \(C_{g_0}(a^2+aT^2)\). The superposition of the \(l\) Poisson measures has intensity \(la\). Since \(a\le T/\pi\), this proves (S4).

## 3. Comparing laws and handling large \(m\)

For an admissible test \(f\), \(|f(u)-f(0)|\le H(u)\) on the nonnegative half-line. Conversely \(H(u)-1\) extends to an admissible test by the constant \(-1\) on the negative half-line. Thus (S3), (S4), the product lower bound, and monotonicity of \(P\) give
\[
 |d_g(m,\delta)-P(\alpha)|\le C_{q,g_0}\alpha T^{1-1/(q+1)} .
 \tag{S6}
\]
The upper bound uses the maximum over sectors \(l\le m\). The lower bound uses \(l=m\). Coherences between number sectors do not affect either law.

By (S5), \(P(\alpha)=\alpha J(0)+O_{g_0}(\alpha^2)\) at zero, with \(J(0)>0\). Also \(P\) is Lipschitz by Poisson superposition and \(\int g_0<\infty\). Its deficit from two satisfies
\[
 0\le 2-P(b)\le 2e^2\exp(-\kappa b),
 \qquad \kappa=\int (1-e^{-g_0(y)})\,dy>0,
\]
by the Poisson Laplace transform and the event \(Z_b<2\).

Take \(q\) so large that \(1/(q+1)<\eta\). For \(\alpha\le L=1+\kappa^{-1}\log(1/T)\), (S6) implies (S1), absorbing the logarithm for \(\alpha\ge1\). For \(\alpha>L\), take \(l=\lfloor L/a\rfloor\) photons and apply (S6) with that photon bound. The error for at most \(m\) photons is at least the error for at most \(l\). Since \(la\ge L-a\), both \(P(la)\) and \(P(\alpha)\) are within \(O_{g_0}(T)\) of two. The trivial upper bound of two now proves (S1). The three asserted regimes follow.
