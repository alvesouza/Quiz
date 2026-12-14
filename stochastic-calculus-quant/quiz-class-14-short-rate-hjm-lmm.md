---
quiz: "Class 14 — Short-rate, HJM and LMM models: derivations"
tags:
  foundations: "Foundations: numeraires and Bermudan bounds"
  market: "Black and Bachelier caplets and swaptions"
  hwhjm: "Hull–White and the HJM drift condition"
  lmm: "LMM drifts and simulation"
---

## foundations

Q: In a single-curve rates model with zero bonds $P(t,T)$, bank account $B_t$, simple forwards $L_j$ on $[T_j,T_{j+1}]$, annuity $A(t)=\sum_{i=\alpha+1}^{\beta}\tau_{i-1}P(t,T_i)$ and forward swap rate $S_{\alpha\beta}=(P(t,T_\alpha)-P(t,T_\beta))/A(t)$, which pairing of each process with its martingale measure is correct, and what follows for lognormal market models?
- $L_j$ under $\mathbb Q^{T_{j+1}}$, $S_{\alpha\beta}$ under the annuity measure, $P(t,T)/B_t$ under $\mathbb Q$; lognormal forwards and lognormal swap rates cannot both hold exactly
- $L_j$ under $\mathbb Q^{T_j}$, $S_{\alpha\beta}$ under the annuity measure, $P(t,T)/B_t$ under $\mathbb Q$; lognormal forwards imply lognormal swap rates, since $S$ is a weighted sum of forwards
- $L_j$ under $\mathbb Q^{T_{j+1}}$, $S_{\alpha\beta}$ under $\mathbb Q^{T_\beta}$, $P(t,T)/B_t$ under $\mathbb Q$; lognormal forwards and lognormal swap rates cannot both hold exactly
- $L_j$ under $\mathbb Q^{T_{j+1}}$, $S_{\alpha\beta}$ under the annuity measure, $P(t,T)$ itself under $\mathbb Q$; lognormal forwards imply lognormal swap rates, as $S$ is a weighted sum
<!-- YW5zOjA= -->
> Each martingale is a traded price divided by a numeraire: $1+\tau_jL_j=P(t,T_j)/P(t,T_{j+1})$, $S_{\alpha\beta}$ is a traded portfolio over the annuity, and $P/B$ is a discounted bond. That is why Black's formula holds for caplets under $\mathbb Q^{T_{j+1}}$ and for swaptions under $\mathbb Q^A$. But $S=\sum_jw_jL_j$ with stochastic weights $w_j=\tau_jP(t,T_{j+1})/A$, so lognormal forwards make $S$ only approximately lognormal: the LMM must approximate swaption vols (Rebonato 20.5). The fixing-date bond $P(t,T_j)$ is the wrong numeraire for $L_j$; bonds themselves drift at $r$ under $\mathbb Q$.
> Ref: deck class-14, frames "Definition: forward rates and numeraires", "Theorem: forwards are forward-measure martingales" and "Theorem: swaptions under the annuity measure"; rules/14_short-rate-hjm-lmm.md, Key concepts (Market models (Hull Ch. 29)); Brigo–Mercurio, Ch. 2 (2.4 The Choice of a Convenient Numeraire, 2.5 The Forward Measure)

Q: A Bermudan swaption has exercise values $U_e$ at dates $T_e$ and value $V_0=N_0\sup_\tau\mathbb E^N[U_\tau/N_\tau]$ over stopping times $\tau$, for a numeraire $N$. Longstaff–Schwartz estimates an exercise rule $\hat\tau$ by regressing continuation values on simulated paths. Under which condition is the resulting Monte Carlo price a low-biased estimate of $V_0$, and why?
- When $\hat\tau$ is applied to the same paths used in the regression, since the rule then uses all the information available on those paths
- When $\hat\tau$ is applied to a fresh, independent set of paths, since $\hat\tau$ is then a stopping time and none can beat the supremum
- Always, whatever paths are used, since a regression-based rule can never exercise better than the optimal rule on any single path
- When $\hat\tau$ is applied to a fresh set of paths, since the regression error then averages out and the estimate is unbiased for $V_0$
<!-- YW5zOjE= -->
> A rule frozen before the pricing paths are drawn is a genuine stopping time for them, so $\mathbb E\hat V_0=N_0\mathbb E^N[U_{\hat\tau}/N_{\hat\tau}]\le V_0$ by the definition of the supremum. Re-using the regression paths lets the rule fit their noise (foresight), biasing the price *high*, so it is no longer a bound. A suboptimal rule is not unbiased: the gap to the dual (Andersen–Broadie) upper bound measures its quality, and a Hull–White tree with exact backward induction is the benchmark in the same model.
> Ref: deck class-14, frames "Bermudan swaptions by Longstaff–Schwartz" and "Proposition: LSM with fresh paths is a lower bound"; rules/14_short-rate-hjm-lmm.md, Key concepts (Bermudan swaptions by LSM); Glasserman Ch. 8 (American options); Brigo–Mercurio, Ch. 13 (13.15.1 Least Squared Monte Carlo Approach)

