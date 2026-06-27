<!-- source: FAM_FS.pdf | mistral ocr | tables inlined -->

# FAM_FS

<!-- page 0 -->

ACTEX Learning

Exam FAM
Formula &amp; Review Sheet
(updated 07/31/2024)

a/s/m

# FAM-S

## A. REVIEW OF PROBABILITY

### A1. BASIC PROBABILITY

Cumulative Distribution Function: $F(x) = \operatorname{Pr}(X \leq x)$

Survival Function: $S(x) = 1 - F(x) = \operatorname{Pr}(X &gt; x)$

Probability Density Function: $f(x) = \frac{d}{dx} F(x) = -\frac{d}{dx} S(x)$

Hazard Rate Function: $\lambda(x) = \frac{f(x)}{S(x)} = -\frac{d}{dx} \log S(x) \rightarrow S(x) = e^{-\int_{-\infty}^{x} \lambda(t) dt}$

Cumulative Hazard Function: $\Lambda(x) = \int_{-\infty}^{x} \lambda(t) dt \rightarrow S(x) = e^{-\Lambda(x)}$

Transformation: $Y = g(X) \rightarrow f_{Y}(y) = f_{X}\left(g^{-1}(y)\right)\left|\frac{dg^{-1}(y)}{dy}\right|$

### A2. EXPECTATION &amp; VARIANCE

Expectation (Discrete $X$): $E[X] = \sum x \operatorname{Pr}(X = x) \rightarrow E[g(X)] = \sum g(x) \operatorname{Pr}(X = x)$

Expectation (Continuous $X$): $E[X] = \int_{-\infty}^{\infty} x f(x) dx \rightarrow E[g(X)] = \int_{-\infty}^{\infty} g(x) f(x) dx$

Variance: $Var(X) = E[X^2] - E[X]^2$

Standard Deviation: $SD(X) = \sqrt{Var(X)}$

Covariance: $Cov(X,Y) = E[XY] - E[X]E[Y]$

Correlation Coefficient: $Corr(X,Y) = \frac{Cov(X,Y)}{SD(X) \cdot SD(Y)}$

Linear Combination: $W = aX + bY \rightarrow E[W] = aE[X] + bE[Y]$

$\rightarrow$ $Var(W) = a^{2} Var(X) + b^{2} Var(Y)$

$+ 2ab \cdot Cov(X,Y)$

Sum of iid $X$: $S = X_1 + \cdots + X_n \rightarrow E[S] = nE[X]$

$\rightarrow$ $Var(S) = nVar(X)$

Need Help? Email support@actuarialuniversity.com

Copyright © ArchiMedia Advantage Inc. All Rights Reserved

---

<!-- page 1 -->

ACTEX Learning
a/s/m
Exam FAM
Page 2

# A3. CONDITIONAL PROBABILITY

Conditional Probability:  $\operatorname*{Pr}\left(X = x|Y = y\right) = \frac{\operatorname*{Pr}\left(X = x,Y = y\right)}{\operatorname*{Pr}\left(Y = y\right)} = \frac{\operatorname*{Pr}\left(X = x\right)\operatorname*{Pr}\left(Y = y|X = x\right)}{\operatorname*{Pr}\left(Y = y\right)}$

Conditional Density Function:  $f(x|y) = \frac{f(x,y)}{f(y)} = \frac{f(x)f(y|x)}{f(y)}$

Conditional expectation (Discrete):  $E[X|Y = y] = \sum x\operatorname*{Pr}\left(X = x|Y = y\right)$

Conditional expectation (Continuous):  $E[X|Y = y] = \int_{-\infty}^{\infty} x f(x|y) dx$

Law of Total Probability:  $\operatorname*{Pr}\left(X\leq x\right) = E\left[\operatorname*{Pr}\left(X\leq x|Y\right)\right]$

Law of Total Expectation:  $E[X] = E[E[X|Y]]$

Law of Total Variance:  $Var(X) = E[Var(X|Y)] + Var(E[X|Y])$

# B. SEVERITY, FREQUENCY &amp; AGGREGATE MODELS

# B1. SEVERITY DISTRIBUTIONS

