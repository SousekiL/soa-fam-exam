<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 12 Policy Deductible II - The Cost Per Payment -->



<!-- page 182 -->

# Section 12

## Policy Deductible II - The Cost Per Payment

The material in this section relates to “Loss Models”, Section 8.2

The suggested time for this section is 2 hours.

### 12.1 Ordinary Policy Deductible $d$ and Cost Per Payment

In Section 11, with an ordinary deductible $d$, we considered the cost per loss, which includes the 0 amounts paid by the insurer that result from losses below a deductible. When an insurance policy has a deductible, the insurer might only be interested in looking at the losses that resulted in a payment, and the actual amount paid by the insurance. The insurer might ignore the losses below $d$, since they do not result in an insurance payment being made (the insurer might not be aware of the losses below the deductible since the policyholder might not contact the insurer if no insurance payment will be made).

For example, suppose a policy has a deductible of 1000, and the following eight losses occurred: 2500, 800, 1200, 3000, 500, 5000, 3500, 250. The actual amounts paid by the insurer would be 1500, 0, 200, 2000, 0, 4000, 2500, 0. The losses below 1000 would likely not even be reported to the insurer, so the insurer’s payment record would only show that 5 payments were made, and might not show how many other losses there were below the deductible of 1000. The insurer’s record would only show payments of 1500, 200, 2000, 4000, 2500, with no other information about losses below 1000. What the insurer has is information about the distribution of $X - 1000$, the amount paid by the insurer. Since we only have data for those losses that are $X > 1000$, we really only have information about the conditional distribution of $X - 1000$ given that $X > 1000$. This is what is meant by the cost per payment random variable, $Y_P$.

For losses that are above the deductible, the cost per payment is equal numerically to the cost per loss, it is the amount paid by the insurer. But there is a meaningful difference between “cost per loss” and “cost per payment”, since not all losses result in a payment. The cost per payment $Y_P$ is the conditional distribution of the cost per loss $Y_L$ given that $X > d$:

$$
Y_P = Y_L |X > d = (X - d)_+ |X > d = (X - d)| |X > d \tag{12.1}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 183 -->

168
Section 12 Policy Deductible II - The Cost Per Payment

Example 12.1. ☑ As an illustration of the cost per payment random variable and its distinction from the cost per loss, let us suppose that $X$ is a discrete 6 point random variable based on the toss of a fair die. The probability function is

$$
\begin{array}{c c c c c c c} X: &amp; 1 &amp; 2 &amp; 3 &amp; 4 &amp; 5 &amp; 6 \\ f (x): &amp; \frac {1}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} \end{array}
$$

Suppose we apply a deductible of 2. The cost per loss random variable will be

$$
\begin{array}{c c c c c c} Y _ {L} = (X - 2) _ {+}: &amp; 0 &amp; 1 &amp; 2 &amp; 3 &amp; 4 \\ \text {probability}: &amp; \frac {2}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} &amp; \frac {1}{6} \end{array}
$$

The cost per payment random variable $Y_P$ is the conditional distribution of $(X - 2)_+$ given that $X > 2$. Probabilities for $Y_P$ are found using the usual definition of conditional probability. Note that $Y_P$ cannot be 0, it can only be 1, 2, 3 or 4.

For instance, $P[Y_P = 1] = P[Y_L = 1|X > 2] = P[X = 3|X > 2] = \frac{1/6}{4/6} = \frac{1}{4}$.

Because of the uniform probability in this example, the other probabilities for $Y_P$ are also each $\frac{1}{4}$:

$$
\begin{array}{c c c c c} Y _ {P} = Y _ {L} | X > d = (X - 2) _ {+} | X > 2: &amp; 1 &amp; 2 &amp; 3 &amp; 4 \\ \text {probability}: &amp; \frac {1}{4} &amp; \frac {1}{4} &amp; \frac {1}{4} &amp; \frac {1}{4} \end{array}
$$

It is always the case that cost per payment $Y_P$ is the $> 0$ part of cost per loss $Y_L$, with conditional probabilities. ☐

This “cost per payment” random variable $Y_P$ is also called the excess loss random variable, and it may be referred to as the left truncated and shifted variable.

$Y_L$ and $Y_P$ do not have the same pdf and cdf. The pdf and cdf of the cost per payment $Y_P$ are the conditional density and distribution function of the cost per loss $Y_L$ given that $X > d$. Note that if the payment is $y > 0$ after deductible is applied, then the original loss is $x = y + d$. The denominator in the conditional density is the probability of the conditional event, $P[X > d] = 1 - F_X(d)$, and

pdf and cdf of $Y_L$:

