---
quiz: "2026-12-15 · 07 · Lecture 7 — Bayesian games, adverse selection, perfect Bayesian equilibrium and signaling (simple foundations quiz, 10 questions: 9 foundations, 1 application)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  remedies: "Application: remedies for adverse selection"
---

## foundations

Q: In a Bayesian game with discrete types, the slides weight the other players' types by $P(\theta_{-i}\mid\theta_i)=P(\theta_i,\theta_{-i})/P(\theta_i)$ when computing type $\theta_i$'s expected payoff. Why the conditional probability rather than the prior $P(\theta_{-i})$?
- Because each player knows the others' types once she knows her own, so the conditional probability puts weight one on the true profile
- Because the prior is not common knowledge, so each player must replace it by her own subjective probability, which depends on her type
- Because a strategy maps types to actions, so the probability of the others' types changes whenever a player changes her own action
- Because types may be correlated, so one's own type is informative about the others'; with independent types the two coincide
<!-- YW5zOjM= -->
> Foundation 1 (formal setup). Each player learns her own type and updates the common prior by Bayes' rule; when types are drawn independently, $P(\theta_{-i}\mid\theta_i)=P(\theta_{-i})$. Knowing one's type does not reveal the others' in general; the prior is common knowledge by assumption (that is what "closes" the model); and the distribution of types is fixed by Nature, not by actions.
> Ref: Lecture07.pdf, "Expected payoff: discrete case" (PDF p. 19, slide 12); Tadelis (2013) §12.1.2 (pp. 247–249)
> Similar: Simulados/quiz-lecture07-1-bayesian-nash (posteriors from a common prior)

Q: In the slides' used-car market, half the cars are good (the seller accepts at least 8, a buyer pays at most 10) and half are lemons (seller 2, buyer 4); only sellers know the quality. Which statement is the slides' argument?
- Buyers pay at most 7, the average value, and since good-car owners accept 7 > 2, both qualities trade at a price between 7 and 8
- Buyers pay at most 7 for a car of unknown quality, good-car owners want at least 8, so good cars leave and only lemons trade, at 2 to 4
- Buyers pay at most 4 for any car, so lemon owners leave too, and no car is traded at any price above the lemon owners' minimum of 2
- Buyers pay 10 for good cars and 4 for lemons, since in equilibrium they learn each car's quality from its price, so both qualities trade
<!-- YW5zOjE= -->
> Foundation 2 (the market equilibrium). Expected value $\tfrac12\cdot10+\tfrac12\cdot4=7<8$, so good cars are withdrawn; buyers anticipate that a car on sale is a lemon, worth 4, and the price falls to $p\in[2,4]$, where lemons do trade. A single price cannot separate qualities: if it could reveal quality, the owner of a lemon would ask the good-car price.
> Ref: Lecture07.pdf, "Adverse selection: a numerical example" and "Adverse selection: the good cars disappear" (PDF pp. 38, 42, slides 23–24); Tadelis (2013) §12.3 (pp. 258–261)
> Similar: Simulados/quiz-group-G3-lectures-7-8-foundations-2026-12-14 (general lemons market)

Q: In the slides' used-car market (good cars: seller 8, buyer 10; lemons: seller 2, buyer 4), the slides note that "with full information, both qualities would be traded". What does adverse selection destroy, measured against that benchmark?
- The gains from trade on good cars, 10 − 8 per car: they are not traded, although each buyer values them more than their seller does
- The gains from trade on lemons, 4 − 2 per car, lost because buyers refuse to pay more than the sellers' minimum for a car they cannot inspect
- Nothing, since the price of lemons adjusts to clear the market, and a competitive equilibrium is Pareto optimal whatever buyers know
- The sellers' surplus on lemons only, since buyers capture all of the gains from trade once they expect that only lemons are on sale
<!-- YW5zOjA= -->
> Foundation 2 (the efficiency benchmark). Every row has gains from trade, so the full-information outcome trades all cars. Under asymmetric information lemons still trade (their gains are realised, however they are split), but good cars, worth 2 more to a buyer than to their owner, stay unsold: the market is inefficient although each trader is rational. The first welfare theorem assumes symmetric information, which fails here.
> Ref: Lecture07.pdf, "Adverse selection: a numerical example" and "Adverse selection: the good cars disappear" (PDF pp. 38, 42, slides 23–24); Tadelis (2013) §12.3 (pp. 258–261)
> Similar: Simulados/quiz-lecture07-2-adverse-selection

