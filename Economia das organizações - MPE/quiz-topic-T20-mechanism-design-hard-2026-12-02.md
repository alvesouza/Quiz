---
quiz: "Topic T20 · Mechanism design and screening — hard conceptual quiz (10 questions; Lecture 9 slides, Tadelis Ch. 14, MWG §14.C and §23.B, Cabral §6.2–6.3)"
tags:
  rpt: "What the revelation principle does and does not say"
  vcgt: "Efficiency, budget balance and dominant strategies"
  scrt: "Screening traps: binding constraints, distortion and rent"
  apps: "Cross-model traps: versioning, tariffs, bilateral trade"
---

## rpt

Q: A designer finds that in the direct revelation mechanism for her choice rule $f$ (players announce types, the outcome is $f$ of the announcements) truth-telling is not a Bayesian Nash equilibrium. A consultant offers an elaborate indirect mechanism, with rich message spaces and several rounds, that he claims implements $f$ in Bayesian Nash equilibrium. What follows?
- The claim is false: if the indirect mechanism implemented $f$ in some BNE, feeding reports into those equilibrium strategies would make truth a BNE of the direct mechanism
- The claim may hold: indirect mechanisms have richer action sets, so they can deter lies that a direct mechanism cannot, which is why real auctions ask for bids rather than reports
- The claim may hold if the mechanism is dynamic: the revelation principle is a result about one-shot games, and multi-round mechanisms can implement more than static ones
- The claim is false only if $f$ is ex post efficient: for inefficient rules the designer can use indirect mechanisms that burn money to buy truthful behavior from the players
<!-- YW5zOjA= -->
> This is the contrapositive of the revelation principle (Prop. 14.1): implementable in BNE implies truthfully implementable. The proof composes the outcome function with the equilibrium strategies, $g(s^*(\hat\theta)) = f(\hat\theta)$, whatever the form of the original game, so richer messages or several rounds cannot help. Real auctions use bids for practical reasons, not because they implement more. Efficiency of $f$ plays no role in the argument.
> Ref: Lecture 9 slides 22–23; Tadelis (2013), §14.2, Prop. 14.1 and the "computer program" argument (pp. 293–294)
> Similar: lista-reais-lecture-09, item 6 (MWG 23.B.2: a rule that no mechanism can implement)

Q: A choice rule $f$ is implemented in Bayesian Nash equilibrium by some mechanism. Which reading of the revelation principle is correct?
- It guarantees that players report their types truthfully in any mechanism that implements $f$, so that bids in a first-price auction equal the bidders' values in equilibrium
- It guarantees that the direct mechanism for an implementable $f$ has truth-telling as its unique equilibrium, so a designer using it never faces any unwanted equilibrium
- It lets the designer restrict the search to IC direct mechanisms without loss, but the truthful equilibrium may coexist with other, unwanted equilibria of the direct mechanism
- It shows that every choice rule becomes implementable once transfers are allowed, since quasilinear money can always compensate a player for revealing her type
<!-- YW5zOjI= -->
> The principle is a statement about the existence of a truthful equilibrium (partial implementation); it says nothing about other equilibria, as Tadelis's majority-voting remark shows. In an indirect mechanism players play $s_i^*(\theta_i)$, which need not be their type: first-price bids are shaded. And not every rule is implementable even with money: MWG 23.B.2's split-the-difference rule is not, because the buyer understates his value.
> Ref: Tadelis (2013), Remark on partial implementation (p. 292), Prop. 14.1 (p. 293); MWG (1995), Example 23.B.5 (first-price auction) and Exercise 23.B.2 (p. 918)
> Similar: lista-reais-lecture-09, items 6 and 10 (MWG 23.B.2, 23.B.4)

