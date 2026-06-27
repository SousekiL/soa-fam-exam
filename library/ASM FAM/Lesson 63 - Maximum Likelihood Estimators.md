<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 63 Maximum Likelihood Estimators -->



<!-- page 1203 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 63

## Maximum Likelihood Estimators

**Reading:** *Loss Models* Fifth Edition 11.2–11.4

On released exams from long ago, there were 2–3 maximum likelihood questions per exam.¹ But on the current syllabus for FAM, maximum likelihood has a small weight. Based on the syllabus weight, there will be 0.85–2.55 maximum likelihood questions on an exam.²

In **maximum likelihood estimation**, we maximize the probability or likelihood of observing whatever we observed. The **likelihood** of a point (as in individual data) is the density function (or the probability function if the model is discrete), while the likelihood of an interval (as in grouped data) is the probability of data being in the interval, which can be expressed as a difference of cdf’s. If all observations are independent (as they usually are in exam questions), the likelihood $L$ is the product of the likelihoods of the individual observations. To maximize, we log $L$, since this makes it easier to work with the function, arriving at the **loglikelihood** $l$. We differentiate $l$ with respect to each parameter, getting a vector of partial derivatives. Set these equal to zero and solve.

Here is an example of this algorithm:

**EXAMPLE 63A** [4B-S92:27] (2 points) The random variable $X$ has the density function with parameter $\beta$ given by

$$
f(x; \beta) = \frac{1}{\beta^2} x e^{-0.5(x/\beta)^2}, \quad x > 0, \beta > 0,
$$

where $\mathbf{E}[X] = \frac{\beta}{2}\sqrt{2\pi}$ and the variance of $X$ is $2\beta^2 - \frac{\pi}{2}\beta^2$.

You are given the following observations of $X$: 4.9, 1.8, 3.4, 6.9, 4.0.

Determine the maximum likelihood estimator of $\beta$.

(A) Less than 3.00
(B) At least 3.00, but less than 3.15
(C) At least 3.15, but less than 3.30
(D) At least 3.30, but less than 3.45
(E) At least 3.45

**SOLUTION:** The given density function is that of a Weibull, but with a different parametrization from that in the *Loss Models* appendix: $\tau = 2$, $\beta = \frac{0}{\sqrt{2}}$. $\mathbf{E}[X]$ is unnecessary for this question, but was needed for a companion question. As mentioned there, $\operatorname{Var}(X)$ was provided only to confuse you.

Let $x_i, i = 1, \ldots, 5$, be the 5 observations of $X$. If we knew the parameter $\beta$, then the probability of each $x_i$ would be the density function $f(x \mid \beta) = \frac{1}{\beta^2} x e^{-0.5(x/\beta)^2}$. The probability of all five observations would be the product of this expression over all five $x_i$'s, or

$$
L(\beta) = \frac{1}{\beta^{10}} \left( \prod_{i=1}^{5} x_i \right) e^{-\frac{1}{2\beta^2} \sum_{i=1}^{5} x_i^2}
$$

$L(\beta)$ is called the likelihood function. The maximum likelihood method maximizes this expression over $\beta$. To make the maximization easier, we log both sides; this has no effect on maximization. $\ln L(\beta)$ is called the loglikelihood function and is denoted by $l(\beta)$.

$$
l(\beta) = -10 \ln \beta + \ln \prod_{i=1}^{5} x_i - \frac{1}{2\beta^2} \sum_{i=1}^{5} x_i^2.
$$

¹That’s why there are so many questions from old exams in the exercise list!

²A fractional question would combine two topics, like calculate the maximum likelihood estimate and use it to calculate VaR.



<!-- page 1204 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

This is maximized by differentiating with respect to  $\beta$ .

$$
\begin{array}{l} \frac {\mathrm {d} l}{\mathrm {d} \beta} = \frac {- 1 0}{\beta} + \frac {1}{\beta^ {3}} \sum_ {i = 1} ^ {5} x _ {i} ^ {2} = 0 \\ - 1 0 \beta^ {2} + \sum_ {i = 1} ^ {5} x _ {i} ^ {2} = 0 \\ \end{array}
$$

$$
\beta = \sqrt {\frac {\sum_ {i = 1} ^ {5} x _ {i} ^ {2}}{1 0}} = \boxed {3. 2 0 0 3} \quad (\mathbf {C})
$$

Let's go over the steps of fitting the parameters  $\theta$  to observations using maximum likelihood.

1. Write down a formula for the likelihood of the observations in terms of  $\theta$ . Generally this will be the probability or the density of the observations.
2. Log the formula.
3. Maximize the formula. Usually this means differentiating the formula and setting the derivative equal to zero.

Although most practical examples require a numerical algorithm to maximize  $l$ , there are an ample number of cases that can be done directly, making this estimator a good candidate for exam questions.

Here are potential pitfalls of maximum likelihood.

1. There is no guarantee that the likelihood can be maximized—it may go to infinity.
2. There may be more than one maximum.
3. There may be local maxima in addition to the global maximum; these must be avoided.
4. It may not be possible to find the maximum by setting the partial derivatives to zero; a numerical algorithm may be necessary.

Let's now carry out the maximum likelihood calculation for many different types of data.

# 63.1 Individual data

If the data are being fit to a discrete distribution, the likelihood of an observation is its probability.

EXAMPLE 63B Data are being fit to a distribution with the following probability function:

|  n | Probability of n  |
| --- | --- |
|  0 | θ  |
|  1 | 0.9 - θ  |
|  2 | 0.1  |

The only possible values for the distribution are 0, 1, and 2, and  $0 \leq \theta \leq 0.9$ .

You have the following data

|  Value | Number of observations  |
| --- | --- |
|  0 | 15  |
|  1 | 35  |
|  2 | 10  |

Fit the value  $\theta$  using maximum likelihood.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1205 -->

63.2. GROUPED DATA
1183

SOLUTION: The probability of fifteen 0's given $\theta$ is $\theta^{15}$, so $\theta^{15}$ is the likelihood of fifteen 0's. Similarly, $(0.9 - \theta)^{35}$ is the likelihood of thirty-five 1's, and $(0.1)^{10}$ is the likelihood of ten 2's. Multiplying them together, we get the likelihood function

$$
L(\theta) = \theta^{15}(0.9 - \theta)^{35}(0.1)^{10}
$$

Technically, since the order of the observations wasn't specified, this should be multiplied by a trinomial coefficient for all possible orders, namely $60! / (15!35!10!)$. So the real likelihood is

$$
L(\theta) = \frac{60!}{15!35!10!} \theta^{15}(0.9 - \theta)^{35}(0.1)^{10}
$$

However, the only time we will need to be so precise is when doing likelihood ratio tests. If we just want to maximize, positive multiplicative constants do not affect the maximum and may always be dropped. In fact, we'll even drop $(0.1)^{10}$ and write

$$
L(\theta) = \theta^{15}(0.9 - \theta)^{35}
$$

Notice that anything not a function of the parameters, including functions of the observations, is a constant and may be dropped.

Let's finish up the problem. Logging

$$
l(\theta) = 15 \ln \theta + 35 \ln (0.9 - \theta)
$$

Differentiating

$$
\begin{array}{l}
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{15}{\theta} - \frac{35}{0.9 - \theta} = 0 \\
\frac{15}{\theta} = \frac{35}{0.9 - \theta} \\
13.5 - 15\theta = 35\theta \\
\theta = \frac{13.5}{50} = \boxed{0.27} \\
\end{array}
$$

If the data are being fit to a continuous distribution, the probability density function of the data is the likelihood. Example 63A is an example of this.

As mentioned in Example 63B, when setting up the likelihood function, we can ignore positive multiplicative constants (and certainly additive constants). Multiplying by a positive constant does not affect the point at which the function reaches the maximum. Anything not involving the parameters being estimated is a constant, even if it involves the observations. In Example 63A, we could have ignored $\prod_{i=1}^{5} x_i$ and written the likelihood function as

$$
L(\beta) = \frac{1}{\beta^{10}} e^{-0.5 \sum_{i=1}^{5} x_i^2 / \beta^2}
$$

## 63.2 Grouped data

For grouped data, the likelihood that an observation is in the interval $(c_{j-1}, c_j]$ is $F(c_j) - F(c_{j-1})$. When fitting a continuous distribution, the same is true regardless of whether the interval is closed ($[c_{j-1}, c_j]$), semi-closed, or open ($[c_{j-1}, c_j]$).

EXAMPLE 63C You are given the following data for claim sizes:

|  Claim size | Number of claims  |
| --- | --- |
|  Under 1000 | 10  |
|  [1000, 2000) | 5  |
|  2000 and up | 3  |

The data are fit to an exponential distribution using maximum likelihood.

Determine the fitted mean.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1206 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

SOLUTION: The likelihood of an observation under 1000 given $\theta$ of the exponential is

$$
F(1000) = 1 - e^{-1000/\theta}.
$$

The likelihood of an observation between 1000 and 2000 is

$$
F(2000) - F(1000) = e^{-1000/\theta} - e^{-2000/\theta}
$$

The likelihood of an observation greater than 2000 is

$$
1 - F(2000) = e^{-2000/\theta}
$$

Thus the likelihood of the data is

$$
\begin{array}{l}
L(\theta) = \left(1 - e^{-1000/\theta}\right)^{10} \left(e^{-1000/\theta} - e^{-2000/\theta}\right)^{5} \left(e^{-2000/\theta}\right)^{3} \\
= \left(1 - e^{-1000/\theta}\right)^{15} \left(e^{-1000/\theta}\right)^{11}
\end{array}
$$

We can let $x = e^{-1000/\theta}$, since if we maximize for $x$, we maximize for $\theta$. This will make differentiation easier. So

