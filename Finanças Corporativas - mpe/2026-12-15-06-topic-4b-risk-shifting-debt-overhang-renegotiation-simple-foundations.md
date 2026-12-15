---
quiz: "2026-12-15 · 06 · Topic 4B — Risk shifting, debt overhang and renegotiation (simple foundations)"
tags:
  t4b-found: "Foundations — Topic 4B: conflicting claims, the commitment friction, overhang and evidence"
  t4b-deck: "Deck statements — Topic 4B: mitigating overhang and who should borrow"
---

## t4b-found

Q: A firm's assets will be worth $X$ tomorrow and it owes risky debt with face value $K$; equityholders hold control rights. Which description of the two claims and the conflict between them matches the deck?
- Equity pays $\max\{X-K,0\}$, a call that gains from upside, so shareholders prefer riskier projects; debt pays $\min\{X,K\}$ and prefers safer ones; with control, shareholders tilt toward risk.
- Equity pays $\min\{X,K\}$, a put that gains from downside, so shareholders prefer safer projects; debt pays $\max\{X-K,0\}$ and prefers riskier ones; with control, shareholders tilt to safety.
- Equity pays $\max\{X-K,0\}$, a call that gains from upside, so shareholders prefer riskier projects; debt pays $K$ in every state, so creditors do not care which project is chosen.
- Equity and debt both pay a fixed share of $X$, so both prefer the project with the highest expected value; the conflict comes only from taxes on interest and on dividends.
<!-- YW5zOjA= -->
> The deck: the equity payoff is "the same payoff of a long position in a call option on the assets of the firm, X, with strike K" ⇒ "preference for riskier projects"; debt is "a risk-free bond with face value K and a short position in a put" ⇒ "preference for safer projects". "As equityholders have control rights, firms tend to pick riskier projects when leverage is high, and not necessarily the ones that maximize firm value." Debt pays $K$ only when $X \ge K$.
> Ref: Topic4_B.pdf slides 2–3 (asset substitution problem); Topic2A.pdf slides 44 and 90–93 (equity as a call, risky debt); Tirole Ch. 2 §2.3 (covenants; "Actions increasing risk ('asset substitution')", pp. 80–90); Amaro de Matos Ch. 3 §3.1.3 (p. 71)

Q: A firm with no cash must raise 100 to invest, and lenders anticipate that once the loan is made, shareholders will pick the project they prefer rather than the one that maximises firm value. How does the deck say lenders respond?
- They lend at the riskless rate, since they can always seize the firm's assets if it defaults, so the project choice does not affect the value of their claim.
- They lend at the riskless rate and add a covenant forcing the value-maximising project, since project choice can always be written into the debt contract.
- If the shareholders' preferred project has negative NPV they do not lend at all; if it has positive NPV they lend, but at a rate that prices that project.
- They lend only if the preferred project is the riskiest one, since only then does the interest rate compensate them for the chance of default.
<!-- YW5zOjI= -->
> Lenders price the claim conditional on the anticipated equilibrium choice. In the deck's example, debt priced as riskless would buy an asset "worth 75" for 100, so "debtholders anticipate the problem and do not provide finance (market breakdown)" when the preferred project destroys value; when it has positive NPV, "financing would take place but at a higher interest rate" (120% in the example). Project choice cannot be contracted on.
> Ref: Topic4_B.pdf slides 8–11 (asset substitution example: breakdown and higher rate); Tirole Ch. 2 §2.3 (pp. 80–90)

Q: In the deck's asset-substitution example, the firm raises the 100 it needs by selling outside equity instead of debt. Why does the risk-shifting problem disappear?
- Outside shareholders hold voting rights, so they can veto the riskier project at the shareholder meeting before the investment is made.
- Inside and outside equity are the same claim, so insiders gain from what raises firm value and pick the value-maximising project.
- Outside equity is priced at the no-project value, so insiders bear the full cost of any risky project and therefore avoid it.
- Outside shareholders receive a fixed payment, like debt, so their claim does not depend on the project and creates no conflict.
<!-- YW5zOjE= -->
> The deck: "No risk-shifting problem: they choose the project that maximizes the firm value: project 1"; "There is no conflict of interest between inside and outside equity (same claim)". With $1-\alpha$ of every outcome, insiders maximise $(1-\alpha)$ times firm value. Outside investors then price their share at the value given that equilibrium choice, $\alpha = 100/108.3$, not at a no-project value.
> Ref: Topic4_B.pdf slides 12–13 (outside equity financing); Tirole Ch. 3 §3.5 (inside equity and outside debt, p. 130)

