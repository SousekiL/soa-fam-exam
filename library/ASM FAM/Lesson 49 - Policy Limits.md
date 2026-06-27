<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 49 Policy Limits -->



<!-- page 949 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 49

# Policy Limits

Reading: Loss Models Fifth Edition 3.1, 8.1, 8.4, Introduction to Ratemaking and Loss Reserving for Property and Casualty Insurance 5.3 (background only)

## 49.1 Limited Expected Value

As we mentioned in Lesson 45, many insurance coverages limit the amount paid per loss. A policy limit is the maximum amount that insurance will pay for a single loss. In this lesson, we discuss how to calculate the expected payment per loss in the presence of a policy limit.

To model insurance payments, define the limited loss variable $X \wedge u$ in terms of the loss $X$ as follows:

$$
X \wedge u = \left\{ \begin{array}{l l} X &amp; X < u \\ u &amp; X \geq u \end{array} \right.
$$

The expected value of $X \wedge u$ is called the limited expected value. It is called limited average severity (LAS) in Introduction to Ratemaking.

Before we discuss formulas for limited expected moments, let's discuss two ways to evaluate regular (unlimited) moments. For a continuous random variable $X$ for which $\operatorname{Pr}(X < 0) = 0$, the definition of moments is

$$
\mathbf {E} [ X ^ {k} ] = \int_ {0} ^ {\infty} x ^ {k} f (x) \mathrm {d} x
$$

An alternative formula derived by integration by parts is

$$
\mathbf {E} \left[ X ^ {k} \right] = \int_ {0} ^ {\infty} k x ^ {k - 1} S (x) \mathrm {d} x \tag {49.1}
$$

This formula works as long as $\lim_{x\to \infty}x^{k}S(x) = 0$. The most common use of the formula is for $k = 1$:

$$
\mathbf {E} [ X ] = \int_ {0} ^ {\infty} S (x) \mathrm {d} x \tag {49.2}
$$

For limited expected moments, the formula from the definition is

$$
\mathbf {E} \left[ (X \wedge u) ^ {k} \right] = \int_ {0} ^ {u} x ^ {k} f (x) \mathrm {d} x + u ^ {k} (1 - F (u)) \tag {49.3}
$$

which in the special case $k = 1$ is

$$
\mathbf {E} [ X \wedge u ] = \int_ {0} ^ {u} x f (x) \mathrm {d} x + u (1 - F (u)) \tag {49.4}
$$

Integration by parts gives a formula in terms of $S(x)$ and drops the second term:

$$
\mathbf {E} \left[ (X \wedge u) ^ {k} \right] = \int_ {0} ^ {u} k x ^ {k - 1} S (x) \mathrm {d} x \tag {49.5}
$$



<!-- page 950 -->

49. POLICY LIMITS

For the expected value, $k = 1$, and only $S(x)$ remains in the integral, so we obtain

$$
\mathbf{E}[X \wedge u] = \int_{0}^{u} S(x) \, \mathrm{d}x \tag{49.6}
$$

This is the most frequent use of formula (49.5).

The formulas with $S(x)$, in particular (49.2) and (49.6), work for discrete distributions as well as for continuous distributions. For discrete distributions, $S(x)$ is constant between points with positive probability, and the integral between those points is the area of the rectangle with height $S(x)$ between those points. We will use formula (49.6) for discrete distributions in Lesson 62.

**EXAMPLE 49A** $\triangleleft$ Loss amounts have a distribution whose density function is

$$
f(x) = \frac{4(100 - x)^3}{100^4} \quad 0 < x \leq 100
$$

An insurance coverage on these losses has a policy limit of 60.

Calculate the expected insurance payment per loss.

**SOLUTION**: Using equation (49.3),

$$
\mathbf{E}[X \wedge 60] = \int_{0}^{60} \frac{4x(100 - x)^3}{100^4} \, \mathrm{d}x + 60 \left(1 - \int_{0}^{60} \frac{4(100 - x)^3}{100^4} \, \mathrm{d}x\right)
$$

Substitute $u = (100 - x)/100$, so that $\mathrm{d}x = -100 \, \mathrm{d}u$ and the integration limits become $0 \to 1$, $60 \to 0.4$.

$$
\begin{aligned}
\mathbf{E}[X \wedge 60] &amp;= \int_{0.4}^{1} 400(1 - u)u^3 \, \mathrm{d}u + 60 \left(1 - \int_{0.4}^{1} 4u^3 \, \mathrm{d}u\right) \\
&amp;= 400 \left(\left. \frac{u^4}{4} - \frac{u^5}{5} \right) \right|_{0.4}^{1} + 60(0.4^4) \\
&amp;= 400 \left(\frac{1}{4} - \frac{1}{5} - \frac{0.4^4}{4} + \frac{0.4^5}{5}\right) + 60(0.4^4) \\
&amp;= \boxed{19.7952}
\end{aligned}
$$

Alternatively, the survival function is

$$
S(x) = 1 - \int_{0}^{x} f(x) \, \mathrm{d}x = \left(\frac{100 - x}{100}\right)^4
$$

and using equation (49.6),

$$
\mathbf{E}[X \wedge 60] = \int_{0}^{60} \left(\frac{100 - x}{100}\right)^4 \, \mathrm{d}x = \frac{100^5 - 40^5}{5(100^4)} = \boxed{19.7952}
$$

Usually, you will use the tables to find $\mathbf{E}[X \wedge u]$. The formulas in the tables are good for exponentials, two-parameter Paretos, single-parameter Paretos, and lognormals. For single-parameter Paretos, the formulas apply for $u > \theta$; otherwise, $\mathbf{E}[X \wedge u] = u$, since $\operatorname{Pr}(X \geq u) = 1$. For exponentials and two-parameter Paretos, the formulas aren't so good for moments higher than the first since they require evaluating incomplete gammas or betas.

**EXAMPLE 49B** $\triangleleft$ Loss amounts follow a Pareto distribution with $\alpha = 0.25$, $\theta = 100$. An insurance coverage on the losses has a policy limit of 60.

Calculate the expected insurance payment per loss.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 951 -->

49.1. LIMITED EXPECTED VALUE

SOLUTION: The tables say

$$
\mathbf {E} [ X \wedge x ] = \frac {\theta}{a - 1} \left(1 - \left(\frac {\theta}{x + \theta}\right) ^ {a - 1}\right)
$$

so

$$
\mathbf {E} [ X \wedge 6 0 ] = \frac {1 0 0}{- 0 . 7 5} \left(1 - \left(\frac {1 0 0}{1 6 0}\right) ^ {- 0. 7 5}\right) = \boxed {5 6. 3 5}
$$

![img-0.jpeg](_assets/Lesson 49 - Policy Limits/p951-i0-img-0.jpeg)

Quiz 49-1  $\star$  Loss amounts follow an exponential distribution with  $\theta = 100$ . An insurance coverage on the losses has a policy limit of 80.

Calculate the expected insurance payment per loss.

EXAMPLE 49C You have the following data for losses on an automobile liability coverage:

|  Loss Size | Number of Losses  |
| --- | --- |
|  0- 1000 | 23  |
|  1000- 2000 | 16  |
|  2000- 5000 | 6  |
|  5000-10,000 | 5  |

A policy limit of 8000 is imposed.

Assume a uniform distribution of claim sizes within each interval.

Estimate the average claim payment and the variance of claim payments, taking the policy limit into account.

SOLUTION: Average claim payment can be calculated using the double expectation formula: the average of the average claim payment in each interval. In each interval below the interval containing the policy limit, the average claim payment is the midpoint. However, we must split the interval (5000, 10,000) into two subintervals, (5000, 8000) and (8000, 10,000), because of the policy limit. In the interval (5000, 8000), the average claim payment is 6500, but in the interval (8000, 10,000), the average claim payment is 8000.

The weight given to each interval is the probability of a claim in the interval. For the first three intervals, the probabilities are the number of claims in the interval divided by the total number of claims in the study. For example, in the interval (2000, 5000), the probability of a claim being in the interval is  $6/50 = 0.12$ . The probability of a loss between 5000 and 8000 is  $3/5$  of the probability of a loss between 5000 and 10000, because  $8000 - 5000$  is  $3/5$  of  $10000 - 5000$ . The probability that a loss is between 5000 and 10000 is  $5/50 = 0.1$ . Thus the probability that a loss is between 5000 and 8000 is  $(0.1)(0.6) = 0.06$ . By similar logic, the probability that a loss is in the interval (8000, 10,000) is  $(0.1)(0.4) = 0.04$ .

We therefore calculate the average claim payment as follows:

|  Interval | Probability of loss in interval | Average claim payment in interval | Product  |
| --- | --- | --- | --- |
|  0- 1000 | 0.46 | 500 | 230  |
|  1000- 2000 | 0.32 | 1500 | 480  |
|  2000- 5000 | 0.12 | 3500 | 420  |
|  5000- 8000 | 0.06 | 6500 | 390  |
|  8000-10,000 | 0.04 | 8000 | 320  |
|  Total |  |  | 1840  |

The average claim payment is 1840.

We now move on to variance. To calculate variance from first principles, we calculate the probability density function. For each interval, the density function, which is constant within the interval (since the distribution in each interval is uniform) must integrate to the probability of the interval, which is number of observations in the interval

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 952 -->

49. POLICY LIMITS

over total number of observations. Therefore, the probability density function for each interval is the probability of the interval divided by the length of the interval. We therefore calculate:

|  Loss Size | Probability of Interval | Size of Interval | f(x)  |
| --- | --- | --- | --- |
|  0– 1000 | 0.46 | 1000 | 0.46/1000 = 0.00046  |
|  1000– 2000 | 0.32 | 1000 | 0.32/1000 = 0.00032  |
|  2000– 5000 | 0.12 | 3000 | 0.12/3000 = 0.00004  |
|  5000–10,000 | 0.10 | 5000 | 0.10/5000 = 0.00002  |

![img-1.jpeg](_assets/Lesson 49 - Policy Limits/p952-i0-img-1.jpeg)
Figure 49.1 graphs the density function.
Figure 49.1: Histogram for Example 49C

We calculate the second moment by integrating  $x^{2}f(x)$  from 0 to 8000, as in this interval the payment is  $x$ , and integrating  $8000^{2}f_{X}(x)$  from 8000 to 10,000, as in this interval the payment is 8000. Since  $f_{X}$  is piecewise constant, we integrate it interval by interval.

$$
\begin{array}{l}
\mathbf {E} \left[ (X \wedge 8 0 0 0) ^ {2} \right] = \int_ {0} ^ {1 0 0 0} 0. 0 0 0 4 6 x ^ {2} d x + \int_ {1 0 0 0} ^ {2 0 0 0} 0. 0 0 0 3 2 x ^ {2} d x + \int_ {2 0 0 0} ^ {5 0 0 0} 0. 0 0 0 0 4 x ^ {2} d x \\
+ \int_ {5 0 0 0} ^ {8 0 0 0} 0. 0 0 0 0 2 x ^ {2} d x + \int_ {8 0 0 0} ^ {1 0, 0 0 0} 0. 0 0 0 0 2 (8 0 0 0 ^ {2}) d x \\
= \frac {1}{3} \left(0. 0 0 0 4 6 (1 0 0 0 ^ {3} - 0 ^ {3}) + 0. 0 0 0 3 2 (2 0 0 0 ^ {3} - 1 0 0 0 ^ {3}) + 0. 0 0 0 0 4 (5 0 0 0 ^ {3} - 2 0 0 0 ^ {3}) \right. \\
\left. + 0. 0 0 0 0 2 \left(8 0 0 0 ^ {3} - 5 0 0 0 ^ {3}\right)\right) + 0. 0 0 0 0 2 \left(8 0 0 0 ^ {2}\right) (1 0, 0 0 0 - 8 0 0 0) \\
= \frac {1}{2} (4 6 0, 0 0 0 + 2, 2 4 0, 0 0 0 + 4, 6 8 0, 0 0 0 + 7, 7 4 0, 0 0 0) + 2, 5 6 0, 0 0 0 \\
= 7, 6 0 0, 0 0 0 \\
\end{array}
$$

The variance is then  $7,600,000 - 1840^2 = \boxed{4,214,400}$ .

An alternative to integrating is to use equation (2.1) to calculate the second moment of the uniform distribution in each interval, and weight the results by the probabilities of losses in the interval. That formula says that for a uniform distribution on  $[d,u]$ , the second moment is  $\frac{1}{3} (d^2 +du + u^2)$ . In this example, the calculation would be:

$$
\begin{array}{l}
\mathbf {E} \left[ (X \wedge 8 0 0 0) ^ {2} \right] = \frac {1}{3} \left(0. 4 6 (1 0 0 0 ^ {2}) + 0. 3 2 (1 0 0 0 ^ {2} + (1 0 0 0) (2 0 0 0) + 2 0 0 0 ^ {2}) \right. \\
+ 0. 1 2 (2 0 0 0 ^ {2} + (2 0 0 0) (5 0 0 0) + 5 0 0 0 ^ {2}) \\
\left. + 0. 0 6 \left(5 0 0 0 ^ {2} + (5 0 0 0) (8 0 0 0) + 8 0 0 0 ^ {2}\right)\right) + 0. 0 4 (8 0 0 0 ^ {2}) \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 953 -->

49.2. INCREASED LIMITS FACTORS (ILFS)

An alternative method for calculating variance is to use the conditional variance formula. This avoids integration, since the conditional distribution of claims within each interval is uniform, and the variance of a uniform is the range squared divided by 12. Let $I$ be the variable for the interval. Then

$$
\begin{array}{l}
\operatorname{Var}(X \wedge 8000) = \mathbf{E}[\operatorname{Var}(X \wedge 8000 \mid I)] + \operatorname{Var}(\mathbf{E}[X \wedge 8000 \mid I]) \\
= \mathbf{E}\left[\frac{1000^2}{12}, \frac{1000^2}{12}, \frac{3000^2}{12}, \frac{3000^2}{12}, 0\right] + \operatorname{Var}(500, 1500, 3500, 6500, 8000)
\end{array}
$$

where each variance is based on the length of the interval (1000, 1000, 3000, 3000, and 0 for the five intervals 0–1000, 1000–2000, 2000–5000, 5000–8000, and 8000 respectively) squared and divided by 12, and each expected value is the midpoint of each interval.

The expected value of the five variances is weighted by the probabilities of the intervals, each of which is the number of losses divided by 50, so

$$
\mathbf{E}\left[\frac{1000^2}{12}, \frac{1000^2}{12}, \frac{3000^2}{12}, \frac{3000^2}{12}\right] = \frac{23(1000^2/12) + 16(1000^2/12) + 6(3000^2/12) + 3(3000^2/12)}{50} = 200,000
$$

The overall expected value is 1840, as computed above. The second moment of the five interval expected values is

$$
\frac{23(500^2) + 16(1500^2) + 6(3500^2) + 3(6500^2) + 2(8000^2)}{50} = 7,400,000
$$

so the variance of the expected values is $7,400,000 - 1840^2 = 4,014,400$. The variance of claim payments is then $200,000 + 4,014,400 = \boxed{4,214,400}$.

![img-2.jpeg](_assets/Lesson 49 - Policy Limits/p953-i0-img-2.jpeg)

Quiz 49-2 Use the same data as in Example 49C.

A policy limit of 1000 is imposed.

Calculate the variance of claim payments assuming uniform distribution of loss sizes within each interval.

# 49.2 Increased Limits Factors (ILFs)

Often, insurance is offered with several policy limits. For example, automobile liability insurance may be offered with a 25,000 limit, a 50,000 limit, and a 100,000 limit. The lowest limit is the base, and the ratio of the premium for a higher limit over the premium for the base limit is called an increased limits factor. Our next example will calculate increased limits factors based on pure premiums.

EXAMPLE 49D Losses follow a Pareto distribution with $\theta = 20,000$ and $\alpha = 3$.

An insurance policy covering these losses is offered with policy limits of 10,000, 25,000, and 50,000. Assume that the number of losses and loss size are independent of the policy limit.

Calculate the increased limits factors for the 25,000 and 50,000 limits.

SOLUTION: Let $X$ be loss size. We calculate expected payments for each limit.

$$
\mathbf{E}[X \wedge 10,000] = \frac{20,000}{2} \left(1 - \left(\frac{20,000}{20,000 + 10,000}\right)^2\right) = 5555.56
$$

$$
\mathbf{E}[X \wedge 25,000] = \frac{20,000}{2} \left(1 - \left(\frac{20,000}{20,000 + 25,000}\right)^2\right) = 8024.69
$$

$$
\mathbf{E}[X \wedge 50,000] = \frac{20,000}{2} \left(1 - \left(\frac{20,000}{20,000 + 50,000}\right)^2\right) = 9183.67
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 954 -->

49. POLICY LIMITS

The increased limits factors are

$$
\begin{array}{l}
\mathrm{ILF}(25,000) = \frac{8024.69}{5555.56} = \boxed{1.444} \\
\mathrm{ILR}(50,000) = \frac{9183.67}{5555.55} = \boxed{1.653} \\
\end{array}
$$

# Note on inflation

Many of the exercises combine policy limits with inflation. Suppose $X$ is the original variable and $Y$ is the inflated variable: $Y = (1 + r)X$. Then $(1 + r)$ can be factored out of $\mathbf{E}[Y \wedge u]$ as follows:

$$
\mathbf{E}[Y \wedge u] = \mathbf{E}[(1 + r)X \wedge u] = (1 + r)\mathbf{E}[X \wedge \frac{u}{1 + r}] \tag{49.7}
$$

If $X$ is from a scale distribution, you may instead modify the distribution (usually by multiplying the scale factor by $1 + r$) and then work with the modified distribution.

Table 49.1: (Limited) Expected Value Formulas

|  All formulas assume $\operatorname{Pr}(X < 0) = 0$.  |   |
| --- | --- |
|  $\mathbf{E}[X] = \int_{0}^{\infty} S(x) \, dx$ | (49.2)  |
|  $\mathbf{E}[X \wedge u] = \int_{0}^{u} x f(x) \, dx + u(1 - F(u))$ | (49.4)  |
|  $= \int_{0}^{u} S(x) \, dx$ | (49.6)  |
|  $\mathbf{E}[X^k] = \int_{0}^{\infty} k x^{k-1} S(x) \, dx$ | (49.1)  |
|  $\mathbf{E}[(X \wedge u)^k] = \int_{0}^{u} x^k f(x) \, dx + u^k(1 - F(u))$ | (49.3)  |
|  $= \int_{0}^{u} k x^{k-1} S(x) \, dx$ | (49.5)  |
|  If $Y = (1 + r)X$, then  |   |
|  $\mathbf{E}[Y \wedge u] = (1 + r)\mathbf{E}[X \wedge \frac{u}{1 + r}]$ | (49.7)  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 955 -->

EXERCISES FOR LESSON 49
933

# Exercises

49.1. [4B-F97:8 and CAS3-F04:26] (2 points) You are given the following:

- A sample of 2,000 claims contains 1,700 that are no greater than $6,000, 30 that are greater than $6,000 but no greater than $7,000, and 270 that are greater than $7,000.
- The total amount of the 30 claims that are greater than $6,000 but no greater than $7,000 is $200,000.
- The empirical limited expected value function for this sample evaluated at $6,000 is $1,810.

Determine the empirical limited expected value function for this sample evaluated at $7,000.

(A) Less than $1,910
(B) At least $1,910, but less than $1,930
(C) At least $1,930, but less than $1,950
(D) At least $1,950, but less than $1,970
(E) At least $1,970

49.2. [4B-S91:27] (3 points) The Pareto distribution with parameters $\theta = 12,500$ and $\alpha = 2$ appears to be a good fit to 1985 policy year liability claims.

What is the estimated claim severity for a policy issued in 1992 with a 200,000 limit of liability? Assume that inflation has been a constant $10\%$ per year.

(A) Less than 22,000
(B) At least 22,000, but less than 23,000
(C) At least 23,000, but less than 24,000
(D) At least 24,000, but less than 25,000
(E) At least 25,000

49.3. [4B-F93:5] (3 points) You are given the following:

- The underlying distribution for 1993 losses is given by

$$
f(x) = e^{-x}, \quad x > 0,
$$

where losses are expressed in millions of dollars.

- Inflation of $5\%$ impacts all claims uniformly from 1993 to 1994.
- Under a basic limits policy, individual losses are capped at $1.0 million in each year.

What is the inflation rate from 1993 to 1994 on the capped losses?

(A) Less than $1.5\%$
(B) At least $1.5\%$, but less than $2.5\%$
(C) At least $2.5\%$, but less than $3.5\%$
(D) At least $3.5\%$, but less than $4.5\%$
(E) At least $4.5\%$

49.4. Losses in 2022 follow a two parameter Pareto distribution with parameters $\alpha = 1$ and $\theta = 1000$. Insurance pays losses up to a maximum of 100,000. Annual inflation of $5\%$ increases loss sizes uniformly in 2023 and 2024.

Determine the ratio of the average payment per loss in 2024 to the average payment per loss in 2022.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 956 -->

49. POLICY LIMITS

49.5. [4B-F94:8] (3 points) You are given the following:

- In 1993, an insurance company's underlying loss distribution for an individual claim amount is lognormal with parameters $\mu = 10.0$ and $\sigma^2 = 5.0$.
- From 1993 to 1994, an inflation rate of $10\%$ impacts all claims uniformly.
- In 1994, the insurance company purchases excess-of-loss reinsurance that caps the insurer's loss at 2,000,000 for any individual claim.

Determine the insurer's 1994 expected net claim amount for a single claim after application of the 2,000,000 reinsurance cap.

(A) Less than 150,000
(B) At least 150,000, but less than 175,000
(C) At least 175,000, but less than 200,000
(D) At least 200,000, but less than 225,000
(E) At least 225,000

49.6. An insurance company's underlying loss distribution for individual claim amounts is single-parameter Pareto with $\alpha = 2.5$, $\theta = 1000$.

Calculate the expected payment per loss for an insurance coverage with a policy limit of 5000.

49.7. An insurance company's underlying loss distribution for individual claim amounts is single-parameter Pareto with $\alpha = 1$, $\theta = 1000$.

Calculate the expected payment per loss for an insurance coverage with a policy limit of 3000.

49.8. You have the following data for 100 losses:

|  Loss Size | Number of Losses  |
| --- | --- |
|  0–1000 | 42  |
|  1000–2000 | 21  |
|  2000–5000 | 19  |
|  5000–10000 | 18  |
|   | 100  |

Assuming that payments are uniformly distributed within each interval, calculate the limited expected value at 1800.

49.9. Claim sizes have the following distribution:

|  Claim Size | Number of Claims  |
| --- | --- |
|  0–1000 | 25  |
|  1000–5000 | 15  |
|  5000–∞ | 10  |

Let $X$ be claim size. Assume a uniform distribution of claim sizes within each finite interval.

Calculate $\operatorname{E}[X \wedge 3000]$, the limited expected value of payment at 3000.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 957 -->

EXERCISES FOR LESSON 49
935

49.10. Claim sizes have the following distribution:

|  Claim Size | Number of Claims  |
| --- | --- |
|  0–500 | 60  |
|  500–1000 | 35  |
|  1000–2000 | 5  |

Let $X$ be claim size. Assume a uniform distribution of claim sizes within each interval.

Calculate $\mathbf{E}\left[(X \wedge 1000)^2\right]$.

49.11. Claim sizes have the following distribution:

|  Claim Size | Number of Claims  |
| --- | --- |
|  0–1000 | 10  |
|  1000–2000 | 7  |
|  2000–∞ | 3  |

Let $X$ be claim size. Assume a uniform distribution of claim sizes within each finite interval.

Calculate $\operatorname{Var}(X \wedge 800)$.

49.12. [4B-S96:22] (2 points) Forty (40) observed losses have been recorded in thousands of dollars and are grouped as follows:

|  Interval ($000) | Number of Losses  |
| --- | --- |
|  (1,4/3) | 16  |
|  [4/3,2) | 10  |
|  [2,4) | 10  |
|  [4,∞) | 4  |

Assume losses are uniformly distributed within each finite interval.

Let $X$ be the size of loss random variable.

Estimate the average payment for a coverage having a limit of 2 (thousand).

(A) Less than 0.50
(B) At least 0.50, but less than 1.0
(C) At least 1.0, but less than 1.5
(D) At least 1.5, but less than 2.0
(E) At least 2.0

49.13. [1999 C4 Sample:7] Summary statistics for a sample of 100 losses are:

|  Interval | Number of Losses | Sum | Sum of Squares  |
| --- | --- | --- | --- |
|  (0, 2,000] | 39 | 38,065 | 52,170,078  |
|  (2,000, 4,000] | 22 | 63,816 | 194,241,387  |
|  (4,000, 8,000] | 17 | 96,447 | 572,753,313  |
|  (8,000, 15,000] | 12 | 137,595 | 1,628,670,023  |
|  (15,000, ∞] | 10 | 331,831 | 17,906,839,238  |
|  Total | 100 | 667,754 | 20,354,674,039  |

Determine the empirical limited expected value $\mathbf{E}[\hat{X} \wedge 15,000]$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 958 -->

49. POLICY LIMITS

49.14. [4-F01:2] You are given:

|  Claim Size (X) | Number of Claims  |
| --- | --- |
|  (0, 25] | 30  |
|  (25, 50] | 32  |
|  (50, 100] | 20  |
|  (100, 200] | 8  |

Assume a uniform distribution of claim sizes within each interval.

Estimate the second raw moment of the claim size distribution.

(A) Less than 3300
(B) At least 3300, but less than 3500
(C) At least 3500, but less than 3700
(D) At least 3700, but less than 3900
(E) At least 3900

49.15. [C-S07:7] You are given:

i)

