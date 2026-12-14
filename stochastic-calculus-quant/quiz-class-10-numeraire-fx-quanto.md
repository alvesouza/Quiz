---
quiz: "Class 10 — Change of numeraire, FX and quantos: derivations"
tags:
  foundations: "Foundations: numeraires, measures and correlation"
  numeraire: "Change of numeraire and forward measure"
  fx: "FX measures, CIP and Garman–Kohlhagen"
  quanto: "Quantos and the cupom cambial"
---

## foundations

Q: Prices are in domestic units; the domestic risk-neutral measure $\tilde{\mathbb P}$ has numeraire $M(t)=e^{r_dt}$, the foreign money market is $M^f(t)=e^{r_ft}$ in foreign units and $X(t)$ is domestic units per foreign unit. Which numeraire defines the foreign risk-neutral measure $\tilde{\mathbb P}^f$, and which density on $\mathcal F_T$ results?
- $M^f(t)$ itself, a positive bank account; $\left.d\tilde{\mathbb P}^f/d\tilde{\mathbb P}\right|_{\mathcal F_T}=M^f(T)/M(T)$
- $X(t)M^f(t)$, the foreign deposit in domestic units; $\left.d\tilde{\mathbb P}^f/d\tilde{\mathbb P}\right|_{\mathcal F_T}=\frac{X(T)M^f(T)}{X(0)M(T)}$
- $X(t)M^f(t)$, the foreign deposit in domestic units; $\left.d\tilde{\mathbb P}^f/d\tilde{\mathbb P}\right|_{\mathcal F_T}=\frac{X(0)M(T)}{X(T)M^f(T)}$
- $M^f(t)/X(t)$, the deposit converted back again; $\left.d\tilde{\mathbb P}^f/d\tilde{\mathbb P}\right|_{\mathcal F_T}=\frac{X(0)M^f(T)}{X(T)M(T)}$
<!-- YW5zOjE= -->
> A numeraire must be a positive *traded* price in the currency of the prices it divides. $M^f$ is a price in foreign units, so on its own it is not a domestic numeraire; its domestic value $XM^f$ is traded, so $D\,XM^f$ is a $\tilde{\mathbb P}$-martingale and the normalised ratio $\frac{X(T)M^f(T)/(X(0)M^f(0))}{M(T)/M(0)}$ has mean one. With constant rates it equals $\exp(\sigma_X\tilde W_T-\frac12\sigma_X^2T)$, and Girsanov gives $\tilde W^f=\tilde W-\sigma_Xt$. The inverted ratio is the density from $\tilde{\mathbb P}^f$ back to $\tilde{\mathbb P}$.
> Ref: deck class-10, frames "Theorem: domestic and foreign measures", "Proof" (domestic and foreign measures) and "Pitfalls (2/3): measures"; rules/10_numeraire-fx-quanto.md, Key concepts (Domestic and foreign measures (9.3)); Shreve II Ch. 9 (9.3 Foreign and Domestic Risk-Neutral Measures); Brigo–Mercurio, Ch. 2 (2.9 Foreign Markets and Numeraire Change)

