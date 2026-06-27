<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 54 Other Topics in Severity Coverage Modifications -->



<!-- page 1045 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 54

## Other Topics in Severity Coverage Modifications

Reading: Loss Models Fifth Edition 8.5

A coverage may have both a policy limit and a deductible, and we then need to specify the order of the modifications. We distinguish the policy limit from the maximum covered loss:

**Policy limit** is the maximum amount that the coverage will pay. In the presence of a deductible or other modifications, perform the other modifications, then the policy limit.

If a coverage has a policy limit of 10,000 and an ordinary deductible of 500, then it pays 10,000 for a loss of 10,500 or higher, and it pays the loss minus 500 for losses between 500 and 10,500.

**Maximum covered loss** is the stipulated amount considered in calculating the payment. Apply this limit first, and then the deductible.

If a coverage has a maximum covered loss of 10,000 and an ordinary deductible of 500, then it pays 9,500 for a loss of 10,000 or higher, and it pays the loss minus 500 for losses between 500 and 10,000.

The payment per loss random variable in the presence of a maximum covered loss of $u$ and an ordinary deductible of $d$ is $Y^{L} = X \wedge u - X \wedge d$. The payment per payment is $Y^{L} \mid X > d$.

**Coinsurance** of $\alpha$ means that a portion, $\alpha$, of each loss is reimbursed by insurance. For example, $80\%$ coinsurance means that insurance will pay $80\%$ of the loss.¹

The expected payment per loss if there is $\alpha$ coinsurance, $d$ deductible, and $u$ maximum covered loss is

$$
\mathbf{E}[Y^{L}] = \alpha \left( \mathbf{E}(X \wedge u) - \mathbf{E}[X \wedge d] \right)
$$

If there is inflation of $r$, you multiply $X$ by $(1 + r)$, then pull the $(1 + r)$ factor out to get

$$
\mathbf{E}[Y^{L}] = \alpha (1 + r) \left( \mathbf{E} \left[ X \wedge \frac{u}{1 + r} \right] - \mathbf{E} \left( X \wedge \frac{d}{1 + r} \right) \right)
$$

You need not memorize these formulas; rather, you should understand how they are derived.

Here is an example combining several of the modifications listed above.

**EXAMPLE 54A** Losses for an insurance coverage have the following density function:

$$
f(x) = \begin{cases}
\frac{1}{5} \left(1 - \frac{1}{10} x\right) &amp; 0 \leq x \leq 10 \\
0 &amp; \text{otherwise}
\end{cases}
$$

Insurance reimburses losses subject to an ordinary deductible of 2 and a maximum covered loss of 7.

Inflation increases all loss sizes uniformly by $10\%$.

Calculate the expected amount paid per payment after inflation.

¹That is the definition as far as this course is concerned. Unfortunately, other courses use the same term for the complementary meaning: the proportion paid by the policyholder. Also, do not confuse this with a coinsurance clause, which was discussed in Section 45.2.



<!-- page 1046 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

SOLUTION: If we let $X$ be the original loss variable and $Y$ the inflated payment per loss variable, then $Y = (1.1X) \wedge 7 - (1.1X) \wedge 2$. The expected value of $Y$ (which is the expected payment per loss, not per payment) is

$$
\begin{array}{l}
\mathbf {E} [ Y ] = \mathbf {E} \left[ (1. 1 X) \wedge 7 \right] - \mathbf {E} \left[ (1. 1 X) \wedge 2 \right] \\
= 1. 1 \left(\mathbf {E} \left[ X \wedge \frac {7}{1 . 1} \right] - \mathbf {E} \left[ X \wedge \frac {2}{1 . 1} \right]\right) \\
\end{array}
$$

The expected payment per payment is this expression divided by $1 - F_{Y}(0) = 1 - F_{X}\left(\frac{2}{1.1}\right)$. We see that a formula for $\mathbf{E}[X\wedge d]$ would be useful. We will have to calculate $F_{X}(x)$ anyway in order to get $F_{X}(2)$, so it is easiest to use formula (49.6).

$$
\begin{array}{l}
F (x) = \frac {1}{5} \int_ {0} ^ {x} \left(1 - \frac {1}{1 0} u\right) d u \\
= \frac {1}{5} \left(u - \frac {1}{2 0} u ^ {2}\right) \bigg | _ {0} ^ {x} \\
= \frac {1}{5} \left(x - \frac {x ^ {2}}{2 0}\right) \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf {E} [ X \wedge d ] = \int_ {0} ^ {d} (1 - F (u)) d u \\
= \int_ {0} ^ {d} 1 - \frac {1}{5} \left(u - \frac {u ^ {2}}{2 0}\right) d u \\
= u - \frac {u ^ {2}}{1 0} + \left. \frac {u ^ {3}}{3 0 0} \right| _ {0} ^ {d} \\
= d - \frac {d ^ {2}}{1 0} + \frac {d ^ {3}}{3 0 0} \\
\end{array}
$$

We are now ready to evaluate $\mathbf{E}[Y]$ and $1 - F_{Y}(0)$.

$$
\mathbf {E} \left[ X \wedge \frac {7}{1 . 1} \right] = \frac {7 0}{1 1} - \frac {7 0 ^ {2}}{1 0 \cdot 1 1 ^ {2}} + \frac {7 0 ^ {3}}{3 0 0 \cdot 1 1 ^ {3}} = 3. 1 7 3 0 5
$$

$$
\mathbf {E} \left[ X \wedge \frac {2}{1 . 1} \right] = \frac {2 0}{1 1} - \frac {2 0 ^ {2}}{1 0 \cdot 1 1 ^ {2}} + \frac {2 0 ^ {3}}{3 0 0 \cdot 1 1 ^ {3}} = 1. 5 0 7 6 4
$$

$$
F _ {X} \left(\frac {2}{1 . 1}\right) = \frac {1}{5} \left(\frac {2 0}{1 1} - \frac {2 0 ^ {2}}{2 0 \cdot 1 1 ^ {2}}\right) = 0. 3 3 0 5 8
$$

$$
\frac {\mathbf {E} [ Y ]}{1 - F _ {Y} (0)} = \frac {1 . 1 (3 . 1 7 3 0 5 - 1 . 5 0 7 6 4)}{1 - 0 . 3 3 0 5 8} = \boxed {2. 7 3 6 6}
$$

![img-0.jpeg](_assets/Lesson 54 - Other Topics in Severity Coverage Modifications/p1046-i0-img-0.jpeg)

Quiz 54-1 Losses follow an exponential distribution with mean 1000. An insurance coverage on the losses has an ordinary deductible of 500 and a policy limit of 2000.

Calculate expected payment per payment for this coverage.

Calculating the variance of payment per loss and payment per payment in the presence of an ordinary deductible is not so straightforward. We can temporarily ignore inflation and coinsurance, since each of these multiply the random variable by a factor, and we can adjust the variance by multiplying by that factor squared. So let's calculate the variance of the payment per loss random variable $Y^{L}$, defined by

$$
Y ^ {L} = X \wedge u ^ {*} - X \wedge d ^ {*}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1047 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

where $u^{*}$ and $d^{*}$ are the maximum covered loss and the deductible respectively, adjusted for inflation rate $r$ by dividing by $1 + r$. We can calculate the second moment of $Y^{L}$ as follows:

$$
\begin{array}{l}
(Y^{L})^{2} = (X \wedge u^{*} - X \wedge d^{*})^{2} \\
= (X \wedge u^{*})^{2} - 2(X \wedge u^{*})(X \wedge d^{*}) + (X \wedge d^{*})^{2}
\end{array}
$$

Now, we would prefer a formula starting with $(X \wedge u^{*})^{2} - (X \wedge d^{*})^{2}$, so we'll subtract and add $2(X \wedge d^{*})^{2}$.

$$
\begin{array}{l}
(Y^{L})^{2} = (X \wedge u^{*})^{2} - (X \wedge d^{*})^{2} + 2(X \wedge d^{*})^{2} - 2(X \wedge u^{*})(X \wedge d^{*}) \\
= (X \wedge u^{*})^{2} - (X \wedge d^{*})^{2} + 2(\underbrace{X \wedge d^{*}}_{\star})(X \wedge d^{*} - X \wedge u^{*})
\end{array}
$$

