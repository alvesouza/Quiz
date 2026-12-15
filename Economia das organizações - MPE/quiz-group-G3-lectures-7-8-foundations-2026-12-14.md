---
quiz: "Group G3 · Lectures 7–8 (Bayesian games, adverse selection and auctions; signaling and PBE) — foundations quiz (8 questions: 6 foundations, 2 hard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  hard: "Hard: cross-lecture derivations"
---

## foundations

Q: In a first-price sealed-bid auction, $n$ risk-neutral bidders have values $\theta_i$ drawn independently from a distribution $F$ on $[0,1]$; each knows only her own value. Which statement sets the auction up as a Bayesian game and states the condition for a symmetric equilibrium $b^*$ correctly?
- A strategy is a single bid $b_i\in[0,1]$, chosen before the value is drawn; $b^*$ is an equilibrium iff it maximises $E[(\theta_i-b)\mathbf{1}\{b>b_j\ \forall j\}]$ over $b$, given that rivals bid $b^*$
- A strategy is a bid function $b_i:[0,1]\to\mathbb{R}_+$; $b^*$ is an equilibrium iff, for each $\theta$, $b^*(\theta)$ maximises $(\theta-b)\Pr\{b>b^*(\theta_j)\ \forall j\neq i\}$ when rivals use $b^*$
- A strategy is a bid function $b_i:[0,1]\to\mathbb{R}_+$; $b^*$ is an equilibrium iff, for every profile of realised values, each bidder's bid is a best response to the rivals' realised bids
- A strategy is a bid function, and payoffs depend on all bidders' values; $b^*$ is an equilibrium iff each bidder bids her expected value conditional on winning, so that no bidder suffers the winner's curse
<!-- YW5zOjE= -->
> Foundation 1 (formal setup) and 4 (formal statement). The primitives are players, type spaces $[0,1]$, a common prior $F$ (independent), actions (bids), and private-value payoffs $(\theta_i-b_i)$ for the winner. A pure strategy maps every type to an action, and a Bayesian Nash equilibrium requires each type to best-respond in expectation over rivals' types, given their strategies: that is the interim condition in the second option. The third option is ex-post optimality, a Nash equilibrium of the complete-information game for each realisation, which is much stronger and generally fails in first-price auctions. The fourth describes common values, which the setup excludes.
> Ref: Lecture 8 slides, "Auctions as Bayesian games: independent private values" and "First-price auction: the equilibrium" (PDF pp. 78–82, 104–106); Lecture 7 slides, "Strategies" and "Bayesian Nash equilibrium" (PDF pp. 18–22); Tadelis (2013) §12.1.3 (pp. 249–252), §13.1.3 (pp. 276–279)
> Similar: Simulados/quiz-lecture07-3-auctions (equilibrium bids)

