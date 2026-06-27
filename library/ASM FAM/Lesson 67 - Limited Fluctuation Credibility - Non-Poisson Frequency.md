<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 67 Limited Fluctuation Credibility: Non-Poisson Frequency -->



<!-- page 1323 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 67

# Limited Fluctuation Credibility: Non-Poisson Frequency

Reading: Loss Models Fifth Edition 16.3

As we saw in the previous lesson (formula (66.1)), the general formula for the standard for full credibility in exposure units is

$$
e _ {F} = \lambda_ {0} \left(\frac {\sigma}{\mu}\right) ^ {2}
$$

where $e_{F}$ is the standard measured in exposure units, not claims, $\mu$ is the mean and $\sigma$ is the standard deviation of the item you are measuring the credibility of. To obtain $n_{F}$, the standard measured in expected claims, we multiply $e_{F}$ by the mean frequency of claims, $\mu_{N}$. This general formula is used to determine the number of exposure units (e.g., policy years) needed for full credibility of the pure premium if you're only given the mean and variance of aggregate claims, but not the separate means and variances of frequency and severity.

If you are establishing a standard for full credibility of claim sizes (severity) in terms of exposure units, the exposure unit is a claim, so the standard expressed in exposure units is the same as the standard expressed as (actual) number of claims. Formula (66.1) translates into a standard for full credibility of

$$
e _ {F} = \lambda_ {0} \mathrm {C V} _ {X} ^ {2}. \tag {67.1}
$$

where $e_{F}$ means actual (not expected) number of claims, which is the exposure unit for severity.

If you are establishing a standard for full credibility of claim frequency in terms of the number of exposures, formula (66.1) translates into

$$
e _ {F} = \lambda_ {0} \left(\frac {\sigma_ {N} ^ {2}}{\mu_ {N} ^ {2}}\right) \tag {67.2}
$$

where $\mu_N$ is the mean of frequency and $\sigma_N^2$ is the variance of frequency. To express this standard in terms of number of expected claims, we multiply both sides by $\mu_N$ to obtain

$$
n _ {F} = \lambda_ {0} \left(\frac {\sigma_ {N} ^ {2}}{\mu_ {N}}\right) \tag {67.3}
$$

Notice how this generalizes the formula of the previous lesson for the Poisson, where $\sigma_N^2 = \mu_N$. This standard can be expressed in terms of exposure units by dividing $n_F$ by $\mu_N$, the mean claim frequency.

If you are establishing a standard for full credibility of pure premium, assuming that claim counts and claim sizes are independent, the formula for the (expected) number of claims needed for full credibility can be derived as follows. By the compound mean formula, equation (58.1), with pure premium $PP$, frequency $F$, and severity $S$:

$$
\mathbf {E} [ S ] = \mathbf {E} [ N ] \mathbf {E} [ X ] = \mu_ {N} \mu_ {X}
$$

By the compound variance formula, equation (58.2):

$$
\operatorname {V a r} (S) = \mathbf {E} [ N ] \operatorname {V a r} (X) + \operatorname {V a r} (N) \mathbf {E} [ X ] ^ {2} = \mu_ {N} \sigma_ {X} ^ {2} + \sigma_ {N} ^ {2} \mu_ {X} ^ {2}
$$



<!-- page 1324 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY

Table 67.1: Limited Fluctuation Credibility Formulas

|   | Credibility for  |   |   |
| --- | --- | --- | --- |
|  Experience expressed in | Number of claims | Claim size (severity) | Aggregate losses/ Pure premium  |
|  Policyholder-years | λ0(σN2/μN2) | λ0(σX2/μX2μN) | λ0(σN2/μN2 + σX2/μX2μN)  |
|  Number of claims | λ0(σN2/μN) | λ0(σX2/μX) | λ0(σN2/μN + σX2/μX)  |

From formula (66.1), noting that  $n_F = \mu_N e_N$ :

