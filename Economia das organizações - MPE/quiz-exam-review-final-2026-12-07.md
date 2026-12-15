---
quiz: "Final exam review (Dec 8) · Lectures 1–9 · 20 hard questions"
tags:
  static: "Static games: dominance, IESDS, Nash, Cournot"
  mixed: "Mixed strategies"
  spe: "Extensive form, SPE and commitment"
  rep: "Repeated games and collusion"
  barg: "Bargaining"
  bayes: "Bayesian games and adverse selection"
  pbe: "PBE and signaling"
  auct: "Auctions"
  mech: "Screening and mechanism design"
---

## static

Q: In a finite normal-form game, which statement about iterated elimination of strictly dominated strategies (IESDS) and Nash equilibrium is correct?
- Every profile that survives IESDS is a Nash equilibrium, so when several profiles survive, all of them are equilibria and only Pareto ranking can select among them
- Every Nash equilibrium survives IESDS, and if IESDS leaves exactly one profile, that profile is the game's unique Nash equilibrium
- A Nash equilibrium may use a strictly dominated strategy when the rival's choice makes it a best reply, so IESDS can delete equilibrium profiles
- Deleting weakly instead of strictly dominated strategies keeps every Nash equilibrium and, unlike IESDS, gives the same result whatever the order
<!-- YW5zOjE= -->
> A strictly dominated strategy is never a best reply to anything, so no equilibrium strategy is ever deleted: every Nash equilibrium survives IESDS. If only one profile survives, it must therefore be the only equilibrium (and it is one, since in a finite game a unique survivor is a Nash equilibrium). Survivors need not be equilibria: in Battle of the Sexes nothing is deleted, yet the mismatched profiles are not equilibria. Weak elimination is the one that can delete equilibria and depends on the order.
> Ref: Tadelis (2013), Ch. 4 (IESDS) and Ch. 5 (relation to Nash); theory note [[Listas/theory/concepts/C05-nash-equilibrium#Relation to dominance and IESDS|C05 · Relation to dominance and IESDS]]
> Similar: Tadelis 5.1 and MWG 8.D.2 (practice list L2, items 9 and 17)

Q: In a Cournot oligopoly, $n$ identical firms choose quantities $q_i\ge0$ simultaneously, inverse demand is $P=a-bQ$ with $Q=\sum_i q_i$, and each firm has constant marginal cost $c<a$. What are each firm's equilibrium quantity and the equilibrium price?
- $q^*=\dfrac{a-c}{2bn}$ and $P^*=\dfrac{a+c}{2}$, so total output always equals the monopoly output and is split evenly among the $n$ firms
- $q^*=\dfrac{a-c}{bn}$ and $P^*=c$, so price equals marginal cost for every $n\ge2$, as under Bertrand competition with identical costs
- $q^*=\dfrac{a-c}{b(n+1)}$ and $P^*=\dfrac{a+c}{n+1}$, so the markup over cost shrinks as the number of firms rises
- $q^*=\dfrac{a-c}{b(n+1)}$ and $P^*=\dfrac{a+nc}{n+1}$, so price falls toward $c$ as $n\to\infty$ and equals the monopoly price at $n=1$
<!-- YW5zOjM= -->
> Firm $i$ maximizes $(a-bq_i-bQ_{-i}-c)q_i$; the FOC gives $a-c-2bq_i-bQ_{-i}=0$. In a symmetric equilibrium $Q_{-i}=(n-1)q^*$, so $a-c=(n+1)bq^*$ and $q^*=\frac{a-c}{b(n+1)}$. Then $P^*=a-bnq^*=a-\frac{n(a-c)}{n+1}=\frac{a+nc}{n+1}$: at $n=1$ this is the monopoly price $\frac{a+c}{2}$, and it tends to $c$ as $n\to\infty$. The option with $\frac{a+c}{n+1}$ makes an algebra slip: it falls below $c$ for large $n$.
> Ref: Tadelis (2013), Ch. 5 (Cournot duopoly and its $n$-firm extension); theory note [[Listas/theory/concepts/C07-cournot#n firms and the competitive limit|C07 · n firms and the competitive limit]]
> Similar: Tadelis 5.8 (practice list L2, item 12)

## mixed

Q: In a $2\times2$ game with no pure-strategy equilibrium, player 1 chooses $T$ or $B$ and player 2 chooses $L$ or $R$. Player 2's payoffs are $u_2(T,L)=\alpha$, $u_2(B,R)=\beta$ and $u_2(T,R)=u_2(B,L)=0$, with $\alpha,\beta>0$. In the mixed equilibrium, with what probability $p$ does player 1 play $T$?
- $p=\dfrac{\beta}{\alpha+\beta}$, the value that makes player 2 indifferent between $L$ and $R$, whatever player 1's own payoffs are
- $p=\dfrac{\alpha}{\alpha+\beta}$, the value that makes player 2 indifferent between $L$ and $R$, whatever player 1's own payoffs are
- $p=\dfrac{\beta}{\alpha+\beta}$ only if player 1's payoffs are symmetric, since in general $p$ is set by player 1's own indifference condition
- $p=\tfrac12$, because with no pure equilibrium each player randomizes evenly to keep the opponent from exploiting any predictable bias
<!-- YW5zOjA= -->
> Player 1 mixes so that player 2 is indifferent: $L$ pays $p\alpha$ and $R$ pays $(1-p)\beta$, so $p\alpha=(1-p)\beta$ and $p=\frac{\beta}{\alpha+\beta}$. A player's own mixing probability is pinned down by the *opponent's* payoffs, never by their own. The $\frac{\alpha}{\alpha+\beta}$ option inverts the indifference condition: it would make $L$ more attractive the larger $\alpha$ is, the opposite of what keeps player 2 indifferent.
> Ref: Tadelis (2013), Ch. 6 (mixed-strategy equilibrium, indifference); theory note [[Listas/theory/concepts/C10-mixed-strategies#The indifference principle|C10 · The indifference principle]]
> Similar: Tadelis 6.1 and Gibbons 1.12 (practice list L2, items 7–8)

Q: In an inspection game, a worker chooses Work or Shirk and an inspector chooses Inspect or Not, simultaneously. A shirker who is inspected pays a fine $F>0$; inspecting costs the inspector $k>0$, and a shirker who goes undetected costs the inspector $L>k$. The unique equilibrium is mixed. What happens when $F$ rises?
- The probability of shirking falls, because a larger fine makes shirking less attractive, while the inspection probability stays where it was
- Both probabilities fall: the worker shirks less because of the fine, and the inspector, facing fewer shirkers, then inspects less often
- The inspection probability falls, because only it keeps the worker indifferent, while the probability of shirking stays where it was
- Nothing changes in either probability, because in a mixed equilibrium each player is indifferent and so ignores the size of the fine
<!-- YW5zOjI= -->
> The worker's indifference between Work and Shirk depends on the inspection probability times $F$, so a larger $F$ needs a *lower* inspection probability to keep the worker indifferent. The shirking probability is pinned down by the inspector's indifference, which involves only $k$ and $L$, so it does not move. This is the classic counter-intuitive result: raising the fine reduces monitoring, not shirking, in equilibrium.
> Ref: Tadelis (2013), Ch. 6; theory note [[Listas/theory/concepts/C10-mixed-strategies#Solving 2x2 games|C10 · Solving 2x2 games]]
> Similar: Mini case Lecture 3 (work or shirk), `Resolucao/mini-case-lecture-03.pdf`

## spe

Q: Which statement about finite extensive-form games of perfect information is correct?
- Each has a pure subgame-perfect equilibrium, found by backward induction, unique when no player is indifferent between two terminal nodes
- Each has a unique subgame-perfect equilibrium, which coincides with its unique Nash equilibrium because every information set is a singleton
- Some have no pure subgame-perfect equilibrium, as matching pennies played sequentially shows, so mixed strategies are needed there too
- In each, every Nash equilibrium is subgame perfect, since with perfect information no information set lies off the equilibrium path
<!-- YW5zOjA= -->
> Backward induction always works in a finite tree with singleton information sets and picks a pure action at each node: that is existence (Zermelo/Kuhn). Ties at some node can create several SPE, so uniqueness needs no indifference. Sequential matching pennies has a pure SPE: the second mover simply matches or mismatches. Nash equilibria with non-credible threats at off-path nodes are common in such games (entry deterrence), so not every Nash equilibrium is subgame perfect, and Nash equilibria are not unique either.
> Ref: Tadelis (2013), Ch. 7–8 (backward induction, Kuhn's theorem); theory note [[Listas/theory/concepts/C12-backward-induction-spe#Backward induction|C12 · Backward induction]]
> Similar: Tadelis 7.2 and 8.10 (practice lists L3–L4)

Q: Two firms face inverse demand $P=a-b(q_1+q_2)$ and constant marginal cost $c<a$. Firm 1 chooses $q_1$ first; firm 2 observes it and then chooses $q_2$. What are the subgame-perfect quantities?
- $q_1=\dfrac{a-c}{3b}$ and $q_2=\dfrac{a-c}{3b}$, because the follower's best response makes the order of moves irrelevant to the outcome
- $q_1=\dfrac{a-c}{4b}$ and $q_2=\dfrac{a-c}{2b}$, because the follower, seeing $q_1$, can always take the larger share of the market
- $q_1=\dfrac{a-c}{2b}$ and $q_2=\dfrac{a-c}{2b}$, because each firm produces the monopoly quantity it would choose if it were alone
- $q_1=\dfrac{a-c}{2b}$ and $q_2=\dfrac{a-c}{4b}$, so total output is larger and price lower than in the simultaneous Cournot game
<!-- YW5zOjM= -->
> Follower: $q_2=\frac{a-c-bq_1}{2b}$. Substituting into the leader's profit gives $\pi_1=q_1\big(a-c-bq_1\big)/2$, maximized at $q_1=\frac{a-c}{2b}$; then $q_2=\frac{a-c}{4b}$. Total output $\frac{3(a-c)}{4b}$ exceeds Cournot's $\frac{2(a-c)}{3b}$, so the price is lower; the leader earns more than in Cournot, the follower less (first-mover advantage with strategic substitutes).
> Ref: Tadelis (2013), Ch. 8 (Stackelberg); theory note [[Listas/theory/concepts/C13-commitment-stackelberg#Stackelberg leadership|C13 · Stackelberg leadership]]
> Similar: Muñoz-Garcia Ch. 4 Ex. 11 (practice list L4, item 4); PS 2, Question 5

Q: Why can a player in a sequential game be strictly better off if, before play starts, one of his own future actions is removed from his action set?
- Because fewer options always simplify the player's own optimization, so he avoids mistakes that he would otherwise make at later decision nodes
- Because removing an action he would take later, against his earlier interest, changes the rival's expectation and so the rival's best response
- Because a smaller action set lowers the number of subgames, so the game has fewer subgame-perfect equilibria among which the rival may coordinate
- Because the rival cannot observe the removal, so he keeps expecting the old action and the player can surprise him at the decisive node
<!-- YW5zOjE= -->
> In a single-person decision problem extra options never hurt. In a game, the value of commitment comes from what the *rival* expects: if the player would later choose an action that hurts him earlier (accommodate after entry, renegotiate, take the bailout), deleting that action makes the threat credible and changes the rival's best response. The removal must be observed, otherwise it cannot affect beliefs; it is not about simplifying one's own problem or counting subgames.
> Ref: Tadelis (2013), Ch. 8 (commitment, credibility); theory note [[Listas/theory/concepts/C13-commitment-stackelberg#Time inconsistency and tying hands|C13 · Time inconsistency and tying hands]]
> Similar: Brexit case, `Cases/Brexit/brexit-game.pdf`; Tadelis 8.13 (practice list L4, item 5)

## rep

Q: A prisoner's dilemma is repeated infinitely with common discount factor $\delta$. Stage payoffs are $R$ when both cooperate, $T$ to a defector facing a cooperator and $P$ when both defect, with $T>R>P$. For which $\delta$ is mutual cooperation sustained by grim trigger strategies in a subgame-perfect equilibrium?
- $\delta\ge\dfrac{T-R}{R-P}$, comparing the one-period gain from defecting with the per-period loss once cooperation breaks down
- $\delta\ge\dfrac{R-P}{T-P}$, comparing the per-period gain from cooperating with the total spread between temptation and punishment payoffs
- $\delta\ge\dfrac{T-R}{T-P}$, comparing the one-period gain from defecting with the spread between temptation and punishment payoffs
- $\delta\ge\dfrac{T-P}{T-R}$, comparing the spread between temptation and punishment payoffs with the one-period gain from defecting
<!-- YW5zOjI= -->
> Cooperating forever gives $\frac{R}{1-\delta}$; defecting once gives $T+\frac{\delta P}{1-\delta}$. Multiply by $1-\delta>0$: $R\ge(1-\delta)T+\delta P$, i.e. $\delta(T-P)\ge T-R$, so $\delta\ge\frac{T-R}{T-P}$. Punishment (mutual defection forever) is a stage equilibrium, so it is credible. The $\frac{T-R}{R-P}$ option divides by the wrong spread (it can exceed 1, and then no $\delta$ works), $\frac{R-P}{T-P}$ is one minus the right threshold, and the last option always exceeds 1.
> Ref: Tadelis (2013), Ch. 10 (grim trigger, critical discount factor); theory note [[Listas/theory/concepts/C17-infinitely-repeated#The critical discount factor|C17 · The critical discount factor]]
> Similar: Tadelis 10.3 (practice list L5); PS 3, Question 1

Q: $n$ identical firms with constant marginal cost play an infinitely repeated Bertrand game with discount factor $\delta$. They collude on the monopoly price, splitting the monopoly profit $\pi^m$ equally, and revert forever to pricing at marginal cost after any deviation. What is the critical discount factor, and how does it move with $n$?
- $\delta^*=\dfrac{1}{n}$, which falls as $n$ grows, because each firm's share of the cartel profit becomes a smaller prize worth deviating for
- $\delta^*=\dfrac{n-1}{n+1}$, which rises with $n$, because the deviation profit grows with the number of rivals whose customers are captured
- $\delta^*=\tfrac12$ for every $n$, because with Bertrand reversion the punishment profit is zero whatever the number of firms in the market
- $\delta^*=1-\dfrac{1}{n}$, which rises with $n$, because a deviator captures the whole market while its collusive share shrinks
<!-- YW5zOjM= -->
> Colluding gives $\frac{\pi^m/n}{1-\delta}$; undercutting slightly gives almost $\pi^m$ once, then zero forever. So $\frac{\pi^m}{n(1-\delta)}\ge\pi^m$, i.e. $\delta\ge1-\frac1n$. With two firms this is $\tfrac12$; more firms make collusion harder, since the gain from deviating (the whole market) stays the same while the collusive share shrinks.
> Ref: Tadelis (2013), Ch. 10; Cabral (2017), Ch. 9 (collusion); theory note [[Listas/theory/concepts/C18-collusion#Bertrand collusion|C18 · Bertrand collusion]]
> Similar: Cabral 9.1 (practice list L6, item 2)

Q: A stage game with two pure Nash equilibria, one Pareto-better than the other, is repeated a finite number $T\ge2$ of times. Which statement about subgame-perfect equilibria is correct?
- Early periods can sustain a non-equilibrium profile if the deviation gain is below the gap between the good and bad stage equilibria played later
- The backward-induction argument for the finitely repeated prisoner's dilemma applies, so only stage-equilibrium profiles can be played in every period
- Profiles outside the stage equilibria can be sustained only if the horizon is infinite, since in the last period no future remains to reward cooperation
- Any sequence of stage equilibria is subgame perfect, but cooperation outside them requires discount factors close to one in every period
<!-- YW5zOjA= -->
> Unraveling needs a *unique* stage equilibrium: then the last period's play is fixed and so on backward. With two stage equilibria, the last period can be used as carrot (good equilibrium) or stick (bad one), conditional on history, so earlier non-equilibrium play is supported when the deviation gain is smaller than the (discounted) carrot-minus-stick difference. Sequences of stage equilibria are subgame perfect too, but they are not the only ones, and no patience requirement is needed beyond the incentive inequality.
> Ref: Tadelis (2013), Ch. 9 (multistage games, carrot and stick); theory note [[Listas/theory/concepts/C16-finitely-repeated#Multiple stage equilibria and rewards|C16 · Multiple stage equilibria and rewards]]
> Similar: Tadelis 9.1 and 9.4 (practice list L5)

## barg

Q: In Rubinstein's infinite-horizon alternating-offers game over a surplus of 1, player 1 proposes first and the players' discount factors are $\delta_1$ and $\delta_2$ in $(0,1)$. What share does player 1 receive in the unique subgame-perfect equilibrium?
- $\dfrac{1-\delta_1}{1-\delta_1\delta_2}$, which rises with player 1's own patience $\delta_1$ and does not depend on how the rounds alternate
- $\dfrac{1}{1+\delta_2}$, which depends only on the responder's patience and equals $\tfrac{1}{1+\delta}$ when both players discount equally
- $\dfrac{1-\delta_2}{1-\delta_1\delta_2}$, rising with $\delta_1$, falling with $\delta_2$, and tending to $\tfrac12$ as both approach one together
- $\dfrac{\delta_2(1-\delta_1)}{1-\delta_1\delta_2}$, which is the proposer's share because the responder must be paid what he could get next round
<!-- YW5zOjI= -->
> Stationarity: player 1 offers player 2 exactly $\delta_2$ times what player 2 gets as proposer, $y$; player 2 offers player 1 $\delta_1x$. So $x=1-\delta_2y$ and $y=1-\delta_1x$, giving $x=1-\delta_2+\delta_1\delta_2x$ and $x=\frac{1-\delta_2}{1-\delta_1\delta_2}$. A more patient player 1 (larger $\delta_1$) gets more, a more patient rival (larger $\delta_2$) less. The last option is player 2's share; the first swaps the roles of $\delta_1$ and $\delta_2$.
> Ref: Tadelis (2013), Ch. 11 (Rubinstein bargaining); theory note [[Listas/theory/concepts/C15-bargaining#Infinite alternating offers|C15 · Infinite alternating offers]]
> Similar: Tadelis 11.5 (practice list L6, item 12)

Q: In the ultimatum game over a surplus of 1, the proposer may offer any amount $x\in[0,1]$ and the responder accepts or rejects. Why is the only subgame-perfect equilibrium the one in which the proposer offers $0$ and the responder accepts every offer?
- Because a responder who rejected the zero offer would be playing a weakly dominated strategy, and weakly dominated strategies are excluded by the definition of SPE
- Because if the responder rejected zero, the proposer would want the smallest positive offer, which does not exist, so no subgame-perfect equilibrium would exist
- Because the proposer moves first, and in every finite game of perfect information the first mover captures the whole surplus in equilibrium
- Because accepting zero is the responder's unique best response at that node, as rejecting gives a strictly lower payoff than accepting
<!-- YW5zOjE= -->
> At $x=0$ the responder is indifferent, so both accepting and rejecting are best responses there. If she rejected $0$ (and accepted every $x>0$), the proposer's payoff $1-x$ on $(0,1]$ would have no maximum, so the proposer would have no best response: no SPE. Hence the responder must accept $0$ and the proposer offers it. SPE does not exclude weakly dominated strategies by definition, and first movers do not always capture everything.
> Ref: Tadelis (2013), Ch. 11 (ultimatum game); theory note [[Listas/theory/concepts/C12-backward-induction-spe#Existence of an optimum and tie-breaking|C12 · Existence of an optimum and tie-breaking]]
> Similar: Tadelis 8.13 and 11.1 (practice lists L4 and L6)

## bayes

Q: Two firms play Cournot with inverse demand $P=a-q_1-q_2$. Firm 1's marginal cost $c$ is common knowledge; firm 2's is privately known, $c_H$ with probability $\theta$ and $c_L<c_H$ otherwise. In the Bayesian Nash equilibrium, how much more does firm 2's low-cost type produce than its high-cost type?
- $\dfrac{c_H-c_L}{2}$, because both types best-respond to the same quantity of firm 1, which cannot condition on firm 2's cost
- $\dfrac{c_H-c_L}{3}$, as in complete-information Cournot, where a cost difference moves a firm's own equilibrium quantity by one third of it
- $\theta\,\dfrac{c_H-c_L}{2}$, because firm 2's choice is weighted by the probability that firm 1 assigns to the high-cost type
- $c_H-c_L$, because each type of firm 2 sets price equal to its own marginal cost, so quantities differ one for one with the costs
<!-- YW5zOjA= -->
> Type $j$ of firm 2 knows its cost and maximizes $(a-q_1-q_2-c_j)q_2$, so $q_2(c_j)=\frac{a-c_j-q_1}{2}$. Firm 1's quantity is a single number (it cannot condition on firm 2's type), so the difference is $\frac{c_H-c_L}{2}$. The one-third effect of complete information arises because there firm 1 adjusts to firm 2's known cost; here it cannot. $\theta$ enters firm 1's best response (through $E[q_2]$), not this difference.
> Ref: Tadelis (2013), Ch. 12; Gibbons (1992), §3.1 (Cournot with asymmetric information); theory note [[Listas/theory/concepts/C20-bayesian-games#Cournot with private information|C20 · Cournot with private information]]
> Similar: Gibbons 3.3 (practice list L7, item 10)

Q: Used cars have quality $q$ uniform on $[0,1]$, known only to sellers. A seller values a car at $q$ and a buyer at $kq$, with $k>1$. Buyers are competitive and pay the expected value of the cars offered at the going price. For which $k$ does the market unravel, so that no car of positive quality is traded?
- For $k<\tfrac32$, because below that factor the buyers' gains from trade are too small to compensate the risk of buying a car of unknown quality
- For no $k>1$, because the buyer values every car more than its seller, so the efficient trades always take place at some price
- For $k>2$, because buyers then value cars so highly that sellers raise prices above any level the buyers are willing to pay
- For $k<2$, because at any price $p$ the cars offered average $p/2$, worth $kp/2<p$ to buyers, so the price cannot be sustained
<!-- YW5zOjM= -->
> At price $p$, only sellers with $q\le p$ sell, so the average quality offered is $p/2$ and a buyer values it at $kp/2$. A price is sustainable only if $kp/2\ge p$, i.e. $k\ge2$; for $k<2$ every positive price exceeds the value of what is offered, and the market collapses although every trade would be efficient. This is Akerlof's unraveling: hidden quality, not small gains, breaks the market.
> Ref: Tadelis (2013), Ch. 12 (adverse selection); theory note [[Listas/theory/concepts/C22-adverse-selection#Unraveling with continuous quality|C22 · Unraveling with continuous quality]]
> Similar: Tadelis 12.5 and 12.6 (practice list L7, items 13–14)

## pbe

Q: In a signaling game with two sender types and two messages $m_1$ and $m_2$, consider a pooling profile in which both types send $m_1$. Which statement about the receiver's belief $\mu$ after $m_2$ in a perfect Bayesian equilibrium is correct?
- $\mu$ must equal the prior, because when no type sends $m_2$ Bayes' rule applied to the zero probabilities returns the prior unchanged
- $m_2$ is never sent, so Bayes' rule places no restriction on $\mu$; any belief whose best reply makes $m_2$ unprofitable for both types supports the pooling
- $\mu$ must put probability one on the type that gains more from deviating, because sequential rationality requires the worst-case belief off the path
- No belief is needed after $m_2$, because a perfect Bayesian equilibrium only restricts behavior at information sets reached on the equilibrium path
<!-- YW5zOjE= -->
> Bayes' rule is $\mu=\frac{\Pr(m_2\mid t)\Pr(t)}{\Pr(m_2)}$ and $\Pr(m_2)=0$ on a pooling path, so it is undefined (0/0), not equal to the prior. PBE still requires a belief at every information set and a sequentially rational reply to it, so off-path beliefs matter: any belief that deters both types works. Refinements such as the intuitive criterion restrict these free beliefs, for instance by ruling out putting weight on a type for which $m_2$ is equilibrium-dominated.
> Ref: Tadelis (2013), Ch. 15–16 (PBE, signaling); theory note [[Listas/theory/concepts/C23-pbe#Off-path beliefs|C23 · Off-path beliefs]]
> Similar: Tadelis 15.3 and Gibbons 4.1 (practice list L8)

Q: In a Spence education model, a worker's productivity is $\theta_H$ or $\theta_L$ with $\theta_H>\theta_L>0$; education $e\ge0$ is unproductive and costs type $\theta$ the amount $e/\theta$; competitive firms pay the expected productivity given $e$. In a separating equilibrium the low type chooses $e=0$. Which level of education for the high type survives the intuitive criterion?
- $e=\theta_H(\theta_H-\theta_L)$, the highest level the high type is willing to pay for, since higher signals are more convincing to the firms
- $e=\dfrac{\theta_H-\theta_L}{\theta_H}$, the level at which the high type's cost of education equals the wage gain divided by its own productivity
- $e=\theta_L(\theta_H-\theta_L)$, the lowest level the low type will not imitate, since any more education wastes resources without improving separation
- $e=\dfrac{\theta_H-\theta_L}{\theta_L}$, the level at which the low type's cost of education equals the wage gain divided by its own productivity
<!-- YW5zOjI= -->
> Separation needs the low type not to imitate, $\theta_L\ge\theta_H-e/\theta_L$, i.e. $e\ge\theta_L(\theta_H-\theta_L)$, and the high type to want to signal, $\theta_H-e/\theta_H\ge\theta_L$, i.e. $e\le\theta_H(\theta_H-\theta_L)$. Every $e$ in that interval is a separating PBE; the intuitive criterion removes all but the cheapest, $e=\theta_L(\theta_H-\theta_L)$ (the Riley outcome), because any $e$ above it would never be chosen by the low type, so firms should infer the high type. The two fraction options divide where the cost function multiplies.
> Ref: Tadelis (2013), Ch. 16 (education signaling, intuitive criterion); theory note [[Listas/theory/concepts/C24-signaling#Education signaling|C24 · Education signaling]]
> Similar: Tadelis 16.4 and MWG 13.C.5 (practice list L8)

## auct

Q: $n$ risk-neutral bidders have private values drawn independently from the uniform distribution on $[0,1]$. What is the seller's expected revenue in the symmetric equilibrium of the first-price and of the second-price sealed-bid auction?
- $\dfrac{n-1}{n+1}$ in both, the expected second-highest value, as revenue equivalence predicts for these two standard formats
- $\dfrac{n-1}{n}$ in the first-price and $\dfrac{n-1}{n+1}$ in the second-price auction, since a first-price winner pays its own higher bid
- $\dfrac{n}{n+1}$ in both, the expected highest value, since in each format the bidder with the highest value wins the object
- $\dfrac{n-1}{n+1}$ in the first-price and $\dfrac{n}{n+1}$ in the second-price auction, since first-price bidders shade their bids
<!-- YW5zOjA= -->
> Second price: the winner pays the second-highest value, whose expectation for $n$ uniform draws is $\frac{n-1}{n+1}$. First price: each bids $\frac{n-1}{n}v$, so revenue is $\frac{n-1}{n}$ times the expected highest value $\frac{n}{n+1}$, again $\frac{n-1}{n+1}$. Equality is revenue equivalence (same allocation, lowest type pays zero). $\frac{n-1}{n}$ is the bid factor, not revenue; $\frac{n}{n+1}$ is the expected highest value, which no format extracts with private values.
> Ref: Tadelis (2013), Ch. 13 (first-price equilibrium, revenue equivalence); theory note [[Listas/theory/concepts/C21-auctions#Revenue equivalence and expected revenue|C21 · Revenue equivalence and expected revenue]]
> Similar: Gibbons 3.6 and Tadelis 13.9 (practice list L7)

Q: In a second-price auction with $n$ bidders whose private values are independent and uniform on $[0,1]$, the seller values the object at zero and may set a reserve price $r$. Which statement about the revenue-maximizing reserve is correct?
- The optimal reserve is zero, because revenue equivalence implies that any two auctions allocating to the highest bidder yield the same expected revenue
- The optimal reserve equals the expected second-highest value, $\frac{n-1}{n+1}$, so it rises with $n$ and converges to the highest possible value
- A reserve can raise revenue only in a first-price auction, because in a second-price auction bidding one's value makes the reserve irrelevant to payments
- The optimal reserve is $\tfrac12$ whatever $n$ is; it raises expected revenue but sometimes leaves the object unsold to a bidder who values it
<!-- YW5zOjM= -->
> With a reserve $r$, bidding one's value stays weakly dominant, and the winner pays $\max(r,\text{second-highest bid})$. Revenue equivalence compares mechanisms with the *same* allocation; a reserve changes the allocation (no sale when all values are below $r$), so it can raise revenue. The optimal reserve solves $r-\frac{1-F(r)}{f(r)}=0$, i.e. $r=\tfrac12$ for the uniform, independent of $n$. The cost is inefficiency: a bidder with value in $(0,\tfrac12)$ may go unserved.
> Ref: Tadelis (2013), Ch. 13; theory note [[Listas/theory/concepts/C21-auctions#Reserve prices|C21 · Reserve prices]]
> Similar: Tadelis 13.3 (practice list L7, item 17)

## mech

Q: A monopolist sells quality-differentiated versions to two consumer types, $\theta_H>\theta_L$, that it cannot tell apart, and offers a menu of (quality, price) pairs. In the profit-maximizing menu, which statement is correct?
- The high type's participation constraint and the low type's incentive constraint bind, so the low type earns an information rent
- Both types get their efficient qualities and pay their full willingness to pay, because the menu lets each type sort itself
- Low-type participation and high-type incentive constraints bind; the high type gets efficient quality, the low type a lower one
- Both incentive constraints bind, so each type is indifferent between the two bundles and the menu offers a single quality at two prices
<!-- YW5zOjI= -->
> The high type can always mimic the low type, so the binding constraints are IR for the low type (its surplus is zero) and IC for the high type (it gets an information rent equal to what it would earn buying the low bundle). The rent grows with the low type's quality, so the seller distorts that quality downward; the high type's quality is efficient ("no distortion at the top"). If the high type is numerous enough, excluding the low type altogether can be optimal.
> Ref: Cabral (2017), Ch. 6 (versioning); Tadelis (2013), Ch. 14 (screening); theory note [[Listas/theory/concepts/C25-screening#Which constraints bind|C25 · Which constraints bind]]
> Similar: Cabral 6.11 and 6.14 (practice list L9, items 4–5)

Q: In the pivot (Vickrey–Clarke–Groves) mechanism for deciding whether to undertake a public project, each agent reports a valuation and pays the externality its report imposes on the others. Which statement is correct?
- Truthful reporting is a Bayesian Nash equilibrium but not a dominant strategy, since it depends on beliefs about the other agents' valuations
- Truthful reporting is weakly dominant and the efficient decision is taken, but the payments do not in general balance the budget
- Truthful reporting is weakly dominant, and the payments balance the budget, so the mechanism solves the free-rider problem at no cost
- Truthful reporting is strictly dominant for every agent, so the mechanism is efficient, budget-balanced and individually rational
<!-- YW5zOjE= -->
> Under VCG each agent's payoff equals the total surplus (its own value plus others' reported values) minus a term it cannot affect, so reporting the truth maximizes it whatever the others report: weak, not strict, dominance (a non-pivotal agent is indifferent among many reports). The decision is efficient, but the pivot payments are collected and not redistributed, so the budget is not balanced; Myerson–Satterthwaite shows that efficiency, incentive compatibility, individual rationality and budget balance cannot all hold in general.
> Ref: Tadelis (2013), Ch. 14; MWG §23.C; theory note [[Listas/theory/concepts/C26-mechanism-design#VCG and the pivot mechanism|C26 · VCG and the pivot mechanism]]
> Similar: MWG 23.B.2 and 23.B.4 (practice list L9, items 6 and 10)