[tbl-0.md](tbl-0.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 2 -->

ACTEX Learning
a/s/m
Exam FAM
Page 3

# B2. FREQUENCY DISTRIBUTIONS

[tbl-1.md](tbl-1.md)

Zero-truncated distributions.: $p_x^T = \frac{p_x}{1 - p_0}$

Zero-modified distributions.: $p_x^M = \left(1 - p_0^M\right)\left(\frac{p_x}{1 - p_0}\right)$

# B3. AGGREGATE MODELS

[tbl-2.md](tbl-2.md)

# B4. MEASURES OF RISKS

[tbl-3.md](tbl-3.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 3 -->

ACTEX Learning
a/s/m
Exam FAM
Page 4

# C. COVERAGE MODIFICATIONS

## C1. PAYMENT PER LOSS

[tbl-4.md](tbl-4.md)

Loss elimination ratio:
$$
\mathrm{LER} = 1 - \frac{E\left[Y^L\right]}{E[X]}
$$

## C2. PAYMENT PER PAYMENT

Payment per Payment
$$
Y^P = Y^L | X &gt; d
$$
→
$$
E[Y^P] = \frac{E\left[Y^L\right]}{\Pr(X &gt; d)}
$$

[tbl-5.md](tbl-5.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 4 -->

ACTEX Learning
a/s/m
Exam FAM
Page 5

# C3. REINSURANCE

[tbl-6.md](tbl-6.md)
[tbl-7.md](tbl-7.md)

# D. MAXIMUM LIKELIHOOD ESTIMATION

# D1. MLE WITH COMPLETE DATA

For distributions that belong to the exponential family:

1. Determine $L(\theta)$.
2. Apply natural logarithm, obtain $l(\theta) = \log L(\theta)$.
3. Take the first derivative with respect to the parameter, obtain $l'(\theta)$.
4. Set $l'(\theta) = 0$, obtain $\hat{\theta}$, which is the MLE.

[tbl-8.md](tbl-8.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 5 -->

ACTEX Learning
a/s/m
Exam FAM
Page 6

# D2. MLE WITH INCOMPLETE DATA

[tbl-9.md](tbl-9.md)

# E. CLASSICAL CREDIBILITY

## E1. FULL CREDIBILITY

[tbl-10.md](tbl-10.md)

## E2. POISSON FREQUENCY

[tbl-11.md](tbl-11.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 6 -->

ACTEX Learning
a/s/m
Exam FAM
Page 7

# E3. PARTIAL CREDIBILITY

Credibility factor:
$$
Z = \sqrt{\frac{\text{Number of exposures available}}{\text{Number of exposures needed for full credibility}}}
$$
or
$$
Z = \sqrt{\frac{\text{Number of claims available}}{\text{Number of claims needed for full credibility}}}
$$

Credibility premium:
$$
P = Z \times \text{Observation} + (1 - Z) \times \text{Manual Rate}
$$

# F. RATEMAKING &amp; LOSS RESERVING

# F1. RATEMAKING DATA

[tbl-12.md](tbl-12.md)

Basic formulas:
$$
\text{Frequency} = \frac{\text{Number of Claims}}{\text{Number of Exposures}}
$$
$$
\text{Severity} = \frac{\text{Losses}}{\text{Number of Claims}}
$$
$$
\text{Pure Premium/Loss Cost} = \frac{\text{Losses}}{\text{Number of Exposures}} = \text{Frequency} \times \text{Severity}
$$
$$
\text{Loss Ratio} = \frac{\text{Losses}}{\text{Premium}}
$$
$$
\text{Expense Ratio} = \frac{\text{Expenses}}{\text{Premium}}
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 7 -->

ACTEX Learning
a/s/m
Exam FAM
Page 8

# F2. AGGREGATION METHODS

[tbl-13.md](tbl-13.md)

# F3. LOSS RESERVING METHODS

[tbl-14.md](tbl-14.md)

# F4. PRICING FORMULA

General formula: Premium = Losses + Loss adjustment expenses + Fixed Expenses + Variable Expenses + Profit

Premium: $P = L + LAE + F + (V + Q)P$ → $P = \frac{L + LAE + F}{1 - V - Q}$

Permissible loss ratio: $R = 1 - V - Q$ → $P = \frac{L + LAE + F}{R}$

Adjustments to data: Premium at current rates = Earned premium × $\frac{\text{Current rate level}}{\text{Historical average rate level}}$

Ultimate losses = Reported losses × Development factor

Trended losses = Reported losses × Trend factor

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 8 -->

ACTEX Learning
a/s/m
Exam FAM
Page 9

# F5. RATEMAKING METHODS

[tbl-15.md](tbl-15.md)

# G. Option Pricing

# G1. PUT AND CALL OPTIONS

[tbl-16.md](tbl-16.md)

Put-call parity: $C(0) - P(0) = S(0) - Ke^{-rT}$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 9 -->

ACTEX Learning
a/s/m
Exam FAM
Page 10

# G2. BINOMIAL OPTION PRICING MODEL

Stock price at time $h$:
$$
S_u = S(0) \times u
$$
or
$$
S_d = S(0) \times d
$$

Option payoff at time $h$:
$$
V_u
$$
or
$$
V_d
$$

Replicating portfolio:
$$
\Delta = \frac{V_u - V_d}{S_u - S_d} \quad \&amp; \quad B = e^{-rh} \left( \frac{u V_u - d V_u}{u - d} \right)
$$

Option price:
$$
V(0) = \Delta S(0) + B
$$

Risk neutral probability:
$$
p^* = \frac{e^{rh} - d}{u - d}
$$

Option price:
$$
V(0) = e^{-rh} \left( p^* V_u + (1 - p^*) V_d \right)
$$

# G3. BLACK-SCHOLES-MERTON MODEL

Stock price at time $T$:
$$
S(T) = S(0) e^{\left(r - \frac{\sigma^2}{2}\right) T + \sigma \sqrt{T} Z} \quad \text{where } Z \sim N(0,1)
$$

Call price:
$$
C(0) = S(0) N(d_1) - K e^{-rT} N(d_2)
$$

Call delta:
$$
\Delta_C = N(d_1)
$$

Put price:
$$
P(0) = K e^{-rT} N(-d_2) - S N(-d_1)
$$

Put delta:
$$
\Delta_p = -N(-d_1)
$$

Where:
$$
d_1 = \frac{\log \frac{S(0)}{K} + \left(r + \frac{\sigma^2}{2}\right) T}{\sigma \sqrt{T}} \quad \&amp; \quad d_2 = d_1 - \sigma \sqrt{T}
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 10 -->

ACTEX Learning
a/s/m
Exam FAM
Page 11

# FAM-L

## A. REVIEW OF PROBABILITY

### A1. BASIC PROBABILITY

Cumulative Distribution Function: $F(x) = \operatorname{Pr}(X \leq x)$

Survival Function: $S(x) = 1 - F(x) = \operatorname{Pr}(X &gt; x)$

Probability Density Function: $f(x) = \frac{d}{dx} F(x) = -\frac{d}{dx} S(x)$

Hazard Rate Function: $\lambda(x) = \frac{f(x)}{S(x)} = -\frac{d}{dx} \log S(x) \rightarrow S(x) = e^{-\int_{-\infty}^{x} \lambda(t) dt}$

Cumulative Hazard Function: $\Lambda(x) = \int_{-\infty}^{x} \lambda(t) dt \rightarrow S(x) = e^{-\Lambda(x)}$

### A2. EXPECTATION &amp; VARIANCE

Expectation (Discrete $X$): $E[X] = \sum x \operatorname{Pr}(X = x) \rightarrow E[g(X)] = \sum g(x) \operatorname{Pr}(X = x)$

Expectation (Continuous $X$): $E[X] = \int_{-\infty}^{\infty} x f(x) dx \rightarrow E[g(X)] = \int_{-\infty}^{\infty} g(x) f(x) dx$

Variance: $Var(X) = E[X^2] - E[X]^2$

Standard Deviation: $SD(X) = \sqrt{Var(X)}$

Covariance: $Cov(X,Y) = E[XY] - E[X]E[Y]$

Correlation Coefficient: $Corr(X,Y) = \frac{Cov(X,Y)}{SD(X) \cdot SD(Y)}$

Linear Combination: $W = aX + bY$

$$
E[W] = aE[X] + bE[Y]
$$

$$
Var(W) = a^2 Var(X) + b^2 Var(Y) + 2ab Cov(X,Y)
$$

Sum of iid $X$: $S = X_1 + \cdots + X_n$

$$
E[S] = E[X_1 + \cdots + X_n] = nE[X]
$$

$$
Var(S) = Var(X_1 + \cdots + X_n) = nVar(X)
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 11 -->

ACTEX Learning
a/s/m
Exam FAM
Page 12

# A3. CONDITIONAL PROBABILITY

Conditional expectation (Discrete): $E[X \mid Y = y] = \sum x \Pr(X = x \mid Y = y)$

Conditional expectation (Continuous): $E[X \mid Y = y] = \int_{-\infty}^{\infty} x f(x \mid y) \, dx$

Law of total expectation: $E[X] = E[E[X|Y]]$

Law of Total Variance: $Var(X) = E[Var(X|Y)] + Var(E[X|Y])$

# A4. COMMON DISTRIBUTIONS

Uniform distribution: $f_{X}(x) = \frac{1}{b - a}$ for $a \leq x \leq b$ → $E[X] = \frac{a + b}{2}$ → $Var(X) = \frac{(b - a)^2}{12}$

Exponential distribution: $f_{X}(x) = \frac{1}{\theta} e^{-\frac{x}{\theta}}$ for $x &gt; 0$ → $E[X] = \theta$ → $Var(X) = \theta^2$

Normal approximation: $S \sim (\mu = E[S], \sigma^2 = Var(S))$ → $\Pr(S \leq k) \approx N\left(\frac{k - \mu}{\sigma}\right)$

# B. REVIEW OF FINANCIAL MATHEMATICS

# B1. INTEREST RATES

Annual effective interest rate: $i$

Rate of discount: $d = \frac{i}{1 + i} = iv = 1 - v$

Discounting rate: $v = \frac{1}{1 + i} = 1 - d$

Continuously compounded interest rate: $\delta = \log (1 + i)$

Nominal interest rate: $i^{(m)} = m\left((1 + i)^{\frac{1}{m}} - 1\right)$

Nominal rate of discount: $d^{(m)} = m\left(1 - (1 - d)^{\frac{1}{m}}\right)$

# B2. PRESENT VALUES

PV of n-year certain annuity-due: $\bar{a}_{\overline{n}\overline{i}} = \frac{1 - v^n}{d}$ (1 at the beginning of each year)

PV of n-year certain annuity-immediate: $a_{\overline{n}\overline{i}} = \frac{1 - v^n}{i}$ (1 at the end of each year)

PV of n-year continuous certain annuity: $\bar{a}_{\overline{n}\overline{i}} = \frac{1 - v^n}{\delta}$ (1 per year continuously)

PV of n-year 1/m-thly certain annuity-due: $\bar{a}_{\overline{n}\overline{i}}^{(m)} = \frac{1 - v^n}{d^{(m)}}$ (1/m at the beginning of each of the $nm$ periods)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 12 -->

ACTEX Learning
a/s/m
Exam FAM
Page 13

# C. SURVIVAL MODELS

## C1. SURVIVAL FUNCTION

Complete future lifetime:  $T_{x}$  → The pdf of  $T_{x}$  is  $f_{x}(t) = {}_{t}p_{x}\mu_{x + t}$ .
Curtate future lifetime:  $K_{x} = \lfloor T_{x}\rfloor$  → The pmf of  $K_{x}$  is  $\operatorname *{Pr}(K_x = k) = {}_kp_xq_{x + k}$ .
Survival function:  $S_{x}(t) = \operatorname *{Pr}(T_{x} &gt; t)$
Formulas:  $S_{x}(u + t) = S_{x}(u)S_{x + u}(t)$  →  $S_{x + u}(t) = \frac{S_x(u + t)}{S_x(u)}$
$S_0(x + t) = S_0(x)S_x(t)$  →  $S_{x}(t) = \frac{S_{0}(x + t)}{S_{0}(x)}$
Three conditions: (1)  $S_{x}(0) = 1$
(2)  $\lim_{t\to \infty}S_x(t) = 0$
(3)  $S_{x}(t)$  must be a non-increasing function of  $t$

## C2. ACTUARIAL NOTATION

Survival probability:  $t p_{x} = \operatorname{Pr}(T_{x} &gt; t)$
Mortality probability:  $t q_{x} = 1 - t p_{x} = \operatorname{Pr}(T_{x} \leq t)$
Formulas:  $t_{+u}p_x = t p_x u p_{x + t}$
$t_{+u}q_x = tq_x + t p_x u q_{x + t}$
$t|u q_x = t p_x u q_{x + t} = t p_x - t + u p_x = t + u q_x - t q_x$

## C3. LIFE TABLES

Number of lives:  $l_{x}$
Number of deaths:  $t d_{x} = l_{x} - l_{x + t}$
Formulas:  $t p_{x} = \frac{l_{x + t}}{l_{x}}$
$t q_{x} = \frac{t d_{x}}{l_{x}} = \frac{l_{x} - l_{x + t}}{l_{x}}$
$t|u q_{x} = \frac{u d_{x + t}}{l_{x}} = \frac{l_{x + t} - l_{x + t + u}}{l_{x}}$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 13 -->

ACTEX Learning
a/s/m
Exam FAM
Page 14

# C4. FORCE OF MORTALITY

Definition: $\mu_{x}(t) = \mu_{x + t} = \frac{f_{x}(t)}{S_{x}(t)} = -\frac{d}{dt}\log S_{x}(t)$

Condition: $\lim_{t\to \infty}\int_0^t\mu_sds = \infty$

Formulas: $t p_{x} = e^{-\int_{0}^{t}\mu_{x + s}ds} = e^{-\int_{x}^{x + t}\mu_{s}ds}$

$$
t q _ {x} = \int_ {0} ^ {t} s p _ {x} \mu_ {x + s} d s
$$

$$
t | _ {u} q _ {x} = \int_ {t} ^ {t + u} s p _ {x} \mu_ {x + s} d s
$$

# C5. EXPECTED FUTURE LIFETIME

Expectations: $E[T_x] = \ddot{e}_x = \int_0^\infty t t p_x \mu_{x + t} dt = \int_0^\infty t p_x dt$

$$
E \left[ K _ {x} \right] = e _ {x} = \sum_ {k = 1} ^ {\infty} k _ {k} p _ {x} q _ {x + k} = \sum_ {k = 1} ^ {\infty} k p _ {x}
$$

$$
E \left[ \min  \left(T _ {x}, n\right) \right] = \ddot {e} _ {x: \bar {n}} = \int_ {0} ^ {n} t t p _ {x} \mu_ {x + t} d t + n _ {n} p _ {x} = \int_ {0} ^ {n} t p _ {x} d t
$$

$$
E \left[ \min  \left(K _ {x}, n\right) \right] = e _ {x: \bar {n}} = \sum_ {k = 1} ^ {n - 1} k _ {k} p _ {x} q _ {x + k} + n _ {n} p _ {x} = \sum_ {k = 1} ^ {n} k p _ {x}
$$

Second moments: $E\left[T_x^2\right] = \int_0^\infty t^2 tp_x \mu_{x + t} dt = \int_0^\infty 2t t p_x dt$

$$
E \left[ K _ {x} ^ {2} \right] = \sum_ {k = 1} ^ {\infty} k ^ {2} k p _ {x} q _ {x + k} = \sum_ {k = 1} ^ {\infty} (2 k - 1) k p _ {x} = 2 \sum_ {k = 1} ^ {\infty} k k p _ {x} - e _ {x}
$$

$$
E \left[ \min  \left(T _ {x}, n\right) ^ {2} \right] = \int_ {0} ^ {n} t ^ {2} t p _ {x} \mu_ {x + t} d t + n ^ {2} n p _ {x} = \int_ {0} ^ {n} 2 t t p _ {x} d t
$$

$$
E \left[ \min  \left(K _ {x}, n\right) ^ {2} \right] = \sum_ {k = 1} ^ {n - 1} k ^ {2} k p _ {x} q _ {x + k} + n ^ {2} n p _ {x} = \sum_ {k = 1} ^ {n} (2 k - 1) k p _ {x}
$$

Variance: $Var(T_{x}) = E[T_{x}^{2}] - E[T_{x}]^{2}$

$$
V a r \left(K _ {x}\right) = E \left[ K _ {x} ^ {2} \right] - E \left[ K _ {x} \right] ^ {2}
$$

Recursive formulas: $\ddot{e}_x = \ddot{e}_{x:\overline{n}} + np_x \ddot{e}_{x+n}$

$$
e _ {x} = e _ {x: \bar {n}} + n p _ {x} e _ {x + n} \quad \rightarrow \quad e _ {x} = p _ {x} + p _ {x} e _ {x + 1}
$$

$$
\ddot {e} _ {x: \bar {n}} = \ddot {e} _ {x: \bar {m}} + m p _ {x} \ddot {e} _ {x + m: \bar {n} - \bar {m}} \text{ for } m &lt; n
$$

$$
e _ {x: \bar {n}} = e _ {x: \bar {m}} + m p _ {x} e _ {x + m: \bar {n} - \bar {m}} \text{ for } m &lt; n \quad \rightarrow \quad e _ {x: \bar {n}} = p _ {x} + p _ {x} e _ {x + 1: \bar {n} - 1}
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 14 -->

ACTEX Learning
a/s/m
Exam FAM
Page 15

# C6. MORTALITY LAWS

[tbl-17.md](tbl-17.md)

# C7. APPROXIMATIONS

[tbl-18.md](tbl-18.md)

These are for $0 \leq s, t \leq 1$ and $0 \leq s + t \leq 1$.

# C8. SELECT SURVIVAL MODEL

[tbl-19.md](tbl-19.md)

# D. INSURANCE

# D1. ACTUARIAL FUNCTIONS

[tbl-20.md](tbl-20.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 15 -->

ACTEX Learning
a/s/m
Exam FAM
Page 16

$$
A _ {\frac {1}{x}: \overline {{n}} ]} = \sum_ {k = 0} ^ {n - 1} v ^ {k + 1} _ {k} p _ {x} q _ {x + k} \quad {} ^ {2} A _ {\frac {1}{x}: \overline {{n}} ]} = \sum_ {k = 0} ^ {n - 1} \left(v ^ {k + 1}\right) ^ {2} _ {k} p _ {x} q _ {x + k}
$$

$$
A _ {x: \overline {{n}} ]} = \sum_ {k = 0} ^ {n - 1} v ^ {k + 1} _ {k} p _ {x} q _ {x + k} + v ^ {n} _ {n} p _ {x} \quad {} ^ {2} A _ {x: \overline {{n}} ]} = \sum_ {k = 0} ^ {n - 1} \left(v ^ {k + 1}\right) ^ {2} _ {k} p _ {x} q _ {x + k} + \left(v ^ {n}\right) ^ {2} _ {n} p _ {x}
$$

**Insurance (mthly):**

$$
A _ {\frac {1}{x}: \overline {{n}} ]} ^ {(m)} = \sum_ {k = 0} ^ {n m - 1} v ^ {k / m + 1 / m} _ {k / m p _ {x} 1 / m q _ {x} + k / m}
$$

**Relations:**

$$
\bar {A} _ {x} = \bar {A} _ {\frac {1}{x}: \overline {{n}} ]} + n E _ {x} \bar {A} _ {x + n} \quad A _ {x} = A _ {\frac {1}{x}: \overline {{n}} ]} + n E _ {x} A _ {x + n}
$$

