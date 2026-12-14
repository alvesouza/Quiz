---
quiz: "Class 12 — Yield-curve construction and the risk-free rate: foundations"
tags:
  foundations: "Foundations: problem, conditions, result"
  formal-setup: "Formal setup: curve objects, instruments, model"
  conditions: "Solution conditions: repricing, no-arbitrage, discounting"
  assumptions: "Assumptions and what they buy"
  formal-results: "Formal results: theorems with hypotheses"
  empirics: "Estimation and empirical tests"
---

## foundations

Q: A curve is built from $n$ market quotes $q\in\mathbb R^n$ with unknowns $z\in\mathbb R^n$ at the pillars, residuals $R_i(z)=\text{model}_i(z)-q_i$ and Jacobian $J_{ik}=\partial R_i/\partial z_k$. Which formulation of the calibration problem and its solution condition is correct?
- Find $z$ with $R(z)=0$, one pillar per instrument so $J$ is square; iterate $z\leftarrow z-J^{-1}R(z)$ until every input reprices exactly
- Minimise $\sum_iR_i(z)^2$ over more pillars than instruments, so $J$ is wide; accept any $z$ whose residuals are small as the curve
- Find $z$ with $R(z)=0$, one pillar per instrument; iterate $z\leftarrow z-J^\top R(z)$ until the forward curve is smooth everywhere
- Fit a spline through the quotes $q_i$ directly, so no Jacobian is needed, and accept that the inputs then reprice only approximately
<!-- YW5zOjA= -->
> Bootstrapping is root-finding: the curve must reprice every input exactly, $R(z)=0$, with one unknown per instrument so that the system is square and Newton's step $J^{-1}R$ is defined. With local interpolation and sorted maturities $J$ is near lower-triangular, which is why a sequential bootstrap works. Least squares over extra pillars is smoothing (the estimation problem of the next class), not exact calibration; $J^\top$ is not the inverse; quotes are prices of instruments, not points of the curve.
> Ref: deck class-12, frames "Global calibration: Newton on all pillars" and "Proposition: sequential bootstrapping"; rules/12_yield-curve-risk-free.md, Key concepts (Bootstrapping (Henrard Ch. 5)); Henrard Ch. 5 (5.6 Root-finding and Jacobian); Andersen–Piterbarg, Ch. 6 (Yield Curve Construction and Risk Management)

Q: An OIS floating leg over $[T_s,T_e]$ pays $\prod_k(1+r_k\delta_k)-1$ at $T_e$, with overnight fixings $r_k$ and day fractions $\delta_k$, and $P(0,T)$ is the discount curve. Which statement of the leg's value, with the hypothesis it needs, is correct?
- Worth $P(0,T_s)-P(0,T_e)$ for any index, since rolling any term deposit from $T_s$ to $T_e$ is a self-financing strategy
- Worth $\sum_k\delta_kr_kP(0,T_e)$ with today's fixings, since each fixing is paid at $T_e$ and discounted on the OIS curve
- Worth $P(0,T_s)-P(0,T_e)$ when one curve discounts and projects, since 1 invested overnight at $T_s$ and rolled is self-financing
- Worth $P(0,T_s)-P(0,T_e)$ only with deterministic overnight rates, since otherwise the product of fixings has no price today
<!-- YW5zOjI= -->
> One unit invested at $T_s$ and rolled overnight grows to exactly $\prod_k(1+r_k\delta_k)$ at $T_e$ whatever the fixings, so that payment is worth $P(0,T_s)$ today; subtracting the unit paid at $T_e$ gives $P(0,T_s)-P(0,T_e)$. The hypothesis is single-curve: the overnight rate that accrues is the one that discounts. No assumption on deterministic rates is needed; for a term index whose projection curve differs from $P_D$, telescoping fails.
> Ref: deck class-12, frames "Theorem: the compounded overnight leg telescopes" and "Proof: replication by rolling overnight"; rules/12_yield-curve-risk-free.md, Key concepts (Compounded overnight rate); Hull 9th Global Ch. 9 (9.2 the OIS rate, 9.3 OIS discounting)

## formal-setup

