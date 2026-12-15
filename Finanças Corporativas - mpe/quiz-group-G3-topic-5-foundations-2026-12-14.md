---
quiz: "Group G3 (Topic 5) — Foundations quiz: nonverifiable income, the threat of termination and sovereign debt"
tags:
  found-t5: "Foundations — Topic 5: termination contracts and the sovereign-debt equilibrium"
  hard-t5: "Hard — Topic 5: the sovereign borrowing limit"
---

## found-t5

Q: A small open economy with i.i.d. output $y$, concave utility and one-period non-contingent bonds cannot be forced to repay; $B'$ is the bond position chosen today ($B' < 0$ is debt), $D(B')$ the set of next-period outputs at which it defaults, $r$ the world rate, and foreign investors are competitive and risk-neutral. Which condition belongs to the definition of a recursive equilibrium?
- Bond prices satisfy $q(B') = 1/(1+r)$ for every $B'$, since competitive risk-neutral investors earn the world rate and any default risk is borne by the country through the output cost of default.
- Bond prices satisfy $q(B') = [1 - \Pr(y \in D(B'))]/(1+r)$ with $D(B')$ the default set of the current period, since investors observe current output and price the risk of the default decision being taken today.
- Bond prices satisfy $q(B') = [1 - \Pr(y' \in D(B'))]/(1+r)$, with $D(B')$ the set where defaulting beats repaying given the country's optimal choices, so investors break even given the country's own future decision.
- Bond prices satisfy $q(B') = [1 - \Pr(y' \in D(B'))]/(1+r)$ with $D(B')$ fixed in the bond contract at issue, since non-contingent bonds specify in advance the states in which the country is allowed to default.
<!-- YW5zOjI= -->
> The equilibrium has three parts: consumption satisfies the resource constraint; given $q$, the asset choice and the default set maximise the country's utility ($D(B') = \{y' : V^d(y') > V^c(B', y')\}$); and $q$ reflects that equilibrium default probability with zero expected profit, $q(B')(1+r)B' = B'[1 - \delta(B')]$. The canonical consistency requirement: investors price the claim conditional on the borrower's equilibrium decision next period, not on a contracted or current-period default set. A ignores default risk; D treats default as contractible, which is exactly what non-enforceability rules out.
> Ref: Topic 5 slides 13–22 (Eaton and Gersovitz 1981, Arellano 2008: setup, pricing, recursive equilibrium); Tirole Ch. 3 §3.8 (Nonverifiable Income, p. 141)

Q: An entrepreneur with wealth $A$ invests $I$; date-1 income $\tilde R_1 \in \{0, R_1\}$ (success probability $p$) is nonverifiable, and if not terminated the project yields $E(\tilde R_2)$ to her at date 2; on termination the lender gets $L$. The contract $\{D, \gamma_0, \gamma_1\}$ sets the repayment and the continuation probabilities after non-payment and payment. The model assumes (A1) $L < E(\tilde R_2)$ and (A2) $L < I - A$. What does each assumption buy?
- (A2) means liquidation alone cannot repay the lender, so $D > 0$ and the incentive constraint forces $\gamma_1 > \gamma_0$; (A1) makes liquidation inefficient, so the optimum never liquidates after payment ($\gamma_1 = 1$).
- (A2) means liquidation alone cannot repay the lender, so lending is impossible unless $A \ge I - L$; (A1) makes liquidation inefficient, so the optimum never liquidates after non-payment ($\gamma_0 = 1$).
- (A1) means liquidation alone cannot repay the lender, so $D > 0$ and the incentive constraint forces $\gamma_1 > \gamma_0$; (A2) makes liquidation inefficient, so the optimum never liquidates after payment ($\gamma_1 = 1$).
- (A2) means the lender's outside option is worth less than the loan, so the lender always prefers continuation; (A1) makes the borrower prefer liquidation, so she repays $D$ only when $\gamma_1 = \gamma_0$.
<!-- YW5zOjA= -->
> With (A2), the lender cannot break even on liquidation value alone, so some repayment $D > 0$ is needed, and repayment of nonverifiable income is only incentive-compatible if paying raises the continuation probability: $(\gamma_1 - \gamma_0)E(\tilde R_2) \ge D$. With (A1), liquidating after the borrower has paid wastes $E(\tilde R_2) - L$ and weakens incentives, so $\gamma_1 = 1$; liquidation happens only after non-payment, with probability $1 - \gamma_0$. B misplaces the role of (A1) (setting $\gamma_0 = 1$ would remove the threat) and C swaps the assumptions.
> Ref: Topic 5 slides 4–12 (threat of termination: contract, claims 1–3); Tirole Ch. 3 §3.8 (p. 141) and Ch. 7 §7.1 (termination threats, Bolton and Scharfstein, p. 283); Amaro de Matos Ch. 5 §5.2 (pp. 134–139)
> Similar: PS3 Ex. 3; PS5 Ex. 3

