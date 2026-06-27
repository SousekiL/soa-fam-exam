<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 19 Risk Measures -->



<!-- page 328 -->

# Section 19

## Risk Measures

The material in this section relates to Section 3.5 of the “Loss Models” book.

The suggested time frame for this section is 1 hour.

A “risk measure” is a variation on a premium calculation for a loss. In the notation of the text, the risk measure for loss random variable $L$ is $\rho(L)$. As the name suggests, a risk measure is a way of assessing the risk of a potential loss random variable. The risk measure for loss $L$ could be $\rho(L) = E[L]$ or $\rho(L) = (1 + \alpha)E[L]$ (expected value principle), which involves the average size of the loss. Another measure of risk could involve the variability of $L$, which is usually related to the variance of $L$; for instance $\rho(L) = E[L] + \sqrt{Var[L]}$ (standard deviation principle). Other risk measures look at “worst-case” scenarios. The Value-at-Risk (VaR) and Tail-Value-at-Risk (TVaR, also called Conditional Tail Expectation CTE) measures are of this type.

### 19.1 Value at Risk

For a continuous loss random variable $L$, if $0 \leq \alpha \leq 1$, the Value-at-Risk at the $100\alpha\%$ level is denoted $VaR_{\alpha}(L)$, or more simply $VaR_{\alpha}$. $VaR_{\alpha}$, also denoted $\pi_{\alpha}$ (or $Q_{\alpha}$) is defined to be the $100\alpha\%$ percentile (or quantile) of the distribution of $L$;

$$
P[L \leq VaR_{\alpha}] = F_L(VaR_{\alpha}) = F_L(\pi_{\alpha}) = \alpha \tag{19.1}
$$

For a continuous random variable, the value of $\pi_{\alpha}$ would usually be unique.

Example 19.1. Find $\pi_{.95}$ for each of the following loss random variables $L$:

(i) exponential with mean $\theta$

(ii) Pareto with parameters $\alpha = 2$ and $\theta = 100$

**Solution.**

(i) $F_L(t) = 1 - e^{-t/\theta} = 0.95 \rightarrow t = -\theta \ln(0.05) = 2.9957\theta = \pi_{0.95}$

(ii) $F_L(t) = 1 - \left(\frac{\theta}{t + \theta}\right)^{\alpha} = 1 - \left(\frac{100}{t + 100}\right)^2 = 0.95 \rightarrow t = \frac{100}{\sqrt{0.05}} - 100 = 347.21 = \pi_{0.95}$

☐

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 329 -->

314
Section 19 Risk Measures

## 19.2 Tail-Value-at-Risk

The Value at Risk measure gives percentiles of the loss distribution, but does not indicate how large the losses could be above a particular percentile. The Tail-Value-at-Risk measure does consider losses above a percentile.

For a continuous loss random variable $L$, if $0 \leq \alpha \leq 1$, the Tail-Value-at-Risk $(TVaR)$ at confidence level $\alpha$ is

$$
TVaR_{\alpha} = E[L|L > \pi_{\alpha}], \tag{19.2}
$$

where $\pi_{\alpha}$ is the $100\alpha\%$ Value at Risk.

The ASTAM exam covers the topics of insurance policy limits and deductibles and the related notions of Expected Cost per Loss $(ECL)$ and Expected Cost per Payment $(ECP)$. $TVaR$ is related to the cost per payment formulations found in the ASTAM exam. The following is a review of a few of the definitions and relationships developed there and a look at the connection to $TVaR$.

- For a loss random variable $L$ with policy limit $u$, when a loss occurs the insurer pays the loss up to a maximum amount of $u$. The amount paid by the insurer can be represented as

$$
min(L, u) = \begin{cases} L &amp; \text{if } L \leq u \\ u &amp; \text{if } L > u \end{cases},
$$

which is also denoted $L \wedge u$.

- In the case that $L$ is continuous, the expected amount paid by the insurer when a loss occurs is

