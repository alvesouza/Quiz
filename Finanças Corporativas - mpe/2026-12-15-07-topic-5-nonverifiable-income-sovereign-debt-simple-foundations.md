---
quiz: "2026-12-15 · 07 · Topic 5 — Nonverifiable income, termination threats and sovereign debt (simple foundations)"
tags:
  t5-found: "Foundations — Topic 5: strategic default, the termination contract and the sovereign-debt setup"
  t5-deck: "Deck statements — Topic 5: when sovereigns default and how much they can borrow"
---

## t5-found

Q: The deck models income that the entrepreneur can divert without sanctions by always reporting failure. Which reading of "nonverifiable income" and of the default it creates matches the deck?
- Income is nonverifiable when it is random, so any risky project creates it; the lender's concern is a liquidity default, when the project fails and the cash is not there.
- Income is nonverifiable when it accrues after the loan matures, so long projects create it; the lender's concern is that the borrower refinances with another lender.
- Income is nonverifiable when the borrower is risk-averse, so she under-reports to insure herself; the lender's concern is that she saves the cash instead of investing it.
- Unrecorded sales, perks hard to tell from costs, or a country whose cash flows cannot be seized; the lender fears a strategic default by a borrower able to pay.
<!-- YW5zOjM= -->
> The deck's interpretations: "for small firms, sales might not be recorded by invoices"; "difficult to judge whether some expenses are necessary or perks"; "Sovereign debt: lender cannot seize the cashflows (nor collateral) of the borrowing country". "Apart from liquidity default ... the lender has to worry about strategic default: borrower is able to repay, but chooses not to do so." Risk is not the friction; verifiability is.
> Ref: Topic_5.pdf slide 2 (nonverifiable income; liquidity vs strategic default); Tirole Ch. 3 §3.8 (Nonverifiable Income, p. 141)

Q: A project costs $I$, the entrepreneur has wealth $A < I$, and its only income, $\tilde R_1 \in \{0, R_1\}$ at date 1, is nonverifiable. Why, according to the deck, can it not be financed, even though $pR_1 > I$?
- Because the project is too risky: with success probability $p < 1$ the lender cannot be sure to recover $I - A$, and risk-neutral lenders refuse any loan that can default.
- Because contracts cannot depend on $\tilde R_1$, so after getting $I - A$ the borrower always reports $\hat R_1 = 0$ and repays nothing, and the lender anticipates it.
- Because the borrower's wealth $A$ is below the moral-hazard threshold, so she would shirk, and nonverifiability only adds to the incentive problem of the project.
- Because lenders cannot observe $p$, so they cannot price the loan, and a borrower with a positive-NPV project cannot convince them to lend at any interest rate.
<!-- YW5zOjE= -->
> The deck: "Contracts cannot be contingent on the realization of $\tilde R_1$, since it is not verifiable. After obtaining $I - A$ from a lender, the borrower always reports $\hat R_1 = 0$. The project cannot be financed." The same logic means nothing can make her repay the final-period income $\tilde R_2$: only income followed by something she can lose — continuation — can be pledged.
> Ref: Topic_5.pdf slides 4–6 (threat of termination: one-period case; "There is nothing the lender can do ... at t = 2"); Tirole Ch. 3 §3.8 (p. 141)

Q: According to the deck, what means can deter strategic default when income is nonverifiable?
- Direct bankruptcy costs, such as collateral seizure or penalties, and, in repeated relationships, the threat of termination or of not financing future projects.
- Higher interest rates, which raise the lender's return on the loans that are repaid, and shorter maturities, which reduce the amount of income at risk of being diverted.
- Equity contracts, which give the lender a share of reported income, and audits, which make the income verifiable and so allow repayment to depend on the realised outcome.
- Monitoring by a large creditor, which lowers the private benefit of diverting income, and covenants, which forbid the borrower from reporting failure when the project succeeds.
<!-- YW5zOjA= -->
> The deck lists two deterrents: "Direct bankruptcy costs, such as collateral seizure or penalties" and, "when the lender and the borrower interact repeatedly, threatening termination or nonfinancing of future projects". Both work by making non-payment costly to the borrower; a higher rate or an equity share pays nothing when income is simply reported as zero, and a covenant on reports cannot be enforced on unverifiable income.
> Ref: Topic_5.pdf slide 3 (means to deter strategic defaults); Tirole Ch. 3 §3.8 (p. 141)

