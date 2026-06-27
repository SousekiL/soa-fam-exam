<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 21 Maximum Likelihood Estimation Based On Complete Data -->



<!-- page 340 -->

# Section 21

## Maximum Likelihood Estimation Based On Complete Data

The material in this section relates to Section 11.2 “Loss Models”.

The suggested time frame for this section is 2 hours.

Section 11.2 of the “Loss Models” textbook covers maximum likelihood estimation based on complete, also called individual data. The section in the textbook may be relatively short compared to the attention that it will be given in these notes. There are a wide variety of distributions to which the method can be applied. To cover the variety of situations that can arise for maximum likelihood estimation requires quite a bit of explanation and several examples.

Maximum likelihood estimation is a method that is applied to estimate the parameters in a parametric distribution. The general objective in maximum likelihood estimation is based on the following idea: given a data set, we try to find the distribution parameter (or parameters) that results in the maximum density or probability or likelihood for that data set. The first step in applying the method of maximum likelihood estimation is the formulation of the likelihood function $L(\theta)$, where $\theta$ is the parameter (or parameters) to be estimated in a distribution with pdf or pf $f(x;\theta)$ and cdf $F(x;\theta)$ (the pdf might just be denoted $f(x)$, and the cdf might be denoted $F(x)$).

### Complete individual data likelihood function (based on a random sample)

For complete data, the likelihood function is

$$
L(\theta) = \prod_{j=1}^{n} f(x_j; \theta) \quad \text{from the random sample } x_1, x_2, \dots, x_n \tag{21.1}
$$

For FAM Exam questions, data would usually be given in individual random sample form, but we may have interval grouped data, right-censored (policy limit) data, or left-truncated (policy deductible) data. These will be considered in the following section. In this section we will focus on the case in which a random sample of complete data is available. The objective is to find the value of $\theta$ that maximizes $L(\theta)$.

Again, the objective in the maximum likelihood method is to find parameter values for which the likelihood function is maximized for the given data set. However, when applying maximum likelihood estimation it is almost always more convenient to find the parameter values that maximize the natural log of the likelihood function (loglikelihood), $l(\theta) = \ln L(\theta)$. Taking this approach will always result in the same maximum likelihood estimate of $\theta$ that would be found by maximizing $L(\theta)$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 341 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data

We have seen earlier that a parameter estimator (such as the sample mean $\bar{X}$) is a random variable. The maximum likelihood estimator (mle) is also a random variable, and has the properties listed below. “Asymptotic” refers to the behavior of the mle as the sample size $n$ gets larger ($n \to \infty$).

- the mle is asymptotically normal (as sample size $n$ increases, for $\widehat{\theta}_n$, the distribution of the mle based on a sample of size $n$ approaches a normal distribution),
- the mle is asymptotically unbiased, meaning that as $n \to \infty$ the expected value of the estimator approaches the true parameter value as a limit, $\lim_{n \to +\infty} E[\widehat{\theta}_n] = \theta$
- the mle has the smallest asymptotic variance of all estimators of $\theta$ that are asymptotically normal

As a practical consideration, it is useful to look at the algebraic form of $\ln f(x,\theta)$ (the natural log of the density) before setting up the log-likelihood function $\ell(\theta)$. To maximize $\ell(\theta)$, we would set $\frac{d}{d\theta} \ell(\theta) = \frac{d}{d\theta} \ln L(\theta) = 0$, and solve for $\theta$. Any additive term in $\ln f(x;\theta)$ that does not involve the parameter $\theta$ will disappear when the derivative is taken, and can be ignored when setting up the log-likelihood function (it will not affect the value of $\theta$ that maximizes $\ell(\theta)$). This helps “clean up” the log-likelihood expression that will be maximized. This is illustrated in the following example.

Example 21.1. $X$ has a Poisson distribution with mean $\lambda$. You are given the following random sample of four observations from which to estimate $\lambda$ using maximum likelihood estimation:

1.5, 0.8, 0.7, 1.4

Determine the maximum likelihood estimate of $\lambda$.

Solution.

The likelihood function is $L(\lambda) = \prod_{i=1}^{4} f(x_i) = \prod_{i=1}^{4} \frac{\lambda^{x_i \times e^{-\lambda}}}{x_i!}$, and the loglikelihood is

$$
\ell(\lambda) = \sum_{i=1}^{4} \ln f(x_i) = \sum_{i=1}^{4} [x_i \ln \lambda - \lambda - \ln(x_i!)].
$$

Setting the derivative of $\ell(\lambda)$ to 0 results in

$$
\frac{d}{d\lambda} \ell(\lambda) = \sum_{i=1}^{4} \left[ \frac{x_i}{\lambda} - 1 - 0 \right] = \frac{1.5}{\lambda} + \frac{0.0}{\lambda} + \frac{0.7}{\lambda} + \frac{1.4}{\lambda} - 4 = 0.
$$

Solving for $\lambda$ results in $\lambda = 1.1$.

Since this is an estimate, it would usually be denoted $\widehat{\lambda} = 1.1$ or $\widehat{\lambda}_{mle} = 1.1$.

Note that in taking the derivative of $\ell(\lambda)$, since the additive factor $\ln(x_i!)$ does not involve $\lambda$ its derivative will be zero and so it did not have to be included in the expression for $\ell(\lambda)$.

This is what the comment just before this example was referring to.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 342 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data
327

The usual way to estimate $\theta$ (in a one-parameter case) is to set $\frac{d}{d\theta}\ln L(\theta) = 0$ and solve for $\theta$. In some special cases it may be convenient to set $\frac{d}{d\theta}L(\theta) = 0$. In general, the likelihood function $L(\theta)$ is a product of factors (densities), and so the loglikelihood $l(\theta)$ is a sum of factors (log-densities), so that the derivative of $l(\theta)$ is a sum of the derivatives of those factors. As was seen in the previous example, any additive factor which does not involve $\theta$ (the parameter being estimated) in $l(\theta)$, will have derivative 0 with respect to $\theta$, and therefore will disappear from the mle equation.