Q: What does the deck identify as the friction behind the risk-shifting problem, and who bears its cost?
- Asymmetric information about the firm's type: creditors cannot tell safe firms from risky ones, and the cost falls on creditors, who are paid less than promised.
- Taxes: interest is deductible, so shareholders take risk to use the tax shield, and the cost falls on the government through lower tax revenue.
- Bankruptcy costs: default destroys value, so shareholders take risk to avoid default, and the cost falls on creditors through lower recovery rates.
- Lack of commitment: once debt is in place managers cannot commit to good projects, and project choice cannot be contracted; shareholders bear the cost.
<!-- YW5zOjM= -->
> The deck: "Commitment: managers (acting on behalf of shareholders) cannot commit to taking good investments once debt is contracted"; it is "impossible to write contracts on project choices to guarantee such a commitment"; and, "similar to the Holmstrom and Tirole (1997) model, shareholders pay the cost by not receiving funding or paying a higher interest rate". Creditors anticipate the choice and price it, so they do not bear the cost on average.
> Ref: Topic4_B.pdf slide 18 (asset substitution: friction); Topic4_A.pdf slides 32–33 (commitment problem); Tirole Ch. 3 §3.2 (p. 115)

Q: The deck cites Gilje (2016) as evidence on asset substitution. What makes the question hard to test, and what does Gilje find?
- Testing needs exogenous leverage and a measure of investment risk; in oil and gas, firms reduce risk as they near distress, with short-term debt and covenants helping.
- Testing needs exogenous leverage and a measure of investment risk; in oil and gas, firms raise risk sharply as they near distress, gambling for resurrection.
- Testing needs firms' private benefits, which are unobserved; across manufacturing, firms with more debt invest in riskier projects whatever their distance to default.
- Testing needs random assignment of covenants; in banking, firms reduce risk only when regulators impose capital requirements, not when they near distress.
<!-- YW5zOjA= -->
> The deck: "Very challenging: exogenous variation in leverage + measurement of the riskness of firm investment"; "Gilje (2016): firms reduce risk when they approach distress. Sample: firms in the oil & gas industry. Evidence for mitigating factors such as short-term debt and covenants." The finding runs against the simple prediction of gambling for resurrection, which is why the mitigation channels matter.
> Ref: Topic4_B.pdf slide 17 (asset substitution: empirical evidence) and 16 (mitigation); Tirole Ch. 2 §2.3 (covenants, pp. 80–90)

Q: According to the deck, why can existing debt make shareholders pass up a positive-NPV investment, and when is the problem worse?
- Debt in place taxes investment: shareholders bear the whole cost but part of the return goes to creditors, and the tax is higher when default is likelier.
- Debt in place raises the cost of new equity: shareholders must pay creditors' rate on all new funds, and the problem is worse when the riskless rate is high.
- Debt in place makes the project riskier: creditors veto it through covenants, and the problem is worse when the firm's assets are mostly tangible.
- Debt in place lowers taxes: interest deductions reduce the after-tax return on investment, and the problem is worse when the corporate tax rate is high.
<!-- YW5zOjA= -->
> The deck: "borrowers (existing shareholders) bear all the investment costs (money, time, effort) but part of the returns accrue to existing creditors. In other words, debt in place acts as an implicit tax on investment, the tax rate being related to the probability of default". It is "more severe when default is more likely" and "less severe if the value of the relationship with the original creditors is large or if default costs are increasing in the amount owed". This is debt overhang (Myers 1977).
> Ref: Topic4_B.pdf slides 19–20 (debt overhang); Tirole Ch. 3 §3.3 (Debt Overhang, p. 125); Higgins (13th ed.) Ch. 6 §6.2.3 (p. 208)

