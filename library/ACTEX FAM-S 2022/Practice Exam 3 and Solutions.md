<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Practice Exam 3 and Solutions -->



<!-- page 580 -->

# Practice Exam 3

1. ☑ The probability of a tornado occurring is $\frac{1}{400}$. If the tornado occurs, the damage to your home will be 100,000. Your utility for a change of amount $M$, in a wealth level is defined as follows:

$$
u(M) = 10,000 - \left(\frac{M}{1000}\right)^2, \quad \text{for } M \leq 0
$$

Determine the maximum amount that you are willing to pay for a tornado insurance.

(A) 2500
(B) 2,500
(C) 5,000
(D) 7,500
(E) 10,000

2. ☑ Losses follow and exponential distribution with parameter $\theta$. For a deductible of 100, the expected payment per loss is 2,000. Which of the following represents the expected payment per loss for a deductible of 500?

(A) $\theta$
(B) $\theta\left(1 - e^{-500/\theta}\right)$
(C) $2,000e^{-400/\theta}$
(D) $2,000e^{-5/\theta}$
(E) $2,000\left(1 - e^{-500/\theta}\right)\left(1 - e^{-100/\theta}\right)$

3. ☑ PQR Re provides reinsurance to Telecom Insurance Company. PQR agrees to pay Telecom for all losses resulting from "events", subject to a $500 per event deductible. For providing this coverage, PQR receives a premium of $250. Use a Poisson distribution with mean equal to 0.15 for the frequency of events. Event severity is from the following distribution:

|  Loss | Probability  |
| --- | --- |
|  250 | 0.10  |
|  500 | 0.25  |
|  750 | 0.30  |
|  1,000 | 0.25  |
|  1,250 | 0.05  |
|  1,500 | 0.05  |
|  i=0 % |   |

Using the normal approximation to PQR's annual aggregate losses on this contract, what is the probability that PQR will pay out more than it receives? Assume that losses are multiples of 250 and the continuity correction is applied based on increments of 250.

(A) Less than 12%
(B) At least 12%, but less than 13%
(C) At least 13%, but less than 14%
(D) At least 14%, but less than 15%
(E) 15% or more

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 581 -->

566 Practice Exam 3

4. ☑ $X$ is a continuous non-negative random variable with a finite mean and infinite support (defined on $(0,\infty)$) and with pdf $f(x)$ and $\operatorname{cdf}F(x)$. Two new random variables, $Y$ and $Z$ are defined related to $X$.

$Y$ has $\operatorname{cdf} F_Y(y) = \frac{\int_0^y [1 - F(x)] dx}{E[X]}$ and $Z$ has $\operatorname{cdf} F_Z(z) = \frac{\int_0^z x \times f(x) dx}{E[X]}$.

You are given that $Y$ and $Z$ have similar (proportional) right tails.

Which of the following could be the distribution of $X$?

I. Exponential distribution

II. Pareto distribution

(A) I only

(B) II only

(C) Both I and II

(D) Neither I nor II

(E) The correct answer is not given by A, B, C, or D

5. ☑ Aggregate claims $S$ follow a compound distribution with a Poisson frequency distribution $N$ with mean 1, and a geometric severity distribution $X$ with probability function

$$
P(X = j) = \frac{\beta^j}{(1 + \beta)^{1 + j}}, \quad \text{for } j = 0, 1, 2, \dots
$$

It is found that $E[S|S > 0] = \frac{1}{2 - 2e^{-1/3}}$.

Determine $E(X)$.

(A) 0.5

(B) 0.6

(C) 0.7

(D) 0.8

(E) 0.9

6. ☑ Lucky Tom finds coins on his way to work at a Poisson rate of 0.5 coins per minute. The denominations are randomly distributed:

(i) $60\%$ of the coins are worth 1;

(ii) $20\%$ of the coins are worth 5;

(iii) $20\%$ of the coins are worth 10.

Calculate the variance of the value of the coins Tom finds during his one-hour walk to work.

(A) 566

(B) 594

(C) 632

(D) 670

(E) 768

7. ☑ A farmer develops a model for his seeding season for a particular crop. The number of days in which crops can be seeded during the season has a Poisson distribution with a mean of 20. On a day suitable for seeding, the number of acres that can be seeded is either 1 or 2, each with probability .5. Apply the normal approximation to the total number of acres that can be seeded during the season to find the probability that the farmer will seed more than 40 acres in the season.

(A) 0.07

(B) 0.08

(C) 0.09

(D) 0.10

(E) 0.11

8. ☑ $X$ has an exponential distribution with a mean of 2. Find $CTE_8$, the Conditional Tail Expectation at confidence level .8 for $X$ (rounded to nearest integer).

