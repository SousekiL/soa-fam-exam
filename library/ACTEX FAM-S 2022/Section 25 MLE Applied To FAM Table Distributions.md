<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 25 MLE Applied To FAM Table Distributions -->



<!-- page 412 -->

# Section 25

# MLE Applied To FAM Table Distributions

The material in this section relates to Chapters 11 and 12 of “Loss Models”.

The suggested time frame for this section is 3 hours.

Maximum likelihood estimation can be applied to estimate a parameter (or parameters) in any distribution. We now consider the application of maximum likelihood estimation to some of the distributions in the “Tables From Exam FAM” that might be candidates for the method.

In the previous section we saw how the transformation method can be applied to Pareto and Weibull distributions to get convenient maximum likelihood estimates for some distribution parameters. The transformation method can be applied to a wider variety of distributions when data is in the form of a random sample with no censoring or truncation.

The additional distributions in the FAM Exam table to which the transformation method can be applied are as follows:

(1) Inverse Exponential distribution, parameter $\theta$

If $X$ has an inverse exponential distribution, then $Z = g(X) = \frac{1}{X}$ has an exponential distribution

(2) Inverse Pareto distribution, parameters $\tau$ and $\theta$, with $\theta$ given

If $X$ has an inverse Pareto distribution with $\theta$ given, then $Z = g(X) = \ln \left(\frac{X + \theta}{X}\right)$ has an exponential distribution with mean $\frac{1}{\tau}$.

(3) Inverse Weibull distribution, parameters $\tau$ and $\theta$, with $\tau$ given

If $X$ has an inverse Weibull distribution with $\tau$ given, then $Z = g(X) = X^{-\tau}$ has an exponential distribution with mean $\theta^{-\tau}$.

In the following discussion, we will consider these and several other distributions in the context of maximum likelihood estimation. We will look at the conventional approach to mle, and where appropriate for the distributions listed above, we will point out how the invariance principle can be applied to bypass the conventional approach to finding the mle.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 413 -->

398 Section 25 MLE Applied To FAM Table Distributions

## 25.1 Inverse Exponential Distribution, $\theta$

- We noted above that if $X$ has an inverse exponential distribution with parameter $\theta$, then $Z = \frac{1}{X}$ has an exponential distribution with mean $\frac{1}{\theta}$. Therefore, if $x_1, x_2, \ldots, x_n$ is a random sample from the inverse exponential with parameter $\theta$, then $z_1 = \frac{1}{x_1}$, $z_2 = \frac{1}{x_2}$, ..., $z_n = \frac{1}{x_n}$ is a random sample from an exponential distribution with mean $\frac{1}{\theta}$. The mle of $\frac{1}{\theta}$ is the sample mean of the $z$'s, $\bar{z} = \frac{1}{n}\Sigma z_i = \frac{1}{n}\Sigma \frac{1}{x_i}$. Applying the invariance principle, we get the following mle.

### Inverse Exponential Distribution

Given random sample $x_1, x_2, \ldots, x_n$, the mle of $\theta$ is $\frac{n}{\sum \frac{1}{x_i}}$ (25.1)

The mle of $\theta$ can be found using the conventional approach as follows.

The pdf is $f(x) = \frac{\theta e^{-\theta / x}}{x^2}$. Given the random sample $x_{1}, x_{2}, \ldots, x_{n}$,

- the likelihood function is $L(\theta) = \prod_{i=1}^{n} \frac{\theta e^{-\theta / x_i}}{x_i^2} = \frac{\theta^n}{\sum_{i=1}^{n} x_i^2} \times e^{-\theta \times \sum \frac{1}{x_i}}$.

- The loglikelihood is $l(\theta) = \ln L(\theta) = n \ln(\theta) - \sum_{i=1}^{n} 2 \ln x_i - \theta \times \sum \frac{1}{x_i}$.

The maximum likelihood equation is $\frac{d}{d\theta} l(\theta) = 0$, which becomes $\frac{n}{\theta} - \sum \frac{1}{x_i} = 0$.

The mle of $\theta$ is $\widehat{\theta} = \frac{n}{\sum_{i}^{n} x_i}$.

This is the same as the mle found by the transformation method above.

**Example 25.1.** A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assume that is a sample from an inverse exponential distribution. Find the mle of $\theta$, and the mle of $P(X \leq 10)$.

**Solution.**

The transformed values, which are

$$
z_1 = \frac{1}{3}, \quad z_2 = \frac{1}{4}, \quad z_3 = \frac{1}{8}, \quad z_4 = \frac{1}{10}, \quad z_5 = \frac{1}{12}, \quad z_6 = \frac{1}{18}, \quad z_7 = \frac{1}{22}, \quad z_8 = \frac{1}{35}
$$

become a sample from an exponential distribution $Z$ with a mean of $\frac{1}{\theta}$.

The maximum likelihood estimate of $\frac{1}{\theta}$ is $\bar{z} = \frac{\frac{1}{4} + \frac{1}{4} + \cdots + \frac{1}{25}}{8}$, so the mle of $\theta$ is $\widehat{\theta} = \frac{8}{\frac{1}{3} + \frac{1}{4} + \cdots + \frac{1}{25}} = 7.83$. The estimate of $P[X \leq 10]$ is $e^{-7.83 / 10} = .457$.

If there are right-censored or left-truncated data points, the transformation method does not work conveniently for finding the mle of $\theta$ for the inverse exponential distribution.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 414 -->

25.2 Inverse Pareto Distribution, $\tau$, $\theta$, where $\theta$ is given

399

# 25.2 Inverse Pareto Distribution, $\tau$, $\theta$, where $\theta$ is given

We noted at the start of this section that if $X$ has an inverse Pareto distribution with $\theta$ given, then $Z = \ln \left(\frac{X + \theta}{X}\right)$ has an exponential distribution with mean $\frac{1}{\tau}$. Therefore, if $x_{1}, x_{2}, \ldots, x_{n}$ is a random sample from the inverse Pareto with parameters $\tau$ and $\theta$, then $z_{1} = \ln \left(\frac{x_{1} + \theta}{x_{1}}\right)$, $z_{2} = \ln \left(\frac{x_{2} + \theta}{x_{2}}\right)$, ..., $z_{n} = \ln \left(\frac{x_{n} + \theta}{x_{n}}\right)$ is a random sample from an exponential distribution with mean $\frac{1}{\tau}$. The mle of $\frac{1}{\tau}$ is the sample mean of the $z$'s,

$$
\frac {1}{n} \Sigma \ln \left(\frac {x _ {i} + \theta}{x _ {i}}\right) = \frac {1}{n} [ \Sigma [ \ln (x _ {i} + \theta) - \ln (x _ {i}) ] ] = \frac {1}{n} [ \Sigma \ln (x _ {i} + \theta) - \Sigma \ln (x _ {i}) ].
$$

Applying the invariance principle we get the following mle.

---

**Inverse Pareto Distribution With $\theta$ Given and Random Sample $x_{1}, x_{2}, \ldots, x_{n}$**

The mle of $\tau$ is

$$
\frac {n}{\sum_ {i = 1} ^ {n} \ln \left(x _ {i} + \theta\right) - \Sigma \ln \left(x _ {i}\right)} \tag {25.2}
$$

The mle of $\tau$ can be found using the conventional approach as follows.

The pdf is $f(x) = \frac{\tau\theta x^{\tau - 1}}{(x + \theta)^{\tau + 1}}$. For the random sample $x_{1}, x_{2}, \ldots, x_{n}$, the likelihood function is

$$
L (\tau , \theta) = \frac {\tau^ {n} \times \theta^ {n} \times \prod_ {i = 1} ^ {n} \left(x _ {i} ^ {\tau - 1}\right)}{\prod_ {i = 1} ^ {n} \left(x _ {i} + \theta\right) ^ {\tau + 1}}, \text{ and } l (\tau , \theta) = n \ln (\tau) + n \ln (\theta) + (\tau - 1) \sum_ {i = 1} ^ {n} \ln (x _ {i}) - (\tau + 1) \sum_ {i = 1} ^ {n} \ln (x _ {i} + \theta).
$$

If $\theta$ is given, then the mle equation is

$$
\frac {d}{d \tau} l (\tau) = \frac {n}{\tau} + \sum_ {i = 1} ^ {n} \ln (x _ {i}) - \sum_ {i = 1} ^ {n} \ln (x _ {i} + \theta) = 0, \text{ from which we get } \hat {\tau} = \frac {n}{\sum_ {i = 1} ^ {n} \ln (x _ {i} + \theta) - \sum_ {i = 1} ^ {n} \ln (x _ {i})}.
$$

This is the same as the mle found by the transformation method above.

---

**Example 25.2.** A random sample of $n = 8$ values from the distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assume that is a sample from an inverse Pareto distribution for which $\theta = 2$ is given. Find the mle of $\tau$, and the mle of $P(X \leq 10)$.

**Solution.**

The transformed $z$-values are

