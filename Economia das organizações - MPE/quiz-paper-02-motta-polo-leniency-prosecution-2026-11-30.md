---
quiz: "Paper 2 · Hard quiz — Motta and Polo (2003), Leniency programs and cartel prosecution"
tags:
  silence: "The revelation subgame and what sustains silence"
  collude: "The collusion decision and the critical discount factors"
  policy: "Optimal policy by budget and the design of the program"
  cade: "What the paper implies for the two-firm CADE race model"
---

## silence

Q: In Motta and Polo's revelation subgame an investigation is open and $n$ firms simultaneously reveal or stay silent. A revealer pays the reduced fine $R$; one report convicts everyone, a silent firm then pays the full fine $F$, and all compete forever with per-period profit $\pi_N$. If nobody reveals, the cartel is convicted with probability $p$ (pays $F$, then competes forever) and otherwise colludes forever with per-period profit $\pi_M>\pi_N$. The discount factor is $\delta$ and $pF>R$. When is "nobody reveals" a Nash equilibrium of the subgame?
- $\delta \ge 1-\frac{(1-p)(\pi_M-\pi_N)}{F-R}$: silence weighs the full fine saved by revealing against the rents kept after an acquittal
- $\delta \le 1-\frac{(1-p)(\pi_M-\pi_N)}{pF-R}$: silence needs impatient firms, who put little weight on being convicted in the future
- $\delta \ge 1-\frac{(1-p)(\pi_M-\pi_N)}{pF-R}$: silence needs patience, because only the future rents of an acquitted cartel pay for it
- $(1-p)(\pi_M-\pi_N) \ge pF-R$: silence needs a single period of collusive rent to cover the expected fine that revealing saves
<!-- YW5zOjI= -->
> Staying silent while the others do gives $p\left(\frac{\pi_N}{1-\delta}-F\right)+(1-p)\frac{\pi_M}{1-\delta}$; revealing gives $\frac{\pi_N}{1-\delta}-R$. Silence is a best reply iff $\frac{(1-p)(\pi_M-\pi_N)}{1-\delta}\ge pF-R$, that is $\delta\ge\tilde\delta(p,F,R)$. The only thing that pays for silence is the stream of collusive rents an acquitted cartel keeps.
> Using $F$ forgets that a silent firm is fined only when convicted, with probability $p$. The reversed inequality gets the role of patience backwards: impatient firms discount the rents and reveal. Dropping $1/(1-\delta)$ treats a perpetual rent as a one-period one. (If $pF<R$, silence is an equilibrium for every $\delta$.)
> Ref: Motta & Polo (2003; 1999 WP pagination), Lemma 1 and eq. (2), p. 7; proof, eq. (15), p. 25; Lecture 5 slides 66–71 (grim trigger); Tadelis (2013), §10.3 (pp. 198–200)

Q: After an investigation opens in Motta and Polo's model, firms simultaneously reveal (paying the reduced fine $R\le F$) or stay silent, and one firm's evidence convicts the whole cartel, so a silent firm then pays $F$. Why is "all firms reveal" a Nash equilibrium for every value of the parameters?
- Against revealing rivals the cartel is convicted anyway, so a firm's own silence only raises its own fine from $R$ to $F$
- Revealing strictly dominates silence for every firm, because the reduced fine $R$ always lies below the expected fine $pF$
- Revealing pays every firm more than silence does, so all-reveal is the Pareto-dominant profile of the revelation subgame
- Without a report the AA convicts only with probability $p<1$, so a firm that stays silent bears that conviction risk alone
<!-- YW5zOjA= -->
> If the others reveal, conviction is certain whatever a firm does; its choice only sets its own fine, $R$ if it reveals and $F$ if not. With $R\le F$ revealing is a best reply (weakly, when $R=F$), so all-reveal is always an equilibrium.
> Revealing is not dominant: when $pF<R$, or $\delta\ge\tilde\delta$, silence is the best reply to silence. The Pareto ranking goes the other way, silence is the Pareto-superior equilibrium. The probability $p$ is irrelevant once a rival reveals, since one report convicts everyone.
> Ref: Motta & Polo (2003; 1999 WP pagination), Lemma 1, p. 7; fn. 12, p. 4; proof, p. 25; Tadelis (2013), Def. 5.1 (p. 80)