Q: A monopolist chooses a menu $\{(q_L,p_L),(q_H,p_H)\}$ for a buyer of private type $\theta \in \{\theta_L,\theta_H\}$ with payoff $\theta q - p$. A student argues: "By the revelation principle IR is redundant, because a type who dislikes her item can always report the other type." What is wrong with the argument?
- Nothing is wrong: reporting the other type always yields at least zero, since in an IC menu every item is priced at or below its value to every type of buyer
- Reporting another type only compares items within the menu; walking away with zero is a further option, so IR must be imposed separately, and IRL binds at the optimum
- IR concerns the seller, not the buyer: it requires $p_\theta \ge c(q_\theta)$ for each item, which no report by the buyer can secure on its own, so IC cannot replace it
- IR is an ex-ante constraint: the buyer decides to participate before learning her type, so only the payoff averaged over types must be non-negative, not each one
<!-- YW5zOjE= -->
> IC constrains the comparison between items; IR constrains each item against the outside option (zero). A menu with both items overpriced can be IC and violate IR. At the optimum IRL binds, which is why the low type's surplus is fully extracted. The first option is false: the high item is priced above the low type's value of it whenever ICL is slack. IR is the buyer's participation, imposed type by type at the interim stage.
> Ref: Lecture 9 slides 23 and 28–30
> Similar: lista-reais-lecture-09, items 3–4 (Cabral 6.10–6.11)

## vcgt

Q: With quasilinear payoffs, Clarke's pivotal mechanism implements the surplus-maximizing decision $x^*$ in dominant strategies using $m_i(\hat\theta) = \sum_{j \neq i} u_j(x^*(\hat\theta), \hat\theta_j) - \max_{x} \sum_{j \neq i} u_j(x, \hat\theta_j)$. Which statement about its transfers is correct?
- They balance exactly, $\sum_i m_i(\hat\theta) = 0$, since each pivotal player's payment is handed to the players whose surplus he displaced, which keeps the outcome efficient
- They can be positive in sum, $\sum_i m_i(\hat\theta) > 0$, so the designer has to inject money, which is why Tadelis only treats settings in which a sponsor subsidizes the mechanism
- They are zero for every player, $m_i(\hat\theta) = 0$, whenever all players report truthfully, since the externality term vanishes once every announcement is correct
- They are non-positive, $m_i(\hat\theta) \le 0$ for each $i$, so $\sum_i m_i \le 0$ is met, but the money the designer keeps means budget balance fails in general
<!-- YW5zOjM= -->
> The second term is a maximum over $x$ of the very sum evaluated at $x^*$ in the first term, so each $m_i \le 0$: the pivotal mechanism collects money and satisfies Tadelis's self-financing condition. But collected money is not returned, so exact balance, which MWG's ex post efficiency requires, fails in general (in the auction it goes to the seller). The payment is not redistributed to anyone; truth-telling does not make transfers vanish (the winner of the auction pays the second-highest value).
> Ref: Tadelis (2013), §14.1.2 (p. 290) and §14.3.2, pivotal mechanism (pp. 298–299); MWG (1995), Example 23.B.4 (pp. 862–863)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3)

Q: In a VCG mechanism player $i$ receives $m_i(\hat\theta) = \sum_{j \neq i} u_j(x^*(\hat\theta), \hat\theta_j) + h_i(\hat\theta_{-i})$, where $x^*(\hat\theta)$ maximizes reported total surplus. Player $i$ expects the others to misreport. Is truth still optimal for him?
- Yes: $m_i$ uses the others' announced types, so $i$ maximizes $u_i(x^*(\hat\theta),\theta_i) + \sum_{j \neq i} u_j(x^*(\hat\theta),\hat\theta_j)$, which truth does
- No: truth is optimal only in the Bayesian Nash equilibrium in which the others tell the truth, since $x^*$ maximizes surplus at true types and lies distort it
- Yes, but only weakly: when the others lie his report can no longer change $x^*(\hat\theta)$, so every report gives him the same payoff and truth is merely one option
- No: $h_i(\hat\theta_{-i})$ moves with the others' lies, so $i$ must shade his report to offset them, which is why VCG needs a correct common prior over types
<!-- YW5zOjA= -->
> Tadelis stresses that the transfer is computed "as if" the others tell the truth, whether or not they do. Given any $\hat\theta_{-i}$, $i$ faces the problem of choosing $x$ to maximize $u_i(x,\theta_i) + \sum_{j\neq i} u_j(x,\hat\theta_j)$, solved by announcing $\theta_i$: truth is dominant, not just a best reply to truthful rivals, and needs no prior. His report still moves $x^*$; $h_i$ does not depend on his report, so it cannot affect his choice.
> Ref: Tadelis (2013), §14.3.2, Prop. 14.3 and discussion (pp. 297–298)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3: truthful bidding is weakly dominant against any rival bids)

