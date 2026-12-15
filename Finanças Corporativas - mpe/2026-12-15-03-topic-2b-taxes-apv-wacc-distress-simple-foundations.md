---
quiz: "2026-12-15 · 03 · Topic 2B — Taxes, APV and WACC, distress costs (simple foundations)"
tags:
  t2b-found: "Foundations — Topic 2B: tax shield, valuation methods, distress costs and evidence"
  t2b-deck: "Deck statements — Topic 2B: agency costs of distress and the reach of MM"
---

## t2b-found

Q: According to the deck, what is the source of the tax advantage of debt at the corporate level?
- The tax rate on corporate profits falls as leverage rises, so a levered firm faces a lower statutory rate on the same operating income than an unlevered one.
- Debt is senior to equity, so in default the tax authority is paid after creditors, and the expected taxes of a levered firm are lower than those of an unlevered one.
- Lenders are taxed at lower personal rates than shareholders, so investors accept a lower pre-tax return on debt and the firm saves on its funding costs.
- The differential treatment of interest and dividends: interest payments are tax-deductible, while dividends and retained earnings are taxed at the corporate level.
<!-- YW5zOjM= -->
> The deck: "The issue is not tax per se, but differential tax treatment of interest and dividends"; "Interest payments are tax-deductible"; "Dividends and retained earnings are taxed". That is why a levered firm with the same EBIT pays less tax, and the saving per period is $ITS = \tau D r_D$. Personal taxes (option C) are a separate argument (Miller 1977) that the deck does not use here.
> Ref: Topic2B.pdf slides 2–5 (interest tax shield; "differential tax treatment"); Tirole, Introduction (MM and taxes; static tradeoff theory); Amaro de Matos Ch. 2 §2.1.3 (p. 44); Higgins (13th ed.) Ch. 6 §6.2.2 (p. 208)

Q: A firm earns $X$ per period, has perpetual safe debt $D$ at the riskless rate $r_f$, and pays corporate tax at rate $\tau$ with interest deductible. Which rewriting of the per-period after-tax cash flow to all investors does the deck give?
- $(1-\tau)(X - r_f D) + r_f D = (1-\tau)X + \tau r_f D$: the cash flow of the unlevered firm plus the interest tax shield.
- $(1-\tau)(X - r_f D) + r_f D = (1-\tau)X - \tau r_f D$: the cash flow of the unlevered firm minus the tax on interest income.
- $(1-\tau)X + r_f D = (1-\tau)(X + r_f D)$: the cash flow of the unlevered firm plus the after-tax interest paid to lenders.
- $(1-\tau)(X - r_f D) = (1-\tau)X - r_f D$: the cash flow of the unlevered firm minus the interest that is paid to lenders.
<!-- YW5zOjA= -->
> Equityholders get $(1-\tau)(X - r_f D)$ and debtholders $r_f D$; adding them, $-(1-\tau)r_f D + r_f D = \tau r_f D$. "In each period the firm can save on taxes the interest tax shield", so relative to an identical unlevered firm the levered firm pays out $\tau r_f D$ more, which in perpetuity is worth $\tau D$ and gives $V_L = V_U + V_{ITS}$.
> Ref: Topic2B.pdf slides 6–8 (after-tax cash flow; $V_{ITS} = \tau D$; MM I with corporate taxes); Tirole, Introduction (MM and taxes); Amaro de Matos Ch. 2 §2.1.3 (Prop. 2.1.3, p. 45)

Q: The deck compares the adjusted present value (APV) and the WACC methods. Which pairing of cash flows and discount rates does it give for each?
- APV discounts the levered free cash flow at $r_E$ and adds the tax shield at $r_D$; WACC discounts the unlevered free cash flow at the pre-tax WACC.
- APV discounts the unlevered free cash flow at $r_E$ and adds the tax shield at $r_U$; WACC discounts the levered free cash flow at the after-tax WACC.
- APV discounts the unlevered free cash flow at $r_U$ and adds the tax shield at $r_{ITS}$; WACC discounts the unlevered free cash flow at the after-tax WACC.
- APV discounts the unlevered free cash flow at the after-tax WACC and adds the tax shield at $r_U$; WACC discounts the same flow at the pre-tax WACC.
<!-- YW5zOjI= -->
> In both methods the cash flow is the unlevered FCF, which "does not take into account tax benefits of debt". APV values it at the unlevered cost of capital and adds the tax shield valued at its own rate $r_{ITS}$; WACC puts the tax benefit in the discount rate instead, through $r_D(1-\tau)$. Discounting a flow that already nets interest at the WACC would count financing twice.
> Ref: Topic2B.pdf slide 24 (table "APV / WACC: Cash flows / Discount rate") and slides 19–23 (steps of each method); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.A.3 (p. 321)

