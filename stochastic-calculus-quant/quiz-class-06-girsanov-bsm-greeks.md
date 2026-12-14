---
quiz: "Class 06 — Girsanov, Black–Scholes–Merton and the Greeks: derivations"
tags:
  foundations: "Foundations: the first fundamental theorem and hedge solvability"
  girsanov: "Girsanov and the risk-neutral measure"
  bsm: "BSM formula, delta and the PDE in Greeks"
  greeks: "Higher-order Greeks and implied volatility"
---

## foundations

Q: In a market with stocks $S^i$, discount process $D_t$ and real-world measure $\mathbb P$, which statement is the first fundamental theorem of asset pricing as proved in the course?
- If the model admits no arbitrage, a risk-neutral $\tilde{\mathbb P}$ exists, is unique, and makes every discounted price $D_tS^i_t$ a $\mathbb P$-martingale
- If some $\tilde{\mathbb P}$, not necessarily equivalent to $\mathbb P$, makes every discounted price $D_tS^i_t$ a martingale, the model admits no arbitrage
- If some $\tilde{\mathbb P}$ equivalent to $\mathbb P$ makes every discounted price $D_tS^i_t$ a martingale, the model admits no arbitrage
- If some $\tilde{\mathbb P}$ equivalent to $\mathbb P$ makes every undiscounted price $S^i_t$ a martingale, the model admits no arbitrage
<!-- YW5zOjI= -->
> Under $\tilde{\mathbb P}$ every discounted portfolio value is a martingale, so $X_0=0$ gives $\tilde{\mathbb E}[D_TX_T]=0$; if $X_T\ge0$ $\mathbb P$-a.s., equivalence moves this to $\tilde{\mathbb P}$, forces $\tilde{\mathbb P}(X_T>0)=0$, and equivalence moves it back. Without equivalence the null sets do not transfer; without discounting the martingale property ignores the bank account. Uniqueness is the second theorem (completeness), and the converse direction is not what Shreve proves.
> Ref: deck class-06, frames "Definitions: portfolio, arbitrage, risk-neutral measure, completeness" and "Theorem: first fundamental theorem (S-II Theorem 5.4.7, p. 231)"; rules/06_girsanov-bsm-greeks.md, Key concepts; Shreve II (S-II) Ch. 5, Theorem 5.4.7

Q: A book has gamma $\Gamma_B$ and vega $\mathcal V_B$. It can trade the stock (delta 1, no gamma, no vega) and two options with gammas $\Gamma_1,\Gamma_2$ and vegas $\mathcal V_1,\mathcal V_2$, under flat BSM volatility $\sigma$. When can the book be made delta-, gamma- and vega-neutral?
- When two options share the expiry $T$ but differ in strike, since $\Gamma_1\mathcal V_2-\Gamma_2\mathcal V_1\ne0$ then; the stock fixes delta last
- When $\Gamma_1\mathcal V_2-\Gamma_2\mathcal V_1\ne0$, e.g. two different expiries, solving for $w_1,w_2$ first; the stock fixes delta last
- Always, by using the stock for gamma and one option for vega, since each instrument moves one Greek; the second option fixes delta
- Only if both options are at the money, since then $\Gamma_1\mathcal V_2-\Gamma_2\mathcal V_1$ is largest; the stock fixes delta last
<!-- YW5zOjE= -->
> Solve $w_1\Gamma_1+w_2\Gamma_2=-\Gamma_B$ and $w_1\mathcal V_1+w_2\mathcal V_2=-\mathcal V_B$, which needs a non-zero determinant; the stock adds delta only, so it is traded last. Under BSM, $\mathcal V_i=\sigma TS^2\Gamma_i$ for a common expiry, so two strikes of one expiry give proportional rows and $\det=0$; different expiries give $\det=\Gamma_1\Gamma_2\sigma S^2(T_2-T_1)\ne0$. The stock has no gamma, so it cannot neutralise it.
> Ref: deck class-06, frames "Hedging with options: delta–gamma–vega neutrality" and "In-class exercise 5: which options can neutralise gamma and vega?"; rules/06_girsanov-bsm-greeks.md, Key concepts; Hull (HU) Ch. 19

## girsanov

Q: Girsanov is applied with a constant kernel $\Theta$ on $[0,T]$, so that $\tilde W_t=W_t+\Theta t$ is a Brownian motion under $d\tilde{\mathbb P}=Z_T\,d\mathbb P$. What is $Z_T$?
- $\exp\bigl(-\Theta W_T-\tfrac12\Theta^2T\bigr)$
- $\exp\bigl(-\Theta W_T+\tfrac12\Theta^2T\bigr)$
- $\exp\bigl(\Theta W_T-\tfrac12\Theta^2T\bigr)$
- $\exp\bigl(-\Theta W_T-\Theta^2T\bigr)$
<!-- YW5zOjA= -->
> $Z_t=\exp(-\int\Theta\,dW-\tfrac12\int\Theta^2du)$ is the exponential martingale with mean 1, and the minus sign on $W$ is what removes the drift $+\Theta$ from $\tilde W$. $\exp(\Theta W_T-\tfrac12\Theta^2T)$ is also a density but it makes $W_t-\Theta t$ a Brownian motion, the opposite shift.
> Ref: deck class-06, frame "Theorem: Girsanov, one dimension (S-II Theorem 5.2.3, pp. 212–213)"; rules/06_girsanov-bsm-greeks.md, Key concepts (Girsanov); Shreve II (S-II) 5.2

