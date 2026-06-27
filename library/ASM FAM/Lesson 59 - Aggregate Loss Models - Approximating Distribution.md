<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 59 Aggregate Loss Models: Approximating Distribution -->



<!-- page 1141 -->

# Lesson 59

# Aggregate Loss Models: Approximating Distribution

Reading: Loss Models Fifth Edition 9.3.1, 9.8.2

The aggregate distribution may be approximated with a normal distribution. This may be theoretically justified by the Central Limit Theorem if the group is large.

If severity is discrete, then the aggregate loss distribution is discrete, and a continuity correction is required. This means that whenever the distribution  $X$  assumes values  $a$  and  $b$  ( $a < b$ ) but no value in between, all of the following statements are equivalent:

$X > a$
$X\geq b$
$X > c$  for any  $c\in (a,b)$

To assure they all result in the same answer, you evaluate the probability that  $X$  is greater than the midpoint of the interval,  $\operatorname{Pr}(X > (a + b) / 2)$ . Similarly the following statements are all equivalent:

$X\leq a$
$X <   b$
$X <   c$  for any  $c\in (a,b)$

so you evaluate  $\operatorname{Pr}\big(X < (a + b) / 2\big)$ . For example, if  $S$  can assume the values 100 or 110 but nothing in between, and you want to evaluate  $\operatorname{Pr}(S > 100)$ , you instead evaluate  $\operatorname{Pr}(S > 105)$ , and if you want to evaluate  $\operatorname{Pr}(S \leq 100)$ , you instead evaluate  $\operatorname{Pr}(S \leq 105)$ .

EXAMPLE 59A \* For a group insurance policy, the number of claims from the group has a binomial distribution with mean 100 and variance 20. The size of each claim has the following distribution:

|  Claim Size | Probability  |
| --- | --- |
|  1 | 0.50  |
|  2 | 0.35  |
|  3 | 0.10  |
|  4 | 0.05  |

Using the approximating normal distribution, calculate the probability that aggregate claims from this group will be greater than 180.

SOLUTION: The mean of the secondary distribution is

$$
\mathbf {E} [ X ] = 0. 5 0 (1) + 0. 3 5 (2) + 0. 1 0 (3) + 0. 0 5 (4) = 1. 7 0.
$$

The second moment is

$$
\mathbf {E} [ X ^ {2} ] = 0. 5 0 (1 ^ {2}) + 0. 3 5 (2 ^ {2}) + 0. 1 0 (3 ^ {2}) + 0. 0 5 (4 ^ {2}) = 3. 6 0.
$$

Therefore  $\operatorname{Var}(X) = 3.6 - 1.7^2 = 0.71$ . We then calculate the moments of  $S$ :

$$
\mathbf {E} [ S ] = 1 0 0 (1. 7) = 1 7 0
$$

$$
\operatorname {V a r} (S) = 1 0 0 (0. 7 1) + 2 0 (1. 7 ^ {2}) = 1 2 8. 8
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1142 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

Then the probability that aggregate losses are greater than 180, with the continuity correction, is

$$
1 - \Phi \left(\frac {1 8 0 . 5 - 1 7 0}{\sqrt {1 2 8 . 8}}\right) = 1 - \Phi (0. 9 2 5 1 9) = 1 - 0. 8 2 2 5 7 = \boxed {0. 1 7 7 4 3}
$$

Without the continuity correction, the answer would have been  $1 - \Phi \big((180 - 170) / \sqrt{128.8}\big) = 1 - \Phi (0.88113) = 1 - 0.82088 = 0.18912$ .

If severity has a continuous distribution, no continuity correction is made since  $S$  has a continuous distribution when  $X$  is continuous.

EXAMPLE 59B [1999 C3 Sample:25] For aggregate losses  $S = X_{1} + X_{2} + \dots + X_{N}$ , you are given:

-  $N$  has a Poisson distribution with mean 500.
-  $X_{1}, X_{2}, \ldots$  have mean 100 and variance 100.
-  $N, X_1, X_2 \ldots$  are mutually independent.

You are also given:

- For a portfolio of insurance policies, the loss ratio is the ratio of aggregate losses to aggregate premiums collected.
- The premium collected is 1.1 times the expected aggregate losses.

Using the normal approximation to the compound Poisson distribution, calculate the probability that the loss ratio exceeds 0.95.

