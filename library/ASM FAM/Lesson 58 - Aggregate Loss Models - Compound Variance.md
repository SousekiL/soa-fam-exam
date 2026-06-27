<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 58 Aggregate Loss Models: Compound Variance -->



<!-- page 1113 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 58

## Aggregate Loss Models: Compound Variance

Reading: Loss Models Fifth Edition 9.1–9.3.1, 9.3.3, 9.8.1

## 58.1 Introduction

Aggregate losses are the total losses paid by an insurance for a defined set of insureds in one period, say a year. They are the sum of the individual losses for the year.

We do not model aggregate losses directly. Rather, we model frequency and severity separately, and then put them together. Modeling frequency and severity separately has the following seven advantages, listed in the textbook:

1. Modeling frequency separately makes it easy to adjust the distribution for growth in business.
2. Modeling severity separately makes it easy to adjust the distribution for inflation.
3. Modeling severity separately allows handling per-policy deductibles and limits.
4. Adjustments to frequency due to deductibles are better understood.
5. Data from different deductibles and limits can be combined.
6. Reinsurance premiums are easier to calculate.
7. Source of heavy tail in aggregate distribution (frequency or severity) can be identified.

For some of these advantages, appropriate **frequency** and **severity distributions** are needed. Severity distributions should be **scale families** in order to obtain advantage #2. Frequency distributions should be infinitely divisible to obtain advantage #1; for example, if business grows 10%, the expected claim counts should also grow 10%. Infinite divisibility is also needed to be able to model any time period; expected claims over a month should be 1/12 of expected claims over a year (assuming no seasonality).

We will consider two ways to combine frequency and severity into aggregate loss. One way is to only consider the number of claims and the size of each claim. In other words, the size of the group is only relevant to the extent it affects the number of claims. In this model, aggregate losses $S$ can be expressed as:

$$
S = \sum_{i=1}^{N} X_i
$$

where $N$ is the number of claims and $X_i$ is the size of each claim. We make the following assumptions:

1. $X_i$'s are independent identically distributed random variables. In other words, every claim size has the same probability distribution and is independent of any other claim size.
2. $X_i$'s are independent of $N$. The claim counts are independent of the claim sizes.



<!-- page 1114 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

This model is called the collective risk model. $S$ is a compound distribution: a distribution formed by summing up a random number of identical random variables. For a compound distribution, $N$ is called the primary distribution and $X$ is called the secondary distribution.

The alternative is to let $n$ be the number of insureds in the group, and let $X_{i}$ be the aggregate claims of each individual member. We assume

1. $X_{i}$'s are independent, but not necessarily identically distributed random variables. Different insureds could have different distributions of aggregate losses. Typically, $\operatorname{Pr}(X_i = 0) > 0$, since an insured may not submit any claims. This is unlike the collective risk model where $X_{i}$ is a claim and therefore not equal to 0.
2. There is no random variable $N$. Instead, $n$ is a fixed number, the size of the group.

The equation for aggregate losses is then

$$
S = \sum_{i=1}^{n} X_i
$$

This model is called the individual risk model.

For certain severity distributions, the individual risk model's aggregate losses have a familiar parametric distribution. For example, if the $X_i$'s are all exponential with the same $\theta$, then $S$ has a gamma distribution with parameters $n$ and $\theta$. Calculating the distribution function for the aggregate distribution in a collective risk model, on the other hand, is difficult. An alternative is to use an approximating distribution. In order to do so, we need the mean and variance of the aggregate loss distribution. We proceed to discuss how to calculate them.

# 58.2 Compound variance

This topic appears frequently on exams, and it's easy.

Assume we have a collective risk model. We assume that aggregate losses have a compound distribution, with frequency being the primary distribution and severity being the secondary distribution. Let $N$ be the frequency random variable, $X$ the severity random variable, and $S$ the aggregate loss random variable, so $S = \sum_{n=1}^{N} X_n$. Assume the $X_n$'s are identically distributed and independent of each other and of $N$. Then we have the following formulas for the moments of $S$:

$$
\mathbf{E}[S] = \mathbf{E}[N] \mathbf{E}[X] \tag{58.1}
$$

$$
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 \tag{58.2}
$$

$$
\mathbf{E}\left[(S - \mathbf{E}[S])^3\right] = \mathbf{E}[N] \mathbf{E}\left[(X - \mathbf{E}[X])^3\right] + 3 \operatorname{Var}(N) \mathbf{E}[X] \operatorname{Var}(X) + \mathbf{E}\left[(N - \mathbf{E}(N))^3\right] \mathbf{E}[X]^3 \tag{58.3}
$$

Equation (58.2) is important, so let's repeat it:

$$
\begin{array}{c}
\text{Compound Variance Formula} \\
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2
\end{array} \tag{58.2}
$$

A proof of equation (58.2) is given in a sidebar.

For a compound Poisson distribution, one where the primary distribution is Poisson with parameter $\lambda$, the compound variance formula reduces to

$$
\begin{array}{c}
\text{Compound Variance Formula for Poisson Primary} \\
\operatorname{Var}(S) = \lambda \mathbf{E}[X^2]
\end{array} \tag{58.4}
$$

Equation (58.3), which enables calculating skewness, is unlikely to be required on an exam, especially since the formulas for the third moments of discrete distributions are not in the Loss Models appendix.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1115 -->

58.2. COMPOUND VARIANCE

# Derivation of Compound Variance Formula from Conditional Variance Formula

Condition $S$ on the number of claims $N$. By equation (4.1), the conditional variance formula

$$
\operatorname{Var}(S) = \mathbf{E}_N \left[ \operatorname{Var}_S(S \mid N) \right] + \operatorname{Var}_N \left( \mathbf{E}_S[S \mid N] \right) = \mathbf{E}_N \left[ \operatorname{Var} \left( \sum_{i=1}^N X_i \mid N \right) \right] + \operatorname{Var}_N \left( \mathbf{E} \left[ \sum_{i=1}^N X_i \mid N \right] \right)
$$

By mutual independence of $X_i$, we can calculate the variance of the sum as the sum of the variances. We can always calculate the expected value of the sum as the sum of the expected values. We will drop the subscript on $X$ since they are identically distributed. We will drop the condition on $N$, since the $X_i$'s are independent of $N$.

$$
\begin{array}{l}
\mathbf{E}_N \left[ \operatorname{Var} \left( \sum_{i=1}^N X_i \mid N \right) \right] + \operatorname{Var}_N \left( \mathbf{E} \left[ \sum_{i=1}^N X_i \mid N \right] \right) = \mathbf{E}_N \left[ \sum_{i=1}^N \operatorname{Var}(X) \right] + \operatorname{Var}_N \left( \sum_{i=1}^N \mathbf{E}[X] \right) \\
= \mathbf{E}_N [N \operatorname{Var}(X)] + \operatorname{Var}_N (N \mathbf{E}[X])
\end{array}
$$

Since $\operatorname{Var}(X)$ and $\mathbf{E}[X]$ are constants, they can be factored from the expression. When factoring a constant from variance, it gets squared.

$$
\mathbf{E}_N [N \operatorname{Var}(X)] + \operatorname{Var}_N (N \mathbf{E}[X]) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2
$$

We're done.

EXAMPLE 58A For a group of 100 insureds, the number of losses per insured follows a negative binomial distribution with $r = 3$, $\beta = 0.01$. Claim sizes follow an inverse gamma distribution with $\alpha = 6$, $\theta = 1000$. The number of losses is independent of claim sizes, and claim sizes are independent of each other.

Determine the mean and variance of aggregate losses.

SOLUTION: To model frequency of losses on 100 insureds, we will use a negative binomial with $r = 300$, $\beta = 0.01$. This is not strictly necessary; an alternative would be to calculate the mean and variance for one insured, and then multiply them by 100. We have

$$
\mathbf{E}[N] = r\beta = 300(0.01) = 3
$$

$$
\operatorname{Var}(N) = r\beta(1 + \beta) = 300(0.01)(1.01) = 3.03
$$

$$
\mathbf{E}[X] = \frac{\theta}{\alpha - 1} = \frac{1000}{5} = 200
$$

$$
\mathbf{E}[X^2] = \frac{\theta^2}{(\alpha - 1)(\alpha - 2)} = \frac{1000^2}{(5)(4)} = 50,000
$$

$$
\operatorname{Var}(X) = 50,000 - 200^2 = 10,000
$$

$$
\mathbf{E}[S] = \mathbf{E}[N] \mathbf{E}[X] = (3)(200) = \boxed{600}
$$

$$
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 = (3)(10,000) + (3.03)(200^2) = \boxed{151,200}
$$

In Lesson 54, we mentioned that we can sometimes use the compound variance formula to calculate the variance of a coverage with a deductible. To use it, we set the frequency random variable to be Bernoulli with probability equal to the probability of a claim being greater than 0, and the severity random variable is the loss variable left-shifted and truncated by the deductible, or the payment amount for nonzero payments. This method is especially useful if severity is exponential, since left shifting has no effect on the memoryless exponential distribution or its variance.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1116 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

EXAMPLE 58B [Repeat of Example 54B] The loss severity random variable follows an exponential distribution with mean 1000. A coverage for this loss has a deductible of 500.

Calculate the variance of the payment per loss random variable.

SOLUTION: Let $X$ be the loss random variable and $Y^L$ the payment per loss random variable. Also let $p = \operatorname{Pr}(X > 500)$. Then $Y^L$ is a compound distribution with primary Bernoulli with parameter $p$ and secondary exponential with mean 1000, since the excess payment per payment is exponential with mean 1000. The variance of $Y^L$ is therefore

