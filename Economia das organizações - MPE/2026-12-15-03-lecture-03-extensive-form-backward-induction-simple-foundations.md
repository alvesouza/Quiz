---
quiz: "2026-12-15 · 03 · Lecture 3 — Mixed strategies and dynamic games: extensive form, backward induction, subgame perfection (simple foundations quiz, 10 questions: 8 foundations, 2 moral hazard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  moral-hazard: "Application: moral hazard in remote work (commitment and imperfect monitoring)"
---

## foundations

Q: The slides draw the simultaneous-move battle of the sexes as a game tree. How do they capture that the two players choose without seeing each other's choice?
- They add a move of Nature at the root that picks who moves first, so each player is unsure of the order of moves and cannot react to the other
- They draw two separate trees, one with Alex moving first and one with Chris moving first, and average the payoffs of the two trees at each outcome
- They give Chris a singleton information set after each of Alex's moves, but replace Chris's payoffs by their average over Alex's two choices
- Alex moves at the root and Chris's two decision nodes form one information set, so Chris does not know at which of them she is when she chooses
<!-- YW5zOjM= -->
> Foundation 1 (formal setup). An information set groups nodes that the mover cannot tell apart; the same actions must be available at all of them. Putting both of Chris's nodes in one set is what "simultaneous" means in a tree, and which player is drawn first does not matter. Singleton sets would let Chris observe Alex (the sequential game); Nature and averaged trees change the game rather than represent it.
> Ref: Lecture03.pdf, "Information sets" (PDF pp. 48–49, slides 22–23); Tadelis (2013) §7.1.2 (pp. 136–137)
> Similar: Simulados/quiz-lecture03-1-extensive-form

Q: Which condition is the slides' definition of a sequentially rational strategy $\sigma_i$ of player $i$, given the opponents' strategies $\sigma_{-i}$?
- Player $i$'s strategy is a best response to $\sigma_{-i}$ in the game as a whole, judged by the payoff it earns along the path that is actually played
- Player $i$ plays a best response to $\sigma_{-i}$ at each of her information sets, including the information sets that the profile never reaches
- Player $i$ plays a best response at each information set reached with positive probability, and may choose anything at sets that are never reached
- Player $i$'s strategy cannot be improved by changing her actions at all of her information sets at once, given what $\sigma_{-i}$ does at the others' sets
<!-- YW5zOjE= -->
> Foundation 2 (the solution condition). Sequential rationality asks for optimal play "whenever they are called to move", which includes unreached information sets: that is what rules out threats a player would not carry out. Optimality along the played path only (first and third options) is exactly Nash equilibrium, which tolerates non-credible plans off the path. The fourth option describes a best response in the whole game, again only Nash.
> Ref: Lecture03.pdf, "Sequential rationality" (PDF p. 60, slide 29); Tadelis (2013) §8.1 (p. 152)
> Similar: Simulados/quiz-lecture03-2-backward-induction-spe

Q: The slides drop Bertrand's unlimited-capacity assumption: demand is $Q(p)=100-p$, marginal cost is 5 and each firm can sell at most 60 units. Why is $(p_1,p_2)=(5,5)$ no longer an equilibrium?
- A firm that raises its price to 6 still sells to the residual demand the rival cannot serve, 94 − 60 = 34 units, and earns 34 instead of zero
- A firm that cuts its price below 5 sells its full capacity of 60 units and serves the whole market, so pricing at cost leaves a profitable deviation
- A firm that keeps its price at 5 must ration its customers, so both firms cannot sell at cost when total demand exceeds their joint capacity of 120
- A firm that raises its price to 6 loses all of its customers to the rival, but the rival cannot serve them, so both firms end up selling nothing
<!-- YW5zOjA= -->
> Foundation 3 (assumptions and what they buy). Unlimited capacity is what makes undercutting win the whole market and drive price to cost. With capacity 60, the cheaper firm cannot serve demand of 95 at price 5, so a firm that prices higher keeps the residual demand and a positive margin. The other cases also have profitable deviations, so no pure equilibrium exists (the Edgeworth paradox). Cutting below cost loses money; demand at price 5 is 95, below joint capacity, so there is no rationing of the market.
> Ref: Lecture03.pdf, "Bertrand with capacity constraints" and "No equilibrium in pure strategies" (PDF pp. 7, 14, slides 4, 6); Tadelis (2013) §5.2.4 (pp. 88–93)
> Similar: Lecture03.pdf, "Appendix: price competition with capacity constraints" (PDF pp. 81–90)

