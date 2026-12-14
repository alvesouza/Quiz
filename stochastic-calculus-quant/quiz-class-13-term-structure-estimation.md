---
quiz: "Class 13 — Term-structure estimation: derivations"
tags:
  foundations: "Foundations: observed objects and estimation design"
  ns: "Nelson–Siegel and Diebold–Li"
  kalman: "State space and the Kalman filter"
  shortrate: "Vasicek, CIR and Hull–White estimation"
---

## foundations

Q: A bullet bond pays coupon $c$ with accruals $\delta_i$ at $T_1<\dots<T_n$ plus 1 at $T_n$, and $P(t,T)$ are default-free discount factors. Which is the par yield, and what does it imply for fitting a zero-yield model such as Nelson–Siegel to published Treasury par yields?
- $c=\frac{1-P(t,T_n)}{\sum_i\delta_iP(t,T_i)}$, nonlinear in the whole discount curve, so par yields are converted to zeros (or priced) before a zero-yield fit
- $c=\frac{1-P(t,T_n)}{\sum_i\delta_iP(t,T_i)}$, equal to the zero yield $-\ln P(t,T_n)/(T_n-t)$ to first order, so par yields can be fitted with zero loadings
- $c=\frac{1-P(t,T_n)}{\delta_nP(t,T_n)}$, the simple forward over the last period, so par yields are fitted with forward-rate loadings in place of zero loadings
- $c=\frac{1+P(t,T_n)}{\sum_i\delta_iP(t,T_i)}$, nonlinear in the whole discount curve, so par yields are converted to zeros (or priced) before a zero-yield fit
<!-- YW5zOjA= -->
> Pricing the bond at par, $1=c\sum_i\delta_iP(t,T_i)+P(t,T_n)$, gives the annuity-weighted formula: every discount factor up to $T_n$ enters, so a par yield is not a point of the zero curve. Regressing par yields on zero-yield loadings fits the wrong object, with an error that grows with coupon and maturity; the course bootstraps zeros first (Class 12) or fits bond prices. The plus sign double-counts the principal; the last-period forward ignores the earlier coupons; par and zero yields coincide only for a flat curve.
> Ref: deck class-13, frames "Definition: what is observed" and "Definition: discount factors, yields, forwards"; rules/13_term-structure-estimation.md, Key concepts (Nelson–Siegel and Svensson (NSB Ch. 3)); Common pitfalls; Tuckman–Serrat, Ch. 3 (Returns, Yields, Spreads, and P&L Attribution)

Q: A curve $y(\tau;\vartheta)$ is fitted to bond prices $\Pi_k$, with model prices $\hat\Pi_k(\vartheta)$, model and market yields $\hat y_k,y_k$ and modified durations $D_k$. Using $\hat\Pi_k-\Pi_k\approx-D_k\Pi_k(\hat y_k-y_k)$, which weights $w_k$ on squared price errors approximate least squares in yields, and what goes wrong without them?
- $w_k=(D_k\Pi_k)^2$; unweighted price errors overweight the short bonds and leave the long end of the curve badly fitted
- $w_k=1/D_k$; unweighted price errors overweight the long bonds and leave the short end of the curve badly fitted
- $w_k=1/\Pi_k^2$; unweighted price errors overweight high-coupon bonds and leave the long end of the curve badly fitted
- $w_k=1/(D_k\Pi_k)^2$; unweighted price errors overweight the long bonds and leave the short end of the curve badly fitted
<!-- YW5zOjM= -->
> Dividing each price error by $D_k\Pi_k$ turns it, to first order, into a yield error, so $\sum_k w_k(\hat\Pi_k-\Pi_k)^2$ with $w_k=1/(D_k\Pi_k)^2$ is least squares in yields. A long bond has a large $D_k$, so the same yield error makes a large price error: unweighted price fits chase the long end and let the short end drift. $1/D_k$ is the square root of the right correction without the price scale; $(D_k\Pi_k)^2$ inverts it. The alternative route is to bootstrap zeros first and fit zero yields.
> Ref: deck class-13, frame "Fitting to bond prices: why weights $\approx1/\text{duration}$"; rules/13_term-structure-estimation.md, Key concepts (Nelson–Siegel and Svensson (NSB Ch. 3)); Nawalkha–Soto–Beliaeva Ch. 3 (Estimation of the Term Structure)