Q: A stock pays a continuous dividend yield $q$ and under $\mathbb P$ its price follows $dS=\alpha S\,dt+\sigma S\,dW$; the rate is $r$. Which risk-neutral dynamics and which market price of risk are consistent?
- $dS=rS\,dt+\sigma S\,d\tilde W$ and $\Theta=(\alpha-r)/\sigma$
- $dS=(r+q)S\,dt+\sigma S\,d\tilde W$ and $\Theta=(\alpha-q-r)/\sigma$
- $dS=(r-q)S\,dt+\sigma S\,d\tilde W$ and $\Theta=(\alpha-q-r)/\sigma$
- $dS=(r-q)S\,dt+\sigma S\,d\tilde W$ and $\Theta=(\alpha+q-r)/\sigma$
<!-- YW5zOjM= -->
> The discounted value of the stock with dividends reinvested must be a martingale, so the price drifts at $r-q$ under $\tilde{\mathbb P}$; then $\alpha-\sigma\Theta=r-q$ gives $\Theta=(\alpha+q-r)/\sigma$, i.e. total return $\alpha+q$ minus $r$. The third option has the right dynamics but solves for $\Theta$ with a sign error on $q$.
> Ref: deck class-06, frame "Dividends: continuous yield (S-II 5.5.1–5.5.2, pp. 235–238)"; rules/06_girsanov-bsm-greeks.md, Key concepts (FTAPs, Dividends); Shreve II (S-II) 5.5

## bsm

Q: For the BSM call $C=Se^{-qT}N(d_1)-Ke^{-rT}N(d_2)$ with $d_2=d_1-\sigma\sqrt T$ and $\varphi$ the standard normal pdf, what is $\partial C/\partial S$, and which identity makes the remaining terms cancel?
- $e^{-qT}N(d_1)-e^{-rT}N(d_2)$, because $\varphi(d_1)\ne\varphi(d_2)$
- $e^{-qT}N(d_1)$, because $Se^{-qT}\varphi(d_1)=Ke^{-rT}\varphi(d_2)$
- $N(d_1)$, because $S\varphi(d_1)=K\varphi(d_2)$ for every $q$
- $e^{-qT}N(d_2)$, because $Se^{-qT}\varphi(d_1)=Ke^{-rT}\varphi(d_2)$
<!-- YW5zOjE= -->
> Differentiating gives $e^{-qT}N(d_1)+\bigl[Se^{-qT}\varphi(d_1)-Ke^{-rT}\varphi(d_2)\bigr]\partial_Sd_1$, and the bracket is zero by the identity. The version without $e^{-qT}$ is the pitfall for index and FX options; the identity itself fails without the dividend and discount factors.
> Ref: deck class-06, frame "Delta: derivation, sign and shape"; rules/06_girsanov-bsm-greeks.md, Key concepts (First-order Greeks); Hull 9th Global (HU) Ch. 19

Q: Under BSM with yield $q$, rate $r$ and $d_1$ as usual, which put delta is correct, and what does put–call parity then imply for $\Delta_C-\Delta_P$?
- $\Delta_P=-e^{-qT}N(-d_1)$, so $\Delta_C-\Delta_P=e^{-qT}$
- $\Delta_P=-e^{-qT}N(d_1)$, so $\Delta_C-\Delta_P=2e^{-qT}N(d_1)$
- $\Delta_P=e^{-qT}N(-d_1)$, so $\Delta_C-\Delta_P=e^{-qT}(2N(d_1)-1)$
- $\Delta_P=-N(-d_1)$, so $\Delta_C-\Delta_P=1$
<!-- YW5zOjA= -->
> Parity $C-P=Se^{-qT}-Ke^{-rT}$ differentiates to $\Delta_C-\Delta_P=e^{-qT}$, and with $\Delta_C=e^{-qT}N(d_1)$ this gives $\Delta_P=-e^{-qT}(1-N(d_1))=-e^{-qT}N(-d_1)$. The last option is right only when $q=0$.
> Ref: deck class-06, frame "Put–call parity and the put formula"; rules/06_girsanov-bsm-greeks.md, Key concepts (First-order Greeks); Hull 9th Global (HU) Ch. 19

