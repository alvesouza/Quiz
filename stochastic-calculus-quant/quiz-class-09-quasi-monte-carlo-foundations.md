---
quiz: "Class 09 — Quasi-Monte Carlo: foundations"
tags:
  foundations: "Foundations: problem, conditions, result"
  formal-setup: "Formal setup: integral, point set, path map"
  conditions: "Solution conditions: net balance, unbiasedness, replication"
  assumptions: "Assumptions and what they buy"
  formal-results: "Formal results: theorems with hypotheses"
  empirics: "Estimation and empirical tests"
---

## foundations

Q: A price is written as $I=\int_{[0,1)^d}f(u)\,du$, with $d$ the number of uniforms per path, and estimated by $\hat I_N=\frac1N\sum_{i=1}^N f(\tilde x_i)$, where $\tilde x_1,\dots,\tilde x_N$ is a randomised low-discrepancy point set. Which condition, and which result built on it, justify reporting $\hat I_N$ as unbiased with a confidence interval?
- The points are deterministic and Koksma–Hlawka bounds the error by $V_{HK}(f)D_N^*$, so that product is the half-width of the reported interval
- Each $\tilde x_i$ is marginally $U[0,1)^d$, so $\mathbb E[\hat I_N]=I$; $R$ independent randomisations give i.i.d. replicates and a $t_{R-1}$ interval
- The $N$ randomised points are mutually independent $U[0,1)^d$ draws, so $\hat I_N\pm1.96\,s/\sqrt N$ with $s$ the s.d. of the $f(\tilde x_i)$ is valid
- Each $\tilde x_i$ keeps the net property, so $D_N^*=O((\log N)^d/N)$ and a central limit theorem applies across the $N$ points of one replicate
<!-- YW5zOjE= -->
> The randomisation condition is that every point is marginally uniform: linearity then gives $\mathbb E[\hat I_N]=I$. The points inside a replicate stay dependent (that is the whole point of low discrepancy), so the variance must come from $R$ independent replicates, which are i.i.d. and support $\bar I\pm t_{R-1,0.975}s_R/\sqrt R$. Without marginal uniformity the estimator is biased; without independent replicates there is no valid standard error. Koksma–Hlawka is a deterministic worst-case bound, not an interval.
> Ref: deck class-09, frames "Randomised QMC: what we need" and "Proposition: RQMC confidence interval"; rules/09_quasi-monte-carlo.md, Key concepts (Randomised QMC (GL 5.4); RQMC error bars); Glasserman (GL) Ch. 5 (5.4 Randomized QMC); Lemieux, Ch. 6 (6.2 Randomized quasi-Monte Carlo)

Q: An arithmetic Asian call is mapped to the cube as $u\mapsto f(A\Phi^{-1}(u))$, with $\Phi^{-1}$ the inverse standard normal CDF applied coordinatewise and $A$ a factor of the Brownian covariance. With $V_{HK}(f)$ the Hardy–Krause variation, $D_N^*(P_N)$ the star discrepancy of the point set $P_N$ and $\hat I_N$ the QMC average, what does the Koksma–Hlawka inequality $|\hat I_N-I|\le V_{HK}(f)D_N^*(P_N)$ deliver for this payoff?
- It holds only for randomised point sets, and then gives the RMSE of $\hat I_N$ up to a constant that does not depend on the dimension $d$
- It holds for any point set whenever $f$ is square-integrable, so it bounds the error by $D_N^*$ times the variance of the payoff $f$
- It holds for any point set when $V_{HK}(f)<\infty$, but the off-axis kink and the unbounded $\Phi^{-1}$ make $V_{HK}(f)$ infinite here
- It holds for any point set when $V_{HK}(f)<\infty$, and here $V_{HK}(f)$ is finite, so $V_{HK}(f)D_N^*$ is the error bar to report
<!-- YW5zOjI= -->
> The hypothesis of the theorem is bounded Hardy–Krause variation; the conclusion then holds for every point set, deterministic or not. Finance integrands violate the hypothesis: the kink $(x-K)^+$ is not aligned with the axes and $\Phi^{-1}$ is unbounded at $0$ and $1$, so $V_{HK}=\infty$ and the bound is vacuous. Even when finite, neither factor is computable in high $d$, which is why error bars come from randomisation, not from the bound. Square-integrability is the plain-MC hypothesis, not the Koksma–Hlawka one.
> Ref: deck class-09, frames "Why Koksma–Hlawka is not an error bar" and "Worked example 3 (L09 Q2(c)): a digital has infinite variation"; rules/09_quasi-monte-carlo.md, Key concepts (Koksma–Hlawka inequality); Glasserman (GL) Ch. 5 (5.1 General Principles)

