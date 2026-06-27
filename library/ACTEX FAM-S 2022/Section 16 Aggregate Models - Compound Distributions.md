<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 16 Aggregate Models - Compound Distributions -->



<!-- page 258 -->

# Section 16

## Aggregate Models - Compound Distributions

The material in this section relates to “Loss Models”, Sections 9.1-9.3. The suggested time for this section is 3 hours.

## 16.1 The Compound Distribution Model for Aggregate Claims in One Period of Time

Aggregate claims or aggregate losses refers to the total of all losses that occur in a specified period of time. The components of the compound model for aggregate claims are as follows.

(i) $N$, the number of claims or claim count random variable whose distribution is called the claim count distribution or frequency distribution. $N$ is a discrete, non-negative integer random variable representing the number of claims or losses or payments that occur in the period. The probability function of $N$ is $P[N = n] = p_n$.

(ii) $X$, the single or individual loss random variable whose distribution is called the severity distribution. Each time a loss or claim occurs, its amount is assumed to follow the distribution of $X$. $X$ can be continuous or discrete, or can have a mixed distribution, but is generally assumed to be non-negative. The pf or pdf will be denoted $f_{X}(x)$ and the cdf is $F_{X}(x) = P[X \leq x]$. $X$ might also refer to the amount paid on a single loss after any modifications (such as policy deductible, or policy limit) based on insurance coverage.

(iii) If $N$ claims occur in the period, the loss amounts will be $X_{1}, X_{2}, \ldots, X_{N}$, all from the distribution of $X$. It is assumed that $N, X_{1}, X_{2}, \ldots, X_{N}$ are mutually independent random variables.

(iv) $S = X_{1} + X_{2} + \cdots + X_{N}$ is the aggregate loss per period. (16.1)

$S$ is a random sum, and has a compound distribution. The terminology “compound distribution” refers to the combination of $N$ (the random variable representing the number of losses in one period of time) with $X$ (the random variable representing the size of each individual loss).

## The mean and variance of a compound distribution

To find the mean and variance of $S$, we use the conditional expectation rules that were reviewed earlier in Section 8.2:

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 259 -->

Section 16 Aggregate Models - Compound Distributions

If $U$ and $W$ are any random variables, then

$$
E[U] = E[E[U|W] ] \tag{16.2}
$$

and

$$
Var[U] = Var[E[U|W] ] + E[Var[U|W] ]. \tag{16.3}
$$

We apply these rules with $U = S$ and $W = N$ (the frequency). Applying Equation 16.2, we get the mean of the compound distribution

$$
E[S] = E[E[S|N] ] = E[N \times E[X] ] = E[N] \times E[X]. \tag{16.4}
$$

The key point in Equation 16.4 is that $E[S|N] = N \times E[X]$. The reason that this is true can be seen in the following way. Suppose we are given that $N = 3$, so that there are 3 claims, and therefore $S = X_1 + X_2 + X_3$. We see that $E[S] = E[X_1 + X_2 + X_3] = 3 \times E[X]$.

This relationship would work no matter what the actual value of $N$ is, so if we are given the value of $N$, we know that there are $N$ claims, each with mean $E[X]$, so that $E[S|N] = N \times E[X]$. But then we note that $E[X]$ is a number, so that $N \times E[X]$ is the constant $E[X]$ multiplied by $N$.

Therefore $E[N \times E[X)] = E[N] \times E[X]$ (whenever we multiply a random variable $Z$ by a constant, say $c$, we know that $E[cZ] = c \times E[Z]$; in this situation, $N$ is the random variable instead of $Z$, and $E[X]$ is the number $c$).

Similar reasoning is used in applying Equation 16.3. First, we apply the first part of (16.4). We have seen that $E[S|N] = N \times E[X]$, where $N$ is a random variable and $E[X]$ is a number. Then we use the rule of probability $Var[cZ] = c^2 \times Var[Z]$ if $Z$ is a random variable and $c$ is a number. With $N$ as $Z$, and $E[X]$ as $c$, we get

$$
Var[E[S|N] ] = Var[N \times E[X] ] = Var[N] \times (E[X])^2. \tag{16.5}
$$

Now we apply the second part of (16.4). Similar reasoning to that above shows that $Var[S|N] = N \times Var[X]$. Again, $Var[X]$ is a number, so

$$
E[Var[S|N] ] = E[N \times Var[X] ] = E[N] \times Var[X]. \tag{16.6}
$$

Notation used in the Loss Models book denotes raw moments as $E[Z^k] = \mu_{Zk}'$, and central moments as $E[(Z - E[Z])^k] = \mu_{Zk}$ so that $Var[Z] = \mu_{Z2}$. Using this notation, we can express the mean of $S$ as

$$
E[S] = E[N] \times E[X] = \mu_{S1}' = \mu_{N1}' \times \mu_{X1}''. \tag{16.7}
$$

We can express the variance of $S$ as

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2. \tag{16.8}
$$

This can be expressed in the Loss Models book notation as

$$
Var[S] = \mu_{S2} = \mu_{N1}' \times \mu_{X2} + \mu_{N2} \times (\mu_{X1}')^2.
$$

It is also possible to show that the 3rd central moment of $S$ can be formulated as