$$
z _ {1} = \ln \left(\frac {3 + 2}{3}\right), \quad z _ {2} = \ln \left(\frac {4 + 2}{4}\right), \quad \dots , \quad z _ {8} = \ln \left(\frac {35 + 2}{35}\right).
$$

These are a sample from the exponential distribution with mean $\frac{1}{\tau}$.

The mle of $\frac{1}{\tau}$ is $\bar{z} = \frac{1}{n}\Sigma z_{i} = \frac{1}{n}\Sigma \ln \left(\frac{x_{i} + \theta}{x_{i}}\right) = \frac{\sum_{i = 1}^{8}\ln(x_{i} + 2) - \sum_{i = 1}^{8}\ln(x_{i})}{8}.$

The mle of $\tau$ is $\hat{\tau} = \frac{8}{\sum_{i=1}^{8} \ln \left(\frac{x_i + 2}{x_i}\right)} = \frac{8}{\sum_{i=1}^{8} \ln(x_i + 2) - \sum_{i=1}^{8} \ln(x_i)} = 4.64.$

The estimate of $P[X \leq 10]$ is $(\frac{10}{10 + 2})^{4.64} = .429$.

If $\theta$ is not given then the estimation can become quite complicated.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 415 -->

400 Section 25 MLE Applied To FAM Table Distributions

## 25.3 Inverse Weibull Distribution, $\tau, \theta$, where $\tau$ is given

- We noted earlier that if $X$ has an inverse Weibull distribution with parameters $\tau$ and $\theta$, and if $Z = X^{-\tau}$ then $Z$ has an exponential distribution with mean $\theta^{-\tau}$. Therefore, if $x_1, x_2, \ldots, x_n$ is a sample from the Weibull distribution, then $z_1 = x_1^{-\tau}$, $z_2 = x_2^{-\tau}$, ..., $z_n = x_n^{-\tau}$ is like a sample from the exponential distribution with mean $\theta^{-\tau}$. The mle of $\theta^{-\tau}$ is the sample mean of the $z$'s, so that $\widehat{\theta}^{-\tau} = \frac{1}{n} \sum_{i=1}^{n} x_i^{-\tau}$. The invariance principle results in the following.

$$
\text{Inverse Weibull Distribution With } \tau \text{ Given and Random Sample } x_1, x_2, \ldots, x_n.
$$

$$
\text{The mle of } \theta \text{ is } \widehat{\theta} = \left( \frac{n}{\sum_{i=1}^{n} \frac{1}{x_i^2}} \right)^{1/\tau} \tag{25.3}
$$

The mle of $\tau$ can be found using the conventional approach as follows.

The pdf is $f(x) = \frac{\tau \theta^{\tau} e^{-(\theta / x)^{\tau}}}{\pi^{\tau + 1}}$.

- For the random sample $x_1, x_2, \ldots, x_n$, the likelihood function is $L(\tau, \theta) = \frac{\tau^n \times \theta^{n\tau} \times e^{-\theta^{\tau} \times \sum \frac{1}{x_i^2}}}{(\prod_{i=1}^{n} x_i)^{\tau+1}}$,

and $l(\tau, \theta) = n \ln(\tau) + n\tau \ln(\theta) - \theta^{\tau} \times \sum \frac{1}{x_i^{\tau}} - (\tau + 1) \times \sum_{i=1}^{n} \ln(x_i)$.

If $\tau$ is given then the mle equation is $\frac{d}{d\theta} l(\theta) = \frac{n\tau}{\theta} - \tau\theta^{\tau-1} \times \sum_{i=1}^{n} \frac{1}{x_i^{\tau}} = 0$,

from which we get the mle $\widehat{\theta} = \left( \frac{n}{\sum_{i=1}^{n} \frac{1}{x_i^2}} \right)^{1/\tau}$.

---

**Example 25.3.** A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assume that is a sample from an inverse Weibull distribution for which $\tau = .374$ is given. Find the mle of $\theta$, and the mle of $P(X \leq 10)$.

**Solution.**

The transformed $z$-values are $z_1 = 3^{-.374}$, ..., $z_8 = 35^{-.374}$, which behaves like a sample from an exponential distribution with a mean of $\theta^{-1/.374}$.

Then the mle of $\theta$ is $\widehat{\theta} = (\bar{x})^{-.374} = 9.45$.

The estimate of $P[X \leq 10]$ is $e^{-(9.45/10)^{.374}} = .376$. ☐

---

If $\tau$ is not given then the estimation is complicated.

We now consider maximum likelihood estimation for several continuous distributions which are not related by a simple transformation to the exponential distribution. We also consider mle applied to the discrete distributions in the FAM Exam table. The following comments are on the normal, lognormal, gamma, and inverse gamma, and the Poisson, binomial and negative binomial distributions.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 416 -->

25.4 Normal Distribution, $\mu, \sigma^2$
401

# 25.4 Normal Distribution, $\mu, \sigma^2$

The pdf is $f(x) = \frac{1}{\sigma\sqrt{2\pi}} \times \exp\left[-\frac{(x - \mu)^2}{2\sigma^2}\right]$.

For the random sample $x_1, x_2, \ldots, x_n$, the likelihood function is

$$
L(\mu, \sigma) = \prod_{i=1}^{n} \frac{1}{\sigma \sqrt{2\pi}} \times \exp\left[-\frac{(x_i - \mu)^2}{2\sigma^2}\right] = \frac{1}{\sigma^n \times (2\pi)^{n/2}} \times \exp\left[\sum_{i=1}^{n} -\frac{(x_i - \mu)^2}{2\sigma^2}\right], \text{ and}
$$

$$
l(\mu, \sigma) = -n \ln(\sigma) - \frac{n}{2} \times \ln(2\pi) - \sum_{i=1}^{n} \frac{(x_i - \mu)^2}{2\sigma^2}.
$$

Since there are two parameters in this distribution $(\mu, \sigma)$, there will be two mle equations: $\frac{\partial}{\partial \mu} l(\mu, \sigma) = 0$ and $\frac{\partial}{\partial \sigma} l(\mu, \sigma) = 0$. We would then have to solve two equations for $\mu$ and $\sigma$.

The first of the two equations is $\frac{\partial}{\partial \mu} l(\mu, \sigma) = \sum_{i=1}^{n} \frac{2(x_i - \mu)}{2\sigma^2} = 0$, which results in the mle $\widetilde{\mu} = \widetilde{x}$ (the sample mean). The second equation is $\frac{\partial}{\partial \sigma} l(\mu, \sigma) = -\frac{n}{\sigma} + \frac{1}{\sigma^3} \times \sum_{i=1}^{n} (x_i - \mu)^2 = 0$, which results in $\widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} (x_i - \mu)^2$ (the biased form of the sample variance). We would use the estimate of $\widehat{\mu}$ to find $\widehat{\sigma^2}$.

Normal Distribution With Random Sample $x_1, x_2, \ldots, x_n$.

The mle of $\mu$ is $\widetilde{\mu} = \widetilde{x}$, sample mean

The mle of $\sigma^2$ is $\widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} (x_i - \widehat{\mu})^2$ (biased form of sample variance)

(25.4)

A situation might arise in which one of $\mu$ or $\sigma$ is given and we are asked to find the mle of the other one. We would use the same equations that we have just seen, using the given value in the equation.

Example 25.4. A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assume that is a sample from a normal distribution.

Find the mle's of $\mu$ and $\sigma$, and the mle of $P(X \leq 10)$.

Solution.

$$
\widetilde{\mu} = \widetilde{x} = 14, \ \widehat{\sigma^2} = \frac{1}{8} \times \sum_{i=1}^{n} (x_i - 14)^2 = 99.75.
$$

The estimate of $P[X \leq 10]$ is $\Phi\left(\frac{10 - 14}{\sqrt{99.75}}\right) = \Phi(-.40) = .3446$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 417 -->

402
Section 25 MLE Applied To FAM Table Distributions

## 25.5 Lognormal Distribution, $\mu, \sigma^2$

The pdf is $f(x) = \frac{1}{x\sigma\sqrt{2\pi}} \times \exp\left[-\frac{(\ln(x)) - \mu)^2}{2\sigma^2}\right]$. The likelihood function is

$$
L(\theta) = \prod_{i=1}^{n} \frac{1}{x_i \sigma \sqrt{2\pi}} \times \exp\left[-\frac{(\ln(x_i) - \mu)^2}{2\sigma^2}\right] = \frac{1}{\left(\prod_{i=1}^{n} x_i\right) \times \sigma^n \times (2\pi)^{n/2}} \times \exp\left[\sum_{i=1}^{n} -\frac{(\ln(x_i) - \mu)^2}{2\sigma^2}\right],
$$

and $l(\theta) = -\sum_{i=1}^{n} \ln(x_i) - n \ln(\sigma) - \frac{n}{2} \times \ln(2\pi) - \sum_{i=1}^{n} \frac{(\ln(x_i) - \mu)^2}{2\sigma^2}$.

