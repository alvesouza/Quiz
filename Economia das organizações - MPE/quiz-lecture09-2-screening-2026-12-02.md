---
quiz: "Lecture 9 · Quiz 2 of 3 — Monopolist screening: constraints, the optimal menu, distortion and rent (Lecture 9 slides, Tadelis Ch. 14, MWG §14.C)"
tags:
  bench: "Complete-information benchmark and two-part tariff"
  cons: "The four constraints, monotonicity and which ones bind"
  menu: "Optimal menu: prices, first-order conditions, distortion and rent"
  cs: "Exclusion and comparative statics"
---

## bench

Q: A monopolist with cost $c(q)$, $c' \ge 0$, $c'' \ge 0$, sells $q$ units for a total price $p$ to a buyer whose per-unit value $\theta$ she observes; the buyer's payoff is $\theta q - p$ and she can refuse. Which describes the optimal take-it-or-leave-it offer $(q(\theta), p(\theta))$?
- $p(\theta) = c(q(\theta))$ and $\theta = c'(q(\theta))$, so the buyer keeps the whole surplus and the quantity is efficient
- $p(\theta) = \theta q(\theta)$ and $\theta = c'(q(\theta))$, so the seller keeps all the surplus and the quantity is efficient
- $p(\theta) = \theta q(\theta)$ and $\theta = c'(q) + q\,c''(q)$, so the seller keeps the surplus but restricts the quantity
- $p(\theta) = c'(q)\,q(\theta)$ and $\theta = c'(q(\theta))$, so the buyer pays marginal cost per unit and keeps a rent
<!-- YW5zOjE= -->
> For any $q$ the seller raises $p$ until IR binds, $p = \theta q$; substituting, she maximizes $\theta q - c(q)$, the total surplus, so $\theta = c'(q(\theta))$. Since she keeps all of the surplus she wants the largest pie: the quantity is efficient. Pricing at cost gives the surplus away; the third option applies a linear-pricing markup rule that is irrelevant once the seller can charge a total price; marginal-cost pricing per unit leaves the buyer a rent the seller could take through a fee.
> Ref: Lecture 9 slide 26; MWG (1995), §14.C (p. 488 ff.)
> Similar: Cabral (2017), Exercise 6.12 "RawDeal", p. 152 (listed among the optional extras of lista-reais-lecture-09)

Q: In the slides' example, $c(q) = q^2/2$, $\theta_L = 1$, $\theta_H = 2$, and the complete-information offers are $(q_L, p_L) = (1, 1)$ and $(q_H, p_H) = (2, 4)$, each a two-part tariff with variable part $c(q)$ and fee $F = \theta q(\theta) - c(q(\theta))$. What goes wrong if the buyer's $\theta$ becomes private and the same two offers are posted as a menu?
- The low type takes the high offer, since its fee $F_H = 2$ is spread over twice the quantity, so her average price per unit falls below her value of 1
- Nothing goes wrong, since each offer leaves its intended type exactly zero, and a type at zero has no reason to switch to another zero-surplus offer
- The high type refuses both offers, since $(2,4)$ leaves her zero and $(1,1)$ is open only to buyers who can prove they are low types, which she cannot
- The high type takes the low offer, since $(1,1)$ gives her $2 \cdot 1 - 1 = 1 > 0$ while $(2,4)$ gives her zero, so the menu is not incentive compatible
<!-- YW5zOjM= -->
> The fees are $F_L = 1 - 1/2 = 1/2$ and $F_H = 4 - 2 = 2$. Each offer extracts its own type's surplus, but the high type values the low item at $\theta_H q_L = 2$ and pays only 1 for it, so she mimics: ICH fails. The low type would get $1 \cdot 2 - 4 = -2$ from the high offer, so she does not switch. The second option checks only IR and forgets IC; in a direct mechanism nobody can be asked to prove a type, which is the whole problem.
> Ref: Lecture 9 slide 27
> Similar: lista-reais-lecture-09, item 3 (Cabral 6.10, p. 151)

## cons

