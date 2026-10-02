<!-- source: ASTAM_FS.pdf | mistral ocr | tables inlined -->

# ASTAM_FS

<!-- page 0 -->

ACTEX Learning
Exam ASTAM
Formula &amp; Review Sheet
(updated 08/17/2023)
a/s/m

# A. SEVERITY MODELS

## A1. SEVERITY DISTRIBUTIONS

[tbl-0.md](tbl-0.md)

## A2. SCALING &amp; TRANSFORMATION

**Scaling:** $Y = cX$ → $F_Y(y) = F_X\left(\frac{y}{c}\right)$

**Transformation:** $Y = g(X)$ → $F_Y(y) = F_X\left(g^{-1}(y)\right)$ If $g$ is monotonically increasing.<br/>→ $F_Y(y) = S_X\left(g^{-1}(y)\right)$ If $g$ is monotonically decreasing.

## A3. MIXING &amp; SPLICING

**Mixture:** $f_X(x) = w_1 f_2(x) + w_2 f_2(x) + \cdots + w_k f_k(x)$<br/>Where $w_1 + w_2 + \cdots + w_k = 1$.

**Splices:** $f_X(x) = \begin{cases} w_1 f_1(x), &amp; x_0 \le x &lt; x_1 \\ w_2 f_2(x), &amp; x_1 \le x &lt; x_2 \\ \cdots \\ w_k f_k(x), &amp; x_{k-1} \le x &lt; x_k \end{cases}$

Where $w_1 + w_2 + \cdots + w_k = 1$.

Need Help? Email support@actuarialuniversity.com
Copyright © ArchiMedia Advantage Inc. All Rights Reserved

---

<!-- page 1 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 2

# A4. TAILS &amp; LIMITING DISTRIBUTIONS

Limit of ratio of two survival functions:
$$
\lim_{x \to \infty} \frac{S_1(x)}{S_2(x)} = \lim_{x \to \infty} \frac{f_1(x)}{f_2(x)}
$$

Limit of hazard rate function:
$$
\lim_{x \to \infty} h(x) = \lim_{x \to \infty} \frac{f(x)}{S(x)}
$$

Limit of mean excess loss function:
$$
\lim_{d \to \infty} e_X(d) = \lim_{d \to \infty} \frac{f_2^\infty S(x)dx}{S(d)} = \lim_{d \to \infty} \frac{1}{h(d)}
$$

Equilibrium distribution:
$$
f_e(x) = \frac{S(x)}{E[X]} \quad \rightarrow \quad E[X_e] = \frac{E[X^2]}{2E[X]}
$$

# A5. PAYMENT PER LOSS

[tbl-1.md](tbl-1.md)

Loss elimination ratio:
$$
\mathrm{LER} = 1 - \frac{E\left[Y^L\right]}{E[X]}
$$

Increased limits factor:
$$
\mathrm{ILF}(u) = \frac{E[X \wedge u]}{E[X \wedge b]}
$$

Where $b$ is the basic limit.

Indicated deductible relativity:
$$
\mathrm{IDR}(d) = \frac{E[X] - E[X \wedge d]}{E[X] - E[X \wedge b]}
$$

Where $b$ is the basic deductible.

# A6. PAYMENT PER PAYMENT

Payment per payment
$$
Y^P = Y^L |X &gt; d
$$
$$
\longrightarrow
$$
$$
E[Y^P] = \frac{E\left[Y^L\right]}{P_t(X &gt; d)}
$$

