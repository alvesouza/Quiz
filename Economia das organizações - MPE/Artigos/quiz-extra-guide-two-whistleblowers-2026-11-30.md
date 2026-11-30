---
quiz: "Extra · Hard quiz — Two whistleblowers: the group's extension of Sabino's game"
tags:
  setup: "Payoffs S, F, T, O and the visible-order game"
  blind: "The blind game: equilibria and the confidence index"
  statics: "Comparative statics of the confidence index"
  objections: "Objections an examiner can raise against the guide"
---

## setup

Q: In the group's two-whistleblower extension of Sabino's leniency game, a firm that sees its rival report can sign a cease-and-desist agreement (TCC), earning $T=-(1-s)M-RC$, or stay out and be convicted for sure, earning $O=L-A-M-2RC-C$; $L$ is cartel profit, $A$ the administrative sanction, $M$ the fine, $s$ the TCC discount on the fine, $RC$ single civil damages and $C$ litigation cost. When does the firm sign the TCC?
- When $L\le A+C+2RC+sM$: the TCC spares the firm the doubled damages, the sanction, litigation and the discounted part of the fine
- When $L\le A+C+RC+sM$: the TCC is worth it unless the profit kept by staying out exceeds everything the agreement saves the firm
- When $L\le A+C+RC-sM$: the discount raises what the firm pays under the TCC, so a larger $s$ makes the agreement less attractive
- When $L\ge A+C+RC+sM$: a large cartel profit makes the TCC attractive, since the firm can then afford to pay the discounted fine
<!-- YW5zOjE= -->
> $T\ge O\iff -(1-s)M-RC\ge L-A-M-2RC-C\iff L\le A+C+RC+sM$. The TCC saves the sanction, litigation, the discounted share $sM$ of the fine and one of the two $RC$, since the signatory still pays single damages. With the paper's numbers the guide checks $20\le 34$ and assumes the condition from then on.
> Counting $2RC$ as saved forgets that the TCC signatory still owes $RC$. A larger $s$ lowers the TCC payment $(1-s)M$, so it enters with a plus sign. A larger $L$ is what staying out keeps, so it pushes against the TCC, reversing the inequality.
> Ref: Guide, §4 step 2 (p. 6); Law 12.529/11, art. 47 §§ 1–2; Tadelis (2013), Ch. 8 (pp. 151–174)

Q: In the two-whistleblower game with visible order, firm E1 chooses first whether to report, E2 sees the choice and responds, and a firm that sees the other report always prefers the TCC. Being first pays $F=-\theta RC$, being second $T=-(1-s)M-RC$ and nobody reporting $S=L-pK$, with $s$ the TCC discount on the fine $M$, $\theta$ the first reporter's share of damages $RC$, and $\bar p=(L+\theta RC)/K$ the detection threshold such that $F\ge S$ iff $p\ge\bar p$. What does the subgame-perfect equilibrium imply about $s$?
- A larger $s$ makes E1 wait for E2 to report first, so with visible order a generous TCC delays reporting at every $p$
- A larger $s$ lowers $\bar p$, so with visible order a generous TCC widens the range of $p$ in which someone reports
- The discount $s$ decides who reports first: with $s$ large enough, E2 instead of E1 reports first whenever $p\ge\bar p$
- The discount $s$ does not decide whether anyone reports, which hinges on $p\ge\bar p$; it changes what the second pays
<!-- YW5zOjM= -->
> Backward induction: E2 reports after E1's silence iff $p\ge\bar p$. If $p<\bar p$, E1 also stays silent; if $p\ge\bar p$, E1 compares $F$ with $T$ and reports, since $F-T=(1-s)M+(1-\theta)RC>0$, and E2 signs the TCC. The threshold $\bar p$ does not contain $s$, so the discount only sets what the second pays and acts as an off-path threat.
> $F>T$ for every $s<1$, so E1 never gains by waiting. $\bar p$ depends on $L$, $\theta RC$ and $K$, not on $s$. The first mover always prefers to be first because $F>T$.
> Ref: Guide, §4 steps 1–5 (pp. 6–7), §5.1 conclusion 1 (p. 8); Lecture03 slide 35; Tadelis (2013), Ch. 8 (pp. 151–174)

## blind