Solution:  $\mathbf{E}[S] = \mathbf{E}[N|\mathbf{E}[X] = 500(100) = 50,000$ . Therefore, premium is  $1.1(50,000) = 55,000$ . For the loss ratio to equal 0.95, losses must be  $(0.95)(55,000) = 52,250$ . Next we calculate the variance of  $S$ . For a compound Poisson distribution, this reduces to  $\lambda \mathbf{E}\left[X^2\right] = 500(100 + 100^2) = 5,050,000$ . The probability we require is then

$$
1 - \Phi \left(\frac {5 2 , 2 5 0 - 5 0 , 0 0 0}{\sqrt {5 , 0 5 0 , 0 0 0}}\right) = 1 - \Phi \left(\frac {2 , 2 5 0}{2 , 2 4 7 . 2 2}\right) = 1 - \Phi (1. 0 0 1 2 4) = 1 - 0. 8 4 1 7 4 = \boxed {0. 1 5 8 3 6}.
$$

![img-0.jpeg](_assets/Lesson 59 - Aggregate Loss Models - Approximating Distribution/p1142-i0-img-0.jpeg)

Quiz 59-1 Claim counts follow a geometric distribution with  $\beta = 0.15$ . Claim sizes follow an inverse gamma distribution with parameters  $\alpha = 3$ ,  $\theta = 1000$ .

Calculate the Value-at-Risk of aggregate losses at the  $95\%$  security level using the normal approximation.

When the sample isn't large enough and has a heavy tail, the symmetric normal distribution isn't appropriate. Sometimes the lognormal distribution is used instead, even though there is no theoretical justification. The parameters of the lognormal are selected by matching the mean and the variance.

EXAMPLE 59C The number of claims on a policy has a Poisson distribution with  $\lambda = 0.1$ . Claim sizes have a gamma distribution with  $\alpha = 0.5$ ,  $\theta = 1000$ .

Aggregate losses  $S$  for the policy are approximated with a lognormal distribution matching the mean and variance of the aggregate distribution.

Calculate  $F_{S}(80)$  using this approximation.

Solution: The primary distribution is Poisson, so we use equation (58.4) to compute the variance of the aggregate distribution.

$$
\begin{array}{l} \mathbf {E} [ X ] = (0. 5) (1 0 0 0) = 5 0 0 \\ \mathbf {E} \left[ X ^ {2} \right] = \theta^ {2} (\alpha + 1) (\alpha) = (1 0 0 0 ^ {2}) (1. 5) (0. 5) = 7 5 0, 0 0 0 \\ \mathbf {E} [ S ] = \lambda \mathbf {E} [ X ] = (0. 1) (5 0 0) = 5 0 \\ \operatorname {V a r} (S) = \lambda \mathbf {E} \left[ X ^ {2} \right] = (0. 1) (7 5 0, 0 0 0) = 7 5, 0 0 0 \\ \mathbf {E} \left[ S ^ {2} \right] = 7 5, 0 0 0 + 5 0 ^ {2} = 7 7, 5 0 0 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1143 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

Equating the first two raw moments of the distributions is equivalent to equating the means and variances of the distributions. We now equate the first two raw moments of a lognormal to the corresponding moments of the aggregate distribution.

$$
\mathbf {E} [ S ] = e ^ {\mu + 0. 5 \sigma^ {2}} = 5 0
$$

$$
\mathbf {E} [ S ^ {2} ] = e ^ {2 \mu + 2 \sigma^ {2}} = 7 7, 5 0 0
$$

Taking logarithms,

$$
\mu + 0. 5 \sigma^ {2} = \ln 5 0
$$

$$
2 \mu + 2 \sigma^ {2} = \ln 7 7, 5 0 0
$$

Subtracting twice the first expression from the second expression,

$$
\sigma^ {2} = \ln 7 7, 5 0 0 - 2 \ln 5 0 = 3. 4 3 4 0
$$

$$
\sigma = \sqrt {3. 4 3 4 0} = 1. 8 5 3 1
$$

Solving the first expression for  $\mu$

$$
\mu = \ln 5 0 - 0. 5 (3. 4 3 4 0) = 2. 1 9 5 0
$$

$$
\operatorname {S o} F _ {S} (8 0) = \Phi \left(\frac {\ln 8 0 - 2 . 1 9 5 0}{1 . 8 5 3 1}\right) = \Phi (1. 1 8 0 2) = \boxed {0. 8 8 1 0}.
$$

Another approximating distribution to consider is the gamma distribution, which also has two parameters, so that matching the mean and variance is sufficient.

So far, we have been discussing the collective risk model. Similar approximating distributions can be used for the individual risk model.

The following example deals with frequency only.

EXAMPLE 59D For a group life insurance policy, you have the following statistics for the group:

|  Age group | Number in group | Assumed mortality rate  |
| --- | --- | --- |
|  30–34 | 22 | 0.005  |
|  35–39 | 18 | 0.006  |
|  40–44 | 15 | 0.009  |
|  45–49 | 10 | 0.013  |

Using a normal approximation and a lognormal approximation, calculate the probability of 2 or more deaths in a year.

SOLUTION: Since the number of deaths is discrete, a continuity correction is appropriate, so we will calculate the probability  $\operatorname{Pr}(N \geq 1.5)$ .

The individual distributions are binomial with  $m = 1$  and  $q$  varying. All lives are assumed to be independent. Assume this even if the question doesn't say it, unless the question says otherwise. Therefore, the mean is the sum of the means and the variance is the sum of the variances. For a binomial, the mean is  $mq$  and the variance is  $mq(1 - q)$ . We have

$$
\mathbf {E} [ N ] = 2 2 (0. 0 0 5) + 1 8 (0. 0 0 6) + 1 5 (0. 0 0 9) + 1 0 (0. 0 1 3) = 0. 4 8 3
$$

$$
\operatorname {V a r} (N) = 2 2 (0. 0 0 5) (0. 9 9 5) + 1 8 (0. 0 0 6) (0. 9 9 4) + 1 5 (0. 0 0 9) (0. 9 9 1) + 1 0 (0. 0 1 3) (0. 9 8 7) = 0. 4 7 8 8 9 7
$$

$$
\mathbf {E} [ N ^ {2} ] = 0. 4 8 3 ^ {2} + 0. 4 7 8 8 9 7 = 0. 7 1 2 1 8 6
$$

For the normal distribution, the probability of 1.5 or more deaths is

$$
\Pr (N \geq 1. 5) = 1 - \Phi \left(\frac {1 . 5 - 0 . 4 8 3}{\sqrt {0 . 4 7 8 8 9 7}}\right) = 1 - \Phi (1. 4 6 9 6) = 1 - 0. 9 2 9 2 = \boxed {0. 0 7 0 8}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1144 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

For the lognormal distribution, as in the previous example,

$$
\begin{array}{l}
\mu + 0.5 \sigma^{2} = \ln 0.483 \\
2 \mu + 2 \sigma^{2} = \ln 0.712186 \\
\sigma^{2} = \ln 0.712186 - 2 \ln 0.483 = 1.1161 \\
\sigma = \sqrt{1.1161} = 1.0564 \\
\mu = \ln 0.483 - 0.5(1.1161) = -1.2858 \\
Pr(S \geq 1.5) = 1 - \Phi\left(\frac{\ln 1.5 - (-1.2858)}{1.0564}\right) = 1 - \Phi(1.60097) = 1 - 0.94531 = \boxed{0.05469}
\end{array}
$$

You may be curious how close these approximations are to the actual probability. You can calculate the probability of 0 deaths $(0.995^{22})(0.994^{18})(0.991^{15})(0.987^{10}) = 0.6157$ and the probability of 1 death, which works out to 0.3000. The probability of 2 or more deaths is then 0.0843. So neither approximation was that good.

# Exercises

59.1. The annual number of losses for each insured follows a Poisson distribution with parameter $\lambda$. The parameter $\lambda$ varies by insured according to a gamma distribution with mean $\frac{1}{2}$, variance $\frac{1}{2}$, but does not vary by year for any single insured. There are 1500 insureds.

Using the normal approximation, calculate the probability of more than 1600 claims in two years.

59.2. [4B-S96:7] (3 points) You are given the following:

- The number of claims follows a negative binomial distribution with mean 800 and variance 3,200.
- Claim sizes follow a transformed gamma distribution with mean 3,000 and variance 36,000,000.
- The number of claims and claim sizes are independent.

Using the Central Limit Theorem, determine the approximate probability that the aggregate losses will exceed 3,000,000.

(A) Less than 0.005
(B) At least 0.005, but less than 0.01
(C) At least 0.01, but less than 0.10
(D) At least 0.10, but less than 0.50
(E) At least 0.50

59.3. [4B-F96:31] (2 points) You are given the following:

- A portfolio consists of 1,600 independent risks.
- For each risk, the probability of at least one claim is 0.5.

Using the Central Limit Theorem, determine the approximate probability that the number of risks in the portfolio with at least one claim will be greater than 850.

(A) Less than 0.01
(B) At least 0.01, but less than 0.05
(C) At least 0.05, but less than 0.10
(D) At least 0.10, but less than 0.20
(E) At least 0.20

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1145 -->

EXERCISES FOR LESSON 59
1123

59.4. The number of claims for a portfolio of insureds has a negative binomial distribution with parameters $r = 10$ and $\beta = 3$. The size of claims has the following distribution:

$$
F(x) = 1 - 0.5 \left(\frac{2000}{2000 + x}\right)^3 - 0.5 \left(\frac{10,000}{10,000 + x}\right)^3 \quad x \geq 0.
$$

Claim counts and claim sizes are independent.

Using the normal approximation, determine the probability that aggregate claims will be greater than 100,000.

59.5. The number of claims for an insurance coverage averages 3 per month, with standard deviation 2. Each claim has a gamma distribution with parameters $\alpha = 20$ and $\theta = 0.1$. Claim counts and claim sizes are independent.

Using the normal approximation, determine the probability that the aggregate losses for a year will be less than 60.

59.6. The number of claims for an insurance coverage has a Poisson distribution with mean $\lambda$. Claim size has the following distribution:

$$
F(x) = 1 - \left(\frac{3000}{3000 + x}\right)^3 \quad x \geq 0.
$$

Claim counts and claim sizes are independent.

Using the normal approximation, the probability that aggregate losses will be greater than 4000 is 0.27425.

Determine $\lambda$.

59.7. For a group of insureds, you are given the following information regarding losses per individual per year:

|   | Number | Amount  |
| --- | --- | --- |
|  Mean | 0.2 | 1000  |
|  Standard deviation | 0.1 | 700  |

Number of losses and amount of losses are independent.

The insurance group has 76 insureds.

Using the normal approximation, determine the probability that aggregate losses for a year will exceed 15,000.

59.8. The annual number of claims on an insurance coverage has a Poisson distribution with mean 4. Claim size is uniformly distributed on $[0, u]$. Number of claims and claim sizes are independent. Using the normal approximation, you calculate that the probability that aggregate claims for a year will be greater than 50,000 is 0.27425.

Determine $u$.

59.9. [151-83-94:17] (3 points) An insurer offers group term life insurance coverage on 250 mutually independent lives for a premium of 350. The probability of a claim is 0.02 for each life. The distribution of number of lives by face amount is:

|  Face Amount | Number of Lives  |
| --- | --- |
|  20 | 100  |
|  50 | 100  |
|  100 | 50  |

Reinsurance is purchased which costs $120\%$ of expected claims above a retention limit of 40 per life.

Using the normal approximation to the distribution of retained claims, determine the probability that the total of retained claims and reinsurance premiums exceeds the premium.

(A) 0.10

(B) 0.12

(C) 0.14

(D) 0.16

(E) 0.18

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 1146 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

Use the following information for questions 59.10 and 59.11:

You are given the following:

i) The number of claims per year follows a Poisson distribution with mean 300.
ii) Claim sizes follow a Generalized Pareto distribution with parameters  $\theta = 1000$ ,  $\alpha = 3$ , and  $\tau = 2$ .
iii) The number of claims and claim sizes are independent.

59.10. [4B-F99:12] (2 points) Determine the probability that annual aggregate losses will exceed 360,000.

(A) Less than 0.01
(B) At least 0.01, but less than 0.03
(C) At least 0.03, but less than 0.05
(D) At least 0.05, but less than 0.07
(E) At least 0.07

59.11. [4B-F99:13] (2 points) After a number of years, the number of claims per year still follows a Poisson distribution, but the expected number of claims per year has been cut in half. Claim sizes have increased uniformly by a factor of two.

Determine the probability that annual aggregate losses will exceed 360,000.

(A) Less than 0.01
(B) At least 0.01, but less than 0.03
(C) At least 0.03, but less than 0.05
(D) At least 0.05, but less than 0.07
(E) At least 0.07

59.12. [3-S00:16] You are given:

|   | Mean | Standard Deviation  |
| --- | --- | --- |
|  Number of Claims | 8 | 3  |
|  Individual Losses | 10,000 | 3,937  |

Using the normal approximation, determine the probability that the aggregate loss will exceed  $150\%$  of the expected loss.

(A)  $\Phi (1.25)$

(B)  $\Phi (1.5)$

(C)  $1 - \Phi (1.25)$

(D)  $1 - \Phi (1.5)$

(E)  $1.5\Phi (1)$

59.13. [3-F00:2] In a clinic, physicians volunteer their time on a daily basis to provide care to those who are not eligible to obtain care otherwise. The number of physicians who volunteer in any day is uniformly distributed on the integers 1 through 5. The number of patients that can be served by a given physician has a Poisson distribution with mean 30.

Determine the probability that 120 or more patients can be served in a day at the clinic, using the normal approximation with continuity correction.

(A)  $1 - \Phi (0.68)$

(B)  $1 - \Phi (0.72)$

(C)  $1 - \Phi (0.93)$

(D)  $1 - \Phi (3.13)$

(E)  $1 - \Phi (3.16)$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1147 -->

EXERCISES FOR LESSON 59
1125

59.14. [3-F00:32] For an individual over 65:

i) The number of pharmacy claims is a Poisson random variable with mean 25.
ii) The amount of each pharmacy claim is uniformly distributed between 5 and 95.
iii) The amounts of the claims and the number of claims are mutually independent.

Determine the probability that aggregate claims for this individual will exceed 2000 using the normal approximation.