Q: A monopolist offers a menu $\{(q_L,p_L),(q_H,p_H)\}$ to a buyer of private type $\theta \in \{\theta_L,\theta_H\}$, $0 < \theta_L < \theta_H$, with payoff $\theta q - p$, subject to IRL, IRH, ICL and ICH. Why is IRH (the high type's participation) redundant?
- Because ICH and IRL give $\theta_H q_H - p_H \ge \theta_H q_L - p_L \ge \theta_L q_L - p_L \ge 0$, the middle step using $\theta_H > \theta_L$
- Because ICL and IRL give $\theta_L q_L - p_L \ge \theta_L q_H - p_H \ge 0$, and the high type values every item more than the low type does
- Because ICH and ICL together give $p_H - p_L \ge \theta_H(q_H - q_L)$, which forces the high type's payoff to be above the low type's
- Because the monopolist can always lower $p_H$ to zero, so the high type's participation is secured at no cost whenever it would otherwise fail
<!-- YW5zOjA= -->
> The high type can always mimic the low type, and the low item is worth more to her than to the low type: $\theta_H q_L - p_L \ge \theta_L q_L - p_L \ge 0$. With ICH this chain gives IRH. The second option uses $\theta_L q_H - p_H \ge 0$, which nothing implies (ICL bounds that payoff from above, not below). The third reverses the inequality: adding the ICs gives $\theta_H(q_H-q_L) \ge p_H - p_L$. Cutting $p_H$ to zero is not costless; it would throw away the revenue from the high type.
> Ref: Lecture 9 slides 29–30 (Proposition, part 1)
> Similar: lista-reais-lecture-09, item 4 (Cabral 6.11, pp. 151–152)

Q: For a menu $\{(q_L,p_L),(q_H,p_H)\}$ offered to a buyer with payoff $\theta q - p$, $\theta \in \{\theta_L, \theta_H\}$, $\theta_L < \theta_H$, what do the two incentive constraints imply when they are added together?
- $\theta_L(q_H - q_L) \ge p_H - p_L \ge \theta_H(q_H - q_L)$, so IC requires $q_H \le q_L$: the high type buys less
- $\theta_H(q_H - q_L) \ge p_H - p_L \ge \theta_L(q_H - q_L)$, so IC requires $p_H = p_L$: both items cost the same
- $\theta_H(q_H - q_L) \ge p_H - p_L \ge \theta_L(q_H - q_L)$, so IC requires $q_H \ge q_L$: quantity rises with type
- $(\theta_H - \theta_L)(p_H - p_L) \ge q_H - q_L \ge 0$, so IC requires $p_H \ge p_L$ but leaves quantities free
<!-- YW5zOjI= -->
> ICH gives $p_H - p_L \le \theta_H(q_H - q_L)$ and ICL gives $p_H - p_L \ge \theta_L(q_H - q_L)$. Together, $(\theta_H - \theta_L)(q_H - q_L) \ge 0$, so $q_H \ge q_L$: monotonicity. The price gap is only bounded, not forced to zero; the first option writes the bounds the wrong way round; the last has prices and quantities in the wrong places and drops the restriction on quantities, which is the point of the result.
> Ref: Lecture 9 slide 29
> Similar: lista-reais-lecture-09, item 7 (Muñoz-Garcia Ch. 9 Ex. 8, pp. 442–443, monotonicity of waiting times)

Q: In the two-type screening problem (menu $\{(q_L,p_L),(q_H,p_H)\}$, buyer payoff $\theta q - p$, $\theta_L < \theta_H$, monopolist profit $p - c(q)$ per item), which constraints bind at the optimum, and what is the argument?
- ICL and IRH bind: if ICL were slack the monopolist could lower $q_L$ at no cost, and if IRH were slack she could raise $p_H$ without losing the high type
- IRL and ICH bind: if IRL were slack she could raise both prices by $\varepsilon$, and if ICH were slack she could raise $p_H$ alone; profit would rise either way
- All four bind: if any constraint were slack she could raise the price of the item it concerns, so at the optimum each type is indifferent among all her options
- IRL and ICL bind: if IRL were slack she could raise $p_L$ alone, and if ICL were slack she could raise $p_H$ until the low type is indifferent between items
<!-- YW5zOjE= -->
> Raising both prices by $\varepsilon$ leaves the price difference, and so both ICs, unchanged, and IRH follows from ICH and IRL: a slack IRL cannot be optimal. Raising $p_H$ alone relaxes ICL, and IRH is implied, so a slack ICH cannot be optimal. IRH is slack whenever $q_L > 0$ (the information rent), and ICL is slack whenever $q_H > q_L$, so not all four bind. Raising $p_L$ alone could break ICH; raising $p_H$ relaxes ICL rather than tightening it.
> Ref: Lecture 9 slide 30 (Proposition, part 2)
> Similar: lista-reais-lecture-09, item 3 (Cabral 6.10, p. 151)

## menu

Q: A monopolist with cost $c(q)$ faces a buyer of type $\theta_H$ with probability $\alpha_H$ and $\theta_L < \theta_H$ with probability $\alpha_L = 1 - \alpha_H$. With IRL and ICH binding, expected profit is $\alpha_H[\theta_H q_H - c(q_H)] + \alpha_L[\theta_L q_L - c(q_L)] - \alpha_H(\theta_H - \theta_L) q_L$. Which first-order conditions characterize the optimal quantities?
- $\theta_H - \frac{\alpha_L}{\alpha_H}(\theta_H - \theta_L) = c'(q_H)$ and $\theta_L = c'(q_L)$, so the high type is distorted and the low type is not
- $\theta_H = c'(q_H)$ and $\theta_L - (\theta_H - \theta_L) = c'(q_L)$, so the low type's distortion does not depend on the type shares at all
- $\theta_H + \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L) = c'(q_H)$ and $\theta_L = c'(q_L)$, so the high type is pushed above its efficient level
- $\theta_H = c'(q_H)$ and $\theta_L - \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L) = c'(q_L)$, so only the low quantity is distorted
<!-- YW5zOjM= -->
> $q_H$ appears only in $\alpha_H[\theta_H q_H - c(q_H)]$, so $c'(q_H) = \theta_H$. Differentiating in $q_L$ gives $\alpha_L[\theta_L - c'(q_L)] = \alpha_H(\theta_H - \theta_L)$; dividing by $\alpha_L$ gives the virtual value $\theta_L - \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L)$. Since $\theta_H$ exceeds that value and $c'' \ge 0$, $q_H \ge q_L$, so ignoring monotonicity was fine. The second option drops the odds ratio; the other two put the distortion on the wrong type.
> Ref: Lecture 9 slide 31
> Similar: lista-reais-lecture-09, item 9 (MWG 14.C.7(d), p. 509)

