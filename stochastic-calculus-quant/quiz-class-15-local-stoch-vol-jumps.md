---
quiz: "Class 15 — Local volatility, stochastic volatility and jumps: derivations"
tags:
  foundations: "Foundations: model classes and surface inputs"
  dupire: "Dupire local volatility and smile dynamics"
  heston: "Heston: simulation and variance swaps"
  jumps: "Merton and Bates jumps"
---

## foundations

Q: Three smile models are written under $\mathbb Q$ with $\mu=r-q$: local volatility $dS/S=\mu\,dt+\sigma(S,t)\,dW$; stochastic volatility $dS/S=\mu\,dt+\sqrt{v_t}\,dW^1$ with $dv=\alpha(v)\,dt+\beta(v)\,dW^2$ and $d\langle W^1,W^2\rangle=\rho\,dt$; and Merton jumps with continuously distributed sizes. With only the stock and the bank account traded, which statement about completeness and exotic prices is correct?
- All three are complete once calibrated, since an exact fit to the vanilla surface then pins the price of every exotic option uniquely
- Local vol and SV are complete because both are diffusions; only jumps break completeness, as a jump cannot be hedged continuously
- Local vol is complete, its vol being random only through $S$; SV and continuous-size jumps are incomplete with the stock alone
- Local vol is incomplete because $\sigma(S,t)$ is unobservable; SV and jumps become complete once calibrated to the vanilla option prices
<!-- YW5zOjI= -->
> Rebonato calls local vol a *restricted* stochastic-volatility model: one Brownian motion drives both $S$ and its volatility, so the stock and the bank account replicate every claim and the price is unique. SV adds a second shock ($W^2$) and Merton a continuum of jump sizes, so the stock alone cannot hedge; prices then depend on the pricing measure (volatility or jump risk premia), and options must be added as hedges. Calibrating to vanillas fixes their prices, not exotics: LV and SV fitted to the same surface still price a barrier differently.
> Ref: deck class-15, frames "Definition: three classes of smile models" and "Jumps, hedging and completeness (Rebonato 14.3, 14.9.2, 14.10)"; rules/15_local-stoch-vol-jumps.md, Key concepts (Dupire; Heston; Jumps); Rebonato, Volatility and Correlation, Ch. 11 (11.1) and Ch. 14 (14.3)

Q: An equity option-chain snapshot is turned into total implied variances $w(y,T)=\sigma_{\text{imp}}^2T$ at log-moneyness $y=\ln(K/F_T)$, with call and put mids $C(K),P(K)$. Which way of obtaining the forward $F_T$ and discount factor $D_T$ per expiry does the course prescribe, and why?
- Regress $C-P$ on $K$ across strikes, with slope $-D_T$ and intercept $D_TF_T$, since a wrong forward shifts every implied vol and fakes a skew
- Set $F_T=S_0e^{rT}$ with a Treasury rate, since dividends move only the level of the implied vols and leave the skew itself unchanged
- Regress $C-P$ on $K$ across strikes, with slope $D_TF_T$ and intercept $-D_T$, since a wrong forward shifts every implied vol and fakes a skew
- Take $F_T$ as the strike where call and put implied vols cross, since the smile is symmetric around the forward in any arbitrage-free model
<!-- YW5zOjA= -->
> Put–call parity $C-P=D_T(F_T-K)$ is linear in $K$ with slope $-D_T$ and intercept $D_TF_T$, so the chain itself delivers the forward and discount factor without a dividend or rate guess. A forward error moves $y$ and the Black inversion at every strike, distorting the skew that Dupire and every calibration then read. Only OTM options (puts below, calls above the forward) are used for the vols. Call and put implied vols coincide at *every* strike when parity holds with the right forward, so their crossing point identifies nothing; smiles are not symmetric.
> Ref: deck class-15, frames "Empirical side: data and estimators" and "Empirical side: threats"; rules/15_local-stoch-vol-jumps.md, Common pitfalls; Gatheral Ch. 1