$$
\begin{array}{l}
L(x) = (1 - x)^{15}x^{11} \\
l(x) = 15\ln(1 - x) + 11\ln x \\
\frac{\mathrm{d}l}{\mathrm{d}x} = -\frac{15}{1 - x} + \frac{11}{x} = 0 \\
15x = 11 - 11x \\
x = \frac{11}{26} \\
e^{-1000/\theta} = \frac{11}{26} \\
\theta = -\frac{1000}{\ln(11/26)} = \boxed{1162.52}
\end{array}
$$

63.3 Censoring

For censored data, the likelihood function is the probability of being in the range of possible values for the censored variable. For example, if you are given that the observation is greater than $u$, the likelihood of that observation is $1 - F(u)$.

EXAMPLE 63D All numbers in this example are expressed in thousands.

An auto liability coverage has a policy limit of 100. Claim sizes observed are

20 45 50 80 100

where the claim at 100 was for exactly 100. In addition, there are 2 claims above the limit.

The data are fitted to an exponential distribution using maximum likelihood.

Determine the mean of the fitted distribution.

SOLUTION: Later on we will learn a shortcut for this problem.

The likelihood of the 5 claims $x_1$ through $x_5$ is $f(x_i; \theta) = \frac{e^{-x_i/\theta}}{\theta}$. The likelihood of the 2 claims at the limit is $1 - F(100) = e^{-100/\theta}$. So the likelihood of the data is

$$
L(\theta) = \frac{e^{(-20-45-50-80-100-100-100)/\theta}}{\theta^5} = \frac{e^{-495/\theta}}{\theta^3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1207 -->

63.4. TRUNCATION
1185

Then logging and differentiating

$$
l(\theta) = -\frac{495}{\theta} - 5 \ln \theta
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{495}{\theta^2} - \frac{5}{\theta} = 0
$$

$$
\theta = \frac{495}{5} = \boxed{99}
$$

If data are left censored, that is, you know an observation is below $d$ but you don't know its exact value, then the likelihood is $F(d)$.

![img-0.jpeg](_assets/Lesson 63 - Maximum Likelihood Estimators/p1207-i0-img-0.jpeg)

Quiz 63-1 An auto collision coverage has a deductible of 100. All losses, including those below the deductible, are reported. Loss sizes observed (including the deductible) are

120  150  270  625  1000

In addition, there were 3 losses below the deductible.

The data are fitted to an inverse exponential distribution using maximum likelihood.

Determine the median of the fitted distribution.

# 63.4 Truncation

For truncated data, the observation is conditional on being outside the truncated range.

If data are left truncated at $d$, such as for a policy with a deductible of $d$, so that you only see the observation $x$ if it is greater than $d$, the likelihood of $x$ is

$$
\frac{f(x)}{\Pr(X > d)} = \frac{f(x)}{1 - F(d)}
$$

For the more rare case of right truncated data—you do not see an observation $x$ unless it is less than or equal to $u$—the likelihood of $x$ is

$$
\frac{f(x)}{\Pr(X \leq u)} = \frac{f(x)}{F(u)}
$$

EXAMPLE 63E An auto collision coverage has a deductible of 500. Claim sizes observed are

600  800  1000  1600  3000

The data are fitted to an exponential distribution using maximum likelihood.

Determine the mean of the fitted distribution.

SOLUTION: Later on we will learn a shortcut for this problem.

The likelihood of each observation $x_i$ is

$$
\frac{f(x_i)}{1 - F(500)} = \frac{e^{-x_i / \theta}}{\theta e^{-500 / \theta}} = \frac{e^{(500 - x_i) / \theta}}{\theta}
$$

The likelihood function of the data is

$$
L(\theta) = \frac{e^{(2500 - 600 - 800 - 1000 - 1600 - 3000) / \theta}}{\theta^5} = \frac{e^{-4500 / \theta}}{\theta^5}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1208 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

Table 63.1: Likelihood Formulas

|  Discrete distribution, individual data | px  |
| --- | --- |
|  Continuous distribution, individual data | f(x)  |
|  Grouped data | F(cj) - F(cj-1)  |
|  Individual data censored from above at u | 1 - F(u) for censored observations  |
|  Individual data censored from below at d | F(d) for censored observations  |
|  Individual data truncated from above at u | f(x)/F(u)  |
|  Individual data truncated from below at d | f(x)/1 - F(d)  |

Logging and differentiating,

$$
l (\theta) = - \frac {4 5 0 0}{\theta} - 5 \ln \theta
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {4 5 0 0}{\theta^ {2}} - \frac {5}{\theta} = 0
$$

$$
\theta = \frac {4 5 0 0}{5} = \boxed {9 0 0}
$$

Note that 900 is the mean of the ground up distribution, the distribution ignoring the deductible. For the memoryless exponential, it is also the mean of the payments distribution, but this would not be true for another distribution.

If we wanted to fit the payments distribution, we would first subtract the deductible 500 from each claim size before fitting.

# 63.5 Combination of censoring and truncation

These concepts can be combined; data that are both left truncated and right censored would have likelihood  $\frac{S(u)}{S(d)}$ . Grouped data that are between  $d$  and  $c_{j}$  in the presence of truncation at  $d$  has likelihood  $\frac{F(c_j) - F(d)}{1 - F(d)}$ .

EXAMPLE 63F An insurance coverage has an ordinary deductible of 1,000, a maximum covered loss of 50,000, and  $90\%$  coinsurance. There are 20 payments  $x_{i}, i = 1,\ldots,20$  of amounts less than 44,100 and 5 payments of 44,100.

Write the likelihood function for the ground-up distribution.

SOLUTION: To translate payments into losses, we divide by 0.9 and then add back the 1,000 deductible, the reverse order of application. In other words, if  $Y^{P}$  is the payment variable and  $X$  is the loss variable,  $Y^{P} = 0.9(X - 1000)$ , so  $X = Y^{P} / 0.9 + 1000$ .

The five censored observations have likelihood  $1 - F(50,000)$ . The truncation at 1000 makes the probability of observation  $1 - F(1000)$ . The likelihood is therefore:

$$
L (\theta) = \frac {\left(\prod_ {i = 1} ^ {2 0} f \left(x _ {i} / 0 . 9 + 1 0 0 0\right)\right) \left(1 - F (5 0 , 0 0 0)\right) ^ {5}}{\left(1 - F (1 0 0 0)\right) ^ {2 5}}
$$

Table 63.1 summarizes likelihood formulas for the uncombined cases.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1209 -->

EXERCISES FOR LESSON 63
1187

# Exercises

63.1. [C-S07:1] For a dental policy, you are given:

i) Ground-up losses follow an exponential distribution with mean $\theta$.
ii) Losses under 50 are not reported to the insurer.
iii) For each loss over 50, there is a deductible of 50 and a policy limit of 350.
iv) A random sample of five claim payments for this policy is:

50  150  200  350+  350+

where + indicates that the original loss exceeds 400.

Determine the likelihood function $L(\theta)$.

(A) $\frac{1}{\theta^5} e^{-1100 / \theta}$

(B) $\frac{1}{\theta^5} e^{-1300 / \theta}$

(C) $\frac{1}{\theta^5} e^{-1350 / \theta}$

(D) $\frac{1}{\theta^3} e^{-1100 / \theta}$

(E) $\frac{1}{\theta^3} e^{-1350 / \theta}$

63.2. The following claim experience is observed:

|  Claim Size | Number of Claims  |
| --- | --- |
|  0–1000 | 20  |
|  1000–2000 | 10  |
|  2000– ∞ | 5  |

You fit an exponential to the claim size distribution using maximum likelihood.

Determine the estimate of mean claim size.

63.3. [4B-F95:16] (2 points) You are given the following:

- Six losses have been recorded in thousands of dollars and are grouped as follows:

|  Interval | Number of Losses  |
| --- | --- |
|  (0,2) | 2  |
|  [2,5) | 4  |
|  [5,∞) | 0  |

- The random variable $X$ underlying the losses, in thousands, has the density function

$$
f (x) = \lambda e ^ {- \lambda x}, \quad x > 0, \lambda > 0.
$$

Which of the following functions must be maximized to find the maximum likelihood estimate of $\lambda$?

(A) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4$
(B) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (e^{-5\lambda})^6$
(C) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (1 - e^{-5\lambda})^6$
(D) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (e^{-5\lambda})^{-6}$
(E) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (1 - e^{-5\lambda})^{-6}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1210 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.4. [4B-S95:15] (2 points) You are given the following:

i) Six observed losses have been recorded in thousands of dollars and are grouped as follows:

|  Interval | Number of Losses  |
| --- | --- |
|  [0,2) | 2  |
|  [2,5) | 4  |

ii) There is no record of the number of losses at or above 5000.
iii) The random variable underlying the observed losses, in thousands, has the density function

$$
f(x) = \lambda e^{-\lambda x}, \quad x > 0, \lambda > 0.
$$

Which of the following functions must be maximized to find the maximum likelihood estimate of $\lambda$?

(A) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4$
(B) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (e^{-5\lambda})^6$
(C) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (1 - e^{-5\lambda})^6$
(D) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (e^{-5\lambda})^{-6}$
(E) $(1 - e^{-2\lambda})^2 (e^{-2\lambda} - e^{-5\lambda})^4 (1 - e^{-5\lambda})^{-6}$

63.5. [1999 C4 Sample:37] Twenty widgets are tested until they fail. The failure times are distributed as follows:

|  Interval | Number Failing  |
| --- | --- |
|  (0, 1] | 2  |
|  (1, 2] | 3  |
|  (2, 3] | 8  |
|  (3, 4] | 6  |
|  (4, 5] | 1  |
|  (5, ∞) | 0  |

The exponential survival function $S(t) = \exp(-\lambda t)$ is used to model this process.

Determine the maximum likelihood estimate of $\lambda$.