Q: Two log-prices satisfy $dx_i/x_i=\mu_i\,dt+\sigma_i(t)\,dz_i$, $i=1,2$, with deterministic $\sigma_1(t),\sigma_2(t)$ and $\mathbb E[dz_1dz_2]=\rho(t)\,dt$. A payoff at $T$ depends on $(\ln x_1(T),\ln x_2(T))$. Which correlation enters its price, and what goes wrong with a correlation estimated from daily returns?
- The instantaneous $\rho(T)$ at the payoff date; daily returns estimate it directly, so the only threat is sampling noise in $\hat\rho$ over the window just before $T$
- The time average $\frac1T\int_0^T\rho(u)\,du$; daily returns estimate $\rho(t)$ date by date, and averaging those estimates over $[0,T]$ recovers the terminal correlation exactly
- $\bar\rho(T)=\frac{\int_0^T\sigma_1\sigma_2\rho\,du}{\int_0^T\sigma_1\sigma_2\,du}$; daily returns give $\rho(t)$, and $\bar\rho(T)=\rho$ whenever $\rho$ is constant on $[0,T]$, whatever the vols do
- $\bar\rho(T)=\frac{\int_0^T\sigma_1\sigma_2\rho\,du}{\sqrt{\int_0^T\sigma_1^2du\int_0^T\sigma_2^2du}}$; daily returns give $\rho(t)$, and $\bar\rho(T)$ is far below it if the vols peak at different times
<!-- YW5zOjM= -->
> With deterministic coefficients the pair of log-prices at $T$ is jointly Gaussian; the Itô isometry gives covariance $\int_0^T\sigma_1\sigma_2\rho\,du$ and variances $\int_0^T\sigma_i^2du$, so the payoff sees the terminal correlation $\bar\rho(T)$. Daily returns measure the instantaneous $\rho(t)$. In Rebonato's example ($\rho\equiv1$, $\sigma_1=\sigma_0e^{-\nu t}$, $\sigma_2=\sigma_0e^{-\nu(T-t)}$) $\bar\rho(T)=\frac{2\nu Te^{-\nu T}}{1-e^{-2\nu T}}<1$, which refutes the option normalised by $\int\sigma_1\sigma_2$; neither the date-$T$ value nor the plain time average of $\rho$ carries the volatility weights.
> Ref: deck class-10, frames "Definitions: instantaneous and terminal correlation (Rebonato Ch. 5)", "Theorem: the terminal correlation formula" and "Threats to the measurement"; rules/10_numeraire-fx-quanto.md, Common pitfalls; Rebonato, Volatility and Correlation, Ch. 5

## numeraire

Q: Let $N$ and $M$ be strictly positive traded numeraires with martingale measures $\mathbb Q^N$ and $\mathbb Q^M$ (prices divided by the numeraire are martingales). Which is the Radon–Nikodým density $\left.d\mathbb Q^N/d\mathbb Q^M\right|_{\mathcal F_T}$?
- $\frac{M_T/M_0}{N_T/N_0}$
- $\frac{N_T/N_0}{M_T/M_0}$
- $\frac{N_T}{M_T}$
- $\frac{N_T/N_0}{M_T/M_0}\exp\!\big(-\tfrac12\int_0^T|\sigma^N_t-\sigma^M_t|^2dt\big)$
<!-- YW5zOjE= -->
> Pricing must agree under both measures: $V_0=M_0\mathbb E^M[V_T/M_T]=N_0\mathbb E^N[V_T/N_T]$ for every payoff, which forces $d\mathbb Q^N/d\mathbb Q^M=(N_T/N_0)/(M_T/M_0)$; it has $\mathbb E^M$-mean one because $N/M$ is a $\mathbb Q^M$-martingale. The inverted ratio is the density in the other direction. The extra exponential double-counts: the ratio of normalised numeraires *is* already the stochastic exponential, compensator included; without the $N_0,M_0$ normalisation the density does not have mean one.
> Ref: deck class-10, frames "Theorem: change of numeraire" and "Three measures, one price"; rules/10_numeraire-fx-quanto.md, Key concepts (Numeraire change (Shreve II 9.2)); Shreve II Ch. 9 (9.2 Numéraire); Brigo–Mercurio, Ch. 2 (2.3 A Change of Numeraire Toolkit)

