---
quiz: "Paper 5 · Hard quiz — Nunes (2016), leniency at CADE or at the CGU"
tags:
  notgame: "Quadro 1 and when a payoff matrix is a game"
  bayes: "The Bayesian game: Harsanyi transformation, types and BNE"
  critique: "What drives the conclusion: priors, assumptions, Becker"
  law: "CADE versus CGU leniency and the civil sphere"
---

## notgame

Q: Nunes's Quadro 1 lets firms A and B each choose "simple cartel" or "bid-rigging cartel", with penalty payoffs (A, B) of (4, 4), (4, 8), (8, 4) and (8, 8), and concludes that bid-rigging is better because its maximum criminal penalty is milder. What is the right assessment of this table as a game?
- It is a prisoner's dilemma: bid-rigging is dominant for each firm, yet both firms would prefer the simple-cartel outcome
- It is a coordination game with two pure equilibria, since a cartel requires both firms to pick the same type of cartel
- It is not a strategic game at all: each firm's payoff depends only on its own choice, so no interaction is modelled
- It is a game of chicken: each firm prefers bid-rigging unless the other picks it too, so the equilibria are asymmetric
<!-- YW5zOjI= -->
> Firm A gets 4 from the simple cartel and 8 from bid-rigging whatever B does, and symmetrically for B: each payoff is a function of the player's own action only. The matrix is two separate decision problems laid side by side, and mixed profiles such as (simple, bid-rigging) do not even describe a possible cartel.
> (8, 8) is the best outcome for both, so there is no dilemma. Matching is not rewarded: A's payoff is the same whether or not B matches. Chicken needs a firm's payoff from an action to fall when the other takes it too, which never happens here.
> Ref: Nunes (2016), pp. 144–145 (Quadro 1); review `revisao-artigos-leniencia.tex`, §5 (critique a); Tadelis (2013), Ch. 3 (pp. 43–58)

Q: Two players have strategy sets $S_A$ and $S_B$, and each payoff depends only on the player's own strategy: $u_A(s_A,s_B)=g_A(s_A)$ and $u_B(s_A,s_B)=g_B(s_B)$ for every profile. Which statement about best responses and Nash equilibria is correct?
- $BR_A(s_B)=\arg\max g_A$ for every $s_B$, so each maximiser is dominant and the Nash set is the product of two separate decision problems
- $BR_A(s_B)$ varies with $s_B$ through $g_B$, so the equilibrium must be found by intersecting the two best-response correspondences
- $BR_A(s_B)=\arg\max\,(g_A+g_B)$ for every $s_B$, so the Nash equilibrium coincides with the joint-payoff maximum of both players
- $BR_A(s_B)$ is empty unless $g_A=g_B$, so a Nash equilibrium exists only when the two players have identical payoff functions
<!-- YW5zOjA= -->
> Since $u_A$ does not depend on $s_B$, A's best reply is the same set, $\arg\max g_A$, against every $s_B$; any maximiser is a (weakly) dominant strategy, strictly if unique. The Nash set is $\arg\max g_A\times\arg\max g_B$: game theory adds nothing to two individual maximisations. This is Quadro 1, with $g(\text{bid-rigging})=8>g(\text{simple})=4$.
> $g_B$ does not enter A's payoff, so it cannot move A's best reply. Players maximise their own payoff, not the sum; here the two coincide only by accident. Best replies exist whenever each $g_i$ has a maximum, as on any finite set, whatever the relation between $g_A$ and $g_B$.
> Ref: Nunes (2016), p. 145; Lecture 1 slide 23; Tadelis (2013), Ch. 4 (pp. 59–69), Ch. 5 (pp. 79–100)

## bayes

