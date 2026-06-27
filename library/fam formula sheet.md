<!-- source: fam formula sheet.pdf | mistral ocr | tables inlined -->

# fam formula sheet

<!-- page 0 -->

coachingactuaries

FAM-S

Updated 09/10/25

# Short-Term Insurance and Reinsurance Coverages

## Coverage Modification and Reinsurance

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
D = \left\{ \begin{array}{l l} d, &amp; X \leq a \\ d \left(\frac {b - X}{b - a}\right), &amp; a &lt; X \leq b \\ 0, &amp; X &gt; b \end{array} \right.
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

### Coinsurance, α

$$
Y = \alpha X
$$

### Deductible, Policy Limit, and Coinsurance

$$
Y = \left\{ \begin{array}{c c} 0, &amp; X \leq d \\ \alpha (X - d), &amp; d &lt; X \leq m \\ u, &amp; X &gt; m \end{array} \right.
$$

where

- d: ordinary deductible (set to 0 if not applicable)
- u: policy limit (set to ∞ if not applicable)
- α: coinsurance (set to 1 if not applicable)
- m: maximum covered loss, i.e. m = $\frac{u}{\alpha} + d$

## Reinsurance

- Facultative: Used for ceding individual risks.
- Treaty: Used for ceding all risks in a specific line or class of business.
- Quota share: Both parties share a percentage of the total risk.
- Surplus share: Both parties share a percentage of the total risk above the retention limit.
- Excess of loss: The reinsurer is responsible for the claim amounts exceeding the retention limit.

## Severity, Frequency, and Aggregate Models

### Basics

#### CDFs, Survival Functions, and Hazard Functions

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

$k^{\text{th}}$ moment: $\mu_k' = E[X^k]$ ; $\mu_1' = \mu$

$k^{\text{th}}$ central moment: $\mu_k = E[(X - \mu)^k]$

$$
\begin{array}{l} \operatorname {V a r} [ X ] = \sigma^ {2} = \mu_ {2} \\ \operatorname {V a r} [ g (X) ] = E [ g (X) ^ {2} ] - E [ g (X) ] ^ {2} \\ \end{array}
$$

Covariance: $\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y]$

Coefficient of variation: $CV = \frac{\sigma}{\mu}$

Skewness = $\frac{\mu_3}{\sigma^3}$ ; Kurtosis = $\frac{\mu_4}{\sigma^4}$

### Conditional Distributions

$$
\Pr (A \mid B) = \frac {\Pr (A \cap B)}{\Pr (B)}
$$

$$
f _ {X | j &lt; X &lt; k} (x) = \frac {f _ {X} (x)}{\Pr (j &lt; X &lt; k)},
$$

where $j &lt; x &lt; k$

### Law of Total Probability

$$
\Pr (X = x) = E _ {Y} [ \Pr (X = x \mid Y) ]
$$

### Law of Total Expectation

$$
E _ {X} [ X ] = E _ {Y} \left[ E _ {X} [ X \mid Y ] \right]
$$

### Law of Total Variance

$$
\operatorname {V a r} _ {\mathrm {X}} [ \mathrm {X} ] = \mathrm {E} _ {\mathrm {Y}} \left[ \operatorname {V a r} _ {\mathrm {X}} [ \mathrm {X} \mid \mathrm {Y} ] \right] + \operatorname {V a r} _ {\mathrm {Y}} \left[ \mathrm {E} _ {\mathrm {X}} [ \mathrm {X} \mid \mathrm {Y} ] \right]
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

Empirical $100p^{\mathrm{th}}$ percentile: $\pi_{\mathfrak{p}} = \mathbf{x}_{([\mathfrak{np}])}$

Sample mean: $\overline{x} = \frac{\sum_{i=1}^{n} x_i}{n}$

Biased sample variance:

$$
\begin{array}{l} \operatorname {V a r} [ X ] = \frac {\sum_ {i = 1} ^ {n} \left(x _ {i} - \bar {x}\right) ^ {2}}{n} \\ = \frac {\sum_ {i = 1} ^ {n} x _ {i} ^ {2}}{n} - \bar {x} ^ {2} \\ \end{array}
$$

Unbiased sample variance:

$$
\begin{array}{l} s ^ {2} = \frac {\sum_ {i = 1} ^ {n} \left(x _ {i} - \bar {x}\right) ^ {2}}{n - 1} \\ = \frac {n}{n - 1} \cdot \operatorname {V a r} [ X ] \\ \end{array}
$$

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet 1

---

<!-- page 1 -->

# Severity Models

Incomplete Gamma Function

$$
\Gamma (\alpha ; x) = 1 - \Pr (N &lt;   \alpha)
$$

where  $\mathrm{N}\sim \mathrm{Poisson}(\lambda = \mathrm{x})$

Uniform (a, b)

$$
\mathrm {E} [ \mathrm {X} ] = \frac {\mathrm {a} + \mathrm {b}}{2} \quad \operatorname {V a r} [ \mathrm {X} ] = \frac {(\mathrm {b} - \mathrm {a}) ^ {2}}{1 2}
$$

Special Distribution Shortcuts

[tbl-0.md](tbl-0.md)

Distributions Relationship

[tbl-1.md](tbl-1.md)

Sum of Independent Random Variables

[tbl-2.md](tbl-2.md)

# Roles of Parameters

Shape parameter: affects the general shape of the distribution

Scale parameter: parameter that is multiplied by a positive constant when a random variable is multiplied by that same constant, while all other parameters are unchanged

- To scale any continuous distribution on the exam table except lognormal, inverse Gaussian, and log- $t$ , scale the parameter  $\theta$
To scale a normal distribution,

$$
\mathrm {X} \sim \text {N o r m a l} (\mu , \sigma^ {2})
$$

$$
\Downarrow
$$

$$
c X \sim \text {N o r m a l} (c \mu , (c \sigma) ^ {2})
$$

- To scale a lognormal distribution,

$$
\mathrm {X} \sim \text {L o g n o r m a l} (\mu , \sigma^ {2})
$$

$$
\Downarrow
$$

$$
c X \sim \text {L o g n o r m a l} (\mu + \ln c, \sigma^ {2})
$$

Discrete Mixtures

$$
f _ {X} (x) = \sum_ {i = 1} ^ {n} w _ {i} \cdot f _ {X _ {i}} (x) \text { where } \sum_ {i = 1} ^ {n} w _ {i} = 1
$$

Bernoulli Shortcut

If  $X = \left\{ \begin{array}{ll}\alpha , &amp; \mathrm{Probability} = q\\ b, &amp; \mathrm{Probability} = 1 - q \end{array} \right.$  then  $\operatorname {Var}[X] = (a - b)^2 q(1 - q)$

# Severity Models w/ Coverage Modifications

$\mathrm{Y}^{\mathrm{L}}$  : Payment per loss

Policy Limits, u

$$
\begin{array}{l} \mathrm {Y} ^ {\mathrm {L}} = \mathrm {X} \wedge \mathrm {u} = \left\{ \begin{array}{l l} \mathrm {X}, &amp; \mathrm {X} &lt;   \mathrm {u} \\ \mathrm {u}, &amp; \mathrm {X} \geq \mathrm {u} \end{array} \right. \\ \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {L}}\right) ^ {\mathrm {k}} \right] = \mathrm {E} \left[ (\mathrm {X} \wedge \mathrm {u}) ^ {\mathrm {k}} \right] \\ = \int_ {0} ^ {u} x ^ {k} f (x) d x + u ^ {k} \cdot S (u) \\ = \int_ {0} ^ {u} k x ^ {k - 1} S (x) d x \\ \end{array}
$$

Increased Limit Factor, ILF =  $\frac{\mathrm{E}[\mathrm{X}\wedge\mathrm{u}]}{\mathrm{E}[\mathrm{X}\wedge\mathrm{b}]}$

-  $b$ : original limit
-  $u$ : increased limit

Deductibles, d

Ordinary deductible:

$$
\begin{array}{l} \mathrm {Y} ^ {\mathrm {L}} = (\mathrm {X} - \mathrm {d}) _ {+} = \left\{ \begin{array}{l l} 0, &amp; \mathrm {X} &lt;   \mathrm {d} \\ \mathrm {X} - \mathrm {d}, &amp; \mathrm {X} \geq \mathrm {d} \end{array} \right. \\ \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right] = \mathrm {E} \left[ (\mathrm {X} - \mathrm {d}) _ {+} \right] = \mathrm {E} [ \mathrm {X} ] - \mathrm {E} [ \mathrm {X} \wedge \mathrm {d} ] \\ \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {L}}\right) ^ {\mathrm {k}} \right] = \mathrm {E} \left[ (\mathrm {X} - \mathrm {d}) _ {+} ^ {\mathrm {k}} \right] \\ = \int_ {d} ^ {\infty} (x - d) ^ {k} f (x) d x \\ = \int_ {d} ^ {\infty} k (x - d) ^ {k - 1} S (x) d x \\ \end{array}
$$

Loss elimination ratio:  $\mathrm{LER} = \frac{\mathrm{E}[\mathrm{X}\wedge\mathrm{d}]}{\mathrm{E}[\mathrm{X}]}$

Franchise deductible:

$$
\begin{array}{l} \mathrm {Y} ^ {\mathrm {L}} = \left\{ \begin{array}{l l} 0, &amp; \mathrm {X} \leq \mathrm {d} \\ \mathrm {X}, &amp; \mathrm {X} &gt; \mathrm {d} \end{array} \right. \\ \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {L}} \right] = \mathrm {E} \left[ (\mathrm {X} - \mathrm {d}) _ {+} \right] + \mathrm {d} \cdot \mathrm {S} (\mathrm {d}) \\ \end{array}
$$

Payment per Payment

$\mathrm{Y}^{\mathrm{P}}$  : Payment per payment

$$
\begin{array}{l} \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {P}}\right) ^ {k} \right] = \frac {\mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {L}}\right) ^ {k} \right]}{\mathrm {S} (\mathrm {d})} \\ \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {L}}\right) ^ {\mathrm {k}} \right] = \mathrm {E} \left[ \left(\mathrm {Y} ^ {\mathrm {P}}\right) ^ {\mathrm {k}} \right] \cdot \mathrm {S} (\mathrm {d}) \\ \end{array}
$$

With ordinary deductible  $d$

$$
\begin{array}{l} \mathrm {E} \left[ \mathrm {Y} ^ {\mathrm {P}} \right] = \mathrm {e} (\mathrm {d}) = \mathrm {E} \left[ \mathrm {X} - \mathrm {d} \mid \mathrm {X} &gt; \mathrm {d} \right] \\ = \frac {\mathrm {E} [ (\mathrm {X} - \mathrm {d}) _ {+} ]}{\mathrm {S} (\mathrm {d})} \\ \end{array}
$$

Special Shortcuts for  $\mathrm{e}(\mathrm{d})$

[tbl-3.md](tbl-3.md)

The Ultimate Formula

$$
\begin{array}{l} \mathrm {E} [ \mathrm {Y} ^ {\mathrm {L}} ] \\ = \alpha (1 + r) \left(E \left[ X \wedge \frac {m}{1 + r} \right] - E \left[ X \wedge \frac {d}{1 + r} \right]\right) \\ \end{array}
$$

where

d: deductible (set to 0 if not applicable)
u: policy limit (set to  $\infty$  if not applicable)
$\alpha$  : coinsurance (set to 1 if not applicable)
r: inflation rate (set to 0 if not applicable)
m: maximum covered loss, i.e.  $\mathrm{m} = \frac{\mathrm{u}}{\alpha} + \mathrm{d}$

# Frequency Models

Distributions Relationship

[tbl-4.md](tbl-4.md)

Sum of Independent Random Variables

[tbl-5.md](tbl-5.md)

(a,b,0) Class Property

$$
\frac {p _ {n}}{p _ {n - 1}} = a + \frac {b}{n}, \text { for } n = 1, 2, \dots
$$

Note: Included in exam table Appendix B.2.

Choosing from (a, b, 0) Class

Two methods to fit data to an (a, b, 0) class distribution:

Method 1: Compare  $\overline{\mathbf{x}}$  and  $\mathbf{s}^2$
Method 2: Observe the slope of  $\frac{\mathrm{km}_k}{n_{k - 1}}$

[tbl-6.md](tbl-6.md)

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet

---

<!-- page 2 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 3

# Zero-Truncated Distributions

$$
\mathrm{p_n^T} = \frac{1}{1 - \mathrm{p_0}} \mathrm{p_n}, \text{ for } n = 1, 2, \dots
$$

$$
\mathrm{E}[(\mathrm{N^T})^k] = \frac{1}{1 - \mathrm{p_0}} \mathrm{E}[\mathrm{N^k}]
$$

# Zero-Modified Distributions

$$
\begin{array}{l}
\mathrm{p_n^M} = (1 - \mathrm{p_0^M}) \mathrm{p_n^T}, \text{ for } n = 1, 2, \dots \\
= \frac{1 - \mathrm{p_n^M}}{1 - \mathrm{p_0}} \mathrm{p_n}
\end{array}
$$

$$
\begin{array}{l}
\mathrm{E}[(\mathrm{N^M})^k] = (1 - \mathrm{p_0^M}) \mathrm{E}[(\mathrm{N^T})^k] \\
= \frac{1 - \mathrm{p_0^M}}{1 - \mathrm{p_0}} \mathrm{E}[\mathrm{N^k}]
\end{array}
$$

# Aggregate Models

## Collective Risk Model

If $S = \sum_{i=1}^{N} X_i$ for independent $N$ and $X$, then:

- $\mathrm{E}[S] = \mathrm{E}[N] \mathrm{E}[X]$
- $\operatorname{Var}[S] = \operatorname{E}[N] \operatorname{Var}[X] + \operatorname{Var}[N] \operatorname{E}[X]^2$

## Normal Approximation

Approximate S as Normal (E[S], Var[S])

## Lognormal Approximation

Approximate S as lognormal with parameters found by equating E[S] and Var[S] to lognormal mean and variance

## Aggregate Payments

