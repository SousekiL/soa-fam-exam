<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 17 More Properties Of The Aggregate Loss -->



<!-- page 290 -->

# Section 17

## More Properties Of The Aggregate Loss

The material in this section relates to Sections 9.8.1 - 9.8.2 of “Loss Models”. The suggested time for this section is less than 1 hour.

### 17.1 The Individual Risk Model

The individual risk model for a short term is based on the aggregate claims from a portfolio of policies for a “single period” (one year or one month, or one week). This portfolio consists of a specific number of policies, say $n$, and each policy has a claim amount random variable for the single period, $X_i$ for policy $i$. Note that $n$ is not random. The aggregate claim for the period is

$$
S = X_1 + X_2 + \cdots + X_n = \sum_{i=1}^{n} X_i. \tag{17.1}
$$

It is usually assumed the claim amounts are independent of one another, so that

$$
E[S] = \sum_{j=1}^{n} E[X_j] \quad \text{and} \quad Var[S] = \sum_{j=1}^{n} Var[X_j]. \tag{17.2}
$$

The distribution of $X$ may be defined as a mixture of 0 with probability $1 - q_i$ and loss amount $B_i > 0$ with probability $q_i$. $X_i = B_i$ if a claim occurs from policy $i$, and the probability of a claim occurring from policy $i$ is $q_i$. Using rules involving mixtures of random variables, we have

$$
E[X_i] = (1 - q_i)(0) + q_i \times E[B_i] = q_i \times E[B_i], \tag{17.3}
$$

and

$$
E[X_i^2] = (1 - q_i)(0^2) + q_i \times E[B_i^2] = q_i \times E[B_i^2], \tag{17.4}
$$

so that

$$
Var[X_i] = q_i \times E[B_i^2] - (q_i \times E[B_i])^2. \tag{17.5}
$$

Using the fact that $Var[B_i] = E[B_i^2] - (E[B_i])^2$, with a little algebra, we get

$$
Var[X_i] = q_i \times Var[B_i] + q_i (1 - q_i) (E[B_i])^2. \tag{17.6}
$$

This is a topic that has rarely come up on the exam.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 291 -->

Section 17 More Properties Of The Aggregate Loss

Example 17.1. A portfolio of independent insurance policies has three classes of policies:

|  Class | Number in Class | Probability Claim per Policy | Claim Amount  |
| --- | --- | --- | --- |
|  1 | 1000 | .01 | 1  |
|  2 | 2000 | .02 | 1  |
|  3 | 500 | .04 | 2  |

The insurer calculates the variance of the aggregate claims random variable. The insurer changes his assumptions regarding the claims and now supposes that the claim amount is also a random variable and the claim amount listed in the table above is the expected claim amount for each of the policies, and the variance of the claim amount per policy is $\sigma^2$. The insurer recalculates the variance of the aggregate claims and finds that it is $67\%$ larger than the initial calculation. What is the value of $\sigma^2$?

**Solution.**

The initial calculation is based on $Var[B_i] = 0$ for each $B_i$, so for each $X_i$ we have

$$
Var[X_i] = q_i (1 - q_i) (E[B_i])^2.
$$

The initial calculation results in a variance of the aggregate claims of

$$
1000 \times 1^2 \times (.01)(.99) + 2000 \times 1^2 \times (.02)(.98) + 500 \times 2^2 \times (.04)(.96) = 125.9.
$$

The revised calculation has $Var[B_i] = \sigma^2$ for each $i$, so the variance of the aggregate claim is $125.9 + [1000 \times (.01) + 2000 \times (.02) + 500 \times (.04)] \times \sigma^2 = 125.9 + 70\sigma^2 = (125.9)(1.67) = 210.25$.

Thus, $\sigma^2 = 1.205$.

Note that each Class individually can be analyzed from the point of view of a compound distribution. For Class 1, the number of claims, say $N_1$, can be modeled as binomial with $m = 1000$ and $q = .01$, so $E[N_1] = 10$ and $Var[N_1] = 9.9$. Using the mean claim amount of 1 for $E[B_1]$ and 1.2 for $Var[B_1]$, the variance $S_1$ (aggregate claim from Class 1 policies) is $E[N_1] \times Var[B_1] + Var[B_1] \times (E[X_1])^2 = (10)(1.205) + (9.9)(1)^2 = 21.95$. In a similar way, we get $Var[S_2] = (40)(1.205) + (39.2)(1)^2 = 87.4$ and $Var[S_3] = (20)(1.205) + (19.2)(4) = 100.9$. The variance of the combination of Classes 1, 2 and 3 is $21.95 + 87.4 + 100.9 = 210.25$.

Questions on the Individual Model used to come up frequently on exams some years ago, but have rarely appeared since then. Problem Set 17 has several exercises on this topic.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 292 -->

Section 17 Problem Set
277

# Section 17 Problem Set

## More Properties Of The Aggregate Loss

1. ☐ A company has 1500 employees. The insurer for the company's health plan has noticed that the employees can be divided into three groups with regard to likelihood and amount of claim.

|  Group | Probability of Claim | Claim Amount Distribution  |   |
| --- | --- | --- | --- |
|   |  | Mean | Variance  |
|  1 | .02 | 100 | 100  |
|  2 | .01 | 200 | 200  |
|  3 | .01 | 500 | 1000  |

The insurer charges $E[S] + \frac{Var[S]}{1000}$, where $S$ is the aggregate claim random variable, and calculates the premium to be 4,454.40. The insurer later notices that the mean claim amount for group 3 should actually have been 400, and recalculates the premium to be 4,076.20. How many employees are in group 1?

(A) 50
(B) 100
(C) 200
(D) 400
(E) 800

2. ☐ In a clinic, physicians volunteer their time on a daily basis to provide care to those who are not eligible to obtain care otherwise. The number of physicians who volunteer in any day is uniformly distributed on the integers 1 through 5. The number of patients that can be served by a given physician has a Poisson distribution with mean 30. Determine the probability that 120 or more patients can be served in a day at the clinic, using the normal approximation with continuity correction.

(A) $1 - \Phi(0.68)$
(B) $1 - \Phi(0.72)$
(C) $1 - \Phi(0.93)$
(D) $1 - \Phi(3.13)$
(E) $1 - \Phi(3.16)$

3. ☐ The number of claims, $N$, made on an insurance portfolio follows the following distribution:

|  n | Pr(N = n)  |
| --- | --- |
|  0 | .7  |
|  2 | .2  |
|  3 | .1  |

If a claim occurs, the benefit is 0 or 10 with probability 0.8 and 0.2, respectively. The number of claims and the benefit for each claim are independent. Calculate the probability that aggregate benefits will exceed expected benefits by more than 2 standard deviations.

(A) 0.02
(B) 0.05
(C) 0.07
(D) 0.09
(E) 0.12

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 293 -->

