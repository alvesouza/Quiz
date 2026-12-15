---
quiz: "Group G2 · Lectures 4–6 (multistage games and bargaining; repeated games I; repeated games II: collusion, relational contracts) — foundations quiz (12 questions: 9 foundations, 3 hard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  hard: "Hard: cross-lecture derivations"
---

## foundations

Q: Two partners split a surplus of size 1 by alternating offers over three rounds: player 1 proposes in rounds 1 and 3, player 2 in round 2, each proposal is a share $x\in[0,1]$ for player 1, and the responder accepts or rejects. What must a pure strategy of player 2 specify?
- An acceptance threshold for round 1, one fixed proposal for round 2 and an acceptance threshold for round 3, since a rational responder accepts exactly the offers above some cutoff
- A reply only to the offers player 1 makes in equilibrium and one proposal for round 2, since the offers player 1 never makes are not part of the equilibrium path and need no plan
- A reply to every possible round-1 offer, a round-2 proposal after every rejected round-1 offer, and a reply to every round-3 offer after every earlier history of the game
- A single sharing rule, the split that player 2 would accept in every round, since in a game of complete information the history of offers carries no information about payoffs
<!-- YW5zOjI= -->
> Foundation 1 (formal setup). A pure strategy is a complete contingent plan: an action at every information set of the player, and in this game each history (sequence of offers and rejections) is a separate information set because play is observed. Thresholds are a property that equilibrium strategies turn out to have, not part of the definition; and a round-2 proposal may depend on the round-1 offer that was rejected. Plans at histories that equilibrium never reaches are exactly what subgame perfection tests, so they cannot be dropped. Complete information does not make histories irrelevant: strategies may condition on them even if payoffs do not.
> Ref: Lecture 6 slides, "The ultimatum game: strategies and equilibrium" and "Alternating offers: T periods, backward induction" (PDF pp. 25–36); Tadelis (2013) §9.3 (pp. 178–180), §11.2 (pp. 224–228)
> Similar: Simulados/quiz-lecture04-1-multistage-carrot-stick (information sets in multistage games)

Q: In Rubinstein's infinite-horizon alternating-offers game over a surplus of 1, player 1 proposes first and player $i$ discounts each round by $\delta_i\in(0,1)$. Which statement of the result is correct and complete?
- A unique subgame-perfect equilibrium (among all strategies, not only stationary ones): player 1 gets $(1-\delta_2)/(1-\delta_1\delta_2)$ at once, though many other splits are Nash equilibria
- The game has a unique Nash equilibrium; in it player 1 gets $(1-\delta_2)/(1-\delta_1\delta_2)$ and the first offer is accepted, since any other split would be rejected by the more patient player
- A unique subgame-perfect equilibrium in stationary strategies only; non-stationary strategies support every split as an SPE outcome, and the formula $(1-\delta_2)/(1-\delta_1\delta_2)$ selects one
- The game has a unique subgame-perfect equilibrium; in it player 1 gets $(1-\delta_1)/(1-\delta_1\delta_2)$ and the first offer is accepted, so the proposer's share rises with the responder's patience
<!-- YW5zOjA= -->
> Foundation 4 (how the result is stated). Rubinstein's theorem quantifies over all strategy profiles: the Shaked–Sutton argument bounds the supremum and infimum of player 1's SPE payoff and shows they coincide, so uniqueness is not restricted to stationary play. The equilibrium has immediate agreement with player 1's share $(1-\delta_2)/(1-\delta_1\delta_2)$, increasing in $\delta_1$ and decreasing in $\delta_2$. Nash equilibrium alone is weak here: "reject anything below $x$" threats support any split, which is why the theorem is about SPE. The fourth option swaps the two discount factors.
> Ref: Lecture 6 slides, "Alternating offers: t periods and infinite horizon" and "The first-mover advantage" (PDF pp. 38–43); Tadelis (2013) §11.3 (pp. 228–229); MWG §9.AA (p. 296)
> Similar: Simulados/quiz-lecture04-3-rubinstein-legislative (Shaked–Sutton argument)