Q: Motta and Polo state that each region of the AA's policy space $(\alpha,p)$ has a unique subgame-perfect outcome, although the post-investigation revelation game can have both an all-silent and an all-reveal Nash equilibrium. What delivers the uniqueness?
- Revealing is weakly dominated, so the all-reveal equilibrium disappears once weakly dominated strategies are eliminated from the game
- Firms decide once and for all at $t=1$ whether to collude, so the revelation game is reached at most once along the equilibrium path
- The AA commits to $(R,\alpha,p)$ before firms collude, and the announced reduced fine tells the firms which equilibrium to coordinate on
- Firms are assumed to play the Pareto-superior silent equilibrium whenever it exists; under all-reveal every probed cartel would break
<!-- YW5zOjM= -->
> Lemma 1 has all-reveal as an equilibrium for every parameter value; the silent equilibrium exists when $pF<R$ or $\delta\ge\tilde\delta$, and the authors select it because it Pareto dominates. If firms coordinated on revelation instead, leniency would break every investigated cartel whatever $p$, and the CNR region would vanish.
> Revealing is a best reply to revealing, so it is not weakly dominated, and silence is not dominated either. The once-and-for-all collusion decision (fn. 15) concerns when firms may deviate on prices, not which subgame equilibrium is played. Commitment fixes the parameters, not the selection. The group's model uses risk dominance instead, a choice it has to defend against this Pareto convention.
> Ref: Motta & Polo (2003; 1999 WP pagination), Lemma 1, p. 7; Prop. 2, p. 8; Prop. 3, pp. 10–11; proof, Case 2, p. 26; Lecture 2 slides 14–16 (Pareto optimality); Tadelis (2013), Def. 3.5 (p. 57)

## collude

Q: In Motta and Polo's supergame each firm earns $\pi_M$ per period colluding, $\pi_D>\pi_M$ in the period it deviates and $\pi_N<\pi_M$ forever after (grim trigger), with discount factor $\delta$. Each period an uninvestigated cartel is investigated with probability $\alpha$; then every firm reveals, pays the reduced fine $R$, and competition follows forever. For which $\delta$ does colluding (and revealing if investigated) beat deviating at the start?
- $\delta \ge \frac{\pi_D-\pi_M}{(1-\alpha)(\pi_D-\pi_N)+\alpha R}$, the reduced fine adding to what a firm gains from staying in the cartel
- $\delta \ge \frac{\pi_D-\pi_M}{(1-\alpha)(\pi_D-\pi_N)-\alpha R}$, the expected reduced fine cutting what a firm gains from staying in the cartel
- $\delta \ge \frac{\pi_D-\pi_M}{\pi_D-\pi_N-\alpha R}$, the investigation lowering the cartel's value only through the expected reduced fine
- $\delta \ge \frac{(1-\alpha)(\pi_D-\pi_M)}{\pi_D-\pi_N-\alpha R}$, the investigation shrinking the one-period gain that the deviating firm earns
<!-- YW5zOjE= -->
> The value of colluding is $V_{CR}=\frac{\pi_M+\delta\alpha\left(\frac{\pi_N}{1-\delta}-R\right)}{1-\delta(1-\alpha)}$ and deviating gives $\pi_D+\frac{\delta\pi_N}{1-\delta}$. Clearing denominators and dividing by $1-\delta$ gives $\delta[(1-\alpha)(\pi_D-\pi_N)-\alpha R]\ge\pi_D-\pi_M$, which is $\delta_{CR}(\alpha,R)$.
> The fine is a cost of staying in, so it enters with a minus sign. The factor $1-\alpha$ is there because each period the cartel is investigated, and broken up, with probability $\alpha$, which lowers the future value of staying in; it does not scale the deviator's one-period gain $\pi_D-\pi_M$. Note that $p$ is absent: with revelation it never matters.
> Ref: Motta & Polo (2003; 1999 WP pagination), eq. (4), p. 7; proof, eq. (16), p. 25; Lecture 5 slides 66–71 (grim trigger); Tadelis (2013), §10.4 (pp. 203–204)