|  Claim Size | Number of Claims  |
| --- | --- |
|  (0, 50] | 30  |
|  (50, 100] | 36  |
|  (100, 200] | 18  |
|  (200, 400] | 16  |

ii) Claim sizes within each interval are uniformly distributed.
iii) The second moment of the uniform distribution on $(a,b]$ is $\frac{b^3 - a^3}{3(b - a)}$.

Estimate $\mathbf{E}[(X\wedge 350)^2]$, the second moment of the claim size distribution subject to a limit of 350.

(A) 18,362

(B) 18,950

(C) 20,237

(D) 20,662

(E) 20,750

49.16. [4-F03:37, FAM-S Sample Question #6] You are given:

|  Claim Size (X) | Number of Claims  |
| --- | --- |
|  (0, 25] | 25  |
|  (25, 50] | 28  |
|  (50, 100] | 15  |
|  (100, 200] | 6  |

Assume a uniform distribution of claim sizes within each interval.

Estimate $\mathbf{E}[X^2] - \mathbf{E}[(X\wedge 150)^2]$.

(A) Less than 200
(B) At least 200, but less than 300
(C) At least 300, but less than 400
(D) At least 400, but less than 500
(E) At least 500

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 959 -->

EXERCISES FOR LESSON 49
937

49.17. [3-F01:28, FAM-S Sample Question #26] The unlimited severity distribution for claim amounts under an auto liability insurance policy is given by the cumulative distribution:

$$
F(x) = 1 - 0.8e^{-0.02x} - 0.2e^{-0.001x}, \quad x \geq 0
$$

The insurance policy pays amounts up to a limit of 1000 per claim.

Calculate the expected payment under this policy for one claim.

(A) 57
(B) 108
(C) 166
(D) 205
(E) 240

49.18. The claim size distribution for an insurance coverage is modeled as a mixture of a two-parameter Pareto with parameters $\alpha = 2$, $\theta = 1000$ with weight $\frac{1}{2}$ and a two-parameter Pareto with parameters $\alpha = 1$, $\theta = 2000$ with weight $\frac{1}{2}$.

Calculate the limited expected value at 3000 of the claim sizes.

49.19. For an insurance coverage, claim sizes follow a distribution which is a mixture of a uniform distribution on [0, 10] with weight 0.5 and a uniform distribution on [5, 13] with weight 0.5. The limited expected value at $a$ of claim sizes is 6.11875.

Determine $a$.

49.20. A homeowners insurance policy has a coinsurance clause requiring insurance to $80\%$ of value. A homeowner with a house valued at 500,000 buys a homeowners insurance policy with a policy limit of 300,000 and no deductible.

Losses follow a spliced distribution:

$$
f(x) = \frac{3 \cdot 500,000^3}{(500,000 + x)^4} \quad 0 < x < 500,000
$$

$$
\Pr(X = 500,000) = \frac{1}{8}
$$

Calculate the expected insurance payment on a loss.

49.21. [4B-S93:12] (3 points) You are given the following:

i) The underlying distribution for 1992 losses is given by $f(x) = e^{-x}$, $x > 0$, where losses are expressed in millions of dollars.

ii) Inflation of $10\%$ impacts all claims uniformly from 1992 to 1993.