$$
\operatorname{Var}(Y^L) = p \operatorname{Var}(X) + p(1 - p) \mathbf{E}[X]^2 = e^{-0.5}(1000^2) + e^{-0.5} (1 - e^{-0.5}) (1000^2) = \boxed{845,182}
$$

The compound variance formula can only be used when $N$ and $X_i$ are independent. If $N \mid \theta$ and $X \mid \theta$ are conditionally independent, then they are probably not unconditionally independent. However, the compound variance formula may be used on $N \mid \theta$ and $X \mid \theta$ to evaluate $\operatorname{Var}(S \mid \theta)$, and then the conditional variance formula can be used to evaluate $\operatorname{Var}(S)$. The next example illustrates this.

EXAMPLE 58C You are given:

i) Claim counts, $N$, follow a Poisson distribution with mean 2.
ii) Claim sizes, $X$, are exponential with mean $\theta$, and are independent given $\theta$.
iii) $\theta$ varies by insured, and is uniform on [0, 12].
iv) Claims counts and claim sizes are independent given $\theta$.

Calculate the variance of aggregate losses.

WRONG ANSWER:

$$
\begin{array}{l}
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 \\
= 2 (\operatorname{Var}(X) + \mathbf{E}[X]^2) \\
\mathbf{E}[X] = \mathbf{E}[\mathbf{E}[X \mid \theta]] = 6 \\
\operatorname{Var}(X) = \mathbf{E}[\operatorname{Var}(X \mid \theta)] + \operatorname{Var}(\mathbf{E}[X \mid \theta]) \\
= \mathbf{E}[\theta^2] + \operatorname{Var}(\theta) \\
= \frac{12^2}{3} + \frac{12^2}{12} \quad \text{because for a uniform distribution, the second moment is the range squared over 3 and the variance is the range squared over 12} \\
= 60 \\
\end{array}
$$

Everything above is correct except for the first line. That formula may not be used, since $X$ is only independent of $N$ given $\theta$.

The correct answer is

SOLUTION: First use the conditional variance formula.

$$
\begin{array}{l}
\operatorname{Var}(S) = \mathbf{E}[\operatorname{Var}(S \mid \theta)] + \operatorname{Var}(\mathbf{E}[S \mid \theta]) \\
\mathbf{E}[S \mid \theta] = 2\theta \\
\operatorname{Var}(S \mid \theta) = \mathbf{E}[N \mid \theta] \operatorname{Var}(X \mid \theta) + \operatorname{Var}(N \mid \theta) \mathbf{E}[X \mid \theta]^2 \\
\end{array}
$$

This is the right place to use the compound variance formula.

$$
\begin{array}{l}
= 2\theta^2 + 2\theta^2 = 4\theta^2 \\
\operatorname{Var}(S) = \mathbf{E}[4\theta^2] + \operatorname{Var}(2\theta) \\
= 4\left(\frac{12^2}{3}\right) + 4\left(\frac{12^2}{12}\right) \\
= \boxed{240} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1117 -->

EXERCISES FOR LESSON 58
1095

!![img-0.jpeg](_assets/Lesson 58 - Aggregate Loss Models - Compound Variance/p1117-i0-img-0.jpeg)

Quit 58-1 The number of losses on an automobile comprehensive coverage has the following distribution:

|  Number of losses | Probability  |
| --- | --- |
|  0 | 0.4  |
|  1 | 0.3  |
|  2 | 0.2  |
|  3 | 0.1  |

Loss sizes follow a Pareto distribution with parameters $\alpha = 5$ and $\theta = 1200$ and are independent of loss counts and of each other.

Calculate the variance of aggregate losses.

# Exercises

58.1. [CAS3-S05:7] An insurance company pays claims at a Poisson rate of 2,000 per year. Claims are divided into three categories: "minor", "major", and "severe", with payments amounts of $1,000, $5,000, and $10,000, respectively. The proportion of "minor" claims is 50%. The total expected claim payments per year is $7,000,000.

Determine the proportion of claims that are "severe".

(A) Less than 11%
(B) At least 11%, but less than 12%
(C) At least 12%, but less than 13%
(D) At least 13%, but less than 14%
(E) At least 14%

58.2. The number of claims on a homeowner's policy has a binomial distribution with parameters $m = 3$ and $q$. The parameter $q$ varies by policyholder and has a uniform distribution on $[0, \frac{1}{2}]$.

Calculate the probability of no claims for a policy.

58.3. The number of claims on an insurance policy has a Poisson distribution with mean $\lambda$. $\lambda$ varies by insured according to a uniform distribution on $[0, 3]$.

Calculate the probability of 2 or more claims for a policy.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 1118 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.4. [4B-S99:8] You are given the following:

i) Each loss event is either an aircraft loss or a marine loss.
ii) The number of aircraft losses has a Poisson distribution with a mean of 0.1 per year. Each loss is always 10,000,000.
iii) The number of marine losses has a Poisson distribution with a mean of 0.2 per year. Each loss is always 20,000,000.
iv) Aircraft losses occur independently of marine losses.
v) From the first two events each year, the insurer pays the portion of the combined losses that exceeds 10,000,000.

Determine the insurer's expected annual payments.

(A) Less than 1,300,000
(B) At least 1,300,000, but less than 1,800,000
(C) At least 1,800,000, but less than 2,300,000
(D) At least 2,300,000, but less than 2,800,000
(E) At least 2,800,000

58.5. [M-S05:31, FAM-S Sample Question #44] The repair costs for boats in a marina have the following characteristics:

|  Boat type | Number of boats | Probability that repair is needed | Mean of repair cost given a repair | Variance of repair cost given a repair  |
| --- | --- | --- | --- | --- |
|  Power boats | 100 | 0.3 | 300 | 10,000  |
|  Sailboats | 300 | 0.1 | 1000 | 400,000  |
|  Luxury yachts | 50 | 0.6 | 5000 | 2,000,000  |

At most one repair is required per boat each year.

The marina budgets an amount,  $Y$ , equal to the aggregate mean repair costs plus the standard deviation of the aggregate repair costs.

Calculate  $Y$

(A) 200,000

(B) 210,000

(C) 220,000

(D) 230,000

(E) 240,000

58.6. [SOA3-F04:32] Bob is a carnival operator of a game in which a player receives a prize worth  $W = 2^{N}$  if the player has  $N$  successes,  $N = 0, 1, 2, 3, \ldots$ . Bob models the probability of success for a player as follows:

i)  $N$  has a Poisson distribution with mean  $\Lambda$ .
ii)  $\Lambda$  has a uniform distribution on the interval  $(0,4)$ .

Calculate  $\mathbf{E}[W]$

(A) 5

(B) 7

(C) 9

(D) 11

(E) 13

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1119 -->

EXERCISES FOR LESSON 58
1097

58.7. [151-81-96:15] (2 points) An insurer issues a portfolio of 100 automobile insurance policies. Of these 100 policies, one-half have a deductible of 10 and the other half have a deductible of zero. The insurance policy pays the amount of damage in excess of the deductible subject to a maximum of 125 per accident.

Assume:

i) the number of automobile accidents per year per policy has a Poisson distribution with mean 0.03; and
ii) given that an accident occurs, the amount of vehicle damage has the distribution:

|  x | Pr(X = x)  |
| --- | --- |
|  30 | 1/3  |
|  150 | 1/3  |
|  200 | 1/3  |

Compute the total amount of claims the insurer expects to pay in a single year.

(A) 270
(B) 275
(C) 280
(D) 285
(E) 290

58.8. [4B-S92:31] (2 points) You are given that $N$ and $X$ are independent random variables where:

$N$ is the number of claims, and has a binomial distribution with parameters $m = 3$ and $q = \frac{1}{6}$.

$X$ is the size of claim and has the following distribution:

$$
\Pr (X = 100) = 2/3 \quad \Pr (X = 1100) = 1/6 \quad \Pr (X = 2100) = 1/6
$$

Determine the coefficient of variation of the aggregate loss distribution.

(A) Less than 1.5
(B) At least 1.5, but less than 2.5
(C) At least 2.5, but less than 3.5
(D) At least 3.5, but less than 4.5
(E) At least 4.5

58.9. [M-F05:39] For an insurance portfolio:

i) The number of claims has the probability distribution

|  n | p_{n}  |
| --- | --- |
|  0 | 0.1  |
|  1 | 0.4  |
|  2 | 0.3  |
|  3 | 0.2  |

ii) Each claim amount has a Poisson distribution with mean 3; and
iii) The number of claims and claim amounts are mutually independent.

Calculate the variance of aggregate claims.

(A) 4.8
(B) 6.4
(C) 8.0
(D) 10.2
(E) 12.4

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1120 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.10. [151-81-96:4] (1 point) For an insurance portfolio:

i) The number of claims has the probability distribution

|  n | Pr(N = n)  |
| --- | --- |
|  0 | 0.4  |
|  1 | 0.3  |
|  2 | 0.2  |
|  3 | 0.1  |

ii) Each claim amount has a Poisson distribution with mean 4
iii) The number of claims and claim amounts are mutually independent.

Determine the variance of aggregate claims.

(A) 8

(B) 12

(C) 16

(D) 20

(E) 24

58.11. [151-82-98:13] (2 points) For aggregate claims $S = \sum_{i=1}^{N} X_i$, you are given:

i) $X_{i}$ has distribution

|  x | Pr(X = x)  |
| --- | --- |
|  1 | p  |
|  2 | 1 - p  |

ii) $\Lambda$ is a Poisson random variable with parameter $\frac{1}{p}$;
iii) given $\Lambda = \lambda, N$ is Poisson with parameter $\lambda$;
iv) the number of claims and claim amounts are mutually independent; and
v) $\operatorname{Var}(S) = \frac{19}{2}$.