Q: The appendix's general lemons model assumes $v^s_L<v^b_L<v^s_H<v^b_H$ and $\lambda_H v^b_H+(1-\lambda_H)v^b_L<v^s_H$, where $\lambda_H$ is the share of high quality and $v^s$, $v^b$ are seller and buyer values. What does the second assumption buy?
- It makes high quality worth less to buyers than to sellers, so there are no gains from trading high quality in the first place
- It makes low quality worth more to buyers than to sellers, which is what guarantees that some trade takes place in every equilibrium
- Buyers' average value is below high-quality sellers' minimum, so no pooled price keeps them in; without it, both qualities can trade
- It makes the share of high quality small enough that buyers can ignore high quality when they compute their willingness to pay
<!-- YW5zOjI= -->
> Foundation 3 (assumptions and what they buy). Buyers never pay more than $\bar p=\lambda_H v^b_H+(1-\lambda_H)v^b_L$; the assumption puts $\bar p$ below $v^s_H$, so high-quality sellers never offer, and the only equilibria trade low quality at $v^s_L\le p^*\le v^b_L$. If the average exceeded $v^s_H$, a pooled price in $[v^s_H,\bar p]$ would keep both qualities in. The first chain of inequalities, not this one, gives gains from trade in each quality.
> Ref: Lecture07.pdf, appendix "Adverse selection" (PDF pp. 109, 112, slides 57–58); Tadelis (2013) §12.3 (pp. 258–261)
> Similar: Simulados/quiz-lecture07-2-adverse-selection

Q: In the slides' entry game, the entrant is competitive (C) or weak (W) and enters or stays out; after entry, the incumbent, who does not see the type, fights (F) or accommodates (A), and A gives her more than F at both nodes. (OO, F), both types out and fight if entry, is a Bayesian Nash equilibrium. Which PBE requirement does it violate?
- Requirement 4: at her information set, accommodating is a best response for every belief, so fighting is not sequentially rational
- Requirement 2: on the equilibrium path, the incumbent's belief is not derived from the entrant's strategy and the prior by Bayes' rule
- Requirement 1: the incumbent holds no belief at her information set, since under OO that information set is never reached in play
- Requirement 3: off the equilibrium path, the incumbent's belief must put probability one on the weak type, which fighting ignores
<!-- YW5zOjA= -->
> Foundation 2 (the PBE conditions). The requirements are: a system of beliefs exists (1); beliefs on the path follow Bayes' rule (2); off-path beliefs are free (3); strategies are sequentially rational given beliefs (4). Under OO the incumbent's information set is off the path, so any belief $\mu(x_3)\in[0,1]$ is allowed, but A beats F for every one of them (1 > −1 at $x_3$, 1 > 0 at $x_4$). Requirement 1 asks the analyst to specify a belief even there.
> Ref: Lecture07.pdf, "Requirements of sequential rationality" and "Fragility of the non-credible equilibrium" (PDF pp. 61–62, slides 34–35); Tadelis (2013) §15.2 (pp. 307–312)
> Similar: Simulados/quiz-lecture08-1-pbe-beliefs (the entry game with types C and W)

Q: In the slides' entry game, the incumbent does not see whether the entrant is of type C or W when deciding to fight or accommodate. Why can't subgame perfection discard the non-credible equilibrium (OO, F), according to the slides?
- Because the profile both-out-and-fight is not a Nash equilibrium, so in this game subgame perfection has nothing left to refine
- Because subgame perfection applies only to games without moves of Nature, so it cannot even be defined for the entry game
- Because the incumbent's threat is credible: fighting is a best response once she believes that the entrant is the weak type
- Because the incumbent's information set has two nodes, so no proper subgame starts there and the only subgame is the game itself
<!-- YW5zOjM= -->
> Foundation 4 and 3 (the limits of a solution concept). A subgame must start at a singleton information set; the incumbent does not know the entrant's type, so the game has no proper subgame other than itself, and every BNE is trivially subgame perfect. PBE extends sequential rationality to non-singleton information sets by adding beliefs. (OO, F) is a BNE, and fighting is worse than accommodating at both nodes.
> Ref: Lecture07.pdf, "Limitations of using previous equilibrium concepts" and "New equilibrium concept" (PDF pp. 53, 55, slides 30–31); Tadelis (2013) §15.1 (pp. 303–307)
> Similar: Simulados/quiz-lecture08-1-pbe-beliefs

