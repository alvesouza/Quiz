---
quiz: "Extra · Hard quiz — Oliveira and Lima (2025), the cement-cartel overcharge"
tags:
  case: "The cement cartel: case facts and market structure"
  did: "Difference-in-differences design and results"
  rg: "Repeated-game readings of the overcharge"
---

## case

Q: Which description of the Brazilian cement cartel matches CADE/DEE Working Paper 003 (Oliveira and Lima, 2025)?
- Exposed by a leniency application from Lafarge in 2006, convicted by CADE in 2014 with fines above BRL 3 bn, active since at least 1994
- Exposed by a Votorantim coordinator's complaint in 2006, convicted in 2011 with BRL 5.6 bn in fines, active since the 1960s per the records
- Exposed by dawn raids in February 2007 that grew out of the PAC inquiry, convicted in 2014 with BRL 3.1 bn in fines, active since 1987
- Exposed by a Votorantim employee's complaint in November 2006, convicted in May 2014 with BRL 3.1 bn in fines, records back to 1987
<!-- YW5zOjM= -->
> A commercial coordinator at Votorantim complained to the SDE on 23 November 2006; raids followed on 7–13 February 2007; CADE convicted six cement firms, three trade bodies and six individuals on 28 May 2014, with firm fines of BRL 3,113,453,058.64, the largest ever. ABESC minutes from 1987 are the earliest documentary evidence.
> Lafarge signed a settlement (TCC, BRL 43 m to the FDD), not a leniency agreement, and 1994 is the start of the overcharge period studied. The case reached CADE in 2011; BRL 5.6 bn is the fine updated to January 2025; the 1960s date is the whistleblower's claim, not the documents'. PAC was a demand programme, not an inquiry.
> Ref: Oliveira and Lima (2025), pp. 6, 10–13 (fns. 8, 11, 13), 17

Q: Which market features does the working paper cite as making cement prone to collusion?
- Differentiated brands, elastic demand and frequent entry, which together make cheating easy to detect through lost market share
- High transport costs over a 300–500 km radius, a homogeneous product, inelastic demand and entry barriers, with seven cartel firms near 85%
- A national market served by imports, a homogeneous product and low entry barriers, with eight firms sharing production in equal parts
- High transport costs, differentiated products and regulated prices, with the cartel firms holding roughly half of national production
<!-- YW5zOjE= -->
> Transport costs limit each plant to about 300–500 km, scale economies concentrate output, the product is homogeneous, few substitutes make demand inelastic, and quarry licensing can take up to five years. Seven of the eight largest producers were defendants and held about 85% of output (86% in 2006, 88.67% in 2007).
> Differentiation, elastic demand and frequent entry all work against collusion and are not the paper's description. The market is regional (competition is mainly at state level), not served by imports, and the cartel's share is far above one half.
> Ref: Oliveira and Lima (2025), pp. 13–14, 20 (fn. 17); Tadelis (2013), §10.4 (pp. 201–204)

## did

Q: Let $\bar y_{g,t}$ be the mean log price of group $g\in\{\text{cem},\text{ctl}\}$ (cement, or the control inputs) in period $t\in\{\text{pre},\text{post}\}$ around the February 2007 raids. Which expression is the difference-in-differences estimate of the raids' effect on cement prices, and what makes it causal?
- $\bar y_{\text{cem,post}}-\bar y_{\text{cem,pre}}$, which is causal if no other shock hit cement prices between the two periods (a before-after design)
- $\bar y_{\text{cem,post}}-\bar y_{\text{ctl,post}}$ alone, which is causal if cement and the controls had equal price levels before the raids (a yardstick)
- $(\bar y_{\text{cem,post}}-\bar y_{\text{cem,pre}})-(\bar y_{\text{ctl,post}}-\bar y_{\text{ctl,pre}})$, causal if the groups would have moved in parallel
- $(\bar y_{\text{cem,post}}-\bar y_{\text{ctl,pre}})-(\bar y_{\text{ctl,post}}-\bar y_{\text{cem,pre}})$, causal if the groups would have moved in parallel
<!-- YW5zOjI= -->
> The control group's change nets out common shocks (the construction cycle, inflation) from cement's change. The identifying assumption is parallel trends: without the raids, cement's log price would have moved like the controls'. In the regression version, $\ln p_{ist} = \beta\,(\text{Cement}_i\times\text{Post}_t)$ plus input, state and time effects, $\hat\beta$ plays this role, and $(e^{\hat\beta}-1)\times 100$ gives the percentage change.
> The paper presents before-after and yardstick comparisons as the two older methods that DiD synthesizes; each alone fails with common shocks or with different price levels. The last option mixes groups across periods and does not cancel either the group or the time effect.
> Ref: Oliveira and Lima (2025), pp. 18–21 (eqs. 1–2), p. 31 (fn. 25)

