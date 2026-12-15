---
quiz: "2026-12-15 · 05 · Topic 4A — Moral hazard, pledgeable income and credit rationing (simple foundations)"
tags:
  t4a-found: "Foundations — Topic 4A: the hidden-action model, IC and IR, first-best and evidence"
  t4a-deck: "Deck statements — Topic 4A: debt versus equity under moral hazard"
---

## t4a-found

Q: In the deck's hidden-action (Holmström–Tirole) model, what do outside investors observe, and when is the action chosen?
- They observe the action but not the outcome, since the entrepreneur reports success or failure herself after the action is chosen at the signing date.
- They observe the outcome, success or failure, but not the action, which she chooses after the contract is signed and before returns are realised.
- They observe neither the action nor the outcome, so contracts can only specify a fixed payment that does not depend on how the project turns out.
- They observe both the action and the outcome, but courts cannot enforce payments conditioned on the action, which is chosen before the contract is signed.
<!-- YW5zOjE= -->
> The deck's timeline: the contract is signed and $I$ invested at $t = 0$; between $t = 0$ and $t = 1$ "the entrepreneur chooses an action, which outside investors cannot observe ('hidden action')"; at $t = 1$ the verifiable return is realised. "Only the entrepreneur knows about the action (private information) but all the parties know about the outcome." That is why contracts can condition on the outcome but "cannot specify" the action.
> Ref: Topic4_A.pdf slides 11–12 and 16–19 (moral hazard, timeline, contracts); Tirole Ch. 3 §3.2 (p. 115); Amaro de Matos Ch. 3 §3.1.2 (p. 66)

Q: The deck gives two interpretations of the private benefit $B$ the entrepreneur gets from the low action $a_L$. Which pair matches the deck, and what do the two share?
- A bonus paid by investors for low effort, or a fee for choosing a safe project; in both cases $B$ is a financial return shared with investors.
- A tax saving from shirking, or a capital gain on a riskier project; in both cases $B$ is paid in cash at $t = 1$ and can be pledged to investors.
- A cost of effort borne by investors, or a loss from a failed project; in both cases $B$ lowers the project's return and is shared pro rata.
- The disutility of effort saved by shirking, or the perks of a project she likes more; in both cases $B$ is non-pecuniary and accrues to her alone.
<!-- YW5zOjM= -->
> Effort interpretation: "B can be interpreted as the disutility of effort that is saved by shirking". Project-choice interpretation: a project with lower success probability that she likes more (easier, prestigious, perks, fun, room for fraud). Quoting Jensen and Meckling (1976), the deck stresses: "While financial returns can be shared with outside investors, non-pecuniary aspects (private benefits) accrue to the entrepreneur only" — the source of the conflict of interest.
> Ref: Topic4_A.pdf slides 14–15 (private benefits; Jensen and Meckling 1976) and 21 (conflict of interests); Tirole Ch. 3 §3.2 (p. 115) and Ch. 1 §1.1 (managerial moral hazard, p. 15)

Q: In the deck's model, the entrepreneur gets $R_f$ on success and 0 on failure; diligence raises success from $p_L$ to $p_H$ ($\Delta p = p_H - p_L$), shirking gives private benefit $B$. Which incentive constraint (IC) does the deck write, and what does it imply?
- $\Delta p R_f \ge B$, so $R_f \ge B/\Delta p$: she needs enough skin in the game, and investors can be promised at most $R - B/\Delta p$ on success.
- $p_H R_f \ge B$, so $R_f \ge B/p_H$: she needs enough skin in the game, and investors can be promised at most $R - B/p_H$ on success.
- $\Delta p R_u \ge B$, so $R_u \ge B/\Delta p$: investors need enough skin in the game, and she can be promised at most $R - B/\Delta p$ on success.
- $p_H R_f \ge p_L R_f$, so any $R_f > 0$ works: diligence pays whenever she gets something, and investors can be promised up to $R$ on success.
<!-- YW5zOjA= -->
> IC: $p_H R_f \ge p_L R_f + B$, i.e. $\Delta p R_f \ge B$. "The entrepreneur must receive a sufficiently large share of the returns (enough 'skin in the game') to forgo private benefits." Since $B/\Delta p$ is her minimum reward on success, "the maximum amount that outside investors can receive is $R - B/\Delta p$", the pledgeable income. Option D forgets $B$; B uses $p_H$ where the gain from diligence is $\Delta p R_f$.
> Ref: Topic4_A.pdf slides 25–26 (incentive constraint; pledgeable income); Tirole Ch. 3 §3.2 (p. 115); Amaro de Matos Ch. 3 §3.1.2 (p. 66)