Q: In the deck's debt-overhang example the project must be carried out "inside" the firm. What does this assumption buy?
- It makes the project riskless, so its value can be added to the assets in place state by state without any change in the default probability.
- It lets creditors seize the project's cash flows in default, which is what makes them willing to renegotiate the face value of the debt.
- It keeps the project from being run in a separate entity with no debtholders, where shareholders would get the whole return and invest.
- It makes the project's return verifiable, so a contract can make the debt reduction conditional on the owner undertaking the project.
<!-- YW5zOjI= -->
> The deck: "the cash flows of the project cannot be obtained separately from those of the assets in place (the project needs to be carried out 'inside' the firm). Otherwise the project can be undertaken in separate entity with no existing debtholders." Without it the owner would keep the full NPV of 40 and invest; with it, investing 60 raises equity by only 50, since debt rises from 250 to 300.
> Ref: Topic4_B.pdf slides 22–26 (debt overhang example); Tirole Ch. 3 §3.3 (p. 125)

Q: The deck says debt renegotiation can be "ex post efficient" but its prospect "ex ante inefficient". Which statement captures both claims?
- Renegotiation raises investment once debt is due, but only for risk-averse borrowers; for risk-neutral borrowers it lowers ex ante welfare by raising the face value of debt.
- Once in trouble, a lower face value can restore investment and benefit both sides; anticipated, it softens debt and weakens incentives, raising default and rationing.
- Renegotiation lowers creditors' payoffs once debt is due, since they accept a lower face value; ex ante it lowers interest rates, since lenders expect to be repaid less often.
- Once in trouble, renegotiation transfers value from shareholders to creditors; anticipated ex ante, it strengthens incentives, since borrowers fear losing more in default.
<!-- YW5zOjE= -->
> Ex post: renegotiation "alleviates the debt overhang problem and can restore (ex post) incentives"; "both creditors and debtors are better off (win-win)" (debt rises from 250 to 280 in the example). Ex ante: "The prospect of renegotiation makes the debt contract soft" and "undermines incentives at the moral hazard stage", which "can increase the default risk of debt contracts, leading to credit rationing and higher costs", and can trigger strategic default.
> Ref: Topic4_B.pdf slides 26–28 and 32 (renegotiation, win-win) and 37–40 (costs of renegotiation); Tirole Ch. 3 §3.3 (p. 125) and Ch. 5 §5.5 (soft budget constraint, p. 220)

## t4b-deck

Q: Which ways of mitigating debt overhang does the deck list?
- Ex post, issue claims junior to the existing debt, so new investors absorb losses first; ex ante, prefer widely held public bonds, which are easier to restructure.
- Ex post, raise the face value of existing debt so creditors share in the project; ex ante, borrow only at long maturities, which are never renegotiated.
- Ex post, pay out the firm's cash as dividends before the project; ex ante, issue convertible bonds, so that creditors become shareholders when the firm is in distress.
- Ex post, issue claims senior to existing debt, such as DIP financing; ex ante, use debt that is easier to renegotiate, such as bank debt with few creditors.
<!-- YW5zOjM= -->
> The deck: "Ex post ways: issuance of senior claims to existing debt (issuance of claims junior to existing debt would not solve the problem)", sometimes blocked by covenants; debtor-in-possession financing is senior and "allows firms in distress to keep investing". "Ex ante ways: debt structure that is easier to renegotiate, such as banks rather than public debt (bonds) and fewer creditors." Junior new claims leave the return still flowing to old creditors first.
> Ref: Topic4_B.pdf slide 31 (debt overhang: mitigation); Tirole Ch. 3 §3.3 (p. 125)

Q: According to the deck, which firms should carry less debt because of asset substitution, and when are risk-shifting distortions highest?
- Firms in mature industries and regulated utilities, whose managers have little discretion over risk; distortions are highest when the firm is far from default.
- Firms whose managers have much discretion over risk should use less debt and more equity; distortions are highest in distress, with gambling for resurrection.
- Firms with many tangible assets, since these can be swapped for riskier ones at low cost; distortions are highest right after debt is issued, when leverage peaks.
- Firms with large cash holdings, since cash can be moved into risky assets overnight; distortions are highest when interest rates are low and debt is cheap.
<!-- YW5zOjE= -->
> The deck: "Firms whose business activities are such that managers (acting in the interest of shareholders) have more discretion with regard to risk choices should have less debt and prioritize equity financing", while firms with little discretion — "mature industries, regulated public utilities" — "can have more debt". "Risk-shifting distortions are higher when the firm is in financial distress (gambling for resurrection)", and owners "might delay filing for bankruptcy so as to keep the option value of equity alive".
> Ref: Topic4_B.pdf slide 14 (asset substitution: implications); Tirole Ch. 2 §2.3 (pp. 80–90)
