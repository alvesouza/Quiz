---
quiz: "Paper 4 · Hard quiz — Leslie (2006), amnesty, distrust and cartel stability"
tags:
  games: "Leslie's matrices: prisoner's dilemma versus coordination"
  distrust: "Distrust, beliefs and the race to confess"
  policy: "Costs of confessing and Leslie's policy proposals"
---

## games

Q: Leslie's "Prisoner's Dilemma Matrix Without Leverage" counts prison years (lower is better): both silent gives (0, 0), confessing alone gives 0 to the confessor and 3 to the partner, both confessing gives (2, 2). What does this matrix imply, by his account?
- Confession is strictly dominant: it never gives more prison than silence and gives strictly less whenever the partner confesses
- No strategy is strictly dominant: against a silent partner both choices give 0 years, so confession is at most weakly dominant
- Silence is weakly dominant: it ties with confession against a silent partner and avoids the 2 years of mutual confession
- The matrix is still a prisoner's dilemma, since mutual confession at (2, 2) is Pareto dominated by mutual silence at (0, 0)
<!-- YW5zOjE= -->
> Without a provable minor crime, silence against a silent partner costs nothing, so confession ties with silence in that column and wins only in the other (2 < 3). Leslie says "there is no strictly dominant strategy" and, in fn. 16, that confession "would appear to be a weakly dominant strategy".
> Never worse and sometimes strictly better is the definition of weak dominance, not strict. Silence loses against a confessing partner (3 > 2 years), so it dominates nothing. Pareto inefficiency of the equilibrium does not make a prisoner's dilemma: that needs a strictly dominant strategy, which this matrix lacks.
> Ref: Leslie (2006), pp. 457–458 (Table 2, fn. 16); Lecture 1 slide 24; Tadelis (2013), Defs. 4.1–4.2 (pp. 60–61)

Q: In Leslie's "Rank Preferences If Prosecutors Have No Leverage", once lost cartel profits and private damages count, each firm ranks mutual silence first, confessing alone second, mutual confession third and silence while the partner confesses fourth. With $R$, $T$, $P$, $S$ the payoffs of mutual silence, confessing alone, mutual confession and being the sucker, which classification is correct?
- A prisoner's dilemma with $T > R > P > S$: confessing alone is the temptation, so confession is dominant once trust breaks down
- A game of chicken with $T > R > S > P$: each firm wants to confess only if the other stays silent, so the equilibria are asymmetric
- A harmony game with $R > T > S > P$: silence is dominant, so mutual silence is the unique equilibrium and leniency cannot bite
- A stag hunt with $R > T > P > S$: each firm's best reply copies the partner's, so mutual silence and mutual confession are equilibria
<!-- YW5zOjM= -->
> Ranks 1 to 4 give $R > T > P > S$. Against a silent partner, silence wins ($R > T$); against a confessor, confession wins ($P > S$). Leslie: "each firm is best off mimicking its partner's response ... This is a coordination game", with "two potential equilibria". He never uses the term stag hunt; the label is ours.
> The prisoner's dilemma ordering $T > R > P > S$ is the one he cites in fn. 35, and Table 3 departs from it exactly at $R > T$. Chicken would need $S > P$, which contradicts the sucker being ranked last. Harmony would also need $S > P$.
> Ref: Leslie (2006), pp. 460–461 (Table 3), p. 462 (fn. 35); Lecture 2 slide 18; Tadelis (2013), Stag Hunt (p. 85)

P: Give Leslie's no-leverage game cardinal payoffs with $R > T > P > S$, where $R$ is a firm's payoff when both stay silent, $T$ when it confesses alone, $P$ when both confess and $S$ when it stays silent while the partner confesses. Let $q$ be the probability a firm assigns to its partner confessing.

Q: Which statement about the Nash equilibria of this game is correct?
- Besides the two pure equilibria there is a mixed one in which each firm confesses with probability $q^*=\frac{R-T}{(R-T)+(P-S)}$, which is also the belief threshold for confessing
- Besides the two pure equilibria there is a mixed one in which each firm confesses with probability $q^*=\frac{P-S}{(R-T)+(P-S)}$, which is also the belief threshold for confessing
- There are only the two pure equilibria Leslie counts, since a game in which one pure equilibrium Pareto dominates the other has no mixed equilibrium (the indifference condition fails)
- Besides the two pure equilibria there is a mixed one, in which each firm confesses with probability $q^*=\frac{R-P}{(R-P)+(T-S)}$, the gain from silence over the gain from confessing
<!-- YW5zOjA= -->
> Confessing pays $qP+(1-q)T$ and silence $qS+(1-q)R$. They are equal when $q(P-S)=(1-q)(R-T)$, so $q^*=(R-T)/[(R-T)+(P-S)]$. Mixing with that probability makes the partner indifferent, which gives the third equilibrium; the same number is the belief above which confessing is the best reply.
> The second option swaps numerator and denominator weights, which gives the probability of silence, not of confession. Pareto ranking of the pure equilibria does not remove the mixed one: the stag hunt has three equilibria. The last ratio compares payoffs across the wrong cells. Leslie counts "two potential equilibria"; the mixed equilibrium and the threshold are our reading, not his.
> Ref: Leslie (2006), p. 461, p. 471; Lecture 2 slides 44–45 (principle of indifference); Tadelis (2013), Ch. 6

