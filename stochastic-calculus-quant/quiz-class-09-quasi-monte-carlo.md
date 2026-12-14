---
quiz: "Class 09 — Quasi-Monte Carlo: derivations"
tags:
  foundations: "Foundations: effective dimension and randomisation"
  kh: "Discrepancy and Koksma–Hlawka"
  lds: "Halton, Sobol and randomised QMC"
  paths: "Path construction and effective dimension"
---

## foundations

Q: Let $f\in L^2([0,1)^d)$ have ANOVA decomposition $f=\sum_{v\subseteq\{1,\dots,d\}}f_v(u_v)$ with component variances $\sigma_v^2=\int f_v^2$, total variance $\sigma^2=\sum_{v\neq\emptyset}\sigma_v^2$ and a level $p$ close to one. Which pair of definitions of the truncation dimension $d_T$ and the superposition dimension $d_S$ is correct, together with how each reacts to a permutation of the coordinates of $u$?
- $d_T$: smallest $s$ with $\sum_{v\subseteq\{1,\dots,s\}}\sigma_v^2\ge p\,\sigma^2$; $d_S$: smallest $s$ with $\sum_{0<|v|\le s}\sigma_v^2\ge p\,\sigma^2$; a permutation can change $d_T$ but never $d_S$
- $d_T$: smallest $s$ with $\sum_{0<|v|\le s}\sigma_v^2\ge p\,\sigma^2$; $d_S$: smallest $s$ with $\sum_{v\subseteq\{1,\dots,s\}}\sigma_v^2\ge p\,\sigma^2$; a permutation can change $d_S$ but never $d_T$
- $d_T$: smallest $s$ with $\sum_{v\subseteq\{1,\dots,s\}}\sigma_v^2\ge p\,\sigma^2$; $d_S$: smallest $s$ with $\sum_{0<|v|\le s}\sigma_v^2\ge p\,\sigma^2$; a permutation changes both and also the total $\sigma^2$
- $d_T$: smallest $s$ with $\sum_{v\ni s}\sigma_v^2\ge p\,\sigma^2$; $d_S$: smallest $s$ with $\sum_{|v|=s}\sigma_v^2\ge p\,\sigma^2$; a permutation can change $d_T$ but never $d_S$
<!-- YW5zOjA= -->
> Truncation dimension counts how many *leading* coordinates carry the share $p$ of the variance, so it depends on the order of the coordinates; superposition dimension bounds the *order of interactions* $|v|$, which a relabelling of coordinates leaves unchanged. The total $\sigma^2$ is the variance of $f(u)$ and is invariant under any measure-preserving relabelling, which is why bridge and PCA constructions help QMC and do nothing for plain MC. Swapping the two definitions reverses the dependence on order; the "$v\ni s$" and "$|v|=s$" sums pick single slices instead of cumulative shares.
> Ref: deck class-09, frames "Definition: the ANOVA decomposition" and "Definition: truncation and superposition dimension"; rules/09_quasi-monte-carlo.md, Key concepts (Effective dimension (ANOVA)); Lemieux, Ch. 6 (6.3 ANOVA decomposition and effective dimension)

