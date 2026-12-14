---
quiz: "Class 01 — Binomial Model and American Exercise: derivations"
tags:
  foundations: "Foundations: no-arbitrage and the convergence theorem"
  replication: "One-period replication and no-arbitrage"
  trees: "Multi-period trees, CRR validity and tree Greeks"
  american: "American exercise and dividends"
---

## foundations

Q: A one-period binomial model has $0<d<u$ but $1+r\ge u$. Which trade is an arbitrage, and what happens to $\tilde p=\frac{1+r-d}{u-d}$?
- Short one share and lend $S_0$: payoff $S_0(1+r)-S_1\ge0$, and $\tilde p\ge1$
- Borrow $S_0$ and buy one share: payoff $S_1-S_0(1+r)\ge0$, and $\tilde p\ge1$
- Short one share and lend $S_0$: payoff $S_0(1+r)-S_1\ge0$, and $\tilde p\le0$
- Borrow $S_0$ and buy one share: payoff $S_1-S_0(1+r)\ge0$, and $\tilde p\le0$
<!-- YW5zOjA= -->
> With $1+r\ge u>d$, lending beats the stock in both states, so shorting the stock and lending costs nothing and pays $S_0(1+r-u)\ge0$ or $S_0(1+r-d)>0$. Then $1+r-d\ge u-d$, so $\tilde p\ge1$: no probability in $(0,1)$ exists, which is the no-arbitrage condition $0<d<1+r<u$ failing. Buying the stock on borrowed money pays $S_1-S_0(1+r)\le0$, the wrong side.
> Ref: deck class-01, frame "Theorem 1: the no-arbitrage condition"; rules/01_binomial-american.md, Key concepts (No-arbitrage); Shreve I (S-I) Ch. 1

Q: In a CRR tree with $N$ steps of length $\Delta t=T/N$, rate $r$, dividend yield $q$ and volatility $\sigma$, the log-return is $\ln(S_N/S_0)=\sum_{k=1}^N\xi_k$ with $\xi_k=\pm x$ i.i.d. under $\tilde{\mathbb P}$, $x=\sigma\sqrt{\Delta t}$ and up-probability $\tilde p$. Which pair of limits does the proof of convergence to Black–Scholes establish?
- $\tilde{\mathbb E}[\ln(S_N/S_0)]=N(2\tilde p-1)x\to(r-q)T$ and $\widetilde{\mathrm{Var}}[\ln(S_N/S_0)]=N\,4\tilde p\tilde q\,x^2\to\sigma^2T$
- $\tilde{\mathbb E}[\ln(S_N/S_0)]=N(2\tilde p-1)x\to(r-q-\tfrac12\sigma^2)T$ and $\widetilde{\mathrm{Var}}[\ln(S_N/S_0)]=N\,\tilde p\tilde q\,x^2\to\tfrac14\sigma^2T$
- $\tilde{\mathbb E}[\ln(S_N/S_0)]=N(2\tilde p-1)x\to(r-q-\tfrac12\sigma^2)T$ and $\widetilde{\mathrm{Var}}[\ln(S_N/S_0)]=N\,4\tilde p\tilde q\,x^2\to\sigma^2T$
- $\tilde{\mathbb E}[\ln(S_N/S_0)]=N\tilde p\,x\to(r-q-\tfrac12\sigma^2)T$ and $\widetilde{\mathrm{Var}}[\ln(S_N/S_0)]=N\,4\tilde p\tilde q\,x^2\to\sigma^2T/N$
<!-- YW5zOjI= -->
> Each step has mean $\tilde px-\tilde qx=(2\tilde p-1)x$ and variance $x^2-(2\tilde p-1)^2x^2=4\tilde p\tilde q\,x^2$. Expanding $\tilde p=\tfrac12+\frac{(r-q-\frac12\sigma^2)\Delta t}{2\sigma\sqrt{\Delta t}}+O(\Delta t)$ gives the mean $(r-q-\tfrac12\sigma^2)T$ of the log, not $(r-q)T$ (that is the drift of $S$), and $4\tilde p\tilde q\to1$ gives $\sigma^2T$; the Lindeberg CLT then makes $\ln(S_N/S_0)$ asymptotically normal. Dropping the factor 4 or dividing by $N$ loses the variance.
> Ref: deck class-01, frames "Theorem 7: convergence to Black–Scholes" and "Proof of Theorem 7: the moments"; rules/01_binomial-american.md, Key concepts (CRR and Jarrow–Rudd parameterisations); Hull (HU) Ch. 13 appendix

