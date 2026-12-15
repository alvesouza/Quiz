---
quiz: "2026-12-15 · 06 · Lecture 6 — Folk theorem, bargaining and Bayesian games, with outsourcing (simple foundations quiz, 10 questions: 8 foundations, 2 moral hazard)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  moral-hazard: "Application: hidden behaviour of suppliers in outsourcing"
---

## foundations

Q: In the slides' prisoner's dilemma, (M, m) pays (4, 4), (F, f) pays (1, 1), (F, m) pays (5, −1) and (M, f) pays (−1, 5). Which average payoff pair does the folk theorem say can be (approximately) sustained by a subgame-perfect equilibrium when $\delta$ is close to 1?
- (4.5, 4.5), since patient players can take turns at the temptation payoff 5 and each earn more than mutual cooperation gives them
- (0.5, 4), since every feasible payoff pair can be sustained when the players are patient enough, including pairs below the Nash payoff
- (3, 2), since it is an average of stage outcomes and gives each player strictly more than her stage Nash payoff of 1
- (5, −1), since it is a stage outcome, and any outcome of the stage game can be repeated forever as a subgame-perfect equilibrium
<!-- YW5zOjI= -->
> Foundation 4 and 2 (the folk theorem and its conditions). The theorem needs a feasible payoff (an average of stage outcomes: the gray area) that gives every player strictly more than a stage Nash payoff (the red area). (3, 2) is a mix of (4, 4), (5, −1) and (1, 1) with weights 4/9, 1/6 and 7/18, and both entries exceed 1. (4.5, 4.5) is not feasible, since no outcome has a sum above 8 (taking turns at the temptation gives 2 each); (0.5, 4) and (5, −1) give a player no more than her Nash payoff, so she would rather defect.
> Ref: Lecture06.pdf, "The folk theorem" and "The folk theorem in the prisoner's dilemma" (PDF pp. 18, 21, slides 10–11); Tadelis (2013) §10.6 (pp. 209–212)
> Similar: Simulados/quiz-lecture05-3-folk-theorem (the feasible set of the prisoner's dilemma)

Q: In the slides' second prisoner's dilemma, (M, m) pays (2, 2), (F, f) pays (0, 0) and a lone defector gets 3 against −1; tit-for-tat is a subgame-perfect equilibrium if and only if $\delta=1/3$. What does this knife-edge case show?
- That tit-for-tat can be subgame perfect, but in that game only at one exact discount factor, a fragile way to sustain cooperation
- That tit-for-tat is subgame perfect for every discount factor above 1/3, so with patient players it does as well as grim trigger
- That tit-for-tat is subgame perfect only when players are impatient, since patient players always prefer to forgive a defection
- That tit-for-tat is never subgame perfect, since the conditions on and off the path ask for discount factors that never coincide
<!-- YW5zOjA= -->
> Foundation 4 (reading a result). The on-path check needs $\delta\ge1/3$, while the off-path checks (punish after a defection, accept punishment after one's own) need $\delta\le1/3$; all four hold only at $\delta=1/3$. Patience helps on the path and hurts off it, so tit-for-tat is not a robust equilibrium, unlike grim trigger, whose punishment is a stage equilibrium. In the first game no $\delta$ works; here exactly one does.
> Ref: Lecture06.pdf, "Tit-for-tat: is it an SPE?" and "Tit-for-tat can be an SPE: a knife-edge case" (PDF pp. 12–13, slides 7–8); Tadelis (2013) §10.3 (pp. 196–201)
> Similar: Simulados/quiz-lecture05-2-grim-trigger

Q: In the ultimatum game over a surplus of 1, player 1 proposes $(x_1,1-x_1)$ and player 2 accepts or rejects. Backward induction assumes that player 2 accepts when she is indifferent, at $x_1=1$. What does this assumption buy?
- It makes the outcome fair, since a responder who accepts at indifference forces the proposer to leave her at least half of the surplus
- Nothing essential, since a responder who rejects at indifference with some probability leads to the same equilibrium, with $x_1=1$ again
- It makes player 2's strategy simpler, since she then accepts every offer, which is the only strategy available to her in this game
- It gives player 1 a best response: if player 2 might reject $x_1=1$, player 1 would want the largest $x_1<1$, which does not exist
<!-- YW5zOjM= -->
> Foundation 3 (assumptions and what they buy). Player 2 accepts every $x_1<1$ (something beats nothing). At $x_1=1$ she is indifferent, and if she rejected with positive probability, player 1's problem would have no maximum on $[0,1)$, so no equilibrium would exist. Acceptance at indifference gives the unique SPE $s_1^*=1$, $s_2^*(x_1)=A$ for all $x_1$: all bargaining power goes to the proposer, which is the opposite of a fair split. Player 2's strategy set contains every acceptance rule $s_2:[0,1]\to\{A,R\}$.
> Ref: Lecture06.pdf, "The ultimatum game: strategies and equilibrium" (PDF p. 27, slide 14); Tadelis (2013) §11.1 (pp. 222–224)
> Similar: Simulados/quiz-lecture04-2-ultimatum-finite-offers

Q: In two-period alternating offers, player 1 proposes $(x_1,1-x_1)$; if player 2 rejects, she proposes in period 2 and player 1 accepts or rejects, after which nobody gets anything; player $i$ discounts period 2 by $\delta_i$. Why does player 1 offer player 2 exactly $\delta_2$?
- Because player 1 proposes first and so keeps the larger share, while player 2 gets the part of the surplus that discounting destroys
- Because rejecting gives player 2 the whole surplus one period later, worth $\delta_2$ to her today, so player 1 offers her exactly that
- Because player 2 accepts only offers at least as good as an equal split, discounted once, so player 1 offers her $\delta_2/2$
- Because player 1 must compensate player 2 for the delay, so she offers $1-\delta_2$, the part of the surplus player 2 loses by waiting
<!-- YW5zOjE= -->
> Foundation 2 (the equilibrium condition). Period 2 is an ultimatum game in which player 2 keeps everything, so her value from rejecting is $\delta_2\cdot1$. Player 1 offers the least player 2 accepts, $1-x_1=\delta_2$, and agreement is immediate with $(1-\delta_2,\delta_2)$: "the proposer offers the other player exactly what she would get by waiting". A more patient player 2 gets more. $1-\delta_2$ is player 1's share, not player 2's.
> Ref: Lecture06.pdf, "Alternating offers: two periods" and "Alternating offers: backward induction" (PDF pp. 28, 31, slides 15–16); Tadelis (2013) §11.2 (pp. 224–228)
> Similar: Simulados/quiz-lecture04-2-ultimatum-finite-offers

Q: With equal discount factors $\delta$, Rubinstein's infinite-horizon split is $(1/(1+\delta),\ \delta/(1+\delta))$, so the first proposer gets more. Where does this first-mover advantage come from, according to the slides, and when does it vanish?
- From player 1's greater patience, since the first proposer is by assumption the more patient player; it vanishes when both are equally patient
- From player 1's right to make a take-it-or-leave-it offer, which she never loses; it vanishes only if player 2 gets to make the first offer
- From the delay between offers, a friction: as offers become very frequent, equally patient players come to split the surplus half and half
- From the finite horizon, since the last proposer gets everything; it vanishes once the game has no last period and goes on forever
<!-- YW5zOjI= -->
> Foundation 4 (reading the result). With $\delta_i=e^{-r_i\Delta}$ and the interval $\Delta\to0$, the split tends to $(r_2/(r_1+r_2),\ r_1/(r_1+r_2))$: the more patient player (lower $r_i$) gets more, and equal patience gives one half each. The advantage is the cost the responder pays by waiting one interval. The first option assumes what the formula does not (the discount factors are equal here); the infinite-horizon game is exactly where the advantage is computed, so it does not vanish with the horizon.
> Ref: Lecture06.pdf, "Alternating offers: t periods and infinite horizon" and "The first-mover advantage" (PDF pp. 40, 43, slides 19–20); Tadelis (2013) §11.3 (pp. 228–229)
> Similar: Simulados/quiz-lecture04-3-rubinstein-legislative

Q: To model Chamberlain's uncertainty about Hitler's intentions, the slides express Chamberlain's beliefs about Hitler's types as probabilities that are common knowledge, and add Nature as a player (Harsanyi). What does this step buy?
- It turns a game whose payoffs are not common knowledge into a game of imperfect information with a known structure, which standard tools solve
- It makes Hitler's type known to Chamberlain, since the prior probabilities reveal which type Nature has drawn in each play of the game
- It removes the need for beliefs, since with Nature as a player the game can be solved by backward induction from the terminal nodes
- It lets each player hold any belief she likes about the others' types, since a common prior fixes only the beliefs of the uninformed side
<!-- YW5zOjA= -->
> Foundation 1 and 3 (formal setup and the common-prior assumption). A Bayesian game has players, type spaces $\Theta_i$, a common prior $P$ over type profiles, actions and payoffs $u_i(a,\theta)$; Nature draws types, each player privately learns her own, then players act. The common prior "closes" the model: every player's beliefs are derived from the same $P$ by Bayes' rule, and everybody knows this. Chamberlain still does not know the type, he holds beliefs about it, and those beliefs are what the analysis uses.
> Ref: Lecture06.pdf, "Types" and "Bayesian games" (PDF pp. 57, 59, slides 27–28); Tadelis (2013) §12.1.1–12.1.2 (pp. 246–249)
> Similar: Simulados/quiz-lecture07-1-bayesian-nash

Q: In the slides' Munich game, Chamberlain concedes because $U(C)=0.6\cdot3+0.4\cdot1=2.2>U(N)=2$; the belligerent type then goes to war. The slides add: "With hindsight, conceding looks like a mistake. Given his beliefs, it was a best response." What does this illustrate?
- That a Bayesian Nash equilibrium judges choices by the outcome that occurred, so Chamberlain's equilibrium choice was a mistake after all
- That a Bayesian Nash equilibrium judges each choice by its expected payoff given the beliefs held, here 2.2 for conceding against 2 for not
- That Chamberlain's beliefs were wrong, so the profile is not an equilibrium: a Bayesian Nash equilibrium needs beliefs equal to the true type
- That the belligerent type should have had probability one in the model, since the type that is realised is the one that determines payoffs
<!-- YW5zOjE= -->
> Foundation 2 (the BNE condition). Each type of each player best-responds given her beliefs about the others' types: $U_i(s_i(\theta_i),s_{-i},\theta_i)=\max_{a_i}U_i(a_i,s_{-i},\theta_i)$. Choices are evaluated ex ante, before the type is revealed; an unlucky draw does not make a choice irrational. Equilibrium requires beliefs consistent with the common prior, not knowledge of the realised type.
> Ref: Lecture06.pdf, "The Munich Agreement: solving the game" and "Bayesian Nash equilibrium" (PDF pp. 53, 63, slides 26, 30); Tadelis (2013) §12.1.3 (pp. 249–252)
> Similar: Simulados/quiz-lecture07-1-bayesian-nash

Q: The slides say that "reputation, certifications and audits raise $p$, and so they make outsourcing possible", where $p$ is the buyer's belief that a supplier is responsible. Which test fits this claim, and what is the main threat?
- Survey multinationals about how much they trust their suppliers; the threat is that trust is hard to define and to measure in a questionnaire
- Count labour scandals before and after a certification scheme; the threat is that the press covers some industries more than others
- Compare profits of firms that outsource with those that produce in-house; the threat is that larger firms outsource more often
- Test whether hiring of certified suppliers rises once certification starts; the threat is that the certified were responsible already
<!-- YW5zOjM= -->
> Foundation 5 (empirics). The model predicts a threshold: buyers hire when their belief reaches 2/5, so a credible signal that raises $p$ should raise hiring of the suppliers it covers. The test is the response of hiring decisions to the arrival of certification. Selection is the threat: responsible suppliers are the ones most willing to certify, so certification may sort types rather than raise beliefs about a given supplier. Scandal counts mix behaviour with detection, and profit comparisons do not isolate beliefs.
> Ref: Lecture06.pdf, "How much trust is needed?" (PDF p. 76, slide 36); Tadelis (2013) §12.1 (pp. 246–252)
> Similar: Simulados/quiz-lecture07-1-bayesian-nash

## moral-hazard

P: A multinational decides whether to hire (H) a supplier or produce in-house (N). The supplier acts responsibly (R) or irresponsibly (I); a responsible type finds R dominant and an irresponsible type finds I dominant. The multinational observes neither the type nor the action, and believes the supplier is responsible with probability $p$. Hiring gives it 2 if the supplier acts responsibly and −2 if irresponsibly; not hiring gives it −1 against a responsible type and 0 against an irresponsible one.

Q: Which statement matches the Bayesian Nash equilibrium the slides find?
- The multinational hires only if it can rule out the irresponsible type, since hiring an irresponsible supplier costs it more than it can ever gain
- The multinational never hires, since the irresponsible type acts irresponsibly whatever the multinational does, so hiring is a dominated choice
- The multinational hires when $p\ge2/5$, knowing that the irresponsible type will act irresponsibly, since the expected gain outweighs that risk
- The multinational hires when $p\ge1/2$, since it needs a responsible supplier to be more likely than an irresponsible one before taking the risk
<!-- YW5zOjI= -->
> Hidden behaviour (the moral-hazard side of outsourcing). Step 1: each supplier type plays its dominant action, $s_S=(R,I)$. Step 2: $U_M(H)=2p-2(1-p)=4p-2$ and $U_M(N)=-p$, so the multinational hires iff $p\ge2/5$. It hires knowing it will sometimes face irresponsible behaviour it cannot observe or prevent; "the firm that hires does not observe how the supplier behaves, but pays for its reputation". Hiring is not dominated: it pays 2 against a responsible supplier.
> Ref: Lecture06.pdf, "The outsourcing game" and "Solving for the Bayesian Nash equilibrium" (PDF pp. 68, 73, slides 33, 35); Tadelis (2013) §12.1.3 (pp. 249–252)
> Similar: Lecture07.pdf, "Solving for the Bayesian Nash equilibrium" (PDF p. 32, slide 19)

Q: After the Zara and Serra Gaúcha cases, courts held the hiring firm responsible. Suppose that, as a result, the multinational loses $L>2$ instead of 2 when its supplier acts irresponsibly. What happens in the model?
- The trust needed to hire, $L/(3+L)$, rises with the loss, which pushes multinationals to audit and certify suppliers before hiring them
- The trust needed to hire, $L/(3+L)$, falls with the loss, since a firm that bears the cost has more reason to hire carefully selected suppliers
- Nothing changes for the multinational, since liability changes only the supplier's payoffs, and the irresponsible type keeps playing I anyway
- The multinational always hires, since liability makes the supplier pay for the damage, so the multinational's payoff from hiring rises
<!-- YW5zOjA= -->
> Hidden behaviour and how to curb it. Hiring now gives $2p-L(1-p)$, against $-p$ for not hiring, so the multinational hires iff $p\ge L/(3+L)$, which equals 2/5 at $L=2$ and rises toward 1 as $L$ grows. Liability on the buyer makes it care more about the supplier's behaviour, so it hires less often unless audits, certification or reputation raise $p$: it is the buyer, not the supplier, who bears $L$ here. This comparative static is an application of the slides' model, not a slide statement.
> Ref: Lecture06.pdf, "This happens in practice" and "How much trust is needed?" (PDF pp. 67, 76, slides 32, 36); Tadelis (2013) §12.1.3 (pp. 249–252)
> Similar: Lecture07.pdf, "How much trust is needed?" (PDF p. 34, slide 20)
