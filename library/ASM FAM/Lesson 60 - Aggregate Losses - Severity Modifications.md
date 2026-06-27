<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 60 Aggregate Losses: Severity Modifications -->



<!-- page 1163 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 60

## Aggregate Losses: Severity Modifications

Reading: Loss Models Fifth Edition 9.7

Individual losses may be subject to deductibles, limits, or coinsurance. These modifications reduce the expected annual payments made on losses, or the expected annual aggregate costs.

In previous lessons, when losses were subject to per-claim deductibles, we needed to distinguish between expected payment per loss and expected payment per payment, since not every loss resulted in a payment. In the previous paragraph, we introduced a third concept: expected annual payments, or expected annual aggregate costs. This concept is neither payment per payment nor payment per loss; it is payment per year.

> ! The word "annual" means "per year". Expected annual payments are the expected value of total payments divided by the number of years. Do not divide by number of losses, nor by number of payments. Do not exclude years in which no payments are made from the denominator.

However, the concept of "expected annual payments" is related to the concepts of "payment per payment" and "payment per loss". You may calculate expected annual aggregate payments (sometimes called "expected annual aggregate costs") in one of two ways:

1. You may calculate expected number of losses times expected payment per loss. In other words, do not modify the frequency distribution for the deductible. Calculate expected number of losses (not payments). But modify the severity distribution. Use the payment-per-loss random variable $Y^L$ for the severity distribution, so that there will be a non-zero probability of 0. Multiply expected payment per loss times expected number of losses.

2. You may calculate expected number of payments times expected payment per payment. In other words, modify the frequency distribution for the deductible. Calculate the expected number of payments (not losses). Modify the severity distribution; use the payment per payment variable $Y^P$. Payments of 0 are excluded. Multiply expected payment per payment times the number of payments.

To repeat, you have two choices:

Expected payment per loss × Expected number of losses per year

OR

Expected payment per payment × Expected number of payments per year

Both of these formulas will result in the same answer. The one thing to avoid is mixing the two formulas. You may not use expected payment per payment times expected number of losses per year!

In the first formula there is no modification to frequency. Therefore, it is usually easier to use the first formula for discrete severity distributions. In the second formula frequency must be modified. However, expected payment per payment is easier to calculate than expected payment per loss if severity is exponential, Pareto, or uniform, making the second formula preferable in those cases.

Modification of frequency is not on the syllabus, so the exam would probably only expect you to work things out the first way. However, you may know from your probability studies how to modify some distributions, such as Poissons. a Poisson distribution can be thinned. For example, if the Poisson distribution of claim counts has mean $\lambda$, and claims are above the deductible 75% of the time, then the count of claims above the deductible have a Poisson distribution with mean 0.75$\lambda$. Most of the SOA sample questions use a Poisson distribution.



<!-- page 1164 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

EXAMPLE 60A index[Exa]Example 60A Annual frequency of losses follows a Poisson distribution with mean 0.4. Sizes of loss have the following discrete distribution:

|  Loss size | Probability  |
| --- | --- |
|  5 | 0.4  |
|  10 | 0.3  |
|  20 | 0.2  |
|  40 | 0.1  |

An insurance coverage has a per-loss ordinary deductible of 8.

Calculate expected annual aggregate payments on this coverage.

SOLUTION: The expected payment per loss after the deductible is $(0.3)(10 - 8) + (0.2)(20 - 8) + (0.1)(40 - 8) = 6.2$. The expected number of losses per year is 0.4. Hence expected annual aggregate payments are $(0.4)(6.2) = 2.48$.

This was the easier way to calculate it, but you could also use the other formula. Expected payment per payment, since only 0.6 of losses get any payment, is $6.2 / 0.6$. Expected number of payments per year is $(0.6)(0.4) = 0.24$. Hence expected annual aggregate payments are $0.24(6.2 / 0.6) = 2.48$.

Everything we said for expected values holds for variances as well. You may either use $N$ (number of losses) in conjunction with $Y^{L}$, or $N^{P}$ (number of payments) in conjunction with $Y^{P}$. Either way, you use the compound variance formula.

# Exercises

60.1. A company insures a fleet of vehicles. Aggregate losses have a compound Poisson distribution. The expected annual number of losses is 10. Loss amounts, regardless of vehicle type, have a two-parameter Pareto distribution with parameters $\alpha = 1$, $\theta = 200$.

Insurance is subject to a per-loss deductible of 100 and a per-loss maximum payment of 500.

Calculate expected annual aggregate payments under this insurance.

60.2. [3-S01:26, FAM-S Sample Question #31] A company insures a fleet of vehicles. Aggregate losses have a compound Poisson distribution. The expected number of losses is 20. Loss amounts, regardless of vehicle type, have exponential distribution with $\theta = 200$.

In order to reduce the cost of the insurance, two modifications are to be made:

i) a certain type of vehicle will not be insured. It is estimated that this will reduce loss frequency by $20\%$.
ii) a deductible of 100 per loss will be imposed.

Calculate the expected aggregate amount paid by the insurer after the modifications.

(A) 1600

(B) 1940

(C) 2520

(D) 3200

(E) 3880

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1165 -->

EXERCISES FOR LESSON 60
1143

Use the following information for questions 60.3 and 60.4:

- Losses follow a Pareto distribution with parameters $\theta = 1000$ and $\alpha = 2$.
- 10 losses are expected each year.
- The number of losses and the individual loss amounts are independent.
- For each loss that occurs, the insurer's payment is equal to the entire amount of the loss if the loss is greater than 100. The insurer makes no payment if the loss is less than or equal to 100.

60.3. [4B-S95:22] (2 points) Determine the insurer's expected annual payments.