Q: In the blind version of the two-whistleblower game, both firms decide simultaneously; if both report, each is first with probability 1/2 and gets $B=(F+T)/2$; if only one reports, it gets $F$ and the other $T$; if nobody reports, each gets $S$. With $F>T$ and $\bar p$ the detection threshold such that $F\ge S$ iff $p\ge\bar p$, which description of the pure-strategy equilibria is correct?
- (Report, Report) is always an equilibrium since $B-T=(F-T)/2>0$; (Silent, Silent) is one too iff $p<\bar p$
- (Silent, Silent) is always an equilibrium since $S>B$; (Report, Report) is one too only when $p\ge\bar p$
- (Report, Report) is an equilibrium only when $p\ge\bar p$, since below it each firm's best reply is silence
- The game always has a unique equilibrium: (Report, Report) if $p\ge\bar p$ and (Silent, Silent) if $p<\bar p$
<!-- YW5zOjA= -->
> Against a reporting rival, reporting gives $B$ and silence gives $T$, and $B-T=(F-T)/2>0$, so mutual reporting is always an equilibrium. Against a silent rival, reporting gives $F$ and silence $S$, so silence is a best reply iff $p<\bar p$. Above $\bar p$ reporting is dominant, and the game is a prisoner's dilemma only if also $B<S$ (the guide's civil-immunity case).
> $S>B$ is not guaranteed, and above $\bar p$ a firm facing silence prefers $F$ to $S$, so silence is not an equilibrium there. The best reply to silence is irrelevant to whether (Report, Report) is an equilibrium; what matters is the reply to reporting. Below $\bar p$ there are two equilibria, not one.
> Ref: Guide, §4 steps 6–7 (p. 7); Lecture 2 (Nash equilibrium); Tadelis (2013), Ch. 5 (pp. 79–100)

Q: In the blind two-whistleblower game with payoffs $S$ (nobody reports), $F$ (a firm reports alone), $T$ (a firm is second) and $B=(F+T)/2$ (both report and the order is drawn), suppose $T<F<S$, so both (Report, Report) and (Silent, Silent) are equilibria. A firm believes its rival reports with probability $\sigma$. At what $\sigma^*$ is it indifferent between reporting and staying silent?
- $\sigma^*=\frac{(F-T)/2}{(S-F)+(F-T)/2}$, the gain from reporting against a reporting rival over both stakes
- $\sigma^*=\frac{S-F}{(S-F)+(F-T)}$, since against a reporting rival a silent firm loses the whole gap $F-T$
- $\sigma^*=\frac{S-F}{(S-F)+(F-T)/2}$, setting $(1-\sigma)(F-S)+\sigma(B-T)$ to zero with $B-T=(F-T)/2$
- $\sigma^*=\frac{S-F}{(S-F)+(S-B)}$, the loss from reporting into silence over the two losses relative to $S$
<!-- YW5zOjI= -->
> Reporting minus silence is $(1-\sigma)(F-S)+\sigma(B-T)$; setting it to zero gives $\sigma[(S-F)+(B-T)]=S-F$, and $B-T=(F-T)/2$. The firm reports iff $\sigma>\sigma^*$; with the paper's numbers and $\theta=1$, $s=40\%$, the guide reports $\sigma^*\approx 0.54$.
> Swapping numerator and denominator stakes gives $1-\sigma^*$, the belief in silence at indifference. Using $F-T$ forgets that a firm that reports alongside its rival is first only half the time, so the relevant gain is $B-T$. $S-B$ compares two outcomes on different columns and does not come from the indifference condition.
> Ref: Guide, §4 step 8 (pp. 7–8); Lecture03 (indifference principle); Tadelis (2013), Ch. 6 (pp. 101–126)

## statics

Q: In the blind two-whistleblower game write $\sigma^*=N/(N+E)$ with $N=S-F$ and $E=(F-T)/2$, where $S=L-p(A+M+2RC+C)$, $F=-\theta RC$ and $T=-(1-s)M-RC$; $p$ is detection probability, $RC$ single civil damages (owed twice by a convicted non-signatory) and $\theta$ the first reporter's share of $RC$, equal to 1 under current law. With $\theta=1$, how does a rise in $RC$ move $\sigma^*$?
- $\partial N/\partial RC=1-2p$ and $\partial E/\partial RC=1/2$, so $\sigma^*$ falls with $RC$ whenever $p$ exceeds $1/4$
- $\partial N/\partial RC=1-2p$ and $\partial E/\partial RC=0$, so $\sigma^*$ rises with $RC$ if $p<1/2$ and falls if $p>1/2$
- $\partial N/\partial RC=-2p$ and $\partial E/\partial RC=0$, so $\sigma^*$ falls with $RC$ at every $p$ and the race speeds up
- $\partial N/\partial RC=1+2p$ and $\partial E/\partial RC=0$, so $\sigma^*$ rises with $RC$ at every $p$ and the race slows down
<!-- YW5zOjE= -->
> $N=L-p(A+M+2RC+C)+\theta RC$, so $\partial N/\partial RC=\theta-2p=1-2p$; $E=[(1-s)M+(1-\theta)RC]/2$, so $\partial E/\partial RC=(1-\theta)/2=0$. Since $\sigma^*$ rises with $N$, it rises with $RC$ iff $p<1/2$: the reporter pays $RC$ for sure, the silent firm pays $2RC$ only with probability $p$. This is hypothesis H2: double damages speed reporting only where detection exceeds 1/2.
> $\partial E/\partial RC=1/2$ would need $\theta=0$. Dropping the $+\theta RC$ in $N$ forgets that the first reporter also pays damages; adding it with the wrong sign gives $1+2p$.
> Ref: Guide, §4 steps 10–11 (p. 8), §5.3 (p. 12); review `revisao-artigos-leniencia.tex`, §7

