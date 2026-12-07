---
quiz: "Final exam review — Advanced Econometrics 2026"
tags:
  c1: "Class 1 — likelihood, tests, bootstrap, Bayes estimators"
  c2: "Class 2 — statistical learning and classification"
  c34: "Classes 3+4 — Bayesian learning, MCMC, Tobit and probit"
  c56: "Classes 5+6 — causal inference: DAGs, DiD, IV, RD"
  c7: "Class 7 — regression with AR errors and dynamic regression"
  c8: "Class 8 — univariate time series: AR, unit roots, seasonality, GARCH"
  c9: "Class 9 — VAR, impulse responses and factor models"
---

## c1

Q: Weekly counts $y_1,\dots,y_n$ are iid Poisson with mean $\lambda$, and $\bar y$ is their sample mean. Which expression is the likelihood-ratio statistic for $H_0:\lambda=\lambda_0$ against $H_1:\lambda\neq\lambda_0$, the one compared with a $\chi^2_1$ quantile in large samples?
- $2n\left[\bar y\log(\lambda_0/\bar y)-(\bar y-\lambda_0)\right]$
- $2n\left[\bar y\log(\bar y/\lambda_0)-(\bar y-\lambda_0)\right]$
- $2n\left[\bar y\log(\bar y/\lambda_0)+(\bar y-\lambda_0)\right]$
- $n\left[\bar y\log(\bar y/\lambda_0)-(\bar y-\lambda_0)\right]$
<!-- YW5zOjE= -->
> B is right: the log-likelihood is $\ell(\lambda)=n\bar y\log\lambda-n\lambda-\sum_i\log y_i!$, maximised at $\hat\lambda=\bar y$, so $2[\ell(\bar y)-\ell(\lambda_0)]=2n[\bar y\log(\bar y/\lambda_0)-\bar y+\lambda_0]$; it is zero at $\bar y=\lambda_0$ and positive otherwise, and Wilks' theorem gives the $\chi^2_1$ limit (one restriction).
> A is wrong: the ratio is flipped, which makes the statistic negative whenever $\bar y>\lambda_0$.
> C is wrong: the sign of the linear term is flipped (it comes from $-n\lambda$ in $\ell$), and the statistic turns negative whenever $\bar y<\lambda_0$.
> D is wrong: it drops the factor 2, so it is half the deviance and comparing it with the $\chi^2_1$ quantile rejects too rarely.
> Ref: Bolfarine & Sandoval (2010) §6.5, pp. 103–114 (generalised LR test, Wilks' limit); Class 1 deck poisson-with-breakpoint.pdf
> Similar: Listas/lista-course-hard-2026-12.tex Q1

Q: A bank's posterior for next year's loss rate $\theta$ on a loan book has a continuous cdf $F$. A provision $a$ costs $k_1(\theta-a)$ when $a<\theta$ (under-provisioning) and $k_2(a-\theta)$ when $a\ge\theta$, with $k_1,k_2>0$. Which provision minimises the posterior expected loss?
- $a^*=F^{-1}\!\left(k_2/(k_1+k_2)\right)$, the posterior quantile of order $k_2/(k_1+k_2)$
- $a^*=E(\theta\mid y)+(k_1-k_2)/(k_1+k_2)$, the posterior mean moved by the cost gap
- $a^*=F^{-1}(1/2)$, the posterior median, for any positive values of the two cost weights
- $a^*=F^{-1}\!\left(k_1/(k_1+k_2)\right)$, the posterior quantile of order $k_1/(k_1+k_2)$
<!-- YW5zOjM= -->
> D is right: the expected loss is $\rho(a)=k_1\int_{\theta>a}(\theta-a)\,dF+k_2\int_{\theta<a}(a-\theta)\,dF$, so $\rho'(a)=-k_1[1-F(a)]+k_2F(a)$, which is zero at $F(a)=k_1/(k_1+k_2)$; when under-provisioning is costlier ($k_1>k_2$) the bank provisions above the posterior median.
> A is wrong: it swaps the weights, which would push the provision down exactly when shortfalls are the expensive error.
> B is wrong: the posterior mean is the Bayes estimator under quadratic loss, and no rule of this form follows from linear loss; the shift is not even in the units of $\theta$'s spread.
> C is wrong: the median is the answer only for symmetric absolute loss, $k_1=k_2$.
> Ref: Bolfarine & Sandoval (2010) §4.3–4.4, pp. 61–70 (Bayes estimators); Greenberg (2008) §3.2.1 (point estimates and loss functions); Classes 3+4 deck notas-bayesianas-slides.pdf, slides 6–12
> Similar: Listas/lista-final-mock-A-2026-12.tex Q1

## c2

Q: A logit of churn (1 if the customer leaves) on 8,000 telecom customers gives: intercept −2.10; discount dummy −0.69 (s.e. 0.20, p = 0.0006); standardized age 0.03 (s.e. 0.06, p = 0.62); standardized number of complaints 1.40 (s.e. 0.08, p < 0.001). Which reading is correct?
- Holding age and complaints fixed, the discount roughly halves the odds of churn, and its effect on the churn probability varies across customers, largest where that probability is near one half
- Holding age and complaints fixed, the discount lowers the churn probability by 0.69 percentage points for every customer, since the index is linear in the regressors and so is the probability
- Age is unrelated to churn, since its p-value is 0.62, so age cannot be correlated with complaints or with the discount, and dropping it leaves the other two coefficients exactly as they are
- A one-standard-deviation rise in complaints multiplies the churn probability by about four, since the exponential of 1.40 is close to four, and that factor is the same for every customer
<!-- YW5zOjA= -->
> A is right: a logit coefficient is a change in log odds, so the discount multiplies the odds by $e^{-0.69}\approx0.50$; the change in probability is $\beta_j\pi(1-\pi)$, largest at $\pi=1/2$, so it differs from customer to customer.
> B is wrong: the probability is a nonlinear (logistic) function of the linear index; −0.69 is on the log-odds scale, not in percentage points.
> C is wrong: a large p-value is weak evidence of a partial association given the other regressors, not proof of no association, and in a logit even dropping a regressor uncorrelated with the others changes the remaining coefficients (non-collapsibility).
> D is wrong: $e^{1.40}\approx4$ multiplies the odds, not the probability; the probability ratio depends on the starting point and is near one for customers already very likely to churn.
> Ref: ISLP (2023) §4.3, pp. 138–145 (logistic regression, the Default example); Wooldridge 6e §17.1, pp. 525–536 (partial effects in logit)
> Similar: Listas/lista-exam-2025.tex Q3

Q: A k-nearest-neighbour classifier for card fraud is tuned by 10-fold cross-validation over k = 1, …, 50. The training error is zero at k = 1, the CV error curve is U-shaped with its minimum of 11.2% at k = 15, and the analyst reports 11.2% as the expected error rate on new transactions. Which assessment is correct?
- The zero training error at k = 1 shows underfitting, since one neighbour is the most rigid choice, and the U shape arises because the large values of k overfit the noise in the training labels
- The 11.2% is an unbiased estimate of the chosen model's error on new data, since the error of every fold is computed on observations that were not used to fit the classifier for that fold
- The 11.2% is likely optimistic, as the minimum of fifty error estimates on the same folds; an honest figure needs a held-out test set or nested CV, and the zero error at k = 1 is mechanical
- Leave-one-out CV would remove any optimism, since each fit then uses all but one point, so the minimum of the leave-one-out curve would estimate the error on new data without any bias
<!-- YW5zOjI= -->
> C is right: each CV error is a noisy estimate, and picking the smallest of fifty selects favourable noise, so the reported minimum is biased downward; the model chosen must be assessed on data not used for the choice. At k = 1 each training point is its own nearest neighbour, so zero training error says nothing about generalisation.
> A is wrong: the direction is reversed; k = 1 is the most flexible choice (low bias, high variance), and large k is rigid, so the right arm of the U is underfitting.
> B is wrong: each fold's error is out of sample for a fixed k, but the minimum over k is not; the selection step uses the same folds.
> D is wrong: LOOCV changes the bias that comes from fitting on fewer points, not the selection optimism of taking a minimum over many candidates.
> Ref: ISLP (2023) §2.2.3, pp. 36–40 (k-NN and flexibility), §5.1, pp. 202–212 (cross-validation, including for classification)
> Similar: Listas/lista-final-mock-B-2026-12.tex Q1

Q: Daily emergency-room visits over 900 days are regressed on a heatwave dummy. A Poisson regression with log link gives a heatwave coefficient of 0.18 (s.e. 0.03) and a residual deviance of about 2,700 on 898 degrees of freedom; OLS on the counts gives a coefficient of 4.2 visits. Which reading is correct?
- The two coefficients measure the same quantity on the same scale, so the gap between 4.2 and 0.18 shows that the Poisson model is misspecified and that it should be dropped in favour of OLS
- Overdispersion biases the Poisson coefficient toward zero, so the true heatwave effect exceeds 20%, while the Poisson standard error stays valid because the log link is correctly specified
- A residual deviance above its degrees of freedom means the Poisson fit is worse than the Gaussian one, so the OLS standard error is the one to report, and the coefficient 0.18 can be ignored
- Heatwave days have about 20% more expected visits; a deviance near three times its degrees of freedom signals overdispersion, so the Poisson standard error is too small by about root three
<!-- YW5zOjM= -->
> D is right: with a log link, $e^{0.18}\approx1.2$, a proportional effect of about 20%; the deviance-to-df ratio near 3 says the variance is about three times the mean, so the Poisson standard errors understate uncertainty by about $\sqrt3$ (quasi-Poisson or negative binomial fixes this), while the coefficient stays consistent if the mean is correctly specified.
> A is wrong: OLS gives an additive effect in visits, Poisson a proportional one; 4.2 visits and 20% agree when baseline visits are around 21 a day.
> B is wrong: overdispersion leaves the Poisson point estimate consistent under a correct mean; it is the standard error that fails.
> C is wrong: the deviance compares the Poisson fit with the saturated Poisson model; it is not a comparison with the Gaussian model, and it does not make the Poisson coefficient meaningless.
> Ref: ISLP (2023) §4.6, pp. 167–173 (Poisson regression and GLMs); Class 2 page Gaussian-vs-Poisson-regression.html
> Similar: Listas/lista-final-mock-A-2026-12.tex Q3

## c34

Q: A disease has prevalence $\pi$. A test is positive with probability $s$ for the ill and $f$ for the healthy, with $0<f<s<1$. A patient takes the test twice, with results conditionally independent given disease status, and gets one positive and one negative. What are the posterior odds that the patient is ill?
- $\dfrac{\pi}{1-\pi}\cdot\dfrac{s(1-f)}{f(1-s)}$
- $\dfrac{\pi}{1-\pi}\cdot\dfrac{s(1-s)}{f(1-f)}$
- $\dfrac{\pi}{1-\pi}\cdot\left[\dfrac{s}{f}-\dfrac{1-s}{1-f}\right]$
- $\dfrac{1-\pi}{\pi}\cdot\dfrac{s(1-s)}{f(1-f)}$
<!-- YW5zOjE= -->
> B is right: posterior odds are prior odds times the likelihood ratio, and with conditional independence $P(+,-\mid I)=s(1-s)$ and $P(+,-\mid\bar I)=f(1-f)$; the order of the two results does not matter.
> A is wrong: it divides by the negative result's likelihood ratio $(1-s)/(1-f)$ instead of multiplying by it, so a negative result would raise the odds.
> C is wrong: likelihood ratios of independent results multiply; subtracting them can even give negative odds.
> D is wrong: it inverts the prior odds, pairing the prior odds of being healthy with the likelihood ratio in favour of being ill, which mixes two events.
> Ref: Greenberg (2008) §2.1 (Bayes' theorem), §3.2.4 (odds); Classes 3+4 deck aprendizagembayesiana-bayesianingredients.pdf ("Is Diego ill?")
> Similar: Listas/lista-exam-2025.tex Q1

Q: Weekly hours $y_i$ follow a Tobit: latent $y_i^*=x_i'\beta+\varepsilon_i$ with $\varepsilon_i\sim N(0,\sigma^2)$ and observed $y_i=\max(0,y_i^*)$. Which statement about the coefficient $\beta_j$ of a continuous regressor $x_j$ is correct?
- $\beta_j$ is the effect on the latent $y^*$; the effect on $E(y\mid x)$ is $\Phi(x'\beta/\sigma)\beta_j$, smaller in size, which is why OLS on the full sample with its zeros tends to understate it
- $\beta_j$ is the effect on $E(y\mid x)$ itself, and the effect on the chance of a positive value is $\Phi(x'\beta/\sigma)\beta_j$, so both are scaled by the probability of a positive value
- OLS on the positive values alone recovers $\beta_j$ consistently, since those values are not censored; the zeros only add precision, so dropping them costs efficiency but never consistency
- Each zero enters the likelihood through the density $\phi(x'\beta/\sigma)/\sigma$, like any point value, so $\beta_j$ is identified from the people with positive hours and the shape of their hours
<!-- YW5zOjA= -->
> A is right: $E(y\mid x)=\Phi(c)x'\beta+\sigma\phi(c)$ with $c=x'\beta/\sigma$, and its derivative is $\Phi(c)\beta_j$ (McDonald–Moffitt), smaller than $\beta_j$ in absolute value; OLS through the zeros fits a flatter line and tends to be attenuated.
> B is wrong: $\Phi(c)\beta_j$ is the effect on $E(y\mid x)$, and the effect on $P(y>0\mid x)$ is $\phi(c)\beta_j/\sigma$.
> C is wrong: selecting $y>0$ truncates the error, $E(\varepsilon\mid\varepsilon>-x'\beta)=\sigma\lambda(c)$ depends on $x$, so OLS on the positives is inconsistent.
> D is wrong: a zero is the event $y^*\le0$ and contributes $1-\Phi(x'\beta/\sigma)$, a probability, not a density; the zeros carry information about $\beta$.
> Ref: Wooldridge 6e §17.2, pp. 536–543 (Tobit, partial effects); Greenberg (2008) §8.2.1 (Tobit with latent data); Classes 3+4 deck limitedvariablemodel-tobit.pdf
> Similar: Listas/lista-final-mock-A-2026-12.tex Q2

Q: A random-walk Metropolis–Hastings sampler for a log Poisson rate is run three times for 5,000 draws, with proposal standard deviations 0.01, 0.5 and 20. Acceptance rates are 98%, 38% and 1%, and effective sample sizes are about 40, 1,100 and 25. Which reading is correct?
- The first chain is the best, since it accepts almost every proposal, like a Gibbs sampler, and its small effective sample size only reflects the very precise posterior that it has found
- The third chain explores the posterior best, since its rare accepted moves are large jumps; its low acceptance rate signals a multimodal posterior that the other two chains have missed
- Only the second chain gives usable summaries: tiny steps are accepted but crawl, huge steps are mostly rejected so the chain sticks, and all three chains still target the same posterior
- The three chains target different posteriors, since the proposal spread enters the acceptance ratio, so their summaries differ because each one answers a different question about the rate
<!-- YW5zOjI= -->
> C is right: with steps of 0.01 nearly every move is accepted but the chain moves very little, so successive draws are highly autocorrelated; with steps of 20 almost every proposal lands in the tails and is rejected, so the chain repeats values; a moderate step balances the two, and the effective sample size shows it.
> A is wrong: a high acceptance rate is not good mixing; the effective sample size of 40 says the 5,000 draws carry the information of about 40 independent ones.
> B is wrong: a 1% acceptance rate is the classic sign of a step far too large for the posterior's scale, not evidence of multimodality.
> D is wrong: for a symmetric random-walk proposal the proposal densities cancel in the acceptance ratio, and any valid proposal leaves the posterior as the stationary distribution; only the speed of convergence changes.
> Ref: Greenberg (2008) §7.2, pp. 97–100 (Metropolis–Hastings, random-walk kernels); Tsay 3e §12.3 (Metropolis–Hastings)
> Similar: Listas/lista-course-hard-2026-12.tex Q12

## c56

Q: In a causal graph for the effect of training $D$ on earnings $Y$, prior earnings $W$ cause both $D$ and $Y$; an unobserved $U_1$ causes $D$ and a pre-treatment variable $Z$; an unobserved $U_2$ causes $Y$ and $Z$; there are no other arrows besides $D\to Y$. Which adjustment set identifies the total effect of $D$ on $Y$?
- $\{W\}$ only: it blocks the back-door path through $W$, while adding $Z$ would open the path $D\leftarrow U_1\to Z\leftarrow U_2\to Y$, on which $Z$ is a collider
- $\{W,Z\}$: both are pre-treatment and both are associated with $D$ and with $Y$, and controlling for every pre-treatment covariate can only remove bias, never add any bias
- $\{Z\}$ only: $Z$ is correlated with both $D$ and $Y$, so it is the confounder, while $W$ is already absorbed by $Z$, and controlling for $W$ again would only inflate the variance
- The empty set: as $U_1$ and $U_2$ are not in the data, no observed set blocks every back-door path, so the naive comparison is as good as any adjusted comparison here
<!-- YW5zOjA= -->
> A is right: the back-door paths are $D\leftarrow W\to Y$, open until $W$ is conditioned on, and $D\leftarrow U_1\to Z\leftarrow U_2\to Y$, already blocked by the collider $Z$; conditioning on $Z$ opens it (M-bias).
> B is wrong: being pre-treatment does not make a variable safe to control; $Z$ is associated with $D$ and $Y$ only through $U_1$ and $U_2$, and conditioning on it creates a dependence between them.
> C is wrong: adjusting for $Z$ alone leaves the path through $W$ open and opens the path through $Z$, so it adds bias rather than removing it.
> D is wrong: the unobserved variables sit only on a path that is already blocked; the empty set leaves the path through $W$ open, while $\{W\}$ blocks everything.
> Ref: Pearl, Glymour & Jewell (2016) §2.2–2.4, §3.3 (colliders, d-separation, back-door criterion); Classes 5+6 deck causal-inference-slides.pdf (DAG slides 9–18)
> Similar: Listas/lista-final-mock-B-2026-12.tex Q4

Q: A training programme enrols workers whose earnings fell sharply in the year before enrolment. A difference-in-differences study compares the change in earnings from that year to the year after training for trainees with the change for a comparison group of workers with stable earnings. Which assessment is correct?
- The design is safe, since differencing removes every pre-period difference between the groups, including the temporary dip, so the estimate is the effect of training on the trainees
- The dip biases the estimate toward zero, since the trainees start from a low base, so any earnings gain looks small next to the steady earnings growth of the comparison workers
- The only problem is precision, since the dip adds variance to the trainees' changes; adding more post-training years would remove it and restore a valid estimate of the effect
- Parallel trends are doubtful, since a temporary dip tends to reverse even without training, so the estimate likely overstates the effect; earlier baselines and pre-trend checks help
<!-- YW5zOjM= -->
> D is right: DiD needs the trainees' untreated change to equal the comparison group's change; after a transitory dip, earnings rebound on their own (Ashenfelter's dip), so the rebound is attributed to training. A baseline before the dip and several pre-periods to check trends address it.
> A is wrong: differencing removes only fixed group differences in levels, not a transitory shock that affects the change itself.
> B is wrong: mean reversion adds a positive untreated change for the trainees, so the bias is upward, not toward zero.
> C is wrong: the problem is bias in the counterfactual trend, which more post-periods do not remove.
> Ref: Angrist & Pischke (2009) MHE §5.2, pp. 169–181 (differences-in-differences, common trends); Wooldridge 6e §13.2 (DiD)
> Similar: Listas/lista-course-hard-2026-12.tex Q16

Q: Vouchers for a private school are assigned by lottery; some winners never use theirs, and some losers enrol in the private school anyway. With $Z$ the lottery dummy, $D$ enrolment and $Y$ a later test score, an analyst computes $[E(Y\mid Z=1)-E(Y\mid Z=0)]/[E(D\mid Z=1)-E(D\mid Z=0)]$. What does it estimate, and under which assumptions?
- The average effect of enrolment for all applicants, since the lottery is random, so that independence alone makes the ratio equal to the average treatment effect in the population
- The average effect for compliers, who enrol only if they win; it needs a random lottery, a lottery that affects scores only through enrolment, and no one who enrols only if losing
- The effect for winners who used the voucher, and it equals the difference between users and non-users among winners, since the winners were selected at random and are comparable
- The intention-to-treat effect, the effect of being offered a voucher; dividing by the first stage only rescales it into percentage points without changing what the number measures
<!-- YW5zOjE= -->
> B is right: this is the Wald estimator; under independence of the lottery, exclusion and monotonicity (no defiers), the reduced form over the first stage is the local average treatment effect for compliers.
> A is wrong: randomization gives independence, but the ratio identifies the effect only for compliers; always-takers and never-takers do not move with the lottery, so their effects do not enter.
> C is wrong: users and non-users among winners chose whether to enrol, so comparing them reintroduces selection; randomization makes winners comparable to losers, not users to non-users.
> D is wrong: the numerator alone is the intention-to-treat effect; dividing by the share of compliers scales it up into the effect of enrolment for compliers, a different quantity.
> Ref: Angrist & Pischke (2009) MHE §4.1, §4.4, pp. 84–102, 111–129 (Wald estimator, LATE, compliers); Classes 5+6 deck causal-inference-slides.pdf (IV slides 24–28)
> Similar: Listas/lista-final-mock-A-2026-12.tex Q4

Q: A merit scholarship goes to students scoring at least 600 on an exam that can be retaken. The score histogram shows a dip just below 600 and a pile-up just above, and the share of students with college-educated parents jumps at 600. A regression-discontinuity estimate shows a large jump in college enrolment at the cutoff. Which assessment is correct?
- The estimate is valid if the bandwidth is narrow enough, since students just above and just below 600 differ by only a few points and are therefore comparable in every respect
- Adding parental education as a control removes the problem, since the only difference between the two sides is the observed share of educated parents, which is then held fixed
- The pattern points to sorting across the cutoff by retaking, so students just above are not comparable to those just below, and the jump mixes the scholarship effect with selection
- The pile-up only reduces precision, since more students sit just above the cutoff than below it, and the jump in parental education is expected because the scholarship changes it
<!-- YW5zOjI= -->
> C is right: RD rests on continuity of potential outcomes at the cutoff, which fails when units can push themselves across it; the density dip and pile-up (a McCrary-type check) and the jump in a pre-determined covariate are the two standard warnings.
> A is wrong: a narrower window does not help when the students just above are exactly the ones who retook the exam to cross it.
> B is wrong: the observed covariate is only a symptom; those who retake differ in unobserved ways too (motivation, resources), which no control removes.
> D is wrong: sorting is a bias problem, not a precision one, and parental education is fixed before the exam, so the scholarship cannot change it; a jump there signals selection.
> Ref: Angrist & Pischke (2009) MHE Ch. 6 §6.1–6.2, pp. 189–202 (regression discontinuity); Classes 5+6 deck causal-inference-slides.pdf (RD slides 38–44)
> Similar: Listas/lista-final-mock-B-2026-12.tex Q4

## c7

Q: A static regression $y_t=\alpha+\beta x_t+u_t$ has AR(1) errors $u_t=\rho u_{t-1}+e_t$, with $e_t$ white noise and $x_t$ strictly exogenous. An analyst also fits the unrestricted dynamic model $y_t=c+a\,y_{t-1}+b_0x_t+b_1x_{t-1}+e_t$ by OLS. Which statement is correct?
- The two models coincide with no restriction, so the AR-error model is always equivalent to the dynamic one, and its FGLS estimate of $\beta$ must equal the OLS estimate of $b_0$
- The AR-error model is the dynamic one with the restriction $b_1=a\,b_0$, so a positive coefficient on $x_{t-1}$ next to a positive $a$ is what the AR-error model predicts
- The AR-error model has more parameters than the dynamic one, since $\rho$ is added to $\alpha$ and $\beta$, so the dynamic model is nested in it and is tested by a t test on $\rho$
- The AR-error model is the dynamic one with the restriction $b_1=-a\,b_0$; if the data reject it, the dynamics belong in the mean equation, and quasi-differencing is misspecified
<!-- YW5zOjM= -->
> D is right: subtracting $\rho y_{t-1}$ gives $y_t=\alpha(1-\rho)+\rho y_{t-1}+\beta x_t-\rho\beta x_{t-1}+e_t$, so $a=\rho$, $b_0=\beta$ and $b_1=-\rho\beta=-a\,b_0$ (the common factor restriction); the dynamic model is the general one, and a rejection says the AR-error form is too narrow.
> A is wrong: the dynamic model has four mean parameters, the AR-error model three; they coincide only when the restriction holds.
> B is wrong: the sign is flipped; with $a>0$ and $b_0>0$ the AR-error model forces a negative coefficient on $x_{t-1}$.
> C is wrong: the AR-error model has three parameters ($\alpha,\beta,\rho$) against four, so it is the one nested in the dynamic model.
> Ref: Wooldridge 6e §12.1–12.3, pp. 373–387 (serial correlation, quasi-differencing, FGLS); Class 7/8 deck regression-with-ar-errors.pdf
> Similar: Listas/lista-course-hard-2026-12.tex Q21

Q: Monthly temperatures $y_t$ are modelled as $y_t=\sum_{m=1}^{12}\delta_m D_{mt}+\phi_1y_{t-1}+\phi_2y_{t-2}+\varepsilon_t$, where $D_{mt}=1$ if month $t$ is calendar month $m$, with no separate intercept and a stationary AR part. Which statement is correct?
- Each $\delta_m$ is a month-specific intercept, not the mean of month $m$; the steady seasonal means $\mu_m$ solve $\mu_m=\delta_m+\phi_1\mu_{m-1}+\phi_2\mu_{m-2}$, months read cyclically
- Each $\delta_m$ equals the long-run mean temperature of month $m$, since the dummies absorb the seasonal pattern and the lags only describe deviations of each month from its own mean
- The model has a dummy-variable trap, since twelve dummies are collinear with the lags of $y_t$; one month must be dropped, and its $\delta_m$ becomes the intercept of the model
- The two lags already capture the annual cycle, since a stationary AR(2) can produce cycles, so the twelve $\delta_m$ are redundant and their joint test is expected to give a large p-value
<!-- YW5zOjA= -->
> A is right: taking expectations month by month gives $\mu_m=\delta_m+\phi_1\mu_{m-1}+\phi_2\mu_{m-2}$, so $\delta_m=\mu_m-\phi_1\mu_{m-1}-\phi_2\mu_{m-2}$; it equals the monthly mean only if $\phi_1=\phi_2=0$.
> B is wrong: that reading holds for a model written in deviations, $y_t-\mu_{m(t)}=\phi_1(y_{t-1}-\mu_{m(t-1)})+\dots$, not for dummies entered next to raw lags.
> C is wrong: the trap is twelve dummies plus an intercept, since the dummies sum to the constant; lags of $y_t$ are not an exact linear combination of the dummies.
> D is wrong: an AR(2) produces stochastic, damped cycles of varying phase, not a fixed calendar pattern, so deterministic seasonality still needs the dummies.
> Ref: Tsay 3e §2.4.4 and §2.8 (AR forecasting, seasonal models); Wooldridge 6e §7.3 (dummy-variable trap), §10.5, pp. 329–338 (seasonality)
> Similar: Listas/lista-exam-2025.tex Q2

## c8

Q: A stationary AR(1) $y_t=\alpha+\phi y_{t-1}+\varepsilon_t$, with $|\phi|<1$ and $\varepsilon_t$ iid $N(0,\sigma^2)$, has mean $\mu=\alpha/(1-\phi)$. With known parameters and data up to time $n$, which pair gives the $h$-step-ahead point forecast and its forecast-error variance?
- $\alpha+\phi^h y_n$ and $\sigma^2(1-\phi^{2h})/(1-\phi^2)$
- $\mu+\phi^h(y_n-\mu)$ and $\sigma^2(1-\phi^{h})/(1-\phi)$
- $\mu+\phi^h(y_n-\mu)$ and $\sigma^2(1-\phi^{2h})/(1-\phi^2)$
- $\alpha+\phi^h y_n$ and $\sigma^2(1-\phi^{h})/(1-\phi)$
<!-- YW5zOjI= -->
> C is right: iterating gives $y_{n+h}=\alpha(1+\phi+\dots+\phi^{h-1})+\phi^hy_n+\sum_{j=0}^{h-1}\phi^j\varepsilon_{n+h-j}$; the constant part is $\mu(1-\phi^h)$, so the forecast is $\mu+\phi^h(y_n-\mu)$, and the error variance is $\sigma^2\sum_{j=0}^{h-1}\phi^{2j}=\sigma^2(1-\phi^{2h})/(1-\phi^2)$, which rises to the unconditional variance $\sigma^2/(1-\phi^2)$.
> A and D are wrong in the forecast: the intercept enters once at each step, so it accumulates to $\alpha(1-\phi^h)/(1-\phi)$, not $\alpha$.
> B and D are wrong in the variance: the shocks enter with weights $\phi^j$, so their variances carry $\phi^{2j}$; the formula with $\phi^j$ sums the weights, not their squares, and for $0<\phi<1$ it overstates the variance at every $h\ge2$.
> Ref: Tsay 3e §2.4.4 (multistep forecasts of AR models); Class 8 page ar2-forecast.html
> Similar: Listas/lista-exam-2025.tex Q5

Q: For a log unemployment rate series, OLS of $y_t$ on a constant and $y_{t-1}$ gives $\hat\phi=0.96$ with standard error 0.02, so the Dickey–Fuller statistic is −2.0 against a 5% critical value of −2.86. Under a flat prior and Gaussian errors, the posterior of $\phi$ is about $N(0.96,\,0.02^2)$. Which reading is correct?
- The posterior must also be skewed to the left like the Dickey–Fuller law, so it puts far more than 2% on a unit root or above, which agrees with the test's failure to reject at 5%
- The test does not reject a unit root, yet the posterior puts only about 2% on one or above; the posterior conditions on the data, the test on the law of the estimate under a unit root
- The test rejects a unit root, since −2.0 lies below the normal 5% critical value of −1.645, and the posterior agrees with it, since it puts little probability on values of one or above
- The comparison is void, since a flat prior gives the single value one zero posterior probability, so any posterior statement about a unit root is zero by construction, whatever the data
<!-- YW5zOjE= -->
> B is right: −2.0 is above −2.86, so the test cannot reject; the posterior probability of $\phi\ge1$ is $P(Z\ge2)\approx0.02$. The two answer different questions: the test asks how unusual $\hat\phi$ would be if $\phi=1$, where its sampling law is skewed to the left, while the flat-prior posterior is a function of the likelihood, which is Gaussian in $\phi$ whether or not $\phi=1$ (Sims and Uhlig).
> A is wrong: the skewness is in the sampling distribution of $\hat\phi$ given $\phi=1$; the likelihood, and hence the flat-prior posterior, is symmetric around $\hat\phi$.
> C is wrong: under a unit root the t statistic is not normal; the normal value rejects a true unit root far too often.
> D is wrong: the relevant event is $\phi\ge1$, which has positive posterior probability; a point null would need a prior with a point mass at one.
> Ref: Greenberg (2008) §10.1 (Bayesian AR models); Tsay 3e §2.7 (unit roots, the Dickey–Fuller test); Class 7/8 deck NelsonPlosser-BayesianAnalysis.pdf
> Similar: Listas/lista-final-mock-A-2026-12.tex Q5

Q: Monthly data are forecast far ahead with two models: the airline model $(1-B)(1-B^{12})y_t=(1-\theta B)(1-\Theta B^{12})a_t$, and a dynamic linear model with a local linear trend plus a full set of seasonal harmonics of period 12. Which statement about their long-horizon point forecasts is correct?
- Both forecast functions are a straight line plus a pattern that repeats every 12 months; they differ in how the level, the slope and the seasonal pattern are estimated and updated
- The airline forecasts revert to a constant mean, since both MA factors are invertible, while the DLM forecasts follow a straight line plus a seasonal pattern that repeats every 12 months
- The airline forecasts repeat the last 12 months with no trend, since the seasonal difference removes any slope, while the DLM forecasts keep a straight line with no seasonal pattern
- Both forecast functions flatten to a constant after one year, since every state in the DLM and every difference in the airline model carries information only about the next 12 months
<!-- YW5zOjA= -->
> A is right: beyond 13 steps the MA terms drop out and the forecasts solve $(1-B)(1-B^{12})\hat y(h)=0$, so $\hat y(h)-\hat y(h-12)$ is a constant: a fixed 12-month pattern on a straight line. The DLM's forecast function is the trend line plus the sum of the harmonics, also a line plus a period-12 pattern; the two differ in estimation and updating, not in shape.
> B is wrong: invertibility of the MA part says nothing about mean reversion; the two differences make the level nonstationary, so there is no constant mean to revert to.
> C is wrong: the regular difference times the seasonal difference leaves a slope in the forecasts, and a DLM with seasonal harmonics forecasts a seasonal pattern.
> D is wrong: neither model's forecasts flatten; both keep the trend and the seasonal pattern indefinitely, with widening intervals.
> Ref: Tsay 3e §2.8.1–2.8.2 (seasonal differencing, the airline model); West & Harrison (1997) Ch. 7–8 (trend and Fourier-form seasonal DLMs); Class 8 decks seasonal.pdf, era5_global_temperature.pdf
> Similar: Listas/lista-final-mock-B-2026-12.tex Q2

Q: A GARCH(1,1), $\sigma_t^2=\omega+\alpha a_{t-1}^2+\beta\sigma_{t-1}^2$, fitted to daily returns with Student-t errors gives $\hat\alpha=0.07$, $\hat\beta=0.91$, a small positive $\hat\omega$ and about 6 degrees of freedom. Which reading is correct?
- The ARCH coefficient 0.07 measures persistence and the GARCH coefficient 0.91 the reaction to news, so one large return moves tomorrow's variance a lot but its effect dies out in days
- Because the two coefficients sum to almost one, the unconditional variance does not exist, so long-horizon variance forecasts grow without bound, as they would for a random walk
- The 6 degrees of freedom imply that the returns have infinite variance, so the GARCH equation describes only the scale of the returns, not their actual conditional variance
- Persistence is 0.98, so variance forecasts return only slowly to the unconditional level, omega over one minus 0.98, and the t errors add tails beyond those the GARCH dynamics create
<!-- YW5zOjM= -->
> D is right: the $h$-step variance forecast is $\bar\sigma^2+(\alpha+\beta)^{h-1}(\sigma^2_{t+1}-\bar\sigma^2)$ with $\bar\sigma^2=\omega/(1-\alpha-\beta)$, so a gap closes at rate 0.98 a day; a GARCH with normal errors already has fat unconditional tails, and t errors make even the conditional distribution fat-tailed.
> A is wrong: the roles are swapped; $\alpha$ is the reaction to the latest squared shock and $\alpha+\beta$ the persistence.
> B is wrong: the unconditional variance exists whenever $\alpha+\beta<1$; forecasts grow without bound only in the integrated case $\alpha+\beta=1$ with $\omega>0$.
> C is wrong: a Student-t has a finite variance for more than 2 degrees of freedom (finite kurtosis above 4); with 6 the conditional variance is well defined.
> Ref: Tsay 3e §3.5 (GARCH, unconditional variance, multistep forecasts), §3.16 (kurtosis of GARCH models); Class 8 deck bayes-garch.pdf and page garchmodeling.html
> Similar: Listas/lista-final-mock-B-2026-12.tex Q5

## c9

Q: A VAR(1) for $y_t=(\text{growth}_t,\text{inflation}_t)'$ is $y_t=c+\Phi y_{t-1}+u_t$; the estimated $\Phi$ has first row (0.5, 0) and second row (0.3, 0.4), and the two residuals are correlated. Which statement is correct?
- Growth does not Granger-cause inflation, since the matrix has a zero entry, so the response of inflation to a growth shock is zero at every horizon and under either ordering
- Inflation does not Granger-cause growth, so under either Cholesky ordering the orthogonalized response of growth to an inflation shock is zero at every horizon, on impact too
- Inflation does not Granger-cause growth, and the eigenvalues of this lower-triangular matrix are its diagonal entries 0.5 and 0.4, so the VAR is stable and every shock dies out
- Growth Granger-causes inflation, but the VAR is not stable, since stability requires the sum of all entries of the matrix, here 1.2, to stay below one, as for a univariate AR
<!-- YW5zOjI= -->
> C is right: the growth equation has a zero coefficient on lagged inflation, so inflation does not help predict growth; a triangular matrix has its diagonal as eigenvalues, both inside the unit circle, so the VAR is stable.
> A is wrong: the zero is in the growth equation (row 1, column 2), so it is inflation that does not Granger-cause growth; growth does predict inflation, through the 0.3.
> B is wrong: the reduced-form response of growth to an inflation innovation is zero, since the powers of a lower-triangular matrix stay lower triangular, but with correlated residuals and inflation ordered first the orthogonalized inflation shock moves growth on impact and afterwards.
> D is wrong: stability depends on the eigenvalues of $\Phi$, not on the sum of its entries; the sum-of-coefficients rule applies to the lags of a single AR equation.
> Ref: Tsay 3e §8.2 (VAR stationarity, Granger causality, impulse responses); Class 9 decks varlecture.pdf (slides 3–4, 8), tvpbvar.pdf (slides 3–7)
> Similar: Listas/lista-final-mock-B-2026-12.tex Q3

Q: A one-factor stochastic volatility model for daily returns of several stocks, $y_{it}=\lambda_i f_t+e_{it}$, has constant loadings $\lambda_i$, a factor variance $v_t$ and idiosyncratic variances $u_{it}$ that follow SV processes, and is fitted by MCMC. Which statement about the correlation between stocks $i$ and $k$ is correct?
- It is constant over time, since the loadings $\lambda_i$ are constant, so a sample correlation that rises in crises proves that the one-factor model is wrong for these stocks
- Its sign is that of $\lambda_i\lambda_k$ at every date; its posterior mean comes from computing the correlation in each draw and averaging, not from plugging posterior means into the formula
- It can change sign in crises, since $v_t$ and $u_{it}$ move separately, and its posterior mean equals the correlation computed at the posterior means of $\lambda_i$, $\lambda_k$, $v_t$ and $u_{it}$
- It equals $\lambda_i\lambda_k v_t$ at each date, the covariance of the two returns, since factor models standardize returns, so the posterior mean of that product is the mean correlation
<!-- YW5zOjE= -->
> B is right: $\rho_{ikt}=\lambda_i\lambda_kv_t/\sqrt{(\lambda_i^2v_t+u_{it})(\lambda_k^2v_t+u_{kt})}$, whose denominator is positive, so the sign never changes; it is a nonlinear function of the parameters, so by Jensen its posterior mean differs from its value at the posterior means.
> A is wrong: the correlation moves with $v_t$ relative to $u_{it}$ and $u_{kt}$; when the factor variance rises, all correlations rise in absolute value, as in crises.
> C is wrong: the sign is fixed by the loadings, and plugging in posterior means is exactly the shortcut Jensen's inequality rules out.
> D is wrong: $\lambda_i\lambda_kv_t$ is the covariance; the returns are not standardized, so the correlation divides it by the two standard deviations.
> Ref: Tsay 3e §9.5, p. 490 (factor analysis, communality); Class 9 deck ibov10_slides.pdf (FSV on ten Ibovespa stocks, slides 11–29)
> Similar: Listas/lista-course-hard-2026-12.tex Q30
