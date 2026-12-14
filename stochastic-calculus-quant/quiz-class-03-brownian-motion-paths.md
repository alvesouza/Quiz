---
quiz: "Class 03 — Brownian Motion and Paths: derivations"
tags:
  foundations: "Foundations: the random-walk limit and path variations"
  bm-qv: "Brownian motion, martingales and quadratic variation"
  passage: "First passage, reflection and discrete monitoring"
  construction: "Brownian bridge, Cholesky and PCA constructions"
---

## foundations

Q: Let $M_k$ be a symmetric random walk with i.i.d. steps $\pm1$ (probability $\tfrac12$ each) and $W^{(n)}(t)=M_{nt}/\sqrt n$ for $nt$ an integer. Which moment-generating function $\varphi_n(u)=\mathbb E\,e^{uW^{(n)}(t)}$ and limit prove that $W^{(n)}(t)$ converges in law to $N(0,t)$?
- $\varphi_n(u)=\bigl(\tfrac12e^{u/\sqrt n}+\tfrac12e^{-u/\sqrt n}\bigr)^{nt}\to e^{u^2t}$
- $\varphi_n(u)=\bigl(\tfrac12e^{u/n}+\tfrac12e^{-u/n}\bigr)^{nt}\to e^{u^2t/2}$
- $\varphi_n(u)=\bigl(\tfrac12e^{u/\sqrt n}+\tfrac12e^{-u/\sqrt n}\bigr)^{nt}\to e^{u^2t/2}$
- $\varphi_n(u)=\bigl(\tfrac12e^{u\sqrt n}+\tfrac12e^{-u\sqrt n}\bigr)^{t}\to e^{u^2t/2}$
<!-- YW5zOjI= -->
> $W^{(n)}(t)$ is a sum of $nt$ independent steps $\pm1/\sqrt n$, so $\varphi_n(u)=\cosh(u/\sqrt n)^{nt}$ and $\ln\varphi_n=nt\ln\cosh(u/\sqrt n)=nt\bigl(\tfrac{u^2}{2n}+O(n^{-2})\bigr)\to\tfrac12u^2t$, the $N(0,t)$ MGF. Steps of size $1/n$ make the limit $1$ (the walk collapses to zero), not $e^{u^2t/2}$; the limit $e^{u^2t}$ drops the $\tfrac12$ of the second-order term.
> Ref: deck class-03, frames "Theorem 1: the scaled random walk is asymptotically normal" and "Proof of Theorem 1, step 2: the limit"; rules/03_brownian-motion-paths.md, Key concepts (Definition); Shreve II (S-II) Ch. 3, Theorem 3.2.1

Q: For a standard Brownian motion $W$ on $[0,T]$ and partitions with increments $D_j=W_{t_{j+1}}-W_{t_j}$ and mesh going to zero, which statement about the variations of the path is correct, together with its consequence?
- $\sum_j|D_j|\to\infty$, $\sum_jD_j^2\to T$, $\sum_j|D_j|^3\to0$; so $\int h\,dW$ cannot be a pathwise Riemann–Stieltjes integral
- $\sum_j|D_j|\to\infty$, $\sum_jD_j^2\to T$, $\sum_j|D_j|^3\to T$; so every power $p\ge2$ of the increments accumulates the same clock $T$
- $\sum_j|D_j|<\infty$, $\sum_jD_j^2\to0$, $\sum_j|D_j|^3\to0$; so paths behave like $C^1$ functions and $dW$ is a Stieltjes measure
- $\sum_j|D_j|\to\infty$, $\sum_jD_j^2\to\infty$, $\sum_j|D_j|^3\to0$; so only the cubic sum is a usable clock for the path
<!-- YW5zOjA= -->
> On a uniform grid of $n$ steps the order-$p$ variation scales like $n\cdot(T/n)^{p/2}=T^{p/2}n^{1-p/2}$: infinite for $p=1$, equal to $T$ for $p=2$, zero for $p=3$. Infinite first variation rules out a pathwise Stieltjes integral, which is why Itô's construction is needed. Finite first variation and zero quadratic variation describe a $C^1$ function, not Brownian motion.
> Ref: deck class-03, frames "Proposition 8: first variation is infinite, cubic variation vanishes" and "Theorem 6: Brownian motion accumulates quadratic variation at rate one"; rules/03_brownian-motion-paths.md, Key concepts (Quadratic variation); Shreve II (S-II) Ch. 3, 3.4

## bm-qv

