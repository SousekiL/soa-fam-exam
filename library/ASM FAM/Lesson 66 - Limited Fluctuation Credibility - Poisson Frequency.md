<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 66 Limited Fluctuation Credibility: Poisson Frequency -->



<!-- page 1299 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 66

# Limited Fluctuation Credibility: Poisson Frequency

Reading: Loss Models Fifth Edition 16.1–16.3

We begin with the following situation.

Your company offers a group medical coverage. Ventnor Manufacturing, a company with 1000 employees, placed its health coverage with your firm. The rate you charge is based on a pure premium of 900. This pure premium represents your expectation of 0.2 claims per employee, each one averaging 4500.

After one year, Ventnor has submitted 160 claims averaging 5000. The VP of Human Resources of Ventnor meets with your company's salesman. He argues that Ventnor's average cost per employee is 0.16 claims times 5000 per claim, or 800, which is less than your assumption of 900. Ventnor's employees have superior health records. Therefore the premium being charged for this coverage should be reduced. What is your response?

One way to approach the above situation is to temporarily ignore your estimate of expected pure premium. Instead, you want to determine whether you would be justified using a pure premium based on Ventnor's experience alone.

To start, you can build a 90% confidence interval for Ventnor's aggregate claims. The sample mean of aggregate claims, 160(5000), is the center of the confidence interval. We need to calculate the variance, and we will have to make some assumptions in order to do that. Suppose that, based on the data you have for Ventnor's claims, you estimate the variance of claim size as 1,000,000. (This estimate may simply be the unbiased sample variance of the claims.) You also assume that claim frequency is Poisson. For a compound Poisson distribution, if the Poisson parameter is $\lambda$, the mean of claim size is $\mu$, and the variance is $\sigma^2$, then, by equation (58.4) on page 1092 the variance is

$$
\operatorname{Var}(S) = \lambda (\mu^2 + \sigma^2)
$$

In this case, if we assume that mean expected claims and mean loss size are equal to the Ventnor experience (160 and 5000 respectively), then the variance is $160(5000^2 + 1,000,000) = 160(26,000,000)$. The confidence interval for aggregate claims is then

$$
160(5000) \pm 1.645 \sqrt{160(26,000,000)}.
$$

If we charge 160(5000), can we tolerate this amount of fluctuation? The question is, what percentage of the mean is that "plus or minus" term? Well, we can divide the "plus or minus" term by the mean:

$$
\frac{1.645 \sqrt{160(26,000,000)}}{160(5000)} = 0.1326.
$$

13.26% is a lot of fluctuation! You can tolerate 5% fluctuation, but no more. So we don't want to charge 160(5000).

But we can still do something. We can use a weighted average of what we think the right rate is based on the general population (900) and Ventnor's experience rate. The point is that the "right rate" has no variance. If we use $1 - \alpha$ times our rate and $\alpha$ times Ventnor's experience rate, then the variance of the sum will be $\alpha^2$ times the variance of using 100% of Ventnor's experience rate. The standard deviation will be $\alpha$ times the standard deviation of using 100% of Ventnor's experience rate.

We said that we want 5% fluctuation. So we want the standard deviation to be $0.05 / 0.1326 = 0.3771$ of the standard deviation of Ventnor's experience. This means putting 0.3771 weight on Ventnor's experience and the rest

1277



<!-- page 1300 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

of the weight on 900. By doing this, the fluctuation of the rate will be $\left(\frac{\partial.05}{\partial.1326}\right)(0.1326) = 0.05$ of the mean. Our conclusion is that we will offer Ventnor the following pure premium:

$$
0.3771(800) + 0.6229(900) = 862.29
$$

The above is an illustration of the limited fluctuation credibility method. To carry out the method

1. You make assumptions for the mean and variance of claim size and claim frequency. Often claim frequency is assumed to be Poisson.
2. You establish credibility standards based on two parameters: the probability of being in a certain interval, which is something like a confidence level (which was 90% here), and the size of the interval you want to be in, which is expressed as a percentage of the mean (which was 5% here).
3. You determine how many exposures, or claims, or aggregate claim amounts, you would need to satisfy this standard and grant full credibility. We didn't do this directly here. Instead, we determined how large the interval would be if we insisted on a certain probability.
4. If full credibility cannot be granted, you determine what percentage of credibility can be granted.

Let's turn the above calculation into formulas. Let $e_{F}$ be the exposure needed for full credibility, $^{1}$ where an exposure is a unit insured for a time period, e.g., a person-year. 1000 was the exposure in the above example, but it was not enough for full credibility. Let $\mu$ be the expected aggregate claims per exposure (900 in the above example), and $\sigma$ be the standard deviation per exposure. Let $y$ be the coefficient from the standard normal distribution for the confidence interval which you desire, $^{2}$ which was 1.645 in the above example for 90%. In general, $y_{p} = \Phi^{-1}((1 + p) / 2)$, where $p$ is the level of confidence that the mean is in the interval. Let $r$ be the maximum fluctuation you will accept, the size of the confidence interval on each side as a percentage of the mean. In other words, you want confidence level $p$ that actual losses will be within $r$ of expected losses. The parameter $p$ is sometimes called the probability parameter, and $r$ is sometimes called the range parameter. Then the aggregate mean is $e_{F}\mu$ and the aggregate variance is $e_{F}\sigma^{2}$. We want

$$
y_{p} \frac{\sqrt{e_{F} \sigma^{2}}}{e_{F} \mu} = r
$$

$$
e_{F} = \lambda_{0} \left(\frac{\sigma}{\mu}\right)^{2} = \lambda_{0} \mathrm{CV}^{2} \tag{66.1}
$$

where $\lambda_0 = (y_p / r)^2$ and CV is the coefficient of variation for the aggregate distribution. This is the general formula for full credibility.

**EXAMPLE 66A** Aggregate claims for each insured follow a lognormal distribution with parameters $\mu = 7.5$, $\sigma = 2$. The full credibility standard is set according to the methods of limited fluctuation credibility so that actual aggregate claims for the company are within 10% of expected aggregate claims 95% of the time.

Determine the number of exposures needed for full credibility.

**SOLUTION**: Let $L$ be aggregate claims. For the lognormal distribution, the square of the coefficient of variation is

$$
\mathbf{E}[L] = e^{\mu + 0.5 \sigma^{2}}
$$

$$
\mathbf{E}[L^{2}] = e^{2 \mu + 2 \sigma^{2}}
$$

$$
\mathrm{CV}^{2} = \frac{\mathbf{E}[L^{2}] - \mathbf{E}[L]^{2}}{\mathbf{E}[L]^{2}} = \frac{e^{2 \mu + 2 \sigma^{2}} - e^{2 \mu + \sigma^{2}}}{e^{2 \mu + \sigma^{2}}} = e^{\sigma^{2}} - 1
$$

In our case, $e^{\sigma^2} - 1 = 53.59815$. Also, $\lambda_0 = (1.96 / 0.1)^2 = 384.16$. Therefore,

$$
e_{F} = (53.59815)(384.16) = \boxed{20,590.27}
$$

$^{1} e_{F}$ is my own notation and not used by the syllabus materials.

$^{2}$Usually we use $z_{P}$ for the $100^{p\text{th}}$ percentile of a standard normal distribution. Here we want a symmetric two-sided interval with probability $p$, so $y = z_{(1 + p) / 2}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1301 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY
1279

Our game plan is:

- This lesson will specialize to the case where claim frequency for each insured is Poisson (with the same parameter!).
- Lesson 67 will deal with the general case.
- Lesson 68 will deal with partial credibility.

So let's assume that claim frequency is Poisson with mean $\lambda$. Let's continue to determine the standard based on exposures. In other words, $e_{F}$ exposures will be needed for full credibility, and we want to calculate $e_{F}$. We will repeatedly use formula (66.1) to derive the special formulas for each case.