iii) The policy limit is 1.0 (million).

Determine the inflation rate from 1992 to 1993 on payments on the losses.

(A) Less than $2\%$
(B) At least $2\%$, but less than $3\%$
(C) At least $3\%$, but less than $4\%$
(D) At least $4\%$, but less than $5\%$
(E) At least $5\%$

49.22. For an insurance coverage, you are given

- Before inflation, $\operatorname{E}[X \wedge x] = 500 - \frac{1,000,000}{x}$ for $x > 2000$.
- Claims are subject to a policy limit 10,000.
- Inflation of $25\%$ uniformly affects all losses.

Calculate the ratio of expected payment size after inflation to expected payment size before inflation.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 960 -->

49. POLICY LIMITS

49.23. Losses follow a uniform distribution on $(0,5000]$. An insurance coverage has a policy limit of 3000.

Calculate the variance of the payment per loss on the coverage.

# Solutions

49.1. Let $X$ be the empirical loss variable. How do $\mathbf{E}[X \wedge 6000]$ and $\mathbf{E}[X \wedge 7000]$ differ?

1. For claims below 6000, the full amount of the claim enters both, so they don't differ.
2. For claims above 7000, $\mathbf{E}[X \wedge 6000]$ includes 6000 and $\mathbf{E}[X \wedge 7000]$ includes 7000.
3. For claims between 6000 and 7000, $\mathbf{E}[X \wedge 6000]$ includes 6000, whereas $\mathbf{E}[X \wedge 7000]$ includes the full amount of the claim.