$$
\bar {A} _ {x: \overline {{n}} ]} = \bar {A} _ {\frac {1}{x}: \overline {{n}} ]} + n E _ {x} \quad A _ {x: \overline {{n}} ]} = A _ {\frac {1}{x}: \overline {{n}} ]} + n E _ {x}
$$

$$
{ } _ { n | } \bar { A } _ { x } = { } _ { n } E _ { x } \bar { A } _ { x + n } \quad { } _ { n | } A _ { x } = { } _ { n } E _ { x } A _ { x + n }
$$

**Recursive formulas:**

$$
A _ {x} = v q _ {x} + v p _ {x} A _ {x + 1} \quad {} ^ {2} A _ {x} = v ^ {2} q _ {x} + v ^ {2} p _ {x} {} ^ {2} A _ {x + 1}
$$

$$
A _ {\frac {1}{x}: \overline {{n}} ]} = v q _ {x} + v p _ {x} A _ {\frac {1}{x + 1: n - 1} ]} \quad {} ^ {2} A _ {\frac {1}{x}: \overline {{n}} ]} = v ^ {2} q _ {x} + v ^ {2} p _ {x} {} ^ {2} A _ {\frac {1}{x + 1: n - 1} ]
$$

## D2. PRESENT VALUES

[tbl-21.md](tbl-21.md)

