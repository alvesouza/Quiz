---
quiz: "Class 11 — The FX volatility smile and FX Greeks: foundations"
tags:
  foundations: "Foundations: problem, conditions, result"
  formal-setup: "Formal setup: quotes, conventions, model, claim"
  conditions: "Solution conditions: quote consistency, no-arbitrage, hedging"
  assumptions: "Assumptions and what they buy"
  formal-results: "Formal results: theorems with hypotheses"
  empirics: "Estimation and empirical tests"
---

## foundations

Q: For one tenor the market quotes $\sigma_{\text{ATM}}$, the risk reversal $\text{RR}_{25}$ and the broker butterfly $\text{BF}^{\text{mkt}}_{25}$. A smile $\sigma(K)$ is built, with $\sigma_{25C},\sigma_{25P}$ its vols at its own 25-delta call and put strikes and $K_{\text{ATM}}$ the ATM strike. Which set of conditions makes the smile consistent with the quotes?
- $\sigma(K_{\text{ATM}})=\sigma_{\text{ATM}}$, $\sigma_{25C}-\sigma_{25P}=\text{RR}_{25}$ and $\tfrac12(\sigma_{25C}+\sigma_{25P})-\sigma_{\text{ATM}}=\text{BF}^{\text{mkt}}_{25}$
- $\sigma(K_{\text{ATM}})=\sigma_{\text{ATM}}$, $\sigma_{25C}-\sigma_{25P}=\text{RR}_{25}$, and the fitted smile reprices the strangle at its own 25-delta strikes and with its own vols
- $\sigma=\sigma_{\text{ATM}}+\text{BF}^{\text{mkt}}_{25}$ at both 25-delta strikes, and $\sigma_{25C}-\sigma_{25P}=\text{RR}_{25}$ at strikes computed with $\sigma_{\text{ATM}}$
- $\sigma(K_{\text{ATM}})=\sigma_{\text{ATM}}$, $\sigma_{25C}-\sigma_{25P}=\text{RR}_{25}$, and it reprices the strangle 25-delta at $\sigma_{\text{ATM}}+\text{BF}^{\text{mkt}}_{25}$
<!-- YW5zOjM= -->
> The broker butterfly defines a price, not two vols: the market strangle has strikes that are 25-delta at the single vol $\sigma_{\text{ATM}}+\text{BF}^{\text{mkt}}$ and is valued at that vol. A consistent smile returns the ATM vol, has the quoted RR at its own 25-delta strikes, and reprices that market strangle at its fixed strikes with its own vols. Setting the smile butterfly equal to $\text{BF}^{\text{mkt}}$, or repricing a strangle at the smile's own strikes, are the two standard confusions; they agree only when $\text{RR}=0$.
> Ref: deck class-11, frames "Definition: risk reversal, butterflies, market strangle" and "The market strangle condition"; rules/11_fx-smile-greeks.md, Key concepts (Risk reversal and butterfly (Wystup 1.6.2, 1.6.5; Castagna Ch. 4)); Wystup 1.6.5 (Butterfly); Castagna Ch. 4