Q: The deck gives the after-tax WACC as $r_{WACC} = \frac{E}{D+E} r_E + \frac{D}{D+E} r_D (1-\tau)$, with $D$ and $E$ market values. Under which leverage policy does discounting unlevered free cash flows at this rate give the correct value of the levered firm?
- When the firm keeps a constant face value of debt forever, so that the tax shield is as safe as the debt and can be discounted at $r_D$ inside the formula.
- When the firm continuously adjusts its debt to keep a constant target debt-to-equity ratio, so that the tax shield moves with the firm's assets.
- When the firm repays all its debt on a fixed schedule, so that the debt weight in the formula falls to zero by the end of the project.
- When the firm's debt is risk-free whatever its leverage policy, so that $r_D$ equals the riskless rate and the weights do not matter for the value.
<!-- YW5zOjE= -->
> The deck: "If the firm continuously adjust its capital structure to keep a constant (target) debt-to-equity ratio, the WACC with corporate taxes (the after-tax WACC) is ..."; the method "is more commonly used, but it requires strong assumptions". With a constant debt level or a fixed repayment schedule the weights drift, and the deck recommends APV or period-by-period WACCs.
> Ref: Topic2B.pdf slides 16 and 19 (after-tax WACC; "requires strong assumptions"), slides 54–61 (appendix derivation under a constant leverage ratio); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.4.1 (p. 295)

Q: In the APV method, which rules does the deck give for computing the value of the interest tax shield, $V_{ITS}$, of a project?
- Value the tax savings on current and future incremental interest; use an annuity, not a perpetuity, if the extra debt is temporary; use the marginal tax rate with the project.
- Value the tax savings on the firm's total interest bill; use a perpetuity whatever the repayment plan of the debt; use the firm's average tax rate before the project is taken.
- Value the tax savings on incremental interest only in the first year; use the firm's after-tax WACC as the discount rate; use the statutory rate in place of the marginal rate.
- Value the tax savings on the project's interest as part of its free cash flow; discount them at the cost of equity; use the tax rate of the comparable firm used to find beta.
<!-- YW5zOjA= -->
> The deck: "the VITS is the present value of tax savings on current and future incremental interest payments"; "If the increase in debt is not permanent, calculate the VITS as an annuity rather than a perpetuity"; "Use the appropriate $r_{ITS}$"; "Use the marginal tax rate, that is, the tax rate of the firm including the project". Its own example — borrowing 60,000 and repaying it in five years — gives a $V_{ITS}$ of 5,195, not $\tau D$.
> Ref: Topic2B.pdf slides 20–21 (APV steps and $V_{ITS}$ rules), slide 32 (temporary-debt example); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.A.3 (p. 321)

Q: In the WACC method, how does the deck obtain the project's cost of equity and cost of debt?
- It takes the cost of equity of the firm doing the project, and its cost of debt from the coupon rate on the firm's outstanding bonds.
- It takes the cost of equity directly from the comparables' stock returns, and its cost of debt from the yield on government bonds.
- It relevers the comparables' asset beta at the project's target debt-to-equity ratio, and takes the cost of debt from similar projects.
- It unlevers the firm's own equity beta at its current leverage, and takes the cost of debt as the riskless rate whenever leverage is low.
<!-- YW5zOjI= -->
> The deck's steps: unlevered FCF; "Estimate the unlevered asset $\beta_U$ using the comparables approach"; "Relever that asset β using the target debt-to-equity ratio to get the expected return on equity"; "Compute the project's debt cost of capital (using debt returns on similarly related projects)"; then the after-tax WACC — computed period by period "if leverage changes a lot over time". The project's target leverage need not be the firm's.
> Ref: Topic2B.pdf slides 22–23 (WACC method steps) and 28 (project target leverage); Tirole: no valuation chapter; Higgins (13th ed.) Ch. 8 §8.A.2 (p. 320)