Q: Let $P(0,T)$ be the price of one unit paid at $T$. Which set of definitions is correct for the continuous zero rate $z(T)$, the simple forward $F$ over $[T_1,T_2]$ with accrual $\tau$, and the instantaneous forward $f(0,T)$?
- $P=e^{-z(T)T}$; $F=\frac1\tau\bigl(\frac{P(0,T_2)}{P(0,T_1)}-1\bigr)$; $f(0,T)=-\partial_T\ln P(0,T)$
- $P=e^{-z(T)T}$; $F=\frac1\tau\bigl(\frac{P(0,T_1)}{P(0,T_2)}-1\bigr)$; $f(0,T)=-\partial_T\ln P(0,T)$
- $P=e^{-z(T)T}$; $F=\frac1\tau\bigl(\frac{P(0,T_1)}{P(0,T_2)}-1\bigr)$; $f(0,T)=-\partial_TP(0,T)$
- $P=e^{-z(T)/T}$; $F=\frac1\tau\bigl(\frac{P(0,T_1)}{P(0,T_2)}-1\bigr)$; $f(0,T)=-\partial_T\ln P(0,T)$
<!-- YW5zOjE= -->
> One unit at $T_2$ is worth $P(0,T_2)/P(0,T_1)$ at $T_1$, so the simple forward that accrues over $\tau$ is $\frac1\tau(P_1/P_2-1)$, positive when the curve discounts. The instantaneous forward is minus the log-derivative, so $P(0,T)=e^{-\int_0^Tf}$ and $z(T)=\frac1T\int_0^Tf$. The inverted ratio gives a negative forward for positive rates; dropping the log gives a rate scaled by $P$; $z/T$ is dimensionally wrong.
> Ref: deck class-12, frames "Definition: discount factors and zero rates" and "Definition: forward rates"; rules/12_yield-curve-risk-free.md, Key concepts (Discount factors and rates); Hull 9th Global Ch. 4 (4.5 zero rates, 4.6 forward rates); Brigo–Mercurio, Ch. 1 (1.2 Zero-Coupon Bonds and Spot Interest Rates, 1.4 Forward Rates)

Q: In the multi-curve framework $P_D$ is the OIS discount curve, $P_j$ the projection curve of a term index $j$ with forwards $F_j(0;t_{k-1},t_k)=\frac1{\tau_k}\bigl(\frac{P_j(0,t_{k-1})}{P_j(0,t_k)}-1\bigr)$, and $F_D$ the forward implied by $P_D$. Which is the PV of a swap receiving index $j$ (accruals $\tau_k$, dates $t_k$) and paying fixed $K$ (accruals $\tau_i$, dates $T_i$)?
- $\sum_k\tau_kP_j(0,t_k)F_j(0;t_{k-1},t_k)-K\sum_i\tau_iP_j(0,T_i)$
- $\sum_k\tau_kP_D(0,t_k)F_D(0;t_{k-1},t_k)-K\sum_i\tau_iP_D(0,T_i)$
- $\sum_k\tau_kP_D(0,t_k)F_j(0;t_{k-1},t_k)-K\sum_i\tau_iP_j(0,T_i)$
- $\sum_k\tau_kP_D(0,t_k)F_j(0;t_{k-1},t_k)-K\sum_i\tau_iP_D(0,T_i)$
<!-- YW5zOjM= -->
> Discounting and projection are separate primitives: every cashflow of a collateralised swap is discounted on $P_D$, while the floating amounts are the index forwards read from $P_j$. Discounting on the index curve is the single-curve habit the course warns against; projecting the index from $P_D$ ignores the credit and liquidity premium in the term rate; mixing curves between the legs prices the fixed leg on the wrong curve.
> Ref: deck class-12, frames "Definition: projection curve and multi-curve swap" and "The build order"; rules/12_yield-curve-risk-free.md, Key concepts (Multi-curve (Henrard Ch. 2–3)); Henrard Ch. 2

## conditions

