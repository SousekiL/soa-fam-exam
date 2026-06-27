<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 51 Loss Elimination Ratio -->



<!-- page 997 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 51

# Loss Elimination Ratio

Reading: Loss Models Fifth Edition 8.3

The loss elimination ratio is defined as the proportion of the expected loss which the insurer doesn't pay as a result of an ordinary deductible. In other words, for an ordinary deductible of $d$, it is

$$
\operatorname{LER}(d) = \frac{\operatorname{E}[X \wedge d]}{\operatorname{E}[X]} \tag{51.1}
$$

The Loss Models textbook defines loss elimination ratio only for ordinary deductibles.

EXAMPLE 51A You are given the following information for an auto collision coverage:

|  Ordinary deductible | Average payment per payment | Loss elimination ratio  |
| --- | --- | --- |
|  0 | 800 | 0  |
|  1000 | 720 | 0.8  |

A new version of the coverage with a 1000 franchise deductible is introduced.

Determine the average payment per loss for this coverage.

SOLUTION: We have two ways to calculate the average payment per loss with the ordinary deductible of 1000. One of them is that the average payment per loss without the deductible is given as 800, and the loss elimination ratio of the 1000 deductible is 0.8, so the average payment per loss with the 1000 ordinary deductible is $800(1 - 0.8) = 160$. The other way is that the average payment per payment is 720 and the probability of a payment is $1 - F(1000)$, so the average payment per loss is $720(1 - F(1000))$. Equating these two:

$$
160 = 720(1 - F(1000))
$$

$$
1 - F(1000) = \frac{2}{9}
$$

Then the average payment per loss for the franchise deductible is 160 plus the additional payment of 1000 whenever the loss is above the deductible, or

$$
160 + 1000(1 - F(1000)) = 160 + 1000(2/9) = 382\frac{2}{9}
$$

Alternatively, the average payment per payment under the franchise deductible is 1000 more than it would be with an ordinary deductible, or $720 + 1000 = 1720$. The average payment per loss is the average payment per payment times the probability that a claim will be above 1000, or $1 - F(1000) = \frac{2}{9}$, or $1720(2/9)$, which comes out $382\frac{2}{9}$, the same as above.

The next example combines inflation with LER.

EXAMPLE 51B An insurance coverage has an ordinary deductible of 500.

Losses follow a two-parameter Pareto distribution with $\alpha = 3, \theta = 1000$.

Calculate the reduction in the loss elimination ratio after $10\%$ inflation as compared to the original loss elimination ratio.



<!-- page 998 -->

51. LOSS ELIMINATION RATIO

SOLUTION: The loss elimination ratio is $\mathbf{E}[X \wedge 500] / \mathbf{E}[X]$. Checking the tables, we see that the formula for the limited expected value is

$$
\mathbf {E} [ X \wedge d ] = \mathbf {E} [ X ] \left(1 - \left(\frac {\theta}{\theta + d}\right) ^ {\alpha - 1}\right)
$$

so the loss elimination ratio in our case is $1 - \left(\theta / (\theta + 500)\right)^2$. For the original variable, this is

$$
1 - \left(\frac {1000}{1500}\right) ^ {2} = \frac {5}{9}
$$

For the inflated variable with $\theta = 1000(1.1) = 1100$, this is

$$
1 - \left(\frac {1100}{1600}\right) ^ {2} = \frac {135}{256}
$$

The reduction is $(5/9) - (135/256) = 0.02821$.

For exponentials and Paretos, the formula for $\mathbf{E}[X\wedge d]$ includes $\mathbf{E}[X]$ as a factor, which cancels out when calculating LER, so

$$
\operatorname {LER}(d) = 1 - e ^ {- d / \theta} \quad \text{for an exponential}
$$

$$
\operatorname {LER}(d) = 1 - \left(\frac {\theta}{d + \theta}\right) ^ {\alpha - 1} \text{ for a Pareto with } \alpha > 1
$$

You can also write a decent formula for LER of a single-parameter Pareto:

$$
\operatorname {LER}(d) = 1 - \frac {(\theta / d) ^ {\alpha - 1}}{\alpha} \quad \alpha > 1, d \geq \theta
$$

but for a lognormal, the formula isn't so good.

# Exercises

51.1. [4B-S92:25] (2 points) You are given the following information:

Deductible 250

Expected size of claim with no deductible 2500

Probability of a loss exceeding deductible 0.95

Mean excess loss of the deductible 2375

Determine the loss elimination ratio.

(A) Less than 0.035
(B) At least 0.035, but less than 0.070
(C) At least 0.070, but less than 0.105
(D) At least 0.105, but less than 0.140
(E) At least 0.140

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 999 -->

EXERCISES FOR LESSON 51
977

51.2. [4B-F92:18] (2 points) You are given the following information:
- Deductible $d$ 500
- Expected value limited to $d$, $\mathbf{E}[X \wedge d]$ 465
- Probability of a loss exceeding deductible, $1 - F(d)$ 0.86
- Mean excess loss of the deductible, $e(d)$ 5250

Determine the loss elimination ratio.

(A) Less than 0.035
(B) At least 0.035, but less than 0.055
(C) At least 0.055, but less than 0.075
(D) At least 0.075, but less than 0.095
(E) At least 0.095

51.3. [4B-F99:1] (2 points) You are given the following:
- Losses follow a distribution (prior to the application of any deductible) with mean 2,000.
- The loss elimination ratio (LER) at a deductible of 1,000 is 0.30.
- 60 percent of the losses (in number) are less than the deductible of 1,000.

Determine the average size of a loss that is less than the deductible of 1,000.

(A) Less than 350
(B) At least 350, but less than 550
(C) At least 550, but less than 750
(D) At least 750, but less than 950
(E) At least 950

51.4. You are given:
i) The average loss below the deductible is 500.
ii) $60\%$ of the number of losses is below the deductible.
iii) The loss elimination ratio at the deductible is $31\%$.
iv) Mean loss is 2000.

Determine the deductible.

51.5. [4B-S94:10] (2 points) You are given the following:
The amount of a single claim has a Pareto distribution with parameters $\alpha = 2$ and $\theta = 2000$.
Calculate the Loss Elimination Ratio (LER) for a $500 deductible.

(A) Less than 0.18
(B) At least 0.18, but less than 0.23
(C) At least 0.23, but less than 0.28
(D) At least 0.28, but less than 0.33
(E) At least 0.33

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1000 -->