63.6. [4-F02:23, FAM-S Sample Question #9] You are given:

i) Losses follow an exponential distribution with mean $\theta$.
ii) A random sample of 20 losses is distributed as follows:

|  Loss Range | Frequency  |
| --- | --- |
|  [0, 1000] | 7  |
|  (1000, 2000] | 6  |
|  (2000, ∞) | 7  |

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 1950
(B) At least 1950, but less than 2100
(C) At least 2100, but less than 2250
(D) At least 2250, but less than 2400
(E) At least 2400

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1211 -->

EXERCISES FOR LESSON 63
1189

63.7. [C-F06:33, FAM-S Sample Question #56] For a group of policies, you are given:

i) Losses follow the distribution function

$$
F(x) = 1 - \frac{\theta}{x}, \quad \theta < x < \infty
$$

ii) A sample of 20 losses resulted in the following:

|  Interval | Number of Losses  |
| --- | --- |
|  x ≤ 10 | 9  |
|  10 < x ≤ 25 | 6  |
|  x > 25 | 5  |

Calculate the maximum likelihood estimate of $\theta$.

(A) 5.00
(B) 5.50
(C) 5.75
(D) 6.00
(E) 6.25

63.8. You are given the following losses:

1000  1200  1600  2100  2200  2400

You fit an inverse exponential to the loss distribution using maximum likelihood.

Determine the resulting estimate of the probability of a loss below 1000.

63.9. [C-F06:5] You have observed the following three loss amounts:

186  91  66

Seven other amounts are known to be less than or equal to 60. Losses follow an inverse exponential with distribution function

$$
F(x) = e^{-\theta/x}, \quad x > 0
$$

Calculate the maximum likelihood estimate of the population mode.

(A) Less than 11
(B) At least 11, but less than 16
(C) At least 16, but less than 21
(D) At least 21, but less than 26
(E) At least 26

63.10. [CAS3-F06:2] Call center response times are described by the cumulative distribution function $F(x) = x^{\theta + 1}$, where $0 \leq x \leq 1$ and $\theta > -1$.

A random sample of response times is as follows:

0.56  0.83  0.74  0.68  0.75

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 1.4
(B) At least 1.4, but less than 1.6
(C) At least 1.6, but less than 1.8
(D) At least 1.8, but less than 2.0
(E) At least 2.0

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 1212 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.11. [4B-S91:36] (2 points) Given the cumulative distribution function $F(x) = x^{p}$, for $0 \leq x \leq 1$, and a sample of $n$ observations, $x_{1}, x_{2}, \ldots, x_{n}$, what is the maximum likelihood estimator of $p$?

(A) $\frac{-n}{\sum_{i=1}^{n} \ln(x_i)}$

(B) $\frac{n}{\sum_{i=1}^{n} \ln(x_i)}$

(C) $\left(\prod_{i=1}^{n} x_i\right)^{\frac{1}{n}}$

(D) $\frac{\sum_{i=1}^{n} \ln(x_i)}{n}$

(E) $\frac{\sum_{i=1}^{n} x_i}{n}$

63.12. [4B-F95:4] (3 points) You are given the following:

- The random variable $X$ has the density function $f(x) = \frac{2}{\theta^2} (\theta - x), 0 < x < \theta$.
- A random sample of two observations of $X$ yields the values 0.50 and 0.90.

Determine $\hat{\theta}$, the maximum likelihood estimate of $\theta$.

(A) Less than 0.45
(B) At least 0.45, but less than 0.95
(C) At least 0.95, but less than 1.45
(D) At least 1.45, but less than 1.95
(E) At least 1.95

63.13. [4B-F96:5] (3 points) You are given the following:

- The random variable $X$ has the density function

$$
f(x) = \frac{\beta}{\sqrt{2\pi x^3}} e^{-\beta^2 / 2x}, \quad 0 < x < \infty, \beta > 0.
$$

- A random sample of three observations of $X$ yields the values 100, 150, and 200.

Determine $\hat{\beta}$, the maximum likelihood estimate of $\beta$.

(A) Less than 11.5
(B) At least 11.5, but less than 12.0
(C) At least 12.0, but less than 12.5
(D) At least 12.5, but less than 13.0
(E) At least 13.0

63.14. [4B-F97:6] (2 points) You are given the following:

- The random variable $X$ has one of the following three density functions:

$$
f_1(x) = 1, \quad 0 < x < 1
$$

$$
f_2(x) = 2x, \quad 0 < x < 1
$$

$$
f_3(x) = 3x^2, \quad 0 < x < 1
$$

- A random sample of two observations of $X$ yields the values 0.50 and 0.60.

Using the likelihood function, rank the three density functions from most likely to least likely based on the two observations.

(A) $f_1(x), f_2(x), f_3(x)$
(B) $f_1(x), f_3(x), f_2(x)$
(C) $f_2(x), f_1(x), f_3(x)$
(D) $f_2(x), f_3(x), f_1(x)$
(E) $f_3(x), f_2(x), f_1(x)$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1213 -->

EXERCISES FOR LESSON 63
1191

63.15. [4B-S98:27][4B-F98:10] (2 points) You are given the following:

- A portfolio contains two types of policies.
- Type Y policies have no deductible and a policy limit of $k$.
- Type Z have a deductible of $k$ and no policy limit.
- A total of 50 losses that are less than $k$ have been recorded on Type Y policies, $y_{1}, y_{2}, \ldots, y_{50}$.
- A total of 75 losses that exceed $k$ have been recorded on Type Y policies.
- Losses that are less than $k$ are not recorded on Type Z policies.
- A total of 75 losses that exceed $k$ have been recorded on Type Z policies, $z_{1}, z_{2}, \ldots, z_{75}$.
- The random variable $X$ underlying the losses on both types of policies has the density function $f(x; \theta)$ and the cumulative distribution function $F(x; \theta)$.

Which of the following functions must be maximized to find the maximum likelihood estimator of $\theta$?

(A) $\left(\prod_{i=1}^{50} f(y_i; \theta)\right)\left(\prod_{j=1}^{75} f(z_j; \theta)\right)$
(B) $\left(\prod_{i=1}^{50} f(y_i; \theta)\right)\left(\prod_{j=1}^{75} f(z_j; \theta)\right)\left(1 - F(k; \theta)\right)^{75}$
(C) $\frac{\left(\prod_{i=1}^{50} f(y_i; \theta)\right)\left(\prod_{j=1}^{75} f(z_j; \theta)\right)}{\left(1 - F(k; \theta)\right)^{75}}$
(D) $\frac{\left(\prod_{i=1}^{50} f(y_i; \theta)\right)\left(\prod_{j=1}^{75} f(z_j; \theta)\right)\left(1 - F(k; \theta)\right)^{75}}{F(k; \theta)^{75}}$
(E) $\frac{\left(\prod_{i=1}^{50} f(y_i; \theta)\right)\left(\prod_{j=1}^{75} f(z_j; \theta)\right)\left(F(k; \theta)\right)^{75}}{\left(1 - F(k; \theta)\right)^{75}}$

63.16. [4B-F99:22] (2 points) You are given the following:

- The random variable $X$ has the density function

$$
f(x) = w f_1(x) + (1 - w) f_2(x), \quad 0 < x < \infty, 0 \leq w \leq 1
$$

- A single observation of the random variable $X$ yields the value 1.
- $\int_0^\infty x f_1(x) \, \mathrm{d}x = 1$
- $\int_0^\infty x f_2(x) \, \mathrm{d}x = 2$
- $f_2(1) = 2f_1(1) \neq 0$

Determine the maximum likelihood estimate of $w$.

(A) 0
(B) $1/3$
(C) $1/2$
(D) $2/3$
(E) 1

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1214 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.17. [4B-S99:25] (2 points) You are given the following:

- Losses have been truncated from below at $k_{1}$ and from above at $k_{2}$.
- The random variable $X$ underlying the losses has the density function $f(x; \theta)$ and the cumulative distribution function $F(x; \theta)$.

Which of the following is the form of the function that must be maximized to find the maximum likelihood estimate of $\theta$?

(A) $\prod f(x_{i};\theta)$
(B) $\prod \frac{f(x_i;\theta)\cdot F(k_2;\theta)}{1 - F(k_1;\theta)}$
(C) $\prod \frac{f(x_i;\theta)\cdot(1 - F(k_2;\theta))}{1 - F(k_1;\theta)}$
(D) $\prod \frac{f(x_i;\theta)}{(1 - F(k_1;\theta))\cdot F(k_2;\theta)}$
(E) $\prod \frac{f(x_i;\theta)}{F(k_2;\theta) - F(k_1;\theta)}$

63.18. [4B-F99:6] (2 points) You are given the following:

- The random variable $X$ underlying the losses has the density function $f(x; \theta)$ and the cumulative distribution function $F(x; \theta)$.
- All loss amounts for losses below $k_{1}$ and above $k_{2}$ are available. However, information on the number of losses between $k_{1}$ and $k_{2}$ and the amounts of these losses have been misplaced.

What is the likelihood function of $\theta$?

(A) $\prod f(x_{i};\theta)$
(B) $\prod \frac{f(x_i;\theta)}{F(k_1;\theta)\cdot(1 - F(k_2;\theta))}$
(C) $\prod \frac{f(x_i;\theta)}{(1 - F(k_1;\theta))\cdot F(k_2;\theta)}$
(D) $\prod \frac{f(x_i;\theta)}{F(k_2;\theta) - F(k_1;\theta)}$
(E) $\prod \frac{f(x_i;\theta)}{1 + F(k_1;\theta) - F(k_2;\theta)}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1215 -->

EXERCISES FOR LESSON 63
1193

63.19. [4B-F96:19] (2 points) You are given the following:

- Three losses have been recorded as follows:
200, 300, 500

- Losses below 100 have not been recorded.
- The random variable $X$ underlying the losses has the density function $f(x; \theta)$ and the cumulative distributive function $F(x; \theta)$.