(A) 1 - Φ(1.33)
(B) 1 - Φ(1.66)
(C) 1 - Φ(2.33)
(D) 1 - Φ(2.66)
(E) 1 - Φ(3.33)

59.15. [3-F02:6] The number of auto vandalism claims reported per month at Sunny Daze Insurance Company (SDIC) has mean 110 and variance 750. Individual losses have mean 1101 and standard deviation 70. The number of claims and the amounts of individual losses are independent.

Using the normal approximation, calculate the probability that SDIC's aggregate auto vandalism losses reported for a month will be less than 100,000.

(A) 0.24
(B) 0.31
(C) 0.36
(D) 0.39
(E) 0.49

59.16. [3-S01:16, FAM-S Sample Question #28] A dam is proposed for a river which is currently used for salmon breeding. You have modeled:

i) For each hour the dam is opened the number of salmon that will pass through and reach the breeding grounds has a distribution with mean 100 and variance 900.
ii) The number of eggs released by each salmon has a distribution with mean of 5 and variance of 5.
iii) The number of salmon going through the dam each hour it is open and the numbers of eggs released by the salmon are independent.

Using the normal approximation for the aggregate number of eggs released, determine the least number of whole hours the dam should be left open so the probability that 10,000 eggs will be released is greater than 95%.

(A) 20
(B) 23
(C) 26
(D) 29
(E) 32

59.17. [3-F02:27, FAM-S Sample Question #21] At the beginning of each round of a game of chance the player pays 12.5. The player then rolls one die with outcome N. The player then rolls N dice and wins an amount equal to the total of the numbers showing on the N dice. All dice have 6 sides and are fair.

Using the normal approximation, calculate the probability that a player starting with 15,000 will have at least 15,000 after 1000 rounds.

(A) 0.01
(B) 0.04
(C) 0.06
(D) 0.09
(E) 0.12

59.18. [3-F01:7, FAM-S Sample Question #24] You own a fancy light bulb factory. Your workforce is a bit clumsy—they keep dropping boxes of light bulbs. The boxes have varying numbers of light bulbs in them, and when dropped, the entire box is destroyed.

You are given:

Expected number of boxes dropped per month: 50
Variance of the number of boxes dropped per month: 100
Expected value per box: 200
Variance of the value per box: 400

You pay your employees a bonus if the value of light bulbs destroyed in a month is less than 8000.

Assuming independence and using the normal approximation, calculate the probability that you will pay your employees a bonus next month.

(A) 0.16
(B) 0.19
(C) 0.23
(D) 0.27
(E) 0.31

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1148 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.19. [SOA3-F03:4, FAM-S Sample Question #15] Computer maintenance costs for a department are modeled as follows:

i) The distribution of the number of maintenance calls each machine will need in a year is Poisson with mean 3.
ii) The cost for a maintenance call has mean 80 and standard deviation 200.
iii) The number of maintenance calls and the costs of the maintenance calls are all mutually independent.

The department must buy a maintenance contract to cover repairs if there is at least a 10% probability that aggregate maintenance costs in a given year will exceed 120% of the expected costs.

Using the normal approximation for the distribution of the aggregate maintenance costs, calculate the minimum number of computers needed to avoid purchasing a maintenance contract.

(A) 80

(B) 90

(C) 100

(D) 110

(E) 120

59.20. [SOA3-F03:33, FAM-S Sample Question #18] A towing company provides all towing services to members of the City Automobile Club. You are given:

i)

|  Towing Distance | Towing Cost | Frequency  |
| --- | --- | --- |
|  0–9.99 miles | 80 | 50%  |
|  10–29.99 miles | 100 | 40%  |
|  30+ miles | 160 | 10%  |

ii) The automobile owner must pay 10% of the cost and the remainder is paid by the City Automobile Club.
iii) The number of towings has a Poisson distribution with mean of 1000 per year.
iv) The number of towings and the cost of individual towings are all mutually independent.

Using the normal approximation for the distribution of aggregate towing costs, calculate the probability that the City Automobile Club pays more than 90,000 in any given year.

(A) 3%

(B) 10%

(C) 50%

(D) 90%

(E) 97%

59.21. [FAM-S Sample Question #86] For a product liability policy, you are given

i) The following statistics for products X and Y

|   |   | Product X | Product Y  |
| --- | --- | --- | --- |
|  Number of Claims | Mean | 10 | 2  |
|   |  Standard Deviation | 3 | 1  |
|  Loss Amount | Mean | 20 | 50  |
|   |  Standard Deviation | 5 | 10  |

ii) Loss amounts and claim numbers are independent within and between products.
iii) Aggregate losses, for both products combined, approximately follow the normal distribution.

Determine the probability that aggregate losses for both products combined exceed 400.

(A) Less than 0.10
(B) At least 0.10, but less than 0.15
(C) At least 0.15, but less than 0.20
(D) At least 0.20, but less than 0.25
(E) At least 0.25

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1149 -->

EXERCISES FOR LESSON 59
1127

59.22. [CAS3-F05:30] On January 1, 2005, Dreamland Insurance sold 10,000 insurance policies that pay $100 for each day in 2005 that a policyholder is in the hospital. The following assumptions were used in pricing the policies:

i) The probability that a given policyholder will be hospitalized during the year is 0.05. No policyholder will be hospitalized more than one time during the year.
ii) If a policyholder is hospitalized, the number of days spent in the hospital follows a lognormal distribution with $\mu = 1.039$ and $\sigma = 0.833$.

Using the normal approximation, calculate the premium per policy such that there is a $90\%$ probability that total premiums will exceed total losses.

(A) Less than 21.20
(B) At least 21.20, but less than 21.50
(C) At least 21.50, but less than 21.80
(D) At least 21.80, but less than 22.10
(E) At least 22.10

59.23. [FAM-S Sample Question #85] For the workers' compensation claims of a construction company you are given:

i) The annual number of claims follows the Poisson distribution with mean 20.
ii) Claim sizes X follow the lognormal distribution with $\mu = 4.2$ and $\sigma = 1.1$.
iii) The company retains the first 500 of each claim.
iv) Annual aggregate retained claims approximately follow the normal distribution.
v) $\mathbf{E}[(X\wedge 500)^2 ] = 26,189$

Determine the $90^{\mathrm{th}}$ percentile of the aggregate distribution of retained claims.

(A) Less than 2900
(B) At least 2900, but less than 3100
(C) At least 3100, but less than 3300
(D) At least 3300, but less than 3500
(E) At least 3500

59.24. [C-S07:17] You are given:

i) Aggregate losses follow a compound model.
ii) The claim count random variable has mean 100 and standard deviation 25.
iii) The single-loss random variable has mean 20,000 and standard deviation 5000.

Determine the normal approximation to the probability that aggregate claims exceed $150\%$ of expected costs.

(A) 0.023
(B) 0.056
(C) 0.079
(D) 0.092
(E) 0.159

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1150 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.25. [M-F05:18] In a CCRC, residents start each month in one of the following three states: Independent Living (State #1), Temporarily in a Health Center (State #2) or Permanently in a Health Center (State #3). Transitions between states occur at the end of the month. If a resident receives physical therapy, the number of sessions that the resident receives in a month has a geometric distribution with a mean which depends on the state in which the resident begins the month. The numbers of sessions received are independent. The number in each state at the beginning of a given month, the probability of needing physical therapy in the month, and the mean number of sessions received for residents receiving therapy are displayed in the following table:

|  State # | Number in state | Probability of needing therapy | Mean number of visits  |
| --- | --- | --- | --- |
|  1 | 400 | 0.2 | 2  |
|  2 | 300 | 0.5 | 15  |
|  3 | 200 | 0.3 | 9  |

Using the normal approximation for the aggregate distribution, calculate the probability that more than 3000 physical therapy sessions will be required for the given month.

(A) 0.21

(B) 0.27

(C) 0.34

(D) 0.42

(E) 0.50

59.26. [CAS3-F03:30] Speedy Delivery Company makes deliveries 6 days a week. The daily number of accidents involving Speedy vehicles follows a Poisson distribution with mean 3 and are independent. In each accident, damage to the contents of Speedy's vehicles is distributed as follows:

|  Amount of damage | Probability  |
| --- | --- |
|  $ 0 | 1/4  |
|  $2,000 | 1/2  |
|  $8,000 | 1/4  |

Using the normal approximation, calculate the probability that Speedy's weekly aggregate damages will not exceed $63,000.

(A) 0.24

(B) 0.31

(C) 0.54

(D) 0.69

(E) 0.76

59.27. [CAS3-F04:32] An insurance policy provides full coverage for the aggregate losses of the Widget Factory.

The number of claims for the Widget Factory follows a negative binomial distribution with mean 25 and coefficient of variation 1.2. The severity distribution is given by a lognormal distribution with mean 10,000 and coefficient of variation 3.

To control losses, the insurer proposes that the Widget Factory pay 20% of the cost of each loss.

Calculate the reduction in the 95th percentile of the normal approximation of the insurer's loss.

(A) Less than 5%
(B) At least 5%, but less than 15%
(C) At least 15%, but less than 25%
(D) At least 25%, but less than 35%
(E) At least 35%

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1151 -->

EXERCISES FOR LESSON 59
1129

59.28. [SOA3-F04:15, FAM-S Sample Question #34] Two types of insurance claims are made to an insurance company. For each type, the number of claims follows a Poisson distribution and the amount of each claim is uniformly distributed as follows:

|  Type of Claim | Poisson Parameter $\lambda$ for Number of Claims | Range of Each Claim Amount  |
| --- | --- | --- |
|  I | 12 | (0, 1)  |
|  II | 4 | (0, 5)  |

The numbers of claims of the two types are independent and the claim amounts and claim numbers are independent.

Calculate the normal approximation to the probability that the total of claim amounts exceeds 18.

(A) 0.37
(B) 0.39
(C) 0.41
(D) 0.43
(E) 0.45

59.29. [M-F05:34] Each life within a group medical expense policy has loss amounts which follow a compound Poisson process with $\lambda = 0.16$. Given a loss, the probability that it is for Disease 1 is $1/16$.

Loss amount distributions have the following parameters:

|   | Mean per loss | Standard Deviation per loss  |
| --- | --- | --- |
|  Disease 1 | 5 | 50  |
|  Other diseases | 10 | 20  |

Premiums for a group of 100 independent lives are set at a level such that the probability (using the normal approximation to the distribution for aggregate losses) that aggregate losses for the group will exceed aggregate premiums for the group is 0.24.

A vaccine that will eliminate Disease 1 and costs 0.15 per person has been discovered.

Define:

A = the aggregate premium assuming that no one obtains the vaccine, and

B = the aggregate premium assuming that everyone obtains the vaccine and the cost of the vaccine is a covered loss.

Calculate A/B.

(A) 0.94
(B) 0.97
(C) 1.00
(D) 1.03
(E) 1.06

59.30. For an insurance coverage, the number of claims follows a Poisson distribution with mean 2 and the size of claims follows a Poisson distribution with mean 10. Number of claims and claim sizes are independent.

Calculate the probability that aggregate losses will be less than or equal to 5, using the normal approximation.

59.31. For an insurance coverage, you are given

i) The number of claims for each insured follows a Poisson distribution with mean $\lambda$.
ii) $\lambda$ varies by insured according to a gamma distribution with parameters $\alpha = 4, \theta = 0.2$.
iii) Claim size, before application of policy limits, follows a single-parameter Pareto with parameters $\alpha = 3$, $\theta = 10,000$.
iv) Coverage is subject to a maximum covered loss of 20,000.
v) Number of claims and claim sizes are independent.

