---
quiz: "2026-12-15 · 04 · Lecture 4 — Credible threats and subgame perfection: the Brexit case, subgames, repeated games defined (simple foundations quiz, 10 questions: 10 foundations)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
---

## foundations

Q: In the slides' Brexit game, the UK first prepares or not, the EU then offers a favourable (F), neutral (N) or unfavourable (U) deal, and the UK accepts or rejects. In the strategic form the EU has nine pure strategies, UU, UN, …, FF. Why nine?
- A strategy names an offer at each of the EU's two information sets, after preparation and after none, with three offers at each
- A strategy names one offer for each of the nine outcomes of the game, since the EU must plan a reply to every way in which the game can end
- A strategy pairs one offer with one vote of Parliament, and there are three offers and three ways in which Parliament can vote on them
- A strategy names the EU's offer and the UK's acceptance rule, since in the strategic form each player also chooses the other's reply
<!-- YW5zOjA= -->
> Foundation 1 (formal setup). A pure strategy maps each of a player's information sets to an action. The EU moves after observing preparation, so it has two information sets with three offers each: $3\times3=9$ (first letter: offer if the UK prepared; second: if it did not). Parliament's vote is a move of Nature, replaced by expected payoffs, and no player chooses another player's actions.
> Ref: Lecture04.pdf, "The Brexit game in strategic form" (PDF p. 8, slide 7); Tadelis (2013) §7.2.1 (pp. 137–139), §7.2.3 (pp. 143–145)
> Similar: Cases/Brexit/brexit-game.pdf (strategic form of the case)

Q: In the Brexit game, (DF, FF) is a Nash equilibrium: the UK does not prepare and "accepts only a favourable deal", and the EU offers the favourable deal whatever the UK did. Why does Nash equilibrium accept this profile, although an unprepared UK would in fact accept an unfavourable deal?
- Because the UK's threat is backed by its preparation, which makes rejecting an unfavourable deal its best reply at the node where it is tested
- Because Nash equilibrium asks each player to best-respond at every node, and rejecting gives the UK −35, which is its best option at that node
- Because the EU never offers the unfavourable deal under FF, so the threat is never tested: Nash equilibrium checks behaviour only on the path played
- Because the EU cannot observe whether the UK prepared, so it must treat the UK's announced acceptance rule as binding and offer the favourable deal
<!-- YW5zOjI= -->
> Foundation 2 (what Nash equilibrium requires). In column FF, the UK's strategies DF and DU give the same payoff, because U is never offered: "the strategic form cannot tell whether the threat is credible". Nash equilibrium only requires optimal behaviour on the equilibrium path; off the path a player may plan to do something against her interest. In the column where U is offered, rejecting gives −35 against −28.6 for accepting. DF means the UK did not prepare, and the EU does observe preparation.
> Ref: Lecture04.pdf, "Too many Nash equilibria" and "From the case to a definition" (PDF pp. 12, 23, slides 8, 13); Tadelis (2013) §8.1 (pp. 152–153)
> Similar: Simulados/quiz-lecture03-1-extensive-form (non-credible threats in the sequential battle of the sexes)

Q: In the slides' example on counting subgames, nodes E and F belong to one information set of a player, and both follow node B. Why do E and F not start subgames, while B does?
- Because E and F are terminal nodes, and a subgame must contain at least one move of some player after its first node
- Because E and F share an information set, so a subgame starting at E would cut it, while B's subgame contains the whole set
- Because E and F are reached only off the equilibrium path, and subgames can start only at nodes reached in equilibrium
- Because E and F belong to the second mover, and in a two-player game only the first mover's nodes can start a subgame
<!-- YW5zOjE= -->
> Foundation 1 (formal setup). A proper subgame starts at a single node whose information set contains only that node, contains everything that follows it, and "does not cut any information set". The player at E does not know whether she is at E or F, so a game starting at E would give her information she does not have. B starts a subgame because the set {E, F} lies entirely inside it. Subgames are defined on the tree, before any equilibrium is chosen.
> Ref: Lecture04.pdf, "Subgames" and "Example 1: how many subgames?" (PDF pp. 25, 30, slides 14, 16); Tadelis (2013) §8.2 (pp. 153–155)
> Similar: Simulados/quiz-lecture03-2-backward-induction-spe (when a node starts a proper subgame)

