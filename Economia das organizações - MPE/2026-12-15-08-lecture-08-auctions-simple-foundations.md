---
quiz: "2026-12-15 · 08 · Lecture 8 — Auctions: private and common values, second- and first-price, revenue equivalence, winner's curse (simple foundations quiz, 10 questions: 9 foundations, 1 collusion)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  collusion: "Application: collusion in auctions"
---

## foundations

Q: The slides model an auction with independent private values as a Bayesian game. Which description is that model?
- Each bidder's value is the same unknown number, about which bidders receive private signals, and bids are functions of those signals only
- Each bidder privately knows her value, drawn independently from a known F; she bids as a function of it and gets value minus price if she wins
- Each bidder's value depends on her own and the others' information, drawn jointly, and a strategy is one bid chosen before learning her value
- Each bidder knows every value, since all values come from a commonly known distribution, so the auction is a game of complete information
<!-- YW5zOjE= -->
> Foundation 1 (formal setup). Players are bidders; a type is a value $\theta_i$ that depends only on $i$'s own preferences; types are independent draws from $F$ on $[\underline\theta,\bar\theta]$, which is common knowledge; a strategy is a bid function $b_i(\theta_i)$; payoffs are $\theta_i-p$ if $i$ wins and 0 otherwise (risk neutrality). The first option is the common-values model; knowing the distribution is not knowing the draws; and a Bayesian strategy assigns an action to every type.
> Ref: Lecture08.pdf, "Auctions as Bayesian games: independent private values" (PDF p. 82, slide 38); Tadelis (2013) §13.1 (p. 272)
> Similar: Simulados/quiz-lecture07-3-auctions

Q: Two oil firms bid for a field whose amount of oil is unknown; each firm runs a test and gets a signal, High or Low, correlated with the true value. How do the slides classify this auction, and why?
- Private values, since each firm has its own test result, and a value that depends on private information is a private value
- Private values, since each firm's profit from the field depends on its own costs, which no other firm knows or can estimate
- Neither, since values that are uncertain to everybody cannot be modelled as a Bayesian game, which needs each player to know her type
- Common values: the field's value is the same for all firms, and each firm's signal is only partial information about it
<!-- YW5zOjM= -->
> Foundation 1 (formal setup). With common values the true value is the same for everybody but nobody knows it; types are signals, and a bidder's expected value depends on the others' signals too. With private values each bidder's value depends only on her own information. Signals as types keep the Bayesian-game structure. The classification drives the analysis: the winner's curse exists only with common values.
> Ref: Lecture08.pdf, "Common values vs. private values" (PDF p. 77, slide 37); Tadelis (2013) §13.2 (pp. 282–285)
> Similar: Simulados/quiz-lecture07-3-auctions (the oil field)

Q: In the second-price sealed-bid auction, the slides note that "the bid decides whether $i$ wins, but not how much she pays". Why does this make bidding one's value weakly dominant?
- Because the price is set by the rivals: changing the bid only changes when you win, and bidding your value wins exactly when winning pays
- Because bidding your value maximises your probability of winning, and in a second-price auction winning is always profitable for you
- Because the rivals also bid their values, so bidding yours ensures that you pay your own value, which leaves you indifferent to winning
- Because the seller rewards truthful bids with a lower price, which makes any bid below or above one's value a costly mistake to make
<!-- YW5zOjA= -->
> Foundation 2 (the dominance argument). Let $B_{-i}$ be the highest rival bid. Bidding less than $\theta_i$ loses only when $b_i<B_{-i}<\theta_i$, where winning would have paid $\theta_i-B_{-i}>0$; bidding more wins extra only when $\theta_i<B_{-i}<b_i$, a loss. No belief about rivals is needed, so the result does not depend on the number of bidders or on the distribution. A higher bid wins more often, so truthful bidding does not maximise the chance of winning; and the winner pays $B_{-i}$, not her own value.
> Ref: Lecture08.pdf, "Second-price auction: payoffs" and "Why bidding your value is weakly dominant" (PDF pp. 90, 95, slides 41–42); Tadelis (2013) §13.1.1 (pp. 272–275)
> Similar: Simulados/quiz-lecture07-3-auctions (bidding regions)