Q: Zero-coupon bonds maturing at $T_1<T_2$ trade at $P_1,P_2$, $\tau$ is the accrual of $[T_1,T_2]$, and a futures contract on the same period quotes a rate. Which condition fixes the FRA rate $K$ (borrow 1 at $T_1$, repay $1+K\tau$ at $T_2$), and why can the futures rate not stand in for it at long maturities?
- $K=\frac1\tau(P_2/P_1-1)$ by replication with the two bonds; the futures rate equals it, because both contracts lock in the same rate for the same period
- $K=\frac1\tau(P_1/P_2-1)$, valid only under deterministic rates; daily settlement makes the futures rate lower than the forward rate
- $K=\frac1\tau(P_1/P_2-1)$ by static replication, model-free; daily settlement correlated with rates puts the futures rate above it
- $K=\frac1\tau(P_1/P_2-1)$ by static replication, model-free; the futures rate sits below it by the convexity term $\frac12\sigma^2T_1T_2$
<!-- YW5zOjI= -->
> Long one $T_1$-bond and short $1+K\tau$ bonds maturing at $T_2$ replicate the FRA, so zero value forces $1+K\tau=P_1/P_2$, with no assumption on rate dynamics. A futures contract is settled daily, and its gains and losses are reinvested or financed at rates correlated with the contract, so the futures rate exceeds the forward; in Ho–Lee the gap is $\frac12\sigma^2T_1T_2$ (Hull eq. 6.3), negligible at the short end and tens of basis points at eight years. The inverted ratio gives a negative rate for a falling curve; the adjustment is subtracted from the futures rate, not added.
> Ref: deck class-12, frames "Proposition: the forward rate is fixed by no-arbitrage" and "Futures are not forwards: the convexity adjustment"; rules/12_yield-curve-risk-free.md, Common pitfalls; Hull 9th Global Ch. 4 (4.6 forward rates), Ch. 6 (eq. 6.3, convexity adjustment); Tuckman–Serrat, Ch. 12 (Short-Term Rates and Their Derivatives)

Q: A derivative is fully collateralised under a CSA whose cash collateral earns the overnight rate, and $P_D$ is the OIS curve. Which discounting condition follows, and what would break if a term-index curve were used instead?
- Funding the trade costs the overnight rate, so cashflows are discounted on $P_D$; a term-index curve embeds bank credit and liquidity premia
- Funding costs the term-index rate, so cashflows are discounted on the index curve $P_j$; OIS discounting would ignore counterparty credit
- Funding costs the Treasury rate, so cashflows are discounted on the Treasury zero curve; OIS and index curves both embed bank credit
- Funding costs the overnight rate, so every index forward is projected from $P_D$; a separate projection curve would double-count credit
<!-- YW5zOjA= -->
> Collateral earning the overnight rate means the trade is funded at that rate, so the no-arbitrage discount curve for its cashflows is the OIS curve. Term indices carry bank credit and liquidity, so discounting on them misvalues the trade; they still need their own projection curves for the forwards. Treasury yields sit below funding rates for tax, regulatory and liquidity reasons and are not the funding rate of a collateralised swap.
> Ref: deck class-12, frames "Why OIS discounting" and "Worked example 7 (cont.): answer and interpretation"; rules/12_yield-curve-risk-free.md, Key concepts (Risk-free rate (Hull 9.1–9.3); Multi-curve); Hull 9th Global Ch. 9 (9.1 the risk-free rate, 9.3 OIS discounting)

## assumptions

Q: Curve pillars are calibrated and an interpolation is chosen between them. Compared with a natural cubic spline on zero rates, what does linear interpolation on $\ln P$ buy, and at what cost?
- Smooth, continuous instantaneous forwards (as from a spline); the cost is non-locality, since one quote moves distant forwards
- Positive, continuous and almost local forwards (as with monotone convex); the cost is that sequential bootstrapping fails
- Forwards that jump at every pillar and drift in between (as linear on zeros); the cost is that inputs no longer reprice exactly
- Piecewise-flat forwards and locality (each quote moves only its own segment); the cost is a saw-tooth forward curve
<!-- YW5zOjM= -->
> Linear in $\ln P$ means $-\partial_T\ln P$ is constant on each segment: piecewise-flat forwards. A bump to one quote changes only the segment it controls, so hedges stay local and the bootstrap stays sequential; the price is a saw-tooth forward curve. A spline buys smoothness at the cost of non-locality (a bump at 10y moves forwards at 2y) and can oscillate. Every interpolation reprices the inputs; that is enforced by the root-finder, not the interpolator.
> Ref: deck class-12, frames "Proposition: log-linear discount factors are flat forwards" and "Interpolation menu: what each does to forwards and hedges"; rules/12_yield-curve-risk-free.md, Key concepts (Interpolation (Henrard Ch. 4)); Henrard Ch. 4 (Interpolation)

