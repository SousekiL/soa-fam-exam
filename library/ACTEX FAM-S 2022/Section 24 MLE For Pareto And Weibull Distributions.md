<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 24 MLE For Pareto And Weibull Distributions -->



<!-- page 388 -->

# Section 24

# MLE For Pareto And Weibull Distributions

The material in this section relates to Chapter 11 of “Loss Models”. The suggested time frame for this section is 2 hours.

Maximum likelihood estimation can be applied to estimate a parameter (or parameters) in any distribution. We now consider the application of maximum likelihood estimation to the Pareto, single parameter Pareto and Weibull distributions. These distributions are fairly direct transformations of the exponential distribution. As a result of these transformations, we get simplified methods for estimating parameters in these distributions using maximum likelihood estimation relationships for the exponential distribution.

## 24.1 Maximum Likelihood Estimation and Transformations

There are several distributions in the FAM Exam table of distributions that are fairly direct transformations of the exponential distribution. This is a useful observation, because of a rule involving maximum likelihood estimation known as the “invariance principle”. A version of the invariance principle can be stated in the following way. Suppose that the random variable $X$ depends upon parameter $\beta$, and suppose that the random variable $Z = g(X)$ is a transformation of the random variable $X$ (any transformation such as $g(X) = \frac{1}{X}$ or $g(X) = \ln(X)$). Suppose also that $Z$ depends on parameter $\theta = u(\beta)$ (some function of the parameter $\beta$ for $X$). Suppose also that $u$ is a one-to-one function (usually either strictly increasing or strictly decreasing), and the inverse function of $u$ is $v$, so that $v(\theta) = \beta$ (and $v(u(\beta)) = \beta$, the way an inverse function behaves). The invariance principle states that if $\widehat{\beta}$ is the mle of $\beta$, then $u(\widehat{\beta})$ is the mle of $\theta$, and vice versa, so that if $\widehat{\theta}$ is the mle of $\theta$ then $v(\widehat{\theta})$ is the mle of $\beta$.

As an example of this idea, suppose that $X$ is a continuous random variable with pdf $f(x) = \frac{c}{x^{c + 1}}$ for $x > 1$, where $c > 0$. If we consider the transformation $Z = \ln X = g(X)$, then the inverse transformation is $X = e^{Z} = k(Z)$. Using the basic rules for finding the pdf of a transformed random variable (reviewed in Section 3 of this manual), the pdf of $Z$ is

$$
g(z) = f(k(z)) \times k'(z) = \frac{c}{[k(z)]^{c + 1}} \times k'(z) = \frac{c}{e^{z(c + 1)}} \times e^{z} = c e^{-cz}, \text{ for } z > 0
$$

(since $x > 1$, when we find $z = \ln x$, the interval for $z$ is $z > \ln 1 = 0$).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 389 -->

374
Section 24 MLE For Pareto And Weibull Distributions

The pdf $g(z) = ce^{-cz}$ for $z > 0$ is an exponential pdf with mean $\theta = \frac{1}{c}$, i.e., the distribution of $Z = \ln X = g(X)$ is exponential with mean $\theta = \frac{1}{c}$. Suppose that $x_{1}, x_{2}, \ldots, x_{n}$ is a random sample from the distribution of $X$. Then the transformed sample

$$
z_{1} = \ln x_{1},\ z_{2} = \ln x_{2},\ \ldots,\ z_{n} = \ln x_{n}
$$

behaves like a random sample from the exponential distribution with mean $\theta = \frac{1}{c}$. We have seen that for the exponential random variable $Z$ the mle of $\theta$ is

$$
\widehat{\theta} = \frac{\overline{z}}{n} = \frac{z_{1} + z_{2} + \cdots + z_{n}}{n} = \frac{\ln x_{1} + \ln x_{2} + \cdots + \ln x_{n}}{n}.
$$

The invariance principle tells us that since $c = \frac{1}{\theta}$, the mle of $c$ is

$$
\widehat{c} = \frac{1}{\widehat{\theta}} = \frac{n}{\ln x_{1} + \ln x_{2} + \cdots + \ln x_{n}}.
$$

As further explanation, suppose that $X$ is a random variable with parameter $\beta$ and $Z = g(X)$ has an exponential distribution, and the mean of $Z$ is $h(\beta) = \delta$, where $h$ is a one-to-one function, with inverse function $k(\delta) = \beta$. Suppose that we have a random sample for $X$, say $x_{1}, x_{2}, \ldots, x_{n}$. Then we calculate the transformed random sample $z_{1} = g(x_{1}), z_{2} = g(x_{2}), \ldots, z_{n} = g(x_{n})$. The sample of $z$'s behaves like a random sample from the exponential distribution. Since $Z$ has an exponential distribution, the mle of the mean of $Z$ is the sample mean of the $z$'s,

$$
\widetilde{\delta} = \overline{z} = \frac{z_{1} + z_{2} + \cdots + z_{n}}{n} = \frac{g(x_{1}) + g(x_{2}) + \cdots + g(x_{n})}{n}.
$$

Then the mle of $\beta$ is $k(\widetilde{\delta})$. This method may seem theoretically abstract, but it does have some practical application, and when it is applied to several of the distributions in the FAM Exam table in this section and the next, the method should become more clear. In this section we will apply this method to the Pareto, single parameter Pareto and Weibull distributions.

(1) Pareto distribution, parameters $\alpha$ and $\theta$, with $\theta$ given

If $X$ has a Pareto distribution with $\theta$ given, then $Z = g(X) = \ln \left(\frac{X + \theta}{\theta}\right)$

has an exponential distribution with mean $\frac{1}{\alpha} = h(\alpha) = \delta$,

and $\alpha = \frac{1}{\delta} = k(\delta)$ is the inverse function of $h$.

(2) Single parameter Pareto distribution, parameters $\alpha$ and $\theta$, with $\theta$ given

If $X$ has a single Pareto distribution with $\theta$ given, then $Z = g(X) = \ln \left(\frac{X}{\theta}\right)$

has an exponential distribution with mean $\frac{1}{\alpha} = h(\alpha) = \delta$,

and $\alpha = \frac{1}{\delta} = k(\delta)$, is the inverse function of $h$.

(3) Weibull distribution, parameters $\tau$ and $\theta$, with $\tau$ given

If $X$ has a Weibull distribution with $\tau$ given, then $Z = g(X) = X^{\tau}$

has an exponential distribution with mean $\theta^{\tau} = h(\theta) = \delta$,

and $\theta = \delta^{1/\tau} = k(\delta)$ is the inverse function of $h$.

The derivations that these transformations result in exponential distributions can be found in a straightforward way using the transformation technique reviewed in Section 3. For these distributions we will look at the traditional approach to mle, and then look at how the invariance principle described above can be applied to bypass the traditional approach to finding the mle. This can be quite a useful shortcut for these distributions.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 390 -->

24.2 Pareto Distribution $\alpha, \theta$, where $\theta$ is given
375

In general $L(\theta)$ is a product consisting of a factor for each data point. The factors are:

(i) pdf's $f(x_{i})$ for known data,
(ii) survival probabilities $S(u_{i}) = P[X > u_{i}]$ for right-censored (policy limit) data,
(iii) conditional pdf's $f(x_{i}|X > d_{i})$ for left-truncated (policy deductible), and
(iv) conditional survival probabilities $S(u_{i}|X > d_{i})$ for left-truncated and right censored data.

The loglikelihood $l(\theta)$ is a sum of the logs of factors of types (i) to (iv), and the derivative of $l(\theta)$ is a sum of the derivatives of those (logs of the) factors. Any additive (log) factor which does not involve $\theta$ (the parameter being estimated) in $l(\theta)$, will have derivative 0 with respect to $\theta$, and therefore will disappear from the mle equation. This is something to be looking for when applying the traditional mle method. Look for any additive expression in $\ln f(x)$ that does not involve the parameter being estimated. Those additive expressions can be ignored when taking the derivative of $\ell(\theta)$.

## 24.2 Pareto Distribution $\alpha, \theta$, where $\theta$ is given

We noted at the start of this section that if $X$ has a Pareto distribution with $\theta$ given, then $Z = \ln \left(\frac{X + \theta}{\theta}\right)$ has an exponential distribution with mean $\frac{1}{\alpha}$. Therefore, if $x_{1}, x_{2}, \ldots, x_{n}$ is a random sample from the Pareto distribution with parameters $\alpha$ and $\theta$, then

$$
z _ {1} = \ln \left(\frac {x _ {1} + \theta}{\theta}\right), \quad z _ {2} = \ln \left(\frac {x _ {2} + \theta}{\theta}\right), \quad \dots , \quad z _ {n} = \ln \left(\frac {x _ {n} + \theta}{\theta}\right)
$$

is a random sample from an exponential distribution with mean $\delta = \frac{1}{\alpha} = h(\alpha)$. The inverse function of $h$ is $k(\delta) = \frac{1}{\delta} = \alpha$. Then the mle of $\delta = \frac{1}{\alpha}$ is the sample mean of the $z$'s,

$$
\widehat {\delta} = \bar {z} = \frac {1}{n} \Sigma z _ {i} = \frac {1}{n} \Sigma \ln \left(\frac {x _ {i} + \theta}{\theta}\right) = \frac {1}{n} [ \Sigma [ \ln (x _ {i} + \theta) - \ln (\theta) ] ] = \frac {1}{n} [ \Sigma \ln (x _ {i} + \theta) - n \ln (\theta) ].
$$

Applying the invariance principle, the mle of $\alpha$ is

$$
\widehat {\alpha} = \frac {1}{\widehat {\delta}} = \frac {n}{\sum_ {i = 1} ^ {n} \ln \left(x _ {i} + \theta\right) - n \ln (\theta)} \tag {24.1}
$$