$$
E[(S - E[S])^3] = \mu_{S3} = \mu_{N1}' \times \mu_{X3} + 3\mu_{N2} \times \mu_{X1}' \times \mu_{X2} + \mu_{N3} \times (\mu_{X1}')^3. \tag{16.9}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 260 -->

16.2 The Compound Poisson Distribution
245

Example 16.1. The number of losses per week $N$ has the following probability function: $p_0 = P[N = 0] = .25$, $p_1 = .5$ and $p_2 = .25$. The size of each loss is uniformly distributed on the interval $(0,100)$. The number of losses and loss sizes are mutually independent. Find the mean and variance of the aggregate loss for one week. Suppose that a policy deductible of 50 is applied to each loss. Find the expected aggregate insurance payment for one week.

**Solution:**

For the frequency distribution we have

$$
E[N] = 1 \times 0.5 + 2 \times 0.25 = 1, \quad E[N^2] = 1^2 \times 0.5 + 2^2 \times 0.25 = 1.5
$$

so that $Var[N] = 1.5 - 1 = .5$.

For the severity distribution we have $E[X] = 50$ and $Var[X] = \frac{100^2}{12} = \frac{2500}{3}$.

For the aggregate claim distribution, we have $E[S] = E[N] \times E[X] = 1 \times 50 = 50$,

$$
\text{and } Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 1 \times \frac{2500}{3} + 0.5 \times 50^2 = \frac{6250}{3}.
$$

If a deductible of 50 is applied to each loss, then the amount paid by the insurer for a particular loss $X$ is $(X - 50)_+$, with mean $E[(X - 50)_+] = \int_{50}^{100}(x - 50) \times 0.01\,dx = 12.5$.

The expected aggregate payment would be $E[N] \times E[(X - 50)_+] = 12.5$. ☐

Example 16.2. The number of claims per day, $N$, has a geometric distribution with mean 2. The size of each claim has an exponential distribution with mean 1000. The number of losses and loss sizes are mutually independent. Find the mean and variance of the aggregate loss for one day.

**Solution:**

$$
E[N] = \beta = 2 \quad \text{and} \quad Var[N] = \beta(1 + \beta) = 2 \times 3 = 6.
$$

$$
E[X] = \theta = 1000, \quad Var[X] = \theta^2 = 1000^2, \quad E[S] = E[N] \times E[X] = 2 \times 1000 = 2000.
$$

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 2 \times 1000^2 + 6 \times 1000^2 = 8 \times 1000^2. \quad \square
$$

## 16.2 The Compound Poisson Distribution

A compound distribution that appears frequently on exam questions is the compound Poisson distribution $S$. The frequency distribution $\mathrm{rv}$, $N$, is Poisson, with mean $\lambda$. Then

$$
E[S] = E[N] \times E[X] = \lambda E[X] \tag{16.10}
$$

and

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = \lambda \times E[X^2] \tag{16.11}
$$

Example 16.3. When an individual is admitted to the hospital, the hospital charges have the following characteristics:

(i) Charges Mean Standard Deviation

Room 1000 500

Other 500 300

(ii) the covariance between an individual's Room Charges and Other Charges is 100,000.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 261 -->

Section 16 Aggregate Models - Compound Distributions

An insurer issues a policy that reimburses 100% for Room Charges and 80% for Other Charges. The number of hospital admissions has a Poisson distribution with a parameter (mean) of 4. Determine the variance of the insurer's payout for the policy.

**Solution:**

The insurer's payout is $S = \sum_{i=1}^{N} X_i$, where $N$ is Poisson with a mean of 4, and $X = R + .8A$ (room plus other charges) is the total hospital charge for one admission.

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2.
$$

Since $N$ is Poisson, $E[N] = Var[N] = 4$.

$$
E[X] = E[R] + .8 \times E[A] = 1000 + 0.8 \times 500 = 1400, \text{ and}
$$

$$
\begin{array}{l}
Var[X] = Var[R] + 0.64 \times Var[A] + 2 \times 0.8 \times Cov[R,A] \\
= 500^2 + 0.64 \times 300^2 + 2 \times 0.8 \times 100,000 = 467,600
\end{array}
$$

☐

## 16.3 The Normal Approximation to a Compound Distribution

Many of the aggregate loss problems on the exam involve identifying frequency $N$ and severity $X$, and then finding $E[S]$ and $Var[S]$, and then applying the normal approximation to $S$ to compute probabilities. Applying the normal approximation to a compound distribution is no different from applying it to any distribution.

**Example 16.4.** A claim amount distribution is normal with mean 100 and variance 9. The distribution of the number of claims, $N$, is:

$$
n \quad 0 \quad 1 \quad 2 \quad 3
$$

$$
P[N = n] \quad 0.5 \quad 0.2 \quad 0.2 \quad 0.1
$$

Determine the probability that aggregate claims exceed 100 using the normal approximation to the aggregate claim random variable $S$.

**Solution:**

$$
E[N] = .9, \quad Var[N] = E[N^2] - (E[N])^2 = 1.9 - 0.9^2 = 1.09, \quad E[X] = 100 \quad \text{and} \quad Var[X] = 9
$$

$$
E[S] = E[N] \times E[X] = 0.9 \times 100 = 90,
$$

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 0.9 \times 9 + 1.09 \times 100^2 = 10,908.1.
$$

Applying the normal approximation to $S$, we get

$$
P[S > 100] = P\left[\frac{S - 90}{\sqrt{10,908.1}} > \frac{100 - 90}{\sqrt{10,908.1}}\right] = P[Z > .096] = .46
$$

(from the normal distribution table in the exam tables).

Note that there is no integer correction applied. The severity $X$ is normal, which is continuous, not integer-valued. ☐

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 262 -->

Section 16 Problem Set
247

# Section 16 Problem Set

## Aggregate Models - Compound Distributions

1.  An auto insurer has analyzed claim experience and has chosen as a model for aggregate daily claims a compound Poisson random variable with an average of 20 claims per day. The insurer will pay the full amount of damage when an individual claim is made and the individual claim is modeled to be exponentially distributed with a mean claim amount of $1000. The company considers offering a policy with a deductible amount of $250 (i.e., if damage occurs, the company will pay the amount of damage from that individual claim that is in excess of $250). The company charges an aggregate premium (divided equally among all policy holders) that is one standard deviation larger than the expected aggregate claim. What percentage reduction (nearest 5%) in premium results if all policyholders switch from full coverage to the coverage with $250 deductible?

(A) 10%

(B) 15%

(C) 20%

(D) 25%

(E) 30%

2.  In a group insurance scheme, the claim per member has a normal distribution with a mean of $\mu$ and a variance of $\sigma^2$. Claims by members of the group are independent. The insurer has determined that for a group of 100 members, a premium of $P$ per member would result in a probability of .95 that aggregate claims would be less than total premium collected. The insurer has also determined that if the group were of size $n$, then the same premium of $P$ per member would give a probability of .99 that aggregate claims would be less than total premium collected. What is $n$?

(A) 120

(B) 140

(C) 160

(D) 180

(E) 200

3.  After a study of workdays missed in a year due to illness per employee in a particular company, the following information has been determined:

|   | Female | Male  |
| --- | --- | --- |
|  Mean | 4 | 7  |
|  Variance | 30 | 20  |

The number of workdays missed in a year by a given employee has been determined to be independent of the number of workdays missed by any other employee. In a randomly chosen department of $N$ employees, the number of female employees is (discretely) uniformly distributed between 0 and $N$. If $X$ is the number of workdays missed per year in a randomly selected department with 20 employees, what is $E[X] + \sqrt{\text{Var}[X]}$?

(A) 131

(B) 135

(C) 139

(D) 143

(E) 144

4.  Aggregate claims $S$ follow a compound distribution with a Poisson frequency distribution $N$ with mean 1, and a geometric severity distribution $X$ with probability function

$$
P(X = j) = \frac{\beta^j}{(1 + \beta)^{1 + j}}
$$

for $j = 0,1,2,\ldots$. It is found that $E[S \mid S > 0] = \frac{1}{2 - 2e^{-1/3}}$.

Determine $E(X)$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 263 -->

248
Section 16 Aggregate Models - Compound Distributions

5. ☑ $S_{1}$ has a compound distribution with frequency $N$ and severity $X_{1}$ and $S_{2}$ has a compound distribution with frequency $N$ and severity $X_{2}$. $N$ is from the $(a,b,0)$ class of distributions. $X_{1}$ has an exponential distribution with mean $\theta$, and the mean and variance of $S_{1}$ are 72 and 2268. $X_{2}$ has a uniform distribution on the interval $(0,\theta)$ (same value of $\theta$ as $X_{1}$), and the mean and variance of $S_{2}$ are 36 and 351.

Find $P(N = 0)$.

6. ☑ For an insurance portfolio:

(i) The number of claims has the probability distribution

|  n | 0 | 1 | 2 | 3  |
| --- | --- | --- | --- | --- |
|  p_{n} | 0.1 | 0.4 | 0.3 | 0.2  |

(ii) Each claim amount has a Poisson distribution with mean 3; and
(iii) The number of claims and claim amounts are mutually independent.

Calculate the variance of aggregate claims.

(A) 4.8
(B) 6.4
(C) 8.0
(D) 10.2
(E) 12.4

7. ☑ For an insurance portfolio:

(i) the number of claims has the probability distribution

$$
P [ N = 0 ] = 0.4, \ P [ N = 1 ] = 0.3, \ P [ N = 2 ] = 0.2, \ P [ N = 3 ] = 0.1
$$

(ii) each claim amount has a Poisson distribution with mean 4; and
(iii) the number of claims and claim amounts are mutually independent.

Determine the variance of aggregate claims.

(A) 8
(B) 12
(C) 16
(D) 20
(E) 24

8. ☑ An insurer issues a portfolio of 100 automobile insurance policies. Of these 100 policies, one-half have a deductible of 10 and the other half have a deductible of 0. The insurance policy pays the amount of damage in excess of the deductible subject to a maximum of 125 per accident. Assume:

(i) the number of automobile accidents per year per policy has a Poisson distribution with mean 0.03 : and
(ii) given that an accident occurs, the amount of vehicle damage has the distribution:

$$
P [ X = 30 ] = P [ X = 150 ] = P [ X = 200 ] = \frac{1}{3}
$$

Compute the total amount of claims the insurer expects to pay in a single year.

(A) 270
(B) 275
(C) 280
(D) 285
(E) 295

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 264 -->

Section 16 Problem Set
249

9. ☑ Let $S$ be the aggregate claims for a collection of insurance policies. You are given: $G$ is the premium with a relative security loading of $\theta(\theta$ is the proportion by which premium is above expected claims); $S$ has a compound Poisson distribution with Poisson parameter $\lambda$ and severity $X$; and $R = \frac{S}{G}$ (the loss ratio). Which of the following is an expression for $Var[R]$?

(A) $\frac{E[X^2]}{E[X]} \times \frac{1}{1 + \theta}$

(B) $\frac{E[X^2]}{(E[X])^2} \times \frac{1}{\lambda(1 + \theta)}$

(C) $\frac{(E[X^2])^2}{(E[X])^2} \times \frac{1}{\lambda(1 + \theta)}$

(D) $\frac{E[X^2]}{(E[X])^2} \times \frac{1}{\lambda(1 + \theta)^2}$

(E) $\frac{(E[X^2])^2}{(E[X])^2} \times \frac{1}{\lambda(1 + \theta)^2}$

10. ☑ You are the producer for the television show Actuarial Idol. Each year, 1000 actuarial clubs audition for the show. The probability of a club being accepted is 0.20. The number of members of an accepted club has a distribution with mean 20 and variance 20. Club acceptances and the numbers of club members are mutually independent. Your annual budget for persons appearing on the show equals 10 times the expected number of persons plus 10 times the standard deviation of the number of persons. Calculate your annual budget for persons appearing on the show.

(A) 42,600

(B) 44,200

(C) 45,800

(D) 47,400

(E) 49,000

11. ☑ A company has a machine that occasionally breaks down. An insurer offers a warranty for this machine. The number of breakdowns and their costs are independent. The number of breakdowns each year is given by the following distribution:

|  # of breakdowns | Probability  |
| --- | --- |
|  0 | 50 %  |
|  1 | 20 %  |
|  2 | 20 %  |
|  3 | 10 %  |

The cost of each breakdown is given by the following distribution:

|  Cost | Probability  |
| --- | --- |
|  1,000 | 50%  |
|  2,000 | 10%  |
|  3,000 | 10%  |
|  5,000 | 30%  |

To reduce costs, the insurer imposes a per claim deductible of 1,000. Compute the standard deviation of the insurer's losses for this year.

(A) 1,359

(B) 2,280

(C) 2,919

(D) 3,092

(E) 3,434

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 265 -->

250
Section 16 Aggregate Models - Compound Distributions

12. ☑ For aggregate claims $S = \sum_{i=1}^{N} X_i$, you are given:

(i) $X_i$ has distribution $f_X(1) = p, f_X(2) = 1 - p$.

(ii) $\Lambda$ is a Poisson random variable with parameter $\frac{1}{p}$;

(iii) given $\Lambda = \lambda, N$ is Poisson with parameter $\lambda$;

(iv) the number of claims and claim amounts are mutually independent; and

(v) $Var[S] = \frac{19}{2}$.

Determine $p$.

(A) $\frac{1}{6}$

(B) $\frac{1}{5}$

(C) $\frac{1}{4}$

(D) $\frac{1}{3}$

(E) $\frac{1}{2}$

13. ☑ Daily claim counts are modeled by the negative binomial distribution with mean 8 and variance 15. Severities have a mean 100 and variance 40,000. Severities are independent of each other and of the number of claims. Let $\sigma$ be the standard deviation of a day’s aggregate losses. On a certain day, 13 claims occurred, but you have no knowledge of their severities. Let $\sigma'$ be the standard deviation of that day’s aggregate losses, given that 13 claims occurred.

Calculate $\frac{\sigma}{\sigma'} - 1$.

(A) Less than $-7.5\%$

(B) At least $-7.5\%$, but less than 0

(C) 0

(D) More than 0, but less than $7.5\%$

(E) At least $7.5\%$

14. ☑ The number of auto vandalism claims reported per month at Sunny Daze Insurance Company (SDIC) has mean 110 and variance 750. Individual losses have mean 1101 and standard deviation 70. The number of claims and the amounts of individual losses are independent. Using the normal approximation, calculate the probability that SDIC’s aggregate auto vandalism losses reported for a month will be less than 100,000.

(A) 0.24

(B) 0.31

(C) 0.36

(D) 0.39

(E) 0.49

15. ☑ For an aggregate loss distribution $S$:

(i) The number of claims has a negative binomial distribution with $r = 16$ and $\beta = 6$.

(ii) The claim amounts are uniformly distributed on the interval (0,8).

(iii) The number of claims and claim amounts are mutually independent.

Using the normal approximation for aggregate losses, calculate the premium such that the probability that aggregate losses will exceed the premium is $5\%$.

(A) 500

(B) 520

(C) 540

(D) 560

(E) 580

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 266 -->

Section 16 Problem Set
251

16. You are asked to price a Workers’ Compensation policy for a large employer. The employer wants to buy a policy from your company with an aggregate limit of 150% of total expected loss. You know the distribution for aggregate claims is Lognormal. You are also provided with the following:

|   | Mean | Standard Deviation  |
| --- | --- | --- |
|  Number of Claims | 50 | 12  |
|  Amount of individual loss | 4,500 | 3,000  |

Calculate the probability that the aggregate loss will exceed the aggregate limit.

(A) Less than 3.5%
(B) At least 3.5%, but less than 4.5%
(C) At least 4.5%, but less than 5.5%
(D) At least 5.5%, but less than 6.5%
(E) At least 6.5%

17. For aggregate losses, $S$:

(i) The number of losses has a negative binomial distribution with mean 3 and variance 3.6.
(ii) The common distribution of the independent individual loss amounts is uniform from 0 to 20.

Calculate the 95-th percentile of the distribution of $S$ using the normal approximation.

(A) 61
(B) 63
(C) 65
(D) 67
(E) 69

18. An insurance policy provides full coverage for the aggregate losses of the Widget Factory. The number of claims for the Widget Factory follows a negative binomial distribution with mean 25 and coefficient of variation 1.2. The severity distribution is given by a lognormal distribution with mean 10,000 and coefficient of variation 3. To control losses, the insurer proposes that the Widget Factory pay coinsurance of 20% of the cost of each loss. Calculate the reduction in the 95 th percentile of the normal approximation of the insurer’s loss.

(A) Less than 5%
(B) At least 5%, but less than 15%
(C) At least 15%, but less than 25%
(D) At least 25%, but less than 35%
(E) At least 35%

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 267 -->

Section 16 Aggregate Models - Compound Distributions

19. ☑ The mean annual number of claims is 103 for a group of 10,000 insureds. The individual losses have an observed mean and standard deviation of 6,382 and 1,781, respectively. The standard deviation of the aggregate claims is 22,874. Calculate the variance of the annual number of claims.

(A) 1.47
(B) 2.17
(C) 4.82
(D) 21.73
(E) 47.23

20. ☑ Annual losses for the New Widget Factory can be modeled using a Poisson frequency model with mean of 100 and an exponential severity model with mean of $10,000. An insurance company agrees to provide coverage for that portion of any individual loss that exceeds $25,000. Calculate the standard deviation of the insurer's annual aggregate claim payments.

(A) Less than $36,000
(B) At least $36,000, but less than $37,000
(C) At least $37,000, but less than $38,000
(D) At least $38,000, but less than $39,000
(E) $39,000 or more

21. ☑ The number of accidents reported to a local insurance adjusting office is a Poisson process with parameter $\lambda = 3$ claims per hour. The number of claimants associated with each reported accident follows a negative binomial distribution with parameters $r = 3$ and $\beta = 0.75$. If the adjusting office opens at 8:00 a.m., calculate the variance in the distribution of the number of claimants before noon.

(A) 9
(B) 16
(C) 47
(D) 108
(E) 189

22. ☑ An insurance company has two independent portfolios. In Portfolio A, claims occur with a Poisson frequency of 2 per week and severities are distributed as a Pareto with mean 1,000 and standard deviation 2,000. In Portfolio B, claims occur with a Poisson frequency of 1 per week and severities are distributed as a lognormal with mean 2,000 and standard deviation 4,000. Determine the standard deviation of the combined losses for the next week.

(A) Less than 5,500
(B) At least 5,500, but less than 5,600
(C) At least 5,600, but less than 5,700
(D) At least 5,700, but less than 5,800
(E) 5,800 or more

23. ☑ The number of annual losses has a Poisson distribution with a mean of 5. The size of each loss has a two parameter Pareto distribution with $\theta = 10$ and $\alpha = 2.5$. An insurance for the losses has a deductible of 5 per loss.

Calculate the expected value of the aggregate annual payments for this insurance.

(A) 8
(B) 13
(C) 18
(D) 23
(E) 28

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 268 -->

Section 16 Problem Set
253

24. ☑ In a CCRC, at the start each month, residents are in one of the following three states: Independent Living (State #1), Temporary in a Health Center (State #2) or Permanently in a Health Center (State #3). Transitions between states occur at the end of the month. If a resident receives a physical therapy, the number of sessions that the resident receives in a month has a geometric distribution with a mean which depends on the state in which the resident begins the month. The numbers of sessions are independent. The number in each state at the beginning of a given month, the probability of needing physical therapy in the month, and the mean number of sessions received for residents receiving therapy are displayed in the following table:

|  State # | Number in State | Probability of needing therapy | Mean number of visits  |
| --- | --- | --- | --- |
|  1 | 400 | 0.2 | 2  |
|  2 | 300 | 0.5 | 15  |
|  3 | 200 | 0.3 | 9  |

Using the normal approximation for the aggregate distribution, calculate the probability that more than 3000 physical therapy session will be required for the given month.

(A) 0.21
(B) 0.27
(C) 0.34
(D) 0.42
(E) 0.50

25. ☑ At the beginning of each round of a game of chance the player pays 12.5. The player then rolls one die with outcome N. The player then rolls N dice and wins an amount equal to the total of the numbers showing on the N dice. All dice have 6 sides and are fair. Using the normal approximation, calculate the probability that a player starting with 15,000 will have at least 15,000 after 1000 rounds.

(A) 0.01
(B) 0.04
(C) 0.06
(D) 0.09
(E) 0.12

26. ☑ The following information is known about a consumer electronics store:

- The number of people who make some type of purchase follows a Poisson distribution with a mean of 100 per day.
- The number of televisions bought by a purchasing customer follows a Negative Binomial distribution with parameters $r = 1.1$ and $\beta = 1.0$.

Using the normal approximation, calculate the minimum number of televisions the store must have in inventory at the beginning of each day to ensure that the probability of its inventory being depleted during the day is no more than $1.0\%$.

(A) Fewer than 138
(B) At least 138, but fewer than 143
(C) At least 143, but fewer than 148
(D) At least 148, but fewer than 153
(E) At least 153

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 269 -->

254
Section 16 Aggregate Models - Compound Distributions

27. ☑ You are given:

|  Number of Claims | Probability | Claim Size | Probability  |
| --- | --- | --- | --- |
|  0 | 1/5 |  |   |
|  1 | 3/5 | 25 | 1/3  |
|   |   |  150 | 2/3  |
|  2 | 1/5 | 50 | 2/3  |
|   |   |  200 | 1/3  |

Claim sizes are independent. Determine the variance of the aggregate loss.

(A) 4,050
(B) 8,100
(C) 10,500
(D) 12,510
(E) 15,612

28. ☑ On January 1, 2005, Dreamland Insurance sold 10,000 insurance policies that pay $100 for each day in 2005 that a policyholder is in the hospital. The following assumptions were used in pricing the policies:

- The probability that a given policyholder will be hospitalized during the year is 0.05. No policyholder will be hospitalized more than one time during the year.
- If a policyholder is hospitalized, the number of days spent in the hospital follows a lognormal distribution with $\mu = 1.039$ and $\sigma = 0.833$.

Using the normal approximation, calculate the premium per policy such that there is a 90% probability that the total premiums will exceed total losses.

(A) Less than 21.20
(B) At least 21.20, but less than 21.50
(C) At least 21.50, but less than 21.80
(D) At least 21.80, but less than 22.10
(E) At least 22.10

29. ☑ Computer maintenance costs for a department are modeled as follows:

(i) The distribution of the number of maintenance calls each machine will need in a year is Poisson with mean 3.
(ii) The cost for a maintenance call has mean 80 and standard deviation 200.
(iii) The number of maintenance calls and the costs of the maintenance calls are all mutually independent.

The department must buy a maintenance contract to cover repairs if there is at least a 10% probability that aggregate maintenance costs in a given year will exceed 120% of the expected costs. Using the normal approximation for the distribution of the aggregate maintenance costs, calculate the minimum number of computers needed to avoid purchasing a maintenance contract.

(A) 80
(B) 90
(C) 100
(D) 110
(E) 120

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 270 -->

Section 16 Problem Set
255

30. ☑ Two types of insurance claims are made to an insurance company. For each type, the number of claims follows a Poisson distribution and the amount of each claim is uniformly distributed as follows:

|  Type of Claim | Poisson Parameter λ for Number of Claims | Range of Each Claim Amount  |
| --- | --- | --- |
|  I | 12 | (0,1)  |
|  II | 4 | (0,5)  |

The numbers of claims of the two types are independent and the claim amounts and claim numbers are independent.

Calculate the normal approximation to the probability that the total of claim amounts exceeds 18.

(A) 0.37
(B) 0.39
(C) 0.41
(D) 0.43
(E) 0.45

31. ☑ A towing company provides all towing services to members of the City Automobile Club. You are given:

(i) Towing Distance  Towing Cost  Frequency
0–9.99 miles        80         50 %
10–29.99 miles     100        40 %
30+ miles          160        10 %

(ii) The automobile owner must pay 10% of the cost and the remainder is paid by the City Automobile Club.

(iii) The number of towings has a Poisson distribution with mean of 1000 per year.

(iv) The number of towings and costs of individual towings are all mutually independent.

Using the normal approximation for the distribution of aggregate towing costs, calculate the probability that the City Automobile Club pays more than 90,000 in any given year.

(A) 3%
(B) 10%
(C) 50%
(D) 90%
(E) 97%

32. ☑ The number of claims in a period has a geometric distribution with mean 4. The amount of each claim $X$ follows

$$
P(X = x) = 0.25, x = 1,2,3,4.
$$

The number of claims and the claim amounts are independent. $S$ is the aggregate claim amount in the period.

Calculate $F_S(3)$.

(A) 0.27
(B) 0.29
(C) 0.31
(D) 0.33
(E) 0.35

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 271 -->

256 Section 16 Aggregate Models - Compound Distributions

33. ☑ Frequency of losses follows a binomial distribution with parameters $m = 1000$ and $q = 0.3$. Severity follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 500$.

Calculate the standard deviation of the aggregate losses.

(A) Less than 7000
(B) At least 7000, but less than 7500
(C) At least 7500, but less than 8000
(D) At least 8000, but less than 8500
(E) At least 8500

34. ☑ You are given the following information for a group of policyholders:

- The frequency distribution is negative binomial with $r = 3$ and $\beta = 4$.
- The severity distribution is Pareto with $\alpha = 2$ and $\theta = 2000$.

Calculate the variance of the number of payments if a $500 deductible is introduced.

(A) Less than 30
(B) At least 30, but less than 40
(C) At least 40, but less than 50
(D) At least 50, but less than 60
(E) At least 60

35. ☑ You are given:

- Annual frequency follows a Poisson distribution with mean 0.3.
- Severity follows a normal distribution with $F(100,000) = 0.6$.

Calculate that probability that there is at least one loss greater than 100,000 in a year.

(A) Less than 11%
(B) At least 11%, but less than 13%
(C) At least 13%, but less than 15%
(D) At least 15%, but less than 17%
(E) At least 17%

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 272 -->

Section 16 Problem Set
257

36. ☑ An insurance company pays claims at a Poisson rate of 2,000 per year. Claims are divided into three categories: “minor”, “major”, and “severe”, with payment amounts of $1,000, $5,000, and $10,000, respectively. The proportion of “minor” claims is 50%. The total expected claim payments per year is $7,000,000. What proportion of claims are “severe”?

(A) Less than 11%
(B) At least 11%, but less than 12%
(C) At least 12%, but less than 13%
(D) At least 13%, but less than 14%
(E) 14% or more

37. ☑ You are given:

(i) Aggregate losses follow a compound model.
(ii) The claim count random variable has mean 100 and standard deviation 25.
(iii) The single-loss random variable has mean 20,000 and standard deviation 5000.

Determine the normal approximation of the probability that aggregate claims exceed 150% of expected losses.

(A) 0.023
(B) 0.056
(C) 0.079
(D) 0.092
(E) 0.159

38. ☑ Lucky Tom deposits the coins he finds on the way to work according to a Poisson process with a mean of 22 deposits per month.

5% of the time, Tom deposits coins worth a total of 10.
15% of the time, Tom deposits coins worth a total of 5.
80% of the time, Tom deposits coins worth a total of 1.

The amounts deposited are independent, and are independent of the number of deposits. Calculate the variance of the monthly deposits.

(A) 180
(B) 210
(C) 240
(D) 270
(E) 30

39. ☑ Speedy Delivery Company makes deliveries 6 days a week. Accidents involving Speedy vehicles occur according to a Poisson process with a rate of 3 per day and are independent. In each accident, damage to the contents of Speedy’s vehicle is distributed as follows:

|  Amount of damage | Probability  |
| --- | --- |
|  $ 0 | 1 / 4  |
|  $ 2,000 | 1 / 2  |
|  $ 8,000 | 1 / 4  |

Using the normal approximation, calculate the probability that Speedy’s weekly aggregate damages will not exceed $63,000.

(A) 0.24
(B) 0.31
(C) 0.54
(D) 0.69
(E) 0.76

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 273 -->

258
Section 16 Aggregate Models - Compound Distributions

40. ☑ On Time Shuttle Service has one plane that travels from Appleton to Zebrashire and back each day. Flights are delayed at a Poisson rate of two per month. Each passenger on a delayed flight is compensated $100. The numbers of passengers on each flight are independent and distributed with mean 30 and standard deviation 50. (You may assume that all months are 30 days long and that years are 360 days long). Calculate the standard deviation of the annual compensation for the delayed flights.

(A) Less than 25,000
(B) At least 25,000, but less than 50,000
(C) At least 50,000, but less than 75,000
(D) At least 75,000, but less than 200,000
(E) At least 200,000

41. ☑ You are given:

|   | Mean | Standard Deviation  |
| --- | --- | --- |
|  Number of claims | 8 | 3  |
|  Individual Losses | 10,000 | 3,937  |

Using the normal approximation, determine the probability that the aggregate loss will exceed 150% of the expected loss.

(A) $\Phi(1.25)$
(B) $\Phi(1.5)$
(C) $1 - \Phi(1.25)$
(D) $1 - \Phi(1.5)$
(E) $1.5\Phi(1)$

42. ☑ The normal approximation is applied to a compound Poisson distribution with Poisson parameter $\lambda$. The severity random variable is uniform on the interval $[0, \theta]$. Find the minimum value of $\lambda$ for which $P(S < 0)$ is at most 0.01 (to the nearest 0.1).

(A) 7.0
(B) 7.2
(C) 7.4
(D) 7.6
(E) 7.8

43. ☑ Taxicabs leave a hotel with a group of passengers at a Poisson rate $\lambda = 10$ per hour. The number of people in each group taking a cab is independent and has the following probabilities:

|  Number of People | Probability  |
| --- | --- |
|  1 | .60  |
|  2 | .30  |
|  3 | .10  |

Using the normal approximation, calculate the probability that at least 1050 people leave the hotel in a cab during a 72-hour period.

(A) 0.60
(B) 0.65
(C) 0.70
(D) 0.75
(E) 0.80

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 274 -->

Section 16 Problem Set
259

44. ☑ A compound claim distribution is analyzed and it is decided to model the distribution of $S$ by using the geometric distribution for $N$ (claim number) and the gamma distribution for $X$ (claim amount). With this model it is found that $E[S] = 16$, $Var[S] = 328$ and $Var[N] = 20$. An alternative model is proposed in which the distribution of $N$ is Poisson with the same mean as the geometric distribution for $N$ in the first model. The claim amount distribution in the new model is the same gamma distribution as in the old model, and the mean aggregate claims in the new model is the same as in the old model (16). What is the variance of the aggregate claims random variable in the new model?

(A) 18
(B) 36
(C) 54
(D) 72
(E) 90

45. ☑ The claims department of an insurance company receives envelopes with claims for insurance coverage at a Poisson rate of $\lambda = 50$ envelopes per week. For any period of time, the number of envelopes and the numbers of claims in the envelopes are independent. The numbers of claims in the envelopes have the following distribution:

|  Number of Claims | Probability  |
| --- | --- |
|  1 | 0.20  |
|  2 | 0.25  |
|  3 | 0.40  |
|  4 | 0.15  |

Using the normal approximation, calculate the $90^{th}$ percentile of the number of claims received in 1 weeks.

(A) Less than 1700
(B) At least 1700, but less than 1720
(C) At least 1720, but less than 1740
(D) At least 1740, but less than 1760
(E) At least 1760

46. ☑ Bob is a street musician and is paid by passersby who appreciate his music and throw money into his hat. Bob estimates that the amount of money he receives in one hour is a compound Poisson distribution with an average frequency of 4 contributions to his hat per hour. The individual amount thrown into his hat is either $1, $2 or $5, and when someone throws money into his hat there is a $\frac{1}{2}$ probability that the amount will be $1, a $\frac{1}{3}$ probability that the amount will be $2, and a $\frac{1}{6}$ probability that the amount will be $5. Bob chooses a location in front of a liquor store, but the liquor store requires that Bob pay the store up to the first $3 Bob receives in the hour. Determine the expected amount that Bob receives in an hour, after paying the store.

(A) Less than $4.00
(B) At least $4.00 but less than $4.50
(C) At least $4.50 but less than $5.00
(D) At least $5.00 but less than $5.50
(E) At least $5.50

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 275 -->

260
Section 16 Aggregate Models - Compound Distributions

# Section 16 Problem Set Solutions

1. The number of claims occurring in a day will be denoted $N$, a Poisson random variable with mean 20. The amount of an individual claim will be denoted $X$, an exponential random variable with mean 1000. The cost per loss (or cost per individual claim) when a deductible of 250 is applied is $(X - 250)_+$. We denote by $S$ the aggregate daily claim when no deductible is applied to individual claims and we denote by $S'$ the aggregate daily claim when the deductible of 250 is applied to individual claims. Both $S$ and $S'$ have compound Poisson distributions.

$$
E[S] = E[N] \times E[X] = \lambda \times E[X] = \lambda \times p_1 = 20 \times 1000 = 20,000 \text{ and}
$$

$$
Var[S] = \lambda \times E[X^2] = \lambda \times p_2 = 20 \times 2,000,000 = 40,000,000
$$

(an exponential random variable $X$ with mean $E[X] = \mu$, has second moment $E[X^2] = 2\mu^2$).

Also, $E[S'] = \lambda \times E[(X - 250)_+]$ and $Var[S'] = \lambda \times E[(X - 250)_+^2]$.

We have $E[(X - 250)_+] = \int_{250}^{\infty} (x - 250) \times f_X(x) \, dx = \int_{250}^{\infty} [1 - F_X(x)] \, dx$

$$
= \int_{250}^{\infty} e^{-0.001x} \, dx = 1000e^{-0.25} = 778.80.
$$

Alternatively, we know that if $X$ has an exponential distribution with mean $\mu$ then the cost per payment random variable with deductible $d$ is the conditional distribution of $X - d$ given $X > d$ and also has an exponential distribution with mean $\mu$. We saw earlier in this study guide that $E[X - d|X > d] = \frac{E[(X - d)_+]}{P[X > d]}$ so that

$$
E[(X - d)_+] = E[X - d|X > d] \times P[X > d] = \mu \times e^{-d/\mu}.
$$

In this example that results in $E[(X - 250)_+] = 1000 \times e^{-250/1000} = 778.80$.

Following the same approach we saw in the previous paragraph, we have

$$
E[(X - 250)_+^2] = E[(X - 250)^2|X > 250] \times P[X > 250].
$$

Since the conditional distribution of $X - 250$ given $X > 250$ is exponential with mean 1000, this results in $E[(X - 250)_+^2] = 2 \times 1000^2 \times e^{-250/1000} = 1,557,602$.

Note that we can find $E[(X - 250)_+]$ and $E[(X - 250)_+^2]$ from

$$
E[(X - 250)_+] = \int_{250}^{\infty} (x - 250) \times f_X(x) \, dx = \int_{250}^{\infty} [1 - F_X(x)] \, dx = \int_{250}^{\infty} e^{-0.001x} \, dx = 1000e^{-0.25}
$$

and $E[(X - 250)_+^2] = \int_{250}^{\infty} (x - 250)^2 \times e^{-x} \, dx$. This last integral requires either a change of variable or integration by parts.

It follows that $E[S'] = 20 \times (778.80) = 15,576$ and

$$
Var[S'] = 20 \times (1,557,602) = 31,152,031.
$$

The (daily) premium with no deductible is $20,000 + \sqrt{40,000,000} = 26,325$, and the premium with the $250$ deductible is $15,526 + \sqrt{31,152,031} = 21,157$. The reduction is 5,168, which is $\frac{5,168}{26,325} \approx 0.196$, or $19.6\%$.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 276 -->

Section 16 Problem Set Solutions
261

2. For a normal random variable with mean $\mu$ and standard deviation $\sigma$, the 95 -th percentile is $\mu + 1.645\sigma$, and the 99 -th percentile is $\mu + 2.326\sigma$. The total claim distribution for 100 independent members would be the sum of 100 independent normal random variables each with mean $\mu$ and variance $\sigma^2$, so the total claim distribution would be normal with mean $100\mu$ and variance $100\sigma^2$, with a similar distribution for the total claim for $n$ members (replace 100 with $n$)

Then $100P = 100\mu + 10(1.645)\sigma \rightarrow P = \mu + .1645\sigma$ and $nP = n\mu + \sqrt{n}(2.326)\sigma$.

It follows that $P = \mu + \frac{2.326\sigma}{\sqrt{n}}$. Thus, $\frac{2.326\sigma}{\sqrt{n}} = .1645\sigma \rightarrow n = 200$.

Answer E

3. Let $N_F$ denote the number of females in the department. Then $E[N_F] = 10$ and

$Var[N_F] = \frac{21^2 - 1}{12} = 36.6667$. The mean of $X$ can be found from $E[X] = E[E[X \mid N_F]]$.

If the department has $N_F$ female employees, then there are

$20 - N_F$ male employees and $E[X \mid N_F] = 4 \times N_F + 7 \times (20 - N_F)$.

Thus, $E[X] = E[140 - 3 \times N_F] = 140 - 3 \times 10 = 110$.

The variance of $X$ can be found from $Var[X] = Var[E[X \mid N_F]] + E[Var[X \mid N_F]]$.

But $Var[E[X \mid N_F]] = Var[140 - 3 \times N_F] = 9 \times Var[N_F] = 330$.

With $N_F$ female employees and $20 - N_F$ male employees, the variance of the total number of workdays missed in a year for the entire department will be $30 \times N_F + 20 \times (20 - N_F)$ (the sum of the variances for the individuals, since number of workdays missed is independent from one employee to another), thus,

$E[Var[X \mid N_F]] = E[400 + 10 \times N_F] = 500$.

Then, $Var[X] = 830$, and $E[X] + \sqrt{Var[X]} = 138.8$

Answer C

4. $E(X) = \beta$. $S$ is a non-negative integer-valued random variable with probability function $P[S = k] = g_k$.

$$
E[S \mid S > 0] = \sum_{k=1}^{\infty} k \times P[S = k \mid S > 0] = \sum_{k=1}^{\infty} k \times \frac{P[S = k]}{1 - P[S = 0]} = \frac{E[S]}{1 - P[S = 0]}
$$

The severity distribution is geometric with $P[X = 0] = \frac{1}{1 + \beta}$.

$$
E(S) = E(N) \times E(X) = 1 \times \beta = \beta
$$

$$
\begin{aligned}
P[S = 0] &amp;= g_0 = \sum_{k=0}^{\infty} P[S = 0 \mid N = k] \times P[N = k] \\
&amp;= \sum_{k=0}^{\infty} P\left[X_1 = 0 \cap X_2 = 0 \cap \cdots \cap X_k = 0 \mid N = k\right] \times P[N = k] \\
&amp;= \sum_{k=0}^{\infty} \frac{\left(\frac{1}{1+\beta}\right)^k \times e^{-1} \times 1^k}{k!} \\
&amp;= e^{-1} \times e^{1/(1+\beta)} = e^{-\beta/(1+\beta)} \\
\end{aligned}
$$

$$
E[S \mid S > 0] = \frac{E(S)}{1 - P[S = 0]} = \frac{\beta}{1 - e^{-\beta/(1+\beta)}} = \frac{1}{2 - 2e^{-1/3}} = \frac{5}{1 - e^{-3/(1+5)}}
$$

We see that $\beta = .5$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 277 -->

Section 16 Aggregate Models - Compound Distributions

5. $E(S_{1}) = E(N)\times E(X_{1}) = E(N)\times \theta = 72$ (Eq. 1)

$$
\begin{array}{l}
\operatorname{Var}(S_{1}) = E(N) \times \operatorname{Var}(X_{1}) + \operatorname{Var}(N) \times \left[E(X_{1})\right]^{2} = \left[E(N) + \operatorname{Var}(N)\right] \times \theta^{2} = 2268 \text{ (Eq. 2)} \\
E(S_{2}) = E(N) \times E(X_{2}) = E(N) \times \frac{\theta}{2} = 36 \text{ (Eq. 3)} \\
\operatorname{Var}(S_{2}) = E(N) \times \operatorname{Var}(X_{2}) + \operatorname{Var}(N) \times \left[E(X_{2})\right]^{2} E(N) \times \frac{\theta^{2}}{12} + \operatorname{Var}(N) \times \frac{\theta^{2}}{4} = 351 \text{ (Eq. 4)}
\end{array}
$$

From Equations 2 and 4, we get $2 \times \operatorname{Var}(N) \times \theta^2 = 1944$

so that $\operatorname{Var}(N) \times \theta^2 = 972$, and then from equation 2 we have $E(N) \times \theta^2 = 1296$.

Now from Equation 1, we get $\theta = \frac{E(N) \times \theta^2}{E(N) \times \theta} = \frac{1296}{72} = 18$.

From this we get $E(N) = 4$ and $\operatorname{Var}(N) = 3$.

Since $N$ is in the $(a,b,0)$ class, it must be either Poisson, Negative Binomial or Binomial. Binomial is the only one of these with $\operatorname{Var}(N) < E(N)$,

so $N$ is binomial. If the parameters of $N$ are $m$ and $q$,

then $mq = 4$ and $mq(1 - q) = 3$, so that $1 - q = \frac{3}{4}$, and $q = \frac{1}{4}$ and $m = 16$.

Then $P(N = 0) = \binom{16}{0} q^{0}(1 - q)^{16} - \left(\frac{3}{4}\right)^{16} = 0.0100$.

6. $\operatorname{Var}[S] = E[N] \times \operatorname{Var}[X] + \operatorname{Var}[N] \times (E[X])^2$

$$
\begin{array}{l}
E[N] = (0.4) + (2)(0.3) + (3)(0.2) = 1.6, E[N^{2}] = (0.4) + (2^{2})(0.3) + (3^{2})(0.2) = 3.4 \\
\text{and } \operatorname{Var}[N] = 3.4 - (1.6)^{2} = .84. E[X] = \operatorname{Var}[X] = 3 \\
\end{array}
$$

Then, $\operatorname{Var}[S] = (1.6)(3) + (0.84)(3^{2}) = 12.36$.

Answer E

7. $\operatorname{Var}[S] = \operatorname{Var}[N](E[X])^2 + E[N]\operatorname{Var}[X]$

$$
\begin{array}{l}
E[N] = (0)(0.4) + (1)(0.3) + (2)(0.2) + (3)(0.1) = 1 \\
\operatorname{Var}[N] = E[N^{2}] - (E[N])^{2} = 2 - 1^{2} = 1 \\
E[X] = \operatorname{Var}[X] = 4 \rightarrow \operatorname{Var}[S] = (1)(4^{2}) + (1)(4) = 20.
\end{array}
$$

Answer D

8. Let $W$ denote the annual aggregate claim from one policy with deductible 0. Then $W$ has a compound Poisson distribution, with Poisson parameter .01, and claim-per-accident distribution $X$. Then $E[W] = 0.03 \times \left[\frac{1}{3}(30 + 125 + 125)\right] = 2.8$.

Let $V$ denote the annual aggregate claim from one policy with deductible 10. Then $V$ has a compound Poisson distribution, with Poisson parameter 0.01, and claim-per-accident distribution $X$. Then $E[V] = 0.03 \times \left[\frac{1}{3}(20 + 125 + 125)\right] = 2.7$. Since there are 50 policies of each type, the expected annual claim on the insurer is $50 \times [2.8 + 2.7] = 275$.

Answer B

9. For the compound Poisson distribution $S$ with relative security loading $\theta$, $E[S] = \lambda E[X]$, $\operatorname{Var}[S] = \lambda E[X^2]$, and $G = (1 + \theta)E[S] = (1 + \theta)\lambda E[X]$

$$
\operatorname{Var}\left[\frac{S}{G}\right] = \frac{1}{G^{2}} \times \operatorname{Var}[S] = \frac{1}{[(1+\theta)\lambda E[X]]^{2}} \times (\lambda E[X^{2}]) = \frac{E[X^{2}]}{(E[X])^{2}} \times \frac{1}{\lambda(1+\theta)^{2}}.
$$

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 278 -->

Section 16 Problem Set Solutions
263

10. The number of people appearing on the show has a compound distribution with frequency $N$ that is binomial with $m = 1000$ and $q = 0.2$, and severity $X$ that has mean $E[X] = 20$ and variance $Var[X] = 20$. The mean and variance of $N$ are $E[N] = (1000)(0.2) = 200$, and $Var[N] = (1000)(0.2)(0.8) = 160$. The mean of the number appearing on the show in one year is $E[S] = E[N] \times E[X] = (1000)(0.2)(20) = 4000$, and the variance is

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = (200)(20) + (160)(20)^2 = 68,000.
$$

The standard deviation of $S$ is $\sqrt{68,000} = 261$.

The annual budget is $10(4000 + 261) = 42,610$.

Answer A

11. After the deductible is imposed on a breakdown, the cost per breakdown $X$ has distribution

$$
P[0] = 0.5, \quad P[1,000] = P[2,000] = 0.1, \quad P[4,000] = 0.3
$$

The insurer's losses in a year has a compound distribution with frequency $N$ as indicated in the question and severity $X$ given above. The variance of the insurer's total losses for the year is

$$
E[N] \times Var[X] + Var[N] \times (E[X])^2
$$

$$
E[N] = (0)(0.5) + (1)(0.2) + (2)(0.2) + (3)(0.1) = 0.9,
$$

$$
E[N^2] = (0^2)(0.5) + (1^2)(0.2) + (2^2)(0.2) + (3^2)(0.1) = 1.9, \quad Var[N] = 1.9 - (0.9)^2 = 1.09.
$$

$$
E[X] = (0)(0.5) + (1000)(0.1) + (2000)(0.1) + (4000)(0.3) = 1,500,
$$

$$
E[X^2] = (0^2)(0.5) + (1000^2)(0.1) + (2000^2)(0.1) + (4000^2)(0.3) = 5,300,000,
$$

$$
Var[X] = 5,300,000 - (1,500)^2 = 3,050,000.
$$

Then the variance of the insurer's losses for the year is

$$
(0.9)(3,050,000) + (1.09)(1,500)^2 = 5,197,500
$$

The standard deviation is $\sqrt{5,197,500} = 2,280$.

Answer B

12. $Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2$

$$
E[X] = 2 - p, \quad Var[X] = E[X^2] - (E[X])^2 = 4 - 3p - (2 - p)^2 = p - p^2
$$

$$
E[N] = E[E[N \mid \Lambda]] = E[\Lambda] = \frac{1}{p}
$$

$$
Var[N] = E[Var[N \mid \Lambda]] + Var[E[N \mid \Lambda]] = E[\Lambda] + Var[\Lambda] = \frac{1}{p} + \frac{1}{p} = \frac{2}{p}
$$

$$
Var[S] = \frac{1}{p} \times (p - p^2) + \frac{2}{p} \times (2 - p)^2 = \frac{19}{2}.
$$

The resulting quadratic equation in $p$ has roots $p = 16, \frac{1}{2}$.

Since $0 \leq p \leq 1$, it follows that $p = \frac{1}{2}$.

Answer E

13. The aggregate loss for the day, say $S$, has a compound distribution with frequency $N$ and severity $X$. The variance of $S$ is

$$
\sigma^2 = Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = (8)(40,000) + (15)(100^2) = 470,000.
$$

$$
(\sigma')^2 = Var[S \mid N = 13] = 13 \times Var[X] = (13)(40,000) = 520,000.
$$

Then, $\sigma = \sqrt{470,000} = 685.6$ and $\sigma' = \sqrt{520,000} = 721.1$

so that $\frac{\sigma}{\sigma'} - 1 = -0.049$ ($-4.9\%$).

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 279 -->

264
Section 16 Aggregate Models - Compound Distributions

14. Aggregate losses per month $S$ follow a compound distribution with frequency $N$ (number of claims) with $E[N] = 110$ and $Var[N] = 750$, and with severity (individual claim size) $Y$ with $E[Y] = 1101$ and $\sqrt{Var[Y]} = 70$. Then, $E[S] = E[N] \times E[Y] = 121,110$, and $Var[S] = E[N] \times Var[Y] + Var[N] \times (E[Y])^2 = 909,689,750 = 30,161^2$.

Using the normal approximation, we have

$$
P[S < 100,000] = P\left[\frac{S-121,110}{30,161} < \frac{100,000-121,110}{30,161}\right] = P[Z < -0.7] = 1 - \Phi(0.7) = 0.242
$$

($Z$ has a standard normal distribution)

Answer A

15. $S$ has a compound distribution with $E[N] = r\beta = 96$ and $Var[N] = r\beta(1 + \beta) = 672$, and $E[X] = 4$ and $Var[X] = \frac{8^2}{12} = 5.333$.

$E[S] = E[N] \times E[X] = 384$ and $Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 11,264$. We wish to find $c$ so that $P(S > c) = 0.05$ using the normal approximation.

$$
\frac{c - E[S]}{\sqrt{Var[S]}} = 1.645 \rightarrow c = 1.645\sqrt{11,264} + 384 = 559.
$$

Answer D

16. The aggregate loss $S$ has a compound distribution. The expected aggregate loss is

$$
E[S] = E[N] \times E[X] = 50 \times 4,500 = 225,000,
$$

and the variance of the aggregate loss is

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 3,366,000,000.
$$

The aggregate limit on the policy is $1.5 \times E[S] = 1.5 \times 225,000 = 337,500$.

Using the lognormal distribution for $S$, we have $E[S] = 225,000 = e^{\mu + \frac{1}{2}\sigma^2}$, and

$$
E[S^2] = Var[S] + (E[S])^2 = 5,399,100,000 = e^{2\mu + 2\sigma^2}.
$$

Then $\mu + \frac{\sigma^2}{2} = 12.3239$ and $2\mu + 2\sigma^2 = 24.7121$, so that $\mu = 0.0642\sigma = 0.2518$.

$$
P[S > 337,500] = 1 - \Phi\left(\frac{\ln(337,500) - 12.292}{0.2518}\right) = 1 - \Phi(1.74) = 1 - 0.9151.
$$

Answer B

17. $S$ has a compound distribution with negative binomial frequency distribution $N$ and uniform severity distribution $Y$. Then $E[S] = E[N] \times E[Y] = (3)\left(\frac{0 + 20}{2}\right) = 30$ and

$$
Var[S] = E[N] \times Var[Y] + Var[N] \times (E[Y])^2 = (3)\left(\frac{20^2}{12}\right) + (3.6)(10)^2 = 460
$$

(we have used the fact that the variance of the uniform distribution on the interval $(a, b)$ is $\frac{(b - a)^2}{12}$). Using the normal approximation to $S$, the 95th percentile of $S$ is $c$, where

$$
P[S \leq c] = P\left[\frac{S - 30}{\sqrt{460}} \leq \frac{c - 30}{\sqrt{460}}\right] = \Phi\left(\frac{c - 30}{\sqrt{460}}\right) = 0.95.
$$

Therefore, $\frac{c - 30}{\sqrt{460}} = 1.645$

so that $c = 65.3$.

Answer C

18. The frequency distribution has mean $E[N] = r\beta = 25$ and variance $Var[N] = r\beta(1 + \beta)$.

The square of the coefficient of variation of frequency is $\frac{Var[N]}{(E[N])^2} = \frac{r\beta(1 + \beta)}{(r\beta)^2} = 1.2^2 = 1.44$.

Since $r\beta = 25$, it follows that the variance of $N$ is 900.

In a similar way, we can find the variance of the severity, from $\frac{Var[X]}{(E[X])^2} = 3^2$,

and since $E[X] = 10,000$ it follows that $Var[X] = 30,000^3$. Then for aggregate loss $S$

$$
E[S] = E[N] \times E[X] = (25)(10,000) = 250,000,
$$

and variance

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2
$$

$$
= (25)(30,000^2) + (900)(10,000^2) = (1125)(10,000^2)
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 280 -->

Section 16 Problem Set Solutions
265

The 95th percentile of insurance losses before the 20% coinsurance is $C$, where $P[S \leq C] = .95$, and using the normal approximation, we get $\frac{C - 250,000}{\sqrt{1125(10,000^2)}} = 1.645$, so that $C = 801,750$.

After the coinsurance, the insurance loss is 80% of what it would have been, so $S' = 0.8S$, and $E[S'] = 0.8 \times E[S] = 200,000$, and $Var[S'] = .8^2 \times Var[S] = 0.8^2 \times 1125 \times (10,000^2)$.

Using the normal approximation, the 95th percentile of $S'$ is

$$
C' = 1.645 \times 0.8 \times \sqrt{1125(10,000^2)} + 200,000 = 641,400
$$

This problem could have been solved much more quickly with the following observation. The 95th percentile of $S$ is $C$, which is the solution of $\frac{C - E[S]}{\sqrt{Var[S]}} = 1.645$, so that

$C = E[S] + 1.645\sqrt{Var[S]}$. When we apply the 20% coinsurance, the insurer loss becomes $S' = 0.8 \times S$, with $E[S'] = 0.8 \times E[S]$ and $\sqrt{Var[S']} = 0.8 \times \sqrt{Var[S]}$, so that the 95th percentile of $S'$ is $C' = E[S'] + 1.645 \times \sqrt{Var[S']} = 0.8 \times C$. The reduction in the percentile is 20%

Answer C

19. This is an implied compound distribution $S$ with frequency $N$ and severity $X$.

We are given $E[N] = 103$, $E[X] = 6,382$, $Var[X] = 1,781^2$ and $Var[S] = 22,874^2$.

We use the relationship $Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2$ to get

$$
22,874^2 = (103)(1781^2) + Var[N] \times (6382^2), \text{ from which we get } Var[N] = 4.82
$$

Answer C

20. The insurance applies a deductible of 25,000 to each loss $Y$. The severity $Y$ is exponential with mean 10,000. The cost per loss is $(Y - 25,000)_+$, and the 2nd moment of the cost per loss is $E[(Y - 25,000)_+^2]$. This can be found from the integral

$$
\int_{25,000}^{\infty} (y - 25,000)^2 \frac{1}{10,000} e^{-y/10,000} \, dy,
$$

which can be found by using the substitution

$$
z = y - 25,0000.
$$

The integral becomes $\int_0^\infty z^2 \times \frac{1}{10,000} \times e^{-(z + 25,000)/10,000} \, dz$

$$
= e^{-2.5} \times (2 \text{nd moment of an exponential with mean } 10,000) = e^{-2.5} \times (2 \times 10,000^2).
$$

We can also find $E[(Y - 25,000)_+^2]$ by using the fact that

$$
E\left[(Y - 25,000)_+^2 \mid Y > 25,000\right] = \frac{E\left[(Y - 25,000)_+^2\right]}{1 - F_Y(25,000)},
$$

so that

$$
\begin{array}{l}
E\left[(Y - 25,000)_+^2\right] = E\left[(Y - 25,000)_+^2 \mid Y > 25,000\right] \times \left[1 - F_Y(25,000)\right] \\
= E\left[(Y - 25,000)_+^2 \mid Y > 25,000\right] \times e^{-2.5}
\end{array}
$$

Since the frequency is Poisson, the variance of the annual aggregate claim payments is

$$
E[N] \times (2 \text{nd moment of payment per claim}) = 100 \times 2 \times 10,000^2 \times e^{-2.5},
$$

and

the standard deviation is $\sqrt{100 \times 2 \times 10,000^2 \times e^{-2.5}} = 40,518$.

Answer E

21. The number of accidents reported by noon has a Poisson distribution with a mean of 12 (3 accidents per hour, on average, for 4 hours from 8 AM to noon). This is the frequency $N$. The severity $X$ for an accident is the number of claimants associated with the accident. $X$ has a negative binomial distribution with $r = 3$ and $\beta = .75$. The total number of claimants before noon is $S = X_1 + X_2 + \dots + X_N$, a compound distribution (actually, a compound Poisson distribution). The mean and the variance of $N$ are $E[N] = Var[N] = 12$, and the mean and variance of $X$ are $E[X] = r\beta = 2.25$ and $Var[X] = r\beta(1 + \beta) = 3.9375$.

Then $Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 108$.

Answer D

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 281 -->

Section 16 Aggregate Models - Compound Distributions

22. Since the portfolios have compound Poisson distributions for aggregate losses, the variance of aggregate losses for portfolio A is

$$
Var \left[ S _ {A} \right] = E \left[ N _ {A} \right] \times E \left[ X _ {A} ^ {2} \right] = E \left[ N _ {A} \right] \times \left(Var \left[ X _ {A} \right] + \left(E \left[ X _ {A} \right]\right) ^ {2}\right) = 2 \left(2000 ^ {2} + 1000 ^ {2}\right).
$$

Similarly,

$$
Var \left[ S _ {B} \right] = E \left[ N _ {B} \right] \times E \left[ X _ {B} ^ {2} \right] = E \left[ N _ {B} \right] \times \left(Var \left[ X _ {B} \right] + \left(E \left[ X _ {B} \right]\right) ^ {2}\right) = 1 \left(4000 ^ {2} + 2000 ^ {2}\right).
$$

Since the portfolios are independent, we have

$$
Var \left[ S _ {A} + S _ {B} \right] = Var \left[ S _ {A} \right] + Var \left[ S _ {B} \right] = 10,000,000 + 20,000,000 = 30,000,000.
$$

The standard deviation is  $\sqrt{30,000,000} = 5,477$ .

Answer A

23. The expected cost per loss with a deductible of 5 per loss is

$$
\begin{array}{l} E \left[ (X - 5) _ {+} \right] = E [ X ] - E [ X \wedge 5 ] = \frac {\theta}{\alpha - 1} - \left(\frac {\theta}{\alpha - 1}\right) \left[ 1 - \left(\frac {\theta}{5 + \theta}\right) ^ {\alpha - 1} \right] \\ = \frac {10}{2.5 - 1} \times \left(\frac {10}{5 + 10}\right) ^ {1.5} = 3.63 \\ \end{array}
$$

The expected aggregate payment is  $E[N] \times E[(X - 5)_+] = 5 \times 3.63 = 18.1$ .

Answer C

24. For a resident in state 1, let  $N_{1}$  be the number of therapy visits needed in a month.

$N_{1}$  is a mixture of the constant 0 with probability .8 (no therapy needed) and geometric  $X_{1}$  with mean 2 with probability 0.2. The first and second moments of a geometric distribution with mean  $\beta$  are  $\beta$  and  $\beta + 2\beta^{2}$ .

The first and second moments of  $X_{1}$  are 2 and 10. The first and second moments of  $N_{1}$  are  $0.2 \times 2 = 0.4$  and  $0.2 \times 10 = 2$  so the variance of  $N_{1}$  is  $2 - 0.4^{2} = 1.84$ .

An alternative calculation for the variance of  $Y$  is based on the following rule if  $Y$  is a mixture of 0 with probability  $1 - q$  and  $W$  with probability  $q$ . The mean of  $Y$  is  $qE[W]$ , and the variance of  $Y$  is  $qE[W^2] - (qE[W])^2 = qVar[W] + q(1 - q)(E[W])^2$ .

Using this rule with  $Y = N_{1}$  and  $W$  geometric with mean 2,

$Var[N_1] = (0.2)(2)(1 + 2) + (0.2)(0.8)(2)^2 = 1.84.$

In a similar way, if  $N_{2}$  is the number of therapy visits needed in a month for a resident in state 2, then the mean of  $N_{2}$  is  $0.5 \times 15 = 7.5$ , and the second moment of  $N_{2}$  is  $0.5 \times 465 = 232.5$ , and the variance of  $N_{2}$  is 176.25.

Again, in a similar way, the mean and second moment of  $N_{3}$  are 2.7 and  $0.3 \times 171 = 51.3$ , and the variance of  $N_{3}$  is 44.01. The mean number of visits for all residents in all states is  $(400)(0.4) + (300)(7.5) + (200)(2.7) = 2950$ , and because of independence of residents, the variance of the number of visits needed for all residents in all states is

$(400)(1.84) + (300)(176.25) + (200)(44.01) = 62,413.$

Applying the normal approximation to  $N$  (an integer), the total number of visits by all resident, we get

$$
\begin{array}{l} P [ N > 3000 ] = P \left[ \frac {N - 2950.5}{\sqrt {62,413}} > \frac {3000 - 2950.5}{\sqrt {62,413}} \right] = 1 - \Phi \left(\frac {3000 - 2950.5}{\sqrt {62,413}}\right) \\ = 1 - \Phi (0.2) = .42. \\ \end{array}
$$

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 282 -->

Section 16 Problem Set Solutions
267

25. Suppose $S$ is the amount won in a single play of the game. $S$ has a compound distribution with "frequency" $N$ (number of dice tossed) and "severity" $Y$ (number turning up on an individual die). $N$ is an integer from 1 to 6, with $P[N = n] = \frac{1}{6}$ for $n = 1, 2, \ldots, 6$.

$$
E [ N ] = \frac {7}{2}, \operatorname {V a r} [ N ] = \frac {6 ^ {2} - 1}{12} = \frac {35}{12}.
$$

$Y$ has the same distribution as $N$, since $Y$ is the outcome of a single die toss.

Then $E[S] = E[N] \times E[Y] = \left(\frac{7}{2}\right)\left(\frac{7}{2}\right) = \frac{49}{4}$, and

$$
\operatorname {V a r} [ S ] = E [ N ] \times \operatorname {V a r} [ Y ] + \operatorname {V a r} [ N ] \times (E [ Y ]) ^ {2} = \left(\frac {7}{2}\right) \left(\frac {35}{12}\right) + \left(\frac {25}{12}\right) \left(\frac {7}{2}\right) ^ {2} = 45.9375
$$

$X = \sum_{i=1}^{1000} S_i$ is the total amount won in 1000 rounds of the game.

Then $E[X] = 1000 \times E[S] = 12,250$ and since the rounds are independent of one another, $Var[S] = 1000 \times Var[X] = 45,937.5$

Since the cost is 12.5 for each play of the game, the cost for 1000 plays is 12,500. In order for the player to have at least as much as they started with after 1000 plays of the game, he must win a total of at least 12,500. We use the normal approximation with continuity correction:

$$
\begin{array}{l} P [ X \geq 12,499.5 ] = P \left[ \frac {X - 12,250}{\sqrt {45,937.5}} \geq \frac {12,499.5 - 12,250}{\sqrt {45,937.5}} \right] = P [ Z \geq 1.17 ] \\ = 1 - \Phi (1.17) = 1 - 0.879 = 0.12 \\ \end{array}
$$

Answer E

26. The number of televisions purchased in a day has a compound distribution with Poisson frequency $N$ with a mean of 100, and Negative Binomial severity $X$ with parameters $r = 1.1$ and $\beta = 1.0$. The total number of television purchased in one day, say $S$, has mean $E[S] = E[N] \times E[X] = 100(1.1)(1.0) = 110$ and variance $Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 100(1.1)(1.0)(2.0) + 100 \times 1.1^2 = 341$. We wish to find the number of televisions $k$ so that, using the normal approximation, $P[S > k] = .01$. This probability can be written as

$$
P \left[ \frac {S - 110}{\sqrt {341}} > \frac {k - 110}{\sqrt {341}} \right] = .01,
$$

so that $\frac{k - 110}{\sqrt{341}}$ is the 99th percentile of the standard normal distribution. Therefore,

$$
\frac {k - 110}{\sqrt {341}} = 2.326 \text{ and } k = 153.
$$

Answer E

27. We formulate the variance of $S$ by conditioning on $N$.

$$
\operatorname {V a r} [ S ] = \operatorname {V a r} [ E [ S \mid N ] ] + E [ \operatorname {V a r} [ S \mid N ] ].
$$

We work from the inside out. First, if $N = 0$ then $E[S \mid N = 0] = 0$,

$$
\text{if } N = 1 \text{ then } E [ S \mid N = 1 ] = (25) \left(\frac {1}{3}\right) + (150) \left(\frac {2}{3}\right) = \frac {325}{3}, \text{ and}
$$

$$
\text{if } N = 2 \text{ then } E [ S \mid N = 2 ] = 2 \left[ (50) \left(\frac {2}{3}\right) + (200) \left(\frac {1}{3}\right) \right] = 200.
$$

Therefore, $E[S \mid N] = \left\{ \begin{array}{ll} 0 &amp; \text{prob. } 1/5 \\ \frac {325}{3} &amp; \text{prob. } 3/5 \end{array} \right.$, and

$$
200 \quad \text{prob. } 1/5
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 283 -->

268

Section 16 Aggregate Models - Compound Distributions

$$
\begin{array}{l}
Var[E[S \mid N]] = \left[ (0)^2 \left(\frac{1}{5}\right) + \left(\frac{325}{3}\right)^2 \left(\frac{3}{5}\right) + (200)^2 \left(\frac{1}{5}\right) \right] \\
\quad - \left[ (0) \left(\frac{1}{5}\right) + \left(\frac{325}{3}\right) \left(\frac{3}{5}\right) + (200) \left(\frac{1}{5}\right) \right]^2 = 4017.
\end{array}
$$

If $N = 0$ then $Var[S \mid N] = 0$ (no claims),

if $N = 1$ then $Var[S \mid N = 1] = (150 - 25)^2 \left(\frac{1}{3}\right) \left(\frac{2}{3}\right) = \frac{31,250}{9}$, and

if $N = 2$ then $Var[S \mid N = 2] = 2\left[(200 - 50)^2\left(\frac{2}{3}\right)\left(\frac{1}{3}\right)\right] = 10,000$ (2 independent claims results in the variance of each claim being counted).

Therefore $Var[S \mid N] = \begin{cases} 0 &amp; \text{prob. } 1/5 \\ \frac{31,250}{9} &amp; \text{prob. } 3/5, \text{ and} \\ 10,000 &amp; \text{prob. } 1/5 \end{cases}$

$$
E[Var[S \mid N]] = (0) \left(\frac{1}{5}\right) + \left(\frac{31,250}{9}\right) \left(\frac{3}{5}\right) + (10,000) \left(\frac{1}{5}\right) = 4083.
$$

Then, $Var[S] = 4,017 + 4,083 = 8,100$.

Answer B

28. For a single policy, the number of hospitalizations in the year, $N$, is a Bernoulli random variable with $P[N = 0] = 0.95$ and $P[N = 1] = 0.05$. When a hospitalization takes place, the cost is $Y = 100X$, where $X$ has a lognormal distribution with $\mu = 1.039$ and $\sigma = 0.833$. The total cost, $S$, in 2005 for a single policy is a compound distribution based on frequency $N$ and severity $Y$. The mean and variance of $N$ are $E[N] = 0.05$, $Var[N] = 0.05 \times 0.95 = 0.0475$. The mean and second moment of $Y$ are

$$
E[Y] = 100E[X] = 100e^{\mu + \frac{1}{2}\sigma^2} = 100e^{1.039 + \frac{1}{2}(0.833^2)} = 400
$$

$$
E[Y^2] = 100^2E[X^2] = 10,0000e^{2\mu + 2\sigma^2} = 10,000e^{2.078 + 2(.833^2)} = 320,013
$$

The variance of $Y$ is $E[Y^2] - (E[Y])^2 = 160,013$.

The mean and variance of $S$ are $E[S] = E[N] \times E[Y] = 20$ and

$$
Var[S] = E[N] \times Var[Y] + Var[N] \times (E[Y])^2 = 15,601
$$

The aggregate cost for 10,000 policies is $W = S_1 + S_2 + \cdots + S_{10,000}$.

The mean and variance of $W$ are $E[W] = 10,000E[S] = 10,000 \times 20$ and

$Var[W] = 10,000 \times Var[S] = 10,000 \times 15,601$ (we assume that the policies are independent, so the variance of the sum does not involve any covariances).

We apply the normal approximation to find the fund size $F$ which satisfies the probability $P[W \leq F] = 0.9$. The probability can be written as

$$
P\left[\frac{W - E[W]}{\sqrt{Var[W]}} \leq \frac{F - 10,000 \times 20}{\sqrt{10,000 \times 15,601}}\right] = 0.9.
$$

Then $\frac{F - 10,000 \times 20}{\sqrt{10,000 \times 15,601}}$ is the 90-th percentile of the standard normal distribution, which, from the table, is 1.282. Solving for $F$ results in $F = 216,013$.

This is the premium for 10,000 policies. The premium per policy is $\frac{216,013}{10,000} = 21.60$.

This solution interprets the question as meaning that the policy will pay \$100 for each day for a hospitalization that occurs in 2005 (so that if the hospitalization occurs on Dec. 31, 2005, all days are still covered, even though the stay may carry over to 2006).

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 284 -->

Section 16 Problem Set Solutions
269

29. The annual maintenance cost for one computer, say $W$, has a compound Poisson distribution with a Poisson frequency distribution $N$ with a mean of 3 and severity distribution $X$ with mean 80 and variance 40,000. Then $E[W] = E[N] \times E[X] = (3)(80) = 240$ and $Var[W] = E[N] \times Var[X] + Var[N] \times (E[N])^2 = (3)(40,000) + (3)(80)^2 = 139,200$. With $n$ computers, the annual maintenance cost will be $T_n = W_1 + \dots + W_n$, with mean $E[T_n] = 240n$ and variance $Var[T_n] = 139,200n$

The probability that annual maintenance costs exceed $120\%$ of expected costs is

$$
P \left[ T _ {n} > 1. 2 E \left[ T _ {n} \right] \right] = P \left[ T _ {n} > 2 8 8 n \right]
$$

Applying the normal approximation, this probability is

$$
P \left[ \frac {T _ {n} - 2 4 0 n}{\sqrt {1 3 9 , 2 0 0 n}} > \frac {2 8 8 n - 2 4 0 n}{\sqrt {1 3 9 , 2 0 0 n}} \right] = 1 - \Phi (0. 1 2 8 7 \sqrt {n})
$$

A maintenance contract will be avoided if this probability is less than $10\%$.

The probability is less than $10\%$ if $\Phi (0.1287\sqrt{n}) > .9$

From the normal table, the 90th percentile of the standard normal distribution is 1.282, so that the maintenance contract will be avoided if $.1287\sqrt{n} > 1.282$, or equivalently, if $n > 99.3$.

Answer C

30. The aggregate claim distribution is the sum of two compound Poisson distributions.

$S_I$ has mean and variance $E[S_I] = 12 \times 0.5 = 6$, and $Var[S_I] = 12 \times \frac{1}{3} = 4$

We use the rule for a compound Poisson distribution that $Var[S] = E[N] \times E[X^2]$, and for the uniform distribution on $(a, b)$ the second moment is $\frac{b^3 - a^2}{3(b - a)}$.

$S_{II}$ has mean $E[S_{II}] = 4 \times 2.5 = 10$, and variance $Var[S_I] = 4 \times \frac{125}{3 \times 5} = 33.33$.

Since the two distributions are independent, the variance of $W$ is

$$
V a r [ W ] = V a r [ S _ {I} ] + V a r [ S _ {I I} ] = 4 + 3 3. 3 3 = 3 7. 3 3.
$$

The mean of $W$ is 16. Using the normal approximation to $W$, we have

$$
P [ W > 1 8 ] = P \left[ \frac {W - 1 6}{\sqrt {3 7 . 3 3}} > \frac {1 8 - 1 6}{\sqrt {3 7 . 3 3}} \right] = P [ Z > 0. 3 3 ] = 1 - \Phi (0. 3 3) = 0. 3 7.
$$

Answer A

31. The annual cost to the Club $S$ has a compound Poisson distribution with Poisson mean

$$
\lambda = 1000, \text{ and } 3\text{-point severity distribution } X = \left\{ \begin{array}{l l} 72 &amp; \text{ prob. } 0.5 \\ 90 &amp; \text{ prob. } 0.4 \\ 144 &amp; \text{ prob. } 0.1 \end{array} \right.
$$

This is $90\%$ of the towing cost.

Then for compound Poisson $S$ we have

$$
E [ S ] = \lambda \times E [ X ] = 1 0 0 0 \times [ (7 2) (0. 5) + (9 0) (0. 4) + (1 4 4) (0. 1) ] = 8 6, 4 0 0, \quad V a r [ S ] = \lambda E \left[ X ^ {2} \right]
$$

(valid only for compound Poisson) = 7,905,600

Applying the normal approximation with continuity correction to $S$ (since $X$ is an integer), we have

$$
P [ S > 9 0, 0 0 0. 5 ] = P \left[ \frac {S - 8 6 , 4 0 0}{\sqrt {7 , 9 0 5 , 6 0 0}} > \frac {9 0 , 0 0 0 . 5 - 8 6 , 4 0 0}{\sqrt {7 , 9 0 5 , 6 0 0}} \right] = 1 - \Phi (1. 2 8) = . 1 0.
$$

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 285 -->

270
Section 16 Aggregate Models - Compound Distributions

32. $S$ has a compound distribution with frequency $N$ and severity $X$.

There are a couple of approaches that can be taken to solve this problem.

The first approach uses the relationship

$$
F_S(y) = \sum_{n=0}^{\infty} P[S \leq y \mid N = n] \times P[N = n],
$$

where $N$ is the frequency distribution which is geometric with mean $\beta = 4$ in this case.

The probability function of $N$ is $P[N = n] = \frac{4^n}{6^{n+1}}, n = 0,1,2,\ldots$

Since $X$ must be at least $1$, $P[S \leq 3 \mid N = n] = 0$ for $n \geq 4$ (if there are 4 or more claims, $S$ must be at least 4). Therefore,

$$
F_S(3) = \sum_{n=0}^{\infty} P[S \leq 3 \mid N = n] \times P[N = n] = \sum_{n=0}^{3} P[S \leq 3 \mid N = n] \times P[N = n]
$$

$P[S \leq 3 \mid N = 0] = 1$ since if there are no claims, $S$ must be 0.

$P[S \leq 3 \mid N = 1] = \frac{3}{4}$ since 3 of the 4 claim amounts are $\leq 3$

$P[S \leq 3 \mid N = 2] = \frac{3}{16}$ since each pair $X_1, X_2$ of claims has $\frac{1}{4} \times \frac{1}{4} = \frac{1}{16}$ probability of occurring, and 3 of the 16 pairs results in $S \leq 3$ (the 1,1 pair, the 1,2 pair and the 2,1 pair).

$P[S \leq 3 \mid N = 3] = \frac{1}{64}$ since if there are 3 claims, the only way the total is $\leq 3$ is if all three are for amount 1 each; this probability is $\frac{1}{4} \times \frac{1}{4} \times \frac{1}{4}$. Then

$$
\begin{aligned}
F_S(3) &amp;= \sum_{n=0}^{3} P[S \leq 3 \mid N = n] \times P[N = n] \\
&amp;= (1) \left(\frac{1}{5}\right) + \left(\frac{3}{4}\right) \left(\frac{4}{25}\right) + \left(\frac{3}{16}\right) \left(\frac{16}{125}\right) + \left(\frac{1}{64}\right) \left(\frac{64}{625}\right) = 0.3456
\end{aligned}
$$

An alternative combinatorial approach is to find

$$
F_S(3) = P[S = 0] + P[S = 1] + P[S = 2] + P[S = 3].
$$

$$
P[S = 0] = P[N = 0] = \frac{1}{5}, \text{ since } S = 0 \text{ only if } N = 0
$$

$$
P[S = 1] = P[N = 1] \times P[X = 1] = \frac{4}{25} \times \frac{1}{4} = \frac{1}{25}
$$

(one claim of amount 1 is the only combination which results in $S = 1$).

$$
P[S = 2] = P[N = 1] \times P[X = 2] + P[N = 2] \times (P[X = 1])^2 = \frac{4}{25} \times \frac{1}{4} + \frac{16}{125} \times \left(\frac{1}{4}\right)^2 = \frac{6}{125}
$$

(one claim of amount 2, or two claims each of amount 1).

$$
\begin{aligned}
P[S = 3] &amp;= P[N = 1] \times P[X = 3] + P[N = 2] \times 2P[X = 1] \times P[X = 2] + P[N = 3] \times (P[X = 1])^3 \\
&amp;= \left(\frac{4}{25}\right) \left(\frac{1}{4}\right) + \left(\frac{16}{125}\right) (2) \left(\frac{1}{4}\right) \left(\frac{1}{4}\right) + \left(\frac{64}{625}\right) \left(\frac{1}{4}\right)^3 = \frac{36}{625}.
\end{aligned}
$$

Then

$$
F_S(3) = \frac{1}{5} + \frac{1}{25} + \frac{6}{125} + \frac{36}{625} = \frac{216}{625} = 0.3456.
$$

Answer E

33. Aggregate loss $S$ has a compound distribution $S$ with $E[N] = 1000 \times 0.3 = 300$,

$$
Var[N] = 1000 \times 0.3 \times 0.7 = 210 \text{ for frequency, and } E[X] = \frac{500}{3 - 1} = 250
$$

$$
E[X^2] = \frac{2 \times 500^2}{(3 - 1)(3 - 2)} \approx 250,000 \text{ and } Var[X] = 250,000 - 250^2 = 187,500 \text{ for severity}.
$$

$$
Var[X] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 69,375,000 \text{ and } \sqrt{Var[X]} = 8329.
$$

Answer D

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 286 -->

Section 16 Problem Set Solutions
271

34. The probability that a payment is above the deductible of 500 is

$1 - F(500) = \left(\frac{2000}{500 + 2000}\right)^2 = 0.64$. The negative binomial distribution satisfies the “infinite divisibility” property, which implies that the number of losses that are above the deductible, say $M$, is also negative binomial with the same $r$, and with “new $\beta$”=“old $\beta$” $\times 0.64 = 2.56$. Then $Var[M] = 3 \times 2.56 \times 3.56 = 27.34$.

Answer A

35. The Poisson distribution also satisfies the infinite divisibility property. The number of losses greater than 100,000, say $M$, has a Poisson distribution with

$$
\text{"new } \lambda" = \text{"old } \lambda" \times P[X > 100,000] = 0.3 \times 0.4 = 0.12.
$$

Probability of at least one loss greater than 100,000 in a year is

$$
P[M \geq 1] = 1 - P[M = 0] = 1 - e^{-0.12} = 0.113.
$$

Answer B

36. Let us suppose that the proportion of major claims is $p$. Then the proportion of severe claims must be $1 - 0.5 - p = 0.5 - p$ (since the three proportions must add to 1)

We expect $2000 \times .5 = 1000$ minor claims per year, $2000p$ major claims per year, and $2000(0.5 - p) = 1000 - 2000p$ severe claims per year.

The total expected claim payments per year will be

$$
1,000(1,000) + 2,000p(5,000) + (1000 - 2000p)(10,000) = 11,000,000 - 10,000,000p.
$$

We are told that this total is 7,000,000. Therefore $11,000,000 - 10,000,000p = 7,000,000$ from which it follows that $p = 0.4$. The proportion of severe claims is $0.5 - p = 0.1$.

Answer A

37. Aggregate losses will be represented by the random variable $S$.

We wish to find $P[S > 1.5E[S]]$, using the normal approximation.

This will be

$$
P\left[\frac{S - E[S]}{\sqrt{Var[S]}} > \frac{1.5E[S] - E[S]}{\sqrt{Var[S]}}\right] = 1 - \Phi\left(\frac{.5E[S]}{\sqrt{Var[S]}}\right).
$$

For the compound distribution, we have $E[S] = E[N] \times E[X] = 100 \times 20,000 = 2,000,000$.

($N$ is the claim count, and $X$ is the single-loss). We also have

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 100 \times 5000^2 + \times 25^2 \times 20,000^2 = 2.525 \times 10^{11}.
$$

The probability is $1 - \Phi\left(\frac{.5E[S]}{\sqrt{Var[S]}}\right) = 1 - \Phi\left(\frac{.5(2,000,000)}{\sqrt{2.525 \times 10^{11}}}\right) = 1 - \Phi(1.99)$

$$
= 1 - 0.9767 = 0.0233.
$$

Answer A

38. The number of deposits per month (frequency), $N$, is Poisson with mean 22. The amount of each deposit (severity), $X$, has a 3-point distribution,

$$
P[X = 1] = 0.8, P[X = 5] = 0.15, P[X = 10] = 0.05.
$$

Aggregate monthly deposits, $S$, has a compound Poisson distribution with variance

$$
Var[S] = \lambda \times E[X^2] = (22)[(1)(0.8) + (25)(0.15) + (100)(0.05)] = 210.
$$

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 287 -->

272
Section 16 Aggregate Models - Compound Distributions

39. In 6 days the expected number of accidents is 18 (6 days and an average of 3 accidents per day). The aggregate damages for one week, say $S$, has a compound Poisson distribution with $\lambda = 18$ (expected number of claims per week). The severity distribution $X$ has mean

$$
E[X] = (0) \left( \frac{1}{4} \right) + (2,000) \left( \frac{1}{2} \right) + (8,000) \left( \frac{1}{4} \right) = 3,000,
$$

and the second moment is

$$
E[X^2] = (0^2) \left( \frac{1}{4} \right) + (2,000^2) \left( \frac{1}{2} \right) + (8,000^2) \left( \frac{1}{4} \right) = 18,000,000
$$

The mean and variance of $S$ are $E[S] = \lambda E[X] = 54,000$ and

$Var[S] = \lambda E[X^2] = 324,000,000$. $X$ is an integer, so we apply the normal approximation with continuity correction. We get

$$
\begin{array}{l}
P[S \leq 63,000.5] = P \left[ \frac{S - 54,000}{\sqrt{324,000,000}} \leq \frac{63,000.5 - 54,000}{\sqrt{324,000,000}} \right] \\
= \Phi \left( \frac{63,000.5 - 54,000}{\sqrt{324,000,000}} \right) = \Phi(.50) = .6915.
\end{array}
$$

Answer D

40. The number of passengers compensated in one year $S$ has a compound distribution.

The frequency is $N$, the number of delayed flights in one year, which is Poisson with mean 24 (2 per month for 12 months).

The severity $Y$ is the number of passengers on a delayed flight.

We have $E[N] = Var[N] = 24$, $E[Y] = 30$ and $Var[Y] = 50^2 = 2500$.

Since the frequency has a Poisson distribution, it follows that $Var[S] = E[N] \times E[Y^2]$.

From the given information we have $E[Y^2] = Var[Y] + (E[Y])^2 = 2500 + 30^2 = 3400$.

Then, $Var[S] = (24)(3400) = 81,600$.

Alternatively, $Var[S] = E[N] \times Var[Y] + Var[N] \times (E[Y])^2 = 81,600$.

Each passenger on a delayed flight receives $100 in compensation. The total compensation paid in one year is 100S, and the variance is $Var[100S] = 100^2 \times 81,600$.

The standard deviation of annual compensation is $100\sqrt{81,600} = 28,566$.

Answer B

41. It must be assumed that number of claims $N$ and individual loss amounts $X$ are mutually independent. The aggregate loss $S$ has mean and variance

$$
E[S] = E[N] \times E[X] = 8 \times 10,000 = 80,000
$$

and

$$
Var[S] = Var[N] \times (E[X])^2 + E[N] \times Var[X] = 1,023,999,752.
$$

Using the normal approximation,

$$
P[S > 1.5E[S]] = P \left[ \frac{S - E[S]}{\sqrt{Var[S]}} > \frac{1.5E[S] - E[S]}{\sqrt{Var[S]}} \right] = P[Z > 1.25] = 1 - \Phi(1.25).
$$

Answer C

42. $E[S] = \frac{\lambda\theta}{2}$ and $Var[S] = \frac{\lambda\theta^2}{3}$. According to the normal approximation, $Z = \frac{S - \frac{\lambda\theta}{2}}{\sqrt{\frac{\lambda\theta^2}{3}}}$ has a standard normal distribution.

If $P[S < 0] = P\left[Z < -\frac{\lambda\theta/2}{\sqrt{\lambda\theta^2/3}}\right] = 0.01$ then $\frac{\lambda\theta/2}{\sqrt{\lambda\theta^2/3}} = \frac{\sqrt{3\lambda}}{2} = 2.326$, so that $\lambda = 7.2$.

If $\lambda$ is any smaller than 7.2, the probability is greater than .01.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 288 -->

Section 16 Problem Set Solutions
273

43. $S$ = number leaving by in a one hour period has compound Poisson distribution, with $\lambda = 10$ (average number of cabs (claims) per hour). The number per cab ("claim amount") $X$ is 1,2 or 3, with probabilities 0.6, 0.3 and 0.1, respectively. The expected number of people leaving per hour (expected aggregate claims per period) is

$$
E[S] = \lambda E[X] = 10[(1)(.6) + (2)(.3) + (3)(.1)] = 15
$$

and the variance of the number leaving per hour is

$$
Var[S] = \lambda E\left[X^2\right] = 10\left[(1)^2(.6) + (2)^2(.3) + (3)^2(.1)\right] = 27.
$$

In 72 (independent) hours, $W$, the number of people leaving by cab has a mean of $72 \times 15 = 1080$ and variance $72 \times 27 = 1944$. If $W$ is assumed to be approximately normal, then since $W$ is an integer

$$
\begin{array}{l}
P[W \geq 1050] = P[W \geq 1049.5] = P\left[\frac{W - 1080}{\sqrt{1944}} \geq \frac{1049.5 - 1080}{\sqrt{1944}}\right] \\
= P[Z \geq -0.69] = P[Z \leq 0.69] = .75. \text{(Z has a standard normal distribution)} \\
\end{array}
$$

Answer D

44. With a geometric distribution for $N$, $Var[N] = \beta(1 + \beta) = 20 \rightarrow \beta = 4$ (ignore the negative root $-5$). Then $E[N] = \beta = 4$.

Since $E[S] = E[N] \times E[X]$ it follows from the parameters in the old model that $E[X] = 4$.

Since $328 = Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 4 \times Var[X] + 20 \times 4^2$, it follows that $Var[S] = 2$. Then, $E[X^2] = Var[X] + (E[X])^2 = 18$, and $Var[S] = \lambda \times E[X^2] = 4 \times 18 = 72$.

Answer D

45. The number of claims received in one week has a compound Poisson distribution with $E[N] = 50$, and $Y = 1,2,3,4$ with the given probabilities.

The expected amount of claims received in one week is

$$
E[N] \times E[Y] = 50 \times [(1)(0.2) + (2)(0.25) + (3)(0.4) + (4)(0.15)] = 125.
$$

The variance of the amount of claims received in one week is

$$
E[N] \times E\left[Y^2\right] = 50 \times \left[(1^2)(0.2) + (2^2)(0.25) + (3^2)(0.4) + (4^2)(0.15)\right] = 360.
$$

The expected number of $W$ claims in 13 weeks is $(13)(125) = 1,625$, and the variance of the number of claims in 13 weeks is $13 \times 360 = 4,680$.

The 90-th percentile is $c$, where

$$
P[W \leq c] = P\left[\frac{W - 1625}{\sqrt{4680}} \leq \frac{c - 1625}{\sqrt{4680}}\right] = \Phi\left(\frac{c - 1625}{\sqrt{4680}}\right) = .90.
$$

Using the normal approximation

$$
\frac{c - 1625}{\sqrt{4680}} = 1.282 \rightarrow c = 1713.
$$

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 289 -->

Section 16 Aggregate Models - Compound Distributions

46. The amount Bob keeps is the stop loss amount $E[(S - 3)_+]$, where $S$ is the compound random variable representing the total amount thrown into Bob's hat in one hour

$E[(S - 3)_+] = E[S] - E[S \wedge 3]$. We see that the average amount thrown into Bob's hat by any one individual is $1 \times \frac{1}{2} + 2 \times \frac{1}{3} + 5 \times \frac{1}{6} = 2$, so the average total thrown into Bob's hat in one hour is $E[S] = E[N] \times E[X] = 4 \times 2 = 8$ ($N$ is the number of people who contribute to Bob's hat in an hour and $X$ is the amount of an individual contribution).

$$
S \wedge 3 = \left\{ \begin{array}{l l} 0 &amp; P [ S = 0 ] \\ 1 &amp; P [ S = 1 ] \\ 2 &amp; P [ S = 2 ] \\ 3 &amp; 1 - P [ S = 0, 1, 2 ] \end{array} \right.
$$

where

$$
P [ S = 0 ] = P [ N = 0 ] = e ^ {- 4},
$$

$$
P [ S = 1 ] = P [ N = 1 ] \times P [ X = 1 ] = 4 e ^ {- 4} \times \frac {1}{2} = 2 e ^ {- 4},
$$

$$
\begin{array}{l} P [ S = 2 ] = P [ N = 1 ] \times P [ X = 2 ] + P [ N = 2 ] \times P [ X = 1 ] ^ {2} \\ = 4 e ^ {- 4} \times \frac {1}{3} + \frac {4 ^ {2} e ^ {- 4}}{2} \times \left(\frac {1}{2}\right) ^ {2} = \frac {10 e ^ {- 4}}{3}. \\ \end{array}
$$

Then

$$
E [ S \wedge 3 ] = 1 \times 2 e ^ {- 4} + 2 \times \frac {10 e ^ {- 4}}{3} + 3 \times \left(1 - \frac {19 e ^ {- 4}}{3}\right) = 2.81,
$$

and

$$
E \left[ (S - 3) _ {+} \right] = 8 - 2.81 = 5.19.
$$

Answer D

![img-0.jpeg](_assets/Section 16 Aggregate Models - Compound Distributions/p289-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
