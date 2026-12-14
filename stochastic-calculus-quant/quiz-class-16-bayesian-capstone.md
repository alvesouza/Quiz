---
quiz: "Class 16 — Bayesian calibration and filtering: derivations"
tags:
  foundations: "Foundations: Bayes and MCMC convergence"
  mcmc: "Metropolis–Hastings and Gibbs"
  pf: "Particle filters and PMMH"
  diag: "Diagnostics and posterior prediction"
---

## foundations

Q: Parameters $\vartheta\in\Theta$ have prior density $p(\vartheta)$ and the data $y$ have likelihood $L(\vartheta)=p(y\mid\vartheta)$. Which statement of Bayes' theorem, with its hypothesis and its consequence for MCMC, is correct?
- $p(\vartheta\mid y)=L(\vartheta)p(\vartheta)/p(y)$ provided $0<p(y)=\int_\Theta Lp\,d\vartheta<\infty$, which an improper prior may break; samplers need it only up to $p(y)$
- $p(\vartheta\mid y)=L(\vartheta)p(\vartheta)/p(y)$ for any prior, proper or not, since dividing by $p(y)$ always gives a proper density; samplers need the exact value of $p(y)$
- $p(\vartheta\mid y)=L(\vartheta)/p(y)$ provided the prior is flat, which makes the prior choice irrelevant to the inference; samplers need the posterior only up to $p(y)$
- $p(\vartheta\mid y)=p(\vartheta)\,p(y)/L(\vartheta)$ provided $L>0$ everywhere on $\Theta$; samplers need the posterior only up to the multiplicative constant $L$
<!-- YW5zOjA= -->
> The joint density of $(\vartheta,y)$ is $L(\vartheta)p(\vartheta)$ and its $y$-marginal is $p(y)$; the posterior is joint over marginal, which needs $p(y)$ finite and positive. A flat prior on an unbounded parameter (e.g. $\kappa\in\mathbb R$) can make $p(y)$ infinite, so the "posterior" is improper. Because MH, Gibbs and PMMH use only ratios $\pi(\vartheta')/\pi(\vartheta)$, the unknown $p(y)$ cancels. A flat prior is still a prior choice (on a given scale), not its absence.
> Ref: deck class-16, frames "Theorem: Bayes' theorem for densities" and "Definition: posterior summaries and the predictive"; rules/16_bayesian-capstone.md, Key concepts (Bayes); Greenberg Part II; Särkkä–Svensson, Ch. 2 (Bayesian Inference)

Q: A Markov chain $(\vartheta_t)$ has invariant law $\pi$, $\bar g_S=\frac1S\sum_{t\le S}g(\vartheta_t)$ estimates $\mathbb E_\pi g$, $\sigma_g^2=\operatorname{Var}_\pi g$ and $\rho_k$ are the stationary autocorrelations of $g(\vartheta_t)$. Which statement of the ergodic theorem and the MCMC central limit theorem, with their hypotheses, is correct?
- Invariance of $\pi$ alone gives $\bar g_S\to\mathbb E_\pi g$ from any start; a CLT then holds with variance $\sigma_g^2/S$, exactly as for i.i.d. draws from $\pi$
- Irreducibility and aperiodicity give $\bar g_S\to\mathbb E_\pi g$ from any start; the CLT then needs nothing more, with the variance $\sigma_g^2(1+\sum_k\rho_k)/S$
- Irreducibility and aperiodicity give $\bar g_S\to\mathbb E_\pi g$ only from a start drawn from $\pi$ itself; a CLT then holds with the variance $\sigma_g^2/S$
- Irreducible, aperiodic (Harris) chains give $\bar g_S\to\mathbb E_\pi g$ from any start; geometric ergodicity plus moments give a CLT with variance $\sigma_g^2\tau/S$
<!-- YW5zOjM= -->
> The ergodic theorem needs $\pi$-invariance *and* irreducibility and aperiodicity (Harris recurrence on continuous spaces): then the start does not matter, which is what justifies discarding a warm-up rather than starting in $\pi$. The CLT needs more, geometric ergodicity with $\mathbb E_\pi|g|^{2+\delta}<\infty$ (or reversibility with a finite variance), and its variance carries the inefficiency factor $\tau=1+2\sum_{k\ge1}\rho_k$, counting lags $\pm k$; hence $\text{ESS}=S/\tau$. A reducible chain can have many invariant laws, and a periodic one oscillates.
> Ref: deck class-16, frames "Definition: irreducible, aperiodic; Greenberg's convergence theorems" and "Theorem: ergodic theorem and the MCMC central limit theorem"; rules/16_bayesian-capstone.md, Key concepts (Diagnostics); Greenberg Ch. 6 (Basics of Markov Chains), Ch. 7 (7.3)

## mcmc

Q: Data $y_1,\dots,y_T$ are i.i.d. $N(\theta_1,\theta_2^{-1})$ with known precision $\theta_2$, the prior is $\theta_1\sim N(\underline\mu,\underline h^{-1})$, $\bar y$ is the sample mean and $h=T\theta_2$. Which posterior of $\theta_1$, and which predictive variance of a new draw $\tilde y$, are correct?
- $\theta_1\mid y\sim N\Big(\frac{\underline h\,\underline\mu+h\bar y}{\underline h+h},\frac1{\underline h+h}\Big)$ and $\operatorname{Var}(\tilde y\mid y)=\frac1{\underline h+h}+\frac1{\theta_2}$
- $\theta_1\mid y\sim N\Big(\frac{\underline h\,\underline\mu+h\bar y}{\underline h+h},\frac1{\underline h+h}\Big)$ and $\operatorname{Var}(\tilde y\mid y)=\frac1{\theta_2}$, the shock variance alone
- $\theta_1\mid y\sim N\Big(\frac{\underline\mu+\bar y}{2},\frac1{\underline h}+\frac1h\Big)$ and $\operatorname{Var}(\tilde y\mid y)=\frac1{\underline h}+\frac1h+\frac1{\theta_2}$
- $\theta_1\mid y\sim N\Big(\frac{h\,\underline\mu+\underline h\bar y}{\underline h+h},\frac1{\underline h+h}\Big)$ and $\operatorname{Var}(\tilde y\mid y)=\frac1{\underline h+h}+\frac1{\theta_2}$
<!-- YW5zOjA= -->
> Completing the square in $\theta_1$: precisions add, $\bar h=\underline h+h$, and the mean is the precision-weighted average of the prior mean and $\bar y$; as $T\to\infty$ the data weight $h/\bar h\to1$. A new draw is $\tilde y=\theta_1+\varepsilon$ with independent parts, so its predictive variance is parameter uncertainty $\bar h^{-1}$ plus shock variance $\theta_2^{-1}$. Plugging in a point estimate keeps only $\theta_2^{-1}$, which is why plug-in bands are too narrow. Swapping the weights trusts the noisier source; adding variances is the marginal law of $\bar y$, not the posterior.
> Ref: deck class-16, frames "Theorem: normal–normal conjugacy (KPT Exercise 2.3)" and "Proof of normal–normal conjugacy (2/2): marginal and predictive"; rules/16_bayesian-capstone.md, Key concepts (Bayes; Posterior-predictive pricing); Koop–Poirier–Tobias, Exercise 2.3

Q: The Vasicek AR(1) form $y=X\beta+\epsilon$ ($y_t=r_{t+\Delta}$, $x_t=(1,r_t)^\top$, $\beta=(a,b)^\top$, $n$ observations, $\epsilon\sim N(0,s^2I)$) has prior $s^2\sim\text{IG}(\alpha_0,\delta_0)$. Which is the Gibbs full conditional of $s^2$?
- $s^2\mid\beta,y\sim\text{IG}\big(\alpha_0+n,\ \delta_0+\tfrac12(y-X\beta)^\top(y-X\beta)\big)$
- $s^2\mid\beta,y\sim\text{IG}\big(\alpha_0+\tfrac n2,\ \delta_0+\tfrac1{2s^2}(y-X\beta)^\top(y-X\beta)\big)$
- $s^2\mid\beta,y\sim\text{IG}\big(\alpha_0+\tfrac n2,\ \delta_0+\tfrac12(y-X\beta)^\top(y-X\beta)\big)$
- $s^2\mid\beta,y\sim\text{IG}\big(\alpha_0+\tfrac n2,\ \delta_0+\tfrac12(y-X\beta_0)^\top(y-X\beta_0)\big)$
<!-- YW5zOjI= -->
> The Gaussian likelihood is $\propto(s^2)^{-n/2}\exp\{-\frac{1}{2s^2}(y-X\beta)^\top(y-X\beta)\}$; times the IG kernel $(s^2)^{-\alpha_0-1}e^{-\delta_0/s^2}$ it adds $n/2$ to the shape and half the residual sum of squares to the scale. Adding $n$ double-counts the shape; the scale cannot contain $s^2$, the variable being drawn; residuals at the prior mean $\beta_0$ ignore the current $\beta$ draw.
> Ref: deck class-16, frames "Theorem: the normal linear regression under a conditionally conjugate prior", "Proof of the full conditionals" and "Gibbs for Vasicek, and data augmentation for coarse data"; rules/16_bayesian-capstone.md, Key concepts (Gibbs); Greenberg Ch. 7 (Simulation by MCMC Methods); Koop–Poirier–Tobias 11.3
> Similar: rules/16_bayesian-capstone.md, Self-check question 2

Q: In the Vasicek AR(1) regression $y=X\beta+\epsilon$, $\epsilon\sim N(0,s^2I)$, the prior is $\beta\sim N(\beta_0,B_0)$. Given $s^2$, which posterior $\beta\mid s^2,y\sim N(\beta_1,B_1)$ is correct?
- $B_1=\big(B_0+s^2(X^\top X)^{-1}\big)$ and $\beta_1=B_1\big(B_0^{-1}\beta_0+X^\top y/s^2\big)$
- $B_1=\big(B_0^{-1}+X^\top X/s^2\big)^{-1}$ and $\beta_1=B_1\big(B_0^{-1}\beta_0+X^\top y/s^2\big)$
- $B_1=\big(B_0^{-1}+X^\top X/s^2\big)^{-1}$ and $\beta_1=B_1\big(\beta_0+X^\top y\big)/s^2$
- $B_1=\big(B_0^{-1}+s^2X^\top X\big)^{-1}$ and $\beta_1=B_1\big(B_0^{-1}\beta_0+s^2X^\top y\big)$
<!-- YW5zOjE= -->
> Completing the square in $\beta$: precisions add ($B_0^{-1}+X^\top X/s^2$), and the mean is the precision-weighted combination of prior mean and data. Adding covariances instead of precisions is the classic slip; multiplying by $s^2$ instead of dividing treats it as a precision; the third option drops the weights. Each draw maps to $\kappa=-\ln b/\Delta$, $\theta=a/(1-b)$, $\sigma^2=2\kappa s^2/(1-b^2)$.
> Ref: deck class-16, frames "Theorem: the normal linear regression under a conditionally conjugate prior" and "Proof of the full conditionals"; rules/16_bayesian-capstone.md, Key concepts (Gibbs); Greenberg Ch. 7 (Simulation by MCMC Methods); Koop–Poirier–Tobias 11.3
> Similar: rules/16_bayesian-capstone.md, Self-check question 2

Q: A random-walk Metropolis chain targets $\pi=N(0,1)$ with proposals $\vartheta'=\vartheta+sZ$, $Z\sim N(0,1)$, and runs in stationarity. Which is the mean acceptance probability $A(s)=\mathbb E\min\{1,\pi(\vartheta')/\pi(\vartheta)\}$, and how does it behave in the step size $s$?
- $A(s)=\frac2\pi\arctan\frac s2$, rising from 0 toward 1 as the step $s$ grows
- $A(s)=\frac2\pi\arctan\frac1s$, falling from 1 toward 0 as the step $s$ grows
- $A(s)=\frac1\pi\arctan\frac2s$, falling from $\frac12$ toward 0 as the step $s$ grows
- $A(s)=\frac2\pi\arctan\frac2s$, falling from 1 toward 0 as the step $s$ grows
<!-- YW5zOjM= -->
> By symmetry $A=2\Pr(\pi(X)>\pi(X'))$ with $X'\sim\pi$, $X=X'+sZ$, i.e. $U=sZ$ and $V=2X'+sZ$ of opposite signs; they are centred bivariate normal with correlation $c=s/\sqrt{4+s^2}$, and the orthant probability gives $A=1-\frac2\pi\arcsin c=\frac2\pi\arctan\frac2s$. Tiny steps are almost always accepted but barely move; huge steps are almost always rejected; both give high autocorrelation, so $s$ is tuned for a moderate rate. An acceptance that rises with $s$ inverts the trade-off.
> Ref: deck class-16, frames "Proposition: random-walk acceptance rate on $N(0,1)$" and "Acceptance versus step size"; rules/16_bayesian-capstone.md, Key concepts (Metropolis–Hastings (Greenberg Ch. 7; KPT 11.3)); Greenberg Ch. 7

Q: A Gibbs sampler targets $(\theta_1,\theta_2)\sim N\big(0,\begin{psmallmatrix}1&\rho\\\rho&1\end{psmallmatrix}\big)$, $|\rho|<1$, drawing $\theta_1\mid\theta_2$ and then $\theta_2\mid\theta_1$ each sweep. Which process does the chain of $\theta_1$ follow, and which inefficiency factor $\tau=1+2\sum_{k\ge1}\rho_k$ results?
- An AR(1) with coefficient $\rho^2$ and stationary law $N(0,1)$, so $\tau=\frac{1+\rho^2}{1-\rho^2}$
- An AR(1) with coefficient $\rho$ and stationary law $N(0,1)$, so $\tau=\frac{1+\rho}{1-\rho}$
- An AR(1) with coefficient $\rho^2$ and stationary law $N(0,1-\rho^2)$, so $\tau=\frac1{1-\rho^2}$
- I.i.d. draws from $N(0,1)$, since each full conditional is sampled exactly, so $\tau=1$ for all $\rho$
<!-- YW5zOjA= -->
> The conditionals are $\theta_1\mid\theta_2\sim N(\rho\theta_2,1-\rho^2)$ and symmetrically, so one sweep gives $\theta_1^{(r+1)}=\rho^2\theta_1^{(r)}+$ noise of variance $(1-\rho^2)(1+\rho^2)=1-\rho^4$; the stationary variance is $(1-\rho^4)/(1-\rho^4)=1$ and the autocorrelations are $\rho^{2k}$, so $\tau=\frac{1+\rho^2}{1-\rho^2}$ (9.5 at $\rho=0.9$, about 1000 at $0.999$). Exact conditional draws do not make the chain i.i.d.: Gibbs moves along the axes and crawls along a thin ridge. Remedy: block correlated parameters or reparametrise.
> Ref: deck class-16, frames "Proposition: Gibbs on a correlated normal mixes like an AR(1)" and "Worked example 5: Gibbs on a correlated posterior (KPT 11.7; L16 Q5)"; rules/16_bayesian-capstone.md, Key concepts (Gibbs); Koop–Poirier–Tobias, Exercise 11.7

## pf

Q: In the SV model $y_t=e^{h_t/2}\varepsilon_t$, $h_t=\mu+\phi(h_{t-1}-\mu)+\sigma_\eta\eta_t$, a bootstrap filter propagates $N$ particles $h_t^{(i)}$; $N(x;m,v)$ is the normal density with mean $m$ and variance $v$. Which weight and log-likelihood estimate are correct?
- $w_t^{(i)}=N\big(y_t;0,e^{h_t^{(i)}/2}\big)$ and $\ln\hat p=\sum_t\ln\big(\frac1N\sum_iw_t^{(i)}\big)$
- $w_t^{(i)}=N\big(y_t;0,e^{h_t^{(i)}}\big)$ and $\ln\hat p=\frac1N\sum_i\sum_t\ln w_t^{(i)}$
- $w_t^{(i)}=N\big(h_t^{(i)};\mu,\sigma_\eta^2\big)$ and $\ln\hat p=\sum_t\ln\big(\frac1N\sum_iw_t^{(i)}\big)$
- $w_t^{(i)}=N\big(y_t;0,e^{h_t^{(i)}}\big)$ and $\ln\hat p=\sum_t\ln\big(\frac1N\sum_iw_t^{(i)}\big)$
<!-- YW5zOjM= -->
> Given $h_t$, $y_t\sim N(0,e^{h_t})$: $e^{h_t/2}$ is the standard deviation, not the variance. Each likelihood increment $p(y_t\mid y_{1:t-1})$ is approximated by the *average* weight, and the log-likelihood sums the logs of those averages. Averaging log-weights computes something else (a lower, biased quantity); weighting by the state transition uses the proposal as if it were the observation density.
> Ref: deck class-16, frames "A stochastic-volatility model needs a filter" and "The bootstrap particle filter"; rules/16_bayesian-capstone.md, Key concepts (Stochastic volatility model and the bootstrap particle filter); Särkkä–Svensson, Ch. 11 (11.5 Particle Filter); Greenberg Ch. 10 (Time Series)

Q: A state-space model has transition density $f(x_t\mid x_{t-1})$, measurement density $g(y_t\mid x_t)$ and filtering densities $p_t(x_t)=p(x_t\mid y_{1:t})$. Which predict–update recursion and likelihood factorisation are correct?
- $p(x_t\mid y_{1:t-1})=\int f(x_t\mid x_{t-1})p_{t-1}(x_{t-1})dx_{t-1}$, $p_t\propto g(y_t\mid x_t)p(x_t\mid y_{1:t-1})$, $p(y_{1:T})=\prod_tg(y_t\mid\hat x_t)$ at filtered means $\hat x_t$
- $p(x_t\mid y_{1:t-1})=\int f(x_t\mid x_{t-1})p_{t-1}(x_{t-1})dx_{t-1}$, $p_t\propto g(y_t\mid x_t)p(x_t\mid y_{1:t-1})$, $p(y_{1:T})=\prod_tp(y_t\mid y_{1:t-1})$
- $p(x_t\mid y_{1:t-1})=\int g(y_t\mid x_t)p_{t-1}(x_{t-1})dx_{t-1}$, $p_t\propto f(x_t\mid x_{t-1})p(x_t\mid y_{1:t-1})$, $p(y_{1:T})=\prod_tp(y_t\mid y_{1:t-1})$
- $p(x_t\mid y_{1:t-1})=\int f(x_t\mid x_{t-1})p_{t-1}(x_{t-1})dx_{t-1}$, $p_t\propto g(y_t\mid x_t)p(x_t\mid y_{1:t-1})$, $p(y_{1:T})=\prod_t\int g(y_t\mid x_t)p_t(x_t)dx_t$
<!-- YW5zOjE= -->
> Predict is Chapman–Kolmogorov, using that $x_t$ is independent of $y_{1:t-1}$ given $x_{t-1}$; update is Bayes with the predicted density as prior and $g$ as likelihood, using that $y_t$ is independent of the past given $x_t$; the factorisation is the chain rule, each factor being $\int g\,p(x_t\mid y_{1:t-1})dx_t$ under the *predicted*, not the filtered, density. Plugging in $\hat x_t$ ignores state uncertainty. Linear Gaussian $f,g$ give the Kalman filter; otherwise particles approximate $p_t$, and the average weight estimates each factor.
> Ref: deck class-16, frames "Theorem: the filtering recursion" and "The bootstrap particle filter"; rules/16_bayesian-capstone.md, Key concepts (Stochastic volatility model and the bootstrap particle filter); Särkkä–Svensson, Ch. 6 (6.2 Bayesian Filtering Equations)

## diag

Q: In stationarity an MCMC output series $g(\vartheta_t)$ has autocorrelations $\rho_k=\rho^k$ with $|\rho|<1$ and posterior standard deviation $\sigma_g$, and $S$ draws are kept. Which inefficiency factor $\tau=1+2\sum_{k\ge1}\rho_k$, effective sample size (ESS) and Monte Carlo standard error (MCSE) of the mean are correct?
- $\tau=\frac{1+\rho^2}{1-\rho^2}$, $\text{ESS}=S\frac{1-\rho^2}{1+\rho^2}$ and $\text{MCSE}=\sigma_g/\sqrt{\text{ESS}}$
- $\tau=\frac{1+\rho}{1-\rho}$, $\text{ESS}=S\frac{1+\rho}{1-\rho}$ and $\text{MCSE}=\sigma_g/\sqrt{\text{ESS}}$
- $\tau=\frac{1+\rho}{1-\rho}$, $\text{ESS}=S\frac{1-\rho}{1+\rho}$ and $\text{MCSE}=\sigma_g/\sqrt{\text{ESS}}$
- $\tau=\frac{1+\rho}{1-\rho}$, $\text{ESS}=S\frac{1-\rho}{1+\rho}$ and $\text{MCSE}=\sigma_g/\text{ESS}$
<!-- YW5zOjI= -->
> The geometric series gives $1+2\sum_{k\ge1}\rho^k=1+\frac{2\rho}{1-\rho}=\frac{1+\rho}{1-\rho}$; $\text{ESS}=S/\tau$ and $\text{MCSE}=\sigma_g/\sqrt{\text{ESS}}$. With $S=10{,}000$ and $\rho=0.9$, ESS is about 526. The $\rho^2$ version belongs to Gibbs on a correlated normal, whose autocorrelations are $\rho^{2k}$; multiplying $S$ by $\tau$ makes autocorrelation add information; dividing by ESS instead of its square root confuses a standard error with a variance.
> Ref: deck class-16, frames "Proposition: the inefficiency factor of an AR(1)-type chain" and "ESS, MCSE, and what a trace tells you"; rules/16_bayesian-capstone.md, Key concepts (Diagnostics); Greenberg Ch. 7