Q: Vanna–volga uses pivots $K_1<K_2<K_3$ (25-delta put, ATM, 25-delta call), Black–Scholes prices $C^{BS}(K;\sigma_{\text{ATM}})$ at the flat ATM vol, market prices $C^{\text{mkt}}(K_i)$ and weights $x_i(K)$ chosen so the pivots match the vega, vanna and volga of the option struck at $K$. Which statement of the price and its exactness property is correct?
- $C^{VV}(K)=C^{BS}(K;\sigma_{\text{ATM}})+\sum_i x_i(K)C^{\text{mkt}}(K_i)$, and the pivots reprice exactly because $\sum_ix_i(K)=1$
- $C^{VV}(K)=C^{BS}(K;\sigma_{\text{ATM}})+\sum_i x_i(K)[C^{\text{mkt}}(K_i)-C^{BS}(K_i;\sigma_{\text{ATM}})]$, with $x_i(K_j)=\delta_{ij}$
- $C^{VV}(K)=C^{\text{mkt}}(K)+\sum_i x_i(K)[C^{\text{mkt}}(K_i)-C^{BS}(K_i;\sigma_{\text{ATM}})]$, with $x_i(K_j)=\delta_{ij}$ at the pivots
- $C^{VV}(K)=C^{BS}(K;\sigma_{\text{ATM}})+\sum_i x_i(K)[C^{\text{mkt}}(K_i)-C^{BS}(K_i;\sigma_{\text{ATM}})]$, matching delta and gamma
<!-- YW5zOjE= -->
> The hedge of vega, vanna and volga with the three pivots costs its smile premium $\sum_ix_i(C^{\text{mkt}}(K_i)-C^{BS}(K_i;\sigma_{\text{ATM}}))$ over its flat-vol value; adding that to the flat price is the VV price. At a pivot the hedge is the pivot itself, $x_i(K_j)=\delta_{ij}$, so the pivots reprice exactly. Adding raw market prices double-counts the flat value; starting from $C^{\text{mkt}}(K)$ assumes the answer; delta and gamma are not the second-order vol risks VV targets.
> Ref: deck class-11, frames "Vanna–volga: the idea" and "Theorem: the vanna–volga weights"; rules/11_fx-smile-greeks.md, Key concepts (Vanna–Volga (Castagna–Mercurio; Castagna Ch. 4)); Castagna Ch. 4

## formal-setup

Q: A broker quotes a one-year 25-delta risk reversal as a vol number $q$ for a pair with spot $S$ (domestic per foreign) and rates $r_d,r_f$. Which primitives must be fixed before $q$ defines points of the strike–vol smile $\sigma(K)$?
- The delta convention (spot or forward, premium-adjusted or not) and the ATM convention (forward or delta-neutral straddle), since both move the strikes
- Only the premium currency (domestic or foreign), since the delta convention and the ATM strike then follow from Garman–Kohlhagen with no choice
- Only the ATM convention (forward or delta-neutral straddle), since every delta definition gives the same 25-delta strike at a fixed quoted ATM vol
- The money-market day counts (ACT/360 or BUS/252), since the delta and ATM conventions are standard across all currency pairs, premium currencies and tenors
<!-- YW5zOjA= -->
> An FX vol quote is a triple: number, delta convention, ATM convention. Spot versus forward delta differ by $e^{-r_fT}$, premium-adjusted versus unadjusted use $\frac KFN(d_2)$ versus $N(d_1)$, and ATM-forward versus DNS strikes differ by $e^{\pm\frac12\sigma^2T}$, so each choice moves the strike assigned to the number. Conventions vary by pair, premium currency and tenor; without them the number is not a smile point.
> Ref: deck class-11, frames "Motivation: the FX market quotes vols in delta space", "Definition: delta conventions" and "Definition: ATM conventions"; rules/11_fx-smile-greeks.md, Key concepts (Delta conventions (Wystup 1.4.6–1.4.10); ATM conventions); Wystup 1.4.6 (Quotation Conventions)

