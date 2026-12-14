---
quiz: "Class 12 — Yield-curve construction and the risk-free rate: derivations"
tags:
  foundations: "Foundations: risk-free proxies and rate conventions"
  ois: "Discount factors, compounding, OIS and CDI"
  curve: "Bootstrapping and option-implied rates"
  risk: "DV01, key-rate deltas and the Jacobian"
---

## foundations

Q: Four estimates of "the" risk-free rate for one maturity come from Treasury zero rates, OIS swaps, box spreads on European options (put–call parity) and the DI1/CDI curve. Which pairing of each instrument with what its rate embeds is correct?
- Treasury: overnight funding and collateral; OIS: bank term credit and liquidity; box: options-market funding; DI1: onshore BRL funding
- Treasury: regulatory and tax demand; OIS: bank term credit and liquidity; box: the model-free risk-free rate; DI1: onshore BRL funding
- Treasury: regulatory and tax demand; OIS: overnight funding and collateral; box: the model-free risk-free rate; DI1: offshore USD funding
- Treasury: regulatory and tax demand; OIS: overnight funding and collateral; box: options-market funding; DI1: onshore BRL funding
<!-- YW5zOjM= -->
> Each estimate is the rate of a specific market. Treasuries sit below funding rates because of regulatory, tax and liquidity demand (Hull 9.1); OIS compounds the overnight rate that collateral earns, so it is the discount rate of collateralised trades; a box spread is a loan through the options market, so its rate includes that market's funding and margin costs; CDI/DI1 price onshore BRL interbank funding. Term indices (old LIBOR, EURIBOR), not OIS, carry bank credit. Report the estimates side by side on one basis, never one "instead of" another.
> Ref: deck class-12, frames "Motivation: which rate is ``risk-free''?", "What an option-implied rate measures" and "Threats to a valid curve"; rules/12_yield-curve-risk-free.md, Key concepts (Risk-free rate (Hull 9.1–9.3)); Hull 9th Global Ch. 9 (9.1 the risk-free rate); Tuckman–Serrat, Ch. 12 (Short-Term Rates and Their Derivatives)

Q: One discount factor $P=P(0,T)\in(0,1)$ is quoted as a rate under four conventions, each with its own year fraction: continuous $z_c$ over $T$, annual $z_a$ over $T$, simple $L$ over accrual $\tau$, and BRL exponential $r$ over $du$ business days (BUS/252). Which set of conversions is correct?
- $z_c=-\frac{\ln P}{T}$, $z_a=P^{-1/T}-1$, $L=\frac1\tau\big(\frac1P-1\big)$, $r=P^{-252/du}-1$
- $z_c=-\frac{\ln P}{T}$, $z_a=P^{-T}-1$, $L=\frac1\tau\big(1-P\big)$, $r=P^{-du/252}-1$
- $z_c=\frac{1-P}{T}$, $z_a=P^{-1/T}-1$, $L=\frac1\tau\big(\frac1P-1\big)$, $r=P^{-du/252}-1$
- $z_c=-\frac{\ln P}{T}$, $z_a=-\frac{\ln P}{T}$, $L=\frac1\tau\big(\frac1P-1\big)$, $r=P^{-252/du}-1$
<!-- YW5zOjA= -->
> Every convention is a way of writing the same $P$: $P=e^{-z_cT}=(1+z_a)^{-T}=\frac1{1+L\tau}=(1+r)^{-du/252}$, and each rate is obtained by inverting its own formula, so conversion always goes *through* $P$. $1-P$ over $\tau$ or $T$ is a discount-yield shortcut, not the simple or continuous rate; annual and continuous rates differ ($z_a=e^{z_c}-1$); the exponent $-du/252$ inverts the BUS/252 compounding. The year fractions come from different day counts (ACT/360, ACT/365F, 30/360, BUS/252), so a rate without its basis is not comparable to another.
> Ref: deck class-12, frames "Definition: discount factors and zero rates" and "Definition: day counts and compounding conventions"; rules/12_yield-curve-risk-free.md, Key concepts (Discount factors and rates); Common pitfalls; Hull 9th Global Ch. 4 (4.2 measuring interest rates); Tuckman–Serrat, Ch. 2 (Swap, Spot, and Forward Rates)

## ois

