<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 20 Parametric Models Data And Estimation Review -->



<!-- page 336 -->

# Section 20

# Parametric Models Data And Estimation Review

The material in this section is a review of some basic concepts.

The suggested time frame for this section is 1 hour.

## 20.1 Review of Parametric Distributions

For any random variable, the mean and variance, skewness, etc., are sometimes referred to as "parameters" of the distribution that can be estimated when a sample of data is available.

There is also the notion of a parametric distribution, which means that the random variable $X$ has a pdf (or cdf) which is formulated in terms of algebraic parameters. For example,

(i) the uniform distribution on the interval $[0,\theta]$ has pdf $f(x) = \begin{cases} 1 / \theta &amp; \text{if } 0 \leq x \leq \theta \\ 0 &amp; \text{otherwise} \end{cases}$; this is a parametric distribution with parameter $\theta > 0$ (the mean is $\frac{\theta}{2}$, and other distribution quantities such as variance, skewness, etc. are formulated in terms of the parameter $\theta$).

(ii) the normal distribution has parameters $\mu$ (mean) and $\sigma > 0$ (standard deviation) and has pdf $f(x) = \frac{e^{-(x - \mu)^2 / 2\pi^2}}{\sigma\sqrt{2\pi}}$ for $-\infty < x < \infty$.

(iii) the Poisson distribution with parameter (mean) $\lambda > 0$ is a discrete, non-negative integer-valued random variable with pf $p(x) = P[X = x] = \frac{e^{-\lambda} \lambda^x}{x!}$ for $x = 0,1,2,\ldots$.

There are a large number of parametric distributions in the FAM Exam tables.

Given a parametric distribution, and the set of all possible parameter values for that distribution, the collection of all the distributions with those parameter values may itself be referred to as a parametric distribution (referring to the collection of all distributions for the range of values of the parameter), or a family of distributions, or a parametric family. The exponential distribution with parameter $\theta > 0$ has pdf $f(x) = \frac{1}{\theta} e^{-x / \theta}$ for $x > 0$. The collection of all exponential distributions is a family of distributions. In general, a distribution that is defined in terms of one or more parameters is part of a parametric family of distributions of the same type. For instance, a normal distribution family with mean $\mu$ and variance $\sigma^2$ can be described as having parameter vector $\theta = \begin{bmatrix} \mu \\ \sigma^2 \end{bmatrix}$ is part of a parametric family of distributions of the same type.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 337 -->

Section 20 Parametric Models Data And Estimation Review

# The Gamma Function

The gamma function was reviewed in Section 2 of this study manual. Several of the continuous distributions described in the table of distributions used with the FAM Exam make reference to the gamma function and the incomplete gamma function. The definitions of these functions are

- gamma function: $\Gamma(\alpha) = \int_{0}^{\infty} t^{\alpha - 1} e^{-t} dt$ for $\alpha > 0$  (20.1)
- incomplete gamma function: $\Gamma(\alpha; x) = \int_{0}^{x} t^{\alpha - 1} e^{-t} dt$ for $\alpha > 0, x > 0$  (20.2)

Some points to note about these functions are the following:

(i) if $n$ is an integer and $n \geq 1$ then $\Gamma(n) = (n - 1)!$  (20.3)
(ii) $\Gamma(\alpha + 1) = \alpha \times \Gamma(\alpha)$ and $\Gamma(\alpha + k) = (\alpha + k - 1)(\alpha + k - 2)\cdots \times \alpha \times \Gamma(\alpha)$ for any $\alpha > 0$ and integer $k \geq 1$  (20.4)
(iii) $\Gamma(\alpha + 1; x) = \alpha \times \Gamma(\alpha; x)$ and $\Gamma(\alpha + k; x) = (\alpha + k - 1)(\alpha + k - 2)\cdots \times \alpha \times \Gamma(\alpha; x)$ for any $\alpha > 0$ and integer $k \geq 1$ and $x \geq 0$

It is unlikely that a FAM Exam question will make any direct reference to the integral for the gamma function, but properties (i) and (ii) above should be kept in mind.

Given a data set, and the assumption that the data comes from a particular parametric distribution, the objective is to estimate the value(s) of the distribution parameters. For instance, if the distribution is exponential with parameter $\theta$, then the objective is to estimate $\theta$, or if the distribution is Pareto with parameters $\alpha$ and $\theta$, then the objective is to estimate $\alpha$ and $\theta$. There are a number of methods for estimating parameters in a parametric distribution.

# 20.2 Data and Estimation

When analyzing and estimating properties of the distribution of a random variable $X$, sample information is available in one of the following formats.

(a) A random sample (independent observations) $x_{1}, x_{2}, \ldots, x_{n}$ of $n$ individual observations. A random sample is also referred to as complete data.
(b) Grouped data, in which the range of the random variable is broken into a series of categories. The categories are usually intervals, $(-\infty, c_0], (c_0, c_1], (c_1, c_2], \ldots, (c_{r-1}, c_r], (c_r, \infty)$, and the number of observations in interval $(c_{j-1}, c_j]$ is the integer $n_j$ (the individual observation values are not known).
(c) Censored and truncated data. This is data in a more general form. Some comments regarding data in this form are below.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 338 -->

20.2 Data and Estimation
323

A sample point from a random sample provides complete information about the sample point since the actual data value is known. If data is in interval grouped form, individual data values are not known, so the data is regarded as incomplete. A censored data point also provides less than complete information.