(A) 2

(B) 3

(C) 4

(D) 5

(E) 6

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 582 -->

Practice Exam 3
567

9. ☐ The random variable $X$ has an exponential distribution with mean $\theta$. The loss random variable $Y$ is defined to be a mixture of $X$ with mixing weight $1 - q$, and 0 with mixing weight $q$. A random sample of $n$ losses is observed: $Y_1, \ldots, Y_n$. Suppose that $n_0$ of the losses are 0 and the remaining losses are $> 0$. Find the maximum likelihood estimator of $\theta$ in terms of $n, n_0$ and $Y_1, \ldots, Y_n$.

(A) $\frac{\Sigma Y_i}{n}$

(B) $\frac{\Sigma Y_i}{n - n_0}$

(C) $\frac{\Sigma Y_i}{n_0}$

(D) $\frac{\Sigma Y_i}{n + n_0}$

(E) None of A, B, C or D is correct

10. ☐ You are given a sample of losses from an exponential distribution. However, if a loss is 1000 or greater, it is reported as 1000. The summarized sample is:

|  Reported Loss | Number | Total Amount  |
| --- | --- | --- |
|  Less than 1000 | 62 | 28,140  |
|  1000 | 38 | 38,000  |
|  Total | 100 | 66,140  |

Determine the maximum likelihood estimate of $\theta$, the mean of the exponential distribution.

(A) Less than 650

(B) At least 650, but less than 850

(C) At least 850, but less than 1050

(D) At least 1050, but less than 1250

(E) At least 1250

11. ☐ A Pareto distribution is known to have a value of $\theta = 100$. A random sample of 100 observations is taken from the distribution. 30 of the observations were right-censored at 50 (all 30 values are over 50, but the actual values are not known). The maximum likelihood estimate of $\alpha$ is 3.50. Suppose that of the 30 data points censored at 50,25 of them are greater than 60, and the others are known to be 52,55,56,56 and 58. Using this information, find the revised mle of $\alpha$.

(A) Less than 3.0

(B) At least 3.0 but less than 3.1

(C) At least 3.1 but less than 3.2

(D) At least 3.2 but less than 3.3

(E) At least 3.3

12. ☐ The random variable $X$ has a uniform distribution on the interval $[0, \theta]$. A random sample of three observations of $X$ has been recorded and grouped as follows:

|  Interval | Number of Observations  |
| --- | --- |
|  [0, k) | 1  |
|  [k, 5) | 1  |
|  [5, θ) | 1  |

Determine the maximum likelihood estimator of $\theta$.

(A) 5

(B) 7.5

(C) 10

(D) $5 + k$

(E) $10 - k$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 583 -->

Practice Exam 3

13. For a two-period binomial model for the price of a stock with price 100 at time 0, you are given:

(i) The stock pays no dividends.
(ii) The stock price either rises by 25% or falls by 20% each period.
(iii) The risk free annual effective rate of interest is 20%.

Determine the number of shares of stock in the replicating portfolio at time 0 for a call option on the stock with a strike price of 100 expiring at time 2.

(A) Less than 0.90
(B) At least 0.90 but less than 0.92
(C) At least 0.92 but less than 0.94
(D) At least 0.94 but less than 0.95
(E) At least 0.96

14. The ABC Insurance Company has decided to establish its full credibility requirements for an individual state rate filing using a standard under which the observed total cost of claims should be within 5% of the true value with probability .95. The claim frequency follows a Poisson distribution and the claim severity is distributed according to the distribution $f(x) = \frac{1}{100,000}$ for $0 \leq x \leq 100,000$. What is the expected number of claims necessary to obtain full credibility?

(A) Less than 1500
(B) At least 1500, but less than 1800
(C) At least 1800, but less than 2100
(D) At least 2100, but less than 2400
(E) At least 2400

15. You are given the following:

- Partial Credibility Formula A is based on the methods of limited fluctuation credibility, with 1600 expected claims needed for full credibility.
- Partial Credibility Formula B is based on Buhlmann's credibility formula with a $k$ of 391.
- One claim is expected during each period of observation.

Determine the largest number of periods of observation for which Partial Credibility Formula B yields a larger credibility factor than Partial Credibility Formula A.

(A) 524
(B) 526
(C) 528
(D) 530
(E) 532

16. Earned premium for CY 1 is $P$. An average rate change of $+10\%$ is proposed to take place in CY 2. The insurer is considering either April 1, CY 2 or July 1, CY 2 as the date to implement the average rate change. If April 1 is chosen, the earned premium for CY 2 at current rates (as of the end of CY 2 will be $E_{\text{April 1}}$ and if July 1 is chosen it will be $E_{\text{July 1}}$). Calculate the ratio $\frac{E_{\text{April 1}}}{E_{\text{July 1}}}$.