278
Section 17 More Properties Of The Aggregate Loss

4. ☑ You own a fancy light bulb factory. Your workforce is a bit clumsy - they keep dropping boxes of light bulbs. The boxes have varying numbers of light bulbs in them, and when dropped, the entire box is destroyed.

You are given:

Expected number of boxes dropped per month: 50
Variance of the number of boxes dropped per month: 100
Expected value per box: 200
Variance of the value per box: 400

You pay your employees a bonus if the value of light bulbs destroyed in a month is less than 8000. Assuming independence and using the normal approximation, calculate the probability that you will pay your employees a bonus next month.

(A) 0.16
(B) 0.19
(C) 0.23
(D) 0.27
(E) 0.31

5. ☑ A dam is proposed for a river which is currently used for salmon breeding. You have modeled:

(i) For each hour the dam is opened the number of salmon that will pass through and reach the breeding grounds has a distribution with mean 100 and variance 900.
(ii) The number of eggs released by each salmon has a distribution with mean of 5 and variance of 5.
(iii) The number of salmon going through the dam each hour it is open and the numbers of eggs released by the salmon are independent.

Using the normal approximation for the aggregate number of eggs released, determine the least number of whole hours the dam should be left open so the prob. that 10,000 eggs will be released is greater than 95%.

(A) 20
(B) 23
(C) 26
(D) 29
(E) 32

6. ☑ For an individual over 65:

(i) The number of pharmacy claims is a Poisson random variable with mean 25.
(ii) The amount of each pharmacy claim is uniformly distributed between 5 and 95.
(iii) The amounts of the claims and the number of claims are mutually independent

Determine the probability that aggregate claims for this individual will exceed 2000 using the normal approximation.

(A) $1 - \Phi(1.33)$
(B) $1 - \Phi(1.66)$
(C) $1 - \Phi(2.33)$
(D) $1 - \Phi(2.66)$
(E) $1 - \Phi(3.33)$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 294 -->

Section 17 Problem Set
279

7. ☑ A group medical insurance policy covers the medical expenses incurred by 100,000 mutually independent lives. The annual loss amount $X$ incurred by each life is distributed as follows:

|  x: | 0 | 50 | 200 | 500 | 1000 | 10,000  |
| --- | --- | --- | --- | --- | --- | --- |
|  P(X=x): | 0.3 | 0.1 | 0.1 | 0.2 | 0.2 | 0.1  |

The policy pays 80% of the annual losses for each life. The premium is equal to the 95 -th percentile of the normal distribution which approximates the distribution of total claims. Determine the security loading.

(A) 1,213,000
(B) 1,356,000
(C) 1,446,000
(D) 1,516,000
(E) 1,624,000

8. ☑ A company has 50 employees whose dental expenses are mutually independent. For each employee, the company reimburses 100% of dental expenses in excess of a $100 deductible. The dental expense $X$ for each employee is distributed as follows:

$$
P[X = 0] = 0.2, \quad P[X = 50] = 0.3, \quad P[X = 200] = 0.3, \quad P[X = 500] = 0.1, \quad P[X = 1,000] = 0.1
$$

Determine, by normal approximation, the 95-th percentile of the cost to the company.

(A) 8,000
(B) 9,000
(C) 10,000
(D) 11,000
(E) 12,000

9. ☑ Two portfolios of independent insurance policies have the following characteristics:

|  Portfolio A: | Class | Number in Class | Prob. of Claim per Policy | Claim Amount  |
| --- | --- | --- | --- | --- |
|   | 1 | 2000 | 0.05 | 1  |
|   | 2 | 500 | 0.10 | 2  |
|  Portfolio B: | Class | Number in Class | Prob. of Claim per Policy | Claim Amount | Distribution Variance  |
| --- | --- | --- | --- | --- | --- |
|   | 1 | 2000 | 0.05 | 1 | 1  |
|   | 2 | 500 | .10 | 2 | 4  |

The aggregate claims in the portfolios are denoted by $S_A$ and $S_B$, respectively.

Determine $\frac{\text{Var}[S_B]}{\text{Var}[S_A]}$.

(A) 1.0
(B) 1.1
(C) 1.2
(D) 2.0
(E) 2.1

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 295 -->

280
Section 17 More Properties Of The Aggregate Loss

10. ☑ The policies of a building insurance company are classified according to the location of the building insured:

|  Region | Claim Amount | Number of Policies in Region | Claim Probability  |
| --- | --- | --- | --- |
|  A | 20 | 300 | 0.01  |
|  B | 10 | 500 | 0.02  |
|  C | 5 | 600 | 0.03  |
|  D | 15 | 500 | 0.02  |
|  E | 18 | 100 | 0.01  |

Using the normal approximation, relative security loadings are computed for each region such that the probability that the total claims for the region do not exceed premium collected from policies in that region is 0.95. Which region pays the largest relative security loading?

(A) A
(B) B
(C) C
(D) D
(E) E

11. ☑ An insurer has the following portfolio of policies:

|  Class | Benefit Amount | Number Covered of a Claim | Probability  |
| --- | --- | --- | --- |
|  1 | 1 | 400 | 0.02  |
|  2 | 10 | 100 | 0.02  |

The insurer reinsures the amount in excess of $R(R > 1)$ per policy at a cost of 0.025 per unit of coverage. The insurer wants to minimize the probability, as determined by the normal approximation, that retained claims plus cost of reinsurance exceeds 34. Determine $R$.

(A) 1.5
(B) 2.0
(C) 2.5
(D) 3.0
(E) 3.5

12. ☑ An insurance company is selling policies to individuals with independent future lifetimes and identical mortality profiles. For each individual, the probability of death by all causes is 0.10 and the probability of death due to accident is .01. Each insurance policy pays the following benefits:

10 for accidental death, 1 for non-accidental death.

The company wishes to have at least 95% confidence that premiums with a relative security loading of 0.20 are adequate to cover claims. Using the normal approximation, determine the minimum number of policies that must be sold.

(A) 1793
(B) 1975
(C) 2043
(D) 2545
(E) 2804

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 296 -->

Section 17 Problem Set
281

13. ☑ Between 9 am and 3 pm Big National Bank employs 2 tellers to service customer transactions. The time it takes Teller X to complete a transaction follows an exponential distribution with a mean of 10 minutes. Transaction times for Teller Y follow an exponential distribution with a mean of 15 minutes. Both Teller X and Teller Y are continuously busy while the bank is open. On average, every third customer transaction is a deposit and the amount of the deposit follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 5000$. Each transaction that involves a deposit of at least $7500 is handled by the branch manager.

Calculate the total deposits made through the tellers each day.

(A) Less than $31,000
(B) At least $31,000, but less than $32,500
(C) At least $32,500, but less than $35,000
(D) At least $35,000, but less than $37,500
(E) At least $37,500

