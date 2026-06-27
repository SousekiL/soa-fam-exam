<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 68 Limited Fluctuation Credibility: Partial Credibility -->



<!-- page 1335 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 68

# Limited Fluctuation Credibility: Partial Credibility

Reading: Loss Models 16.4

When there is inadequate experience for full credibility, we must determine $Z$, the credibility factor. This will be used to determine the credibility premium $P_{C}$:

$$
P_{C} = Z \bar{X} + (1 - Z) M \tag{68.1}
$$

where $M$ is the manual premium, the premium initially assumed if there is no credibility. For calculator purposes, it is easier to use this formula in the form

$$
P_{C} = M + Z (\bar{X} - M) \tag{68.2}
$$

since you don't need any memory, and entering $M$ twice is likely to be easier than entering $Z$, which is usually some sort of fraction, twice. This alternative form is also intuitive; you are modifying $M$ by adding the difference between actual experience and $M$, multiplied by the credibility assigned to the experience.

We saw in the story of Ventnor Manufacturing at the beginning of Lesson 66 that to multiply the variance of the results by $\alpha$, we must multiply the results by $\sqrt{\alpha}$. Therefore, the credibility factor for $n$ expected claims is

$$
Z = \sqrt{\frac{n}{n_{F}}} \tag{68.3}
$$

where $n_{F}$ is the number of expected claims needed for full credibility. This is called the square root rule. The corresponding square root rule would apply to expressing credibility in exposures in terms of $e_{F}$, or credibility in terms of aggregate claims in terms of the amount needed for full credibility.

The partial credibility function is concave down; it grows rapidly for small numbers, then slows down. Figure 68.1 illustrates the curve if we assume 1082.41 claims are needed for full credibility.

Let's see how the Ventnor case fits into this formula. We established on page 1281 that 1125 expected claims were needed for full credibility. We have 160 claims. Therefore $Z = \sqrt{160 / 1125} = 0.3771$, which matches the result we initially computed on page 1277.

? Quiz 68-1

If 250 expected claims result in $50\%$ credibility, how many expected claims are needed for $20\%$ credibility?

EXAMPLE 68A [Version of 4B-S91:23] (1 point) Claim counts for a group follow a Poisson distribution. The standard for full credibility is 19,544 expected claims. We observe 6000 claims and a total loss of 15,600,000 for a group of insureds.

If our prior estimate of the total loss is 16,500,000, determine the limited fluctuation credibility estimate of the total loss for the group of insureds.

(A) Less than 15,780,000
(B) At least 15,780,000, but less than 15,870,000
(C) At least 15,870,000, but less than 15,960,000
(D) At least 15,960,000, but less than 16,050,000
(E) At least 16,050,000

1313



<!-- page 1336 -->

68. LIMITED FLUCTUATION CREDIBILITY: PARTIAL CREDIBILITY

![img-0.jpeg](_assets/Lesson 68 - Limited Fluctuation Credibility - Partial Credibility/p1336-i0-img-0.jpeg)
Figure 68.1: Partial credibility if  $n_F = 1082.41$

SOLUTION: The credibility factor is  $\sqrt{n / n_N}$ , with  $n = 6000$  and  $n_N = 19,544$ , so  $Z = \sqrt{\frac{6,000}{19,544}} = 0.55408$ , and the estimate is:

$$
P _ {C} = 1 6, 5 0 0, 0 0 0 + \sqrt {\frac {6 , 0 0 0}{1 9 , 5 4 4}} (1 5, 6 0 0, 0 0 0 - 1 6, 5 0 0, 0 0 0) = \boxed {1 6, 0 0 1, 3 3 2}. \quad (\mathrm {D})
$$

# Exercises

68.1. You are given the following:

i) Number of claims follows a Poisson distribution.
ii) Limited fluctuation credibility methods are used.
iii) The standard for credibility is set so that the actual aggregate losses are within  $5\%$  of expected losses  $90\%$  of the time.
iv) 605 expected claims are required for  $50\%$  credibility.

Determine the coefficient of variation for the claim size distribution.

(A) Less than 1.50
(B) At least 1.50, but less than 2.00
(C) At least 2.00, but less than 2.50
(D) At least 2.50, but less than 3.00
(E) At least 3.00

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1337 -->

EXERCISES FOR LESSON 68
1315

Use the following information for questions 68.2 and 68.3:

You are given the following:
- The number of claims follows a Poisson distribution.
- Claim sizes follow a Pareto distribution with parameters $\theta = 3000$ and $\alpha = 4$.
- The number of claims and claim sizes are independent.
- 2000 expected claims are needed for full credibility.
- The full credibility standard has been selected so that actual claim costs will be within $5\%$ of expected claim costs $P\%$ of the time.

68.2. [4B-F95:11] (2 points) Using the methods of limited fluctuation credibility, determine the value of $P$.

(A) Less than 82.5
(B) At least 82.5, but less than 87.5
(C) At least 87.5, but less than 92.5
(D) At least 92.5, but less than 97.5
(E) At least 97.5

68.3. [4B-F95:12] (1 point) Using the methods of limited fluctuation credibility, determine the number of expected claims needed for $60\%$ credibility.

(A) Less than 700
(B) At least 700, but less than 900
(C) At least 900, but less than 1100
(D) At least 1100, but less than 1300
(E) At least 1300

68.4. [4B-S92:6] (1 point) You are given the following information for a group of insureds:

Prior estimate of expected total losses 20,000,000
Observed total losses 25,000,000
Observed number of claims 10,000
Required number of claims for full credibility 17,500

Using the methods of limited fluctuation credibility, determine the estimate for the group's expected total losses based upon the latest observation.

(A) Less than 21,000,000
(B) At least 21,000,000, but less than 22,000,000
(C) At least 22,000,000, but less than 23,000,000
(D) At least 23,000,000, but less than 24,000,000
(E) At least 24,000,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1338 -->

68. LIMITED FLUCTUATION CREDIBILITY: PARTIAL CREDIBILITY

Use the following information for questions 68.5 and 68.6:

You are given the following:
i) The number of claims follows a Poisson distribution.
ii) Claim sizes follow a gamma distribution with parameters $\alpha = 1$ and $\theta$ (unknown).
iii) The number of claims and claim sizes are independent.

68.5. [4B-S96:27] (2 points) The full credibility standard has been selected so that actual claim costs will be within $5\%$ of expected claim costs $90\%$ of the time.

Using the methods of limited fluctuation credibility, determine the expected number of claims required for full credibility.

(A) Less than 1000
(B) At least 1000, but less than 2000
(C) At least 2000, but less than 3000
(D) At least 3000
(E) Cannot be determined from the given information

68.6. [4B-S96:28] (1 point) The full credibility standard has been selected so that the actual number of claims will be within $5\%$ of the expected number of claims $90\%$ of the time.

Using the methods of limited fluctuation credibility, determine the credibility to be given to the experience if 500 claims are expected.

(A) Less than 0.20
(B) At least 0.20, but less than 0.40
(C) At least 0.40, but less than 0.60
(D) At least 0.60, but less than 0.80
(E) At least 0.80

68.7. [4B-F93:20] (2 points) You are given the following:

- $P =$ Prior estimate of pure premium for a particular class of business.
- $O =$ Observed pure premium during latest experience period for same class of business.
- $R =$ Revised estimate of pure premium for same class following observations.
- $F =$ Number of claims required for full credibility of pure premium.

Based on the methods of limited fluctuation credibility, determine the number of claims used as the basis for determining $R$.

(A) $F\left(\frac{R - P}{O - P}\right)$

(B) $F\left(\frac{R - P}{O - P}\right)^2$

(C) $\sqrt{F}\left(\frac{R - P}{O - P}\right)$

(D) $\sqrt{F}\left(\frac{R - P}{O - P}\right)^2$

(E) $F^2\left(\frac{R - P}{O - P}\right)$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1339 -->

EXERCISES FOR LESSON 68
1317

Use the following information for questions 68.8 and 68.9:

You are given the following:
- The number of claims follows a Poisson distribution.
- Claim sizes are discrete and follow a Poisson distribution with mean 4.
- The number of claims and claim sizes are independent.

68.8. [4B-F96:28] (2 points) The full credibility standard has been selected so that actual claim costs will be within 10% of expected claim costs 95% of the time.

Using the methods of limited fluctuation credibility, determine the expected number of claims required for full credibility.

(A) Less than 400
(B) At least 400, but less than 600
(C) At least 600, but less than 800
(D) At least 800, but less than 1,000
(E) At least 1,000