Calculate the probability that aggregate losses will be greater than 30,000, using the normal approximation.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1152 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.32. [M-F06:32, FAM-S Sample Question #61] For an aggregate loss distribution $S$:

i) The number of claims has a negative binomial distribution with $r = 16$ and $\beta = 6$.
ii) The claim amounts are uniformly distributed on the interval $(0,8)$.
iii) The number of claims and claim amounts are mutually independent.

Using the normal approximation for aggregate losses, calculate the premium such that the probability that aggregate losses will exceed the premium is $5\%$.

(A) 500

(B) 520

(C) 540

(D) 560

(E) 580

59.33. For an insurance company, claim counts per policy follow a Poisson distribution with $\lambda = 0.4$. Claim sizes follow a Pareto distribution with $\alpha = 3$ and $\theta = 10$. Claim counts and claim sizes are independent.

There are 500 policies in force.

Using the normal approximation, estimate the Tail-Value-at-Risk at the $90\%$ security level for the company.

59.34. [M-S05:40] For aggregate losses, $S$:

i) The number of losses has a negative binomial distribution with mean 3 and variance 3.6.
ii) The common distribution of the independent individual loss amounts is uniform from 0 to 20.

Calculate the $95^{\text{th}}$ percentile of the distribution of $S$ as approximated by the normal distribution.

(A) 61

(B) 63

(C) 65

(D) 67

(E) 69

59.35. [CAS3-S04:38] You are asked to price a Workers' Compensation policy for a large employer. The employer wants to buy a policy from your company with an aggregate limit of $150\%$ of total expected loss. You know the distribution for aggregate claims is Lognormal. You are also provided with the following:

|   | Mean | Standard Deviation  |
| --- | --- | --- |
|  Number of claims | 50 | 12  |
|  Amount of individual loss | 4,500 | 3,000  |

Calculate the probability that the aggregate loss will exceed the aggregate limit.

(A) Less than $3.5\%$
(B) At least $3.5\%$, but less than $4.5\%$
(C) At least $4.5\%$, but less than $5.5\%$
(D) At least $5.5\%$, but less than $6.5\%$
(E) At least $6.5\%$

59.36. Aggregate losses follow a collective risk model. Each loss follows a lognormal distribution with parameters $\mu = 5, \sigma = 1.2$. The number of losses per year follows a Poisson distribution with mean 0.7.

Estimate the probability that aggregate losses will exceed 300 using the lognormal approximation of aggregate losses.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1153 -->

EXERCISES FOR LESSON 59
1131

59.37. [CAS3-F05:34] Annual claim frequency follows a Poisson distribution with mean 10. Claim severity is exponentially distributed with mean 2,000.

Using the lognormal approximation of the aggregate loss distribution, calculate the probability that annual aggregate losses exceed 105% of expected annual losses.

(A) Less than 34.5%
(B) At least 34.5%, but less than 35.5%
(C) At least 35.5%, but less than 36.5%
(D) At least 36.5%, but less than 37.5%
(E) At least 37.5%

# Solutions

59.1. For each insured, the Poisson parameter over two years is $\Lambda = 2\lambda$. Since $\mathbf{E}[\Lambda] = 2\mathbf{E}[\lambda]$ and $\operatorname{Var}(\Lambda) = 4\operatorname{Var}(\lambda)$, the parameter $\Lambda$ follows a gamma distribution with mean 1 and variance 2. Let $N$ be the number of losses over the two-year period. Then $\mathbf{E}[N] = \mathbf{E}\big[\mathbf{E}[N\mid \Lambda]\big] = \mathbf{E}[\Lambda] = 1$ and the variance of $N$ is

$$
\operatorname{Var}(N) = \mathbf{E}\left[\operatorname{Var}(N \mid \Lambda)\right] + \operatorname{Var}\left(\mathbf{E}[N \mid \Lambda]\right) = \mathbf{E}[\Lambda] + \operatorname{Var}(\Lambda) = 1 + 2 = 3
$$

For 1500 insureds, the aggregate mean is 1500 and the aggregate variance is $1500(3) = 4500$. We make a continuity correction and check the probability that a normal distribution with these parameters is greater than 1600.5:

$$
\Pr(N > 1600) = 1 - \Phi\left(\frac{1600.5 - 1500}{\sqrt{4500}}\right) = 1 - \Phi(1.49817) = 1 - 0.93296 = \boxed{0.06704}
$$

59.2. The transformed gamma distribution is not in the tables, but all you need to do the calculation is the mean and variance of claim sizes. Let $S$ be aggregate losses. Using equation (58.2),

$$
\begin{array}{l}
\mathbf{E}[S] = \mathbf{E}[N]\mathbf{E}[X] = (800)(3000) = 2,400,000 \\
\operatorname{Var}(S) = \mathbf{E}[N]\operatorname{Var}(X) + \mathbf{E}[X]^2\operatorname{Var}(N) \\
= 800(36 \cdot 10^6) + (9 \cdot 10^6)3200 = 57,600 \times 10^6 \\
\sqrt{57,600 \times 10^6} = 240,000 \\
\Pr(S > 3,000,000) = 1 - \Phi\left(\frac{600,000}{240,000}\right) = 1 - \Phi(2.5) = 1 - 0.9938 = \boxed{0.0062} \quad (\mathbf{B})
\end{array}
$$

59.3. This is a binomial distribution with parameters $m = 1600$, $q = 0.5$. The mean is 800; the variance is 400. We will make a continuity correction.

$$
1 - \Phi\left(\frac{850.5 - 800}{\sqrt{400}}\right) = 1 - \Phi(2.525) = 1 - 0.99422 = \boxed{0.00578} \quad (\mathbf{A})
$$

Even if you (by mistake) didn't make a continuity correction, you would get the right range:

$$
1 - \Phi\left(\frac{850 - 800}{\sqrt{400}}\right) = 1 - \Phi(2.5) = 0.0062.
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1154 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.4. For a negative binomial distribution, the mean is $r\beta$ and the variance is $r\beta (1 + \beta)$.

$$
\mathbf {E} [ N ] = (1 0) (3) = 3 0
$$

$$
\operatorname {V a r} (N) = (1 0) (3) (4) = 1 2 0
$$

Severity is a mixture of two Pareto distributions with parameters $(\alpha, \theta) = (3, 2000)$ and $(3, 10,000)$. For each one, the mean is $\theta / (\alpha - 1)$ and the second moment is $2\theta^2 / ((\alpha - 1)(\alpha - 2))$.

$$
\mathbf {E} [ X ] = 0. 5 \left(\frac {2 0 0 0}{2} + \frac {1 0 , 0 0 0}{2}\right) = 3 0 0 0
$$

$$
\mathbf {E} [ X ^ {2} ] = 0. 5 \left(\frac {2 (2 0 0 0 ^ {2})}{2} + \frac {2 (1 0 , 0 0 0) ^ {2}}{2}\right) = 5 2 (1 0 ^ {6})
$$

$$
\operatorname {V a r} (X) = 5 2 \left(1 0 ^ {6}\right) - 3 0 0 0 ^ {2} = 4 3 \left(1 0 ^ {6}\right)
$$

