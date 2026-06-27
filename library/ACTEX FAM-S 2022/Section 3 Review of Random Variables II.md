<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 3 Review of Random Variables II -->



<!-- page 50 -->

# Section 3

## Review of Random Variables II

Moments, Percentiles and Normal Approximation

This section relates to Sections 3.1 – 3.2 of “Loss Models”. The mean and variance of a random variable are two fundamental distribution parameters. In this section we review those and some other important distribution parameters. Chapter 3 of Loss models also introduces deductibles and policy limits. These topics will be considered in detail later in the manual.

The suggested time frame for this section is 2 hours.

### 3.1 Expected Value and Other Moments of a Random Variable

For a random variable $X$, the expected value is denoted $E[X]$, or $\mu_X$ or $\mu$. The expected value of $X$ is also called the expectation of $X$, or the mean of $X$. The expected value is the “average” over the range of values that $X$ can be, or the “center” of the distribution.

(i) For a discrete random variable, the expected value of $X$ is $\sum_{\text{all } x} x \times p(x)$ (3.1)

where the sum is taken over all points $x$ at which $X$ has non-zero probability. For instance, if $X$ is the result of one toss of a fair die, then $E[X] = 1 \times \frac{1}{6} + 2 \times \frac{1}{6} + \cdots + 6 \times \frac{1}{6} = \frac{7}{2}$.

(ii) For a continuous random variable, the expected value is $\int_{-\infty}^{\infty} x \times f(x) \, dx$ (3.2)

Although the integral is written with lower limit $-\infty$ and upper limit $\infty$, the interval of integration is the interval of support (non-zero-density) for $X$. For instance, if $f(x) = 2x$ for $0 < x < 1$, then the mean is $E[X] = \int_{0}^{1} x \times 2x \, dx = \frac{2}{3}$.

(iii) If $h$ is a function, then $E[h(X)]$ is equal to $\sum_{x} h(x) \times p(x)$ if $X$ is a discrete random variable, and it is equal to $\int_{-\infty}^{\infty} h(x) \times f(x) \, dx$ if $X$ is a continuous random variable.

$E[h(X)]$ is the “average” value of $h(X)$ based on the possible outcomes of random variable $X$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 51 -->

Section 3 Review of Random Variables II

(iv) The mean of a random variable $X$ might not exist, it might be $+\infty$ or $-\infty$.

For example, the continuous random variable $X$ with pdf $f(x) = \begin{cases} \frac{1}{x^2} &amp; \text{for } x \geq 1 \\ 0 &amp; \text{otherwise} \end{cases}$

has expected value $\int_{1}^{\infty} x \times \frac{1}{x^2} dx = +\infty$.

(v) For any constants $a_1, a_2$ and $b$ and functions $h_1$ and $h_2$,

$$
E[a_1 h_1(X) + a_2 h_2(X) + b] = a_1 E[h_1(X)] + a_2 E[h_2(X)] + b \tag{3.3}
$$

(vi) If $X$ is a non-negative random variable (defined on $[0, \infty)$ or $(0, \infty)$) then

$$
E[X] = \int_{0}^{\infty} [1 - F(x)] dx = \int_{0}^{\infty} S(x) dx \tag{3.4}
$$

This relationship is valid for any random variable, discrete, continuous or with a mixed distribution. Using the example on the previous page, if $f(x) = 2x$ for $0 < x < 1$, then

$$
F(x) = \begin{cases} x^2 &amp; \text{for } 0 < x \leq 1 \\ 1 &amp; \text{for } x > 1 \end{cases}, \text{ and } \int_{0}^{\infty} [1 - F(x)] dx = \int_{0}^{1} [1 - x^2] dx = \frac{2}{3} = E[X].
$$

It tends to be more awkward to apply this rule to discrete random variables.

(vii) Jensen's Inequality states that if $g$ is a function such that the $g''(x) \geq 0$ on the probability space for $X$, then $E[g(X)] \geq g(E[X])$. For example, $E[X^2] \geq (E[X])^2$.

## Moments of a random variable

