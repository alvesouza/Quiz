---
quiz: "Lecture 9 · Quiz 1 of 3 — Mechanisms, implementation, the revelation principle and VCG (Lecture 9 slides, Tadelis Ch. 14)"
tags:
  setup: "Alternatives, types, quasilinear payoffs, budget balance, choice rules"
  mech: "Mechanisms and implementation in Bayesian Nash equilibrium"
  rp: "Direct mechanisms, IC, IR and the revelation principle"
  vcg: "Dominant-strategy implementation and VCG mechanisms"
---

## setup

Q: In Tadelis's mechanism-design setup, player $i$ of type $\theta_i$ receives money $m_i$ (negative if money is taken from him) when alternative $x$ is chosen. Which description of payoffs and of the feasible outcomes matches the framework?
- $v_i = u_i(x,\theta_i)\,m_i$, so money scales the value of the alternative, and feasibility requires $\sum_i m_i = 0$ exactly, with nothing left to the designer
- $v_i = u_i(x,\theta_i) + m_i(\theta_{-i})$, so payoffs depend on the others' types directly, and feasibility requires $\sum_i m_i \ge 0$ so that nobody is taxed
- $v_i = u_i(x,\theta_i) + m_i$, so money enters linearly, and feasibility requires $\sum_i m_i \le 0$: the designer may keep money but never inject her own
- $v_i = u_i(x + m_i,\theta_i)$, so money is one more alternative valued by type, and feasibility requires each $m_i \le 0$ separately, so nobody is ever paid
<!-- YW5zOjI= -->
> Payoffs are quasilinear, $v_i(x, m_i, \theta_i) = u_i(x,\theta_i) + m_i$ (eq. 14.1): $u_i$ is the money-equivalent value of $x$ and money is added linearly. The designer has no source of funds, so transfers are self-financed, $\sum_i m_i \le 0$; a negative sum (money kept, like a seller's revenue) is allowed. Exact balance, $\sum_i m_i = 0$, is the stronger budget-balance requirement and is not imposed. Values are private, so $i$'s payoff does not depend directly on $\theta_{-i}$; individual transfers can be positive as long as the sum is not; and money is not an argument of $u_i$.
> Ref: Lecture 9 slides 9–10; Tadelis (2013), §14.1.1–14.1.2, eq. (14.1) (pp. 289–290)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3; the auction setting of MWG Example 23.B.4, pp. 862–863)

Q: Why does Tadelis call the alternative $x \in X$ "public" even when $X$ is the allocation of a private good, such as a spectrum license among $n$ firms, and what does the choice rule $f(\theta) = (x(\theta), m_1(\theta), \dots, m_n(\theta))$ specify?
- Because the chosen allocation affects every player (if one firm gets the license, the others do not); $f$ gives the alternative and every transfer wanted in each state $\theta$
- Because the license is owned by the state before it is allocated (so it is a public asset); $f$ gives the bids each firm should submit in each state $\theta$ to win the license
- Because every player observes which alternative was chosen (so it is public information); $f$ gives the beliefs each firm should hold about the others in each state $\theta$
- Because the designer is a government (so its decisions are public policy); $f$ gives the alternative only, since transfers are bargained later among the firms in each state $\theta$
<!-- YW5zOjA= -->
> "Public" means the alternative touches everyone: even with a private good, giving it to one player means the others do not get it. The choice rule is the designer's objective state by state: a decision rule $x(\theta)$ and a transfer rule $(m_1(\theta), \dots, m_n(\theta))$ with $\sum_i m_i(\theta) \le 0$. It is an outcome for each state, not a strategy (bids are actions in some mechanism that might implement $f$), not a belief system, and transfers are part of $f$, not left to later bargaining. Who owns the good or who the designer is plays no role in the definition.
> Ref: Lecture 9 slides 7 and 11; Tadelis (2013), §14.1.1–14.1.2, Examples 14.1–14.2 (pp. 289–290)
> Similar: lista-reais-lecture-09, item 1 (Tadelis 14.1 "Brothers", p. 299)

## mech

