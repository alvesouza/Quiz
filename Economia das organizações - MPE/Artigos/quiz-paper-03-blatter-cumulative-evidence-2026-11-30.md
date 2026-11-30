---
quiz: "Paper 3 · Hard quiz — Blatter, Emons and Sticher (2018), Optimal leniency with cumulative and asymmetric evidence"
tags:
  evid: "Cumulative evidence and the investigation subgame"
  design: "Minimum standards, markers, ringleaders and the model's limits"
  cade: "What the paper implies for the two-firm CADE race model"
---

## evid

Q: In Blatter, Emons and Sticher the AA alone convicts a cartel with probability $p$, and firm $i$'s evidence alone would convict with probability $\rho_i$, independently, $i=a,b$. The first reporter gets full leniency, a fair coin sets the order when both report, and the second reporter gets no reduction on the fine $F$. When both firms report, what are the conviction probability and each firm's expected fine?
- Conviction $p+\rho_a+\rho_b$, capped at one, and expected fine $(p+\rho_a+\rho_b)F/2$, because the two reporters each pay half the fine
- Conviction $1-(1-p)(1-\rho_a)(1-\rho_b)=:p_2$ and expected fine $p_2F/2$, the average over the coin of paying $0$ and paying $p_2F$
- Conviction $1-(1-p)(1-\rho_a)(1-\rho_b)$ and expected fine $pF/2$, because the firms' own evidence only decides who is first in line
- Conviction $1-(1-\rho_a)(1-\rho_b)=:p_2$ and expected fine $p_2F/2$, because the fine is split in equal halves between the two reporters
<!-- YW5zOjE= -->
> The cartel escapes only if the AA and both pieces of evidence all fail, so $p_2=1-(1-p)(1-\rho_a)(1-\rho_b)$. With probability one half a firm is first and pays nothing; otherwise it is second, gets no reduction, and pays $F$ if convicted. The expected fine is $\frac12\cdot0+\frac12 p_2F$: an average over the order lottery, not a shared fine.
> Adding probabilities double-counts the events in which several pieces of evidence would each convict. The AA's own $p$ still matters once firms report, and the multiplier is the joint-evidence $p_2$, not $p$. Nothing is split: the second reporter pays the whole $F$.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), p. 8 (tie rule) and pp. 9–10 (evidence); Table 1, p. 16; Lecture 2 slides 93–95 (expected payoffs)

Q: In Blatter, Emons and Sticher, $p_i=1-(1-p)(1-\rho_i)$ is the conviction probability when only firm $i$ reports and $p_2=1-(1-p)(1-\rho_a)(1-\rho_b)$ when both do, with $\rho_a\le\rho_b$. When both report a fair coin picks the first, who pays nothing; the second pays $F$ if convicted. When is (report, report) a Nash equilibrium of the investigation subgame?
- Iff $p_2\le 2p_b$, that is $p\ge 1-1/[(1-\rho_b)(1+\rho_a)]$, a threshold for $p$ that can lie anywhere in $[0,1]$
- Iff $p_2\le p_a+p_b$, which always holds by subadditivity, so both firms report every time that an investigation is opened
- Iff $p_2\le 2p_a$, that is $p\ge 1-1/[(1-\rho_a)(1+\rho_b)]$, a threshold for $p$ that can lie anywhere in $[0,1]$
- Iff $p_2\le 2p_a$, that is $p\ge 1-1/[(1-\rho_a)(1+\rho_b)]=:\hat p$, a threshold for $p$ that can never exceed $1/2$
<!-- YW5zOjM= -->
> If $a$ reports, $b$ compares $-p_2F/2$ (report) with $-p_aF$ (silence: it pays for sure if convicted, but conviction falls to $p_a$). So $b$ reports iff $p_2\le2p_a$; $a$'s condition $p_2\le2p_b$ is weaker since $p_b\ge p_a$. Substituting, $(1-p)(1-\rho_a)(1+\rho_b)\le1$, i.e. $p\ge\hat p$. As $(1-\rho_a)(1+\rho_b)\le2$, $\hat p\le1/2$.
> The low-evidence firm's condition is not the binding one. Subadditivity $p_2\le p_a+p_b$ is a property of the technology, not an equilibrium condition. The bound $\hat p\le1/2$ is part of the result, so "anywhere in $[0,1]$" is wrong.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), condition (1), p. 14; conditions (2)–(3), p. 15; Table 1, p. 16; Tadelis (2013), Def. 5.1 (p. 80)

