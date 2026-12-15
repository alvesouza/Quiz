---
quiz: "2026-12-15 · 02 · Topic 2A — Valuation, discount rates and the frictionless MM benchmark (simple foundations)"
tags:
  t2a-found: "Foundations — Topic 2A: present value, discount rates, complete markets and MM I"
  t2a-deck: "Deck statements — Topic 2A: IRR and covenants"
---

## t2a-found

Q: The deck prices an asset as $P_A = \sum_{t=1}^{T} E[\tilde d_t]/(1+r_t)^t$, where $\tilde d_t$ is the random cash flow at date $t$. What does it say about the rate $r_t$ in this formula?
- It is the realised rate of return of the asset, which is known once the cash flows $\tilde d_t$ are paid, so it is fixed at the valuation date.
- It is the expected return $E[\tilde r_t]$; the realised return $\tilde r_t$ is random because the cash flows are, so it can land above or below $r_t$.
- It is the risk-free rate, since taking expectations of $\tilde d_t$ already removes the risk of the cash flows and leaves only the time value of money.
- It is the firm's contracted borrowing rate, since the asset must earn at least the interest the firm pays on the debt that finances its purchase.
<!-- YW5zOjE= -->
> This is the formal setup of valuation in the deck: the price is the expected present value of future cash flows discounted at the expected (required) return. The realised return is a random variable; "$\tilde r_t$ can be bigger or smaller than $r_t = E[\tilde r_t]$". Expectations do not remove risk — the risk premium sits in $r_t$ — and the deck values the asset "regardless of how it will be financed".
> Ref: Topic2A.pdf slides 2–4 (valuation formula, realised vs expected return) and slide 3 ("regardless of how it will be financed"); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 7 §7.2 (p. 240); Amaro de Matos Ch. 1 §1.1.7 (p. 15)

Q: According to the deck, what does the discount rate used in valuation compensate investors for?
- Only for bearing risk, since the time value of money is already captured by forecasting cash flows in nominal terms and needs no separate term.
- For the default risk of the firm's debt, since that is the only risk an asset pricing model such as the CAPM or Fama–French can price.
- For the realised volatility of the asset, so the discount rate equals the risk-free rate plus the standard deviation of the asset's past returns.
- For delaying consumption, through the risk-free rate, and for bearing risk, through a risk premium given by an asset pricing model such as the CAPM.
<!-- YW5zOjM= -->
> The deck writes "discount rate = required expected return = risk-free rate + risk-premium", labelling the first term "compensation for delaying consumption" and the second "compensation for bearing risk", with the premium coming from an asset pricing model (CAPM, Fama–French) that reflects the riskiness of the cash flows. Under the CAPM the relevant risk is systematic ($\beta$), not total volatility.
> Ref: Topic2A.pdf slides 7–8 (discount rate decomposition; CAPM $r = r_f + \beta(E[\tilde r_m] - r_f)$); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.3.1 (p. 293) and §8.4.2 (p. 296)

Q: How does the deck say each input of the CAPM discount rate is estimated in practice?
- The risk-free rate from government bond yields at maturities matching the project's duration, the market premium from consensus values, and beta from past data.
- The risk-free rate from the overnight interbank rate, the market premium from last year's realised market return, and beta from the firm's own accounting earnings.
- The risk-free rate from the yield on the firm's own bonds, the market premium from analysts' forecasts for the next quarter, and beta from the firm's debt-equity ratio.
- The risk-free rate from long-run inflation targets, the market premium from the average return on corporate bonds, and beta from the project's expected cash flows.
<!-- YW5zOjA= -->
> This is the measurement side of the valuation model. The deck: "we usually use government bond yields at maturities representative of the duration of the project"; for the market premium "we usually use slow-moving consensus approximations"; and for traded securities beta is estimated "using past data". The open problem it then raises — projects have no return history — is what motivates comparables.
> Ref: Topic2A.pdf slide 9 ("Estimation of discount rates using the CAPM"); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.4.2 (p. 296)