## D3. EXPECTED PRESENT VALUES

[tbl-22.md](tbl-22.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 16 -->

ACTEX Learning
a/s/m
Exam FAM
Page 17

[tbl-23.md](tbl-23.md)

## D4. VARIANCE OF PRESENT VALUES

[tbl-24.md](tbl-24.md)

## D5. APPROXIMATIONS

UDD between integral ages:
$$
\bar{A}_x = \frac{i}{\delta} A_x
$$
$$
\bar{A}_{\frac{1}{x}:\overline{n}|} = \frac{i}{\delta} A_{\frac{1}{x}:\overline{n}|}
$$
$$
\bar{A}_{x:\overline{n}|} \neq \frac{i}{\delta} A_{x:\overline{n}|}.
$$
$$
A_x^{(m)} = \frac{i}{i^{(m)}} A_x
$$
$$
^2\bar{A}_x = \frac{2i + i^2}{2\delta} ^2 A_x
$$

Claims acceleration approach:
$$
\bar{A}_x = (1 + i)^{0.5} A_x
$$
$$
\bar{A}_{\frac{1}{x}:\overline{n}|} = (1 + i)^{0.5} A_{\frac{1}{x}:\overline{n}|}
$$
$$
\bar{A}_{x:\overline{n}|} \neq (1 + i)^{0.5} A_{x:\overline{n}|}.
$$
$$
A_x^{(m)} = (1 + i)^{\frac{m-1}{2m}} A_x
$$
$$
^2\bar{A}_x = (1 + i)^2 A_x
$$

## E. ANNUITIES

### E1. ACTUARIAL FUNCTIONS

Annuity (Continuous):
$$
\bar{a}_x = \int_0^\infty \left( \frac{1 - v^t}{\delta} \right) tp_x \, \mu_{x+t} dt
$$
$$
\bar{a}_x = \int_0^\infty \left( \frac{1 - v^{2t}}{2\delta} \right) tp_x \, \mu_{x+t} dt
$$
$$
\bar{a}_{x:\overline{n}|} = \int_0^n \left( \frac{1 - v^t}{\delta} \right) tp_x \, \mu_{x+t} dt + \left( \frac{1 - v^n}{\delta} \right) np_x
$$
$$
\bar{a}_{x:\overline{n}|} = \int_0^n \left( \frac{1 - v^{2t}}{2\delta} \right) tp_x \, \mu_{x+t} dt + \left( \frac{1 - v^{2n}}{2\delta} \right) np_x
$$

Annuity (Discrete):
$$
\bar{a}_x = \sum_{k=0}^\infty \left( \frac{1 - v^{k+1}}{d} \right) kp_x \, q_{x+k}
$$
$$
\bar{a}_x = \sum_{k=0}^\infty \left( \frac{1 - v^{2k+2}}{2d - d^2} \right) kp_x \, q_{x+k}
$$
$$
\bar{a}_{x:\overline{n}|} = \sum_{k=0}^{n-1} \left( \frac{1 - v^{k+1}}{d} \right) kp_x \, q_{x+k} + \left( \frac{1 - v^n}{d} \right) np_x
$$
$$
\bar{a}_{x:\overline{n}|} = \sum_{k=0}^{n-1} \left( \frac{1 - v^{2k+2}}{2d - d^2} \right) kp_x \, q_{x+k} + \left( \frac{1 - v^{2n}}{2d - d^2} \right) np_x
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 17 -->

ACTEX Learning
a/s/m
Exam FAM
Page 18

Simpler formulas:
$$
\bar{a}_x = \int_0^\infty v^t t p_x dt
$$
$$
\bar{a}_{x:\overline{n}|} = \int_0^n v^t t p_x dt
$$
$$
\bar{a}_x = \sum_{k=0}^\infty v^k k p_x
$$
$$
\bar{a}_{x:\overline{n}|} = \sum_{k=0}^{n-1} v^k k p_x
$$
$$
\bar{a}_{x|m} = \sum_{k=0}^{nm-1} \frac{1}{m} v^{k/m} k/m p_x
$$

Relations:
$$
\bar{a}_x = \bar{a}_{x:\overline{n}|} + {}_nE_x \bar{a}_{x+n}
$$
$$
n|\bar{a}_x = {}_nE_x \bar{a}_{x+n}
$$
$$
\bar{a}_{x:\overline{n}|} = \bar{a}_{\overline{n}|} + {}_nE_x \bar{a}_{x+n}
$$

Recursive formulas:
$$
\bar{a}_x = 1 + v p_x \bar{a}_{x+1}
$$
$$
\bar{a}_{x:\overline{n}|} = 1 + v p_x \bar{a}_{x+1:\overline{n-1|}}
$$

Insurance to annuity:
$$
\bar{a}_x = \frac{1 - \bar{A}_x}{\delta}
$$
$$
\bar{a}_{x:\overline{n}|} = \frac{1 - \bar{A}_{x:\overline{n}|}}{\delta}
$$
$$
\bar{a}_x = \frac{1 - A_x}{d}
$$
$$
\bar{a}_{x:\overline{n}|} = \frac{1 - A_{x:\overline{n}|}}{d}
$$
$$
\bar{a}_{x|m} = \frac{1 - A_{x:\overline{n}|}}{d(m)}
$$

E2. PRESENT VALUES

[tbl-25.md](tbl-25.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 18 -->

ACTEX Learning
a/s/m
Exam FAM
Page 19

[tbl-26.md](tbl-26.md)

## E3. EXPECTED PRESENT VALUES

[tbl-27.md](tbl-27.md)

## E4. VARIANCE OF PRESENT VALUES

[tbl-28.md](tbl-28.md)

## E5. APPROXIMATIONS

UDD between integral ages: $\bar{a}_x = \frac{id}{\delta^2}\bar{a}_x - \frac{i - \delta}{\delta^2}$

$$
\bar{a}_x^{(m)} = \frac{id}{i^{(m)}d^{(m)}} \bar{a}_x - \frac{i - i^{(m)}}{i^{(m)}d^{(m)}}
$$

$$
\bar{a}_{x:\overline{n}]}^{(m)} = \frac{id}{i^{(m)}d^{(m)}} \bar{a}_{x:\overline{n}]} - \frac{i - i^{(m)}}{i^{(m)}d^{(m)}} (1 - {}_nE_x)
$$

