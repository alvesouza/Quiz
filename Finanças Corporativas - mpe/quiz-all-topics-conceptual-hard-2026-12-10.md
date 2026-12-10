---
quiz: "Corporate Finance — all nine topics, conceptual (hard)"
tags:
  gov: "Corporate governance"
  val: "Valuation"
  mm: "Modigliani–Miller benchmark, taxes and payout"
  agency: "Agency costs and capital structure"
  liq: "Liquidity and risk management"
  asym: "Asymmetric information"
  activ: "Monitoring and activism"
  ma: "Mergers and acquisitions"
  macro: "Macroeconomic implications"
---

## gov

Q: Tirole frames corporate governance as the protection of outside investors and is skeptical of a broad stakeholder mandate for managers. What is the core of his argument against such a mandate?
- Stakeholder welfare is not a legitimate objective, because only residual claimants bear risk, so any weight placed on employees or communities simply transfers value away from those who financed the firm and should be ruled out entirely.
- A mandate to serve many constituencies gives managers no measurable objective, so it weakens accountability and lets them justify almost any choice, while also eroding the income that can be pledged to the investors who fund the firm.
- Stakeholders are already fully protected by complete contracts and by regulation, so a governance mandate in their favour would be redundant rather than harmful, adding nothing for them and costing nothing to the investors or to the firm.
- Shared control always produces deadlock between the constituencies represented on the board, so the firm cannot reach any decision at all, whatever the incentive schemes offered to managers and however the votes are allocated.
<!-- YW5zOjE= -->
> Tirole does not deny that stakeholders matter (externalities exist); his objection is to the governance design. Multiple objectives give managers an easy excuse for any decision ("I was protecting the workers"), which dilutes accountability, and sharing control with non-investors reduces pledgeable income, so financing becomes harder. Contracts and regulation are a better way to protect stakeholders. Deadlock is one possible cost, not a necessary one.
> Ref: Tirole Ch. 1 §1.8 (p. 56), §1.9 (p. 62)
> Similar: Lista R8

Q: In the theory of control rights, why is it often efficient that control shifts to creditors precisely when the firm performs poorly?
- Creditors have better information than the manager in bad states, since they observe the collateral directly, so control naturally moves to the better-informed party whenever results disappoint, and returns to the manager once results improve.
- Losing control punishes the manager for low effort, and since effort cannot be observed, the threat of losing control in bad states is the only incentive device left to investors once monetary pay has been capped by limited liability.
- Creditors are risk-neutral while shareholders are risk-averse, so letting creditors decide in bad states shares risk efficiently between the two groups and lowers the firm's cost of capital in every state of the world, good or bad.
- In bad states the key decisions are liquidation or downsizing, where the manager's private benefits most bias choices toward continuation, so moving control to investors then raises pledgeable income at the lowest cost in lost managerial rents.
<!-- YW5zOjM= -->
> Control is a way to raise pledgeable income. Handing it to investors costs the insider private benefits, so it should be allocated to them where the conflict of interest is sharpest and the loss of rents smallest. That is the bad state, where insiders want to continue and investors want to cut losses. Debt implements this state-contingent control. Control loss can also serve as an incentive, but it is not the only device, and the argument does not rest on information or risk-sharing.
> Ref: Tirole Ch. 10 §10.2 (p. 389), §10.4 (p. 404); Ch. 1 §1.6 (p. 51)
> Similar: Lista R8

Q: Tying executive pay to the short-term share price aligns interests with shareholders but creates a well-known distortion. Which one?
- Managers can lift the current price through actions the market cannot see through at once, such as cutting hard-to-observe long-term investment or managing accruals, so short-term price gains come at the expense of long-run value.
- Stock pay makes managers so risk-averse, because their human capital and their wealth are both tied to the firm, that they reject every positive-NPV project carrying idiosyncratic risk, whatever its size and whatever its expected return.
- Stock pay transfers value from creditors to shareholders, but this is its only effect: it never changes investment choices, and the market price remains an unbiased forecast of long-run value whatever the horizon of the compensation contract.
- Stock pay is ineffective, because the share price already reflects managerial effort perfectly, so the compensation carries no risk to the manager and gives no incentive beyond what a fixed salary of the same expected value would provide.
<!-- YW5zOjA= -->
> When the market is imperfectly informed, the price responds to signals the manager can manipulate (reported earnings, visible short-run results). Short-horizon stock pay then rewards window-dressing and underinvestment in unobservable long-term projects. Longer vesting, deferred pay and clawbacks are the usual responses. Undiversified managers are more risk-averse, but "every project" overstates it; and a perfectly informative price would make stock pay a sharp, not a useless, incentive.
> Ref: Tirole Ch. 1 §1.2 (p. 20); Ch. 7 §7.2 (p. 299)
> Similar: Lista R8b

## val