Q: What does the slides' assumption of perfect recall buy the analysis of an extensive-form game?
- It guarantees that every information set is a singleton, so that a game with perfect recall is automatically a game of perfect information
- It makes mixed strategies unnecessary, since a player who remembers everything can always find a pure strategy that does at least as well
- It makes mixed and behavioural strategies equivalent, as Kuhn showed, so players can be modelled as mixing at each information set they reach
- It ensures that every player knows the other players' past moves, so that the structure of the game becomes common knowledge among all of them
<!-- YW5zOjI= -->
> Foundation 3 (assumptions and what they buy). Perfect recall means no player forgets what she knew; under it, any outcome distribution generated by a mixed strategy (a plan drawn at random before play) can be generated by a behavioural strategy (independent mixing at each information set), and conversely. That licenses the behavioural-strategy profiles used in the definition of subgame-perfect equilibrium. Recall concerns a player's own past information, not observing others: the simultaneous battle of the sexes has perfect recall and a non-singleton information set.
> Ref: Lecture03.pdf, "Mixed and behavioral strategies" and "Perfect recall" (PDF pp. 56, 58, slides 27–28); Tadelis (2013) §7.2.2 (pp. 139–143)
> Similar: Simulados/quiz-lecture03-1-extensive-form (mixed versus behavioural strategies)

Q: Matching pennies has no pure-strategy Nash equilibrium, yet the slides state that every finite game of perfect information has a sequentially rational Nash equilibrium in pure strategies. Why is there no contradiction?
- The result needs every player to have a strictly dominant strategy, which matching pennies lacks, so the theorem simply does not apply to it
- The result covers only games with two terminal nodes per player, while matching pennies has four terminal nodes, one per pair of actions
- The result counts mixed strategies as pure ones in extensive-form games, so the mixed equilibrium of matching pennies satisfies the theorem
- Matching pennies is simultaneous: drawn as a tree, the second mover's nodes share one information set, so it is not a game of perfect information
<!-- YW5zOjM= -->
> Foundation 4 (how the result is stated, and its hypotheses). The proposition assumes a finite game with perfect information (every information set a singleton, no moves of Nature); backward induction then picks an optimal pure action at every node. Matching pennies fails the perfect-information hypothesis. If the pennies were played sequentially, the second mover would simply match or mismatch, and a pure equilibrium would exist. No dominance or terminal-node count is assumed.
> Ref: Lecture03.pdf, "Perfect vs. imperfect information" and "Backward induction" (PDF pp. 51, 63, slides 24, 30); Tadelis (2013) §7.1.2 (p. 136), §8.1 (pp. 152–153)
> Similar: Simulados/quiz-lecture03-1-extensive-form (Nature and perfect information)

Q: In the slides' Stackelberg example, firm 1 chooses $q_1$, firm 2 observes it and chooses $q_2$; inverse demand is $P=100-q_1-q_2$ and each unit costs 10. How does the subgame-perfect equilibrium compare with the Cournot equilibrium of 30 each?
- The leader produces 45 and the follower 22.5: the leader gains from committing first, and total output, 67.5, is above the Cournot total
- The leader produces 22.5 and the follower 45: moving first is a disadvantage, since the follower adapts its output to the leader's choice
- Both firms produce 30, as in Cournot: the follower's best response is the same function of the leader's output, so timing does not matter
- The leader produces 45 and the follower nothing: the leader deters the follower by producing the monopoly output, which keeps the price at 55
<!-- YW5zOjA= -->
> Foundation 2 and 4 (solving and stating the SPE). The follower's best response is $q_2=(90-q_1)/2$; anticipating it, the leader maximises $(45-q_1/2)q_1$ and picks 45, and the follower produces 22.5. The leader's observable commitment shifts output toward it; the price falls to 32.5. The follower does not stay out: against 45 its best response is 22.5 > 0.
> Ref: Lecture03.pdf, "Example 4: Stackelberg competition" (PDF p. 71, slide 37); Tadelis (2013) §8.3.2 (pp. 160–163)
> Similar: Simulados/quiz-lecture03-3-commitment-stackelberg

Q: In laboratory sequential battles of the sexes, a first mover picks an event and a second mover observes it before choosing. Which result supports backward induction over the Nash equilibrium in which the second mover threatens to go to her favourite event whatever happens, and what is the threat to the test?
- Second movers usually choose their own favourite event, whatever the first mover did; the threat is that the money at stake was too small to matter
- First movers usually choose their favourite event and second movers follow; the threat is that some second movers punish that choice at their own cost
- First movers usually choose the second mover's favourite event to avoid conflict; the threat is that some subjects did not understand the game tree
- Both movers usually choose at random between the two events; the threat is that the lab cannot observe the beliefs subjects hold about each other
<!-- YW5zOjE= -->
> Foundation 5 (empirics). Backward induction predicts that the second mover joins whatever event the first mover chose, so the first mover picks her favourite; the second mover's "always my event" plan is a non-credible threat. The test looks at second movers' choices after the first mover's choice, which is where the threat would have to be carried out. Payoffs in money are not utilities: a second mover who resents the first mover's choice may reject it at a cost, so departures can reflect social preferences rather than a failure of sequential rationality.
> Ref: Lecture03.pdf, "Sequential battle of the sexes" and "Example 2" (PDF pp. 40, 64, slides 19, 31); Tadelis (2013) §8.1–8.2 (pp. 152–159)
> Similar: Simulados/quiz-lecture03-1-extensive-form (the equilibrium (F, ff) of the sequential battle of the sexes)

