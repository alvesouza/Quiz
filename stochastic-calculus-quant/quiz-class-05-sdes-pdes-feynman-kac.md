---
quiz: "Class 05 — SDEs, PDEs and Feynman–Kac: derivations"
tags:
  foundations: "Foundations: the generator and the existence hypotheses"
  sde: "SDE solutions"
  fk: "Kolmogorov equations and Feynman–Kac"
  numerics: "Discretisation, finite differences and the American put"
---

## foundations

Q: Let $X$ solve the time-homogeneous SDE $dX=\beta(X)\,dt+\gamma(X)\,dW$ with Lipschitz, linear-growth coefficients, and let $f\in C^2_c$. Which generator and Dynkin formula are correct?
- $\mathcal Af=\beta f'+\tfrac12\gamma f''$, linear in the volatility, and $\mathbb E^xf(X_t)=f(x)+\mathbb E^x\int_0^t\mathcal Af(X_s)\,ds$ for all $t\ge0$ because $\int\gamma f'\,dW$ has mean zero
- $\mathcal Af=\beta f'+\tfrac12\gamma^2f''$, and $\mathbb E^xf(X_t)=f(x)+t\,\mathcal Af(x)$ exactly for all $t\ge0$ because $\int\gamma f'\,dW$ has mean zero
- $\mathcal Af=\beta f'+\tfrac12\gamma^2f''$, and $\mathbb E^xf(X_t)=f(x)+\mathbb E^x\int_0^t\mathcal Af(X_s)\,ds$ for all $t\ge0$ as $\int\gamma f'\,dW$ has mean zero
- $\mathcal Af=\beta f'+\gamma^2f''$, with no factor one half, and $\mathbb E^xf(X_t)=f(x)+\mathbb E^x\int_0^t\mathcal Af(X_s)\,ds$ for all $t\ge0$ because $\int\gamma f'\,dW$ has mean zero
<!-- YW5zOjI= -->
> Itô gives $f(X_t)=f(x)+\int_0^t\mathcal Af(X_s)\,ds+\int_0^t\gamma f'(X_s)\,dW_s$ with $\mathcal Af=\beta f'+\tfrac12\gamma^2f''$; compact support makes $\gamma f'$ bounded, so the Itô integral is a true martingale and drops out in expectation. The generator is evaluated along the path, so $f(x)+t\mathcal Af(x)$ holds only to first order in $t$ (that is the limit $\mathcal Af=\lim_{t\downarrow0}[\mathbb E^xf(X_t)-f(x)]/t$). The factor is $\tfrac12\gamma^2$, the $dX\,dX$ term.
> Ref: deck class-05, frames "Definition: the generator" and "Generator and Dynkin's formula"; rules/05_sdes-pdes-feynman-kac.md, Key concepts; Øksendal (ØK) Ch. 7

Q: The existence–uniqueness theorem for $dX=\beta(X)\,dt+\gamma(X)\,dW$ assumes Lipschitz and linear-growth coefficients. Take $\gamma=0$ and the ODEs $\dot X=X^2$, $X_0=1$, and $\dot X=3X^{2/3}$, $X_0=0$. Which hypothesis fails in each, and what goes wrong?
- $x^2$ breaks linear growth: $1/(1-t)$ explodes at $t=1$; $3x^{2/3}$ is not Lipschitz at $0$: $(t-a)^3\mathbb 1_{\{t>a\}}$ solves it for all $a>0$
- $x^2$ is only locally Lipschitz, so $X_t=1/(a-t)$ solves it for every real $a\ge1$; $3x^{2/3}$ breaks linear growth and $X_t=t^3$ explodes as $t\to\infty$
- $x^2$ breaks linear growth, so $X_t=(a-t)^{-1}$ solves it for every real $a>1$; $3x^{2/3}$ is not Lipschitz at $0$ and $X_t=t^3$ explodes at a finite time
- both drifts are locally Lipschitz, so each ODE has a unique global solution; only a diffusion term $\gamma\ne0$ could break existence or uniqueness
<!-- YW5zOjA= -->
> Linear growth rules out explosion: $\dot X=X^2$ has the unique solution $1/(1-t)$ on $[0,1)$ and no global one. Lipschitz continuity gives uniqueness through Gronwall: $3x^{2/3}$ has infinite slope at $0$, and the zero solution can leave $0$ at any time $a$. Local Lipschitz is not enough for global existence, and the counterexamples need no noise at all.
> Ref: deck class-05, frames "Theorem: existence and uniqueness (Øksendal Thm 5.2.1)" and "Why both hypotheses: Øksendal's two ODE examples"; rules/05_sdes-pdes-feynman-kac.md, Key concepts; Øksendal (ØK) Ch. 5, 5.2