Q: A randomised QMC rule maps a fixed point set $P_N=\{x_1,\dots,x_N\}\subset[0,1)^d$ to random points $\tilde x_1,\dots,\tilde x_N$ and estimates $I=\int_{[0,1)^d}f(u)\,du$ by $\frac1N\sum_{i=1}^Nf(\tilde x_i)$. Which pair of requirements does the randomisation have to meet, what does each buy, and which randomisations meet both for a base-2 $(t,m,d)$-net?
- The $\tilde x_i$ are mutually independent $U[0,1)^d$ draws (buys unbiasedness) and $N=2^m$ (buys a small variance); any random shift modulo 1 keeps a net a net
- Each $\tilde x_i$ is marginally $U[0,1)^d$ (buys unbiasedness) and $V_{HK}(f)<\infty$ (buys a small variance); only Owen scrambling keeps a net a net
- The set keeps its low discrepancy (buys unbiasedness) and each $\tilde x_i$ is marginally $U[0,1)^d$ (buys a small variance); digital shift and Owen scrambling keep a net a net
- Each $\tilde x_i$ is marginally $U[0,1)^d$ (buys unbiasedness) and the set keeps its low discrepancy (buys a small variance); digital shift and Owen scrambling keep a net a net
<!-- YW5zOjM= -->
> Requirement (i), marginal uniformity, gives $\mathbb E\,\hat I=I$ by linearity and needs nothing of the point set (Cranley–Patterson: $\{x+\Delta\}$ is uniform for any fixed $x$). Requirement (ii), keeping the low discrepancy, is what makes the variance small. A digital (XOR) shift and Owen's nested scrambling permute elementary intervals among themselves, so a $(t,m,d)$-net stays a net; a shift modulo 1 suits lattices but does not preserve the net structure. Mutual independence of the points would destroy the low discrepancy, and $V_{HK}<\infty$ is a property of $f$, not of a randomisation.
> Ref: deck class-09, frames "Randomised QMC: what we need", "Proposition: random shifts are unbiased" and "Digital shift and Owen scrambling"; rules/09_quasi-monte-carlo.md, Key concepts (Randomised QMC (GL 5.4)); Lemieux, Ch. 6 (6.2 Randomized quasi-Monte Carlo); Glasserman (GL) Ch. 5 (5.4 Randomized QMC)

## kh

Q: Let $P_N=\{x_1,\dots,x_N\}\subset[0,1)^d$, $\hat I_N=\frac1N\sum_i f(x_i)$ estimate $I(f)=\int_{[0,1)^d}f$, $V_{HK}(f)$ be the Hardy–Krause variation of $f$ and $D_N^*$ the star discrepancy of $P_N$. Which inequality is Koksma–Hlawka, and what error rate does it give for a low-discrepancy sequence?
- $|\hat I_N-I(f)|\le V_{HK}(f)\,D_N^*(P_N)$, so the error is $O\big((\log N)^d/N\big)$
- $|\hat I_N-I(f)|\le V_{HK}(f)\sqrt{D_N^*(P_N)}$, so the error is $O\big((\log N)^{d/2}/\sqrt N\big)$
- $|\hat I_N-I(f)|\le V_{HK}(f)^2\,D_N^*(P_N)$, so the error is $O\big((\log N)^d/N^2\big)$
- $|\hat I_N-I(f)|\le V_{HK}(f)\,D_N^*(P_N)/\sqrt N$, so the error is $O\big((\log N)^d/N^{3/2}\big)$
<!-- YW5zOjA= -->
> The bound is the product of a property of the integrand ($V_{HK}$) and a property of the points ($D_N^*$); a low-discrepancy sequence has $D_N^*=O((\log N)^d/N)$, and that rate passes straight to the error. The square-root version mixes in the i.i.d. Monte Carlo rate, which belongs to random points (whose discrepancy is $O(\sqrt{\log\log N/N})$), not to the inequality. Remember it is a worst-case bound, not an error estimate.
> Ref: deck class-09, frames "Theorem: Koksma–Hlawka inequality" and "Definition: low-discrepancy sequence; known rates"; rules/09_quasi-monte-carlo.md, Key concepts (Star discrepancy; Koksma–Hlawka inequality); Glasserman (GL) Ch. 5 (5.1 General Principles); Lemieux, Ch. 5 (5.6.1 Discrepancy and related measures)
> Similar: rules/09_quasi-monte-carlo.md, Self-check question 1