We can replace the $X \wedge d^{*}$ with the star below it with $d^{*}$. Because if $X < d^{*}$, then $X \wedge d^{*} - X \wedge u^{*} = 0$, since both $X \wedge d^{*}$ and $X \wedge u^{*}$ are $X$, so the factor doesn't matter. And if $X \geq d^{*}$, then $X \wedge d^{*} = d^{*}$.

Making this replacement and taking expectations on both sides, we get the final formula

$$
\mathbb{E} \left[ (Y^{L})^{2} \right] = \mathbb{E} \left[ (X \wedge u^{*})^{2} \right] - \mathbb{E} \left[ (X \wedge d^{*})^{2} \right] - 2d^{*}\left(\mathbb{E}[X \wedge u^{*}] - \mathbb{E}[X \wedge d^{*}]\right)
$$

I doubt that you have to memorize this formula. Exam questions on variance are rare. It is hard to use this formula for most distributions, since calculating limited second moments such as $\mathbb{E}[(X \wedge d)^2]$, usually requires evaluating incomplete gamma or beta distributions, which you cannot be expected to do without a spreadsheet on an exam.

There have been some questions on exams to calculate the variance of payment per loss in the presence of a deductible. These questions involved simple loss distributions such as exponentials, and could be solved by alternative methods, such as:

1. Treat the payment per loss random variable as a **mixture distribution**, a mixture of the constant 0 (with weight equal to the probability of being below the deductible) and the excess loss random variable. For an exponential, the excess loss random variable is the same as the original random variable. Then calculate the **second moment of the mixture**.
2. Treat the payment per loss random variable as a **compound distribution**. The primary distribution is **Bernoulli**: either the loss is higher than the deductible or it isn't. The secondary distribution is the excess loss random variable. Then use the **compound variance formula**, equation (58.2) on page 1092. The concepts "primary distribution" and "secondary distribution", as well as the compound variance formula, are discussed in Lesson 58.

**EXAMPLE 54B** The loss severity random variable follows an exponential distribution with mean 1000. A coverage for this loss has a deductible of 500.

Calculate the variance of the payment per loss random variable.

**SOLUTION**: We'll treat payment per loss as a mixture distribution. Let $X$ be the loss random variable and $Y^L$ the payment per loss random variable. Also let $p = \operatorname{Pr}(X > 500)$. Then $Y^L$ is a mixture of the constant 0 with probability $1 - p$ and an exponential random variable with mean 1000 with probability $p$. The second moment of an exponential is $2\theta^2$, so

$$
\mathbb{E} \left[ (Y^{L})^{2} \right] = (1 - p)(0^{2}) + p(2)(1000^{2}) = 2 \cdot 10^{6}p
$$

Here, $p = e^{-1/2}$ and $\mathbb{E}[Y^L] = 1000p$. So $\operatorname{Var}(Y^L) = 2 \cdot 10^6 p - 10^6 p^2 = 2 \cdot 10^6 e^{-1/2} - 10^6 e^{-1} = \boxed{845,182}$.

**EXAMPLE 54C** Losses for an insurance coverage have the following density function:

$$
f(x) = \begin{cases}
\frac{1}{5} \left(1 - \frac{1}{10}x\right) &amp; 0 \leq x \leq 10 \\
0 &amp; \text{otherwise}
\end{cases}
$$

Insurance reimburses losses subject to an ordinary deductible of 2 and a maximum covered loss of 7.

Calculate the variance of the average payment, taking into account payments of zero on losses below the deductible.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1048 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

SOLUTION: Let $X$ be the loss variable and $Y$ the payment variable. We will use the formula for $\mathbf{E}[X \wedge d]$ developed in the Example 54A. To calculate the variance of $Y$, we will use $\operatorname{Var}(Y) = \mathbf{E}[Y^2] - \mathbf{E}[Y]^2$. First we calculate $\mathbf{E}[Y]$.

$$
\mathbf {E} [ X \wedge 7 ] = 7 - \frac {7 ^ {2}}{1 0} + \frac {7 ^ {3}}{3 0 0} = 3. 2 4 3 3 3
$$

$$
\mathbf {E} [ X \wedge 2 ] = 2 - \frac {2 ^ {2}}{1 0} + \frac {2 ^ {3}}{3 0 0} = 1. 6 2 6 6 7
$$

$$
\mathbf {E} [ Y ] = \mathbf {E} [ X \wedge 7 ] - \mathbf {E} [ X \wedge 2 ] = 1. 6 1 6 6 7
$$

The payment size is 0 when $X < 2$, $X - 2$ for $X$ between 2 and 7, and 5 when $X > 7$. So

$$
\mathbf {E} [ Y ^ {2} ] = F _ {X} (2) (0 ^ {2}) + \int_ {2} ^ {7} (x - 2) ^ {2} f _ {X} (x) \mathrm {d} x + (1 - F _ {X} (7)) (5 ^ {2}).
$$

Let's evaluate the integral. We will substitute $y = x - 2$

$$
\begin{array}{l} \frac {1}{5} \int_ {2} ^ {7} (x - 2) ^ {2} \left(1 - \frac {1}{1 0} x\right) d x = \frac {1}{5} \int_ {0} ^ {5} \left(1 - \frac {1}{1 0} (y + 2)\right) y ^ {2} d y \\ = \frac {1}{5 0} \int_ {0} ^ {5} (8 - y) y ^ {2} d y = \frac {1}{5 0} \int_ {0} ^ {5} (8 y ^ {2} - y ^ {3}) d y \\ = \frac {1}{5 0} \left. \left(\frac {8 y ^ {3}}{3} - \frac {y ^ {4}}{4}\right) \right| _ {0} ^ {5} \\ = \frac {1}{5 0} \left(\frac {1 0 0 0}{3} - \frac {6 2 5}{4}\right) = 3. 5 4 1 6 7 \\ \end{array}
$$

Now we evaluate $F_{X}(7)$, using the formula for $F_{X}(x)$ developed in the preceding problem.

$$
F _ {X} (7) = \frac {1}{5} \left(7 - \frac {7 ^ {2}}{2 0}\right) = 0. 9 1
$$

$$
\mathbf {E} [ Y ^ {2} ] = 3. 5 4 1 6 7 + (1 - 0. 9 1) (2 5) = 5. 7 9 1 6 7
$$

So $\operatorname{Var}(Y) = 5.79167 - 1.61667^2 = \boxed{3.1781}$

□

# Exercises

54.1. [4B-F92:3] (1 point) You are given the following:

- Based on observed data truncated from above at 10,000, the probability of a claim exceeding 3000 is 0.30.
- Based on the underlying distribution of losses, the probability of a claim exceeding 10,000 is 0.02.

Determine the probability that a claim exceeds 3000.

(A) Less than 0.28
(B) At least 0.28, but less than 0.30
(C) At least 0.30, but less than 0.32
(D) At least 0.32, but less than 0.34
(E) At least 0.34

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1049 -->

EXERCISES FOR LESSON 54
1027

54.2. [4B-S93:33] (3 points) The distribution for claim severity follows a single-parameter Pareto distribution of the following form:

$$
f(x) = \left(\frac{3}{1000}\right) \left(\frac{x}{1000}\right)^{-4} \quad x > 1000.
$$

Determine the average size of a claim between 10,000 and 100,000, given that the claim is between 10,000 and 100,000.

(A) Less than 18,000
(B) At least 18,000, but less than 28,000
(C) At least 28,000, but less than 38,000
(D) At least 38,000, but less than 48,000
(E) At least 48,000

54.3. [CAS3-F03:21] The cumulative loss distribution for a risk is $F(x) = 1 - 10^{6} / (x + 10^{3})^{2}$.

An insurance policy pays the loss subject to a deductible of 1000 and a maximum covered loss of 10,000.

Calculate the percentage of expected aggregate losses that are paid.

(A) 10%
(B) 12%
(C) 17%
(D) 34%
(E) 41%

54.4. Losses follow a lognormal distribution with $\mu = 6.9078$, $\sigma = 2.6283$. A policy covers losses subject to a 1000 franchise deductible and a 100,000 policy limit.

Determine the average payment per paid claim.