Q: Fisher separation says every shareholder agrees the firm should maximize NPV, whatever each one's time preference. Which condition is essential for that unanimity?
- All shareholders share the same time preference and risk aversion, so the firm's investment plan matches each one's preferred consumption path, and this common taste is what makes the NPV rule the objective all of them agree on.
- The firm finances every project with retained earnings rather than external funds, so investment never changes the shareholders' current consumption, which makes their individual time preferences irrelevant to the investment decision.
- Shareholders can borrow and lend in perfect capital markets at the rate the firm uses, so each reshapes the timing of consumption privately and only needs the firm to maximize the present value of their wealth.
- Project cash flows are riskless, so their value does not depend on any shareholder's attitude toward risk; once cash flows are risky, unanimity on the NPV rule requires a single representative shareholder who owns the whole firm.
<!-- YW5zOjI= -->
> Separation comes from market access, not from similar tastes: with a perfect capital market, any consumption path can be financed privately, so the only thing a shareholder wants from the firm is the largest present value of wealth. With complete markets the logic extends to risk through state prices. The result fails exactly when markets are imperfect, which is where the rest of the course lives (credit rationing, costly external finance).
> Ref: Amaro de Matos Ch. 1, Prop. 1.1.1 (p. 12); Ross Cap. 9
> Similar: Lista R2

Q: A conglomerate uses one company-wide WACC to evaluate every division's projects. What systematic error follows?
- It overinvests in high-beta divisions and underinvests in low-beta ones, because risky projects are discounted at too low a rate and safe projects at too high a rate; the right rate depends on each project's own systematic risk.
- It underinvests across the board, because a company-wide WACC includes a premium for diversifiable risk that well-diversified investors do not require for projects held inside a conglomerate, which already diversifies them away.
- No error arises as long as the conglomerate keeps its overall leverage fixed, since by Modigliani–Miller the cost of capital is then the same for every asset the firm owns, whatever the risk of the division in which it sits.
- It overvalues divisions with high leverage, because the WACC ignores the tax shield on their debt; using the unlevered cost of equity for every division instead would remove the bias completely and give each project its correct value.
<!-- YW5zOjA= -->
> The discount rate is a property of the cash flows being valued, not of the firm that owns them. A single WACC is an average; projects riskier than average get too low a rate (accepted too often) and safer ones too high a rate (rejected too often). The fix is a divisional or project rate from pure-play comparables, unlevered and relevered. MM says leverage does not change asset risk; it does not say all assets share one risk.
> Ref: Ross 14.4 (CMPC/WACC); Higgins Ch. 8; Topic 2A slides on comparables and unlevering
> Similar: Lista R2

Q: In a model with entrepreneurial moral hazard, a project can have a large positive NPV and still go unfinanced. Why is NPV alone a misleading guide to financing in that setting?
- The NPV is computed at the riskless rate while investors demand a risk premium; once the cash flows are discounted at the CAPM rate instead, the NPV turns negative, so the project should not have been financed in the first place anyway.
- Investors care only about value that can be promised to them without destroying incentives; if the rent needed to keep the entrepreneur diligent is large, pledgeable income falls short of their outlay though value exceeds cost.
- Investors cannot verify the project's cash flows, so they value it only at its liquidation value; the NPV is irrelevant because no one can enforce a payment out of continuation value, whatever incentives the contract provides.
- Competition among lenders drives their expected return to zero, so they are indifferent and randomly refuse some positive-NPV projects; rationing is then a coordination failure among lenders rather than an incentive problem.
<!-- YW5zOjE= -->
> NPV measures total surplus; financing depends on how much of it is pledgeable. The entrepreneur must keep a stake large enough to prefer diligence over the private benefit, and that stake cannot be promised to investors. If pledgeable income is below what investors put in, the project is rationed even with positive NPV: this is the wedge between value and financeability that drives Topics 4 to 9. Discounting at the right rate does not create the gap.
> Ref: Tirole Ch. 3 §3.2 (p. 115); Ch. 4 §4.1 (p. 157)
> Similar: Lista R4

## mm

Q: Tirole treats the Modigliani–Miller theorem as a benchmark rather than a description of reality. What is its most useful role in corporate finance theory?
- It shows that capital structure is irrelevant in practice, because investors can always undo any leverage choice through homemade leverage, so firms should simply pick whichever source of financing is most convenient for them.
- It proves that debt is cheaper than equity, as the required return on debt is lower than on equity, so firms with access to credit should lever up as far as they can while the probability of default remains small.
- It holds only for firms with riskless debt; once default becomes possible, firm value depends on leverage even with no taxes or other frictions, which leaves the benchmark of limited use for real firms that can fail.
- It lists the conditions under which financing is irrelevant, so any theory in which capital structure matters must say which of them fails, such as taxes, agency costs, asymmetric information or incomplete contracts.
<!-- YW5zOjM= -->
> MM's value is negative: it says what must go wrong for financing to matter. That turns the capital-structure question into a search for the relevant friction, which is how Tirole organizes the book (agency, liquidity, asymmetric information, control). Homemade leverage is part of the proof, not a claim about practice. MM I survives risky debt in frictionless markets; default only matters when it carries real costs.
> Ref: Tirole Introduction (pp. 1–11); Ch. 2 §2.2 (p. 77)
> Similar: Lista R3