$$
\mathbf {E} [ S ] = (3 0) (3 0 0 0) = 9 0, 0 0 0
$$

$$
\operatorname {V a r} (S) = 3 0 \left(4 3 \left(1 0 ^ {6}\right)\right) + 1 2 0 \left(3 0 0 0 ^ {2}\right) = 2 3 7 0 \left(1 0 ^ {6}\right)
$$

$$
\Pr (S > 1 0 0, 0 0 0) = 1 - \Phi \left(\frac {1 0 0 , 0 0 0 - 9 0 , 0 0 0}{\sqrt {2 3 7 0 (1 0 ^ {6})}}\right) = 1 - \Phi (0. 2 0 5 4 1) = 1 - 0. 5 8 1 3 7 = \boxed {0. 4 1 8 6 3}
$$

59.5. Let $N$ be the number of claims in a year. Then $\mathbf{E}[N] = 12(3) = 36$ and $\operatorname{Var}(N) = 12(4) = 48$. Let $X$ be claim severity. Then $\mathbf{E}[X] = (20)(0.1) = 2$ and $\operatorname{Var}(X) = (20)(0.1)^2 = 0.2$

$$
\mathbf {E} [ S ] = (3 6) (2) = 7 2
$$

$$
\operatorname {V a r} (S) = 3 6 (0. 2) + 4 8 (4) = 1 9 9. 2
$$

$$
\Phi \left(\frac {6 0 - 7 2}{\sqrt {1 9 9 . 2}}\right) = \Phi (- 0. 8 5 0 2) = \boxed {0. 1 9 7 6}
$$

59.6. Claim size $X$ is Pareto with parameters $\alpha = 3, \theta = 3000$, so $\mathbf{E}[X] = 3000 / 2 = 1500$ and $\mathbf{E}[X^2] = 3000^2$. Thus for aggregate losses $S$,

$$
\mathbf {E} [ S ] = 1 5 0 0 \lambda
$$

$$
\operatorname {V a r} (S) = \left(3 0 0 0 ^ {2}\right) \lambda \quad \text {by formula (58.4)}
$$

$\Phi^{-1}(0.27425) = -0.6$. Hence:

$$
\frac {4 0 0 0 - 1 5 0 0 \lambda}{\sqrt {(3 0 0 0 ^ {2}) \lambda}} = 0. 6 \tag {*}
$$

$$
4 0 0 0 - 1 5 0 0 \lambda = 0. 6 (3 0 0 0) \sqrt {\lambda} = 1 8 0 0 \sqrt {\lambda}
$$

$$
1 5 0 0 \lambda + 1 8 0 0 \sqrt {\lambda} - 4 0 0 0 = 0
$$

$$
\sqrt {\lambda} = \frac {- 1 8 0 0 \pm \sqrt {1 8 0 0 ^ {2} + 4 (1 5 0 0) (4 0 0 0)}}{2 (1 5 0 0)} = 1. 1 3 9 7, - 2. 3 3 9 7
$$

$$
\lambda = 1. 2 9 9, 5. 4 7 4
$$

However, 5.474 gives $-0.6$ when plugged back into $(^{*})$, so the correct answer is 1.299.

59.7. Let $S$ be the aggregate losses for 76 insureds.

$$
\mathbf {E} [ S ] = 7 6 (2 0 0) = 1 5, 2 0 0
$$

$$
\operatorname {V a r} (S) = 7 6 \left(0. 2 \left(7 0 0 ^ {2}\right) + 0. 0 1 \left(1 0 0 0 ^ {2}\right)\right) = 8, 2 0 8, 0 0 0
$$

$$
\Pr (S > 1 5, 0 0 0) = \Phi \left(\frac {1 5 , 2 0 0 - 1 5 , 0 0 0}{\sqrt {8 , 2 0 8 , 0 0 0}}\right) = \Phi (0. 0 6 9 8 1) = \boxed {0. 5 2 7 8 3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1155 -->

EXERCISE SOLUTIONS FOR LESSON 59
1133

59.8. Let $X$ be severity. $\mathbf{E}[X] = \frac{u}{2}$ and $\mathbf{E}\left[X^2\right] = \frac{u^2}{3}$. Let $S$ be aggregate losses.

$$
\mathbf {E} [ S ] = 4 \left(\frac {u}{2}\right) = 2 u
$$

$$
\operatorname {V a r} (S) = 4 \left(\frac {u ^ {2}}{3}\right) = \frac {4 u ^ {2}}{3}
$$

Since $\Phi^{-1}(0.27425) = -0.60$, we have

$$
\frac {5 0 , 0 0 0 - 2 u}{2 u / \sqrt {3}} = 0. 6 0
$$

$$
(0. 6 0) (2 u) = 5 0, 0 0 0 \sqrt {3} - 2 \sqrt {3} u
$$

$$
u = \frac {5 0 , 0 0 0 \sqrt {3}}{(0 . 6 0) (2) + 2 \sqrt {3}} = \boxed {1 8, 5 6 8}
$$

59.9. Claims for each life have a binomial distribution with $q = 0.02$. Expected retained claims are

$$
0. 0 2 (2 0 (1 0 0) + 4 0 (1 5 0)) = 1 6 0
$$

Expected reinsured claims are

$$
0. 0 2 (1 0 0 (1 0) + 5 0 (6 0)) = 8 0
$$

Reinsurance premium is therefore $1.2(80) = 96$, and total expected expenses are $160 + 96 = 256$. Variance of retained claims is

$$
(0. 0 2) (0. 9 8) \left(1 0 0 (2 0 ^ {2}) + 1 5 0 (4 0 ^ {2})\right) = 5 4 8 8
$$

Using the normal approximation, we want

$$
1 - \Phi \left(\frac {3 5 0 - 2 5 6}{\sqrt {5 4 8 8}}\right) = 1 - \Phi (1. 2 6 8 8 8) = 1 - 0. 8 9 7 7 6 = \boxed {0. 1 0 2 2 4} \quad (\mathbf {A})
$$

Strictly speaking, we should make a continuity correction. Expenses are always 96 plus a multiple of 20. In order to be more than 350, they would have to be 356, or 20 more than 336. We should therefore calculate the probability that they are more than the midpoint, or 346. Then we get

$$
1 - \Phi \left(\frac {3 4 6 - 2 5 6}{\sqrt {5 4 8 8}}\right) = 1 - \Phi (1. 2 1 4 8 9) = 0. 1 1 2 2
$$

Since this is not one of the five answer choices, they apparently didn't expect you to make a continuity correction.

59.10. We need to use the normal approximation, although the question didn't mention the normal approximation.

$$
\mathbf {E} [ X ] = \frac {1 0 0 0 \Gamma (3) \Gamma (2)}{\Gamma (3) \Gamma (2)} = 1 0 0 0
$$

$$
\mathbf {E} [ X ^ {2} ] = \frac {1 0 0 0 ^ {2} \Gamma (4) \Gamma (1)}{\Gamma (3) \Gamma (2)} = \frac {1 0 0 0 ^ {2} (6)}{2} = 3, 0 0 0, 0 0 0
$$

$$
\mathbf {E} [ S ] = 3 0 0 (1 0 0 0) = 3 0 0, 0 0 0
$$

$$
\sqrt {\operatorname {V a r} (S)} = \sqrt {3 0 0 (3 , 0 0 0 , 0 0 0)} = 3 0, 0 0 0
$$

$$
\Pr (S > 3 6 0, 0 0 0) = 1 - \Phi \left(\frac {3 6 0 , 0 0 0 - 3 0 0 , 0 0 0}{3 0 , 0 0 0}\right) = 1 - \Phi (2) = \boxed {0. 0 2 2 8} \quad (\mathbf {B})
$$

59.11. We multiply $\theta$ by 2 to inflate claim sizes, so $\theta = 2000$. $\mathbf{E}[S]$ doesn't change. $\mathbf{E}[X^2]$ is multiplied by $2^{2}$ so $\operatorname{Var}(S)$ is multiplied by $2^{2} / 2 = 2$. Then

$$
\Pr (X > 3 6 0, 0 0 0) = 1 - \Phi \left(\frac {6 0 , 0 0 0}{3 0 , 0 0 0 \sqrt {2}}\right) = 1 - \Phi (1. 4 1 4 2 1) = \boxed {0. 0 7 8 6 5} \quad (\mathbf {E})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1156 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.12. The overall mean is $8(10,000) = 80,000$. The overall variance is

$$
8(3937^2) + 3^2(10,000)^2 = 1,023,999,752
$$

and the standard deviation is $\sqrt{1,023,999,752} = 32,000$. The probability of exceeding 120,000 is $1 - \Phi\left(\frac{40,000}{32,000}\right) = 1 - \Phi(1.25)$. (C)

59.13. The discrete uniform distribution has a mean of 3 and a variance of

$$
\frac{(1 - 3)^2 + (2 - 3)^2 + (4 - 3)^2 + (5 - 3)^2}{5} = 2
$$

The aggregate mean is $3(30) = 90$ and the aggregate variance is

$$
\operatorname{Var}(S) = 3(30) + 2(30^2) = 1890
$$

Since the number of patients is discrete, we must make a continuity correction and calculate the probability that the normal random variable is greater than 119.5. The probability of 119.5 or more is

$$
1 - \Phi\left(\frac{119.5 - 90}{\sqrt{1890}}\right) = 1 - \Phi(0.68) \quad \text{(A)}
$$

59.14. The mean of the uniform distribution is 50. The mean of aggregate claims is the product of the Poisson mean and the severity mean, or $25(50) = 1250$. The second moment of the uniform distribution is mean squared plus variance $(95 - 5)^2 / 12)$. For aggregate claims $S$, by equation (58.4), the variance is the Poisson mean times the severity second moment, or