Q: To unlever a comparable firm's equity beta, an analyst needs the beta of its debt, $\beta_D$, but the firm's debt is bank debt and trade credit that does not trade. What does the deck suggest?
- Set $\beta_D$ equal to the equity beta $\beta_E$, since debt and equity are claims on the same assets and must therefore share the same systematic risk.
- Infer $\beta_D$ from the firm's accounting interest rate, since the rate it pays on loans already reflects how its debt covaries with the market.
- Use the beta of bond indices with the same credit rating, or, when leverage is low and default very unlikely, treat the debt as risk-free with $\beta_D = 0$.
- Drop the debt from the calculation and use $\beta_E$ as the asset beta, since debt that does not trade carries no systematic risk to be measured.
<!-- YW5zOjI= -->
> The deck's measurement fix: "we can only estimate the systematic risk of the comparable firm's equity"; debt is often untraded ("bank debt, trade credit, illiquid bonds"), so "look at bond indices with the same credit rating", and "when leverage is low ... we can assume that debt is risk-free and $\beta_D = 0$". Using $\beta_E$ as the asset beta overstates asset risk for a levered firm — the deck's point that equity risk rises with leverage.
> Ref: Topic2A.pdf slides 10–12 (comparables; "The equity risk $\beta_E$ of a highly levered firm overestimates the risk of its assets"); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.A.1 (p. 319)

Q: A firm with market values $D$ of debt and $E$ of equity distributes all its asset cash flows to its debt- and equityholders. Which statement of the asset-beta result, and of why it holds, matches the deck?
- $\beta_A = \frac{E}{D+E}\beta_E + \frac{D}{D+E}\beta_D$, which holds only for expected returns, so it must be estimated from analysts' forecasts rather than from past realised returns.
- $\beta_A = \beta_E - \frac{D}{E}\beta_D$, which follows because equity is the residual claim, so the risk of debt is subtracted from the risk of equity to get the risk of the assets.
- $\beta_A = \frac{E}{D+E}\beta_E + \frac{D}{D+E}\beta_D$, which holds because the asset return is the value-weighted average of equity and debt returns and covariance is linear.
- $\beta_A = \frac{D}{D+E}\beta_E + \frac{E}{D+E}\beta_D$, which holds because each claim's weight equals the share of the asset risk it absorbs, and debt absorbs it first.
<!-- YW5zOjI= -->
> Holding a fraction of the assets equals holding the same fractions of debt and equity, so $\tilde r_A = \frac{E}{D+E}\tilde r_E + \frac{D}{D+E}\tilde r_D$ — for realised as well as expected returns. With the weights constant, linearity of covariance gives the beta formula: "the systematic risk of assets is a weighted average of the systematic risk of debt and equity". The weights are each claim's value share, not swapped, and the relation is used with betas estimated from past returns.
> Ref: Topic2A.pdf slides 17–21 (unlevering $\beta_E$; "As covariance is a linear operator"); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.A.1 (p. 319); Amaro de Matos Ch. 1 §1.2.5 (p. 26)

Q: In a one-period economy with a finite set of states of the world, when does the deck call the market complete?
- When a contingent claim for every state can be built by buying and short-selling traded securities; the claims themselves need not be traded.
- When a contingent claim paying 1 in each state is explicitly listed and traded on an exchange, so its price can be read directly from market quotes.
- When the number of traded securities exceeds the number of states, so that every investor can hold a portfolio diversified across all the states.
- When every investor can borrow and lend at the risk-free rate, so that any payment due in a future state can be moved to the present at that rate.
<!-- YW5zOjA= -->
> The deck: "the market is complete when it is possible to construct contingent claims for every possible state of the world"; "the contingent claim does not have to be traded explicitly"; investors "only need to be able to synthesize or replicate all contingent claims by combining (buying and short-selling) traded securities". What matters is spanning, not the count of securities or access to a riskless rate alone. Completeness is what lets the deck price any asset by the law of one price.
> Ref: Topic2A.pdf slides 48–54 (market completeness, contingent claims); Tirole Ch. 2 §2.2 (p. 77); Amaro de Matos Ch. 1 §1.2.1 (p. 18) and §1.2.2 (p. 22)

Q: Which statement about arbitrage and its absence in equilibrium matches the deck?
- An arbitrage is any portfolio with a positive expected return and no initial cost; it disappears in equilibrium only if every investor is rational and risk-neutral.
- An arbitrage is a trade that beats the market on average; it disappears in equilibrium as long as markets are complete, whatever investors' preferences are.
- An arbitrage is buying an asset below its book value; it disappears in equilibrium once all investors share the same information about the firm's cash flows.
- An arbitrage is a free lunch or a money machine; it cannot exist in equilibrium provided at least one rational investor prefers more to less.
<!-- YW5zOjM= -->
> The deck defines an arbitrage as a portfolio with a positive payoff today and nothing owed later ("free lunch"), or one with zero cost today and a nonnegative payoff in every state, strictly positive with positive probability ("money machine"). The equilibrium condition needs only "at least one rational investor who prefers more to less (non-satiation)", not unanimity or risk neutrality, and it implies the law of one price. A positive expected return is not an arbitrage.
> Ref: Topic2A.pdf slides 50–51 (law of one price; definitions of arbitrage); Tirole Ch. 2 §2.2 (p. 77); Amaro de Matos Ch. 1 §1.2.2 (Prop. 1.2.1, p. 22)