Q: A DI1 future pays nothing at entry, has $\text{FUT}(T,T)=100{,}000$, and a long-PU position receives the margin $\text{FUT}(t)-c_{t-1}\text{FUT}(t-1)$ each business day, where $c_{t-1}$ is the CDI growth factor over the step $t-1\to t$ and $\beta_t$ the CDI account. What does the assumption that $c_{t-1}$ is known at $t-1$ buy?
- It makes $\text{FUT}(t)$ itself a martingale under the CDI measure, so the DI1 rate needs a futures–forward convexity adjustment as in Hull's formula
- It lets $\beta_t$ leave the conditional expectation, so $\text{FUT}(t)/\beta_t$ is a martingale and $\text{PU}/100{,}000$ is the CDI discount factor
- It makes the CDI deterministic over the whole life of the contract, so the DI1 price equals $100{,}000$ discounted at today's CDI fixing
- It removes the one-day payment lag of the margin, which is the only source of difference between the DI1 rate and the forward CDI rate
<!-- YW5zOjE= -->
> No arbitrage under the numeraire $\beta$ gives $0=\mathbb E^{\mathbb Q}_{t-1}[M_t/\beta_t]$; with $\beta_t=c_{t-1}\beta_{t-1}$ known at $t-1$ it leaves the expectation, so $\mathbb E_{t-1}[\text{FUT}(t)]=c_{t-1}\text{FUT}(t-1)$ and $\text{FUT}/\beta$ is a martingale. Iterating to $T$ gives $\text{FUT}(t)=\mathbb E_t[100{,}000\,\beta_t/\beta_T]$: the PU *is* a CDI discount factor, so the DI1 needs no convexity adjustment, unlike an ordinary future whose plain price is the martingale. The assumption is one step ahead only; future CDI stays random. It fails on days with two fixings across a holiday.
> Ref: deck class-12, frames "Theorem: the DI1 price is a CDI-discounted expectation", "Proof (1/2): one step" and "Proof (2/2): iterate to maturity"; rules/12_yield-curve-risk-free.md, Key concepts (Compounded overnight rate); Carreira–Brostowicz Ch. 3 (3.6)

## formal-results

Q: Bootstrap residuals $R_i(z)=\text{model}_i(z)-q_i$ define the pillar values $z(q)$ implicitly from the quotes $q$, with $J=\partial\,\text{model}/\partial z$ and $V$ a portfolio value. Which statement of the implicit-function result for par sensitivities is correct?
- $\nabla_qV=J\,\nabla_zV$, valid for any interpolation, and it needs one re-bootstrap per quote to evaluate
- $\nabla_qV=J^{-1}\nabla_zV$, valid only when $J$ is triangular, so it holds for sequential bootstrapping alone
- $\nabla_qV=J^{-\top}\nabla_zV$, valid where $J$ is invertible; one linear solve maps zero risk to par risk
- $\nabla_qV=J^{\top}\nabla_zV$, valid where $J$ is invertible; one matrix product maps zero risk to par risk
<!-- YW5zOjI= -->
> Differentiating $\text{model}(z(q))=q$ gives $J\,\partial z/\partial q=I$, so $\partial z/\partial q=J^{-1}$ when $J$ is invertible (the hypothesis of the implicit function theorem). The chain rule then gives $\nabla_qV^\top=\nabla_zV^\top J^{-1}$, i.e. $\nabla_qV=J^{-\top}\nabla_zV$. Triangularity is not needed, and with AAD for $\nabla_zV$ no re-bootstrap per quote is required; using $J$ or $J^\top$ inverts the mapping.
> Ref: deck class-12, frame "Theorem: par-to-zero risk transform (implicit function theorem)"; rules/12_yield-curve-risk-free.md, Key concepts (Par-to-zero transform; AAD for curve risk); Henrard Ch. 5 (5.6), App. C.3