51. LOSS ELIMINATION RATIO

51.6. [4B-S93:28] (3 points) You are given the following:

- The underlying loss distribution function for a certain line of business in 1991 is:

$$
F(x) = 1 - x^{-5} \quad x > 1.
$$

- From 1991 to 1992, 10% inflation impacts all claims uniformly.

Determine the 1992 Loss Elimination Ratio for a deductible of 1.2.

(A) Less than 0.850
(B) At least 0.850, but less than 0.870
(C) At least 0.870, but less than 0.890
(D) At least 0.890, but less than 0.910
(E) At least 0.910

Use the following information for questions 51.7 and 51.8:

You are given the following:

- Losses follow a Pareto distribution with parameters $\theta = k$ and $\alpha = 2$, where $k$ is a constant.
- There is a deductible of $2k$.

51.7. [4B-F96:13] (2 points) fWhat is the loss elimination ratio (LER)?

(A) 1/3

(B) 1/2

(C) 2/3

(D) 4/5

(E) 1

51.8. [4B-F96:14] (2 points) Over a period of time, inflation has uniformly affected all losses, causing them to double, but the deductible remains the same.

Calculate the new loss elimination ratio (LER).

(A) 1/6

(B) 1/3

(C) 2/5

(D) 1/2

(E) 2/3

51.9. Losses follow a single-parameter Pareto distribution with $\alpha = 3$, $\theta = 500$.

Determine the deductible $d$ needed to achieve a loss elimination ratio of 20%.

51.10. Losses follow a single-parameter Pareto distribution with $\alpha = 3$, $\theta = 500$.

Determine the deductible $d$ needed to achieve a loss elimination ratio of 80%.

51.11. [CAS3-F05:33] In year 2005, claim amounts have the following Pareto distribution:

$$
F(x) = 1 - \left(\frac{800}{x + 800}\right)^3
$$

The annual inflation rate is 8%. A franchise deductible of 300 will be implemented in 2006.

Calculate the loss elimination ratio of the franchise deductible.

(A) Less than 0.15
(B) At least 0.15, but less than 0.20
(C) At least 0.20, but less than 0.25
(D) At least 0.25, but less than 0.30
(E) At least 0.30

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1001 -->

EXERCISES FOR LESSON 51
979

51.12. [4B-F93:27] (3 points) You are given the following:

- Losses for 1991 are uniformly distributed on [0, 10,000].
- Inflation of 5% impacts all losses uniformly from 1991 to 1992 and from 1992 to 1993 (5% each year).

Determine the 1993 Loss Elimination Ratio for a deductible of $500.

(A) Less than 0.085
(B) At least 0.085, but less than 0.090
(C) At least 0.090, but less than 0.095
(D) At least 0.095, but less than 0.100
(E) At least 0.100

51.13. [FAM-S Sample Question #82] For a medical insurance company, you are given:

i) Losses for a new product are assumed to follow a lognormal distribution with parameters $\mu = 6$ and $\sigma = 1.5$.
ii) The new product has a per-loss deductible that results in a loss elimination ratio of 0.33.

In a review of the business after five years of experience, it is determined that:

i) Losses for this product actually followed an exponential distribution.
ii) The initial mean for the exponential distribution is the same as the initial mean under the lognormal assumption.
iii) Since it was introduced, the expected value of a loss for this product increased at an annual compound rate of 4%.
iv) The per-loss deductible required to target the same loss elimination ratio is $d$.

Calculate $d$.

(A) 605
(B) 659
(C) 722
(D) 775
(E) 852

Use the following information for questions 51.14 and 51.15:

You are given the following:

- Losses follow a distribution with density function

$$
f(x) = \frac{1}{1000} e^{-x/1000}, \quad 0 < x < \infty.
$$

- There is a deductible of 500.
- 10 losses are expected to exceed the deductible each year.

51.14. [4B-S97:19] (3 points) Determine the amount to which the deductible would have to be raised to double the loss elimination ratio (LER).

(A) Less than 550
(B) At least 550, but less than 850
(C) At least 850, but less than 1150
(D) At least 1150, but less than 1450
(E) At least 1450

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1002 -->

51. LOSS ELIMINATION RATIO

51.14–15. (Repeated for convenience) Use the following information for questions 51.14 and 51.15:

You are given the following:

- Losses follow a distribution with density function

$$
f(x) = \frac{1}{1000} e^{-x/1000},\ 0 < x < \infty.
$$

- There is a deductible of 500.
- 10 losses are expected to exceed the deductible each year.

51.15. [4B-S97:20] (2 points) Determine the expected number of losses that would exceed the deductible each year if all loss amounts doubled, but the deductible remained at 500.

(A) Less than 10
(B) At least 10, but less than 12
(C) At least 12, but less than 14
(D) At least 14, but less than 16
(E) At least 16

Use the following information for questions 51.16 and 51.17:

Losses follow a lognormal distribution with parameters $\mu = 6.9078$ and $\sigma = 1.5174$.

51.16. [4B-S99:20] (2 points) Determine the ratio of the loss elimination ratio (LER) at 10,000 to the loss elimination ratio (LER) at 1,000.

(A) Less than 2
(B) At least 2, but less than 4
(C) At least 4, but less than 6
(D) At least 6, but less than 8
(E) At least 8

51.17. [4B-S99:21] (2 points) Determine the percentage increase in the number of losses that exceed 1,000 that would result if all losses increased in value by $10\%$.

(A) Less than $2\%$
(B) At least $2\%$, but less than $4\%$
(C) At least $4\%$, but less than $6\%$
(D) At least $6\%$, but less than $8\%$
(E) At least $8\%$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1003 -->

EXERCISES FOR LESSON 51
981

Use the following information for questions 51.18 and 51.19:

You are given the following:
- Losses follow a lognormal distribution with parameters $\mu = 7$ and $\sigma = 2$.
- There is a deductible of 2,000.
- 10 losses are expected each year.
- The number of losses and the individual loss amounts are independent.

51.18. [4B-S96:9 and 1999 C3 Sample:17] (2 points) Determine the loss elimination ratio (LER) for the deductible.

(A) Less than 0.10
(B) At least 0.10, but less than 0.15
(C) At least 0.15, but less than 0.20
(D) At least 0.20, but less than 0.25
(E) At least 0.25