Note that $\mu$ and $\sigma^2$ are not the mean and variance of the distribution (the mean is $e^{\mu + \frac{1}{2}\sigma^2}$). The mle equations are $\frac{\partial}{\partial \mu} l(\mu, \sigma) = \sum_{i=1}^{n} \frac{2(\ln(x_i) - \mu)}{2\sigma^2} = 0$, resulting in $\widehat{\mu} = \frac{1}{n} \times \sum_{i=1}^{n} \ln(x_i)$, and

$$
\frac{\partial}{\partial \sigma} l(\mu, \sigma) = -\frac{n}{\sigma} + \frac{1}{\sigma^3} \times \sum_{i=1}^{n} (\ln(x_i) - \mu)^2 = 0, \text{ which results in } \widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} (\ln(x_i) - \widehat{\mu})^2.
$$

To say that $X$ has a lognormal distribution with parameters $\mu$ and $\sigma$ means that $Y = \ln X$ has a normal distribution with mean $\mu$ and standard deviation $\sigma$.

From the random sample $x_1, x_2, \ldots, x_n$ we calculate $y_1 = \ln x_1, y_2 = \ln x_2, \ldots, y_n = \ln x_n$, which becomes a random sample from a normal distribution with mean $\mu$ and standard deviation $\sigma$.

The mle of $\mu$ is $\widehat{\mu} = \bar{y} = \frac{1}{n} \times \sum_{i=1}^{n} y_i = \frac{1}{n} \times \sum_{i=1}^{n} \ln x_i$,

and the mle of $\sigma^2$ is $\widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} (y_i - \widehat{\mu})^2 = \frac{1}{n} \times \sum_{i=1}^{n} (\ln(x_i) - \widehat{\mu})^2$.

In other words, we apply maximum likelihood estimation for the normal distribution to the ln-transformed sample $y_1, y_2, \ldots, y_n$.

---

**Lognormal Distribution, $\mu, \sigma$ With Random Sample $x_1, x_2, \ldots, x_n$.**

The mle of $\mu$ is $\widehat{\mu} = \frac{1}{n} \times \sum_{i=1}^{n} \ln(x_i)$, sample mean of $\ln x_i$'s

The mle of $\sigma^2$ is $\widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} \left[(\ln x_i) - \widehat{\mu}\right]^2$ (25.5)