Q: Any option priced under BSM with rate $r$, yield $q$ and volatility $\sigma$ satisfies the PDE written in Greeks. Solving it for theta $\Theta=\partial V/\partial t$, with value $V$, delta $\Delta$ and gamma $\Gamma$, gives what?
- $\Theta=rV-(r-q)S\Delta+\tfrac12\sigma^2S^2\Gamma$
- $\Theta=rV-rS\Delta-\tfrac12\sigma^2S\Gamma$
- $\Theta=-rV+(r-q)S\Delta-\tfrac12\sigma^2S^2\Gamma$
- $\Theta=rV-(r-q)S\Delta-\tfrac12\sigma^2S^2\Gamma$
<!-- YW5zOjM= -->
> From $\Theta+\tfrac12\sigma^2S^2\Gamma+(r-q)S\Delta-rV=0$. For a delta-neutral position this says theta and gamma have opposite signs: long gamma pays theta. The $+\tfrac12\sigma^2S^2\Gamma$ option breaks exactly that trade-off.
> Ref: deck class-06, frame "The BSM PDE written in Greeks (Hull §19.7, eq. (19.4))"; rules/06_girsanov-bsm-greeks.md, Key concepts (BS PDE in Greeks); Hull 9th Global (HU) Ch. 19

## greeks

Q: BSM vega is $\mathcal V=Se^{-qT}\varphi(d_1)\sqrt T$, with $\partial d_1/\partial S=1/(S\sigma\sqrt T)$, $\varphi'(x)=-x\varphi(x)$ and $d_2=d_1-\sigma\sqrt T$. Differentiating vega in $S$ gives which vanna?
- $-e^{-qT}\varphi(d_1)\,d_1/\sigma$
- $-e^{-qT}\varphi(d_1)\,d_2/\sigma$
- $e^{-qT}\varphi(d_1)\,d_2/\sigma$
- $-e^{-qT}\varphi(d_1)\,d_1d_2/\sigma$
<!-- YW5zOjE= -->
> $\partial_S\mathcal V=e^{-qT}\varphi(d_1)\sqrt T-Se^{-qT}d_1\varphi(d_1)\frac{\sqrt T}{S\sigma\sqrt T}=e^{-qT}\varphi(d_1)\frac{\sigma\sqrt T-d_1}{\sigma}=-e^{-qT}\varphi(d_1)\frac{d_2}{\sigma}$. Forgetting the product rule (keeping only the $\varphi'$ term) gives the $d_1$ version.
> Ref: deck class-06, frame "Vanna and volga: derivations"; rules/06_girsanov-bsm-greeks.md, Key concepts (Higher-order Greeks); Hull 9th Global (HU) Ch. 19

Q: BSM vega is $\mathcal V=Se^{-qT}\varphi(d_1)\sqrt T$, with $d_{1,2}=\frac{\ln(S/K)+(r-q\pm\frac12\sigma^2)T}{\sigma\sqrt T}$ and $\varphi'(x)=-x\varphi(x)$. What is volga, $\partial\mathcal V/\partial\sigma$?
- $\mathcal V\,d_1d_2$
- $-\mathcal V\,d_1d_2/\sigma$
- $\mathcal V\,d_1d_2/\sigma$
- $\mathcal V\,d_2/(\sigma\sqrt T)$
<!-- YW5zOjI= -->
> $\partial d_1/\partial\sigma=-d_1/\sigma+\sqrt T=-d_2/\sigma$, so $\partial\mathcal V/\partial\sigma=Se^{-qT}\sqrt T\,\varphi'(d_1)\,\partial d_1/\partial\sigma=Se^{-qT}\sqrt T(-d_1\varphi(d_1))(-d_2/\sigma)=\mathcal V d_1d_2/\sigma$. It is near zero around the money ($d_1d_2\approx0$) and positive in both wings, which is why wing options carry vol-of-vol exposure. The negative sign misses the two minus signs cancelling.
> Ref: deck class-06, frame "Vanna and volga: derivations"; rules/06_girsanov-bsm-greeks.md, Key concepts; Hull (HU) Ch. 19

Q: To invert a market call price $C^{\text{mkt}}$ for implied volatility you iterate on $\sigma$ using the BSM price $C(\sigma)$, its vega $\mathcal V(\sigma)>0$ and its delta $\Delta(\sigma)$. Which Newton step is correct?
- $\sigma_{k+1}=\sigma_k-\bigl(C(\sigma_k)-C^{\text{mkt}}\bigr)/\mathcal V(\sigma_k)$
- $\sigma_{k+1}=\sigma_k+\bigl(C(\sigma_k)-C^{\text{mkt}}\bigr)/\mathcal V(\sigma_k)$
- $\sigma_{k+1}=\sigma_k-\bigl(C(\sigma_k)-C^{\text{mkt}}\bigr)\,\mathcal V(\sigma_k)$
- $\sigma_{k+1}=\sigma_k-\bigl(C(\sigma_k)-C^{\text{mkt}}\bigr)/\Delta(\sigma_k)$
<!-- YW5zOjA= -->
> Newton divides the residual by the derivative in the unknown, and $\partial C/\partial\sigma=\mathcal V$; when $\mathcal V$ is tiny (deep ITM/OTM, short $T$) the step explodes, which is why the rule file falls back to Brent on a bracket. Delta is the derivative in $S$, not in $\sigma$.
> Ref: deck class-06, frame "Python: a robust implied-volatility solver"; rules/06_girsanov-bsm-greeks.md, Key concepts (Implied volatility); Duffy (DU) Appendix 2