Q: An FX call is priced as $C(x)=\mathrm{GK}\big(x,K,\sigma(x,K)\big)$, with spot $x$ (domestic per foreign), Garman–Kohlhagen delta $\Delta^{GK}$ and vega $\mathcal V$ evaluated at the smile vol $\sigma(x,K)$. Which total delta holds under a sticky-strike smile ($\sigma$ fixed at each $K$) and under a floating smile $\sigma(x,K)=\psi(\ln(K/x))$?
- Sticky: $\Delta^{GK}+\mathcal V\,\partial\sigma/\partial\ln K$; floating: $\Delta^{GK}$, since the smile moves with spot and so each delta keeps its own vol
- Both: $\Delta^{GK}$, since the implied vol is an input of the GK formula and so it cannot depend on the spot under either of the two assumptions
- Sticky: $\Delta^{GK}$; floating: $\Delta^{GK}-\frac{\mathcal V}{x}\partial\sigma/\partial\ln K$, as $\partial\sigma/\partial x=-\frac1x\partial\sigma/\partial\ln K$
- Sticky: $\Delta^{GK}$; floating: $\Delta^{GK}+\frac{\mathcal V}{x}\partial\sigma/\partial\ln K$, as $\partial\sigma/\partial x=+\frac1x\partial\sigma/\partial\ln K$
<!-- YW5zOjI= -->
> The chain rule on $C(x)$ gives $\Delta=\Delta^{GK}+\mathcal V\,\partial\sigma/\partial x$ (Rebonato eq. 6.7): the implied vol is a function of spot unless an assumption says otherwise. Sticky strike sets $\partial\sigma/\partial x=0$; a floating smile depends on $\ln K-\ln x$, so $\partial\sigma/\partial x=-\frac1x\partial\sigma/\partial\ln K$. On the course's 25-delta call the two give $0.25$ and $0.2405$, about one delta point. Which one is right cannot be read off today's smile; it is a view on smile dynamics, tested by how fixed-strike vols move with spot.
> Ref: deck class-11, frames "Theorem: the delta in the presence of a smile (Rebonato §6.4)", "Definitions: sticky and floating smiles" and "Worked example 5: the smile delta of the 25$\Delta$ call"; rules/11_fx-smile-greeks.md, Common pitfalls; Rebonato, Volatility and Correlation, Ch. 6 (6.4)

## conditions

Q: ATM is defined as the delta-neutral straddle (call delta plus put delta equal to zero) at vol $\sigma$, forward $F$ and maturity $T$, with $d_{1,2}=\frac{\ln(F/K)\pm\frac12\sigma^2T}{\sigma\sqrt T}$. Which strike solves the condition under unadjusted and under premium-adjusted delta?
- $K=Fe^{-\frac12\sigma^2T}$ for unadjusted delta and $K=Fe^{+\frac12\sigma^2T}$ for premium-adjusted delta
- $K=Fe^{+\frac12\sigma^2T}$ for unadjusted delta and $K=Fe^{-\frac12\sigma^2T}$ for premium-adjusted delta
- $K=F$ under both conventions, since a straddle is symmetric about the forward and needs no correction
- $K=Fe^{+\frac12\sigma^2T}$ under both conventions, since $d_1=0$ in either case by put–call symmetry
<!-- YW5zOjE= -->
> Unadjusted: $N(d_1)-N(-d_1)=0$ forces $d_1=0$, i.e. $K=Fe^{\frac12\sigma^2T}$. Premium-adjusted: $\frac KF[N(d_2)-N(-d_2)]=0$ forces $d_2=0$, i.e. $K=Fe^{-\frac12\sigma^2T}$. The condition is zero delta, not symmetry of the payoff about $F$, so the DNS strike is not the forward; the convention changes which of $d_1,d_2$ vanishes.
> Ref: deck class-11, frames "Definition: ATM conventions" and "Proposition: the delta-neutral straddle strikes"; rules/11_fx-smile-greeks.md, Key concepts (ATM conventions (Wystup 1.5.6)); Wystup 1.4.4 and 1.5.6 (ATM definition)