Since the limited-at-6000 average of 2000 claims, $\mathbf{E}[X \wedge 6000]$, is 1810, the sum of the claims is 2000(1810). To this, we add the differences in categories 2 and 3.

The difference in category 2 is 1000 times the number of claims in this category, or $1000(270) = 270,000$.

The difference in category 3 is that $\mathbf{E}[X \wedge 6000]$ includes $30(6000) = 180,000$ for these 30 claims, whereas $\mathbf{E}[X \wedge 7000]$ includes the full amount of 200,000. The difference is $200,000 - 180,000 = 20,000$.

The answer is therefore

$$
\mathbf{E}[X \wedge 7000] = \frac{2000(1810) + 270,000 + 20,000}{2000} = \boxed{1955} \quad \text{(D)}
$$

49.2. Let $X$ be the original variable, and let $Z = 1.1^7 X$ be the inflated variable. For $Z$, $\theta = 12,500(1.1)^7 = 24,358.96$.

$$
\mathbf{E}[Z \wedge 200,000] = (24,358.96) \left(1 - \left(\frac{24,358.96}{224,358.96}\right)\right) = \boxed{21,714.28} \quad \text{(A)}
$$

49.3.

$$
\mathbf{E}[X_{1993} \wedge 1] = 1 \left(1 - e^{-1}\right) = 0.6321
$$