$$
\begin{array}{l} n _ {F} = \mu_ {N} \lambda_ {0} \frac {\mu_ {N} \sigma_ {X} ^ {2} + \sigma_ {N} ^ {2} \mu_ {X} ^ {2}}{\mu_ {N} ^ {2} \mu_ {X} ^ {2}} \\ = \lambda_ {0} \left(\frac {\sigma_ {N} ^ {2}}{\mu_ {N}} + \mathrm {C V} _ {X} ^ {2}\right) \tag {67.4} \\ \end{array}
$$

Notice the asymmetry: the denominator for frequency is  $\mu_N$  not squared, whereas  $\mathrm{CV}_X^2 = \sigma_X^2 /\mu_X^2$ . This standard can be expressed in terms of exposure units by dividing  $n_F$  by  $\mu_N$ .

EXAMPLE 67A You are given:

i) Claim counts follow a negative binomial distribution with  $r = 2$  and  $\beta = 0.5$ .
ii) Claim sizes have coefficient of variation equal to 2.5.
iii) Claim counts and claim sizes are independent.

The standard for full credibility of aggregate losses is set so that actual aggregate losses are within  $5\%$  of expected  $95\%$  of the time.

Determine the number of expected claims needed for full credibility.

SOLUTION: The ratio of the variance of a negative binomial,  $r\beta (1 + \beta)$ , to its mean,  $r\beta$  is  $1 + \beta$ , which is 1.5 here. Using formula (67.4),

$$
n _ {F} = \left(\frac {1 . 9 6}{0 . 0 5}\right) ^ {2} (1. 5 + 2. 5 ^ {2}) = \boxed {1 1, 9 0 9}
$$

A summary of the formulas for all possible combinations of experience units used and what the credibility is for is shown in Table 67.1. To make the formulas parallel, I've avoided using the coefficient of variation. The two most common formulas are shaded.

# Which distribution to use for frequency

![img-0.jpeg](_assets/Lesson 67 - Limited Fluctuation Credibility - Non-Poisson Frequency/p1324-i0-img-0.jpeg)

It is important to understand that in limited fluctuation credibility, the same distribution is assumed to apply to any individual randomly selected. If each individual's frequency or severity has a parametric distribution where the parameter varies by individual, the mixed distribution must be used in all formulas.

EXAMPLE 67B For a group dental plan, each individual's number of claims follows a binomial distribution with parameters  $m = 3$  and  $Q$ .  $Q$  varies by individual, and for the group as a whole has a uniform distribution on [0, 1]. Claim size follows an inverse Gaussian distribution with parameters  $\mu = 1000$  and  $\theta = 5$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1325 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY
1303

Limited fluctuation credibility techniques are used. The standard for full credibility of aggregate loss experience is set so that the probability of observed claims being within 5% of expected claims is 90%. Determine the number of expected claims required for full credibility.

SOLUTION: The mean of the binomial distribution is 3Q, and the mean of Q is 0.5, so the overall mean is 1.5. This is the mean number of claims for a randomly selected insured.

$$
\mu_N = 3(0.5) = 1.5
$$

The variance for a randomly selected insured must be calculated using the conditional variance formula. The variance used in σ_N is not the variance of a binomial distribution with parameters m = 3 and q = 0.5.

$$
\begin{array}{l}
\sigma_N^2 = \mathbf{E}[\operatorname{Var}(F \mid Q)] + \operatorname{Var}(\mathbf{E}[F \mid Q]) \\
= \mathbf{E}[3Q(1 - Q)] + \operatorname{Var}(3Q) \\
= 3\left(\frac{1}{2}\right) - 3\left(\frac{1}{3}\right) + 3^2\left(\frac{1}{12}\right) = 1.25 \\
\end{array}
$$

There is nothing new about the calculation of μ_X and σ_X.