(this is $k(\widehat{\delta}) = \frac{1}{\delta}$).

The conventional approach to find the mle of $\alpha$ for the Pareto distribution when $\theta$ is given is as follows. The pdf is $f(x) = \frac{\alpha\theta^{\alpha}}{(x + \theta)^{\alpha + 1}}$. For the random sample $x_{1}, x_{2}, \ldots, x_{n}$, the likelihood function is $L(\alpha, \theta) = \prod_{i=1}^{n} \frac{\alpha\theta^{\alpha}}{(x_{i} + \theta)^{\alpha + 1}} = \frac{\alpha^{n}\theta^{n\alpha}}{\prod_{i=1}^{n}(x_{i} + \theta)^{\alpha + 1}}$, and the loglikelihood function is

$l(\alpha, \theta) = n \ln(\alpha) + n\alpha \ln(\theta) - (\alpha + 1) \sum_{i=1}^{n} \ln(x_i + \theta)$. If $\theta$ is given, then the mle equation is

$$
\frac {d}{d \alpha} l (\alpha) = \frac {n}{\alpha} + n \ln (\theta) - \sum_ {i = 1} ^ {n} \ln (x _ {i} + \theta) = 0, \quad \text{from which we get} \quad \widehat {\alpha} = \frac {n}{\sum_ {i = 1} ^ {n} \ln (x _ {i} + \theta) - n \ln (\theta)}.
$$

This is the same as the mle found by the transformation method above.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 391 -->

Section 24 MLE For Pareto And Weibull Distributions

Example 24.1. A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

$X$ has a Pareto distribution with $\theta = 10$. Find the maximum likelihood estimate of $\alpha$ and the maximum likelihood estimate of $P(X \leq 10)$.

**Solution.**

Using the transformation $Z = \ln \left(\frac{X + \theta}{\theta}\right)$, the transformed sample is

$$
z_1 = \ln \left(\frac{3 + 10}{10}\right) = \ln (3 + 10) - \ln (10), \dots, z_8 = \ln \left(\frac{35 + 10}{10}\right) = \ln (35 + 10) - \ln (10).
$$

This transformed sample is from an exponential distribution with a mean of $\frac{1}{\alpha}$ and therefore the mle of $\frac{1}{\alpha}$ is

$$
\bar{x} = \frac{[\ln(3 + 10) + \dots + \ln(35 + 10)] - 8 \ln(10)}{8},
$$

so the mle of $\alpha$ is

$$
\bar{\alpha} = \frac{1}{\bar{\delta}} = \frac{8}{[\ln(3 + 10) + \dots + \ln(35 + 10)] - 8 \ln(10)} = 1.26.
$$

The estimate of $P[X \leq 10]$ is $1 - \left(\frac{10}{10 + 10}\right)^{1.26} = .582$. Note that we use the mle of $\alpha$ in calculating the probability.

If $\theta$ is not given, then maximum likelihood estimation for both $\alpha$ and $\theta$ in the Pareto distribution may be quite complicated and may require numerical approximation to solve.

The transformation method applied above to estimate $\alpha$ for the Pareto distribution for which $\theta$ is given can be generalized to the case in which data is right-censored and/or left-truncated.

In Section 23, for the exponential distribution with mean $\lambda$, we grouped data into four categories:

- Category 1: data value $x_i$, no deductible ($d_i = 0$), no limit ($u_i = \infty$),
- Category 2: data value $u_i$, no deductible ($d_i = 0$), policy limit $u_i < \infty$,
- Category 3: data value $x_i$ before deductible $d_i > 0$, no policy limit, and
- Category 4: maximum covered loss $u_i$ before deductible $d_i > 0$, (policy limit $u_i - d_i$)

The mle of the exponential mean $\lambda$ was $\bar{\lambda} = \frac{C_1 + C_2 + C_3 + C_4}{n_1 + n_3}$, where

- $C_1$ = the sum of the $x_i$'s in Category 1,
- $C_2$ = the sum of the $u_i$'s in Category 2,
- $C_3$ = the sum of the $x_i - d_i$'s (after deductible is applied) in Category 3,
- $C_4$ = the sum of the $u_i - d_i$'s (after deductible is applied) in Category 4,
- $n_1$ = number of data points in Category 1, and
- $n_3$ = number of data points in Category 3.

($n_1 + n_3$ is the total number of non-censored data points)

We can adapt this to the Pareto distribution for which data is categorized in exactly the same way. Suppose that we have a data set for the Pareto distribution for which $\theta$ is known, and the data set has been separated into the four categories of data listed above. We want to find the mle of $\alpha$. We apply the following transformations to the data categories:

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 392 -->

24.2 Pareto Distribution $\alpha, \theta$, where $\theta$ is given
377

Category 1: $z_i = \ln \left(\frac{x_i + \theta}{\theta}\right)$

Category 2: $v_i = \ln \left(\frac{u_i + \theta}{\theta}\right)$

Category 3: $w_i = \ln \left(\frac{x_i + \theta}{d_i + \theta}\right)$

Category 4: $y_i = \ln \left(\frac{u_i + \theta}{d_i + \theta}\right)$

These transformed values behave like values from an exponential distribution with mean $\frac{1}{\alpha}$.

The maximum likelihood estimate of $\frac{1}{\alpha}$ is $\frac{C_1 + C_2 + C_3 + C_4}{n_1 + n_3}$, where the $C$ and $n$ factors are defined in the same way as they were for the exponential distribution case: $C_1$ is the sum of the $z_i$'s, $C_2$ is the sum of the $v_i$'s, etc. Note that $n_1 + n_3$ is the number of uncensored values in the data set.

$$
\text{The mle of } \alpha \text{ is } \hat{\alpha} = \frac{n_1 + n_3}{C_1 + C_2 + C_3 + C_4}. \tag{24.2}
$$

The estimate of $\alpha$ in Equation 24.1 is a special case in which all data points are in Category 1.

It is possible to derive the estimator in Equation 24.2 using the conventional approach of setting up the likelihood function. The comments after the next example outline how to derive this estimator.

Example 24.2. $X$ has a Pareto distribution with $\theta = 20$. For each of the following data sets, find the maximum likelihood estimate of $\alpha$.

(a) Data Set 1: Combination of exact data points and right-censored (limit payment) data points. For this data set, the exact known data values are $x_1 = 3, x_2 = 5, x_3 = 12, x_4 = 18$, and the right-censored (limit) values are two limit payments of limit amount $u = 20$.

(b) Data Set 2: Left truncated data, ordinary deductible of $d = 5$. For this data set, ground up losses are $x_1 = 7, x_2 = 9, x_3 = 15, x_4 = 21$.

(c) Data Set 3: Combined left-truncated and right-censored payments after ordinary deductible of $d = 5$. For this data set, the maximum covered loss is $u = 30$, so policy limit is 25. Ground up losses for this data set are $x_1 = 9, x_2 = 12, x_3 = 20, x_4 = 27$, and there are two limit payments of 25 each based on two losses greater than the maximum covered loss of 30.

Solution.

(a) There are 4 Category 1 data points, and 2 Category 2 data points.

$$
\begin{aligned}
C_1 &amp;= \sum \ln \left(\frac{x_i + \theta}{\theta}\right) = \sum \left(\frac{x_i + 20}{20}\right) \\
&amp;= \ln \left(\frac{3 + 20}{20}\right) + \ln \left(\frac{5 + 20}{20}\right) + \ln \left(\frac{12 + 20}{20}\right) + \ln \left(\frac{18 + 20}{20}\right) = 1.4748
\end{aligned}
$$

$$
C_2 = \sum \ln \left(\frac{u_i + \theta}{\theta}\right) = 2 \times \ln \left(\frac{20 + 20}{20}\right) = 1.3863
$$

There are 4 non-censored observations. The mle of $\alpha$ is $\hat{\alpha} = \frac{4}{1.4748 + 1.3863} = 1.40$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 393 -->

Section 24 MLE For Pareto And Weibull Distributions

(b) This data set contains only Category 3 data (no censoring), with $d = 5$ and 4 data points.
$$
C_3 = \sum \ln \left(\frac{x_i + \theta}{d_i + \theta}\right) = \sum \ln \left(\frac{x_i + 20}{5 + 20}\right) = \ln \left(\frac{7 + 20}{5 + 20}\right) + \ln \left(\frac{9 + 20}{5 + 20}\right) + \ln \left(\frac{21 + 20}{5 + 20}\right) = 1.0565
$$
There are 4 non-censored observations. The mle of $\alpha$ is $\hat{\alpha} = \frac{4}{1.0565} = 3.79$.

(c) All data points in this data set are truncated, 4 of them are non-censored (Category 3), and 2 of them are censored (Category 4).
$$
C_3 = \sum \ln \left(\frac{x_i + \theta}{d_i + \theta}\right) = \sum \ln \left(\frac{x_i + 20}{5 + 20}\right) = \ln \left(\frac{9 + 20}{5 + 20}\right) + \ln \left(\frac{12 + 20}{5 + 20}\right) + \ln \left(\frac{20 + 20}{5 + 20}\right) + \ln \left(\frac{27 + 20}{5 + 20}\right) = 1.4966
$$
$$
C_4 = \sum \ln \left(\frac{u_i + \theta}{d_i + \theta}\right) = 2 \times \ln \left(\frac{30 + 20}{5 + 20}\right) = 1.3863.
$$
The number of non-censored observations is 4.
The mle of $\alpha$ is $\hat{\alpha} = \frac{4}{1.4966 + 1.3863} = 1.39$.

In Example 24.2, the policy limits were the same for all data points in Data Set 1, and the deductibles were the same for all data points in Data Set 2. The method presented here can be applied if the limits and deductibles differ from one policy to another.

