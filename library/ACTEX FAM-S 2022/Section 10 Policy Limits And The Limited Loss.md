<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 10 Policy Limits And The Limited Loss -->



<!-- page 154 -->

# Section 10

## Policy Limits And The Limited Loss

The material in this section relates to “Loss Models”, Section 8.4. The suggested time for this section is 1 hour.

When an insurance policyholder is at risk of a loss represented by the loss random variable $X$, the amount paid by the insurer may be subject to some adjustments. The amount paid by the insurer might not be the full loss amount $X$. The actual loss amount, prior to any modifications is referred to as the ground up loss, $X$. After adjustments are applied to the amount of the loss, the result is the amount paid by the insurer, which may be 0. When considering the amount paid by the insurer, we can consider the cost per loss, which includes the 0 amounts paid by the insurer that can result from some losses (if a loss is below the deductible for instance). We can also consider the cost per payment, in which we only consider the non-zero payments made by the insurer for losses above a deductible (this would be a conditional distribution, given that the insurer actually makes a payment).

The distribution of loss amount or of the cost to the insurer may be referred to as the severity distribution. The distribution of the number of losses, or amounts paid per unit time is referred to as the frequency distribution. In this section we consider policy limits applied to a loss amount. The ground up loss random variable is generally denoted $X$, and it is usually assumed that $X \geq 0$.

## 10.1 Policy Limit $u$ and the Limited Loss Random Variable

The policy limit is the maximum amount paid by the insurance policy for a single loss. If there are no other adjustments on the policy, then the insurer pays the full loss amount $X$ for losses up to amount $u$, and the insurer pays the limit amount $u$ for losses that are above $u$. The amount paid by the insurer is denoted $X \wedge u$, and is referred to as the limited loss random variable. In this situation, the insurer is subject to pay a maximum covered loss of $u$.

The limited loss random variable may also be referred to as being right-censored at limit $u$. Data points are right-censored at limit $u$ if any data value above $u$ is recorded as $u$.

One common situation in which right-censored data arises is that of a study of survival data. An observational study of age at death may take place over a period of time and when the study ends there may be some people under observation who are still alive. For instance, if someone under observation is alive at age $u$ when the study ends, all that is known is that the age at death of that individual is greater than $u$, but the actual age at death is unknown. That would be an observation right-censored at $u$ or at limit $u$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 155 -->

140
Section 10 Policy Limits And The Limited Loss

Right-censoring occurs in the context of insurance payment data. If a policy has policy limit $u$ and if a loss occurs that is greater than $u$, the insurer pays the limit amount. If the insurer only records payment amounts, then there would be no record of the actual loss amount. The only record would be that of a payment of amount $u$, with the additional knowledge that it was a limit payment. That would be a right-censored insurance payment data point.

Limited loss random variable with policy limit $u$