Q: Rubinstein's model predicts that the side that is more patient, or whose cost of delay is lower, gets a larger share of the surplus. A researcher has data on collective wage settlements between unions and firms. Which design tests this prediction?
- Regress the union's share on the length of the strike that preceded each settlement, since a longer strike reveals the more patient side, and the model predicts that the more patient side wins
- Check whether settlements split the surplus fifty-fifty, since with discount factors close to one the model predicts equal shares whatever the parties' costs of delay happen to be
- Check whether the party that made the first offer obtained more than half, since the first-mover advantage is the model's central testable prediction about the division of surplus
- Use shifts in one side's cost of delay that are unrelated to its bargaining power, such as changes in strike-fund rules, and test that the settled share moves toward that side
<!-- YW5zOjM= -->
> Foundation 5 (empirics). The comparative static is in the cost of delay, which is not observed; the test needs variation in it that does not also move outside options or other sources of bargaining power, and a prediction about the direction of the settled share. Strike length is not a measure of patience: with complete information the model predicts immediate agreement, so observed delay points to private information and the sample of long disputes is selected. Equal shares hold only with equal patience; the first-mover advantage vanishes as offers become frequent and is not the model's main comparative static.
> Ref: Lecture 6 slides, "The first-mover advantage" and "Bargaining: takeaways" (PDF pp. 41–44); Tadelis (2013) §11.3 (pp. 228–229)
> Similar: Simulados/quiz-topic-T11-bargaining-hard (strikes and delay)

Q: Ride-hailing drivers and passengers in São Paulo are matched at random each period from a large pool; each pair plays a prisoner's-dilemma stage game once and never meets again, and nobody can see a partner's past behaviour. An analyst calls this an infinitely repeated game and applies the grim-trigger bound $\delta\ge(T-R)/(T-P)$. What is wrong?
- Nothing, provided the platform lasts forever: the bound depends only on the stage payoffs and on $\delta$, so the identity of the partner in each period plays no role at all in the analysis
- Players in a repeated game meet each other every period and observe past play; here a future partner cannot see a defection, so personal punishment fails and the bound on $\delta$ does not apply
- The bound must be replaced by the finite-horizon result, because each pair meets once, so the relationship has a known last period and cooperation unravels for every value of $\delta$
- The bound is fine but too strict: random matching averages the temptation $T$ across many partners, so cooperation needs a lower discount factor than with a fixed partner
<!-- YW5zOjE= -->
> Foundation 1 (formal setup) and 3 (assumptions). The repeated game $G(\delta)$ has a fixed set of players, the same stage game each period, perfect monitoring of past action profiles and strategies that map histories into actions. Grim trigger works because the partner who was cheated is the one who punishes. Under anonymous random matching with no records, the cheated passenger disappears, and the next partner cannot condition on the deviation, so the grim-trigger condition is meaningless; cooperation needs information flows (ratings, records) or community enforcement. The third option confuses a one-off meeting with a known finite horizon of a fixed pair.
> Ref: Lecture 5 slides, "Infinitely repeated games" and "Subgames and continuation strategies" (PDF pp. 38–57); Tadelis (2013) §10.2 (pp. 192–196), §10.5.1–10.5.2 (pp. 204–207)
> Similar: Simulados/quiz-lecture06-3-reputation-wages (a decision maker who meets a different offeror each period)