## market

Q: With normal (Bachelier) vol $\sigma_N$, a caplet on $F_j$ (accrual $\tau_j$, fixing $T_{j-1}$, payment $T_j$, strike $K$) has $d=\frac{F_j-K}{\sigma_N\sqrt{T_{j-1}}}$; $N$ and $n$ are the normal CDF and density. Which price is correct?
- $\tau_jP(0,T_j)\big[(F_j-K)N(d)-\sigma_N\sqrt{T_{j-1}}\,n(d)\big]$
- $\tau_jP(0,T_j)\big[(F_j-K)n(d)+\sigma_N\sqrt{T_{j-1}}\,N(d)\big]$
- $\tau_jP(0,T_j)\big[(F_j-K)N(d)+\sigma_N^2T_{j-1}\,n(d)\big]$
- $\tau_jP(0,T_j)\big[(F_j-K)N(d)+\sigma_N\sqrt{T_{j-1}}\,n(d)\big]$
<!-- YW5zOjM= -->
> Under $\mathbb Q^{T_j}$, $F_j(T_{j-1})\sim N(F_j,\sigma_N^2T_{j-1})$, and for $X\sim N(\mu,s^2)$, $\mathbb E[(X-K)^+]=(\mu-K)N(d)+s\,n(d)$ with $d=(\mu-K)/s$. The time-value term is added (an option is worth at least its intrinsic forward value), scaled by the standard deviation $s=\sigma_N\sqrt{T_{j-1}}$, not the variance. Swapping $N$ and $n$ breaks the deep-in-the-money limit.
> Ref: deck class-14, frame "Proposition: Bachelier (normal) caplet"; rules/14_short-rate-hjm-lmm.md, Key concepts (Market models (Hull Ch. 29)); Hull 9th Global Ch. 29 (Standard market models)
> Similar: rules/14_short-rate-hjm-lmm.md, Self-check question 8

Q: A caplet on the simple forward $L_j$ (accrual $\tau_j$, fixing $T_j$, payment $T_{j+1}$, strike $K$) pays $\tau_j(L_j(T_j)-K)^+$ at $T_{j+1}$, and $\tau_jL_j(T_j)=1/P(T_j,T_{j+1})-1$ with $P$ the zero-bond price. Valued at the fixing date $T_j$, which zero-bond option is the caplet?
- $(1+\tau_jK)$ calls, expiry $T_j$, on the bond maturing at $T_{j+1}$, with strike $1/(1+\tau_jK)$
- $\tau_j$ puts, expiry $T_{j+1}$, on the bond maturing at $T_{j+1}$, with strike $1/(1+\tau_jK)$
- $(1+\tau_jK)$ puts, expiry $T_j$, on the bond maturing at $T_{j+1}$, with strike $1/(1+\tau_jK)$
- one put, expiry $T_j$, on the bond maturing at $T_{j+1}$, with strike $1-\tau_jK$
<!-- YW5zOjI= -->
> Discount the payment one period to $T_j$: $P(T_j,T_{j+1})\,\tau_j(L_j-K)^+=\big(1-P(T_j,T_{j+1})(1+\tau_jK)\big)^+=(1+\tau_jK)\big(\frac1{1+\tau_jK}-P(T_j,T_{j+1})\big)^+$, a put on the bond: high rates mean a low bond price. So any model with closed-form zero-bond options (Vasicek, Hull–White, CIR) prices caps in closed form. A call reverses the rate exposure; $1-\tau_jK$ is only the first-order approximation of $1/(1+\tau_jK)$; the option expires at the fixing, not at payment.
> Ref: deck class-14, frames "Definition: caps, floors and their payoffs" and "A caplet is a put on a zero bond"; rules/14_short-rate-hjm-lmm.md, Key concepts (Hull–White (Pelsser Ch. 5; Hull Ch. 31)); Hull 9th Global Ch. 31; Brigo–Mercurio, Ch. 2 (2.6.1 The Pricing of Caps and Floors)

