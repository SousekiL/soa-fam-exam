<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 50 Deductibles -->



<!-- page 967 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 50

## Deductibles

Reading: Loss Models Fifth Edition 3.1, 8.1–8.2

## 50.1 Ordinary and franchise deductibles

This lesson will discuss calculating expected payment per loss and payment per payment in the presence of a deductible.

Let's review two types of deductibles that we mentioned in Section 45.5.

A policy with an ordinary deductible of $d$ is one that pays the greater of 0 and $X - d$ for a loss of $X$. For example, a policy with an ordinary deductible of 500 pays nothing if a loss is 500 or less, and pays 200 for a loss of 700.

A policy with a franchise deductible of $d$ is one that pays nothing if the loss is no greater than $d$, and pays the full amount of the loss if it is greater than $d$. For example, a policy with a franchise deductible of 500 pays nothing if a loss is 500 or less, and pays 700 for a loss of 700.

Assume that a deductible is an ordinary deductible unless stated otherwise.

If a policy has a deductible, and the probability of a loss below the deductible is not zero, then not every loss is paid. Thus we must distinguish between payment per loss and payment per payment. The expected payment per loss is less than the expected payment per payment, since payments of 0 are averaged into the former but not into the latter.

## 50.2 Payment per loss with deductible

Let $X$ be the random variable for loss size. The random variable for the payment per loss with a deductible $d$ is $Y^{L} = (X - d)_{+}$. The symbol $(X - d)_{+}$ means the positive part of $X - d$: in other words, $\max(0, X - d)$.

It is usually easy enough to calculate probabilities for $Y^{L}$ by reasoning, but let's write out the distribution function of $Y^{L}$.

$$
F_{Y^{L}}(x) = \Pr(Y^{L} \leq x) = \Pr(X - d \leq x) = \Pr(X \leq x + d) = F_{X}(x + d) \tag{50.1}
$$

The expected value of $(X - d)_{+}$ can be obtained from the definition of expected value:

$$
\mathbb{E}[(X - d)_{+}] = \int_{d}^{\infty} (x - d)f(x) \, dx \tag{50.2}
$$

which roughly means that you take the probability of a loss being $x$ and multiply it by $x - d$, and sum up over all $x$. Higher moments can be calculated using powers of $x - d$ in the integral.

An alternative formula for the first moment, derived by integration by parts, is often easier to use:

$$
\mathbb{E}[(X - d)_{+}] = \int_{d}^{\infty} S(x) \, dx \tag{50.3}
$$

**EXAMPLE 50A** Loss amounts have a distribution whose density function is

$$
f(x) = \frac{4(100 - x)^{3}}{100^{4}} \quad 0 < x \leq 100
$$

An insurance coverage for these losses has an ordinary deductible of 20.

Calculate the expected insurance payment per loss.



<!-- page 968 -->

50. DEDUCTIBLES

SOLUTION: Using the definition of $\mathbf{E}[(X - 20)_+]$,

$$
\mathbf {E} [ (X - 2 0) _ {+} ] = \int_ {2 0} ^ {1 0 0} \frac {4 (x - 2 0) (1 0 0 - x) ^ {3} \mathrm {d} x}{1 0 0 ^ {4}}
$$

Let $u = 100 - x$.

$$
\begin{array}{l} \mathbf {E} [ (X - 2 0) _ {+} ] = \int_ {0} ^ {8 0} \frac {4 (8 0 - u) u ^ {3} \mathrm {d} u}{1 0 0 ^ {4}} \\ = \left. \frac {4}{1 0 0 ^ {4}} \left(2 0 u ^ {4} - \frac {u ^ {5}}{5}\right) \right| _ {0} ^ {8 0} \\ = \frac {4}{1 0 0 ^ {4}} \left(2 0 (8 0 ^ {4}) - \frac {8 0 ^ {5}}{5}\right) = \boxed {6. 5 5 3 6} \\ \end{array}
$$

Alternatively, using equation (50.3),

$$
\begin{array}{l} F (x) = \int_ {0} ^ {x} \frac {4 (1 0 0 - x) ^ {3} \mathrm {d} x}{1 0 0 ^ {4}} = 1 - \frac {(1 0 0 - x) ^ {4}}{1 0 0 ^ {4}} \\ \mathbf {E} [ (X - 2 0) _ {+} ] = \int_ {2 0} ^ {1 0 0} \left(\frac {(1 0 0 - x) ^ {4}}{1 0 0 ^ {4}}\right) d x \\ = - \left. \frac {(1 0 0 - x) ^ {5}}{5 (1 0 0 ^ {4})} \right| _ {2 0} ^ {1 0 0} \\ = \frac {8 0 ^ {5}}{5 (1 0 0 ^ {4})} = \boxed {6. 5 5 3 6} \\ \end{array}
$$

The expected payment for a franchise deductible is

$$
\mathbf {E} [ (X - d) _ {+} ] + d S (d)
$$

EXAMPLE 50B Loss amounts have a discrete distribution with the following probabilities:

|  Loss Amount | Probability  |
| --- | --- |
|  100 | 0.4  |
|  500 | 0.3  |
|  1000 | 0.2  |
|  2000 | 0.1  |

An insurance coverage for these losses has a franchise deductible of 500.

Calculate the expected insurance payment per loss.

SOLUTION: The coverage pays 1000 if the loss is 1000 and 2000 if the loss is 2000; otherwise it pays nothing since the loss is below the deductible. The expected payment is therefore $0.2(1000) + 0.1(2000) = \boxed{400}$.

The random variable $(X - d)_{+}$ is said to be shifted by $d$ and censored. Censored means that you have some, but incomplete, information about certain losses. In this case, you are aware of losses below $d$, but don't know the amounts of such losses.

If you combine a policy with ordinary deductible $d$ and a policy with policy limit $d$, the combination covers every loss entirely. In other words:

$$
\mathbf {E} [ X ] = \mathbf {E} [ X \wedge d ] + \mathbf {E} [ (X - d) _ {+} ] \tag {50.4}
$$

Thus for distributions in the tables, you can evaluate the expected payment per loss with a deductible by the formula

$$
\mathbf {E} [ (X - d) _ {+} ] = \mathbf {E} [ X ] - \mathbf {E} [ X \wedge d ]
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 969 -->

50.3. PAYMENT PER PAYMENT WITH DEDUCTIBLE

EXAMPLE 50C  Losses follow a two-parameter Pareto distribution with $\alpha = 2$, $\theta = 2000$.

Calculate the expected payment per loss on a coverage with ordinary deductible 500.

SOLUTION: For a Pareto with $\alpha > 1$,

$$
\mathbf{E}[X] - \mathbf{E}[X \wedge d] = \frac{\theta}{\alpha - 1} \left(\frac{\theta}{\theta + d}\right)^{\alpha - 1}
$$

In our case,

$$
\mathbf{E}[X] - \mathbf{E}[X \wedge 500] = 2000 \left(\frac{2000}{2500}\right) = \boxed{1600}
$$

□

# 50.3 Payment per payment with deductible

The random variable for payment per payment on an insurance with an ordinary deductible is the payment per loss random variable conditioned on $X > d$, or $Y^{P} = (X - d)_{+} \mid X > d$.

Let's write out the distribution function of $Y^{P}$. This random variable is conditioned on $X > d$ so it is not defined for $x \leq d$. For $x > d$,

$$
\begin{array}{l}
F_{Y^{P}}(x) = \Pr(Y^{P} \leq x) \\
= \Pr(X - d \leq x \mid X > d) \\
= \Pr(X \leq x + d \mid X > d) \\
= \frac{\Pr(d < X \leq x + d)}{\Pr(X > d)} \\
= \frac{F_{X}(x + d) - F_{X}(d)}{1 - F_{X}(d)} \tag{50.5}
\end{array}
$$

Notice the need to subtract $F_{X}(d)$ in the numerator, because of the joint condition $X > d$ and $X \leq x + d$. A common error made by students is to use $F_{X}(x + d) / (1 - F_{X}(d))$ and to forget to subtract $F_{X}(d)$.

The survival function doesn't have the extra term:

$$
S_{Y^{P}}(x) = \frac{S_{X}(x + d)}{S_{X}(d)} \tag{50.6}
$$

because the joint condition $X > d$ and $X > x + d$ reduces to $X > x + d$. For this reason, working with survival functions is often easier.

EXAMPLE 50D  Losses follow a single-parameter Pareto with $\alpha = 2$, $\theta = 400$.

$Y^{P}$ is the payment per payment random variable for a coverage with a deductible of 1000.

Calculate $\operatorname{Pr}(Y^{P} \leq 600)$.

SOLUTION: Let $X$ be the loss random variable. We'll use formula (50.5).

$$
F_{X}(1000) = 1 - \left(\frac{400}{1000}\right)^{2} = 0.84
$$

$$
F_{X}(1600) = 1 - \left(\frac{400}{1600}\right)^{2} = 0.9375
$$

$$
F_{Y^{P}}(600) = \frac{0.9375 - 0.84}{1 - 0.84} = \boxed{0.609375}
$$

□

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 970 -->

50. DEDUCTIBLES

The expected value of $Y^{P}$ is $\mathbf{E}[(X - d)_{+}] / S(d)$. It is called the mean excess loss and is denoted by $e_{X}(d)$. In life contingencies, it is called mean residual life or the complete life expectancy and is denoted by $\hat{e}_d$; the symbol without a circle on the $e$ has a somewhat different meaning.

Based on the definition, a formula for $e(d)$ is

$$
e(d) = \frac{\mathbf{E}[(X - d)_{+}]}{S(d)} \tag{50.7}
$$

Adapting formulas (50.2) and (50.3), the formulas for $e(d)$ are

$$
e(d) = \frac{\int_{d}^{\infty} (x - d)f(x)\,dx}{S(d)} \quad \text{or}
$$