Most FAM Exam questions on maximum likelihood estimation will be based on individual data (random sample), since in practice, except for some special cases, grouped data often requires numerical approximation methods in the maximization of the likelihood function. The following examples illustrate some of the range of distributions that can arise in maximum likelihood estimation.

Example 21.2. $\diamondsuit X$ is a continuous random variable with pdf $f(x) = px^{p-1}$ for $0 < x < 1$. A random sample of three observations is .2, .3, .5. Find the maximum likelihood estimate of $p$.

**Solution.**

The likelihood function is $L(p) = \prod_{i=1}^{3} f(x_i)$, and the loglikelihood is

$$
\ell(p) = \sum_{i=1}^{3} \ln f(x_i) = \sum_{i=1}^{3} [\ln p + (p - 1) \ln x_i]
$$

Setting the derivative of $\ell(p)$ to 0, we get $\frac{d}{dp} \ell(p) = \sum_{i=1}^{3} \left[\frac{1}{p} + \ln x_i\right] = \frac{3}{p} + \ln .2 + \ln .3 + \ln .5 = 0$.

Solving for $p$ results in the mle,

$$
\widehat{p} = \frac{-3}{\ln .2 + \ln .3 + \ln .5} = .856.
$$

Example 21.3. $\diamondsuit$ A coin has an unknown probability $q$ of tossing a head. The coin is tossed 20 times independently of each other, and 8 heads turn up in the 20 tosses. Find the maximum likelihood estimate of $q$.

**Solution.**

The probability of a head on a particular toss is $f(\text{Head}) = q$, so this is the likelihood of a head, and $f(\text{Tail}) = 1 - q$ for a tail. The likelihood function is $L(q) = \prod_{i=1}^{20} f(x_i)$, where $x_i$ is either Head or Tail. From the given data, $L(q) = q^8 (1 - q)^{12}$.

The log of the likelihood is $\ell(q) = \ln L(q) = 8 \ln q + 12 \ln (1 - q)$.

Setting $\frac{d}{dq} \ell(q) = 0$ results in $\frac{8}{q} - \frac{12}{1 - q} = 0$, and solving for $q$ results in the mle $\widehat{q} = \frac{8}{20}$.

Note that this is just the binomial proportion parameter estimate $\left(\frac{\text{number of successes}}{\text{number of trials}}\right)$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 343 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data

Example 21.4. A random sample of $n = 8$ values from the distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Apply maximum likelihood estimation to estimate the parameter $\theta$ in the following three cases.

(i) Exponential distribution with parameter $\theta$.

(ii) Uniform distribution on the interval $(0, \theta)$.

(iii) Single parameter Pareto distribution with $\theta = 1$, and estimation is applied to find $\alpha$.

**Solution.**

(i) If we assume that the distribution of $X$ is exponential with parameter $\theta$ then the pdf is $f(x; \theta) = \frac{1}{\theta} e^{-x / \theta}$, and the likelihood function is

$$
L (\theta) = \frac {1}{\theta} e ^ {- 3 / \theta} \dots \frac {1}{\theta} e ^ {- 3 5 / \theta} = \frac {1}{\theta^ {2}} e ^ {- 1 1 2 / \theta}. \text{ Then } \ell (\theta) = \ln L (\theta) = - 8 \ln \theta - \frac {1 1 2}{\theta}.
$$

To maximize $\ell (\theta) = \ln L(\theta)$, (and equivalently, $L(\theta)$)

we differentiate $\ell (\theta)$ with respect to $\theta$ and set equal to 0 and solve for $\theta$:

$$
\frac {d}{d \theta} \left[ - 8 \ln \theta - \frac {1 1 2}{\theta} \right] = - \frac {8}{\theta} + \frac {1 1 2}{\theta^ {2}} = 0 \rightarrow \widehat {\theta} = 1 4.
$$

Note that this maximum likelihood estimate of $\theta$ is the sample mean of the random sample. For the exponential distribution, it is always the case that for complete data, the mle of $\theta$ will be the sample mean. More detailed comments on maximum likelihood estimation applied to the exponential distribution will be made later.

(ii) If we assume that the distribution of $X$ is uniform on the interval $(0, \theta]$, then the pdf is $f(x; \theta) = \frac{1}{\theta}$ for $x \in (0, \theta)$. The likelihood function is $L(\theta) = \frac{1}{\theta} \times \dots \times \frac{1}{\theta} = \frac{1}{\theta^2}$.

We can see directly that $L(\theta)$ is maximized at the minimum feasible value of $\theta$, which is $\widehat{\theta} = 35$. Any value of $\theta$ less than 35 would make the data point $x = 35$ impossible (i.e., $f(35; \theta) = 0$ for any $\theta < 35$, since any loss from the uniform distribution on the interval $(0, \theta)$ must be less than $\theta$). Notice that in this case we maximized $L$ directly, rather than $\ln L$.

(iii) The pdf of the single parameter Pareto distribution with $\theta = 1$ is $f(x; \alpha) = \frac{\alpha}{x^{\alpha + 1}}$. The likelihood function is

$$
L (\alpha) = \frac {\alpha}{x _ {1} ^ {\alpha + 1}} \times \frac {\alpha}{x _ {2} ^ {\alpha + 1}} \times \dots \times \frac {\alpha}{x _ {8} ^ {\alpha + 1}} = \frac {\alpha^ {8}}{(\prod_ {i = 1} ^ {8} x _ {i}) ^ {\alpha + 1}}.
$$

The loglikelihood is $\ln L(\alpha) = \ell (\alpha) = 8\ln \alpha - (\alpha + 1)\sum_{i=1}^{8}\ln(x_i)$

$$
= 8 \ln \alpha - (\alpha + 1) [ \ln 3 + \ln 4 + \dots + \ln 35 ].
$$