## hwhjm

Q: In HJM under $\mathbb Q$, forwards follow $df(t,T)=\alpha(t,T)\,dt+\sigma(t,T)\cdot dW_t$, bonds are $P(t,T)=\exp(-\int_t^Tf(t,u)\,du)$, $r_t=f(t,t)$, and $\alpha^*(t,T)=\int_t^T\alpha(t,u)\,du$, $\sigma^*(t,T)=\int_t^T\sigma(t,u)\,du$. Which bond dynamics follow from Itô's formula?
- $\frac{dP}{P}=\big(r_t-\alpha^*+\tfrac12|\sigma^*|^2\big)dt+\sigma^*\cdot dW_t$
- $\frac{dP}{P}=\big(r_t-\alpha^*+\tfrac12|\sigma^*|^2\big)dt-\sigma^*\cdot dW_t$
- $\frac{dP}{P}=\big(r_t-\alpha^*-\tfrac12|\sigma^*|^2\big)dt-\sigma^*\cdot dW_t$
- $\frac{dP}{P}=\big(r_t-\alpha+\tfrac12|\sigma|^2\big)dt-\sigma\cdot dW_t$, all at $(t,T)$
<!-- YW5zOjE= -->
> With $X(t)=-\int_t^Tf(t,u)\,du$, the moving lower limit contributes $+f(t,t)\,dt=r_t\,dt$ and the integrand $-\int_t^Tdf(t,u)\,du=-\alpha^*dt-\sigma^*\cdot dW$ (stochastic Fubini). Then $dX\,dX=|\sigma^*|^2dt$ and Itô for $e^X$ adds $+\frac12|\sigma^*|^2dt$. So the bond volatility is $-\sigma^*$, minus the integrated forward vols, and the martingale condition for $P/B$ is $\alpha^*=\frac12|\sigma^*|^2$, whose $T$-derivative is the HJM drift $\alpha=\sigma\cdot\sigma^*$. The last option uses the forward at $T$ instead of the integral over $[t,T]$.
> Ref: deck class-14, frames "HJM: the setup", "Proof of the HJM condition (1/2): bond dynamics" and "Proof of the HJM condition (2/2): martingale $\Rightarrow$ drift"; rules/14_short-rate-hjm-lmm.md, Key concepts (HJM (S-II 10.3; Hull Ch. 32)); Shreve II Ch. 10 (10.3 Heath–Jarrow–Morton Model); Brigo–Mercurio, Ch. 5 (5.1 The HJM Forward-Rate Dynamics)

Q: In HJM with one factor and forward volatility $\sigma(t,T)=\sigma e^{-a(T-t)}$ ($a>0$), what does the no-arbitrage drift $\alpha(t,T)=\sigma(t,T)\int_t^T\sigma(t,u)\,du$ evaluate to?
- $\alpha(t,T)=\frac{\sigma^2}{a}\big(e^{-a(T-t)}-e^{-2a(T-t)}\big)$
- $\alpha(t,T)=\frac{\sigma^2}{a}\big(1-e^{-a(T-t)}\big)$
- $\alpha(t,T)=\frac{\sigma^2}{2a}\big(1-e^{-2a(T-t)}\big)$
- $\alpha(t,T)=\frac{\sigma^2}{a^2}\big(1-e^{-a(T-t)}\big)e^{-a(T-t)}$
<!-- YW5zOjA= -->
> $\int_t^T\sigma e^{-a(u-t)}du=\frac\sigma a(1-e^{-a(T-t)})$; multiplying by $\sigma e^{-a(T-t)}$ gives $\frac{\sigma^2}a(e^{-a(T-t)}-e^{-2a(T-t)})$. The second option forgets to multiply by $\sigma(t,T)$; the third is the variance of the Hull–White short rate, a different object; the $1/a^2$ version integrates the volatility twice. This volatility gives the Hull–White model (Gaussian HJM).
> Ref: deck class-14, frames "Theorem: the HJM drift condition" and "Proposition: Hull–White is a Gaussian HJM"; rules/14_short-rate-hjm-lmm.md, Key concepts (HJM (S-II 10.3; Hull Ch. 32)); Henrard App. A (Gaussian HJM); Shreve II Ch. 10 (10.3 Heath–Jarrow–Morton Model)
> Similar: rules/14_short-rate-hjm-lmm.md, Self-check question 3