Q: A forward-starting OIS runs from $T_0$ to $T_n$ with fixed-leg accruals $\tau_i$ paid at $T_1,\dots,T_n$ and discount factors $P(0,T)$ from a single curve. Which fixed rate $S$ gives it zero value?
- $S=\frac{1-P(0,T_n)}{\sum_i\tau_iP(0,T_i)}$
- $S=\frac{P(0,T_0)-P(0,T_n)}{\sum_i\tau_iP(0,T_i)}$
- $S=\frac{P(0,T_0)-P(0,T_n)}{\sum_iP(0,T_i)}$
- $S=\frac{P(0,T_0)-P(0,T_n)}{\tau_nP(0,T_n)}$
<!-- YW5zOjE= -->
> The compounded floating leg telescopes to $P(0,T_0)-P(0,T_n)$, and the fixed leg is worth $S\sum_i\tau_iP(0,T_i)$ (the annuity); equating gives the formula. $1-P(0,T_n)$ is the spot-start special case $T_0=0$. Dropping $\tau_i$ treats every period as one year; the last option discounts the whole fixed leg as a single final payment.
> Ref: deck class-12, frames "Theorem: the compounded overnight leg telescopes" and "Proof: replication by rolling overnight"; rules/12_yield-curve-risk-free.md, Key concepts (Compounded overnight rate); Hull 9th Global Ch. 9 (9.2 the OIS rate); Tuckman–Serrat, Ch. 13 (Interest Rate Swaps)

Q: Between two pillars $t_1<t_2$ the curve is interpolated linearly in $\ln P(0,t)$. Using $f(t)=-\partial_t\ln P(0,t)$, what is the instantaneous forward on $(t_1,t_2)$?
- $f(t)=\frac{\ln P(t_1)-\ln P(t_2)}{t_2-t_1}$, constant on $(t_1,t_2)$
- $f(t)=\frac{\ln P(t_2)-\ln P(t_1)}{t_2-t_1}$, constant on $(t_1,t_2)$
- $f(t)=\frac{1}{t_2-t_1}\Big(\frac{P(t_1)}{P(t_2)}-1\Big)$, constant on $(t_1,t_2)$
- $f(t)=\frac{\ln P(t_1)-\ln P(t_2)}{t_2-t_1}\cdot\frac{t}{t_2}$, linear on $(t_1,t_2)$
<!-- YW5zOjA= -->
> If $\ln P$ is linear in $t$, its derivative is the constant slope $(\ln P(t_2)-\ln P(t_1))/(t_2-t_1)$, and $f$ is minus that: piecewise-flat forwards, positive when discount factors fall. The sign-flipped option forgets the minus in $f=-\partial_t\ln P$. The simple-compounded forward $F(t_1,t_2)$ is a different object; it equals the flat instantaneous forward only to first order.
> Ref: deck class-12, frames "Proposition: log-linear discount factors are flat forwards" and "Interpolation menu: what each does to forwards and hedges"; rules/12_yield-curve-risk-free.md, Key concepts (Interpolation (Henrard Ch. 4)); Henrard Ch. 4 (Interpolation)
> Similar: rules/12_yield-curve-risk-free.md, Self-check question 1

Q: DI1 vertices at $du_1<du_2$ business days have discount factors $P(du)=(1+r)^{-du/252}$. B3's flat-forward-252 rule keeps the daily forward constant per business day between vertices. Which interpolation gives $P(du)$ for $du_1<du<du_2$?
- $P(du)=P(du_1)+\frac{du-du_1}{du_2-du_1}\big(P(du_2)-P(du_1)\big)$
- $P(du)=P(du_1)\left(\frac{P(du_2)}{P(du_1)}\right)^{\frac{du_2-du}{du_2-du_1}}$
- $P(du)=P(du_1)\left(\frac{P(du_2)}{P(du_1)}\right)^{\frac{du-du_1}{du_2-du_1}}$
- $P(du)=P(du_1)\left(\frac{P(du_2)}{P(du_1)}\right)^{\frac{dc-dc_1}{dc_2-dc_1}}$
<!-- YW5zOjI= -->
> A constant forward per business day means $\ln P$ is linear in $du$, so the ratio $P(du_2)/P(du_1)$ is spread geometrically with exponent $(du-du_1)/(du_2-du_1)$: it returns $P(du_1)$ at $du_1$ and $P(du_2)$ at $du_2$. The exponent $(du_2-du)/(du_2-du_1)$ swaps the endpoints. Calendar days $dc$ break the 252 convention; linear in $P$ is not flat-forward.
> Ref: deck class-12, frames "Proposition: flat forward 252" and "Worked example 10 (cont.): interpolation and forward"; rules/12_yield-curve-risk-free.md, Key concepts (Interpolation, BRL flat-forward 252 (B3 Curves Manual)); Carreira–Brostowicz Ch. 3
> Similar: rules/12_yield-curve-risk-free.md, Self-check question 3