Then $\frac{d}{d\alpha}\ell (\alpha) = \frac{8}{\alpha} -[\ln 3 + \ln 4 + \dots +\ln 35] = 0$ results in $\widehat{\alpha} = .424$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 344 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data
329

Example 21.5. ☐ You are given the following:
The random variable $X$ has the density function
$w f_{1}(x) + (1 - w) f_{2}(x)$, $0 < x < \infty$, $0 < w < 1$.
A single observation of the random variable $X$ yields the value 1.
You are also given that $f_{2}(1) = 2f_{1}(1) \neq 0$.
Determine the maximum likelihood estimate of $w$.

**Solution.**
The likelihood function is $f_{X}(1) = w f_{1}(1) + (1 - w) f_{2}(1)$.
We are given that $f_{2}(1) = 2f_{1}(1)$.
Suppose that $f_{1}(1) = c > 0$. Then $L = w(c) + (1 - w)(2c) = 2c - wc$.
This is maximized if $w$ is minimized.
The minimum possible value of $w$ is 0, which is the mle.

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 345 -->

330 Section 21 Maximum Likelihood Estimation Based On Complete Data

# Section 21 Problem Set

## Maximum Likelihood Estimation Based On Complete Data

1. ☑ A survival distribution has a survival function of the form $S(t) = \frac{1}{kt + 1}$. A sample of size 10, say $t_1, \ldots, t_{10}$, is available. Determine whether the following statement is true or false. The maximum likelihood estimate of $k$ is found by setting

$$
\frac{10}{k} - \sum_{j=1}^{10} \frac{k}{kt_j + 1} = 0.
$$

2. ☑ If a sample of five values of $X$ is taken from a population for which

$$
f(x; t) = 2(t - 1)t^x,
$$

what is the maximum likelihood estimator of $t$?

(A) $1 + \frac{1}{\bar{x}}$

(B) $1 - \frac{1}{\bar{x}}$

(C) $\frac{5\bar{x}}{1 - 5\bar{x}}$

(D) $\frac{\bar{x}}{1 - \bar{x}}$

(E) $\frac{\bar{x}}{1 + \bar{x}}$

3. ☑ What is the maximum likelihood estimate of $t$ if the 5 values $\frac{4}{5}, \frac{2}{3}, 1, \frac{3}{2}, \frac{5}{4}$ were drawn from the population for which $f(x; t) = \frac{1}{2}(1 + t)^5\left(\frac{x}{2}\right)^t$?

(A) $\frac{1}{\ln 2} - 1$

(B) $\frac{5}{\ln 2} - 1$

(C) $1 + \frac{1}{\ln 2}$

(D) $1 + \frac{5}{\ln 2}$

(E) $\frac{25}{\ln 2} - 1$

4. ☑ The probability density function of the random variable $X$ is defined by

$$
f(x; \lambda) = 1 - \frac{2\lambda}{3} + \lambda\sqrt{x}, \quad 0 \leq x \leq 1,
$$

and 0 otherwise. What is the maximum likelihood estimate of the parameter $\lambda$ based on the two independent observations $x_1 = \frac{1}{4}$ and $x_2 = \frac{9}{16}$?

(A) -3

(B) $-\frac{3}{2}$

(C) 0

(D) $\frac{3}{2}$

(E) 3

5. ☑ Let $X_1, X_2, \ldots, X_n$ be a random sample from a distribution with density function $f(x) = \frac{\sigma}{2} e^{-\sigma |x - \mu|}$. Assume $\mu$ is known. What is the maximum likelihood estimator of $\sigma$?

(A) $\frac{X_n - X_1}{2}$

(B) $\left[\frac{\sum (X_i - \mu)^2}{n}\right]^{1/2}$

(C) $\frac{\sum |X_i - \mu|}{n}$

(D) $\frac{n}{\sum |X_i - \mu|}$

(E) $\frac{\sum |X_i - \mu|}{2n}$

6. ☑ Let $X_1, \ldots, X_n$ be a random sample from the uniform density $f(x) = \frac{1}{\theta}, 2\theta \leq x \leq 3\theta$, and 0, elsewhere, where $\theta > 0$. What is the maximum likelihood estimator of $\theta$?

(A) $\frac{1}{5} \times [\min(X_1, \ldots, X_n) + \max(X_1, \ldots, X_n)]$

(B) $\max(X_1, \ldots, X_n)$

(C) $\frac{1}{2} \times \min(X_1, \ldots, X_n)$

(D) $\frac{2}{5} \times \text{median}(X_1, \ldots, X_n)$

(E) $\frac{1}{3} \times \max(X_1, \ldots, X_n)$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 346 -->

Section 21 Problem Set
331

7. ☑ Suppose that $X_1, \ldots, X_n$ is a random sample from a distribution with density function

$$
f(x; \beta) = \frac{x^6 e^{-x/\beta}}{\Gamma(7) \beta^7}, \qquad x > 0,
$$

and 0 otherwise. Find the maximum likelihood estimate of $\beta$.

(A) $\frac{\sum X_i}{7n}$

(B) $\frac{\sum X_i}{7}$

(C) $\frac{\sum X_i}{n}$

(D) $\left[\frac{1}{6n} \sum (X_i - \bar{X})^2\right]^{1/2}$

(E) $\left[\frac{1}{7n} \sum (X_i - \bar{X})^2\right]^{1/2}$

8. ☑ Let $X_1, \ldots, X_n$ be a random sample of size $n$ from a continuous distribution with density function

$$
f(x) = \begin{cases}
\frac{\theta}{\sqrt{2x}} e^{-\theta \sqrt{x}} &amp; \text{for } x > 0 \\
0, &amp; \text{otherwise}
\end{cases}
$$

where $\theta > 0$.

What is the maximum likelihood estimate of $\theta$?

(A) $\frac{n}{\sum_{i=1}^{n} \sqrt{x_i}}$

(B) $\frac{n}{\prod_{i=1}^{n} \sqrt{x_i}}$