Q: With quasilinear payoffs, an alternative is Pareto optimal iff it maximizes $\sum_i u_i(x,\theta_i)$, so transfers are a "wash" for efficiency. A student concludes that the designer of a first-best rule $x^*(\cdot)$ should set every $m_i \equiv 0$ and avoid moving money. Why does this fail?
- It does not fail: with $m_i \equiv 0$ the direct mechanism for $x^*$ is truthful, since each player gains from the surplus-maximizing choice and therefore wants it chosen
- It fails because Pareto optimality itself requires transfers: without them $x^*$ is no longer the sum-maximizing alternative, since money is part of each player's value
- It fails because with $m_i \equiv 0$ each player reports so as to steer $x$ toward $\max_x u_i(x,\theta_i)$, ignoring the externality on others, so truth is not an equilibrium
- It fails because with $m_i \equiv 0$ the self-financing condition is violated: $\sum_i m_i \le 0$ requires the designer to collect at least something from some player
<!-- YW5zOjI= -->
> Transfers do not matter for which $x$ is efficient (Prop. 14.2), but they matter for incentives. With no transfers each player's report pursues his own $u_i$, not the sum; this is the externality problem VCG solves by making $i$ internalize $\sum_{j\neq i} u_j$. $x^*$ maximizes the sum of the $u_i$ with or without money; zero transfers satisfy $\sum_i m_i \le 0$ trivially.
> Ref: Tadelis (2013), §14.3.2, Prop. 14.2 and the discussion of $m_i \equiv 0$ (pp. 296–297)
> Similar: lista-reais-lecture-09, item 1 (Tadelis 14.1: a rule without transfers that a type wants to lie about)

## scrt

Q: Take the slides' screening example, $c(q) = q^2/2$, $\theta_L = 1$, $\theta_H = 2$, buyer payoff $\theta q - p$, and let the two types be equally likely, $\alpha_H = \alpha_L = 1/2$. What is the optimal menu?
- The complete-information quantities $q_L = 1$, $q_H = 2$ with $p_L = 1$ and $p_H = 3$ to restore ICH, since with equal shares no distortion of $q_L$ is worth its cost
- The low type is shut out ($q_L = 0$) and the high type gets $(q_H,p_H) = (2,4)$, since the virtual value $\theta_L - \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L)$ is zero
- The pair $(q_L,p_L) = (\frac12,\frac12)$ and $(q_H,p_H) = (2,\frac72)$, since with equal shares the low type's quantity is cut to half of its efficient level
- A pooling contract $(q,p) = (1,1)$ for both types, since with equal shares the monopolist cannot separate them and so serves both at the low type's terms
<!-- YW5zOjE= -->
> $q_L^* = \max\{0, 1 - 1 \cdot (2 - 1)\} = 0$: the low type is excluded exactly at the threshold $\alpha_H = \theta_L/\theta_H = 1/2$, and the high type gets her complete-information offer, profit $\frac12(4 - 2) = 1$. The alternatives earn less: the efficient-$q_L$ menu with $p_H = 3$ gives $3/4$; the menu $(\frac12,\frac12), (2,\frac72)$, optimal when $\alpha_H = 1/3$, gives $15/16$; pooling at $(1,1)$ gives $1/2$. The slides' own numbers, used with equal shares, give no screening at all.
> Ref: Lecture 9 slides 27 and 31–32
> Similar: lista-reais-lecture-09, items 4 and 9 (Cabral 6.11(c); MWG 14.C.7(d), exclusion)

