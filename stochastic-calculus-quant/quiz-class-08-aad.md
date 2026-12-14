---
quiz: "Class 08 — Algorithmic and Adjoint Differentiation (AAD): derivations"
tags:
  foundations: "Foundations: dual numbers and the AD assumptions"
  modes: "Tangent and adjoint modes, the tape and checkpointing"
  mc-aad: "AAD in Monte Carlo"
  ift: "Calibration and the implicit function theorem"
---

## foundations

Q: A scalar function $f$ is computed by a trace of $+,-,\times,/$ and unary functions $g$. The same trace is evaluated on dual numbers $a+b\varepsilon$ with $\varepsilon^2=0$, at the input $x+\varepsilon$. Which statement is correct?
- It returns $f(x)+f'(x)\varepsilon$ whenever $f$ itself is differentiable at $x$, whatever branches the trace happens to take near $x$
- It returns $f(x)+f'(x)\varepsilon+\tfrac12f''(x)\varepsilon^2$, so a single dual sweep also delivers the second derivative
- It returns $f(x)+f'(x)\varepsilon$ if each $g$ is differentiable at its argument, no divisor is $0$ and branches are fixed near $x$
- It returns $f(x)+f'(x)\varepsilon$ only if each $g$ is $C^\infty$ on a neighbourhood, as for a Taylor expansion with remainder
<!-- YW5zOjI= -->
> The proof is by induction over the trace: arithmetic on duals reproduces the sum, product and quotient rules, and $g(a+b\varepsilon)=g(a)+g'(a)b\varepsilon$ needs only differentiability at the point. Fixed control flow is essential: `if x==0: return 0 else: return x` is differentiable at $0$ as a function, but the trace taken there returns derivative $0$. Second derivatives need truncated Taylor arithmetic with $\varepsilon^3=0$.
> Ref: deck class-08, frames "Definition: dual numbers" and "Theorem: f(x+ε)=f(x)+f'(x)ε"; rules/08_aad.md, Key concepts; Henrard (HE) Appendix C.3

Q: AD theory assumes (A1) fixed control flow near the input $x$, (A2) each elementary operation continuously differentiable at its argument, and (A3) local partials evaluated in floating point like the operations themselves. Which pairing of assumption and what it buys is correct?
- (A1) buys exactness up to round-off; (A2) buys that $F$ coincides with one trace near $x$; (A3) buys the chain rule on the graph
- (A1) buys that $F$ coincides with one trace near $x$; (A2) buys the chain rule on the graph; (A3) buys exactness up to round-off
- (A1) buys the chain rule on the graph; (A2) buys exactness up to round-off; (A3) buys that $F$ coincides with one trace near $x$
- (A1) buys smoothness of $F$ everywhere; (A2) buys unbiased Monte Carlo Greeks; (A3) buys an $O(h^2)$ truncation error at most
<!-- YW5zOjE= -->
> Fixed branches make $F$ equal, near $x$, to the composite of one recorded trace; differentiable elementary operations make the chain rule apply to that composite; exact partials mean no truncation error and no step size, only round-off. (A1) fails at a kink or jump (a digital, $\max$ exactly at $0$): AD then returns the derivative of the branch taken, possibly $0$. Unbiased Monte Carlo Greeks need more: a Lipschitz payoff.
> Ref: deck class-08, frame "Assumptions used from here on, and what each one buys"; rules/08_aad.md, Key concepts; Savine, *Modern Computational Finance: AAD and Parallel Simulations*, Ch. 8–9 (manual and algorithmic adjoint differentiation)

## modes

Q: The program computes $v_1=e^{x_2}$, $v_2=x_1v_1$, $v_3=x_2^2$, $y=v_2+v_3$. Seeding $\bar y=1$ and sweeping backwards, what adjoints $\bar x_1,\bar x_2$ come out?
- $\bar x_1=e^{x_2}$, $\bar x_2=x_1e^{x_2}+2x_2$
- $\bar x_1=e^{x_2}$, $\bar x_2=x_1e^{x_2}$
- $\bar x_1=x_1e^{x_2}$, $\bar x_2=e^{x_2}+2x_2$
- $\bar x_1=e^{x_2}+2x_2$, $\bar x_2=x_1e^{x_2}+2x_2$
<!-- YW5zOjA= -->
> $\bar v_2=\bar v_3=1$; $\bar x_1=\bar v_2v_1=e^{x_2}$, $\bar v_1=\bar v_2x_1$; $x_2$ has two children, so $\bar x_2=\bar v_1e^{x_2}+\bar v_3\cdot2x_2=x_1e^{x_2}+2x_2$. Forgetting to sum over all children of $x_2$ drops the $2x_2$ path, the most common hand-sweep error.
> Ref: deck class-08, frame "Worked example 1: one adjoint sweep — answer and interpretation"; rules/08_aad.md, Key concepts (Computational graph, Adjoint mode); Henrard (HE) Appendix C.3