Determine $p$

(A) $1 / 6$

(B) $1 / 5$

(C) $1 / 4$

(D) $1 / 3$

(E) $1 / 2$

58.12. [4B-S90:43] (2 points) You are given:

i) $N$ is a random variable for the claim count with $\operatorname{Pr}(N = 4) = \frac{1}{4}$, $\operatorname{Pr}(N = 5) = \frac{1}{2}$, and $\operatorname{Pr}(N = 6) = \frac{1}{4}$.
ii) $X$ is a random variable for claim severity with probability density function $f(x) = 3 \cdot x^{-4}$ for $1 \leq x < \infty$.

Determine the coefficient of variation, $R$, of the aggregate loss distribution, assuming that claim severity and frequency are independent.

(A) $R < 0.35$
(B) $0.35 \leq R < 0.50$
(C) $0.50 \leq R < 0.65$
(D) $0.65 \leq R < 0.70$
(E) $0.70 \leq R$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1121 -->

EXERCISES FOR LESSON 58
1099

58.13. [151-82-93:7] (2 points) For an insured, $Y$ is the total time spent in the hospital in a year. The distribution of the number of hospital admissions in a year is:

|  Number of Admissions | Probability  |
| --- | --- |
|  0 | 0.60  |
|  1 | 0.30  |
|  2 | 0.10  |

The distribution of the length of stay for each admission is gamma with $\alpha = 1$ and $\theta = 5$.

Determine the variance of $Y$.

(A) 20
(B) 24
(C) 28
(D) 32
(E) 36

58.14. For an auto bodily injury coverage, the number of accidents each year has a binomial distribution with parameters $m = 5$, $q = 0.02$. The number of people injured per accident has the following distribution:

$$
\begin{array}{l}
P(0) = 0.7 \\
P(1) = 0.2 \\
P(2) = 0.1 \\
\end{array}
$$

The number of people injured in an accident is independent of the number of accidents.

The loss size for each person injured has a lognormal distribution with parameters $\mu = 10$, $\sigma = 2$. Loss size is independent of number of people injured.

Calculate the variance in aggregate losses for a year.

58.15. [4-F02:36, FAM-S Sample Question #10] You are given:

|  Number of Claims | Probability | Claim Size | Probability  |
| --- | --- | --- | --- |
|  0 | 1/5 |  |   |
|  1 | 3/5 | 25 | 1/3  |
|   |   |  150 | 2/3  |
|  2 | 1/5 | 50 | 2/3  |
|   |   |  200 | 1/3  |

Claim sizes are independent.

Determine the variance of the aggregate loss.

(A) 4,050
(B) 8,100
(C) 10,500
(D) 12,510
(E) 15,612

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1122 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.16. [3-S00:19] An insurance company sold 300 fire insurance policies as follows:

|  Number of Policies | Policy Maximum | Probability of Claims Per Policy  |
| --- | --- | --- |
|  100 | 400 | 0.05  |
|  200 | 300 | 0.06  |

You are given:

i) The claim amount for each policy is uniformly distributed between 0 and the policy maximum.
ii) The probability of more than one claim per policy is 0.
iii) Claim occurrences are independent.

Calculate the variance of the aggregate claims.

(A) 150,000

(B) 300,000

(C) 450,000

(D) 600,000

(E) 750,000

58.17. [3-F00:8, FAM-S Sample Question #32] The number of claims, $N$, made on an insurance portfolio follows the following distribution:

|  n | Pr(N = n)  |
| --- | --- |
|  0 | 0.7  |
|  2 | 0.2  |
|  3 | 0.1  |

If a claim occurs, the benefit is 0 or 10 with probability 0.8 and 0.2, respectively.

The number of claims and the benefit for each claim are independent.

Calculate the probability that aggregate benefits will exceed expected benefits by more than 2 standard deviations.

(A) 0.02

(B) 0.05

(C) 0.07

(D) 0.09

(E) 0.12

58.18. [3-S01:29] You are the producer of a television quiz show that gives cash prizes. The number of prizes, $N$, and the prize amounts, $X$, have the following distributions:

|  n | Pr(N = n) | x | Pr(X = x)  |
| --- | --- | --- | --- |
|  1 | 0.8 | 0 | 0.2  |
|  2 | 0.2 | 100 | 0.7  |
|   |  | 1000 | 0.1  |

Your budget for prizes equals the expected prizes plus the standard deviation of prizes.

Calculate your budget.

(A) 306

(B) 316

(C) 416

(D) 510

(E) 518

58.19. [3-S01:36] The number of accidents follows a Poisson distribution with mean 12. Each accident generates 1, 2, or 3 claimants with probabilities $\frac{1}{2}, \frac{1}{3}, \frac{1}{6}$, respectively.

Calculate the variance in the total number of claimants.

(A) 20

(B) 25

(C) 30

(D) 35

(E) 40

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1123 -->

EXERCISES FOR LESSON 58
1101

58.20. [CAS3-F04:31] The mean annual number of claims is 103 for a group of 10,000 insureds. The individual losses have an observed mean and standard deviation of 6,382 and 1,781, respectively. The standard deviation of the aggregate claims is 22,874.

Calculate the standard deviation for the annual number of claims.

(A) 1.47
(B) 2.17
(C) 4.72
(D) 21.73
(E) 47.23

58.21. [CAS3-S05:8] An insurance company increases per claim deductible of all automobile policies from $300 to $500. The mean payment and standard deviation of claim severity are shown below.

|  Deductible | Mean Payment | Standard Deviation  |
| --- | --- | --- |
|  $300 | 1,000 | 256  |
|  $500 | 1,500 | 678  |

The claims frequency is Poisson distributed both before and after the change in deductible. The probability of no claim increases by 30%, and the probability of having exactly one claim decreases by 10%.

Calculate the percentage increase in the variance of the aggregate claims.

(A) Less than 30%
(B) At least 30%, but less than 50%
(C) At least 50%, but less than 70%
(D) At least 70%, but less than 90%
(E) At least 90%

58.22. [CAS3-S05:9] Annual losses for the New Widget Factory can be modeled using a Poisson frequency model with mean of 100 and an exponential severity model with mean of $10,000.

An insurance company agrees to provide coverage for that portion of any individual loss that exceed $25,000.

Calculate the standard deviation of the insurer's annual aggregate claim payments.

(A) Less than $36,000
(B) At least $36,000, but less than $37,000
(C) At least $37,000, but less than $38,000
(D) At least $38,000, but less than $39,000
(E) At least $39,000

58.23. For an insurance coverage, you are given:

i) Claim frequency follows a geometric distribution with mean 0.15.
ii) Claim severity follows a distribution that is a mixture of two lognormal distributions, the first with parameters μ = 3 and σ = 1 and the second with parameters μ = 5 and σ = 2. The first distribution is given 70% weight.
iii) Claim frequency and severity are independent.

Calculate the variance of aggregate claims.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1124 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.24. [CAS3-S04:22] An actuary determines that claim counts follow a negative binomial distribution with unknown $\beta$ and $r$. It is also determined that individual claim amounts are independent and identically distributed with mean 700 and variance 1,300. Aggregate losses have mean 48,000 and variance 80 million.

Calculate the values for $\beta$ and $r$.

(A) $\beta = 1.20, r = 57.19$
(B) $\beta = 1.38, r = 49.75$
(C) $\beta = 2.38, r = 28.83$
(D) $\beta = 1,663.81, r = 0.04$
(E) $\beta = 1,664.81, r = 0.04$

58.25. [CAS3-F03:24] Zoom Buy Tire Store, a nationwide chain of retail tire stores, sells 2,000,000 tires per year of various sizes and models. Zoom Buy offers the following road hazard warranty:

"If a tire sold by us is irreparably damaged in the first year after purchase, we'll replace it free, regardless of the cause."

The average annual cost of honoring this warranty is $10,000,000, with a standard deviation of $40,000. Individual claim counts follow a binomial distribution, and the average cost to replace a tire is $100.

All tires are equally likely to fail in the first year, and tire failures are independent.

Calculate the standard deviation of the replacement cost per tire.

(A) Less than $60
(B) At least $60, but less than $65
(C) At least $65, but less than $70
(D) At least $70, but less than $75
(E) At least $75

58.26. [CAS3-F03:25] Daily claim counts are modeled by the negative binomial distribution with mean 8 and variance 15. Severities have mean 100 and variance 40,000. Severities are independent of each other and of the number of claims.

Let $\sigma$ be the standard deviation of a day's aggregate losses.

On a certain day, 13 claims occurred, but you have no knowledge of their severities.

Let $\sigma'$ be the standard deviation of that day's aggregate losses, given that 13 claims occurred.

