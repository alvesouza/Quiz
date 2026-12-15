---
quiz: "2026-12-15 · 02 · Lecture 2 — Static games II: Nash equilibrium, Cournot and Bertrand, mixed strategies (simple foundations quiz, 10 questions: 8 foundations, 2 moral hazard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  moral-hazard: "Application: moral hazard in remote work (work or shirk)"
---

## foundations

Q: The slides note that "a profile of pure strategies is also a profile of mixed strategies" and ask why. What is the reason?
- Because a pure strategy is chosen after seeing the others' randomisation, so it is always a best response to some mixed profile of the opponents
- Because a mixed strategy is a long-run frequency of pure strategies, so any pure strategy played often enough becomes a mixed strategy as well
- Because a pure strategy is the mixed strategy that puts probability one on a single element of the strategy set, so the mixed set contains it
- Because mixed strategies only matter in games without pure equilibria, so in all other games the two notions describe the same set of profiles
<!-- YW5zOjI= -->
> Foundation 1 (formal setup). A mixed strategy is a probability distribution $\sigma_i\in\Delta S_i$; the degenerate distribution on $s_i$ is the pure strategy $s_i$. That is why Nash's theorem, stated for mixed strategies, also covers games with pure equilibria. Nobody observes the others' randomisation in a static game; frequencies are one interpretation of mixing, not its definition; and mixed strategies exist in every game, whether or not it has pure equilibria.
> Ref: Lecture02.pdf, "Mixed strategies" and "Interpretations and existence" (PDF pp. 92, 111, slides 42, 51); Tadelis (2013) §6.1.1 (p. 102), §6.4 (p. 117)
> Similar: Simulados/quiz-lecture02-3-mixed-strategies

Q: Which condition defines a Nash equilibrium $s^*$ of a normal-form game, as the slides state it?
- For every player $i$ and every $s_i\in S_i$, $u_i(s_i^*,s_{-i}^*)\ge u_i(s_i,s_{-i}^*)$: no player gains from a unilateral deviation
- For every group of players and every joint change of their strategies, no member gains: no coalition gains by deviating together
- For every player $i$, $s_i^*$ is a strictly dominant strategy, so it is a best response whatever the others do, not only to $s_{-i}^*$
- The profile $s^*$ is Pareto optimal: no other profile gives every player at least as much and at least one player strictly more
<!-- YW5zOjA= -->
> Foundation 2 (the equilibrium condition). Each strategy must be a best response to the others' equilibrium strategies; only one player deviates at a time. Coalition-proofness is a stronger, different concept; dominance asks for a best response to every $s_{-i}$, which is why dominant-strategy equilibria often fail to exist; and Nash equilibria need not be Pareto optimal (the prisoner's dilemma).
> Ref: Lecture02.pdf, "Nash equilibrium" (PDF p. 35, slide 14); Tadelis (2013) §5.1 (p. 80)
> Similar: Simulados/quiz-lecture02-1-nash-equilibrium

Q: The slides compare two games: driving on a side of the road (both get 1 at (L, L) or (R, R), 0 otherwise) and a prisoner's dilemma ((C, C) gives 2 each, (D, D) gives 0 each, a lone defector gets 3 and the cooperator −1). Which statement matches them?
- Both games have a unique Nash equilibrium, (L, L) in one and (C, C) in the other, since in each game the Pareto-best profile is self-enforcing
- In the road game IESDS selects (L, L) because it is listed first, while in the dilemma IESDS eliminates nothing, so (C, C) and (D, D) both survive
- The road game has no pure equilibrium because the players cannot coordinate, while the dilemma's unique equilibrium (C, C) is Pareto optimal
- The road game has two equilibria, (L, L) and (R, R), and IESDS removes nothing; the dilemma's unique equilibrium (D, D) is Pareto dominated by (C, C)
<!-- YW5zOjM= -->
> Foundation 2 (conditions and the Pareto benchmark). In the coordination game neither strategy is dominated, so IESDS is silent, and Nash equilibrium picks two self-fulfilling conventions. In the dilemma D strictly dominates C, so (D, D) is the unique equilibrium although (C, C) gives both more. Nash equilibrium is a stability condition, not an efficiency criterion; and listing order plays no role in any solution concept.
> Ref: Lecture02.pdf, "Examples: coordination and dilemmas" (PDF p. 43, slide 18); Tadelis (2013) §5.1.1 (pp. 81–83)
> Similar: Simulados/quiz-lecture02-1-nash-equilibrium (side-of-the-road game with general payoffs)