$$
\begin{array}{l}
\mu_X = 1000 \\
\sigma_X^2 = \frac{1000^3}{5} \\
\mathrm{CV}_X^2 = \frac{1000^3/5}{1000^2} = 200 \\
n_F = 1082.41 \left(\frac{\sigma_N^2}{\mu_N} + \mathrm{CV}_X^2\right) \\
= 1082.41 \left(\frac{1.25}{1.5} + 200\right) = \boxed{217,384} \\
\end{array}
$$

☐

Naturally, you would have no trouble with this problem. You'd be more likely to get confused when the individual distribution is Poisson, but the parameter varies among the group. In this case, the group distribution is not Poisson, and in fact the variance must be greater than the mean by the conditional variance formula. You must not use the formulas from the previous lesson, but must use the formulas from this lesson.

EXAMPLE 67C ⇒ For a group dental plan, each individual's number of claims follows a Poisson distribution with parameter Λ. Λ varies by individual in accordance with a gamma distribution with parameters α = 2, θ = 1. Claim sizes follow an inverse Gaussian distribution with parameters μ = 1000 and θ = 5.

Limited fluctuation credibility techniques are used. The standard for full credibility of aggregate loss experience is set so that the probability of observed claims being within 5% of expected claims is 90%.

Determine the number of expected claims required for full credibility.

SOLUTION: μ_N = 2. In Lesson 57, we learned that in this case, overall claim frequency is a negative binomial with the same parameters as the gamma: r = α and β = θ. However, even if you don't know that, you can use the conditional variance formulas to calculate the variance:

$$
\sigma_N^2 = \mathbf{E}[\Lambda] + \operatorname{Var}(\Lambda) = 2 + 2 = 4.
$$

We already calculated μ_X = 1000 and σ_X^2 = 1000³/5 in the previous example, resulting in CV_X^2 = 200. Therefore

$$
n_F = 1082.41 \left(\frac{4}{2} + 200\right) = \boxed{218,647}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1326 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY

# Exercises

67.1. The methods of limited fluctuation credibility are used. The standard for full credibility is that the item measured should be within $100k\%$ of the true mean with probability $p$.

Order the following items from lowest to highest. In each case, assume the distribution is non-degenerate (in other words, that the random variable is not a constant).

I. Number of losses for full credibility of individual losses if losses follow an exponential distribution.

II. Number of expected claims for full credibility of claim counts if claim counts follow a binomial distribution with $m = 1$.

III. Number of expected claims for full credibility of aggregate losses if claim counts follow a Poisson distribution and loss sizes follow a two-parameter Pareto distribution.

(A) $\mathrm{I} < \mathrm{II} < \mathrm{III}$

(B) $\mathrm{I} < \mathrm{III} < \mathrm{II}$

(C) $\mathrm{II} < \mathrm{I} < \mathrm{III}$

(D) $\mathrm{II} < \mathrm{III} < \mathrm{I}$

(E) $\mathrm{III} < \mathrm{II} < \mathrm{I}$

67.2. Claim size follows a two parameter Pareto distribution with parameters $\alpha = 3.5$ and $\theta$. The full credibility standard for claim size is set so that actual average claim size is within $5\%$ of expected claim size with probability $98\%$.

Determine the number of claims needed for full credibility.

67.3. Claim size follows an inverse Gaussian distribution with parameters $\mu = 1000$, $\theta = 500$. You set a standard for full credibility of claim size, using the methods of limited fluctuation credibility, so that expected claim size is within $100r\%$ of actual claim size with probability $90\%$. Under this standard, 1500 claims are needed for full credibility.

Determine $r$.

67.4. You are given the following information for a risk.

Claim frequency: mean = 0.2, variance = 0.3

Claim severity: gamma distribution with $\alpha = 2$, $\theta = 10,000$.

Using the methods of limited fluctuation credibility, determine the number of expected claims needed so that aggregate claims experienced are within $5\%$ of expected claims with probability $90\%$.

(A) Less than 1800
(B) At least 1800, but less than 1900
(C) At least 1900, but less than 2000
(D) At least 2000, but less than 2100
(E) At least 2100