## dupire

Q: With $r=q=0$, let $\phi_T(K)$ be the risk-neutral density of $S_T$ and $C(K,T)=\mathbb E[(S_T-K)^+]$. Dupire's derivation combines the forward Kolmogorov equation with a Breeden–Litzenberger identity. Which identity and which result are correct?
- $\sigma^2(K,T)=\frac{\partial_TC}{K^2\,\partial_{KK}C}$, using $\partial_{KK}C=\phi_T(K)$
- $\sigma^2(K,T)=\frac{2\,\partial_TC}{K^2\,\partial_{KK}C}$, using $\partial_{KK}C=\phi_T(K)$
- $\sigma^2(K,T)=\frac{2\,\partial_TC}{K^2\,\partial_{KK}C}$, using $\partial_{K}C=-\phi_T(K)$
- $\sigma^2(K,T)=\frac{2\,\partial_TC}{K\,\partial_{KK}C}$, using $\partial_{KK}C=\phi_T(K)$
<!-- YW5zOjE= -->
> Differentiating $C=\int(s-K)^+\phi_T(s)ds$ twice in $K$ gives $\partial_KC=-\mathbb Q(S_T>K)$ and $\partial_{KK}C=\phi_T(K)$. Integrating the Fokker–Planck equation twice against the payoff yields $\partial_TC=\frac12\sigma^2K^2\partial_{KK}C$, hence $\sigma^2=2\partial_TC/(K^2\partial_{KK}C)$. $-\partial_KC$ is a probability, not the density; $K$ instead of $K^2$ forgets that the diffusion term is $\sigma^2S^2$.
> Ref: deck class-15, frames "Lemma: the forward Kolmogorov (Fokker–Planck) equation", "Proof of Dupire (1/3): differentiate in maturity" and "Proof of Dupire (2/3): integrate by parts"; rules/15_local-stoch-vol-jumps.md, Key concepts (Dupire (Gatheral Ch. 1; Bergomi Ch. 2)); Gatheral Ch. 1; Shreve II Ch. 6 (Exercise 6.10)
> Similar: rules/15_local-stoch-vol-jumps.md, Self-check question 1

Q: Under sticky delta the implied vol depends only on moneyness, $\sigma=f(K/S)$, and an option has Black–Scholes delta $\Delta_{BS}$ and vega $\mathcal V$. Which total delta follows?
- $\Delta=\Delta_{BS}+\mathcal V\,\frac{K}{S}\,\partial_K\sigma$
- $\Delta=\Delta_{BS}$, since $\partial_S\sigma=0$ when $K$ is held fixed
- $\Delta=\Delta_{BS}-\mathcal V\,\frac{S}{K}\,\partial_K\sigma$
- $\Delta=\Delta_{BS}-\mathcal V\,\frac{K}{S}\,\partial_K\sigma$
<!-- YW5zOjM= -->
> $\Delta=\Delta_{BS}+\mathcal V\,\partial_S\sigma$, and with $\sigma=f(K/S)$, $\partial_S\sigma=-\frac{K}{S^2}f'=-\frac KS\partial_K\sigma$. The plus sign forgets that raising $S$ lowers $K/S$. $\Delta=\Delta_{BS}$ is the sticky-strike rule, which is exactly what sticky delta replaces. In a negatively skewed market ($\partial_K\sigma<0$) the correction is positive.
> Ref: deck class-15, frames "Sticky strike, sticky delta, and the delta" and "Worked example 4: sticky-delta implied volatility (DMP 18-2)"; rules/15_local-stoch-vol-jumps.md, Key concepts (Smile dynamics); Derman–Miller–Park Ch. 18; Bergomi Ch. 4–8 (smile of SV models)
> Similar: rules/15_local-stoch-vol-jumps.md, Self-check question 6

