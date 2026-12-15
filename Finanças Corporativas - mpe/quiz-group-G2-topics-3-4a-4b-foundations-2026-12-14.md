---
quiz: "Group G2 (Topics 3, 4A, 4B) — Foundations quiz: adverse selection, moral hazard and credit rationing, overhang and risk shifting"
tags:
  found-t3: "Foundations — Topic 3: lemons credit market, pecking order and signalling evidence"
  hard-t3: "Hard — Topic 3: the cost of signalling by self-financing"
  found-t4a: "Foundations — Topic 4A: the fixed-investment moral-hazard model"
  hard-t4a: "Hard — Topic 4A: costly collateral under moral hazard"
  found-t4b: "Foundations — Topic 4B: debt overhang, renegotiation and evidence"
  hard-t4b: "Hard — Topic 4B: the risk-shifting threshold"
---

## found-t3

Q: A penniless entrepreneur needs $I$ for a project paying $R$ on success and 0 on failure; she privately knows whether she is a good type (success probability $p$) or a bad type ($q<p$), and lenders believe she is good with probability $\alpha$, so $m = \alpha p + (1-\alpha) q$. Lenders are competitive and risk-neutral, the riskless rate is zero, limited liability holds, and $mR \ge I$. Which condition pins down the single repayment $R_u$ that a successful borrower pays, and why?
- $pR_u = I$, since lenders compete for the good types, who are the profitable borrowers, and price the loan as if every applicant were one of them; bad types are served at that price as well.
- $qR_u = I$, since lenders must protect themselves against the worst borrower they might face, and pricing at the bad type's risk guarantees that they never lose money on any loan.
- $mR_u = I$, since both types apply at any $R_u \le R$ (each keeps $R - R_u \ge 0$ on success), so lenders break even on the pool of applicants given who actually borrows.
- $\alpha p R_u = I$, since lenders only expect to be repaid by good types, who are the only ones with positive-NPV projects, and treat the bad types' repayments as a pure loss.
<!-- YW5zOjI= -->
> Competitive lenders break even on the claim they actually hold, priced conditional on the equilibrium behaviour of borrowers: with limited liability every type prefers borrowing to not borrowing at any $R_u \le R$, so the pool is the prior pool and the success probability is $m$. Hence $R_u = I/m$, between the symmetric-information repayments $I/p$ and $I/q$: good types cross-subsidise bad ones. Pricing at $p$ would make lenders lose on bad types; pricing at $q$ is not an equilibrium with competition, since a rival could offer slightly less and still break even on the pool; D double-counts the failure of bad types.
> Ref: Topic 3 slides 4–19 (lemons model, cross-subsidisation, breakdown when $mR < I$); Tirole Ch. 6 §6.2 (p. 241); Amaro de Matos Ch. 3 §3.2

Q: A project pays $R_S$ on success and $R_F$ on failure, $0 < R_F < I$; good types succeed with probability $p$, bad types with $q<p$, and investors' prior success probability is $m$. Investors break even, $mR_u^S + (1-m)R_u^F = I$, with limited liability $0 \le R_u^F \le R_F$, and both types issue the same claim. Which statement of the pecking-order result is correct and complete?
- The good type's payoff is $NPV_G + (m-p)(R_u^S - R_u^F)$, so among claims satisfying break-even and limited liability she prefers the one that minimises $R_u^S - R_u^F$: $R_u^F = R_F$, which is debt.
- The good type's payoff is $NPV_G + (p-m)(R_u^S - R_u^F)$, so among claims satisfying break-even and limited liability she prefers the one that maximises $R_u^S - R_u^F$: $R_u^F = 0$, which is debt.
- The good type's payoff is $NPV_G + (m-p)(R_u^S - R_u^F)$, so among claims satisfying break-even and limited liability she prefers the one that maximises $R_u^F/R_u^S$: an equal share in both states, which is equity.
- The good type's payoff is $NPV_G - (1-p)(R_u^S - R_u^F)$, so among claims satisfying break-even and limited liability she prefers the one that minimises $R_u^S$: no failure payment at all, which is debt.
<!-- YW5zOjA= -->
> Adding and subtracting the break-even value $I$ gives the good type $NPV_G + [m R_u^S + (1-m)R_u^F] - [p R_u^S + (1-p)R_u^F] = NPV_G + (m-p)(R_u^S - R_u^F)$. With $m < p$ the second term is a discount (underpricing) proportional to the claim's sensitivity to the private information, $R_u^S - R_u^F$. Break-even fixes $R_u^F + m(R_u^S - R_u^F) = I$, so raising $R_u^F$ to its cap $R_F$ minimises the spread: pledge all the information-insensitive part (riskless debt up to $R_F$) first. Equity (C) maximises the bad type's subsidy; B and D get the sign or the term wrong.
> Ref: Topic 3 slides 38–46 (pecking order, Holmström 2015); Tirole Ch. 6 §6.2 (p. 241) and appendix §6.6 (debt bias with a continuum of incomes, pp. 269–272); Amaro de Matos Ch. 3 §3.2.3 (p. 85)