Q: An experimenter wants to measure the "shadow of the future" in a prisoner's dilemma played by students for money. Which design and test isolate it?
- Run only finitely repeated games of different lengths and test that cooperation rises with the length, since a longer known horizon is the same as a higher discount factor in the theory
- Run indefinitely repeated games and test that the cooperation rate equals the continuation probability $\delta$, since the theory predicts cooperation with exactly that probability in every round
- Compare games ending after each round with probability $1-\delta$ with finite games of equal expected length; test for more cooperation in the former, rising once $\delta$ passes the critical value
- Run indefinitely repeated games with a high $\delta$ and test that every pair cooperates, since the folk theorem predicts that cooperation is the unique equilibrium outcome when players are patient
<!-- YW5zOjI= -->
> Foundation 5 (empirics). Random termination implements discounting (with risk-neutral expected-utility subjects, a continuation probability acts like $\delta$), while a known horizon makes defection the unique SPE outcome however long it is. Holding expected length fixed isolates the horizon's role. The theory predicts that cooperation is possible only when $\delta$ exceeds the critical value, not that it happens: the folk theorem gives many equilibria, including permanent defection, so the test is about comparative statics across treatments (first-round cooperation by treatment, clustered by session), not levels. Threats: learning across supergames, money payoffs that differ from utilities, and selection among equilibria.
> Ref: Lecture 5 slides, "Interpreting discounting" and "Unraveling" (PDF pp. 16–20, 50–54); Tadelis (2013) §10.1–10.2 (pp. 190–196); Dal Bó (2005), AER, for the design (literature, outside the readings)
> Similar: Simulados/quiz-topic-T12-repeated-games-folk-theorem-hard (a game repeated until a random date)

Q: In the infinitely repeated prisoner's dilemma with $T>R>P>S$, $2R>T+S$ and $\delta\ge(T-R)/(T-P)$, which statement about subgame-perfect equilibria and Pareto optimality is correct?
- Both "always defect" and grim-trigger cooperation are subgame perfect; the cooperative one Pareto dominates, but subgame perfection does not select it, so prediction needs an extra argument
- Only grim-trigger cooperation is subgame perfect, since "always defect" is Pareto dominated and patient players would deviate together to cooperation, which subgame perfection takes into account
- "Always defect" stops being subgame perfect once $\delta$ is high, since a patient player gains by cooperating today to start a cooperative phase whose value outweighs the sucker payoff $S$
- Grim-trigger cooperation is the only Pareto-optimal outcome in the feasible set, so the other subgame-perfect payoffs given by the folk theorem can be ignored when the players are patient
<!-- YW5zOjA= -->
> Foundation 2 (solution conditions and the Pareto benchmark). Repeating the stage Nash equilibrium after every history is always an SPE: against a rival who always defects, cooperating earns $S<P$ today and changes nothing tomorrow. Grim trigger is an SPE when $\delta\ge(T-R)/(T-P)$. Subgame perfection is an individual condition (no profitable unilateral deviation), so it does not let players jointly switch to a Pareto-better equilibrium. The Pareto frontier contains other points too (alternating paths, unequal splits) that the folk theorem can support, so $(R,R)$ is not the only efficient outcome.
> Ref: Lecture 5 slides, "Prisoner's dilemma: grim trigger" and "Grim trigger: is it an SPE?" (PDF pp. 66–71); Lecture 6 slides, "The folk theorem" (PDF pp. 14–21); Tadelis (2013) §10.3 (pp. 196–201), §10.6 (pp. 209–212)
> Similar: Simulados/quiz-lecture05-2-grim-trigger