Q: In the two-type screening problem (menu $\{(q_L,p_L),(q_H,p_H)\}$, payoff $\theta q - p$, $\theta_L < \theta_H$), the monopolist solves using only IRL and ICH and ignores ICL. Why is that legitimate, and when would the shortcut need care?
- Because ICL is implied by IRL alone, so it can be ignored whatever the quantities; the shortcut never needs care, which is why only IRL and ICH enter the reduced problem
- Because the low type always prefers the cheaper item, so ICL is slack by construction; the shortcut needs care only when $p_H < p_L$, which no monopolist would choose
- Because ICL binds at the optimum and can be substituted into the objective; the shortcut needs care when $\alpha_H$ is small, since ICH then becomes the slack constraint
- Because with IRL and ICH binding, ICL holds iff $q_H \ge q_L$; the relaxed FOCs deliver $q_H \ge q_L$, but if they did not, monotonicity would have to be imposed
<!-- YW5zOjM= -->
> Part 3 of the slides' proposition: given IRL and ICH with equality, ICL is equivalent to $q_H \ge q_L$. The unconstrained FOCs give $c'(q_H) = \theta_H > \theta_L - \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L) = c'(q_L)$, so monotonicity holds and "ignoring the constraint was fine". With other primitives (e.g. more types and irregular distributions) the relaxed solution can violate monotonicity and must be fixed. IRL does not imply ICL; the low type does not simply prefer the cheaper item (the larger item could be a bargain); ICL is slack, not binding, when $q_H > q_L$.
> Ref: Lecture 9 slides 30–31
> Similar: lista-reais-lecture-09, item 9 (MWG 14.C.7(d))

Q: Compare the high type's position under the optimal screening menu (payoff $\theta q - p$, $\theta_L < \theta_H$, convex cost $c$, low type served) with her position under complete information. Which statement is correct?
- Same quantity, $c'(q_H) = \theta_H$, but a lower price, so she earns the rent $(\theta_H - \theta_L) q_L$, not zero; efficiency at the top is not extraction at the top
- Lower quantity and lower price, since the monopolist distorts both quantities so that each item tempts the other type a little less, and the rent compensates her for the loss
- Same quantity and the same price $\theta_H q_H$, since no distortion at the top means the high type is treated exactly as under complete information, rent included
- Higher quantity and higher price, since the monopolist pushes the high type above $c'(q_H) = \theta_H$ to widen the gap between the items and so deter her mimicking
<!-- YW5zOjA= -->
> No distortion at the top is about the quantity: $q_H$ solves $\theta_H = c'(q_H)$ in both regimes. The price is not the same: $p_H = \theta_H q_H - (\theta_H - \theta_L) q_L$, lower by exactly the information rent, which is zero only if the low type is excluded. Only the low type's quantity is distorted, and downward; pushing $q_H$ above the efficient level would lower surplus without lowering the rent, which does not depend on $q_H$.
> Ref: Lecture 9 slides 26 and 31–32
> Similar: lista-reais-lecture-09, item 8 (Cabral 6.15: the high-demand type pays marginal cost and keeps a rent of $1/8$)

## apps

Q: Which of the following claims, each a classic exam trap from the Lecture 9 applications, is actually true?
- Each extra pricing instrument raises total surplus as well as profit, since a seller who can replicate the previous scheme only adds options that consumers can always refuse
- A trading rule that loses efficient trades cannot be truthfully implemented, since a trader who expects to miss a profitable trade will misreport to make the trade happen
- Making the low version better can lower the seller's profit, since it raises the high type's value of that version and so the rent needed to keep her on the top item
- Degrading the low version pays only when degradation saves production cost, since otherwise the seller gives up revenue from the low type and gains nothing in return
<!-- YW5zOjI= -->
> In SpokenWord the intermediate version (worth 200 to professionals) forces a rent of $200 - 75 = 125$, and its menu earns 350 million against 450 million with the scaled-down version. The others are false: in Cabral 6.15 total surplus falls from $45/64$ to $11/16$ when a menu replaces one two-part tariff, while profit rises; the double auction (MWG 23.B.4) loses trades with probability $7/32$ yet implements an incentive-compatible rule; BlackInk's student version is slowed to $a = 4/7$ although speed costs nothing to produce.
> Ref: Cabral (2017), §6.2–6.3, pp. 130–139; MWG (1995), Exercise 23.B.4 (p. 918); Lecture 9 slide 32
> Similar: lista-reais-lecture-09, items 3, 5, 8 and 10 (Cabral 6.10, 6.14, 6.15; MWG 23.B.4)
