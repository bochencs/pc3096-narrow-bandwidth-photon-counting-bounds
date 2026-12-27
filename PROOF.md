# Sharp uniform law error for a first Fourier moment constraint

## Statement

Use the travelling-channel convention of PC-3096. Fix a common unitary time Fourier transform for the electric field and the time-domain ladder operator,
\[
 E^+(t)=\int_0^\infty W(\omega)a(\omega)e^{-i\omega t}
 \frac{d\omega}{\sqrt{2\pi}},\qquad
 a(t)=\int_{\mathbb R} a(\omega)e^{-i\omega t}\frac{d\omega}{\sqrt{2\pi}} .
\]
Here \(W(\omega)\) is proportional to \(\sqrt{\omega}\). Divide the exact intensity by \(|W(\omega_0)|^2\). Thus a constant weight on the full line gives exactly the flat operator. In the notation of arXiv:2610.30473, Eq. (1), §I.B and Eqs. (27), (30), \(W=\sqrt{2\pi}\,\mathcal E\). See the end for the alternative normalization.

Write
\[
 k(\nu)=\frac1{2\pi}\int e^{-it\nu}g(t)\,dt,\qquad
 \delta=\Delta/\omega_0,\qquad r(g)=\omega_0^{-1}\int|\nu k(\nu)|\,d\nu .
\]
We use nonnegative Schwartz windows and normalize \(\int |k|\le1\). The same upper bound holds if \(g\ge0\) is the inverse transform of a finite Fourier measure with finite first absolute moment. In this case interpret \(|k(\nu)|\,d\nu\) throughout as its variation measure and convolutions as integrals of frequency shifts. The sign convention for time can equivalently be reversed. Let \(d_g(m,\delta)\) be the supremum of the absolute difference of the two expectations over the prescribed inputs and real tests satisfying \(\|f\|_\infty,\operatorname{Lip} f\le1\). Then for every integer \(m\ge1\), \(0<\delta<1\) and \(r>0\),
\[
 \boxed{\displaystyle
  \sup_{g:\ \int|k|\le1,\ r(g)\le r}d_g(m,\delta)
  \asymp \min\{1,\ m\delta+m^{1/4}\sqrt r\}.}
 \tag{1}
\]
Constants are absolute. This gives a sharp uniform dependence on the two Fourier budgets. It is a worst-case statement. An isolated short exposure and a long train of rapid oscillations can behave differently at the same derivative budget.

For any specified window of this class use its actual \(r(g)\) on the right. For larger Fourier mass \(a=\int|k|>0\), apply the result to \(g/a\) and the test \(f(a\,\cdot\,)/\max(1,a)\), multiplying the bound by \(\max(1,a)\). For \(g(t)=g_0(t/T)\) the mass is unchanged and \(r(g)=\int|\nu k_0(\nu)|\,d\nu/(\omega_0T)\). Independently of that estimate,
\[
 d_g(m,\delta)\le 2m\Delta\|g\|_1/\pi .
 \tag{2}
\]
Indeed the difference of each expectation from \(f(0)\) is bounded by the corresponding mean. On the incident band pointwise Cauchy–Schwarz bounds both squared time amplitudes by \(\Delta/\pi\), since the average of \(\omega/\omega_0\) on that band is one. The estimate extends to one-particle marginals, proving (2). Solution 6754 gives this argument with \(2+\delta\) in place of two. SHORT.md sharpens it to a profile-dependent Poisson limit with a uniform remainder as \(\omega_0 T\to0\).

## 1. Operators, units and a smoothing estimate