(A) Less than 0.95
(B) At least 0.95 but less than 0.97
(C) At least 0.97 but less than 0.99
(D) At least 0.99 but less than 1.01
(E) At least 1.01

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 584 -->

Practice Exam 3
569

17. ☐ You are given the following information for a particular collection of risks.

Expected Effective Period Incurred Losses (Trended and Developed) 60,000,000
Earned Exposure Units 1,200,000
Fixed Expenses 12,000,000
Earned Premium at Current Rates 78,000,000
Permissible Loss Ratio 0.65

Calculate the new average gross rate.

(A) Less than 80
(B) At least 80 but less than 85
(C) At least 85 but less than 90
(D) At least 90 but less than 95
(E) At least 95

18. ☐ Experience Rating Plan 1 uses a three-year loss ratio weighted by manual premium compared to an expected loss ratio of 65% and Experience Rating Plan 2 is similar but uses a two-year loss ratio. The historical manual premium and developed losses are as follows.

|  Year | Manual Premium | Developed Losses  |
| --- | --- | --- |
|  CY3 | 400,000 | 220,000  |
|  CY4 | 440,000 | 250,000  |
|  CY5 | 475,000 | 260,000  |

The credibility factor is defined to be

$$
Z = \frac{\text{Manual Premium}}{1,000,000 + \text{Manual Premium}}.
$$

The manual premium for CY6 is 500,000. Calculate the ratio of the experience rated premium for CY6 based on Plan 1 divided by that for Plan 2.

(A) Less than 0.95
(B) At least 0.95 but less than 0.97
(C) At least 0.97 but less than 0.99
(D) At least 0.99 but less than 1.01
(E) At least 1.01

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 585 -->

570 Practice Exam 3

Questions 19 and 20 relate to the following information on losses paid during each of AY3 to AY6.

|  Accident | Earned | 2015 | 2016 | 2017 | 2018  |
| --- | --- | --- | --- | --- | --- |
|  Year | Premium |  |  |  |   |
|  AY3 | 55,000 | 21,500 | 11,600 | 3,200 | 0  |
|  AY4 | 62,000 |  | 24,800 | 12,100 | 5,100  |
|  AY5 | 69,000 |  |  | 30,300 | 15,100  |
|  AY6 | 79,000 |  |  |  | 36,300  |

The expected loss ratios are:

|  AY | AY3 | AY4 | AY5 | AY6  |
| --- | --- | --- | --- | --- |
|  ELR | 0.660 | 0.680 | 0.690 | 0.700  |

19. ☑ Calculate the total reserve based on the expected loss ratio method

(A) Less than 20,000
(B) At least 20,000 but less than 21,000
(C) At least 21,000 but less than 22,000
(D) At least 22,000 but less than 23,000
(E) At least 23,000

20. ☑ Calculate the total reserve based on the Bornhuetter Ferguson method using average factor model loss development factors for cumulative losses.

(A) Less than 19,000
(B) At least 19,000 but less than 23,000
(C) At least 23,000 but less than 25,000
(D) At least 25,000 but less than 27,000
(E) At least 27,000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 586 -->

Practice Exam 3
571

# Solutions to Practice Exam 3

|  1. | C |   |
| --- | --- | --- |
|  2. | C |   |
|  3. | A |   |
|  4. | B |   |
|  5. | A |   |
|  6. | E |   |
|  7. | A |   |
|  8. | D |   |
|  9. | B |   |
|  10. | D |   |
|  11. | E |   |
|  12. | B |   |
|  13. | C |   |
|  14. | C |   |
|  15. | C |   |
|  16. | C |   |
|  17. | D |   |
|  18. | C |   |
|  19. | C |   |
|  20. | E |   |

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 587 -->

572 Practice Exam 3

1. The premium we would be willing to pay for the insurance is $P$ such that the utility after a reduction of $P$ in the level of wealth after paying $P$ (and eliminating the variability due to possible loss because of tornado) is equal to the expected utility of the random change in wealth level $L$ that will result if no insurance is purchased, i.e., we wish to solve the equation $u(-P) = E[u(L)]$ (note here that $u$ does not represent the actual utility function, it represents the change in utility).

The random variable $L$ is equal to 0 with probability $\frac{399}{400}$ (the probability that no loss due to tornado occurs) and $L$ is equal to $-100,000$ with probability $\frac{1}{400}$.

We wish to solve the indifference equation $u(-P) = E[u(L)]$,