Q: The slides say the first-price auction has no dominant strategy and must be solved as a Bayesian Nash equilibrium. Why?
- Because the first-price auction has a dominant strategy after all, bidding half one's value, which stays the same with any number of rivals
- Because in a first-price auction bids are public, so each bidder can react to the others' bids, which makes the auction a dynamic game
- Because the winner pays her own bid, so the best shading trades margin against the chance of winning, which depends on the others' bids
- Because in a first-price auction bidders know each other's values, so they best-respond to the values rather than to strategies
<!-- YW5zOjI= -->
> Foundation 2 and 3 (the condition and why beliefs are needed). Bidding one's value earns zero even when winning, so bidders shade: a lower bid raises $\theta_i-b_i$ but lowers the probability of winning, and that probability depends on the rivals' bid functions. Each type's bid must be a best response to the others' strategies given beliefs about their values: a BNE. With two uniform bidders the BNE is $b(\theta)=\theta/2$, but that depends on $n$; bids are sealed; values are private.
> Ref: Lecture08.pdf, "First-price auction: the trade-off" and "First-price auction: the equilibrium" (PDF pp. 103, 106, slides 44–45); Tadelis (2013) §13.1.3 (pp. 276–279)
> Similar: Simulados/quiz-group-G3-lectures-7-8-foundations-2026-12-14 (first-price BNE)

Q: The slides state the revenue equivalence theorem (Vickrey, 1961; Myerson, 1981) under four conditions. Which list is it?
- Values common to all bidders, risk-averse bidders, an open auction format, and a reserve price set above the lowest possible value
- Types drawn independently from a well-behaved distribution, risk-neutral bidders, the highest type wins, and the lowest type expects zero
- Symmetric, risk-neutral bidders, sealed bids, and a seller who announces the number of bidders before the auction begins
- Bidders who bid their values, a winner who pays the second-highest bid, and seller revenue equal to the highest value in every auction
<!-- YW5zOjE= -->
> Foundation 4 (how the result is stated). Under those conditions, with independent private values, every auction gives the seller the same expected revenue and each bidder type the same expected payoff. In the slides' example (two bidders, uniform values) both formats give 1/3: bidders shade in the first-price auction, but the winner pays her own bid, and the two effects offset. Revenue is the second-highest value in a second-price auction, not the highest; common values and risk aversion are cases where the theorem fails.
> Ref: Lecture08.pdf, "Revenue equivalence" and "First-price auction: expected revenue" (PDF pp. 112, 119, slides 47, 49); Tadelis (2013) §13.1.4 (pp. 279–282)
> Similar: Simulados/quiz-lecture07-3-auctions (expected revenue with n bidders)

Q: The slides list cases in which "the format matters" because revenue equivalence fails. Which pairing of a failed assumption with its consequence matches the slides?
- Risk-averse bidders bid less aggressively in a first-price auction, so the second-price auction raises more revenue for the seller
- Collusion is harder in open auctions, because bidders cannot see each other's bids and so cannot detect a deviation from the ring
- With few bidders a reserve price always lowers revenue, since it risks leaving the object unsold, so the seller should set none
- Risk-averse bidders bid more aggressively in a first-price auction, to avoid losing, so the first-price format raises more revenue
<!-- YW5zOjM= -->
> Foundation 3 (assumptions and what each buys). Risk neutrality is what makes shading exactly offset paying one's own bid; a risk-averse bidder fears losing and shades less, so the first-price auction raises more. The other failures listed: open auctions make collusion easy to monitor and punish; with few bidders a reserve price can raise revenue despite the risk of not selling; and common values bring the winner's curse.
> Ref: Lecture08.pdf, "When revenue equivalence fails" (PDF p. 123, slide 50); Tadelis (2013) §13.1.4 (pp. 279–282)
> Similar: Simulados/quiz-lecture07-3-auctions (risk aversion and format choice)

Q: In the slides' oil-field example, a firm that bids its expected value given a High signal loses 1.25 on average. Which statement of the winner's curse matches the slides?
- Winning is bad news about the value: a rational bidder conditions on winning and bids below her expected value given her own signal
- The winner pays more than the second-highest bidder would have paid, so the winner's curse disappears in a second-price auction
- Bidders with high signals should bid above their expected value, since winning confirms that their own signal was right after all
- The winner's curse means the highest bidder always loses money, so rational firms should stay away from common-value auctions
<!-- YW5zOjA= -->
> Foundation 4 (the formal statement). You win precisely when the rival's signal was lower: conditional on winning against a Low signal the field is worth 20, not 25. A rational bidder bids below $E[v\mid\text{own signal}]$, using $E[v\mid\text{own signal, winning}]$; bidders who do not are "cursed" and overpay. The curse concerns common values in any format, and rational bidders who shade correctly avoid losses, so there is no reason to stay away.
> Ref: Lecture08.pdf, "Common values: an example" and "The winner's curse" (PDF pp. 125, 129, slides 51–52); Tadelis (2013) §13.2 (pp. 282–285)
> Similar: Simulados/quiz-lecture07-3-auctions (the oil field)