$$
S = \sum_{i=1}^{N} Y^L = \sum_{i=1}^{N'} Y^P;
$$

- $\mathrm{E}[S] = \mathrm{E}[N] \mathrm{E}[Y^L] = \mathrm{E}[N'] \mathrm{E}[Y^P]$
- $\operatorname{Var}[S] = \operatorname{E}[N] \operatorname{Var}[Y^L] + \operatorname{Var}[N] \operatorname{E}[Y^L]^2$

$$
= \operatorname{E}[N'] \operatorname{Var}[Y^P] + \operatorname{Var}[N'] \operatorname{E}[Y^P]^2}
$$

## Risk Measures

### Value-at-Risk (VaR)

$$
\mathrm{VaR_p}(X) = \pi_p = \mathrm{F}_X^{-1}(p)
$$

### Tail-Value-at-Risk (TVaR)

$$
\begin{array}{l}
\mathrm{TVaR_p}(X) = \mathrm{E}[X \mid X &gt; \mathrm{VaR_p}(X)] \\
= \mathrm{VaR_p}(X) + \mathrm{e}[\mathrm{VaR_p}(X)]
\end{array}
$$

[tbl-7.md](tbl-7.md)

## Coherence

$\rho(X)$ is coherent if it satisfies the properties below:

- Translation invariance: $\rho(X + c) = \rho(X) + c$

- Positive homogeneity: $\rho(cX) = c \cdot \rho(X)$
- Subadditivity: $\rho(X + Y) \leq \rho(X) + \rho(Y)$
- Monotonicity: $\rho(X) \leq \rho(Y)$, if $\operatorname{Pr}(X \leq Y) = 1$

VaR is not coherent because it fails subadditivity.

TVaR is coherent.

## Tail Weight

Fewer positive raw moments $\Rightarrow$ heavier tail

# Parametric Estimation

## Maximum Likelihood Estimators

### Steps to Calculating MLE

1. $\mathrm{L}(\theta) = \prod \mathrm{f}(x)$
2. $\mathrm{l}(\theta) = \ln \mathrm{L}(\theta)$
3. $\mathrm{l}'(\theta) = \frac{\mathrm{d}}{\mathrm{d}\theta} \mathrm{l}(\theta)$
4. $\operatorname{Set} \mathrm{l}'(\theta) = 0$

### Incomplete Data

[tbl-8.md](tbl-8.md)

### Special Cases

[tbl-9.md](tbl-9.md)

Uniform Distribution on $(0, \theta)$:

- $\bar{\theta} = \max(x_1, x_2, \dots, x_n)$

# Introduction to Credibility

## Classical Credibility

a.k.a. Limited Fluctuation Credibility

## Full Credibility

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
n_c = n_e \cdot \mu_N \quad \Leftrightarrow \quad n_e = \frac{n_c}{\mu_N}
\end{array}
$$

## Partial Credibility

Credibility premium: $P_C = Z\bar{x} + (1 - Z)M = M + Z(\bar{x} - M)$

where

- M: manual premium
- Z: credibility factor/credibility

Square Root Rule: $Z = \sqrt{\frac{n}{n_e}} = \sqrt{\frac{n'}{n_c}}$

where

- n: actual # of exposures
- $n'$: actual # of claims

---

<!-- page 3 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 4

# Pricing and Reserving for Short-Term Insurance Coverages

## Loss Reserving

### Expected Loss Ratio Method

1. $\hat{\mathrm{L}}^{\mathrm{ult.}} = \mathrm{P}^{\mathrm{E}} \cdot \mathrm{ELR}$
2. $\mathrm{R} = \hat{\mathrm{L}}^{\mathrm{ult.}} - \mathrm{L}^{\mathrm{P}}$

### Chain-Ladder Method

a.k.a. Loss Development/Triangle Method

1. $f_{i}^{\mathrm{ult.}} = \prod_{k = t + 1}^{\infty}f_{k}$
2. $\hat{\mathrm{L}}_{\mathrm{i}}^{\mathrm{ult.}} = \mathrm{L}_{\mathrm{Lt}}\cdot \hat{\mathrm{f}}_{\mathrm{i}}^{\mathrm{ult.}}$
3. $\mathrm{R} = \hat{\mathrm{L}}^{\mathrm{ult.}} - \mathrm{L}^{\mathrm{P}}$

### Bornhuetter-Ferguson Method

$$
R = P ^ {E} \cdot E L R \cdot \left(1 - \frac {1}{f ^ {\text {u l t .}}}\right)
$$

where $f^{\mathrm{ult.}}$ is calculated based on the chain-ladder method

Alternatively,

$$
\mathrm {R} = \mathrm {w} \cdot \mathrm {R} _ {\mathrm {C L}} + (1 - \mathrm {w}) \cdot \mathrm {R} _ {\mathrm {L R}} \text { where } \mathrm {w} = \frac {1}{\mathrm {f} ^ {\text {u l t .}}}
$$

## Data Preparation for Ratemaking

### Losses

[tbl-10.md](tbl-10.md)

Incurred losses for CY i: $\mathrm{L_i^I = L_i^P + R_i - R_{i - 1}}$ where $R_{i}$ is the reserves at the end of CY i
Incurred losses for AY or PY i: $\mathrm{L_i^I = L_i^P + R_i}$ where $R_{i}$ is the reserves as of the valuation date

### Expenses and Profit

Variable Expense Ratio: $V = \frac{E_V}{P}$

Fixed Expense Ratio: $F = \frac{E_F}{P}$

Permissible Loss Ratio: $\mathrm{PLR} = 1 - \mathrm{V} - \mathrm{Q}_{\mathrm{T}}$, where $\mathrm{Q}_{\mathrm{T}}$ is the target profit and contingencies ratio

## Premium

![img-0.jpeg](img-0.jpeg)

Unearned premium for CY i:

$$
\mathrm {P} _ {\mathrm {i}} ^ {\mathrm {U}} = \mathrm {P} _ {\mathrm {i}} ^ {\mathrm {W}} - \mathrm {P} _ {\mathrm {i}} ^ {\mathrm {E}} + \mathrm {P} _ {\mathrm {i} - 1} ^ {\mathrm {U}}
$$

### Extension of Exposures Method

Recalculates the premiums of historical policies under the current rate level

### Parallelogram Method

Calculates average factors to be applied to the aggregate historical premiums to make them on-level

### Ratemaking

#### Loss Ratio Method

Indicated Avg. Rate Change $= \frac{\mathrm{LR} + \mathrm{F}}{1 - \mathrm{V} - \mathrm{Q}_{\mathrm{T}}} - 1$

#### Pure Premium Method

a.k.a. Loss Cost Method

Indicated Avg. Rate $= \frac{\mathrm{L} + \mathrm{E}_{\mathrm{F}}}{1 - \mathrm{V} - \mathrm{Q}_{\mathrm{T}}}$

## Option Pricing Fundamentals

### Introduction to Options

#### Call Option

- A long call is the right (but not obligation) to buy at the strike price.
- Payoff = max [0, $S_T - K$]
- Insurance against a stock price increase

![img-1.jpeg](img-1.jpeg)

### Put Option

- A long put is the right (but not obligation) to sell at the strike price.
- Payoff = max [0, K - S_T]
- Insurance against a stock price decrease

![img-2.jpeg](img-2.jpeg)

### Option Moneyness

- In-the-money: If exercised, option payoff is positive.
- At-the-money: If exercised, option payoff is zero.
- Out-of-the-money: If exercised, option payoff is negative.

### Put-Call Parity

$$
c (t) - p (t) = S _ {t} - K e ^ {- r (T - t)}
$$

---

<!-- page 4 -->

# Binomial Option Pricing Model

## Option Pricing: Replicating Portfolio

An option can be replicated by buying $\Delta$ shares of the underlying stock and lending $B$ at the risk-free rate.

$$
u = \frac{S_u}{S_0} \quad d = \frac{S_d}{S_0}
$$

$$
\Delta = \frac{V_u - V_d}{S(u - d)} \quad B = e^{-rh} \left( \frac{u V_d - d V_u}{u - d} \right)
$$

$$
V = \Delta S + B
$$

[tbl-11.md](tbl-11.md)

- To replicate a call, buy shares and borrow money.
- To replicate a put, sell shares and lend money.

## Option Pricing: Risk-Neutral Valuation

$$
1 - q = \frac{e^{rh} - d}{u - d}
$$

$$
\begin{array}{l}
V_0 = e^{-rh} \cdot \mathrm{E}^q[\text{Value of Option}_h] \\
= e^{-rh} \left[ (1 - q) V_u + (q) V_d \right]
\end{array}
$$

## No-Arbitrage Condition

Arbitrage is possible if the following inequality is not satisfied:

$$
0 &lt; q &lt; 1 \iff d &lt; e^{rh} &lt; u
$$

## Probability

For $n$ periods, let $k$ be the number of "down" jumps needed to reach an ending node. Then, the risk-neutral probability of reaching that node is given by:

$$
\binom{n}{k} (q)^k (1 - q)^{n-k}, k = 0, 1, \dots, n
$$

# Black-Scholes Option Pricing Model

## Lognormal Model for Stock Prices

Assume the current time is time $t$, the log-return on the stock is normally distributed:

$$
\ln \left[ \frac{S_{t + \tau}}{S_t} \right] \sim N[m, v^2]
$$

- $m = \mu \tau$
- $v^2 = \sigma^2 \tau$
- $\frac{S_{t + \tau}}{S_t} \sim \mathrm{LogN}(m, v^2)$

The real-world probability of a stock price being less than some value $K$ at time $t + \tau$ is:

$$
\Pr[S_{t + \tau} &lt; K] = \Pr\left(Z &lt; \frac{\ln\left(\frac{S_t}{S_t}\right) - \mu \tau}{\sigma \sqrt{\tau}}\right)
$$

where $Z \sim N(0,1)$.

# Black-Scholes-Merton Formula

For a stock that pays no dividends, the BSM formula is:

$$
c(t) = S_t \cdot \Phi(d_1(t)) - K e^{-r(T - t)} \cdot \Phi(d_2(t))
$$

$$
p(t) = K e^{-r(T - t)} \cdot \Phi(-d_2(t)) - S_t
$$

$$
\Phi(-d_1(t))
$$

$$
d_1(t) = \frac{\ln \left(\frac{S_t}{K}\right) + \left(r + \frac{1}{2} \sigma^2\right)(T - t)}{\sigma \sqrt{T - t}}
$$

$$
d_2(t) = d_1(t) - \sigma \sqrt{T - t}
$$

The BSM formula for call options can be continuously replicated by:

- Buying $\Delta = \Phi(d_1(t))$ shares of stock
- Borrowing $B_t = K e^{-r(T - t)} \cdot \Phi(d_2(t))$

The BSM formula for put options can be continuously replicated by:

- Shorting $\Delta = \Phi(-d_1(t))$ shares of stock
- Lending $B_t = K e^{-r(T - t)} \cdot \Phi(-d_2(t))$

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet 5

---

<!-- page 5 -->

coachingactuaries

FAM-L

Updated 03/04/26

# Long-Term Insurance Coverages

## Introduction

### Insurable Interest

- An insurable interest exists if the death of the insured would cause the policyholder to suffer a financial loss.
- An insurance payoff should not leave the beneficiary financially better off than if the insured life had not died.

## Traditional Insurance Contracts

### Term Insurance

Pays a lump sum benefit on death if death occurs within a fixed term

### Purposes of term insurance:

- Family protection
- Key Person Insurance/COLI (Company Owned Life Insurance): Protect business against deaths of key employees

### Types of term insurance policies:

- Level term insurance
- Decreasing term insurance
- Renewable term insurance
- Convertible term insurance

### Whole Life Insurance

Pays a lump sum benefit on death whenever it occurs

- May pay a cash value/surrender value upon lapse or surrender after an initial period.
- In the early years of the policy, the cash values tend to be low. In later years, the cash values may be substantial, but typically less than the sum insured.
- Non-forfeiture laws require insurers to pay specified cash values, or equivalent, for traditional whole life insurance.

### Lapse-Supported Insurance:

Cash values may not be available for some policies, particularly those intended for older policyholders, if the policy is terminated or lapses. The excess funds from these lapsed policies can be used to support the remaining policies, resulting in lower premiums.

### Stranger Owned Life Insurance (STOLI):

An arrangement in which an investment firm holds a life insurance policy without insurable interest on the insured.

- **Viatical settlement**: A special type of STOLI where the policyholder diagnosed with a terminal illness sells their policy to a third party

### Participating Insurance (with-profit):

Shares profits on invested premiums with policyholders in the form of cash dividends or reduced premiums in North America, while in the UK and Australia profits are used to increase the death benefit through bonuses:

- **Reversionary bonuses**: Applied to the contracts in force, increasing the benefits by a specified percentage.
- Simple reversionary bonus
- Compound reversionary bonus
- Super-compound reversionary bonus
- **Terminal bonuses**: Awarded and paid on death or end of the term

### Key differences between cash dividends and bonuses:

[tbl-12.md](tbl-12.md)

## Endowment Insurance

Pays a lump sum benefit on the earlier of death and the end of a specified term

## Options and Variations on Traditional Insurance

- Joint life insurance
- Multiple life insurance
- Guaranteed cash values
- Policy loans
- Accelerated death benefit
- Accidental death benefit
- Premium waiver on disability
- Family income benefit (FIB)
- Critical illness insurance

## Modern Insurance Contracts

Modern insurance products are more flexible and usually combine insurance coverage with a significant investment element. The reasons for the changes include:

- Competition with mutual funds and banks for policyholders' savings
- Changing demographics and lifecycles impact insurance design
- Developments in science and technology
- Better informed customers

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet 6

---

<!-- page 6 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 7

# Universal Life Insurance

- It is generally issued as a whole life contract, but with transparent cash values.
- It can be viewed as a form of savings account with built-in life insurance.
- The death benefit under these contracts may be fixed or increase as the invested premiums earn interest.
- Profits from the insurer are shared through the credited interest rate.
- Premiums and credited interest are deposited into a notional account, which is subject to monthly deductions to cover cost of life insurance and expenses.
- Policyholders may reduce or skip paying premiums as long as the account balance in the notional account is sufficient to cover costs.

# Unitized With-Profit Insurance

Premiums are used to purchase units, which increase in value increases the benefits in the form of bonuses

# Equity-Linked Insurance

- Benefits are linked to the performance of an investment fund and may increase or decrease over time
- Often comes with a Guaranteed Minimum Death Benefit (GMDB) and a Guaranteed Minimum Maturity Benefit (GMMB)
- Known as variable annuities or segregated funds in North America and unit-linked insurance outside of North America

# Distribution Methods, Underwriting, and Premiums

## Distribution methods:

1. Commission system: Insurers hire brokers or other financial advisors to sell their products
2. Direct marketing: Insurers sell directly to the public through television advertising or other telemarketing methods

# Underwriting

The process by which insurance companies collect and evaluate information on applicants of life insurance contracts

## Level of underwriting depends on:

- Type of insurance being purchased
- Amount of benefit
- Distribution method

## Classification of applicants

- Preferred lives
- Normal lives
- Rated lives
- Uninsurable lives

Adverse selection: Individuals with very high risk buy disproportionately high amounts of insurance, leading to excessive losses to the insurer

# Premiums

Premiums can be paid as a single premium or a regular series of premiums.

Assessmentism: The practice of matching annual income and expenses

# Life Annuities

- Whole life annuity
- Temporary life annuity
- Single premium deferred annuity (SPDA)
- Single premium immediate annuity (SPIA)
- Regular premium deferred annuity (RPDA)
- Joint life annuity: Makes payments until the first death
- Last survivor annuity: Makes payments until the last death
- Reversionary annuity: Makes payments to the annuitant after the death of the insured, for as long as the annuitant survives
- Guaranteed annuity: Makes payments for a minimum period, regardless of whether the annuitant is alive or dead, then payments continue as long as the annuitant survives

# Long-Term Coverages in Health Insurance

Waiting/elimination period: Amount of time the insured must wait to receive benefit payments

Benefit term: Maximum length of time over which benefits will be paid

Off period: Minimum length of time that must pass between two periods of disability for them to be considered separate

# Disability Income Insurance

- Level premiums are paid while healthy
- Benefits are paid while disabled until the earliest of:
- Recovery to full health
- End of benefit term
- Death

Factors affecting the level and/or timing of the disability benefits:

- Extent to which the insured can work after the disability
- Total disability: Unable to perform any job
- Partial disability: Able to work but cannot earn full salary
- Other sources of income
- Types of coverage
- Own job: Pay benefits when insured cannot perform his/her own job
- Any job: Pay benefits when insured cannot perform any job at all
- Inflation

# Long Term Care Insurance

- Level premiums are paid while healthy
- Payments of benefit commence when the policyholder cannot perform ≥ 2 ADLs

Activities of daily living (ADLs):

- Bathing
- Toileting
- Dressing
- Continence
- Eating
- Transferring

Form of LTC benefits:

- Reimbursement
- Fixed annuity payments

Hybrid LTC and life insurance policies pay benefit using one of the approaches below:

- Return of premium
- Accelerated benefit

---

<!-- page 7 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 8

# Critical Illness Insurance

Pay a lump sum benefit when the insured is diagnosed with a covered illness or condition

- May be offered as an accelerated benefit rider on a life insurance policy

# Chronic Illness Insurance

Pay a lump sum benefit or annuity when the insured is diagnosed with a chronic illness

# Mutual and Proprietary Insurers Mutual Insurance Company

- Owned by with-profit policyholders
- Distributes all profits to with-profit policyholders

# Proprietary Insurance Company

- Owned by shareholders
- Profits are shared between shareholders and with-profit policyholders

# Other Life Contingent Contracts

## Continuing Care Retirement Communities

Levels of residence:

1. Independent living units (ILU)
2. Assisted living units (ALU)
3. Skilled nursing facility (SNF)

Types of CCRC contracts:

1. Full life care/life care
2. Modified life care
3. Fee-for-service

# Structured Settlements

A payment schedule where the responsible party compensates the injured party (IP)

- Often used for payments under Workers Compensation insurance
- Typically includes an immediate lump sum and an annuity
- If the IP is severely injured, interim benefits are made until the time of maximum medical improvement, which is when the final structured settlement will be determined

Approaches to determine annuity payments:

1. Top-down
2. Bottom-up

# Pensions

An employer-sponsored plan designed to provide employees with retirement income

## Defined Contribution (DC) Pension Plan

Specifies the amount, usually as a percentage of salary, the employer and the employee will contribute into the pension fund

## Defined Benefit (DB) Pension Plan

Specifies the amount of annual pension the employee will receive

Annual retirement benefit = n · S · α

Plan type:

- Final salary pension plan
- Career average earnings pension plan
- Career average revalued earnings pension plan

# Mortality Models

## Probability Functions

### Survival Function

$T_x$: future lifetime or time-to-death of (x)
$S_x(t)$: Probability that (x) survives t years
$$
\begin{array}{l}
= \Pr[T_x &gt; t] \\
= \Pr[T_0 &gt; x + t | T_0 &gt; x] \\
= \frac{S_0(x + t)}{S_0(x)}
\end{array}
$$

$S_x(t)$ must satisfy:

- $S_x(0) = 1$
- $S_x(\infty) = 0$
- $S_x(t)$ is a non-increasing function of $t$

### Actuarial Notations

$t_{Px}$: Probability that (x) survives t years
$$
\begin{array}{l}
= \Pr[T_x &gt; t) \\
= S_x(t)
\end{array}
$$

$$
\begin{array}{l}
t_{qx}: \text{Probability that (x) dies within t years} \\
= \Pr[T_x \leq t) \\
= F_x(t)
\end{array}
$$

$q_x$ is also known as the 'mortality rate' for (x).

$$
t_{Px} + q_x = 1
$$

$u_{lt}q_x$: Probability that (x) survives u years and dies within the following t years

$$
\begin{array}{l}
= u_{Px} \cdot t_{qx + u} \\
= u_{Px} - u + t_{Px} \\
= u + t_{qx} - u_{qx} \\
\end{array}
$$

$$
n_{Px} = p_x \cdot p_{x+1} \cdot \dots \cdot p_{x+n-1}
$$

## Curtate Future Lifetime

$K_x$: number of full years completed by (x) prior to death

$$
K_x = [T_x]
$$

$$
\Pr[K_x = k] = k_1 q_x
$$

$$
\begin{array}{l}
n_{qx} = 1_{qx} + 1_{p_x} \cdot 1_{q_{x+1}} + 2_{p_x} \cdot 1_{q_{x+2}} + \dots \\
\quad + n - 1_{p_x} \cdot 1_{q_{x+n-1}} \\
= 0_1 q_x + 1_1 q_x + \dots + n - 1_1 q_x \\
\end{array}
$$

$$
\Pr[K_x &gt; k] = \Pr[K_x \geq k + 1] = k + 1 p_x
$$

$$
\Pr[K_x \leq k] = k + 1 q_x
$$

## Life Table

$$
t_{p_x} = \frac{l_{x+t}}{l_x}
$$

$$
t_{q_x} = \frac{t_{d_x}}{l_x} = \frac{l_x - l_{x+t}}{l_x}
$$

$$
u_{lt}q_x = \frac{t_{d_{x+u}}}{l_x} = \frac{l_{x+u} - l_{x+u+t}}{l_x}
$$

## Force of Mortality

$$
\begin{array}{l}
\mu_{x+t} = \frac{f_x(t)}{S_x(t)} \\
= \frac{-\frac{d}{dt} t_{p_x}}{t_{p_x}} = \frac{-\frac{d}{dt} l_{x+t}}{l_{x+t}} = -\frac{d}{dt} \ln_t p_x \\
\end{array}
$$

$$
f_x(t) = S_x(t) \cdot \mu_{x+t} = t_{p_x} \cdot \mu_{x+t}
$$

## Finding $n_{p_x}$ Using Force of Mortality

$$
\begin{array}{l}
n_{p_x} = \exp\left(-\int_0^n \mu_{x+s} \, ds\right) \\
= \exp\left(-\int_x^{x+n} \mu_s \, ds\right)
\end{array}
$$

## Properties of Force of Mortality

- $\mu_{x+t} \geq 0$
- $\int_0^\infty \mu_{x+t} \, dt = \infty$

## Adding/Multiplying a Constant

- $\mu_{x+t}^* = \mu_{x+t} + k \Rightarrow n_{p_x}^* = n_{p_x} \cdot e^{-kn}$
- $\mu_{x+t}^* = k \cdot \mu_{x+t} \Rightarrow n_{p_x}^* = (n_{p_x})^k$

## Extra Mortality Risk

- Age rating: Adding additional years to a person's age, effectively treating the person as a different aged risk, e.g., 5-year age rating to (50) means treating (50) as if he/she is 55 years old.
- Adjusting force of mortality: Adding a constant to the force of mortality.
- Adjusting mortality rates: Multiplying the mortality rate for standard lives by a constant.

---

<!-- page 8 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 9

# Moments

## Complete Expectation

- First Moment
$$
\begin{array}{l}
\hat{\mathrm{e}}_{\mathrm{x}} = \mathrm{E}[\mathrm{T}_{\mathrm{x}}] \\
= \int_{0}^{\infty} t \cdot {}_{\mathrm{t}} p_{\mathrm{x}} \mu_{\mathrm{x} + \mathrm{t}} \, \mathrm{d}t \\
= \int_{0}^{\infty} {}_{\mathrm{t}} p_{\mathrm{x}} \, \mathrm{d}t \\
\end{array}
$$

- Second Moment
$$
\begin{array}{l}
\mathrm{E}[\mathrm{T}_{\mathrm{x}}^{2}] = \int_{0}^{\infty} t^{2} \cdot {}_{\mathrm{t}} p_{\mathrm{x}} \mu_{\mathrm{x} + \mathrm{t}} \, \mathrm{d}t \\
= \int_{0}^{\infty} 2t \cdot {}_{\mathrm{t}} p_{\mathrm{x}} \, \mathrm{d}t \\
\end{array}
$$

- Variance
$$
\operatorname{Var}[\mathrm{T}_{\mathrm{x}}] = \mathrm{E}[\mathrm{T}_{\mathrm{x}}^{2}] - \left(\hat{\mathrm{e}}_{\mathrm{x}}\right)^{2}
$$

## Curtate Expectation

- First Moment
$$
\begin{array}{l}
\mathrm{e}_{\mathrm{x}} = \mathrm{E}[\mathrm{K}_{\mathrm{x}}] \\
= \sum_{\mathrm{k} = 0}^{\infty} \mathrm{k} \cdot {}_{\mathrm{k}} \mathrm{q}_{\mathrm{x}} \\
= \sum_{\mathrm{k} = 1}^{\infty} {}_{\mathrm{k}} \mathrm{p}_{\mathrm{x}} \\
\end{array}
$$

- Second Moment
$$
\begin{array}{l}
\mathrm{E}[\mathrm{K}_{\mathrm{x}}^{2}] = \sum_{\mathrm{k} = 0}^{\infty} \mathrm{k}^{2} \cdot {}_{\mathrm{k}} \mathrm{q}_{\mathrm{x}} \\
= \sum_{\mathrm{k} = 1}^{\infty} (2\mathrm{k} - 1) {}_{\mathrm{k}} \mathrm{p}_{\mathrm{x}} \\
\end{array}
$$

- Variance
$$
\operatorname{Var}[\mathrm{K}_{\mathrm{x}}] = \mathrm{E}[\mathrm{K}_{\mathrm{x}}^{2}] - (\mathrm{e}_{\mathrm{x}})^{2}
$$

## Temporary Expectation

- First Moment
$$
\begin{array}{l}
\hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{n}}|} = \mathrm{E}[\min(\mathrm{T}_{\mathrm{x}}, \mathrm{n})] \\
= \int_{0}^{\mathrm{n}} t \cdot {}_{\mathrm{t}} p_{\mathrm{x}} \mu_{\mathrm{x} + \mathrm{t}} \, \mathrm{d}t + \mathrm{n}_{\mathrm{n}} p_{\mathrm{x}} \\
= \int_{0}^{\mathrm{n}} {}_{\mathrm{t}} p_{\mathrm{x}} \, \mathrm{d}t \\
\end{array}
$$

$$
\begin{array}{l}
\mathrm{e}_{\mathrm{x}:\overline{\mathrm{n}}|} = \mathrm{E}[\min(\mathrm{K}_{\mathrm{x}}, \mathrm{n})] \\
= \sum_{\mathrm{k} = 0}^{\mathrm{n} - 1} \mathrm{k} \cdot {}_{\mathrm{k}} \mathrm{q}_{\mathrm{x}} + \mathrm{n} \cdot {}_{\mathrm{n}} p_{\mathrm{x}} \\
= \sum_{\mathrm{k} = 1}^{\mathrm{n}} {}_{\mathrm{k}} \mathrm{p}_{\mathrm{x}} \\
\end{array}
$$

- Second Moment
$$
\begin{array}{l}
\mathrm{E}[(\min(\mathrm{T}_{\mathrm{x}}, \mathrm{n}))^{2}] \\
= \int_{0}^{\mathrm{n}} t^{2} \cdot {}_{\mathrm{t}} p_{\mathrm{x}} \mu_{\mathrm{x} + \mathrm{t}} \, \mathrm{d}t + \mathrm{n}^{2} {}_{\mathrm{n}} p_{\mathrm{x}} \\
= \int_{0}^{\mathrm{n}} 2t_{1} p_{\mathrm{x}} \, \mathrm{d}t \\
\end{array}
$$

$$
\begin{array}{l}
\mathrm{E}[(\min(\mathrm{K}_{\mathrm{x}}, \mathrm{n}))^{2}] \\
= \sum_{\mathrm{k} = 0}^{\mathrm{n} - 1} \mathrm{k}^{2} \cdot {}_{\mathrm{k}} \mathrm{q}_{\mathrm{x}} + \mathrm{n}^{2} \cdot {}_{\mathrm{n}} p_{\mathrm{x}} \\
= \sum_{\mathrm{k} = 1}^{\mathrm{n}} (2\mathrm{k} - 1) {}_{\mathrm{k}} p_{\mathrm{x}} \\
\end{array}
$$

- Variance
$$
\begin{array}{l}
\operatorname{Var}[\min(\mathrm{T}_{\mathrm{x}}, \mathrm{n})] \\
= \mathrm{E}[(\min(\mathrm{T}_{\mathrm{x}}, \mathrm{n}))^{2}] - \left(\hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{n}})}\right)^{2} \\
\end{array}
$$