Q: Classic dividend-signalling models predict that a firm raising its dividend is revealing higher future cash flows. Michaely et al. (2021) split announcement returns into cash-flow news and discount-rate news with the Campbell (1991) decomposition. Which result do they report, and what does it imply for the signalling prediction?
- Dividend increases are followed by higher future cash-flow levels and by positive cash-flow news, which supports the signalling models' central prediction and shows that payout reveals profitability.
- Dividend changes come with discount-rate news but no cash-flow news, which implies that payout announcements move prices by changing investors' required returns rather than their cash-flow forecasts.
- Dividend changes predict changes in total stock-return volatility but not in cash flows, which implies that payout policy reveals risk only through the market's pricing of the stock, not through fundamentals.
- Changes in cash-flow levels do not follow dividend changes; instead dividend changes and repurchases signal changes in cash-flow volatility, with larger volatility changes matched by larger announcement returns.
<!-- YW5zOjM= -->
> The testable prediction of level-signalling models is that cash-flow levels rise after dividend increases; the data reject it. Decomposing returns isolates which news the announcement carries: cash-flow news drives the reaction, but it is news about volatility (dividend changes and repurchases move it in opposite directions), and neither discount-rate news, nor level news, nor total return volatility changes. The design's threat is that the decomposition relies on a return-forecasting model, so mis-specified discount-rate news would leak into the cash-flow component.
> Ref: Topic 3 slides 69–70 (Kawai et al. 2022; Michaely et al. 2021); Tirole Ch. 6 §6.3 (dissipative signals, payout, p. 249); Amaro de Matos Ch. 4 §4.2 (Miller–Rock)

## hard-t3

Q: In a self-financing signalling model, an entrepreneur with CARA risk aversion $\rho$ owns a project with return $\tilde r \sim N(\theta, \sigma^2)$, of type $\theta_2$ (good) or $\theta_1 < \theta_2$ (bad), and keeps a share $\alpha$ of it; investors are risk-neutral. In the least-cost separating equilibrium the bad type keeps $\alpha = 0$ and the good type keeps the share $\tilde\alpha$ that leaves the bad type indifferent, $\theta_1 = \theta_2(1-\tilde\alpha) + \tilde\alpha\theta_1 - \rho\tilde\alpha^2\sigma^2/2$. What is the good type's informational cost $\rho\tilde\alpha^2\sigma^2/2$, and how does it behave as $\rho\sigma^2$ grows?
- It equals $(\theta_2 - \theta_1)\tilde\alpha$; since $\tilde\alpha$ falls as $\rho\sigma^2$ grows, the cost vanishes when risk bearing is very costly, because little retention then suffices to separate.
- It equals $(\theta_2 - \theta_1)(1-\tilde\alpha)$; since $\tilde\alpha$ falls as $\rho\sigma^2$ grows, the cost rises toward $\theta_2 - \theta_1$, the full mispricing it would face when pooled.
- It equals $\rho\sigma^2/2$, the cost of bearing the whole project, since separation needs $\tilde\alpha = 1$ for any parameters; it therefore rises without bound in $\rho\sigma^2$.
- It equals $(\theta_2 - \theta_1)(1-\tilde\alpha)$; since $\tilde\alpha$ rises as $\rho\sigma^2$ grows, the cost falls toward zero, because a more risk-averse bad type is easier to deter from mimicking.
<!-- YW5zOjE= -->
> Rearranging the indifference condition, $\rho\tilde\alpha^2\sigma^2/2 = \theta_2(1-\tilde\alpha) + \tilde\alpha\theta_1 - \theta_1 = (\theta_2-\theta_1)(1-\tilde\alpha)$. With $k = 2(\theta_2-\theta_1)/(\rho\sigma^2)$, $\tilde\alpha^2 = k(1-\tilde\alpha)$ gives $\tilde\alpha = [-k + \sqrt{k^2+4k}]/2$, increasing in $k$, so $\tilde\alpha$ falls as $\rho\sigma^2$ grows, and the cost $(\theta_2-\theta_1)(1-\tilde\alpha)$ rises toward $\theta_2-\theta_1$. When risk bearing is cheap ($\rho\sigma^2 \to 0$) the good type retains almost all ($\tilde\alpha \to 1$) at almost no cost; the cost can never exceed the mispricing it avoids. D gets the direction of $\tilde\alpha$ wrong, A the factor, C the separating share.
> Ref: Topic 3 slides 71–82 (self-financing as a signal, Leland and Pyle 1977); Amaro de Matos Ch. 3 §3.2.2 (Props. 3.2.1–3.2.2, p. 84); Tirole Ch. 6 §6.3 (p. 249)