Q: Motta and Polo's collude-and-reveal threshold is $\delta_{CR}(\alpha,R)=\frac{\pi_D-\pi_M}{(1-\alpha)(\pi_D-\pi_N)-\alpha R}$, where $\pi_N<\pi_M<\pi_D$ are Nash, collusive and deviation profits, $\alpha$ is the investigation probability and $R\le F$ the reduced fine. Which statement is correct?
- $\partial\delta_{CR}/\partial R>0$, so a smaller $R$ makes collusion easier; at $\alpha=0$ the threshold is $(\pi_D-\pi_M)/(\pi_D-\pi_N)$
- $\partial\delta_{CR}/\partial R<0$, so a smaller $R$ makes collusion harder; at $\alpha=0$ the threshold is $(\pi_D-\pi_M)/(\pi_D-\pi_N)$
- $\partial\delta_{CR}/\partial R>0$, so a smaller $R$ makes collusion easier; at $\alpha=0$ the threshold is $(\pi_M-\pi_N)/(\pi_D-\pi_N)$
- $\partial\delta_{CR}/\partial R=0$, since a revealer pays $R$ only once; at $\alpha=0$ the threshold is $(\pi_D-\pi_M)/(\pi_D-\pi_N)$
<!-- YW5zOjA= -->
> $R$ enters the denominator with a minus sign, so a lower $R$ raises the denominator and lowers $\delta_{CR}$: more discount factors support collusion. This is the paper's pro-collusive effect, "a generous Leniency Policy might stimulate ex-ante collusion". At $\alpha=0$ (or $p=0$ for $\delta_{NC}$) both thresholds collapse to the textbook grim-trigger value $(\pi_D-\pi_M)/(\pi_D-\pi_N)$.
> Paying $R$ once still lowers the value of colluding, so the derivative is not zero. The ratio $(\pi_M-\pi_N)/(\pi_D-\pi_N)$ is one minus the textbook threshold, the share of the deviation gain that is collusive rent, not the critical discount factor.
> Ref: Motta & Polo (2003; 1999 WP pagination), Prop. 2 and comments, p. 8; Fig. 2.a, p. 9; Lecture 5 slides 66–71 (grim trigger); Tadelis (2013), §10.4 (pp. 203–204)

Q: Suppose fine reductions are available only before an investigation opens: at the start of the second period firms simultaneously decide whether to self-report, and an investigation can follow only if nobody reports. Motta and Polo show that collude-and-reveal is then never an equilibrium outcome. Why?
- A firm that self-reports before any investigation still pays the full fine $F$, so a cartel planning to report gains nothing from the program
- Without an open investigation the AA's conviction probability $p$ is close to zero, so the reduced fine is too small to change anything
- Nothing changes between the decisions to collude and to report, so a cartel set to report earns $\pi_M$ once, then pays $R$: less than deviating
- Firms that self-report escape the grim-trigger punishment, so a deviation without a report always pays more than colluding and reporting
<!-- YW5zOjI= -->
> Colluding and then reporting gives $\pi_M+\delta\left(\frac{\pi_N}{1-\delta}-R\right)$; deviating gives $\pi_D+\frac{\delta\pi_N}{1-\delta}$. Since $\pi_D>\pi_M$ and $R\ge0$, deviating is always better. A firm that already knows it will report has no reason to collude first: no information arrives between the two decisions. Hence the paper's advice to extend leniency to firms that reveal after monitoring starts.
> Self-reporters do get $R$, and $p$ plays no role in the comparison. Reporting triggers competition, it does not shield anyone from punishment; Marvão and Spagnolo blame exactly this structure (a deviator stops being liable) for the missing deterrence of pre-investigation leniency.
> Ref: Motta & Polo (2003; 1999 WP pagination), §3.1, pp. 14–15, and fn. 19; Marvão & Spagnolo (2016, SITE WP 39), PDF pp. 5–6, 12