$$
\begin{array}{l}
\operatorname{Var}[\min(\mathrm{K}_{\mathrm{x}}, \mathrm{n})] \\
= \mathrm{E}[(\min(\mathrm{K}_{\mathrm{x}}, \mathrm{n}))^{2}] - \left(\mathrm{e}_{\mathrm{x}:\overline{\mathrm{n}})}\right)^{2} \\
\end{array}
$$

## Relationship between $\hat{\mathrm{e}}_{\mathrm{x}}$ and $\mathrm{e}_{\mathrm{x}}$

$$
\hat{\mathrm{e}}_{\mathrm{x}} \approx \mathrm{e}_{\mathrm{x}} + 0.5
$$

## Recursive Formulas

$$
\begin{array}{l}
\hat{\mathrm{e}}_{\mathrm{x}} = \hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{n}}|} + {}_{\mathrm{n}} p_{\mathrm{x}} \cdot \hat{\mathrm{e}}_{\mathrm{x} + \mathrm{n}} \\
\mathrm{e}_{\mathrm{x}} = \mathrm{e}_{\mathrm{x}:\overline{\mathrm{n}}|} + {}_{\mathrm{n}} p_{\mathrm{x}} \cdot \mathrm{e}_{\mathrm{x} + \mathrm{n}} \\
\hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{m} + \mathrm{n}}|} = \hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{m}}|} + {}_{\mathrm{m}} p_{\mathrm{x}} \cdot \hat{\mathrm{e}}_{\mathrm{x} + \mathrm{m}:\overline{\mathrm{n}}|} \\
\mathrm{e}_{\mathrm{x}:\overline{\mathrm{m} + \mathrm{n}}|} = \mathrm{e}_{\mathrm{x}:\overline{\mathrm{m}}|} + {}_{\mathrm{m}} p_{\mathrm{x}} \cdot \mathrm{e}_{\mathrm{x} + \mathrm{m}:\overline{\mathrm{n}}|} \\
\mathrm{e}_{\mathrm{x}} = p_{\mathrm{x}}(1 + \mathrm{e}_{\mathrm{x} + 1}) \\
\end{array}
$$

## Unique Mortality Laws

### Constant Force of Mortality

Key Idea: $\mu_{\mathrm{x}} = \mu$ for all ages

$$
{}_{\mathrm{t}} p_{\mathrm{x}} = \mathrm{e}^{-\mu \mathrm{t}} = (p_{\mathrm{x}})^{\mathrm{t}}
$$

$$
f_{\mathrm{x}}(t) = \mathrm{e}^{-\mu t} \mu \Rightarrow T_{\mathrm{x}} \sim \exp(\text{dist.}) \left( \text{mean} = \frac{1}{\mu} \right)
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}} = \frac{1}{\mu}
$$

$$
\operatorname{Var}[T_{\mathrm{x}}] = \frac{1}{\mu^{2}}
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{n}}|} = \frac{1}{\mu} (1 - \mathrm{e}^{-\mu \cdot \mathrm{n}})
$$

### Uniform Distribution

Key Idea: $T_{\mathrm{x}} \sim \text{uniform}(0, \omega - \mathrm{x})$

$$
{}_{\mathrm{t}} q_{\mathrm{x}} = \frac{\text{Length of interval where death occurs}}{\text{Total interval length}} = \frac{t}{\omega - \mathrm{x}}
$$

$$
{}_{\mathrm{t}} p_{\mathrm{x}} = 1 - \frac{t}{\omega - \mathrm{x}} = \frac{\omega - \mathrm{x} - t}{\omega - \mathrm{x}}
$$

$$
\mu_{\mathrm{x}} = \frac{1}{\omega - \mathrm{x}} \Rightarrow \mu_{\mathrm{x} + \mathrm{t}} = \frac{1}{\omega - (\mathrm{x} + \mathrm{t})}
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}} = \frac{\omega - \mathrm{x}}{2}
$$

$$
\operatorname{Var}[T_{\mathrm{x}}] = \frac{(\omega - \mathrm{x})^{2}}{12}
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}:\overline{\mathrm{n}}|} = {}_{\mathrm{n}} p_{\mathrm{x}}(\mathrm{n}) + {}_{\mathrm{n}} q_{\mathrm{x}} \left( \frac{\mathrm{n}}{2} \right)
$$

$$
l_{\mathrm{x}} = c(\omega - \mathrm{x})
$$

## Beta Distribution (Generalized Uniform)

$$
\mu_{\mathrm{x}} = \frac{\alpha}{\omega - \mathrm{x}} \quad 0 \leq \mathrm{x} &lt; \omega
$$

$$
{}_{\mathrm{t}} p_{\mathrm{x}} = \left( {}_{\mathrm{t}} p_{\mathrm{x}}^{\text{uniform}} \right)^{\alpha} = \left[ \frac{\omega - (\mathrm{x} + \mathrm{t})}{\omega - \mathrm{x}} \right]^{\alpha}
$$

$$
l_{\mathrm{x}} = c(\omega - \mathrm{x})^{\alpha}
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}} = \frac{\omega - \mathrm{x}}{\alpha + 1}
$$

## Gompertz's Law

$$
\mu_{\mathrm{x}} = B c^{\mathrm{x}} \quad c &gt; 1, B &gt; 0
$$

$$
{}_{\mathrm{t}} p_{\mathrm{x}} = \exp\left[ -\frac{B}{\ln c} c^{\mathrm{x}} (c^{\mathrm{t}} - 1) \right]
$$

## Makeham's Law

$$
\mu_{\mathrm{x}} = A + B c^{\mathrm{x}} \quad c &gt; 1, B &gt; 0, A \geq -B
$$

$$
{}_{\mathrm{t}} p_{\mathrm{x}} = \exp\left[ -\mathrm{A} t - \frac{B}{\ln c} c^{\mathrm{x}} (c^{\mathrm{t}} - 1) \right]
$$

- Available on the last page of exam table
- For Gompertz, set $A = 0$.

## Fractional Ages

### UDD $(0 \leq t \leq 1)$

Use linear interpolation:

$$
l_{\mathrm{x} + \mathrm{t}} = (1 - \mathrm{t}) \cdot l_{\mathrm{x}} + \mathrm{t} \cdot l_{\mathrm{x} + 1}
$$

$$
{}_{\mathrm{t}} q_{\mathrm{x}} = \mathrm{t} \cdot q_{\mathrm{x}}
$$

$$
{}_{\mathrm{t}} q_{\mathrm{x} + \mathrm{s}} = \frac{t q_{\mathrm{x}}}{1 - \mathrm{s} \cdot q_{\mathrm{x}}} \quad \text{for } 0 \leq \mathrm{s} + \mathrm{t} \leq 1
$$

$$
\mu_{\mathrm{x} + \mathrm{t}} = \frac{q_{\mathrm{x}}}{1 - \mathrm{t} \cdot q_{\mathrm{x}}}
$$

$$
f_{\mathrm{x}}(t) = {}_{\mathrm{t}} p_{\mathrm{x}} \cdot \mu_{\mathrm{x} + \mathrm{t}} = q_{\mathrm{x}} \quad \text{(a constant)}
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}} = \mathrm{e}_{\mathrm{x}} + 0.5
$$

$$
\hat{\mathrm{e}}_{\mathrm{x}} = 0.5 q_{\mathrm{x}} + p_{\mathrm{x}} \left(1 + \hat{\mathrm{e}}_{\mathrm{x} + 1}\right)
$$

### Constant Force of Mortality $(0 \leq t \leq 1)$

Use exponential interpolation:

$$
l_{\mathrm{x} + \mathrm{t}} = (l_{\mathrm{x}})^{1 - \mathrm{t}} \cdot (l_{\mathrm{x} + 1})^{\mathrm{t}}
$$

$$
{}_{\mathrm{t}} p_{\mathrm{x}} = (p_{\mathrm{x}})^{\mathrm{t}}
$$

$$
{}_{\mathrm{t}} p_{\mathrm{x} + \mathrm{s}} = (p_{\mathrm{x}})^{\mathrm{t}} \quad \text{for } 0 \leq \mathrm{s} + \mathrm{t} \leq 1
$$

$$
\mu_{\mathrm{x} + \mathrm{t}} = -\ln(p_{\mathrm{x}})
$$

$$
f_{\mathrm{x}}(t) = {}_{\mathrm{t}} p_{\mathrm{x}} \cdot \mu_{\mathrm{x} + \mathrm{t}} = \mathrm{e}^{-\mu \cdot \mathrm{t}} \cdot \mu
$$