Q: A Monte Carlo payoff records $y=\max(x,0)$ on the tape, and $\bar y$ is the adjoint of $y$. Which adjoint update is correct, and what happens at $x=0$?
- $\bar x\mathrel{+}=\bar y\,\mathbb 1_{\{x>0\}}$; at $x=0$ the update is undefined, so such paths must be dropped to keep the estimator unbiased
- $\bar x\mathrel{+}=\bar y\,x\,\mathbb 1_{\{x>0\}}$; at $x=0$ any value in $[0,1]$ is valid, and the choice shifts the Monte Carlo mean
- $\bar x\mathrel{+}=\bar y\,\max(x,0)$; at $x=0$ the adjoint is $0$, and a density for $x$ makes this convention irrelevant
- $\bar x\mathrel{+}=\bar y\,\mathbb 1_{\{x>0\}}$; at $x=0$ any value in $[0,1]$ is valid, and a density for $x$ makes the choice irrelevant
<!-- YW5zOjM= -->
> The local partial of $\max(x,0)$ is $\mathbb 1_{\{x>0\}}$, so the adjoint accumulates $\bar y\mathbb 1_{\{x>0\}}$. At the kink any subgradient in $[0,1]$ is admissible; state the convention. When $x$ has a density, $\{x=0\}$ is a null event, so the estimator's law is unchanged. Multiplying by $x$ or by $\max(x,0)$ confuses the partial with the value. A digital coded as a branch is different: no edge to $x$, so $\bar x=0$ on every path.
> Ref: deck class-08, frame "Adjoints of max and of an indicator"; rules/08_aad.md, Key concepts; Glasserman (GL) Ch. 7, 7.2

Q: A path of $N$ steps is reversed with $c$ equally spaced checkpoints: only the checkpoint states are stored, and each segment is re-run and taped when the backward sweep reaches it. Which peak storage, optimal $c$ and extra work are correct?
- storage $\approx cN$ states, minimised at $c=1$; no extra work, since each step is still taped only once
- storage $\approx c+N/c$ states, minimised at $c\approx\sqrt N$, i.e. $2\sqrt N$; about one extra forward run
- storage $\approx c+N/c$ states, minimised at $c\approx N/2$; about $c$ extra forward runs, one per checkpoint
- storage $\approx N/c$ states, minimised at $c=N$, i.e. one state; about $\log_2N$ extra forward runs
<!-- YW5zOjE= -->
> The $c$ checkpoints occupy $c$ slots and at most one segment of $N/c$ steps is taped at a time; minimising $c+N/c$ gives $c=\sqrt N$ and storage $2\sqrt N$ (252 daily steps: 32 states instead of 252). Each step is executed twice in total, so the extra cost is one forward run. Binomial (Revolve) checkpointing does better when steps may be recomputed several times.
> Ref: deck class-08, frames "Checkpointing: trade recomputation for memory" and "Checkpointing: how much memory, how much extra work"; rules/08_aad.md, Key concepts; Savine, *Modern Computational Finance: AAD and Parallel Simulations*, Ch. 13 "Check-Pointing and Calibration"

## mc-aad

Q: A 50-asset basket option is priced by Monte Carlo, and you want all 50 deltas and all 50 vegas (100 inputs, one output). How many passes does each method need?
- one-sided FD $51$ pricings, tangent $50$ sweeps, adjoint $1$ reverse sweep
- one-sided FD $101$ pricings, tangent $1$ sweep, adjoint $100$ reverse sweeps
- one-sided FD $101$ pricings, tangent $100$ sweeps, adjoint $2$ reverse sweeps
- one-sided FD $101$ pricings, tangent $100$ sweeps, adjoint $1$ reverse sweep
<!-- YW5zOjM= -->
> FD needs a base run plus one bump per input; tangent mode needs one seed per input; adjoint mode gets the gradient of the single price with respect to all 100 inputs in one reverse sweep. Deltas and vegas are not separate outputs, so they do not need separate sweeps.
> Ref: deck class-08, frame "Which mode, when"; rules/08_aad.md, Key concepts (Cost result); Henrard (HE) Appendix C.3

Q: GBM under Euler with step $h$: $X_{k+1}=X_kf_k$, $f_k=1+rh+\sigma\sqrt hZ_k$, $k=0,\dots,N-1$, and a call payoff $P=e^{-rT}(X_N-K)^+$. The reverse sweep from $\bar P=1$ gives which vega $\bar\sigma$?
- $e^{-rT}\mathbb 1_{\{X_N>K\}}X_N\sum_k\sqrt hZ_k$
- $e^{-rT}\mathbb 1_{\{X_N>K\}}X_N\sum_k\sqrt hZ_kf_k$
- $e^{-rT}\mathbb 1_{\{X_N>K\}}X_N\sum_k\sqrt hZ_k/f_k$
- $e^{-rT}\mathbb 1_{\{X_N>K\}}\sum_kX_k\sqrt hZ_k$
<!-- YW5zOjI= -->
> $\bar X_N=e^{-rT}\mathbb 1$ and $\bar X_k=\bar X_{k+1}f_k$, so $\bar X_{k+1}=e^{-rT}\mathbb 1X_N/X_{k+1}$. Step $k$ adds $\bar X_{k+1}\,\partial X_{k+1}/\partial\sigma=\bar X_{k+1}X_k\sqrt hZ_k=e^{-rT}\mathbb 1X_N\sqrt hZ_k/f_k$. This is exactly the pathwise vega of the discretised model. Dropping $1/f_k$ is the exact-GBM shortcut, not the Euler adjoint; the last option forgets to propagate each step's effect to $X_N$.
> Ref: deck class-08, frames "Derivation: the adjoint of the Euler step" and "Example: GBM under Euler, closed forms (List L08, Question 5(a))"; rules/08_aad.md, Key concepts; Glasserman (GL) Ch. 7, 7.2