Q: In the deck's termination model, after a report of no income the project is liquidated with probability $1 - \gamma_0 = \frac{I-A}{pE(\tilde R_2) + (1-p)L}$, where $E(\tilde R_2)$ is the continuation value, $L < E(\tilde R_2)$ the lender's liquidation value, $p$ the date-1 success probability and $A$ the borrower's wealth. Which statement of the comparative statics matches the deck?
- Liquidation is less likely when $E(\tilde R_2)$ is small, since the lender loses little by liquidating; when $L$ is small; when $p$ is low; and when $A$ is small.
- Liquidation is more likely when $E(\tilde R_2)$ is large, since continuation is then worth seizing; when $L$ is large; when $p$ is high; and when $A$ is large.
- Liquidation is less likely when $E(\tilde R_2)$ is large, since she has more to lose; when $L$ is large; when $p$ is high; and when $A$ is large, as she borrows less.
- Liquidation does not depend on $A$, since net worth is sunk at date 0; it is less likely only when $E(\tilde R_2)$ and $L$ are large and $p$ is high.
<!-- YW5zOjI= -->
> The deck: liquidation, which is inefficient, "is less likely when: the gain of continuing, $E(\tilde R_2)$, is large: the borrower has more to lose by not honoring the payment D; the liquidation value L increases: it alleviates the break-even condition of the lender; the probability p ... increases: lenders are repaid more often; the borrower net worth increases: the amount borrowed, $I - A$, decreases". Each reads off the formula directly.
> Ref: Topic_5.pdf slide 11 (probability of liquidation); Tirole Ch. 3 §3.8 (eq. 3.21 and its comparative statics, p. 141)

Q: In the deck's termination model, where does the inefficiency come from, and how can the liquidation value $L$ be read?
- From the borrower's private benefit of diverting income; $L$ can be read as the share of income the lender recovers through a costly audit after a default.
- From having to incentivise repayment by a wasteful act, liquidation, as $E(\tilde R_2) > L$; $L$ can be read as collateral worth more in the borrower's hands.
- From the lender's monopoly power over refinancing; $L$ can be read as the rent the lender extracts by threatening not to roll over the loan at date 1.
- From the borrower's risk aversion, which makes the threat costly to her; $L$ can be read as the insurance premium she pays to avoid liquidation.
<!-- YW5zOjE= -->
> The deck: "Lenders have to incentivize repayment by engaging in some wasteful (inefficient) activity. In this model, the inefficiency comes from the inefficient liquidation, as $E(\tilde R_2) > L$." "Costly collateral pledging interpretation: we can interpret L as the value that the lender obtains by seizing some collateral (an asset). Inefficiency comes from the fact that this asset is worth more when it is in the borrower's hands." Borrower and lender are risk-neutral in the model.
> Ref: Topic_5.pdf slide 12 (inefficiency; collateral interpretation; renegotiation); Topic_3.pdf slides 57–58 (costly collateral, $\delta C$); Tirole Ch. 3 §3.8 (p. 141)

Q: Which set of assumptions defines the deck's sovereign-debt model (Eaton and Gersovitz 1981; Arellano 2008)?
- Bonds are long-term and state-contingent, so markets are complete; debt is enforced by courts; investors are risk-averse and require a premium for holding sovereign debt.
- Bonds are one-period and indexed to output; the country can default only when output is too low to repay; default is costless, since the country simply stops paying.
- Bonds are one-period and not state-contingent; debt is enforceable only up to the value of the country's reserves; investors form a monopoly and set the bond price.
- Bonds are one-period and not state-contingent; the country can renege even when able to pay; default costs output and market access; investors are competitive.
<!-- YW5zOjM= -->
> The deck's setup: a small open economy with stochastic, Markov output and concave utility borrows from "competitive" and "risk-neutral" foreign investors; "Debt contracts (bonds) have a maturity of one period and are not state-contingent (i.e. markets are incomplete)"; "Debt contracts are not enforceable ... the country can renege on its debt (even if the country has the means to repay)"; "Default has costs: output loss and exclusion from capital markets"; and the country defaults "whenever this option is more valuable than repaying".
> Ref: Topic_5.pdf slides 13–14 (sovereign debt: setup and assumptions); Tirole Ch. 3 §3.8 ("Relation to the sovereign debt literature", p. 141)