There are three things we can calculate credibility for:

1. Number of claims. This means we want the number of claims to be within $k$ of expected $P$ of the time.
2. Claim sizes. This means we want the size of each claim to be within $k$ of expected $P$ of the time.
3. Aggregate losses or pure premium. This means we want aggregate losses (or pure premium, which is aggregate losses per exposure, or loss ratio, which is aggregate losses divided by earned premium) to be within $k$ of expected $P$ of the time.

In the following discussion, let $N$ be claim count, $X$ claim size, and $S$ aggregate loss or pure premium.

Let's first work out a full credibility standard for number of claims. The unit of exposure for claim counts is number of risks times number of time periods. From formula (66.1), $e_{F} = \lambda_{0}\mathrm{CV}^{2}$. For Poisson with mean $\lambda$, the variance is $\lambda$ so $CV^2 = \frac{\lambda}{\lambda^2} = 1 / \lambda$. Then we need $e_{F} = \lambda_{0} / \lambda$ exposures for full credibility.

Let's now work out the full credibility standard for claim sizes. Let $\mu_{X}$ be the mean of claim severity and $\sigma_{X}^{2}$ the variance of claim severity. Let $\mathrm{CV}_X$ be the coefficient of variation of the claim severity distribution. The exposure unit for claim severity is number of claims, not number of risks times number of time periods. The number of claims needed for full credibility is $\lambda_0\mathrm{CV}_X^2$.

Finally let's work out the full credibility standard for aggregate losses. For aggregate losses $S$, the number of risks times number of time periods is the exposure unit. We assume frequency and severity are independent. By the Poisson compound variance formula (58.4),

$$
\operatorname {V a r} (S) = \lambda \mathbf {E} [ X ^ {2} ] = \lambda (\mathbf {E} [ X ] ^ {2} + \operatorname {V a r} (X)) = \lambda \left(\mu_ {X} ^ {2} + \sigma_ {X} ^ {2}\right)
$$

Then the coefficient of variation squared of the aggregate loss distribution is

$$
\mathrm {C V} _ {S} ^ {2} = \frac {\operatorname {V a r} (S)}{\mathbf {E} [ S ] ^ {2}} = \frac {\lambda \left(\mu_ {X} ^ {2} + \sigma_ {X} ^ {2}\right)}{\lambda^ {2} \mu_ {X} ^ {2}} = \frac {1 + \mathrm {C V} _ {X} ^ {2}}{\lambda}
$$

so exposures needed for full credibility is

$$
e _ {F} = \lambda_ {0} \left(\frac {1 + \mathrm {C V} _ {X} ^ {2}}{\lambda}\right)
$$

In summary:

- Full credibility of claim counts requires $\lambda_0 / \lambda$ exposures.
- Full credibility of claim sizes requires $\lambda_0\mathrm{CV}_X^2$ exposures.
- Full credibility of aggregate claims requires $\lambda_0(1 + \mathrm{CV}_X^2) / \lambda$ exposures.

The formulas for claim counts and aggregate losses use as the measurement unit the number of exposures, where an exposure unit is number of risks times number of time periods. But these formulas are inconvenient, since they require $\lambda$, a parameter we don't know. So instead of these formulas, we develop formulas for $n_{F}$, the number of expected claims needed for full credibility. Now, $n_{F} = \lambda e_{F}$; the expected number of claims is the number of risks times the mean number of claims per risk. The resulting formulas are:

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1302 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

Table 66.1: Credibility formulas for Poisson frequency

|   | Credibility for  |   |   |
| --- | --- | --- | --- |
|  Experience expressed in | Number of claims | Claim size (severity) | Aggregate losses/ Pure premium  |
|  Policyholder years | $\frac{\lambda_0}{\lambda}$ | $\lambda_0\left(\frac{\mathrm{CV}_X^2}{\lambda}\right)$ | $\lambda_0\left(\frac{1+\mathrm{CV}_X^2}{\lambda}\right)$  |
|  Number of claims | $\lambda_0$ | $\lambda_0\mathrm{CV}_X^2$ | $\lambda_0\left(1+\mathrm{CV}_X^2\right)$  |

Number of expected claims for full credibility of claim counts $\lambda_0$

Number of expected claims for full credibility of aggregate losses $\lambda_0(1 + CV_X^2)$

Although these formulas are expressed in terms of expected number of claims, we use actual number of claims experienced as a proxy. The formulas in terms of expected number of claims are the most important ones for you to know. We will use $n_F$ to denote the full credibility standard in terms of expected number of claims.

A summary of the formulas for all possible combinations of experience units used and what the credibility is for is shown in Table 66.1. In this table, $\lambda$ is the Poisson (frequency) parameter. Don't memorize this table, but understand how the formulas are derived. The two most common formulas are shaded.

The horizontal axis of the table fills in the blank in the statement "You want ______ to be within $k$ of expected $P$ of the time." The vertical axis of the table fills in the blank in the statement "How many ______ are needed for full credibility?"

![img-0.jpeg](_assets/Lesson 66 - Limited Fluctuation Credibility - Poisson Frequency/p1302-i0-img-0.jpeg)

Quiz 66-1 Limited fluctuation credibility methods are used. Claim counts are Poisson with mean 0.1. Claim sizes have mean 1000 and coefficient of variation 2.

1. You want number of claims for a group to be within $5\%$ of expected $90\%$ of the time. How many members must the group have for full credibility?
2. You want aggregate losses for a group to be within $5\%$ of expected $90\%$ of the time. How many expected claims must you observe to give full credibility to the experience?

When calculating the full credibility standard of aggregate losses, you must calculate the moments of the loss distribution. $1 + \mathrm{CV}_X^2$ is equal to the second moment divided by the first moment squared. For distributions like the Pareto, it is easier to calculate the second moment than the variance.

While I do not recommend memorizing Table 66.2, it is worthwhile understanding and deriving its formulas.

Table 66.2: Multipliers for full credibility

|  Distribution | $1 + \mathrm{CV}_X^2$  |
| --- | --- |
|  Gamma | $1 + \frac{1}{\alpha}$  |
|  Lognormal | $e^{\sigma^2}$  |
|  Two-parameter Pareto | $\frac{2(\alpha - 1)}{\alpha - 2}$  |

It is common to set the standard of credibility as in the Ventnor example, so that there is a $90\%$ probability of actual claims being within $5\%$ of expected claims. In this case, $\lambda_0 = 1082$. Perhaps you'll memorize this constant

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1303 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

after a while so you don't have to calculate it.

Let's compute the standard for full credibility of aggregate losses in the Ventnor example. In terms of expected claims:

$$
\mathrm{CV}_X^2 = \frac{1,000,000}{5000^2} = 0.04
$$

$$
n_F = 1082(1 + 0.04) = 1125
$$

and the 160 claims submitted falls short of this standard.

**EXAMPLE 66B [4B-S91:39]** (3 points) The full credibility standard for a company is set according to the methods of limited fluctuation credibility so that the total number of claims is to be within 5% of the true value with probability p. This full credibility standard is calculated to be 800 claims. The standard is altered so that the total cost of claims is to be within 10% of the true value with probability p. The claim frequency has a Poisson distribution and the claim severity has the distribution

$$
f(x) = 0.0002(100 - x), \text{ for } 0 \leq x \leq 100.
$$

What is the expected number of claims necessary to obtain full credibility under the new standard?

(A) Less than 250
(B) At least 250, but less than 500
(C) At least 500, but less than 750
(D) At least 750, but less than 1000
(E) At least 1000