Q: Let $W$ be a standard Brownian motion and $0<s<t$. Using $\mathrm{Cov}(W_s,W_t)=\min(s,t)$, what is $\mathrm{Var}(W_t-2W_s)$?
- $t+4s$
- $4s-3t$
- $t-2s$
- $t$
<!-- YW5zOjM= -->
> $\mathrm{Var}(W_t)+4\mathrm{Var}(W_s)-4\mathrm{Cov}(W_s,W_t)=t+4s-4s=t$. Treating $W_s$ and $W_t$ as independent gives $t+4s$; using $\mathrm{Cov}=t$ (the larger time) gives $4s-3t$, which can be negative. This is why the rule file says to check $\min(s,t)$ off the diagonal too.
> Ref: deck class-03, frame "Setup 3: Brownian motion and Gaussian processes"; rules/03_brownian-motion-paths.md, Key concepts (Definition); Shreve II (S-II) Ch. 3

Q: On a uniform grid of $n$ steps over $[0,T]$, the realised quadratic variation of a standard Brownian path is $Q_n=\sum_j(\Delta W_j)^2$. What are its mean and standard deviation?
- mean $T$, standard deviation $T\sqrt{2/n}$
- mean $T$, standard deviation $T\sqrt2/n$
- mean $T$, standard deviation $\sqrt{2T/n}$
- mean $T/n$, standard deviation $T\sqrt{2/n}$
<!-- YW5zOjA= -->
> Each $(\Delta W_j)^2$ has mean $T/n$ and variance $2(T/n)^2$; summing $n$ independent terms gives mean $T$ and variance $2T^2/n$, so the error falls like $n^{-1/2}$. $\sqrt{2T/n}$ has the wrong dimension in $T$; $T\sqrt2/n$ would be the rate if the terms were perfectly correlated.
> Ref: deck class-03, frame "Proof of Theorem 6, step 2: the variance"; rules/03_brownian-motion-paths.md, Key concepts (Quadratic variation); Shreve II (S-II) Ch. 3

## passage

Q: For a standard Brownian motion, a level $a>0$ and $M_T=\max_{s\le T}W_s$, what does the reflection principle give for $\mathbb P(M_T\ge a)$, with $\Phi$ the standard normal CDF?
- $\bigl(1-\Phi(a/\sqrt T)\bigr)/2$
- $2\bigl(1-\Phi(a/\sqrt T)\bigr)$
- $2\bigl(1-\Phi(a/T)\bigr)$
- $2\bigl(1-\Phi(2a/\sqrt T)\bigr)$
<!-- YW5zOjE= -->
> Reflecting each path after it first hits $a$ maps paths ending below $a$ to paths ending above, so $\mathbb P(M_T\ge a)=2\mathbb P(W_T\ge a)$. Halving instead of doubling inverts the argument: the event $\{W_T\ge a\}$ is a subset of $\{M_T\ge a\}$, so the answer must exceed $\mathbb P(W_T\ge a)$.
> Ref: deck class-03, frame "Proposition 11: the reflection equality"; rules/03_brownian-motion-paths.md, Key concepts (Reflection principle); Shreve II (S-II) 3.7

Q: Let $\tau_a=\inf\{t:W_t=a\}$ for $a>0$. Stopping the martingale $\exp(\sigma W_t-\tfrac12\sigma^2t)$ at $\tau_a$ and choosing $\sigma>0$ with $\tfrac12\sigma^2=\lambda$ gives which Laplace transform, for $\lambda>0$?
- $\mathbb Ee^{-\lambda\tau_a}=e^{-a\sqrt{\lambda/2}}$
- $\mathbb Ee^{-\lambda\tau_a}=e^{-2a\lambda}$
- $\mathbb Ee^{-\lambda\tau_a}=e^{a\sqrt{2\lambda}}$
- $\mathbb Ee^{-\lambda\tau_a}=e^{-a\sqrt{2\lambda}}$
<!-- YW5zOjM= -->
> Optional stopping gives $\mathbb E[e^{\sigma a-\frac12\sigma^2\tau_a}]=1$, so $\mathbb Ee^{-\lambda\tau_a}=e^{-\sigma a}$ with $\sigma=\sqrt{2\lambda}$. Solving $\tfrac12\sigma^2=\lambda$ as $\sigma=\sqrt{\lambda/2}$ is the algebra slip; a positive exponent would exceed 1, impossible for $\mathbb Ee^{-\lambda\tau}$.
> Ref: deck class-03, frame "Proof of Theorem 10, step 2: let t→∞, then σ↓0"; rules/03_brownian-motion-paths.md, Key concepts (Reflection principle, first passage); Shreve II (S-II) 3.6