Q: In the deck's model, the pledgeable income on success is $R - B/\Delta p$, where $R$ is the return, $B$ the private benefit and $\Delta p$ the effect of diligence on the success probability. How does it depend on the entrepreneur's wealth $A$, and what follows?
- It rises with $A$, since a richer entrepreneur borrows less, so investors can be promised more per unit lent and leverage loosens the constraint.
- It falls with $A$, since a richer entrepreneur has less need of the project's return, so she needs a larger reward on success to behave diligently.
- It does not depend on $A$, so it is the same at any leverage; since lenders must break even on $I - A$, rich entrepreneurs are easier to finance.
- It does not depend on $A$, so wealth plays no role in financing: every entrepreneur with a positive-NPV project gets credit at the same interest rate.
<!-- YW5zOjI= -->
> The deck: "the pledgeable income $R - B/\Delta p$ does not depend on A and as a consequence on the amount borrowed $I - A$". What changes with $A$ is what must be repaid: the participation constraint $p_H R_u \ge I - A$ binds harder for a poor entrepreneur. Financing requires $p_H(R - B/\Delta p) \ge I - A$, i.e. $A \ge \bar A$: "it will be easier to finance 'rich' individuals with a large A".
> Ref: Topic4_A.pdf slides 27–30 (pledgeable income; IR constraint; financing condition and $\bar A$); Tirole Ch. 3 §3.2 (p. 115)

Q: In the deck's model, a borrower with wealth $A \ge \bar A$ gets financed by competitive, risk-neutral lenders at a zero riskless rate. Which statement about the equilibrium loan matches the deck?
- Lenders break even, $R_u = (I-A)/p_H$; the interest rate $1/p_H - 1$ is the same for all financed borrowers, and she keeps the whole NPV.
- Lenders earn a rent, $R_u = (I-A)/p_L$; the interest rate $1/p_L - 1$ covers the risk of shirking, and she keeps the NPV net of that rent.
- Lenders break even, $R_u = (I-A)/p_H$; the interest rate falls as $A$ rises, since richer borrowers are less leveraged and so less risky.
- Lenders break even, $R_u = R - B/\Delta p$; the interest rate is set by the pledgeable income, and lenders capture the surplus above $I - A$.
<!-- YW5zOjA= -->
> Zero profits give $p_H R_u = I - A$; read as a loan of size $I - A$, the rate is $i = R_u/(I-A) - 1 = 1/p_H - 1$, independent of $A$. The entrepreneur's payoff is $p_H(R - R_u) - A = p_H R - I$: "he/she receives the entire NPV". Wealth decides whether she is financed, not the price; lenders do not price shirking because the contract is designed so it does not occur.
> Ref: Topic4_A.pdf slide 31 (equilibrium) and 33 ("The borrower is willing to pay the equilibrium interest rate of $1/p_H - 1$"); Tirole Ch. 3 §3.2 (p. 115)

Q: What is the first-best benchmark of the deck's moral-hazard model, and how does the equilibrium compare with it?
- With an observable action investors still need an incentive constraint, so the first best has the same threshold $\bar A$; the equilibrium is efficient.
- With an observable action the contract pays the entrepreneur only on failure, so the first best has more rationing than the equilibrium and lower total surplus.
- With an observable action the lender captures the NPV, so the first best differs from the equilibrium only in how surplus is split, with no change in who invests.
- With an observable action the contract simply specifies $a_H$, so every entrepreneur is financed and MM holds; the equilibrium, with rationing, is inefficient.
<!-- YW5zOjM= -->
> The deck: "With no asymmetric information about the action chosen, there is no need for an incentive constraint: $a_H$ can simply be specified in the contract. In the competitive equilibrium (first-best) all entrepreneurs obtain financing and exert $a_H$. In particular, there is no credit rationing." It adds that financing choices are then irrelevant (MM). Since $a_H$ is efficient, turning down entrepreneurs with $A < \bar A$ destroys surplus.
> Ref: Topic4_A.pdf slides 36 (efficiency of the equilibrium) and 50–52 (first-best, debt or equity implementation); Tirole Ch. 3 §3.2 (p. 115)

Q: The deck adopts Baltensperger's (1978) definition of credit rationing. Which case counts as credit rationing under it?
- A borrower is turned down because she lacks the collateral the loan contract requires, although she would accept any interest rate the lender quotes.
- A borrower is turned down although she is willing to pay all the price and non-price elements of the loan contract, such as the rate and collateral.
- A whole category of borrowers is excluded from credit because they lack future cash flows or collateral, a practice known as red-lining.
- A borrower obtains less credit than she asked for because the lender raised the interest rate until her demand fell to the amount supplied.
<!-- YW5zOjE= -->
> The deck: rationing "occurs when (...) some borrower's demand for credit is turned down, even if this borrower is willing to pay all the price and nonprice elements of the loan contract"; the price element is the rate, a non-price element is collateral. "A situation in which a borrower is turned down because he/she does not have enough collateral is not classified as credit rationing", nor is red-lining. A market that clears through price is not rationing either.
> Ref: Topic4_A.pdf slides 3–6 (credit rationing; Bester and Hellwig 1987; Baltensperger 1978); Tirole Ch. 3 §3.1 (p. 113)

