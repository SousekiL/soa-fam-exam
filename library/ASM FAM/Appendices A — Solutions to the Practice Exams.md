<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: Appendices A — Solutions to the Practice Exams -->



<!-- page 1465 -->

# Appendices



<!-- page 1466 -->

^{}[]



<!-- page 1467 -->

Appendix A. Solutions to the Practice Exams

Answer Key for Practice Exam 1

|  1 | D  |
| --- | --- |
|  2 | C  |
|  3 | E  |
|  4 | A  |
|  5 | A  |
|  6 | B  |
|  7 | D  |
|  8 | D  |
|  9 | E  |
|  10 | D  |
|  11 | D  |
|  12 | A  |
|  13 | C  |
|  14 | B  |
|  15 | C  |
|  16 | D  |
|  17 | B  |
|  18 | E  |
|  19 | C  |
|  20 | C  |
|  21 | C  |
|  22 | A  |
|  23 | E  |
|  24 | E  |
|  25 | A  |
|  26 | A  |
|  27 | B  |
|  28 | E  |
|  29 | C  |
|  30 | E  |

Practice Exam 1

1. [Lesson 63] The likelihood function, ignoring the multiplicative constant $1 / \prod x_{i}^{2}$, is

$$
L (\theta) = \theta^ {5} e ^ {- \theta \sum 1 / x _ {i}}
$$

and logging and differentiating,

$$
l (\theta) = 5 \ln \theta - \theta \sum \frac {1}{x _ {i}}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {5}{\theta} - \sum \frac {1}{x _ {i}} = 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1468 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 2-4

$$
\hat{\theta} = \frac{5}{\sum 1/x_i} = 7.5604
$$

The mode is $\hat{\theta}/2 = \boxed{3.7802}$. (D)

2. [Lesson 25] The revised premium for the entire policy is 25.41 times the ratio of the revised premium per unit at 4% to the original premium per unit at 5%.

We calculate the original net premium per unit, $P_{60:21}^{\mathrm{I}}$.

$$
\tilde{a}_{60:21} = 1 + \frac{0.98}{1.05} = 1.93333
$$

$$
A_{60:21}^{\mathrm{I}} = \frac{0.02}{1.05} + \frac{(0.98)(0.04)}{1.05^2} = 0.054603
$$

$$
P_{60:21}^{\mathrm{I}} = \frac{A_{60:21}^{\mathrm{I}}}{\tilde{a}_{60:21}} = \frac{0.054603}{1.93333} = 0.028243
$$

Now we recalculate at 4%. Call the revised premium $P_{60:21}^{\mathrm{A}}$.

$$
\tilde{a}_{60:21} = 1 + \frac{0.98}{1.04} = 1.94231
$$

$$
A_{60:21}^{\mathrm{I}} = \frac{0.02}{1.04} + \frac{(0.98)(0.04)}{1.04^2} = 0.055473
$$

$$
P_{60:21}^{\mathrm{A}} = \frac{0.055473}{1.94231} = 0.028561
$$

So the revised premium for benefit $b$ is $25.41(0.028561/0.028243) = \boxed{25.696}$. (C)

3. [Lesson 62] The loss count distribution through $p_2$ is

$$
p_0 = 0.8^3 = 0.512
$$

$$
p_1 = 3(0.8^2)(0.2) = 0.384
$$

$$
p_2 = 3(0.8)(0.2^2) = 0.096
$$

Aggregate probabilities are

$$
g_0 = 0.512
$$

$$
g_1 = (0.384)(0.6) = 0.2304
$$

$$
g_2 = (0.384)(0.2) + (0.096)(0.6^2) = 0.11136
$$

The expected value of each loss $X$ is

$$
\mathbf{E}[X] = 0.6 + 0.2(2) + 0.1(3 + 4) = 1.7
$$

The expected value of annual aggregate losses $S$ is $\mathbf{E}[S] = 1.7mq = 1.7(3)(0.2) = 1.02$.

The limited expected value of annual aggregate losses at 3 is

$$
\mathbf{E}[S \wedge 3] = 0.2304 + 0.11136(2) + (1 - 0.512 - 0.2304 - 0.11136)(3) = 0.89184
$$

The expected annual payment under the reinsurance contract is $1.02 - 0.89184 = \boxed{0.12816}$. (E)

4. [Section 24.2] By equation (24.10),

$$
\hat{e}_x = e_x + \frac{1}{2} - \frac{1}{12}\mu_x
$$

Force of mortality for (90) is $\mu_{90} = 0.0005 + 0.0008(1.07^{90}) = 0.353382$. Thus

$$
\hat{e}_{90} = 6.647 + 0.5 - \frac{1}{12}(0.353382) = \boxed{7.118} \tag{A}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1469 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 5-9
1447

5. [Lesson 16] The present value of the benefit decreases with increasing survival time, so the 95th percentile of the present value of the insurance corresponds to the 5th percentile of survival time. The survival probability is

$$
\begin{array}{l}
{}_1p_{45} = \exp \left(- \int_0^t 0.001(1.05^{45 + u}) \, du\right) \\
- \ln {}_1p_{45} = \left. \frac{0.001(1.05^{45 + u})}{\ln 1.05} \right|_0^t \\
= \frac{0.001(1.05^{45 + t} - 1.05^{45})}{\ln 1.05}
\end{array}
$$

Setting {}_1p_{45} = 0.95,

$$
\begin{array}{l}
\frac{0.001(1.05^{45 + t} - 1.05^{45})}{\ln 1.05} = -\ln 0.95 \\
1.05^{45 + t} = (-1000 \ln 0.95)(\ln 1.05) + 1.05^{45} = 11.48762 \\
1.05^t = \frac{11.48762}{1.05^{45}} = 1.27853 \\
t = \frac{\ln 1.27853}{\ln 1.05} = 5.0361
\end{array}
$$

The value of Z if death occurs at t = 5.0361 is be⁻⁵.⁰³⁶¹(⁰.⁰⁶), so the largest face amount is 1,000,000e⁵.⁰³⁶¹(⁰.⁰⁶) = 1,352,786. (A)

6. [Lesson 5] The textbook does not mention III, although it is probably the most important reason. (B)

7. [Lesson 48] Average date of sale of these policies is 10/1/CY7 and average date of accident is 3 months later, or 1/1/CY8. Trend is from 7/1/CY1 through 1/1/CY8, or 6.5 years. Paid data is for year 3, so future development is (1.05)(1.05) = 1.1025. Trended and developed losses are 3,500,000(1.1025)(1.065⁶.⁵) = 5,810,575. (D)

8. [Lesson 7] 5q20 = (S₀(25) - S₀(26)) / S₀(20), so we will calculate these three values of S₀(x). (Equivalently, one could calculate 5p20 and 6p20 and take the difference.) The integral of μₓ is

$$
\int_0^x \mu_u \, du = \left. \left(\frac{0.002u^2}{2} + 0.005u\right) \right|_0^x = 0.001x^2 + 0.005x
$$

so

$$
S_0(20) = \exp \left(- (0.001(20^2) + 0.005(20))\right) = \exp(-0.5) = 0.606531
$$

$$
S_0(25) = \exp \left(- (0.001(25^2) + 0.005(25))\right) = \exp(-0.75) = 0.472367
$$

$$
S_0(26) = \exp \left(- (0.001(26^2) + 0.005(26))\right) = \exp(-0.806) = 0.446641
$$

and the answer is

$$
{}_{5q20} = \frac{0.472367 - 0.446641}{0.606531} = \boxed{0.042415} \quad \text{(D)}
$$

9. [Section 9.2] By formula (8.2),

$$
p_{60} = \exp \left(- 0.001(1.05^{60}) \left(\frac{0.05}{\ln 1.05}\right)\right) = 0.981040
$$

$$
{}_2p_{60} = \exp \left(- 0.001(1.05^{60}) \left(\frac{1.05^2 - 1}{\ln 1.05}\right)\right) = 0.961518
$$

Then e₆₀:₂₁ = 0.981040 + 0.961518 = 1.9426. (E)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1470 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 10-13

10. [Section 40.2] We need to back out $q_{59}$. We use reserve recursion. Since the insurance is deferred, $1000q_{59}$ is not subtracted from the left side.

$$
\begin{array}{l}
(qV + P)(1.1^{0.5}) = 9.5V(1 - 0.5q_{59}) \\
252(1.1^{0.5}) = 266.70 - 133.35q_{59} \\
q_{59} = \frac{2.40017}{133.35} = 0.018 \\
\end{array}
$$

Then the net premium reserve at time 10 is, by recursion from time 9,

$$
\frac{252(1.1)}{1 - 0.018} = \boxed{282.28} \quad \text{(D)}
$$

11. [Lesson 15] Since $\mathbf{E}[Z_1Z_2] = 0$, the covariance is $-\mathbf{E}[Z_1]\mathbf{E}[Z_2]$.

$$
\mathbf{E}[Z_1] = \int_{0}^{10} e^{-0.06t} 0.02 \, dt = \frac{1 - e^{-0.6}}{3} = 0.150396
$$

$$
\mathbf{E}[Z_2] = \int_{20}^{\infty} e^{-0.06t} 0.02 \, dt = \frac{e^{-1.2}}{3} = 0.100398
$$

$$
\operatorname{Cov}(Z_1, Z_2) = -(0.150396)(0.100398) = \boxed{-0.015099} \quad \text{(D)}
$$

12. [Lesson 58] Use the compound variance formula, equation (58.2). For a two-parameter Pareto random variable $X$:

$$
\mathbf{E}[X] = \frac{\theta}{\alpha - 1} = \frac{10}{3 - 1} = 5
$$

$$
\mathbf{E}[X^2] = \frac{2\theta^2}{(\alpha - 1)(\alpha - 2)} = \frac{2 \cdot 10^2}{(3 - 1)(3 - 2)} = 100
$$

$$
\operatorname{Var}(X) = 100 - 5^2 = 75
$$

The variance of annual aggregate claim costs is

$$
\operatorname{Var}(S) = 0.2(75) + 0.3(5^2) = \boxed{22.5} \quad \text{(A)}
$$

13. [Lesson 31] The variance of future loss for a gross premium of 25 is

$$
\begin{array}{l}
500,000 = \operatorname{Var}\left(v^{T_s}\right) \left(1000 + \frac{25}{0.06}\right)^2 \\
= \operatorname{Var}\left(v^{T_s}\right) (2,006,944) \\
\end{array}
$$

If we replace 25 with 20 (for a $20\%$ discount) in the above formula, it becomes

$$
\begin{array}{l}
\operatorname{Var}(0L) = \operatorname{Var}\left(v^{T_s}\right) \left(1000 + \frac{20}{0.06}\right)^2 \\
= \operatorname{Var}\left(v^{T_s}\right) (1,777,778) \\
\end{array}
$$

We see that this is $1,777,778 / 2,006,944$ times the given variance, so the final answer is

$$
\operatorname{Var}(0L) = \frac{1,777,778}{2,006,944} (500,000) = \boxed{442,907} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1471 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 14-19

14. [Lesson 52] The layers are 100–200, 200–400, and 400–800. The amount of the catastrophic loss in each of those layers is 100, 200, and 250 respectively. The reinsurance pays $0.8(100) + 0.85(200) + 0.9(250) = \boxed{475 \text{ million}}$. (B)

15. [Subsection 64.4.2] Using the formula for the MLE of a single-parameter Pareto in Table 64.1,

$$
\begin{array}{l}
-K = 4 (\ln 500 - \ln 400) + 4 (\ln 1000 - \ln 500) + 3 (\ln 2,000 - \ln 500) \\
+ 2 (\ln 5,000 - \ln 400) + 5 (\ln 10,000 - \ln 400) \\
= 28.9699 \\
\end{array}
$$

There are 13 uncensored observations, so $\hat{\alpha} = 13 / 28.9699 = \boxed{0.44874}$. (C)

16. [Lesson 5] (I) is incorrect. "Own job" implies benefit payments as long as one cannot work at their own job, even if they could get other less-demanding paid employment; "any job" doesn't. (D)

17. [Lesson 51] Losses follow a beta distribution with $\theta = 100$, $a = 1$, $b = 3$. The mean is $\theta a / (a + b) = 100 / 4 = 25$. The expression for $\mathbf{E}[X \wedge 15]$ in the tables isn't so easy to use because it has an incomplete beta, so let's calculate $\mathbf{E}[X \wedge 15]$ directly by integrating the survival function, which is

$$
S(t) = \int_{t}^{100} f(x) \, dx = \int_{t}^{100} \frac{3}{100^3} (100 - x)^2 dx = - \frac{(100 - x)^3}{100^3} \Bigg|_{t}^{100} = \left(\frac{100 - t}{100}\right)^3
$$

Integrating this from 0 to 15,

$$
\int_{0}^{15} \left(\frac{100 - t}{100}\right)^3 = - \frac{(100 - t)^4}{4(100^3)} \Bigg|_{0}^{15} = 25 - \frac{85^4}{4(100^3)} = 11.94984
$$

The loss elimination ratio is $11.94984 / 25 = \boxed{0.4780}$. (B)

18. [Lesson 44] For one share, Black-Scholes-Merton formula gives:

$$
\begin{array}{l}
d_1 = \frac{\ln(42/40) + (0.05 - 0 + 0.5(0.22^2))(0.5)}{0.22\sqrt{0.5}} = 0.55212 \\
d_2 = 0.55212 - 0.22\sqrt{0.5} = 0.39656 \\
N(-d_2) = N(-0.39656) = 0.34585 \\
N(-d_1) = N(-0.55212) = 0.29043 \\
P = 40 e^{-0.05(0.5)}(0.34585) - 42(0.29043) = 1.2944 \\
\end{array}
$$

The cost of 100 puts is $100(1.2944) = \boxed{129.44}$. (E)

19. [Section 4.1] You may either use the conditional variance formula (equation (4.1)), or compute first and second moments.

With the conditional variance formula, let $I$ be the indicator of whether the policyholder is healthy or in bad health. Let $X$ be an annual claim counts then

$$
\begin{array}{l}
\operatorname{Var}(X) = \operatorname{Var}_I \left(\mathbf{E}_X[X \mid I]\right) + \mathbf{E}_I \left[ \operatorname{Var}_X(X \mid I) \right] \\
= \operatorname{Var}_I (2000, 10,000) + \mathbf{E}_I [10,000,000, 50,000,000] \\
\end{array}
$$

where $\operatorname{Var}_I(2,000,10,000)$ means the variance of a random variable that is 2,000 with probability 0.75 and 10,000 with probability 0.25. By the Bernoulli shortcut, the variance of such a random variable is

$$
(0.75)(0.25)(10,000 - 2,000)^2 = 12,000,000
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1472 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 20-25

$\mathbf{E}_I[10,000,000,50,000,000]$ means the expected value of a random variable that is 10,000,000 with probability 0.75 and 50,000,000 with probability 0.25. The expected value of such a random variable is

$$
0.75(10,000,000) + 0.25(50,000,000) = 20,000,000
$$

Adding up the variance of the mean and the mean of the variances, we get $\operatorname{Var}(X) = 12,000,000 + 20,000,000 = 32,000,000$. (C)

With first and second moments, the overall first moment of annual claim counts is

$$
0.75(2,000) + 0.25(10,000) = 4,000
$$

The overall second moment of annual claim counts is the weighted average of the individual second moments, and the second moment for each type of driver is the variance plus the mean squared.

$$
0.75(10,000,000 + 2,000^2) + 0.25(50,000,000 + 10,000^2) = 48,000,000
$$

The overall variance of claim counts is $48,000,000 - 4,000^2 = 32,000,000$. (C)

20. [Lesson 51] $\mathbf{E}[X] = \mathbf{E}[X \wedge \infty] = 2500$, and after inflation this doubles to 5000. After inflation, $X$ becomes $2X$ and $\mathbf{E}[2X \wedge 2000] = 2\mathbf{E}[X \wedge 1000] = 2(400) = 800$. So the revised LER is $\frac{800}{5000} = 0.16$. (C)

21. [Lesson 17] The benefits are a 9-year decreasing insurance minus twice a 4-year decreasing insurance. $2.513 - 2(0.628) = 1.257$. (C)

22. [Lesson 63] The likelihoods of the 5 observations of (i) are $f(x_{i})$. The likelihoods of the 5 observations of (ii) are $1 - F(10,000)$. The likelihoods of the 5 observations of (iii) are $f(y_{i}) / \left(1 - F(10,000)\right)$. Multiplying everything together, we get (A).

23. [Section 35.1] We will need $\bar{a}_{60:\overline{10} |}^{(4)}$ in order to calculate EPV of future premiums and premium expenses.

$$
\begin{array}{l}
\bar{a}_{60:\overline{10} |}^{(4)} = \alpha(4)\bar{a}_{60:\overline{10} |} - \beta(4)(1 - _{10}E_{60}) \\
= 1.00019(7.9555) - 0.38272(1 - 0.57864) = 7.7957 \\
\end{array}
$$

$$
\begin{array}{l}
_{15}V = 200,100A_{60:\overline{10} |}^{1} + 30\bar{a}_{60:\overline{10} |} - 0.95G\bar{a}_{60:\overline{10} |}^{(4)} \\
= 200,100(0.62116 - 0.57864) + 30(7.9555) - 0.95(520)(7.7957) = \boxed{4895.82} \tag{E}
\end{array}
$$

24. [Lesson 57] The distribution of $\lambda$ is gamma with $\alpha = 2$ and $\theta = 3$, so the mixed distribution of number of sick days is negative binomial with $r = 2$ and $\beta = 3$. Then the probability of more than 2 sick days is

$$
1 - p_0 - p_1 - p_2 = 1 - \left(\frac{1}{4}\right)^2 - 2\left(\frac{1}{4}\right)^2\left(\frac{3}{4}\right) - \left(\frac{2 \cdot 3}{2!}\right)\left(\frac{1}{4}\right)^2\left(\frac{3}{4}\right)^2 = \boxed{0.738281} \tag{E}
$$

25. [Lesson 54] Annual payments are $0.6(X \wedge 10,000 - X \wedge 1,000)$, and we use the tables to evaluate the expected value of this.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 1,000] = \frac{\theta}{\alpha - 1} \left(1 - \left(\frac{\theta}{\theta + 1000}\right)^{\alpha - 1}\right) = \frac{8000}{3} \left(1 - \left(\frac{8000}{9000}\right)^3\right) = 793.78 \\
\mathbf{E}[X \wedge 10,000] = \frac{8000}{3} \left(1 - \left(\frac{8000}{18000}\right)^3\right) = 2432.56 \\
\end{array}
$$

The answer is $0.6(2432.56 - 793.78) = \boxed{983.26}$. (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1473 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 26-28

26. [Lesson 66] 1 plus the coefficient of variation squared can be expressed as

$$
1 + \mathrm {C V} _ {X} ^ {2} = 1 + \frac {\operatorname {V a r} (X)}{\mathbf {E} [ X ] ^ {2}} = \frac {\mathbf {E} [ X ] ^ {2} + \operatorname {V a r} (X)}{\mathbf {E} [ X ] ^ {2}} = \frac {\mathbf {E} [ X ^ {2} ]}{\mathbf {E} [ X ] ^ {2}}
$$

For a Weibull distribution with  $\tau = 0.5$

$$
\mathbf {E} [ X ] = \theta \Gamma (1 + 1 / \tau) = \theta \Gamma (3) = 2 \theta
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = - \theta^ {2} \Gamma (1 + 2 / \tau) = \theta^ {2} \Gamma (5) = 2 4 \theta^ {2}
$$

$$
\frac {\mathbf {E} [ X ^ {2} ]}{\mathbf {E} [ X ] ^ {2}} = \frac {2 4}{2 ^ {2}} = 6
$$

The standard for full credibility is

$$
\lambda^ {F} = \left(\frac {1 . 9 6}{0 . 0 6}\right) ^ {2} (6) = \boxed {6 4 0 3} \quad (\mathbf {A})
$$

27. [Lesson 11] Under UDD,  $\mu_{x + s} = \frac{q_x}{1 - sq_x}$ . You can back out  $q_{30}$  using either  $\mu_{30,25}$  or  $\mu_{30,5}$ ; you don't need both.

$$
\mu_ {3 0. 2 5} = 1 = \frac {q _ {3 0}}{1 - 0 . 2 5 q _ {3 0}}
$$

$$
q _ {3 0} = 1 - 0. 2 5 q _ {3 0}
$$

$$
1. 2 5 q _ {3 0} = 1
$$

$$
q _ {3 0} = 0. 8
$$

or

$$
\mu_ {3 0. 5} = \frac {4}{3} = \frac {q _ {3 0}}{1 - 0 . 5 q _ {3 0}}
$$

$$
3 q _ {3 0} = 4 - 2 q _ {3 0}
$$

$$
5 q _ {3 0} = 4
$$

$$
q _ {3 0} = 0. 8
$$

Therefore, the force of mortality at 30.75 is

$$
\mu_ {3 0. 7 5} = \frac {0 . 8}{1 - 0 . 7 5 (0 . 8)} = \boxed {2} \quad (\mathbf {B})
$$

28. [Section 53.3] Let  $q$  be the  $95^{\text{th}}$  percentile. Let's calculate  $q$ .

$$
1 - 0. 6 e ^ {- q / 1 0} - 0. 4 e ^ {- q / 2 0} = 0. 9 5
$$

$$
0. 6 x ^ {2} + 0. 4 x = 0. 0 5 \quad \text {where} x = e ^ {- q / 2 0}
$$

$$
x = \frac {- 0 . 4 + \sqrt {0 . 4 ^ {2} + 4 (0 . 6) (0 . 0 5)}}{1 . 2} = 0. 1 0 7 6 2 5
$$

$$
q = - 2 0 \ln x = 4 4. 5 8 2 0
$$

$\mathrm{TVaR}_{0.95}(X) = q + e(q)$ . We'll calculate  $e(q)$  using

$$
e (q) = \frac {\int_ {q} ^ {\infty} S (x) \mathrm {d} x}{0 . 0 5}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1474 -->

PRACTICE EXAM 1, SOLUTIONS TO QUESTIONS 29-34

The numerator is

$$
\int_{q}^{\infty} (0.6 e^{-x/10} + 0.4 e^{-x/20}) \, dx = -10(0.6) e^{-x/10} - 20(0.4) e^{-x/20} \Big|_{q}^{\infty} = 6 e^{-q/10} + 8 e^{-q/20} = 0.930501
$$

So

$$
\mathrm{TVaR}_{0.95}(X) = 44.5820 + \frac{0.930501}{0.05} = \boxed{63.19} \quad (\mathbf{E})
$$

29. [Lesson 9] The probability of receiving a birthday card at birthday $k \geq 80$ is $y p_0$, and

$$
\sum_{k=80}^{\infty} y p_0 = \sum_{k=0}^{\infty} e^{-0.8 - 0.01k} = \frac{e^{-0.8}}{1 - e^{-0.01}} = \boxed{45.1579} \quad (\mathbf{C})
$$

30. [Section 42.1] By put-call parity,

$$
\begin{array}{l}
P = C + K e^{-rt} - S e^{-\delta t} \\
= 4.10 + 28 e^{-0.025} - 30 = 1.4087
\end{array}
$$

For 100 shares, the cost is $100(1.4087) = \boxed{140.87}$. (E)

31. [Lesson 36] By the insurance ratio formula (36.2),

$$
\begin{array}{l}
A_{30} = 0.4 + 0.01(30) = 0.7 \\
A_{50} = 0.4 + 0.01(50) = 0.9 \\
20V = \frac{A_{50} - A_{30}}{1 - A_{30}} = \frac{0.9 - 0.7}{1 - 0.7} = \boxed{\frac{2}{3}} \quad (\mathbf{D})
\end{array}
$$

32. [Lesson 19] This annuity is the sum of a 20-year certain annuity-due and a 20-year deferred 20-year temporary life annuity due.

$$
\begin{array}{l}
\ddot{a}_{\text{201}} = \frac{1 - (1/1.05)^{20}}{1 - 1/1.05} = 13.08532 \\
20 \ddot{a}_{30:201} = 20 E_{30} \ddot{a}_{50:201} \\
= (0.37254)(12.8428) = 4.78446
\end{array}
$$

The expected present value of the annuity is $13.08532 + 4.78446 = \boxed{17.8698}$. (C)

33. [Section 46.2] Projected losses based on the loss ratio are

$$
0.6(120,000 + 140,000 + 150,000) = 246,000
$$

Paid to date is $48,000 + 45,000 + 33,000 = 126,000$. The reserve is $246,000 - 126,000 = \boxed{120,000}$. (E)

34. [Section 46.2] The link ratio from development year 0 to development year 1 is

$$
\frac{8,900 + 9,800 + 9,500 + 10,000}{7,800 + 9,100 + 8,600 + 9,500} = 1.09143
$$

The link ratio from development year 1 to development year 2 is

$$
\frac{9,500 + 10,500 + 10,100}{8,900 + 9,800 + 9,500} = 1.06738
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1475 -->

PRACTICE EXAM 1, SOLUTION TO QUESTION 34
1453

The link ratio from development year 2 to development year 3 is

$$
\frac{11,000 + 10,800}{9,500 + 10,500} = 1.09
$$

Cumulative factors from age $i$ to ultimate, $f_{i}$, are

$$
f_{3} = 1.09
$$

$$
f_{2} = 1.09(1.06738) = 1.16344
$$

$$
f_{1} = 1.16344(1.09143) = 1.26981
$$

The reserve is

$$
0.7 \left(23,100 \left(1 - \frac{1}{1.09}\right) + 24,000 \left(1 - \frac{1}{1.16344}\right) + 25,000 \left(1 - \frac{1}{1.26981}\right)\right) = \boxed{7,408} \quad (\mathbf{D})
$$

![img-0.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1475-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1476 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 1-2

# Answer Key for Practice Exam 2

|  1 | C  |
| --- | --- |
|  2 | D  |
|  3 | A  |
|  4 | D  |
|  5 | E  |
|  6 | B  |
|  7 | E  |
|  8 | B  |
|  9 | C  |
|  10 | C  |
|  11 | B  |
|  12 | A  |
|  13 | E  |
|  14 | A  |
|  15 | D  |
|  16 | D  |
|  17 | A  |
|  18 | D  |
|  19 | E  |
|  20 | C  |
|  21 | D  |
|  22 | E  |
|  23 | D  |
|  24 | E  |
|  25 | C  |
|  26 | E  |
|  27 | B  |
|  28 | A  |
|  29 | B  |
|  30 | A  |

# Practice Exam 2

1. [Lesson 53] The $95^{\text{th}}$ percentile of a normal distribution with parameters $\mu = 3$, $\sigma = 0.5$ is $3 + 1.645(0.5) = 3.8225$. Exponentiating, the $95^{\text{th}}$ percentile of a lognormal distribution is $e^{3.8225} = 45.718$. (C)

2. [Lessons 57 and 58] Let $N$ be claim counts, $X$ claim size, $S$ aggregate claims. $N$ is a gamma mixture of a Poisson, or a negative binomial. The gamma has parameters $\alpha$ and $\theta$ (not the same $\theta$ as the Weibull) such that

$$
\alpha \theta = 0.5
$$

$$
\alpha \theta^2 = 1
$$

implying $\beta = \theta = 2$, $r = \alpha = 0.25$, so

$$
\mathbf{E}[N] = r\beta = 0.5
$$

$$
\operatorname{Var}(N) = r\beta(1 + \beta) = 0.25(2)(3) = 1.5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1477 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 3-5
1455

The Weibull has mean¹

$$
\mathbf{E}[X] = \theta \Gamma(1 + 2) = (5)(2!) = (5)(2) = 10
$$

and second moment

$$
\mathbf{E}[X^2] = \theta^2 \Gamma(1 + 2^2) = (5^2)(4!) = (25)(24) = 600
$$

and therefore $\operatorname{Var}(X) = 600 - 10^2 = 500$. By the compound variance formula

$$
\operatorname{Var}(S) = (0.5)(500) + (1.5)(10^2) = \boxed{400} \quad (\mathbf{D})
$$

3. [Lesson 48] The rate change is $\frac{\text{effective loss ratio}}{\text{permissible loss ratio}} - 1$, so changing the denominator from 0.6 to 0.7 results in $1.155(0.6)/0.7 - 1 = -0.01$. (A)

4. [Lesson 44] We are missing the strike price. We can back out $\sigma \sqrt{t}$ by using $d_1$ and $d_2$.

$$
\begin{array}{l}
d_1 = \Phi^{-1}(0.4774) = -0.0568 \\
d_2 = \Phi^{-1}(0.3940) = -0.2689 \\
d_2 = d_1 - \sigma \sqrt{t} \\
\sigma \sqrt{t} = -0.0568 - (-0.2689) = 0.2121 \\
\end{array}
$$

Now we back out the strike price from the formula for $d_1$.

$$
\begin{array}{l}
d_1 = \frac{\ln(S/K) + rt + 0.5\sigma^2 t}{\sigma \sqrt{t}} = -0.0568 \\
\ln(75/K) + (0.06)(0.5) + 0.5(0.2121^2) = -0.0568(0.2121) \\
\ln(75/K) = -0.0568(0.2121) - 0.03 - 0.5(0.2121^2) = -0.06454 \\
\frac{75}{K} = e^{-0.06454} = 0.9375 \\
K = 80.00 \\
\end{array}
$$

Now we can calculate the put premium. Remember that $N(-d) = 1 - N(d)$.

$$
P = 80 e^{-0.03}(1 - 0.3940) - 75(1 - 0.4774) = \boxed{7.852} \quad (\mathbf{D})
$$

5. [Section 46.2] The three year average from development year 0 to development year 1 is

$$
\frac{7,500/2,500 + 8,700/2,800 + 7,900/2,500}{3} = 3.08905
$$

The three year average from development year 1 to development year 2 is

$$
\frac{8,800/6,400 + 10,700/7,500 + 12,900/8,700}{3} = 1.42814
$$

The three year average from development year 2 to development year 3 is

$$
\frac{8,800/7,300 + 10,200/8,800 + 12,600/10,700}{3} = 1.18071
$$

¹In general, $\Gamma(n) = (n - 1)!$ for $n$ an integer

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1478 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 6-9

The average from development year 3 to development year 4 is

$$
\frac {9,800 / 8,800 + 11,500 / 10,200}{2} = 1.12054
$$

Fully developed losses are 12,600(1.12054) = 14,119 for AY6, 12,900(1.18071)(1.12054) = 17,067 for AY7, 7,900(1.42814)(1.18071)(1.12054) = 14,927 for AY8, and 2,6700(3.08905)(1.42814)(1.18071)(1.12054) = 15,175 for AY9. The reserve is the sum of these four numbers minus cumulative paid losses.

$$
14,119 + 17,067 + 14,927 + 15,175 - 12,600 - 12,900 - 7,900 - 2,600 = \boxed{25,288} \quad (\mathbf{E})
$$

6. [Lesson 9] We calculate  $_t p_{40}$ . Since mortality is beta with  $\alpha = 0.5$  and  $\omega - 40 = 60$ ,

$$
{}_t p_{40} = \left(\frac{60 - t}{60}\right)^{0.5} \quad t \leq 60
$$

Then

$$
\begin{array}{l}
35 = \int_0^n \frac{(60 - t)^{0.5} \, \mathrm{d}t}{60^{0.5}} \\
= \frac{60^{1.5} - (60 - n)^{1.5}}{1.5(60^{0.5})} \\
52.5 = 60 - \frac{(60 - n)^{1.5}}{60^{0.5}} \\
60 - n = \left(7.5(60^{0.5})\right)^{2/3} = 7.5^{2/3} \cdot 60^{1/3} = 7.5(8^{1/3}) = 15 \\
n = \boxed{45} \quad (\mathbf{B})
\end{array}
$$

7. [Section 3.2] We recognize  $X$  as inverse gamma with  $\alpha = 3$ ,  $\theta = 4$ . Then  $\mathbf{E}[X] = \frac{4}{3 - 1} = 2$  and  $\mathbf{E}\left[X^2\right] = \frac{4^2}{(2)(1)} = 8$ , so  $\operatorname{Var}(X) = 8 - 2^2 = 4$ , and  $\tilde{X}$  has mean 2 and variance 0.04. The normal approximation gives

$$
\Pr(\tilde{X} < 2.5) = \Phi\left(\frac{2.5 - 2}{\sqrt{0.04}}\right) = \Phi(2.5) = \boxed{0.9938} \quad (\mathbf{E})
$$

8. [Lesson 20]  $k$  will be ignored since we're only interested in the ratio.

$$
\begin{array}{l}
\mathbf{E}[Y^{\mathrm{NS}}] = \frac{1}{0.02 + 0.005} = 40 \\
\mathbf{E}[Y^{\mathrm{SM}}] = \tilde{a}_{x:\overline{51}} + {}_5E_x \tilde{a}_{x+5} \\
= \frac{1 - e^{-5(0.02 + 0.01)}}{0.03} + \frac{e^{-0.15}}{0.02 + 0.008} \\
= 4.6431 + 30.7396 = 35.3827
\end{array}
$$

The ratio is  $40 / 35.3827 = \boxed{1.1305}$ . (B)

9. [Lesson 21] Since the first three payments are certain, they can be ignored in calculating variance; subtracting a constant from a random variable does not affect the variance. We have three possibilities: 3 payments, 4 payments, and 5 payments. Ignoring the first 3 payments, we calculate the present values and probabilities of 0 payments, 1

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1479 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 10-12
1457

payment at time 4, and 2 payments at times 4 and 5. Note that the probability of 0 payments beyond the third is the sum of the probabilities of dying in the first 4 years, $0.01 + 0.03 + 0.04 + 0.05 = 0.13$.

|  Event | Probability | Present value  |
| --- | --- | --- |
|  0 payments | 4q_{x} = 0.13 | 0  |
|  1 payment | 4|q_{x} = 0.07 | (0.95^{4})(40) = 32.58025  |
|  2 payments | 1 - 0.13 - 0.07 = 0.80 | 32.58025 + (0.95^{3})(50) = 71.26930  |

Let $X$ be the 3-year deferred 2-year temporary life annuity-immediate discussed in the previous lines. Based on our calculations, the moments of $X$ are:

$$
\mathbf {E} [ X ] = 0. 0 7 (3 2. 5 8 0 2 5) + 0. 8 0 (7 1. 2 6 9 3 0) = 5 9. 2 9 6 0 6
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = 0. 0 7 (1 0 6 1. 4 7 3) + 0. 8 0 (5 0 7 9. 3 1 3) = 4 1 3 7. 7 5 3
$$

$$
\operatorname {V a r} (Y) = \operatorname {V a r} (X) = 4 1 3 7. 7 5 3 - 5 9. 2 9 6 0 6 ^ {2} = \boxed {6 2 1. 7 3 1} \quad (\mathbf {C})
$$

10. [Lesson 46] 4 months of premium are earned for September policies, since they're in force for four months in 2018. Similarly, 3 months are earned for October, 2 months for November, and 1 month for December. So earned premium is

$$
\frac {1}{3} (1 5) + \frac {1}{4} (2 0) + \frac {1}{6} (1 2) + \frac {1}{1 2} (2 4) + \frac {2}{3} (9) + \frac {1}{2} (1 1) + \frac {1}{3} (6) + \frac {1}{6} (1 5) = \boxed {3 0} \quad (\mathbf {C})
$$

11. [Lesson 63] The claims are truncated, not censored, at 10,000. The probability of seeing any claim is $F(10,000)$. Any likelihood developed before considering this condition must be divided by this condition.

The likelihood of each of the 100 claims less than 1000, if not for the condition, is $F(1000)$. The conditional likelihood, conditional on the claim being below 10,000, is $\frac{F(1000)}{F(10,000)}$.

The likelihood of each of the 75 claims between 1000 and 5000, if not for the condition, is $F(5000) - F(1000)$. The conditional likelihood is $\frac{F(5000) - F(1000)}{F(10,000)}$.

The likelihood of each of the 25 claims between 5000 and 10,000, if not for the condition, is $F(10,000) - F(5000)$. The conditional likelihood is $\frac{F(10,000) - F(5000)}{F(10,000)}$.

Multiplying all these 200 likelihoods together we get answer (B).

12. [Section 46.2] The volume-weighted average factor from development year 0 to year 1 is

$$
\frac {3 , 0 0 0 + 3 , 4 0 0 + 5 , 0 0 0 + 5 , 4 0 0}{1 , 6 0 0 + 1 , 7 0 0 + 2 , 0 0 0 + 2 , 5 0 0} = 2. 1 5 3 8 5
$$

The volume-weighted average factor from development year 1 to year 2 is

$$
\frac {4 , 2 0 0 + 3 , 8 0 0 + 5 , 5 0 0}{3 , 0 0 0 + 3 , 4 0 0 + 5 , 0 0 0} = 1. 1 8 4 2 1
$$

The volume-weighted average factor from development year 2 to year 3 is

$$
\frac {4 , 4 0 0 + 4 , 2 0 0}{4 , 2 0 0 + 3 , 8 0 0} = 1. 0 7 5
$$

Then the age-to-ultimate development factors are $f_{2} = 1.075$, $f_{1} = (1.075)(1.18421) = 1.27303$, $f_{0} = (1.27303)(2.15385) = 2.74190$. The reserve is

$$
0. 6 \left(8, 5 0 0 \left(1 - \frac {1}{1 . 0 7 5}\right) + 8, 5 0 0 \left(1 - \frac {1}{1 . 2 7 3 0 3}\right) + 9, 0 0 0 \left(1 - \frac {1}{2 . 7 4 1 9 0}\right)\right) = 4, 8 8 0
$$

Add this to the amount paid to date

$$
4, 8 8 0 + 4, 4 0 0 + 4, 2 0 0 + 5, 5 0 0 + 5, 4 0 0 + 3, 0 0 0 = 2 7, 3 8 0
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1480 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 13-14

and divide by premiums to obtain the loss ratio.

$$
\frac {27,380}{8,000 + 8,000 + 8,500 + 8,500 + 9,000} = \boxed{0.6519} \quad \text{(A)}
$$

13. [Lesson 29] Mortality is uniformly distributed with $\omega = 115$.

$$
\begin{array}{l}
A_{35} = \frac{a_{801}}{80} = \frac{1 - (1/1.05)^{80}}{80(0.05)} = 0.244956 \\
\bar{a}_{35} = \frac{1 - A_{35}}{d} = \frac{(1 - 0.244956)(1.05)}{0.05} = 15.85593 \\
G\bar{a}_{35} = 1000A_{35} + (0.8G + 17) + (0.1G + 3)\bar{a}_{35} \\
G = \frac{1000A_{35} + 17 + 3\bar{a}_{35}}{0.9\bar{a}_{35} - 0.8} = \frac{244.956 + 17 + 3(15.85593)}{0.9(15.85593) - 0.8} = 22.97816 \\
A_{38} = \frac{a_{771}}{77} = \frac{1 - (1/1.05)^{77}}{77(0.05)} = 0.253673 \\
\bar{a}_{38} = \frac{1 - A_{38}}{d} = \frac{(1 - 0.253673)(1.05)}{0.05} = 15.67286 \\
{}_{3}V^{g} = 1000A_{38} + (0.1G + 3)\bar{a}_{38} - G\bar{a}_{38} \\
= 253.673 + (2.297816 + 3 - 22.97816)(15.67286) = \boxed{-23.4282} \quad \text{(E)}
\end{array}
$$

14. [Lesson 64] See the discussion of transformations and the lognormal Example 64C on page 1216, and the paragraph before the example. The shortcut for lognormals must be adapted for this question since $\mu$ is given; it is incorrect to calculate the empirical mean and variance as if $\mu$ were unknown. We will log each of the claim sizes and fit them to a normal distribution. You may happen to know that for a normal distribution, the MLE's of $\mu$ and $\sigma$ are independent, so given $\mu$, the MLE for $\sigma$ will be the same as if $\mu$ were not given. Moreover, the MLE for $\sigma$ for a normal distribution is the sample variance divided by $n$ (rather than by $n - 1$). If you know these two facts, you can calculate the MLE for $\sigma$ on the spot. If not, it is not too hard to derive. The likelihood function (omitting the constant $\sqrt{2\pi}$) is (where we let $x_i =$ the log of the claim size)

$$
\begin{array}{l}
L(\sigma) = \frac{1}{\sigma^5} \prod_{i=1}^{5} e^{-\frac{(x_i - 7)^2}{2\sigma^2}} \\
l(\sigma) = -5 \ln \sigma - \sum_{i=1}^{5} \frac{(x_i - 7)^2}{2\sigma^2} \\
\frac{\mathrm{d}l}{\mathrm{d}\sigma} = -\frac{5}{\sigma} + \frac{\sum_{i=1}^{5}(x_i - 7)^2}{\sigma^3} = 0 \\
\sigma^2 = \frac{\sum_{i=1}^{5}(x_i - 7)^2}{5} \\
\end{array}
$$

We calculate

$$
\sigma^2 = \frac{(\ln 400 - 7)^2 + 2(\ln 1100 - 7)^2 + (\ln 3000 - 7)^2 + (\ln 8000 - 7)^2}{5} = 1.1958
$$

The mean of the lognormal is

$$
\exp \left(\mu + \sigma^2/2\right) = \exp \left(7 + 1.1958/2\right) = \boxed{1994} \quad \text{(A)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1481 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 15-18
1459

15. [Section 33.1] $\tilde{a}_{50: \overline{50}i} = (1 - 0.3970) / (0.05 / 1.05) = 12.663$. The mean loss per policy, in terms of $P$, is

$$
397 - 12.663P
$$

The standard deviation is

$$
\sqrt{0.1640 - 0.3970^2} \left(1000 + \frac{P}{0.05 / 1.05}\right) = 79.944 + 1.678818P
$$

For 400 policies, the mean is multiplied by 400 and the standard deviation by 20. Setting the $95^{\text{th}}$ percentile equal to 0, we get

$$
400(397 - 12.663P) + 1.645(20)(79.944 + 1.678818P) = 0
$$

Dividing through by 400 and solving for $P$:

$$
403.57 - 12.5249P = 0
$$

$$
P = \boxed{32.22} \quad (\mathbf{D})
$$

16. [Lesson 54] Let $X$ be loss size. Since $F(0) = 0$, $\mathbf{E}[X] = e(0) = 3000$. Then

$$
\begin{array}{l}
\mathbf{E}[X] = \mathbf{E}[X \wedge d] + e(d)\big(1 - F(d)\big) \\
3000 = \mathbf{E}[X \wedge 500] + e(500)\big(1 - F(500)\big) \\
= \mathbf{E}[X \wedge 500] + (2800)(0.9) \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[X \wedge 500] = 480 \\
3000 = \mathbf{E}[X \wedge 10,000] + e(10,000)\big(1 - F(10,000)\big) \\
= \mathbf{E}[X \wedge 10,000] + (2600)(0.2) \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[X \wedge 10,000] = 2480 \\
\mathbf{E}[X \wedge 10,000] - \mathbf{E}[X \wedge 500] = 2480 - 480 = \boxed{2000} \quad (\mathbf{D}) \\
\end{array}
$$

An alternative which is slightly shorter is

$$
\begin{array}{l}
\mathbf{E}[(X - 500)_+] = e(500)\big(1 - F(500)\big) = 2800(0.9) = 2520 \\
\mathbf{E}[(X - 10,000)_+] = 2600(0.2) = 520 \\
\mathbf{E}[(X - 500)_+] - \mathbf{E}[(X - 10,000)_+] = 2520 - 520 = \boxed{2000} \\
\end{array}
$$

17. [Lesson 52] The primary insurer expects losses of $0.6(35,000) = 21,000$. The proportion of losses in the (100,000, 400,000) layer is $(1.25 - 1.00)/1.28 = 0.1953125$. So the reinsurance premium is

$$
0.9 \left(\frac{21,000(0.1953125)}{0.7}\right) = \boxed{5,273.438} \quad (\mathbf{A})
$$

18. [Lesson 50] The mean excess loss at $d$ for a Pareto is $\frac{\theta + d}{\alpha - 1}$, so

$$
\begin{array}{l}
\frac{\theta + 100}{\alpha - 1} = 2600 \\
\frac{\theta + 500}{\alpha - 1} = 2800 \\
\frac{400}{\alpha - 1} = 200 \\
\alpha = 3 \quad \theta = 5100 \\
\end{array}
$$

For an ordinary deductible of 1000, mean excess loss is $\frac{5100 + 1000}{2} = 3050$. Add to this 1000, since under a franchise deductible the entire loss is paid once it is above the deductible, and we get the answer 4050. (D)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1482 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 19-22

19. [Section 42.1] By put-call parity

$$
\begin{array}{l}
10.52 - 9.91 = 90 e^{-0.04t} - 85 \\
90 e^{-0.04t} = 85.61 \\
e^{-0.04t} = 0.951222 \\
t = \frac{\ln 0.951222}{-0.04} = \boxed{1.25} \quad \text{(E)}
\end{array}
$$

20. [Lesson 15] The expected present value is

$$
\begin{array}{l}
\int_{0}^{\infty} 1000 (1.06^t) e^{-0.06t} 0.01 \, dt = 10 \int_{0}^{\infty} e^{(\ln 1.06 - 0.06)t} \, dt \\
= \frac{10}{0.06 - \ln 1.06} = \boxed{5776.70} \quad \text{(C)}
\end{array}
$$

21. [Section 24.2] Calculate the expected value of an annual 3-year temporary life annuity on (41).

$$
\bar{a}_{41:51} = \frac{995 + 988 e^{-0.1} + 980 e^{-0.2}}{995} = 2.70486
$$

Calculate a 3-year pure endowment on (41).

$$
{}_3E_{41} = \frac{970}{995} e^{-0.3} = 0.722205
$$

Now we need to approximate $\mu_{41}$ and $\mu_{44}$.

$$
\mu_{41} \approx -0.5 (\ln p_{40} + \ln p_{41}) = -0.5 (\ln 0.988) = 0.006036
$$

$$
\mu_{44} \approx -0.5 (\ln p_{43} + \ln p_{44}) = -0.5 \ln (958/980) = 0.011352
$$

Now apply Woolhouse's formula to $\bar{a}_{41:51}$.

$$
\bar{a}_{41:51} \approx 2.704860 - \frac{1}{2} (1 - 0.722205) - \frac{1}{12} \left(0.1 + 0.006036 - 0.722205 (0.1 + 0.011352)\right) = 2.563827
$$

Convert this back to an endowment insurance.

$$
\bar{A}_{41:51} = 1 - 0.1 (2.563827) = 0.743617
$$

Finally, subtract a pure endowment.

$$
1000 \bar{A}_{41:51}^1 = 1000 (0.743617 - 0.722205) = \boxed{21.413} \quad \text{(D)}
$$

22. [Lesson 66] The credibility formula in terms of expected number of claims requires $1 + \mathrm{CV}_x^2$, or the second moment divided by the first moment squared of the severity distribution. For a Pareto with $\alpha = 3$, this is

$$
\frac{\frac{20^2}{(2)(1)}}{\binom{0}{2}^2} = 4
$$

The expected number of claims needed for full credibility is then $\left(\frac{1.96}{0.05}\right)^2 (4) = 6146.56$, so we have

$$
\begin{array}{l}
6146.56 = 10,000 \lambda \\
\lambda = \boxed{0.614656} \quad \text{(E)}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1483 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 23-26

23. [Section 4.1 and Lesson 56] The density of the uniform distribution is the reciprocal of the range $(1/2)$, or 2. We integrate $p_0$ for the binomial, or $(1 - q)^2$, over the uniform distribution.

$$
\begin{array}{l}
\Pr(N = 0) = \int_{0.25}^{0.75} (2)(1 - q)^2 \, \mathrm{d}q \\
= -2 \left(\frac{(1 - q)^3}{3}\right) \Bigg|_{0.25}^{0.75} \\
= \left(\frac{2}{3}\right) (0.75^3 - 0.25^3) = \boxed{0.270833} \tag{D}
\end{array}
$$

24. [Lesson 26] We can back out either $\tilde{a}_{40}$ or $A_{40}$ and use recursion. We'll use $\tilde{a}_{40}$.

$$
\begin{array}{l}
P_{40} = \frac{1}{\tilde{a}_{40}} - d \\
\tilde{a}_{40} = \frac{1}{P_{40} + d} = \frac{1}{0.00985 + 0.06 / 1.06} = 15.04805 \\
\tilde{a}_{39} = 1 + v p_{39} \tilde{a}_{40} \\
= 1 + \left(\frac{1 - 0.003}{1.06}\right) (15.04805) = 15.15369 \\
P_{39} = \frac{1}{\tilde{a}_{39}} - d = \frac{1}{15.15369} - \frac{0.06}{1.06} = 0.0093868 \\
\end{array}
$$

The premium for Kira is $1000(0.0093868) = \boxed{9.3868}$. (E)

25. [Lesson 5] (C) It is harder to understand an additional death benefit than to understand a cash payment.

26. [Lesson 63] The likelihood function (either using the fact that the exponential is memoryless, or else writing it all out and canceling out the denominators) is

$$
L(\theta) = \left(1 - e^{-(1000/\theta)}\right)^{20} \left(e^{-(1000/\theta)}\right)^{10} \left(1 - e^{-(500/\theta)}\right)^{52} \left(e^{-(500/\theta)}\right)^{24}
$$

Logging and differentiating:

$$
\begin{array}{l}
l(\theta) = 20 \ln \left(1 - e^{-1000/\theta}\right) + 32 \ln \left(1 - e^{-500/\theta}\right) - \frac{10,000 + 12,000}{\theta} \\
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{-20,000 e^{-1000/\theta}}{\theta^2 (1 - e^{-1000/\theta})} + \frac{-16,000 e^{-500/\theta}}{\theta^2 (1 - e^{-500/\theta})} + \frac{22,000}{\theta^2} = 0 \\
\end{array}
$$

Multiply through by $\frac{\theta^2}{1000}$, and set $x = e^{-500/\theta}$. We obtain

$$
\begin{array}{l}
22 - \frac{20x^2}{1 - x^2} - \frac{16x}{1 - x} = 0 \\
\frac{22(1 - x^2) - 20x^2 - 16x(1 + x)}{1 - x^2} = 0 \\
22 - 22x^2 - 20x^2 - 16x - 16x^2 = 0 \\
58x^2 + 16x - 22 = 0 \\
x = \frac{-16 + \sqrt{16^2 + 4(22)(58)}}{116} = 0.493207 \\
\theta = \frac{-500}{\ln x} = 707.3875 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1484 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 27-30

An easier way to do this would be to make the substitution $x = e^{-500 / \theta}$ right in $L(\theta)$, and to immediately recognize that $1 - x^{2} = (1 - x)(1 + x)$. This would avoid the confusing differentiation step:

$$
\begin{array}{l} l (\theta) = 2 0 \ln (1 - x ^ {2}) + 4 4 \ln x + 3 2 \ln (1 - x) \\ = 2 0 \ln (1 - x) + 2 0 \ln (1 + x) + 4 4 \ln x + 3 2 \ln (1 - x) \\ = 5 2 \ln (1 - x) + 2 0 \ln (1 + x) + 4 4 \ln x \\ \end{array}
$$

$$
\begin{array}{l} \frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {5 2}{1 - x} + \frac {2 0}{1 + x} + \frac {4 4}{x} = 0 \\ - 5 2 (x) (1 + x) + 2 0 (x) (1 - x) + 4 4 (1 - x ^ {2}) = 0 \\ - 5 2 x ^ {2} - 5 2 x - 2 0 x ^ {2} + 2 0 x + 4 4 - 4 4 x ^ {2} = 0 \\ 1 1 6 x ^ {2} + 3 2 x - 4 4 = 0 \\ \end{array}
$$

which is double the quadratic above, and leads to the same solution for $\theta$.

Using the fact that the exponential distribution is memoryless, the average total loss size for a 500 deductible is $500 + 707.3875 = 1207.3875$. (E)

27. [Lesson 42] $C_d = 0$ and $C_u = 1.3(66) - 70 = 15.8$. By equation (42.9),

$$
B = e ^ {- r t} \left(\frac {u C _ {d} - d C _ {u}}{u - d}\right) = e ^ {- 0. 1 5} \left(\frac {- 0 . 7 (1 5 . 8)}{0 . 6}\right) = - 1 5. 8 7
$$

15.87 is borrowed. (B)

28. [Lesson 39] The net level premium is $1000(0.370) / 12.946 = 28.58025$. The renewal premium under FPT is $1000(0.380) / 12.508 = 30.38056$. The difference is 1.80, the expense premium. (A)

29. [Lesson 38] Back out the interest rate from the prospective formula for reserves.

$$
\begin{array}{l} { } _ { 1 0 } V = 1 0 0 0 A _ { x + 1 0 } - P \tilde { a } _ { x + 1 0 } \\
1 6 0. 5 8 = 4 2 5 - 2 2. 9 9 \left(\frac {1 - 0 . 4 2 5}{d}\right) \\
\frac {4 2 5 - 1 6 0 . 5 8}{2 2 . 9 9} = \frac {0 . 5 7 5}{d} \\
d = \frac {0 . 5 7 5}{1 1 . 5 0 1 5 2} = 0. 0 5 \\
v = 0. 9 5 \\
\end{array}
$$

Now we do a reserve recursion.

$$
\begin{array}{l} \frac {9 V + 2 2 . 9 9}{v} - 1 0 0 0 (0. 0 0 8) = 1 6 0. 5 8 (0. 9 9 2) = 1 5 9. 2 9 5 4 \\ 9 V = 1 6 7. 2 9 5 4 v - 2 2. 9 9 = 1 6 7. 2 9 5 4 (0. 9 5) - 2 2. 9 9 = \boxed {1 3 5. 9 4} \tag {B} \\ \end{array}
$$

30. [Lesson 14] The expected present value of a one-year deferred one-year term insurance of 1 is

$$
\int_ {1} ^ {2} e ^ {- 0. 0 5 t} 0. 0 1 \mathrm {d} t = 0. 2 \left(e ^ {- 0. 0 5} - e ^ {- 0. 1}\right) = 0. 0 0 9 2 7 8 4 0
$$

The special whole life insurance is a sequence of one-year term insurances deferred 1 year, 3 years, 5 years, ... But deferring an insurance 2 years multiplies its expected present value by $e^{-0.1}$. So the EPV is a geometric series:

$$
0. 0 0 9 2 7 8 4 0 \sum_ {k = 0} ^ {\infty} e ^ {- 0. 1 k} = 0. 0 0 9 2 7 8 4 0 \left(\frac {1}{1 - e ^ {- 0 . 1}}\right) = 0. 0 9 7 5 0 0 5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1485 -->

PRACTICE EXAM 2, SOLUTIONS TO QUESTIONS 31-34
1463

Multiplying by 1000, the final answer is **97.5005**. (A)

See the solution to exercise 14.13 for an alternative solution method.

31. [Lesson 6] Let $N$ be the number of survivors.

$$
\mathbf{E}[N] = 1000_{30}p_{50} = 1000\left(\frac{20 - \sqrt{30}}{20}\right) = 726.14
$$

$N$ is a binomial random variable with parameters 1000 and $30p_{50}$, so its variance is

$$
\operatorname{Var}(N) = 1000_{30}p_{50} \cdot 30q_{50} = 1000(0.72614)(0.27386) = 198.8607
$$

The approximate $95^{\text{th}}$ percentile is then

$$
726.14 + 1.645\sqrt{198.8607} = \boxed{749.3} \quad (\mathbf{B})
$$

32. [Lesson 12] $q_{[50]} = 0.3(0.0060) = 0.0018$ and $q_{[50] + 1} = 0.6(0.0064) = 0.00384$, so

$$
l_{52} = 98,262(1 - 0.0018)(1 - 0.00384) = 97,708
$$

$$
l_{53} = 97,708(1 - 0.007) = 97,025
$$

$q_{[51] + 1} = 0.6(0.007) = 0.0042$, $q_{[51]} = 0.3(0.0064) = 0.00192$, so

$$
l_{[51]} = \frac{97,025}{(1 - 0.0042)(1 - 0.00192)} = \boxed{97,621} \quad (\mathbf{D})
$$

33. [Lesson 7]

$$
p_{102} = \exp\left(-\int_{0}^{1} \mu_{102+t} \, dt\right)
$$

$$
= \exp\left(-\int_{0}^{1} \frac{1.1^{2+t}}{1 + 1.1^{2+t}} \, dt\right)
$$

$$
\begin{array}{l}
\int_{0}^{1} \left(\frac{1.1^{2+t}}{1 + 1.1^{2+t}}\right) dt = \left. \left(\frac{\ln(1 + 1.1^{2+t})}{\ln 1.1}\right) \right|_{0}^{1} \\
= \frac{\ln(1 + 1.1^3) - \ln(1 + 1.1^2)}{\ln 1.1} = 0.559278 \\
\end{array}
$$

$$
p_{102} = e^{-0.559278} = 0.571622
$$

$$
\begin{array}{l}
\int_{0}^{1} \left(\frac{1.1^{3+t}}{1 + 1.1^{3+t}}\right) dt = \frac{\ln(1 + 1.1^4) - \ln(1 + 1.1^3)}{\ln 1.1} = 0.582616 \\
p_{103} = e^{-0.582616} = 0.558435 \\
\end{array}
$$

$$
\frac{q_{103}}{q_{102}} = \frac{1 - 0.558435}{1 - 0.571622} = \boxed{1.0308} \quad (\mathbf{D})
$$

34. [Lesson 29] By the equivalence principle,

$$
G(0.9\bar{a}_{45:50} - 0.3) = 100,100A_{45} + ra_{45} + 200 \tag{*}
$$

$$
1000A_{45} = 1000(1 - d\bar{a}_{45}) = 1000\left(1 - \frac{0.06}{1.06}(14.1121)\right) = 201.2
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1486 -->

PRACTICE EXAM 2, SOLUTION TO QUESTION 34

$$
a_{45} = 14.1121 - 1 = 13.1121
$$

$$
0.9\bar{a}_{45:50\bar{a}} - 0.3 = 0.9(13.3722) - 0.3 = 11.7350
$$

Substituting into $(^{*})$,

$$
1777.98(11.7350) = 100.1(201.2) + 13.1121r + 200
$$

$$
r = \frac{1777.98(11.7350) - 100.1(201.2) - 200}{13.1121} = \boxed{40} \quad \text{(D)}
$$

![img-1.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1486-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1487 -->

PRACTICE EXAM 3, SOLUTION TO QUESTION 1
1465

# Answer Key for Practice Exam 3

|  1 | B  |
| --- | --- |
|  2 | A  |
|  3 | E  |
|  4 | A  |
|  5 | B  |
|  6 | E  |
|  7 | D  |
|  8 | B  |
|  9 | E  |
|  10 | B  |
|  11 | B  |
|  12 | D  |
|  13 | E  |
|  14 | B  |
|  15 | C  |
|  16 | B  |
|  17 | D  |
|  18 | C  |
|  19 | A  |
|  20 | D  |
|  21 | D  |
|  22 | B  |
|  23 | D  |
|  24 | C  |
|  25 | C  |
|  26 | B  |
|  27 | B  |
|  28 | E  |
|  29 | C  |
|  30 | B  |

# Practice Exam 3

1. [Lesson 34] The annuities at issue and after 3 years are calculated the usual way:

$$
\tilde{a}_{x:\overline{10}]} = \int_{0}^{10} e^{-0.05t} \, dt = \frac{1 - e^{-0.5}}{0.05} = 7.86939
$$

$$
\tilde{a}_{x+3:\overline{7}]} = \int_{0}^{7} e^{-0.05t} \, dt = \frac{1 - e^{-0.35}}{0.05} = 5.90624
$$

The insurances at issue (which we'll call $A(x)$) and 3 years after issue (which we'll call $A(x + 3)$) are calculated as by offsetting the continuous rate of benefit increase, $\ln 1.06$, against $\delta = 0.04$.

$$
\begin{array}{l}
A(x) = \frac{\mu(1 - e^{-10(\mu + \delta - \ln 1.06)})}{\mu + \delta - \ln 1.06} \\
= \frac{0.01(1 - e^{-10(0.05 - \ln 1.06)})}{0.05 - \ln 1.06} = 0.01\left(\frac{0.086204}{0.008269}\right) = 0.104251
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1488 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 2-4

$$
A(x + 3) = \frac{0.01(1 - e^{-7(0.05 - \ln 1.06)})}{0.05 - \ln 1.06} = 0.01\left(\frac{0.059590}{0.008269}\right) = 0.072066
$$

The benefit reserve is

$$
{}_3V = 1000(1.06^3)(0.072066) - \frac{1000(0.104251)}{7.86939}(5.90624) = \boxed{7.588} \quad \text{(B)}
$$

2. [Lesson 49]

$$
\mathbf{E}[X \wedge 20] = 4 + 0.7(20) = 18
$$

$$
\mathbf{E}\left[(X \wedge 20)^2\right] = 78 + 0.7(20^2) = 358
$$

$$
\operatorname{Var}(X \wedge 20) = 358 - 18^2 = \boxed{34} \quad \text{(A)}
$$

3. [Section 58.2] Let $N$ be the random variable for the number of gifts and $X$ the random variable for value of one gift. Let $S$ be the random variable for the total value of the gifts.

$$
\mathbf{E}[N] = 6.25
$$

$$
\mathbf{E}[N^2] = 0.35(25) + 0.25(36) + 0.20(49 + 64) = 40.35
$$

$$
\operatorname{Var}(N) = 40.35 - 6.25^2 = 1.2875
$$

$$
\mathbf{E}[X] = 75
$$

$$
\operatorname{Var}(X) = (0.5^2)(50^2) = 625
$$

$$
\mathbf{E}[S] = 6.25(75) = 468.75
$$

$$
\operatorname{Var}(S) = 6.25(625) + 1.2875(75^2) = 11,148.44
$$

Two standard deviations over the mean of $S$ is $468.75 + 2\sqrt{11,148.44} = 679.92$. To get total gifts more than that, either you need seven 100's or eight gifts with at least six 100's. The probabilities of those are

$$
\Pr(\text{seven 100's}) = 0.20(0.5^7) = 0.001563
$$

$$
\Pr(\text{six 100's and two 50's}) = \binom{8}{2}(0.20)(0.5^8)
$$

$$
\Pr(\text{seven 100's and one 50}) = \binom{8}{1}(0.20)(0.5^8)
$$

$$
\Pr(\text{eight 100's}) = (0.20)(0.5^8)
$$

The sum of the latter three probabilities is

$$
0.2(0.5^8)(28 + 8 + 1) = 0.028906
$$

The total probability is $0.001563 + 0.028906 = \boxed{0.03047}$. (E)

4. [Lesson 26] From the net premium 30, let's back out the incorrect $A_x$.

$$
30 = \frac{1000dA_x}{1 - A_x} = \frac{40A_x}{1 - A_x}
$$

$$
30 - 30A_x = 40A_x
$$

$$
A_x = \frac{3}{7}
$$

Now using recursion, let's get the correct $A_x'$, where we use primes for the correct functions.

$$
\frac{3}{7} = v(q_x + p_x A_{x+1}) = 0.96(0.005 + 0.995 A_{x+1})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1489 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 5-6
1467

$$
A_{x+1} = \frac{\frac{3/7}{0.96} - 0.005}{0.995} = 0.443647
$$

$$
A_{x}' = 0.96(q_{x}' + p_{x}' A_{x+1}) = (0.96)(0.05) + (0.96)(0.95)(0.443647) = 0.452606
$$

$$
\partial_{x}' = \frac{1 - A_{x}'}{d} = \frac{1 - 0.452606}{0.04} = 13.68485
$$

So the expected future loss is

$$
1000 A_{x}' - 30 \partial_{x}' = 452.606 - 30(13.68485) = \boxed{42.06} \quad (\mathbf{A})
$$

5. [Section 46.2] The loss development factor from development year 0 to development year 1 is

$$
\frac{12,000 + 12,730 + 10,420 + 14,000 + 12,500}{6,200 + 6,500 + 6,400 + 7,000 + 7,100} = 1.85693
$$

The loss development factor from development year 1 to development year 2 is

$$
\frac{15,200 + 14,700 + 15,100 + 17,500}{12,000 + 12,730 + 10,420 + 14,000} = 1.27162
$$

The loss development factor from development year 2 to development year 3 is

$$
\frac{16,900 + 17,400 + 18,500}{15,200 + 14,700 + 15,100} = 1.17333
$$

The loss development factor from development year 3 to development year 4 is

$$
\frac{17,100 + 18,000}{16,900 + 17,400} = 1.02332
$$

Thus fully developed losses are

$$
\begin{array}{l}
17,100 + 18,000 + 18,500(1.02332) + 17,500(1.17333)(1.02332) \\
+ 12,500(1.27162)(1.17333)(1.02332) + 7,400(1.85693)(1.27162)(1.17333)(1.02332) = 115,110
\end{array}
$$

Earned premiums are $26,000 + 32,000 + 32,000 + 40,000 + 40,000 + 50,000 = 220,000$. The expected loss ratio is $115,110 / 220,000 = \boxed{0.5232}$. (B)

6. [Lesson 52] Average experience loss is on $7/1/CY1$ and average loss under treaty is on $1/1/CY5$, so trend is for 3.5 years and equals $1.05^{3.5} = 1.186213$. Even with trend 700,000 is below 1,000,000. For the other four losses, multiply them by $1.05^{3.5}$, then calculate $90\%$ of (loss minus 1,000,000):

|  Loss | Trended Loss | Reinsurance Payment  |
| --- | --- | --- |
|  900,000 | 1,067,591 | 60,832  |
|  1,500,000 | 1,779,319 | 701,387  |
|  2,800,000 | 3,321,395 | 2,089,256  |
|  3,400,000 | 4,033,123 | 2,729,811  |
|  Total |  | 5,581,286  |

(E)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1490 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 7-11

7. [Lesson 38] The two recursions for the net premium reserve from time 8 to time 9 and time 9 to time 10 are, with the common mortality rate denoted by $q$:

$$
(210.10 + P)(1.04) - 1000q = 232.22(1 - q)
$$

$$
(232.22 + P)(1.04) - 1000q = 255.40(1 - q)
$$

We'll solve for $q$ and for $P$. Subtracting the first equation from the second,

$$
22.12(1.04) = 23.18 - 23.18q
$$

$$
q = -\frac{(22.12)(1.04) - 23.18}{23.18} = 0.00755824
$$

$$
210.10(1.04) + P(1.04) - 7.55824 = 232.22(1 - 0.00755824) = 230.4648
$$

$$
P(1.04) = 230.4648 + 7.55824 - 210.10(1.04) = 19.5191
$$

$$
P = 18.7683
$$

$$
q_{x+10} = 1.1(0.00755824) = 0.00831406
$$

Now we calculate $_{11}V$.

$$
_{11}V = \frac{(255.40 + 18.7683)(1.04) - 1000(0.00831406)}{1 - 0.00831406} = \boxed{279.1418} \quad \text{(D)}
$$

8. [Section 47.1 (B)]

9. [Section 44.2] From the Black-Scholes-Merton formula, there are $-\Phi(-d_1)$ shares in the replicating portfolio, The option has 4 months left to expiry.

$$
d_1 = \frac{\ln(43/40) + (0.04 + 0.3^2/2)(1/3)}{0.3\sqrt{1/3}} = 0.58113
$$

$$
\Phi(-d_1) = 0.28058
$$

There are $\boxed{-0.28058}$ shares in the replicating portfolio. (E)

10. [Lesson 7] The density function is $f_0(x) = {}_x p_0 \mu_x$.

$$
{}_x p_0 = \exp\left(-\int_0^x \frac{\mathrm{d}u}{(100 - u)^2}\right)
$$

$$
= \exp\left(-\frac{1}{100 - x} + \frac{1}{100}\right)
$$

$$
{}_{95}p_0 = \exp\left(-\frac{1}{5} + \frac{1}{100}\right) = 0.826959
$$

$$
f_0(95) = {}_{95}p_0 \mu_{95} = (0.826959)\left(\frac{1}{5^2}\right) = \boxed{0.033078} \quad \text{(B)}
$$

11. [Lesson 19]

$$
\tilde{a}_{60:31} = 1 + \frac{0.89}{1.04} + \frac{(0.89)(0.87)}{1.04^2} = \boxed{2.57165} \quad \text{(B)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1491 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 12-15
1469

12. [Lesson 39] The first year premium $\alpha$ is a one-year term premium:

$$
\alpha = 100,000 v q_{35} = \frac{39}{1.05} = 37.14
$$

The renewal premium $\beta$ is a 19-year term premium on (36):

$$
\begin{aligned}
19 E_{36} &amp;= \frac{20 E_{35}}{v p_{35}} = \frac{1.05(0.37041)}{1 - 0.00039} = 0.38908 \\
\beta &amp;= 100,000 \left(\frac{A_{36:191}^{1}}{a_{36:191}}\right) \\
&amp;= \left(\frac{10,101 - 0.38908(23,524)}{18.8788 - 0.38908(16.0599)}\right) = \frac{948.23}{12.6302} = 75.08
\end{aligned}
$$

The difference is $75.08 - 37.14 = 37.93$. (D)

13. [Section 42.1] By put-call parity,

$$
Ke^{-0.06/3} - 40 = 0
$$

$$
K = \frac{40}{e^{-0.02}} = 40.81 \quad \text{(E)}
$$

14. [Lesson 11] Decompose $\hat{e}_{44.5}$ into $\hat{e}_{45}$ and the rest:

$$
\begin{aligned}
\hat{e}_{44.5} &amp;= \int_{0}^{\infty} {}_t p_{44.5} \, dt \\
&amp;= \int_{0}^{0.5} {}_t p_{44.5} \, dt + {}_{0.5}p_{44.5} \int_{0}^{\infty} {}_t p_{45} \, dt \\
&amp;= \int_{0}^{0.5} {}_t p_{44.5} \, dt + {}_{0.5}p_{44.5} \, \hat{e}_{45}
\end{aligned}
$$

We need $_{0.5}p_{44.5}$.

$$
{}_{0.5}p_{44.5} = \frac{1 - q_{44}}{1 - 0.5 q_{44}} = \frac{0.99}{0.995}
$$

The integral $\int_0^{0.5} {}_t p_{44.5} \, dt$ is the integral of a straight line, and can be calculated as the area of the trapezoid under the graph of $ {}_t p_{44.5}$ from $ t = 0 $ to $ t = 0.5 $. The base is 0.5 and the two heights are 1 and $ 0.99/0.995 $ so

$$
\int_{0}^{0.5} {}_t p_{44.5} \, dt = 0.5(0.5) \left(1 + \frac{0.99}{0.995}\right) = 0.498744
$$

The complete life expectancy at 44.5 is

$$
\hat{e}_{44.5} = 0.498744 + \left(\frac{0.99}{0.995}\right)(32) = 32.3379 \quad \text{(B)}
$$

15. [Subsection 47.2.4] The premium levels are $P$, $1.075P$, $(1.075)(1.05)P = 1.12875P$, and $(1.12875)(1.04)P = 1.1739P$. Here is the diagram:

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1492 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 16-17

![img-2.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1492-i0-img-2.jpeg)

For CY2, the upper right triangle has area $(1/2)(1/6)(1/3) = 1/36$ and the lower right triangle has area $(1/2)(5/12)(5/6) = 25/144$. The remaining area of the CY2 square is $115/144$. The average premium for CY2 is

$$
\frac{1}{36}P + \frac{115}{144}(1.075P) + \frac{25}{144}(1.12875P) = 1.082248P
$$

For CY3, the upper right triangle has area $(1/2)(1/12)(1/6) = 1/144$. The lower right triangle has area $(1/2)(1/2) = 1/4$. The remaining area of the CY3 square is $107/144$. The average premium for CY3 is

$$
\frac{1}{144}(1.075P) + \frac{107}{144}(1.12875P) + \frac{1}{4}(1.1739P) = 1.139664P
$$

Earned premium at current rates for the two years is

$$
5,000\left(\frac{1.1739}{1.082248}\right) + 8,000\left(\frac{1.1739}{1.139664}\right) = \boxed{13,664} \quad (\mathbf{C})
$$

16. [Lesson 49] The expected payment per loss is the weighted average of $\mathbf{E}[X \wedge 2000]$ for both components.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 2000] = 0.75(1000)\left(1 - \frac{1000}{3000}\right) + 0.25\left(\frac{1000}{-0.5}\right)\left(1 - \left(\frac{1000}{3000}\right)^{-0.5}\right) \\
= 0.75(666.67) + 0.25(1464.10) = \boxed{866.03} \quad (\mathbf{B})
\end{array}
$$

Since every loss results in a payment, 866.03 is also the expected payment per payment.

17. [Sections 3.2 and 4.1] Let $X$ be the loss random variable.

$$
\mathbf{E}[\Lambda] = \theta \Gamma(1 + 1/\tau) = 100\Gamma(3) = 200
$$

$$
\mathbf{E}[\Lambda^2] = \theta^2 \Gamma(1 + 2/\tau) = 100^2 \Gamma(5) = 240,000
$$

$$
\operatorname{Var}(\Lambda) = 240,000 - 200^2 = 200,000
$$

$$
\mathbf{E}[X] = \mathbf{E}\left[\mathbf{E}[X \mid \Lambda]\right] = \mathbf{E}[10\Lambda] = 2000
$$

$$
\begin{array}{l}
\operatorname{Var}(X) = \mathbf{E}\left[\operatorname{Var}(X \mid \Lambda)\right] + \operatorname{Var}\left(\mathbf{E}[X \mid \Lambda]\right) \\
= \mathbf{E}[10\Lambda^2] + \operatorname{Var}(10\Lambda) \\
= 10(240,000) + 100(200,000) = 22,400,000
\end{array}
$$

Using the normal approximation, the $80^{\mathrm{th}}$ percentile is

$$
\begin{array}{l}
\mathbf{E}[X] + \Phi^{-1}(0.8)\sqrt{\operatorname{Var}(X)} \\
= 2000 + 0.842\sqrt{22,400,000} = \boxed{5985.1} \quad (\mathbf{D})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1493 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 18-20

18. [Lesson 29] The equivalence principle for the gross premium gives:

$$
\begin{array}{l}
30(0.95 \bar{a}_x - 0.8) = 1000 A_x + 5 \bar{a}_x + 15 \\
28.5 \bar{a}_x - 24 = 1000(1 - d \bar{a}_x) + 5 \bar{a}_x + 15 \\
= 1000 - \left(\frac{1000}{21}\right) \bar{a}_x + 5 \bar{a}_x + 15 \\
\bar{a}_x \left(28.5 - 5 + \frac{1000}{21}\right) = 1039 \\
71.11905 \bar{a}_x = 1039 \\
\bar{a}_x = \frac{1039}{71.11905} = 14.60931 \\
\end{array}
$$

Changing the premium to 29, we'll solve for $k$, the first year percent-of-premium expenses.

$$
\begin{array}{l}
29(0.95 \bar{a}_x - (k - 0.05)) = 1000 A_x + 5 \bar{a}_x + 15 \\
= 1000 - 1000 \left(\frac{14.60931}{21}\right) + 5(14.60931) + 15 \\
= 392.365 \\
\end{array}
$$

$$
\begin{array}{l}
0.95(14.60931) - (k - 0.05) = \frac{392.365}{29} = 13.5298 \\
13.8788 - (k - 0.05) = 13.5298 \\
k - 0.05 = 13.8788 - 13.5298 = 0.349 \\
k = 0.39901 \\
\end{array}
$$

A reduction of **45%** is needed to bring the first year percent-of-premium expense down from 85% to 40%. (C)

19. [Lesson 59] $\Phi^{-1}(0.6) = 0.25335$. For a geometric, $\mathbf{E}[N] = \beta$ and $\operatorname{Var}(N) = \beta(1 + \beta)$. For a gamma, $\mathbf{E}[X] = \alpha \theta$ and $\operatorname{Var}(X) = \alpha \theta^2$.

$$
\begin{array}{l}
\mathbf{E}[S] = \mathbf{E}[N] \mathbf{E}[X] = (0.5)(30) = 15 \\
\operatorname{Var}(S) = \mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 \\
= 0.5(300) + 0.75(30^2) = 825 \\
\end{array}
$$

The normal approximation is $15 + 0.25335\sqrt{825} = \boxed{22.28}$. (A)

20. [Section 33.1] The mean loss is

$$
1000 \bar{A}_{\frac{1}{2} \overline{3} \overline{0} \overline{1}} = 1000 \left(\frac{1}{5}\right) \left(1 - e^{-0.05(20)}\right) = 126.42
$$

The variance of the present value of the insurance, $Z$, is

$$
\begin{array}{l}
\mathbf{E}[Z^2] = 1000^2 \left(\frac{1}{9}\right) \left(1 - e^{-0.09(20)}\right) = 92,744.57 \\
\operatorname{Var}(Z) = 92,744.57 - 126.42^2 = 76,761.51 \\
\end{array}
$$

For 900 policies, the mean is multiplied by 900 and the standard deviation by 30. On a per policy basis, use the mean and divide the standard deviation by 30. The $95^{\text{th}}$ percentile is

$$
126.42 + 1.645 \sqrt{76,761.51} / 30 = \boxed{141.62} \quad (\mathbf{D})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1494 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 21-24

21. [Section 46.2] The ratios of successive columns are:

|  Accident Year | Cumulative Paid Losses through Development Year  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2 | 4/3  |
|  AY2 | 4.66667 | 1.39286 | 1.25641 | 1  |
|  AY3 | 2.7 | 1.59933 | 1.21053 |   |
|  AY4 | 3.0 | 1.68000 |  |   |
|  AY5 | 3.0 |  |  |   |

Three year averages are $(2.7 + 3 + 3) / 3 = 2.9$ for $1/0, 1.55739$ for $2/1$, and $1.23347$ for $3/2$. Cumulative development factors are $f_{2} = 1.23347$, $f_{1} = (1.23347)(1.55739) = 1.92100$, and $f_{0} = (1.92100)(2.9) = 5.57089$. The loss reserve is

$$
0.6 \left(20,000 \left(1 - \frac{1}{1.23347}\right) + 20,000 \left(1 - \frac{1}{1.92100}\right) + 22,000 \left(1 - \frac{1}{5.57089}\right)\right) = \boxed{18,855} \quad (\mathbf{D})
$$

22. [Lesson 5] (B)

23. [Lesson 63] To keep the numbers small, we'll use 2 and 5 instead of 200 and 500, and multiply by 100 at the end; this works since $\theta$ is a scale factor.

The likelihood function is

$$
L(\theta) = \left(\frac{3\theta^{3}}{(\theta + 2)^{4}}\right)^{3} \left(\frac{3\theta^{3}}{(\theta + 5)^{4}}\right)^{2} \sim \frac{\theta^{15}}{(\theta + 2)^{12} (\theta + 5)^{8}}
$$

$$
l(\theta) = 15 \ln \theta - 12 \ln (\theta + 2) - 8 \ln (\theta + 5)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{15}{\theta} - \frac{12}{\theta + 2} - \frac{8}{\theta + 5} = 0
$$

$$
(15\theta^{2} + 105\theta + 150) - (12\theta^{2} + 60\theta) - (8\theta^{2} + 16\theta) = 0
$$

$$
5\theta^{2} - 29\theta - 150 = 0
$$

$$
\theta = \frac{29 + \sqrt{3841}}{10} = 9.0976
$$

Therefore, $\hat{\theta} = \boxed{909.76}$. (D)

24. [Section 35.1] The gross premium is

$$
1000A_{45.500}^{1} = 1000(A_{45.500} - 20E_{45}) = 1000(0.38385 - 0.35994) = 23.91
$$

$$
\bar{a}_{45.500} = 12.9391
$$

$$
201\bar{a}_{45} = 14.1121 - 11.5751 = 2.5370
$$

$$
G = \frac{1000A_{45.500}^{1} + 1000A_{45} + 2\bar{a}_{45} + 3}{0.95(0.5)(\bar{a}_{45.500} + \bar{a}_{45}) - 0.55} = \frac{23.91 + 151.61 + 2(17.8162) + 3}{0.95(0.5)(12.9391 + 17.8162) - 0.55} = 15.2370
$$

The gross premium reserve at time 20 is

$$
\begin{aligned}
20V &amp;= 1000A_{65} + 2\bar{a}_{65} - 0.95(0.5)(G\bar{a}_{65}) \\
&amp;= 354.77 + 2(13.5498) - 0.95(0.5)(15.2370)(13.5498) = \boxed{283.80} \quad (\mathbf{C})
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1495 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 25-29

25. [Lesson 7] We have

$$
\int_ {0} ^ {1} \mu_ {y + t} \mathrm {d} t = \int_ {0} ^ {1} (2 \mu_ {x + t} - k) \mathrm {d} t = 2 \int_ {0} ^ {1} \mu_ {x + t} \mathrm {d} t - k
$$

so

$$
{ } _ { t } p _ { y } = \exp \left( - 2 \int _ { 0 } ^ { 1 } \mu _ { x + t } \mathrm { d } t + k \right) = \left( { } _ { t } p _ { x } \right) ^ { 2 } e ^ { k }
$$

$$
0. 9 = (0. 9 ^ {2}) e ^ {k}
$$

$$
e ^ {k} = \frac {1}{0 . 9}
$$

$$
k = - \ln 0. 9 = \boxed {0. 1 0 5 3 6 1} \quad (\mathbf {C})
$$

26. [Lessons 53] First let's calculate the $90^{\text{th}}$ percentile of aggregate losses. The probability of no claims is $80\%$. So

$$
\Pr (S > x) = \Pr (N = 1) \Pr (S > x \mid N = 1) = 0. 2 \Pr (S > x \mid N = 1)
$$

and setting $\operatorname{Pr}(S > x) = 0.1$ (so that $\operatorname{Pr}(S \leq x) = 0.9$), we get $\operatorname{Pr}(S > x \mid N = 1) = 0.5$. And $\operatorname{Pr}(S > x \mid N = 1) = \operatorname{Pr}(X > x)$. So the median of the Pareto is the $90^{\text{th}}$ percentile of the aggregate distribution.

Thus $\mathrm{TVaR}_{0.9}(S) = \mathrm{TVaR}_{0.5}(X)$. And we can look that up in the tables.

$$
\operatorname {V a R} _ {0. 5} (X) = 2 2 2 \left((0. 5) ^ {- 1 / 2} - 1\right) = 9 1. 9 5 5
$$

$$
\mathrm {T V a R} _ {0. 5} (X) = 9 1. 9 5 5 + \frac {2 2 2 + 9 1 . 9 5 5}{2 - 1} = \boxed {4 0 5 . 9 1} \quad (\mathbf {B})
$$

27. [Lesson 14] $\mathbf{E}[Z\mid \mu ] = \mu /(\mu +0.04)$. We must integrate this over the uniform density on (0.01, 0.03), which is $\frac{1}{0.03 - 0.01} = 50$.

$$
\begin{array}{l}
\frac {\mu}{\mu + 0 . 0 4} = 1 - \frac {0 . 0 4}{\mu + 0 . 0 4} \\
\int_ {0. 0 1} ^ {0. 0 3} \left(1 - \frac {0 . 0 4}{\mu + 0 . 0 4}\right) 5 0 \mathrm {d} \mu = 5 0 (0. 0 2) - 5 0 (0. 0 4) \ln (\mu + 0. 0 4) \Bigg | _ {0. 0 1} ^ {0. 0 3} \\
= 1 - 2 (\ln 0. 0 7 - \ln 0. 0 5) \\
= 1 - 0. 6 7 2 9 = \boxed {0. 3 2 7 1} \quad (\mathbf {B})
\end{array}
$$

28. [Lesson 19]

$$
\frac {1}{d} = \frac {1 + i}{i} = \frac {1 . 0 5}{0 . 0 5} = 2 1
$$

$$
\tilde {a} _ {x} = \frac {1 - A _ {x}}{d} = (1 - 0. 1 5) (2 1) = 1 7. 8 5
$$

$$
\tilde {a} _ {x: \overline {{1 0 1}}} = \frac {1 - A _ {x : \overline {{1 0 1}}}}{d} = (1 - 0. 6 2) (2 1) = 7. 9 8
$$

$$
\mathrm {1 0} _ {\mathrm {i}} \tilde {a} _ {x} = \tilde {a} _ {x} - \tilde {a} _ {x: \overline {{1 0 1}}} = 1 7. 8 5 - 7. 9 8 = \boxed {9. 8 7} \quad (\mathbf {E})
$$

29. [Lesson 63] We can ignore the observations 2 and 4, since their likelihood is not a function of $\alpha$. The density of the second component of the distribution is

$$
f (x; \alpha) = \frac {0 . 6 \alpha (2 0 ^ {\alpha})}{(1 5 + x) ^ {\alpha + 1}} \quad x > 5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1496 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 30-31

The likelihood of the higher 3 observations, dropping multiplicative constants, is

$$
L (\alpha) = \frac {\alpha^ {3} 2 0 ^ {3 \alpha}}{\prod (1 5 + x _ {i}) ^ {\alpha}}
$$

Logging and maximizing,

$$
\begin{array}{l} l (\alpha) = 3 \ln \alpha + 3 \alpha \ln 2 0 - \alpha \sum \ln (1 5 + x _ {i}) \\ \frac {\mathrm {d} l}{\mathrm {d} \alpha} = \frac {3}{\alpha} + 3 \ln 2 0 - \sum \ln (1 5 + x _ {i}) = 0 \\ \hat {\alpha} = \frac {3}{\ln 3 5 + \ln 1 1 5 + \ln 1 6 5 - 3 \ln 2 0} = \boxed {0. 6 7 3 9} \quad (\mathbf {C}) \\ \end{array}
$$

30. [Lesson 19] We equate the net single premium $P$ and the value of the sum of the annuity and the insurance for the first 10 years.

$$
\begin{array}{l} P = _ {1 0 |} \bar {a} _ {s} + P \bar {A} _ {1: 1 0 |} \\ = \int_ {1 0} ^ {\infty} e ^ {- 0. 0 7 t} d t + P \int_ {0} ^ {1 0} e ^ {- 0. 0 7 t} 0. 0 2 d t \\ = \frac {e ^ {- 0 . 7}}{0 . 0 7} + P \left(\frac {2}{7}\right) (1 - e ^ {- 0. 7}) \\ = \frac {0 . 4 9 6 5 8 5 3}{0 . 0 7} + P \left(\frac {2}{7}\right) (0. 5 0 3 4 1 4 7) = 7. 0 9 4 0 8 + 0. 1 4 3 8 3 P \\ \end{array}
$$

$$
P = \frac {7 . 0 9 4 0 8}{1 - 0 . 1 4 3 8 3} = \boxed {8. 2 8 6} \quad (\mathbf {B})
$$

31. [Lesson 56]

$$
\frac {p _ {4}}{p _ {3}} = \frac {0 . 0 6 2 4 6}{0 . 1 8 7 3 7} = \frac {1}{3}
$$

and

$$
\frac {p _ {5}}{p _ {4}} = \frac {0 . 0 0 8 3 3}{0 . 0 6 2 4 6} = \frac {4}{3 0},
$$

so

$$
\begin{array}{l} a + \frac {b}{4} = \frac {1}{3} \\ a + \frac {b}{5} = \frac {4}{3 0} \\ \frac {b}{2 0} = \frac {1}{3} - \frac {4}{3 0} = \frac {1}{5} \\ b = 4 \\ a = - \frac {2}{3} \\ \end{array}
$$

Then this is a zero-modified binomial, $\frac{p_4^M}{p_2^M} = -\frac{2}{3} + \frac{4}{3} = \frac{2}{3}$, and $\frac{p_5^M}{p_1^M} = -\frac{2}{3} + \frac{4}{2} = \frac{4}{3}$, so

$$
p _ {2} ^ {M} = \frac {3}{2} p _ {3} ^ {M} = \frac {3}{2} (0. 1 8 7 3 7) = 0. 2 8 1 0 6
$$

$$
p _ {1} ^ {M} = \frac {3}{4} p _ {2} ^ {M} = \frac {3}{4} (0. 2 8 1 0 6) = 0. 2 1 0 7 9
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1497 -->

PRACTICE EXAM 3, SOLUTIONS TO QUESTIONS 32-34

We see that $p_2^M$ is the maximum of $p_k^M$ for $k \geq 1$. We will now calculate $p_0^M$.

$a = -\frac{q}{1 - q}$ so $\frac{2}{3} = \frac{q}{1 - q}$ and $q = 0.4$. $b = -(m + 1)a$, so $b = 4 = (m + 1)\left(\frac{2}{3}\right)$ and $m = 5$. This means that the probability of 6 or more is 0, so we can back out $p_0^M$ as

$$
p_0^M = 1 - \sum_{n=1}^{5} p_n^M = 1 - 0.21079 - 0.28106 - 0.18737 - 0.06246 - 0.00833 = 0.25
$$

Since $p_0^M = 0.25 < p_2^M = 0.28106$, $\boxed{2}$ is the mode. (C)

32. [Lesson 21] $1/3 q_x$ plays no role since there is no payment at time 2, and there is no variance for the payment at time 0. We need the variance of the present value of the payment at time 1. We use the conditional variance formula, equation (4.1).

$$
\begin{array}{l}
\operatorname{Var}(0.01Y) = \mathbf{E}_U[\operatorname{Var}(0.01Y \mid U)] + \operatorname{Var}_U(\mathbf{E}[0.01Y \mid U]) \\
= \mathbf{E}_U\left[\frac{1}{1.05^2}(0.01U)(1 - 0.01U)\right] + \operatorname{Var}_U\left(\frac{1 - 0.01U}{1.05}\right) \\
= \frac{0.01 \mathbf{E}[U] - 0.0001 \mathbf{E}[U^2]}{1.05^2} + \frac{0.0001 \operatorname{Var}(U)}{1.05^2} \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[U^2] = \operatorname{Var}(U) + \mathbf{E}[U]^2 = \frac{1}{12} + 1 = \frac{13}{12} \\
\operatorname{Var}(0.01Y) = \frac{0.01(1) - 0.0001(13/12)}{1.05^2} + \frac{0.0001(1/12)}{1.05^2} \\
= 0.008972 + 0.0000076 = 0.00898 \\
\end{array}
$$

$$
\operatorname{Var}(Y) = 10000(0.00898) = \boxed{89.8} \quad \text{(B)}
$$

33. [Lesson 9] The average number of full days that a milk carton "survives" on the shelf is $c_{0.71}$. The $t$-day survival probability is $p_0 = 0.8^t$ for $t \leq 7$.

$$
c_{0.71} = \sum_{k=1}^{7} 0.8^k = \frac{0.8 - 0.8^8}{1 - 0.8} = 3.16114
$$

Now we remove the contribution of cartons on the shelf 7 full days, $7(0.8^7)$, and divide by the probability of being purchased, $1 - 0.8^7$.

$$
\frac{3.16114 - 7(0.8^7)}{1 - 0.8^7} = \boxed{2.1424} \quad \text{(C)}
$$

34. [Lesson 66] Unlike the usual situation in limited fluctuation credibility, we want a one-sided test here: we want aggregate losses to be less than 1.05 times expected, but they need not be higher than 0.95 times expected. So we use the $90^{\text{th}}$ percentile of the normal distribution, 1.282, in our formula.

$$
\lambda_F = \left(\frac{1.282}{0.05}\right)^2 \left(1 + \left(\frac{50}{10^2}\right)\right) = \boxed{986} \quad \text{(A)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1498 -->

PRACTICE EXAM 3, SOLUTION TO QUESTION 34

![img-3.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1498-i0-img-3.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1499 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 1-3
1477

# Answer Key for Practice Exam 4

|  1 | C  |
| --- | --- |
|  2 | C  |
|  3 | C  |
|  4 | C  |
|  5 | B  |
|  6 | D  |
|  7 | C  |
|  8 | B  |
|  9 | C  |
|  10 | E  |
|  11 | B  |
|  12 | A  |
|  13 | E  |
|  14 | D  |
|  15 | B  |
|  16 | C  |
|  17 | D  |
|  18 | B  |
|  19 | B  |
|  20 | A  |
|  21 | C  |
|  22 | C  |
|  23 | C  |
|  24 | B  |
|  25 | B  |
|  26 | C  |
|  27 | E  |
|  28 | B  |
|  29 | B  |
|  30 | D  |

# Practice Exam 4

1. [Lesson 51] You could work this out, but it's better to reason it out. $\theta$ is a scale parameter. The LER for a Pareto is $1 - \left(\frac{\theta}{\theta + d}\right)^{a - 1}$. If $\theta$ and $d$ are increased by the same percentage, the LER is unchanged. Thus if $\theta$ is increased $5\%$ due to inflation, increasing $d$ by $5\%$ will leave the LER unchanged. $500(1.05) = 525$. (C)

2. [Section 23.2] Remove the last payment from the 10-year annuity on (70), then use the usual recursive formula, equation (23.3), to go from a 9-year annuity on (70) to a 10-year annuity on (69).

$$
\ddot{a}_{70:9} = 7.8721 - \frac{0.85}{1.04^9} = 7.2749
$$

$$
\ddot{a}_{69:10} = 1 + \frac{(1 - 0.01)(7.2749)}{1.04} = \boxed{7.9251} \quad (\mathbf{C})
$$

3. [Lesson 42] The risk-neutral probability is

$$
0.5 = q* = \frac{e^{rh} - d}{u - d} = \frac{e^{(0.04)(0.25)} - d}{u - d} = \frac{e^{0.01} - d}{u - d}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1500 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 4-7

but $u = de^{0.3}$, so

$$
\begin{array}{l}
e^{0.01} - d = 0.5 \left(e^{0.3} d - d\right) \\
e^{0.01} = d \left(0.5 \left(e^{0.3} - 1\right) + 1\right) = 1.17493d \\
d = \frac{e^{0.01}}{1.17493} = 0.85967 \\
u = 0.85967 e^{0.3} = 1.16043 \\
\end{array}
$$

The option only pays at the upper node. The price of the option is

$$
C = e^{-r b} q (Su - K) = e^{-0.04(0.25)}(0.5) (40(1.16043) - 40) = \boxed{3.1767} \quad \text{(C)}
$$

4. [Lesson 29] Let $G$ be the gross premium.

$$
\begin{array}{l}
G \bar{a}_{x:\overline{101}} = 800 \bar{a}_{x:\overline{101}} + 0.05 G \bar{a}_{x:\overline{101}} + 10.50_{101} \bar{a}_{x} \\
G(0.95) = 800 + 10.50 \left(\frac{101 \bar{a}_{x}}{\bar{a}_{x:\overline{101}}}\right) \\
\end{array}
$$

But since the net premium is $1000 \left( \frac{101 \bar{a}_x}{\bar{a}_{x:\overline{101}}} \right) = 800$, it follows that $10.5 \left( \frac{101 \bar{a}_x}{\bar{a}_{x:\overline{101}}} \right) = (10.5 / 1000)(800) = 8.4$.

$$
G = \frac{808.4}{0.95} = \boxed{850.9474} \quad \text{(C)}
$$

5. [Section 10.2] By the recursive formula, (10.4),

$$
\begin{array}{l}
c_{75} = p_{75} (1 + c_{76}) \\
10 = p_{75} (11) \\
p_{75} = \frac{10}{11} \\
q_{75} = \frac{1}{11} = \boxed{0.090909} \quad \text{(B)} \\
\end{array}
$$

6. [Lesson 54] For low spenders the average amount spent below 10,000 is 2,500. For high spenders, we need to calculate $\mathbf{E}[X \wedge 10,000]$. The formula in the table for the single parameter Pareto doesn't work for $\alpha = 1$, but we can calculate it directly as the integral of the survival function from 0 to 10,000. Since the survival function is 1 below 5000, the integral from 0 to 5000 is 5000. Then (with $X$ being spending by high spenders)

$$
\begin{array}{l}
\mathbf{E}[X \wedge 10,000] = 5000 + \int_{5000}^{10,000} \frac{5000 \, \mathrm{d}x}{x} \\
= 5000 + 5000 (\ln 10,000 - \ln 5000) = 5000 + 5000 \ln 2 = 8465.74 \\
\end{array}
$$

Weighting the two types of spenders, the average rebate is

$$
0.01 \left(0.5 (2500 + 8465.74)\right) = \boxed{54.8287} \quad \text{(D)}
$$

7. [Lesson 9] The life expectancy at entry, which we'll call age 0, is $e_0 = \sum_{k=1}^{\infty} k p_0$.

After four years, the survival rate is 0.45, and based on the given $f(t)$ is also

$$
S_0(4) = \int_{4}^{\infty} f(t) \, \mathrm{d}t = \int_{4}^{\infty} \mu e^{-\mu t} \, \mathrm{d}t = e^{-4\mu}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1501 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 8-11
1479

Therefore $e^{-4\mu} = 0.45$, or $\mu = -0.25 \ln 0.45$. And for $k \geq 4$:

$$
{}_k p_0 = \int_k^\infty \mu e^{-\mu t} \, dt = e^{-k\mu} = 0.45^{k/4}
$$

So $e_0$ is

$$
\begin{array}{l}
e_0 = 0.85 + 0.60 + 0.55 + \sum_{k=4}^\infty 0.45^{k/4} \\
= 2 + \frac{0.45}{1 - 0.45^{1/4}}
\end{array}
$$

We've summed up the geometric series as $a/(1 - r)$, where the first term $a$ is 0.45 and the ratio of terms $r$ is $0.45^{1/4}$.

$$
e_0 = 2 + 2.4867 = \boxed{4.4867} \quad \text{(C)}
$$

8. [Lesson 19] The expected present value of the payment at 66 is $100\left(\frac{0.98}{1.05}\right) = 93.33$. The expected present values of the payments at age 68 and later follow a geometric series with the first term $100\left(\frac{3 \text{Pas}}{1.05^3}\right) = 100\left(\frac{(0.98)(0.97)(0.96)}{1.05^3}\right) = 78.832$ and ratio $\frac{2 \text{Pas}}{1.05^2} = \left(\frac{0.98}{1.05}\right)^2 = 0.81859$, so the answer is

$$
93.33 + \frac{78.832}{1 - 0.81859} = 93.33 + 434.55 = \boxed{527.88} \quad \text{(B)}
$$

9. [Lesson 56] We use the $(a, b, 0)$ recursion for probabilities.

$$
\begin{array}{l}
\frac{p_3}{p_2} = \frac{0.08192}{0.0768} = 1.066667 = a + \frac{b}{3} \\
\frac{p_4}{p_3} = 1 = a + \frac{b}{4} \\
\frac{b}{12} = 0.066667 \\
b = 0.8 \\
a = 1.066667 - \frac{0.8}{3} = 0.8
\end{array}
$$

Then $a + b = 1.6$ and $a + b/2 = 1.2$, so $p_0 = p_2/(1.6 \cdot 1.2) = \boxed{0.04}$. (C) It is not necessary to back out the distribution that has these probabilities, but the underlying distribution is negative binomial with $r = 2$ and $\beta = 4$.

10. [Lesson 5] III is the only reason listed that is in the textbook. The textbook gives 3 additional reasons. (E)

11. [Lesson 7]

I. $\int_0^\infty \mathrm{d}x/(1+x) = \ln(1+x)\big|_0^\infty = \infty$, so although it is unusual that $\lim_{x \to \infty} \mu_x = 0$, it is a valid force of mortality. ☑
II. $\int_0^\infty A e^{-Bx} \, \mathrm{d}x = A/B$ which is finite, so it is not a valid force of mortality. ☐
III. $\int_0^B A \, \mathrm{d}x/(B-x) = -A \ln(B-x)\big|_0^B = \infty$, so it is a valid force of mortality. It is a beta. ☑

(B)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1502 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 12-14

12. [Subsection 47.2.4] The two premium increases result in $1.04(1.10)P = 1.144P$ as the current premium level. The following diagram shows the results:

![img-4.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1502-i0-img-4.jpeg)

For CY2, the upper triangle's area is $(1/2)(5/6)(5/6) = 25/72$. The average premium is

$$
\frac{25}{72}P + \frac{47}{72}(1.04P) = 1.026111P
$$

For CY3, the lower triangle's area is $(1/2)(2/3)(2/3) = 2/9$. The average premium is

$$
\frac{2}{9}(1.144P) + \frac{7}{9}(1.04P) = 1.063111P
$$

For CY4, the upper triangle's area is $(1/2)(1/3)(1/3) = 1/18$. The average premium is

$$
\frac{1}{18}(1.04P) + \frac{17}{18}(1.144P) = 1.138222P
$$

The sum of earned premium at current rates for CY2-CY4 is

$$
15,000\left(\frac{1.144}{1.026111}\right) + 20,000\left(\frac{1.144}{1.063111}\right) + 24,000\left(\frac{1.144}{1.138222}\right) = \boxed{62,367} \tag{A}
$$

13. [Lesson 5] Premiums paid are $26(5000) = 130,000$. Benefits received are $200(300) = 60,000$. The death benefit is $100,000 + 130,000 - 60,000 = \boxed{170,000}$. (E)

14. [Lesson 38Notice] that $q_{x+34}$ is not needed since the endowment insurance pays the same benefit regardless of death in year 35. Reserve recursions yield:

$$
(943.51 + P)(1 + i) = 1000
$$

$$
(891.15 + P)(1 + i) - 0.05(1000) = 0.95(943.51)
$$

and rearranging the previous line,

$$
(891.15 + P)(1 + i) = 0.95(943.51) + 50 = 946.3345
$$

We subtract the second from the first.

$$
52.36(1 + i) = 53.6655
$$

$$
1 + i = \frac{53.6655}{52.36} = 1.024933
$$

$$
943.51 + P = \frac{1000}{1.024933} = 975.67
$$

$$
P = 975.67 - 943.51 = 32.16
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1503 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 15-19
1481

Now we go backwards to $_{32}V$.

$$
\begin{array}{l}
(_{32}V + 32.16)(1.024933) - 0.04(1000) = 0.96(891.15) \\
(_{32}V + 32.16)(1.024933) = 0.96(891.15) + 40 = 895.504 \\
_{32}V = \frac{895.504}{1.024933} - 32.16 = \boxed{841.56} \quad \text{(D)}
\end{array}
$$

15. [Lesson 37] Let's calculate the moments of $Z$, a whole life insurance on (80).

$$
\mathbf{E}[Z] = \frac{\bar{a}_{\overline{400}0.05}}{40} = \frac{1 - e^{-2}}{2} = 0.432332
$$

$$
\mathbf{E}[Z^2] = \frac{\bar{a}_{\overline{400}0.10}}{40} = \frac{1 - e^{-4}}{4} = 0.245421
$$

$$
\operatorname{Var}(Z) = 0.245421 - 0.432332^2 = 0.058510
$$

Then by formula (37.1),

$$
\operatorname{Var}(_{30}L \mid T_{50} > 30) = (0.058510) \left(1000 + \frac{20}{0.05}\right)^2 = \boxed{114,679} \quad \text{(B)}
$$

16. [Lesson 15] Let $P$ be the net single premium.

$$
P = \int_{0}^{10} e^{-0.07t} 0.01 \, \mathrm{d}t + P e^{-0.7}
$$

$$
P(1 - e^{-0.7}) = \frac{1}{7}(1 - e^{-0.7})
$$

$$
P = \frac{1}{7} = \boxed{0.142857} \quad \text{(C)}
$$

17. [Lesson 14] We'll use $\mathbf{E}[Z] = {}_{10}E_x \tilde{A}_{x+10}$, and $\mathbf{E}[Z^2]$ can be evaluated by doubling the force of interest.

$$
{}_{10}E_x = e^{-5(0.07) - 5(0.06)} = e^{-0.65}
$$

$$
\tilde{A}_{x+10} = \frac{0.01}{0.01 + 0.04} = 0.2
$$

$$
{}_{10}^2 E_x = e^{-5(0.13) - 5(0.11)} = e^{-1.2}
$$

$$
^2 \tilde{A}_{x+10} = \frac{0.01}{0.01 + 0.08} = \frac{1}{9}
$$

$$
\mathbf{E}[Z] = 0.2 e^{-0.65} = 0.104490
$$

$$
\mathbf{E}[Z^2] = \frac{1}{9} e^{-1.2} = 0.033466
$$

$$
\operatorname{Var}(Z) = 0.033466 - 0.104409^2 = \boxed{0.022565} \quad \text{(D)}
$$

18. [Lesson 66] Since a one-sided interval is requested, we use the $95^{\text{th}}$ percentile of the normal distribution, 1.645, instead of the $97.5^{\text{th}}$ percentile. The expected number of claims needed is $\left(\frac{1.645}{0.1}\right)^2 = 270.6025$, or $\boxed{271}$. (B)

19. [Lesson 20] The key is to extract $A_{x,\frac{1}{20}}$.

$$
\bar{a}_x = \frac{1 - 0.3}{\delta} = \frac{0.7}{\delta}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1504 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 20-22

$$
\bar{a}_{x:\overline{m}} = \frac{1 - 0.5}{\delta} = \frac{0.5}{\delta}
$$

$$
3.435 = _{n|}\bar{a}_{x} = \bar{a}_{x} - \bar{a}_{x:\overline{m}} = \frac{0.7 - 0.5}{\delta} = \frac{0.2}{\delta}
$$

$$
\delta = \frac{0.2}{3.453} = 0.057921
$$

$$
\bar{A}_{x:\overline{m}}^1 = \bar{A}_x - _{n|}\bar{A}_x = 0.3 - 0.2 = 0.1
$$

$$
A_{x:\overline{m}} = \bar{A}_{x:\overline{m}} - \bar{A}_{x:\overline{m}}^1 = 0.5 - 0.1 = 0.4
$$

$$
{}_np_x e^{-n\delta} = 0.4
$$

$$
0.9 e^{-n(0.057921)} = 0.4
$$

$$
0.057921n = -\ln \frac{4}{9} = 0.810930
$$

$$
n = \frac{0.810930}{0.057921} = \boxed{14.00} \quad \text{(B)}
$$

20. [Lesson 16] The value of $Z$ is 0 when $T_x \leq 10$ and then jumps to $1000e^{-10\delta} = e^{-0.3}$ and decreases thereafter. The $95^{\text{th}}$ percentile is therefore attained at the time $t$ such that $\operatorname{Pr}(10 < T_x \leq t) = 0.05$, since the values $Z$ assumes in the range $10 < T_x \leq t$ are higher than any other values $Z$ assumes.

$$
\operatorname{Pr}(T_x < 10) = 1 - e^{-0.05(10)} = 0.393469
$$

$$
\operatorname{Pr}(T_x < t) = 1 - e^{-0.05t}
$$

and we want $\operatorname{Pr}(T_x < t) - \operatorname{Pr}(T_x < 10) = 0.05$, so

$$
1 - e^{-0.05t} = 0.393469 + 0.05 = 0.443469
$$

$$
e^{-0.05t} = 0.556531
$$

and if $T_x = t$, $Z = 1000e^{-0.03t} = 1000(0.556531^{3/5}) = \boxed{703.55}$. (A)

21. [Subsection 64.4.1] Engine failures after time 5 are uniform from time 5 to $\omega$, so we can use the uniform shortcut. According to this shortcut, we take the upper bound of the highest bounded interval for which we have data—here, that is $r$, the censoring point—and multiply by the total number of observations (5) over the number of observations up to that bound (3). However, the data are truncated at 5, so we must subtract 5 from the data, optimize, and then add 5 back at the end.

$$
5 + \frac{5}{3}(r - 5) = 30
$$

$$
r - 5 = 15
$$

$$
r = \boxed{20} \quad \text{(C)}
$$

22. [Lesson 63] Let $x_i$ be the loss amounts for losses with a deductible 1, and $y_i$ the loss amounts for losses with a deductible 5. Notice that the amounts given in the question are payments. They are net of the deductible, which must be added back to obtain the $x_i$ and $y_i$. The $x_i$ are 3, 4, 6, 11, 31, and 61; the $y_i$ are 6, 7, 15, 55.

The likelihood function for deductible 1 is

$$
\frac{f(x_i)}{1 - F(1)} = \frac{\alpha 4^{\alpha} / (4 + x_i)^{\alpha+1}}{(4/5)^{\alpha}} = \frac{\alpha 5^{\alpha}}{(4 + x_i)^{\alpha+1}}
$$

The likelihood function for deductible 5 is

$$
\frac{f(y_i)}{1 - F(5)} = \frac{\alpha 4^{\alpha} / (2 + y_i)^{\alpha+1}}{(4/7)^{\alpha}} = \frac{\alpha 7^{\alpha}}{(2 + y_i)^{\alpha+1}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1505 -->

PRACTICE EXAM 4, SOLUTION TO QUESTION 23
1483

Therefore, the overall likelihood is

$$
L(\alpha) = \frac{\alpha^{10}5^{6\alpha}7^{4\alpha}}{\left(\prod(4 + x_i) \prod(2 + y_i)\right)^{\alpha + 1}}
$$

$$
l(\alpha) = 10 \ln \alpha + \alpha \left(6 \ln 5 + 4 \ln 7 - \ln \left(\prod(4 + x_i) \prod(2 + y_i)\right)\right)
$$

$$
\ln \left(\prod(4 + x_i) \prod(2 + y_i)\right) = \ln(7 \cdot 8 \cdot 10 \cdot 15 \cdot 35 \cdot 65 \cdot 8 \cdot 9 \cdot 17 \cdot 57) = 27.9187
$$

$$
6 \ln 5 + 4 \ln 7 - \ln \left(\prod(4 + x_i) \prod(2 + y_i)\right) = 9.6566 + 7.7836 - 27.9187 = -10.4785
$$

$$
l'(\alpha) = \frac{10}{\alpha} - 10.4785 = 0
$$

$$
\alpha = \frac{10}{10.4785} = 0.9543
$$

$$
\mathbf{E}[X \wedge 10] = \left(\frac{4}{\alpha - 1}\right) \left(1 - \left(\frac{4}{14}\right)^{\alpha - 1}\right) = \boxed{5.16} \quad (\mathbf{C})
$$

23. [Lesson 59] Let's create a table of the first and second moments and the variances of the 3 uniform random variables $\Lambda, A$, and $\Theta$. Note that the expected value is the midrange, the variance is the range squared over 12, and the second moment is the variance plus the mean squared.

|  X | Λ | A | Θ  |
| --- | --- | --- | --- |
|  E[X] = $\frac{a+b}{2}$ | 0.1 | 3.5 | 2,250  |
|  Var(X) = $\frac{(b-a)^2}{12}$ | 0.0012 | 0.75 | 187,500  |
|  E[X²] = Var(X) + E[X]² | 0.0112 | 13 | 5,250,000  |

Now we use the conditional variance formula on aggregate claims $S$.

$$
\mathbf{E}[S] = \mathbf{E}[\Lambda] \mathbf{E}[A] \mathbf{E}[\Theta] = (0.1)(3.5)(2250) = 787.5
$$

$$
\operatorname{Var}(S) = \operatorname{Var}(\mathbf{E}[S|\Lambda, A, \Theta]) + \mathbf{E}[\operatorname{Var}(S|\Lambda, A, \Theta)]
$$

$$
\mathbf{E}[S \mid \Lambda, A, \Theta] = \Lambda A \Theta
$$

$$
\operatorname{Var}(\Lambda A \Theta) = \mathbf{E}[(\Lambda A \Theta)^2] - \mathbf{E}[\Lambda A \Theta]^2
$$

$$
\begin{array}{l}
\mathbf{E}[(\Lambda A \Theta)^2] = \mathbf{E}[\Lambda^2] \mathbf{E}[A^2] \mathbf{E}[\Theta^2] \\
= (0.0112)(13)(5,250,000) = 764,400 \\
\end{array}
$$

$$
\operatorname{Var}(\Lambda A \Theta) = 764,400 - 787.5^2 = 144,243.75
$$

$$
\operatorname{Var}(S|\Lambda, A, \Theta) = \Lambda A (A + 1) \Theta^2
$$

The previous line used the compound Poisson variance formula and the formula for the second moment of a gamma distribution.

$$
\begin{array}{l}
\mathbf{E}[\Lambda A (A + 1) \Theta^2] = \mathbf{E}[\Lambda](\mathbf{E}[A^2] + \mathbf{E}[A]) \mathbf{E}[\Theta^2] \\
= (0.1)(13 + 3.5)(5,250,000) = 8,662,500 \\
\end{array}
$$

$$
\operatorname{Var}(S) = 144,243.75 + 8,662,500 = 8,806,743.75
$$

Now we use the normal approximation. For 100 insureds, the expected value and variance are multiplied by 100.

$$
\begin{array}{l}
1 - \Phi\left(\frac{100,000 - 78,750}{\sqrt{880,674,375}}\right) = 1 - \Phi(0.72) \\
= 1 - 0.7642 = \boxed{0.2358} \quad (\mathbf{C})
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1506 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 24-26

24. [Lesson 49] The expected value of a loss $X$ given that it is less than 2000 is not the same as $\mathbf{E}[X \wedge 2000]$ for two reasons:

1. $\mathbf{E}[X \wedge 2000]$ takes into account all losses including losses above 2000, which it sets equal to 2000. Here, we are asked to ignore losses above 2000.
2. $\mathbf{E}[X \wedge 2000]$ is unconditional. It's the average loss bounded by 2000, averaged over all losses. Here we are asked for a conditional average; we are asked to divide the total of losses below 2000 by the probability of being below 2000.

We can solve this problem directly by calculating

$$
\frac {\int_ {0} ^ {2 0 0 0} x f (x) \mathrm {d} x}{F (2 0 0 0)}
$$

However, it is faster to use $\mathbf{E}[X\wedge 2000]$ from the tables and then make the two adjustments above, so that we calculate

$$
\frac {\mathbf {E} [ X \wedge 2 0 0 0 ] - 2 0 0 0 (1 - F (2 0 0 0))}{F (2 0 0 0)}
$$

$$
\mathbf {E} [ X \wedge 2 0 0 0 ] = \theta \left(1 - e ^ {- x / \theta}\right) = 5 0 0 (1 - e ^ {- 4}) = 5 0 0 (1 - 0. 0 1 8 3 1 5 6) = 4 9 0. 8 4 2 2
$$

To eliminate losses above 2000:

$$
2 0 0 0 (1 - F (2 0 0 0)) = 2 0 0 0 e ^ {- 4} = 2 0 0 0 (0. 0 1 8 3 1 6) = 3 6. 6 3 1 3
$$

$$
4 9 0. 8 4 2 2 - 3 6. 6 3 1 3 = 4 5 4. 2 1 0 9
$$

The answer is

$$
\frac {4 5 4 . 2 1 0 9}{F (2 0 0 0)} = \frac {4 5 4 . 2 1 0 9}{1 - e ^ {- 4}} = \frac {4 5 4 . 2 1 0 9}{0 . 9 8 1 6 8 4} = \boxed {4 6 2. 6 8 5} \quad (\mathbf {B})
$$

25. [Section 1.2] We need $\operatorname{Pr}(X < 1) \leq 0.7$ and $\operatorname{Pr}(X \leq 1) \geq 0.7$. The first condition translates into $\operatorname{Pr}(X = 0) = (1 - q)^2 \leq 0.7$, so $1 - q \leq \sqrt{0.7} = 0.83666$ and $q \geq 0.16334$. The second condition translates into $\operatorname{Pr}(X = 2) = q^2 \leq 0.3$, so $q \leq \sqrt{0.3} = 0.54772$. The range is therefore $[0.16334, 0.54772]$. (B)

26. [Section 42.1] By put-call parity,

$$
4 0 e ^ {- r} - S = 1. 1 2 - 8. 2 5 = - 7. 1 3
$$

$$
5 0 e ^ {- r} - S = 6. 4 7 - 4. 1 5 = 2. 3 2
$$

Subtracting the first from the second

$$
1 0 e ^ {- r} = 7. 1 3 + 2. 3 2 = 9. 4 5
$$

By put-call parity at 45,

$$
4 5 e ^ {- r} - S = P _ {2} - 5. 4 0
$$

$$
5 e ^ {- r} + (4 0 e ^ {- r} - S) = P _ {2} - 5. 4 0
$$

$$
\frac {9 . 4 5}{2} + (- 7. 1 3) = P _ {2} - 5. 4 0
$$

$$
P _ {2} = \frac {9 . 4 5}{2} - 7. 1 3 + 5. 4 0 = \boxed {2. 9 9 5} \quad (\mathbf {C})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1507 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 27-29
1485

27. [Section 46.2] The volume-weighted average from development year 0 to development year 1 is

$$
\frac {5,200 + 6,400 + 7,500 + 9,600}{1,400 + 2,200 + 2,500 + 3,200} = 3.08602
$$

The volume-weighted average from development year 1 to development year 2 is

$$
\frac {7,800 + 9,500 + 12,600}{5,200 + 6,400 + 7,500} = 1.56545
$$

The volume-weighted average from development year 2 to development year 3 is

$$
\frac {9,800 + 11,500}{7,800 + 9,500} = 1.23121
$$

The developed losses for AY4 are 12,600(1.23121) = 15,513. The developed losses for AY5 are 9,600(1.56545)(1.23121) = 18,503. The developed losses for AY6 are 3,800(3.08602)(1.56545)(1.23121) = 22,602. Summing these up and subtracting cumulative loss payments, the reserve is

$$
15,513 + 18,503 + 22,602 - 12,600 - 9,600 - 3,800 = 30,619 \quad (\mathbf{E})
$$

28. [Lesson 11]

$$
\begin{array}{l}
{}_{0.3} q _ {x + 0.2} = \frac {0.3 q _ {x}}{1 - 0.2 q _ {x}} = 0.1 \\
0.3 q _ {x} = 0.1 - 0.02 q _ {x} \\
q _ {x} = \frac {10}{32} \\
{ } _ {s} q _ { x + 0.5} = \frac {s q _ { x }}{1 - 0.5 q _ { x } } = 0.1 \\
\frac {s (10 / 32)}{1 - 5 / 32} = 0.1 \\
\frac {10 s}{27} = 0.1 \\
s = \boxed {0.27} \quad (\mathbf{B})
\end{array}
$$

29. [Lesson 66] The formula is 1082.41(1 + CVₛ²) = 1082.41{ (E[X²]/E(X)²) }. Unfortunately, the formulas in the Appendix for the limited moments of a single parameter Pareto don't work when α ≤ k (for the kᵗʰ moment), so we'll have to calculate the moments directly:

$$
\begin{array}{l}
\mathbf {E} [ X \wedge 10,000 ] = \int_ {0} ^ {10,000} S (x) \mathrm {d} x \\
= \int_ {0} ^ {1000} 1 \mathrm {d} x + \int_ {1000} ^ {10,000} \frac {1000 \mathrm {d} x}{x} \\
= 1000 + 1000 (\ln 10,000 - \ln 1000) = 3302.585 \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf {E} \left[ (X \wedge 10,000) ^ {2} \right] = \int_ {1000} ^ {10,000} x ^ {2} f (x) d x + 10,000 ^ {2} (1 - F (10,000)) \\
= \int_ {1000} ^ {10,000} 1000 \mathrm {d} x + 10 ^ {8} \left(\frac {1}{10}\right) \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1508 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 30-32

$$
= 9 \left(10^{6}\right) + 10^{7} = 19,000,000
$$

$$
1082.41 \left\lfloor \frac{\mathbf{E} \left[ X^{2} \right]}{\mathbf{E} [X]^{2}} \right\rfloor = 1082.41 \left(\frac{19,000,000}{3302.585^{2}}\right) = \boxed{1885.547} \quad (\mathbf{B})
$$

30. [Lesson 34] We use the prospective method.

$$
A_{40:201}^{1} = A_{40} - 20 E_{40} A_{60} = 0.22 - 0.4(0.3) = 0.10
$$

$$
\begin{aligned}
\bar{a}_{40:101} &amp;= \bar{a}_{40} - 10 E_{40} \bar{a}_{50} \\
&amp;= \frac{1 - A_{40}}{d} - 10 E_{40} \left(\frac{1 - A_{50}}{d}\right) \\
&amp;= \frac{1 - 0.22}{0.04} - 0.64 \left(\frac{1 - 0.26}{0.04}\right) = 7.66 \\
P &amp;= \frac{0.1}{7.66} = 0.013055 \\
15 E_{45} &amp;= \frac{20 E_{40}}{5 E_{40}} = \frac{0.4}{0.8} = 0.5 \\
5 E_{45} &amp;= \frac{10 E_{40}}{5 E_{40}} = \frac{0.64}{0.8} = 0.8 \\
A_{45:151}^{1} &amp;= A_{45} - 15 E_{45} A_{60} = 0.24 - (0.5)(0.3) = 0.09 \\
\bar{a}_{45:51} &amp;= \frac{1 - A_{45}}{d} - 5 E_{45} \left(\frac{1 - A_{50}}{d}\right) \\
&amp;= \frac{1 - 0.24}{0.04} - (0.8) \left(\frac{1 - 0.26}{0.04}\right) = 4.2 \\
5 V &amp;= A_{45:151}^{1} - P \bar{a}_{45:51} \\
&amp;= 0.09 - (0.013055)(4.2) = \boxed{0.03517} \quad (\mathbf{D})
\end{aligned}
$$

31. [Section 46.2] We back out the paid amount from the loss development factors. Let $P_{i}$ be paid-to-date for AYi.

$$
7,500 = P_{1} + 0.7(10,000) \left(1 - \frac{1}{1.050}\right) = P_{1} + 333
$$

$$
P_{1} = 7,500 - 133 = 7,167
$$

$$
f_{2} = 1.050(1.265) = 1.32825
$$

$$
9,200 = P_{2} + 0.7(11,000) \left(1 - \frac{1}{1.32825}\right) = P_{2} + 1,903
$$

$$
P_{2} = 9,200 - 1,903 = 7,297
$$

$$
f_{3} = 1.32825(1.420) = 1.88612
$$

$$
10,400 = P_{3} + 0.7(12,000) \left(1 - \frac{1}{1.88612}\right) = P_{3} + 3,946
$$

$$
P_{3} = 6,454
$$

Total amount paid is $7,167 + 7,297 + 6,454 = \boxed{20,918}$. (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1509 -->

PRACTICE EXAM 4, SOLUTIONS TO QUESTIONS 33-34

32. [Lesson 25] We'll need  $_8E_{52}$  and  $_2E_{[50]}$ .

$$
\begin{array}{l} { } _ { 8 } E _ { 5 2 } = \frac { l _ { 6 0 } / l _ { 5 2 } } { ( 1 + i ) ^ { 8 } } = \frac { 9 6 , 6 3 4 . 1 0 / 9 8 , 5 7 6 . 4 0 } { 1 . 0 5 ^ { 8 } } = 0 . 6 6 5 1 9 \\ { } _ { 2 } E _ { [ 5 0 ] } = \frac { ( 1 - 3 q _ { 5 0 } ) ( 1 - 2 q _ { 5 1 } ) } { ( 1 + i ) ^ { 2 } } = \frac { ( 1 - 3 ( 0 . 0 0 1 2 1 ) ) ( 1 - 2 ( 0 . 0 0 1 3 3 ) ) } { 1 . 0 5 ^ { 2 } } = 0 . 9 0 1 3 3 \\ \end{array}
$$

The net single premium of the deferred annuity is

$$
{ } _ { 1 0 ] } \bar { a } _ { 5 0 } = { } _ { 2 } E _ { [ 5 0 ] } \bar { a } _ { 8 } E _ { 5 2 } \bar { a } _ { 6 0 } = ( 0 . 9 0 1 3 3 ) ( 0 . 6 6 5 1 9 ) ( 1 4 . 9 0 4 1 ) = 8 . 9 3 5 9
$$

The 10-year temporary life annuity—due of 1 per year for premiums is calculated as

$$
\begin{array}{l} \bar {a} _ {[ 5 0 ]: \overline {{1 0}} ]} = 1 + \frac {1 - 3 (0 . 0 0 1 2 1)}{1 . 0 4} + _ {2} E _ {[ 5 0 ]} (\bar {a} _ {5 2} - _ {8} E _ {5 2} \bar {a} _ {6 0}) \\ = 1 + 0. 9 4 8 9 2 + 0. 9 0 1 3 3 (1 6. 6 6 0 6 - 0. 6 6 5 1 9 (1 4. 9 0 4 1)) = 8. 0 2 9 8 \\ \end{array}
$$

The premium is  $8.9359 / 8.0298 = \boxed{1.1128}$ . (A)

33. [Lesson 48] Policies are sold on the average in the middle of the calendar year and losses on them occur on the average 6 months after they are sold, so each policy year's losses are trended starting on  $1/1$  of the next year. The rate filing's policies will have accidents on the average 1 year after the effective date, or  $7/1/CY6$ . So PY1 losses are trended from  $1/1/CY2$  to  $7/1/CY6$  or for 4.5 years, PY2 losses for 3.5 years, PY3 losses for 2.5 years.

$$
2 0 0 0 (1. 0 4 ^ {4. 5}) + 2 5 0 0 (1. 0 4 ^ {3. 5}) + 2 3 0 0 (1. 0 4 ^ {2. 5}) = \boxed {7 7 9 1} \quad (\mathbf {D})
$$

34. [Lesson 53] Adding a constant to  $X$  adds the same constant to  $\mathbf{E}[X]$  and doesn't affect the variance, so (A) is true.

Multiplying  $X$  by  $\lambda$  multiplies both the mean and the standard deviation by  $\lambda$ , so (B) is true.

Expectation is subadditive; in fact, it is additive:  $\mathbf{E}[X + Y] = \mathbf{E}[X] + \mathbf{E}[Y]$ . For variance, the rule is  $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\operatorname{Cov}(X,Y)$ . However,

$$
\operatorname {C o v} (X, Y) = \operatorname {C o r r} (X, Y) \sqrt {\operatorname {V a r} (X) \operatorname {V a r} (Y)} \leq \sqrt {\operatorname {V a r} (X) \operatorname {V a r} (Y)}
$$

since correlation is no greater than 1, so

$$
\begin{array}{l} \operatorname {V a r} (X + Y) = \operatorname {V a r} (X) + \operatorname {V a r} (Y) + 2 \operatorname {C o v} (X, Y) \\ \leq \operatorname {V a r} (X) + \operatorname {V a r} (Y) + 2 \sqrt {\operatorname {V a r} (X) \operatorname {V a r} (Y)} \\ = \left(\sqrt {\operatorname {V a r} (X)} + \sqrt {\operatorname {V a r} (Y)}\right) ^ {2} \\ \end{array}
$$

and taking square roots demonstrates that standard deviation is subadditive, making the sum of expectation and standard deviation subadditive and (C) is true.

A constant  $Y$  has variance zero. But one could create a variable  $X < Y$  with lots of variance and an expectation just a little below  $Y$ 's, so this risk measure is not monotonic and (D) is false.

![img-5.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1509-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1510 -->

PRACTICE EXAM 5, SOLUTION TO QUESTION 1

# Answer Key for Practice Exam 5

|  1 | E  |
| --- | --- |
|  2 | D  |
|  3 | A  |
|  4 | D  |
|  5 | C  |
|  6 | C  |
|  7 | C  |
|  8 | A  |
|  9 | E  |
|  10 | D  |
|  11 | D  |
|  12 | A  |
|  13 | A  |
|  14 | D  |
|  15 | B  |
|  16 | D  |
|  17 | C  |
|  18 | E  |
|  19 | B  |
|  20 | A  |
|  21 | B  |
|  22 | B  |
|  23 | D  |
|  24 | D  |
|  25 | C  |
|  26 | A  |
|  27 | C  |
|  28 | B  |
|  29 | D  |
|  30 | B  |

# Practice Exam 5

1. [Lesson 63] Let $p$ be the probability of $N$ claims in the range (1000, 5000) and $4N$ claims out of the range. To maximize the likelihood of $N$ claims in this range and $4N$ claims, maximize

$$
L(p) = p^{N}(1 - p)^{4N}
$$

As usual, maximum likelihood matches $p$ with the observed proportion, or 0.2, but if you want to see the steps:

$$
l(p) = N \ln p + 4N \ln(1 - p)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}p} = \frac{N}{p} - \frac{4N}{1 - p} = 0
$$

$$
p = 0.2
$$

$$
F(5000) - F(1000) = 0.2
$$

$$
\frac{\theta}{\theta + 1000} - \frac{\theta}{\theta + 5000} = 0.2
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1511 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 2-5
1489

Multiplying through by $(\theta + 1000)(\theta + 5000)$

$$
\begin{array}{l}
\theta^{2} + 5000\theta - \theta^{2} - 1000\theta = 0.2(\theta^{2} + 6000\theta + 5,000,000) \\
0.2\theta^{2} - 2800\theta + 1,000,000 = 0 \\
\theta = 13,633.25 \text{ or } 366.75 \\
\end{array}
$$

Since we are given $\theta < 5000$, we use the solution 366.75. Then

$$
F(1000) = 1 - \frac{366.75}{1366.75} = \boxed{0.7317} \quad \text{(E)}
$$

2. [Lesson 63] The likelihood of number of claims is $e^{-\theta}(\theta^{n_i} / n_i!)$ and the likelihood of claim sizes is $e^{-x_i / 3\theta} / (3\theta)$, so after dropping constants, the likelihood is

$$
\begin{array}{l}
L(\theta) = e^{-5\theta} \theta^{1+1+2} \frac{e^{-(2+3+1+2)/3\theta}}{\theta^{4}} \\
l(\theta) = -5\theta - \frac{8}{3\theta} \\
\frac{\mathrm{d}l}{\mathrm{d}\theta} = -5 + \frac{8}{3\theta^{2}} = 0 \\
\theta^{2} = \frac{8}{15} \\
\theta = \boxed{0.7303} \quad \text{(D)} \\
\end{array}
$$

3. [Lesson 25] Let ${}_{0}L$ be the future loss at issue and $G$ the gross premium.

$$
\begin{array}{l}
{}_0L = 1000A_{65} - G\bar{a}_{65} \\
-20 = 354.77 - G(13.5498) \\
G = \frac{354.77 + 20}{13.5498} = \boxed{27.6587} \quad \text{(A)} \\
\end{array}
$$

4. [Lesson 62] It's easiest to calculate this directly: calculate 1 times probability of aggregate claims of 7, plus 2 times the probability of aggregate claims of 8, plus 3 times the probability of aggregate claims of 9. Three claims are needed for any reinsurance payment, and the probability of 3 claims is $0.2^3 = 0.008$, which we'll multiply at the end. Aggregate claims of 7 can be obtained by two 3's and one 1: $3(0.1)^2(0.5) = 0.015$ or by two 2's and one 3: $3(0.2)^2(0.1) = 0.012$. Aggregate claims of 8 can be obtained by two 3's and one 2: $3(0.1)^2(0.2) = 0.006$. Aggregate claims of 9 can be obtained by three 3's: $(0.1)^3 = 0.001$. The answer is:

$$
0.008\left((0.015 + 0.012) + 2(0.006) + 3(0.001)\right) = 0.008(0.042) = \boxed{0.000336} \quad \text{(D)}
$$

5. [Lesson 17]

$$
A_{40:\overline{101}}^1 = A_{40:\overline{101}} - {}_{10}E_{40} = 0.61494 - 0.60920 = 0.00574
$$

We add on ${}_{10}E_{40}(q_{50}/1.05 + p_{50}/1.05^2)$ to get the answer.

$$
A_{40:\overline{121}} = 0.00574 + (0.60920) \left(\frac{0.00121}{1.06} + \frac{0.99879}{1.06^2}\right) = 0.54797
$$

The answer is $1000(0.54797) = \boxed{547.97}$. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1512 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 6-9

6. [Lesson 49] For a two-parameter Pareto,

$$
\begin{array}{l}
\mathbf{E}[X \wedge \theta] = \frac{\theta}{\alpha - 1} \left(1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha - 1}\right) \\
= \theta \left(\frac{x}{x + \theta}\right)
\end{array}
$$

when $\alpha = 2$. We're given

$$
\begin{array}{l}
\theta \left(\frac{10,000}{10,000 + \theta}\right) = \frac{3}{4} \theta \left(\frac{20,000}{20,000 + \theta}\right) \\
\frac{1}{1 + \theta'} = \frac{6}{8 + 4\theta'}
\end{array}
$$

where $\theta' = \theta / 10,000$ and we divided numerator and denominator by 10,000 to make the numbers easier to handle. Then cross multiplying

$$
\begin{array}{l}
6 + 6\theta' = 8 + 4\theta' \\
2\theta' = 2 \\
\theta' = 1
\end{array}
$$

so $\theta = \boxed{10,000}$. (C)

7. [Section 42.1] By put-call parity,

$$
\begin{array}{l}
Ke^{-rt} - S = P(K) - C(K) \\
Ke^{-0.07/4} - 42 = 6.21 - 3.99 = 2.22 \\
Ke^{-0.0175} = 42 + 2.22 = 44.22 \\
K = 44.22e^{0.0175} = \boxed{45.00} \tag{C}
\end{array}
$$

8. [Section 38.3] The net premium is

$$
\frac{100,000dA_{35.55}}{1 - A_{35.55}} = \frac{3000(0.45)}{1.03(1 - 0.45)} = 2383.1
$$

so the gross premium is $2383.1 + 211.0 = 2594.1$. We do a recursion on expenses:

$$
\begin{array}{l}
{}_{11}V^{e} = \frac{({}_{10}V^{e} + P^{e} - e)(1 + i)}{P_{45}} \\
= \frac{\left(-542.67 + 211 - 0.05(2594.1)\right)(1.03)}{0.98} = \boxed{-484.91} \tag{A}
\end{array}
$$

9. [Section 56.2] First let's calculate $a$ and $b$.

$$
\begin{array}{l}
\frac{0.0525}{0.05} = 1.05 = a + \frac{b}{2} \\
\frac{0.05075}{0.0525} = 0.96667 = a + \frac{b}{3} \\
\frac{b}{6} = 0.083333 \\
b = 0.5 \\
a = 1.05 - \frac{0.5}{2} = 0.8
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1513 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 10-13

Then $\beta = 0.8 / (1 - 0.8) = 4$ and $r = 1 + 0.5 / 0.8 = 1.625$. And for the underlying $(a, b, 0)$ distribution, $p_0 = 1 / 1.625^4 = 0.073143$, while $p_1 = (0.5 + 0.8)(0.073143) = 0.095086$. Then

$$
1 - p _ {0} ^ {M} = (1 - p _ {0}) \frac {p _ {1} ^ {M}}{p _ {1}} = 0.487378
$$

so $p_0^M = \boxed{0.512622}$. (E)

10. [Lesson 11] The probability of one probe surviving $2\frac{1}{3}$ years is linearly interpolated between 0.8 and 0.5, $0.8 - \left(\frac{1}{3}\right)(0.8 - 0.5) = 0.7$. The probability of at least two surviving is the probability of exactly two surviving (and there are three ways to choose 2 out of 3) or three surviving, or

$$
3 (0.7^2) (0.3) + 0.7^3 = \boxed{0.784} \quad (\mathbf{D})
$$

11. [Lesson 29] First let's determine $G$, the gross premium.

$$
\begin{array}{l}
G \bar{a}_{45} = 1000 A_{45} + (0.74 + 0.06 \bar{a}_{45}) G + 46 + 4 \bar{a}_{45} \\
G = \frac{1000 A_{45} + 46 + 4 \bar{a}_{45}}{0.94 \bar{a}_{45} - 0.74} \\
= \frac{151.61 + 46 + 4(17.8162)}{0.94(17.8162) - 0.74} = 16.7971 \\
\end{array}
$$

The future loss at issue is

$$
\begin{array}{l}
{}_0 L = 1000 v^{T_{45}} + 0.74 G + 0.06 G \bar{a}_{\overline{T_{45}}} + 46 + 4 \bar{a}_{\overline{T_{45}}} - G \bar{a}_{\overline{T_{45}}} \\
= 58.42984 + 1000 v^{T_{45}} - 11.78926 \bar{a}_{\overline{T_{45}}} \\
= 58.49984 + 1000 v^{T_{45}} - 11.78926 \left(\frac{1 - v^{T_{45}}}{0.05 / 1.05}\right) \\
= 1247.57 v^{T_{45}} - 189.14 \\
\end{array}
$$

Setting this equal to 0, we get $v^{T_{45}} = 0.15161$, or $T_{45} = -\ln 0.15161 / \ln 1.05 = 38.66$. Since benefits are paid at the end of the year, the loss will be nonnegative only if $T_{45} \leq \boxed{38}$. (D)

12. [Lesson 42] By put-call parity,

$$
P - C = \underbrace{K e^{-rt}}_{\text{Bond}} - \underbrace{S}_{\text{Stock}}
$$

Thus $Ke^{-rt}$ is the amount lent for a portfolio of a long put and a short call; $Ke^{-rt}$ is $B_{\mathrm{put}} - B_{\mathrm{call}}$, where $B$ is the amount lent. We are given that the replicating portfolio for the call borrows 22, or $B_{\mathrm{call}} = -22$. This means that $B_{\mathrm{put}}$ can be derived from

$$
\begin{array}{l}
Ke^{-rt} = B_{\mathrm{put}} - B_{\mathrm{call}} = B_{\mathrm{put}} + 22 \\
40 e^{-0.05(0.5)} = B_{\mathrm{put}} + 22 \\
B_{\mathrm{put}} = 40 e^{-0.025} - 22 = 39.0124 - 22 = \boxed{17.0124} \quad (\mathbf{A}) \\
\end{array}
$$

13. [Lesson 68] The number of expected claims for full credibility is

$$
\lambda_F = \left(\frac{1.96}{0.04}\right)^2 (1 + 1.4^2) = (2401)(2.96) = 7106.96
$$

and for $90\%$ credibility, this is multiplied by $0.9^2$ to obtain $\boxed{5756.64}$. (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1514 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 14-16

14. [Lesson 27]

$$
\begin{array}{l}
\bar{a}_{60:\overline{10}]} = 7.9555 \\
{}_{10;\overline{a}_{60}} = {}_{10}E_{60} \bar{a}_{70} \\
= (0.57864)(12.0083) = 6.94848 \\
{}_{10;\overline{a}_{60}^{(12)}} = \alpha(12)_{10} \bar{a}_{60} - \beta(12)_{10}E_{60} \\
= 1.00020(6.94848) - 0.46651(0.57854) = 6.6800 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{60:\overline{10}]}^{(2)} = \alpha(2) \bar{a}_{60:\overline{10}]} - \beta(2)(1 - {}_{10}E_{60}) \\
= 1.00015(7.9555) - 0.25617(1 - 0.57864) = 7.8489 \\
P = \frac{66.800}{7.8489} = \boxed{8.5108} \quad \text{(D)}
\end{array}
$$

15. [Lesson 37] We'll use formula (37.4). Note that $i$ at twice the force of interest is $1.04^2 - 1 = 0.0816$.

$$
A_{35} = \frac{a_{\overline{50} \overline{1}}}{60} = \frac{1 - 1/1.04^{60}}{2.4} = 0.377058
$$

$$
A_{65} = \frac{a_{\overline{30} \overline{1}}}{30} = \frac{1 - 1/1.04^{30}}{1.2} = 0.576401
$$

$$
{}^2 A_{65} = \frac{a_{\overline{30} \overline{1}} 0.0816}{30} = \frac{1 - 1/1.04^{60}}{30(0.0816)} = 0.369665
$$

$$
\operatorname{Var}(_{30}L \mid K_{35} \geq 30) = \frac{0.369665 - 0.576401^2}{(1 - 0.377058)^2} = \boxed{0.096446} \quad \text{(B)}
$$

16. [Lesson 61] Let $X$ be the number of inches of snow per snowstorm. Then

$$
\mathbf{E}[X] = 0.2 + 2(0.3) + 3(0.2) + 4(0.1) + 5(0.1) + 6(0.1) = 2.9
$$

The average number of snowstorms is $(8)(0.5) = 4$. The average amount of snow is $4(2.9) = 11.6$. We need the probabilities of 0, 1, 2, and 3 inches of snow. We will calculate them directly, although the recursive formula could also be used. First we calculate the binomial probabilities for the number of snowstorms.

$$
p_0 = 0.5^8
$$

$$
p_1 = \binom{8}{1} (0.5^8) = 8(0.5^8)
$$

$$
p_2 = \binom{8}{2} (0.5^8) = 28(0.5^8)
$$

$$
p_3 = \binom{8}{3} (0.5^8) = 56(0.5^8)
$$

Then for the aggregate distribution, number of inches of snow,

$$
g_0 = 0.5^8 = 0.00390625
$$

$$
g_1 = 8(0.5^8)(0.2) = 0.00625
$$

$$
g_2 = 0.5^8 \left((28)(0.2^2) + 8(0.3)\right) = 0.01375
$$

$$
g_3 = 0.5^8 \left((56)(0.2^3) + 28(2)(0.3)(0.2) + 8(0.2)\right) = 0.021125
$$

The probability of 4 or more inches is $1 - g_0 - g_1 - g_2 - g_3 = 0.95496875$. The expected amount of snow that falls if we ignore years with less than 4 inches is

$$
11.6 - 0.00625 - 0.01375(2) - 0.021125(3) = 11.502875
$$

The expected amount of snow conditioned on 4 inches or more is the quotient, or $\frac{11.502875}{0.95496875} = \boxed{12.0453}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1515 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 17-20

17. [Lesson 53] Since $\mathrm{TVaR}_p(X) - \mathrm{VaR}_p(X) = \theta$ for an exponential, we have $\theta = 750$. For an exponential, the $100p^{\mathrm{th}}$ percentile is $-\theta \ln (1 - p)$, so

$$
\begin{array}{l}
-750 \ln (1 - p) = 2630 \\
\ln (1 - p) = -2630 / 750 = -3.5067 \\
1 - p = e^{-3.5067} = 0.03 \\
p = \boxed{0.97} \quad \text{(C)}
\end{array}
$$

18. [Lesson 59] The normal approximation is

$$
1 - \Phi \left(\frac{2000 - 1207}{\sqrt{2,822,400}}\right) = 1 - \Phi (0.4720) = 0.3185
$$

For the lognormal approximation, we match the moments.

$$
\begin{array}{l}
\mu + 0.5 \sigma^2 = \ln 1207 = 7.09589 \\
2\mu + 2\sigma^2 = \ln (2,822,400 + 1207^2) = 15.2214 \\
\sigma^2 = 15.2214 - 2(7.09589) = 1.0296 \\
\mu = 7.09589 - 0.5(1.0296) = 6.58107 \\
Y = 1 - \Phi \left(\frac{\ln 2000 - 6.58107}{\sqrt{1.0296}}\right) = 1 - \Phi (1.0050) = 0.1574 \\
\end{array}
$$

The $|Y - X| = \boxed{0.1610}$. (E)

19. [Lessons 15 and 18] Let $Z_{1}$ be the present value random variable for 1 unit of insurance for age 40 and $Z_{2}$ for age 50. Let $Z$ be the aggregate random variable for 1000 on all 100 lives.

Note that $\frac{2}{3}i = 1.05^2 - 1 = 0.1025$, so $\frac{2}{3}i/2\delta = 0.1025/2\ln 1.05 = 1.0504$.

$$
\begin{array}{l}
\bar{A}_{40} = \frac{i}{\delta} A_{40} = 1.0248 (0.12106) = 0.12406 \\
^2\bar{A}_{40} = \frac{^2i}{2\delta^2} A_{40} = 1.0504 (0.02347) = 0.02465 \\
\mathrm{Var}(Z_{1}) = 0.024650 - 0.12406^2 = 0.00926 \\
\bar{A}_{50} = 1.0248 (0.18931) = 0.19400 \\
^2\bar{A}_{50} = 1.0504 (0.05108) = 0.05366 \\
\mathrm{Var}(Z_{2}) = 0.05366 - 0.19400^2 = 0.01602 \\
\mathbf{E}[Z] = 60,000 (0.12406) + 40,000 (0.19400) = 15,204 \\
\mathrm{Var}(Z) = 1000^2 (60(0.00926) + 40(0.01602)) = 1,196,405 \\
\end{array}
$$

The fund needed is $15,204 + 1.645\sqrt{1,196,405} = \boxed{17,003}$. (B)

20. [Lesson 37] The easiest way to do this question is to use the conditional variance formula, equation (4.1). Assuming $K_{38} \geq 9$, let $I$ be the indicator of whether $K_{38} \geq 10$. Then

$$
\mathrm{Var}(9L \mid K_{38} \geq 9) = \mathbf{E}[\mathrm{Var}(9L \mid I)] + \mathrm{Var}(\mathbf{E}[9L \mid I])
$$

The variance of $9L$ given that $K_{38} = 9$ (so that the present value of the benefit at time 9 is fixed) is 0, whereas if you are given that $K_{38} \geq 10$, then the only difference between $9L$ and $10L$ is that $9L$ is discounted for one additional year, so

$$
\mathrm{Var}(9L \mid K_{38} \geq 10) = v^2 \mathrm{Var}(10L \mid K_{38} \geq 10) = \frac{1,107,444}{1.05^2} = 1,004,484
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1516 -->

PRACTICE EXAM 5, SOLUTION TO QUESTION 21

It follows that

$$
\mathbf {E} \left[ \operatorname {V a r} (9 L \mid I) \right] = 0. 0 0 4 (0) + 0. 9 9 6 (1, 0 0 4, 4 8 4) = 1, 0 0 0, 4 6 6
$$

For calculating  $\operatorname{Var}(\mathbf{E}[9L\mid I])$  term, the gross premium and expenses at time 9 can be ignored, since they are constant and adding a constant does not affect variance. Ignoring those items, the expected value of  $9L$  is  $10,000 / 1.05$  if  $K_{38} = 9$ . Otherwise, it is  $\mathbf{E}[10L\mid K_{38}\geq 10]$  discounted for one year, or  $1070.5 / 1.05$ . The variance of these expected values, by the Bernoulli shortcut, is

$$
\operatorname {V a r} (\mathbf {E} [ 9 L \mid I ]) = (0. 0 0 4) (0. 9 9 6) \left(\frac {1 0 , 0 0 0 - 1 0 7 0 . 5}{1 . 0 5}\right) ^ {2} = 2 8 8, 1 3 4
$$

Therefore,  $\operatorname{Var}(9L \mid K_{38} \geq 9) = 1,004,466 + 288,134 = \boxed{1,288,600}$ .

Another way to do the question is to calculate first and second moments. We'll use equation (37.7). We'll use recursion to go from  $A_{48:5\overline{0}1}$  to  $A_{47:5\overline{1}1}$  and  $^2 A_{48:5\overline{0}1}$  to  $^2 A_{47:5\overline{1}1}$ . Let's back out  $A_{48:5\overline{0}1}$  from  $\mathbf{E}[10L \mid K_{38} \geq 10]$ .

$$
\begin{array}{l} \mathbf {E} [ 1 0 L \mid K _ {3 8} \geq 1 0 ] = 1 0, 0 0 0 A _ {4 8: 5 \overline {{0}}} + (0. 0 3 (2 5 0) + 1 0) \tilde {a} _ {4 8: 5 \overline {{0}}} - 2 5 0 \tilde {a} _ {4 8: 5 \overline {{0}}} \\ = 1 0, 0 0 0 A _ {4 8: 5 \overline {{0}}} - 2 3 2. 5 \left(\frac {1 - A _ {4 8 : 5 \overline {{0}}}}{0 . 0 5 / 1 . 0 5}\right) \\ 1 0 7 0. 5 = 1 4, 8 8 2. 5 A _ {4 8: 5 \overline {{0}}} - 4 8 8 2. 5 \\ A _ {4 8: 5 \overline {{0}}} = \frac {5 9 5 3}{1 4 , 8 8 2 . 5} = 0. 4 \\ \end{array}
$$

Now let's back out  $^2 A_{48:5\overline{0}1}$  from  $\operatorname{Var}(10L \mid K_{38} \geq 10)$ .

$$
\begin{array}{l} \operatorname {V a r} \left(1 0 L \mid K _ {3 8} \geq 1 0\right) = \left(^ {2} A _ {4 8: 5 \overline {{0}}} - \left(A _ {4 8: 5 \overline {{0}}}\right) ^ {2}\right) \left(b + \frac {P - E}{d}\right) ^ {2} \\ 1, 1 0 7, 4 4 4 = \left(^ {2} A _ {4 8: 5 \overline {{0}}} - 0. 4 ^ {2}\right) \left(1 0, 0 0 0 + 2 3 2. 5 (2 1)\right) ^ {2} \\ ^ {2} A _ {4 8: 5 \overline {{0}}} - 0. 4 ^ {2} = \frac {1 , 1 0 7 , 4 4 4}{1 4 , 8 8 2 . 5 ^ {2}} = 0. 0 0 5 \\ ^ {2} A _ {4 8: 5 \overline {{0}}} = 0. 1 6 5 \\ \end{array}
$$

Now for recursions. At twice the force of interest,  $v^2$  is used instead of  $v$ .

$$
\begin{array}{l} A _ {4 7: 5 \overline {{1}} 1} = v \left(q _ {4 7} + p _ {4 7} A _ {4 8: 5 \overline {{0}}}\right) \\ = \frac {0 . 0 0 4 + 0 . 9 9 6 (0 . 4)}{1 . 0 5} = 0. 3 8 3 2 3 8 1 \\ \end{array}
$$

$$
{ } ^ { 2 } A _ { 4 7 : 5 \overline { { 1 } } } = \frac { 0 . 0 0 4 + 0 . 9 9 6 ( 0 . 1 6 5 ) } { 1 . 0 5 ^ { 2 } } = 0 . 1 5 2 6 8 9 3
$$

$$
\operatorname {V a r} (9 L \mid K _ {3 8} \geq 9) = (0. 1 5 2 6 8 9 3 - 0. 3 8 3 2 3 8 1 ^ {2}) (1 0, 0 0 0 + 2 3 2. 5 (2 1)) ^ {2} = \boxed {1, 2 8 8, 6 0 0} \tag {A}
$$

21. [Lesson 31] Let  $G$  be the gross premium.

$$
\begin{array}{l} \operatorname {V a r} (0 L) = \operatorname {V a r} (v ^ {T _ {6 0}}) \left(1 0 0 0 + \frac {G}{\delta}\right) ^ {2} \\ \tilde {A} _ {6 0} = \frac {\mu}{\mu + \delta} = \frac {1}{6} = 0. 1 6 6 6 6 7 \\ ^ {2} \tilde {A} _ {6 0} = \frac {\mu}{\mu + 2 \delta} = \frac {1}{1 1} = 0. 0 9 0 9 0 9 \\ \operatorname {V a r} \left(v ^ {T _ {6 0}}\right) = 0. 0 9 0 9 0 9 - 0. 1 6 6 6 6 7 ^ {2} = 0. 0 6 3 1 3 1 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1517 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 22-26
1495

$$
\begin{array}{l}
100,000 = (0.063131)(1000 + 20G)^2 \\
1000 + 20G = \sqrt{\frac{100,000}{0.063131}} = 1258.57 \\
G = \frac{258.57}{20} = \boxed{12,93} \quad \text{(B)}
\end{array}
$$

22. [Lesson 66] Equating the means

$$
\begin{array}{l}
\frac{1000\alpha}{\alpha - 1} = 1200 \\
1.2\alpha - 1.2 = \alpha \\
0.2\alpha = 1.2 \\
\alpha = 6
\end{array}
$$

For an exponential random variable $X$ with mean $\theta$, the coefficient of variation of severity is

$$
\frac{\operatorname{Var}(X)}{\operatorname{E}[X]^2} = \frac{\theta^2}{\theta^2} = 1
$$

For a single-parameter Pareto,

$$
1 + \mathrm{CV}_s^2 = \frac{\alpha \theta^2 / (\alpha - 2)}{\left(\alpha \theta / (\alpha - 1)\right)^2} = \frac{(\alpha - 1)^2}{\alpha (\alpha - 2)}
$$

which is $\frac{5^2}{(6)(4)} = \frac{25}{24}$ in our case. So if 1600 claims are needed under the exponential, then $n_0 = 800$ and $800(25/24) = 833\frac{1}{2}$ claims are needed under the Pareto. (B)

23. [Subsection 64.3.3] This question can be done easily with the Weibull shortcut. There are six uncensored claims. We sum up the fourth powers of the losses or, for censored claims, the policy limits, minus the fourth powers of the truncation points for the three truncated claims. We divide by the number of uncensored claims. Then we take the fourth root.

$$
\begin{array}{l}
\hat{\theta} = \sqrt[4]{\frac{200^4 + 300^4 + 500^4 + 2(1000^4) + 1200^4 + 1300^4 + 1500^4 - 3(1000^4)}{6}} \\
= \sqrt[4]{1,510,733 \times 10^6} = \boxed{1109} \quad \text{(D)}
\end{array}
$$

24. [Lesson 50] The expected payment per payment is $\mathbf{E}[(X - 1000) \mid X > 1500]$, but $e(1500) = \mathbf{E}[(X - 1500) \mid X > 1500]$, so the expected payment per payment is $500 + e(1500) = 500 + \frac{4000 + 1500}{3 - 1} = \boxed{3250}$. (D)

25. [Lesson 5] (C) is the false statement according to the textbook, which says that first-to-die is the most common.

26. [Section 44.2] The amount borrowed is $100Ke^{-rt}\Phi(d_2)$. Initially this is

$$
\begin{array}{l}
d_2 = \frac{(0.03 - 0.5(0.25^2))(0.5)}{0.25\sqrt{0.5}} = -0.00354 \\
\Phi(d_2) = 0.49859 \\
5000e^{-0.015}(0.49859) = 2455.8
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1518 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 27-28

After one month, the total amount that should be borrowed is

$$
d _ {2} = \frac {\ln (5 5 / 5 0) + (0 . 0 3 - 0 . 5 (0 . 2 5 ^ {2})) (5 / 1 2)}{0 . 2 5 \sqrt {5 / 1 2}} = 0. 5 8 7 3 9
$$

$$
\Phi (d _ {2}) = 0. 7 2 1 5 3
$$

$$
5 0 0 0 e ^ {- 0. 0 3 (5 / 1 2)} (0. 7 2 1 5 3) = 3 5 6 2. 8
$$

The additional amount borrowed is  $3562.8 - 2455.8 = \boxed{1107}$ . (A)

27. [Lesson 9] Back out  $\mu$ :

$$
{ } _ { 2 0 } p _ { 3 0 } = e ^ { - 2 0 \mu } = 0 . 9 0 1 7
$$

$$
\mu = - \frac {\ln 0 . 9 0 1 7}{2 0} = 0. 0 0 5 1 7 4
$$

Now calculate  $\check{e}_{30:\overline{30}}$ .

$$
\begin{array}{l} \check {e} _ {3 0: \overline {{3 0}}!} = \int_ {0} ^ {3 0} _ {t} p _ {3 0} d t \\ = \int_ {0} ^ {3 0} e ^ {- 0. 0 0 5 1 7 4 t} d t \\ = \frac {1 - e ^ {- 3 0 (0 . 0 0 5 1 7 4)}}{0 . 0 0 5 1 7 4} = \boxed {2 7. 7 8 7 8} \quad (\mathbf {C}) \\ \end{array}
$$

28. [Lesson 22] Without loss of generality we may assume the annuity pays 1 per year. The single net premium of the annuity is calculated from basic principles.

$$
\begin{array}{l} \check {a} _ {4 0: \overline {{3 0 1}}} = \check {a} _ {4 0} - _ {1 0} E _ {4 0 2 0} E _ {5 0} \check {a} _ {7 0} \\ = 1 8. 4 5 7 8 - (0. 6 0 9 2 0) (0. 3 4 8 2 4) (1 2. 0 0 8 3) = 1 5. 9 1 0 3 \\ \end{array}
$$

Let's determine  $k$  such that  $\tilde{a}_{\overline{k}1} = \tilde{a}_{40:\overline{301}}$ .

$$
\tilde {a} _ {\overline {{k 1}}} = 1 5. 9 1 0 3
$$

$$
\begin{array}{l} \frac {1 - (1 / 1 . 0 5) ^ {k}}{(0 . 0 5 / 1 . 0 5)} = 1 5. 9 1 0 3 \\ \left(\frac {1}{1 . 0 5}\right) ^ {k} = 1 - \left(\frac {0 . 0 5}{1 . 0 5}\right) (1 5. 9 1 0 3) = 0. 2 4 2 3 7 \\ k = - \frac {\ln 0 . 2 4 2 3 7}{\ln 1 . 0 5} = \frac {1 . 4 1 7 3 0}{0 . 0 4 8 7 9} = 2 9. 0 4 8 8 \\ \end{array}
$$

Thus for the present value of the payments to exceed the net single premium, at least 30 payments are needed. If (40) lives to (69), he will get 30 payments. The probability of surviving 29 years is  $91,936.9 / 99,338.3 = \boxed{0.92545}$ . (B)

You could save a couple of steps in the above solution if you noted that the net single premium for the annuity is

$$
\frac {1 - A _ {4 0 : \overline {{3 0 1}}}}{d}
$$

and the value of a  $k$ -payment annuity-due certain is

$$
\frac {1 - v ^ {k}}{d}
$$

so we just have to determine the  $k$  such that  $v^{k} = A_{40:301} = 0.24237$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1519 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 29-32
1497

29. [Lesson 48] For AY1, CY4 is development year 3, so ultimate losses are $700,000(1.1) = 770,000$. Average accident is on $7/1/AY1$ and average loss on policies issued at the new rates is on $1/1/CY7$, for a period of 5.5 years. Trended losses are $770,000(1.04^{5.5}) = 955,375$. Loss ratio is 0.955375.

For AY2, developed losses are $500,000(1.2)(1.1) = 660,000$. Trending is for 4.5 years: $660,000(1.04^{4.5}) = 787,397$. Loss ratio is $787,397/1,200,000 = 0.656164$.

Indicated rate change is $\frac{0.3(0.955375) + 0.7(0.656164)}{0.7} - 1 = 0.0656$. (D)

30. [Section 46.2] The development factor from year 0 to year 1 is

$$
\frac{8,000 + 7,800 + 8,800 + 9,200}{3,000 + 3,200 + 4,000 + 4,400} = 2.31507
$$

The development factor from year 1 to year 2 is

$$
\frac{9,500 + 9,000 + 10,000}{8,000 + 7,800 + 8,800} = 1.15854
$$

The development factor from year 2 to year 3 is

$$
\frac{10,000 + 9,800}{9,500 + 9,000} = 1.07027
$$

Cumulative products of these development factors are $f_{2} = 1.07027$, $f_{1} = (1.07027)(1.15854) = 1.23995$, and $f_{0} = (1.23995)(2.31507) = 2.87056$. The loss reserve is

$$
35,000(0.65) \left(1 - \frac{1}{2.87056}\right) + 31,000(0.63) \left(1 - \frac{1}{1.23995}\right) + 28,000(0.66) \left(1 - \frac{1}{1.07027}\right) = 19,817 \tag{B}
$$

31. [Section 46.1 and Subsection 47.2.4] We'll multiply pre-8/1/CY3 premiums by 1.1 to bring them to current levels. We will multiply all written premiums by the proportion of CY3 they are in force. The results are:

|  Date Sold | Written Premium | Current Rate Factor | Part of Year Factor | Earned Premium at Current Rates  |
| --- | --- | --- | --- | --- |
|  2/15/CY3 | 5,000 | 1.1 | 7/8 | 4,812.50  |
|  4/15/CY3 | 7,000 | 1.1 | 17/24 | 5,454.17  |
|  6/1/CY3 | 4,000 | 1.1 | 7/12 | 2,566.67  |
|  9/1/CY3 | 8,000 | 1.0 | 1/3 | 2,666.67  |
|  10/1/CY3 | 6,000 | 1.0 | 1/4 | 1,500.00  |
|  11/15/CY3 | 9,000 | 1.0 | 1/8 | 1,125.00  |
|  Total |  |  |  | 18,125.00  |

(D)

32. [Lesson 21] We'll convert the annuities to insurances. The following derivation uses the notation $^{2}d$ for $d$ at twice the force of interest, or $\frac{1.05^2 - 1}{1.05^2} = \frac{41}{441}$

$$
\bar{a}_x = a_x + 1 = 14 + 1 = 15
$$

$$
A_x = 1 - d\bar{a}_x = 1 - \left(\frac{0.05}{1.05}\right)(15) = \frac{2}{7}
$$

$$
^2\bar{a}_x = ^2a_x + 1 = 8 + 1 = 9
$$

$$
^2A_x = 1 - \binom{2}d \binom{2}\bar{a}_x = 1 - \left(\frac{41}{441}\right)(9) = \frac{8}{49}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1520 -->

PRACTICE EXAM 5, SOLUTIONS TO QUESTIONS 33-34

$$
\operatorname {V a r} (Y) = \frac {^ 2 A _ {x} - A _ {x} ^ {2}}{d ^ {2}} = \frac {\frac {8}{4 9} - \frac {4}{4 9}}{\left(\frac {1}{2 1}\right) ^ {2}} = \boxed {3 6} \quad (\mathbf {C})
$$

33. [Lesson 50]

$$
\mathbf {E} [ X ] = \mathbf {E} [ X \wedge x ] + e _ {X} (x) \Pr (X > x)
$$

$$
2 0 0 0 = 4 0 0 + 1 8 0 0 \Pr (X > 5 0 0)
$$

$$
\Pr (X > 5 0 0) = \frac {2 0 0 0 - 4 0 0}{1 8 0 0} = \frac {8}{9}
$$

$$
\Pr (X \leq 5 0 0) = \boxed {\frac {1}{9}} \quad (\mathbf {B})
$$

34. [Lesson 6] Since $f_0(x)$ is a proper probability density function, it must integrate to 1, so the area of the triangle must be 1. The area of the triangle is 50 times the height, so the height, the value at age 80, must be 0.02.

By definition, $_{10}p_{75} = S_0(85) / S_0(75)$. The survival function $S_0(x)$ is the integral of $f_0(x)$, or area of the triangle, from $x$ to 100. For $x = 85$, $S_0(x)$ is the area of the triangle starting at 85 to 100, which has a base of 15 and a height of $f_0(85) = \binom{3}{4}(0.02) = 0.015$ by linear interpolation between 80 and 100. So $S_0(85) = \binom{1}{2}(15)(0.015) = 0.1125$. It is easier to compute $F_0(75)$ than $S_0(75)$. $F_0(75)$ is the area of the triangle from 0 to 75, which has a base of 75 and a height of $f_0(75) = \binom{15}{16}(0.02) = 0.01875$ by linear interpolation between 0 and 80. So $F_C(75) = \binom{1}{2}(75)(0.01875) = 0.703125$ and $S_0(75) = 1 - 0.703125 = 0.296875$. The final answer is $_{10}p_{75} = 0.1125 / 0.296875 = \boxed{0.378947}$. (C)

![img-6.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1520-i0-img-6.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1521 -->

PRACTICE EXAM 6, SOLUTION TO QUESTION 1
1499

# Answer Key for Practice Exam 6

|  1 | E  |
| --- | --- |
|  2 | C  |
|  3 | C  |
|  4 | D  |
|  5 | E  |
|  6 | A  |
|  7 | B  |
|  8 | E  |
|  9 | E  |
|  10 | A  |
|  11 | B  |
|  12 | A  |
|  13 | D  |
|  14 | D  |
|  15 | B  |
|  16 | E  |
|  17 | B  |
|  18 | E  |
|  19 | A  |
|  20 | B  |
|  21 | C  |
|  22 | B  |
|  23 | D  |
|  24 | C  |
|  25 | B  |
|  26 | A  |
|  27 | C  |
|  28 | C  |
|  29 | E  |
|  30 | B  |

# Practice Exam 6

1. [Lesson 50] For a mixture,  $\mathbf{E}[X\wedge 500]$  and  $\mathbf{E}[X]$  are weighted averages of the (limited) expected values of the components, and so is  $\mathbf{E}[X] - \mathbf{E}[X\wedge 500] = \left(\frac{\theta}{a - 1}\right)\left(\frac{\theta}{\theta + 500}\right)^{a - 1}$  for each Pareto component. For the  $\theta = 1000$  component:

$$
\mathbf {E} [ X ] - \mathbf {E} [ X \wedge 5 0 0 ] = 1 0 0 0 \left(\frac {1 0 0 0}{1 5 0 0}\right) = 6 6 6. 6 7
$$

For the  $\theta = 2000$  component:

$$
\mathbf {E} [ X ] - \mathbf {E} [ X \wedge 5 0 0 ] = 2 0 0 0 \left(\frac {2 0 0 0}{2 5 0 0}\right) = 1 6 0 0. 0 0
$$

A franchise deductible pays an additional 500 per claim, or  $500(1 - F(500))$  per loss.

$$
1 - F (5 0 0) = 0. 5 \left(\frac {1 0 0 0}{1 5 0 0}\right) ^ {2} + 0. 5 \left(\frac {2 0 0 0}{2 5 0 0}\right) ^ {2} = \frac {1 2 2}{2 2 5}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1522 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 2-5

so the average additional amount paid is $\frac{500(122)}{225} = 271.11$. The total average payment per loss is

$$
0.5(666.67 + 1600) + 271.11 = \boxed{1404.44} \quad \text{(E)}
$$

2. [Lesson 52] At 82 Forest Avenue, total damage of the 4 apartments is 589,000. The reinsurer pays 89,000.

At 51 Jungle Street, total damage of the 2 apartments is 960,000. The reinsurer pays 460,000.

Total amount paid is $89,000 + 460,000 = \boxed{549,000}$. (C)

3. [Lesson 43] The risk-neutral probability of an up move is

$$
q = \frac{e^{0.04(0.25)} - 0.8}{1.2 - 0.8} = 0.525125
$$

The ending prices of the stock at the end of 1 year are

- uuuu $100(1.2^4) = 207.36$
- uuud $100(1.2^3)(0.8) = 138.24$
- uudd $100(1.2^2)(0.8^2) = 92.16$
- uddd $100(1.2)(0.8^3) = 61.44$
- dddd $100(0.8^4) = 40.96$

The put option pays off at the lower 3 nodes; it pays 27.84, 58.56, and 79.04 at those nodes.

From the 120 node, the stock may go up to 144 or down to 96. At the 144 node, the put is worth

$$
e^{-0.02}(1 - q)^2(27.84) = 6.153769
$$

At the 96 node, the put is worth

$$
e^{-0.02}\big((2q(1 - q))(27.84) + (1 - q)^2(58.56)\big) = 26.55405
$$

Thus the number of shares in the replicating portfolio is

$$
\frac{6.153769 - 26.55405}{144 - 96} = \boxed{-0.42501} \quad \text{(C)}
$$

4. [Sections 35.1 and 38.3] We will need $A_{50}$, which is

$$
A_{50} = 1 - d\bar{a}_{50} = 1 - \frac{0.05}{1.05}(17.4245) = 0.170262
$$

The gross premium is

$$
G = \frac{100,000(0.170262) + 480 + 20(17.4245)}{0.95(13.2082) - 0.75} = 1513.39
$$

We'll calculate the gross premium reserve at the end of year 1 by recursion.

$$
{}_1V = \frac{\big(1513.39(0.2) - 500\big)(1.05) - 100,000(0.005361)}{1 - 0.005361} = \boxed{-747.29} \quad \text{(D)}
$$

5. [Lesson 63] The likelihood function, ignoring the constants $k^k$, $x^{k-1}$, and $\Gamma(k)$, is

$$
L(k) = \frac{e^{-\sum k X_k / \theta}}{\theta^{1 + 2 + 3 + 4 + 5}} = \frac{e^{-125,000 / \theta}}{\theta^{15}}
$$

Logging and differentiating,

$$
\begin{aligned}
l(k) &amp;= -\frac{-125,000}{\theta} - 15 \ln \theta \\
\frac{\mathrm{d}l}{\mathrm{d}k} &amp;= \frac{125,000}{\theta^2} - \frac{15}{\theta} = 0 \\
\theta &amp;= \frac{125,000}{15} = \boxed{8333\frac{1}{4}} \quad \text{(E)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1523 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 6-9
1501

6. [Section 46.2] We back out $f_i$, the cumulative development factors from year $i$ to year $i + 1$.

$$
2,500 = 0.75(12,000)\left(1 - \frac{1}{f_1}\right)
$$

$$
f_1 = \frac{1}{1 - 2,500/9,000} = 1.38462
$$

$$
f_0 = \frac{1}{1 - 5,000/0.75(15,000)} = 1.8
$$

Then the loss development factor from year 0 to year 1 is $1.8 / 1.38462 = \boxed{1.3}$. (A)

Calculating $f_2$ was not necessary.

7. [Lesson 11] $1|q_{55.5} = (l_{56.5} - l_{57.5}) / l_{55.5}$, and each of the $l_x$'s can be computed using linear interpolation between the adjacent ages.

$$
l_{55.5} = 0.5(l_{55} + l_{56}) = 0.5(97,846.20 + 97,651.20) = 97,748.7
$$

$$
l_{56.5} = 0.5(l_{56} + l_{57}) = 0.5(97,651.20 + 97,435.20) = 97,543.2
$$

$$
l_{57.5} = 0.5(l_{57} + l_{58}) = 0.5(97,435.20 + 97,195.60) = 97,315.4
$$

$$
1|q_{55.5} = \frac{97,543.2 - 97,315.4}{97,748.7} = 0.0023305
$$

The answer is $1000(0.0023305) = \boxed{2.3305}$. (B)

8. [Lesson 67] We use the general formula for full credibility, equation (66.1)

$$
e_F = n_0 \left(\frac{\sigma}{\mu}\right)^2
$$

For a Poisson, $\sigma^2 = \mu = \lambda$, so $n = e_F = n_0 / \lambda$. For a negative binomial, $\sigma^2 = r\beta(1 + \beta)$ and $\mu = r\beta$, so

$$
e_F = n_0 \frac{1 + \beta}{r\beta}
$$

Expressing the latter $e_F$ in terms of $n$,

$$
e_F = \frac{n\lambda(1 + \beta)}{r\beta} \quad \text{(E)}
$$

9. [Section 33.2] The single net premium for John in terms of Audrey's mortality functions is

$$
100,000 \int_0^\infty e^{-0.0005t} e^{-0.0495t} \, p_{40}(\mu_{40+t} + 0.0005) \, dt = 100,000 (\tilde{A}_{40} + 0.0005 \tilde{a}_{40})
$$

and

$$
\tilde{a}_{40} = \frac{(1 - 0.169575)}{0.05} = 16.608500
$$

so the answer is $16,957.50 + 100,000(0.0005)(16.608500) = \boxed{17,787.93}$. (E)

Another way to see it is to immediately convert the insurance into an annuity. For Audrey $\tilde{a}_{40} = 16.6085$ as developed above. Adding 0.0005 to the force of mortality and subtracting the same from the force of interest does not affect the single net premium of an annuity, so it's the same for John. Then for John,

$$
\tilde{A}_{40} = 1 - 0.0495(16.6085) = 0.1778793
$$

leading to the same answer.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1524 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 10-12

10. [Lesson 32] The future loss decreases as a function of time to death over the 20-year deferral period, then jumps at the end of year 20 and decreases thereafter. The future loss is less than 0 in the first 20 years. The probability of death in the first 20 years is $1 - e^{-0.01(20)} = 0.181269$. We want $t > 20$ such that $\operatorname{Pr}(T_{40} \leq t) - 0.181269 = 0.2$, or $\operatorname{Pr}(T_{40} \leq t) = 0.381269$. Then the future loss will be greater than 0 only for $20 < T_{40} \leq t$, which will have probability 0.2.

$$
\begin{array}{l}
\operatorname{Pr}(T_{40} \leq t) = 1 - e^{-0.01t} = 0.381269 \\
t = -\frac{\ln(1 - 0.381269)}{0.01} = 48.0085 \\
\end{array}
$$

If $T_{40} = 48.0085$, then

$$
\begin{array}{l}
_0 L = 1000 e^{-0.05(48.0085)} - P\left(\frac{1 - e^{-0.05(30)}}{0.05}\right) \\
= 90.67937 - 15.5374P = 0 \\
\end{array}
$$

$$
P = \frac{90.67937}{15.5374} = \boxed{5.8362} \quad (\mathbf{A})
$$

11. [Lesson 63] First calculate the MLE of $a$.

$$
\begin{array}{l}
L(a) = \frac{a^4 \prod(100 - x_i)^{a-1}}{100^{4a}} \\
l(a) = 4 \ln a + (a - 1) \sum \ln(100 - x_i) - 4a \ln 100 \\
\frac{\mathrm{d}l}{\mathrm{d}a} = \frac{4}{a} + \sum \ln(100 - x_i) - 4 \ln 100 = 0 \\
\sum \ln(100 - x_i) = 12.388889 \\
a = \frac{4}{4 \ln 100 - 12.388889} = 0.663153 \\
\end{array}
$$

To calculate the VaR, or the $90^{\text{th}}$ percentile, we set the $F(x) = 0.90$.

$$
\begin{array}{l}
F(x; a) = \int_0^x f(u) \, du = - \left. \left(\frac{100 - x}{100}\right)^a \right|_0^x = 1 - \left(\frac{100 - x}{100}\right)^a \\
1 - \left(\frac{100 - x}{100}\right)^{0.663153} = 0.90 \\
\frac{100 - x}{100} = 0.1^{1/0.663153} = 0.031049 \\
x = 100 - 3.1049 = \boxed{96.8951} \quad (\mathbf{B})
\end{array}
$$

12. [Section 46.2] Quotients of successive columns are

|  Accident Year | Ratios  |   |   |
| --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2  |
|  AY1 | 1.051282 | 1.012195 | 1.024096  |
|  AY2 | 1.054945 | 0.937500 | 1.022222  |
|  AY3 | 1.069767 | 1.054348 |   |
|  AY4 | 1.168421 |  |   |
|  Average | 1.086104 | 1.001348 | 1.023159  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1525 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 13-15

Multiplying incurred-to-date by these averages minus 1, the IBNR reserve is

$$
\begin{array}{l}
9,700(1.023159 - 1) + 11,100\left((1.001348)(1.023159) - 1\right) \\
+ 10,000\left((1.086104)(1.001348)(1.023159) - 1\right) = \boxed{1,625} \tag{A}
\end{array}
$$

13. [Section 46.1] No written premium before July 1, 2021 is earned in 2022. From July 1, 2021 to December 31, 2021, an average of 3 months, or half the written premium, is earned in 2022. All premium written Jan. 1, 2022–June 30, 2022 is earned in 2022. Half of written premium from July 1, 2022 to Dec. 31, 2022 is earned in 2022. Adding it all up:

$$
0.5(6,000,000) + 7,000,000 + 0.5(7,000,000) = \boxed{13,500,000} \tag{D}
$$

14. [Lesson 48] Earned premium at current rates is

$$
1,200(4,000) + 1,400(1,000) + 1,800(500) = 7,100,000
$$

Effective loss ratio is

$$
\frac{5,040,000}{7,100,000} = 0.709859
$$

There are $4,000 + 1,000 + 500 = 5,500$ earned exposures. Fixed expense ratio is

$$
\frac{46}{7,100,000 / 5,500} = 0.035634
$$

Indicated overall rate change is

$$
\frac{0.709859 + 0.035634}{0.66} - 1 = \boxed{0.1295} \tag{D}
$$

15. [Lesson 30] For the first line, the expected value of the future loss for each policy is:

$$
1000A_x - 40\bar{a}_x = 400 - 40\left(\frac{1 - 0.40}{0.05}\right) = -80
$$

and for the second line,

$$
1000A_x - 60\bar{a}_x = 500 - 60\left(\frac{1 - 0.50}{0.05}\right) = -100
$$

So the aggregate expected future loss is $-100(80 + 100) = -18,000$.

In the following, $P$ is the gross premium: 40 for the first line, 60 for the second line. Note that $1/d = 20$.

For the first line, the variance of the future loss per policy is

$$
\operatorname{Var}\left(v^{T_x}\right)(1000 + 20P)^2 = (0.24 - 0.40^2)(1800^2) = 259,200
$$

and for the second line,

$$
\operatorname{Var}\left(v^{T_x}\right)(1000 + 20P)^2 = (0.30 - 0.50^2)(2200^2) = 242,000
$$

So the aggregate variance of the future loss per policy is

$$
100(259,200 + 242,000) = 50,120,000
$$

The $90^{\text{th}}$ percentile of the standard normal distribution is 1.282. The answer is

$$
-18,000 + 1.282\sqrt{50,120,000} = \boxed{-8924.019} \tag{B}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1526 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 16-19

16. [Lesson 42] The stock price is $40(1.25) = 50$ at the upper node and $40(0.75) = 30$ at the lower node. The option pays nothing at the upper node and $45 - 30 = 15$ at the lower node. By formula (42.8),

$$
\Delta = \left(\frac {P _ {u} - P _ {d}}{S (u - d)}\right) = \left(\frac {0 - 1 5}{4 0 (1 . 2 5 - 0 . 7 5)}\right) = - 0. 7 5
$$

-0.75 shares are bought, or 0.75 shares are sold. (E)

17. [Lesson 7] We use $\mu_{60} = f_0(60) / S_0(60)$.

$$
f _ {0} (6 0) = \frac {3}{2} \left(\frac {- 6 0 ^ {2} + 2 0 0 (6 0)}{1 , 0 0 0 , 0 0 0}\right) = 0. 0 1 2 6
$$

$$
\begin{array}{l} S _ {0} (6 0) = \int_ {6 0} ^ {1 0 0} f _ {0} (x) d x \\ = \frac {3}{2 , 0 0 0 , 0 0 0} \int_ {6 0} ^ {1 0 0} (- x ^ {2} + 2 0 0 x) d x \\ = \frac {3}{2 , 0 0 0 , 0 0 0} \left(\frac {- x ^ {3}}{3} + 1 0 0 x ^ {2}\right) \Bigg | _ {6 0} ^ {1 0 0} \\ = \frac {3}{2 , 0 0 0 , 0 0 0} \left(\frac {- 1 , 0 0 0 , 0 0 0 + 2 1 6 , 0 0 0}{3} + 1 0 0 (1 0, 0 0 0 - 3, 6 0 0)\right) \\ = - 0. 3 9 2 + 0. 9 6 = 0. 5 6 8 \\ \end{array}
$$

$$
\mu_ {6 0} = \frac {0 . 0 1 2 6}{0 . 5 6 8} = \boxed {0. 0 2 2 1 8 3} \quad (\mathbf {B})
$$

18. [Section 35.2] The net premium is $15000 / 12.62 = 1188.590$. The gross premium is

$$
\bar {a} _ {4 5} = \frac {1 - 0 . 1 5}{0 . 0 5} = 1 7
$$

$$
\frac {1 0 0 , 2 5 0 (0 . 1 5) + 7 5 + 2 5 (1 7)}{0 . 9 6 (1 2 . 6 2) - 0 . 3 6} = 1 3 2 1. 7 5 5
$$

The expense premium is $1321.755 - 1188.590 = 133.166$. The expense reserve at time 10, taking into account settlement expenses, is

$$
\begin{array}{l} { } _ { 1 0 } V ^ { e } = 2 5 0 A _ { 5 5 } + \left( 0 . 0 4 ( 1 3 2 1 . 7 5 5 ) \right) \bar { a } _ { 5 5 : \overline { { 1 0 } } } + 2 5 \bar { a } _ { 5 5 } - 1 3 3 . 1 6 6 \bar { a } _ { 5 5 : \overline { { 1 0 } } } \\ \bar {a} _ {5 5} = \frac {1 - 0 . 2 0 0}{0 . 0 5} = 1 6 \\ { } _ { 1 0 } V ^ { e } = 2 5 0 ( 0 . 2 0 0 ) + 5 2 . 8 7 0 2 ( 7 . 7 0 ) + 2 5 ( 1 6 ) - 1 3 3 . 1 6 6 ( 7 . 7 0 ) = \boxed { - 1 6 8 . 2 8 } \quad (E) \\ \end{array}
$$

19. [Lesson 63] The cumulative hazard function is calculated by integrating $h(x)$ :

$$
H (x) = \int_ {0} ^ {x} \theta d t = x \theta \quad 0 \leq x \leq 1 0
$$

$$
\begin{array}{l} H (x) = \int_ {0} ^ {1 0} \theta d t + \int_ {1 0} ^ {x} 2 \theta d t \quad 1 0 \leq x \leq 1 5 \\ = 1 0 \theta + 2 \theta (x - 1 0) = (2 x + 1 0 - 2 0) \theta = (2 x - 1 0) \theta \\ \end{array}
$$

$$
\begin{array}{l} H (x) = \int_ {0} ^ {1 0} \theta d t + \int_ {1 0} ^ {1 5} 2 \theta d t + \int_ {1 5} ^ {x} 3 \theta d t \quad x \geq 1 5 \\ = 1 0 \theta + 5 (2 \theta) + (x - 1 5) (3 \theta) \\ = \theta (1 0 + 1 0 + 3 x - 4 5) = (3 x - 2 5) \theta \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1527 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 20-21

Exponentiating, the survival function is

$$
S(x) = \begin{cases}
e^{-x\theta} &amp; 0 \leq x \leq 10 \\
e^{(10-2x)\theta} &amp; 10 \leq x \leq 15 \\
e^{(25-3x)\theta} &amp; x \geq 15
\end{cases}
$$

$f(x) = h(x)S(x)$, so multiply these $S(x)$'s by $h(x)$ to obtain the density function which is multiplied to obtain the likelihood. In setting up the likelihood, for $h(x)$, drop the constants 2 and 3. The likelihood of our sample is then

$$
L(\theta) = \theta^6 e^{(-8-14-26-50-95-155)\theta} = \theta^6 e^{-348\theta}
$$

You may recognize this form as a gamma distribution with parameters $\alpha = 7$ and $\theta = 1/348$ and mode $(\alpha - 1)\theta = 6/348 = \boxed{0.01724}$. Otherwise log and differentiate until you reach that answer. (A)

20. [Lesson 5] (III) is false. The contract has an endowment insurance structure; it matures. (B)

21. [Section 4.2] We'll use conditional variance several times.

For Class I, the mean is $\mathbf{E}[\lambda] = 0.2$ and the variance is

$$
\operatorname{Var}(\mathbf{E}[N \mid \lambda]) + \mathbf{E}[\operatorname{Var}(N \mid \lambda)] = \operatorname{Var}(\lambda) + \mathbf{E}[\lambda] = \frac{0.2^2}{12} + 0.2 = \frac{2.44}{12}
$$

For Class II, the mean is $\mathbf{E}[2\lambda] = 0.4$ and the variance is

$$
\operatorname{Var}(2\lambda) + \mathbf{E}[2\lambda] = \frac{4(0.2^2)}{12} + 2(0.2) = \frac{4.96}{12}
$$

The overall variance is

$$
\begin{aligned}
\operatorname{Var}(N) &amp;= \operatorname{Var}(\mathbf{E}[N \mid \text{class}]) + \mathbf{E}[\operatorname{Var}(N \mid \text{class})] \\
&amp;= \operatorname{Var}(0.2, 0.4) + \mathbf{E}\left[ \frac{2.44}{12}, \frac{4.96}{12} \right] \\
&amp;= 0.2^2(0.75)(0.25) + \frac{0.75(2.44) + 0.25(4.96)}{12} = \boxed{0.26333} \quad \text{(C)}
\end{aligned}
$$

The question can also be solved by calculating first and second moments. The first moment is

$$
\begin{aligned}
\mathbf{E}[N] &amp;= \mathbf{E}_\lambda \left[ \mathbf{E}_{\text{class}}\left[ \mathbf{E}[N \mid \lambda, \text{class}] \right] \right] \\
&amp;= \mathbf{E}_\lambda \left[ \mathbf{E}_{\text{class}}[\lambda, 2\lambda] \right] \\
&amp;= \mathbf{E}_\lambda [1.25\lambda] = 1.25(0.2) = 0.25
\end{aligned}
$$

The second moment of a Poisson with mean $\lambda$ is the mean squared plus the variance, or $\lambda^2 + \lambda$. Then

$$
\begin{aligned}
\mathbf{E}[N^2] &amp;= \mathbf{E}_\lambda \left[ \mathbf{E}_{\text{class}}\left[ \mathbf{E}[N^2 \mid \lambda, \text{class}] \right] \right] \\
&amp;= \mathbf{E}_\lambda \left[ \mathbf{E}_{\text{class}}[\lambda^2 + \lambda, 4\lambda^2 + 2\lambda] \right] \\
&amp;= \mathbf{E}_\lambda [1.75\lambda^2 + 1.25\lambda] \\
&amp;= 1.75 \left( \frac{0.13}{3} \right) + 1.25(0.2) = 0.325833
\end{aligned}
$$

On the last line, we calculated the second moment of the uniform distribution as the variance $(0.02^2/12)$ plus the mean square $(0.02^2)$, with the result $0.13/3$.

The variance of $N$ is $\operatorname{Var}(N) = 0.325833 - 0.25^2 = \boxed{0.26333}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1528 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 22-27

22. [Lesson 22]

$$
\begin{array}{l}
(I a) _ {x: \overline{101}} = (I a) _ {x} - {}_{10} E _ {x} (I a) _ {x + 10} - 10 {}_{10} a _ {x} \\
= 100 - (0.6)(80) - 10(3.5) = \boxed{17} \quad \text{(B)}
\end{array}
$$

23. [Section 53.1] As discussed in Example 53A, the answer is (D)

24. [Lesson 65] Let $p = \beta / (1 + \beta)$. The likelihood of $n$ claims is $(1 - p)p^n$. The likelihood of 1 or 2 claims is the sum of the likelihoods of 1 or 2 claims, or $(1 - p)(p + p^2) = (1 - p)p(1 + p)$. The likelihood of the experience is therefore

$$
L(p) = (1 - p)^{76} p^{12 + 2(2) + 2(1)} (1 + p)^2 = (1 - p)^{76} p^{18} (1 + p)^2
$$

Maximize this for $p$.

$$
\begin{array}{l}
l(p) = 76 \ln(1 - p) + 18 \ln p + 2 \ln(1 + p) \\
\frac{\mathrm{d}l}{\mathrm{d}p} = -\frac{76}{1 - p} + \frac{18}{p} + \frac{2}{1 + p} = 0 \\
(-76p - 76p^2) + (18 - 18p^2) + (2p - 2p^2) = 0 \\
96p^2 + 74p - 18 = 0 \\
p = \frac{-74 + \sqrt{12,388}}{192} = 0.194278 \\
\beta = \frac{p}{1 - p} = \boxed{0.2411} \quad \text{(C)}
\end{array}
$$

25. [Section 10.1] The $76^{\text{th}}$ percentile of future lifetime occurs when the survival function is 0.24, or $l_x = 0.25l_{30} = 0.24(99,727.3) = 23,934$. We notice that $l_{94} = 25,094.3$ and $l_{95} = 21,178.3$. We have to interpolate between these, using constant force of mortality.

$$
\begin{array}{l}
\frac{25,094.3}{99,727.3} \left(\frac{21,178.3}{25,094.3}\right)^s = 0.24 \\
0.843949^s = 0.953784 \\
s = 0.2789
\end{array}
$$

The $76^{\text{th}}$ percentile of future lifetime is $94.0383 - 30 = \boxed{64.2789}$. (B)

26. [Lesson 24] $a_{60}$ is extraneous. $\bar{a}_{70} = a_{70} + 1 = 9$. Then

$$
\begin{array}{l}
\bar{a}_{70}^{(4)} = \alpha(4) \bar{a}_{70} - \beta(4) = 1.00027(9) - 0.38424 = 8.61819 \\
a_{70}^{(4)} = 8.61819 - 0.25 = 8.36819 \\
{}_{10} a_{60}^{(4)} = {}_{10} E_{60} a_{70}^{(4)} \\
= 0.45(8.36819) = \boxed{3.7657} \quad \text{(A)}
\end{array}
$$

27. [Section 56.2] Let $c = \operatorname{Pr}(N > 0)$. Then

$$
\begin{array}{l}
\mathbf{E}[N] = c(1 + \beta) = 4 \\
\operatorname{Var}(N) = c \beta(1 + \beta) + c(1 - c)(1 + \beta)^2
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1529 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 28-30

$$
\begin{array}{l}
20 = 4\beta + 4(1 - c)(1 + \beta) \\
= 4\beta + 4 + 4\beta - 16 = 8\beta - 12 \\
\beta = 4 \\
c = \frac{4}{1 + \beta} = 0.8 \\
\Pr(N > 1) = \frac{c\beta}{1 + \beta} = \frac{0.8(4)}{5} = \boxed{0.64} \quad \text{(C)}
\end{array}
$$

28. [Lessons 20] Since the interest rate is 0, the present value of the certain payments is 9. To this, we add the present value of a 9-year deferred annuity. We use formula (20.2), but since interest is 0, we omit the $v^t$ term.

$$
\begin{array}{l}
_{9i}\tilde{a}_{65} = \int_{9}^{30} \left(\frac{30 - t}{30}\right)^2 dt \\
= -\frac{1}{30^2} \left(\frac{(30 - t)^3}{3}\right)\bigg|_{9}^{30} \\
= \frac{21^3}{3(30^2)} = 3.43
\end{array}
$$

The expected present value of the 9-year certain-and-life annuity is $9 + 3.43 = \boxed{12.43}$. (C)

29. [Lesson 15] The expected present value of one unit of a 10-year deferred whole life insurance is $_{10}E_x \tilde{A}_{x+10}$. The force of mortality is constant after 10 years, so

$$
\tilde{A}_{x+10} = \frac{\mu}{\mu + \delta} = \frac{0.02}{0.02 + 0.06} = 0.25
$$

The pure endowment factor $_{10}E_x$ is computed using the mortality rate in effect for the first ten years, so it is $e^{-(0.01 + 0.06)(10)} = e^{-0.7}$. Therefore, the EPV of the 10-year deferred whole life insurance is

$$
1000_{10i}\tilde{A}_x = 250e^{-0.7}
$$

Let $P$ be the single net premium. The interest on the benefit in the first ten years at $\delta' = 0.03$ partially offsets the $\delta = 0.06$ discount factor, so the EPV of the first ten years of insurance is

$$
\frac{P\mu}{\mu + \delta - \delta'} \left(1 - e^{-10(\mu + \delta - \delta')}\right) = \frac{0.01P}{0.04} \left(1 - e^{-0.4}\right)
$$

We now solve for $P$.

$$
\begin{array}{l}
P = 250e^{-0.7} + P \left(0.25(1 - e^{-0.4})\right) \\
= 124.1463 + 0.08242P \\
\end{array}
$$

$$
P = \frac{124.1463}{1 - 0.0842} = \boxed{135.30} \quad \text{(E)}
$$

30. [Sections 3.3 and 4.2 and Lesson 13] Use the conditional variance formula. Let $I$ be the event that the purchaser dies during the year. Let $Z$ be the present value random variable for the insurance payment.

$$
\begin{array}{l}
\operatorname{Var}(Z) = \mathbf{E}[\operatorname{Var}(Z \mid I)] + \operatorname{Var}(\mathbf{E}[Z \mid I]) \\
= \mathbf{E}[\operatorname{Var}(vB \mid I)] + \operatorname{Var}(\mathbf{E}[vB \mid I]) \\
= v^2 \mathbf{E}[0,1000^2/12] + v^2 \operatorname{Var}(0,1000) \\
= v^2(0.03)\left(\frac{1000^2}{12}\right) + v^2(1000^2)(0.03)(0.97)
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1530 -->

PRACTICE EXAM 6, SOLUTIONS TO QUESTIONS 31-33

On the previous line, $\operatorname{Var}(0, 1000)$ was evaluated using the Bernoulli shortcut.

$$
\operatorname{Var}(Z) = \frac{2500 + 29,100}{1.05^2} = \boxed{28,662} \quad \text{(B)}
$$

An alternative is to condition on $B$:

$$
\begin{aligned}
\operatorname{Var}(Z) &amp;= \mathbf{E}[\operatorname{Var}(Z \mid B)] + \operatorname{Var}(\mathbf{E}[Z \mid B]) \\
&amp;= \mathbf{E}[(0.03)(0.97)v^2B^2] + \operatorname{Var}(0.03vB) \\
&amp;= \frac{(0.03)(0.97)}{1.05^2} \mathbf{E}[B^2] + \frac{0.03^2}{1.05^2} \operatorname{Var}(B) \\
&amp;= 0.026395\left(1000^2 + \frac{1000^2}{12}\right) + 0.000816327\left(\frac{1000^2}{12}\right) \\
&amp;= 28,594.1 + 68.0 = \boxed{28,662.1}
\end{aligned}
$$

31. [Lesson 11]

$$
\begin{aligned}
l_{51} &amp;= l_{50.5}e^{-\mu/2} \\
\mu &amp;= -2\ln(1100/1200) = 0.174023 \\
l_{50} &amp;= l_{50.5}e^{(\mu - 0.01)/2} = 1200e^{0.164023/2} = \boxed{1302.56} \quad \text{(C)}
\end{aligned}
$$

32. [Lesson 59] Let $S$ be aggregate losses for the entire block, $S_1$ be aggregate losses for one small car, and $S_2$ aggregate losses for one large car, so $\operatorname{Var}(S) = 100\operatorname{Var}(S_1) + 50\operatorname{Var}(S_2)$. For small cars, $\mathbf{E}[S_1] = 0.2(2000) = 400$ and for large cars $\mathbf{E}[S_2] = 0.3(1000) = 300$, so

$$
\mathbf{E}[S] = 100(400) + 50(300) = 55,000
$$

We'll use the compound variance formula.

$$
\begin{aligned}
\operatorname{Var}(S_1 \mid \theta) &amp;= (0.2\theta)\left((2000/\theta)^2 + (2000/\theta)^2\right) = \frac{1,600,000}{\theta} \\
\operatorname{Var}(S_1) &amp;= \mathbf{E}\left[\operatorname{Var}(S_1 \mid \theta)\right] + \operatorname{Var}\left(\mathbf{E}[S_1 \mid \theta]\right) \\
&amp;= \mathbf{E}\left[\frac{1,600,000}{\theta}\right] + \operatorname{Var}(400)
\end{aligned}
$$

$$
\begin{aligned}
\mathbf{E}\left[\frac{1,600,000}{\theta}\right] &amp;= \int_{1}^{3} \frac{0.5(1,600,000)\mathrm{d}\theta}{\theta} = 800,000\ln 3 = 878,890 \\
100\operatorname{Var}(S_1) &amp;= 100(878,890) \\
50\operatorname{Var}(S_2) &amp;= 50\left(0.3(1000^2 + 1000^2)\right) = 30,000,000 \\
\sqrt{\operatorname{Var}(S)} &amp;= \sqrt{100(878,890) + 30,000,000} = 10,858 \\
1 - \Phi\left(\frac{60,000 - 55,000}{10,858}\right) &amp;= 1 - \Phi(0.46049) = \boxed{0.3228} \quad \text{(B)}
\end{aligned}
$$

33. [Section 40.2] We'll perform a recursion. Two quarterly premiums of 6.10 are paid during the period [10, 10.4). Due to constant force of mortality, the rate of mortality for any period of length $s$ during the year is $1 - 0.98^s$.

$$
\begin{aligned}
10.4V &amp;= \frac{(10V + P/4)(1.1^{0.4}) + 0.98^{0.25}(P/4)(1.1^{0.15}) - 1000(1 - 0.98^{0.4})(1.1^{-0.6})}{0.98^{0.4}} \\
&amp;= \frac{(205.11 + 6.10)(1.1^{0.4}) + 0.98^{0.25}(6.10)(1.1^{0.15}) - 7.60117}{0.98^{0.4}} = \boxed{219.74} \quad \text{(B)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1531 -->

PRACTICE EXAM 6, SOLUTION TO QUESTION 34
1509

34. [Lesson 54] Since frequency is constant, we just need to set the expected payment per loss equal between 2010 and 2012. In 2010, it is

$$
\mathbf {E} [ X \wedge 1 0 0 0 0 ] - \mathbf {E} [ X \wedge 1 0 0 0 ] = 2 0 0 0 \left(e ^ {- 1 0 0 0 / 2 0 0 0} - e ^ {- 1 0 0 0 0, / 2 0 0 0}\right) = 1 1 9 9. 5 8 5 4
$$

In 2012, $\theta = 2000(1.05^2) = 2205$. Setting 2012's expected payment per loss equal to 1199.5854,

$$
2 2 0 5 \left(e ^ {- 1 0 0 0 / 2 2 0 5} - e ^ {- u / 2 2 0 5}\right) = 1 1 9 9. 5 8 5 4
$$

$$
e ^ {- u / 2 2 0 5} = e ^ {- 1 0 0 0 / 2 2 0 5} - \frac {1 1 9 9 . 5 8 5 4}{2 2 0 5} = 0. 0 9 1 3 6 1
$$

$$
u = - 2 2 0 5 \ln 0. 0 9 1 3 6 1 = \boxed {5 2 7 6. 4 2} \quad (\mathbf {A})
$$

![img-7.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1531-i0-img-7.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1532 -->

PRACTICE EXAM 7, SOLUTION TO QUESTION 1

# Answer Key for Practice Exam 7

|  1 | E  |
| --- | --- |
|  2 | A  |
|  3 | A  |
|  4 | B  |
|  5 | A  |
|  6 | C  |
|  7 | B  |
|  8 | D  |
|  9 | E  |
|  10 | C  |
|  11 | B  |
|  12 | B  |
|  13 | C  |
|  14 | D  |
|  15 | D  |
|  16 | D  |
|  17 | A  |
|  18 | E  |
|  19 | E  |
|  20 | C  |
|  21 | E  |
|  22 | C  |
|  23 | D  |
|  24 | D  |
|  25 | C  |
|  26 | E  |
|  27 | E  |
|  28 | B  |
|  29 | E  |
|  30 | D  |

# Practice Exam 7

1. [Lesson 51] Let $X$ be loss size. The loss elimination ratio is $\frac{\mathbf{E}[X \wedge 20]}{\mathbf{E}[X]}$.

$$
\begin{array}{l}
\mathbf{E}[X] = \int_{0}^{100} (1 - F(x)) \, dx \\
= \int_{0}^{100} 1 - \left(\frac{3}{4} \left(\frac{x}{100}\right)^{1/4} + \frac{1}{4} \left(\frac{x}{100}\right)^{1/2}\right) \, dx \\
= 100 - \left(\frac{3}{4}\right) \left(\frac{4}{5}\right) (100) - \left(\frac{1}{4}\right) \left(\frac{2}{3}\right) (100) = 23 \frac{1}{3}
\end{array}
$$

We will use equation (49.6) to evaluate $\mathbf{E}[X \wedge 20]$.

$$
\mathbf{E}[X \wedge 20] = \int_{0}^{20} \left(1 - \left(\frac{3}{4} \left(\frac{x}{100}\right)^{1/4} + \frac{1}{4} \left(\frac{x}{100}\right)^{1/2}\right)\right) \, dx
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1533 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 2-3
1511

$$
\begin{array}{l}
= 20 - \left(\frac{3}{4}\right) \left(\frac{4}{5}\right) \left(\frac{20^{5/4}}{100^{1/4}}\right) - \left(\frac{1}{4}\right) \left(\frac{2}{3}\right) \left(\frac{20^{3/2}}{100^{1/2}}\right) \\
= 20 - 8.0249 - 1.4907 = 10.4844 \\
\end{array}
$$

$$
\mathrm{LER} = \frac{10.4844}{23\frac{1}{3}} = \boxed{0.4493} \quad \text{(E)}
$$

2. [Lesson 7] For each life, $_{4/4}q_{44} = _{4}p_{44} - _{8}p_{44}$ and $_{t}p_{44} = e^{-tK}$, so $_{4/4}q_{44} = e^{-4K} - e^{-8K}$. We integrate this over $K$'s distribution.

$$
\begin{array}{l}
_{4/4}q_{44} = \int_{0}^{\infty} \left(e^{-4K} - e^{-8K}\right) \left(100e^{-100K}\right) dK \\
= 100 \int_{0}^{\infty} \left(e^{-104K} - e^{-108K}\right) dK \\
= 100 \left(\frac{1}{104} - \frac{1}{108}\right) = \boxed{0.035613} \quad \text{(A)}
\end{array}
$$

3. [Section 17.2] The death benefit in year $k$ is $1000(1.03^{k-1})$. We'll calculate the first two moments.

$$
\mathbf{E}[Z] = \sum_{k=0}^{19} (1000)(1.03^{k})(0.995^{k})(0.92^{k+1})(0.005) = 5(0.92) \sum_{k=0}^{19} \left((1.03)(0.995)(0.92)\right)^{k}
$$

The geometric series has ratio $(1.03)(0.995)(0.92) = 0.942862$

$$
\begin{array}{l}
\mathbf{E}[Z] = 4.6 \left(\frac{1 - 0.942862^{20}}{1 - 0.942862}\right) = 55.6872 \\
\mathbf{E}[Z^2] = \sum_{k=0}^{19} (1000^2)(1.03^{2k})(0.995^k)(0.92^{2(k+1)})(0.005) \\
= 5000(0.92^2) \sum_{k=0}^{19} \left((1.03^2)(0.995)(0.92^2)\right)^{k} \\
= 5000(0.92^2) \sum_{k=0}^{19} 0.893456^{k} = 35,547 \\
= 5000(0.92^2) \left(\frac{1 - 0.893456^{20}}{1 - 0.893456}\right) = 35,547 \\
\end{array}
$$

$$
\operatorname{Var}(Z) = 35,547 - 55.6872^2 = \boxed{32,446} \quad \text{(A)}
$$

As an alternative, you may use the formula for term insurance with constant mortality rate

$$
A_{\text{1:m}}^1 = \frac{q}{q + i} (1 - {}_nE_x)
$$

In our case, the equivalent $i$, taking the 1.03 factor on the insurance into account, is

$$
\begin{array}{l}
(1.03)(0.92) = 0.9476 \\
i' = \frac{1}{0.9476} - 1 = 0.0552976 \\
(1.03^2)(0.92^2) = 0.8979458 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1534 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 4-5

$$
{ } ^ { 2 } i ^ { \prime } = \frac { 1 } { 0 . 8 9 7 9 4 5 8 } - 1 = 0 . 1 1 3 6 5 3 0
$$

At this interest rate

$$
A _ {3 5: \overline {{5 0 1}}} ^ {1} = \frac {0 . 0 0 5}{0 . 0 6 0 2 9 7 6} \left(1 - \left((0. 9 4 7 6) (0. 9 9 5)\right) ^ {2 0}\right) = 0. 0 5 7 3 5 7 8 2
$$

$$
{ } ^ { 2 } A _ { 3 5 : \overline { { 5 0 1 } } } ^ { 1 } = \frac { 0 . 0 0 5 } { 0 . 1 1 8 6 5 3 0 } \left( 1 - \left( ( 0 . 8 9 7 9 4 5 8 ) ( 0 . 9 9 5 ) \right) ^ { 2 0 } \right) = 0 . 0 3 7 7 1 2 2 2
$$

However, these values assume an insurance of 1.03 in the first year, whereas the actual insurance in the first year is 1, so they must be divided by 1.03 and $1.03^{2}$ respectively. The results, after multiplying by 1000 and $1000^{2}$, are

$$
\mathbf {E} [ Z ] = \frac {1 0 0 0}{1 . 0 3} (0. 0 5 7 3 5 7 8 2) = 5 5. 6 8 7 2
$$

$$
\mathbf {E} [ Z ^ {2} ] = \left(\frac {1 0 0 0}{1 . 0 3}\right) ^ {2} (0. 0 3 7 7 1 2 2 2) = 3 5, 5 4 7
$$

which are the same as above.

4. [Lesson 8] Gompertz's law is $\mu_{x} = Bc^{x} = 0.002(1.03^{x})$. We have

$$
\begin{array}{l} { } _ { t } p _ { 4 5 } = \exp \left( - \int _ { 4 5 } ^ { 4 5 + t } 0 . 0 0 2 ( 1 . 0 3 ^ { u } ) \mathrm { d } u \right) \\ = \exp \left(- \frac {0 . 0 0 2 (1 . 0 3 ^ {4 5 + t} - 1 . 0 3 ^ {4 5})}{\ln 1 . 0 3}\right) \\ \end{array}
$$

and we want to set this equal to 0.6, since the $40^{\mathrm{th}}$ percentile of future lifetime corresponds to a $40\%$ chance of dying before that time, or a $60\%$ probability of survival to that time. We log the expression and set it equal to $\ln 0.6$.

$$
\begin{array}{l} - \frac {0 . 0 0 2 (1 . 0 3 ^ {4 5 + t} - 1 . 0 3 ^ {4 5})}{\ln 1 . 0 3} = \ln 0. 6 \\ 1. 0 3 ^ {4 5 + t} = - \frac {(\ln 0 . 6) (\ln 1 . 0 3)}{0 . 0 0 2} + 1. 0 3 ^ {4 5} = 1 1. 3 3 1 2 9 \\ 4 5 + t = \frac {\ln 1 1 . 3 3 1 2 9}{\ln 1 . 0 3} = 8 2. 1 2 6 7 4 \\ t = \boxed {3 7. 1 2 6 7 4} \quad (\mathbf {B}) \\ \end{array}
$$

5. [Lesson 32] The probability of death in the first 10 years, when the future net loss is negative, is

$$
{ } _ { 1 0 } q _ { x } = 1 - e ^ { - 1 0 \mu } = 1 - e ^ { 0 . 1 } = 0 . 0 9 5 1 6 3
$$

Thus the future loss at $T_{x} = 10$ is the $9.5163^{\mathrm{rd}}$ percentile. The $80^{\mathrm{th}}$ percentile of future loss will occur for $T_{x} > 10$. It will occur for $T_{x} = t$, where $t$ is the time for which $_{10}p_x - {}_tp_x = 0.2$, or $_{tp_x} = {}_{10}p_x - 0.2$, as long as the loss is greater than 0 at $t$. Solving for $t$,

$$
\begin{array}{l} { } _ { t } p _ { x } = 1 - 0 . 0 9 5 1 6 3 - 0 . 2 = 0 . 7 0 4 8 3 7 \\ e ^ {- 0. 0 1 t} = 0. 7 0 4 8 3 7 \\ \end{array}
$$

The future loss for $T_{x} > 10$ is

$$
b e ^ {- 0. 0 5 t} - P \left(\frac {1 - e ^ {- 0 . 0 5 t}}{0 . 0 5}\right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1535 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 6-7
1513

and

$$
P = \frac {b \mu / (\mu + \delta) (e ^ {- 1 0 (\mu + \delta)})}{1 / (\mu + \delta)} = b (0. 0 1) e ^ {- 0. 6}
$$

so the future loss at issue is $b$ times

$$
e ^ {- 0. 0 5 t} \left(1 + 2 0 (0. 0 1 e ^ {- 0. 6})\right) - 2 0 (0. 0 1 e ^ {- 0. 6})
$$

We have $e^{-0.05t} = 0.704837^5 = 0.173958$, so setting this expression times $b$ equal to 50,

$$
\begin{array}{l} \left(0. 1 7 3 9 5 8 (1. 1 0 9 7 6 2) - 0. 1 0 9 7 6 2\right) b = 5 0 \\ b = \frac {5 0}{0 . 0 8 3 2 9 0} = \boxed {6 0 0} \quad (\mathbf {A}) \\ \end{array}
$$

6. [Lesson 63] The likelihood function for payment $x_{i} < 9500$, considering the deductible is $\frac{f(x_{i} + 500)}{1 - F(500)}$, and for payment 9500 it is $\frac{1 - F(10,000)}{1 - F(500)}$. Multiplying these terms together, we get

$$
\begin{array}{l} L (\theta) = \left(\frac {\alpha^ {5} \frac {5 0 0 0 ^ {3 \alpha}}{6 0 0 0 ^ {5 \alpha + 5}}}{\frac {5 0 0 0 ^ {3 \alpha}}{5 5 0 0 ^ {5 \alpha}}}\right) \left(\frac {\alpha^ {3} \frac {5 0 0 0 ^ {3 \alpha}}{8 0 0 0 ^ {3 \alpha + 3}}}{\frac {5 0 0 0 ^ {3 \alpha}}{5 5 0 0 ^ {5 \alpha}}}\right) \left(\frac {\frac {5 0 0 0 ^ {2 \alpha}}{1 5 , 0 0 0 ^ {2 \alpha}}}{\frac {5 0 0 0 ^ {2 \alpha}}{5 5 0 0 ^ {5 \alpha}}}\right) \\ = \frac {\alpha^ {8} (5 5 0 0 ^ {1 0 \alpha})}{6 0 0 0 ^ {5 \alpha + 5} 8 0 0 0 ^ {3 \alpha + 3} 1 5 , 0 0 0 ^ {2 \alpha}} \\ \end{array}
$$

$l(\theta) = 8\ln \alpha +\alpha (10\ln 5500 - 5\ln 6000 - 3\ln 8000 - 2\ln 15,000) +$ constants

$$
\begin{array}{l} \frac {\mathrm {d} l}{\mathrm {d} \alpha} = \frac {8}{\alpha} + 1 0 \ln 5 5 0 0 - 5 \ln 6 0 0 0 - 3 \ln 8 0 0 0 - 2 \ln 1 5, 0 0 0 = 0 \\ \alpha = \boxed {2. 2 4 3 6} \quad (\mathbf {C}) \\ \end{array}
$$

7. [Section 4.1] Let $w$ be the weight of the component with mean 100. Then, comparing the first and second moments,

$$
\begin{array}{l} 1 0 0 w + (1 0 0 + a) (1 - w) = 1 0 4 \\ 2 (1 0 0 ^ {2}) w + 2 (1 0 0 + a) ^ {2} (1 - w) = 1 0, 9 4 4 + 1 0 4 ^ {2} = 2 1, 7 6 0 \\ \end{array}
$$

Let's solve for $a$ and $w$.

$$
\begin{array}{l} (1 0 0 + a) = \frac {1 0 4 - 1 0 0 w}{1 - w} \\ 2 0, 0 0 0 w + 2 (1 - w) \left(\frac {1 0 4 - 1 0 0 w}{1 - w}\right) ^ {2} = 2 1, 7 6 0 \\ 2 0, 0 0 0 w - 2 0, 0 0 0 w ^ {2} + 2 1, 6 3 2 - 4 1, 6 0 0 w + 2 0, 0 0 0 w ^ {2} = 2 1, 7 6 0 - 2 1, 7 6 0 w \\ 1 6 0 w - 1 2 8 = 0 \\ w = 0. 8 \\ a = \frac {1 0 4 - 1 0 0 (0 . 8)}{1 - 0 . 8} - 1 0 0 = 2 0 \\ \end{array}
$$

Use the Law of Total Probability on the two components of the mixture to calculate $\operatorname*{Pr}(X > 150)$.

$$
\Pr (X > 1 5 0) = 0. 8 e ^ {- 1 5 0 / 1 0 0} + 0. 2 e ^ {- 1 5 0 / 1 2 0} = \boxed {0. 2 3 5 8} \quad (\mathbf {B})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1536 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 8-10

8. [Section 42.1] You sell a call and buy a put. By put-call parity,

$$
P - C = K e ^ {- r t} - S = 55 e ^ {- 0.024} - 51 = \boxed{2.6957} \quad (\mathbf{D})
$$

9. [Lesson 64] The likelihood function for each payment size $x_i$ is $f(500 + x_i) / (1 - F(500))$, because of the deductible. For a single-parameter Pareto

$$
f(x) = \frac{\alpha \theta^{\alpha}}{x^{\alpha+1}} \quad \text{and}
$$

$$
1 - F(x) = \frac{\theta^{\alpha}}{x^{\alpha}}
$$

so the likelihood function is

$$
\begin{aligned}
L(\alpha) &amp;= \prod \frac{\frac{\alpha \theta^{\alpha}}{(x_i + 500)^{\alpha+1}}}{\frac{\theta^{\alpha}}{500^{\alpha}}} \\
&amp;= \frac{\alpha^4 (500)^{4\alpha}}{(\prod (x_i + 500))^{\alpha+1}} \\
l(\alpha) &amp;= 4 \ln \alpha + 4\alpha \ln 500 - (\alpha + 1) \ln \prod (x_i + 500) \\
\frac{\mathrm{d}l}{\mathrm{d}\alpha} &amp;= \frac{4}{\alpha} + 4 \ln (500) - \ln (600) (700) (1000) (1500) = 0 \\
\alpha &amp;= \frac{4}{-4 \ln 500 + \ln (600) (700) (1000) (1500)} \\
&amp;= \frac{4}{\ln 10.08} = 1.7312
\end{aligned}
$$

The mean payment size is the average payment per payment, or $e(500)$. For a single parameter Pareto, this has a simple formula: $e(d) = \frac{d}{\alpha - 1} = \frac{500}{\alpha - 1}$. Even if you didn't know this, though, you could derive it from the tables you are given on the exam. Namely,

$$
\begin{aligned}
e(500) &amp;= \frac{\mathbf{E}[X] - \mathbf{E}[X \wedge 500]}{1 - F(500)} \\
&amp;= \left(\frac{\theta^{\alpha}}{(\alpha - 1)500^{\alpha - 1}}\right) \left(\frac{500^{\alpha}}{\theta^{\alpha}}\right) \\
&amp;= \frac{500}{\alpha - 1}
\end{aligned}
$$

So the answer is $\frac{500}{0.7312} = \boxed{684}$. (E)

10. [Lesson 46] Taking quotients of successive columns we get

|  Accident Year | Ratios of Incurred Losses  |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2 | 4/3 | 5/4 | 6/5  |
|  AY1 | 1.37 | 1.14 | 1.21 | 0.98 | 1.04 | 1.02  |
|  AY2 | 1.31 | 1.34 | 0.99 | 1.04 | 1.06 |   |
|  AY3 | 1.79 | 1.05 | 1.01 | 0.97 |  |   |
|  AY4 | 1.25 | 1.11 | 1.05 |  |  |   |
|  AY5 | 1.18 | 1.02 |  |  |  |   |
|  AY6 | 1.31 |  |  |  |  |   |

The diagonal starting at AY1 development year 3/2, 1.21–1.34–1.79, is unusually high relative to other numbers in the same columns. Apparently the company increased its reserves in that year, which is 3 years after AY1, or CY4. (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1537 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 11-14

11. [Lesson 29] The gross premium $G$ is

$$
G \bar{a}_{x: \mathfrak{31}} = 1000 A_{x: \mathfrak{31}}^1 + G (0.38 + 0.02 \bar{a}_{x: \mathfrak{31}}) + 15 + 5 \bar{a}_{x: \mathfrak{31}}
$$

$$
G (1 + 0.96 + 0.90) = 160 + G (0.4 + 0.02(0.96) + 0.02(0.90)) + 20 + 5(0.96) + 5(0.90)
$$

$$
G = \frac{160 + 29.3}{2.86 - 0.4372} = 78.13274
$$

The expected future loss at issue is 0, so the variance is the second moment. The future losses are:

|  Death at t | Probability | Loss | Loss squared  |
| --- | --- | --- | --- |
|  1 | 0.04 | 1000 + 20 - 0.6G = 973.12 | 946,963  |
|  2 | 0.06 | 1000 + 25 - 1.58G = 901.55 | 812,793  |
|  3 | 0.06 | 1000 + 30 - 2.56G = 829.98 | 688,867  |
|  After 3 | 0.84 | 30 - 2.56G = -170.02 | 28,907  |

The variance is

$$
(0.04)(946,963) + (0.06)(812,793) + (0.06)(688,867) + 0.84(28,907) = \boxed{152,260} \quad (\mathbf{B})
$$

12. [Lesson 6] $0.07508 = _{2}q_{52} = (d_{52} + d_{53}) / l_{52} = 72 / l_{52}$, so $l_{52} = 72 / 0.07508 = 959$. But $l_{52} = l_{50} - d_{50} - d_{51} = 1000 - 20 - d_{51}$, so $d_{51} = \boxed{21}$. (B)

13. [Section 56.2] Back out $a$ and $b$.

$$
\begin{array}{l}
a + \frac{b}{2} = \frac{0.18}{0.6} = 0.3 \\
a + \frac{b}{3} = \frac{0.072}{0.18} = 0.4 \\
\frac{b}{6} = -0.1 \\
b = -0.6 \\
a - 0.3 = 0.3 \\
a = 0.6 \\
\end{array}
$$

Then $\beta / (1 + \beta) = 0.6$, so $\beta = 1.5$, and since $b = -a$, then $r - 1 = -1$ and $r = 0$, making $N$ logarithmic. For a logarithmic distribution,

$$
p_1^T = \frac{\beta}{(1 + \beta) \ln(1 + \beta)} = \frac{0.6}{\ln 2.5} = 0.654814
$$

and since $p_1^M = (1 - p_0^M)p_1^T$, it follows that $1 - p_0^M = 0.6 / 0.654814$ and $p_0^M = \boxed{0.0837}$. (C)

14. [Lesson 53] The $90^{\text{th}}$ percentile of the lognormal is $e^{3+1.282(2)} = e^{5.564}$. The partial expectation for $x > e^{5.564}$ is

$$
\begin{array}{l}
e^{\mu + 0.5\sigma^2} \left(1 - \Phi\left(\frac{\ln x - \mu - \sigma^2}{\sigma}\right)\right) = e^{3+0.5(2^2)} \left(1 - \Phi\left(\frac{5.564 - 3 - 2^2}{2}\right)\right) \\
= 148.413(1 - \Phi(-0.72)) \\
= 148.413(0.7642) = 113.4 \\
\end{array}
$$

Dividing by the probability of being above the $90^{\text{th}}$ percentile (0.1), we get $\boxed{1134}$ as the final answer. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1538 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 15-18

15. [Lesson 59] $\mathbf{E}[N] = 0.5$, $\operatorname{Var}(N) = 0.5(1)(2) = 1$, $\mathbf{E}[X] = 500$, $\mathbf{E}\left[X^2\right] = 1,000,000$, $\operatorname{Var}(X) = 750,000$.

$$
\mathbf{E}[S] = (0.5)(500) = 250
$$

$$
\operatorname{Var}(S) = (0.5)(750,000) + (1)(500^2) = 625,000
$$

$$
\frac{150 - \mathbf{E}[S]}{\sqrt{\operatorname{Var}(S)}} = \frac{-100}{790.569} = -0.126
$$

$$
\Phi(-0.126) = \Phi(-0.13) = 1 - 0.5517 = \boxed{0.4483} \quad (\mathbf{D})
$$

Note: the normal approximation would not be used in real life in this example due its high probability of being below 0.

16. [Section 38.1] We will need mortality rates for half years.

$$
{}_{0.5} q_{60} = 0.5(0.00985) = 0.004925
$$

$$
{}_{0.5} q_{59.5} = \frac{0.5(0.00925)}{1 - 0.5(0.00925)} = 0.004646
$$

Now we do two recursions: from time 10.5 to time 10 and from time 10 to time 9.5.

$$
\frac{(_{10}V + P)(1 + i)^{0.5} - 10,000 v^{0.5}(_{0.5} q_{60})}{1 - {}_{0.5} q_{60}} = 2482
$$

$$
\frac{(_{10}V + 220)(1.04^{0.5}) - 10,000(0.004925/1.04^{0.5})}{1 - 0.004925} = 2482
$$

$$
{}_{10}V = \frac{2482(1 - 0.004925) + 49.25/1.04^{0.5}}{1.04^{0.5}} - 220 = 2249.17
$$

$$
{}_{9.5}V = \frac{2249.17(1 - 0.004646) + 20,000(0.004646)}{1.04^{0.5}} = \boxed{2286.37} \quad (\mathbf{D})
$$

17. [Section 24.1] Calculate annuities—due for commissions. Since $40\%$ of agents terminate in the first year, $q_0 = 0.4$ and $p_0 = 0.6$.

$$
\bar{a}_{0:\overline{11}} = 1
$$

$$
\bar{a}_{0:\overline{21}} = 1 + \frac{0.6}{1.06} = 1.566038
$$

$$
{}_1 E_0 = \frac{0.6}{1.06} = 0.566038
$$

$$
{}_2 E_0 = \frac{0.4}{1.06^2} = 0.355999
$$

and then use the formulas to make them continuous:

$$
\bar{a}_{0:\overline{11}} = \alpha(\infty) \bar{a}_{0:\overline{11}} - \beta(\infty) (1 - {}_1 E_0)
$$

$$
= 1.00028(1) - 0.50985(1 - 0.566038) = 0.779024
$$

$$
\bar{a}_{0:\overline{21}} = 1.00028(1.566038) - 0.50985(1 - 0.355999) = 1.238020
$$

The compensation program pays persisting agents (in other words, it pays a continuous life annuity) at a rate of $0.25(50,000) = 12,500$ in the first year and $0.15(100,000) = 15,000$ in the second year. So its expected present value is

$$
15,000 \bar{a}_{0:\overline{21}} - 2500 \bar{a}_{0:\overline{11}} = 15,000(1.238020) - 2500(0.779024) = \boxed{16,622.74} \quad (\mathbf{A})
$$

18. [Lesson 5] (E) Instead, immediate needs annuities are offered in the UK.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1539 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 19-20

19. [Section 23.1] Since the interest rate is 0, the expected present value of the annuity is

$$
(I \bar {a}) _ {x} = \sum_ {k = 0} ^ {\infty} (k + 1) v ^ {k} _ {k} p _ {x} = \sum_ {k = 0} ^ {\infty} (k + 1) _ {k} p _ {x} = 1 + \sum_ {k = 1} ^ {\infty} k _ {k} p _ {x} + \sum_ {k = 1} ^ {\infty} _ {k} p _ {x}
$$

We are given that  $\mathbf{E}[K_x] = 40$  and  $\mathrm{Var}(K_x) = 560$ , so  $\mathbf{E}[K_x^2] = 560 + 40^2 = 2160$ . By formula (9.18),

$$
\sum_ {k = 1} ^ {\infty} _ {k} p _ {x} = 4 0
$$

and by formula (9.20),

$$
\sum_ {k = 1} ^ {\infty} (2 k - 1) _ {k} p _ {x} = 2 1 6 0
$$

so

$$
\sum_ {k = 1} ^ {\infty} k _ {k} p _ {x} = \frac {2 1 6 0 + 4 0}{2} = 1 1 0 0
$$

$$
(I \bar {a}) _ {x} = 1 + 1 1 0 0 + 4 0 = \boxed {1 1 4 1} \quad (\mathbf {E})
$$

20. [Lesson 28] Break up the insurance into a term insurance to 60 followed by whole life.

$$
\bar {A} _ {4 0} = \bar {A} _ {4 0: \overline {{2 0 1}}} ^ {1} + _ {2 0} E _ {4 0} \bar {A} _ {6 0}
$$

$\bar{A}_{60}$  is a whole life insurance with uniform mortality through  $\omega = 120$  so

$$
\bar {A} _ {6 0} = \frac {1 - e ^ {- 0 . 0 2 (6 0)}}{0 . 0 2 (6 0)} = 0. 5 8 2 3 3 8
$$

By linear interpolation,  $F_{0}(40) = \frac{2}{3} (0.2) = \frac{0.4}{3}$ , so

$$
{ } _ { 2 0 } p _ { 4 0 } = \frac { S _ { 0 } ( 6 0 ) } { S _ { 0 } ( 4 0 ) } = \frac { 0 . 8 } { 1 - 0 . 4 / 3 } = \frac { 1 2 } { 1 3 }
$$

so that  $20q_{40} = 1 / 13$  and we can treat mortality as if it is uniform with  $\omega = 40 + (13)(20) = 40 + 260$ . Using the uniform mortality formulas for the EPV of a term policy,

$$
\bar {A} _ {4 0: \overline {{2 0 1}}} ^ {1} = \frac {1 - e ^ {- 0 . 0 2 (2 0)}}{0 . 0 2 (2 6 0)} = 0. 0 6 3 4 0 0
$$

Also,

$$
{ } _ { 2 0 } E _ { 4 0 } = \frac { 1 2 } { 1 3 } e ^ { - 0 . 0 2 ( 2 0 ) } = 0 . 6 1 8 7 5 7
$$

Thus the net single premium for the insurance is

$$
\bar {A} _ {4 0} = 0. 0 6 3 4 0 0 + (0. 6 1 8 7 5 7) (0. 5 8 2 3 3 8) = 0. 4 2 3 7 2 6
$$

and the annual net premium is

$$
\begin{array}{l} P = \frac {\delta \bar {A} _ {4 0}}{1 - \bar {A} _ {4 0}} \\ = \frac {0 . 0 2 (0 . 4 2 3 7 2 6)}{1 - 0 . 4 2 3 7 2 6} = \boxed {0. 0 1 4 7 0 6} \quad (\mathbf {C}) \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1540 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 21-23

21. [Lesson 43] The tree is odd in that the up and down movements vary by node, so that the risk-neutral probabilities vary by node. Therefore, we'll subscript the risk-neutral probabilities, with 0 for the probability at the original node and $d$ for the lower node after 6 months. The risk-neutral probability at the upper node doesn't matter since the payoff is 0 at both of the upper terminal nodes.

$$
q_0 = \frac{e^{0.025} - 0.8}{1.2 - 0.8} = 0.563288
$$

$$
q_d = \frac{e^{0.025} - 0.75}{1.25 - 0.75} = 0.550630
$$

At the terminal nodes, the payoffs are 0, 0, and 15 respectively. Therefore the price of the put option is

$$
e^{-0.05}(1 - 0.563288)(1 - 0.550630)(15) = \boxed{2.8001} \quad \text{(E)}
$$

22. [Lesson 64] See the exponential shortcut in Example 64A on page 1213, and the paragraph before the example. The exposure for the payments $x_i$ below 9500 is $x_i$, because the deductible is already taken into account in the payment size, so the sum of these exposures is $10(2000) = 20,000$. The exposure for each of the six payments of 9500 is 9500 for the same reason. So the total exposure is $10(2000) + 6(9500) = 77,000$. Dividing by the number of uncensored claims, 10, the answer is $\frac{77,000}{10} = \boxed{7700}$. (C)

You could do the problem from first principles too. The likelihood function is $\frac{f(x_i + 500)}{1 - F(500)}$ for the payments $x_i$ (after the deductible) below 9500, and $\frac{1 - F(10,000)}{1 - F(500)}$ for the truncated payments of 9500. Then

$$
\begin{aligned}
L(\theta) = \frac{\left(\frac{1}{\theta^{10}}\right) e^{-\left(\sum_{i=1}^{10} (x_i + 500) - 6(10,000)\right)}}{e^{-(500/\theta)^{16}}} \\
= \left(\frac{1}{\theta^{10}}\right) e^{\left[-10(2000) - 10(500) - 6(10,000) + 16(500)\right] / \theta} \\
= \left(\frac{1}{\theta^{10}}\right) e^{-77,000 / \theta}
\end{aligned}
$$

$$
\begin{aligned}
l(\theta) = -10 \ln \theta - \frac{77,000}{\theta} \\
\frac{\mathrm{d}l}{\mathrm{d}\theta} = -\frac{10}{\theta} + \frac{77,000}{\theta^2} = 0 \\
\theta = \boxed{7700} \quad \text{(C)}
\end{aligned}
$$

23. [Lesson 44] We must back out $\sigma \sqrt{t}$. Let $x = \sigma \sqrt{t}$.

$$
\begin{aligned}
d_1 = N^{-1}(0.82381) = 0.93 \\
\frac{\ln(500/450.43) + 0.5x^2}{x} = 0.93 \\
\ln \frac{500}{450.43} = 0.104405 \\
0.5x^2 - 0.93x + 0.104405 = 0 \\
x = 0.93 \pm \sqrt{0.93^2 - 4(0.104405)(0.5)} = 0.12, 1.74
\end{aligned}
$$

We reject 1.74 since it is greater than 1.

$$
\begin{aligned}
d_2 = 0.93 - 0.12 = 0.81 \\
\Phi(d_2) = \Phi(0.81) = 0.79103 \\
C(S, K, t) = 500(0.82381) - 450.43(0.79103) = 55.60
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1541 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 24-26

$$
P(S, K, t) = 450.43(1 - 0.79103) - 500(1 - 0.82381) = 6.03
$$

$$
2C(S, K, t) - P(S, K, t) = 2(55.60) - 6.03 = \boxed{105.17} \quad (\mathbf{D})
$$

Instead of calculating $P(S, K, t)$, you may add $C - P$ to $C(S, K, t)$. By put-call parity, $C - P = 500 - 450.43$.

24. [Section 46.2] The ratios of successive columns and their averages are:

|  Accident Year | Ratios Between Development Year  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2 | 4/3  |
|  AY1 |  | 1.159091 | 1.098039 | 1.035714  |
|  AY2 | 1.066667 | 1.175000 | 1.078014 |   |
|  AY3 | 1.060000 | 1.109434 |  |   |
|  AY4 | 1.071429 |  |  |   |
|  Average | 1.066032 | 1.147842 | 1.088027 | 1.035714  |
|  f_{all} | 1.378896 | 1.293485 | 1.126885 | 1.035714  |
|  1 - 1/f_{all} | 0.274782 | 0.226895 | 0.112598 | 0.034483  |

The reserve is

$$
0.7(60,000(0.274782) + 59,000(0.226895) + 58,000(0.112598) + 55,000(0.034483)) = \boxed{26,811} \quad (\mathbf{D})
$$

25. [Lesson 52] Divide the ILFs by 3.2.

$$
\frac{3.1 - 2.8}{3.2} = \boxed{0.09375} \quad (\mathbf{C})
$$

26. [Lesson 68] Since number of claims and claim sizes are not unconditionally independent, we must use the general formula, equation (66.1) on page 1278. Let $S$ be aggregate claims and $I$ the type of risk. The overall mean is

$$
\mathbf{E}[S] = \mathbf{E}\left[\mathbf{E}[S \mid I]\right] = 0.5((0.1)(3) + (0.2)(6)) = 0.75
$$

The conditional variances are calculated using the compound variance formula:

$$
\begin{array}{l}
\operatorname{Var}(S \mid A) = \mathbf{E}[N \mid A] \operatorname{Var}(X \mid A) + \operatorname{Var}(N \mid A) \mathbf{E}[X \mid A]^2 \\
= (0.1)(4^2) + (0.1^2)(3^2) = 1.69 \\
\end{array}
$$

$$
\operatorname{Var}(S \mid B) = (0.2)(4^2) + (0.1^2)(6^2) = 3.56
$$

We can either calculate the overall second moment and then the overall variance or use the conditional variance formula to calculate the overall variance directly. To calculate using the second moment:

$$
\begin{array}{l}
\mathbf{E}[S^2 \mid A] = \mathbf{E}[S \mid A]^2 + \operatorname{Var}(S \mid A) = 0.3^2 + 1.69 = 1.78 \\
\mathbf{E}[S^2 \mid B] = \mathbf{E}[S \mid B]^2 + \operatorname{Var}(S \mid B) = 1.2^2 + 3.56 = 5 \\
\mathbf{E}[S^2] = 0.5(1.78) + 0.5(5) = 3.39 \\
\end{array}
$$

$$
\operatorname{Var}(S) = 3.39 - 0.75^2 = 2.8275
$$

To calculate using the conditional variance formula:

$$
\begin{array}{l}
\operatorname{Var}(S) = \mathbf{E}\left[\operatorname{Var}(S \mid I)\right] + \operatorname{Var}\left(\mathbf{E}[S \mid I]\right) \\
= 0.5(1.69 + 3.56) + (0.5)(0.5)(1.2 - 0.3)^2 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1542 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 27-29

$$
= 2.625 + 0.2025 = 2.8275
$$

The coefficient of variation squared is $\frac{2.8275}{0.75^2} = 5.02667$. The number of exposures needed for full credibility is

$$
e_F = \left(\frac{1.96}{0.05}\right)^2 (5.02667) = 7724.18
$$

The number of expected claims needed for full credibility is

$$
n_F = e_F \mathbf{E}[N] = (7724.18)(0.15) = 1158.63
$$

The credibility factor for 200 claims is is $Z = \sqrt{200 / 1158.63} = \boxed{0.4155}$. (E)

27. [Lesson 56] For the combination of 5 tyrannosaurs, the distribution is binomial(5,0.6). Each scientist has a 0.5 probability of being over 8000 calories. There are 4 ways to satisfy the conditions:

1. Eat 2 scientists, probability $\binom{5}{2}(0.6^2)(0.4^3) = 0.2304$.
2. Eat 3 scientists, at least one below 8000 calories. Probability of 3 is $\binom{5}{3}(0.6^3)(0.4^2) = 0.3456$. Probability that all 3 are above 8000 calories is $0.5^3$. Multiplying, $(0.3456)(1 - 0.5^3) = 0.3024$.
3. Eat 4 scientists, at least 2 below 8000 calories. Probability of 4 is $\binom{5}{4}(0.6^4)(0.4) = 0.2592$. Probability that 3 or 4 out of 4 are above 8000 calories is $\binom{4}{3}(0.5^4) + \binom{4}{4}(0.5^4) = \frac{5}{16}$. Multiplying, $(0.2592)(1 - \frac{5}{16}) = 0.1782$.
4. Eat 5 scientists, at least 3 below 8000 calories. Probability of 5 is $0.6^5 = 0.07776$. Probability that 3, 4, or 5 scientists are at least 8000 is $\frac{1}{2}$. Multiplying, $0.07776(1 - \frac{1}{2}) = 0.03888$

The total probability is $0.2304 + 0.3024 + 0.1782 + 0.03888 = \boxed{0.74988}$. (E)

28. [Lesson 24] The expected present value of the benefits, by the alternative formula for annuities, is 100 times

$$
\begin{array}{l}
\sum_{k=0}^{\infty} v^{k+0.25} {}_{k+0.25} p_x = v^{0.25} \sum_{k=0}^{\infty} v^k {}_{k} p_x {}_{0.25} p_{x+k} \\
= v^{0.25} \sum_{k=0}^{\infty} v^k {}_{k} p_x (1 - 0.25 q_{x+k}) \\
= v^{0.25} \bar{a}_x - 0.25 v^{0.25} \sum_{k=0}^{\infty} v^k {}_{k} p_x q_{x+k} \\
= v^{0.25} \bar{a}_x - 0.25 v^{-0.75} \sum_{k=0}^{\infty} v^{k+1} {}_{k} q_x \\
= v^{0.25} \bar{a}_x - 0.25 v^{-0.75} A_x \\
\end{array}
$$

We evaluate $A_x$

$$
A_x = 1 - d \bar{a}_x = 1 - 0.08(10) = 0.2
$$

So the expected present value of the annuity is

$$
100 \left(0.92^{0.25}(10) - 0.25 \left(0.92^{-0.75}\right)(0.2)\right) = \boxed{974.05} \tag{B}
$$

29. [Lesson 54] We use the formulas in the tables. For the first moment, use the special formula for $\alpha = k$

$$
\mathbf{E}[X \wedge 10,000] = \theta \left(1 + \ln(10,000 / \theta)\right) = 1000(1 + \ln 10) = 3302.585
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1543 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 30-31

$$
\begin{array}{l}
\mathbf{E} \left[ (X \wedge 10,000)^2 \right] = \frac{\alpha \theta^2}{\alpha - 2} - \frac{2 \theta^{\alpha}}{(\alpha - 2) 10,000^{\alpha - 2}} \\
= -1,000^2 + \frac{2(1,000)}{10,000^{-1}} = 19,000,000 \\
\end{array}
$$

$$
\operatorname{Var}(X \wedge 10,000) = 19,000,000 - 3302.585^2 = 8,092,932
$$

$$
\sqrt{8,092,932} = \boxed{2844.8} \tag{E}
$$

30. [Lessons 15 and 20] The expected values are

$$
\mathbf{E}[Z] = 1000 \left(\frac{\mu}{\mu + \delta}\right) e^{-\pi (\mu + \delta)} = \frac{1000 e^{-1.6}}{4} = 50.4741
$$

$$
\mathbf{E}[Y] = 100 \left(\frac{1}{\mu + \delta}\right) \left(1 - e^{-\pi (\mu + \delta)}\right) = \frac{100 (1 - e^{-1.6})}{0.08} = 997.6294
$$

To calculate $\mathbf{E}[YZ]$, break it down into

$$
\begin{array}{l}
\mathbf{E}[YZ] = _{20} q_{45} \mathbf{E}[YZ \mid T_{45} \leq 20] + _{20} p_{45} \mathbf{E}[YZ \mid T_{45} > 20] \\
= e^{-20\mu} \mathbf{E}[YZ \mid T_{45} > 20] \\
\end{array}
$$

since $(Z \mid T_{45} \leq 20) = 0$. If $T_{45} > 20$, then $Y$ is the constant $100 \bar{a}_{20} \bar{a}_{0.06} = 1164.676$, so $Y$ and $Z$ are conditionally independent (a constant is independent of anything) and

$$
\mathbf{E}[YZ \mid T_{45} > 20] = 1164.676 \mathbf{E}[Z \mid T_{45} > 20] = 1164.676 e^{-20\delta} (1000 \bar{A}_{65})
$$

Therefore,

$$
\begin{array}{l}
\mathbf{E}[YZ] = 1164.676 e^{-20\mu} e^{-20\delta} (1000 \bar{A}_{65}) \\
= 1164.67_{20} E_{45} (1000 \bar{A}_{65}) \\
= 1164.67 \mathbf{E}[Z] \\
= (1164.676)(50.4741) = 58,786 \\
\end{array}
$$

$$
\operatorname{Cov}(Y, Z) = 58,786 - (50.4741)(997.6294) = \boxed{8432} \tag{D}
$$

31. [Lesson 39] We can ignore the first year since the net premium for that year equals the EPV of the benefit for that year. We calculate the net level reserve for a similar policy issued at age 51 with premium changing at age 70. First we calculate the premium $\pi$ for that policy.

$$
\begin{array}{l}
_{19} E_{51} = \frac{_{20} E_{50} (1.05)}{1 - q_{50}} = \frac{0.34824(1.05)}{1 - 0.001331} = 0.36609 \\
_{19} \bar{a}_{51} = _{19} E_{51} \bar{a}_{70} = (0.36609)(12.0083) = 4.3962 \\
\pi = \frac{A_{51}}{\bar{a}_{51} + _{19} \bar{a}_{51}} = \frac{197.80}{16.8461 + 4.3962} = 9.3116 \\
\end{array}
$$

Now we calculate the reserve prospectively.

$$
\begin{array}{l}
_{10} \bar{a}_{60} = _{10} E_{60} \bar{a}_{70} \\
= (0.57864)(12.0083) = 6.9485 \\
_{10} V = 1000 A_{60} - \pi (\bar{a}_{60} + _{10} \bar{a}_{60}) \\
= 290.28 - 9.3116 (14.9041 + 6.9485) = \boxed{86.7970} \tag{E} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1544 -->

PRACTICE EXAM 7, SOLUTIONS TO QUESTIONS 32-34

32. [Lesson 48] Earned premium for AY3 is $235(5000) + 300(5500) = 2,825,000$. Loss ratio for AY3 is

$$
\frac{1,000,000 + 1,200,000}{2,825,000} = 0.778761
$$

Earned premium for AY4 is $235(6000) + 300(6200) = 3,270,000$. Loss ratio for AY4 is

$$
\frac{1,050,000 + 1,460,000}{3,270,000} = 0.767584
$$

The average date for selling a policy with the new rates is $10/1/CY6$ so the average accident date is $4/1/CY7$. We trend from $7/1/CY3$ for AY3, or 3.75 years, and we trend 2.75 years for AY4. The average loss ratio is

$$
0.4(0.778761(1.065^{3.75})) + 0.6(0.767584(1.065^{2.75})) = 0.942112
$$

The indicated rate change is $0.942112 / 0.68 - 1 = \boxed{0.385}$. (B)

33. [Lesson 7] The force of mortality is $\mu_{x} = f_{0}(x) / S_{0}(x)$. The density function $f_{0}(x)$ is negative the derivative of the survival function, or negative the slope of the line segment, so it is

$$
\begin{array}{l}
\frac{1 - 0.9}{30 - 0} = \frac{0.1}{30} \quad \text{between } x = 0 \text{ and } x = 30 \\
\frac{0.9 - 0.7}{60 - 30} = \frac{0.2}{30} \quad \text{between } x = 30 \text{ and } x = 60 \\
\frac{0.7 - 0.2}{90 - 60} = \frac{0.5}{30} \quad \text{between } x = 60 \text{ and } x = 90 \\
\frac{0.2 - 0.15}{100 - 90} = \frac{0.05}{10} \quad \text{between } x = 90 \text{ and } x = 100 \\
\end{array}
$$

The denominator of $\mu_{x}, S_{0}(x)$, decreases for increasing $x$. Since $f_{0}(x)$ increases until 90 and $S_{0}(x)$ decreases until 90, $\mu_{90^{-}}$ will be larger than $\mu_{x}$ for $x < 90$. We must also test $\mu_{100^{-}}$, since although $f_{0}(x)$ is lower in (90, 100) than in (60, 90), $S_{0}(x)$ is also lower. So we calculate:

$$
\begin{array}{l}
\mu_{90^{-}} = \frac{0.5/30}{0.2} = \frac{1}{12} \\
\mu_{100^{-}} = \frac{0.05/10}{0.15} = \frac{1}{30} \\
\end{array}
$$

$\boxed{1/12}$ is the least upper bound. (E)

34. [Lesson 28] Let $P$ be the net premium. We need

$$
P \bar{a}_{x} = 1000_{5i} \bar{A}_{x} + (P)(\bar{I} \bar{A})_{x=5i}^{1}
$$

$$
\bar{a}_{x} = \frac{1}{\mu + \delta} = \frac{1}{0.06} = 16.6667
$$

$$
_{5i} \bar{A}_{x} = \frac{\mu e^{-5(\mu + \delta)}}{\mu + \delta} = \frac{e^{-0.3}}{3} = 0.24694
$$

$$
(\bar{I} \bar{A})_{x=5i}^{1} = \int_{0}^{5} t e^{-0.06t} 0.02 \, dt
$$

As an alternative to integration by parts to evaluate the integral, we'll express the temporary increasing insurance in terms of whole life insurances.

$$
(\bar{I} \bar{A})_{x=5i}^{1} = (\bar{I} \bar{A})_{x} - {}_{5} E_{x}\left((\bar{I} \bar{A})_{x+5} + 5 \bar{A}_{x+5}\right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1545 -->

PRACTICE EXAM 7, SOLUTION TO QUESTION 34
1523

since the two subtracted items cancel out the increasing insurance after the fifth year. For exponential mortality,

$$
(\bar {I} \bar {A}) _ {x} = \int_ {0} ^ {\infty} \mu t e ^ {- (\mu + \delta) t} d t = \frac {\mu}{(\mu + \delta) ^ {2}}
$$

by equation (17.5). Here, $\mu = 0.02$ and $\delta = 0.04$, so $(\bar{I}\bar{A})_x = 0.02 / 0.06^2$. And $\bar{A}_x = \mu / (\mu + \delta) = 0.02 / 0.06$. Also, $sE_x = e^{-0.06(5)}$. So

$$
\begin{array}{l}
(\bar {I} \bar {A}) _ {1. 5 ]} ^ {1} = \frac {0 . 0 2}{0 . 0 6 ^ {2}} - e ^ {- 0. 0 6 (5)} \left(\frac {0 . 0 2}{0 . 0 6 ^ {2}} + \frac {5 (0 . 0 2)}{0 . 0 6}\right) \\
= 5. 5 5 5 5 - 5. 3 5 0 4 = 0. 2 0 5 2 \\
\end{array}
$$

The net premium is

$$
P = \frac {1 0 0 0 _ {5 ]} \bar {A} _ {x}}{\bar {a} _ {x} - (\bar {I} \bar {A}) _ {1 . 5 ]} ^ {1}} = \frac {2 4 6 . 9 4}{1 6 . 6 6 6 7 - 0 . 2 0 5 2} = \boxed {1 5. 0 0 1} \quad \mathrm {(D)}
$$

![img-8.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1545-i0-img-8.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1546 -->

PRACTICE EXAM 8, SOLUTION TO QUESTION 1

# Answer Key for Practice Exam 8

|  1 | B  |
| --- | --- |
|  2 | B  |
|  3 | B  |
|  4 | E  |
|  5 | E  |
|  6 | E  |
|  7 | C  |
|  8 | C  |
|  9 | E  |
|  10 | A  |
|  11 | B  |
|  12 | C  |
|  13 | A  |
|  14 | B  |
|  15 | E  |
|  16 | D  |
|  17 | D  |
|  18 | E  |
|  19 | D  |
|  20 | A  |
|  21 | B  |
|  22 | A  |
|  23 | E  |
|  24 | C  |
|  25 | B  |
|  26 | D  |
|  27 | C  |
|  28 | B  |
|  29 | C  |
|  30 | E  |

# Practice Exam 8

1. [Section 40.2] We'll do two recursions.

$$
\begin{array}{l}
15-3/12V = \frac{(15-2/12V + P)(1.06^{1/12}) - 1/12q_{65-2/12}(10,000)}{1/12p_{65-2/12}} \\
1/12q_{65-2/12} = \frac{(1/12)(0.02132)}{1 - (2/12)(0.02132)} = 0.001783 \\
15-3/12V = \frac{(4285 + 50)(1.06^{1/12}) - 0.001783(10,000)}{1 - 0.001783} = 4346.02 \\
1/12q_{65-3/12} = \frac{(1/12)(0.02132)}{1 - (3/12)(0.02132)} = 0.001786 \\
15-4/12V = \frac{(4346.02 + 50)(1.06^{1/12}) - 0.001786(10,000)(1.06^{-2/12})}{1 - 0.001786} = \boxed{4407.60} \quad (\mathbf{B})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1547 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 2-6
1525

2. [Lesson 53] $X$ and $Y$ only differ by their parameters $\sigma^2$. Both VaR and TVaR are standard deviation premium principles, meaning that they are $\mu + c\sigma$ for an appropriate $c$. From the two values of $\mathrm{VaR}_p$, we get

$$
\sigma_Y = \sigma_X \left(\frac{72 - 40}{60 - 40}\right) = 1.6 \sigma_X
$$

and then

$$
\mathrm{TVaR}_p(X) = 40 + c \sigma_X = 65
$$

$$
\mathrm{TVaR}_p(Y) = 40 + 1.6 c \sigma_X = 40 + 1.6 \left(\frac{65 - 40}{\sigma_X}\right) \sigma_X = \boxed{80} \quad \text{(B)}
$$

3. [Lesson 5] (III) is false. Withdrawal refers to terminating employment, not to withdrawing money. (B)

4. [Lesson 49] Since the average bonus in 2023 is 9.80, the average amount subject to bonus is $9.80 / 0.05 = 196$.

$$
\mathbf{E}[X \wedge 1500] = \frac{\theta}{\alpha - 1} \left(1 - \frac{\theta}{\theta + 1500}\right) = 196
$$

$$
\frac{1500 \theta}{\theta + 1500} = 196
$$

$$
1500 \theta = 196 \theta + 294,000
$$

$$
\theta = \frac{294,000}{1,304} = 225.46
$$

In 2024, inflation increases $\theta$ to $225.46(1.05) = 236.73$. Then, using $X^*$ for inflated spending on restaurants and gas,

$$
0.05 \mathbf{E}[X^* \wedge 1500] = \frac{0.05(1500)(236.73)}{1500 + 236.73} = \boxed{10.22} \quad \text{(E)}
$$

5. [Lesson 5] For 2:6–3:6 there are 6 months of benefits after the waiting period.

For 3:8–4:4 there are 8 months of benefits, since the off time is less than 3 months so no waiting period applies.

For 5:4–10:9 there are 59 months of benefits after the waiting period.

Total months is 73. Multiplying by 5000 we get $\boxed{365,000}$. (E)

6. [Lesson 56] From the tables,

$$
p_1^T = \frac{r \beta}{(1 + \beta)^{r+1} - (1 + \beta)}
$$

and since $p_0 = 0.8$, the modified probability $0.02 = p_1^M = p_1^T (1 - 0.8) = 0.2 p_1^T$, so

$$
0.02 = 0.2 \left(\frac{2 \beta}{(1 + \beta)^3 - (1 + \beta)}\right)
$$

$$
\frac{2}{2 + 3\beta + \beta^2} = \frac{0.02}{0.2} = 0.1
$$

$$
\beta^2 + 3\beta + 2 = \frac{2}{0.1} = 20
$$

$$
\beta^2 + 3\beta - 18 = 0
$$

$$
\beta = \frac{-3 + \sqrt{3^2 + 72}}{2} = 3
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1548 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 7-9

The negative solution to the quadratic is rejected since $\beta$ can't be negative. Now, $a = \frac{\beta}{1 + \beta} = \frac{3}{4} = 0.75$ and $b = (r - 1)a = 0.75$, so

$$
p _ {2} ^ {M} = \left(a + \frac {b}{2}\right) p _ {1} ^ {M} = \frac {9}{8} p _ {1} ^ {M} = \frac {9}{8} (0.02) = \boxed {0.0225} \quad \left(\mathbf {E}\right)
$$

7. [Lesson 28] It is easier to calculate the EPV of an annuity than it is to calculate the EPV of an insurance for this survival function.

$$
{ } _ { 1 } p _ { 4 5 } = \frac { S _ { 0 } ( 4 5 + t ) } { S _ { 0 } ( 4 5 ) }
$$

$$
S _ {0} (4 5) = 0. 7 5 e ^ {- 0. 4 5} + 0. 2 5 e ^ {- 1. 3 5} = 0. 5 4 3 0 3 1
$$

$$
\begin{array}{l} \bar {a} _ {4 5} = \int_ {0} ^ {\infty} v _ {1} ^ {t} p _ {4 5} d t \\ = \frac {1}{0. 5 4 3 0 3 1} \int_ {0} ^ {\infty} e ^ {- 0. 0 5 t} \left(0. 7 5 e ^ {- 0. 0 1 (4 5 + t)} + 0. 2 5 e ^ {- 0. 0 3 (4 5 + t)}\right) d t \\ = \frac {0 . 7 5 e ^ {- 0 . 0 1 (4 5)} / 0 . 0 6 + 0 . 2 5 e ^ {- 0 . 0 3 (4 5)} / 0 . 0 8}{0 . 5 4 3 0 3 1} = 1 6. 1 6 9 3 8 \\ \bar {A} _ {4 5} = 1 - \delta \bar {a} _ {4 5} = 1 - 0. 0 5 (1 6. 1 6 9 3 8) = 0. 1 9 1 5 3 1 \\ \end{array}
$$

$$
\begin{array}{l} \bar {a} _ {4 5: 2 1 1} = \frac {1}{0 . 5 4 3 0 3 1} \int_ {0} ^ {2 0} e ^ {- 0. 0 5 t} \left(0. 7 5 e ^ {- 0. 0 1 (4 5 + t)} + 0. 2 5 e ^ {- 0. 0 3 (4 5 + t)}\right) d t \\ = \frac {0 . 7 5 e ^ {- 0 . 0 1 (4 5)} \left(1 - e ^ {- 0 . 0 6 (2 0)}\right) / 0 . 0 6 + 0 . 2 5 e ^ {- 0 . 0 3 (4 5)} \left(1 - e ^ {- 0 . 0 8 (2 0)}\right) / 0 . 0 8}{0 . 5 4 3 0 3 1} \\ = 1 1. 4 4 7 3 9 \\ \end{array}
$$

$$
P = 1 0 0 0 \left(\frac {0 . 1 9 1 5 3 1}{1 1 . 4 4 7 3 9}\right) = \boxed {1 6. 7 3} \quad \left(\mathbf {C}\right)
$$

8. [Subsection 47.2.4] The on-level factor is $37,920 / 35,000 = 1.083429$. Let $a$ be the proportion of earned premiums in CY3 at the higher rate. Then earned premium in CY3 was $1 - a + 1.12a = 1 + 0.12a$ and at current rates it is $\frac{1.12}{1 + 0.12a}$. So

$$
\begin{array}{l} \frac {1 . 1 2}{1 + 0 . 1 2 a} = 1. 0 8 3 4 2 9 \\ 1 + 0. 1 2 a = \frac {1 . 1 2}{1 . 0 8 3 4 2 9} = 1. 0 3 3 7 5 \\ a = \frac {0 . 0 3 3 7 5}{0 . 1 2} = 0. 2 8 1 2 5 \\ \end{array}
$$

Let $x$ be the proportion of year after the rate increase. Then $a$ is the area of a triangle with base and height $x$:

$$
\begin{array}{l} \frac {x ^ {2}}{2} = 0. 2 8 1 2 5 \\ x = \sqrt {0 . 5 6 2 5} = 0. 7 5 \\ \end{array}
$$

So the rate increase was $1/4$ of a year after the start of the year, or on 4/1/CY3. (C)

9. [Section 46.2] The quotients of consecutive columns are

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1549 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 10-11
1527

|  Accident Year | Ratios  |   |   |
| --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2  |
|  AY3 | 0.97500 | 1.06410 | 0.98795  |
|  AY4 | 1.02667 | 1.10390 |   |
|  AY5 | 1.05882 |  |   |
|  Average | 1.02016 | 1.08400 | 0.98795  |

Cumulative products are $f_{2} = 0.98795$, $f_{1} = (0.98795)(1.08400) = 1.07094$, and $f_{0} = (1.07094)(1.02016) = 1.09253$. The IBNR reserve is loss ratio times:

$$
14,000 \left(1 - \frac{1}{0.98795}\right) + 15,000 \left(1 - \frac{1}{1.07094}\right) + 17,000 \left(1 - \frac{1}{1.09253}\right) = 2,262.64
$$

The loss ratio is $1,403 / 2,262.64 = \boxed{0.6201}$. (E)

10. [Lesson 39] It's easier to calculate the reserve using the retrospective method. For full preliminary term, we treat the policy as a policy issued at age 46. The net premium is

$$
A_{46:\overline{191}}^1 = 0.30692 - \frac{0.27818}{0.94608}(0.53520) = 0.14955
$$

$$
_{191}A_{46} = A_{46} - A_{46:\overline{191}}^1 = 0.30692 - 0.14955 = 0.15737
$$

$$
\tilde{a}_{46:\overline{191}} = 14.5546 - \frac{0.27818}{0.94608}(9.7609) = 11.6846
$$

$$
_{191}\tilde{a}_{46} = 14.5546 - 11.6846 = 2.8700
$$

$$
P(11.6846 + 2(2.8700)) = 2(149.55) + 157.37 = 456.47
$$

$$
P = \frac{456.47}{17.4246} = 26.1970
$$

The present value at age 46 of 9 years of benefits and 9 years of premiums is

$$
A_{46:\overline{91}}^1 = 0.30692 - \frac{0.55764}{0.94608}(0.40848) = 0.06615
$$

$$
\tilde{a}_{46:\overline{91}} = 14.5546 - \frac{0.55764}{0.94608}(12.4220) = 7.2328
$$

The reserve is

$$
\begin{array}{l}
_{10}V^{\mathrm{FPT}} = \frac{P\tilde{a}_{46:\overline{91}} - 2000A_{46:\overline{91}}^1}{9E_{46}} \\
= \frac{26.1970(7.2328) - 2000(0.06615)}{0.55764 / 0.94608} = \boxed{97.00} \tag{A}
\end{array}
$$

11. [Subsection 47.2.4] Let $x$ be the average rate level, the average multiplier of the initial premium, in 2021.

$$
\begin{array}{l}
\frac{8,652,783}{8,000,000} = 1.081598 \\
\frac{1.10}{x} = 1.081598 \\
x = \frac{1.1}{1.081598} = 1.017014 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1550 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 12-15

Now, the isosceles triangle starting at proportion $p$ of the year has area $(1 - p)^2 / 2$. We therefore have

$$
\begin{array}{l}
1 - (1 - p)^2 / 2 + 1.1(1 - p)^2 / 2 = 1.017014 \\
1 + 0.05(1 - p)^2 = 1.017014 \\
(1 - p)^2 = 0.340277 \\
1 - p = 0.58333 \\
p = 0.41667 = \frac{5}{12}
\end{array}
$$

The rate was changed on June 1. (B)

12. [Section 42.1] By put-call parity,

$$
\begin{array}{l}
12.24 - 3.11 = 9.13 = Ke^{-0.04t} - S \\
11.79 - 3.45 = 8.34 = Ke^{-0.08t} - S \\
11.46 - 3.82 = 7.64 = Ke^{-0.12t} - S
\end{array}
$$

Subtracting the second from the first,

$$
0.79 = Ke^{-0.04t}(1 - e^{-0.04t})
$$

Subtracting the third from the second,

$$
0.70 = Ke^{-0.08t}(1 - e^{-0.04t})
$$

Dividing the equation for 0.70 into the equation for 0.79,

$$
\begin{array}{l}
e^{-0.04t} = \frac{70}{79} \\
t = -\frac{\ln \frac{70}{79}}{0.04} = \boxed{3} \quad \text{(C)}
\end{array}
$$

13. [Lesson 7] Multiplying the force of mortality by 2 raises the survival probability to the second power. In the Standard Ultimate Life Table, $4p_{57} = l_{61} / l_{57} = 96,305.8 / 97,435.2 = 0.98841$, so for this question's life, $4p_{57} = 0.98841^2 = 0.97695$ and $4q_{57} = 1 - 0.97695 = \boxed{0.023048}$. (A)

14. [Lesson 15]

$$
\operatorname{Cov}(Z_1, Z_2) = \mathbf{E}[Z_1 Z_2] - \mathbf{E}[Z_1] \mathbf{E}[Z_2]
$$

However, $Z_1 Z_2 = Z_1^2$, since if the person survives 10 years $Z_1 = 0$ and therefore $Z_1 Z_2 = 0 = Z_1^2$, whereas if the person does not survive 10 years then $Z_1 = Z_2$. Using the usual formulas for exponential insurances,

$$
\begin{array}{l}
\mathbf{E}[Z_1] = \frac{\mu}{\mu + \delta}(1 - e^{-\pi(\mu + \delta)}) = \frac{0.02}{0.02 + 0.03}(1 - e^{-0.5}) = 0.157388 \\
\mathbf{E}[Z_2] = \mathbf{E}[Z_1] + e^{-\pi(\mu + \delta)} = 0.157388 + e^{-10(0.02 + 0.03)} = 0.763919 \\
\mathbf{E}[Z_1^2] = \frac{\mu}{\mu + 2\delta}(1 - e^{-\pi(\mu + 2\delta)}) = 0.25(1 - e^{-0.8}) = 0.137668 \\
\operatorname{Cov}(Z_1, Z_2) = 0.137668 - (0.157388)(0.763919) = \boxed{0.017436} \quad \text{(B)}
\end{array}
$$

15. [Lesson 49] First of all,

$$
\operatorname{Var}(X \wedge 50) = \mathbf{E}[(X \wedge 50)^2] - \mathbf{E}[X \wedge 50]^2
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1551 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 16-18
1529

Using what we're given,

$$
\mathbf {E} [ X \wedge 5 0 ] = \int_ {0} ^ {5 0} S (x) d x = 2 7
$$

To calculate  $\mathbf{E}[(X\wedge 50)^2 ]$  , let's use the definition of  $\mathbf{E}[(X\wedge 50)^k ]$  : the integral of  $\min (x^k,50^k)$  times  $f(x)$  , or

$$
\mathbf {E} [ (X \wedge 5 0) ^ {k} ] = \int_ {0} ^ {5 0} x ^ {k} f (x) d x + 5 0 ^ {k} \Pr (X > 5 0)
$$

Then

$$
\Pr (X > 5 0) = 1 - \int_ {0} ^ {5 0} f (x) d x = 1 - 0. 9 = 0. 1
$$

$$
\mathbf {E} [ (X \wedge 5 0) ^ {2} ] = 8 3 0 + 5 0 ^ {2} (0. 1) = 1 0 8 0
$$

$$
\operatorname {V a r} (X \wedge 5 0) = 1 0 8 0 - 2 7 ^ {2} = \boxed {3 5 1} \quad (\mathbf {E})
$$

16. [Lesson 16]

$$
1 0 0 0 v ^ {T} <   6 0 0 \Rightarrow T \ln v <   \ln 0. 6 \Rightarrow T > \frac {\ln 0 . 6}{- \ln 1 . 0 5} = 1 0. 4 6 9 8
$$

Since the payment is made at the end of the half-year,  $Z < 600$  whenever  $T > 10$ . We need  $_{10}p_{85}$ .

$$
{ } _ { 1 0 } p _ { 8 5 } = \frac { l _ { 9 5 } } { l _ { 8 5 } } = \frac { 2 1 , 1 7 8 . 3 } { 6 1 , 1 8 4 . 1 } = \boxed { 0 . 3 4 6 1 } \quad ( \mathbf { D } )
$$

17. [Lesson 63]

$$
\ln f (x) = \ln \tau + \tau \ln \theta - \tau \ln x - \left(\frac {\theta}{x}\right) ^ {\tau} - \ln x
$$

$$
l (\tau , \theta) = n \ln \tau + n \tau \ln \theta - \tau \sum \ln x _ {i} - \sum \left(\frac {\theta}{x _ {i}}\right) ^ {\tau} - \sum \ln x _ {i}
$$

$$
\frac {\partial l}{\partial \tau} = \frac {n}{\tau} + n \ln \theta - \sum \ln x _ {i} - \sum (\theta / x _ {i}) ^ {\tau} \ln (\theta / x _ {i}) \quad (\mathbf {D})
$$

18. [Lesson 48] Average time of accident is  $7/1/CY3$  and average accident for new rates is at  $7/1/CY6$ , so there are 3 years of trend. Effective loss ratio is

$$
\frac {6 5 0 , 0 0 0 (1 . 0 6 ^ {3})}{1 , 0 0 0 , 0 0 0} = 0. 7 7 4 1 6 0
$$

Fixed expense ratio is

$$
\frac {5 0}{1 , 0 0 0 , 0 0 0 / 5 0 0} = 0. 0 2 5
$$

Indicated rate change is

$$
\frac {0 . 7 7 4 1 6 0 + 0 . 0 2 5}{0 . 6 6} - 1 = \boxed {0. 2 1 0 8} \quad (\mathbf {E})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1552 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 19-21

19. [Lesson 7] When the force of mortality is multiplied by a constant, the survival probability is raised to that constant. So the expected number of male survivors is $(l_x$ is from the Standard Ultimate life Table.)

$$
50 \left(\frac {l _ {35}}{l _ {30}}\right) ^ {1.25} = \left(\frac {99556.7}{99727.3}\right) ^ {1.25} = 49.537464
$$

and the number of female survivors is

$$
50 \left(\frac {l _ {35}}{l _ {30}}\right) ^ {1.25} = \left(\frac {99556.7}{99727.3}\right) ^ {0.75} = 49.721963
$$

The proportion of male deaths is

$$
\frac {50 - 49.537464}{(50 - 49.537464) + (50 - 49.721963)} = \boxed{0.6246} \quad \text{(D)}
$$

You would get the correct answer choice if you crudely approximated this as a ratio of the mortality multipliers, $1.25 / (1.25 + 0.75)$.

20. [Lesson 56] Claim counts are from an $(a,b,0)$ class distribution with $a = 0.6$ and $b = 0.3$, so it is negative binomial and

$$
a = \frac {\beta}{1 + \beta}
$$

$$
0.6 = \frac {\beta}{1 + \beta}
$$

$$
\beta = 1.5
$$

$$
b = (r - 1) a
$$

$$
0.3 = (r - 1) 0.6
$$

$$
r = 1.5
$$

$$
\mathbf {E} [ N ] = r \beta = (1.5) (1.5) = 2.25
$$

$$
\operatorname {Var} (N) = r \beta (1 + \beta) = 2.25 (2.5) = 5.625
$$

For the Pareto,

$$
\mathbf {E} [ X ] = \frac {1000}{2} = 500
$$

$$
\operatorname {Var} (X) = \frac {2 (1000^{2})}{(2) (1)} - 500^{2} = 750,000
$$

By the compound variance formula,

$$
\operatorname {Var} (S) = 2.25 (750,000) + 5.625 (500^{2}) = \boxed{3,093,750} \quad \text{(A)}
$$

21. [Lesson 49] Let $X$ be loss size. By the double expectation formula,

$$
\mathbf {E} [ X ] = \mathbf {E} [ X \mid X \leq 1000 ] \Pr (X \leq 1000) + \mathbf {E} [ X \mid X > 1000 ] \Pr (X > 1000)
$$

$$
1380 = 500x + 2700(1 - x)
$$

where $x = \operatorname*{Pr}(X\leq 1000)$. Then

$$
2700 - 2200x = 1380
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1553 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 22-23

$$
2200x = 1320
$$

$$
x = 0.6
$$

Using double expectation again,

$$
\begin{array}{l}
\mathbf{E}[(X - 1000)_+] = \mathbf{E}[(X - 1000)_+ \mid X \leq 1000]x + \mathbf{E}[(X - 1000)_+ \mid X > 1000](1 - x) \\
= (0)(0.6) + (2700 - 1000)(1 - 0.6) = \boxed{680} \quad (\mathbf{B})
\end{array}
$$

22. [Lesson 38] Using recursion,

$$
\begin{array}{l}
{}^1V = 1.06P - 0.02(1000) = 1.06P - 20 \\
{}^2V = \dfrac{1.06(1.06P - 20 + P) - 0.04(2000)}{1 - 0.04} \\
1010(0.96) = 2.1836P - 21.2 - 80 \\
2.1836P = 1070.8 \\
P = \boxed{490.38} \quad (\mathbf{A})
\end{array}
$$

23. [Lesson 22] We start by calculating the moments of a 20-year temporary life annuity-due. The first moment is

$$
\begin{array}{l}
\tilde{a}_{x:\overline{20}} = \sum_{j=0}^{19} \left((0.99)(0.94)\right)^j \\
= \dfrac{1 - ((0.99)(0.94))^{20}}{1 - (0.99)(0.94)} = 10.990203
\end{array}
$$

To calculate the variance of an annuity, as usual, we first calculate $A_{x:\overline{20}}$ and $^2A_{x:\overline{20}}$.

$$
\begin{array}{l}
A_{x:\overline{20}} = 1 - d\tilde{a}_{x:\overline{20}} = 1 - (0.06)(10.990203) = 0.3405878 \\
{}^2A_{x:\overline{20}}^1 = 0.01(0.94^2) \sum_{j=0}^{19} \left((0.99)(0.94)^2\right)^j \\
= 0.01(0.94^2) \left(\dfrac{1 - ((0.99^{20})(0.94^{40}))}{1 - (0.99)(0.94^2)}\right) = 0.0656981 \\
{}^2A_{x:\overline{20}}^2 = (0.99^{20})(0.94^{40}) = 0.0688364 \\
{}^2A_{x:\overline{20}} = 0.0656981 + 0.0688364 = 0.1345345
\end{array}
$$

Let $Y$ be the present value random variable of a 20-year annuity due.

$$
\begin{array}{l}
\operatorname{Var}(Y) = \dfrac{^2A_{Y:\overline{20}} - (A_{Y:\overline{20}})^2}{d^2} \\
= \dfrac{0.1345345 - 0.3405878^2}{0.06^2} = 5.14846
\end{array}
$$

The expected value of 1000 alumni, 100 per year apiece, accumulated 20 years, is

$$
\dfrac{(1000)(100)(10.990203)}{0.94^{20}} = 3,788,337.
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1554 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 24-27

The variance is

$$
\frac{(1000)(100^2)(5.14846)}{0.94^{40}} = 611,730,000
$$

and the standard deviation is $\sqrt{611,730,000} = 24,733$. Note that when calculating the fund per original alumnus, we don't divide by $20p_z$ when accumulating, since that would result in the fund per surviving alumnus, and we would then also multiply 1000 by $20p_z$, leading to the same result.

The $k$ requested by the question is

$$
3,788,337 - 1.645(24,733) = \boxed{3,748,000}. \quad (\mathbf{E})
$$

24. [Lesson 16] The warranty's present value decreases with time since $0.03 < i$, so we want the $40^{\text{th}}$ percentile of time-to-failure, or $F(t) = 0.4$, $S(t) = 0.6$, which for this distribution means

$$
\begin{array}{l}
\frac{3}{3 + t} = 0.6 \\
3 = 1.8 + 0.6t \\
t = 2 \\
\end{array}
$$

The present value given $T = 2$ is $300(1.03^2 / 1.05^2) = \boxed{288.68}$. (C)

25. [Lesson 12]

$$
\begin{array}{l}
p_{[50]} = 0.9958 \\
{}_{2}p_{[50]} = (0.9958)(1 - 0.0062) = 0.989626 \\
{}_{3}p_{[50]} = 0.989626(1 - 0.0084) = 0.981313 \\
c_{[50]:3]} = 0.9958 + 0.989626 + 0.981313 = \boxed{2.9667} \quad (\mathbf{B})
\end{array}
$$

26. [Lesson 66] By double expectation, the overall expected value is $\mathbf{E}[N] = \mathbf{E}\big[\mathbf{E}[N\mid \theta ]\big] = \mathbf{E}[\theta ] = 0.2$. By the conditional variance formula, the overall variance is

$$
\begin{array}{l}
\operatorname{Var}(N) = \mathbf{E}[\operatorname{Var}(N \mid \theta)] + \operatorname{Var}(\mathbf{E}[N \mid \theta]) \\
= \mathbf{E}[2\theta^2] + \operatorname{Var}(\theta) \\
= 2(\operatorname{Var}(\theta) + \mathbf{E}[\theta]^2) + \operatorname{Var}(\theta) \\
= 2(0.6 + 0.2^2) + 0.6 = 1.88 \\
\end{array}
$$

By the general formula for full credibility, the number of exposures needed for full credibility is

$$
n_0 \mathrm{CV}^2 = \left(\frac{1.96}{0.1}\right)^2 \left(\frac{1.88}{0.2^2}\right) = \boxed{18,056} \quad (\mathbf{D})
$$

27. [Lesson 29]

$$
\begin{array}{l}
G\left(\bar{a}_{55} + {}_{20}E_{55}\bar{a}_{75}\right) = 10,000A_{55} + 6\bar{a}_{55} + 74 + G\left(0.04(\bar{a}_{55} + {}_{20}E_{55}\bar{a}_{75}) + 0.51 + 0.45_{20}E_{55}\right) \\
\bar{a}_{55} + {}_{20}E_{55}\bar{a}_{75} = 2\bar{a}_{55} - \bar{a}_{55:20} = 2(16.0599) - 12.6737 = 19.4461 \\
G = \frac{2352.4 + 6(16.0599) + 74}{19.4461(0.96) - 0.51 - 0.45(0.32819)} = \boxed{140.07} \quad (\mathbf{C})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1555 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 28-30

28. [Lesson 43] The stock price after one up and one down is $49(1.1)(0.94) = 50.666$. Thus the option only pays off after two downs: $49(0.94^2) = 43.2964$ and it then pays $50 - 43.2964 = 6.7036$.

The risk-neutral probability of an up is

$$
q = \frac{e^{0.015} - 0.94}{1.1 - 0.94} = 0.4695
$$

The price of the option is $e^{-0.03}(1 - 0.4695)^2(6.7036) = \boxed{1.8311}$. (B)

29. [Section 33.1] To simplify the numbers, let's work it out for an annuity of 1 per year, and then multiply the premium by 100. The expected present value of the annuity is $(0.98 / 1.05 + 0.95 / 1.05^2) = 1.795011$. The second moment of the present value of a unit annuity is based on the three possible outcomes squared times their probabilities, or

$$
q_{65}(0^2) + {}_{1|} q_{65}a_{65:1|}^2 + {}_{2}p_{65}a_{65:2|}^2 = 0.03\left(\frac{1}{1.05}\right)^2 + 0.95\left(\frac{1}{1.05} + \frac{1}{1.05^2}\right)^2 = 3.311748
$$

The variance of the present value is $3.311748 - 1.795011^2 = 0.089682$. That is for one policy. The average for 50 policies is this number divided by 50. We want the $95^{\text{th}}$ percentile of the loss to be 0 so that there's a $5\%$ probability that loss is higher than 0. We set the single premium equal to negative the $95^{\text{th}}$ percentile of the loss based on the normal approximation.

$$
1.795011 + 1.645\sqrt{0.089682/50} = 1.8647
$$

The answer is 186.47. (C)

30. [Lesson 59] For the exact $90^{\text{th}}$ percentile, we want $x$ such that $\operatorname{Pr}(X > x) = 0.1$, and

$$
\operatorname{Pr}(X > x) = \operatorname{Pr}(X > x \mid X > 0) \operatorname{Pr}(X > 0) = 0.4 \operatorname{Pr}(X > x \mid X > 0)
$$

so we want $\operatorname{Pr}(X > x \mid X > 0) = \frac{0.1}{0.4} = 0.25$. That means $\operatorname{Pr}(0 < X \leq x \mid X > 0) = 0.75$. For a Pareto, the tables have

$$
\operatorname{VaR}_p(X) = \theta\left((1 - p)^{-1/\alpha} - 1\right)
$$

$$
\operatorname{VaR}_{0.75}(X) = 8000(0.25^{-1/3} - 1) = 4699.2
$$

so $\pi_{0.9} = 4699.2$.

For the normal approximation, the aggregate mean is

$$
\mathbf{E}[N] \mathbf{E}[X] = 0.4\left(\frac{8000}{3 - 1}\right) = 1600
$$

and the aggregate variance is

$$
\mathbf{E}[N] \operatorname{Var}(X) + \operatorname{Var}(N) \mathbf{E}[X]^2 = 0.4\left(\frac{8000}{3 - 1}\right)^2\left(\frac{3}{1}\right) + (0.4)(0.6)\left(\frac{8000}{3 - 1}\right)^2 = 23,040,000
$$

where we used a shortcut formula for the variance of a Pareto:

$$
\operatorname{Var}(X) = \mathbf{E}[X]^2\left(\frac{\alpha}{\alpha - 2}\right)
$$

The approximate $90^{\text{th}}$ percentile is

$$
\hat{\pi}_{0.9} = 1600 + 1.282\sqrt{23,040,000} = 7753.6
$$

The difference is $7753.6 - 4699.2 = \boxed{3054.4}$. (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1556 -->

PRACTICE EXAM 8, SOLUTIONS TO QUESTIONS 31-34

31. [Lesson 63] The likelihood for losses on Coverage A is $e^{-x / \theta} / \theta$ for the uncensored losses and $e^{-100,000 / \theta}$ for the censored loss. For coverage B, the $\theta$ parameter is 3 times the parameter for coverage $A$. We will use the letter $\theta$ for the mean of the exponential. The likelihood for losses on Coverage B is a constant times $\theta^4 /(3\theta +x)^5$ for the loss. The likelihood function is a constant times

$$
L (\theta) \sim \left(\frac {e ^ {- 3 0 0 , 0 0 0 / \theta}}{\theta^ {4}}\right) \left(\frac {\theta^ {4}}{(3 \theta + 5 0 , 0 0 0) ^ {5}}\right)
$$

$$
l (\theta) = - \frac {3 0 0 , 0 0 0}{\theta} - 5 \ln (3 \theta + 5 0, 0 0 0) + C
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {3 0 0 , 0 0 0}{\theta^ {2}} - \frac {1 5}{3 \theta + 5 0 , 0 0 0} = 0
$$

$$
1 5 \theta^ {2} - 9 0 0, 0 0 0 \theta - 1 5 \times 1 0 ^ {9} = 0
$$

$$
\hat {\theta} = \boxed {7 3, 5 8 9} \quad (\mathbf {C})
$$

32. [Lesson 13] There are four possibilities (dying in years 1, 2, 3, and surviving 3 years). The present value of benefits is

$$
\frac {1 0}{1 . 0 5} = 9. 5 2 3 8 \text { if death occurs in the first year}
$$

$$
\frac {1 0}{1 . 0 5 ^ {2}} = 9. 0 7 0 3 \text { if death occurs in the second year}
$$

$$
\frac {2 0}{1 . 0 5 ^ {3}} = 1 7. 2 7 6 8 \text { if death occurs in the third year}
$$

and otherwise 0. The probabilities of the four possibilities are

$$
q _ {x} = 0. 0 1
$$

$$
{ } _ { 1 | } q _ { x } = ( 0 . 9 9 ) ( 0 . 0 3 ) = 0 . 0 2 9 7
$$

$$
{ } _ { 2 | } q _ { x } = ( 0 . 9 9 ) ( 0 . 9 7 ) ( 0 . 0 5 ) = 0 . 0 4 8 0 1 5
$$

$$
{ } _ { 3 } p _ { x } = 1 - 0 . 0 1 - 0 . 0 2 9 7 - 0 . 0 4 8 0 1 5 = 0 . 9 1 2 2 8 5
$$

The moments are

$$
\mathbf {E} [ Z ] = 0. 0 1 (9. 5 2 3 8) + 0. 0 2 9 7 (9. 0 7 0 3) + 0. 0 4 8 0 1 5 (1 7. 2 7 6 8) = 1. 1 9 4 2
$$

$$
\mathbf {E} \left[ Z ^ {2} \right] = 0. 0 1 (9. 5 2 3 8 ^ {2}) + 0. 0 2 9 7 (9. 0 7 0 3 ^ {2}) + 0. 0 4 8 0 1 5 (1 7. 2 7 6 8 ^ {2}) = 1 7. 6 8 2 3
$$

$$
\operatorname {V a r} (Z) = 1 7. 6 8 2 3 - 1. 1 9 4 2 ^ {2} = \boxed {1 6. 2 5 6 2} \quad (\mathbf {A})
$$

33. [Lesson 64] The maximum likelihood estimator for an exponential is $\hat{\theta} = \frac{\sum_{i=1}^{s} \tau_i}{n}$, or the sample mean, whereas the maximum likelihood estimator for the Weibull parameter $\theta$ if $\tau$ is fixed at 2 is $\hat{\theta} = \sqrt{\frac{\sum_{i=1}^{s} \tau_i^2}{n}}$, or the square root of the second moment. Hence the variance is the second moment minus the mean squared, or $1200^2 - 750^2 = \boxed{877,500}$. (E)

34. [Section 24.2] We will convert the annuities-immediate to annuities-due, by adding one immediate payment. From the given information:

$$
\ddot {a} _ {x} = a _ {x} + 1 = \frac {1 3 , 9 8 0}{1 2 0 0} + 1 = 1 2. 6 5
$$

$$
\ddot {a} _ {x} ^ {(1 2)} = \frac {1 4 , 5 2 3}{1 2 0 0} + \frac {1}{1 2} = 1 2. 1 8 5 8 3
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1557 -->

PRACTICE EXAM 8, SOLUTION TO QUESTION 34
1535

By Woolhouse's formula, the difference is

$$
12.65 - 12.18583 = \frac{m - 1}{2m} + \frac{m^2 - 1}{12m^2} (\mu_x + \delta) = \frac{11}{24} + \frac{143}{1728} (\mu_x + \delta)
$$

$$
\mu_x + \delta = \frac{0.46417 - 11/24}{143/1728} = 0.0705
$$

The net single premium of a quarterly annuity-immediate is

$$
1200 \left(12.65 - \frac{3}{8} - \frac{15}{192} (0.0705) - 0.25\right) = \boxed{14,423} \quad \text{(E)}
$$

![img-9.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1557-i0-img-9.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1558 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 1-2

# Answer Key for Practice Exam 9

|  1 | E  |
| --- | --- |
|  2 | B  |
|  3 | E  |
|  4 | C  |
|  5 | D  |
|  6 | D  |
|  7 | A  |
|  8 | A  |
|  9 | C  |
|  10 | A  |
|  11 | A  |
|  12 | C  |
|  13 | D  |
|  14 | D  |
|  15 | A  |
|  16 | C  |
|  17 | E  |
|  18 | C  |
|  19 | B  |
|  20 | A  |
|  21 | A  |
|  22 | D  |
|  23 | E  |
|  24 | C  |
|  25 | E  |
|  26 | D  |
|  27 | E  |
|  28 | B  |
|  29 | A  |
|  30 | A  |

# Practice Exam 9

1. [Lesson 5] All three statements are true. (E)
2. [Section 35.2] The expected present value of future expense premiums (gross premiums minus net premiums) at issue equals the expected present value of future expenses.

$$
0.05G\bar{a}_{45} + 0.65G + 100 = P^{e}\bar{a}_{45}
$$

where $P^{e}$ is the expense premium. However, $G = P + P^{e}$ and $\bar{a}_{45} = 1 / (0.0001P + d)$, so substitute these expressions and solve for $P$. We divide both sides of the equation by $\bar{a}_{45}$, or equivalently multiply both sides by $0.0001P + d$.

$$
\begin{array}{l}
0.05(P + 14.44) + 0.65(P + 14.44)(0.0001P + 0.04) + 100(0.0001P + 0.04) = 14.44 \\
0.000065P^{2} + (0.05 + 0.65(0.04) + 0.000065(14.44) + 0.01)P + (0.05(14.44)) \\
+ 0.65(14.44)(0.04) + 100(0.04) - 14.44) = 0 \\
\end{array}
$$

$$
0.000065(P)^{2} + 0.086939P - 9.34256 = 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1559 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 3-7
1537

$$
P = \frac {- 0 . 0 8 6 9 3 9 + \sqrt {0 . 0 0 9 9 8 7 4}}{0 . 0 0 0 1 3} = \boxed {9 9. 9 9} \quad (\mathbf {B})
$$

3. [Lesson 7] Let unprimed variables represent Standard Ultimate Life Table mortality and primed variables our question's mortality. Then

$$
{}_t p_x' = e^{-\int_0^t \mu_x'(u) \, \mathrm{d}u} = e^{-(1/2) \int_0^t \mu_{x + u} \, \mathrm{d}u} = ({}_t p_x)^{1/2}
$$

The median is $t$ such that ${}_t p_{30}' = 0.5$, or

$$
{}_t p_{30} = \left({}_t p_{30}'\right)^2 = 0.25
$$

Since $l_{30} = 99,727.3$, we need $t$ such that $l_{30 + t} = 0.25(99,727.3) = 24,931.825$. We find that $l_{94} > 24,931.825 > l_{95}$, so the median occurs between 64 and 65 years after age 30. (E)

4. [Lesson 44] Use formula (44.2).

$$
d_1 = \frac{\ln(42/40) + (0.06 + 0.5(0.6^2))(0.25)}{0.6\sqrt{0.25}} = 0.36263
$$

$$
d_2 = 0.36263 - 0.6\sqrt{0.25} = 0.06263
$$

$$
\Phi(d_1) = 0.6416
$$

$$
\Phi(d_2) = 0.5250
$$

$$
C = 42(0.6416) - 40e^{-0.015}(0.5250) = \boxed{6.26} \quad (\mathbf{C})
$$

5. [Section 9.2] For Gompertz mortality,

$$
{}_t p_x = \exp\left(-B c^x \left(\frac{c^t - 1}{\ln c}\right)\right)
$$

Here,

$$
p_{70.5} = \exp\left(-0.00004(1.08^{70.5}) \left(\frac{1.08 - 1}{\ln 1.08}\right)\right) = 0.990598
$$

$$
{}_2 p_{70.5} = \exp\left(-0.00004(1.08^{70.5}) \left(\frac{1.08^2 - 1}{\ln 1.08}\right)\right) = 0.980544
$$

$$
e_{70.5:2} = 0.990598 + 0.980544 = \boxed{1.9711} \quad (\mathbf{D})
$$

6. [Section 46.2] Earned premium during 2019 is

$$
\frac{8}{12}(1720) + \frac{11}{12}2270 + \frac{11}{12}(1890) + \frac{9}{12}(2900) + \frac{5}{12}(1360) = 7701.67
$$

Multiplying by the loss ratio, $7701.67(0.65) = 5006.08$ of losses is expected. Subtracting paid-to-date, $5006.08 - 1500 = \boxed{3506.08}$. (D)

7. [Lesson 65] The likelihood function for each individual is $e^{-\lambda \frac{\lambda^n}{n_i t}}$, where $n_i$ is the number of claims for that individual. We can ignore the constant $n_i!$. So for all 50 individuals, the likelihood and loglikelihood functions are

$$
L(\lambda) = e^{-50\lambda} \prod \lambda^{n_i}
$$

$$
l(\lambda) = -50\lambda + (\ln \lambda) \sum n_i
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1560 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 8-9

If the maximum of this occurs at $\lambda = 2$, then its value must be higher than the value at $\lambda = 1$ and at $\lambda = 3$, and conversely, since the loglikelihood function is unimodal, this condition is sufficient. So we must solve 2 inequalities.

$$
l(2) > l(1)
$$

$$
-50(2) + (\ln 2) \sum n_i > -50(1)
$$

$$
\sum n_i > \frac{50}{\ln 2} = 72.13
$$

$$
l(2) > l(3)
$$

$$
-50(2) + (\ln 2) \sum n_i > -50(3) + (\ln 3) \sum n_i
$$

$$
\frac{50}{\ln 3 - \ln 2} > \sum n_i
$$

$$
\sum n_i < 123.32
$$

Since $n = \sum n_i$ must be an integer, it follows that it is within the range [73, 123]. (A)

8. [Section 15.2] The term and pure endowment benefits are mutually exclusive, so if $Z_{1}$ is the present value random variable for the term benefit and $Z_{2}$ is the present value random variable for the pure endowment benefit, then $\operatorname{Cov}(Z_1,Z_2) = -\mathbf{E}[Z_1]\mathbf{E}[Z_2]$.

$$
\mathbf{E}[Z_1] = 1000(0.1) = 100
$$

$$
\operatorname{Var}(Z_1) = 1000^2(0.07 - 0.1^2) = 60,000
$$

$$
\mathbf{E}[Z_2] = 2000\left(\frac{0.835}{1.05^{20}}\right) = 629.41
$$

$$
\operatorname{Var}(Z_2) = 2000^2 v^{40}_{20p_x 20q_x} = 2000^2\left(\frac{(0.835)(0.165)}{1.05^{40}}\right) = 78,281
$$

The variance of $Z_{2}$ was computed using the Bernoulli shortcut: multiply the probabilities of getting and not getting the benefit by the square of the benefit.

$$
\operatorname{Var}(Z) = 60,000 + 78,281 - 2(100)(629.41) = \boxed{12,400} \tag{A}
$$

Alternatively, you can calculate the first and second moments of the insurance.

$$
\mathbf{E}[Z] = 1000(0.100) + 2000\left(\frac{0.835}{1.05^{20}}\right) = 729.41
$$

$$
\mathbf{E}[Z^2] = 1000^2(0.070) + 2000^2\left(\frac{0.835}{1.05^{40}}\right) = 544,433
$$

$$
\operatorname{Var}(Z) = 544,433 - 729.41^2 = \boxed{12,400}
$$

9. [Section 24.2] With Woolhouse's formula, we first calculate an annuity-due.

$$
\begin{array}{l}
\tilde{a}_{65} = \sum_{k=0}^{9} e^{-0.09k} + e^{-0.9} \sum_{k=0}^{\infty} e^{-0.15k} \\
= \frac{1 - e^{-0.9}}{1 - e^{-0.09}} + \frac{e^{-0.9}}{1 - e^{-0.15}} \\
= 6.89484 + 2.91883 = 9.81367
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1561 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 10-12

Then we adjust this to monthly:

$$
\bar{a}_{65}^{(12)} = 9.81367 - \frac{11}{24} - \frac{143}{1728} (0.08 + 0.01) = 9.34788
$$

To make it immediate, we subtract the first payment 1/12. Then we multiply by 1000.

$$
1000 \left(9.34788 - \frac{1}{12}\right) = \boxed{9264.55} \quad \text{(C)}
$$

Woolhouse's formula doesn't provide such a good estimate here because of the discontinuous $\mu$.

10. [Lesson 59] For the normal approximation, we need the mean and variance of annual aggregate losses. We'll use the compound variance formula to calculate the variance of aggregate losses.

$$
\mathbf{E}[N] = (2)(0.5) = 1 \quad \operatorname{Var}(N) = (2)(0.5)(1.5) = 1.5
$$

$$
\mathbf{E}[X] = \frac{10,000}{4} = 2,500 \quad \operatorname{Var}(X) = \frac{2(10,000^2)}{(4)(3)} - 2500^2 = 10,416,667
$$

$$
\mathbf{E}[S] = (1)(2,500) = 2,500
$$

$$
\operatorname{Var}(S) = (1)(10,416,667) + (1.5)(2,500^2) = 19,791,667
$$

$$
\mathbf{E}[S] + 1.645\sqrt{\operatorname{Var}(S)} = 2,500 + 1.645(4,448.78) = \boxed{9,818.25} \quad \text{(A)}
$$

11. [Lessons 66 and 68] The partial credibility factor is backed out from equation (68.2):

$$
P_C = M + Z(\bar{X} - M)
$$

$$
18,500 = 20,000 + Z(-2000)
$$

$$
Z = 0.75
$$

Then full credibility requires $\frac{3356}{0.75^2} = 5966$ claims.

Here, $1 + \mathrm{CV}_s^2 = \exp(1.2^2) = 4.2207$ (see table 66.2 on page 1280). So we have:

$$
\left(\frac{y_p}{0.05}\right)^2 (4.2207) = 5966
$$

$$
y_p = 1.8798
$$

1.8798 is at the $97^{\text{th}}$ percentile, so for a 2-sided test, $2(0.97) - 1 = \boxed{0.94}$; there is a $94\%$ probability of being within $5\%$ of actual. (A)

12. [Lesson 64] Since the distribution is truncated at the deductible, for the 250 deductible, the likelihood of each loss $x_i$ is

$$
\frac{\frac{1}{\theta} e^{-x_i / \theta}}{e^{-250 / \theta}} = \frac{1}{\theta} e^{-(x_i - 250) / \theta}
$$

For the 500 deductible, the likelihood of each loss $y_i$ is

$$
\frac{\frac{1}{\theta} e^{-(x_i - 100) / \theta}}{e^{-400 / \theta}} = \frac{1}{\theta} e^{-(x_i - 500) / \theta}
$$

In other words, shifting has no effect! The exponential distribution is memoryless. So we can use the usual shortcut of exposure over number of uncensored claims, or

$$
\hat{\theta} = \frac{(300 + 400 + 500 + 600 + 700) - 5(250) + (600 + 700 + 800) - 3(500)}{8} = \frac{1850}{8} = \boxed{231.25} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1562 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 13-16

13. [Lesson 30] Let $P(y)$ be the premium for which the net future loss is $y$. Then

$$
\begin{array}{l}
1000 A_x - P(y) \bar{a}_x = y \\
1000 A_x - P(y) \left(\frac{1 - A_x}{d}\right) = y \\
P(y) = d \left(\frac{1000 A_x - y}{1 - A_x}\right)
\end{array}
$$

The variance of the future loss is

$$
(^2 A_x - A_x^2) \left(1000 + \frac{P(y)}{d}\right)^2
$$

Changing the premium only affects the second factor. The second factor is simplified as follows:

$$
b + \frac{P(y)}{d} = 1000 + \frac{1000 A_x - y}{1 - A_x} = \frac{1000 - 1000 A_x + 1000 A_x - y}{1 - A_x} = \frac{1000 - y}{1 - A_x}
$$

So the ratio of the variance with $\mathbf{E}[{}_0L] = -10$ to the variance with $\mathbf{E}[{}_0L] = 10$ is $\left((1000 + 10) / (1000 - 10)\right)^2$. The revised value of $\mathrm{Var}({}_0L)$ is $9801(1010 / 990)^2 = \boxed{10,201}$. (D)

14. [Lesson 16] Since $\delta$ is less than the rate of growth of the benefit, $Z$ is a monotonically increasing function of $T_{50}$. The $T_{50}$ corresponding to $Z = 1400$ is

$$
\begin{array}{l}
1000 (1.03^t) e^{-0.02t} = 1400 \\
e^{(-0.02 + \ln 1.03)t} = 1.4 \\
t = \frac{\ln 1.4}{\ln 1.03 - 0.02} = 35.2003
\end{array}
$$

The probability of surviving 35.2003 years is $e^{-0.019(35.2003)} = \boxed{0.5123}$. (D)

15. [Lesson 25] We will use recursions to go from age 56 to age 55. First let's calculate the expected present value of the deferred annuity.

$$
\begin{array}{l}
v p_{55} = \frac{1 - 2(0.00199)}{1.05} = 0.94859 \\
{}_4 E_{56} = \left(\frac{I_{60}}{I_{56}}\right) \left(\frac{1}{1.05^4}\right) = \left(\frac{96,634.14}{97,651.21}\right) \left(\frac{1}{1.05^4}\right) = 0.814134 \\
{}_{5i}\bar{a}_{55} = v p_{55}{}_{4} E_{56} \bar{a}_{60} \\
= (0.94859)(0.814134)(14.9041) = 11.5101
\end{array}
$$

Now for the expected present value of the premium annuity.

$$
\begin{array}{l}
\bar{a}_{56:41} = \bar{a}_{56} - {}_4 E_{56} \bar{a}_{60} \\
= 15.8444 - (0.814134)(14.9041) = 3.71053 \\
\bar{a}_{55:51} = 1 + v p_{55} \bar{a}_{56:41} \\
= 1 + (0.94859)(3.71053) = 4.5197
\end{array}
$$

The answer is $11.5101 / 4.5197 = \boxed{2.5467}$. (A)

16. [Lesson 29] Since $i = 0$, $A_x = 1$. A life annuity-due has expected present value

$$
\bar{a}_x = \sum_{t=0}^{49} (1 - 0.02t)^2
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1563 -->

PRACTICE EXAM 9, SOLUTION TO QUESTION 17
1541

$$
\begin{array}{l}
= \sum_{t=0}^{49} \frac{(50 - t)^2}{50^2} \\
= \frac{(50)(51)(101)}{6(50^2)} = 17.17 \\
\end{array}
$$

Let $P$ be the gross premium. Then by the equivalence principle,

$$
\begin{array}{l}
P(0.9(17.17) - 0.3) = 100,000 + 17.17(100) + (20 - 1)(100) \\
15.153P = 103,617 \\
P = \frac{103,617}{15.153} = \boxed{6838.05} \quad \text{(C)}
\end{array}
$$

17. [Lesson 50] The conditional survival function given that $X > 20$ for a single-parameter Pareto random variable $X$ is

$$
S(x \mid x > 20) = \frac{\left(\frac{\theta}{x}\right)^\alpha}{\left(\frac{\theta}{20}\right)^\alpha} = \left(\frac{20}{x}\right)^\alpha
$$

which is a single-parameter Pareto with $\theta = 20$. So the expected value and variance for each class given that the loss size is greater than 20 can be computed using $\theta = 20$ instead of the actual value of $\theta$ for the class. Then, letting $I$ be the class,

$$
\mathbf{E}[X \mid \text{Class A} \&amp; X > 20] = \frac{\alpha \theta}{\alpha - 1} = \frac{(3)(20)}{2} = 30
$$

$$
\mathbf{E}[X^2 \mid \text{Class A} \&amp; X > 20] = \frac{\alpha \theta^2}{\alpha - 2} = \frac{(3)(20^2)}{1} = 1200
$$

$$
\operatorname{Var}(X \mid \text{Class A} \&amp; X > 20) = 1200 - 30^2 = 300
$$

$$
\mathbf{E}[X \mid \text{Class B} \&amp; X > 20] = \frac{(4)(20)}{3} = 26\frac{2}{3}
$$

$$
\mathbf{E}[X^2 \mid \text{Class B} \&amp; X > 20] = \frac{(4)(20^2)}{2} = 800
$$

$$
\operatorname{Var}(X \mid \text{Class B} \&amp; X > 20) = 800 - \left(26\frac{2}{3}\right)^2 = 88\frac{8}{9}
$$

We must also revise the probabilities of being in Classes A and B to account for the conditioning. We use Bayes' theorem to do this.

$$
\Pr(A \mid X > 20) = \frac{\Pr(X > 20 \mid A) \Pr(A)}{\Pr(X > 20 \mid A) \Pr(A) + \Pr(X > 20 \mid B) \Pr(B)}
$$

$$
\Pr(X > 20 \mid A) = S(20 \mid A) = \left(\frac{10}{20}\right)^3 = \frac{1}{8}
$$

$$
\Pr(X > 20 \mid B) = S(20 \mid B) = \left(\frac{10}{20}\right)^4 = \frac{1}{16}
$$

$$
\Pr(A \mid X > 20) = \frac{(1/8)(0.6)}{(1/8)(0.6) + (1/16)(0.4)} = 0.75
$$

$$
\Pr(B \mid X > 20) = 1 - \Pr(A \mid X > 20) = 1 - 0.75 = 0.25
$$

Now we're ready to calculate the variance.

$$
\begin{array}{l}
\operatorname{Var}(X \mid X > 20) = \mathbf{E}[\operatorname{Var}(X \mid I \&amp; X > 20)] + \operatorname{Var}\left(\mathbf{E}[X \mid I \&amp; X > 20]\right) \\
= \left((0.75)(300) + (0.25)(88\frac{8}{9})\right) + (0.75)(0.25)(30 - 26\frac{2}{3})^2 \\
= \frac{8900}{36} + \frac{25}{12} = \boxed{249.3056} \quad \text{(E)}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1564 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 18-21

18. [Section 10.2] We'll calculate $e_{72}$ from Bob's data. $e_{72}$ is the same for both. Then we'll obtain $e_{70}$ for Carol using recursion.

$$
\begin{array}{l}
e_{70} = p_{70} + 2 p_{70}(1 + e_{72}) \\
20 = 0.99 + (0.99)(0.98)(1 + e_{72}) \\
e_{72} = \frac{19.01}{(0.99)(0.98)} - 1 = 18.5939 \\
\end{array}
$$

For Carol

$$
\begin{array}{l}
e_{70} = 0.992 + (0.992)(0.988)(1 + 18.5939) \\
= \boxed{20.1959} \quad (\mathbf{C}) \\
\end{array}
$$

19. [Lesson 26] Let $P$ be the annual net premium.

$$
\begin{array}{l}
A_{45.50} = 1 - d\tilde{a}_{45.50} \\
= 1 - \left(\frac{1}{21}\right)(12.6) = 0.4 \\
A_{45.50}^{1} = A_{45.50} - 20E_{45} = 0.4 - 0.3 = 0.1 \\
P = \frac{500A_{45.50}^{1} + 500A_{45}}{\tilde{a}_{45.50}} \\
= \frac{500(0.1) + 500(0.2)}{12.6} = \boxed{11.9048} \quad (\mathbf{B}) \\
\end{array}
$$

20. [Lesson 56] Backing out $a$ and $b$,

$$
\begin{array}{l}
a + \frac{b}{3} = \frac{240}{120} = 2 \\
a + \frac{b}{4} = \frac{288}{240} = 1.2 \\
\frac{b}{12} = 0.8 \\
b = 9.6 \\
a = -1.2 \\
\end{array}
$$

So this is a binomial, and

$$
\begin{array}{l}
a + \frac{b}{2} = 3.6 \\
a + \frac{b}{1} = 8.4 \\
\end{array}
$$

$$
n_1 = \frac{120}{3.6}
$$

$$
n_0 = \frac{120}{(3.6)(8.4)} = \boxed{3.968} \quad (\mathbf{A})
$$

21. [Lesson 12] Using the formula $e_x = p_x(1 + e_{x+1})$:

$$
\begin{array}{l}
e_{41} = \frac{37}{1 - 0.039} - 1 = 37.50156 \\
e_{42} = \frac{37.50156}{1 - 0.04} - 1 = 38.06413 \\
e_{[40]+1} = (1 - 0.8(0.04))(1 + 38.06413) = 37.81407 \\
e_{[40]} = (1 - 0.5(0.039))(1 + 37.81407) = \boxed{38.0572} \quad (\mathbf{A}) \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1565 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 22-26

22. [Section 53.3 and Lesson 59] We'll calculate the moments of the aggregate distribution, using compound variance for the variance.

$$
\mathbf {E} [ N ] = 0. 1 5 (1) + 0. 0 5 (2) = 0. 2 5
$$

$$
\mathbf {E} [ N ^ {2} ] = 0. 1 5 (1) + 0. 0 5 (4) = 0. 3 5
$$

$$
\operatorname {V a r} (N) = 0. 3 5 - 0. 2 5 ^ {2} = 0. 2 8 7 5
$$

$$
\mathbf {E} [ X ] = (4) (1 0 0) = 4 0 0
$$

$$
\operatorname {V a r} (X) = (4) \left(1 0 0 ^ {2}\right) = 4 0, 0 0 0
$$

$$
\mathbf {E} [ S ] = (0. 2 5) (4 0 0) = 1 0 0
$$

$$
\operatorname {V a r} (S) = (0. 2 5) (4 0, 0 0 0) + (0. 2 8 7 5) (4 0 0 ^ {2}) = 5 6, 0 0 0
$$

By formula (53.7),

$$
\phi (1. 6 4 5) = \frac {e ^ {- 1 . 6 4 5 ^ {2} / 2}}{\sqrt {2 \pi}} = 0. 1 0 3 1 1 1
$$

$$
\mathrm {T V a R} _ {0. 9 5} (S) = 1 0 0 + \sqrt {5 6 , 0 0 0} \left(\frac {0 . 1 0 3 1 1 1}{0 . 0 5}\right) = \boxed {5 8 8. 0 1} \quad (\mathbf {D})
$$

23. [Lesson 43] Clearly 2 ups and 2 downs pays off since the option is at the money and $u^2 d^2 = 1.0513 > 1$. 1 up and 3 downs doesn't pay off, since $u d^3 = 0.7787 < 1$. The true probability of an up move is

$$
p = \frac {e ^ {0 . 1 5 (0 . 2 5)} - d}{u - d} = \frac {1 . 0 3 8 2 - 0 . 8 7 1 5}{1 . 1 7 6 5 - 0 . 8 7 1 5} = 0. 5 4 6 6
$$

The probability of payoff is the binomial probability of 2 or more ups out of 4, or

$$
\begin{array}{l} \binom {4} {4} p ^ {4} + \binom {4} {3} p ^ {3} (1 - p) + \binom {4} {2} p ^ {2} (1 - p) ^ {2} \\ = 0. 5 4 6 6 ^ {4} + 4 (0. 5 4 6 6 ^ {3}) (0. 4 5 3 4) + 6 (0. 5 4 6 6 ^ {2}) (0. 4 5 3 4 ^ {2}) = \boxed {0. 7 5 4} \quad (\mathbf {E}) \\ \end{array}
$$

If you calculated the risk-neutral probability instead of the true probability, you were mistaken. The question asked for the probability in the usual sense, not for some mathematically constructed probability measure.

24. [Lesson 56] III is negative binomial, for which $a = \beta / (1 + \beta) < 1$, so $a$ cannot equal 1.5. (C)

25. [Lesson 34] The $95^{\text{th}}$ percentile of loss will occur at the $5^{\text{th}}$ percentile of future lifetime. Since future lifetime is uniformly distributed with 45 years to go, the $5^{\text{th}}$ percentile of future lifetime is $0.05(45) = 2.25$ and the future loss if death occurs at that time is

$$
1 0 0 0 v ^ {2. 2 5} - 3 0 \bar {a} _ {\overline {{2 . 2 5}}} = 1 0 0 0 (1. 0 5 ^ {- 2. 2 5}) - 3 0 \left(\frac {1 - 1 / 1 . 0 5 ^ {2 . 2 5}}{\ln 1 . 0 5}\right) = \boxed {8 3 2. 1 1} \quad (\mathbf {E})
$$

26. [Lesson 20] Since $Y = \left(1 - v^{\min(T_2, 20)}\right) / 0.04$, and additive constants don't affect covariance while multiplicative constants can be factored out, we have

$$
\operatorname {C o v} (Y, Z) = \operatorname {C o v} \left(\frac {1 - v ^ {\min  \left(T _ {2} , 2 0\right)}}{0 . 0 4}, Z\right) = - 2 5 \operatorname {C o v} \left(v ^ {\min  \left(T _ {2}, 2 0\right)}, Z\right)
$$

Let $X = v^{\min(T_2, 20)}$. Then $\operatorname{Cov}(X, Z) = \mathbf{E}[XZ] - \mathbf{E}[X]\mathbf{E}[Z]$. We are given $\mathbf{E}[Z] = 0.062$, and $X$ is the present value random variable for a 20-year endowment insurance, so

$$
\mathbf {E} [ X ] = 0. 0 6 2 + 0. 9 e ^ {- 0. 8} = 0. 4 6 6 4 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1566 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 27-28

Now, $Z = v^{T_x}$ for $T_x \leq 20$ and 0 for $T_x > 20$. The expected value of $XZ$ is the integral of $xz$ over the density function for $T_x$, or

$$
\mathbf {E} [ X Z ] = \int_ {0} ^ {2 0} v ^ {2 T _ {x}} _ {t} p _ {x} \mu_ {x + t} d t + \int_ {2 0} ^ {\infty} (v ^ {T _ {x}}) (0) _ {t} p _ {x} \mu_ {x + t} d t
$$

The second summand is 0, whereas the first summand is the expected present value of a 20-year term insurance at twice the force of interest. So $\mathbf{E}[XZ] = 0.040$. Finally

$$
\operatorname {C o v} (Y, Z) = - 2 5 (0. 0 4 0 - (0. 4 6 6 4 0) (0. 0 6 2)) = \boxed {- 0. 2 7 7 1} \quad (\mathbf {D})
$$

27. [Lesson 50] If the median is 500, then

$$
e ^ {- 5 0 0 / \theta} = \frac {1}{2}
$$

$$
\frac {5 0 0}{\theta} = \ln 2
$$

$$
\theta = \frac {5 0 0}{\ln 2} = 7 2 1. 3 5
$$

For an exponential, the mean excess loss is $\theta$. Adding the deductible, which is paid for a franchise deductible if the loss is above the deductible, the average payment per paid claim is $721.35 + 250 = 971.35$. (E)

28. [Subsection 47.2.4] (1.05)(1.08) = 1.134 and (1.134)(0.98) = 1.11132. Here is the diagram:

![img-10.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1566-i0-img-10.jpeg)

For CY2, the premium level is $0.5P + 0.5(1.05P) = 1.025P$.

For CY3, the small lower right triangle has area $(1/2)(1/4)(1/4) = 1/32$. The lower right triangle below the diagonal from $4/1/CY3$ to $4/1/CY4$ has area $(1/2)(3/4)(3/4) = 9/32$, so the trapezoid between the $4/1/CY3$ diagonal and the $10/1/CY3$ diagonal has area $9/32 - 1/32 = 8/32$. The rest of the CY3 square has area $23/32$. The premium level is

$$
\frac {2 3}{3 2} (1. 0 5 P) + \frac {8}{3 2} (1. 1 3 4 P) + \frac {1}{3 2} (1. 1 1 1 3 2 P) = 1. 0 7 2 9 1 6 3 P
$$

CY4 is a mirror image of CY3, with three regions with areas 1/32, 8/32, 23/32. The premium level is

$$
\frac {1}{3 2} (1. 0 5 P) + \frac {8}{3 2} (1. 1 3 4 P) + \frac {2 3}{3 2} (1. 1 1 1 3 2 P) = 1. 1 1 5 0 7 3 8 P
$$

Earned premium at current rates for CY2-CY4 is

$$
1 0, 0 0 0 \left(\frac {1 . 1 1 1 3 2}{1 . 0 2 5}\right) + 1 2, 0 0 0 \left(\frac {1 . 1 1 1 3 2}{1 . 0 7 2 9 1 6 3}\right) + 1 4, 0 0 0 \left(\frac {1 . 1 1 1 3 2}{1 . 1 1 5 0 7 3 8}\right) = \boxed {3 7, 2 2 5} \quad (\mathbf {B})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1567 -->

PRACTICE EXAM 9, SOLUTIONS TO QUESTIONS 29-31

29. [Lesson 39] We need the premium, which is the net level premium on (51). We compute $\bar{a}_{51}$ by recursion.

$$
\bar{a}_{51} = \frac{\bar{a}_{50} - 1}{vp_{50}} = \frac{1.05(14.5284 - 1)}{1 - 0.007} = 14.30495
$$

$$
P = 1000 \left( \frac{1}{14.30495} - \frac{0.05}{1.05} \right) = 22.287
$$

$$
11V = \frac{(135 + 22.287)(1.05) - 0.015(1000)}{1 - 0.015} = \boxed{152.44} \tag{A}
$$

30. [Lesson 63] The likelihood of each claim $x_i$ is

$$
\frac{f(x_i)}{1 - F(250)} = \left( \frac{3\theta^3}{(\theta + x_i)^4} \right) \left( \frac{\theta + 250}{\theta} \right)^3 = \frac{3(\theta + 250)^3}{(\theta + x_i)^4}
$$

Therefore:

$$
L(\theta) = \frac{9(\theta + 250)^6}{(\theta + 400)^4 (\theta + 1000)^4}
$$

$$
l(\theta) = \ln 9 + 6 \ln (\theta + 250) - 4 \ln (\theta + 400) - 4 \ln 1 \theta + 1000
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{6}{\theta + 250} - \frac{4}{\theta + 400} - \frac{4}{\theta + 1000}
$$

$$
\frac{3}{\theta + 250} - \frac{2}{\theta + 400} - \frac{2}{\theta + 1000} = 0
$$

$$
(3\theta^2 + 4200\theta + 1,200,000) + (-2\theta^2 - 2500\theta - 500,000) + (-2\theta^2 - 1300\theta - 200,000) = 0
$$

$$
\theta^2 - 400\theta - 500,000 = 0
$$

$$
\hat{\theta} = \frac{400 + \sqrt{2,160,000}}{2} = \frac{400 + 1469.70}{2} = 934.85
$$

The estimated mean of the distribution is $\frac{934.85}{\alpha - 1} = \frac{934.85}{2} = \boxed{467.43}$. (A)

31. [Section 46.2.3]

$$
f_{0,1} = \frac{39,400}{36,300} = 1.0854
$$

$$
f_{1,2} = \frac{30,100}{28,800} = 1.0451
$$

$$
f_{2,3} = \frac{20,100}{19,700} = 1.0203
$$

$$
f_{3,4} = \frac{9400}{9200} = 1.0108
$$

$$
f_{2,4} = 1.0313
$$

$$
f_{1,4} = 1.0778
$$

$$
f_{0,4} = 1.1699
$$

$$
1 - \frac{1}{f_{3,4}} = 0.010638
$$

$$
1 - \frac{1}{f_{2,4}} = 0.030327
$$

$$
1 - \frac{1}{f_{1,4}} = 0.072207
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1568 -->

الخارجية. وقدْ كان من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من



<!-- page 1569 -->

PRACTICE EXAM 10, SOLUTION TO QUESTION 1
1547

# Answer Key for Practice Exam 10

|  1 | C  |
| --- | --- |
|  2 | C  |
|  3 | E  |
|  4 | A  |
|  5 | C  |
|  6 | C  |
|  7 | C  |
|  8 | B  |
|  9 | A  |
|  10 | E  |
|  11 | E  |
|  12 | A  |
|  13 | E  |
|  14 | E  |
|  15 | E  |
|  16 | C  |
|  17 | E  |
|  18 | A  |
|  19 | A  |
|  20 | D  |
|  21 | A  |
|  22 | D  |
|  23 | D  |
|  24 | D  |
|  25 | D  |
|  26 | D  |
|  27 | D  |
|  28 | E  |
|  29 | E  |
|  30 | B  |

# Practice Exam 10

1. [Lesson 25] The following table develops the EPV of the insurance.

|  t | t-1px qx+t-1 | 1/1.05² | bt | Product  |
| --- | --- | --- | --- | --- |
|  1 | 0.01 | 0.95238 | 1000 | 9.52381  |
|  2 | 0.0099 | 0.90703 | 1000 | 8.97959  |
|  3 | 0.019602 | 0.86384 | 500 | 8.46647  |
|  Total |  |  |  | 26.96987  |

The premium annuity has EPV

$$
\tilde{a}_{x:31} = 1 + \frac{0.99}{1.05} + \frac{0.99^2}{1.05^2} = 2.83184
$$

The annual net premium is

$$
\frac{26.96987}{2.83184} = \boxed{9.52381} \quad (\mathbf{C})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1570 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 2-4

2. [Lesson 12] The select period is 2 years. Mortality is uniform between integral ages in both the select and the ultimate period, so $c_{x} = \hat{c}_{x} - 0.5$ for all $x$, whether select or ultimate. It is easier to work with curtate expectation, for which we have recursion formulas. First, $c_{47} = (100 - 47) / 2 - 0.5 = 26$. Then

$$
q_{[45]+1} = \frac{2q_{46}}{3} = \frac{2}{3(54)} = \frac{1}{81}
$$

$$
c_{[45]+1} = p_{[45]+1}(1 + c_{47}) = \left(\frac{80}{81}\right)(27) = 26.66667
$$

$$
q_{[45]} = \frac{q_{45}}{3} = \frac{1}{3(55)} = \frac{1}{165}
$$

$$
c_{[45]} = \left(\frac{164}{165}\right)(27.66667) = 27.4990
$$

The final answer is

$$
\hat{c}_{[45]} = 27.4990 + 0.5 = \boxed{27.9990} \quad \text{(C)}
$$

3. [Lesson 26] We have

$$
-10 = 1000A_{x} - 15\bar{a}_{x}
$$

Let $P$ be the annual net premium. We may either solve for $\bar{a}_x$ in terms of $A_x$ or for $A_x$ in terms of $\bar{a}_x$. Solving for $A_x$ in terms of $\bar{a}_x$:

$$
\bar{a}_{x} = \frac{1 - A_{x}}{d} = (1 - A_{x})(26)
$$

$$
-10 = 1000A_{x} - 15(1 - A_{x})(26)
$$

$$
-10 = 1000A_{x} - 390 + 390A_{x}
$$

$$
A_{x} = \frac{38}{139}
$$

$$
P = \frac{1000dA_{x}}{1 - A_{x}} = \frac{1000\left(\frac{1}{26}\right)\left(\frac{38}{139}\right)}{\frac{101}{139}} = \boxed{14.4707} \quad \text{(E)}
$$

Solving for $\bar{a}_x$ in terms of $A_x$:

$$
A_{x} = 1 - d\bar{a}_{x} = 1 - \frac{\bar{a}_{x}}{26}
$$

$$
-10 = 1000\left(1 - \frac{\bar{a}_{x}}{26}\right) - 15\bar{a}_{x}
$$

$$
-10 = 1000 - \frac{1390}{26}\bar{a}_{x}
$$

$$
\bar{a}_{x} = \frac{26(101)}{139}
$$

$$
P = 1000\left(\frac{1}{\bar{a}_{x}} - d\right) = 1000\left(\frac{139}{2626} - \frac{1}{26}\right) = \boxed{14.4707} \quad \text{(E)}
$$

4. [Lesson 35] Let $Z$ be the present value of the insurance at time 10.

$$
\begin{array}{l}
\mathbf{E}[Z] = 50,000A_{50} + 50,000_{10}E_{50}A_{60} \\
= 50,000(0.18931) + 50,000(0.60182)(0.29028) = 18,200.3 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{50:\overline{101}} = 8.0550 \\
10V = 18,200.3 + 5(17.0245) + (0.05(1270))(8.0550) - 1270(8.0550) \\
= \boxed{8,567} \quad \text{(A)}
\end{array}
$$

Notice that 5 is multiplied by $\bar{a}_{50} = 17.0245$ since it is payable in all years.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1571 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 5-9
1549

5. [Lesson 5] Only (II) is false. Regarding I, the textbook says this, and it refers to the initial monthly payments. (C)

6. [Lesson 9] Let $T$ be time to breakdown. Let's first calculate $\mathbf{E}[\min(T, 5)]$ as the integral of the survival function. For this beta distribution, $S_0(t) = \left((10 - t)/10\right)^2$.

$$
\mathbf {E} [ \min (T, 5) ] = \int_ {0} ^ {5} \left(\frac {1 0 - t}{1 0}\right) ^ {2} \mathrm {d} t = \frac {1}{3 0 0} (1 0 ^ {3} - 5 ^ {3}) = 2 \frac {1 1}{1 2}
$$

This includes all automobiles. We remove those that last 5 years, which contribute 5 to this expression. $S_0(5) = \left(\frac{1}{2}\right)^2 = \frac{1}{4}$, so we remove $5\left(\frac{1}{4}\right) = \frac{5}{4}$ and get $2\frac{11}{12} - \frac{15}{12} = \frac{5}{3}$. Then we divide by the probability of lasting less than 5 years, or $1 - S_0(5) = 1 - \frac{1}{4} = \frac{3}{4}$ to obtain $\left(\frac{5}{3}\right)\left(\frac{4}{3}\right) = \frac{20}{9} = 2.22222$. (C)

7. [Section 35.2] The net premium, $P$, is

$$
A _ {4 0} = 1 - d \bar {a} _ {4 0} = 1 - \left(\frac {0 . 0 5}{1 . 0 5}\right) (1 4) = \frac {1}{3}
$$

$$
P = 1 0 0 0 \left(\frac {\frac {1}{3}}{1 0 \frac {2}{3}}\right) = 3 1. 2 5
$$

The gross premium determined from the equivalence principle, $G$, is

$$
G \bar {a} _ {4 0: \overline {{2 0 1}}} = 1 0 0 0 A _ {4 0} + 0. 6 G + 1 0 + 0. 0 5 G \bar {a} _ {4 0: \overline {{2 0 1}}} + 2 \bar {a} _ {4 0}
$$

$$
G \left(0. 9 5 \left(1 0 \frac {2}{3}\right) - 0. 6\right) = 3 3 3 \frac {1}{3} + 1 0 + 2 8
$$

$$
G = \frac {3 7 1 \frac {1}{3}}{9 \frac {8}{1 5}} = 3 8. 9 5 1 0 5
$$

The excess of the gross premium over the net premium is $38.95105 - 31.25 = 7.70105$. (C)

8. [Lesson 19] This is a life annuity-due minus the first payment, plus an insurance benefit that pays $10,000\bar{a}_{\overline{10}}$ at the end of the year of death. The actuarial present value $a$ is

$$
a = 1 0, 0 0 0 \left(\bar {a} _ {4 5} - 1 + A _ {4 5} \bar {a} _ {\overline {{1 0 1}}}\right)
$$

$$
\bar {a} _ {\overline {{1 0 1}}} = \frac {1 - 1 / 1 . 0 5 ^ {1 0}}{0 . 0 5 / 1 . 0 5} = 8. 1 0 7 8
$$

$$
a = 1 0, 0 0 0 (1 7. 8 1 6 2 - 1 + 0. 1 5 1 6 1 (8. 1 0 7 8)) = \boxed {1 8 0, 4 5 4} \tag {B}
$$

9. [Section 31] The expected loss per policy is

$$
\begin{array}{l} \mathbf {E} [ _ {0} L ] = A _ {4 5: \overline {{2 0 1}}} \left(b + \frac {P}{d}\right) - \frac {P}{d} \\ = (0. 3 8 3 8 5) \left(1 0 0 0 + \frac {3 1}{0 . 0 5 / 1 . 0 5}\right) - \left(\frac {3 1}{0 . 0 5 / 1 . 0 5}\right) = - 1 7. 2 6 3 7 \\ \end{array}
$$

The variance of the loss per policy is

$$
\begin{array}{l} { } ^ { 2 } A _ { 4 5 : \overline { { 2 0 1 } } } = { } ^ { 2 } A _ { 4 5 } - { } _ { 2 0 } ^ { 2 } E _ { 4 5 } { } ^ { 2 } A _ { 6 5 } + { } _ { 2 0 } ^ { 2 } E _ { 6 5 } \\ { } _ { 2 0 } ^ { 2 } E _ { 6 5 } = \frac { 2 0 E _ { 6 5 } } { ( 1 + i ) ^ { 2 0 } } = \frac { 0 . 3 5 9 9 4 } { 1 . 0 5 ^ { 2 0 } } = 0. 1 3 5 6 6 \\ { } ^ { 2 } A _ { 4 5 : \overline { { 2 0 1 } } } = 0 . 0 3 4 6 3 - 0 . 1 3 5 6 6 ( 0 . 1 5 4 3 0 ) + 0 . 1 3 5 6 6 = 0 . 1 4 9 3 6 \\ \operatorname {V a r} (0 L) = (0. 1 4 9 3 6 - 0. 3 8 3 8 5 ^ {2}) \left(1 0 0 0 + \frac {3 1}{0 . 0 5 / 1 . 0 5}\right) ^ {2} = 5 4 9 1. 9 7 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1572 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 10-12

We want $n$ such that $-17.2637n + 1.645\sqrt{5491.97n} = 0$.

$$
\begin{array}{l}
-17.2637\sqrt{n} + 1.645\sqrt{5491.97} = 0 \\
\sqrt{n} = \frac{1.645\sqrt{5491.97}}{17.2637} = 7.0615 \\
n = 7.0615^2 = \boxed{49.86} \quad (\mathbf{A})
\end{array}
$$

10. [Section 17.2] We will remove $A_{40:\overline{101}}^{1}$, leaving a 9-year increasing insurance on (41) delayed one year. We will move ahead one year. Then we will add a 9-year deferred term insurance of 10.

**Step 1: remove 10-year term insurance**

$$
\begin{array}{l}
A_{40:\overline{101}}^{1} = 0.61494 - 0.60920 = 0.00574 \\
\quad_{1|}(IA)_{41:\overline{91}}^{1} = 0.03304 - 0.00574 = 0.02730
\end{array}
$$

**Step 2: move up one year**

$$
\begin{array}{l}
(IA)_{41:\overline{91}}^{1} = \frac{1|A_{41:\overline{91}}^{1}(1 + i)}{p_{40}} \\
= \frac{0.02730(1.05)}{1 - 0.000527} = 0.02868
\end{array}
$$

**Step 3: add 9-year deferred term insurance of 10**

$$
\begin{array}{l}
\% A_{41:\overline{11}}^{1} = v^{10} \left(\frac{d_{50}}{l_{41}}\right) \\
= \frac{98,576.4 - 98,457.2}{(1.05^{10})99,285.9} = 0.000737 \\
\end{array}
$$

$$
(IA)_{41:\overline{101}}^{1} = 0.02868 + 10(0.000737) = \boxed{0.03605} \quad (\mathbf{E})
$$

11. [Section 9.2] Use formulas (9.19) and (9.21).

$$
\begin{array}{l}
\mathbf{E}[K] = 0.9 + (0.9)(0.88) + (0.9)(0.88)(0.85) + (0.9)(0.88)(0.85)(0.82) = 2.9172 \\
\mathbf{E}[K^2] = 0.9 + 3(0.9)(0.88) + 5(0.9)(0.88)(0.85) + 7(0.9)(0.88)(0.85)(0.82) = 10.5062 \\
\mathrm{Var}(K) = 10.5062 - 2.9172^2 = \boxed{1.9960} \quad (\mathbf{E})
\end{array}
$$

12. [Lesson 20] Integrate $v_t^p_x$.

$$
\begin{array}{l}
\bar{a}_{x:\overline{201}} = 0.5 \int_{0}^{20} e^{-0.05t} \left(e^{-0.02t} + e^{-0.01t}\right) dt \\
= 0.5 \int_{0}^{20} \left(e^{-0.07t} + e^{-0.06t}\right) dt \\
= 0.5 \left(\frac{1 - e^{-1.4}}{0.07} + \frac{1 - e^{-1.2}}{0.06}\right) \\
= 0.5(10.7629 + 11.6468) = \boxed{11.2048} \quad (\mathbf{A})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1573 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 13-17

13. [Lesson 5] Only III is true. (E)

14. [Section 24.2] $q_{65} = 0.00592$, so $p_{65} = 0.99408$. The exact EPV is based on $s p_{65} = 0.99408^s$ for $0 \leq s \leq 1$:

$$
\begin{array}{l}
12 \bar{a}_{65: \Pi}^{(12)} = \sum_{j=0}^{11} \left(\frac{0.99408}{1.05}\right)^{j/12} \\
= \left(\frac{1 - 0.99408 / 1.05}{1 - (0.99408 / 1.05)^{1/12}}\right) = 11.70419 \\
\end{array}
$$

where the formula for a geometric series with first term 1 and ratio $(0.99408 / 1.05)^{1/12}$ was used to sum up the 12 terms.

For the Woolhouse approximation:

$$
\begin{array}{l}
\bar{a}_{65: \Pi} = 1 \\
E_{65} = \frac{0.99408}{1.05} = 0.946743 \\
\bar{a}_{65: \Pi}^{(12)} \approx 1 - \frac{11}{24} (1 - 0.946743) - \frac{143}{1728} (\ln 1.05 + 0.0060 - 0.946743 (\ln 1.05 + 0.0067)) = 0.975404 \\
\end{array}
$$

We want to compare $1200 \bar{a}_{65: \Pi}^{(12)}$:

$$
\left| 100 (11.70419) - 1200 (0.975404) \right| = \boxed{0.065} \tag{E}
$$

15. [Lesson 6] $5_{10} q_{15}$ is the probability of death between 20 to 30 given survival to 15, or

$$
\begin{array}{l}
5_{10} q_{15} = \frac{S_0(20) - S_0(30)}{S_0(15)} \\
= \frac{\frac{1}{1 + \sqrt{20}} - \frac{1}{1 + \sqrt{30}}}{\frac{1}{1 + \sqrt{15}}} \\
= \frac{0.182744 - 0.154387}{1/4.872983} = \boxed{0.138183} \tag{E} \\
\end{array}
$$

16. [Lessons 18 and 19] Let $Y_{1}$ be the present value of the benefits if death occurs after age 65 and $Y_{2}$ the present value of the benefits if death occurs before age 65.

$$
\begin{array}{l}
30 E_{35} = _{10} E_{35} _{20} E_{45} = (0.61069)(0.35994) = 0.219812 \\
\mathbf{E}[Y_1] = 100_{30} E_{35} \bar{a}_{65} = 100(0.219812)(13.5498) = 297.841 \\
\mathbf{E}[Y_2] = \frac{1000 i}{\delta} (A_{35} - _{30} E_{35} A_{65}) \\
= 1024.8 (0.09653 - 0.219812 (0.35477)) = 19.007 \\
\mathbf{E}[Y] = 297.841 + 19.007 = \boxed{316.848} \tag{C} \\
\end{array}
$$

17. [Lesson 29] The gross future loss, $_{0}L$, and its mean and variance, are

$$
\begin{array}{l}
_{0}L = 1000 v^{T_{45}} - 0.9 G \left(\frac{1 - v^{T_{45}}}{d}\right) + 0.5 G \\
= v^{T_{45}} \left(1000 + \frac{0.9 G}{0.05}\right) + G \left(0.5 - \frac{0.9}{0.05}\right) \\
= v^{T_{45}} (1000 + 18 G) - 17.5 G \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1574 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 18-20

$$
\mathbf{E}[0L] = A_{45}(1000 + 18G) - 17.5G = 365 - 10.93G
$$

$$
\operatorname{Var}(0L) = \left(^2A_{45} - A_{45}^2\right)(1000 + 18G)^2 = 0.016775(1000 + 18G)^2
$$

Setting the expected value equal to $-0.1$ of the standard deviation:

$$
365 - 10.93G = -0.1\sqrt{0.016775}(1000 + 18G)
$$

$$
10.6969G = 365 + 100\sqrt{0.016775} = 377.9518
$$

$$
G = \frac{377.9518}{10.6969} = \boxed{35.33} \quad \text{(E)}
$$

18. [Lesson 63] The likelihood of the A claims (ignoring constants) is

$$
\theta^4 e^{-\theta(\sum 1/x_i)} = \theta^4 e^{-0.85\theta}
$$

and of the B claims is

$$
(\theta + 2)^3 e^{-\theta(\sum 1/x_i)} = (\theta + 2)^3 e^{-0.575\theta}
$$

Note that the 2 in $\theta + 2$ in the exponent is a multiplicative constant which may be ignored.

$$
L(\theta) = \theta^4 (\theta + 2)^3 e^{-1.425\theta}
$$

$$
l(\theta) = 4\ln\theta + 3\ln(\theta + 2) - 1.425\theta
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{4}{\theta} + \frac{3}{\theta + 2} - 1.425 = 0
$$

$$
4(\theta + 2) + 3\theta - 1.425\theta^2 - 1.425(2\theta) = 0
$$

$$
-1.425\theta^2 + 4.15\theta + 8 = 0
$$

$$
\theta = \frac{-4.15 - 7.9261}{-2.85} = \boxed{4.2372} \quad \text{(A)}
$$

The other solution is rejected since it is negative.

19. [Lessons 56 and 57] The mixing distribution is gamma with $\alpha = 6$ and $\theta = 2.5$. The unconditional distribution is negative binomial with $r = 6$ and $\beta = 2.5$. Then $a = 2.5/3.5$ and $b = 12.5/3.5$. Setting $a + b/k = 1$,

$$
\frac{2.5}{3.5} + \frac{12.5}{3.5k} = 1
$$

$$
2.5k + 12.5 = 3.5k
$$

$$
k = 12.5
$$

Since $p_{13} = (a + b/13)p_{12}$, then $p_{13} < p_{12}$ and $\boxed{12}$ is the mode. (A)

20. [Lesson 44] The price of an option expiring at time $T$ is $S(0)\Phi(d_1) - S(0)e^{rT}e^{-rT}\Phi(d_2) = S(0)\big(\Phi(d_1) - \Phi(d_2)\big)$, where

$$
d_1 = \frac{\ln S(0)/(S(0)e^{rT}) + rT + 0.5\sigma^2T}{\sigma\sqrt{T}} = 0.5\sigma\sqrt{T}
$$

$$
d_2 = 0.5\sigma\sqrt{T} - \sigma\sqrt{T} = -d_1
$$

So the price of an option is

$$
S(0)\big(\Phi(d_1) - \Phi(-d_1)\big) = S(0)\big(\Phi(d_1) - (1 - \Phi(d_1))\big) = S(0)\big(2\Phi(d_1) - 1\big)
$$

When $T = 1$, then $d_1 = 0.5\sigma$, and we're given $2\Phi(0.5\sigma) - 1 = 0.60$. We're asked to compute the corresponding value for $T = 0.25$, and in that case the expression we need to calculate is $2\Phi(0.5\sigma\sqrt{0.25}) - 1 = 2\Phi(0.25\sigma) - 1$.

$$
2\Phi(0.5\sigma) - 1 = 0.60
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1575 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 21-22

$$
\Phi(0.5\sigma) = 0.8
$$

$$
0.5\sigma = 0.84162
$$

$$
\Phi(0.25\sigma) = \Phi(0.42081) = 0.66305
$$

$$
2(0.66305) - 1 = \boxed{0.3261} \quad \text{(D)}
$$

21. [Lesson 54] Let $I$ be the indicator variable for the condition $X > 30,000$. By double expectation,

$$
\mathbf{E}\left[(X - 30,000)_+^k\right] = \mathbf{E}\left[\mathbf{E}\left[(X - 30,000)_+^k \mid I\right]\right] = \Pr(X > 30,000) \mathbf{E}\left[(X - 30,000)_+^k \mid X > 30,000\right]
$$

since if $X \leq 30,000$, then $(X - 30,000)_+ = 0$.

$X - 30,000 \mid X > 30,000$ is a Pareto distribution with parameters $\alpha = 5$ and $\theta = 40,000$, so its moments are easily calculated. Since coefficient of variation is scale-free, we could divide everything by 10,000, but we won't.

$$
\Pr(X > 30,000) = \left(\frac{10,000}{10,000 + 30,000}\right)^5 = 0.25^5
$$

$$
\mathbf{E}[X - 30,000 \mid X > 30,000] = \frac{40,000}{5 - 1} = \frac{40,000}{4}
$$

$$
\mathbf{E}[(X - 30,000)_+] = 0.25^5(40,000/4)
$$

$$
\mathbf{E}\left[(X - 30,000)^2 \mid X > 30,000\right] = \frac{2(40,000)^2}{(4)(3)}
$$

$$
\mathbf{E}[(X - 30,000)_+^2] = \frac{0.25^5(2)(40,000^2)}{12}
$$

$$
\begin{aligned}
\text{Coefficient of variation}^2 &amp;= \frac{\operatorname{Var}\big((X - 30,000)_+\big)}{\mathbf{E}[(X - 30,000)_+]^2} \\
&amp;= \frac{\mathbf{E}[(X - 30,000)_+^2] - \mathbf{E}[(X - 30,000)_+]^2}{\mathbf{E}[(X - 30,000)_+]^2} \\
&amp;= \frac{\mathbf{E}[(X - 30,000)_+^2]}{\mathbf{E}[(X - 30,000)_+]^2} - 1 \\
&amp;= \frac{0.25^5(2)(40,000^2)/12}{0.25^{10}(40,000^2/16)} - 1 \\
&amp;= \frac{4^7}{6} - 1
\end{aligned}
$$

The coefficient of variation is $\sqrt{4^7/6 - 1} = \boxed{52.2462}$. (A)

22. [Subsection 64.4.2] We'll use the Pareto MLE formula. For the first fit,

$$
K = 3 \ln 1500 - \ln 1750 - \ln 2500 - \ln 3500 = -1.51227
$$

$$
\hat{\alpha} = -\frac{3}{-1.51227} = 1.983767
$$

$$
c(500) = \frac{\theta + 500}{\hat{\alpha} - 1} = \frac{1500}{0.983767} = 1524.75
$$

For the second fit, subtract 500 from each loss and use the Pareto MLE formula.

$$
K = 3 \ln 1000 - \ln 1250 - \ln 2000 - \ln 3000 = -2.01490
$$

$$
\hat{\alpha} = -\frac{3}{-2.01490} = 1.488905
$$

$$
\mathbf{E}[Y^P] = \frac{\theta}{\hat{\alpha} - 1} = \frac{1000}{0.488905} = 2045.39
$$

The absolute difference is $2045.39 - 1524.75 = \boxed{520.63}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1576 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 23-26

23. [Lesson 3] Let $X$ be claim costs and $Y$ the proportion of claim adjustment costs. We want the variance of $X(1 + Y)$. We will compute the first and second moments, then the variance.

$$
\mathbf {E} [ X (1 + Y) ] = \mathbf {E} [ X ] \mathbf {E} [ 1 + Y ] = (\alpha \theta) (1 + 0. 1) = (4) (1 0) (1. 1) = 4 4
$$

$$
\mathbf {E} \left[ \left(X (1 + Y)\right) ^ {2} \right] = \mathbf {E} \left[ X ^ {2} \right] \mathbf {E} \left[ (1 + Y) ^ {2} \right]
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = \alpha (\alpha + 1) \theta^ {2} = (4) (5) (1 0 ^ {2}) = 2 0 0 0
$$

$$
\mathbf {E} \left[ (1 + Y) ^ {2} \right] = \mathbf {E} [ (1 + Y) ] ^ {2} + \operatorname {V a r} (1 + Y) = 1. 1 ^ {2} + \frac {0 . 1 ^ {2}}{1 2}
$$

because the variance of a uniform distribution is the range squared divided by 12

$$
\mathbf {E} \left[ (1 + Y) ^ {2} \right] = 1. 2 1 0 8 3 3
$$

$$
\mathbf {E} \left[ \left(X (1 + Y)\right) ^ {2} \right] = 2 0 0 0 (1. 2 1 0 8 3 3) = 2 4 2 1. 6 6 7
$$

$$
\operatorname {V a r} (X (1 + Y)) = 2 4 2 1. 6 6 7 - 4 4 ^ {2} = \boxed {4 8 5. 6 6 7} \quad (\mathbf {D})
$$

An alternative solution² uses conditional variance, and also uses the fact that the gamma distribution is a scale distribution with scale parameter $\theta$, so total costs follow a gamma distribution with parameters $\alpha = 4$ and $\theta = u$, where $u$ is uniformly distributed on (10.5, 11.5) since it is 10 times a random variable that is uniform on (1.05, 1.15). Let $Z$ be total claim costs.

$$
\begin{array}{l}
\operatorname {V a r} (Z) = \mathbf {E} [ \operatorname {V a r} (Z \mid u) ] + \operatorname {V a r} (\mathbf {E} [ Z \mid u ]) \\
= \mathbf {E} [ 4 u ^ {2} ] + \operatorname {V a r} (4 u)
\end{array}
$$

The second moment of $u$ is

$$
\int_ {1 0. 5} ^ {1 1. 5} v ^ {2} \mathrm {d} v = \frac {1 1 . 5 ^ {3} - 1 0 . 5 ^ {3}}{3}
$$

so

$$
\operatorname {V a r} (Z) = 4 \left(\frac {1 1 . 5 ^ {3} - 1 0 . 5 ^ {3}}{3}\right) + 4 ^ {2} \left(\frac {1}{1 2}\right) = \boxed {4 8 5, 6 6 7}
$$

24. [Section 53.1] $\rho(X)$ does not satisfy translation invariance. For example, if $X$ is uniform on $(0,1)$, then $\mathbf{E}[X^2] = 1/3$ while $\mathbf{E}[(X + 1)^2] = 7/3$, and $\sqrt{7/3} \neq 1 + \sqrt{4/3}$. However, it satisfies positive homogeneity; $\mathbf{E}[(cX)^2] = c^2\mathbf{E}[X^2]$, and after taking square roots $\rho(cX) = c\rho(X)$. And it satisfies monotonicity; if $Y \geq X$, then $Y^2 \geq X^2$ (assuming they're both positive), so $\mathbf{E}[Y^2] \geq \mathbf{E}[X^2]$ and taking square roots maintains the inequality. (D)

25. [Section 46.2] The development factor from development year 3 to ultimate is $(2.2 + 1.1) / 2.2 = 1.5$. So the Bornhuetter-Ferguson reserve in millions is, by equation (46.2),

$$
\left(1 - \frac {1}{1 . 5}\right) (2. 2 + 0. 5) = \boxed {0. 9} \quad (\mathbf {D})
$$

26. [Lesson 48] Premiums at current rates are

$$
1, 0 0 0 (1 0, 0 0 0) + 1, 0 0 0 (1. 5) (2 0 0 0) + 1, 0 0 0 (2. 0) (2 0 0 0) = 3 0, 0 0 0, 0 0 0
$$

Losses for the three territories add up to 21,000,000. The effective loss ratio is $21 / 30 = 0.7$. The indicated rate change is $0.7 / 0.65 - 1 = \boxed{0.0769}$. (D)

²Suggested by Francois Demers-Telmosse

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1577 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 27-30

27. [Lesson 51] The loss elimination ratio is

$$
\begin{array}{l}
\mathrm{LER} = 1 - \left(\frac{\theta}{\theta + 500}\right)^{\alpha - 1} \\
= 1 - \left(\frac{1000k}{1000k + 500}\right)^{k - 1} \\
= 1 - \left(\frac{2k}{1 + 2k}\right)^{k - 1} \\
= 1 - \left(1 - \frac{1}{1 + 2k}\right)^{k - 1} \\
= 1 - \left(1 - \frac{1}{1 + u}\right)^{u / 2 - 1}
\end{array}
$$

where $u = 2k$. As $u \to \infty$, the $-1$ in the exponent can be dropped since $1 - \frac{1}{1 + \alpha}$ goes to 1. The limit is then $1 - e^{-1/2}$. (D)

28. [Lessons 53 and 59] We calculate mean and variance of $S$ using the Poisson compound variance formula.

$$
\mathbf{E}[X] = e^{2 + 1.5^2 / 2} = 22.7599
$$

$$
\mathbf{E}[X^2] = e^{4 + 2(1.5^2)} = 4914.7688
$$

$$
\mathbf{E}[S] = 3(22.7599) = 68.2797
$$

$$
\operatorname{Var}(S) = 3(4914.7688) = 14,744.307
$$

The normal approximation is with a distribution having $\mu = 68.2797$ and $\sigma^2 = 14,744.307$. Using formula (53.7),

$$
\phi(z_{0.80}) = \phi(0.842) = \frac{e^{-0.842^2 / 2}}{\sqrt{2\pi}} = 0.279873
$$

$$
\begin{array}{l}
\operatorname{TVaR}_{0.8}(S) = \mu + \sigma \frac{\phi(0.842)}{0.2} \\
= 68.2797 + \sqrt{14,744.307} \left(\frac{0.279873}{0.2}\right) = \boxed{238.20} \tag{E}
\end{array}
$$

29. [Subsection 46.2.2] We want to develop losses to 2024 and 2025, and then the difference is the amount anticipated to be paid in 2025. We'll have to calculate all development factors through year 3 in order to make this calculation.

$$
f_{0,1} = \frac{850 + 860 + 980 + 980}{800 + 825 + 900 + 930} = 1.0622
$$

$$
f_{1,2} = \frac{875 + 900 + 1030}{850 + 860 + 980} = 1.0428
$$

$$
f_{2,3} = \frac{900 + 915}{875 + 900} = 1.0225
$$

The projected amount paid in 2025 on AY2022 losses is $1000(1.0622)(1.0428)(0.0225) = \boxed{24.96}$. (E)

30. [Lesson 43] The risk-neutral probability of an up is $\frac{e^{0.04/3} - 0.8}{1.2 - 0.8} = 0.533557$. The ending prices of the stock at the 4 ending nodes, from top to bottom, are $60(1.2^3) = 103.68$, $60(1.2^2)(0.8) = 69.12$, $60(1.2)(0.8^2) = 46.08$, and $60(.8^3) = 30.72$. The option pays off at the two upper nodes.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1578 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 31-32

At the end of 3 months, the value of the option at the upper node is

$$
C_u = e^{-2(0.04)/3} \left((0.533557^2)(43.68) + 2(0.533558)(1 - 0.533557)(9.12)\right) = 16.5277
$$

At the lower node, the value of the option is

$$
C_d = e^{-2(0.04/3)} \left(0.533557^2(9.12)\right) = 2.5280
$$

The amount borrowed in the replicating portfolio, by formula (42.9), is

$$
- e^{-0.04/3} \left(\frac{1.2(2.5280) - 0.8(16.5277)}{1.2 - 0.8}\right) = \boxed{25.1341} \quad (\mathbf{B})
$$

31. [Lesson 63] As usual, when writing the likelihood function, we can omit the $+1$ on the $\alpha$ exponent in the denominator, since that is a constant factor. The likelihood function, omitting multiplicative constants, is

$$
L(\alpha) = \frac{\alpha^4 (1000^{\alpha(1+1/1.1+1/1.1^2+1/1.1^3)})}{(1500^\alpha)(1700^{\alpha/1.1})(1600^{\alpha/1.1^2})(1700^{\alpha/1.1^3})}
$$

Logging and differentiating,

$$
\begin{array}{l}
l(\alpha) = 4 \ln \alpha + 3.486852 \alpha \ln 1000 - \alpha \left( \ln 1500 + \frac{\ln 1700}{1.1} + \frac{\ln 1600}{1.1^2} + \frac{\ln 1700}{1.1^3} \right) \\
= 4 \ln \alpha + 24.08632 \alpha - 25.76128 \alpha \\
= 4 \ln \alpha - 1.67496 \alpha \\
\end{array}
$$

$$
\begin{array}{l}
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{4}{\alpha} - 1.67496 = 0 \\
\alpha = \frac{4}{1.67496} = 2.388122 \\
\end{array}
$$

The probability that aggregate losses in year 5 exceed 700 is

$$
\left(\frac{1000}{1700}\right)^{\alpha/1.1^4} = \left(\frac{10}{17}\right)^{2.388122/1.1^4} = \boxed{0.420833} \quad (\mathbf{A})
$$

32. [Section 46.1 and Subsection 47.2.4] We'll multiply pre-$5/1/2020$ premiums by 1.1 to bring them to current levels. We will multiply all written premiums by the portion of the six-month period that is in CY3. The results are:

|  Date Sold | Written Premium | Current Rate Factor | Portion of 6-month Period | Earned Premium at Current Rates  |
| --- | --- | --- | --- | --- |
|  2/1/2020 | 11,000 | 1.1 | 1 | 12,100  |
|  4/1/2020 | 25,000 | 1.1 | 1 | 27,500  |
|  7/1/2020 | 13,000 | 1.0 | 1 | 13,000  |
|  10/1/2020 | 5,000 | 1.0 | 1/2 | 2,500  |
|  11/15/2020 | 20,000 | 1.0 | 1/4 | 5,000  |
|  Total |   |   |   | 60,100  |

(D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1579 -->

PRACTICE EXAM 10, SOLUTIONS TO QUESTIONS 33-34

33. [Lesson 62] Calculate expected annual claim costs.

$$
\mathbf {E} [ N ] = 0. 3 (1) + 0. 2 (2) = 0. 7
$$

$$
\mathbf {E} [ X ] = 0. 6 (2) + 0. 3 (3) + 0. 1 (5) = 2. 6
$$

$$
\mathbf {E} [ S ] = 0. 7 (2. 6) = 1. 8 2
$$

Calculate probabilities of  $S = 0,2,3,4$

$$
\Pr (S = 0) = 0. 5
$$

$$
\Pr (S = 2) = 0. 3 (0. 6) = 0. 1 8
$$

$$
\Pr (S = 3) = 0. 3 (0. 3) = 0. 0 9
$$

$$
\Pr (S = 4) = 0. 2 (0. 6 ^ {2}) = 0. 0 7 2
$$

We'll calculate  $\mathbf{E}[S\wedge 5]$  directly as the sum of probabilities of each value up to 5 times the value.

$$
\mathbf {E} [ X \wedge 5 ] = 0. 1 8 (2) + 0. 0 9 (3) + 0. 0 7 2 (4) + (1 - 0. 5 - 0. 1 8 - 0. 0 9 - 0. 0 7 2) (5) = 1. 7 0 8
$$

Expected annual payments under the reinsurance contract are  $\mathbf{E}[S] - \mathbf{E}[S\wedge 5] = 1.82 - 1.708 = \boxed{0.112}$  (D)

34. [Lesson 67] Use formula (67.1). Compare the coefficients of variation. For a gamma,  $\mu = \alpha \theta$  and  $\sigma^2 = \alpha \theta^2$ , so  $\sigma^2 / \mu^2 = 1 / \alpha$ . For an inverse gamma,  $\mu = \theta / (\alpha - 1)$  and  $\mathbf{E}[X^2] = \theta^2 / (\alpha - 1)(\alpha - 2)$ , so

$$
\frac {\sigma^ {2}}{\mu^ {2}} = \frac {\theta^ {2} / (\alpha - 1) (\alpha - 2)}{\theta^ {2} / (\alpha - 1) ^ {2}} - 1 = \frac {\alpha - 1}{\alpha - 2} - 1 = \frac {1}{\alpha - 2}
$$

For a Pareto

$$
\frac {\sigma^ {2}}{\mu^ {2}} = \frac {2 \theta^ {2} / (\alpha - 1) (\alpha - 2)}{\theta^ {2} / (\alpha - 1) ^ {2}} - 1 = \frac {2 (\alpha - 1)}{\alpha - 2} - 1 = \frac {\alpha}{\alpha - 2}
$$

The inverse gamma's coefficient of variation is higher than the gamma's, and since  $\alpha > 2$ , the Pareto's is higher than the inverse gamma's. (A)

![img-11.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1579-i0-img-11.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1580 -->

PRACTICE EXAM 11, SOLUTION TO QUESTION 1

# Answer Key for Practice Exam 11

|  1 | D  |
| --- | --- |
|  2 | A  |
|  3 | B  |
|  4 | B  |
|  5 | B  |
|  6 | D  |
|  7 | B  |
|  8 | A  |
|  9 | A  |
|  10 | D  |
|  11 | B  |
|  12 | A  |
|  13 | B  |
|  14 | A  |
|  15 | A  |
|  16 | A  |
|  17 | A  |
|  18 | A  |
|  19 | A  |
|  20 | E  |
|  21 | B  |
|  22 | D  |
|  23 | B  |
|  24 | D  |
|  25 | C  |
|  26 | B  |
|  27 | C  |
|  28 | E  |
|  29 | A  |
|  30 | D  |

# Practice Exam 11

1. [Lesson 37] We need to calculate the losses if the insured dies in year 2, year 3, or survives. We'll call them  ${}_{1}L\left( 2\right)$ ,  ${}_{1}L\left( 3\right)$ , and  ${}_{1}L\left( 4\right)$  respectively. Expenses in each year are  $438.19\left( {0.03}\right)  + 2 = {15.1457}$  ,so net receipts at the beginning of the year are  ${438.19} - {15.1457} = {423.0443}$  .

$$
\begin{array}{l} { } _ { 1 } L ( 2 ) = 0 . 9 5 ( 1 0 , 0 0 0 ) - 4 2 3 . 0 4 4 3 = 9 0 7 6 . 9 5 6 \\ { } _ { 1 } L ( 4 ) = - 4 2 3 . 0 4 4 3 ( 1 + 0 . 9 5 ) = - 8 2 4 . 9 3 6 4 \\ { } _ { 1 } L ( 3 ) = { } _ { 1 } L ( 4 ) + 0 . 9 5 ^ { 2 } ( 2 0 , 0 0 0 ) = 1 7 , 2 2 5 . 0 6 4 \\ \end{array}
$$

We'll calculate the first and second moments, and then the variance. The probabilities are  $q_{76} = 0.03$  for  $_1L(2)$ ,  $_1q_{76} = 0.97(0.04) = 0.0388$  for  $_1L(3)$ , and  $1 - 0.03 - 0.0388 = 0.9312$  for  $_1L(4)$ .

$$
\begin{array}{l} \mathbf {E} [ _ {1} L ] = 0. 0 3 (9 0 7 6. 9 5 6) + 0. 0 3 8 8 (1 7, 2 2 5. 0 6 4) + 0. 9 3 1 2 (- 8 2 4. 9 3 6 4) = 1 7 2. 4 6 \\ \mathbf {E} \left[ _ {1} L ^ {2} \right] = 0. 0 3 (9 0 7 6. 9 5 6 ^ {2}) + 0. 0 3 8 8 (1 7, 2 2 5. 0 6 4 ^ {2}) + 0. 9 3 1 2 (8 2 4. 9 3 6 4 ^ {2}) = 1 4, 6 1 7, 5 0 3 \\ \operatorname {V a r} \left( \begin{array}{l} 1 \\ L \end{array} \right) = 1 4, 6 1 7, 5 0 3 - 1 7 2. 4 6 ^ {2} = \boxed {1 4, 5 8 7, 7 6 1} \quad (\mathbf {D}) \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1581 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 2-4
1559

2. [Lesson 7] We'll calculate $_{20}p_{30}$ and $_{21}p_{30}$. Dividing the second by the first yields $p_{50}$. Superscripts of NS and S will be used for non-smokers and smokers.

$$
\begin{array}{l}
\int_{30}^{u} \mu_{30+t}^{\mathrm{NS}} \, \mathrm{d}t = \int_{30}^{u} 0.0001t \, \mathrm{d}t = 0.00005(u^{2} - 30^{2}) \\
\int_{30}^{50} \mu_{30+t}^{\mathrm{NS}} \, \mathrm{d}t = 0.00005(50^{2} - 30^{2}) = 0.08 \\
\quad_{20} p_{30}^{\mathrm{NS}} = \exp(-0.08) = 0.923116 \\
\int_{30}^{51} \mu_{30+t}^{\mathrm{NS}} \, \mathrm{d}t = 0.00005(51^{2} - 30^{2}) = 0.08505 \\
\quad_{21} p_{30}^{\mathrm{NS}} = \exp(-0.08505) = 0.918466 \\
\int_{30}^{u} \mu_{30+t}^{\mathrm{S}} \, \mathrm{d}t = \int_{30}^{u} 0.0002t \, \mathrm{d}t = 0.0001(u^{2} - 30^{2}) \\
\int_{30}^{50} \mu_{30+t}^{\mathrm{S}} \, \mathrm{d}t = 0.0001(50^{2} - 30^{2}) = 0.16 \\
\quad_{20} p_{30}^{\mathrm{S}} = \exp(-0.16) = 0.852144 \\
\int_{30}^{51} \mu_{30+t}^{\mathrm{S}} \, \mathrm{d}t = 0.0001(51^{2} - 30^{2}) = 0.1701 \\
\quad_{21} p_{30}^{\mathrm{S}} = \exp(-0.1701) = 0.843580 \\
\end{array}
$$

Incorporating the $75\% / 25\%$ weights:

$$
\begin{array}{l}
_{20} p_{30} = 0.75(0.923116) + 0.25(0.852144) = 0.905373 \\
\quad_{21} p_{30} = 0.75(0.918466) + 0.25(0.843580) = 0.899745 \\
p_{50} = \frac{0.899745}{0.905373} = 0.993784 \\
1000 q_{50} = 1000(1 - 0.993784) = \boxed{6.216} \quad (\mathbf{A}) \\
\end{array}
$$

3. [Lesson 7] Between 55 and 60, $\mu_{55 + t} = 0.015 + 0.001t$. Then

$$
\int_{0}^{5} \mu_{55 + t} \, \mathrm{d}t = \left(0.015t + 0.0005t^{2}\right)\bigg|_{0}^{5} = 0.015(5) + 0.0005(25) = 0.0875
$$

Since the function is a line, one could also use geometry for this integral: it is the area of a trapezoid with width 5 (from 55 to 60) and heights 0.015 (at 55) and 0.02 (at 60), so $\left(\frac{1}{2}\right)(0.015 + 0.02)(5) = 0.0875$. Either way, we conclude that $5p_{55} = e^{-0.0875}$. Also, $5p_{60} = e^{-5(0.02)} = e^{-0.1}$. So

$$
_{10} p_{55} = e^{-0.0875} e^{-0.1} = e^{-0.1875} = \boxed{0.829029} \quad (\mathbf{B})
$$

4. [Section 24.1] Since the tables don't include $m = 6$, we'll have to compute $\alpha(6)$ and $\beta(6)$.

$$
\begin{array}{l}
i^{(6)} = 6(1.05^{1/6} - 1) = 0.04899 \\
d^{(6)} = 6\left(1 - (1 - 0.04762^{1/6})\right) = 0.04859 \\
\alpha(6) = \frac{(0.05)(0.04762)}{(0.04899)(0.04859)} = 1.00019 \\
\beta(6) = \frac{0.05 - 0.04899}{(0.04899)(0.04859)} = 0.42467 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1582 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 5-8

Now we can compute the expected present value of the annuity.

$$
\begin{array}{l}
\bar{a}_{62:500}^{(6)} = \alpha(6) \bar{a}_{62:501} - \beta(6)(1 - 20E_{62}) \\
= 1.00019(12.2145) - 0.42467(1 - 0.27698) = 11.9098 \\
\end{array}
$$

$$
30,000 \bar{a}_{62:501}^{(6)} = 30,000(11.9098) = \boxed{357,294} \quad (\mathbf{B})
$$

5. [Lesson 51] By definition, the loss elimination ratio is $\mathbf{E}[X \wedge 500] / \mathbf{E}[X]$. We use the tables to compute the two expectations.

$$
\begin{array}{l}
\mathbf{E}[X] = \exp\left(\mu + \frac{1}{2} \sigma^2\right) \\
= e^{5 + 0.5(2^2)} = 1096.63 \\
\end{array}
$$

$$
\begin{array}{l}
\Phi\left(\frac{\ln 500 - 5 - 2^2}{2}\right) = \Phi(-1.39) = 0.0823 \\
F(500) = \Phi\left(\frac{\ln 500 - 5}{2}\right) = \Phi(0.61) = 0.7291 \\
\mathbf{E}[X \wedge 500] = 1096.63(0.0823) + 500(1 - 0.7291) = 225.7 \\
\mathrm{LER}(500) = \frac{225.7}{1096.63} = \boxed{0.2058} \quad (\mathbf{B})
\end{array}
$$

6. [Section 46.2] We back out paid losses by dividing by development factors minus 1. For AY1, $500 / 0.050 = 10,000$. For AY2,

$$
\frac{1,500}{(1.265)(1.050) - 1} = 4,569.69
$$

For AY3,

$$
\frac{2,000}{(1.420)(1.265)(1.050) - 1} = 2257.04
$$

For AY4,

$$
\frac{4,000}{(2.400)(1.420)(1.265)(1.050) - 1} = 1134.21
$$

Total paid to date is $10,000 + 4,569.69 + 2,257.04 + 1,134.21 = \boxed{17,961}$. (D)

7. [Lesson 13] The EPV of a unit 10-year term life insurance is $\sum_{k=0}^{9} v^{k+1}_k p_x q_{x+k}$. We must change the last two terms in this formula. Currently, they are

$$
v^9_8 p_{60} q_{68} + v^{10_9} p_{60} q_{69} = \frac{(0.892)(0.020)}{1.05^9} + \frac{(0.892)(1 - 0.020)(0.023)}{1.05^{10}} = 0.023843
$$

and after changing $q_{68}$ the sum becomes

$$
\frac{(0.892)(0.018)}{1.05^9} + \frac{(0.892)(1 - 0.018)(0.023)}{1.05^{10}} = 0.022718
$$

The new EPV is $11,496 + 2271.8 - 2384.3 = \boxed{11383.5}$. (B)

8. [Lesson 53] For a normal random variable, $\mathrm{VaR}_p(X) = \mu + z_p \sigma$, whereas $\mathrm{TVaR}_p(X) = \mu + \sigma \phi(z_p)/(1 - p)$. Here, $z_p = z_{0.95} = 1.645$, and

$$
\phi(1.645) = \frac{e^{-1.645^2/2}}{\sqrt{2\pi}} = 0.103111
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1583 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 9-11
1561

$$
\frac {\phi (1.645)}{0.05} = 2.062
$$

Therefore, $\mathrm{TVaR}_{0.95}(X) - \mathrm{Var}_{0.95}(X) = (2.062 - 1.645)\sigma = 0.417\sigma$. Setting this equal to $10$, $\sigma = 10 / 0.417 = \boxed{24}$. (A)

9. [Lesson 63] Let $u = e^{-1000 / \theta}$. The likelihood function is

$$
\begin{array}{l}
L (\theta) = (1 - u) ^ {80} (u - u ^ {3}) ^ {15} u ^ {15} = (1 - u) ^ {95} (1 + u) ^ {15} u ^ {30} \\
l (\theta) = 95 \ln (1 - u) + 15 \ln (1 + u) + 30 \ln u \\
\frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {95}{1 - u} + \frac {15}{1 + u} + \frac {30}{u} = 0 \\
-95 u - 95 u ^ {2} + 15 u - 15 u ^ {2} + 30 - 30 u ^ {2} = 0 \\
140 u ^ {2} + 80 u - 30 = 0 \\
14 u ^ {2} + 8 u - 3 = 0 \\
u = \frac {- 8 + \sqrt {64 + 168}}{28} = 0.258270 \\
e ^ {- 1000 / \theta} = 0.258270 \\
\theta = - \frac {1000}{\ln 0.258270} = 738.69 \\
\end{array}
$$

The payment per loss for a deductible of 500 is

$$
\mathbf {E} [ X ] - \mathbf {E} [ X \wedge 500 ] = \theta e ^ {- 500 / \theta} = 738.69 e ^ {- 500 / 738.69} = \boxed{375.40} \tag {A}
$$

10. [Lesson 59]

$$
\begin{array}{l}
\mathbf {E} [ N ] = 0.02 \\
\operatorname {Var} (N) = 0.02(1.1) = 0.022 \\
\mathbf {E} [ X ] = \frac {2000}{6 - 1} = 400 \\
\operatorname {Var} (X) = \frac {2 (2000 ^ {2})}{(5) (4)} - 400 ^ {2} = 240,000 \\
\mathbf {E} [ S ] = 0.02(400) = 8 \\
\operatorname {Var} (S) = 0.02(240,000) + 0.022(400 ^ {2}) = 8320 \\
\Phi \left(\frac {12 - 8}{\sqrt {8320}}\right) = \Phi (0.04385) = \boxed{0.51749} \tag {D} \\
\end{array}
$$

11. [Section 33.1]

In terms of the premium $G$, the mean loss per unit insurance is

$$
A _ {3 0} - G \bar {a} _ {3 0} = 0.265 - \left(\frac {1 - 0.265}{0.05}\right) G = 0.265 - 14.7 G
$$

and the standard deviation per unit is

$$
\sqrt {2 A _ {3 0} - A _ {3 0} ^ {2}} \left(1 + \frac {G}{d}\right) = \sqrt {0.095 - 0.265 ^ {2}} (1 + 20 G) = 0.157401 + 3.148015 G
$$

For the portfolio, the mean is multiplied by $10,000(200) + 20,000(50) = 3,000,000$ and the standard deviation is multiplied by $\sqrt{10,000^2(200) + 20,000^2(50)} = 200,000$. We would like the $80^{\text{th}}$ percentile of loss to equal 0. The $80^{\text{th}}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1584 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 12-15

percentile of a standard normal distribution is 0.842. We set mean plus 0.842 times standard deviation equal to 0 and solve for $G$. We'll drop the last five zeros of 3,000,000 and 200,000.

$$
\begin{array}{l}
(30)(0.265 - 14.7G) + 0.842(2)(0.157401 + 3.148015G) = 0 \\
8.215063 - 435.69874G = 0 \\
G = 0.01885 \\
\end{array}
$$

For 1000, the premium is 18.85. (B)

12. [Lesson 62] Let $f_{k}$ be the probability of a loss size equal to $k$. Then for the zero-truncated Poisson,

$$
\begin{array}{l}
f_{1} = \frac{1}{e - 1} = 0.5820 \\
f_{2} = \frac{1^{2}}{2(e - 1)} = 0.2910 \\
\end{array}
$$

We calculate the probability of aggregate losses of $k = 0, 1, 2$, which we'll call $g_{k}$.

$$
\begin{array}{l}
g_{0} = 0.3 \\
g_{1} = 0.4f_{1} = 0.4(0.5820) = 0.2328 \\
g_{2} = 0.1f_{1}^{2} + 0.4f_{2} = 0.1(0.5820^{2}) + 0.4(0.2910) = 0.1503 \\
\end{array}
$$

The probability of 3 or more in aggregate losses is $1 - 0.3 - 0.2328 - 0.1503 = 0.3169$. Expected retained losses are $0.2328(1) + 0.1503(2) + 0.3169(3) = 1.484$. (A)

13. [Section 64.5] By Bernoulli maximum likelihood, $e^{-\lambda} = 0.5$, so $\lambda = -\ln 0.5 = \boxed{0.6931}$. (B)

14. [Lesson 13] A whole life insurance can be decomposed into a 10-year term insurance followed by a 10-year deferred insurance, so

$$
A_{71} = A_{71:\overline{101}}^{1} + {}_{10}E_{71} A_{81}
$$

With $i = 0, A_{71:\overline{101}}^{1}$ has present value of 1 if death occurs in 10 years, 0 otherwise, so

$$
A_{71:\overline{101}}^{1} = {}_{10}q_{71} = 1 - \frac{l_{81}}{l_{71}} = 1 - \frac{73,186.3}{90,134.0} = 1 - 0.811972 = 0.188028
$$

Also, ${}_{10}E_{71} = v^{10} {}_{10}p_{71} = {}_{10}p_{71} = 0.811972$. So the expected present value of our insurance is

$$
1000(0.188028 + 0.811972(0.60984)) = \boxed{683.20} \quad (\mathbf{A})
$$

15. [Lesson 29] Let's calculate the gross premium $G$.

$$
\begin{array}{l}
G(0.95\bar{a}_{65:\overline{201}} - 0.3) = 1000\bar{A}_{65:\overline{201}} + \bar{a}_{65:\overline{201}} \\
\bar{A}_{65:\overline{201}} = \frac{i}{\bar{o}} A_{65:\overline{201}}^{1} + A_{65:\overline{201}}^{1} \\
= (1.0248)(0.43371 - 0.24381) + 0.24381 = 0.43842 \\
\end{array}
$$

$$
\begin{array}{l}
0.95\bar{a}_{65:\overline{201}} - 0.3 = 0.95(11.8920) - 0.3 = 10.9974 \\
10.9974G = 438.42 + 11.8920 = 450.31 \\
G = \boxed{40.9470} \quad (\mathbf{A}) \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1585 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 16-18
1563

![img-12.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1585-i0-img-12.jpeg)
Figure A.1: Parallelogram diagram for question 17

16. [Lesson 10] We will use primes for the revised values.

$$
24.5 = e_{60} = p_{60}(1 + e_{61}) = 0.995(1 + e_{61})
$$

$$
1 + e_{61} = \frac{24.5}{0.995}
$$

$$
e_{60}' = p_{60}'(1 + e_{61}) = \frac{0.985}{0.995}(24.5) = \boxed{24.254} \tag{A}
$$

17. [Section 47.2.4] See figure A.1. The current premium level is $(1.06)(1.02) = 1.0812$ times the original level. For the first half of 2020, the 1.06 level is charged in a triangle that is $2/3$ of the width of the 6 months period and is of height $1/3$, since 4 months pass from March to June, so its area is $(1/2)(2/3)(1/3) = 1/9$. Thus the average level of earned premiums in the first half of 2020 is $8/9(1) + 1/9(1.06) = 1.00667$.

In the second half of 2020, the trapezoid of the 1.06 rate has a base of 1. The heights are $1/3$ and $5/6$, since 10 months elapse from March to December. So the area of the trapezoid is $1/2(1/3 + 5/6) = 7/12$. The average level of earned premiums in the second half of 2020 is $5/12(1) + 7/12(1.06) = 1.035$.

On-level factors are $1.0812 / 1.00667 = 1.07404$ for first half of 2020 and $1.08 / 1.035 = 1.04464$ for second half of 2020. On-level premium for 2020 is $1.07404(9,000,000) + 1.04464(12,000,000) = \boxed{22,202,010}$. (A)

18. [Lesson 36] After 5 years, the group will have a greater proportion of females. Thus with time, the force of mortality for the group as a whole drops while the premium is level, so we expect a negative reserve. We will use the insurance-ratio formula to evaluate the reserve.

Initially, the insurance per member, assuming each member is age $x$ (initial age doesn't matter because $\mu$ is constant), because of the 50-50 weighting, is

$$
\begin{aligned}
\bar{A}_x &amp;= \int_0^\infty \left(0.5 \mu_{\text{female}} e^{-(\mu_{\text{female}} + \delta)t} + 0.5 \mu_{\text{male}} e^{-(\mu_{\text{male}} + \delta)t}\right) dt \\
&amp;= \int_0^\infty \left((0.5) 0.01 e^{-(0.01 + 0.03)t} + (0.5) 0.02 e^{-(0.02 + 0.03)t}\right) dt \\
&amp;= 0.5 \int_0^\infty \left(0.01 e^{-0.04t} + 0.02 e^{-0.05t}\right) dt \\
&amp;= (0.5) \left(\frac{1}{4} + \frac{2}{5}\right) = 0.325
\end{aligned}
$$

After 5 years, $50e^{-0.1}$ males and $50e^{-0.05}$ females survive, so the insurance per member is

$$
\begin{aligned}
\bar{A}_{x+5} &amp;= \frac{\int_0^\infty \left((e^{-0.05}) 0.01 e^{-0.04t} + (e^{-0.1}) 0.02 e^{-0.05t}\right) dt}{e^{-0.05} + e^{-0.1}} \\
&amp;= \frac{\frac{1}{4} e^{-0.05} + \frac{2}{5} e^{-0.1}}{e^{-0.05} + e^{-0.1}}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1586 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 19-23

$$
= 0.323125
$$

Therefore, the net premium reserve per member is

$$
{ } _ { 5 } V = \frac { \bar { A } _ { x + 5 } - \bar { A } _ { x } } { 1 - \bar { A } _ { x } } = \frac { 0.323125 - 0.325 } { 1 - 0.325 } = \boxed { - 0.002780 } \quad \text{(A)}
$$

19. [Lesson 48] The effective loss ratio is $580,000 / 800,000 = 0.725$. Based on the indicated rate change,

$$
\frac {0.725 + \text{Fixed expense ratio}}{0.65} - 1 = 0.138
$$

so

$$
\text{Fixed expense ratio} = 1.138(0.65) - 0.725 = 0.0147
$$

This is equal to fixed expenses per exposure divided by $800,000 / 1,000 = 800$, so fixed expenses per exposure are $800(0.0147) = \boxed{11.76}$. (A)

20. [Lesson 5] All statements are true. (E)

21. [Lesson 24] Let $Z$ be a whole life insurance of 1 on (65) with benefits paid at the end of the quarter.

$$
\mathbf {E} [ Z ] = \frac {i}{i ^ {(4)}} A _ {6 5} = 1.01856(0.35477) = 0.36135
$$

$$
\mathbf {E} [ Z ^ {2} ] = \frac {^ {2} i}{^ {2} i ^ {(4)}} ^ {2} A _ {6 5}
$$

$$
{ } ^ { 2 } i = 1.05 ^ {2} - 1 = 0.1025
$$

$$
{ } ^ { 2 } i ^ { ( 4 ) } = 4(1.1025 ^ { 0.25 } - 1 ) = 0.09878
$$

$$
\mathbf {E} [ Z ^ {2} ] = \frac {0.1025}{0.09878} (0.15420) = 0.16001
$$

$$
\operatorname {Var} (Z) = 0.16001 - 0.36135 ^ {2} = 0.02943
$$

$$
\operatorname {Var} (0.1 Y) = \frac {\operatorname {Var} (Z)}{(d ^ {(4)}) ^ {2}} = \frac {0.02943}{0.04849 ^ {2}} = 12.52
$$

$$
\operatorname {Var} (Y) = \boxed {1252} \quad \text{(B)}
$$

22. [Lesson 66] Calculate $1 + \mathrm{CV}_X^2 = \mathbf{E}[X^2] / \mathbf{E}[X]^2$ for a Weibull.

$$
\mathbf {E} [ X ] = \theta \Gamma \left(1 + \frac {1}{\tau}\right) = \theta \Gamma (5) = 24 \theta
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = \theta^ {2} \Gamma \left(1 + \frac {2}{\tau}\right) = \theta^ {2} \Gamma (9) = 40,320 \theta^ {2}
$$

$$
\frac {\mathbf {E} \left[ X ^ {2} \right]}{\mathbf {E} [ X ] ^ {2}} = \frac {40,320}{24 ^ {2}} = 70
$$

Expected claims needed for full credibility is $\left(\frac{2.576}{0.1}\right)^2 (70) = \boxed{46,450}$. (D)

23. [Lesson 56] The second moment is $\operatorname{Var}(N) + \mathbf{E}[N]^2 = 13 + 4^2 = 29$. Let $\lambda_1$ and $\lambda_2$ be the 2 Poisson parameters. The second moment of a Poisson is $\operatorname{Var}(N) + \mathbf{E}[N]^2 = \lambda + \lambda^2$. Equating the first two moments of the mixture,

$$
0.5(\lambda_1 + \lambda_2) = 4
$$

$$
0.5(\lambda_1^2 + \lambda_1 + \lambda_2^2 + \lambda_2) = 29
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1587 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 24-25
1565

Solving,

$$
\lambda_ {1} = 8 - \lambda_ {2}
$$

$$
\lambda_ {1} ^ {2} + \lambda_ {2} ^ {2} + (\lambda_ {1} + \lambda_ {2}) = 58
$$

$$
\lambda_ {1} ^ {2} + \lambda_ {2} ^ {2} = 50
$$

$$
\lambda_ {1} ^ {2} + (8 - \lambda_ {1}) ^ {2} = 50
$$

$$
2 \lambda_ {1} ^ {2} - 16 \lambda_ {1} + 14 = 0
$$

$$
2 (\lambda_ {1} - 1) (\lambda_ {1} - 7) = 0
$$

$$
\lambda_ {1} = 1, 7
$$

One component has $\lambda = 1$ and the other has $\lambda = 7$. Let's compute probabilities. Using $(a, b, 0)$ rules helps; for each $\lambda, p_k = \frac{\lambda}{k} p_{k-1}$. For the mixture, $p_k$ is the average of the $p_k$'s of the components.

|  k | p_{k} for λ = 1 | p_{k} for λ = 7 | p_{k} for mixture | F(k)  |
| --- | --- | --- | --- | --- |
|  0 | 0.3679 | 0.0009 | 0.1844 | 0.1844  |
|  1 | 0.3679 | 0.0064 | 0.1871 | 0.3715  |
|  2 | 0.1839 | 0.0223 | 0.1031 | 0.4747  |
|  3 | 0.0613 | 0.0521 | 0.0567 | 0.5314  |

Since $F(2) < 0.5$ and $F(3) \geq 0.5$, the median is 3. (B)

24. [Section 24.2 and Lesson 29] We'll need $\tilde{a}_x$ for the expenses and $\tilde{a}_x^{(12)}$ for the premiums.

$$
\tilde {a} _ {x} = \frac {1 - 0 . 2 5}{0 . 0 5} = 1 5
$$

$$
\mu_ {x} \approx - 0. 5 (\ln 0. 9 8 5 + \ln 0. 9 8 2) = 0. 0 1 6 6 3 9
$$

$$
\tilde {\delta} = - \ln (1 - d) = - \ln 0. 9 5 = 0. 0 5 1 2 9 3
$$

$$
\tilde {a} _ {x} ^ {(1 2)} \approx 1 5 - \frac {1 1}{2 4} - \frac {1 4 3}{1 7 2 8} (0. 0 5 1 2 9 3 + 0. 0 1 6 6 3 9) = 1 4. 5 3 6 0
$$

Set up the equation of value for the gross premium $G$.

$$
G \left(\tilde {a} _ {x} ^ {(1 2)} - 0. 0 5 \tilde {a} _ {x} - 0. 4 5\right) = 1 0, 0 0 0 A _ {x} + 4 \tilde {a} _ {x} + 4 6
$$

$$
G (1 4. 5 3 6 0 - 0. 0 5 (1 5) - 0. 4 5) = 2 5 0 0 + 4 (1 5) - 4 6
$$

$$
1 3. 3 3 6 0 4 G = 2 6 0 6
$$

$$
G = \frac {2 6 0 6}{1 3 . 3 3 6 0 4} = 1 9 5. 4 1
$$

On a monthly basis, the premium is $195.41 / 12 = \boxed{16.28}$. (D)

25. [Section 4.1] The distribution function is

$$
F (x) = \left\{ \begin{array}{l l} \frac {0 . 5 x}{1 0} &amp; 0 \leq x \leq 5 \\ 0. 2 5 + 0. 5 \left(\frac {x - 5}{1 0}\right) + 0. 5 \left(\frac {x - 5}{5}\right) = 0. 2 5 + 0. 1 5 (x - 5) &amp; 5 \leq x \leq 1 0 \end{array} \right.
$$

Setting this equal to 0.75, we have

$$
0. 2 5 + 0. 1 5 (x - 5) = 0. 7 5
$$

$$
x = 5 + \frac {0 . 5}{0 . 1 5} = \boxed {8 \frac {1}{3}} \quad (\mathbf {C})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1588 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 26-28

26. [Lesson 11] The probability of them both dying in a year is $q_{90:90} = 0.1^2 = 0.01$. We calculate the probability that Kevin dies second within a year, $q_{90:90}^2$. Kevin's density is $_{t}p_{x}\mu_{x + t} = 0.1$ and Kira's probability of dying before $t$ is $_{t}q_{y} = 1 - 0.9^{t}$

$$
\begin{array}{l}
q_{90:90}^2 = \int_0^1 {}_t p_x \mu_{x + t} {}_t q_y \, dt \\
= 0.1 \int_0^1 (1 - 0.9^t) \, dt \\
= 0.1 \left(t - \frac{0.9^t}{\ln 0.9}\right)\bigg|_0^1 \\
= 0.1 \left(1 - \frac{0.9 - 1}{\ln 0.9}\right) = 0.0050878 \\
\end{array}
$$

Dividing by $q_{90:90} = 0.01$, we get 0.50878. (B)

27. [Lesson 29] The future loss random variable is, in terms of the gross premium $G$ (note that $1/d = 1.04/0.04 = 26$):

$$
\begin{array}{l}
_0 L^g = 1000 v^{K+1} + 9 + 0.45G + (-G + 1 + 0.05G) \left(\frac{1 - v^{K+1}}{d}\right) \\
= v^{K+1} (1000 + 26(0.95G - 1)) + 9 + 0.45G + 26(1 - 0.95G) \\
\end{array}
$$

The variance of the future loss is

$$
\operatorname{Var}(_0 L^g) = \left(^2 A_{35} - A_{35}^2\right) (1000 + 26(0.95G - 1))^2
$$

Let's determine $G$.

$$
\ddot{a}_{35} = \frac{1 - A_{35}}{d} = (1 - 0.26)(26) = 19.24
$$

$$
G \ddot{a}_{35} = 1000 A_{35} + 0.45G + 9 + (0.05G + 1) \ddot{a}_{35}
$$

$$
G(0.95 \ddot{a}_{35} - 0.45) = 260 + 9 + 19.24
$$

$$
G(0.95(19.24) - 0.45) = 288.24
$$

$$
17.828G = 288.24
$$

$$
G = \frac{288.24}{17.828} = 16.1678
$$

Resuming the calculation of $\operatorname{Var}(_0 L^g)$

$$
0.95G - 1 = 0.95(16.1678) - 1 = 14.35941
$$

$$
\operatorname{Var}(_0 L^g) = (0.15 - 0.26^2) (1000 + 26(14.35941))^2 = 155,413
$$

The standard deviation of $_0 L^g$ is $\sqrt{155,413} = 394.22$. (C)

28. [Lesson 42] The value of the option at the end of a year is $40u - 45$ at the upper node. The value of the replicating portfolio at the upper node is $0.2625(40u) - 8.715$. Equating the two,

$$
40u - 45 = 0.2625(40u) - 8.715
$$

$$
29.5u = 36.285
$$

$$
u = 1.23 \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1589 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 29-31

29. [Lesson 5] None of these reasons appear in the textbook. While (I) may be true, the top-down approach to calculating the structured settlement doesn't support it. (II) makes no sense, and (III) is a little funny; usually some sort of insurance (like auto liability, medical malpractice, or workers comp) covers the cost. (A)

30. [Section 44.2] First we calculate the replicating portfolio initially. We then compute the value of the portfolio and the value of the call option at the end of one month. The excess of the former over the latter is the amount that is drawn out at the end of one month, since the value of the rebalanced portfolio equals the value of the calls.

The replicating portfolio is $100\Phi(d_1)$ shares of stock and $-100(50)e^{-rt}\Phi(d_2)$ of bonds.

$$
d_1 = \frac{(0.04 + 0.5(0.3^2))(1/2)}{0.3\sqrt{0.5}} = 0.20035
$$

$$
d_2 = 0.20035 - 0.3\sqrt{0.5} = -0.01179
$$

$$
100\Phi(d_1) = 57.940
$$

$$
\Phi(d_2) = 0.49530
$$

$$
5000e^{-0.5(0.04)}\Phi(d_2) = 2427.5
$$

At the end of one month, the replicating portfolio is worth

$$
45(57.940) - 2427.5e^{0.04/12} = 171.72
$$

The call option is worth

$$
d_1 = \frac{\ln(45/50) + (0.04 + 0.5(0.3^2))(5/12)}{0.3\sqrt{5/12}} = -0.36119
$$

$$
d_2 = -0.36119 - 0.3\sqrt{5/12} = -0.55484
$$

$$
\Phi(d_1) = 0.35898
$$

$$
\Phi(d_2) = 0.28950
$$

$$
e^{-0.04(5/12)}\Phi(d_2) = 0.28472
$$

$$
100C = 100(45(0.35898) - 50(0.28472)) = 191.82
$$

$$
\text{Cash} = 191.82 - 171.72 = \boxed{20} \quad (\mathbf{D})
$$

31. [Lesson 50] For a franchise deductible of 1000, the average payment per loss is

$$
\mathbf{E}[X] - \mathbf{E}[X \wedge 1000] + 1000 \Pr(X > 1000)
$$

Therefore, the ratio of expected payments to expected losses is

$$
1 - \frac{\mathbf{E}[X \wedge 1000] - 1000 \Pr(X > 1000)}{\mathbf{E}[X]}
$$

The moments $\mathbf{E}[X]$ and $\mathbf{E}[X \wedge 1000]$ may be looked up since $F(x)$ is a beta distribution with $X$ is beta with $\theta = 10,000$, $a = 1/2$, $b = 1$, but we'll calculate $\mathbf{E}[X]$ and $\mathbf{E}[X \wedge 1000]$ by integrating the survival function.

$$
\begin{array}{l}
\mathbf{E}[X] = \int_0^{10,000} \left(1 - \sqrt{\frac{x}{10,000}}\right) \mathrm{d}x \\
= 10,000 - \frac{2}{3} \left(\frac{10,000^{1.5}}{10,000^{0.5}}\right) = 3333.33 \\
\end{array}
$$

$$
\mathbf{E}[X \wedge 1000] = \int_0^{1000} \left(1 - \sqrt{\frac{x}{10,000}}\right) \mathrm{d}x
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1590 -->

PRACTICE EXAM 11, SOLUTIONS TO QUESTIONS 32-34

$$
\begin{array}{l}
= 1000 - \frac{x^{3/2} \left| \begin{array}{c} 1000 \\ 0 \end{array} \right|}{150} \\
= 1000 - \frac{1000^{3/2}}{150} = 789.18 \\
\end{array}
$$

$$
\begin{array}{l}
\Pr(X > 1000) = 1 - \sqrt{\frac{1000}{10,000}} = 0.68377 \\
\text{Answer} = 1 - \frac{789.18 - 1000(0.68377)}{3333.33} = \boxed{0.96838} \tag{D}
\end{array}
$$

32. [Section 46.2] From the given information,

$$
1,500,000 = \left(1 - \frac{1}{f_{\mathrm{ult}}}\right)(0.6)(16,000,000) = 9,600,000 \left(1 - \frac{1}{f_{\mathrm{ult}}}\right)
$$

$$
1 - \frac{1}{f_{\mathrm{ult}}} = 0.15625
$$

$$
f_{\mathrm{ult}} = \frac{1}{1 - 0.15625} = 1.1852
$$

The chain ladder IBNR reserve is $0.1852(12,000,000) = \boxed{2,222,222}$. (E)

33. [Lesson 54] We start with the expected payment for ordinary deductible, $\mathbf{E}[X \wedge 500,000] - \mathbf{E}[X \wedge 1000]$. To this, we add an additional payment of $\min\{1000, \max(0, (X - 1000)/4)\}$. That has expected value

$$
\mathbf{E}[0.25(X \wedge 5000 - X \wedge 1000)]
$$

$$
\mathbf{E}[X \wedge 500,000] = \frac{100,000}{2} \left(1 - \left(\frac{100,000}{600,000}\right)^2\right) = 48,611
$$

$$
\mathbf{E}[X \wedge 5000] = \frac{100,000}{2} \left(1 - \left(\frac{100,000}{105,000}\right)^2\right) = 4649
$$

$$
\mathbf{E}[X \wedge 1000] = \frac{100,000}{2} \left(1 - \left(\frac{100,000}{101,000}\right)^2\right) = 985
$$

The requested expected payment per loss is

$$
(48,611 - 985) + 0.25(4649 - 985) = \boxed{48,542} \tag{D}
$$

34. [Lesson 28]

$$
\begin{array}{l}
\bar{a}_{40} = \int_0^\infty e^{-0.05t} \left(0.5e^{-t/100} + 0.5e^{-t/200}\right) dt \\
= \frac{1}{2} \int_0^\infty \left(e^{-0.06t} + e^{-0.055t} dt\right) \\
= \frac{1}{2} \left(\frac{1}{0.06} + \frac{1}{0.055}\right) = 17.42424 \\
\end{array}
$$

$$
\begin{array}{l}
P = 1000 \left(\frac{1}{\bar{a}_{40}} - \bar{o}\right) \\
= 1000 \left(\frac{1}{17.42424} - 0.05\right) = \boxed{7.3913} \tag{E}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1591 -->

PRACTICE EXAM 11, SOLUTION TO QUESTION 34
1569

![img-13.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1591-i0-img-13.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1592 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 1-2

# Answer Key for Practice Exam 12

|  1 | E  |
| --- | --- |
|  2 | D  |
|  3 | A  |
|  4 | B  |
|  5 | E  |
|  6 | C  |
|  7 | C  |
|  8 | B  |
|  9 | A  |
|  10 | B  |
|  11 | B  |
|  12 | C  |
|  13 | B  |
|  14 | D  |
|  15 | E  |
|  16 | B  |
|  17 | E  |
|  18 | E  |
|  19 | B  |
|  20 | E  |
|  21 | A  |
|  22 | A  |
|  23 | E  |
|  24 | C  |
|  25 | D  |
|  26 | C  |
|  27 | B  |
|  28 | E  |
|  29 | C  |
|  30 | C  |

# Practice Exam 12

1. [Lesson 8] Using the formula on the formula sheet.

$$
{ } _ { 2 0 } p _ { 6 5 } = \exp \left( - 0 . 0 0 2 ( 2 0 ) - \frac { 0 . 0 0 1 } { \ln 1 . 0 4 } ( 1 . 0 4 ^ { 6 5 } ) ( 1 . 0 4 ^ { 2 0 } - 1 ) \right) = e ^ { - 0 . 4 2 8 6 9 } = \boxed { 0 . 6 5 1 3 6 } \quad ( E )
$$

2. [Lesson 7]

$$
\begin{array}{l} p _ {6 0} = \exp \left(- \int_ {6 0} ^ {6 1} \frac {\mathrm {d} u}{(1 0 0 - u) ^ {2}}\right) \\ = \exp \left(- \left. \left(\frac {1}{1 0 0 - u}\right) \right| _ {6 0} ^ {6 1}\right) \\ = \exp \left(- \frac {1}{3 9} + \frac {1}{4 0}\right) \\ = 0. 9 9 9 3 5 9 1 8 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1593 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 3-5

$$
1000q_{60} = 1000(1 - 0.99935918) = \boxed{0.640820} \quad \text{(D)}
$$

3. [Lesson 7] We use $\mu_{60} = f_0(60) / S_0(60)$.

$$
f_0(60) = \frac{\mathrm{d}F_0(60)}{\mathrm{d}t} = 0.005 + \frac{0.5}{80} e^{-60/80} = 0.00795229
$$

$$
S_0(60) = 1 - 0.005(60) - 0.5 + 0.5 e^{-60/80} = 0.436183
$$

$$
\mu_{60} = \frac{0.00795229}{0.436183} = \boxed{0.018232} \quad \text{(A)}
$$

4. [Lesson 27] Let's derive $A_{75}$ and $\tilde{a}_{75}$ using formula (26.1). We'll need $d$.

$$
d = 1 - e^{-\delta} = 1 - e^{-0.05} = 0.048771
$$

$$
P_{75} = \frac{1}{\tilde{a}_{75}} - d
$$

$$
\tilde{a}_{75} = \frac{1}{P_{75} + d} = \frac{1}{0.05850 + 0.048771} = 9.322221
$$

$$
A_{75} = 1 - d\tilde{a}_{75} = 1 - 0.048771(9.322221) = 0.545350
$$

Now we derive $\tilde{a}_{75}^{(12)}$ using Woolhouse's formula.

$$
\begin{array}{l}
\tilde{a}_{75}^{(12)} = \tilde{a}_{75} - \frac{m - 1}{2m} - \frac{m^2 - 1}{12m^2} (\delta + \mu_{75}) \\
= 9.322221 - \frac{11}{24} - \frac{143}{1728} (0.05 + 0.03) = 8.857267
\end{array}
$$

The annual net premium for monthly payments is $545.350 / 8.857267 = 61.57$. The monthly net premium is $61.57 / 12 = \boxed{5.131}$. (B)

5. [Lesson 37] There are no future premiums, so we don't have to calculate them. Given survival to 3, there are three possibilities: dying within a year, living one year and dying the next, or living beyond 2 years. The present value of the annuity benefits respectively is $0$, $\frac{1}{1.1} = 0.90909$, and $\frac{1}{1.1} + \left(\frac{1}{1.1}\right)^2 = 1.73554$. The probabilities of the three possibilities are

$$
q_{x+3} = \frac{4q_x - 3q_x}{3p_x} = \frac{0.05}{0.90} = \frac{1}{18}
$$

$$
1|q_{x+3} = \frac{5q_x - 4q_x}{3p_x} = \frac{0.05}{0.90} = \frac{1}{18}
$$

$$
2p_{x+3} = 1 - q_{x+3} - 1|q_{x+3} = \frac{8}{9}
$$

So the first two moments of $3L$ are

$$
\mathbf{E}[3L \mid K_x \geq 3] = \frac{0.90909 + 16(1.73554)}{18} = 1.59320
$$

$$
\mathbf{E}[3L^2 \mid K_x \geq 3] = \frac{0.90909^2 + 16(1.73554^2)}{18} = 2.72333
$$

$$
\operatorname{Var}(3L \mid K_x \geq 3) = 2.72333 - 1.59320^2 = \boxed{0.1850} \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1594 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 6-9

6. [Sections 9.1 and 23.1] The EPV of a continuously increasing continuous annuity is

$$
(\bar {I} \bar {a}) _ {x} = \int_ {0} ^ {\infty} t v _ {t} ^ {I} p _ {x} d t
$$

and since  $v^t = 1$ , this is  $\int_0^\infty t_t p_x \, \mathrm{d}t$ . However,

$$
\mathbf {E} [ T _ {x} ^ {2} ] = 2 \int_ {0} ^ {\infty} t _ {t} p _ {x} d t
$$

and in our case,

$$
\mathbf {E} \left[ T _ {x} ^ {2} \right] = \operatorname {V a r} \left(T _ {x}\right) + \mathbf {E} \left[ T _ {x} \right] ^ {2} = 8 2 2 + 5 2 ^ {2} = 3 5 2 6
$$

It follows that  $(\bar{I}\bar{a})_x = 3526 / 2 = \boxed{1763}$ . (C)

7. [Lesson 5] (II) is false. Joint life annuities only pay when both are alive. (C)

8. [Lesson 28] The insurance (present value of cost of repair to road) is the integral of  $v^t$  times the uniform density of failure, which is  $1/6$  from 4 to 10:

$$
\bar {A} _ {0} = \frac {1}{6} \int_ {4} ^ {1 0} e ^ {- 0. 0 5 t} d t = \frac {e ^ {- 0 . 2} - e ^ {- 0 . 5}}{6 (0 . 0 5)} = 0. 7 0 7 3 3 3 6
$$

Then the toll is the net premium. Since the cost of repair is 100 million times the above and the number of vehicles is 10 million, we need to multiply the premium by 10.

$$
\bar {P} (\bar {A} _ {0}) = \frac {\delta \bar {A} _ {x}}{1 - \bar {A} _ {x}} = \frac {0 . 0 5 (0 . 7 0 7 3 3 3 6)}{1 - 0 . 7 0 7 3 3 3 6} = 0. 1 2 0 8 4 3
$$

The answer is 1.21. (B)

9. [Lesson 21]  $\bar{a}_{\overline{K_x + 1}} = a_{\overline{K_x}} + 1$ , so they both have the same variance.

$$
\begin{array}{l} \operatorname {V a r} \left(\bar {a} _ {\overline {{K _ {x} + 1}}}\right) = \frac {{} ^ {2} A _ {x} - A _ {x} ^ {2}}{d ^ {2}} \\ A _ {x} = \frac {0 . 0 1}{1 . 0 4} \sum_ {k = 0} ^ {9} \left(\frac {0 . 9 9}{1 . 0 4}\right) ^ {k} + \frac {0 . 0 2}{1 . 0 4} \left(\frac {0 . 9 9}{1 . 0 4}\right) ^ {1 0} \sum_ {k = 0} ^ {\infty} \left(\frac {0 . 9 8}{1 . 0 4}\right) ^ {k} \\ = \frac {0 . 0 1}{1 . 0 4} \left(\frac {1 - (0 . 9 9 / 1 . 0 4) ^ {1 0}}{1 - 0 . 9 9 / 1 . 0 4}\right) + \frac {0 . 0 2}{1 . 0 4} \left(\frac {0 . 9 9}{1 . 0 4}\right) ^ {1 0} \left(\frac {1}{1 - (0 . 9 8 / 1 . 0 4)}\right) \\ = 0. 0 7 7 8 0 6 + 0. 2 0 3 6 5 6 = 0. 2 8 1 4 6 2 \\ \end{array}
$$

$$
\begin{array}{l} { } ^ { 2 } A _ { x } = \frac { 0 . 0 1 } { 1 . 0 4 ^ { 2 } } \sum _ { k = 0 } ^ { 9 } \left( \frac { 0 . 9 9 } { 1 . 0 4 ^ { 2 } } \right) ^ { k } + \frac { 0 . 0 2 } { 1 . 0 4 ^ { 2 } } \left( \frac { 0 . 9 9 } { 1 . 0 4 ^ { 2 } } \right) ^ { 1 0 } \sum _ { k = 0 } ^ { \infty } \left( \frac { 0 . 9 8 } { 1 . 0 4 ^ { 2 } } \right) ^ { k } \\ = \frac {0 . 0 1}{1 . 0 4 ^ {2}} \left(\frac {1 - (0 . 9 9 / 1 . 0 4 ^ {2}) ^ {1 0}}{1 - 0 . 9 9 / 1 . 0 4 ^ {2}}\right) + \frac {0 . 0 2}{1 . 0 4 ^ {2}} \left(\frac {0 . 9 9}{1 . 0 4 ^ {2}}\right) ^ {1 0} \left(\frac {1}{1 - (0 . 9 8 / 1 . 0 4 ^ {2})}\right) \\ = 0. 0 6 4 1 1 0 + 0. 0 8 1 2 5 0 = 0. 1 4 5 3 6 0 \\ \end{array}
$$

$$
\frac {0 . 1 4 5 3 6 0 - 0 . 2 8 1 4 6 2 ^ {2}}{(0 . 0 4 / 1 . 0 4) ^ {2}} = \boxed {4 4. 7 1 0 0} \quad (\mathrm {A})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1595 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 10-12

10. [Lesson 6] There are three unknowns: $u = {}_{10}p_{40}$, $v = {}_{10}p_{50}$, and $w = {}_{10}p_{60}$, and the question asks for $v$. The three equations are

i) $(uvw)^2 = 0.85$
ii) $uv = 0.95$
iii) $(1 - v)(1 - w) = 0.0005$

From (i), $uvw = \sqrt{0.85} = 0.921954$. Dividing by (ii), we get $w = \frac{uvw}{uv} = \frac{0.921954}{0.95} = 0.970478$. Then from (iii),

$$
\begin{array}{l}
(1 - v) (1 - 0.970478) = 0.0005 \\
1 - v = \frac{0.0005}{0.029522} = 0.016937 \\
v = 1 - 0.016937 = \boxed{0.983063} \tag{B}
\end{array}
$$

11. [Lesson 17] We must start with $A_{67;\overline{181}}^{1}$ and work back recursively.

$$
\begin{array}{l}
A_{67;\overline{181}}^{1} = \frac{A_{65;\overline{201}}^{1} - v q_{65} - v^{2} p_{65} q_{66}}{2 E_{65}} \\
= \frac{0.43371 - 0.24381 - \frac{0.005915}{1.05} - \frac{(1 - 0.005915)(0.006619)}{1.05^{2}}}{(93,398.1/94,579.7)/1.05^{2}} \\
= 0.19906
\end{array}
$$

Doubling $\mu$ squares $p_{66}$, so the revised values are

$$
\begin{array}{l}
p_{66} = (1 - 0.006619)^{2} = 0.986806 \\
q_{66} = 1 - 0.986806 = 0.013194
\end{array}
$$

Now we do two recursions.

$$
\begin{array}{l}
A_{66;\overline{191}}^{1} = v \left(p_{66} A_{67;\overline{181}}^{1} + q_{66}\right) \\
= \frac{0.986806(0.19906) + 0.013194}{1.05} = 0.19965 \\
\end{array}
$$

$$
\begin{array}{l}
A_{65;\overline{201}}^{1} = v \left(p_{65} A_{66;\overline{191}}^{1} + q_{65}\right) \\
= \frac{0.994085(0.19965) + 0.005915}{1.05} = 0.19465 \\
\end{array}
$$

$$
1000 A_{65;\overline{201}}^{1} = 1000(0.19465) = \boxed{194.65} \tag{B}
$$

12. [Section 33.1] The mean loss for one policy is $1000(0.95)(0.08) + 2000(0.95^{2})(0.92) - 930(1 + (0.95)(0.92)) = -6.22$, and for $n$ policies it is $-6.22n$. The loss is

$$
1000(0.95) - 930 = 20
$$

if death occurs in the first year,

$$
2000(0.95^{2}) - 930(1 + 0.95) = -8.5
$$

otherwise. Thus the variance of the loss for $n$ policies is $(20 + 8.5)^{2}(0.92)(0.08)n = 59.7816n$. The $99^{\text{th}}$ percentile of the standard normal distribution is 2.326, so we want

$$
\begin{array}{l}
-6.22 + 2.326 \sqrt{59.7816/n} = 0 \\
n = \frac{59.7816}{(6.22/2.326)^{2}} = \boxed{8.36} \tag{C}
\end{array}
$$

Note that we don't round 8.36 to 8, since the question asked for the lowest integral value.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1596 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 13-16

13. [Lesson 19] We decompose $\bar{a}_{45:\overline{333}}$.

$$
\bar{a}_{45:\overline{333}} = \bar{a}_{45:\overline{101}} + {}_{10}E_{45}(1 + v p_{55} \bar{a}_{56:\overline{91}})
$$

Now we calculate the components.

$$
\bar{a}_{45:\overline{101}} = 8.0751
$$

$$
\begin{aligned}
\bar{a}_{56:\overline{91}} &amp;= \frac{(\bar{a}_{55:\overline{101}} - 1)(1 + i)}{p_{55}} \\
&amp;= \frac{(8.0192 - 1)(1.05)}{1 - 0.001993} = 7.3849q_{55} \quad = 2(0.001993) = 0.003986
\end{aligned}
$$

$$
v p_{55} = \frac{1 - 0.003986}{1.05} = 0.948585
$$

$$
\bar{a}_{45:\overline{333}} = 8.0751 + (0.60655)(1 + 0.948585(7.3849)) = \boxed{12.9306} \quad (\mathbf{B})
$$

14. [Lesson 34] The expected present value of the benefits at time 19 is the sum of the EPV of the death benefit and the survivorship benefit:

$$
\bar{A}_{x+19:\overline{11}} = 1000 \int_{0}^{1} e^{-0.07t} 0.02 \, dt + 1000 e^{-0.07} = 1000 \left( \frac{2(1 - e^{-0.07})}{7} + e^{-0.07} \right) = 951.71
$$

The expected present value of the premiums at time 19 is, using $\bar{a}_{x:\overline{91}} = (1 - \bar{A}_{x:\overline{91}}) / \delta$,

$$
P \bar{a}_{x+19:\overline{11}} = 30 \left( \frac{1 - 0.95171}{0.05} \right) = 28.97
$$

So the net premium reserve is $951.71 - 28.97 = \boxed{922.74}$. (D)

15. [Lesson 38] We do two reserve recursions. Let $P$ be the premium. In the first year

$$
P(1 + i) - q_{70}(1 + {}_{1}V) = p_{70} {}_{1}V
$$

$$
P(1 + i) - q_{70} = {}_{1}V
$$

$$
P(1.04) - 0.1 = {}_{1}V
$$

In the second year:

$$
\begin{aligned}
({}_{1}V + P)(1 + i) - q_{71}(2) - p_{71} &amp;= 0 \\
({}_{1}V + P)(1.04) - 1.2 &amp;= 0
\end{aligned}
$$

We rearrange and subtract the first recursion from the second recursion to eliminate $P$.

$$
\begin{aligned}
- {}_{1}V + 1.04P &amp;= 0.1 \\
1.04 {}_{1}V + 1.04P &amp;= 1.2 \\
2.04 {}_{1}V &amp;= 1.1 \\
{}_{1}V &amp;= \frac{1.1}{2.04} = \boxed{0.539216} \quad \text{(E)}
\end{aligned}
$$

16. [Lesson 29] Insurance and annuity functions are

$$
\bar{A}_x = \frac{2}{7}
$$

$$
\bar{a}_x = \sum_{k=0}^{\infty} e^{-0.07k} = \frac{1}{1 - e^{-0.07}} = 14.79155
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1597 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 17-18
1575

$$
\ddot{a}_{x:201} = \sum_{k=0}^{19} e^{-0.07k} = \frac{1 - e^{-1.4}}{1 - e^{-0.07}} = 11.14400
$$

The gross premium $G$ is

$$
G \ddot{a}_{x:201} = 1001 \tilde{A}_x + 0.85G + 8 + 0.05G \ddot{a}_{x:201} + 2 \ddot{a}_x
$$

$$
G(0.95(11.14400) - 0.85) = 1001 \left(\frac{2}{7}\right) + 8 + 2(14.79155)
$$

$$
G(9.7368) = 323.5831
$$

$$
G = \frac{323.5831}{9.7368} = \boxed{33.233} \quad \text{(B)}
$$

17. [Lesson 29] Express everything in terms of $\ddot{a}_x$ where $x$ is the issue age of the policy. From the net premium, $1000A_x = 21.96\ddot{a}_x$.

$$
\begin{array}{l}
29.01(0.9\ddot{a}_x - 0.3) = 1000A_x + 3\ddot{a}_x + 7 \\
= 21.96\ddot{a}_x + 3\ddot{a}_x + 7 \\
1.149\ddot{a}_x = 15.703 \\
\ddot{a}_x = 13.66667 \\
\end{array}
$$

However, $P = 1/\ddot{a}_x - d$, so

$$
\begin{array}{l}
0.02196 = \frac{1}{13.66667} - d \\
d = \frac{1}{13.66667} - 0.02196 = 0.05121 \\
i = \frac{d}{1 - d} = \boxed{0.0540} \quad \text{(E)}
\end{array}
$$

18. [Sections 53.3 and 64.4.2] Using the formulas and notation in Subsection 64.4.2,

$$
\begin{array}{l}
K = 10 \ln 2000 - (2 \ln 2500 + 5 \ln 3000 + 2 \ln 7000 + \ln 12,000) = -6.7709 \\
\tilde{\alpha} = -\frac{9}{-6.7709} = 1.3292 \\
\end{array}
$$

The $90^{\text{th}}$ percentile is $x$ such that

$$
\begin{array}{l}
\left(\frac{2000}{2000 + x}\right)^{1.3292} = 0.1 \\
\frac{2000}{2000 + x} = 0.1^{1/1.3292} = 0.17688 \\
x = \frac{2000}{0.17688} - 2000 = 9307.1 \\
\end{array}
$$

so $\operatorname{VaR}_{0.90}(X) = 9307.1$. Then

$$
\operatorname{TVaR}_{0.90}(X) = 9307.1 + \frac{9307.1 + 2000}{1.3292 - 1} = \boxed{43,654} \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1598 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 19-21

19. [Lesson 62]

$$
\mathbf {E} [ S ] = 0. 0 1 (3) \left(1 0 0, 0 0 0 p + 2 0 0, 0 0 0 (1 - p)\right) = 6 0 0 0 - 3 0 0 0 p
$$

$$
\Pr (S = 0) = 0. 9 9 ^ {3} = 0. 9 7 0 2 9 9
$$

$$
\mathbf {E} [ S \wedge 1 0 0, 0 0 0 ] = (1 - 0. 9 7 0 2 9 9) (1 0 0, 0 0 0) = 2 9 7 0. 1
$$

$$
1 2 2 9. 9 = 6 0 0 0 - 3 0 0 0 p - 2 9 7 0. 1
$$

$$
3 0 0 0 p = 1 8 0 0
$$

$$
p = \boxed {0. 6} \quad (\mathbf {B})
$$

20. [Lesson 42] By put-call parity, the replicating portfolio for buying a put and selling a call is

$$
P (S, 5 0, 0. 2 5) - C (S, 5 0, 0. 2 5) = 5 0 e ^ {- 0. 2 5 r} - S
$$

or lending  $50e^{-0.25r}$  and selling 1 share of stock. On the other hand, we are given that the replicating portfolio for buying a put and selling a call is lending  $34.05 - (-15.08) = 49.13$  and selling 1 share of stock. The replicating portfolio is unique, so the loan and stock components of the two replicating portfolios we've just described must be equal. Equating the loan components of the two replicating portfolios,

$$
5 0 e ^ {- 0. 2 5 r} = 4 9. 1 3
$$

$$
r = - 4 \ln \left(\frac {4 9 . 1 3}{5 0}\right) = \boxed {0. 0 7 0 2 1} \quad (\mathbf {E})
$$

21. [Subsection 47.2.4] The premium levels are  $P$ ,  $1.1P$ , and  $1.1(1.06) = 1.166P$ . Here is the diagram:

![img-14.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1598-i0-img-14.jpeg)

For CY2, the lower triangle has area  $(1/2)(1/2)(2/3) = 1/6$ . The remainder of the CY2 square after removing the lower triangle has area  $5/6$ . The average premium in CY2 was

$$
\frac {5}{6} (P) + \frac {1}{6} (1. 1 P) = 1. 0 1 6 6 6 7 P
$$

For CY3, the upper triangle has area  $(1/2)(1/4)(1/3) = 1/24$  and the lower triangle has area  $(1/2)(1/4)(1/3) = 1/24$ . The remainder of the CY3 square has area  $1 - 1/24 - 1/24 = 22/24$ . The average premium in CY3 was

$$
\frac {1}{2 4} (P) + \frac {1}{2 4} (1. 1 6 6 P) + \frac {2 2}{2 4} (1. 1 P) = 1. 0 9 8 5 8 3 P
$$

Earned premium at current rates for CY2 through CY3 is

$$
1 0, 0 0 0 \left(\frac {1 . 1 6 6}{1 . 0 1 6 6 6 7}\right) + 1 0, 0 0 0 \left(\frac {1 . 1 6 6}{1 . 0 9 8 5 8 3}\right) = \boxed {2 2, 0 8 2. 5 2} \tag {A}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1599 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 22-24

22. [Section 46.2.3] We need cumulative payments to calculate link factors. But we only need link factors for 1:2 and 2:3, so we only need AY2020 and AY2021 ratios. Cumulative payments are

|  Accident Year | Development Year  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3  |
|  2020 | 5500 | 6150 | 6600 | 7000  |
|  2021 | 6000 | 6700 | 7200 |   |

Ratios are

|  Accident Year | Development Year  |   |
| --- | --- | --- |
|   |  1:2 | 2:3  |
|  2020 | 1.073171 | 1.060606  |
|  2021 | 1.074627 |   |

So  $f_{1:2} = (1.073171 + 1.074627) / 2 = 1.073899$  and  $f_{2,3} = 1.060606$ , making  $f_{1,3} = (1.073899)(1.060606) = 1.138984$  and  $1 - 1 / f_{1,3} = 0.122024$ . The reserve for AY2022 is 12,500(0.64)(0.122024) = 976.19. (A)

23. [Lesson 64] If we log the 5 claim sizes, the resulting distribution is normal. The maximum likelihood estimators for  $\mu$  and  $\sigma^2$  for a normal are the sample mean and variance (with division by  $n$ ), so

$$
\hat {\mu} = \frac {\ln 2 + \ln 5 + \ln 6 + \ln 9 + \ln 25}{5} = \frac {0.6931 + 1.6094 + 1.7918 + 2.1972 + 3.2189}{5} = 1.9021
$$

$$
\hat {\sigma} ^ {2} = \frac {0.6931 ^ {2} + 1.6094 ^ {2} + 1.7918 ^ {2} + 2.1972 ^ {2} + 3.2189 ^ {2}}{5} - 1.9021 ^ {2} = 0.6761
$$

The mean of the lognormal is

$$
e ^ {\mu + \sigma^ {2} / 2} = e ^ {1.9021 + 0.6761 / 2} = \boxed {9.395} \quad (\mathbf {E})
$$

24. [Lesson 50] From the tabular values with  $d = 20$ .

$$
\mathbf {E} [ X ] = \mathbf {E} [ X \wedge 20 ] + \Pr (X > 20) e (20) = 19 + 0.9 (200) = 199
$$

We also have

$$
\mathbf {E} [ X ] = \mathbf {E} [ X \wedge 50 ] + \Pr (X > 50) e (50)
$$

$$
199 = \mathbf {E} [ X \wedge 50 ] + 195 \Pr (X > 50) \tag {*}
$$

Let's get a lower bound for  $\operatorname*{Pr}(X > 50)$  by using the values of  $\mathbf{E}[X\wedge 50]$ .

$$
\mathbf {E} [ X \wedge 20 ] = 20 \Pr (X > 20) + \int_ {0} ^ {20} x f (x) d x
$$

$$
19 = 20 (0.9) + \int_ {0} ^ {20} x f (x) d x
$$

$$
\int_ {0} ^ {20} x f (x) d x = 1
$$

$$
\begin{array}{l} \mathbf {E} [ X \wedge 50 ] = 50 \Pr (X > 50) + \int_ {0} ^ {50} x f (x) d x \\ = 50 \Pr (X > 50) + \int_ {0} ^ {20} x f (x) d x + \int_ {20} ^ {50} x f (x) d x \\ \geq 50 \Pr (X > 50) + 1 + 20 \Pr (20 < X \leq 50) \\ = 50 \Pr (X > 50) + 1 + 20 (1 - 0.1 - \Pr (X > 50)) \\ = 30 \Pr (X > 50) + 19 \tag {**}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1600 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 25-26

Plugging this into  $(^{*})$ , we get

$$
\begin{array}{l} 1 9 9 \leq 3 0 \Pr (X > 5 0) + 1 9 + 1 9 5 \Pr (X > 5 0) \\ = 2 2 5 \Pr (X > 5 0) + 1 9 \\ 2 2 5 \Pr (X > 5 0) \geq 1 8 0 \\ \Pr (X > 5 0) \geq 0. 8 \\ \end{array}
$$

Then plugging into  $(^{**})$

$$
\mathbf {E} [ X \wedge 5 0 ] \geq 5 0 (0. 8) + 1 9 = \boxed {4 3} \quad (\mathbf {C})
$$

To prove that this lower bound is attained, here is a discrete random variable satisfying the question's assumptions with  $\mathbf{E}[X\wedge 50] = 43$ :

|  x | Pr(X = x)  |
| --- | --- |
|  10 | 0.1  |
|  20 | 0.1  |
|  245 | 0.8  |

25. [Lesson 48] You may work this out with either the loss cost or loss ratio method.

First let's calculate the trend factor. Since the policies are for one year and sold over one year, the average sale is on July 1, 2021 and the average accident on Jan. 1, 2022. The average sale in the re filing period is Oct. 1, 2023 and the average accident is April 1, 2024. Thus there are 2.25 years of trend.

Using the loss cost method, trended losses are  $1.05^{2.25}(1,200,000 + 1,600,000) = 3,124,864$ . Loss cost per exposure is  $3,124,864.4 / 4000 = 781.22$ . Fixed costs per exposure are  $80,000 / 4000 = 204$ . Total is 801.22. Dividing by permissible loss ratio, we get  $801.22 / 0.66 = 1213.97$ . Current premium is  $(2,000,000 + 2,500,000) / 4000 = 1125$ . Indicated rate change is  $1213.97 / 1125 - 1 = \boxed{0.0791}$ . (D)

Using the loss ratio method, loss ratio is  $3,134,884 / 4,500,000 = 0.69442$ . Fixed expense ratio is  $80,000 / 4,500,000 = 0.017778$ . Total is  $0.69442 + 0.01778 = 0.71220$ . Dividing by the permissible loss ratio and subtracting 1, we get  $0.71220 / 0.66 - 1 = \boxed{0.0791}$ .

26. [Lesson 43] Perhaps this question is more advanced than the syllabus, which doesn't discuss early exercise of options. However, the only thing special about it is that you have to evaluate, at time 6 months, whether the exercise value is greater than the computed option value, and if so, to set the option value equal to the exercise value.

The prices of the stock are  $60(1.1) = 66$  and  $60(0.9) = 54$  at the end of 3 months,  $66(1.1) = 72.6$ ,  $66(0.9) = 59.4$ , and  $54(0.9) = 48.6$  at the end of 6 months, and  $72.6(1.1) = 79.86$ ,  $72.6(0.9) = 65.34$ ,  $59.4(0.9) = 53.46$ , and  $48.6(0.9) = 43.74$  at the end of 9 months. At the end of 9 months, the payoffs are 11.54 and 21.26 at the bottom two nodes, otherwise 0.

The risk-neutral probability of an increase in price is

$$
q = \frac {e ^ {0 . 0 6 (0 . 2 5)} - 0 . 9}{1 . 1 - 0 . 9} = 0. 5 7 5 5 6 5.
$$

The tentative price of the option at the end of 6 months, ignoring the possibility of early exercise, is 0 at the highest node,

$$
e ^ {- 0. 0 1 5} (1 - 0. 5 7 5 5 6 5) (1 1. 5 4) = 4. 8 2 5 1
$$

at the middle node and

$$
e ^ {- 0. 0 1 5} \left(0. 5 7 5 5 6 5 (1 1. 5 4) + (1 - 0. 5 7 5 5 6 5) (2 1. 2 6)\right) = 1 5. 4 3 2 3
$$

at the lowest node. However, for both the middle and the lowest node, the exercise value is higher:  $65 - 59.4 = 5.6$  at the middle node and  $65 - 48.6 = 16.4$  at the lowest node.

Since the option cannot be exercised earlier, we can calculate the option price by discounting the 6-month values.

$$
P = e ^ {- 0. 0 3} \left(2 (0. 5 7 5 5 6 5) (1 - 0. 5 7 5 5 6 5) (5. 6) + (1 - 0. 5 7 5 5 6 5) ^ {2} (1 6. 4)\right) = \boxed {5. 5 2} \quad (\mathbf {C})
$$

Figure A.2 is a diagram of the binomial tree.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1601 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 27-28

![img-15.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1601-i0-img-15.jpeg)
Figure A.2: Binomial tree for question 26

27. [Lesson 52] The average loss in 2020 is on July 1, 2020. The average policy in 2023 is issued on July 1, 2023 and the average loss on 1-year policies occurs 6 months later on Jan. 1, 2024. Thus trend is for 3.5 years. Similarly, trend for 2021 losses is for 2.5 years. Thus we multiply the 2020 losses by  $1.07^{3.5}$  and the 2021 losses by  $1.07^{2.5}$ . In the following table, we carry out the multiplication and then calculate the reinsured loss; for loss  $X$ , the reinsured loss is  $\max(0, \min(X - 1,000,000, 1,000,000))$ .

|  Untrended Loss | Trended Loss | Reinsured Trended Loss  |
| --- | --- | --- |
|  825,000 | 1,045,435 | 45,435  |
|  1,425,000 | 1,805,752 | 805,752  |
|  2,304,000 | 2,728,613 | 1,000,000  |
|  1,605,000 | 1,900,791 | 900,791  |

Now we add up the two 2020 losses and the two 2021 losses and develop them.

$$
(4 5, 4 3 5 + 8 0 5, 7 5 2) (1. 1 5) = 9 7 8, 8 6 5
$$

$$
(1, 0 0 0, 0 0 0 + 9 0 0, 7 9 1) (1. 3 0) = 2, 4 7 1, 0 2 9
$$

Finally we sum up the trended and developed reinsurance losses and divide by the sum of the subject premiums.

$$
\frac {9 7 8 , 8 6 5 + 2 , 4 7 1 , 0 2 9}{7 , 2 0 0 , 0 0 0 + 8 , 0 0 0 , 0 0 0} = \frac {3 , 4 4 9 , 8 9 4}{1 5 , 2 0 0 , 0 0 0} = \boxed {0. 2 2 6 9 7} \quad (\mathbf {B})
$$

28. [Section 46.2] The loss reserve under Bornhuetter-Ferguson is  $1 - 1 / f_{\mathrm{ult}}$  times the anticipated losses based on the loss ratio, which are  $15(0.6) = 9$  million. So

$$
\left(1 - \frac {1}{f _ {\mathrm {u l t}}}\right) (9, 0 0 0, 0 0 0) = 1, 2 0 0, 0 0 0
$$

$$
1 - \frac {1}{f _ {\mathrm {u l t}}} = \frac {2}{1 5}
$$

$$
f _ {\mathrm {u l t}} = \frac {1 5}{1 3}
$$

The chain ladder reserve is  $10,000,000(15 / 13 - 1) = \boxed{1,538,462}$ . (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1602 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 29-32

29. [Lesson 58] Since a zero-truncated geometric is a non-truncated geometric shifted by 1, the mean is the mean of a non-truncated geometric plus the shift, or $1 + \beta$, while the variance is the same as a non-truncated geometric, $\beta(1 + \beta)$. That means $\beta = 1$.

$$
\mathbf{E}[N] = 2
$$

$$
\operatorname{Var}(N) = 1(1 + 1) = 2
$$

$$
\mathbf{E}[X] = 500\Gamma(3) = 1000
$$

$$
\operatorname{Var}(X) = 500^2\Gamma(5) - \mathbf{E}[X]^2 = 6,000,000 - 1,000,000 = 5,000,000
$$

$$
\mathbf{E}[S] = 2(1000) = 2000
$$

$$
\operatorname{Var}(S) = 2(5,000,000) + 2(1000^2) = 12,000,000
$$

$$
\mathrm{CV}^2 = \frac{12,000,000}{2000^2} = \boxed{3} \quad \text{(C)}
$$

30. [Lesson 44] The Black-Scholes-Merton formula for $d_2$ can be expressed purely in terms of $Se^{r/3}$, $K$, $\sigma$, and $t$. You do not need $r$.

$d_2$ in the Black-Scholes-Merton formula is

$$
d_2 = \frac{\ln(S/K) + (r - 0.5\sigma^2)t}{\sigma\sqrt{t}} = \frac{\ln(Se^{rt}/K) - 0.5\sigma^2t}{\sigma\sqrt{t}}
$$

In our case,

$$
d_2 = \Phi^{-1}(0.51994) = 0.05
$$

$$
0.05 = \frac{\ln(F/52) - 0.5(0.28^2)(1/3)}{0.28\sqrt{1/3}}
$$

$$
\ln(F/52) - 0.013067 = 0.05(0.28\sqrt{1/3}) = 0.008083
$$

$$
\ln(F/52) = 0.008083 + 0.013067 = 0.02115
$$

$$
\frac{F}{52} = e^{0.02115} = 1.02138
$$

$$
F = 52(1.02138) = \boxed{53.11} \quad \text{(C)}
$$

31. [Lesson 60] Since a Pareto truncated from below has a Pareto distribution, it may be easier here to modify frequency and severity to take the deductible into account. The modified Pareto has $\theta = 4000 + 1000 = 5000$.

$$
\Pr(X > 1000) = \left(\frac{4000}{5000}\right)^3 = 0.512
$$

$$
\mathbf{E}[N^P] = \operatorname{Var}(N^P) = 0.2(0.512) = 0.1024
$$

$$
\mathbf{E}[Y^P] = \frac{5000}{2} = 2500
$$

$$
\mathbf{E}[(Y^P)^2] = \frac{2 \cdot 5000^2}{2} = 25,000,000 \mathbf{E}[S] = 0.1024(2500) = 256 \operatorname{Var}(S) = 0.1024(25,000,000) = 2,560,000
$$

Then the approximate $90^{\text{th}}$ percentile is $256 + 1.282\sqrt{2,500,000} = \boxed{2307.2}$. (C)

32. [Lesson 54] Let $X$ be sales. Then

$$
\mathbf{E}[X] = \frac{\alpha\theta}{\alpha - 1} = \frac{1.5(100,000)}{0.5} = 300,000
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1603 -->

PRACTICE EXAM 12, SOLUTIONS TO QUESTIONS 33-34

and standard 15% royalties would be (0.15)(300,000) = 45,000. Under the author's proposal, royalties will be 20,000 plus x of the excess of sales over the amount that would generate 20,000, namely $\frac{20,000}{x}$. Thus we want a royalty percentage x such that

$$
45,000 = 20,000 + x \left( \mathbf{E}[X] - \mathbf{E} \left[ X \wedge \frac{20,000}{x} \right] \right)
$$

Since $\mathbf{E}[X] - \mathbf{E}[X \wedge d] = \frac{\theta^{\alpha}}{(\alpha - 1)d^{\alpha - 1}}$ for a single parameter Pareto,

$$
25,000 = x \left( \frac{100,000^{1.5}}{(0.5)(20,000/x)^{0.5}} \right)
$$

$$
12,500 = x^{1.5} \left( \frac{100,000^{1.5}}{20,000^{0.5}} \right)
$$

$$
x^{1.5} = \frac{(12,500)(20,000^{0.5})}{100,000^{1.5}} = 0.0559017
$$

$$
x = \boxed{0.146201} \quad (\mathbf{E})
$$

33. [Lesson 66] The mean of claim size X is $\alpha\theta = 500$ and the variance is

$$
\mathbf{E} \left[ \operatorname{Var}(X) \right] + \operatorname{Var} \left( \mathbf{E}[X] \right) = \mathbf{E}[\mu^2] + \operatorname{Var}(\mu) = (5)(6)(100^2) + 5(100^2) = 350,000
$$

Therefore, using $z_p$ to be the standard normal distribution's $(p + 1)/2$ quantile,

$$
2000 = \left( \frac{z_p}{0.05} \right)^2 \left( 1 + \frac{350,000}{500^2} \right)
$$

$$
= \left( \frac{z_p}{0.05} \right)^2 (2.4)
$$

$$
\left( \frac{z_p}{0.05} \right)^2 = \frac{2000}{2.4} = 833.33
$$

$$
\frac{z_p}{0.05} = \sqrt{833.33} = 28.87
$$

$$
z_p = (28.87)(0.05) = 1.44
$$

$$
\frac{p + 1}{2} = \Phi(1.44) = 0.9251
$$

$$
p = \boxed{0.8502} \quad (\mathbf{B})
$$

34. [Section 4.2] For rural drivers, solving for the probability p of pleasure use:

$$
200p + 300(1 - p) = 260
$$

$$
300 - 100p = 260
$$

$$
p = 0.4
$$

The second moment for rural drivers is

$$
(0.4)(200^2 + 30,000) + (0.6)(300^2 + 35,000) = 103,000
$$

so the variance for rural drivers is $103,000 - 260^2 = 35,400$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1604 -->

PRACTICE EXAM 12, SOLUTION TO QUESTION 34

For urban drivers, the probability $q$ of pleasure use can be backed out using second moments, but I think conditional variance sets up the quadratic a little more easily. Letting $I$ be the type of use and $X$ the random variable for urban claim sizes,

$$
\operatorname{Var}(X) = \operatorname{E}\left(\operatorname{Var}(X \mid I)\right) + \operatorname{Var}\left(\operatorname{E}[X \mid I]\right)
$$

$$
27,600 = (30,000q + 25,000(1 - q)) + q(1 - q)(400 - 300)^2
$$

Collecting terms and dividing through by 100,

$$
276 = 50q + 250 + 100q - 100q^2
$$

$$
100q^2 - 150q + 26 = 0
$$

$$
q = \frac{150 \pm \sqrt{150^2 - 10,400}}{200} = 0.2, 1.3
$$

and 1.3 is rejected as being more than 1. So the mean urban claim is $0.2(300) + 0.8(400) = 380$.

To calculate overall variance, we can either use second moments or conditional variance. Using second moments, the overall mean is $0.75(380) + 0.25(260) = 350$ and the overall second moment is

$$
0.75(380^2 + 27,600) + 0.25(260^2 + 35,400) = 129,000 + 25,750 = 154,750
$$

Then the variance is $154,750 - 350^2 = \boxed{32,250}$. (E)

![img-16.jpeg](_assets/Appendices A — Solutions to the Practice Exams/p1604-i0-img-16.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