51.19. [4B-S96:10 and 1999 C3 Sample:18] (2 points) Determine the expected number of annual losses that exceed the deductible if all loss amounts are increased uniformly by $20\%$, but the deductible remained the same.

(A) Less than 4.0
(B) At least 4.0, but less than 5.0
(C) At least 5.0, but less than 6.0
(D) At least 6.0, but less than 7.0
(E) At least 7.0

51.20. [4B-S95:6] (3 points) You are given the following:
- For 1994, loss sizes follow a uniform distribution on [0, 2500].
- In 1994, the insurer pays $100\%$ of all losses.
- Inflation of $3.0\%$ impacts all losses uniformly from 1994 to 1995.
- In 1995, a deductible of 100 is applied to all losses.

Determine the Loss Elimination Ratio (L.E.R.) of the deductible of 100 on 1995 losses.

(A) Less than $7.3\%$
(B) At least $7.3\%$, but less than $7.5\%$
(C) At least $7.5\%$, but less than $7.7\%$
(D) At least $7.7\%$, but less than $7.9\%$
(E) At least $7.9\%$

51.21. Losses in 2008 follow a distribution with density function

$$
f(x) = \frac{1}{500,000} \left(1 - \frac{x}{1,000,000}\right) \quad 0 \leq x \leq 1,000,000.
$$

Reinsurance pays the excess of each loss over 100,000. $10\%$ inflation impacts all losses in 2009.

Let $\mathrm{LER}_{2008}$ be the reinsurance loss elimination ratio in 2008, and $\mathrm{LER}_{2009}$ the reinsurance loss elimination ratio in 2009.

Determine $\mathrm{LER}_{2008} - \mathrm{LER}_{2009}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1004 -->

51. LOSS ELIMINATION RATIO

51.22. [SOA3-F03:29, FAM-S Sample Question #17] The graph of the density function for losses is:

![img-0.jpeg](_assets/Lesson 51 - Loss Elimination Ratio/p1004-i0-img-0.jpeg)

Calculate the loss elimination ratio for an ordinary deductible of 20.

(A) 0.20

(B) 0.24

(C) 0.28

(D) 0.32

(E) 0.36

51.23. [SOA3-F03:34,FAM-S Sample Question #19] You are given:

i) Losses follow an exponential distribution with the same mean in all years.
ii) The loss elimination ratio this year is 70%.
iii) The ordinary deductible for the coming year is 4/3 of the current deductible.

Compute the loss elimination ratio for the coming year.

(A) 70%

(B) 75%

(C) 80%

(D) 85%

(E) 90%