Q: A DI1 contract has rate $r$ (252 basis) and $du$ business days to expiry; the CDI fixings $\text{CDI}_i$ are annual rates on the same basis. Which settlement price $\text{PU}$ and daily accrual factor are correct?
- $\text{PU}=100{,}000\,(1+r)^{-dc/360}$ and accrual $\prod_i(1+\text{CDI}_i)^{1/252}$
- $\text{PU}=100{,}000\,(1+r)^{-du/252}$ and accrual $\prod_i(1+\text{CDI}_i)^{1/252}$
- $\text{PU}=100{,}000\,/\,(1+r\,du/252)$ and accrual $\prod_i(1+\text{CDI}_i/252)$
- $\text{PU}=100{,}000\,(1+r)^{-du/252}$ and accrual $\prod_i(1+\text{CDI}_i/360)$
<!-- YW5zOjE= -->
> BRL rates are exponential in business days over 252: $\text{PU}=100{,}000/(1+r)^{du/252}$, and each day's CDI accrues $(1+\text{CDI}_i)^{1/252}$. Dividing CDI by 360 imports the SOFR/€STR ACT/360 simple convention; simple interest over $du/252$ is the linear convention the BRL curve does not use.
> Ref: deck class-12, frames "Definition: the CDI and the Pré curve", "The DI1 future: quote, price, rounding (Carreira–Brostowicz 3.5)" and "Daily margin with CDI carry (Carreira–Brostowicz eqs. (18)–(21))"; rules/12_yield-curve-risk-free.md, Key concepts (Discount factors and rates; Compounded overnight rate); Carreira–Brostowicz Ch. 3

## curve

Q: OIS swaps with annual fixed payments are sorted by maturity, swap $n$ adding one pillar $P_n=P(0,T_n)$; its payment dates before $T_n$ are the pillars $P_1,\dots,P_{n-1}$, fixed accruals are $\tau_i$, the swaps start at $T_0$ with $P_0=P(0,T_0)$, and swap $n$ has par rate $S_n$. With a single curve, which expression bootstraps the new pillar?
- $P_n=\frac{P_0-S_n\sum_{i<n}\tau_iP_i}{1-S_n\tau_n}$
- $P_n=\frac{P_0+S_n\sum_{i<n}\tau_iP_i}{1+S_n\tau_n}$
- $P_n=\frac{1-S_n\sum_{i<n}\tau_iP_i}{1+S_n\tau_n}$
- $P_n=\frac{P_0-S_n\sum_{i<n}\tau_iP_i}{1+S_n\tau_n}$
<!-- YW5zOjM= -->
> The par condition is $S_n\big(\sum_{i<n}\tau_iP_i+\tau_nP_n\big)=P_0-P_n$ (fixed leg equals the telescoped floating leg). Only $P_n$ is unknown and the equation is linear in it: $P_n(1+S_n\tau_n)=P_0-S_n\sum_{i<n}\tau_iP_i$. The numerator with $1$ is the spot-start case $P_0=1$ only; the sign errors move $P_n$ to the wrong side. If a coupon date falls between pillars, its discount factor depends on $P_n$ through the interpolation and the scalar equation must be solved by Newton or Brent.
> Ref: deck class-12, frames "Proposition: sequential bootstrapping" and "Worked example 3: an OIS bootstrap (illustrative quotes)"; rules/12_yield-curve-risk-free.md, Key concepts (Bootstrapping (Henrard Ch. 5)); Henrard Ch. 5; Andersen–Piterbarg, Ch. 6 (Yield Curve Construction and Risk Management)