14. ☑ Each life within a group medical expense policy has loss amounts which follow a compound Poisson process with $\lambda = 0.16$. Given a loss, the probability that it is for Disease 1 is $\frac{1}{16}$. Loss amount distributions have the following parameters:

|   | Mean per loss | Standard Deviation per loss  |
| --- | --- | --- |
|  Disease 1 | 5 | 50  |
|  Other diseases | 10 | 20  |

Premiums for a group of 100 independent lives are set at a level such that the probability (using the normal approximation to the distribution for aggregate losses) that aggregate losses for the group will exceed aggregate premiums for the group is 0.24. A vaccine which will eliminate Disease 1 and costs 0.15 per person has been discovered. Define:

$A =$ the aggregate premium assuming that no one obtains the vaccine, and

$B =$ the aggregate premium assuming that everyone obtains the vaccine and

the cost of the vaccine is a covered loss.

Calculate $A/B$.

(A) 0.94
(B) 0.97
(C) 1.00
(D) 1.03
(E) 1.06

15. ☑ An insurer combines two independent lines of insurance, both of which have compound Poisson distributions. $S_{1}, S_{2}$ and $S$ denote the aggregate claim random variables for line 1, line 2 and the two lines combined, respectively, and $X^{(1)}, X^{(2)}$ and $X$ denote the claim amount random variables for line 1, line 2 and the two lines combined. Given $E[S] = 52$, $Var[S] = 900$, $E[S_{1}] = 20$, $E[X^{(2)}] = 8$, $Var[X^{(2)}] = 61$, and $Var[X^{(1)}] = 100$, what is $\lambda_{1}$?

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 297 -->

Section 17 More Properties Of The Aggregate Loss

16. An insurance company sold 300 fire insurance policies as follows:

|  Number of Policies | Policy Maximum | Probability of Claim Per Policy  |
| --- | --- | --- |
|  100 | 400 | .05  |
|  200 | 300 | .06  |

You are given:

(i) The claim amount for each policy is uniformly distributed between 0 and the policy maximum.
(ii) The probability of more than one claim per policy is 0.
(iii) Claim occurrences are independent.

Calculate the variance of the aggregate claims.

(A) 150,000

(B) 300,000

(C) 450,000

(D) 600,000

(E) 750,000

17. A group health insurance plan has the following characteristics:

|  Subgroup | Number in Subgroup | Probability of Claim | Claim Distribution Given a Claim Occurs  |
| --- | --- | --- | --- |
|  1 | 200 | .02 | mean = μ, variance = σ²  |
|  2 | 300 | .01 | mean = 2μ, variance = 2.5σ²  |
|  3 | 100 | .01 | mean = 5μ, variance = 2.5σ²  |

The insurer determines that a premium of 2554.73 will provide a 95% probability of covering aggregate claims and a premium of 2991.36 will provide a 99% probability of covering aggregate claims (using the normal approximation). What is σ²?

(A) 0

(B) 200

(C) 400

(D) 600

(E) 800

18. Job offers for a college graduate arrive according to a Poisson process with mean 2 per month. A job offer is acceptable if the wages are at least 28,000. Wages offered are mutually independent and follow a lognormal distribution with μ = 10.12 and σ = 0.12.

Calculate the probability that it will take a college graduate more than 3 months to receive an acceptable job offer.

(A) 0.27

(B) 0.39

(C) 0.45

(D) 0.58

(E) 0.61

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 298 -->

Section 17 Problem Set
283

19. ☑ A dental insurance plan will pay for one check-up per year. The plan will pay $75 per year toward the cost of the annual check-up. The probability that a randomly selected plan member will visit a dentist for a check-up in a given year is .8. A plan member who goes for a check-up has a 25% chance of requiring additional dental work, and, if needed, the additional dental work will have a mean cost of $150 with a standard deviation of $10. All plan members have a 5% chance per year (independent of whether or not they went for a check-up) of requiring emergency dental work, which, when needed, has a mean cost of $400 and a standard deviation of $200. The insurer charges a premium of $125 per year for each plan member. Using the normal approximation, pick the smallest of the following numbers that would result in a probability of at least .95 that the total premium collected will be greater than the total claims for the year (note that $Pr[Z \leq 1.645] = .95$ for a standard normal random variable $Z$).

(A) 150
(B) 175
(C) 200
(D) 225
(E) 250

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 299 -->

Section 17 More Properties Of The Aggregate Loss

# Section 17 Problem Set Solutions

1. Let $n_1$ and $n_2$ denote the numbers of employees in groups 1 and 2, respectively, so that there are $1500 - n_1 - n_2$ employees in group 3. With the original information,

$$
E[S] = n_1 \times (.02)(100) + n_2 \times (.01)(200) + (1500 - n_1 - n_2) \times (.01)(500) = 7500 - 3n_1 - 3n_2,
$$

and

$$
\begin{array}{l}
Var[S] = n_1 \times \left[ (.02)(.98) \left(100^2\right) + (.02)(100) \right] + n_2 \times \left[ (.01)(.99) \left(200^2\right) + (.01)(200) \right] \\
\quad + (1500 - n_1 - n_2) \times \left[ (.01)(.99) \left(500^2\right) + (.01)(1000) \right] \\
= 3,727,500 - 2287n_1 - 2087n_2.
\end{array}
$$

Thus, $7500 - 3n_1 - 3n_2 + \frac{3,727,500 - 2287n_1 - 2087n_2}{1000} = 4,454.40$, or equivalently,

$$
11,227.50 - 5.287n_1 - 5.087n_2 = 4,454.40 \text{ (Equation 1)}.
$$

With the group 3 mean claim amount changed to 400, these calculations become

$$
\begin{array}{l}
E[S] = n_1 \times (.02)(100) + n_2 \times (.01)(200) + (1500 - n_1 - n_2) \times (.01)(400) \\
= 6000 - 2n_1 - 2n_2, \text{ and } \\
\end{array}
$$

$$
\begin{array}{l}
Var[S] = n_1 \times \left[ (.02)(.98) \left(100^2\right) + (.02)(100) \right] + n_2 \times \left[ (.01)(.99) \left(200^2\right) + (.01)(200) \right] \\
\quad + (1500 - n_1 - n_2) \times \left[ (.01)(.99) \left(400^2\right) + (.01)(1000) \right] \\
= 2,391,000 - 1396n_1 - 1196n_2.
\end{array}
$$

Thus, $6000 - 2n_1 - 2n_2 + \frac{2,391,000 - 1396n_1 - 1196n_2}{1000} = 4,076.20$, or equivalently,

$$
8,391.00 - 3.396n_1 - 3.196n_2 = 4,076.20 \text{ (Equation 2)}.
$$