(A) Less than 8000
(B) At least 8000, but less than 9000
(C) At least 9000, but less than 9500
(D) At least 9500, but less than 9900
(E) At least 9900

60.4. [4B-S95:23] (2 points) Determine the insurer's expected number of annual payments if all loss amounts increased uniformly by $10\%$.

(A) Less than 7.9
(B) At least 7.9, but less than 8.1
(C) At least 8.1, but less than 8.3
(D) At least 8.3, but less than 8.5
(E) At least 8.5

60.5. [CAS3-S04:39] PQR Re provides reinsurance to Telecom Insurance Company. PQR agrees to pay Telecom for all losses resulting from "events", subject to a $500 per event deductible.

For providing this coverage, PQR receives a premium of $250.

Use a Poisson distribution with mean equal to 0.15 for the frequency of events. Event severity is from the following distribution:

|  Loss | Probability  |
| --- | --- |
|  250 | 0.10  |
|  500 | 0.25  |
|  750 | 0.30  |
|  1,000 | 0.25  |
|  1,250 | 0.05  |
|  1,500 | 0.05  |

- $i = 0\%$

Using the normal approximation to PQR's annual aggregate losses on this contract, what is the probability that PQR will pay out more than it receives?

(A) Less than $12\%$
(B) At least $12\%$, but less than $13\%$
(C) At least $13\%$, but less than $14\%$
(D) At least $14\%$, but less than $15\%$
(E) At least $15\%$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1166 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

Use the following information for questions 60.6 and 60.7:

Auto collision coverage is subject to a 100 deductible. Claims on this coverage occur at a Poisson rate of 0.3 per year. Claim size after the deductible has the following distribution:

|  Claim size | Probability  |
| --- | --- |
|  100 | 0.4  |
|  300 | 0.3  |
|  500 | 0.2  |
|  700 | 0.1  |

Claim frequency and severity are independent.

60.6. The deductible is raised to 200.

Calculate the variance in claim frequency with the revised deductible.

60.7. The deductible is raised to 400.

Calculate the variance in aggregate payments per year with the revised deductible.

60.8. [4B-F98:28] (2 points) You are given the following:

- Losses follow a lognormal distribution with parameters $\mu = 10$ and $\sigma = 1$.
- One loss is expected each year.
- For each loss less than or equal to 50,000, the insurer makes no payment.
- For each loss greater than 50,000, the insurer pays the **entire** amount of the loss up to the policy limit of 100,000.

Determine the insurer's expected annual payments.

(A) Less than 7,500
(B) At least 7,500, but less than 12,500
(C) At least 12,500, but less than 17,500
(D) At least 17,500, but less than 22,500
(E) At least 22,500

Use the following information for questions 60.9 and 60.10:

An insurer has excess-of-loss reinsurance on auto insurance. You are given:

i) Total expected losses in the year 2001 are 10,000,000.
ii) In the year 2001 individual losses have a Pareto distribution with

$$
F(x) = 1 - \left(\frac{2000}{x + 2000}\right)^2, \quad x > 0
$$

iii) Reinsurance will pay the excess of each loss over 3000.
iv) Each year, the reinsurer is paid a ceded premium, $C_{\text{year}}$, equal to 110% of the expected losses covered by the reinsurance.
v) Individual losses increase 5% each year due to inflation.
vi) The frequency distribution does not change.

60.9. [3-F00:41] Calculate $C_{2001}$.

(A) 2,200,000
(B) 3,300,000
(C) 4,400,000
(D) 5,500,000
(E) 6,600,000

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1167 -->

EXERCISES FOR LESSON 60
1145

60.9–10. (Repeated for convenience) Use the following information for questions 60.9 and 60.10:

An insurer has excess-of-loss reinsurance on auto insurance. You are given:

i) Total expected losses in the year 2001 are 10,000,000.
ii) In the year 2001 individual losses have a Pareto distribution with

$$
F(x) = 1 - \left(\frac{2000}{x + 2000}\right)^2, \quad x > 0
$$

iii) Reinsurance will pay the excess of each loss over 3000.
iv) Each year, the reinsurer is paid a ceded premium, $C_{\text{year}}$, equal to 110% of the expected losses covered by the reinsurance.
v) Individual losses increase 5% each year due to inflation.
vi) The frequency distribution does not change.

60.10. [3-F00:42] Calculate $C_{2002}/C_{2001}$.

(A) 1.04
(B) 1.05
(C) 1.06
(D) 1.07
(E) 1.08

60.11. The number of losses per year on an insurance coverage follows a binomial distribution with $m = 9$, $q = 0.1$. The size of each loss is uniformly distributed on $(0, 60]$. The size of loss is independent of the number of losses.

The insurance coverage has a per-loss ordinary deductible of 12.

Calculate the variance of annual aggregate payments on the coverage.

60.12. Losses follow an exponential distribution with mean 1000. Insurance pays losses subject to a deductible of 500 and a maximum covered loss. The expected annual number of losses is 10.

Determine the maximum covered loss needed so that expected aggregate annual payments equal 5000.

60.13. You are given the following:

i) The underlying loss distribution for an individual claim amount is a single-parameter Pareto with $\alpha = 1$ and $\theta = 500$.
ii) An insurance coverage has a deductible of 1,000 and a maximum covered loss of 10,000.
iii) The expected number of losses per year for each policyholder is 3.
iv) Annual claim counts and claim amounts are independent.

Calculate the expected annual claim payments for a single policyholder on this coverage.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1168 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

Use the following information for questions 60.14 and 60.15:

You are given the following:

- Loss sizes for Risk 1 follow a Pareto distribution with parameters $\theta$ and $\alpha, \alpha > 2$.
- Loss sizes for Risk 2 follow a Pareto distribution with parameters $\theta$ and $0.8\alpha, \alpha > 2$.
- The insurer pays all losses in excess of a deductible of $k$.
- 1 loss is expected for each risk each year.