Q: A digital delta is computed by AAD on a call-spread smoothing of half-width $\varepsilon$ with $M$ paths; its bias is $\approx b\varepsilon^2$ and its variance $\approx c/(M\varepsilon)$. Which $\varepsilon^*$ minimises the mean squared error, and at which RMSE rate?
- $\varepsilon^*=\bigl(c/(2b^2M)\bigr)^{1/3}$, and RMSE $\propto M^{-1/3}$
- $\varepsilon^*=\bigl(c/(4b^2M)\bigr)^{1/5}$, and RMSE $\propto M^{-2/5}$
- $\varepsilon^*=\bigl(c/(4b^2M)\bigr)^{1/5}$, and RMSE $\propto M^{-1/2}$
- $\varepsilon^*\to0$ as fast as possible, and RMSE $\propto M^{-1/2}$
<!-- YW5zOjE= -->
> $\mathrm{MSE}=b^2\varepsilon^4+c/(M\varepsilon)$; setting the derivative to zero, $4b^2\varepsilon^3=c/(M\varepsilon^2)$, gives $\varepsilon^{*5}=c/(4b^2M)$ and $\mathrm{MSE}\propto M^{-4/5}$, so RMSE $\propto M^{-2/5}$: slower than the $M^{-1/2}$ of an unbiased smooth estimator, the price of the jump. Shrinking $\varepsilon$ to zero makes the variance explode.
> Ref: deck class-08, frames "Proposition: bias O(ε²) and variance O(1/ε) (List L08, Question 7)" and "The bias–variance trade-off: choosing ε"; rules/08_aad.md, Key concepts; Capriotti & Giles (2024), Sec. II.E

## ift

Q: Parameters $\theta^*(m)$ minimise $L=\tfrac12\|g(\theta)-m\|^2$ for model prices $g(\theta)$ and market quotes $m$; $J=\partial_\theta g$ has full column rank and the fit is exact, $g(\theta^*)=m$. With $R=\nabla_\theta L=J^\top(g-m)$, what does the implicit function theorem give for $d\theta^*/dm$?
- $-(J^\top J)^{-1}J^\top$
- $(J^\top J)^{-1}$
- $(J^\top J)^{-1}J^\top$
- $J^\top(J^\top J)^{-1}$
<!-- YW5zOjI= -->
> $\partial_\theta R=J^\top J+\sum_i(g_i-m_i)\nabla^2g_i=J^\top J$ at an exact fit, and $\partial_mR=-J^\top$, so $d\theta^*/dm=-(\partial_\theta R)^{-1}\partial_mR=(J^\top J)^{-1}J^\top$, the least-squares pseudo-inverse. The leading minus forgets that $\partial_mR$ is itself negative; $(J^\top J)^{-1}$ alone has the wrong shape ($\dim\theta\times\dim\theta$). With a residual, the second-order term stays in $\partial_\theta R$.
> Ref: deck class-08, frames "Calibration: setting and the implicit function theorem" and "Derivation, step 1: differentiate the calibration identity"; rules/08_aad.md, Key concepts; Andersen–Piterbarg, *Interest Rate Modeling*, Ch. 26 (26.2 Review of Calibration, 26.3 Vega Calculation Methods)

Q: Calibration risk of one price $V$ to $\dim m$ market quotes goes through $R(\theta^*,m)=0$. How many linear solves does the forward approach (via $d\theta^*/dm$) need, and how many the adjoint approach (via $\lambda$)?
- forward $\dim m$ solves with $\partial_\theta R$; adjoint $1$ solve with $(\partial_\theta R)^\top$
- forward $1$ solve with $\partial_\theta R$; adjoint $\dim m$ solves with $(\partial_\theta R)^\top$
- forward $\dim\theta$ solves with $\partial_mR$; adjoint $1$ solve with $(\partial_mR)^\top$
- forward $\dim m$ solves with $\partial_\theta R$; adjoint $\dim\theta$ solves with $(\partial_\theta R)^\top$
<!-- YW5zOjA= -->
> $d\theta^*/dm$ has one column per quote, each needing a solve with $\partial_\theta R$; the adjoint needs one transposed solve per output, here one, then every quote's risk follows from $\partial_mV-\lambda^\top\partial_mR$. This is how DV01s and vega buckets are obtained without re-calibrating.
> Ref: deck class-08, frame "Derivation, step 2: the risk to market quotes, and its adjoint form"; rules/08_aad.md, Key concepts (Calibration and the implicit function theorem); Henrard (HE) Appendix C.3