Solving equations 1 and 2 results in $n_1 = 800$.

Note that the number in group 3 could be found directly by noting that the decrease from 500 to 400 in mean claim amount for group 3 results in a reduction in $E[S]$ of $n_3$ and a reduction in $Var[S]$ of $(.01)(.99)(500^2 - 400^2)n_3 = 891n_3$. The reduction in the premium will be $1.891n_3 = 378.20$, so that $n_3 = 200$. This will now slightly simplify the two equations in $n_1$ and $n_2$.

Answer E

2. We wish to find $P[S \geq 120]$, where $S$ is the number of patients that can be served in a day. $S$ has a compound distribution: $S = M_1 + M_2 + \dots + M_N$, where $M_i$ is the number of patients served by physician $i$, and $N$ is the number of physicians volunteering. We are told that for each $i$, $M_i$ has a Poisson distribution with mean 30, so that $E[M] = Var[M] = 30$. We are also told that $N$ has a uniform distribution on the integers from 1 to 5, so that $E[N] = \frac{1 + 2 + 3 + 4 + 5}{5} = 3$ and $Var[N] = E[(N - 3)^2] = \frac{(1 - 3)^2 + \dots + (5 - 3)^2}{5} = 2$.

The mean and variance of $S$ are then $E[S] = E[N] \times E[M] = (30)(3) = 90$ and

$$
Var[S] = E[N] \times Var[M] + Var[N] \times (E[M])^2 = (3)(30) + (2)(900) = 1890.
$$

Since $S$ is a sum of integers (each $M_i$) is an integer, we are asked to apply the continuity correction to find $P[S \geq 120]$ when using the normal approximation. This means that we find $P[S \geq 119.5]$ (the continuity correction means that if a discrete random variable $D$ is being approximated by a continuous random variable $C$, then if $j$ is an integer, we use $P[D = j] \approx P[j - .5 \leq C \leq j + 0.5]$, and then $P[D \geq j] \approx P[C \geq j - 0.5]$).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 300 -->

Section 17 Problem Set Solutions
285

Applying the normal approximation to $S$, we get

$$
P[S \geq 120] \approx P[S \geq 119.5] = P\left[\frac{S - E(S)}{\sqrt{Var(S)}} \geq \frac{119.5 - 90}{\sqrt{1890}}\right] = P[Z \geq 0.68] = 1 - \Phi(0.68).
$$

Answer A

3. We are given the distribution of $N$ (claims number) and $X$ (claim amount).

The mean and variance of $N$ and $X$ are found as follows.

$$
E[N] = (0)(.7) + (2)(.2) + (3)(.1) = .7
$$

$$
E\left[N^2\right] = (0^2)(.7) + (2^2)(.2) + (3^2)(.1) = 1.7, \quad Var[N] = E\left[N^2\right] - (E[N])^2 = 1.21.
$$

$$
E[X] = (0)(.8) + (10)(.2) = 2, \quad E\left[X^2\right] = (0^2)(.8) + (10^2)(.2) = 20
$$

$$
Var[X] = E\left[X^2\right] - (E[X])^2 = 16.
$$

The mean and variance of the aggregate benefit $S$ are

$$
E[S] = E[N] \times E[X] = 1.4, \quad Var[S] = Var[N] \times (E[X])^2 + E[N] \times Var[X] = 16.04
$$

The standard deviation of $S$ is $\sqrt{16.04} = 4.005$.

We are asked to find $P[S - E[S] > 2\sqrt{Var[S]}] = P[S > 9.4]$.

Since event "$S > 9.4$" will occur only if at least one claim of amount 10 occurs, and since non-zero claims are all 10,

$P[S > 9.4] = 1 - P[S \leq 9.4] = 1 - P[S = 0]$ (the only way $S$ is less than 9.4 is if $S$ is 0).

$$
\begin{array}{l}
P[S = 0] = P[S = 0 \cap N = 0] + P[S = 0 \cap N = 2] + P[S = 0 \cap N = 3] \\
= P[S = 0 \mid N = 0] \times P[N = 0] + P[S = 0 \mid N = 2] \times P[N = 2] \\
+ P[S = 0 \mid N = 3] \times P[N = 3] \\
= (1)(0.7) + (0.8)^2(0.2) + (0.8)^3(0.1) = 0.8792.
\end{array}
$$

Then, $P[S > 9.4] = 1 - 0.8792 = 0.1208$.

Alternatively, the event "$S > 9.4$" will occur only if at least one claim of amount 10 occurs.

$$
\begin{array}{l}
P[\text{at least one claim of amount } 10] = P[\text{at least one claim of amount } 10 \cap (N = 2)] \\
\quad + P[\text{at least one claim of amount } 10 \cap (N = 3)] \\
= P[\text{at least one claim of amount } 10 \mid N = 2] \times P[N = 2] \\
\quad + P[\text{at least one claim of amount } 10 \mid N = 3] \\
\times P[N = 3] \\
= \left[1 - (0.8)^2\right] \times (0.2) + \left[1 - (0.8)^3\right] \times (01) = 0.1208
\end{array}
$$

Note that if there are $N = 2$ claims, then in order for neither claim to be 10, both claims must be 0, and the probability of that is $(0.8)^2$.

Therefore, $P[\text{at least one claim of amount } 10 \mid N = 2] = 1 - (0.8)^2$. A similar comment applies to $P[\text{at least one claim of amount } 10 \mid N = 3] = 1 - (0.8)^3$.

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 301 -->

286 Section 17 More Properties Of The Aggregate Loss

4. $E[N] = 50$, $Var[N] = 100$, $E[Y] = 200$, $Var[Y] = 400$

Total value destroyed in one month is $S = Y_1 + \cdots + Y_N$ (compound distribution).

$$
E[S] = E[N] \times E[Y] = 10,000
$$

$$
Var[S] = Var[N] \times (E[Y])^2 + E[N] \times Var[Y] = 4,020,000
$$

Using the normal approximation,

$$
\begin{array}{l}
P[S < 8000] = P\left[\frac{S - 10,000}{\sqrt{4,020,000}} < \frac{8,000 - 10,000}{\sqrt{4,020,000}}\right] = P[Z < -0.9975] \\
= 1 - \Phi(1) = 1 - 0.84 = 0.16.
\end{array}
$$

Answer A

5. This problem involves a compound distribution. $S$ is the number of eggs released in one hour and has a compound distribution. $N$ is the number of salmon passing through in one hour, and $X$ is the number of eggs released by a salmon.

We are given $E[N] = 100$, $Var[N] = 900$, $E[X] = Var[X] = 5$

Then, $Var[S] = E[N] \times E[X] = 500$, and

$$
Var[S] = E[N] \times Var[X] + Var[N] \times (E[X])^2 = 23,000
$$