Q: A CFO argues: "Debt carries a lower required return than equity, so replacing equity with debt lowers our cost of capital." In a frictionless market without taxes, what is wrong with the argument?
- Debt is not really cheaper once default risk is priced, since its required return rises above the cost of equity at high leverage, which pushes the weighted average up and lowers the value of the firm beyond some point.
- The argument holds for small changes but not for large ones, because the cost of equity stays constant until the debt becomes risky, after which the weighted average cost of capital starts to rise again with leverage.
- As leverage rises, the remaining equity becomes riskier and its required return rises exactly enough to offset the cheaper debt, so the weighted average cost of capital and the value of the firm stay unchanged.
- The cost of debt and the cost of equity both stay constant, but operating risk rises with leverage, so the asset beta goes up, and that increase is exactly what leaves the weighted average cost of capital unchanged.
<!-- YW5zOjI= -->
> MM II: the cost of equity rises linearly with the debt–equity ratio (with riskless debt) because leverage concentrates the same asset risk on a smaller equity base. The weighted average stays at the asset return, fixed by operating risk alone. The cost of debt can rise with leverage, but never above the cost of equity, which always bears the residual risk. Asset beta depends on the business, not on how it is financed.
> Ref: Ross 16.3–16.4 (Proposição II); Amaro de Matos Ch. 2, Prop. 2.1.2 (p. 43); Topic 2A slides 39–105
> Similar: Lista R3

Q: The static trade-off theory balances the tax shield of debt against expected distress costs. Which empirical regularity is hardest for it to explain, and which theory accounts for it more naturally?
- Firms with tangible assets borrow more than firms with intangible assets; the pecking order explains this better, because tangible assets are easier for outsiders to value, which reduces the lemons discount on new equity issues.
- The most profitable firms tend to have the lowest leverage, though they have the most taxable income to shield; the pecking order explains this, since they fund investment internally and need little external finance.
- Leverage varies across industries but is stable within each one; market timing explains this better, because firms in the same industry face similar equity valuations and so tend to issue stock at the same moments.
- Firms with volatile cash flows borrow less than stable firms; the agency view explains this better, because volatility raises managers' private benefits and with them the managers' own demand for disciplining debt.
<!-- YW5zOjE= -->
> Trade-off predicts that profitable firms, with more income to shield and lower distress risk, should borrow more; the data show the opposite. In the pecking order, leverage is the cumulative result of financing deficits: profitable firms generate cash and borrow little. Tangibility and volatility are consistent with trade-off itself (lower distress costs, lower default risk), so they are not puzzles for it.
> Ref: Tirole Ch. 2 §2.5 (p. 95), Ch. 6 §6.1 (p. 237); Higgins Ch. 6 (pecking order, p. 218); Ross 16.10
> Similar: Lista R3

Q: Under the Modigliani–Miller assumptions, payout policy is irrelevant. Which pair of frictions gives the two main reasons in corporate finance theory why dividends and buybacks do move firm value?
- Asymmetric information, under which a payout signals cash-flow strength that is costly to fake, and agency, under which paying out cash removes funds that managers could otherwise spend on wasteful projects.
- Transaction costs, which make homemade dividends expensive for small investors, and clientele effects, under which every payout change raises value by attracting a new group of investors who happen to prefer it.
- Risk aversion, which makes a certain dividend today worth more than an uncertain capital gain later, and the tax advantage that dividends enjoy over capital gains for most individual investors in most countries.
- Liquidity, under which a firm that pays out cash can raise funds again later at no cost, and market completeness, under which a new payout spans a state of the world that the existing securities did not cover.
<!-- YW5zOjA= -->
> Signalling (Miller–Rock, Bhattacharya): only firms confident in future cash flows can sustain high payouts, so payout changes carry information. Free cash flow (Jensen): payouts and debt take discretionary cash away from managers. The "bird in the hand" argument confuses the timing of risk with its amount; clienteles change who holds the stock, not its value in equilibrium; dividends are usually taxed more heavily, not less.
> Ref: Amaro de Matos §4.1 (MM3, p. 100), §4.2 (Miller–Rock); Tirole Ch. 5 §5.6 (p. 225), Ch. 6 §6.3 (p. 249)
> Similar: Lista R3

## agency

Q: In the fixed-investment moral-hazard model, why does the entrepreneur's own net worth determine whether a positive-NPV project gets financed?
- Net worth acts as collateral that investors seize in case of failure; without it lenders face a total loss in the bad state, which is why only wealthy entrepreneurs can borrow at any interest rate that the lenders would accept.
- Net worth signals the entrepreneur's ability, since only good types manage to accumulate wealth; investors therefore lend to rich entrepreneurs because they rationally expect them to bring better projects to the market.
- Net worth determines the entrepreneur's risk aversion; poorer entrepreneurs are more risk-averse, so they prefer to shirk, and investors refuse to fund them because they fear low effort from anyone with little to lose.
- Investors can receive only the income left after the rent that keeps the entrepreneur diligent; net worth reduces how much must be borrowed, so with enough of it this limited pledgeable income covers what investors put in.
<!-- YW5zOjM= -->
> The incentive constraint fixes a minimum stake for the entrepreneur, which caps pledgeable income regardless of the entrepreneur's wealth. What wealth changes is the investors' outlay: the more the entrepreneur contributes, the less investors must recover. Hence a wealth threshold for financing. In the basic model wealth is invested in the project, not pledged as separate collateral, there is no adverse selection, and everyone is risk-neutral.
> Ref: Tirole Ch. 3 §3.2 (p. 115)
> Similar: Lista R4