Q: In the slides' appendix, two firms with capacity constraints and inelastic demand randomise their prices between a lower bound and 1, and the slides read this mixed equilibrium as "a model of price dispersion, as in sales and promotions". Which evidence fits it, and what is the threat?
- Identical stores charging the same price at all times; the threat is that prices are collected only on weekdays, when sales rarely happen
- Each store's price falling steadily over time toward cost; the threat is that cost data are hard to obtain for stores that sell many products
- Prices of one identical good that vary across stores and weeks with no fixed pattern; the threat is that sales follow inventory or demand shocks
- Prices that differ across stores but never change within a store; the threat is that the stores differ in quality, which explains the gaps
<!-- YW5zOjI= -->
> Foundation 5 (empirics). The prediction is dispersion without a fixed ranking: each firm draws its price from a distribution, so the same good sells at different prices across stores and over time, with every price in the support equally profitable. Stable price gaps between stores point to differentiation, not mixing. The identification threat is that sales are driven by observable shocks (stock clearance, demand peaks), which would also generate dispersion without strategic randomisation.
> Ref: Lecture03.pdf, "Appendix: a mixed-strategy equilibrium" (PDF p. 90, slide 49); Tadelis (2013) §6.1.2 (p. 104), §6.2 (pp. 107–113)
> Similar: Lecture03.pdf, appendix (PDF pp. 81–90)

## moral-hazard

P: A remote employee chooses to work (W) or shirk (S); the manager monitors (M) or not (N). The employee earns $w-g$ by working, $w$ by shirking unmonitored and 0 by shirking and being caught; the manager earns $v-w$ from a working employee, pays $h$ when monitoring and loses $w$ when shirking goes undetected. Parameters: $w=10$, $g=2$, $h=1$, $v=20$. When both choose simultaneously, the employee shirks with probability $h/w=0.1$, the manager monitors with probability $g/w=0.2$, and the manager expects 8.

Q: The official solution asks whether the firm could commit to a monitoring policy before the employee chooses. Suppose the firm announces, observably and credibly, a monitoring probability $\mu$ before the employee decides. What happens?
- The firm announces $\mu=g/w$, just enough to make working a best response, and the employee works; shirking disappears and the firm earns 9.8
- The firm announces $\mu=1$, since monitoring always is the only sure way to deter shirking, and the employee works; the firm earns 9, less than before
- The firm announces $\mu=h/w$, the shirking rate of the simultaneous game, and the employee keeps shirking with the same probability as before
- Nothing changes, since the employee already faced the monitoring rate $g/w$ in the simultaneous game and responds to it in the same way
<!-- YW5zOjA= -->
> Moral hazard: avoiding it by commitment (the Stackelberg logic of Lecture 3). The employee works iff $w-g\ge(1-\mu)w$, i.e. $\mu\ge g/w=0.2$; the firm picks the smallest such $\mu$ and earns $v-w-\mu h=9.8>8$. In the simultaneous game the manager must be indifferent, which forces some shirking; a committed manager does not need to be indifferent. Monitoring always costs the full $h$ and earns 9. Commitment must be observable and credible, as in the Brexit case of Lecture 4.
> Ref: Lecture03.pdf, "Mini case: work or shirk?" (PDF pp. 77–78, slides 41–42); Cases/Aula02_Monitoramento_Solucao_BB.pdf, item (e); Tadelis (2013) §8.3.2 (pp. 160–163)
> Similar: Simulados/quiz-lecture03-3-commitment-stackelberg (value of commitment)

Q: Among the assumptions to question in the Itaú case, the official solution notes that the software measures activity (clicks, open tabs), not output. What does this do to the model's incentives?
- Nothing, since in the model monitoring only needs to be costly, and the way the software detects shirking does not enter any payoff of the game
- Shirking disappears, since a worker who knows that her clicks are counted keeps her computer active and so always ends up exerting effort
- Monitoring becomes pointless, since a software that measures clicks can never detect shirking, so the firm should stop monitoring altogether
- The model assumed monitoring catches every shirker and no worker; with false alarms and faked activity, working pays less and shirking more
<!-- YW5zOjM= -->
> Moral hazard: imperfect monitoring. The game's payoffs build in a perfect signal: a monitored shirker loses $w$, a monitored worker keeps $w-g$. If honest workers are sometimes flagged and shirkers can fake activity, the expected penalty for shirking falls and the expected reward for working falls too, so a higher monitoring rate (or a higher wage) is needed for the same effort. A noisy signal still carries information, so it is not worthless; and activity is not effort.
> Ref: Lecture03.pdf, "Motivation: monitoring remote work" and "Mini case: questions" (PDF pp. 76, 78, slides 40, 42); Cases/Aula02_Monitoramento_Solucao_BB.pdf, item (e); Tadelis (2013) §6.2 (pp. 107–113)
> Similar: Simulados/quiz-lecture02-3-mixed-strategies (inspection games)