(this is the biased form of sample variance of $\ln x_i$'s)

---

**Example 25.5.** A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assume that is a sample from a lognormal distribution. Find the mle's of $\mu$ and $\sigma$, and the mle of $P(X \leq 10)$.

**Solution.**

We get the transformed sample $y_1 = \ln 3, \ldots, y_8 = \ln 35$.

$$
\widehat{\mu} = \frac{1}{8} [\ln 3 + \ln 4 + \cdots + \ln 35] = 2.36 \text{ and}
$$

$$
\widehat{\sigma^2} = \frac{1}{8} \times \left[(\ln 3 - 2.36)^2 + \cdots + (\ln 35 - 2.36)^2\right] = 0.610
$$

The estimated mean of the lognormal would be $e^{\widehat{\mu} + \frac{1}{2}\widehat{\sigma^2}} = e^{2.36 + \frac{1}{2} \times (0.610)} = 14.4$.

The estimate of $P[X \leq 10]$ is $\Phi\left(\frac{\ln 10 - 2.36}{\sqrt{0.610}}\right) = \Phi(-0.07) = 0.472$.

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 418 -->

25.6 Gamma Distribution, $\alpha$, $\theta$, where $\alpha$ is given
403

# 25.6 Gamma Distribution, $\alpha$, $\theta$, where $\alpha$ is given

The pdf is $f(x) = \frac{x^{\alpha - 1} \times e^{-x / \theta}}{\theta^{\alpha} \times \Gamma(\alpha)}$.

For the random sample $x_{1}, x_{2}, \ldots, x_{n}$, the likelihood function is

$$
L (\alpha , \theta) = \frac {\prod_ {i = 1} ^ {n} \left(x _ {i} ^ {\alpha - 1}\right) \times e ^ {- \frac {1}{\theta} \times \Sigma x _ {i}}}{\theta^ {n \alpha} \times (\Gamma (a)) ^ {n}},
$$

and

$$
l (\alpha , \theta) = (\alpha - 1) \sum_ {i = 1} ^ {n} \ln (x _ {i}) - \frac {1}{\theta} \times \Sigma x _ {i} - n \alpha \times \ln (\theta) - n \times \ln (\Gamma (\alpha)).
$$

If $\alpha$ is given then the mle equation is $\frac{d}{d\theta} l(\theta) = \frac{1}{\theta^2} \times \Sigma x_i - \frac{n\alpha}{\theta} = 0$, from which we get the mle, $\widehat{\theta} = \frac{1}{n\alpha} \times \Sigma x_i = \frac{8}{\alpha}$.

**Gamma Distribution With $\alpha$ Given and With Random Sample $x_{1}, x_{2}, \ldots, x_{n}$**

The mle of $\theta$ is $\widehat{\theta} = \frac{1}{n\alpha} \times \Sigma x_{i}$ (25.6)

---

**Example 25.6.** A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assume that is a sample from a gamma distribution with $\alpha = 2$. Find the mle of $\theta$ and the mle of $P(X \leq 10)$.

**Solution.**

We have $\widehat{\theta} = \frac{x}{2} = 7$

$$
\begin{array}{l}
P (X > 10) = \int_ {10} ^ {\infty} \frac {x ^ {2 - 1} \times e ^ {- x / 7}}{7 ^ {2} \times \Gamma (2)} d x \\
= \int_ {10} ^ {\infty} \frac {x \times e ^ {- x / 7}}{4 9} d x \\
= \frac {1}{4 9} \left[ \frac {x \times e ^ {- x / 7}}{1 / 7} - \frac {e ^ {- x / 7}}{(1 / 7) ^ {2}} \right] \Big | _ {x = 10} ^ {\infty} \\
= \frac {1 7 e ^ {- 1 0 / 7}}{7} = . 5 8 2 \\
\end{array}
$$

Then, $P(X \leq 10) = .418$.

---

Since $\alpha$ was an integer in Example 25.6, it was possible to get an exact integral using integration by parts. That might not be true in general. Also, if $\alpha$ is not given then the estimation is complicated.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 419 -->

404
Section 25 MLE Applied To FAM Table Distributions

## 25.7 Inverse Gamma Distribution, $\alpha$, $\theta$, where $\alpha$ is given

- The pdf is $f(x) = \frac{\theta^{\alpha} \times e^{-\theta / x}}{x^{\alpha + 1} \times \Gamma(\alpha)}$.

For the random sample $x_1, x_2, \ldots, x_n$, the likelihood function is $L(\alpha, \theta) = \frac{\theta^{n\alpha} \times e^{-\theta \times \Sigma \frac{1}{x_i}}}{\prod_{i=1}^{n} (x_i^{\alpha+1}) \times (\Gamma(\alpha))^n}$,

and $l(\alpha, \theta) = n\alpha \times \ln(\theta) - \theta \times \Sigma \frac{1}{x_i} - (\alpha + 1)\sum_{i=1}^{n}\ln(x_i) - n \times \ln(\Gamma(\alpha))$.

If $\alpha$ is given then the mle equation is $\frac{d}{d\theta} l(\theta) = \frac{n\alpha}{\theta} - \Sigma \frac{1}{x_i} = 0$, from which we get the mle, $\widehat{\theta} = \frac{n\alpha}{\Sigma \frac{1}{x_i}}$.

|  Inverse Gamma Distribution With $\alpha$ Given and Random Sample  |
| --- |
|  $\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_n$  |
|  $\mathbf{x}_i$ The mle of $\theta$ is $\widehat{\theta} = \frac{n\alpha}{\Sigma \frac{1}{x_i}}$  |

If $\alpha$ is not given then the estimation can become complicated.

## 25.8 Poisson Distribution $\lambda$

- The probability function of the Poisson random variable $N$ with parameter $\lambda$ is $p_k = P[N = k] = \frac{e^{-\lambda \lambda k}}{k!}$ for $k \geq 0$. The mean and variance are $E[N] = Var[N] = \lambda$.

A data sample of observations from the Poisson distribution would consist of series of integer values. We let $n_k$ be the number of observations which were the integer value $k$.

For instance, suppose that $N$ represents the number of claims occurring in one day, and suppose that we have data for 500 days. Suppose that we have 220 days with no claims, so $n_0 = 220$, and 210 days with 1 claim, so $n_1 = 210$, and 60 days with 2 claims, so $n_2 = 60$, and 9 days with 3 claims, so $n_3 = 9$, and 1 day with 4 claims, so $n_4 = 1$. The total number of observations is

$$
500 = n = n_0 + n_1 + n_2 + n_3 + n_4 = 220 + 210 + 60 + 9 + 1.
$$

- We regard each day as an “exposure”, so there are 500 exposures, and each exposure (day) results in a value of $N$ (the number of claims for that day).

In general, the total number of observed claimss is $n = n_0 + n_1 + \cdots + n_j$, where $j$ is the largest observed claims on a single day, and $n_j$ is the number of days with $j$ claims.

The likelihood function is $L = \prod_{k=0}^{j} P[N = k]^{n_k} = \prod_{k=0}^{j} p_k^{n_k} = \prod_{k=0}^{j} \left( \frac{e^{-\lambda \lambda k}}{k!} \right)^{n_k}$,

the loglikelihood is $l = \ln L = -\lambda n + (\ln \lambda) \sum_{k=0}^{j} k n_k - \sum_{k=0}^{j} n_k \ln(k!)$.

- The mle of $\lambda$ is found from $\frac{d}{d\lambda} l = -n + \frac{1}{\lambda} \sum_{k=0}^{j} k n_k = 0 \rightarrow \widehat{\lambda} = \frac{1}{n} \sum_{k=0}^{j} k n_k$. (25.8)

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 420 -->

25.8 poisson Distribution $\lambda$
405

If we regard $n$ as the number of exposures, then $\widehat{\lambda} = \frac{\text{total number of events observed}}{\text{number of exposures}}$.

If an "event" is a claim and an exposure is one day, then $\widehat{\lambda}$ is the estimated number of claims per day. The mle is unbiased, $E(\widehat{\lambda}) = \lambda$, and has variance $Var(\widehat{\lambda}) = \frac{\lambda}{n}$, and the estimated variance of $\widehat{\lambda}$ is $\frac{\widehat{\lambda}}{n}$. The approximate 95% confidence interval for $\lambda$ is $\widehat{\lambda} \pm 1.96\sqrt{\widehat{\lambda}/n}$.

An exposure can also be the number of claims for an individual policy over some period of time, say one year. Policy $i$ would have $x_{i}$ claims in the year; this would be one exposure. There may be $n$ policies in total (each policy is an exposure in this context), with outcomes $x_{1}, x_{2}, \ldots, x_{n}$ being the number of claims observed for each of the $n$ policies during the year. If the model for annual number of claims for one policy is Poisson with mean $\lambda$, then the mle of $\lambda$ is

$$
\tilde{x} = \frac{x_{1} + x_{2} + \cdots + x_{n}}{n}.
$$

Example 25.7. $\diamond$ Over a 5 year period, the year-by-year number of claims and number of exposures is given in the following table.

|  Year | Exposure | Claims  |
| --- | --- | --- |
|  1 | 1200 | 100  |
|  2 | 1300 | 120  |
|  3 | 1500 | 160  |
|  4 | 1600 | 180  |
|  5 | 1800 | 200  |

Assume a Poisson distribution for the number of claims per exposure, and also assume that the distribution is the same for exposures in each of the 5 years. Find the maximum likelihood estimate of the Poisson parameter per exposure. It is anticipated that in year 6 there will be an exposure of 2000. Using the mle estimate, find the expected number of claims in the first 3 months of year 6.

**Solution.**

The mle estimate of $\lambda$, the Poisson parameter per exposure is

$$
\begin{array}{l}
\tilde{\lambda} = \frac{\text{total number of events observed}}{\text{number of exposures}} \\
= \frac{100 + 120 + 160 + 180 + 200}{1200 + 1300 + 1500 + 1600 + 1800} \\
= \frac{760}{7400} = .1027.
\end{array}
$$

This is the estimated expected number of claims per exposure for one year. The expected number of claims (Poisson parameter) per exposure for 3 months is

$\frac{1}{4}(.1027) = .02568$. For 2000 exposures, there will be $2000(.02568) = 51.4$ expected claims.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 421 -->

Section 25 MLE Applied To FAM Table Distributions

## 25.9 Binomial Distribution $m, q$

- The probability function of the binomial distribution with parameters $m$ and $q$ is $p_k = P[N = k] = \binom{m}{k} q^k (1 - q)^{m - k}$. If an experiment is performed $m$ times, independent of one another, and $q$ is the probability of a "successful event" on a particular trial, then $p_k$ is the probability of exactly $k$ successes in the $m$ trials. The mean and variance of $N$ are $E[N] = mq$, $Var[N] = mq(1 - q)$. If the sample variance is larger than the sample mean, then the binomial distribution will not be a good model for the data.

A data sample would consist of $x_{1}, x_{2}, \ldots, x_{j}$, where each $x_{i}$ is a number from 0 to $m$, indicating the number of "successes" in the $i$th group of $m$ trials. As an example, consider the number of heads occurring in 10 flips of a fair coin; this number has a binomial distribution with $m = 10$ and $q = .5$. Each $x_{i}$ would be a number from 0 to 10, indicating the number of heads that turned up in the $i$th group of 10 coin flips. If the 10-coin flip process was repeated 25 times, the data would be $x_{1}, x_{2}, \ldots, x_{25}$. We could then determine the number of groups in which 0 heads turned up, $n_{0}$, the number of groups in which 1 head turned up, $n_{1}$, ..., and the number of groups in which 10 heads turned up, $n_{10}$, and $n_{0} + n_{1} + \cdots + n_{10} = 25$, the total number of groups of 10 flips that were conducted. The total number of heads from all of the 250 coin flips is equal to $(0)n_{0} + (1)n_{1} + \cdots + (10)n_{10} = \sum_{k=0}^{10} kn_{k}$.

**Estimation if $m$ is known or given:** If $m$ is known and the data set is $n_0, n_1, \ldots, n_m$, then the

$$
\text{mle of } q \text{ is } \hat{q} = \frac{1}{m} \frac{\sum_{k=0}^{m} kn_k}{\sum_{k=0}^{m} n_k} = \frac{\sum_{i=1}^{j} x_i}{mj} = \frac{\text{total number of heads}}{\text{total number of coin tosses}}. \tag{25.9}
$$

## 25.10 Negative Binomial Distribution

- The probability function of the negative binomial random variable $N$ with parameters $r > 0$ and $\beta > 0$ is $p_k = P[N = k] = \binom{k+r-1}{k} \left( \frac{1}{1+\beta} \right)^r \left( \frac{\beta}{1+\beta} \right)^k$, $k = 0,1,2,\ldots$, where $\binom{x}{k} = \frac{(x)(x-1)\cdots(x-k+1)}{k!} = \frac{\Gamma(x+1)}{\Gamma(k+1)\Gamma(x-k+1)}$ for integer $k \geq 0$, and any real $x$.

The mean and variance of $N$ are $E[N] = r\beta$, $Var[N] = r\beta(1 + \beta)$.

For estimation we assume that the data available is similar to the Poisson case. The total number of observations is $n = n_0 + n_1 + \cdots + n_j$, where $j$ is the largest observed integer value, and $n_k$ is the number of observations for which $N = k$.

If $\frac{1}{n} \sum_{k=0}^{j} k^2 \times n_k - \left( \frac{1}{n} \sum_{k=0}^{j} k \times n_k \right)^2 < \frac{1}{n} \sum_{k=0}^{j} k \times n_k$, then the negative binomial model is not a good representation for the data, since the empirical variance is smaller than the empirical mean and results in a moment estimate for $\beta$ that is $< 0$.

- **Maximum likelihood estimates of $r$ and $\beta$:** The mle equations are

$$
\tilde{r} \widehat{\beta} = \bar{x} = \frac{1}{n} \sum_{k=0}^{j} k \times n_k \text{ and } \ln(1 + \widehat{\beta}) = \ln\left(1 + \frac{\bar{x}}{\tilde{r}}\right) = \frac{1}{n} \sum_{k=0}^{j} n_k \left( \sum_{m=0}^{k-1} \frac{1}{\tilde{r} + m} \right). \tag{25.10}
$$

The second of these equations is solved numerically for $\tilde{r}$, but if $r$ is given, then $\hat{\beta} = \frac{\bar{X}}{r}$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 422 -->

Section 25 Problem Set
407

# Section 25 Problem Set

## MLE Applied To FAM Table Distributions

Questions 1 to 7 are based on the following random sample of 12 data points from a population distribution $X$: 7, 12, 15, 19, 26, 27, 29, 29, 30, 33, 38, 53

1. ☑ For the inverse exponential distribution, use the maximum likelihood estimate of the parameter to estimate the probability $P[X > 20]$.

(A) 0.63
(B) 0.67
(C) 0.71
(D) 0.75
(E) 0.79

2. ☑ For the normal distribution, use the maximum likelihood estimates of the parameters to estimate the distribution variance.

(A) 100
(B) 110
(C) 120
(D) 130
(E) 140

3. ☑ For the lognormal distribution, use the maximum likelihood estimates of the parameters to estimate the distribution variance.

(A) Less than 200
(B) At least 200, but less than 250
(C) At least 250, but less than 300
(D) At least 300, but less than 350
(E) At least 350

4. ☑ For the Inverse Pareto distribution with $\theta = 70$, maximum likelihood estimation is applied to estimate the parameter $\tau$. Find the estimated probability $P[X \leq 28]$ based on the mle estimate.

(A) 0.2
(B) 0.3
(C) 0.4
(D) 0.5
(E) 0.6

5. ☑ For the Gamma distribution with $\alpha = 3$, maximum likelihood estimation is applied to estimate the parameter $\theta$. Find the estimated variance of the distribution based on the mle estimate of $\theta$.

(A) Less than 200
(B) At least 200, but less than 250
(C) At least 250, but less than 300
(D) At least 300, but less than 350
(E) At least 350

6. ☑ For the Inverse Gamma distribution with $\alpha = 3$, maximum likelihood estimation is applied to estimate the parameter $\theta$. Find the estimated variance of the distribution based on the mle estimate of $\theta$.

(A) Less than 200
(B) At least 200, but less than 250
(C) At least 250, but less than 300
(D) At least 300, but less than 350
(E) At least 350

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 423 -->

Section 25 MLE Applied To FAM Table Distributions

7. ☐ For the Inverse Weibull distribution with $\tau = 0.5$, maximum likelihood estimation is applied to estimate the parameter $\theta$. Find the estimated probability $P[X > 30]$ using the mle parameter estimates.

(A) 0.6
(B) 0.7
(C) 0.8
(D) 0.9
(E) 1.0

Questions 8 and 9 are based on the following random sample of claim frequencies that occurred during a 100 day period: $n_0 = 30$, $n_1 = 35$, $n_2 = 20$, $n_3 = 10$, $n_4 = 5$

8. ☐ If the number of claims per day follows a Poisson distribution, find the estimated mean of the distribution using maximum likelihood estimation.

(A) 0.75
(B) 1.00
(C) 1.25
(D) 1.50
(E) 1.75

9. ☐ If the number of claims per day follows a binomial distribution with $m = 4$, find the estimated variance of the distribution using maximum likelihood estimation.

(A) 0.75
(B) 0.86
(C) 0.99
(D) 1.10
(E) 1.21

10. ☐ You are given:

(i) A hospital liability policy has experienced the following numbers of claims over a 10-year period: 10 2 4 0 6 2 4 5 4 2
(ii) Numbers of claims are independent from year to year.
(iii) You use the method of maximum likelihood to fit a Poisson model.

Determine the estimated coefficient of variation of the estimator of the Poisson parameter.

(A) 0.10
(B) 0.16
(C) 0.22
(D) 0.26
(E) 1.00

11. ☐ You are given:

(i) The distribution of the number of claims per policy during a one-year period for 10,000 insurance policies is:

|  Number of Claims per Policy | Number of Policies  |
| --- | --- |
|  0 | 5000  |
|  1 | 5000  |
|  2 or more | 0  |

(ii) You fit a binomial model with parameters $m$ and $q$ using the method of maximum likelihood.

Determine the maximum value of the loglikelihood function when $m = 2$.

(A) -10,397
(B) -7,781
(C) -7,750
(D) -6,931
(E) -6,730

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 424 -->

Section 25 Problem Set
409

12. ☑ A random sample of size 6 is from a lognormal distribution with $\mu = 10$. The sample values are 200, 3000, 8000, 60,000, 60,000, 160,000. Find the mle of $\sigma$.

(A) Less than 3.0
(B) At least 3.0, but less than 3.5
(C) At least 3.5, but less than 4.0
(D) At least 4.0, but less than 4.5
(E) At least 4.5

13. ☑ You are given the following:

- A random sample of claim amounts: 8,000 10,000 12,000 15,000
- Claim amounts follow an inverse exponential distribution, with parameter $\theta$.

Calculate the maximum likelihood estimator for $\theta$.

(A) Less than 9,000
(B) At least 9,000, but less than 10,000
(C) At least 10,000, but less than 11,000
(D) At least 11,000, but less than 12,000
(E) At least 12,000

14. ☑ Let $x_1, x_2, \ldots, x_n$ and $y_1, y_2, \ldots, y_m$ denote independent random samples of losses from Region 1 and Region 2, respectively. Single parameter Pareto distributions with $\theta = 1$, but different values of $\alpha$, are used to model losses in these regions. Past experience indicates that the expected value of losses in Region 2 is 1.5 times the expected value of losses in Region 1. You intend to calculate the maximum likelihood estimate of $\alpha$ for Region 1, using the data from both regions. Which of the following equations must be solved?

(A) $\frac{n}{\alpha} - \Sigma \ln(x_i) = 0$
(B) $\frac{n}{\alpha} - \Sigma \ln(x_i) + \frac{m(\alpha + 2)}{3\alpha} - \frac{2\Sigma \ln(y_i)}{(\alpha + 2)^2} = 0$
(C) $\frac{n}{\alpha} - \Sigma \ln(x_i) + \frac{2m}{3\alpha(\alpha + 2)} - \frac{2\Sigma \ln(y_i)}{(\alpha + 2)^2} = 0$
(D) $\frac{n}{\alpha} - \Sigma \ln(x_i) + \frac{2m}{\alpha(\alpha + 2)} - \frac{6\Sigma \ln(y_i)}{(\alpha + 2)^2} = 0$
(E) $\frac{n}{\alpha} - \Sigma \ln(x_i) + \frac{3m}{\alpha(3 - \alpha)} - \frac{6\Sigma \ln(y_i)}{(3 - \alpha)^2} = 0$

15. ☑ Personal auto property damage claims in a certain region are known to follow the Weibull distribution: $F(x) = 1 - e^{-(x / \theta)^{0.2}}$, $x > 0$

A sample of four claims is 130 240 300 540

The values of two additional claims are known to exceed 1000.

Determine the maximum likelihood estimate of $\theta$.

(A) Less than 300
(B) At least 300, but less than 1200
(C) At least 1200, but less than 2100
(D) At least 2100, but less than 3000
(E) At least 3000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 425 -->

410

Section 25 MLE Applied To FAM Table Distributions

16. ☑ You are given the following 20 bodily injury losses (before the deductible is applied):

|  Loss | Number of losses | Deductible | Policy Limit  |
| --- | --- | --- | --- |
|  750 | 3 | 200 | ∞  |
|  200 | 3 | 0 | 10,000  |
|  300 | 4 | 0 | 20,000  |
|  >10,000 | 6 | 0 | 10,000  |
|  400 | 4 | 300 | ∞  |

Past experience indicates that these losses follow a Pareto distribution with parameters $\alpha$ and $\theta = 10,000$. Determine the maximum likelihood estimate of $\alpha$.

(A) Less than 2.0
(B) At least 2.0, but less than 3.0
(C) At least 3.0, but less than 4.0
(D) At least 4.0, but less than 5.0
(E) At least 5.0

17. ☑ You have observed the following three loss amounts: 186 91 66

Seven other amounts are known to be less than or equal to 60. Losses follow an inverse exponential with distribution function $F(x) = e^{-\theta /x}$, $x > 0$

Calculate the maximum likelihood estimate of the population mode.

(A) Less than 11
(B) At least 11, but less than 16
(C) At least 16, but less than 21
(D) At least 21, but less than 26
(E) At least 26

18. ☑ You are given the following data for the number of claims during a one-year period.

|  Number of Claims | Number of Policies  |
| --- | --- |
|  0 | 157  |
|  1 | 66  |
|  2 | 19  |
|  3 | 4  |
|  4 | 2  |
|  5+ | 0  |
|  Total | 248  |

A geometric distribution is fitted to the data using maximum likelihood estimation.

Let $P =$ probability of zero claims using the fitted geometric model.

A Poisson distribution is fitted to the data using maximum likelihood estimation.

Let $Q =$ probability of zero claims using the fitted Poisson model.

Calculate $|P - Q|$.

(A) 0.00
(B) 0.03
(C) 0.06
(D) 0.09
(E) 0.12

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 426 -->

Section 25 Problem Set
411

19. ☐ For a particular soccer league, the number of goals scored in a single game is modeled as the random variable $X$, which has a geometric distribution with mean $\beta$. Information is available for 50 games that each had at least one goal scored. Of those games, 25 had one goal, 15 had two goals, 5 had three goals and 5 had four goals. Determine the maximum likelihood estimate of $\beta$.

(A) 0.5
(B) 0.6
(C) 0.7
(D) 0.8
(E) 0.9

20. ☐ $X$ has a Poisson distribution with mean $\lambda$ representing the number of claims occurring in one year for an insurance policy. You are given a random sample of numbers of claims, but only for those policies that had two or less claims in a year. You are given data conditional on $X \leq 2$. You have data on 200 policies. 100 of the policies had no claims, 50 had one claim and 50 had two claims. Find the maximum likelihood estimate of $\lambda$.

(A) Less than 1.0
(B) At least 1.0, but less than 1.2
(C) At least 1.2, but less than 1.4
(D) At least 1.4, but less than 1.6
(E) At least 1.6

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 427 -->

Section 25 MLE Applied To FAM Table Distributions

# Section 25 Problem Set Solutions

1. The mle of $\theta$ is $\widehat{\theta} = \frac{n}{\Sigma \frac{1}{x_i}} = \frac{12}{\frac{1}{7} + \frac{1}{12} + \cdots + \frac{1}{53}} = 20.04$.

$$
F(x) = e^{-\theta/x} \cdot P[X > 20] = 1 - e^{-20/20} = 0.632.
$$

Answer A

2. The mle of $\mu$ is $\widehat{\mu} = \bar{x}$ (the sample mean) and the mle of $\sigma^2$ is

$$
\widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} (x_i - \widehat{\mu})^2 = \frac{1}{n} \Sigma x_i^2 - \bar{x}^2 \quad \text{(biased form of sample variance)}.
$$