Q: Let $C(K,T)$ be the domestic price of a call with strike $K$ and maturity $T$, $r_d$ the domestic rate and $\sigma(K,T)$ the implied vol surface. Which set of conditions must a fitted surface satisfy to be free of static arbitrage?
- $\partial^2C/\partial K^2\ge0$, $0\le\partial C/\partial K\le e^{-r_dT}$, and $\sigma(K,T)$ non-decreasing in $T$ at every fixed strike
- $\partial^2C/\partial K^2\le0$, $-e^{-r_dT}\le\partial C/\partial K\le0$, and $\sigma^2T$ non-decreasing in $T$ at fixed forward moneyness
- $\partial^2C/\partial K^2\ge0$, $-e^{-r_dT}\le\partial C/\partial K\le0$, and $\sigma(K,T)$ non-decreasing in $T$ at every fixed strike
- $\partial^2C/\partial K^2\ge0$, $-e^{-r_dT}\le\partial C/\partial K\le0$, and $\sigma^2T$ non-decreasing in $T$ at fixed forward moneyness
<!-- YW5zOjM= -->
> Butterfly: convexity in $K$ (a non-negative density). Call spread: calls fall in $K$, but by no more than the discounted payoff slope, $-e^{-r_dT}\le\partial_KC\le0$. Calendar: total implied variance $\sigma^2T$, not the vol itself, must not decrease with maturity at fixed forward moneyness. Requiring the vol to rise with $T$ is too strong and at fixed strike the wrong slice; concavity or a positive slope would admit arbitrage.
> Ref: deck class-11, frames "Theorem: Breeden–Litzenberger" and "Checking a smile for arbitrage"; rules/11_fx-smile-greeks.md, Key concepts (No butterfly arbitrage (DE Ch. 9)); Derman–Miller–Park Ch. 9

## assumptions

Q: First-order vanna–volga writes $\sigma^{VV}(K)\approx\sum_{i=1}^3y_i(K)\sigma_i$ through pivot strikes $K_1<K_2<K_3$ with market vols $\sigma_1,\sigma_2,\sigma_3$. Which modelling assumption delivers this form, and what is its known weakness?
- Each option's Greeks use its own smile vol; the result is linear in $\ln K$, so it cannot reproduce any smile curvature
- Spot and volatility are assumed uncorrelated; the result is cubic in $K$, so it overshoots between the three pivots
- Greeks matched under Black–Scholes at one flat vol; the result is quadratic in $\ln K$, so the wings are unbounded
- Greeks are matched under SABR with $\beta=1$; the result is quadratic in $K$, so the put wing turns negative far out
<!-- YW5zOjI= -->
> The weights come from matching vega, vanna and volga of the pivots and the target, all computed under Black–Scholes with the flat vol $\sigma_{\text{ATM}}$. To first order the $y_i$ are the Lagrange basis in $\ln K$ through the three pillars, so the smile is a parabola in log-strike: exact at the pillars, unbounded in the wings, which is why the density must be checked before extrapolating. Using each option's own smile vol would make the system circular; SABR is a separate interpolator.
> Ref: deck class-11, frames "Theorem: the vanna–volga weights", "Corollary: the first-order vanna–volga smile" and "Checking a smile for arbitrage"; rules/11_fx-smile-greeks.md, Key concepts (Vanna–Volga); Castagna Ch. 4

Q: The quoted $\text{BF}^{\text{mkt}}_{25}$ defines a strangle priced at the single vol $\sigma_{\text{ATM}}+\text{BF}^{\text{mkt}}_{25}$, while the smile butterfly is $\text{BF}^{\text{smile}}_{25}=\frac12(\sigma_{25C}+\sigma_{25P})-\sigma_{\text{ATM}}$, with $\sigma_{25C},\sigma_{25P}$ the smile vols at its 25-delta strikes. Under which condition are the two equal, and what breaks when it fails?
- When $\text{RR}_{25}=0$; with a large risk reversal (EM pairs such as USD/BRL) equating them misprices the 25-delta wings
- When the premium is paid in domestic currency; with a foreign premium they differ by $C/S$ (the premium in foreign units)
- When $T$ is below one year; beyond it forward delta replaces spot delta and the two differ by $e^{-r_fT}$ (the foreign discount)
- When the smile is quadratic in delta (Malz-type); for any other interpolator they differ by the strangle's vanna
<!-- YW5zOjA= -->
> The two butterflies coincide only for a symmetric smile, $\text{RR}=0$: then the market strangle's strikes and the smile's 25-delta strikes match and one vol prices both legs. With skew, the smile vols at the market-strangle strikes differ from $\sigma_{\text{ATM}}+\text{BF}^{\text{mkt}}$ and the smile butterfly must be solved from the strangle price. Treating them as equal misprices the wings, worst in high-RR pairs. The Malz quadratic itself uses the smile BF and ignores the market strangle.
> Ref: deck class-11, frames "Definition: risk reversal, butterflies, market strangle", "The market strangle condition" and "Worked example 3: when $0.3\%$ is the broker's butterfly"; rules/11_fx-smile-greeks.md, Key concepts (Risk reversal and butterfly; Malz-type quadratic in delta); Common pitfalls; Wystup 1.6.5