- If $n \geq 1$ is an integer, then the $n$-th (raw) moment of $X$ is $E[X^n]$ (sometimes denoted $\mu_n'$) and is equal to

$$
\sum_{\text{all } x} x^n \times p(x) \text{ in the discrete case, and } \int_{-\infty}^{\infty} x^n \times f(x) dx \text{ in the continuous case.} \tag{3.5}
$$

- If the mean of $X$ is $\mu$, then the $n$-th central moment of $X$ (about the mean $\mu$) is defined to be $E[(X - \mu)^n]$ and may be denoted $\mu_n$.

For instance, the 3rd central moment of the fair die toss random variable $X$ is

$$
E\left[\left(X - \frac{7}{2}\right)^3\right] = \left(1 - \frac{7}{2}\right)^3 \left(\frac{1}{6}\right) + \left(2 - \frac{7}{2}\right)^3 \left(\frac{1}{6}\right) + \cdots + \left(6 - \frac{7}{2}\right)^3 \left(\frac{1}{6}\right) = 0.
$$

The 2nd central moment of the continuous random variable $X$ with pdf $f(x) = 2x$ for $0 < x < 1$ is $\int_{0}^{1} \left(x - \frac{2}{3}\right)^2 \times 2x dx = \frac{1}{18}$.

## Variance of $X$

- The variance of $X$ is denoted $Var[X], V[X], \sigma_X^2$ or $\sigma^2$. It is defined to be equal to

$$
Var[X] = E[(X - \mu_X)^2] = E[X^2] - \mu_X^2 = E[X^2] - (E[X])^2 \tag{3.6}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 52 -->

3.1 Expected Value and Other Moments of a Random Variable
37

The representation of $Var[X]$ as $E[X^2] - (E[X])^2$ is often the most convenient one to use. The variance is the 2nd central moment of $X$: $\mu_2 = Var[X] = \mu_2' - \mu^2$.

Variance is a measure of the "dispersion" of $X$ about the mean. Being the expected value of $(X - \mu_X)^2$, the variance is the average squared deviation of $X$ from its mean $\mu_X$.

A large variance indicates significant amounts of probability or density for points far from $E[X]$. The variance is always $\geq 0$ (the variance of $X$ is equal to 0 only if $X$ has a discrete distribution with a single point and probability 1 at that point; in other words, not random at all).

The random variable $U = \begin{cases} 4 &amp; \text{prob. .5} \\ 6 &amp; \text{prob. .5} \end{cases}$ has mean $E[U] = 5$ and variance $Var[U] = 1$.

The random variable $W = \begin{cases} 2 &amp; \text{prob. .5} \\ 8 &amp; \text{prob. .5} \end{cases}$ has the same mean as $U$, $E[W] = 5$, but has variance $Var[W] = 9$. The higher variance of $W$ is indicative of the further dispersion of the outcomes of $W$ from the mean 5 as compared to $U$.

If $a$ and $b$ are constants, then $Var[aX + b] = a^2 \times Var[X]$.

Here is a useful shortcut for finding the variance of a 2-point discrete random variable:

if $X$ is the two-point random variable $X = \begin{cases} a &amp; \text{prob. } p \\ b &amp; \text{prob. } 1 - p \end{cases}$

then $Var[X] = (b - a)^2 \times p \times (1 - p)$. (3.7)

## Standard deviation of $X$

The standard deviation of the random variable $X$ is the square root of the variance, and is denoted $\sigma_{X} = \sqrt{Var[X]}$.

## Coefficient of variation

The coefficient of variation of $X$ is $\frac{\sigma_X}{\mu_X} = \frac{\sqrt{Var[X]}}{E[X]}$. (3.8)

## Skewness and kurtosis

The skewness of $X$ is $\frac{E[(X - \mu)^3]}{\sigma^3}$, and the kurtosis is $\frac{E[(X - \mu)^4]}{\sigma^4}$. (3.9)

Skewness measures the symmetry of a random variable; skewness of 0 indicates a distribution which is symmetric around its mean. The fair dies toss random variable has skewness of 0. Kurtosis is a measure of the "peakedness" of a distribution. Higher kurtosis suggests that more of the variance is due to less frequent large deviations, rather than more frequent smaller deviations.

There have been infrequent references to skewness and kurtosis on the FAM Exam.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 53 -->

Section 3 Review of Random Variables II

## 3.2 Percentiles and Quantiles of a Distribution

- If $0 < p < 1$, then the $100p$-th percentile of the distribution of $X$ is the number $c_p$ which satisfies the following inequalities:

$$
F(c_p^-) = P[X < c_p] \leq p \leq P[X \leq c_p] = F(c_p). \tag{3.10}
$$

For a continuous random variable, it is sufficient to find the $c_p$ for which $P[X \leq c_p] = p$. If $p = .5$, the 50-th percentile of a distribution is referred to as the median of the distribution; it is the point $M$ for which $P[X \leq M] = .5$. The median $M$ is the 50% probability point, half of the distribution probability is to the left of $M$ and half is to the right. The word "quantile" is a general term for the proportion or percent of a distribution below a certain given point and is often used interchangeably with "percentile".

## 3.3 The Mode of a Distribution

- The mode is any point $m$ at which the probability or density function $f(x)$ is maximized. For the fair die toss random variable, each of $x = 1,2,3,4,5$ or 6 would satisfy the requirements of being a mode, since the probability at each point is $\frac{1}{6}$, which is the maximum probability of any individual point. For the continuous random variable with $f(x) = 2x$ for $0 < x < 1$, strictly speaking, there is no mode since the upper bound of the density of 2 is never reached. The mode could be described as occurring at 1 as a limit.

### Example 3.1.

Let $X$ equal the number of tosses of a fair die until the first "1" appears. Find $E[X]$.

**Solution.**

$X$ is a discrete random variable that can take on any integer value $\geq 1$. The probability that the first 1 appears on the $x$-th toss is $f(x) = \left(\frac{5}{6}\right)^{x - 1} \times \frac{1}{6}$ for $x \geq 1$ ($x - 1$ tosses that are not 1, followed by a 1). This is the probability function of $X$. Then

$$
\begin{array}{l}
E[X] = \sum_{k=1}^{\infty} k \times f(k) \\
= \sum_{k=1}^{\infty} k \times \left(\frac{5}{6}\right)^{k - 1} \times \frac{1}{6} \\
= \frac{1}{6} \times \left[1 + (2) \left(\frac{5}{6}\right) + (3) \left(\frac{5}{6}\right)^2 + \cdots \right].
\end{array}
$$

We use the general increasing geometric series relation $1 + 2r + 3r^2 + \cdots = \frac{1}{(1 - r)^2}$,

so that $E[X] = \frac{1}{6} \times \frac{1}{(1 - \frac{5}{6})^2} = 6$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 54 -->

3.3 The Mode of a Distribution
39

## Example 3.2.

Given that the density function of $X$ is $f(x) = \theta e^{-x\theta}$, for $x > 0$, and 0 elsewhere, find the $n$-th moment of $X$, where $n$ is a non-negative integer (assuming that $\theta > 0$).

### Solution.

The $n$-th moment of $X$ is $E[X^n] = \int_0^\infty x^n\theta e^{-x\theta}dx$.

Applying integration by parts, this can be written as

$$
\int_0^\infty x^n d(-e^{-x\theta}) = -x^n e^{-x\theta}\bigg|_{x=0}^{x=\infty} - \int_0^\infty -nx^{n-1}e^{-x\theta}dx = \int_0^\infty nx^{n-1}e^{-x\theta}dx.
$$

Repeatedly applying integration by parts results in $E[X^n] = \frac{n!}{\theta^n}$. It is worthwhile noting the general form of the integral that appears in this example, which is as follows. If $k \geq 0$ is an integer and $a > 0$, then by repeated applications of integration by parts, we have

$$
\int_0^\infty t^k e^{-at} dt = \frac{k!}{a^{k+1}},
$$

so that in this example

$$
\int_0^\infty x^n\theta e^{-x\theta}dx = \theta \int_0^\infty x^n e^{-x\theta}dx = \theta \times \frac{n!}{\theta^{n+1}} = \frac{n!}{\theta^n}.
$$

☐

## Example 3.3.

The continuous random variable $X$ has pdf $f(x) = \frac{1}{2} e^{-|x|}$ for $-\infty < x < \infty$.

Find the 87.5-th percentile of the distribution.

### Solution.

The 87.5-th percentile is the number $b$ for which

$$
0.875 = P[X \leq b] = \int_{-\infty}^b f(x)dx = \int_{-\infty}^b \frac{1}{2} e^{-|x|} dx.
$$

Note that this distribution is symmetric about 0, since $f(-x) = f(x)$, so the mean and median are both 0. Thus, $b > 0$, and so

$$
\begin{array}{l}
\int_{-\infty}^b \frac{1}{2} e^{-|x|} dx = \int_{-\infty}^0 \frac{1}{2} e^{-|x|} dx + \int_0^b \frac{1}{2} e^{-|x|} dx = 0.5 + \int_0^b \frac{1}{2} e^{-x} dx \\
= 0.5 + \frac{1}{2}(1 - e^{-b}) = 0.875 \rightarrow b = -\ln(0.25) = \ln 4.
\end{array}
$$

☐

## Example 3.4.

$X$ is the outcome after 1 toss of a fair die. Find the 25-th percentile of $X$.

### Solution.

The distribution function of $X$ was found in Example 2.1 in the previous section of this manual. We see that $F(2^{-}) = P[X < 2] = \frac{1}{6} \leq 0.25 \leq \frac{2}{6} = P[X \leq 2] = F(2)$. Any number other than 2 will not satisfy one side of the inequalities. The 25-th percentile is 2. Note that 2 would also be the 20-th and the 30-th percentile; 2 would be any percentile from 16.7-th to 33.3-rd.

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 55 -->

40
Section 3 Review of Random Variables II

## 3.4 Random Samples and The Sampling Distribution

Suppose that $X$ is a random variable, say the outcome of a toss of a six-sided die. A random sample of size $N$ from the distribution of the random variable $X$ is a collection of independent observations from the distribution of $X$, say $X_1, X_2, \ldots, X_N$. We can interpret the sample in two ways:

(i) it is a collection of numerical values, the actual outcomes of $N$ successive tosses of the die, and
(ii) it is a collection $N$ of independent random variables; we don't know the actual die toss outcomes yet because the die hasn't been tossed, but there will be the $N$ independent outcomes $X_{1},X_{2},\ldots ,X_{N}$ after the die is tossed $N$ times.

Each interpretation is useful depending upon the way in which the random sample is being used.

The random variable $X$ will have the usual associated parameters, such as the mean, $E[X] = \mu_X$ and variance, $Var[X] = \sigma_X^2$, etc. Two of the main objectives in statistical estimation are

(i) finding estimates of quantities related to $X$, such estimates of the mean or variance of $X$, and
(ii) determining some of the properties of those estimates.

The simplest example of an estimator is the sample mean of the random sample. It is the most commonly used estimator of the distribution mean $E[X] = \mu_X$, and is defined as follows:

$$
\bar {X} = \frac {X _ {1} + X _ {2} + \cdots + X _ {N}}{N} = \frac {1}{N} \times \sum_ {i = 1} ^ {N} X _ {i} \text{ (just the average of the sample)}. \tag {3.11}
$$

Under the two interpretations of random sample mentioned above, the sample mean $\bar{X}$ is either

(i) a number (representing a numerical estimate of the mean of the distribution of $X$), or
(ii) a random variable (if each of the $X_{i}$'s are interpreted as random variables).

Under interpretation (ii), in which the sample mean $\bar{X}$ is a random variable, $\bar{X}$ has a distribution referred to as the sampling distribution. Using basic rules of probability we can find the mean and variance of $\bar{X}$:

$$
\begin{array}{l}
E [ \bar {X} ] = E \left[ \frac {X _ {1} + X _ {2} + \cdots + X _ {N}}{N} \right] = \frac {1}{N} \times \left(E [ X _ {1} ] + E [ X _ {2} ] + \cdots + E [ X _ {N} ]\right) \\
= \frac {1}{N} \times \left(\mu_ {X} + \mu_ {X} + \dots + \mu_ {X}\right) = \frac {1}{N} \times \left(N \times \mu_ {X}\right) = \mu_ {X}. \tag {3.12}
\end{array}
$$

Since the expected value of $\bar{X}$ is $\mu_X$, we say that $\bar{X}$ is an unbiased estimate of $\pmb{\mu}_{\pmb{X}}$.

$\bar{X}$ is a random variable, and has a variance.

$$
\begin{array}{l}
Var [ \bar {X} ] = Var \left[ \frac {X _ {1} + X _ {2} + \cdots + X _ {N}}{N} \right] = \frac {1}{N ^ {2}} \times \left(Var [ X _ {1} ] + \cdots + Var [ X _ {N} ]\right) \\
= \frac {1}{N ^ {2}} \times \left(\sigma_ {X} ^ {2} + \sigma_ {X} ^ {2} + \dots + \sigma_ {X} ^ {2}\right) = \frac {1}{N ^ {2}} \times \left(N \times \sigma_ {X} ^ {2}\right) = \frac {\sigma_ {X} ^ {2}}{N}. \tag {3.13}
\end{array}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 56 -->

3.5 The Normal Distribution

The third equality for the variance of $\bar{X}$ follows from the assumption of independence of the $X_{i}$'s. Keep in mind that we are describing properties of the sample mean $\bar{X}$.

Another important estimator associated with a random sample of observations from the random variable $X$ is the sample variance (unbiased form). The sample variance of the random sample (not to be confused with $Var[\hat{X}]$, which is the variance of the sample mean) is an estimator of $Var[X] = \sigma_X^2$, the variance of $X$. It is defined as follows:

$$
s _ {X} ^ {2} = \widehat {V a r} [ X ] = \frac {1}{N - 1} \times \sum_ {i = 1} ^ {N} \left(X _ {i} - \bar {X}\right) ^ {2} (\text {also denoted } s ^ {2} \text { or } \hat {\sigma} _ {X} ^ {2}). \tag {3.14}
$$

$s_X^2$ is an unbiased estimate of $\sigma_X^2$.

As with the sample mean, the sample variance can be interpreted as a numerical value under interpretation (i) of a random sample, and can be interpreted as a random variable under interpretation (ii). To say that the estimator $s_X^2$ is unbiased is to say that when regarding $s_X^2$ as a random variable, the mean of $s_X^2$ is $Var[X] = \sigma_X^2$; in other words, $E[s_X^2] = \sigma_X^2$.

## 3.5 The Normal Distribution

The standard normal distribution, $X \sim N(0,1)$, has a mean of 0 and variance of 1. A table of probabilities for the standard normal distribution is provided on the exam. The density function is $\phi(x) = \frac{1}{\sqrt{2\pi}} \times e^{-x^2/2}$ for $-\infty < x < \infty$. The density function has the following graph. The shaded area is $P[X \leq x]$, which is denoted $\Phi(x)$.

![img-0.jpeg](_assets/Section 3 Review of Random Variables II/p56-i0-img-0.jpeg)
Normal Distribution Table

Entries in the table below represent the area under the standardized normal distribution from $-\infty$ to $z$, $P[Z < z]$. The value of $z$ to the first decimal is given in the left column. The second decimal place is given in the top row.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 57 -->

Section 3 Review of Random Variables II

|  z | 0.00 | 0.01 | 0.02 | 0.03 | 0.04 | 0.05 | 0.06 | 0.07 | 0.08 | 0.09  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  0.0 | 0.5000 | 0.5040 | 0.5080 | 0.5120 | 0.5160 | 0.5199 | 0.5239 | 0.5279 | 0.5319 | 0.5359  |
|  0.1 | 0.5398 | 0.5438 | 0.5478 | 0.5517 | 0.5557 | .05596 | .05636 | 0.5675 | 0.5714 | 0.5753  |
|  0.2 | 0.5793 | 0.5832 | 0.5871 | 0.5910 | 0.5948 | 0.5987 | 0.6026 | 0.6064 | 0.6103 | 0.6141  |
|  0.3 | 0.6179 | 0.6217 | 0.6255 | 0.6293 | 0.6331 | 0.6368 | 0.6406 | 0.6443 | 0.6480 | 0.6517  |
|  0.4 | 0.6554 | 0.6591 | 0.6628 | .06664 | 0.6700 | 0.6736 | 0.6772 | 0.6808 | 0.6844 | 0.6897  |
|  0.5 | 0.6915 | 0.6950 | 0.6985 | 0.7019 | 0.7054 | 0.7086 | 0.7123 | 0.7157 | 0.7190 | 0.7224  |
|  0.6 | 0.7257 | 0.7291 | 0.7324 | 0.7357 | 0.7389 | 0.7422 | 0.7454 | 0.7486 | 0.7517 | 0.7549  |
|  0.7 | 0.7580 | 0.7611 | 0.7642 | 0.7673 | 0.7704 | 0.7734 | 0.7764 | 0.7794 | 0.7823 | 0.7852  |
|  0.8 | 0.7881 | 0.7910 | 0.7939 | 0.7967 | 0.7995 | 0.8023 | 0.8051 | 0.8078 | 0.8106 | 0.8133  |
|  0.9 | 0.8159 | 0.8186 | 0.8212 | 0.8238 | 0.8264 | 0.8289 | 0.8315 | 0.8340 | 0.8365 | 0.8389  |
|  1.0 | 0.8413 | 0.8438 | 0.8461 | 0.8485 | 0.8508 | 0.8531 | 0.8554 | 0.8577 | 0.8599 | 0.8621  |
|  1.1 | 0.8643 | 0.8666 | 0.8686 | 0.8708 | 0.8729 | 0.8749 | 0.8770 | 0.8790 | 0.8810 | 0.8830  |
|  1.2 | 0.8849 | 0.8869 | 0.8888 | 0.8907 | 0.8925 | 0.8944 | 0.8962 | 0.8980 | 0.8997 | 0.9015  |
|  1.3 | 0.9032 | 0.9049 | 0.9066 | 0.9082 | 0.9099 | 0.9115 | 0.9131 | 0.9147 | 0.9162 | 0.9177  |
|  1.4 | 0.9192 | 0.9207 | 0.9222 | 0.9236 | 0.9251 | 0.9265 | 0.9279 | 0.9292 | 0.9306 | 0.9319  |
|  Values of z for selected values of P[Z < z]  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  z | 0.842 | 1.036 | 1.282 | 1.645 | 1.960 | 2.326 | 2.576  |
|  P[Z < z] | 0.800 | 0.850 | 0.900 | 0.950 | 0.975 | 0.990 | 0.995  |

This is an excerpt from the FAM Exam Table provided at the exam. The entries in the table are probabilities  $\Phi(z) = P[Z \leq z]$ . The 95-th percentile of  $Z$  is 1.645 (sometimes denoted  $z_{.05}$ ) since  $\Phi(1.645) = 0.950$  (the shaded region to the left of  $z = 1.645$  in the graph above). We use the symmetry of the distribution to find  $\Phi(z)$  for negative values of  $z$ . For instance,

$$
\Phi (- 1) = P [ Z \leq - 1 ] = P [ Z \geq 1 ] = 1 - \Phi (1)
$$

since the two regions have the same area (probability).

Notice also that  $P[-1.96 \leq Z \leq 1.96] = 0.95$ , since  $P[Z > 1.96] = 1 - \Phi(1.96) = 0.025$ ,

and this area is deleted from both ends of the curve.

The general form of the normal distribution has mean  $\mu$  and variance  $\sigma^2$ . This is a continuous distribution with a "bell-shaped" density function similar to that of the standard normal, but symmetric around the mean  $\mu$ . The median and the mode are also  $\mu$ .

\odot
 ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 58 -->

3.6 Approximating a Distribution Using a Normal Distribution
43

Given any normal random variable $W \sim N(\mu, \sigma^2)$, it is possible to find $P[r < W < s]$ by first "standardizing": $X = \frac{W - \mu}{\sigma}$ has a standard normal distribution, and then

$$
P [ r < W < s ] = P \left[ \frac {r - \mu}{\sigma} < \frac {W - \mu}{\sigma} < \frac {s - \mu}{\sigma} \right] = \Phi \left(\frac {s - \mu}{\sigma}\right) - \Phi \left(\frac {r - \mu}{\sigma}\right) \tag {3.15}
$$

As an example, suppose that $W$ has a normal distribution with mean 1 and variance 4. Then

$$
P [ W \leq 2.5 ] = P \left[ \frac {W - 1}{\sqrt {4}} \leq \frac {2.5 - 1}{\sqrt {4}} \right] = P [ X \leq 0.75 ] = \Phi (0.75) = 0.7734.
$$

The 95-th percentile of $W$ is $c$, where

$$
P [ W \leq c ] = 0.95 \rightarrow P \left[ \frac {W - 1}{\sqrt {4}} \leq \frac {c - 1}{\sqrt {4}} \right] = \Phi \left(\frac {c - 1}{\sqrt {4}}\right) = 0.95 \rightarrow \frac {c - 1}{\sqrt {4}} = 1.645 \rightarrow c = 4.29.
$$

## 3.6 Approximating a Distribution Using a Normal Distribution

Given a random variable with mean $\mu$ and variance $\sigma^2$, probabilities related to the distribution of $X$ are sometimes approximated by assuming the distribution of $X$ is approximately $N(\mu, \sigma^2)$. If $X$ is discrete and integer-valued then an "integer correction" should be applied; the probability $P[n \leq X \leq m]$ is approximated by assuming that $X$ is normal and then finding the probability

$P[n - \frac{1}{2} \leq X \leq m + \frac{1}{2}]$. This is also sometimes referred to as the "correction for discontinuity". The integer correction should be used on an exam question when the normal approximation is applied to an integer distribution.

If the random variable $S$ is (approximately) normal, then the transformed variable $\frac{S - E[S]}{\sqrt{Var[S]}}$ has a standard normal distribution with mean 0 and variance 1. As an example, the 95-th percentile of $S$, say $c_{.95}$, can be found by solving the expression

$$
P [ S \leq c_{.95} ] = P \left[ \frac {S - E [ S ]}{\sqrt {V a r [ S ]}} \leq \frac {c_{.95} - E [ S ]}{\sqrt {V a r [ S ]}} \right] = .95.
$$

It follows that $\frac{c_{.95} - E[S]}{\sqrt{Var[S]}} = 1.645$ (3.16)

which is the 95-th percentile of the standard normal distribution (found from the standard normal table which is part of the FAM Exam tables). Thus, if $E[S]$ and $Var[S]$ are known, then using the normal approximation, the approximate percentiles of $S$ can be found. For instance, the 95-th percentile of $S$ is $c_{.95} = E[S] + 1.645 \times \sqrt{Var[S]}$.

If $Y_{1}, Y_{2}, \ldots, Y_{k}$ are independent and identically distributed random variables with common mean $E[Y]$ and common variance $Var[Y]$, then the Central Limit Theorem of probability states that $S = \sum_{i=1}^{k} Y_{i}$ has a distribution which is approximately normal with mean $k \times E[Y]$ and variance $k \times Var[Y]$. As $k$ gets larger, $S$ approaches a normal distribution. In practice, a value of $k = 30$ or so is regarded as "large enough" for the normal distribution to be a reasonable approximation to the distribution of $S$. This is a justification for using the normal approximation in some circumstances.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 59 -->

44
Section 3 Review of Random Variables II

## Example 3.5.

$X_{1},X_{2},\ldots ,X_{100}$ are independent random variables each uniformly distributed on the interval $(0,1)$. Use the normal approximation to find the 95-th percentile of $S = \sum_{i = 1}^{100}X_{i}$.

## Solution.

It is always true that $E\left[\sum_{i = 1}^{100}X_{i}\right] = \sum_{i = 1}^{100}E[X_{i}]$, so that $E[S] = 100\times E[X] = 50$.

If $X_{1},X_{2},\ldots ,X_{n}$ are independent, then $Var\left[\sum_{i = 1}^{100}X_{i}\right] = \sum_{i = 1}^{100}Var[X_{i}]$, so that

$$
Var[S] = 100 \times Var[X] = 100 \times \frac{1}{12} = 8.333.
$$

The 95-th percentile $c$ must satisfy the relationship $P[S \leq c] = 0.95$.

Standardizing the probability results in

$$
\begin{array}{l}
P[S \leq c] = P\left[\frac{S - 50}{\sqrt{8.333}} \leq \frac{c - 50}{\sqrt{8.333}}\right] = \Phi\left(\frac{c - 50}{\sqrt{8.333}}\right) = 0.95 \\
\rightarrow \frac{c - 50}{\sqrt{8.333}} = 1.645 \rightarrow c = 54.75.
\end{array}
$$

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 60 -->

3.7 Distribution of a Transformation of Random Variable $X$
45

# 3.7 Distribution of a Transformation of Random Variable $X$

## Distribution of a transformation of a continuous random variable $X$

Suppose that $X$ is a continuous random variable with pdf $f_{X}(x)$ and cdf $F_{X}(x)$, and suppose that $u(x)$ is a one-to-one function (usually $u$ is either strictly increasing, such as $u(x) = e^{x}, \sqrt{x}$ or $\ln x$, or $u$ is strictly decreasing, such as $u(x) = e^{-x}$ or $\frac{1}{x}$). As a one-to-one function, $u$ has an inverse function $v$, so that $v(u(x)) = x$. The random variable $Y = u(X)$ is referred to as a transformation of $X$. The pdf of $Y$ can be found in one of two ways (they are actually equivalent):

(i) $f_{Y}(y) = f_{X}(v(y)) \times |v'(y)|$, or
(ii) if $u$ is a strictly increasing function, then $v$ is also strictly increasing,

$$
F_{Y}(y) = P[Y \leq y] = P[u(X) \leq y] = P[X \leq v(y)] = F_{X}(v(y)) \text{ and } f_{Y}(y) = F_{Y}'(y).
$$

Note that if we apply the chain rule to $F_{Y}(y) = F_{Y}(v(x))$ we get

$$
f_{Y}(y) = \frac{d}{dy} F_{Y}(y) = \frac{d}{dy} F_{X}(v(y)) = F_{X}'(v(y)) \times v'(y) = f_{X}(v(y)) \times v'(y),
$$

as before, and $|v'(y)| = v'(y)$ because $v$ is an increasing function.

## Example 3.6.

The random variable $X$ has an exponential distribution with a mean of 1. The random variable $Y$ is defined to be $Y = 2\ln X$. Find $f_{Y}(y)$, the pdf of $Y$.

**Solution:**

$$
F_{Y}(y) = P[Y \leq y] = P[2\ln X \leq y] = P[X \leq e^{y/2}].
$$

We can now use the cdf of $X$, $F_{X}(t) = 1 - e^{-t}$, so that $F_{Y}(y) = P[X \leq e^{y/2}] = F_{X}(e^{y/2}) = 1 - e^{-e^{y/2}}$.

Then $f_{Y}(y) = F_{Y}'(y) = \frac{d}{dy} (1 - e^{-e^{y/2}}) = \frac{1}{2} e^{y/2} \times e^{-e^{y/2}}$.

Alternatively, $Y = 2\ln X$. We see that $y = 2\ln x$ is a strictly increasing function of $x$ with inverse function $x = v(y) = e^{y/2}$ and $X = e^{Y/2}$. It follows that

$$
f_{Y}(y) = f_{X}(v(y)) \times |v'(y)| = f_{X}(e^{y/2}) \times \left| \frac{d}{dy} e^{y/2} \right| = e^{-e^{y/2}} \times \frac{1}{2} e^{y/2}.
$$

Later on in the manual when maximum likelihood estimation is covered it will be useful in certain circumstances to consider transformations of random variable to allow for a more convenient application of the maximum likelihood procedure.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 61 -->

46

Section 3 Preliminary Review - Random Variables II

# Section 3 Problem Set

## Preliminary Review - Random Variables II

1.  $\boxed{X}$ is a random variable with density function  $f(x) = \begin{cases} 1.4e^{-2x} + .9e^{-3x} &amp; \text{for } x > 0 \\ 0, &amp; \text{elsewhere} \end{cases}$ .

Find $E[X]$.

(A) $\frac{9}{20}$

(B) $\frac{5}{6}$

(C) 1

(D) $\frac{230}{126}$

(E) $\frac{23}{10}$

2.  $\boxed{X}$ Let $X$ be a continuous random variable with density function

$$
f(x) = \begin{cases} \frac{1}{30}x(1 + 3x) &amp; \text{for } 1 < x < 3 \\ 0, &amp; \text{elsewhere} \end{cases}.
$$

Find $E[\frac{1}{X}]$.

(A) $\frac{1}{12}$

(B) $\frac{7}{15}$

(C) $\frac{45}{103}$

(D) $\frac{11}{20}$

(E) $\frac{14}{15}$

3.  $\boxed{X}$ Let $X$ be a continuous random variable with density function  $f(x) = \begin{cases} \frac{x}{2} &amp; \text{for } 0 \leq x \leq 2 \\ 0, &amp; \text{elsewhere} \end{cases}$.

Find $E[\left|X - E[X]\right|]$.

(A) 0

(B) $\frac{2}{9}$

(C) $\frac{32}{81}$

(D) $\frac{64}{81}$

(E) $\frac{4}{3}$

4.  $\boxed{X}$ Let $Y$ be a continuous random variable with cumulative distribution function

$$
F(y) = \begin{cases} 0 &amp; \text{for } y \leq a \\ 1 - e^{-\frac{1}{3}(y - a)^2} &amp; \text{otherwise} \end{cases}, \text{ where } a \text{ is a constant}.
$$

Find the 75-th percentile of $Y$.

(A) $F(0.75)$

(B) $a - \sqrt{2\ln 2}$

(C) $a + \sqrt{2\ln 2}$

(D) $a - 2\sqrt{\ln 2}$

(E) $a + 2\sqrt{\ln 2}$

5.  $\boxed{X}$ Let $X$ be a continuous random variable with density function $f(x) = \begin{cases} \lambda e^{-\lambda x} &amp; \text{for } x > 0 \\ 0, &amp; \text{otherwise} \end{cases}$.

If the median of this distribution is $\frac{1}{3}$, find $\lambda$.

(A) $\frac{1}{3}\ln \frac{1}{2}$

(B) $\frac{1}{3}\ln 2$

(C) $2\ln \frac{3}{2}$

(D) $3\ln 2$

(E) 3

6.  $\boxed{X}$ Let $X$ be a continuous random variable with density function

$$
f(x) = \begin{cases} \frac{1}{9}x(4 - x) &amp; \text{for } 0 < x < 3 \\ 0, &amp; \text{otherwise} \end{cases}. \text{ What is the mode of } X?
$$

(A) $\frac{4}{9}$

(B) 1

(C) $\frac{3}{2}$

(D) $\frac{7}{4}$

(E) 2

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 62 -->

Section 3 Problem Set
47

7. ☐ A system made up of 7 components with independent, identically distributed lifetimes will operate until any of 1 of the system's components fails. The lifetime $X$ of each component has pdf $f(x) = \begin{cases} \frac{3}{x^4} &amp; \text{for } 1 < x \\ 0, &amp; \text{otherwise} \end{cases}$. Find the expected lifetime until failure of the system.

(A) 1.02
(B) 1.03
(C) 1.04
(D) 1.05
(E) 1.06

8. ☐ $X$ has the density function $f(x) = \begin{cases} \frac{2x}{k^3} &amp; \text{for } 0 \leq x \leq k \\ 0, &amp; \text{otherwise} \end{cases}$.

For what value of $k$ is the variance of $X$ equal to 2?

(A) 2
(B) 6
(C) 9
(D) 18
(E) 36

9. ☐ Two players put one dollar into a pot. They decide to throw a pair of dice alternately. The first one who throws a total of 5 on both dice wins the pot. How much should the player who starts add to the pot to make this a fair game?

(A) $\frac{9}{17}$
(B) $\frac{8}{17}$
(C) $\frac{1}{8}$
(D) $\frac{2}{9}$
(E) $\frac{8}{9}$

10. ☐ $X$ is a random variable with a continuous uniform distribution on the interval $(1, a)$ where $a > 1$. If $E[X] = 6 \times Var[X]$, find $a$.

(A) 2
(B) 3
(C) $3\sqrt{2}$
(D) 7
(E) 8

11. ☐ A student received a grade of 80 in a math final where the mean grade was 72 and the standard deviation was $s$. In the statistics final, the student received a 90, where the mean grade was 80 and the standard deviation was 15. If the standardized scores (i.e., the scores adjusted to a mean of 0 and standard deviation of 1) were the same in each case, find $s$.

(A) 10
(B) 12
(C) 16
(D) 18
(E) 20

12. ☐ If $X$ has a standard normal distribution and $Y = e^{X}$, what is the $k$th moment of $Y$?

(A) 0
(B) 1
(C) $e^{k/2}$
(D) $e^{k^2/2}$

(E) 1 if $k = 2m - 1$ and $e^{(2m-1)(2m-3)\cdots 3 \times 1}$ if $k = 2m$

13. ☐ The random variable $X$ has an exponential distribution with mean $1/b$. It is found that $M_X(-b^2) = 0.2$. Find $b$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

14. ☐ $X$ has a lognormal distribution with parameters with a mean of $e^3$ and variance of $e^{10} - e^6$. Find $P[X \leq e^2]$.

(A) 0.66
(B) 0.69
(C) 0.72
(D) 0.75
(E) 0.78

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 63 -->

Section 3 Preliminary Review - Random Variables II

15. $\bullet$ If $X$ has a normal distribution with mean 1 and variance 4, find $P[X^2 - 2X \leq 8]$.
(A) 0.13
(B) 0.43
(C) 0.75
(D) 0.87
(E) 0.93

16. $\bullet$ For watches produced by a certain manufacturer:
(i) Lifetime $t$ has pdf $f(t) = \frac{\alpha \times 4^{\alpha}}{t^{\alpha + 1}}$ for $t > 4$.
(ii) The expected lifetime of a watch is 8 years.
Calculate the probability that the lifetime of a watch is at least 6 years.
(A) 0.44
(B) 0.50
(C) 0.56
(D) 0.61
(E) 0.67

17. $\bullet$ The claim amount random variable $B$ has the following distribution function
$$
F(x) = \left\{ \begin{array}{ll}
0 &amp; x < 0 \\
x / 2,000 &amp; 0 \leq x < 1000 \\
.75 &amp; x = 1000 \\
(x + 11,000) / 16,000 &amp; 1000 < x < 5000 \\
1 &amp; x \geq 5000
\end{array} \right.
$$
What is $E[B] + \sqrt{Var(B)}$?
(A) 2400
(B) 2450
(C) 2500
(D) 2550
(E) 2600

18. $\bullet$ Given $E[X \mid Y = y] = 3y$ and $Var[X \mid Y = y] = 2$, where $Y$ has an exponential distribution with a mean of $\frac{1}{3}$, what is $Var[X]$?
(A) $\frac{1}{3}$
(B) 1
(C) $\frac{3}{2}$
(D) 2
(E) 3

19. $\bullet$ $X$ has a gamma distribution with mean 8 and skewness 1. Find the variance of $X$.
(A) 4
(B) 8
(C) 16
(D) 32
(E) 64

20. $\bullet$ If $X$ is a random variable for which $P(X \leq 10) = 0$, then $E[(X - 10)^3] \leq (E[X] - 10)^3$.
(A) True
(B) False

21. $\bullet$ A random variable has pdf $f(x) = 2x$ for $0 < x < 1$.
Find the 75-th percentile of the distribution, $\pi_{.75}$.
(A) 0.750
(B) 0.777
(C) 0.833
(D) 0.866
(E) 0.902

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 64 -->

Section 3 Problem Set Solutions
49

# Section 3 Problem Set Solutions

1.  $E[X] = \int_{-\infty}^{\infty} x \times f(x) \, dx = \int_{0}^{\infty} \left(1.4xe^{-2x} + 0.9xe^{-3x}\right) dx$

$$
= \left. \left(- 0.7xe^{-2x} - 0.35e^{-2x} - 0.3xe^{-3x} - 0.1e^{-3x}\right) \right|_{x=0}^{x=\infty}
$$

$$
= \frac{9}{20}
$$

The integrals were found by integration by parts. Note that we could also have used

$$
\int_{0}^{\infty} x^{k}e^{-ax} \, dx = \frac{k!}{a^{k+1}} \text{ if } k \text{ is an integer } \geq 0, \text{ and } a > 0.
$$

Note also that $1.4xe^{-2x} = 0.7 \times 2e^{-2x}$ and $0.9e^{-3x} = 0.3 \times 3e^{-3x}$, so that $E[X]$ is

$$
0.7 \times E \text{ [exponential random variable with mean } \frac{1}{2} \text{]}
$$

$$
+ 0.3 \times E \text{ [exponential random variable with mean } \frac{1}{3} \text{]} = 0.7 \times \frac{1}{2} + 0.3 \times \frac{1}{3} = 0.45.
$$

Answer A

2.  $E\left[\frac{1}{X}\right] = \int_{1}^{3} \frac{1}{x} \times \frac{1}{30} x(1 + 3x) \, dx = \frac{7}{15}.$

Answer B

3.  $E[X] = \int_{0}^{2} x \times \frac{x}{2} \, dx = \frac{4}{3}$. Then, $X - E[X] = X - \frac{4}{3}$, which is negative for $0 \leq x \leq \frac{4}{3}$ and is positive for $\frac{4}{3} \leq x \leq 2$. Thus, $|X - E[X]| = \frac{4}{3} - X$ if $0 \leq X \leq \frac{4}{3}$ and $|X - E[X]| = X - \frac{4}{3}$ if $\frac{4}{3} \leq x \leq 2$. Then,

$$
E[|X - E[X]|] = \int_{0}^{4/3} \left(\frac{4}{3} - x\right) \times \frac{x}{2} \, dx + \int_{4/3}^{2} \left(x - \frac{4}{3}\right) \times \frac{x}{2} \, dx = \frac{32}{81}.
$$

Answer C

4. Let us denote the 75th percentile of $Y$ by $c$. Thus, $F(c) = .75$, so that $1 - e^{-\frac{1}{2}(c - a)^2} = .75$. Solving this equation for $c$ results in $e^{-\frac{1}{2}(c - a)^2} = .25$, or equivalently,

$$
\frac{1}{2}(c - a)^2 = \ln 4 \rightarrow c = a + \sqrt{2 \ln 4} = a + 2\sqrt{\ln 2}.
$$

Answer E

5.  $\int_{0}^{1/3} \lambda e^{-\lambda x} \, dx = 1 - e^{-\lambda/3} = \frac{1}{2} \rightarrow \lambda = 3 \ln 2.$

Answer D

6. The mode is the point at which $f(x)$ is maximized. $f'(x) = -\frac{1}{9}x + \frac{1}{9}(4 - x) = \frac{4}{9} - \frac{2}{9}x$. Setting $f'(x) = 0$ results in $x = 2$. Since $f''(2) = -\frac{2}{9} < 0$, that point is a relative maximum.

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 65 -->

Section 3 Preliminary Review - Random Variables II

7. Let $T$ be the time until failure for the system. In order for the system to not fail by time $t > 0$, it must be the case that none of the components have failed by time $t$. For a given component, with time until failure of $W$, $P[W > t] = \int_{t}^{\infty} \frac{3}{x^4} dx = \frac{1}{t^2}$. Thus,

$$
\begin{array}{l}
P[T > t] = P\left[(W_1 > t) \cap (W_2 > t) \cap \cdots \cap (W_7 > t)\right] \\
= P\left[W_1 > t\right] \times P\left[W_2 > t\right] \cdots P\left[W_7 > t\right] = \frac{1}{t^{21}}
\end{array}
$$

(because of independence of the $W_i$'s). The cumulative distribution function for $T$ is

$$
F_T(t) = P[T \leq t] = 1 - P[T > t] = 1 - \frac{1}{t^{21}}
$$

so the density function for $T$ is $f_T(t) = \frac{21}{t^{22}}$. The expected value of $T$ is then

$$
E[T] = \int_{1}^{\infty} t \times \frac{21}{t^{22}} dt = \frac{21}{20} = 1.05.
$$

Alternatively, once the cdf of $T$ is known, since the region of density for $T$ is $t > 1$, the expected value of $T$ is $E[T] = 1 + \int_{1}^{\infty} [1 - F_T(t)] dt = 1 + \int_{1}^{\infty} \frac{1}{t^{21}} dt = 1 + \frac{1}{20}$.

Answer D

8. $E[X] = \int_{0}^{k} x \times \frac{2x}{k^2} dx = \frac{2k}{3}$, $E\left[X^2\right] = \int_{0}^{k} x^2 \times \frac{2x}{k^2} dx = \frac{k^2}{2}$

$$
Var[X] = \frac{k^2}{2} - \left(\frac{2k}{3}\right)^2 = \frac{k^2}{18} = 2 \rightarrow k = 6
$$

Answer B

9. Player 1 throws the dice on throws 1,3,5,... and the probability that player wins on throw $2k + 1$ is $\left(\frac{8}{9}\right)^{2k} \times \frac{1}{9}$ for $k = 0,1,2,3,\ldots$ (there is a $\frac{1}{9}$ probability of throwing a total of 5 on any one throw of the pair of dice). The probability that player 1 wins the pot is $\frac{1}{9} + \left(\frac{8}{9}\right)^2 \left(\frac{1}{9}\right) + \left(\frac{8}{9}\right)^4 \left(\frac{1}{9}\right) + \cdots = \frac{1}{9} \times \frac{1}{1 - \left(\frac{8}{9}\right)^2} = \frac{9}{17}$.

Player 2 throws the dice on throws 2,4,6,... The probability that player 2 wins the pot on throw $2k$ is $\left(\frac{8}{9}\right)^{2k - 1} \times \frac{1}{9}$ for $k = 1,2,3,\ldots$ and the probability that player 2 wins is $\left(\frac{8}{9}\right)\left(\frac{1}{9}\right) + \left(\frac{8}{9}\right)^3\left(\frac{1}{9}\right) + \left(\frac{8}{9}\right)^5\left(\frac{1}{9}\right) + \cdots = \frac{8}{9} \times \frac{1}{9} \times \frac{1}{1 - \left(\frac{8}{9}\right)^2} = \frac{8}{17} = 1 - \frac{9}{17}$.

If player 1 puts $1 + c$ dollars into the pot, then his expected gain is $(1)\left(\frac{9}{17}\right) - (1 + c)\left(\frac{8}{17}\right)$ and player 2's expected gain is $(1 + c)\left(\frac{8}{17}\right) - (1)\left(\frac{9}{17}\right)$.

In order for the two players to have the same expected gain, we must have

(1) $\left(\frac{9}{17}\right) - (1 + c)\left(\frac{8}{17}\right) = 0$, so that $c = \frac{1}{8}$.

Answer C

10. $E[X] = \frac{1 + a}{2}$ and $Var[X] = \frac{(a - 1)^2}{12}$, so that

$$
\frac{a + 1}{2} = 6 \times \frac{(a - 1)^2}{12} \rightarrow a^2 - 3a = 0 \rightarrow a = 0,3 \rightarrow a = 3 \text{ (since } a > 0\text{)}.
$$

Answer B

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 66 -->

Section 3 Problem Set Solutions
51

11. The standardized statistics score is $\frac{90 - 80}{15} = \frac{2}{3}$.

The standardized math score is $\frac{80 - 72}{s} = \frac{8}{s} = \frac{2}{3} \rightarrow s = 12$.

Answer B

12. The $k$th moment of $Y$ is $E\left[Y^{k}\right] = E\left[e^{kX}\right] = M_{X}(k) = e^{k^{2} / 2}$ (since $\mu = 0$ and $\sigma^2 = 1$).

Answer D

13. $M_X(t) = \frac{1}{1 - t / b} \rightarrow M_X(-b^2) = \frac{b}{b - (-b^2)} = \frac{b}{b + b^2} = \frac{1}{1 + b} = .2 \rightarrow b = 4$

Answer D

14. A lognormal random variable with parameters $m$ and $\sigma^2$ has mean

$E[X] = e^{m + \frac{1}{2}\sigma^2} = e^3$, and variance $Var[X] = (e^{\sigma^2} - 1) \times e^{2m + \sigma^2} = e^{10} - e^6$.

Then, $e^{2m + \sigma^2} = \left(e^{m + \frac{1}{2}\sigma^2}\right)^2 = e^6 \rightarrow e^{\sigma^2} - 1 = e^4 - 1 \rightarrow \sigma^2 = 4, m = 1$.

$W = \ln (X)\sim N\left(m,\sigma^2\right) = N(1,4)\rightarrow P\left[X\leq e^2\right] = P[\ln (X)\leq 2] = P[W\leq 2]$

Then, $Z = \frac{W - E[W]}{\sqrt{Var[W]}} = \frac{W - 1}{2}$ has a standard normal distribution,

so that $P[W \leq 2] = P\left[\frac{W - 1}{2} \leq \frac{2 - 1}{2}\right] = P[Z \leq .5] = .69$ (from the table of the standard normal distribution).

Answer B

15. Since $X \sim N(1,4)$, $Z = \frac{X - 1}{2}$ has a standard normal distribution. The probability in question can be written as

$$
\begin{array}{l}
P \left[ X ^ {2} - 2 X \leq 8 \right] = P \left[ X ^ {2} - 2 X + 1 \leq 9 \right] \\
= P \left[ (X - 1) ^ {2} \leq 9 \right] = P [ - 3 \leq X - 1 \leq 3 ] \\
= P \left[ - 1.5 \leq \frac {X - 1}{2} \leq 1.5 \right] = P [ - 1.5 \leq Z \leq 1.5 ] \\
= \Phi (1.5) - [ 1 - \Phi (1.5) ] \\
= 0.8664 (\text{from the standard normal table})
\end{array}
$$

Answer D

16. $E[T] = \int_4^\infty tf(t)dt = \frac{4\alpha}{\alpha - 1} = 8 \rightarrow \alpha = 2 \rightarrow P[X \geq 6] = \int_6^\infty f(t)dt = 0.44$

Answer A

17. The pdf of $B$ is $f(x) = 0$ for $x < 0$ and $f(x) = 0$ for $x \geq 5000$, it is $f(x) = 0.0005$ for $0 \leq x \leq 1000$, and it is $f(x) = 0.0000625$ for $1000 < x < 5000$.

There is a point mass of probability with $f(x) = 0.25$ at $x = 1000$

$(B$ has a mixed distribution).

$$
E [ B ] = \int_ {0} ^ {1 0 0 0} x \times 0. 0 0 0 5 d x + 1 0 0 0 \times 0. 2 5 + \int_ {1 0 0 0} ^ {5 0 0 0} x \times 0. 0 0 0 0 6 2 5 d x = 1 2 5 0
$$

$$
E \left[ B ^ {2} \right] = \int_ {0} ^ {1 0 0 0} x ^ {2} \times . 0 0 0 5 d x + 1 0 0 0 ^ {2} \times 0. 2 5 + \int_ {1 0 0 0} ^ {5 0 0 0} x ^ {2} \times 0. 0 0 0 0 6 2 5 d x = 3, 0 0 0, 0 0 0
$$

$$
V a r [ B ] = E \left[ B ^ {2} \right] - (E [ B ]) ^ {2} = 1, 4 3 7, 5 0 0. E [ B ] + \sqrt {V a r [ B ]} = 2 4 4 9.
$$

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 67 -->

52
Section 3 Preliminary Review - Random Variables II

18. $Var[X] = Var[E[X \mid Y]] + E[Var[X \mid Y]] = Var[3Y] + E[2] = 9Var[Y] + 2 = 9 \times \frac{1}{9} + 2 = 3$, since the variance of an exponential rv is the square of the mean, $Var[Y] = \frac{1}{9}$.

Answer E

19. $E[X] = \theta \alpha$,

$$
\begin{aligned}
\text{Skewness} &amp;= \frac{E[(X - E[X])^3]}{(E[(X - E[X])^2])^{3/2}} = \frac{E[X^3] - 3E[X^2] \times E[X] + 3(E[X])^3 - (E[X])^3}{[E[X^2] - (E[X])^2]^{3/2}} \\
&amp;= \frac{\theta^3(\alpha + 2)(\alpha + 1)\alpha - 3\theta^2(\alpha + 1)\alpha(\theta\alpha) + 2(\theta\alpha)^3}{[\theta^2\alpha]^{3/2}} = \frac{2}{\alpha^{1/2}} = 1 \rightarrow \alpha = 4
\end{aligned}
$$

$$
E[X] = 8 = \theta\alpha = 4\theta \rightarrow \theta = 2 \rightarrow Var[X] = \theta^2\alpha = 16
$$

Answer C

20. Jensen’s inequality states that if $X$ is a random variable and $h(x)$ is a function such that $h''(x) \geq 0$ on the region for which $X$ has positive probability or density, then $E[h(X)] \geq h(E[X])$. Since $F(10) = P[X \leq 10] = 0$, it follows that the regions of non-zero density of $X$ is $X \geq 10$. With function $h(x) = (x - 10)^3$, we have $h'(x) = 3(x - 10)^2 \geq 0$ (for any $x$). From Jensen’s inequality it follows that

$$
E\left[(X - 10)^3\right] = E[h(X)] \geq h(E[X]) = (E[X] - 10)^3.
$$

Answer B

21. $.75 = P[X < \pi_{.75}] = \int_0^{\pi_{.75}} 2x \, dx = (\pi_{.75})^2 \rightarrow \pi_{.75} = \sqrt{0.75} = 0.866$

Answer D

![img-1.jpeg](_assets/Section 3 Review of Random Variables II/p67-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