Q: A firm whose existing debt is risky passes up a positive-NPV investment that would be financed with new equity. Which explanation is correct, and what usually fixes the problem?
- The new shares dilute existing shareholders, which reduces their control over the firm's decisions; the fix is to fund the project with internal cash instead, so that the control structure of the firm is left unaffected.
- Creditors hold covenants that forbid any new investment once leverage is high; the fix is to repay the debt early, since such covenants lapse once the outstanding balance has been paid off in full by the shareholders.
- Much of the value created goes to existing creditors by making their claims safer, so shareholders bear the cost but get less than the gain; writing down the debt or giving new money seniority can restore investment.
- The market undervalues the firm's equity because of its high leverage; the fix is to wait until the share price recovers, since the overhang disappears as soon as the market has updated its beliefs about the firm.
<!-- YW5zOjI= -->
> Debt overhang (Myers 1977): with risky debt outstanding, part of the NPV of a new project is a transfer to old creditors, so equity holders may reject it. Since the inefficiency hurts both groups, renegotiation (haircuts, debt-for-equity swaps) or priority for new money can create a surplus to share. Holdouts among dispersed creditors are what make renegotiation hard. Dilution and covenants are other issues; undervaluation belongs to the asymmetric-information story.
> Ref: Tirole Ch. 3 §3.3 (p. 125); Topic 4B lecture
> Similar: Lista Topic 4

Q: Why do shareholders of a highly levered firm sometimes prefer a riskier project with lower expected value, and how does this bear on the choice between debt and equity?
- Levered equity is like a call option on the assets, so with limited liability more variance raises its value while creditors bear the downside; creditors anticipate this and charge more, a cost of debt equity avoids.
- Shareholders are diversified and therefore indifferent to risk, while creditors are not; shareholders favour risky projects only when creditors pay for them, which happens whenever debt is cheap relative to equity.
- The riskier project has a higher beta and hence a higher required return, which shareholders mistake for higher value; better valuation methods, rather than any change in capital structure, are what solve the problem.
- Managers rather than shareholders pick the riskier project, to raise their own private benefits; shareholders oppose it, and replacing debt with equity only makes this conflict between managers and owners worse.
<!-- YW5zOjA= -->
> Asset substitution (Jensen–Meckling): convex payoffs make levered equity gain from mean-preserving or even value-reducing increases in risk. Rational creditors price this ex ante, so shareholders bear the cost through a higher interest rate or tighter covenants. It is one of the agency costs of debt that the trade-off between debt and equity must weigh. The other options misattribute the incentive.
> Ref: Tirole Ch. 2 §2.3 (covenants, p. 80); Topic 4B lecture (asset substitution); Ross 16.5–16.6
> Similar: Lista Topic 4

Q: Why can pledging collateral raise a moral-hazard-constrained borrower's capacity even when the collateral is worth less to the lender than to the borrower?
- Collateral eliminates moral hazard altogether, because a borrower who might lose it no longer has any reason to shirk, so investors lend up to the full value of the project, whatever the collateral itself is worth.
- Collateral matters only as a signal: good types pledge it to separate from bad ones, so it raises capacity under adverse selection but has no role at all in a pure moral-hazard model with a single type of borrower.
- Collateral raises capacity only when lenders value it more than the borrower does; when it is worth less to them, pledging it destroys value, and a rationed borrower is always better off keeping the asset.
- Collateral pays investors in bad outcomes without relying on diligence, and losing it on failure makes shirking costlier; that deadweight loss is worth bearing when the borrower would otherwise be rationed.
<!-- YW5zOjM= -->
> Pledging an asset in the failure state adds pledgeable income directly and widens the gap between the borrower's payoffs in success and failure, which relaxes the incentive constraint. The transfer is inefficient when the lender values the asset less, but that cost is smaller than the gain from being funded. So collateral is used by poorer borrowers and in bad states first. It is a moral-hazard tool here; its signalling role is a separate story.
> Ref: Tirole Ch. 4 §4.3 (p. 164)
> Similar: Lista R4

## liq