## ns

Q: The Nelson–Siegel forward curve is $f(\tau)=\beta_0+\beta_1e^{-\lambda\tau}+\beta_2\lambda\tau e^{-\lambda\tau}$ and the zero yield is $y(\tau)=\frac1\tau\int_0^\tau f(s)\,ds$. Which loading multiplies $\beta_2$ in $y(\tau)$?
- $\frac{1-e^{-\lambda\tau}}{\lambda\tau}-\lambda\tau e^{-\lambda\tau}$
- $\frac{1-e^{-\lambda\tau}}{\lambda\tau}-e^{-\lambda\tau}$
- $\frac{1-e^{-\lambda\tau}}{\lambda}-\tau e^{-\lambda\tau}$
- $\frac{1-e^{-\lambda\tau}}{\lambda\tau}+e^{-\lambda\tau}$
<!-- YW5zOjE= -->
> By parts, $\int_0^\tau\lambda se^{-\lambda s}ds=\frac{1-e^{-\lambda\tau}}{\lambda}-\tau e^{-\lambda\tau}$; dividing by $\tau$ gives the curvature loading $\frac{1-e^{-\lambda\tau}}{\lambda\tau}-e^{-\lambda\tau}$, a hump that is zero at both ends. The third option is the integral before dividing by $\tau$, so it grows without bound instead of averaging. The first option subtracts the *forward* loading $\lambda\tau e^{-\lambda\tau}$ where the averaged term $e^{-\lambda\tau}$ belongs.
> Ref: deck class-13, frames "Definition: parametric curve families" and "Proof of Proposition 1 (1/2): integrate term by term"; rules/13_term-structure-estimation.md, Key concepts (Nelson–Siegel and Svensson (NSB Ch. 3)); Nawalkha–Soto–Beliaeva Ch. 3 (Estimation of the Term Structure)

Q: In the Nelson–Siegel yield curve $y(\tau)=\beta_0+\beta_1\frac{1-e^{-\lambda\tau}}{\lambda\tau}+\beta_2\Big(\frac{1-e^{-\lambda\tau}}{\lambda\tau}-e^{-\lambda\tau}\Big)$ with $\lambda>0$, what are the limits at the short and long ends?
- $y(0^+)=\beta_0$ and $y(\infty)=\beta_0+\beta_1$
- $y(0^+)=\beta_0+\beta_1+\beta_2$ and $y(\infty)=\beta_0$
- $y(0^+)=\beta_0+\beta_1$ and $y(\infty)=\beta_0$
- $y(0^+)=\beta_0+\beta_1$ and $y(\infty)=\beta_0+\beta_2$
<!-- YW5zOjI= -->
> As $\tau\to0$, $\frac{1-e^{-\lambda\tau}}{\lambda\tau}\to1$ and $e^{-\lambda\tau}\to1$, so the curvature loading tends to $1-1=0$ and $y\to\beta_0+\beta_1$ (the short rate). As $\tau\to\infty$ both loadings vanish and $y\to\beta_0$ (level). Adding $\beta_2$ at the short end forgets that the curvature loading starts at zero, which is what makes $\beta_2$ a pure hump.
> Ref: deck class-13, frames "Proposition 1: the Nelson–Siegel yield curve" and "Proof of Proposition 1 (2/2): the limits"; rules/13_term-structure-estimation.md, Key concepts (Nelson–Siegel and Svensson (NSB Ch. 3)); Nawalkha–Soto–Beliaeva Ch. 3 (Estimation of the Term Structure)
> Similar: rules/13_term-structure-estimation.md, Self-check question 1