67.5. For a certain coverage, claim frequency has a negative binomial distribution with $\beta = 0.25$. The full credibility standard is set so that the actual number of claims is within $6\%$ of the expected number with probability $95\%$.

Determine the number of expected claims needed for full credibility.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1327 -->

EXERCISES FOR LESSON 67
1305

67.6. For an insurance portfolio, you are given the following:

i) Claim counts for each individual have a negative binomial distribution with parameters $r$ and $\beta$.
ii) $r$ does not vary by insured.
iii) $\beta$ varies by insured. Its distribution is an exponential distribution with mean 2.
iv) For full credibility of number of claims, expected number of claims must be within $10\%$ of actual $95\%$ of the time.
v) 3073 expected claims are required to meet the standard of full credibility.

Determine $r$.

67.7. For an automobile liability coverage, claim frequency has a negative binomial distribution with $\beta = 0.5$. The full credibility standard for aggregate losses is 2,000 expected claims.

Determine the full credibility standard for aggregate losses if the coefficient of variation of the claim size distribution is increased from 3 to 5.

67.8. Claim frequency follows a Bernoulli distribution with mean 0.3. Claim size has a single parameter Pareto distribution with $\alpha = 4$ and $\theta = 1$. Using the methods of limited fluctuation credibility, the full credibility standard is set so that actual aggregate claims are within $8\%$ of expected aggregate claims $90\%$ of the time.

Determine the number of exposures needed for full credibility.

67.9. For an insurance portfolio, you are given the following:

i) Claim count for each individual follows a Poisson distribution.
ii) Mean claim count for each individual varies. The distribution of the means is a Weibull distribution.
iii) For 500 insureds, the following claim counts are observed:

|  Number of claims | 0 | 1 | 2 | 3  |
| --- | --- | --- | --- | --- |
|  Number of insureds | 401 | 72 | 16 | 11  |

iv) For full credibility of claim count, expected number of claims must be within $5\%$ of actual with probability $95\%$.

Estimate the number of exposures needed for full credibility of claim counts.

67.10. Claim frequency follows a binomial distribution with parameters $m$ and $q$. Claim size has a lognormal distribution with parameters $\mu$ and $\sigma = 1$. A full credibility standard is established so that actual aggregate claims are within $5\%$ of expected aggregate claims $90\%$ of the time. 2800 expected claims are required for full credibility.

Determine $q$.

67.11. For a group of insureds, claim frequency for each insured follows a Poisson distribution with mean $\Lambda$. $\Lambda$ varies according to a Pareto distribution with $\alpha = 5$ and $\theta = 4$. Claim size follows a gamma distribution with $\alpha = 50$, $\theta = 1$, and is independent of claim frequency.

The methods of limited fluctuation credibility are used to assign credibility to this group. The full credibility standard requires aggregate claims to be within $6\%$ of expected with probability $95\%$.

Determine the expected number of claims needed for full credibility.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1328 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY

67.12. [4B-F94:15] (3 points) You are given the following:

- $Y$ represents the number of independent homogeneous exposures in an insurance portfolio.
- The claim frequency *rate* per exposure is a random variable with mean = 0.025 and variance = 0.0025.
- A full credibility standard is devised that requires the observed sample frequency *rate* per exposure to be within 5% of the expected population frequency rate per exposure 90% of the time.

Determine the value of $Y$ needed to produce full credibility for the portfolio's experience.

(A) Less than 900
(B) At least 900, but less than 1500
(C) At least 1500, but less than 3000
(D) At least 3000, but less than 4500
(E) At least 4500

67.13. [4-F02:14,FAM-S Sample Question #8] You are given the following information about a commercial auto liability book of business:

i) Each insured’s claim count has a Poisson distribution with mean $\lambda$, where $\lambda$ has a gamma distribution with $\alpha = 1.5$ and $\theta = 0.2$.
ii) Individual claim size amounts are independent and exponentially distributed with mean 5000.
iii) The full credibility standard is for aggregate losses to be within 5% of the expected with probability 0.90.