$$
f _ {Y _ {L}} (y) = \left\{ \begin{array}{l l} F _ {X} (d) &amp; \text {if } y = 0 \\ f _ {X} (y + d) &amp; \text {if } y > 0 \end{array} , F _ {Y _ {L}} (y) = \left\{ \begin{array}{l l} F _ {X} (d) &amp; \text {if } y = 0 \\ F _ {X} (y + d) &amp; \text {if } y > 0 \end{array} \right. \right. \tag {12.2}
$$

pdf and cdf of $Y_P$:

$$
f _ {Y _ {P}} (y) = \frac {f _ {X} (y + d)}{1 - F _ {X} (d)} \text { for } y > 0, F _ {Y _ {P}} (y) = \frac {F _ {X} (y + d) - F _ {X} (d)}{1 - F _ {X} (d)} \text { for } y > 0 \tag {12.3}
$$

The pdf and cdf of cost per loss and cost per payment have rarely appeared on exam questions.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 184 -->

12.2 Expected Cost Per Payment
169

# 12.2 Expected Cost Per Payment

Most of the Exam questions related to policy limits and deductibles involve determination of the expected insurer payment, and some refer to variance. When there is a policy deductible, we must be careful to distinguish between the expected cost per loss and the expected cost per payment. The Loss Models book also identifies the density functions of the cost per loss and cost per payment random variables under the various policy adjustments. FAM Exam questions have generally not focused on those density functions.

We have seen that with a deductible of amount $d$ applied to a loss variable $X$, the cost per payment random variable is the conditional distribution of $(X - d)_{+}$ given than $X > d$.

The expected cost per payment is the conditional expectation

$$
E[Y_P] = E[X - d | X > d]. \tag{12.4}
$$

The expected cost per payment is also referred to as the mean excess loss, or the mean residual loss or mean residual lifetime, and it may be denoted $e(d)$ or $e_X(d)$. You should be prepared to see this terminology and notation. Exam questions might use the terminology "payment per payment" instead of "cost per payment".

The expected cost per payment is the average amount paid by the insurer given that the insurer had to make a payment. The algebraic representation of expected cost per payment is summarized below.

Expected Cost Per Payment With Deductible $d$

Expected cost per payment $= ECP$

$$
\begin{aligned}
&amp;= E[X - d | X > d] = E[Y_P] = e(d) \\
&amp;= \frac{E[Y_L]}{P(X > d)} = \frac{E[(X - d)_+]}{1 - F_X(d)} = \frac{E[X] - E[X \wedge d]}{1 - F(d)} \\
&amp;= \frac{\int_{d}^{\infty} (x - d) \times f(x) \, dx}{1 - F(d)} = \frac{\int_{d}^{\infty} (x - d) \times f(x) \, dx}{\int_{d}^{\infty} f(x) \, dx} \quad \text{(continuous } X) \tag{12.5} \\
&amp;= \frac{\sum_{x_i > d} (x_i - d) \times p(x_i)}{1 - F(d)} = \frac{\sum_{x_i > d} (x_i - d) \times p(x_i)}{\sum_{x_i > d} p(x_i)} \quad \text{(discrete } X) \tag{12.6}
\end{aligned}
$$

It is possible to show that for any loss variable $X > 0$ (continuous or discrete)

$$
E[X - d | X > d] = \frac{\int_{d}^{\infty} [1 - F(x)] \, dx}{1 - F(d)} = \frac{\int_{d}^{\infty} S(x) \, dx}{S(d)} \tag{12.7}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 185 -->

170
Section 12 Policy Deductible II - The Cost Per Payment

Example 12.2. ☑ The continuous random variable $X$ has pdf

$$
f(x) = \begin{cases}
0.005x &amp; \text{if } 0 \leq x \leq 20 \\
0 &amp; \text{otherwise}
\end{cases}
$$

Find

(i) the mean and variance of $X \wedge 10$,
(ii) the mean and variance of the left-censored and shifted variable $(X - 10)_+$,
(iii) the mean and variance of the excess loss random variable $X - 10$ given $X > 10$.

Solution.

(i) The limited expected value with limit $u = 10$ is

$$
\begin{aligned}
E[\min(X, 10)] &amp;= E[X \wedge 10] = \int_{0}^{10} x \times 0.005x \, dx + 10 \times [1 - F(10)] \\
&amp;= \frac{5}{3} + 10 \times [1 - .25] = \frac{55}{6} = 9.17
\end{aligned}
$$

or alternatively,

$$
E[X \wedge 10] = \int_{0}^{10} [1 - F(x)] \, dx = \int_{0}^{10} [1 - 0.0025x^2] \, dx = \frac{55}{6}.
$$

$$
E[(X \wedge 10)^2] = \int_{0}^{10} x^2 \times 0.005x \, dx + 10^2 \times [1 - F(10)] = 12.5 + 10^2 \times [1 - .25] = 87.5
$$

$$
Var[X \wedge 10] = E[(X \wedge 10)^2] - (E[X \wedge 10])^2 = 87.5 - \left(\frac{55}{6}\right)^2 = \frac{125}{36} = 3.47
$$

(ii) $E[(X - 10)_+] = \int_{10}^{20} (x - 10) \times 0.005x \, dx = \frac{25}{6}$,

or alternatively, $E[(X - 10)_+] = \int_{10}^{20} [1 - F(x)] \, dx = \int_{10}^{20} [1 - 0.0025x^2] \, dx = \frac{25}{6}$,

or alternatively, $E[(X - 10)_+] = E[X] - E[X \wedge 10] = \frac{40}{3} - \frac{55}{6} = \frac{25}{6}$.

$$
E[(X - 10)_+^2] = \int_{10}^{20} (x - 10)^2 \times 0.005x \, dx = \frac{175}{6},
$$

and

$$
Var[(X - 10)_+] = E[(X - 10)_+^2] - (E[(X - 10)_+])^2 = \frac{175}{6} - \left(\frac{25}{6}\right)^2 = \frac{425}{36} = 11.81.
$$

(iii) $e(10) = E[X - 10] \times 10 = \frac{E[(X - 10)_+]}{1 - F(10)} = \frac{25/6}{1 - .25} = \frac{50}{9}$.

$$
E[(X - 10)^2] \times 10 = \frac{E[(X - 10)_+^2]}{1 - F(10)} = \frac{175/6}{1 - .25} = \frac{350}{9}.
$$

$$
Var[X - 10] \times 10 = \frac{350}{9} - \left(\frac{50}{9}\right)^2 = \frac{650}{81} = 8.02.
$$

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 186 -->

12.2 Expected Cost Per Payment
171

Example 12.3. Find the pdf, cdf and expected value of the cost per payment random variable when there is a policy deductible of $d$ in each of the following cases.

(a) $X$ is exponential with mean $\theta$.

(b) $X$ has a uniform distribution on $(0, \theta)$, where $d < \theta$.

Solution.

(a) $f_{YP}(y) = \frac{f_X(y + d)}{1 - F_X(d)} = \frac{\frac{1}{\theta}e^{-(y + d) / \theta}}{e^{-d / \theta}} = \frac{1}{\theta} e^{-y / \theta}$

$$
F_{Y_P}(y) = \frac{F_X(y + d) - F_X(d)}{1 - F_X(d)} = \frac{(1 - e^{-(y + d) / \theta}) - (1 - e^{-d / \theta})}{e^{-d / \theta}} = 1 - e^{-y / \theta}
$$

$$
E[Y_P] = \frac{E[Y_L]}{1 - F_X(d)} = \frac{E[X] - E[X \wedge d]}{1 - F_X(d)} = \frac{\theta - \theta(1 - e^{-d / \theta})}{e^{-d / \theta}} = \frac{\theta e^{-d / \theta}}{e^{-d / \theta}} = \theta
$$

Note that the cost per payment random variable $Y_P$ has the same distribution as $X$ (this is unique to the exponential distribution, due to the "lack-of-memory" property that it satisfies). It follows that $Var[Y_P] = Var[Y] = \theta^2$ for the exponential distribution with mean $\theta$ and any deductible $d$.

(b) $f_{YP}(y) = \frac{f_X(y + d)}{1 - F_X(d)} = \frac{\frac{1}{\theta}}{1 - \frac{d}{\theta}} = \frac{1}{\theta - d}$

$$
F_{Y_P}(y) = \frac{F_X(y + d) - F_X(d)}{1 - F_X(d)} = \frac{\frac{y + d}{\theta} - \frac{d}{\theta}}{1 - \frac{d}{\theta}} = \frac{y}{\theta - d}, \text{ for } 0 < y < \theta - d
$$

$$
E[Y_P] = \frac{E[Y_L]}{1 - F_X(d)} = \frac{\theta - d - \frac{\theta^2 - d^2}{2\theta}}{1 - \frac{d}{\theta}} = \frac{\theta - d}{2}
$$

Note that the cost per payment random variable has a uniform distribution on the interval $(0, \theta - d)$, so the variance would be $\frac{(\theta - d)^2}{12}$.

Example 12.4. A jewelry store has obtained two separate insurance policies that together provide full coverage. You are given:

(i) The average ground-up loss is 11,100.

(ii) Policy A has an ordinary deductible of 5,000 with no policy limit.

(iii) Under policy A, the expected amount paid per loss is 6,500.

(iv) Under policy A, the expected amount paid per payment is 10,000.

(v) Policy B has no deductible and a policy limit of 5,000.

Given that a loss has occurred, determine the probability that the payment under policy B is 5,000.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 187 -->

172
Section 12 Policy Deductible II - The Cost Per Payment

## Solution.

$X$ is the ground-up loss random variable. The average ground-up loss is given to be 11,100, so that $E[X] = 11,100$. With a deductible of 5,000 on policy A, the expected amount paid per loss on policy A is given to be 6,500, so that $E[X] - E[X \wedge 5000] = 6,500$, and the expected amount paid per payment is given to be 10,000 so that

$$
\frac{E[X] - E[X \wedge 5000]}{1 - F_X(5000)} = 10,000.
$$

From this given information we get $E[X \wedge 5000] = 11,100 - 6,500 = 4,600$, and

$$
F_X(5000) = 1 - \frac{E[X] - E[X \wedge 5000]}{10,000} = 1 - \frac{6,500}{10,000} = 0.35.
$$

Under Policy B with a limit of 5,000, the payment will be 5,000 if the ground-up loss is at least 5000, and the probability of that is $P[X \geq 5000] = 1 - F_X(5000) = 0.65$.

## The mean residual lifetime

It was noted above that the expected cost per payment is also called the mean excess loss, and is also called the mean residual lifetime. In life contingencies, the complete whole life expectation for someone at age $(z)$ is

$$
\hat{e}_z = \int_0^\infty p_z dt = \int_0^\infty \frac{s(z + t)}{s(z)} dt = \int_z^\infty \frac{s(w)}{s(z)} dw = \frac{\int_z^\infty [1 - F_X(w)] dw}{1 - F_X(z)}. \tag{12.8}
$$

In the final expression on the right, $X$ is age at death. We see that complete whole life expectation, or the mean residual lifetime is the same algebraically as a mean excess loss or expected cost per payment, if we interpret $X$ as age at death instead of size of loss. In other words, $e_z$ is the expected number of years that $(z)$ will live beyond age $z$, given alive at age $z$. Therefore,

$$
\begin{aligned}
E[X - d \mid X > d] &amp;= E[(X - d)_+ \mid X > d] = \frac{E[X] - E[X \wedge d]}{1 - F(d)} = \frac{E[(X - d)_+]}{1 - F(d)} = e(d) = \hat{e}_d \\
&amp;= \frac{\int_d^\infty (t - d)f_X(t)dt}{1 - F_X(d)} = \frac{\int_d^\infty [1 - F_X(t)]dt}{1 - F_X(d)} = \frac{\int_d^\infty S_X(t)dt}{S_X(d)}. \tag{12.9}
\end{aligned}
$$

## 12.3 Variance of Cost Per Payment With Deductible $d$

The variance of the cost per payment is

$$
\begin{aligned}
Var[X - d \mid X > d] &amp;= Var[Y_P] = E\left[Y_P^2\right] - (E[Y_P])^2 \\
&amp;= E\left[(X - d)^2 \mid X > d\right] - (E[X - d \mid X > d])^2. \tag{12.10}
\end{aligned}
$$

It was noted earlier in this section that

$$
E[Y_P] = E[X \quad d \mid X > d] = \frac{E[(X - d)_+]}{1 - F_X(d)} = \frac{E[Y_L]}{P(X > d)}.
$$

It is also true that $E\left[Y_P^2\right] = E\left[(X - d)^2 \mid X > d\right] = \frac{E[(X - d)_+^2]}{1 - F_X(d)} = \frac{E[Y_L^2]}{P(X > d)}. \tag{12.11}

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 188 -->

12.3 Variance of Cost Per Payment With Deductible $d$
173

We can find $E\left[Y_L^2\right] = E\left[(X - d)_+^2\right]$ a couple of ways:

$$
\begin{aligned}
E \left[ Y _ {L} ^ {2} \right] &amp;= E \left[ (X - d) _ {+} ^ {2} \right] = \int_ {d} ^ {\infty} (x - d) ^ {2} \times f _ {X} (x) d x = \int_ {d} ^ {\infty} \left(x ^ {2} - 2 d x + d ^ {2}\right) \times f _ {X} (x) d x \\
&amp;= \int_ {0} ^ {\infty} x ^ {2} f (x) d x - \int_ {0} ^ {d} x ^ {2} f (x) d x + d ^ {2} \times [ 1 - F (d) ] - 2 d \int_ {d} ^ {\infty} (x - d + d) f (x) d x \\
&amp;= E \left[ X ^ {2} \right] - \int_ {0} ^ {d} x ^ {2} f (x) d x - d ^ {2} \times [ 1 - F (d) ] - 2 d \times E [ (X - d) _ {+} ] \\
&amp;= E \left[ X ^ {2} \right] - E \left[ (X \wedge d) ^ {2} \right] - 2 d \times (E [ X ] - E [ X \wedge d ]) \tag{12.12}
\end{aligned}
$$

This last expression allows us to make use of the limited loss moment formulations that are given in the FAM Exam table. Actually, for the exponential, uniform and Pareto distributions, a little later we will see a shortcut for finding $E\left[Y_L^2\right]$ that avoids any integration.

**Example 12.5.** The ground up loss $X$ has a lognormal distribution with parameters $\mu = 4.4$ and $\sigma = 0.64$, and there is an ordinary policy deductible of 20.

Find the mean and variance of $Y_{L}$ and $Y_{P}$.

**Solution.**

$E\left[(X - 20)_{+}\right]$ cannot be found directly by integration.

We use $E[(X - 20)_+] = E[X] - E[X \wedge 20]$ and the FAM Exam table formulation for $E[X \wedge d]$ for the lognormal distribution.

$$
E [ X \wedge 2 0 ] = e ^ {\mu + \frac {1}{2} \sigma^ {2}} \times \Phi \left(\frac {\ln 2 0 - \mu - \sigma^ {2}}{\sigma}\right) + 2 0 \left[ 1 - \Phi \left(\frac {\ln 2 0 - \mu}{\sigma}\right) \right]
$$

With the given parameter values, this becomes

$$
E [ X \wedge 2 0 ] = e ^ {4. 6 0 4 8} \times \Phi (- 2. 8 3) + 2 0 \times [ 1 - \Phi (- 2. 1 9) ] = 1 9. 9 4.
$$

For the lognormal $X$, we have $E[X] = e^{\mu +\frac{1}{2}\sigma^2} = 99.96$, so that

$$
E \left[ Y _ {L} \right] = E \left[ (X - 2 0) _ {+} \right] = 9 9. 9 6 - 1 9. 9 4 = 8 0. 0
$$

The mean of $Y_{P}$ is $E\left[Y_{P}\right] = \frac{E\left[Y_{L}\right]}{1 - F_{X}(20)} = \frac{80.0}{1 - \Phi\left(\frac{\ln 20 - \mu}{\sigma}\right)} = \frac{80}{0.9857} = 81.16.$

To find $Var\left[Y_L\right]$ we first find

$$
E \left[ Y _ {L} ^ {2} \right] = E \left[ (X - 2 0) _ {+} ^ {2} \right] = E \left[ X ^ {2} \right] - E \left[ (X \wedge 2 0) ^ {2} \right] - 4 0 \times \left[ E [ X ] - E [ X \wedge 2 0 ] \right].
$$

For lognormal $X$, from the Table we have $E\left[X^{2}\right] = e^{2\mu + 2\sigma^{2}} = 15,051$, and

$$
\begin{aligned}
E \left[ (X \wedge 2 0) ^ {2} \right] &amp;= e ^ {2 \mu + 2 \sigma^ {2}} \times \Phi \left(\frac {\ln 2 0 - \mu - 2 \sigma^ {2}}{\sigma}\right) + 2 0 ^ {2} \times \left[ 1 - \Phi \left(\frac {\ln 2 0 - \mu}{\sigma}\right) \right] \\
&amp;= e ^ {9. 6 1 9 2} \times \Phi (- 3. 4 7) + 2 0 ^ {2} \times [ 1 - \Phi (- 2. 1 9) ] = 3 9 8. 7
\end{aligned}
$$

Then, $E\left[Y_L^2\right] = 15,051.0 - 398.7 - 40 \times [99.96 - 19.94] = 11,451.5$,

and $Var\left[Y_L\right] = 11,451.5 - 80.0^2 = 5051.5$.

We find $E\left[Y_P^2\right]$ from $E\left[Y_P^2\right] = \frac{E\left[Y_L^2\right]}{1 - F_X(20)} = \frac{11,451}{1 - \Phi\left(\frac{\ln 20 - \mu}{\sigma}\right)} = 11,617,$

and then $Var\left[Y_P\right] = 11,617 - 81.16^2 = 5030$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 189 -->

174 Section 12 Policy Deductible II - The Cost Per Payment

## 12.4 Franchise Deductible $d$

- The franchise deductible was introduced in Section 11. With franchise deductible $d$ applied to loss variable $X$, the amount paid by the insurer is
$$
\begin{cases}
0 &amp; \text{if } X \leq d \\
X &amp; \text{if } X > d
\end{cases}
$$
- The expected cost per loss is $ECL = E[(X - d)_+] + d \times [1 - F_X(d)]$.
- The expected cost per payment is the conditional expectation,
$$
ECP = \frac{ECL}{P[X > d]} = \frac{ECL}{1 - F_X(d)} = \frac{E[(X - d)_+] + d \times [1 - F_X(d)]}{1 - F_X(d)} = \frac{E[(X - d)_+]}{1 - F_X(d)} + d.
\tag{12.13}
$$

Note the expected cost per payment is just $d$ larger than that for an ordinary deductible.

**Example 12.6.** For franchise deductible $d$ find the expected value of

(i) the cost per loss random variable and
(ii) the cost per payment random variable

in each of the following cases:

(a) $X$ is exponential with mean $\theta$.
(b) $X$ has a uniform distribution on $(0, \theta)$, where $d < \theta$.

**Solution.**

(a) (i) For franchise deductible the expected cost per loss is
$$
E[(X - d)_+] + d \times [1 - F_X(d)] = \theta e^{-d/\theta} + d e^{-d/\theta} = (d + \theta) e^{-d/\theta}.
$$

(ii) The expected cost per payment is
$$
\frac{E[(X - d)_+]}{1 - F_X(d)} + d = \theta + d.
$$

(b) (i) The expected cost per loss is
$$
\frac{(\theta - d)^2}{2\theta} + d \times \left[1 - \frac{d}{\theta}\right] = \frac{\theta^2 - d^2}{2\theta}.
$$

(ii) The expected cost per payment is
$$
\frac{\theta - d}{2} + d = \frac{\theta + d}{2}.
$$

☐

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 190 -->

Section 12 Problem Set
175

# Section 12 Problem Set

## Policy Deductible II - The Cost Per Payment

1.  $\star X$  has a uniform distribution on the interval [0,100]. An ordinary deductible of  $d$  is applied.

(a) Find  $d$  if  $E[Y_L] = 32$ .
(b) Find  $d$  if  $E[Y_P] = 32$ .

2.  $\star$  You are given the following information about a Pareto loss distribution:

-  $\alpha > 1$
- expected cost per loss with deductible  $d$  is 1105
- expected cost per payment with deductible  $d$  is 1778
- loss elimination ratio for deductible  $d$  is 0.2633

Find the expected cost per payment if the deductible is doubled to  $2d$ .

(A) Less than 1500
(B) At least 1500, but less than 1700
(C) At least 1700, but less than 1900
(D) At least 1900, but less than 2100
(E) At least 2100

3.  $\star$  Ground up losses are modeled according to an exponential distribution with a mean of 100.

An insurer considers the following two policies.

Policy 1 has no limit but has a deductible of 20.

Policy 2 has no limit but has a deductible of 50.

For each of the two policies the insurer calculates the coefficient of variation for the cost per payment, say  $c_{1}$  (coefficient of variation for Policy 1) and  $c_{2}$ .

By what percentage of  $c_{2}$  is  $c_{2}$  below  $c_{1}$ ?

(A)  $40\%$

(B)  $30\%$

(C)  $0\%$

(D)  $-30\%$

(E)  $-40\%$

4.  $\star$  A jewelry store has obtained two separate insurance policies that together provide full coverage. You are given:

(i) The average ground-up loss is 11,100.
(ii) Policy A has an ordinary deductible of 5,000 with no policy limit.
(iii) Under policy A, the expected amount paid per loss is 6,500.
(iv) Under policy A, the expected cost per payment is 10,000.
(v) Policy B has no deductible and a policy limit of 5,000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 191 -->

176 Section 12 Policy Deductible II - The Cost Per Payment

Given that a loss less than or equal to 5,000 has occurred, what is the expected cost per payment under policy B?

(A) Less than 2,500
(B) At least 2,500, but less than 3,000
(C) At least 3,000, but less than 3,500
(D) At least 3,500, but less than 4,000
(E) At least 4,000

5. ☑ A loss random variable $X$ has the following characteristics. There is a 90% chance of no loss occurring, $X = 0$, and there is a 10% chance that a positive loss occurs. If a positive loss occurs, it is uniformly distributed between 1000 and 5000. An insurance policy on this loss has an ordinary deductible of 2000 applied. Find the expected cost per loss (including when $X = 0$) and the expected cost per payment for this policy.

Find the variance of the cost per loss.

6. ☑ A loss random variable is exponentially distributed with mean $\theta$. A franchise deductible $d$ is chosen to be applied to the loss so that the expected cost per loss is 75% of the expected cost per payment. If the deductible is doubled to $2d$, what is the new expected cost per loss as a percentage of the new expected cost per payment?

(A) 12.5%
(B) 25%
(C) 37.5%
(D) 50%
(E) 56.25%

7. ☑ Losses in 2003 follow a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 5$. Losses in 2004 are uniformly 20% higher than in 2003. An insurance covers each loss subject to an ordinary deductible of 10.

Calculate the Loss Elimination Ratio in 2004.

(A) 5/9
(B) 5/8
(C) 2/3
(D) 3/4
(E) 4/5

8. ☑ Well-Traveled Insurance Company sells a travel insurance policy that reimburses travelers for any expense incurred for a planned vacation that is cancelled because of airline bankruptcies. Individual claims follow a Pareto distribution with $\alpha = 2$ and $\theta = 500$. Because of financial difficulties in the airline industry, Well-Traveled imposes a limit of $1,000 on each claim. If a policyholder's planned vacation is cancelled due to airline bankruptcies and he or she has incurred more than $1,000 in expenses, what is the expected non-reimbursed amount of the claim?

(A) Less than $500
(B) At least $500, but less than $1,000
(C) At least $1,000, but less than $1,500
(D) At least $1,500, but less than $2,000
(E) $2,000 or more

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 192 -->

Section 12 Problem Set
177

9. ☐ An insurer notices that for a particular class of policies, whenever the claim amount is over 1000, the average amount by which the claim exceeds 1000 is 500. The insurer assumes that the claim amount distribution has a uniform distribution on the interval $[0, c]$, where $c > 1000$.

Find the value of $c$ that is consistent with the observation of the insurer.

(A) 1500
(B) 2000
(C) 2500
(D) 4000
(E) 5000

10. ☐ The random variables $X$ and $Y$ have joint density function

$$
f(x, y) = e^{-2x - \frac{y}{2}}, \quad 0 < x < \infty, \quad 0 < y < \infty
$$

Determine the mean residual life function for the marginal distribution of $X$ evaluated at $x = 4$.

(A) $1/4$
(B) $1/2$
(C) 1
(D) 2
(E) 4

11. ☐ $X$ is a mixture of $X_1$ and $X_2$ with mixing weights $a_1$ and $a_2$ so that

$$
f(x) = a_1 \times f_{X_1}(x) + a_2 \times f_{X_2}(x)
$$

$$
ECL = \text{expected cost per loss},
$$

$$
ECP = \text{expected cost per payment and}
$$

$$
LER = \text{loss elimination ratio}.
$$

Which of the following statements are true?

I. With deductible $d$, $ECL_X = a_1 \times ECL_1 + a_2 \times ECL_2$.
II. With deductible $d$, $ECP_X = a_1 \times ECP_1 + a_2 \times ECP_2$.
III. With deductible $d$, $LER_X = a_1 \times LER_1 + a_2 \times LER_2$.

(A) I only
(B) I and II only
(C) I and III only
(D) All
(E) All but I

12. ☐ For an insurance:

(i) Losses can be 100,200 or 300 with respective probabilities 0.2, 0.2, and 0.6.
(ii) The insurance has an ordinary deductible of 150 per loss.
(iii) $Y^P$ is the claim payment per payment random variable.

Calculate $Var(Y^P)$.

(A) 1500
(B) 1875
(C) 2250
(D) 2625
(E) 3000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 193 -->

178
Section 12 Policy Deductible II - The Cost Per Payment

13. Suppose that $X$ has a uniform distribution on the interval [0,1000]. With a deductible of $d$, the mean excess loss is $e(d)$ (this is the expected cost per payment). Find the deductible $d'$ that results in a mean excess loss which is one-half as big ($e(d') = \frac{1}{2} e(d)$).