Q: In the optimal screening menu for a buyer with payoff $\theta q - p$, $\theta \in \{\theta_L, \theta_H\}$, $\theta_L < \theta_H$, IRL and ICH bind. What are the prices $p_L^*$ and $p_H^*$, and what does the high type earn?
- $p_L = \theta_L q_L$ and $p_H = \theta_H q_H - (\theta_H - \theta_L) q_L$, so the high type earns $(\theta_H - \theta_L) q_L$
- $p_L = \theta_L q_L$ and $p_H = \theta_H q_H - (\theta_H - \theta_L) q_H$, so the high type earns $(\theta_H - \theta_L) q_H$
- $p_L = c(q_L)$ and $p_H = \theta_H q_H - (\theta_H - \theta_L) q_L$, so the high type earns $(\theta_H - \theta_L) q_L$
- $p_L = \theta_L q_L$ and $p_H = \theta_H q_H$, so the high type earns zero and the low type keeps $(\theta_H - \theta_L) q_L$
<!-- YW5zOjA= -->
> IRL binding gives $p_L = \theta_L q_L$. ICH binding gives $\theta_H q_H - p_H = \theta_H q_L - p_L = (\theta_H - \theta_L) q_L$: the high type gets exactly what she could get by mimicking, the information rent, which depends on $q_L$, not $q_H$. Pricing the low item at cost ignores IRL; $p_H = \theta_H q_H$ violates ICH whenever $q_L > 0$, and the low type is held to zero, not given the rent.
> Ref: Lecture 9 slides 31–32
> Similar: lista-reais-lecture-09, item 4 (Cabral 6.11: rent $325 - 250 = 75$ per high-valuation buyer)

Q: At the optimal screening menu (buyer payoff $\theta q - p$, $\theta_L < \theta_H$, convex cost $c$), why does the monopolist distort the low type's quantity below $c'(q_L) = \theta_L$ but leave the high type at $c'(q_H) = \theta_H$?
- Because the low type's demand is more elastic, so a monopolist facing her charges a higher markup per unit and sells less, while the high type's demand is inelastic
- Because $q_H$ enters the binding ICH, so raising it would raise the high type's rent, while $q_L$ enters only IRL, which has no effect on the rent of either type
- Because the high type's rent $(\theta_H - \theta_L) q_L$ depends on $q_L$ alone, so cutting $q_L$ lowers the rent, while $q_H$ affects no rent and stays efficient
- Because cost is convex, so the monopolist saves more by cutting the smaller quantity, and the high type's quantity is already where marginal cost $c'$ is flat
<!-- YW5zOjI= -->
> Distorting $q_L$ downward makes the low item less attractive to the high type and so shrinks her information rent; the first-order loss of efficiency on the low type is traded against that rent. $q_H$ changes the high type's price one for one with her value but not her rent, so it is set where the surplus is largest: no distortion at the top. Elasticity markups belong to linear pricing; $q_L$ enters ICH, which is exactly the channel; convexity of $c$ has nothing to do with which quantity is distorted.
> Ref: Lecture 9 slide 32
> Similar: lista-reais-lecture-09, item 5 (Cabral 6.14, p. 153)