Q: A mechanism $\Gamma = \langle A_1, \dots, A_n, g(\cdot) \rangle$ gives each player $i$ an action set $A_i$ and fixes an outcome function $g: A_1 \times \dots \times A_n \to Y$; each player privately knows her type $\theta_i$, drawn from a common prior $\phi$. Which statement about the game that $\Gamma$ induces is correct?
- It is a game of complete information, since the designer announces $g$ publicly; a strategy is a single action $a_i \in A_i$, chosen without reference to any type
- It is a signaling game, since players move after the designer; a strategy maps the designer's announcement into an action, and beliefs about $g$ follow Bayes' rule
- It is a sequential game, since the designer moves last after seeing the actions; a strategy maps the others' actions into one's own, and the concept is subgame perfection
- It is a Bayesian game, since each player knows only her own type; a strategy is a map $s_i: \Theta_i \to A_i$, and the solution concept is Bayesian Nash equilibrium
<!-- YW5zOjM= -->
> The designer commits to the rules $(A_i, g)$; she is not a player choosing after the actions. Each player observes only her own type, so with the common prior and payoffs $v_i(g(s), \theta_i)$ the mechanism is a Bayesian game, and a pure strategy is a contingent plan $s_i: \Theta_i \to A_i$ (Def. 14.1); the equilibrium concept is BNE (Def. 14.2). Publicly known rules do not make the information complete, since the types are private; $g$ is common knowledge, so no beliefs about it are needed; and $g$ is a fixed function, not a move of a designer who reacts to what she sees.
> Ref: Lecture 9 slides 15–16; Tadelis (2013), §14.1.3, Defs. 14.1–14.2 (p. 291)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3, the second-price auction as a mechanism)

Q: Tadelis says a mechanism $\Gamma = \langle A_1, \dots, A_n, g(\cdot) \rangle$ implements the choice rule $f(\cdot)$, where $g$ maps actions to outcomes and $f$ maps type profiles $\theta$ to outcomes. What exactly does that require?
- That every Bayesian Nash equilibrium $s^*$ of $\Gamma$ give $g(s^*(\theta)) = f(\theta)$ for all $\theta$, so that no equilibrium of the mechanism can produce any outcome other than $f$
- That some Bayesian Nash equilibrium $s^*$ of $\Gamma$ give $g(s^*(\theta)) = f(\theta)$ for all $\theta$, even if other equilibria of the same mechanism produce outcomes other than $f$
- That some Bayesian Nash equilibrium $s^*$ of $\Gamma$ give $g(s^*(\theta)) = f(\theta)$ for the most likely $\theta$, since a mechanism cannot be asked to match $f$ state by state
- That a dominant-strategy equilibrium $s^*$ of $\Gamma$ give $g(s^*(\theta)) = f(\theta)$ for all $\theta$, since Bayesian equilibria rely on beliefs that the designer cannot control
<!-- YW5zOjE= -->
> Definition 14.3 asks for the existence of one BNE whose outcome equals $f(\theta)$ in every state. Tadelis calls this partial implementation: majority voting has the truthful equilibrium but also one in which everybody votes for $b$, since no single vote is pivotal. Requiring every equilibrium to deliver $f$ is full implementation, a stronger concept the course does not use. Matching $f$ only in likely states is not implementation at all, and dominant strategies are a special, stronger case of BNE, not the definition.
> Ref: Lecture 9 slide 17; Tadelis (2013), §14.1.3, Def. 14.3 and the Remark on partial implementation (pp. 291–292)
> Similar: lista-reais-lecture-09, item 10 (MWG 23.B.4, the double auction implements a choice rule in a linear BNE)

## rp

Q: A monopolist sells $q$ units for a total price $p$ to a buyer whose per-unit value $\theta \in \{\theta_L, \theta_H\}$, $\theta_L < \theta_H$, is private; the buyer's payoff is $\theta q - p$. In the direct revelation mechanism for $f(\theta) = (q(\theta), p(\theta))$, i.e. the menu $\{(q_L,p_L),(q_H,p_H)\}$, which pair of conditions are the incentive-compatibility constraints?
- $\theta_H q_H - p_H \ge 0$ and $\theta_L q_L - p_L \ge 0$, so that each type prefers her own item to walking away with nothing
- $\theta_H q_H - p_H \ge \theta_H q_L - p_L$ and $\theta_L q_L - p_L \ge \theta_L q_H - p_H$, so that each type prefers her own item
- $\theta_H q_H - p_H \ge \theta_L q_L - p_L$ and $\theta_L q_L - p_L \ge \theta_H q_H - p_H$, so that the two types end with equal payoffs
- $\theta_H q_H - p_H \ge \theta_L q_H - p_H$ and $\theta_L q_L - p_L \ge \theta_H q_L - p_L$, so each item is worth more to its own type
<!-- YW5zOjE= -->
> IC says that if the other side follows the rule, a type does best by announcing her own type: each type, valuing everything at her own $\theta$, prefers her item to the other type's item. The first pair is IR (participation), a different constraint. The third compares the two types' payoffs with each other, which is not an incentive condition and would force equal payoffs. The fourth compares two types on the same item: its first inequality always holds and its second always fails for $q_L > 0$, so it says nothing about lying.
> Ref: Lecture 9 slides 20–21; Tadelis (2013), §14.2, Defs. 14.4–14.5 (p. 293)
> Similar: lista-reais-lecture-09, item 1 (Tadelis 14.1, p. 299)