Q: In one dimension, let $f\in C^1[0,1]$, points $x_1,\dots,x_N\in[0,1)$ and the local discrepancy $\Delta(u)=\frac1N\sum_i\mathbf 1\{x_i<u\}-u$. Using $\int_0^1f'(u)\mathbf 1\{x_i<u\}\,du=f(1)-f(x_i)$ and integration by parts, which identity yields the 1-D Koksma–Hlawka bound?
- $\frac1N\sum_if(x_i)-\int_0^1f(u)\,du=\int_0^1f(u)\,\Delta(u)\,du$
- $\int_0^1f(u)\,du-\frac1N\sum_if(x_i)=\int_0^1f'(u)\,u\,\Delta(u)\,du$
- $\int_0^1f(u)\,du-\frac1N\sum_if(x_i)=\int_0^1f'(u)\,\Delta(u)\,du$
- $\int_0^1f(u)\,du-\frac1N\sum_if(x_i)=f(1)\,\Delta(1)-\int_0^1f'(u)\,du$
<!-- YW5zOjI= -->
> Average the first identity over $i$ to get $\int f'(u)\frac1N\sum_i\mathbf 1\{x_i<u\}du=f(1)-\frac1N\sum_if(x_i)$; integration by parts gives $\int f'(u)\,u\,du=f(1)-\int f$. Subtracting, $\int_0^1f'(u)\Delta(u)\,du=\int f-\frac1N\sum_if(x_i)$, and then $|\cdot|\le\sup|\Delta|\int|f'|=D_N^*V(f)$. The option with $f(u)\Delta(u)$ forgets that the integration by parts moves the derivative onto $f$; bounding it would need $\int|f|$, not the variation.
> Ref: deck class-09, frames "Proof (1/2): the error identity" and "Proof (2/2): the bound, and what it tells us"; rules/09_quasi-monte-carlo.md, Key concepts (Koksma–Hlawka inequality); Glasserman (GL) Ch. 5 (5.1 General Principles)

## lds

Q: Write $n=\sum_{k\ge0}a_kb^k$ with digits $a_k\in\{0,\dots,b-1\}$. Which is the radical inverse $\phi_b(n)$, and which stratification property does the van der Corput sequence $x_n=\phi_b(n)$ have?
- $\phi_b(n)=\sum_ka_k\,b^{-k}$, and any $b^m$ consecutive points put one point in each interval $[jb^{-m},(j+1)b^{-m})$
- $\phi_b(n)=\sum_ka_k\,b^{-k-1}$, and each block $n=jb^m,\dots,(j+1)b^m-1$ puts one point in each interval $[kb^{-m},(k+1)b^{-m})$
- $\phi_b(n)=\sum_ka_k\,b^{-k-1}$, and each block $n=jb^m,\dots,(j+1)b^m-1$ puts $b$ points in each interval $[kb^{-m},(k+1)b^{-m})$
- $\phi_b(n)=\sum_ka_{K-k}\,b^{-k-1}$ with $K$ the top digit, and each block of $b^m$ points fills every $[kb^{-m},(k+1)b^{-m})$
<!-- YW5zOjE= -->
> The radical inverse reflects the digits about the radix point, so digit $a_k$ moves to position $b^{-k-1}$ (e.g. $6=110_2\mapsto0.011_2=3/8$). Within an aligned block $n=jb^m,\dots,(j+1)b^m-1$ the last $m$ digits run through every combination while the top digits stay fixed, and those last digits fix the first $m$ digits of $\phi_b(n)$, so each interval of length $b^{-m}$ gets exactly one point (for the first block the points are exactly the grid $\{kb^{-m}\}$). With $b^{-k}$ the leading digit $a_0$ lands in front of the radix point and the point leaves $[0,1)$.
> Ref: deck class-09, frames "Van der Corput: the radical inverse" and "Proposition: the van der Corput blocks are perfect grids"; rules/09_quasi-monte-carlo.md, Key concepts (Halton); Glasserman (GL) Ch. 5 (5.2 Low-Discrepancy Sequences); Lemieux, Ch. 5 (5.2 Main constructions: basic principles)
> Similar: rules/09_quasi-monte-carlo.md, Self-check question 2