Q: In the deck's sovereign-debt model, $B'$ is the face value of the bonds the country buys this period, $q(B', y)$ their unit price given output $y$, $\delta(B', y)$ the default probability and $r$ the world rate. Which statement about borrowing and pricing matches the deck?
- Borrowing is $B' < 0$: the country gets $-q(B',y)B'$ now and pays $-B'$ next period; competitive investors set $q = (1-\delta)/(1+r)$, so $q$ falls as default becomes likelier.
- Borrowing is $B' > 0$: the country gets $q(B',y)B'$ now and pays $B'$ next period; competitive investors set $q = (1+\delta)/(1+r)$, so $q$ rises as default becomes likelier.
- Borrowing is $B' < 0$: the country gets $-B'$ now and pays $-q(B',y)B'$ next period; competitive investors set $q = 1/(1+r)$ for every bond, since they are risk-neutral.
- Borrowing is $B' < 0$: the country gets $-q(B',y)B'$ now and pays $-B'$ next period; competitive investors set $q = (1-\delta)(1+r)$, so $q$ rises with the world rate.
<!-- YW5zOjA= -->
> The deck's sign convention: with $B' < 0$ the country "receives $-q(B',y)B'$ in the current period and pays $-B'$ one period later". Zero profits for risk-neutral investors give $q(B',y)B'(1+r) = B'[1-\delta(B',y)]$, so $q = \frac{1-\delta}{1+r}$ and $1 + r(B',y) = 1/q$: "Prices decrease (equivalently, interest rates increase) [when] the default probability increases." For $B' > 0$ (lending) the default probability is zero.
> Ref: Topic_5.pdf slides 15–18 (bond prices and interest rates; zero-profit pricing); Tirole Ch. 3 §3.8 (p. 141)

Q: In the deck's sovereign-debt model, a defaulting country is excluded from credit markets, regains access next period with probability $\theta$, and meanwhile consumes $h(y) \le y$. Which statement of the value functions matches the deck?
- $V^o(B,y) = \min\{V^d, V^c\}$, since investors choose for the country the option that repays them more; $V^d$ includes a permanent output loss whatever $\theta$ is.
- $V^o(B,y) = V^c(B,y) - V^d(y)$, the gain from repaying; $V^d$ is the value of consuming $y$ forever in autarky, since exclusion is permanent.
- $V^o(B,y) = \max\{V^d(y), V^c(B,y)\}$; $V^d$ adds $u(h(y))$ to the discounted mix of re-entry with zero debt, with probability $\theta$, and staying in default.
- $V^o(B,y) = \max\{V^d(y), V^c(B,y)\}$; $V^d$ adds $u(y)$ to the discounted value of re-entry with the old debt $B$, since default only delays repayment.
<!-- YW5zOjI= -->
> The deck: "$V^o(B, y) = \max\{V^d(B, y), V^c(B, y)\}$", with $V^d(y) = u(y^{def}) + \beta\int[\theta V^o(0, y') + (1-\theta)V^d(y')]f(y', y)dy'$ and $y^{def} = h(y) \le y$. The country chooses; re-entry is with zero assets, so default wipes out the debt. The repayment value $V^c$ chooses $B' \ge Z$, a no-Ponzi bound, given the price schedule $q(B', y)$.
> Ref: Topic_5.pdf slides 17 and 19–20 (default, autarky and re-entry; value functions); Tirole Ch. 3 §3.8 (p. 141)

## t5-deck

Q: In the deck's i.i.d. sovereign-debt model with concave utility, why are default incentives stronger when output is low?
- Because net repayment costs more utility at low income, as with concave $u$ the loss $u(x) - u(x-k)$ grows as $x$ falls; so default comes with high debt and recession.
- Because investors raise the interest rate in recessions, since with i.i.d. output a low draw today signals low output tomorrow and raises the default probability on new debt.
- Because default costs are smaller in recessions, since the output loss in autarky $y - h(y)$ is proportional to output and so vanishes as output falls toward its lower bound.
- Because the country's debt is indexed to output, since bonds pay more in booms, so the face value due rises relative to income exactly when output is low.
<!-- YW5zOjA= -->
> Claim 4: "Default incentives are stronger the lower the endowment." The deck's reason: "Net repayment is more costly when income is low because u(.) is concave [u(x) − u(x − k) increases when x decreases]". Together with the other claims: "default happens when debt levels are high, the country is in a recession and cannot roll over its debt". With i.i.d. output the price $q(B')$ does not depend on current $y$, and bonds are not state-contingent.
> Ref: Topic_5.pdf slides 25–27 (Claim 4; "default happens when debt levels are high"); Tirole Ch. 3 §3.8 (p. 141)

Q: What does the deck say about how much the sovereign can borrow in the i.i.d. model?
- There is no limit: the country can always borrow more at a higher rate, since investors are competitive and risk-neutral, so a bad shock can be smoothed fully.
- The limit is set by a rule that caps debt at a share of output, since investors cannot observe the default set and use output as the only measure of risk.
- The limit binds only when debt is risk-free, since once debt is risky the price falls and the country raises more by issuing a larger face value of bonds.
- Prices fall to zero as debt grows, so the resources raised peak at some debt level, an endogenous limit; after a bad shock the country cannot borrow more.
<!-- YW5zOjM= -->
> The deck: the maximum increase in consumption solves $\min_{B'} q(B')B'$; "Such level exits as bond prices go to zero as debt increases. This endogenous borrowing limit implies that the country faces a limited set of feasible consumption levels. Given a bad shock, a country would like to borrow more but such a contract is not available." It "is never optimal to choose $B' < B^*$", since the same amount can be raised at a higher price; for $B' > \bar B$ debt is risk-free with $q = 1/(1+r)$.
> Ref: Topic_5.pdf slides 28–29 (endogenous borrowing limit; risk-free region); Tirole Ch. 3 §3.8 (p. 141)