[tbl-2.md](tbl-2.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 2 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 3

# A7. EXTREME VALUE DISTRIBUTIONS

Generalized Extreme Value Distribution (GEV):

$$
H _ {\xi} (x) = \left\{ \begin{array}{l l} \exp \left(- (1 + \xi x) ^ {- \frac {1}{\xi}}\right), &amp; \xi \neq 0,   \xi x &gt; - 1, \\ \exp \left(- e ^ {- x}\right), &amp; \xi = 0. \end{array} \right.
$$

GEV with location and scale parameter:

$$
H _ {\xi , \mu , \theta} (x) = \left\{ \begin{array}{l l} \exp \left(- \left(1 + \xi \left(\frac {x - \mu}{\theta}\right)\right) ^ {- 1 / \xi}\right) &amp; \xi \neq 0,   \xi \left(\frac {x - \mu}{\theta}\right) &gt; - 1 \\ \exp \left(- e ^ {- (x - \mu) / \theta}\right) &amp; \xi = 0 \end{array} \right.
$$

Fréchet distribution

$$
F (x) = \exp \left(- \left(1 + \xi \left(\frac {x - \mu}{\theta}\right)\right) ^ {- 1 / \xi}\right), \quad \xi &gt; 0 \text { and } x &gt; \mu - \frac {\theta}{\xi}
$$

Gumbel Distribution:

$$
F (x) = \exp \left(- \exp \left(- \frac {x - \mu}{\theta}\right)\right)
$$

Weibull EV distribution:

$$
F (x) = \exp \left(- \left(1 + \xi \left(\frac {x - \mu}{\theta}\right)\right) ^ {- 1 / \xi}\right), \quad \xi &lt; 0 \text { and } x &lt; \mu - \frac {\theta}{\xi}
$$

$F_{X}(x)$  is in the MDA of  $H_{\xi}$  if and only if  $\lim_{n\to \infty}nS(c_nx + d_n) = -\ln H_\xi (x) = \left\{ \begin{array}{ll}(1 + \xi x)^{-1 / \xi} &amp; \xi \neq 0\\ e^{-x} &amp; \xi = 0 \end{array} \right.$

Generalized Pareto Distribution (GPD):

$$
G _ {\xi , \beta} (x) = \left\{ \begin{array}{l l} 1 - (1 + \xi x / \beta) ^ {- 1 / \xi} &amp; \xi \neq 0 \quad \text { where } \quad \beta &gt; 0,   x \geq 0 \text { for } \xi \geq 0, \\ 1 - e ^ {- x / \beta} &amp; \xi = 0 \quad \text { and } 0 \leq x \leq - \beta / \xi \text { for } \xi &lt; 0 \end{array} \right.
$$

Relationship:

$$
G _ {\xi , \beta} (x) = 1 + \ln H _ {\xi} (x / \beta)
$$

Mean excess loss for GPD:

$$
e _ {X} (d) = \left\{ \begin{array}{l l} \frac {\beta + \xi d}{1 - \xi}, &amp; \text { for } 0 &lt; \xi &lt; 1 \\ \beta , &amp; \text { for } \xi = 0 \\ \infty , &amp; \text { for } \xi \geq 1 \end{array} \right.
$$

Value-at-Risk (VaR):

$$
Q _ {\alpha} = d + \frac {\beta}{\xi} \left(\left(\frac {S _ {X} (d)}{1 - \alpha}\right) ^ {\xi} - 1\right)
$$

Expected Shortfall:

$$
\mathrm {E S} _ {\alpha} = Q _ {\alpha} + e _ {X} \left(Q _ {\alpha}\right) = Q _ {\alpha} + \frac {\beta + \xi \left(Q _ {\alpha} - d\right)}{1 - \xi} = \frac {Q _ {\alpha} + \beta - \xi d}{1 - \xi}
$$

Hill estimator:

$$
\hat {\alpha} _ {j} ^ {H} = \left(\sum_ {k = j} ^ {n} \frac {\ln x _ {(k)}}{n - j + 1} - \ln x _ {(j)}\right) ^ {- 1}
$$

Hill estimate of survival function:

$$
\hat {S} ^ {H} (x) = \frac {n - j}{n} \left(\frac {x}{x _ {(j)}}\right) ^ {- \hat {\alpha} _ {j} ^ {H}}
$$

# B. FREQUENCY MODELS

# B1. FREQUENCY DISTRIBUTIONS

[tbl-3.md](tbl-3.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 3 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 4

# B2. MODIFIED DISTRIBUTIONS

The (a,b,0) class:  $\operatorname{Pr}\left(N^{L} = n\right) = p_{n}$  Poisson, Binomial, Negative Binomial, and Geometric distributions.

The (a,b,1) class:  $p_n^T = \frac{p_n}{1 - p_0}$  Zero-truncated distributions.

$p_n^M = \left(1 - p_0^M\right)\left(\frac{p_n}{1 - p_0}\right)$  Zero-modified distributions.

# B3. NUMBER OF PAYMENTS

Probability of payment:  $v = \operatorname{Pr}(X &gt; d)$

[tbl-4.md](tbl-4.md)

For modified distributions:  $1 - p_0^{M*} = \left(1 - p_0^M\right)\left(\frac{1 - p_0^*}{1 - p_0}\right)$

Asterisks indicate distributions with revised parameters.

# C. AGGREGATE MODELS

# C1. AGGREGATE LOSSES

Aggregate losses:  $S^L = X_1 + X_2 + \dots + X_{N^L}$

Mean:  $E\left[S^L\right] = E\left[N^L\right]E[X]$

Variance:  $\operatorname{Var}\left(S^L\right) = E\left[N^L\right]\operatorname{Var}(X) + \operatorname{Var}\left(N^L\right)E[X]^2$

Probability:  $\operatorname{Pr}\left(S^L \leq k\right) = \sum_{n=0}^{\infty} \operatorname{Pr}\left(N^L = n\right) \operatorname{Pr}\left(X_1 + \dots + X_n \leq k\right)$

# C2. AGGREGATE PAYMENTS

Aggregate Payments:  $S^P = Y_1^L + Y_2^L + \dots + Y_{N^L}^L$  $S^P = Y_1^P + Y_2^P + \dots + Y_{N^P}^P$

Mean:  $E\left[S^{P}\right] = E\left[N^{L}\right]E\left[Y^{L}\right]$  $E\left[S^{P}\right] = E\left[N^{P}\right]E\left[Y^{P}\right]$

Variance:  $\operatorname{Var}\left(S^L\right) = E\left[N^L\right]\operatorname{Var}\left(Y^L\right) + \operatorname{Var}\left(N^L\right)E\left[Y^L\right]^2$

$$
\operatorname {V a r} \left(S ^ {P}\right) = E \left[ N ^ {P} \right] \operatorname {V a r} \left(Y ^ {P}\right) + \operatorname {V a r} \left(N ^ {P}\right) E \left[ Y ^ {P} \right] ^ {2}
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 4 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 5

Probability:
$$
\Pr \left(S ^ {P} \leq k\right) = \sum_ {n = 0} ^ {\infty} \Pr \left(N ^ {L} = n\right) \Pr \left(Y _ {1} ^ {L} + \dots + Y _ {n} ^ {L} \leq k\right)
$$
$$
\Pr \left(S ^ {P} \leq k\right) = \sum_ {n = 0} ^ {\infty} \Pr \left(N ^ {P} = n\right) \Pr \left(Y _ {1} ^ {P} + \dots + Y _ {n} ^ {P} \leq k\right)
$$

# C3. AGGREGATE DEDUCTIBLE

Aggregate deductible:  $d^{s}$

Aggregate payments:
$$
S ^ {P} = \left\{ \begin{array}{l l} 0, &amp; S ^ {L} &lt;   d ^ {s} \\ S ^ {L} - d ^ {s}, &amp; S ^ {L} \geq d ^ {s} \end{array} \right. \to E \left[ S ^ {P} \right] = E \left[ S ^ {L} \right] - E \left[ S ^ {L} \wedge d ^ {S} \right]
$$

# C4. DISCRETIZING

Method of rounding:
$$
f _ {0} = \Pr \left(X &lt;   \frac {h}{2}\right) = F _ {X} \left(\frac {h}{2} - 0\right)
$$
$$
f _ {j} = \Pr \left(j h - \frac {h}{2} \leq X &lt;   j h + \frac {h}{2}\right) = F _ {X} \left(j h + \frac {h}{2} - 0\right) - F _ {X} \left(j h - \frac {h}{2} - 0\right) \text{ for } j = 1, 2, \dots
$$

Method of Mean Preserving:  $f_{0} = 1 - \frac{E[X \wedge h]}{h}$

$$
f _ {i} = \frac {2 E [ X \wedge i h ] - E [ X \wedge (i - 1) h ] - E [ X \wedge (i + 1) h ]}{h} \text{ for } j = 1, 2, \dots
$$

# D. MAXIMUM LIKELIHOOD ESTIMATION

# D1. MLE WITH COMPLETE DATA

For distributions that belong to the exponential family:
1. Determine  $L(\theta)$ .
2. Apply natural logarithm, obtain  $l(\theta) = \log L(\theta)$ .
3. Take the first derivative with respect to the parameter, obtain  $l^{\prime}(\theta)$
4. Set  $l'(\theta) = 0$ , obtain  $\hat{\theta}$ , which is the MLE.

[tbl-5.md](tbl-5.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 5 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 6

# D2. MLE WITH INCOMPLETE DATA

[tbl-6.md](tbl-6.md)

# D3. VARIANCE OF MLE

[tbl-7.md](tbl-7.md)

Inverting a matrix: $\begin{pmatrix} a_{11} &amp; a_{12} \\ a_{21} &amp; a_{22} \end{pmatrix}^{-1} = \frac{1}{a_{11}a_{22} - a_{12}a_{21}} \begin{pmatrix} a_{22} &amp; -a_{12} \\ -a_{21} &amp; a_{11} \end{pmatrix}$

Normal CI for $\theta$: $\hat{\theta} \pm z\sqrt{\widehat{\operatorname{Var}}(\hat{\theta})}$

Where $\widehat{\operatorname{Var}}(\hat{\theta})$ is an estimate of $\operatorname{Var}(\hat{\theta})$.

# D4. DELTA METHOD

[tbl-8.md](tbl-8.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 6 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 7

# E. MODEL SELECTION

## E1. D(X) PLOTS &amp; P-P PLOTS

D(x) plots:  $x$  on the x axis.  $F_{n}(x)$  is the empirical distribution function.
$D(x) = F_{n}(x) - F^{*}(x)$  on the y axis.  $F^{*}(x)$  is the fitted distribution function.

p-p plots:  $F_{n}(x)$  on the x axis.  $F^{*}(x)$  on the y axis.

## E2. KOLMOGOROV-SMIRNOV TEST

Null hypothesis: The parametric model fits its data well

Test statistic:  $D = \max D_{j}$  where  $D_{j} = \max \left( \left| F^{*}(x_{j}) - \frac{j}{n} \right|, \left| F^{*}(x_{j}) - \frac{j + 1}{n} \right| \right)$  $F^{*}$  is the fitted CDF.

1-tailed test. Reject  $H_0$  if  $D &gt; c$ .

## E3. CHI-SQUARE TEST

Null hypothesis: The parametric model fits its data well / The mean is the same across categories

Suppose there are k categories:  $O_{i}$  is the observed value for category i.

Test statistic:  $Q = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i} \sim \chi^2(k - 1)$  $E_i$  is the expected value for category i.

1-tailed test. Reject  $H_0$  if  $Q &gt; c$ .

Suppose there are  $k_{1} \times k_{2}$  categories:

Test statistic:  $Q = \sum_{j=1}^{k_2} \sum_{i=1}^{k_1} \frac{(o_{ij} - E_{ij})^2}{E_{ij}} \sim \chi^2((k_1 - 1)(k_2 - 1))$

1-tailed test. Reject  $H_0$  if  $Q &gt; c$ .

Note: Subtract additional 1 degree of freedom for each parameter fitted from the data.

## E4. LIKELIHOOD RATIO TEST

$H_0: \theta = \theta_0$  vs  $H_1: \theta \neq \theta_0$

$R = \frac{L(X|\theta_0)}{L(X|\theta_1)}$  Where  $\theta_{1}$  can be the maximum likelihood estimate of  $\theta$

Test Statistic  $-2\log R\sim \chi^2 (1)$  The DOF depends on the number of parameters specified in  $H_0$  and  $H_{1}$

1-tailed test. Reject  $H_0$  if test statistic  $&gt;c$ .

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 7 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 8

# E5. SBC &amp; AIC

Schwartz Bayesian Criterion: $$\log L - \frac{r}{2} \log n$$ $r$ is the number of parameters in the model.

Akaike Information Criterion: $$\log L - r$$

Note: The model with higher SBC/AIC is better.

# F. CREDIBILITY

## F1. BAYESIAN CREDIBILITY

Observations: $\vec{X} = \{X_{1} = x_{1},\ldots ,X_{n} = x_{n}\}$

Prior pmf: $\operatorname{Pr}(\theta = k)$ if $\theta$ is discrete.

Prior pdf: $f(\theta = k)$ if $\theta$ is continuous.

Posterior pmf/pdf

[tbl-9.md](tbl-9.md)

Predictive Probability $\operatorname{Pr}\left(X_{n+1} \leq x \mid \vec{X}\right) = \sum \operatorname{Pr}(X \leq x \mid \theta = k) \operatorname{Pr}(\theta = k \mid \vec{X})$ If $\theta$ is discrete.

$\operatorname{Pr}\left(X_{n+1} \leq x \mid \vec{X}\right) = \int \operatorname{Pr}(X \leq x \mid \theta = k) f(\theta = k \mid \vec{X}) \, dk$ If $\theta$ is continuous.

Bayesian Premium $E\left[X_{n + 1}\mid \vec{X}\right] = \sum E[X\mid \theta = k]\operatorname *{Pr}(\theta = k\mid \vec{X})$ If $\theta$ is discrete.

$E\left[X_{n + 1}\mid \vec{X}\right] = \int E[X\mid \theta = k]f(\theta = k\mid \vec{X})dk$ If $\theta$ is continuous.

[tbl-10.md](tbl-10.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 8 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 9

# F2. BÜHLMANN CREDIBILITY

Expected Value of Hypothetical Mean: $\mu = E[E[X|\theta]]$

Expected Value of Process Variance: $v = E[Var(X|\theta)]$

Variance of Hypothetical Mean: $a = Var(E[X|\theta])$

Credibility Factor: $Z = \frac{n}{n + \frac{\bar{v}}{a}}$

Bühlmann Premium: $E\left[X_{n + 1}\bigg|\overrightarrow{X}\right] = Z\bar{X} + (1 - Z)\mu$

Note: The Bühlmann estimate is a linear approximation of the Bayesian estimate. If the Bayesian estimate is a linear function of the sample mean, then the Bühlmann estimate is equal to the Bayesian estimate.

# F3. NON-PARAMETRIC EMPIRICAL BAYES CREDIBILITY

Equal Sample Size: $\hat{X}_i = \frac{\sum_{j=1}^{n} X_{ij}}{n}$

$$
\hat {\mu} = \frac {\sum_ {i = 1} ^ {r} \sum_ {j = 1} ^ {n} X _ {i j}}{r n} \qquad \hat {v} = \frac {\sum_ {i = 1} ^ {r} \sum_ {j = 1} ^ {n} \left(X _ {i j} - \hat {X} _ {i}\right) ^ {2}}{r (n - 1)} \qquad \hat {a} = \frac {\sum_ {i = 1} ^ {r} \left(\hat {X} _ {i} - \hat {\mu}\right) ^ {2}}{r - 1} - \frac {\hat {v}}{n}
$$

Credibility factor: $Z = \frac{n}{n + \frac{\hat{v}}{\hat{a}}}$

Credibility premium: $Z\bar{X}_i + (1 - Z)\hat{\mu}$

Unequal Sample Size: $\hat{X}_i = \frac{\sum_{j=1}^{n_i} m_{ij} X_{ij}}{m_i}$

$$
\hat {\mu} = \frac {\sum_ {i = 1} ^ {r} \sum_ {j = 1} ^ {n _ {i}} m _ {i j} X _ {i j}}{m} \qquad \hat {v} = \frac {\sum_ {i = 1} ^ {r} \sum_ {j = 1} ^ {n _ {i}} m _ {i j} \left(X _ {i j} - \hat {X} _ {i}\right) ^ {2}}{\sum_ {i = 1} ^ {r} (n _ {i} - 1)} \quad \hat {a} = \frac {\sum_ {i = 1} ^ {r} m _ {i} \left(\hat {X} _ {i} - \hat {\mu}\right) ^ {2} - \hat {v} (r - 1)}{m - \frac {1}{m} \sum_ {i = 1} ^ {r} m _ {i} ^ {2}}
$$

Credibility factor: $Z = \frac{m_i}{m_i + \frac{\hat{v}}{\hat{a}}}$

Credibility premium: $Z\bar{X}_i + (1 - Z)\hat{\mu}$

# F4. SEMI-PARAMETRIC EMPIRICAL BAYES CREDIBILITY

Poisson Model: $\hat{\mu} = \bar{X}$ $\hat{v} = \bar{X}$ $\hat{a} = S^2 - \hat{v}$

Credibility factor: $Z = \frac{n}{n + \frac{\hat{v}}{\hat{a}}}$

Credibility premium: $Z\bar{X}_i + (1 - Z)\hat{\mu}$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 9 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 10

# G. RATEMAKING &amp; LOSS RESERVING

# G1. LOSS RESERVING METHODS

[tbl-11.md](tbl-11.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 10 -->

ACTEX Learning
a/s/m
Exam ASTAM
Page 11

# G2. PRICING FORMULA

General formula: Premium = Losses + Loss adjustment expenses
+ Fixed Expenses + Variable Expenses + Profit

Premium: $P = L + LAE + F + (V + Q)P$ → $P = \frac{L + LAE + F}{1 - V - Q}$

Permissible loss ratio: $R = 1 - V - Q$ → $P = \frac{L + LAE + F}{R}$

Adjustments to data: Premium at current rates = Earned premium × $\frac{\text{Current rate level}}{\text{Historical average rate level}}$

Ultimate losses = Reported losses × Development factor

Trended losses = Reported losses × Trend factor

# G3. OVERALL RATE INDICATION

[tbl-12.md](tbl-12.md)

# G4. RISK CLASSIFICATION

Loss cost method: Indicated differential$_{i} = \frac{\text{Loss cost}_{i}}{\text{Loss cost}_{\text{base}}}$

Loss ratio method: Indicated differential$_{i} = \text{Existing differential}_{i} \times \frac{\text{Loss ratio}_{i}}{\text{Loss ratio}_{\text{base}}}$

Balancing back: Indicated overall rate = Current base rate × (1 + Indicated overall rate change)

Balance Back Factor = $\frac{\text{Average existing differential}}{\text{Average indicated differential}}$

Indicated rate$_{i} = \text{Indicated overall rate} \times \text{Balance Back Factor} \times \text{Indicated differential}_{i}$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com