$$
e(d) = \frac{\int_{d}^{\infty} S(x)\,dx}{S(d)}
$$

Higher moments of $Y^{P}$ can be calculated by raising $x - d$ to powers in the first integral.

Combining (50.4) and (50.7), we get

$$
\mathbf{E}[X] = \mathbf{E}[X \wedge d] + e(d)\left(1 - F(d)\right) \tag{50.8}
$$

The random variable $Y^{P}$ is said to be shifted by $d$ and truncated. Truncated means you have absolutely no information about losses in a certain range. Therefore, all your information is conditional—you know the existence of a loss only when it is above $d$, otherwise you know nothing.

EXAMPLE 50E (Same data as Example 50A) Loss amounts have a distribution whose density function is

$$
f(x) = \frac{4(100 - x)^3}{100^4} \quad 0 < x \leq 100
$$

An insurance coverage for these losses has an ordinary deductible of 20.

Calculate the expected insurance payment per payment.

SOLUTION: Above, we calculated the payment per loss as 6.5536. We also derived $S(x) = (100 - x)^4 / 100^4$. So $S(20) = 0.8^4$ and the expected payment per payment is $6.5536 / 0.8^4 = \boxed{16}$.

For a franchise deductible, the payment made is $d$ higher than the corresponding payment under an ordinary deductible, so the expected payment per payment is $e(d) + d$.

EXAMPLE 50F (Same data as Example 50B) Loss amounts have a discrete distribution with the following probabilities:

|  Loss Amount | Probability  |
| --- | --- |
|  100 | 0.4  |
|  500 | 0.3  |
|  1000 | 0.2  |
|  2000 | 0.1  |

An insurance coverage for these losses has a franchise deductible of 500.

Calculate the expected insurance payment per payment.

SOLUTION: First of all, $\mathbf{E}[(X - 500)_{+}] = 0.2(1000 - 500) + 0.1(2000 - 500) = 250$. Then $e(500) = 250 / 0.3 = 833\frac{1}{3}$, which would be the payment per payment under an ordinary deductible. The payment per payment under a franchise deductible is 500 higher, or $\boxed{1333\frac{1}{3}}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 971 -->

50.3. PAYMENT PER PAYMENT WITH DEDUCTIBLE

![img-0.jpeg](_assets/Lesson 50 - Deductibles/p971-i0-img-0.jpeg)

Quiz 50-1 Losses follow a distribution that is a mixture of two exponentials, with weight 0.75 on an exponential with mean 1000 and weight 0.25 on an exponential with mean 2000.

An insurance coverage has an ordinary deductible of 500.

Calculate the expected payment per payment on this coverage.

# Special cases

## Exponential

An exponential distribution has no memory. This means that $Y^{p}$ has the same distribution as $X$: it is exponential with mean $\theta$. Therefore

$$
e(d) = \theta \tag{50.9}
$$

EXAMPLE 50G Losses under an insurance coverage are exponentially distributed with mean 1000.

Calculate the expected payment per payment for an insurance coverage with franchise deductible 200.

SOLUTION: $e(200) = 1000$, so the answer is $e(d) + d = \boxed{1200}$.

## Uniform

If $X$ has a uniform distribution on $(0, \theta]$, then $(X - d)_{+} \mid X > d$ has a uniform distribution on $(0, \theta - d]$.

EXAMPLE 50H Losses under an insurance coverage follow a uniform distribution on (0, 1000].

Calculate the expected payment per payment for an insurance coverage with ordinary deductible 200.

SOLUTION: Payment per payment is uniformly distributed on $(0,800]$, so the answer is 400.

The same shortcut applies to any beta distribution with $a = 1$. If $X$ is beta with parameters $a = 1, b$, and $\theta$, then $(X - d)_{+} \mid X > d$ is beta with parameters $a = 1, b, \theta - d$. This generalization would help us with Example 50E. In that example, $a = 1, b = 4$, and $\theta = 100$. After the deductible, the revised $\theta$ parameter for the payment distribution is $\theta - d = 80$, and the expected payment per payment is $(\theta - d)a / (a + b) = 80 / 5 = \boxed{16}$.

## Pareto

If $X$ has a 2-parameter Pareto distribution with parameters $\alpha$ and $\theta$, then $(X - d)_{+} \mid X > d$ has a Pareto distribution with parameters $\alpha$ and $\theta + d$. This means that we can easily calculate the moments and percentiles of $(X - d)_{+} \mid X > d$. In particular, the mean is

$$
e(d) = \frac{\theta + d}{\alpha - 1} \quad \alpha > 1 \tag{50.10}
$$

You can easily write down a formula for the second moment and calculate the variance as well.

EXAMPLE 50I An insurance coverage has an ordinary deductible of 20. The loss distribution follows a two-parameter Pareto with $\alpha = 3$ and $\theta = 100$. Calculate

1. The average payment per payment.
2. The variance of positive payment amounts.
3. The probability that a nonzero payment is greater than 10.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 972 -->

50. DEDUCTIBLES

SOLUTION: The distribution of nonzero payments is two-parameter Pareto with $\alpha = 3$ and $\theta = 100 + 20 = 120$. Therefore, with $Y = (X - 20)_{+}|X > 20$

1. $e_{Y}(20) = \frac{120}{3 - 1} = \boxed{60}$
2. $\operatorname{E}[Y^2] = \frac{2(120^2)}{(2)(1)} = 14,400$
$\operatorname{Var}(Y) = 14,400 - 60^2 = \boxed{10,800}$
3. $\operatorname{Pr}(Y > 10) = \left(\frac{120}{120 + 10}\right)^3 = \boxed{0.78653}$

If $X$ has a single-parameter Pareto distribution with parameters $\alpha$ and $\theta$, and $d \geq \theta$, then $(X - d)_{+}|X > d$ has a 2-parameter Pareto distribution with parameters $\alpha$ and $d$, so for $\alpha > 1$,

$$
e(d) = \frac{d}{\alpha - 1} \quad d \geq \theta \tag{50.11}
$$

If $d < \theta$, then $(X - d)_{+}|X > d$ is a shifted single-parameter Pareto distribution. It is the original distribution shifted by $-d$. The mean excess loss is

$$
e(d) = \frac{\alpha(\theta - d) + d}{\alpha - 1}
$$

EXAMPLE 50J Calculate the payment per payment for an insurance coverage with an ordinary deductible of 5 if the loss distribution is

1. exponential with mean 10
2. Pareto with parameters $\alpha = 3, \theta = 20$
3. Single-parameter Pareto with parameters $\alpha = 2, \theta = 1$.

SOLUTION: 1. $e(5) = \mathbf{E}[X] = \boxed{10}$.

2. $e(5) = (20 + 5)/2 = \boxed{12.5}$
3. $e(5) = 5/1 = \boxed{5}$

## Uniform on intervals

If $X$ is uniform on intervals, we can use double expectation to calculate expected payment per loss/payment and we can calculate variance of payment per loss/payment using double expectation on the second moment or the conditional variance formula, as we did in Example 49C.

EXAMPLE 50K You have the following data for losses on an automobile collision coverage:

|  Claim Size | Number of Claims  |
| --- | --- |
|  0–1000 | 23  |
|  1000–2000 | 16  |
|  2000–5000 | 6  |
|  5000–10,000 | 5  |

Assume that claim sizes are uniformly distributed within each interval.

You are pricing another coverage that has a deductible of 500.

Estimate the average payment per payment and the variance of payment per payment on this coverage.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 973 -->

50.3. PAYMENT PER PAYMENT WITH DEDUCTIBLE

SOLUTION: The payment per payment random variable $Y^{P}$ has density $f_{Y^{P}}(x) = f_{Y^{L}}(x) / (1 - F(500))$, where $Y^{L}$ is the payment per loss random variable, for $x > 500$. Therefore, $\mathbf{E}[Y^{P}] = \mathbf{E}[Y^{L}] / (1 - F(500))$ and $\mathbf{E}[(Y^{P})^{2}] = \mathbf{E}[(Y^{L})^{2}] / (1 - F(500))$. We'll calculate variance as second moment minus first moment squared.

Split the first interval (0, 1000) into two subintervals, (0, 500] and (500, 1000). The average payment in the first interval is 0 and in the second interval the average payment is 250. The probability that a loss will be in the second interval is $0.5(23)/50 = 0.23$. Similarly, the probabilities of the other three intervals are $16/50 = 0.32$, $6/50 = 0.12$, and $5/50 = 0.1$. The average payment per loss in those intervals is the midpoint, minus 500. So the overall average payment per loss is

$$
\mathbf {E} [ (X - 5 0 0) _ {+} ] = 0. 2 3 (2 5 0) + 0. 3 2 (1 0 0 0) + 0. 1 2 (3 0 0 0) + 0. 1 (7 0 0 0) = 1 4 3 7. 5
$$

Also, $\operatorname{Pr}(X \leq 500) = 0.5(23)/50 = 0.23$, so the average payment per payment is $1437.5/(1 - 0.23) = \boxed{1866.88}$.

We'll calculate the second moment of payment per loss using equation (2.1) in each interval starting with the interval (500, 1000).

$$
\begin{array}{l} \mathbf {E} \left[ (X - 5 0 0) _ {+} ^ {2} \right] = \frac {0 . 2 3 (5 0 0 ^ {2}) + 0 . 3 2 (5 0 0 ^ {2} + (5 0 0) (1 5 0 0) + 1 5 0 0 ^ {2}) + 0 . 1 2 (1 5 0 0 ^ {2} + (1 5 0 0) (4 5 0 0) + 4 5 0 0 ^ {2}) + 0 . 1 0 (4 5 0 0 ^ {2} + (4 5 0 0) (9 5 0 0) + 9 5 0 0 ^ {2})}{3} \\ = 6, 6 4 4, 1 6 6 \frac {2}{3} \\ \end{array}
$$