(C) $\frac{1}{\sqrt{x}}$

(D) $\frac{2n}{\sum_{i=1}^{n} x_i^{-1/2}}$

(E) $\sum_{i=1}^{n} \sqrt{x_i}/n$

9. ☑ Let $X_1, \ldots, X_n$ be a random sample from a distribution with density function

$$
f(x; \theta) = \begin{cases}
(1 - \theta) \theta^x, &amp; x = 0, 1, 2, \ldots; 0 \leq \theta < 1 \\
0, &amp; \text{elsewhere}
\end{cases}
$$

What is the maximum likelihood estimator for $\theta$?

(A) $\bar{X}$

(B) $1 + \bar{X}$

(C) $3\bar{X}$

(D) $\frac{\bar{X}}{1 + \bar{X}}$

(E) $1 + \frac{1}{X}$

10. ☑ Let $X_1, \ldots, X_n$ be a random sample of size $n$ from a distribution with density function $f(x) = \frac{2x}{\theta^2}$ for $0 \leq x \leq \theta$. What is the maximum likelihood estimator of $\theta$?

(A) $\max (X_1, \ldots, X_n)$

(B) $\min (X_1, \ldots, X_n)$

(C) $(X_1, \ldots, X_n)^{1/n}$

(D) $\bar{X}$

(E) $\frac{3\bar{X}}{2}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 347 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data

11. Let $X_{1}, X_{2}, X_{3}$, and $X_{4}$ be a random sample from a distribution with density function

$$
f(x) = \frac{1}{\beta} e^{-(x-4)/\beta}
$$

for $x > 4$, where $\beta > 0$. If the data from this random sample are 8.2, 9.1, 10.6, and 4.9, respectively, what is the maximum likelihood estimate of $\beta$?

(A) 4.2

(B) 7.2

(C) 8.2

(D) 12.2

(E) 28.8

12. Let $X_{1}, X_{2}, X_{3}$, and $X_{4}$ be a random sample from the discrete distribution

$$
P[X = x] = \begin{cases}
\frac{\theta^{2x} e^{-\theta^{2}}}{x!} &amp; \text{for } x = 0, 1, 2, \ldots \\
0, &amp; \text{otherwise}
\end{cases}
$$

where $\theta > 0$.

If the data are 17, 10, 32, and 5, what is the maximum likelihood estimate of $\theta$?

(A) 4

(B) 8

(C) 16

(D) 32

(E) 64

13. A random sample of three claims from a dental insurance plan is given below:

225

525

950

Claims are assumed to follow a Pareto distribution with parameters $\theta = 150$ and $\alpha$. Determine the maximum likelihood estimate of $\alpha$.

(A) Less than 0.6

(B) At least 0.6, but less than 0.7

(C) At least 0.7, but less than 0.8

(D) At least 0.8, but less than 0.9

(E) At least 0.9

14. The following four observations are given: .2, .4, .6, .8.

You fit the density function $f(x) = (\alpha + 1)x^{\alpha}, 0 < x < 1, \alpha > -1$ to the data.

Find the maximum likelihood estimate of $\alpha$.

(A) 0.11

(B) 0.23

(C) 0.35

(D) 0.47

(E) 0.59

15. Let $Y_{1}, Y_{2}, Y_{3}, Y_{4}, \ldots, Y_{n}$ represent a random sample from the following distribution with pdf

$$
f(x) = \begin{cases}
e^{-x+\theta} &amp; \text{where } \theta < x < \infty, -\infty < \theta < \infty \\
0 &amp; \text{elsewhere}
\end{cases}
$$

Which one of the following is a maximum likelihood estimator for $\theta$?

(A) $\sum_{1}^{n} Y_{i}$

(B) $\sum_{1}^{n} Y_{i}^{2}$

(C) $\prod_{1}^{n} Y_{i}$

(D) Minimum $[Y_{1}, Y_{2}, Y_{3}, Y_{4}, \ldots, Y_{n}]$

(E) Maximum $[Y_{1}, Y_{2}, Y_{3}, Y_{4}, \ldots, Y_{n}]$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 348 -->

Section 21 Problem Set
333

16. ☑ Losses come from a mixture of an exponential distribution with mean 100 with probability $p$ and an exponential distribution with mean 10,000 with probability $1 - p$. Losses of 100 and 2000 are observed. Determine the likelihood function of $p$.

(A) $\left(\frac{pe^{-1}}{100} \times \frac{(1 - p)e^{-0.01}}{10,000}\right) \times \left(\frac{pe^{-20}}{100} \times \frac{(1 - p)e^{-0.2}}{10,000}\right)$
(B) $\left(\frac{pe^{-1}}{100} \times \frac{(1 - p)e^{-0.01}}{10,000}\right) + \left(\frac{pe^{-20}}{100} \times \frac{(1 - p)e^{-0.2}}{10,000}\right)$
(C) $\left(\frac{pe^{-1}}{100} + \frac{(1 - p)e^{-0.01}}{10,000}\right) \times \left(\frac{pe^{-20}}{100} + \frac{(1 - p)e^{-0.2}}{10,000}\right)$
(D) $\left(\frac{pe^{-1}}{100} + \frac{(1 - p)e^{-0.01}}{10,000}\right) + \left(\frac{pe^{-20}}{100} + \frac{(1 - p)e^{-0.2}}{10,000}\right)$
(E) $p \times \left(\frac{e^{-1}}{100} + \frac{e^{-0.01}}{10,000}\right) + (1 - p) \times \left(\frac{e^{-20}}{100} + \frac{e^{-0.2}}{10,000}\right)$

17. ☑ The proportion of allotted time a student takes to complete an exam, $x$, is described by the following distribution: $f(x) = (\theta + 1)x^{\theta}$ $0 \leq x \leq 1$ and $\theta > -1$. A random sample of five students produced the following observations:

|  Student | Proportion of Allotted Time  |
| --- | --- |
|  1 | 0.92  |
|  2 | 0.79  |
|  3 | 0.90  |
|  4 | 0.65  |
|  5 | 0.86  |

Using the sample data, calculate the maximum likelihood estimate of $\theta$.

(A) Less than 0
(B) At least 0, but less than 1.0
(C) At least 1.0, but less than 2.0
(D) At least 2.0, but less than 3.0
(E) At least 3.0

18. ☑ You are given the following three observations: 0.74 0.81 0.95
You fit a distribution with the following density function to the data:

$$
f(x) = (p + 1)x^p, \quad 0 < x < 1, \quad p > -1
$$

Determine the maximum likelihood estimate of $p$.

(A) 4.0
(B) 4.1
(C) 4.2
(D) 4.3
(E) 4.4

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 349 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data

19. When Mr. Jones visits his local racetrack, he places three independent bets. In his last 20 visits, he lost all of his bets 10 times, won one bet 7 times, and won two bets 3 times. He has never won all three of his bets. Calculate the maximum likelihood estimate of the probability that Mr. Jones wins an individual bet.

(A) $\frac{13}{60}$

(B) $\frac{4}{15}$

(C) $\frac{19}{60}$

(D) $\frac{11}{30}$

(E) $\frac{5}{12}$

20. The following 10 claim numbers were observed and are being used to obtain the maximum likelihood estimate of the Poisson parameter for a Poisson claim number distribution.

$$
1, \quad 1, \quad 1, \quad 1, \quad 2, \quad 2, \quad 3, \quad 3, \quad 5
$$

Find the value of the loglikelihood function $\ell(\widehat{\lambda})$ at the maximum likelihood estimate $\widehat{\lambda}$.

(A) $-10$

(B) $-12$

(C) $-14$

(D) $-16$

(E) $-18$

21. A random variable $X$ has the density function

$$
f(x) = \frac{2}{\theta^2}(\theta - x), \quad \text{for } 0 < x < \theta.
$$

A random sample of two observations of $X$ yields the values .50 and .90.

Determine $\widehat{\theta}$, the maximum likelihood estimator of $\theta$.

(A) Less than .45
(B) At least .45, but less than .95
(C) At least .95, but less than 1.45
(D) At least 1.45, but less than 1.95
(E) At least 1.95

22. Suppose that $X_1, X_2, \ldots$ are independent random variables, each with probability of successes $p$ and probability of failure $1 - p$, where $0 < p \leq 1$. Let $N$ be the number of observations needed to obtain the first success.

What is a maximum likelihood estimator of $p$?

(A) $\frac{1}{N - 2}$

(B) $\frac{1}{N - 1}$

(C) $\frac{1}{N}$

(D) $\frac{1}{N + 1}$

(E) $\frac{1}{N + 2}$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 350 -->

Section 21 Problem Set Solutions
335

# Section 21 Problem Set Solutions

1.  $S(t) = \frac{1}{kt + 1} \rightarrow f(t) = -S'(t) = \frac{k}{(kt + 1)^2} \rightarrow \ln(L) = \sum_{j=1}^{n} [\ln(k) - 2\ln(kt_j + 1)]$

$\frac{d}{dk}\ln (L) = \frac{n}{k} -\sum_{j = 1}^{n}\frac{2t_j}{kt_j + 1}.$  The statement is false.

2. The likelihood function is

$$
L = 2 (t - 1) t ^ {x _ {1}} \times 2 (t - 1) t ^ {x _ {2}} \times \dots \times 2 (t - 1) t ^ {x _ {5}} = 2 ^ {5} \times (t - 1) ^ {5} \times t ^ {\Sigma x _ {i}}.
$$

Then,  $\ln L = 5\ln 2 + 5\ln (t - 1) + (\sum x_{i})\times \ln t.$

Setting  $\frac{\partial}{\partial t}\ln (L) = 0$  results in  $\frac{5}{t - 1} +\frac{\sum x_i}{t} = 0.$

Solving for  $t$  results in  $t = \frac{x}{1 + x}$ .

Answer E

3. The likelihood function is  $L = \frac{1}{2} (1 + t)^5\left(\frac{4 / 5}{2}\right)^t \times \dots \times \frac{1}{2} (1 + t)^5\left(\frac{5 / 4}{2}\right)^t = \frac{1}{2^5} (1 + t)^{25}\left(\frac{1}{2^5}\right)^t$ .

Setting  $\frac{\partial}{\partial t} L = 0$  results in  $\frac{25}{1 + t} +\ln \left(\frac{1}{32}\right) = 0\rightarrow t = \frac{5}{\ln 2} -1.$

Answer B

4. The maximum likelihood estimate is obtained for  $\lambda$  by maximizing the likelihood function

$$
L \left(x _ {1}; x _ {2}; \lambda\right) = f \left(x _ {1}; \lambda\right) f \left(x _ {2}; \lambda\right) = \left(1 - \frac {2}{3} \lambda + \lambda \sqrt {x _ {1}}\right) \left(1 - \frac {2}{3} \lambda + \lambda \sqrt {x _ {2}}\right).
$$

With  $x_{1} = \frac{1}{4}$  and  $x_{2} = \frac{9}{16}, L = \left(1 - \frac{\lambda}{6}\right)\left(1 + \frac{\lambda}{12}\right) = 1 - \frac{\lambda}{12} - \frac{\lambda^{2}}{72}$ , the maximum of which occurs where  $\frac{d}{d\lambda} L = -\frac{1}{12} - \frac{\lambda}{36} = 0$ , or equivalently,  $\lambda = -3$ .

Answer A

5. The maximum likelihood estimator for  $\sigma$  is obtained by maximizing with respect to  $\sigma$  the likelihood function  $L(x_{1},\ldots ,x_{n};\sigma) = f(x_{1};\sigma)\times \dots \times f(x_{n};\sigma) = \frac{\sigma^{n}}{2^{n}} e^{-\sigma \times \Sigma |x_{i} - \mu |}$ . Maximizing  $L$  is equivalent to maximizing  $\ln L = n\times \ln \sigma -\sigma \Sigma |x_i - \mu | - n\times \ln 2$  with respect to  $\sigma$ .