**SOLUTION:** It is not necessary to calculate p to solve this problem. We start with $n_F = 800$, where $n_F$ is the standard for number of claims, or $\lambda_0 = (Y / 0.05)^2$. We want to calculate the new standard, $n_F' = (Y / 0.1)^2(1 + \mathrm{CV}_X^2)$. First of all, since we're dividing by $0.1^2$ instead of $0.05^2$, we have $\left(\frac{Y}{0.1}\right)^2 = \frac{1}{4}(800) = 200$. Now we have to calculate the coefficient of variation for the severity distribution. Let $X$ be the severity random variable. If you recognize that $X$ follows a beta distribution with $a = 1$, $b = 2$, and $\theta = 100$, then you can immediately use the formulas in the appendix to calculate $1 + \mathrm{CV}_X^2 = \mathbf{E}[X^2] / \mathbf{E}[X]^2$. Namely,

$$
\mathbf{E}[X] = \frac{\theta a}{a + b} = \frac{(100)(1)}{3} = \frac{100}{3}
$$

$$
\mathbf{E}[X^2] = \frac{\theta^2(a)(a + 1)}{(a + b)(a + b + 1)} = \frac{100^2(1)(2)}{(3)(4)} = \frac{10000}{6}
$$

Even if you don't recognize the severity distribution, it's not hard to calculate:

$$
\begin{aligned}
\mathbf{E}[X] &amp;= 0.0002 \int_0^{100}(100x - x^2)\mathrm{d}x \\
&amp;= 0.0002 \left(\frac{100x^2}{2} - \frac{x^3}{3}\right)\bigg|_0^{100} \\
&amp;= 0.0002\left(\frac{10^8}{6}\right) = \frac{100}{3}
\end{aligned}
$$

$$
\begin{aligned}
\mathbf{E}[X^2] &amp;= 0.0002 \int_0^{100}(100x^2 - x^3)\mathrm{d}x \\
&amp;= 0.0002 \left(\frac{100x^3}{3} - \frac{x^4}{4}\right)\bigg|_0^{100} \\
&amp;= 0.0002\left(\frac{10^8}{3} - \frac{10^8}{4}\right) = \frac{10000}{6}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1304 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

So the new standard is

$$
n _ {F} ^ {\prime} = 200(1 + \mathrm{CV} _ {X} ^ {2}) = 200 \left(\frac {\mathrm{E} [ X ^ {2} ]}{\mathrm{E} [ X ] ^ {2}}\right) = 200 \left(\frac {10000/6}{(100/3) ^ {2}}\right) = 200 \binom {9} {6} = \boxed {300} \quad (\mathrm{B})
$$

![img-1.jpeg](_assets/Lesson 66 - Limited Fluctuation Credibility - Poisson Frequency/p1304-i0-img-1.jpeg)

Quiz 66-2 You are given:

i) Claim counts follow a Poisson distribution.
ii) Claim sizes follow a Weibull distribution with $\tau = 0.2$.
iii) Claim counts and claim sizes are independent.

The standard of full credibility is set so that the probability that aggregate losses are within $10\%$ of expected is $99\%$.

Determine the number of expected claims needed for full credibility.

# Exercises

66.1. You are given that aggregate losses have a mean of 2,000 and a variance of 3,000,000.

Determine the number of exposures needed so that the probability that aggregate losses is within $10\%$ of its mean is $98\%$.

66.2. You are given that aggregate losses follow a two-parameter Pareto distribution with $\alpha = 3$.

Determine the number of exposures needed so that the probability that aggregate losses is within $5\%$ of its mean is $95\%$.

66.3. Aggregate losses follow a normal distribution with parameters $\mu = 12,000$ and $\sigma = 15,000$. The full credibility standard for aggregate losses is set so that average aggregate losses are within $5\%$ of expected aggregate losses $95\%$ of the time.

Determine the number of exposures needed for full credibility.

66.4. [4B-S90:29] (2 points) The ABC Insurance Company has decided to establish its full credibility requirements for an individual state rate filing using the methods of limited fluctuation credibility. The full credibility standard is to be set so that the observed total cost of claims underlying the rate filing should be within $5\%$ of the true value with probability 0.95. The claim frequency follows a Poisson distribution and the claim severity is distributed according to the distribution $f(x) = 1/100,000$ for $0 \leq x \leq 100,000$.

Determine the expected number of claims, $n_F$, necessary to obtain full credibility.

(A) $N_{F} < 1500$
(B) $1500 \leq N_{F} < 1800$
(C) $1800 \leq N_{F} < 2100$
(D) $2100 \leq N_{F} < 2400$
(E) $2400 \leq N_{F}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1305 -->

EXERCISES FOR LESSON 66
1283

66.5. [4B-S92:1] (2 points) You are given the following information:

- A standard for full credibility of 1000 claims has been selected so that the actual pure premium would be within 10% of the expected pure premium 95% of the time.
- The number of claims follows a Poisson distribution, and is independent of the severity distribution.

Using the methods of limited fluctuation credibility, determine the coefficient of variation of the severity distribution underlying the full credibility standard.

(A) Less than 1.20
(B) At least 1.20, but less than 1.35
(C) At least 1.35, but less than 1.50
(D) At least 1.50, but less than 1.65
(E) At least 1.65

66.6. [4B-F92:10] (2 points) You are given the following:

- A full credibility standard of 3025 claims has been determined using the methods of limited fluctuation credibility.
- The full credibility standard was determined so that the actual pure premium is within 10% of the expected pure premium 95% of the time.
- Number of claims is Poisson distributed.

Determine the coefficient of variation for the severity distribution.

(A) Less than 2.25
(B) At least 2.25, but less than 2.75
(C) At least 2.75, but less than 3.25
(D) At least 3.25, but less than 3.75
(E) At least 3.75

Use the following information for questions 66.7 and 66.8:

You are given the following information:

- The number of claims follows a Poisson distribution.
- Claim severity is independent of the number of claims and has the following distribution:

$$
f(x) = \frac{5}{2} x^{-7/2}, \quad x > 1.
$$

66.7. [4B-S92:15] (2 points) Determine the coefficient of variation of the claim severity distribution.

(A) Less than 0.70
(B) At least 0.70, but less than 0.85
(C) At least 0.85, but less than 1.00
(D) At least 1.00, but less than 1.15
(E) At least 1.15

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1306 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.7-8. (Repeated for convenience) Use the following information for questions 66.7 and 66.8:

You are given the following information:

- The number of claims follows a Poisson distribution.
- Claim severity is independent of the number of claims and has the following distribution:

$$
f(x) = \frac{8}{2}x^{-7/2}, \quad x > 1.
$$

66.8. [4B-S92:16] (2 points) A full credibility standard is determined so that the total number of claims is within 5% of the expected number with probability 98%.

If the same expected number of claims for full credibility is applied to the total cost of claims, the actual total cost would be within 100K% of the expected cost with 95% probability.

Using the normal approximation of the aggregate loss distribution, determine $K$.

(A) Less than 0.04
(B) At least 0.04, but less than 0.05
(C) At least 0.05, but less than 0.06
(D) At least 0.06, but less than 0.07
(E) At least 0.07

66.9. [4B-S91:22] (1 point) The average claim size for a group of insureds is 1500 with standard deviation 7500. Assuming a Poisson claim count distribution, calculate the expected number of claims so that the total loss will be within 6% of the expected total loss with probability $P = 0.90$.

(A) Less than 10,000
(B) At least 10,000, but less than 15,000
(C) At least 15,000, but less than 20,000
(D) At least 20,000, but less than 25,000
(E) At least 25,000

66.10. Claim counts follow a Poisson distribution. The methods of limited fluctuation credibility are used to determine a full credibility standard for aggregate losses, based on the expected number of claims in the population.

You are given the following three possible claim size distributions:

I. Exponential
II. Gamma with $\alpha > 1$
III. Two-parameter Pareto with $\alpha > 2$

For fixed probability and range parameters, rank the full credibility standards for these distributions from lowest to highest.

(A) $\mathrm{I} < \mathrm{II} < \mathrm{III}$

(B) $\mathrm{I} < \mathrm{III} < \mathrm{II}$