In 1994, $\theta = 1.05$

$$
\mathbf{E}[X_{1994} \wedge 1] = 1.05 \left(1 - e^{-1/1.05}\right) = 0.6449
$$

$$
\frac{\mathbf{E}[X_{1994} \wedge 1]}{\mathbf{E}[X_{1993} \wedge 1]} - 1 = \boxed{0.0202} \quad \text{(B)}
$$

49.4. Let $X$ be the original loss variable. Let $Y = 1.05^2 X$, be the inflated loss random variable. The parameters of $Y$ are $\alpha = 1$ and $\theta = 1000(1.05^2) = 1102.50$.

Average payment per loss for $X$ is $\mathbf{E}[X \wedge 100,000] = -1000 \ln \left(\frac{1000}{101,000}\right) = 4615.12$

Average payment per loss for $Y$ is $\mathbf{E}[Y \wedge 100,000] = -1102.50 \ln \left(\frac{1102.50}{101,102.50}\right) = 4981.71$

The ratio is $4981.71 / 4615.12 = \boxed{1.07943}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 961 -->

EXERCISE SOLUTIONS FOR LESSON 49
939

49.5. To scale a lognormal random variable by $r$, add $\ln r$ to $\mu$ and do not change $\sigma$. (See Table 2.2.) So in this exercise, parameters of the lognormal after inflation are $\mu = 10 + \ln 1.1 = 10.0953$ and $\sigma = \sqrt{5}$. Let $X$ be the inflated variable. We are being asked to calculate $\mathbf{E}[X \wedge 2,000,000]$. Using the tables,