Q: In a used-car market, a share $\lambda$ of cars is good (worth $s_G$ to the seller and $b_G>s_G$ to buyers) and the rest are lemons ($s_L$ and $b_L>s_L$, with $b_L<s_G$); buyers are competitive and risk neutral, and $\lambda b_G+(1-\lambda)b_L<s_G$. Only lemons trade. Which assumption produces the failure, and which remedy targets exactly that assumption?
- Buyers' competition is the cause, since it drives the price down to the average value; a single buyer with market power would raise the price above $s_G$ and bring good cars back to the market
- Buyers' risk aversion is the cause, since they discount the lottery over qualities; risk-neutral buyers would pay the average value, which is enough to bring good cars back to the market
- Sellers' impatience is the cause, since owners of good cars want to sell at once; a longer selling season would let good cars wait for buyers who value them more and so restore their trade
- Sellers know the quality at the time of trade and buyers do not, so the price reflects the average quality; an inspection that makes quality observable restores trade in both qualities
<!-- YW5zOjM= -->
> Foundation 3 (assumptions and what each buys). The market failure needs (i) gains from trade for every quality, (ii) quality privately known by sellers at the time of sale, and (iii) a price that cannot depend on quality, so buyers pay at most the expected value of the cars offered. Since that average is below $s_G$, good cars withdraw and the pool is only lemons. Making quality observable removes (ii) and lets each quality trade at its own price. Risk-neutral buyers are already assumed (the second option's premise fails), and a monopsonist (first option) would pay even less. The slides list warranties, inspection and reputation as remedies.
> Ref: Lecture 7 slides, "Adverse selection: a numerical example", "the good cars disappear" and "How can the problem be solved?" (PDF pp. 36–43), appendix (PDF pp. 97–112); Tadelis (2013) §12.3 (pp. 258–261); Milgrom & Roberts (1992) Ch. 5, "Adverse Selection" (pp. 149–153)
> Similar: Simulados/quiz-topic-T16-adverse-selection-hard (lemons reasoning)

Q: A researcher has the bids from many first-price procurement-style auctions with independent private values and $n$ symmetric risk-neutral bidders, but not the bidders' values. How can the value distribution be recovered from the bids, and what is the main threat?
- Invert each bid through the equilibrium first-order condition $\theta=b+G(b)/\bigl((n-1)g(b)\bigr)$, with $G$, $g$ estimated from bids; unobserved heterogeneity or common values break it
- Treat each bid as the bidder's value, since in equilibrium every bidder bids her value; the empirical distribution of bids then estimates the value distribution, with no need for a model of strategy
- Multiply each bid by $n/(n-1)$, the uniform-distribution markup, which holds for any value distribution; the threat is only sampling error in the number of bidders, which pooling auctions solves
- Use the winning bids only, since they equal the second-highest value under revenue equivalence; the losing bids carry no information about values and can be dropped from the analysis
<!-- YW5zOjA= -->
> Foundation 5 (empirics). In a symmetric BNE the bid function is strictly increasing, so the distribution $G$ of a rival's bid is the image of the value distribution. A bidder with value $\theta$ maximises $(\theta-b)G(b)^{n-1}$, and the first-order condition gives $\theta=b+G(b)/((n-1)g(b))$: each bid maps into a value using only the bid distribution (the Guerre–Perrigne–Vuong approach). The markup $n/(n-1)$ is specific to uniform values; truthful bidding belongs to second-price auctions; revenue equivalence concerns expected revenue, not each winning bid. Threats: unobserved heterogeneity across auctions (which makes bids correlated), common values, risk aversion, collusion, and endogenous entry.
> Ref: Lecture 8 slides, "First-price auction: the trade-off" and "the equilibrium" (PDF pp. 100–109); Tadelis (2013) §13.1.3 (pp. 276–279); Guerre, Perrigne and Vuong (2000), Econometrica (literature, outside the readings)
> Similar: Simulados/quiz-lecture07-3-auctions (first-price equilibrium bid)

Q: In Spence's model, productivity is $\theta_H$ with probability $p$ and $\theta_L<\theta_H$ otherwise; education $e\ge0$ is unproductive and costs $c_He$ or $c_Le$, with $c_H<c_L$; competitive employers pay expected productivity given their beliefs. When does the pooling outcome at $e=0$ Pareto dominate the least-cost separating equilibrium?
- Never, since the separating equilibrium reveals productivity and so allocates workers efficiently, while pooling wastes the information that employers could have used
- Always, since education is unproductive and both types save its cost when nobody studies, while employers earn zero expected profit in both outcomes
- Iff $p>1-c_H/c_L$: the high type then earns more from the pooled wage $p\theta_H+(1-p)\theta_L$ than from $\theta_H-c_H(\theta_H-\theta_L)/c_L$, and the low type always gains
- Iff $p>c_H/c_L$: the high type then earns more from the pooled wage $p\theta_H+(1-p)\theta_L$ than from $\theta_H-c_H(\theta_H-\theta_L)/c_L$, and the low type always gains
<!-- YW5zOjI= -->
> Foundation 2 (solution conditions and the Pareto benchmark). In the least-cost separating PBE the low type is indifferent between $e=0$ at wage $\theta_L$ and mimicking: $\theta_H-c_Le_H=\theta_L$, so $e_H=(\theta_H-\theta_L)/c_L$ and the high type nets $\theta_H-c_H(\theta_H-\theta_L)/c_L$. In the pooling outcome both earn $p\theta_H+(1-p)\theta_L$. The low type gains ($>\theta_L$); the high type gains iff $(1-p)(\theta_H-\theta_L)<(c_H/c_L)(\theta_H-\theta_L)$, i.e. $p>1-c_H/c_L$; employers earn zero in both. With unproductive education there is no allocation to improve (both types are employed either way), so information has no social value here; the separating equilibrium is not efficient for that reason alone, but it is not always dominated either.
> Ref: Gibbons (1992) §4.2.B (pp. 190–210); Lecture 7 slides, "Summary: separating vs. pooling" and "Akerlof and Spence" (PDF pp. 90–92); Tadelis (2013) §16.1 (pp. 319–323)
> Similar: Simulados/quiz-lecture08-2-signaling-mba-spence (separating education levels)

Q: Spence's model says that a credential can raise wages without raising productivity. Which empirical design tests the signaling value of a credential, and what is its main threat?
- Compare people scoring just above and just below the pass mark of a high-school-equivalency exam, across states with different pass marks; a wage gap at equal skill is the signal's value
- Regress wages on years of schooling across workers; a positive coefficient shows that education is a signal, since a human-capital effect would make wages rise with productivity, not with schooling
- Compare the wages of workers before and after an education reform that lengthens compulsory schooling; any wage gain from the extra year shows that employers use schooling as a signal of ability
- Survey employers about whether they value diplomas; if most say yes, education works as a signal, and the answer also measures how much of the return to schooling is pure signaling
<!-- YW5zOjA= -->
> Foundation 5 (empirics). Signaling predicts that the credential itself, holding skill fixed, raises wages; human capital predicts that skill does. Designs that hold skill fixed and vary only the credential identify the signaling effect: people with nearly identical scores on either side of a passing threshold (Tyler, Murnane and Willett's GED study), or "sheepskin" jumps at degree completion beyond the effect of years. A schooling coefficient mixes both channels plus ability bias; a compulsory-schooling reform raises skill as well as credentials. Threats: the threshold may sort on unobserved traits (retaking the exam), and the credential may change behaviour (further study).
> Ref: Lecture 7 slides, "Spence (1973): education as a signal" (PDF p. 69); Tadelis (2013) §16.1 (pp. 319–323); Tyler, Murnane and Willett (2000), QJE (literature, outside the readings)
> Similar: Simulados/quiz-lecture08-2-signaling-mba-spence (education as a signal)

Q: Which statement of a perfect Bayesian equilibrium, as Tadelis defines it, is correct and complete?
- A profile $\sigma^*$ is a PBE iff it is a Bayesian Nash equilibrium and beliefs follow Bayes' rule on the equilibrium path; what players would do at unreached information sets is left free, as in any Nash equilibrium
- A pair $(\sigma^*,\mu)$ is a PBE iff $\sigma^*$ is sequentially rational given $\mu$ on the path and $\mu$ follows Bayes' rule at every information set, including those that $\sigma^*$ reaches with probability zero
- A profile $\sigma^*$ is a PBE iff it is a subgame-perfect equilibrium of the game in which Nature moves first; with Nature at the root, every information set starts a subgame and beliefs are not needed
- A pair $(\sigma^*,\mu)$ is a PBE iff $\sigma^*$ is sequentially rational given $\mu$ at every information set, and $\mu$ follows Bayes' rule at every set $\sigma^*$ reaches with positive probability; elsewhere it is free
<!-- YW5zOjM= -->
> Foundation 4 (how the result is stated). The PBE is a pair: a strategy profile and a belief system. Requirements: beliefs at every information set; sequential rationality at every information set, on or off the path, given those beliefs; Bayes' rule wherever it applies (sets reached with positive probability); off-path beliefs unrestricted in Tadelis's version (refinements restrict them later). The first option is just a BNE: it keeps non-credible threats such as fighting after an entry that never happens. Bayes' rule cannot be applied off the path (division by zero), and Nature's move at the root does not create subgames when later information sets are not singletons.
> Ref: Lecture 7 slides, "Requirements of sequential rationality" and "Perfect Bayesian equilibrium: definition" (PDF pp. 58–64); Tadelis (2013) §15.2 (pp. 307–312)
> Similar: Simulados/quiz-lecture08-1-pbe-beliefs (on- and off-path beliefs)

## hard

Q: In a first-price sealed-bid auction, $n\ge2$ risk-neutral bidders have values drawn independently from the uniform distribution on $[0,1]$; the seller sets a public reserve price $r\in(0,1)$ and bids below $r$ are discarded. What is the symmetric equilibrium bid of a bidder with value $\theta\ge r$?
- $b(\theta)=\dfrac{(n-1)\theta}{n}+\dfrac{r}{n}$, a linear rule that shifts every bid up by $r/n$, so $b(r)=r$ and the reserve price is passed on one for one to every bidder
- $b(\theta)=\dfrac{(n-1)\theta}{n}$ for every $\theta\ge r$, as without a reserve price, since the reserve price only screens out low values and leaves the bidding trade-off of the others unchanged
- $b(\theta)=\dfrac{(n-1)\theta^n+r^n}{n\theta^{n-1}}$, so $b(r)=r$, bids rise with $r$, and the effect fades as $\theta$ grows, since a high-value bidder rarely faces only rivals below $r$
- $b(\theta)=\dfrac{(n-1)\theta^n+r^n}{n\theta^{n-1}}$, so $b(r)=r$, but bids fall with $r$, since the reserve price drives low-value rivals out and so leaves fewer rivals to compete with
<!-- YW5zOjI= -->
> A bidder with value $\theta\ge r$ who bids as type $x\ge r$ wins with probability $x^{n-1}$ and pays $b(x)$. The first-order condition at $x=\theta$ is $\frac{d}{d\theta}\bigl[b(\theta)\theta^{n-1}\bigr]=(n-1)\theta^{n-1}$, and the boundary condition is $b(r)=r$ (the lowest participating type wins only when everyone else is below $r$ and pays the reserve). Integrating, $b(\theta)\theta^{n-1}=r^n+\frac{n-1}{n}(\theta^n-r^n)$, so $b(\theta)=\frac{(n-1)\theta^n+r^n}{n\theta^{n-1}}=\theta-\frac{\theta^n-r^n}{n\theta^{n-1}}$. Then $\partial b/\partial r=r^{n-1}/\theta^{n-1}>0$, shrinking as $\theta$ grows. The linear rule fails the first-order condition, and the second option ignores the boundary condition; the fourth gets the sign wrong.
> Ref: Lecture 8 slides, "First-price auction: the equilibrium" and "When revenue equivalence fails" (PDF pp. 104–109, 120–123); Tadelis (2013) §13.1.3–13.1.4 (pp. 276–282)
> Similar: Simulados/quiz-topic-T17-auctions-hard (reserve prices across formats)

Q: In the Lecture 7 signaling game, a worker is $H$ with probability $p$ or $L$; she chooses education ($E$, cost $c_H$ or $c_L$, $0<c_H<c_L$) or not ($NE$); the firm sees only that choice and hires ($J$) or not; hiring pays the firm $\pi$ from $H$ and $0$ from $L$, and the wage is $w$, with $\pi>w>0$. Let $p<w/\pi$ and $c_L<w$. In the PBE where $H$ always studies, $L$ studies with probability $\sigma$ and the firm hires after $E$ with probability $\rho$ and never after $NE$, what are $\sigma$ and $\rho$?
- $\sigma=\dfrac{p(\pi-w)}{(1-p)w}$ and $\rho=\dfrac{c_H}{w}$: the firm's indifference after $E$ pins $\sigma$, and the high type's indifference between studying and not pins $\rho$
- $\sigma=\dfrac{p(\pi-w)}{(1-p)w}$ and $\rho=\dfrac{c_L}{w}$: the firm's indifference after $E$ pins $\sigma$, and the low type's indifference between studying and not pins $\rho$
- $\sigma=\dfrac{(1-p)w}{p(\pi-w)}$ and $\rho=\dfrac{c_L}{w}$: the firm's indifference after $E$ pins $\sigma$, and the low type's indifference between studying and not pins $\rho$
- $\sigma=\dfrac{w}{\pi}$ and $\rho=\dfrac{c_L}{w}$: the low type studies exactly as often as the firm's cutoff belief, and the low type's indifference between studying and not pins $\rho$
<!-- YW5zOjE= -->
> The firm mixes after $E$ only if indifferent: $\Pr(H\mid E)\pi-w=0$, i.e. $\Pr(H\mid E)=w/\pi$. Bayes' rule gives $\Pr(H\mid E)=p/(p+(1-p)\sigma)$, so $p/(p+(1-p)\sigma)=w/\pi$ and $\sigma=p(\pi-w)/((1-p)w)$, below $1$ exactly when $p<w/\pi$. The low type mixes only if indifferent: $\rho w-c_L=0$, so $\rho=c_L/w<1$. The high type then strictly prefers $E$: $\rho w-c_H=c_L-c_H>0$. After $NE$ only $L$ is there, so not hiring is optimal. The first option makes the wrong type indifferent; the third inverts the Bayes ratio; the fourth confuses the posterior with the mixing probability.
> Ref: Lecture 7 slides, "The signaling game", "Beliefs and Bayes' rule" and "Summary: separating vs. pooling" (PDF pp. 70–73, 90); Tadelis (2013) §16.1 (pp. 319–323), §15.2 (pp. 307–312)
> Similar: Simulados/quiz-topic-T18-pbe-hard (semi-separating PBE)