54.5. [M-F06:6, FAM-S Sample Question #57] Loss amounts have the distribution function

$$
F(x) =
\begin{cases}
(x / 100)^2, &amp; 0 \leq x \leq 100 \\
1, &amp; 100 < x
\end{cases}
$$

An insurance pays 80% of the amount of the loss in excess of an ordinary deductible of 20, subject to a maximum payment of 60 per loss.

Calculate the conditional expected claim payment, given that a payment has been made.

(A) 37
(B) 39
(C) 43
(D) 47
(E) 49

54.6. [M-F06:29, FAM-S Sample Question #59] A risk has a loss amount which has a Poisson distribution with mean 3.

An insurance covers the risk with an ordinary deductible of 2. An alternative insurance replaces the deductible with coinsurance $\alpha$, which is the proportion of the loss paid by the insurance, so that the expected insurance cost remains the same.

Calculate $\alpha$.

(A) 0.22
(B) 0.27
(C) 0.32
(D) 0.37
(E) 0.42

54.7. An insurer pays losses subject to an ordinary deductible of $1000 and a coinsurance factor of 80%. The coinsurance factor is applied before the deductible, so that nothing is paid for losses below $1250.

You are given:

i) Losses follow a two-parameter Pareto distribution with $\alpha = 2$.
ii) Average payment per loss is $2500.

Determine the average loss.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1050 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

54.8. An insurer pays losses subject to an ordinary deductible of $1000 and a coinsurance factor of 80%. The coinsurance factor is applied before the deductible, so that nothing is paid for losses below $1250.

You are given:

i) Losses follow a two-parameter Pareto distribution with $\alpha = 2$.
ii) Average payment per paid claim is $2500.

Determine the average loss.

54.9. [151-82-92:6] The probability density function of the loss, $Y$, is

$$
f(y) = \begin{cases}
0.02 \left(1 - \frac{y}{100}\right) &amp; 0 < y < 100 \\
0 &amp; \text{otherwise}
\end{cases}
$$

The amount paid, $Z$, is 80 percent of that portion of the loss that exceeds a deductible of 10.

Determine $E[Z]$.

(A) 17
(B) 19
(C) 21
(D) 23
(E) 25

54.10. Losses follow a two parameter Pareto distribution with parameters $\alpha = 0.5$ and $\theta = 2000$. Insurance pays claims subject to a deductible of 500 and a maximum covered loss of 20,000, with 75% coinsurance.

Determine the size of the average claim payment.

54.11. You are given the following:

i) Losses follow a single-parameter Pareto distribution with parameters $\alpha = 4, \theta = 5000$.
ii) For each loss, insurance covers 80% of the amount of the loss up to 10,000 and 100% of the amount of the loss above that level.

Calculate the expected payment per loss.

54.12. [4B-F95:13] [4B-S98:9] (3 points) You are given the following:

- Losses follow a uniform distribution on the interval from 0 to 50,000.
- The maximum covered loss is 25,000.
- There is a deductible of 5,000 per loss.
- The insurer makes a nonzero payment $P$.

Determine the expected value of $P$.

(A) Less than 15,000
(B) At least 15,000, but less than 17,000
(C) At least 17,000, but less than 19,000
(D) At least 19,000, but less than 21,000
(E) At least 21,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1051 -->

EXERCISES FOR LESSON 54
1029

54.13. You are given:

i) The amount of a single claim $X$ has a continuous distribution.
ii) Some values from the distribution are given in the following table:

|  x | E[X ∧ x] | F(x)  |
| --- | --- | --- |
|  100 | 75 | 0.6  |
|  500 | 200 | 0.7  |
|  1,000 | 300 | 0.9  |
|  10,000 | 800 | 1.0  |

Calculate the average payment per payment under a coverage with franchise deductible 100 and maximum covered loss of 1000.

54.14. [3-S00:30] $X$ is a random variable for a loss.

Losses in the year 2000 have a distribution such that:

$$
\mathbf {E} [ X \wedge d ] = - 0. 0 2 5 d ^ {2} + 1. 4 7 5 d - 2. 2 5, \quad d = 1 0, 1 1, 1 2, \dots , 2 6
$$

Losses are uniformly $10\%$ higher in 2001.

An insurance policy reimburses $100\%$ of losses subject to a deductible of 11 up to a maximum reimbursement of 11.

Calculate the ratio of expected reimbursements in 2001 over expected reimbursements in the year 2000.

(A) $110.0\%$

(B) $110.5\%$

(C) $111.0\%$

(D) $111.5\%$

(E) $112.0\%$

54.15. [CAS3-F03:22] The severity distribution function of claims data for automobile property damage coverage for Le Behemoth Insurance Company is given by an exponential distribution $F(x)$.

$$
F (x) = 1 - \exp \left(\frac {- x}{5 0 0 0}\right)
$$

To improve profitability of this portfolio of policies, Le Behemoth institutes the following policy modifications:

i) It imposes a per-claim deductible of 500.
ii) It imposes a per-claim maximum covered loss of 25,000.

Previously, there was no deductible and no maximum covered loss.

Calculate the average savings per (old) claim if the new deductible and maximum covered loss had been in place.

(A) 490

(B) 500

(C) 510

(D) 520

(E) 530

54.16. [SOA3-F04:7, FAM-S Sample Question #33] Annual prescription drug costs are modeled by a two-parameter Pareto distribution with $\theta = 2000$ and $\alpha = 2$.

A prescription drug plan pays annual drug costs for an insured member subject to the following provisions:

i) The insured pays $100\%$ of costs up to the ordinary annual deductible of 250.
ii) The insured then pays $25\%$ of the costs between 250 and 2250.
iii) The insured pays $100\%$ of the costs above 2250 until the insured has paid 3600 in total.
iv) The insured then pays $5\%$ of the remaining costs.

Determine the expected annual plan payment.

(A) 1120

(B) 1140

(C) 1160

(D) 1180

(E) 1200

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 1052 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

54.17. Annual losses follow a two-parameter Pareto distribution with $\theta = 500$ and $\alpha = 2$.

An insurance plan has the following provisions:

i) The insured pays 100% of the costs up to an ordinary annual deductible of 250.
ii) The insurance pays 80% of the costs between 250 and 2250.
iii) The insurance pays 95% of the costs above 2250.

Calculate the Tail-Value-at-Risk for the annual payments of the insurance plan at the 90% security level.

54.18. [CAS3-F06:30] An insurance company offers two policies. Policy R has no deductible and no limit. Policy S has a deductible of $500 and a maximum covered loss of $3,000; that is, the company will pay the loss amount between $500 and $3,000. In year $t$, severity follows a Pareto distribution with parameters $\alpha = 4$ and $\theta = 3,000$. The annual inflation rate is 6%.

Calculate the difference in expected cost per loss between policies R and S in year $t + 4$.

(A) Less than $500
(B) At least $500, but less than $550
(C) At least $550, but less than $600
(D) At least $600, but less than $650
(E) At least $650

54.19. [CAS3-S04:35] The XYZ Insurance Company sells property insurance policies with a deductible of $5,000, policy limit of $500,000, and a coinsurance factor of 80%. Let $X_{i}$ be the individual loss amount of the $i^{\text{th}}$ claim and $Y_{i}$ be the claims payment of the $i^{\text{th}}$ claim.

Which of the following represents the relationship between $X_{i}$ and $Y_{i}$?

(A) $Y_{i} = \begin{cases} 0 &amp; X_{i} \leq 5,000 \\ 0.80(X_{i} - 5,000) &amp; 5,000 < X_{i} \leq 625,000 \\ 500,000 &amp; X_{i} > 625,000 \end{cases}$
(B) $Y_{i} = \begin{cases} 0 &amp; X_{i} \leq 4,000 \\ 0.80(X_{i} - 4,000) &amp; 4,000 < X_{i} \leq 500,000 \\ 500,000 &amp; X_{i} > 500,000 \end{cases}$
(C) $Y_{i} = \begin{cases} 0 &amp; X_{i} \leq 5,000 \\ 0.80(X_{i} - 5,000) &amp; 5,000 < X_{i} \leq 630,000 \\ 500,000 &amp; X_{i} > 630,000 \end{cases}$
(D) $Y_{i} = \begin{cases} 0 &amp; X_{i} \leq 6,250 \\ 0.80(X_{i} - 6,250) &amp; 6,250 < X_{i} \leq 631,250 \\ 500,000 &amp; X_{i} > 631,250 \end{cases}$
(E) $Y_{i} = \begin{cases} 0 &amp; X_{i} \leq 5,000 \\ 0.80(X_{i} - 5,000) &amp; 5,000 < X_{i} \leq 505,000 \\ 500,000 &amp; X_{i} > 505,000 \end{cases}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1053 -->

