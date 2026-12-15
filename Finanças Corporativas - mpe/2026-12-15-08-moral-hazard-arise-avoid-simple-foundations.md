---
quiz: "2026-12-15 · 08 · Moral hazard — how it arises, how to avoid it, what it costs (simple foundations; Topics 4A, 4B, 5)"
tags:
  mh-arise: "Foundations — how moral hazard arises: hidden action, private benefits, limited liability, commitment"
  mh-avoid: "Foundations — how moral hazard is mitigated and measured: incentive pay, pledgeable income, reputation, punishment, evidence"
  mh-deck: "Deck statements — what moral hazard costs and why debt helps"
---

## mh-arise

Q: In the deck's fixed-investment model, which combination of features creates the moral-hazard problem between the entrepreneur and outside investors?
- The entrepreneur is risk-averse and investors are risk-neutral, so she prefers safe projects; investors cannot insure her, and she takes too little risk.
- The action cannot be observed or written into the contract, its private benefit accrues to her alone, and limited liability means she pays nothing on failure.
- The entrepreneur knows her success probability and investors do not, so bad types mimic good ones; limited liability then lets bad types borrow at the good rate.
- Interest is tax-deductible and dividends are not, so she prefers debt; the tax saving accrues to her alone, and investors bear the cost through lower repayments.
<!-- YW5zOjE= -->
> The deck's ingredients: the action is "unobservable" and chosen after the contract ("hidden action"), so "contracts cannot specify it"; the private benefit $B$ is non-pecuniary — "financial returns can be shared with outside investors, non-pecuniary aspects (private benefits) accrue to the entrepreneur only"; and with limited liability "the payment to investors if the project fails is zero in any contract", so the only incentive lever is her reward on success. Unknown types (option C) are adverse selection, not moral hazard.
> Ref: Topic4_A.pdf slides 11–19 (moral hazard, private benefits, limited liability, contracts) and 21 (conflict of interests); Tirole Ch. 3 §3.2 (p. 115) and Ch. 1 §1.1 (managerial moral hazard, p. 15)

Q: In the deck's model, investors receive $R_u$ and the entrepreneur $R_f = R - R_u$ on success, both get 0 on failure, diligence ($a_H$) gives success probability $p_H$, shirking ($a_L$) gives $p_L < p_H$ plus a private benefit $B$. Which statement of the conflict of interest matches the deck?
- Investors prefer $a_H$ only when $R_u$ is large, and she prefers $a_H$ only when $R_f$ is small, so a conflict arises for every contract with $0 < R_u < R$.
- Investors and the entrepreneur both prefer $a_H$ for any contract, since $p_H > p_L$ raises the value of both claims; the conflict comes only from limited liability.
- Investors prefer $a_L$ when $R_u$ is small, since shirking lowers the risk of the loan; she prefers $a_H$, since $p_H R_f > p_L R_f$; the conflict runs from investors to her.
- Investors prefer $a_H$ for any $R_u > 0$, since $p_H R_u > p_L R_u$; she may still prefer $a_L$, since it is possible that $p_H R_f < p_L R_f + B$.
<!-- YW5zOjM= -->
> The deck: "Given a contract $R_u$, outside investors always want the entrepreneur to choose $a_H$ ... $p_H R_u > p_L R_u$. Choosing $a_H$ also maximizes the entrepreneur's expected financial return as $p_H R_f > p_L R_f$, but choosing $a_L$ generates a private benefit $B$ that only benefits the entrepreneur." Hence "it is possible that $p_H R_u > p_L R_u$ but $p_H R_f < p_L R_f + B$": she weighs only her share of the return against the whole of $B$.
> Ref: Topic4_A.pdf slides 21–22 (conflict of interests; assumptions); Tirole Ch. 3 §3.2 (p. 115)

Q: A borrower with wealth just below the financing threshold would be better off if she could promise to be diligent, yet she is turned down. What, according to the deck, is the source of her problem?
- A commitment problem: once the contract is signed, her success reward is too small to make diligence beat her private benefit, so she would shirk, and lenders anticipate it.
- An information problem: lenders cannot tell whether she is diligent by nature or a shirker, so they turn down every borrower whose type they cannot verify before lending.
- A pricing problem: lenders could finance her at a higher rate that covers the risk of shirking, but usury laws cap the rate below what lenders would need to charge.
- A collateral problem: she is willing to pay the equilibrium rate but cannot post the collateral lenders require, which is why the deck calls her situation credit rationing.
<!-- YW5zOjA= -->
> The deck: "Entrepreneurs with low A face a commitment problem: they would be better off by exerting choosing $a_H$. However, once the contract is signed, they have the incentives to choose $a_L$." A promise to repay $(I-A)/p_H$ leaves her less than $B/\Delta p$ on success, so "the entrepreneur ends up choosing $a_L$, leaving the lender with negative profits"; she "bear[s] the moral hazard costs". Lacking collateral is, by the deck's definition, not rationing, and a higher rate makes things worse.
> Ref: Topic4_A.pdf slides 32–34 (credit rationing; commitment problem); Tirole Ch. 3 §3.1 (p. 113) and §3.2 (p. 115)