Q: European calls and puts with expiry $T$ trade at strikes $K_1,\dots,K_m$; put–call parity gives $y_i=C_i-P_i=\alpha-\beta K_i+\varepsilon_i$ with $\beta=D(T)$, the options market's discount factor, and $\alpha=D(T)F$. From least-squares estimates $\hat\alpha,\hat\beta$ and the standard error $\mathrm{se}(\hat\beta)$, which estimator of the continuously compounded rate $r_T$ and which delta-method standard error are correct?
- $\hat r_T=-\frac{\ln\hat\beta}{T}$ and $\mathrm{se}(\hat r_T)\approx\frac{\mathrm{se}(\hat\beta)}{T}$
- $\hat r_T=-\frac{\ln\hat\beta}{T}$ and $\mathrm{se}(\hat r_T)\approx\frac{\mathrm{se}(\hat\beta)}{\hat\beta\,T}$
- $\hat r_T=\frac{\ln\hat\beta}{T}$ and $\mathrm{se}(\hat r_T)\approx\frac{\mathrm{se}(\hat\beta)}{\hat\beta\,T}$
- $\hat r_T=-\frac1T\ln\frac{\hat\alpha}{\hat\beta}$ and $\mathrm{se}(\hat r_T)\approx\frac{\mathrm{se}(\hat\beta)}{\hat\beta\,T}$
<!-- YW5zOjE= -->
> Parity is linear in $K$ with slope $-D(T)$, so $\hat D=\hat\beta$ and $\hat r_T=-\ln\hat\beta/T$; the slope does not need the forward (dividends, borrow costs), which the intercept estimates as $\hat F=\hat\alpha/\hat\beta$. The delta method on $g(\beta)=-\ln\beta/T$ uses $g'(\beta)=-1/(\beta T)$, giving $\mathrm{se}(\hat\beta)/(\hat\beta T)$. Dropping $\hat\beta$ treats $\ln$ as linear; the positive sign gives a negative rate for $\beta<1$; $\ln(\hat\alpha/\hat\beta)=\ln\hat F$ is the forward, not a rate. The result is the options market's funding rate.
> Ref: deck class-12, frames "Theorem: put–call parity", "Proposition: the parity regression estimates $D(T)$" and "Worked example 9: parity regression and box (illustrative quotes)"; rules/12_yield-curve-risk-free.md, Common pitfalls; Hull 9th Global Ch. 11 (put–call parity)

## risk

Q: A zero-coupon bond pays notional $N$ at $T$ and is priced with continuous zero rate $z$, $V=Ne^{-zT}$. With the convention $\text{DV01}=-\frac{\partial V}{\partial z}\times10^{-4}$, which is its DV01?
- $\text{DV01}=-NTe^{-zT}\times10^{-4}$
- $\text{DV01}=Ne^{-zT}\times10^{-4}$
- $\text{DV01}=NTe^{-zT}\times10^{-4}$
- $\text{DV01}=\frac{NT}{1+z}e^{-zT}\times10^{-4}$
<!-- YW5zOjI= -->
> $\partial V/\partial z=-NTe^{-zT}$, so with the leading minus the DV01 is positive: $NTe^{-zT}\times10^{-4}$, the value gained for a 1 bp fall. The negative option drops the sign convention; omitting $T$ forgets the chain rule; the $1/(1+z)$ factor is the modified-duration adjustment for annual compounding, which does not arise with $e^{-zT}$.
> Ref: deck class-12, frames "Definition: DV01" and "Worked example 11 (Hull, Practice Question 4.22): duration and convexity"; rules/12_yield-curve-risk-free.md, Key concepts (Risk); Hull 9th Global Ch. 4 (4.8–4.9 duration and convexity); Tuckman–Serrat, Ch. 4 (DV01, Duration, and Convexity)

Q: A book has par-quote gradient $\nabla_qV$ and is hedged with the curve instruments themselves, whose present values have sensitivity matrix $\partial\text{PV}_{\text{hedges}}/\partial q$ to the quotes. Which hedge notionals $h$ neutralise all key rates?
- $h=-\big(\partial\text{PV}_{\text{hedges}}/\partial q\big)^{-1}\nabla_qV$
- $h=+\big(\partial\text{PV}_{\text{hedges}}/\partial q\big)^{-1}\nabla_qV$
- $h=-\big(\partial\text{PV}_{\text{hedges}}/\partial q\big)^{-1}J^{-\top}\nabla_qV$
- $h=-\big(\partial\text{PV}_{\text{hedges}}/\partial q\big)\,\nabla_qV$
<!-- YW5zOjA= -->
> Neutrality requires $\nabla_qV+(\partial\text{PV}_{\text{hedges}}/\partial q)\,h=0$, so $h=-(\cdot)^{-1}\nabla_qV$; with the curve instruments as hedges each one moves exactly one bucket and the matrix is diagonal. The plus sign doubles the risk. Applying $J^{-\top}$ again converts a gradient that is already in quote space.
> Ref: deck class-12, frames "Theorem: par-to-zero risk transform (implicit function theorem)" and "Worked example 12 (cont.): the hedge"; rules/12_yield-curve-risk-free.md, Key concepts (Par-to-zero transform); Henrard Ch. 6 (6.7 Portfolio hedging); Tuckman–Serrat, Ch. 5 (Key-Rate, Partial, and Forward-Bucket '01s and Durations)
