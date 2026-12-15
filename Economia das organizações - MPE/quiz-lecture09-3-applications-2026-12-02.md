---
quiz: "Lecture 9 · Quiz 3 of 3 — Applications: versioning, non-linear pricing, advance purchase, bilateral trade and auctions (real list of Lecture 9: Cabral 6.10–6.15, Muñoz-Garcia 9.8, MWG 23.B.2 and 23.B.4)"
tags:
  vers: "Versioning and damaged goods"
  tariff: "Menus of two-part tariffs"
  adv: "Screening by advance purchase"
  trade: "Bilateral trade mechanisms"
  compare: "Screening vs signaling; auctions as mechanisms"
---

## vers

Q: Cabral's SpokenWord: one million professionals value the full version at 400 and a scaled-down version at 0; one million students value them at 100 and 50; costs are zero and the seller cannot tell the groups apart. An alternative second version is an intermediate one, worth 200 to professionals and 75 to students. Which pricing conclusion is correct?
- With the scaled-down version the full version sells at 350, since professionals must keep the 50 they could get from the cheap version; profit 400 million
- With the intermediate version the menu (275, 75) is optimal, since IC binds at $400 - p = 200 - 75$; profit 350 million, better than selling no second version
- With either second version the full version sells at 400 and the second one at the students' value, since IC never binds; profit 450 or 475 million
- With the scaled-down version prices are 400 and 50, for 450 million; with the intermediate one the menu earns 350 million, below 400 for the full version only
<!-- YW5zOjM= -->
> The scaled-down version is worthless to professionals, so it leaves them no rent: IR binds for both groups, prices 400 and 50, profit 450 million. The intermediate version is worth 200 to professionals, so keeping them on the full version needs $400 - p_H \ge 200 - 75$, i.e. $p_H = 275$: the menu earns $275 + 75 = 350$ million, less than selling the full version alone at 400 (400 million). The first option charges a rent the scaled-down version does not create; the second computes the menu correctly but forgets to compare it with a single version; the third ignores that IC binds with the intermediate version.
> Ref: Cabral (2017), §6.2 "Self selection", pp. 130–134; Lecture 9 slides 28–30
> Similar: lista-reais-lecture-09, item 3 (Cabral 6.10, p. 151)

Q: Cabral's SoS: 800,000 buyers value bluetooth headphones at 450 and a wired version at 325; 1,500,000 buyers value either version at 250; unit cost is 100 for both. What is the optimal policy, and what changes if the low-valuation group is only 300,000?
- Wired at 250 and bluetooth at 375, for 445 million; with 300,000 low types that menu earns 265 million, below 280 for bluetooth alone at 450, so drop wired
- Wired at 250 and bluetooth at 450, for 505 million; with 300,000 low types the same menu still wins, since the wired version earns a margin of 150 on each sale
- Bluetooth alone at 250, for 345 million; with 300,000 low types bluetooth alone at 450, for 280 million, since a stripped-down version only cannibalizes sales
- Wired at 325 and bluetooth at 450, for 445 million; with 300,000 low types keep both, since the high types' rent of 75 is paid whatever the number of low types
<!-- YW5zOjA= -->
> Low types' IR binds on the wired version (250); high types' IC binds: $450 - p_B = 325 - 250$, so $p_B = 375$. Profit $0.8 \times 275 + 1.5 \times 150 = 445$ million, against 345 million for bluetooth alone at 250. The rent costs $0.8 \times 75 = 60$ million; with 300,000 low types the wired margin brings only 45 million, so the menu (265 million) loses to bluetooth alone at 450 (280 million): exclude the low type. Bluetooth at 450 alongside wired at 250 is not IC (high types would buy wired); wired at 325 sells to nobody in the low group; the rent is fixed per high type, but whether it is worth paying depends on how many low types there are.
> Ref: Cabral (2017), §6.2, pp. 130–134; Lecture 9 slides 28–32
> Similar: lista-reais-lecture-09, item 4 (Cabral 6.11, pp. 151–152)