Q: The slides state that every subgame-perfect equilibrium is a Nash equilibrium. What is the one-line reason they give?
- Because subgame perfection is defined only for games of perfect information, and in those games the two concepts select the same profiles
- Because each proper subgame is played on the equilibrium path, so a profile that is Nash in every subgame is Nash along the whole path
- Because a subgame-perfect equilibrium is found by backward induction, and backward induction always ends at some Nash equilibrium
- Because the whole game is itself a subgame, so a profile that is a Nash equilibrium in every subgame is a Nash equilibrium of the game
<!-- YW5zOjM= -->
> Foundation 4 (how the result is stated). The definition asks the restriction of the profile to every proper subgame to be a Nash equilibrium of that subgame, and the game itself is one of them. The converse fails: SPE refines Nash equilibrium by ruling out non-credible threats. SPE is defined for any extensive-form game, including imperfect information; most subgames lie off the path; and backward induction applies only to finite games of perfect information.
> Ref: Lecture04.pdf, "Subgame-perfect equilibrium" (PDF p. 33, slide 17); Tadelis (2013) §8.2 (pp. 155–157)
> Similar: Simulados/quiz-group-G1-lectures-1-3-foundations-2026-12-14 (statement of subgame perfection)

Q: The Brexit game has nine subgames, and only the backward-induction solution is a Nash equilibrium in all of them. Where does the Nash equilibrium (DF, FF), in which an unprepared UK "accepts only a favourable deal", fail?
- In the subgame after "no preparation, unfavourable offer": there the UK gets −28.6 by accepting and −35 by rejecting, so rejecting is not a best response
- In the subgame after "preparation, favourable offer": there the UK gets −27.5 by rejecting and −24.7 by accepting, so accepting is not a best response
- In the whole game only: the UK would gain by preparing, which gives −24.7 instead of −22.2, so (DF, FF) is not even a Nash equilibrium of the game
- In no subgame at all: (DF, FF) is Nash in every subgame, and it is discarded only because it gives the EU a lower payoff than the solution
<!-- YW5zOjA= -->
> Foundation 4 (applying the result). The subgame that starts after "no preparation, unfavourable offer" is reached only off the path of (DF, FF), and there the plan to reject is not optimal. Subgame perfection tests exactly that node. In the second option accepting is the best response, which is what the UK's plan does; preparing would lower the UK's payoff from −22.2 to −24.7, so the UK has no profitable deviation in the whole game.
> Ref: Lecture04.pdf, "Back to the Brexit game" (PDF p. 37, slide 18) and "Backward induction (1)" (PDF p. 14, slide 9); Tadelis (2013) §8.2 (pp. 155–159)
> Similar: Cases/Aula04_Brexit_Solucao_BB.pdf

Q: The slides' second lesson from the Brexit case is "observability matters: the investment works only because the EU sees it". What changes in the model if the UK's preparation were secret?
- Nothing changes, since the EU could infer preparation from the UK's later rejection, and so it would still offer the favourable deal after preparing
- The UK would prepare and announce it, and the announcement would be believed, since a player who has sunk €5bn has no reason to lie about it
- The EU could no longer condition its offer on preparation, so preparation would lose its role as an observable commitment that wins the favourable deal
- The UK would gain more, since the EU, unsure about preparation, would offer the favourable deal to be safe, whether or not the UK prepared
<!-- YW5zOjI= -->
> Foundation 3 (assumptions and what they buy). Observability turns the sunk €5bn into a commitment: the EU sees it, knows a prepared UK rejects anything but the favourable deal, and concedes. If it were secret, preparation and the offer would be chosen as if simultaneously; with the case's numbers best replies cycle (against F the UK does not prepare, against an unprepared UK the EU offers U, against U the UK prepares, against a prepared UK the EU offers F), so the clean result disappears. Inference after the offer comes too late, and an unverifiable announcement is cheap talk.
> Ref: Lecture04.pdf, "Lessons from the case" (PDF p. 20, slide 11); Tadelis (2013) §8.3.2 (pp. 160–163)
> Similar: Simulados/quiz-lecture03-3-commitment-stackelberg (an unobserved first move)