Q: In Tirole's model with an intermediate liquidity shock, why does a credit-constrained firm hoard liquidity in advance rather than plan to raise funds when the shock hits?
- Raising funds at the shock date is costly only because of transaction fees; hoarding liquidity saves those fees, so the firm hoards whenever the fees exceed the return it gives up by holding idle cash in the meantime.
- At the shock date only pledgeable income can be raised, which may not cover the reinvestment need even when continuing is efficient; liquidity arranged in advance fills the gap, at the cost of a smaller initial scale.
- Investors at the shock date are less patient than the initial investors and demand a higher interest rate; hoarding exploits the cheaper rate available at the start and leaves the initial scale of the project unaffected.
- The firm hoards liquidity to signal that it is a good type, as only firms expecting high returns can afford to keep idle cash; bad types do not hoard, so liquidity holdings separate the two types for investors.
<!-- YW5zOjE= -->
> Continuation is efficient for shocks below the expected value of the continued project, but only shocks below the pledgeable part can be financed on the spot. For shocks between the two, the firm needs funds secured in advance (cash, credit lines). Each unit of hoarded liquidity is a unit not invested at the start: the liquidity–scale trade-off. There is no fee or signalling element in the model.
> Ref: Tirole Ch. 5 §5.2 (p. 201), §5.3 (p. 207)
> Similar: Lista R6

Q: Jensen's free-cash-flow argument and the liquidity-hoarding argument push in opposite directions. How does the theory reconcile them?
- The two arguments apply to different firms: young firms need liquidity and mature firms face free-cash-flow problems, so each firm should hold either a large cash buffer or none at all, and never anything in between.
- Liquidity hoarding dominates, because the cost of a missed reinvestment is always larger than the cost of waste; free-cash-flow problems matter only in firms with dispersed ownership and no independent board.
- Liquidity should be there in states where reinvestment is efficient but kept from the manager where it would fund waste; credit lines and covenants deliver cash state by state, which plain cash holdings cannot.
- The free-cash-flow problem dominates, because managers always waste idle cash; firms should pay out all their earnings and rely on new equity issues when shocks arrive, which markets supply on fair terms.
<!-- YW5zOjI= -->
> Both are about the same object: who controls cash in which state. The optimal contract gives the firm enough liquidity to survive shocks worth surviving and takes away cash that would only finance projects investors would refuse. Short-term debt, payout commitments and conditional credit lines implement this state contingency; an unconditional cash pile does not. Neither argument dominates in general.
> Ref: Tirole Ch. 5 §5.3 (p. 207), §5.6 (p. 225); Ch. 1 §1.6 (p. 51)
> Similar: Lista R6

Q: Why would a firm whose shareholders are risk-neutral and diversified hedge risks that are unrelated to its management's choices?
- Hedging lowers the firm's beta and therefore its cost of capital, which raises value even for diversified shareholders, because systematic risk carried by the firm is priced by the CAPM and investors pay to have it removed.
- Hedging raises the expected cash flow of the firm, because derivative markets pay a premium to firms that sell them protection, so hedging is a reliable source of profit as long as the derivative markets remain liquid.
- Hedging matters only to undiversified managers, so it is a pure agency cost that shareholders tolerate to keep talented executives; it adds no value for shareholders themselves, who could diversify the risk on their own.
- Hedging shifts funds into states where internal cash is scarce and outside finance costly, so the firm can keep investing there; it also strips luck out of performance measures, so pay can reward effort instead.
<!-- YW5zOjM= -->
> With costly external finance, net worth matters for investment, so smoothing net worth across states raises expected value (Froot–Scharfstein–Stein; Tirole §5.4). Hedging exogenous noise also makes accounting or price signals more informative about effort (sufficient-statistic logic). Hedging at fair prices does not change value through beta: the risk is just transferred at its market price. Derivatives earn no systematic premium for hedgers.
> Ref: Tirole Ch. 5 §5.4 (p. 213); Higgins Ch. 5 appendix (derivatives)
> Similar: Lista R6

## asym

Q: When entrepreneurs know more about their projects than investors do, why can good firms be hurt by the mere presence of bad firms seeking the same financing?
- Investors price claims at the average quality of issuers, so good firms must sell below true value and cross-subsidize bad ones, and they may forgo profitable projects rather than issue, so the market can break down.
- Bad firms bid up interest rates by borrowing aggressively, so good firms face higher rates only through competition for scarce funds, without any mispricing of the securities that the good firms themselves issue.
- Investors refuse to lend to any firm when they cannot tell types apart, so all firms are excluded from financing whatever the share of good types in the population, and this exclusion holds even for very safe projects.
- Good firms are hurt only because they must pay for audits that bad firms skip; once audit costs are subsidized, the market reaches the full-information outcome with no need for further intervention by anyone.
<!-- YW5zOjA= -->
> With pooling, every issuer receives the same terms, priced at average quality. Good types are underpriced and transfer value to bad types (cross-subsidization). If the transfer exceeds the project's NPV, good types drop out, the pool worsens, and financing can collapse (Akerlof). Whether the market breaks down depends on the share of good types and on the NPV, which is why exclusion is not automatic.
> Ref: Tirole Ch. 6 §6.2 (p. 241)
> Similar: Lista R5

