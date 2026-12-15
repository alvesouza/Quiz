---
quiz: "2026-12-15 · 09 · Collusion — how cartels arise, what sustains and breaks them, and how authorities deter them (simple foundations quiz, 10 questions: 8 foundations, 2 deterrence)"
tags:
  foundations: "Foundations: formal setup, conditions, assumptions, formal results, empirics"
  deterrence: "Deterrence: sanctions and leniency"
---

## foundations

Q: The Lecture 2 slides write a Cournot cartel as a 2×2 game: (Cartel, Cartel) pays 1,012 each, (Deviate, Deviate) pays 900 each, and a firm that deviates while the other keeps the cartel output gets 1,139 against 759. The slides ask which game has the same structure. Which is it?
- A coordination game, since (Cartel, Cartel) and (Deviate, Deviate) are both Nash equilibria and the firms only need to agree on one of them
- A battle of the sexes, since both firms want to coordinate but each prefers the cartel profile in which it produces the larger output
- A prisoner's dilemma: Deviate strictly dominates Cartel for each firm, yet both earn more at (Cartel, Cartel) than at the equilibrium
- A game with no pure equilibrium, like matching pennies, since each firm wants to produce more when the other produces less
<!-- YW5zOjI= -->
> Foundation 1 (how collusion arises as a game). Deviate is the best response to both columns (1,139 > 1,012 and 900 > 759), so the one-shot equilibrium is Cournot, while the cartel Pareto dominates it for the firms: $\pi^{dev}>\pi^{cartel}>\pi^{Nash}$, the prisoner's-dilemma ranking. That is why a cartel cannot rest on a one-shot agreement: each member is tempted to produce more. (Cartel, Cartel) is not an equilibrium of the stage game.
> Ref: Lecture02.pdf, "Cournot duopoly: cartel" (PDF p. 58, slide 25); Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, items 1–2; Tadelis (2013) §10.4 (pp. 201–202)
> Similar: Simulados/quiz-lecture02-2-cournot-bertrand (cartel and deviation outputs)

Q: In the Lecture 5 homework, two Cournot firms ($P=100-q_1-q_2$, unit cost 10) play forever with discount factor $\delta$, without any explicit agreement; the cartel pays 1,012.5 each, the best deviation 1,139.1 and Cournot 900. Grim trigger sustains the cartel iff $\delta\ge9/17$. Which comparison sets this threshold?
- Today's cartel profit against the Cournot profit: the cartel survives whenever 1,012.5 exceeds 900, whatever the discount factor
- The deviation profit against the Cournot profit: the cartel survives only if deviating earns less than the punishment does
- The cartel profit against the monopoly profit: each firm gets half of 2,025, so the cartel needs a discount factor of at least one half
- The one-period gain from deviating, about 127, against the loss of about 112 in every later period, which weighs more as δ grows
<!-- YW5zOjM= -->
> Foundation 2 (the incentive constraint). $\pi^{cartel}\ge(1-\delta)\pi^{dev}+\delta\pi^{Nash}$, i.e. $\delta\ge(\pi^{dev}-\pi^{cartel})/(\pi^{dev}-\pi^{Nash})=126.56/239.06=9/17$. Collusion is "tacit": nobody signs anything; each firm's belief that rivals will revert to Cournot after a deviation makes the cartel output self-enforcing. Impatience (low $\delta$) and infrequent interaction (a long period, so a low effective $\delta$) break it. The deviation profit exceeds the Cournot profit, so the second option can never hold.
> Ref: Lecture05.pdf, "Homework: tacit collusion in oligopoly" (PDF p. 81, slide 34); Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, item 3; Tadelis (2013) §10.4 (pp. 201–203)
> Similar: Simulados/quiz-lecture06-1-cournot-collusion

Q: In the repeated Cournot duopoly, grim trigger punishes a deviation by producing the Cournot output forever. Why is this punishment credible?
- Because the firms sign a commitment to produce the Cournot output after a deviation, which the competition authority enforces
- Because producing the Cournot output every period is a stage Nash equilibrium, so no firm gains by deviating from the punishment
- Because the punishment lasts only one period, after which the firms return to the cartel, so carrying it out costs almost nothing
- Because the deviator is expelled from the market, so the remaining firm becomes a monopolist and gladly carries out the punishment
<!-- YW5zOjE= -->
> Foundation 2 (credibility). In the punishment state, each firm expects the rival to produce 30, and 30 is its best response; a one-stage deviation only lowers today's profit and does not change the future. Credible punishments are part of the solution's list of what eases collusion: the lower the punishment profit, the more a deviator loses. No authority enforces a cartel, and a one-period punishment would be milder, which makes collusion harder, not easier.
> Ref: Lecture05.pdf, "Grim trigger: is it an SPE?" (PDF p. 71, slide 29); Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, items 3 and 5; Tadelis (2013) §10.4 (pp. 201–202)
> Similar: Simulados/quiz-lecture05-2-grim-trigger