The total number of eggs released in $k$ hours is $T_k = S_1 + S_2 + \cdots + S_k$, with mean

$E[T_k] = k \times E[S] = 500k$ and with variance $Var[T_k] = k \times Var[S] = 23,000k$

Using the normal approximation, the probability that (at least) 10,000 eggs will be released is $P[T_k \geq 10,000] = P[T_k \geq 9,999.5]$ (integer correction for the discrete distribution of $T_k$). Standardizing the probability, we get

$$
P[T_k \geq 9,999.5] = P\left[\frac{T_k - 500k}{\sqrt{23,000k}} \geq \frac{9,999.5 - 500k}{\sqrt{23,000k}}\right] = P\left[Z \geq \frac{9,999.5 - 500k}{\sqrt{23,000k}}\right].
$$

where $Z$ has a standard normal distribution.

We continue with trial and error on the possible values of $k$ given in the answers. $k = 20 \rightarrow P[Z \geq 0] = 1 - \Phi(0) = 0.5$,

$$
k = 23 \rightarrow P[Z \geq -2.06] = \Phi(2.06) = (0.4)(.9722) + (0.6)(.9821) = 0.978 \geq 0.95.
$$

Therefore, 23 hours is the number of hours required so that the probability that 10,000 eggs will be released is greater than $95\%$. Note that in this solution the integer correction was used because $T_k$ was an integer-valued random variable. Because of the size of the numbers involved, it was irrelevant to use the integer correction. There would have been no change in the value of $-2.06$ (at the 2nd decimal) in the $k = 23$ case if the integer correction had not been used.

Answer B

6. The aggregate claim $S$ has a compound Poisson distribution with $\lambda = 25$, and $X$ uniformly distributed between 5 and 95. Then $E[X] = \frac{5 + 95}{2} = 50$

and $Var[X] = \frac{(95 - 5)^2}{2} = 675$. $E[S] = \lambda E[X] = (25)(50) = 1250$,

$$
Var[S] = \lambda E\left[X^2\right]^2 = \lambda\left[Var[X] + (E[X])^2\right] = (25)\left[675 + (50)^2\right] = 79,375.
$$

Applying the normal approximation to $S$ we get

$$
P[S > 2000] = P\left[\frac{S - E(S)}{\sqrt{Var(S)}} > \frac{2000 - 1250}{\sqrt{79,375}}\right] = P[Z > 2.66] = 1 - \Phi(2.66).
$$

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 302 -->

Section 17 Problem Set Solutions
287

7. The security loading (not relative security loading in this case) is $C$,
where $P[S \leq E[S] + C] = 0.95$, or equivalently $P\left[\frac{S - E[S]}{\sqrt{Var[S]}} \leq \frac{C}{\sqrt{Var[S]}}\right] = 0.95$, so that
$C = 1.645\sqrt{Var[S]}$, where $S$ is the aggregate payment random variable. For one life, the expected loss amount is $E[X] = 1325$, and $Var[X] = E[X^2] - (E[X])^2 = 8,498,625$
Since the insurer pays 80% of each loss, the insurer pays $Y = .8X$ on loss $X$, with
$E[Y] = 0.8E[X] = 1060$, and $Var[Y] = 0.64Var[X] = 5,439,120$. For the portfolio of 100,000 policies, $\sqrt{Var[S]} = \sqrt{100,000(5,439,120)} = 737,504$. The security loading is
$C = 1.645(737,504) = 1,213,200$. Note that the premium would be $E[S] + C$.

Answer A

8. Let $X$ be the amount paid for one member of the group. The distribution of $X$ (after deductible) is
$$
X: \quad 0 \quad 100 \quad 400 \quad 900
$$
Prob: 0.5 0.3 0.1 0.1
$$
E[X] = 160, Var[X] = E[X^2] - (E[X])^2 = 100,000 - 25,600 = 74,400
$$
$$
S = \sum_{i=1}^{50} X_i \rightarrow E[S] = 50E[X] = 8000, Var[S] = 50Var[S] = 3,720,000
$$
The 95-th percentile of $S$ is $a$, where $P[S \leq a] = 0.95 \rightarrow P\left[\frac{S - 8000}{\sqrt{3,720,000}} \leq \frac{a - 8000}{\sqrt{3,720,000}}\right] = 0.95$.
Using the normal approximation, $\frac{a - 8000}{\sqrt{3,720,000}} = 1.645 \rightarrow a = 11,173$.

Answer D

9. The variance of individual policy $i$ claim is $\mu_i^2 q_i (1 - q_i) + \sigma_i^2 q_i$. The policies in Portfolio A all have $\sigma_i^2 = 0$. Portfolio B policies have the same $\mu_i$'s as those in Portfolio A, but Portfolio B policies have $\sigma_i^2 > 0$.
$$
Var[S_A] = 2000(1^2)(0.05)(0.95) + 500(2^2)(0.1)(0.9) = 275.
$$
$$
Var[S_B] = 2000[(1^2)(005)(0.95) + (1)(0.05)] + 500[(2^2)(0.1)(0.9) + (4)(0.1)] = 575
$$

10. The relative security loading for a region is $\theta$, where $P[S \leq (1 + \theta)E[S]] = .95$ and $S$ is the claim random variable for the region. This is equivalent to $P\left[\frac{S - E[S]}{\sqrt{Var[S]}} \leq \frac{\theta E[S]}{\sqrt{Var[S]}}\right] = .95$, which, under the normal approximation becomes $\frac{\theta E[S]}{\sqrt{Var[S]}} = 1.645$, or equivalently,
$$
\theta = \frac{1}{E[S]} \times 1.645\sqrt{Var[S]}.
$$
For the five regions we have
$$
\theta_A = \frac{1}{(300)(20)(0.01)} \times 1.645\sqrt{(300)(20^2)(0.01)(0.99)} = 0.945,
$$
$$
\theta_B = \frac{1}{(500)(10)(0.02)} \times 1.645\sqrt{(500)(10^2)(0.02)(0.98)} = 0.515,
$$
$$
\theta_C = \frac{1}{(600)(5)(0.03)} \times 1.645\sqrt{(600)(5^2)(0.03)(0.97)} = 0.382,
$$
$$
\theta_D = \frac{1}{(500)(15)(0.02)} \times 1.645\sqrt{(500)(15^2)(0.02)(0.98)} = 0.515,
$$
$$
\theta_E = \frac{1}{(100)(18)(0.01)} \times 1.645\sqrt{(100)(18^2)(0.01)(0.99)} = 1.637.
$$

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 303 -->

288 Section 17 More Properties Of The Aggregate Loss

11. $S =$ retained claims, $C =$ cost of reinsurance.