The following comments on the mle of $\alpha$ for the Pareto distribution when $\theta$ is known are provided as theoretical background, and may be skipped or reviewed later.

Each data point in a data set contributes a factor to the likelihood function $L$ for a maximum likelihood estimation. For the Pareto distribution, we consider the four data point categories described above.

Category 1 data point: no censoring and no truncation, a known loss amount $x_i$. The factor in $L$ is $f(x_i) = \frac{\alpha \theta^{\alpha}}{(x_i + \theta)^{\alpha + 1}}$, and the corresponding factor in $\ln L$ is $\ln \alpha + \alpha \ln \theta - (\alpha + 1) \ln (x_i + \theta)$.

Category 2 data point: right-censoring but no truncation, loss is above limit amount $u_i$ (payment is $u_i$). The factor in $L$ is $P[X > u_i] = 1 - F(u_i) = \left(\frac{\theta}{u_i + \theta}\right)^{\alpha}$, and the corresponding factor in $\ln L$ is $\alpha \ln \theta - \alpha \ln (u_i + \theta)$.

Category 3 data point: truncation but no censoring, a known loss amount $x_i$ before the policy deductible $d_i$ is applied. The factor in $L$ is

$$
f(x_i \mid X > d_i) = \frac{f(x_i)}{1 - F(d_i)} = \frac{\alpha \theta^{\alpha}}{(x_i + \theta)^{\alpha + 1}} / \left(\frac{\theta}{d_i + \theta}\right)^{\alpha} = \frac{\alpha (d_i + \theta)^{\alpha}}{(x_i + \theta)^{\alpha + 1}},
$$

and the corresponding factor in $\ln L$ is $\ln \alpha + \alpha \ln (d_i + \theta) - (\alpha + 1) \ln (x_i + \theta)$.

Category 4 data point: both truncation and censoring for Category 4 data points, loss is above maximum covered loss amount $u_i$ before the policy deductible $d_i$ is applied (payment is $u_i - d_i$). The factor in $L$ is

$$
P(X > u_i \mid X > d_i) = \frac{1 - F(u_i)}{1 - F(d_i)} = \left(\frac{\theta}{u_i + \theta}\right)^{\alpha} / \left(\frac{\theta}{d_i + \theta}\right)^{\alpha} = \frac{(d_i + \theta)^{\alpha}}{(u_i + \theta)^{\alpha}},
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 394 -->

24.3 Single Parameter Pareto Distribution, $\alpha, \theta$, where $\theta$ is given
379

and the corresponding factor in $\ln L$ is $\alpha \ln (d_i + \theta) - \alpha \ln (u_i + \theta)$.

The loglikelihood is the sum of the log factors over all data points.

$\Sigma \left[\ln \alpha + \alpha \ln \theta - (\alpha + 1) \ln (x_i + \theta)\right]$ is the sum over all Category 1 points.

$\Sigma \left[\alpha \ln \theta - \alpha \ln (u_i + \theta)\right]$ is the sum over all Category 2 points.

$\Sigma \left[\ln \alpha + \alpha \ln (d_i + \theta) - (\alpha + 1) \ln (x_i + \theta)\right]$ is the sum over all Category 3 points.

$\Sigma \left[\alpha \ln (d_i + \theta) - \alpha \ln (u_i + \theta)\right]$ is the sum over all Category points.

Then we differentiate the loglikelihood function with respect to $\alpha$, and we get four sums.

The sum over all Category 1 points is $\frac{n_1}{\alpha} + \Sigma \left[\ln \theta - \ln (x_i + \theta)\right] = \frac{n_1}{\alpha} - C_1$.

The sum over all Category 2 points is $\Sigma \left[\ln \theta - \ln (u_i + \theta)\right] = -C_2$.

The sum over all Category 3 points is $\frac{n_3}{\alpha} + \Sigma \left[\ln (d_i + \theta) - \ln (x_i + \theta)\right] = \frac{n_1}{\alpha} - C_3$.

The sum over all Category 4 points is $\Sigma \left[\ln (d_i + \theta) - \ln (u_i + \theta)\right] = -C_4$.

When we set the sum equal to 0, we get the mle equation

$$
\frac{n_1 + n_3}{\alpha} - (C_1 + C_2 + C_3 + C_4) = 0.
$$

This is the same as the mle equation stated above.

Knowing the mle equation 24.2 is probably sufficient for exam purposes, so the additional explanation is probably an unnecessary amount of detail for this method.

# 24.3 Single Parameter Pareto Distribution, $\alpha, \theta$, where $\theta$ is given

The mle of $\alpha$ for the single parameter Pareto distribution can be found using a method that is very similar to the method described for the two parameter Pareto.

Suppose that we have a data set for the single parameter Pareto distribution for which $\theta$ is known, and the data set has been separated into the four categories of data listed earlier. We want to find the mle of $\alpha$. We apply the following transformations to the data categories:

Category 1: $z_i = \ln \left(\frac{x_i}{\theta}\right)$

Category 2: $v_i = \ln \left(\frac{u_i}{\theta}\right)$

Category 3: $w_i = \ln \left(\frac{x_i}{d_i}\right)$

Category 4: $y_i = \ln \left(\frac{u_i}{d_i}\right)$ (24.3)

These transformed values behave like values from an exponential distribution with mean $\frac{1}{\alpha}$.

The maximum likelihood estimate of $\frac{1}{\alpha}$ is $\frac{C_1 + C_2 + C_3 + C_4}{n_1 + n_3}$, where the $C$ and $n$ factors are defined in the same way as the were for the exponential distribution case. Note that $n_1 + n_3$ is the number of uncensored values in the data set.

$$
\text{The mle of } \alpha \text{ is } \hat{\alpha} = \frac{n_1 + n_3}{C_1 + C_2 + C_3 + C_4} \tag{24.4}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 395 -->

Section 24 MLE For Pareto And Weibull Distributions

The form of the transformed data set is similar to the two parameter Pareto, but we have eliminated the “+θ” factors from the two parameter Pareto transformed values. It is possible to derive this estimator using the conventional approach of setting up the likelihood function.

Example 24.3. A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

$X$ has a Single Parameter Pareto distribution with $\theta = 2$. Find the maximum likelihood estimate of $\alpha$ and the maximum likelihood estimate of $P(X \leq 10)$.

**Solution.**

Using the transformation $Z = \ln \left(\frac{X}{\theta}\right)$, the transformed sample is

$$
z_1 = \ln \left(\frac{3}{2}\right), \dots, z_8 = \ln \left(\frac{35}{2}\right).
$$

This transformed sample is from an exponential distribution with a mean of $\frac{1}{\alpha}$.

The mle of $\frac{1}{\alpha}$ is $\frac{\ln\left(\frac{3}{2}\right) + \cdots + \ln\left(\frac{35}{2}\right)}{8}$, so the mle of $\alpha$ is $\widehat{\alpha} = \frac{8}{\ln\left(\frac{3}{2}\right) + \cdots + \ln\left(\frac{35}{2}\right)} = .60$.

The estimate of $P(X \leq 10)$ is $1 - \left(\frac{2}{10}\right)^{.6} = .619$.

Example 24.4. $X$ has a single Pareto distribution with $\theta = 2$. Find the maximum likelihood estimate of $\alpha$ for each of the same three data sets as in Example 24.2.

**Solution.**

(a) There are 4 Category 1 data points, and 2 Category 2 data points.

$$
C_1 = \Sigma \ln \left(\frac{x_1}{\theta}\right) = \Sigma \ln \left(\frac{x_2}{2}\right) = \ln \left(\frac{3}{2}\right) + \ln \left(\frac{5}{2}\right) + \ln \left(\frac{12}{2}\right) + \ln \left(\frac{18}{2}\right) = 5.3107,
$$

$$
C_2 = \Sigma \ln \left(\frac{u_1}{\theta}\right) = 2 \times \ln \left(\frac{20}{2}\right) = 4.6052.
$$

The number of non-censored observations is 4.

The mle of $\alpha$ is $\widehat{\alpha} = \frac{4}{5.3107 + 4.6052} = .40$.

(b) This data set contains only Category 3 data (no censoring), with $d = 5$ and 4 data points. $C_3 = \Sigma \ln \left(\frac{x_1}{d_1}\right) = \Sigma \ln \left(\frac{x_2}{5}\right) = \ln \left(\frac{7}{5}\right) + \ln \left(\frac{9}{5}\right) + \ln \left(\frac{15}{5}\right) + \ln \left(\frac{21}{5}\right) = 3.4580$

There are 4 non-censored payments. The mle of $\alpha$ is $\widehat{\alpha} = \frac{4}{3.4580} = 1.16$.

(c) All data points in this data set are truncated, 4 of them are non-censored (Category 3), and 2 of them are censored (Category 4).

$$
C_3 = \Sigma \left(\frac{x_1}{d_1}\right) = \Sigma \left(\frac{x_2}{5}\right) = \ln \left(\frac{9}{5}\right) + \ln \left(\frac{12}{5}\right) + \ln \left(\frac{20}{5}\right) + \ln \left(\frac{27}{5}\right) = 4.5359,
$$

$$
C_4 = \Sigma \ln \left(\frac{u_2}{d_2}\right) = 2 \times \ln \left(\frac{30}{5}\right) = 3.5835
$$

There are 4 non-censored payments. The mle of $\alpha$ is $\hat{\alpha} = \frac{4}{4.5359 + 3.5835} = .49$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 396 -->

24.4 Weibull Distribution, $\tau, \theta$, where $\tau$ is given
381

# 24.4 Weibull Distribution, $\tau, \theta$, where $\tau$ is given