## formal-results

Q: A Garman–Kohlhagen vanilla with spot $x$ (domestic per foreign), rates $r_d,r_f$, flat vol $\sigma$ and expiry $T$ has vega $\mathcal V=xe^{-r_fT}\sqrt T\,n(d_1)$ and unadjusted spot delta $\Delta=\phi e^{-r_fT}N(\phi d_1)$, with $\phi=\pm1$ and $n$ the normal density. Which statement about vega at a fixed spot delta $\Delta$ is correct and complete?
- $\mathcal V=xe^{-r_fT}\sqrt T\,n\big(N^{-1}(\phi\Delta e^{r_fT})\big)/\sigma$; at fixed delta it falls as $\sigma$ rises, and it does not depend on $r_d$
- $\mathcal V=xe^{-r_dT}\sqrt T\,n\big(N^{-1}(\phi\Delta e^{r_dT})\big)$; it depends on $r_d$, $x$, $T$ and $\Delta$, but not on $r_f$ or $\sigma$
- $\mathcal V=xe^{-r_fT}\sqrt T\,n\big(N^{-1}(\phi\Delta)\big)$; it depends on $x$, $T$ and $\Delta$ only, since no rate enters once delta is fixed
- $\mathcal V=xe^{-r_fT}\sqrt T\,n\big(N^{-1}(\phi\Delta e^{r_fT})\big)$; it depends on $r_f$, $x$, $T$ and $\Delta$, but not on $r_d$ or $\sigma$
<!-- YW5zOjM= -->
> Fixing $\Delta$ pins $d_1=\phi N^{-1}(\phi\Delta e^{r_fT})$, and $n$ is even, so $n(d_1)=n\big(N^{-1}(\phi\Delta e^{r_fT})\big)$. In vega, $r_d$ and $\sigma$ entered only through $d_1$, which delta now fixes; $r_f$ survives through $e^{-r_fT}$ and through the delta normalisation. Hence a smile parametrised in delta has vega weights that stay stable as rates and vols move, one reason the FX market quotes in delta. Dropping $e^{r_fT}$ inside $N^{-1}$ confuses spot with forward delta; the $1/\sigma$ factor does not exist.
> Ref: deck class-11, frame "Proposition: vega in delta coordinates (L11 Q3)"; rules/11_fx-smile-greeks.md, Key concepts (FX Greeks (Wystup 1.4.3)); Wystup 1.4.12 (Exercises: Vega-Delta)