Calculate $\frac{\sigma}{\sigma'} - 1$.

(A) Less than $-7.5\%$
(B) At least $-7.5\%$, but less than 0
(C) 0
(D) More than 0, but less than $7.5\%$
(E) At least $7.5\%$

58.27. [3-F00:21] A claim severity distribution is exponential with mean 1000. An insurance company will pay the amount of each claim in excess of a deductible of 100.

Calculate the variance of the amount paid by the insurance company for one claim, including the possibility that the amount paid is 0.

(A) 810,000
(B) 860,000
(C) 900,000
(D) 990,000
(E) 1,000,000

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1125 -->

EXERCISES FOR LESSON 58
1103

58.28. [151-81-96:7] (2 points) For a certain insurance, individual losses in 1994 were uniformly distributed over (0, 1000). A deductible of 100 is applied to each loss.

In 1995, individual losses have increased 5%, and are still uniformly distributed. A deductible of 100 is still applied to each loss.

Determine the percentage increase in the standard deviation of amount paid per loss.

(A) 5.00%

(B) 5.25%

(C) 5.50%

(D) 5.75%

(E) 6.00%

58.29. [4-F01:29] In order to simplify an actuarial analysis Actuary A uses an aggregate distribution $S = X_{1} + \dots + X_{N}$, where $N$ has a Poisson distribution with mean 10 and $X_{i} = 1.5$ for all $i$.

Actuary A's work is criticized because the actual severity distribution is given by

$$
\Pr (Y _ {i} = 1) = \Pr (Y _ {i} = 2) = 0.5, \quad \text{for all } i,
$$

where the $Y_{i}$'s are independent.

Actuary A counters this criticism by claiming that the correlation coefficient between $S$ and $S^{*} = Y_{1} + \dots + Y_{N}$ is high.

Calculate the correlation coefficient between $S$ and $S^{*}$.

(A) 0.75

(B) 0.80

(C) 0.85

(D) 0.90

(E) 0.95

Use the following information for questions 58.30 and 58.31:

The probability function of claims per year for an individual risk is Poisson with a mean of 0.10. There are four types of claims. The annual number of claims of each type has a Poisson distribution. The table below describes the characteristics of the four types of claims. Mean frequency indicates the average number of claims of that type per year.

|  Type of Claim | Mean Frequency | Severity  |   |
| --- | --- | --- | --- |
|   |   |  Mean | Variance  |
|  W | 0.02 | 200 | 2,500  |
|  X | 0.03 | 1,000 | 1,000,000  |
|  Y | 0.04 | 100 | 0  |
|  Z | 0.01 | 1,500 | 2,000,000  |

You are also given:

- Claim sizes and claim counts are independent for each type of claim.
- Claim sizes are independent of each other.

58.30. Calculate the variance of a single claim whose type is unknown.

58.31. [4B-S91:26] (2 points) Calculate the variance of annual aggregate losses.

(A) Less than 70,000
(B) At least 70,000, but less than 80,000
(C) At least 80,000, but less than 90,000
(D) At least 90,000, but less than 100,000
(E) At least 100,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1126 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.32. Loss sizes for an insurance coverage, before taking any deductible into account, are uniformly distributed on [0, 100]. Coverage is subject to an ordinary deductible of 5.

Calculate the variance of payments after the deductible, taking into account payments of 0 on losses at or below the deductible.

58.33. For an insurance coverage, there are four types of policyholder: W, X, Y, and Z. For each type of policyholder, the number of claims per year has a Poisson distribution with a mean of 0.10. The probability that a policyholder is of specific type and the mean and variance of severity of claims for each type of policyholder is described in the following table.

|  Policyholder |   | Severity  |   |
| --- | --- | --- | --- |
|  Type | Probability | Mean | Variance  |
|  W | 0.2 | 200 | 2,500  |
|  X | 0.3 | 1,000 | 1,000,000  |
|  Y | 0.4 | 100 | 0  |
|  Z | 0.1 | 1,500 | 2,000,000  |

Calculate the variance of aggregate losses for a policyholder whose type is unknown.

58.34. Loss sizes for an insurance coverage, before taking any deductible into account, are exponentially distributed with a mean of 50. Coverage is subject to an ordinary deductible of 5.

Calculate the variance of payments after the deductible, taking into account payments of 0 on losses at or below the deductible.

58.35. [CAS3-F06:29] Frequency of losses follows a binomial distribution with parameters $m = 1,000$ and $q = 0.3$. Severity follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 500$.

Calculate the standard deviation of the aggregate losses.

(A) Less than 7,000
(B) At least 7,000, but less than 7,500
(C) At least 7,500, but less than 8,000
(D) At least 8,000, but less than 8,500
(E) At least 8,500

58.36. [M-S05:17, FAM-S Sample Question #41] For a collective risk model the number of losses, $N$, has a Poisson distribution with $\lambda = 20$. The common distribution of the individual losses has the following characteristics:

i) $\mathbf{E}[X] = 70$
ii) $\mathbf{E}[X\wedge 30] = 25$
iii) $\operatorname*{Pr}(X > 30) = 0.75$
iv) $\mathbf{E}[X^2\mid X > 30] = 9000$

An insurance covers aggregate losses subject to an ordinary deductible of 30 per loss.

Calculate the variance of the aggregate payments of the insurance.

(A) 54,000
(B) 67,500
(C) 81,000
(D) 94,500
(E) 108,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1127 -->

EXERCISES FOR LESSON 58
1105

58.37. [M-F06:21, FAM-S Sample Question #58] Aggregate losses are modeled as follows:

i) The number of losses has a Poisson distribution with $\lambda = 3$.
ii) The amount of each loss has a Burr distribution with $\alpha = 3, \theta = 2, \gamma = 1$.
iii) The number of losses and the amounts of the losses are mutually independent.

Calculate the variance of aggregate losses.

(A) 12
(B) 14
(C) 16
(D) 18
(E) 20

58.38. [M-F06:30] You are the producer for the television show Actuarial Idol. Each year, 1000 actuarial clubs audition for the show. The probability of a club being accepted is 0.20.

The number of members of an accepted club has a distribution with mean 20 and variance 20. Club acceptances and the numbers of club members are mutually independent.

Your annual budget for persons appearing on the show equals 10 times the expected number of persons plus 10 times the standard deviation of the number of persons.

Calculate your annual budget for persons appearing on the show.

(A) 42,600
(B) 44,200
(C) 45,800
(D) 47,400
(E) 49,000

# Solutions

58.1. There are an average of 1000 minor claims per year and they are $1,000 apiece, for a total expected value of $1,000,000. Remove $1,000,000 for minor claims from $7,000,000, leaving $6,000,000. let $x$ be the number of severe claims. Equating expected values:

$$
\begin{array}{l}
5,000(1000 - x) + 10,000x = 6,000,000 \\
5,000,000 + 5,000x = 6,000,000 \\
x = 200 \\
\end{array}
$$

which is 10% of all claims. (A)

58.2. If $N$ is the number of claims,

$$
\begin{array}{l}
\Pr(N = 0) = 2 \int_{0}^{1/2} (1 - q)^{3} \mathrm{d}q. \\
2 \int_{0}^{1/2} (1 - q)^{3} \mathrm{d}q = -0.5(1 - q)^{4} \Big|_{0}^{1/2} = 0.5 \left(1 - \left(\frac{1}{2}\right)^{4}\right) = \boxed{\frac{15}{32}}
\end{array}
$$

58.3. Let $N$ be the number of claims.