We noted at the start of this section that if $X$ has a Weibull distribution with parameters $\tau$ and $\theta$, and if $Z = X^{\tau}$, then $Z$ has an exponential distribution with mean $\theta^{\tau}$. Therefore, if $x_{1}, x_{2}, \ldots, x_{n}$ is a sample from the Weibull distribution for which $\tau$ is known, then $z_{1} = x_{1}^{\tau}$, $z_{2} = x_{2}^{\tau}$, ..., $z_{n} = x_{n}^{\tau}$ behaves like a sample from the exponential distribution with mean $\theta^{\tau}$. The mle of $\theta^{\tau}$ is the sample mean of the $z$'s, so that $\widehat{\theta}^{\tau} = \frac{1}{n}\sum_{i=1}^{n}x_{i}^{\tau}$. Then applying the invariance principle, the mle of $\theta$ is $\widehat{\theta} = \left(\frac{1}{n}\times\sum_{i=1}^{n}x_{i}^{\tau}\right)^{1/\tau}$.

We now review the conventional approach to finding the mle of $\theta$ for the Weibull distribution for which $\tau$ is known. The pdf is

$$
f(x) = \frac{\tau x^{\tau - 1} e^{-(x/\theta)^{\tau}}}{\theta^{\tau}}.
$$

For the random sample $x_{1}, x_{2}, \ldots, x_{n}$, the likelihood function is

$$
L(\tau, \theta) = \frac{\tau^{n} \times \prod_{i=1}^{n} \left(x_{i}^{T - 1}\right) \times e^{-\frac{1}{\theta^{T}} \times \Sigma x_{i}^{\tau}}}{\theta^{n\tau}},
$$

and

$$
\ln L = l(\tau, \theta) = n \ln(\tau) + (\tau - 1) \times \sum_{i=1}^{n} \ln(x_{i}) - \frac{1}{\theta^{\tau}} \times \sum_{i=1}^{n} x_{i}^{\tau} - n \tau \ln(\theta).
$$

If $\tau$ is given then the mle equation is

$$
\frac{d}{d\theta} l(\theta) = \frac{\tau}{\theta^{\tau + 1}} \times \sum_{i=1}^{n} x_{i}^{\tau} - \frac{n\tau}{\theta} = 0,
$$

from which we get the mle

$$
\widehat{\theta} = \left(\frac{1}{n} \times \sum_{i=1}^{n} x_{i}^{\tau}\right)^{1/\tau},
$$

as before.

Example 24.5. A random sample of $n = 8$ values from distribution of $X$ is given:

$$
3, 4, 8, 10, 12, 18, 22, 35
$$

Assuming that $X$ has a Weibull distribution with $\tau = 1.1$, find the mle of $\theta$ and the mle estimate of $P(X \leq 10)$.

**Solution.**

The transformed sample is $z_{1} = 3^{1.1}$, $z_{2} = 4^{1.1}$, ..., $z_{8} = 35^{1.1}$.

This is a sample from the exponential distribution with mean $\theta^{1.1}$.

The mle of $\theta^{1.1}$ is $\frac{1}{n}\Sigma z_{i} = \frac{1}{8}\Sigma x_{i}^{1.1} = 18.71$, and the mle of $\theta$ is $\widehat{\theta} = 18.71^{1/1.1} = 14.3$.

The estimate of $P[X \leq 10]$ is $1 - e^{-(10/14.3)^{1.1}} = .49$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 397 -->

Section 24 MLE For Pareto And Weibull Distributions

For the Weibull distribution with $\tau$ given, if data is in the form of Category 1 and 2 combined, then we can use the transformation approach to find the mle of $\theta$. We cannot use the transformation approach in the same convenient way for Category 3 or 4 data.

Suppose that we have a data set for the Weibull distribution for which $\tau$ is known, and the data set has been separated into the Category 1 and Category 2 data points. We want to find the mle of $\theta$. We apply the following transformations to the data categories:

Category 1: $z_{i} = x_{i}^{\tau}$, for $x_{i}$ that is not censored or truncated, with, $C_1 = \Sigma z_i$,

and

Category 2: $v_{i} = u_{i}^{\tau}$, for $u_{i}$ that is right-censored (limit payment) but not truncated (no deductible), with $C_2 = \Sigma v_i$

The maximum likelihood estimate of $\pmb{\theta}$ is $\widehat{\pmb{\theta}} = \left(\frac{C_1 + C_2}{n_1}\right)^{1 / \tau}$. (24.6)

Example 24.6. $\mathbf{\Phi} \cdot \mathbf{\Phi} X$ has a Weibull distribution with $\tau = 3$.

Find the maximum likelihood estimate of $\theta$ for the following data set:

known data values are $x_{1} = 3, x_{2} = 5, x_{3} = 12, x_{4} = 18$

and right-censored (limit) values are two limit payments of limit amount $u = 20$.

There is no truncation in the data.

**Solution.**

There are 4 Category 1 data points, and 2 Category 2 data points.

$$
C _ {1} = \Sigma x _ {i} ^ {3} = 3 ^ {3} + 5 ^ {3} + 1 2 ^ {3} + 1 8 ^ {3} = 7, 7 1 2 \text{ and } C _ {2} = 2 \times 2 0 ^ {3} = 1 6, 0 0 0.
$$

Then, the mle of $\theta$ is

$$
\cdot \left(\frac {7 , 7 1 2 + 1 6 , 0 0 0}{4}\right) ^ {1 / 3} = 1 8. 1.
$$

Suppose that we have a data set for the Weibull distribution for which $\tau$ is known, and the data set has been separated into the four categories of data listed earlier. We want to find the mle of $\theta$. We apply the following transformations to the data categories:

Category 1: $z_{i} = x_{i}^{\tau}$ with $C_1 = \Sigma z_i$,

Category 2: $v_{i} = u_{i}^{\tau}$ with $C_2 = \Sigma v_i$,

Category 3: $w_{i} = x_{i}^{\tau} - d_{i}^{\tau}$ with $C_3 = \Sigma w_i$,

Category 4: $y_{i} = u_{i}^{\tau} - d_{i}^{\tau}$ with $C_4 = \Sigma y_i$ (24.7)

Note that for Category 3, $x_{i}$ is the ground up loss amount for policy $i$ before the deductible is applied, and for Category 4, $u_{j}$ is the maximum covered loss for policy $j$ before the deductible is applied.

$$
\text {The mle of} \theta \text {is} \widehat {\theta} = \left[ \frac {C _ {1} + C _ {2} + C _ {3} + C _ {4}}{n _ {1} + n _ {3}} \right] ^ {1 / \tau} \tag {24.8}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 398 -->

24.4 Weibull Distribution, $\tau, \theta$, where $\tau$ is given
383

Example 24.7. $\mathcal{X}$ has a Weibull distribution with $\tau = 2$. For each of the following data sets, find the maximum likelihood estimate of $\alpha$.

(a) Left truncated data, ordinary deductible of $d = 5$. For this data set, ground up losses are $x_{1} = 7$, $x_{2} = 9$, $x_{3} = 15$, $x_{4} = 21$.

(b) Combined left-truncated and right-censored payments after ordinary deductible of $d = 5$. For this data set, the maximum covered loss is $u = 30$, so policy limit is 25. Ground up losses for this data set are $x_{1} = 9$, $x_{2} = 12$, $x_{3} = 20$, $x_{4} = 27$, and there are two limit payments of 25 each based on two losses greater than the maximum covered loss of 30.

Solution.

(a) All four data points are in Category 3 (not censored, but truncated with a deductible of 5).

The mle of $\theta$ is

$$
\widehat{\theta} = \left[ \frac{(7^2 - 5^2) + (9^2 - 5^2) + (15^2 - 5^2) + (21^2 - 5^2)}{4} \right]^{1/2} = 13.19.
$$

(b) Four of the data points are not censored and two are right-censored at $u = 30$.

The mle of $\theta$ is

$$
\widehat{\theta} = \left[ \frac{(9^2 - 5^2) + (12^2 - 5^2) + (20^2 - 5^2) + (27^2 - 5^2) + 2(30^2 - 5^2)}{4} \right]^{1/2} = 27.4.
$$

For the Weibull distribution, if $\tau$ is not given then the estimation of $\theta$ is complicated, and will likely require numerical approximation methods.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 399 -->

Section 24 MLE For Pareto And Weibull Distributions

# Section 24 Problem Set

## MLE For Pareto And Weibull Distributions

Questions 1 to 3 are based on the following random sample of 12 data points from a population distribution $X$: 7, 12, 15, 19, 26, 27, 29, 29, 30, 33, 38, 53

1. ☑ For the Pareto distribution with $\theta = 70$, maximum likelihood estimation is applied to estimate the parameter $\alpha$. Find the estimated mean of the distribution based on the mle estimate of $\alpha$.

(A) 26
(B) 28
(C) 30
(D) 32
(E) 34

2. ☑ For the single parameter Pareto distribution with $\theta = 2$, maximum likelihood estimation is applied to estimate the parameter $\alpha$.

Find the estimated probability $P[X \leq 28]$ based on the mle estimate.

(A) .33
(B) .44
(C) .55
(D) .66
(E) .77

3. ☑ For the Weibull distribution with $\tau = 2$, maximum likelihood estimation is applied to estimate the parameter $\theta$. Find the estimated probability $P[X > 30]$ using the mle parameter estimates.

(A) .30
(B) .32
(C) .34
(D) .36
(E) .38

Questions 4 to 6 are based on the following three data sets.

(a) Policy limit of 20. 8 exact loss amounts: 5, 6, 8, 12, 13, 15, 18, 18, 4 limit payments: 20, 20, 20, 20
(b) Ordinary policy deductible of 5, no policy limit. 10 Insurance payment amounts: 2, 4, 5, 5, 8, 10, 12, 15, 21, 24
(c) Ordinary policy deductible of 5, maximum covered loss of 25 (policy limit 20). 8 insurance payment amounts: 2, 4, 5, 5, 8, 10, 12, 15

