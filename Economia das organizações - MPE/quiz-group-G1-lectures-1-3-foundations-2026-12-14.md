---
quiz: "Group G1 · Lectures 1–3 (dominance and IESDS; Nash and mixed strategies; backward induction and SPE) — foundations quiz (12 questions: 9 foundations, 3 hard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  hard: "Hard: cross-lecture derivations"
---

## foundations

Q: In a normal-form game $G=(I,\{S_i\}_{i\in I},\{u_i\}_{i\in I})$ of complete information, what must the triple specify, and how much must a player know to discard a strictly dominated strategy, compared with what a second round of iterated elimination needs?
- Players, strategy sets and payoffs $u_i:S\to\mathbb{R}$ on whole profiles; one round needs only $i$'s own $u_i$ and her rationality, while round two also needs $i$ to know $u_j$ and that $j$ is rational
- Players, strategy sets and payoffs $u_i:S_i\to\mathbb{R}$ defined on own strategies; one round needs $i$ to know every $u_j$, while round two needs only that all players are rational, not that this is known
- Players, the order of moves and payoffs $u_i:S\to\mathbb{R}$ defined on whole profiles; one round needs common knowledge of rationality, while round two needs only that each player sees the rivals' choices
- Players, strategy sets and payoffs $u_i:S\to\mathbb{R}$ defined on whole profiles; both rounds need only each player's own rationality, since a strategy dominated in the reduced game was dominated in $G$
<!-- YW5zOjA= -->
> Foundation 1 (formal setup) and 3 (assumptions). Payoffs are defined on profiles $s\in S=S_1\times\dots\times S_n$, which is what makes the problem strategic; complete information means $G$ itself is common knowledge. A strictly dominated $s_i$ is worse than some $s_i'$ against every $s_{-i}$, so rejecting it uses only $u_i$ and rationality. In round two, $i$ discards a strategy that is dominated only once $j$'s dominated strategies are gone: that step needs $i$ to know $u_j$ and that $j$ is rational, and each further round adds one more layer of knowledge. The last option is the classic trap: a strategy dominated in the reduced game need not be dominated in $G$ (it may do well against a strategy of $j$ that was removed). The second option puts payoffs on own strategies only, which removes the interdependence that defines a game.
> Ref: Lecture 1 slides, "Normal-form (strategic-form) games" and "Complete vs. incomplete information" (PDF pp. 21–27), "Iterated elimination of dominated strategies" (PDF pp. 48–54); Lecture 2 slides, "Epistemic interpretation of IESDS" (PDF pp. 17–18); Tadelis (2013) Def. 3.1 (p. 45), Def. 3.3 (p. 47), §4.2.1 (pp. 63–65)
> Similar: Listas/pratica-lecture-01, Tadelis 4.1–4.3

Q: Each of $n\ge2$ franchisees of a Brazilian bakery chain has an endowment $w>0$ and chooses a contribution $g_i\in[0,w]$ to a joint marketing fund, simultaneously; franchisee $i$ earns $u_i=w-g_i+m\sum_{j=1}^n g_j$ with $m>0$. Which conditions make "contribute nothing" a strict dominant-strategy equilibrium that is Pareto dominated?
- Zero is strictly dominant iff $nm<1$, and all-zero is Pareto dominated iff $m>1/n$; the two conditions are incompatible, so the game is never a social dilemma for any $m$
- Zero is strictly dominant iff $m<1/n$, and all-zero is Pareto dominated iff $m<1$; the dilemma region is $m<1/n$, where giving is both privately and socially wasteful
- Zero is strictly dominant iff $m<1$, and all-zero is Pareto dominated iff $nm>1$; the dilemma region is $1/n<m<1$, where giving is privately costly but socially productive
- Zero is strictly dominant iff $m<1$, and all-zero is Pareto dominated iff $m>1$; the dilemma needs $m$ both above and below one, so it arises only at the knife-edge $m=1$
<!-- YW5zOjI= -->
> Foundation 2 (solution conditions and the Pareto benchmark). Dominance: $u_i$ is linear in $g_i$ with slope $m-1$ whatever the others give, so $g_i=0$ strictly dominates every $g_i>0$ iff $m<1$; all-zero is then the unique strict dominant-strategy equilibrium, with payoff $w$ each. Pareto: all-$w$ gives each $nmw$, above $w$ iff $nm>1$. Conversely, if $nm\le1$ the payoff sum $nw+(nm-1)\sum_j g_j$ is at most $nw$, so no profile can leave everyone with at least $w$ and someone with more. The dilemma is therefore $1/n<m<1$: a unit given costs its giver $1-m>0$ but raises the total by $nm-1>0$. The first option swaps the private and social thresholds; the last confuses the private return $m$ with the social return $nm$.
> Ref: Lecture 1 slides, "Dominant-strategy equilibrium" and "Dominance and social dilemmas" (PDF pp. 42–46); Tadelis (2013) Defs. 4.2–4.3 and Prop. 4.1 (p. 61), Def. 3.5 (p. 57), §5.2.2 (p. 84)
> Similar: Simulados/quiz-lecture01-2-dominance-pareto (partnership with $n$ partners)