Setting  $\frac{\partial}{\partial \sigma} \ln L = 0$  results in  $\frac{n}{\sigma} - \sum |x_i - \mu| = 0$ , or equivalently,  $\sigma = \frac{n}{\sum |x_i - \mu|}$ . That this value of  $\sigma$  maximizes  $\ln L$  (and hence  $L$ ) can be verified by noting that the second derivative of  $\ln L$  is  $-\frac{n}{\sigma^2}$ , which is negative.

Answer C

6. The maximum likelihood estimate of  $\theta$  is the function that maximizes the likelihood function

$$
L \left(\theta ; x _ {1}, \dots x _ {n}\right) = f \left(x _ {1}; \theta\right) \times f \left(x _ {2}; \theta\right) \times \dots \times f \left(x _ {n}; \theta\right) = \frac {1}{\theta^ {n}},
$$

if  $2\theta \leq x_{i} \leq 3\theta$ . for all  $i = 1, \ldots, n$ . The function will be maximized if  $\theta$  is minimized. But  $x_{i} \leq 3\theta$  for all  $i = 1, \ldots, n$ , therefore  $\theta \geq \frac{x_{i}}{3}$  for all  $i = 1, \ldots, n$ . The smallest value that  $\theta$  can have while still being consistent with the above conditions is

$$
\max  \left(\frac {x _ {1}}{3}, \dots , \frac {x _ {n}}{3}\right) = \frac {1}{3} \max  \left(x _ {1}, \dots , x _ {n}\right)
$$

since  $\theta$  must be at least as large as the largest of the terms  $\frac{x_i}{3}$  for  $i = 1, \ldots, n$ .

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 351 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data

7. The maximum likelihood estimate of $\beta$ is the value of $\beta$ which maximizes the function

$$
L \left(\beta ; x _ {1}, \dots x _ {n}\right) = f \left(x _ {1}; \beta\right) \times \dots \times f \left(x _ {n}; \beta\right) = \frac {x _ {1} ^ {6} \times \cdots \times x _ {n} ^ {6} \times \exp \left[ - \frac {1}{\beta} \times \sum_ {i = 1} ^ {n} x _ {i} \right]}{(6 !) ^ {n} \beta^ {7 n}}.
$$

This is equivalent to maximizing $\ln L = \ln (x_1^6\cdots x_n^6) - \frac{1}{\beta} \times \sum_{i=1}^{n} x_i - n \times \ln(6!) - 7n \times \ln \beta$. Differentiating with respect to $\beta$ and setting to zero yields $\frac{\sum x_i}{\beta^2} - \frac{7n}{\beta} = 0$, or equivalently, $\beta = \frac{\sum x_i}{7n}$. Although it is not necessary to do so, this value of $\beta$ can be checked to maximize $\ln L$ (and hence $L$) by the second derivative test.

Answer A

8. The likelihood function is

$$
L \left(\theta ; x _ {1}, x _ {2}, \dots , x _ {n}\right) = f \left(x _ {1}; \theta\right) \times f \left(x _ {2}; \theta\right) \times \dots \times f \left(x _ {n}; \theta\right) = \frac {\theta^ {n} \times e ^ {- \theta \Sigma \sqrt {x _ {i}}}}{\sqrt {2 ^ {n}} \times x _ {1} \times x _ {2} \times \cdots \times x _ {n}}.
$$

Maximizing $L$ with respect to $\theta$ is equivalent to maximizing

$$
\ln L = n \ln \theta - \theta \sum \sqrt {x _ {i}} - \frac {1}{2} \times \ln \left(2 ^ {n} \times x _ {1} \times x _ {2} \times \dots \times x _ {n}\right)
$$

$\frac{\mathrm{d}}{\mathrm{d}\theta}\ln L = \frac{n}{\theta} -\sum \sqrt{x_i} = 0\Rightarrow \theta = n / \sum \sqrt{x_i}.$ $L$ is maximized at this value of $\theta$ since $\frac{d}{d\theta^2}\ln L < 0$

Answer A

9. The likelihood function for the random sample of size $n$ is

$$
L \left(x _ {1}, \dots x _ {n}; \theta\right) = f \left(x _ {1}; \theta\right) \times f \left(x _ {2}; \theta\right) \times \dots \times f \left(x _ {n}: \theta\right) = (1 - \theta) ^ {n} \times \theta^ {\Sigma x _ {i}}.
$$

To maximize $L$ with respect to $\theta$ we differentiate $L$ with respect to $\theta$ and set equal to 0: $\frac{dL}{d\theta} = -n \times (1 - \theta)^{n-1} \times \theta^{\Sigma x_i} + [\sum_{i=1}^{n} x_i] \times (1 - \theta)^n \times \theta^{[\Sigma x_i] - 1} = 0$, or equivalently

$$
- n \theta + \left[ \sum_ {i = 1} ^ {n} x _ {i} \right] \times (1 - \theta) = 0, \text{ or equivalently, } \theta = \frac {\Sigma x _ {i}}{\left[ \sum x _ {i} \right] + n} = \frac {X}{X + 1}
$$

That this is the value of $\theta$ that maximizes $L$ can be verified by the second derivative test. Note that it would have been somewhat more efficient to maximize $\ln (L)$.

Answer D

10. The maximum likelihood estimator of $\theta$ is that value of $\theta$ that maximizes

$$
L (\theta) = f \left(x _ {1}; \theta\right) \times f \left(x _ {2}; \theta\right) \times \dots \times f \left(x _ {n}: \theta\right) = \frac {2 x _ {1}}{\theta^ {2}} \times \frac {2 x _ {2}}{\theta^ {2}} \times \dots \times \frac {2 x _ {n}}{\theta^ {2}} = \frac {2 ^ {n} x _ {1} x _ {2} \cdots x _ {n}}{\theta^ {2 n}}.
$$

