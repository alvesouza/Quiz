---
quiz: "2026-12-15 · 05 · Lecture 5 — Repeated games I: unraveling, carrots and sticks, grim trigger and tit-for-tat (simple foundations quiz, 10 questions: 8 foundations, 2 moral hazard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  moral-hazard: "Application: moral hazard in a repeated employment relationship"
---

## foundations

Q: For the finitely repeated prisoner's dilemma, the slides say a strategy states what the player does "after every possible history, including histories that will never happen in equilibrium". Why must it?
- Because players do not know which history will happen, so they must randomise over all of them to keep the opponent from predicting play
- Because subgame perfection checks play in every subgame, and each history starts one: plans after unreached histories are what threats are made of
- Because the payoff of the repeated game is a sum over all histories, so an action left out at any history would leave the payoff undefined
- Because the number of histories is finite, so listing an action for each is costless, while leaving some out would add nothing to the analysis
<!-- YW5zOjE= -->
> Foundation 1 (formal setup). A strategy maps every history in $H^t$, for every $t$, into an action. The punishment that keeps players cooperating is a plan for histories that do not occur when everyone cooperates; without it, credibility could not be checked. The payoff depends only on the realised path, not on every history; strategies are pure here; and in infinitely repeated games the set of histories is infinite.
> Ref: Lecture05.pdf, "Finitely repeated prisoner's dilemma" (PDF p. 9, slide 6); Tadelis (2013) §9.3 (pp. 178–180), §10.1 (pp. 190–192)
> Similar: Simulados/quiz-group-G2-lectures-4-6-foundations-2026-12-14 (strategies in alternating offers)

Q: In the infinitely repeated game the slides define player $i$'s payoff as $U_i(s)=(1-\delta)\sum_{t\ge1}\delta^{t-1}u_i(a^t(s))$. What does the factor $(1-\delta)$ do?
- It turns the repeated-game payoff into the sum of the stage payoffs, so that a longer relationship always gives a player a larger total
- It makes future payoffs count as much as present ones, so that the players' patience no longer affects which strategies are equilibria
- It ensures that the game ends with probability $1-\delta$ in each period, which is what keeps the infinite sum of payoffs finite
- It puts repeated-game payoffs on the scale of stage payoffs: a player getting $k$ in every period has a repeated-game payoff of $k$
<!-- YW5zOjM= -->
> Foundation 1 (formal setup). $(1-\delta)(k+\delta k+\delta^2k+\dots)=(1-\delta)\,k/(1-\delta)=k$: the average discounted payoff can be compared directly with stage payoffs, which is how the folk theorem's "payoffs above the stage Nash payoff" are drawn. The factor multiplies every term, so it changes no incentive; the sum is finite because $\delta<1$, not because of the factor; and it is a normalisation, not a probability of ending.
> Ref: Lecture05.pdf, "Payoffs in infinitely repeated games" (PDF p. 49, slide 21); Tadelis (2013) §10.2.1 (pp. 193–195)
> Similar: Simulados/quiz-lecture05-2-grim-trigger (average payoffs of streams)

Q: The slides interpret discounting as uncertainty: each period the game continues with probability $\delta$, and "what matters is not that the game lasts forever, but that no one knows which period is the last one". What does this interpretation buy?
- It lets the model fit relationships that end for exogenous reasons: with no known last period, there is no endgame from which cooperation unravels
- It lets the model fit only relationships that truly last forever, since any known chance of ending brings back the unraveling of finite games
- It removes the need for subgame perfection, since without a last period no player can make a threat that would not be carried out later
- It makes the players myopic, since a relationship that may end at any time gives no weight to the future in each period's decision
<!-- YW5zOjA= -->
> Foundation 3 (assumptions and what they buy). Unraveling starts from a commonly known last period. With a constant continuation probability, every period looks like the first, so the shadow of the future never disappears. A random end is not a known end; subgame perfection is still the solution concept; and players are myopic only if $\delta$ is close to 0.
> Ref: Lecture05.pdf, "Interpreting discounting" and "Infinitely repeated games" (PDF pp. 41, 54, slides 18, 22); Tadelis (2013) §10.2 (pp. 192–196)
> Similar: Simulados/quiz-lecture05-2-grim-trigger (continuation probability and discounting)