Q: By Harsanyi–Selten risk dominance, when is mutual confession the risk-dominant equilibrium of this game?
- When $R - T > P - S$, since silence then carries the larger loss from a unilateral deviation and confession is the safer choice
- When $T > R$, since only then does confessing alone beat the continuing cartel and confession becomes the safer choice
- When $R - T < P - S$, which is the same as the belief threshold $q^*$ for confessing falling below one half
- When $P > R$, since risk dominance selects the equilibrium with the higher payoff once both are strict
<!-- YW5zOjI= -->
> In a symmetric 2×2 game, the equilibrium with the larger deviation loss is risk dominant. Leaving mutual confession costs $P-S$; leaving mutual silence costs $R-T$. Confession is risk dominant iff $P-S > R-T$, which is $q^* < 1/2$.
> The first option inverts the inequality. With $T > R$ the game is no longer a stag hunt but a prisoner's dilemma, where confession is dominant and selection is moot. Choosing the higher-payoff equilibrium is payoff dominance, and $P > R$ contradicts the ordering. Leslie never names risk dominance; the criterion is ours.
> Ref: Leslie (2006), pp. 460–461, 471; Harsanyi and Selten (1988); Lecture 2 slide 18; Tadelis (2013), Stag Hunt (p. 85)

## distrust

Q: Leslie writes that "Distrust does not change the payoffs and therefore cannot create a true prisoner's dilemma." What, in his argument, does distrust change, and why does it still destabilize cartels?
- It lowers the payoff of mutual silence, because wary partners spend on monitoring, which turns the coordination game into a prisoner's dilemma
- It raises the perceived probability that the partner confesses, and once that belief is high enough the best reply is to confess fast
- It removes the mutual-confession equilibrium, so the cartel must choose between silence and a race that no firm is able to win
- It makes prosecutors' threats credible, so the expected fine rises and confession becomes a strictly dominant strategy for every firm
<!-- YW5zOjE= -->
> Payoffs stay put; beliefs move. "Distrust can change the perceived likelihood of the various outcomes in a manner that makes confession rational", and "the race only starts once there is sufficient distrust". Distrust also blocks the coordination on silence that the game would otherwise support.
> A cost of monitoring would be a payoff change, which the quoted sentence rules out. Mutual confession stays an equilibrium; distrust selects it rather than removing it. A dominant strategy would need a payoff change ($T > R$), which is exactly what he says distrust cannot deliver.
> Ref: Leslie (2006), pp. 470–471, 473; Lecture 2 slide 18

Q: A footnote in Leslie defines $E(C)$ and $E(NC)$ as expected prison time from confessing and from not confessing, given the probability $q$ that the partner confesses, and says prosecutors want $E(C) > E(NC)$. Let $a$ be my prison time if you confess and I do not, $b$ if neither confesses, $c$ if both confess and $d$ if I confess alone. Which statement is correct?
- Prison is a cost, so confessing is preferred iff $q(a-c) > (1-q)(d-b)$, i.e. $E(C) < E(NC)$; raising $a$ lowers the belief needed to confess
- The footnote holds as written: confessing is preferred iff $E(C) > E(NC)$, i.e. $q(c-a) > (1-q)(b-d)$; raising $a$ lowers the belief needed
- Prison is a cost, so confessing is preferred iff $q(a-c) > (1-q)(d-b)$, i.e. $E(C) < E(NC)$; raising $a$ raises the belief needed to confess
- Prison is a cost, so confessing is preferred iff $q(c-a) > (1-q)(b-d)$, i.e. $E(C) < E(NC)$; raising $a$ lowers the belief needed to confess
<!-- YW5zOjA= -->
> $E(NC)=qa+(1-q)b$ and $E(C)=qc+(1-q)d$. Less prison is better, so confess iff $E(C)<E(NC)$, i.e. $q(a-c)>(1-q)(d-b)$. The threshold $q^*=(d-b)/[(d-b)+(a-c)]$ falls as the sucker's sentence $a$ rises, which is Leslie's "cost of betrayal" channel.
> The footnote's $E(C)>E(NC)$ treats a cost as a gain: a sign error. The third option gets the inequality right but the comparative static backwards. In the last option $q(c-a)>(1-q)(b-d)$ is the reverse of $E(C)<E(NC)$. The footnote also uses prison time alone, against his own two-currency argument on p. 458.
> Ref: Leslie (2006), p. 487 (fn. 136), p. 458, p. 475; Lecture 2 slides 44–45