Woolhouse formula, 2 terms: $\bar{a}_x \approx \bar{a}_x - \frac{1}{2}$

$$
\bar{a}_x^{(m)} \approx \bar{a}_x - \frac{m - 1}{2m}
$$

$$
\bar{a}_{x:\overline{n}]}^{(m)} \approx \bar{a}_{x:\overline{n}]} - \frac{m - 1}{2m} (1 - {}_nE_x)
$$

Woolhouse formula, 3 terms: $\bar{a}_x \approx \bar{a}_x - \frac{1}{2} - \frac{1}{12} (\mu_x + \delta)$

$$
\bar{a}_x^{(m)} \approx \bar{a}_x - \frac{m - 1}{2m} - \frac{m^2 - 1}{12m^2} (\mu_x + \delta) \quad \text{where } \mu_x \approx -\frac{1}{2} (\log p_{x-1} + \log p_x) \text{ if not given.}
$$

$$
\bar{a}_{x:\overline{n}]}^{(m)} \approx \bar{a}_{x:\overline{n}]} - \frac{m - 1}{2m} (1 - {}_nE_x) - \frac{m^2 - 1}{12m^2} (\mu_x + \delta - {}_nE_x (\mu_{x+n} + \delta))
$$

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 19 -->

ACTEX Learning
a/s/m
Exam FAM
Page 20

