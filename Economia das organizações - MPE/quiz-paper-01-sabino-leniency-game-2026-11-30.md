---
quiz: "Paper 1 · Hard quiz — Sabino, Lara & Sarto (2024), the CADE leniency game"
tags:
  model: "Players, payoffs and expected values in the CADE leniency game"
  spe: "Backward induction, Nash equilibria and subgame perfection"
  critique: "Accounting, calibration and modelling weaknesses"
  policy: "The Law 14.470/22 conclusion and what the paper is good for"
---

## model

Q: In Sabino, Lara and Sarto's leniency game, an Applicant firm that does not propose leniency (or is rejected) keeps the cartel profit $L$ and, if the cartel is detected with probability $p$, pays the administrative sanction $A$, the fine $M$, double civil damages $2RC$ and litigation cost $C$, so its payoff is $X=p(L-A-M-2RC-C)+(1-p)L$. Let $K=A+M+2RC+C$. Which rewriting of $X$ is exact?
- $X=(1-p)L-pK$: the profit is earned only in the undetected state, so the expected cost of conviction comes off $(1-p)L$
- $X=L-pK$: the profit $L$ is kept in both states, so detection only subtracts the expected cost of conviction $pK$
- $X=L-p(K-RC)$: the doubled damages count once in expectation, since one $RC$ is owed whether or not it is detected
- $X=p(L-K)$: the undetected branch adds nothing to the payoff, because the firm's normal profit is normalised to zero
<!-- YW5zOjE= -->
> $p(L-K)+(1-p)L=pL-pK+L-pL=L-pK$. The paper's formula keeps $L$ inside the detected branch, so the profit is earned in both states and detection only costs $pK$. This is exactly the payoff $S$ the group's extension uses for "nobody reports".
> $(1-p)L-pK$ drops the $pL$ that the detected branch contains. The damages $2RC$ are owed only on detection, so nothing is owed "whether or not". $p(L-K)$ drops the $(1-p)L$ term that the formula writes explicitly.
> Ref: Sabino et al. (2024), p. 347 (eq. X, Figure 1); Lecture03 (Nature folded into expected payoffs); Tadelis (2013), Ch. 7 (pp. 129–150)

Q: In Sabino, Lara and Sarto's leniency game, CADE's payoff without an agreement is $Y=p(A+M_i+M-I)+(1-p)(-L)$: with detection probability $p$ it collects the Applicant's sanction $A$ and fine $M$ plus the other four members' fines $M_i$, net of investigation cost $I$, and otherwise records the social loss $-L$. After an accepted agreement CADE gets $M_i$. When does CADE strictly prefer accepting a proposal to rejecting it?
- $M_i>A+M-I$: accepting is better whenever the other members' fines exceed the Applicant's own net sanction, whatever $p$ is
- $p(M_i+L)>(1-p)(A+M-I)$: the gain from accepting grows with $p$, since detection makes the other members' fines certain
- $(1-p)M_i>p(A+M-I)+(1-p)L$: accepting must beat the expected sanctions plus the social loss avoided when undetected
- $(1-p)(M_i+L)>p(A+M-I)$: accepting secures $M_i$ and avoids $-L$ in the undetected state, giving up only $p(A+M-I)$
<!-- YW5zOjM= -->
> $M_i-Y=M_i-pA-pM_i-pM+pI+(1-p)L=(1-p)(M_i+L)-p(A+M-I)$. Acceptance turns the undetected state, where CADE would get $-L$ and no fines, into a sure $M_i$; the only cost is the Applicant's own net sanction, which CADE forgoes with probability $p$. In the paper, $80>41.5$.
> Putting $(1-p)L$ on the right-hand side flips its sign: the avoided loss is a gain from accepting, not a cost. Dropping $p$ ignores that the no-deal fines arrive only on detection. Swapping $p$ and $1-p$ gets the comparative static backwards: acceptance is worth more when detection is unlikely.
> Ref: Sabino et al. (2024), pp. 347–348 (eq. Y), p. 350; Lecture03 (Nature folded into expected payoffs)