Q: In one-factor HJM with forward volatility $\sigma(t,T)=\sigma e^{-a(T-t)}$ ($a>0$), the no-arbitrage drift is $\alpha(u,t)=\frac{\sigma^2}{a}\big(e^{-a(t-u)}-e^{-2a(t-u)}\big)$ and the short rate is $r_t=f(0,t)+\int_0^t\alpha(u,t)\,du+x_t$ with $x_t=\sigma\int_0^te^{-a(t-u)}dW_u$. Which is the deterministic term $\int_0^t\alpha(u,t)\,du$?
- $\frac{\sigma^2}{2a}\big(1-e^{-2at}\big)$
- $\frac{\sigma^2}{a^2}\big(1-e^{-at}\big)$
- $\frac{\sigma^2}{2a^2}\big(1-e^{-at}\big)^2$
- $\frac{\sigma^2t^2}{2}$
<!-- YW5zOjI= -->
> With $v=t-u$: $\frac{\sigma^2}a\int_0^t(e^{-av}-e^{-2av})dv=\frac{\sigma^2}a\Big[\frac{1-e^{-at}}a-\frac{1-e^{-2at}}{2a}\Big]=\frac{\sigma^2}{2a^2}(1-e^{-at})^2$. It is the convexity gap between $\mathbb E[r_t]$ and $f(0,t)$, and $x_t$ solves $dx=-ax\,dt+\sigma\,dW$, so $r$ is Hull–White. $\frac{\sigma^2}{2a}(1-e^{-2at})$ is the convexity term inside $\theta(t)=\partial_tf(0,t)+af(0,t)+\frac{\sigma^2}{2a}(1-e^{-2at})$, a different object; $\frac{\sigma^2t^2}2$ is the Ho–Lee limit $a\to0$.
> Ref: deck class-14, frames "Proposition: Hull–White is a Gaussian HJM" and "Markov or not?"; rules/14_short-rate-hjm-lmm.md, Key concepts (HJM (S-II 10.3; Hull Ch. 32); Hull–White); Hull 9th Global Ch. 32; Henrard App. A (Gaussian HJM)

Q: The Hull–White tree for $dx=-ax\,dt+\sigma\,dW$ uses $\Delta x=\sigma\sqrt{3\Delta t}$, node $x=j\Delta x$ and $M=-a\Delta t$. Normal branching must match $\mathbb E[\Delta x]=jM\Delta x$ and $\mathbb E[\Delta x^2]=\sigma^2\Delta t+j^2M^2\Delta x^2$. Which probabilities do that?
- $p_u=\tfrac16+\tfrac12(j^2M^2-jM)$, $p_m=\tfrac23-j^2M^2$, $p_d=\tfrac16+\tfrac12(j^2M^2+jM)$
- $p_u=\tfrac16+\tfrac12(j^2M^2+jM)$, $p_m=\tfrac23+j^2M^2$, $p_d=\tfrac16+\tfrac12(j^2M^2-jM)$
- $p_u=\tfrac13+\tfrac12(j^2M^2+jM)$, $p_m=\tfrac13-j^2M^2$, $p_d=\tfrac13+\tfrac12(j^2M^2-jM)$
- $p_u=\tfrac16+\tfrac12(j^2M^2+jM)$, $p_m=\tfrac23-j^2M^2$, $p_d=\tfrac16+\tfrac12(j^2M^2-jM)$
<!-- YW5zOjM= -->
> Mean: $(p_u-p_d)\Delta x=jM\Delta x$. Second moment: $(p_u+p_d)\Delta x^2=\frac13\Delta x^2+j^2M^2\Delta x^2$ since $\sigma^2\Delta t=\Delta x^2/3$. Only the last set satisfies both and sums to one. The first reverses the mean; the second does not sum to one; the third has $p_u+p_d=\frac23+j^2M^2$. Beyond $j_{\max}$ these go negative, hence the switch in branching.
> Ref: deck class-14, frames "The trinomial tree: stage 1 (Hull 31.7; Pelsser 5.3)" and "The trinomial tree: why $j_{\max}$ and 0.184"; rules/14_short-rate-hjm-lmm.md, Key concepts (Trinomial tree (Pelsser 5.3; Hull Ch. 31)); Pelsser Ch. 5 (5.3 trinomial tree)
> Similar: rules/14_short-rate-hjm-lmm.md, Self-check question 4