4. ☑ For the ground up loss Pareto distribution with $\theta = 20$, maximum likelihood estimation is applied to estimate the parameter $\alpha$. Find the estimated mean of the ground up loss distribution based on the mle estimate of $\alpha$ for each of the three data sets. For data set (b), use the insurance payments to estimate $\alpha$ in the shifted distribution if it is assumed that the shifted distribution is Pareto with $\theta = 20$.

5. ☑ For the single parameter Pareto distribution with $\theta = 2$, maximum likelihood estimation is applied to estimate the parameter $\alpha$. Find the estimated mean of the ground up loss distribution based on the mle estimate of $\alpha$ for each of the three data sets.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 400 -->

Section 24 Problem Set
385

6. ☐ For the Weibull distribution with $r = 2$, maximum likelihood estimation is applied to estimate the parameter $\theta$ in the ground up loss distribution. Find the estimate of the probability $P[x \leq 10]$. For data set (b), use the insurance payments to estimate in the shifted distribution if it is assumed that the shifted distribution is Weibull with $r = 2$.

7. ☐ You are given the following five observations: 521 658 702 819 1217
You use the single-parameter Pareto with cumulative distribution function

$$
F(x) = 1 - \left(\frac{500}{x}\right)^{\alpha}, \quad x > 500, \quad \alpha > 0.
$$

Calculate the maximum likelihood estimate of the parameter $\alpha$.

(A) 2.2
(B) 2.5
(C) 2.8
(D) 3.1
(E) 3.4

8. ☐ You are given:

(i) Losses follow a Single-parameter Pareto distribution with density function

$$
f(x) = \frac{\alpha}{x^{(\alpha + 1)}}, \quad x > 1, \quad 0 < \alpha < \infty,
$$

(ii) A random sample of size five produced three losses with values 3, 6 and 14, and two losses exceeding 25.

Determine the maximum likelihood estimate of $\alpha$.

(A) 0.25
(B) 0.30
(C) 0.34
(D) 0.38
(E) 0.42

9. ☐ You are given:

(i) An insurance company records the following ground-up loss amounts, which are generated by a policy with a deductible of 100: 120 180 200 270 300 1000 2500
(ii) Losses less than 100 are not reported to the company.
(iii) Losses are modeled using a Pareto distribution with parameters $\theta = 400$ and $\alpha$.

Use the maximum likelihood estimate of $\alpha$ to estimate the expected loss with no deductible.

(A) Less than 500
(B) At least 500, but less than 1000
(C) At least 1000, but less than 1500
(D) At least 1500, but less than 2000
(E) At least 2000

10. ☐ The following random sample of size 2 is taken from a Pareto distribution: 18.7, 51.5
We apply the following approach to the maximum likelihood estimation method to estimate $\alpha$ and $\theta$ and $\theta$. A starting estimate of $\theta$ is $\theta_1 = 100$. $\alpha$ is estimated using maximum likelihood estimation.

The value of $\alpha$ found is denoted $\alpha_1$ and it used to find the mle of $\theta$, denoted $\theta_2$.
The value of $\theta_2$ is used to find the next mle of $\alpha$ denoted $\alpha_2$. Find $\alpha_2$.

(A) Less than 3.00
(B) At least 3.00, but less than 3.25
(C) At least 3.25, but less than 3.5
(D) At least 3.5, but less than 3.75
(E) At least 3.75

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 401 -->

386 Section 24 MLE For Pareto And Weibull Distributions

11. ☑ Forty observed losses from a loss distribution have been recorded. 10 of the losses are less than amount 1 and 30 of the losses are at least amount 1. A Pareto distribution with parameters $\alpha = 1$ and $\theta$ (unknown) is being fit to the data $(f(x) = \frac{\theta}{(x + \theta)^2})$.

Find the maximum likelihood estimator of $\theta$.

(A) Less than 0.675
(B) At least 0.675, but less than 0.725
(C) At least 0.725, but less than 0.775
(D) At least 0.775, but less than 0.825
(E) At least 0.825

12. ☑ You are given the following information about a random sample:

(i) The sample size equals five.
(ii) The sample is from a Weibull distribution with $\tau = 2$.
(iii) Two of the sample observations are known to exceed 50, and the remaining three observations are 20, 30 and 45.

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 40
(B) At least 40, but less than 45
(C) At least 45, but less than 50
(D) At least 50, but less than 55
(E) At least 55

13. ☑ You observe the following five ground-up losses from a data set that is truncated from below at 100:

125  150  165  175  250

You fit a ground-up two Parameter Pareto distribution with $\theta = 250$ using maximum likelihood estimation.

Determine the mean of the fitted distribution.

(A) Less than 25
(B) At least 25, but less than 50
(C) At least 50, but less than 75
(D) At least 75, but less than 100
(E) At least 100

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 402 -->

Section 24 Problem Set
387

14. ☑ A sample of ten losses has the following statistics:

$$
\begin{array}{l}
\sum_{i=1}^{10} X^{-2} = 0.00033674 \quad \sum_{i=1}^{10} X^{0.5} = 488.97 \\
\sum_{i=1}^{10} X^{-1} = 0.023999 \quad \sum_{i=1}^{10} X = 31,939 \\
\sum_{i=1}^{10} X^{-0.5} = 0.34445 \quad \sum_{i=1}^{10} X^{2} = 211,498,983 \\
\end{array}
$$

You assume that the losses come from a Weibull distribution with $\tau = 0.5$.

Determine the maximum likelihood estimate of the Weibull parameter $\theta$.

(A) Less than 500
(B) At least 500, but less than 1500
(C) At least 1500, but less than 2500
(D) At least 2500, but less than 3500
(E) At least 3500

15. ☑ $X$ has a Single Parameter Pareto Distribution with pdf $f(x) = \frac{\alpha\theta^{\alpha}}{x^{\alpha+1}}$ for $x > \theta$.

You are given that $\theta = 20$ and a sample of data that has the following characteristics:

- there are 8 sample values that are not censored or truncated, they are 21, 22, 25, 26, 29, 29, 33, 35
- there are 2 sample values right-censored at 30, but not truncated
- there are 4 sample values left-truncated at 25, but not censored: 28, 30, 35, 42
- there are 2 sample values right-censored at 30 and left-truncated at 25

Determine the maximum likelihood estimate of $\alpha$.

(A) 1.9
(B) 2.1
(C) 2.3
(D) 2.5
(E) 2.7

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 403 -->

Section 24 Parametric Models Mle Applied To Pareto And Weibull Distributions

# Section 24 Problem Set Solutions

1. The mle of $\alpha$ is $\widehat{\alpha} = \frac{n}{\sum_{i=1}^{n} \ln(x_i + \theta) - n \ln(\theta)} = \frac{12}{[\ln(77) + \ln(82) + \cdots + \ln(123)] - 12 \ln(70)} = 3.189$.

The estimated mean is then $\frac{\theta}{\alpha - 1} = \frac{70}{3.189 - 1} = 31.98$.

Answer D

2. The mle of $\alpha$ is $\widehat{\alpha} = \frac{n}{\sum_{i=1}^{n} \ln(x_i) - n \ln(\theta)} = \frac{12}{[\ln(7) + \ln(12) + \cdots + \ln(53)] - 12 \ln(2)} = .406$.

The estimated probability is $P[X \leq 28] = 1 - \left(\frac{2}{28}\right)^{.406} = .66$.

Answer D

3. The mle of $\theta$ is $\widehat{\theta} = \left(\frac{1}{n} \times \sum_{i=1}^{n} x_i^\tau\right)^{1/\tau} = \left(\frac{1}{12} \times \sum_{i=1}^{12} x_i^2\right)^{1/2} = (842.33)^{1/2} = 29.02$.

$$
P[X > 30] = 1 - F(30) = e^{-(30/29.02)^2} = .343.
$$

Answer C

4. (a) There are 8 non-censored observations and 4 censored observations.

$$
L(\alpha) = \prod_{i=1}^{8} \frac{\alpha \theta^{\alpha}}{(x_i + \theta)^{\alpha + 1}} \times \left[ \left(\frac{\theta}{u + \theta}\right)^{\alpha} \right]^4.
$$

$$
\ell(\alpha) = 8 \ln \alpha + 12\alpha \ln(\theta) - (\alpha + 1) \sum_{1}^{8} \ln(x_i + \theta) - 4\alpha \ln(u + \theta).
$$

$$
\text{Cat } 1 = \sum_{1}^{8} [\ln(x_i + \theta) - \ln(\theta)] = \sum_{1}^{8} \ln(x_i + 20) - 8 \ln(20), \text{ and}
$$

$$
\text{Cat } 2 = \sum_{1}^{4} [\ln(u_i + \theta) - \ln(\theta)] = 4 \ln(u + 20) - 4 \ln(20).
$$

$$
\frac{d}{d\alpha} \ell(\alpha) = \frac{8}{\alpha} + 12 \ln(\theta) - \sum_{1}^{8} \ln(x_i + \theta) - 4 \ln(u + \theta) = \frac{8}{\alpha} - A - B = 0.
$$

$$
\widehat{\alpha} = \frac{8}{C_1 + C_2} = \frac{8}{\ln(5 + 20) + \ln(6 + 20) + \cdots + \ln(18 + 20) + 4 \ln(20 + 20) - 12 \ln(20)} = 1.25.
$$

The estimated mean of the ground up loss is $\frac{\theta}{\alpha - 1} = \frac{20}{1.25 - 1} = 80$.