Q: Why does the pecking-order argument rank internal funds first, then debt, then equity?
- Internal funds have no cost of capital, debt carries a tax shield and equity carries neither; the ranking reflects the tax treatment of each source of funds and holds independently of what the managers know.
- Securities less sensitive to the insider's private information are less mispriced; internal funds involve none, safe debt little and equity the most, so equity carries the largest lemons discount and the worst signal.
- Equity issues require a vote of existing shareholders while debt issues do not, and internal funds need no approval at all; the ranking reflects how hard each source is to obtain under the firm's charter and bylaws.
- Debt disciplines managers by committing them to payouts, while equity leaves cash at their discretion; the ranking reflects agency costs, which rise steadily as the firm moves from internal funds to debt to equity.
<!-- YW5zOjE= -->
> Myers–Majluf: the cost of external finance under asymmetric information is the mispricing of the claim sold, which grows with its sensitivity to the insider's information. Internal funds sell nothing; low-risk debt is nearly information-insensitive; equity is the most sensitive. Internal funds have an opportunity cost, so the ranking is not about a zero cost of capital; the agency story does not deliver this ordering (internal cash is the least disciplined).
> Ref: Tirole Ch. 6 §6.1 (p. 237), §6.2 (p. 241); Higgins Ch. 6 (p. 218)
> Similar: Lista R5

Q: Share prices typically fall when a firm announces a seasoned equity offering. Which interpretation follows from asymmetric information, and what should weaken the effect?
- New shares dilute existing holders' claims on earnings, and the price falls in proportion to that dilution; the drop should be smaller when the firm issues fewer new shares, whatever investors happen to know about the firm.
- The new shares raise the supply of stock in a market with downward-sloping demand, so the price must fall to attract buyers; the drop should be smaller for firms that already have many analysts following them closely.
- Managers acting for existing shareholders prefer to issue when shares look overvalued, so investors read the issue as bad news; the drop should be smaller when information asymmetry is low, as after earnings releases.
- The issue raises the firm's cost of capital, so the present value of its projects falls; the drop should be smaller when the proceeds go to repay existing debt rather than to fund new investment opportunities.
<!-- YW5zOjI= -->
> The issue decision reveals information: if managers issue when the stock is overpriced, the announcement lowers the market's estimate of value (Myers–Majluf), which matches the roughly −2% to −3% average reactions. The prediction that reactions shrink when asymmetry is low (after disclosures, for transparent firms) has empirical support. Mechanical dilution is priced in fair issues and does not by itself lower the share price.
> Ref: Tirole Ch. 6 §6.1 (p. 237); Ewens & Farre-Mensa (2022) on SEO reactions
> Similar: Lista R5

Q: Under asymmetric information, a good firm can separate itself from bad ones by accepting costly financing terms. Which mechanism illustrates this, and what is its cost?
- The insider retains a larger stake or pledges more collateral, which is cheaper for a good type likely to succeed; the cost is a distortion relative to full information, such as underdiversification or excess collateral.
- The firm's insiders buy shares in the open market at the price outsiders pay; the cost falls equally on good and bad types, and that equal burden is precisely what makes the purchase a credible signal to the market.
- The firm issues more equity than it needs, because only good firms can find buyers for large issues; the cost is the idle cash that results, which bad firms cannot afford to hold for long without investors noticing.
- The firm pays a high dividend financed by new debt, because markets reward payouts regardless of type; the cost is the tax on dividends, which falls on good and bad firms alike and so signals nothing about the type.
<!-- YW5zOjA= -->
> A signal separates only if it is cheaper for the good type (single crossing). Retained ownership (Leland–Pyle), collateral, short maturity and underpricing all qualify, because their cost depends on the probability of success. The price is a dissipative distortion: the good type bears risk or inefficiency it would avoid under full information. A cost borne equally by both types cannot separate them.
> Ref: Tirole Ch. 6 §6.3 (p. 249); Amaro de Matos §3.2 (Leland–Pyle, p. 84)
> Similar: Lista R5

## activ

Q: Tirole distinguishes active monitoring, which changes the firm's decisions, from speculative monitoring, which only measures value. How does speculative monitoring discipline management?
- It threatens a large block sale that depresses the price enough for the board to fire the manager; the discipline comes from the exit itself, without any effect on how informative the share price is about effort.
- It lowers the firm's cost of capital, because liquid markets attract investors who accept lower returns; managers then invest more, and the extra investment raises value whatever the level of the manager's effort.
- It makes the price more informative about the manager's past performance, so pay tied to the price or its later value rewards effort more precisely, though the speculator never intervenes in the firm.
- It gives speculators voting power, since traders who gather information accumulate shares and then vote out underperforming managers at the next general meeting, so speculation turns into active intervention.
<!-- YW5zOjI= -->
> Speculators collect information to trade on it, and trading impounds that information into the price. A more informative price is a better performance measure, so incentive pay tied to it can be sharper (Holmström–Tirole 1993). Liquidity matters because it lets informed traders profit. Speculative monitoring is backward-looking and never intervenes; once a trader votes, it becomes active monitoring.
> Ref: Tirole Ch. 8 §8.1 (p. 333), §8.2 (p. 338), §8.3 (p. 345)
> Similar: Lista R8