Q: In the blind two-whistleblower game the confidence index $\sigma^*$ is the probability of a rival report at which a firm is indifferent between reporting and silence; below it silence is the best reply, so a lower $\sigma^*$ means less distrust starts the race. The guide derives its comparative statics in the TCC discount $s$ on the fine $M$, the first reporter's share $\theta$ of single damages, the fine $M$ and the cartel profit $L$. Which policy reading is correct?
- A more generous TCC discount and a larger damages share for the first reporter both raise σ*, slowing the race, while a higher fine lowers it
- A more generous TCC discount lowers σ*, speeding the race, because the second place becomes safer, while a higher cartel profit raises it
- A larger damages share for the first reporter lowers σ*, speeding the race, because reporting first then signals cooperation more credibly
- A higher fine raises σ*, slowing the race, because a firm that reports second pays a larger discounted fine and so prefers to stay silent
<!-- YW5zOjA= -->
> With $\sigma^*=N/(N+E)$, $N=S-F$, $E=(F-T)/2$: a larger $s$ cuts $E$ by $M/2$, so $\sigma^*$ rises; a larger $\theta$ raises $N$ by $RC$ and cuts $E$ by $RC/2$, so it rises; a larger $M$ lowers $N$ by $p$ and raises $E$ by $(1-s)/2$, so it falls; a larger $L$ raises $N$, so it rises. Hence "concentrate the prize on the first, do not make second place comfortable".
> A safer second place shrinks the gap $F-T$ that drives the race, so it raises $\sigma^*$, not lowers it. A larger $\theta$ makes being first less valuable; there is no signalling in the model. A higher fine hurts the silent firm (through $pM$) more than the second reporter, so it lowers $\sigma^*$.
> Ref: Guide, §4 step 10 (p. 8), §5.3 (p. 12); Tadelis (2013), Ch. 6 (pp. 101–126)

## objections

Q: In the blind two-whistleblower game below the detection threshold, both (Silent, Silent), paying $S$ each, and (Report, Report), paying $B=(F+T)/2$ each, are equilibria, where $F$ is the payoff of a firm that reports alone, $T$ that of the second reporter, and $S>F>T$. Motta–Polo and Blatter et al. select between such equilibria by Pareto dominance, while the group's guide uses risk dominance. What does each criterion select?
- Both select (Report, Report), since $B$ exceeds $T$ and so the race is the safer as well as the more profitable profile
- Pareto selects (Report, Report), since $F>S$ for the firm that is first, while risk dominance always selects silence
- Both select (Silent, Silent), since $S>B$ makes silence both the more profitable and the more robust profile to doubt
- Pareto selects silence, since $S>B$ for both firms, while risk dominance selects the race exactly when $(F-T)/2>S-F$
<!-- YW5zOjM= -->
> $S>F>B$, so silence gives both firms more: Pareto picks it, as the two economics papers do. Risk dominance compares the stakes: the race wins iff $\sigma^*<1/2$, i.e. $(F-T)/2>S-F$; at the guide's numbers $6<7$, so silence is narrowly risk dominant, but that is a magnitude, not a general rule. The guide has to say why it uses Harsanyi–Selten risk dominance (Spagnolo's strategic-risk channel) rather than the papers' Pareto rule.
> $B>T$ shows that the race is an equilibrium, not that it is Pareto superior. The stem gives $S>F$, so $F>S$ is false. Silence being more profitable does not make it more robust: robustness depends on the size of $(F-T)/2$ against $S-F$.
> Ref: Guide, §4 step 9 (p. 8); review, §2 (Lemma 1), §3 (critique c), §7 item 3; Harsanyi and Selten (1988)