Q: The slides say the choice between Cournot and Bertrand "depends on what is harder to adjust". Which model do they recommend for cement, and why?
- Bertrand, because cement is a homogeneous good, and with a homogeneous good consumers buy only from the cheapest firm, which is the Bertrand assumption
- Cournot, because kiln capacity is harder to adjust than price, so the strategic choice is how much to produce, and the price then clears the market
- Bertrand, because cement plants can expand output at almost no cost, so each firm's strategic choice is its price, and output follows demand
- Cournot, because cement firms have their output set by law, and the Cournot model applies only to markets whose prices are set by the government
<!-- YW5zOjE= -->
> Foundation 3 (assumptions and what they buy). Cournot fits when quantity or capacity is the commitment (cars, cement, steel, commodities); Bertrand fits when price is the sticky choice or output can be expanded at almost no cost (software, digital goods). Homogeneity is assumed in both models, so it cannot decide between them; regulation plays no role in either. The assumption matters: with the same demand and cost, Bertrand predicts price at cost, Cournot a markup.
> Ref: Lecture02.pdf, "Cournot or Bertrand?" (PDF p. 89, slide 40); Tadelis (2013) §5.2.3–5.2.4 (pp. 87–93)
> Similar: Simulados/quiz-lecture02-2-cournot-bertrand

Q: In the slides' homogeneous-good Bertrand duopoly (simultaneous prices, common marginal cost $c$, the cheaper firm serves the market, equal prices split it), which statement matches the result they prove?
- $(c, c)$ is the unique Nash equilibrium, and in it each firm plays a strictly dominant strategy, since pricing at cost beats every other price
- There are many Nash equilibria, one for each common price between $c$ and the monopoly price, since equal prices split the market evenly
- $(c, c)$ is the unique Nash equilibrium, although pricing at $c$ is weakly dominated by any higher price at which demand is still positive
- No Nash equilibrium exists, since against any price above $c$ the rival wants to undercut by as little as possible and no smallest cut exists
<!-- YW5zOjI= -->
> Foundation 4 (how the result is stated). The slides prove existence ($c$ is a best response to $c$, since any $p_1\ge c$ earns zero) and uniqueness (unequal prices and equal prices above or below $c$ all leave a profitable deviation). Pricing at $c$ earns zero whatever the rival does, while a higher price earns zero or more, so it is weakly dominated: an equilibrium can involve weakly dominated strategies. The non-existence of a best response applies to $c<p_j\le p^m$, which rules out such profiles but not $(c,c)$.
> Ref: Lecture02.pdf, "Bertrand duopoly: Nash equilibrium" and "(c, c) is the unique equilibrium" (PDF pp. 77, 85, slides 36, 38); Tadelis (2013) §5.2.4 (pp. 88–93)
> Similar: Simulados/quiz-lecture02-2-cournot-bertrand (uniqueness of (c, c))

