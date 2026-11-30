---
quiz: "Paper 6 · Hard quiz — Marvão and Spagnolo (2016), Cartels and leniency: taking stock"
tags:
  theory: "Theory: Motta–Polo against Spagnolo, strategic risk, pre-emption and side effects"
  evidence: "Descriptive, econometric and laboratory evidence"
  policy: "Damages, settlements and what the survey supports for the CADE model"
---

## theory

Q: Marvão and Spagnolo argue that Motta and Polo's model cannot capture two channels through which leniency deters cartels. Which modelling assumption do they blame?
- The AA's budget constraint, which rules out rewards for reporters and therefore the deterrence that rewards create through distrust
- Simultaneous reporting after an investigation opens, which rules out a race in which each firm fears the other will report first
- One firm's evidence convicting every member, which removes any value of a second report and so of reductions graded by evidence
- A deviator ceasing at once to be liable, which shuts down both the protection-from-fines and the strategic-risk channels
<!-- YW5zOjM= -->
> The survey's critique is that in Motta and Polo a defecting member immediately stops being liable, while in reality a deviator stays exposed for years. That removes (a) the incentive to report when deviating, the "protection from fines" effect, and (b) the incentive to report out of fear that the partner reports first, the "strategic risk" effect. The same assumption in Houba et al. (2015) "misleadingly predicts" no effect of pre-investigation leniency.
> The fear of being reported first is one of the missing channels, but the survey traces it to the liability assumption, not to simultaneity. The budget constraint and one-report conviction are real features of Motta and Polo, yet neither is what the survey blames.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 5–6, 12; Motta & Polo (2003; 1999 WP), p. 6

Q: Two cartel firms simultaneously stay silent ($N$) or report ($R$). Both silent pay $S$ each; a lone reporter gets $T$ and its silent partner $U$; both reporting get $W$ each, with $S>T$ and $W>U$, so (N, N) and (R, R) are both equilibria. Let $q$ be the probability a firm puts on its partner staying silent. Which statement is correct?
- $N$ is a best reply iff $q\ge(S-T)/[(S-T)+(W-U)]$, and (N, N) is risk dominant iff $S-T>W-U$; a harsher sanction on the silent partner lowers $U$ and favours (N, N)
- $N$ is a best reply iff $q\ge(W-U)/[(S-T)+(W-U)]$, and (N, N) is risk dominant iff $S-T>W-U$; a harsher sanction on the silent partner lowers $U$ and favours (R, R)
- $N$ is a best reply iff $q\ge(W-U)/[(S-T)+(W-U)]$, and (N, N) is risk dominant iff $S>W$; a harsher sanction on the silent partner lowers $U$ but leaves selection alone
- $N$ is a best reply iff $q\ge1/2$, and (N, N) is risk dominant iff $S-T>W-U$; a harsher sanction on the silent partner lowers $U$ and favours (N, N)
<!-- YW5zOjE= -->
> $N$ pays $qS+(1-q)U$ and $R$ pays $qT+(1-q)W$, so $N$ is a best reply iff $q(S-T)\ge(1-q)(W-U)$, i.e. $q\ge q^*=(W-U)/[(S-T)+(W-U)]$. In a symmetric 2×2 game (N, N) risk dominates iff its deviation loss is larger, $S-T>W-U$, which is $q^*<1/2$. A program that "exposes its partners to harsh sanctions" lowers $U$, raises $W-U$ and $q^*$, and so makes silence need more trust: this is Spagnolo's strategic-risk channel, read through Harsanyi–Selten risk dominance.
> A threshold of $(S-T)/[(S-T)+(W-U)]$ inverts the indifference condition. $S>W$ is the Pareto comparison, not risk dominance. The threshold $q^*$ equals $1/2$ only when the two deviation losses are equal.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF p. 6 and fn. 2; Lecture 2 slide 43 (coordination games); Lecture 2 slides 93–99 (expected payoffs, indifference)

Q: Which list matches the results that Marvão and Spagnolo attribute to Spagnolo (2000a, 2004)?
- Leniency before an investigation is always optimal; leniency for every reporter, not only the first; full deterrence at a finite fine; rewards can reach the first best
- Leniency before an investigation is always optimal; full leniency for the first only; full deterrence needs a detection probability bounded away from zero; rewards can reach first best
- Leniency before an investigation is always optimal; full leniency for the first only; full deterrence at a finite fine even as detection goes to zero; rewards can reach first best
- Leniency before an investigation is always optimal; full leniency for the first only; full deterrence at a finite fine; rewards backfire, as in the lab, so first best is out of reach
<!-- YW5zOjI= -->
> The survey lists: pre-investigation leniency is always optimal; programs must be strict, restricting (full) leniency to the first reporter "so as not to shut down the two most crucial deterrence channels"; severe enough sanctions deter completely at a finite fine even if detection without reports goes to zero; rewards funded by non-applicants' fines make costless complete deterrence theoretically achievable; and the extra deterrence is a notion of riskiness tied to risk dominance.
> Leniency for every reporter is Motta and Polo's implication, which the survey contrasts with Spagnolo's. Deterrence in Spagnolo survives zero exogenous detection, which is the point of the strategic-risk channel. The reward failure belongs to Apesteguia et al. (2007), a one-shot lab result, not to Spagnolo's theory.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 6–7, 20