## found-t4a

Q: In the fixed-investment moral-hazard model, the entrepreneur with wealth $A < I$ chooses diligence (success probability $p_H$) or shirking ($p_L < p_H$, private benefit $B$), the project returns $R$ or 0, and investors are competitive with zero riskless rate. Besides $p_H R > I$, the model assumes $p_L R - I + B < 0$. What does this second assumption buy in the analysis?
- It guarantees that the financing threshold $\bar A$ is positive, so that some entrepreneurs with $A < I$ are rationed; without it every entrepreneur would obtain credit at the competitive rate.
- It makes diligence efficient, $(p_H - p_L)R > B$; without it the first-best contract would specify shirking, but the analysis of which contracts can be financed would be otherwise unchanged.
- It makes debt the optimal claim, since only with a negative shirking NPV does it pay to leave the entrepreneur with nothing on failure; without it equity would raise the same pledgeable income.
- It rules out financing shirking: any contract that induces it leaves the lender or the borrower worse off than not contracting, so only contracts meeting the incentive constraint matter.
<!-- YW5zOjM= -->
> With shirking, total value $p_L R + B - I < 0$ is split between lender and borrower as $[p_L R_u - (I-A)] + [p_L R_f + B - A]$, so at least one party loses relative to not signing: no contract that induces shirking is viable. That is why only contracts satisfying $\Delta p R_f \ge B$ are studied. It also implies diligence is efficient (B), but that is a consequence, not what the assumption is used for; a positive $\bar A$ is a separate assumption (A); debt optimality comes from the two-outcome version with $R_F > 0$ (C).
> Ref: Topic 4A slides 18–24 (assumptions A1–A3 and their implications); Tirole Ch. 3 §3.2 (p. 115); Amaro de Matos Ch. 3 §3.1.2 (p. 66)

Q: In the fixed-investment moral-hazard model (success probability $p_H$ if diligent, $p_L = p_H - \Delta p$ if shirking, private benefit $B$, return $R$ or 0, competitive lenders, zero riskless rate), the entrepreneur posts her wealth $A$ as collateral, which lenders seize on failure at no loss, and borrows the full $I$ against a repayment $R_u$ on success. Which pair of constraints describes financing?
- IC: $\Delta p\,(R - R_u) \ge B$; IR: $p_H R_u + (1-p_H)A \ge I$. The collateral raises the lender's payoff on failure but does nothing to the entrepreneur's incentives, which depend only on her share of success.
- IC: $\Delta p\,(R - R_u + A) \ge B$; IR: $p_H R_u + (1-p_H)A \ge I$. Losing $A$ on failure sharpens incentives exactly as an equity stake would, and the cutoff on $A$ is the same $\bar A$ as with a down payment.
- IC: $\Delta p\,(R - R_u + A) \ge B$; IR: $p_H R_u \ge I - A$. Collateral both sharpens incentives and lowers the loan, so the lender only needs to recover $I - A$ on success, and the cutoff on $A$ falls below $\bar A$.
- IC: $\Delta p\,(R - R_u) \ge B + (1-p_L)A$; IR: $p_H R_u + (1-p_H)A \ge I$. Shirking risks the collateral more often, so the incentive constraint is relaxed by the extra expected loss, and the cutoff on $A$ rises above $\bar A$.
<!-- YW5zOjE= -->
> The entrepreneur gets $R - R_u$ on success and $-A$ on failure, so diligence requires $p_H(R-R_u) - (1-p_H)A \ge p_L(R-R_u) - (1-p_L)A + B$, i.e. $\Delta p(R - R_u + A) \ge B$; the lender receives $R_u$ on success and $A$ on failure. With $R_u \le R + A - B/\Delta p$, the lender breaks even iff $p_H(R - B/\Delta p) + A \ge I$: the same threshold $\bar A = p_H B/\Delta p - (p_H R - I)$ as when $A$ is a down payment, as the slides note. A ignores what the borrower loses on failure; C counts $A$ twice; D mis-states the IC.
> Ref: Topic 4A slides 25–37 (IC, IR, pledgeable income, rationing) and 37 (collateral interpretation); Tirole Ch. 3 §3.2 (p. 115) and Ch. 4 §4.3 (p. 164)
> Similar: PS4 Ex. 1 (Holmström–Tirole: IC, pledgeable income, $\bar A$)

