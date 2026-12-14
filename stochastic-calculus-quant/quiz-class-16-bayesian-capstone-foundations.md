---
quiz: "Class 16 — Bayesian calibration and filtering: foundations"
tags:
  foundations: "Foundations: problem, conditions, result"
  formal-setup: "Formal setup: space, filtration, model, claim"
  conditions: "Solution conditions: no-arbitrage, martingale, replication"
  assumptions: "Assumptions and what they buy"
  formal-results: "Formal results: theorems with hypotheses"
  empirics: "Estimation and empirical tests"
---

## foundations

Q: A posterior $\pi(\vartheta)\propto L(\vartheta)p(\vartheta)$, with likelihood $L$ and prior $p$, is sampled by Metropolis–Hastings with proposal density $q(\vartheta'\mid\vartheta)$ and transition kernel $K(\vartheta,\vartheta')=q(\vartheta'\mid\vartheta)\alpha(\vartheta,\vartheta')$ for $\vartheta'\neq\vartheta$. Which acceptance probability, and which argument that the chain samples $\pi$, are correct?
- $\alpha=\min\{1,\frac{\pi(\vartheta')}{\pi(\vartheta)}\}$ for any proposal $q$, symmetric or not; detailed balance then makes $\pi$ invariant, and convergence then needs no other condition at all
- $\alpha=\min\{1,\frac{\pi(\vartheta')q(\vartheta'\mid\vartheta)}{\pi(\vartheta)q(\vartheta\mid\vartheta')}\}$; detailed balance makes $\pi$ invariant, and irreducibility with aperiodicity gives convergence
- $\alpha=\min\{1,\frac{\pi(\vartheta')q(\vartheta\mid\vartheta')}{\pi(\vartheta)q(\vartheta'\mid\vartheta)}\}$; detailed balance makes $\pi$ invariant, which alone gives convergence from any start
- $\alpha=\min\{1,\frac{\pi(\vartheta')q(\vartheta\mid\vartheta')}{\pi(\vartheta)q(\vartheta'\mid\vartheta)}\}$; detailed balance makes $\pi$ invariant, and irreducibility with aperiodicity gives convergence
<!-- YW5zOjM= -->
> With this $\alpha$, $\pi(\vartheta)K(\vartheta,\vartheta')=\min\{\pi(\vartheta)q(\vartheta'\mid\vartheta),\pi(\vartheta')q(\vartheta\mid\vartheta')\}$, symmetric in the two states: detailed balance. Integrating over $\vartheta$ shows $\pi$ is invariant, and irreducibility plus aperiodicity make the chain converge to it; invariance alone does not. Only the ratio $\pi(\vartheta')/\pi(\vartheta)$ enters, so the unknown $p(y)$ cancels. Dropping $q$ is valid only for a symmetric (random-walk) proposal; the inverted proposal ratio breaks detailed balance.
> Ref: deck class-16, frames "The Metropolis–Hastings algorithm", "Theorem: Metropolis–Hastings is reversible" and "Proposition: detailed balance implies invariance"; rules/16_bayesian-capstone.md, Key concepts (Metropolis–Hastings (Greenberg Ch. 7; KPT 11.3)); Greenberg Ch. 6–7; Koop–Poirier–Tobias 11.3

Q: In the stochastic-volatility model $y_t=e^{h_t/2}\varepsilon_t$, $h_t=\mu+\phi(h_{t-1}-\mu)+\sigma_\eta\eta_t$ with $\varepsilon_t,\eta_t$ i.i.d. $N(0,1)$, a bootstrap particle filter with $N$ particles returns $\hat L(\vartheta)$ for the likelihood $L(\vartheta)$ of $y_{1:T}$ given $\vartheta=(\mu,\phi,\sigma_\eta)$, and particle-marginal MH (PMMH) uses $\hat L$ in the MH ratio. Which statement is correct?
- $\ln\hat L$ is unbiased for $\ln L$; PMMH then targets the exact posterior provided the $\hat L$ of the current state is re-estimated every iteration
- $\hat L$ is unbiased for $L$; PMMH then targets the exact posterior provided the $\hat L$ of the current state is kept and never re-estimated
- $\hat L$ is unbiased for $L$; PMMH then targets the exact posterior provided the $\hat L$ of the current state is re-estimated every iteration
- $\hat L$ is unbiased for $L$; PMMH then targets the posterior only approximately, with an error that vanishes as $N\to\infty$ at fixed $T$
<!-- YW5zOjE= -->
> The pseudo-marginal argument works on the extended space of parameters and filter random numbers: because $\hat L$ is unbiased, the marginal of the chain in $\vartheta$ is the exact posterior for any $N$, provided the estimate attached to the current state is carried along. Re-estimating it each iteration changes the target and makes the chain look better than it is. Unbiasedness holds for $\hat L$, not for $\ln\hat L$, which is biased downward; $N$ affects mixing, not the target.
> Ref: deck class-16, frames "Theorem: PMMH targets the exact posterior", "Proof that PMMH targets $p(\vartheta\mid y)$" and "Choosing $N$: the variance of $\ln\hat p$"; rules/16_bayesian-capstone.md, Key concepts (PMMH (particle-marginal MH)); Common pitfalls; Särkkä–Svensson, Ch. 16 (16.2 Computational Methods for Parameter Estimation)

## formal-setup

Q: Parameters $\vartheta$ of a short-rate model have prior $p(\vartheta)$ and likelihood $p(y\mid\vartheta)$ for the observed rates $y$; $\tilde y$ is a future quantity such as a 1-year rate or an exotic price. Which pair of definitions is correct?
- $p(\vartheta\mid y)=p(y\mid\vartheta)p(\vartheta)$ exactly; $p(\tilde y\mid y)=p(\tilde y\mid\hat\vartheta)$ at the posterior mode $\hat\vartheta$, one draw of $\tilde y$ per data point
- $p(\vartheta\mid y)\propto p(y\mid\vartheta)p(\vartheta)$; $p(\tilde y\mid y)=\int p(\tilde y\mid\vartheta)p(\vartheta)\,d\vartheta$, one draw of $\tilde y$ per draw from the prior
- $p(\vartheta\mid y)\propto p(y\mid\vartheta)p(\vartheta)$; $p(\tilde y\mid y)=\int p(\tilde y\mid\vartheta)p(\vartheta\mid y)\,d\vartheta$, one draw of $\tilde y$ per posterior draw
- $p(\vartheta\mid y)\propto p(y\mid\vartheta)p(\vartheta)$; $p(\tilde y\mid y)=p(\tilde y\mid\bar\vartheta)$ at the posterior mean $\bar\vartheta$, one draw of $\tilde y$ in total
<!-- YW5zOjI= -->
> Bayes gives the posterior up to the constant $p(y)$, which MCMC never needs. The posterior predictive averages the model's forecast over parameter uncertainty, so it is approximated by one draw of $\tilde y$ per posterior draw. Integrating against the prior gives the prior predictive, which ignores the data; plugging in a mode or mean discards exactly the parameter uncertainty the Bayesian calibration was meant to carry into prices; equality without $p(y)$ is not a density.
> Ref: deck class-16, frames "Theorem: Bayes' theorem for densities" and "Definition: posterior summaries and the predictive"; rules/16_bayesian-capstone.md, Key concepts (Bayes); Greenberg Part II; Koop–Poirier–Tobias Ch. 11

Q: Daily log-returns $y_t$ are modelled with a latent log-variance $h_t$ with mean $\mu$, persistence $\phi$ ($|\phi|<1$) and volatility $\sigma_\eta$, and shocks $\varepsilon_t,\eta_t$ i.i.d. $N(0,1)$. Which measurement and transition equations, and which statement about the likelihood, are correct?
- $y_t=e^{h_t/2}\varepsilon_t$, $h_t=\mu+\phi(h_{t-1}-\mu)+\sigma_\eta\eta_t$; the measurement is non-linear in $h_t$, so the likelihood is a $T$-fold integral
- $y_t=h_t+\varepsilon_t$, $h_t=\mu+\phi(h_{t-1}-\mu)+\sigma_\eta\eta_t$; the model is then linear Gaussian, so a Kalman filter gives the exact Gaussian likelihood
- $y_t=e^{h_t/2}\varepsilon_t$, $h_t=\mu+\phi(h_{t-1}-\mu)+\sigma_\eta\eta_t$; the transition is linear Gaussian, so a Kalman filter gives the exact Gaussian likelihood
- $y_t=e^{h_t}\varepsilon_t$, $h_t=\mu+\phi h_{t-1}+\sigma_\eta\eta_t$; the measurement is non-linear in $h_t$, so the likelihood is a $T$-fold integral
<!-- YW5zOjA= -->
> With $h_t$ the log-variance, the return's standard deviation is $e^{h_t/2}$, and the AR(1) is centred at $\mu$. The graph is the Class 13 state-space graph, but the measurement is non-linear and non-Gaussian in $h_t$, so Kalman is no longer exact: the likelihood $\int\prod_tp(y_t\mid h_t)p(h_t\mid h_{t-1})\,dh_{0:T}$ is a $T$-dimensional integral, estimated by a particle filter. A linear transition alone is not enough for Kalman; $e^{h_t}$ treats $h_t$ as log-volatility and the uncentred AR(1) changes $\mu$'s meaning.
> Ref: deck class-16, frames "Definition: state-space (hidden Markov) model" and "A stochastic-volatility model needs a filter"; rules/16_bayesian-capstone.md, Key concepts (Stochastic volatility model and the bootstrap particle filter); Greenberg Ch. 10 (Time Series); Särkkä–Svensson, Ch. 5 (Modeling with State Space Models)

## conditions

Q: A posterior density $\pi_\kappa(\kappa)$ is specified for a mean-reversion speed $\kappa>0$, but a random-walk MH chain runs on $\phi=\ln\kappa$. Which target must the chain use, and what happens if the correction is omitted?
- $\pi_\phi(\phi)=\pi_\kappa(e^\phi)$, as a change of variable leaves the density unchanged; no correction exists, since the log scale only changes the proposal
- $\pi_\phi(\phi)=\pi_\kappa(e^\phi)e^\phi$, i.e. add $\ln\kappa$ to the log target; omitting it silently changes the prior, tilting it toward small $\kappa$
- $\pi_\phi(\phi)=\pi_\kappa(e^\phi)e^{-\phi}$, i.e. subtract $\ln\kappa$ from the log target; omitting it tilts the prior toward large values of $\kappa$
- $\pi_\phi(\phi)=\pi_\kappa(e^\phi)e^\phi$, i.e. add $\ln\kappa$ to the log target; omitting it changes only the acceptance rate, never the target
<!-- YW5zOjE= -->
> A density transforms with the Jacobian: $\pi_\phi(\phi)=\pi_\kappa(e^\phi)\,|d\kappa/d\phi|=\pi_\kappa(e^\phi)e^\phi$, so the log target gains $+\phi=\ln\kappa$ (for $\rho=\tanh\psi$, $+\ln(1-\tanh^2\psi)$). Dropping it samples a different distribution, equivalent to a prior shifted toward small $\kappa$; it is not a tuning issue. The exception the course notes: a normal prior placed directly on $\phi$ needs no Jacobian, because the prior is already on that scale.
> Ref: deck class-16, frame "Reparametrise, and keep the Jacobian"; rules/16_bayesian-capstone.md, Key concepts (Metropolis–Hastings: unconstrained scale and log-Jacobian); Greenberg Ch. 7

Q: A Gibbs sampler for a posterior $\pi(\vartheta_1,\vartheta_2)$ updates each block by an exact draw from its full conditional, $\pi(\vartheta_1\mid\vartheta_2)$ and then $\pi(\vartheta_2\mid\vartheta_1)$. Which statement about why the sweep leaves $\pi$ invariant, and about when the sampler mixes poorly, is correct?
- Each block update is a random-walk MH step that is always accepted; the sampler mixes poorly only for multimodal posteriors, never for correlated normals
- Each block update is an independence MH step with acceptance $\frac12$ on average; the sampler mixes poorly when the full conditionals are far from normal
- No invariance argument is needed, as exact conditional draws are i.i.d. from $\pi$; strong correlation between the blocks lengthens only the burn-in
- Each block update is an MH step whose proposal is the full conditional, so acceptance is 1; strongly correlated blocks make it crawl along a ridge
<!-- YW5zOjM= -->
> With proposal $q(\vartheta'\mid\vartheta)=\pi(\vartheta'_b\mid\vartheta_{-b})$ that keeps $\vartheta_{-b}$, the MH ratio $\frac{\pi(\vartheta')q(\vartheta\mid\vartheta')}{\pi(\vartheta)q(\vartheta'\mid\vartheta)}$ is identically 1, so each block update leaves $\pi$ invariant and so does their composition ($\pi K_1K_2=\pi$). Exact conditionals do not make successive sweeps independent: on a bivariate normal with correlation $\rho$ the chain is an AR(1) with coefficient $\rho^2$, so a thin diagonal ridge gives tiny moves and a large inefficiency factor. The remedy is to block correlated parameters together (as for $\beta=(a,b)$ in Vasicek) or to reparametrise.
> Ref: deck class-16, frames "The Gibbs sampler", "Theorem: Gibbs is Metropolis–Hastings with acceptance 1" and "Proposition: Gibbs on a correlated normal mixes like an AR(1)"; rules/16_bayesian-capstone.md, Key concepts (Gibbs); Greenberg Ch. 7; Koop–Poirier–Tobias 11.3

## assumptions

Q: A diffusion $dr=\mu(r;\vartheta)\,dt+\sigma(r;\vartheta)\,dW$ is observed every $\Delta$ years and its likelihood approximated by the Euler density $N(r_t+\mu(r_t)\Delta,\ \sigma^2(r_t)\Delta)$. What does the Euler assumption buy, and what addresses its weakness?
- A likelihood for any diffusion, with $O(\Delta)$ bias, small daily but large monthly; a finer augmented grid reduces it, at a mixing cost for $\sigma$
- A likelihood for any diffusion, with no bias at any $\Delta$ since each transition is Gaussian; data augmentation on a finer grid only speeds up the mixing
- An exact likelihood for Vasicek and CIR alike, biased only for non-affine models; data augmentation on a finer grid removes that bias at no cost
- A likelihood for any diffusion, with $O(\Delta)$ bias, small monthly but large daily; data augmentation on a coarser grid reduces it at no extra cost
<!-- YW5zOjA= -->
> The Euler density needs only the drift and diffusion, so it applies when no exact transition is known, but it is a different model at coarse $\Delta$: fine for daily data, biased monthly (and the bias produces posteriors that look precise). Imputing $M-1$ latent points per interval makes the Euler grid fine; the price is that the imputed path pins down $\sigma$, so Gibbs mixes ever more slowly as $M$ grows. Vasicek and CIR have exact transitions (Gaussian, non-central $\chi^2$), which the Euler density does not reproduce.
> Ref: deck class-16, frames "Likelihoods for discretely observed diffusions" and "Gibbs for Vasicek, and data augmentation for coarse data"; rules/16_bayesian-capstone.md, Key concepts (Diffusion likelihoods; data augmentation); Common pitfalls; Greenberg Ch. 7

Q: A Bayesian Vasicek model for an overnight rate needs priors on $\kappa,\theta,\sigma>0$, with $b=e^{-\kappa\Delta}$ for sampling step $\Delta$ and weak data on $\kappa$. Which prior practice matches the course, and what breaks otherwise?
- Flat priors on $\kappa$ and $\sigma$, since they let the data speak; with weak data the posterior is then always proper and dominated by the data
- Priors centred on the MLE from the same data, since that sharpens the posterior; the bands stay honest even though the data are used twice
- Log-normal or gamma priors set from economic reasoning, $b\in(0,1)$; flat priors with weak data can give improper or prior-dominated posteriors
- Log-normal or gamma priors set from economic reasoning, $b\in(0,1)$; flat priors are harmless, since the likelihood always dominates any prior
<!-- YW5zOjI= -->
> Priors are part of the model: positive parameters get log-normal or gamma priors set from economic reasoning, stated and checked by prior predictive simulation, and $b$ is restricted to $(0,1)$ for stationarity. With weak data on $\kappa$, flat priors can leave the posterior improper or driven by the arbitrary prior range. Priors fitted to the same data ("empirical" priors) use the data twice and understate uncertainty.
> Ref: deck class-16, frames "Empirical side: data and priors" and "Pitfalls (1/3): samplers"; rules/16_bayesian-capstone.md, Common pitfalls; Greenberg Part II

## formal-results

Q: $m$ chains of length $n$ after warm-up (each split in halves) give, for a scalar summary, within-chain variance $W$, between-chain variance $B$ and lag-$k$ autocorrelations $\rho_k$. Which definitions of $\hat R$, effective sample size (ESS) and Monte Carlo SE (MCSE) are correct?
- $\hat R=\sqrt{B/W}$ with no pooling of the two, and $\text{ESS}=\frac{mn}{1+2\sum_k\rho_k}$; the MCSE of a posterior mean is SD$/\sqrt{mn}$ whatever the autocorrelation
- $\hat R=\sqrt{\widehat{\operatorname{Var}}^+/W}$, $\widehat{\operatorname{Var}}^+=\frac{n-1}nW+\frac1nB$, and $\text{ESS}=\frac{mn}{1+2\sum_k\rho_k}$; together they certify identification
- $\hat R=\sqrt{\widehat{\operatorname{Var}}^+/W}$, $\widehat{\operatorname{Var}}^+=\frac{n-1}nW+\frac1nB$, and $\text{ESS}=mn(1+2\sum_k\rho_k)$; MCSE of a mean is SD$/\sqrt{\text{ESS}}$
- $\hat R=\sqrt{\widehat{\operatorname{Var}}^+/W}$, $\widehat{\operatorname{Var}}^+=\frac{n-1}nW+\frac1nB$, and $\text{ESS}=\frac{mn}{1+2\sum_k\rho_k}$; MCSE of a mean is SD$/\sqrt{\text{ESS}}$
<!-- YW5zOjM= -->
> The pooled variance mixes within- and between-chain variation, and $\hat R=\sqrt{\widehat{\operatorname{Var}}^+/W}$ tends to 1 when the chains agree. Positive autocorrelation shrinks the information in $mn$ draws, so ESS divides by $1+2\sum\rho_k$, and the Monte Carlo error of a mean is the posterior SD over $\sqrt{\text{ESS}}$, not over $\sqrt{mn}$. These diagnose the sampler, not the model: a weakly identified $\kappa$ can have perfect $\hat R$, high ESS and a wide posterior.
> Ref: deck class-16, frames "Definition: split $\hat R$" and "ESS, MCSE, and what a trace tells you"; rules/16_bayesian-capstone.md, Key concepts (Diagnostics); Greenberg Ch. 7; ArviZ docs

Q: A bootstrap particle filter with $N$ particles $h_t^{(i)}$ propagates them through the transition $p(h_t\mid h_{t-1})$, weights them by $w_t^{(i)}=p(y_t\mid h_t^{(i)})$ and resamples; $\hat L=\prod_{t=1}^T\hat p(y_t\mid y_{1:t-1})$ estimates the likelihood $L$. Which statement of the increment and of the properties of $\hat L$ is correct?
- $\hat p(y_t\mid y_{1:t-1})=\frac1N\sum_iw_t^{(i)}$; $\ln\hat L$ is unbiased for $\ln L$, with a variance that falls like $1/N$ and does not depend on the horizon $T$
- $\hat p(y_t\mid y_{1:t-1})=\frac1N\sum_iw_t^{(i)}$; $\hat L$ is unbiased for $L$, $\ln\hat L$ is biased down, and its variance grows with $T$ and falls like $1/N$
- $\hat p(y_t\mid y_{1:t-1})=\max_iw_t^{(i)}$; $\hat L$ is unbiased for $L$, $\ln\hat L$ is biased down, and its variance grows with $T$ and falls like $1/N$
- $\hat p(y_t\mid y_{1:t-1})=\frac1N\sum_iw_t^{(i)}$; $\hat L$ is unbiased for $L$, $\ln\hat L$ is biased up, and its variance grows with $T$, falling like $1/\sqrt N$
<!-- YW5zOjE= -->
> $p(y_t\mid y_{1:t-1})=\int p(y_t\mid h_t)p(h_t\mid y_{1:t-1})\,dh_t$, and the propagated particles sample the predictive law of $h_t$, so the average weight estimates it. The product $\hat L$ is unbiased (Del Moral); by Jensen's inequality the log of an unbiased positive estimator is biased downward. Its variance accumulates over $T$ dates and falls like $1/N$, which is why $N$ is tuned so that $\operatorname{Var}(\ln\hat L)\approx1$. Taking the maximum weight is not an estimate of the integral.
> Ref: deck class-16, frames "Theorem: the particle likelihood is unbiased", "Proof of unbiasedness (2/2): induction and the bias of the log" and "Choosing $N$: the variance of $\ln\hat p$"; rules/16_bayesian-capstone.md, Key concepts (Stochastic volatility model and the bootstrap particle filter); Särkkä–Svensson, Ch. 11 (11.5 Particle Filter); Greenberg Ch. 10

## empirics

Q: A Bayesian CIR posterior for $(\kappa,\theta,\sigma)$, where $\kappa$ is the reversion speed, $\theta$ the long-run mean and $\sigma$ the volatility, is sampled by MCMC and summarised by split $\hat R$, effective sample size (ESS), trace and pair plots. Which protocol matches the course?
- At least 4 chains from dispersed starts, $\hat R<1.01$ and ESS $>400$ for every parameter; a banana-shaped $\kappa$–$\theta$ pair plot signals weak identification
- One long chain, whose acceptance rate near the optimum $0.234$ certifies convergence; a banana-shaped $\kappa$–$\theta$ pair plot signals a bug in the sampler code
- At least 4 chains from dispersed starts, $\hat R<1.1$ and ESS $>40$ for each and every parameter; a banana-shaped $\kappa$–$\theta$ pair plot signals a bug in the sampler
- At least 4 chains from dispersed starts, $\hat R<1.01$ with any ESS; a high ESS for $\kappa$ shows its posterior SD is small, so $\kappa$ is well identified
<!-- YW5zOjA= -->
> Convergence is judged across several chains from dispersed starts, with the course's thresholds $\hat R<1.01$ and ESS $>400$ for every parameter, plus trace and pair plots; one chain or an acceptance rate cannot reveal chains stuck in different regions, and $\hat R$ alone with low ESS is a named pitfall. A banana-shaped $\kappa$–$\theta$ posterior is weak identification, a feature of the data, not a bug; high ESS measures Monte Carlo precision, not the width of the posterior.
> Ref: deck class-16, frames "Bayesian CIR by random-walk MH", "Acting on diagnostics" and "Lab brief"; rules/16_bayesian-capstone.md, Key concepts (Diagnostics); Common pitfalls; Greenberg Ch. 7; ArviZ docs

Q: A posterior $p(\vartheta\mid y)$ for a short-rate model and one for Heston are pushed into forecasts and prices: 90% posterior-predictive bands for future rates, and a 90% credible interval for a barrier price $g(\vartheta)$. Which test and interpretation match the course?
- Coverage is checked in sample on the estimation window, targeting 100%; the credible interval's width is the bid–ask spread to quote for the barrier
- Coverage is checked on a hold-out window, targeting about 90%; the credible interval's width is LV-versus-SV model risk across models
- Coverage is checked on a hold-out window, targeting about 90%; the credible interval's width is parameter risk within one model, not a bid–ask
- Coverage is checked on a hold-out window, targeting about 50%; the credible interval's width is parameter risk within one model, not a bid–ask
<!-- YW5zOjI= -->
> A 90% predictive band should contain about 90% of realised rates on data not used for estimation; in-sample coverage is not a test, and calling coverage calibrated without a hold-out window is a named pitfall (failures cluster at policy-rate meeting dates, where diffusions break). The credible interval measures uncertainty within one model, parameter or calibration risk; it is not a bid–ask, and the LV-versus-SV gap across models is a separate number to report next to it.
> Ref: deck class-16, frames "Proposition: sampling the posterior predictive by composition", "Posterior-predictive prices: what the band means" and "Empirical side: checks that the model fits"; rules/16_bayesian-capstone.md, Key concepts (Posterior-predictive pricing); Common pitfalls