Therefore, the variance of payment per payment is

$$
\frac {6 , 6 4 4 , 1 6 6}{0 . 7 7} - 1 8 6 6. 8 8 ^ {2} = \boxed {5, 1 4 3, 5 3 5}
$$

□

## Terminology note

Exam questions are usually clear about whether you are to calculate payment per payment or payment per loss. However, if you encounter a question asking for "expected payment", think about it this way: The expected value of a random variable $X$ is the average total of the $X$'s divided by the number of $X$'s. Thus the "expected payment" is the expected value of the total of the payments divided by the number of payments. That is the expected payment per payment.

Another type of question asks you for "expected annual payment". This is neither payment per loss nor payment per payment. "Annual" means "per year"!

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 974 -->

50. DEDUCTIBLES

Table 50.1: Summary of Deductible Formulas

| FYL(x) = FX(x + d) | if YL = (X - d)+ | (50.1) |
| --- | --- | --- |
| E[(X - d)+] = ∫d∞(x - d)f(x)dx |  | (50.2) |
| E[(X - d)+] = ∫d∞S(x)dx |  | (50.3) |
| FYP(x) = FX(x + d) - FX(d)/1 - FX(d) | if YP = (X - d)+ | X > d | (50.5) |
| SYP(x) = SX(x + d)/SX(d) | if YP = (X - d)+ | X > d | (50.6) |
| e(d) = E[X] - E[X ∧ d]/S(d) |  | (version of 50.7) |
| e(d) = ∫d∞(x - d)f(x)dx/S(d) |  |  |
| e(d) = ∫d∞S(x)dx/S(d) |  |  |
| E[X] = E[X ∧ d] + e(d)(1 - F(d)) |  | (50.8) |
| e(d) = θ | for exponential | (50.9) |
| e(d) = θ - d/2 d < θ | for uniform on [0, θ] |  |
| e(d) = θ - d/1 + b d < θ | for beta with parameters a = 1, b, and θ |  |
| e(d) = θ + d/α - 1 | for two-parameter Pareto | (50.10) |
| e(d) = {d/α-1 d/α-1 d ≥ θ | for single-parameter Pareto | (50.11) |
| e(θ-d)+d/α-1 d ≤ θ |  |  |

If  $Y^{L}, Y^{P}$  are loss and payment random variables for franchise deductible of  $d$ , and  $X^{L}, X^{P}$  are loss and payment random variables for ordinary deductible of  $d$ , then

$\mathbf{E}[Y^L ] = \mathbf{E}[X^L ] + dS(d)$

$\mathbf{E}[Y^P ] = \mathbf{E}[X^P ] + d$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 975 -->

EXERCISES FOR LESSON 50
953

# Exercises

## Mean excess loss

50.1. [151-83-94:1] (1 point) For a random loss $X$:

$$
\Pr(X = 3) = \Pr(X = 12) = 0.5 \text{ and } \mathbf{E}[(X - d)_+] = 3
$$

Determine $d$.

(A) 4.5
(B) 5.0
(C) 5.5
(D) 6.0
(E) 6.5

50.2. [4B-F99:19] (2 points) You are given the following:

i) Claim sizes for Risk A follow a two-parameter Pareto distribution with parameters $\theta = 10,000$ and $\alpha = 2$.
ii) Claim sizes for Risk B follow a Burr distribution with parameters $\theta = \sqrt{20,000}$, $\alpha = 2$, and $\gamma = 2$.
iii) $r$ is the ratio of the proportion of Risk A's claims (in number) that exceed $d$ to the proportion of Risk B's claims (in number) that exceed $d$.

Determine the limit of $r$ as $d$ goes to infinity.

(A) 0
(B) 1
(C) 2
(D) 4
(E) $\infty$

50.3. [4B-S90:53] (2 points) If $F(x) = \operatorname{Pr}(X \leq x)$ and the expected value of $X$ is denoted by $\mathbf{E}[X]$, then which of the following equations expresses the relationship between $\mathbf{E}[X \wedge x]$ and $e(x)$?

(A) $\mathbf{E}[X \wedge x] = \mathbf{E}[X] - e(x) / (1 - F(x))$
(B) $\mathbf{E}[X \wedge x] = \mathbf{E}[X] - e(x)$
(C) $\mathbf{E}[X \wedge x] = \mathbf{E}[X] - e(x) \cdot (1 - F(x))$
(D) $\mathbf{E}[X \wedge x] = \mathbf{E}[X] \cdot (1 - F(x)) - e(x)$
(E) None of the above

50.4. [4B-F93:15] (3 points) You are given the following:

- $X$ is the random variable for claim severity with probability distribution function $F(x)$.
- During the next year, uniform inflation of $100r\%$ impacts all claims.

Which of the following are true of the random variable $Z = X(1 + r)$, the claim severity one year later?

1. The coefficient of variation for $Z$ equals $(1 + r)$ times the coefficient of variation for $X$.
2. For all values of $d > 0$, the mean excess loss of $Z$ at $d(1 + r)$ equals $(1 + r)$ times the mean excess loss of $X$ at $d$.
3. For all values of $d > 0$, the limited expected value of $Z$ at $d$ equals $(1 + r)$ times the limited expected value of $X$ at $d$.

(A) 2
(B) 3
(C) 2,3
(D) 1,2,3

(E) The correct answer is not given by (A), (B), (C), or (D).

50.5. [4B-S95:21] (3 points) Losses follow a Pareto distribution with parameters $\theta$ and $\alpha > 1$.

Determine the ratio of the mean excess loss function at $x = 2\theta$ to the mean excess loss function at $x = \theta$.

(A) $1/2$
(B) 1
(C) $3/2$
(D) 2

(E) Cannot be determined from the given information

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 976 -->

50. DEDUCTIBLES

50.6. [4B-F98:6] (2 points) Claim sizes follow a Pareto distribution with parameters $\alpha = 0.5$ and $\theta = 10,000$.

Determine the mean excess loss at 10,000.

(A) 5,000

(B) 10,000

(C) 20,000

(D) 40,000

(E) ∞

50.7. [4B-F94:16] (1 point) A random sample of auto glass claims has yielded the following five observed claim amounts:

100, 125, 200, 250, 300.

What is the value of the empirical mean excess loss function at $x = 150$?

(A) 75

(B) 100

(C) 200

(D) 225

(E) 250

50.8. [4B-S93:24] (2 points) The following random sample has been observed:

2.0, 10.3, 4.8, 16.4, 21.6, 3.7, 21.4, 34.4

The underlying distribution function is assumed to be the following:

$$
F(x) = 1 - e^{-x/10}, \quad x \geq 0.
$$

Calculate the value of the mean excess loss function $e(x)$ for $x = 8$.

(A) Less than 7.00
(B) At least 7.00, but less than 9.00
(C) At least 9.00, but less than 11.00
(D) At least 11.00, but less than 13.00
(E) At least 13.00

50.9. [4B-S99:10] (2 points) You are given the following:

- One hundred claims greater than 3,000 have been recorded as follows:

|  Interval | Number of Claims  |
| --- | --- |
|  (3,000, 5,000] | 6  |
|  (5,000, 10,000] | 29  |
|  (10,000, 25,000] | 39  |
|  (25,000, ∞) | 26  |

- Claims of 3,000 or less have not been recorded.
- Claim sizes follow a Pareto distribution with parameters $\alpha = 2$ and $\theta = 25,000$.

Determine the expected claim size for claims in the interval $(25,000, \infty)$.

(A) 12,500

(B) 25,000

(C) 50,000

(D) 75,000

(E) 100,000

50.10. [4B-S98:3] (3 points) The random variables $X$ and $Y$ have joint density function

$$
f(x, y) = e^{-2x - \frac{y}{2}}, \quad 0 < x < \infty, \quad 0 < y < \infty.
$$

Determine the mean excess loss function for the marginal distribution of $X$ evaluated at $X = 4$.

(A) $1/4$

(B) $1/2$

(C) 1

(D) 2

(E) 4

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 977 -->

EXERCISES FOR LESSON 50

50.11. [4B-F96:22] (2 points) The random variable $X$ has the density function

$$
f(x) = \frac{1}{\theta} e^{-x/\theta}, \quad 0 < x < \infty, \theta > 0.
$$

Determine $e(\theta)$, the mean excess loss function evaluated at $\theta$.

(A) 1

(B) $\theta$

(C) $1/\theta$

(D) $\theta/e$

(E) $e/\theta$

50.12. [CAS3-F05:20] Losses follow an exponential distribution with parameter $\theta$. For a deductible of 100, the expected payment per loss is 2,000.

Determine the expected payment per loss for a deductible of 500.

(A) $\theta$

(B) $\theta(1 - e^{-500/\theta})$

(C) $2,000e^{-400/\theta}$

(D) $2,000e^{-5\theta}$

(E) $\frac{2,000(1 - e^{-500/\theta})}{1 - e^{-100/\theta}}$

Use the following information for questions 50.13 through 50.15:

You are given the following:

- The random variable $X$ follows a two-parameter Pareto distribution with parameters $\theta = 100$ and $\alpha = 2$.
- The mean excess loss function, $e_X(k)$ is defined to be $\operatorname{E}[X - k \mid X \geq k]$.

50.13. [4B-F99:25] (2 points) Determine the range of $e_X(k)$ over its domain of $[0, \infty)$.

(A) [0, 100]

(B) $[0, \infty]$

(C) 100

(D) $[100, \infty)$

(E) $\infty$

50.14. [4B-F99:26] (1 point) $Y = 1.10X$

Determine the range of the function $\frac{e_Y(k)}{e_X(k)}$ over its domain $[0, \infty)$.

(A) (1, 1.10]

(B) $(1, \infty)$

(C) 1.10

(D) $[1.10, \infty)$

(E) $\infty$