$$
\mathbf {E} [ X \wedge 2, 0 0 0, 0 0 0 ] = \exp \left(\mu + \frac {\sigma^ {2}}{2}\right) \Phi \left(\frac {\ln 2 , 0 0 0 , 0 0 0 - \mu - \sigma^ {2}}{\sigma}\right) + 2, 0 0 0, 0 0 0 (1 - F (2, 0 0 0, 0 0 0))
$$

Let's compute the three components of this formula.

$$
\exp \left(\mu + \frac {\sigma^ {2}}{2}\right) = \exp \left(1 0 + \ln 1. 1 + \frac {5}{2}\right) = 2 9 5, 1 7 1
$$

$$
\Phi \left(\frac {\ln 2 , 0 0 0 , 0 0 0 - 1 0 - \ln 1 . 1 - 5}{\sqrt {5}}\right) = \Phi (- 0. 2 6) = 0. 3 9 7 4
$$

$$
F (2, 0 0 0, 0 0 0) = \Phi \left(\frac {\ln 2 , 0 0 0 , 0 0 0 - 1 0 - \ln 1 . 1}{\sqrt {5}}\right) = \Phi (1. 9 7) = 0. 9 7 5 6
$$

The answer is

$$
\mathbf {E} [ X \wedge 2, 0 0 0, 0 0 0 ] = 2 9 5, 1 7 1 (0. 3 9 7 4) + 2, 0 0 0, 0 0 0 (1 - 0. 9 7 5 6) = \boxed {1 6 6, 1 0 1} \quad (\mathbf {B})
$$

49.6.

$$
\mathbf {E} [ X \wedge 5 0 0 0 ] = \frac {2 . 5 (1 0 0 0)}{1 . 5} - \frac {1 0 0 0 ^ {2 . 5}}{(1 . 5) 5 0 0 0 ^ {1 . 5}} = \boxed {1 6 0 7. 0 4}
$$

49.7. The formula in the tables cannot be used for $\alpha = 1$, so we integrate the survival function. The survival function must be integrated from 0, even though the support of the random variable starts at 1000.

$$
\begin{array}{l} \mathbf {E} [ X \wedge 3 0 0 0 ] = \int_ {0} ^ {1 0 0 0} S (x) d x + \int_ {1 0 0 0} ^ {3 0 0 0} S (x) d x \\ = \int_ {0} ^ {1 0 0 0} 1 d x + \int_ {1 0 0 0} ^ {3 0 0 0} \frac {1 0 0 0 d x}{x} \\ = 1 0 0 0 + 1 0 0 0 (\ln 3 0 0 0 - \ln 1 0 0 0) = \boxed {2 0 9 8. 6 1} \\ \end{array}
$$

49.8. The average amount paid in the interval $(0, 1000)$ is 500. Split the second interval into $[1000, 1800]$ and $(1800, 2000)$. In $[1000, 1800]$ the average payment is 1400. The payment is 1800 for losses of 1800 and above.

The probability of $(0, 1000)$ is 0.42. The probability of $[1000, 1800]$ is $0.8(0.21) = 0.168$. Therefore,

$$
\mathbf {E} [ X \wedge 1 8 0 0 ] = \frac {1}{1 0 0} (4 2 (5 0 0) + 1 6. 8 (1 4 0 0) + 4 1. 2 (1 8 0 0)) = \boxed {1 1 8 6. 8 0}
$$

49.9. Split the interval [1000, 5000) into [1000, 3000] and (3000, 5000). Average payment in the interval [1000, 3000] is 2000, and $0.5(15) = 7.5$ claims out of 50 are expected in that interval. 25 claims are expected in (0, 1000) and the remaining 17.5 claims are expected to be 3000 or greater. Therefore $\mathbf{E}[X \wedge 3000] = \frac{1}{50} (25(500) + 7.5(2000) + 17.5(3000)) = \boxed{1600}$.

49.10. See Example 49C on page 929 to see how this type of exercise is solved. This exercise is easier, because the limit (1000) is an endpoint of an interval. Each value of the histogram is calculated by dividing the number of observations in the interval by the length of the interval and the total number of observations (100). In the following equation, the common denominator 100 is pulled outside the brackets.

$$
\mathbf {E} \left[ (X \wedge 1 0 0 0) ^ {2} \right] = \frac {1}{(1 0 0) (3)} \left(\frac {6 0 (5 0 0 ^ {3})}{5 0 0} + \frac {3 5 (1 0 0 0 ^ {3} - 5 0 0 ^ {3})}{5 0 0}\right) + \frac {5 (1 0 0 0 ^ {2})}{1 0 0} = \boxed {3 0 4, 1 6 6 \frac {2}{3}}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 962 -->

49. POLICY LIMITS

49.11. See Example 49C on page 929 to see how this type of exercise is solved. Using the same technique,

$$
\mathbf {E} [ X \wedge 8 0 0 ] = \frac {1}{2 0} (8 (4 0 0) + 1 2 (8 0 0)) = 6 4 0
$$

$$
\mathbf {E} \left[ (X \wedge 8 0 0) ^ {2} \right] = \int_ {0} ^ {8 0 0} x ^ {2} f _ {X} (x) d x + \int_ {8 0 0} ^ {\infty} 8 0 0 ^ {2} f _ {X} (x) d x
$$

But

$$
\int_ {8 0 0} ^ {\infty} f _ {X} (x) \mathrm {d} x = 1 - F _ {X} (8 0 0) = \frac {1 2}{2 0}
$$

Since  $\operatorname*{Pr}(X\leq 1000) = 10 / 20 = 0.5$ , the density of  $X$  in  $(0,1000)$  is  $0.5 / 1000 = 0.0005$ , so

$$
\mathbf {E} \left[ (X \wedge 8 0 0) ^ {2} \right] = \frac {0 . 0 0 0 5 (8 0 0 ^ {3})}{3} + \frac {1 2}{2 0} (8 0 0 ^ {2}) = 4 6 9, 3 3 3 \frac {1}{3}
$$

$$
\operatorname {V a r} (X \wedge 8 0 0) = 4 6 9 3 3 3 \frac {1}{3} - 6 4 0 ^ {2} = \boxed {5 9, 7 3 3 \frac {1}{3}}
$$

However, an easier method is available here, using conditional variance and the Bernoulli shortcut. The variance of  $X \wedge 800$  is conditioned on  $I$ , the indicator variable for whether the loss is less than 800:

$$
\operatorname {V a r} (X \wedge 8 0 0) = \mathbf {E} [ \operatorname {V a r} (X \wedge 8 0 0 \mid I) ] + \operatorname {V a r} (\mathbf {E} [ X \wedge 8 0 0 \mid I ])
$$

If the loss is greater than 800, then  $\mathbf{E}[X\wedge 800] = 800$  and  $\mathrm{Var}(X\wedge 800) = 0$ . If the loss is less than 800, then it is uniformly distributed on  $(0,800)$  with mean 400 and variance  $800^2 /12$ , since in general the variance of a uniform random variable on  $(0,a)$  is  $a^2 /12$ . The probability of  $X < 800$  is  $8 / 20 = 0.4$ . So

$$
\mathbf {E} [ \operatorname {V a r} (X \wedge 8 0 0 \mid I) ] = \mathbf {E} [ 8 0 0 ^ {2} / 1 2, 0 ] = 0. 4 (8 0 0 ^ {2} / 1 2) = 2 1, 3 3 3 \frac {1}{3}
$$

For the variance of the expectations, use the Bernoulli shortcut.

$$
\operatorname {V a r} (\mathbf {E} [ X \wedge 8 0 0 \mid I ]) = \operatorname {V a r} (4 0 0, 8 0 0) = (0. 4) (0. 6) (4 0 0 ^ {2}) = 3 8, 4 0 0
$$

Therefore,  $\operatorname{Var}(X \wedge 800) = 21,333\frac{1}{3} + 38,400 = \boxed{59,733\frac{1}{3}}$ .

49.12.

$$
\frac {1 6 \left(\frac {7}{6}\right) + 1 0 \left(\frac {5}{3}\right) + 1 4 (2)}{4 0} = \frac {6 3 \frac {1}{3}}{4 0} = \frac {1 9}{1 2} \quad (\mathbf {D})
$$

49.13. We sum up the losses bounded by 15,000, then divide by the number of losses (100). For the first four intervals, the sum of losses is given. For the interval  $(15,000,\infty)$ , since the losses are bounded by 15,000, the sum of the ten bounded losses is  $10(15,000) = 150,000$ . The answer is

$$
\frac {3 8 , 0 6 5 + 6 3 , 8 1 6 + 9 6 , 4 4 7 + 1 3 7 , 5 9 5 + 1 5 0 , 0 0 0}{1 0 0} = \boxed {4 8 5 9. 2 3}
$$

Since the sum of the losses is given, a faster way to perform the calculation is to start with the sum, subtract the losses above 15,000, and then add 150,000:

$$
\frac {6 6 7 , 7 5 4 - 3 3 1 , 8 3 1 + 1 5 0 , 0 0 0}{1 0 0} = \boxed {4 8 5 9. 2 3}
$$

49.14. The histogram is  $\frac{30}{(25)(90)}$  in  $(0,25]$ ,  $\frac{32}{(25)(90)}$  in  $(25,50]$ ,  $\frac{20}{(50)(90)}$  in  $(50,100]$ , and  $\frac{8}{(100)(90)}$  in  $(100,200]$ . In each interval,  $x^2$  integrates to  $(c_i^3 - c_{i-1}^3)/3$  for interval  $(c_{i-1}, c_i)$ . So

$$
\begin{array}{l} \mathbf {E} [ X ^ {2} ] = \frac {1}{(3) (9 0)} \left(\frac {(3 0) (2 5 ^ {3})}{2 5} + \frac {(3 2) (5 0 ^ {3} - 2 5 ^ {3})}{2 5} + \frac {(2 0) (1 0 0 ^ {3} - 5 0 ^ {3})}{5 0} + \frac {(8) (2 0 0 ^ {3} - 1 0 0 ^ {3})}{1 0 0}\right) \\ = \frac {1}{2 7 0} (1 8, 7 5 0 + 1 4 0, 0 0 0 + 3 5 0, 0 0 0 + 5 6 0, 0 0 0) = \boxed {3 9 5 8 \frac {1}{3}} \quad (\mathbf {E}) \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 963 -->

EXERCISE SOLUTIONS FOR LESSON 49
941

49.15. Total number of claims is $30 + 36 + 18 + 16 = 100$, so the probabilities of the intervals are 0.3, 0.36, 0.18, 0.16. Break (200, 400] up into (200, 350] and (350, 400]; the probability of (200, 350] is $0.75(0.16) = 0.12$.

For the four intervals up to 350, we calculate the second moment as the probability of the interval times the second moment of the uniform distribution within the interval.

$$
\begin{array}{l}
0.3(50^{2}) + 0.36 \frac{100^{3} - 50^{3}}{100 - 50} + 0.18 \frac{200^{3} - 100^{3}}{200 - 100} + 0.12 \frac{350^{3} - 200^{3}}{350 - 200} = 47,550 \\
\frac{47,550}{3} = 15,850
\end{array}
$$

To this we add the probability of being above 350 times $350^{2}$, since in this interval the minimum of $X$ and 350 is 350.

$$
15,850 + 0.04(350^{2}) = \boxed{20,750} \quad (\mathbf{E})
$$

49.16. The computation is shortened by noticing that the summands for calculating the two expected values differ only in the interval (150, 200]. We'll only calculate the summands in this interval, not the full expected value. For $\mathbf{E}[X^2]$, the summand in this interval is

$$
\frac{1}{3(74)} \left(\frac{6(200^{3} - 150^{3})}{100}\right) = \frac{277,500}{222} = 1250
$$

whereas for $\mathbf{E}[(X\wedge 150)^2]$ the summand in this interval is

$$
\frac{6}{(74)(100)} \int_{150}^{200} 150^{2} \mathrm{d}x = \frac{6}{7400} (150^{2})(50) = 912.16
$$

The difference is $1250 - 912.16 = \boxed{337.84}$. (C)

49.17. Limited expected value is additive, so the LEV of a mixture is the weighted average of the LEV's of the components. You can also integrate if you wish.

The distribution is an 80/20 mixture of exponentials with $\theta = 50$ and 1000. The limited expected values are

$$
50 \left(1 - e^{-1000/50}\right) = 50
$$

and

$$
1000 \left(1 - e^{-1000/1000}\right) = 632.12.
$$

The answer is $0.8(50) + 0.2(632.12) = \boxed{166.42}$. (C)

49.18. Use the formulas for the limited expected value of a two-parameter Pareto given in the Loss Models appendix. The limited expected value of the mixture is the weighted average of the two limited expected values of the components.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 3000] = 0.5(1000(1 - 1000/4000)) + 0.5(-2000 \ln(2000/5000)) \\
= 375 - 1000 \ln 0.4 = \boxed{1291.29}
\end{array}
$$

49.19. This can be done using the definition of $\mathbf{E}[X\wedge a]$ or equation (49.6). First we will use the definition. In the following, we will assume $a$ is between 5 and 10. If the result is not in this range, we would have to adjust the integrals.