Q: The slides' third lesson is "talk is cheap". Why is the UK's statement "I will reject a bad deal" not credible if the UK has not prepared?
- Because the EU cannot verify the UK's words, and any statement made before an offer is ignored by rational players whatever its content
- Because an unprepared UK gets −28.6 by accepting the unfavourable deal and −35 by rejecting it, so the EU knows the UK would accept
- Because Parliament, not the government, votes on the deal, so the government cannot commit Parliament to reject an unfavourable offer
- Because the EU moves first, so the UK's announcement comes too late to change any of the offers that the EU has already made
<!-- YW5zOjE= -->
> Foundation 3 (assumptions: rational, forward-looking players). A threat is credible only if carrying it out is a best response when the moment comes. Without preparation, hard Brexit costs the UK 35, more than the worst deal, so the EU anticipates acceptance and offers U. Preparation makes rejection credible because a prepared UK gets −27.5 from rejecting and −31.1 from accepting U. Words are not ignored per se; they fail here because they do not change payoffs. The UK moves first, by preparing.
> Ref: Lecture04.pdf, "Backward induction (1)" and "Lessons from the case" (PDF pp. 14, 20, slides 9, 11); Tadelis (2013) §8.1 (pp. 152–153)
> Similar: Cases/Aula04_Brexit_Solucao_BB.pdf

Q: The slides define the finitely repeated game $G(T,\delta)$: a stage game played in $T$ periods, in which players observe the actions chosen in all previous periods. They add that "each period starts a new subgame". Why?
- Because the stage game is the same in every period, so every period is a copy of the same subgame, whatever has happened before it
- Because payoffs are discounted, so the past no longer affects the players' payoffs, and each period can be analysed as a separate game
- Because strategies in a repeated game ignore the history, so the game that starts in each period is identical to the original one
- Because players observe all past actions, so each period begins at a singleton information set, from which a subgame can start
<!-- YW5zOjM= -->
> Foundation 1 (formal setup). A subgame must start at a node that the mover knows she is at. Perfect monitoring of past actions means that at the start of each period every player knows the whole history, so every history is the root of a subgame. Strategies may condition on history; continuation games after different histories differ in what has been earned and in what strategies prescribe next; and past payoffs remain part of the total payoff.
> Ref: Lecture04.pdf, "Repeated games" and "Finitely repeated games" (PDF pp. 42, 44, slides 21–22); Tadelis (2013) §10.1 (pp. 190–192)
> Similar: Simulados/quiz-lecture04-1-multistage-carrot-stick (information sets in multistage games)

Q: The Brexit case says that an observable sunk investment can improve a party's deal. A researcher has data on many negotiations. Which test fits this claim, and what is the main threat?
- Compare deals of parties whose preparation was visible with those whose was not, using cost shocks; the threat is that strong parties prepare more
- Compare the terms before and after any negotiation in which one side prepared; the threat is that deals often take a long time to be signed
- Ask negotiators whether their preparation was useful, since they know best whether it changed the deal; the threat is that answers are anonymous
- Count negotiations that end without agreement, since the model predicts that preparation always leads to no deal; the threat is that data are scarce
<!-- YW5zOjA= -->
> Foundation 5 (empirics). The prediction is that a better outside option improves the deal only if the other side sees it; the test compares visible with invisible preparation, holding the parties fixed. Preparation is chosen, and parties with more bargaining power for other reasons may both prepare and get better terms, so variation in its cost (or in its visibility) that is unrelated to bargaining power is needed. The model predicts agreement on the favourable deal after preparation, not breakdown.
> Ref: Lecture04.pdf, "Backward induction (2)" and "Lessons from the case" (PDF pp. 18, 20, slides 10–11); Tadelis (2013) §8.3 (pp. 159–169)
> Similar: Cases/Brexit/brexit-game.pdf (the unobservable variant)

Q: In the backward-induction solution of the Brexit game, the EU offers the favourable deal if the UK prepared and the unfavourable deal otherwise. Why?
- Because the EU prefers a favourable deal for the UK whenever possible, since a hard Brexit costs the EU more than any deal it could sign
- Because a prepared UK accepts every offer, so the EU can afford to be generous, while an unprepared UK rejects all but the favourable deal
- Because a prepared UK rejects N and U, which would leave the EU −18 against −14 with F, while an unprepared UK accepts any deal
- Because the EU wants to reward preparation, as a prepared UK is a better trading partner, while an unprepared UK is punished with a worse deal
<!-- YW5zOjI= -->
> Foundation 2 (backward induction). After preparation, the UK accepts only F (−24.7 against −27.5 from rejecting; −27.9 and −31.1 from N and U), so the EU compares −14 with −18 and offers F. Without preparation, every deal beats −35, so the EU picks its best deal, U (−7.6). The EU's offers follow from its own payoffs and the UK's credible replies, not from preferences about the UK; a hard Brexit costs the EU 18, more than F but less than nothing.
> Ref: Lecture04.pdf, "Backward induction (1)" and "Backward induction (2)" (PDF pp. 14, 18, slides 9–10); Tadelis (2013) §8.1 (pp. 152–153)
> Similar: Cases/Aula04_Brexit_Solucao_BB.pdf