Q: In Blatter, Emons and Sticher, (report, report) is an equilibrium of the investigation subgame iff $p\ge\hat p=1-1/[(1-\rho_a)(1+\rho_b)]$, where $p$ is the AA's stand-alone conviction probability and $\rho_a\le\rho_b$ are the firms' evidence strengths; below $\hat p$ only the low-evidence firm $a$ reports. Which statement is correct?
- With equal evidence $\rho_a=\rho_b$, $\hat p\le0$ and both report; raising $\rho_b$ alone can push $\hat p$ above zero, making deterrence costlier
- With equal evidence $\rho_a=\rho_b$ we get $\hat p=1/2$, so both report only if the AA's case is strong; asymmetry then makes deterrence cheaper
- Raising $\rho_b$ alone lowers $\hat p$, since the high-evidence firm then gains more from reporting, and so deterrence of the cartel gets cheaper
- Raising $\rho_a$ alone raises $\hat p$, since a report by firm $a$ then convicts more often, which makes firm $b$ keener to report as well
<!-- YW5zOjA= -->
> With $\rho_a=\rho_b=\rho$, $(1-\rho)(1+\rho)=1-\rho^2\le1$, so $\hat p\le0$ and both firms report whenever investigated. $\hat p>0$ iff $\rho_a<\rho_b/(1+\rho_b)$: raising $\rho_b$ raises the high-evidence firm's expected fine from reporting ($p_2$ rises) but not from silence ($p_a$), so it stays silent, conviction is only $p_a$, and $p_{R,N}>p_{R,R}$: "it is more difficult for the AA to deter cartels with asymmetric firms".
> $\hat p$ rises with $\rho_b$ and falls with $\rho_a$, so a higher $\rho_b$ does not lower it and a higher $\rho_a$ does not raise it. The symmetric case gives $\hat p\le0$, not $1/2$; $1/2$ is only the upper bound on $\hat p$.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), condition (1), p. 14; pp. 20–21

Q: In Blatter, Emons and Sticher an investigation is open and the low-evidence firm $a$ reports. The high-evidence firm $b$ considers reporting too, knowing that a fair coin would then decide who gets full leniency, that the second reporter gets no reduction, and that conviction has probability $p_a$ if only $a$ reports and $p_2>p_a$ if both do. What trade-off does $b$ face?
- Reporting gives $b$ full leniency for sure, since the AA ranks applicants by the strength of evidence ($\rho_b\ge\rho_a$) and not by the coin
- Reporting raises $b$'s expected fine from zero to $F/2$, since $a$'s report alone convicts with certainty and $b$ then loses its immunity
- Reporting halves the chance that $b$ pays $F$, but $b$'s own evidence lifts the conviction probability from $p_a$ to $p_2$ against itself
- Reporting lets $b$ share the fine with $a$, each paying $F/2$ when convicted, but $b$ loses the collusive profits it keeps by staying silent
<!-- YW5zOjI= -->
> "Firm b pays the fine for sure rather than with probability 1/2; in return it reduces the probability of conviction from p2 to pa." Silence gives $-p_aF$, reporting $-p_2F/2$: the coin halves $b$'s exposure, but its stronger evidence makes conviction likelier. This is why a high-evidence firm may prefer not to report.
> All-or-nothing leniency goes to the first reporter by the coin, not by evidence (that would be a minimum-evidence standard). One report does not convict for sure here: that is the perfect-evidence case the paper departs from. Nothing is shared, and reporting triggers competition in either case, since $a$ has already stopped colluding.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), p. 14; p. 20; pp. 3, 8

## design