$$
\operatorname{Var}(S) = 25\left(50^2 + \frac{90^2}{12}\right) = 25(2500 + 675) = 79,375
$$

The probability of exceeding 2000, using the normal approximation, is

$$
1 - \Phi\left(\frac{2000 - 1250}{\sqrt{79,375}}\right) = 1 - \Phi(2.66) \quad \text{(D)}
$$

59.15. $\mathbf{E}[S] = (110)(1101) = 121,110$

$$
\operatorname{Var}(S) = (110)(70^2) + 750(1101^2) = 909,689,750
$$

$$
\sqrt{909,689,750} = 30,161
$$

$$
\begin{aligned}
\operatorname{Pr}(S < 100,000) &amp;= \Phi\left(\frac{100,000 - 121,110}{30,161}\right) \\
&amp;= \Phi(-0.7) = 0.2420 \quad \text{(A)}
\end{aligned}
$$

59.16. The mean number of eggs in 1 hour is $(100)(5) = 500$ and the variance, by the compound variance formula, is

$$
\operatorname{Var}(S) = 100(5) + 900(5^2) = 23,000
$$

For $n$ hours the mean is $500n$ and the variance is $23,000n$. We'd like 10,000 to be the $5^{\text{th}}$ percentile (so that the number of eggs will be higher $95\%$ of the time), so we solve:

$$
\begin{aligned}
\frac{10,000 - 500n}{\sqrt{23,000n}} &amp;= -1.645 \\
500n - 1.645\sqrt{23,000}\sqrt{n} - 10,000 &amp;= 0 \\
500n - 249.477\sqrt{n} - 10,000 &amp;= 0
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1157 -->

EXERCISE SOLUTIONS FOR LESSON 59
1135

$$
\sqrt{n} = \frac{249.77 \pm \sqrt{20,062,239}}{1000} = 4.729, -4.230
$$

$$
n = 22.359, 17.890
$$

Naturally, the lower number is the $5^{\text{th}}$ percentile and the higher number is the $95^{\text{th}}$ percentile. You can in fact plug 17.890 back into the original equation and you will get 1.645 instead of -1.645. So the answer is 23 hours are needed. (B)

59.17. For one die, the mean toss is 3.5 and the variance is $35/12$. For one round, using the compound variance formula:

$$
\mathbf{E}[S] = 3.5^2 - 12.5 = -0.25
$$

$$
\operatorname{Var}(S) = 3.5\left(\frac{35}{12}\right) + \left(\frac{35}{12}\right)\left(3.5^2\right) = 45.9375
$$

In 1000 rounds, the average gain is $1000(-0.25) = -250$.

The probability of gaining at least 0 after 1000 rounds is (we make a continuity adjustment, but this has very little effect):

$$
\Pr(S > 0) = 1 - \Phi\left(\frac{249.5}{\sqrt{1000(45.9375)}}\right) = 1 - \Phi(1.16409) = 1 - 0.87781 = \boxed{0.12219} \quad \text{(E)}
$$

59.18. Let $S$ be the value of the light bulbs.

$$
\mathbf{E}[S] = (50)(200) = 10,000
$$

$$
\operatorname{Var}(S) = (50)(400) + (100)(200^2) = 4,020,000
$$

$$
\Pr(S < 8000) = \Phi\left(\frac{8000 - 10,000}{\sqrt{4,020,000}}\right) = \Phi(-0.99571) = \boxed{0.15926} \quad \text{(A)}
$$

59.19. Let $S_1$ be the maintenance cost for one machine. The mean cost per machine is $\mathbf{E}[S_1] = 3(80) = 240$. and the variance, by the compound variance formula, is

$$
\operatorname{Var}(S_1) = 3(200^2) + 3(80^2) = 139,200
$$

So the mean cost for $n$ machines is $240n$ and the variance is $139,200n$. If $S$ is aggregate maintenance costs, we want

$$
\Pr(S < 1.2 \mathbf{E}[S]) \geq 0.9
$$

Using the normal approximation,

$$
\Phi\left(\frac{1.2 \mathbf{E}[S] - \mathbf{E}[S]}{\sqrt{\operatorname{Var}(S)}}\right) \geq 0.9
$$

$$
\Phi\left(\frac{0.2(240n)}{\sqrt{139,200n}}\right) \geq 0.9
$$

$$
\frac{48\sqrt{n}}{\sqrt{139,200}} \geq 1.282 \text{ since } \Phi^{-1}(0.9) = 1.282
$$

$$
48\sqrt{n} \geq 1.282\sqrt{139,200}
$$

$$
n > \frac{1.282^2(139,200)}{48^2} = 99.3
$$

100 machines are needed. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1158 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.20. Let $X$ be towing cost per tow, $S$ aggregate towing cost. Then

$$
\mathbf {E} [ X ] = 0. 5 (8 0) + 0. 4 (1 0 0) + 0. 1 (1 6 0) = 9 6
$$

$$
\mathbf {E} [ X ^ {2} ] = 0. 5 (8 0 ^ {2}) + 0. 4 (1 0 0 ^ {2}) + 0. 1 (1 6 0 ^ {2}) = 9 7 6 0
$$

$$
\mathbf {E} [ S ] = 1 0 0 0 (9 6) = 9 6, 0 0 0
$$

$$
\operatorname {V a r} (S) = 1 0 0 0 (9 7 6 0) = 9, 7 6 0, 0 0 0
$$

Since the club pays $90\%$, claims must be more than 100,000 before the club pays 90,000. To be precise, since the severity distribution is discrete, we should add a continuity correction. The interval between towing fees is 20, so we should add half of that, or 10, to 100,000. It hardly makes a difference with numbers of this magnitude.

$$
\Pr (S > 1 0 0, 0 1 0) = 1 - \Phi \left(\frac {1 0 0 , 0 1 0 - 9 6 , 0 0 0}{\sqrt {9 , 7 6 0 , 0 0 0}}\right) = 1 - \Phi (1. 2 8 3 5 7) = 1 - 0. 9 0 0 3 5 = \boxed {0. 0 9 9 6 5} \quad (\mathbf {B})
$$

59.21. The mean of aggregate claims is $(10)(20) + (2)(50) = 300$. The variance, by the compound variance formula, is the sum of the variances of the two products:

$$
\begin{array}{l} \operatorname {V a r} (S) = \sum_ {i = 1} ^ {2} \left(\mathbf {E} [ N _ {i} ] \operatorname {V a r} (X _ {i}) + \operatorname {V a r} (N _ {i}) \mathbf {E} [ X _ {i} ] ^ {2}\right) \\ = (1 0) \left(5 ^ {2}\right) + \left(3 ^ {2}\right) \left(2 0 ^ {2}\right) + (2) \left(1 0 ^ {2}\right) + \left(1 ^ {2}\right) \left(5 0 ^ {2}\right) = 6 5 5 0 \\ \end{array}
$$

The probability that aggregate losses exceed 400 is

$$
1 - \Phi \left(\frac {4 0 0 - 3 0 0}{\sqrt {6 5 5 0}}\right) = 1 - \Phi (1. 2 3 5 6 0) = \boxed {0. 1 0 8 3} \quad (\mathbf {B})
$$

59.22. Frequency is binomial with $m = 10,000$, $q = 0.05$, $\mathbf{E}[N] = 500$, and

$$
\operatorname {V a r} (N) = (1 0, 0 0 0) (0. 0 5) (0. 9 5) = 4 7 5
$$

Severity has the following moments:

$$
\mathbf {E} [ X ] = 1 0 0 e ^ {1. 0 3 9 + 0. 8 3 3 ^ {2} / 2} = 3 9 9. 8 6
$$

$$
\mathbf {E} [ X ^ {2} ] = 1 0 0 ^ {2} e ^ {2 (1. 0 3 9) + 2 (0. 8 3 3 ^ {2})} = 3 2 0, 0 1 3. 7 1
$$

$$
\operatorname {V a r} (X) = 3 2 0, 0 1 3. 7 1 - 3 9 9. 8 6 ^ {2} = 1 6 0, 1 2 5. 3 9
$$

The mean of the aggregate loss distribution is $(500)(399.86) = 199,930$ and the variance is

$$
(5 0 0) (1 6 0, 1 2 5. 3 9) + (4 7 5) (3 9 9. 8 6 ^ {2}) = 1 5 6, 0 0 9, 5 3 4
$$

The standard deviation is $\sqrt{156,009,534} = 12,490.38$. On a per policy basis, we divide the standard deviation by 10,000. The $90^{\text{th}}$ percentile is

$$
1 9. 9 9 3 0 + 1. 2 8 2 (1. 2 4 9 0 3 8) = \boxed {2 1. 5 9} \quad (\mathbf {C})
$$

59.23. To carry out the normal approximation, we need the mean and variance of retained claims. The mean of severity is