The following is the typical situation in which a data point is censored. Suppose an insurance policy has a policy limit, say $u$. If a loss amount occurs above the limit, the insurer pays the limit amount $u$ and might not record or even know the actual value of the loss. In that case the partial information that the insurer has about that loss is only that it was greater than $u$. If all that is known about a data point is that its value is greater than or equal to $u$, then that data point is said to be right-censored at $u$. Left-censoring would be defined in a similar way. If all that is known about a data point is that it is less than or equal to $u$ then it is said to be left-censored at $u$.

A truncated data point generally arises from an insurance policy with a deductible $d$. It is quite possible that the insurer only has information about losses above the deductible, since those are the only losses for which the insurer will make a payment. The insurer would not know how many losses occurred below the deductible or what those loss amounts are. For losses above the deductible, the insurer would know the actual loss amount, but this information is conditional on the loss being above $d$, so it is not complete information. A data point whose value is known only because it is larger than a specified amount $d$ is said to be left-truncated at $d$.

A sample observation is assumed to be a random observation. Suppose that $X$ is a random variable, say the outcome of a toss of a six-sided die. A random sample of size $N$ from the distribution of the random variable $X$ is a collection of independent observations from the distribution of $X$, say $X_{1}, X_{2}, \ldots, X_{N}$ (independent tosses of the die). We can interpret the sample in two ways:

(i) it is a collection of numerical values, the actual outcomes of $N$ successive tosses of the die, and
(ii) it is a collection $N$ of independent random variables; we don't know the actual die toss outcomes yet because the die hasn't been tossed, but there will be the $N$ outcomes $X_{1},X_{2},\ldots ,X_{N}$ after the die is tossed $N$ times.

Each interpretation is useful depending upon the way in which the random sample is being used.

In general for a random variable $X$, if we have a sample of data in any of the forms (a), (b) or (c) listed above, then for a parameter $\theta$ associated with the distribution of $X$, an estimator of $\theta$ is a function of the sample values. For instance, a random variable $X$ will always have the usual associated parameters, such as the mean, $E[X] = \mu_X$ and variance, $Var[X] = \sigma_X^2$, etc. The simplest example of an estimator is the sample mean of the random sample. It is the most commonly used estimator of the distribution mean $E[X] = \mu_X$, and is defined as follows:

$$
\bar {\mathbf {X}} = \frac {\mathbf {X} _ {1} + \mathbf {X} _ {2} + \cdots + \mathbf {X} _ {N}}{N} = \frac {1}{N} \sum_ {i = 1} ^ {N} \mathbf {X} _ {i} \text{ (just the average of the sample)}.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 339 -->

Section 20 Parametric Models Data And Estimation Review

This is a function of the sample values $X_{1},\ldots ,X_{n}$. Under the two interpretations of random sample mentioned above, the sample mean $\bar{X}$ is either

(i) a number (representing an estimate of the mean of the distribution of $X$), or
(ii) a random variable (if each of the $X_{i}$'s are interpreted as random variables).

Under this interpretation, in which the sample mean $\bar{\mathbf{X}}$ is a random variable, $\bar{\mathbf{X}}$ has a distribution referred to as the sampling distribution. Using basic rules of probability we can formulate the mean and variance of $\bar{\mathbf{X}}$ as follows.

$$
\begin{array}{l}
E [ \bar {\mathbf {X}} ] = E \left[ \frac {X _ {1} + X _ {2} + \cdots + X _ {N}}{N} \right] = \frac {1}{N} \times \left(E [ X _ {1} ] + E [ X _ {2} ] + \cdots + E [ X _ {N} ]\right) \\
= \frac {1}{N} \times \left(\mu_ {X} + \mu_ {X} + \dots + \mu_ {X}\right) = \frac {1}{N} \times \left(N \times \mu_ {X}\right) = \mu_ {X} \\
\end{array}
$$

$$
\begin{array}{l}
\operatorname {V a r} [ \bar {\mathbf {X}} ] = \operatorname {V a r} \left[ \frac {X _ {1} + X _ {2} + \cdots + X _ {N}}{N} \right] = \frac {1}{N ^ {2}} \times \left(\operatorname {V a r} [ X _ {1} ] + \cdots + \operatorname {V a r} [ X _ {N} ]\right) \\
= \frac {1}{N ^ {2}} \times \left(\sigma_ {X} ^ {2} + \sigma_ {X} ^ {2} + \dots + \sigma_ {X} ^ {2}\right) = \frac {1}{N ^ {2}} \times \left(N \times \sigma_ {X} ^ {2}\right) = \frac {\sigma_ {X} ^ {2}}{N} \\
\end{array}
$$

Note that we need the assumption of independence of the $X_{i}$'s in order for the equations involving the variance to be valid, but independence is always assumed when the $X_{i}$'s form a random sample.

- An estimator is a function of sample data, and will be subject to the two interpretations outlined above. Under interpretation (i), the estimator is a numerical value and under interpretation (ii) it is a random variable with a distribution and all of the properties that any random variable would have. The maximum likelihood estimate of a parameter (which will be defined shortly) will be some function of sample data and will be subject to interpretations (i) and (ii) as well. A little later on in the manual we will look at some properties of the maximum likelihood estimator.

The following is a comment on notation used in the context of data sample. You may see either $X_{i}$ or $x_{i}$ used to denote a sample value. The convention in this manual will be to use $X_{i}$ when referring to the sample value as a random variable and $x_{i}$ when referring to the sample value as a numerical value. Be prepared to see either usage for either purpose in the context of an exam question.

![img-0.jpeg](_assets/Section 20 Parametric Models Data And Estimation Review/p339-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