Q: A two-firm model of CADE's leniency race has payoffs $S$ (both silent), $F$ (reporting first), $T$ (reporting second, with a settlement discount) and $B=(F+T)/2$ when both report at once, with $F > T$; a firm that stays silent while the other reports settles and gets $T$. Its confidence index $\sigma^*$ is the belief that the rival reports at which a firm is indifferent. When $S > F$, how does the game relate to Leslie's ranks mutual silence > confessing alone > mutual confession > sucker?
- It is a prisoner's dilemma, because $B < S$ makes mutual reporting Pareto dominated, so Leslie's threshold logic does not apply to it
- It has Leslie's ordering only if $B > S$; otherwise reporting is dominant and the confidence index $\sigma^*$ is left undefined
- It has Leslie's ordering, read as $S > B > F > T$, so the confidence index becomes $\sigma^*=\frac{S-B}{(S-B)+(F-T)}$
- It has Leslie's ordering $S > F > B > T$, and his threshold becomes $\sigma^*=\frac{S-F}{(S-F)+(F-T)/2}$
<!-- YW5zOjM= -->
> Map mutual silence to $S$, confessing alone to $F$, mutual confession to $B$ and the sucker to $T$. $F > T$ puts their average $B$ strictly between them, so $S > F$ gives $S > F > B > T$: a stag hunt. Leslie's threshold $(R-T)/[(R-T)+(P-S)]$ becomes $(S-F)/[(S-F)+(B-T)]$, and $B-T=(F-T)/2$.
> With $S > F$ reporting is not dominant, so it is not a prisoner's dilemma whatever the sign of $B-S$; the dilemma region needs $F \ge S$ as well as $B < S$. $B > F$ is impossible when $B$ averages $F$ and $T < F$. The model's contribution against Leslie is the cardinal payoffs and an explicit threshold.
> Ref: Leslie (2006), pp. 460–461, 471; Lecture 2 slides 18, 44–45; Tadelis (2013), Stag Hunt (p. 85)

## policy

Q: Leslie argues that a prison-only matrix misses "several significant disincentives" to confess. Which list matches his?
- Lost cartel profits, private damages, securities-law liability, foreign proceedings, and criminal exposure of the executives
- Lost cartel profits, treble damages left intact by the 2004 Act, foreign proceedings, reputation, and debarment from contracts
- Lost profits and exclusion from future cartels, single damages after detrebling, securities law, foreign cases, disruption, reputation
- Lost cartel profits, private damages, foreign proceedings and reputation, leaving out disruption and exclusion from future cartels
<!-- YW5zOjI= -->
> His list: lost profits plus exclusion from future cartels ("will not be trusted to participate in future cartels"); private damages, which survive as single damages after the 2004 Act detrebled the first confessor; securities-law liability; foreign competition proceedings; disruption of being prosecuted; and reputational harm.
> Criminal exposure is not a cost of confessing: for the first confessor, confession removes it. The 2004 Act ended trebling for the amnesty-qualifying confessor, it did not leave it intact, and debarment appears later as a sanction on non-confessors. Disruption and exclusion from future cartels are on his list.
> Ref: Leslie (2006), pp. 458–460, 474–475, 477

Q: Leslie proposes making cartel ringleaders eligible for amnesty. What is his strategic argument, and how does he answer the deterrence objection?
- An ineligible ringleader can be trusted, so in a two-firm cartel the follower feels no pressure to race; higher ringleader penalties offset the lower expected cost
- An eligible ringleader is likelier to confess first, which raises detection; the deterrence loss is accepted because ringleaders seldom form new cartels later
- Ringleaders hold the best evidence, so admitting them maximizes convictions; he proposes paying them a cash reward to offset their loss of cartel profits
- An ineligible ringleader has a strictly dominant strategy to confess anyway, so the exclusion is redundant and can be dropped at no cost to deterrence
<!-- YW5zOjA= -->
> "Her ineligibility makes her more trustworthy": in a two-firm cartel "the follower knows that it cannot be sold out", so there is "no pressure to race". To offset the lower expected cost of cartelization he proposes higher penalties for ringleaders, "as the Sentencing Guidelines currently do", which also gives them a stronger reason to defect first.
> He does not argue that ringleaders seldom re-offend, and he proposes no rewards to informants. An ineligible ringleader cannot gain from confessing, which is exactly why it is trusted, so exclusion is not redundant.
> Ref: Leslie (2006), pp. 478–481

Q: Which proposal or claim does Leslie's article actually make?
- Leniency applicants should receive a share of the fines collected, following Spratling's case for rewarding informants who report cartels
- Amnesty should end once prosecutors hold evidence likely to yield a conviction, so that the government pays only for confessions it needs
- Once firms race to the courthouse, the cartel game becomes a prisoner's dilemma in which confession is strictly dominant from the start
- The first confessor should get amnesty if it confesses before an indictment or public announcement, even if prosecutors hold the evidence
<!-- YW5zOjM= -->
> Proposal B: "the first confessor gets amnesty so long as it confesses before an indictment or before the government otherwise publicly announces its investigation", for certainty, less prosecutorial discretion, easier prosecution, and because fear of an investigation destabilizes only if amnesty is still available.
> He cites Spratling's title on rewarding informants but proposes no bounty. The "sustainable conviction" cut-off is the current rule he wants removed; paying for unneeded confessions is "the price for creating a prisoner's dilemma". "Race to the courthouse" is not his phrase (he writes "race to confess"), and distrust "cannot create a true prisoner's dilemma".
> Ref: Leslie (2006), fn. 3, pp. 470–471, 481–485