where $u(-P) = 10,000 - \left(\frac{P}{1000}\right)^2$, and $E[u(L)] = u(0) \times \frac{399}{400} + u(-100,000) \times \frac{1}{400} = 9,975$.

Solving for $P$ from $= 10,000 - \left(\frac{P}{1000}\right)^2 = 9,975$ results in $P = 5,000$.

Answer C

2. With deductible $d$, the expected payment per loss is $E[(X - d)_+] = E[X] - E[X \wedge d]$. For the exponential with parameter $\theta$, from the table of distributions, we have $E[X] = \theta$ and $E[X \wedge d] = \theta(1 - e^{-d/\theta})$, so that $E[(X - d)_+] = \theta e^{-d/\theta}$.

We are given that $E[(X - 100)_+] = 2,000$, and therefore, $\theta e^{-100/\theta} = 2,000$. We are asked to find $E[(X - 500)_+] = \theta e^{-500/\theta} \times$ We see that $\frac{E[(X - 500)_+]}{E[(X - 100)_+]} = \frac{\theta e^{-500/\theta}}{\theta e^{-100/\theta}} = e^{-400/\theta}$, and therefore $E[(X - 500)_+] = E[(X - 100)_+] \times e^{-400/\theta} = 2,000 e^{-400/\theta}$.

Answer C

3. The amount paid out by PQR, say $W$ (after deductible) has a compound Poisson distribution with a mean frequency of $E[N] = 0.15$ and the following severity distribution (after deductible):

|  Individual Claim Payment Y | Probability  |
| --- | --- |
|  0 | 0.35 (if original loss is 250 or 500)  |
|  250 | 0.30  |
|  500 | 0.25  |
|  750 | 0.05  |
|  1,000 | 0.05  |

The first and second moments of the claim payment $Y$ are

$$
E[Y] = (250)(.3) + (500)(.25) + (750)(.05) + (1000)(.05) = 287.5,
$$

and

$$
E[Y^2] = \left[(250^2)(.3) + (500^2)(.25) + (750^2)(.05) + (1000^2)(.05)\right] = 159,375.
$$

Then $E[W] = E[N] \times E[Y] = 43.125$ and $Var[W] = E[N] \times E[Y^2] = 23,906.25$ (this is a form of the variance for a compound Poisson distribution). We wish to find $P[W > 250]$ using the normal approximation with continuity correction. Based on increments of 250, we have

$$
\begin{array}{l}
P[W > 250] = P[W > 375] = 1 - P[W \leq 375] = 1 - \Phi\left(\frac{375 - 43.125}{\sqrt{23,906.25}}\right) \\
= 1 - \Phi(2.15) = 1 - 0.98422 = 0.01578.
\end{array}
$$

Answer A

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 588 -->

Practice Exam 3
573

4. We are given that $\lim_{t\to \infty}\frac{S_Y(t)}{S_Z(t)} = c$, where $0 < c < \infty$ (this is the definition $Y$ and $Z$ having similar right tails),

$$
\frac {S _ {Y} (t)}{S _ {Z} (t)} = \frac {1 - F _ {Y} (t)}{1 - F _ {Z} (t)} = \frac {1 - \frac {\int_ {0} ^ {t} [ 1 - F (x) ] d x}{E [ X ]}}{1 - \frac {\int_ {0} ^ {t} x \times f (x) d x}{E [ X ]}} = \frac {E [ X ] - \int_ {0} ^ {t} [ 1 - F (x) ] d x}{E [ X ] - \int_ {0} ^ {t} x \times f (x) d x}
$$

When limit is taken as $t \to \infty$, the numerator and denominator both approach 0, so we apply l'Hospital's rule to take the limit. According to l'Hospital's rule, we differentiate with respect to $t$ both the numerator and denominator, and then take the limit of the ratio. The ratio is

$$
\frac {1 - F (t)}{t \times f (t)} = \frac {S (t)}{t \times f (t)} = \frac {1}{t \times h (t)},
$$

where $h(t)$ is the hazard function of $X$. Therefore $\lim_{t\to \infty}\frac{1}{t\times h(t)} = c$.

Suppose that $X$ has an exponential distribution. Then $f(x) = \frac{e^{-x / \theta}}{\theta}$, and $S(x) = e^{-x / \theta}$, so that $h(t) = \frac{f(t)}{S(t)} = \frac{1}{\theta}$. Then, $\lim_{t\to \infty}\frac{1}{t\times h(t)} = \frac{\theta}{t} = 0$.

Therefore, $X$ cannot have an exponential distribution.