## spe

Q: In Sabino, Lara and Sarto's leniency game, the Applicant anticipates that CADE accepts any proposal and compares its accepted-agreement payoff with the no-agreement payoff $X=L-pK$, where $L$ is cartel profit, $p$ detection probability and $K=A+M+2RC+C$ the total cost of conviction. The accepted payoff is $-RC$ under current law (first game) and $0$ with immunity from civil damages (second game). For which $p$ does proposing pay in each game?
- $p\ge (L+RC)/K$ in the first game and $p\ge L/K$ in the second, so civil immunity lowers the threshold by $RC/K$
- $p\ge L/K$ in the first game and $p\ge (L-RC)/K$ in the second, so civil immunity lowers the threshold by $RC/K$
- $p\ge (L+2RC)/K$ in the first game and $p\ge 2RC/K$ in the second, as a non-signatory owes the damages twice
- $p\ge RC/K$ in the first game and for every $p$ in the second, as the firm then keeps $L$ under both options
<!-- YW5zOjA= -->
> First game: $-RC\ge L-pK\iff pK\ge L+RC$. Second game: $0\ge L-pK\iff p\ge L/K$. The paper never writes these thresholds; with its numbers they are about 0.61 and 0.30, and the assumed $p=0.5$ falls between them, which is the whole reason immunity flips the decision.
> The second option treats $-RC$ as $+RC$. The doubled damages are already inside $K$, so they do not enter the threshold a second time. The last option is what the thresholds become if the reporter also keeps $L$, which is the consistent accounting the paper does not use.
> Ref: Sabino et al. (2024), pp. 348–353; Lecture03 slide 35; Tadelis (2013), Ch. 8 (pp. 151–174)

Q: In the first game of Sabino, Lara and Sarto (current law), the Applicant chooses Propose or Not propose and CADE, seeing the choice, chooses Accept or Reject. Not proposing yields the expected payoffs $(X,Y)$ whatever CADE plans; a proposal yields $(-RC,M_i)$ if accepted and $(X,Y)$ if rejected, with $-RC<X$ and $M_i>Y$. Which statement about the equilibria is correct?
- (Not propose, Accept) is the unique Nash equilibrium, since Reject is weakly dominated and so cannot be part of any equilibrium
- (Not propose, Accept) and (Propose, Accept) are both Nash equilibria, since CADE accepts whenever a proposal reaches it
- (Not propose, Accept) and (Not propose, Reject) are both Nash, and only the first is subgame perfect, as Reject is not credible
- (Not propose, Reject) is the only subgame-perfect equilibrium, since CADE's action off the equilibrium path costs it nothing
<!-- YW5zOjI= -->
> Against Reject the Applicant gets $X$ either way, so Not propose is a best reply; against Not propose CADE gets $Y$ either way, so Reject is a best reply. Both profiles are Nash and lead to the same outcome, but only Accept is optimal at the proposal node. The paper reports a single equilibrium in this game because it looks only at the Applicant's action; an equilibrium is a profile, and CADE's off-path plan is part of it.
> A weakly dominated strategy can appear in a Nash equilibrium; only strict dominance rules that out. Against Accept, proposing gives $-RC<X$, so (Propose, Accept) is not Nash. Subgame perfection requires optimality at the proposal node, where Accept gives $M_i>Y$.
> Ref: Sabino et al. (2024), pp. 348–349, 353; Lecture04 slide 17; Tadelis (2013), Ch. 8 (pp. 151–174), Remark (p. 63)