Q: The premium-adjusted forward call delta is $\Delta_{F,pa}(K)=\frac KFN(d_2)$ with $d_2=\frac{\ln(F/K)-\frac12\sigma^2T}{\sigma\sqrt T}$, flat vol $\sigma$, forward $F$ and $n$ the standard normal density. Which statement about inverting it for a strike is correct?
- It rises then falls in $K$, peaking where $\sigma\sqrt T\,N(d_2)=n(d_2)$; take the root right of the peak, below the unadjusted strike
- It decreases monotonically in $K$, like $N(d_1)$, and has the closed-form inverse $K=Fe^{-\sigma\sqrt TN^{-1}(\Delta)-\frac12\sigma^2T}$
- It rises then falls in $K$, peaking where $N(d_2)=\tfrac12$; take the root left of the peak, which lies above the unadjusted strike
- It rises then falls in $K$, peaking where $\sigma\sqrt T\,N(d_2)=n(d_2)$; either root is valid, since both give the same delta
<!-- YW5zOjA= -->
> $K$ appears both outside and inside $N(\cdot)$, so there is no closed form and the function is not monotone: $\partial_K[\frac KFN(d_2)]=0$ iff $\sigma\sqrt TN(d_2)=n(d_2)$. Two strikes share each delta; the market convention takes the right branch, bracketed between the peak and the unadjusted strike (premium-adjusted delta is below unadjusted delta at every $K$). Taking the left root is the pitfall the course names.
> Ref: deck class-11, frames "Proposition: the premium-adjusted call delta is not monotone" and "Proof" (non-monotone premium-adjusted delta); rules/11_fx-smile-greeks.md, Key concepts (Strike from delta); Common pitfalls; Wystup 1.4.7–1.4.10

## empirics

Q: For each tenor, SABR $dF=\alpha F^\beta dW_1$, $d\alpha=\nu\alpha\,dW_2$, $d\langle W_1,W_2\rangle=\rho\,dt$ is fitted to five FX quotes (ATM, 25-delta and 10-delta RR and BF). Which calibration design matches the course?
- Fit $\beta$ and $\nu$ by least squares to the five quotes with $\rho=0$ fixed, since FX skew comes from $\beta$
- Fit $(\alpha,\beta,\rho,\nu)$ exactly to ATM, RR25, BF25 and RR10, and hold BF10 back as an out-of-sample test
- Fix $\beta=1$, fit $(\alpha,\rho,\nu)$ by least squares to the five quotes; $\rho$ drives the RRs, $\nu$ the BFs
- Fix $\beta=1$, fit $(\alpha,\rho,\nu)$ by least squares to the five quotes; $\nu$ drives the RRs, $\rho$ the BFs
<!-- YW5zOjI= -->
> In FX $\beta$ is fixed (commonly 1) and the remaining three parameters are fitted per tenor, by least squares when five quotes are available. $\alpha$ sets the level, the correlation $\rho$ tilts the smile (risk reversal, skew) and the vol-of-vol $\nu$ bends it (butterfly, curvature). Swapping those roles, or using $\beta$ for skew with $\rho=0$, misreads what each parameter identifies.
> Ref: deck class-11, frame "SABR as an alternative interpolator"; rules/11_fx-smile-greeks.md, Key concepts (SABR (Hagan et al. 2002)); Castagna Ch. 4

Q: An FX smile builder and its risk report are validated against measurable targets. Which set of tests matches the course's lab outputs?
- Strike round trip within $0.01$ vol point; smile butterfly set equal to the quoted BF; bucketed vegas checked against ATM vega
- Delta-to-strike round trip below $10^{-10}$; market strangle repriced within $0.01$ vol point; buckets summing to a parallel bump
- Delta-to-strike round trip below $10^{-10}$; smile strangle repriced within $0.01$ vol point; RR book P&L explained by vega alone
- Delta-to-strike round trip below $10^{-10}$; market strangle repriced within $0.01$ vol point; buckets summing to ATM vega alone
<!-- YW5zOjE= -->
> The course's targets are a strike-from-delta solver that round-trips to $10^{-10}$ in every convention, a smile that reprices the market (broker) strangle within $0.01$ vol point, a non-negative implied density, and a bucketed report whose sum over tenor and quote buckets matches a parallel smile bump. Repricing the smile strangle tests the wrong instrument; vega alone misses vanna for RR books; buckets include RR and BF quotes, not ATM only.
> Ref: deck class-11, frames "Lab brief", "Data, measurement and threats" and "The bucketed risk report"; rules/11_fx-smile-greeks.md, Key concepts (FX Greeks (Wystup 1.4.3), bucketed report); Code patterns (round-trip test); Castagna Ch. 8