60.14. [4B-F97:22] (2 points) Determine the expected amount of annual losses paid by the insurer for Risk 1.

(A) $\frac{\theta + k}{\alpha - 1}$
(B) $\frac{\theta^{\alpha}}{(\theta + k)^{\alpha}}$
(C) $\frac{\alpha\theta^{\alpha}}{(\theta + k)^{\alpha + 1}}$
(D) $\frac{\theta^{\alpha + 1}}{(\alpha - 1)(\theta + k)^{\alpha}}$
(E) $\frac{\theta^{\alpha}}{(\alpha - 1)(\theta + k)^{\alpha - 1}}$

60.15. [4B-F97:23] (1 point) Determine the limit of the ratio of the expected amount of annual losses paid by the insurer for Risk 2 to the expected amount of annual losses paid by the insurer for Risk 1 as $k$ goes to infinity.

(A) 0
(B) 0.8
(C) 1
(D) 1.25
(E) $\infty$

60.16. [CAS3-S04:19] A company has a machine that occasionally breaks down. An insurer offers a warranty for this machine. The number of breakdowns and their costs are independent.

The number of breakdowns each year is given by the following distribution:

|  # of breakdowns | Probability  |
| --- | --- |
|  0 | 50%  |
|  1 | 20%  |
|  2 | 20%  |
|  3 | 10%  |

The cost of each breakdown is given by the following distribution:

|  Cost | Probability  |
| --- | --- |
|  1,000 | 50%  |
|  2,000 | 10%  |
|  3,000 | 10%  |
|  5,000 | 30%  |

To reduce costs, the insurer imposes a per claim deductible of 1,000.

Compute the standard deviation of the insurer's losses for this year.

(A) 1,359
(B) 2,280
(C) 2,919
(D) 3,092
(E) 3,434

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1169 -->

EXERCISES FOR LESSON 60
1147

60.17. The annual number of losses on an insurance coverage has the following distribution:

|  Number of losses | Probability  |
| --- | --- |
|  0 | 0.45  |
|  1 | 0.25  |
|  2 | 0.20  |
|  3 | 0.10  |

Size of loss follows a two-parameter Pareto distribution with $\alpha = 4$, $\theta = 100$.

The insurance coverage has a deductible of 80.

Calculate the variance of aggregate annual payments on the coverage.

60.18. Annual claim counts follow a geometric distribution with $\beta = 0.2$. Loss sizes follow a uniform distribution on [0, 1000]. Losses are independent of each other and are independent of claim counts.

A per-claim deductible of 200 is imposed.

Calculate the raw second moment of annual aggregate payments.

60.19. [3-F01:6, FAM-S Sample Question #23] A group dental policy has a negative binomial claim count distribution with mean 300 and variance 800.

Ground-up severity is given by the following table:

|  Severity | Probability  |
| --- | --- |
|  40 | 0.25  |
|  80 | 0.25  |
|  120 | 0.25  |
|  200 | 0.25  |

You expect severity to increase $50\%$ with no change in frequency. You decide to impose a per claim deductible of 100.

Calculate the expected total claim payment after these changes.

(A) Less than 18,000
(B) At least 18,000, but less than 20,000
(C) At least 20,000, but less than 22,000
(D) At least 22,000, but less than 24,000
(E) At least 24,000

60.20. [CAS3-S05:6] For a portfolio of 2,500 policies, claim frequency is $10\%$ per year and severity is distributed uniformly between 0 and 1,000. Each policy is independent and has no deductible.

Calculate the reduction in expected annual aggregate payments is a deductible of $\$200$ per claim is imposed on the portfolio of policies.

(A) Less than \$46,000
(B) At least \$46,000, but less than \$47,000
(C) At least \$47,000, but less than \$48,000
(D) At least \$48,000, but less than \$29,000
(E) At least \$29,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1170 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

60.21. [SOA3-F04:17, FAM-S Sample Question #35] The annual number of losses follows a Poisson distribution with a mean of 5. The size of each loss follows a two-parameter Pareto distribution with $\theta = 10$ and $\alpha = 2.5$. Claims counts and sizes are independent.

An insurance for the losses has an ordinary deductible of 5 per loss.

Calculate the expected value of the aggregate annual payments for this insurance.

(A) 8

(B) 13

(C) 18

(D) 23

(E) 28

60.22. [M-F05:38, FAM-S Sample Question #51] For an insurance:

i) The number of losses per year has a Poisson distribution with $\lambda = 10$.

ii) Loss amounts are uniformly distributed on $(0, 10)$.

iii) Loss amounts and the number of losses are mutually independent.

iv) There is an ordinary deductible of 4 per loss.

Calculate the variance of aggregate payments in a year.

(A) 36

(B) 48

(C) 72

(D) 96

(E) 120

60.23. On an auto collision coverage, you are given:

i) The number of claims per year per individual has the following distribution:

$$
f(0) = 0.7
$$

$$
f(1) = 0.2
$$

$$
f(2) = 0.1
$$

ii) Loss sizes are exponentially distributed with mean 1200.

iii) Loss sizes and claim counts are independent.

An ordinary deductible of 500 is applied to each loss.

Calculate the probability that aggregate claim payments for a year will be greater than 100, using the normal approximation.

60.24. On an insurance coverage, loss size has the following distribution:

$$
F(x) = 1 - \left(\frac{2000}{x}\right)^3 \quad x \geq 2000.
$$

The number of claims has a negative binomial distribution with mean 0.3, variance 0.6. Claim counts and loss sizes are independent.

A deductible of 2000 is applied to each claim.