Q: De Mel et al. (2008) give randomly chosen Sri Lankan microenterprises cash or in-kind grants and estimate real returns to capital of about 4.6–5.3% a month, far above market interest rates, with returns rising in entrepreneurial ability and household wealth. What does the randomisation buy, and what does the result say about the moral-hazard model of credit rationing?
- The grant is a capital shock unrelated to owners' ability or prospects, so the effect on profits measures the marginal return to capital; returns far above the loan rate mean these firms cannot borrow up to that return, as rationing predicts.
- The grant is a capital shock that every firm receives, so the effect on profits measures the average return in the economy; returns above the loan rate mean that lenders are earning rents, which the model rules out by competition.
- The grant identifies the effect of wealth on effort, since richer owners work harder; high returns among wealthier owners mean that the private benefit $B$ is smaller for them, so the model's prediction is about $B$, not about rationing.
- The grant identifies the effect of risk aversion on investment, since firms with more capital take more risk; returns unrelated to risk aversion mean that the model's risk-neutrality assumption is rejected by the data.
<!-- YW5zOjA= -->
> Observational comparisons confound capital with ability: firms with more capital may be run by better owners. Random assignment breaks that link, so the treatment effect is the causal return to an extra unit of capital. An unconstrained firm would borrow until its marginal return equals the loan rate; a return several times the rate signals a binding credit constraint, consistent with rationing below a wealth threshold such as $\bar A$. The paper finds returns do not vary with risk aversion (contradicting D's claim about what is rejected) and the grants went to a random subset (B).
> Ref: Topic 4A slides 2–7 (credit rationing; De Mel et al. 2008) and 38–39 (investment–cash-flow sensitivity, Fazzari and Petersen 1988); Tirole Ch. 3 §3.2 (p. 115)

## hard-t4a

Q: A penniless entrepreneur ($A = 0$) in the fixed-investment moral-hazard model (success probability $p_H$ if diligent, $p_L = p_H - \Delta p$ if shirking, private benefit $B$, return $R$ or 0, competitive lenders, zero riskless rate, $p_H(R - B/\Delta p) < I$) can pledge an asset worth $C$ to her but only $\delta C$ to lenders, $0 < \delta \le 1$, seized on failure. What is the smallest $C$ that allows financing, and what does it cost in efficiency?
- $C_{\min} = \dfrac{I - p_H(R - B/\Delta p)}{\delta}$, with an expected deadweight loss $(1-\delta)C_{\min}$; as $\delta \to 1$ the cutoff tends to the wealth threshold $\bar A$, and the loss falls to zero.
- $C_{\min} = \dfrac{I - p_H(R - B/\Delta p)}{(1-p_H)\delta}$, with an expected deadweight loss $(1-p_H)(1-\delta)C_{\min}$; as $\delta \to 1$ the cutoff exceeds the wealth threshold $\bar A$ by a factor $1/(1-p_H)$.
- $C_{\min} = \dfrac{I - p_H(R - B/\Delta p)}{p_H + (1-p_H)\delta}$, with an expected deadweight loss $(1-p_H)(1-\delta)C_{\min}$; as $\delta \to 1$ the cutoff tends to the wealth threshold $\bar A$.
- $C_{\min} = \dfrac{I - p_H R}{p_H + (1-p_H)\delta}$, with an expected deadweight loss $(1-p_H)(1-\delta)C_{\min}$; as $\delta \to 1$ the cutoff tends to the wealth threshold $\bar A$, and the incentive term drops out.
<!-- YW5zOjI= -->
> The borrower loses $C$ on failure, so IC is $\Delta p(R - R_u + C) \ge B$, i.e. $R_u \le R + C - B/\Delta p$; the lender gets $R_u$ on success and $\delta C$ on failure, so financing needs $p_H(R + C - B/\Delta p) + (1-p_H)\delta C \ge I$, giving $C_{\min}$. Collateral helps twice: it is a stake that relaxes IC (worth $C$ to the borrower) and a payment to lenders (worth $\delta C$); with $\delta = 1$ the cutoff is exactly $\bar A$ at $A=0$. The cost is the expected destruction $(1-p_H)(1-\delta)C$, the same wedge that makes costly collateral a signal in the adverse-selection model. B and C drop one of the two channels; D drops the incentive term.
> Ref: Topic 4A slides 25–37 (collateral interpretation of $A$); Topic 3 slides 56–68 (costly collateral, $\delta C$); Tirole Ch. 4 §4.3 (The Costs and Benefits of Collateralization, p. 164)

## found-t4b

Q: A firm's assets in place will be worth $A_H$ or $A_L$ with probabilities $\pi_H$ and $\pi_L$, and it owes debt with face value $F$, $A_L < F < A_H$. Its shareholders can invest $i$ in a project that raises the assets by $\Delta$ in both states, with $A_L + \Delta \le F$, paid for with their own money; everyone is risk-neutral and the riskless rate is zero. When is a positive-NPV project ($\Delta > i$) rejected?
- When $i > \Delta$, since only then does the project destroy value; shareholders control investment and choose the projects that maximise the value of the firm's assets.
- When $\pi_H \Delta < i < \Delta$, since shareholders pay all of $i$ but capture the extra value only in the boom; in the slump it goes to the creditors, who are still not paid in full.
- When $\pi_L \Delta < i < \Delta$, since the creditors capture the extra value in the boom, where they are paid in full, and shareholders keep it only in the slump, where the firm defaults.
- When $\pi_H(A_H - F) < i < \Delta$, since shareholders compare the cost of the project with the value of their equity, which they would lose if the firm defaulted after investing.
<!-- YW5zOjE= -->
> Shareholders invest iff the gain in equity value covers the cost: $\pi_H[(A_H + \Delta - F) - (A_H - F)] + \pi_L[0 - 0] = \pi_H\Delta \ge i$, since in the slump the firm still defaults ($A_L + \Delta \le F$) and every real of the project goes to creditors. So a positive-NPV project with $\pi_H\Delta < i$ is rejected: debt acts as a tax on new investment at a rate equal to the default probability $\pi_L$. In the slides' example $\pi_H\Delta = 50 < 60 = i < 100 = \Delta$.
> Ref: Topic 4B slides 19–31 (debt overhang, Myers 1977); Tirole Ch. 3 §3.3 (Debt Overhang, p. 125); Amaro de Matos Ch. 3 §3.1.3 (p. 71)
> Similar: PS4 Ex. 3; PS5 Ex. 1

Q: A firm's assets will be worth $A_H$ or $A_L$ with probabilities $\pi_H$ and $\pi_L$, debt has face value $F$ with $A_L < F < A_H$, and a project costing $i$ raises the assets by $\Delta > i$ in both states but is rejected because $\pi_H \Delta < i$. Creditors offer to cut the face value to $F'$, with $F' \le A_L + \Delta$, conditional on the investment being made. Everyone is risk-neutral and the riskless rate is zero. Which face values make both parties weakly better off?
- $F' \in [A_L,\ A_L + \Delta]$: any face value the firm can repay in the slump after investing makes the debt safe, so creditors gain and shareholders keep the rest of the project's value.
- $F' \in [\pi_H F + \pi_L A_L - (\Delta - i),\ \pi_H F + \pi_L A_L]$: creditors give up part of the NPV in exchange for safe debt, and shareholders gain at least the NPV.
- $F' \in [\pi_H F + \pi_L A_L,\ F]$: creditors accept any cut that keeps the face value above the old market value of debt, and shareholders gain because the face value falls.
- $F' \in [\pi_H F + \pi_L A_L,\ \pi_H F + \pi_L A_L + (\Delta - i)]$: creditors need at least the old market value of debt, and the interval's width is the NPV the two sides share.
<!-- YW5zOjM= -->
> With $F' \le A_L + \Delta$ the new debt is safe and worth $F'$; creditors accept iff $F' \ge \pi_H F + \pi_L A_L$, the old market value of their claim. Shareholders' equity becomes $E[A] + \Delta - F'$ and they pay $i$; they accept iff $E[A] + \Delta - F' - i \ge \pi_H(A_H - F)$, i.e. $F' \le \pi_H F + \pi_L A_L + (\Delta - i)$. Bargaining power picks the point; the interval's width is exactly the NPV. In the slides' example $[250, 290] \ni 280$.
> Ref: Topic 4B slides 25–36 (conditional renegotiation, win-win); Tirole Ch. 3 §3.3 (p. 125); Amaro de Matos Ch. 3 §3.1.3 (p. 71)
> Similar: PS5 Ex. 1–2

Q: Melzer (2017) documents that homeowners with negative home equity spend less on home improvements and maintenance. A critic says underwater owners may simply be poorer or more cash-constrained, so the gap could reflect liquidity rather than debt overhang. Which pattern would speak most directly to the overhang reading?
- Underwater owners spend less on every kind of durable good, inside or outside the house, by an amount that grows with how far the mortgage exceeds the house value.
- Underwater owners spend less on home improvements only in states where foreclosure is quick, while in slow-foreclosure states they spend the same as owners with positive equity.
- Underwater owners cut spending on improvements that add to the house's value, which lenders capture in default, but not on goods that stay with the household, such as cars or furniture.
- Underwater owners spend less on improvements but more on paying down the mortgage principal, which shows that they are trying to rebuild their equity before investing in the house.
<!-- YW5zOjI= -->
> Overhang predicts a cut only in investments whose payoff accrues to the creditor in default (the house), not in assets the household keeps; a liquidity story predicts cuts everywhere. A pattern that separates the two (A cannot) addresses the objection. D runs the wrong way for overhang, since paying down principal transfers value to the lender; B is a different design whose prediction would need a separate argument. The general lesson of the slides: overhang is an ex post inefficiency for investments whose value wanes if not made, and identification needs a contrast across assets or a source of variation in equity unrelated to income.
> Ref: Topic 4B slides 19–24 (debt overhang in households: Melzer 2017; Dobbie and Song 2020; Di Maggio et al. 2020); Tirole Ch. 3 §3.3 (p. 125)

## hard-t4b

Q: A levered firm owes debt with face value $K$. After borrowing, its shareholders choose between a safe project paying $S$ for sure and a risky one paying $X_H$ with probability $\pi$ and 0 otherwise, with $\pi X_H < S$ and $X_H > S > K$; no contract can specify the choice, everyone is risk-neutral and the riskless rate is zero. For which face values do shareholders pick the value-maximising project?
- $K \le \dfrac{S - \pi X_H}{1-\pi}$: equity is a call on the assets, worth $S - K$ under the safe project and $\pi(X_H - K)$ under the risky one, and the gamble wins once $K$ is large enough.
- $K \le S - \pi X_H$: the shareholders compare the safe payoff with the risky one net of the debt, $S - K \ge \pi X_H$, and the gamble wins once the debt exceeds the safe project's surplus.
- $K \le \dfrac{S - \pi X_H}{\pi}$: equity is a call on the assets, worth $S - K$ under the safe project and $\pi(X_H - K)$ under the risky one, and the gamble wins once $K$ is large enough.
- $K \le \pi X_H$: shareholders gamble only when the debt exceeds the risky project's expected payoff, since below that level they lose more from the risky project's failure than they gain.
<!-- YW5zOjA= -->
> Shareholders prefer the safe project iff $S - K \ge \pi(X_H - K)$, i.e. $(1-\pi)K \le S - \pi X_H$, so $K \le \hat K = (S - \pi X_H)/(1-\pi)$; note $\hat K < S$ because $\pi X_H < S$. Above $\hat K$ the debt is a short put that transfers the risky project's downside to creditors, so shareholders gamble on a lower-value project (asset substitution). Lenders anticipate it: debt above $\hat K$ is priced on the risky project, which can shut down financing, while outside equity (a claim of the same shape as inside equity) leaves no conflict. C divides by the wrong probability; B forgets that the debt is paid only on success under the risky project; D has no basis in the payoffs.
> Ref: Topic 4B slides 2–18 (asset substitution, three-project example, mitigation); Topic 2A slides 86–96 (equity as a call, debt as bond minus put); Tirole Ch. 3 §3.3 (p. 125); Amaro de Matos Ch. 3 §3.1.3 (equity as a call, asset substitution, p. 71)