Suppose that $X$ has a Pareto distribution with parameters $\alpha$ and $\theta$. Then $f(x) = \frac{\alpha\theta^{\alpha}}{(x + \theta)^{\alpha + 1}}$ and $S(x) = \left(\frac{\theta}{x + \theta}\right)^{\alpha}$, so that $h(t) = \frac{f(t)}{S(t)} = \frac{\alpha}{t + \theta}$. Then, $\lim_{t\to \infty}\frac{1}{t\times h(t)} = \lim_{t\to \infty}\frac{t + \theta}{\alpha t} = \frac{1}{\alpha}$.

For the Pareto distribution, $0 < \alpha < \infty$, and it follows that $Y$ and $Z$ have similar right tails. $X$ can have a Pareto distribution.

Answer B

5. $E(X) = \beta .S$ is a non-negative integer-valued random variable with probability function

$$
\begin{array}{l}
P (S = k) = g _ {k} \times E [ S | S > 0 ] = \sum_ {k = 1} ^ {\infty} k \times P (S = k | S > 0) \\
= \sum_ {k = 1} ^ {\infty} k \times \frac {P (S = k)}{1 - P (S = 0)} = \frac {E (S)}{1 - P (S = 0)}.
\end{array}
$$

The severity distribution is geometric with $P(X = 0) = \frac{1}{1 + \beta}$.

$$
E (S) = E (N) \times E (X) = (1) (\beta) = \beta
$$

$$
\begin{array}{l}
P (S = 0) = g _ {0} = \sum_ {k = 0} ^ {\infty} P (S = 0 | N = k) \times P (N = k) \\
= \sum_ {k = 0} ^ {\infty} P \left(X _ {1} = 0 \cap X _ {2} = 0 \cap \dots \cap X _ {k} = 0 | N = k\right) \times P (N = k) \\
= \sum_ {k = 0} ^ {\infty} \frac {\left(\frac {1}{1 + \beta}\right) ^ {k} e ^ {- 1} (1) ^ {k}}{k !} \\
= e ^ {- 1} \times e ^ {1 / (1 + \beta)} = e ^ {- \beta / (1 + \beta)} \\
\end{array}
$$

$$
E [ S | S > 0 ] = \frac {E (S)}{1 - P (S = 0)} = \frac {\beta}{1 - e ^ {- \beta / (1 + \beta)}} = \frac {1}{2 - 2 e ^ {- 1 / 3}} = \frac {5}{1 - e ^ {- . 5 / (1 + . 5)}}.
$$

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 589 -->

Practice Exam 3

6. The overall rate at which coins are found is 30 per hour (.5 per minute). The rate at which coins worth 1 are found is $(30)(.6) = 18$ per hour, for coins worth 5 the rate is $(30)(.2) = 6$ per hour, and for coins worth 10 the rate is $(30)(.2) = 6$ per hour. Since the overall way in which coins are found is a Poisson process, and since the denominations are randomly distributed (and therefore independent) it is also true that for each denomination of coin amount, coins are found according to a Poisson process.

Suppose that $N_{1}$ is the number of coins worth 1 found in one hour, $N_{5}$ is the number of coins worth 5 found in one hour, $N_{10}$ is the number of coins worth 10 found in one hour.

Then $Var[N_1] = 18$, $Var[N_5] = 6$ and $Var[N_{10}] = 6$, and $N_{1}, N_{5}$ and $N_{10}$ are mutually independent. The total value of all coins found in the hour is $N_{1} + 5N_{5} + 10N_{10}$, and the variance is

$$
Var \left[ N _ {1} + 5 N _ {5} + 1 0 N _ {1 0} \right] = Var \left[ N _ {1} \right] + 2 5 Var \left[ N _ {5} \right] + 1 0 0 Var \left[ N _ {1 0} \right] = 1 8 + 2 5 (6) + 1 0 0 (6) = 7 6 8.
$$

Answer E

7. $S =$ number of acres seeded has a compound Poisson distribution with mean