Q: Under $\tilde{\mathbb P}$ with constant rate $r$, two traded assets follow $dS=rS\,dt+\sigma S\,d\tilde W_1$ and $dN=rN\,dt+\nu N\,d\tilde W_3$, with $d\tilde W_1\,d\tilde W_3=\rho\,dt$. Writing $d(S/N)=(S/N)\big[\mu\,dt+\gamma\,d\tilde W_4\big]$ for a $\tilde{\mathbb P}$-Brownian motion $\tilde W_4$, which are the volatility $\gamma$ and the $\tilde{\mathbb P}$-drift $\mu$ of the ratio?
- $\gamma=\sqrt{\sigma^2-2\rho\sigma\nu+\nu^2}$ and $\mu=\nu^2-\rho\sigma\nu$
- $\gamma=\sqrt{\sigma^2+2\rho\sigma\nu+\nu^2}$ and $\mu=\nu^2+\rho\sigma\nu-r$
- $\gamma=\sqrt{\sigma^2-2\rho\sigma\nu+\nu^2}$ and $\mu=\rho\sigma\nu-\nu^2$
- $\gamma=|\sigma-\nu|$ and $\mu=0$, as for any relative price
<!-- YW5zOjA= -->
> Itô on $1/N$ gives $d(N^{-1})=N^{-1}[-\nu\,d\tilde W_3-(r-\nu^2)\,dt]$; the product rule adds the cross term $-\rho\sigma\nu\,dt$, so $d(S/N)=(S/N)[(\nu^2-\rho\sigma\nu)\,dt+\sigma\,d\tilde W_1-\nu\,d\tilde W_3]$. The martingale part has quadratic variation $(\sigma^2-2\rho\sigma\nu+\nu^2)\,dt$, so by Lévy $\tilde W_4=(\sigma\tilde W_1-\nu\tilde W_3)/\gamma$ is a Brownian motion. The drift vanishes only under $\tilde{\mathbb P}^{(N)}$, not under $\tilde{\mathbb P}$; $\sigma-\nu$ is the volatility *vector* difference, whose norm is $\gamma$, and the plus signs ignore that dividing by $N$ subtracts its driver.
> Ref: deck class-10, frames "Worked example 1 (Shreve II, Exercise 9.3): volatility of a ratio" and "Worked example 1: the volatility vector"; rules/10_numeraire-fx-quanto.md, Key concepts (Numeraire change (Shreve II 9.2)); Shreve II Ch. 9 (Exercise 9.3)

## fx

Q: Let $X$ (domestic per foreign) satisfy $dX/X=(r_d-r_f)\,dt+\sigma_X\,dW^d$ under $\mathbb Q^d$, with constant $r_d,r_f,\sigma_X$, and let $F=X_0e^{(r_d-r_f)T}$. What is $\mathbb E^d[1/X_T]$?
- $1/F$
- $e^{-\sigma_X^2T}/F$
- $e^{\sigma_X^2T}/F$
- $e^{\sigma_X^2T/2}/F$
<!-- YW5zOjI= -->
> $X_T=F\exp(-\frac12\sigma_X^2T+\sigma_XW^d_T)$, so $1/X_T=F^{-1}\exp(\frac12\sigma_X^2T-\sigma_XW^d_T)$ and $\mathbb E^d[1/X_T]=F^{-1}e^{\frac12\sigma_X^2T}e^{\frac12\sigma_X^2T}=e^{\sigma_X^2T}/F$. The $e^{\sigma_X^2T/2}$ option keeps only the lognormal mean factor and forgets the drift term that $1/X$ inherits. $1/F$ would hold under $\mathbb Q^f$: each currency's forward is unbiased only under its own measure (Siegel's paradox, Jensen), which is not an arbitrage.
> Ref: deck class-10, frames "Proposition: Siegel's paradox" and "Worked example 3 (L10 Q9): Siegel in numbers"; rules/10_numeraire-fx-quanto.md, Key concepts (Siegel); Shreve II Ch. 9 (9.3 Foreign and Domestic Risk-Neutral Measures)
> Similar: rules/10_numeraire-fx-quanto.md, Self-check question 2

Q: Let $X$ (domestic per foreign) follow $dX/X=(r_d-r_f)\,dt+\sigma_X\,dW^d$ under $\mathbb Q^d$, and let $\mathbb Q^f$ have density $d\mathbb Q^f/d\mathbb Q^d=X_TB^f_T/(X_0B^d_T)$, so $dW^f=dW^d-\sigma_X\,dt$. Which is the drift of $dX/X$ under $\mathbb Q^f$?
- $r_d-r_f-\sigma_X^2$
- $r_f-r_d$
- $r_d-r_f$
- $r_d-r_f+\sigma_X^2$
<!-- YW5zOjM= -->
> Substitute $dW^d=dW^f+\sigma_X\,dt$: $dX/X=(r_d-r_f+\sigma_X^2)\,dt+\sigma_X\,dW^f$. The numeraire $XB^f$ has volatility $\sigma_X$, and switching to it adds $\sigma_X\cdot\sigma_X$ to the drift of $X$. The sign $-\sigma_X^2$ comes from shifting the Brownian motion the wrong way. Consistently, $Y=1/X$ has drift $r_f-r_d$ under $\mathbb Q^f$, the mirror of the domestic result.
> Ref: deck class-10, frames "Theorem: domestic and foreign measures" and "Proof" (domestic and foreign measures); rules/10_numeraire-fx-quanto.md, Key concepts (Domestic and foreign measures (9.3)); Shreve II Ch. 9 (9.3 Foreign and Domestic Risk-Neutral Measures)
> Similar: rules/10_numeraire-fx-quanto.md, Self-check question 1