Q: A Brownian maximum ($\sigma=1$) is monitored only on a grid of step $\Delta t$ over $[0,T]$, and $\beta=-\zeta(1/2)/\sqrt{2\pi}\approx0.5826$. Which continuity-corrected approximation of $\mathbb P(\max_kW_{k\Delta t}\ge a)$, for $a>0$, is right?
- $2\bigl(1-\Phi\bigl((a+\beta\sqrt{\Delta t})/\sqrt T\bigr)\bigr)$
- $2\bigl(1-\Phi\bigl((a-\beta\sqrt{\Delta t})/\sqrt T\bigr)\bigr)$
- $2\bigl(1-\Phi\bigl((a+\beta\Delta t)/\sqrt T\bigr)\bigr)$
- $2\bigl(1-\Phi\bigl((a+\beta\sqrt{\Delta t})/T\bigr)\bigr)$
<!-- YW5zOjA= -->
> The grid maximum undershoots the continuous one, so the barrier is shifted away from the start, $a\to a+\beta\sqrt{\Delta t}$, lowering the probability. The shift is of order $\sqrt{\Delta t}$ because that is the typical size of a Brownian excursion within one step; a shift of $\beta\Delta t$ is far too small.
> Ref: deck class-03, frame "Two corrections"; rules/03_brownian-motion-paths.md, Key concepts (Discrete monitoring); Glasserman (GL) 6.4

Q: For a standard Brownian motion $W$, a horizon $T>0$, the running maximum $M_T=\max_{s\le T}W_s$, an endpoint value $w$ and a level $m\ge\max(w,0)$, which formula gives $\mathbb P(M_T\ge m\mid W_T=w)$?
- $\exp\bigl(-m(m-w)/T\bigr)$
- $\exp\bigl(-2(m-w)^2/T\bigr)$
- $\exp\bigl(-2m(m-w)/T\bigr)$
- $\exp\bigl(-2m(2m-w)/T\bigr)$
<!-- YW5zOjI= -->
> The reflection argument gives $\mathbb P(M_T\ge m,\ W_T\in dw)=\phi_T(2m-w)\,dw$; dividing by $\phi_T(w)$ leaves $\exp\{-[(2m-w)^2-w^2]/(2T)\}=\exp\{-2m(m-w)/T\}$. Shifted to a step from $a$ to $b$ of length $\Delta$ it becomes the bridge crossing probability $\exp\{-2(m-a)(m-b)/\Delta\}$ used to correct discretely monitored barriers. The other exponents come from mis-expanding $(2m-w)^2-w^2$ or dropping the factor $\tfrac12$.
> Ref: deck class-03, frames "Theorem 13: joint law of the maximum and the endpoint" and "Corollary 14: the maximum given the endpoint"; rules/03_brownian-motion-paths.md, Key concepts (Reflection principle, Discrete monitoring); Shreve II (S-II) Ch. 3, Corollary 3.7.4; Glasserman (GL) 6.4

## construction

Q: On the grid $t_i=i\Delta t$, $i=1,\dots,n$, the covariance of $(W_{t_1},\dots,W_{t_n})$ is $C_{ij}=\min(t_i,t_j)$, and $W=AZ$ with $Z$ standard normal needs $AA^\top=C$. Which $A$ gives the incremental (cumulative-sum, Cholesky) construction?
- $A_{ij}=\Delta t\,\mathbb 1_{\{j\le i\}}$
- $A_{ij}=\sqrt{\Delta t}\,\mathbb 1_{\{j\ge i\}}$
- $A_{ij}=\sqrt{\min(t_i,t_j)}$
- $A_{ij}=\sqrt{\Delta t}\,\mathbb 1_{\{j\le i\}}$
<!-- YW5zOjM= -->
> $W_{t_i}=\sum_{j\le i}\sqrt{\Delta t}Z_j$ is lower triangular, and $(AA^\top)_{ik}=\Delta t\cdot\#\{j\le\min(i,k)\}=\min(t_i,t_k)$. Using $\Delta t$ instead of $\sqrt{\Delta t}$ is the scaling pitfall; the upper-triangular version counts $j\ge\max(i,k)$ and does not reproduce $\min(t_i,t_k)$.
> Ref: deck class-03, frame "Three path builders, one law"; rules/03_brownian-motion-paths.md, Key concepts (PCA construction); Glasserman (GL) 3.1

Q: On the grid $t_i=i\Delta t$, $i=1,\dots,n$, the PCA construction diagonalises $C_{ij}=\min(t_i,t_j)=V\Lambda V^\top$. What is the total variance $\sum_k\lambda_k$ against which the explained share $\sum_{j\le k}\lambda_j/\sum_j\lambda_j$ is measured?
- $\Delta t\,n$
- $\Delta t\,n(n+1)/2$
- $\Delta t\,n(n+1)(2n+1)/6$
- $\Delta t\,n(n-1)/2$
<!-- YW5zOjE= -->
> The eigenvalues sum to the trace, $\sum_iC_{ii}=\sum_it_i=\Delta t\sum_{i=1}^ni=\Delta t\,n(n+1)/2$. $\Delta t\,n=T$ is only the variance of the endpoint $W_T$; $\Delta t\,n(n+1)(2n+1)/6$ is $\sum_it_i^2/\Delta t$, a sum of squares rather than the trace.
> Ref: deck class-03, frame "Proposition 16: principal components of a Brownian path"; rules/03_brownian-motion-paths.md, Key concepts (PCA construction); Glasserman (GL) 3.1