Q: In a laboratory "guess $p$ times the average" game, $n$ subjects pick numbers in $[0,100]$ and the one closest to $p\in(0,1)$ times the mean wins a fixed prize. Iterated elimination predicts that everyone picks $0$, yet first-round data show spikes near $50p$ and $50p^2$ and few zeros. What do these data reject, and what is the main identification problem?
- They reject individual rationality, since every guess above $0$ is strictly dominated whatever a subject believes, so the share of positive guesses measures the share of irrational subjects
- They reject only rationality plus common knowledge of it; a guess of $50p^2$ best-responds to the belief that others guess $50p$, so choices mix own reasoning with beliefs about others
- They confirm iterated elimination, since guesses fall toward $0$ when the game is repeated, so the first-round data are irrelevant and the repeated rounds are the proper test of the prediction
- They reject nothing, since iterated elimination makes no prediction in games with a continuum of strategies, where the elimination process never stops after finitely many rounds
<!-- YW5zOjE= -->
> Foundation 5 (empirics). Only guesses above $100p$ are strictly dominated in round one; a positive guess below that is a best response to some belief about the others, so the data cannot convict a subject of irrationality. Each round of elimination needs one more level of knowledge that others are rational, and the spikes at $50p^k$ fit subjects who reason $k$ steps from a naive anchor of $50$. The identification problem is that a choice reveals own depth of reasoning *and* beliefs about others' depth together: a fully rational subject who expects naive opponents should guess about $50p$. Repetition does push guesses toward $0$, but that is learning, not a test of the one-shot prediction; and elimination does converge in this continuum game (to $0$), as in Tadelis's version.
> Ref: Tadelis (2013) §4.3.5 "The p-Beauty Contest" (pp. 74–75, citing the experiments in Camerer 2003); Lecture 2 slides, "Epistemic interpretation of IESDS" (PDF pp. 17–18); Nagel (1995), AER, for the spikes (literature, outside the readings)
> Similar: Simulados/quiz-topic-T03-rationalizability-hard (beauty contest with integers)

Q: Two firms face inverse demand $P=a-b(q_1+q_2)$ with $a,b>0$, have unit costs $c_1,c_2<a$, and choose outputs $q_i\ge0$ simultaneously. Which statement characterises the Nash equilibria correctly and completely?
- $(q_1^*,q_2^*)$ is a Nash equilibrium iff $a-c_i-b(2q_i^*+q_j^*)=0$ for each $i$; whenever this linear system gives one firm a negative output, the game has no Nash equilibrium in pure strategies
- $(q_1^*,q_2^*)$ is a Nash equilibrium iff the joint-profit conditions $a-c_i-2b(q_i^*+q_j^*)=0$ hold with $q_i^*\ge0$, since each firm takes into account how its output lowers the rival's revenue
- $(q_1^*,q_2^*)$ is a Nash equilibrium iff, for each $i$, $a-c_i-b(2q_i^*+q_j^*)\ge0$ with equality whenever $q_i^*>0$; a firm at zero output would like to expand but is held back by $q_i\ge0$
- $(q_1^*,q_2^*)$ is a Nash equilibrium iff, for each $i$, $q_i^*\ge0$ and $a-c_i-b(2q_i^*+q_j^*)\le0$ with equality whenever $q_i^*>0$; concavity of profit in $q_i$ makes this sufficient too
<!-- YW5zOjM= -->
> Foundation 4 (how the result is stated). A profile is a Nash equilibrium iff each $q_i^*$ maximises $\pi_i(q_i,q_j^*)=(a-b(q_i+q_j^*)-c_i)q_i$ over $q_i\ge0$. Since $\pi_i$ is strictly concave in $q_i$, the Kuhn–Tucker conditions are necessary and sufficient: marginal profit $a-c_i-b(2q_i+q_j^*)$ is $\le0$ at the optimum, with equality at an interior choice. A corner $q_i^*=0$ is an equilibrium choice when marginal profit at zero is non-positive (a high-cost firm that stays out), so the pure equality system misses equilibria that exist (first option). The third option flips the inequality: positive marginal profit at $q_i=0$ means expanding pays, so zero is not a best response. The second option is the cartel's condition, not a best response.
> Ref: Lecture 2 slides, "Nash equilibrium" (PDF pp. 33–35) and "Cournot duopoly: best response" (PDF pp. 51–53); Tadelis (2013) §5.2.3 (pp. 87–88)
> Similar: Simulados/quiz-topic-T05-oligopoly-hard (asymmetric costs)