## Select &amp; Ultimate Mortality

The age at which a person is selected is denoted as [x].

Select mortality is written as $q_{[\mathrm{x}] + \mathrm{t}}$ where $\mathrm{x}$ is the selected age and $\mathrm{t}$ is the number of years after selection.

The mortality after the select period is called the ultimate mortality, where:

$$
q_{[\mathrm{x}] + \mathrm{t}} = q_{\mathrm{x} + \mathrm{t}}
$$

---

<!-- page 9 -->

# Common Approach

1. Read from the left to the right and then continue downwards:

[tbl-13.md](tbl-13.md)

2. Read in a diagonal direction until we reach the ultimate column, and then proceed downwards:

[tbl-14.md](tbl-14.md)

# Present Value Random Variables for Insurance

In general, to calculate the EPV of insurance benefits, sum/integrate the product of the following three components over all possible payment times:

1. the benefit amount
2. the appropriate discount factor
3. the probability that the benefit will be paid at that time

Present Value (Interest Only)

[tbl-15.md](tbl-15.md)

Expected Present Value (Interest + Mortality)

[tbl-16.md](tbl-16.md)

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet

---

<!-- page 10 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 11

# Varying Insurance

$$
(\mathrm {I A}) _ {\mathrm {x}} = \sum_ {\mathrm {k} = 0} ^ {\infty} (\mathrm {k} + 1) \mathrm {v} ^ {\mathrm {k} + 1} \cdot_ {\mathrm {k} |} \mathrm {q} _ {\mathrm {x}}
$$

$$
(\overline {{\mathrm {I A}}}) _ {\mathrm {x}} = \int_ {0} ^ {\infty} \mathrm {t v} ^ {\mathrm {t}} \cdot_ {\mathrm {t}} \mathrm {p} _ {\mathrm {x}} \mu_ {\mathrm {x} + \mathrm {t}} d \mathrm {t}
$$

$$
(\mathrm {I A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = \sum_ {\mathrm {k} = 0} ^ {\mathrm {n} - 1} (\mathrm {k} + 1) \mathrm {v} ^ {\mathrm {k} + 1} \cdot_ {\mathrm {k} |} \mathrm {q} _ {\mathrm {x}}
$$

$$
(\overline {{\mathrm {I A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = \int_ {0} ^ {\mathrm {n}} \mathrm {t v} ^ {\mathrm {t}} \cdot_ {\mathrm {t}} \mathrm {p} _ {\mathrm {x}} \mu_ {\mathrm {x} + \mathrm {t}} d \mathrm {t}
$$

$$
(\mathrm {D A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = \sum_ {\mathrm {k} = 0} ^ {\mathrm {n} - 1} (\mathrm {n} - \mathrm {k}) \mathrm {v} ^ {\mathrm {k} + 1} \cdot_ {\mathrm {k} |} \mathrm {q} _ {\mathrm {x}}
$$

$$
(\overline {{\mathrm {D A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = \int_ {0} ^ {\mathrm {n}} (\mathrm {n} - \mathrm {t}) \mathrm {v} ^ {\mathrm {t}} \cdot_ {\mathrm {t}} \mathrm {p} _ {\mathrm {x}} \mu_ {\mathrm {x} + \mathrm {t}} d \mathrm {t}
$$

$$
(\mathrm {I A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} + (\mathrm {D A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = (\mathrm {n} + 1) \mathrm {A} _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}}
$$

$$
(\overline {{\mathrm {I A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} + (\overline {{\mathrm {D A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = \mathrm {n} \cdot \overline {{\mathrm {A}}} _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}}
$$

# SULT

$\mathrm{tE_x}$  can be calculated as:

-  $\mathrm{tE_x} = \mathrm{v^t} \cdot \mathrm{tp_x} = \mathrm{v^t} \cdot \frac{\mathrm{t_{x+t}}}{\mathrm{t_x}}$
-  $\mathrm{t} + \mathrm{h}\mathrm{E}_{\mathrm{x}} = \mathrm{t}\mathrm{E}_{\mathrm{x}} \cdot \mathrm{h}\mathrm{E}_{\mathrm{x} + \mathrm{t}}$

$\mathrm{tE_x}$  can be calculated as:

-  $\mathrm{tE_x} = (\mathrm{v^t})^2 \cdot \mathrm{tp_x} = (\mathrm{v^t})^2 \cdot \frac{\mathrm{t_{x+t}}}{\mathrm{t_x}}$
-  $\mathrm{tE_x} = \mathrm{v^t} \cdot \mathrm{v^t_t p_x} = \mathrm{v^t} \cdot \mathrm{tE_x}$

$\mathrm{A}_{\mathrm{x}:\overline{\mathrm{n}}}$  can be calculated as:

-  $\mathrm{A}_{\mathrm{x}:\overline{\mathrm{n}}}^{\mathrm{1}} = \mathrm{A}_{\mathrm{x}:\overline{\mathrm{n}}}^{\mathrm{1}} - \mathrm{nE}_{\mathrm{x}}$
-  $\mathrm{A}_{\mathrm{x}:\overline{\mathrm{n}}}^{\mathrm{1}} = \mathrm{A}_{\mathrm{x}} - \mathrm{nE}_{\mathrm{x}} \cdot \mathrm{A}_{\mathrm{x} + \mathrm{n}}$

# Shortcuts

The following shortcuts for constant force can be useful on current exams. For uniform distribution, just use basic principles.

[tbl-17.md](tbl-17.md)

# Variances

[tbl-18.md](tbl-18.md)

Calculate  $^2\mathrm{A}$  and  $^2\overline{\mathrm{A}}$  similarly to  $\mathrm{A}$  and  $\overline{\mathrm{A}}$ , but with double the force of interest,  $\delta$ . Equivalently, replace  $\mathbf{v}$  with  $\mathbf{v}^2$ , or replace  $\mathbf{i}$  with  $2\mathbf{i} + \mathbf{i}^2$ .

# Recursive Formulas

$$
A _ {x} = v q _ {x} + v p _ {x} \cdot A _ {x + 1}
$$

$$
A _ {x: \overline {{n}} |} ^ {1} = v q _ {x} + v p _ {x} \cdot A _ {x + 1: \overline {{n - 1}}}
$$

$$
(\mathrm {I A}) _ {\mathrm {x}} = \mathrm {v q} _ {\mathrm {x}} + \mathrm {v p} _ {\mathrm {x}} (\mathrm {A} _ {\mathrm {x} + 1} + (\mathrm {I A}) _ {\mathrm {x} + 1})
$$

# 1/mthly Insurance

$$
K _ {x} ^ {(m)} = \frac {1}{m} [ m T _ {x} ]
$$

$$
\Pr \left[ K _ {x} ^ {(m)} = k \right] = _ {k} p _ {x} \cdot \frac {1}{m} q _ {x + k} = _ {k} \frac {1}{m} q _ {x}
$$

Whole life insurance of $1 payable at the end of the 1/mth year of death:

$$
Z = v ^ {K _ {x} ^ {(m)} + \frac {1}{m}}, \quad K _ {x} ^ {(m)} \geq 0
$$

$$
A _ {x} ^ {(m)} = \sum_ {k = 0} ^ {\infty} v ^ {(k + 1) / m} \cdot \frac {k}{m} \cdot \frac {1}{m} q _ {x}
$$

n-year term life insurance of $1 payable at the end of the 1/mth year of death:

$$
Z = \left\{ \begin{array}{l l} v ^ {K _ {x} ^ {(m)} + \frac {1}{m}}, &amp; K _ {x} ^ {(m)} = 0, \ldots , n - \frac {1}{m} \\ 0, &amp; K _ {x} ^ {(m)} = n, n + \frac {1}{m}, \ldots \end{array} \right.
$$

$$
A _ {x: \overline {{n}}} ^ {\frac {1}{(m)}} = \sum_ {k = 0} ^ {m n - 1} v ^ {(k + 1) / m} \cdot \frac {k}{m} \cdot \frac {1}{m} q _ {x}
$$

where mn represents the number of periods

# Recursive Formulas

$$
A _ {x} ^ {(m)} = A _ {x: \overline {{n}}} ^ {\frac {1}{(m)}} + _ {n} E _ {x} \cdot A _ {x + n} ^ {(m)}
$$

$$
A _ {x} ^ {(m)} = \frac {\sqrt {m}}{m} _ {1} q _ {x} + \sqrt {m} _ {1} p _ {x} \cdot A _ {x + \frac {1}{m}} ^ {(m)}
$$

# UDD Assumption

$$
A _ {x} ^ {(m)} = \frac {i}{i ^ {(m)}} A _ {x}
$$

$$
A _ {x: \overline {{n}}} ^ {\frac {1}{(m)}} = \frac {i}{i ^ {(m)}} A _ {x: \overline {{n}}}
$$

$$
\mathrm {n} | \mathrm {A} _ {\mathrm {x}} ^ {(\mathrm {m})} = \frac {\mathrm {i}}{\mathrm {i} ^ {(\mathrm {m})}} \mathrm {n} | \mathrm {A} _ {\mathrm {x}}
$$

$$
A _ {x: \overline {{n}}} ^ {\frac {(m)}{m}} = \frac {i}{i ^ {(m)}} A _ {x: \overline {{n}}} ^ {1} + _ {n} E _ {x}
$$

For continuous insurances, set  $m$  to  $\infty$ :

-  $A^{(\infty)} = \overline{A}$
-  $i^{(\infty)} = \delta \Rightarrow \frac{i}{i^{(\infty)}} = \frac{i}{\delta}$

Calculate  $^2\mathrm{A}$  and  $^2\overline{\mathrm{A}}$  similarly to  $\mathrm{A}$  and  $\overline{\mathrm{A}}$ , but with double the force of interest.

Equivalently, replace  $\mathbf{v}$  with  $\mathbf{v}^2$ , or replace  $\mathbf{i}$  with  $2\mathbf{i} + \mathbf{i}^2$ . For example:

$$
{ } ^ { 2 } \overline { { A } } _ { x } = \frac { i ^ { 2 } + 2 i } { 2 \delta } { } ^ { 2 } A _ { x }
$$

---

<!-- page 11 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 12

# Claims Acceleration Approach

$$
\begin{array}{l}
A_{x}^{(m)} \approx (1 + i)^{\frac{m-1}{2m}} \cdot A_{x} \\
A_{x:\bar{n}]}^{i(m)} \approx (1 + i)^{\frac{m-1}{2m}} \cdot A_{x:\bar{n}]}^{1} \\
\quad \text{al} \quad A_{x}^{(m)} \approx (1 + i)^{\frac{m-1}{2m}} \cdot \text{al} \quad A_{x} \\
A_{x:\bar{n}]}^{(m)} \approx (1 + i)^{\frac{m-1}{2m}} \cdot A_{x:\bar{n}]}^{1} + \text{n} \quad E_{x}
\end{array}
$$

They have the same structure as the UDD formulas, except that the adjustment factor is $(1 + i)^{\frac{m-1}{2m}}$ instead of $\frac{1}{i^{(m)}}$. For continuous insurances, set $m$ to $\infty$:

- $A^{(\infty)} = \overline{A}$
- $\frac{m-1}{2m} = \frac{1-\frac{1}{2}}{2} = \frac{1-0}{2} = \frac{1}{2}$

# Interest Conversion

$$
\begin{array}{l}
\left(1 + \frac{i^{(m)}}{m}\right)^{m} = \left(1 - \frac{d^{(m)}}{m}\right)^{-m} \\
= (1 + i) \\
= (1 - d)^{-1}
\end{array}
$$

The values for $i^{(m)}$, $d^{(m)}$, and $\frac{1}{i^{(m)}}$ at $i = 0.05$ are also given in the exam table.

# Percentiles

The 100pth percentile of Z is the value $z_p$ such that:

$$
\Pr\left[Z \leq z_p\right] = p
$$

To calculate $z_p$:

1. Draw a graph with Z on y-axis and $T_x$ on x-axis.
2. Identify the parts of the curve where $Z \leq z_p$. Determine the value of $T_x$ that corresponds to those parts.
3. Use the value of $T_x$ from Step 2 to calculate $z_p$.

# Present Value Random Variables for Annuities

In general, to calculate the EPV of a life annuity, sum/integrate the product of the following three components over all possible payment times:

1. the amount paid
2. the appropriate discount factor
3. the probability that the payment is made at that time

# Present Value (Interest Only)

[tbl-19.md](tbl-19.md)

# Expected Present Value (Interest + Mortality)

[tbl-20.md](tbl-20.md)

# Annuity Immediate

$$
\begin{array}{l}
a_x = \bar{a}_x - 1 \\
a_{x:\bar{n}]} = \bar{a}_{x:\bar{n}]} - 1 + {}_n E_x \\
\end{array}
$$

---

<!-- page 12 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 13

# Varying Annuities

$$
(\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x}} = \sum_{\mathrm{k} = 0}^{\infty} (\mathrm{k} + 1) \mathrm{v}^{\mathrm{k}} \cdot {}_{\mathrm{k}} \mathrm{p}_{\mathrm{x}}
$$

$$
(\bar{\mathrm{I}}\bar{\mathrm{a}})_{\mathrm{x}} = \int_{0}^{\infty} \mathrm{tv}^{\mathrm{t}} \cdot {}_{\mathrm{t}} \mathrm{p}_{\mathrm{x}} \, \mathrm{d}t
$$

$$
(\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = \sum_{\mathrm{k} = 0}^{\mathrm{n} - 1} (\mathrm{k} + 1) \mathrm{v}^{\mathrm{k}} \cdot {}_{\mathrm{k}} \mathrm{p}_{\mathrm{x}}
$$

$$
(\bar{\mathrm{I}}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = \int_{0}^{\mathrm{n}} \mathrm{tv}^{\mathrm{t}} \cdot {}_{\mathrm{t}} \mathrm{p}_{\mathrm{x}} \, \mathrm{d}t
$$

$$
(\mathrm{D}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = \sum_{\mathrm{k} = 0}^{\mathrm{n} - 1} (\mathrm{n} - \mathrm{k}) \mathrm{v}^{\mathrm{k}} \cdot {}_{\mathrm{k}} \mathrm{p}_{\mathrm{x}}
$$

$$
(\bar{\mathrm{D}}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = \int_{0}^{\mathrm{n}} (\mathrm{n} - \mathrm{t}) \mathrm{v}^{\mathrm{t}} \cdot {}_{\mathrm{t}} \mathrm{p}_{\mathrm{x}} \, \mathrm{d}t
$$

$$
(\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} + (\mathrm{D}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = (\mathrm{n} + 1) \bar{\mathrm{a}}_{\mathrm{x}:\bar{\mathrm{n}}]}
$$

$$
(\bar{\mathrm{I}}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} + (\bar{\mathrm{D}}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = \mathrm{n}\bar{\mathrm{a}}_{\mathrm{x}:\bar{\mathrm{n}}]}
$$

# Shortcuts

The following shortcuts for constant force can be useful on current exams. For uniform distribution, just use basic principles.

[tbl-21.md](tbl-21.md)

# Variances

[tbl-22.md](tbl-22.md)

Replace A with $\overline{A}$ and d with $\delta$ for continuous cases.

# Recursive Formulas

$$
\bar{a}_{x} = 1 + \mathrm{vp}_{x} \bar{a}_{x+1}
$$

$$
\bar{a}_{x:\bar{n}]} = 1 + \mathrm{vp}_{x} \bar{a}_{x+1:\bar{n}-1]}
$$

$$
(\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x}} = 1 + \mathrm{vp}_{\mathrm{x}} \left[ (\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x+1}} + \bar{\mathrm{a}}_{\mathrm{x+1}} \right]
$$

$$
(\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x}} = \bar{a}_{\mathrm{x}} + \mathrm{vp}_{\mathrm{x}} (\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x+1}}
$$

$$
(\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = 1 + \mathrm{vp}_{\mathrm{x}} \left[ (\mathrm{I}\bar{\mathrm{a}})_{\mathrm{x+1}:\bar{\mathrm{n}-1}} + \bar{\mathrm{a}}_{\mathrm{x+1}:\bar{\mathrm{n}-1}} \right]
$$

$$
(\bar{\mathrm{I}}\bar{\mathrm{a}})_{\mathrm{x}:\bar{\mathrm{n}}]} = \bar{\mathrm{a}}_{\mathrm{x}:\bar{\mathrm{n}}]} + \mathrm{vp}_{\mathrm{x}} (\bar{\mathrm{I}}\bar{\mathrm{a}})_{\mathrm{x+1}:\bar{\mathrm{n}-1}}}
$$

# Relationship between Insurances and Annuities

[tbl-23.md](tbl-23.md)

# 1/mthly Annuity

$$
a_{x} &lt; a_{x}^{(m)} &lt; \bar{a}_{x} &lt; \bar{a}_{x}^{(m)} &lt; \bar{a}_{x}
$$

$$
A_{x}^{(m)} = 1 - d^{(m)} \bar{a}_{x}^{(m)}
$$

$$
A_{x:\bar{n}]}^{(m)} = 1 - d^{(m)} \bar{a}_{x:\bar{n}]}^{(m)}
$$

$$
a_{x}^{(m)} = \bar{a}_{x}^{(m)} - \frac{1}{m}
$$

$$
\bar{a}_{x:\bar{n}]}^{(m)} - a_{x:\bar{n}]}^{(m)} = \frac{1}{m} [1 - {}_{n}E_{x}]
$$

# Recursive Formulas

$$
\bar{a}_{x}^{(m)} = \bar{a}_{x:\bar{n}]}^{(m)} + {}_{n}E_{x} \cdot \bar{a}_{x+n}^{(m)}
$$

$$
\bar{a}_{x}^{(m)} = \frac{1}{m} + \mathrm{v}^{\frac{1}{m}} {}_{1}\mathrm{p}_{x} \cdot \bar{a}_{x+\frac{1}{m}}^{(m)}
$$

# UDD Assumption

$$
\bar{a}_{x}^{(m)} = \alpha(m) \cdot \bar{a}_{x} - \beta(m)
$$

$$
\bar{a}_{x:\bar{n}]}^{(m)} = \alpha(m) \cdot \bar{a}_{x:\bar{n}]} - \beta(m) (1 - {}_{n}E_{x})
$$

$$
{}_{n}\bar{a}_{x}^{(m)} = \alpha(m) \cdot {}_{n}\bar{a}_{x} - \beta(m) \cdot {}_{n}E_{x}
$$

where:

$$
\alpha(m) = \frac{\mathrm{i} d}{\mathrm{i}^{(m)} d^{(m)}} \quad \beta(m) = \frac{\mathrm{i} - \mathrm{i}^{(m)}}{\mathrm{i}^{(m)} d^{(m)}}
$$

Note:

- The formulas for $\alpha(m)$ and $\beta(m)$ only depend on interest.
- The formulas for $\alpha(m)$ and $\beta(m)$ are provided on the exam table.
- The values for $\alpha(m)$ and $\beta(m)$ when $i = 0.05$ are also given in the exam table.

# Woolhouse's Formula (3 terms)

$$
\bar{a}_{x}^{(m)} \approx \bar{a}_{x} - \frac{m - 1}{2m} - \frac{m^2 - 1}{12m^2} (\mu_{x} + \delta)
$$

- The formula is provided on the exam table.
- If the question asks to use the Woolhouse's formula with two terms, just drop the last term, and thus:

$$
\bar{a}_{x}^{(m)} \approx \bar{a}_{x} - \frac{m - 1}{2m}
$$

- If $\mu_{x}$ is not available, approximate $\mu_{x}$ as:

$$
\mu_{x} \approx -\frac{1}{2} (\ln p_{x-1} + \ln p_{x}) = -\frac{1}{2} \ln \frac{\mathrm{l}_{x+1}}{\mathrm{l}_{x-1}}
$$

- To find $\bar{a}_{x:\bar{n}]}^{(m)}$, use the relationship below and apply Woolhouse's formula to approximate $\bar{a}_{x}^{(m)}$ and $\bar{a}_{x+n}^{(m)}$:

$$
\bar{a}_{x:\bar{n}]}^{(m)} = \bar{a}_{x}^{(m)} - {}_{n}E_{x} \bar{a}_{x+n}^{(m)}
$$

For 2-term Woolhouse, we get:

$$
\bar{a}_{x:\bar{n}]}^{(m)} \approx \bar{a}_{x:\bar{n}]} - \frac{m - 1}{2m} (1 - {}_{n}E_{x})
$$

- To approximate insurance factors, first use Woolhouse's formula to approximate annuity factor, and then use the insurance-annuity relationship below:

$$
A_{x}^{(m)} = 1 - d^{(m)} \bar{a}_{x}^{(m)}
$$

$$
A_{x:\bar{n}]}^{(m)} = 1 - d^{(m)} \bar{a}_{x:\bar{n}]}^{(m)}
$$

- To approximate the EPV of a continuous life annuity using Woolhouse's formula, let $m \to \infty$:

$$
\lim_{m \to \infty} \bar{a}_{x}^{(m)} = \bar{a}_{x} \approx \bar{a}_{x} - \frac{1}{2} - \frac{1}{12} (\mu_{x} + \delta)
$$

- If the interest rate is 0, we have:

$$
e_{x} \approx e_{x} + \frac{1}{2} - \frac{1}{12} \mu_{x}
$$

# Percentiles

The 100pth percentile of Y is the value $y_{p}$ such that:

$$
\Pr[Y \leq y_{p}] = p
$$

To calculate $y_{p}$:

1. Draw a graph with Y on y-axis and $T_{x}$ on x-axis.
2. Identify the parts of the curve where $Y \leq y_{p}$. Determine the value of $T_{x}$ that corresponds to those parts.
3. Use the value of $T_{x}$ from Step 2 to calculate $y_{p}$.

---

<!-- page 13 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 14

# Premium Calculation for Long-Term Insurance Coverages

Fully continuous: Both benefits and premiums are payable continuously.

Fully discrete: Both benefits and premiums are payable at discrete time points. Unless stated otherwise, discrete time points are the beginning of each year for premiums and the end of each year for death benefits.

Semi-continuous: Premiums are paid at discrete time points and the death benefits are paid at the moment of death.

Special policy: Either non-level benefits or non-level premiums, or both.

## PV of the Net Future Loss at Issue

$$
_0L = PV_0(\text{f. benefits}) - PV_0(\text{f. premiums})
$$

## Equivalence Principle

- $E[_{0}L] = 0$
$\Rightarrow EPV_0(\text{f. premiums}) = EPV_0(\text{f. benefits})$
- The premium determined under the equivalence principle and excluding expenses is called the net premium.

For a whole life insurance policy of $b on (x) with level premiums P:

[tbl-24.md](tbl-24.md)
[tbl-25.md](tbl-25.md)

Under the equivalence principle, we have:

[tbl-26.md](tbl-26.md)
[tbl-27.md](tbl-27.md)

For an endowment insurance policy of $b on (x) with level premiums P, add $\overline{n}$ to A's and a's.

The net premium for fully discrete insurance will be represented by P with the appropriate symbols attached. The following symbols may be used on the exam:

$$
P_x = \frac{A_x}{\overline{a}_x}
$$

$$
P_{x:\overline{n}]}^{1} = \frac{A_{x:\overline{n}]}^{1}}{\overline{a}_{x:\overline{n}]}}
$$

$$
P_{x:\overline{n}]}^{-\frac{1}{2}} = \frac{A_{x:\overline{n}]}}{\overline{a}_{x:\overline{n}]}}
$$

$$
P_{x:\overline{n}]} = \frac{A_{x:\overline{n}]}}{\overline{a}_{x:\overline{n}]}}
$$

If P is not expressed as one of the symbols shown above, then P will be defined in the text of the question.

## Gross Premium

Gross premiums account for both benefits and expenses.

## Types of Expenses

1. Initial Expenses (Acquisition Expenses):
- Associated with issuing a policy.
- Typically incurred at the same time as the first premium payment.

2. Renewal Expenses (Maintenance Expenses):
- Incurred with each premium or annuity payment in subsequent years, covering agent commissions, premium or payment processing, etc.

3. Termination Expenses (Claim/Settlement Expenses):
- Arise at policy expiration, typically due to the policyholder's death or at the end of a policy term.

- These include costs for processing and settling claims.
- When considered, they are added as a minor extra cost on top of benefits paid.

## Gross Future Loss

$$
_0L^g = PV_0(\text{f. benefits}) + PV_0(\text{f. expenses}) - PV_0(\text{f. gross premiums})
$$

## Equivalence Principle

$$
E[_{0}L^g] = 0
$$

$\Rightarrow EPV_0(\text{f. gross premiums})$

$$
= EPV_0(\text{f. benefits}) + EPV_0(\text{f. expenses})
$$

## Variance

$$
Var[_{0}L^g] = (b + E + \frac{G - e_r}{d})^2 Var[Z]
$$

where

$e_i =$ initial expense in year 1

$e_r =$ renewal expense in year 2+

$b =$ benefit amount

$E =$ settlement or claim expense

$G =$ gross premium

$Var[Z] = {}^2A_x - (A_x)^2$ for WL Ins

$Var[Z] = {}^2A_{x:\overline{n}]} - (A_{x:\overline{n}]})^2$ for Edw Ins

- For net future loss, set all expenses to 0.
- For fully continuous policies, replace A and d with their continuous counterparts.
- This shortcut formula can only be used for fully discrete/continuous whole life and endowment insurance. For other products, use basic principles.

## Portfolio Percentile Premium

$$
S = L_1 + L_2 + \dots + L_N
$$

$$
E[S] = N \cdot E[L]
$$

$$
Var[S] = N \cdot Var[L]
$$

Using the portfolio percentile premium principle, the premium is set such that there is a specified probability (x%) that the total loss is negative:

$$
Pr[S &lt; 0] = x\%
$$

## Percentile of _0L

The 100pth percentile of _0L is the value $\pi_p$ such that $Pr[_{0}L \leq \pi_p] = p$. To determine $\pi_p$:

1. Graph _0L on y-axis and $T_x$ on x-axis.
2. Identify the parts of the curve where _0L ≤ $\pi_p$. Determine the value of $T_x$ that corresponds to those parts.
3. Use the value of $T_x$ from Step 2 to calculate $\pi_p$.

---

<!-- page 14 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 15

# Policy Value Calculation for Long-Term Insurance Coverages

## Net Premium Policy Value

PV of the Net future Loss at time t

$$
\mathrm {t L} = \mathrm {P V} _ {\mathrm {t}} (\text {f . b e n e f i t s}) - \mathrm {P V} _ {\mathrm {t}} (\text {f . p r e m i u m s})
$$

## Prospective Method

$$
\mathrm {t V} = \mathrm {E} [ \mathrm {t L} ]
$$

$$
= \operatorname {E P V} _ {\mathrm {t}} (\text {f . b e n e f i t s}) - \operatorname {E P V} _ {\mathrm {t}} (\text {f . p r e m i u m s})
$$

For $_{\mathrm{t}} \mathrm{V}$, if $_{\mathrm{t}}$ is the time of a premium or benefit, it is usual practice to regard:

- All death benefits and related expenses at time $_{\mathrm{t}}$ to have occurred in the past
- All premium payments and premium-related expenses at time $_{\mathrm{t}}$ occurring in the future
- Endowment payments at time $_{\mathrm{t}}$ occurring in the future
- Annuity payments at time $_{\mathrm{t}}$ may be treated either as future or past payments

## Note:

- The time-0 net premium policy value is 0 because the equivalence principle is assumed:

$$
\mathrm {0 V} = \mathrm {E} [ \mathrm {0 L} ] = 0
$$

- The time-n net premium policy value for an n-year term insurance is 0 because there are no future benefits or premiums due at time n:

$$
\mathrm {n V} = 0
$$

- The time-n net premium policy value for an n-year endowment insurance right before the endowment benefit is paid is equal to the endowment benefit, because there are no future premiums due at time n, and the only future benefit due at time n is the endowment benefit.

$$
\mathrm {n V} = \text {e n d o w m e n t}
$$

## Special Formulas

For a fully discrete whole life insurance policy of $b$, the net premium policy value can also be calculated as:

$$
\mathrm {t V} = \left(1 - \frac {\bar {a} _ {\mathrm {x + t}}}{\bar {a} _ {\mathrm {x}}}\right) \cdot \mathrm {b}
$$

$$
\mathrm {t V} = \left(\frac {\mathrm {A} _ {\mathrm {x + t}} - \mathrm {A} _ {\mathrm {x}}}{1 - \mathrm {A} _ {\mathrm {x}}}\right) \cdot \mathrm {b}
$$

## Note:

1. Replace A and a with their continuous counterparts for fully continuous policies.
2. Add $\overline{\mathbf{n}}$ to A's and a's for endowment insurance.
3. These special formulas can only be used for fully discrete/continuous whole life and endowment insurance with ordinary level premium and benefits. For all others, use basic principles.

## Gross Premium Policy Value

### Prospective Method

$$
\mathrm {t V} ^ {\mathrm {g}} = \operatorname {E P V} _ {\mathrm {t}} (\text {f . b e n .}) + \operatorname {E P V} _ {\mathrm {t}} (\text {f . e x p .})
$$

$$
- \operatorname {E P V} _ {\mathrm {t}} (\text {f . p r e .})
$$

$\mathrm{0V^g} = 0$ if the following 2 requirements are satisfied:

1. The gross premium is determined using the equivalence principle.
2. The assumptions used for calculating the policy value are the same as those used in calculating the premium.

### Variance of Loss

$$
\operatorname {V a r} \left[ \mathrm {t L} ^ {\mathrm {g}} \right] = \left(\mathrm {b} + \mathrm {E} + \frac {\mathrm {G} - \mathrm {e} _ {\mathrm {r}}}{\mathrm {d}}\right) ^ {2} \operatorname {V a r} [ \mathrm {Z} ]
$$

$$
\operatorname {V a r} [ Z ] = ^ {2} A _ {x + t} - \left(A _ {x + t}\right) ^ {2} \text { for W L I n s}
$$

$$
\operatorname {V a r} [ Z ] = ^ {2} A _ {x + t: \overline {{n}} - 1} - \left(A _ {x + t: \overline {{n}} - 1}\right) ^ {2} \text { for E d w I n s}
$$

- For net future loss, set all expenses to 0.
- For future loss at issue, set t to 0.
- For fully continuous policies, replace A and d with their continuous counterparts.

## Expense Policy Value

Expense Premium (a.k.a. Expense Loading)

$$
= \text {Gross Premium} - \text {Net Premium}
$$

$$
\mathrm {t V} ^ {\mathrm {e}} = \mathrm {t V} ^ {\mathrm {g}} - \mathrm {t V} ^ {\mathrm {n}}
$$

$$
\mathrm {t V} ^ {\mathrm {e}} = \operatorname {E P V} _ {\mathrm {t}} (\text {f . e x p .})
$$

$$
- \operatorname {E P V} _ {\mathrm {t}} (\text {f . e x p . p r e m i u m})
$$

Expense policy value is usually negative.

Renewal Expense &lt; Expense Loading &lt; Initial Expense

If expenses are level, $_{\mathrm{t}} \mathrm{V}^{\mathrm{e}} = 0$, and $_{\mathrm{t}} \mathrm{V}^{\mathrm{g}} = _{\mathrm{t}} \mathrm{V}^{\mathrm{n}}$.

## Recursive Formula

- Net premium policy value only considers benefits, not expenses:

$$
\left(\mathrm {t V} + \mathrm {P}\right) (1 + \mathrm {i}) = \mathrm {q} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {b} + \mathrm {p} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {t} + 1 \mathrm {V}
$$

or

$$
\left(\mathrm {t V} + \mathrm {P}\right) (1 + \mathrm {i}) = \mathrm {q} _ {\mathrm {x} + \mathrm {t}} \cdot \left(\mathrm {b} - \mathrm {t} + 1 \mathrm {V}\right) + \mathrm {t} + 1 \mathrm {V}
$$

$$
\mathrm {b} - \mathrm {t} + 1 \mathrm {V} \text { is also known as the 'net amount at risk'.}
$$

- Expense policy value only considers expenses, not benefits:

$$
\begin{array}{l} \left(\mathrm {t V} ^ {\mathrm {e}} + \mathrm {P} ^ {\mathrm {e}} - \mathrm {e}\right) (1 + \mathrm {i}) = \mathrm {q} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {E} \\ + \mathrm {p} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {t} + 1 \mathrm {V} ^ {\mathrm {e}} \\ \end{array}
$$

- Gross premium policy value considers both benefits and expenses:

$$
\begin{array}{l} \left(\mathrm {t V} ^ {\mathrm {g}} + \mathrm {G} - \mathrm {e}\right) (1 + \mathrm {i}) = \mathrm {q} _ {\mathrm {x} + \mathrm {t}} \cdot (\mathrm {b} + \mathrm {E}) \\ + \mathrm {p} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {t} + 1 \mathrm {V} ^ {\mathrm {g}} \\ \end{array}
$$

or

$$
\begin{array}{l} \left(\mathrm {t V} ^ {\mathrm {g}} + \mathrm {G} - \mathrm {e}\right) (1 + \mathrm {i}) \\ = \mathrm {q} _ {\mathrm {x} + \mathrm {t}} \cdot (\mathrm {b} + \mathrm {E} - \mathrm {t} + 1 \mathrm {V} ^ {\mathrm {g}}) \\ + \mathrm {t} + 1 \mathrm {V} ^ {\mathrm {g}} \\ \end{array}
$$

$\mathrm{b} + \mathrm{E} - \mathrm{t} + 1 \mathrm{V}^{\mathrm{g}}$ is also known as the 'net amount at risk'.

## For annuities:

- Let $B_{t}$ represent the annuity payment at time $t$.
- If there is an annuity benefit at time $t$, it is treated as a 'negative premium'.
- The net premium policy value is:

$$
\begin{array}{l} \left(\mathrm {t V} + \mathrm {P} _ {\mathrm {t}} - \mathrm {B} _ {\mathrm {t}}\right) (1 + \mathrm {i}) \\ = \mathrm {q} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {b} + \mathrm {p} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {t} + 1 \mathrm {V} \\ \end{array}
$$

## Policy Values Between Premium Dates

$$
(0 \leq s \leq 1)
$$

![img-3.jpeg](img-3.jpeg)

## Exact (Precise) Method

$$
\begin{array}{l} \left(\mathrm {t V} + \mathrm {P}\right) (1 + \mathrm {i}) ^ {\mathrm {s}} = \mathrm {s q} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {b v} ^ {1 - \mathrm {s}} \\ + \mathrm {s p} _ {\mathrm {x} + \mathrm {t}} \cdot \mathrm {t} + \mathrm {s V} \\ \end{array}
$$

$$
\begin{array}{l} \mathrm {t} + \mathrm {s} \mathrm {V} (1 + \mathrm {i}) ^ {1 - \mathrm {s}} = \mathrm {1} - \mathrm {s} \mathrm {q} _ {\mathrm {x} + \mathrm {t} + \mathrm {s}} \cdot \mathrm {b} \\ + 1 - \mathrm {s p} _ {\mathrm {x} + \mathrm {t} + \mathrm {s}} \cdot \mathrm {t} + 1 \mathrm {V} \\ \end{array}
$$

## Linear Approximation

$$
\mathrm {t} + \mathrm {s} \mathrm {V} \approx (\mathrm {t V} + \mathrm {P}) (1 - \mathrm {s}) + \mathrm {s} \cdot \mathrm {t} + 1 \mathrm {V}
$$

---

<!-- page 15 -->

# Modified Reserve

A modified reserve is a reserve computed without expenses but adjusting the valuation premiums to allow implicitly for initial expenses.

For any modified reserve method:
$\mathrm{EPV}_0(\text{modified prems})$
= $\mathrm{EPV}_0(\text{net level prems})$
= $\mathrm{EPV}_0(\text{benefits})$

## Full Preliminary Term (FPT)

The FPT reserve is a special case of modified reserves. The policy is treated as if it were issued one year later, with the first year of the policy being treated as if it were a one-year term insurance.

For example, using this method, a fully discrete whole life insurance of $\$b$ issued to (x) would be treated as if it were a one-year term insurance on (x), followed by a whole life insurance on $(x + 1)$:

- 1st year modified net premium, $\alpha$:
$$
\alpha = b A_{x \cdot \bar{1} \bar{1}}^t = b v q_x
$$

- Renewal modified net premium, $\beta$:
$$
\mathrm{EPV}_1(\text{modified prems}) = \mathrm{EPV}_1(\text{benefits})
$$
$$
\beta \bar{a}_{x+1} = b A_{x+1}
$$
$$
\beta = \frac{b A_{x+1}}{\bar{a}_{x+1}}
$$

- FPT reserves
$$
{}_0V^{\mathrm{FPT}} = 0
$$
$$
{}_1V^{\mathrm{FPT}} = 0
$$
$$
{}_tV^{\mathrm{FPT}} = {}_{t-1}V_{x+1}^n \text{ for } t &gt; 1
$$

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 16

---

<!-- page 16 -->

coachingactuaries

FAM-S

Updated 09/10/25

# Short-Term Insurance and Reinsurance Coverages

## Coverage Modification and Reinsurance

Deductibles, d

Fixed dollar deductible:
a.k.a. or
Y =

Fixed percentage deductible:
D =
Y =

Disappearing deductible:
D =
Y =

