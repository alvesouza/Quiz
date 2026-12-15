---
quiz: "2026-12-15 · 01 · Lecture 1 — Static games I: normal form, dominance and iterated elimination (simple foundations quiz, 10 questions: 9 foundations, 1 application)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  moral-hazard: "Application: moral hazard in a partnership"
---

## foundations

Q: The slides claim that any situation, static or dynamic, can be represented as a normal-form game "by suitably defining strategies". What makes this possible?
- Every dynamic game has the same equilibria as the simultaneous game in which all players move at once, so the order of moves can simply be dropped
- A strategy is a complete contingent plan, so one choice of strategy before play starts already fixes what a player does at every later point
- Players in a dynamic game observe each other's moves, so their payoffs can be summarised by the payoff of the first move, which is a static choice
- Normal-form games let each player revise her strategy after seeing the others' choices, which reproduces the sequence of moves of the dynamic game
<!-- YW5zOjE= -->
> Foundation 1 (formal setup). A strategy prescribes an action in every contingency that may arise (the chess player who decides in advance a move for every board position), so "even long dynamic interactions can be encoded as a one-shot choice of strategies". Timing is not dropped: it is folded into the strategies. In a normal-form game nobody observes or revises anything; and a dynamic game's equilibria are not those of a simultaneous version.
> Ref: Lecture01.pdf, "Static vs. dynamic choices" (PDF p. 26, slide 15) and "What is a strategy?" (PDF p. 30, slide 17); Tadelis (2013) Ch. 3, Def. 3.2 (p. 46), §7.2.3 (p. 143)
> Similar: Simulados/quiz-lecture01-1-normal-form (contingencies in a strategy)

Q: In the slides' prisoner's dilemma, player 1 gets −2 at (M, M), −5 at (M, F), −1 at (F, M) and −4 at (F, F), the first letter being her own action. What must be checked to conclude that F strictly dominates M for player 1?
- That (F, F) gives player 1 more than (M, M), since dominance compares the outcomes that each strategy produces when both players use the same strategy
- That F gives player 1 more than M on average over player 2's two strategies, since dominance compares expected payoffs under a uniform belief about player 2
- That F gives player 1 the highest payoff in the whole matrix, −1, since a strictly dominant strategy is the row that contains the best cell of the game
- That F beats M against each strategy of player 2 taken separately: −1 > −2 when player 2 plays M, and −4 > −5 when player 2 plays F
<!-- YW5zOjM= -->
> Foundation 2 (the condition). $s_i$ is strictly dominated by $s_i'$ if $u_i(s_i,s_{-i})<u_i(s_i',s_{-i})$ for all $s_{-i}\in S_{-i}$: the comparison is column by column, so no belief about the opponent is needed. Comparing (F, F) with (M, M) is a Pareto comparison, not a dominance check; an average under one belief only shows a best response to that belief; and holding the best cell says nothing about the other column.
> Ref: Lecture01.pdf, "Dominance" and "Example: the prisoner's dilemma" (PDF pp. 40–41, slides 23–24); Tadelis (2013) §4.1.1, Def. 4.1 (pp. 59–60), §3.2.1 (pp. 51–52)
> Similar: Simulados/quiz-lecture01-2-dominance-pareto

Q: The slides define Pareto dominance and conclude that "individually rational choices can lead to socially undesirable outcomes". Which condition is their definition of "profile s′ Pareto dominates profile s"?
- If and only if every player gets at least as much under s′ as under s, and at least one player gets strictly more under s′
- If and only if the sum of the players' payoffs is strictly larger under s′ than under s, whatever happens to each player
- If and only if every player gets strictly more under s′ than under s, so that the move from s to s′ leaves nobody indifferent
- If and only if most players get strictly more under s′ than under s, and no player loses more than the others gain
<!-- YW5zOjA= -->
> Foundation 2 (the Pareto benchmark). $u_i(s')\ge u_i(s)$ for all $i$ and $u_i(s')>u_i(s)$ for some $i$; a profile is Pareto optimal if nothing Pareto dominates it. In the prisoner's dilemma (M, M) Pareto dominates the equilibrium (F, F). A higher total is a utilitarian criterion that allows losers; "strictly more for all" is sufficient but too demanding as the definition; majority rules are not Pareto criteria.
> Ref: Lecture01.pdf, "Dominance and social dilemmas" (PDF p. 46, slide 26); Lecture02.pdf (PDF p. 16, slide 6); Tadelis (2013) §3.3.3, Def. 3.5 (p. 57)
> Similar: Simulados/quiz-lecture01-2-dominance-pareto (social dilemmas)