51.24. [FAM-S Sample Question #81] Annual losses in Year 1 follow an exponential distribution with mean $\theta$. An inflation factor of 20% applies to all Year 2 losses.

The ordinary deductible for Year 1 is 0.25$\theta$. The deductible is doubled in Year 2.

Calculate the percentage increase in the loss elimination ratio from Year 1 to Year 2.

(A) 19%

(B) 28%

(C) 37%

(D) 54%

(E) 78%

51.25. [CAS3-S04:20] Losses have an exponential distribution with a mean of 1,000. There is a deductible of 500. The insurer wants to double the loss elimination ratio.

Determine the new deductible that achieves this.

(A) 219

(B) 693

(C) 1,046

(D) 1,193

(E) 1,546

51.26. [SOA3-F04:18, FAM-S Sample Question #36] Losses in 2003 follow a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 5$. Losses in 2004 are uniformly 20% higher than in 2003. An insurance covers each loss subject to an ordinary deductible of 10.

Calculate the Loss Elimination Ratio in 2004.

(A) 5/9

(B) 5/8

(C) 2/3

(D) 3/4

(E) 4/5

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1005 -->

EXERCISES FOR LESSON 51
983

Use the following information for questions 51.27 and 51.28:

Losses have the following distribution:

$$
F(x) = 1 - 0.4e^{-x/20} - 0.6e^{-x/2000}
$$

Insurance coverage is subject to an ordinary deductible of 100.

51.27. Calculate the average payment per payment.

51.28. Losses increase uniformly by 20% inflation.

Calculate the Loss Elimination Ratio after inflation.

51.29. For an insurance coverage, losses (before application of any deductible) follow a 2-parameter Pareto with parameters $\alpha = 3$ and $\theta = 5000$. The coverage is subject to a deductible of 500.

Calculate the deductible needed to double the loss elimination ratio.

51.30. [M-F05:28, FAM-S Sample Question #50] In 2005 a risk has a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 3000$. In 2006 losses inflate by 20%.

An insurance on the risk has a deductible of 600 in each year. $P_i$, the premium in year $i$, equals 1.2 times the expected claims.

The risk is reinsured with a deductible that stays the same in each year. $R_i$, the reinsurance premium in year $i$, equals 1.1 times the expected reinsured claims.

$$
\frac{R_{2005}}{P_{2005}} = 0.55
$$

Calculate $\frac{R_{2006}}{P_{2006}}$.

(A) 0.46
(B) 0.52
(C) 0.55
(D) 0.58
(E) 0.66

# Solutions

51.1. We'll use formula (50.8) to evaluate $\mathbf{E}[X \wedge 250]$.

$$
\operatorname{LER}(d) = \frac{\mathbf{E}[X \wedge d]}{\mathbf{E}[X]} = \frac{\mathbf{E}[X] - e(d)(1 - F(d))}{\mathbf{E}[X]} = 1 - \frac{(2375)(0.95)}{2500} = \boxed{0.0975} \quad \text{(C)}
$$

51.2. We'll use formula (50.8) to evaluate $\mathbf{E}[X]$.

$$
\mathbf{E}[X] = \mathbf{E}[X \wedge d] + e(d)(1 - F(d)) = 465 + 5250(0.86) = 4980
$$

$$
\operatorname{LER}(d) = \frac{465}{4980} = \boxed{0.0934} \quad \text{(D)}
$$

51.3. $\mathbf{E}[X \wedge 1000] = 0.3(2000) = 600$. Let $x$ be the answer. Then $600 = 0.6x + 0.4(1000)$, so $x = \boxed{333\frac{1}{3}}$. (A)

51.4. We are given that $0.31 = \mathrm{LER} = \frac{\mathbf{E}[X \wedge d]}{\mathbf{E}[X]}$ and $\mathbf{E}[X] = 2000$, so $\mathbf{E}[X \wedge d] = 620$. On the other hand, we can decompose $\mathbf{E}[X \wedge d]$ into

$$
\begin{array}{l}
\mathbf{E}[X \wedge d] = \mathbf{E}[X \wedge d \mid X < d] \Pr(X < d) + \mathbf{E}[X \wedge d \mid X \geq d] \Pr(X \geq d) \\
= (\text{Average loss} < d) \Pr(X < d) + d \Pr(X \geq d) \\
= 500(0.6) + d(0.4)
\end{array}
$$

from which it follows that $620 = 300 + 0.4d$, so $d = \boxed{800}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1006 -->

51. LOSS ELIMINATION RATIO

51.5. $\mathbf{E}[X] = 2000$. For $\mathbf{E}[X \wedge 500]$ you can use the formula:

$$
\mathbf{E}[X \wedge 500] = 2000 \left(1 - \frac{2000}{2500}\right) = 400
$$

$$
\mathrm{LER} = \frac{400}{2000} = \boxed{0.2} \quad \text{(B)}
$$

If you wanted to back it out of $e_X(500)$, the calculations would go:

$$
e(500) = \frac{2000 + 500}{1} = 2500
$$

$$
1 - F(500) = \left(\frac{2000}{2500}\right)^2 = 0.64
$$

$$
\mathbf{E}[X \wedge 500] = \mathbf{E}[X] - e(500)\left(1 - F(500)\right) = 2000 - 2500(0.64) = 400.
$$

51.6. Losses $X$ follow a single parameter Pareto with $\theta = 1$, $\alpha = 5$. Let $Z = 1.1X$. The new $\theta$ for $Z$ is 1.1. LER is the quotient of $\mathbf{E}[Z \wedge 1.2]$ over $\mathbf{E}[Z]$, and using the tables:

$$
\mathbf{E}[Z] = \frac{\alpha \theta}{\alpha - 1}
$$

$$
\mathbf{E}[Z \wedge d] = \frac{\alpha \theta}{\alpha - 1} - \frac{\theta^{\alpha}}{(\alpha - 1)d^{\alpha - 1}} \quad d \geq \theta
$$

$$
\begin{aligned}
\mathrm{LER}(d) &amp;= 1 - \frac{\frac{\theta^{\alpha}}{(\alpha - 1)d^{\alpha - 1}}}{\frac{\alpha \theta}{\alpha - 1}} \\
&amp;= 1 - \frac{\theta^{\alpha - 1}}{\alpha d^{\alpha - 1}}
\end{aligned}
$$

So with $\theta = 1.1$, $\alpha = 5$,

$$
\mathrm{LER}(1.2) = 1 - \frac{1.1^4}{5(1.2^4)} = \boxed{0.8588} \quad \text{(B)}
$$

Of course, you could also work out the integral for $\mathbf{E}[Z]$ and $\mathbf{E}[Z \wedge 1.2]$ using the survival function—and this was probably expected by the exam setters, since they gave 3 points for this problem. Then you would get, since the survival function is 1 below 1.1 ($\Pr(X < 1.1) = 0$)

$$
\begin{aligned}
\mathbf{E}[Z] &amp;= \int_0^{\infty} S(x) \, \mathrm{d}x = \int_0^{1.1} S(x) \, \mathrm{d}x + \int_{1.1}^{\infty} S(x) \, \mathrm{d}x \\
&amp;= \int_0^{1.1} 1 \, \mathrm{d}x + \int_{1.1}^{\infty} \left(\frac{1.1}{x}\right)^5 \, \mathrm{d}x \\
&amp;= 1.1 + \left(\frac{1.1^5}{4}\right) \left(\frac{1}{1.1^4}\right) = 1.375
\end{aligned}
$$

$$
\begin{aligned}
\mathbf{E}[Z \wedge 1.2] &amp;= \int_0^{1.2} S(x) \, \mathrm{d}x = \int_0^{1.1} S(x) \, \mathrm{d}x + \int_{1.1}^{1.2} S(x) \, \mathrm{d}x \\
&amp;= \int_0^{1.1} 1 \, \mathrm{d}x + \int_{1.1}^{1.2} \left(\frac{1.1}{x}\right)^5 \, \mathrm{d}x \\
&amp;= 1.1 + \left(\frac{1.1^5}{4}\right) \left(\frac{1}{1.1^4} - \frac{1}{1.2^4}\right) = 1.180832
\end{aligned}
$$

$$
\mathrm{LER} = \frac{1.180832}{1.375} = \boxed{0.8588}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1007 -->

EXERCISE SOLUTIONS FOR LESSON 51
985

51.7. Using the formulas in the tables:

$$
\mathbf {E} [ X ] = k
$$

$$
\mathbf {E} [ X \wedge 2 k ] = k \left(1 - \frac {k}{3 k}\right) = \frac {2 k}{3}
$$

$$
\mathrm {L E R} = \boxed {\frac {2}{3}} \quad (\mathbf {C})
$$

51.8. Double the scale parameter, so the new $\theta = 2k$.

$$
\theta = 2 k
$$

$$
\mathbf {E} [ X ] = 2 k
$$

$$
\mathbf {E} [ X \wedge 2 k ] = 2 k \left(1 - \frac {2 k}{4 k}\right) = k
$$

$$
\mathrm {L E R} = \frac {1}{2} \quad (\mathbf {D})
$$

51.9. Let $X$ be loss size. We calculate the expected value of the loss, $\mathbf{E}[X]$. We then calculate the deductible $d$ such that $\mathbf{E}[X \wedge d] = 0.2\mathbf{E}[X]$; this is the deductible which achieves the required loss elimination ratio $\frac{\mathbf{E}[X \wedge d]}{\mathbf{E}[X]} = 0.2$.

For a single-parameter Pareto,

$$
\mathbf {E} [ X ] = \frac {\alpha \theta}{\alpha - 1} = \frac {3 (500)}{2} = 750
$$

The probability that a single-parameter Pareto's loss is less than $\theta$ is 0. This is more or less the same as saying that every loss is greater than 500. (While it is possible for a loss to be less than 500 with probability 0, events with probability 0 do not affect expected values.) Therefore, if we set $d < 500$, $\mathbf{E}[X \wedge d] = \mathbf{E}[\min(X, d)] = d$, because the minimum of $X$ and $d$ is the constant $d$. (Every loss is greater than 500, and therefore certainly greater than $d$.) To achieve $\mathbf{E}[X \wedge d] = 0.2(750) = 150$, we set $d = \boxed{150}$.

If you tried using the formula for $\mathbf{E}[X\wedge d]$ in the tables to back out $d$, you would obtain a $d$ less than $\theta = 500$. But the formula in the tables only works for $d\geq \theta$, so the $d$ you would get this way would not be correct.

51.10. As in the previous exercise,

$$
\mathbf {E} [ X ] = \frac {\alpha \theta}{\alpha - 1} = \frac {3 (500)}{2} = 750
$$

We can't use the method of the last exercise, though, since $0.8(750) > \theta$, so we use the formula from the tables:

$$
\mathbf {E} [ X \wedge d ] = \frac {\alpha \theta}{\alpha - 1} - \frac {\theta^ {\alpha}}{(\alpha - 1) d ^ {\alpha - 1}} = 750 - \frac {500^{3}}{2 d^{2}}
$$

$$
\mathrm {L E R} = 1 - \frac {500^{3}}{(2 d^{2})(750)} = 0.8
$$

$$
\frac {500^{3}}{1500 d^{2}} = 0.2
$$

$$
\frac {500^{2}}{3 d^{2}} = 0.2
$$

$$
\frac {500^{2}}{d^{2}} = 0.6
$$

$$
d = \frac {500}{\sqrt {0.6}} = \boxed{645.50}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1008 -->

51. LOSS ELIMINATION RATIO

51.11. The original parameters of the Pareto are $\theta = 800$ and $\alpha = 3$; with inflation, $\theta$ becomes 864. The expected loss is $\frac{\theta}{\alpha - 1} = \frac{864}{2} = 432$. We have

$$
\mathbf{E}[X \wedge 300] = 432 \left[ 1 - \left(\frac{864}{864 + 300}\right)^2 \right] = 193.98
$$

$$
S(300) = \left(\frac{864}{864 + 300}\right)^3 = 0.408961
$$

The expected value of the payment of a policy with a franchise deductible is $\mathbf{E}[X] - \mathbf{E}[X \wedge 300] + 300S(300)$, the first two terms being the expected amount paid by a policy with an ordinary deductible and the last term being the expected value of a payment of 300 when the loss is greater than 300. So the expected value of the payment per loss for a policy with a franchise deductible is $432 - 193.98 + 0.408961(300) = 360.70$. The loss elimination ratio is $1 - \frac{360.70}{432} = \boxed{0.165}$. (B)

51.12. For the inflated variable $X'$ in terms of the original variable $X$

$$
\mathbf{E}[X'] = 1.05^2 \mathbf{E}[X] = 1.05^2(5000)
$$

We can evaluate $\mathbf{E}[X' \wedge 500]$ by conditioning on $X' < 500$. If $X'$ is greater, $\mathbf{E}[X' \wedge 500] = 500$; if it's less, by uniformity it is 250 on the average. So

$$
\mathbf{E}[X' \wedge 500] = 250 \Pr(X' \leq 500) + 500 \Pr(X' \geq 500) = \frac{250(500) + 500(11,025 - 500)}{10,000(1.05^2)} = \frac{5,387,500}{10,000(1.05^2)}
$$

The quotient is

$$
\mathrm{LER}_{X'}(500) = \frac{\mathbf{E}[X' \wedge 500]}{\mathbf{E}[X']} = \frac{5,387,500}{50,000,000(1.05^4)} = \boxed{0.088646} \quad (\mathbf{B})
$$

51.13. The initial mean is $e^{6 + 0.5(1.5^2)}$. After 5 years, the mean becomes $1.04^5 e^{7.125} = 1511.871$. For an exponential with mean $\theta$, the loss elimination ratio is $1 - e^{-d / \theta}$.

$$
1 - e^{-d / 1511.871} = 0.33
$$

$$
d = -1511.871 \ln 0.67 = \boxed{605.47} \quad (\mathbf{A})
$$

51.14. Losses are exponential. Let $X$ be loss size. The formula for the loss elimination ratio is

$$
\mathrm{LER}(d) = \frac{\mathbf{E}[X \wedge d]}{\mathbf{E}[X]} = \frac{\theta(1 - e^{-d / \theta})}{\theta} = 1 - e^{-d / \theta} = 1 - e^{-d / 1000}
$$

For a deductible of 500,

$$
\mathrm{LER}(500) = 1 - e^{-500 / 1000} = 1 - e^{-1/2} = 0.39347
$$

We must compute $d$ such that $\mathrm{LER}(d) = 2(0.39347) = 0.78694$.

$$
\mathrm{LER}(d) = 1 - e^{-d / 1000} = 2(0.39347) = 0.78694
$$

$$
e^{-d / 1000} = 1 - 0.78694 = 0.21306
$$

$$
d = -1000 (\ln 0.21306) = \boxed{1546.2} \quad (\mathbf{E})
$$

Note: the question is asking for the amount to which the deductible is raised; this means, the amount of the new deductible. If the question had asked "by how much is the deductible raised", then the answer would be the difference between the new deductible and the old deductible.

51.15. For an exponential, $\operatorname{Pr}(X > x) = e^{-x / \theta}$. Since there are 10 expected losses above the deductible of 500, the total expected number of losses is $10 / \operatorname{Pr}(X > 500) = 10 / e^{-500 / 1000} = 10e^{1 / 2}$.

When losses are doubled, $\theta$ is doubled and becomes 2000. The expected number of losses above the deductible of 500 is then $10e^{1/2} \Pr(X > 500) = 10e^{1/2} e^{-500 / 2000} = 10e^{1/4} = \boxed{12.84}$. (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1009 -->

EXERCISE SOLUTIONS FOR LESSON 51

51.16. By definition, the loss elimination ratio is $\mathbf{E}[X\wedge d] / \mathbf{E}[X]$, so the ratio of loss elimination ratios is the ratio of $\mathbf{E}[X\wedge d]^{\prime}$'s. This exercise is asking for

$$
\frac {\mathbf {E} [ X \wedge 1 0 , 0 0 0 ]}{\mathbf {E} [ X \wedge 1 0 0 0 ]} = \frac {\exp \left(6 . 9 0 7 8 + \frac {1 . 5 1 7 4 ^ {2}}{2}\right) \Phi \left(\frac {\ln 1 0 , 0 0 0 - 6 . 9 0 7 8 - 1 . 5 1 7 4 ^ {2}}{1 . 5 1 7 4}\right) + 1 0 , 0 0 0 (1 - F (1 0 , 0 0 0))}{\exp \left(6 . 9 0 7 8 + \frac {1 . 5 1 7 4 ^ {2}}{2}\right) \Phi \left(\frac {\ln 1 0 0 0 - 6 . 9 0 7 8 - 1 . 5 1 7 4 ^ {2}}{1 . 5 1 7 4}\right) + 1 0 0 0 (1 - F (1 0 0 0))} \tag {*}
$$

Let's evaluate the normal distribution functions we need.

$$
\begin{array}{l} \Phi \left(\frac {\ln 1 0 , 0 0 0 - 6 . 9 0 7 8 - 1 . 5 1 7 4 ^ {2}}{1 . 5 1 7 4}\right) = \Phi (0) = 0. 5 \\ 1 - F (1 0, 0 0 0) = 1 - \Phi \left(\frac {\ln 1 0 , 0 0 0 - 6 . 9 0 7 8}{1 . 5 1 7 4}\right) = 1 - \Phi (1. 5 2) = 0. 0 6 4 3 \\ \end{array}
$$

$$
\begin{array}{l} \Phi \left(\frac {\ln 1 0 0 0 - 6 . 9 0 7 8 - 1 . 5 1 7 4 ^ {2}}{1 . 5 1 7 4}\right) = \Phi (- 1. 5 2) = 0. 0 6 4 3 \\ 1 - F (1 0 0 0) = 1 - \Phi \left(\frac {\ln 1 0 0 0 - 6 . 9 0 7 8}{1 . 5 1 7 4}\right) = 1 - \Phi (0) = 0. 5 \\ \end{array}
$$

Plugging these into $(^{*})$, and also plugging in $\exp \left(6.9078 + \frac{1.5174^2}{2}\right) = 3162.29$, we have

$$
\frac {\mathbf {E} [ X \wedge 1 0 , 0 0 0 ]}{\mathbf {E} [ X \wedge 1 0 0 0 ]} = \frac {3 1 6 2 . 2 9 (0 . 5) + 1 0 , 0 0 0 (0 . 0 6 4 3)}{3 1 6 2 . 2 9 (0 . 0 6 4 3) + 1 0 0 0 (0 . 5)} = \frac {2 2 2 4 . 1 5}{7 0 3 . 3 4} = \boxed {3. 1 6} \quad (\mathbf {B})
$$

51.17. Let $X$ be the original loss variable and let $Z = 1.1X$ be the inflated loss variable.

$$
\begin{array}{l} 1 - F _ {X} (1 0 0 0) = 0. 5 \text { from previous exercise} \\ 1 - F _ {Z} (1 0 0 0) = 1 - \Phi \left(\frac {\ln 1 0 0 0 - 6 . 9 0 7 8 - \ln 1 . 1}{1 . 5 1 7 4}\right) = 1 - \Phi (- 0. 0 6) = 0. 5 2 3 9 \\ \frac {0 . 5 2 3 9}{0 . 5} - 1 = \boxed {0. 0 4 7 8} \quad (\mathbf {C}) \\ \end{array}
$$

51.18. $\mathbf{E}[X] = \exp (7 + \frac{4}{2}) = 8103.08$

$$
\begin{array}{l} \mathbf {E} [ X \wedge 2 0 0 0 ] = e ^ {9} \Phi \left(\frac {\ln 2 0 0 0 - 7 - 4}{2}\right) + 2 0 0 0 \left(1 - \Phi \left(\frac {\ln 2 0 0 0 - 7}{2}\right)\right) \\ = e ^ {9} (\Phi (- 1. 7)) + 2 0 0 0 (1 - \Phi (0. 3)) \\ = e ^ {9} (0. 0 4 4 6) + 2 0 0 0 (0. 3 8 2 1) = 1 1 2 5. 6 0 \\ \end{array}
$$

$$
\mathrm {L E R} = \frac {1 1 2 5 . 6 0}{8 1 0 3 . 0 8} = \boxed {0. 1 3 8 9} \quad (\mathbf {B})
$$

51.19. The expected number of annual losses that exceed the deductible is the product of the expected number of losses and the probability that a single loss exceeds the deductible. (For example, if the probability that a loss exceeds the deductible is 0.2 and there are 5 losses, the expected number of losses exceeding the deductible is $5(0.2) = 1$.)

In this question, the expected number of losses is 10 and the probability of exceeding the deductible of 2000 is $1 - F(2000)$. $F$ is the distribution function of the inflated variable. For a lognormal distribution, inflating a variable by $20\%$ is achieved by adding $\ln 1.2$ to $\mu$ and not changing $o$, as discussed in Section 2.1, page 29. Therefore, the expected number of losses above the deductible is

$$
1 0 (1 - F (2 0 0 0)) = 1 0 \left(1 - \Phi \left(\frac {\ln 2 0 0 0 - 7 - \ln 1 . 2}{2}\right)\right) = 1 0 (1 - \Phi (0. 2 1)) = \boxed {4. 2} \quad (\mathbf {B})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1010 -->

51. LOSS ELIMINATION RATIO

51.20. The inflated variable $X$ is uniform on $[0, 2575]$.

$$
\mathbf{E}[X] = \frac{2575}{2}
$$

To calculate $\mathbf{E}[X \wedge 100]$ for a uniform random variable, treat it as a mixture: probability that it is under 100 times the midpoint, plus probability that it is over 100 times 100.

$$
\mathbf{E}[X \wedge 100] = \left(\frac{100}{2575}\right)(50) + \left(\frac{2475}{2575}\right)(100) = 98.058
$$

The loss elimination ratio is

$$
\mathrm{LER}_X(100) = \frac{98.058}{2575/2} = \boxed{0.0762} \quad (\mathbf{C})
$$

51.21. Let's substitute $y = x/1,000,000$. Then $f_{Y}(y) = 2(1 - y)$, $0 \leq y \leq 1$, a beta distribution with $a = 1$, $b = 2$. $\mathbf{E}[Y] = \frac{a}{a + b} = \frac{1}{3}$. (You can also calculate this from basic principles.)

$$
\begin{array}{l}
\mathbf{E}[Y \wedge 0.1] = \int_{0}^{0.1} 2y(1 - y)\mathrm{d}y + 0.1(1 - F(0.1)) \\
\int_{0}^{0.1} 2y(1 - y)\mathrm{d}y = y^2 - \frac{2}{3}y^3 \Big|_{0}^{0.1} \\
= 0.01 - \frac{2}{3}(0.001) \\
= \frac{0.028}{3} = \frac{28}{3000} \\
F(0.1) = \int_{0}^{0.1} 2(1 - y)\mathrm{d}y \\
= 2y - y^2 \Big|_{0}^{0.1} = 0.19 \\
\mathbf{E}[Y \wedge 0.1] = \frac{28}{3000} + 0.1(1 - 0.19) = \frac{271}{3000} \\
\mathrm{LER}_{2008} = \frac{271/3000}{1/3} = 0.271 \\
\end{array}
$$

After inflation, with $Z = 1.1Y$

$$
\begin{array}{l}
\mathbf{E}[Z] = 1.1 \mathbf{E}[Y] = \frac{1.1}{3} = \frac{11}{30} \\
\mathbf{E}[Z \wedge 0.1] = 1.1 \mathbf{E}\left[Y \wedge \frac{0.1}{1.1}\right] = 1.1 \int_{0}^{1/11} 2y(1 - y)\mathrm{d}y + 1.1\left(\frac{1}{11}\right)\left(1 - F\left(\frac{1}{11}\right)\right) \\
\int_{0}^{1/11} 2y(1 - y)\mathrm{d}y = y^2 - \frac{2}{3}y^3 \Big|_{0}^{1/11} = \frac{1}{121} - \frac{2}{3 \cdot 1331} = \frac{31}{3993} \\
F\left(\frac{1}{11}\right) = \int_{0}^{1/11} 2(1 - y)\mathrm{d}y = 2y - y^2 \Big|_{0}^{1/11} = \frac{2}{11} - \frac{1}{121} = \frac{21}{121} \\
\mathbf{E}[Z \wedge 0.1] = 1.1\left(\frac{31}{3993}\right) + 0.1\left(1 - \frac{21}{121}\right) \\
= \frac{31}{3630} + \frac{10}{121} = \frac{331}{3630} \\
\mathrm{LER}_{2009} = \frac{331/3630}{11/30} = \frac{331}{1331} \\
\end{array}
$$

$\mathrm{LER}_Y(0.1) = \mathrm{LER}_X(100,000)$, because multiplying a random variable by a constant and multiplying the deductible by the same constant does not affect the LER. So the final answer is $0.271 - \frac{331}{1331} = \boxed{0.02231}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1011 -->

EXERCISE SOLUTIONS FOR LESSON 51

51.22. $f(x) = 0.01$ for $0 \leq x \leq 80$. The line from 80 to 120 has slope $-0.01 / 40$ and equals 0 at 120, so an equation for it is $0.01(120 - x) / 40$. If you have good intuition, you can calculate $\mathbf{E}[X]$ using

$$
\mathbf {E} [ X ] = \Pr (X \leq 8 0) \mathbf {E} [ X \mid X \leq 8 0 ] + \Pr (X > 8 0) \mathbf {E} [ X \mid X > 8 0 ]
$$

$X$ is uniform below 80, so the expected value of it given that it is below 80 is 40. Given that $X > 80$, $X$ has a beta distribution with $a = 1$, $b = 2$, $\theta = 40$, shifted 80; recall that such a beta distribution is of the form $c(40 - x)$, and the graph is a decreasing line, so it fits this description. Such a beta has mean $80 + 40 / 3$. $\operatorname{Pr}(X \leq 80)$ is the area of the graph up to 80, or $80(0.01) = 0.8$. So

$$
\mathbf {E} [ X ] = 0. 8 (4 0) + 0. 2 (8 0 + 4 0 / 3) = 5 0 \frac {2}{3}
$$

If you couldn't do it that way, the straightforward way of calculating $\mathbf{E}[X]$ is the definition:

$$
\begin{array}{l}
\mathbf {E} [ X ] = \int_ {0} ^ {1 2 0} x f (x) d x \\
= \int_ {0} ^ {8 0} 0. 0 1 x d x + \int_ {8 0} ^ {1 2 0} (0. 0 1) \left(\frac {1 2 0 - x}{4 0}\right) x d x \\
= (0. 0 1) \frac {8 0 ^ {2}}{2} + \frac {0 . 0 1}{4 0} \int_ {8 0} ^ {1 2 0} (1 2 0 x - x ^ {2}) d x \\
= 3 2 + \left. \frac {0 . 0 1}{4 0} \left(6 0 x ^ {2} - \frac {x ^ {3}}{3}\right) \right| _ {8 0} ^ {1 2 0} \\
= 3 2 + \left(\frac {0 . 0 1}{4 0}\right) \left(6 0 (1 2 0 ^ {2} - 8 0 ^ {2}) - \frac {1 2 0 ^ {3} - 8 0 ^ {3}}{3}\right) \\
= 3 2 + 1 8 \frac {2}{3} = 5 0 \frac {2}{3} \\
\end{array}
$$

The limited expected value at the deductible of 20 is (since $X$ is uniform on $[0, 20]$) 10 times $\operatorname{Pr}(X \leq 20)$ plus 20 times $\operatorname{Pr}(X > 20)$, or

$$
\mathbf {E} [ X \wedge 2 0 ] = 1 0 (0. 2) + 2 0 (0. 8) = 1 8
$$

So the LER is $18 / 50\frac{2}{3} = \boxed{0.355263}$. (E)

51.23. For an exponential, the loss elimination ratio is

$$
\frac {\mathbf {E} [ X \wedge d ]}{\mathbf {E} [ X ]} = 1 - e ^ {- d / \theta}
$$

We have

$$
e ^ {- d / \theta} = 0. 3
$$

$$
d = - \theta \ln 0. 3
$$

Using $\frac{4}{3} d$ as the deductible leads to an LER of

$$
1 - e ^ {\left(\frac {4}{3}\right) \ln 0. 3} = 1 - 0. 3 ^ {4 / 3} = \boxed {0. 7 9 9 1 7} \quad (\mathbf {C})
$$

51.24. For an exponential, the loss elimination ratio is $1 - e^{-d / \theta}$. So the LER in Year 1 is $1 - e^{-0.25}$ and the loss elimination ratio in Year 2 is $1 - e^{-0.5 / 1.2}$. The quotient of these two numbers is 1.540509, leading to an answer of $\boxed{54\%}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1012 -->

51. LOSS ELIMINATION RATIO

51.25. Yes, you guessed it, the answer is A!!!

More seriously, the LER for an exponential is

$$
\operatorname {L E R} (d) = 1 - e ^ {- d / \theta} = 1 - e ^ {- 5 0 0 / 1 0 0 0} = 0. 3 9 3 4 6 9
$$

Doubling this, we have

$$
1 - e ^ {- d / 1 0 0 0} = 0. 7 8 6 9 3 8
$$

$$
e ^ {- d / 1 0 0 0} = 0. 2 1 3 0 6 2
$$

$$
d = - 1 0 0 0 \ln 0. 2 1 3 0 6 2 = \boxed {1 5 4 6. 1 8} \quad (\mathbf {E})
$$

51.26. The new  $\theta$  is  $1.2(5) = 6$ .

$$
\mathbf {E} [ X ] = \frac {6}{1} = 6
$$

$$
\mathbf {E} [ X \wedge 1 0 ] = 6 \left(1 - \frac {6}{6 + 1 0}\right) = 3. 7 5
$$

$$
\operatorname {L E R} = \frac {3 . 7 5}{6} = \boxed {\frac {5}{8}} \quad (\mathbf {B})
$$

51.27. The calculations for (limited) expected value of the mixture are done by taking weighted averages of the corresponding amounts for the two exponentials.

$$
\mathbf {E} [ X ] = 0. 4 (2 0) + 0. 6 (2 0 0 0) = 1 2 0 8
$$

$$
\mathbf {E} [ X \wedge 1 0 0 ] = 0. 4 (2 0 (1 - e ^ {- 1 0 0 / 2 0})) + 0. 6 (2 0 0 0 (1 - e ^ {- 1 0 0 / 2 0 0 0})) = 6 6. 4 7 0 7
$$

$$
S (1 0 0) = 0. 4 e ^ {- 1 0 0 / 2 0} + 0. 6 e ^ {- 1 0 0 / 2 0 0 0} = 0. 5 7 3 4
$$

So the expected payment per payment is

$$
\frac {\mathbf {E} [ X ] - \mathbf {E} [ X \wedge 1 0 0 ]}{S (1 0 0)} = \frac {1 2 0 8 - 6 6 . 4 7 0 7}{0 . 5 7 3 4} = \boxed {1 9 9 0. 7 0}.
$$

51.28. Inflation of the mixture is performed by inflating each component separately; the first exponential's parameter becomes  $20(1.2) = 24$  and the second exponential's parameter becomes  $2000(1.2) = 2400$ . If the new loss variable is  $X'$ , then

$$
\mathbf {E} \left[ X ^ {\prime} \right] = 0. 4 (2 4) + 0. 6 (2 4 0 0) = 1 4 4 9. 6 0
$$

$$
\mathbf {E} \left[ X ^ {\prime} \wedge 1 0 0 \right] = 0. 4 (2 4 (1 - e ^ {- 1 0 0 / 2 4})) + 0. 6 (2 4 0 0 (1 - e ^ {- 1 0 0 / 2 4 0 0})) = 6 8. 2 1 8
$$

$$
\operatorname {L E R} _ {X ^ {\prime}} (1 0 0) = \frac {6 8 . 2 1 8}{1 4 4 9 . 6 0} = \boxed {0. 0 4 7 1}
$$

51.29. To double the LER, it suffices to double  $\mathbf{E}[X\wedge 500]$ , since the denominator  $\mathbf{E}[X]$  doesn't change.

$$
\mathbf {E} [ X \wedge 5 0 0 ] = \frac {5 0 0 0}{2} \left(1 - \left(\frac {5 0 0 0}{5 5 0 0}\right) ^ {2}\right) = 4 3 3. 8 8 4
$$

$$
\mathbf {E} [ X \wedge x ] = 2 5 0 0 \left(1 - \left(\frac {5 0 0 0}{5 0 0 0 + x}\right) ^ {2}\right) = 2 (4 3 3. 8 8 4) = 8 6 7. 7 7
$$

$$
\frac {5 0 0 0}{5 0 0 0 + x} = \sqrt {1 - \frac {8 6 7 . 7 7}{2 5 0 0}} = 0. 8 0 8 0 1 8
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1013 -->

EXERCISE SOLUTIONS FOR LESSON 51

$$
x = \boxed{1187.98}
$$

Alternatively, note that the loss elimination ratio is

$$
\frac{\mathbf{E}[X \wedge x]}{\mathbf{E}[X]} = 1 - \left(\frac{\theta}{\theta + x}\right)^{\alpha - 1}
$$

and calculate

$$
\begin{array}{l}
\mathrm{LER}(500) = 1 - \left(\frac{5000}{5500}\right)^2 = 0.173554 \\
\mathrm{LER}(x) = 1 - \left(\frac{5000}{5000 + x}\right)^2 = 2(0.173554) = 0.347108 \\
\frac{5000}{5000 + x} = \sqrt{1 - 0.347101} = 0.808018 \\
x = \boxed{1187.98}
\end{array}
$$

51.30. For a Pareto, $e(d) = (\theta + d) / (\alpha - 1)$, so

$$
\mathbf{E}[(X - d)_+] = \left(\frac{\theta + d}{\alpha - 1}\right) \left(\frac{\theta}{\theta + d}\right)^\alpha = \frac{\theta^\alpha}{(\alpha - 1)(\theta + d)^{\alpha - 1}}
$$

Here, with $\alpha - 1 = 1$, this reduces to $\frac{\theta^2}{\theta + d}$.

$P_{2005}$ based on a deductible of 600 is $1.2\left(\frac{3000^2}{3600}\right)$ and $R_{2005}$ is $1.1\left(\frac{3000^2}{3000 + d}\right)$. The ratio is 0.55, so

$$
\begin{array}{l}
\left(\frac{1.1}{1.2}\right) \left(\frac{3600}{3000 + d}\right) = 0.55 \\
\frac{3600}{3000 + d} = 0.6 \\
d = \frac{3600}{0.6} - 3000 = 3000
\end{array}
$$

In 2006, $\theta$ is multiplied by 1.2 and becomes 3600. Then

$$
\frac{R_{2006}}{P_{2006}} = \left(\frac{1.1}{1.2}\right) \left(\frac{4200}{3600 + 3000}\right) = \boxed{0.58333} \quad (\mathbf{D})
$$

![img-1.jpeg](_assets/Lesson 51 - Loss Elimination Ratio/p1013-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1014 -->

^{}[]