68.9. [4B-F96:29] (1 point) The full credibility standard has been selected so that the actual number of claims will be within 10% of the expected number of claims 95% of the time.

Using the methods of limited fluctuation credibility, determine the number of expected claims needed for 40% credibility.

(A) Less than 100
(B) At least 100, but less than 200
(C) At least 200, but less than 300
(D) At least 300, but less than 400
(E) At least 400

68.10. [4-F03:35] You are given:

i) X_{partial} = pure premium calculated from partially credible data.
ii) μ = E[X_{partial}]
iii) Fluctuations are limited to ±kμ of the mean with probability P.
iv) Z = credibility factor

Which of the following is equal to P?

(A) Pr(μ - kμ ≤ X_{partial} ≤ μ + kμ)
(B) Pr(Zμ - kμ ≤ ZX_{partial} ≤ Zμ + k)
(C) Pr(Zμ - μ ≤ ZX_{partial} ≤ Zμ + μ)
(D) Pr(1 - k ≤ ZX_{partial} + (1 - Z)μ ≤ 1 + k)
(E) Pr(μ - kμ ≤ ZX_{partial} + (1 - Z)μ ≤ μ + kμ)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1340 -->

68. LIMITED FLUCTUATION CREDIBILITY: PARTIAL CREDIBILITY

68.11. [4B-F92:15] (2 points) You are given the following:

- $X$ is the random variable for claim size.
- $N$ is the random variable for number of claims and has a Poisson distribution.
- $X$ and $N$ are independent.
- $\lambda_0$ is the standard for full credibility based only on number of claims.
- $n_F$ is the standard for full credibility based on total cost of claims.
- $n$ is the observed number of claims.
- $C$ is the random variable for total cost of claims.
- $Z$ is the amount of credibility to be assigned to total cost of claims.

According to the methods of limited fluctuation credibility, which of the following are true?

1. $\operatorname{Var}(C) = \left(\mathbf{E}[N] \cdot \operatorname{Var}(X)\right) + \left(\mathbf{E}[X] \cdot \operatorname{Var}(N)\right)$
2. $n_{F} = \lambda_{0}\left(\frac{\mathbf{E}[X]^{2} + \mathrm{Var}(X)}{\mathbf{E}[X]^{2}}\right)$
3. $Z = \sqrt{n / n_{F}}$

(A) 1 only
(B) 2 only
(C) 1,2 only
(D) 2,3 only
(E) 1,2,3

Use the following information for questions 68.12 and 68.13:

You are given the following:

- The number of claims follow a Poisson distribution.
- The coefficient of variation of the claim size distribution is 2.
- The number of claims and claim sizes are independent.
- 1,000 expected claims are needed for full credibility.
- The full credibility standard has been selected so that the actual number of claims will be with $k\%$ of the expected number of claims $P\%$ of the time.

68.12. [4B-S99:18] (1 point) Using the methods of limited fluctuation credibility, determine the number of expected claims needed for $50\%$ credibility.

(A) Less than 200
(B) At least 200, but less than 400
(C) At least 400, but less than 600
(D) At least 600, but less than 800
(E) At least 800

68.13. [4B-S99:19] (1 point) Using the methods of limited fluctuation credibility, determine the number of expected claims that would be needed for full credibility if the full credibility standard were selected so that actual aggregate claim costs will be within $k\%$ of expected aggregate claim costs $P\%$ of the time.

(A) 1,000
(B) 1,250
(C) 2,000
(D) 2,500
(E) 5,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1341 -->

EXERCISES FOR LESSON 68
1319

68.14. The manual pure premium for an insurance coverage is 1,200. Average experience on a rate class is 1,000. Using the methods of limited fluctuation credibility, a revised manual pure premium rate of 1,124 is used. The full credibility standard requires the actual number of claims to be within 5% of the expected number of claims 95% of the time. Claim counts on the coverage follow a Poisson distribution.

Determine the number of claims observed for the rate class.

68.15. A full credibility standard is established, using the methods of limited fluctuation credibility, so that actual aggregate claim costs are within 10% of expected aggregate claim costs 100p% of the time. Claim frequency has a negative binomial distribution with β = 0.4. Claim sizes have a coefficient of variation of 1.5. Partial credibility of 88% is given to 1,000 claims.

Determine p.

68.16. [4-S00:26] You are given:

i) Claim counts follow a Poisson distribution.
ii) Claim sizes follow a lognormal distribution with coefficient of variation 3.
iii) Claim sizes and claim counts are independent.
iv) The number of claims in the first year was 1000.
v) The aggregate loss in the first year was 6.75 million.
vi) The manual premium for the first year was 5.00 million.
vii) The exposure in the second year is identical to the exposure in the first year.
viii) The full credibility standard is to be within 5% of the expected aggregate loss 95% of the time.

Determine the limited fluctuation credibility net premium (in millions) for the second year.

(A) Less than 5.5
(B) At least 5.5, but less than 5.7
(C) At least 5.7, but less than 5.9
(D) At least 5.9, but less than 6.1
(E) At least 6.1

68.17. [4-F01:15, FAM-S Sample Question #12] You are given the following information about a general liability book of business comprised of 2500 insureds:

i) X_i = ∑_{j=1}^{N_i} Y_{ij} is a random variable representing the annual loss of the i^{th} insured.
ii) N_1, N_2, ..., N_{2500} are independent and identically distributed random variables following a negative binomial distribution with parameters r = 2 and β = 0.2.
iii) Y_{i1}, Y_{i2}, ..., Y_{iN_i} are independent and identically distributed random variables following a Pareto distribution with α = 3.0 and θ = 1000.
iv) The full credibility standard is to be within 5% of the expected aggregate losses 90% of the time.

Using limited fluctuation credibility theory, determine the partial credibility of the annual loss experience for this book of business.

(A) 0.34
(B) 0.42
(C) 0.47
(D) 0.50
(E) 0.53

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1342 -->

68. LIMITED FLUCTUATION CREDIBILITY: PARTIAL CREDIBILITY

68.18. [MAS-II-S19:6] An insurance company is currently using a limited-fluctuation credibility approach for a line of business with the following assumptions:

i) The claim frequency follows a Poisson distribution.
ii) The mean of the claim frequency is large enough to justify the normal approximation to the Poisson.
iii) The square root rule is used to determine partial credibility.
iv) The standard for full credibility is the number of claims at which there is a 99% probability that the observed aggregate loss is within 5% of the mean.

You are given the following information about a block of 10,000 policies:

i) The mean claim frequency is 0.12.
ii) The mean claim severity is 100.
iii) The variance of claim severity 14,400.

Calculate the credibility for this block of policies using the partial credibility method for aggregate loss.

(A) Less than 0.45
(B) At least 0.45, but less than 0.55
(C) At least 0.55, but less than 0.65
(D) At least 0.65, but less than 0.75
(E) At least 0.75

68.19. [MAS-II-F18:6] You are given the following information:

i) A block of insurance policies had 1,384 claims this period.
ii) The claims had a mean loss of 55 and a variance of loss of 6,010.
iii) The mean frequency of these claims is 0.085 per policy.
iv) Frequency follows a Poisson distribution.
v) The block has 21,000 policies.
vi) Full credibility is based on a coverage probability of 98% for a range of within 5% deviation from the true mean.

You calculate the partial-credibility factor for severity, $Z_{X}$, and the partial-credibility factor for pure premium, $Z_{P}$, using the limited-fluctuation credibility method.

Calculate the absolute difference between $Z_{X}$ and $Z_{P}$.

(A) Less than 0.05
(B) At least 0.05, but less than 0.15
(C) At least 0.15, but less than 0.25
(D) At least 0.25, but less than 0.35
(E) At least 0.35

68.20. For an insurance portfolio, you are given the following:

i) The number of claims for each insured follows a Poisson distribution.
ii) The mean claim count for each insured varies. The distribution of mean claim counts is a gamma distribution with $\alpha = 0.5$ and $\theta = 4$.
iii) The size of claims for each insured follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 6000$.
iv) The credibility standard is that aggregate claims must be within 10% of expected $p$ of the time.
v) 1812 claims were observed, resulting in 80% credibility.

Determine $p$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1343 -->

EXERCISES FOR LESSON 68
1321

68.21. For a group dental coverage, aggregate losses per insured have a mean of 400 and a variance of 200,000. The number of claims per insured follows a negative binomial distribution with $r = 2$, $\beta = 1$.

You are to use limited fluctuation credibility methods to evaluate the credibility of experience of this group. The credibility standard is that aggregate losses should be within $5\%$ of expected with probability $99\%$.

Determine the number of expected claims needed for $25\%$ credibility.