50.15. [4B-F99:27] (2 points) $Z = \min(X, 500)$

Determine the range of $e_Z(k)$ over its domain of [0, 500].

(A) [0, 150]

(B) $[0, \infty)$

(C) [100, 150]

(D) $[100, \infty)$

(E) [150, $\infty$]

50.16. [3-F01:35, FAM-S Sample Question #27] The random variable for a loss, $X$, has the following characteristics:

|  x | F(x) | E(X ∧ x)  |
| --- | --- | --- |
|  0 | 0.0 | 0  |
|  100 | 0.2 | 91  |
|  200 | 0.6 | 153  |
|  1000 | 1.0 | 331  |

Calculate the mean excess loss for a deductible of 100.

(A) 250

(B) 300

(C) 350

(D) 400

(E) 450

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 978 -->

50. DEDUCTIBLES

50.17. [CAS3-S05:12] Well-Traveled Insurance Company sells a travel insurance policy that reimburses travelers for any expenses incurred for a planned vacation that is canceled because of airline bankruptcies. Individual claims follow a Pareto distribution with $\alpha = 2$ and $\theta = 500$. Because of financial difficulties in the airline industry, Well-Traveled imposes a limit of $1,000 on each claim. If a policyholder's planned vacation is cancelled due to airline bankruptcies and he or she has incurred more than $1,000 in expenses, what is the expected non-reimbursed amount of the claim?

(A) Less than $500
(B) At least $500, but less than $1,000
(C) At least $1,000, but less than $1,500
(D) At least $1,500, but less than $2,000
(E) At least $2,000

50.18. [FAM-S Sample Question #64] You are given the following loss data:

|  Size of Loss | Number of Claims | Ground-Up Total Losses  |
| --- | --- | --- |
|  0–99 | 1100 | 58,500  |
|  100–249 | 400 | 70,000  |
|  250–499 | 300 | 120,000  |
|  500–999 | 200 | 150,000  |
|  > 999 | 100 | 200,000  |
|  Total | 2100 | 598,500  |

Calculate the percentage reduction in loss costs by moving from a 100 deductible to a 250 deductible.

(A) 25%
(B) 27%
(C) 29%
(D) 31%
(E) 33%

50.19. For an insurance coverage, you are given:

i) The policy limit is 10,000.
ii) The expected value of a loss before considering the policy limit is 9,000.
iii) The probability that a loss is at least 10,000 is 0.1.
iv) The mean excess loss at 10,000, if the policy limit is ignored, is 20,000.

Determine the average payment per loss for losses less than 10,000.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 979 -->

EXERCISES FOR LESSON 50
957

50.20. [4B-S98:25] (2 points) You are given the following:

- 100 observed claims occurring in 1995 for a group of risks have been recorded and are grouped as follows:

|  Interval | Number of Claims  |
| --- | --- |
|  ( 0, 250) | 36  |
|  [ 250, 300) | 6  |
|  [ 300, 350) | 3  |
|  [ 350, 400) | 5  |
|  [ 400, 450) | 5  |
|  [ 450, 500) | 0  |
|  [ 500, 600) | 5  |
|  [ 600, 700) | 5  |
|  [ 700, 800) | 6  |
|  [ 800, 900) | 1  |
|  [ 900, 1000) | 3  |
|  [1000, ∞) | 25  |

- Inflation of 10% per year affects all claims uniformly from 1995 to 1998.

Using the above information, determine a range for the expected proportion of claims for this group of risks that will be greater than 500 in 1998.

(A) Between 35% and 40%
(B) Between 40% and 45%
(C) Between 45% and 50%
(D) Between 50% and 55%
(E) Between 55% and 60%

50.21. [M-S05:9] A loss, X, follows a 2-parameter Pareto distribution with α = 2 and unspecified parameter θ. You are given:

$$
\mathbf{E}[X - 100 \mid X > 100] = \frac{5}{3} \mathbf{E}[X - 50 \mid X > 50]
$$

Calculate $\mathbf{E}[X - 150 \mid X > 150]$.

(A) 150
(B) 175
(C) 200
(D) 225
(E) 250

## Deductibles

50.22. Losses follow a uniform distribution on [0, 50,000]. There is a deductible of 1,000 per loss.

Determine the average payment per loss.

50.23. A policy covers losses subject to a franchise deductible of 500. Losses follow an exponential distribution with mean 1000.

Determine the average payment per loss.

50.24. Losses follow a Pareto distribution with α = 3.5, θ = 5000. A policy covers losses subject to a 500 franchise deductible.

Determine the average payment per loss.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 980 -->

50. DEDUCTIBLES

50.25. [4B-S99:7] (2 points) You are given the following:

- Losses follow a distribution (prior to the application of any deductible) with cumulative distribution function and limited expected values as follows:

|  Loss Size (x) | F(x) | E[X ∧ x]  |
| --- | --- | --- |
|  10,000 | 0.60 | 6,000  |
|  15,000 | 0.70 | 7,700  |
|  22,500 | 0.80 | 9,500  |
|  32,500 | 0.90 | 11,000  |
|  ∞ | 1.00 | 20,000  |

- There is a deductible of 10,000 per loss and no policy limit.
- The insurer makes a payment on a loss only if the loss exceeds the deductible.

The deductible is raised so that half the number of losses exceed the new deductible compared to the old deductible of 10,000.

Determine the percentage change in the expected size of a nonzero payment made by the insurer.

(A) Less than $-37.5\%$
(B) At least $-37.5\%$, but less than $-12.5\%$
(C) At least $-12.5\%$, but less than $12.5\%$
(D) At least $12.5\%$, but less than $37.5\%$
(E) At least $37.5\%$

50.26. [CAS3-S06:39] Prior to the application of any deductible, aggregate claim counts during 2005 followed a Poisson distribution with $\lambda = 14$. Similarly, individual claim sizes followed a Pareto distribution with $\alpha = 3$ and $\theta = 1,000$.

Annual severity inflation is $10\%$.

If all policies have a $250 ordinary deductible in 2005 and 2006, calculate the expected increase in the number of claims that will exceed the deductible in 2006.

(A) Fewer than 0.41 claims
(B) At least 0.41, but fewer than 0.45
(C) At least 0.45, but fewer than 0.49
(D) At least 0.49, but fewer than 0.53
(E) At least 0.53

50.27. [4B-S94:24] (3 points) You are given the following:

- $X$ is a random variable for 1993 losses, having the density function $f(x) = 0.1e^{-0.1x}$, $x > 0$.
- Inflation of $10\%$ impacts all losses uniformly from 1993 to 1994.
- For 1994, a deductible, $d$, is applied to all losses.
- $P$ is a random variable representing payments of losses truncated and shifted by the deductible amount.

Determine the value of the cumulative distribution function at $P = 5$, $F_P(5)$, in 1994.

(A) $1 - e^{-0.1((5 + d) / 1.1)}$
(B) $\left(e^{-0.1(5 / 1.1)} - e^{-0.1((5 + d) / 1.1)}\right) / \left(1 - e^{-0.1(5 / 1.1)}\right)$
(C) 0
(D) At least 0.25 but less than 0.35
(E) At least 0.35 but less than 0.45

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 981 -->

EXERCISES FOR LESSON 50
959

Use the following information for questions 50.28 and 50.29:

You are given the following:

- Losses follow a distribution (prior to the application of any deductible) with cumulative distribution function and limited expected values as follows:

|  Loss Size(x) | F(x) | E[X ∧ x]  |
| --- | --- | --- |
|  10,000 | 0.60 | 6,000  |
|  15,000 | 0.70 | 7,700  |
|  22,500 | 0.80 | 9,500  |
|  ∞ | 1.00 | 20,000  |

- There is a deductible of 15,000 per loss and no policy limit.
- The insurer makes a nonzero payment $p$.

50.28. [4B-F98:12] (2 points) Determine the expected value of $p$.

(A) Less than 15,000
(B) At least 15,000, but less than 30,000
(C) At least 30,000, but less than 45,000
(D) At least 45,000, but less than 60,000
(E) At least 60,000

50.29. [4B-F98:13] (2 points) After several years of inflation, all losses have increased in size by $50\%$, but the deductible has remained the same.

Determine the expected value of $p$.

(A) Less than 15,000
(B) At least 15,000, but less than 30,000
(C) At least 30,000, but less than 45,000
(D) At least 45,000, but less than 60,000
(E) At least 60,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 982 -->

50. DEDUCTIBLES

50.30. [4B-S94:21] (2 points) You are given the following:

- For 1993 the amount of a single claim has the following distribution:

|  Amount | Probability  |
| --- | --- |
|  $1000 | 1/6  |
|  2000 | 1/6  |
|  3000 | 1/6  |
|  4000 | 1/6  |
|  5000 | 1/6  |
|  6000 | 1/6  |

- An insurer pays all losses after applying a $1500 deductible to each loss.
- Inflation of 5% impacts all claims uniformly from 1993 to 1994.

Assuming no change in the deductible, what is the inflationary impact on losses paid by the insurer in 1994 as compared to the losses the insurer paid in 1993?

(A) Less than 5.5%
(B) At least 5.5%, but less than 6.5%
(C) At least 6.5%, but less than 7.5%
(D) At least 7.5%, but less than 8.5%
(E) At least 8.5%

50.31. [4B-F94:17] (2 points) You are given the following:

- Losses follow a Weibull distribution with parameters $\theta = 20$ and $\tau = 1.0$.
- The insurance coverage has an ordinary deductible of 10.

If the insurer makes a payment, what is the probability that an insurer's payment is less than or equal to 25?

(A) Less than 0.65
(B) At least 0.65, but less than 0.70
(C) At least 0.70, but less than 0.75
(D) At least 0.75, but less than 0.80
(E) At least 0.80

50.32. Losses follow a lognormal distribution with parameters $\mu = 5$, $\sigma = 2$. Losses are subject to a 1000 franchise deductible. 10% inflation affects the losses.