Q: Two firms sell a homogeneous good and set prices simultaneously; demand $Q(p)$ is continuous and strictly decreasing, both have unit cost $c$, and the cheaper firm serves first, each firm can produce at most $k$, with $k<Q(c)<2k$, and consumers it does not serve buy from the other firm (residual demand $Q(p)-k$). Which assumption behind the Bertrand paradox has been dropped, and what happens to the profile $(c,c)$?
- Product homogeneity has been dropped, since capacity limits make the two goods imperfect substitutes; $(c,c)$ remains a Nash equilibrium but stops being the unique one
- Unlimited capacity has been dropped; at $(c,c)$ a firm that raises its price to some $p>c$ still sells $Q(p)-k>0$ at a positive margin, so $(c,c)$ is no longer an equilibrium
- Unlimited capacity has been dropped; at $(c,c)$ each firm sells $Q(c)/2<k$, so the constraint never binds there, and $(c,c)$ remains the unique Nash equilibrium of the game
- Simultaneous moves have been dropped, since a firm at capacity must wait for its rival's sales; $(c,c)$ is then replaced by the price pair chosen by a Stackelberg leader
<!-- YW5zOjE= -->
> Foundation 3 (assumptions and what each buys). The paradox needs that the cheaper firm can serve the whole market: that is what makes undercutting capture everything and drives price to cost. With $k<Q(c)$, if the rival prices at $c$ it can serve only $k$, so a firm pricing at $p>c$ keeps the residual $Q(p)-k$, positive for $p$ close to $c$ by continuity, and earns $(p-c)(Q(p)-k)>0$ instead of $0$. The constraint does not bind *at* $(c,c)$ (third option), but it binds for the rival after the deviation, which is what matters. Any common price above $c$ still invites undercutting, so the game has no pure equilibrium and the lecture's equilibrium is in mixed strategies.
> Ref: Lecture 3 slides, "Bertrand with capacity constraints" and "No equilibrium in pure strategies" (PDF pp. 5–14), appendix (PDF pp. 80–90); Lecture 2 slides, "Bertrand paradox" and "Cournot or Bertrand?" (PDF pp. 86–89); Tadelis (2013) §5.2.4 (pp. 88–93)
> Similar: Simulados/quiz-topic-T06-mixed-strategies-hard (capacity-constrained price game)

Q: A researcher has a long record of penalty kicks: for each kick, the kicker, the goalkeeper, the side shot, the side dived and whether a goal was scored. To test that kickers and goalkeepers play the mixed-strategy Nash equilibrium of their zero-sum game, which prediction and test are right?
- Each kicker should shoot left and right equally often, so a binomial test of a fifty-percent frequency is the test, and pooling all kickers raises its power without biasing it
- Each kicker's scoring rate should be higher on his stronger side, since equilibrium mixing puts more weight on the better side, so a regression of goals on the side tests it
- Each kicker's scoring rate should be equal across the sides he uses, with serially independent choices; pooling kickers can fake or hide equality, so tests go kicker by kicker
- The goalkeeper's dive frequencies should equal the kicker's shot frequencies, since equilibrium mixing matches actions, so a chi-square test of equal frequencies is the test
<!-- YW5zOjI= -->
> Foundation 5 (empirics). The principle of indifference says every pure strategy in a player's support earns the same expected payoff against the opponent's equilibrium mix; for a kicker that is an equal scoring probability whichever side he uses, whatever the shot frequencies are (they are pinned by the goalkeeper's indifference, not the kicker's). Equilibrium play is also unpredictable, so a player's sequence should show no serial correlation (a runs test). The identification threat is heterogeneity: kickers differ in skill and frequencies, so aggregating across pairs can create or hide differences in success rates; tests are run within a player, or with player effects. Equal frequencies (first and last options) are not implied unless payoffs are symmetric.
> Ref: Lecture 2 slides, "Principle of indifference: proof" and "Interpretations and existence" (PDF pp. 99–101, 110–111); Tadelis (2013) §6.1.3 (p. 105), §6.2.1 Matching Pennies (pp. 108–111), Exercise 3.2 "Penalty Kicks" (p. 58); Chiappori, Levitt and Groseclose (2002) and Palacios-Huerta (2003) for the tests (literature, outside the readings)
> Similar: Simulados/quiz-lecture02-3-mixed-strategies (interpretations of a mixed strategy)