Using limited fluctuation credibility, determine the expected number of claims required for full credibility.

(A) 2165
(B) 2381
(C) 3514
(D) 7216
(E) 7938

67.14. [4-F04:21, FAM-S Sample Question #38] You are given:

i) The number of claims has probability function:

$$
p(x) = \binom{m}{x} q^x (1 - q)^{m - x} \quad x = 0, 1, 2, \dots, m
$$

ii) The actual number of claims must be within 1% of the expected number of claims with probability 0.95.
iii) The expected number of claims for full credibility is 34,574.

Determine $q$.

(A) 0.05
(B) 0.10
(C) 0.20
(D) 0.40
(E) 0.80

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1329 -->

EXERCISES FOR LESSON 67
1307

67.15. [4-F00:14] For an insurance portfolio, you are given:

i) For each individual insured, the number of claims follows a Poisson distribution.
ii) The mean claim count varies by insured, and the distribution of mean claim counts follows a gamma distribution.
iii) For a random sample of 1000 insureds, the observed claim counts are as follows:

|  Number Of Claims, n | 0 | 1 | 2 | 3 | 4 | 5  |
| --- | --- | --- | --- | --- | --- | --- |
|  Number Of Insureds, fn | 512 | 307 | 123 | 41 | 11 | 6  |

$$
\sum n f _ {n} = 7 5 0 \quad \sum n ^ {2} f _ {n} = 1 4 9 4
$$

iv) Claim sizes follow a Pareto distribution with mean 1500 and variance 6,750,000.
v) Claim sizes and claim counts are independent.
vi) The full credibility standard is to be within 5% of the expected aggregate loss 95% of the time.

Determine the minimum number of insureds needed for the aggregate loss to be fully credible.

(A) Less than 8300
(B) At least 8300, but less than 8400
(C) At least 8400, but less than 8500
(D) At least 8500, but less than 8600
(E) At least 8600

67.16. [C-S05:2, FAM-S Sample Question #47] You are given:

i) The number of claims follows a negative binomial distribution with parameters r and β = 3.
ii) Claim severity has the following distribution:

|  Claim Size | Probability  |
| --- | --- |
|  1 | 0.4  |
|  10 | 0.4  |
|  100 | 0.2  |

iii) The number of claims is independent of the severity of claims.

Determine the expected number of claims needed for aggregate losses to be within 10% of expected aggregate losses with 95% probability.

(A) Less than 1200
(B) At least 1200, but less than 1600
(C) At least 1600, but less than 2000
(D) At least 2000, but less than 2400
(E) At least 2400

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1330 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY

67.17. [MAS-II-F19:4] You are given the following parameters.

i) Assume the full-credibility standard using limited fluctuation credibility is based on $P = 0.05$ and $k = 0.02$.
ii) The expected claim frequency per exposure unit is 0.03.
iii) $W$ is the full-credibility standard for claim frequency in exposure units assuming Poisson claim frequency.
iv) $V$ is the full-credibility standard for claim frequency in exposure units assuming Bernoulli claim frequency.

Calculate $|W - V|$.

(A) Less than 4,000
(B) At least 4,000, but less than 6,000
(C) At least 6,000, but less than 8,000
(D) At least 8,000, but less than 10,000
(E) At least 10,000

# Solutions

67.1. For exponential $X$ with mean $\theta$, the variance is $\theta^2$ so the coefficient of variation squared is $\theta^2 / \theta^2 = 1$ and the standard for full credibility, using the general formula, is $\lambda_0 CV^2 = \lambda_0$.

For a binomial with parameters $m = 1$ and $q$, the coefficient of variation squared is $q(1 - q) / q^2 = (1 - q) / q$. The number of exposures for full credibility, by the general formula, is $\lambda_0(1 - q) / q$, and the number of expected claims per exposure is $q$, so the number of expected claims needed for full credibility is $\lambda_0(1 - q)$. Since $q > 0$, this is less than I. (If $q = 0$, the distribution is degenerate; the random variable is the constant 0.)