(A) 207
(B) 415
(C) 539
(D) 829
(E) 1659

# Solutions

68.1. $n_{F} = \lambda_{0}(1 + \mathrm{CV}_{X}^{2}) = 1082.41(1 + \mathrm{CV}_{X}^{2})$, and $Z = 0.5 = \sqrt{\frac{605}{n_{F}}}$, so

$$
0.5 = \sqrt{\frac{605}{1082.41(1 + \mathrm{CV}_{X}^{2})}}
$$

$$
\begin{array}{l}
0.25(1082.41(1 + \mathrm{CV}_{X}^{2})) = 605 \\
\mathrm{CV}_{X}^{2} = 1.23575 \\
\mathrm{CV}_{X} = \boxed{1.1116} \quad \text{(A)}
\end{array}
$$

68.2. The full credibility standard is $\lambda_0(1 + \mathrm{CV}_X^2)$. By Table 66.2,

$$
\begin{array}{l}
1 + \mathrm{CV}_{X}^{2} = \frac{2(4 - 1)}{4 - 2} = 3 \\
2000 = \left(\frac{y_{0.01P}}{0.05}\right)^{2} \quad \text{(3)} \\
y_{0.01P}^{2} = \frac{(2000)(0.05^{2})}{3} = 1.667 \\
y_{0.01P} = 1.29 \\
P = 100(2(0.9015) - 1) = \boxed{80.3} \quad \text{(A)}
\end{array}
$$

68.3. $2000(0.6)^{2} = \boxed{720}$. (B)

68.4. $Z = \sqrt{10,000 / 17,500}$, and $P_{C} = 20,000,000 + Z(25,000,000 - 20,000,000) = \boxed{23,779,645}$. (D)

68.5. "Actual claim costs" is the same as aggregate losses. Therefore, the appropriate formula for full credibility is the one on the "Number of claims" row, last column, of Table 66.1.

$$
\begin{array}{l}
\mathrm{CV}_{X}^{2} = \frac{\alpha \theta^{2}}{\alpha^{2} \theta^{2}} = 1 \\
n_{F} = \lambda_{0}(1 + \mathrm{CV}_{X}^{2}) = 1082.41(1 + 1) = \boxed{2164.82} \quad \text{(C)}
\end{array}
$$

68.6. Since we want credibility for number of claims, the appropriate formula for full credibility is the one on the "Number of claims" row, "Number of claims" column of Table 66.1. We have

$$
\begin{array}{l}
n_{F} = \lambda_{0} = 1082.41 \\
Z = \sqrt{\frac{n}{n_{F}}} = \sqrt{\frac{500}{1082.41}} = \boxed{0.6797} \quad \text{(D)}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1344 -->

68. LIMITED FLUCTUATION CREDIBILITY: PARTIAL CREDIBILITY

68.7. Let $n$ be the number of claims.

$$
R = P + Z (O - P) = P + \sqrt {\frac {n}{F}} (O - P)
$$

$$
\frac {R - P}{O - P} = \sqrt {\frac {n}{F}}
$$

$$
n = \boxed {F \left(\frac {R - P}{O - P}\right) ^ {2}} \quad (\mathbf {B})
$$

68.8. Since we want credibility for actual claim costs, the appropriate formula for full credibility is the one on the "Number of claims" row, last column of Table 66.1. We have

$$
\mathrm {C V} _ {X} ^ {2} = \frac {4}{4 ^ {2}} = 0. 2 5
$$

$$
n _ {F} = \lambda_ {0} (1 + \mathrm {C V} _ {X} ^ {2}) = \left(\frac {1 . 9 6}{0 . 1}\right) ^ {2} (1 + 0. 2 5) = \boxed {4 8 0. 2} \quad (\mathbf {B})
$$

68.9. Since we want credibility for number of claims the appropriate formula for full credibility is the one on the "Number of claims" row, "Number of claims" column of Table 66.1. We have

$$
n _ {F} = \lambda_ {0} = \left(\frac {1 . 9 6}{0 . 1}\right) ^ {2} = 3 8 4. 1 6
$$

$$
3 8 4. 1 6 \left(0. 4 ^ {2}\right) = \boxed {6 1. 4 7} \quad (\mathbf {A})
$$

