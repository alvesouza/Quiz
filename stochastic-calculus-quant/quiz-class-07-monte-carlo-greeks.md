---
quiz: "Class 07 — Monte Carlo Pricing and Monte Carlo Greeks: derivations"
tags:
  foundations: "Foundations: stratification and the score"
  mc-vr: "Monte Carlo estimation and importance sampling"
  fd-pw: "Finite differences and pathwise Greeks"
  lr-lsm: "Likelihood ratio on paths and duality bounds"
---

## foundations

Q: Monte Carlo with $Y=f(Z)$, $\sigma^2=\operatorname{Var}Y$: the range of $Z$ is split into strata $A_j$ with $p_j=\mathbb P(Z\in A_j)$, $n_j=np_j$ draws in each, conditional means $\mu_j$ and variances $\sigma_j^2$. Which variance of $\hat Y_{\text{str}}=\sum_jp_j\bar Y_j$ is correct?
- $\frac1n\sum_jp_j^2\sigma_j^2$, which can exceed $\frac{\sigma^2}n$ when the strata are badly chosen
- $\frac1n\sum_jp_j\sigma_j^2=\frac{\sigma^2}n-\frac1n\sum_jp_j(\mu_j-\mathbb EY)^2\le\frac{\sigma^2}n$
- $\frac1n\sum_jp_j(\mu_j-\mathbb EY)^2\le\frac{\sigma^2}n$, the between-strata part, which is kept
- $\frac1{nM}\sum_{j=1}^M\sigma_j^2$, which beats $\frac{\sigma^2}n$ only when all strata are equiprobable
<!-- YW5zOjE= -->
> Strata are sampled independently, so $\operatorname{Var}\hat Y_{\text{str}}=\sum_jp_j^2\sigma_j^2/n_j=\frac1n\sum_jp_j\sigma_j^2$. The law of total variance, $\sigma^2=\sum_jp_j\sigma_j^2+\sum_jp_j(\mu_j-\mathbb EY)^2$, shows that proportional stratification removes exactly the between-strata variance and never hurts. $p_j^2/n$ forgets $n_j=np_j$; keeping the between part has it backwards.
> Ref: deck class-07, frame "Proposition: stratified sampling never hurts (GL 4.3)"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 4, 4.3

Q: The likelihood-ratio method writes $\frac{d}{d\theta}\mathbb E_\theta f(X)=\mathbb E_\theta\bigl[f(X)\,\partial_\theta\ln g_\theta(X)\bigr]$, with $g_\theta$ the density of $X$. Which statement about the score $\partial_\theta\ln g_\theta$ and the method's requirements is correct?
- The score has mean one, so it rescales $f$; the method needs $f$ differentiable in $x$, and fails for digital payoffs
- The score has mean zero, so its variance stays bounded as dates are added; the method needs $f$ Lipschitz, as pathwise does
- The score has mean zero only under GBM; for $X\sim\mathrm{Unif}(0,\theta)$ it still gives the right derivative $+\tfrac12$
- The score has mean zero, so $f-c$ has the same LR mean for all $c$; it needs $g_{\theta+h}>0$ wherever $g_\theta>0$
<!-- YW5zOjM= -->
> $\mathbb E_\theta[\partial_\theta\ln g_\theta]=\partial_\theta\int g_\theta=0$, so the score is a free control variate. LR is a limit of importance sampling, $\mathbb E_{\theta+h}f=\mathbb E_\theta[f\,g_{\theta+h}/g_\theta]$, so the support must not move with $\theta$: for $\mathrm{Unif}(0,\theta)$ the score is $-1/\theta$ and LR gives $-\tfrac12$ instead of $+\tfrac12$. LR needs no smoothness of $f$ (that is its strength for digitals), and its variance grows with the number of dates.
> Ref: deck class-07, frame "Scores have mean zero; absolute continuity (GL 7.3.2)"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 7, 7.3

## mc-vr