For a two-parameter Pareto, the standard for full credibility in terms of expected claims is $2\lambda_0(\alpha - 1) / (\alpha - 2)$, based on Table 66.2. This is greater than $2\lambda_0$, hence greater than I. (C)

67.2. Since we want credibility for severity using number of claims (exposure), formula (67.1) is the appropriate one. We calculate $\mathrm{CV}_X$.

$$
\begin{array}{l}
\mu_{X} = \frac{\theta}{2.5} \\
\sigma_{X}^{2} = \frac{2\theta^{2}}{(2.5)(1.5)} - \frac{\theta^{2}}{2.5^{2}} = \frac{28}{75}\theta^{2} \\
\mathrm{CV}_{X}^{2} = \left(\frac{\sigma}{\mu}\right)^{2} = \frac{28}{75} \left(\frac{25}{4}\right) = \frac{7}{3} \\
\end{array}
$$

Using the formula, we conclude

$$
n_{F} = \left(\frac{2.326}{0.05}\right)^{2} \left(\frac{7}{3}\right) = \boxed{5049.6}
$$

67.3. Since we want credibility for severity using number of claims (exposure), formula (67.1) is the appropriate one. To back out the $k$, we must first calculate $\mathrm{CV}_X$ r

$$
\begin{array}{l}
\mu_{X} = 1000 \\
\sigma_{X}^{2} = \frac{10^{9}}{500} \\
\mathrm{CV}_{X}^{2} = 2 \\
\end{array}
$$

Now we equate 1500 to $e_F$.

$$
1500 = \left(\frac{1.645}{r}\right)^{2} (2)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1331 -->

EXERCISE SOLUTIONS FOR LESSON 67
1309

$$
\begin{array}{l}
1500r^2 = (1.645^2)(2) \\
750rk^2 = 1.645^2 \\
k = \frac{1.645}{\sqrt{750}} = \boxed{0.06}
\end{array}
$$

67.4. We want credibility for aggregate claims using number of expected claims as the basis. With separate information on frequency and severity, formula (67.4) applies. We must calculate $\mathrm{CV}_X$.

$$
\begin{array}{l}
\mu_X = 2(10,000) = 20,000 \\
\sigma_X^2 = 2(10,000^2) = 2 \cdot 10^8 \\
\mathrm{CV}_X^2 = \frac{2 \cdot 10^8}{20,000^2} = \frac{1}{2}
\end{array}
$$

We now apply formula (67.4).

$$
n_F = 1082.41 \left(\frac{0.3}{0.2} + \frac{1}{2}\right) = \boxed{2164.82} \quad \text{(E)}
$$

67.5. We want credibility for frequency using number of expected claims as the basis. Formula (67.3) applies.

$$
\begin{array}{l}
\frac{\sigma_N^2}{\mu_N} = 1.25 \\
n_F = \left(\frac{1.96}{0.06}\right)^2 (1.25) = \boxed{1333.89}
\end{array}
$$

67.6. We want credibility for frequency using number of claims as the basis. Formula (67.3) applies. We must calculate the variance of a randomly picked insured using the conditional distribution variance formula, formula (4.1), conditioning on $\beta$.

$$
\begin{array}{l}
\mathbf{E}[N] = \mathbf{E}[r\beta] = 2r \\
\mathrm{Var}(N) = \mathbf{E}_\beta[\mathrm{Var}(N \mid \beta)] + \mathrm{Var}_\beta(\mathbf{E}[N \mid \beta]) \\
= \mathbf{E}[r\beta(1 + \beta)] + \mathrm{Var}(r\beta) \\
= r \mathbf{E}[\beta] + r \mathbf{E}[\beta^2] + r^2 \mathrm{Var}(\beta)
\end{array}
$$

and since $\mathbf{E}[\beta] = 2$ and $\mathrm{Var}(\beta) = 2^2 = 4$ and $\mathbf{E}[\beta^2] = 2(2^2) = 8$,