Q: A Diebold–Li factor follows $\beta_{t+1}-\mu=\phi(\beta_t-\mu)+\eta_{t+1}$ with $|\phi|<1$ and uncorrelated homoskedastic shocks of variance $\sigma_\eta^2$, $\mathbb E[\eta_{t+k}\mid\mathcal F_t]=0$ for $k\ge1$. Which are the $h$-step conditional mean $\mathbb E_t[\beta_{t+h}]$ and variance $\operatorname{Var}_t[\beta_{t+h}]$?
- $\mu+\phi^h(\beta_t-\mu)$ and $\sigma_\eta^2\frac{1-\phi^{h}}{1-\phi}$
- $\phi^h\beta_t$ and $\sigma_\eta^2\frac{1-\phi^{2h}}{1-\phi^2}$
- $\mu+\phi^h(\beta_t-\mu)$ and $h\,\phi^{2h}\sigma_\eta^2$
- $\mu+\phi^h(\beta_t-\mu)$ and $\sigma_\eta^2\frac{1-\phi^{2h}}{1-\phi^2}$
<!-- YW5zOjM= -->
> Iterating gives $\beta_{t+h}-\mu=\phi^h(\beta_t-\mu)+\sum_{k=1}^h\phi^{h-k}\eta_{t+k}$. The sum has conditional mean zero, and its terms are uncorrelated, so the variance is $\sigma_\eta^2\sum_{j=0}^{h-1}\phi^{2j}=\sigma_\eta^2\frac{1-\phi^{2h}}{1-\phi^2}$, rising to the stationary $\sigma_\eta^2/(1-\phi^2)$. The $\frac{1-\phi^h}{1-\phi}$ sum uses $\phi^j$ where the variance needs $\phi^{2j}$; $\phi^h\beta_t$ drops the mean $\mu$ (it reverts to zero, not to the factor's level). The forecast yield is $\Lambda(\tau)\hat\beta_{t+h|t}$.
> Ref: deck class-13, frames "Diebold–Li: dynamic Nelson–Siegel" and "Proposition 4: $h$-step AR(1) forecast"; rules/13_term-structure-estimation.md, Key concepts (Diebold–Li (2006)); Greenberg Ch. 10 (Time Series)

## kalman

Q: In the state space $\beta_t=c+T\beta_{t-1}+\eta_t$, $\eta_t\sim N(0,Q)$, $y_t=Z\beta_t+\varepsilon_t$, $\varepsilon_t\sim N(0,H)$, the filter has predicted covariance $P_{t|t-1}$. Which gain, updated covariance and innovation covariance are correct?
- $K_t=P_{t|t-1}Z^\top F_t^{-1}$, $P_{t|t}=(I-K_tZ)P_{t|t-1}$, $F_t=ZP_{t|t-1}Z^\top+H$
- $K_t=P_{t|t-1}Z^\top F_t^{-1}$, $P_{t|t}=(I-K_tZ)P_{t|t-1}$, $F_t=ZP_{t|t-1}Z^\top+Q$
- $K_t=ZP_{t|t-1}F_t^{-1}$, $P_{t|t}=(I+K_tZ)P_{t|t-1}$, $F_t=ZP_{t|t-1}Z^\top+H$
- $K_t=F_t^{-1}ZP_{t|t-1}$, $P_{t|t}=(I-K_tZ)P_{t|t-1}$, $F_t=Z^\top P_{t|t-1}Z+H$
<!-- YW5zOjA= -->
> The innovation $v_t=y_t-Za_{t|t-1}$ has covariance $ZP_{t|t-1}Z^\top+H$: state uncertainty mapped into observation space plus measurement noise. The gain is the regression coefficient of the state on the innovation, $P_{t|t-1}Z^\top F_t^{-1}$, and conditioning shrinks the covariance, $(I-K_tZ)P_{t|t-1}$. Putting $Q$ into $F_t$ confuses state noise (already inside $P_{t|t-1}$) with measurement noise.
> Ref: deck class-13, frames "Theorem: the Kalman filter", "Proof (2/2): the update step" and "Lemma: conditioning a Gaussian vector"; rules/13_term-structure-estimation.md, Key concepts (Linear Gaussian state space and the Kalman filter); Särkkä–Svensson, Ch. 6 (6.3 Kalman Filter); Jarrow Ch. 17 (Parameter Estimation)

Q: The state follows a stationary VAR(1), $\beta_t=c+T\beta_{t-1}+\eta_t$, $\eta_t\sim N(0,Q)$, with $\otimes$ the Kronecker product and $\operatorname{vec}$ the column stack. Which initial covariance $P_0$ is the stationary one?
- $\operatorname{vec}P_0=(I+T\otimes T)^{-1}\operatorname{vec}Q$
- $\operatorname{vec}P_0=(I-T\otimes T)\operatorname{vec}Q$
- $\operatorname{vec}P_0=(I-T\otimes T)^{-1}\operatorname{vec}Q$
- $\operatorname{vec}P_0=(I-T^\top T)^{-1}\operatorname{vec}Q$
<!-- YW5zOjI= -->
> Stationarity means $P_0=TP_0T^\top+Q$; applying $\operatorname{vec}(TPT^\top)=(T\otimes T)\operatorname{vec}P$ gives $(I-T\otimes T)\operatorname{vec}P_0=\operatorname{vec}Q$. The non-inverted option multiplies instead of solving; $T^\top T$ is not the vec form of $TPT^\top$.
> Ref: deck class-13, frame "Initialisation at the stationary law"; rules/13_term-structure-estimation.md, Key concepts (Linear Gaussian state space and the Kalman filter); Greenberg Ch. 10 (Time Series)

## shortrate

Q: CIR $dr=\kappa(\theta-r)\,dt+\sigma\sqrt r\,dW$ is sampled every $\Delta$, and $c=\frac{2\kappa}{\sigma^2(1-e^{-\kappa\Delta})}$. Then $2c\,r_{t+\Delta}\mid r_t$ is non-central $\chi^2$ with $\nu$ degrees of freedom and non-centrality $\lambda_{nc}$. Which pair is correct?
- $\nu=2\kappa\theta/\sigma^2$ and $\lambda_{nc}=2c\,r_te^{-\kappa\Delta}$
- $\nu=4\kappa\theta/\sigma^2$ and $\lambda_{nc}=2c\,(r_t-\theta)e^{-\kappa\Delta}$
- $\nu=4\kappa\theta/\sigma^2$ and $\lambda_{nc}=c\,r_te^{-\kappa\Delta}$
- $\nu=4\kappa\theta/\sigma^2$ and $\lambda_{nc}=2c\,r_te^{-\kappa\Delta}$
<!-- YW5zOjM= -->
> The rule gives $\nu=4\kappa\theta/\sigma^2$ and $\lambda_{nc}=2c\,r_te^{-\kappa\Delta}$; the $e^{-\kappa\Delta}$ carries mean reversion of the current rate, and the non-centrality uses $r_t$ itself, not its deviation from $\theta$ (the mean level enters through $\nu$). $2\kappa\theta/\sigma^2$ is the Feller ratio: Feller $2\kappa\theta\ge\sigma^2$ is the same as $\nu\ge2$, which is a different quantity from $\nu$ itself.
> Ref: deck class-13, frames "Theorem: the CIR transition is a scaled non-central $\chi^2$" and "CIR: moments, Feller condition, likelihood"; rules/13_term-structure-estimation.md, Key concepts (CIR); Brigo–Mercurio, Ch. 3 (3.2.3 The Cox, Ingersoll and Ross (CIR) Model); Jarrow Ch. 17 (Parameter Estimation)
> Similar: rules/13_term-structure-estimation.md, Self-check question 3

Q: Exact Vasicek MLE at sampling step $\Delta$ gives the AR(1) slope $\hat b\in(0,1)$ of $r_{i}$ on $r_{i-1}$, with standard error $\mathrm{se}(\hat b)$, and $\hat\kappa=-\ln\hat b/\Delta$ for the mean-reversion speed. Which delta-method standard error of $\hat\kappa$, and which finite-sample bias, are correct?
- $\mathrm{se}(\hat\kappa)\approx\mathrm{se}(\hat b)/\Delta$; $\hat b$ is biased down in finite samples, so $\hat\kappa$ is biased up
- $\mathrm{se}(\hat\kappa)\approx\mathrm{se}(\hat b)/(\hat b\Delta)$; $\hat b$ is biased down in finite samples, so $\hat\kappa$ is biased up
- $\mathrm{se}(\hat\kappa)\approx\mathrm{se}(\hat b)/(\hat b\Delta)$; $\hat b$ is biased up in finite samples, so $\hat\kappa$ is biased down
- $\mathrm{se}(\hat\kappa)\approx\hat b\,\mathrm{se}(\hat b)\,\Delta$; $\hat b$ is biased down in finite samples, so $\hat\kappa$ is biased up
<!-- YW5zOjE= -->
> With $g(b)=-\ln b/\Delta$, $g'(b)=-1/(b\Delta)$, so $\mathrm{se}(\hat\kappa)\approx\mathrm{se}(\hat b)/(\hat b\Delta)$. The OLS autoregressive slope is biased down (Hurwicz/Kendall, about $-(1+3b)/n$), and $-\ln b$ is decreasing, so $\hat\kappa$ is biased up; near a unit root the normal approximation is poor. Dropping $\hat b$ treats $\ln$ as linear; multiplying by $\Delta$ inverts the chain rule. With the span $n\Delta$ fixed, sampling more often does not shrink $\mathrm{se}(\hat\kappa)$: span, not frequency, identifies $\kappa$.
> Ref: deck class-13, frames "Standard errors and the bias of $\hat\kappa$" and "Worked example 6: uncertainty"; rules/13_term-structure-estimation.md, Key concepts (Vasicek); Common pitfalls; Jarrow Ch. 17 (Parameter Estimation)

Q: In the one-factor Gaussian short-rate model (Vasicek or Hull–White) with reversion speed $\kappa$ and short-rate volatility $\sigma$, bond prices satisfy $\ln P(t,T)=\ln A(T-t)-B(T-t)\,r_t$ with $B(\tau)=(1-e^{-\kappa\tau})/\kappa$. What is the $dW^{\mathbb Q}$ coefficient of the instantaneous forward $f(t,T)=-\partial_T\ln P(t,T)$, and what does $\kappa$ control?
- $\sigma e^{-\kappa(T-t)}$, so $\kappa$ sets how fast forward-rate volatilities decay with maturity
- $\sigma B(T-t)$, so forward-rate volatilities rise with maturity toward the level $\sigma/\kappa$
- $\sigma$ at every maturity, so $\kappa$ moves only the drift of forwards and not their volatility
- $\sigma e^{-2\kappa(T-t)}$, so $\kappa$ sets how fast forward-rate variances decay with maturity
<!-- YW5zOjA= -->
> Only $r_t$ is random in $f(t,T)=-\partial_T\ln A(T-t)+B'(T-t)\,r_t$, and $B'(\tau)=e^{-\kappa\tau}$, so the forward's volatility is $\sigma e^{-\kappa(T-t)}$. Rebonato's point: risk-neutral mean reversion is the model's lever for a *decaying* term structure of forward-rate volatilities, the shape caplet prices show beyond the first year or two, not a statement about the historical drift. $\sigma B(\tau)$ is the volatility of the *zero yield times maturity*, $\tau\,y$, not of the forward; a squared exponential would be a variance.
> Ref: deck class-13, frames "Rebonato Ch. 18: what mean reversion is for", "Forward-rate volatility for several reversion speeds" and "Rebonato 18.3: a common fallacy"; rules/13_term-structure-estimation.md, Key concepts (Hull–White); Rebonato, Volatility and Correlation, Ch. 18; Brigo–Mercurio, Ch. 3 (3.6 Volatility Structures in One-Factor Short-Rate Models)