Calculate the revised franchise deductible so that the expected aggregate cost of claims after inflation with the deductible is the same as it was before inflation with the 1000 franchise deductible.

50.33. Losses follow a Pareto distribution with $\alpha = 3$, $\theta = 5000$. Insurance pays the amount of the loss minus a deductible, but not less than zero. The deductible is 100, minus 25% of the excess of the loss over 100, but not less than zero.

Calculate the expected payment per payment.

50.34. $X$ is a random variable representing loss sizes. You are given that $\mathbf{E}[X \wedge d] = 100(1 - e^{-d / 100})$. Loss sizes are affected by 10% inflation.

Determine the average payment per loss under a policy with a 500 ordinary deductible after inflation.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 983 -->

EXERCISES FOR LESSON 50
961

50.35. [CAS3-S04:21] Auto liability losses for a group of insureds (Group R) follow a Pareto distribution with $\alpha = 2$ and $\theta = 2,000$. Losses from a second group (Group S) follow a Pareto distribution with $\alpha = 2$ and $\theta = 3,000$. Group R has an ordinary deductible of 500, while Group S has a franchise deductible of 200.

Calculate the amount that the expected cost per payment for Group S exceeds that for Group R.

(A) Less than 350
(B) At least 350, but less than 650
(C) At least 650, but less than 950
(D) At least 950, but less than 1,250
(E) At least 1,250

50.36. [CAS3-S04:29] Claim sizes this year are described by a 2-parameter Pareto distribution with parameters $\theta = 1,500$ and $\alpha = 4$.

What is the expected claim size per loss next year after $20\%$ inflation and the introduction of a $100 deductible?

(A) Less than $490
(B) At least $490, but less than $500
(C) At least $500, but less than $510
(D) At least $510, but less than $520
(E) At least $520

50.37. For an automobile collision coverage, you are given

- Loss sizes, before application of any deductible or limit, follow a distribution which is a mixture of a two-parameter Pareto distribution with parameters $\alpha = 2$, $\theta = 1000$ and a two-parameter Pareto distribution with parameters $\alpha = 3$, $\theta = 2000$.
- For coverage with an ordinary deductible of 500, the average amount paid per claim for each claim above the deductible is 1471.63.
- For coverage with an ordinary deductible of 600, the average amount paid per claim for each claim above the deductible is $x$.

Determine $x$.

50.38. [CAS3-F04:29] High-Roller Insurance Company insures the cost of injuries to the employees of ACME Dynamic Manufacturing, Inc.

- $30\%$ of injuries are "Fatal" and the rest are "Permanent Total" (PT). There are no other injury types.
- Fatal injuries follow a loglogistic distribution with $\theta = 400$ and $\gamma = 2$.
- PT injuries follow a loglogistic distribution with $\theta = 600$ and $\gamma = 2$.
- There is a $750 deductible per injury.

Calculate the probability that an injury will result in a claim to High-Roller.

(A) Less than $30\%$
(B) At least $30\%$, but less than $35\%$
(C) At least $35\%$, but less than $40\%$
(D) At least $40\%$, but less than $45\%$
(E) At least $45\%$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 984 -->

50. DEDUCTIBLES

50.39. [4B-S91:34] The following depicts the expected probability density function of policyholder claims.

![img-1.jpeg](_assets/Lesson 50 - Deductibles/p984-i0-img-1.jpeg)

You are given that:

i) The policyholder pays the first $1 of each claim.
ii) The insurer pays the next $9 of each claim.
iii) The reinsurer pays the remaining amount if the claim exceeds $10.

Determine the average net claim size paid by the insurer.

(A) Less than 3.8
(B) At least 3.8, but less than 4.0
(C) At least 4.0, but less than 4.2
(D) At least 4.2, but less than 4.4
(E) At least 4.4

50.40. [151-82-93:6] (2 points) A company has 50 employees whose dental expenses are mutually independent.

For each employee, the company reimburses 100% of dental expenses in excess of a $100 deductible.

The dental expense for each employee is distributed as follows:

|  Expense | Probability  |
| --- | --- |
|  $ 0 | 0.20  |
|  50 | 0.30  |
|  200 | 0.30  |
|  500 | 0.10  |
|  1,000 | 0.10  |

Determine, by normal approximation, the 95th percentile of the cost to the company.

(A) $8,000
(B) $9,000
(C) $10,000
(D) $11,000
(E) $12,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 985 -->

EXERCISES FOR LESSON 50
963

50.41. [CAS3-F04:25] Let $X$ be the random variable representing aggregate losses for an insured. $X$ follows a gamma distribution with mean of $1 million and coefficient of variation 1.

An insurance policy pays for aggregate losses that exceed twice the expected value of $X$.

Calculate the expected loss for the policy.

(A) Less than $100,000
(B) At least $100,000, but less than $200,000
(C) At least $200,000, but less than $300,000
(D) At least $300,000, but less than $400,000
(E) At least $400,000

50.42. [4B-S92:23] (2 points) You are given the following information:

- A large risk has a lognormal claim size distribution with parameters $\mu = 8.443$ and $\sigma = 1.239$.
- The insurance agent for the risk settles all claims under 5000. (Claims of 5000 or more are settled by the insurer, not the agent.)

Determine the expected value of a claim settled by the insurance agent.

(A) Less than 500
(B) At least 500, but less than 1000
(C) At least 1000, but less than 1500
(D) At least 1500, but less than 2000
(E) At least 2000

50.43. [M-F05:26] For an insurance:

i) Losses have density function

$$
f_{X}(x) = \begin{cases} 0.02x &amp; 0 < x < 10 \\ 0 &amp; \text{elsewhere} \end{cases}
$$

ii) The insurance has an ordinary deductible of 4 per loss.
iii) $Y^{P}$ is the claim payment per payment random variable.

Calculate $\mathbf{E}[Y^P]$.

(A) 2.9
(B) 3.0
(C) 3.2
(D) 3.3
(E) 3.4

50.44. [M-S05:32, FAM-S Sample Question #45] For an insurance:

i) Losses can be 100, 200 or 300 with respective probabilities 0.2, 0.2, and 0.6.
ii) The insurance has an ordinary deductible of 150 per loss.
iii) $Y^{P}$ is the claim payment per payment random variable.

Calculate $\operatorname{Var}(Y^P)$.

(A) 1500
(B) 1875
(C) 2250
(D) 2625
(E) 3000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 986 -->

50. DEDUCTIBLES