## policy

Q: In Motta and Polo a welfare-maximizing AA splits a budget $B=w_\alpha\alpha+w_p p$ between monitoring $\alpha$ and prosecution $p$ and sets the reduced fine $R\le F$. For budget lines flat enough that all three regimes appear, how does the optimal policy change as $B$ shrinks?
- Leniency with $R=0$ at large budgets, where the program is cheapest; full fines at intermediate budgets; no program at the smallest ones
- Full fines while $B$ deters collusion; then $R=0$ with $p$ held at the threshold $\tilde p$ and the rest on $\alpha$; then no program again
- $R$ falls continuously as $B$ falls, from $R=F$ at large budgets toward $R=0$, while $p$ is raised to one at every level of the budget
- Full fines while $B$ deters collusion; then an intermediate $R$ with $p=1$, so revealers pay part of $F$; then $R=0$ at the smallest budgets
<!-- YW5zOjE= -->
> Proposition 4: if the budget reaches $\alpha_{NC}(p)$, deter at a tangency with $R=F$, since any discount would shrink the no-collusion region. Below it, collude-and-reveal is induced with $R=0$, $p=\tilde p$ (the smallest prosecution that makes revealing credible) and the rest on $\alpha$, since welfare under CR depends only on $\alpha$. With still lower budgets too little is left for monitoring and the AA lets cartels run unrevealed (CNR): NC → CR → CNR.
> Leniency is harmful with a large budget, because it invites collude-and-reveal where full fines deter. Interior $R$ is never optimal: $R=0$ is a corner, which the authors concede comes from binary evidence and linear technology (fn. 22). Raising $p$ above $\tilde p$ wastes money that monitoring could use.
> Ref: Motta & Polo (2003; 1999 WP pagination), Prop. 4, pp. 12–13; proof, pp. 26–27; conclusions, p. 21; fn. 22, p. 15

Q: Motta and Polo compare three post-investigation rules: every revealer pays $R$; only the first revealer pays $R$ (each of $n$ revealers is first with probability $1/n$, the others pay $F$); or only a firm named in advance can get $R$. Let $\delta_{CR}$, $\delta^I_{CR}$ and $\delta^F_{CR}$ be the collude-and-reveal thresholds under these rules. Which statement is correct?
- $\delta_{CR}>\delta^I_{CR}>\delta^F_{CR}$: restricting the reduction makes revealing less attractive after an investigation, which helps cartels form
- $\delta^I_{CR}=\delta_{CR}$, since a firm that is first with probability $1/n$ still expects the reduced fine $R$ when every firm reveals
- $\delta^F_{CR}<\delta_{CR}$: the named firm's sure reduction lets it collude more easily, which lowers the threshold of the whole cartel
- $\delta^F_{CR}>\delta^I_{CR}>\delta_{CR}$: restricting the reduction deters collusion, while a firm cheating on silent partners still gets $R$
<!-- YW5zOjM= -->
> Under the first-comer rule the expected fine when all reveal is $\frac{R+(n-1)F}{n}>R$, which replaces $R$ in $\delta_{CR}$ and raises it. Under the named-firm rule the binding firms are the excluded ones, whose fine is $F$, so the threshold rises further. Yet a lone firm breaking ranks still gets $R$ for sure, so the revelation condition $\delta<\tilde\delta$ is unchanged: the rules cut the pro-collusive effect without weakening revelation.
> The reversed ranking confuses ex-post revelation with ex-ante collusion. The expected fine under the first-comer rule is an average of $R$ and $F$, not $R$. The named firm's own constraint is slack; what matters is that its partners "find it less appealing to engage in a cartel which includes a likely cheater".
> Ref: Motta & Polo (2003; 1999 WP pagination), §3.2, eqs. (11)–(12), pp. 16–17; §3.3, eqs. (13)–(14), p. 17

## cade

