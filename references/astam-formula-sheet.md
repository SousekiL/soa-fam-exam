<!-- source: astam formula sheet.pdf | mistral ocr | tables inlined -->

# astam formula sheet

<!-- page 0 -->

coachingactuaries

ASTAM

Updated 10/02/25

Note: Formulas marked with * will be provided on the exam.

## Severity &amp; Aggregate Models

### Mixtures

#### Special Mixtures

If $(N \mid \lambda) \sim$ Poisson $(\lambda)$
where $\Lambda \sim$ Gamma $(\alpha, \theta)$,
then $N \sim$ Neg. Binomial $(\alpha, \theta)$.

If $(X \mid \theta) \sim$ Normal $(\theta, v)$
where $\Theta \sim$ Normal $(\mu, a)$,
then $X \sim$ Normal $(\mu, v + a)$.

If $(X \mid q) \sim$ Bernoulli $(q)$
where $Q \sim$ Beta $(a, b)$,
then $X \sim$ Bernoulli $\left(\frac{a}{a + b}\right)$.

### Splices

Note: The coefficients may not sum to 1.

To determine the coefficients:
- Integrate/sum probability function and equate to 1
- Equate PDF at splicing point if PDF is continuous

### Frailty Models

$$
\mathrm{h}(\mathrm{x} \mid \Lambda) = \Lambda \cdot \mathrm{a}(\mathrm{x})
$$

$$
\begin{array}{l}
S(x) = M_{\Lambda}[-A(x)], \text{ where } A(x) = \\
\int_{-\infty}^{x} a(t) \, dt
\end{array}
$$

### Extreme Value Theory

#### Tail Weight

1. Fewer positive raw moments $\Rightarrow$ heavier tail
2. If $\lim_{x \to \infty} \frac{S_1(x)}{S_2(x)} = \infty$ or $\lim_{x \to \infty} \frac{f_1(x)}{f_2(x)} = \infty$, then numerator has a heavier tail.
3. $h(x) \downarrow$ as $x \uparrow \Rightarrow$ heavy tail
4. $e(d) \uparrow$ as $d \uparrow \Rightarrow$ heavy tail

### Block Maxima Approach

Generalized Extreme Value (GEV)

#### Distribution:

- Gumbel: $\xi = 0$
- Fréchet: $\xi &gt; 0$
- Weibull EV: $\xi &lt; 0$

X's distribution is in the MDA of the GEV distribution if and only if

$$
\lim_{n \to \infty} n \cdot S_{X}(c_{n}x + d_{n}) = \begin{cases}
(1 + \xi x)^{-\frac{1}{\xi}}, &amp; \xi \neq 0 \\
e^{-x}, &amp; \xi = 0
\end{cases}
$$

#### Considerations when estimating GEV parameters:

- Fewer but larger blocks
- More volatile estimates
- Block maxima more likely in the tail
- More but smaller blocks
- More stable estimates
- Block maxima less likely in the tail

### Points Over Threshold (POT) Approach

Generalized Pareto Distribution (GPD):

For $X \sim$ GPD $(\xi, \beta)$ where $\xi &lt; 1$, $E[X] = \frac{\beta}{1 - \xi}$

#### Empirical Mean Excess Loss:

$$
\bar{e}(d) = \frac{\sum_{x_k &gt; d} x_k}{n_d} - d
$$

#### Risk Measures:

$$
\Pr(X &gt; x) = S_{X}(d) \cdot S_{Y}(x - d)
$$

$$
Q_{\alpha}(X) = \begin{cases}
d + \frac{\beta}{\xi} \left[ \left[ \frac{S_{X}(d)}{1 - \alpha} \right]^{1/2} - 1 \right], &amp; \xi \neq 0 \\
d + \beta \ln \left[ \frac{S_{X}(d)}{1 - \alpha} \right], &amp; \xi = 0
\end{cases}
$$

$$
ES_{\alpha} = \frac{Q_{\alpha}(X) + \beta - \xi d}{1 - \xi}
$$

#### The Hill Estimator:

$$
\tilde{\alpha}_{j}^{H} = \left( \frac{\sum_{k=j}^{n} \ln x_{(k)}}{n - j + 1} - \ln x_{(j)} \right)^{-1}
$$

$$
\tilde{S}^{H}(x) = \frac{n - j}{n} \left( \frac{x}{x_{(j)}} \right)^{-\tilde{\alpha}_{j}^{H}}
$$

### Relationship Between GEV and GPD

$$
G_{\xi, \beta}(y) = 1 + \ln H_{\xi} \left( \frac{y}{\beta} \right)
$$

If $e_{X}(d)$ has a positive slope, then $0 &lt; \xi &lt; 1$,
- X is in Fréchet MDA, and
- excess loss follows Pareto distribution.

If $e_{X}(d)$ has a slope of 0, then $\xi = 0$,
- X is in Gumbel MDA, and
- excess loss follows exponential distribution.

If $e_{X}(d)$ has a negative slope, then $\xi &lt; 0$,
- X is in Weibull EV MDA, and
- excess loss follows beta distribution.

### Misc. Topics on Aggregate Models

#### Moment and Probability Generating Functions

MGF: $M_X(z) = E[e^{zX}]$

$$
M_{X}^{(n)}(0) = E[X^n]
$$

PGF: $P_{X}(z) = E[z^{X}]$

$$
P_{X}^{(n)}(0) = \Pr(X = n) \cdot n!
$$

$$
P_{X}^{(n)}(1) = E[X(X - 1) \dots (X - n + 1)]
$$

#### Sum of $n$ independent random variables

$$
M_{S_n}(z) = \prod_{i=1}^{n} M_{X_i}(z), \quad P_{S_n}(z) = \prod_{i=1}^{n} P_{X_i}(z)
$$

#### Sum of $n$ i.i.d. random variables

$$
M_{S_n}(z) = [M_X(z)]^n, \quad P_{S_n}(z) = [P_X(z)]^n
$$

#### Compound models

$$
M_S(z) = P_N[M_X(z)], \quad P_S(z) = P_N[P_X(z)]
$$

#### Impact of Deductibles on Claim Frequency

For $v = \Pr(X &gt; d)$

[tbl-0.md](tbl-0.md)

#### Sum of Compound Poisson Models

The sum of independent compound Poisson models is also a compound Poisson model, with

- Frequency = Sum of individual frequencies
- Severity = Mixture of individual severities

### Discretization

Let Y be the discretized version of X, and h be the span.

#### Method of Rounding:

$$
\Pr(Y = y) = \Pr(y - 0.5h &lt; X \leq y + 0.5h)
$$

for $y = 0, h, 2h, \ldots$

#### Method of Local Moment Matching:

$$
\Pr(Y = 0) = 1 - \frac{E[X \wedge h]}{h}
$$

and, for $y = h, 2h, \ldots$

$$
\begin{array}{l}
\Pr(Y = y) \\
= \frac{2E[X \wedge y] - E[X \wedge y^{*-}] - E[X \wedge y^{*+}]}{h}
\end{array}
$$

where $y^{*-} = y - h$ and $y^{*+} = y + h$.

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

ASTAM Formula Sheet 1

---

<!-- page 1 -->

# Construction &amp; Selection of Parametric Models

## Variance of MLE

### Fisher's Information

**One Parameter:**

$$
I(\theta) = -E_X [I''(\theta)]
$$

$$
\operatorname{Var}[\widehat{\theta}] = [I(\theta)]^{-1}
$$

**Two Parameters:**

$$
I(\alpha, \theta) = -E_X \begin{bmatrix} I_\alpha''(\alpha, \theta) &amp; I_{\alpha,\theta}'(\alpha, \theta) \\ I_{\alpha,\theta}'(\alpha, \theta) &amp; I_\theta''(\alpha, \theta) \end{bmatrix}
$$

$$
[I(\alpha, \theta)]^{-1} = \begin{pmatrix} \operatorname{Var}[\widehat{\alpha}] &amp; \operatorname{Cov}[\widehat{\alpha}, \widehat{\theta}] \\ \operatorname{Cov}[\widehat{\alpha}, \widehat{\theta}] &amp; \operatorname{Var}[\widehat{\theta}] \end{pmatrix}
$$

### Delta Approximation

**One-Variable:**

$$
\operatorname{Var}[g(\widehat{\theta})] \approx \left[ \frac{d}{d\theta} g(\theta) \right]^2 \operatorname{Var}[\widehat{\theta}]
$$

**Two-Variable:**