Q: For Sobol' coordinate $j$ with direction numbers $v_{j,k}$ ($k=1,2,\dots$) and $\oplus$ the bitwise XOR, the $n$-th point in Gray-code order is the XOR of the $v_{j,k}$ selected by the bits of $g(n)=n\oplus\lfloor n/2\rfloor$, bit $k$ counted 1-based from the least significant. Which recurrence produces the next point?
- $x_{n+1,j}=x_{n,j}\oplus v_{j,c(n)}$, with $c(n)$ the 1-based position of the highest set bit of $n$
- $x_{n+1,j}=\{x_{n,j}+v_{j,c(n)}\}$ (mod 1), with $c(n)$ the 1-based position of the lowest zero bit of $n$
- $x_{n+1,j}=x_{n,j}\oplus v_{j,c(n)}$, with $c(n)$ the 1-based position of the lowest set bit of $n$
- $x_{n+1,j}=x_{n,j}\oplus v_{j,c(n)}$, with $c(n)$ the 1-based position of the lowest zero bit of $n$
<!-- YW5zOjM= -->
> Going from $n$ to $n+1$ flips the trailing ones of $n$ and its lowest zero bit, so $n\oplus(n+1)=2^{c}-1$ with $c=c(n)$; by $\mathbb F_2$-linearity $g(n)\oplus g(n+1)=g(2^c-1)=2^{c-1}$, a single bit at position $c$, and one XOR with $v_{j,c(n)}$ updates the point. "Lowest set bit of $n$" is the common slip: for $n=1$ the lowest zero bit is at position 2, and indeed $g(1)=1$, $g(2)=3$ differ in position 2, while the lowest set bit of 1 is at position 1. Addition mod 1 is the lattice/shift operation, not the digital one.
> Ref: deck class-09, frames "Theorem: the Gray-code recursion" and "Proof of (a) and (b)"; rules/09_quasi-monte-carlo.md, Key concepts (Sobol (base-2 digital net)); Glasserman (GL) Ch. 5 (5.2 Low-Discrepancy Sequences); Lemieux, Ch. 5 (5.4.1 Sobol' sequence)
> Similar: rules/09_quasi-monte-carlo.md, Self-check question 3

Q: Plain-MC payoff variance is $\hat\sigma_f^2$; an RQMC run uses $R$ replicates of $N$ points with replicate-mean sample variance $s_R^2$. At equal total cost $n=NR$, which is the variance-reduction factor of RQMC over plain MC?
- $\text{VRF}=\hat\sigma_f^2/(R\,s_R^2)$
- $\text{VRF}=\hat\sigma_f^2/s_R^2$
- $\text{VRF}=\hat\sigma_f^2/(N\,s_R^2)$
- $\text{VRF}=N\hat\sigma_f^2/s_R^2$
<!-- YW5zOjI= -->
> Plain MC with $NR$ draws has variance $\hat\sigma_f^2/(NR)$; the RQMC mean has variance $s_R^2/R$. Their ratio is $\hat\sigma_f^2/(N s_R^2)$, so $R$ cancels. Dividing by $R$ instead of $N$ compares at the wrong budget; omitting $N$ compares a single replicate against one MC draw. The work-normalised VRF further multiplies by the ratio of MC to RQMC time per path.
> Ref: deck class-09, frame "Choosing $N$ and $R$; the variance-reduction factor"; rules/09_quasi-monte-carlo.md, Key concepts (RQMC error bars); Glasserman (GL) Ch. 5 (5.4 Randomized QMC)
> Similar: rules/09_quasi-monte-carlo.md, Self-check question 5

## paths

Q: For a standard Brownian motion $W$ and times $s<t<u$, the Brownian-bridge construction draws $W(t)$ given $W(s)$ and $W(u)$ from $N(\mu_t,v_t)$. Which mean and variance are correct?
- $\mu_t=\frac{(t-s)W(s)+(u-t)W(u)}{u-s}$ and $v_t=\frac{(t-s)(u-t)}{u-s}$
- $\mu_t=\frac{(u-t)W(s)+(t-s)W(u)}{u-s}$ and $v_t=t-s$
- $\mu_t=\frac{(u-t)W(s)+(t-s)W(u)}{u-s}$ and $v_t=\frac{(t-s)(u-t)}{u}$
- $\mu_t=\frac{(u-t)W(s)+(t-s)W(u)}{u-s}$ and $v_t=\frac{(t-s)(u-t)}{u-s}$
<!-- YW5zOjM= -->
> The conditional mean interpolates linearly, so $W(s)$ gets weight $(u-t)/(u-s)$ (large when $t$ is near $s$); swapping the weights puts the endpoint values on the wrong side. The conditional variance comes from Gaussian regression of $X=W(t)-W(s)$ on $Y=W(u)-W(s)$: $(t-s)-(t-s)^2/(u-s)=(t-s)(u-t)/(u-s)$, zero at both ends and $\frac{u-s}4$ at the midpoint. $v_t=t-s$ is the unconditional increment variance and ignores the information in $W(u)$.
> Ref: deck class-09, frames "Theorem: the Brownian-bridge conditional law" and "Proof: Gaussian conditioning"; rules/09_quasi-monte-carlo.md, Key concepts (Path construction); Glasserman (GL) Ch. 3 (3.1 Brownian Motion); Lemieux, Ch. 6 (6.3.2 Brownian bridge and related techniques)

Q: For the PCA construction of Brownian motion on $[0,T]$ (covariance $C(s,t)=\min(s,t)$), in the continuous limit, what share of the total path variance does the first factor carry, and from which eigenvalue and trace?
- $\lambda_1/\sum_k\lambda_k=4/\pi^2$, from $\lambda_1=2T^2/\pi^2$ and $\sum_k\lambda_k=T^2/2$
- $\lambda_1/\sum_k\lambda_k=4/\pi^2$, from $\lambda_1=4T^2/\pi^2$ and $\sum_k\lambda_k=T^2$
- $\lambda_1/\sum_k\lambda_k=8/\pi^2$, from $\lambda_1=4T^2/\pi^2$ and $\sum_k\lambda_k=T^2/2$
- $\lambda_1/\sum_k\lambda_k=6/\pi^2$, from $\lambda_1=T^2/\pi^2$ and $\sum_k\lambda_k=T^2/6$
<!-- YW5zOjI= -->
> The eigenvalues are $\lambda_k=T^2/((k-\frac12)^2\pi^2)$, so $\lambda_1=4T^2/\pi^2$, and the trace is $\int_0^TC(t,t)\,dt=\int_0^Tt\,dt=T^2/2$; the ratio is $8/\pi^2\approx0.81$, the limit of the discrete share $\lambda_1/\operatorname{tr}C$ with $\lambda_1=\Delta t/(4\sin^2\frac{\pi}{2(2d+1)})$. The $6/\pi^2$ option uses $k$ instead of $k-\frac12$ (and the matching sum $\sum1/k^2=\pi^2/6$); the $T^2$ trace forgets that the variance of $W_t$ is $t$, not $T$.
> Ref: deck class-09, frames "Theorem: spectrum of the discrete Brownian covariance", "Proof (3/3): eigenvalues and the 81% share" and "The first PCA modes (continuous limit)"; rules/09_quasi-monte-carlo.md, Key concepts (Path construction); Glasserman (GL) Ch. 3 (3.1 Brownian Motion)

Q: For $f$ on $[0,1)^d$ with mean $I$, draw $u,z$ independent $U[0,1)^d$ and define $\underline\tau^2_{1:s}=\operatorname{Var}\big(\mathbb E[f\mid u_{1:s}]\big)$, the variance explained by the first $s$ coordinates. Which pick–freeze identity estimates it?
- $\underline\tau^2_{1:s}=\mathbb E[f(u)f(w)]-I^2$ with $w=(z_{1:s},u_{s+1:d})$
- $\underline\tau^2_{1:s}=\mathbb E[f(u)f(w)]-I^2$ with $w=(u_{1:s},z_{s+1:d})$
- $\underline\tau^2_{1:s}=\mathbb E[f(u)^2]-\mathbb E[f(u)f(w)]$ with $w=(u_{1:s},z_{s+1:d})$
- $\underline\tau^2_{1:s}=\mathbb E\big[(f(u)-f(w))^2\big]$ with $w=(u_{1:s},z_{s+1:d})$
<!-- YW5zOjE= -->
> Freezing the first $s$ coordinates and redrawing the rest makes $f(u)$ and $f(w)$ independent given $u_{1:s}$, so $\mathbb E[f(u)f(w)]=\mathbb E\big[\mathbb E[f\mid u_{1:s}]^2\big]$; subtracting $I^2$ gives the variance of the conditional mean, which by ANOVA equals $\sum_{v\subseteq\{1,\dots,s\}}\sigma_v^2$. The option with $\mathbb E[f^2]-\mathbb E[f(u)f(w)]$ is the complement $\mathbb E[\operatorname{Var}(f\mid u_{1:s})]$, the variance *not* explained. Freezing the last coordinates measures the wrong set. The truncation dimension is the smallest $s$ with $\underline\tau^2_{1:s}\ge p\,\sigma^2$.
> Ref: deck class-09, frame "Estimating truncation shares: pick–freeze"; rules/09_quasi-monte-carlo.md, Key concepts (Effective dimension (ANOVA)); Lemieux, Ch. 6 (6.3.1 Effective dimension)
> Similar: rules/09_quasi-monte-carlo.md, Self-check question 6