Q: Which statement of subgame perfection is correct and complete for a finite extensive-form game?
- $\sigma^*$ is subgame perfect iff, for every proper subgame $G'$, the restriction of $\sigma^*$ to $G'$ is a Nash equilibrium of $G'$; the whole game is one of them, so every SPE is a Nash equilibrium
- $\sigma^*$ is subgame perfect iff it is a Nash equilibrium whose restriction to each subgame reached with positive probability is a Nash equilibrium there; unreached subgames impose nothing
- $\sigma^*$ is subgame perfect iff, at every information set, the prescribed action is optimal given $\sigma^*$; so in games of imperfect information it is the same as sequential rationality everywhere
- $\sigma^*$ is subgame perfect iff its restriction to every proper subgame other than the whole game is a Nash equilibrium there; the whole game is left out, so an SPE need not be a Nash equilibrium
<!-- YW5zOjA= -->
> Foundation 4 (how the result is stated). The definition quantifies over every proper subgame, on or off the path, and the whole game counts as one, so SPE refines Nash. Its bite is off the path: a Nash equilibrium already requires optimal play wherever it is reached with positive probability, so the second option adds nothing to Nash and keeps non-credible threats. The third option describes sequential rationality at every information set, which needs beliefs at non-singleton sets and is stronger than SPE in games where few subgames exist (the motivation for PBE later in the course).
> Ref: Lecture 3 slides, "Subgames" and "Subgame-perfect equilibrium" (PDF pp. 65–69); Lecture 4 slides, "Subgame-perfect equilibrium" (PDF pp. 31–33); Tadelis (2013) §8.2 (pp. 153–159)
> Similar: Simulados/quiz-lecture03-2-backward-induction-spe (subgames)

Q: In the Brexit case, Parliament's vote on a deal is a move of Nature at the end of the tree (the deal passes with probability $\pi$), and the slides replace that chance node by its expected payoffs. Which assumption licenses this, and when would the replacement be invalid as stated?
- Payoffs need only be ordinal, since backward induction compares outcomes one node at a time; the replacement would be invalid as stated if $\pi$ were not common knowledge among players
- Nature is not a player, so its node starts no subgame and can be deleted from the tree; the replacement would be invalid as stated if $\pi$ depended on the players' earlier moves
- Chance nodes act like a fictitious player who maximises the sum of payoffs; the replacement would be invalid as stated if the UK and the EU had conflicting interests about the vote
- Payoffs are expected-utility payoffs (costs in £bn: risk neutrality in money), so a lottery is worth its expected payoff; invalid as stated if a player moved after the vote
<!-- YW5zOjM= -->
> Foundation 1 (formal setup) and 3 (assumptions). An extensive form lists Nature's moves and their probabilities among its primitives, and terminal payoffs are von Neumann–Morgenstern utilities: a player values a lottery over terminal nodes at its expected payoff. That is what licenses collapsing the final chance node; with payoffs measured as money costs it amounts to risk neutrality. Ordinal payoffs (first option) cannot rank lotteries. If a player chose after observing the vote, her choice would depend on the outcome, so one would solve her choice for each outcome first and only then take expectations. Probabilities that depend on earlier moves (second option) are allowed: the replacement is done node by node with the relevant $\pi$.
> Ref: Lecture 4 slides, "Boris's Brexit dilemma: the data", "The Brexit game in extensive form", "Replacing Nature by expected payoffs" (PDF pp. 4–6); Tadelis (2013) §2.2 (pp. 18–23), §7.1 (pp. 130–137)
> Similar: Cases/Brexit/brexit-game.pdf