$$
\begin{array}{l} \mathbf {E} [ X \wedge 5 0 0 ] = e ^ {4. 2 + 0. 5 (1. 1 ^ {2})} \Phi \left(\frac {\ln 5 0 0 - 4 . 2 - 1 . 1 ^ {2}}{1 . 1}\right) + 5 0 0 \left(1 - \Phi \left(\frac {\ln 5 0 0 - 4 . 2}{1 . 1}\right)\right) \\ = 1 2 2. 1 2 \Phi (0. 7 3 1 4 6) + 5 0 0 (1 - \Phi (1. 8 3 1 4 6)) \\ = 1 2 2. 1 2 (0. 7 6 7 7 5) + 5 0 0 (1 - 0. 9 6 6 4 8) = 1 1 0. 5 2 \\ \end{array}
$$

Thus the mean of retained claims is $20(110.52) = 2210$. By the Poisson compound variance formula, the variance of aggregate claims is 20 times the second moment, or $20(26,189) = 523,780$. The $90^{\text{th}}$ percentile of retained claims is

$$
2 2 1 0 + 1. 2 8 2 \sqrt {5 2 3 , 7 8 0} = \boxed {3 1 3 8} \quad (\mathbf {C})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1159 -->

EXERCISE SOLUTIONS FOR LESSON 59
1137

59.24. To make the calculations easier, we'll scale single-losses by 10,000: make the mean 2 and the standard deviation 0.5. This has no effect on the result which is scale-free (i.e., aggregate claims being 150% times expected costs). Unfortunately, only severity may be scaled (this is like translating it into a different currency); frequency may not be scaled! Using compound variance,

$$
\mathbf {E} [ S ] = 1 0 0 (2) = 2 0 0
$$

$$
\operatorname {V a r} (S) = 1 0 0 (0. 5 ^ {2}) + 2 5 ^ {2} (2 ^ {2}) = 2 5 2 5
$$

$$
\Pr (S > 3 0 0) \approx 1 - \Phi \left(\frac {3 0 0 - 2 0 0}{\sqrt {2 5 2 5}}\right) = 1 - \Phi (1. 9 9 0 0 7) = \boxed {0. 0 2 3 2 9} \quad (\mathbf {A})
$$

59.25. Since this was on Exam M, they tried to make it sound like a Markov chain question, but the Markov chain plays no role in the solution.

The overall mean visits is  $400(0.2)(2) + 300(0.5)(15) + 200(0.3)(9) = 160 + 2250 + 540 = 2950$ .

The variance of a geometric is  $\beta (1 + \beta)$  where  $\beta$  is the mean, so the variances in the number of visits for the 3 states are  $2(3) = 6$ ,  $15(16) = 240$  and  $9(10) = 90$ . Using compound variance, the variances for each state per person are

$$
\text {State 1:} 0. 2 (6) + (0. 2) (0. 8) \left(2 ^ {2}\right) = 1. 8 4
$$

$$
\text {State 2:} 0. 5 (2 4 0) + (0. 5) (0. 5) \left(1 5 ^ {2}\right) = 1 7 6. 2 5
$$

$$
\text {State 3:} 0. 3 (9 0) + (0. 3) (0. 7) \left(9 ^ {2}\right) = 4 4. 0 1
$$