68.10. The idea of partial credibility is that we only take $Z$ times the observed mean $(X_{\text{partial}})$, and take $(1 - Z)$ times the prior mean $(\mu)$, which has no variance. Thus $ZX_{\text{partial}} + (1 - Z)\mu$ is to be limited to being within $k\mu$ of the true mean $\mu$. That's exactly what (E) says.

68.11. 1 should have $\operatorname{E}[X]^2$ instead of $\operatorname{E}[X]$. 2 and 3, however, are correct. (D)

68.12. The credibility factor is $Z = \sqrt{n / n_{F}}$. We want $0.5 = \sqrt{n / 1000}$, so $n = 1000(0.5^2) = \boxed{250}$. (B)

68.13. The full credibility standard for claim counts in terms of expected claims is $\lambda_0$ (refer to Table 66.1, page 1280), and we are given that this is 1000. The full credibility standard for aggregate claims in terms of expected claims is $\lambda_0(1 + \mathrm{CV}^2)$, and we're given that $\mathrm{CV} = 2$, so the standard is $1000(1 + 2^2) = \boxed{5000}$. (E)

68.14. $Z = \frac{1200 - 1124}{1200 - 1000} = 0.38 = \sqrt{n / n_{F}}$, and $n_{F} = (1.96 / 0.05)^{2} = 1536.64$, so $n = 1536.64(0.38^{2}) = \boxed{222}$.

68.15. We use equation (67.4) and back out $y_{p}$.

$$
n _ {F} = \left(\frac {y _ {p}}{0 . 1}\right) ^ {2} (1. 4 + 1. 5 ^ {2}) = 3 6 5 y _ {p} ^ {2}
$$

$$
1 0 0 0 = n _ {F} (0. 8 8 ^ {2})
$$

$$
n _ {F} = 1 2 9 1. 3 2
$$

$$
y _ {p} ^ {2} = \frac {1 2 9 1 . 3 2}{3 6 5} = 3. 5 3
$$

$$
y _ {p} = 1. 8 8
$$

$$
p = 2 (0. 9 6 9 9) - 1 = \boxed {0. 9 3 9 8}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1345 -->

EXERCISE SOLUTIONS FOR LESSON 68
1323

68.16. Expected claims needed for full credibility are:

$$
n _ {F} = \left(\frac {1.96}{0.05}\right) ^ {2} (1 + 3 ^ {2}) = 15,366.4
$$

Credibility is therefore $Z = \sqrt{1000 / 15,366.4} = 0.2551$. The credibility premium is (in millions)

$$
P _ {C} = 5 + 0.2551 (6.75 - 5) = \boxed{5.4464} \quad (\mathbf{A})
$$

68.17. The number of *expected claims* needed for full credibility is

$$
n _ {F} = 1082.41 \left(\frac {\sigma_ {N} ^ {2}}{\mu_ {N}} + \frac {\sigma_ {X} ^ {2}}{\mu_ {X} ^ {2}}\right)
$$

and

$$
\frac {\sigma_ {N} ^ {2}}{\mu_ {N}} = \frac {r \beta (1 + \beta)}{r \beta} = 1 + \beta = 1.2
$$

$$
\mu_ {X} = 500
$$

$$
\sigma_ {X} ^ {2} = 1000 ^ {2} - 500 ^ {2} = 750,000
$$

$$
n _ {F} = 1082.41 (1.2 + 3) = 4546.122
$$

Expected claims from 2500 insureds is $2500r\beta = 1000$, so credibility is $Z = \sqrt{1000 / 4546.122} = \boxed{0.4690}$. (C)

68.18. The second statement is strange; presumably “mean of the claim frequency” is the same as “mean claim frequency”, but mean claim frequency is 0.12, which is not very large; nor is it clear why the size of the claim frequency should justify a normal approximation. What they meant is probably that the number of policies is large enough so that the normal approximation to the aggregate distribution may be used.

Note that you are given exposures (10,000), not expected claims, and the full credibility standard should be expressed in terms of exposures.

$$
\lambda_ {0} = \left(\frac {2.576}{0.05}\right) ^ {2} = 2654
$$

$$
\mathrm{CV} _ {X} ^ {2} = \frac {14,000}{100 ^ {2}} = 1.44
$$

$$
n _ {F} = 2654 (1 + 1.44) = 6475.76
$$

$$
e _ {F} = \frac {6475.76}{0.12} = 53,965
$$

$$
Z = \sqrt {\frac {10,000}{53,965}} = \boxed{0.4305} \quad (\mathbf{A})
$$