Set the frequency unit to \(\omega_0\) and translate the carrier to zero. Use \(x=-\omega_0 t\) so the inverse transform has positive phase. Below \(g\) denotes \(g(-x/\omega_0)\) and \(k\) its normalized Fourier kernel. Its first absolute moment in these variables is \(r(g)\) as defined in physical units. Put \(D=-i\partial_x\) in the time coordinate \(x\), \(S(p)=\sqrt{(1+p)_+}\). In a sector of \(l\le m\) photons the two observables are
\[
 A=\sum_{j=1}^l S(D_j)g(x_j)S(D_j),\qquad B=\sum_{j=1}^l g(x_j).
\]
We work on the full tensor power. The symmetric subspace reduces both operators. Added modes are in vacuum and the positive-frequency subspace reduces the exact one-particle operator. The normalized input \(\psi\) is supported on \(|p_j|\le\delta\) in each Fourier variable. Number sectors do not mix, so pure inputs on one sector suffice. We write \(\lesssim\) for inequalities with absolute multiplicative constants.

For domain details, use the comparison operator \(N=1+\sum_j |D_j|\) and the core of bounded Fourier support. On this core \(A\) is positive symmetric, \(\|Au\|\le C_{m,g}\|Nu\|\) by convolution and \(S(p)S(q)\le1+|q|+|p-q|\). The commutator form with \(N\) is bounded in absolute value by \(r\sum_j\|S(D_j)u\|^2\), using \(||p|-|q||\le|p-q|\) and Young's inequality. Nelson's commutator theorem gives essential self-adjointness, hence the positive closure agrees with the Friedrichs realization. Capping \(S\) at \(R\to\infty\) gives bounded operators converging on this core and hence in strong resolvent sense. All bounded continuous tests converge strongly under that approximation.

We record a propagation bound for \(A\). Set \(n(p)=|p|/\sqrt{1+|p|}\). Then
\[
 \|n(D_j)e^{itA}\psi\|\lesssim\delta+r|t| \quad (r|t|\le1).
 \tag{3}
\]
To verify it first cap \(S\). The kernel of the commutator with \(n(D_j)\) is bounded by
\[
 C|p-q||k(p-q)|(1+n(q)).
\]
Indeed for \(a,b\ge0\), the difference of \(a/\sqrt{1+a}\) and \(b/\sqrt{1+b}\) is at most \(2|a-b|/(\sqrt{1+a}+\sqrt{1+b})\), by rationalizing or integration. Multiply by \(S(p)S(q)\). Capping \(n\) as well only decreases its differences. For each fixed cap on \(S\), its Hamiltonian is bounded on the graph space of \(n(D_j)\) by the same convolution estimate. Duhamel and Gronwall give (3) uniformly in the cap on \(S\). Pass to the limit by strong convergence of the groups and lower semicontinuity.

Here is a useful estimate for scalar matrix elements. Suppose a bounded smooth function \(F\) has integrable Fourier transform supported in \([-1/s,1/s]\). For two self-adjoint generators \(X,Y\), one may bound
\[
 |\langle\psi,(F(X)-F(Y))\psi\rangle|
 \lesssim \frac{\|F\|_\infty}{s}
 \sum_a\sup_{|t|\le1/s}\|U_a e^{itX}\psi\|
        \sup_{|t|\le1/s}\|V_a e^{itY}\psi\|
 \tag{4}
\]
provided the scalar Duhamel identity holds on the indicated orbits with \(X-Y=\sum_a U_a^* V_a\) as a form there. We use (4) first with \(X\) bounded and \(Y\) a differential operator acting on smooth vectors. For \(t>0\) insert Duhamel into Fourier inversion. Up to a constant the bilinear integral for a term has kernel \(\widehat F(u+v)\) on \(u,v\ge0\) and vectors \(U_a e^{-iu X}\psi,V_a e^{ivY}\psi\). Each time ranges over \([0,1/s]\). By reflection and Plancherel the kernel on the full line has \(L^2\) operator norm bounded by a constant times \(\|F\|_\infty\). Restriction and Cauchy–Schwarz give (4). Negative times work identically. We may throughout first truncate the original Lipschitz test outside a growing compact interval by a smooth cutoff, with uniformly bounded Lipschitz norm. Then its smooth Fourier cutoffs have ordinary integrable transforms. Bounded convergence at the end recovers the original tests.

## 2. Controlling sums on the incident band