## formal-setup

Q: For a point set $P_N=\{x_1,\dots,x_N\}\subset[0,1)^d$ and $u\in[0,1]^d$, let $A(u;P_N)$ be the number of points in the anchored box $[0,u)=\prod_{j=1}^d[0,u_j)$. Which expression is the star discrepancy $D_N^*(P_N)$?
- $\sup_{u\in[0,1]^d}\bigl|A(u;P_N)/N-\prod_{j=1}^d u_j\bigr|$
- $\sup_{u\in[0,1]^d}\bigl|A(u;P_N)-\prod_{j=1}^d u_j\bigr|$
- $\sup_{u\in[0,1]^d}\bigl|A(u;P_N)/N-\sum_{j=1}^d u_j\bigr|$
- $\inf_{u\in[0,1]^d}\bigl|A(u;P_N)/N-\prod_{j=1}^d u_j\bigr|$
<!-- YW5zOjA= -->
> Star discrepancy compares the fraction of points in every box anchored at the origin with that box's volume $\prod_ju_j$, and takes the worst case. Dropping the $1/N$ compares a count with a volume; a sum of side lengths is not a volume; an infimum measures the best box, which is zero for any set and says nothing about uniformity.
> Ref: deck class-09, frame "Definition: star discrepancy"; rules/09_quasi-monte-carlo.md, Key concepts (Star discrepancy); Glasserman (GL) Ch. 5 (5.1 General Principles); Lemieux, Ch. 5 (5.6.1 Discrepancy and related measures)

Q: Monitoring dates are $t_1<\dots<t_d$; a uniform point $u\in[0,1)^d$ is mapped to $Z_j=\Phi^{-1}(u_j)$, with $\Phi^{-1}$ the inverse standard normal CDF, and then to $W=AZ$ for a $d\times d$ matrix $A$. What must $A$ satisfy for $W$ to have the law of $(W(t_1),\dots,W(t_d))$, and what differs across admissible choices of $A$?
- $A^\top A=C$ with $C_{ij}=t_it_j$; the law of $W$ changes with $A$ while the integrand on the cube stays the same
- $AA^\top=C$ with $C_{ij}=\min(t_i,t_j)$; both the law of $W$ and the plain-MC variance change with the choice of $A$
- $A$ lower triangular with $AA^\top=C$, $C_{ij}=\min(t_i,t_j)$; any non-triangular factor changes the law of $W$
- $AA^\top=C$ with $C_{ij}=\min(t_i,t_j)$; the law of $W$ is fixed, but the map $u\mapsto f(A\Phi^{-1}(u))$ changes
<!-- YW5zOjM= -->
> Brownian motion at the dates has covariance $\min(t_i,t_j)$, and $W=AZ$ with $Z\sim N(0,I_d)$ has covariance $AA^\top$, so any factor of $C$ works: Cholesky (incremental), bridge or PCA. The law of the path, hence the plain-MC estimator's distribution, is identical; what changes is the function on the cube, i.e. which coordinates carry the variance, and that is what QMC is sensitive to. Triangularity is one choice, not a requirement.
> Ref: deck class-09, frame "From uniforms to Brownian paths"; rules/09_quasi-monte-carlo.md, Key concepts (Path construction); Glasserman (GL) Ch. 3 (3.1 Brownian Motion), Ch. 5 (5.5 The Finance Setting)

## conditions