Q: In the slides' prisoner's dilemma ((M, m) pays 4 each, (F, f) 1 each, a lone defector 5 and the cooperator −1), grim trigger is checked with the one-stage deviation principle. Why does the check in the punishment state hold for every $\delta$?
- Because in the punishment state both players already earn the lowest payoff of the game, so no deviation can make them any worse off
- Because grim trigger forbids deviations after a defection, so the punishment state contains no history at which a player can deviate
- Because mutual defection is a stage Nash equilibrium: a one-period deviation lowers today's payoff and leaves the future unchanged
- Because the punishment lasts forever, so any deviation in it is punished again, and patient players never want to deviate a second time
<!-- YW5zOjI= -->
> Foundation 2 (the equilibrium conditions). In the absorbing defect state, cooperating once gives $(1-\delta)(-1)+\delta\cdot1<1$: the punishment is credible because it is itself a stage Nash equilibrium. The binding condition is on the cooperative path, $4\ge(1-\delta)5+\delta\cdot1$, i.e. $\delta\ge1/4$. The lowest payoff of the game is −1, not 1; and deviations are always possible, they are just unprofitable.
> Ref: Lecture05.pdf, "Grim trigger: is it an SPE?" (PDF p. 71, slide 29); Tadelis (2013) §10.3 (pp. 196–201)
> Similar: Simulados/quiz-lecture05-2-grim-trigger (one-stage checks after a defection)

Q: The slides characterise subgame perfection in an infinitely repeated game $G_\delta$ through continuation strategies $s|_h$. Which statement is the proposition?
- A profile is subgame perfect iff it plays a Nash equilibrium of the stage game in every period, whatever the history of play has been
- A profile is subgame perfect iff, after every history $h$, the continuation profile $s|_h$ is a Nash equilibrium of the repeated game $G_\delta$
- A profile is subgame perfect iff it is a Nash equilibrium of $G_\delta$, since in an infinitely repeated game every history is on the path
- A profile is subgame perfect iff its continuation after the empty history is a Nash equilibrium, since the game is the same after any history
<!-- YW5zOjE= -->
> Foundation 4 (how the result is stated). $G_\delta$ is stationary: the subgame after any history is strategically the same game, so subgame perfection means a Nash equilibrium of $G_\delta$ in every continuation. Playing a stage equilibrium every period is sufficient, not necessary (grim trigger is not). Most histories are off the path, and checking only the empty history is just Nash equilibrium.
> Ref: Lecture05.pdf, "Subgames and continuation strategies" (PDF p. 57, slide 23); Tadelis (2013) §10.3 (pp. 196–201)
> Similar: Simulados/quiz-lecture05-3-folk-theorem (Nash reversion)

Q: In the slides' two-period game, the stage game has two Nash equilibria, (F, f) paying 1 each and (R, r) paying 3 each; cooperating with (M, m) pays 4, and the best deviation from it pays 5. Players cooperate in period 1, then play (R, r) after (M, m) and (F, f) otherwise. With discounting, which statement gives the condition in the slides' words?
- The gap between carrot and stick, 3 − 1, weighted by $\delta$, must be at least the short-run gain from deviating, 5 − 4, so $\delta\ge1/2$
- The carrot, 3, weighted by $\delta$, must be at least today's deviation payoff, 5, so cooperating in period 1 needs $\delta\ge5/3$, which is impossible
- The stick, 1, must be below the cooperative payoff, 4, by more than the gain from deviating, 5 − 4, which holds for every value of $\delta$
- The sum of carrot and stick, 3 + 1, weighted by $\delta$, must be at least the deviation payoff, 5, so cooperation needs $\delta\ge5/4$
<!-- YW5zOjA= -->
> Foundation 2 (the condition). The incentive constraint is $4+3\delta\ge5+\delta$: cooperating today earns 4 and then the carrot, deviating earns 5 and then the stick. The stick is credible because it is a stage Nash equilibrium of the last-period subgame. This needs two stage equilibria; with a unique one, the last period offers no carrot to lose and cooperation unravels.
> Ref: Lecture05.pdf, "With discounting" (PDF p. 34, slide 15) and "Intertemporal incentives" (PDF p. 37, slide 16); Tadelis (2013) §9.4 (pp. 180–184)
> Similar: Simulados/quiz-lecture04-1-multistage-carrot-stick

Q: In the slides' prisoner's dilemma ((M, m) pays 4 each, (F, f) 1 each, a lone defector 5 and the cooperator −1), tit-for-tat is not a subgame-perfect equilibrium for any $\delta$. Why?
- Because tit-for-tat never punishes a defection, so a player can defect in every period and still be met with cooperation by her opponent
- Because tit-for-tat punishes too harshly: one defection ends cooperation forever, so a patient player would rather never start cooperating
- Because tit-for-tat is not a well-defined strategy in an infinitely repeated game, since it refers to actions taken before the first period
- Because patience helps on the path but hurts off it: after a defection, punishing the opponent punishes oneself too
<!-- YW5zOjM= -->
> Foundation 4 (applying the one-stage deviation principle). On the path, deviating is unprofitable iff $\delta\ge1/4$. But after the opponent defected, tit-for-tat prescribes a punishment that starts an endless cycle of retaliation (Fm, Mf, …) worth $(5-\delta)/(1+\delta)$, while forgiving once restores (4, 4); the four one-stage checks cannot all hold. Tit-for-tat copies the last action, so it does punish, but only for one period, and it is defined from the empty history on.
> Ref: Lecture05.pdf, "Tit-for-tat: a single deviation echoes forever" and "Tit-for-tat: is it an SPE?" (PDF pp. 76, 79, slides 31–32); Tadelis (2013) §10.3 (pp. 196–201)
> Similar: Lecture06.pdf, "Tit-for-tat can be an SPE: a knife-edge case" (PDF p. 13, slide 8)