Q: The homework solution says that with $n$ symmetric Cournot firms the grim-trigger threshold becomes $(n+1)^2/((n+1)^2+4n)$, equal to 9/17 for two firms and close to 1 for many. Why do more firms make tacit collusion harder?
- Each member's share of cartel profit shrinks as firms are added, while a deviator's one-shot gain stays large, so the threshold rises
- More firms make deviations easier to see, since each firm's output is a smaller share of the market, so punishments start sooner
- More firms raise the Cournot profit each firm earns in the punishment phase, which makes the threat of reverting to Cournot stronger
- More firms lower the threshold, since the cartel profit is shared among more members, and each loses less by sticking to the cartel
<!-- YW5zOjA= -->
> Foundation 3 (market features and what they do). With more members, the cartel profit per firm falls like $1/n$, so the future loss from cheating shrinks, while the one-shot gain from expanding against a restrained industry stays large. The same logic gives $\delta\ge1-1/n$ for Bertrand. Cournot profit per firm falls with $n$, and a smaller share of output makes a deviation harder, not easier, to notice.
> Ref: Lecture05.pdf, "Homework: tacit collusion in oligopoly", item 5 (PDF p. 81, slide 34); Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, item 5; Tadelis (2013) §10.4 (pp. 201–204)
> Similar: Simulados/quiz-lecture06-1-cournot-collusion (n firms)

Q: Grim trigger assumes that each firm sees the others' outputs or prices at the end of every period. What does dropping this assumption do to tacit collusion, according to the homework's official solution?
- It is harmless, since firms can always infer a rival's output from its accounts at the end of the year and punish the deviation then
- It makes collusion easier, since firms that cannot see each other's prices cannot be tempted to undercut, which removes the deviation gain
- It makes collusion harder: punishment starts only if a deviation is detected, and secret discounts or volatile demand can mask one
- It changes nothing, since grim trigger punishes any history that differs from the cartel path, whether or not the firms observe it
<!-- YW5zOjI= -->
> Foundation 3 (the monitoring assumption). Strategies can condition only on what players observe. A secret price cut that is detected late, or never, earns the deviation profit for longer before punishment starts, which is like a lower $\delta$. Demand fluctuations make it worse: a low price may be a deviation or a bad demand draw, so firms cannot tell cheating from bad luck. A deviation is tempting precisely because it is profitable, seen or not.
> Ref: Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, item 5; Lecture05.pdf, "Homework" (PDF p. 81, slide 34); Tadelis (2013) §10.4 (pp. 203–204)
> Similar: Simulados/quiz-topic-T13-collusion-price-wars-hard-2026-11-13