EXERCISES FOR LESSON 54
1031

54.20. [CAS3-F04:33] Losses for a line of insurance follow a Pareto distribution with $\theta = 2,000$ and $\alpha = 2$.

An insurer sells policies that pay $100\%$ of each loss up to $\$5,000$. The next year the insurer changes the policy terms so that it will pay $80\%$ of each loss after applying a $\$100$ deductible. The $\$5,000$ limit continues to apply to the original loss amount. That is, the insurer will pay $80\%$ of the loss amount between $\$100$ and $\$5,000$. Inflation will be $4\%$.

Calculate the decrease in the insurer's expected payment per loss.

(A) Less than $23\%$
(B) At least $23\%$, but less than $24\%$
(C) At least $24\%$, but less than $25\%$
(D) At least $25\%$, but less than $26\%$
(E) At least $26\%$

54.21. For an insurance coverage, you are given

- Losses, before application of any deductible or limit, follow a Pareto distribution with $\alpha = 2$.
- The coverage is subject to a franchise deductible of 500 and a maximum covered loss of 10,000.
- Average payment per paid claim on this coverage is 2500.

Determine the average loss size, before application of deductible and limit, for this insurance coverage.

Use the following information for questions 54.22 and 54.23:

A jewelry store has obtained two separate policies that together provide full coverage.

You are given:

i) The average ground-up loss is 11,100.
ii) Policy A has an ordinary deductible of 5,000 with no policy limit.
iii) Under policy A, the expected amount paid per loss is 6,500.
iv) Under policy A, the expected amount paid per payment is 10,000.
v) Policy B has no deductible and a policy limit of 5,000.

54.22. [4-F00:18] Given that a loss has occurred, determine the probability that the payment under policy B is 5,000.

(A) Less than 0.3
(B) At least 0.3, but less than 0.4
(C) At least 0.4, but less than 0.5
(D) At least 0.5, but less than 0.6
(E) At least 0.6

54.23. [4-S00:6] Given that a loss less than or equal to 5,000 has occurred, what is the expected payment under policy B?

(A) Less than 2,500
(B) At least 2,500, but less than 3,000
(C) At least 3,000, but less than 3,500
(D) At least 3,500, but less than 4,000
(E) At least 4,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1054 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

54.24. [M-F06:31, FAM-S Sample Question #60] Michael is a professional stuntman who performs dangerous motorcycle jumps at extreme sports events around the world.

The annual cost of repairs to his motorcycle is modeled by a two parameter Pareto distribution with $\theta = 5000$ and $\alpha = 2$.

An insurance reimburses Michael's motorcycle repair costs subject to the following provisions:

i) Michael pays an annual ordinary deductible of 1000 each year.
ii) Michael pays 20% of repair costs between 1000 and 6000 each year.
iii) Michael pays 100% of the annual repair costs above 6000 until Michael has paid 10,000 in out-of-pocket repair costs each year.
iv) Michael pays 10% of the remaining repair costs each year.

Calculate the expected annual insurance reimbursement.

(A) 2300

(B) 2500

(C) 2700

(D) 2900

(E) 3100

54.25. Losses follow a uniform distribution on [0, 10,000]. Insurance has a deductible of 1000 and 80% coinsurance. The coinsurance is applied after the deductible, so that a positive payment is made on any loss above 1000.

Calculate the variance of the amount paid per loss.

54.26. Losses follow a two-parameter Pareto distribution with parameters $\alpha = 3$ and $\theta = 1000$. An insurance coverage has an ordinary deductible of 1500.

Calculate the variance of the payment per loss on the coverage.

54.27. [C-S07:13] The loss severity random variable $X$ follows the exponential distribution with mean 10,000.

Determine the coefficient of variation of the excess loss variable $Y = \max(X - 30000, 0)$.

(A) 1.0

(B) 3.0

(C) 6.3

(D) 9.0

(E) 39.2

54.28. For losses $X$, you are given

|  x | 800 | 1000 | 1250 | 4000 | 5000 | 6250  |
| --- | --- | --- | --- | --- | --- | --- |
|  E[X ∧ x] | 300 | 380 | 440 | 792 | 828 | 900  |

Inflation of 25% affects these losses.

Calculate the expected payment per loss after inflation on a coverage with a 1000 ordinary deductible and a 5000 maximum covered loss.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1055 -->

EXERCISES FOR LESSON 54
1033

54.29. [M-F06:20] For a special investment product, you are given:

i) All deposits are credited with 75% of the annual equity index return, subject to a minimum guaranteed crediting rate of 3%.

ii) The annual equity index return is normally distributed with a mean of 8% and a standard deviation of 16%.

iii) For a random variable X which has a normal distribution with mean μ and standard deviation σ, you are given the following limited expected values:

|  E[X ∧ 3%]  |   |   |
| --- | --- | --- |
|   | μ = 6% | μ = 8%  |
|  σ = 12% | -0.43% | 0.31%  |
|  σ = 16% | -1.99% | -1.19%  |
|  E[X ∧ 4%]  |   |   |
| --- | --- | --- |
|   | μ = 6% | μ = 8%  |
|  σ = 12% | 0.15% | 0.95%  |
|  σ = 16% | -1.43% | -0.58%  |

Calculate the expected annual crediting rate.

(A) 8.9%

(B) 9.4%

(C) 10.7%

(D) 11.0%

(E) 11.6%

54.30. You are given the following information for loss sizes:

|  Range | Probability of range | Mean of losses in this range | Variance of losses in this range  |
| --- | --- | --- | --- |
|  (0, 10) | 0.5 | 4 | 10  |
|  [10, 20) | 0.4 | 12 | 10  |
|  [20, ∞) | 0.1 | 35 | 25  |

Let X be the loss size random variable.

Calculate Var(X ∧ 20).

(A) Less than 34
(B) At least 34, but less than 36
(C) At least 36, but less than 38
(D) At least 38, but less than 40
(E) At least 40

# Solutions

54.1. Truncation means that claims are observed only if they're in the untruncated range. In other words, the first bullet is saying

$$
\Pr (X > 3000 \mid X \leq 10,000) = 0.3
$$

Combining the first two bullets,

$$
0.7 = \frac{\Pr(X \leq 3000)}{0.98}
$$

$$
\Pr (X \leq 3000) = 0.686
$$

$$
\Pr (X > 3000) = \boxed{0.314} \quad (\mathbf{C})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1056 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

54.2. Note that we are being asked for the average size of the total claim, including the amount below 10,000, not just the amount between 10,000 and 100,000. We can do this calculation from first principles: calculate the partial expectation of claim size given that it is between 10,000 and 100,000, then divide by the probability that a claim is in this range. The partial expectation is

$$
\int_{10,000}^{100,000} x \left(\frac{3}{1000}\right) \left(\frac{x}{1000}\right)^{-4} \mathrm{d}x = 3(1000^3) \int_{10,000}^{100,000} x^{-3} \mathrm{d}x = \frac{3}{2}(1000^3) \left(\frac{1}{10,000^2} - \frac{1}{100,000^2}\right) = 14.85
$$

The probability that a claim is in the range [10,000, 100,000] is

$$
F(10,000) = 1 - \left(\frac{1000}{10,000}\right)^3 = 0.999
$$

$$
F(100,000) = 1 - \left(\frac{1000}{100,000}\right)^3 = 0.999999
$$

$$
F(100,000) - F(10,000) = 0.000999
$$

So the answer is

$$
\frac{14.85}{0.000999} = \boxed{14,864.86} \quad (\mathbf{A})
$$

54.3. This is a Pareto distribution with $\alpha = 2$, $\theta = 1000$. We must calculate

$$
\mathbf{E}[X \wedge 10,000] - \mathbf{E}[X \wedge 1000]
$$

We'll use the tables in the appendix.

$$
\mathbf{E}[X \wedge 1000] = 1000 \left(1 - \frac{1000}{2000}\right) = 500
$$

$$
\mathbf{E}[X \wedge 10,000] = 1000 \left(1 - \frac{1000}{11000}\right) = \frac{10,000}{11}
$$

$$
\mathbf{E}[X] = 1000
$$