Q: In the battle of the sexes of the slides (Alex gets 2 and Chris 1 at (O, O), Alex 1 and Chris 2 at (F, F), both 0 otherwise), the mixed equilibrium has Alex playing O with probability 2/3 and Chris with probability 1/3. What do the slides conclude about it?
- Each player's probability is pinned down by the other player's payoffs, and each expects 2/3, less than in either pure equilibrium
- Each player's probability is pinned down by her own payoffs, and each expects 2/3, more than in the worse of the two pure equilibria
- Each player mixes one half on each event, since the game is symmetric, and each expects 1, the average over the two pure equilibria
- Each player mixes so as to make meeting as likely as possible, and each expects 3/2, between her payoffs in the two pure equilibria
<!-- YW5zOjA= -->
> Foundation 2 (the indifference condition) and 4. Alex mixes so that Chris is indifferent ($p = 2-2p$, so $p=2/3$), and Chris mixes so that Alex is indifferent ($2q=1-q$, so $q=1/3$): each probability comes from the opponent's payoffs. Miscoordination happens with probability $5/9$, so each player expects $2/3$, below the payoff of 1 or 2 she gets in either pure equilibrium: both pure equilibria Pareto dominate the mixed one.
> Ref: Lecture02.pdf, "Example 3: all Nash equilibria" (PDF p. 109, slide 50); Tadelis (2013) §6.2.3 (pp. 113–114)
> Similar: Simulados/quiz-lecture02-3-mixed-strategies (battle of the sexes with general payoffs)

Q: A researcher has many isolated towns, each with one, two, three or more sellers of a homogeneous good, and measures price–cost margins. Which pattern tells Cournot from Bertrand, and what is the main threat?
- Cournot predicts margins that fall to zero once a second firm enters, Bertrand margins that fall gradually; the threat is that costs differ across towns
- Both models predict the same margins once costs are controlled for, so data cannot tell them apart; the threat is that demand is not linear in all towns
- Cournot predicts margins that rise with the number of firms, since more firms produce more output; the threat is that big towns attract more firms
- Bertrand predicts margins near zero from two firms on, Cournot margins that shrink gradually as firms enter; the threat is that entry responds to margins
<!-- YW5zOjM= -->
> Foundation 5 (empirics). Bertrand: price equals cost as soon as $n=2$. Cournot: $q_i=2q^m/(n+1)$, so the price falls toward cost only as $n\to\infty$. The number of firms is not exogenous: firms enter where margins and demand are high, so the margin–$n$ relation mixes conduct with entry, and the design needs demand shifters (town size) and cost controls. Cournot margins fall, not rise, with $n$.
> Ref: Lecture02.pdf, "Cournot oligopoly with n firms" and "Cournot or Bertrand?" (PDF pp. 62, 89, slides 27, 40); Tadelis (2013) §5.2.3–5.2.4 (pp. 87–93); Bresnahan and Reiss (1991), JPE, for the design (literature, outside the readings)
> Similar: Simulados/quiz-lecture02-2-cournot-bertrand (Cournot with n firms)

Q: In the slides' remote-work game, an employee works (cost $g$, wage $w$) or shirks, and at the same time a manager monitors (cost $h$) or not; a shirker who is caught loses the wage. In the mixed equilibrium the shirking rate is $h/w$ and the monitoring rate $g/w$. A bank adopts cheaper monitoring software. Which prediction tests the model, and what is the threat?
- Monitoring should rise and shirking fall, since cheaper software makes the manager monitor more; the threat is that workers learn to fool the software
- Shirking should fall while monitoring stays put, since each mix is set by the other side's payoffs; the threat is that the software redefines shirking
- Shirking should stay put while monitoring rises, since the worker's payoffs did not change; the threat is that monitoring data are logged only after dismissals
- Neither should change, since in a mixed equilibrium both players are indifferent anyway; the threat is that the bank also changed wages at the same time
<!-- YW5zOjE= -->
> Foundation 5 (empirics) on a moral-hazard model. The manager stays indifferent only if there is less shirking to catch, so the shirking rate $h/w$ falls; the monitoring rate $g/w$ keeps the worker indifferent and her payoffs did not change. A before/after comparison of caught-shirking rates and monitoring frequency tests both halves. The threat is that the new software is also a different detection technology (it measures activity, not output), so the "same game with lower $h$" reading may fail.
> Ref: Lecture02.pdf, "Mini case: work or shirk?" (PDF pp. 116–117, slides 54–55); Cases/Aula02_Monitoramento_Solucao_BB.pdf, items (b)–(c); Tadelis (2013) §6.2 (pp. 107–113)
> Similar: Simulados/quiz-exam-review-final-2026-12-07 (inspection game with a fine)