Q: Tadelis notes that real cartels go through occasional price wars, after which collusion is restored. What does the basic repeated-game model say about them?
- Price wars are the punishment phase of grim trigger, so the model predicts one in every period that follows a fall in demand
- Price wars show that the firms were never colluding, since a cartel that is a subgame-perfect equilibrium cannot ever break down
- Price wars happen because firms are impatient, so the theory predicts them whenever the discount factor is below the threshold
- With perfect monitoring a price war is off the path and never seen; observed wars suggest firms cannot easily detect cheating
<!-- YW5zOjM= -->
> Foundation 4 (what the result does and does not predict). In a subgame-perfect equilibrium with perfect monitoring, nobody deviates on the path, so punishments are never carried out. Observed wars are "puzzling" unless deviations are hard to detect (OPEC's outputs): then low prices must trigger punishment even when caused by demand, and wars happen on the equilibrium path (Green and Porter). Grim trigger never returns to collusion, so it cannot explain wars that end; and below the threshold there is no collusion to break.
> Ref: Tadelis (2013) §10.4 (pp. 203–204); Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, item 5
> Similar: Simulados/quiz-group-G2-lectures-4-6-foundations-2026-12-14 (Green and Porter)

Q: Two Bertrand firms with equal constant marginal cost play forever and collude on the monopoly price under grim trigger, reverting to marginal-cost pricing after a deviation. How does the threshold compare with the 9/17 of the Cournot homework?
- Bertrand collusion needs $\delta\ge1/2$, below the Cournot 9/17: reverting to marginal-cost pricing is a harsher punishment than Cournot
- Bertrand collusion is impossible for any $\delta$, since the Bertrand paradox drives the price to cost in every period of the repeated game
- Bertrand collusion needs $\delta\ge9/17$, as in Cournot, since the threshold does not depend on demand, cost or the way firms compete
- Bertrand collusion needs a higher $\delta$ than Cournot, since a deviator who undercuts by a cent takes the whole market, not part of it
<!-- YW5zOjA= -->
> Foundation 4 (comparing results). Each firm gets $\pi^m/2$ colluding; undercutting earns almost $\pi^m$ once; then profits are zero. So $\pi^m/2\ge(1-\delta)\pi^m$, i.e. $\delta\ge1/2$. The deviation gain is larger than in Cournot, but the punishment is much harsher, and the net effect lowers the threshold: the model that is most competitive in one shot supports collusion most easily when repeated. The paradox describes the stage game only; the threshold is independent of $a,b,c$ within a model, not across models.
> Ref: Lecture02.pdf, "Bertrand paradox" and "Cournot or Bertrand?" (PDF pp. 87, 89, slides 39–40); Lecture06.pdf, "The folk theorem" (PDF p. 18, slide 10); Tadelis (2013) §10.4 (pp. 201–204), Exercise 10.8 (tacit collusion with zero marginal cost); Artigos/report-short-paper-articles.pdf, §4
> Similar: Simulados/quiz-lecture06-2-bertrand-price-wars

Q: Theory says collusion is easier with few firms, homogeneous products, stable demand and frequent interaction. A researcher compares the industries of cartels convicted by CADE with other industries, to test this. What is the main threat?
- Convicted cartels are too few to compare, so the researcher should survey firms on whether they collude, which yields larger samples
- Convicted cartels are a selected sample: detection depends on the same features and on leniency, so they may not represent all cartels
- Industries with few firms have larger firms, which pay higher fines, so the comparison measures fines rather than how often firms collude
- Cartels form in every industry with the same probability, so differences between convicted and other industries reflect only chance
<!-- YW5zOjE= -->
> Foundation 5 (empirics). The prediction concerns where cartels form and last, but only detected cartels are seen, and detection is not random: stable, transparent markets are also easier to screen, and leniency applications come from cartels that are breaking down. The sample therefore mixes the incidence of collusion with the probability of detection. Self-reported collusion is not credible data, and the null that cartels are equally likely everywhere is what the test is meant to reject.
> Ref: Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, item 5 ("Defesa da concorrência"); Artigos/report-short-paper-articles.pdf, Paper 3 (the cement cartel was exposed by an employee whistleblower); Tadelis (2013) §10.4 (pp. 201–204)
> Similar: Simulados/quiz-extra-cement-cartel-overcharge-2026-11-30

## deterrence

Q: Suppose that while colluding each firm bears an expected sanction $s>0$ per period (the probability of detection times the fine), while the Cournot punishment phase carries none. What does this do in the repeated game, and how, per the homework solution, do authorities such as CADE use the theory?
- It lowers the threshold on δ, since sanctions make firms value the future more, while authorities look only for written agreements
- It has no effect on the threshold, since the sanction is paid by all firms alike, while authorities look only at the level of prices
- It lowers the cartel's profit per period and raises the threshold on δ; authorities also screen for features such as price transparency
- It raises the deviation profit, since a deviator is never fined, so firms deviate at once; authorities therefore stop investigating cartels
<!-- YW5zOjI= -->
> Deterrence. With the sanction, the constraint becomes $\pi^{cartel}-s\ge(1-\delta)\pi^{dev}+\delta\pi^{Nash}$, so the threshold rises from $(\pi^{dev}-\pi^{cartel})/(\pi^{dev}-\pi^{Nash})$ to $(\pi^{dev}-\pi^{cartel}+s)/(\pi^{dev}-\pi^{Nash})$: higher detection or fines break cartels among less patient firms. Because collusion needs no explicit agreement, the solution notes that authorities screen for market features that ease it: price transparency, stable demand, homogeneous products and frequent contact. This simple sanction model is an illustration, not a slide statement.
> Ref: Cases/Aula05_Conluio_Tacito_Solucao_BB.pdf, item 5; Artigos/report-short-paper-articles.pdf, §4 ("Expected sanction" and "Enforcement"); Tadelis (2013) §10.4 (pp. 201–203)
> Similar: Simulados/quiz-extra-responsabilizacao-360-2026-11-30

Q: A leniency programme grants immunity, or a large fine reduction, to the first cartel member that reports the cartel. According to the short-paper literature report, how does it destabilise cartels, and what is the caveat?
- The first reporter can cheat and report at once, which starts a race to report; lower fines can, however, stabilise surviving cartels
- It raises the fines on every cartel member equally, which lowers the cartel profit but leaves each member's gain from deviating unchanged
- It works only after a cartel has been detected, so it cannot change the incentives of firms that are still colluding without being caught
- It rewards the last firm to confess with the largest reduction, so firms wait until the authority holds proof before they come forward
<!-- YW5zOjA= -->
> Deterrence (leniency). Leniency adds a deviation that is both profitable and safe: undercut the cartel and report it, escaping the fine. The deviation payoff rises, the incentive constraint tightens, and each member fears being reported first, a prisoner's-dilemma race (Motta and Polo 2003; Spagnolo 2004). The caveat (Bigoni et al. 2012): lower fines also lower the expected sanction, which can stabilise the cartels that survive; and damages imposed on applicants reduce the value of confessing (Law 14,470/2022). Leniency rewards the first reporter, and it matters most before detection.
> Ref: Artigos/report-short-paper-articles.pdf, §1 (Paper 1, the Brazilian leniency game) and §4 ("Leniency", "Damages versus leniency"); Artigos/trabalho/2 - Leniency Programs and Cartel Prosecution.pdf (Motta and Polo); Tadelis (2013) §10.4 (pp. 201–204)
> Similar: Simulados/quiz-paper-02-motta-polo-leniency-prosecution-2026-11-30