(C) $\mathrm{II} < \mathrm{I} < \mathrm{III}$

(D) $\mathrm{II} < \mathrm{III} < \mathrm{I}$

(E) $\mathrm{III} < \mathrm{II} < \mathrm{I}$

66.11. Claim counts follow a Poisson distribution. Claims size follows a Weibull distribution with $\tau = 0.5$. Using the methods of limited fluctuation credibility, a full credibility standard for aggregate losses of 2,500 expected claims has been established.

Determine the full credibility standard for aggregate losses if the claim size distribution assumption is changed to an inverse gamma distribution with $\alpha = 6$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1307 -->

EXERCISES FOR LESSON 66
1285

66.12. [4B-F92:1] (2 points) You are given the following:
- The number of claims is Poisson distributed.
- Number of claims and claim severity are independent.
- Claim severity has the following distribution:

|  Claim Size | Probability  |
| --- | --- |
|  1 | 0.50  |
|  2 | 0.30  |
|  10 | 0.20  |

Determine the number of claims needed so that the total cost of claims is within 10% of the expected cost with 90% probability.

(A) Less than 625
(B) At least 625, but less than 825
(C) At least 825, but less than 1025
(D) At least 1025, but less than 1225
(E) At least 1225

66.13. [4B-S96:13] (1 point) Using the methods of limited fluctuation credibility, a full credibility standard of 1,000 expected claims has been established using a range parameter of 0.05.

Determine the number of expected claims that would be required for full credibility if the range parameter were changed to 0.01.

(A) 40
(B) 200
(C) 1,000
(D) 5,000
(E) 25,000

66.14. [4B-S93:10] (2 points) You are given the following:
- The number of claims for a single insured follows a Poisson distribution.
- The coefficient of variation of the severity distribution is 2.
- The number of claims and claim severity distributions are independent.
- Claim size amounts are independent and identically distributed.
- Based on the methods of limited fluctuation credibility, the standard for full credibility is 3415 claims. With this standard, the observed pure premium will be within k% of the expected pure premium 95% of the time.

Determine k.

(A) Less than 5.75%
(B) At least 5.75%, but less than 6.25%
(C) At least 6.25%, but less than 6.75%
(D) At least 6.75%, but less than 7.25%
(E) At least 7.25%

66.15. [4B-S97:2] (2 points) Claim counts follow a Poisson distribution. Using the methods of limited fluctuation credibility, a full credibility standard of 1,200 expected claims has been established for aggregate claim costs.

Determine the number of expected claims that would be required for full credibility if the coefficient of variation of the claim size distribution were changed from 2 to 4 and the range parameter were doubled.

(A) 500
(B) 1000
(C) 1020
(D) 1200
(E) 2040

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1308 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.16. [4B-F93:11] (3 points) You are given the following:

- Number of claims follows a Poisson distribution.
- Claim severity is independent of the number of claims and has the following probability density distribution

$$
f(x) = 5x^{-6}, \quad x > 1.
$$

A full credibility standard has been determined so that the total cost of claims is within 5% of the expected cost with a probability of 90%.

If the same number of claims for full credibility of total cost is applied to frequency only, the actual number of claims would be within 100% of the expected number of claims with a probability of 95%.

Using the normal approximation of the aggregate loss distribution, determine $k$.

(A) Less than 0.0545
(B) At least 0.0545, but less than 0.0565
(C) At least 0.0565, but less than 0.0585
(D) At least 0.0585, but less than 0.0605
(E) At least 0.0605

66.17. [4B-S94:13] (2 points) You are given the following:

- 120,000 exposures are needed for full credibility.
- The 120,000 exposures standard was selected so that the actual total cost of claims is within 5% of the expected total 95% of the time.
- The number of claims per exposure follows a Poisson distribution with mean $m$.
- $m$ was estimated from the following observed data using the method of moments:

|  Year | Exposures | Claims  |
| --- | --- | --- |
|  1 | 18,467 | 1293  |
|  2 | 26,531 | 1592  |
|  3 | 20,002 | 1418  |

If mean claim severity is 5000, determine the standard deviation of the claim severity distribution.

(A) Less than 9000
(B) At least 9000, but less than 12,000
(C) At least 12,000, but less than 15,000
(D) At least 15,000, but less than 18,000
(E) At least 18,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1309 -->

EXERCISES FOR LESSON 66
1287

66.18. [4B-F94:11] (3 points) You are given the following:

- Number of claims follows a Poisson distribution with mean $\mu$.
- $X$ is the random variable for claim severity, and has a Pareto distribution with parameters $\alpha = 3.0$ and $\theta = 6000$.
- A standard of full credibility was developed so that the observed pure premium is within $10\%$ of the expected pure premium $98\%$ of the time.
- Number of claims and claim severity are independent.

Using the methods of limited fluctuation credibility, determine the number of claims needed for full credibility for estimates of the pure premiums.

(A) Less than 600
(B) At least 600, but less than 1200
(C) At least 1200, but less than 1800
(D) At least 1800, but less than 2400
(E) At least 2400

66.19. Claim counts follow a Poisson distribution. Claim size follows a two-parameter Pareto distribution with $\alpha = 5$, $\theta$ unknown. Using the methods of limited fluctuation credibility, a full credibility standard of 2,000 expected claims has been established so that actual aggregate claim costs will be within $5\%$ of expected aggregate claim costs $p\%$ of the time.

Determine $p$.

66.20. Claim counts follow a Poisson distribution. Claim size follows an inverse Gaussian distribution with parameters $\mu = 1000$, $\theta = 4000$. Using the methods of limited fluctuation credibility, a full credibility standard of 1500 expected claims has been established so that actual aggregate claim costs are within $5\%$ of expected aggregate claim costs $p\%$ of the time.

Determine $p$.

66.21. [4B-S95:10] (1 point) You are given the following:

- The number of claims follows a Poisson distribution.
- The distribution of claim sizes has a mean of 5 and variance of 10.
- The number of claims and claim sizes are independent.

According to the methods of limited fluctuation credibility, how many expected claims are needed to be $90\%$ certain that actual claim costs will be within $10\%$ of the expected claim costs?

(A) Less than 100
(B) At least 100, but less than 300
(C) At least 300, but less than 500
(D) At least 500, but less than 700
(E) At least 700

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1310 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.22. [4B-F96:2] (1 point) Using the methods of limited fluctuation credibility, a full credibility standard of 1,000 expected claims has been established so that actual claim costs will be within 100c% of expected claim costs 90% of the time.

Determine the number of expected claims that would be required for full credibility if actual claim costs were to be within 100c% of expected claim costs 95% of the time.

(A) Less than 1,100
(B) At least 1,100, but less than 1,300
(C) At least 1,300, but less than 1,500
(D) At least 1,500, but less than 1,700
(E) At least 1,700

66.23. [4B-S95:26] (3 points) You are given the following:

- 40,000 exposures are needed for full credibility
- The 40,000 exposures standard was selected so that the actual total cost of claims is within 7.5% of the expected total 95% of the time.
- The number of claims per exposure follows a Poisson distribution with mean m.
- The claim size distribution is lognormal with parameters μ (unknown) and σ = 1.5.
- The lognormal distribution has the following moments:

mean: e^μ + (σ^2/2)
variance: e^2μ + σ^2(e^{σ^2} - 1)

- The number of claims per exposure and claim sizes are independent.

Using the methods of limited fluctuation credibility, determine the value of m.

(A) Less than 0.05
(B) At least 0.05, but less than 0.10
(C) At least 0.10, but less than 0.15
(D) At least 0.15, but less than 0.20
(E) At least 0.20

66.24. [4B-F97:24 and 1999 C4 Sample:15] (3 points) You are given the following:

- The number of claims per exposure follows a Poisson distribution with mean 0.01.
- Claim sizes follow a lognormal distribution with parameters μ (unknown) and σ = 1.
- The number of claims per exposure and claim sizes are independent.
- The full credibility standard has been selected so that actual aggregate claim costs will be within 10% of expected aggregate claim costs 95% of the time.