# F. PREMIUMS

## F1. ACTUARIAL FUNCTIONS

Premium (Discrete):
$$
P_x = \frac{A_x}{\bar{a}_x}
$$
$$
P_{\bar{x}:\bar{m}} = \frac{A_{\bar{1}:\bar{m}}}{\bar{a}_{x:\bar{m}}}
$$
$$
P_{x:\bar{m}} = \frac{A_{x:\bar{m}}}{\bar{a}_{x:\bar{m}}}
$$

Premium (Continuous):
$$
\bar{P}(\bar{A}_x) = \frac{\bar{A}_x}{\bar{a}_x}
$$
$$
\bar{P}\left(\bar{A}_{\bar{1}:\bar{m}}\right) = \frac{\bar{A}_{\bar{1}:\bar{m}}}{\bar{a}_{x:\bar{m}}}
$$
$$
\bar{P}(\bar{A}_{x:\bar{m}}) = \frac{\bar{A}_{x:\bar{m}}}{\bar{a}_{x:\bar{m}}}
$$

## F2. EQUIVALENCE PRINCIPLE

Loss-at-issue:
$$
_0L^n = PV(\text{Benefits}) - PV(\text{Premiums})
$$
$$
_0L^g = PV(\text{Benefits}) + PV(\text{Expenses}) - PV(\text{Premiums})
$$