The answer is $\frac{10,000/11 - 500}{1000} = \boxed{0.4091}$. (E)

54.4. Did you notice that the deductible is a franchise deductible? The insurer pays the entire loss if it is above 1000. If the loss is 100,000, the insurer pays 100,000. If the loss is greater than 100,000, the payment is capped at 100,000 by the policy limit. Hence we are interested in $\mathbf{E}[X \wedge 100,000]$.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 100,000] = \exp \left(6.9078 + \frac{2.6283^2}{2}\right) \Phi \left(\frac{\ln 100,000 - 6.9078 - 2.6283^2}{2.6283}\right) + \\
100,000 \left(1 - \Phi \left(\frac{\ln 100,000 - 6.9078}{2.6283}\right)\right) \\
= 31,627\Phi(-0.88) + 100,000(1 - \Phi(1.75)) \\
= 31,627(0.1894) + 100,000(1 - 0.9599) = 10,000 \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[X \wedge 1000] = \exp \left(6.9078 + \frac{2.6283^2}{2}\right) \Phi \left(\frac{\ln 1000 - 6.9078 - 2.6283^2}{2.6283}\right) + \\
1000 \left(1 - \Phi \left(\frac{\ln 1000 - 6.9078}{2.6283}\right)\right) \\
= 31,627\Phi(-2.63) + 1000(1 - \Phi(0)) \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1057 -->

EXERCISE SOLUTIONS FOR LESSON 54
1035

$$
\begin{array}{l}
= 31,627(0.0043) + 500 = 636 \\
F(1000) = \Phi(0) = 0.5 \\
\end{array}
$$

The average payment per paid claim for an ordinary deductible would be

$$
\text{Average per claim} = \frac{10,000 - 636}{1 - F(1000)} = 18,728
$$

For a franchise deductible, each paid claim gets 1000 more. The answer is 19,728.

54.5. Let $X$ be loss size. Let $Y^{L}$ be the payment per loss. Notice that a payment of 60 means that the loss at least is $60/0.8 = 75$ above the deductible, or 95. So $\mathbf{E}[Y^L] = 0.8\big(\mathbf{E}[X \wedge 95] - \mathbf{E}[X \wedge 20]\big)$. It is easiest to calculate this using equation 50.3.

$$
\begin{array}{l}
\mathbf{E}[Y^L] = 0.8 \int_{20}^{95} (1 - F(x)) \, dx \\
= 0.8 \int_{20}^{95} (1 - (x/100)^2) \, dx \\
= 0.8 \left(75 - \frac{95^3 - 20^3}{3(100^2)}\right) \\
= 0.8(75 - 28.3125) = 0.8(46.6875) = 37.35 \\
\end{array}
$$

Let $Y^P$ be the payment per payment. This is $Y^L / (1 - F(20))$, and $F(20) = (20/100)^2 = 0.04$, so $\mathbf{E}[Y^P] = \frac{37.35}{1 - 0.04} = 38.90625$. (B)

54.6. The original insurance has expected value $\mathbf{E}[X] - \mathbf{E}[X \wedge 2]$.

$$
\mathbf{E}[X \wedge 2] = p_1 + 2(1 - p_0 - p_1) = 3e^{-3} + 2(1 - e^{-3} - 3e^{-3}) = 2 - 5e^{-3}
$$

So the original insurance has expected value $3 - (2 - 5e^{-3}) = 1 + 5e^{-3}$. The replacement has expected value $3\alpha$, so $\alpha = \frac{1 + 5e^{-3}}{3} = 0.41631$. (E)

54.7. The average amount paid per loss is $80\%$ of the average amount by which a loss exceeds 1250. Before multiplying by $80\%$, the expected payment per loss is

$$
\mathbf{E}[X] - \mathbf{E}[X \wedge 1250]
$$

By equation (50.8), this is equal to

$$
e(1250)\left(1 - F(1250)\right)
$$

Now multiply this by 0.8 and equate to 2500.

$$
2500 = 0.8e(1250)\left(1 - F(1250)\right) \tag{*}
$$

For our two-parameter Pareto, by equation (50.10),

$$
e(1250) = \frac{\theta + 1250}{\alpha - 1} = \theta + 1250
$$

and from the tables

$$
1 - F(1250) = \left(\frac{\theta}{\theta + 1250}\right)^\alpha = \left(\frac{\theta}{\theta + 1250}\right)^2
$$

Substituting these expressions into $(*)$, and dividing both sides by 0.8,

$$
3125 = (\theta + 1250)\left(\frac{\theta}{\theta + 1250}\right)^2
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1058 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

$$
\theta^ {2} - 3 1 2 5 \theta - (3 1 2 5) (1 2 5 0) = 0
$$

$$
\theta = \frac {3 1 2 5 + \sqrt {3 1 2 5 ^ {2} + 4 (3 , 9 0 6 , 2 5 0)}}{2} = 4 0 8 1. 9 5 5 5
$$

$$
\mathbf {E} [ X ] = \frac {\theta}{\alpha - 1} = \boxed {4 0 8 1. 9 5 5 5}
$$

54.8. The average amount payment per paid claim is  $80\%$  of the mean excess loss at 1250. As we mentioned in the previous solution, for our Pareto,  $e(1250) = \theta + 1250$ .

$$
2 5 0 0 = 0. 8 e (1 2 5 0) = 0. 8 (\theta + 1 2 5 0)
$$

$$
0. 8 \theta = 1 5 0 0
$$

$$
\theta = 1 8 7 5
$$

$$
\mathbf {E} [ X ] = \frac {\theta}{\alpha - 1} = \boxed {1 8 7 5}
$$

54.9. We can apply the  $80\%$  factor after calculating  $\mathbf{E}\big[(Y - 10)_+\big]$ . To calculate  $\mathbf{E}\big[(Y - 10)_+\big]$ , while equation (50.2) could be used, it's easier to use equation (50.3). First we calculate  $F(y)$ .

$$
\begin{array}{l} F (y) = \int_ {0} ^ {y} 0. 0 2 \left(1 - \frac {u}{1 0 0}\right) d u \\ = - \left. \left(1 - \frac {u}{1 0 0}\right) ^ {2} \right| _ {0} ^ {y} \\ = 1 - \left(1 - \frac {y}{1 0 0}\right) ^ {2} \\ \end{array}
$$

$$
S (y) = \left(1 - \frac {y}{1 0 0}\right) ^ {2}
$$

$$
\begin{array}{l} \mathbf {E} \left[ (Y - 1 0) _ {+} \right] = \int_ {1 0} ^ {1 0 0} \left(1 - \frac {y}{1 0 0}\right) ^ {2} d y \\ = - \frac {1 0 0}{3} \left(1 - \frac {y}{1 0 0}\right) ^ {3} \Bigg | _ {1 0} ^ {1 0 0} \\ = \left(\frac {1 0 0}{3}\right) (0. 9 ^ {3}) = 2 4. 3 \\ \end{array}
$$

$$
\mathbf {E} [ Z ] = 0. 8 \mathbf {E} \left[ (Y - 1 0) _ {+} \right] = (0. 8) (2 4. 3) = \boxed {1 9. 4 4} \tag {B}
$$

54.10. Average claim payment per loss is  $0.75\{\mathbf{E}[X \wedge 20,000] - \mathbf{E}[X \wedge 500]\}$ .

$$
\mathbf {E} [ X \wedge 2 0, 0 0 0 ] = \frac {2 0 0 0}{- 0 . 5} \left(1 - \left(\frac {2 0 0 0}{2 2 , 0 0 0}\right) ^ {- 0. 5}\right) = 9 2 6 6. 5 0
$$

$$
\mathbf {E} [ X \wedge 5 0 0 ] = \frac {2 0 0 0}{- 0 . 5} \left(1 - \left(\frac {2 0 0 0}{2 5 0 0}\right) ^ {- 0. 5}\right) = 4 7 2. 1 4
$$

We must divide average claim payment per loss by  $1 - F(500) = \left(\frac{2000}{2500}\right)^{0.5} = 0.8944$  to get claim payment per claim. Average claim payment is  $0.75(9266.50 - 472.14) / 0.8944 = \boxed{7374.30}$ .

