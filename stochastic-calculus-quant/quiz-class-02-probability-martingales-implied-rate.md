---
quiz: "Class 02 — Probability, Martingales and the Implied Rate: derivations"
tags:
  foundations: "Foundations: optional sampling and the independence lemma"
  cond-exp: "Conditional expectation and martingales"
  measure: "Change of measure and state prices"
  parity: "Put–call parity, boxes and implied rates"
---

## foundations

Q: Let $(M_n)$ be a martingale for the filtration $(\mathcal F_n)$ and $\tau$ a stopping time, $\{\tau=n\}\in\mathcal F_n$. Which statement of optional sampling is correct and complete?
- $\mathbb E[M_\tau]=M_0$ for every stopping time with $\tau<\infty$ a.s., since $M_{n\wedge\tau}\to M_\tau$ and the stopped process is a martingale
- $M_{n\wedge\tau}$ is a martingale only when $\tau\le N$ for a constant $N$, since otherwise $\mathbb 1_{\{\tau>n\}}$ is not $\mathcal F_n$-measurable
- $M_{n\wedge\tau}$ is a martingale for any random time $\tau$ valued in $\mathbb N$, since $\mathbb 1_{\{\tau>n\}}$ is independent of $M_{n+1}-M_n$
- $M_{n\wedge\tau}$ is a martingale, so $\mathbb E[M_{n\wedge\tau}]=M_0$ for each $n$; $\mathbb E[M_\tau]=M_0$ needs bounded or dominated limits
<!-- YW5zOjM= -->
> $M_{(n+1)\wedge\tau}-M_{n\wedge\tau}=\mathbb 1_{\{\tau>n\}}(M_{n+1}-M_n)$ is a martingale transform because $\mathbb 1_{\{\tau>n\}}=1-\mathbb 1_{\{\tau\le n\}}$ is $\mathcal F_n$-measurable for every stopping time, bounded or not. Passing to $\mathbb E[M_\tau]$ can fail: for the symmetric walk and $\tau_1$ the first hit of 1, $\tau_1<\infty$ a.s. but $\mathbb E[M_{\tau_1}]=1\ne0=M_0$. Independence is not the point (and not true in general); arbitrary random times allow peeking.
> Ref: deck class-02, frames "Stopping times and optional sampling" and "Pitfall 3: ``constant mean'' and ``stop when ahead''"; rules/02_probability-martingales-implied-rate.md, Key concepts (Martingales); Shreve I (S-I) Ch. 4, Theorem 4.3.2

Q: Let $X$ be $\mathcal G$-measurable, $Y$ independent of $\mathcal G$, and $g(x)=\mathbb E f(x,Y)$ finite. In a binomial tree $S_{n+1}=S_nR_{n+1}$ with $R_{n+1}\in\{u,d\}$ independent of $\mathcal F_n$ under $\tilde{\mathbb P}$ (probabilities $\tilde p,\tilde q$), which statement is correct?
- $\mathbb E[f(X,Y)\mid\mathcal G]=\mathbb E[g(X)]$, so $\tilde{\mathbb E}_n[f(S_{n+1})]=\tilde p f(uS_0)+\tilde q f(dS_0)$, known at time $0$
- $\mathbb E[f(X,Y)\mid\mathcal G]=f(X,\mathbb EY)$, so $\tilde{\mathbb E}_n[f(S_{n+1})]=f\bigl(S_n(\tilde pu+\tilde qd)\bigr)$, a function of $S_n$
- $\mathbb E[f(X,Y)\mid\mathcal G]=\mathbb E[f(X,Y)]$, so $\tilde{\mathbb E}_n[f(S_{n+1})]=\tilde{\mathbb E}[f(S_{n+1})]$, a constant
- $\mathbb E[f(X,Y)\mid\mathcal G]=g(X)$, so $\tilde{\mathbb E}_n[f(S_{n+1})]=\tilde p f(uS_n)+\tilde q f(dS_n)$, a function of $S_n$
<!-- YW5zOjM= -->
> Freeze what is known ($X\to x$), integrate out what is independent, then put $X$ back: that is the independence lemma, and it is why a path-independent price is a function $v_n(S_n)$ of the current state (the Markov property). Plugging $\mathbb EY$ into $f$ is Jensen's mistake for nonlinear $f$; averaging $X$ out as well throws away the information in $\mathcal G$.
> Ref: deck class-02, frame "The independence lemma: how Markov computations are done"; rules/02_probability-martingales-implied-rate.md, Key concepts (Conditional expectation); Shreve II (S-II) Ch. 2, Lemma 2.3.4

## cond-exp