Q: A firm and a worker meet every period. The firm pays a fixed wage $w$, which a court can enforce; the worker then chooses effort, which both observe but no court can verify; the firm then decides whether to pay a promised bonus $b$. Which statement defines a self-enforcing relational contract correctly?
- A Nash equilibrium of the repeated game in which the firm pays and the worker works on the path; what each would do after a breach need not be optimal, because a breach never happens in equilibrium
- A contract in which the bonus is paid whenever a court can confirm the effort, so the firm's temptation to renege is removed by enforcement and the worker's effort is induced by the bonus alone
- An equilibrium of the stage game in which the worker exerts effort because $b$ exceeds the effort cost, with the bonus promise binding on the firm because it was announced before effort was chosen
- A subgame-perfect equilibrium of the repeated game in which only $w$ is court-enforced: after every history, paying $b$ beats reneging for the firm and effort beats shirking for the worker
<!-- YW5zOjM= -->
> Foundation 4 (how the result is stated). A relational contract is an equilibrium of the repeated game in which the non-verifiable terms (effort, bonus) must be self-enforcing: each party's promise must be a best response after every history, given how the relationship continues. That is subgame perfection, not just Nash, because the punishment after a breach must itself be credible. Court enforcement (second option) is exactly what is missing when effort is not verifiable; and in the stage game alone (third option) the firm never pays a discretionary bonus, so the worker never works.
> Ref: Milgrom & Roberts (1992) Ch. 8, "Reputations as contract enforcers" (pp. 259–265); Tadelis (2013) §10.5 (pp. 204–209); Gibbons (1992) §2.3.D (pp. 107–112)
> Similar: Simulados/quiz-topic-T14-reputation-relational-contracts-hard (observability versus verifiability)

Q: Green and Porter's model predicts price wars in a cartel whose members observe only the market price, which also depends on an unobserved demand shock. How does the empirical literature that follows Porter's study of a nineteenth-century railroad cartel test this?
- Count the price wars, since each one reveals that some member cheated, so their frequency measures how often the cartel's members broke the agreement during the period in the data
- Estimate demand and pricing equations in which conduct switches between a collusive and a punishment regime; the threat is that unobserved demand or cost shocks can mimic switches in regime
- Regress the price on the number of firms in each market, since collusion predicts that prices do not fall with entry, while competition predicts prices that fall toward marginal cost
- Test whether prices are stable over time, since a stable price is the sign of collusion, while the frequent price changes of competitive markets reveal that no agreement is in force
<!-- YW5zOjE= -->
> Foundation 5 (empirics). In Green–Porter, reversions to punishment happen on the equilibrium path after low prices, even though nobody cheats: they are the price of keeping incentives when deviations cannot be told apart from bad demand. The empirical counterpart estimates a supply relation whose markup switches between regimes (a switching regression), with the regime partly reported in the cartel's records; the prediction is periodic reversions not explained by observed costs and demand. The main identification threat is that unobserved shocks and functional form drive the regime classification. Counting wars as cheating gets the model backwards; price stability and the price–entry relation measure other things.
> Ref: Cabral (2017) §9.2 "Price wars" (pp. 222–227) and §9.4 "Empirical analysis of cartels and collusion" (p. 232); Gibbons (1992) §2.3.C (pp. 106–107); Tadelis (2013) §10.4 (pp. 201–204); Porter (1983), Bell Journal of Economics (literature)
> Similar: Simulados/quiz-lecture06-2-bertrand-price-wars (trigger-price equilibrium)

Q: A supplier and a buyer sustain a relational contract with grim trigger: after a breach they trade only on spot terms forever, which is a subgame-perfect continuation but gives both less than resuming the relationship. Which assumption does this punishment rely on, and what breaks without it?
- That a court can verify the breach, since the punishment is triggered by the court's ruling; without verification neither side would know that the relationship had ended after the breach
- That the parties are risk averse, since only risk-averse parties fear losing the stream of future surplus; with risk-neutral parties the threat of spot trading would carry no weight
- That the parties cannot renegotiate after a breach; if both expect to restart the relationship, the threat loses its bite, and the contract needs punishments that are not Pareto dominated
- That the discount factor is below one, since with $\delta=1$ the future would weigh infinitely and any breach would be deterred, so the spot punishment would never need to be carried out
<!-- YW5zOjI= -->
> Foundation 3 (assumptions and what each buys). Grim trigger uses a continuation that is an equilibrium (credible against unilateral deviations) but Pareto dominated by going back to cooperation. SPE rules out only unilateral deviations; if the parties can jointly renegotiate after a breach, the punishment will not be carried out and the breach becomes profitable. Renegotiation-proof contracts use punishments that are efficient continuations, for example ones that transfer surplus to the victim. Verification by courts is exactly what relational contracts do without; risk aversion plays no role in the argument.
> Ref: Lecture 5 slides, "Characterizing subgame-perfect equilibrium" (PDF pp. 58–62); Milgrom & Roberts (1992) Ch. 8, "Reputations as contract enforcers" (pp. 259–265); Gibbons (1992) §2.3.A, renegotiation (pp. 82–88)
> Similar: Simulados/quiz-lecture05-1-finite-horizon (punishments immune to renegotiation)