Q: A local-stochastic volatility model sets $\sigma(S,t)=L(S,t)\sqrt{v_t}$ and must reprice the same vanillas as the local-vol model with $\sigma_{\text{loc}}(K,T)$. Which leverage function does that?
- $L^2(K,T)=\sigma^2_{\text{loc}}(K,T)\,/\,\mathbb E[v_T\mid S_T=K]$
- $L^2(K,T)=\sigma^2_{\text{loc}}(K,T)\,/\,\mathbb E[v_T\mid S_0]$
- $L^2(K,T)=\sigma^2_{\text{loc}}(K,T)\cdot\mathbb E[v_T\mid S_T=K]$
- $L^2(K,T)=\mathbb E[v_T\mid S_T=K]\,/\,\sigma^2_{\text{loc}}(K,T)$
<!-- YW5zOjA= -->
> Vanillas pin down the marginals of $S_T$, which depend only on the conditional variance $\mathbb E[L^2v_T\mid S_T=K]=L^2(K,T)\mathbb E[v_T\mid S_T=K]$; setting it equal to $\sigma^2_{\text{loc}}$ gives the first option. Conditioning only on today's $S_0$ (an unconditional $\mathbb E[v_T]$) ignores the spot–vol correlation that makes $v$ depend on where $S$ is; the conditional expectation is what particle or PDE methods estimate.
> Ref: deck class-15, frames "Proposition: local variance is a conditional expectation" and "Local-stochastic volatility (Bergomi Ch. 12)"; rules/15_local-stoch-vol-jumps.md, Key concepts (Smile dynamics: LSV); Bergomi Ch. 12 (local-stochastic volatility)

## heston

Q: Heston variance $dv=\kappa(\theta-v)\,dt+\xi\sqrt v\,dW^2$ is simulated by full-truncation Euler with $v^+=\max(v,0)$ and $\Delta W^2=\sqrt\Delta(\rho Z_1+\sqrt{1-\rho^2}Z_2)$. Which update is the full-truncation scheme?
- $\hat v_{t+\Delta}=\hat v_t^++\kappa(\theta-\hat v_t^+)\Delta+\xi\sqrt{\hat v_t^+}\,\Delta W^2$
- $\hat v_{t+\Delta}=\hat v_t+\kappa(\theta-\hat v_t^+)\Delta+\xi\sqrt{\hat v_t^+}\,\Delta W^2$
- $\hat v_{t+\Delta}=\hat v_t+\kappa(\theta-\hat v_t)\Delta+\xi\sqrt{|\hat v_t|}\,\Delta W^2$
- $\hat v_{t+\Delta}=\hat v_t+\kappa(\theta-\hat v_t^+)\Delta+\xi\sqrt{\hat v_t^+}\,\Delta W^1$
<!-- YW5zOjE= -->
> Full truncation (Lord et al.) keeps the raw $\hat v_t$ as the state and uses $\hat v_t^+$ only inside the drift and diffusion, which gives the smallest bias among simple fixes. Restarting from $\hat v_t^+$ is absorption; $|\hat v_t|$ is reflection, both ad hoc and biased. Driving $v$ with $\Delta W^1$ removes the spot–vol correlation $\rho$.
> Ref: deck class-15, frame "Simulating Heston: Euler, full truncation, Milstein"; rules/15_local-stoch-vol-jumps.md, Key concepts (Simulation (full-truncation Euler, Lord et al.)); Common pitfalls; Gatheral Ch. 2; Bergomi Ch. 6 (Heston)