Equivalence principle:
$$
E[_0L] = EPV(\text{Benefits}) - EPV(\text{Premiums}) = 0
$$
$$
E[_0L^g] = EPV(\text{Benefits}) + EPV(\text{Expenses}) - EPV(\text{Premiums}) = 0
$$

## F3. EXPECTATION AND VARIANCE

[tbl-29.md](tbl-29.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 20 -->

ACTEX Learning
a/s/m
Exam FAM
Page 21

# F4. PORTFOLIO PERCENTILE PRINCIPLE

Aggregate losses:
$$
S = L_1^g + L_2^g + \cdots + L_n^g \dot{\sim} N(\mu, \sigma^2)
$$

Mean:
$$
\mu = E[S] = nE[0L^g]
$$

Variance:
$$
\sigma^2 = \operatorname{Var}(S) = n\operatorname{Var}(0L^g)
$$

Find premium such that:
$$
\Pr(S &lt; 0) \approx N\left(\frac{0 - nE[0L^g]}{\sqrt{n}\operatorname{Var}(0L^g)}\right) = \alpha \quad \rightarrow \quad \frac{0 - nE[0L^g]}{\sqrt{n}\operatorname{Var}(0L^g)} = z_\alpha
$$

# G. RESERVES

# G1. PROSPECTIVE FORMULA

Net premium reserve:
$$
{}_tV^n = E[tL \mid T_x \geq t] = EPV_t \text{ (Benefits)} - EPV_t \text{ (Net Premiums)}
$$

Gross premium reserve:
$$
{}_tV^g = E[tL^g \mid T_x \geq t] = EPV_t \text{ (Benefits)} + EPV_t \text{ (Expenses)} \\
- EPV_t \text{ (Gross Premiums)}
$$

Expense reserve:
$$
{}_tV^e = {}_tV^g - {}_tV^n = EPV_t \text{ (Expenses)} - EPV_t \text{ (Expense Loadings)}
$$

# G2. EXPECTATION AND VARIANCE

[tbl-30.md](tbl-30.md)

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com

---

<!-- page 21 -->

ACTEX Learning
a/s/m
Exam FAM
Page 22

# G3. RECURSIVE FORMULA

Net premium reserve:  $(kV + P)(1 + i) = bq_{x + k} + k + 1Vp_{x + k}$

Gross premium Reserve:  $(kV^{g} + G - e)(1 + i) = (b + E)q_{x + k} + k + 1V^{g}p_{x + k}$

For reserves between premium dates:  $(kV + P)(1 + i_k)^s = bv^{1 - s}sq_{x + k} + k + sVsp_{x + k}$  where  $0 &lt; s &lt; 1$ .

$k + sV(1 + i_k)^{1 - s} = b_{1 - s}q_{x + k + s} + k + 1V_{1 - spx + k + s}$  where  $0 &lt; s &lt; 1$

For a special policy that pays  $FA + _kV$  upon death:

Rearrange:  $kV = (k - 1V + P)(1 + i) - FAq_{x + k - 1}$

Obtain the formula:  $kV = P\tilde{a}_{\widehat{\mathbf{K}}}(1 + i)^k -FA\sum_{j = 1}^{k}q_{x + j - 1}(1 + i)^{k - j}$

# G4. FPT RESERVES

First year premium:  $E\left[0L^{FPT}\right] = vq_x - \alpha = 0$  $\rightarrow$ $\alpha = vq_x$

Renewal year premium:  $1V^{FPT} = A_{x + 1} - \beta \ddot{a}_{x + 1} = 0$  $\rightarrow$ $\beta = \frac{A_{x + 1}}{\ddot{a}_{x + 1}}$  whole life

$1V^{FPT} = A_{x + 1:n - 1} - \beta \ddot{a}_{x + 1:n - 1} = 0$  $\rightarrow$ $\beta = \frac{A_{x + 1:n - 1}}{\ddot{a}_{x + 1:n - 1}}$  n-year term

$1V^{FPT} = A_{x + 1:n - 1} - \beta \ddot{a}_{x + 1:n - 1} = 0$  $\rightarrow$ $\beta = \frac{A_{x + 1:n - 1}}{\ddot{a}_{x + 1:n - 1}}$  n-year endowment

www.ACTEXLearning.com
www.actuarialbookstore.com
www.studymanuals.com