Using the methods of limited fluctuation credibility, determine the number of exposures required for full credibility.

(A) Less than 25,000
(B) At least 25,000, but less than 50,000
(C) At least 50,000, but less than 75,000
(D) At least 75,000, but less than 100,000
(E) At least 100,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1311 -->

EXERCISES FOR LESSON 66
1289

66.25. [4B-F98:5] (2 points) You are given the following:

- The number of claims follows a Poisson distribution.
- The variance of the number of claims is 10.
- The variance of the claim size distribution is 10.
- The variance of aggregate claim costs is 500.
- The number of claims and claim sizes are independent.
- The full credibility standard has been selected so that actual aggregate claim costs will be within 5% of expected aggregate claim costs 95% of the time.

Using the methods of limited fluctuation credibility, determine the expected number of claims required for full credibility.

(A) Less than 2,000
(B) At least 2,000, but less than 4,000
(C) At least 4,000, but less than 6,000
(D) At least 6,000, but less than 8,000
(E) At least 8,000

66.26. Claim frequency has a Poisson distribution. Claim size has a lognormal distribution with $\mu = 8$, $\sigma = 1$. A full credibility standard is established so that aggregate claim costs should be within 5% of expected aggregate claim costs 90% of the time.

Determine the expected aggregate claim cost necessary to qualify for full credibility under this standard.

66.27. The claim size distribution has a mean of 2,500 and a variance of 8,000,000. Claim frequency has a Poisson distribution with a mean of 0.2. Using the methods of limited fluctuation credibility, the standard for full credibility of aggregate claim costs is expected aggregate claim costs of 6,200,000.

Using the same standard, $n$ exposures would be required for full credibility for the number of claims.

Determine $n$.

66.28. [4B-F98:29] (3 points) You are given the following:

i) The number of claims follows a Poisson distribution.
ii) Claim sizes follow a Burr distribution with parameters $\theta$ (unkown), $\alpha = 6$, and $\gamma = 0.5$.
iii) The number of claims and claim sizes are independent.
iv) 6,000 expected claims are needed for full credibility.
v) The full credibility standard has been selected so that actual aggregate claim costs will be within 10% of expected aggregate claim costs $P\%$ of the time.

Using the methods of limited fluctuation credibility, determine the value of $P$.

(A) Less than 80
(B) At least 80, but less than 85
(C) At least 85, but less than 90
(D) At least 90, but less than 95
(E) At least 95

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1312 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.29. [4B-F99:2] (2 points) You are given the following:

- The number of claims follows a Poisson distribution.
- Claim sizes follow a lognormal distribution with parameters $\mu$ and $\sigma$.
- The number of claims and claim sizes are independent.
- 13,000 expected claims are needed for full credibility.
- The full credibility standard has been selected so that actual aggregate claim costs will be within $5\%$ of expected aggregate claim costs $90\%$ of the time.

Determine $\sigma$.

(A) Less than 1.2
(B) At least 1.2, but less than 1.4
(C) At least 1.4, but less than 1.6
(D) At least 1.6, but less than 1.8
(E) At least 1.8

66.30. [4-F03:3, FAM-S Sample Question #1] You are given:

i) The number of claims has a Poisson distribution.
ii) Claim sizes have a Pareto distribution with parameters $\theta = 0.5$ and $\alpha = 6$.
iii) The number of claims and claim sizes are independent.
iv) The observed pure premium should be within $2\%$ of the expected pure premium $90\%$ of the time.

Determine the expected number of claims needed for full credibility.

(A) Less than 7,000
(B) At least 7,000, but less than 10,000
(C) At least 10,000, but less than 13,000
(D) At least 13,000, but less than 16,000
(E) At least 16,000

66.31. [SOA3-F03:4] The following question is a repeat of exercise 59.19. But this time, work it out using limited fluctuation credibility concepts.

Computer maintenance costs for a department are modeled as follows:

i) The distribution of the number of maintenance calls each machine will need in a year is Poisson with mean 3.
ii) The cost for a maintenance call has mean 80 and standard deviation 200.
iii) The number of maintenance calls and the costs of the maintenance calls are all mutually independent.

The department must buy a maintenance contract to cover repairs if there is at least a $10\%$ probability that aggregate maintenance costs in a given year will exceed $120\%$ of the expected costs.

Using the normal approximation for the distribution of the aggregate maintenance costs, calculate the minimum number of computers needed to avoid purchasing a maintenance contract.

(A) 80
(B) 90
(C) 100
(D) 110
(E) 120

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1313 -->

EXERCISES FOR LESSON 66
1291

66.32. [C-F06:30, FAM-S Sample Question #55] A company has determined that the limited fluctuation full credibility standard is 2000 claims if:

i) The total number of claims is to be within 3% of the true value with probability p.
ii) The number of claims follows a Poisson distribution.

The standard is changed so that the total cost of claims is to be within 5% of the true value with probability p, where claim severity has probability density function:

$$
f(x) = \frac{1}{10,000}, \quad 0 \leq x \leq 10,000
$$

Using limited fluctuation credibility, determine the expected number of claims necessary to obtain full credibility under the new standard.

(A) 720
(B) 960
(C) 2160
(D) 2667
(E) 2880

66.33. [C-F05:35] You are given:

i) The number of claims follows a Poisson distribution.
ii) Claim sizes follow a gamma distribution with parameters α (unknown) and θ = 10,000.
iii) The number of claims and claim sizes are independent.
iv) The full credibility standard has been selected so that actual aggregate losses will be within 10% of expected aggregate losses 95% of the time.

Using limited fluctuation credibility, determine the expected number of claims required for full credibility.

(A) Less than 400
(B) At least 400, but less than 450
(C) At least 450, but less than 500
(D) At least 500
(E) The expected number of claims required for full credibility cannot be determined from the information given.

66.34. [FAM-S Sample Question #91] You are given:

i) The number of claims follows a Poisson distribution.
ii) The number of claims and claim severity are independent.
iii) The severity distribution is:

|  Claim Size | Probability  |
| --- | --- |
|  5 | 0.60  |
|  40 | 0.35  |
|  60 | 0.05  |

Calculate the expected number of claims needed so the total cost of claims is within 5% of the expected with probability 0.90.

(A) 511
(B) 726
(C) 1083
(D) 2044
(E) 3126

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1314 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.35. [FAM-S Sample Question #92] You are given:

i) Claim frequency follows a Poisson distribution.
ii) Claim frequency and claim severity are independent.
iii) The probability density function of claim severity is

$$
f(x) = \frac{3(100^3)}{x^4}, \quad x > 100
$$

Calculate the expected number of claims needed so the observed total cost of claims is within 5% of the true value with probability 0.95.

(A) 1444
(B) 1537
(C) 2049
(D) 3586
(E) 8196

66.36. [MAS-II-S19:3] An insurance company is determining limited-fluctuation credibility standards for its automobile losses. You are given the following information:

i) The company selects all of its credibility standards to be the number of claims at which there is a 99% probability that the observed amount is within 10% of the mean.
ii) The standard for full credibility for aggregate loss is 4,800 claims.
iii) Claim frequency follows a Poisson distribution.
iv) Claim frequency and claim severity are independent.

Calculate the limited-fluctuation credibility standard for claim severity.

(A) Less than 4,100
(B) At least 4,100, but less than 4,300
(C) At least 4,300, but less than 4,500
(D) At least 4,500, but less than 4,700
(E) At least 4,700

66.37. For a line of business:

i) Average annual claims per insured life are 2200.
ii) The variance of annual claims per insured is 1,200,000.

You are reviewing the premium for a specific group policy, for whom average annual claims per insured is $C$. The annual premium per insured for this policy should be between 90% and 110% of annual claims with probability 95%.