Q: Cabral's BlackInk: one million professionals value a printer of speed $a \in [0,1]$ at $800(a - 0.5)$ (and at zero when that is negative), one million students at $100a$, and every speed costs nothing to produce. The optimum sells speed 1 at 400 and a student version of speed $a = 4/7$ at $400/7$. Why is the student version slowed to $4/7$?
- Because at $a = 1/2$ professionals value the slow printer at zero, so that is the fastest student version that leaves them no rent; profit 450 million
- Because students value speed less, and a slower printer lowers their price by less than it lowers the cost of serving them; profit 457 million
- Because up to $a = 4/7$ professionals value it at $800(a - 0.5) \le 100a$, the student price, so speed adds revenue at no rent; profit 457 million
- Because only one printer should be sold, at $a = 1$, since any student version would force the professional price below 400; profit 400 million
<!-- YW5zOjI= -->
> Students pay $100a$ (IR binds). Professionals stay on the fast printer at 400 as long as $800(a - 0.5) \le 100a$, i.e. $a \le 4/7$; beyond that each extra unit of speed costs 700 in professional price and gains only 100. Profit $400 + 400/7 = 3200/7 \approx 457$ million, against 450 million at $a = 1/2$ and 400 million with one version. Production costs are zero, so cost savings cannot explain the slowdown: it is a damaged good whose only role is to separate. The cutoff is not $1/2$, because the student price rises with $a$ too.
> Ref: Cabral (2017), §6.2, pp. 130–134; Lecture 9 slide 32
> Similar: lista-reais-lecture-09, item 5 (Cabral 6.14, p. 153)

## tariff

Q: Cabral 6.15: two consumer types in equal numbers have demands $D_1(p) = 1 - p$ and $D_2(p) = 2(1 - p)$, marginal cost is zero, and the seller offers a menu of two-part tariffs $(f_i, p_i)$. The optimal menu is $f_1 = 1/8$, $p_1 = 1/2$, $f_2 = 7/8$, $p_2 = 0$, for profit $5/8$. How does it match the slides' screening logic?
- The high-demand type pays $p_2 = 1/2$ and the low type $p_1 = 0$, so the low type consumes efficiently and the high type's purchases are cut to shrink her rent
- The high-demand type pays $p_2 = 0$, marginal cost, and keeps a rent of $1/8$, while the low type's $p_1 = 1/2$ sits above cost so that plan 1 tempts the high type less
- Both types pay $p = 1/4$ with fees fitted to each type's surplus, so the menu reaches the first best and profit equals total surplus under marginal-cost pricing
- The high-demand type pays $p_2 = 0$ and keeps no rent, since her fee $f_2 = 7/8$ takes her whole surplus, while the low type's $p_1 = 1/2$ is set where her demand is unit-elastic
<!-- YW5zOjE= -->
> Type 1's IR binds, $f_1 = CS_1(p_1) = (1 - p_1)^2/2 = 1/8$; type 2's IC binds, $CS_2(0) - f_2 = CS_2(p_1) - f_1$, so $f_2 = 1 - 1/4 + 1/8 = 7/8$ and type 2 keeps $1 - 7/8 = 1/8$, the information rent. No distortion at the top ($p_2 = c = 0$); downward distortion of the low type, whose marginal price is raised to make plan 1 less attractive to type 2. The first option swaps the types; $p = 1/4$ with $f = 9/32$ is the single two-part tariff of part (b), not a menu; $p_1 = 1/2$ comes from the rent trade-off, not from an elasticity rule.
> Ref: Cabral (2017), §6.3 "Non-linear pricing", pp. 136–139; Lecture 9 slides 27–32
> Similar: lista-reais-lecture-09, item 8 (Cabral 6.15, p. 153)