$$
\begin{array}{l}
2 \mathbf{E}[X \wedge a] = \frac{1}{10} \int_{0}^{a} x \, \mathrm{d}x + \frac{1}{10} a(10 - a) + \frac{1}{8} \int_{5}^{a} x \, \mathrm{d}x + \frac{1}{8} a(13 - a) \\
= \frac{a^{2}}{20} + \frac{1}{10}(10a - a^{2}) + \frac{a^{2}}{16} - \frac{25}{16} + \frac{13}{8}a - \frac{a^{2}}{8} \\
= -a^{2}\left(\frac{1}{20} + \frac{1}{16}\right) + \frac{21}{8}a - \frac{25}{16} = 2(6.11875)
\end{array}
$$

We will multiply through by 80 to clear the denominators.

$$
9a^{2} - 210a + 1104 = 0
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 964 -->

49. POLICY LIMITS

$$
a = \frac {210 \pm \sqrt{210^2 - 4(9)(1104)}}{18} = \boxed{8}, 15\frac{1}{3}
$$

The second solution $15\frac{1}{3}$ is rejected because it isn't in the range [5, 10]. The limited expected value at $15\frac{1}{3}$ is the full expected value which is 7, not 6.11875.

If using equation (49.6), you must be careful to integrate $S(x)$ from zero, not from 5, even though the second distribution in the mixture has support starting at 5. Thus you get

$$
\begin{array}{l}
\frac{1}{20} \int_{0}^{a} (10 - x) \, dx + \frac{1}{2} \int_{0}^{5} 1 \, dx + \frac{1}{16} \int_{5}^{a} (13 - x) \, dx = 6.11875 \\
\frac{1}{40} (100 - (10 - a)^2) + 2.5 + \frac{1}{32} ((13 - 5)^2 - (13 - a)^2) = 6.11875 \\
\frac{1}{40} (20a - a^2) + 2.5 + \frac{1}{32} (-105 + 26a - a^2) = 6.11875 \\
\end{array}
$$

Gathering terms

$$
- \frac{9}{160} a^2 + \frac{21}{16} a - \frac{25}{32} = 6.11875
$$

Multiplying by 160

$$
-9a^2 + 210a - 1104 = 0
$$

which is the same quadratic as above.

49.20. For losses less than 400,000, the insurance pays 3/4 of the loss. For losses greater than 400,000, the insurance pays 300,000. Thus the payment is $0.75 \, \mathrm{E}[X \wedge 400,000]$. The density function is that of a two-parameter Pareto($a = 3, \theta = 500,000$) up to 500,000, so we can use the tables to evaluation $\mathrm{E}[X \wedge 400,000]$.

$$
\mathrm{E}[X \wedge 400,000] = \frac{500,000}{2} \left(1 - \left(\frac{500,000}{900,000}\right)^2\right) = 172,839.5
$$

The expected payment is $0.75(172,839.5) = \boxed{129,630}$.

49.21. The original $\theta = 1$ and the inflated $\theta' = 1.1$. Then

$$
\begin{array}{l}
\mathrm{E}[X \wedge 1] = 1(1 - e^{-1/1}) = 0.6321 \\
\mathrm{E}[X' \wedge 1] = 1.1(1 - e^{-1/1.1}) = 0.6568 \\
\frac{0.6568}{0.6321} - 1 = \boxed{0.0391} \quad \text{(C)}
\end{array}
$$

49.22. Before inflation, expected claim size is

$$
\mathrm{E}[X \wedge 10,000] = 500 - \frac{1,000,000}{10,000} = 400
$$

After inflation, letting the loss variable be $X'$,

$$
\mathrm{E}[X' \wedge 10,000] = 1.25 \, \mathrm{E}\left[ X \wedge \frac{10,000}{1.25} \right] = 1.25 \left(500 - \frac{1,000,000}{8000}\right) = 468.75
$$

The ratio is $468.75 / 400 = \boxed{1.171875}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 965 -->

QUIZ SOLUTIONS FOR LESSON 49

49.23. This could be worked out from first principles, but let's instead work it out as a mixture. Let $X$ be the random variable for loss and $Y$ the payment random variable. Then $Y$ is a mixture of a uniform random variable on $(0, 3000]$ with weight 0.6 and the constant 3000 with weight 0.4. The expected value of $Y$ is

$$
\mathbf {E} [ Y ] = 0. 6 (1 5 0 0) + 0. 4 (3 0 0 0) = 2 1 0 0
$$

The second moment of a uniform distribution on $(0, u]$ is $u^2 / 3$. The second moment of $Y$ is

$$
\mathbf {E} [ Y ^ {2} ] = 0. 6 \left(\frac {3 0 0 0 ^ {2}}{3}\right) + 0. 4 (3 0 0 0 ^ {2}) = 5, 4 0 0, 0 0 0
$$

The variance of $Y$ is

$$
\operatorname {V a r} (Y) = 5, 4 0 0, 0 0 0 - 2 1 0 0 ^ {2} = \boxed {9 9 0, 0 0 0}
$$

## Quiz Solutions

49-1. The tables say

$$
\mathbf {E} [ X \wedge x ] = \theta (1 - e ^ {- x / \theta})
$$

so

$$
\mathbf {E} [ X \wedge 8 0 ] = 1 0 0 (1 - e ^ {- 8 0 / 1 0 0}) = \boxed {5 5. 0 7}
$$

49-2. Conditional variance will be easy to use, since there are only two possibilities: loss size below 1000 and loss size greater than 1000. Let $I$ be the condition of whether the loss is below or above 1000.

$$
\begin{array}{l} \operatorname {V a r} (X \wedge 1 0 0 0) = \mathbf {E} [ \operatorname {V a r} (X \wedge 1 0 0 0 \mid I) ] + \operatorname {V a r} (\mathbf {E} [ X \wedge 1 0 0 0 \mid I ]) \\ = \mathbf {E} [ 1 0 0 0 ^ {2} / 1 2, 0 ] + \operatorname {V a r} (5 0 0, 1 0 0 0) \\ \end{array}
$$

The expected value of the variances is $0.46(1000^2 / 12) = 38,333\frac{1}{3}$. The variance of the expected values, by the Bernoulli shortcut, is $(0.46)(0.54)(1000 - 500)^2 = 62,100$. The overall variance is

$$
\operatorname {V a r} (X \wedge 1 0 0 0) = 3 8, 3 3 3 \frac {1}{3} + 6 2, 1 0 0 = \boxed {1 0 0, 4 3 3 \frac {1}{3}}
$$

![img-3.jpeg](_assets/Lesson 49 - Policy Limits/p965-i0-img-3.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 966 -->

^{}[]