$$
\begin{array}{l}
C = (100)(10 - R)(0.025) = 2.5(10 - R), \\
E[S] = (400)(1)(0.02) + (100)(R)(0.02) = 8 + 2R \\
Var[S] = (400)(1^2)(0.02)(0.98) + (100)(R^2)(0.02)(0.98) = 7.84 + 1.96R^2 \\
P[S + C > 34] = P[S + 25 - 2.5R > 34] = P[S > 9 + 2.5R] \\
= P \left[ \frac{S - E[S]}{\sqrt{Var[S]}} > \frac{9 + 2.5R - (8 + 2R)}{\sqrt{7.84 + 1.96R^2}} \right]
\end{array}
$$

This probability is minimized if $\frac{9 + 2.5R - (8 + 2R)}{\sqrt{7.84 + 1.96R^2}} = \frac{1 + 0.5R}{\sqrt{7.84 + 1.96R^2}} = \frac{1 + 0.5R}{(1.4)\sqrt{4 + R^2}}$ is maximized.

At this point, we can substitute in the five possible answers to see which gives the maximum value, or we can use standard calculus maximizing methods. Since $R > 1 > 0$, this is equivalent to maximizing $\left[\frac{1 + 0.5R}{(1.4)\sqrt{4 + R^2}}\right]^2 = \frac{(1 + 0.5R)^2}{(1.96)(4 + R^2)}$.

The critical points occur where $(4 + R^2)(1 + 0.5R) - (1 + 0.5R)^2(2R) = 0$, so that $4 + R^2 - (1 + 0.5R)(2R) = 0$, or equivalently, $R = 2$.

Answer B

12. The probability of death by non-accident is $1 - 0.01 = 0.09$. For a single policy with loss random variable $X$, we have $E[X] = (1)(0.09) + (10)(0.01) = 0.19$, and $Var[X] = (1^2)(0.09) + (10^2)(0.01) - (0.19)^2 = 1.0539$. For a portfolio of $n$ policies, with aggregate loss $S$, $E[S] = 0.19n$, $Var[S] = 1.0539n$. With relative security loading 0.2, the premium received is $1.2E[S] = 0.228n$. In order for this premium to provide at least 95% probability of covering claims, we must have $P[S \leq 0.228n] \geq 0.95$.

This is equivalent to $P\left[\frac{S - E[S]}{\sqrt{Var[S]}} \leq \frac{0.228n - 0.19n}{\sqrt{1.0539n}}\right] \geq 0.95$. Applying the normal approximation to $S$, we have $\frac{0.038n}{\sqrt{1.0539n}} \geq 1.645$, or equivalently, $n \geq 1975$.

Answer B

13. The number of transactions completed per hour by Teller $X$ has a Poisson distribution with a mean of 6 (since transaction time is exponential with a mean of 1/6 hour), and the number of transactions completed per hour by Teller $Y$ has a Poisson distribution with a mean of 4. The total number of transactions completed per hour for both tellers combined has a Poisson distribution with a mean of 10. Since, on average, every third customer makes a deposit, the average number of deposits per hour is 10/3. Each deposit amount has a Pareto distribution, and the probability of a deposit being $\leq 7500$ is $1 - \left(\frac{5000}{7500 + 5000}\right)^2 = 0.936$.

The expected number of deposits per hour made through the Tellers is $\left(\frac{10}{3}\right)(0.936) = 4.368$. The average amount of a deposit handled by a teller is

$$
\begin{array}{l}
E[X \mid X \leq 7500] = \int_{0}^{7500} x \times f(x \mid X \leq 7500) dx = \int_{0}^{7500} \frac{x \times f(x)}{P(X \leq 7500)} dx \\
E[X \wedge 7500] = \int_{0}^{7500} x \times f(x) dx + 7500 \times P(X > 7500), \text{ so that} \\
\int_{0}^{7500} x \times f(x) dx = E[X \wedge 7500] - 7500 \times P(X > 7500) \\
= \frac{5000}{3 - 1} \left[ 1 - \left(\frac{5000}{7500 + 5000}\right)^2 \right] - 7500 \left(\frac{5000}{7500 + 5000}\right)^3 = 1620
\end{array}
$$

Then, the expected total deposits made through the tellers in an hour is

$$
\left(\frac{10}{3}\right)(0.936) \times E[X \mid X \leq 7500] = \left(\frac{10}{3}\right)(0.936) \times \frac{1620}{0.936} = 5400.
$$

The expected total per day (6 hours) is $6 \times 5400 = 32,400$.

Answer B

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 304 -->

Section 17 Problem Set Solutions
289

14. The losses can be separated into two independent Poisson processes, one for Disease 1, and one for other diseases. The Poisson rate for Disease 1 is $\left(\frac{1}{16}\right)(.16) = .01$, and the rate for other diseases is .15. The severity for Disease 1 is $X_{1}$, with mean 5 and variance 2500 and $X_{2}$ for other diseases with mean 10 and variance 400. The aggregate loss for one life is the combination of the compound distributions, $S_{1}$ being losses for Disease 1, and $S_{2}$ being losses for other diseases.

$E[S_1] = (.01)(5) = .05$, $Var[S_1] = (.01)(2525) = 25.25$ (the second moment of $X_{1}$ is 2525), and $E[S_2] = (.15)(10) = 1.5$ and $Var[S_2] = (.15)(500) = 75$.

Then $S$, aggregate losses for one life, has mean $E[S] = 1.55$ and variance $Var[S] = 100.25$.

Aggregate losses for 100 independent lives, say $W$, has mean 155 and variance 10,025.

Applying the normal approximation to $W$, the aggregate premium is $A$, where

$$
.24 = P[W > A] = P\left[\frac{W - 155}{\sqrt{10,025}} > \frac{A - 155}{\sqrt{10,025}}\right] = 1 - \Phi\left(\frac{A - 155}{\sqrt{10,025}}\right),
$$

so that $\frac{A - 155}{\sqrt{10,025}} = .7065$ and then $A = 225.7$. This is the premium if none obtains the vaccine. If everyone obtains the vaccine, then $S_{1}$ losses are eliminated, and aggregate losses $U$ for the 100 lives has mean $E[U] = 100(1.5 + .15) = 165$ and $Var[U] = 100(75) = 7500$.

Then $.24 = P[U > B] = 1 - \Phi\left(\frac{B - 165}{\sqrt{7500}}\right)$, so that $\frac{B - 165}{\sqrt{7500}} = .7065$ and $B = 226.2$. $A / B = .998$.

Answer C

15. $E[S] = E[S_1] + E[S_2] = E[S_1] + \lambda_2 \times E[X^{(2)}] \to 52 = 20 + \lambda_2 \times 8 \to \lambda_2 = 4$