## replication

Q: In a one-period binomial model the stock goes from $S_0$ to $uS_0$ or $dS_0$, the money market grows by $1+r$, and a claim pays $V_1(H)$ or $V_1(T)$. Matching both payoffs with $\Delta_0$ shares plus cash gives which $\Delta_0$?
- $\Delta_0=\frac{V_1(H)-V_1(T)}{(1+r)(u-d)S_0}$
- $\Delta_0=\frac{V_1(H)-V_1(T)}{(u-d)S_0}$
- $\Delta_0=\frac{V_1(H)+V_1(T)}{(u+d)S_0}$
- $\Delta_0=\frac{\tilde pV_1(H)-\tilde qV_1(T)}{(u-d)S_0}$
<!-- YW5zOjE= -->
> Subtracting the two replication equations $\Delta_0uS_0+(1+r)(X_0-\Delta_0S_0)=V_1(H)$ and the $T$ version kills the cash term, leaving $\Delta_0(u-d)S_0=V_1(H)-V_1(T)$. The $(1+r)$ in the denominator is the tempting error: the cash leg cancels exactly, so no discounting survives in the hedge ratio.
> Ref: deck class-01, frame "Proof of Theorem 2, step 1: two equations, two unknowns"; rules/01_binomial-american.md, Key concepts (One-period model); Shreve I (S-I) Ch. 1

Q: In a one-period binomial model with up factor $u$, down factor $d$ and one-period rate $r$, requiring $S_0=\frac{1}{1+r}\bigl[\tilde p\,uS_0+(1-\tilde p)\,dS_0\bigr]$ gives which risk-neutral up-probability?
- $\tilde p=\frac{u-(1+r)}{u-d}$
- $\tilde p=\frac{1+r-d}{u+d}$
- $\tilde p=\frac{r-d}{u-d}$
- $\tilde p=\frac{1+r-d}{u-d}$
<!-- YW5zOjM= -->
> Solving $1+r=\tilde pu+(1-\tilde p)d$ gives $\tilde p=(1+r-d)/(u-d)$. The first option is $\tilde q=1-\tilde p$, the down-probability, a common swap; $r-d$ drops the 1 in the gross return $1+r$.
> Ref: deck class-01, frame "Setup 6: the risk-neutral probabilities"; rules/01_binomial-american.md, Key concepts (One-period model); Shreve I (S-I) Ch. 1

## trees

Q: A CRR tree has $u=e^{\sigma\sqrt{\Delta t}}$, $d=1/u$ and $\tilde p=\frac{e^{(r-q)\Delta t}-d}{u-d}$, with volatility $\sigma>0$, rate $r$, yield $q\ne r$ and step $\Delta t$. For which step sizes is $\tilde p\in(0,1)$, i.e. the tree arbitrage-free?
- $\Delta t<\sigma^2/(r-q)^2$, since the condition is $|r-q|\,\Delta t<\sigma\sqrt{\Delta t}$
- $\Delta t<\sigma/|r-q|$, since the condition is $|r-q|\,\Delta t<\sigma\,\Delta t$
- $\Delta t>\sigma^2/(r-q)^2$, since the condition is $|r-q|\,\Delta t>\sigma\sqrt{\Delta t}$
- $\Delta t<(r-q)^2/\sigma^2$, since the condition is $\sigma\,\Delta t<|r-q|\sqrt{\Delta t}$
<!-- YW5zOjA= -->
> $\tilde p\in(0,1)$ iff $d<e^{(r-q)\Delta t}<u$, i.e. $-\sigma\sqrt{\Delta t}<(r-q)\Delta t<\sigma\sqrt{\Delta t}$. Squaring $|r-q|\Delta t<\sigma\sqrt{\Delta t}$ gives $\Delta t<\sigma^2/(r-q)^2$: low volatility with a large carry needs small steps. The drift term is $O(\Delta t)$ and the spread $O(\sqrt{\Delta t})$, so refining the tree always restores validity; the reversed inequalities have it backwards.
> Ref: deck class-01, frames "When is the CRR tree arbitrage-free? (List L01 Q7 = HU 21.7)" and "Exercise 4: is my CRR tree valid?"; rules/01_binomial-american.md, Common pitfalls; Hull (HU) Ch. 21