Q: To push paths into a deep out-of-the-money region you sample $Z\sim N(\mu,I)$ instead of $N(0,I)$. Which likelihood-ratio weight multiplies the payoff so that the estimator stays unbiased?
- $\exp\bigl(\mu^\top Z-\tfrac12\|\mu\|^2\bigr)$
- $\exp\bigl(-\mu^\top Z-\tfrac12\|\mu\|^2\bigr)$
- $\exp\bigl(-\mu^\top Z+\tfrac12\|\mu\|^2\bigr)$
- $\exp\bigl(-\mu^\top Z+\|\mu\|^2\bigr)$
<!-- YW5zOjI= -->
> The weight is the ratio of the original to the sampling density, $\varphi(Z)/\varphi(Z-\mu)=\exp(-\tfrac12\|Z\|^2+\tfrac12\|Z-\mu\|^2)=\exp(-\mu^\top Z+\tfrac12\|\mu\|^2)$. The first option is the inverse ratio, the density of $N(\mu,I)$ against $N(0,I)$, which would bias the estimator.
> Ref: deck class-07, frame "Importance sampling by a mean shift, and Girsanov"; rules/07_monte-carlo-greeks.md, Key concepts (Variance reduction, importance sampling); Glasserman (GL) Ch. 4

Q: To estimate $p=\mathbb P(Z>c)$ for $Z\sim N(0,1)$ and a large $c>0$, you sample $Z\sim N(\mu,1)$ and weight $\mathbb 1_{\{Z>c\}}$ by $w=e^{-\mu Z+\mu^2/2}$. With $\varphi$ and $N$ the normal pdf and cdf, which second moment $m_2(\mu)$ and which optimal shift are correct?
- $m_2(\mu)=e^{\mu^2}N(-c-\mu)$, minimised at the root of $2\mu=\varphi(\mu+c)/N(-\mu-c)$, slightly above $c$
- $m_2(\mu)=e^{\mu^2/2}N(\mu-c)$, minimised exactly at $\mu=c$, so the best shift aims precisely at the strike
- $m_2(\mu)=e^{-\mu^2}N(\mu-c)$, decreasing for every $\mu>0$, so the variance falls as the shift is pushed further out
- $m_2(\mu)=e^{\mu^2}N(-c-\mu)$, minimised at $\mu=c/2$, where the tilt cost $\mu^2$ balances the tail decay
<!-- YW5zOjA= -->
> $m_2=\mathbb E_\mu[\mathbb 1w^2]=\mathbb E_0[\mathbb 1w]=e^{\mu^2/2}\mathbb E_0[e^{-\mu Z}\mathbb 1_{\{Z>c\}}]=e^{\mu^2}N(-c-\mu)$ by the Gaussian tilt. $\ln m_2$ is convex with derivative $2\mu-\lambda(\mu+c)$, $\lambda$ the inverse Mills ratio; since $\lambda(x)>x$ the root lies above $c$. The optimum is flat: any shift that makes the event happen about half the time captures almost all of the gain.
> Ref: deck class-07, frame "Optimal shift for a deep out-of-the-money digital (List L07, Q11)"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 4, 4.6

## fd-pw

Q: A central finite-difference Greek with independent draws at $\theta\pm h$ and $n$ paths has bias $\approx bh^2$ and variance $\approx\sigma^2/(nh^2)$. Taking $h_n\propto n^{-\gamma}$, which schedule minimises the mean squared error, and with which RMSE?
- $h_n\propto n^{-1/4}$ and RMSE $O(n^{-1/4})$, from equating $bh^2$ with $\sigma/(\sqrt n\,h)$
- $h_n\propto n^{-1/5}$ and RMSE $O(n^{-2/5})$, from equating $b^2h^4$ with $\sigma^2/(nh)$
- $h_n$ as small as floating point allows, and RMSE $O(n^{-1/2})$, as for an unbiased estimator
- $h_n\propto n^{-1/6}$ and RMSE $O(n^{-1/3})$, from equating $b^2h^4$ with $\sigma^2/(nh^2)$
<!-- YW5zOjM= -->
> $\mathrm{MSE}=b^2h^4+\sigma^2/(nh^2)$; balancing the two terms gives $h^6\propto1/n$, so $h\propto n^{-1/6}$ and $\mathrm{MSE}\propto n^{-2/3}$. In general $\gamma=1/(2\beta_b+\beta_v)$ and RMSE $O(n^{-\beta_b/(2\beta_b+\beta_v)})$. The $n^{-1/5}$ row is central differences with common random numbers ($\beta_v=1$); the $n^{-1/2}$ rate needs CRN with a Lipschitz payoff, where the variance does not blow up as $h\to0$.
> Ref: deck class-07, frames "Theorem: MSE-optimal bump size (GL 7.1.2, eqs. (7.9)–(7.11))" and "The four cases of GL Table 7.1, and the base-case numbers"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 7, 7.1

