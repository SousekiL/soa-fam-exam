<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 11 Policy Deductible I - The Cost Per Loss -->



<!-- page 162 -->

# Section 11

## Policy Deductible I - The Cost Per Loss

The material in this section relates to Sections 8.2 and 8.3 of “Loss Models”.

The suggested time for this section is 2 hours.

### 11.1 Ordinary Policy Deductible $d$ and Cost Per Loss

If the ground up loss amount $X$ is greater than the deductible $d$, the insurer will make a payment of $X - d$, the difference between the loss amount $X$ and $d$. If the ground up loss amount is below the deductible, the insurer pays 0. This coverage modification is referred to as an ordinary deductible $d$, often just referred to as policy deductible $d$. The amount paid by the insurer is called the cost per loss (also called the left censored and shifted variable), and is denoted $Y_{L}$ or $(X - d)_{+}$.

|  Policy deductible $d$, cost per loss  |
| --- |
|  Amount paid by insurer = cost per loss  |
|  = left-censored and shifted random variable  |
|  $Y_{L} = (X - d)_{+} = \begin{cases} 0 & \text{if } X \leq d \\ X - d & \text{if } X > d \end{cases} = \max \{X - d, 0\}$  |

The usual interpretation of the cost per loss variable is that $X$ represents a loss and $d$ is the deductible applied to determine the insurance payment. No insurance payment is made for losses below the deductible $d$, but for losses that are larger than the deductible, the insurance pays $X - d$, the loss amount in excess of the deductible.

Note that

$$
(X \wedge d) + (X - d)_{+} = X \tag{11.2}
$$

This relationship can be explained as follows. If $X \leq d$ then $X \wedge d = X$, the full loss amount, and $(X - d)_{+} = 0$. If $X > d$ then $X \wedge d = d$ and $(X - d)_{+} = X - d$. In the first case the combined total is $X + 0 = X$, and in the second case the combined total is $X - d + d = X$, so we see that no matter whether the loss is smaller or larger than $d$, the combined total $(X \wedge d) + (X - d)_{+}$ is equal to $X$.

It follows that

$$
(X - d)_{+} = X - (X \wedge d). \tag{11.3}
$$

Therefore, for two insurance policies, one with limit $d$ and one with deductible amount $d$, the insurance payments would combine to pay the entire loss no matter what the size of the loss is.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 163 -->

148 Section 11 Policy Deductible I - The Cost Per Loss

When an ordinary deductible of $d$ is applied, the cost per loss $Y_L$ will have a discrete point of probability at $Y_L = 0$ because the insurer pays 0 when the loss $X$ is $\leq d$. Thus,

$P[Y_L = 0] = P[X \leq d] = F_X(d)$. The Loss Models book identifies the pdf of the cost per loss random variable. There has been very little reference on exam questions to pdf’s of random variables related to policy limits and policy deductibles.

The pdf and cdf of $Y_L$, the cost per loss, are

$$
f_{Y_L}(y) = \begin{cases} F_X(d) &amp; \text{if } y = 0 \\ f_X(y + d) &amp; \text{if } y > 0 \end{cases}, \quad F_{Y_L}(y) = \begin{cases} F_X(d) &amp; \text{if } y = 0 \\ F_X(y + d) &amp; \text{if } y > 0 \end{cases}.
$$

## Expected cost per loss

When a loss occurs, the average amount paid by the insurance is $E[Y_L] = E[(X - d)_+]$. This is the expected cost per loss. Note that some losses (those below $d$) result in a payment of 0 by the insurer.

|  Expected Cost Per Loss With Deductible $d$  |
| --- |
|  $$ (X - d)_+ = \text{max}(X - d, 0) = \begin{cases} 0 & \text{if } X < d \\ X - d & \text{if } X \geq d \end{cases} = X - (X \wedge d) $$  |
|  Expected cost per loss = $ECL = E[(X - d)_+] = E[Y_L]$  |
|  $$ = \int_d^\infty (x - d) \times f(x) \, dx \text{(continuous X)} \quad \text{(11.4)} $$  |
|  $$ = \sum_{x_i > d} (x_i - d) \times p(x_i) \text{(discrete X)} \quad \text{(11.5)} $$  |
|  It is possible to show that for any loss variable $X > 0$ (continuous or discrete)  |
|  $$ E[(X - d)_+] = E[X] - E[X \wedge d] = \int_d^\infty [1 - F(x)] \, dx = \int_d^\infty S(x) \, dx \quad \text{(11.6)} $$  |

We know that for $X \geq 0$, the mean can be formulated as

$$
E[X] = \int_0^\infty [1 - F(x)] \, dx.
$$

Recall from Section 10 that the limited expected loss can be formulated as

$$
E[X \wedge d] = \int_0^d [1 - F(x)] \, dx.
$$

Then,

$$
E[X] = \int_0^d [1 - F(x)] \, dx + \int_d^\infty [1 - F(x)] \, dx = E[X \wedge d] + E[(X - d)_+].
$$

This is consistent with the earlier observation that $X = (X \wedge d) + (X - d)_+$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 164 -->

11.1 Ordinary Policy Deductible $d$ and Cost Per Loss
149

## Example 11.1.

Find the pdf, cdf and expected value of the cost per loss when there is an ordinary deductible of $d$ in each of the following cases.

(a) $X$ is exponential with mean $\theta$.

(b) $X$ has a uniform distribution on $(0,\theta)$, where $d < \theta$.

### Solution.