(A) $1000 - d$

(B) $500 + d$

(C) $500 - \frac{d}{2}$

(D) $1000 - 2d$

(E) $500 + \frac{d}{2}$

14. You are given the following:

- The random variable $X$ follows a Pareto distribution with parameters $\theta = 100, \alpha = 2$.
- The mean residual life function, $e_{X}(k)$ is defined to be $E[X - k \mid X \geq k]$.

(a) Determine the range of $e_X(k)$ over its domain $[0, \infty)$.

(b) $Y = 1.10X$. Determine the range of the function $\frac{e_Y(k)}{e_X(k)}$ over its domain $[0, \infty)$.

(c) $Z = \min(X, 500)$. Determine the range of $e_Z(k)$ over its domain $[0, 500]$.

15. A particular survival distribution has a mean residual lifetime at age $x$ of $e^{-x}, x \geq 0$. Find the survival function of $x, S(x)$.

(A) $e^{x - e^x}$

(B) $e^{1 - e^x}$

(C) $e^{x + 1 - e^x}$

(D) $e^{e^{-x} - 1}$

(E) $e^{e^{-x} - 1 - x}$

16. When an ordinary deductible $d$ is applied to a loss random variable $X$, we can formulate the distribution of $Y_P$, the cost per payment random variable. $Y_P$ is the conditional distribution of $X - d$ given that $X > d$.