Write \(h=m\delta+m^{1/4}\sqrt r\). It suffices to prove the upper bound for \(h<1/10\). We use scales \(h\le s\le1\). In particular
\[
 m\delta\le h,\qquad \sqrt m\,r\le h^2,\qquad
 M=\delta+r/s,\qquad m M^2\lesssim h^2.
 \tag{5}
\]
For any bounded one-variable function \(b\) having a bounded primitive \(p\), and any vector \(u\) with \(\|u\|\le1,\ \|D_j u\|\le M_0\), one has
\[
 \left\|\sum_j b(x_j)u\right\|\lesssim
 \sqrt m\,\|b\|_\infty +m\|p\|_\infty M_0.
 \tag{6}
\]
Indeed, expand the squared norm, keep the diagonal terms, and in each off-diagonal row integrate \(b(x_j)\) by parts against \(|u|^2\). With \(Z\) the norm on the left we get
\(Z^2\le m\|b\|_\infty^2+2m\|p\|_\infty M_0(Z+\|b\|_\infty)\).
This also proves (6) for complex functions.

Split \(g=a+b\) at Fourier frequency \(s/8\), taking \(a\) supported below this cutoff and \(b\) above it. Sharp Fourier projection suffices. Then
\[
 \|a\|_\infty\le1,\quad
 \|a^{(j)}\|_\infty\le r s^{j-1}\ (j\ge1),\qquad
 \|b\|_\infty\lesssim r/s,\quad
 \|\partial^{-1}b\|_\infty\lesssim r/s^2 .
\]
Define the multiplication operator \(B_a=\sum a(x_j)\), and
\[
 L=\tfrac12\sum_j (a(x_j)D_j+D_j a(x_j)),\qquad C=B_a+L .
\]
These are self-adjoint transport generators (with a real potential for \(C\)). Let \(\phi_t\) be the flow of \(a\) on the line and \(\Phi_t\) its componentwise flow. The group \(U_t=e^{itL}\) acts by composition with \(\Phi_t\) times the positive square root of the Jacobian. This follows by differentiation on smooth functions, and the group is unitary by change of variables. In \(e^{itC}\) include also the phase \(\exp(i\int_0^t B_a(\Phi_v x)\,dv)\). These formulas define strongly continuous groups and justify the differentiations here by smooth approximation. For \(|t|\le2/s\) both groups send the incident state into vectors with
\[
 \|D_j u\|\lesssim M .
 \tag{7}
\]
Indeed \(\phi'_t\) is bounded by \(e^{r|t|}\), the logarithmic derivative in \(x\) of \(\phi'_t\) by \(e^{r|t|}|t|rs\), and the corresponding phase derivative by \(e^{r|t|}|t|r\). Applying the unitary change of variables gives (7) without a dimension factor.

## 3. Replacement by transport at each scale

For the Fourier-supported test of (4) we claim
\[
 \left|\langle F(A)-F(C)\rangle\right|
   +\left|\langle F(B)-F(B_a)\rangle\right|
 \lesssim \|F\|_\infty h^2/s^2 ,
 \tag{8}
\]
where brackets denote expectation in \(\psi\). We prove this using (4), bounding the sum of products there by \(O(h^2/s)\).

For the omitted \(b\), (6) and (7) give
\[
 \left\|\sum b(x_j)u\right\|\lesssim
 \sqrt m\,r/s+m rM/s^2\lesssim h^2/s
\]
on the \(C\) orbit or the initial state. This proves the \(B\) comparison by commutation or the scalar Bernstein inequality. In \(A\) expand both factors \(S=1+(S-1)\). Since \(|S(p)-1|\lesssim n(p)\), (3), (7) and boundedness of \(b\) bound the other three contributions to (4), before its prefactor, by \(O(m(r/s)(M+M^2))\). This is \(O(h^2/s)\) by (5).