Q: Which statement about Harrington (2008) and the pre-emption literature, as Marvão and Spagnolo report them, is correct?
- With time-varying detection, a more generous reduction destabilizes cartels, so only the first gets immunity, if the detection CDF is weakly concave and stand-alone conviction is under 50%
- With detection varying over time, a generous reduction for the second reporter slows the race to report, so later reporters should get nothing, and this holds without further conditions
- With a fixed detection probability firms report on the equilibrium path, and Harrington (2013) shows that pre-emptive reporting requires the authority to pay rewards to the first reporter
- Harrington (2013) finds pre-emptive reporting only when signals on detection are public, and Gärtner (2013) finds it weakest when firms failing to pre-empt are punished severely
<!-- YW5zOjA= -->
> Harrington (2008) drops the fixed detection probability that made firms never use leniency in equilibrium; a more generous fine reduction destabilizes the cartel, so immunity should go to the first reporter only, under the conditions of fn. 4. Harrington (2013) has private signals, which put pre-emptive reporting on the equilibrium path; Gärtner (2013) finds pre-emption larger with "a relatively severe punishment of firms which fail to pre-empt others", even without rewards.
> Nothing in the survey says a generous second place slows the race. A fixed detection probability is what produced no reporting in equilibrium. Pre-emption arises with private, not public, signals, and severe punishment of laggards strengthens it.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF p. 7 and fn. 4; p. 10; p. 22

Q: Besides lowering the expected sanction, which harmful effects of poorly designed leniency programs does Marvão and Spagnolo's survey describe?
- Programs cut the number of convictions, so authorities judged by cases won are tempted to make leniency stricter than welfare requires
- Repeat offenders can exploit a lenient program, and the threat to report can act as a punishment device that stabilizes cartels
- Programs always shorten detected cartels' duration, which on Harrington and Chang's reading shows that deterrence has gone up
- Programs raise collusion costs only for small firms, so large multinationals rarely report and the program loses its main bite
<!-- YW5zOjE= -->
> The survey lists "exploitability" by repeat offenders (Spagnolo 2004; Marvão 2015 finds repeat offenders get higher reductions) and leniency as a punishment threat: a credible threat to report a partner who breaks the deal can enforce illegal agreements (Buccirossi and Spagnolo 2006), and programs "seem to be used by cartel members as punishment strategies".
> The agency problem runs the other way: authorities judged by cases won are tempted to be too generous. Harrington and Chang read shorter durations after a policy change as less deterrence, not more. Brenner (2011) finds large multinationals more likely to report.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 3–4, 7, 16–18, 22, 27

## evidence

Q: Which set of facts about European Commission cartel cases and about the overall evidence does Marvão and Spagnolo's survey report?
- About 52% of EC cartel fines in 1998–2014 had leniency reductions, about 4 recipients per cartel; the authors call the deterrence evidence strong and consistent
- About 26% of EC cartel fines in 1998–2014 had leniency reductions, an average reduction of 4% per member; the authors call the deterrence evidence conclusive
- About 52% of EC cartel fines in 1998–2014 had leniency reductions, 1 recipient per cartel and falling, an average reduction of 50%; the evidence is called weak
- About 52% of EC cartel fines in 1998–2014 had leniency reductions, about 4 recipients per cartel and rising, an average cut of 26%; the evidence is "rather weak"
<!-- YW5zOjM= -->
> The survey reports reductions in 52% of EC cartel fines (1998–2014), on average 4 leniency recipients per cartel and rising, and an average reduction of 26% per fined member; it reads these figures as overuse. Its verdict: the most favourable evidence is for the US, "But overall, the evidence is in general rather weak."
> The verdict is not "strong" or "conclusive". The 26% is the average reduction, not the share of fines; one recipient per cartel and falling contradicts the "rising" trend the survey stresses. (The 50% is the reduction one member got in the first EU decision, British Sugar.)
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 4, 13–14, 27–28