$$
\begin{array}{l}
Var[S] = Var[S_1] + Var[S_2] = Var[S_1] + \lambda_2 \times E\left[\left(X^{(2)}\right)^2\right] \\
\text{But, } E\left[\left(X^{(2)}\right)^2\right] = Var\left[X^{(2)}\right] + \left(E\left[X^{(2)}\right]\right)^2 = 61 + 8^2 = 125 \to 900 = Var[S_1] + 4 \times 125 \\
\rightarrow Var[S_1] = 400 = \lambda_1 \times E\left[\left(X^{(1)}\right)^2\right]. \text{Thus, } \frac{Var[S_1]}{E[S_1]} = \frac{400}{20} = 20 = \frac{E\left[\left(X^{(1)}\right)^2\right]}{E[X^{(1)}]}.
\end{array}
$$

Since $Var\left[X^{(1)}\right] = E\left[\left(X^{(1)}\right)^2\right] - \left(E\left[X^{(1)}\right]\right)^2 = 100$, we get a quadratic equation in $E\left[X^{(1)}\right]: \left(E\left[X^{(1)}\right]\right)^2 - 20E\left[X^{(1)}\right] + 100 = 0$, or equivalently, $E\left[X^{(1)}\right] = 10$.

Thus, $\lambda_1 = \frac{E[S_1]}{E[X^{(1)}]} = \frac{20}{10} = 2$.

Answer B

16. Each of the two groups has policies of the following type. There is a probability $q$ of a claim occurring, and given that a claim occurs, there is a claim amount random variable $B$.

Under these circumstances, the expected loss is $qE[B]$, and the variance of the loss can be found by mixing a loss of 0 with probability $1 - q$ and a loss of $B$ with probability $q$.

This will be $q \times E[B^2] - (q \times E[B])^2 = (E[B])^2 q(1 - q) + Var[B] \times q$.

For a policy from the first group of 100, the variance is

$(200)^2(0.05)(0.95) + \frac{400^2}{12} \times (0.05) = \frac{7700}{3}$. For a policy from the second group of 200, the variance is $(150)^2(0.06)(0.94) + \frac{300^2}{12} \times (0.06) = 1719$. The variance of aggregate claims is $(100)\left(\frac{7700}{3}\right) + (200)(1719) = 600,467$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 305 -->

Section 17 More Properties Of The Aggregate Loss

The question can also be analyzed from the compound distribution point of view.

Each policy in the first group of 100 policies has a .05 probability of claim, so the number of claims $N$ that arise from the first group of 100 policies has a binomial distribution with $m = 100$ and $q = 0.05$, so that $E[N] = (100)(0.05) = 5$

and $Var[N] = (100)(0.05)(0.95) = 4.75$

The amount of a claim $X$ (from the first group of 100) is uniformly distributed on $[0,400]$, and has mean $E[X] = 200$ and variance $Var[X] = \frac{400^2}{12}$. The variance of the aggregate of all claims from the first group of 100 policies is

$$
E [ N ] \times V a r [ X ] + V a r [ N ] \times (E [ X ]) ^ {2} = (5) \left(\frac {4 0 0 ^ {2}}{1 2}\right) + (4. 7 5) (2 0 0) ^ {2} = 2 5 6, 6 6 7.
$$

In a similar way, for the second group of 200 policies. $E[N] = (200)(0.06) = 12$,

$Var[N] = (200)(0.06)(0.94) = 11.28, E[X] = 150, Var[X] = \frac{300^2}{12}$. The variance of aggregate claims from the second group of 200 policies is $(12)\left(\frac{300^2}{12}\right) + (11.28)(150)^2 = 343,800$. The total variance is of aggregate claims from the two groups of policies is $256,667 + 343,800 = 600,467$.

Answer D

17. $2554.73 = E[S] + 1.645 \times \sqrt{Var[S]}$, and $2991.36 = E[S] + 2.326 \times \sqrt{Var[S]}$ so that

$$
\begin{array}{l}
\frac {2 5 5 4 . 7 3 - E [ S ]}{2 9 9 1 . 3 6 - E [ S ]} = \frac {1 . 6 4 5}{2 . 3 2 6} = . 7 0 7 2 \text { and thus, } E [ S ] = 1 5 0 0, \text { and } V a r [ S ] = 4 1 1, 1 0 0 \\
\text {B u t , } E [ S ] = 2 0 0 \times (0. 0 2) \times \mu + 3 0 0 \times (0. 0 1) \times 2 \mu + 1 0 0 \times (. 0 1) \times 5 \mu = 1 5 \mu = 1 5 0 0 \rightarrow \mu = 1 0 0, \\
\text {a n d } V a r [ S ] = 2 0 0 \times \left[ (0. 0 2) (0. 9 8) \times 1 0 0 ^ {2} + (0. 0 2) \times \sigma^ {2} \right] \\
+ 3 0 0 \times \left[ (0. 0 1) (. 9 9) \times 2 0 0 ^ {2} + (0. 0 1) \times 2. 5 \sigma^ {2} \right] \\
+ 1 0 0 \times \left[ (0. 0 1) (0. 9 9) \times 5 0 0 ^ {2} + (0. 0 1) \times 2. 5 \sigma^ {2} \right] = 4 1 1, 1 0 0 \rightarrow \sigma^ {2} = 4 0 0 \\
\end{array}
$$

18. There are (at least) two approaches to solving this problem.

(1) Each job offer can be classified as either Type 1 (wage offer is over 28,000, so accept) or Type 2 (wage offer is under 28,000, so reject). Any particular offer has probability $p = P[X > 28,000] = 1 - \Phi(1) = .1587$ of being accepted (as in solution (1)). The number of acceptable offers within 3 months, $N$, has a Poisson distribution with mean 0.9522. The probability that no acceptable offers arrive within 3 months is $P[N = 0] = e^{-0.9522} = 0.386$.

(2) The number of job offers $N$ that will arrive in a 3-month period has a Poisson distribution with a mean of 6. We are asked to find

$P[$ no acceptable job offer arrives within three months $] = P[A]$.

$$
P [ A ] = \sum_ {k = 0} ^ {\infty} P [ A \mid N = k ] \times P [ N = k ] = \sum_ {k = 0} ^ {\infty} P [ A \mid N = k ] \times e ^ {- 6} \times \frac {6 ^ {k}}{k !}
$$

A job offer is unacceptable if the wage $X$ is less than 28,000. Since $X$ has a lognormal distribution with $\mu = 10.12$, and $\sigma = .12$, the probability that a particular job offer is unacceptable is

$$
P [ X <   2 8, 0 0 0 ] = P [ \ln X <   \ln 2 8, 0 0 0 ] P \left[ \frac {\ln X - 1 0 . 1 2}{. 1 2} <   \frac {1 0 . 2 4 - 1 0 . 1 2}{. 1 2} \right] = \Phi (1) = 0. 8 4 1 3.
$$

Since the wages on different offers are mutually independent,