Q: A base-2 Sobol' sequence has the $(t,m,d)$-net property: every elementary box of volume $2^{t-m}$ holds exactly $2^t$ of the first $2^m$ points. Which condition on the sample size $N$ and the starting point must hold for this balance to be exploited?
- Take $N=2^m$ points from the start of the sequence, with no burn-in skip; otherwise elementary boxes lose their balance
- Take any $N\ge2^m$ points, since the balance of the first $2^m$ points is inherited by every longer prefix of the sequence
- Take $N=2^m$ points after skipping a burn-in of $2^t$ points, so that the initial point $x_0=0$ is removed from the set
- Take $N$ prime, so that the radical inverse in base $N$ permutes the elementary boxes of volume $2^{t-m}$ among themselves
<!-- YW5zOjA= -->
> The net property is a statement about the first $2^m$ points, so $N$ must be a power of two counted from the start. A non-power-of-two prefix leaves some elementary boxes over- or under-filled, and a burn-in skip shifts the window off the net (it also destroys the property for scrambled Sobol'). The $x_0=0$ problem with $\Phi^{-1}$ is handled by scrambling, not by skipping. Prime bases belong to Halton, not to Sobol'.
> Ref: deck class-09, frames "Digital nets: elementary intervals and $(t,m,s)$-nets" and "Pitfalls (1/3): the point set"; rules/09_quasi-monte-carlo.md, Key concepts (Sobol (base-2 digital net)); Common pitfalls; Glasserman (GL) Ch. 5 (5.2 Low-Discrepancy Sequences)

Q: Let $x_1,\dots,x_N\in[0,1)^d$ be any fixed point set, $\Delta\sim U[0,1)^d$ and $\{\cdot\}$ the componentwise fractional part. For the randomly shifted (Cranley–Patterson) estimator $\hat I(\Delta)=\frac1N\sum_{i=1}^N f(\{x_i+\Delta\})$ of $I=\int_{[0,1)^d}f(u)\,du$, which condition delivers $\mathbb E\,\hat I(\Delta)=I$, and what does it require of the point set?
- The shifted points are mutually independent because $\Delta$ is redrawn for each $i$; this holds for any point set, and low discrepancy only reduces the bias
- Each $\{x_i+\Delta\}$ is $U[0,1)^d$ since a shift mod 1 is a measure-preserving rotation; this holds for any point set, and low discrepancy only cuts the variance
- Each $\{x_i+\Delta\}$ is $U[0,1)^d$ only when the point set is a rank-1 lattice, because the shift must then map the lattice onto itself modulo 1 in every coordinate
- The shifted set keeps $D_N^*=O((\log N)^d/N)$, so Koksma–Hlawka forces the bias to zero; this needs a low-discrepancy set and $V_{HK}(f)<\infty$
<!-- YW5zOjE= -->
> One $\Delta$ is shared by all $N$ points. In each coordinate $\delta\mapsto\{x+\delta\}$ is a rotation of the circle $[0,1)$, which preserves Lebesgue measure, so $P(\{x+\Delta\}<a)=a$ and every shifted point is uniform whatever $x$ is; linearity then gives $\mathbb E\,\hat I(\Delta)=I$. Unbiasedness thus needs only marginal uniformity; the low discrepancy of the set is what keeps the variance small (for $x_i=i/N$ and $f(u)=u$ in 1-D the variance is $\frac1{12N^2}$ against $\frac1{12N}$ for MC). The points are not independent, lattices are not required, and Koksma–Hlawka is a deterministic bound that says nothing about expectations.
> Ref: deck class-09, frames "Proposition: random shifts are unbiased" and "Worked example 6 (L09 Q5(b)): variance of a shifted lattice"; rules/09_quasi-monte-carlo.md, Key concepts (Randomised QMC (GL 5.4)); Glasserman (GL) Ch. 5 (5.4 Randomized QMC); Lemieux, Ch. 6 (6.2.1 Random shift (or rotation sampling))

## assumptions

Q: An arithmetic Asian option on $d$ dates is priced both by plain MC and by scrambled Sobol' (RQMC), with $Z_1$ the normal fed by the first coordinate. What does switching the path construction from incremental (Cholesky) to Brownian bridge buy, and under which method?
- It lowers the plain-MC variance by putting $W(T)$ in the first coordinate; under RQMC it changes nothing, since the path law is unchanged
- It lowers the plain-MC and RQMC variances by the same factor, because the bridge conditional variance is below the step $\Delta t$
- It lowers the nominal dimension $d$ of the integrand on the cube, which shrinks the $(\log N)^d$ factor in the Koksma–Hlawka rate
- Nothing under plain MC, since the path law is unchanged; under RQMC it lowers the truncation dimension by setting $W(T)=\sqrt T Z_1$
<!-- YW5zOjM= -->
> Plain MC sees only the law of the path, which every factor of the covariance preserves, so its variance is unchanged. RQMC treats coordinates unequally (the first are the best distributed); the bridge loads the terminal value, the coarse feature, on the first coordinate and so lowers the truncation dimension $d_T$. The nominal dimension stays $d$; the assumption that buys the QMC gain is low effective dimension, not fewer coordinates.
> Ref: deck class-09, frames "From uniforms to Brownian paths" and "Definition: truncation and superposition dimension"; rules/09_quasi-monte-carlo.md, Key concepts (Path construction; Effective dimension (ANOVA)); Glasserman (GL) Ch. 5 (5.5 The Finance Setting)

Q: The QMC rate $O((\log N)^d/N)$ is quoted for integrands on $[0,1)^d$ with $N$ points. Which assumption behind that rate fails for a digital or barrier payoff, and what remedy does the course give?
- Independence of the points fails ($D_N^*$ is not random); the remedy is to use at least $R=10$ independent Owen scramblings
- Low effective dimension fails ($d_T=d$ for any indicator payoff); the remedy is to switch from incremental to a PCA path construction
- Bounded Hardy–Krause variation fails ($V_{HK}=\infty$ for off-axis indicators); the remedy is smoothing by conditional expectation
- Square-integrability fails ($\operatorname{Var}f=\infty$ for indicators); the remedy is to replace Sobol' by Halton in prime bases
<!-- YW5zOjI= -->
> The rate comes from Koksma–Hlawka, whose hypothesis is $V_{HK}(f)<\infty$. An indicator of a set whose boundary is not aligned with the axes has infinite variation, so the rate is lost and the observed slope is shallower. Conditioning (a conditional expectation that integrates out the jump) restores smoothness. Indicators are bounded, hence square-integrable; replicates fix error bars, not the rate; PCA may help $d_T$ but does not remove the discontinuity.
> Ref: deck class-09, frames "Worked example 3 (L09 Q2(c)): a digital has infinite variation" and "Pitfalls (3/3): the mapping to the cube"; rules/09_quasi-monte-carlo.md, Key concepts (Koksma–Hlawka inequality); Common pitfalls; Glasserman (GL) Ch. 5 (5.5 The Finance Setting)

## formal-results

Q: Owen (nested uniform) scrambling is applied to a base-2 $(t,m,d)$-net of $N$ points, and $\hat I_N$ is the resulting average of $f$. Which statement of Owen's (1997) variance result is correct, with its hypotheses?
- For every square-integrable $f$, $\operatorname{Var}(\hat I_N)=O(N^{-3}(\log N)^{d-1})$, so the RMSE is near $N^{-3/2}$ in all cases
- For every square-integrable $f$, $\operatorname{Var}(\hat I_N)=o(1/N)$; for smooth $f$, it is $O(N^{-3}(\log N)^{d-1})$
- For every $f$ of bounded variation, $\operatorname{Var}(\hat I_N)=O(1/N)$, the plain-MC rate, and nothing better holds for smooth $f$
- For smooth $f$, $\operatorname{Var}(\hat I_N)=O(N^{-2}(\log N)^{2d})$, the square of the Koksma–Hlawka rate, for any scrambling
<!-- YW5zOjE= -->
> The result has two tiers with different hypotheses: square-integrability alone gives variance $o(1/N)$, never worse than plain MC asymptotically; smoothness buys $O(N^{-3}(\log N)^{d-1})$, an RMSE near $N^{-3/2}$ that is asymptotic and dimension-dependent. Extending the fast rate to every square-integrable $f$ drops the smoothness hypothesis; squaring the Koksma–Hlawka rate ignores the extra cancellation that scrambling creates.
> Ref: deck class-09, frame "Theorem: variance of scrambled nets"; rules/09_quasi-monte-carlo.md, Key concepts (Randomised QMC (GL 5.4)); Glasserman (GL) Ch. 5 (5.4 Randomized QMC); Lemieux, Ch. 6 (6.2.3 Scrambling and permutations)

Q: For $N$ points in $[0,1)^d$ with $d\ge2$, let $D_N^*$ be the star discrepancy and $c_d>0$ a constant depending only on $d$. Which pair of statements is correct?
- Low-discrepancy sequences reach $D_N^*=O(1/N)$ with no log factor, and i.i.d. uniforms have $D_N^*$ of exact order $1/\sqrt N$
- Low-discrepancy means $D_N^*=O((\log N)^d/\sqrt N)$, and every $N$-point set has $D_N^*\ge c_d/N$ with no log factor
- Low-discrepancy means $D_N^*=O((\log N)^d/N)$, and i.i.d. uniforms reach that same order almost surely
- Low-discrepancy means $D_N^*=O((\log N)^d/N)$, and every $N$-point set has $D_N^*\ge c_d(\log N)^{(d-1)/2}/N$
<!-- YW5zOjM= -->
> The definition of a low-discrepancy sequence is $D_N^*=O((\log N)^d/N)$, and Roth's lower bound says no $N$-point set can do better than $c_d(\log N)^{(d-1)/2}/N$, so $1/N$ up to logs is optimal. I.i.d. uniforms only reach order $\sqrt{\log\log N/N}$ (law of the iterated logarithm), far slower; a pure $O(1/N)$ is ruled out by Roth for $d\ge2$.
> Ref: deck class-09, frame "Definition: low-discrepancy sequence; known rates"; rules/09_quasi-monte-carlo.md, Key concepts (Star discrepancy); Glasserman (GL) Ch. 5 (5.1 General Principles, 5.2 Low-Discrepancy Sequences)

## empirics

Q: MC and RQMC are compared by fitting the slope $\beta$ of $\log(\text{RMSE})$ against $\log N$ for an Asian payoff. Which protocol is correct, with the benchmark slope it should reproduce?
- Fit $\beta$ on the RMSE across $R$ independent scramblings at each $N=2^m$; plain MC should give $\beta\approx-1/2$
- Fit $\beta$ on the absolute error of one unscrambled Sobol' run at each $N$; plain MC should give $\beta\approx-1$
- Fit $\beta$ on $s/\sqrt N$ from the $f(x_i)$ of one scrambled run at each $N$; RQMC should give $\beta\approx-1/2$
- Fit $\beta$ on the RMSE across $R$ scramblings at every integer $N$; RQMC should give $\beta\approx-3/2$ for any payoff
<!-- YW5zOjA= -->
> A single deterministic sequence gives an oscillating error, so slopes are fitted on the RQMC RMSE over independent replicates, at powers of two where the net balance holds. Plain MC must show $-1/2$ (the CLT rate), which is the sanity benchmark; RQMC with bridge or PCA is typically steeper and is reported as fitted, not assumed. The within-run $s/\sqrt N$ is meaningless because the points are dependent; $-3/2$ is an asymptotic rate for smooth integrands only.
> Ref: deck class-09, frames "How to measure a QMC gain" and "Threats to a valid comparison"; rules/09_quasi-monte-carlo.md, Common pitfalls; Learning goals; Glasserman (GL) Ch. 5 (5.5 The Finance Setting)

Q: To explain an RQMC gain, the truncation dimension $d_T$ of $f$ is estimated. Let $u,z$ be independent uniform on $[0,1)^d$, $w=(u_{1:s},z_{s+1:d})$, $I=\int f$, $\sigma^2=\operatorname{Var}f(u)$ and $p$ a threshold close to one. Which estimator and definition are correct?
- $\operatorname{Var}(\mathbb E[f\mid u_{1:s}])=\mathbb E[f(u)f(z)]-I^2$; $d_T$ is the smallest $s$ whose share of $\sigma^2$ reaches $p$
- $\operatorname{Var}(\mathbb E[f\mid u_{1:s}])=\mathbb E[f(u)f(w)]-I^2$; $d_T$ is the smallest order $s$ of interactions reaching $p\sigma^2$
- $\operatorname{Var}(\mathbb E[f\mid u_{1:s}])=\mathbb E[f(u)f(w)]-I^2$; $d_T$ is the smallest $s$ whose share of $\sigma^2$ reaches $p$
- $\operatorname{Var}(\mathbb E[f\mid u_{1:s}])=\mathbb E[f(u)^2]-I^2$; $d_T$ is the smallest $s$ whose share of $\sigma^2$ reaches $p$
<!-- YW5zOjI= -->
> Pick–freeze keeps the first $s$ coordinates and redraws the rest, so $\mathbb E[f(u)f(w)]=\mathbb E[(\mathbb E[f\mid u_{1:s}])^2]$ and subtracting $I^2$ gives the variance explained by the leading block. With fully independent $z$ the product has mean $I^2$ (the estimate is zero); with $f(u)^2$ it is the total variance. The truncation dimension is defined by the leading-coordinate share; a bound on interaction order defines the superposition dimension instead.
> Ref: deck class-09, frame "Estimating truncation shares: pick–freeze"; rules/09_quasi-monte-carlo.md, Key concepts (Effective dimension (ANOVA)); Glasserman (GL) Ch. 5 (5.5 The Finance Setting); Lemieux, Ch. 6 (6.3.1 Effective dimension)