Note that for each $i = 1,2,\ldots ,n,0\leq x_{i}\leq \theta .L(\theta)$ will be maximized if $\theta$ is minimized. Since $\theta \geq x_{i}$ for all $i$ from 1 to $n$, it follows that $\theta \geq \max (x_1,x_2,\dots ,x_n)$. Therefore, the minimum possible value for $\theta$ based on the given random sample is $\theta = \max (x_{1},\ldots ,x_{n})$.

Answer A

11. The maximum likelihood estimate of $\beta$ is the value of $\beta$ that maximizes the likelihood function

$$
L \left(\beta ; x _ {1}, \dots , x _ {4}\right) = f \left(x _ {1}; \beta\right) \times \dots \times f \left(x _ {4}; \beta\right) = \prod_ {i = 1} ^ {4} \frac {1}{\beta} e ^ {- \left(x _ {i} - 4\right) / \beta} = \frac {1}{\beta^ {4}} e ^ {- \left(\Sigma x _ {i} - 1 6\right) / \beta}.
$$

This is equivalent to finding the value of $\beta$ that maximizes $\ln (L) = -4\ln (\beta) - \frac{(\sum x_i - 16)}{\beta}$. Setting the first derivative of $\ln (L)$ with respect to $\beta$ equal to 0 results in $\frac{-4}{\beta} + \frac{(\sum x_i - 16)}{\beta^2} = 0$, or equivalently, $\beta = \frac{(\sum x_i - 16)}{4} = \bar{x} - 4 = 4.2$. If we let $Y = X - 4$, then $Y$ has an exponential with mean $\beta$, so that $\beta = \bar{y} = \bar{x} - 4$, as above.

Answer A

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 352 -->

Section 21 Problem Set Solutions
337

12. $L(x_{1},x_{2},x_{3},x_{4}\mid \theta) = f(x_{1}\mid \theta)\times f(x_{2}\mid \theta)\times f(x_{3}\mid \theta)\times f(x_{4}\mid \theta)$

$$
= \frac {\theta^ {3 4} e ^ {- \theta^ {2}}}{1 7 !} \times \frac {\theta^ {2 0} e ^ {- \theta^ {2}}}{1 0 !} \times \frac {\theta^ {6 4} e ^ {- \theta^ {2}}}{3 2 !} \times \frac {\theta^ {1 0} e ^ {- \theta^ {2}}}{5 !} = \frac {\theta^ {1 2 8} e ^ {- 4 \theta^ {2}}}{1 7 ! \times 1 0 ! \times 3 2 ! \times 5 !}
$$

The value of $\theta$ that maximizes $L$ occurs where $\frac{\partial L}{\partial \theta} = 0$, i.e.,

$\frac{1}{17! \times 10! \times 32! \times 5!} \times \left[128\theta^{127} \times e^{-4\theta^2} + \theta^{128} \times (-8\theta) \times e^{-4\theta^2}\right] = 0$, so that

$128\theta^{127} - 8\theta^{129} = 0 \Rightarrow \theta^2 = 16 \Rightarrow \theta = 4$

Note that we could also have maximized $\ln L$.

Answer A

13. The pdf of the Pareto distribution is $f(x) = \frac{\alpha\theta^{\alpha}}{(x + \theta)^{\alpha + 1}}$. With $\theta = 150$, the likelihood function is

$$
\begin{array}{l}
L = \frac {\alpha 1 5 0 ^ {\alpha}}{(3 7 5) ^ {\alpha + 1}} \times \frac {\alpha 1 5 0 ^ {\alpha}}{(6 7 5) ^ {\alpha + 1}} \times \frac {\alpha 1 5 0 ^ {\alpha}}{(1 1 0 0) ^ {\alpha + 1}} = \frac {\alpha^ {3} (1 5 0 \times 1 5 0 \times 1 5 0) ^ {\alpha}}{(3 7 5 \times 6 7 5 \times 1 1 0 0) ^ {\alpha + 1}} \\
= \alpha^ {3} (. 0 1 2 1 2) ^ {\alpha} \left(\frac {1}{3 7 5 \times 6 7 5 \times 1 1 0 0}\right).
\end{array}
$$

The loglikelihood is $\ln L(\alpha) = 3\ln \alpha + \alpha \ln (.01212) - \ln (375 \times 675 \times 1100)$.

$\frac{\partial}{\partial \alpha} \ln L(\alpha) = \frac{3}{\alpha} + \ln (.01212) = 0 \rightarrow \widehat{\alpha} = .68.$

Answer B

14. The likelihood function is $L(\alpha) = \prod f(x_{i}) = (\alpha + 1)^{n} \times (\prod x_{i})^{\alpha}$, and the loglikelihood function is $\ln L(\alpha) = n \ln (\alpha + 1) + \alpha \ln (\prod x_{i})$, and $\frac{d}{d\alpha} \ln L(\alpha) = \frac{n}{\alpha + 1} + \ln (\prod x_{i})$. Setting $\frac{d}{d\alpha} \ln L(\alpha) = 0$ results in $\widehat{\alpha} = -\frac{n}{\ln(\prod x_i)} - 1 = -\frac{4}{\ln[(.2)(.4)(.6)(.8)]} - 1 = .227$ as the maximum likelihood estimate of $\alpha$.

Answer B

15. Since $\theta < Y_{i}$ for each $i$, it must be the case that $\theta < \text{Minimum}[Y_1, Y_2, Y_3, Y_4, \ldots, Y_n]$.

Any of the other answers result in a likelihood that may be 0.

Answer D

16. The density function of the mixed distribution is $f(x) = p\left(\frac{1}{100} e^{-x / 100}\right) + (1 - p)\left(\frac{1}{10,000} e^{-x / 10,000}\right)$.

The likelihood for the given observations is