Q: A digital call pays $e^{-rT}\mathbb 1_{\{S_T>K\}}$ under GBM with spot $S_0$. What does the pathwise delta estimator return, and is it unbiased?
- estimator $\equiv0$, while $\partial_{S_0}\mathbb E[e^{-rT}\mathbb 1_{\{S_T>K\}}]>0$: biased
- estimator $e^{-rT}\mathbb 1_{\{S_T>K\}}S_T/S_0$: unbiased, as for the call
- estimator $\equiv0$, and $\partial_{S_0}\mathbb E[e^{-rT}\mathbb 1_{\{S_T>K\}}]=0$: unbiased
- estimator $e^{-rT}\mathbb 1_{\{S_T>K\}}/S_0$: unbiased but with high variance
<!-- YW5zOjA= -->
> The indicator is flat almost everywhere, so its pathwise derivative is 0 on every path, yet raising $S_0$ clearly raises $\mathbb P(S_T>K)$. Interchanging derivative and expectation needs a Lipschitz payoff, which a digital is not: the estimator looks perfectly precise and is wrong.
> Ref: deck class-07, frame "When the pathwise method fails: digitals and gamma (GL Example 7.2.6)"; rules/07_monte-carlo-greeks.md, Key concepts (Pathwise, failure for discontinuous payoffs); Glasserman (GL) 7.2

Q: Under GBM an arithmetic Asian call pays $Y=e^{-rT}(\bar S-K)^+$ with $\bar S=\frac1m\sum_{i=1}^mS(t_i)$, spot $S_0$, rate $r$ and strike $K$. What is the pathwise delta estimator?
- $e^{-rT}\mathbb 1_{\{S(t_m)>K\}}\,S(t_m)/S_0$
- $e^{-rT}\mathbb 1_{\{\bar S>K\}}\,\bar S/S_0$
- $e^{-rT}\mathbb 1_{\{\bar S>K\}}\,\bar S/(mS_0)$
- $e^{-rT}\mathbb 1_{\{\bar S>K\}}\frac1m\sum_iS(t_i)/S(t_{i-1})$
<!-- YW5zOjE= -->
> Every $S(t_i)=S_0e^{X_i}$ with $X_i$ independent of $S_0$, so $dS(t_i)/dS_0=S(t_i)/S_0$ and $d\bar S/dS_0=\bar S/S_0$; the chain rule through $(\bar S-K)^+$ gives the indicator. The payoff is Lipschitz, so the estimator is unbiased. Using $S(t_m)$ prices the European call; the extra $1/m$ double-counts the averaging.
> Ref: deck class-07, frame "Path-dependent payoffs: the tangent recursion (GL Examples 7.2.2–7.2.3)"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 7, 7.2

Q: Under GBM, $S_T=S_0e^{(r-\frac12\sigma^2)T+\sigma\sqrt TZ}$ with $D=e^{-rT}$. Starting from the pathwise delta $\frac1{S_0}\mathbb E[DS_T\mathbb 1_{\{S_T>K\}}]$ and treating the dependence of the law of $S_T$ on $S_0$ by likelihood ratio, which gamma estimator results?
- $D\,\mathbb 1_{\{S_T>K\}}\frac{S_T}{S_0^2}\,\frac{Z}{\sigma\sqrt T}$
- $D\,\mathbb 1_{\{S_T>K\}}\frac{S_T}{S_0^2}\bigl(1-\frac{Z}{\sigma\sqrt T}\bigr)$
- $D\,\mathbb 1_{\{S_T>K\}}\frac{S_T}{S_0^2}\bigl(\frac{Z}{\sigma\sqrt T}-1\bigr)$
- $D\,\mathbb 1_{\{S_T>K\}}\frac{S_T}{S_0}\bigl(\frac{Z}{\sigma\sqrt T}-1\bigr)$
<!-- YW5zOjI= -->
> Product rule: the factor $1/S_0$ gives $-\frac1{S_0^2}\mathbb E[DS_T\mathbb 1]$, and the law of $S_T$ gives $\frac1{S_0}\mathbb E[DS_T\mathbb 1\cdot\frac{Z}{S_0\sigma\sqrt T}]$; together $D\mathbb 1\frac{S_T}{S_0^2}(\frac{Z}{\sigma\sqrt T}-1)$. Dropping the $-1$ forgets the explicit $1/S_0$; the sign flip reverses the product rule; $S_T/S_0$ has the wrong dimension for a gamma. The pure pathwise gamma is $0$ because the indicator has zero derivative almost everywhere.
> Ref: deck class-07, frame "Mixed estimators for gamma: LR–PW and PW–LR (GL 7.3.3, eq. (7.46))"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 7, 7.3