Q: More leverage raises the chance of bankruptcy, which transfers ownership of the firm to its debtholders. According to the deck, how does this bear on the Modigliani–Miller result?
- The transfer of control is itself the violation of MM, since it hands the firm's cash flows to a different class of investors from the one that financed it.
- The transfer violates MM only if debt is risky, since with risky debt the creditors' claim moves with the firm's value in exactly the same way equity does.
- Bankruptcy is irrelevant to MM in every case, because creditors anticipate it and price their debt so that shareholders bear none of its consequences.
- The transfer of control is not a violation of MM per se; the violation comes from direct and indirect bankruptcy costs, which may offset the tax advantage of debt.
<!-- YW5zOjM= -->
> The deck: "A bankruptcy process transfers ownership to debtholders. This transfer of control is not a violation of MM per se. The violation comes from bankruptcy costs: direct costs, indirect costs. Such bankruptcy costs may countervail the tax advantage of debt financing." A mere change of who owns the cash flows leaves their total unchanged; a deadweight cost shrinks it. Pricing the cost into debt does not remove it: it lowers total firm value.
> Ref: Topic2B.pdf slides 36–37 (bankruptcy costs; direct costs); slides 41–45 (trade-off theory, $V_L = V_U + V_{ITS} - PV(\text{bankruptcy costs})$); Tirole, Introduction (static tradeoff theory) and Ch. 2 §2.2 (p. 77); Higgins (13th ed.) Ch. 6 §6.2.3 (p. 208)

Q: How does the deck use the labour-market evidence of Brown and Matsa (2016) and Baghai et al. (2021) on indirect costs of financial distress?
- Distressed firms receive more job applications, as workers bet on a recovery, and talent-dependent firms are more levered, which shows that distress costs are mostly legal fees.
- Distressed firms attract fewer applications per opening and lose their most skilled workers, and talent-dependent firms choose more conservative capital structures.
- Distressed firms cut wages and keep their best workers, who face no outside options, so labour costs of distress are negligible next to direct legal costs.
- Distressed firms lose only low-skill workers, whose departure saves wages, and talent-dependent firms borrow more to retain staff, so distress lowers labour costs.
<!-- YW5zOjE= -->
> The deck cites Brown and Matsa (2016): "Firms attract significantly fewer applications per job opening during periods of corporate distress"; and Baghai et al. (2021): firms "lose workers with the highest cognitive and noncognitive skills as they approach bankruptcy" and "firms that rely more on talent have more conservative capital structures". The test links a measured cost of distress to a cross-sectional leverage prediction of the trade-off view; the usual threat is that distress and worker exits share a common cause.
> Ref: Topic2B.pdf slides 38–39 (indirect bankruptcy costs; labour-market evidence); Tirole: no matching section for this evidence; Higgins (13th ed.) Ch. 6 §6.2.3 (p. 208)

## t2b-deck

Q: Besides lost demand and lost workers, the deck lists conflicts between equityholders and creditors as an indirect cost of distress. Which list matches the deck?
- Debt overhang, which causes underinvestment; asset substitution, which causes excessive risk-taking; and cashing out, as shareholders withdraw cash before losing it to creditors.
- Debt overhang, which causes overinvestment; asset substitution, which causes excessive caution; and cashing out, as creditors withdraw their loans before a default occurs.
- Free riding by small creditors, which delays renegotiation; risk-shifting by managers, which hurts shareholders; and cashing out, as suppliers stop extending trade credit.
- Debt overhang, which causes underinvestment; asset substitution, which causes excessive risk-taking; and empire building, as managers grow the firm beyond its efficient size at creditors' expense.
<!-- YW5zOjA= -->
> The deck lists three distortions: "Debt overhang: underinvestment"; "Asset substitution or risk-shifting: excessive risk-taking"; "Cashing out: shareholders might try to withdraw cash from the firm in anticipation of losing it to senior claimants". Empire building is a manager–shareholder conflict, not one between equity and debt, and it is the shareholders, not the creditors, who cash out.
> Ref: Topic2B.pdf slide 40 (conflicts of interest as indirect costs); Tirole Ch. 3 §3.3 (debt overhang, p. 125); Higgins (13th ed.) Ch. 6 §6.2.3 (p. 208)

Q: According to the deck, how far does the Modigliani–Miller logic extend beyond the choice between debt and equity?
- Only to dividend policy, since paying dividends or retaining earnings are the only other financial decisions that leave the firm's investment plan untouched.
- Only to choices among types of debt, since all debt claims share the same seniority and so cannot change the value of the residual claim held by equity.
- To all purely financial transactions, which have zero NPV: convertibles and preferred stock, debt maturity, risk management and dividends.
- To no other decision, since the irrelevance result is specific to the debt–equity mix and fails once the firm can choose maturities or hedge its risks.
<!-- YW5zOjI= -->
> The deck: "The MM logic applies to all aspects of financial policy as all purely financial transactions have a zero NPV", listing "convertible bonds, preferred stocks", "Choice between long-term and short-term debt", "Risk management", and the dividend irrelevance proposition — a firm's total value is independent of its dividend policy as long as the investment plan is fixed.
> Ref: Topic2B.pdf slides 48–51 (MM dividend irrelevance and its scope); Tirole Ch. 2 §2.2 (p. 77); Amaro de Matos Ch. 4 §4.1 (dividend irrelevance, p. 100)