(a) $f_{Y_L}(y) = \left\{ \begin{array}{ll} F_X(d) &amp; \text{if } y = 0 \\ f_X(y + d) &amp; \text{if } y > 0 \end{array} \right. = \left\{ \begin{array}{ll} 1 - e^{-d / \theta} &amp; \text{if } y = 0 \\ \frac{1}{\theta} \times e^{-(y + d) / \theta} &amp; \text{if } y > 0 \end{array} \right.$

$$
F_{YL}(y) = \left\{ \begin{array}{ll} F_X(d) &amp; \text{if } y = 0 \\ F_X(y + d) &amp; \text{if } y > 0 \end{array} \right. = \left\{ \begin{array}{ll} 1 - e^{-d / \theta} &amp; \text{if } y = 0 \\ 1 - e^{-(y + d) / \theta} &amp; \text{if } y > 0 \end{array} \right.
$$

The formulation

$$
E \left[ Y _ {L} \right] = \int_ {d} ^ {\infty} (x - d) \times f (x) d x = \int_ {d} ^ {\infty} (x - d) \times \frac {1}{\theta} \times e ^ {- x / \theta} d x
$$

requires integration by parts. That can be avoided in this case by using

$$
E \left[ Y _ {L} \right] = E \left[ (X - d) _ {+} \right] = \int_ {d} ^ {\infty} [ 1 - F _ {X} (x) ] d x = \int_ {d} ^ {\infty} e ^ {- x / \theta} d x = \theta e ^ {- d / \theta}.
$$

Alternatively, $E\left[Y_{L}\right] = E\left[(X - d)_{+}\right] = E[X] - E[X \wedge d]$.

From the FAM Exam table we have $E[X \wedge d] = \theta \left(1 - e^{-d / \theta}\right)$, so that

$$
E \left[ (X - d) _ {+} \right] = \theta - \theta \left(1 - e ^ {- d / \theta}\right) = \theta e ^ {- d / \theta}.
$$

(b) $f_{Y_L}(y) = \left\{ \begin{array}{ll} F_X(d) &amp; \text{if } y = 0 \\ f_X(y + d) &amp; \text{if } y > 0 \end{array} \right. = \left\{ \begin{array}{ll} \frac{d}{\theta} &amp; \text{if } y = 0 \\ \frac{1}{\theta} &amp; \text{if } 0 < y < \theta - d \end{array} \right.$

$$
F_{Y_L}(y) = \left\{ \begin{array}{ll} F_X(d) &amp; \text{if } y = 0 \\ F_X(y + d) &amp; \text{if } y > 0 \end{array} \right. = \left\{ \begin{array}{ll} \frac{d}{\theta} &amp; \text{if } y = 0 \\ \frac{y + d}{\theta} &amp; \text{if } 0 < y < \theta - d \\ 1 &amp; \text{if } y \geq \theta - d \end{array} \right.
$$

$E\left[Y_{L}\right] = \int_{d}^{\infty}(x - d)\times f_{X}(x)dx = \int_{d}^{\theta}(x - d)\times \frac{1}{\theta} dx = \frac{(\theta - d)^{2}}{2\theta}$

(no integration parts needed for this distribution).

Alternatively $E\left[Y_{L}\right] = \int_{d}^{\theta}\left[1 - F_{X}(x)\right]dx = \int_{d}^{\theta}\left[1 - \frac{x}{\theta}\right]dx = \theta -d - \frac{\theta^{2} - d^{2}}{2\theta} = \frac{(\theta - d)^{2}}{2\theta}$.

Also, $E\left[Y_{L}\right] = E\left[(X - d)_{+}\right] = E[X] - E[X \wedge d]$

and from Example 11.2 we have $E[X \wedge d] = d - \frac{d^2}{2\theta}$, so that

$$
E \left[ Y _ {L} \right] = E \left[ (X - d) _ {+} \right] = E [ X ] - E [ X \wedge d ] = \frac {\theta}{2} - \left(d - \frac {d ^ {2}}{2 \theta}\right) = \frac {\theta^ {2} - 2 d \theta + d ^ {2}}{2 \theta} = \frac {(\theta - d) ^ {2}}{2 \theta}.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 165 -->

150
Section 11 Policy Deductible I - The Cost Per Loss

## Variance of Cost Per Loss $Y_L$ With Deductible $d$

The variance of the cost per loss is

$$
\operatorname{Var} \left[ (X - d)_+ \right] = \operatorname{Var} \left[ Y_L \right] = E \left[ Y_L^2 \right] - \left(E \left[ Y_L \right]\right)^2 = E \left[ (X - d)_+^2 \right] - \left(E \left[ (X - d)_+ \right]\right)^2. \tag{11.7}
$$

There are a couple of ways in which we can find this variance.

For many of the distributions in the FAM Exam table we are given formulations for $E\left[X^k\right]$ and $E\left[(X \wedge d)^k\right]$ (the $k$th moment and the $k$th limited moment). We can use these formulations to find

$$
E \left[ Y_L \right] = E \left[ (X - d)_+ \right] = E[X] - E[X \wedge d].
$$

It can also be shown that

$$
E \left[ Y_L^2 \right] = E \left[ (X - d)_+^2 \right] = E \left[ X^2 \right] - E \left[ (X \wedge d)^2 \right] - 2d[E[X] - E[X \wedge d]]. \tag{11.8}
$$

which makes use of the formulations in the FAM Exam table of distributions.

**Note that it is not true that $E\left[(X - d)_+^2\right] = E\left[X^2\right] - E\left[(X \wedge d)^2\right]$.**

**Example 11.2.** Find the variance of the cost per loss when there is an ordinary deductible of $d$ in each of the following cases.

(a) $X$ is exponential with mean $\theta$.

(b) $X$ has a uniform distribution on $(0, \theta)$, where $d < \theta$.

## Solution.

(a) In Example 11.1 we have seen that $E[Y_L] = \theta e^{-d / \theta}$.

From Equation 11.8, we have $E[Y_L^2] = \int_0^\infty (x - d)^2 \times \frac{1}{\theta} \times e^{-x / \theta} dx$.

Using the change of variable $z = x - d$, this integral becomes

$$
\int_0^\infty z^2 \times \frac{1}{\theta} \times e^{-(z + d) / \theta} dz = e^{-d / \theta} \times \int_0^\infty z^2 \times \frac{1}{\theta} \times e^{-z / \theta} dz
$$

But $\int_0^\infty z^2 \times \frac{1}{\theta} \times e^{-z / \theta} dz$ is the second moment of an exponential random variable with mean $\theta$, which is $2\theta^2$.

Therefore, $E[Y_L^2] = 2\theta^2 e^{-d / \theta}$.

The variance of $Y_L$ is $E[Y_L^2] - (E[Y_L])^2 = 2\theta^2 e^{-d / \theta} - (\theta e^{-d / \theta})^2 = \theta^2 e^{-d / \theta}(2 - e^{-d / \theta})$.

In the FAM Exam table for the exponential distribution, the formulation for $E[(X \wedge d)^2]$ involves the partial gamma function, which would require integration by parts. We can avoid the integration by parts using the change of variable approach shown above. A little later when we consider the cost per payment random variable, we will see that for some distributions (the exponential is one), we can avoid integration altogether if we are familiar with some additional relationships.

(b) From Example 11.2 we have $E[Y_L] = \frac{(\theta - d)^2}{2\theta}$.

$$
E \left[ Y_L^2 \right] = \int_d^\theta (x - d)^2 \times \frac{1}{\theta} dx = \frac{(\theta - d)^3}{3\theta}. \text{ Then } \operatorname{Var} \left[ Y_L \right] = \frac{(\theta - d)^3}{3\theta} - \left[ \frac{(\theta - d)^2}{2\theta} \right]^2
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 166 -->

11.2 Modeling Bonus Payments
151

Example 11.3. $N$ has a Poisson distribution with a mean of 3. Find $E[(N - 2)_+]$ and $\operatorname{Var}[N \wedge 3]$.

Solution.

$$
N \wedge 3 = \left\{ \begin{array}{l l} 0 &amp; P (N = 0) = e ^ {- 3} \\ 1 &amp; P (N = 1) = 3 e ^ {- 3} \\ 2 &amp; P (N = 2) = \frac {3 ^ {2} e ^ {- 3}}{2 !} = 4. 5 e ^ {- 3} \\ 3 &amp; P (N \geq 3) = 1 - 8. 5 e ^ {- 3} \end{array} \right.
$$

$$
E [ N \wedge 3 ] = 3 e ^ {- 3} + 2 \times 4. 5 e ^ {- 3} + 3 \times (1 - 8. 5 e ^ {- 3}) = 3 - 1 3. 5 e ^ {- 3} = 2. 3 2 7 9.
$$

$$
E \left[ (N \wedge 3) ^ {2} \right] = 3 e ^ {- 3} + 2 ^ {2} \times 4. 5 e ^ {- 3} + 3 ^ {2} \times (1 - 8. 5 e ^ {- 3}) = 9 - 5 5. 5 e ^ {- 3} = 6. 2 3 6 8.
$$

$$
\operatorname {V a r} [ N \wedge 3 ] = 6. 2 3 6 8 - 2. 3 2 7 9 ^ {2} = 0. 8 2.
$$

$$
E \left[ (X - 2) _ {+} \right] = E [ X ] - E [ X \wedge 2 ] = 3 - \left[ 3 e ^ {- 3} + 2 \times (1 - 4 e ^ {- 3}) \right] = 1. 2 4 8 9.
$$

Loss elimination ratio (LER), $\frac{E[X\wedge d]}{E[X]}$

The loss elimination ratio is the average fraction of $E[X]$ that is saved by the insurer if a deductible of $d$ is imposed. $E[X]$ is the expected loss with no deductible, and $E[X] - E[X \wedge d]$ is the expected payment with a deductible of $d$. Therefore, the average amount by which expected cost per loss is reduced when the deductible is included is $E[X \wedge d]$. The average fraction of $E[X]$ by which the expected payment is reduced when the deductible is included is $\frac{E[X \wedge d]}{E[X]}$.

11.2 Modeling Bonus Payments

There have been a few Exam questions that relate to a bonus payment made if losses are below a certain level. The following comments discuss this concept in a general way.

Suppose that $X$ is a loss random variable. Suppose that a risk manager receives a bonus equal to the amount by which the loss is less than some specified limit $u$. If the loss is above $u$, there is no bonus. We can formulate the bonus as

$$
\text {B o n u s} = \left\{ \begin{array}{l l} u - X &amp; \text {i f} 0 <   X \leq u \\ 0 &amp; \text {i f} X > u \end{array} . \right. \tag {11.9}
$$

An important observation is that the bonus is equal to $\text{Bonus} = u - (X \wedge u)$ and the expected bonus is

$$
E [ \text {B o n u s} ] = u - E [ X \wedge u ]. \tag {11.10}
$$

If the bonus is equal to the fraction $c$ of the amount by which the loss is less than $u$, then $\text{Bonus} = c \times [u - (X \wedge u)]$ and the expected bonus is $E[\text{Bonus}] = c \times [u - E[X \wedge u]]$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 167 -->

152
Section 11 Policy Deductible I - The Cost Per Loss

Example 11.4. ☐ A risk manager receives a bonus of 25% of the amount by which the loss is below 150. The loss is uniformly distributed between 0 and 200. Find the expected value and variance of the bonus received by the risk manager.

**Solution.**

The bonus is Bonus = $\begin{cases} 0.25 \times (150 - X) &amp; \text{if } 0 < X \leq 150 \\ 0 &amp; \text{if } X > 150 \end{cases}$

The pdf of the ground up loss $X$ is $f_{X}(x) = \frac{1}{200} = 0.005$ for $0 < x < 200$.

The expected bonus is $0.25 \times \int_{0}^{150} (150 - x) \times 0.005 \, dx = 14.0625$.

Note that this can also be formulated as $E[\text{Bonus}] = 0.25 \times (150 - E[X \wedge 150]) = 14.0625$.

The second moment of the Bonus is

$$
E \left[ \text{Bonus}^2 \right] = \int_{0}^{150} 0.25^2 \times (150 - x)^2 \times 0.005 \, dx = 351.5625.
$$

The variance of the bonus is $351.5625 - (14.0625)^2 = 153.8$. ☐

## 11.3 Franchise Deductible

☐ A variation on the concept of a deductible amount is the franchise deductible $d$. As with the ordinary deductible, for a loss of amount $X \leq d$, the insurer pays nothing. In the case of a franchise deductible, for a loss of amount $X > d$, the insurer pays the full loss amount $X$ (not just $X - d$, the loss amount that is in excess of the deductible).

|  Franchise deductible $d$  |
| --- |
|  Amount paid by insurer = $\begin{cases} 0 & \text{if } X \leq d \\ X & \text{if } X > d \end{cases}$  |
|  Expected cost per loss = $\int_{d}^{\infty} x f_{X}(x) \, dx$  |
|  = $E[(X - d)_+] + d[1 - F_{X}(d)]$  |

Note that the franchise deductible has the same insurance payment of 0 as the ordinary deductible for losses below $d$, but the franchise deductible pays $X = (X - d) + d$, which is the ordinary deductible payment of $X - d$ plus a payment of $d$ if the loss is above $d$. Therefore, the expected franchise deductible payment should be equal to the expected ordinary deductible payment plus $d \times P[X > d] = d \times [1 - F_{X}(d)]$. This is reflected in Equation 11.12 above.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 168 -->

11.3 Franchise Deductible
153

Example 11.5. ☑ For franchise deductible $d$ find the expected cost per loss in each of the following cases.

(a) $X$ is exponential with mean $\theta$.

(b) $X$ has a uniform distribution on $(0, \theta)$, where $d < \theta$.

Solution.

(a) If $d$ is a franchise deductible, then the expected cost per loss is

$$
E \left[ (X - d)_+ \right] + d \left[ 1 - F_X(d) \right] = \theta e^{-d/\theta} + d e^{-d/\theta} = (d + \theta) e^{-d/\theta}.
$$

(b) If $d$ is a franchise deductible, then the expected cost per loss is

$$
\frac{(\theta - d)^2}{2\theta} + d \left[ 1 - \frac{d}{\theta} \right] = \frac{\theta^2 - d^2}{2\theta}.
$$

☐

There has been little direct reference to franchise deductible on the exam. However, the concept is closely related to Conditional Tail Expectation that will be considered later on in this study manual under the Risk Measures topic.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 169 -->

154
Section 11 Policy Deductible I - The Cost Per Loss

# Section 11 Problem Set

## Policy Deductible I - The Cost Per Loss

1.  A company has annual losses that can be described by the continuous random variable $X$, with density function $f(x)$. The company wishes to obtain insurance coverage that covers annual losses above a deductible. The company is trying to choose between deductible amounts $d_1$ and $d_2$, where $d_1 < d_2$. With deductible $d_1$ the expected annual losses that would not be covered by insurance is $E_1$, and with deductible $d_2$ the expected annual losses that would not be covered by insurance is $E_2$. Which of the following is the correct expression for $E_2 - E_1$?

(A) $\int_{d_1}^{d_2} x \times f(x) \, dx$
(B) $(d_2 - d_1) \times [F(d_2) - F(d_1)$)
(C) $\int_{d_1}^{d_2} x \times f(x) \, dx + (d_2 - d_1) \times [F(d_2) - F(d_1)]$
(D) $\int_{d_1}^{d_2} x \times f(x) \, dx + (d_2 - d_1)$
(E) $\int_{d_1}^{d_2} x \times f(x) \, dx + (d_2 - d_1) - [d_2 \times F(d_2) - d_1 \times F(d_1)]$

2.  The continuous random variable $X$ has pdf $f(x) = \begin{cases} 0.005x &amp; 0 \leq x \leq 20 \\ 0 &amp; \text{otherwise} \end{cases}$. Find the mean and variance of the left-censored and shifted variable $(X - 10)_+$.

3.  An insurer will pay the amount of a loss in excess of a deductible amount $\alpha$. Suppose that the loss amount has a continuous uniform distribution between 0 and $C > \alpha$. When a loss occurs, let the expected payout on the policy be $f(\alpha)$. Find $f'(\alpha)$.

(A) $\frac{\alpha}{C}$

(B) $-\frac{\alpha}{C}$

(C) $\frac{\alpha}{C} + 1$

(D) $\frac{\alpha}{C} - 1$

(E) $1 - \frac{\alpha}{C}$

4.  You are given:

(i) Losses follow an exponential distribution with the same mean in all years.

(ii) The loss elimination ratio this year is $70\%$.

(iii) The ordinary deductible for the coming year is $4/3$ of the current deductible. Compute the loss elimination ratio for the coming year.

(A) $70\%$

(B) $75\%$

(C) $80\%$

(D) $85\%$

(E) $90\%$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 170 -->

Section 11 Problem Set
155

5. ☐ A claim severity distribution is exponential with mean 1000. An insurance company will pay the amount of each claim in excess of a deductible of 100. Calculate the variance of the amount paid by the insurance company for one claim, including the possibility that the amount paid is 0.

(A) 810,000
(B) 860,000
(C) 900,000
(D) 990,000
(E) 1,000,000

6. ☐ Losses have an exponential distribution with a mean of 1,000. There is a deductible of 500. The insurer wants to double the loss elimination ratio. Determine the new deductible that achieves this.

(A) 219
(B) 693
(C) 1,046
(D) 1,193
(E) 1,546

7. ☐ $(X - d)_{+} = \begin{cases} 0 &amp; \text{if } X < d \\ X - d &amp; \text{if } X \geq d \end{cases}$

For random loss $X$: $P[X = 3] = P[X = 12] = 0.5$ and $E[(X - d)_{+}] = 3$. Determine $d$.

(A) 4.5
(B) 5.0
(C) 5.5
(D) 6.0
(E) 6.5

8. ☐ A random loss is uniformly distributed over $(0, 80)$. Two types of insurance are available.

|  Coverage | Premium  |
| --- | --- |
|  Ordinary deductible 10 | Insurer's expected claim plus 14.6  |
|  Complete | Insurer's expected claim multiplied by $(1 + k)$  |

The two premiums are equal. Determine $k$.

(A) 0.07
(B) 0.09
(C) 0.11
(D) 0.13
(E) 0.15

9. ☐ The graph of the density function for losses is:

![img-0.jpeg](_assets/Section 11 Policy Deductible I - The Cost Per Loss/p170-i0-img-0.jpeg)
Loss Amount, $x$

Calculate the loss elimination ratio for an ordinary deductible of 20.

(A) 0.2
(B) 0.24
(C) 0.28
(D) 0.32
(E) 0.36

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 171 -->

156
Section 11 Policy Deductible I - The Cost Per Loss

10. ☑ Total hospital claims for a health plan were previously modeled by a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 500$. The health plan begins to provide financial incentives to physicians by paying a bonus of $50\%$ of the amount by which total hospital claims are less than 500. No bonus is paid if total claims exceed 500. Total hospital claims for the health plan are now modeled by a new Pareto distribution with $\alpha = 2$ and $\theta = K$. The expected claims plus the expected bonus under the revised model equals expected claims under the previous model. Calculate $K$.

(A) 250
(B) 300
(C) 350
(D) 400
(E) 450

11. ☑ Which of the following is a correct expression for $\int_{d}^{u} x \times f(x) \, dx$ for $d < u$?

(A) $E[X \wedge u] - E[X \wedge d]$
(B) $E[X \wedge u] - E[X \wedge d] - (u - d) \times [F(u) - F(d)]$
(C) $E[X \wedge u] - E[X \wedge d] + (u - d) \times [F(u) - F(d)]$
(D) $(E[X \wedge u] - u \times [1 - F(u)]) - (E[X \wedge d] - d \times [1 - F(d)])$
(E) $(E[X \wedge u] + u \times [1 - F(u)]) - (E[X \wedge d] + d \times [1 - F(d)])$

12. ☑ Let $x$ be the random variable representing aggregate losses for an insured. $X$ follows a gamma distribution with a mean of $1 million and coefficient of variation of 1. An insurance policy pays for aggregate losses that exceed twice the expected value of $X$.

Calculate the expected loss for this policy.

(A) less than $100,000
(B) at least $100,000 but less than $200,000
(C) at least $200,000 but less than $300,000
(D) at least $300,000 but less than $400,000
(E) at least $400,000

13. ☑ High-Roller Insurance Company insures the cost of injuries to employees of ACME Dynamite Manufacturing, Inc.

- 30% of injuries are fatal and the rest are “Permanent Total” (PT). There are no other injury types.
- Fatal injuries follow a log-logistic distribution with $\theta = 400$ and $\gamma = 2$.
- PT injuries follow a log-logistic distribution with $\theta = 600$ and $\gamma = 2$.
- There is a $750 deductible per policy

Calculate the probability that an injury will result in a claim to High-Roller

(A) less than 30%
(B) at least 30% but less than 35%
(C) at least 35% but less than 40%
(D) at least 40% but less than 45%
(E) at least 45%

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 172 -->

Section 11 Problem Set
157

Use the following information for Questions 14 and 15. An insurer has excess-of-loss reinsurance on auto insurance. You are given:

(i) Total expected losses in the year 2001 are 10,000,000.
(ii) In the year 2001 individual losses have a Pareto distribution with
$$
F(x) = 1 - \left(\frac{2000}{x + 2000}\right)^2, \text{ for } x > 0
$$
(iii) Reinsurance will pay the excess of each loss over 3000 each year.
(iv) Each year, the re insurer is paid a ceded premium, $C_{year}$, equal to 110% of the expected losses covered by the reinsurance.
(v) Individual losses increase 5% each year due to inflation.
(vi) The frequency distribution does not change.

14. ☑ Calculate $C_{2001}$

(A) 2,200,000
(B) 3,300,000
(C) 4,400,000
(D) 5,500,000
(E) 6,600,000

15. ☑ Calculate $C_{2002}/C_{2001}$

(A) 1.04
(B) 1.05
(C) 1.06
(D) 1.07
(E) 1.08

16. ☑ An insurance company offers two types of polices. Type $Q$ and type $R$. Type $Q$ has non deductible, but a policy limit of 3,000. Type $R$ has no limit, but an ordinary deductible of $d$. Losses follow a Pareto distribution with $\theta = 2,000$ and $\alpha = 3$. Calculate the deductible $d$, such that both policies have the same expected cost per loss.

(A) Less than 50
(B) At least 50, but less than 100
(C) At least 100, but less than 150
(D) At least 150, but less than 200
(E) 200 or more

17. ☑ For an insurance:

(i) Losses have a density function
$$
f_X(x) =
\begin{cases}
0.02x &amp; \text{if } 0 < x < 10 \\
0 &amp; \text{elsewhere}
\end{cases}
$$

(ii) The insurance has an ordinary deductible of 4 per loss.
(iii) $Y^P$ is the claim payment per payment random variable.

Calculate $E[Y^P]$.

(A) 2.9
(B) 3.0
(C) 3.2
(D) 3.3
(E) 3.4

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 173 -->

158
Section 11 Policy Deductible I - The Cost Per Loss

18. ☑ Insurance agent Hunt N. Quotum will receive no annual bonus if the ratio of incurred losses to earned premiums for his book of business is 60% or more for the year. If the ratio is less than 60%, Hunt’s bonus will be a percentage of his earned premium equal to 15% of the difference between his ratio and 60%. Hunt’s annual earned premium is 800,000. Incurred losses are distributed according to the Pareto distribution, with $\theta = 500,000$ and $\alpha = 2$.

Calculate the expected value of Hunt’s bonus.

(A) 13,000
(B) 17,000
(C) 24,000
(D) 29,000
(E) 35,000

19. ☑ In year 2005, claim amounts have the following Pareto distribution:

$$
F(x) = 1 - \left(\frac{800}{x + 800}\right)^3
$$

The annual inflation rate is 8%. A franchise deductible of 300 will be implemented in 2006. Calculate the loss elimination ratio of the franchise deductible.

(A) Less than 0.15
(B) At least 0.15, but less than 0.20
(C) At least 0.20, but less than 0.25
(D) At least 0.25, but less than 0.30
(E) At least 0.30

20. ☑ The annual number of doctor visits for each individual in a family of 4 has a geometric distribution with mean 1.5. The annual numbers of visits for the family members are mutually independent. An insurance pays 100 per doctor visit beginning with the 4th visit per family. Calculate the expected payments per year for this family.

(A) 320
(B) 323
(C) 326
(D) 329
(E) 332

21. ☑ You are given:

(i) The frequency distribution for the number of losses for a policy with no deductible is negative binomial with $r = 3$ and $\beta = 5$.
(ii) Loss amounts for this policy follow the Weibull distribution with $\theta = 1000$ and $\gamma = 0.3$. Determine the expected number of payments when a deductible of 200 is applied.

(A) Less than 5
(B) At least 5, but less than 7
(C) At least 7, but less than 9
(D) At least 9, but less than 11
(E) At least 11

22. ☑ A loss random variable has a continuous uniform distribution between 0 and $100. An insurer will insure the loss amount above a deductible $c$. The variance of the amount that the insurer will pay is 69.75. Find $c$.

(A) 65
(B) 70
(C) 75
(D) 80
(E) 85

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 174 -->

Section 11 Problem Set
159

23. ☐ A farmer develops a model for his seeding season for a particular crop. The number of days in which crops can be seeded during the season has a Poisson distribution with a mean of 20. On a day suitable for seeding, the number of acres than can be seeded is either 1 or 2, each with probability 0.5. The farmer wishes to insure against a poor seeding season. The farmer purchases insurance which will pay if the number of acres seeded during the season is under 20. For each acre under 20 that is not seeded the insurance will pay 5000. $S$ represents that number of acres that will be seeded in the season. The farmer has determined that $E[(S - 20)_+] = 11.2$. Find the expected insurance payment.

(A) 4000
(B) 5000
(C) 6000
(D) 7000
(E) 8000

24. ☐ An insurance agent gets a bonus based on the underlying losses, $L$, from his book of business. $L$ follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 600,000$. His bonus, $B$, is calculated as $(650,000 - L)/3$ if this quantity is positive and 0 otherwise. Calculate his expected bonus.

(A) Less than 100,000
(B) At least 100,000, but less than 120,000
(C) At least 120,000, but less than 140,000
(D) At least 140,000, but less than 160,000
(E) At least 160,000

25. ☐ The Loss Elimination Ratio for a Pareto loss distribution $X$ with $\alpha = 4$ and ordinary deductible 100 is 0.578125. Find the mean of $X$.

(A) 50
(B) 100
(C) 150
(D) 200
(E) 250

26. ☐ A continuous loss random variable $X$ is uniformly distributed on the interval (0,100). If $X < 50$, a risk manager is paid a bonus equal to 50% of the difference between $X$ and 50. Find the variance of the bonus received by the risk manager.

(A) 63.1
(B) 64.1
(C) 65.1
(D) 66.1
(E) 67.1

27. ☐ A loss random variable has a lognormal distribution with $\mu = 4$ and $\sigma = 2$. Find the percentage change in the loss elimination ratio if the deductible is changed from 100 to 200.

(A) Less than 20%
(B) At least 20% but less than 40%
(C) At least 40% but less than 60%
(D) At least 60% but less than 80%
(E) At least 80%

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 175 -->

160 Section 11 Policy Deductible I - The Cost Per Loss

# Section 11 Problem Set Solutions

1.  $E_{1} = \int_{0}^{d_{1}}x\times f(x)dx + \int_{d_{1}}^{\infty}d_{1}\times f(x)dx = \int_{0}^{d_{1}}x\times f(x)dx + d_{1}\times [1 - F(d_{1})],$

and similarly,  $E_{2} = \int_{0}^{d_{2}}x\times f(x)dx + d_{2}\times [1 - F(d_{2})]$

Answer E

2.  $E[(X - 10)_+] = \int_{10}^{20}(x - 10)\times (0.005x)dx = \frac{25}{6},$

or alternatively,  $E[(X - 10)_+] = \int_{10}^{20}[1 - F(x)]dx = \int_{10}^{20}[1 - 0.0025x^2 ]dx = \frac{25}{6},$

or alternatively,  $E[(X - 10)_+] = E[X] - E[X \wedge 10] = \frac{40}{3} - \frac{55}{6} = \frac{25}{6}$ .

$E[(X - 10)_+^2 ] = \int_{10}^{20}(x - 10)^2\times (0.005x)dx = \frac{175}{6},$  and

$Var[(X - 10)_+] = E[(X - 10)_+^2 ] - (E[(X - 10)_+])^2 = \frac{175}{6} -(\frac{25}{6})^2 = \frac{425}{36} = 11.81.$

3.  $f(\alpha) = \int_{\alpha}^{C}(x - \alpha)\times \frac{1}{C} dx = \frac{(C - \alpha)^2}{2C}\to f'(\alpha) = \frac{\alpha}{C} -1.$

Answer D

4. Suppose that the exponential mean is  $E[X] = \theta$  in all years. From the distribution table we have  $E[X \wedge d] = \theta [1 - e^{-d / \theta}]$ . With deductible  $d$  this year, the loss elimination ratio this year is  $0.70 = \frac{E[X \wedge d]}{E[X]} = \frac{\theta[1 - e^{-d / \theta}]}{\theta} = 1 - e^{-d / \theta}$ . It follows that  $e^{-d / \theta} = 0.3$ .

In the coming year the deductible is  $4d / 3$  but the distribution of  $X$  remains the same, so that the loss elimination ratio in the coming year is

$$
\frac {E [ X \wedge (4 d / 3) ]}{E [ X ]} = \frac {\theta [ 1 - e ^ {- 4 d / 3 \theta} ]}{\theta} = 1 - e ^ {- 4 d / 3 \theta} = 1 - (e ^ {- d / \theta}) ^ {4 / 3} = 1 - (0. 3) ^ {4 / 3} = 0. 8 0.
$$

Answer C

5. We are asked to find the variance of the amount paid per loss,  $Y_{L} = (X - 100)_{+}$ , which is  $E[Y_L^2 ] - (E[Y_L])^2$ . For an exponential distribution loss random variable  $X$  with mean  $\theta$ , we know that with an ordinary deductible of  $d$ , the cost per payment random variable  $Y_{P}$  (which is the conditional distribution of  $X - d|X > d$ ) is also exponential with mean  $\theta$ . We also know that  $E[Y_P] = E[X - d|X > d] = \frac{E[(X - d)_+]}{P(X > d)}$ , and  $E[Y_P^2 ] = E[(X - d)^2 |X > d] = \frac{E[(X - d)^2]}{P(X > d)}$ . Therefore, since  $E[Y_P] = \theta$  and  $E[Y_P^2 ] = 2\theta^2$  (since  $Y_{P}$  is exponential with mean  $\theta$ ), it follows that

$E[Y_L] = E[(X - d)_+] = E[Y_P]\times P(X > d) = \theta e^{-d / \theta},$  and

$E[Y_L^2 ] = E[(X - d)_+^2 ] = E[Y_P^2 ]\times P(X > d) = 2\theta^2 e^{-d / \theta}.$

With  $\theta = 1000$  and  $d = 100$ , we get

$Var[Y_L] = E[Y_L^2 ] - (E[Y_L])^2 = 2\times 1000^2\times e^{-100 / 1000} - (1000e^{-100 / 1000})^2 = 990,944.$

We can also find  $E[Y_L] = E[(X - 100)_+]$  in a couple of other ways:

(i)  $\int_{d}^{\infty}(x - d)\times f_{X}(x)dx = \int_{100}^{\infty}(x - 100)\times \frac{1}{1000} e^{-x / 1000}dx,$  or
(ii)  $\int_{d}^{\infty}[1 - F_{X}(x)]dx = \int_{100}^{\infty}e^{-x / 1000}dx.$

Integral (ii) is quite simple, integral (i) can be simplified with the substitution  $z = x - 100$ . Also,  $E[Y_L^2] = E[(X - 100)_+^2] = \int_{100}^{\infty}(x - 100)^2 \times \frac{1}{1000} e^{-x / 1000} dx$  can be simplified using the substitution  $z = x - 100$ .

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 176 -->

Section 11 Problem Set Solutions
161

6. With a basic loss random variable $X$ and deductible $d$, the loss elimination ratio is $\frac{E[X \wedge d]}{E[X]}$. The mean of $X$ is $E[X] = 1000$, and $E[X \wedge 500] = 1000(1 - e^{-500/1000}) = 393.5$ (this is found in the table of distributions). With deductible 500 the loss elimination ratio is $\frac{393.5}{1000} = 0.3935$. In order for the loss elimination ratio to double we must have

$$
\frac{E[X \wedge d]}{E[X]} = \frac{1000(1 - e^{-d/1000})}{1000} = 0.787.
$$

Solving for $d$ results in $d = 1,546$.

Answer E

7. Since all answers are $\geq 3$, we make that assumption. Then

$$
(X - d)_+ = \begin{cases}
0 &amp; \text{if } X < d, \text{ prob. } 0.5 \\
12 - d &amp; \text{if } X \geq d, \text{ prob. } 0.5
\end{cases}
\to E[(X - d)_+] = (12 - d)(0.5) = 3 \to d = 6.
$$

Alternatively, we have $E[(X - 0)_+] = E[X] = 7.5$, $E[(X - 3)_+] = 4.5$. $E[(X - 12)_+] = 0$.

Since $X$ has no density between 3 and 12, $E[(X - d)_+]$ is a linear function of $d$ for $3 \leq d \leq 12$. Therefore, $E[(X - d)_+] = 4.5 - \frac{d - 3}{12 - 3} \times (4.5 - 0)$, and if $E[(X - d)_+] = 3$, then

$$
4.5 - \frac{d - 3}{12 - 3} \times (4.5 - 0) = 3, \text{ so that } d = 6.
$$

Answer D

8. $\int_{10}^{80}(x - 10) \times \frac{1}{80} dx + 14.6 = 45.225 = 40 \times (1 + k) \to k = .13$.

Answer D

9. The loss elimination ratio is $\frac{E[X \wedge d]}{E[X]}$, where $d$ is the deductible.

We see that $f(x) = \begin{cases}
0.01 &amp; \text{if } 0 < x \leq 80 \\
0.00025(120 - x) &amp; \text{if } 80 < x \leq 120. \\
0 &amp; \text{otherwise}
\end{cases}$

$$
E[X] = \int_{0}^{120} x f(x) dx = \int_{0}^{80} 0.01x + \int_{80}^{120} 0.00025 \times (120x - x^2) dx = 50.67.
$$

$$
\begin{aligned}
E[X \wedge 20] &amp;= \int_{0}^{20} x f(x) dx + 20 \times P[X > 20] = \int_{0}^{20} 0.01x dx + 20 \times (1 - P[X \leq 20]) \\
&amp;= \int_{0}^{20} 0.01x dx + 20 \times \left[1 - \int_{0}^{20} 0.01 dx\right] = 18.
\end{aligned}
$$

The loss elimination ratio with a deductible of 20 is $\frac{18}{50.67} = 0.355$.

Answer E

10. We denote the bonus by $B$ and the revised hospital claims by $X$. Then,

$$
B = \frac{1}{2} \times \max\{500 - X, 0\} = \frac{1}{2} \times \left[500 - \begin{cases}
X &amp; \text{if } X \leq 500 \\
500 &amp; \text{if } X > 500
\end{cases} \right] = \frac{1}{2} \times [500 - X \wedge 500]
$$

Since $X$ has a Pareto distribution with parameters $\alpha = 2$ and $\theta = K$, we have $E[X] = \theta = K$, and $E[X \wedge 500] = \frac{\theta}{\alpha - 1} \times [1 - (\frac{\theta}{500 + \theta})^{\alpha - 1}] = \theta \times [1 - (\frac{\theta}{500 + \theta})] = K \times [1 - (\frac{K}{500 + K})]$.

(the formulation for $E[X \wedge x]$ for the Pareto distribution can be found in the FAM tables).

Then, $E[X + B] = E[X] + 250 - \frac{1}{2} E[X \wedge 500] = K + 250 - \frac{1}{2} \times K[1 - (\frac{K}{500 + K})]$.

The expected claims of the previous model (Pareto with $\alpha = 2$ and $\theta = 500$) is 500.

Then, $K + 250 - \frac{1}{2} \times K\left[1 - \left(\frac{K}{500 + K}\right)\right] = 500 \to \frac{1}{2} \times K + \frac{K^2}{1000 + 2K} = 250$

$$
\rightarrow 2K^2 + 500K = 250,000 + 500K \rightarrow K^2 = 125,000 \rightarrow K = 354.
$$

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 177 -->

162
Section 11 Policy Deductible I - The Cost Per Loss

11. $E[X \wedge u] = \int_0^u x \times f(x) \, dx + u \times [1 - F(u)]$. $E[X \wedge d] = \int_0^d x \times f(x) \, dx + d \times [1 - F(d)]$.

$$
E [ X \wedge u ] - E [ X \wedge d ] = \int_ {d} ^ {u} x \times f (x) d x + u \times [ 1 - F (u) ] - d \times [ 1 - F (d) ].
$$

$$
\int_ {d} ^ {u} x \times f (x) d x = (E [ X \wedge u ] - u \times [ 1 - F (u) ]) - (E [ X \wedge d ] - d \times [ 1 - F (d) ]).
$$

Answer D

12. We will use units of $1,000,000. The mean and variance of the gamma distribution with parameters α and θ are αθ and αθ². The square of the coefficient of variation is $\frac{\text{Var}[X]}{(E[X])^2}$.

We are given that $\alpha\theta = 1$ and $\frac{\alpha\theta^2}{(\alpha\theta)^2} = 1$. Therefore $\alpha = 1$ and $\theta = 1$. Since $\alpha = 1$, $X$ has an exponential distribution with mean $\theta = 1$. The insurance pays for losses in excess of 2 (twice the expected value); this is $(X - 2)_+$. The expected loss for the policy is

$$
E [ (X - 2) _ {+} ] = \int_ {2} ^ {\infty} [ 1 - F _ {X} (x) ] d x = \int_ {2} ^ {\infty} e ^ {- x} d x = e ^ {- 2} = 0. 1 3 5 3 3 5 \text{ (in millions)},
$$

for an expected insurance loss of 135,335.

Answer B

13. The cost $X$ of an injury is a mixture of the two log-logistic distributions with mixing weight 0.3 for "Fatal" injury cost $Y_{1}$ and weight 0.7 for "Permanent Total" injury cost $Y_{2}$. An injury will result in a claim if the loss is over the deductible of 750. This probability is

$$
\begin{array}{l} P [ X > 7 5 0 ] = 0. 3 \times P [ Y _ {1} > 7 5 0 ] + 0. 7 \times P [ Y _ {2} > 7 5 0 ] \\ = 0. 3 \times \left[ 1 - \frac {(7 5 0 / 4 0 0) ^ {2}}{1 + (7 5 0 / 4 0 0) ^ {2}} \right] + 0. 7 \times \left[ 1 - \frac {(7 5 0 / 6 0 0) ^ {2}}{1 + (7 5 0 / 6 0 0) ^ {2}} \right] = 0. 3 4. \\ \end{array}
$$

We use the log-logistic distribution function $F(x) = \frac{(x / \theta)^{\gamma}}{1 + (x / \theta)^{\gamma}}$ from the table of distributions.

Answer B

14. The individual loss is Pareto with $\theta = 2000, \alpha = 2$. The expected individual loss is

$E[X] = \theta = 2000$. Since total expected losses are 10,000,000 for year 2001, it follows that the expected number of losses is $\frac{10,000,000}{2000} = 5000$.

Expected payment per individual loss by re insurer is

$$
E \left[ (X - 3 0 0 0) _ {+} \right] = E [ X ] - E [ X \wedge 3 0 0 0 ] = 2 0 0 0 - 2 0 0 0 \times \left[ 1 - \frac {2 0 0 0}{3 0 0 0 + 2 0 0 0} \right] = 8 0 0.
$$

Ceded premium per policy is $800(1.1) = 880$.

Total ceded premium for 5000 policies is $5000 \times 880 = 4,400,000 = C_{2001}$.

Answer C

15. Expected loss per policy in 2002 is $E[1.05X] = 1.05 \times 2000 = 2100$.

Expected reinsurer payment per policy in 2002 is

$$
E \left[ (1. 0 5 X - 3 0 0 0) _ {+} \right] = E \left[ 1. 0 5 X \right] - E \left[ (1. 0 5 X) \wedge 3 0 0 0 \right] = 1. 0 5 \times \left(E [ X ] - E [ X \wedge \frac {3 0 0 0}{1 . 0 5} ]\right).
$$

Since $E\left[X \wedge \frac{3000}{1.05}\right] = 2000 \times \left[1 - \frac{2000}{\frac{3000}{1.05} + 2000}\right] = 1176.47$,

the expected reinsurer payment per policy in 2002 is $1.05 \times [2000 - 1176.47] = 865$.

The ceded premium in 2002 is $5000 \times 1.1 \times 865 = 4,757,500 = C_{2002}$.

$$
C _ {2 0 0 2} / C _ {2 0 0 1} = \frac {4 , 7 5 7 , 5 0 0}{4 , 4 0 0 , 0 0 0} = 1. 0 8.
$$

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 178 -->

Section 11 Problem Set Solutions
163

16. The expected cost per loss for a Type Q policy is

$$
E[X \wedge 3000] = \frac{2000}{3 - 1} \times \left[1 - \left(\frac{2000}{3000 + 2000}\right)^2\right] = 840
$$

($E[X \wedge x]$ is given in the distribution table for the Pareto).

The expected cost per loss for a Type R policy is

$$
E[(X - d)_+] = E[X] - E[X \wedge d] = \frac{2000}{3 - 1} - \frac{2000}{3 - 1} \times \left[1 - \left(\frac{2000}{d + 2000}\right)^2\right].
$$

If this is also 840, then $\frac{2000}{3 - 1} - \frac{2000}{3 - 1} \times \left[1 - \left(\frac{2000}{d + 2000}\right)^2\right] = 840$, so that $\left(\frac{2000}{d + 2000}\right)^2 = .84$, and then $d = 182.2$.

Answer D

17. $E[Y^P] = E[X - 4|X > 4] = \frac{E[(X - 4)_+]}{P(X > 4)}$.

$$
E[(X - 4)_+] = \int_4^{10} (x - 4) \times 0.02x \, dx = 2.88, \quad P(X > 4) = \int_4^{10} 0.02x \, dx = .84.
$$

Alternatively, we can find $F(t) = \int_0^t 0.02x \, dx = 0.01t^2$,

and $E[(X - 4)_+] = \int_4^{10} [1 - F(t)] \, dt = \int_4^{10} (1 - 0.01t^2) \, dt = 2.88$.

$$
E[Y^P] = \frac{2.88}{0.84} = 3.43.
$$

Answer E

18. The ratio of losses to premium is $\frac{L}{800,000}$. If $\frac{L}{800,000} < .6$, then the bonus is

$0.15 \times (0.6 - \frac{L}{800,000}) \times 800,000 = 0.15 \times (480,000 - L)$. This bonus can be written as

$$
B = 0.15 \times \begin{cases}
480,000 - L &amp; \text{if } L < 480,000 \\
0 &amp; \text{if } L \geq 480,000
\end{cases}
$$

which is equal to

$$
B = 0.15 \times [480,000 - (L \wedge 480,000)].
$$

$$
E[B] = 0.15 \times [480,000 - E(L \wedge 480,000)].
$$

Since $L$ has a Pareto distribution, using the table of distributions for the FAM Exam, we have $E[L \wedge 480,000] = \frac{500,000}{1} \times \left[1 - \left(\frac{500,000}{480,000 + 500,000}\right)^1\right] = 244,898$.

Then $E[B] = 0.15 \times (480,000 - 244,898) = 35,265$.

Answer E

19. The claim amount random variable in 2005, say $X$, has a Pareto distribution with $\alpha = 3$ and $\theta = 800$. The claim amount random variable in 2006 is $Y = 1.08X$. Since the Pareto is a scale distribution, $Y$ will also have a Pareto distribution, but with $\alpha = 3$ and $\theta' = 1.08\theta = 864$.

The loss elimination ratio is $1 - \frac{\text{Expected cost per loss after deductible}}{\text{Expected cost per loss without deductible}}$.

In 2006, the denominator is $E[Y] = \frac{\theta'}{\alpha - 1} = \frac{864}{3 - 1} = 432$.

The numerator is the expected cost per loss with a franchise deductible of 300.

For a franchise deductible $d$, if a loss is above $d$, then the insurer pays the full loss $Y$ (not $Y - d$). The expected cost per loss with a franchise deductible $d$ is equal to

$E[(Y - d)_+] + d \times [1 - F_Y(d)]$. Note that it is always true that $E[(Y - d)_+] = E[Y] - E[Y \wedge d]$.

Since $Y$ is Pareto with $\alpha = 3$ and $\theta' = 864$, from the table of distributions, we get

$$
E[Y \wedge 300] = \frac{864}{2} \times \left[1 - \left(\frac{864}{300 + 864}\right)^2\right] = 194.
$$

The expected cost per loss with the franchise deductible of 300 is

$$
\begin{aligned}
E[(Y - 300)_+] + 300 \times [1 - F_Y(300)] &amp;= E[Y] - E[Y \wedge 300] + 300 \times [1 - F_Y(300)] \\
&amp;= 432 - 194 + 300 \times \left(\frac{864}{300 + 864}\right)^3 = 361
\end{aligned}
$$

The loss elimination ratio is $1 - \frac{361}{432} = 0.164$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 179 -->

164 Section 11 Policy Deductible I - The Cost Per Loss

20. The number of visits by family members in a year is $Y = X_{1} + X_{2} + X_{3} + X_{4}$, where each $X_{i}$ has a geometric distribution with mean $\beta = 1.5$. The sum of 4 independent geometric distributions with the same $\beta$ is negative binomial with $r = 4$ and $\beta = 1.5$. The number of visits resulting in insurance payments is $(Y - 3)_{+} = Y - (Y \wedge 3)$, so the expected number of visits resulting in insurance payments is

$$
E[Y] - E[Y \wedge 3] = 4 \times 1.5 - E[Y \wedge 3].
$$

$$
E[Y \wedge 3] = P(Y = 1) + 2 \times P(Y = 2) + 3 \times P(Y \geq 3).
$$

For the negative binomial with $r = 4$ and $\beta = 1.5$, we have

$$
P[Y = 0] = \frac{1}{(2.5)^{4}} = 0.0256. \quad
P[Y = 1] = \frac{4 \times 1.5}{(2.5)^{4+1}} = 0.06144,
$$

$$
P[Y = 2] = \frac{4 \times 5 \times 1.5^{3}}{2 \times (2.5)^{4+3}} = 0.09216, \text{ and } P[Y \geq 3] = 1 - P[Y = 0,1,2] = 0.8208.
$$

$$
E[Y \wedge 3] = 0.06144 + 2 \times 0.09216 + 3 \times 0.8208 = 2.71.
$$

The expected number of visits resulting in insurance payments is

$$
E[Y] - E[Y \wedge 3] = 6 - 2.71 = 3.29.
$$

With a cost per insured visit of 100, the total expected insurance payment for the year is 329.

Answer D

21. The expected number of losses from the negative binomial frequency distribution is $r\beta = 15$. The probability that a loss is above the deductible is

$$
P[X > 200] = e^{-(200/\beta)^{r}} = e^{-(200/1000)^{0.5}} = 0.5395.
$$

Out of the 15 losses that occur on average, the expected number that are above the deductible of 200 (and result in an insurance payment being made) is $15 \times 0.5395 = 8.1$.

Answer C

22. The insurer pays $Y = \begin{cases} 0, &amp; \text{if } x < c \\ x - c, &amp; \text{if } c < x \leq 100 \end{cases}$ with constant density 0.01.

Then $E[Y] = \int_{c}^{100} \frac{x - c}{100} dx = \frac{(100 - c)^{3}}{300}$ and $E[Y^{2}] = \int_{c}^{100} \frac{(x - c)^{2}}{100} dx = \frac{(100 - c)^{3}}{300}$

so that $Var[Y] = \frac{(100 - c)^{3}}{300} - \left[\frac{(100 - c)^{2}}{200}\right]^{2}$. Substituting the possible answers, we see that with $c = 70$, the variance of $Y$ is 69.75.

Answer B

23. Insurance pays

$$
Y = 5000 \times (20 - S)_{+} = 5000 \times \begin{cases} 20 - S &amp; \text{if } S \leq 20 \\ 0 &amp; \text{if } S > 20 \end{cases} = 5000 \times (20 - E[S \wedge 20]).
$$

$$
S = (S \wedge 20) + (S - 20)_{+}
$$

$$
\rightarrow 30 = E[S] = E[S \wedge 20] + E[(S - 20)_{+}] = E[S \wedge 20] + 11.2
$$

$$
\rightarrow E[S \wedge 20] = 18.8 \rightarrow E[Y] = 5000 \times (20 - 18.8) = 6000.
$$

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 180 -->

Section 11 Problem Set Solutions
165

24. The bonus payment is $B = \frac{1}{3} \times (650,000 - L)$ if $L < 650,000$ and 0 otherwise.
This is the same as $B = \frac{1}{3} \times [650,000 - (L \wedge 650,000)]$,
and the expected bonus is $E[L] = \frac{1}{3} \times [650,000 - E(L \wedge 650,000)]$.
For the given Pareto random variable $L$,
$E(L \wedge 650,000) = \frac{600,000}{3 - 1} \times \left[1 - \left(\frac{600,000}{650,000 + 600,000}\right)^{3 - 1}\right] = 230,880$.
The expected bonus is $\frac{1}{3} \times [650,000 - 250,880] = 139,707$.

Answer C

25. Since $X$ is Pareto, $E[X] = \frac{\theta}{\alpha - 1}$ and $E[X \wedge d] = \frac{\theta}{\alpha - 1} \times [1 - (\frac{\theta}{d + \theta})^{\alpha - 1}]$.
The loss elimination ratio for a deductible of 100 is $\frac{E[X \wedge 100]}{E[X]} = 1 - \left(\frac{\theta}{100 + \theta}\right)^{4 - 1} = 0.578125$.
Then, $\left(\frac{\theta}{100 + \theta}\right)^3 = 0.421875$, and $\frac{\theta}{100 + \theta} = 0.75$, so that $\theta = 300$.
Finally, $E[X] = \frac{300}{4 - 1} = 100$.

Answer B

26. Bonus $= 0.5 \times \begin{cases} 50 - X &amp; \text{if } X < 50 \\ 0 &amp; \text{if } X > 50 \end{cases}$
$E[\text{Bonus}] = 0.5 \times \int_{0}^{50}(50 - x) \times 0.01\, dx = 6.25$,
$E[\text{Bonus}^2] = 0.5^2 \times \int_{0}^{50}(50 - x)^2 \times 0.01\, dx = 104.17$ and
Variance of bonus $= 104.17 - (6.25)^2 = 65.1$.
Note that the bonus can be formulated as $\text{Bonus} = 0.5 \times [50 - (X \wedge 50)]$, so that
$E[\text{Bonus}] = 0.5 \times [50 - E[X \wedge 50]] = 0.5 \times \left[50 - \left(\int_{0}^{50}x \times 0.01\, dx + 50 \times P[X > 50]\right)\right]$
$= 0.5 \times [50 - [12.5 + 25]] = 6.25$.

Answer C

27. $LER = \frac{E[X \wedge d]}{E[X]}$. $E[X] = \exp(\mu + \frac{1}{2}\sigma^2) = e^{4 + \frac{1}{2} \times 2^2} = 403.43$.
For the lognormal distribution,
$E[X \wedge d] = \left[\exp(\mu + \frac{1}{2}\sigma^2)\right] \times \Phi\left(\frac{\ln d - \mu - \sigma^2}{\sigma}\right) + d \times \left[1 - \Phi\left(\frac{\ln d - \mu}{\sigma}\right)\right]$.
$E[X \wedge 100] = 403.43 \times \Phi\left(\frac{\ln 100 - 4 - 4}{2}\right) + 100 \times \left[1 - \Phi\left(\frac{\ln 100 - 4}{2}\right)\right]$
$= 403.43 \times \Phi(-1.70) + 100 \times [1 - \Phi(0.30)]$
$= 403.43 \times 0.0446 + 100 \times [1 - 0.6179] = 56.2$.
$E[X \wedge 200] = 403.43 \times \Phi\left(\frac{\ln 200 - 4 - 4}{2}\right) + 200 \times \left[1 - \Phi\left(\frac{\ln 200 - 4}{2}\right)\right]$
$= 403.43 \times \Phi(-1.35) + 200 \times [1 - \Phi(0.65)]$
$= 403.43 \times 0.0888 + 200 \times [1 - 0.7419] = 87.4$.
$LER_{100} = \frac{E[X \wedge 100]}{E[X]} = \frac{56.2}{403.43} = 0.139$, $LER_{200} = \frac{E[X \wedge 200]}{E[X]} = \frac{87.4}{403.43} = 0.217$.
$LER_{300} = \frac{0.217}{0.139} = 1.56$. This is a $56\%$ increase in LER.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 181 -->

166
Section 11 Policy Deductible I - The Cost Per Loss

![img-1.jpeg](_assets/Section 11 Policy Deductible I - The Cost Per Loss/p181-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