$$
\begin{array}{l}
\Pr(N = 0) = \frac{1}{3} \int_{0}^{3} e^{-\lambda} \mathrm{d}\lambda = \frac{1}{3}(1 - e^{-3}) = 0.3167 \\
\Pr(N = 1) = \frac{1}{3} \int_{0}^{3} \lambda e^{-\lambda} \mathrm{d}\lambda \\
= \frac{1}{3} \left(-\lambda e^{-\lambda}\right|_{0}^{3} + \int_{0}^{3} e^{-\lambda} \mathrm{d}\lambda \\
= \frac{1}{3} (-3e^{-3} + 1 - e^{-3}) \\
= \frac{1}{3} (1 - 4e^{-3}) = 0.2670 \\
\end{array}
$$

$$
\Pr(N \geq 2) = 1 - 0.3167 - 0.2670 = \boxed{0.4163}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1128 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.4. Losses are a mixture distribution with a $1/3$ weight on aircraft losses and a $2/3$ weight on marine losses. The expected value of each loss is $\frac{1}{3}(10,000,000) + \frac{2}{3}(20,000,000) = 16,666,666\frac{2}{3}$. If there is one loss the insurer's expected annual payment is $6,666,666\frac{2}{3}$. If there are two or more losses, the insurer's expected annual payment is $2(16,666,666\frac{2}{3}) - 10,000,000 = 23,333,333$. The number of losses is Poisson with $\lambda = 0.3$. Let $p_n$ be the probability of $n$ losses. Expected annual losses are

$$
p_1(6,666,666\frac{2}{3}) + (1 - p_0 - p_1)(23,333,333\frac{1}{3})
$$

with $p_1 = 0.3e^{-0.3} = 0.222245$ and $1 - p_0 - p_1 = 1 - e^{-0.3} - 0.3e^{-0.3} = 1 - 1.3e^{-0.3} = 0.036936$. Expected annual payments are

$$
0.222245(6,666,666\frac{2}{3}) + 0.036936(23,333,333\frac{1}{3}) = \boxed{2,343,484} \quad \text{(D)}
$$

58.5. The mean is $100(0.3)(300) + 300(0.1)(1000) + 50(0.6)(5000) = 189,000$. We assume all boats are independent, so the aggregate variance is the sum of the variances. For each boat we'll use compound variance. For each boat the number of repairs is Bernoulli, so if we let $q$ be the probability that repair is needed and $X$ the repair cost, the variances for each type are

In general $q\operatorname{Var}(X) + q(1 - q)\mathbf{E}[X]^2$

Power boats $(0.3)(10,000) + (0.3)(0.7)(300^2) = 21,900$

Sailboats $(0.1)(400,000) + (0.1)(0.9)(1000^2) = 130,000$

Luxury yachts $(0.6)(2,000,000) + (0.6)(0.4)(5000^2) = 7,200,000$

The total variance is $100(21,900) + 300(130,000) + 50(7,200,000) = 401,190,000$ and the standard deviation is $\sqrt{401,190,000} = 20,030$. $Y = 189,000 + 20,030 = \boxed{209,030}$. (B)

58.6. We use the conditional expectation formula:

$$
\mathbf{E}[W] = \mathbf{E}[2^N] = \mathbf{E}_\Lambda[\mathbf{E}[2^N \mid \Lambda]]
$$

The inner expectation, $\mathbf{E}[2^N \mid \Lambda]$, is the probability generating function evaluated at 2. From the tables, the pgf of a Poisson with mean $\Lambda$ is

$$
P(z) = e^{\Lambda(z-1)}
$$

so $P(2) = e^\Lambda$. The expectation of $W$ is therefore

$$
\begin{array}{l}
\mathbf{E}[W] = \mathbf{E}[e^\Lambda] = 0.25 \int_0^4 e^\lambda \, d\lambda \\
= 0.25 (e^4 - 1) \\
= 0.25(53.5982) = \boxed{13.3995} \quad \text{(E)}
\end{array}
$$

58.7. We can calculate the expectation for the two halves (with and without the deductible) separately. For each of the 50 policies without a deductible, $\mathbf{E}[X] = 30(1/3) + 125(2/3) = 280/3$. The way the question is phrased, the policies with the deductible can get as much as 125; 125 is the policy limit, not the maximum covered loss. So for policies with a deductible, $\mathbf{E}[X] = 20(1/3) + 125(2/3) = 90$. We then add everything up:

$$
50(0.03)\left(\frac{280}{3}\right) + 50(0.03)(90) = \boxed{275} \quad \text{(B)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1129 -->

EXERCISE SOLUTIONS FOR LESSON 58
1107

58.8. Let $S$ be the aggregate loss random variable. Then

$$
\mathbf{E}[N] = mq = 3\left(\frac{1}{6}\right) = \frac{1}{2}
$$

$$
\operatorname{Var}(N) = mq(1 - q) = \frac{1}{2}\left(\frac{5}{6}\right) = \frac{5}{12}
$$

$$
\mathbf{E}[X] = \frac{2}{3}(100) + \frac{1}{6}(1100 + 2100) = 600
$$

$$
\operatorname{Var}(X) = \frac{2}{3}(100 - 600)^2 + \frac{1}{6}\left((1100 - 600)^2 + (2100 - 600)^2\right) = \frac{1,750,000}{3}
$$

Using the compound variance formula, equation (58.2),

$$
\mathbf{E}[S] = \mathbf{E}[N]\mathbf{E}[X] = \frac{1}{2}(600) = 300
$$

$$
\begin{array}{l}
\operatorname{Var}(S) = \mathbf{E}[N]\operatorname{Var}(X) + \operatorname{Var}(N)\mathbf{E}[X]^2 \\
= \frac{1}{2}\left(\frac{1,750,000}{3}\right) + \frac{5}{12}(360,000) = \frac{5,300,000}{12}
\end{array}
$$

$$
\frac{\sqrt{\operatorname{Var}(S)}}{\mathbf{E}[S]} = \frac{\sqrt{5,300,000/12}}{300} = \boxed{2.2153} \quad (\mathbf{B})
$$

58.9. Here, the primary distribution is not Poisson but the secondary distribution is. For $N$, the number of claims:

$$
\mathbf{E}[N] = 0.4(1) + 0.3(2) + 0.2(3) = 1.6
$$

$$
\mathbf{E}[N^2] = 0.4(1^2) + 0.3(2^2) + 0.2(3^2) = 3.4
$$

$$
\operatorname{Var}(N) = 3.4 - 1.6^2 = 0.84
$$

Let $S$ be aggregate claims and $X$ the claim amount per claim. We use equation (58.2), the compound variance formula. Since $\mathbf{E}[X] = \operatorname{Var}(X) = 3$ for the Poisson claim amount, the variance of the aggregate distribution is $\operatorname{Var}(S) = 1.6(3) + 0.84(3^2) = \boxed{12.36}$. (E)

58.10. The only tricky thing here is that the secondary, rather than the primary, distribution is Poisson. We calculate

$$
\mathbf{E}[N] = 0.3(1) + 0.2(2) + 0.1(3) = 1
$$

$$
\mathbf{E}[N^2] = 0.3(1^2) + 0.2(2^2) + 0.1(3^2) = 2
$$

$$
\operatorname{Var}(N) = 1
$$

$$
\operatorname{Var}(S) = \mathbf{E}[N]\operatorname{Var}(X) + \operatorname{Var}(N)\mathbf{E}[X]^2 = 1(4) + 1(4^2) = \boxed{20} \quad (\mathbf{D})
$$

58.11. In this exercise, the frequency distribution is a compound distribution. For the frequency distribution,

$$
\mathbf{E}[N] = \mathbf{E}[\mathbf{E}[N \mid \Lambda]] = \mathbf{E}[\Lambda] = \frac{1}{p}.
$$

We evaluate variance using the conditional variance formula:

$$
\begin{array}{l}
\operatorname{Var}(N) = \operatorname{Var}\left(\mathbf{E}[N \mid \Lambda]\right) + \mathbf{E}[\operatorname{Var}(N \mid \Lambda)] \\
= \operatorname{Var}(\Lambda) + \mathbf{E}[\Lambda] \\
= \frac{1}{p} + \frac{1}{p} = \frac{2}{p}
\end{array}
$$

The severity distribution has mean $(p)(1) + (1 - p)(2) = 2 - p$. It is Bernoulli (shifted by 1), so its variance is $p(1 - p)$. Frequency and severity are unconditionally independent, so we can use the compound variance formula.

$$
\begin{array}{l}
\frac{19}{2} = \operatorname{Var}(S) = \frac{1}{p}(p)(1 - p) + \frac{2}{p}(2 - p)^2 \\
19p = 2p - 2p^2 + 16 - 16p + 4p^2
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1130 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

$$
2p^2 - 33p + 16 = 0
$$

$$
(2p - 1)(p - 16) = 0
$$

$p = 16$ is impossible, leaving the other possibility, $p = \boxed{\frac{1}{2}}$. (E)

58.12. $N$ is a binomial variable, shifted 4. Shifting does not affect variance.

$$
\mathbf{E}[N] = 5
$$

$$
\operatorname{Var}(N) = 2\left(\frac{1}{2}\right)\left(\frac{1}{2}\right) = \frac{1}{2}
$$

$X$ has a single parameter Pareto distribution with $\alpha = 3, \theta = 1$.

$$
\mathbf{E}[X] = \frac{3}{2}
$$

$$
\mathbf{E}[X^2] = 3
$$

$$
\operatorname{Var}(X) = 3 - \left(\frac{3}{2}\right)^2 = \frac{3}{4}
$$

$$
\mathbf{E}[S] = 5\left(\frac{3}{2}\right) = \frac{15}{2}
$$

$$
\operatorname{Var}(S) = 5\left(\frac{3}{4}\right) + \frac{1}{2}\left(\frac{3}{2}\right)^2 = \frac{39}{8}
$$

$$
R = \frac{\sqrt{39/8}}{15/2} = \boxed{0.2944} \quad (\mathbf{A})
$$

58.13. Use the compound variance formula.

$$
\mathbf{E}[N] = 0.3(1) + 0.1(2) = 0.5
$$

$$
\mathbf{E}[N^2] = 0.3(1) + 0.1(4) = 0.7
$$

$$
\operatorname{Var}(N) = 0.7 - 0.5^2 = 0.45
$$

$$
\mathbf{E}[X] = 5 \quad \operatorname{Var}(X) = 25
$$

$$
\operatorname{Var}(Y) = 0.5(25) + 0.45(5^2) = \boxed{23.75} \quad (\mathbf{B})
$$

58.14. The number of losses is itself a compound distribution with primary distribution (number of accidents, which we'll call $L$) binomial and secondary distribution (number of people injured in an accident, which we'll call $M$) having the specified discrete distribution. If we let $N$ be the number of people injured per year, then

$$
\mathbf{E}[L] = mq = 5(0.02) = 0.1
$$

$$
\operatorname{Var}(L) = mq(1 - q) = 5(0.02)(0.98) = 0.098
$$

$$
\mathbf{E}[M] = 0.2(1) + 0.1(2) = 0.4
$$

$$
\mathbf{E}[N] = \mathbf{E}[L]\mathbf{E}[M]
$$

$$
= (0.1)(0.4) = 0.04
$$

$$
\mathbf{E}[M^2] = 0.2(1^2) + 0.1(2^2) = 0.6
$$

$$
\operatorname{Var}(M) = 0.6 - 0.4^2 = 0.44
$$

$$
\begin{array}{l}
\operatorname{Var}(N) = \mathbf{E}[L]\operatorname{Var}(M) + \operatorname{Var}(L)\mathbf{E}[M]^2 \\
= (0.1)(0.44) + (0.098)(0.4^2) = 0.05968 \\
\end{array}
$$

Loss size, $X$, has the following mean and variance:

$$
\mathbf{E}[X] = \exp(\mu + \sigma^2/2) = e^{12}
$$

$$
\mathbf{E}[X^2] = \exp(2\mu + 2\sigma^2) = e^{28}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1131 -->

EXERCISE SOLUTIONS FOR LESSON 58
1109

$$
\operatorname{Var}(X) = e^{28} - \left(e^{12}\right)^2 = e^{28} - e^{24}
$$

We use the compound variance formula once again to calculate the variance of aggregate losses:

$$
\begin{array}{l}
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 \\
= 0.04 \left(e^{28} - e^{24}\right) + 0.05968 \left(e^{24}\right) = \boxed{58,371,588,495}
\end{array}
$$

58.15. Claim size and number of claims are not independent, so the compound variance formula cannot be used. Either the conditional variance formula (4.1) can be used, or the problem can be done directly by calculating the first and second moments. The official solution does the latter, so we shall do the former so you can look at both solutions and decide which method you prefer.

The variance of aggregate claims given number of claims is, by the Bernoulli shortcut (see Section 3.3 on page 52):

- If there are 0 claims, 0.
- If there is 1 claim, $(150 - 25)^2\left(\frac{1}{3}\right)\left(\frac{2}{3}\right) = \frac{2(125^2)}{9}$.
- If there are 2 claims, $2((200 - 50)^2(\frac{2}{3})(\frac{1}{3})) = 10,000$. (We have to multiply the variance of each claim by 2, since there are 2 claims and we want the variance of aggregate claims, not of claim size.)

The expected value of the variance is

$$
\left(\frac{3}{5}\right) \left(\frac{2(125^2)}{9}\right) + \left(\frac{1}{5}\right)(10000) = 4083\frac{1}{3}
$$

The average aggregate claims is 0 if zero claims, $325/3$ if one claim, and 200 if there are two claims. The variance (no Bernoulli shortcut since there are three possibilities) is calculated by calculating the mean and the second moment. The mean is

$$
\left(\frac{3}{5}\right) \left(\frac{325}{3}\right) + \left(\frac{1}{5}\right)(200) = 105
$$

and the second moment

$$
\left(\frac{3}{5}\right) \left(\frac{325}{3}\right)^2 + \left(\frac{1}{5}\right)(200)^2 = 15,041\frac{2}{3}
$$

so the variance of the means is $15,041\frac{2}{3} - 105^2 = 4016\frac{2}{3}$. So the variance of aggregate losses is $4083\frac{1}{3} + 4016\frac{2}{3} = \boxed{8100}$. (B)

58.16. The number of claims is Bernoulli, variance $q(1 - q)$. For a uniform distribution, the mean is the maximum over 2 and the variance is the maximum squared over 12. Therefore, for the first 100 policies, if $S$ is aggregate claims for one policy,

$$
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 = (0.05) \left(\frac{400^2}{12}\right) + (0.05)(0.95)(200^2) = 2566\frac{2}{3}
$$

and for one policy from the second 200 policies:

$$
\operatorname{Var}(S) = (0.06) \left(\frac{300^2}{12}\right) + (0.06)(0.94)(150^2) = 1719
$$

For all 300 policies, add up the variances: $100(2566\frac{2}{3}) + 200(1719) = \boxed{600,467}$. (D)

58.17. Let claim size be $X$ and aggregate benefits $S$. $X$ is Bernoulli.

$$
\mathbf{E}[N] = 0.2(2) + 0.1(3) = 0.7
$$

$$
\mathbf{E}[N^2] = 0.2(4) + 0.1(9) = 1.7
$$

$$
\operatorname{Var}(N) = 1.7 - 0.7^2 = 1.21
$$

$$
\mathbf{E}[X] = 2
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1132 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

$$
\operatorname{Var}(X) = 10^{2}(0.2)(0.8) = 16
$$

$$
\mathbf{E}[S] = (0.7)(2) = 1.4
$$

$$
\operatorname{Var}(S) = 0.7(16) + 1.21(2^{2}) = 16.04
$$

$$
\mathbf{E}[S] + 2\sqrt{\operatorname{Var}(S)} = 9.4100
$$

The only possibility for claims less than 10 is 0, whose probability is

$$
\begin{aligned}
\operatorname{Pr}(N = 0) + \operatorname{Pr}(N = 2)\left(\operatorname{Pr}(X = 0)\right)^{2} + \operatorname{Pr}(N = 3)\left(\operatorname{Pr}(X = 0)\right)^{3} \\
= 0.7 + (0.2)(0.64) + (0.1)(0.512) = 0.8792
\end{aligned}
$$

The probability of non-zero claims is $1 - 0.8792 = \boxed{0.1208}$ (E)

58.18. We calculate the mean and variance of $N$ and $X$ and use the compound variance formula. For the variance of $N$ we use the Bernoulli shortcut. In the following, $S$ is aggregate prizes.

$$
\mathbf{E}[N] = 0.8(1) + 0.2(2) = 1.2
$$

$$
\operatorname{Var}(N) = (2 - 1)^{2}(0.8)(0.2) = 0.16
$$

$$
\mathbf{E}[X] = 0.7(100) + 0.1(1000) = 170
$$

$$
\mathbf{E}[X^{2}] = 0.7(10,000) + 0.1(1,000,000) = 107,000
$$

$$
\operatorname{Var}(X) = 107,000 - 170^{2} = 78,100
$$

$$
\mathbf{E}[S] = (1.2)(170) = 204
$$

$$
\operatorname{Var}(S) = 1.2(78,100) + 0.16(170^{2}) = 98,344
$$

$$
\mathbf{E}[S] + \sigma_{S} = 204 + \sqrt{98,344} = \boxed{517.60} \quad \text{(E)}
$$

58.19. By the compound variance formula for compound Poisson distributions, equation (58.4), the variance is $12\mathbf{E}[X^2]$, so we just have to calculate the second moment of the severity distribution.

$$
\frac{1}{2}(1^{2}) + \frac{1}{3}(2^{2}) + \frac{1}{6}(3^{2}) = \frac{1}{2} + \frac{4}{3} + \frac{9}{6} = \frac{10}{3}
$$

Then $\operatorname{Var}(S) = 12\left(\frac{10}{3}\right) = \boxed{40}$. (E)

58.20. Using the usual $N, X, S$ notation,

$$
22,874^{2} = 103(1,781^{2}) + \sigma_{N}^{2}(6,382^{2})
$$

$$
\sigma_{N}^{2} = \frac{22,874^{2} - 103(1,781^{2})}{6,382^{2}} = 4.8247
$$

$$
\sigma_{N} = \boxed{2.1965} \quad \text{(B)}
$$

2.17 may be funny rounding.

58.21. Let $\lambda$ be the original Poisson frequency and $\lambda'$ the revised Poisson frequency. Then, from the equations for zero claims and one claim respectively:

$$
e^{-\lambda'} = 1.3 e^{-\lambda}
$$

$$
\lambda' e^{-\lambda'} = 0.9 \lambda e^{-\lambda}
$$

and dividing the first equation into the second, $\lambda' = \frac{9}{13}\lambda$. We could also solve for $\lambda$, but it is unnecessary for this problem.

The variance of aggregate claims is $\lambda \mathbf{E}[X^2]$, so we need the second moments for both deductibles. Let $X$ be the payment with deductible 300 and $X'$ the payment with deductible 500.

$$
\mathbf{E}[X^{2}] = 1000^{2} + 256^{2} = 1,065,536
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1133 -->

EXERCISE SOLUTIONS FOR LESSON 58
1111

$$
\mathbf {E} \left[ X ^ {\prime 2} \right] = 1500^2 + 678^2 = 2,709,684
$$

Thus the increase is the variance of aggregate claims is

$$
\frac {\lambda^ {\prime} \mathbf {E} \left[ X ^ {\prime 2} \right]}{\lambda \mathbf {E} \left[ X ^ {2} \right]} - 1 = \frac {9 (2,709,684)}{13 (1,065,536)} - 1 = \boxed {0.76056} \quad (\mathbf {D})
$$

58.22. The modified frequency of claims above 25,000 is $100e^{-2.5} = 8.2085$. For an exponential, the truncated severity distribution above 25,000 is exponential with mean 10,000, so its second moment is $2(10,000^2)$. Therefore, the variance of aggregate claims, by the Poisson compound variance formula (58.4), is $8.2085(2)(10,000^2)$ and the standard deviation is $10,000\sqrt{(8.2085)(2)} = \boxed{40,518}$. (E)

58.23.

$$
\mathbf {E} [ N ] = 0.15 \quad \operatorname {Var} (N) = 0.15 (1.15) = 0.1725
$$

$$
\mathbf {E} [ X ] = 0.7 e ^ {3.5} + 0.3 e ^ {7} = 352.17
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = 0.7 e ^ {8} + 0.3 e ^ {18} = 19,700,077.41
$$

$$
\operatorname {Var} (X) = \mathbf {E} \left[ X ^ {2} \right] - 352.17^2 = 19,576,053.70
$$

$$
\operatorname {Var} (S) = 0.15 (19,576,053.70) + 0.1725 (352.17^2) = \boxed{2,957,802.15}
$$

58.24. First of all, $48,000 = 700\mathbf{E}[N]$, so $\mathbf{E}[N] = r\beta = \frac{480}{7}$. Then

$$
\operatorname {Var} (S) = \mathbf {E} [ N ] \operatorname {Var} (X) + \operatorname {Var} (N) \mathbf {E} [ X ] ^ {2}
$$

$$
80 \times 10 ^ {6} = \frac {480}{7} (1,300) + \frac {480}{7} (1 + \beta) (700^2)
$$

$$
79,910,857.14 = \frac {480}{7} (1 + \beta) (700^2)
$$

$$
1 + \beta = 79,910,857.14 \left(\frac {7}{480}\right) \left(\frac {1}{700^2}\right) = 2.38
$$

So $\beta = 1.38$ and the answer is (B)

58.25. To make the numbers easier to handle, we'll work them out per tire. Since 2,000,000 tires are sold, letting $S$ be the aggregate cost per tire,

$$
\mathbf {E} [ S ] = \frac {10,000,000}{2,000,000} = 5
$$

$$
\operatorname {Var} (S) = \frac {40,000^2}{2,000,000} = 800
$$

Also, since total expected cost is $10,000,000 and $100 per tire, an average of 100,000 tires are damaged, or a probability of 100,000/2,000,000 = 0.05 of damage for a single tire. Using the compound variance formula, with $X$ the damage per tire,

$$
\begin{array}{l}
800 = (0.05) \sigma_ {X} ^ {2} + (0.05) (0.95) (100^ {2}) \\
= (0.05) \sigma_ {X} ^ {2} + 475 \\
\end{array}
$$

$$
\sigma_ {X} ^ {2} = \frac {325}{0.05} = 6500
$$

$$
\sigma_ {X} = \boxed {80.6226} \quad (\mathbf {E})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1134 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

58.26. The variance with no knowledge of claim count is

$$
\operatorname {V a r} (S) = 8 (4 0, 0 0 0) + 1 5 \left(1 0 0 ^ {2}\right) = 4 7 0, 0 0 0
$$

With knowledge of 13 claims, the variance is 13 times the individual variance, or  $13(40,000) = 520,000$ . The ratio of standard deviations is  $\sqrt{47 / 52} = 0.9507$ , making the answer  $0.9507 - 1 = \boxed{-0.0493}$ . (B)

58.27. The best way to do this is to treat it as a compound distribution with a Bernoulli frequency. The frequency of claims over 100 is  $e^{-100 / 1000} = 0.904837$ , and the severity of claims above 100 is exponential with mean 1000 since exponentials are forgetful. By the compound variance formula

$$
\operatorname {V a r} (S) = 0. 9 0 4 8 3 7 \left(1 0 0 0 ^ {2}\right) + (0. 9 0 4 8 3 7) (1 - 0. 9 0 4 8 3 7) \left(1 0 0 0 ^ {2}\right) = \boxed {9 9 0, 9 4 4} \quad (\mathbf {D})
$$

58.28. The number of payments per loss,  $N$ , is Bernoulli and equals 1 whenever the loss is greater than 100 and 0 otherwise. Payment size given a payment is made is uniform on (0,900) or (0,950) after inflation. If  $Y$  is the payment random variable before inflation, and  $Y'$  after inflation. For a uniform variable, the variance is the range squared divided by 12.

$$
\begin{array}{l} \operatorname {V a r} (Y) = \mathbf {E} [ N ] \operatorname {V a r} (Y \mid N) + \operatorname {V a r} (N) \mathbf {E} [ Y \mid N ] ^ {2} \\ = 0. 9 \left(\frac {9 0 0 ^ {2}}{1 2}\right) + (0. 9) (0. 1) \left(4 5 0 ^ {2}\right) = 7 8, 9 7 5 \\ \end{array}
$$

$$
\begin{array}{l} \operatorname {V a r} \left(Y ^ {\prime}\right) = \mathbf {E} \left[ N ^ {\prime} \right] \operatorname {V a r} \left(Y ^ {\prime} \mid N ^ {\prime}\right) + \operatorname {V a r} \left(N ^ {\prime}\right) \mathbf {E} \left[ Y ^ {\prime} \mid N ^ {\prime} \right] ^ {2} \\ = \left(\frac {1 9}{2 1}\right) \left(\frac {9 5 0 ^ {2}}{1 2}\right) + \left(\frac {1 9}{2 1}\right) \left(\frac {2}{2 1}\right) \left(4 7 5 ^ {2}\right) = 8 7, 4 8 7 \\ \end{array}
$$

$$
\sqrt {8 7 , 4 8 7 / 7 8 , 9 7 5} - 1 = \boxed {0 . 0 5 2 5 1 3} \quad (\mathbf {B})
$$

58.29. The correlation coefficient  $\rho$  is

$$
\rho = \frac {\mathbf {E} [ S S ^ {*} ] - \mathbf {E} [ S ] \mathbf {E} [ S ^ {*} ]}{\sqrt {\operatorname {V a r} (S) \operatorname {V a r} (S ^ {*})}}
$$

We first calculate the denominator.

$$
\begin{array}{l} \operatorname {V a r} \left(S ^ {*}\right) = \mathbf {E} (N) \operatorname {V a r} (Y) + \operatorname {V a r} (N) \mathbf {E} (Y) ^ {2} \\ = 1 0 \left(0. 5 ^ {2}\right) + 1 0 \left(1. 5 ^ {2}\right) = 2 5 \\ \end{array}
$$

$$
\operatorname {V a r} (S) = 1. 5 ^ {2} \operatorname {V a r} (N) = 2 2. 5
$$

$$
\mathbf {E} [ S ] = \mathbf {E} [ S ^ {*} ] = 1 5
$$

$$
\mathbf {E} [ S S ^ {*} ] = \mathbf {E} \left[ \sum_ {i = 1} ^ {N} \sum_ {j = 1} ^ {N} \mathbf {E} [ X _ {i} Y _ {j} ] \right]
$$

$$
\begin{array}{l} \mathbf {E} \left[ X _ {i} Y _ {j} \right] = \mathbf {E} \left[ X _ {i} \right] \mathbf {E} \left[ Y _ {j} \right] \quad \text {because} X _ {j} \text {is constant and therefore independent} \\ = (1. 5) (1. 5) = 2. 2 5 \\ \end{array}
$$

$$
\begin{array}{l} \mathbf {E} \left[ S S ^ {*} \right] = \mathbf {E} \left[ \sum_ {i = 1} ^ {N} \sum_ {j = 1} ^ {N} 2. 2 5 \right] \\ = 2. 2 5 \mathbf {E} [ N ^ {2} ] = (2. 2 5) (1 0 0 + 1 0) = 2 4 7. 5 \\ \end{array}
$$

The last line is because  $\mathbf{E}[N^2] = \mathrm{Var}(N) + \mathbf{E}[N]^2$ , and for a Poisson  $\mathrm{Var}(N) = \mathbf{E}[N] = 10$ . So

$$
\rho = \frac {2 4 7 . 5 - 1 5 ^ {2}}{\sqrt {(2 5) (2 2 . 5)}} = \boxed {0. 9 4 8 7} \quad (\mathbf {E})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1135 -->

EXERCISE SOLUTIONS FOR LESSON 58
1113

58.30. We'll use the conditional variance formula. Given that a claim occurs,

the probability that it is type W is $0.02 / 0.1 = 0.2$

the probability that it is type X is $0.03 / 0.1 = 0.3$

the probability that it is type Y is $0.04 / 0.1 = 0.4$

the probability that it is type Z is $0.01 / 0.1 = 0.1$

Let $U$ be claim size. We would like to calculate

$$
\operatorname {V a r} (U) = \operatorname {V a r} _ {I} \left(\mathbf {E} _ {U} [ U \mid I ]\right) + \mathbf {E} _ {I} \left[ \operatorname {V a r} _ {U} (U \mid I) \right]
$$

Let's calculate $\operatorname{Var}_I\left(\mathbf{E}_U[U\mid I]\right)$.

$$
\begin{array}{l} \mathbf {E} _ {I} \left[ \mathbf {E} _ {U} [ U \mid I ] \right] = \mathbf {E} _ {I} [ 2 0 0, 1 0 0 0, 1 0 0, 1 5 0 0 ] \\ = 0. 2 (2 0 0) + 0. 3 (1, 0 0 0) + 0. 4 (1 0 0) + 0. 1 (1, 5 0 0) = 5 3 0 \\ \end{array}
$$

$$
\begin{array}{l} \mathbf {E} _ {I} \left[ \mathbf {E} _ {U} [ U \mid I ] ^ {2} \right] = \mathbf {E} _ {I} \left[ 2 0 0 ^ {2}, 1 0 0 0 ^ {2}, 1 0 0 ^ {2}, 1 5 0 0 ^ {2} \right] \\ = 0. 2 (2 0 0 ^ {2}) + 0. 3 (1, 0 0 0 ^ {2}) + 0. 4 (1 0 0 ^ {2}) + 0. 1 (1, 5 0 0 ^ {2}) = 5 3 7, 0 0 0 \\ \end{array}
$$

$$
\begin{array}{l} \operatorname {V a r} _ {I} \left(\mathbf {E} _ {U} [ U \mid I ]\right) = \mathbf {E} _ {I} \left[ \mathbf {E} _ {U} [ U \mid I ] ^ {2} \right] - \mathbf {E} _ {I} \left[ \mathbf {E} _ {U} [ U \mid I ] \right] ^ {2} \\ = 5 3 7, 0 0 0 - 5 3 0 ^ {2} = 2 5 6, 1 0 0 \\ \end{array}
$$

Now let's calculate $\mathbf{E}_I\left[\mathrm{Var}_U(U\mid I)\right]$.

$$
\begin{array}{l} \mathbf {E} _ {I} \left[ \operatorname {V a r} _ {U} (U \mid I) \right] = \mathbf {E} _ {I} [ 2 5 0 0, 1, 0 0 0, 0 0 0, 0, 2, 0 0 0, 0 0 0 ] \\ = 0. 2 (2, 5 0 0) + 0. 3 (1, 0 0 0, 0 0 0) + 0. 4 (0) + 0. 1 (2, 0 0 0, 0 0 0) = 5 0 0, 5 0 0 \\ \end{array}
$$

The variance of a claim $U$ is $256,100 + 500,500 = \boxed{756,600}$.

58.31. Annual aggregate losses is the sum of four compound Poisson distributions. Claim counts and claim sizes are independent, and claim sizes are independent of each other, so we can apply the compound variance formula (58.4) to each type of claim:

$$
\begin{array}{l} \operatorname {V a r} (W) = 0. 0 2 \left(2 0 0 ^ {2} + 2, 5 0 0\right) = 8 5 0 \\ \operatorname {V a r} (X) = 0. 0 3 \left(1, 0 0 0 ^ {2} + 1, 0 0 0, 0 0 0\right) = 6 0, 0 0 0 \\ \operatorname {V a r} (Y) = 0. 0 4 \left(1 0 0 ^ {2}\right) = 4 0 0 \\ \operatorname {V a r} (Z) = 0. 0 1 \left(1, 5 0 0 ^ {2} + 2, 0 0 0, 0 0 0\right) = 4 2, 5 0 0 \\ \end{array}
$$

The variance of annual aggregate losses is the sum, $850 + 60,000 + 400 + 42,500 = \boxed{103,750}$. (E)

58.32. $N$ is the frequency random variable. It is Bernoulli, and equal to 1 if the loss is greater than 5. $\mathbf{E}[N] = 0.95$, $\operatorname{Var}(N) = (0.95)(0.05) = 0.0475$. $X$ is the payment random variable, and it is uniform on $[0, 95]$, so $\mathbf{E}[X] = 47.5$, $\operatorname{Var}(X) = 95^2 / 12 = 752.0833$. Then

$$
\operatorname {V a r} (S) = 0. 9 5 (7 5 2. 0 8 3 3) + 0. 0 4 7 5 \left(4 7. 5 ^ {2}\right) = \boxed {8 2 1. 6 5 1 0}.
$$

58.33. Unlike in the previous exercise, there are four types of policyholder, not one, and the claim size distributions are not identical for all policyholders; they vary by type of policyholder. We can condition aggregate losses on the type of policyholder since the distribution of aggregate losses is distinct for each type of policyholder. Therefore, we use the conditional variance formula. Let $I$ be the type of policyholder, and let $S$ be aggregate losses.

$$
\begin{array}{l} \mathbf {E} [ S ] = \mathbf {E} \left[ \mathbf {E} [ S \mid I ] \right] = 0. 2 \left((0. 1) (2 0 0)\right) + 0. 3 \left((0. 1) (1, 0 0 0)\right) + 0. 4 \left((0. 1) (1 0 0)\right) + 0. 1 \left((0. 1) (1, 5 0 0)\right) \\ = 0. 2 (2 0) + 0. 3 (1 0 0) + 0. 4 (1 0) + 0. 1 (1 5 0) = 5 3 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1136 -->

58. AGGREGATE LOSS MODELS: COMPOUND VARIANCE

$$
\mathbf {E} \left[ \mathbf {E} [ S \mid I ] ^ {2} \right] = 0. 2 (2 0 ^ {2}) + 0. 3 (1 0 0 ^ {2}) + 0. 4 (1 0 ^ {2}) + 0. 1 (1 5 0 ^ {2}) = 5, 3 7 0
$$

$$
\operatorname {V a r} \left(\mathbf {E} [ S \mid I ]\right) = 5 3 7 0 - 5 3 ^ {2} = 2, 5 6 1
$$

To calculate the conditional variance for each type of policyholder, we use the Poisson compound variance formula.

$$
\operatorname {V a r} (S \mid W) = 0. 1 (2 0 0 ^ {2} + 2, 5 0 0) = 4, 2 5 0
$$

$$
\operatorname {V a r} (S \mid X) = 0. 1 (1, 0 0 0 ^ {2} + 1, 0 0 0, 0 0 0) = 2 0 0, 0 0 0
$$

$$
\operatorname {V a r} (S \mid Y) = 0. 1 (1 0 0 ^ {2}) = 1, 0 0 0
$$

$$
\operatorname {V a r} (S \mid Z) = 0. 1 (1, 5 0 0 ^ {2} + 2, 0 0 0, 0 0 0) = 4 2 5, 0 0 0
$$

$$
\mathbf {E} \left[ \operatorname {V a r} (S \mid I) \right] = 0. 2 (4, 2 5 0) + 0. 3 (2 0 0, 0 0 0) + 0. 4 (1, 0 0 0) + 0. 1 (4 2 5, 0 0 0) = 1 0 3, 7 5 0
$$

The variance of aggregate losses is then

$$
\operatorname {V a r} \left[ \mathbf {E} [ S \mid I ] \right] + \mathbf {E} \left[ \operatorname {V a r} (S \mid I) \right] = 2, 5 6 1 + 1 0 3, 7 5 0 = \boxed {1 0 6, 3 1 1}
$$

58.34. Now  $\mathbf{E}[N] = e^{-0.1} = 0.90484$  and  $\operatorname{Var}(N) = e^{-0.1}(1 - e^{-0.1}) = 0.08611$ .  $X$  after the deductible is still exponential with mean 50, variance 2500. So

$$
\operatorname {V a r} (S) = 0. 9 0 4 8 4 (2 5 0 0) + 0. 0 8 6 1 1 (2 5 0 0) = \boxed {2 4 7 7, 3 6}.
$$

58.35. Using the compound variance formula,

$$
\mathbf {E} [ N ] = 1 0 0 0 (0. 3) = 3 0 0 \quad \operatorname {V a r} (X) = \frac {2 (5 0 0 ^ {2})}{2} - \left(\frac {5 0 0}{2}\right) ^ {2} = 1 8 7, 5 0 0
$$

$$
\operatorname {V a r} (N) = 1 0 0 0 (0. 3) (0. 7) = 2 1 0 \quad \mathbf {E} [ X ] = \frac {5 0 0}{2} = 2 5 0
$$

$$
\operatorname {V a r} (S) = (3 0 0) (1 8 7, 5 0 0) + (2 1 0) (2 5 0 ^ {2}) = 6 9, 3 7 5, 0 0 0
$$

$$
\sqrt {\operatorname {V a r} (S)} = \boxed {8 3 2 9. 1 7} \quad (\mathbf {D})
$$

58.36. We'll use the compound variance formula for Poisson,  $\operatorname{Var}(S) = \lambda \mathbf{E}[X^2]$ , but in our case we only want to consider the subset of claims above 30, and we want to subtract 30 from each. Since  $\operatorname{Pr}(X > 30) = 0.75$ ,  $\lambda$  for claims above 30 is  $0.75(20) = 15$ . We need the second moment of  $X - 30 \mid X > 30$ , which is

$$
\mathbf {E} \left[ (X - 3 0) ^ {2} \mid X > 3 0 \right] = \mathbf {E} \left[ X ^ {2} \mid X > 3 0 \right] - 6 0 \mathbf {E} \left[ X \mid X > 3 0 \right] + 9 0 0
$$

To get  $\mathbf{E}[X\mid X > 30]$  , we use

$$
\mathbf {E} [ X ] - \mathbf {E} [ X \wedge 3 0 ] = 7 0 - 2 5 = 4 5 = \Pr (X > 3 0) e (3 0)
$$

so  $e(30) = \mathbf{E}[X - 30\mid X > 30] = 45 / 0.75 = 60$  and  $\mathbf{E}[X\mid X > 30] = 60 + 30 = 90$ . Then

$$
\mathbf {E} \left[ (X - 3 0) ^ {2} \mid X > 3 0 \right] = 9 0 0 0 - 6 0 (9 0) + 9 0 0 = 4 5 0 0
$$

and  $\operatorname{Var}(S) = 15(4500) = \boxed{67,500}$ . (B)

58.37. We use the compound variance formula for Poissons, equation (58.4). For severity  $X$  (remember that for positive integer  $n$ ,  $\Gamma(n) = (n - 1)!$ )

$$
\begin{array}{l} \mathbf {E} \left[ X ^ {2} \right] = \frac {\theta \Gamma (1 + 2 / \gamma) \Gamma (\alpha - 2 / \gamma)}{\Gamma (\alpha)} \\ = \frac {2 ^ {2} \Gamma (3) \Gamma (1)}{\Gamma (3)} = \frac {2 ^ {2} (2) (1)}{2} = 4 \\ \end{array}
$$

$$
\operatorname {V a r} (S) = 3 (4) = \boxed {1 2} \quad (\mathbf {A})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1137 -->

QUIZ SOLUTIONS FOR LESSON 58
1115

58.38. Let $N$ be the number of clubs accepted, $X$ the number of members per club, $S$ the aggregate number of persons. The mean of $S$ is $\mathbf{E}[S] = \mathbf{E}[N]\mathbf{E}[X] = (1000)(0.2)(20) = 4000$. For the variance we use the compound variance formula, equation 58.2. $N$ is binomial with mean 200, variance $1000(0.2)(0.8) = 160$.

$$
\operatorname{Var}(S) = 200(20) + 160(20^2) = 68,000
$$

The budget is $10(4000 + \sqrt{68,000}) = \boxed{42,608}$. (A)

## Quiz Solutions

58-1.

$$
\mathbf{E}[N] = 0.3 + 0.2(2) + 0.1(3) = 1
$$

$$
\operatorname{Var}(N) = 0.4(0 - 1)^2 + 0.2(2 - 1)^2 + 0.1(3 - 1)^2 = 1
$$

$$
\mathbf{E}[X] = \frac{1200}{4} = 300
$$

$$
\operatorname{Var}(X) = \frac{2(1200^2)}{4 \cdot 3} - 300^2 = 150,000
$$

$$
\operatorname{Var}(S) = (1)(150,000) + (1)(300^2) = \boxed{240,000}
$$

![img-1.jpeg](_assets/Lesson 58 - Aggregate Loss Models - Compound Variance/p1137-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1138 -->

^{}[]



<!-- page 1139 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Inspiration for when you need a little push and some fuel to help you keep going.

![img-2.jpeg](_assets/Lesson 58 - Aggregate Loss Models - Compound Variance/p1139-i0-img-2.jpeg)

"When you have a dream, you've got to grab it and never let go."

Carol Burnett

a/s/m

Actuarial Study Materials



<!-- page 1140 -->

^{}[]