For each of the following distributions for $X$, and for ordinary deductible $d > 0$, we wish to investigate the relative tail weights of $Y_P$ and $X$.

I. exponential with mean $\theta > 0$

II. Weibull with parameters $\tau > 1$ and $\theta > 0$

III. Pareto with parameters $\alpha$ and $\theta$

For which of these distributions does $Y_P$ have lighter right tails than $X$?

17. The loss severity random variable $X$ follows the exponential distribution with mean 10,000. Determine the coefficient of variation of the cost per loss variable $Y = \max(X - 30000, 0)$.

(A) 1.0

(B) 3.0

(C) 6.3

(D) 9.0

(E) 39.2

18. In analyzing the behavior of the Loss Elimination Ratio for a particular loss distribution, it is found that at deductible level $c$, the derivative of the LER with respect to $c$ is

$$
\frac{d}{dc} LER(c) = \frac{1}{1000} \times \left(\frac{1000}{1000 + c}\right)^2, \text{ for all } c \geq 0.
$$

Find the mean excess loss for this loss distribution if there is deductible of 1000.

(A) 500

(B) 1000

(C) 1500

(D) 2000

(E) 2500

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 194 -->

Section 12 Problem Set
179

19. ☑ The loss random variable $X$ has an exponential distribution and an ordinary deductible is applied to all losses. You are given the following:

- The variance of the cost per loss random variable is 20,480.
- The variance of the cost per payment random variable (excess loss random variable) is 25,600.

Find the average cost per loss.

(A) Less than 80
(B) At least 80 but less than 83
(C) At least 83 but less than 86
(D) At least 86 but less than 89
(E) At least 89

20. ☑ The loss random variable $X$ has an exponential distribution with mean $\theta$. An ordinary deductible of $d$ is applied and it is found that the mean and variance of the cost per loss random variable are 370.41 and 233,206.20, respectively. Find the variance of the cost per payment (or payment per payment) random variable with an ordinary deductible of $2d$ applied to the same loss random variable.

(A) 150,000
(B) 250,000
(C) 350,000
(D) 450,000
(E) 555,000