## sde

Q: An Ornstein–Uhlenbeck process solves $dX_t=\kappa(\theta-X_t)\,dt+\sigma\,dW_t$ with $\kappa>0$, long-run level $\theta$ and volatility $\sigma$. What is the law of $X_t$ given $X_0$?
- $N\bigl(\theta+(X_0-\theta)e^{-\kappa t},\ \tfrac{\sigma^2}{\kappa}(1-e^{-\kappa t})\bigr)$
- $N\bigl(\theta+(X_0-\theta)e^{-\kappa t},\ \tfrac{\sigma^2}{2\kappa}(1-e^{-2\kappa t})\bigr)$
- $N\bigl(X_0e^{-\kappa t},\ \tfrac{\sigma^2}{2\kappa}(1-e^{-2\kappa t})\bigr)$
- $N\bigl(\theta+(X_0-\theta)e^{-\kappa t},\ \sigma^2t\bigr)$
<!-- YW5zOjE= -->
> From $X_t=\theta+(X_0-\theta)e^{-\kappa t}+\sigma\int_0^te^{-\kappa(t-u)}dW_u$, the isometry gives variance $\sigma^2\int_0^te^{-2\kappa(t-u)}du=\tfrac{\sigma^2}{2\kappa}(1-e^{-2\kappa t})$. The $e^{-\kappa t}$ variant integrates the kernel instead of its square; $X_0e^{-\kappa t}$ is the mean only when $\theta=0$.
> Ref: deck class-05, frame "OU / Vasicek: integrating factor"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (Closed forms); Shreve II (S-II) 6.2

## fk

Q: Under Vasicek, $dr_t=\kappa(\theta-r_t)\,dt+\sigma\,dW_t$, and the zero-coupon bond is $P(t,r)=\mathbb E^{t,r}\bigl[e^{-\int_t^Tr_u\,du}\bigr]$. Which PDE and terminal condition does Feynman–Kac give?
- $P_t+\kappa(\theta-r)P_r+\tfrac12\sigma^2P_{rr}-rP=0$, $P(T,r)=1$
- $P_t+\kappa(\theta-r)P_r+\tfrac12\sigma^2P_{rr}=0$, $P(T,r)=1$
- $P_t+\kappa(\theta-r)P_r+\tfrac12\sigma^2r^2P_{rr}-rP=0$, $P(T,r)=1$
- $P_t+\kappa(\theta-r)P_r+\sigma^2P_{rr}-rP=0$, $P(T,r)=1$
<!-- YW5zOjA= -->
> The generator of the Vasicek SDE is $\kappa(\theta-r)\partial_r+\tfrac12\sigma^2\partial_{rr}$, and the state-dependent discount adds $-rP$; the payoff is $h\equiv1$. Omitting $-rP$ prices the undiscounted payoff; $\sigma^2r^2$ is the GBM-style diffusion, not Vasicek's constant one.
> Ref: deck class-05, frame "Vasicek bond via Feynman–Kac, step 1: PDE and affine ansatz"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (Feynman–Kac); Shreve II (S-II) 6.4