68.19.

$$
n _ {F} = \left(\frac {\Phi^ {- 1} (0.99)}{0.05}\right) ^ {2} = \left(\frac {2.326}{0.05}\right) ^ {2} = 2164.11
$$

For severity, the credibility standard is expressed in terms of number of exposures, which is number of claims. We had 1384 claims.

$$
e _ {X} = 2164.11 \left(\frac {6,010}{55 ^ {2}}\right) = 4,300
$$

$$
Z _ {X} = \sqrt {\frac {1,384}{4,300}} = 0.567354
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1346 -->

68. LIMITED FLUCTUATION CREDIBILITY: PARTIAL CREDIBILITY

For pure premium, the credibility standard is expressed in terms of number of exposures, which is number of policies. We have 21,000 policies. We divide the usual formula for the credibility standard in terms of number of expected claims by 0.085 to express it in terms of number of policies

$$
c_p = \frac{2164.11}{0.085} \left(1 + \frac{6,010}{55^2}\right) = 76,044
$$

$$
Z_p = \sqrt{\frac{21,000}{76,044}} = 0.525506
$$

The absolute difference between credibility factors is 0.0418. (A)

68.20. Claim size does not vary by insured, so the group's claim size distribution is Pareto. However, claim frequency does vary. Let $\Lambda$ be the parameter of the Poisson. We first need to calculate the variance of claim count. We can either use the fact that claim count is a negative binomial with parameters $r = 0.5$ and $\beta = 4$, so $\operatorname{Var}(N) = (0.5)(4)(5) = 10$ (as discussed in Lesson 57) or use the conditional variance formula (4.1) as follows:

$$
\mu_N = 2
$$

$$
\sigma_N^2 = \mathbf{E}[\Lambda] + \operatorname{Var}(\Lambda) = 0.5(4) + 0.5(4^2) = 10
$$

Now we use the credibility formula for full credibility of aggregate claims with a claim count base, (67.4).

$$
\mu_X = \frac{6000}{2} = 3000
$$

$$
\sigma_X^2 = 6000^2 - 3000^2
$$

$$
\mathrm{CV}_X^2 = \frac{6000^2 - 3000^2}{3000^2} = 3
$$

$$
n_F = \frac{1812}{0.8^2} = 2831.25 = \left(\frac{y_p}{0.1}\right)^2 \left(\frac{10}{2} + 3\right)
$$

$$
y_p^2 = \frac{2831.25(0.1^2)}{8} = 3.539
$$

$$
y_p = 1.88 = \Phi^{-1}(0.9699)
$$

$$
p = 2(0.9699) - 1 = \boxed{0.9398}
$$

68.21. We use the formula (66.1) on page 1278, to determine the exposures needed for credibility of aggregate losses, since the severity mean and variance are not given.

$$
c_F = n_0 \left(\frac{\sigma}{\mu}\right)^2 = \left(\frac{2.576}{0.05}\right)^2 \left(\frac{200,000}{400^2}\right) = 2654.31(1.25) = 3317.8875
$$

The number of expected claims needed for full credibility is $3317.8875\beta r = 3317.8875(2)(1) = 6635.775$. For $25\%$ credibility, we need $(0.25^2)(6635.775) = \boxed{414.74}$ claims. (B)

## Quiz Solutions

68-1. We want $\sqrt{n / n_F} = 0.2$ and are given that $\sqrt{250 / n_F} = 0.5$, so $n_F = 250 / 0.5^2$ and $n = 250(0.2 / 0.5)^2 = \boxed{40}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1347 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION:

Which god is considered the “destroyer” and is part of the Hindu Trinity

Answer: Shiva

![img-1.jpeg](_assets/Lesson 68 - Limited Fluctuation Credibility - Partial Credibility/p1347-i0-img-1.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 1348 -->

^{}[]



<!-- page 1349 -->

# Part XIV

## Practice Exams



<!-- page 1350 -->

1328

Here are 12 practice exams to help you test your knowledge, and to pinpoint areas you are weak in so you will know what to review.

In each practice exam, the number of questions on each of the ten major topics of Exam FAM are in line with the syllabus. The questions are randomly arranged, both in terms of topic and in terms of difficulty. On real exams (or at least the ones they've released), there are some easy questions at the beginning and an easy question at the end, but these exams don't follow that rule.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