Q: For a damping $\alpha>0$ with $\mathbb E[S_T^{\alpha+1}]<\infty$, log-strike $k=\ln K$, call price $C(k)$, rate $r$ and $\varphi$ the characteristic function of $\ln S_T$, Carr–Madan transform the damped price $c(k)=e^{\alpha k}C(k)$. Which is $\psi(v)=\int_{\mathbb R}e^{ivk}c(k)\,dk$?
- $\psi(v)=\frac{e^{-rT}\varphi(v-\alpha i)}{\alpha^2+\alpha-v^2+i(2\alpha+1)v}$
- $\psi(v)=\frac{e^{-rT}\varphi(v-(\alpha+1)i)}{(\alpha+iv)(\alpha-1+iv)}$
- $\psi(v)=\frac{e^{-rT}\varphi(v-(\alpha+1)i)}{\alpha^2+\alpha-v^2+i(2\alpha+1)v}$
- $\psi(v)=\frac{e^{-rT}\varphi(v-(\alpha+1)i)}{\alpha^2+\alpha+v^2+i(2\alpha+1)v}$
<!-- YW5zOjI= -->
> $C(k)\to S_0e^{-qT}$ as $k\to-\infty$, so $C$ is not integrable and the damping $e^{\alpha k}$ is needed. By Fubini, the inner integral is $e^{(\alpha+1+iv)s}\big[\frac1{\alpha+iv}-\frac1{\alpha+1+iv}\big]=\frac{e^{(\alpha+1+iv)s}}{(\alpha+iv)(\alpha+1+iv)}$, and $\int q(s)e^{(\alpha+1+iv)s}ds=\varphi(v-(\alpha+1)i)$. Expanding $(\alpha+iv)(\alpha+1+iv)=\alpha^2+\alpha-v^2+i(2\alpha+1)v$; the $+v^2$ version forgets $i^2=-1$, the factor $(\alpha-1+iv)$ flips the sign of the $1$, and the shift $\alpha i$ misses the extra $e^s$ of the payoff. Inversion: $C(k)=\frac{e^{-\alpha k}}\pi\int_0^\infty\operatorname{Re}[e^{-ivk}\psi(v)]dv$.
> Ref: deck class-15, frames "Theorem: Carr–Madan damped transform" and "COS in practice: coefficients, range, convergence"; rules/15_local-stoch-vol-jumps.md, Key concepts (Fourier pricing); Hilpisch "Fourier-Based Option Pricing"; Gatheral Ch. 2

## jumps

Q: Merton's model is $dS/S_-=(r-q-\lambda\bar k)\,dt+\sigma\,dW+(J-1)\,dN$ with Poisson intensity $\lambda$ and $\ln J\sim N(\mu_J,\delta^2)$. Which $\bar k$ and drift keep $e^{-(r-q)t}S_t$ a martingale?
- $\bar k=e^{\mu_J}-1$ (the median jump), with drift $r-q-\lambda\bar k$
- $\bar k=e^{\mu_J+\delta^2/2}-1$, with drift $r-q+\lambda\bar k$
- $\bar k=e^{\mu_J+\delta^2/2}-1$, with drift $r-q-\lambda\bar k$
- $\bar k=\mu_J+\delta^2/2$, with drift $r-q-\lambda\bar k$
<!-- YW5zOjI= -->
> The jump term adds expected growth $\lambda\mathbb E[J-1]\,dt=\lambda\bar k\,dt$ with $\bar k=e^{\mu_J+\delta^2/2}-1$ (lognormal mean), so the drift must subtract it. $e^{\mu_J}-1$ forgets the lognormal convexity term; $\mu_J+\delta^2/2$ is the log of $1+\bar k$, not $\bar k$; adding the compensator doubles the jump drift instead of cancelling it.
> Ref: deck class-15, frame "Definition: Merton jump-diffusion and the compensator"; rules/15_local-stoch-vol-jumps.md, Key concepts (Jumps (Gatheral Ch. 5; S-II Ch. 11)); Common pitfalls; Gatheral Ch. 5 (Adding Jumps); Shreve II Ch. 11 (Jump Processes)