21. ☑ A loss is modeled by the random variable $X$, which has an exponential distribution with a mean of 1000. An insurance policy covers part of the loss. There is an ordinary deductible of 1000. If the loss is above 2000 the insurance pays 1000 plus half of the loss above 2000. Determine the expected cost per payment for the insurer.

(A) Less than 200
(B) At least 200 but less than 400
(C) At least 400 but less than 600
(D) At least 600 but less than 800
(E) At least 800

22. ☑ The random variable for a loss, $X$, has the following characteristics:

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

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 195 -->

180 Section 12 Policy Deductible II - The Cost Per Payment

# Section 12 Problem Set Solutions

1. (a) $E[Y_L] = E[(X - d)_+] = \int_{d}^{100}(x - d)\times (.01)dx = \frac{(100 - d)^2}{200} = 32\to d = 20$

(b) $E[Y_P] = \frac{E[Y_L]}{P(X > d)} = \frac{(100 - d)^2}{200} / \left(\frac{100 - d}{100}\right) = \frac{100 - d}{2} = 32 \to d = 36$

2. From the FAM Exam table, for the Pareto distribution, $F(x) = 1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha}, E[X] = \frac{\theta}{\alpha - 1}$ and $E[X \wedge x] = \frac{\theta}{\alpha - 1} \left[1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha - 1}\right]$.

Then $ECL = E[X] - E[X \wedge d] = \left(\frac{\theta}{\alpha - 1}\right)\left(\frac{\theta}{d + \theta}\right)^{\alpha - 1} = 1105$,

$$
ECP = \frac{E[X] - E[X \wedge d]}{1 - F(d)} = \frac{d + \theta}{\alpha - 1} = 1778
$$

$$
LER = \frac{E[X \wedge d]}{E[X]} = 1 - \left(\frac{\theta}{d + \theta}\right)^{\alpha - 1} = 0.2633
$$

Then, $E[X \wedge d] = 0.2633 \times E[X] \to E[X] \times (1 - 0.2633) = 1105 \to E[X] = \frac{\theta}{\alpha - 1} = 1500$.

Then, $\frac{\theta}{d + \theta} = \left(\frac{\theta}{\alpha - 1}\right) / \left(\frac{d + \theta}{\alpha - 1}\right) = \frac{1500}{1778} = 0.8436$.

Then, $1105 = \frac{\theta}{\alpha - 1} \times \left(\frac{\theta}{d + \theta}\right)^{\alpha - 1} = 1500 \times (0.8436)^{\alpha - 1} \to \alpha = 2.8$.

Then, $1778 = \frac{d + \theta}{\alpha - 1} = \frac{d + \theta}{1.8} \to d + \theta = 3200$, and $\frac{\theta}{d + \theta} = 0.8436 \to \theta = 2700$ and $d = 500$.

With deductible of $2d = 1000$, the expected cost per payment is

$$
ECP = \frac{E[X] - E[X \wedge 2d]}{1 - F(2d)} = \frac{2d + \theta}{\alpha - 1} = \frac{1000 + 2700}{2.8 - 1} = 2056.
$$

Answer D

3. If $X$ is exponential with parameter $\theta$ and $Y_P$ is the cost per payment when there is a deductible of $d$, then $Y_P$ also has an exponential distribution with parameter $\theta$.

This is true since if the ground up loss $X$ has an exponential distribution with parameter $\theta$, then the pdf of $X$ is $f_X(x) = \frac{1}{\theta} e^{-x / \theta}$, and the cdf of $X$ is $F_X(x) = 1 - e^{-x / \theta}$.

The pdf of $Y_P$ will be $f_{Y_P}(y) = \frac{f_X(y + d)}{1 - F_X(d)} = \frac{\frac{1}{\theta} e^{-(y + d) / \theta}}{1 - (1 - e^{-d / \theta})} = \frac{1}{\theta} e^{-y / \theta}$.

which is also exponential with parameter $\theta$. Therefore for both deductibles the cost per payment made has an exponential distribution with mean 100 and therefore both policies have the same coefficient of variation.

Answer C

4. Policy B pays the ground up loss $X$ up to a maximum payment of 5000. Policy B pays the limited loss $Y = X \wedge 5000$, which has a mixed distribution with density function