Which of the following functions must be maximized to find the maximum likelihood estimate of $\theta$?

(A) $f(200; \theta)f(300; \theta)f(500; \theta)$
(B) $\frac{f(200; \theta)f(300; \theta)f(500; \theta)}{f(100; \theta)^3}$
(C) $\frac{f(200; \theta)f(300; \theta)f(500; \theta)}{\left(1 - f(100; \theta)\right)^3}$
(D) $\frac{f(200; \theta)f(300; \theta)f(500; \theta)}{F(100; \theta)^3}$
(E) $\frac{f(200; \theta)f(300; \theta)f(500; \theta)}{\left(1 - F(100; \theta)\right)^3}$

63.20. [160-82-96:13] You are given:

i) Ten lives are subject to the survival function

$$
S(t) = \left(1 - \frac{t}{k}\right)^{1/2}, \quad 0 \leq t \leq k.
$$

ii) The first two deaths in the sample occurred at time $t = 10$.
iii) The study ends at time $t = 10$.

Calculate the maximum likelihood estimate of $k$.

(A) 25.0
(B) 25.7
(C) 26.4
(D) 27.1
(E) 27.8

63.21. [1999 C4 Sample:18] A group consisting of ten independent lives has a health policy with an ordinary deductible of 250, coinsurance of $80\%$, and a limit of 1,000 (before application of the deductible and coinsurance). In the past year, the following individual payments were made to members of the group:

40
120
160
280
600 (loss in excess of maximum)
600 (loss in excess of maximum)

Determine the likelihood function for estimating parameters of the ground-up loss distribution using $f(x)$ to represent the probability density function and $F(x)$ to represent the cumulative distribution function.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1216 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.22. [C-F05:6, FAM-S Sample Question #52] The random variable X has survival function:

$$
S _ {X} (x) = \frac {\theta^ {4}}{(\theta^ {2} + x ^ {2}) ^ {2}}
$$

Two values of  $X$  are observed to be 2 and 4. One other value exceeds 4.

Calculate the maximum likelihood estimate of  $\theta$ .

(A) Less than 4.0
(B) At least 4.0, but less than 5.5
(C) At least 5.5, but less than 5.0
(D) At least 5.0, but less than 5.5
(E) At least 5.5

63.23. [4-F00:6] You have observed the following claim severities:

11.0 15.2 18.0 21.0 25.8

You fit the following probability density function to the data:

$$
f (x) = \frac {1}{\sqrt {2 \pi x}} \exp \left(- \frac {1}{2 x} (x - \mu) ^ {2}\right), \qquad x > 0, \mu > 0
$$

Determine the maximum likelihood estimate of  $\mu$ .

(A) Less than 17
(B) At least 17, but less than 18
(C) At least 18, but less than 19
(D) At least 19, but less than 20
(E) At least 20

63.24. [4-F01:40, FAM-S Sample Question #13] Losses come from a mixture of an exponential distribution with mean 100 with probability  $p$  and an exponential distribution with mean 10,000 with probability  $1 - p$ .

Losses of 100 and 2000 are observed.

Determine the likelihood function of  $p$ .

(A)  $\left(\frac{pe^{-1}}{100} \cdot \frac{(1 - p)e^{-0.01}}{10,000}\right)\left(\frac{pe^{-20}}{100} \cdot \frac{(1 - p)e^{-0.2}}{10,000}\right)$
(B)  $\left(\frac{pe^{-1}}{100} \cdot \frac{(1 - p)e^{-0.01}}{10,000}\right) + \left(\frac{pe^{-20}}{100} \cdot \frac{(1 - p)e^{-0.2}}{10,000}\right)$
(C)  $\left(\frac{pe^{-1}}{100} +\frac{(1 - p)e^{-0.01}}{10,000}\right)\left(\frac{pe^{-20}}{100} +\frac{(1 - p)e^{-0.2}}{10,000}\right)$
(D)  $\left(\frac{pe^{-1}}{100} +\frac{(1 - p)e^{-0.01}}{10,000}\right) + \left(\frac{pe^{-20}}{100} +\frac{(1 - p)e^{-0.2}}{10,000}\right)$
(E)  $p\cdot \left(\frac{e^{-1}}{100}\cdot \frac{e^{-0.01}}{10,000}\right) + (1 - p)\cdot \left(\frac{e^{-20}}{100}\cdot \frac{e^{-0.2}}{10,000}\right)$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1217 -->

EXERCISES FOR LESSON 63
1195

63.25. [4-F02:40] You are given the following information about a group of policies:

|  Claim Payment | Policy Limit  |
| --- | --- |
|  5 | 50  |
|  15 | 50  |
|  60 | 100  |
|  100 | 100  |
|  500 | 500  |
|  500 | 1000  |

Determine the likelihood function.

(A)  $f(50)f(50)f(100)f(100)f(500)f(1000)$
(B)  $f(50)f(50)f(100)f(100)f(500)f(1000) / (1 - F(1000))$
(C)  $f(5)f(15)f(60)f(100)f(500)f(500)$
(D)  $f(5)f(15)f(60)f(100)f(500)f(500) / (1 - F(1000))$
(E)  $f(5)f(15)f(60)(1 - F(100))(1 - F(500))f(500)$

63.26. [4-F04:6, FAM-S Sample Question #37] You are given the following three observations:

0.74  0.81  0.95

You fit a distribution with the following density function to the data:

$$
f (x) = (p + 1) x ^ {p}, \quad 0 <   x <   1, p > - 1
$$

Determine the maximum likelihood estimate of  $p$ .

(A) 4.0
(B) 4.1
(C) 4.2
(D) 4.3
(E) 4.4

63.27. For an insurance coverage, your department only handles claims below 10,000. Among these claims, you observe six claims for 800, 1000, 2000, 2500, 4000, and 5000. In addition, there are 4 claims for amounts below 500, whose exact amounts are unknown.

You fit these claims to an inverse exponential distribution using maximum likelihood.

Determine the resulting estimate of the median of the underlying ground-up loss distribution.

63.28. You are given the following sample:

5, 12, 20, 34, 39

You fit these to a shifted exponential distribution of the form

$$
f (x) = \frac {e ^ {- (x - d) / \theta}}{\theta}, \quad x > d
$$

using maximum likelihood.

Let  $X$  be the underlying random variable.

Determine the fitted value of  $\operatorname{Pr}(X > 10)$ .

(A) 0.63
(B) 0.67
(C) 0.71
(D) 0.75
(E) 0.79

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1218 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.29. Insurance covers 2 groups. Losses for the first group follow a two-parameter Pareto distribution with parameters $\theta = 1000$ and $\alpha$. Losses for the second group follow a single-parameter Pareto distribution with the same two parameters.

You observe the following losses for the first group:

700, 1000, 1500

and the following losses for the second group:

1200, 1700, 4000

The parameter $\alpha$ is fitted using maximum likelihood.

Determine $\alpha$.

(A) 1.08

(B) 1.42

(C) 1.78

(D) 2.25

(E) 2.79

63.30. In a mortality study, deaths occur at the following times:

2 3 8 11 13

Survival time is fitted to a mixture of a uniform distribution on $[0, 10]$ with weight $w$ and a uniform distribution on $[10, 15]$ with weight $1 - w$, using maximum likelihood.

Determine the fitted mean.

(A) 6.0

(B) 7.5

(C) 8.0

(D) 8.4

(E) 8.75

63.31. Loss sizes for Group I follow an exponential distribution with mean $\theta$. Loss sizes for Group II follow a two-parameter Pareto distribution with parameters $\alpha = 3$ and $\theta$. The parameter $\theta$ is the same for both groups.

You have the following observations from Group I:

234, 302, 355

and the following observation from Group II:

260

Determine the $\theta$ that maximizes the likelihood of this sample.

(A) 244

(B) 299

(C) 377

(D) 409

(E) 464

63.32. For an insurance coverage, claim size has the following probability density function:

$$
f(x) = 30 \left(\frac{x}{\theta}\right)^3 \left(\frac{\theta - x}{\theta}\right)^2 \frac{1}{x} \quad 0 < x < \theta
$$

On three claims experienced, claims sizes are 90, 90, and 20.

You are to estimate $\theta$ using maximum likelihood.

Determine the estimate for $\theta$.

(A) 22.8

(B) 66.7

(C) 111.8

(D) 131.7

(E) 136.7

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1219 -->

EXERCISES FOR LESSON 63
1197

63.33. For an insurance coverage, the number of claims per year follows a Poisson distribution with mean $\theta$. The size of each claim follows an exponential distribution with mean $1000\theta$. Claim count and size are independent given $\theta$.

You are examining one year of experience for four randomly selected policyholders, whose claims are as follows:

- Policyholder #1: 2000, 4000, 4000, 7000
- Policyholder #2: 4000
- Policyholder #3: 2000, 3000
- Policyholder #4: 1000, 4000, 5000

You use maximum likelihood to estimate $\theta$.

Determine the variance of aggregate losses based on the fitted distribution.

- (A) Less than 48,000,000
- (B) At least 48,000,000, but less than 50,000,000
- (C) At least 50,000,000, but less than 52,000,000
- (D) At least 52,000,000, but less than 54,000,000
- (E) At least 54,000,000

63.34. For an insurance coverage with policy limit 100, there are five observed losses of sizes 30, 50, 60, 70, and 100. In addition, there are three losses for amounts above 100.

Loss sizes are fitted to a Pareto distribution with parameters $\theta = 50$ and $\alpha$.

Calculate the maximum likelihood estimate of $\alpha$.

(A) 0.55
(B) 0.58
(C) 0.61
(D) 0.66
(E) 0.69

63.35. You are given the following density function. For the random variable $X$:

$$
f(x) = \frac{\ln x}{\theta^2 x^{1 + 1/\theta}} \quad x > 0
$$

You are given the following observations:

$$
2,000, \quad 5,000, \quad 8,000, \quad 25,000
$$

You estimate the parameter $\theta$ using maximum likelihood.

Determine $\theta$.

(A) 4.4
(B) 6.6
(C) 8.8
(D) 13.2
(E) 17.6

63.36. The hazard rate function for survival time $X$ is

$$
h(x) =
\begin{cases}
\theta &amp; x < 10 \\
0.1\theta x &amp; x \geq 10
\end{cases}
$$

From a group of 10 insured lives, you are given the following observations of death time $X$:

$$
\begin{array}{cccc}
5 &amp; 10 &amp; 20 &amp; 30
\end{array}
$$

The other 6 lives survive to time 50 and are not observed after that time.

Determine the maximum likelihood estimate of $h(35)$.

(A) 0.015
(B) 0.016
(C) 0.017
(D) 0.018
(E) 0.019

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1220 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.37. You are given:

i) For an insurance coverage with a policy limit of 10, there are two classes of insureds, A and B.
ii) Loss sizes from class A follow an exponential distribution with mean $\mu$.
iii) Loss sizes from class B follow a Pareto distribution with parameters $\alpha = 4$ and $\theta$.
iv) Mean loss size before application of the policy limit is the same for both classes.
v) You have observed the following six losses from class A:
1, 2, 4, 7, and two losses at the limit (10)
vi) You have observed one loss of size 3 from class B.