$$
\widehat{\mu} = 26.5 \cdot \frac{1}{12} \sum_{i=1}^{12} x_i^2 = \frac{1}{12} (7^2 + 12^2 + \cdots + 53^2) = 842.33, \quad \widehat{\sigma^2} = 842.33 - (26.5)^2 = 140.
$$

Answer E

3. The mle of $\mu$ is $\widehat{\mu} = \frac{1}{n} \times \sum_{i=1}^{n} \ln(x_i)$, (sample mean of $\ln x_i$'s) and the mle of $\sigma^2$ is

$$
\widehat{\sigma^2} = \frac{1}{n} \times \sum_{i=1}^{n} [(\ln x_i) - \widehat{\mu}]^2 = \frac{1}{n} \times \Sigma (\ln x_i)^2 - \widehat{\mu}^2 \quad \text{(biased form of sample variance of } \ln x_i \text{'s)}.
$$

$$
\widehat{\mu} = \frac{1}{12} [\ln(7) + \ln(12) + \cdots + \ln(53)] = 3.156.
$$

$$
\widehat{\sigma^2} = \frac{1}{12} [(\ln(7))^2 + (\ln(12))^2 + \cdots + (\ln(53))^2] - (3.156)^2 = 10.242 - (3.156)^2 = 0.279.
$$

The variance of $X$ is $E[X^2] - (E[X])^2 = e^{2\mu + 2\sigma^2} - (e^{\mu + \frac{1}{2}\sigma^2})^2 = e^{2\mu + \sigma^2}(e^{\sigma^2} - 1)$.

The estimate of the variance is $e^{2(3.156) + 0.279}(e^{0.279} - 1) = 234$.

Answer B

4. The mle of $\tau$ is

$$
\widehat{\tau} = \frac{n}{\sum_{i=1}^{n} \ln(x_i + \theta) - \sum_{i=1}^{n} \ln(x_i)} = \frac{12}{[\ln(77) + \ln(82) + \cdots + \ln(123)] - \ln(7) + \ln(12) + \cdots + \ln(53)} = 0.711.
$$

The estimated probability is $P[X \leq 28] = \left(\frac{28}{28 + 70}\right)^{0.711} = 0.41$.

Answer C

5. The mle of $\theta$ is $\widehat{\theta} = \frac{1}{n\alpha} \times \Sigma x_i = 8.833$. The estimated distribution variance is

$$
E[X^2] - (E[X])^2 = \theta^2(\alpha + 1)\alpha - (\theta\alpha)^2 = (8.833)^2(4)(3) - [(8.833)(3)]^2 = 234.
$$

Answer B

6. The mle of $\theta$ is $\widehat{\theta} = \frac{n\alpha}{\Sigma \frac{1}{x_i}} = \frac{12(3)}{\frac{1}{7} + \frac{1}{12} + \cdots + \frac{1}{53}} = 60.1$. The estimated distribution variance is

$$
E[X^2] - (E[X])^2 = \frac{\theta^2}{(\alpha - 1)(\alpha - 2)} - \left(\frac{\theta}{\alpha - 1}\right)^2 = \frac{(60.1)^2}{(3 - 1)(3 - 2)} - \left(\frac{60.1}{3 - 1}\right)^2 = 903.
$$

Answer E

7. The mle of $\theta$ is $\widehat{\theta} = \left(\frac{n}{\sum_{i=1}^{n} \frac{1}{x_i^2}}\right)^{1/\tau} = \left(\frac{12}{\sum_{i=1}^{n} \frac{1}{x_i^2}}\right)^{1/0.5} = 21.8$.

$$
P[X > 30] = 1 - F(30) = 1 - e^{-(21.8/30)^A} = 0.574.
$$

Answer A

8. The mle is $\widehat{\lambda} = \frac{1}{n} \sum_{k=0}^{j} k n_k = \frac{(35)(1) + (20)(2) + (10)(3) + (5)(4)}{100} = 1.25$.

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 428 -->

Section 25 Problem Set Solutions
413

9. The mle estimate of $q$ is $\widehat{q} = \frac{1}{m} \frac{\sum_{k=0}^{m} k n_k}{\sum_{k=0}^{n} n_k} = \frac{1}{4} \times \frac{125}{100} = .3125$.

The estimate variance is $m\widehat{q}(1 - \widehat{q}) = 4(.3125)(.6875) = .859$.

Answer B

10. The mle of the Poisson parameter is $\bar{x}$. The mean of the estimator is $E(\bar{x}) = E(X) = \lambda$, and the variance of the estimator is $Var(\bar{x}) = \frac{Var(X)}{n} = \frac{\lambda}{10}$.

The coefficient of variation of the estimator is $\frac{\sqrt{Var(\bar{x})}}{E(\bar{x})} = \frac{\sqrt{\lambda / 10}}{\lambda} = \frac{1}{\sqrt{10\lambda}}$.

The mle of $\lambda$ is $\bar{x} = 3.9$, so the estimated coefficient of variation is $\frac{1}{\sqrt{10(3.9)}} = .16$.

Answer B

11. When $m$ is given, the maximum likelihood estimate of $q$ is found from $mq = \bar{x}$.

There are 10,000 policies, so $\bar{x} = \frac{X_{1.1} + \cdots + X_{10,000}}{10,000}$, where each $X$ has a binomial distribution with $m = 2$. From the given data set, $\Sigma X_{i} = 5000$, so $\bar{x} = .5$.

Since $m = 2$, we get the mle for $q$ to be $\widehat{q} = \frac{\bar{x}}{2} = .25$.

The likelihood function for a discrete random variable is the product of the probability function values at all the sample points. For the binomial with $m = 2$ and $q = .25$, we have $f(0) = P(X = 0) = (.75)^2 = .5625$, $f(1) = P(X = 1) = 2(.25)(.75) = .375$ and $f(2) = P(X = 2) = (.25)^2 = .0625$. The likelihood function for the 10,000 data points is $(.5625)^{5000}(.375)^{5000}$, since there are 5000 '0's and 5000 '1's. The loglikelihood is $5000\ln (.5625) + 5000\ln (.375) = -7,781$.

Answer B

12. A shortcut to finding mle estimates for the lognormal distribution is the following. Given the sample $x_{1}, \ldots, x_{n}$ we find $y_{1} = \ln x_{1}$, $y_{2} = \ln x_{2}$, $\ldots$, $y_{n} = \ln x_{n}$.

Then the mle of $\mu$ is the sample mean of the $y$-values, and the mle of $\sigma^2$ is the **biased form** of the sample variance of the $y$'s. In this case we are given that $\mu = 10$, so the mle of $\sigma^2$ is $\frac{1}{6}[(\ln 200 - 10)^2 + \dots + (\ln 160,000 - 10)^2] = 5.51$, and the mle of $\sigma$ is $\sqrt{5.51} = 2.35$.

We can also find the mle the conventional way by setting up the likelihood function.

The pdf of the lognormal is $f(x) = \frac{1}{x\sigma\sqrt{2\pi}} \times \exp\left[-\frac{(\ln x - \mu)^2}{2\sigma^2}\right] = \frac{1}{x\sigma\sqrt{2\pi}} \times \exp\left[-\frac{(\ln x - 10)^2}{2\sigma^2}\right]$, which is proportional to $\frac{1}{\sigma} \times \exp\left[-\frac{(\ln x - 10)^2}{2\sigma^2}\right]$ (ignoring multiplicative factors not involving $\sigma$), which has log equal to $-\ln \sigma - \frac{(\ln x - 10)^2}{2\sigma^2}$.

Then, we can maximize $M = \Sigma \left[ -\ln \sigma - \frac{(\ln x_i - 10)^2}{2\sigma^2} \right] = -6 \ln \sigma - \frac{1}{2\sigma^2} \times \Sigma (\ln x_i - 10)^2$

$$
\begin{array}{l}
= -6 \ln \sigma - \frac{1}{2\sigma^2} \times [(\ln 200 - 10)^2 + \dots + (\ln 160,000 - 10)^2] \\
= -6 \ln \sigma - \frac{1}{2\sigma^2} \times (33.05).
\end{array}
$$

Then $\frac{d}{d\sigma}M = -\frac{6}{\sigma} + \frac{33.05}{\sigma^2}$. Setting $\frac{d}{d\sigma}M = 0$ and solving for $\sigma$ results in $\sigma = 2.35$.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 429 -->

414

Section 25 MLE Applied To FAM Table Distributions

13. If $X$ has an inverse exponential distribution parameter $\theta$, then $Y = \frac{1}{X}$ has an exponential distribution with mean $\frac{1}{\theta}$. We transform the given inverse exponential data set of sample $x$'s to sample $y$'s with $y = \frac{1}{x}$. So $\frac{1}{8000}, \frac{1}{10,000}, \frac{1}{12,000}, \frac{1}{15,000}$ is a sample from an exponential distribution with mean $\frac{1}{\theta}$. The mle of $\frac{1}{\theta}$ is $\frac{8000 + 10,000 + 12,000 + 15,000}{4} = .00009375$. The mle of $\theta$ is $\frac{1}{.00009375} = 10,667$.

Answer C

14. The single parameter Pareto distribution with $\theta = 1$ has pdf $f(x) = \frac{\alpha}{x^{\alpha + 1}}$, for $x > 1$, and the mean is $\frac{\alpha}{\alpha - 1}$. Suppose that this is the distribution for Region 1. Then the $\alpha'$ for Region 2 must satisfy the relation $\frac{\alpha'}{\alpha' - 1} = 1.5 \times \frac{\alpha}{\alpha - 1}$, so that $\alpha' = \frac{3\alpha}{\alpha + 2}$.

The log-density for Region 1 is $\ln \alpha - (\alpha + 1) \ln x$, and the log-density for Region 2 is $\ln \alpha' - (\alpha' + 1) \ln y = \ln \left(\frac{3\alpha}{\alpha + 2}\right) - \left(\frac{3\alpha}{\alpha + 2} + 1\right) \ln y = \ln 3 + \ln \alpha - \ln (\alpha + 2) - \left(\frac{3\alpha}{\alpha + 2} + 1\right) \ln y$.

The derivative of the log-density for Region 2 is $\frac{1}{\alpha} - \frac{1}{\alpha + 2} - \frac{6}{(\alpha + 2)^2} \ln y = \frac{2}{\alpha (\alpha + 2)} - \frac{6}{(\alpha + 2)^2} \ln y$. We would then sum the log-densities for Region 1 for all the $x_i'$s ($n$ of them) and the log-densities for Region 2 ($m$ of them). The log-density for Region 2 is only consistent with answer D.

Answer D

15. The pdf of this Weibull with $\tau = .2$ is $f(x) = \frac{.2x - .8x - (x / \theta)^2}{\theta^2}$, its log is $\ln f(x) = \ln .2 - .8 \ln x - .2 \ln \theta - \left(\frac{x}{\theta}\right)^2$, and the derivative of $\ln f(x)$ with respect to $\theta$ is $\frac{d}{d\theta} \ln f(x) = -\frac{2}{\theta} + \frac{3x^2}{\theta^2 x}$.

The derivative of $\ln (1 - F(x))$ is $\frac{d}{d\theta}\ln (1 - F(x)) = \frac{d}{d\theta}\left[-\left(\frac{x}{\theta}\right)^{-2}\right] = \frac{2x^2}{\theta^{1.2}}$.

For the given data points, the derivative of the loglikelihood function is the sum of the derivatives of $\ln f(x)$ for the four given claim amounts plus $2 \times$ the derivative of $\ln [1 - F(1000)]$.

$$
\begin{array}{l}
\frac{d}{d\theta} \ln L = - \frac{.2}{\theta} + \frac{.2 \times 130^2}{\theta^{1.2}} - \frac{.2}{\theta} + \frac{.2 \times 240^2}{\theta^{1.2}} - \frac{.2}{\theta} \\
+ \frac{.2 \times 300^2}{\theta^{1.2}} - \frac{.2}{\theta} + \frac{.2 \times 540^2}{\theta^{1.2}} + 2 \times \frac{.2 \times 1000^2}{\theta^{1.2}} = 0 \text{ (the factor .2 cancels)}
\end{array}
$$

Solving for $\theta$ results in the mle estimate $\theta = 3326$.

An alternative solution makes use of the relation between the Weibull and exponential distributions. If $X$ has a Weibull distribution with $\tau$ known and $\theta$ unknown, then $Z = X^{\tau}$ has an exponential distribution with mean $\theta^{\tau}$. If $x_{1},\ldots,x_{n}$ are sample values from a Weibull distribution with $\tau$ known, then $z_{1} = x_{1}^{\tau},\ldots,z_{n} = x_{n}^{\tau}$ behave like a sample from an exponential distribution with mean $\theta^{\tau}$ (this applies to known $x$-amounts and limit amounts also).

We are given $\tau = .2$, so the values $130^2, 240^2, 300^2, 540^2$ and the two limit values of $1000^2$ are from an exponential distribution with mean $\theta^2$. When a sample from an exponential distribution has uncensored values and censored (limit) values, the mle of the exponential mean is $\frac{\text{sum of all observed values (including limit values)}}{\text{number of uncensored values}}$.

In this case, the mle of $\theta^2$ is $\frac{130^2 + 240^2 + 300^2 + 540^2 + 2 \times 1000^2}{4} = 5.063$, so that the mle of $\theta$ is $(5.063)^5 = 3327$.

Answer E

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 430 -->

Section 25 Problem Set Solutions
415

16. For the Pareto distribution with $\theta$ given, there is a general way to deal with data which is a combination of (i) not-censored and not-truncated (no policy limit or deductible), (ii) right-censored only (policy limit), (iii) left-truncated only (policy deductible), and (iv) right-censored and left-truncated (policy limit and deductible). Because of the relationship between the Pareto and the exponential distributions, the general mle equation of the Pareto with $\theta$ given is $\frac{n}{\alpha} = A + B + C + D$, where

$$
\begin{array}{l}
A = \Sigma \ln \left(\frac{x_i + \theta}{\theta}\right) \text{ for uncensored, non-truncated } x_i, \\
B = \Sigma \ln \left(\frac{u + \theta}{\theta}\right) \text{ for censored at } u \text{ but non-truncated}, \\
C = \Sigma \ln \left(\frac{x_i + \theta}{d + \theta}\right) \text{ for uncensored, but truncated (deductible } d) \text{ loss amount } x_i, \\
D = \Sigma \ln \left(\frac{u + \theta}{d + \theta}\right) \text{ for censored (max. covered loss } u), \text{ and truncated (ded. } d) \text{ loss amount } x_i.
\end{array}
$$

For this problem,

$A = 3\ln \left(\frac{200 + 10,000}{10,000}\right) + 4\ln \left(\frac{300 + 10,000}{10,000}\right)$ (even though there is a policy limit of 10,000 on the first 3 losses in $A$ and a limit of 20,000 on the next 4 losses, since the loss amounts are below the limits they are regarded as uncensored $x$'s and not limit payments $u$'s),

$$
\begin{array}{l}
B = 6 \ln \left(\frac{10,000 + 10,000}{10,000}\right) \text{ (6 limit payments of } 10,000\text{),} \\
C = 3 \ln \left(\frac{750 + 10,000}{200 + 10,000}\right) + 4 \ln \left(\frac{400 + 10,000}{300 + 10,000}\right), \text{ and} \\
D = 0 \text{ (no losses with combined limit and deductible). When we simplify } \frac{14}{\alpha} = A + B + C + D, \text{ we get } \alpha = 3.09.
\end{array}
$$

We can solve the problem from basic principles, but it becomes more tedious.

The pdf for the Pareto with $\theta = 10,000$ is $f(x) = \frac{\alpha \times 10,000^{\alpha}}{(x + 10,000)^{\alpha + 1}}$. The log of the density is $\ln f(x) = \ln \alpha + \alpha \ln 10,000 - (\alpha + 1) \ln (x + 10,000)$,

The log of the density is $\ln f(x) = \ln \alpha + \alpha \ln 10,000 - (\alpha + 1) \ln (x + 10,000)$,

and the log of $1 - F(x)$ is $\ln(1 - F(x)) = \alpha \ln\left(\frac{10,000}{x + 10,000}\right)$.

The derivative with respect to $\alpha$ of $\ln f(x)$ is $\frac{d}{d\alpha} \ln f(x) = \frac{1}{\alpha} + \ln 10,000 - \ln (x + 10,000)$.

The derivative with respect to $\alpha$ of $\ln(1 - F(x))$ is $\ln\left(\frac{10,000}{x + 10,000}\right)$.

For each of the 3 losses of amount 750 with deductible 200, the likelihood function has a factor of the conditional density $f(750|X > 200) = \frac{f(750)}{1 - F(200)}$, and the derivative with respect to $\alpha$ of the log of the conditional density is

$$
\begin{array}{l}
\frac{d}{d\alpha} \left[ \ln f(750) - \ln(1 - F(200)) \right] = \frac{1}{\alpha} + \ln 10,000 - \ln(10,750) - \ln\left(\frac{10,000}{10,200}\right) \\
= \frac{1}{\alpha} + \ln 10,200 - \ln(10,750).
\end{array}
$$

For each of the 3 losses of amount 200 with no deductible (and policy limit 10,000), the likelihood function has a factor of $f(200)$, and the derivative of the log is

$$
\frac{1}{\alpha} + \ln 10,000 - \ln(10,200).
$$

For each of the 4 losses of amount 300 with no deductible (and policy limit 20,000), the likelihood function has a factor of $f(300)$, and the derivative of the log is

$$
\frac{1}{\alpha} + \ln 10,000 - \ln(10,300).
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 431 -->

416
Section 25 MLE Applied To FAM Table Distributions

For each of the 6 losses above 10,000 with non deductible and policy limit 10,000, the likelihood factor is $1 - F(10,000)$, and the derivative of the log of the likelihood factor is $\ln \left(\frac{10,000}{30,000}\right)$.

For each of the 4 losses of amount 400 with deductible 300, the likelihood function has a factor of the conditional density $f(400|X > 300) = \frac{f(400)}{1 - F(300)}$, and the derivative with respect to $\alpha$ of the log of the conditional density is

$$
\begin{array}{l}
\frac {d}{d \alpha} [ \ln f (4 0 0) - \ln (1 - F (3 0 0)) = \frac {1}{\alpha} + \ln 1 0, 0 0 0 - \ln (1 0, 4 0 0) - \ln \left(\frac {1 0 , 0 0 0}{1 0 , 3 0 0}\right) \\
= \frac {1}{\alpha} + \ln 1 0, 3 0 0 - \ln (1 0, 4 0 0).
\end{array}
$$

The derivative of the log likelihood is the sum of all the derivatives listed above, and it is set equal to 0 to solve for the mle of $\alpha$:

$$
\begin{array}{l}
3 \left[ \frac {1}{\alpha} + \ln 1 0, 2 0 0 - \ln 1 0, 7 5 0 \right] + 3 \left[ \frac {1}{\alpha} + \ln 1 0, 0 0 0 - \ln (1 0, 2 0 0) \right] \\
+ 4 \left[ \frac {1}{\alpha} + \ln 1 0, 0 0 0 - \ln (1 0, 3 0 0) \right] + 6 [ \ln 1 0, 0 0 0 - \ln (2 0, 0 0 0) ] \\
+ 4 \left[ \frac {1}{\alpha} + \ln 1 0, 3 0 0 - \ln (1 0, 4 0 0) \right] \\
= \frac {1 4}{\alpha} + 1 3 \ln 1 0, 0 0 0 - 3 \ln 1 0, 7 5 0 - 6 \ln 2 0, 0 0 0 - 4 \ln 1 0, 4 0 0 = 0
\end{array}
$$

Solving for $\alpha$ results in $\alpha = 3.09$.

Answer C

17. From the table of distributions, for the inverse exponential distribution with parameter $\theta$, the mode is $\frac{\theta}{2}$. The pdf of the inverse exponential is $f(x) = \frac{\theta e^{-\theta / x}}{x^2}$, and the log of the pdf is $\ln f(x) = \ln \theta - \frac{\theta}{x} - 2\ln x$, and the derivative of the log of the pdf is $\frac{1}{\theta} - \frac{1}{x}$.

The log of the cdf is $\ln F(x) = -\frac{\theta}{x}$ and the derivative of the log of the cdf is

$$
\frac {d}{d \theta} \ln F (x) = - \frac {1}{x}.
$$

The likelihood function is $L = f(186) \times f(91) \times f(66) \times [F(60)]^7$, the loglikelihood is

$$
\ln L = \ln f (1 8 6) + \ln f (9 1) + \ln f (6 6) + 7 \ln F (6 0).
$$

The derivative of the loglikelihood is

$$
\frac {d}{d \theta} \ln L = \left(\frac {1}{\theta} - \frac {1}{1 8 6}\right) + \left(\frac {1}{\theta} - \frac {1}{9 1}\right) + \left(\frac {1}{\theta} - \frac {1}{6 6}\right) + 7 \left(- \frac {1}{6 0}\right).
$$

Setting $\frac{d}{d\theta}\ln L = 0$ and solving for $\theta$ results in the mle $\widehat{\theta} = 20.25$.

The mle of the mode is $\frac{20.25}{3} = 10.1$.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 432 -->

Section 25 Problem Set Solutions
417

18. For the negative binomial distribution, if $r$ is given, the mle of $\beta$ is $\widehat{\beta} = \frac{\bar{x}}{r}$. The geometric distribution is a negative binomial with $r = 1$.

Therefore, the mle of $\beta$ is $\widehat{\beta} = \bar{x} = \frac{66(1) + 19(2) + 4(3) + 2(4)}{248} = .5$.

Then $P = p_{0} = \frac{1}{1 + \beta} = \frac{1}{1 + .5} = .667$.

For the Poisson distribution with parameter $\lambda$, the mle is $\widetilde{\lambda} = \bar{x} = .5$.

Then $Q = p_{0} = e^{-\lambda} = e^{-.5} = .607$.

Then $|P - Q| = .667 = .607 = .06$.

Answer C

19. The probability function for $X$ is $P[X = k] = \frac{\beta^k}{(1 + \beta)^{1 + k}}$. Since the data is conditional given that $X \geq 1$, the likelihood function uses conditional probabilities of the form

$$
P [ X = k | X \geq 1 ] = \frac {\frac {\beta^ {k}}{(1 + \beta) ^ {1 + k}}}{1 - \frac {1}{1 + \beta}} = \frac {\beta^ {k - 1}}{(1 + \beta) ^ {k}}.
$$

For the given data set, the likelihood function is

$$
L (\beta) = \left[ \frac {\beta^ {1 - 1}}{(1 + \beta) ^ {1}} \right] ^ {2 5} \times \left[ \frac {\beta^ {2 - 1}}{(1 + \beta) ^ {2}} \right] ^ {1 5} \times \left[ \frac {\beta^ {3 - 1}}{(1 + \beta) ^ {3}} \right] ^ {5} \times \left[ \frac {\beta^ {4 - 1}}{(1 + \beta) ^ {4}} \right] ^ {5} = \frac {\beta^ {4 0}}{(1 + \beta) ^ {9 0}}.
$$

Then $\ln L(\beta) = 40 \times \ln \beta - 90 \times \ln (1 + \beta)$, and $\frac{d}{d\beta} \ln L(\beta) = \frac{40}{\beta} - \frac{90}{1 + \beta} = 0$ results in the maximum likelihood estimate of $\widehat{\beta} = 0.8$.

Answer D

20. The conditional probability of $x$ claims given two or less claims is $P[X = x | X \leq 2]$.

This will be $P(X = 0 | X \leq 2] = \frac{e^{-\lambda}}{e^{-\lambda} + \lambda e^{-\lambda} + \frac{\lambda^2 e^{-\lambda}}{2}} = \frac{1}{1 + \lambda + \frac{\lambda^2}{2}}$,

$$
P (X = 1 | X \leq 2) = \frac {\lambda e ^ {- \lambda}}{e ^ {- \lambda} + \lambda e ^ {- \lambda} + \frac {\lambda^ {2} e ^ {- \lambda}}{2}} = \frac {\lambda}{1 + \lambda + \frac {\lambda^ {2}}{2}}, \text{ and}
$$

$$
P (X = 2 | X \leq 2) = \frac {\frac {\lambda^ {2} e ^ {- \lambda}}{2}}{e ^ {- \lambda} + \lambda e ^ {- \lambda} + \frac {\lambda^ {3} e ^ {- \lambda}}{2}} = \frac {\frac {\lambda^ {2}}{2}}{1 + \lambda + \frac {\lambda^ {2}}{2}}.
$$

The likelihood function for the given data is

$$
L (\lambda) = \left(\frac {1}{1 + \lambda + \frac {\lambda^ {2}}{2}}\right) ^ {100} \times \left(\frac {\lambda}{1 + \lambda + \frac {\lambda^ {2}}{2}}\right) ^ {50} \times \left(\frac {\frac {\lambda^ {2}}{2}}{1 + \lambda + \frac {\lambda^ {2}}{2}}\right) ^ {50} = \frac {\lambda^ {150}}{2 ^ {50} \times \left(1 + \lambda + \frac {\lambda^ {2}}{2}\right) ^ {200}}.
$$

Then $\ln L = \ell = 150$ $\ln \lambda -\ln 2^{50} - 200$ $\ln \left(\frac{1}{1 + \lambda + \frac{\lambda^2}{2}}\right)$ and

$\frac{d}{d\lambda}\ell = \frac{150}{\lambda} -\frac{200(1 + \lambda)}{1 + \lambda + \frac{\lambda^2}{2}} = 0$ from which we get $150\times \left(\frac{1}{1 + \lambda + \frac{\lambda^2}{2}}\right) = 200(\lambda +\lambda^2).$

The resulting quadratic equation has roots for $\lambda$ of 0.914 and -1.31.

We reject the negative root.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 433 -->

418
Section 25 MLE Applied To FAM Table Distributions

![img-0.jpeg](_assets/Section 25 MLE Applied To FAM Table Distributions/p433-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