Q: The slides cite the "lame duck" president as an example of unraveling: the endgame effect propagates backwards. A researcher wants to test the endgame effect with field data on elected officials. Which design fits, and what is the main threat?
- Compare cooperation in the first period of lab games of different lengths; the threat is that subjects in longer games are paid more in total
- Compare first-term politicians in one country with second-term politicians in another; the threat is that the two countries differ in many ways
- Compare officials barred from re-election in their last term with those who can run again; the threat is that who reaches a last term is selected
- Compare politicians who lost an election with those who won it; the threat is that the winners were already more popular than the losers
<!-- YW5zOjI= -->
> Foundation 5 (empirics). The prediction is a change in behaviour when the future stops mattering: a term limit removes the reward of re-election in the last term. The comparison holds the office fixed and varies only whether a future exists. The threat is selection: officials who win a second term differ from those who do not, so within-person comparisons across terms and controls for the electoral cycle are needed. Lab designs test the theory too, but not with field data, and cross-country or winner–loser comparisons do not isolate the horizon.
> Ref: Lecture05.pdf, "Unraveling" (PDF p. 20, slide 9) and "Stage-game equilibria and the repeated game" (PDF p. 22, slide 10); Tadelis (2013) §10.1 (pp. 190–192); Besley and Case (1995), QJE, for the design (literature, outside the readings)
> Similar: Simulados/quiz-group-G2-lectures-4-6-foundations-2026-12-14 (lab test of the shadow of the future)

## moral-hazard

Q: A worker and a firm meet every period with discount factor $\delta$; each period the worker works or shirks, the firm sees shirking and fires a shirker for good, as in grim trigger. Which conditions make the threat of dismissal deter shirking?
- The job must pay more than the outside option, shirking must be seen, and the worker must value future job rents above one period of saved effort
- The wage must equal the worker's outside option, since any rent above it is wasted, and the threat of dismissal is enough by itself to deter shirking
- The firm must monitor at random, since a worker who knows she is always seen cooperates only out of fear, which the theory treats as non-credible
- The relationship must have a known last period, since workers need to know when the reward for effort is paid in order to work for it at all
<!-- YW5zOjA= -->
> Moral hazard: avoiding it by repetition. As in grim trigger, cooperation (effort) needs the one-period gain from deviating (the saved effort cost) to be smaller than the discounted loss of the cooperative stream. If the wage equals the outside option, losing the job costs nothing, so the threat is empty; if shirking is not seen, the punishment never starts; and a known last period unravels effort. This is the efficiency-wage logic met in the remote-work case.
> Ref: Lecture04.pdf, "Repeated games" (PDF p. 42, slide 21: "workers collaborating daily in a team"); Lecture05.pdf, "Grim trigger: is it an SPE?" (PDF p. 71, slide 29); Cases/Aula02_Monitoramento_Solucao_BB.pdf, item (d); Tadelis (2013) §10.3 (pp. 196–201), §10.5.1 (p. 204)
> Similar: Simulados/quiz-lecture06-3-reputation-wages (efficiency wages)

Q: A worker motivated only by the threat of dismissal has a known retirement date, and the stage game between worker and firm has a unique equilibrium, in which the worker shirks. What does Lecture 5's unraveling result imply, and what remedy does the logic suggest?
- Nothing changes, since a worker who has worked for years has formed a habit that the model's payoffs already include in every period
- The worker works harder in the last period, to leave a good reputation behind, so the firm can pay a lower wage as retirement approaches
- The worker shirks only in the last period, since earlier periods still carry a future, so the firm should simply withhold the last wage
- Effort unravels from the last period back; a pension or deferred bonus that is lost if shirking is caught keeps a future at stake
<!-- YW5zOjM= -->
> Moral hazard and the endgame. With a unique stage equilibrium and a known last period, nothing can be lost by shirking in the last period, so the worker shirks; then the second-to-last period has no future reward either, and so on backwards. Withholding only the last wage restores incentives in the last period at most. Deferred pay that is forfeited on detection puts a reward after the last working period, which is the carrot the finite game lacks. This remedy is an application of the slides' logic, not a slide statement.
> Ref: Lecture05.pdf, "Unraveling" and "Stage-game equilibria and the repeated game" (PDF pp. 20, 22, slides 9–10); Tadelis (2013) §10.1 (pp. 190–192)
> Similar: Simulados/quiz-lecture05-1-finite-horizon (unraveling with a unique stage equilibrium)