How many insured lives must the group have so that $C$ would be the appropriate annual premium?

(A) 95
(B) 268
(C) 338
(D) 479
(E) 1351

# Solutions

66.1. Use formula (66.1). The coefficient of variation of aggregate claims is $\sqrt{3,000,000}/2000$, so

$$
c_F = \left(\frac{2.326}{0.1}\right)^2 \left(\frac{3,000,000}{2000^2}\right) = \boxed{405.8}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1315 -->

EXERCISE SOLUTIONS FOR LESSON 66
1293

66.2. Use formula (66.1).

$$
\operatorname {V a r} (S) = \frac {2 \theta^ {2}}{(2) (1)} - \mathbf {E} [ S ] ^ {2} = \theta^ {2} - \mathbf {E} [ S ] ^ {2}
$$

$$
\mathrm {C V} ^ {2} = \frac {\theta^ {2} - (\theta / 2) ^ {2}}{(\theta / 2) ^ {2}} = 3
$$

$$
c _ {F} = \left(\frac {1 . 9 6}{0 . 0 5}\right) ^ {2} (3) = \boxed {4 6 1 0}
$$

66.3. We want credibility for aggregate losses using exposure as the basis, but have no separate information on frequency and severity experience. We must use the general formula (66.1).

$$
c _ {F} = \left(\frac {1 . 9 6}{0 . 0 5}\right) ^ {2} \left(\frac {1 5 , 0 0 0}{1 2 , 0 0 0}\right) ^ {2} = \boxed {2 4 0 1}
$$

66.4. The appropriate formula is the one in Table 66.1 for expected number of claims needed for credibility of pure premium,  $n_{F} = \lambda_{0}(1 + \mathrm{CV}_{X}^{2})$ .  $\mu_{X} = 50,000$ ,  $\sigma_{X}^{2} = \frac{100,000^{2}}{12}$ ,  $\mathrm{CV}_X = \frac{100,000 / \sqrt{12}}{50,000} = \frac{2}{\sqrt{12}}$ .  $n_{F} = \left(\frac{1.96}{0.05}\right)^{2}\left(1 + \frac{4}{12}\right) = \boxed{2048.85}$  (C)

66.5. The appropriate formula is the one in Table 66.1 for expected number of claims needed for credibility of pure premium,  $n_{F} = \lambda_{0}(1 + \mathrm{CV}_{X}^{2})$ .

$$
1 0 0 0 = \left(\frac {1 . 9 6}{0 . 1}\right) ^ {2} \left(1 + \mathrm {C V} _ {X} ^ {2}\right) \Rightarrow \mathrm {C V} _ {X} ^ {2} = 1. 6 0 3 0 8 \Rightarrow \mathrm {C V} _ {X} = \boxed {1. 2 6 6 1} \quad (\mathbf {B})
$$

66.6. The appropriate formula is the one in Table 66.1 for expected number of claims needed for credibility of pure premium,  $n_{F} = \lambda_{0}(1 + \mathrm{CV}_{X}^{2})$ .

$$
3 0 2 5 = \left(\frac {1 . 9 6}{0 . 1}\right) ^ {2} \left(1 + \mathrm {C V} _ {X} ^ {2}\right) \Rightarrow \mathrm {C V} _ {X} ^ {2} = 6. 8 7 4 3 \Rightarrow \mathrm {C V} _ {X} = \boxed {2. 6 2 1 9} \quad (\mathbf {B})
$$

66.7. The severity distribution is a single-parameter Pareto with  $\alpha = \frac{5}{2}$  and  $\theta = 1$ .

$$
\mathbf {E} [ X ] = \frac {\alpha \theta}{\alpha - 1} = \frac {5 / 2}{3 / 2} = \frac {5}{3}
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = \frac {\alpha \theta^ {2}}{\alpha - 2} = \frac {5 / 2}{1 / 2} = 5
$$

$$
\sigma_ {X} ^ {2} = 5 - \frac {2 5}{9} = \frac {2 0}{9}
$$

$$
\mathrm {C V} _ {X} = \frac {\sqrt {2 0 / 9}}{5 / 3} = \frac {\sqrt {2 0}}{5} = \boxed {0. 8 9 4 4} \quad (\mathbf {C})
$$

66.8. The formula for number of claims/number of claims in Table 66.1 is  $\lambda_0 = (2.326 / 0.05)^2$  whereas the formula for number of claims/pure premium is  $\left(\frac{1.96}{k}\right)^2\left(1 + \mathrm{CV}_X^2\right)$ . In the previous exercise we got  $\mathrm{CV}_X = \frac{\sqrt{20}}{5}$ , so  $\mathrm{CV}_X^2 = \frac{20}{5^2} = \frac{4}{5}$ ,

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1316 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

and we have

$$
\begin{array}{l}
\left(\frac{2.326}{0.05}\right)^2 = n_F = \left(\frac{1.96}{k}\right)^2 \left(1 + \frac{4}{5}\right) \\
\left(\frac{2.326}{0.05}\right)^2 \left(\frac{5}{9}\right) = \frac{1.96^2}{k^2} \\
k^2 = \frac{(0.05^2)(9)(1.96^2)}{(2.326^2)(5)} \\
k = \frac{0.05(3)(1.96)}{2.326\sqrt{5}} = \boxed{0.05653} \quad \text{(C)}
\end{array}
$$

66.9. The appropriate formula is the one for number of claims/pure premium in Table 66.1, $n_F = \lambda_0(1 + \mathrm{CV}_X^2)$.

$$
n_F = \left(\frac{1.645}{0.06}\right)^2 \left(1 + \left(\frac{7500}{1500}\right)^2\right) = \boxed{19,544} \quad \text{(C)}
$$

66.10. Using Table 66.2, $1 + \mathrm{CV}_X^2$ is 2 for an exponential, which is a gamma with $\alpha = 1$, and less than 2 for a gamma with $\alpha > 1$, while it is more than 2 for a two-parameter Pareto. So the answer is $\boxed{\mathbf{II} < \mathbf{I} < \mathbf{III}}$. (C)