Q: In Nunes's cartel game, a cartel "leader" chooses Expand or Don't expand while, simultaneously, a "potential leniency applicant" chooses Stay or Leave; only the leader knows whether its cost of expanding is high or low. How does the Harsanyi transformation that the paper uses recast this game?
- The applicant moves after observing the leader's cost, so the game becomes one of perfect information solved by backward induction
- Nature draws the leader's type with a commonly known prior, the leader's strategy maps each type to an action, the applicant's does not
- Each player draws a private type, so both strategies map types to actions and the prior over types is known only to the type drawn
- Nature moves last and draws the expansion cost after both choices, so the players simply compare expected payoffs over that draw
<!-- YW5zOjE= -->
> Incomplete information becomes complete but imperfect information: Nature moves first and picks the leader's type with a common prior (1/3 on high cost in the paper), the leader observes it, and the applicant does not. A leader strategy is a pair such as (Expand, Don't expand), one action per type; the applicant's payoffs are common knowledge, so its strategy is a single action.
> The applicant never observes the cost, so the game stays one of imperfect information. Only the leader has types, and the prior is common knowledge, not private. If Nature drew the cost after both moves, nobody would hold private information and the game would not be Bayesian in the paper's sense.
> Ref: Nunes (2016), pp. 151–153; Lecture06, Lecture07 (Bayesian games); Tadelis (2013), §12.1–12.2 (pp. 241–257)