Q: With continuously compounded domestic rate $r_d$, spot $X_0$ (domestic per foreign) and forward $F$ for maturity $T$, covered interest parity defines an implied foreign rate. Which expression is it?
- $r_f^{\text{impl}}=r_d+\frac1T\ln(F/X_0)$
- $r_f^{\text{impl}}=r_d-\frac1T\ln(F/X_0)$
- $r_f^{\text{impl}}=\frac1T\ln(F/X_0)-r_d$
- $r_f^{\text{impl}}=r_d-\frac1T\big(F/X_0-1\big)\,X_0/F$
<!-- YW5zOjE= -->
> CIP by replication gives $F=X_0e^{(r_d-r_f)T}$, so $\ln(F/X_0)=(r_d-r_f)T$ and $r_f^{\text{impl}}=r_d-\frac1T\ln(F/X_0)$. The plus sign inverts the forward premium: a forward above spot means the foreign rate is *lower*. The $(F/X_0-1)$ version mixes a simple-compounding ratio into a continuously compounded parity. The cross-currency basis is then $r_f^{\text{impl}}-r_f^{\text{OIS}}$.
> Ref: deck class-10, frames "Covered interest parity (CIP)" and "Cross-currency basis: when CIP fails"; rules/10_numeraire-fx-quanto.md, Key concepts (Covered interest parity); Hull 9th Global 5.10 (currency forwards and futures)

Q: In Garman–Kohlhagen, $C=X_0e^{-r_fT}N(d_1)-Ke^{-r_dT}N(d_2)$ with $d_{1,2}=\frac{\ln(X_0/K)+(r_d-r_f\pm\frac12\sigma^2)T}{\sigma\sqrt T}$. Using $X_0e^{-r_fT}n(d_1)=Ke^{-r_dT}n(d_2)$, what is the foreign rho $\partial C/\partial r_f$?
- $X_0Te^{-r_fT}N(d_1)$
- $-KTe^{-r_dT}N(d_2)$
- $-X_0Te^{-r_fT}N(d_1)$
- $-X_0Te^{-r_fT}N(d_1)+KTe^{-r_dT}N(d_2)$
<!-- YW5zOjI= -->
> Differentiating the explicit $e^{-r_fT}$ gives $-X_0Te^{-r_fT}N(d_1)$. The $d$-terms contribute $X_0e^{-r_fT}n(d_1)\partial_{r_f}d_1-Ke^{-r_dT}n(d_2)\partial_{r_f}d_2$, which vanishes because $\partial_{r_f}d_1=\partial_{r_f}d_2=-\sqrt T/\sigma$ and the identity in the stem holds. The last option adds the domestic rho, which comes from $\partial/\partial r_d$, not $r_f$. Note $\rho_f=-TX_0\Delta_S$.
> Ref: deck class-10, frame "Garman–Kohlhagen Greeks, and the foreign rho"; rules/10_numeraire-fx-quanto.md, Key concepts (Garman–Kohlhagen); Hull 9th Global 17.2 and 17.5 (currency options)
> Similar: rules/10_numeraire-fx-quanto.md, Self-check question 3

## quanto