Calculate the variance of aggregate payments.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1171 -->

EXERCISES FOR LESSON 60
1149

60.25. For an insurance coverage, you are given

- Losses in 2023, before application of any deductible or limit, have a distribution with density function

$$
f _ {X} (x) = \left\{ \begin{array}{l l} \frac {1}{3 0 0 0} &amp; 0 <   x \leq 1 0 0 0 \\ \frac {e ^ {- (x - 1 0 0 0) / 2 0 0 0}}{3 0 0 0} &amp; x \geq 1 0 0 0 \end{array} \right.
$$

- Losses in 2024, before application of any deductible or limit, are impacted by 10% uniform inflation.
- Insurance coverage is subject to a deductible of 500.
- Loss frequency is the same in both years.

You may use the following:

$$
\int_ {0} ^ {\infty} e ^ {- x / \beta} d x = \beta
$$

$$
\int_ {0} ^ {\infty} x e ^ {- x / \beta} d x = \beta^ {2}
$$

Determine the percentage increase in aggregate claim payments in 2024 over 2023.

# Solutions

60.1. Expected payment per loss is

$$
\mathbf {E} [ X \wedge 6 0 0 ] - \mathbf {E} [ X \wedge 1 0 0 ] = - 2 0 0 \ln (2 0 0 / 8 0 0) + 2 0 0 \ln (2 0 0 / 3 0 0) = 1 9 6. 1 6 6
$$

Multiplying by 10 losses per year, the answer is 1961.66.

You could also calculate expected payment per payment and modify frequency, but that is a harder way.

60.2. The first change will reduce frequency to 16. The second change will multiply frequency by $S(100) = e^{-100 / 200} = 0.606531$. For an exponential, expected payment per payment with the deductible—mean excess loss—is still $\theta = 200$. So expected aggregate losses are expected payment per payment times number of payments, or $16(0.606531)(200) = 1940.90$. (B)

You can also calculate expected payment per loss and multiply that by the unmodified reduced frequency of 16, but that is harder.

60.3. There are two ways to calculate annual payments:

- Multiply expected number of losses times expected payment per loss.
- Multiply expected number of payments times expected payment per payment.

In this question, there is an easy formula for mean excess loss for a Pareto, equation (50.10), so the second method is preferable.

The mean excess loss at 100 is $(\theta + d) / (\alpha - 1) = 1100 / 1 = 1100$. The expected payment per payment for a franchise deductible of 100 is therefore $1100 + 100 = 1200$. The expected number of payments per year is

$$
1 0 \Pr (X > 1 0 0) = 1 0 (1 - F (1 0 0)) = 1 0 \left(\frac {1 0 0 0}{1 1 0 0}\right) ^ {2}
$$

Therefore, expected annual payments are $10\left(\frac{1000}{1100}\right)^2 (1200) = 9917.36$. (E)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1172 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

60.4. The inflated $\theta$ for the Pareto is $1000(1.1) = 1100$. The expected number of annual payments is

$$
10 \Pr(X > 100) = 10 \left(\frac{1100}{1100 + 100}\right)^2 = \boxed{8.403} \quad \text{(D)}
$$

60.5. Mean loss size and second moment are, after the $500 deductible:

$$
\mathbf{E}[X] = 0.3(250) + 0.25(500) + 0.05(750) + 0.05(1000) = 287.5
$$

$$
\mathbf{E}[X^2] = 0.3(250^2) + 0.25(500^2) + 0.05(750^2) + 0.05(1000^2) = 159,375
$$

Expected aggregate losses are $0.15(287.5) = 43.125$, and the variance of aggregate losses, by formula (58.4), is $0.15(159,375) = 23,906.25$. We need the probability of paying out more than 250. Since the aggregate distribution is discrete, this is the same as the probability of paying out at least 500, and we need to make a continuity correction. We'll calculate the probability of paying out more than 375, the midpoint of (250, 500).

$$
1 - \Phi\left(\frac{375 - 43.125}{\sqrt{23,906.25}}\right) = 1 - \Phi(2.15) = 1 - 0.9842 = \boxed{0.0158} \quad \text{(A)}
$$

The answer is way out of the range of the choices. Even without the continuity correction it would be far out of the range. We'll never know what the CAS was thinking about.

60.6. The probability of paying a claim is 0.6 of what it was before, so the new Poisson rate is $(0.6)(0.3) = \boxed{0.18}$.

60.7. The deductible of 100 was increased to 400, so all claims are 300 less. Thus the revised payment per payment distribution is a $2/3$ probability of paying 200 and a $1/3$ probability of paying 400. The revised Poisson rate is $(0.3)(0.3) = 0.09$. We calculate the variance using the compound Poisson formula. Let $S$ be aggregate payments and $Y^P$ individual payments.

$$
\operatorname{Var}(S) = \lambda^P(\mathbf{E}[X^2])
$$

$$
\mathbf{E}[(Y^P)^2] = \frac{2}{3}(200^2) + \frac{1}{3}(400^2) = 80,000
$$

$$
\operatorname{Var}(S) = 0.09(80,000) = \boxed{7200}
$$

Alternatively, and easier, you could let the compound model be number of losses and payment per loss. Then the Poisson rate is 0.3 and the payment per loss has a 0.7 probability of 0, 0.2 probability of 200, and 0.1 probability of 400. Let $Y^L$ be individual payments.

$$
\mathbf{E}[(Y^L)^2] = 0.2(200^2) + 0.1(400^2) = 24,000
$$

$$
\operatorname{Var}(S) = 0.3(24,000) = \boxed{7200}
$$

60.8. We want the payment per loss for a coverage with a franchise deductible.

$$
\text{Answer} = \mathbf{E}[X \wedge 100,000] - \mathbf{E}[X \wedge 50,000] + 50,000(1 - F(50,000))
$$

The last term is added in to cover the franchise deductible. As the following development shows, it cancels one of the terms in $\mathbf{E}[X \wedge 50,000]$.

$$
\mathbf{E}[X \wedge 100,000] = e^{10.5} \Phi(\ln 100,000 - 11) + 100,000(1 - \Phi(\ln 100,000 - 10))
$$

$$
\mathbf{E}[X \wedge 50,000] = e^{10.5} \Phi(\ln 50,000 - 11) + 50,000(1 - \Phi(\ln 50,000 - 10))
$$

$$
50,000(1 - F(50,000)) = 50,000(1 - \Phi(\ln 50,000 - 10))
$$

$$
\text{Answer} = e^{10.5} \Phi(\ln 100,000 - 11) + 100,000(1 - \Phi(\ln 100,000 - 10))
$$

$$
- e^{10.5} \Phi(\ln 50,000 - 11)
$$

$$
= e^{10.5} \Phi(0.51) + 100,000(1 - \Phi(1.51)) - e^{10.5} \Phi(-0.18)
$$

$$
= 36,316(0.6950) + 100,000(1 - 0.9345) - 36,316(0.4286)
$$

$$
= 25,239 + 6,550 - 15,565 = \boxed{16,224} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1173 -->

EXERCISE SOLUTIONS FOR LESSON 60
1151

60.9. Each individual loss has a Pareto distribution has parameters $\alpha = 2$ and $\theta = 2000$, so the mean individual loss is

$$
\mathbf{E}[X] = \frac{\theta}{\alpha - 1} = 2000
$$

Since expected (aggregate) losses are 10,000,000, this means the expected number of losses is $\frac{10,000,000}{2000} = 5000$. Frequency doesn't change, so the expected number of losses in 2001 and 2002 is also 5000. We need to calculate the expected reinsurance payment per loss, not per payment, since we know the expected number of losses, not the expected number of reinsurance payments. We need $\mathbf{E}\big[(X - 3000)_+\big]$. This can be calculated by using

$$
\mathbf{E}[(X - 3000)_+] = \mathbf{E}[X] - \mathbf{E}[X \wedge 3000]
$$

using the formula in the Loss Models appendix for $\mathbf{E}[X \wedge 3000]$, or using the special formula for the mean excess loss of a Pareto, equation (50.10) on page 949, in conjunction with formula (50.7). Let's do it the latter way, since these two formulas are easy to remember and use.

$$
e(3000) = \frac{\theta + 3000}{\alpha - 1} = 5000
$$

$$
S(3000) = \left(\frac{2000}{2000 + 3000}\right)^2 = 0.16
$$

$$
\mathbf{E}[(X - 3000)_+] = e(3000)S(3000) = 800
$$

Therefore, $C_{2001} = 5000(800)(1.1) = \boxed{4,400,000}$. (C)

60.10. The new Pareto parameters for expected individual loss size are $\alpha = 2$, $\theta = 2100$. Proceeding as in the previous exercise,

$$
e(3000) = 5100
$$

$$
S(3000) = \left(\frac{2100}{5100}\right)^2
$$

$$
\mathbf{E}[(X - 3000)_+] = \frac{2100^2}{5100} = 864.7059
$$

$$
\frac{C_{2002}}{C_{2001}} = \frac{864.7059}{800} = \boxed{1.080882} \quad \text{(E)}
$$

Note that the other factors (5000, 1.1) are the same in both years, and therefore don't affect the ratio.

60.11. Payment per payment is uniform on $(0, 48]$. The number of payments per year follows a binomial distribution with $m = 9$, $q = 0.1\ \mathrm{Pr}(X > 12) = 0.08$. Using the compound variance formula for payments:

$$
\mathbf{E}[N^P] = mq = 9(0.08) = 0.72
$$

$$
\mathrm{Var}(N^P) = mq(1 - q) = 9(0.08)(0.92) = 0.6624
$$

$$
\mathbf{E}[X^P] = \frac{48}{2} = 24
$$

$$
\mathrm{Var}(X^P) = \frac{48^2}{12} = 192
$$

$$
\mathrm{Var}(S) = (0.72)(192) + 0.6624(24^2) = \boxed{519.7824}
$$

60.12. The average payment per loss is

$$
\mathbf{E}[X \wedge u] - \mathbf{E}[X \wedge 500] = 1000\left(\left(1 - e^{-u/1000}\right) - \left(1 - e^{-500/1000}\right)\right)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1174 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

$$
= 1000 \left(e^{-1/2} - e^{-u/1000}\right)
$$

and we set this final expression equal to 500 so that with 10 expected losses it will equal 5000.

$$
1000 \left(e^{-1/2} - e^{-u/1000}\right) = 500
$$

$$
e^{-u/1000} = e^{-1/2} - \frac{1}{2} = 0.10653
$$

$$
u = \boxed{2239.32}
$$

60.13. The formulas in the tables don't work for a single-parameter Pareto with $\alpha = 1$, so we work this out from first principles by integration. We integrate the survival function from 1000 to 10,000.

$$
\int_{1000}^{10,000} \frac{500 \, \mathrm{d}x}{x} = 500 \ln x \Big|_{1000}^{10,000} = 500 (\ln 10,000 - \ln 1000) = 1151.29
$$

With 3 expected losses per year, expected annual claim payments are $3(1151.29) = \boxed{3453.87}$.

60.14. Expected annual losses are expected number of losses per year (1) times expected payment per loss. Thus we want $\mathbf{E}[X] - \mathbf{E}[X \wedge k]$, which from the tables is

$$
\frac{\theta}{\alpha - 1} - \frac{\theta}{\alpha - 1} \left(1 - \left(\frac{\theta}{\theta + k}\right)^{\alpha - 1}\right) = \frac{\theta}{\alpha - 1} \left(\frac{\theta}{\theta + k}\right)^{\alpha - 1}
$$

which is (E).

60.15. Using the previous exercise's solution, the ratio is

$$
\frac{\theta^{0.8\alpha}}{(0.8\alpha - 1)(\theta + k)^{0.8\alpha - 1}} \frac{(\alpha - 1)(\theta + k)^{\alpha - 1}}{\theta^{\alpha}} \sim (\theta + k)^{0.2\alpha} \rightarrow \boxed{\infty} \tag{E}
$$

60.16. To make the numbers more manageable, we'll express cost in thousands. Let $N$ be number of breakdowns, $X$ cost per breakdown, $S$ aggregate losses.

$$
\mathbf{E}[N] = 0.2(1) + 0.2(2) + 0.1(3) = 0.9
$$

$$
\mathbf{E}[N^2] = 0.2(1^2) + 0.2(2^2) + 0.1(3^2) = 1.9
$$

$$
\operatorname{Var}(N) = 1.9 - 0.9^2 = 1.09
$$

The deductible makes each cost 1 (thousand) less.

$$
\mathbf{E}[X] = 0.1(1) + 0.1(2) + 0.3(4) = 1.5
$$

$$
\mathbf{E}[X^2] = 0.1(1^2) + 0.1(2^2) + 0.3(4^2) = 5.3
$$

$$
\operatorname{Var}(X) = 5.3 - 1.5^2 = 3.05
$$

$$
\operatorname{Var}(S) = 0.9(3.05) + 1.09(1.5^2) = 5.1975
$$

$$
\sigma_S = \sqrt{5.1975} = 2.2798
$$

The standard deviation is 1000 times 2.2798, or $\boxed{2,280}$. (B)

60.17. Frequency is not in the $(a,b,i)$ family $(i = 0,1)$, so we can't use our formulas to modify frequency. We will use a compound model with number of losses and payment per loss.

Frequency of losses has mean $0.25 + 2(0.2) + 3(0.1) = 0.95$ and second moment $0.25 + 4(0.2) + 9(0.1) = 1.95$, hence variance $1.95 - 0.95^2 = 1.0475$. The modified distribution for payment per payment is a Pareto with $\alpha = 4$, $\theta = 100 + 80 = 180$, as we learned on page 949. Its mean is $180/3 = 60$ and its variance is $2(180^2)/(3)(2) - 60^2 = 7200$. The payment per loss is a two-component mixture with probability $(100/180)^4$ of a payment and probability

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1175 -->

EXERCISE SOLUTIONS FOR LESSON 60
1153

$1 - (100 / 180)^4$ of 0. Let's calculate the mean and variance of this two-component mixture random variable $Y^{L}$, with $I$ being the component of the mixture.

$$
\begin{array}{l}
\mathbf {E} [ Y ^ {L} ] = 6 0 \left(\frac {1 0 0}{1 8 0}\right) ^ {4} = 5. 7 1 5 5 9 2 \\
\operatorname {V a r} \left(Y ^ {L}\right) = \mathbf {E} \left[ \operatorname {V a r} \left(Y ^ {L} \mid I\right) \right] + \operatorname {V a r} \left(\mathbf {E} \left[ Y ^ {L} \mid I \right]\right) \\
= \left(\frac {1 0 0}{1 8 0}\right) ^ {4} (7 2 0 0) + \left(\frac {1 0 0}{1 8 0}\right) ^ {4} \left(1 - \left(\frac {1 0 0}{1 8 0}\right) ^ {4}\right) (6 0 ^ {2}) \\
= 9 9 6. 1 3 8 6 \\
\end{array}
$$

Using the compound variance formula on our compound model,

$$
\operatorname {V a r} (S) = (0. 9 5) (9 9 6. 1 3 8 6) + (1. 0 4 7 5) (5. 7 1 5 5 9 2 ^ {2}) = \boxed {9 8 0. 5 5}
$$

60.18. We'll calculate the raw second moment as the variance plus the mean squared.

The payment per payment is uniform on $(0,800]$. The probability of a payment is 0.8, so the modified claim count distribution is geometric with $\beta = 0.2(0.8) = 0.16$. Then

$$
\begin{array}{l}
\mathbf {E} [ S ] = 0. 1 6 (4 0 0) = 6 4 \\
\operatorname {V a r} (S) = 0. 1 6 \left(\frac {8 0 0 ^ {2}}{1 2}\right) + (0. 1 6) (1. 1 6) (4 0 0 ^ {2}) = 3 8, 2 2 9 \frac {1}{3} \\
\mathbf {E} [ S ^ {2} ] = 3 8, 2 2 9 \frac {1}{3} + 6 4 ^ {2} = \boxed {4 2, 3 2 5 \frac {1}{3}} \\
\end{array}
$$

60.19. The new expectation for severity, the modified payment per loss, is

$$
0. 2 5 (1. 5 (8 0) - 1 0 0) + 0. 2 5 (1. 5 (1 2 0) - 1 0 0) + 0. 2 5 (1. 5 (2 0 0) - 1 0 0) = 7 5
$$

$$
\text {T h e n} 7 5 (3 0 0) = \boxed {2 2, 5 0 0}. (\mathbf {D})
$$

60.20. A uniform distribution truncated is still uniform; by imposing a 200 deductible, one-fifth of the claims will be removed and payment per paid claim will be uniform on $(0,800]$, with an average of 400. Currently, expected aggregate payments are $(2500)(0.1)(500) = 125,000$. With the deductible, expected aggregate payments will be $(2500)(0.08)(400) = 80,000$. The difference is $45,000$. (A)

60.21. The easier method for solving this is to calculate the expected number of payments, the expected number of claims above the deductible, and multiply by the expected payment per payment, $e(d)$, which is easy to calculate for a Pareto. The expected number of claims above the deductible is $5(1 - F(5))$, and

$$
e (d) = \frac {\theta + d}{\alpha - 1} = \frac {1 5}{1 . 5} = 1 0,
$$

by equation (50.10) on page 949. Putting it together, the answer is

$$
5 \left(\frac {1 0}{1 5}\right) ^ {2. 5} (1 0) = \boxed {1 8. 1 4 4 4} \quad (\mathbf {C})
$$

The alternative is to calculate the expected number of losses and multiply by the expected payment per loss.

60.22. We will use $X$ for loss amount, $X^P$ for payment amount, and $S$ for aggregate payments.

The modified distribution eliminating losses below 4 has Poisson parameter $(0.6)(10) = 6$ since $\operatorname{Pr}(X > 4) = 0.6$. Severity after the deductible is uniform on $[0,6]$, with mean $\mathbf{E}[X^P] = 3$ and $\operatorname{Var}(X^P) = \frac{6^2}{12} = 3$. By the compound variance formula for Poisson distributions, equation 58.4 on page 1092, $\operatorname{Var}(S) = 6(3^2 + 3) = \boxed{72}$. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1176 -->

60. AGGREGATE LOSSES: SEVERITY MODIFICATIONS

60.23. Let $N^P$ be the number of payments.

This exercise is like the last exercise, except that the modified distribution of payment frequency is harder to calculate. There are two ways of making one payment:

1. One loss greater than 500; the probability of this is $\operatorname{Pr}(N^P = 1)\big(1 - F(500)\big) = 0.2e^{-5/12} = 0.13185$.
2. Two losses, one greater than 500 and one less, which can happen in either order; the probability of this is

$$
2 \Pr (N ^ {P} = 2) F (5 0 0) (1 - F (5 0 0)) = 2 (0. 1) e ^ {- 5 / 1 2} (1 - e ^ {- 5 / 1 2}) = 0. 0 4 4 9 3
$$

The probability of one payment is therefore $0.13185 + 0.04493 = 0.17678$.

The probability of two payments is the probability of two losses times $S(500)^2$, or $0.1e^{-10 / 12} = 0.04346$.

$$
\begin{array}{l}
\mathbf {E} [ N ^ {P} ] = 1 (0. 1 7 6 7 8) + 2 (0. 0 4 3 4 6) = 0. 2 6 3 7 0 \\
\mathbf {E} \left[ \left(N ^ {P}\right) ^ {2} \right] = 1 (0. 1 7 6 7 8) + 4 (0. 0 4 3 4 6) = 0. 3 5 0 6 2 \\
\operatorname {V a r} \left(N ^ {P}\right) = 0. 3 5 0 6 2 - 0. 2 6 3 7 0 ^ {2} = 0. 2 8 1 0 8 \\
\end{array}
$$

Since the exponential is memoryless, the distribution of payments given that a payment is made is exponential with mean 1200.

$$
\begin{array}{l}
\mathbf {E} [ S ] = 0. 2 6 3 7 0 (1 2 0 0) = 3 1 6. 4 4 \\
\operatorname {V a r} (S) = 0. 2 6 3 7 0 \left(1 2 0 0 ^ {2}\right) + 0. 2 8 1 0 8 \left(1 2 0 0 ^ {2}\right) = 7 8 4, 4 7 8 \\
\Pr (S > 1 0 0) = \Phi \left(\frac {3 1 6 . 4 4 - 1 0 0}{\sqrt {7 8 4 , 4 7 8}}\right) = \Phi (0. 2 4) = \boxed {0. 5 9 4 8} \\
\end{array}
$$

The alternative is to calculate number of losses and payment per loss. Let $N$ be number of losses. Then $\mathbf{E}[N] = 0.4$, $\mathbf{E}[N^2] = 0.2 + 0.1(2^2) = 0.6$, and $\operatorname{Var}(N) = 0.6 - 0.4^2 = 0.44$. The payment per loss distribution is a two-point mixture of 0 and an exponential with mean 1200, with weight $S(500)$ on the latter. Let $Y^L$ be the payment per loss random variable.

$$
\begin{array}{l}
\mathbf {E} [ Y ^ {L} ] = 1 2 0 0 e ^ {- 5 / 1 2} \\
\operatorname {V a r} \left(Y ^ {L}\right) = e ^ {- 5 / 1 2} \left(1 2 0 0 ^ {2}\right) + e ^ {- 5 / 1 2} \left(1 - e ^ {- 5 / 1 2}\right) \left(1 2 0 0 ^ {2}\right) = 1, 2 7 2, 7 9 2 \\
\end{array}
$$

where $\operatorname{Var}(Y^L)$ was computed using the compound variance formula with a Bernoulli primary with $q = e^{-5/12}$ and an exponential secondary with $\theta = 1200$. Then

$$
\begin{array}{l}
\mathbf {E} [ S ] = 0. 4 (1 2 0 0 e ^ {- 5 / 1 2}) = 3 1 6. 4 4 \\
\operatorname {V a r} (S) = 0. 4 (1, 2 7 2, 7 9 2) + 0. 4 4 (1 2 0 0 e ^ {- 5 / 1 2}) ^ {2} = 7 8 4, 4 7 8 \\
\end{array}
$$

as before.

60.24. Severity has a single parameter Pareto distribution with $\alpha = 3$, $\theta = 2000$. The deductible of 2000 doesn't affect the frequency of claims since all losses are greater than 2000. Therefore, the variance of payment size is unaffected, and the expected value of payment size is reduced by the deductible of 2000. Let $X$ be the loss and $Y^P$ be the payment size.

$$
\begin{array}{l}
\mathbf {E} [ X ] = \frac {(3) (2 0 0 0)}{2} = 3 0 0 0 \\
\mathbf {E} \left[ X ^ {2} \right] = (3) \left(2 0 0 0 ^ {2}\right) = 1 2 \left(1 0 ^ {6}\right) \\
\operatorname {V a r} \left(Y ^ {P}\right) = \operatorname {V a r} (X) = 1 2 \left(1 0 ^ {6}\right) - 3 0 0 0 ^ {2} = 3 \left(1 0 ^ {6}\right) \\
\mathbf {E} \left[ Y ^ {P} \right] = \mathbf {E} [ X ] - 2 0 0 0 = 1 0 0 0 \\
\operatorname {V a r} (S) = 0. 3 \left(3 \left(1 0 ^ {6}\right)\right) + 0. 6 \left(1 0 ^ {6}\right) = \boxed {1, 5 0 0, 0 0 0} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1177 -->

EXERCISE SOLUTIONS FOR LESSON 60
1155

60.25. Let $X$ be the loss random variable in 2023, and $Y$ the loss random variable in 2024. One way to compute the expected values is as follows:

$$
\mathbf {E} [ X ] = \int_ {0} ^ {1 0 0 0} \frac {x \mathrm {d} x}{3 0 0 0} + \int_ {1 0 0 0} ^ {\infty} \frac {x e ^ {- (x - 1 0 0 0) / 2 0 0 0} \mathrm {d} x}{3 0 0 0}
$$

$$
\int_ {0} ^ {1 0 0 0} \frac {x \mathrm {d} x}{3 0 0 0} = \left. \frac {x ^ {2}}{6 0 0 0} \right| _ {0} ^ {1 0 0 0} = \frac {1 0 0 0}{6}
$$

Substituting $y = x - 1000$:

$$
\begin{array}{l} \int_ {1 0 0 0} ^ {\infty} \frac {x e ^ {- (x - 1 0 0 0) / 2 0 0 0} \mathrm {d} x}{3 0 0 0} = \frac {1}{3 0 0 0} \int_ {0} ^ {\infty} (y + 1 0 0 0) e ^ {- y / 2 0 0 0} \mathrm {d} y \\ = \frac {2 0 0 0 ^ {2} + 1 0 0 0 (2 0 0 0)}{3 0 0 0} = 2 0 0 0 \\ \end{array}
$$

So $\mathbf{E}[X] = \frac{1000}{6} + 2000 = 2166\frac{2}{3}$. Now let's compute $\mathbf{E}[X \wedge 500]$.

$$
\begin{array}{l} \mathbf {E} [ X \wedge 5 0 0 ] = \int_ {0} ^ {5 0 0} \frac {x \mathrm {d} x}{3 0 0 0} + 5 0 0 (1 - F (5 0 0)) \\ = \frac {5 0 0 ^ {2}}{6 0 0 0} + 5 0 0 \left(\frac {5}{6}\right) \\ = 4 5 8 \frac {1}{3} \\ \end{array}
$$

So the average payment per loss $\mathbf{E}[X] - \mathbf{E}[X \wedge 500] = 2166\frac{2}{3} - 458\frac{1}{3} = 1708\frac{1}{3}$. The number of losses doesn't change with inflation, so if we calculate the average payment per loss after inflation, we're done. But

$$
\mathbf {E} [ Y ] = \mathbf {E} [ 1. 1 X ] = 1. 1 \mathbf {E} [ X ] = 2 3 8 3. 3 3 3
$$

$$
\mathbf {E} [ Y \wedge 5 0 0 ] = \mathbf {E} [ 1. 1 X \wedge 5 0 0 ] = 1. 1 \mathbf {E} [ X \wedge \frac {5 0 0}{1. 1} ]
$$

$$
\mathbf {E} \left[ X \wedge \frac {5 0 0}{1 . 1} \right] = \int_ {0} ^ {5 0 0 / 1. 1} \frac {x \mathrm {d} x}{3 0 0 0} + \frac {5 0 0}{1 . 1} \left(1 - F \left(\frac {5 0 0}{1 . 1}\right)\right)
$$

$\frac{500}{1.1} < 1000$, so the first definition of $f(x)$ applies.

$$
F \left(\frac {5 0 0}{1. 1}\right) = \int_ {0} ^ {5 0 0 / 1. 1} \frac {\mathrm {d} x}{3 0 0 0} = \frac {5 0 0}{1. 1 (3 0 0 0)} = \frac {1}{6. 6}
$$

$$
\begin{array}{l} \mathbf {E} \left[ X \wedge \frac {5 0 0}{1. 1} \right] = \frac {(5 0 0 / 1 . 1) ^ {2}}{6 0 0 0} + \frac {5 0 0}{1. 1} \left(1 - \frac {1}{6. 6}\right) \\ = 3 4. 4 3 5 3 + \left(\frac {5 0 0}{1 . 1}\right) \left(\frac {5 . 6}{6 . 6}\right) = 4 2 0. 1 1 0 2 \\ \end{array}
$$

$$
\mathbf {E} [ Y \wedge 5 0 0 ] = 1. 1 (4 2 0. 1 1 0 2) = 4 6 2. 1 2 1 2
$$

So the average payment per loss is $2383.333 - 462.1212 = 1921.212$. The percentage increase is $\frac{1921.212}{1708.333} - 1 = \boxed{12.46\%}$.

![img-0.jpeg](_assets/Lesson 60 - Aggregate Losses - Severity Modifications/p1177-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1178 -->

^{}[]