Q: Cabral 6.15 (demands $D_1 = 1 - p$ and $D_2 = 2(1 - p)$ in equal numbers, zero marginal cost) has profits per consumer of $3/8$ with one linear price, $9/16$ with one two-part tariff and $5/8$ with a menu of tariffs. Part (d) asks to show that total surplus also rises at each step. What is correct?
- The claim holds: total surplus is $9/16$, $45/64$ and $3/4$ per consumer, rising with each instrument just as profits $3/8 < 9/16 < 5/8$ rise
- The claim fails at both steps: total surplus falls from $9/16$ to $45/64$ to $11/16$, since fixed fees are a deadweight loss charged to every consumer
- The claim fails at the second step: total surplus is $9/16$, $45/64$ and $11/16$, since type 1's higher marginal price costs more than type 2 gains
- The claim holds: profit and total surplus move together under any price discrimination, so the rise from $3/8$ to $9/16$ to $5/8$ carries over to surplus
<!-- YW5zOjI= -->
> Fixed fees are transfers, so total surplus depends only on marginal prices: $\frac12[\frac38 + \frac34] = \frac{9}{16}$ at $p = 1/2$, $\frac12[\frac{15}{32} + \frac{15}{16}] = \frac{45}{64}$ at $p = 1/4$, and $\frac12[\frac38 + 1] = \frac{11}{16} = \frac{44}{64}$ with $p_1 = 1/2$, $p_2 = 0$. The menu raises type 2's surplus by $1/16$ but lowers type 1's by $3/32$; on average surplus falls by $1/64$. The printed claim is false for the step from (b) to (c). $9/16 < 45/64$, so surplus does rise at the first step; more instruments are always good for the seller, not necessarily for welfare.
> Ref: Cabral (2017), §6.3, pp. 136–139; project solutions `Listas/lista-reais-lecture-09-solutions.pdf`, item 8
> Similar: lista-reais-lecture-09, item 8 (Cabral 6.15(d), p. 153)

## adv