$$
E[min(L, u)] = E[L \wedge u] = \int_{0}^{u} t \times f_{L}(t) \, dt + u \times [1 - F_{L}(u)].
$$

- If an ordinary deductible of $d$ is applied to loss random variable $L$, then when a loss occurs the insurer pays 0 if the loss is $\leq d$ and the insurer pays $L - d$ if $L > d$. The insurer pays

$$
max(0, L - d) = \begin{cases} 0 &amp; \text{if } L \leq d \\ L - d &amp; \text{if } L > d \end{cases}.
$$

- The expected cost per loss is

$$
ECL_{d} = E[max(0, L - d)] = \int_{d}^{\infty} (t - d) \times f_{L}(t) \, dt = \int_{d}^{\infty} [1 - F_{L}(t)] \, dt.
$$

It should not be difficult for the reader to verify that

$$
max(0, L - d) = L - min(L, d) = L - L \wedge d.
$$

It follows that $ECL_{d} = E[max(0, L - d)] = E[L] - E[L \wedge d]$.

When an ordinary deductible of $d$ is applied to a loss, only losses above $d$ result in a payment.

- The Expected Cost Per Payment is the conditional expectation of the amount paid by the insurer given that a payment is made, i.e., given that the loss is above $d$. This is

$$
ECP_{d} = E[L - d|L > d] = \frac{ECL_{d}}{P[L > d]} = \frac{ECL_{d}}{1 - F_{L}(d)} = \frac{E[L] - E[L \wedge d]}{1 - F_{L}(d)}.
$$

- A franchise deductible of $d$ is similar to an ordinary deductible with the exception that the insurer pays the full loss amount $L$ if the loss is above $d$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 330 -->

19.2 Tail-Value-at-Risk
315

The amount paid by the insurer is
$$
\begin{cases}
0 &amp; \text{if } L \leq d \\
L &amp; \text{if } L > d
\end{cases}
$$

For a franchise deductible $d$, the expected cost per loss is $ECL_d^F = \int_d^\infty t \times f_L(t) \, dt$.

Writing this integral in the form

$$
\int_d^\infty t \times f_L(t) \, dt = \int_d^\infty (t - d) \times f_L(t) \, dt + d \times [1 - F_L(d)],
$$

we see that

$$
ECL_d^F = ECL_d + d \times [1 - F_L(d)].
$$

It follows that for a franchise deductible of $d$ the expected cost per payment is

$$
\begin{aligned}
ECP_d^F &amp;= E[L|L > d] = \frac{ECL_d^F}{1 - F_L(d)} = \frac{ECL_d + d \times [1 - F_L(d)]}{1 - F_L(d)} \\
&amp;= \frac{E[L] - E[L \wedge d] + d \times [1 - F_L(d)]}{1 - F_L(d)},
\end{aligned}
$$

which is also equal to $ECP_d + d$.

The reason for going through all of this is that in the FAM tables, for many of the distributions the formulations of $E[L]$ and $E[L \wedge d]$ are given. Table lookup for those distributions can simplify the determination of some of these factors.

It can now be seen that $TVaR_\alpha = E[L|L > \pi_\alpha] = ECP_{\pi_\alpha}^F$ is the expected cost per payment for a franchise deductible of $\pi_\alpha$ which becomes

$$
TVaR_\alpha = ECP_{\pi_\alpha} + \pi_\alpha = \frac{E[L] - E[L \wedge \pi_\alpha]}{1 - F_L(\pi_\alpha)} + \pi_\alpha = \frac{E[L] - E[L \wedge \pi_\alpha]}{1 - \alpha} + \pi_\alpha
$$

since $F_L(\pi_\alpha) = \alpha$ (this is the definition of $\pi_\alpha$).

For a continuous random variable, the $TVaR_\alpha$ for loss random variable $L$ is equal to the $VaR_\alpha$ (which is $\pi_\alpha$) plus the expected cost per payment with an ordinary deductible of $\pi_\alpha$.