## mh-avoid

Q: The project pays $R_S$ on success and $R_F > 0$ on failure; the entrepreneur gets $R_f^S$ and $R_f^F$, diligence raises the success probability by $\Delta p$, shirking yields $B$. Which incentive constraint does the deck write, and why is a reward on failure costly?
- $R_f^S + R_f^F \ge B/\Delta p$: rewards in both states add up, so a reward on failure lets investors lower $R_f^S$ one for one and leaves pledgeable income unchanged.
- $R_f^S \ge B/\Delta p$ alone: failure rewards do not enter the constraint, so they are costly only because they are paid out of $R_F$, which belongs to investors.
- $R_f^S - R_f^F \ge B/\Delta p$: a reward on failure lowers the gain from diligence, so the success reward must rise to keep it, which cuts what investors can be paid.
- $R_f^F - R_f^S \ge B/\Delta p$: she must be paid more on failure than on success, so that she is insured against bad luck, which raises the expected cost of her pay.
<!-- YW5zOjI= -->
> IC: $p_H R_f^S + (1-p_H)R_f^F \ge p_L R_f^S + (1-p_L)R_f^F + B$, i.e. $R_f^S - R_f^F \ge B/\Delta p$. The deck: "A higher reward in case of failure reduces the marginal benefit of $a_H$. To keep the same marginal benefit of $a_H$ we also need to increase the reward in case of success, decreasing the amount that lenders can obtain (i.e. decreasing the pledgeable income)." Hence $R_f^F = 0$ is optimal.
> Ref: Topic4_A.pdf slides 53–55 (incentive constraint with $R_S, R_F$; "Note the cost of rewarding the entrepreneur in case of failure"); Tirole Ch. 3 §3.5 (p. 130)

Q: Why does the deck search for the contract that maximises pledgeable income, rather than the one that maximises the project's NPV?
- Financing occurs only if expected pledgeable income covers the amount borrowed, so the more of it a contract creates, the more low-wealth entrepreneurs obtain credit.
- The NPV is the same under every contract that induces diligence, so pledgeable income is the only quantity that depends on the contract; it is what investors are paid.
- Investors are competitive, so they capture all the pledgeable income; maximising it maximises their profit and hence the supply of credit in the market.
- Pledgeable income equals the entrepreneur's expected payoff, so maximising it is the same as maximising her utility subject to investors breaking even.
<!-- YW5zOjA= -->
> The deck: "Financing takes place if and only if expected pledgeable income ≥ $I - A$", where pledgeable income is "the maximum expected amount that lenders can receive that is consistent with entrepreneurs having incentives to choose $a_H$". "The higher the pledgeable income, the larger the amount that outside investors can lend/invest and the smaller the credit rationing problem: more entrepreneurs (with smaller initial wealth A) can obtain credit." Competitive investors only break even, and pledgeable income is investors' maximum, not her payoff.
> Ref: Topic4_A.pdf slide 53 (asymmetric information: action is not observable) and 28–30 (IR, financing condition); Tirole Ch. 3 §3.2 (p. 115) and Ch. 4 §4.1 (the quest for pledgeable income, p. 157)

Q: The deck's asset-substitution model is static. How does it say a multi-period setting can mitigate the incentive to act against current creditors and shareholders?
- Repeated play lets creditors renegotiate the debt every period, so any risk the manager takes is priced away immediately and gives shareholders no gain.
- The need to raise outside funds again gives a reason to build a good reputation, since a record of such dealings worsens the terms of future capital.
- A longer horizon lowers the manager's discount rate, so the private benefits of acting against investors shrink relative to the value of his equity stake.
- Over many periods the law of large numbers removes the risk of each project, so the manager has no risky project left to shift toward and the problem disappears.
<!-- YW5zOjE= -->
> The deck: "In a multi-period setting the need to access markets in the future generates an incentive to build a good reputation and can mitigate the problem", quoting Jensen and Meckling (1976): if the manager "develops a reputation for such dealings, he can expect this to unfavorably influence the terms at which he can obtain future capital ... This will tend to increase the benefits associated with 'sainthood' and will tend to reduce the size of the agency costs." The same logic underlies termination threats in Topic 5.
> Ref: Topic4_B.pdf slide 15 (asset substitution: mitigation; Jensen and Meckling 1976); Topic_5.pdf slide 3 (repeated interaction, termination); Tirole Ch. 4 §4.7 (sequential projects, reputation, p. 183)