Q: In the slides' Spence game, a worker of high (H) or low (L) ability chooses education (E) or not (NE); the firm sees only the degree and offers the job (J) or not. Revenue is $\pi$ from H and 0 from L, the wage is $w$ with $\pi>w>0$, and education costs $c_H<c_L$ and does not raise productivity. Which statement matches the slides' result?
- A separating equilibrium exists iff $w\ge c_L$, since both types must find the degree worth its cost for the degree to reveal anything
- A separating equilibrium exists iff $c_H\le w\le c_L$: the degree pays for the high type but is too costly for the low type to imitate
- A separating equilibrium exists iff $c_H<c_L$, whatever the wage, since a cheaper signal for the high type is enough for separation
- A separating equilibrium exists iff $\pi\ge w$, since the firm must profit from hiring educated workers for education to be worth it
<!-- YW5zOjE= -->
> Foundation 4 (how the result is stated). With beliefs $\Pr(H\mid E)=1$ and $\Pr(H\mid NE)=0$ the firm hires only graduates; then type H studies iff $w-c_H\ge0$ and type L does not iff $w-c_L\le0$. Both conditions are needed: the cost difference matters only if the wage falls between the two costs. If $w\ge c_L$ the low type imitates; $\pi>w$ is a maintained assumption, not the separation condition.
> Ref: Lecture07.pdf, "Separating equilibrium" (PDF p. 77, slide 45); Tadelis (2013) §16.1 (pp. 319–323)
> Similar: Simulados/quiz-lecture08-2-signaling-mba-spence

Q: In the slides' Spence game, a worker of type H or L chooses education or not, and the firm sees only the degree before offering the job. Consider the pooling candidate in which no one gets a degree. The slides say that the firm's belief after seeing a degree is free. What follows?
- Bayes' rule pins the belief after a degree to the prior, so a firm that sees a degree must treat the worker as an average applicant
- Since nobody studies, the firm learns nothing from the absence of a degree and must refuse every job, so this pooling cannot exist
- The belief after a degree is free, so pessimistic beliefs sustain pooling; refinements like the intuitive criterion rule out such beliefs
- The belief after a degree must put probability one on the high type, since only a high type could ever gain anything from studying
<!-- YW5zOjI= -->
> Foundation 3 (the off-path-belief assumption). Bayes' rule applies only to information sets reached with positive probability (Requirement 2); a degree is never observed, so Requirement 3 lets any belief stand. If the firm believes a graduate is low-ability, it answers E with NJ and nobody studies: many equilibria are "sustained by off-path beliefs". The intuitive criterion asks which type could gain from the deviation; it is a refinement, not part of the PBE definition. The firm hires after NE if $\Pr(H)\pi\ge w$.
> Ref: Lecture07.pdf, "Pooling equilibrium: no one gets educated" (PDF p. 89, slide 48); Tadelis (2013) §16.3 (pp. 332–335)
> Similar: Simulados/quiz-lecture08-3-limit-pricing-intuitive

Q: Akerlof's model predicts that cars offered for sale are worse, on average, than cars of the same age that owners keep. A researcher has data on used cars and their repair records. Which test fits, and what is the main threat?
- Compare prices of new and used cars of the same model; the threat is that used cars have been driven, which by itself explains the gap
- Ask buyers whether they felt cheated after buying a used car; the threat is that the buyers who complain are the most likely to respond
- Compare the volume of used-car sales across cities of different sizes; the threat is that large cities have more dealers than small ones
- Test whether cars resold soon after purchase need more repairs than same-age cars kept; the threat is that owners sell for other reasons
<!-- YW5zOjM= -->
> Foundation 5 (empirics). The prediction is selection on private information: owners who know their car is bad are the ones who sell. Comparing the later repair records of traded and retained cars of the same model and age tests it. The threat is that cars are sold for reasons unrelated to quality (a move, a new job), which dilutes the test, or that repair records differ by owner type. A new–used price gap mixes depreciation with selection.
> Ref: Lecture07.pdf, "Adverse selection: the good cars disappear" (PDF p. 42, slide 24); Tadelis (2013) §12.3 (pp. 258–261)
> Similar: Simulados/quiz-lecture07-2-adverse-selection

## remedies

Q: Among the remedies for the lemons problem, the slides list warranties and ask: "why is a warranty more convincing when the car is really good?" What is the answer, in the logic of the lecture?
- Because a warranty is a legal obligation, so a seller who offers one can be sued later, which makes every warranty equally convincing
- Because a warranty costs less to the seller of a good car, who expects fewer repairs, so lemon sellers do not imitate it
- Because buyers like warranties, so a seller who offers one can raise the price of any car, good or bad, by the value of the warranty
- Because a warranty reveals the seller's identity, and sellers who reveal their identity are known to be honest in every market
<!-- YW5zOjE= -->
> Application (adverse selection: how to avoid it). A warranty is a costly, verifiable signal whose cost differs by type, the same single-crossing logic as $c_H<c_L$ in Spence: "signaling works when the cost of the signal is sufficiently different across types". If it cost a lemon seller as little as a good-car seller, both would offer it and it would reveal nothing. Unlike education in Spence, a warranty also transfers risk to the seller, so its social cost can be low.
> Ref: Lecture07.pdf, "How can the problem be solved?" and "Summary: separating vs. pooling" (PDF pp. 43, 90, slides 25, 49); Tadelis (2013) §16.1 (pp. 319–323)
> Similar: Simulados/quiz-lecture08-2-signaling-mba-spence