Q: In the pharmacy case (an avenue of 7 blocks, customers spread evenly and buying from the nearest store, identical prices and products), IESDS leaves only (4, 4), and the Lecture 2 recap says the prediction was sharp "because prices were fixed". What does that assumption buy?
- It makes every block equally profitable, so the chains are indifferent among locations and IESDS picks the middle block only as a tie-breaking convention
- It makes customers indifferent between the two stores, so each chain gets half of the avenue wherever it opens and location stops mattering at all
- It leaves location as the only way to win customers, so each chain moves toward its rival; if chains also set prices, they would want to move apart
- It guarantees that the outcome minimises total walking distance, since with fixed prices each chain opens where its own customers are best served
<!-- YW5zOjI= -->
> Foundation 3 (assumptions and what they buy). With prices fixed, the only lever is the catchment area, and moving toward the centre steals customers: blocks 1 and 7 are strictly dominated, then 2 and 6, then 3 and 5. With price competition, clustering would trigger a price war, so firms spread out to soften it. Customers are not indifferent (they buy from the nearest store), and the equilibrium (4, 4) does not minimise walking: the social optimum places the stores apart.
> Ref: Lecture01.pdf, "Mini case: where to open the pharmacy?" (PDF pp. 57–58, slides 32–33); Lecture02.pdf, "Recap: where to open the pharmacy?" (PDF p. 8, slide 3); Cases/Aula01_Farmacias_Solucao_Alunos (1).pdf; Tadelis (2013) §4.2 (pp. 63–69), §5.2.5 (p. 93)
> Similar: Tadelis (2013) Exercise 4.10 (Popsicle Stands)

Q: The slides contrast game theory with the decision problems of Microeconomics I. Which feature do they say is new in a game?
- Interdependence: each player's payoff depends on the actions of all players, so each must form expectations about what the others will do
- Bounded rationality: players no longer maximise a utility function, so their choices follow rules of thumb instead of preferences over outcomes
- Uncertainty: payoffs depend on random states drawn by Nature, so each player must maximise expected utility instead of plain utility
- Collective choice: the group picks one outcome for everybody, so individual preferences are replaced by a social welfare function
<!-- YW5zOjA= -->
> Foundation 1 (formal setup). Rationality is kept "as in Microeconomics I" (choices follow preferences represented by an expected-utility function); what changes is that $u_i$ is defined on the whole profile $s=(s_1,\dots,s_n)$. That is why players must reason about each other's reasoning. Nature and expected utility already appear in single-agent decisions, and games keep individual choice: nobody chooses for the group.
> Ref: Lecture01.pdf, "What is game theory?" (PDF pp. 5 and 9, slides 2–3); Tadelis (2013) Ch. 3 opening (pp. 43–45), §3.3.1 (p. 54)
> Similar: Lecture01.pdf, "Examples" (PDF p. 10, slide 4)

Q: Which statement about a strict dominant-strategy equilibrium $s^D$ matches the slides' propositions?
- If a profile is the unique survivor of IESDS, then it is a strict dominant-strategy equilibrium, since every round of IESDS removes a dominated strategy
- If $s^D$ is a strict dominant-strategy equilibrium, then it is the game's unique dominant-strategy equilibrium and the unique profile that survives IESDS
- If $s^D$ is a strict dominant-strategy equilibrium, then it is Pareto optimal, since no player can gain by switching to any other strategy of hers
- Every finite game has a strict dominant-strategy equilibrium, and IESDS always reaches it after a finite number of rounds of elimination
<!-- YW5zOjE= -->
> Foundation 4 (how results are stated). The two propositions run in one direction: a strict DSE is unique, and it is the only profile that survives IESDS (every other strategy is strictly dominated by the dominant one in round 1). The converse fails: a game can have a unique IESDS survivor although no player has a dominant strategy (the 3×3 example and the pharmacy case). The prisoner's dilemma shows that a strict DSE need not be Pareto optimal, and the battle of the sexes shows that it need not exist.
> Ref: Lecture01.pdf, "Dominant-strategy equilibrium" and "Iterated elimination of dominated strategies" (PDF pp. 43, 54, slides 25, 29); Tadelis (2013) §4.1.2, Prop. 4.1 (p. 61), §4.2.3, Prop. 4.2 (p. 68)
> Similar: Simulados/quiz-lecture01-3-iesds (dominant-strategy equilibrium and IESDS)