54.11. Did you understand (ii) properly? Statement (ii) does not say that the insurance covers  $100\%$  of the loss for losses above 10,000. It says that insurance pays  $100\%$  of the amount of the loss above 10,000. For a loss of 11,000, the company would pay  $80\%$  of the first 10,000 and  $100\%$  of the next 1000, resulting in a payment of 9000, not 11,000.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1059 -->

EXERCISE SOLUTIONS FOR LESSON 54
1037

If the loss variable is $X$, the payment per loss variable $X^L$ is equal to $X - 0.2(X \wedge 10,000)$, since $20\%$ of the loss below 10,000 is deducted from the loss. For a single-parameter Pareto, the formulas for $\mathbf{E}[X]$ and $\mathbf{E}[X \wedge d]$ are

$$
\mathbf {E} [ X ] = \frac {\alpha \theta}{\alpha - 1}
$$

$$
\mathbf {E} [ X \wedge d ] = \mathbf {E} [ X ] - \frac {\theta^ {\alpha}}{(\alpha - 1) d ^ {\alpha - 1}}
$$

Therefore

$$
\mathbf {E} [ X ] = \frac {(4) (5 0 0 0)}{3} = \frac {2 0 , 0 0 0}{3}
$$

$$
\mathbf {E} [ X \wedge 1 0, 0 0 0 ] = \frac {2 0 , 0 0 0}{3} - \frac {5 0 0 0 ^ {4}}{3 (1 0 , 0 0 0) ^ {3}} = \frac {1 9 , 3 7 5}{3}
$$

$$
\mathbf {E} \left[ X ^ {L} \right] = \frac {2 0 , 0 0 0}{3} - \frac {0 . 2 (1 9 , 3 7 5)}{3} = \boxed {5 3 7 5}
$$

54.12. The question asks for the expected value of the payment random variable $P$, or the expected payment per payment. That is

$$
\mathbf {E} [ P ] = \frac {\mathbf {E} [ X \wedge 2 5 , 0 0 0 ] - \mathbf {E} [ X \wedge 5 , 0 0 0 ]}{1 - F (5 , 0 0 0)}
$$

When $X$ has a uniform distribution on $[0, \theta]$, the limited expected value at $u$ can be calculated as a weighted average: the probability of $X \leq u$ times $u/2$ plus the probability of $X > u$ time $u$:

$$
\mathbf {E} [ X \wedge u ] = \frac {u}{\theta} \left(\frac {u}{2}\right) + \left(1 - \frac {u}{\theta}\right) (u)
$$

Applying this formula,

$$
\mathbf {E} [ X \wedge 2 5, 0 0 0 ] = 0. 5 (1 2, 5 0 0) + 0. 5 (2 5, 0 0 0) = 1 8, 7 5 0
$$

$$
\mathbf {E} [ X \wedge 5, 0 0 0 ] = 0. 1 (2, 5 0 0) + 0. 9 (5, 0 0 0) = 4, 7 5 0
$$

The denominator is $1 - F(5,000) = 0.9$. Therefore, the expected payment per payment is

$$
\mathbf {E} [ P ] = \frac {1 8 , 7 5 0 - 4 , 7 5 0}{1 - 0 . 1} = \boxed {1 5 5 5 5} \frac {5}{9} \quad (\mathbf {B})
$$

54.13. The payment per loss is $X \wedge 1000 - X \wedge 100 + 100I_{100}$, where $I_{100}$ where $I_{100}$ is the indicator variable for whether the claim is greater than 100. The payment per payment is the payment per loss divided by $S(100)$. So we compute

$$
\frac {\mathbf {E} [ X \wedge 1 0 0 0 ] - \mathbf {E} [ X \wedge 1 0 0 ]}{S (1 0 0)} + 1 0 0 = \frac {3 0 0 - 7 5}{1 - 0 . 6} + 1 0 0 = \boxed {6 6 2. 5}
$$

54.14. In 2000, we need $\mathbf{E}[X\wedge 22] - \mathbf{E}[X\wedge 11]$. In 2001, we need

$$
\mathbf {E} [ 1. 1 X \wedge 2 2 ] - \mathbf {E} [ 1. 1 X \wedge 1 1 ] = 1. 1 (\mathbf {E} [ X \wedge 2 0 ] - \mathbf {E} [ X \wedge 1 0 ])
$$

We therefore proceed to calculate the four limited expected values.

$$
\mathbf {E} [ X \wedge 2 2 ] = - 0. 0 2 5 (2 2 ^ {2}) + 1. 4 7 5 (2 2) - 2. 2 5 = 1 8. 1
$$

$$
\mathbf {E} [ X \wedge 1 1 ] = - 0. 0 2 5 (1 1 ^ {2}) + 1. 4 7 5 (1 1) - 2. 2 5 = 1 0. 9 5
$$

$$
\mathbf {E} [ X \wedge 2 0 ] = - 0. 0 2 5 (2 0 ^ {2}) + 1. 4 7 5 (2 0) - 2. 2 5 = 1 7. 2 5
$$

$$
\mathbf {E} [ X \wedge 1 0 ] = - 0. 0 2 5 (1 0 ^ {2}) + 1. 4 7 5 (1 0) - 2. 2 5 = 1 0
$$

The ratio is

$$
\frac {1 . 1 (\mathbf {E} [ X \wedge 2 0 ] - \mathbf {E} [ X \wedge 1 0 ])}{\mathbf {E} [ X \wedge 2 2 ] - \mathbf {E} [ X \wedge 1 1 ]} = \frac {1 . 1 (1 7 . 2 5 - 1 0)}{1 8 . 1 - 1 0 . 9 5} = \boxed {1. 1 1 5 3 8 5} \quad (\mathbf {D})
$$

The calculations can be shortened a bit by leaving out $-2.25$ from each calculation, since it's a constant.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1060 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

![img-1.jpeg](_assets/Lesson 54 - Other Topics in Severity Coverage Modifications/p1060-i0-img-1.jpeg)
Figure 54.1: Plan payments as a function of loss in exercise 54.16

54.15.  $\theta$  for this exponential is 5000.

$$
\begin{array}{l} \mathbf {E} [ X \wedge 2 5, 0 0 0 ] - \mathbf {E} [ X \wedge 5 0 0 ] = 5 0 0 0 \left(\left(1 - e ^ {- 5}\right) - \left(1 - e ^ {- 0. 1}\right)\right) \\ = 4 4 9 0 \\ 5 0 0 0 - 4 4 9 0 = \boxed {5 1 0} \quad (\mathbf {C}) \\ \end{array}
$$

54.16. The four components (i)-(iv) of the formula have the following expected plan payments:

(i) Insured pays  $100\%$  of the costs up to 250: 0 (The plan pays nothing for these losses.)
(ii) Insured pays  $25\%$  of the costs between 250 and 2250:  $0.75(\mathbf{E}[X \wedge 2250] - \mathbf{E}[X \wedge 250])$ .
(iii) Insured pays  $100\%$  of the costs between 2250 and  $u$ , where  $u$  is the loss for which the payment is 3600: 0.
(iv) Insured pays  $5\%$  of the excess over  $u$ :  $0.95(\mathbf{E}[X] - \mathbf{E}[X \wedge u])$ .

Let's determine  $u$ .  $u$  is clearly above 2250. For a loss of 2250, the insured pays  $250 + 0.25(2250 - 250) = 750$ . The insured then pays  $100\%$  until the loss is 3600, so the insured's payment for a loss  $u \geq x \geq 2250$  is  $750 + 100\% (x - 2250) = x - 1500$ , and the payment is 3600 when  $x - 1500 = 3600$ , or  $x = 5100$ , so we conclude  $u = 5100$ .

A graph of plan payments as a function of loss is shown in Figure 54.1.

Combining the four components of expected plan payments, we have

$$
0. 7 5 \left(\mathbf {E} [ X \wedge 2 2 5 0 ] - \mathbf {E} [ X \wedge 2 5 0 ]\right) + 0. 9 5 \left(\mathbf {E} [ X ] - \mathbf {E} [ X \wedge 5 1 0 0 ]\right)
$$

Let's calculate the needed limited and unlimited expected values.

$$
\mathbf {E} [ X ] = 2 0 0 0
$$

$$
\mathbf {E} [ X \wedge 2 5 0 ] = 2 0 0 0 \left(1 - \frac {2 0 0 0}{2 2 5 0}\right) = 2 2 2. 2 2
$$