$$
P [ A \mid N = k ] = (P [ X <   2 8, 0 0 0 ]) ^ {k} = (. 8 4 1 3) ^ {k}.
$$

Then, $P[A] = \sum_{k=0}^{\infty}(0.8413)^{k} \times e^{-6} \times \frac{6^{k}}{k!} = e^{-6} \times \sum_{k=0}^{\infty}\frac{[6 \times (0.8413)]^{k}}{k!} = e^{-6} \times e^{6 \times (0.8413)} = 0.386.$

Answer B

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 306 -->

Section 17 Problem Set Solutions
291

19. All members have an expected emergency dental cost of $(0.05)(400) = 20$. For those that go for a check-up there is a definite cost of 75 plus an additional expected cost of $(0.25)(150) = 37.50$ for a total expected cost of 112.50 for those who go for a check-up. This results in a total expected cost per member (per year) of $20 + (0.8)(112.50) = 110$. (We can regard the claim variable per member as $Y = X_{1} + X_{2}$, where $X_{1}$ is the part of the claim due to going for a check-up, and $X_{2}$ is the part of the claim due to emergency dental treatment.) Then, $E[X_{2}] = (0.05)(400) = 20$ and $E[X_{1}] = E[E[X_{1} \mid I]]$ where $I$ is the indicator, with $I = 0$ that the individual has not gone for a checkup and $I = 1$ indicating that the individual has gone for a check-up. Now, let $B$ be the claim random variable given that the individual has gone for a check-up.

Then $E[X_1 \mid I = 1] = E[B] = E[E[B \mid J]]$, where $J$ is the indicator random variable for which $J = 0$ indicates no further treatment is required and $J = 1$ indicates further treatment is required. Thus, $E[X_1 \mid I = 1] = (75)(.075) + (225)(0.25) = 112.50$, and

$$
E \left[ X _ {1} \right] = E \left[ X _ {1} \mid I = 0 \right] \times P r [ I = 0 ] + E \left[ X _ {1} \mid I = 1 \right] \times P r [ I = 1 ] = 0 \times 0. 2 + 1 1 2. 5 0 \times 0. 8 = 9 0.
$$

Since $X_{1}$ and $X_{2}$ are independent, $Var\left[X_1 + X_2\right] = Var\left[X_1\right] + Var\left[X_2\right]$.

$Var\left[X_2\right]$ is found in the usual way to be

$$
V a r \left[ X _ {2} \right] = (0. 0 5) (0. 9 5) \left(4 0 0 ^ {2}\right) + (0. 0 5) \left(2 0 0 ^ {2}\right) = 9, 6 0 0.
$$

We can find $Var[X_1]$ from $Var[X_1] = Var[E[X_1 \mid I]] + E[Var[X_1 \mid I]]$.

$E\left[X_1\mid I\right]$ is equal to 0 if $I = 0$ and is equal to 112.50 if $I = 1$.

Since $Pr[I = 0] = 0.2$, it follows that

$$
V a r \left[ E \left[ X _ {1} \mid I \right] \right] = 0 ^ {2} \times (0. 2) + (1 1 2. 5 0 ^ {2}) \times (0. 8) - [ (1 1 2. 5 0) (0. 8) ] ^ {2} = 2, 0 2 5.
$$

Also, $Var\left[X_1\mid I = 0\right] = 0$, and if $I = 1$ then

$$
V a r \left[ X _ {1} \mid I = 1 \right] = V a r [ B ] = V a r [ E [ B \mid J ] ] + E [ V a r [ B \mid J ] ]
$$

Now, $E[B \mid J = 0] = 75$ (prob. 0.75) and $E[B \mid J = 1] = 75 + 150 = 225$ (prob. 0.25), thus, $Var[E[B \mid J]] = (75^2)(0.75) + (225^2)(0.25) - [(75)(0.75) + (225)(0.25)]^2 = 4,218.75$

We also have $Var[B \mid J = 0] = 0$ and $Var[B \mid J = 1] = 100$, so that $E[Var[B \mid J]] = 25$. Then we have $Var[X_1 \mid I = 1] = 4,218.75 + 25 = 4,243.75$, and

$$
E \left[ V a r \left[ X _ {1} \mid I \right] \right] = 0 \times (0. 2) + (4, 2 4 3. 7 5) (. 8) = 3, 3 9 5
$$

It then follows that $Var\left[X_1\right] = 2,025 + 3,395 = 5,420$, and then

$$
V a r \left[ X _ {1} + X _ {2} \right] = 5, 4 2 0 + 9, 6 0 0 = 1 5, 0 2 0
$$

With $n$ members the aggregate claim random variable $S = \sum_{i}^{n} Y_{i}$, has mean 110n and variance 15,020n and the probability that premium collected (125n) will exceed total claims is

$$
P r [ 1 2 5 n \geq S ] = P r \left[ \frac {1 2 5 n - 1 1 0 n}{\sqrt {1 5 , 0 2 0 n}} \geq \frac {S - E [ S ]}{\sqrt {V a r [ S ]}} \right] = 0. 9 5
$$

Using the normal approximation, $\frac{S - E[S]}{\sqrt{Var[S]}}$ has a distribution which is approximately standard normal, and thus, $\frac{125n - 110n}{\sqrt{15,020n}} = 1.645$. Solving for $n$ results in $n \geq 180.6$.

Note that it is possible to find $Var\left[X_1\right]$ in an alternative way.

(i) $X_{1}$ is 0 with prob. .2 (if the individual does not go for a check-up - call this event $T = 1$), note that $E[X_1\mid T = 1] = 0$ and $Var[X_1\mid T = 1] = 0$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 307 -->

Section 17 More Properties Of The Aggregate Loss

(ii) $X_{1}$ is 75 with prob. .6 (if he goes for a check-up and requires no additional treatment - prob. $(0.8)(0.75) = 0.6-$ call this event $T = 2$), note that $E[X_1\mid T = 2] = 75$ and $Var[X_1\mid T = 2] = 0$; and
(iii) $X_{1}$ is $75 + Z$ (additional treatment cost) with prob. .2 (call this event $T = 3$), note that $E[X_1\mid T = 3] = 75 + 150 = 225$ and $Var[X_1\mid T = 3] = 100$.

Then $Var[X_1] = Var[E[X_1 \mid T]] + E[Var[X_1 \mid T]]$.

First, $E[Var[X_1 \mid T]] = (0)(.2) + (0)(.6) + (100)(.2) = 20$, and second

$Var[E[X_1 \mid T]] = (0^2)(0.2) + (75^2)(0.6) + (225^2)(0.2) - [(0)(0.2) + (75)(0.6) + (225)(0.2)]^2 = 5,400$. Then, $Var[X_1] = 5,420$

Answer C

![img-0.jpeg](_assets/Section 17 More Properties Of The Aggregate Loss/p307-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