Q: What does the paper's event study, with 13 monthly leads and 8 lags around February 2007, show?
- All leads are insignificant, supporting parallel trends; the effect turns significant two months after the raids, in April 2007, at −1.58% to −3.51%
- The leads are significant and positive, showing cement prices already rising before the raids; the lags turn negative only after the 2014 conviction
- All leads are insignificant, which proves that trends stayed parallel after the raids; the effect is largest in February 2007 and fades within two months
- The leads are insignificant but so are all the lags, so the authors fall back on the pooled DiD coefficient, which is significant only at the 10% level
<!-- YW5zOjA= -->
> No lead coefficient differs from zero, so before the SDE intervention cement's price path did not diverge from steel bars' and lime's. The effect becomes significant in the second month after the raids (April 2007, p-value 0.003), with effects from −1.58% to −3.51%.
> Flat pre-trends support, but cannot prove, the counterfactual parallel trend after the raids, which is unobservable. The lags are significant, and the pooled SINAPI estimates are significant at 5%; only the CBIC robustness data reach just 10%.
> Ref: Oliveira and Lima (2025), pp. 21–24, 29–30 (Figure 4, fn. 24), 39

Q: Why does the paper use steel bars CA-50 and CA-60 and hydrated lime as controls, in a short window around February 2007?
- Because those inputs were sold by the same cartel firms, so comparing them within each firm isolates the effect of the raids on cement alone
- Because cement abroad was too costly to compare, and the window stops before the 2014 conviction so as to avoid the structural remedies
- Because those inputs share cement's raw materials, which guarantees parallel trends, and the window was chosen to include the PAC boom
- Because the cartel was nationwide, ruling out untreated states; those kg-priced inputs do not enter cement, and a short window avoids PAC
<!-- YW5zOjM= -->
> With virtually every producer in the cartel across the country, no untreated state or firm exists. The controls are the only SINAPI inputs priced per kg that neither enter cement nor contain it; lime shares limestone but its ~185-firm sector was not cartelized. PAC, announced on 28 January 2007, boosted cement demand, so a long window would confound the cartel's break with the boom.
> The controls were not made by the cartel firms. Foreign cement was rejected because construction cycles and regulation differ across countries. Sharing inputs guarantees nothing, and including PAC is what the window is built to avoid; the 2014 cutoff belongs to the savings scenarios, not to the estimation window.
> Ref: Oliveira and Lima (2025), pp. 7, 20, 23–25 (fns. 20–22)

Q: Which statement of the main results matches the working paper?
- No pre-trends; prices fell 10–20% after the raids, in line with OECD overcharge benchmarks, implying BRL 88.7 bn of savings from 2007 to 2022
- No significant leads; prices fell 1.40–2.35% across specifications, preferred 2.02%, implying about BRL 11.8 bn of savings from 2007 to 2022
- Significant leads in late 2006; prices fell 2.02% only once those were removed, implying about BRL 11.8 bn of savings from 2007 to 2014
- No significant leads; prices fell 15.47% on average, as in Boyer and Kotchoni, implying about BRL 5.84 bn of savings from 2007 to 2014
<!-- YW5zOjE= -->
> Table 2 gives falls of 1.40–2.02% with February 2007 as the break and 1.59–2.35% with March 2007; the preferred window (June 2006 to August 2007) gives 2.02%. Applied to 85% of national consumption, that overcharge saves about BRL 11.8 bn from February 2007 to December 2022 (December 2022 prices), which the authors call a lower bound.
> 10% and 20% are benchmark scenarios (USSG and the CADE case), not estimates; BRL 88.7 bn is the 20% scenario to May 2019. 15.47% is Boyer and Kotchoni's meta-analytic mean. BRL 5.84 bn is the 2.02% scenario to May 2014.
> Ref: Oliveira and Lima (2025), pp. 7–9, 30–32, 40–47 (Tables 2, 5–8)

## rg

Q: Cement prices fell after the February 2007 raids and rose from September 2007. Which repeated-game reading does the paper offer, citing Harrington (2004b, 2005)?
- A cartel prices below the monopoly level to avoid suspicion; once detected and turned tacit, that motive is gone and prices can rise
- The raids set off a Green–Porter price war, which ended once the firms learned that the price fall came from demand and not from cheating
- The raids pushed the critical discount factor above the firms' $\delta$, so collusion collapsed and prices rose only because of PAC demand
- An explicit cartel prices at the monopoly level, and after detection the firms push prices higher still to signal toughness to the authority
<!-- YW5zOjA= -->
> Harrington's detection-avoidance logic: an explicit cartel holds prices below the profit-maximizing level so that buyers and authorities do not grow suspicious. After detection, with no direct evidence of new communication, tacit collusion carries no such risk, so prices can climb toward the collusive optimum. The rise did not appear in steel bars or lime (Figure 1A).
> The paper does not read the dip as a Green–Porter war. A collapse of collusion would lower, not raise, prices, and PAC was handled by the window. Monopoly pricing plus signalling is not the cited argument.
> Ref: Oliveira and Lima (2025), p. 27; Lecture 5 slides 28–29, 34; Tadelis (2013), §10.4 (pp. 201–204)