For the retained part \(a\), compare its exact kernel to \(C\). With \(\nu=p-q\), the multiplier of the difference is
\[
 W(p,q)=S(p)S(q)-1-(p+q)/2 .
\]
Separate \(W(\nu,0)=S(\nu)-1-\nu/2\), which is \(O(\nu^2)\) for \(|\nu|\le s/8\). With the Fourier kernel of \(a\) this term is multiplication by a function with supremum \(O(sr)\) and primitive bounded by \(O(r)\). By (6) on the right orbit its summed norm is \(O(\sqrt m\,sr+m rM)\). The remaining multiplier obeys
\[
 |W(p,q)-W(\nu,0)|\lesssim |\nu|\,n(q)+ n(p)n(q).
 \tag{9}
\]
For \(|q|\le1/2\) use \(W=-(S(p)-S(q))^2/2\), differentiating at fixed \(\nu\) over a compact subset of \(p,q>-1\). For \(|q|>1/2\) both \(n(p),n(q)\) are comparable to \(\sqrt{1+|q|}\). The same bounds hold with a cap \(R\ge2\) on \(S\).

For explicit factorization in (4), divide the multiplier in (9) by the right-hand weight sum and split it according to the two summands. The resulting middle operators have norms \(O(r)\) and \(O(1)\) by domination of their kernels by \(|\nu k(\nu)|\) and \(|k(\nu)|\). The exterior factors are \(n(D_j)\) on the right and either identity or \(n(D_j)\) on the left. Thus (3) and (7) bound the total by \(O(m rM+mM^2)\). The estimates apply first to the bounded cap of \(A\), with \(|S-1|\lesssim n\) still valid. Passing to the limit proves (8).

## 4. The transport estimate and summation

We prove the single-scale formula
\[
 \langle F(A)-F(B)\rangle=
 \operatorname{Re}\langle L_g\psi,F'(B)\psi\rangle
 + O(\|F\|_\infty h^2/s^2)
 \tag{10}
\]
for real \(F\) as above, where \(L_g\) denotes the symmetrized differential expression \(L\) with \(g\) in place of \(a\). Only its action on the incident vector is needed. The first-order term uses the same operators at all scales.

### 4.1. Differentiating the incident amplitude