50.45. [FAM-S Sample Question #63] The random variable $X$ represents the random loss, before any deductible is applied, covered by an insurance policy. The probability density function of $X$ is

$$
f(x) = 2x, \quad 0 < x < 1
$$

Payments are made subject to a deductible, $d$, where $0 < d < 1$.

The probability that a claim payment is less than 0.5 is equal to 0.64.

Calculate the value of $d$.

(A) 0.1

(B) 0.2

(C) 0.3

(D) 0.4

(E) 0.5

50.46. [CAS3-S05:35] An insurance company offers two types of policies, Type Q and Type R. Type Q has no deductible, but a policy limit of 3,000. Type R has no limit, but an ordinary deductible of $d$. Losses follow a Pareto distribution with $\theta = 2,000$ and $\alpha = 3$.

Calculate the deductible $d$ such that both policy types have the same expected cost per loss.

(A) Less than 50
(B) At least 50, but less than 100
(C) At least 100, but less than 150
(D) At least 150, but less than 200
(E) At least 200

# Solutions

50.1. From the five choices, we see that $d > 3$, but you can also deduce this as follows: If $d < 3$, then since $X \geq 3$, it follows that $(X - d)_{+} = X - d$ and $\mathbf{E}\big[(X - d)_{+}\big] = \mathbf{E}[X - d] = \mathbf{E}[X] - d$, but $\mathbf{E}[X] = 0.5(3 + 12) = 7.5$, so $\mathbf{E}[X] - d > 4.5$, contradicting $\mathbf{E}\big[(X - d)_{+}\big] = 3$.

It is also clear that $d < 12$, or else $\mathbf{E}\big[(X - d)_{+}\big] = 0$ since $(X - d)_{+} = 0$ for both possible values of $X$.

From $d > 3$ if follows that when $X = 3$, $(X - d)_{+} = 0$, so

$$
\mathbf{E}\big[(X - d)_{+}\big] = 0.5(0) + 0.5(12 - d)
$$

Setting this equal to 3, we obtain $d = \boxed{6}$. (D)

50.2. The probability that a claim for Risk A exceeds $d$ is

$$
S(d) = \left(\frac{\theta}{\theta + d}\right)^{\alpha} = \left(\frac{10,000}{10,000 + d}\right)^{2}
$$

The probability that a claim for Risk B exceeds $d$ is

$$
S(d) = \left(\frac{1}{1 + (d / \theta)^{\gamma}}\right)^{\alpha} = \left(\frac{1}{1 + d^{2} / 20,000}\right)^{2} = \left(\frac{20,000}{20,000 + d^{2}}\right)^{2}
$$

The ratio is

$$
\left(\frac{(20,000 + d^{2})}{2(10,000 + d)}\right)^{2}
$$

As $d$ goes to infinity, the $d^{2}$ term will dominate, so the ratio will go to $\infty$. (E)

50.3. See equation (50.8). (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 987 -->

EXERCISE SOLUTIONS FOR LESSON 50
965

50.4. Both the standard deviation and the mean are multiplied by $1 + r$, so the coefficient of variation doesn't change, and $\boxed{1 \text{ is false}}$. 2 is **true**, but 3 is **false**; the limited expected value of $Z$ at $d(1 + r)$ is $1 + r$ times the limited expected value of $X$ at $d$. (A)

50.5. From formula (50.10), the mean excess loss at $x = \theta$ is $(\theta + \theta) / (\alpha - 1)$ and the mean excess loss at $x = 2\theta$ is $(\theta + 2\theta) / (\alpha - 1)$. The ratio of the latter to the former is $3\theta / 2\theta = \boxed{3/2}$. (C) Why was this simple problem worth 3 points?

50.6. When $\alpha < 1$, the expected value of a Pareto, and therefore the mean excess loss, is **infinite**. (E)

50.7. The empirical distribution assigns a probability of $1/5$ to each of the five observations. Since the mean excess loss is calculated at 150, observations less than or equal to 150 are ignored. The excess loss over 150 is 50 for 200, 100 for 250, and 150 for 300.

$$
\frac{50 + 100 + 150}{3} = \boxed{100} \quad \text{(B)}
$$

50.8. The distribution of $X$ is exponential, so the mean excess loss is the mean, $\boxed{10}$. (C)

50.9. You are being asked for total loss size given that a loss is greater than 25,000. The mean excess loss $e(25,000)$ is the excess of a loss over 25,000 given that it is greater than 25,000. So you are being asked for the mean excess loss at 25,000 plus 25,000 (the total loss size, not just the excess). For a Pareto, $e(d) = (\theta + d) / (\alpha - 1)$, so

$$
25,000 + e(25,000) = 25,000 + \frac{\theta + 25,000}{\alpha - 1} = 25,000 + \frac{25,000 + 25,000}{1} = \boxed{75,000} \quad \text{(D)}
$$

50.10. The marginal distribution of $X$ is $\int_0^\infty e^{-2x - \frac{y}{2}} dy = (e^{-2x})\left(-2e^{-\frac{y}{2}}\right)_0^\infty = 2e^{-2x}$, which is exponential with $\theta = 1/2$. The mean excess loss is the mean, or $\boxed{1/2}$. (B)

50.11. This is an exponential distribution with mean $\theta$. By equation (50.9), $e(d) = \boxed{0}$ for any $d$, in particular for $d = \theta$. (B)

50.12. For an exponential, the expected payment per payment does not vary with deductible. Since the expected payment per loss for a deductible of 100 is 2000, and the probability of a claim given a loss is $S(100) = e^{-100 / \theta}$, the expected payment per payment is $\frac{2000}{e^{-100 / \theta}}$. Then for a deductible of 500, the expected payment per payment is also $\frac{2000}{e^{-100 / \theta}}$ and the probability of a payment given a loss is $e^{-500 / \theta}$, so the expected payment per loss is $\frac{2000e^{-500 / \theta}}{e^{-100 / \theta}} = \boxed{2000e^{-400 / \theta}}$. (C)

50.13. By equation (50.10), the mean excess loss is an increasing linear function for a Pareto:

$$
e_X(k) = \frac{\theta + k}{\alpha - 1} = 100 + k
$$

which is 100 at $k = 0$ and goes to infinity as $k$ goes to infinity. (D)

50.14. By equation (50.10), $e_X(k) = 100 + k$. The inflated variable $Y = 1.1X$ is a two-parameter Pareto with parameters $\theta = 1.1(100) = 110$ and $\alpha = 2$, as we discussed in Section 2.1. Therefore $e_Y(k) = 110 + k$. The quotient $(110 + k) / (100 + k)$ is monotonic, equal to 1.1 when $k = 0$ and decreasing asymptotically to 1 as $k \to \infty$. (A)

50.15. This is hard! I wonder whether the exam setters expected you to really work this out, or to select the only choice of the five that could work. Notice that when $k = 500$, $e_Z(k) = 0$, and $e_Z(k)$ is bounded (it certainly cannot go above 500), so (A) is the only choice of the five that can possibly be correct. Proving it is correct, though, requires work. We are trying to find the maximum for

$$
e_Z(k) = \frac{\mathbf{E}[X \wedge 500] - \mathbf{E}[X \wedge k]}{1 - F_X(k)}
$$

and

$$
\mathbf{E}[X \wedge k] = 100 - (100 + k) \frac{100^2}{(100 + k)^2} = 100 - \frac{100^2}{100 + k}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 988 -->

50. DEDUCTIBLES

$$
\begin{array}{l}
\mathbf{E}[X \wedge 500] = 100 - \frac{100^2}{600} \\
c_Z(k) = \frac{\frac{100^2}{100 + k} - \frac{100^2}{600}}{\frac{100^2}{(100 + k)^2}} = 100 + k - \frac{(100 + k)^2}{600} \\
= \frac{-k^2}{600} + \frac{2}{3}k + \frac{500}{6}
\end{array}
$$

The maximum occurs at $k = \frac{-2/3}{-2(1/600)} = \frac{2}{3}(300) = 200$, and $c_Z(200) = 100 + 200 - \frac{300^2}{600} = 150$.

50.16. We use equation (50.8). Since $F(1000) = 1$, $\mathbf{E}[X \wedge 1000] = \mathbf{E}[X]$.

$$
\begin{array}{l}
\mathbf{E}[X] = \mathbf{E}[X \wedge 100] + e(100)\left(1 - F(100)\right) \\
331 = 91 + e(100)(1 - 0.2) \\
e(100) = \frac{240}{0.8} = \boxed{300} \quad (\mathbf{B})
\end{array}
$$

50.17. We are being asked for the mean excess loss at 1000. For a Pareto, by formula (50.10), $e(x) = (\theta + x) / (a - 1)$, so $e(1000) = \frac{500 + 1000}{2 - 1} = \boxed{1500}$. (D)

50.18. Loss costs with a 100 deductible are

$$
598,500 - 58,500 - 100(400 + 300 + 200 + 100) = 440,000
$$

Loss costs with a 250 deductible are

$$
598,500 - 58,500 - 70,000 - 250(300 + 200 + 100) = 320,000
$$

The percentage reduction in loss costs is $1 - 320,000 / 440,000 = \boxed{0.2727}$. (D)

50.19. By equation (50.8),

$$
\begin{array}{l}
\mathbf{E}[X] = \mathbf{E}[X \wedge 10,000] + e(10,000) \Pr(X > 10,000) \\
9,000 = \mathbf{E}[X \wedge 10,000] + 20,000(0.1) \\
\mathbf{E}[X \wedge 10,000] = 9,000 - 2,000 = 7,000
\end{array}
$$

However, by the Law of Total Probability, the limited expected value at 10,000 can be decomposed into the portion for losses below 10,000 and the portion for losses 10,000 and higher:

$$
\begin{array}{l}
\mathbf{E}[X \wedge 10,000] = \Pr(X < 10,000) \mathbf{E}[X \wedge 10,000 \mid X < 10,000] + \Pr(X \geq 10,000) \mathbf{E}[X \wedge 10,000 \mid X \geq 10,000] \\
7,000 = 0.9 \mathbf{E}[X \mid X < 10,000] + 0.1(10,000)
\end{array}
$$

since $X \wedge 10,000 = X$ for $X < 10,000$ and 10,000 for $X > 10,000$. Therefore,

$$
\mathbf{E}[X \mid X < 10,000] = \frac{7,000 - 1,000}{0.9} = \boxed{6,666\frac{2}{3}}
$$

50.20. $\frac{500}{1.1^2} = 375.66$. Somewhere between $36 + 6 + 3 = 45$ and $36 + 6 + 3 + 5 = 50$ claims are below 375.66, out of a total of 100 claims, so **between 50 and 55 percent are above**. (D)

50.21. By equation (50.10),

$$
\begin{array}{l}
\frac{a + 100}{2 - 1} = \frac{5}{3} \left(\frac{a + 50}{2 - 1}\right) \\
a = 25
\end{array}
$$

Then $e(150) = 25 + 150 = \boxed{175}$. (B)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 989 -->

EXERCISE SOLUTIONS FOR LESSON 50

50.22.
$$
\mathbf{E}[X] = 25,000
$$
$$
\mathbf{E}[X \wedge 1000] = \frac{1}{50,000} \int_{0}^{1000} x \, dx + \frac{(50,000 - 1000)}{50,000} (1000)
$$
$$
= 10 + 980 = 990
$$
$$
\mathbf{E}[X] - \mathbf{E}[X \wedge 1000] = 25,000 - 990 = \boxed{24,010}
$$

50.23. Average payment per payment for an ordinary deductible is $e(x) = 1000$. For a franchise deductible, we add 500, making average payment per payment 1500. Average payment per loss is $1500e^{-500/1000} = \boxed{909.80}$.

50.24. $e(500) = \frac{5500}{2.5} = 2200 =$ average payment per payment for an ordinary deductible. For a franchise deductible, average payment per payment is $2200 + 500 = 2700$. The average payment per loss is $2700(1 - F(500)) = 2700\left(\frac{5000}{5500}\right)^{3.5} = \boxed{1934.15}$.

50.25. Under the old deductible, the $F(d) = F(10,000) = 0.60$ and $\operatorname{Pr}(X > d) = 1 - F(10,000) = 0.40$. You would like to select $d'$ such that $\operatorname{Pr}(X > d') = \frac{1}{2}(0.40) = 0.20$, or $F(d') = 0.80$. From the table, we see that $d' = 22,500$.

Under the old deductible of $d = 10,000$, $\frac{\mathbf{E}[X] - \mathbf{E}[X \wedge 10,000]}{1 - F(10,000)} = \frac{20,000 - 6,000}{0.4} = 35,000$. Under the new deductible of $d' = 22,500$, it is $\frac{20,000 - 9,500}{0.2} = 52,500$. This is an increase of $\boxed{50.0\%}$. (E)

50.26. The probability of exceeding 250 in 2005 is

$$
\left(\frac{\theta}{\theta + x}\right)^{3} = \left(\frac{1000}{1250}\right)^{3} = 0.512
$$

In 2006, the Pareto $\theta$ is scaled by inflation and becomes $1.1(1000) = 1100$, so the probability of exceeding 250 is $\left(\frac{1100}{1350}\right)^{3} = 0.540974$. Multiplying by 14 claims, the increase is $14(0.540974 - 0.512) = \boxed{0.4056}$. (A)

50.27. $X$ follows an exponential distribution with mean 10. Let $X^{*}$ be the inflated variable. Then $X^{*}$ follows an exponential distribution with mean $1.1(10) = 11$.

$P$ is the conditional random variable $X^{*} - d$ given that $X^{*} > d$. Since $X^{*}$ is exponential and has no memory, the distribution of $P$ is the same as the distribution of $X^{*}$—exponential with mean 11. Then

$$
F_{P}(5) = F_{X}(5) = 1 - e^{-5/11} = \boxed{0.3653} \quad \text{(E)}
$$

50.28. The expected payment per loss is $\mathbf{E}[X] - \mathbf{E}[X \wedge 15,000] = 20,000 - 7,700 = 12,300$. $p$ is the expected payment per payment, so we divide by $1 - F(15,000) = 0.3$ and get $12,300 / 0.3 = \boxed{41,000}$. (C)

50.29. Let $X^{*} = 1.5X$ be the inflated variable. Then

$$
\mathbf{E}[X^{*}] = 1.5 \mathbf{E}[X] = 1.5(20,000) = 30,000
$$
$$
\mathbf{E}[X^{*} \wedge 15,000] = \mathbf{E}[1.5X \wedge 15,000] = 1.5 \mathbf{E}[X \wedge 10,000] = 1.5(6,000) = 9,000
$$
$$
1 - F^{*}(15,000) = 1 - F(10,000) = 1 - 0.60 = 0.40
$$
$$
\frac{\mathbf{E}[X^{*}] - \mathbf{E}[X^{*} \wedge 15,000]}{1 - F^{*}(15,000)} = \frac{30,000 - 9,000}{0.4} = \boxed{52,500} \quad \text{(D)}
$$

50.30. Let $Y^{L}$ be the payment per loss. Then $\mathbf{E}[Y^{L}] = \frac{1}{6} (500 + 1500 + 2500 + 3500 + 4500) = 2083\frac{1}{3}$. After inflation, with $Z = 1.05X$, the loss amounts are 1050, 2100, 3150, ..., 6300, and if we let $Z^{L}$ be the payment per loss after a 1500 deductible, $\mathbf{E}[Z^{L}] = \frac{1}{6} (600 + 1650 + 2700 + 3750 + 4800) = 2250$. The increase in expected payment per loss (the "impact") is

$$
\frac{2250}{2083\frac{1}{3}} - 1 = \boxed{0.08} \quad \text{(D)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 990 -->

50. DEDUCTIBLES

50.31. A Weibull with $\tau = 1$ is an exponential with mean $\theta$. An exponential has no memory, so the payment distribution is the same as the underlying loss distribution, which is exponential with mean 20.

$$
F_{Y^p}(25) = F_X(25) = 1 - e^{-25/20} = 1 - e^{-1.25} = \boxed{0.713} \quad \text{(C)}
$$

50.32. The aggregate claim costs will be the same if the average payment per loss is the same, since the number of losses is not affected by inflation.

If $Y^L$ is the average payment per loss variable, and $X$ is the loss variable, then for a franchise deductible of 1000,

$$
\begin{aligned}
\mathbf{E}[Y^L] &amp;= \mathbf{E}[X] - \mathbf{E}[X \wedge 1000] + 1000(1 - F(1000)) \\
&amp;= e^{5+2^2/2} - e^{5+2^2/2} \Phi\left(\frac{\ln 1000 - 5 - 2^2}{2}\right) \\
&amp;= e^7 - e^7 \Phi(-1.05) = 935.54
\end{aligned}
$$

Notice that the last term in the expression for $\mathbf{E}[X \wedge 1000]$ given in the Loss Models appendix is the same as $1000(1 - F(1000))$, and therefore cancels out.

We now equate the inflated variable $Y^{L'}$ to 935.54. Let $x$ be the new deductible. For the inflated variable, $\mu = 5 + \ln 1.1$ and $\sigma = 2$. Notice that $e^{7 + \ln 1.1} = 1.1e^7$.

$$
935.54 = 1.1e^7 - 1.1e^7 \Phi\left(\frac{\ln x - 5 - \ln 1.1 - 2^2}{2}\right)
$$

$$
\begin{aligned}
\Phi\left(\frac{\ln x - \ln 1.1 - 9}{2}\right) &amp;= \frac{935.54 - 1.1e^7}{-1.1e^7} = 0.2245 \\
\frac{\ln x - \ln 1.1 - 9}{2} &amp;= \Phi^{-1}(0.2245) = -0.76 \\
\ln x &amp;= 2(-0.76) + 9 + \ln 1.1 = 7.575 \\
x &amp;= e^{7.575} = \boxed{1949}
\end{aligned}
$$

50.33. This is an example of a disappearing deductible. You must understand how much is paid for a loss:

- If the loss is 100 or less, nothing is paid, since the deductible is 100.
- If the loss is 500 or more, the entire loss is paid, since the deductible is 0. $(100 - 0.25(500 - 100) = 0)$
- For losses $x$ in between 100 and 500, the deductible is $100 - 0.25(x - 100)$, or $125 - 0.25x$. This is a linear function equal to 100 at 100 and 0 at 500. Hence the amount paid is $x - (125 - 0.25x) = 1.25x - 125$.

Thus the amount the company pays for a loss is:

- 0% of the first 100,
- 125% of the next 400,
- 100% of the excess over 500.

In effect, the company pays 1.25 times the part of the loss between 100 and 500, plus the part of the loss above 500. In other words, if the loss variable is $X$ and the payment per loss variable $Y^L$,

$$
Y^L = 1.25(X \wedge 500 - X \wedge 100) + (X - X \wedge 500) = X + 0.25(X \wedge 500) - 1.25(X \wedge 100).
$$

Therefore

$$
\begin{aligned}
\mathbf{E}[Y^L] &amp;= \mathbf{E}[X] + 0.25\mathbf{E}[X \wedge 500] - 1.25\mathbf{E}[X \wedge 100] \\
&amp;= 2500 + 0.25\left(2500\left(1 - \left(\frac{50}{55}\right)^2\right)\right) - 1.25\left(2500\left(1 - \left(\frac{50}{51}\right)^2\right)\right)
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 991 -->

EXERCISE SOLUTIONS FOR LESSON 50
969

$$
= 2500 + 108.47 - 121.35 = 2487.12
$$

To get the payment per payment, we divide by $S(100)$:

$$
S(100) = \left(\frac{5000}{5100}\right)^3 = 0.942322
$$

$$
\frac{2487.12}{0.942322} = \boxed{2639.36}
$$

50.34. We use $\mathbf{E}[1.1X \wedge d] = 1.1\mathbf{E}[X \wedge d / 1.1]$.

$$
\begin{array}{l}
1.1 \mathbf{E}[X] - 1.1 \mathbf{E}\left[X \wedge \frac{500}{1.1}\right] = 110 - 110\left(1 - e^{-500/110}\right) \\
= 110e^{-500/110} = \boxed{1.16769}
\end{array}
$$

You can also recognize the distribution as exponential and use the tables.

50.35. For Group R, we want $e(500)$. Using formula (50.10), this is $\frac{2000 + 500}{1} = 2500$.
For Group S, we want $200 + e(200) = 200 + \frac{3000 + 200}{1} = 3400$. The difference is $3400 - 2500 = \boxed{900}$. (C)

50.36. The new $\theta$ is $1.2(1500) = 1800$. Using the tables,

$$
\mathbf{E}[X \wedge 100] = \frac{1800}{3}\left(1 - \left(\frac{1800}{1900}\right)^3\right) = 89.8382
$$

$$
\mathbf{E}[X] = \frac{1800}{3} = 600
$$

$$
\mathbf{E}\left[(X - 100)_+\right] = 600 - 89.8382 = \boxed{510.1618} \quad (\mathbf{D})
$$

50.37. The weighted average of the payment per payment is not the payment per payment for the mixture! What is true is that the weighted average of the payment per loss is the payment per loss of the mixture, and the weighted average of the distribution function is the distribution of the mixture. We must compute the average payment per payment of the mixture as the quotient of the average payment per loss over the complement of the distribution function.

We use the fact that for a Pareto, $e(d) = (\theta + d) / (a - 1)$, where $e(x)$ is average payment per payment with a deductible $d$. Therefore, average payment per loss with a deductible $d$ is

$$
e(d)\left(1 - F(d)\right) = \left(\frac{\theta + d}{a - 1}\right)\left(\frac{\theta}{\theta + d}\right)^a
$$

Let $w$ be the weight on the first distribution. We have that the payment per loss with $d = 500$ for the mixture is

$$
w\left(\frac{1000 + 500}{2 - 1}\right)\left(\frac{1000}{1000 + 500}\right)^2 + (1 - w)\left(\frac{2000 + 500}{3 - 1}\right)\left(\frac{2000}{2000 + 500}\right)^3 = \left(666\frac{2}{3} - 640\right)w + 640
$$

and $1 - F(d)$ for the mixture is

$$
w\left(\frac{1000}{1000 + 500}\right)^2 + (1 - w)\left(\frac{2000}{2000 + 500}\right)^3 = \left(\frac{4}{9} - 0.512\right)w + 0.512
$$

The quotient of the first of these over the second is payment per payment for the mixture. Let's equate this to 1471.63 and solve for $w$.

$$
\begin{array}{l}
\left(26\frac{2}{3}\right)w + 640 = 1471.63\left(\left(\frac{4}{9} - 0.512\right)w + 0.512\right) = -99.41678w + 753.47456 \\
w = \frac{113.4746}{126.0834} = 0.9
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 992 -->

50. DEDUCTIBLES

Let's calculate the quotient with a deductible of 600.

$$
x = \frac {1 6 0 0 \left(\frac {5}{8}\right) ^ {2} (0 . 9) + 1 3 0 0 \left(\frac {1 0}{1 3}\right) ^ {3} (0 . 1)}{\left(\frac {5}{8}\right) ^ {2} (0 . 9) + \left(\frac {1 0}{1 3}\right) ^ {3} (0 . 1)} = \boxed {1 5 6 5. 6 1}
$$

50.38. This is a mixture distribution, and we want  $\operatorname{Pr}(X > 750)$ . Probabilities are weighted probabilities of the component distributions. For  $\theta = 400$ ,  $\operatorname{Pr}(X_1 > 750) = 1 - \frac{(750/400)^2}{1 + (750/400)^2} = 0.221453$ . For  $\theta = 600$ ,  $\operatorname{Pr}(X_2 > 750) = 1 - \frac{(750/600)^2}{1 + (750/600)^2} = 0.390244$ . Then  $0.3(0.221453) + 0.7(0.390244) = \boxed{0.339607}$ . (B)

50.39. The question asks for average payment per payment, although the language is somewhat unclear.

$$
\begin{array}{l} \Pr (\text {claim}) = 1 - 0. 1 = 0. 9 \\ \mathbf {E} [ \text {claim} ] = \int_ {1} ^ {3} 0. 1 (x - 1) \mathrm {d} x + \int_ {3} ^ {5} 0. 2 (x - 1) \mathrm {d} x + \int_ {5} ^ {1 0} 0. 0 3 (x - 1) \mathrm {d} x + 0. 1 5 (9) \\ = 0. 2 (1) + 0. 4 (3) + 0. 1 5 (6. 5) + 1. 3 5 = 3. 7 2 5 \\ \end{array}
$$

Average claim  $= 3.725 / 0.9 = \boxed{4.14}$  (C)

Another way to calculate the expected payment per loss is to use the usual trick for uniform distributions: use double expectation and the fact that on any uniform interval the mean is the midpoint. The probability that the loss is in the interval (1,3) is  $2(0.1) = 0.2$ . The probability that the loss is in the interval (3,5) is  $2(0.2) = 0.4$ . The probability that the loss is in the interval (5,10) is  $5(0.03) = 0.15$ . The probability that the loss is greater than 10 is  $0.03(5) = 0.15$ . So the average payment per loss is

$$
\mathbf {E} [ \text {claim} ] = 0. 2 (2 - 1) + 0. 4 (4 - 1) + 0. 1 5 (7. 5 - 1) + 0. 1 5 (1 0 - 1) = 3. 7 2 5
$$

50.40. The payments after the deductible have the following distribution:

|  Payment | Probability  |
| --- | --- |
|  0 | 0.50  |
|  100 | 0.30  |
|  400 | 0.10  |
|  900 | 0.10  |

Let  $Y$  be the payment for one employee.

$$
\mathbf {E} [ Y ] = 0. 3 0 (1 0 0) + 0. 1 0 (4 0 0) + 0. 1 0 (9 0 0) = 1 6 0
$$

$$
\mathbf {E} [ Y ^ {2} ] = 0. 3 0 (1 0 0 ^ {2}) + 0. 1 0 (4 0 0 ^ {2}) + 0. 1 0 (9 0 0 ^ {2}) = 1 0 0, 0 0 0
$$

$$
\operatorname {V a r} (Y) = 1 0 0, 0 0 0 - 1 6 0 ^ {2} = 7 4, 4 0 0
$$

The  $95^{\mathrm{th}}$  percentile is  $50(160) + 1.645\sqrt{50(74,400)} = \boxed{11,173}$ . (D)

50.41. For a gamma distribution, the coefficient of variation is  $\frac{\sqrt{\alpha}\theta}{\alpha\theta} = \frac{1}{\sqrt{\alpha}}$ . Thus  $\alpha = 1$  and  $\theta = 1,000,000$ . The distribution is exponential since  $\alpha = 1$ . For an exponential,  $e_X(x) = \mathbf{E}[X]$  for any  $x$ , so  $e(2,000,000) = 1,000,000$ . Then

$$
\mathbf {E} \left[ (X - 2, 0 0 0, 0 0 0) _ {+} \right] = 1, 0 0 0, 0 0 0 (1 - F (2, 0 0 0, 0 0 0)) = 1, 0 0 0, 0 0 0 e ^ {- 2} = \boxed {1 3 5, 3 3 5. 2 8} \quad (\mathbf {B})
$$

50.42. We want the expected payment per payment. Notice that the payment per loss is  $x$  if  $x < 5000$  but 0 if  $x \geq 5000$ . What you have in your tables,  $\mathbf{E}[X \wedge 5000]$ , represents the expectation of a payment per loss of  $x$  if  $x < 5000$  and 5000 if  $x \geq 5000$ . The expectation we need is therefore  $\mathbf{E}[X \wedge 5000]$  minus 5000 times the probability that the loss is greater than 5000, or  $\mathbf{E}[X \wedge 5000] - 5000(1 - F(5000))$ , which is

$$
e ^ {8. 4 4 3 + 1. 2 3 9 ^ {2} / 2} \Phi \left(\frac {\ln 5 0 0 0 - 8 . 4 4 3 - 1 . 2 3 9 ^ {2}}{1 . 2 3 9}\right) = 1 0 0 0 0 \Phi (- 1. 1 8) = 1 1 9 0.
$$

The expected payment per payment is 1190 divided by  $F(5000) = \Phi \left( \frac{\ln 5000 - 8.443}{1.239} \right) = \Phi (0.06) = 0.5239$ . This quotient is  $1190 / 0.5239 = \boxed{2271}$ . (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 993 -->

EXERCISE SOLUTIONS FOR LESSON 50
971

50.43. The expected payment per loss (we'll call it $Y^{L}$) is

$$
\begin{array}{l}
\mathbf{E}[Y^{L}] = \int_{4}^{10} (0.02x)(x - 4)\mathrm{d}x \\
= 0.02 \left[ \frac{x^{3}}{3} - 2x^{2} \right]_{4}^{10} \\
= 0.02 \left[ \frac{10^{3}}{3} - 200 - \frac{4^{3}}{3} + 32 \right] = 2.88 \\
\end{array}
$$

The probability that a loss is greater than 4 is

$$
\Pr(X > 4) = \int_{4}^{10} 0.02x\mathrm{d}x = 0.01(10^{2} - 4^{2}) = 0.84
$$

The expected value of $Y^{P}$ is the quotient, $2.88 / 0.84 = \boxed{3.4286}$. (E)

50.44. Because of the deductible, losses of 100, 200, or 300 are translated into claims of 0, 50, or 150. We eliminate 0. If we let $X$ be the loss size, the modified probability of 50, the conditional probability of 50 given that a claim is made, is $\operatorname{Pr}(Y^P = 50) = \operatorname{Pr}(X = 200 \mid X > 100) = 0.2 / 0.8 = 0.25$, and the probability of 150 is 0.75. By the Bernoulli shortcut, $\operatorname{Var}(Y^P) = (0.25)(0.75)(150 - 50)^2 = \boxed{1875}$. (B)

50.45. The probability that a loss is less than $x$ is

$$
F(x) = \int_{0}^{x} 2u\,\mathrm{d}u = u^{2}
$$

If the probability is 0.64, then $x^{2} = 0.64$ so $x = 0.8$. Since the payment is less than 0.5, the deductible must be $0.8 - 0.5 = \boxed{0.3}$. (C)

50.46. For Type Q policies,

$$
\begin{array}{l}
\mathbf{E}[X \wedge 3000] = \frac{\theta}{\alpha - 1} \left(1 - \left(\frac{\theta}{3000 + \theta}\right)^{\alpha - 1}\right) \\
= 1000 \left(1 - \left(\frac{2000}{5000}\right)^{2}\right) \\
= 1000(0.84) \\
\end{array}
$$

For Type R policies,

$$
\mathbf{E}[X] - \mathbf{E}[X \wedge d] = 1000 \left(\frac{2000}{2000 + d}\right)^{2}
$$

Equating the two,

$$
\begin{array}{l}
\left(\frac{2000}{2000 + d}\right)^{2} = 0.84 \\
\frac{2000}{2000 + d} = \sqrt{0.84} = 0.916515 \\
d = 2000 \left(\frac{1 - 0.916515}{0.916515}\right) = \boxed{182.18} \quad \text{(D)} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 994 -->

50. DEDUCTIBLES

# Quiz Solutions

50-1. The expected value of losses, $X$, is $0.75(1000) + 0.25(2000) = 1250$. The limited expected value at 500 is a weighted average of $\mathbf{E}[X \wedge 500]$ for each coverage.

$$
\mathbf {E} [ X \wedge 5 0 0 ] = 0. 7 5 (1 0 0 0) (1 - e ^ {- 5 0 0 / 1 0 0 0}) + 0. 2 5 (2 0 0 0) (1 - e ^ {- 5 0 0 / 2 0 0 0}) = 0. 7 5 (3 9 3. 4 7) + 0. 2 5 (4 4 2. 4 0) = 4 0 5. 7 0
$$

The survival function at 500 is

$$
S (5 0 0) = 0. 7 5 e ^ {- 5 0 0 / 1 0 0 0} + 0. 2 5 e ^ {- 5 0 0 / 2 0 0 0} = 0. 6 4 9 5 9 8
$$

Therefore, the expected payment per payment is $(1250 - 405.70) / 0.649598 = 1299.72$.

![img-2.jpeg](_assets/Lesson 50 - Deductibles/p994-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 995 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Self-reflection is a means to observe and analyze oneself in order to grow as a person and actuary!

Get off to a new start - come out of your shell.

![img-3.jpeg](_assets/Lesson 50 - Deductibles/p995-i0-img-3.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 996 -->

^{}[]