Q: The deck links credit rationing to the empirical finding (Fazzari and Petersen 1988) that investment is sensitive to cash flow. What does the model predict, and what is the empirical challenge?
- A cash-flow increase raises investment one for one for every firm; the challenge is measuring cash flow net of accruals, since accounting profits overstate it.
- A cash-flow increase raises investment most for very large firms; the challenge is that large firms' investment is also driven by their stock prices.
- A small cash-flow rise lifts investment only for firms just below the financing threshold, not very small or large ones; the challenge is finding exogenous shocks.
- A cash-flow increase lowers investment for constrained firms, since they use it to repay debt; the challenge is that constrained firms are hard to identify in data.
<!-- YW5zOjI= -->
> The deck: "a small increase in cash flows increase investment for marginal firms, the ones with initial cash balances just below $\bar A$. No effect for 'very small' or 'very large' firms", and an extra unit of cash is worth more than one if it opens access to credit. The data show a sensitivity "larger for more 'constrained' firms", but the "empirical challenge" is "finding an exogenous increase in cash flows or cash balances (e.g. De Mel et al., 2008)": cash flow also signals investment opportunities.
> Ref: Topic4_A.pdf slides 38–39 (investment–cash-flow sensitivity; Fazzari and Petersen 1988); Tirole Ch. 3 §3.2 (p. 115) and Ch. 5 §5.5 (investment–cash-flow sensitivity, p. 220)

## t4a-deck

Q: In the deck's basic model the project returns $R$ on success and 0 on failure, and investors get $R_u = (I-A)/p_H$ on success. Why does the deck say this contract is equally a debt and an equity contract?
- Because investors are risk-neutral, so they value debt and equity at their expected payoffs, which are equal in any model with limited liability.
- Because the first-best holds in this model, and with an observable action MM makes debt and equity equivalent ways to raise $I - A$ from investors.
- Because with only two states, one of them a zero return, a face value $D = R_u$ and an equity share $\alpha = R_u/R$ pay the same in both states.
- Because the entrepreneur keeps the whole NPV under either claim, so investors are indifferent between holding a fixed claim and a share of the firm.
<!-- YW5zOjI= -->
> Debt with face value $D = R_u$ pays $R_u$ on success and 0 on failure; equity with share $\alpha = R_u/R$ pays $\alpha R = R_u$ and $\alpha \cdot 0 = 0$. "This multiplicity arises because we only have two states (assets can take two values only), and in one of them the project yields a zero return." With a positive failure return $R_F$ the two differ in the incentives they provide, which is why the deck moves to the $R_S, R_F$ model.
> Ref: Topic4_A.pdf slides 44–47 (direct financing: debt or equity?); Tirole Ch. 3 §3.5 (inside equity and outside debt, p. 130)

Q: With returns $R_S$ on success and $R_F > 0$ on failure, the deck shows that pledgeable income is maximised by leaving the entrepreneur nothing on failure. Which financial structures achieve this, according to the deck?
- Debt alone with face value $D > R_F$, or riskless debt with $D = R_F$ plus some equity; in any case the entrepreneur gets zero on failure.
- Equity alone with a share large enough that investors get $R_F$ on failure, since equity pays them in both states and so leaves her nothing.
- Debt alone with face value $D < R_F$, since riskless debt can never default and so leaves the entrepreneur the whole residual on failure.
- Convertible debt only, since it pays investors $R_F$ on failure and converts to equity on success, giving her a share of $R_S$ on success.
<!-- YW5zOjA= -->
> The deck: "Solution is not unique. The financial structure can involve debt only, with face value $D > R_F$, or a combination of riskless debt with face value $D = R_F$ and some equity. In any case, entrepreneurs must receive zero when the project fails." A reward on failure lowers the marginal benefit of $a_H$, so a larger success reward is needed and pledgeable income falls. Outside equity alone leaves her a share of $R_F$; debt with $D < R_F$ leaves her the rest of $R_F$.
> Ref: Topic4_A.pdf slides 53–57 and 63–64 (choice that maximises pledgeable income; debt vs equity); Tirole Ch. 3 §3.5 (p. 130)