Q: A student model of Brazil's rules has two firms; if both report, a fair coin picks the first, who gets full immunity, and the second signs a settlement with discount $s\in(0,1)$ on the fine $F$. In Motta and Polo's first-comer rule with $n$ firms the first gets $R$ and the others pay $F$; let $\delta_{CR}$ be their collude-and-reveal threshold when every revealer gets $R$, and $\delta^F_{CR}$ when only a firm named in advance can. What are the both-report expected fines, and what does the difference do to the first-comer threshold?
- $(R+(n-1)F)/n$ in Motta–Polo and $(1-s)F/2$ in the student model; the lower expected fine moves the threshold down toward $\delta_{CR}$
- $(R+(n-1)F)/n$ in Motta–Polo and $(1-s)F/2$ in the student model; the lower expected fine moves the threshold up toward $\delta^F_{CR}$
- $(R+F)/n$ in Motta–Polo and $sF/2$ in the student model; the lower expected fine moves the threshold back down toward $\delta_{CR}$
- $(R+(n-1)F)/n$ in Motta–Polo and $(1+s)F/2$ in the student model; the higher expected fine moves the threshold up toward $\delta^F_{CR}$
<!-- YW5zOjA= -->
> The student coin flip is Motta and Polo's first-comer rule with $n=2$: $(R+F)/2$, which is $F/2$ with full immunity ($R=0$). In Motta and Polo the second pays the full $F$; the settlement lowers that to $(1-s)F$, so the average is $\frac12\cdot0+\frac12(1-s)F=(1-s)F/2<F/2$. A lower expected fine in the denominator $(1-\alpha)(\pi_D-\pi_N)-\alpha\cdot(\text{expected fine})$ lowers the threshold: the discount gives back part of the pro-collusive effect that the first-comer rule removed.
> $sF$ is the amount forgiven, not the amount paid. A discount cannot raise the fine. A lower expected fine always makes collusion easier, never harder. Inside Motta and Polo the second report has no informational value (one report convicts all), so the discount has no evidentiary rationale there.
> Ref: Motta & Polo (2003; 1999 WP pagination), eqs. (11)–(12), p. 16; p. 17; fn. 12, p. 4

Q: Motta and Polo's silence condition after an investigation is $\frac{(1-p)(\pi_M-\pi_N)}{1-\delta}\ge pF-R$, with $p$ the conviction probability without reports, $F$ the fine, $R$ the reduced fine, $\pi_M>\pi_N$ collusive and competitive profits and $\delta$ the discount factor. A student group studies a one-shot reporting race between two firms that already run a cartel, with nothing after the race. Which statement is correct?
- With no future the left side vanishes, so silence survives only if $pF\ge R$; the race then covers both forming the cartel and its breakdown
- With no future the condition is unchanged, as a one-shot race sets $p=1$; the race captures the formation of cartels through the fine $pF$
- With no future the left side vanishes, so silence survives only if $pF\le R$; the race speaks to how a cartel breaks up, not to deterrence
- With no future silence survives whenever $\pi_M>\pi_N$, whatever $p$, $F$ and $R$; a one-shot race loses nothing that the supergame provides
<!-- YW5zOjI= -->
> The left side is the stream of rents an acquitted cartel keeps; without a continuation it disappears and silence is a best reply only if $pF\le R$. Revealing becomes (weakly) dominant whenever $pF>R$, the prisoner's-dilemma corner of Lemma 1. A one-shot race therefore describes how a cartel that exists breaks up, not whether cartels form, which needs the collusion constraints $\delta_{NC}$ and $\delta_{CR}$.
> Silence only if $pF\ge R$ reverses the inequality: a high expected fine favours revealing. Nothing fixes $p=1$ in a one-shot race. Profitable collusion sustains silence only through future rents, which is exactly what the one-shot race removes.
> Ref: Motta & Polo (2003; 1999 WP pagination), Lemma 1 and eq. (2), p. 7; Prop. 2, p. 8; Lecture 5 slides 66–71 (grim trigger); Tadelis (2013), §10.1, Proposition 10.1 (pp. 190–192)