Estimate mean loss size using maximum likelihood.

(A) 7.33
(B) 7.68
(C) 8.40
(D) 8.82
(E) 9.05

# Solutions

63.1. An exponential has no memory, so the conditional density of $f(x - 50|X > 50)$ has the same form as $f(x)$, $(1 / \theta)e^{-(x - 50) / \theta}$, and the conditional cumulative distribution $F(x - 50|X > 50)$ has the same form as $F(x)$, $e^{-(x - 50) / \theta}$. We are given the payoffs, $x - 50$. The product of three densities for the first 3 payments and two distributions for the last 2 payments is

$$
\left(\frac {1}{\theta^ {3}}\right) e ^ {- 5 0 / \theta} e ^ {- 1 5 0 / \theta} e ^ {- 2 0 0 / \theta} e ^ {- 3 5 0 / \theta} e ^ {- 3 5 0 / \theta}
$$

and $50 + 150 + 200 + 350 + 350 = 1100$, making the product $\frac{1}{\theta^3} e^{-1100 / \theta}$. (D)

63.2.

$$
\begin{array}{l}
L (\theta) = \left(1 - e ^ {- 1 0 0 0 / \theta}\right) ^ {2 0} \left(e ^ {- 1 0 0 0 / \theta} - e ^ {- 2 0 0 0 / \theta}\right) ^ {1 0} \left(e ^ {- 2 0 0 0 / \theta}\right) ^ {5} \\
= \left(1 - e ^ {- 1 0 0 0 / \theta}\right) ^ {2 0} \left(1 - e ^ {- 1 0 0 0 / \theta}\right) ^ {1 0} \left(e ^ {- 1 0 0 0 / \theta}\right) ^ {1 0} \left(e ^ {- 2 0 0 0 / \theta}\right) ^ {5} \\
= \left(1 - e ^ {- 1 0 0 0 / \theta}\right) ^ {3 0} e ^ {- 2 0 0 0 0 / \theta} \\
\end{array}
$$

$$
\begin{array}{l}
l (\theta) = 3 0 \ln \left(1 - e ^ {- 1 0 0 0 / \theta}\right) - \frac {2 0 0 0 0}{\theta} \\
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {- 3 0 e ^ {- 1 0 0 0 / \theta}}{1 - e ^ {- 1 0 0 0 / \theta}} \left(\frac {1 0 0 0}{\theta^ {2}}\right) + \frac {2 0 0 0 0}{\theta^ {2}} = 0 \\
3 0 0 0 0 e ^ {- 1 0 0 0 / \theta} = 2 0 0 0 0 - 2 0 0 0 0 e ^ {- 1 0 0 0 / \theta} \\
e ^ {- 1 0 0 0 / \theta} = 0. 4 \\
\theta = \boxed {1 0 9 1. 3 6} \\
\end{array}
$$

63.3. The random variable has an exponential distribution, which however is parameterized differently from the Loss Models appendix. $F(x) = 1 - e^{-\lambda x}$ (which you can get by integrating the density function on $x$). The likelihood of the observations in the interval $(0,2)$ is

$$
F (2) - F (0) = F (2) = 1 - e ^ {- 2 \lambda},
$$

and there are two of these so we square this. The likelihood of the observations in the interval [2, 5) is

$$
F (5) - F (2) = e ^ {- 2 \lambda} - e ^ {- 5 \lambda},
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1221 -->

EXERCISE SOLUTIONS FOR LESSON 63
1199

and there are four of these so we raise this to the fourth power. We're done, since there are no observations above 5. (A) As an additional exercise, you can try to figure out under what conditions the other choices would be correct. Choice (B) is correct if there are 6 observations in $[5,\infty)$. Choice (C) is correct in the obscure case where you have an additional 6 observations in the interval $(0,5)$ but don't know which subinterval $((0,2),[2,5))$ they are in. Choice (E) is correct if the data is truncated from above (not censored) at 5, since then the observations are conditional on them being below 5. I can't figure out any case where you'd want to use (D).

63.4. Here, losses are truncated (not censored) at 5000; there is no record of the number of losses above 5000, whereas in a censoring situation there would be a record of the number of losses, although not the amounts. Therefore, the likelihood function for each observation must be divided by $F(5)$, which is $1 - e^{-5\lambda}$, making the answer (E). See the solution to exercise 63.3 for a discussion of when each of the other choices would be correct.

63.5. This parametrization of the exponential is different from the one in the Loss Models Appendix.

The likelihood for the 2 in $(0,1]$ is $\left(1 - e^{-\lambda}\right)^{2}$. To simplify matters, let $x = e^{-\lambda}$; then the likelihood is $(1 - x)^{2}$. Continuing:

|  Interval | Likelihood  |
| --- | --- |
|  (0,1] | (1-x)^{2}  |
|  (1,2] | $\left(x - x^{2}\right)^{3} = x^{3}(1 - x)^{3}$  |
|  (2,3] | $\left(x^{2} - x^{3}\right)^{8} = x^{16}(1 - x)^{8}$  |
|  (3,4] | $x^{18}(1 - x)^{6}$  |
|  (4,5] | $x^{4}(1 - x)$  |

Multiplying the likelihoods, we have

$$
L(x) = (1 - x)^{20} x^{41}
$$

$$
l(x) = 20 \ln(1 - x) + 41 \ln x
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}x} = \frac{-20}{1 - x} + \frac{41}{x} = 0
$$

$$
\frac{20}{1 - x} = \frac{41}{x}
$$

$$
41 - 41x = 20x
$$

$$
x = \frac{41}{61}
$$

$$
e^{-\lambda} = \frac{41}{61}
$$

$$
\hat{\lambda} = -\ln \frac{41}{61} = \boxed{0.3973}
$$

After working out many examples, you will know that whenever the likelihood function is $L(\theta) = \theta^a (1 - \theta)^b$, the maximum is $\theta = a / (a + b)$, and you won't need to do the manipulation above.

63.6. The likelihood for the range $[0, 1000]$ is

$$
\Pr(X \leq 1000) = 1 - e^{-1000/\theta}
$$

The likelihood for the range $(1000, 2000]$ is

$$
\Pr(1000 < X \leq 2000) = e^{-1000/\theta} - e^{-2000/\theta} = (1 - e^{-1000/\theta})(e^{-1000/\theta})
$$

The likelihood for the range $(2000, \infty)$ is

$$
\Pr(X > 2000) = e^{-2000/\theta}
$$

Multiplying these together, raised to the $7^{\text{th}}$, $6^{\text{th}}$, and $7^{\text{th}}$ powers respectively, we get

$$
L(\theta) = (e^{-20000/\theta})(1 - e^{-1000/\theta})^{13}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1222 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

You can certainly use this to complete the exercise, but to make the differentiation less messy, let's substitute $u = e^{-1000 / \theta}$, and maximize for $u$:

$$
L (u) = u ^ {2 0} (1 - u) ^ {1 3}
$$

Based on the comment at the end of the previous exercise, we already know that $u = 20 / 33$ maximizes $L(u)$, but if you prefer to do the work:

$$
l (u) = 2 0 \ln u + 1 3 \ln (1 - u)
$$

$$
\begin{array}{l} \frac {\mathrm {d} l}{\mathrm {d} u} = \frac {2 0}{u} - \frac {1 3}{1 - u} = 0 \\ 2 0 - 2 0 u - 1 3 u = 0 \\ u = \frac {2 0}{3 3} \\ \end{array}
$$

Then $e^{-1000 / \theta} = \frac{20}{33}$, so $\hat{\theta} = \frac{-1000}{\ln(20 / 33)} = \boxed{1996.90}$. (B)

63.7. The likelihoods of the 3 intervals are

- For $x \leq 10, 1 - \frac{\theta}{10} = \frac{10 - \theta}{10}$
- For $10 < x \leq 24$, $\frac{\theta}{10} - \frac{\theta}{25} = c_1\theta$
- For $x > 25$, $\frac{\theta}{25}$

where $c_{1}$ is a constant. We can drop all constants when maximizing likelihood, so we end up with $(10 - \theta)^{9}\theta^{11}$ as the likelihood function. You may already recognize this as a beta distribution with $\theta = 10$, $a = 12$, $b = 10$, and mode $10\left(\frac{11}{11 + 9}\right) = \boxed{5.50}$ (we just did this in exercise 63.5!), but if not:

$$
\begin{array}{l} L (\theta) = (1 0 - \theta) ^ {9} \theta^ {1 1} \\ l (\theta) = 9 \ln (1 0 - \theta) + 1 1 \ln \theta \\ \frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {9}{1 0 - \theta} + \frac {1 1}{\theta} = 0 \\ 9 \theta = 1 1 (1 0 - \theta) \\ \theta = \frac {1 1 0}{2 0} = \boxed {5. 5 0} \quad (\mathbf {B}) \\ \end{array}
$$

63.8. For an inverse exponential, the density function is

$$
f (x) = \frac {\theta e ^ {- \theta / x}}{x ^ {2}}.
$$

When we multiply this over all observations $x_{i}$, we have

$$
\begin{array}{l} L (\theta) = \left(\frac {1}{\prod x _ {i} ^ {2}}\right) \theta^ {n} \prod e ^ {- \theta / x _ {i}} \\ l (\theta) = \ln \left(\frac {1}{\prod x _ {i} ^ {2}}\right) + n \ln \theta - \theta \sum \frac {1}{x _ {i}} \\ \frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {n}{\theta} - \sum \frac {1}{x _ {i}} = 0 \\ \theta = \frac {n}{\sum \frac {1}{x _ {i}}} \\ \end{array}
$$

For the given losses

$$
\begin{array}{l} \theta = \frac {6}{\frac {1}{1 0 0 0} + \frac {1}{1 2 0 0} + \frac {1}{1 6 0 0} + \frac {1}{2 1 0 0} + \frac {1}{2 2 0 0} + \frac {1}{2 4 0 0}} = 1 5 7 6. 5 7 \\ \Pr (X < 1 0 0 0) = F (1 0 0 0) = e ^ {- 1 5 7 6. 5 7 / 1 0 0 0} = \boxed {0. 2 0 6 7} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1223 -->

EXERCISE SOLUTIONS FOR LESSON 63
1201

63.9. This problem features left censoring, demonstrating that left censoring (and right truncation) questions may be asked; they are only off the syllabus as far as estimation with Kaplan-Meier or Nelson-Åalen.

For an inverse exponential, the density is $\frac{\partial e^{-\theta / x}}{x^2}$, but $x^2$ is a constant we can ignore. So the likelihood of the given experience is $e^{-\theta /x}$ for each value censored or not, times $\theta$ for uncensored values.

$$
L (\theta) = \theta^ {3} e ^ {- \theta (\sum \frac {x}{\theta_ {i}})}
$$

Let $K = \sum \frac{1}{x_i}$

$$
l (\theta) = 3 \ln \theta - \theta K
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {3}{\theta} - K = 0
$$

$$
\theta = \frac {3}{K}
$$

$$
K = \frac {1}{186} + \frac {1}{91} + \frac {1}{66} + \frac {7}{60} = 0.148184
$$

$$
\theta = \frac {3}{0.148184} = 20.2452
$$

The mode is $\theta /2 = 10.13$. (A)

63.10. The likelihood function is

$$
f (x; \theta) = (\theta + 1) x ^ {\theta}
$$

$$
L (\theta) = (\theta + 1) ^ {5} \prod_ {1} ^ {5} x _ {i} ^ {\theta}
$$

$$
l (\theta) = 5 \ln (\theta + 1) + \theta \ln \prod x _ {i}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {5}{\theta + 1} + \ln \prod x _ {i} = 0
$$

$$
\theta = - \frac {5}{\ln \prod x _ {i}} - 1 = 1.8726 \tag {D}
$$

63.11. The first thing you have to do is differentiate $F$ with respect to $x$ to obtain the density function:

$$
f (x) = p x ^ {p - 1}.
$$

Then you calculate the likelihood function.

$$
L (p) = \prod p x _ {i} ^ {p - 1}
$$

$$
l (p) = n \ln p + (p - 1) \sum \ln x _ {i}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} p} = \frac {n}{p} + \sum \ln x _ {i} = 0
$$

$$
p = \boxed {- n} \boxed {\sum \ln x _ {i}} \tag {A}
$$

63.12. Notice that $\theta > 0.9$, or else the likelihood is 0.

$$
L (\theta) = \frac {4}{\theta^ {4}} (\theta - 0.5) (\theta - 0.9) \quad (\text{and} \ \theta > 0.9)
$$

$$
l (\theta) = - 4 \ln \theta + \ln (\theta - 0.5) + \ln (\theta - 0.9)
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {4}{\theta} + \frac {1}{\theta - 0.5} + \frac {1}{\theta - 0.9} = 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1224 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

$$
\begin{array}{l}
-4(\theta - 0.5)(\theta - 0.9) + \theta(\theta - 0.9) + \theta(\theta - 0.5) = 0 \\
(-4\theta^2 + 5.6\theta - 1.8) + (\theta^2 - 0.9\theta) + (\theta^2 - 0.5\theta) = 0 \\
-2\theta^2 + 4.2\theta - 1.8 = 0 \\
\hat{\theta} = \frac{-4.2 \pm \sqrt{4.2^2 - 14.4}}{-4} = \boxed{1.5}, 0.6 \quad \text{(D)}
\end{array}
$$

Don't you love the way the ranges allow you to answer 0.6, even though with $\theta \leq 0.9$ the likelihood of 0.9 is zero?

63.13. We will drop the constant $1 / \sqrt{2\pi x^3}$ in setting up the likelihood function.

$$
\begin{array}{l}
L(\beta) = \beta^3 e^{-\frac{\beta^2}{2} \sum \frac{1}{x_i}} \quad \text{(ignoring constants)} \\
l(\beta) = 3 \ln \beta - \frac{\beta^2}{2} \sum \frac{1}{x_i} \\
\frac{\mathrm{d}l}{\mathrm{d}\beta} = \frac{3}{\beta} - \beta \sum \frac{1}{x_i} = 0 \\
3 = \beta^2 \sum \frac{1}{x_i} \\
\hat{\beta} = \sqrt{\frac{3}{\sum \frac{1}{x_i}}} = \boxed{11.7670} \quad \text{(B)}
\end{array}
$$

63.14. All you have to do is calculate, for each $i$ from 1 to 3, $L_i = \prod_{j=1}^{2} f_i(x_j)$ with $x_1 = 0.50$ and $x_2 = 0.60$. With $f_1$, likelihood $L_i$ is 1. With $f_2$, likelihood $L_i$ is $4(0.5)(0.6) = 1.2$. With $f_3$, likelihood $L_i$ is $9(0.25)(0.36) = 0.81$. The order is $\boxed{f_2, f_1, f_3}$. (C)

63.15. For Type Y policies, losses are censored at $k$. Therefore

- the likelihood of a loss $y_i$ less than $k$ is $f(y_i; \theta)$.
- the likelihood of a loss that exceeds $k$ is $1 - F(k; \theta)$

For Type Z policies, losses are truncated at $k$. Therefore

- the likelihood of a loss $z_j$ that is recorded (not truncated) is $\frac{f(z_j; \theta)}{1 - F(k; \theta)}$.

Censoring on 75 Type Y policy losses places $\left(1 - F(k; \theta)\right)^{75}$ in the numerator. Truncation on Type Z policy losses places exactly the same term in the denominator. The two cancel, leaving the expression in (A).

63.16. Since there's only one observation, the likelihood function is the density. Maximize $L(w) = w(f_1(1) - f_2(1)) + f_2(1)$, or $-wf_1(1) + f_2(1)$ (using the last bullet, $f_2(1) = 2f_1(1)$). The smaller $w$, the larger $L(w)$, but $w$ is not supposed to be less than 0. So $w = \boxed{0}$. (A)

63.17. With truncation from above at $k_2$ and below at $k_1$, each observation must be divided by the probability that the observation is in the range $[k_1, k_2]$. For continuous $F$ (which we assume for loss distributions unless told otherwise), $\operatorname{Pr}(k_1 \leq X \leq k_2) = F(k_2; \theta) - F(k_1; \theta)$, making the answer (E).

63.18. An interesting variant of the preceding problem. Now the truncation is in the middle. The principle is the same as before; divide by the probability of being in the untruncated range. The probability that a loss is less than $k_1$ is $F(k_1; \theta)$ and the probability that a loss is greater than $k_2$ is $1 - F(k_2; \theta)$, and the two are mutually exclusive, so the probability of either one or the other is $F(k_1; \theta) + 1 - F(k_2; \theta)$. So the answer is (E).

63.19. Since each loss is truncated at 100, the likelihood of each loss is $\frac{f(x_i; \theta)}{1 - F(100; \theta)}$. Multiply three of these together for each of the three $x_i'$s: 200, 300, and 500. (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1225 -->

EXERCISE SOLUTIONS FOR LESSON 63
1203

63.20. The first two deaths at time 10 are observations, for which the likelihood is the probability density function. The other 8 lives survive and are censored observations, so the likelihood for them is the survival function. So we need

$$
L(k) = f(10; k)^2 S(10; k)^8
$$

We differentiate to obtain the probability density function, the likelihood of the first 2 deaths.

$$
f(t; k) = \frac{1}{2} \left(1 - \frac{t}{k}\right)^{-1/2} \frac{1}{k}
$$

$$
f(10; k) = \frac{1}{2} \left(1 - \frac{10}{k}\right)^{-1/2} \frac{1}{k}
$$

We square this and multiply by $S(10; k)$ for the eight survivors. We'll drop the constant $\frac{1}{2}$ in the density function.

$$
L(k) = \left(1 - \frac{10}{k}\right)^4 \frac{1}{k^2} \left(1 - \frac{10}{k}\right)^{-1}
$$

$$
\begin{aligned}
l(k) &amp;= 3 \ln \left(1 - \frac{10}{k}\right) - 2 \ln k \\
&amp;= 3 \ln \left(\frac{k - 10}{k}\right) - 2 \ln k \\
&amp;= 3 \ln (k - 10) - 3 \ln k - 2 \ln k = 3 \ln (k - 10) - 5 \ln k
\end{aligned}
$$