$$
E [ S ] = \lambda E [ X ] = (2 0) (1. 5) = 3 0, \text { and variance
$$

$$
V a r [ S ] = \lambda E \left[ X ^ {2} \right] = 2 0 \times \frac {5}{2} = 5 0.
$$

$S$ is an integer, so with integer correction,

$$
P [ S > 4 0 ] = P [ S \geq 4 0. 5 ] = P \left[ \frac {S - E [ S ]}{\sqrt {V a r [ S ]}} \geq \frac {4 0 . 5 - 3 0}{\sqrt {5 0}} \right] = P [ Z \geq 1. 4 8 ] = 1 - \Phi (1. 4 8) = . 0 6 9.
$$

Answer A

8. $CTE_{.8} = E[X|X > Q_{.8}]$. By the lack of memory property of the exponential distribution, $E[X|X > Q_{.8}] = 2 \times [1 - \ln(1 - .8)] = 5.22$.

Answer D

9. $Y$ has a mixed distribution with a probability mass at $Y = 0$ which has probability

$$
P (Y = 0) = q \text { and density function } f _ {Y} (y) = (1 - q) \times \frac {1}{\theta} e ^ {- y / \theta} \text { for } y > 0.
$$

The likelihood function will be the product of a factor of $q$ for each loss that is 0, and a factor of $(1 - q) \times \frac{1}{\theta} e^{-y / \theta}$ for each loss that is $> 0$. The loglikelihood will be a sum of factors of $\ln q$ for each loss that is 0, and $\ln (1 - q) - \ln \theta - \frac{y}{\theta}$ for each loss that is $> 0$.

There are $m = n - n_0$ losses that are $> 0$. Let us denote them $z_{1},\ldots ,z_{m}$ (there are the $mY$ values that are $> 0$). The loglikelihood function is

$$
\ln L = n _ {0} \ln q + m \ln (1 - q) - m \ln \theta - \frac {\Sigma z _ {i}}{\theta}.
$$

The mle's of $q$ and $\theta$ are found by solving the two equations $\frac{\partial}{\partial q} \ln L = 0$ and $\frac{\partial}{\partial \theta} \ln L = 0$.

Because of the additive separation of $q$ and $\theta$, it can be seen that the mle of $q$ is $\widehat{q} = \frac{n_0}{n_0 + m} = \frac{n_0}{n}$ (the usual binomial parameter mle) and $\widehat{\theta} = \frac{\Sigma z_i}{m} = \frac{\Sigma z_i}{n - n_0}$. Since the $z_i'$ s are the non-zero $Y$'s, it is true that $\Sigma z_i = \Sigma Y_i$, so that $\widehat{\theta} = \frac{\Sigma Y_i}{n - n_0}$.

Answer B

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 590 -->

Practice Exam 3
575

10. This problem involves maximum likelihood estimation with right-censored data.

The likelihood function to be maximized is $L = \prod_{i=1}^{n} f(x_i) \times [1 - F(u)]^k$, where $x_1, \ldots, x_n$ are the noncensored observations, and $k$ is the number of right-censored observations, censored at limit $u$. In this case, the limit is $u = 1000$, and there are $k = 38$ right-censored observations (observations that are 1000 or greater). For the exponential distribution with mean $\theta$, the density function is $f(x) = \frac{1}{\theta} \times e^{-x / \theta}$ and the distribution function is $F(x) = 1 - e^{-x / \theta}$. The likelihood function becomes

$$
\begin{array}{l}
L = \prod_{i=1}^{62} \left(\frac{1}{\theta} \times e^{-x_i / \theta}\right) \times \left[ e^{-1000 / \theta} \right]^{38} = \frac{1}{\theta^{62}} \times e^{-(\Sigma x_i) / \theta} \times e^{-38,000 / \theta} \\
= \frac{1}{\theta^{62}} \times e^{-28,140 / \theta} \times e^{-38,000 / \theta} = \frac{1}{\theta^{62}} \times e^{-66,140 / \theta}.
\end{array}
$$

It is generally easier to maximize the log of the likelihood. The resulting value of $\theta$ is still the maximum likelihood estimate. The natural log of the likelihood is

$$
\ln L = -62 \ln \theta - \frac{66,140}{\theta}, \text{ and } \frac{d}{d\theta} \ln L = -\frac{62}{\theta} + \frac{66,140}{\theta^2}.
$$

Setting this equal to 0 results in $\theta = 1067$. This is the maximum likelihood estimate of $\theta$. The general (and simple) rule for maximum likelihood estimation for the exponential distribution is that given a data set that may be include left-truncated (after deductible) payments, and right-censored (limit) payments, the mle of the ground up loss mean $\theta$ is $\overline{\theta} = \frac{\text{total amount paid}}{\text{number of non-censored observations}}$. In this example that will be $\frac{66,140}{62} = 1067$.

Answer D

11. Based on the original data, the mle of $\alpha$ is $\widehat{\alpha} = \frac{n}{\sum_{1}^{n} \ln\left(\frac{x_i + \theta}{\theta}\right) + n_1 \ln\left(\frac{u + \theta}{\theta}\right)}$, where $n = 70$ is the number of non-censored data points, the $x_i$'s are the uncensored sample values, $n_1 = 30$ and $u = 50$. Therefore $3.5 = \frac{70}{\sum_{1}^{70} \ln\left(\frac{x_i + \theta}{\theta}\right) + 30 \ln\left(\frac{150}{100}\right)}$, from which we get

$$
\sum_{1}^{70} \ln \left(\frac{x_i + \theta}{\theta}\right) = 7.8360.
$$

Using the revised data, there are now 75 uncensored observations, and the mle is

$$
\begin{array}{l}
\widehat{\alpha} = \frac{75}{\sum_{1}^{n} \ln \left(\frac{x_i + \theta}{\theta}\right) + 25 \ln \left(\frac{160}{100}\right)} \\
= \frac{75}{7.8360 + \ln \left(\frac{152}{100}\right) + \ln \left(\frac{155}{100}\right) + \ln \left(\frac{156}{100}\right) + \ln \left(\frac{156}{100}\right) + \ln \left(\frac{156}{100}\right) + 25 \ln \left(\frac{160}{100}\right)} = 3.442.
\end{array}
$$

Answer E

12. The likelihood function is $L(\theta) = F(k) \times [F(5) - F(k)] \times [1 - F(5)] = \frac{k}{\theta} \times \frac{5 - k}{\theta} \times \frac{\theta - 5}{\theta}$.

The loglikelihood is $\log L(\theta) = \log k + \log (5 - k) + \log (\theta - 5) - 3\log \theta$.

The maximum likelihood equation is $\frac{d}{d\theta}\log L(\theta) = \frac{1}{\theta - 5} -\frac{3}{\theta} = 0 \to \theta = 7.5$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 591 -->

Practice Exam 3

13. The risk neutral measure is $ q = \frac{1.25 - 1.2}{1.25 - .8} = .1111 $ and $ 1 - q = .8889 $. The option payoffs at time 2 are 56.25 at the $ u, u $ node and 0 at the $ d, d $ node and 0 at the $ d, d $ node. The option value at time 1 at the $ u $ node is $ \frac{1}{1.2} \times [.8889 \times 56.25 + .1111 \times 0] = 41.67 $, and the option value at time 1 at the $ u $ node is 0. If the replicating portfolio at time 0 consists of $ \Delta $ shares of stock and $ B $ invested at the risk free rate, then $ \Delta \times 125 + B \times 1.2 = 41.67 $ and $ \Delta \times 80 + B \times 1.2 = 0 $. Solving the equations results in $ \Delta = .926 $ and $ B = -61.73 $.

Answer C

14. For a compound Poisson total claims distribution, the standard for number of exposures for full credibility for total claims is $ \left(\frac{y_p}{r}\right)^2 \times \frac{1}{\lambda} \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] $, and the standard for expected number of claims for full credibility for total claims is $ \left(\frac{y_p}{r}\right)^2 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] $. In this question, $ p = .95 $ so that $ y_p = 1.96 $ is the 97.5 percentile of the standard normal distribution, and $ r = .05 $. Also, $ Y $ has a uniform distribution on the interval [0,100,000], so that