Q: The termination model predicts that the probability of liquidating a borrower after non-payment, $1 - \gamma_0 = (I-A)/[pE(\tilde R_2) + (1-p)L]$, falls with the borrower's net worth $A$ and with the lender's recovery value $L$. A researcher has loan-level data on small firms' net worth, collateral and whether the bank terminated the credit line after a missed payment. Which design best tests the net-worth prediction?
- Regress termination on net worth across all firms with OLS; a negative coefficient confirms the model, since the theory holds the project and recovery value fixed and OLS compares otherwise identical borrowers.
- Regress net worth on termination across firms with OLS; a positive coefficient confirms the model, since firms that avoid termination accumulate net worth, which reveals the causal effect predicted by the theory.
- Compare termination rates across banks with different recovery technologies, holding net worth fixed; a lower rate at banks with higher $L$ confirms the net-worth prediction directly, since $L$ and $A$ enter symmetrically.
- Use variation in net worth unrelated to project quality (e.g. a windfall to some owners) and compare termination after a missed payment; cross-sectional OLS would confound $A$ with $p$ and $E(\tilde R_2)$.
<!-- YW5zOjM= -->
> The prediction is a comparative static holding $p$, $E(\tilde R_2)$ and $L$ fixed. In the cross section, wealthier owners may run better projects (higher $p$ or $E(\tilde R_2)$), which also lowers liquidation, so OLS (A) mixes the two channels; an exogenous shift in $A$ isolates the net-worth effect. B reverses the causal direction; C tests the $L$ prediction, a different comparative static, and $A$ and $L$ do not enter symmetrically (L is weighted by $1-p$ in the denominator, $A$ enters the numerator).
> Ref: Topic 5 slides 9–12 (liquidation probability and its determinants); Topic 4A slides 2–7 and 38–39 (randomised grants as exogenous net worth, De Mel et al. 2008); Tirole Ch. 3 §3.8 (p. 141)

## hard-t5

Q: In the i.i.d. sovereign-debt model, let $b = -B' > 0$ be the face value of new debt and $y^*(b)$ the default threshold next period, increasing in $b$, so the bond sells for $q(b) = [1 - F(y^*(b))]/(1+r)$, with $F$ the cdf (density $f$) of output. Which condition characterises the debt level $b^*$ that maximises the resources raised today, $q(b)\,b$?
- $F(y^*(b^*)) = 1/2$: the country borrows until default is as likely as repayment, the point at which each extra unit of face value adds as much to expected repayment as it subtracts.
- $1 - F(y^*(b^*)) = b^* f(y^*(b^*))\,y^{*\prime}(b^*)$: the extra face value raises revenue by the repayment probability but lowers the price on every unit already issued.
- $1 - F(y^*(b^*)) = f(y^*(b^*))\,y^{*\prime}(b^*)$: the extra face value raises revenue by the repayment probability but lowers it by the marginal increase in the default probability.
- $1 - F(y^*(b^*)) = b^* f(y^*(b^*))$: the extra face value raises revenue by the repayment probability but lowers the price on every unit already issued, at the density of output.
<!-- YW5zOjE= -->
> Revenue is $b[1 - F(y^*(b))]/(1+r)$; its derivative is $[1 - F(y^*) - b f(y^*) y^{*\prime}(b)]/(1+r)$, so at $b^*$ the elasticity of the repayment probability with respect to $b$ equals one. Beyond $b^*$ (smaller $B'$) the country raises less while promising more, so it never chooses such debt: an endogenous borrowing limit, which is why a country hit by a bad shock cannot borrow as much as it would like. C drops the inframarginal units, D drops the chain rule through $y^*$, A holds only for special cases (e.g. uniform output with a linear threshold).
> Ref: Topic 5 slides 23–29 (Claims 1–4, threshold $y^*(B)$, $q(B') = [1 - F(y^*(B'))]/(1+r)$, the maximum increase in consumption $B^*$); Tirole Ch. 3 §3.8 (p. 141)