$$
\frac{dl}{dk} = \frac{3}{k - 10} - \frac{5}{k} = 0
$$

$$
3k - 5k + 50 = 0
$$

$$
k = \boxed{25} \quad (\mathbf{A})
$$

63.21. For the payments for losses below the limit, $x_i = 40, 120, 160, 280$, the underlying losses are $y_i = \frac{x_i}{0.8} + 250$, or 300, 400, 450, and 600, and the likelihood is the conditional density conditioned on being above 250, or

$$
\frac{f(y_i)}{1 - F(250)}
$$

For payments at the limit, the likelihood is the probability of a loss above 1000, given that a loss is above 250, or

$$
\frac{1 - F(1000)}{1 - F(250)}
$$

The answer is the product of the 6 likelihoods, or

$$
f(300) f(400) f(450) f(600) \left(1 - F(1000)\right)^2 \left(1 - F(250)\right)^6
$$

63.22. The density function is negative the derivative of the survival function, so

$$
f_X(x) = - \frac{\mathrm{d}S(x)}{\mathrm{d}x} = \frac{4x \theta^4}{(\theta^2 + x^2)^3}
$$

Going straight to the loglikelihood, the loglikelihood function is $\ln f(2) + \ln f(4) + \ln S(4)$. Let's ignore the constants $4x_i$.

$$
l(\theta) = 12 \ln \theta - 3 \ln (\theta^2 + 4) - 5 \ln (\theta^2 + 16)
$$

To make the differentiation more pleasant, set $u = \theta^2$

$$
l(u) = 6 \ln u - 3 \ln (u + 4) - 5 \ln (u + 16)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}u} = \frac{6}{u} - \frac{3}{u + 4} - \frac{5}{u + 16} = 0
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1226 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

$$
\begin{array}{l}
(6 u^{2} + 120 u + 384) - (3 u^{2} + 48 u) - (5 u^{2} + 20 u) = 0 \\
-2 u^{2} - 52 u + 384 = 0 \\
u^{2} - 26 u - 192 = 0 \\
u = 32 \\
\theta = \sqrt{32} = \boxed{5.6569} \quad \text{(E)}
\end{array}
$$

63.23. $\frac{1}{\sqrt{2\pi}x}$ is a multiplicative constant which may be ignored. Then the likelihood of the 5 observations is exp of something, so let's log it immediately. Let $x_{i}$ be the 5 observations.

$$
\begin{array}{l}
l(\mu) = - \sum \frac{1}{2 x_{i}} (x_{i} - \mu)^{2} \\
\frac{\mathrm{d}l}{\mathrm{d}\mu} = \sum \frac{x_{i} - \mu}{x_{i}} \\
= \sum \frac{x_{i}}{x_{i}} - \sum \frac{\mu}{x_{i}} \\
= 5 - \mu \sum \frac{1}{x_{i}} = 0 \\
\mu = \frac{5}{\sum \frac{1}{x_{i}}} = \frac{5}{0.298633} = \boxed{16.743} \quad \text{(A)}
\end{array}
$$

The estimator is the harmonic mean.

63.24. The density of a mixture is the mixture of the densities, or

$$
f(x) = p \frac{e^{-x/100}}{100} + (1 - p) \frac{e^{-x/10,000}}{10,000}
$$

The likelihood function is a product of $f(100)$ and $f(2000)$. Hence the answer must be (C).

63.25. A policy limit is right censoring, so the two limited policies would have likelihoods $1 - F(x)$ for $x$ the limit. The other policies have exact data, so their likelihoods are $f(x)$. This means that (E) is correct.

63.26. Although it is not essential for solving the problem, note that the distribution is a beta, which is often the case when it is defined over a finite interval.

$$
\begin{array}{l}
L(p) = (p + 1)^{3} \left((0.74)(0.81)(0.95)\right)^{p} \\
l(p) = 3 \ln(p + 1) + p \ln \left((0.74)(0.81)(0.95)\right) = 3 \ln(p + 1) + p (-0.563119) \\
\frac{\mathrm{d}l}{\mathrm{d}p} = \frac{3}{p + 1} - 0.563119 = 0 \\
p + 1 = \frac{3}{0.563119} = 5.32747 \\
p = \boxed{4.32747} \quad \text{(D)}
\end{array}
$$

63.27. Here we have truncation from above and censoring from below. The inverse exponential has density function

$$
f(x) = \frac{\theta e^{-\theta/x}}{x^{2}}
$$

and distribution function

$$
F(x) = e^{-\theta/x}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1227 -->

EXERCISE SOLUTIONS FOR LESSON 63
1205

The likelihood of the six claims $x_{i}$ is

$$
\frac {f (x _ {i} ; \theta)}{F (1 0 , 0 0 0 ; \theta)} = \frac {\theta e ^ {- \theta / x _ {i}}}{(x _ {i} ^ {2}) (e ^ {- \theta / 1 0 , 0 0 0})}
$$

and the likelihood of the claims below 500 is

$$
\frac {F (5 0 0 ; \theta)}{F (1 0 , 0 0 0 ; \theta)} = \frac {e ^ {- \theta / 5 0 0}}{e ^ {- \theta / 1 0 , 0 0 0}}.
$$

As usual, we ignore the multiplicative constant $\frac{1}{11x_i^2}$.

$$
L (\theta) = \frac {\left(\theta^ {6} e ^ {- \theta \sum \frac {1}{x _ {i}}}\right) \left(e ^ {- \theta / 5 0 0}\right) ^ {4}}{\left(e ^ {- \theta / 1 0 , 0 0 0}\right) ^ {1 0}} = \frac {\theta^ {6} e ^ {- 0 . 0 0 3 6 \theta} e ^ {- \theta / 1 2 5}}{e ^ {- \theta / 1 0 0 0}}
$$

$$
l (\theta) = 6 \ln \theta + \theta (- 0. 0 0 3 6 - 0. 0 0 8 + 0. 0 0 1) = 6 \ln \theta - 0. 0 1 0 6 \theta
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {6}{\theta} - 0. 0 1 0 6 = 0
$$

$$
\theta = \frac {6}{0 . 0 1 0 6} = 5 6 6. 0 3 7 7
$$

The median is $x$ such that $F(x; \theta) = e^{-\theta / x} = \frac{1}{2}$, or $-\frac{\theta}{x} = -\ln 2$ or $x = \frac{\theta}{\ln 2}$, so the answer is $\frac{566.0377}{0.6931} = 816.62$.

63.28. The loglikelihood function is

$$
l (\theta , d) = - 5 \ln \theta - \sum_ {i = 1} ^ {5} \frac {x _ {i} - d}{\theta} \quad d \leq \min  x _ {i}
$$

Differentiating with respect to $d$, we have

$$
\frac {\partial l}{\partial d} = \frac {5}{\theta}
$$

which is always positive, so the loglikelihood is maximized when $d$ is made as large as possible, namely $\hat{d} = \min x_{i}$. In our case, $\hat{d} = 5$. Differentiating with respect to $\theta$,

$$
\frac {\partial l}{\partial \theta} = - \frac {5}{\theta} + \sum_ {i = 1} ^ {5} \frac {x _ {i} - d}{\theta^ {2}} = 0
$$

$$
\hat {\theta} = \sum_ {i = 1} ^ {5} \frac {x _ {i} - d}{5}
$$

Substituting the $x_{i}$'s and $d = 5$, we get $\hat{\theta} = (0 + 7 + 15 + 29 + 34) / 5 = 17$. Then

$$
\widehat {\operatorname* {P r}} (X > 1 0) = e ^ {- (1 0 - 5) / 1 7} = \boxed {0. 7 4 5 2} \quad (\mathbf {D})
$$

63.29. The likelihood function for the first group is

$$
\frac {\alpha^ {3} (1 0 0 0 ^ {3 \alpha})}{\left((1 7 0 0) (2 0 0 0) (2 5 0 0)\right) ^ {\alpha + 1}}
$$

The likelihood function for the second group is

$$
\frac {\alpha^ {3} (1 0 0 0 ^ {3 \alpha})}{\left((1 2 0 0) (1 7 0 0) (4 0 0 0)\right) ^ {\alpha + 1}}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1228 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

Multiply these together and log to obtain the loglikelihood function.

$$
l (\alpha) = 6 \ln \alpha + 6 \alpha \ln 1000 - (\alpha + 1) \ln (1700 \cdot 2000 \cdot 2500 \cdot 1200 \cdot 1700 \cdot 4000)
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \alpha} = \frac {6}{\alpha} + 6 \ln 1000 - \ln (1700 \cdot 2000 \cdot 2500 \cdot 1200 \cdot 1700 \cdot 4000)
$$

$$
\hat {\alpha} = \frac {6}{4.23931} = \boxed{1.4153} \quad (\mathbf{B})
$$

63.30. Since there are 3 observations below 10 with likelihood $\frac{w}{10}$ and 2 observations above 10 with likelihood $\frac{1 - w}{5}$,

$$
L (w) = \left(\frac {w}{10}\right) ^ {3} \left(\frac {1 - w}{5}\right) ^ {2}
$$

$$
l (w) = 3 \ln w + 2 \ln (1 - w) + \text{constant}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} w} = \frac {3}{w} - \frac {2}{1 - w} = 0
$$

$$
3 (1 - w) = 2 w
$$

$$
5 w = 3
$$

$$
w = 0.6
$$

Then the mean is 0.6 times the mean of [0, 10] which is 5, plus 0.4 times the mean of [10, 15] which is 12.5, or

$$
0.6(5) + 0.4(12.5) = \boxed{8} \quad (\mathbf{C})
$$

63.31. The likelihood function for Group I is