Q: Why is active monitoring undersupplied when ownership is dispersed, and why does a large blockholder not fully solve the problem?
- Dispersed shareholders lack any legal right to monitor, which only boards have; a blockholder solves this completely, since owning a block grants a board seat and with it full access to information and full control.
- Managers hide information from all shareholders equally, so monitoring is undersupplied; a blockholder faces the same opacity as anyone else, so ownership concentration has no effect on the amount of monitoring done.
- Small shareholders monitor too much rather than too little, duplicating each other's effort; a blockholder reduces this waste, but the market then misprices the shares because fewer investors gather information.
- Each holder pays the full cost of monitoring but gets a pro-rata share of the gain, so small holders free-ride; a blockholder captures more of it but loses liquidity and diversification and may expropriate minorities.
<!-- YW5zOjM= -->
> Monitoring is a public good among shareholders: each one weighs the private cost against a small share of the benefit. A large stake fixes part of this, at a cost: an illiquid, undiversified position, and the possibility that the blockholder colludes with management or diverts value from minorities. Activism is therefore a trade-off between monitoring and the costs of concentration, not a free solution.
> Ref: Tirole Ch. 1 §1.4 (p. 36); Ch. 9 §9.3 (p. 366), §9.5 (p. 374)
> Similar: Lista R8

Q: When an active monitor such as a bank or venture capitalist co-invests alongside uninformed investors, why must the monitor hold a substantial stake in the project?
- The stake is required by regulation to cap the monitor's exposure; without it, the monitor could lend more than the project needs and push excessive leverage onto both the entrepreneur and the other investors.
- Monitoring is unobservable, so the monitor has its own moral hazard; only a large enough stake makes it worth the cost, and since informed capital is scarce and costly, firms use as little as incentives allow.
- The stake signals to uninformed investors that the project is good, since monitors invest only in good projects; once that signal is sent, the size of the stake has no further effect on how much monitoring is done.
- The stake gives the monitor control rights, and control alone ensures monitoring; the monitor's incentive does not depend on the payoff from the stake at all, only on the votes that the stake happens to carry.
<!-- YW5zOjE= -->
> In the Holmström–Tirole intermediation model, the monitor reduces the entrepreneur's private benefit but must itself be induced to monitor, which requires a stake large enough that its expected gain covers the cost. Informed capital earns a premium over uninformed capital, so the borrower uses the minimum stake consistent with the monitor's incentive constraint and raises the rest from cheaper uninformed investors.
> Ref: Tirole Ch. 9 §9.2 (p. 356); Ch. 13 §13.3 (p. 478)
> Similar: Lista R8

## ma

Q: In a tender offer for a widely held firm, why may a value-improving raider fail to profit, and which device restores its incentive?
- Target managers always reject the bid, so the raider must pay a premium to the board on top of the market price; golden parachutes restore the incentive by buying the managers' consent well ahead of the bid itself.
- The market price already includes the expected improvement before the bid, so the raider overpays; secrecy before the bid, rather than any change to its terms, is the only device that restores the incentive.
- Shareholders tender too eagerly, which drives the price up as raiders compete; a supermajority rule restores the incentive by limiting how many shareholders may tender their shares to the raider.
- Each small shareholder expects the bid to succeed without them and holds out for the post-takeover value, so the raider pays away the gain; dilution rights or a pre-bid toehold let it keep part of it.
<!-- YW5zOjM= -->
> Grossman–Hart: a shareholder too small to be pivotal tenders only if the bid matches the post-takeover value, so all the improvement goes to target shareholders and a bid with costs cannot be profitable. Allowing the raider to dilute non-tendering shareholders, or to buy a toehold at pre-bid prices, gives it a share of the gain. Managerial resistance and competition are separate issues that raise the premium further.
> Ref: Tirole Ch. 11 §11.5 (p. 431); Ch. 1 §1.5 (p. 43)
> Similar: Lista R9

Q: Antitakeover defenses such as poison pills admit two competing interpretations. Which pair describes them?
- They entrench managers by shielding them from control contests, weakening ex ante incentives; but they can also raise the board's bargaining power, lifting premia in takeovers that still go ahead.
- They protect creditors by blocking leveraged acquisitions, which reduces their risk; but they also raise the cost of debt, because creditors lose the option of selling their claims to an acquirer at a favourable price.
- They signal that the target is undervalued, which raises its price; but they also reveal private information to competitors, who can then copy the target's strategy and erode the value it was protecting.
- They solve the free-rider problem by coordinating shareholders' tender decisions; but they also raise the raider's financing cost, so fewer bids are made while the premia paid in completed bids stay unchanged.
<!-- YW5zOjA= -->
> Defenses act like a reserve price set by a monopoly seller: they extract more of the raider's surplus in the deals that go ahead, but block some value-improving deals. Blocking deals also removes the takeover threat that disciplines managers ex ante. Whether defenses help or hurt shareholders depends on who controls them and on how much the threat mattered for incentives.
> Ref: Tirole Ch. 11 §11.3 (p. 426), §11.4 (p. 429), §11.8 (p. 441)
> Similar: Lista R9