$$
\begin{array}{l}
L = f (1 0 0) f (2 0 0 0) = \left[ p \left(\frac {1}{1 0 0} e ^ {- 1 0 0 / 1 0 0}\right) + (1 - p) \left(\frac {1}{1 0 , 0 0 0} e ^ {- 1 0 0 / 1 0, 0 0 0}\right) \right] \\
\times \left[ p \left(\frac {1}{1 0 0} e ^ {- 2 0 0 0 / 1 0 0}\right) + (1 - p) \left(\frac {1}{1 0 , 0 0 0} e ^ {- 2 0 0 0 / 1 0, 0 0 0}\right) \right] \\
= \left[ \frac {p}{1 0 0} e ^ {- 1} + \frac {1 - p}{1 0 , 0 0 0} e ^ {-. 0 1} \right] \times \left[ \frac {p}{1 0 0} e ^ {- 2 0} + \frac {1 - p}{1 0 , 0 0 0} e ^ {-. 2} \right]
\end{array}
$$

Answer C

17. The log of the pdf is $\ln f(x) = \ln (\theta + 1) + \theta \ln x$, and the derivative with respect to $\theta$ is $\frac{d}{d\theta} \ln f(x) = \frac{1}{\theta + 1} + \ln x$. The derivative with respect to $\theta$ of the loglikelihood function is the sum over the $x_i$ 's of $\frac{d}{d\theta} \ln f(x_i)$. This is $\frac{d}{d\theta} \ln L = \Sigma \left[ \frac{1}{\theta + 1} + \ln x_i \right]$.

Setting this equal to 0 and solving for $\theta$ results in the mle of $\theta$,

$$
\widetilde {\theta} = - \frac {n}{\sum \ln x _ {i}} - 1 = - \frac {5}{\ln . 9 2 + \ln . 7 9 + \ln . 9 0 + \ln . 6 5 + \ln . 8 6} - 1 = 3. 9 7.
$$

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 353 -->

Section 21 Maximum Likelihood Estimation Based On Complete Data

18. The log of the density function is $\ln f(x) = \ln (p + 1) + p\ln (x)$.

The loglikelihood function is the sum of the log-densities,

$$
\ell (p) = 3 \ln (p + 1) + p [ \ln (.74) + \ln (.81) + \ln (.95) ].
$$

Then $\frac{d}{dp}\ell(p) = \frac{3}{p+1} + [\ln(.74) + \ln(.81) + \ln(.95)] = 0$ results in the mle $\hat{p} = 4.33$.

Answer D

19. Suppose that $p$ is the probability of winning an individual bet. This is a binomial success probability. When the number of trials of binomial distribution is given, say $m$, the maximum likelihood estimate of the binomial parameter $p$ is the same as the moment estimator of $p$, which is the proportion of successes in the $m$ trials. In this example $m = 60$, since Mr. Jones places 60 bets in total (20 visits to the race track, 3 bets on each visit). Mr. Jones wins 13 of the bets (he won one bet on 7 visits, and 2 bets on 3 visits, for a total of $7(1) + 3(2) = 13$). The mle of $p$ is $\frac{13}{60}$.

Answer A

20. The mle of $\lambda$ for the Poisson is $\bar{\lambda} = \bar{x} = 2$ in this case.

The likelihood function is $L(\lambda) = \prod_{i=1}^{n} \left( e^{-\lambda} \times \frac{\lambda^{x_n}}{x_n!} \right) = e^{-n\lambda} \times \frac{\lambda^{\sum x_i}}{\prod_{i=1}^{n} x_i!}$.

The loglikelihood function is $\ell (\lambda) = \ln L(\lambda) = -n\lambda +(\ln \lambda)(\Sigma x_i) - \sum \ln (x_i!)$.

In this case, we have $n = 10$ and

$$
\ell (\bar {\lambda}) = \ell (2) = - 10 (2) + (\ln 2) (1 + 1 + \dots + 5) - [ \ln 1! + \ln 1! + \dots + \ln 5! ] = - 15.9.
$$

Answer D

21. $L(\theta) = f(x_{1} \times \theta) \times f(x_{2} \times \theta) = \frac{2}{\theta^{2}} (\theta - .5) \times \frac{2}{\theta^{2}} (\theta - .9) = \frac{4}{\theta^{3}} (\theta - .5)(\theta - .9)$

$$
\log L (\theta) = \log 4 - 4 \log \theta + \log (\theta - .5) + \log \langle \theta - .9 \rangle
$$

$$
\frac {d}{d \theta} \log L (\theta) = - \frac {4}{\theta} + \frac {1}{\theta - .5} + \frac {1}{\theta - .9} = 0 \rightarrow \frac {- 4 (\theta - .5) (\theta - .9) + \theta (\theta - .9) + \theta (\theta - .5)}{\theta (\theta - .9) (\theta - .5)} = 0
$$

The numerator becomes $-2\theta^2 + 4.2\theta - 1.8 = 0$, which has roots $\theta = .6, 1.5$.

Since the distribution of $X$ requires that $0 < x < \theta$, the value of $\theta = .6$ is inconsistent with the data point $x = .90$. Thus the mle of $\theta$ is 1.5.

Answer D

22. The distribution of the random variable $N$ is given by

$$
P [ N = k ] = (1 - p)^{k - 1} \times p \quad (k - 1 \text{ failures followed by a success}).
$$

The likelihood function (i.e., probability) that $N$ trials are required to obtain the first success is therefore $(1 - p)^{N - 1} \times p$.

The maximum likelihood estimator for $p$ is the value of $p$ which maximizes $(1 - p)^{N - 1} \times p$ (given $N$).

Thus, if $\frac{d}{dp} (1 - p)^{N - 1} \times p = (1 - p)^{N - 1} - (N - 1) \times (1 - p)^{N - 2} \times p = 0$, then $p = \frac{1}{N}$.

The second derivative test may be used to show that this value of $p$ maximizes $(1 - p)^{N - 1} \times p$.

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