Franchise deductible:
Y = {
Policy Limits, u
Y =
Coinsurance, α
Y =
Deductible, Policy Limit, and Coinsurance
Y =
where
d: ordinary deductible (set to if not applicable)
u: policy limit (set to if not applicable)
α: coinsurance (set to if not applicable)
m: maximum covered loss, i.e. m =

## Reinsurance

- Facultative: Used for ceding individual risks.
- Treaty: Used for ceding all risks in a specific line or class of business.
- Quota share: Both parties share a percentage of the total risk.
- Surplus share: Both parties share a percentage of the total risk above the retention limit.
- Excess of loss: The reinsurer is responsible for the claim amounts exceeding the retention limit.

## Severity, Frequency, and Aggregate Models

### Basics

CDFs, Survival Functions, and Hazard Functions

$$
F(x) =
$$

$$
S(x) =
$$

$$
h(x) =
$$

$$
H(x) =
$$

$$
\Rightarrow S(x) =
$$

### Moments

$$
E[g(X)] =
$$

$$
=
$$

$$
k^{\text{th}} \text{ moment: } \mu_k' = ; \mu_1' =
$$

$$
k^{\text{th}} \text{ central moment: } \mu_k =
$$

$$
\operatorname{Var}[X] = \sigma^2 =
$$

$$
\operatorname{Var}[g(X)] =
$$

$$
\text{Covariance: } \operatorname{Cov}(X, Y) =
$$

$$
\text{Coefficient of variation: } CV =
$$

$$
\text{Skewness} = ; \text{Kurtosis} =
$$

## Conditional Distributions

$$
\Pr(A \mid B) =
$$

$$
f_{X|j &lt; X &lt; k}(x) =
$$

where $j &lt; x &lt; k$

## Law of Total Probability

$$
\Pr(X = x) =
$$

## Law of Total Expectation

$$
E_X[X] =
$$

## Law of Total Variance

$$
\operatorname{Var}_X[X] =
$$

## Independence

For independent X and Y,

- $\Pr(X = x, Y = y) =
- $E[g(X) \cdot h(Y)] =$

## Empirical Distributions

Each data point has a probability of .

Empirical CDF:
$F_n(x) =$

Empirical $100p^{\text{th}}$ percentile:
Sample mean: $\bar{x} =$
Biased sample variance:
$$
\operatorname{Var}[X] =
$$

= Unbiased sample variance:
$$
s^2 =
$$

=

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet 1

---

<!-- page 17 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 2

# Severity Models

Incomplete Gamma Function

$$
\Gamma (\alpha ; x) =
$$

where $\mathrm{N}\sim \mathrm{Poisson}(\quad)$

Uniform (a, b)

$$
\mathrm {E} [ \mathrm {X} ] = \quad \operatorname {V a r} [ \mathrm {X} ] =
$$

Special Distribution Shortcuts

[tbl-28.md](tbl-28.md)

Distributions Relationship

[tbl-29.md](tbl-29.md)

Sum of Independent Random Variables

[tbl-30.md](tbl-30.md)

# Roles of Parameters

Shape parameter: affects the general shape of the distribution

Scale parameter: parameter that is multiplied by a positive constant when a random variable is multiplied by that same constant, while all other parameters are unchanged

- To scale any continuous distribution on the exam table except lognormal, inverse Gaussian, and log-t, scale the parameter $\theta$
To scale a normal distribution,

$$
\mathrm {X} \sim \text {Normal} (\mu , \sigma^ {2})
$$

$$
\Downarrow
$$

$$
c X \sim
$$

- To scale a lognormal distribution,

$$
\mathrm {X} \sim \text {Lognormal} (\mu , \sigma^ {2})
$$

$$
\Downarrow
$$

$$
c X \sim
$$

Discrete Mixtures

$$
f _ {X} (x) = \quad \text {where} \sum_ {i = 1} ^ {n} w _ {i} =
$$

Bernoulli Shortcut

If $X =$

then $\operatorname{Var}[X] =$

# Severity Models w/ Coverage Modifications

$\mathrm{Y}^{\mathrm{L}}$: Payment per loss

Policy Limits, u

$$
Y ^ {L} =
$$

$$
\begin{array}{l} \operatorname {E} \left[ \left(Y ^ {L}\right) ^ {k} \right] = \\ = \\ = \\ \end{array}
$$

Increased Limit Factor, ILF =

- $b$: original limit
- $u$: increased limit

Deductibles, d

Ordinary deductible:

$$
Y ^ {L} =
$$

$$
\begin{array}{l} \operatorname {E} \left[ Y ^ {\mathrm {L}} \right] = \\ \operatorname {E} \left[ \left(Y ^ {\mathrm {L}}\right) ^ {\mathrm {k}} \right] = \\ = \\ = \\ \end{array}
$$

Loss elimination ratio: LER =

Franchise deductible:

$$
Y ^ {L} =
$$

$$
\operatorname {E} \left[ Y ^ {\mathrm {L}} \right] =
$$

Payment per Payment

$$
Y ^ {P}:
$$

$$
\begin{array}{l} \operatorname {E} \left[ \left(Y ^ {P}\right) ^ {k} \right] = \\ \operatorname {E} \left[ \left(Y ^ {\mathrm {L}}\right) ^ {k} \right] = \\ \end{array}
$$

With ordinary deductible d,

$$
\operatorname {E} \left[ Y ^ {\mathrm {P}} \right] =
$$

Special Shortcuts for e(d)

[tbl-31.md](tbl-31.md)

The Ultimate Formula

$$
\begin{array}{l} \operatorname {E} \left[ Y ^ {\mathrm {L}} \right] \\ = \\ \end{array}
$$

where

d: deductible (set to if not applicable)
u: policy limit (set to if not applicable)
$\alpha$: coinsurance (set to if not applicable)
r: inflation rate (set to if not applicable)
m: maximum covered loss, i.e. m =

# Frequency Models

Distributions Relationship

[tbl-32.md](tbl-32.md)

Sum of Independent Random Variables

[tbl-33.md](tbl-33.md)

(a, b, 0) Class Property

$$
\frac {p _ {n}}{p _ {n - 1}} = \quad , \text {for} n = 1, 2, \dots
$$

Note: Included in exam table Appendix B.2.

Choosing from (a, b, 0) Class

Two methods to fit data to an (a, b, 0) class distribution:

- Method 1:
- Method 2:

[tbl-34.md](tbl-34.md)

---

<!-- page 18 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 3

# Zero-Truncated Distributions

$$
\mathrm{p}_{\mathrm{n}}^{\mathrm{T}} = \quad , \text{for } n = 1, 2, \dots
$$

$$
\mathrm{E}\left[\left(\mathrm{N}^{\mathrm{T}}\right)^{\mathrm{k}}\right] =
$$

# Zero-Modified Distributions

$$
\mathrm{p}_{\mathrm{n}}^{\mathrm{M}} = \quad , \text{for } n = 1, 2, \dots
$$

$$
= \quad \mathrm{E}\left[\left(\mathrm{N}^{\mathrm{M}}\right)^{\mathrm{k}}\right] =
$$

# Aggregate Models

## Collective Risk Model

If $S = \sum_{i=1}^{N} X_i$ for independent N and X, then:

- E[S] =
- Var[S] =

## Normal Approximation

Approximate S as

## Lognormal Approximation

Approximate S as

# Aggregate Payments

$$
S = \quad :
$$

- E[S] =
- Var[S] =

# Risk Measures

## Value-at-Risk (VaR)

$$
\mathrm{VaR}_{\mathrm{p}}(\mathrm{X}) =
$$

## Tail-Value-at-Risk (TVaR)

$$
\mathrm{TVaR}_{\mathrm{p}}(\mathrm{X}) =
$$

=

[tbl-35.md](tbl-35.md)

# Coherence

$\rho(X)$ is coherent if it satisfies the properties below:

VaR is

TVaR is

## Tail Weight

Fewer positive raw moments $\Rightarrow$

# Parametric Estimation

## Maximum Likelihood Estimators

Steps to Calculating MLE

# Incomplete Data

[tbl-36.md](tbl-36.md)

# Special Cases

[tbl-37.md](tbl-37.md)

Uniform Distribution on $(0, \theta)$:

- $\hat{\theta} =$

# Introduction to Credibility

## Classical Credibility

a.k.a. Limited Fluctuation Credibility

## Full Credibility

# of exposures needed for full credibility, $n_e$:

Full credibility of aggregate claims:

$$
n_e =
$$

# of claims needed for full credibility, $n_c$:

Full credibility of aggregate claims:

$$
n_c =
$$

Full credibility of claim frequency:

Full credibility of claim severity:

## Partial Credibility

Credibility premium:

where

- M: manual premium
- Z: credibility factor/credibility

Square Root Rule: $Z =$

where

- n: actual # of exposures
- n': actual # of claims

---

<!-- page 19 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 4

# Pricing and Reserving for Short-Term Insurance Coverages

## Loss Reserving

**Expected Loss Ratio Method**

1. $\hat{\mathrm{L}}^{\mathrm{ult.}} =$
2. $\mathrm{R} =$

**Chain-Ladder Method**

a.k.a. Loss Development/Triangle Method

1. $\mathrm{f_i^{ult.}} =$
2. $\hat{\mathrm{L}}_{\mathrm{i}}^{\mathrm{ult.}} =$
3. $\mathrm{R} =$

**Bornhuetter-Ferguson Method**

$\mathrm{R} =$

where $\mathrm{f}^{\mathrm{ult.}}$ is calculated based on

Alternatively,

$\mathrm{R} =$

where $\mathrm{w} =$

## Data Preparation for Ratemaking

**Losses**

![img-4.jpeg](img-4.jpeg)

**Incurred losses for CY i:** $\mathrm{L_i^I} =$

where $R_{i}$ is the reserves at the end of CY i

**Incurred losses for AY or PY i:** $\mathrm{L_i^I} =$

where $R_{i}$ is the reserves as of the

**valuation date**

**Expenses and Profit**

**Variable Expense Ratio:** $\mathrm{V} =$

**Fixed Expense Ratio:** $\mathrm{F} =$

**Permissible Loss Ratio:** $\mathrm{PLR} =$

where $Q_{T}$ is the target profit and

**contingencies ratio**

## Premium

![img-5.jpeg](img-5.jpeg)

**Unearned premium for CY i:**

$\mathrm{P_i^U} =$

**Extension of Exposures Method**

Recalculates the premiums of historical policies under the current rate level

## Parallelogram Method

Calculates average factors to be applied to the aggregate historical premiums to make them on-level

## Ratemaking

**Loss Ratio Method**

Indicated Avg. Rate Change =

**Pure Premium Method**

a.k.a. Loss Cost Method

Indicated Avg. Rate =

# Option Pricing Fundamentals

## Introduction to Options

### Call Option

- A long call is the right (but not obligation) to at the strike price.
- Payoff =
- Insurance against a stock price

![img-6.jpeg](img-6.jpeg)

### Put Option

- A long put is the right (but not obligation) to at the strike price.
- Payoff =
- Insurance against a stock price

![img-7.jpeg](img-7.jpeg)

## Option Moneyness

- **In-the-money:** If exercised, option payoff is .
- **At-the-money:** If exercised, option payoff is .
- **Out-of-the-money:** If exercised, option payoff is .

## Put-Call Parity

$$
c(t) - p(t) =
$$

10

---

<!-- page 20 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 5

# Binomial Option Pricing Model

## Option Pricing: Replicating Portfolio

An option can be replicated by

$\Delta$ shares of the underlying stock

and $B$ at the risk-free rate.

$$
u = \quad d =
$$

$$
\Delta = \quad B =
$$

$$
V =
$$

[tbl-38.md](tbl-38.md)

- To replicate a call, shares and money.
- To replicate a put, shares and money.

## Option Pricing: Risk-Neutral Valuation

$$
1 - q =
$$

$$
V_0 =
$$

$$
=
$$

## No-Arbitrage Condition

Arbitrage is possible if the following inequality is not satisfied:

## Probability

For $n$ periods, let $k$ be the number of "down" jumps needed to reach an ending node. Then, the risk-neutral probability of reaching that node is given by:

# Black-Scholes Option Pricing Model

## Lognormal Model for Stock Prices

Assume the current time is time $t$, the log-return on the stock is normally distributed:

$$
\sim N[m, v^2]
$$

- $m =$
- $v^2 =$
- $\frac{S_{t + \tau}}{S_t} \sim$

The real-world probability of a stock price being less than some value $K$ at time $t + \tau$ is:

$$
\Pr[S_{t + \tau} &lt; K] =
$$

where $Z \sim N(0,1)$.

## Black-Scholes-Merton Formula

For a stock that pays no

dividends, the BSM formula is:

$$
c(t) =
$$

$$
p(t) =
$$

$$
d_1(t) =
$$

$$
d_2(t) =
$$

The BSM formula for call options can be continuously replicated by:

The BSM formula for put options can be continuously replicated by:

---

<!-- page 21 -->

coachingactuaries

FAM-L

Updated 03/04/26

# Long-Term Insurance Coverages

## Introduction

### Insurable Interest

- An insurable interest exists if the death of the insured would cause the policyholder to suffer a financial loss.
- An insurance payoff should not leave the beneficiary financially better off than if the insured life had not died.

## Traditional Insurance Contracts

### Term Insurance

Pays a lump sum benefit on death if death occurs within a fixed term

### Purposes of term insurance:

- Family protection
- Key Person Insurance/COLI (Company Owned Life Insurance): Protect business against deaths of key employees

### Types of term insurance policies:

- Level term insurance
- Decreasing term insurance
- Renewable term insurance
- Convertible term insurance

### Whole Life Insurance

Pays a lump sum benefit on death whenever it occurs

- May pay a cash value/surrender value upon lapse or surrender after an initial period.
- In the early years of the policy, the cash values tend to be low. In later years, the cash values may be substantial, but typically less than the sum insured.
- Non-forfeiture laws require insurers to pay specified cash values, or equivalent, for traditional whole life insurance.

### Lapse-Supported Insurance:

Cash values may not be available for some policies, particularly those intended for older policyholders, if the policy is terminated or lapses. The excess funds from these lapsed policies can be used to support the remaining policies, resulting in lower premiums.

### Stranger Owned Life Insurance (STOLI):

An arrangement in which an investment firm holds a life insurance policy without insurable interest on the insured.

- **Viatical settlement**: A special type of STOLI where the policyholder diagnosed with a terminal illness sells their policy to a third party

### Participating Insurance (with-profit):

Shares profits on invested premiums with policyholders in the form of cash dividends or reduced premiums in North America, while in the UK and Australia profits are used to increase the death benefit through bonuses:

- **Reversionary bonuses**: Applied to the contracts in force, increasing the benefits by a specified percentage.
- Simple reversionary bonus
- Compound reversionary bonus
- Super-compound reversionary bonus
- **Terminal bonuses**: Awarded and paid on death or end of the term

### Key differences between cash dividends and bonuses:

[tbl-39.md](tbl-39.md)

## Endowment Insurance

Pays a lump sum benefit on the earlier of death and the end of a specified term

## Options and Variations on Traditional Insurance

- Joint life insurance
- Multiple life insurance
- Guaranteed cash values
- Policy loans
- Accelerated death benefit
- Accidental death benefit
- Premium waiver on disability
- Family income benefit (FIB)
- Critical illness insurance

## Modern Insurance Contracts

Modern insurance products are more flexible and usually combine insurance coverage with a significant investment element. The reasons for the changes include:

- Competition with mutual funds and banks for policyholders' savings
- Changing demographics and lifecycles impact insurance design
- Developments in science and technology
- Better informed customers

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet 6

---

<!-- page 22 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 7

# Universal Life Insurance

- It is generally issued as a whole life contract, but with transparent cash values.
- It can be viewed as a form of savings account with built-in life insurance.
- The death benefit under these contracts may be fixed or increase as the invested premiums earn interest.
- Profits from the insurer are shared through the credited interest rate.
- Premiums and credited interest are deposited into a notional account, which is subject to monthly deductions to cover cost of life insurance and expenses.
- Policyholders may reduce or skip paying premiums as long as the account balance in the notional account is sufficient to cover costs.

# Unitized With-Profit Insurance

Premiums are used to purchase units, which increase in value increases the benefits in the form of bonuses

# Equity-Linked Insurance

- Benefits are linked to the performance of an investment fund and may increase or decrease over time
- Often comes with a Guaranteed Minimum Death Benefit (GMDB) and a Guaranteed Minimum Maturity Benefit (GMMB)
- Known as variable annuities or segregated funds in North America and unit-linked insurance outside of North America

# Distribution Methods, Underwriting, and Premiums

## Distribution methods:

1. Commission system: Insurers hire brokers or other financial advisors to sell their products
2. Direct marketing: Insurers sell directly to the public through television advertising or other telemarketing methods

# Underwriting

The process by which insurance companies collect and evaluate information on applicants of life insurance contracts

## Level of underwriting depends on:

- Type of insurance being purchased
- Amount of benefit
- Distribution method

## Classification of applicants

- Preferred lives
- Normal lives
- Rated lives
- Uninsurable lives

Adverse selection: Individuals with very high risk buy disproportionately high amounts of insurance, leading to excessive losses to the insurer

# Premiums

Premiums can be paid as a single premium or a regular series of premiums.

Assessmentism: The practice of matching annual income and expenses

# Life Annuities

- Whole life annuity
- Temporary life annuity
- Single premium deferred annuity (SPDA)
- Single premium immediate annuity (SPIA)
- Regular premium deferred annuity (RPDA)
- Joint life annuity: Makes payments until the first death
- Last survivor annuity: Makes payments until the last death
- Reversionary annuity: Makes payments to the annuitant after the death of the insured, for as long as the annuitant survives
- Guaranteed annuity: Makes payments for a minimum period, regardless of whether the annuitant is alive or dead, then payments continue as long as the annuitant survives

# Long-Term Coverages in Health Insurance

Waiting/elimination period: Amount of time the insured must wait to receive benefit payments

Benefit term: Maximum length of time over which benefits will be paid

Off period: Minimum length of time that must pass between two periods of disability for them to be considered separate

# Disability Income Insurance

- Level premiums are paid while healthy
- Benefits are paid while disabled until the earliest of:
- Recovery to full health
- End of benefit term
- Death

Factors affecting the level and/or timing of the disability benefits:

- Extent to which the insured can work after the disability
- Total disability: Unable to perform any job
- Partial disability: Able to work but cannot earn full salary
- Other sources of income
- Types of coverage
- Own job: Pay benefits when insured cannot perform his/her own job
- Any job: Pay benefits when insured cannot perform any job at all
- Inflation

# Long Term Care Insurance

- Level premiums are paid while healthy
- Payments of benefit commence when the policyholder cannot perform ≥ 2 ADLs

Activities of daily living (ADLs):

- Bathing
- Toileting
- Dressing
- Continence
- Eating
- Transferring

Form of LTC benefits:

- Reimbursement
- Fixed annuity payments

Hybrid LTC and life insurance policies pay benefit using one of the approaches below:

- Return of premium
- Accelerated benefit

---

<!-- page 23 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 8

# Critical Illness Insurance

Pay a lump sum benefit when the insured is diagnosed with a covered illness or condition

- May be offered as an accelerated benefit rider on a life insurance policy

# Chronic Illness Insurance

Pay a lump sum benefit or annuity when the insured is diagnosed with a chronic illness

# Mutual and Proprietary Insurers

## Mutual Insurance Company

- Owned by with-profit policyholders
- Distributes all profits to with-profit policyholders

## Proprietary Insurance Company

- Owned by shareholders
- Profits are shared between shareholders and with-profit policyholders

# Other Life Contingent Contracts

## Continuing Care Retirement Communities

Levels of residence:

1. Independent living units (ILU)
2. Assisted living units (ALU)
3. Skilled nursing facility (SNF)

Types of CCRC contracts:

1. Full life care/life care
2. Modified life care
3. Fee-for-service

## Structured Settlements

A payment schedule where the responsible party compensates the injured party (IP)

- Often used for payments under Workers Compensation insurance
- Typically includes an immediate lump sum and an annuity
- If the IP is severely injured, interim benefits are made until the time of maximum medical improvement, which is when the final structured settlement will be determined

Approaches to determine annuity payments:

1. Top-down
2. Bottom-up

# Pensions

An employer-sponsored plan designed to provide employees with retirement income

## Defined Contribution (DC) Pension Plan

Specifies the amount, usually as a percentage of salary, the employer and the employee will contribute into the pension fund

## Defined Benefit (DB) Pension Plan

Specifies the amount of annual pension the employee will receive

Annual retirement benefit = n · S · α

Plan type:

- Final salary pension plan
- Career average earnings pension plan
- Career average revalued earnings pension plan

# Mortality Models

## Probability Functions

### Survival Function

$T_{x}$:

$S_{x}(t)$:

=

=

=

$S_{x}(t)$ must satisfy:

- $S_{x}(0) = $
- $S_{x}(\infty) = $
- $S_{x}(t)$

### Actuarial Notations

$\mathrm{tp_x}$

=

=

$\mathrm{tq_x}$

=

=

$q_{x}$ is also known as

$\mathrm{tp_x + tq_x =}$

$\mathrm{u|tq_x}$

=

=

=

$\mathrm{np_x =}$

## Curtate Future Lifetime

$K_{x}$:

$K_{x} =$

$\operatorname{Pr}\left[K_{x} = k\right] =$

$\mathrm{nq_x =}$

=

$\operatorname{Pr}\left[K_{x} &gt; k\right] =$

$\operatorname{Pr}\left[K_{x} \leq k\right] =$

## Life Table

$\mathrm{tp_x =}$

$\mathrm{tq_x =}$

$\mathrm{u|tq_x =}$

## Force of Mortality

$\mu_{x + t} =$

$= \quad = \quad =$

$f_{x}(t) =$

## Finding $\mathrm{np_x}$ Using Force of Mortality

$\mathrm{np_x =}$

=

## Properties of Force of Mortality

## Adding/Multiplying a Constant

- $\mu_{x + t}^{*} = \mu_{x + t} + k \Rightarrow n p_{x}^{*} =$
- $\mu_{x + t}^{*} = k \cdot \mu_{x + t} \Rightarrow n p_{x}^{*} =$

## Extra Mortality Risk

- Age rating: Adding additional years to a person's age, effectively treating the person as a different aged risk, e.g., 5-year age rating to (50) means treating (50) as if he/she is 55 years old.
- Adjusting force of mortality: Adding a constant to the force of mortality.
- Adjusting mortality rates: Multiplying the mortality rate for standard lives by a constant.

---

<!-- page 24 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 9

# Moments

## Complete Expectation

- First Moment
$$
\begin{array}{l}
\hat{e}_x = E[T_x] \\
= \\
= \\
\end{array}
$$

- Second Moment
$$
\begin{array}{l}
E[T_x^2] = \\
= \\
\end{array}
$$

- Variance
$$
\operatorname{Var}[T_x] =
$$

## Curtate Expectation

- First Moment
$$
\begin{array}{l}
e_x = E[K_x] \\
= \\
= \\
\end{array}
$$

- Second Moment
$$
\begin{array}{l}
E[K_x^2] = \\
= \\
\end{array}
$$

- Variance
$$
\operatorname{Var}[K_x] =
$$

## Temporary Expectation

- First Moment
$$
\begin{array}{l}
\hat{e}_{x:\overline{n|}} = E[\min(T_x, n)] \\
= \\
= \\
\end{array}
$$

$$
\begin{array}{l}
e_{x:\overline{n|}} = E[\min(K_x, n)] \\
= \\
= \\
\end{array}
$$

- Second Moment
$$
\begin{array}{l}
E[(\min(T_x, n))^2] \\
= \\
= \\
\end{array}
$$

$$
E[(\min(K_x, n))^2]
$$

$$
= 1, \quad = 0.5
$$

- Variance
$$
\operatorname{Var}[\min(T_x, n)]
$$

$$
= 0.5
$$

$$
\operatorname{Var}[\min(K_x, n)]
$$

$$
= 0.5
$$

## Relationship between $\hat{e}_x$ and $e_x$

$$
\hat{e}_x \approx
$$

## Recursive Formulas

$$
\begin{array}{l}
\hat{e}_x = \\
e_x = \\
\hat{e}_{x:\overline{m+n|}} = \\
e_{x:\overline{m+n|}} = \\
e_x = p_x( \\
\end{array}
$$

## Unique Mortality Laws

### Constant Force of Mortality

**Key Idea:**

$$
t p_x = \\
f_x(t) = \quad \Rightarrow T_x \sim \\
$$

$$
\hat{e}_x =
$$

$$
\operatorname{Var}[T_x] =
$$

$$
\hat{e}_{x:\overline{n|}} =
$$

### Uniform Distribution

**Key Idea:**

$$
\begin{array}{l}
t q_x = \\
= \\
t p_x = \\
\mu_x = \quad \Rightarrow \quad \mu_{x+t} = \\
\hat{e}_x = \\
\operatorname{Var}[T_x] = \\
\hat{e}_{x:\overline{n|}} = \\
l_x = \\
\end{array}
$$

## Beta Distribution (Generalized Uniform)

$$
\begin{array}{l}
\mu_x = \\
t p_x = \\
l_x = \\
\hat{e}_x = \\
\end{array}
$$

### Gompertz's Law

$$
\begin{array}{l}
\mu_x = B c^x \quad c &gt; 1, B &gt; 0 \\
t p_x = \exp \left[ - \frac{B}{\ln c} c^x (c^t - 1) \right] \\
\end{array}
$$

### Makeham's Law

$$
\begin{array}{l}
\mu_x = A + B c^x \quad c &gt; 1, B &gt; 0, A \geq -B \\
t p_x = \exp \left[ - A t - \frac{B}{\ln c} c^x (c^t - 1) \right] \\
\end{array}
$$

- Available on the last page of exam table
- For Gompertz, set $A = 0$.

## Fractional Ages

### UDD $(0 \leq t \leq 1)$

**Use**
- interpolation:
$$
l_{x+t} = \\
t q_x = \\
t q_{x+s} = \quad \text{for } 0 \leq s + t \leq 1
$$
$$
\mu_{x+t} = \\
f_x(t) = \\
\hat{e}_x = e_x + \\
\hat{e}_x = 0.5 q_x + \\
$$

### Constant Force of Mortality $(0 \leq t \leq 1)$

**Use**
- interpolation:
$$
l_{x+t} = \\
t p_x = \\
t p_{x+s} = \quad \text{for } 0 \leq s + t \leq 1
$$
$$
\mu_{x+t} = \\
f_x(t) = \\
$$

## Select &amp; Ultimate Mortality

The age at which a person is selected is denoted as $t$.

Select mortality is written as where $x$ is the selected age and $t$ is the number of years after selection.

The mortality after the select period is called the ultimate mortality, where:

$$
q_{|x|+t} = 1
$$

---

<!-- page 25 -->

# Common Approach

1. Read from the left to the right and then continue downwards:

[tbl-40.md](tbl-40.md)

2. Read in a diagonal direction until we reach the ultimate column, and then proceed downwards:

[tbl-41.md](tbl-41.md)

# Present Value Random Variables for Insurance

In general, to calculate the EPV of insurance benefits, sum/integrate the product of the following three components over all possible payment times:

1. the benefit amount
2. the appropriate discount factor
3. the probability that the benefit will be paid at that time

# Present Value (Interest Only)

[tbl-42.md](tbl-42.md)

# Expected Present Value (Interest + Mortality)

[tbl-43.md](tbl-43.md)

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet

---

<!-- page 26 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 11

# Varying Insurance

$$
(\mathrm {I A}) _ {\mathrm {x}} =
$$

$$
(\overline {{\mathrm {I A}}}) _ {\mathrm {x}} =
$$

$$
(\mathrm {I A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} =
$$

$$
(\overline {{\mathrm {I A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} =
$$

$$
(\mathrm {D A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} =
$$

$$
(\overline {{\mathrm {D A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} =
$$

$$
(\mathrm {I A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} + (\mathrm {D A}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} = \\
(\overline {{\mathrm {I A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} + (\overline {{\mathrm {D A}}}) _ {\mathrm {x}: \overline {{\mathrm {n}}} |} ^ {\mathrm {1}} =
$$

# SULT

$\mathrm{tE_x}$  can be calculated as:

-  $\mathrm{tE_x} =$
-  $\mathrm{t + hE_x} =$

${}^{2}\mathrm{E}_{\mathrm{x}}$  can be calculated as:

-  ${}^{2}\mathrm{E}_{\mathrm{x}} =$
-  ${}_{\mathrm{t}}^{2}\mathrm{E}_{\mathrm{x}} =$

$A_{\mathrm{x}:\overline{\mathrm{n}} ]}^{1}$  can be calculated as:

-  $A_{\mathrm{x}:\overline{\mathrm{n}}}^{\mathrm{1}} =$
-  $A_{\mathrm{x}:\overline{\mathrm{n}}}^{\mathrm{1}} =$

# Shortcuts

The following shortcuts for constant force can be useful on current exams. For uniform distribution, just use basic principles.

[tbl-44.md](tbl-44.md)

# Variances

[tbl-45.md](tbl-45.md)

Calculate  $^2\mathrm{A}$  and  $^2\overline{\mathrm{A}}$  similarly to  $\mathrm{A}$  and  $\overline{\mathrm{A}}$ , but with double the force of interest,  $\delta$ . Equivalently, replace  $\mathbf{v}$  with  $\mathbf{v}^2$ , or replace  $\mathbf{i}$  with  $2\mathbf{i} + \mathbf{i}^2$ .

# Recursive Formulas

$$
\mathrm {A} _ {\mathrm {x}} =
$$

$$
\mathrm {A} _ {\mathrm {x}: \overline {{\mathrm {n}}} ]} ^ {1} =
$$

$$
(\mathrm {I A}) _ {\mathrm {x}} =
$$

# 1/mthly Insurance

$$
\mathrm {K} _ {\mathrm {x}} ^ {(\mathrm {m})} =
$$

$$
\Pr \left[ \mathrm {k} _ {\mathrm {x}} ^ {(\mathrm {m})} = \mathrm {k} \right] =
$$

Whole life insurance of $1 payable at the end of the 1/mth year of death:

$$
Z =
$$

$$
A _ {x} ^ {(m)} =
$$

n-year term life insurance of $1 payable at the end of the 1/mth year of death:

$$
Z =
$$

$$
A _ {x: \overline {n}} ^ {1 (\underline {m})} =
$$

where mn represents the number of periods

# Recursive Formulas

$$
A _ {x} ^ {(m)} = A _ {x: \overline {n}} ^ {1 (\underline {m})} +
$$

$$
A _ {x} ^ {(m)} = \frac {1}{\overline {m}} q _ {x} +
$$

# UDD Assumption

$$
A _ {x} ^ {(m)} =
$$

$$
A _ {x: \overline {n}} ^ {1 (\underline {m})} =
$$

$$
\mathrm {n} \mid A _ {\mathrm {x}} ^ {(\mathrm {m})} =
$$

$$
A _ {\overline {x}: \overline {n}} ^ {(\mathrm {m})} =
$$

For continuous insurances, set  $\mathfrak{m}$  to  $\infty$ :

-  $A^{(\infty)} =$
-  $\mathrm{i}^{(\infty)} = \Rightarrow \frac{1}{\mathrm{i}^{(\infty)}} =$

Calculate  $^2\mathrm{A}$  and  $^2\overline{\mathrm{A}}$  similarly to  $\mathrm{A}$  and  $\overline{\mathrm{A}}$ , but with double the force of interest.

Equivalently, replace  $\mathbf{v}$  with  $\mathbf{v}^2$ , or replace  $\mathbf{i}$  with  $2\mathbf{i} + \mathbf{i}^2$ . For example:

$$
{ } ^ { 2 } \overline { { \mathrm { A } } } _ { \mathrm { x } } = \frac { \mathrm { i } ^ { 2 } + 2 \mathrm { i } } { 2 \delta } { } ^ { 2 } \mathrm { A } _ { \mathrm { x } }
$$

---

<!-- page 27 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 12

# Claims Acceleration Approach

$$
\begin{array}{l}
A_{x}^{(m)} \approx \\
A_{x:\overline{n}]}^{(\mathrm{m})} \approx \\
\mathrm{nj} A_{x}^{(m)} \approx \\
A_{x:\overline{n}]}^{(\mathrm{m})} \approx \\
\end{array}
$$

They have the same structure as the UDD formulas, except that the adjustment factor is instead of

For continuous insurances, set m to $\infty$:

- $A^{(\infty)} =$
- $\frac{m - 1}{2m} =$

# Interest Conversion

$$
\begin{array}{l}
\left(1 + \frac{\mathrm{i}^{(\mathrm{m})}}{\mathrm{m}}\right)^{\mathrm{m}} = \\
= \\
= \\
\end{array}
$$

The values for $\mathrm{i}^{(\mathrm{m})}, \mathrm{d}^{(\mathrm{m})}$, and $\frac{1}{\mathrm{i}^{(\mathrm{m})}}$ at $\mathrm{i} = 0.05$ are also given in the exam table.

# Percentiles

The 100pth percentile of Z is the value $z_p$ such that:

$$
\Pr\left[Z \leq z_p\right] = p
$$

To calculate $z_p$:

1. Draw a graph with Z on y-axis and $T_x$ on x-axis.
2. Identify the parts of the curve where $Z \leq z_p$. Determine the value of $T_x$ that corresponds to those parts.
3. Use the value of $T_x$ from Step 2 to calculate $z_p$.

# Present Value Random Variables for Annuities

In general, to calculate the EPV of a life annuity, sum/integrate the product of the following three components over all possible payment times:

1. the amount paid
2. the appropriate discount factor
3. the probability that the payment is made at that time

# Present Value (Interest Only)

[tbl-46.md](tbl-46.md)

# Expected Present Value (Interest + Mortality)

[tbl-47.md](tbl-47.md)

# Annuity Immediate

$$
\begin{array}{l}
a_{x} = \\
a_{x:\overline{n}]} = \\
\end{array}
$$

---

<!-- page 28 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 13

# Varying Annuities

$$
(\mathrm {I a}) _ {\mathrm {x}} =
$$

$$
(\bar {\mathrm {I a}}) _ {\mathrm {x}} =
$$

$$
(\mathrm {I a}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

$$
(\bar {\mathrm {I a}}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

$$
(\mathrm {D a}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

$$
(\bar {\mathrm {D a}}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

$$
(\mathrm {I a}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} + (\mathrm {D a}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

$$
(\bar {\mathrm {I a}}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} + (\bar {\mathrm {D a}}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

# Shortcuts

The following shortcuts for constant force can be useful on current exams. For uniform distribution, just use basic principles.

[tbl-48.md](tbl-48.md)

# Variances

[tbl-49.md](tbl-49.md)

Replace A with $\overline{A}$ and d with $\delta$ for continuous cases.

# Recursive Formulas

$$
\bar {a} _ {x} =
$$

$$
\bar {a} _ {x: \bar {n} ]} =
$$

$$
(\mathrm {I a}) _ {\mathrm {x}} =
$$

$$
(\mathrm {I a}) _ {\mathrm {x}} =
$$

$$
(\mathrm {I a}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

$$
(\mathrm {I a}) _ {\mathrm {x}: \bar {\mathrm {n}} ]} =
$$

# Relationship between Insurances and Annuities

[tbl-50.md](tbl-50.md)

# 1/mthly Annuity

$$
&lt;   &lt;   &lt;   &lt;
$$

$$
A _ {x} ^ {(m)} =
$$

$$
A _ {x: \bar {n} ]} ^ {(m)} =
$$

$$
a _ {x} ^ {(m)} = \bar {a} _ {x} ^ {(m)} -
$$

$$
\bar {a} _ {x: \bar {n} ]} ^ {(m)} - \bar {a} _ {x: \bar {n} ]} ^ {(m)} =
$$

# Recursive Formulas

$$
\bar {a} _ {\mathrm {x}} ^ {(\mathrm {m})} = \bar {a} _ {\mathrm {x}: \bar {\mathrm {n}} ]} ^ {(\mathrm {m})} +
$$

$$
\bar {a} _ {\mathrm {x}} ^ {(\mathrm {m})} = \frac {1}{\mathrm {m}} +
$$

# UDD Assumption

$$
\bar {a} _ {\mathrm {x}} ^ {(\mathrm {m})} =
$$

$$
\bar {a} _ {\mathrm {x}: \bar {\mathrm {n}} ]} ^ {(\mathrm {m})} =
$$

$$
\text{n} \bar {a} _ {\mathrm {x}} ^ {(\mathrm {m})} =
$$

where:

$$
\alpha (m) = \frac {i d}{i ^ {(m)} d ^ {(m)}} \quad \beta (m) = \frac {i - i ^ {(m)}}{i ^ {(m)} d ^ {(m)}}
$$

Note:

- The formulas for $\alpha(m)$ and $\beta(m)$ only depend on interest.
- The formulas for $\alpha(m)$ and $\beta(m)$ are provided on the exam table.
- The values for $\alpha(m)$ and $\beta(m)$ when $i = 0.05$ are also given in the exam table.

# Woolhouse's Formula (3 terms)

$$
\bar {a} _ {x} ^ {(m)} \approx \bar {a} _ {x} - \frac {m - 1}{2 m} - \frac {m ^ {2} - 1}{1 2 m ^ {2}} (\mu_ {x} + \delta)
$$

- The formula is provided on the exam table.
- If the question asks to use the Woolhouse's formula with two terms, just drop the last term, and thus:

$$
\bar {a} _ {\mathrm {x}} ^ {(\mathrm {m})} \approx
$$

- If $\mu_{\mathrm{x}}$ is not available, approximate $\mu_{\mathrm{x}}$ as:

$$
\mu_ {x} \approx
$$

- To find $\bar{a}_{x:\bar{n}]}^{(\mathrm{m})}$, use the relationship below and apply Woolhouse's formula to approximate $\bar{a}_x^{(\mathrm{m})}$ and $\bar{a}_{x + n}^{(\mathrm{m})}$:

$$
\bar {a} _ {\mathrm {x}: \mathrm {n} ]} ^ {(\mathrm {m})} =
$$

For 2-term Woolhouse, we get:

$$
\bar {a} _ {\mathrm {x}: \bar {\mathrm {n}} ]} ^ {(\mathrm {m})} \approx
$$

- To approximate insurance factors, first use Woolhouse's formula to approximate annuity factor, and then use the insurance-annuity relationship below:

$$
A _ {x} ^ {(m)} =
$$

$$
A _ {x: \bar {n} ]} ^ {(m)} =
$$

- To approximate the EPV of a continuous life annuity using Woolhouse's formula, let $m \to \infty$:

$$
\lim _ {m \rightarrow \infty} \bar {a} _ {x} ^ {(m)} = \bar {a} _ {x} \approx
$$

- If the interest rate is 0, we have:

$$
\bar {e} _ {\mathrm {x}} \approx
$$

# Percentiles

The 100pth percentile of Y is the value $y_p$ such that:

$$
\Pr \left[ \mathrm {Y} \leq \mathrm {y} _ {\mathrm {p}} \right] = \mathrm {p}
$$

To calculate $y_p$:

1. Draw a graph with Y on y-axis and $T_x$ on x-axis.
2. Identify the parts of the curve where $Y \leq y_p$. Determine the value of $T_x$ that corresponds to those parts.
3. Use the value of $T_x$ from Step 2 to calculate $y_p$.

---

<!-- page 29 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 14

# Premium Calculation for Long-Term Insurance Coverages

Fully continuous:

Fully discrete:

Semi-continuous:

Special policy:

PV of the Net Future Loss at Issue

$$
_0L =
$$

Equivalence Principle

- $E_{[0L]} =$
$\Rightarrow \mathrm{EPV}_0(\mathrm{f. premiums}) =$
- The premium determined under the equivalence principle and excluding expenses is called the net premium.

For a whole life insurance policy of $b on (x) with level premiums P:

[tbl-51.md](tbl-51.md)
[tbl-52.md](tbl-52.md)

Under the equivalence principle, we have:

[tbl-53.md](tbl-53.md)
[tbl-54.md](tbl-54.md)

For an endowment insurance policy of $b on (x) with level premiums P, add $\overline{n}$ to A's and a's.

The net premium for fully discrete insurance will be represented by P with the appropriate symbols attached. The following symbols may be used on the exam:

$$
P_x =
$$

$$
P_{x:\overline{n}}^1 =
$$

$$
P_{x:\overline{n}}^1 =
$$

$$
P_{x:\overline{n}} =
$$

If P is not expressed as one of the symbols shown above, then P will be defined in the text of the question.

## Gross Premium

Gross premiums account for both benefits and expenses.

## Types of Expenses

1. Initial Expenses (Acquisition Expenses):
- Associated with issuing a policy.
- Typically incurred at the same time as the first premium payment.

2. Renewal Expenses (Maintenance Expenses):
- Incurred with each premium or annuity payment in subsequent years, covering agent commissions, premium or payment processing, etc.

3. Termination Expenses (Claim/Settlement Expenses):
- Arise at policy expiration, typically due to the policyholder's death or at the end of a policy term.

- These include costs for processing and settling claims.
- When considered, they are added as a minor extra cost on top of benefits paid.

## Gross Future Loss

$$
_0L^g =
$$

## Equivalence Principle

$$
E_{[0L^g]} =
$$

$\Rightarrow \mathrm{EPV}_0(\mathrm{f. gross premiums}) =$

## Variance

$$
\mathrm{Var}_{[0L^g]} =
$$

where

$e_i =$ initial expense in year 1

$e_r =$ renewal expense in year 2+

$b =$ benefit amount

$E =$ settlement or claim expense

$G =$ gross premium

$\mathrm{Var}[Z] =$ for WL Ins

$\mathrm{Var}[Z] =$ for Edw Ins

- For net future loss, set
- For fully continuous policies, replace
- This shortcut formula can only be used for

## Portfolio Percentile Premium

$$
S = L_1 + L_2 + \cdots + L_N
$$

$$
E[S] =
$$

$$
\mathrm{Var}[S] =
$$

Using the portfolio percentile premium principle, the premium is set such that

## Percentile of $0L$

The 100pth percentile of $0L$ is the value $\pi_p$ such that $\Pr[0L \leq \pi_p] = p$. To determine $\pi_p$:

1. Graph $0L$ on y-axis and $T_x$ on x-axis.
2. Identify the parts of the curve where $0L \leq \pi_p$. Determine the value of $T_x$ that corresponds to those parts.
3. Use the value of $T_x$ from Step 2 to calculate $\pi_p$.

---

<!-- page 30 -->

© 2026 Coaching Actuaries. All Rights Reserved
www.coachingactuaries.com
FAM Formula Sheet 15

# Policy Value Calculation for Long-Term Insurance Coverages

## Net Premium Policy Value

PV of the Net future Loss at time t

$$
\mathrm {t L} =
$$

## Prospective Method

$$
\mathrm {t V} = \mathrm {E} [ \mathrm {t L} ]
$$

=

For $tV$, if $t$ is the time of a premium or benefit, it is usual practice to regard:

- All death benefits and related expenses at time $t$
- All premium payments and premium-related expenses at time $t$
- Endowment payments at time $t$
- Annuity payments at time $t$

Note:

- The time-0 net premium policy value is

$$
\mathrm {0 V} =
$$

The time-n net premium policy value for an n-year term insurance is

$$
\mathrm {n V} =
$$

The time-n net premium policy value for an n-year endowment insurance right before the endowment benefit is paid is

$$
\mathrm {n V} =
$$

## Special Formulas

For a fully discrete whole life insurance policy of $b, the net premium policy value can also be calculated as:

$$
\mathrm {t V} =
$$

$$
\mathrm {t V} =
$$

Note:

1. Replace A and a with their continuous counterparts for fully continuous policies.
2. Add $\overline{\mathbf{n}}$ to A's and a's for endowment insurance.
3. These special formulas can only be used for fully discrete/continuous whole life and endowment insurance with ordinary level premium and benefits. For all others, use basic principles.

## Gross Premium Policy Value

### Prospective Method

$$
\mathrm {t V ^ {g}} =
$$

$\mathrm{0V^g} = 0$ if the following 2 requirements are satisfied:

1. The gross premium is determined using the equivalence principle.
2. The assumptions used for calculating the policy value are the same as those used in calculating the premium.

### Variance of Loss

$$
\operatorname {Var} [ t \mathrm {L} ^ {\mathrm {g}} ] =
$$

$$
\operatorname {Var} [ Z ] = \quad \text {for WL Ins}
$$

$$
\operatorname {Var} [ Z ] = \quad \text {for Edw Ins}
$$

- For net future loss, set
- For future loss at issue, set
- For fully continuous policies, replace

### Expense Policy Value

$$
\begin{array}{l} \text {Expense Premium (a.k.a.} \\ = \\ \mathrm {t V ^ {e}} = \\ \mathrm {t V ^ {e}} = \end{array}
$$

Expense policy value is usually

Renewal Expense &lt; Expense Loading &lt; Initial Expense

If expenses are level, $tV^e = $, and $tV^g = $.

## Recursive Formula

- Net premium policy value only considers benefits, not expenses:

$$
(t V + P) (1 + i) =
$$

or

$$
(t V + P) (1 + i) =
$$

- Expense policy value only considers expenses, not benefits:

$$
(t V ^ {e} + P ^ {e} - e) (1 + i) =
$$

- Gross premium policy value considers both benefits and expenses:

$$
(t V ^ {g} + G - e) (1 + i) =
$$

or

$$
(t V ^ {g} + G - e) (1 + i)
$$

For annuities:

- Let $B_t$ represent the annuity payment at time $t$.
- If there is an annuity benefit at time $t$, it is treated as a
- The net premium policy value is:

## Policy Values Between Premium Dates

$$
(0 \leq s \leq 1)
$$

![img-8.jpeg](img-8.jpeg)

### Exact (Precise) Method

$$
(t V + P) (1 + i) ^ {s} =
$$

$$
t + s V (1 + i) ^ {1 - s} =
$$

### Linear Approximation

$$
t + s V \approx
$$

---

<!-- page 31 -->

# Modified Reserve

A modified reserve is a reserve computed but adjusting the valuation premiums to allow implicitly for initial expenses.

For any modified reserve method:
$$\mathrm{EPV}_0(\text{modified prems}) =$$

Full Preliminary Term (FPT)

The FPT reserve is a special case of modified reserves. The policy is treated as if

For example, using this method, a fully discrete whole life insurance of $b$ issued to (x) would be treated as if

- 1st year modified net premium, $\alpha$:
Renewal modified net premium, $\beta$:

- FPT reserves
$$
\begin{array}{l}
{}_{0}^{V F P T} = \\
{}_{1}^{V F P T} = \\
{}_{1}^{V F P T} =
\end{array}
$$

© 2026 Coaching Actuaries. All Rights Reserved

www.coachingactuaries.com

FAM Formula Sheet 16