$$
\begin{aligned}
\operatorname{Var}[g(\widehat{\alpha}, \widehat{\theta})] &amp;\approx (g_\alpha')^2 \operatorname{Var}[\widehat{\alpha}] \\
&amp;\quad + 2 g_\alpha' g_\theta' \operatorname{Cov}[\widehat{\alpha}, \widehat{\theta}] \\
&amp;\quad + (g_\theta')^2 \operatorname{Var}[\widehat{\theta}]
\end{aligned}
$$

### Normal Confidence Interval

$$
\widehat{\theta} \pm z_{(1+p)/2} \sqrt{\widehat{\operatorname{Var}}[\widehat{\theta}]}
$$

### Graphical Analyses

#### D(x) Plot

Graph the difference between empirical CDF and fitted CDF

![img-0.jpeg](img-0.jpeg)

Peak: $D(x_j) = F_n(x_j) - F^*(x_j)$

Valley: $D(x_j^-) = F_n(x_j^-) - F^*(x_j)$

where $F_n(x_j) = \frac{\# \text{ of observations} \leq x}{n}$

and $F_n(x_j^-) = \frac{\# \text{ of observations} &lt; x}{n}$

#### p-p Plot

Coordinates: $\left(F_n(x_j), F^*(x_j)\right)$

where $F_n(x_j) = \frac{\# \text{ of observations} \leq x}{n+1}$

## Hypothesis Tests

$H_0$: null hypothesis

$H_1$: alternative hypothesis

Reject $H_0$ when

- test statistic &gt; critical value or
- p-value ≤ significance level

[tbl-1.md](tbl-1.md)

## Hypothesis Tests: Kolmogorov-Smirnov Kolmogorov-Smirnov Test

Test statistic: $D = \max_{a \in I} \left\{ |D(x_j)|, |D(x_j^-)| \right\}$

If data is left-truncated at d, then

$$
F^*(x) = \frac{F(x) - F(d)}{1 - F(d)}, \text{ for } x \geq d
$$

If data is right-censored at u, then $F_n(u)$ is indeterminate.

### Kolmogorov-Smirnov Test Properties

- Individual data only
- Continuous fit only
- Lower critical value for censored data
- If parameters are estimated, critical value should be adjusted
- Lower critical value if sample size is large
- No discretion
- Uniform weight on all parts of distribution

## Hypothesis Tests: Chi-Square

### Chi-Square Goodness-of-Fit Test

Test statistic: $\chi^2 = \sum_{j=1}^{k} \frac{(E_j - O_j)^2}{E_j}$

$$
= \sum_{j=1}^{k} \frac{O_j^2}{E_j} - n
$$

where

- k: # of groups
- $E_j$: expected # of observations in group j
- $O_j$: actual # of observations in group j

Degrees of freedom = $k - 1 - r$ where

- r: # of estimated parameters

### Chi-Square Goodness-of-Fit Test Properties

- Individual and grouped data
- Continuous and discrete fit
- No adjustments to critical value for censored data
- If parameters are estimated, critical value is automatically adjusted via degrees of freedom
- No change for critical value if sample size is large
- Data needs to be grouped according to $E_j$
- More weights on intervals with poor fit

## Hypothesis Tests: Likelihood Ratio

Test statistic: $T = 2[I(\theta_1) - I(\theta_0)]$

Degrees of freedom

$$
= \# \text{ of free parameters in } H_1
$$

$$
- \# \text{ of free parameters in } H_0
$$

## Score-Based Approaches

- Smallest K-S test statistic
- Smallest chi-square test statistic
- Largest chi-square p-value
- Largest maximized likelihood
- Largest SBC/BIC
- Largest AIC

[tbl-2.md](tbl-2.md)

where

- $l$: log-likelihood
- $r$: # of estimated parameters
- $n$: sample size

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

ASTAM Formula Sheet 2

---

<!-- page 2 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
ASTAM Formula Sheet 3

# Credibility

## Bayesian Credibility

### Model Distribution

Distribution of model conditioned on a parameter

Model density function: $f(x \mid \theta)$

### Prior Distribution

Initial distribution of the parameter

Prior density function: $\pi(\theta)$

### Posterior Distribution

Revised distribution of the parameter

Posterior density function:

$$
\pi(\theta \mid \text{data}) = \frac{f(\text{data} \mid \theta) \cdot \pi(\theta)}{\int_{-\infty}^{\infty} f(\text{data} \mid \theta) \cdot \pi(\theta) \, d\theta}
$$

Note: Use numerator and domain to check if $(\theta \mid \text{data})$ follows a distribution in the exam tables to skip integration.

### Predictive Distribution

Revised unconditional distribution

(w.r.t. parameter) of the model

Predictive density function: $f(x \mid \text{data})$

Predictive Mean = Bayesian Premium

## Loss Function

[tbl-3.md](tbl-3.md)

## Bühlmann Credibility

### Assumptions:

1. Conditional on $\theta$, losses in each period, $X_1, ..., X_n, X_{n+1}, ..., \text{ are i.i.d. and have the same mean, } \mu(\theta) = E[X \mid \theta]$.
2. Conditional on $\theta$, losses in each period, $X_1, ..., X_n, X_{n+1}, ..., \text{ are i.i.d. and have the same variance, } \nu(\theta) = \operatorname{Var}[X \mid \theta]$.

**Expected Hypothetical Mean (EHM):**

$$
\mu = E[E[X \mid \theta]]
$$

**Expected Process Variance (EPV):**

$$
\nu = E[\operatorname{Var}[X \mid \theta]]
$$

**Variance of Hypothetical Mean (VHM):**

$$
a = \operatorname{Var}[E[X \mid \theta]]
$$

**Bühlmann k:** $k = \frac{v}{a}$

**Credibility Factor:** $Z = \frac{n}{n + k}$

**Credibility Premium:** $P_C = Z\overline{x} + (1 - Z)\mu$

$$
= \mu + Z(\overline{x} - \mu)
$$

Note: $Z$ and $\overline{x}$ have the same $n$.

## Bühlmann-Straub Credibility Assumptions

1. Conditional on $\theta$, average losses in each period, $X_1, ..., X_n, X_{n+1}, ..., \text{ are independent and have the same mean, } E[X \mid \theta] = E[X \mid \theta] = \mu(\theta)$.
2. Conditional on $\theta$, average losses in each period, $X_1, ..., X_n, X_{n+1}, ..., \text{ are independent and have the same variance:}$

$$
\operatorname{Var}[X_i \mid \theta] = \frac{\operatorname{Var}[X \mid \theta]}{m_i} = \frac{\nu(\theta)}{m_i}
$$

where $X_i$ is the average loss and $m_i$ is the number of exposures in period $i$.

## Bühlmann As Least Squares Estimate of Bayesian

Minimize $\sum_{a \in x} \left[ p_x(Y_x - \bar{Y}_x)^2 \right]$ where

- $Y_x$: Bayesian estimate given $X_1 = x$
- $\bar{Y}_x$: Bühlmann estimate given $X_1 = x$

### Properties of a Bayesian/Bühlmann graph

- Bühlmann estimates are on a straight line
- Bayesian estimates are within the range of hypothetical means
- There are Bayesian estimates above and below the Bühlmann line
- Bühlmann estimates are between the sample mean and theoretical mean

## Conjugate Priors

### Poisson/Gamma

- Model: $(X \mid \lambda) \sim$ Poisson ($\lambda$)
- Prior: $\lambda \sim$ Gamma ($\alpha, \theta$)

#### Posterior

$$
(\lambda \mid \text{data}) \sim \text{Gamma} (\alpha^*, \theta^*)
$$

- $\alpha^* = \alpha + \sum_{i=1}^{n} x_i$
- $\theta^* = \left(\frac{1}{\theta} + n\right)^{-1}$

#### Predictive

$$
(X \mid \text{data}) \sim \text{Neg. Bin.} (r = \alpha^*, \beta = \theta^*)
$$

## Binomial/Beta

- Model: $(X \mid q) \sim$ Binomial ($m, q$)
- Prior: $q \sim$ Beta ($a, b, 1$)

#### Posterior

$$
(q \mid \text{data}) \sim \text{Beta} (a^*, b^*, 1)
$$

- $a^* = a + \sum_{i=1}^{n} x_i$
- $b^* = b + \left[ n(m) - \sum_{i=1}^{n} x_i \right]$

#### Predictive

$$
-
$$

## Exponential/Gamma

- Model: $(X \mid \theta) \sim$ Exponential $\left(\frac{1}{\theta}\right)$
- Prior: $\theta \sim$ Gamma ($\alpha, \beta$)

#### Posterior

$$
(\theta \mid \text{data}) \sim \text{Gamma} (\alpha^*, \beta^*)
$$

- $\alpha^* = \alpha + n$
- $\beta^* = (\beta^{-1} + \sum_{i=1}^{n} x_i)^{-1}$

#### Predictive

$$
(X \mid \text{data}) \sim \text{Pareto} (\alpha = \alpha^*, \theta = \beta^{*-1})
$$

## Normal/Normal

- Model: $(X \mid \theta) \sim$ Normal ($\theta, \nu$)
- Prior: $\theta \sim$ Normal ($\mu, a$)

#### Posterior

$$
(\theta \mid \text{data}) \sim \text{Normal} (\mu^*, a^*)
$$

- $\mu^* = Z\overline{x} + (1 - Z)\mu$
- $a^* = (1 - Z)a$

#### Predictive

$$
(X \mid \text{data}) \sim \text{Normal} \left( \mu = \mu^*, \sigma^2 = \nu + a^* \right)
$$

## Exact Credibility

Bayesian estimate = Bühlmann estimate

- Poisson/Gamma
- Binomial/Beta
- Exponential/Gamma
- Normal/Normal

---

<!-- page 3 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
ASTAM Formula Sheet 4

# Empirical Bayes

## Non-Parametric Methods

### Uniform Exposures

$$
\hat{\mu} = \frac{\sum_{i=1}^{r} \sum_{j=1}^{n} x_{ij}}{r \cdot n} = \bar{x} *
$$

$$
\hat{v} = \frac{\sum_{i=1}^{r} \sum_{j=1}^{n} (x_{ij} - \bar{x}_i)^2}{r(n-1)} *
$$

$$
\hat{a} = \frac{\sum_{i=1}^{r} (\bar{x}_i - \bar{x})^2}{r - 1} - \frac{\hat{v}}{n} *
$$

### Non-uniform Exposures

$$
\hat{\mu}_{\mathrm{cred}} = \frac{\sum_{i=1}^{r} \hat{Z}_i \bar{x}_i}{\sum_{i=1}^{r} \hat{Z}_i} *
$$

$$
\hat{v} = \frac{\sum_{i=1}^{r} \sum_{j=1}^{n_i} m_{ij} (x_{ij} - \bar{x}_i)^2}{\sum_{i=1}^{r} (n_i - 1)} *
$$

$$
\hat{a} = \frac{\sum_{i=1}^{r} m_i (\bar{x}_i - \bar{x})^2 - \hat{v}(r - 1)}{m - m^{-1} \sum_{i=1}^{r} m_i^2} *
$$

Credibility premium for a risk in Class i:

$$
\hat{P}_C = \hat{Z}_i \bar{x}_i + (1 - \hat{Z}_i) \hat{\mu}
$$

Note: $\hat{Z}_i$ and $\bar{x}_i$ have the same $n$.

### Balancing the Estimators

Estimate EHM as: $\hat{\mu} = \frac{\sum_{i=1}^{r} Z_i \bar{x}_i}{\sum_{i=1}^{r} Z_i}$

# Empirical Bayes

## Semi-Parametric Methods

To estimate $v$:

[tbl-4.md](tbl-4.md)

To estimate $\mu$ and $a$, use the non-parametric method formulas shown above.

# Reserving for Short-Term Insurance Coverage

## Outstanding claims reserves (OCR)

The amount of funds the insurer has set aside for losses that have been incurred but have not been settled.

### Possible reasons of delay:

- delays in reporting
- claims processing delays
- legal proceedings

### Main components of OCR:

- Reported but not settled (RBNS) claims
- Incurred but not reported (IBNR) claims

## The Chain Ladder Method

1. Estimate the development factors

$$
\hat{f}_j = \frac{\sum_{i=0}^{j-1-j} C_{i,j+1}}{\sum_{i=0}^{j-1-j} C_{i,j}}
$$

$$
\hat{\lambda}_j = \prod_{k=j}^{j-1} \hat{f}_k *
$$

2. Estimate the ultimate claims

$$
\hat{C}_{i,j} = C_{i,I-i} \cdot \hat{\lambda}_{I-i}
$$

3. Estimate the outstanding claims

$$
\begin{array}{l}
\hat{R}_i = \hat{C}_{i,j} - C_{i,I-i} \\
= C_{i,I-i} (\hat{\lambda}_{I-i} - 1)
\end{array}
$$

4. Calculate the outstanding claims reserve

$$
\hat{R} = \sum_{i=0}^{I} \hat{R}_i
$$

## Discounting

Discount projected claims from midyear of payment to the end of CY I.

$$
\hat{R}_i = \sum_{j=I-I+1}^{I} \hat{X}_{i,j} (1 + r)^{-(i+j-I-0.5)}
$$

## Tail

$$
\hat{\beta}_j = \frac{1}{\hat{\lambda}_j} *; \quad \hat{\beta}_j = 1
$$

$$
\hat{\gamma}_0 = \hat{\beta}_0; \quad \hat{\gamma}_j = \hat{\beta}_j - \hat{\beta}_{j-1} *
$$

## Inflation

1. Eliminate the impact of inflation.

$$
X_{i,j}^a = X_{i,j} \cdot \frac{Q_I}{Q_{i+j}}, \text{ for } i + j \leq I
$$

2. Develop the claims.

3. Add back the impact of the expected inflation.

$$
\hat{X}_{i,j} = \hat{X}_{i,j}^a \cdot \frac{Q_{i+j}}{Q_I}, \text{ for } i + j &gt; I
$$

4. Estimate the outstanding claims.

# Testing the CL Assumptions

## Assumptions

1. There exist development factors $f_j$ such that $E[C_{i,j+1} \mid C_{i,j}] = C_{i,j} f_j$.

2. $C_{i,j}$ and $C_{i,k}$ are independent for $i \neq l$ and for all $j$ and $k$.

# Testing for Correlated Development Factors

## Pearson Correlation:

For each $j$, calculate test statistic

$$
T_j = r_j \sqrt{\frac{n_j - 2}{1 - r_j^2}} *
$$

where $r_j$ is the sample correlation coefficient between consecutive vectors of $f_{i,j}$ and $n_j$ is the sample size.

Then, perform a two-tailed test based on Student's t-distribution with $v_j = n_j - 2$ degrees of freedom.

## Spearman's Rank Correlation:

Repeat Pearson correlation, except instead of $f_{i,j}$, use their ranks in the vectors.

## Combining $T_j$'s into one single test:

$$
T = \frac{\sum_{v_j \geq 3} T_j \cdot \frac{v_j - 2}{v_j}}{\sum_{v_j \geq 3} \frac{v_j - 2}{v_j}} *
$$

$$
E[T] = 0
$$

$$
\operatorname{Var}[T] = \frac{1}{\sum_{v_j \geq 3} \frac{v_j - 2}{v_j}} *
$$

Perform a two-tailed test based on $T \sim$ Normal(0, Var[T]).

# Testing for Calendar Year Effects

1. For each DY $j$, categorize $f_{i,j}$ into S, L, or *.

2. For each CY $k$, determine $S_k$ and $L_k$.

3. Calculate $n_k = S_k + L_k$ and $m_k = \left\lfloor \frac{n_k - 1}{2} \right\rfloor$.

4. $Z_k = \min(S_k, L_k) *$

$$
E[Z_k] = \frac{n_k}{2} - \binom{n_k - 1}{m_k} \cdot \frac{n_k}{2^{n_k}} *
$$

$$
\begin{array}{l}
\operatorname{Var}[Z_k] = \frac{n_k (n_k - 1)}{4} \\
- \binom{n_k - 1}{m_k} \frac{n_k (n_k - 1)}{2^{n_k}} \\
+ E[Z_k] - E[Z_k]^2 *
\end{array}
$$

5. $Z = \sum_{k=1}^{j-1} Z_k *$

$$
E[Z] = \sum_{k=1}^{j-1} E[Z_k] *
$$

$$
\operatorname{Var}[Z] = \sum_{k=1}^{j-1} \operatorname{Var}[Z_k] *
$$

6. Perform a two-tailed test based on $Z \sim$ Normal(E[Z], Var[Z])

---

<!-- page 4 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
ASTAM Formula Sheet 5

# The Bornhuetter-Ferguson Method

$$
\tilde{C}_{i,j} = \tilde{C}_{i,j} \cdot \tilde{\beta}_{t-i} + (1 - \tilde{\beta}_{t-i}) \mu_i
$$

where $\mu_i = \mathrm{EP}_i \cdot \mathrm{ELR}_i$

$$
\tilde{C}_{i,j+1} = \tilde{C}_{i,j} + (\tilde{\beta}_{j+1} - \tilde{\beta}_j) \mu_i
$$

## Assumptions

1. Given parameters
- $\beta_j$ for $j = 0, 1, ..., J$, with $\beta_j = 1$, and
- $\mu_i$ for $i = 0, 1, ..., I$, we have

$$
\mathrm{E}[C_{i,0}] = \beta_0 \mu_i
$$

$$
\mathrm{E}[C_{i,j+1} \mid C_{i,0}, ..., C_{i,j}] = C_{i,j} + (\beta_{j+1} - \beta_j) \mu_i
$$

2. $C_{i,j}$ and $C_{i,k}$ are independent for $i \neq l$ and for all $j$ and $k$.

# The Buhlmann-Straub Credibility Model

$$
\tilde{C}_{i,j}^{\mathrm{RS}} = Z_i \tilde{C}_{i,j} + (1 - Z_i) \tilde{\mu}
$$

where

$$
\tilde{\mu} = \frac{\sum_{i=0}^{J} Z_i \tilde{C}_{i,j}}{\sum_{i=0}^{J} Z_i} *
$$

$$
\tilde{\nu} = \frac{1}{I} \sum_{i=0}^{I-1} s_i^2 *
$$

$$
\tilde{a} = \frac{\sum_{i=0}^{J} m_i (\tilde{C}_{i,j} - \tilde{C})^2 - \tilde{\Gamma} \nu}{m - \frac{1}{m} \sum_{i=0}^{J} m_i^2} *
$$

$$
Z_i = \frac{\tilde{\beta}_{t-i}}{\tilde{\beta}_{t-i} + \frac{\tilde{\nu}}{\tilde{a}}} *
$$

$$
s_i^2 = \frac{1}{I - i} \sum_{j=0}^{I-1} \tilde{\gamma}_j \left(\frac{X_{i,j}}{\tilde{\gamma}_j} - \tilde{C}_{i,j}\right)^2 *
$$

$$
m_i = \tilde{\beta}_{t-i} *
$$

$$
m = \sum_{i=0}^{J} m_i *
$$

$$
\tilde{C} = \frac{\sum_{i=0}^{J} C_{i,l-i}}{\sum_{i=0}^{J} m_i} *
$$

$$
\begin{array}{l}
\tilde{C}_{i,j}^{\mathrm{RS2}} = \tilde{\beta}_{t-i} \tilde{C}_{i,j} + (1 - \tilde{\beta}_{t-i}) \tilde{C}_{i,j}^{\mathrm{RS}} \\
= Z_i^* \tilde{C}_{i,j} + (1 - Z_i^*) \tilde{\mu}
\end{array}
$$

where $Z_i^* = 1 - (1 - \tilde{\beta}_{t-i})(1 - Z_i)$

## Assumptions

1. Given $\theta_i$, the $X_{i,j}$ are conditionally independent r.v.'s, for $j = 0, 1, ..., J$.

2. For $i, j \in \{0, 1, ..., J\}$,

$$
\begin{array}{l}
\mathrm{E}[X_{i,j} \mid \theta_i] = \gamma_j \cdot \mu(\theta_i) \\
\mathrm{Var}[X_{i,j} \mid \theta_i] = \gamma_j \cdot \nu(\theta_i)
\end{array}
$$

3. $\theta_i$ are assumed to be i.i.d. for $i = 0, 1, ..., I$, and the pairs $(X_{i,j}, \theta_i)$ and $(X_{i,j}, \theta_i)$ are jointly i.i.d.

# The Poisson Model

$$
\tilde{C}_{i,j}^{\mathrm{P}} = C_{i,l-i} + \tilde{\mu}_i (1 - \tilde{\beta}_{t-i})
$$

If $\tilde{\mu}_i$ is estimated the same way as the BF method, Poisson method = BF method.

If the parameters are estimated using the MLE, Poisson method = CL method.

## Assumptions

1. $X_{i,j}$ are independent r.v.'s, for all $i, j \in \{0, 1, ..., I\}$.

2. There exist parameters $\mu_i$ (for $i = 0, 1, ..., I$) and $\gamma_j$ (for $j = 0, 1, ..., J$) such that

$$
X_{i,j} \sim \text{Poisson}(\mu_i \gamma_j)
$$

where $\mu_i, \gamma_j &gt; 0$, and $\sum_{j=0}^{J} \gamma_j = 1$.

# Frequency-Severity Models

## Simple way:

1. Apply the CL method to the frequency.

$$
\tilde{C}_{i,j}^{\mathrm{s}} = C_{i,l-i}^{\mathrm{s}} \cdot \tilde{\lambda}_{t-i}^{\mathrm{s}}
$$

2. Apply the CL method to the severity.

$$
\tilde{C}_{i,j}^{\mathrm{c}} = C_{i,l-i}^{\mathrm{c}} \cdot \tilde{\lambda}_{t-i}^{\mathrm{c}}
$$

3. Multiply the estimate ultimate frequency and severity to estimate the ultimate claims.

$$
\tilde{C}_{i,j} = \tilde{C}_{i,j}^{\mathrm{s}} \cdot \tilde{C}_{i,j}^{\mathrm{c}}
$$

## Preferred way:

1. Estimate the numbers claims settled in each DY.

$$
\tilde{X}_{i,j}^{\mathrm{s}} = \tilde{\gamma}_j^{\mathrm{s}} \cdot \tilde{C}_{i,j}^{\mathrm{r}}
$$

2. Estimate the average costs per claim settled in each DY.

$$
\tilde{X}_j^{\mathrm{c}} = \frac{\sum_{i=0}^{J-j} X_{i,j}^{\mathrm{c}}}{I - j + 1}
$$

3. Multiply the two together to estimate the outstanding claims.

$$
\tilde{X}_{i,j} = \tilde{X}_{i,j}^{\mathrm{s}} \cdot \tilde{X}_j^{\mathrm{c}}
$$

# Mack's Model

$$
\tilde{\sigma}_j^2 = \frac{\sum_{i=0}^{J-1-j} C_{i,j} (f_{i,j} - \tilde{f}_j)^2}{I - 1 - j} *
$$

If $I = J$, then $\tilde{\sigma}_{J-1}^2 = \min \left( \tilde{\sigma}_{J-2}^2, \tilde{\sigma}_{J-3}^2, \frac{\tilde{\sigma}_{J-2}^4}{\tilde{\sigma}_{J-3}^2} \right)$.

$$
\mathrm{MSEP}(\tilde{R}_i \mid \mathcal{D}_I) \approx \tilde{C}_{i,j}^2 \sum_{j=I-1}^{J-1} \frac{\tilde{\sigma}_j^2}{\tilde{f}_j^2} \left( \frac{1}{\tilde{C}_{i,j}} + \frac{1}{\tilde{S}_j} \right) *
$$

$$
\begin{array}{l}
\mathrm{MSEP}(\tilde{R} \mid \mathcal{D}_I) \approx \sum_{i=1}^{I} \mathrm{MSEP}(\tilde{R}_i \mid \mathcal{D}_I) \\
+ 2 \sum_{i=1}^{J-1} \tilde{C}_{i,j} \sum_{j=I-1}^{J-1} \frac{\tilde{\sigma}_j^2}{\tilde{f}_j^2 \tilde{S}_j} \left( \sum_{i=i+1}^{I} \tilde{C}_{i,j} \right) *
\end{array}
$$

where $\tilde{S}_j = \sum_{i=0}^{J-j-1} C_{i,j}$.

## Assumptions

1. $C_{i,j}$ and $C_{i,k}$ are independent for $i \neq l$, and for all $j$ and $k$.

2. For a given accident year $i$, $\{C_{i,j}\}_{j=0,1,2,\ldots}$ is a Markov Chain.

3. There exist $f_j$ such that $\mathrm{E}[C_{i,j+1} \mid C_{i,j}] = f_j \cdot C_{i,j}$.

4. There exist $\sigma_j^2$ such that $\mathrm{Var}[C_{i,j+1} \mid C_{i,j}] = \sigma_j^2 \cdot C_{i,j}$.

# Overdispersed Poisson Model

## Assumptions

1. $X_{i,j}$ are independent r.v.'s, for all $i, j \in \{0, 1, ..., I\}$.

2. There exist parameters $\mu_i$ (for $i = 0, 1, ..., I$), $\gamma_j$ (for $j = 0, 1, ..., J$), and $\phi$ such that $X_{i,j} \sim \mathrm{ODP}$ with

$$
\begin{array}{l}
\mathrm{E}[X_{i,j}] = \mu_i \gamma_j \\
\mathrm{Var}[X_{i,j}] = \phi \mu_i \gamma_j
\end{array}
$$

where $\mu_i, \gamma_j &gt; 0$, and $\sum_{j=0}^{J} \gamma_j = 1$.

---

<!-- page 5 -->

[tbl-5.md](tbl-5.md)

## Pricing for Short-Term Insurance Coverage

### Ratemaking

**Loss Ratio Method**

Indicated Avg. Rate Change

$$
= \frac {\mathrm {L R} + \mathrm {F}}{1 - \mathrm {V} - \mathrm {Q} _ {\mathrm {T}}} - 1
$$

Indicated Relativity

$$
= \text {Current Relativity} _ {\mathrm {i}} \cdot \frac {\mathrm {L R} _ {\mathrm {i}}}{\mathrm {L R} _ {\text {Base}}}
$$

Indicated Base Rate = Current Base Rate

$$
\frac {1 + \text {Indicated Avg. Rate Change}}{\text {Off-Balance Factor}}
$$

Off-Balance Factor

$$
= \frac {\text {Indicated Avg. Relativity}}{\text {Current Avg. Relativity}}
$$

### Pure Premium Method

Indicated Avg. Rate = $\frac{\bar{L} + \bar{E}_F}{1 - V - Q_T}$

$$
\text {Avg. Relativity} _ {\mathrm {i}} = \frac {\text {Avg. Rate} _ {\mathrm {i}}}{\text {Base Rate} _ {\mathrm {i}}}
$$

$$
\text {Adj. } \bar {L} _ {\mathrm {i}} = \frac {L _ {\mathrm {i}}}{\text {Avg. Relativity} _ {\mathrm {i}} \cdot \text {Exposure} _ {\mathrm {i}}}
$$

$$
\text {Indicated Relativity} _ {\mathrm {i}} = \frac {\text {Adj. } \bar {L} _ {\mathrm {i}}}{\text {Adj. } \bar {L} _ {\text {Base}}}
$$

Indicated Base Rate

$$
= \frac {\text {Indicated Avg. Rate}}{\text {Indicated Avg. Relativity}}
$$

### Credibility-Weighted Relativities

$$
Z (\text {Indicated Relativity}) + (1 - Z) (\text {Current Relativity})
$$

### Other Topics

**Limited Average Severity**

$$
\begin{array}{l} \mathrm {LAS} (\mathrm {u}) = \frac {\sum_ {\mathrm {i} = 1} ^ {\mathrm {m}} \min  \left(\mathrm {x} _ {\mathrm {i}} , \mathrm {u}\right)}{\mathrm {n}} \\ = \frac {\left[ \sum_ {\mathrm {x} _ {\mathrm {i}} \leq \mathrm {u}} \mathrm {x} _ {\mathrm {i}} \right] + \mathrm {u} \cdot \mathrm {n} _ {\mathrm {u}}}{\mathrm {n}} \\ \end{array}
$$

where $n_u$ is the number of losses greater than $u$.

**Note:** LAS(u) is the empirical version of $E[X \wedge u]$

**Increased Limit Factor**

$$
\mathrm {ILF} = \frac {\mathrm {LAS} (\mathrm {u}) + \mathrm {RL} _ {\mathrm {u}}}{\mathrm {LAS} (\mathrm {b}) + \mathrm {RL} _ {\mathrm {b}}}
$$

- b: base-level limit
- u: increased limit

**Note:** Risk load (RL) function will be provided by the question if needed.

Indicated Relativity = ILF

**Loss Elimination Ratio**

$$
\mathrm {LER} _ {\mathrm {d}} = \frac {\mathrm {LAS} (\mathrm {d}) - \mathrm {LAS} (\mathrm {b})}{\bar {\mathrm {x}} - \mathrm {LAS} (\mathrm {b})}
$$

- b: base-level deductible
- d: increased deductible

Indicated Relativity = 1 - LER

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

ASTAM Formula Sheet 6

---

<!-- page 6 -->

coachingactuaries

FAM-S

# Insurance and Reinsurance Coverages

## Other Topics

### Deductibles, d

Fixed dollar deductible:

a.k.a. ordinary deductible or deductible

$$
Y = \max (0, X - d) = \left\{ \begin{array}{l l} 0, &amp; X \leq d \\ X - d, &amp; X &gt; d \end{array} \right.
$$

Fixed percentage deductible:

$$
D = \max (d, \delta X) = \left\{ \begin{array}{l l} d, &amp; X \leq \frac {d}{\delta} \\ \delta X, &amp; X &gt; \frac {d}{\delta} \end{array} \right.
$$

$$
Y = \left\{ \begin{array}{c c} 0, &amp; X \leq d \\ X - d, &amp; d &lt; X \leq \frac {d}{\delta} \\ (1 - \delta) X, &amp; X &gt; \frac {d}{\delta} \end{array} \right.
$$

Disappearing deductible:

$$
D = \left\{ \begin{array}{c c} d, &amp; X \leq a \\ d \left(\frac {b - X}{b - a}\right), &amp; a &lt; X \leq b \\ 0, &amp; X &gt; b \end{array} \right.
$$

$$
Y = \left\{ \begin{array}{c c} 0, &amp; X &lt; d \\ X - d, &amp; d \leq X \leq a \\ X - d \left(\frac {b - X}{b - a}\right), &amp; a &lt; X \leq b \\ X, &amp; X &gt; b \end{array} \right.
$$

Franchise deductible:

$$
Y = \left\{ \begin{array}{l l} 0, &amp; X \leq d \\ X, &amp; X &gt; d \end{array} \right.
$$

### Policy Limits, u

$$
Y = \min (X, u) = \left\{ \begin{array}{l l} X, &amp; X \leq u \\ u, &amp; X &gt; u \end{array} \right.
$$

### Coinsurance, $\alpha$

$$
Y = \alpha X
$$

### Deductible, Policy Limit, and Coinsurance

$$
Y = \left\{ \begin{array}{l l} 0, &amp; X \leq d \\ \alpha (X - d), &amp; d &lt; X \leq m \\ u, &amp; X &gt; m \end{array} \right.
$$

where

- d: ordinary deductible (set to 0 if not applicable)
- u: policy limit (set to $\infty$ if not applicable)
- $\alpha$: coinsurance (set to 1 if not applicable)
- m: maximum covered loss, i.e. $m = \frac{u}{\alpha} + d$

## Reinsurance

- Facultative: Used for ceding individual risks.
- Treaty: Used for ceding all risks in a specific line or class of business.
- Quota share: Both parties share a percentage of the total risk.
- Surplus share: Both parties share a percentage of the total risk above the retention limit.
- Excess of loss: The reinsurer is responsible for the claim amounts exceeding the retention limit.

## Severity, Frequency, and Aggregate Models

### Basics

#### CDFx, Survival Functions, and Hazard Functions

$$
F (x) = \Pr (X \leq x) = \int_ {- \infty} ^ {x} f (t) d t
$$

$$
S (x) = \Pr (X &gt; x) = \int_ {x} ^ {\infty} f (t) d t
$$

$$
h (x) = \frac {f (x)}{S (x)}
$$

$$
H (x) = \int_ {- \infty} ^ {x} h (t) d t = - \ln S (x)
$$

$$
\Rightarrow S (x) = e ^ {- H (x)}
$$

### Moments

$$
\begin{array}{l} E [ g (X) ] = \int_ {- \infty} ^ {\infty} g (x) \cdot f (x) d x \\ = \int_ {0} ^ {\infty} g ^ {\prime} (x) \cdot S (x) d x \\ \end{array}
$$

$$
k ^ {t h} \text{ moment: } \mu_ {k} ^ {t} = E \left[ X ^ {k} \right]; \mu_ {1} ^ {t} = \mu
$$

$$
k ^ {t h} \text{ central moment: } \mu_ {k} = E \left[ (X - \mu) ^ {k} \right]
$$

$$
\begin{array}{l} \operatorname {V a r} [ X ] = \sigma^ {2} = \mu_ {2} \\ \operatorname {V a r} [ g (X) ] = E [ g (X) ^ {2} ] - E [ g (X) ] ^ {2} \\ \text{Covariance: } \operatorname {C o v} (X, Y) = E [ X Y ] - \\ E [ X ] E [ Y ] \\ \end{array}
$$

$$
\begin{array}{l} \text{Coefficient of variation: } CV = \frac {\sigma}{\mu} \\ \text{Skewness} = \frac {\mu_ {3}}{\sigma^ {3}}; \text{Kurtosis} = \frac {\mu_ {4}}{\sigma^ {4}} \\ \end{array}
$$

### Conditional Distributions

$$
\begin{array}{l} \Pr (A \mid B) = \frac {\Pr (A \cap B)}{\Pr (B)} \\ f _ {X | j &lt; X &lt; k} (x) = \frac {f _ {X} (x)}{\Pr (j &lt; X &lt; k)}, \\ \text{where } j &lt; x &lt; k \\ \end{array}
$$

### Law of Total Probability

$$
\Pr (X = x) = E _ {Y} \left[ \Pr (X = x \mid Y) \right]
$$

### Law of Total Expectation

$$
E _ {X} [ X ] = E _ {Y} \left[ E _ {X} [ X \mid Y ] \right]
$$

### Law of Total Variance

$$
\begin{array}{l} \operatorname {V a r} _ {X} [ X ] = E _ {Y} \left[ \operatorname {V a r} _ {X} [ X \mid Y ] \right] \\ + \operatorname {V a r} _ {Y} \left[ E _ {X} [ X \mid Y ] \right] \\ \end{array}
$$

### Independence

For independent X and Y,

- $\Pr (X = x, Y = y)$

$$
= \Pr (X = x) \cdot \Pr (Y = y)
$$

- $E[g(X) \cdot h(Y)] = E[g(X)] \cdot E[h(Y)]$

### Empirical Distributions

Each data point has a probability of $\frac{1}{n}$.

Empirical CDF:

$$
F _ {n} (x) = \frac {\# \text{ of observations} \leq x}{n}
$$

Empirical $100p^{\mathrm{th}}$ percentile: $\pi_{\mathfrak{p}} = \mathbf{x}_{\{\ln \mathfrak{p}\}}$

Sample mean: $\overline{x} = \frac{\sum_{i=1}^{n} x_i}{n}$

Biased sample variance:

$$
\begin{array}{l} \operatorname {V a r} [ X ] = \frac {\sum_ {i = 1} ^ {n} \left(x _ {i} - \bar {x}\right) ^ {2}}{n} \\ = \frac {\sum_ {i = 1} ^ {n} x _ {i} ^ {2}}{n} - \bar {x} ^ {2} \\ \end{array}
$$

Unbiased sample variance:

$$
\begin{array}{l} s ^ {2} = \frac {\sum_ {i = 1} ^ {n} \left(x _ {i} - \bar {x}\right) ^ {2}}{n - 1} \\ = \frac {n}{n - 1} \cdot \operatorname {V a r} [ X ] \\ \end{array}
$$

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM-S Formula Sheet 7

---

<!-- page 7 -->

# Severity Models

Incomplete Gamma Function

$$
\Gamma (\alpha ; \mathrm {x}) = 1 - \Pr (\mathrm {N} &lt;   \alpha)
$$

where  $\mathrm{N}\sim \mathrm{Poisson}(\lambda = \mathrm{x})$

Uniform (a, b)

$$
\mathrm {E} [ \mathrm {X} ] = \frac {\mathrm {a} + \mathrm {b}}{2} \quad \operatorname {V a r} [ \mathrm {X} ] = \frac {(\mathrm {a} - \mathrm {b}) ^ {2}}{1 2}
$$

Special Distribution Shortcuts

[tbl-6.md](tbl-6.md)

Distributions Relationship

[tbl-7.md](tbl-7.md)

Sum of Independent Random Variables

[tbl-8.md](tbl-8.md)

# Roles of Parameters

Shape parameter: affects the general shape of the distribution

Scale parameter: parameter that is multiplied by a positive constant when a random variable is multiplied by that same constant, while all other parameters are unchanged

- To scale any continuous distribution on the exam table except lognormal, inverse Gaussian, and log- $t$ , scale the parameter  $\theta$
To scale a normal distribution,

$$
\begin{array}{c} \mathrm {X} \sim \text {N o r m a l} (\mu , \sigma^ {2}) \\ \Downarrow \end{array}
$$

$$
c X \sim \text {N o r m a l} (c \mu , (c \sigma) ^ {2})
$$

- To scale a lognormal distribution,

$$
\begin{array}{c} \mathrm {X} \sim \text {L o g n o r m a l} (\mu , \sigma^ {2}) \\ \Downarrow \end{array}
$$

$$
c X \sim \text {L o g n o r m a l} (\mu + \ln c, \sigma^ {2})
$$

# Discrete Mixtures

$$
f _ {X} (x) = \sum_ {i = 1} ^ {n} w _ {i} \cdot f _ {X _ {i}} (x) \text { where } \sum_ {i = 1} ^ {n} w _ {i} = 1
$$

Bernoulli Shortcut

If  $X = \left\{ \begin{array}{ll}\alpha , &amp; \mathrm{Probability} = q\\ b, &amp; \mathrm{Probability} = 1 - q \end{array} \right.$

then  $\operatorname{Var}[X] = (a - b)^2 q(1 - q)$

# Severity Models w/ Coverage Modifications

$\mathrm{Y}^{\mathrm{L}}$  : Payment per loss

Policy Limits, u

$$
\begin{array}{l} \mathrm {Y} ^ {\mathrm {L}} = \mathrm {X} \wedge \mathrm {u} = \left\{ \begin{array}{l l} \mathrm {X}, &amp; \mathrm {X} &lt;   \mathrm {u} \\ \mathrm {u}, &amp; \mathrm {X} \geq \mathrm {u} \end{array} \right. \\ \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {L}}\right) ^ {\mathrm {k}} \right] = \mathrm {E} \left[ (\mathrm {X} \wedge \mathrm {u}) ^ {\mathrm {k}} \right] \\ = \int_ {0} ^ {\mathrm {u}} \mathrm {x} ^ {\mathrm {k}} \mathrm {f} (\mathrm {x}) \mathrm {d x} + \mathrm {u} ^ {\mathrm {k}} \cdot \mathrm {S} (\mathrm {u}) \\ = \int_ {0} ^ {\mathrm {u}} \mathrm {k x} ^ {\mathrm {k} - 1} \mathrm {S} (\mathrm {x}) \mathrm {d x} \\ \end{array}
$$

Increased Limit Factor, ILF =  $\frac{\mathrm{E}[\mathrm{X}\wedge\mathrm{u}]}{\mathrm{E}[\mathrm{X}\wedge\mathrm{b}]}$

-  $b$ : original limit
-  $u$ : increased limit

Deductibles, d

Ordinary deductible:

$$
\begin{array}{l} \mathrm {Y} ^ {\mathrm {L}} = (\mathrm {X} - \mathrm {d}) _ {+} = \left\{ \begin{array}{l l} 0, &amp; \mathrm {X} &lt;   \mathrm {d} \\ \mathrm {X} - \mathrm {d}, &amp; \mathrm {X} \geq \mathrm {d} \end{array} \right. \\ \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right] = \mathrm {E} \left[ (\mathrm {X} - \mathrm {d}) _ {+} \right] = \mathrm {E} [ \mathrm {X} ] - \mathrm {E} [ \mathrm {X} \wedge \mathrm {d} ] \\ \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {L}}\right) ^ {\mathrm {k}} \right] = \mathrm {E} \left[ (\mathrm {X} - \mathrm {d}) _ {+} ^ {\mathrm {k}} \right] \\ = \int_ {d} ^ {\infty} (x - d) ^ {k} f (x) d x \\ = \int_ {d} ^ {\infty} k (x - d) ^ {k - 1} S (x) d x \\ \end{array}
$$

Loss elimination ratio: LER =  $\frac{\mathrm{E}[\mathrm{X}\wedge\mathrm{d}]}{\mathrm{E}[\mathrm{X}]}$

Franchise deductible:

$$
\begin{array}{l} \mathrm {Y} ^ {\mathrm {L}} = \left\{ \begin{array}{l l} 0, &amp; \mathrm {X} \leq \mathrm {d} \\ \mathrm {X}, &amp; \mathrm {X} &gt; \mathrm {d} \end{array} \right. \\ \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right] = \mathrm {E} \left[ (\mathrm {X} - \mathrm {d}) _ {+} \right] + \mathrm {d} \cdot \mathrm {S} (\mathrm {d}) \\ \end{array}
$$

# Payment per Payment

$\mathrm{Y}^{\mathrm{P}}$  : Payment per payment

$$
\mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {P}} \right] = \frac {\mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right]}{\mathrm {S} (\mathrm {d})}; \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right] = \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {P}} \right] \cdot \mathrm {S} (\mathrm {d})
$$

With ordinary deductible  $d$

$$
\begin{array}{l} \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {P}} \right] = \mathrm {e} (\mathrm {d}) = \mathrm {E} \left[ \mathrm {X} - \mathrm {d} \mid \mathrm {X} &gt; \mathrm {d} \right] \\ = \frac {\mathrm {E} [ (\mathrm {X} - \mathrm {d}) _ {+} ]}{\mathrm {S} (\mathrm {d})} \\ \end{array}
$$

Special Shortcuts for  $\mathrm{e}(\mathrm{d})$

[tbl-9.md](tbl-9.md)

# The Ultimate Formula

$$
\begin{array}{l} \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right] \\ = \alpha (1 + r) \left(\mathrm {E} \left[ \mathrm {X} \wedge \frac {\mathrm {m}}{1 + \mathrm {r}} \right] - \mathrm {E} \left[ \mathrm {X} \wedge \frac {\mathrm {d}}{1 + \mathrm {r}} \right]\right) \\ \end{array}
$$

where

d: deductible (set to 0 if not applicable)

u: policy limit (set to  $\infty$  if not applicable)

$\alpha$  : coinsurance (set to 1 if not applicable)

r: inflation rate (set to 0 if not applicable)

m: maximum covered loss, i.e.  $\mathrm{m} = \frac{\mathrm{u}}{\alpha} + \mathrm{d}$

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM-S Formula Sheet

---

<!-- page 8 -->

# Frequency Models

Distributions Relationship

[tbl-10.md](tbl-10.md)

Sum of Independent Random Variables

[tbl-11.md](tbl-11.md)

(a,b,0) Class Property

$$
\frac {p _ {n}}{p _ {n - 1}} = a + \frac {b}{n}, \text { for } n = 1, 2, \dots
$$

Note: Included in exam table Appendix B.2.

Choosing from (a, b, 0) Class

Two methods to fit data to an (a, b, 0) class distribution:

Method 1: Compare  $\bar{\mathbf{x}}$  and  $s^2$
Method 2: Observe the slope of  $\frac{\mathrm{kn}_{\mathrm{B}}}{n_{\mathrm{B} - 1}}$

[tbl-12.md](tbl-12.md)

Zero-Truncated Distributions

$$
\begin{array}{l} p _ {n} ^ {T} = \frac {1}{1 - p _ {0}} p _ {n}, \text { for } n = 1, 2, \dots \\ \operatorname {E} \left[ \left(\mathrm {N} ^ {\mathrm {T}}\right) ^ {\mathrm {k}} \right] = \frac {1}{1 - \mathrm {p} _ {0}} \operatorname {E} \left[ \mathrm {N} ^ {\mathrm {k}} \right] \\ \end{array}
$$

Zero-Modified Distributions

$$
\begin{array}{l} p _ {n} ^ {M} = \left(1 - p _ {0} ^ {M}\right) p _ {n} ^ {T}, \text { for } n = 1, 2, \dots \\ = \frac {1 - p _ {n} ^ {M}}{1 - p _ {0}} p _ {n} \\ \end{array}
$$

$$
\begin{array}{l} \operatorname {E} \left[ \left(\mathrm {N} ^ {\mathrm {M}}\right) ^ {\mathrm {k}} \right] = \left(1 - p _ {0} ^ {\mathrm {M}}\right) \operatorname {E} \left[ \left(\mathrm {N} ^ {\mathrm {T}}\right) ^ {\mathrm {k}} \right] \\ = \frac {1 - p _ {0} ^ {M}}{1 - p _ {0}} \mathrm {E} \left[ \mathrm {N} ^ {\mathrm {k}} \right] \\ \end{array}
$$

# Aggregate Models

Collective Risk Model

If  $S = \sum_{i=1}^{N} X_i$  for independent  $N$  and  $X_i$ , then:

$\mathrm{E}[S] = \mathrm{E}[N]\mathrm{E}[X]$
- Var[S] = E[N]Var[X] + Var[N]E[X]²

Normal Approximation

Approximate S as Normal (E[S], Var[S])

Lognormal Approximation

Approximate S as lognormal with parameters found by equating E[S] and Var[S] to lognormal mean and variance

Aggregate Payments

$$
S = \sum_ {i = 1} ^ {N} Y ^ {L} = \sum_ {i = 1} ^ {N ^ {\prime}} Y ^ {P}:
$$

- E[S] = E[N]E[Y^L] = E[N']E[Y^P]
- Var[S] = E[N]Var[Y^L] + Var[N]E[Y^L]^2
= E[N']Var[Y^P] + Var[N']E[Y^P]^2

# Risk Measures

Value-at-Risk (VaR)

$$
\operatorname {V a R} _ {\mathrm {p}} (\mathrm {X}) = \pi_ {\mathrm {p}} = \mathrm {F} _ {\mathrm {X}} ^ {- 1} (\mathrm {p})
$$

Tail-Value-at-Risk (TVaR)

$$
\begin{array}{l} \mathrm {T V a R} _ {\mathrm {p}} (\mathrm {X}) = \mathrm {E} [ \mathrm {X} | \mathrm {X} &gt; \mathrm {V a R} _ {\mathrm {p}} (\mathrm {X}) ] \\ = \operatorname {V a R} _ {\mathrm {p}} (\mathrm {X}) + \mathrm {e} \left[ \operatorname {V a R} _ {\mathrm {p}} (\mathrm {X}) \right] \\ \end{array}
$$

[tbl-13.md](tbl-13.md)

# Coherence

$\rho (X)$  is coherent if it satisfies the properties below:

- Translation invariance:  $\rho(X + c) = \rho(X) + c$
- Positive homogeneity:  $\rho(cX) = c \cdot \rho(X)$
- Subadditivity:  $\rho(X + Y) \leq \rho(X) + \rho(Y)$
- Monotonicity:  $\rho(X) \leq \rho(Y)$ , if  $\operatorname{Pr}(X \leq Y) = 1$

VaR is not coherent because it fails subadditivity.

TVaR is coherent.

Tail Weight

Fewer positive raw moments  $\Rightarrow$  heavier tail

# Parametric Estimation

# Maximum Likelihood Estimators

Steps to Calculating MLE

1.  $\mathrm{L}(\theta) = \prod \mathrm{f}(\mathrm{x})$
2.  $\mathrm{l}(\theta) = \ln \mathrm{L}(\theta)$
3.  $\mathrm{l}'(\theta) = \frac{\mathrm{d}}{\mathrm{d}\theta} \mathrm{l}(\theta)$
4. Set  $l^{\prime}(\theta) = 0$

Incomplete Data

[tbl-14.md](tbl-14.md)

Special Cases

[tbl-15.md](tbl-15.md)

Uniform Distribution on  $(0,\theta)$ :

-  $\tilde{\theta} = \max (\mathrm{x}_1,\mathrm{x}_2,\dots ,\mathrm{x}_n)$

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM-S Formula Sheet

---

<!-- page 9 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM-S Formula Sheet 10

# Introduction to Credibility

## Classical Credibility

a.k.a. Limited Fluctuation Credibility

### Full Credibility

# of exposures needed for full credibility, $n_e$:

Full credibility of aggregate claims:

$$
n_e = \left[ \frac{Z_{(1+p)/2}}{k} \right]^2 \left( CV_S^2 \right)
$$

# of claims needed for full credibility, $n_c$:

Full credibility of aggregate claims:

$$
n_c = \left[ \frac{Z_{(1+p)/2}}{k} \right]^2 \left( \frac{\sigma_N^2}{\mu_N} + CV_S^2 \right)
$$

- Full credibility of claim frequency: set $CV_S^2 = 0$
- Full credibility of claim severity:

$$
\begin{array}{l}
\text{set } \frac{\sigma_N^2}{\mu_N} = 0 \\
n_c = n_e \cdot \mu_N \iff n_e = \frac{n_c}{\mu_N}
\end{array}
$$

### Partial Credibility

Credibility premium: $P_C = Z\bar{x} + (1 - Z)M = M + Z(\bar{x} - M)$

where

- M: manual premium
- Z: credibility factor/credibility

Square Root Rule: $Z = \sqrt{\frac{n}{n_e}} = \sqrt{\frac{n'}{n_c}}$

where

- n: actual # of exposures
- $n'$: actual # of claims

# Pricing and Reserving for Short-Term Insurance Coverages

## Data Preparation for Ratemaking Losses

![img-1.jpeg](img-1.jpeg)

Incurred losses for CY i: $L_i^I = L_i^P + R_i - R_{i-1}$ where $R_i$ is the reserves at the end of CY i

Incurred losses for AY or PY i: $L_i^I = L_i^P + R_i$ where $R_i$ is the reserves as of the valuation date

### Expenses and Profit

Variable Expense Ratio: $V = \frac{E_V}{P}$

Fixed Expense Ratio: $F = \frac{E_F}{P}$

Permissible Loss Ratio: $PLR = 1 - V - Q_T$, where $Q_T$ is the target profit and contingencies ratio

## Premium

![img-2.jpeg](img-2.jpeg)

Unearned premium for CY i:

$$
P_i^U = P_i^W - P_i^E + P_{i-1}^U
$$

## Extension of Exposures Method

Recalculates the premiums of historical policies under the current rate level

## Parallelogram Method

Calculates average factors to be applied to the aggregate historical premiums to make them on-level

## Ratemaking

### Loss Ratio Method

Indicated Avg. Rate Change = $\frac{LR + F}{1 - V - Q_T} - 1$

### Pure Premium Method

a.k.a. Loss Cost Method

Indicated Avg. Rate = $\frac{\bar{L} + \bar{E}_F}{1 - V - Q_T}$

---

<!-- page 10 -->

coachingactuaries

ASTAM

Updated 10/02/25

Note: Formulas marked with * will be provided on the exam.

# Severity &amp; Aggregate Models

## Mixtures

### Special Mixtures

If $(N \mid \lambda) \sim$ Poisson $(\lambda)$ where $\Lambda \sim$ Gamma $(\alpha, \theta)$, then $N \sim$

If $(X \mid \theta) \sim$ Normal $(\theta, v)$ where $\Theta \sim$ Normal $(\mu, a)$, then $X \sim$

If $(X \mid q) \sim$ Bernoulli $(q)$ where $Q \sim$ Beta $(a, b)$, then $X \sim$

## Splices

Note: The coefficients may not sum to 1. To determine the coefficients:

- $\bullet$
- $\bullet$

## Frailty Models

$$
\mathrm{h}(\mathrm{x} \mid \Lambda) = \Lambda \cdot \mathrm{a}(\mathrm{x})
$$

$$
\mathrm{S}(\mathrm{x}) = \quad , \text{where}
$$

## Extreme Value Theory

### Tail Weight

1. positive raw moments $\Rightarrow$ heavier tail
2. If $\lim_{x\to \infty} = \infty$ or $\lim_{x\to \infty} = \infty$, then numerator has a heavier tail.
3. $\mathrm{h}(\mathrm{x})$ as $\mathrm{x}\uparrow \Rightarrow$ heavy tail
4. $\mathrm{e}(\mathrm{d})$ as $\mathrm{d}\uparrow \Rightarrow$ heavy tail

## Block Maxima Approach

Generalized Extreme Value (GEV)

### Distribution:

- Gumbel: $\xi$ 0
- Fréchet: $\xi$ 0
- Weibull EV: $\xi$ 0

X's distribution is in the MDA of the GEV distribution if and only if

$$
\lim_{n \to \infty} n \cdot S_X(c_n x + d_n) = \left\{ \begin{array}{c c} &amp; , \quad \xi \neq 0 \\ &amp; , \quad \xi = 0 \end{array} \right.
$$

### Considerations when estimating GEV parameters:

- Fewer but larger blocks
- $\bigcirc$
- $\bigcirc$
- More but smaller blocks
- $\bigcirc$
- $\bigcirc$

## Points Over Threshold (POT) Approach

Generalized Pareto Distribution (GPD):

For $X \sim$ GPD $(\xi, \beta)$ where $\xi &lt; 1$, $E[X] = \frac{\beta}{1 - \xi}$*

### Empirical Mean Excess Loss:

$$
\bar{e}(d) =
$$

### Risk Measures:

$$
\Pr(X &gt; x) =
$$

$$
Q_\alpha(X) =
\begin{cases}
d + \frac{\beta}{\xi} \left( \left[ \frac{S_X(d)}{1 - \alpha} \right]^\xi - 1 \right), &amp; \xi \neq 0 \\
, &amp; \xi = 0
\end{cases}
$$

$$
ES_\alpha = \frac{Q_\alpha(X) + \beta - \xi d}{1 - \xi}
$$

### The Hill Estimator:

$$
\tilde{\alpha}_j^H = \left( \frac{\sum_{k=1}^n \ln x_{(k)}}{n - j + 1} - \ln x_{(j)} \right)^{-1}
$$

$$
\hat{S}^H(x) =
$$

### Relationship Between GEV and GPD

$$
G_{\xi, \beta}(y) = 1 + \ln H_\xi \left( \frac{y}{\beta} \right)
$$

If $e_X(d)$ has a , then $0 &lt; \xi &lt; 1$,

- X is in MDA, and
- excess loss follows distribution.

If $e_X(d)$ has a , then $\xi = 0$,

- X is in MDA, and
- excess loss follows distribution.

If $e_X(d)$ has a , then $\xi &lt; 0$,

- X is in MDA, and
- excess loss follows distribution.

If $e_X(d)$ has a , then $\xi &lt; 0$,

- X is in MDA, and
- excess loss follows distribution.

## Misc. Topics on Aggregate Models

### Moment and Probability Generating Functions

MGF: $M_X(z) =$

PGF: $P_X(z) =$

### Sum of $n$ independent random variables

$M_{S_n}(z) = , \quad P_{S_n}(z) =$

### Sum of $n$ i.i.d. random variables

$M_{S_n}(z) = , \quad P_{S_n}(z) =$

### Compound models

$M_S(z) = , \quad P_S(z) =$

### Impact of Deductibles on Claim Frequency

For $v = \Pr(X &gt; d)$,

[tbl-16.md](tbl-16.md)

### Sum of Compound Poisson Models

The sum of independent compound Poisson models is also a compound Poisson model, with

- Frequency =
- Severity =

### Discretization

Let $Y$ be the discretized version of $X$, and $h$ be the span.

### Method of Rounding:

$$
\Pr(Y = y) =
$$

for $y = 0, h, 2h, \ldots$

### Method of Local Moment Matching:

$$
\Pr(Y = 0) =
$$

and, for $y = h, 2h, \ldots$

$$
\Pr(Y = y) =
$$

$$
=
$$

where $y^{+-} = y - h$ and $y^{++} = y + h$.

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM-S Formula Sheet

---

<!-- page 11 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM-S Formula Sheet 12

# Construction &amp; Selection of Parametric Models

## Variance of MLE

### Fisher's Information

**One Parameter:**

$$
I(\theta) = \frac{1}{\sqrt{1 - \alpha}} \cdot \frac{1}{\sqrt{1 - \alpha}} = \frac{1}{\sqrt{1 - \alpha}} \cdot \frac{1}{\sqrt{1 - \alpha}} = \frac{1}{\sqrt{1 - \alpha}} \cdot \frac{1}{\sqrt{1 - \alpha}} = \frac{1}{1 + \alpha}
$$

### Delta Approximation

**One-Variable:**

$$
\operatorname{Var}\left[g(\tilde{\theta})\right] \approx
$$

### Two-Variable:

$$
\operatorname{Var}\left[g(\tilde{\alpha}, \tilde{\theta})\right] \approx
$$

## Normal Confidence Interval

## Graphical Analyses

### D(x) Plot

Graph the difference between empirical CDF and fitted CDF

![img-3.jpeg](img-3.jpeg)

Peak: $D(x_j) =$
Valley: $D(x_j^-) =$

where

and

p-p Plot

Coordinates: $\left( \begin{array}{l l} &amp; \\ &amp; \end{array} \right)$

where

## Hypothesis Tests

$H_0$: null hypothesis
$H_1$: alternative hypothesis
Reject $H_0$ when
- test statistic or
- p-value

[tbl-17.md](tbl-17.md)

## Hypothesis Tests: Kolmogorov-Smirnov

### Kolmogorov-Smirnov Test

Test statistic: $D =$

If data is left-truncated at d, then

, for

If data is right-censored at u, then

### Kolmogorov-Smirnov Test Properties

-
-
-
-
-
-
-

## Hypothesis Tests: Chi-Square

### Chi-Square Goodness-of-Fit Test

Test statistic: $\chi^2 =$

=

where
- k: # of groups
- $E_j$: expected # of observations in group j
- $O_j$: actual # of observations in group j
Degrees of freedom = k - 1 - r where
- r: # of estimated parameters

### Chi-Square Goodness-of-Fit Test Properties

-
-
-
-
-
-
-

## Hypothesis Tests: Likelihood Ratio

Test statistic: $T =$

Degrees of freedom

=

## Score-Based Approaches

- K-S test statistic
- chi-square test statistic
- chi-square p-value
- maximized likelihood
- SBC/BIC
- AIC

[tbl-18.md](tbl-18.md)

where

l: log-likelihood
r: # of estimated parameters
n: sample size

---

<!-- page 12 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM-S Formula Sheet 13

# Credibility

## Bayesian Credibility

### Model Distribution

Model density function: $f(x \mid \theta)$

### Prior Distribution

Prior density function: $\pi(\theta)$

### Posterior Distribution

Posterior density function:

$$
\pi(\theta \mid \text{data}) =
$$

Note: Use to check if $(\theta \mid \text{data})$ follows a distribution in the exam tables to skip integration.

### Predictive Distribution

Predictive density function: $f(x \mid \text{data})$

Predictive Mean =

### Loss Function

[tbl-19.md](tbl-19.md)

## Bühlmann Credibility

### Assumptions:

1.

2.

Expected Hypothetical Mean (EHM):

$$
\mu =
$$

Expected Process Variance (EPV):

$$
v =
$$

Variance of Hypothetical Mean (VHM):

$$
a =
$$

Bühlmann k: $k =$

Credibility Factor: $Z =$

Credibility Premium: $P_C =$

= Note: and have the same n.

## Bühlmann-Straub Credibility Assumptions

1.

2.

## Bühlmann As Least Squares Estimate of Bayesian

Minimize where

$Y_x$: Bayesian estimate given $X_1 = x$

$\hat{Y}_x$: Bühlmann estimate given $X_1 = x$

### Properties of a Bayesian/Bühlmann graph

-
-
-
-

---

<!-- page 13 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM-S Formula Sheet 14

# Empirical Bayes

## Non-Parametric Methods

### Uniform Exposures

$$
\hat{\mu} = \frac{\sum_{i=1}^{r} \sum_{j=1}^{n} x_{ij}}{r \cdot n} = \bar{x} *
$$

$$
\hat{v} = \frac{\sum_{i=1}^{r} \sum_{j=1}^{n} (x_{ij} - \bar{x}_i)^2}{r(n-1)} *
$$

$$
\hat{a} = \frac{\sum_{i=1}^{r} (\bar{x}_i - \bar{x})^2}{r - 1} - \frac{\hat{v}}{n} *
$$

### Non-uniform Exposures

$$
\hat{\mu}_{\text{cred}} = \frac{\sum_{i=1}^{r} \hat{Z}_i \bar{x}_i}{\sum_{i=1}^{r} \hat{Z}_i} *
$$

$$
\hat{v} = \frac{\sum_{i=1}^{r} \sum_{j=1}^{n_i} m_{ij} (x_{ij} - \bar{x}_i)^2}{\sum_{i=1}^{r} (n_i - 1)} *
$$

$$
\hat{a} = \frac{\sum_{i=1}^{r} m_i (\bar{x}_i - \bar{x})^2 - \hat{v}(r - 1)}{m - m^{-1} \sum_{i=1}^{r} m_i^2} *
$$

Credibility premium for a risk in Class i:

$$
\hat{P}_C =
$$

Note: and have the same $n$.

### Balancing the Estimators

Estimate EHM as: $\hat{\mu} =$

# Empirical Bayes

## Semi-Parametric Methods

To estimate $v$:

[tbl-20.md](tbl-20.md)

To estimate $\mu$ and $a$, use the non-parametric method formulas shown above.

# Reserving for Short-Term Insurance Coverage

### Outstanding claims reserves (OCR)

Possible reasons of delay:

-
-
-

Main components of OCR:

-
-

## The Chain Ladder Method

1.

2.

3.

4.

## Discounting

Discount projected claims from midyear of payment to the end of CY I.

$$
\hat{R}_i =
$$

### Tail

$$
\hat{\beta}_j = \frac{1}{\hat{\lambda}_j} *; \quad \hat{\beta}_j = 1
$$

$$
\hat{\gamma}_0 = \hat{\beta}_0; \quad \hat{\gamma}_j = \hat{\beta}_j - \hat{\beta}_{j-1} *
$$

### Inflation

1.

2.

3.

4.

# Testing the CL Assumptions

### Assumptions

1.

2.

### Testing for Correlated Development Factors

#### Pearson Correlation:

For each $j$, calculate test statistic

$$
T_j = r_j \sqrt{\frac{n_j - 2}{1 - r_j^2}} *
$$

where $r_j$ is the between consecutive vectors of $f_{i,j}$ and $n_j$ is the sample size.

Then, perform a two-tailed test based on

$$
v_j =
$$

with $v_j =$

degrees of freedom.

#### Spearman's Rank Correlation:

Repeat Pearson correlation, except instead of $f_{i,j}$, use

#### Combining $T_j$'s into one single test:

$$
T = \frac{\sum_{v_j \geq 3} T_j \cdot \frac{v_j - 2}{v_j}}{\sum_{v_j \geq 3} \frac{v_j - 2}{v_j}} *
$$

$$
E[T] = 0
$$

$$
\operatorname{Var}[T] = \frac{1}{\sum_{v_j \geq 3} \frac{v_j - 2}{v_j}} *
$$

Perform a two-tailed test based on $T \sim$ Normal(0, Var[T]).

### Testing for Calendar Year Effects

1.

2.

3.

4. $Z_k = \min(S_k, L_k) *$

$$
E[Z_k] = \frac{n_k}{2} - \binom{n_k - 1}{m_k} \cdot \frac{n_k}{2^{n_k}} *
$$

$$
\operatorname{Var}[Z_k] = \frac{n_k (n_k - 1)}{4}
$$

$$
- \binom{n_k - 1}{m_k} \cdot \frac{n_k (n_k - 1)}{2^{n_k}} + E[Z_k] - E[Z_k]^2 *
$$

5. $Z = \sum_{k=1}^{1-1} Z_k *$

$$
E[Z] = \sum_{k=1}^{1-1} E[Z_k] *
$$

$$
\operatorname{Var}[Z] = \sum_{k=1}^{1-1} \operatorname{Var}[Z_k] *
$$

6. Perform a two-tailed test based on $Z \sim$

---

<!-- page 14 -->

© 2025 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM-S Formula Sheet 15

# The Bornhuetter-Ferguson Method

$$
\tilde{C}_{i,j} =
$$

where

$$
\tilde{C}_{i,j+1} =
$$

## Assumptions

1.

•
•
we have

2.

# The Bühlmann-Straub Credibility Model

$$
\tilde{C}_{i,j}^{\mathrm{BS}} =
$$

where

$$
\begin{array}{l}
\tilde{\mu} = \frac{\sum_{j=0}^{I} Z_j \tilde{C}_{i,j}}{\sum_{j=0}^{I} Z_j} * \\
\tilde{\nu} = \frac{1}{I} \sum_{i=0}^{I-1} s_i^2 * \\
\tilde{a} = \frac{\sum_{j=0}^{I} m_j \left(\tilde{C}_{i,j} - \tilde{C}\right)^2 - \tilde{\Gamma}\nu}{m - \frac{1}{m} \sum_{j=0}^{I} m_j^2} * \\
Z_j = \frac{\tilde{\beta}_{I-j}}{\tilde{\beta}_{I-i} + \frac{\tilde{\nu}}{\tilde{a}}} * \\
s_i^2 = \frac{1}{I-i} \sum_{j=0}^{I-1} \tilde{Y}_j \left(\frac{X_{i,j}}{\tilde{Y}_j} - \tilde{C}_{i,j}\right)^2 * \\
m_j = \tilde{\beta}_{I-j} * \\
m = \sum_{i=0}^{I} m_j * \\
\tilde{C} = \frac{\sum_{j=0}^{I} C_{i,j-i}}{\sum_{j=0}^{I} m_j} * \\
\tilde{C}_{i,j}^{\mathrm{BS2}} = \\
=
\end{array}
$$

where

## Assumptions

1.
2.
3.

# The Poisson Model

$$
\tilde{C}_{i,j}^{\mathrm{P}} =
$$

If $\tilde{\mu}_i$ is estimated the same way as the BF method, Poisson method = .

If the parameters are estimated using the MLE, Poisson method = .

## Assumptions

1.
2.

# Frequency-Severity Models

## Simple way:

1.
2.
3.

## Preferred way:

1.
2.
3.

# Mack's Model

$$
\tilde{\sigma}_j^2 = \frac{\sum_{i=0}^{J-1-j} C_{i,j} \left(f_{i,j} - \tilde{f}_j\right)^2}{I - 1 - j} * \text{If } I = J, \text{ then } \tilde{\sigma}_{J-1}^2 =
$$

$$
\mathrm{MSEP}\left(\tilde{R}_i \mid \mathcal{D}_I\right) \approx \tilde{C}_{i,j}^2 \sum_{j=I-j}^{J-1} \frac{\tilde{\sigma}_j^2}{\tilde{f}_j^2} \left(\frac{1}{\tilde{C}_{i,j}} + \frac{1}{\tilde{S}_j}\right) * \\
\mathrm{MSEP}\left(\tilde{R} \mid \mathcal{D}_I\right) \approx \sum_{i=1}^{I} \mathrm{MSEP}\left(\tilde{R}_i \mid \mathcal{D}_I\right) \\
+ 2 \sum_{i=1}^{I-1} \tilde{C}_{i,j} \sum_{j=I-i}^{J-1} \frac{\tilde{\sigma}_j^2}{\tilde{f}_j^2 \tilde{S}_j} \left(\sum_{i=i+1}^{I} \tilde{C}_{i,j}\right) * \\
\text{where } \tilde{S}_j = \text{.}
$$

## Assumptions

1.
2.
3.
4.

# Overdispersed Poisson Model

## Assumptions

1.
2.

---

<!-- page 15 -->

[tbl-21.md](tbl-21.md)

## Pricing for Short-Term Insurance Coverage

### Ratemaking

**Loss Ratio Method**

Indicated Avg. Rate Change

=

Indicated Relativity

=

Indicated Base Rate =

Off-Balance Factor

=

### Pure Premium Method

Indicated Avg. Rate =

Avg. Relativity

Adj.  $\bar{L}_{\mathrm{i}} =$

Indicated Relativity

=

Indicated Base Rate

=

**Credibility-Weighted Relativities**

### Other Topics

**Limited Average Severity**

$$
\mathrm {L A S} (\mathrm {u}) =
$$

=

where  $n_u$  is the number of losses greater than  $u$ .

Note:  $LAS(u)$  is the empirical version of  $E[X \wedge u]$

**Increased Limit Factor**

$$
\mathrm {I L F} =
$$

- b: base-level limit
- u: increased limit

Note: Risk load (RL) function will be provided by the question if needed.

Indicated Relativity =

**Loss Elimination Ratio**

$$
\mathrm {L E R} _ {\mathrm {d}} =
$$

- b: base-level deductible
- d: increased deductible

Indicated Relativity =

© 2025 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM-S Formula Sheet 16