Q: Muñoz-Garcia 9.8: a business traveler gets $v - \theta_B p - w$ and a tourist $v - \theta_T p - w$ from fare $p$ and $w$ days of advance purchase, $0 < \theta_B < \theta_T$; tourists are a share $\lambda$, and each passenger costs $c$. Let $K = \lambda - (1 - \lambda)(\theta_T - \theta_B)/\theta_B$. If both types are served, what is the profit-maximizing scheme?
- Tourists' IR and business IC bind and business never buys ahead; if $K > 0$ one fare $v/\theta_T$ without advance purchase, if $K < 0$ tourists fly free but buy $v$ days ahead
- Business IR and tourists' IC bind and tourists never buy ahead; if $K > 0$ one fare $v/\theta_B$ without advance purchase, if $K < 0$ business travelers buy $v$ days ahead
- All four constraints bind and both types buy ahead; if $K > 0$ fares $v/\theta_T$ and $v/\theta_B$ with equal waits, if $K < 0$ both pay the fare $c$ without any restriction
- Tourists' IR and business IC bind and business never buys ahead; the tourist fare is interior and rises smoothly with $c$, since a costlier flight must be paid by the low type
<!-- YW5zOjA= -->
> Tourists are the price-sensitive, "low" type. With IR binding for tourists, business IC binding, and no waiting for business (no distortion at the top), profit is linear in the tourist fare with slope $K$: a corner. $K > 0$ (many tourists, $\theta_T$ close to $\theta_B$): pool at $v/\theta_T$ with no restriction. $K < 0$: tourists get fare 0 and wait $v$ days, business pays $v/\theta_B$. Waiting is pure waste, used only to separate. Given that both are served, $c$ does not move the menu; it only decides whether to serve tourists at all (business only when $c > v[\theta_B - (1-\lambda)\theta_T]/(\lambda\theta_B\theta_T)$ if $K > 0$, a lower threshold than the book's $v/\theta_T$). The second option inverts the types.
> Ref: Muñoz-Garcia & Toro-Gonzalez (2019), Ch. 9 Ex. 8 and worked answer, pp. 442–446; MWG (1995), Exercise 14.C.8, pp. 509–510; Lecture 9 slides 28–32
> Similar: lista-reais-lecture-09, item 7 (Muñoz-Garcia Ch. 9 Ex. 8)

## trade

Q: MWG 23.B.2: seller and buyer values $\theta_1, \theta_2$ are i.i.d. uniform on $[0,1]$; the rule trades iff $\theta_2 > \theta_1$ at price $\frac12(\theta_1 + \theta_2)$, using reported types. If the seller reports truthfully, what does a buyer of type $\theta_2$ report?
- He reports truthfully, since the price splits the difference, so any gain from a lower price is exactly offset by the trades lost below his true value
- He overstates, reporting $\frac43\theta_2$, since a higher report raises the chance of trade, which matters more than the higher price paid on each trade
- He reports truthfully, since $\theta_2\hat\theta - \frac12\hat\theta^2$ peaks at $\hat\theta = \theta_2$, so the rule is incentive compatible as well as ex post efficient
- He understates, reporting $\frac23\theta_2$, since at the truth the marginal trade is worth nothing to him while a lower report cuts the price on every trade
<!-- YW5zOjM= -->
> Reporting $\hat\theta$ gives $\int_0^{\hat\theta} [\theta_2 - \frac12(\theta_1 + \hat\theta)]\,d\theta_1 = \theta_2\hat\theta - \frac34\hat\theta^2$, maximized at $\hat\theta = \frac23\theta_2$; the lie earns $\theta_2^2/3$ against $\theta_2^2/4$ from the truth. The trades lost are worth $\theta_2 - \hat\theta$, nearly zero near the truth, while the price cut is first order: the logic of bid shading in a first-price auction. The third option drops the price term's dependence on the report ($-\frac14\hat\theta^2$). So the efficient split-the-difference rule is not truthfully implementable.
> Ref: MWG (1995), §23.B, Example 23.B.4 (pp. 862–863), Exercise 23.B.2 (p. 918); Lecture 9 slide 21
> Similar: lista-reais-lecture-09, item 6 (MWG 23.B.2)

Q: MWG 23.B.4, the double auction: seller and buyer values i.i.d. uniform on $[0,1]$; each submits a bid $b_i$, and if $b_2 > b_1$ the buyer gets the good and pays $\frac12(b_1 + b_2)$. Which description of the linear Bayesian Nash equilibrium is correct?
- Bids $b_1 = \theta_1$ and $b_2 = \theta_2$ form the equilibrium, so trade occurs iff $\theta_2 > \theta_1$, and the double auction is ex post efficient as well as incentive compatible for both traders
- Bids $b_1 = \frac14 + \frac23\theta_1$ and $b_2 = \frac{1}{12} + \frac23\theta_2$ give trade iff $\theta_2 > \theta_1 + \frac14$; efficient trades are lost with probability $\frac{7}{32}$, yet the rule is IC
- Bids $b_1 = \frac14 + \frac23\theta_1$ and $b_2 = \frac{1}{12} + \frac23\theta_2$ give trade iff $\theta_2 > \theta_1 + \frac14$; since efficient trades are lost, the rule cannot be truthfully implemented
- Bids $b_1 = \frac{1}{12} + \frac23\theta_1$ and $b_2 = \frac14 + \frac23\theta_2$ give trade iff $\theta_2 > \theta_1 - \frac16$; trade is excessive, with inefficient trades of probability $\frac{7}{32}$
<!-- YW5zOjE= -->
> Best replies against a linear rival give $b_1 = \frac23\theta_1 + \frac13(\alpha_2 + \beta_2)$ and $b_2 = \frac23\theta_2 + \frac13\alpha_1$; matching coefficients gives $\alpha_1 = 1/4$, $\alpha_2 = 1/12$. Trade iff $b_2 > b_1$, i.e. $\theta_2 > \theta_1 + 1/4$, at price $\frac13(\theta_1 + \theta_2) + \frac16$. Trades with $0 < \theta_2 - \theta_1 \le 1/4$ are lost: probability $\frac12 - \frac12(\frac34)^2 = \frac{7}{32}$. By the revelation principle the rule it implements is truthfully implementable: inefficiency and incentive compatibility are different properties. Each trader shades in his favour (seller up, buyer down), so trade is too little, not too much.
> Ref: MWG (1995), §23.B, Exercise 23.B.4 (p. 918) and §23.E (Myerson–Satterthwaite); Gibbons (1992), §3.2.C; Lecture 9 slides 22–23
> Similar: lista-reais-lecture-09, item 10 (MWG 23.B.4)

## compare

Q: Which comparison of screening (the monopolist's menu) and signaling (the education game of Lectures 7–8) is correct?
- In screening the informed party moves first with a costly action, beliefs off the path matter and many PBE arise; in signaling the uninformed party offers a menu
- Both are solved the same way: the uninformed side forms beliefs from observed choices, so PBE and the intuitive criterion apply equally to menus and to signals
- In screening the uninformed party moves first with a menu each type self-selects from, solved by optimization under IC and IR; in signaling the informed side moves first
- In screening the uninformed party moves first, but the solution needs off-path beliefs about who would pick an unused item, so it has as many equilibria as signaling
<!-- YW5zOjI= -->
> Slide 34: in signaling the informed party acts first (the worker's education), the concept is PBE, beliefs matter and equilibria multiply; the typical cost is a wasteful signal. In screening the uninformed party designs a menu first, and by the revelation principle the problem is an optimization subject to IC and IR; the typical cost is the low type's distortion plus the high type's rent. No off-path beliefs are needed for an item nobody picks: the designer has committed to what each item delivers. The first option swaps the two.
> Ref: Lecture 9 slides 34–35; Tadelis (2013), Ch. 16 (signaling) vs Ch. 14
> Similar: lista-reais-lecture-09, item 7 (Muñoz-Garcia Ch. 9 Ex. 8: the uninformed airline designs the menu)

Q: How does the second-price sealed-bid auction fit the mechanism framework $\Gamma = \langle A_1, \dots, A_n, g(\cdot) \rangle$, where $A_i$ is player $i$'s action set and $g$ maps actions to outcomes?
- Bids are actions, $A_i = [0,\infty)$, and $g$ gives the good to the highest bid at the second-highest bid; it is the pivotal VCG mechanism, so truth is dominant
- Bids are type reports, $A_i = \Theta_i$, and $g$ gives the good to the highest bid at the winner's own bid; it is the pivotal VCG mechanism, so truth is dominant
- Bids are actions, $A_i = [0,\infty)$, and $g$ gives the good to the highest bid at the second-highest bid; it is budget balanced, since the seller returns the revenue
- Bids are actions, $A_i = [0,\infty)$, and $g$ gives the good at random to a bidder above a reserve; it is a direct mechanism, so truth is a Bayesian Nash equilibrium
<!-- YW5zOjA= -->
> Slide 15 uses it as the example of a mechanism: actions are bids, $g$ allocates to the highest bid and charges the second-highest. Since bids are just reported values, it coincides with Clarke's pivotal mechanism for one indivisible good (Tadelis Example 14.3), so bidding one's value is weakly dominant (MWG 23.B.3). Charging the winner his own bid is the first-price auction, which is not VCG and induces shading. The revenue stays with the seller (the designer keeps money, $\sum m_i \le 0$), and a random allocation is not this auction.
> Ref: Lecture 9 slides 5 and 15; Tadelis (2013), Example 14.3 (pp. 298–299); MWG (1995), Example 23.B.6 (p. 866)
> Similar: lista-reais-lecture-09, item 2 (MWG 23.B.3, p. 918)