Q: Key-rate deltas $\text{KR}_k=V(q+h\,e_k)-V(q)$ bump each par quote $q_k$ by $h$ (one basis point) and re-bootstrap, with $V$ a portfolio value and $e_k$ the $k$-th unit vector. Which statement about $\sum_k\text{KR}_k$ is correct, with its hypotheses?
- It equals the parallel zero-rate DV01 exactly, for any bump size, because tent shifts of zero rates sum to a parallel shift
- It equals the parallel par DV01 exactly for any bump size, because the bootstrap map $q\mapsto z(q)$ is linear in the quotes
- It equals the parallel par DV01 only under local interpolation; with a spline the two can differ already at first order
- It equals the parallel par DV01 to first order, because $q\mapsto z(q)$ is smooth; large bumps or bumping zeros break it
<!-- YW5zOjM= -->
> The bootstrap is a smooth map of the quotes, so to first order $\sum_k\text{KR}_k=\nabla_qV\cdot\mathbf 1\,h$, the derivative along a parallel par shift. Nonlinearity makes the identity approximate for finite bumps, and bumping zero rates is a different object from bumping par quotes. Smoothness, not locality, is the hypothesis: a spline is non-local but still smooth. The map is not linear.
> Ref: deck class-12, frames "Definition and theorem: key-rate deltas sum to the parallel DV01" and "Worked example 12 (cont.): key rates by IFT vs bump"; rules/12_yield-curve-risk-free.md, Key concepts (Risk); Nawalkha–Soto–Beliaeva Ch. 9 (Key Rate Durations); Tuckman–Serrat, Ch. 5

## empirics

Q: The BRL Pré curve is built from DI1 settlements, $\text{PU}=100{,}000/(1+r)^{du/252}$ with $du$ Brazilian business days, interpolated flat-forward-252 between vertices $du_1<du<du_2$. Which construction and acceptance test match the course?
- $P(du)=P(du_1)\bigl(P(du_2)/P(du_1)\bigr)^{\frac{du-du_1}{du_2-du_1}}$ on the B3 calendar; accept if B3's vertices are matched to below $0.1$ bp
- $P(du)$ linear in $du$ between $P(du_1)$ and $P(du_2)$ on a calendar-day count; accept if B3's vertices are matched to below $0.1$ bp
- $P(du)=P(du_1)\bigl(P(du_2)/P(du_1)\bigr)^{\frac{du-du_1}{du_2-du_1}}$ on a calendar-day count; accept if the fitted forwards look smooth to the eye
- Rates $r$ linear in $du$ between the vertices on the B3 calendar; accept if every DI1 settlement reprices to within one basis point of B3
<!-- YW5zOjA= -->
> Flat-forward-252 is linear interpolation of $\ln P$ in business days: a constant overnight forward between DI1 vertices, counted on the B3 holiday calendar. The course's test is external: the curve must reproduce B3's published DI x Pré vertices to below $0.1$ bp, and every input must reprice. Calendar days, or a missing holiday, shift discount factors by about one day of CDI; smoothness is not a validation criterion for this curve.
> Ref: deck class-12, frames "Proposition: flat forward 252", "Data and estimators" and "Pitfalls (1/3): conventions"; rules/12_yield-curve-risk-free.md, Key concepts (Interpolation, BRL flat-forward 252 (B3 Curves Manual)); Common pitfalls; Carreira–Brostowicz Ch. 3

Q: A box spread on European index options with strikes $K_1<K_2$ and expiry $T$ costs $B$ and pays $K_2-K_1$ in every state, giving $r^{\text{box}}_T=-\frac1T\ln\frac{B}{K_2-K_1}$. How should this estimate be read and compared with other short rates?
- As the model-free risk-free rate, since it needs no model; it should replace T-bill and SOFR estimates and needs no day-count conversion
- As the options market's funding rate; report it beside T-bills and compounded SOFR on one basis, built from simultaneous European quotes
- As the risk-free rate for American options only, whose early-exercise right removes the funding premium from the box payoff
- As the options market's funding rate; compare it with T-bills directly in their quoted money-market basis, as both are discount rates
<!-- YW5zOjE= -->
> The box is a loan through the options market, so its rate includes that market's funding and margin costs: a rate of a specific market, not "the" risk-free rate. A valid comparison converts every estimate (T-bill, compounded SOFR, box) to one basis, such as continuous ACT/365. Threats: non-synchronous or stale quotes, AM versus PM settlement shifting the effective $T$, and American options, whose early exercise breaks parity. A box on two strikes is noisy; the parity regression across all strikes averages the quote noise out.
> Ref: deck class-12, frames "Theorem: the box spread is a zero-coupon bond", "What an option-implied rate measures" and "Threats to a valid curve"; rules/12_yield-curve-risk-free.md, Common pitfalls; Hull 9th Global Ch. 11