Q: In Nunes's Bayesian game, the low-cost leader gets 2 from Expand and 1 from Don't expand if the applicant stays, 4 and 3 if it leaves; the high-cost leader gets −1 and 1 if the applicant stays, 0 and 3 if it leaves. The applicant gets −1 from staying if the leader expands, 1 if it does not, and 0 from leaving; the prior of the high-cost type is 1/3. Why is (Leave, (Expand, Don't expand)) the Bayesian Nash equilibrium?
- Because the applicant moves first and the leader then best-responds type by type to the applicant's observed choice of leaving
- Because leaving is a dominant strategy for the applicant, which earns 0 for sure and so never risks the loss of −1 from staying
- Because the leader mixes between its two actions, which leaves the applicant exactly indifferent between staying and leaving
- Because each type has a dominant action, which pins the leader's strategy, and staying then has a negative expected payoff
<!-- YW5zOjM= -->
> Expand is dominant for the low type (2 > 1 and 4 > 3) and Don't expand for the high type (1 > −1 and 3 > 0), so the leader plays (Expand, Don't expand) whatever it believes. Against that strategy staying pays the paper's $\tfrac23(-1)+\tfrac13(1)=-\tfrac13<0$, so the applicant leaves; the equilibrium is unique because the leader's play does not depend on the applicant.
> The moves are simultaneous, so nothing is observed. Leaving is not dominant: against Don't expand staying pays 1 > 0; "never risks a loss" is a maximin argument, not dominance. With a dominant action for each type the leader has no reason to mix.
> Ref: Nunes (2016), pp. 152–153 (Quadros 2–3); Lecture07 (Bayesian Nash equilibrium); Tadelis (2013), §12.2 (pp. 245–257)

Q: In Nunes's Bayesian game, the leader expands if its cost is low and does not expand if its cost is high, each a dominant action. The potential leniency applicant earns −1 from staying in the cartel if the leader expands, 1 if it does not, and 0 from leaving. Let $\mu$ be the commonly known prior probability of the high-cost type. When is staying a best reply for the applicant?
- When $\mu\ge 1/2$: staying pays $\mu-(1-\mu)=2\mu-1$, so the paper's prior $\mu=1/3$ is what makes leaving optimal
- When $\mu\le 1/2$: staying pays $(1-\mu)-\mu=1-2\mu$, since a low-cost leader keeps the cartel small and pays the applicant
- When $\mu\ge 1/3$: staying pays $\mu-1/3$, so at the paper's own prior the applicant is exactly indifferent between the two
- For no $\mu$ at all: staying pays at most $0$ in expectation, because the loss of $-1$ always outweighs the gain of $1$
<!-- YW5zOjA= -->
> The high-cost type does not expand (probability $\mu$, applicant gets 1) and the low-cost type expands (probability $1-\mu$, applicant gets −1), so staying pays $2\mu-1$ against 0 from leaving. The conclusion "leave" holds only because the assumed prior 1/3 is below 1/2; it comes from the prior, not from the law.
> Reversing which type expands gives $1-2\mu$; the paper's sentence on p. 153 swaps the probabilities in words, but its computation pairs them correctly. The prior is a parameter, not the threshold. Staying pays exactly 1 when $\mu=1$, so it is optimal for high enough $\mu$.
> Ref: Nunes (2016), p. 153; review, §5 (critiques b, f); Tadelis (2013), §12.2 (pp. 245–257)

Q: Generalise the applicant's payoffs in Nunes's Bayesian game: staying in the cartel pays $a>0$ if the leader does not expand and $-b<0$ if it expands, leaving pays $0$, and the leader expands exactly when its cost is low. With prior $\mu$ on the high-cost type, which condition makes staying optimal, and what does it say about the paper's result?
- $\mu\ge a/(a+b)$: staying needs the high-cost type to be likely enough, and with $a=b$ the cutoff is $1/2$
- $\mu\ge 1/2$ for every $a$ and $b$: only the prior matters, so the paper's conclusion is robust to its payoff numbers
- $\mu\ge b/(a+b)$: the cutoff moves with the payoffs as well as the prior, so the paper's $a=b=1$ and $\mu=1/3$ decide
- $\mu\ge b/a$: staying needs the gain-to-loss ratio to beat the odds, so with $a=b$ the applicant would never stay
<!-- YW5zOjI= -->
> Staying pays $\mu a-(1-\mu)b\ge 0\iff\mu(a+b)\ge b\iff\mu\ge b/(a+b)$. The paper's numbers $a=b=1$ give $1/2$, and its prior $1/3$ lies below; change either and the policy conclusion can flip, which is why a numerical example cannot carry it.
> $a/(a+b)$ swaps gain and loss: a bigger loss $b$ should raise the cutoff, not lower it (the two agree only when $a=b$). The cutoff depends on $a$ and $b$, so the result is not robust to the payoff numbers. $\mu\ge b/a$ is not the indifference condition; with $a=b$ it would require $\mu\ge 1$.
> Ref: Nunes (2016), pp. 152–153; review, §5 (critique b); Tadelis (2013), §12.2 (pp. 245–257)

## critique

Q: Nunes concludes that a member of a bid-rigging cartel should leave the cartel and sign a leniency agreement. Which criticism of how the Bayesian game supports that conclusion is accurate?
- The game is solved with the wrong concept: its sequential structure calls for perfect Bayesian equilibrium, which reverses the result
- The game assigns private information to the wrong player: the applicant, not the leader, knows the cost of expanding the cartel
- The game is correct but incomplete: adding the CGU as a third player would make staying in the cartel optimal for every prior
- The payoffs are arbitrary numbers, not built from fines, detection or damages, and leaving is equated with leniency by assumption
<!-- YW5zOjM= -->
> No payoff is derived from sanctions, detection or damages; the numbers look adapted from Bierman (2011, pp. 251–252), which the paper cites for the method, and the result hinges on the prior 1/3. Footnote 9 then simply declares that the purpose of leaving is to sign leniency, so the game has no fine, discount, detection or race between firms.
> The moves are simultaneous, so Bayesian Nash equilibrium is the right concept and no perfect Bayesian refinement applies. The leader holds the private information in the paper's setup, and that is not the weakness. The CGU never enters the game; the CADE–CGU comparison is a separate legal table.
> Ref: Nunes (2016), pp. 151–153 (footnote 9); review, §5 (critiques b–c); Tadelis (2013), §12.2 (pp. 245–257)

Q: Nunes summarises a firm's cartel decision as $R=G-(P\times E)$, with $G$ the gains, $P$ the losses from sanctions and $E$ the "effectiveness" of the law. Reading $E$ as the probability that the sanction is applied, which statement is correct?
- $R<0$ iff $G<P$: the probability $E$ only scales the result, so whether the cartel pays depends on the sanction's size alone
- $R<0$ iff $G<PE$: a risk-neutral firm abstains when the expected sanction exceeds the gain, yet $R$ never enters the games
- $R<0$ iff $G<P/E$: a less effective law must be offset by a proportionally larger sanction, and this drives the Bayesian payoffs
- $R<0$ iff $GE<P$: the gains are realised only if the law fails, and this is the payoff Nunes assigns to staying in the cartel
<!-- YW5zOjE= -->
> $R=G-PE<0\iff G<PE$: Becker's (1968) condition, where the crime pays only while the gain exceeds probability times sanction, for a risk-neutral firm. The formula is stated and then dropped: no payoff in Quadros 1–3 is computed from $G$, $P$ or $E$.
> Multiplying by $E\in(0,1]$ changes the sign comparison, so $E$ matters as much as $P$. $G<P/E$ and $GE<P$ are not rearrangements of $G<PE$. The Bayesian payoffs are bare numbers, not functions of $R$.
> Ref: Nunes (2016), pp. 150–151; review, §5 (critique c); guide, §1.8 (Becker 1968)

## law

Q: Nunes compares a leniency agreement with CADE (Law 12.529/11) and one with the CGU (Law 12.846/13 and Decree 8.420/15). Which description of the criminal and civil effects she reports is correct?
- Only CADE's agreement suspends the limitation period, bars indictment and, once fulfilled, ends criminal punishability; neither touches civil liability
- Both agreements extinguish criminal punishability once fulfilled, but only CADE's agreement also exempts the signatory from civil damages claims
- Only the CGU's agreement has criminal effects, since it is signed with the federal prosecutors, and neither agreement affects administrative sanctions
- Neither agreement has criminal effects, since cartel crimes fall on individuals, so the choice between the two rests on administrative discounts alone
<!-- YW5zOjA= -->
> Under art. 87 of Law 12.529/11 only CADE's leniency suspends the limitation period and bars indictment while it is performed, and extinguishes punishability when fulfilled; in the civil sphere neither agreement offers any benefit, and full reparation is owed. Both can extinguish or reduce the administrative sanction. Hence "leave and sign at CADE".
> The CGU agreement has no criminal effect, and neither agreement gives civil immunity. Prosecutor involvement in a CGU deal is one of the open questions the paper lists, not a settled effect. The individuals-only point is the reason Sabino et al. leave criminal law out of their model; Nunes's comparison rests precisely on the criminal effects.
> Ref: Nunes (2016), pp. 146–147, 154–158; Law 12.529/11, art. 87; review, §5 (Método e resultados)

Q: In a footnote Nunes writes that in the civil sphere "não há falar em jogo", because the other players' decisions do not affect each firm's civil liability. Why is that claim weak?
- Because civil liability in Brazil is purely individual and set by the damage each firm caused, so the claim is right but beside the point
- Because civil damages are paid by CADE out of the fines it collects, so the firms' choices affect the authority but not each other
- Because joint and several liability ties what each firm owes to the others' conduct, and Law 14.470/22 made it depend on who signs
- Because civil claims are barred once a leniency agreement is signed, so the choice to report removes any civil exposure by itself
<!-- YW5zOjI= -->
> Cartel members are jointly and severally liable, so what one firm ends up paying depends on the others. Since Law 14.470/22, a leniency or cease-and-desist signatory owes only the damage it caused, without doubling and without joint liability, while non-signatories owe double: each firm's civil exposure now depends directly on who reports. The claim was weak in 2016 and is outdated.
> Purely individual liability is what the footnote assumes, and it is false under joint liability. CADE does not pay damages to victims. Leniency does not bar civil claims, as Nunes herself stresses.
> Ref: Nunes (2016), p. 150 (footnote 7); Law 12.529/11, art. 47 §§ 1–3 (as amended by Law 14.470/22); review, §5 (critique e)