## lr-lsm

Q: GBM is simulated on dates $0<t_1<\dots<t_m$ with normals $Z_j$ driving step $j$, spot $S_0$ and volatility $\sigma$. For any function of the path, which likelihood-ratio scores for delta and vega are correct, and how do their variances behave?
- delta $\frac{Z_1}{S_0\sigma\sqrt{t_1}}$, variance $\propto1/t_1$; vega $\sum_{j}\bigl(\frac{Z_j^2-1}{\sigma}-Z_j\sqrt{t_j-t_{j-1}}\bigr)$, variance $\propto m$
- delta $\sum_j\frac{Z_j}{S_0\sigma\sqrt{t_j-t_{j-1}}}$, variance linear in $m$; vega $\frac{Z_m^2-1}{\sigma}-Z_m\sqrt{t_m}$, bounded as $m$ grows
- delta $\frac{Z_m}{S_0\sigma\sqrt{t_m}}$, variance $\propto1/t_m$; vega $\sum_{j}\bigl(\frac{Z_j^2-1}{\sigma}-Z_j\sqrt{t_j-t_{j-1}}\bigr)$, bounded in $m$
- delta $\frac{Z_1}{S_0\sigma\sqrt{t_1}}$, variance $\propto t_1$; vega $\sum_{j}\bigl(\frac{Z_j^2-1}{\sigma}-Z_j\sqrt{t_j-t_{j-1}}\bigr)$, flat in $m$
<!-- YW5zOjA= -->
> The path density factors into transitions $g_1(x_1\mid S_0)\cdots g_m(x_m\mid x_{m-1})$. $S_0$ enters only $g_1$, so the delta score is $Z_1/(S_0\sigma\sqrt{t_1})$, with variance $1/(S_0^2\sigma^2t_1)$, unbounded as $t_1\to0$. $\sigma$ enters every transition, so the vega score is a sum of $m$ independent mean-zero terms and its variance grows linearly in $m$: mean zero does not mean bounded variance.
> Ref: deck class-07, frames "Multi-step paths: scores and their variance (GL Examples 7.3.2–7.3.3)" and "Empirical side 3: LR variance grows with the number of dates"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 7, 7.3

Q: A Bermudan option has discounted exercise values $h_k(X_k)$ at dates $k=1,\dots,m$ and price $V_0=\sup_\tau\mathbb E[h_\tau]$ over stopping times. For a martingale $M$ with $M_0=0$, which duality statement is correct?
- $V_0\ge\mathbb E[\max_k(h_k-M_k)]$, a lower bound, because subtracting a mean-zero martingale cannot raise any payoff
- $V_0\le\max_k\mathbb E[h_k-M_k]=\max_k\mathbb E[h_k]$, with equality for $M\equiv0$, the best fixed exercise date in advance
- $V_0\le\mathbb E[\max_k(h_k+M_k)]$, with equality for $M\equiv0$, the value of exercise with perfect foresight
- $V_0\le\mathbb E[\max_k(h_k-M_k)]$, with equality for the martingale with increments $V_i-\mathbb E[V_i\mid X_{i-1}]$
<!-- YW5zOjM= -->
> Optional sampling gives $\mathbb E[M_\tau]=0$ for every bounded stopping time, so $\mathbb E[h_\tau]=\mathbb E[h_\tau-M_\tau]\le\mathbb E[\max_k(h_k-M_k)]$; take the sup over $\tau$. The Doob martingale of the value process attains equality. In practice $M$ is built from the regression's value function: the dual estimate is high-biased and, with the out-of-sample Longstaff–Schwartz estimate (low-biased), brackets the price. $M\equiv0$ gives the foresight upper bound, not $V_0$.
> Ref: deck class-07, frame "Upper bounds by duality (GL 8.7, eqs. (8.58)–(8.63))"; rules/07_monte-carlo-greeks.md, Key concepts; Glasserman (GL) Ch. 8, 8.7