66.11. For Weibull, $\mu_X = \theta \Gamma(3) = 2\theta$ and $\mathbf{E}[X^2] = \theta^2 \Gamma(5) = 24\theta^2$, so $1 + \mathrm{CV}_X^2 = 6$. For inverse gamma (we'll use the letter $Z$ for this) $\mu_Z = \frac{\theta}{5}$ and $\mathbf{E}[Z^2] = \frac{\theta^2}{20}$, so $1 + \mathrm{CV}_Z^2 = 1.25$. We therefore have:

$$
\begin{array}{l}
2500 = \lambda_0(6) \\
\lambda_0 = \frac{2500}{6} \\
\frac{2500}{6} (1.25) = \boxed{520.8}
\end{array}
$$

66.12. $\mu_X = 3.1$

$$
\sigma_X^2 = 0.5(2.1^2) + 0.3(1.1^2) + 0.2(6.9^2) = 12.09
$$

$$
n_F = \left(\frac{1.645}{0.1}\right)^2 \left(1 + \frac{12.09}{9.61}\right) = \boxed{611} \quad \text{(A)}
$$

66.13. Let $p$ be the probability parameter and $k$ the range parameter. Then $\lambda_0 = (Y/k)^2$. If $k$ is divided by 5 (changed from 0.05 to 0.01), $\lambda_0$ is multiplied by 25. The answer is $25(1000) = \boxed{25,000}$. (E)

66.14. $n_F = 3415 = \left(\frac{1.96}{k}\right)^2 (1 + 2^2)$

$$
\begin{array}{l}
683 = \left(\frac{1.96}{k}\right)^2 \\
k = \frac{1.96}{\sqrt{683}} = \boxed{0.0750} \quad \text{(E)}
\end{array}
$$

66.15. $1 + 2^2 = 5$ becomes $1 + 4^2 = 17$, so the result is multiplied by $\frac{17}{5} = 3.4$. The range parameter is multiplied by 2, so the result is divided by $2^2 = 4$. The answer is $(1200)(3.4)(0.25) = \boxed{1020}$. (C)

66.16. The severity distribution is single-parameter Pareto with $\alpha = 5, \theta = 1$. $\mu_X = \frac{5}{4}$ and $\mathbf{E}[S^2] = \frac{5}{3}$, so $1 + \mathrm{CV}_X^2 = \frac{5/3}{(5/4)^2} = \frac{16}{15}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1317 -->

EXERCISE SOLUTIONS FOR LESSON 66
1295

Setting the two standards equal:

$$
\left(\frac{1.645}{0.05}\right)^2 \left(\frac{16}{15}\right) = 1154.57 = \left(\frac{1.96}{k}\right)^2
$$

$$
k = \sqrt{\frac{1.96^2}{1154.57}} = \boxed{0.05768} \quad \text{(C)}
$$

66.17. If $e_F = 120,000$, then $n_F = e_F m = 120,000m$.

$$
n_F = 120,000m = \left(\frac{1.96}{0.05}\right)^2 \left(1 + \left(\frac{\sigma_X}{5000}\right)^2\right)
$$

$$
m = \frac{1293 + 1592 + 1418}{18467 + 26531 + 20002} = 0.0662
$$

$$
1 + \left(\frac{\sigma_X}{5000}\right)^2 = 5.16972
$$

$$
\sigma_X = \boxed{10,210} \quad \text{(B)}
$$

66.18. Calculate the mean and second moment of the Pareto.

$$
\mathbf{E}[X] = \frac{\theta}{\alpha - 1} = \frac{6000}{2} = 3000
$$

$$
\mathbf{E}[X^2] = \frac{2\theta^2}{(\alpha - 1)(\alpha - 2)} = \frac{2(6000^2)}{(2)(1)} = 36,000,000
$$

Then the full credibility standard is

$$
n_F = \lambda_0 \left(\frac{\mathbf{E}[X^2]}{\mathbf{E}[X]^2}\right) = \left(\frac{2.326}{0.1}\right)^2 \left(\frac{36 \cdot 10^6}{9 \cdot 10^6}\right) = \boxed{2164.11} \quad \text{(D)}
$$

66.19.

$$
\mu_X = \frac{\theta}{4}
$$

$$
\mathbf{E}[X^2] = \frac{2\mu_X^2}{4 \cdot 3} = \frac{\mu_X^2}{6}
$$

$$
1 + \mathrm{CV}_X^2 = \frac{\mu_X^2 / 6}{\mu_X^2 / 16} = \frac{8}{3}
$$

$$
2000 = \left(\frac{Y}{0.05}\right)^2 \left(\frac{8}{3}\right)
$$

$$
Y^2 = 1.875
$$

$$
Y = 1.369
$$

$$
p = 100(2(0.9147) - 1) = \boxed{82.94}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1318 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.20.
$$
\mu_X = 1000
$$
$$
\sigma_X^2 = \frac{1000^3}{4000}
$$
$$
\mathrm{CV}_X^2 = \frac{1000^3}{4000 \cdot 1000^2} = 0.25
$$
$$
1500 = \left(\frac{Y}{0.05}\right)^2 (1 + 0.25)
$$
$$
Y^2 = 3
$$
$$
Y = 1.732
$$
$$
p = 100(2(0.9582) - 1) = \boxed{91.64}
$$

66.21.
$$
n_F = \lambda_0 (1 + \mathrm{CV}_X^2) = \left(\frac{1.645}{0.1}\right)^2 \left(1 + \frac{10}{25}\right) = \boxed{378.84} \quad \text{(C)}
$$

66.22. The counterpart of the previous exercise. Now $Y$ is changed from 1.645 to 1.96, so $\lambda_0$ is multiplied by $(1.96 / 1.645)^2$. The answer is $1000(1.96 / 1.645)^2 = \boxed{1419.65}$. (C)

66.23. $e_F = 40,000$, so $n_F = 40,000m$. First we'll calculate the coefficient of variation of severity.
$$
\mathrm{CV}_X^2 = \frac{e^{2\mu + 2.25} (e^{2.25} - 1)}{e^{2\mu + 2.25}} = e^{2.25} - 1
$$
Now we can calculate $n_F$ and back out $m$.
$$
n_F = 40,000m = \left(\frac{1.96}{0.075}\right)^2 (1 + e^{2.25} - 1) = 6479.66
$$
$$
m = \frac{6479.66}{40,000} = \boxed{0.1620} \quad \text{(D)}
$$

66.24.
$$
\mathrm{CV}_X^2 = e^{\sigma^2} - 1 = 1.71828
$$
Let $e_F$ be the number of exposures needed for full credibility. We use the exposure units/pure premium formula from Table 66.1.
$$
e_F = \frac{1}{0.01} \left(\frac{1.96}{0.1}\right)^2 (1 + 1.71828) = \boxed{104,425} \quad \text{(E)}
$$

66.25. We use the Poisson compound variance formula $\operatorname{Var}(S) = \lambda \operatorname{E}[X^2]$ to back out $\mu_X$:
$$
500 = 10(10 + \mu_X^2)
$$
$$
\mu_X^2 = 40
$$
$$
n_F = \left(\frac{1.96}{0.05}\right)^2 \left(1 + \frac{10}{40}\right) = \boxed{1920.8} \quad \text{(A)}
$$

66.26. By Table 66.2, $1 + \mathrm{CV}^2 = e^{\sigma^2} = e$. Let $s_F$ be the full credibility standard expressed in terms of aggregate claims.
$$
s_F = 1082.41(2.71828)(e^{8.5}) = \boxed{14,460,700}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1319 -->

EXERCISE SOLUTIONS FOR LESSON 66
1297

66.27.
$$
6,200,000 = 2500\lambda_0 \left(1 + \frac{8,000,000}{2,500^2}\right)
$$
$$
\lambda_0 = 1087.72
$$
$$
n = \frac{1087.12}{0.2} = \boxed{5438.60}
$$

66.28. The mean of the Burr distribution is
$$
\frac{\theta\Gamma(1 + 1/\gamma)\Gamma(6 - 1/\gamma)}{\Gamma(6)} = \frac{\theta\Gamma(3)\Gamma(4)}{\Gamma(6)} = \frac{2 \cdot 6}{120}\theta = \frac{\theta}{10}
$$

The second moment of the Burr distribution is
$$
\frac{\theta^2\Gamma(1 + 2/\gamma)\Gamma(6 - 2/\gamma)}{\Gamma(\alpha)} = \frac{\theta^2\Gamma(5)\Gamma(2)}{\Gamma(6)} = \frac{4!}{5!}\theta^2 = \frac{\theta^2}{5}
$$

Thus $1 + \mathrm{CV}_X^2 = 10^2 / 5 = 20$. Full credibility requires
$$
6000 = \left(\frac{z_{(1+0.01P)/2}}{0.1}\right)^2 (20)
$$

Solving for $P$,
$$
\frac{z_{(1+0.01P)/2}}{0.1} = \sqrt{300}
$$
$$
z_{(1+0.01P)/2} = 1.73
$$
$$
\frac{1 + 0.01P}{2} = 0.9582
$$
$$
P = \boxed{91.6} \quad (\mathbf{D})
$$

66.29. The credibility standard is expressed in terms of expected number of claims, and credibility is for aggregate claim costs, so the appropriate formula from Table 66.1 is $\lambda_0(1 + \mathrm{CV}_X^2)$. Since the probability parameter is $90\%$ (normal coefficient 1.645) and the range parameter is $5\%$, $\lambda_0 = \left(\frac{1.645}{0.05}\right)^2 = 1082.41$. Using Table 66.2 for a lognormal distribution, $1 + \mathrm{CV}_X^2 = e^{\sigma^2}$. We now set the full credibility standard equal to 13,000 and solve for $\sigma$.

$$
1082.41 \left(e^{\sigma^2}\right) = 13,000
$$
$$
e^{\sigma^2} = \frac{13,000}{1082.41} = 12.0102
$$
$$
\sigma^2 = \ln 12.0102 = 2.4858
$$
$$
\sigma = \sqrt{2.4858} = \boxed{1.5766} \quad (\mathbf{C})
$$

66.30. For the Pareto claim size $X$,
$$
\mathbf{E}[X] = \frac{0.5}{5} = 0.1
$$
$$
\mathbf{E}[X^2] = \frac{2(0.5^2)}{(5)(4)} = 0.025
$$
$$
1 + \mathrm{CV}_X^2 = \frac{0.025}{0.1^2} = 2.5
$$
$$
n_F = \left(\frac{1.645}{0.02}\right)^2 (2.5) = \boxed{16,913} \quad (\mathbf{E})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1320 -->

66. LIMITED FLUCTUATION CREDIBILITY: POISSON FREQUENCY

66.31. The question is asking for the full credibility standard, in terms of exposures, so that aggregate claim costs are not above 120% of expected 90% of the time. Unlike most credibility questions, the interval is a one-sided interval, so we use the 90th percentile of the standard normal distribution instead of the 95th percentile. So $\lambda_0 = \left(\frac{1.282}{0.2}\right)^2 = 41.0881$.

The coefficient of variation of "severity", the cost of a maintenance call, is 200/80; squaring that, (200/80)² = 6.25. We apply the Poisson limited fluctuation credibility formula. Number of exposures needed for full credibility is

$$
\frac {\lambda_ {0} \left(1 + \mathrm {C V} _ {X} ^ {2}\right)}{\lambda} = \frac {(4 1 . 0 8 8 1) (1 + 6 . 2 5)}{3} = 9 9. 3 0
$$

Unlike other usual credibility questions, we want minimum number of machines to satisfy this, so instead of rounding to the nearest integer, we round up to 100. (C)

66.32. For the original credibility standard, $\lambda_0 = \left(\frac{z_p}{0.03}\right)^2 = 2000$, where $z_{p}$ is the normal coefficient for probability $2p - 1$. For the new standard, the full credibility standard in expected number of claims is $\lambda_F = \left(\frac{z_p}{0.05}\right)^2\left(1 + \mathrm{CV}_X^2\right)$, where $\mathrm{CV}_X$ is the coefficient of variation of the severity distribution. The severity distribution is uniform on $[0,10,000]$, so its mean is $10,000 / 2$ and its variance is $10,000^2 /12$. Its coefficient of variation squared is

$$
\mathrm {C V} _ {X} ^ {2} = \frac {1 0 , 0 0 0 ^ {2} / 1 2}{1 0 0 0 0 ^ {2} / 2 ^ {2}} = \frac {1}{3}
$$

The answer is

$$
\lambda_ {F} = 2 0 0 0 \left(\frac {0 . 0 3}{0 . 0 5}\right) ^ {2} \left(1 + \frac {1}{3}\right) = \boxed {9 6 0} \quad (\mathbf {B})
$$

66.33. As seen in Table 66.2 on page 1280, you need $\alpha$, not $\theta$, to calculate limited fluctuation credibility with a gamma severity. (E)

$$
n _ {0} = \left(\frac {1 . 6 4 5}{0 . 0 5}\right) ^ {2} = 1 0 8 2
$$

$$
\mu_ {X} = 0. 6 (5) + 0. 3 5 (4 0) + 0. 0 5 (6 0) = 2 0
$$

$$
\mathbf {E} [ X ^ {2} ] = 0. 6 (5 ^ {2}) + 0. 3 5 (4 0 ^ {2}) + 0. 0 5 (6 0 ^ {2}) = 7 5 5
$$

$$
1 + C V _ {X} ^ {2} = \frac {7 5 5}{2 0 ^ {2}} = 1. 8 8 7 5
$$

$$
n _ {F} = 1 0 8 2 (1. 8 8 7 5) = \boxed {2 0 4 2. 2 7 5} \quad (\mathbf {D})
$$

The answer choice of 2044 is based on

1. Using a "more precise" value than 1082, since $(1.645 / 0.05)^{2} = 1082.41$. Then you get 2043.05. (In reality, this is less precise! The $95^{\text{th}}$ percentile of the standard normal distribution is 1.64485, and $(1.64485 / 0.05)^{2} = 1082.22$; then you get 2042.69.)
2. Since you want to be within 5% and you need an integer, you must round up to 2044.

66.35. We recognize severity as single-parameter Pareto with $\theta = 100$, $\alpha = 3$.

$$
n _ {0} = \left(\frac {1 . 9 6}{0 . 0 5}\right) ^ {2} = 1 5 3 6. 6 4
$$

$$
\mu_ {x} = \frac {\alpha \theta}{\alpha - 1} = \frac {3 (1 0 0)}{2} = 1 5 0
$$

$$
\mathbf {E} [ X ^ {2} ] = \frac {\alpha \theta^ {2}}{\alpha - 2} = \frac {3 (1 0 0 ^ {2})}{1} = 3 0, 0 0 0
$$

$$
1 + C V _ {X} ^ {2} = \frac {3 0 , 0 0 0}{1 5 0 ^ {2}} = \frac {4}{3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1321 -->

QUIZ SOLUTIONS FOR LESSON 66

$$
n _ {F} = 1 5 3 6. 6 4 \left(\frac {4}{3}\right) = \boxed {2 0 4 8. 8 5} \quad (\mathbf {C})
$$

66.36. First,  $\lambda_0 = (2.576 / 0.1)^2 = 664$ . Based on the full credibility standard for aggregate claims,

$$
6 6 3. 5 8 \left(1 + \mathrm {C V} _ {X} ^ {2}\right) = 4, 8 0 0
$$

For severity, we omit the "1+" in the formula, so the full credibility standard for severity is  $4,800 - 664 = \boxed{4,136}$ . (B)

66.37. We use the general formula for exposures needed for full credibility, equation (66.1)

$$
\begin{array}{l} e _ {F} = n _ {0} \mathrm {C V} ^ {2} \\ n _ {0} = \left(\frac {1 . 9 6}{0 . 1}\right) ^ {2} = 3 8 4. 1 6 \\ e _ {F} = 3 8 4. 1 6 \left(\frac {1 , 2 0 0 , 0 0 0}{2 2 0 0 ^ {2}}\right) = \boxed {9 5. 2 5} \quad (\mathbf {A}) \\ \end{array}
$$

## Quiz Solutions

66-1. In all cases,  $\lambda_0 = (1.645 / 0.05)^2 = 1082.41$ .

1. "Policyholder years" row, "Number of claims" column:  $1082.41 / 0.1 = \boxed{10,824}$ .
2. "Number of claims" row, "Aggregate losses/pure premium" column:  $1082.41(1 + 2^{2}) = \boxed{5,412}$ .

66-2.

$$
\begin{array}{l} \lambda_ {0} = \left(\frac {2 . 5 7 6}{0 . 1}\right) ^ {2} = 6 6 3. 5 8 \\ \mathbf {E} [ X ] = \theta \Gamma (1 + 5) = \theta (5!) \\ \mathbf {E} \left[ X ^ {2} \right] = \theta^ {2} \Gamma (1 + 1 0) = \theta^ {2} (1 0!) \\ n _ {F} = 6 6 3. 5 8 \left(\frac {1 0 !}{5 ! ^ {2}}\right) = 6 6 3. 5 8 (2 5 2) = \boxed {1 6 7, 2 2 2} \\ \end{array}
$$

![img-2.jpeg](_assets/Lesson 66 - Limited Fluctuation Credibility - Poisson Frequency/p1321-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1322 -->

^{}[]