Q: Variance gamma sets $X_t=\theta\gamma(t)+\sigma W_{\gamma(t)}$ with $\gamma$ a gamma process of mean rate 1 and variance rate $\nu$ ($\gamma(t)$ has shape $t/\nu$ and scale $\nu$), independent of $W$, and $\ln S_t=\ln S_0+(r-q+\omega)t+X_t$. Assuming $1-\theta\nu-\frac12\sigma^2\nu>0$, which $\omega$ makes $e^{-(r-q)t}S_t$ a martingale?
- $\omega=\frac1\nu\ln\big(1-\theta\nu-\tfrac12\sigma^2\nu\big)$
- $\omega=-\frac1\nu\ln\big(1-\theta\nu-\tfrac12\sigma^2\nu\big)$
- $\omega=\frac1\nu\ln\big(1+\theta\nu+\tfrac12\sigma^2\nu\big)$
- $\omega=-\frac1\nu\big(\theta\nu+\tfrac12\sigma^2\nu\big)$
<!-- YW5zOjA= -->
> Conditional on $\gamma(t)=g$, $X_t\sim N(\theta g,\sigma^2g)$, so $\mathbb E[e^{X_t}\mid g]=e^{(\theta+\sigma^2/2)g}$, and the gamma Laplace transform gives $\mathbb E\,e^{X_t}=(1-\theta\nu-\frac12\sigma^2\nu)^{-t/\nu}$. Setting $e^{\omega t}\,\mathbb E\,e^{X_t}=1$ gives $\omega=\frac1\nu\ln(1-\theta\nu-\frac12\sigma^2\nu)$. The sign-flipped option doubles the drift error; $-\frac1\nu(\theta\nu+\frac12\sigma^2\nu)=-\theta-\frac12\sigma^2$ keeps only the first-order term of the logarithm: it is the limit $\nu\to0$ (Brownian motion with drift), not the VG compensator. The characteristic function $(1-iu\theta\nu+\frac12\sigma^2\nu u^2)^{-t/\nu}$ plugs straight into COS.
> Ref: deck class-15, frames "Definition: the variance-gamma process (Rebonato 15.2)" and "Proposition: VG characteristic function and compensator"; rules/15_local-stoch-vol-jumps.md, Key concepts (Jumps (Gatheral Ch. 5; S-II Ch. 11)); Rebonato, Volatility and Correlation, Ch. 15

Q: Bates adds independent Merton jumps (intensity $\lambda$, $\ln J\sim N(\mu_J,\delta^2)$, $\bar k=e^{\mu_J+\delta^2/2}-1$) to Heston. Which characteristic function of $\ln S_T$ results?
- $\varphi_{\text{Heston}}(u)\cdot\exp\{\lambda T(e^{iu\mu_J-u^2\delta^2/2}-1)+iu\lambda\bar kT\}$
- $\varphi_{\text{Heston}}(u)+\exp\{\lambda T(e^{iu\mu_J-u^2\delta^2/2}-1)-iu\lambda\bar kT\}$
- $\varphi_{\text{Heston}}(u)\cdot\exp\{\lambda T(e^{iu\mu_J+u^2\delta^2/2}-1)-iu\lambda\bar kT\}$
- $\varphi_{\text{Heston}}(u)\cdot\exp\{\lambda T(e^{iu\mu_J-u^2\delta^2/2}-1)-iu\lambda\bar kT\}$
<!-- YW5zOjM= -->
> Independent components multiply characteristic functions. A compound Poisson sum of $N(\mu_J,\delta^2)$ jumps has CF $\exp\{\lambda T(\mathbb E e^{iu\ln J}-1)\}$ with $\mathbb E e^{iu\ln J}=e^{iu\mu_J-u^2\delta^2/2}$, and the drift compensator $-\lambda\bar kT$ enters as $e^{-iu\lambda\bar kT}$. Adding CFs is wrong (that is a mixture, not a sum of variables); $+u^2\delta^2/2$ is the sign error in the Gaussian CF.
> Ref: deck class-15, frames "Theorem: the Heston characteristic function" and "Merton smiles (computed) and the Bates CF"; rules/15_local-stoch-vol-jumps.md, Key concepts (Jumps (Gatheral Ch. 5; S-II Ch. 11)); Gatheral Ch. 5 (Adding Jumps)