Q: Which pairing of study and finding matches Marvão and Spagnolo's account of the econometric evidence?
- Miller (2009): US detections rose after the 1993 reform, then fell below the pre-policy level; Gärtner and Zhou (2012): 40% of EU applications late, often over 10 months
- Miller (2009): US detections fell at once after the 1993 reform, the pattern of pure deterrence; Gärtner and Zhou (2012): EU applications came within days of a cartel's collapse
- Brenner (2009): the 1996 EU notice produced rising and then falling detections, the deterrence signature; Miller (2009): the 1993 US reform had no measurable effect
- Brenner (2009): longer cartel durations after the 1996 EU notice, a sign of deterrence; Gärtner and Zhou (2012): the 2002 EU policy raised firms' propensity to apply
<!-- YW5zOjA= -->
> Miller's count method reads an immediate rise in detections as better detection and a later fall below the pre-policy level as deterrence; he finds both after the 1993 US reform, "probably" the most important empirical contribution. Gärtner and Zhou find 40% of EU applications delayed, often by over 10 months, so the real race is slow.
> Miller's pattern is a rise and then a fall, not an immediate fall. Brenner finds no rise in duration, no short-run rise and no long-run fall in detections for the 1996 notice, which is inconsistent with deterrence. Gärtner and Zhou find the 2002 policy had a negative effect on the decision to apply.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 14–15, 18

Q: Which statement about the laboratory evidence surveyed by Marvão and Spagnolo is correct?
- Hinloopen and Soetevent (2008a) find that granting 90% to both firms when both report deters cartels best, since 70% of pairs then report together
- Bigoni et al. find that with leniency the exogenous detection probability matters more than the fine, so random inspections should be expanded
- Hinloopen and Soetevent (2008b), with 100% off for the first, 50% for the second and none after, find large deterrence from pre-investigation leniency
- Apesteguia, Dufwenberg and Selten (2007) find that rewards for reporters produce the lowest prices and the least cartel formation of all treatments
<!-- YW5zOjI= -->
> Hinloopen and Soetevent (2008b): full immunity for the first, a 50% reduction for the second, nothing for the rest, leniency only before an investigation; substantial deterrence, lower prices, fewer and shorter-lived cartels. That structure is close to the CADE rule, though the design does not isolate the second-place effect.
> In the 2008a "exploitable" treatment the policy was exploited (70% of pairs reported simultaneously) and leniency reduced welfare. Bigoni et al. find the opposite ranking: with leniency the fine matters much more and exogenous detection becomes "practically irrelevant", with deterrence even at zero detection, driven by distrust. In Apesteguia et al. the reward treatment gave the highest prices and most cartel formation.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 20–21, 23

## policy

Q: A student model of Brazil's rules charges double civil damages to firms that sign no agreement and gives the second reporter a settlement discount. What can the group take from Marvão and Spagnolo on damages and settlements?
- The survey shows damages always undermine leniency, so immunity recipients must be shielded and claimants denied the leniency statements
- Backing for minimal civil liability of the immunity recipient and full evidence access for victims; silent on multiplied damages, settlements
- A full treatment of multiplied damages, including US detrebling for cooperators, showing that double damages for non-signatories are optimal
- A detailed analysis of how settlement discounts for second reporters interact with leniency, favouring discounts of 30–50% as in Brazil
<!-- YW5zOjE= -->
> Reporting Buccirossi, Marvão and Spagnolo (2015), the survey says damage actions can improve leniency "through a legal regime in which the civil liability of the immunity recipient is minimized and full access to all the evidence ... including leniency statements, is granted to claimants". That supports the immunity-recipient side of the CADE design; harsh treatment of non-signatories fits the strategic-risk logic only by inference.
> Damages can reduce the attractiveness of leniency, but the survey does not say they always do, and it wants claimants to see leniency statements. It says nothing on multiplied damages, detrebling, or damages relief for later cooperators, and settlements get one clause ("can only award a limited discount"). Nothing on Brazil, and no debarment: thin spots of a survey that largely defends its authors' own framework.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 3, 12, 17, 27

Q: A student group models Brazil's rules (leniency for the first reporter only, a settlement discount of 30–50% for the second) and writes that Marvão and Spagnolo show "a generous second place slows the race to report". Which assessment is accurate?
- Accurate: the survey's recommendations rule out any reduction for later reporters and tie generous second places to slower reporting
- Accurate in spirit: Hinloopen and Soetevent (2008a) find that generous terms for both reporters delay reporting, as few pairs report together
- Inaccurate: the survey argues that a generous second place speeds the race and so raises deterrence, which is the opposite of the claim
- Not in the survey: it backs first-only immunity, allows limited cuts for later reporters, and links generosity to joint reports in the lab
<!-- YW5zOjM= -->
> The survey's list of optimal features is "full amnesty and limited liability for the first reporting firm only, limited leniency reductions to subsequent reporters if the authorities don't have sufficient information (or sufficient budget) to guarantee a conviction", which supports "first only" and leaves room for a limited second-place discount. No sentence says a generous second place slows the race; its case against generosity runs through deterrence and exploitation. The slowdown claim belongs to the group's own model, or to Gärtner (2013) and Spagnolo (2004) as primary sources.
> Later reporters are not ruled out. In Hinloopen and Soetevent (2008a) generous terms for both produced simultaneous reports by 70% of pairs, not delay, together with lower welfare. The survey never claims that generosity speeds the race and raises deterrence.
> Ref: Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 6, 10, 21, 27
