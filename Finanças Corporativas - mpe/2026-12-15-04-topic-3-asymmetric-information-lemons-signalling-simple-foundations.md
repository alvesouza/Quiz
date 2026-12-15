---
quiz: "2026-12-15 · 04 · Topic 3 — Asymmetric information: lemons, cross-subsidisation and signalling (simple foundations)"
tags:
  t3-found: "Foundations — Topic 3: the lemons credit model, its benchmark, equilibrium and evidence"
  t3-deck: "Deck statements — Topic 3: collateralised debt and riskier borrowers"
---

## t3-found

Q: The deck's model of financing under asymmetric information assumes (A1) the borrower and outside investors are risk-neutral and (A2) the risk-free rate is zero. What do these two assumptions buy together?
- They make every project's NPV positive, since with no discounting the expected return of any project exceeds its cost, so only the split of the NPV is studied.
- They make the borrower's type observable, since risk-neutral investors infer the success probability from the repayment that the borrower offers to pay.
- The discount rate for any future payoff is zero, since the risk premium and the riskless rate are both zero, so values are just plain expected payoffs.
- They rule out credit rationing, since competitive risk-neutral lenders always lend at the zero rate to anyone whose expected repayment covers the loan.
<!-- YW5zOjI= -->
> The deck: "(A1) + (A2) ⇒ discount rate for any future payoff is r = 0", since "r = risk premium + $r_f$ = 0". This lets every condition be written in expected payoffs: break-even is $mR_u = I$, efficiency is $pR \ge I$. It does not make NPVs positive (the bad type's may be negative), does not reveal types, and the model still produces market breakdown and rationing.
> Ref: Topic_3.pdf slide 4 (A1, A2; competitive capital markets); Tirole Ch. 6 §6.2 (p. 241); Amaro de Matos Ch. 3 §3.2

Q: In the deck's lemons credit model, the borrower is protected by limited liability, investors get $R_u \le R$ on success and nothing on failure. What does limited liability imply once types are private?
- Both types prefer a single pooling contract with any $R_u \le R$ to not being financed, since each keeps $R - R_u \ge 0$ on success, even a bad type with a negative-NPV project.
- Only the good type applies for any $R_u \le R$, since a bad type with a negative-NPV project would lose its own wealth when the project fails and so stays out of the market.
- Both types repay in full in every state, since limited liability obliges the borrower to cover any shortfall on failure, so lenders face no default risk on the pooled contract.
- Each type selects its own contract, since limited liability caps the bad type's repayment at $R_u^B = I/q$ and makes mimicking the good type's contract unprofitable.
<!-- YW5zOjA= -->
> Limited liability ("the borrower cannot pay the lender out of his/her own wealth") means a borrower's payoff is $R_f = R - R_u \ge 0$ on success and 0 on failure, never negative. So "both the good and the bad types prefer this contract and investing in the project to not being financed (even if the project has a negative NPV)". That is what produces pooling and, when $qR < I$, overinvestment.
> Ref: Topic_3.pdf slides 10 and 16 (contracts under limited liability; "both the good and the bad types prefer this contract"); Tirole Ch. 6 §6.2 (p. 241); Amaro de Matos Ch. 3 §3.2

Q: In the deck's lemons model, good types succeed with probability $p$ and bad types with $q < p$, lenders are competitive and the riskless rate is zero. What does the symmetric-information benchmark look like?
- Both types pay the same repayment $I/m$, with $m$ the average success probability, and every project with $mR \ge I$ is financed, so the outcome is efficient.
- Each type pays $R_u = I/p$, the repayment of the safest borrower, and the bad type is financed only if lenders can earn a profit on it, so its NPV goes to lenders.
- Each type pays a repayment that gives lenders the whole NPV, $R_u = R$, since lenders observe types and can extract all the surplus from each borrower.
- Each type pays $R_u = I/p$ or $I/q$ and gets its whole NPV, and only positive-NPV projects are financed, so the outcome maximises social surplus.
<!-- YW5zOjM= -->
> With observable types there are two credit markets: break-even gives $pR_u^G = I$ and, if $qR \ge I$, $qR_u^B = I$; each entrepreneur "receives the entire NPV", the good type repays less ($I/p < I/q$), and "the outcome under symmetric information is efficient (maximizes social surplus) as only value-creating, NPV > 0, projects are financed". This is the first-best benchmark against which breakdown, cross-subsidisation and overinvestment are measured. Competition, not lender power, sets $R_u$.
> Ref: Topic_3.pdf slides 11–14 (benchmark: symmetric information; efficiency); Tirole Ch. 6 §6.2 (p. 241); Amaro de Matos Ch. 3 §3.2

Q: Why, according to the deck, can the symmetric-information contracts — repayment $R_u^G = I/p$ for good types and $R_u^B = I/q$ for bad types — not survive when types are private?
- Good types would claim to be bad types to pay $R_u^B$, which is lower, and lenders would then fail to break even on the good types they finance.
- Bad types would claim to be good types to pay $R_u^G$, and since all borrowers then pay $R_u^G$, lenders would expect $mR_u^G - I < 0$ and lose money.
- Lenders would offer $R_u^G$ to everyone to win the good types, and since good types are the majority, the pooled contract would earn lenders a positive profit.
- Bad types would refuse to borrow at $R_u^B$, which exceeds their success payoff $R$, so only good types would apply and the market would serve them alone.
<!-- YW5zOjE= -->
> The deck: "The bad type entrepreneur would lie and pretend to be a good entrepreneur in order to repay $R_u^G$ instead of $R_u^B$. As all types choose the repayment $R_u^G$, the outside investors' expected profit would be negative": $mR_u^G - I < pR_u^G - I = 0$, with $m = \alpha p + (1-\alpha)q < p$. Hence a single equilibrium contract for both types. $R_u^G < R_u^B$, so the good type has no reason to mimic.
> Ref: Topic_3.pdf slides 15–16 (asymmetric information; one equilibrium contract); Tirole Ch. 6 §6.2 (p. 241)

Q: In the deck's lemons model with prior success probability $m = \alpha p + (1-\alpha)q$, suppose the bad type's project also has positive NPV, $qR \ge I$. Which statement about the equilibrium is correct?
- There is lending only if $\alpha$ exceeds a threshold $\alpha^*$; below it the market breaks down and the good type is rationed despite its positive-NPV project.
- There is lending at $R_u = I/m$ with cross-subsidisation from good to bad types, but the outcome is still efficient, since only positive-NPV projects are financed.
- There is lending at $R_u = I/m$ and overinvestment, since the bad type is financed at a repayment below the one it would pay under symmetric information.
- There is lending at $R_u = I/q$, since lenders price for the worst type to protect themselves, and the good type pays more than under symmetric information.
<!-- YW5zOjE= -->
> With $qR \ge I$, also $mR \ge I$ for any $\alpha$, so lending always occurs and competition gives $mR_u = I$. Since $q < m < p$, the good type pays more and the bad type less than under symmetric information (cross-subsidisation, dilution of the good type). But "when $mR \ge I$ and $qR \ge I$, there is cross-subsidization but the outcome is still efficient". Breakdown needs $qR < I$ and $\alpha < \alpha^*$; overinvestment needs $qR < I \le mR$.
> Ref: Topic_3.pdf slides 9 and 17–19 (market breakdown, cross-subsidisation, overinvestment) and 22–23 (example with $q = 0.7$); Tirole Ch. 6 §6.2 (p. 241); Amaro de Matos Ch. 3 §3.2

Q: In the costly-collateral model, a borrower can pledge an asset worth $C$ to her but only $\delta C$ to the lender, $0 < \delta < 1$. Why, according to the deck, does no borrower pledge collateral under symmetric information?
- Collateral is worth more to the lender than to the borrower, so pledging it transfers surplus to the lender, and competition among lenders cannot return that surplus.
- Collateral raises the repayment due on success, since the lender charges for the cost of seizing it, so the borrower's payoff on success falls by more than $\delta C$.
- Collateral is useful only to signal type, so with observable types lenders refuse it and price every loan as if the borrower had no assets to pledge at all.
- Competition passes collateral's value back through a lower $R_u$, but $(1-\delta)C$ is lost in default, so the payoff $pR - I - (1-p)(1-\delta)C$ peaks at $C = 0$.
<!-- YW5zOjM= -->
> Break-even with collateral is $pR_u + (1-p)\delta C = I$, and the good type's payoff becomes $pR - I - (1-p)(1-\delta)C$: the NPV minus the expected deadweight loss of collateral, which is lost "with probability $1-p$". "The best choice is to choose $C = 0$. Same argument for the bad type." Collateral is worth less, not more, to the lender, and it becomes useful only as a signal under asymmetric information.
> Ref: Topic_3.pdf slides 57–60 (costly collateral; symmetric information); Tirole Ch. 6 §6.3 (dissipative signals, p. 249) and appendix §6.7 (costly collateral, pp. 269–272)

Q: According to the deck, what must hold for an observable action such as pledging collateral to work as a separating signal of a good borrower's type?
- The cost of the signal must differ enough between types — collateral costs the bad type more, as it defaults more often — so the bad type will not mimic.
- The signal must be costless for both types, so that the good type can send it without losing surplus and lenders can read the type from the contract chosen.
- The signal must be verifiable by a court, so that lenders can sue a bad type who sends it falsely and recover the loss from the bad type's private wealth.
- The signal must raise the bad type's success probability to $p$, so that after sending it both types are equally safe and lenders can offer a single repayment.
<!-- YW5zOjA= -->
> The deck: "To be a successful 'separating' mechanism, the cost of the signaling device has to differ sufficiently among the types", and for collateral "the marginal cost of pledging collateral is higher for the bad type", who loses it with probability $1-q > 1-p$. In the separating equilibrium the no-mimicking condition binds, the bad type pledges $C_B = 0$, and lenders infer types from contract choices. A costless signal would be mimicked.
> Ref: Topic_3.pdf slides 56 and 60–65 (signalling; separating equilibrium; no-mimicking condition); Tirole Ch. 6 §6.3 (p. 249)

Q: Kawai et al. (2022), cited in the deck, study an online credit market where borrowers may signal default risk through their reserve interest rate. What do they estimate?
- Signalling fully restores the surplus lost to adverse selection, so markets with signalling reach the symmetric-information benchmark and supply curves are upward-sloping.
- Adverse selection destroys little surplus, under 5% of the total, since online lenders screen borrowers well, and signalling through reserve rates has no measurable effect.
- Adverse selection destroys up to 34% of total surplus, signalling restores up to 78% of that loss, and some of the markets show backward-bending supply curves.
- Adverse selection raises total surplus by sorting borrowers, signalling lowers it by up to 34%, and supply curves bend backward only in markets with signalling.
<!-- YW5zOjI= -->
> This is the empirical side of the deck's theory: the authors "build and estimate an equilibrium model in which a borrower may signal her default risk through the reserve interest rate" from loan and repayment data, and compare markets with and without signalling to the no-asymmetric-information benchmark: "adverse selection destroys as much as 34% of total surplus, up to 78% of which can be restored with signaling", with "backward-bending supply curves for some markets, consistent with the prediction made by Stiglitz and Weiss". The estimates rest on the structural model being correctly specified.
> Ref: Topic_3.pdf slide 69 (Kawai et al. 2022); Tirole Ch. 6 §6.3 (p. 249) and Ch. 3 §3.1 (credit rationing and adverse selection, p. 113)

## t3-deck

Q: The deck quotes Holmström (2015) on the pawn contract to support the pecking order. What point does the quotation make?
- Sufficiently over-collateralised debt avoids adverse selection cheaply: if both sides know the collateral suffices, finer private information about it is irrelevant.
- Pawn loans show that lenders must value collateral exactly as borrowers do, since any gap in valuations makes the loan unprofitable and the market for it breaks down.
- Collateral is valuable because the lender can sell it above the loan's value, which gives the lender a profit that compensates for adverse selection among borrowers.
- Over-collateralised debt works only when the borrower has no private information, since a borrower who knows more could always pledge collateral worth less than declared.
<!-- YW5zOjA= -->
> Holmström (2015), as quoted: "Trading in debt that is sufficiently over-collateralized is a cheap way to avoid adverse selection. When both parties know that there is enough collateral, more precise private information about the collateral becomes irrelevant." In the pawn contract "it did not matter that the pawnbroker's valuation of the watch was different from the borrower's". This is the intuition for issuing risk-free or over-collateralised debt first: it is information-insensitive.
> Ref: Topic_3.pdf slides 38–39 (pecking order; Holmström 2015); Tirole Ch. 6 §6.2 (p. 241)

Q: In the Stiglitz–Weiss example, low-risk and high-risk projects have the same mean, $p_L R_L = p_H R_H$, with $p_L > p_H$. Which statement matches the deck?
- The high-risk project has a higher mean than the low-risk one, so at any loan rate the high-risk borrower earns more and is the one that lenders prefer.
- The high-risk project is a mean-preserving spread of the low-risk one, and a higher loan rate hurts low-risk borrowers more, since they repay the loan more often.
- The two projects have the same variance, so a higher loan rate affects both types equally and the lender's expected return rises steadily with the rate.
- The high-risk project is a mean-preserving spread of the low-risk one, and a higher loan rate hurts high-risk borrowers more, since they default more often.
<!-- YW5zOjE= -->
> The deck defines risk by "mean-preserving spreads": a spread adds a zero-mean noise to each realisation, keeping the mean. Borrowers' payoffs are $\bar R - p_i(1+r)I$, so "the expected payoff is smaller for the low-risk type: they have to repay $(1+r)I$ with a higher probability", and "an increase in interest rates affects less high-risk borrowers". Raising the rate drives safe types out first, which is why the lender's return is not monotonic in $r$ and rationing can arise.
> Ref: Topic_3.pdf slides 47–53 (Stiglitz and Weiss 1981; two-type example); Tirole Ch. 3 §3.1 (p. 113)