## hard

Q: Two players split a surplus of 1 by alternating offers with no deadline, player 1 first; player $i$ discounts each round by $\delta_i\in(0,1)$, and after every rejection the talks break down for good with probability $q\in(0,1)$, giving both $0$. What is player 1's subgame-perfect share, and its limit as $\delta_1,\delta_2\to1$?
- $\dfrac{1-(1-q)\delta_2}{1-(1-q)^2\delta_1\delta_2}$, which tends to $\dfrac{1}{2-q}$ as $\delta_1,\delta_2\to1$, so the risk of breakdown alone keeps a first-mover advantage
- $\dfrac{1-(1-q)\delta_2}{1-(1-q)\delta_1\delta_2}$, which tends to $1$ as $\delta_1,\delta_2\to1$, so the risk of breakdown hands the whole surplus to the first proposer
- $\dfrac{1-\delta_2}{1-\delta_1\delta_2}$ for every $q$, which tends to $\dfrac12$ when $\delta_1=\delta_2\to1$, since a breakdown risk hitting both sides alike leaves the split unchanged
- $\dfrac{1-(1-q)\delta_2}{1-(1-q)^2\delta_1\delta_2}$, which tends to $\dfrac12$ as $\delta_1,\delta_2\to1$, since a breakdown risk that hits both sides alike removes any first-mover advantage
<!-- YW5zOjA= -->
> After a rejection, the continuation is worth $(1-q)\delta_i$ times its value to player $i$: the breakdown risk acts as an extra discount common to both, so the effective factors are $d_i=(1-q)\delta_i$. Rubinstein's formula with $d_i$ gives $x^*=(1-d_2)/(1-d_1d_2)=\bigl(1-(1-q)\delta_2\bigr)/\bigl(1-(1-q)^2\delta_1\delta_2\bigr)$. As $\delta_i\to1$, $x^*\to\bigl(1-(1-q)\bigr)/\bigl(1-(1-q)^2\bigr)=q/\bigl(q(2-q)\bigr)=1/(2-q)>1/2$: the responder still loses a fraction $q$ of the value of waiting, so the proposer keeps an advantage, which vanishes only as $q\to0$. The second option discounts only once in the denominator; the third ignores that the risk reduces both continuation values.
> Ref: Lecture 6 slides, "Alternating offers: t periods and infinite horizon" (PDF pp. 38–40); Tadelis (2013) §11.3 (pp. 228–229); MWG App. 9.AA (p. 296)
> Similar: Listas/pratica-lecture-06 (Rubinstein with unequal discount factors)