Q: In the second game of Sabino, Lara and Sarto, civil immunity raises the Applicant's accepted-agreement payoff to 0, which exceeds its no-agreement payoff $X$; CADE gets $M_i$ from accepting and $Y<M_i$ from rejecting or from no proposal. The paper finds two Nash equilibria, (Propose, Accept) and (Not propose, Not accept), and calls the second "irrational". What is wrong with (Not propose, Not accept)?
- It is not a Nash equilibrium: against Not accept the Applicant gains by proposing, because a proposal guarantees it the payoff 0
- It rests on a threat to reject that CADE would not carry out at the proposal node, where accepting pays more than the no-deal value
- It requires CADE to play Not accept, which is strictly dominated for CADE, so a rational authority never includes it in a profile
- It is subgame perfect but Pareto dominated by (Propose, Accept), so the paper removes it by a Pareto criterion of selection
<!-- YW5zOjE= -->
> Off the path, Reject costs CADE nothing because no proposal arrives; but if one did arrive, CADE would get $M_i>Y$ by accepting. The threat is not credible, and backward induction, which the paper then applies, leaves only (Propose, Accept).
> Against Not accept a proposal is rejected and the Applicant gets $X$, the same as not proposing, so it has no profitable deviation and the profile is Nash. Not accept is only weakly dominated: it ties when nothing is proposed. The profile is not subgame perfect, and the paper eliminates it by backward induction, not by Pareto comparison.
> Ref: Sabino et al. (2024), pp. 351–353; Lecture04 slide 17; Tadelis (2013), Ch. 8 (pp. 151–174)

## critique

Q: Sabino, Lara and Sarto keep the cartel profit $L$ in both no-agreement branches, $X=L-pK$ with $K=A+M+2RC+C$ and $p$ the detection probability, but give the Applicant only $-RC$ after an accepted agreement under current law. Suppose $L$ is counted the same way in every branch, so the accepted payoff is $L-RC$, and recall that the paper sets $RC=L$. When does proposing pay under current law?
- For $p\ge (L+RC)/K$ as in the paper, because adding $L$ to both sides of the comparison leaves the threshold unchanged
- For $p\ge (2L+RC)/K$, so consistent accounting makes leniency harder and strengthens the paper's own conclusion
- For every $p\in[0,1]$, because the profit then offsets the damages and the leniency payoff $L-RC$ is zero or more
- For $p\ge RC/K$, which equals the paper's own civil-immunity threshold $L/K$ because the paper sets $RC=L$
<!-- YW5zOjM= -->
> $L-RC\ge L-pK\iff p\ge RC/K$, and $RC=L$ makes this $L/K$, the threshold of the paper's second game. Since the assumed $p=0.5$ lies above $L/K$, the firm already proposes under current law: the headline result flips. The alternative reading, that the reporter forfeits the year's profit, would have to be stated and justified, and the paper does neither.
> $X$ already contains $L$, so the change adds $L$ to the leniency side only. The sign of $L$ in the second option is reversed. A leniency payoff of 0 does not beat $X$ for all $p$: $X=L-pK>0$ when $p<L/K$.
> Ref: Sabino et al. (2024), pp. 347–349; review `revisao-artigos-leniencia.tex`, §1 (critique b); `.agent/notes/short-paper-articles.md`

Q: Which list of internal inconsistencies in the text of Sabino, Lara and Sarto (2024) is accurate?
- A is described as a quarter of gross revenue but set to 5 on a revenue of 100, and CADE's no-deal payoff appears as 40.5 where Y gives 41.5
- L is described as 20% of gross revenue but set to 25 on a revenue of 100, and CADE's accepted payoff appears as 80 where four fines give 100
- p is described as estimated from CADE case data but set to 0.5, and the fine M is set below the profit L, contrary to article 37, I
- RC is described as doubled after leniency but set equal to L, and the Applicant's no-deal payoff appears as −13 where X gives −23
<!-- YW5zOjA= -->
> A quarter of revenue 100 would be 25, yet the computation uses $A=5$; and in the second game CADE's no-deal payoff is printed as 40.5 although the same $Y$ formula gave 41.5. The review also notes "RC = M" written where RC = L is meant, and a cost of confessing attributed to Leslie that Leslie does not list.
> $L=20$ is 20% of 100 and $M_i=4L=80$ is consistent. The authors say explicitly that $p=0.5$ has no empirical basis, and $M=20=L$ satisfies $M\ge L$. Damages are doubled only without an agreement, and $X=0.5(-46)+0.5(20)=-13$ is computed correctly.
> Ref: Sabino et al. (2024), p. 345 (A), p. 346 (p, RC), pp. 347–350 (X, Y, 40.5); review, §1 (critique c)