Q: Under the risk-neutral measure an index follows $dS=(r-q)S\,dt+\sigma S\,dW$ with rate $r$, yield $q$ and volatility $\sigma$, and $V(t,S)=\mathbb E^{t,S}[e^{-r(T-t)}h(S_T)]$. Which PDE does Feynman–Kac give for $V$?
- $V_t+(r-q)SV_S+\tfrac12\sigma^2S^2V_{SS}-(r-q)V=0$
- $V_t+rSV_S+\tfrac12\sigma^2S^2V_{SS}-(r-q)V=0$
- $V_t+(r-q)SV_S+\tfrac12\sigma^2S^2V_{SS}-rV=0$
- $V_t+(r-q)SV_S+\tfrac12\sigma^2SV_{SS}-rV=0$
<!-- YW5zOjI= -->
> Feynman–Kac uses the SDE's drift $\beta=(r-q)x$ and diffusion $\gamma=\sigma x$ in the generator, and the discount rate $r$ in the $-rV$ term; the yield enters only the drift. Discounting at $r-q$ mixes the asset's carry with the cash rate; $\tfrac12\sigma^2S$ forgets that $\gamma^2=\sigma^2S^2$.
> Ref: deck class-05, frame "BSM PDE as a special case (S-II Example 6.4.4)"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (Feynman–Kac); Shreve II (S-II) 6.4

Q: Let $X$ solve $dX=\beta(t,X)\,dt+\gamma(t,X)\,dW$, $r(t,x)$ be a discount rate and $f(t,x)=\mathbb E^{t,x}\bigl[e^{-\int_t^Tr\,du}h(X_T)\bigr]$. The proof of Feynman–Kac sets the $dt$ coefficient of $d\bigl(e^{-\int_0^tr_u\,du}f(t,X_t)\bigr)$ to zero. What is that coefficient?
- $e^{-\int_0^tr_u\,du}\bigl(f_t+\beta f_x+\tfrac12\gamma^2f_{xx}\bigr)$
- $e^{-\int_0^tr_u\,du}\bigl(f_t+\beta f_x+\tfrac12\gamma^2f_{xx}+rf\bigr)$
- $e^{-\int_0^tr_u\,du}\bigl(f_t+\beta f_x+\tfrac12\gamma f_{xx}-rf\bigr)$
- $e^{-\int_0^tr_u\,du}\bigl(f_t+\beta f_x+\tfrac12\gamma^2f_{xx}-rf\bigr)$
<!-- YW5zOjM= -->
> The product rule gives $-r\,e^{-\int r}f\,dt$ from the discount factor plus $e^{-\int r}df$, and Itô on $f$ contributes $f_t+\beta f_x+\tfrac12\gamma^2f_{xx}$; the process is a martingale, so the sum must vanish. The $+rf$ option differentiates $e^{-\int r}$ with the wrong sign.
> Ref: deck class-05, frame "Theorem: discounted Feynman–Kac (S-II Theorem 6.4.3)"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (Feynman–Kac, proof idea); Shreve II (S-II) 6.4

Q: Let $X$ solve $dX_u=\beta(u,X_u)\,du+\gamma(u,X_u)\,dW_u$ with transition density $p(t,T,x,y)$ from $(t,x)$ to $(T,y)$. Which equation does $p$ satisfy in the forward variables $(T,y)$, with $(t,x)$ fixed?
- $\partial_Tp=\beta(T,y)\,\partial_yp+\tfrac12\gamma^2(T,y)\,\partial_{yy}p$
- $\partial_Tp=\partial_y\bigl(\beta(T,y)\,p\bigr)+\tfrac12\partial_{yy}\bigl(\gamma^2(T,y)\,p\bigr)$
- $\partial_Tp=-\partial_y\bigl(\beta(T,y)\,p\bigr)+\tfrac12\partial_{yy}\bigl(\gamma^2(T,y)\,p\bigr)$
- $\partial_Tp=-\partial_y\bigl(\beta(T,y)\,p\bigr)+\tfrac12\gamma^2(T,y)\,\partial_{yy}p$
<!-- YW5zOjI= -->
> Apply Itô to a test function $h$, take $\mathbb E^{t,x}$ and integrate by parts in $y$: each derivative moves from $h$ onto $p$ with a factor $-1$, so the forward operator is the adjoint $\mathcal A^*p=-\partial_y(\beta p)+\tfrac12\partial_{yy}(\gamma^2p)$. The first option is the backward operator written in the wrong variables; the second has the drift sign wrong; the last keeps $\gamma^2$ outside the derivative, which is right only for constant $\gamma$.
> Ref: deck class-05, frames "Kolmogorov forward equation: statement and Itô step (S-II Ex. 6.9)" and "Kolmogorov forward equation: integration by parts"; rules/05_sdes-pdes-feynman-kac.md, Key concepts; Shreve II (S-II) Ch. 6, Exercise 6.9