Example 19.2. Find $TVaR_{.95}$ for each of the following loss random variables $L$:

(i) exponential with mean $\theta$

(ii) Pareto with parameters $\alpha = 2$ and $\theta = 100$

**Solution.**

(i) From Example 19.1(i) we have $\pi_{0.95} = -\theta \ln(0.05)$.

For the exponential distribution with mean $\theta$, we have $E[L \wedge u] = \theta (1 - e^{-u / \theta})$.

Since $1 - e^{-\pi_{.95} / \theta} = .95$, it follows that

$$
TVaR_{.95} = \frac{E[L] - E[L \wedge \pi_{.95}]}{1 - .95} + \pi_{.95} = \frac{\theta - \theta(1 - e^{-\pi_{.95} / \theta})}{1 - .95} + \pi_{.95} = \theta + \pi_{.95}
$$

Note that from the lack of memory property of the exponential distribution (with mean $\theta$), we have

$$
E[L - c|L > c] = E[(L - c)_+] = \frac{E[(L - c)_+]}{1 - F_L(c)} = \frac{E[L] - E[L \wedge c]}{1 - F_L(c)} = \theta.
$$

(ii) From Example 19.1(ii), we have $\pi_{.95} = 347.21$.

Then $TVaR_{.95} = E[L - \pi_{.95}|L > \pi_{.95}] + \pi_{.95} = \frac{100 + \pi_{.95}}{2 - 1} + \pi_{.95} = 794.42$.