Amount paid by insurer $= X \wedge u = \left\{ \begin{array}{ll} X &amp; \text{if } X \leq u \\ u &amp; \text{if } X > u \end{array} \right. = \min(X, u)$

The Loss Models book also identifies the density function of the limited loss random variable. Exam questions have generally not focused on this density function. The following examples and notes summarize the density function as well as expected amount paid by the insurer, but based on past exam experience, the emphasis has been on the expected values and variances. The same will be true for the other main policy adjustment, which is the policy deductible, covered in the next few sections of this manual.

- When a loss occurs, the amount paid by the insurer is the cost per loss, and the expected amount paid by the insurer per loss is the expected cost per loss. When the only policy adjustment is a policy limit of amount $u$, the cost per loss has a maximum value of $u$ which is reached if $X > u$, and the probability of this happening is $P[X > u] = 1 - F_X(u) = S_X(u)$. In the following comments, the cost per loss $X \wedge u$ will be denoted $Y$. The pdf and cdf of $Y$ can be expressed in terms of the distribution of $X$.

The pdf of Y is $f_{Y}(y) = \left\{ \begin{array}{ll} f_{X}(y) &amp; \text{if } y < u \\ 1 - F_{X}(u) &amp; \text{if } y = u \\ 0 &amp; \text{if } y > u \end{array} \right.$ \tag{10.1}

The cdf of Y is $F_{Y}(y) = \left\{ \begin{array}{ll} F_{X}(y) &amp; \text{if } y < u \\ 1 &amp; \text{if } y \geq u \end{array} \right.$ \tag{10.2}

Note that $Y$ has a discrete point of probability at $Y = u$, so even if $X$ is continuous, $Y$ will be continuous for $Y < u$, and $Y$ has a discrete point of probability at $u$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 156 -->

10.2 Limited Expected Value
141

# 10.2 Limited Expected Value

We are often interested in $E[X \wedge u]$, which is called the limited expected value. It is the average amount paid by the insurer when a loss occurs. The limited expected value of $X$ with limit $u$ is denoted $E[X \wedge u]$. For a continuous loss variable $X$, this is

$$
E [ \min (X, u) ] = E [ X \wedge u ] = \int_{-\infty}^{u} x \times f (x) d x + u \times [ 1 - F (u) ] \tag{10.3}
$$

and for a discrete $X$ this is $E[X\wedge u] = \sum_{x_j\leq u}x_j\times p(x_j) + u\times [1 - F(u)]$ (10.4)

If $\mathbf{X}$ is a non-negative random variable, continuous or discrete ($X \geq 0$), then

$$
E [ X \wedge u ] = \int_{0}^{u} [ 1 - F (x) ] d x = \int_{0}^{u} S (x) d x \tag{10.5}
$$

Most random variables considered on the FAM Exam are non-negative (normal distribution is the main exception). We will generally assume $X \geq 0$, unless indicated otherwise.

Equation 10.5 can be a convenient way of finding a limited expected value as opposed to Equation 10.3 which may involve an integration by parts.

The variance of the cost per loss is $Var[X \wedge u] = E[(X \wedge u)^2] - (E[X \wedge u])^2$, (10.6)

where $E[(X \wedge u)^2] = \int_0^u x^2 \times f(x) dx + u^2 \times [1 - F_X(u)]$. (10.7)

In general, the $k$th moment of the limited loss random variable $X \wedge u$ is (assuming $X \geq 0$)

$$
E \left[ (X \wedge u) ^ {k} \right] = \int_{0}^{u} x ^ {k} \times f (x) d x + u ^ {k} \times [ 1 - F (u) ] \quad (\text{continuous}) \tag{10.8}
$$

or $E[(X\wedge u)^k ] = \sum_{x_j\leq u}x_j^k\times p(x_j) + u^k\times [1 - F(u)]$ (discrete) (10.9)

|  Limited expected value with limit $u$  |
| --- |
|  $E[X \wedge u] = \int_{0}^{u} x \times f(x) dx + u \times [1 - F_{X}(u)]$ (continuous X)  |
|  $E[X \wedge u] = \sum_{x_j \leq u} x_j \times p(x_j) + u \times [1 - F_{X}(u)]$ (discrete X)  |
|  $E[X \wedge u] = \int_{0}^{u} [1 - F_{X}(x)] dx = \int_{0}^{u} S_{X}(x) dx$ (discrete or continuous)  |
|  $E[(X \wedge u)^k] = \int_{0}^{u} x^k \times f(x) dx + u^k \times [1 - F(u)]$ (continuous)  |

The FAM Exam table provides the limited expected value for many of the distributions listed. The temporary expected lifetimes found in the FAM exam are limited expected values for $T(y)$ and $K(y)$, the complete and curtate future lifetime random variables of someone at age $y$.

$$
\ddot {e} _ {y: \bar {n} |} = E [ T (y) \wedge n ] = \int_{0}^{n} t p _ {y} d t = \int_{0}^{n} P [ T (y) > t ] d t = \int_{0}^{n} [ 1 - F _ {T (y)} (t) ] d t \tag{10.10}
$$

$$
\text{and} \quad e _ {y: \bar {n} |} = E [ K (y) \wedge n ] = \sum_{k = 1}^{n} k p _ {y} \tag{10.11}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 157 -->

142
Section 10 Policy Limits And The Limited Loss

Example 10.1. Suppose that the ground up loss $X$ has a uniform distribution on the interval $(0, 100)$. Suppose also that there is a policy limit of 50. Find the pdf of the limited loss random variable.

Solution.

The pdf of $X$ is $f_{X}(x) = .01$ for $0 < x < 100$. For losses above 50, the amount paid by the insurer is 50, so $P[Y = 50] = P[X \wedge 50 = 50] = P[X \geq 50] = .5$, where $Y = X \wedge 50$ denotes the cost per loss.

For losses below 50, $Y = X$, so $f_{Y}(y) = f_{X}(y) = .01$ for $0 < y < 50$.

The pdf of $Y$ is $f_{Y}(y) = \left\{ \begin{array}{ll} .01 &amp; \text{if } 0 < y < 50 \\ .5 &amp; \text{if } y = 50 \end{array} \right.$

$Y$ has a mixed distribution that is continuous on the interval $0 < y < 50$, and $Y$ has a single point of probability at $y = 50$.

Example 10.2. Find the pdf, cdf and expected value and variance of the cost per loss when there is a policy limit of $u$ in each of the following cases.

(a) $X$ is exponential with mean $\theta$.

(b) $X$ has a uniform distribution on $(0, \theta)$, and $u < \theta$.

Solution.

(a) $f_{Y}(y) = \left\{ \begin{array}{ll} f_{X}(y) &amp; \text{if } y < u \\ 1 - F_{X}(u) &amp; \text{if } y = u \\ 0 &amp; \text{if } y > u \end{array} \right. = \left\{ \begin{array}{ll} \frac{1}{\theta} e^{-y / \theta} &amp; \text{if } y < u \\ e^{-u / \theta} &amp; \text{if } y = u \\ 0 &amp; \text{if } y > u \end{array} \right.$

Note that $f_{Y}(u) = e^{-u / \theta}$ is the probability $P(Y = u)$, but for $y < u$, $f_{Y}(y) = \frac{1}{\theta} e^{-y / \theta}$ is a density.

$$
F_{Y}(y) = \left\{ \begin{array}{ll} F_{X}(y) &amp; \text{if } y < u \\ 1 &amp; \text{if } y \geq u \end{array} \right. = \left\{ \begin{array}{ll} 1 - e^{-y / \theta} &amp; \text{if } y < u \\ 1 &amp; \text{if } y \geq u \end{array} \right.
$$

$$
E[Y] = E[X \wedge u] = \int_{0}^{u} [1 - F_{X}(x)] dx = \int_{0}^{u} e^{-x / \theta} dx = \theta (1 - e^{-u / \theta})
$$

(the FAM Exam table of distributions gives limited expected value formulations).

Note that we could use the formulation $E[Y] = \int_{0}^{u} x \times f(x) dx + u \times [1 - F_{X}(u)]$, but this would require an integration by parts. We formulate the variance of $Y$ as $Var[Y] = E[Y^2] - (E[Y])^2$.

$$
\begin{array}{l}
E[Y^2] = E[(X \wedge u)^2] = \int_{0}^{u} x^2 \times f(x) dx + u^2 \times [1 - F_{X}(u)] \\
= \int_{0}^{u} x^2 \times \frac{1}{\theta} e^{-x / \theta} dx + u^2 \times e^{-u / \theta}
\end{array}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 158 -->

10.2 Limited Expected Value
143

The antiderivative of $x^{2} \times \frac{1}{\theta} e^{-x / \theta}$ is found by integration by parts to be $-x^{2}e^{-x / \theta} - 2x\theta e^{-x / \theta} - 2\theta^{2}e^{-x / \theta}$, so that

$$
\begin{aligned}
E [ Y ^ {2} ] &amp;= \int_ {0} ^ {u} x ^ {2} \times \frac {1}{\theta} e ^ {- x / \theta} d x + u ^ {2} \times e ^ {- u / \theta} \\
&amp;= \left(- x ^ {2} e ^ {- x / \theta} - 2 x \theta e ^ {- x / \theta} - 2 \theta^ {2} e ^ {- x / \theta}\right) \bigg | _ {x = 0} ^ {x = u} + u ^ {2} \times e ^ {- u / \theta} \\
&amp;= 2 \theta^ {2} - 2 u \theta e ^ {- u / \theta} - 2 \theta^ {2} e ^ {- u / \theta}
\end{aligned}
$$

Then $Var[Y] = 2\theta^2 - 2u\theta e^{-u / \theta} - 2\theta^2 e^{-u / \theta} - [\theta (1 - e^{-u / \theta})]^2$.

(b) $f_{Y}(y) = \left\{ \begin{array}{ll} f_{X}(y) &amp; \text{if } y < u \\ 1 - F_{X}(u) &amp; \text{if } y = u \\ 0 &amp; \text{if } y > u \end{array} \right. = \left\{ \begin{array}{ll} \frac{1}{\theta} &amp; \text{if } y < u \\ 1 - u / \theta &amp; \text{if } y = u \\ 0 &amp; \text{if } y > u \end{array} \right.$

The same comments regarding $f_{Y}(u) = 1 - u / \theta$ being a probability and $f_{Y}(y)$ being a density apply here as in part (a).

$$
F _ {Y} (y) = \left\{ \begin{array}{l l} F _ {X} (y) &amp; \text{if } y < u \\ 1 &amp; \text{if } y \geq u \end{array} \right. = \left\{ \begin{array}{l l} y / \theta &amp; \text{if } y < u \\ 1 &amp; \text{if } y \geq u \end{array} \right.
$$

$$
E [ Y ] = E [ X \wedge u ] = \int_ {0} ^ {u} [ 1 - F _ {X} (x) ] d x = \int_ {0} ^ {u} \left[ 1 - \frac {x}{\theta} \right] d x = u - \frac {u ^ {2}}{2 \theta}
$$

$$
\begin{aligned}
E [ Y ^ {2} ] &amp;= \int_ {0} ^ {u} x ^ {2} \times f (x) d x + u ^ {2} \times [ 1 - F _ {X} (u) ] \\
&amp;= \int_ {0} ^ {u} x ^ {2} \times \frac {1}{\theta} d x + u ^ {2} \times [ 1 - u / \theta ] = \frac {u ^ {3}}{3 \theta} + u ^ {2} \times [ 1 - u / \theta ] = u ^ {2} - \frac {2 u ^ {3}}{3 \theta}
\end{aligned}
$$

$$
V a r [ Y ] = E [ Y ^ {2} ] - (E [ Y ]) ^ {2} = u ^ {2} - \frac {2 u ^ {3}}{3 \theta} - \left(u - \frac {u ^ {2}}{2 \theta}\right) ^ {2} = \frac {u ^ {3}}{3 \theta} - \frac {u ^ {4}}{4 \theta^ {2}}
$$

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 159 -->

144
Section 10 Policy Limits And The Limited Loss

# Section 10 Problem Set

## Policy Limits And The Limited Loss

1. ☐ Under a group insurance policy, an insurer agrees to pay 100% of the medical bills incurred during the year by employees of a small company, up to a maximum total of one million dollars. The total amount of bills incurred, $X$, has probability density function

$$
f(x) = \begin{cases} \dfrac{x(4 - x)}{9}, &amp; 0 < x < 3 \\ 0, &amp; \text{otherwise} \end{cases}
$$

where $x$ is measured in millions.

Calculate the total amount, in millions of dollars, the insurer would expect to pay under this policy.

(A) 0.120
(B) 0.301
(C) 0.935
(D) 2.338
(E) 3.495

2. ☐ Claim amounts follow a Weibull distribution with $\tau = 2$ and unknown $\theta$. An insurer sets a policy limit of 100 and finds that 50% of the claims are below the policy limit. After a uniform inflation adjustment of 10% on all claims amounts, find the percentage of the claims that will be below the policy limit of 100.

(A) 40%
(B) 42%
(C) 44%
(D) 46%
(E) 48%

3. ☐ A loss distribution is uniformly distributed on the interval from 0 to 100.

Two insurance policies are being considered to cover part of the loss

Insurance policy 1 insures 80% of the loss.

Insurance policy 2 covers the loss up to a maximum insurance payment of $L < 100$.

Both policies have the same expected payment by the insurer.

Find the ratio $\frac{\text{Var[insurer payment under policy 2]}}{\text{Var[insurer payment under policy 1]}}$ (nearest 1).

(A) 1.5
(B) 1.2
(C) .9
(D) .6
(E) .3

4. ☐ The unlimited severity distribution for claim amounts under an auto liability insurance policy is given by the cumulative distribution:

$$
F(x) = 1 - 0.8e^{-0.02x} - 0.2e^{-0.001x}, \quad x \geq 0
$$

The insurance policy pays amounts up to a limit of 1000 per claim.

Calculate the expected payment under this policy for one claim.

(A) 57
(B) 108
(C) 166
(D) 205
(E) 240

5. ☐ $X$ and $Y$ are random losses with joint density function

$$
f(x, y) = \frac{x}{500,000} \quad \text{for} \quad 0 < x < 100 \quad \text{and} \quad 0 < y < 100.
$$

An insurance policy on the losses pays the total of the two losses to a maximum payment of 100.

Find the expected payment the insurer will make on this policy (nearest 1)

(A) 90
(B) 92
(C) 94
(D) 96
(E) 98

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 160 -->

Section 10 Problem Set Solutions
145

# Section 10 Problem Set Solutions

1. The insurer will pay $L = \begin{cases} x &amp; \text{if } x \leq 1 \text{ (million)} \\ 1 &amp; \text{if } x > 1 \text{ (million)} \end{cases}$.

The expected payment by the insurer will be

$$
\begin{aligned}
E[L] &amp;= \int_{0}^{1} x \times f(x) \, dx + \int_{1}^{3} 1 \times f(x) \, dx \\
&amp;= \int_{0}^{1} x \times \frac{x(4 - x)}{9} \, dx + \int_{1}^{3} \frac{x(4 - x)}{9} \, dx = \frac{13}{108} + \frac{22}{27} = \frac{101}{108} = 0.935.
\end{aligned}
$$

Answer C

2. $F_{X}(100) = 1 - e^{-(100 / \theta)^{2}} = .5 \rightarrow \theta = 120$.

After $10\%$ inflation, $Y = 1.1X$, $F_{Y}(100) = F_{X}\left(\frac{100}{1.1}\right) = 1 - e^{-(100 / 132)^{2}} = .436$.

Note that because of the scale properties of the Weibull distribution, $Y$ also has a Weibull distribution with the same $\tau = 2$, but with $\theta = 132$.

Answer C

3. Expected payment under policy 2 is

$$
\int_{0}^{L} y \times 0.01 \, dy + L \times P[X > L] = 0.005L^{2} + L \times \frac{100 - L}{100} = L - 0.005L^{2}.
$$

This is equal to the expected payment under policy 1, which is $0.8 \times E[X] = 0.8 \times 50 = 40$.

Solving $L - 0.005L^{2} = 40$ results in $L = 55.28, 144.72$.

We discard 144.72 as a limit since it is larger than the maximum loss amount.

Thus, $L = 55.28$.

The variance of insurer payment under policy 1 is

$$
Var[0.8X] = 0.64 \times Var[X] = 0.64 \times \frac{100^{2}}{12} = 533.33.
$$

Under policy 2,

$$
\begin{aligned}
E\left[\left(\text{insurer payment}\right)^{2}\right] &amp;= \int_{0}^{55.28} y^{2} \times 0.01 \, dy + 55.28^{2} \times P[X > 55.28] \\
&amp;= 563.10 + 55.28^{2} \times \left[\frac{100 - 55.28}{100}\right] = 1929.69, \text{ and}
\end{aligned}
$$

$$
\begin{aligned}
Var[\text{insurer payment}] &amp;= 1929.69 - 40^{2} = 329.69. \\
\frac{Var[\text{insurer payment under policy 2}]}{Var[\text{insurer payment under policy 1}]} &amp;= \frac{329.69}{533.33} = 0.618.
\end{aligned}
$$

Answer D

4. $E[X \wedge 1000] = \int_{0}^{1000} [1 - F(x)] \, dx = \int_{0}^{1000} (0.8e^{-0.02x} + .2e^{-0.001x}) \, dx$

$$
= 0.8 \times \frac{1 - e^{-20}}{0.02} + 0.2 \times \frac{1 - e^{-1}}{0.001} = 166.4
$$

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 161 -->

146 Section 10 Policy Limits And The Limited Loss

5. The maximum payment on the policy occurs when $X + Y \geq 100$.

The expected payment is

$$
\int_{R_1} \int (x + y) \times \frac{x}{500,000} dy dx + \int_{R_2} \int 100 \times \frac{x}{500,000} dy dx
$$

where $R_1$ and $R_2$ are the regions in the square $\{(x,y) | 0 \leq x \leq 100, 0 \leq y \leq 100\}$ represented in the graph below: $R_1 = \{(x,y) | x + y \leq 100\}$, $R_2 = \{(x,y) | x + y \geq 100\}$.

The expected payment is

$$
\begin{aligned}
\int_{0}^{100} \int_{0}^{100 - x} (x + y) \times \frac{x}{500,000} dy dx + \int_{0}^{100} \int_{100 - x}^{100} 100 \times \frac{x}{500,000} dy dx \\
= \frac{1}{500,000} \times \int_{0}^{100} \left[ x^2 \times (100 - x) + \frac{1}{2} \times x \times (100 - x)^2 \right] dx + \int_{0}^{100} \frac{x^2}{5000} dx \\
= 25 + 66.7 \approx 92.
\end{aligned}
$$

Answer B

![img-0.jpeg](_assets/Section 10 Policy Limits And The Limited Loss/p161-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