Q: In Blatter, Emons and Sticher the AA can set a minimum evidence standard $\hat\rho$: only a report whose stand-alone conviction power is at least $\hat\rho$ earns leniency. With evidence strengths $\rho_a<\hat\rho\le\rho_b$, why does the standard lower the cost of full deterrence?
- It makes the low-evidence firm $a$ report more often, since $a$ must now bring better evidence, which raises the probability of conviction
- It is the same as having no leniency at all, so the AA can deter with the fine $F$ alone and save the resources of running the program
- It gives the high-evidence firm $b$ sure immunity if it reports, so $a$ cannot jump the queue and faces a high expected fine if it stays
- It forces both firms to report jointly, since neither alone meets the standard $\hat\rho$, so the probability of conviction rises to $p_2$
<!-- YW5zOjI= -->
> Only $b$ can qualify, so "it can be sure to avoid the fine if it chooses to report; the low-evidence firm cannot interfere". The cheapest deterrence then makes firm $a$ break the cartel, and the constraint $p_{N,R}$ is less stringent than both $p_{R,R}$ and $p_{R,N}$, so $C(\alpha^*p^*)$ falls.
> Firm $a$'s evidence $\rho_a$ is exogenous and below the standard, so it cannot qualify at all. No leniency corresponds to $\hat\rho>\rho_b$, not to this case. $b$ meets the standard alone. Caveat: the evidence must be observable and verifiable, and a standard set too high does worse than none.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), §4, pp. 22–23, condition (7); fn. 25, pp. 23–24

Q: Under a marker system in Blatter, Emons and Sticher a firm learns its place in line before handing over evidence, so it reports only if it holds the marker. Let $p_a<p_b$ be the single-report conviction probabilities and $p_2$ the both-report one. Which comparison of the expected conviction probability under markers is correct?
- $p_a<(p_a+p_b)/2<p_2$: the second in line withholds evidence, so markers do worse than joint reports but better than $a$-only reports
- $(p_a+p_b)/2=p_2$: the second in line still hands over its evidence, so markers leave the conviction probability unchanged in every case
- $(p_a+p_b)/2>p_2$: the marker holder alone brings the stronger evidence, so markers make full deterrence cheaper than having no markers
- $(p_a+p_b)/2<p_a$: the low-evidence firm always grabs the marker first, so markers make full deterrence costlier than having no markers
<!-- YW5zOjA= -->
> With a marker the AA gets one report, $a$'s or $b$'s with equal probability, so conviction is $(p_a+p_b)/2$, which is below $p_b\le p_2$ and above $p_a$. Markers are therefore costlier when firms would both report without them ($\hat p\le0$, or $F$ moderate), and cheaper when only $a$ would report: "Deterrence is cheaper under the marker than the no-marker system if and only if $\hat p$ and $F$ are sufficiently large".
> The second in line keeps its evidence ($RN$ weakly dominates $R$), so nothing is unchanged. An average of $p_a$ and $p_b$ cannot exceed $p_2\ge p_b$, nor fall below $p_a$; the coin, not a race, assigns the marker. With a good minimum standard the marker is redundant.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), §5, pp. 24–27, Prop. 2, p. 26; p. 30; Tadelis (2013), Remark (p. 63)

Q: Blatter, Emons and Sticher let the high-evidence firm $b$ be the ringleader and ask when denying it leniency lowers the cost of full deterrence, given the threshold $\hat p=1-1/[(1-\rho_a)(1+\rho_b)]$ above which both firms report when investigated. What do they find?
- It always helps ($\rho_b\ge\rho_a$), since the ringleader holds most of the evidence and the AA can rely on firm $a$'s weaker report alone
- It helps most with strongly asymmetric firms ($\hat p>0$), since the high-evidence ringleader would otherwise race for the immunity
- It helps only with strongly asymmetric firms ($\hat p>0$), and combining it with a minimum standard gives the best of the two rules
- It helps only with nearly symmetric firms ($\hat p<0$); with strong asymmetry the ringleader would not report anyway, so it is idle
<!-- YW5zOjM= -->
> Excluding $b$ drops the $p_{R,R}$ constraint, which lowers cost exactly when $p_{R,R}$ binds, the case of rather symmetric evidence ($\hat p<0$). With strong asymmetry $b$ stays silent anyway, so the exclusion changes nothing.
> The rule does not always help, and with $\hat p>0$ it is idle rather than most useful. Minimum standards beat ringleader discrimination ($p_{R,N}>p_{N,R}$), and combining the two "may effectively result in no leniency at all".
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), §6, pp. 28–29, condition (10); p. 30