(we have used the following property of the Pareto distribution: $E[X - d|X > d] = \frac{\theta + d}{\alpha - 1}$ ($\alpha$ is the Pareto parameter here).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 331 -->

316
Section 19 Risk Measures

## TVaR for Some Particular Distributions

Representations for expected cost per payment with ordinary deductible $d$ for the uniform, Pareto and exponential distributions are as follows. These are easily derived from the formulations in the FAM Table.

- Uniform $(0,\theta)$: $E[X - d|X > d] = \frac{\theta - d}{2}$
- Pareto $\alpha, \theta$: $E[X - d|X > d] = \frac{\theta + d}{\alpha - 1}$ ($\alpha$ is the Pareto parameter here)
- Exponential $\theta$: $E[X - d|X > d] = \theta$

For these and some other loss distributions we can get convenient representations of the $TVaR$.

## Uniform $(0,\theta)$:

- For $0 \leq \alpha \leq 1$, $d = \pi_{\alpha} = \alpha \theta$
- $TVaR_{\alpha} = E[L - \pi_{\alpha}|L > \pi_{\alpha}] + \pi_{\alpha} = \frac{\theta - \pi_{\alpha}}{2} + \pi_{\alpha} = \frac{\theta + \pi_{\alpha}}{2} = \frac{\theta + \alpha\theta}{2} = \frac{(1 + \alpha)\theta}{2}$

## Pareto $\gamma, \theta$ (using $\gamma$ instead of $\alpha$ in the FAM Exam table parametrization):

- For $0 \leq \alpha \leq 1$, $d = \pi_{\alpha}$ satisfies the equation $\alpha = 1 - \left(\frac{\theta}{\pi_{\alpha} + \theta}\right)^{\gamma}$, so $1 - \alpha = \left(\frac{\theta}{\pi_{\alpha} + \theta}\right)^{\gamma}$.
- $TVaR_{\alpha} = \frac{\theta + \pi_{\alpha}}{\gamma - 1} + \pi_{\alpha} = \frac{\theta + \gamma\pi_{\alpha}}{\gamma - 1}$.

## Exponential $\theta$:

- For $0 \leq \alpha \leq 1$, $d = \pi_{\alpha}$ satisfies the equation $\alpha = 1 - e^{-\pi_{\alpha} / \theta}$.
- $TVaR_{\alpha} = \theta + \pi_{\alpha} = \theta[1 - \ln(1 - \alpha)]$.

## Lognormal $\mu, \sigma$:

- $\pi_{\alpha}$ is the solution of the equation $\alpha = \Phi\left(\frac{\ln\pi_{\alpha} - \mu}{\sigma}\right)$.

From the FAM Exam Table, $E[X \wedge d] = e^{\mu + \frac{1}{2}\sigma^2} \times \Phi\left(\frac{\ln d - \mu - \sigma^2}{\sigma}\right) + d\left[1 - \Phi\left(\frac{\ln d - \mu}{\sigma}\right)\right]$.
If $d = \pi_{\alpha}$, this becomes $E[X \wedge \pi_{\alpha}] = e^{\mu + \frac{1}{2}\sigma^2} \times \Phi\left(\frac{\ln\pi_{\alpha} - \mu - \sigma^2}{\sigma}\right) + \pi_{\alpha}\left[1 - \Phi\left(\frac{\ln\pi_{\alpha} - \mu}{\sigma}\right)\right]$.
From the definition of $\pi_{\alpha}$ it follows that $\Phi\left(\frac{\ln\pi_{\alpha} - \mu}{\sigma}\right) = \alpha$, so
$$
E[X \wedge \pi_{\alpha}] = e^{\mu + \frac{1}{2}\sigma^2} \times \Phi\left(\frac{\ln\pi_{\alpha} - \mu - \sigma^2}{\sigma}\right) + \pi_{\alpha}[1 - \alpha].
$$
Then, $E[(L - \pi_{\alpha})_{+}] = E[L] - E[L \wedge \pi_{\alpha}] = e^{\mu + \frac{1}{2}\sigma^2} - e^{\mu + \frac{1}{2}\sigma^2} \times \Phi\left(\frac{\ln\pi_{\alpha} - \mu - \sigma^2}{\sigma}\right) - \pi_{\alpha}[1 - \alpha]$
$$
= e^{\mu + \frac{1}{2}\sigma^2} \times \left[1 - \Phi\left(\frac{\ln\pi_{\alpha} - \mu - \sigma^2}{\sigma}\right)\right] - \pi_{\alpha}[1 - \alpha],
$$
and $TVaR_{\alpha} = \frac{E[L] - E[L \wedge \pi_{\alpha}]}{1 - \alpha} + \pi_{\alpha} = \frac{e^{\mu + \frac{1}{2}\sigma^2}}{1 - \alpha} \times \left[1 - \Phi\left(\frac{\ln\pi_{\alpha} - \mu - \sigma^2}{\sigma}\right)\right]$.
$$
$$

## Normal $\mu, \sigma^2$:

- $\pi_{\alpha}$ is the solution of the equation $\alpha = \Phi\left(\frac{\pi_{\alpha} - \mu}{\sigma}\right)$. $TVaR_{\alpha} = \mu + \frac{\sigma}{1 - \alpha} \times \phi\left(\frac{\pi_{\alpha} - \mu}{\sigma}\right)$, where $\phi(t) = \frac{1}{\sqrt{2\pi}} \times e^{-t^2/2}$ (the pdf of the standard normal distribution). The derivation of the $TVaR$ for the normal distribution is in the "Loss Models" textbook.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 332 -->

19.2 Tail-Value-at-Risk
317

Example 19.3. Find $TVaR_{.9}$ for each of the following loss distributions.

(a) Uniform distribution on $(0,1000)$
(b) Pareto distribution with $\theta = 1000$ and $\gamma = 2$
(c) Exponential distribution with mean 1000
(d) Lognormal distribution with $\mu = 5$ and $\sigma = 2$
(e) Normal distribution with mean 1000 and standard deviation 1000

Solution.

(a) $TVaR_{.9} = \frac{(1 + \alpha)\theta}{2} = \frac{(1.9)(1000)}{2} = 950$
(b) We find $\pi_{.9}$ from $.9 = 1 - \left(\frac{1000}{\pi_{.9} + 1000}\right)^2 \rightarrow \pi_{.9} = 2162.3$
Then $TVaR_{.9} = \frac{\theta + \pi_{.9}}{\gamma - 1} + \pi_{.9} = \frac{1000 + 2162.3}{2 - 1} + 2162.3 = 5324.6$
(c) $TVaR_{.9} = \theta + \pi_{.9} = 1000[1 - \ln(1 - .9)] = 3302.6.$
(d) $\pi_{.9}$ is the solution of the equation $.9 = \Phi\left(\frac{\ln\pi_{.9} - 5}{2}\right) \rightarrow \frac{\ln\pi_{.9} - 5}{2} = 1.282$
$\rightarrow \ln\pi_{.9} = 7.564.$
$$
\begin{array}{l}
TVaR_{.9} = \frac{e^{\mu + \frac{1}{2}\sigma^2}}{1 - \alpha} \times \left[1 - \Phi\left(\frac{\ln\pi_{\alpha} - \mu - \sigma^2}{\sigma}\right)\right] = \frac{e^{5 + \frac{1}{2}\sigma^2}}{1 - .9} \times \left[1 - \Phi\left(\frac{7.564 - 5 - 4}{2}\right)\right] \\
= (10,966)[1 - \Phi(-.718)] = 8373
\end{array}
$$
(e) $\pi_{.9}$ is the solution of the equation $.9 = \Phi\left(\frac{\pi_{.9} - 1000}{100}\right) \rightarrow \frac{\pi_{.9} - 1000}{100} = 1.282$
$$
TVaR_{.9} = 1000 + \frac{1000}{1 - .9} \times \phi(1.282) = 1000 + 10,000 \times \frac{1}{\sqrt{2\pi}} \times e^{-(1.282)^2/2} = 2753.4 \quad \square$

Coherence of Risk Measures

The risk measure $\rho$ is said to be a coherent risk measure if it satisfies the following properties for any two loss random variables $L_{1}$ and $L_{2}$:

1. Monotonicity: if $L_{1} \leq L_{2}$ for all possible outcomes, then $\rho(L_{1}) \leq \rho(L_{2})$,
i.e., if for any event loss $L_{1}$ is always $\leq$ loss $L_{2}$, then $L_{2}$ has "higher" risk.
2. Sub-additivity: $\rho(L_1 + L_2) \leq \rho(L_1) + \rho(L_2)$,
i.e., the measure risk resulting from the combination of two losses cannot be larger than the sum of the separate measures of risk of the two losses.
3. Positive homogeneity: if $\alpha \geq 0$ is a constant then $\rho(\alpha \times L) = \alpha \times \rho(L)$,
i.e., a risk is proportional to its size.
4. Translation invariance: if $\beta \geq 0$ is a constant then $\rho(L + \beta) = \rho(L) + \beta$,
i.e., adding a constant amount to the existing loss random variable increases the measure of risk by the constant amount.

The Value at Risk (VaR) measure does not satisfy subadditivity and, therefore, is not coherent. Tail Value at Risk (TVaR) is a coherent risk measure.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 333 -->

318
Section 19 Risk Measures

# Section 19 Problem Set

## Risk Measures

1. Find $VaR_{.99}$ and $TVaR_{.99}$ for each of the following loss distributions.

(a) Exponential distribution with a mean of 10,000
(b) Pareto distribution with mean 10,000 and standard deviation of 12,247.
(c) Lognormal with mean 10,000 and standard deviation 5000.
(d) Normal with mean 10,000 and standard deviation 5000.

2. The distribution of $X$ is a mixture of two continuous random variables.

The mixing weight is $a$ for random variable $X_1$ and the mixing weight is $1 - a$ for random variable $X_2$, where $0 < a < 1$.

$VaR_{\alpha}$ is the 100th percentile of the mixed distribution $X$.

(a) $ECP_{X_1,d}^F$ and $ECP_{X_2,d}^F$ denote the expected cost per payment for random variables $X_1$ and $X_2$ with franchise deductible $d$, respectively.

Show that $TVaR_{\alpha}$ for the mixture distribution is the weighted average of $ECP_{X_1,VaR_{\alpha}}^F$ and $ECP_{X_2,VaR_{\alpha}}^F$ using the mixing weights $a$ and $1 - a$.

(b) Show that the following statement regarding the mixed random variable $X$ false. Use $X_1$ and $X_2$ as exponential random variables with means 1 and 2 and with mixing weights .5 and .5 to construct an example to show the statement is false. The statement is:

"The $VaR_{\alpha}$ of $X$ is the weighted average of the $VaR_{\alpha}$ of $X_1$ and the $VaR_{\alpha}$ of $X_2$ using the mixing weights $a$ and $1 - a$."

3. $TVaR_{.95}$ is calculated for each of the following distributions:

(i) Uniform distribution on $[0, \theta_1]$.
(ii) Exponential with mean $\theta_2$.
(iii) Normal with mean $\theta_3$ and variance $\sigma^2$.

Suppose that the parameter $\theta$ is doubled for each distribution (no change for $\sigma^2$ in the normal distribution). Determine for how many of the three distributions $TVaR_{.95}$ is exactly doubled.

(A) 0
(B) 1
(C) 2
(D) 3
(E) None of A,B,C or D is correct

4. The loss random variable $X$ has a Pareto distribution with $\alpha = 3.8$. You are also given $TVaR_{.95} = 23,825$. Determine $TVaR_{.99}$ for $X$.

(A) Less than 30,000
(B) At least 30,000, but less than 35,000
(C) At least 35,000, but less than 40,000
(D) At least 40,000, but less than 45,000
(E) At least 45,000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 334 -->

Section 19 Problem Set Solutions
319

# Section 19 Problem Set Solutions

1. (a) $.99 = 1 - e^{-VaR_{.99}/10,000} \rightarrow VaR_{.99} = 46,052$.

$$
TVaR_{.99} = \theta + VaR_{.99} = 10,000 + 46,052 = 56,052.
$$

(b) $E[L] = \frac{\theta}{\gamma - 1} = 10,000$,

$$
E[L^2] = \frac{2\theta^2}{(\gamma - 1)(\gamma - 2)} = Var[L] + (E[L])^2 = 10,000^2 + (12,247)^2 = 250 \times 10^6.
$$

$$
\frac{2\theta^2}{(\gamma - 1)(\gamma - 2)} / \left(\frac{\theta}{\gamma - 1}\right)^2 = \frac{2(\gamma - 1)}{\gamma - 2} = 2.5 \rightarrow \gamma = 6 \text{ and } \theta = 50,000.
$$

$$
.99 = 1 - \left(\frac{50,000}{\mathrm{VaR}_{.99} + 50,000}\right)^6 \rightarrow \mathrm{VaR}_{.99} = 57,721.7.
$$

$$
TVaR_{.99} = \frac{\theta + \mathrm{VaR}_{\alpha}}{\gamma - 1} + VaR_{\alpha} = \frac{50,000 + 57,721.7}{6 - 1} + 57,721.7 = 79,266.
$$

(c) $E[L] = e^{\mu + \frac{1}{2}\sigma^2} = 10,000$, $E[L^2] = e^{2\mu + 2\sigma^2} = 10,000^2 + 5000^2 = 125 \times 10^6$.

$$
\mu + \frac{1}{2}\sigma^2 = \ln 10,000 = 9.2103, \quad 2\mu + 2\sigma^2 = \ln (125 \times 10^6) = 18.6438.
$$

$$
\mu = 9.099, \sigma^2 = .223, \sigma = .472.
$$

$$
.99 = \Phi \left(\frac{\ln Var_{.99} - \mu}{\sigma}\right) = \Phi \left(\frac{\ln Var_{.99} - 9.099}{\sqrt{.223}}\right) \rightarrow \frac{\ln Var_{.99} - 9.099}{\sqrt{.223}} = 2.326
$$

$$
\rightarrow \ln Var_{.99} = 10.1974 \rightarrow Var_{.99} = 26,833.
$$

$$
\begin{aligned}
TVar_{.99} &amp;= \frac{e^{\mu + \frac{1}{2}\sigma^2}}{1 - \alpha} \times \left[1 - \Phi \left(\frac{\ln Var_{\alpha} - \mu - \sigma^2}{\sigma}\right)\right] \\
&amp;= \frac{10,000}{1 - .99} \times \left[1 - \Phi \left(\frac{\ln Var_{.99} - \mu}{\sigma} - \sigma\right)\right] \\
&amp;= \frac{10,000}{1 - .99} \times \left[1 - \Phi (2.326 - .472)\right] = 31,900.
\end{aligned}
$$

(d) $.99 = \Phi \left(\frac{Var_{.99} - 10,000}{5000}\right) \rightarrow \frac{Var_{.99} - 10,000}{5000} = 2.326 \rightarrow Var_{.99} = 21,630$.

$$
TVar_{.99} = \mu + \frac{\sigma}{1 - \alpha} \times \phi \left(\frac{Var_{\alpha} - \mu}{\sigma}\right) = 10,000 + \frac{5000}{1 - .99} \times \phi (2.326) = 23,337.
$$

2. (a) $TVaR_{\alpha} = ECP^{F}$ for a franchise deductible of $Q_{\alpha}$ for the mixture distribution. This is

$$
\frac{E[(X - VaR_{\alpha})_+]}{1 - \alpha} + VaR_{\alpha}.
$$

But, $E[(X - d)_+] = \int_{d}^{\infty}[1 - F_X(t)]dt$

$$
\begin{aligned}
&amp;= a \times \int_{d}^{\infty} [1 - F_{X_1}(t)] dt + (1 - a) \times \int_{d}^{\infty} [1 - F_{X_2}(t)] dt \\
&amp;= a \times E[(X_1 - d)_+] + (1 - a) \times E[(X_2 - d)_+]
\end{aligned}
$$

Therefore

$$
\begin{aligned}
TVaR_{X,Q_{\alpha}}^{F} &amp;= \frac{E[(X - VaR_{\alpha})_+]}{1 - \alpha} \\
&amp;= a \times \frac{E[(X_1 - VaR_{\alpha})_+]}{1 - \alpha} + (1 - a) \times \frac{E[(X_2 - VaR_{\alpha})_+]}{1 - \alpha} \\
&amp;= a \times ECP_{X_1,Q_{\alpha}}^{F} + (1 - a) \times ECP_{X_2,Q_{\alpha}}^{F}
\end{aligned}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 335 -->

320
Section 19 Risk Measures

$$
\begin{array}{l}
TVaR_{\alpha} = \frac{E[(X - VaR_{\alpha})_+]}{1 - \alpha} + VaR_{\alpha} \\
= a \times ECP_{X_1, VaR_{\alpha}}^F + (1 - a) \times ECP_{X_2, VaR_{\alpha}}^F + a \times VaR_{\alpha} + (1 - a) \times VaR_{\alpha} \\
= a \times \left[ECP_{X_1, VaR_{\alpha}}^F + VaR_{\alpha}\right] + (1 - a) \times \left[ECP_{X_2, VaR_{\alpha}}^F + VaR_{\alpha}\right]
\end{array}
$$

This is the weighted average of the expected cost per loss for franchise deductible $\mathrm{VaR}_{\alpha}$ for $X_{1}$ and $X_{2}$.

(b) We will use the 50th percentile, but another would work just as well.

The 50th percentile of $X_{1}$ is $c_{1}$, where $e^{-c_1} = .5$, so that $c_{1} = .693147$.

The 50th percentile of $X_{2}$ is $c_{2}$, where $e^{-c_2 / 2} = .5$, so that $c_{1} = 1.386294$.

With mixing weights of .5 each, we get $.5(.693147) + .5(1.386294) = 1.03972$.

The cdf of the mixture distribution is $F_{X}(x) = .5(1 - e^{-x}) + .5(1 - e^{-x / 2})$.

$F_{X}(1.03972) = .5(1 - e^{-1.03972}) + .5(1 - e^{-1.03972 / 2}) = .526.$

Therefore, 1.03972 is not the 50th percentile of the mixed distribution.

3. (i) $TVaR_{.95} = \frac{(1 + .95) \times \theta_1}{2}$. If $\theta_{1}$ is doubled, then so is $TVaR_{.95}$.

(ii) $TVaR_{.95} = \theta_{2} \times [1 - \ln(1 - .95)]$. If $\theta_{2}$ is doubled, then so is $TVaR_{.95}$.

(iii) The 95th percentile of the distribution is $\pi_{.95}$, which is the solution of the equation

$.95 = \Phi\left(\frac{\pi_{.95} - \theta_3}{\sigma}\right)$, so $\pi_{.95} = \theta_3 + 1.645\sigma$. If $\theta_3$ is doubled then $\pi_{.95}$ is less than doubled, $\pi_{.95}' = 2\theta_3 + 1.645\sigma < 2(\theta_3 + 1.645)$.

Since the distribution is normal, $TVaR_{.95}$ is $\theta_3 + \frac{\sigma}{1 - .95} \times \phi\left(\frac{\pi_{.95} - \theta_3}{\sigma}\right)$, and if $\theta_3$ is doubled then $TVaR_{.95}$ becomes $2\theta_3 + \frac{\sigma}{1 - .95} \times \phi\left(\frac{\pi_{.95}' - 2\theta_3}{\sigma}\right) =$

$$
2\theta_3 + \frac{\sigma}{1 - .95} \times \phi\left(\frac{\pi_{.95} - \theta_3}{\sigma}\right) < 2 \times \left[\theta_3 + \frac{\sigma}{1 - .95} \times \phi\left(\frac{\pi_{.95} - \theta_2}{\sigma}\right)\right] = 2 \times TVaR_{.95}.
$$

Also, note that doubling the mean $\theta$ of a normal random variable without changing the variance results in shifting by $\theta$ (positive or negative) the graph of the pdf. Percentiles are shifted by the amount of the shift, but not necessarily doubled.

Answer C

4. For the Pareto distribution with parameters $\alpha, \theta$, we have $TVaR_{\gamma} = \frac{\theta + \alpha\pi_{\gamma}}{\alpha - 1}$, where $\pi_{\gamma}$ is the $100\gamma$-th percentile of $X$ (which is $VaR_{\gamma}$).

We are given that $\frac{\theta + 3.8\pi_{.95}}{2.8} = 23,825$, so that $\pi_{.95} = \frac{65,198 - \theta}{3.8}$.

$\pi_{.95}$ is the 95-th percentile of the Pareto distribution, so it is the solution of the equation

$$
1 - \left(\frac{\theta}{\pi_{.95} + \theta}\right)^{\alpha} = .95, \text{ so that } 1 - \left(\frac{\theta}{\frac{65,198 - \theta}{3.8} + \theta}\right)^{3.8} = .95.
$$

Solving this equation for $\theta$ results in $\theta = 11,728$.

Then $\pi_{.99}$ is the solution of $1 - \left(\frac{11,728}{\pi_{.99} + 11,728}\right)^{3.8} = .99$, so that $\pi_{.99} = 27,676$,

and $TVaR_{.99} = \frac{\theta + \alpha\pi_{\gamma}}{\alpha - 1} = \frac{11,728 + 3.8 \times 27,676}{2.8} = 41,749$.

Answer D

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
