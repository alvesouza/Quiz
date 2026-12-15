---
quiz: "Group G1 (Topics 1, 2A, 2B) — Foundations quiz: accounting identities, valuation and the MM benchmark, taxes and distress"
tags:
  found-t1: "Foundations — Topic 1: claims, cash-flow identities and measured leverage"
  hard-t1: "Hard — Topic 1: ROE, ROIC and leverage"
  found-t2a: "Foundations — Topic 2A: state prices, NPV pricing and beta estimation"
  hard-t2a: "Hard — Topic 2A: what the MM assumptions buy"
  found-t2b: "Foundations — Topic 2B: payout, recapitalization and distress evidence"
  hard-t2b: "Hard — Topic 2B: the static trade-off optimum"
---

## found-t1

Q: A firm's assets generate a free cash flow $FCF_t$ each period, paid out in full as $FCF^L_t$ to creditors and $FCF^E_t$ to shareholders, so $FCF_t = FCF^L_t + FCF^E_t$ in every state and at every date. Each stream is valued at its expected discounted value, at a rate that matches its own risk. What does this setup imply for the market-value identity $A = L + E$, and what does the implication rest on?
- It holds only if both claims are discounted at one common rate (the WACC), since otherwise the present values of the two streams cannot add up to the present value of the assets' cash flow.
- It holds because the two claims exhaust the assets' cash flow state by state and value is additive under no arbitrage, so the assets are worth the sum of the claims (each at its own rate).
- It holds only as a bookkeeping rule (equity is defined as assets minus liabilities), so in market values the two sides agree by construction and the identity carries no economic content.
- It holds only while debt is safe (no default), since once creditors can receive less than promised the payments to the two claims no longer add up to the free cash flow in default states.
<!-- YW5zOjE= -->
> The setup is the claims view of the firm: every unit of cash the assets throw off goes to some claimant, so the payoff of the assets equals the sum of the payoffs of debt and equity in every state. Under no arbitrage (the law of one price), value is additive, so $A = L + E$ in market value whatever rates the two claims carry; this is also why $r_A$ is the value-weighted average of $r_D$ and $r_E$. Option A confuses additivity with a common discount rate, C confuses the book identity with the market one, and D forgets that in default creditors simply take what the assets pay, so the payoffs still add up.
> Ref: Topic 1 slides 6–8 and 13 ($FCF_A = FCF_L + FCF_E \Rightarrow A = L + E$); Topic 2A slides 17–19 (returns of assets as weighted returns of claims); Tirole, Introduction (pp. 1–12; securities as claims on the firm's income); Higgins 13e Ch. 1 §1.7.1 (p. 22)

Q: A firm has operating profit $EBIT$, tax rate $\tau$, depreciation $Dep$, capital expenditure $Capex$ and working-capital investment $\Delta NWC$; it owes debt $D$ at interest rate $r_D$ (interest fully deductible) and borrows $\Delta D$ net this period. Its unlevered free cash flow is $FCF = EBIT(1-\tau) + Dep - Capex - \Delta NWC$. Which expression is its free cash flow to equity?
- $FCF - r_D D + \Delta D$: shareholders receive what is left after creditors are paid their full interest, plus the cash the firm raises from net new borrowing in the period.
- $FCF - (1-\tau) r_D D - \Delta D$: shareholders bear the after-tax interest, and net new borrowing is a use of cash that the firm must set aside to repay its debt later.
- $FCF - (1-\tau) r_D D$: shareholders bear the after-tax interest, while net new borrowing is a financing flow that belongs to the creditors and never reaches equity.
- $FCF - (1-\tau) r_D D + \Delta D$: interest is deductible, so its cost to equity is after tax, and the cash raised by net new borrowing is available to shareholders.
<!-- YW5zOjM= -->
> Free cash flow to equity is $NI + Dep - Capex - \Delta NWC + \Delta D$ with $NI = (EBIT - r_D D)(1-\tau)$, so $FCFE = FCF - (1-\tau)r_D D + \Delta D$. The unlevered $FCF$ is computed as if the firm had no debt ($EBIT(1-\tau)$), so it leaves out the interest tax shield; deducting the full interest (option A) would charge equity for the part of interest the tax authority pays. Net borrowing is a source of cash for shareholders (the slides: "include net debt issuance"); B flips its sign and C drops it.
> Ref: Topic 1 slides 59–62 (FCF and FCFE); Topic 2B slides 2–4 (unlevered FCF ignores the tax benefit of debt); Higgins 13e Ch. 1 §1.6 (p. 18); Ross *Fundamentos* Cap. 2 §2.4 (p. 37)
> Similar: PS1 Ex. 1(a) (net income vs. free cash flow)

Q: A researcher regresses market leverage, $D/(D+E^{mkt})$ with $D$ book debt and $E^{mkt}$ market capitalization, on operating profitability ($EBIT$ over book assets) across listed firms and finds a strongly negative slope. She reads it as evidence that profitable firms choose to borrow less. Which threat to that reading comes from how the dependent variable is measured?
- Market equity capitalizes expected future profits, so a profitable firm has a large $E^{mkt}$ and a low ratio even with an unchanged debt policy; the slope can arise mechanically, which a book-leverage measure would not share.
- Book debt is recorded at historical cost, so for profitable firms it overstates the market value of their debt; the measured ratio is biased upward for them, and the true negative slope is steeper than the estimate.
- Market capitalization is noisy relative to book equity, and classical measurement error in a dependent variable biases the slope toward zero, so the estimate understates how strongly profitable firms avoid debt.
- Interest on debt lowers net income, so a firm that borrows more reports lower profits; the negative slope runs from leverage to profitability ($D$ causes low $EBIT$), and the regression has the direction of causality backwards.
<!-- YW5zOjA= -->
> Market values are forward-looking: a profitable firm's equity is worth more, so $D/(D+E^{mkt})$ falls with no change in $D$. The negative slope is then partly mechanical, not a financing choice; comparing with book leverage, or using changes in debt issued, separates the two. B gets the direction wrong (safer debt of profitable firms trades near or above par); C misstates the econometrics (classical error in the dependent variable adds noise, it does not bias the slope); D does not apply because the regressor is $EBIT$, which is measured before interest.
> Ref: Topic 1 slides 22–23 and 28–29 (book vs. market values; market debt-equity ratio); Tirole §2.5 (Financing Patterns, pp. 95–102: leverage measures vary with book vs. market definitions); Higgins 13e Ch. 2 §2.3 (Ch. 2 spans pp. 37–76)

## hard-t1

Q: A firm has after-tax operating return $ROIC = EBIT(1-\tau)/(D+E)$, where $D$ is interest-bearing debt at rate $r_D$, $E$ book equity and $\tau$ the tax rate, with interest fully deductible. Holding $EBIT$ and $D+E$ fixed, which expression gives its return on book equity $ROE$, and what follows when it borrows more?
- $ROE = ROIC + (ROIC - r_D)\,D/E$: ROE rises with $D/E$ whenever $ROIC > r_D$, and by the MM logic the higher ROE comes with a proportionally higher required return, so value is unchanged.
- $ROE = ROIC\,(D+E)/E$: ROE rises with $D/E$ whenever $ROIC > 0$, and since book ROE is what shareholders earn, more debt creates value as long as the firm is profitable at the operating level.
- $ROE = ROIC + (ROIC - (1-\tau) r_D)\,D/E$: ROE rises with $D/E$ whenever $ROIC > (1-\tau) r_D$, but the cost of equity rises with $D/E$ as well, so a higher ROE alone shows no value creation.
- $ROE = ROIC + (ROIC - (1-\tau) r_D)\,D/(D+E)$: ROE rises with leverage whenever $ROIC > (1-\tau) r_D$, and as the spread is after tax, the rise in ROE measures the value of the interest tax shield.
<!-- YW5zOjI= -->
> $ROE = (EBIT - r_D D)(1-\tau)/E = ROIC\,(D+E)/E - (1-\tau) r_D D/E = ROIC + [ROIC - (1-\tau)r_D]\,D/E$. Leverage magnifies ROE whenever the operating return beats the after-tax cost of debt (the DuPont "financial leverage" factor at work), but by MM II the required return on equity rises with $D/E$ too, so the comparison that matters is ROE against $r_E$, not ROE against its old level. A drops the tax factor, B drops the interest charge, D uses the wrong weight and misreads a book ratio as a market value.
> Ref: Topic 1 slides 46–50 (DuPont, ROE pitfalls, ROIC); Topic 2A slides 97–101 (MM II); Topic 2B slide 16 (after-tax cost of debt); Tirole §2.2 (pp. 77–80); Higgins 13e Ch. 2 §2.2.1 and §2.3.2 (Ch. 2 spans pp. 37–76)

## found-t2a

Q: A one-period market has two states, slump and boom. A stock costs $S$ today and pays $s_L$ in the slump and $s_H$ in the boom, with $s_L < s_H$; a riskless bond costs 1 and pays $1+r_f$ in both states. Which statement of the pricing result is correct and complete?
- Strictly positive state prices exist if and only if $s_L < S(1+r_f) < s_H$; under that condition they are unique, and every payoff $(x_L, x_H)$ has the no-arbitrage price $p_L x_L + p_H x_H$.
- Strictly positive state prices exist if and only if $s_L < S < s_H$; under that condition they are unique, and every payoff $(x_L, x_H)$ has the no-arbitrage price $p_L x_L + p_H x_H$.
- Two securities span two states, so state prices exist and are positive for any $S$; each equals the probability of its state divided by $1+r_f$, which then prices every payoff $(x_L, x_H)$.
- Strictly positive state prices exist if and only if $s_L < S(1+r_f) < s_H$; they are unique only if investors are risk-neutral, and otherwise only bounds on the price of $(x_L, x_H)$ follow.
<!-- YW5zOjA= -->
> Pricing the two securities gives $p_L s_L + p_H s_H = S$ and $(p_L + p_H)(1+r_f) = 1$, so $p_H = [S - s_L/(1+r_f)]/(s_H - s_L)$ and $p_L = [s_H/(1+r_f) - S]/(s_H - s_L)$. Spanning (two independent payoffs, two states) makes them unique; positivity, which is what rules out arbitrage, needs the stock's gross return to straddle $1+r_f$. B forgets to compare at the same date, C confuses spanning with positivity and state prices with discounted probabilities (the slump claim costs more than the boom claim under risk aversion), D confuses completeness with risk neutrality.
> Ref: Topic 2A slides 46–54 (contingent claims, completeness, law of one price) and 59–66 (state prices $p_1$, $p_2$); Tirole, Introduction (pp. 1–12; the MM benchmark); Amaro de Matos Ch. 1 (state prices; Fisher separation, Prop. 1.1.1, p. 12)
> Similar: PS2 Ex. 1(a) (state prices from a stock and a bond)

Q: An all-equity firm whose assets in place are worth $A_0$ (present value) can undertake a project costing $I$ whose returns have present value $V_P > I$. It raises $I$ by selling a fraction $\alpha$ of the enlarged firm to competitive outside investors; information is symmetric and everyone expects the project to be undertaken. Which pricing condition pins down $\alpha$, and what do the old shareholders gain?
- $\alpha A_0 = I$, since new investors must be compensated out of the firm as it stands before investing; old shareholders gain $V_P - I - I V_P/A_0$, which is less than the NPV.
- $\alpha V_P = I$, since new investors finance only the project and should be paid out of its returns alone; old shareholders gain exactly the NPV, $V_P - I$, as under internal funding.
- $\alpha (A_0 + V_P) = I$, since new investors value their stake at the firm's value given that the project is taken; old shareholders gain $V_P - I$, the whole NPV.
- $\alpha (A_0 + V_P) = I$, since new investors value their stake at the firm's value with the project; old shareholders gain $(1-\alpha)(V_P - I)$, so the NPV is shared pro rata.
<!-- YW5zOjI= -->
> Competitive investors break even on the claim they actually buy, valued given the firm's equilibrium decision: $\alpha(A_0 + V_P) = I$. Old shareholders keep $(1-\alpha)(A_0 + V_P) = A_0 + V_P - I$, a gain of exactly the NPV. Pricing at the no-project value (A) or at the project alone (B) makes investors overpay or underpay for the stake: under A they demand too large a fraction and old shareholders lose $I V_P/A_0$, under B the gain is $V_P - I - I A_0/V_P$, not the NPV as B claims. D applies the right condition but miscounts: the fraction sold is paid for in full, so no part of the NPV leaks.
> Ref: Topic 2A slides 28–36 (NPV rule and shareholder wealth: equity issue with $\alpha = 15/70$); Tirole §2.2 (pp. 77–80) and Ch. 6 §6.2 (p. 241; the same break-even condition with asymmetric information); Ross *Fundamentos* Cap. 9 §9.1 (Cap. 9 spans pp. 281–317)

Q: An analyst estimates a project's asset beta from one comparable firm by regressing its monthly stock returns on market returns over the past five years, which gives $\hat\beta_E$. The comparable's market debt-to-value ratio rose steadily over the window and is highest today; its debt is close to riskless ($\beta_D \approx 0$). She unlevers with today's weights, $\hat\beta_A = \frac{E}{D+E}\big|_{\text{today}}\hat\beta_E$. What is the likely bias, and what fixes it?
- $\hat\beta_A$ overstates the asset beta, since today's equity is riskier than the average equity in the window; the fix is to relever $\hat\beta_E$ to the comparable's average leverage before treating it as an asset beta.
- $\hat\beta_A$ understates the asset beta, since $\hat\beta_E$ averages over years of lower leverage while today's weight on equity is the smallest; the fix is to unlever with leverage matched to the window, period by period.
- $\hat\beta_A$ is unbiased, since the asset beta does not depend on leverage and the regression averages out changes in capital structure; no fix is needed as long as the window covers a full business cycle.
- $\hat\beta_A$ understates the asset beta, since setting $\beta_D = 0$ ignores the debt's systematic risk; the fix is to keep today's weights but add $\frac{D}{D+E}\beta_D$ from a bond index with the same rating.
<!-- YW5zOjE= -->
> The regression recovers roughly the average equity beta over the window, when leverage, and hence $\beta_E$, was lower than today. Multiplying that low $\hat\beta_E$ by today's small equity weight $E/(D+E)$ pushes $\hat\beta_A$ below the true asset beta. Unlevering each sub-period with its own weights (or using a window over which leverage was stable) removes the mismatch. D names a real issue for risky debt, but the stem makes $\beta_D \approx 0$; A gets the sign of the bias wrong; C forgets that $\beta_E$ moves with leverage even when $\beta_A$ does not.
> Ref: Topic 2A slides 10–23 (CAPM estimation, comparables, unlevering, house example); Tirole §2.2 (pp. 77–80); Ross *Fundamentos* Cap. 13 §13.6–13.7 (Cap. 13 spans pp. 424–458), Cap. 14 §14.5 (pure play; Cap. 14 spans pp. 459–490)
> Similar: PS2 Ex. 4 (unlevering comparables)

## hard-t2a

Q: The lecture's frictionless benchmark assumes competitive and complete markets, in which the cash flows of any new security can be replicated by existing ones. Which statement says precisely what completeness buys in the argument that an entrepreneur's payoff does not depend on the mix of debt and equity used to fund a new project?
- It is what makes homemade leverage possible, since without a complete set of claims investors could not borrow at the riskless rate to undo the firm's safe debt; once it holds, the two-firm arbitrage proof goes through for any capital structure.
- It ensures that state prices equal state probabilities discounted at the riskless rate, so every claim can be priced as an expected payoff; without it, debt and equity would be valued with different attitudes toward risk.
- It rules out positive-NPV projects, since any project could then be replicated with traded securities at its cost; the entrepreneur's payoff is therefore zero under every financing mix, and irrelevance holds trivially.
- It gives every new claim a unique price read off traded prices, so a split of the project's cash flow cannot change the claims' total value; without it, a split could create claims that widen the span and sell at a premium.
<!-- YW5zOjM= -->
> In the slides' entrepreneur example, the value of each financing mix is computed by replicating the claims with the stock and the bond; completeness guarantees that every split has a unique no-arbitrage price, and since the claims always add up to the project's payoff, the total is the same for every split. In an incomplete market a new security may offer investors a payoff they could not build before, so it can be priced above the cost of its parts, and the financing mix can matter. A is wrong because the safe-debt arbitrage proof needs only that investors borrow on the firm's terms; B confuses completeness with risk neutrality (the slump claim costs more than the boom claim); C confuses replicability of claims with the absence of positive-NPV projects, which survive because they are not scalable.
> Ref: Topic 2A slides 46–54 (assumptions, completeness), 55–81 (entrepreneur example), 82–96 (MM I proofs); Tirole, Introduction (pp. 1–12) and §2.2 (pp. 77–80); Amaro de Matos Ch. 2 §2.1 (Prop. 2.1.1, p. 42)

## found-t2b

Q: An all-equity firm with risk-neutral investors and discount factor $\delta$ earns cash flow $X_t$, invests $I_t$, pays a dividend $D_t$ per share on $n_{t-1}$ shares and issues $n_t - n_{t-1}$ new shares at the ex-dividend price $P_t$, so that $n_{t-1}D_t + I_t = X_t + P_t(n_t - n_{t-1})$ and $P_t = \delta E[D_{t+1} + P_{t+1}]$. Which assumption lets $V_t = n_t P_t$ satisfy $V_t = \delta E[X_{t+1} - I_{t+1} + V_{t+1}]$, so that value does not depend on payout?
- Dividends are taxed at the same rate as capital gains, so shareholders value a unit paid as a dividend and a unit retained equally; with unequal taxes the sources-and-uses identity of each period no longer holds.
- The dividend per share is constant over time, so the price recursion can be solved with a fixed payout; with a time-varying dividend the recursion still holds, but the value of the firm then depends on the payout path.
- New shares are sold at the fair ex-dividend price $P_t$, set by investors given the firm's fixed investment plan, so issuing them is zero-NPV; substituting the identity at $t+1$ then removes dividends from $V_t$.
- New shares are sold at the cum-dividend price $P_t + D_t$, so new investors pay for a dividend they do not receive; that transfer to old shareholders offsets the dilution and removes dividends from $V_t$.
<!-- YW5zOjI= -->
> Multiply the price equation by $n_t$: $V_t = \delta E[n_t D_{t+1} + n_t P_{t+1}]$. The identity at $t+1$ gives $n_t D_{t+1} = X_{t+1} - I_{t+1} + P_{t+1}(n_{t+1} - n_t)$, and substituting it yields $V_t = \delta E[X_{t+1} - I_{t+1} + n_{t+1}P_{t+1}]$. The step works because new shareholders pay the fair price for what they get, given the fixed investment plan, so a dividend financed by issuing shares moves value between old and new holders at a fair rate and creates none. D describes an unfair price, which would break the zero-NPV property; A names a real friction but not the step used; B is not needed.
> Ref: Topic 2B slides 48–51 (MM dividend irrelevance); Amaro de Matos §4.1 (MM3, dividend irrelevance, p. 100); Ross *Fundamentos* Cap. 17 §17.2 (p. 587); Tirole §2.2 (pp. 77–80)

Q: An unlevered firm worth $V_U$ has $N$ shares. It announces that it will issue perpetual safe debt $D$, deductible at tax rate $\tau$ with no distress costs, and use all the proceeds to repurchase shares. Markets are competitive and information symmetric, so the announcement is priced at once, and selling shareholders must be indifferent between selling and holding. At what price $P$ are the shares repurchased?
- $P = (V_U + \tau D)/N$: the tax-shield value is capitalized into all $N$ shares at the announcement, so sellers and holders share it equally and the buyback itself is a zero-NPV trade.
- $P = V_U/N$: the buyback is a zero-NPV trade at the pre-announcement price, and the tax-shield value $\tau D$ accrues only to the shareholders who keep their shares after the buyback.
- $P = (V_U + \tau D - D)/N$: equity after the recapitalization is worth $V_U + \tau D - D$, and that value is spread over the $N$ shares outstanding when the firm buys them back.
- $P = (V_U + \tau D)/(N - D/P_0)$ with $P_0 = V_U/N$: the shield is shared only by the shares left after the buyback, whose number is fixed by the price before the announcement.
<!-- YW5zOjA= -->
> With $n$ shares bought back, the cash paid is $D = Pn$ and the remaining equity is worth $V_L - D = V_U + \tau D - D = P(N-n)$. Adding the two conditions gives $PN = V_U + \tau D$. Every share, sold or kept, is worth the same at the announcement, so the whole $\tau D$ goes to the original shareholders (the slides' example: $P$ rises from 0.6 to 0.8, a total gain of 200 $= V_{ITS}$). B assumes the market ignores the announced recapitalization, C forgets that the sellers receive the cash $D$, D uses a buyback quantity computed at a price no seller would accept.
> Ref: Topic 2B slides 6–15 (MM I with taxes; repurchase example); Ross *Fundamentos* Cap. 16 §16.4 (p. 551); Amaro de Matos Ch. 2 (taxes and MM, from Prop. 2.1.1, p. 42); Tirole §2.2 (pp. 77–80)
> Similar: PS2 Ex. 2 (share price and repurchase after a debt issue)

Q: Hortaçsu et al. (2013) relate a car manufacturer's credit default swap (CDS) spread to the prices its used cars fetch at wholesale auctions, as a measure of the indirect costs of financial distress. A critic objects that a fall in demand for the brand could both lower auction prices and raise the CDS spread, with no causal role for distress. Which pattern in the data speaks most directly to that objection?
- Auction prices of the maker's cars fall when its CDS spread rises, and they fall more when the spread rises sharply; this dose-response relation is something a demand shock for the brand could not produce.
- Auction prices fall when the maker's CDS spread rises but not when its stock price falls; this shows that the effect works through creditors' claims rather than through shareholders' expectations.
- The fall in prices is the same for every model of the brand, old or new; this shows that the effect reflects the maker's financial condition rather than the features of particular cars.
- The fall in prices is larger for cars with longer expected service lives, whose value depends more on warranties and parts from a surviving maker; a brand-wide demand shock need not produce this pattern.
<!-- YW5zOjM= -->
> The objection is an omitted common shock. The informative test is a heterogeneous prediction specific to the distress channel: if buyers fear the maker will not survive to honour warranties and supply parts, cars that will need the maker for longer should lose more value. A falling demand for the brand gives no reason for that gradient. A is wrong because a bigger demand shock also produces a bigger response (dose-response does not separate the stories); B and C describe patterns that neither isolate the channel nor match the slide's finding, which is that the effect is strongest for longer-lived cars.
> Ref: Topic 2B slides 36–40 (direct vs. indirect bankruptcy costs; Hortaçsu et al. 2013, Brown and Matsa 2016, Baghai et al. 2021); Tirole Ch. 3 §3.3 (p. 125; debt overhang as an indirect cost); Ross *Fundamentos* Cap. 16 §16.5 (§16.4–16.6 span pp. 551–562)

## hard-t2b

Q: In the static trade-off model, the firm's cash flow $X$ is uniform on $[\underline X, \bar X]$ with c.d.f. $H$, debt has face value $K$ (deductible when solvent), the tax rate is $\tau$, default ($X < K$) costs a fixed $C > 0$, and investors are risk-neutral at rate $r_f$, so $(1+r_f)[V(K) - V_U] = \tau[\int_{\underline X}^{K} x\,dH(x) + K(1-H(K))] - C\,H(K)$. Which face value maximizes firm value?
- $K^* = \underline X + C/\tau$ if $C < \tau(\bar X - \underline X)$, else $K^* = \bar X$: debt rises above the largest safe level until the expected default cost per unit of face value falls below the tax rate $\tau$.
- $K^* = \bar X - C/\tau$ if $C < \tau(\bar X - \underline X)$, else $K^* = \underline X$: the marginal shield, proportional to $\tau(\bar X - K)$, falls linearly until it meets the constant marginal default cost.
- $K^* = \bar X - \tau/C$ if $\tau < C(\bar X - \underline X)$, else $K^* = \underline X$: the marginal shield falls linearly in $K$ and meets the marginal default cost, which rises with the density $h$ of the cash flow $X$.
- $K^* = (\underline X + \bar X)/2 - C/\tau$, always interior: the firm sets the default probability so that the marginal shield on solvent states equals the expected cost of default per unit of face value.
<!-- YW5zOjE= -->
> Differentiating, $(1+r_f)V'(K) = \tau[1 - H(K)] - C\,h(K)$; with $h = 1/(\bar X - \underline X)$ and $1 - H(K) = (\bar X - K)/(\bar X - \underline X)$ on the support, $V'(K) = 0$ gives $\tau(\bar X - K) = C$, so $K^* = \bar X - C/\tau$, a maximum because $V''(K) \propto -\tau h < 0$. It is interior only if $K^* > \underline X$, i.e. $C < \tau(\bar X - \underline X)$; otherwise the slope of $V$ drops from $\tau/(1+r_f)$ to a negative value as soon as default becomes possible, and the best debt is the largest safe level, $K = \underline X$. $K^*$ rises with $\tau$ and falls with $C$, as the slides state; A inverts the support, C inverts the ratio, D invents a symmetric rule.
> Ref: Topic 2B slides 41–45 (static trade-off model); Amaro de Matos Ch. 2 §2.2.5 (p. 54); Ross *Fundamentos* Cap. 16 §16.6 (p. 558); Tirole, Introduction (pp. 1–12; why debt is not irrelevant)