Q: Which statement of Modigliani–Miller proposition I, and of how it is proved, matches the deck?
- In a frictionless economy the firm's equity value is independent of its capital structure; the proof shows that dividends and interest have equal present values.
- In a frictionless economy total firm value is independent of capital structure, $D_L + E_L = V_U$; it is proved by showing a value gap between two such firms is an arbitrage.
- In any economy with competitive lenders total firm value is independent of capital structure, $D_L + E_L = V_U$; it is proved by showing that debt and equity earn the same return.
- In a frictionless economy total firm value rises with leverage up to the point where debt turns risky; it is proved by comparing expected returns of debt and of equity.
<!-- YW5zOjE= -->
> The deck states "(MM I) In a frictionless economy, total firm value is independent of the capital structure choice", equivalently $D_L + E_L = V_L = V_U = E_U$, so $r_{WACC}$ does not depend on $D$ and $E$. The proof is by contradiction: if two firms differing only in capital structure had different values, investors could undo or create leverage on their own accounts and earn an arbitrage. Equity value alone does change with leverage, and debt and equity do not earn the same return (MM II).
> Ref: Topic2A.pdf slides 82–89 (MM assumptions, statement, arbitrage proof) and 101–102 ("Another way to state MM I"; conservation of value); Tirole Ch. 2 §2.2 (p. 77); Amaro de Matos Ch. 2 §2.1.1 (Prop. 2.1.1, p. 42); Higgins (13th ed.) Ch. 6 §6.A.1 (p. 224)

## t2a-deck

Q: Project A costs 1000 today and pays 1500 next year; project B pays the firm 1000 today and costs it 1500 next year. Both have an IRR of 50%. Which pitfall of the IRR rule does the deck use this pair to illustrate?
- The IRR rule cannot tell lending from borrowing: both have the same IRR, yet at a 10% rate project A has a positive NPV and project B a negative NPV.
- The IRR can have multiple solutions: each project has two IRRs, 50% and 10%, so the rule gives contradictory advice depending on which root is used.
- The IRR rule ignores scale: both have the same IRR, yet project A is ten times larger, so it adds more value at any discount rate below 50%.
- The IRR does not exist for these cash flows: no rate sets their NPV to zero, so the rule gives no advice and the NPV rule must be used in its place.
<!-- YW5zOjA= -->
> The deck lists three IRR pitfalls — multiple solutions, non-existence, and "It cannot distinguish lending vs borrowing" — and illustrates the last with exactly these flows: IRR 50% for both, NPV at 10% of 363.6 for A and −363.6 for B. B is a loan taken at 50%, which is bad at a 10% opportunity cost. Scale is a separate example in the deck, with a different pair of projects.
> Ref: Topic2A.pdf slides 37–38 (IRR definition and pitfalls); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 7 §7.2.4 (p. 248) and §7.2.8 (p. 257)

Q: Which statement about debt covenants matches the deck?
- Covenants give debtholders voting rights in the firm's management, so creditors elect part of the board whenever the firm's leverage exceeds a set level.
- Covenants are promises by creditors not to seize assets in default, so the firm keeps operating while it renegotiates the principal and interest it owes.
- Covenants can limit payouts and new debt or shift control on breaches of leverage or liquidity limits; such non-payment breaches are technical defaults.
- Covenants cover only the repayment of principal and interest; a breach of any other term is not a default, so creditors can only renegotiate when a payment is missed.
<!-- YW5zOjI= -->
> The deck: debtholders lack control rights but "can impose restrictive covenants to protect their interests" — limits on dividends, repurchases and new (especially secured or senior) debt, and covenants "that transfer control" when maximum leverage, minimum net worth or minimum liquidity conditions are violated. "Violations of covenants (other than the repayment of principal and interest) are referred to as technical defaults." Voting rights belong to equity.
> Ref: Topic2A.pdf slides 39–41 (debt vs equity: payoff, seniority, maturity, legal rights; covenants); Tirole Ch. 2 §2.3 (p. 80) and §2.8 (loan covenants, p. 103)