## lmm

Q: In the LMM with forwards $L_k$ on $[T_k,T_{k+1}]$, vols $\sigma_k$, correlations $\rho_{jk}$ and $\eta(t)$ the index of the next reset, the spot (rolling) measure uses the discretely rebalanced bank account as numeraire. Which drift does $L_j$ have?
- $\mu_j=\sigma_j\sum_{k=j+1}^{N-1}\frac{\tau_k\rho_{jk}\sigma_kL_k}{1+\tau_kL_k}$
- $\mu_j=-\sigma_j\sum_{k=\eta(t)}^{j}\frac{\tau_k\rho_{jk}\sigma_kL_k}{1+\tau_kL_k}$
- $\mu_j=\sigma_j\sum_{k=\eta(t)}^{j-1}\frac{\tau_k\rho_{jk}\sigma_kL_k}{1+\tau_kL_k}$
- $\mu_j=\sigma_j\sum_{k=\eta(t)}^{j}\frac{\tau_k\rho_{jk}\sigma_kL_k}{1+\tau_kL_k}$
<!-- YW5zOjM= -->
> Between resets the spot numeraire is proportional to $P(t,T_{\eta(t)})$; moving from $\mathbb Q^{T_{j+1}}$ (where $L_j$ is driftless) to it divides by $\prod_{k=\eta(t)}^{j}(1+\tau_kL_k)$, which adds a *positive* covariance term over $k=\eta(t),\dots,j$, including $k=j$. Stopping at $j-1$ drops $L_j$'s own term, which is there because the numeraire change runs up to $T_{j+1}$; the negative sign is the terminal-measure pattern.
> Ref: deck class-14, frames "Spot measure and the measure picture" and "Lemma: the density between neighbouring forward measures"; rules/14_short-rate-hjm-lmm.md, Key concepts (LMM (Pelsser Ch. 8; Glasserman 3.7; Jäckel "BGM/J")); Glasserman 3.6–3.7 (forward rate models); Brigo–Mercurio, Ch. 6 (6.3.2 Forward-Rate Dynamics under Different Numeraires)

Q: A log-Euler predictor–corrector step for LMM forward $L_j$ (vol $\sigma_j$, state-dependent drift $\mu_j(L)$, standard normal $Z_j$) first predicts $\tilde L$ with the drift at $L(t)$. Which corrector step is correct?
- $\ln L_j(t+\Delta)=\ln L_j(t)+\big[\tfrac12(\mu_j(L(t))+\mu_j(\tilde L))-\tfrac12\sigma_j^2\big]\Delta+\sigma_j\sqrt\Delta Z_j$, same $Z_j$
- $\ln L_j(t+\Delta)=\ln L_j(t)+\big[\tfrac12(\mu_j(L(t))+\mu_j(\tilde L))+\tfrac12\sigma_j^2\big]\Delta+\sigma_j\sqrt\Delta Z_j$, same $Z_j$
- $\ln L_j(t+\Delta)=\ln L_j(t)+\big[\tfrac12(\mu_j(L(t))+\mu_j(\tilde L))-\tfrac12\sigma_j^2\big]\Delta+\sigma_j\sqrt\Delta Z_j'$, fresh $Z_j'$
- $L_j(t+\Delta)=L_j(t)\big[1+\tfrac12(\mu_j(L(t))+\mu_j(\tilde L))\Delta+\sigma_j\sqrt\Delta Z_j\big]$, same $Z_j$ as the predictor
<!-- YW5zOjA= -->
> Stepping $\ln L$ needs the Itô correction $-\frac12\sigma_j^2$ and keeps $L>0$; the corrector replaces the frozen drift with the average of the drifts at $L(t)$ and at the prediction, and it must reuse the *same* Gaussian increment, otherwise the predictor describes a different path. The arithmetic Euler step in $L$ can make forwards negative.
> Ref: deck class-14, frame "Simulating the LMM: log-Euler with predictor–corrector"; rules/14_short-rate-hjm-lmm.md, Key concepts (LMM: predictor–corrector); Common pitfalls; Glasserman 3.6–3.7 (forward rate models)