Q: Which statement is the revelation principle for Bayesian Nash implementation, together with the core of its proof?
- Every choice rule $f$ can be implemented by asking the players their types, because players with quasilinear payoffs gain nothing from lying when transfers are well chosen
- If truth-telling is a dominant strategy in the direct mechanism then $f$ is implementable, because dominance does not ask players to forecast what the others will report
- If $f$ is implementable then every mechanism implementing it has truth-telling as its unique equilibrium, because players who expect $f$ have no reason to hide their types
- $f$ is implementable iff truth-telling is a BNE of its direct mechanism, because the designer can run each equilibrium strategy $s_i^*$ on the reported type herself
<!-- YW5zOjM= -->
> Proposition 14.1: implementable in BNE iff truthfully implementable in BNE. If $\Gamma$ implements $f$ with $s^*$, the designer "imports" each player's program and applies $g(s^*(\hat\theta)) = f(\hat\theta)$; lying to the program is a deviation that was already unprofitable in $\Gamma$. The first option is false (MWG 23.B.2 is a rule that cannot be truthfully implemented). The second is true but is only the easy direction for a special case, not the principle. The third confuses the principle with full implementation: nothing rules out other equilibria, and in an indirect mechanism players play $s_i^*$, not "the truth".
> Ref: Lecture 9 slides 22–23; Tadelis (2013), §14.2, Prop. 14.1 and proof (pp. 293–294)
> Similar: lista-reais-lecture-09, item 10(b) (MWG 23.B.4, incentive compatibility via the revelation principle)

Q: After the revelation principle, a monopolist selling $q$ units at total price $p$ to a buyer of private type $\theta \in \{\theta_L, \theta_H\}$ with payoff $\theta q - p$ maximizes profit over menus $\{(q_L,p_L),(q_H,p_H)\}$ subject to IC and IR. What does IR require, and why is it a constraint separate from IC?
- $\theta q_\theta - p_\theta \ge 0$ for each type $\theta$, since the buyer can always walk away; IC compares items within the menu and says nothing about the outside option
- $\theta_H q_H - p_H \ge \theta_L q_L - p_L$, since the high type must do at least as well as the low type; IC only compares each type's own item with the outside option
- $p_\theta \ge c(q_\theta)$ for each type $\theta$, since the monopolist must break even on every item; IC concerns the buyer and so it cannot protect the seller's margin
- $\alpha_H(\theta_H q_H - p_H) + \alpha_L(\theta_L q_L - p_L) \ge 0$ with type shares $\alpha_\theta$, since the buyer decides before learning her type; IC applies only afterwards
<!-- YW5zOjA= -->
> IR (participation) says each type gets at least what she gets by not buying, zero; it must hold type by type because the buyer knows $\theta$ when she decides. IC compares only the items of the menu, so a menu can be IC while charging both types more than their values. The second option is a cross-type comparison, not a constraint of the program (and misstates IC). Break-even is the seller's own concern, handled by the objective. An ex-ante average constraint would describe a buyer who signs before learning her type, which is not the slides' model.
> Ref: Lecture 9 slides 23 and 28–29; Tadelis (2013), §14.2 (pp. 293–294); MWG (1995), §23.B (p. 858 ff.)
> Similar: lista-reais-lecture-09, items 3–4 (Cabral 6.10–6.11, pp. 151–152)

## vcg