Q: Harrington (2004a) argues that firms keep post-cartel prices high when damages will be measured against them. Let $p_c$ be the cartel price, $p_0$ the competitive price and $p_1$ the post-cartel price used as counterfactual, with $p_0 < p_1 < p_c$, and $Q$ the cartel-period volume. In a leniency model whose cost of conviction contains damages $RC$, what follows?
- Measured damages are $(p_1-p_0)Q$, the post-cartel markup, so they overstate the harm whenever $p_1$ stays close to $p_c$
- Measured damages are $(p_c-p_0)Q$ whatever $p_1$ is, since courts observe the competitive price once the cartel ends
- Measured damages are $(p_c-p_1)Q$, short of the true $(p_c-p_0)Q$ by $(p_1-p_0)Q$, so the $RC$ in the conviction cost is understated
- Measured damages are $(p_c-p_1)Q$, above the true $(p_c-p_0)Q$ by $(p_1-p_0)Q$, so the $RC$ in the conviction cost is overstated
<!-- YW5zOjI= -->
> The counterfactual is read off the post-cartel price, so measured damages are $(p_c-p_1)Q=(p_c-p_0)Q-(p_1-p_0)Q$. Every unit by which firms keep $p_1$ above $p_0$ cuts their liability, which is why the bias is larger in concentrated, long-lived cartels such as cement. The same inflated benchmark understates the 2.02% overcharge itself.
> The post-cartel markup $p_1-p_0$ is the error, not the damages. Courts never observe $p_0$ directly; it has to be estimated. Since $p_1 > p_0$, $p_c - p_1 < p_c - p_0$, so overstatement is an arithmetic slip. The paper adds that art. 37, I (fine no lower than the advantage obtained) creates the same incentive for the fine.
> Ref: Oliveira and Lima (2025), pp. 8, 33–36

Q: Under grim trigger with Bertrand reversion, $n$ symmetric firms split the monopoly profit $\pi^m$ equally; a deviator undercuts slightly, earns almost $\pi^m$ once and zero forever after. With discount factor $\delta$, which critical value and implication are correct?
- $\delta^*=1/n$, falling in $n$, so markets with many firms, such as the fragmented lime sector, collude more easily than cement
- $\delta^*=1-1/n$, falling in $n$, so adding firms makes collusion easier because each firm's gain from deviating shrinks
- $\delta^*=n/(n+1)$, rising in $n$, so concentration helps collusion only where the firms also face high transport costs
- $\delta^*=1-1/n$, rising in $n$, so concentration (seven firms with about 85% of output) makes collusion easier to sustain
<!-- YW5zOjM= -->
> Colluding gives $\pi^m/[n(1-\delta)]$; deviating gives $\pi^m$ now and 0 later. The constraint $\pi^m/[n(1-\delta)] \ge \pi^m$ gives $\delta \ge 1-1/n$, which rises with $n$: fewer firms mean a larger share to protect and a smaller relative gain from stealing the market, so concentration, homogeneity and barriers to entry favour collusion.
> $1/n$ inverts the comparative static. With more firms the deviation gain grows relative to each share, it does not shrink. $n/(n+1)$ is not the Bertrand threshold, and transport costs are a separate factor. The working paper itself derives no $\delta^*$; it lists the structural factors (Ivaldi et al., 2003; Harrington, 2015).
> Ref: Oliveira and Lima (2025), p. 14; Lecture 5 slides 28–29, 34; Tadelis (2013), §10.3–10.4 (pp. 197–204)

Q: Why does the paper treat its BRL 11.8 bn savings figure for 2007–2022 with caution, citing Green and Porter (1984) and Rotemberg and Saloner (1986)?
- Because those models show that cartels never re-form after detection, so the savings should be computed over a horizon longer than fifteen years
- Because cartels can alternate collusion and price wars after information or demand shocks, so fifteen years with no new coordination is unrealistic
- Because those models predict that price wars break out in booms, so the PAC boom after 2007 must have lowered cement prices independently of the raids
- Because those models imply overcharges of 10–20%, so the 2.02% estimate must be replaced by the OECD benchmark whenever savings are computed
<!-- YW5zOjE= -->
> The savings assume the market stayed competitive after the raids. Since cartels "can alternate phases of collusion and price wars in response to information or demand shocks", fifteen years without new coordination is unlikely, so the paper also reports shorter windows: to February 2010, to May 2014 and to May 2019.
> Green–Porter wars follow unobserved demand falls under imperfect monitoring; Rotemberg–Saloner wars come in booms because deviation pays most then. Neither says cartels never re-form, neither yields an overcharge figure, and the paper does not use them to explain the post-2007 price path.
> Ref: Oliveira and Lima (2025), pp. 8–9, 42–43; Tadelis (2013), §10.4 (p. 203)