Write \(P=\sum a(x_j)D_j,\ W=\sum a'(x_j)\), so \(L=P-iW/2\). We have
\[
 \|L\psi\|+\|L_g\psi\|\lesssim h,\qquad
 \|(L_g-L)\psi\|\lesssim h^2/s,\qquad
 \|L^2\psi\|\lesssim h^2 .
 \tag{11}
\]
The first two follow from (6) for \(a',g',b'\), using primitives \(a,g,b\) and the incident bandwidth. In detail, \(\|P\psi\|\le m\delta\) and \(\|W\psi\|\lesssim\sqrt m r+m\delta\), with the difference bounded by \(O(\sqrt m r+m\delta r/s)\).

For the last bound, direct differentiation gives
\(\|P^2\psi\|\le m^2\delta^2+m r\delta\).
By (6) applied to \(D_j\psi/\delta\), still bandlimited, \(\|WP\psi\|\lesssim m\delta(\sqrt m r+m\delta)\).
Also \([P,W]=-i\sum a(x_j)a''(x_j)\). Writing \(aa''=(aa')'-(a')^2\) and using (6) gives
\[
 \|[P,W]\psi\|\lesssim\sqrt m rs+m r\delta+m r^2 .
\]
Finally integrate \(\int W^4|\psi|^2\) by parts using \(W=\sum\partial_j a(x_j)\) in one factor. This gives
\[
 \|W^2\psi\|^2\le
 \|W^2\psi\|(3\|[P,W]\psi\|+2\|WP\psi\|).
\]
These estimates and (5) prove (11). Integration by parts holds by smooth bandlimited approximation.

### 4.2. Symmetric times

By the group formula,
\[
 \langle e^{itC}\rangle=
 \int \overline{U_{-t/2}\psi(x)}\,U_{t/2}\psi(x)
       e^{itB_a(x)+iE_t(x)}\,dx ,
 \quad
 E_t(x)=\int_{-t/2}^{t/2}\big(B_a(\Phi_v x)-B_a(x)\big)\,dv .
\]
Indeed the operator is \(U_{t/2}\) times multiplication by the indicated exponential times \(U_{t/2}\).

For \(|t|\le2/s\) we claim
\[
 \|E_t U_{\pm t/2}\psi\|\lesssim |t|^3 h^2 s,\qquad
 \|(\partial_t E_t)U_{\pm t/2}\psi\|\lesssim t^2 h^2 s .
 \tag{12}
\]
In both the integral and its endpoint average the term linear in \(v\) cancels. The second flow derivative of \(B_a\) is the sum of
\(a(a')^2+a^2 a''=(a^2a')'-a(a')^2\)
evaluated at the shifted coordinates. By unitarity, multiplying \(U_{\pm t/2}\psi\) by the sum shifted by \(\Phi_v\) costs the norm of the unshifted sum acting on \(U_{\pm t/2-v}\psi\). By (6) and (7) this is at most
\[
 C(\sqrt m rs +m r M +m r^2)\lesssim h^2 s .
\]
For the last inequality use \(m r\delta\le h^3,\ m r^2/s\le h^4/s\). Taylor's formula proves (12).

Here are details for passing these time estimates to a bounded test without a Fourier \(L^1\) loss. Use \(\tau=st\) on \([-2,2]\). If the coefficient \(R_t(x)\) of \(e^{itB_a(x)}\) in a remainder satisfies
\[
 \int \|R_{\tau/s}(x)\|_{H^1_\tau([-2,2])}\,dx\le D_* ,
\]
then its contribution to \(\langle F(C)\rangle\) by Fourier inversion is bounded by \(C\|F\|_\infty D_*\). Indeed cut off in \(\tau\) smoothly outside \([-1,1]\), keeping the cutoff equal to one on \([-1,1]\). The Fourier \(L^1\) norm of this coefficient in \(t\) is bounded by its rescaled \(H^1\) norm times a fixed constant, by Cauchy–Schwarz and Plancherel. Multiplication by \(e^{itB_a(x)}\) translates that transform. Integrating against \(F\) gives the claim.

Put \(u_\pm(\tau,x)=U_{\pm\tau/(2s)}\psi(x)\). By (11), in \(L_x^2 H^1_\tau\),
\[
 u_\pm=\psi\ \pm\frac{i\tau}{2s}L\psi+O(h^2/s^2),\qquad
 \|\partial_\tau u_\pm\|_{L_x^2 H^1_\tau}\lesssim h/s .
\]
The first follows by Taylor's formula for the unitary group, including its first derivative. The second uses \(h\le s\). The interval Sobolev embedding \(H^1\subset L^\infty\), the product rule and Cauchy–Schwarz in \(x\) show that in \(L_x^1 H^1_\tau\),
\[
 \overline{u_-}u_+=|\psi|^2+
 \frac{i\tau}{s}\operatorname{Re}(\overline{\psi}\,L\psi)+O(h^2/s^2).
\]
The additional factor \(e^{iE_{\tau/s}}-1\) multiplying \(\overline{u_-}u_+\) contributes \(O(h^2/s^2)\) in the same norm. In fact (12) gives \(\|(e^{iE}-1)u_\pm\|_{L^2_{x,\tau}}\lesssim h^2/s^2\), and the same for \((\partial_\tau e^{iE})u_\pm\). In each product pair this bound with the \(L_x^2 L^\infty_\tau\) norm of the other amplitude or its derivative. This proves the claimed remainder estimate.

Fourier inversion now yields
\[
 \langle F(C)-F(B_a)\rangle
 =\operatorname{Re}\langle L\psi,F'(B_a)\psi\rangle+
 O(\|F\|_\infty h^2/s^2).
\]
Replacing \(L\) by \(L_g\) costs the same error by (11) and \(\|F'\|_\infty\lesssim\|F\|_\infty/s\). For \(B_a\) to \(B\), use
\[
 \|(F'(B_a)-F'(B))\psi\|\le
 \|F''\|_\infty\|(B_a-B)\psi\|
 \lesssim (\|F\|_\infty/s^2)(h^2/s)
\]
and multiply by \(O(h)\). The derivative estimates follow by convolution with a smooth Fourier cutoff equal to one on the support. This proves (10) by (8).

### 4.3. Summing the scales

Let \(\varphi\) be a real Schwartz kernel of integral one with Fourier support in \([-1,1]\). Write \(f_s=f*\varphi_s\), with \(\varphi_s(t)=s^{-1}\varphi(t/s)\). Take successively \(F=f_1\) and \(F=f_s-f_{2s}\) at dyadic scales down to the last \(s_*\in[h,2h)\). Then \(\|F\|_\infty\lesssim s\) by the Lipschitz bound, including for \(s=1\). The remainders in (10) sum to \(O(h)\). The main terms add to
\(\operatorname{Re}\langle L_g\psi,f_{s_*}'(B)\psi\rangle=O(h)\)
since \(\|f_{s_*}'\|_\infty\lesssim1\). Finally \(\|f-f_{s_*}\|_\infty\lesssim h\). This proves the upper bound of (1).

## 5. Matching lower bounds

We continue in the normalized units. We may calculate with a nonnegative trigonometric polynomial \(g\) with positive Fourier coefficients, mass strictly below one and first absolute Fourier moment strictly below \(r\). Indeed use the allowed windows \(g_T(x)=g(x)e^{-x^2/(2T^2)}\) as \(T\to\infty\). Their Fourier kernels convolve the discrete coefficients with a probability Gaussian of mean absolute frequency \(O(T^{-1})\). Thus the budgets hold for sufficiently large \(T\). For fixed incident vector the laws converge against bounded continuous tests. For the exact generator, the proof of essential self-adjointness in §1 also works for a finite discrete Fourier measure. The windowed operators converge to it on the common core, since Gaussian convolution tends strongly to the identity on \(L^2((1+|p|)\,dp)\). This last assertion follows from continuity of translations, the weight inequality \(1+|p+v|\le(1+|p|)(1+|v|)\), and Gaussian concentration. The same argument applies with spectator variables. Core convergence again gives strong resolvent convergence. The flat case also follows directly by dominated convergence.

**Bandwidth.** Take \(g=1/4\) and the symmetric \(m\)-fold product of a normalized photon supported in \([\delta/2,\delta]\). The flat reading is \(m/4\). The exact reading is at least \(m/4+m\delta/8\). Testing by the distance to \(m/4\) clipped at one gives a lower bound \(\min(1,m\delta/8)\).

**Fourier moment.** Put
\[
 d=\min(1/8,m^{1/4}\sqrt r),\qquad c=1/4,\qquad
 t=\frac{2\pi}{cd},\qquad \lambda=\frac{\zeta}{t\sqrt m},
 \qquad g(x)=c+2\lambda\cos(dx),
\]
with \(\zeta=1/100\). The window is positive, has mass \(c+2\lambda<1\) and moment \(2\lambda d<r\). Take a product of \(m\) copies of one normalized photon whose Fourier support is \([-a,a]\), with \(0<a<\min(d/4,\delta)\). We take \(a\downarrow0\) for fixed \(m,d\). In either model the \(m\)-photon characteristic function at \(t\) is the \(m\)-th power of the corresponding one-photon characteristic function.

Remove the phase \(e^{itc}\) from each one-photon characteristic function. Write \(b_0\) for the resulting flat number and \(a_0\) for the exact one. Setting \(z=\lambda t=\zeta/\sqrt m\), we have
\[
 b_0=1-z^2+O(z^3),\qquad
 a_0=1+i\gamma z^2+O(z^3)+o_{a\downarrow0}(1),
 \quad |\gamma|\le C
 \tag{13}
\]
with an absolute constant. For \(b_0\) the expansion follows immediately because the expectation of \(\cos(dx)\) vanishes and that of \(\cos^2(dx)\) equals \(1/2\) by disjoint frequency shifts.

For \(a_0\), split the exact one-body generator into
\[
 H_0=c(1+D)_+,\qquad \lambda V=\lambda S(D)(e^{idx}+e^{-idx})S(D).
\]
Expand by Duhamel around \(H_0\) through second order with the full unitary group on the outside of the third-order remainder. This expansion is valid by differentiating on bounded-frequency vectors. Each application of \(V\) shifts their support by \(\pm d\), with the two square-root weights at the old and new frequencies. Throughout the first three applications all frequencies satisfy \(|p|\le a+3d<1/2\), so each application costs at most three in norm. The third-order remainder is bounded by \((3z)^3/6\).

The zeroth order tends to one after phase removal. First order vanishes by support. Only opposite successive shifts return to the incident band at second order. For each initial frequency \(p\) these two paths have weights \((1+p)(1+p\pm d)\), the common factor \(e^{itcp}\), and time integrals
\[
 -\lambda^2\int_{0<v<u<t} e^{\pm icd(u-v)}\,dv\,du .
\]
The real parts of both integrals vanish because \(tcd=2\pi\). Their absolute values are at most \(z^2/2\). Letting \(a\downarrow0\) proves (13).

Taking powers gives
\[
 \operatorname{Re}(a_0^m-b_0^m)
 =\zeta^2+O(\zeta^3+\zeta^4)+o_{a\downarrow0}(1)
\]
uniformly in \(m\) apart from the final limit. Indeed terms quadratic and higher in the deviations from one are \(O(m^2 z^4 e^{C m z^2})\) after taking that limit. More explicitly, the two third-order errors total at most \(35z^3/6\), using \(8z^3/6\) for the flat case. The quadratic coefficients have modulus at most one after the \(a\downarrow0\) limit, so each deviation is bounded by \(2z^2+o(1)\). The sum of both higher binomial tails is bounded by \(4\zeta^4 e^{2\zeta^2}+o(1)\). These bounds leave more than \(\zeta^2/2\) in the limit. Use the admissible test
\(f(u)=t^{-1}\cos(t(u-mc))\).
The supremum of the law difference is at least \(\zeta^2/(2t)\), a constant times \(d\). This calculation uses the actual operators during the excursions outside the band. Combining the two lower bounds proves (1).

## Scope

The first absolute Fourier moment is a regularity budget. It can force small uniform error even for photon numbers growing with the carrier scale, precisely when both terms in (1) tend to zero. Conversely a long shutter with a small periodic modulation attains the second term up to constants. Rapid structure can therefore leave appreciable law error at arbitrarily small relative bandwidth, while (2) protects sufficiently short isolated exposures of bounded height.

The prior B result in Physics Commons issue 6754 supplies a sufficient characteristic-function estimate, a short-exposure estimate of the form (2) and a rapid-modulation example. Formula (1) gives matching bounds over the stated Fourier class. Sharpness for a prescribed profile, such as an unmodulated Gaussian, is a separate question. SHORT.md gives that result in the short-exposure regime.

If one divides by the paper's bare \(|\mathcal E(\omega_0)|^2\) while retaining the unitary normalization for \(a(t)\), the exact observable becomes \(2\pi A\). For this convention the worst-case distance over the same Fourier budgets is exactly two for all \(m\ge1\), \(0<\delta<1\), \(r>0\). Indeed approximate the constant \(g=1/2\) as in §5 and use one photon above the carrier. The flat reading \(1/2\) and all exact readings at least \(\pi\) have separation exceeding two. An admissible clipped linear test then realizes the full gap in the limit. For an individual window, (1) times \(2\pi\), plus \(\min(2,(2\pi-1)m\|g\|_\infty)\), bounds the error by scaling the test and comparing \(2\pi B\) to \(B\). The short-exposure limit in SHORT.md is unchanged since \(H(2\pi u)\le 2\pi H(u)\).