Q: A foreign asset $S$ (dividend yield $q$, plain forward $F_S=S_0e^{(r_f-q)T}$) and the rate $X$ (domestic per foreign) have deterministic volatilities $\sigma_S(t),\sigma_X(t)$, instantaneous correlation $\rho(t)$ between their drivers, and root-mean-square volatilities $\bar\sigma_S,\bar\sigma_X$ with $\bar\sigma^2T=\int_0^T\sigma^2(u)\,du$. Which is the quanto forward $F^Q=\mathbb E^d[S_T]$ under the domestic measure?
- $F^Q=F_S\exp\!\big(-\int_0^T\rho(u)\,\sigma_S(u)\,\sigma_X(u)\,du\big)$
- $F^Q=F_S\exp\!\big(-\bar\sigma_S\,\bar\sigma_X\int_0^T\rho(u)\,du\big)$
- $F^Q=F_S\exp\!\big(-\tfrac12\int_0^T\rho(u)\,\sigma_S(u)\,\sigma_X(u)\,du\big)$
- $F^Q=F_S\exp\!\big(+\int_0^T\rho(u)\,\sigma_S(u)\,\sigma_X(u)\,du\big)$
<!-- YW5zOjA= -->
> The quanto theorem gives the $\mathbb Q^d$-drift $r_f-q-\rho(t)\sigma_S(t)\sigma_X(t)$ for $S$; integrating it gives $F_S\exp(-\int_0^T\rho\sigma_S\sigma_X\,du)=F_Se^{-\bar\rho\,\bar\sigma_S\bar\sigma_XT}$, with $\bar\rho$ the terminal correlation. The adjustment depends on the *integrated covariance*: multiplying root-mean-square vols by an instantaneous correlation overstates it when the vols peak at different times (Rebonato's example: exponent $0.0124$ against a naive $0.0311$). The half factor confuses the covariance with an Itô correction, and the plus sign is the Girsanov shift in the wrong direction.
> Ref: deck class-10, frames "Theorem: the quanto drift adjustment", "Worked example 8: what it means for a quanto" and "Pitfalls (3/3): markets"; rules/10_numeraire-fx-quanto.md, Key concepts (Quanto (Hull Ch. 30; Wystup 1.7.10)); Rebonato, Volatility and Correlation, Ch. 5; Hull 9th Global Ch. 30

Q: Onshore CIP in Brazil gives the cupom cambial $c=\Big(\frac{S\,(1+r_{\text{pre}})^{du/252}}{F}-1\Big)\frac{360}{dc}$, with $S$ the PTAX spot (BRL per USD), $F$ the DOL future, $r_{\text{pre}}$ the DI1 rate, $du$ business days and $dc$ calendar days to expiry. Which is $\partial c/\partial F$, and how does its size behave as expiry approaches?
- $+\frac{S(1+r_{\text{pre}})^{du/252}}{F^2}\,\frac{360}{dc}$, and it grows like $1/dc$ as $dc$ shrinks
- $-\frac{S(1+r_{\text{pre}})^{du/252}}{F}\,\frac{360}{dc}$, and it grows like $1/dc$ as $dc$ shrinks
- $-\frac{S(1+r_{\text{pre}})^{du/252}}{F^2}\,\frac{dc}{360}$, and it falls like $dc$ as $dc$ shrinks
- $-\frac{S(1+r_{\text{pre}})^{du/252}}{F^2}\,\frac{360}{dc}$, and it grows like $1/dc$ as $dc$ shrinks
<!-- YW5zOjM= -->
> Differentiate $S(1+r_{\text{pre}})^{du/252}F^{-1}$: the derivative is $-S(1+r_{\text{pre}})^{du/252}/F^2$, times the linear ACT/360 annualisation $360/dc$. A higher DOL means dollars bought forward are dearer, so the implied onshore dollar rate is lower. The factor $360/dc$ blows up near expiry, which is why one tick of the first DOL contract moves the short cupom by tens of basis points (a roll-effect threat in the measurement). Dropping the square forgets the chain rule on $1/F$; $dc/360$ inverts the annualisation.
> Ref: deck class-10, frames "Proposition: onshore CIP in Brazil", "Worked example 9: sensitivity and interpretation" and "Threats to the measurement"; rules/10_numeraire-fx-quanto.md, Key concepts (Brazil: the cupom cambial (CB Ch. 5–6; B3 Curves Manual)); Carreira–Brostowicz Ch. 5–6
> Similar: rules/10_numeraire-fx-quanto.md, Self-check question 5