$$
\mathbf {E} [ X \wedge 2 2 5 0 ] = 2 0 0 0 \left(1 - \frac {2 0 0 0}{4 2 5 0}\right) = 1 0 5 8. 8 2
$$

$$
\mathbf {E} [ X \wedge 5 1 0 0 ] = 2 0 0 0 \left(1 - \frac {2 0 0 0}{7 1 0 0}\right) = 1 4 3 6. 6 2
$$

The insurance pays

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1061 -->

EXERCISE SOLUTIONS FOR LESSON 54
1039

$$
\begin{array}{l}
0.75 \left(\mathbf{E}[X \wedge 2250] - \mathbf{E}[X \wedge 250]\right) + 0.95 \left(\mathbf{E}[X] - \mathbf{E}[X \wedge 5100]\right) \\
= 0.75(1058.82 - 222.22) + 0.95(2000 - 1436.62) = \boxed{1162.66} \tag{C}
\end{array}
$$

54.17. The $90^{\text{th}}$ percentile of the Pareto for the ground-up losses may be read off the tables $(\mathrm{VaR}_{0.9}(X))$, or may be calculated; it is the $x$ determined from:

$$
\begin{array}{l}
\left(\frac{500}{500 + x}\right)^2 = 1 - 0.9 = 0.1 \\
\frac{500}{500 + x} = \sqrt{0.1} \\
500 + x = \frac{500}{\sqrt{0.1}} = 1581.14 \\
x = 1081.14
\end{array}
$$

We need the partial expectation of payments for losses above 1081.14. The partial expectation of the amount of a payment for the loss above 1081.14, given that the loss is greater than 1081.14 is

$$
0.8 \left(\mathbf{E}[X \wedge 2250] - \mathbf{E}[X \wedge 1081.14]\right) + 0.95 \left(\mathbf{E}[X] - \mathbf{E}[X \wedge 2250]\right)
$$

We compute the needed limited expected values.

$$
\mathbf{E}[X] = 500
$$

$$
\mathbf{E}[X \wedge 1081.14] = 500 \left(1 - \frac{500}{1581.14}\right) = 341.89
$$

$$
\mathbf{E}[X \wedge 2250] = 500 \left(1 - \frac{500}{2750}\right) = 409.09
$$

so the partial expectation of the amount above 1081.14 is $0.8(409.09 - 341.89) + 0.95(500 - 409.09) = 140.1245$. Dividing by $1 - p = 0.1$, the conditional expectation of the payment given that a loss is greater than 1081.14 is 1401.245. In addition, the insurer pays $0.8(1081.14 - 250) = 664.91$ on each loss above 1081.14. Therefore, the Tail-Value-at-Risk of annual payments is $1401.245 + 664.91 = \boxed{2066.16}$.

54.18. After inflation, $\theta$ goes to $3000(1.06^4) = 3787.43$. Then

$$
\mathbf{E}[X] = \frac{3787.43}{3} = 1262.48
$$

$$
\mathbf{E}[X \wedge 3000] = 1262.48 \left(1 - \left(\frac{3787.43}{6787.43}\right)^3\right) = 1043.13
$$

$$
\mathbf{E}[X \wedge 500] = 1262.48 \left(1 - \left(\frac{3787.43}{4287.43}\right)^3\right) = 392.19
$$

$$
\mathbf{E}[X \wedge 3000] - \mathbf{E}[X \wedge 500] = 1043.13 - 392.19 = 650.94
$$

The difference is $1262.48 - 650.94 = \boxed{611.53}$. (D)

54.19. The policy limit is the most that will be paid. To pay 500,000, $\frac{500,000}{0.8} + 5000 = 630,000$ of covered claims are needed, so the answer is (C).

54.20. In the first year, the payment per loss is

$$
\mathbf{E}[X \wedge 5000] = 2000 \left(1 - \frac{2000}{7000}\right) = 1428.57
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1062 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

In the second year, the new $\theta$ is $1.04(2000) = 2080$ and the payment per loss, considering $80\%$ coinsurance, is

$$
0.8(\mathbf{E}[X \wedge 5000] - \mathbf{E}[X \wedge 100]) = 0.8(2080)\left(\frac{2080}{2180} - \frac{2080}{7080}\right) = 1098.81
$$

The ratio is $1098.81 / 1428.57 = 0.7692$. The decrease is $1 - 0.7692 = \boxed{0.2308}$. (B)

54.21. The payment per payment for a franchise deductible is the deductible (500) plus the payment per payment for an ordinary deductible, so we will subtract 500 and equate the payment per payment to 2000.

$$
\begin{array}{l}
\frac{\mathbf{E}(X \wedge 10,000) - \mathbf{E}(X \wedge 500)}{1 - F(500)} = 2000 \\
\theta \left(\frac{10,000}{10,000 + \theta} - \frac{500}{500 + \theta}\right) \left(\frac{(\theta + 500)^2}{\theta^2}\right) = 2000 \\
(500 + \theta)^2 \left(\frac{10,000}{10,000 + \theta} - \frac{500}{500 + \theta}\right) = 2000\theta \\
(500 + \theta)(10,000(500 + \theta) - 500(10,000 + \theta)) = 2000\theta(10,000 + \theta) \\
(500 + \theta)(10,000\theta - 500\theta) = 2000\theta(10,000 + \theta) \\
9500\theta(500 + \theta) = 2000\theta(10,000 + \theta) \\
95(500 + \theta) = 20(10,000 + \theta) \\
75\theta = 200,000 - 500(95) = 152,500 \\
\theta = \boxed{2033\frac{1}{3}}
\end{array}
$$

54.22. It's strange that this question is easier than the similar one from the previous exam (the next question).

Expected amount per payment is expected amount per loss divided by the probability of a payment, so from (ii) and (iii), the probability of a payment on policy A is

$$
10,000 = \frac{6,500}{\Pr(X > 5000)}
$$

$$
\Pr(X > 5000) = \frac{6,500}{10,000} = \boxed{0.65} \quad \text{(E)}
$$

$X > 5000$ and policy B paying exactly 5000 are equivalent.

54.23. From the previous question's solution, we know that $\operatorname{Pr}(X > 5000) = 0.65$.

Since policy A and policy B cover the entire loss, their expected payments per loss must add up to 11,100. Since the expected payment per loss under policy A is 6,500, the expected payment per loss under policy B is $11,100 - 6,500 = 4,600$. Let $x$ be the payment per loss given that the loss is less than 5000. By double expectation,

$$
\Pr(X \leq 5000)x + \Pr(X > 5000)(5000) = 4600
$$

Then

$$
\begin{array}{l}
0.35x + 0.65(5000) = 4600 \\
x = \frac{1350}{0.35} = \boxed{3857\frac{1}{7}} \quad \text{(D)}
\end{array}
$$

54.24. For provision (iii), since Michael pays 1000 under (i) and $0.2(5000) = 1000$ under (ii), he pays the next 8000, and $10\%$ above 14,000 under (iv). Thus we need

$$
0.8(\mathbf{E}[X \wedge 6000] - \mathbf{E}[X \wedge 1000]) + 0.9(\mathbf{E}[X] - \mathbf{E}[X \wedge 14,000])
$$

For the given parameters, $\mathbf{E}[X \wedge d] = 5000\left(\frac{d}{5000 + d}\right)$. So the expected annual insurance reimbursement is

$$
(5000)(0.8)\left(\frac{6,000}{11,000} - \frac{1000}{6000}\right) + (5000)(0.9)\left(1 - \frac{14,000}{19,000}\right) = 5000(0.30303) + 5000(0.23684) = \boxed{2699} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1063 -->

EXERCISE SOLUTIONS FOR LESSON 54
1041

54.25. Let $X$ be the loss, $Y$ the payment, and $Z$ the payment before coinsurance. Since the payment is $Y = 0.8Z$, its variance is $\operatorname{Var}(Y) = 0.8^2\operatorname{Var}(Z)$. The straightforward way of doing this problem is calculating first and second moments of $Z$. Since $X$ is uniform on $[0, 10,000]$, $Z$ is a mixture of a variable which is the constant 0 with weight 0.1 and uniform on $[0,9000]$ with weight 0.9. The probability that a loss leads to a payment is 0.9, and the average payment given that a payment is made is the midpoint of the range or 4500. Therefore the mean is