Q: On a recombining tree, $S_{n,j}$ and $V_{n,j}$ are the stock price and option value at step $n$ after $j$ up moves. Which estimator of gamma uses only the step-2 nodes already computed, without re-pricing?
- $\Gamma\approx\Bigl[\frac{V_{2,2}-V_{2,1}}{S_{2,2}-S_{2,1}}-\frac{V_{2,1}-V_{2,0}}{S_{2,1}-S_{2,0}}\Bigr]\Big/(S_{2,2}-S_{2,0})$
- $\Gamma\approx\Bigl[\frac{V_{2,2}-V_{2,1}}{S_{2,2}-S_{2,1}}+\frac{V_{2,1}-V_{2,0}}{S_{2,1}-S_{2,0}}\Bigr]\Big/\tfrac12(S_{2,2}-S_{2,0})$
- $\Gamma\approx\Bigl[\frac{V_{2,2}-V_{2,1}}{S_{2,2}-S_{2,1}}-\frac{V_{2,1}-V_{2,0}}{S_{2,1}-S_{2,0}}\Bigr]\Big/\tfrac12(S_{2,2}-S_{2,0})$
- $\Gamma\approx\Bigl[\frac{V_{2,2}-V_{2,1}}{S_{2,2}-S_{2,1}}-\frac{V_{2,1}-V_{2,0}}{S_{2,1}-S_{2,0}}\Bigr]\Big/\tfrac12(S_{1,1}-S_{1,0})$
<!-- YW5zOjI= -->
> The two bracketed ratios are deltas at the midpoints $\tfrac12(S_{2,2}+S_{2,1})$ and $\tfrac12(S_{2,1}+S_{2,0})$, which are $\tfrac12(S_{2,2}-S_{2,0})$ apart; their difference over that distance is the second derivative. Dividing by the full spread halves gamma; adding the deltas averages them instead of differencing; the step-1 spread is the wrong grid for step-2 deltas.
> Ref: deck class-01, frame "Greeks from the tree, without re-pricing (HU §13.6, §21.1)"; rules/01_binomial-american.md, Key concepts (Recombining trees); Hull (HU) Ch. 13, 13.6

## american

Q: In a binomial model with rate $r$, risk-neutral probabilities $\tilde p,\tilde q$, real-world probability $p$ and intrinsic value $G_n$, which backward recursion prices an American claim at node $n<N$?
- $V_n=\max\bigl(G_N,\ \tfrac{1}{1+r}[\tilde pV_{n+1}^H+\tilde qV_{n+1}^T]\bigr)$
- $V_n=\max\bigl(G_n,\ \tfrac{1}{1+r}[pV_{n+1}^H+(1-p)V_{n+1}^T]\bigr)$
- $V_n=\tfrac{1}{1+r}\max\bigl(G_n,\ \tilde pV_{n+1}^H+\tilde qV_{n+1}^T\bigr)$
- $V_n=\max\bigl(G_n,\ \tfrac{1}{1+r}[\tilde pV_{n+1}^H+\tilde qV_{n+1}^T]\bigr)$
<!-- YW5zOjM= -->
> At each node the holder compares exercising now ($G_n$, not discounted) with the risk-neutral discounted continuation value. Comparing with the intrinsic value only at expiry ($G_N$) is the pitfall the rule file warns about; discounting $G_n$ undervalues immediate exercise.
> Ref: deck class-01, frame "Theorem 4: the American algorithm"; rules/01_binomial-american.md, Key concepts (American claims); Shreve I (S-I) Ch. 4