$$
E[Y] = 50,000, \quad Var[Y] = \frac{100,000^2}{12}.
$$

The standard for full credibility for total claims is

$$
\left(\frac{1.96}{.05}\right)^2 \times \left[1 + \frac{100,000^2/12}{(50,000)^2}\right] = 2048.9.
$$

Answer C

15. The "credibility factor" is the value of $ Z $. In the partial credibility context,

$ Z = \min \left\{ \sqrt{\frac{n}{A}}, 1 \right\} $, where $ A = \lambda_0 \times \frac{Var[X]}{(E[X])^2} $. We are told that full credibility, $ Z = 1 $, is reached with $ n = 1600 $. Therefore, $ A = 1600 $, and the partial credibility $ Z $ is $ Z_a = \frac{\sqrt{n}}{40} $ if $ n \leq 1600 $. The Buhlmann credibility factor is $ Z_b = \frac{n}{n + k} = \frac{n}{n + 391} $. In order to have $ Z_b > Z_a $, we must have $ \frac{n}{n + 391} > \frac{\sqrt{n}}{40} $, or equivalently, $ 40\sqrt{n} > n + 391 $, or equivalently, $ n^2 - 818n + 152,881 < 0 $. The roots of the quadratic equation $ n^2 - 818n + 152,881 = 0 $ are $ n = 289 $ and 529. Any $ n $ between 289 and 529 will result in $ Z_b > Z_a $. Since $ n $ is an integer, the maximum is 528. We could also "guess and check" by trying each answer.

Answer C