$$
\begin{array}{l}
\mathrm{Var}(N) = r(2 + 8) + r^2(4) \\
\frac{\mathrm{Var}(N)}{\mathbf{E}[N]} = \frac{10r + 4r^2}{2r} = 5 + 2r
\end{array}
$$

Now we are ready to equate $n_F$ to 3073.

$$
\begin{array}{l}
\left(\frac{1.96}{0.1}\right)^2 (5 + 2r) = 3073 \\
5 + 2r = \frac{3073}{384.16} = 8 \\
r = \boxed{1.5}
\end{array}
$$

67.7. We are using credibility for aggregate claims with number of claims as a basis, so formula (67.4) applies. $2000 = \lambda_0(1.5 + 9)$. Changing 9 to 25, we have $\lambda_0(1.5 + 25) = 2000(26.5/10.5) = \boxed{5047.62}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1332 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY

67.8. We want credibility for aggregate claims, but using exposures as a basis. We first calculate $n_F$ using formula (67.4).

$$
\mathrm{CV}_X^2 = \frac{4/(4 - 2) - 4^2/3^2}{4^2/3^2} = \frac{1}{8}
$$

$$
n_F = \left(\frac{1.645}{0.08}\right)^2 \left(\frac{0.21}{0.3} + \frac{1}{8}\right) = 348.82
$$

Now we translate this into exposures needed, $e_F$, by dividing through by the mean claims per exposure.

$$
e_F = \frac{348.82}{0.3} = \boxed{1162.75}
$$

67.9. This question is modeled after a published old exam question. They tried to fool you into using a Poisson distribution for frequency.

We want credibility for claim count using exposure as the basis, so we use formula (67.3) and adjust at the end from number of claims to exposures. We use the sample mean and the sample variance, since the true mean and variance are not given. First we calculate the empirical mean and variance.

$$
\bar{x} = \frac{72(1) + 16(2) + 11(3)}{500} = 0.274
$$

$$
\hat{\mu}_2 = \frac{72(1^2) + 16(2^2) + 11(3^2)}{500} = 0.470
$$

$$
\hat{\sigma}^2 = 0.470 - 0.274^2 = 0.394924
$$

We multiply the empirical variance by $n/(n - 1)$ to generate the unbiased sample variance. This is what the official solution said to do when this type of problem appeared on an exam. If you decided not to do this adjustment on the exam, your answer would have still been in the correct range of the five choices. Here too, using the empirical variance makes the answer only slightly lower.

$$
s^2 = \left(\frac{500}{499}\right)(0.394924) = 0.39572
$$

$$
n_F = \left(\frac{1.96}{0.05}\right)^2 \left(\frac{0.39572}{0.274}\right) = 1536.64(1.444) = 2219.27
$$

Now we divide through by mean claims per exposures to obtain $e_F$.

$$
e_F \frac{2219.27}{0.274} = \boxed{8100}
$$

67.10. We want credibility for aggregate losses using number of claims as the basis. Formula (67.4) applies.

$$
\mathrm{CV}_X^2 = e - 1 \quad \text{(See Table 66.2.)}
$$

$$
2800 = 1082.41(1 - q + e - 1)
$$

$$
q = e - \frac{2800}{1082.41} = \boxed{0.1315}
$$

67.11. We want credibility for aggregate losses using number of claims as the basis. Formula (67.4) applies. But first, we must use conditional variance formula (4.1) to calculate the variance of frequency.

$$
\mu_N = \frac{4}{5 - 1} = 1
$$