## numerics

Q: For GBM, $dX=\mu X\,dt+\sigma X\,dW$, the Milstein scheme adds $\tfrac12\gamma\gamma_x\,h\,(Z_{k+1}^2-1)$ to the Euler step of size $h$, where $\gamma(x)$ is the diffusion coefficient. What is that correction?
- $\tfrac12\sigma\hat X_k\,h\,(Z_{k+1}^2-1)$
- $\tfrac12\sigma^2\hat X_k\,h\,(Z_{k+1}^2-1)$
- $\tfrac12\sigma^2\hat X_k^2\,h\,(Z_{k+1}^2-1)$
- $\tfrac12\sigma^2\hat X_k\,\sqrt h\,(Z_{k+1}^2-1)$
<!-- YW5zOjE= -->
> With $\gamma=\sigma x$, $\gamma\gamma_x=\sigma x\cdot\sigma=\sigma^2x$. The correction comes from $\tfrac12\gamma\gamma_x[(\Delta W)^2-h]$ and $(\Delta W)^2=hZ^2$, so it scales with $h$, not $\sqrt h$; $\hat X_k^2$ squares $\gamma$ instead of multiplying it by its derivative.
> Ref: deck class-05, frame "Itô–Taylor expansion, step 2: Milstein"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (Euler and Milstein); Glasserman (GL) Ch. 6

Q: The Black–Scholes PDE is solved in $\tau=T-t$ and $x=\ln S$ with steps $\Delta\tau,\Delta x$ and volatility $\sigma$. Which stability condition for the explicit scheme and which Crank–Nicolson error (smooth data) are correct?
- explicit needs $\Delta\tau\le\Delta x^2/\sigma^2$; CN error $O(\Delta\tau^2+\Delta x^2)$
- explicit needs $\Delta\tau\le\Delta x/\sigma$; CN error $O(\Delta\tau^2+\Delta x^2)$
- explicit needs $\Delta\tau\le\Delta x^2/\sigma^2$; CN error $O(\Delta\tau+\Delta x^2)$
- explicit needs $\Delta\tau\le\sigma^2\Delta x^2$; CN error $O(\Delta\tau^2+\Delta x)$
<!-- YW5zOjA= -->
> The diffusion term $\tfrac12\sigma^2\partial_{xx}$ limits the explicit step to $\Delta\tau\lesssim\Delta x^2/\sigma^2$ (a parabolic CFL condition), while CN ($\theta=\tfrac12$) is unconditionally stable and second order in both steps. $\Delta x/\sigma$ is the hyperbolic (advection) form; $O(\Delta\tau)$ is the fully implicit scheme's error.
> Ref: deck class-05, frame "Von Neumann stability, step 2: the three schemes"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (Crank–Nicolson); Hull 9th Global (HU) 21.8

Q: At each time step the discrete American put solves $Au\ge b$, $u\ge g$, $(Au-b)^\top(u-g)=0$. If $y_i$ is the Gauss–Seidel value for node $i$ and $\omega$ the relaxation factor, which projected SOR update is correct?
- $u_i\leftarrow\max\bigl(g_i,\ y_i+\omega(u_i-y_i)\bigr)$
- $u_i\leftarrow\min\bigl(g_i,\ u_i+\omega(y_i-u_i)\bigr)$
- $u_i\leftarrow\max\bigl(g_i,\ u_i\bigr)+\omega(y_i-u_i)$
- $u_i\leftarrow\max\bigl(g_i,\ u_i+\omega(y_i-u_i)\bigr)$
<!-- YW5zOjM= -->
> PSOR takes the over-relaxed step from $u_i$ toward the Gauss–Seidel value and then projects onto $u\ge g$, so the max wraps the whole relaxed value. Projecting before relaxing can leave $u_i<g_i$; a min enforces the wrong constraint.
> Ref: deck class-05, frame "Solving the discrete LCP: projected SOR"; rules/05_sdes-pdes-feynman-kac.md, Key concepts (American put as an LCP, PSOR); Shreve II (S-II) Ch. 8, 8.4