## moral-hazard

P: A remote employee chooses to work (W) or shirk (S); at the same time the manager chooses to monitor (M) or not (N). The employee earns $w-g$ by working (wage $w$, effort cost $g$), $w$ by shirking unmonitored and 0 by shirking and being caught. The manager earns $v-w$ from a worker who works, pays $h$ when monitoring, and loses $w$ when shirking goes undetected. In the mixed equilibrium the employee shirks with probability $h/w$ and the manager monitors with probability $g/w$ (with $g<w$, $h<w$).

Q: The firm raises the wage from $w=10$ to $w=20$ (with $g=2$, $h=1$, $v=20$). What does the official solution conclude?
- Shirking falls and monitoring rises, since a better-paid worker has more to lose, so the manager can afford to watch her more often at the same cost
- Shirking and monitoring stay the same, since in a mixed equilibrium a wage change shifts both players' payoffs by the same amount in every cell
- Shirking and monitoring both fall, as in efficiency-wage logic, but the manager's expected payoff falls too, so the raise costs more than it saves
- Shirking rises and monitoring falls, since a higher wage makes the job less valuable to the firm, which then monitors less and tolerates more shirking
<!-- YW5zOjI= -->
> Moral hazard: avoiding it with pay. The shirking rate $h/w$ falls from 0.1 to 0.05 and the monitoring rate $g/w$ from 0.2 to 0.1: a higher wage makes the job worth more and so makes the threat of losing it bite (the efficiency-wage logic of Shapiro and Stiglitz). But the manager's expected payoff $v-w-hv/w$ falls from 8 to −1: here the wage is an expensive substitute for monitoring.
> Ref: Lecture02.pdf, "Mini case: questions" (PDF p. 117, slide 55), item (d); Cases/Aula02_Monitoramento_Solucao_BB.pdf, items (d)–(e); Tadelis (2013) §6.2 (pp. 107–113)
> Similar: Simulados/quiz-lecture06-3-reputation-wages (efficiency wages)

Q: Besides losing the wage, a shirker who is caught now pays an extra fine $P>0$. What happens in the mixed equilibrium, according to the official solution?
- Monitoring falls and shirking stays the same: the fine keeps the worker indifferent at a lower monitoring rate; shirking is set by the manager's payoffs
- Shirking falls and monitoring stays the same: the fine makes shirking less attractive to the worker, while monitoring is set by the manager's payoffs
- Shirking and monitoring both fall: the fine makes shirking less attractive, and with less shirking around the manager also monitors less often
- Shirking falls to zero and monitoring stays the same: with a large enough fine, shirking becomes a strictly dominated strategy for the worker
<!-- YW5zOjA= -->
> Moral hazard: the counter-intuitive inspection-game result. The worker's indifference becomes $w-g=(1-\mu)w-\mu P$, so $\mu=g/(w+P)$ falls; the shirking rate $h/w$ comes from the manager's indifference, which the fine does not touch. A harsher penalty saves on monitoring, not on shirking. Shirking is never dominated: if the manager never monitors, shirking pays $w>w-g$.
> Ref: Lecture02.pdf, "Mini case: questions" (PDF p. 117, slide 55), item (e); Cases/Aula02_Monitoramento_Solucao_BB.pdf, item (e); Tadelis (2013) §6.2 (pp. 107–113)
> Similar: Simulados/quiz-exam-review-final-2026-12-07 (inspection game with a fine)