Q: In laboratory centipede games, most pairs pass at the first decision nodes, while backward induction says the first mover takes at once. Which reading of the evidence is correct?
- Passing at the first node shows the first mover is irrational, since taking there is strictly dominant in the normal form, so the share of passes measures the share of irrational subjects
- It rejects only money payoffs plus common knowledge of rationality; a small chance that the opponent always passes can make early passing sequentially rational for a selfish player
- It is consistent with subgame perfection, since SPE restricts only the path of play and allows any action after a pass, so passing is part of some subgame-perfect equilibrium of the game
- It rejects subgame perfection but not Nash equilibrium, since the centipede game has Nash equilibria in which both pass for several rounds and only the threats off that path are not credible
<!-- YW5zOjE= -->
> Foundation 5 (empirics) and 3 (assumptions). The prediction rests on payoffs equal to own money, and on common knowledge of rationality at every node. Tadelis gives two explanations: subjects care about each other's payoffs, or they doubt that the other is rational; with a small probability of a "passer" opponent, passing early builds the chance to take later, so a selfish rational player may pass. Taking first is not strictly dominant (against a passer, passing then taking pays more). In every Nash equilibrium of the centipede game the first mover takes at once (the last option is false), so the data reject Nash as well as SPE. Designs that vary beliefs about the opponent, or that remove other-regarding motives, separate the two explanations.
> Ref: Tadelis (2013) §8.3.1 "The Centipede Game" and Remark (pp. 159–160, citing McKelvey and Palfrey 1992); Lecture 3 slides, "Sequential rationality" and "Backward induction" (PDF pp. 59–63)
> Similar: Listas/pratica-lecture-03 (Tadelis 7.4, Centipedes)

## hard

Q: Two partners choose efforts $e_1,e_2\in[0,1]$ simultaneously; partner $i$ earns $u_i=e_i(\theta+\gamma e_j)-e_i^2/2$, with $\theta>0$, $0<\gamma<1$ and $\theta<1-\gamma$. What survives iterated elimination of strictly dominated strategies, and after how many rounds?
- Only $e_1=e_2=\theta/(1+\gamma)$, the unique Nash equilibrium; after round $k$ the survivors form an interval whose length shrinks by the factor $\gamma$, so the limit is reached only as $k\to\infty$
- The interval $[\theta,\theta+\gamma]$ for each partner; each effort inside it is a best response to some effort of the other, so elimination stops after one round with a whole continuum of survivors
- Only $e_1=e_2=\theta/(1-\gamma)$, the unique Nash equilibrium; after round $k$ the survivors form an interval whose length shrinks by the factor $\gamma$, so the limit is reached only as $k\to\infty$
- Every effort in $[0,1]$ survives, since each payoff is strictly concave in own effort and every effort is a best response to some belief, so no effort is strictly dominated by a pure strategy
<!-- YW5zOjI= -->
> The best response is $BR(e_j)=\theta+\gamma e_j$, interior because $\theta+\gamma<1$. With $u_i$ quadratic and single-peaked in $e_i$, an effort above $BR(\bar e_j)$, where $\bar e_j$ is the largest surviving effort of $j$, is strictly beaten by $BR(\bar e_j)$ against every surviving $e_j$, and symmetrically below $BR(\underline e_j)$; efforts in between are best responses and survive. So the survivors after round $k$ are $[L_k,H_k]$ with $L_{k+1}=\theta+\gamma L_k$, $H_{k+1}=\theta+\gamma H_k$, $L_0=0$, $H_0=1$, hence $H_k-L_k=\gamma^k\to0$ and both ends converge to the fixed point $\theta/(1-\gamma)$, the unique Nash equilibrium, but never in finitely many rounds. The second option stops after round one, the fourth ignores that $e<\theta$ is a best response to nothing, and $\theta/(1+\gamma)$ is the fixed point with strategic substitutes.
> Ref: Lecture 1 slides, "Iterated elimination of dominated strategies" (PDF pp. 52–54); Lecture 2 slides, "Nash equilibrium and IESDS" (PDF pp. 38–42); Tadelis (2013) §4.2.2 (Cournot by IESDS, pp. 65–67), Prop. 4.2 (p. 68)
> Similar: Simulados/quiz-lecture01-3-iesds (Cournot by IESDS, the strategic-substitutes case)