Q: According to Shleifer and Vishny, why may a distressed firm forced to sell specialized assets get a price far below their value in best use?
- Buyers suspect the seller is hiding defects in the assets, so they offer only the average price for assets of that type; the discount reflects adverse selection and is unrelated to the buyers' own financial condition.
- Bankruptcy law forces sellers to accept the first bid received, and courts discount specialized assets by a fixed percentage; the discount is a legal cost that a better insolvency regime would remove entirely.
- The natural buyers are industry peers, likely hit by the same shock and short of funds; the assets go to outsiders who value them less, so asset values and debt capacity fall together with industry conditions.
- Specialized assets have no alternative use at all, so their price is always zero once the firm fails; debt capacity therefore depends only on general-purpose assets, whatever the state of the industry at the time.
<!-- YW5zOjI= -->
> Asset liquidity is endogenous: specialized assets are worth most to industry insiders, who tend to be constrained exactly when sellers are (correlated shocks). Fire sales to lower-value users follow, so liquidation values, and thus debt capacity, are procyclical and industry-specific. This links M&A to the macro amplification of Topic 9. Lemons and legal frictions can add discounts, but they are not the Shleifer–Vishny mechanism.
> Ref: Tirole Ch. 14 §14.2 (p. 499); Amaro de Matos Ch. 8, Prop. 8.1.1
> Similar: Lista R9

## macro

Q: In the balance-sheet channel, why do agency frictions amplify the effect of a small negative shock on aggregate investment?
- The shock raises the interest rate savers demand, and since all firms borrow at that rate, investment falls in proportion; net worth plays no role, as lenders care only about the expected returns of the projects.
- The shock cuts entrepreneurs' net worth, and since borrowing capacity is tied to it, investment falls by more than the shock's effect on returns; lower investment then lowers future net worth, propagating the shock.
- The shock makes managers more risk-averse, so they cut investment to protect their private benefits; the effect is only temporary, because net worth is fully restored as soon as the original shock has passed.
- The shock reduces the money supply, and banks ration credit to all firms equally; the amplification comes from the banks' reserves and is independent of the borrowers' own financial positions and net worth.
<!-- YW5zOjE= -->
> When investment is constrained by pledgeable income relative to net worth, a shock to net worth has a first-order effect on investment beyond its effect on productivity. Lower investment today means lower profits and net worth tomorrow, so the shock persists (financial accelerator, Bernanke–Gertler). Under the first best, net worth would be irrelevant and the response would be smaller and shorter.
> Ref: Tirole Ch. 13 §13.2 (p. 471), §13.4 (p. 484)
> Similar: Lista R10

Q: In Kiyotaki–Moore-style models, durable assets serve both as productive inputs and as collateral. Why does this create a dynamic multiplier?
- A lower asset price cuts constrained firms' borrowing capacity, so they shrink their holdings; assets move to less productive users, lowering future prices, and expected lower prices push today's price down further.
- A fall in the asset price raises the real value of debt that is fixed in nominal terms; the dynamic multiplier comes from deflation alone and disappears as soon as all debt contracts are indexed to the price level.
- A fall in the asset price makes collateral cheaper to buy, so constrained firms acquire more of it; this stabilizes the economy, and any multiplier that remains comes only from the behaviour of unconstrained firms.
- A fall in the asset price lowers the return on savings, which reduces household saving; the multiplier arises from the saving rate, and the use of assets as collateral plays no essential role in the propagation.
<!-- YW5zOjA= -->
> Borrowing is limited by the value of collateral, so asset prices feed into investment and asset holdings, which feed back into asset prices: today's price is the discounted value of future marginal products, which depend on who holds the assets. Reallocation to less productive users and its persistence create a multiplier well beyond the initial shock. This generalizes the Shleifer–Vishny logic to a dynamic economy.
> Ref: Tirole Ch. 14 §14.3 (p. 509)
> Similar: Lista R10

Q: Why may the private sector be unable to provide itself with enough liquidity against an aggregate shock, creating a role for government-supplied liquidity?
- Firms cannot trade with each other at all, because markets are incomplete; the government supplies liquidity by printing money, which raises every firm's net worth one for one without any later cost to anyone.
- Firms always hoard too much liquidity, because they ignore its social value; government liquidity is needed to reduce private hoarding, which would otherwise crowd out productive investment in the good states.
- Aggregate shocks are uninsurable by definition, so no liquidity can help; the government's only role is to bail out failing firms after the shock, which is cheaper than any form of liquidity arranged in advance.
- Claims on other firms are worth little when every firm is hit at once; the state can pledge future taxes on consumers' income, which firms cannot, and so supply outside liquidity, such as public bonds, in those states.
<!-- YW5zOjM= -->
> Holmström–Tirole: with idiosyncratic shocks, firms can insure each other by holding claims on one another. With an aggregate shock, all those claims lose value together, so inside liquidity is insufficient. The government's unique asset is its power to tax future consumer income, which no private contract can pledge; government bonds transfer that capacity to the states where it is needed, and they earn a liquidity premium.
> Ref: Tirole Ch. 15 §15.2 (p. 518), §15.3 (p. 523)
> Similar: Lista R10