Q: Let $X$ be $\mathcal G$-measurable and $Y$ be independent of $\mathcal G$, both square-integrable. What is $\mathbb E[XY+Y^2\mid\mathcal G]$?
- $\mathbb EX\,\mathbb EY+\mathbb E[Y^2]$
- $X\,\mathbb EY+(\mathbb EY)^2$
- $X\,\mathbb EY+\mathbb E[Y^2]$
- $XY+\mathbb E[Y^2]$
<!-- YW5zOjI= -->
> Taking out what is known gives $\mathbb E[XY\mid\mathcal G]=X\,\mathbb E[Y\mid\mathcal G]$, and independence turns $\mathbb E[Y\mid\mathcal G]$ into $\mathbb EY$ and $\mathbb E[Y^2\mid\mathcal G]$ into $\mathbb E[Y^2]$. Replacing $X$ by $\mathbb EX$ treats the conditional expectation as a number rather than a $\mathcal G$-measurable random variable; $(\mathbb EY)^2$ confuses $\mathbb E[Y^2]$ with the squared mean.
> Ref: deck class-02, frame "Theorem 2: the properties of conditional expectation"; rules/02_probability-martingales-implied-rate.md, Key concepts (Conditional expectation); Shreve II (S-II) Ch. 2

Q: Let $M_n=\sum_{k\le n}X_k$ be a symmetric random walk with i.i.d. steps $X_k=\pm1$ (probability $\tfrac12$ each) and natural filtration $\mathcal F_n$. Computing $\mathbb E[M_{n+1}^2\mid\mathcal F_n]$ shows which process is a martingale?
- $M_n^2-n$
- $M_n^2-n^2$
- $M_n^2+n$
- $M_n^3-n$
<!-- YW5zOjA= -->
> $\mathbb E[(M_n+X_{n+1})^2\mid\mathcal F_n]=M_n^2+2M_n\mathbb EX_{n+1}+\mathbb EX_{n+1}^2=M_n^2+1$, so $M_n^2$ gains exactly 1 per step and $M_n^2-n$ is a martingale. $M_n^2-n^2$ would need a compensator growing by $2n+1$ per step, which is wrong.
> Ref: deck class-02, frame "Examples: the symmetric random walk family (List L02 Q6 = S-I Exercise 2.4)"; rules/02_probability-martingales-implied-rate.md, Key concepts (Martingales); Shreve I (S-I) Ch. 5

## measure

Q: Let $Z\ge0$ with $\mathbb EZ=1$ define $\tilde{\mathbb P}(A)=\mathbb E[Z\mathbb 1_A]$, and let $Z_t=\mathbb E[Z\mid\mathcal F_t]$. For $s\le t$ and an $\mathcal F_t$-measurable $Y$, which formula gives $\tilde{\mathbb E}[Y\mid\mathcal F_s]$?
- $Z_s\,\mathbb E[YZ_t\mid\mathcal F_s]$
- $\frac{1}{Z_s}\,\mathbb E[YZ_t\mid\mathcal F_s]$
- $\mathbb E[YZ_t\mid\mathcal F_s]$
- $\frac{1}{Z_t}\,\mathbb E[YZ_s\mid\mathcal F_s]$
<!-- YW5zOjE= -->
> Check partial averaging: for $A\in\mathcal F_s$, $\tilde{\mathbb E}[\mathbb 1_AY]=\mathbb E[\mathbb 1_AYZ_t]$, and the candidate $\frac{1}{Z_s}\mathbb E[YZ_t\mid\mathcal F_s]$ integrates under $\tilde{\mathbb P}$ to the same value because its $\tilde{\mathbb P}$-weight on $\mathcal F_s$ is $Z_s$. Omitting $1/Z_s$ forgets to renormalise by the density already revealed at time $s$.
> Ref: deck class-02, frame "Lemma: conditional change of measure"; rules/02_probability-martingales-implied-rate.md, Key concepts (Change of measure); Shreve II (S-II) 1.6

Q: In an $N$-period binomial model with rate $r$, let $Z(\omega)=\tilde{\mathbb P}(\omega)/\mathbb P(\omega)$. Which state-price density $\zeta$ prices every claim $V_N$ by $V_0=\mathbb E[\zeta V_N]$ under the real-world $\mathbb P$?
- $\zeta=Z/(1+r)^N$
- $\zeta=Z\,(1+r)^N$
- $\zeta=1/[Z\,(1+r)^N]$
- $\zeta=\tilde{\mathbb P}(\omega)/(1+r)^N$
<!-- YW5zOjA= -->
> $V_0=\tilde{\mathbb E}[V_N/(1+r)^N]=\mathbb E[ZV_N/(1+r)^N]$, so $\zeta=Z/(1+r)^N$. The last option is the Arrow–Debreu state price itself, which prices by a plain sum over states, not by an expectation under $\mathbb P$; using it inside $\mathbb E$ multiplies by $\mathbb P(\omega)$ twice.
> Ref: deck class-02, frame "State-price density and Arrow–Debreu prices"; rules/02_probability-martingales-implied-rate.md, Key concepts (State prices); Shreve I (S-I) Ch. 3