The total variance is  $400(1.84) + 300(176.25) + 200(44.01) = 736 + 52,875 + 8802 = 62,413$ . The probability of greater than 3000 (We'll make a continuity correction, although it makes very little difference.) is

$$
1 - \Phi \left(\frac {3 0 0 0 . 5 - 2 9 5 0}{\sqrt {6 2 , 4 1 3}}\right) = 1 - \Phi (0. 2 0 2 1 4) = \boxed {0. 4 1 9 9 0} \quad (\mathbf {D})
$$

59.26. We'll calculate the mean and variance for 6 days. Let  $S$  be weekly aggregate damage, and  $X$  the amount of damage per accident. Then

$$
\mathbf {E} [ X ] = \left(\frac {1}{2}\right) (2 0 0 0) + \left(\frac {1}{4}\right) (8 0 0 0) = 3 0 0 0
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = \left(\frac {1}{2}\right) \left(2 0 0 0 ^ {2}\right) + \left(\frac {1}{4}\right) \left(8 0 0 0 ^ {2}\right) = 1 8, 0 0 0, 0 0 0
$$

$$
\mathbf {E} [ S ] = 1 8 (3 0 0 0) = 5 4, 0 0 0
$$

$$
\operatorname {V a r} [ S ] = 1 8 (1 8, 0 0 0, 0 0 0) = 3 2 4, 0 0 0, 0 0 0
$$

$$
\Pr (S \leq 6 3, 0 0 0) = \Phi \left(\frac {6 3 , 0 0 0 - 5 4 , 0 0 0}{\sqrt {3 2 4 , 0 0 0 , 0 0 0}}\right) = \Phi (0. 5) = \boxed {0. 6 9 1 5} \quad (\mathbf {D})
$$

Since severity is discrete, a continuity correction should be made. The loss random variable is a multiple of 2000. Thus in order to be more than 63,000, it must be at least 64,000, or 2000 more than the next possible value of 62,000. The midpoint is 63,000. Thus the continuity correction has no effect.

59.27. No calculations are needed. The aggregate mean and standard deviation are both reduced by  $20\%$ , so the normal approximation, which is a linear combination of the mean and standard deviation, is also reduced by  $\boxed{20\%}$ . (C)

59.28. The second moment of a uniform distribution starting at 0 is the upper bound squared over 3. Let  $S_{1}$  be aggregate claims of type I,  $S_{2}$  aggregate claims of type II, and  $S = S_{1} + S_{2}$ . For type I,

$$
\mathbf {E} [ S _ {1} ] = 1 2 \left(\frac {1}{2}\right) = 6
$$

$$
\operatorname {V a r} \left(S _ {1}\right) = 1 2 \left(\frac {1}{3}\right) = 4
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1160 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

For type II,

$$
\mathbf {E} [ S _ {2} ] = 4 \left(\frac {5}{2}\right) = 1 0
$$

$$
\operatorname {V a r} (S _ {2}) = 4 \left(\frac {2 5}{3}\right) = \frac {1 0 0}{3}
$$

Adding together, total mean is 16 and total variance is  $\frac{112}{3}$ . Then the normal approximation gives

$$
\Pr (S > 1 8) = 1 - \Phi \left(\frac {1 8 - 1 6}{\sqrt {1 1 2 / 3}}\right) = 1 - \Phi (0. 3 2 7 3 3) = 1 - 0. 6 2 8 2 9 = \boxed {0. 3 7 1 7 1} \quad (\mathbf {A})
$$

59.29. For disease 1, we have a Poisson process with parameter 0.01. The mean per life is  $0.01(5) = 0.05$  and the variance is  $0.01(5^2 + 50^2) = 25.25$ .

For other diseases, we have a Poisson process with parameter 0.15. The mean per life is  $0.15(10) = 1.5$  and the variance is  $0.15(10^2 + 20^2) = 75$ .

$\Phi^{-1}(0.76) = 0.70630$

For A, the premium is  $(100)(1.5 + 0.05) + 0.70630\sqrt{100(25.25 + 75)} = 225.72$ . For B, the premium is  $(100)(1.5 + 0.15) + 0.70630\sqrt{100(75)} = 226.17$ . The quotient is  $226.72 / 226.17 = \boxed{0.998}$ . (C)

59.30.  $\mathbf{E}[X^2] = 100 + 10 = 110$ , so  $\operatorname{Var}(S) = 2(110) = 220$ . We must make a continuity correction (use 5.5 instead of 5), so

$$
\Pr (S <   5. 5) = \Phi \left(\frac {5 . 5 - 2 0}{\sqrt {2 2 0}}\right) = \Phi (- 0. 9 7 7 5 9) = \boxed {0. 1 6 4 1 4}
$$

59.31. Recall from the first paragraph of Lesson 57 that a gamma mixture of Poisson distributions is a negative binomial distribution with the same parameters:  $r = \alpha$  (which is 4 here) and  $\beta = \theta$  (which is 0.2 here). It follows that

$$
\mathbf {E} [ N ] = 0. 8
$$

$$
\operatorname {V a r} (N) = 0. 9 6
$$

Alternatively, for variance, use the conditional variance formula, equation (4.1) on page 62, and the fact that for a gamma distribution with parameters  $\alpha$ ,  $\theta$ , the mean is  $\alpha \theta$  and the variance is  $\alpha \theta^2$ :

$$
\operatorname {V a r} (N) = \mathbf {E} \left[ \operatorname {V a r} (N \mid \lambda) \right] + \operatorname {V a r} \left(\mathbf {E} [ N \mid \lambda ]\right) = \mathbf {E} [ \lambda ] + \operatorname {V a r} (\lambda) = (4) (0. 2) + (4) (0. 2 ^ {2}) = 0. 9 6
$$

Now for severity.

$$
\mathbf {E} [ X \wedge 2 0, 0 0 0 ] = \frac {3 \cdot 1 0 , 0 0 0}{2} - \frac {1 0 , 0 0 0 ^ {3}}{2 (2 0 , 0 0 0 ^ {2})} = 1 3, 7 5 0
$$

$$
\mathbf {E} [ (X \wedge 2 0, 0 0 0) ^ {2} ] = \frac {3 \cdot 1 0 , 0 0 0 ^ {2}}{1} - \frac {2 \cdot 1 0 , 0 0 0 ^ {3}}{2 0 , 0 0 0} = 2 \cdot 1 0 ^ {8}
$$

$$
\operatorname {V a r} (X) = 2 \cdot 1 0 ^ {8} - 1 3, 7 5 0 ^ {2} = 1 0, 9 3 7, 5 0 0
$$

$$
\mathbf {E} [ S ] = (0. 8) (1 3, 7 5 0) = 1 1, 0 0 0
$$

$$
\operatorname {V a r} (S) = 0. 8 (1 0, 9 3 7, 5 0 0) + 0. 9 6 (1 3, 7 5 0 ^ {2}) = 1 9 0, 2 5 0, 0 0 0
$$

$$
\Pr (X > 3 0, 0 0 0) = 1 - \Phi \left(\frac {3 0 , 0 0 0 - 1 1 , 0 0 0}{\sqrt {1 9 0 , 2 5 0 , 0 0 0}}\right) = 1 - \Phi (1. 3 7 7 5 0) = \boxed {0. 0 8 4 1 8}
$$

59.32. As usual, let  $N$  be number of claims,  $X$  claim amount, and  $S$  aggregate losses. Using the compound variance formula,

$$
\mathbf {E} [ N ] = r \beta = (1 6) (6) = 9 6 \quad \operatorname {V a r} (N) = r \beta (1 + \beta) = (1 6) (6) (7) = 6 7 2
$$

$$
\mathbf {E} [ X ] = 4 \quad \operatorname {V a r} (X) = \frac {8 ^ {2}}{1 2} = 5 \frac {1}{3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1161 -->

EXERCISE SOLUTIONS FOR LESSON 59
1139

$$
\mathbf{E}[S] = (96)(4) = 384
$$

$$
\operatorname{Var}(S) = 96\left(\frac{5\frac{1}{3}}{2}\right) + 672(4^2) = 11,264
$$

$$
\text{Premium} = 384 + 1.645\sqrt{11,264} = \boxed{558.59} \quad (\mathbf{D})
$$

59.33. The formula for TVaR for a normal distribution is equation (53.7):

$$
\mathrm{TVaR}_{0.9}(X) = \mu + \sigma \frac{\phi(z_{0.9})}{1 - 0.9}
$$

In our case, the $90^{\text{th}}$ percentile of a standard normal distribution is $z_{0.9} = 1.282$, and

$$
\phi(1.282) = \frac{e^{-1.282^2/2}}{\sqrt{2\pi}} = \frac{0.4399}{2.5066} = 0.1754
$$

$$
\frac{\phi(1.282)}{1 - 0.9} = 1.754
$$

Let $n = 500$ be the sample size and let $S$ be aggregate losses. Mean aggregate losses are

$$
\mathbf{E}[S] = n\lambda\left(\frac{\theta}{\alpha - 1}\right) = (500)(0.4)\left(\frac{10}{2}\right) = 1000
$$

and letting $X$ be the claim size distribution, the variance of aggregate losses is, using the compound variance formula for a compound Poisson distribution,

$$
\operatorname{Var}(S) = n\lambda \mathbf{E}[X^2] = (500)(0.4)\left(\frac{2\theta^2}{(\alpha - 1)(\alpha - 2)}\right) = (500)(0.4)\left(\frac{2(10^2)}{(2)(1)}\right) = 20,000
$$

Therefore, TVaR at the $90\%$ security level is approximated as

$$
1000 + 1.754\sqrt{20,000} = \boxed{1248}
$$

59.34. Let $N$ be number of losses, $X$ size of losses.

$$
\mathbf{E}[S] = 3(10) = 30
$$

$$
\operatorname{Var}(S) = 3\left(\frac{20^2}{12}\right) + 3.6(10^2) = 460
$$

The $95^{\text{th}}$ percentile as approximated by the normal distribution is $30 + 1.645\sqrt{460} = \boxed{65.28}$ (C)

59.35. For the aggregate distribution $S$:

$$
\mathbf{E}[S] = 50(4,500) = 225,000
$$

$$
\operatorname{Var}(S) = 50(3000^2) + 12^2(4500^2) = 3,366,000,000
$$

We must fit a lognormal to this mean and variance. We have for the lognormal's $\mu$ and $\sigma$

$$
\mu + 0.5\sigma^2 = \ln 225,000 = 12.32386
$$

$$
2\mu + 2\sigma^2 = \ln(3,366,000,000 + 225,000^2) = 24.71208
$$

$$
\sigma^2 = 24.71208 - 2(12.32386) = 0.06436
$$

$$
\sigma = 0.2537
$$

$$
\mu = 12.32386 - 0.5(0.06436) = 12.2917
$$

The probability that $S$ is greater than $1.5(225,000) = 337,500$ is

$$
1 - \Phi\left(\frac{\ln 337,500 - 12.2917}{0.2537}\right) = 1 - \Phi(1.72495) = 1 - 0.95773 = \boxed{0.04227} \quad (\mathbf{B})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1162 -->

59. AGGREGATE LOSS MODELS: APPROXIMATING DISTRIBUTION

59.36. We calculate aggregate mean and variance.

$$
\mathbf {E} [ S ] = 0. 7 e ^ {5 + 0. 5 (1. 2 ^ {2})} = 2 1 3. 4 3 3 4
$$

$$
\operatorname {V a r} (S) = 0. 7 e ^ {1 0 + 2 (1. 2 ^ {2})} = 2 7 4, 6 6 9. 8
$$

$$
\mathbf {E} [ S ^ {2} ] = 2 7 4, 6 6 9. 8 + 2 1 3. 4 3 3 4 ^ {2} = 3 2 0, 2 2 3. 7
$$

We solve for the  $\mu$  and  $\sigma$  parameters of the lognormal having this mean and second moment.

$$
\mu + 0. 5 \sigma^ {2} = \ln 2 1 3. 4 3 3 4
$$

$$
2 \mu + 2 \sigma^ {2} = \ln 3 2 0, 2 2 3. 7
$$

$$
\sigma^ {2} = \ln 3 2 0, 2 2 3. 7 - 2 \ln 2 1 3. 4 3 3 4 = 1. 9 5 0 1
$$

$$
\sigma = 1. 3 9 6 5
$$

$$
\mu = \ln 2 1 3. 4 3 3 4 - 0. 5 (1. 9 5 0 1) = 4. 3 8 8 3
$$

Now apply the lognormal approximation.

$$
\Pr (S > 3 0 0) = 1 - \Phi \left(\frac {\ln 3 0 0 - 4 . 3 8 8 3}{1 . 3 9 6 5}\right) = 1 - \Phi (0. 9 4 1 9 9) = \boxed {0. 1 7 3 1 0}
$$

59.37. The mean of aggregate losses is  $\lambda \theta = 20,000$  and the variance is  $\lambda (2\theta^2) = 80,000,000$  so the second moment is  $80,000,000 + 20,000^2 = 480,000,000$ . Equating the sample moments to the moments of a lognormal,

$$
e ^ {\mu + 0. 5 \sigma^ {2}} = 2 0, 0 0 0 f \quad \mu + 0. 5 \sigma^ {2} = \ln 2 0, 0 0 0 = 9. 9 0 3 4 9
$$

$$
e ^ {2 \mu + 2 \sigma^ {2}} = 4 8 0, 0 0 0, 0 0 0 \quad 2 \mu + 2 \sigma^ {2} = 1 9. 9 8 9 3 0
$$

$$
\sigma^ {2} = 1 9. 9 8 9 3 0 - 2 (9. 9 0 3 4 9) = 0. 1 8 2 3 2
$$

$$
\mu = 9. 9 0 3 4 9 - 0. 5 (0. 1 8 2 3 2) = 9. 8 1 2 3 3
$$

$$
\sigma = \sqrt {0 . 1 8 2 3 2} = 0. 4 2 6 9 9
$$

Therefore

$$
\Pr (S > 1. 0 5 (2 0, 0 0 0)) = 1 - \Phi \left(\frac {\ln 2 1 , 0 0 0 - 9 . 8 1 2 3 3}{0 . 4 2 6 9 9}\right) = 1 - \Phi (0. 3 2 7 7 5) = 1 - 0. 6 2 8 4 5 = \boxed {0. 3 7 1 5 5} \quad (\mathbf {D})
$$

## Quiz Solutions

59-1. Calculate the aggregate mean and variance.

$$
\mathbf {E} [ N ] = 0. 1 5
$$

$$
\operatorname {V a r} (N) = (0. 1 5) (1. 1 5) = 0. 1 7 2 5
$$

$$
\mathbf {E} [ X ] = \frac {1 0 0 0}{2} = 5 0 0
$$

$$
\operatorname {V a r} (X) = \frac {1 0 0 0 ^ {2}}{2 \cdot 1} - 5 0 0 ^ {2} = 2 5 0, 0 0 0
$$

$$
\mathbf {E} [ S ] = 0. 1 5 (5 0 0) = 7 5
$$

$$
\operatorname {V a r} (S) = 0. 1 5 (2 5 0, 0 0 0) + 0. 1 7 2 5 (5 0 0 ^ {2}) = 8 0, 6 2 5
$$

The  $95^{\mathrm{th}}$  percentile of aggregate losses is  $75 + 1.645\sqrt{80,625} = \boxed{542.09}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