## cs

Q: Let $c(q) = q^2/2$, so the optimal low quantity is $q_L^* = \max\{0,\ \theta_L - \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L)\}$, with $\alpha_H$ the probability of $\theta_H$, $\alpha_L = 1 - \alpha_H$ and $\theta_L < \theta_H$. When is the low type excluded, and how do $q_L^*$ and the rent $(\theta_H - \theta_L) q_L^*$ move as $\alpha_H$ rises?
- Excluded iff $\alpha_H \ge \theta_H/\theta_L$; as $\alpha_H$ rises $q_L^*$ rises and the rent rises, since more high types make the low item more valuable
- Excluded iff $\alpha_H \ge \theta_L/\theta_H$; as $\alpha_H$ rises $q_L^*$ falls and the rent falls, since cutting rents is worth more with more high types
- Excluded iff $\alpha_L \ge \theta_L/\theta_H$; as $\alpha_H$ rises $q_L^*$ falls but the rent rises, since the high type's price must fall to keep her
- Excluded iff $\alpha_H \ge 1/2$; as $\alpha_H$ rises $q_L^*$ is unchanged and only $p_H^*$ rises, since type shares never affect the optimal quantities
<!-- YW5zOjE= -->
> $q_L^* = 0$ iff $\alpha_L \theta_L \le \alpha_H(\theta_H - \theta_L)$, i.e. $\theta_L \le \alpha_H \theta_H$. A larger $\alpha_H$ raises the odds $\alpha_H/\alpha_L$, so the low quantity is cut further and the rent, proportional to $q_L^*$, shrinks; the monopolist sacrifices a smaller group to tax a larger one. With the slides' $\theta_L = 1$, $\theta_H = 2$: $\alpha_H = 1/3$ gives $q_L^* = 1/2$, $p_H^* = 7/2$, rent $1/2$; at $\alpha_H = 1/2$ the threshold is reached and $q_L^* = 0$. "$\alpha_H \ge 1/2$" is that special case, not the rule; $\theta_H/\theta_L > 1$ can never be reached.
> Ref: Lecture 9 slides 31–32; MWG (1995), §14.C (p. 488 ff.)
> Similar: lista-reais-lecture-09, items 4 and 9 (Cabral 6.11(c); MWG 14.C.7(d), exclusion case)

Q: With $c(q) = q^2/2$ and type shares $\alpha_H$, $\alpha_L = 1 - \alpha_H$ held fixed, the optimal menu has $q_H^* = \theta_H$ and $q_L^* = \theta_L - \frac{\alpha_H}{\alpha_L}(\theta_H - \theta_L) > 0$. What happens when $\theta_H$ rises while $\theta_L$ stays fixed?
- $q_H^*$ rises, $q_L^*$ is unchanged, and the rent $(\theta_H - \theta_L)q_L^*$ rises one for one with the gap, since $q_L^*$ depends only on $\theta_L$
- $q_H^*$ is unchanged, $q_L^*$ falls, and the rent $(\theta_H - \theta_L)q_L^*$ falls, since the larger gap makes the monopolist exclude the low type sooner
- $q_H^*$ rises, $q_L^*$ rises, and the rent $(\theta_H - \theta_L)q_L^*$ rises, since a more valuable high type lets the monopolist serve everyone better
- $q_H^*$ rises, $q_L^*$ falls, and the rent $(\theta_H - \theta_L)q_L^*$ may rise or fall, since a larger gap raises the rent per unit but shrinks $q_L^*$
<!-- YW5zOjM= -->
> With $\Delta = \theta_H - \theta_L$ and $r = \alpha_H/\alpha_L$, the rent is $\Delta(\theta_L - r\Delta)$, whose derivative $\theta_L - 2r\Delta$ is positive for small gaps and negative for large ones. With $\theta_L = 1$, $\alpha_H = 1/3$: $\theta_H = 3/2$ gives $q_L^* = 3/4$ and rent $3/8$; $\theta_H = 2$ gives $1/2$ and $1/2$; $\theta_H = 5/2$ gives $1/4$ and $3/8$. $q_H^* = \theta_H$ rises (no distortion at the top), and $q_L^*$ falls because mimicking becomes more tempting; it does not stay put or rise.
> Ref: Lecture 9 slides 31–32
> Similar: lista-reais-lecture-09, item 9 (MWG 14.C.7(d): the low quantity falls with the gap)