Q: The group's guide sets $S=L-pK$, $O=L-K$, $F=-\theta RC$ and $T=-(1-s)M-RC$, with $K=A+M+2RC+C$, $p$ detection probability, $\theta$ the first reporter's share of damages $RC$ and $s$ the TCC discount on the fine $M$: the cartel profit $L$ appears where a firm stays silent or is left out, not where it reports. If $L$ is added to every branch, so that $F=L-\theta RC$ and $T=L-(1-s)M-RC$, what changes?
- Nothing that matters: $L$ cancels from $S-F$ and from $F-T$ alike, so $\bar p=(L+\theta RC)/K$ and $\sigma^*$ are unchanged
- $S-F$ becomes $\theta RC-pK$ while $F-T$ is unchanged, so $\bar p$ falls to $\theta RC/K$ and reporting can become dominant
- $F-T$ becomes $L+(1-s)M+(1-\theta)RC$ while $S-F$ is unchanged, so the race gains force and $\sigma^*$ falls for every $p$
- $S-F$ becomes $L+\theta RC-pK$ while $F-T$ is unchanged, so $\bar p$ rises to $(2L+\theta RC)/K$ and silence gains ground
<!-- YW5zOjE= -->
> $S-F=(L-pK)-(L-\theta RC)=\theta RC-pK$, while $L$ cancels from $F-T$. The threshold falls to $\theta RC/K$; the review reports that at the paper's numbers $S-F=-13<0$ under current law, so reporting is dominant and the $\sigma^*\approx 0.54$ result, with silence narrowly risk dominant, no longer holds. The left-out firm is detected for sure yet keeps $L$ in $O$, so the guide must justify its accounting, as Sabino et al. should have.
> $L$ cancels from $F-T$ but not from $S-F$ under the guide's own payoffs, since there it sits only in $S$. $F-T$ does not gain an $L$ because both $F$ and $T$ receive it. Adding $L$ to $F$ lowers $S-F$; it does not raise it.
> Ref: Guide, §3.3 (p. 5), §4 steps 3, 8 (pp. 6–8); review, §1 (critique b), §7 item 1; `.agent/notes/leniency-referencial.md`

Q: The group's guide links its game to Leslie (2006) as a prisoner's dilemma. Leslie's Table 3, which adds the costs of confessing (lost cartel profits, private damages, securities liability, foreign suits, reputation), ranks mutual silence best, confessing alone second, mutual confession third and staying silent while the other confesses worst. What is the accurate reading?
- A coordination game of the stag-hunt type with two equilibria; Leslie says distrust cannot create a true prisoner's dilemma
- A prisoner's dilemma in which confessing stays dominant; Leslie says the costs of confessing only narrow its payoff advantage
- A game with a unique mixed equilibrium; Leslie derives the belief threshold at which a firm is indifferent about confessing
- A game of chicken in which each firm confesses only if the other stays silent; Leslie says the equilibria are asymmetric
<!-- YW5zOjA= -->
> Mutual silence > confessing alone > mutual confession > silent alone is the stag-hunt order, a coordination game with two pure equilibria; Leslie calls it a coordination game and writes that distrust "cannot create a true prisoner's dilemma", only shift perceived probabilities. The group's game is a dilemma only where reporting is dominant ($p\ge\bar p$) and $B<S$.
> Confessing is not dominant: against silence, silence pays more. Leslie has no formal model; he omits the mixed equilibrium and risk dominance, although his prose describes a belief threshold. In chicken the best reply to confession would be silence, but here silence against confession is the worst outcome.
> Ref: Leslie (2006), pp. 460–461, 471; review, §4 (critique b), §7 item 2; Tadelis (2013), Ch. 5 (pp. 79–100)

Q: The group's guide concludes that "a generous second place slows the race" to report and leans on Marvão and Spagnolo (2016). How well does that survey support the claim?
- Fully: the survey derives that a larger discount for later reporters raises the belief threshold for reporting, as the guide does
- Fully: the survey's experiments find that generous second-place discounts delay reports compared with first-only leniency rules
- Not directly: it favours first-only leniency, allows limited later reductions, and argues through deterrence, not race speed
- Not at all: the survey opposes any first-only rule and recommends equal discounts for every reporter to maximise the evidence
<!-- YW5zOjI= -->
> The survey recommends full amnesty only for the first, with limited reductions for later reporters when the authority lacks evidence (p. 27), and its case against generosity runs through deterrence and exploitation, not speed. The experiments it reports point the other way: in Hinloopen and Soetevent's exploitable design most pairs reported together. The claim is the group's own model result ($\sigma^*$ rising in $s$), possibly supported by Gärtner (2013) or Spagnolo (2004).
> The survey has no model of its own and derives no belief threshold. Its experimental evidence is that generosity produces simultaneous reports, not delay. It supports first-only leniency rather than opposing it.
> Ref: Marvão and Spagnolo (2016), pp. 21, 27 (PDF pages); review, §6 (Uso no trabalho), §7 item 4; Guide, §5.1 conclusion 3 (p. 8)