$$
f_B(y) = \left\{ \begin{array}{l l} f_X(y) &amp; \text{for } y < 5000 \\ 1 - F_X(5000) &amp; \text{for } y = 5000 \end{array} \right..
$$

The conditional distribution of amount paid under policy B given that a loss $X$ is less than or equal to 5000 has pdf $f_{B|X\leq 5000}(x) = \frac{f_X(x)}{F_X(5000)}$ for $x\leq 5000$ (and $f_{B|X\leq 5000}(x) = 0$ if $x > 5000$, since it is impossible for $X$ to be greater than 5000 if we are given that $X$ is less than or equal to 5000). The expected payment under policy B given that a loss less than or equal to 5000 has occurred is

$$
\int_0^{5000} x \times f_{B|X\leq 5000}(x) dx = \int_0^{5000} x \times \frac{f_X(x)}{F_X(5000)} dx = \frac{\int_0^{5000} x \times f_X(x) dx}{F_X(5000)}.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 196 -->

Section 12 Problem Set Solutions
181

In order to compete this calculation, we need the values of $\int_0^{5000}x\times f_X(x)dx$ and $F_{X}(5000)$.

We are given $E[X] = 11,100$ (average ground up loss). Policy A has a deductible of 5000, and we are given that the expected amount paid per loss under policy A is 6500. Therefore,

$$
E \left[ (X - 5000) _ {+} \right] = E [ X ] - E [ X \wedge 5000 ] = 6500
$$

and it follows that

$$
E [ X \wedge 5000 ] = 4600.
$$

We are also given that the expected cost per payment for policy A is 10,000. Therefore,

$$
E \left[ Y _ {P} \right] = \frac {E [ X ] - E [ X \wedge 5000 ]}{P [ X > 5000 ]} = \frac {6500}{1 - F _ {X} (5000)} = 10,000.
$$

It follows that $F_{X}(5000) = 0.35$. We now use the relationship

$$
E [ X \wedge 5000 ] = \int_ {0} ^ {5000} x \times f _ {X} (x) d x + 5000 \times \left[ 1 - F _ {X} (5000) \right]
$$

to get

$$
4600 = \int_ {0} ^ {5000} x \times f _ {X} (x) d x + 5000 \times [ 1 - 0.35 ]
$$

so that

$$
\int_ {0} ^ {5000} x \times f _ {X} (x) d x = 1350.
$$

Finally, the conditional expectation we are trying to find (the expected cost per payment under policy B given that a loss less than or equal to 5000 has occurred) is

$$
\frac {\int_ {0} ^ {5000} x \times f _ {X} (x) d x}{F _ {X} (5000)} = \frac {1350}{0.35} = 3857
$$

Answer D

5. The distribution of $X$ is a mixture of a discrete point at $X = 0$, with mixing weight $P[X = 0] = 0.9$, and a continuous uniform distribution on then interval [1000,5000] with mixing weight 0.1. The pdf of $X$ on [1000,5000] is

$$
f _ {X} (x) = 0.1 \times 0.00025 = 0.000025 \text{ for } 1000 \leq x \leq 5000.
$$

The cost per loss variable is $Y_{L} = (X - 2000)_{+} = \left\{ \begin{array}{ll} 0 &amp; \text{if } X \leq 2000 \\ X - 2000 &amp; \text{if } X > 2000 \end{array} \right.$

$$
E \left[ Y _ {L} \right] = \int_ {2000} ^ {5000} (x - 2000) \times f _ {X} (x) d x = \int_ {2000} ^ {5000} (x - 2000) \times 0.000025 d x = 112.5
$$

$$
E \left[ Y _ {L} ^ {2} \right] = \int_ {2000} ^ {5000} (x - 2000) ^ {2} \times 0.000025 d x = 225,000
$$

$$
Var \left[ Y _ {L} \right] = 225,000 - (112.5) ^ {2} = 212,343.75
$$

The expected cost per payment is $E[Y_P] = \frac{E[Y_L]}{P(X > 2000)} = \frac{112.5}{0.075} = 1500$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 197 -->

182 Section 12 Policy Deductible II - The Cost Per Payment

6. With either an ordinary deductible or a franchise deductible, the relationship between $ECL$ and $ECP$ is $ECP = \frac{ECL}{1 - F_X(d)}$, or $ECL = [1 - F_X(d)] \times ECP$

We are given that $ECL = 0.75 \times ECP$

Therefore, since $ECL = [1 - F(d)] \times ECP$,

it follows that $F(d) = 0.25 = 1 - e^{d / \theta} \rightarrow e^{-d / \theta} = 0.75$.

Then, if $d$ is doubled, $e^{-2d / \theta} = (e^{-d / \theta})^2 = 0.5625$, and

$$
ECL = [1 - F(2d)] \times ECP = 0.5625 \times ECP.
$$

Answer E

7. Using the Pareto $X$ from 2003, the loss in 2004 is $1.2X$. The loss elimination ratio in 2004 with an ordinary deductible of 10 is

$$
\frac{E[1.2X \wedge 10]}{E[1.2X]} = \frac{1.2 \times E[X \wedge \frac{10}{1.2}]}{1.2 \times E[X]} = \frac{E[X \wedge \frac{10}{1.2}]}{E[X]}
$$

$$
E[X] = \frac{5}{2 - 1} = 5
$$

and $E[X \wedge \frac{10}{1.2}] = \left(\frac{5}{2 - 1}\right) \times \left[1 - \left(\frac{5}{\frac{10}{1.2} + 5}\right)^{2 - 1}\right] = 3.125$

The LER in 2004 is $\frac{3.125}{5} = 0.625$. Note that since Pareto is a scale distribution, the distribution of $1.2X$ is also Pareto with the same value of $\alpha = 2$ and a value for $\theta$ scaled up by $20\%$, so the new value of $\theta$ is 6.

Answer B

8. For a loss $X$ and number $d$, it is always true that $E[X] = E[X \wedge d] + E[(X - d)_+]$

This indicates that the total loss can be separated into two parts, the part of the loss paid on a policy with limit $d$, and the part of the loss paid on a policy with deductible $d$. Therefore, for a policy with a limit of $d$, the expected amount not reimbursed when a claim occurs is $E[(X - d)_+]$, which is the expected cost per loss for a policy with a deductible of $d$.

We are asked to find the expected non-reimbursed cost of the claim if the claim is over 1000.

The expected amount not reimbursed, given that the claim is greater than 1000, is the conditional expectation $E[(X - 1000)_+ \mid X > 1000] = \frac{E[(X - 1000)_+]}{1 - F_X(1000)}$.

For this problem, $E[(X - 1000)_+] = E[X] - E[X \wedge 1000]$.

The total loss is $E[X] = \frac{\theta}{\alpha - 1} = \frac{500}{2 - 1} = 500$.

For the Pareto distribution, the expected payment on a policy with limit $u$ is

$$
E[X \wedge u] = \frac{\theta}{\alpha - 1} \times \left[1 - \left(\frac{\theta}{u + \theta}\right)^{\alpha - 1}\right],
$$

and the distribution function is $F(x) = 1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha}$.

In this case, $E[X \wedge 1000] = \frac{500}{2 - 1} \times \left[1 - \left(\frac{500}{1000 + 500}\right)^{2 - 1}\right] = \frac{1000}{3}$

and $F_X(1000) = 1 - \left(\frac{500}{1000 + 500}\right)^2 = \frac{8}{9}$.

Therefore, the expected amount not reimbursed by the policy with limit 1000 is

$$
\frac{E[(X - 1000)_+]}{1 - F_X(1000)} = \frac{E[X] - E[X \wedge 1000]}{1 - F_X(1000)} = \frac{500 - \frac{1000}{3}}{1 - \frac{8}{9}} = 1500.
$$

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 198 -->

Section 12 Problem Set Solutions
183

9. If the claim amount $X$ is uniform on the interval $[0, c]$, then the conditional density is
$$
f(x \mid X > 1000) = \frac{f(x)}{P[X > 1000]} = \frac{1/c}{(c - 1000)/c} = \frac{1}{c - 1000}, \text{ for } 1000 < x < c.
$$
This conditional density is uniform on the interval $[0, c - 1000]$, and has a mean of $\frac{c - 1000}{2}$. In order for this to be 500, we must have $\frac{c - 1000}{2} = 500$, so that $c = 2000$.

Answer B

10. The mean residual lifetime is the mean excess loss. The marginal distribution of $X$ has pdf $\int_0^\infty e^{-2x - \frac{b}{2}} dy = 2e^{-2x}$, so $X$ has an exponential distribution with mean $\frac{1}{2}$. Because of the lack of memory property of the exponential distribution, the mean excess loss for any deductible $d$ is the same as the original exponential distribution loss mean, $\frac{1}{2}$.

Alternatively, $e_X(d) = \frac{E[X] - E[X \wedge d]}{1 - F(d)} = \frac{\int_d^\infty [1 - F(x)] dx}{1 - F(d)} = \frac{\int_d^\infty e^{-2x} dx}{e^{-2d}} = \frac{\frac{1}{2} e^{-2d}}{e^{-2d}} = \frac{1}{2}$

Answer B

11. I. $ECL_X = E[X] - E[X \wedge d] = \int_d^\infty S_X(x) dx$

$$
\begin{aligned}
&amp;= \int_{d}^{\infty} \left[ a_1 \times S_{X_1}(x) + a_2 \times S_{X_2}(x) \right] dx \\
&amp;= a_1 \times \int_{d}^{\infty} S_{X_1}(x) dx + a_2 \times \int_{d}^{\infty} S_{X_2}(x) dx \\
&amp;= a_1 \times ECL_1 + a_2 \times ECL_2.
\end{aligned}
$$

$$
\begin{aligned}
&amp;\text{It. } ECP_X = \frac{E[X] - E[X \wedge d]}{S(d)} = \frac{ECL_X}{a_1 \times S_{X_1}(d) + a_2 \times S_{X_2}(d)} \\
&amp;= \frac{a_1 \times ECL_1 + a_2 \times ECL_2}{a_1 \times S_{X_1}(d) + a_2 \times S_{X_2}(d)} \\
&amp;= a_1 \times \frac{ECL_1}{a_1 \times S_{X_1}(d) + a_2 \times S_{X_2}(d)} + a_2 \times \frac{ECL_2}{a_1 \times S_{X_1}(d) + a_2 \times S_{X_2}(d)}.
\end{aligned}
$$

However, $a_1 \times S_{X_1}(d) + a_2 \times S_{X_2}(d)$ is not necessarily equal to $S_{X_1}(d)$, so that $\frac{ECL_1}{a_1 \times S_{X_1}(d) + a_2 \times S_{X_2}(d)} \neq \frac{ECL_1}{S_{X_1}(d)} = ECP_1$, and similarly for $ECP_2$.

Therefore, in general $ECP_X \neq a_1 \times ECP_1 + a_2 \times ECP_2$. False.

$$
\begin{aligned}
&amp;\text{III. } LER_X = \frac{E[X \wedge d]}{E[X]} = \frac{a_1 \times E[X_1 \wedge d] + a_2 \times E[X_2 \wedge d]}{a_1 \times E[X_1] + a_2 \times E[X_2]} \\
&amp;= a_1 \times \frac{E[X_1 \wedge d]}{a_1 \times E[X_1] + a_2 \times E[X_2]} + a_2 \times \frac{E[X_2 \wedge d]}{a_1 \times E[X_1] + a_2 \times E[X_2]}.
\end{aligned}
$$

Since it will generally be the case that

$$
E[X_1] \neq a_1 \times E[X_1] + a_2 \times E[X_2] \text{ (and the same for } X_2\text{)}
$$

$$
\frac{E[X_1 \wedge d]}{a_1 \times E[X_1] + a_2 \times E[X_2]} \neq LER_1 \text{ (and the same for } X_2\text{)}
$$

so that

$$
LER_X \neq a_1 \times LER_1 + a_2 \times LER_2. \quad \text{False}.
$$

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 199 -->

184 Section 12 Policy Deductible II - The Cost Per Payment

12. $Y^{P}$ is the conditional random variable $Y - 150$ given the $Y > 150$.

The variance of $Y^{P}$ is $E\left[(Y - 150)^{2} \mid Y > 150\right] - (E[Y - 150 \mid Y > 150])^{2}$.

$$
E [ Y - 1 5 0 \mid Y > 1 5 0 ] = \frac {E [ (Y - 1 5 0) _ {+} ]}{P (Y > 1 5 0)} = \frac {0 \times 0 . 2 + 5 0 \times 0 . 2 + 1 5 0 \times 0 . 6}{0 . 2 + 0 . 6} = 1 2 5
$$

$$
E \left[ (Y - 1 5 0) ^ {2} \mid Y > 1 5 0 \right] = \frac {E \left[ (Y - 1 5 0) _ {+} ^ {2} \right]}{P (Y > 1 5 0)} = \frac {0 ^ {2} \times 0 . 2 + 5 0 ^ {2} \times 0 . 2 + 1 5 0 ^ {2} \times 0 . 6}{0 . 2 + 0 . 6} = 1 7, 5 0 0
$$

$$
V a r \left[ Y ^ {P} \right] = 1 7, 5 0 0 - (1 2 5) ^ {2} = 1 8 7 5.
$$

An alternative solution is based on the following observation that is unique to this problem. The cost per payment distribution is 50 with prob. 0.25 and 150 with prob. 0.75. This can be formulated as $50 + 100K$, where $P[K = 0] = .25$ and $P[K = 100] = .75$.

The variance is then $100^2 \times 0.25 \times 0.75 = 1875$.

Answer B

13. The mean excess loss with deductible $d$ is

$$
e (d) = \frac {E [ X ] - E [ X \wedge d ]}{1 - F (d)} = \frac {5 0 0 - d + \frac {d ^ {2}}{2 0 0 0}}{1 - \frac {d}{1 0 0 0}} = \frac {(5 0 0 - \frac {d}{2}) \times (1 - \frac {d}{1 0 0 0})}{1 - \frac {d}{1 0 0 0}} = 5 0 0 - \frac {d}{2},
$$

and with deductible $d^{\prime}$ it is $e(d^{\prime}) = 500 - \frac{d^{\prime}}{2} = \frac{1}{2}\times (500 - \frac{d}{2})\to d^{\prime} = 500 + \frac{d}{2}$

Answer E

14. For the Pareto distribution,

$$
E [ X ] = \frac {\theta}{\alpha - 1}, E [ X \wedge k ] = \frac {\theta}{\alpha - 1} \times \left[ 1 - \left(\frac {\theta}{k + \theta}\right) ^ {\alpha - 1} \right], F (k) = 1 - \left(\frac {\theta}{k + \theta}\right) ^ {\alpha}
$$

(a) $e_{X}(k) = \frac{E[X] - E[X\wedge k]}{1 - F(k)} = \frac{100 - 100\times\left[1 - \left(\frac{k + 100}{100}\right)\right]}{\left(\frac{100}{k + 100}\right)^{2}} = k + 100.$ Range is $[100,\infty)$
(b) $F_{Y}(y) = P[Y\leq y] = P[1.1X\leq y] = F_{X}\left(\frac{y}{1.1}\right) = 1 - \left(\frac{\theta}{\frac{y}{1.1} + \theta}\right)^{\alpha} = 1 - \left(\frac{1.1\theta}{y + 1.1\theta}\right)^{\alpha}$

This shows that $Y$ has a Pareto distribution with parameters $1.1\theta = 110$ and $\alpha = 2$.

Therefore, $e_{Y}(k) = \frac{110 - 110 \times \left[1 - \frac{110}{k + 110}\right]}{\left(\frac{110}{k + 110}\right)^{2}} = k + 110$

Then $\frac{e_Y(k)}{e_X(k)} = \frac{k + 110}{k + 100}$, which has a range of (1,1.1] (as $k \to \infty$, the ratio goes to 1, and at $k = 0$, the ratio is 1.1)

(c) $e_Z(k) = \frac{E[Z] - E[Z\wedge k]}{1 - F_Z(k)}\times E[Z] = E[X\wedge 500] = 100\times \left[1 - \left(\frac{100}{500 + 100}\right)\right] = 83.33.$

For $k \leq 500, E[Z \wedge k] = E[X \wedge k] = 100 \times \left[1 - \frac{100}{k + 100}\right]$

and $F_{Z}(k) = F_{X}(k) = 1 - \left(\frac{100}{k + 100}\right)^{2}.$

Therefore, $e_Z(k) = \frac{83.33 - (100)\left[1 - \frac{100}{k + 100}\right]}{\left(\frac{100}{k + 100}\right)^2} = k + 100 - 16.67 \times \left(\frac{k + 100}{100}\right)^2.$

On the interval $0 \leq k \leq 500$ the maximum and minimum are either at the endpoints $k = 0$ or 500 or at a critical point. The critical points occur where

$1 - 16.67 \times 2 \times \frac{k + 100}{100} \times \frac{1}{100} = 0$, so that $k = 200$.

The values of $e_Z(k)$ at these points are $e_Z(0) = 83.33, e_Z(500) = 0, e_Z(200) = 150$.

The min and max of $e_Z(k)$ are 0 and 150. The range is [0,150].

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 200 -->

Section 12 Problem Set Solutions
185

15. The mean residual lifetime of $X$ with deductible $x$ is $\frac{\int_{x}^{\infty} S(t) dt}{S(x)}$. We are given that this is $e^{-x} = \frac{\int_{x}^{\infty} S(t) dt}{S(x)}$. If we differentiate both sides with respect to $x$ we get

$$
- e^{-x} = \frac{S(x) \times [-S(x)] - \left[ \int_{x}^{\infty} S(t) dt \right] \times S'(x)}{[S(x)]^2} = -1 - \frac{S'(x)}{S(x)} \times \frac{\int_{x}^{\infty} S(t) dt}{S(x)} = -1 - \frac{S'(x)}{S(x)} \times e^{-x}
$$

Therefore, $\frac{S'(x)}{S(x)} = 1 - e^x$. From the chain rule of calculus we have

$\frac{d}{dx} \ln[S(x)] = \frac{S'(x)}{S(x)} = 1 - e^x$, and therefore $\ln[S(x)] = x - e^x + c$ (antiderivative of $1 - e^x$), and then $S(x) = e^{x - e^x + c}$. Since $S(0) = 1$ for any survival function, it follows that

$S(0) = e^{0 - c^0 + c} = e^0$, so that $c = 1$, and $S(x) = e^{x + 1 - e^x}$.

Answer C

16. We say that $Y$ has a lighter right tail than $X$ if $\lim_{x \to \infty} \frac{S_Y(x)}{S_X(x)} = 0$.

I. If $X$ has an exponential distribution with mean $\theta$, then $Y_P$ also has an exponential distribution with mean $\theta$. Therefore, $X$ and $Y_P$ have proportional tail weights. $Y_P$ does not have a lighter right tail than $X$.

II. If $X$ has a Weibull distribution, then $S_X(x) = e^{-(x / \theta)^\tau}$.

The survival function for $Y_P$ is

$$
\begin{array}{l}
S_{Y_P}(x) = P(Y_P > x) = P(X - d > x \mid X > d) = P(X > d + x \mid X > d) \\
= P(X > d + x \mid X > d) = \frac{P(X > d + x)}{P(X > d)} = \frac{e^{-[(d + x) / \theta]^{\tau}}}{e^{-(d / \theta)^{\tau}}}
\end{array}
$$

Then $\frac{S_{Y_P}(x)}{S_X(x)} = \frac{e^{-[(d + x) / \theta]^{\tau}}}{e^{-(d / \theta)^{\tau}}} / e^{-(x / \theta)^{\tau}} = \frac{e^{-[(d + x) / \theta]^{\tau}}}{e^{-(d / \theta)^{\tau}} e^{-(x / \theta)^{\tau}}} = e^{-\frac{1}{\theta^{\tau}}[(d + x)^{\tau} - d^{\tau} - x^{\tau}]}$.

Since $\tau > 1$, it follows that $(d + x)^{\tau} - d^{\tau} - x^{\tau} \to \infty$ as $x \to \infty$.

Therefore, $\lim_{x\to \infty}\frac{S_{Y_P}(x)}{S_X(x)} = 0$, so $Y_P$ does have a lighter right tail than $X$.

III. If $X$ is Pareto with parameters $\alpha$ and $\theta$, then $S_X(x) = \left(\frac{\theta}{x + \theta}\right)^{\alpha}$.

Also, for this $X$, the distribution of $Y_P$ is also Pareto, but with parameters $\alpha$ and $\theta + d$.

Therefore, the survival function for $Y_P$ is $S_{Y_P}(x) = \left(\frac{\theta + d}{x + \theta + d}\right)^{\alpha}$.

Then $\frac{S_{Y_P}(x)}{S_X(x)} = \left(\frac{\theta + d}{x + \theta + d}\right)^{\alpha} / \left(\frac{\theta}{x + \theta}\right)^{\alpha} = \left(\frac{\theta + d}{\theta}\right)^{\alpha} \times \left(\frac{x + \theta}{x + \theta + d}\right)^{\alpha}$,

and $\lim_{x\to \infty}\frac{S_{Y_P}(x)}{S_X(x)} = (\frac{\theta + d}{\theta})^{\alpha}$.

Since this is between 0 and $\infty$, $X$ and $Y_P$ have proportional right tail weights.

17. The coefficient of variation of $Y$ is $\frac{\sqrt{Var(Y)}}{E(Y)}$.

$$
Y = X - (X \wedge 30000), \text{ so } E(Y) = E(X) - E(X \wedge 30000)
$$

For an exponential random variable $W$ with mean $\theta$, $E(W \wedge u) = \theta (1 - e^{-u / \theta})$.

It follows that $E(X \wedge 30000) = 10,000(1 - e^{-30,000 / 10,000}) = 9502$.

Then, $E(Y) = 10,000 - 9502 = 498$

$$
\begin{array}{l}
Var(Y) = E(Y^2) - [E(Y)]^2 \\
E(Y^2) = \int_{30000}^{\infty} (x - 30000)^2 \times \frac{1}{10,000} e^{-x / 10,000} dx
\end{array}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 201 -->

186 Section 12 Policy Deductible II - The Cost Per Payment

Using the change of variable $ z = x - 30,000 $, this integral becomes

$$
\begin{array}{l}
\int_{0}^{\infty} z^{2} \times \frac{1}{10,000} e^{-(z + 30,000)/10,000} dz = e^{-3} \times \int_{0}^{\infty} z^{2} \times \frac{1}{10,000} e^{-z/10,000} dz \\
= e^{-3} \times (2 \times 10,000^{2}) = 9,957,414
\end{array}
$$

(the integral is the 2nd moment of an exponential random variable with mean 10,000).

Then, $ Var(Y) = 9,957,414 - 498^{2} = 9,709,410 $.

The coefficient of variation of $ Y $ is $ \frac{\sqrt{9,709,410}}{498} = 6.26 $.

Note that we can use the following approach to get $ E(Y^2) $.

If $ W $ has an exponential distribution with mean $ \theta $, then the conditional distribution of $ W - d $ given that $ W > d $ also has an exponential distribution with mean $ \theta $.

Therefore, $ E\left[(W - d)^2 \mid W > d\right] = 2\theta^2 $. But it is also true that

$$
E \left[ (W - d)^{2} \mid W > d \right] = \frac{E \left[ (W - d)^{2} \right]}{P (W > d)},
$$

so that $ E\left[(W - d)_{+}^{2}\right] = E\left[(W - d)^{2} \mid W > d\right] \times P[W > d] = 2\theta^{2} \times e^{-d / \theta} $.

Applying this to $ X $, and $ Y = (X - 30000)_{+} $, we see that

$$
\begin{array}{l}
E (Y^{2}) = E \left[ (X - 30000)_{+}^{2} \right] \\
= E \left[ (X - 30000)^{2} \mid X > 30000 \right] \times P (X > 30000) \\
= 2 \times 10,000^{2} \times e^{-30,000 / 10,000} \\
= 9,957,414.
\end{array}
$$

Answer C

18. $ \frac{E[X \wedge c]}{E[X]} = \frac{\int_{0}^{c} x \times f_{X}(x) dx + c \times [1 - F_{X}(c)]}{E[X]} $. Using the product rule for differentiation we get

$$
\frac{d}{dc} \operatorname{LER}(c) = \frac{1}{E[X]} \times \left[ c \times f_{X}(c) + 1 - F_{X}(c) - c \times f_{X}(c) \right] = \frac{1 - F_{X}(c)}{E[X]}
$$

The mean excess loss with a deductible of $ d $ is $ E[X - d \mid X > d] = \frac{E[X] - E[X \wedge d]}{1 - F(d)} $.

If $ c = 0 $, then $ \left. \frac{d}{dc} LER(c) \right|_{c=0} = \frac{1 - F_X(0)}{E[X]} = \frac{1}{E[X]} $.

From the given derivative, substituting in $ c = 0 $ we get $ \frac{1}{E[X]} = \frac{1}{1000} $, so that $ E[X] = 1000 $.

Then, substituting $ c = 1000 $ into the given derivative formula, we have

$$
\frac{1}{1000} \times \left( \frac{1000}{1000 + 1000} \right)^{2} = \frac{1 - F_{X}(1000)}{E[X]} = \frac{1 - F_{X}(1000)}{1000} \text{, from which we get } F_{X}(1000) = 0.75
$$

We also have $ \frac{d}{dc} LER(c) = \frac{1 - F_X(c)}{E[X]} = \frac{1 - F_X(c)}{1000} = \frac{1}{1000} \times \left( \frac{1000}{1000 + c} \right)^2 $,

so that $ F_{X}(c) = 1 - \left( \frac{1000}{1000 + c} \right)^{2} $. This is a Pareto distribution with $ \alpha = 2 $ and $ \theta = 1000 $.

Once the identification of the Pareto distribution is made, the limited expected value $ E[X \wedge 1000] $ can be found from the FAM Exam Table of Distributions, from the relationship $ E[X \wedge d] = \frac{\theta}{\alpha - 1} \times \left[ 1 - \left( \frac{\theta}{d + \theta} \right)^{\alpha - 1} \right] $, so that $ E[X \wedge 1000] = \frac{1000}{2 - 1} \times \left[ 1 - \left( \frac{1000}{1000 + 1000} \right)^{2 - 1} \right] = 500 $.

Alternatively, if it had not been noticed that the distribution was Pareto, once $ F_{X}(c) $ is known, it is possible to find $ E[X \wedge d] $ from $ E[X \wedge d] = \int_{0}^{d} [1 - F_{X}(x)] dx $.

The mean excess loss for this loss distribution with a deductible of 1000 is $ E[X - 1000 \mid X > 1000] = \frac{E[X] - E[X \wedge 1000]}{1 - F_X(1000)} = \frac{1000 - 500}{1 - 0.75} = 2000 $.

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 202 -->

Section 12 Problem Set Solutions
187

19. $X$ has an exponential distribution with mean $\theta$ and an ordinary deductible of $d$ is applied. The cost per loss random variable $Y_{L}$ has mean $E[Y_L] = E[(X - d)_+] = \theta e^{-d / \theta}$, and has variance $Var[Y_L] = \theta^2 e^{-d / \theta}\times (2 - e^{-d / \theta}) = 20,480$ (the derivation is in Example 12.2).

Since $X$ is exponential, the cost per payment (excess loss) random variable $Y_{P}$ is exponential with mean $\theta$, and variance $\theta^2 = 25,600$. Therefore, $\theta = 160$.

We then get the equation $25,600e^{-d / \theta}(2 - e^{-d / \theta}) = 20,480$, so that $e^{-d / \theta}(2 - e^{-d / \theta}) = .80$. If we let $c = e^{-d / \theta}$, then we get a quadratic equation in $c$: $c(2 - c) = .8$, or $c^2 - 2c + .8 = 0$.

The roots are $c = 0.5528, 1.4472$.

Since $c = e^{-d / \theta}$, we ignore the root greater than 1.

Then $e^{-d / 160} = 0.5528$ (so that $d = 94.84$).

The average cost per loss is $E[Y_L] = 160(.5528) = 88.4$.

Answer D

20. $E[Y_L] = \theta e^{-d / \theta} = 370.41$ and $Var[Y_L] = \theta^2 e^{-d / \theta}\times (2 - e^{-d / \theta}) = 233,206.20$

Then $\frac{Var[Y_L]}{(E[Y_L])^2} = \frac{\theta^2e^{-d / \theta}(2 - e^{-d / \theta})}{\theta^2e^{-2d / \theta}} = e^{d / \theta}\times (2 - e^{-d / \theta}) = \frac{233,206.20}{370.41^2} = 1.69971$

Solving for $e^{d / \theta}$ results in $e^{d / \theta} = 1.3449885$. From $\theta e^{-d / \theta} = 370.41$ we get $\theta = 500$.

For the exponential distribution with mean $\theta$ and any ordinary deductible, the variance of the cost per payment random variable is the same as the original loss random variable, which is $\theta^2$. In this case, that is 250,000.

Answer B

21. The expected cost per loss for the insurer is

$E[X \wedge 2000] - E[X \wedge 1000] + .5 \times (E[X] - E[X \wedge 2000]) = 300.2$ (from the FAM Exam tables). The expected cost per payment is

$$
\frac{\text{Expected Cost Per Loss}}{\text{Probability That a Payment is Made}} = \frac{300.2}{P(X > 1000)} = \frac{300.2}{e^{-1}} = 816.1.
$$

Answer E

22. Mean excess loss with deductible of $d$ is $\frac{E[X] - E[X \wedge d]}{1 - F(d)}$.

We are given that $F(1000) = 1$, so that all losses are $\leq 1000$.

Therefore $E[X] = E[X \wedge 1000] = 331$. Then,

$$
\frac{E[X] - E[X \wedge 100]}{1 - F(100)} = \frac{331 - 91}{1 - 0.2} = 300.
$$

Answer B

![img-0.jpeg](_assets/Section 12 Policy Deductible II - The Cost Per Payment/p202-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 203 -->

^{}[]