Q: In a direct mechanism for $f$, truth-telling is a dominant-strategy equilibrium if, for every player $i$ and type $\theta_i$, $v_i(f(\theta_i, \hat\theta_{-i}), \theta_i) \ge v_i(f(\hat\theta_i, \hat\theta_{-i}), \theta_i)$ for all reports $\hat\theta_i$ and all $\hat\theta_{-i}$. How does this compare with truthful implementation in Bayesian Nash equilibrium?
- It is weaker, since it compares payoffs report profile by report profile instead of in expectation, so any rule truthfully implementable in BNE passes it
- It is equivalent, since by the revelation principle any rule implementable in Bayesian Nash equilibrium is also implementable in dominant strategies
- It is stronger, since truth must be best against every report of the others, not only on average against truthful ones, and it needs no correct prior
- It is unrelated, since dominant strategies exist only in games of complete information, so the revelation principle cannot be applied to them at all
<!-- YW5zOjI= -->
> A dominant-strategy equilibrium is a special case of BNE (Def. 14.6): truth must be optimal for every profile of the others' reports, while the BNE condition only asks it to be optimal in expectation when the others are truthful. Its appeal is that players need neither forecast the others nor know the distribution of types. The revelation principle applies to dominant-strategy implementation too, so one checks truthfulness in the direct mechanism directly; but it does not turn BNE-implementable rules into dominant-strategy ones (the first-price auction's rule is a counterexample).
> Ref: Tadelis (2013), §14.3.1, Def. 14.6 (p. 295)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3, truthful bidding weakly dominant)

Q: A designer wants the first-best decision $x^*(\hat\theta) \in \arg\max_x \sum_j u_j(x, \hat\theta_j)$ given reports $\hat\theta$. In a VCG mechanism player $i$ receives $m_i(\hat\theta) = \sum_{j \neq i} u_j(x^*(\hat\theta), \hat\theta_j) + h_i(\hat\theta_{-i})$. Why is truth-telling a dominant strategy?
- Because $i$'s payoff becomes $u_i(x^*,\theta_i) + \sum_{j \neq i} u_j(x^*,\hat\theta_j)$ plus a term he cannot affect, which truth maximizes given any reports of the others
- Because $h_i(\hat\theta_{-i})$ is chosen to offset exactly what $i$ could gain by lying, so his payoff is equal under every report and truth is a weakly dominant tie-breaker
- Because $i$'s payoff becomes $\sum_j u_j(x^*,\theta_j)$ at everybody's true types, so his incentives coincide with the designer's only when the others also tell the truth
- Because the sum $\sum_{j \neq i} u_j$ is paid by the others to $i$, so the transfers balance and no player can gain by distorting the total surplus shared among them all
<!-- YW5zOjA= -->
> Proposition 14.3: $i$'s report matters only through $x^*(\hat\theta_i, \hat\theta_{-i})$, and he wants the $x$ that maximizes $u_i(x, \theta_i) + \sum_{j\neq i} u_j(x, \hat\theta_j)$, which is exactly $x^*(\theta_i, \hat\theta_{-i})$; announcing $\theta_i$ gets it. He internalizes the externality on the others. $h_i$ does not depend on $i$'s report, so it does not offset anything and does not affect incentives. The others' terms are computed at their announced types, which is why truth is dominant and not only a best reply to truthful rivals. VCG transfers do not in general balance.
> Ref: Tadelis (2013), §14.3.2, Def. 14.7 and Prop. 14.3 (p. 297)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3)

Q: In the pivotal (Clarke) mechanism, $h_i(\hat\theta_{-i}) = -\sum_{j \neq i} u_j(x^*_{-i}(\hat\theta_{-i}), \hat\theta_j)$, where $x^*_{-i}$ is the surplus-maximizing choice without player $i$. For one indivisible good with $u_i = \theta_i x_i$, $x_i \in \{0,1\}$, $\sum_i x_i = 1$, what does it charge, and which familiar mechanism is it?
- The winner pays his own reported value $\hat\theta_{i^*}$ and losers pay nothing, so it is the first-price sealed-bid auction, in which truthful bidding is a dominant strategy
- Every player pays the average of the others' reported values, so the mechanism is budget balanced, and it is the all-pay auction in which every bid is paid as submitted
- The winner pays nothing and each loser pays the winner's reported value, so the losers compensate the winner and it is the English auction run in reverse order
- The winner pays the highest reported value among the others and losers pay nothing, so it is the second-price sealed-bid auction, in which truth is a dominant strategy
<!-- YW5zOjM= -->
> A loser is not pivotal: removing him changes nothing, so his transfer is zero. The winner $i^*$ is pivotal: without him the good goes to the second-highest value, so he pays the externality $\max_{j \neq i^*} \hat\theta_j$ (Example 14.3). That is the Vickrey (second-price) auction, where bidding one's value is weakly dominant. In a first-price auction the bid sets the price, so bidders shade and truth is not dominant. The averaging and all-pay rules are not the pivotal transfers, and the pivotal mechanism collects money rather than paying it out.
> Ref: Lecture 9 slide 15; Tadelis (2013), §14.3.2, pivotal mechanism and Example 14.3 (pp. 298–299); MWG (1995), Example 23.B.6 (p. 866)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3, p. 918)