Q: In a first-price auction with $n$ bidders whose values are independent and uniform on $[0,1]$, the slides give the equilibrium bid $b(\theta_i)=\frac{n-1}{n}\theta_i$ and apply it to the 13 students in the room. What does each student bid, and what is the lesson?
- Half of her value, as with two bidders, since in a first-price auction the equilibrium bid does not depend on the number of rivals
- Her full value, since with more than a few bidders competition removes all shading and the first-price auction becomes second-price
- Twelve-thirteenths of her value: more competition means less shading, and as the number of bidders grows, bids approach values
- One-thirteenth of her value, since each bidder's chance of winning falls with the number of rivals, and so does the value of bidding high
<!-- YW5zOjI= -->
> Foundation 4 (reading the result). With more rivals, shading is costlier because a lower bid loses to more people, so the bid moves toward the value; as $n\to\infty$ bidders bid their true valuations. With 13 bidders the bid is $12\theta/13$, not $\theta/2$ (the two-bidder case) and not yet $\theta$.
> Ref: Lecture08.pdf, "First-price auction: more bidders" (PDF p. 109, slide 46); Tadelis (2013) §13.1.3 (pp. 276–279)
> Similar: Simulados/quiz-lecture07-3-auctions (equilibrium bid with n bidders)

Q: The slides say that in mergers and acquisitions, bidding for a target is a common-value auction, and "the winner's curse helps explain why acquirers often overpay". Which test fits, and what is the main threat?
- Compare acquirers' stock returns with targets' returns around each deal; the threat is that targets are usually much smaller firms
- Test whether acquirer returns fall when more firms bid or the target's value is more uncertain; the threat is that hubris also explains it
- Count the deals in which the acquirer paid a premium over market value; the threat is that premiums are reported only for listed targets
- Survey CEOs on whether they think they overpaid for their targets; the threat is that CEOs who overpaid have since left the firm
<!-- YW5zOjE= -->
> Foundation 5 (empirics). The curse is stronger with more rivals (winning means beating more signals) and with more uncertainty about the common value, so the prediction is a comparative static on returns to winners. Premiums are expected in any takeover and do not by themselves show overpayment. The threat: overconfident managers (hubris) also overbid more in contested deals, so the test must separate naive bidding from rational shading, for example by checking whether frequent bidders learn.
> Ref: Lecture08.pdf, "Auctions and organizations" and "The winner's curse" (PDF pp. 129, 133, slides 52–53); Tadelis (2013) §13.2 (pp. 282–285)
> Similar: Simulados/quiz-lecture07-3-auctions (common values)

## collusion

Q: Among the cases where revenue equivalence fails, the slides write: "Collusion: open auctions make it easy to monitor and punish deviators (repeated games!)". Why does an open format help a bidding ring?
- Every bid is seen at once, so a ring member who bids against the agreement is detected and can be punished right away
- Bidders cannot communicate in an open auction, so a ring cannot form there, and collusion appears only in sealed-bid auctions
- The seller observes all bids, so it can detect the ring and cancel the auction before the object is sold, which deters collusion
- The winner pays about the second-highest value, so colluding bidders gain nothing at all by agreeing among themselves to bid low
<!-- YW5zOjA= -->
> Application (collusion). A ring is a repeated-game agreement: members keep bids low, and a deviator who wins the object must be punished. In an open ascending auction a deviation is seen as it happens, and the others can respond within the same auction by bidding up; in a sealed-bid auction a deviation is seen only afterwards, if at all. Monitoring is what makes the punishment start, as in tacit collusion; this is why design includes "protection against collusion".
> Ref: Lecture08.pdf, "When revenue equivalence fails" and "Auctions and organizations" (PDF pp. 123, 133, slides 50, 53); Lecture05.pdf, "Grim trigger: is it an SPE?" (PDF p. 71, slide 29); Tadelis (2013) §10.4 (pp. 201–204)
> Similar: Simulados/quiz-topic-T13-collusion-price-wars-hard-2026-11-13