Q: Which criticism identifies the main modelling gap of Sabino, Lara and Sarto's leniency game relative to the economics literature on leniency?
- The game should be solved in mixed strategies, because CADE is indifferent between accepting and rejecting at every node
- The game should give CADE private information about detection, because the authority knows its own investigative technology
- Only the Applicant decides: the other four members never move, so there is no race to report, and detection is exogenous
- Only CADE is strategic: the Applicant's choice is fixed by the leniency rules, so the game leaves the cartel member no decision
<!-- YW5zOjI= -->
> The race to report (Motta–Polo, Spagnolo, Harrington) is the core of leniency, and it needs at least two members who can report. Here the four other members are passive, $p$ is a fixed number, and cartel formation is not modelled although the conclusion speaks of deterrence. CADE's payoff also adds collected fines to a social loss, which are different magnitudes.
> CADE is indifferent only where no proposal arrives; at the proposal node it strictly prefers to accept, so no mixing is needed. Private information about detection is not what the leniency literature finds missing. The Applicant does choose, and CADE's move is the trivial one.
> Ref: Sabino et al. (2024), pp. 344–346; review, §1 (critiques d–e); Lecture03; Tadelis (2013), Ch. 7 (pp. 129–150)

## policy

Q: Law 14.470/22 gives victims of a cartel double damages against non-signatories, while signatories of leniency or cease-and-desist agreements pay single damages without joint liability. What do Sabino, Lara and Sarto conclude about this law?
- That it already grants leniency signatories full civil immunity, so the second game describes Brazilian law after 2022
- That encouraging damage claims without immunity for applicants may weaken reporting, so civil immunity is suggested
- That double damages make leniency dominant at any detection probability, so the law strengthens the program by itself
- That damage claims are irrelevant to leniency, since the game shows CADE accepts whatever the Applicant's liability is
<!-- YW5zOjE= -->
> The conclusion reads the two games as showing that "encouraging damage claims without providing immunity to recipients is not the optimal approach", since it may reduce reporting, and cites immunity as the widely discussed remedy. The result is fragile: it holds only because $p=0.5$ lies between the two thresholds and because $L$ is dropped from the leniency branch.
> The law limits signatories to single, non-joint damages; it does not grant immunity, which is why the second game is hypothetical. The paper's first game shows that the applicant does not propose at $p=0.5$, not that leniency is dominant. CADE's acceptance is the trivial move; the Applicant's liability is exactly what drives the result.
> Ref: Sabino et al. (2024), pp. 335–336, 353–354; review, §1 (Resultados)

Q: For a group that wants to extend Sabino, Lara and Sarto (2024) in a game-theory short paper, which assessment of what the paper offers is most accurate?
- The only model in the set built for CADE with variables taken from Law 12.529/11; its one firm, fixed p and missing statics open the extension
- A calibrated empirical model of Brazilian cartels, whose estimated detection probability can be reused directly in a new reporting game
- A repeated-game model of collusion with leniency, whose critical discount factor can be extended to include damages under Law 14.470/22
- A complete treatment of the race to report among cartel members, whose only gap is the absence of the cease-and-desist discount
<!-- YW5zOjA= -->
> It is the only model in the set written for CADE, with each variable tied to an article of the law, and its weaknesses (a single decision-maker, a fixed $p$, no comparative statics, the $L$ accounting) are exactly the entry point for a two-reporter game. The extension should present the threshold in $p$ as its own generalisation and state which accounting of $L$ it adopts.
> The paper has no estimation: $p=0.5$ is an assumption without empirical basis. It is a two-stage sequential game, not a repeated game, so there is no discount factor. And it has no race at all: only one cartel member decides.
> Ref: Sabino et al. (2024), pp. 344–346, 354; review, §1 (Uso no trabalho); `.agent/notes/short-paper-articles.md`