(b) There are 10 truncated payments. The ground up loss amounts $(x's)$ are 7, 9, 10, 10, 13, 15, 17, 20, 26, 29.

$$
L(\alpha) = \prod_{i=1}^{10} \left[ \frac{\alpha \theta^{\alpha}}{(x_i + \theta)^{\alpha + 1}} / \left(\frac{\theta}{5 + \theta}\right)^{\alpha} \right] = \frac{\alpha^{10}(5 + \theta)^{10\alpha}}{\prod_{i=1}^{10}(x_i + \theta)^{\alpha + 1}}.
$$

$$
\ell(\alpha) = 10 \ln \alpha + 10\alpha \ln(5 + \theta) - (\alpha + 1) \Sigma \ln(x_i + \theta).
$$

$$
C_3 = \sum_{1}^{10} [\ln(x_i + \theta) - \ln(d_i + \theta)] = \sum_{1}^{10} \ln(x_i + \theta) - 10 \ln(5 + \theta).
$$

$$
\frac{d}{d\alpha} \ell(\alpha) = \frac{10}{\alpha} + 10 \ln(5 + \theta) - \Sigma \ln(x_i + \theta) = \frac{10}{\alpha} - B = 0.
$$

$$
\widehat{\alpha} = \frac{10}{C_3} = \frac{10}{\ln(7 + 20) + \ln(9 + 20) + \cdots + \ln(29 + 20) - 10 \ln(5 + 20)} = 2.99.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 404 -->

Section 24 Problem Set Solutions
389

(c) There are 8 non-censored payments and 2 limit payments. All payments are truncated at with deductible $d = 5$. The 8 ground up loss amounts are 7, 9, 10, 10, 13, 15, 17, 20, and the two maximum covered loss amounts are 25 each.

$$
L = \prod_{i=1}^{8} \left[ \frac{\alpha \theta^{\alpha}}{(x_i + \theta)^{\alpha + 1}} / \left(\frac{\theta}{5 + \theta}\right)^{\alpha} \right] \times \left[ \left(\frac{\theta}{u + \theta}\right)^{\alpha} / \left(\frac{\theta}{5 + \theta}\right)^{\alpha} \right]^2 = \frac{\alpha^8 (5 + \theta)^{10\alpha}}{\left[ \prod_{i=1}^{8} (x_i + \theta)^{\alpha + 1} \right] \times (u + \theta)^{3\alpha}}.
$$

$$
\ell(\alpha) = 8 \ln \alpha + 10\alpha \ln(5 + \theta) - (\alpha + 1) \sum_{1}^{8} \ln(x_i + \theta) - 2 \ln(u + \theta).
$$

$$
C_3 = \sum_{1}^{8} \left[ \ln(x_i + \theta) - \ln(d_i + \theta) \right] = \sum_{1}^{8} \ln(x_i + \theta) - 8 \ln(5 + \theta), \text{ and}
$$

$$
C_4 = \sum_{1}^{2} \left[ \ln(u_i + \theta) - \ln(d_i + \theta) \right] = 2 \ln(25 + \theta) - 2 \ln(5 + \theta)
$$

$$
\frac{d}{d\alpha} \ell(\alpha) = \frac{8}{\alpha} + 10 \ln(5 + \theta) - \sum_{1}^{8} \ln(x_i + \theta) - 2 \ln(u + \theta) = \frac{8}{\alpha} - C - D,
$$

where $w_i$ is summed for all $x_i$ and multiple $u$-values.

Solving $\frac{d}{d\alpha}\ell(\alpha) = 0$ results in

$$
\widehat{\alpha} = \frac{8}{C_3 + C_4} = \frac{8}{\ln(7 + 20) + \ln(9 + 20) + \cdots + \ln(25 + 20) - 10 \ln(5 + 20)} = 2.47.
$$

The estimated mean of the ground up loss is $\frac{\theta}{\alpha - 1} = \frac{20}{2.47 - 1} = 13.6$.

Using the insurance payments $y_i$ in data set (b), the estimate of $\alpha$ in the shifted distribution is $\widehat{\alpha} = \frac{10}{\sum_{i=1}^{n} \ln(y_i + 20) - 10 \ln(20)} = 2.50$.

5. (a) $L(\alpha) = \prod_{i=1}^{8} \frac{\alpha \theta^{\alpha}}{(x_i)^{\alpha+1}} \times \left[ \left(\frac{\theta}{u}\right)^{\alpha} \right]^4$, and $\ell(\alpha) = 8 \ln \alpha + 12\alpha \ln(\theta) - (\alpha + 1) \Sigma \ln(x_i) - 4\alpha \ln(u)$.

$$
C_1 = \Sigma \left[ \ln(x_i) - \ln(\theta) \right] = \Sigma \ln(x_i) - 8 \ln(\theta), \text{ and } C_2 = \Sigma \left[ \ln(u_i) - \ln(\theta) \right] = 4 \ln(u) - 4 \ln(\theta).
$$

$$
\frac{d}{d\alpha} \ell(\alpha) = \frac{8}{\alpha} + 12 \ln(\theta) - \Sigma \ln(x_i) - 4 \ln(u) = \frac{8}{\alpha} - C_1 - C_2.
$$

Solving $\frac{d}{d\alpha}\ell(\alpha) = 0$ results in

$$
\widehat{\alpha} = \frac{8}{C_1 + C_2} = \frac{8}{\ln(5) + \ln(6) + \cdots + \ln(20) - 12 \ln(2)} = .35.
$$

The mean will be infinite since $\widehat{\alpha} < 1$.

(b) There are 10 truncated payments. $L(\alpha) = \prod_{i=1}^{10} \left[ \frac{\alpha \theta^{\alpha}}{(x_i)^{\alpha+1}} / \left(\frac{\theta}{5}\right)^{\alpha} \right] = \frac{\alpha^{10}(5)^{10\alpha}}{\prod_{i=1}^{10} (x_i)^{\alpha+1}}$.

$$
\ell(\alpha) = 10 \ln \alpha + 10\alpha \ln(5) - (\alpha + 1) \Sigma \ln(x_i).
$$

$$
C_3 = \Sigma \left[ \ln(x_i) - \ln(d_i) \right] = \Sigma \ln(x_i) - 10 \ln(d).
$$

$$
\frac{d}{d\alpha} \ell(\alpha) = \frac{10}{\alpha} + 10 \ln(5) - \Sigma \ln(x_i) = \frac{10}{\alpha} - C_3 = 0.
$$

Solving $\frac{d}{d\alpha}\ell(\alpha) = 0$ results in

$$
\widehat{\alpha} = \frac{10}{C_3} = \frac{10}{\ln(7) + \ln(9) + \cdots + \ln(29) - 10 \ln(5)} = .96.
$$

The mean will be infinite.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 405 -->

Section 24 Parametric Models Mle Applied To Pareto And Weibull Distributions

(c) There are 8 non-censored payments and 2 limit payments.

$$
L = \prod_{i=1}^{8} \left[ \frac{\alpha \theta^{\alpha}}{(x_i)^{\alpha+1}} / \left(\frac{\theta}{5}\right)^{\alpha} \right] \times \left[ \left(\frac{\theta}{u}\right)^{\alpha} / \left(\frac{\theta}{5}\right)^{\alpha} \right]^2 = \frac{\alpha^8 (5)^{10\alpha}}{\left[ \prod_{i=1}^{4} (x_i)^{\alpha+1} \right] \times (u)^{3\alpha}}.
$$

$$
\ell(\alpha) = 8 \ln \alpha + 10\alpha \ln(5) - (\alpha + 1) \Sigma \ln(x_i) - 2\alpha \ln(u).
$$

$$
C_3 = \Sigma \left[ \ln(x_i) - \ln(d_i) \right] = \Sigma \ln(x_i) - 8 \ln(d), \text{ and}
$$

$$
C_4 = \Sigma \left[ \ln(u_i) - \ln(d_i) \right] = 2 \ln(u) - 2 \ln(d).
$$

Solving $\frac{d}{d\alpha}\ell(\alpha) = \frac{8}{\alpha} + 10\ln(5) - \Sigma\ln(x_i) - 2\ln(d) = \frac{8}{\alpha} - C_3 - C_4 = 0$ results in

$$
\widehat{\alpha} = \frac{8}{C_3 + C_4} = \frac{8}{\ln(7) + \ln(9) + \cdots + \ln(25) - 10 \ln(5)} = 0.78.
$$

Since $\widehat{\alpha} < 1$ the mean of $X$ is infinite.

6. (a) $L(\theta) = \prod_{i=1}^{8} \frac{\tau x_i^{\tau-1} e^{-(x/\theta)^{\tau}}}{\theta^{\tau}} \times [e^{-(u/\theta)^{\tau}}]^4$.

$\ell(\theta) = 8 \ln \tau + (\tau - 1) \Sigma \ln(x_i) - 8\tau \ln(\theta) - \theta^{-\tau} \Sigma w_i^{\tau}$,

where the $w_i$'s are the 8 $x$'s and the 4 $u$'s.

$$
C_1 = \Sigma x_i^{\tau} \text{ and } C_2 = \Sigma u_i^{\tau} = 4u^{\tau} \cdot \frac{d}{d\theta} \ell(\theta) = -\frac{8\tau}{\theta} - (-\tau)\theta^{-\tau-1}(C_1 + C_2).
$$

Solving $\frac{d}{d\theta}\ell(\theta) = 0$ results in $\widehat{\theta} = \left(\frac{C_1 + C_2}{8}\right)^{1/\tau} = \left[\frac{1}{8}(5^2 + 6^2 + \cdots + 20^2)\right]^{1/2} = 19.1$.

$$
P[X \leq 10] = 1 - e^{-(10/19.1)^2} = 0.24.
$$

(b) $L(\theta) = \prod_{i=1}^{10} \left[ \frac{\tau x_i^{\tau-1} e^{-(x/\theta)^{\tau}}}{\theta^{\tau}} / e^{-(5/\theta)^{\tau}} \right]$.

$$
\ell(\theta) = 10 \ln \tau + (\tau - 1) \Sigma \ln(x_i) - 10\tau \ln(\theta) - \theta^{-\tau} \Sigma (x_i^{\tau} - 5^{\tau}).
$$

$\frac{d}{d\theta}\ell(\theta) = -\frac{10\tau}{\theta} - (-\tau)\theta^{-\tau-1}C_3$. Solving $\frac{d}{d\theta}\ell(\theta) = 0$ results in

$$
\widehat{\theta} = \left[ \frac{C_3}{k} \right]^{1/\tau} = \left[ \left(\frac{1}{10} \Sigma x_i^{\tau}\right) - 5^{\tau} \right]^{1/\tau} = \left[ \frac{1}{10} \left(7^2 + 9^2 + \cdots + 29^2\right) - 5^2 \right]^{1/2} = 16.4
$$

(the number of non-censored values is $k = 10$).

$$
P[X \leq 10] = 1 - e^{-(10/16.4)^2} = 0.31.
$$

(c) $L(\theta) = \prod_{i=1}^{8} \left[ \frac{\tau x_i^{\tau-1} e^{-(x/\theta)^{\tau}}}{\theta^{\tau}} / e^{-(5/\theta)^{\tau}} \right] \times \left[ e^{-(u/\theta)^{\tau}} / e^{-(5/\theta)^{\tau}} \right]^2$.

$\ell(\theta) = 8 \ln \tau + (\tau - 1) \Sigma \ln(x_i) - 8\tau \ln(\theta) - \theta^{-\tau}(C_3 + C_4)$,

for the 10 $w_i$ values, which consist of 8 $x_i$'s and the 2 $u$-values ($u = 25$).

$$
\frac{d}{d\theta}\ell(\theta) = -\frac{8\tau}{\theta} - (-\tau)\theta^{-\tau-1}(C_3 + C_4).
$$

Solving $\frac{d}{d\theta}\ell(\theta) = 0$ results in $-\frac{8\tau}{\theta} + \tau\theta^{-\tau-1}(C_3 + C_4) = 0$, from which we get

$$
\widehat{\theta} = \left[ \frac{C_3 + C_4}{8} \right]^{1/\tau} = \left[ \frac{1}{8} (7^2 + 9^2 + \cdots + 25^2 - 10 \times 5^2) \right]^{1/2} = 17.4.
$$

$$
P[X \leq 10] = 1 - e^{-(10/17.4)^2} = 0.28.
$$

Using the insurance payments $y_i$ in data set (b), the estimate of $\theta$ in the shifted distribution is

$$
\widehat{\theta} = \left( \frac{1}{n} \times \sum_{i=1}^{n} y_i^{\tau} \right)^{1/\tau} = \left[ \frac{1}{10} (2^2 + 4^2 + \cdots + 24^2) \right]^{1/2} = 12.7.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 406 -->

Section 24 Problem Set Solutions
391

7. The likelihood function is $L = \prod_{i=1}^{n} f(x_i | \alpha)$. For this single-parameter Pareto, the pdf is $f(x | \alpha) = F'(x) = \frac{\alpha \times 500^\alpha}{x^{\alpha + 1}}$ for $x > 500$. Based on the 5 given data points, the likelihood function is $L = \prod_{i=1}^{5} \frac{\alpha \times 500^\alpha}{x_i^{\alpha + 1}} = \frac{\alpha^5 \times 500^{5\alpha}}{\prod_{i=1}^{5} x_i^{\alpha + 1}}$, and we maximize the natural log of the likelihood

$$
\ln L = 5 \ln \alpha + 5 \alpha \ln 500 - (\alpha + 1) \sum_{i=1}^{5} \ln x_i.
$$

To maximize $\ln L$ we set $\frac{d}{d\alpha} \ln L = 0$, so that $\frac{5}{\alpha} + 5 \ln 500 - \sum_{i=1}^{5} \ln x_i = 0$ from which we solve for $\alpha$. The mle of $\alpha$ is

$$
\widehat{\alpha} = \frac{5}{\sum_{i=1}^{5} \ln x_i - 5 \ln 500} = \frac{5}{(\ln 521 + \ln 658 + \ln 702 + \ln 819 + \ln 1217) - 5 \ln 500} = 2.45.
$$

Answer B

8. There is a shortcut method for finding the mle of $\alpha$ for the single parameter Pareto distribution when $\theta$ is given. For each uncensored value $x_i$, we calculate $z_i = \ln \left( \frac{x_i}{\theta} \right)$, and for each censored value $u_i$, we calculate $v_i = \ln \left( \frac{u_i}{\theta} \right)$. The mle of $\alpha$ is $\frac{3 \text{ uncensored observations}}{\text{sum of all } z_i \text{ 's and } u_i \text{ 's}}$. In this case, we get $\widehat{\alpha} = \frac{3}{\ln(3) + \ln(6) + \ln(14) + 2 \times \ln(25)} = .25$.

The conventional way of finding the mle of $\alpha$ is based on formulating the likelihood function. Referring to the table of distributions, we see that $\theta = 1$ in this single parameter Pareto distribution. Also, the distribution function is $F(x) = 1 - \left( \frac{\theta}{x} \right)^{\alpha} = 1 - \left( \frac{1}{x} \right)^{\alpha}$.

We are given three known loss values 3, 6 and 14, and 2 limit values of 25. The likelihood function includes a factor of $f(x)$ for each known loss amount, and it contains a factor of $1 - F(u)$ for each limit amount (right-censored observation). The likelihood function is

$$
L = f(3) f(6) f(14) [1 - F(25)]^2 = \frac{\alpha}{3^{\alpha + 1}} \times \frac{\alpha}{6^{\alpha + 1}} \times \frac{\alpha}{14^{\alpha + 1}} \times \left[ \left( \frac{1}{25} \right)^{\alpha} \right]^2 = \frac{\alpha^3}{(3 \times 6 \times 14 \times 25^2)^{\alpha} \times (3 \times 6 \times 14)}
$$

The loglikelihood function is $\ln L = 3 \ln \alpha - \alpha \times \ln(157,500) - \ln(252)$.

Then $\frac{d}{d\alpha} \ln L = \frac{3}{\alpha} - \ln(157,500) = 0$ results in a mle for $\alpha$ of $\widehat{\alpha} = \frac{3}{\ln(157,500)} = .25$.

Answer A

9. For the Pareto distribution with known $\theta$, the maximum likelihood estimate of $\alpha$ can be formulated as follows: $\widehat{\alpha} = \frac{n}{\sum \ln(y_i + \theta) - \sum \ln(d_i + \theta)}$, where $n$ is the number of uncensored observations, $y_i$ is either the observed loss or the right censored loss (before deductible) for policy $i$ and $d_i$ is the deductible for policy $i$.

In this problem there are no censored losses, and all policies have a deductible of 100.

The mle of $\alpha$ is $\widehat{\alpha} = \frac{7}{\ln(120 + 400) + \cdots + \ln(2500 + 400) - 7 \ln(100 + 400)} = 1.85$.

The expected loss of the Pareto is $\frac{\theta}{\alpha - 1} = \frac{400}{85} = 471$.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 407 -->

392 Section 24 Parametric Models Mle Applied To Pareto And Weibull Distributions

10. The log of the density of the Pareto distribution is $\ln f(x) = \ln \alpha + \alpha \ln \theta - (\alpha + 1) \ln (x + \theta)$ and $\frac{\partial}{\partial \theta} \ln f(x) = \frac{\alpha}{\theta} - \frac{\alpha + 1}{x + \theta}$, $\frac{\partial}{\partial \alpha} \ln f(x) = \frac{1}{\alpha} + \ln \theta - \ln (x + \theta)$.

Given $\theta_{1} = 100$, with 2 sample values, to find the mle of $\alpha$, we solve

$$
\frac{\partial}{\partial \alpha} \ln L = \frac{2}{\alpha} + 2 \ln \theta - \Sigma \ln (x_{i} + \theta) = \frac{2}{\alpha} + 2 \ln 100 - (\ln 118.7 + \ln 151.5) = 0.
$$

Solving for $\alpha$ results in $\alpha_{1} = 3.41$. Now, with $\alpha_{1} = 3.41$, to find the mle of $\theta$, we solve

$$
\frac{\partial}{\partial \theta} \ln L = \frac{2\alpha}{\theta} - \Sigma \frac{\alpha + 1}{x_{i} + \theta} = \frac{2(3.41)}{\theta} - \frac{4.41}{18.7 + \theta} - \frac{4.41}{51.5 + \theta} = 0.
$$

This expression becomes $\frac{6.82(18.7 + \theta)(51.5 + \theta) - 4.41\theta(51.5 + \theta) - 4.41\theta(18.7 + \theta)}{\theta(18.7 + \theta)(51.5 + \theta)} = 0$.

The numerator is $6568.001 + 169.182\theta - 2\theta^{2}$.

Setting this equal to 0 results in two solutions for $\theta$, 113.5 and -28.9. We ignore the negative root and use $\theta_{2} = 113.5$ as the new estimate for $\theta$. The next estimate of $\alpha$ is found from $\frac{2}{\alpha} + 2 \ln 113.5 - (\ln 132.2 + \ln 165.0) = 0$. Solving for $\alpha$ results in $\alpha_{2} = 3.80$.

Answer E

11. Since the data are grouped, the likelihood function is

$$
L(\theta) = F(1)^{10} [1 - F(1)]^{30} = \left[1 - \frac{\theta}{\theta + 1}\right]^{10} \left[\frac{\theta}{\theta + 1}\right]^{30} = \frac{\theta^{30}}{(\theta + 1)^{30}}.
$$

$\log L(\theta) = 30 \log \theta - 40 \log (\theta + 1)$.

$\frac{\theta}{\theta \theta} \log L(\theta) = \frac{30}{\theta} - \frac{40}{\theta + 1} = 0 \rightarrow \widehat{\theta} = 3$.

Answer E

12. For the Weibull distribution with $\tau$ given, if the data consists of uncensored observations $x_{1}, \ldots, x_{n}$ and right-censored values $u_{1}, \ldots, u_{m}$, then the mle of $\theta$ is

$$
\widehat{\theta} = \left[ \frac{x_{1}^{\tau} + \cdots + x_{n}^{\tau} + u_{1}^{\tau} + \cdots + u_{m}^{\tau}}{n} \right]^{1/\tau}.
$$

Note that in this formulation, the denominator is $n$, the number of uncensored observations. This approach does not apply if there is truncation involved. The details of this approach are reviewed in the notes section of this study guide.

For this problem, we are given $n = 3$ uncensored observations, 20, 30, 45, and 2 censored observations, both 50. We are also given $\tau = 2$.

The mle of $\theta$ is $\widehat{\theta} = \left[\frac{20^{2} + 30^{2} + 45^{2} + 50^{2} + 50^{2}}{3}\right]^{1/2} = 52.7$.

We can solve the problem from basic principles by setting up the likelihood function.

The pdf is $f(x) = \frac{\tau(x / \theta)^{\tau} e^{-(x / \theta)^{\tau}}}{x} = \frac{2(x / \theta)^{2} e^{-(x / \theta)^{2}}}{x}$,

and the cdf is $F(x) = 1 - e^{-(x / \theta)^{\tau}} = 1 - e^{-(x / \theta)^{2}}$.

The likelihood function is

$$
\begin{aligned}
L &amp;= f(20) \times f(30) \times f(45) \times [1 - F(50)]^{2} \\
&amp;= \frac{2 \left(\frac{20}{\theta}\right)^{2} e^{-(20 / \theta)^{2}}}{20} \times \frac{2 \left(\frac{30}{\theta}\right)^{2} e^{-(30 / \theta)^{2}}}{30} \times \frac{2 \left(\frac{45}{\theta}\right)^{2} e^{-(45 / \theta)^{2}}}{45} \times \left[ e^{-(50 / \theta)^{2}} \right]^{2} \\
&amp;= \frac{2^{3} \left(\frac{20^{2} \times 30^{2} \times 45^{2}}{\theta^{2}}\right) e^{-(20^{2} + 30^{2} + 45^{2} + 2 \times 50^{2}) / \theta^{2}}}{20 \times 30 \times 45}.
\end{aligned}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 408 -->

Section 24 Problem Set Solutions
393

The loglikelihood function is

$$
\ln L = 3 \ln 2 + \ln (20^2 \times 30^2 \times 45^2) - 6 \ln \theta - \frac{(20^2 + 30^2 + 45^2 + 2 \times 50^2)}{\theta^2} - \ln (20 \times 30 \times 45).
$$

Then $\frac{d}{d\theta}\ln L = -\frac{6}{\theta} +\frac{2(20^2 + 30^2 + 45^2 + 2\times 50^2)}{\theta^2}$.

Setting $\frac{d}{d\theta}\ln L = 0$ and solving for $\theta$ results in $\theta = 52.7$.

Note that from the pdf we get $\ln f(x) = \ln 2 + 2\ln x - 2\ln \theta - \left(\frac{x}{\theta}\right)^2$, and

$$
\ln [1 - F(x)] = - \left(\frac{x}{\theta}\right)^2.
$$

Since we are trying to maximize with respect to $\theta$, we can ignore the additive factors in $\ln L$ that do not involve $\theta$.

We maximize $\Sigma[-2\ln \theta - (\frac{x_i}{\theta})^2] + \Sigma[-(\frac{x_i}{\theta})^2]$, where the first sum is over the known observations, and the second sum is over the censored observations that are $\geq 50$.

We maximize $3(-2\ln \theta) - \frac{(20^2 + 30^2 + 45^2)}{\theta^2} - 2\left(\frac{50}{\theta}\right)^2$.

This reduces to setting $-\frac{6}{\theta} + \frac{2(20^2 + 30^2 + 45^2 + 2 \times 50^2)}{\theta^2} = 0$, as before.

Answer D

13. For the two parameter Pareto we have a shortcut for finding the MLE of $\alpha$ when $\theta$ is given. If there is a deductible of $d$ and ground up loss values $x_{i}$ are given, then we let $w_{i} = \ln \left(\frac{x_{i} + \theta}{d + \theta}\right)$ and the MLE of $\frac{1}{\alpha}$ is $\frac{\Sigma w_{i}}{\frac{125 + \theta}{100 + 250}}$, where $n$ is the number of sample values. In this case there are 5 $w_{i}$ values: $w_{1} = \ln \left(\frac{125 + \theta}{100 + 250}\right)$, ..., $w_{5} = \ln \left(\frac{250 + 250}{100 + 250}\right)$ and the MLE of $\alpha$ is $\frac{5}{\Sigma w_{i}} = 5.413$.

The mean of the fitted distribution is $\frac{\theta}{\alpha - 1} = \frac{250}{5.413 - 1} = 56.65$.

Answer C

14. The quick way of dealing with maximum likelihood estimation for the Weibull distribution with $\tau$ given and data that includes known $x_{i}$'s and right-censored (limit) payments is as follows (this is reviewed in the mle section of the notes in this study guide).

For each data value calculate $x^{\tau}$ (or $u^{\tau}$) for a limit payment. Find the sample mean of those values. The mle of $\theta$ is that sample mean raised to the power $\frac{1}{\tau}$.

For this problem, we have $\tau = .5$, and there are $n = 10$ data values, so we find $\frac{1}{10}\Sigma x_i^5$.

From the information, this is $\frac{1}{10} (488.97) = 48.97$. Then $\theta = (48.90)^{1 / \tau} = (48.90)^2 = 2391$.

We now solve the problem from basic principles by first setting up the likelihood function.

The density function of the Weibull distribution with

parameters $\tau$ and $\theta$ is $f(x) = \frac{\tau(x / \theta)^{\tau}e^{-(x / \theta)^{\tau}}}{x}$.

The likelihood function for the 10 observed losses is

$$
L = \prod_{i = 1}^{10} f(x_i) = \prod_{i = 1}^{10} \frac{\tau(x_i / \theta)^\tau e^{-(x_i / \theta)^\tau}}{x_i} = \frac{\tau^{10}}{\theta^{10\tau}} \times (\prod x_i)^{\tau - 1} \times e^{-\frac{1}{\theta^2} \times \Sigma x_i^\tau}.
$$

With $\tau = 0.5$ the likelihood function becomes $L = \frac{(\cdot 5)^{10}}{\theta^5} \times (\prod x_i)^{-.5} \times e^{-\frac{1}{\theta^5} \times \Sigma x_i^5}$, and then using $\sum_{i=1}^{10} x_i^{5} = 488.97$, we get $L = \frac{(\cdot 5)^{10}}{\theta^5} \times (\prod x_i)^{-.5} \times e^{-\frac{488.97}{\theta^5}}$.

The natural log of the likelihood is $\ln L = 10\ln .5 - 5\ln \theta - .5\ln (\prod x_i) - \frac{488.97}{\theta^5}$, and the maximum likelihood estimate is found by setting $\frac{\partial}{\partial\theta}\ln L = -\frac{5}{\theta} + \frac{244.485}{\theta^{15}} = 0$.

The result is an estimate of $\hat{\theta} = 2,391$.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 409 -->

Section 24 Parametric Models Mle Applied To Pareto And Weibull Distributions

15. We use the following transformations: $\ln \left(\frac{x}{Z}\right)$ for $x$-values that are neither censored nor truncated,

$\ln \left(\frac{u}{Z}\right)$ for $u$-values that are right-censored at $u$ but not truncated,

$\ln \left(\frac{x}{d}\right)$ for $x$-values that are not censored but are truncated at $d$,

$\ln \left(\frac{u}{d}\right)$ for $u$-values that are right-censored at $u$ and are truncated at $d$.

The transformed values are exponentially distributed with mean $\frac{1}{\alpha}$.

The mle of $\frac{1}{\alpha}$ is $\frac{Y}{Z}$, where

$$
Y = \ln \left(\frac{21}{20}\right) + \ln \left(\frac{22}{20}\right) + \ln \left(\frac{25}{20}\right) + \ln \left(\frac{26}{20}\right) + 2 \times \ln \left(\frac{29}{20}\right) + \ln \left(\frac{33}{20}\right)
$$

$$
+ \ln \left(\frac{35}{20}\right) + 2 \times \ln \left(\frac{28}{20}\right) + \ln \left(\frac{30}{25}\right) + \ln \left(\frac{35}{25}\right) + \ln \left(\frac{42}{25}\right) + 2 \times \ln \left(\frac{30}{25}\right)
$$

and $Z = 8 + 4 = 12$ (number of non-censored values).

The mle of $\frac{1}{\alpha}$ is .387, so the mle of $\alpha$ is 2.5.

Answer D

![img-0.jpeg](_assets/Section 24 MLE For Pareto And Weibull Distributions/p409-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 410 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #actexstudybreak

Not all important questions are mathematical; creative thinking is an important skill to practice!

In order to protect themselves from poachers, African Elephants have been evolving without tusks, which unfortunately also hurts their species.

![img-1.jpeg](_assets/Section 24 MLE For Pareto And Weibull Distributions/p410-i0-img-1.jpeg)

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 411 -->

.