Q: The deck presents the debt contract as the best way to provide incentives under moral hazard. How does it describe the two stages at which debt works?
- At the moral-hazard stage the lender monitors hours worked and spending; at maturity, a borrower who repays in full is rewarded with a lower rate on the next loan.
- At the moral-hazard stage the borrower pays interest every period; at maturity, the lender shares in any upside, so the borrower and the lender gain together.
- At the moral-hazard stage covenants fix the borrower's hours and projects; at maturity, a default is renegotiated so the borrower keeps a share of the cash flow.
- At the moral-hazard stage the borrower takes noncontractible actions that hurt the lender; at maturity, default brings liquidation and a bad credit record.
<!-- YW5zOjM= -->
> The deck's timeline: at the moral-hazard stage there are "noncontractible actions that benefit the borrower but hurt the lender. Example: hours worked, wasteful spending, pet projects with poor financial returns"; at maturity, "if default takes place, no financial payoff (liquidation) and 'punishment' (checkered credit record, less access to credit in the future)". The threat at maturity is what disciplines the hidden actions — which is why the prospect of renegotiation, which softens the punishment, weakens it.
> Ref: Topic4_B.pdf slides 37–38 (the costs of debt renegotiation: debt as an incentive contract); Tirole Ch. 3 §3.2 (p. 115)

Q: In the Karlan–Zinman (2009) model presented in the deck, effort is chosen after the loan is taken up, given the contract rate $r_c$ and the cost of default $C_b(r_f)$, which falls with the rate $r_f$ on future loans. Which hidden-action effects does the model predict, and how does the regression of default on $r_o$, $r_c$ and $C$ capture them?
- Effort rises with the contract rate, since a costlier loan must be worked off, and falls with the cost of default; the regression gives $\beta_c < 0$ and $\beta_b > 0$.
- Effort falls as the offer rate rises, since a riskier pool takes up the loan; the regression gives $\beta_o > 0$, which is the only hidden-action effect identified.
- Effort falls with the contract rate and rises with the cost of default, so a lower future rate raises repayment; the regression gives $\beta_c > 0$ and $\beta_b < 0$.
- Effort does not depend on rates, since types fix effort at take-up; the regression gives $\beta_c = \beta_b = 0$, and all default variation comes from selection.
<!-- YW5zOjI= -->
> The deck: "Hidden action effect 1: Given (A2), effort is decreasing in $r_c$"; "Hidden action effect 2: ... effort increases as the cost of default increases. Thus, repayment increases when $r_f$ decreases (dynamic repayment incentive)". In $Y_i = \alpha + \beta_o r_o + \beta_c r_c + \beta_b C + \dots$, with $Y_i$ a default measure, "$\beta_c > 0$ identifies any hidden action effect 1" and "$\beta_b < 0$ identifies any hidden action effect 2", while $\beta_o > 0$ is adverse selection. Randomising $r_c$ and $r_f$ after take-up holds the borrower pool fixed.
> Ref: Topic4_B.pdf slides 45–58 (identifying information asymmetries; Karlan and Zinman 2009); Tirole: no matching section for this evidence

## mh-deck

Q: The deck compares the moral-hazard cost of expected debt renegotiation to a well-known concern about banks. Which comparison does it make?
- Too-big-to-fail banks take too much risk because they expect a bailout if insolvent, just as expected renegotiation softens a borrower's incentives.
- Banks run on each other because depositors fear losses, just as creditors rush to seize a defaulting borrower's assets before renegotiation can begin.
- Banks hold too much capital because equity is costly, just as borrowers keep too much cash in anticipation of a renegotiation they will need later.
- Banks lend too little in recessions because capital falls, just as creditors refuse to renegotiate when the borrower's net worth is at its lowest.
<!-- YW5zOjA= -->
> The deck: "the prospect of renegotiation can be ex ante inefficient. The moral hazard costs of renegotiation are similar to the concern that too-big-to-fail banks take too much risk because they know that they will be bailed out in case of insolvency. Public policy should take into account costs and benefits." In both cases an expected rescue weakens the punishment that disciplines behaviour beforehand.
> Ref: Topic4_B.pdf slides 38–40 (the costs of debt renegotiation); Tirole Ch. 5 §5.5 (soft budget constraint, p. 220)

Q: The deck shows that debt raises more pledgeable income than outside equity when the project pays $R_S$ on success and $R_F > 0$ on failure. What intuition does it give for this?
- Debt is senior, so in default it is repaid before equity; seniority alone lowers the lender's risk and so raises the amount that lenders are willing to lend.
- Debt carries a tax shield that equity lacks, so for the same promised repayment the entrepreneur keeps more cash, and her stronger incentives raise pledgeable income.
- Debt has a lower expected return than equity, so the entrepreneur pays less for the same funds and keeps a larger share of the project's NPV in both states.
- Debt maximises the entrepreneur's return from diligence: investors take the whole failure return, so she gets nothing on failure and all upside above the face value.
<!-- YW5zOjM= -->
> The deck: "Setting $R_f^F = 0$ maximizes investors' payoff"; "All projects that can be financed with equity can also be financed with debt, but the reverse does not hold. Intuition: debt contract maximizes the return from choosing $a_H$ that accrues to the entrepreneur." The payoff diagrams show investors taking $R_u^F = R_F$ under debt (so $R_f^F = 0$) but $R_u^F < R_F$ under equity (so $R_f^F > 0$). The argument uses neither taxes nor seniority as such.
> Ref: Topic4_A.pdf slides 62–65 (debt vs equity; payoff diagrams); Tirole Ch. 3 §3.5 (inside equity and outside debt, p. 130)