$$
\sigma_N^2 = \mathbf{E}[\Lambda] + \operatorname{Var}(\Lambda) = 1 + \frac{2(4^2)}{(5 - 1)(5 - 2)} - 1 = \frac{8}{3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1333 -->

EXERCISE SOLUTIONS FOR LESSON 67
1311

Now we are ready to calculate $n_F$.

$$
\mathrm{CV}_X^2 = \frac{1}{\alpha} = 0.02
$$

$$
n_F = \left(\frac{1.96}{0.06}\right)^2 \left(\frac{8}{3} + 0.02\right) = \boxed{2866.97}
$$

67.12. We want credibility for frequency using exposures as the basis. Formula (67.3) applies.

$$
n_F = 1082.41 \left(\frac{0.0025}{0.025}\right) = 108.241
$$

$$
Y = e_F = \frac{108.241}{0.025} = \boxed{4329.64} \quad \text{(D)}
$$

67.13. Overall, claim counts have a negative binomial distribution with parameters $r = \alpha = 1.5$ and $\beta = \theta = 0.2$, so the variance divided by the mean is $1 + \beta = 1.2$. Alternatively, you can calculate the variance using the conditional variance formula as $\mathbf{E}[\lambda] + \mathrm{Var}(\lambda) = 0.3 + 0.06 = 0.36$, and the mean is 0.3, making the quotient 1.2.

Claim sizes have variance $5000^2$ and mean 5000, so the coefficient of variation is 1. Then

$$
n_F = 1082.41(1.2 + 1) = \boxed{2381.30} \quad \text{(B)}
$$

67.14. We have

$$
n_F = \left(\frac{1.96}{0.01}\right)^2 \left(\frac{\sigma^2}{\mu}\right)
$$

and for a binomial, $\sigma^2 = mq(1 - q)$ and $\mu = mq$ so the quotient $\sigma^2 / \mu = 1 - q$. Then

$$
196^2(1 - q) = 34,574
$$

$$
38,416(1 - q) = 34,574
$$

$$
q = 1 - \frac{34,574}{38,416} = \boxed{0.1} \quad \text{(B)}
$$

67.15. The coefficient of variation for severity squared is $6,750,000 / 1500^2 = 3$. For frequency, we use the summary statistics to estimate the variance over the mean. Estimated mean is $750 / 1000 = 0.75$. Estimated variance is $1494 / 1000 - 0.75^2 = 0.9315$. If you wish, you can multiply this by $1000 / 999$ (so that the sample variance is divided by $n - 1$ instead of by $n$), but it hardly makes a difference. So we have

$$
n_F = \left(\frac{1.96}{0.05}\right)^2 \left(\frac{0.9315}{0.75} + 3\right) = 6518.43
$$

$$
e_F = \frac{6518.43}{0.75} = \boxed{8691.24} \quad \text{(E)}
$$

67.16. The variance of number of claims divided by the mean is $1 + \beta = 4$.

The mean of claim size is $0.4(1) + 0.4(10) + 0.2(100) = 24.4$. The second moment is $0.4(1) + 0.4(100) + 0.2(10,000) = 2040.4$. The variance is then $2040.4 - 24.4^2 = 1445.04$, and the coefficient of variation squared is $1445.04 / 24.4^2 = 2.4272$. The answer is then

$$
n_F = \left(\frac{1.96}{0.1}\right)^2 (4 + 2.4272) = \boxed{2469} \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1334 -->

67. LIMITED FLUCTUATION CREDIBILITY: NON-POISSON FREQUENCY

67.17. First calculate $\lambda_0$.

$$
\lambda_0 = \left(\frac{z_{0.975}}{0.02}\right)^2 = \left(\frac{1.96}{0.02}\right)^2 = 9604
$$

For Poisson frequency, this represents number of expected claims needed; divide it by 0.03 to obtain exposure units.

$$
W = \frac{9604}{0.03}
$$

For binomial (with $m = 1$, or Bernoulli) frequency, first multiply by variance divided by mean to obtain expected claims needed, then divide by 0.03 to obtain exposure units. So multiply by $|0.03)(1 - 0.03)/0.03^2$.

$$
V = 9604 \left(\frac{1 - 0.03}{0.03}\right) = \frac{9604}{0.03} - 9604
$$

Then $W - V = \boxed{9604}$. (D)

![img-1.jpeg](_assets/Lesson 67 - Limited Fluctuation Credibility - Non-Poisson Frequency/p1334-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