Q: The slides judge solution concepts by existence, uniqueness and invariance. Why do they say that uniqueness is hard to achieve?
- Because payoffs are known only up to small errors, so any prediction can be overturned by perturbing the payoffs by a small amount
- Because a solution concept that yields a unique prediction must give up existence, so the two criteria cannot hold in the same game
- Because players are rational only up to a finite number of levels, so each extra level of reasoning adds one more reasonable outcome
- Because each player's best action depends on what the others do, so games often have several profiles that fit the solution concept
<!-- YW5zOjM= -->
> Foundation 4 (what a solution concept promises). Uniqueness asks the concept to "narrow outcomes down to a small, reasonable set"; interdependence is what defeats it, as in the battle of the sexes or the side-of-the-road game with two equilibria. Sensitivity to small payoff changes is the separate criterion of invariance; existence and uniqueness are not mutually exclusive (the prisoner's dilemma has both); and levels of reasoning describe IESDS, not the source of multiplicity.
> Ref: Lecture01.pdf, "What are we looking for?" (PDF pp. 37–39, slide 22); Tadelis (2013) §3.3.2 (pp. 55–56)
> Similar: Simulados/quiz-lecture01-1-normal-form (the three criteria applied to dominant-strategy equilibrium)

Q: A researcher maps where rival pharmacy chains open stores along avenues in Brazilian cities. Which test fits the lecture's location model, and what is the main threat to it?
- Test whether stores sit where total walking distance is smallest, since the model predicts the outcome customers prefer; the threat is that walking costs are not observed
- Test whether a chain's profit rises with its distance to the nearest rival, since the model predicts spreading out; the threat is that profit is not reported by store
- Test whether rival stores sit closer together than the spread of customers explains; the threat is that customers cluster too, which also pulls stores together
- Count the stores each chain opens per avenue, since the model predicts exactly one store per chain; the threat is that some chains franchise their own stores
<!-- YW5zOjI= -->
> Foundation 5 (empirics). The testable prediction is clustering given evenly spread demand, so the benchmark must be where customers are, not a uniform avenue: an omitted demand hotspot (a hospital, a bus terminal) produces clustering without any strategic motive. The model predicts that stores are not where walking is minimised, and with fixed prices it predicts moving together, not apart; store counts are an assumption of the case, not a prediction.
> Ref: Lecture01.pdf, "Motivation: a pharmacy rivalry in Brasília" and the mini case (PDF pp. 56–58, slides 31–33); Tadelis (2013) §5.2.5 (pp. 93–94)
> Similar: Simulados/quiz-lecture01-3-iesds (the pharmacy case and walking distance)

Q: In laboratory one-shot prisoner's dilemmas paid in money, a sizeable share of subjects cooperates. What does this say about the slides' claim that a rational player never plays a strictly dominated strategy?
- It tests the payoffs, not the claim: dominance is about utilities, and subjects who care about their partner do not have the money matrix as their payoffs
- It refutes the claim, since a strictly dominated strategy is being chosen by rational adults who understood the money payoffs and were paid for real
- It shows that subjects reason one level beyond IESDS, since cooperating is a best response to the belief that the partner will cooperate as well
- It shows that the game was not one of complete information, since a subject who cooperates must doubt that the money payoffs are common knowledge
<!-- YW5zOjA= -->
> Foundation 5 (empirics) and 3 (assumptions). The grade game makes the point in class: an outcome matrix must be "translated into payoffs" by saying how each person values her own and the other's grade. A test of dominance therefore needs the utilities; if utilities include the partner's money, cooperation may not be dominated at all. In the money game, cooperating is never a best response to any belief, so it cannot be rationalised by beliefs, and doubting common knowledge does not change a dominance argument, which needs no beliefs.
> Ref: Lecture01.pdf, "Representation: the outcome matrix" (PDF pp. 19–20, slides 11–12) and "Dominant-strategy equilibrium" (PDF p. 44, slide 25); Tadelis (2013) §4.1.3 (pp. 62–63)
> Similar: Simulados/quiz-lecture01-2-dominance-pareto (prisoner's dilemma with money payoffs)

## moral-hazard

Q: In the slides' partnership, two partners simultaneously choose effort E, at cost $c>0$, or shirk S; output is $y$ times the number of partners who exert effort and is split equally; suppose $y/2<c<y$. How does the shirking problem arise, and which change removes it?
- It arises because the choices are simultaneous; letting one partner choose first and the other observe her removes it, since the follower matches the leader's effort
- It arises because each partner pays all of $c$ but keeps only $y/2$ of what her effort adds; paying each partner on her own, observed, effort removes it
- It arises because the partners cannot talk; letting them agree on effort before choosing removes it, since both of them prefer (E, E) to (S, S)
- It arises because effort is costly; adding more partners to the team removes it, since the cost of effort is then shared among more people
<!-- YW5zOjE= -->
> Application (moral hazard: how it arises and how to avoid it). Effort adds $y$ to output but only $y/2$ to the partner's own pay, while she bears all of $c$: with $c>y/2$ shirking is strictly dominant, although (E, E) gives each $y-c>0$ and Pareto dominates (S, S). The fix is to make each partner the claimant on her own contribution, which needs effort to be observable; hidden effort is exactly what creates moral hazard. A follower still shirks (her own gain is still $y/2<c$); talk is cheap because an agreement to work is not self-enforcing; and with $n$ partners each keeps $y/n$, which makes free-riding worse.
> Ref: Lecture01.pdf, "Examples" (PDF p. 10, slide 4) and "Dominance and social dilemmas" (PDF p. 46, slide 26); Tadelis (2013) §4.1.3 (pp. 62–63), §5.2.2 (p. 84)
> Similar: Simulados/quiz-lecture01-2-dominance-pareto (the partnership game as a social dilemma)