Q: Each of $n\ge2$ employees can report a server outage at private cost $c>0$; if at least one reports, every employee gets $b>c$, otherwise all get $0$, so a reporter nets $b-c$. In the symmetric mixed-strategy Nash equilibrium, what is the probability that nobody reports, and how does it move with $n$?
- $(c/b)^{n/(n-1)}$, which rises with $n$ toward $c/b$: each employee reports less often as the group grows, by more than enough to offset the extra potential reporters
- $(c/b)^{n}$, which falls with $n$ toward $0$: each employee keeps the same reporting probability $1-c/b$, so a larger group makes it more likely that someone reports
- $(1-c/b)^{n}$, which falls with $n$ toward $0$: indifference pins each employee's probability of staying silent at $1-c/b$, whatever the size of the group
- $(c/b)^{(n-1)/n}$, which falls with $n$ toward $c/b$: each employee reports less often as the group grows, but not by enough to offset the extra potential reporters
<!-- YW5zOjA= -->
> Let $p$ be each employee's reporting probability. Reporting pays $b-c$ for sure; staying silent pays $b$ times the probability that at least one of the other $n-1$ reports, $b[1-(1-p)^{n-1}]$. Indifference gives $(1-p)^{n-1}=c/b$, so nobody reports with probability $(1-p)^n=(c/b)^{n/(n-1)}$. Since $c/b<1$ and the exponent $n/(n-1)$ falls toward $1$, the probability rises toward $c/b$: larger groups are less likely to report at all. The second option forgets that the indifference condition involves the others' $n-1$ silences, so $p$ must fall with $n$; the last one inverts the exponent. Every pure equilibrium has exactly one reporter, and the mixed one is Pareto dominated by each of them.
> Ref: Lecture 2 slides, "Mixed-strategy Nash equilibrium" and "Principle of indifference: proof" (PDF pp. 96–101); Tadelis (2013) §6.2 (pp. 107–114)
> Similar: Listas/pratica-lecture-02 (mixed equilibria of symmetric games)

Q: A leader chooses output $q_1\ge0$; then $n\ge1$ followers observe $q_1$ and choose outputs simultaneously. Inverse demand is $P=a-bQ$, with $Q$ total output and $a,b>0$, and every firm has unit cost $c<a$. In the subgame-perfect equilibrium, what is the leader's output, and how does the price compare with the one of $n+1$ firms choosing outputs simultaneously?
- $q_1=(a-c)/((n+1)b)$, falling in $n$; the price equals the price of $n+1$ simultaneous firms, since the followers' best responses are the same Cournot best responses
- $q_1=(a-c)/(2b)$ for every $n$; the price is above the price of $n+1$ simultaneous firms, since the leader restricts its own output exactly as a monopolist would do
- $q_1=n(a-c)/(2(n+1)b)$, rising in $n$; the price is below the price of $n+1$ simultaneous firms, since the leader expands its output to crowd the followers out
- $q_1=(a-c)/(2b)$ for every $n$; the price is below the price of $n+1$ simultaneous firms, since commitment by the leader raises total output relative to Cournot
<!-- YW5zOjM= -->
> Backward induction. Given $q_1$, the $n$ followers play Cournot on the residual demand: each produces $(a-c-bq_1)/((n+1)b)$, so their total is $n(a-c-bq_1)/((n+1)b)$ and the price is $c+(a-c-bq_1)/(n+1)$. The leader maximises $q_1(a-c-bq_1)/(n+1)$, so $q_1=(a-c)/(2b)$ whatever $n$. The price is then $c+(a-c)/(2(n+1))$, below the Cournot price $c+(a-c)/(n+2)$ with $n+1$ firms, because $2(n+1)>n+2$ for $n\ge1$. Commitment lets the leader move along the followers' reaction, and it produces more than a Cournot firm; total output rises, so the second option gets the price comparison backwards, and the first ignores the leader's commitment.
> Ref: Lecture 3 slides, "Example 4: Stackelberg competition" (PDF p. 71); Tadelis (2013) §8.3.2 (pp. 160–163); Lecture 2 slides, "Cournot oligopoly with n firms" (PDF pp. 59–62)
> Similar: Listas/lista-reais-lectures-01-04, item 20 (Gibbons 2.6, one leader and two followers)