Q: In a two-period binomial model with real-world up-probability $p$ ($q=1-p$) and risk-neutral up-probability $\tilde p$ ($\tilde q=1-\tilde p$), $Z_2(\omega)=\tilde{\mathbb P}(\omega)/\mathbb P(\omega)$. What is $Z_1(H)=\mathbb E_1[Z_2](H)$ after a head on the first toss?
- $\tilde p^2/p^2$
- $\tilde q/q$
- $\tilde p/p$
- $\tilde p\tilde q/(pq)$
<!-- YW5zOjI= -->
> $\mathbb E_1[Z_2](H)=p\,\frac{\tilde p^2}{p^2}+q\,\frac{\tilde p\tilde q}{pq}=\frac{\tilde p(\tilde p+\tilde q)}{p}=\frac{\tilde p}{p}$: the density process only reflects the tosses revealed so far. $(\tilde p/p)^2$ is $Z_2(HH)$ and $\tilde p\tilde q/(pq)$ is $Z_2(HT)$, values at the end of particular paths, not their conditional average; $\tilde q/q$ is $Z_1(T)$.
> Ref: deck class-02, frame "Z_n and ζ_n on the two-period tree"; rules/02_probability-martingales-implied-rate.md, Key concepts (Change of measure, State prices); Shreve I (S-I) Ch. 3

## parity

Q: The implied rate is $\hat r_T=-\ln\hat\beta/T$, where $\hat\beta$ is the estimated discount factor with standard error $\mathrm{se}(\hat\beta)$. What does the delta method give for $\mathrm{se}(\hat r_T)$?
- $\mathrm{se}(\hat\beta)\,\hat\beta/T$
- $\mathrm{se}(\hat\beta)/(\hat\beta T)$
- $\mathrm{se}(\hat\beta)/T$
- $\mathrm{se}(\hat\beta)/(\hat\beta^2T)$
<!-- YW5zOjE= -->
> $|d\hat r_T/d\hat\beta|=1/(\hat\beta T)$, so $\mathrm{se}(\hat r_T)\approx\mathrm{se}(\hat\beta)/(\hat\beta T)$. Dividing by $T$ alone ignores the derivative of the logarithm; it is close only when $\hat\beta\approx1$.
> Ref: deck class-02, frame "Standard errors: Var(b̂) and the delta method"; rules/02_probability-martingales-implied-rate.md, Key concepts (Put–call parity, delta method); Hull 9th Global (HU) Ch. 11

Q: A box on strikes $K_1<K_2$ with expiry $T$ is a long call spread plus a long put spread, built from European calls $C(K)$ and puts $P(K)$. Which price $B$ and which continuously compounded box rate are correct?
- $B=[C(K_1)-C(K_2)]-[P(K_1)-P(K_2)]$, $r=-\tfrac1T\ln\tfrac{B}{K_2-K_1}$
- $B=[C(K_1)-C(K_2)]+[P(K_1)-P(K_2)]$, $r=-\tfrac1T\ln\tfrac{B}{K_2-K_1}$
- $B=[C(K_1)-C(K_2)]-[P(K_1)-P(K_2)]$, $r=\tfrac1T\ln\tfrac{B}{K_2-K_1}$
- $B=[C(K_2)-C(K_1)]-[P(K_2)-P(K_1)]$, $r=-\tfrac1T\ln\tfrac{B}{K_2-K_1}$
<!-- YW5zOjA= -->
> The long put spread is $P(K_2)-P(K_1)=-[P(K_1)-P(K_2)]$, and the combined payoff is $K_2-K_1$ in every state, so $B=D(T)(K_2-K_1)$ and $r=-\tfrac1T\ln\frac{B}{K_2-K_1}$. Adding $P(K_1)-P(K_2)$ sells the put spread instead, and the payoff is no longer constant.
> Ref: deck class-02, frame "Box spreads: a synthetic zero-coupon bond"; rules/02_probability-martingales-implied-rate.md, Key concepts (Box spread); Passarelli (PA) Ch. 9

Q: A money-market rate $R$ is quoted simple ACT/360 over a period of $d$ calendar days. To compare it with an option-implied rate, you convert it to a continuously compounded ACT/365 rate. Which expression is correct?
- $\frac{360}{d}\ln\bigl(1+R\,\tfrac{d}{365}\bigr)$
- $\frac{365}{d}\ln\bigl(1+R\,\tfrac{d}{365}\bigr)$
- $\frac{365}{d}\ln\bigl(1+R\,\tfrac{d}{360}\bigr)$
- $\frac{365}{360}\ln\bigl(1+R\,\tfrac{d}{360}\bigr)$
<!-- YW5zOjI= -->
> The growth factor over the period is $1+R\,d/360$ (ACT/360 simple accrual), and a continuous ACT/365 rate $r_c$ must give $e^{r_c\,d/365}$, so $r_c=\frac{365}{d}\ln(1+R\,d/360)$. Swapping 360 and 365 is the classic basis error, worth several bp on its own.
> Ref: deck class-02, frame "Rate conventions: convert before you compare"; rules/02_probability-martingales-implied-rate.md, Key concepts (Box spread: convert all rates to the same basis); NY Fed SOFR reference-rate page