Q: Let $V_n$ be the American price in a binomial model with rate $r$ and intrinsic value $G_n$, and let $C_n=\tfrac{1}{1+r}\tilde{\mathbb E}_n[V_{n+1}]$ be the continuation value. Which relation holds for the discounted price under $\tilde{\mathbb P}$?
- $\tilde{\mathbb E}_n\bigl[\tfrac{V_{n+1}}{(1+r)^{n+1}}\bigr]=\tfrac{V_n}{(1+r)^n}$ at every node, as for a European claim
- $\tilde{\mathbb E}_n\bigl[\tfrac{V_{n+1}}{(1+r)^{n+1}}\bigr]\ge\tfrac{V_n}{(1+r)^n}$, strict at the nodes where $G_n>C_n$
- $\tilde{\mathbb E}_n\bigl[\tfrac{V_{n+1}}{(1+r)^{n+1}}\bigr]\le\tfrac{V_n}{(1+r)^n}$, strict at the nodes where $G_n>C_n$
- $\tilde{\mathbb E}_n\bigl[\tfrac{V_{n+1}}{(1+r)^{n+1}}\bigr]\le\tfrac{V_n}{(1+r)^n}$, strict at the nodes where $G_n<C_n$
<!-- YW5zOjI= -->
> $V_n=\max(G_n,C_n)\ge C_n$, and dividing by $(1+r)^n$ turns $C_n$ into the conditional expectation of the next discounted price: a supermartingale. The inequality is strict exactly where $V_n=G_n>C_n$, i.e. where exercise is optimal. The martingale option describes the European claim, which has no exercise choice.
> Ref: deck class-01, frame "Properties of the American price (S-I Theorem 4.4.2)"; rules/01_binomial-american.md, Key concepts (American claims, Snell envelope); Shreve I (S-I) Ch. 4

Q: For a non-dividend stock with one-period rate $r>0$, strike $K$, maturity $N$ and European call price $C_n$ at node $n<N$, which chain of inequalities shows that early exercise of the American call is never optimal?
- $C_n\ge S_n-K(1+r)^{N-n}>S_n-K$
- $C_n\ge S_n-K(1+r)^{-(N-n)}>S_n-K$
- $C_n\ge(S_n-K)(1+r)^{-(N-n)}>S_n-K$
- $C_n\le S_n-K(1+r)^{-(N-n)}<S_n-K$
<!-- YW5zOjE= -->
> $C_n\ge\tilde{\mathbb E}_n[(S_N-K)/(1+r)^{N-n}]=S_n-K(1+r)^{-(N-n)}$ because $(x)^+\ge x$ and $S_n/(1+r)^n$ is a $\tilde{\mathbb P}$-martingale; with $r>0$ the discounted strike is below $K$, so the European call strictly exceeds intrinsic value. Discounting the whole intrinsic $(S_n-K)$ gives something smaller than $S_n-K$, so that chain is false.
> Ref: deck class-01, frame "Proof of Theorem 6, step 1: a convexity inequality"; rules/01_binomial-american.md, Key concepts (American claims); Shreve I (S-I) Ch. 4

Q: A cash dividend $D$ is paid at $t_D$; the tree is built on $S^*=S-\mathrm{PV}(D)$ with nodes $S^*_0u^jd^{n-j}$, where $S^*_0=S_0-De^{-rt_D}$ and $r$ is the continuous rate. Which stock price is used at a node at time $t_n<t_D$?
- $S^*_0u^jd^{n-j}+De^{-r(t_D-t_n)}$
- $S^*_0u^jd^{n-j}-De^{-r(t_D-t_n)}$
- $S^*_0u^jd^{n-j}+De^{-rt_D}$
- $(S^*_0u^jd^{n-j}+D)\,e^{-r(t_D-t_n)}$
<!-- YW5zOjA= -->
> Before $t_D$ the stock is the escrowed part $S^*$ plus the present value of the dividend still to come, discounted from $t_D$ back to the node's own date $t_n$. Using $e^{-rt_D}$ discounts to time 0 instead of to $t_n$; subtracting double-counts the dividend.
> Ref: deck class-01, frame "Dividends in a tree (HU §21.3)"; rules/01_binomial-american.md, Key concepts (Discrete dividends); Hull 9th Global (HU) Ch. 21