$$
\frac {e ^ {- (234 + 302 + 355) / \theta}}{\theta^ {3}}
$$

and for Group II,

$$
\frac {3 \theta^ {3}}{(\theta + 260) ^ {4}}
$$

Multiplying these together and logging,

$$
l (\theta) = - 3 \ln \theta - \frac {891}{\theta} + 3 \ln \theta - 4 \ln (\theta + 260) + \text{constant}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {891}{\theta^ {2}} - \frac {4}{\theta + 260}
$$

Multiplying out by $\theta^2 (\theta + 260)$:

$$
891 \theta + 231,660 - 4 \theta^2 = 0
$$

$$
\hat {\theta} = \frac {891 + \sqrt {4,500,441}}{8} = \boxed{376.553} \quad (\mathbf{C})
$$

63.32. The density is beta, but this does not help solve the problem.

The likelihood function is (ignoring the constants $x_{i}$ and 30)

$$
L (\theta) = \frac {\prod (\theta - x _ {i}) ^ {2}}{\theta^ {5}} = \frac {1}{\theta^ {15}} (\theta - 90) ^ {4} (\theta - 20) ^ {2}
$$

$$
l (\theta) = - 15 \ln \theta + 4 \ln (\theta - 90) + 2 \ln (\theta - 20)
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {- 15}{\theta} + \frac {4}{\theta - 90} + \frac {2}{\theta - 20} = 0
$$

$$
\left(- 15 \theta^ {2} + 1650 \theta - 27,000\right) + \left(4 \theta^ {2} - 80 \theta\right) + \left(2 \theta^ {2} - 180 \theta\right) = 0
$$

$$
9 \theta^ {2} - 1390 \theta + 27,000 = 0
$$

$$
\theta = \frac {1390 \pm \sqrt {1390^ {2} - 4(9)(27,000)}}{18} = \boxed{131.66} \text{ or } 22.786 \quad (\mathbf{D})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1229 -->

EXERCISE SOLUTIONS FOR LESSON 63
1207

The other possibility for $\theta$, 22.786, is rejected since there would be no likelihood of the observation 90 (the density function is zero for observations not less than $\theta$).

63.33. The likelihood function is the product of

$$
e^{-\theta} \frac{\theta^{n_i}}{n_i!}
$$

for the number of claims $n_i$ for the 4 individuals, times the product of

$$
\frac{1}{1000\theta} e^{-x_i / 1000\theta}
$$

for each of the 10 claim sizes $x_i$. These get multiplied together to form the likelihood function. We have

$$
\sum n_i = 4 + 1 + 2 + 3 = 10
$$

and

$$
\sum \frac{x_i}{1000\theta} = \frac{2000 + 4000 + 4000 + 7000 + 4000 + 2000 + 3000 + 1000 + 4000 + 5000}{1000\theta} = \frac{36}{\theta}
$$

If we ignore the constants, the likelihood function is:

$$
L(\theta) = e^{-4\theta} \theta^{10} \frac{1}{\theta^{10}} e^{-36/\theta}
$$

$$
l(\theta) = -4\theta - \frac{36}{\theta}
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = -4 + \frac{36}{\theta^2} = 0
$$

$$
\theta = 3
$$

To complete the answer to the question, use equation (58.2), or better, since number of claims is Poisson, equation (58.4). Let $S$ be aggregate losses. Using either formula, we obtain $\mathrm{Var}(S) = 3(2(3000^2)) = 54,000,000$ for the fitted distribution. (E)

63.34. The important point is that the observed claim of 100 is not censored, and therefore its likelihood is its density function rather than its distribution function.

For the five observed claims $x_i$, the likelihood is proportional to

$$
f(x_i) \sim \frac{\alpha 50^{\alpha}}{(50 + x_i)^{\alpha}}
$$

where as usual the $+1$ in the exponent of the denominator $(\alpha + 1)$ can be dropped since doing so multiplies by a constant. For the three claims above 100, the likelihood is

$$
S(x_i) = \frac{50^{\alpha}}{150^{\alpha}}
$$

We compute $(150^3) \prod_{i=1}^{5} (50 + x_i) = 5.346 \times 10^{16}$. Then

$$
L(\alpha) = \frac{\alpha^5 50^{8\alpha}}{(5.346 \times 10^{16})^{\alpha}}
$$

$$
l(\alpha) = 5 \ln \alpha + \alpha (8 \ln 50 - \ln 5.346 \times 10^{16})
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{5}{\alpha} + 8(3.9120) - 38.5177 = 0
$$

$$
\alpha = \frac{5}{38.5177 - 8(3.9120)} = 0.6924 \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1230 -->

63. MAXIMUM LIKELIHOOD ESTIMATORS

63.35.

$$
\ln f (x) = \ln (\ln x) - 2 \ln \theta - \left(1 + \frac {1}{\theta}\right) \ln x
$$

$$
l (\theta) \sim - 2 n \ln \theta - \left(1 + \frac {1}{\theta}\right) \sum \ln x _ {i}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {2 n}{\theta} + \frac {\sum \ln x _ {i}}{\theta^ {2}} = 0
$$

$$
\hat {\theta} = \frac {\sum \ln x _ {i}}{2 n} = \boxed {4. 4 0 4 0} \quad (\mathbf {A})
$$

63.36. To derive the likelihood function, we need the density and survival functions, which we'll derive from the hazard rate function. For $x \leq 10$, the hazard rate is constant, so the distribution is exponential with the reciprocal of the hazard rate as mean, so

$$
f (x) = \theta e ^ {- \theta x} \quad \theta \leq 1 0
$$

For $x > 10$

$$
H (x) = H (1 0) + \int_ {1 0} ^ {x} h (u) d u = 1 0 \theta + 0. 0 5 \theta \left(x ^ {2} - 1 0 ^ {2}\right)
$$

$$
S (x) = e ^ {- 1 0 \theta - 0. 0 5 \theta x ^ {2} + 5 \theta} = e ^ {- 5 \theta - 0. 0 5 \theta x ^ {2}}
$$

$$
f (x) = S (x) h (x) = 0. 1 \theta x e ^ {- 5 \theta - 0. 0 5 \theta x ^ {2}}
$$

The likelihood function, omitting multiplicative constants like $x_{i}$, is the product of four $f(x_{i})$'s and six $S(50)$'s, or

$$
L (\theta) = \theta^ {4} e ^ {- \theta (5 + 1 0)} e ^ {- 4 0 \theta - 0. 0 5 [ 2 0 ^ {2} + 3 0 ^ {2} + 6 (5 0 ^ {2}) ] \theta}
$$

$$
l (\theta) = 4 \ln \theta - 8 7 0 \theta
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {4}{\theta} - 8 7 0 = 0
$$

$$
\theta = \frac {4}{8 7 0}
$$

$$
h (3 5) = \frac {0 . 1 (4) (3 5)}{8 7 0} = \boxed {0. 0 1 6 0 9} \quad (\mathbf {B})
$$

63.37. The likelihoods for the four uncensored exponential losses in terms of the mean loss size $\mu$ are $\frac{1}{\mu} e^{-x_i / \mu}$. The likelihoods for the two censored losses are $e^{-10 / \mu}$. Since the Pareto has the same mean as the exponential, the Pareto's $\theta = 3\mu$, and the likelihood of 3 is $\frac{4(3\mu)^4}{(3\mu + 3)^5}$. We can ignore the multiplicative constant $\frac{4(3^4)}{3^5}$, and write this as $\frac{\mu^4}{(\mu + 1)^5}$. So the likelihood function is

$$
L (\mu) = \left(\frac {e ^ {- (1 + 2 + 4 + 7) / \mu}}{\mu^ {4}}\right) \left(e ^ {- 2 0 / \mu}\right) \left(\frac {\mu^ {4}}{(\mu + 1) ^ {5}}\right) = \frac {e ^ {- 3 4 / \mu}}{(\mu + 1) ^ {5}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1231 -->

QUIZ SOLUTIONS FOR LESSON 63
1209

We log and differentiate this, and solve for $\mu$.

$$
l(\mu) = -\frac{34}{\mu} - 5 \ln(\mu + 1)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\mu} = \frac{34}{\mu^2} - \frac{5}{\mu + 1} = 0
$$

$$
34(\mu + 1) - 5\mu^2 = 0
$$

$$
5\mu^2 - 34\mu - 34 = 0
$$

$$
\mu = \frac{34 + \sqrt{34^2 + 680}}{10} = \boxed{7.6849} \tag{B}
$$

## Quiz Solutions

63-1. The likelihoods of the five observed claims are $\theta e^{-\theta / x_i} / x_i^2$, and we can ignore the denominator. The likelihoods of the three censored claims are $e^{-\theta / 100}$. Therefore

$$
L(\theta) = \theta^5 \exp \left( - \theta \left( \frac{1}{120} + \frac{1}{150} + \frac{1}{270} + \frac{1}{625} + \frac{1}{1000} + \frac{3}{100} \right) \right) = \theta^5 \exp(-0.051304\theta)
$$

$$
l(\theta) = 5 \ln \theta - 0.051304\theta
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{5}{\theta} - 0.051304 = 0
$$

$$
\hat{\theta} = \frac{5}{0.051304} = 97.4583
$$

The tables have $\mathrm{VaR}_{0.5}(X) = \theta (-\ln 0.5)^{-1}$, so the median is $97.4583 (-\ln 0.5)^{-1} = \boxed{140.60}$.

![img-1.jpeg](_assets/Lesson 63 - Maximum Likelihood Estimators/p1231-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1232 -->

^{}[]



<!-- page 1233 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Not all important questions are mathematical; creative thinking is an important skill to practice!

At birth, a baby panda is smaller than a mouse.

![img-2.jpeg](_assets/Lesson 63 - Maximum Likelihood Estimators/p1233-i0-img-2.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 1234 -->

^{}[]