Q: In the infinitely repeated prisoner's dilemma with $T>R>P>S$ and discount factor $\delta$, players cooperate until someone defects; after any defection both defect for exactly $k\ge1$ periods and then return to cooperation, and a defection during the punishment restarts it. When is this profile subgame perfect?
- Iff $\delta^k\ge(T-R)/(T-P)$, a bound that rises with $k$, since a longer punishment delays the return to cooperation and so is less credible than a short one
- Iff $\delta(1-\delta^k)/(1-\delta)\ge(T-R)/(T-P)$, which becomes $\delta\ge(T-R)/(2T-R-P)$ as $k\to\infty$, the bound for permanent punishment
- Iff $k\delta\ge(T-R)/(R-P)$, since each of the $k$ punishment periods costs the deviator $R-P$ and the first of them is discounted once by the factor $\delta$
- Iff $\delta(1-\delta^k)/(1-\delta)\ge(T-R)/(R-P)$, which becomes $\delta\ge(T-R)/(T-P)$ as $k\to\infty$, the grim-trigger bound for a permanent punishment
<!-- YW5zOjM= -->
> On the cooperative path, a one-stage deviation gains $T-R$ today and loses $R-P$ in each of the next $k$ periods, worth $(R-P)(\delta+\dots+\delta^k)=(R-P)\delta(1-\delta^k)/(1-\delta)$; so the condition is $\delta(1-\delta^k)/(1-\delta)\ge(T-R)/(R-P)$. In a punishment period, defecting is a stage best reply to defection, and deviating to cooperation earns $S<P$ and restarts the punishment, so that check always holds. As $k\to\infty$ the left side becomes $\delta/(1-\delta)$, and $\delta(R-P)\ge(1-\delta)(T-R)$ is $\delta\ge(T-R)/(T-P)$. Shorter punishments need more patience. The first option ignores the cumulative loss, the third forgets discounting beyond the first period.
> Ref: Lecture 5 slides, "Using the one-stage deviation principle" and "Grim trigger: is it an SPE?" (PDF pp. 60–71); Tadelis (2013) §10.3 (pp. 196–201)
> Similar: Simulados/quiz-lecture06-2-bertrand-price-wars (two-phase punishments in Cournot)

Q: A firm and a worker meet every period with discount factor $\delta$. The firm pays a court-enforced wage $w$; the worker's effort (cost $e$) yields output $y$, observed by both but not verifiable; the firm then pays or withholds a promised bonus $b$. After any breach both switch forever to spot trading, worth $s_0$ per period in total, with $0\le s_0<y-e$. For which $\delta$ can some $(w,b)$ sustain effort and bonus payment?
- $\delta\ge e/y$, whatever $s_0$, since the spot alternative is available to both parties after a breach as well as before it, so it cancels out of the two incentive constraints
- $\delta\ge e/(y-s_0)$, so a better spot alternative makes the relational contract harder to sustain, because it lowers the surplus that the relationship puts at stake
- $\delta\ge(e+s_0)/y$, so the effort cost and the spot surplus add up in the constraint, because the worker must be paid for both of them before the firm's promise is credible
- $\delta\ge e/(y-e-s_0)$, so the bound uses the relationship's surplus net of effort, because only the part of output that exceeds the effort cost and spot surplus can be promised
<!-- YW5zOjE= -->
> Let $U$ and $\Pi$ be the worker's and the firm's continuation values on the path, with $U+\Pi=(y-e)/(1-\delta)$, and $u_0+\pi_0=s_0$ their spot payoffs. The worker works iff $b-e+\delta U\ge\delta u_0/(1-\delta)$; the firm pays iff $-b+\delta\Pi\ge\delta\pi_0/(1-\delta)$. Adding them, $b$ cancels: $-e+\delta(y-e)/(1-\delta)\ge\delta s_0/(1-\delta)$, i.e. $e(1-\delta)\le\delta(y-e-s_0)$, i.e. $e\le\delta(y-s_0)$; conversely, when this holds, $w$ and $b$ can split the slack between the two constraints. The fourth option stops one step early, before collecting the $\delta e$ terms; the first forgets that the punishment is worth $s_0$, not zero.
> Ref: Milgrom & Roberts (1992) Ch. 8, "Reputations as contract enforcers" (pp. 259–265); Tadelis (2013) §10.5 (pp. 204–209); Gibbons (1992) §2.3.D (pp. 107–112)
> Similar: Simulados/quiz-lecture06-3-reputation-wages (efficiency-wage condition)