$$
\mathbf{E}[Z] = 0.1(0) + 0.9(4500) = 4050
$$

The second moment of a uniform random variable on $[0, x]$ is $x^2/3$, so the second moment of the mixture is

$$
\mathbf{E}[Z^2] = 0.1(0^2) + 0.9\left(\frac{9000^2}{3}\right) = 24,300,000
$$

Then $\operatorname{Var}(Z) = 24,300,000 - 4050^2 = 7,897,500$ and $\operatorname{Var}(Y) = 0.8^2(7,897,500) = \boxed{5,054,400}$.

An alternative is to use the conditional variance formula (formula (4.1) on page 62). Let $I$ be the indicator variable on whether the loss is greater than 1000 or not. Then $Z \mid X < 1000 = 0$, and $Z \mid X > 1000$ is a uniform random variable on $(0,9000)$ with mean 4500 and variance $9000^2/12$. So

$$
\operatorname{Var}(Z) = \mathbf{E}\left[\operatorname{Var}(Z \mid I)\right] + \operatorname{Var}\left(\mathbf{E}[Z \mid I]\right)
$$

and $\operatorname{Var}(Z \mid I)$ is Bernoulli with value 0 or $9000^2/12$, so

$$
\mathbf{E}\left[\operatorname{Var}(Z \mid I)\right] = 0.1(0) + 0.9\left(\frac{9000^2}{12}\right) = 6,075,000
$$

while $\mathbf{E}[Z \mid I]$ is either 0 or 4500, so using the Bernoulli variance formula,

$$
\operatorname{Var}\left(\mathbf{E}[Z \mid I]\right) = 4500^2(0.9)(0.1) = 1,822,500
$$

The answer is therefore

$$
0.8^2(6,075,000 + 1,822,500) = \boxed{5,054,400}
$$

54.26. We mentioned on page 949 that $\mathbf{E}[(X - d)_+ \mid X > d]$ has a Pareto distribution with parameters $\alpha$ and $\theta + d$. Here, that means the parameters are $\alpha = 3$ and $\theta = 1000 + 1500 = 2500$.

Let $X$ be the random variable for loss, $Y^L$ the random variable for payment per loss, and $p = \operatorname{Pr}(X > 1500)$ the probability of a loss above the deductible. The expected payment per loss is a mixture of 0 with weight $1 - p$ and a Pareto with weight $p$. The Pareto for payment per payment, which we'll call $\gamma^P$, has parameters $\alpha = 3$ and $\theta = 2500$.

The probability of a loss above the deductible is $p = \left(\frac{\theta}{\theta + d}\right)^{\alpha} = (1000 / 2500)^3 = 0.064$. The expected value of $Y^L$ is

$$
\mathbf{E}[Y^L] = p \mathbf{E}[Y^P] = p\left(\frac{2500}{3 - 1}\right) = 0.064(1250) = 80
$$

The second moment of $Y^L$ is

$$
\mathbf{E}\left[(Y^L)^2\right] = p \mathbf{E}\left[(Y^P)^2\right] = 0.064\left(\frac{2(2500^2)}{(2)(1)}\right) = 400,000
$$

The variance of $Y^L$ is

$$
\operatorname{Var}(Y^L) = 400,000 - 80^2 = \boxed{393,600}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1064 -->

54. OTHER TOPICS IN SEVERITY COVERAGE MODIFICATIONS

54.27. The coefficient of variation is scale-free, so let's make the exponential have mean 1 and make the deductible 3.

Let $p$ be $\operatorname{Pr}(X > 3) = e^{-3}$. Then $Y$ is a mixture of 0, weight $1 - p$, and an exponential with mean 1, weight $p$. The mean is

$$
\mathbf{E}[Y] = p
$$

and the second moment is

$$
\mathbf{E}[Y^2] = p(2)
$$

The coefficient of variation is the square root of variance over the mean, or

$$
\frac{\sqrt{2p - p^2}}{p} = \frac{\sqrt{2e^{-3} - e^{-6}}}{e^{-3}} = \boxed{6.2587} \quad \text{(C)}
$$

54.28. If $X'$ is the inflated loss, then $X' = 1.25X$, and the payment per loss is

$$
\begin{array}{l}
\mathbf{E}[X' \wedge 5000] - \mathbf{E}[X' \wedge 1000] = \mathbf{E}[1.25X \wedge 5000] - \mathbf{E}[1.25X \wedge 1000] \\
= 1.25 \mathbf{E}[X \wedge 4000] - 1.25 \mathbf{E}[X \wedge 800] = 1.25(792 - 300) = \boxed{615}
\end{array}
$$

54.29. The minimum crediting rate is effective when the equity index is below $4\%$. Let $X$ be the equity index. We need $0.75\max(X, 0.04)$, which we translate into wedges as follows:

$$
\max(X, 0.04) = X + \max(0, 0.04 - X) = X + 0.04 - \min(0.04, X) = X + 0.04 - X \wedge 0.04
$$

$X$ has mean $8\%$ and standard deviation $16\%$, so we use the entry $\mathbf{E}[X \wedge 4\%] = -0.58\%$ from the tables and get

$$
\mathbf{E}[\max(X, 0.04)] = 0.08 + 0.04 - (-0.0058) = 0.1258
$$

and $0.75(0.1258) = \boxed{0.09435}$. (B)

The official solution sets $Y = 0.75X$ and calculates $\max(Y, 0.03)$. $Y$ has mean $6\%$ and standard deviation $12\%$, so $\mathbf{E}[Y \wedge 3\%]$ can be looked up in the table, and (not surprisingly) is $0.75\ \mathbf{E}[X \wedge 4\%]$, so the solution is equivalent.

54.30. One way to compute the variance is to use conditional variance, conditioning on the range.

The mean payment on claims higher than 20 is 20 and the variance is 0.

$$
\begin{array}{l}
\mathbf{E}\left[\operatorname{Var}(X \mid I)\right] = 0.5(10) + 0.4(10) + 0.1(0) = 9 \\
\mathbf{E}\left[\mathbf{E}[X \mid I]\right] = 0.5(4) + 0.4(12) + 0.1(20) = 8.8 \\
\mathbf{E}\left[\mathbf{E}[X \mid I]^2\right] = 0.5(4^2) + 0.4(12^2) + 0.1(20^2) = 105.6 \\
\operatorname{Var}\left\{\mathbf{E}[X \mid I]\right\} = 105.6 - 8.8^2 = 28.16 \\
\operatorname{Var}(X) = 9 + 28.16 = \boxed{37.16} \quad \text{(C)}
\end{array}
$$

An alternative is to calculate first and second moments. The mean is 8.8, as calculated above. To calculate the second moment, calculate the second moment of each interval using the mean and variance of each interval:

$$
\begin{array}{l}
\mathbf{E}[(X \wedge 20)^2 \mid 0 < X < 10] = 4^2 + 10 = 26 \\
\mathbf{E}[(X \wedge 20)^2 \mid 10 \leq 10 < 20] = 12^2 + 10 = 154 \\
\mathbf{E}[(X \wedge 20)^2 \mid X \geq 20] = 400 \\
\mathbf{E}[(X \wedge 20)^2] = 0.5(26) + 0.4(154) + 0.1(400) = 114.6 \\
\operatorname{Var}(X \wedge 20) = 114.6 - 8.8^2 = \boxed{37.16}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1065 -->

QUIZ SOLUTIONS FOR LESSON 54
1043

# Quiz Solutions

54-1. Let $Y^{P}$ be the payment per payment random variable.

$$
\mathbf{E}[X \wedge 500] = 1000(1 - e^{-0.5}) = 393.47
$$

$$
\mathbf{E}[X \wedge 2500] = 1000(1 - e^{-2.5}) = 917.92
$$

$$
1 - F(500) = e^{-0.5} = 0.606531
$$

$$
\mathbf{E}[Y^{P}] = \frac{917.92 - 393.47}{0.606531} = \boxed{864.66}
$$

![img-2.jpeg](_assets/Lesson 54 - Other Topics in Severity Coverage Modifications/p1065-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1066 -->

^{}[]



<!-- page 1067 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION:
Who invented the LBD?

Answer: Coco Chanel

![img-3.jpeg](_assets/Lesson 54 - Other Topics in Severity Coverage Modifications/p1067-i0-img-3.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 1068 -->

^{}[]