16. April 1 is at time 0.25 in CY2. In that case, the triangular region in CY2 beyond April 1 has an area of $ \frac{0.75^2}{2} = 0.28125 $ and the region before April 1 has area $ 1 - 0.28125 = 0.71875 $. Then, the average earned premium for CY2 in this case is $ E_{\text{April 1}} = 0.71875P + 0.28125 \times 1.1P = 1.028125P $. July 1 is at time 0.5 in CY2. In that case, the triangular region in CY2 beyond July 1 has area $ \frac{0.5^2}{2} - 0.125 $ and the region before July 1 has area $ 1 - 0.125 = 0.875 $. Then, the average earned premium for CY2 in this case is $ E_{\text{July 1}} = 0.875P + 0.125 \times 1.1P = 1.0125P $. The current rate level is 1.1P. The on-level factor for the April 1 rate change is $ \frac{1.1}{1.028125} $ and for the July 1 rate change it is $ \frac{1.1}{1.0125} $. The ratio of earned premium for CY2 at current rates as of the end of CY2 is

$$
\frac{E_{\text{April 1}}}{E_{\text{July 1}}} = \frac{1.1/1.028125}{1.1/1.0125} = 0.984802.
$$

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 592 -->

Practice Exam 3
577

17. Indicated Average Gross Rate = $\frac{\text{New Average Loss Cost} + \text{Fixed Expense per Exposure}}{\text{Permissible Loss Ratio}}$

$$
= \frac{\text{Expected Dollar Losses in Effective Period (trended and developed)}}{\text{Number of Earned Exposure Units}} + \frac{\text{Fixed Expenses}}{\text{Number of Earned Exposure Units}}
$$

$$
= \frac{\frac{60,000,000}{1,200,000} + \frac{12,000,000}{1,200,000}}{0.65} = 92.31
$$

Answer D

18. Experience Rating Plan 1: $Z = \frac{400,000 + 440,000 + 475,000}{1,000,000 + 400,000 + 440,000 + 475,000} = .5680$

Experience Loss Ratio = $\frac{220,000 + 250,000 + 260,000}{400,000 + 440,000 + 475,000} = .5551$

Experience Modification Factor = $Z \times \frac{\text{Experience Loss Ratio}}{\text{Expected Loss Ratio}} + (1 - Z)$

$$
= .5680 \times \frac{.5551}{.65} + (1 - .5680) = .9171
$$

Experience Rated Premium is

Manual Premium $\times$ Experience Modification Factor = $500,000 \times .9171 = 458,550$.

Experience Rating Plan 2: $Z = \frac{440,000 + 475,000}{1,000,000 + 440,000 + 475,000} = .4778$

Experience Loss Ratio = $\frac{250,000 + 260,000}{440,000 + 475,000} = .5574$

Experience Modification Factor = $Z \times \frac{\text{Experience Loss Ratio}}{\text{Expected Loss Ratio}} + (1 - Z)$

$$
= .4778 \times \frac{.5574}{.65} + (1 - .4778) = .9319
$$

Experience Rated Premium is

Manual Premium $\times$ Experience Modification Factor = $500,000 \times .9319 = 465,950$.

$$
\frac{\text{Plan 1 Premium}}{\text{Plan 2 Premium}} = \frac{458,550}{465,950} = .9841
$$

Answer C

19. Accident Expected Year Loss | Expected Loss Ratio | Paid-to-Date | Reserve
---|---|---|---
AY3 | 0.660 | 36,300 | 36,300 | 0
AY4 | 0.680 | 42,160 | 42,000 | 160
AY5 | 0.690 | 47,610 | 45,400 | 2,210
AY6 | 0.700 | 55,300 | 36,300 | 19,000

Total | 21,370

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 593 -->

578 Practice Exam 3

20. The triangle of development factors for cumulative losses

Accident Loss Development Factors

|  Year | 1/0 | 2/1 | 3/2  |
| --- | --- | --- | --- |
|  AY3 | 1.5395 | 1.0967 | 1.000  |
|  AY4 | 1.4879 | 1.1382 |   |
|  AY5 | 1.4983 |  |   |
|  Average | 1.5086 | 1.1175 | 1.000  |

Bornhuetter Ferguson Reserve = Estimated Ultimate Losses $$LR \times \left(1 - \frac{1}{f_{\mathrm{ult}}}\right)$$

For AY6, $f_{\mathrm{ult}} = 1.1175 \times 1.5086 = 1.6859$.

|  Accident Year | Expected Loss Ratio | Expected Loss | $f_{\mathrm{ult}}$ | Reserve  |
| --- | --- | --- | --- | --- |
|  AY3 | 0.660 | 36,300 | 1.000 | 0  |
|  AY4 | 0.680 | 42,160 | 1.000 | 0  |
|  AY5 | 0.690 | 47,610 | 1.1175 | 5,006  |
|  AY6 | 0.700 | 55,300 | 1.6859 | 22,498  |

Answer E

![img-0.jpeg](_assets/Practice Exam 3 and Solutions/p593-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