Q: Which criticism of Blatter, Emons and Sticher's model is accurate?
- The AA picks the fine $F$ together with $\alpha$ and $p$, so the results mix up the size of the sanction with the enforcement effort chosen
- Evidence strengths $\rho_a,\rho_b$ are common knowledge and a coin sets the order, so neither private evidence nor a race in time is modelled
- The game is static, so cartel stability under grim trigger is never checked and the condition $\delta>1/2$ plays no role in the results
- Silence is selected by risk dominance, which picks reporting whenever $F$ is large relative to $\pi_M$, so deterrence is overstated
<!-- YW5zOjE= -->
> Everything is complete information: $\rho_a,\rho_b$ are known to both firms (and, for the standard, to the AA), although evidence is exactly what should be private, which would make it a Bayesian game. Reports are simultaneous and the order is a fair coin, so there is no timing, pre-emption or investigation-driven urgency.
> $F$ is exogenous, set by the legislator; the AA chooses only $\alpha$ and $p$. The model is an infinitely repeated Bertrand game with grim trigger and stability $\delta>1/2$ (fn. 27's "static framework" is a slip). Silence is selected by Pareto dominance, not risk dominance. Other limits: no damages, no reduction for the second reporter.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), pp. 8–9, 11, 13; pp. 14–15; p. 23; fn. 27, p. 28

## cade

Q: A student model has two firms; if both report, a fair coin picks the first, who gets full immunity, and the second signs a settlement with discount $s\in(0,1)$ on the fine $F$. Let $P$ be the conviction probability when both report. Blatter, Emons and Sticher, whose second reporter gets no reduction, write the both-report expected fine as $p_2F/2$. Which statement is correct?
- The analogue is $(1-s)PF/2$, the average over the coin of $0$ and $(1-s)PF$; writing $PF/2$ with a settlement in place ignores $s$
- The analogue is $(1-s)PF$, since each firm pays the discounted fine and the coin only decides which firm files first with the AA
- The analogue is $PF/2-sF$, since the fine is first split in half and the settlement discount is then taken off each firm's half
- The analogue is $PF/2$ whatever $s$, since in expectation each firm gets half the leniency and the discount nets out over the coin
<!-- YW5zOjA= -->
> The coin gives each firm a one-half chance of immunity (pays $0$) and a one-half chance of being second, paying $(1-s)F$ if convicted: $\frac12\cdot0+\frac12(1-s)PF=(1-s)PF/2$. The paper's $p_2F/2$ is the special case $s=0$ (US rule); keeping it with a settlement in place drops $s$.
> The first reporter pays nothing, so not every firm pays the discounted fine. The fine is never split, so subtracting $sF$ from a "half" mixes two wrong ideas. "Half the leniency" in the paper refers to the immunity lottery, and the second's discount does not net out.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), p. 8; Table 1, p. 16; fn. 4, p. 6 (EU vs US treatment of later reporters)

Q: The student model assumes that any report convicts the cartel with certainty, and it selects between the silent and the reporting equilibria by risk dominance. Compared with Blatter, Emons and Sticher, whose conviction probabilities are $p_a\le p_b$ for one report and $p_2$ for two, which statement is correct?
- Certain conviction keeps the core mechanism: the high-evidence firm still trades a halved fine against a rise from $p_a$ to $p_2$
- Certain conviction makes minimum standards $\hat\rho$ and markers more valuable, since any report now meets an evidence standard
- Certain conviction sets $p_a=p_2=1$, so $p_2\le2p_a$ always holds and asymmetry is idle; the authors use Pareto, not risk, dominance
- Certain conviction sets $p_a=p_2=1$, so $p_2\le2p_a$ fails and only firm $a$ reports; and the authors also select equilibria by risk dominance
<!-- YW5zOjI= -->
> With one report convicting for sure, $p_a=p_b=p_2=1$ and $p_2\le2p_a$ reads $1\le2$: the second report adds nothing, the high-evidence firm's reason for silence disappears, and asymmetry, standards and markers lose their bite. The student model is the perfect-evidence special case the paper departs from, so it can cite the paper for the tie lottery, not the evidence structure. And where silence and reporting are both equilibria, the authors select silence by Pareto dominance; risk dominance is the group's own choice to justify.
> With $p_2=p_a$ there is no trade-off left. Standards and markers matter only because evidence is imperfect and asymmetric. The condition holds, it does not fail, at $p_2=p_a=1$.
> Ref: Blatter, Emons & Sticher (2018; SSRN 2017 manuscript pagination), pp. 3, 5, 10, 14–15; Lecture 2 slides 14–16 (Pareto optimality), slide 43 (coordination)
