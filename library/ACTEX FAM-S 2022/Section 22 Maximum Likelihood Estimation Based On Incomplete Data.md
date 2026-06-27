<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 22 Maximum Likelihood Estimation Based On Incomplete Data -->



<!-- page 354 -->

# Section 22

## Maximum Likelihood Estimation Based On Incomplete Data

The material in this section relates to Sections 11.3 and 11.4 of “Loss Models”.

The suggested time frame for this section is 2 hours.

In Section 21 we defined the three forms in which data could be available, those being complete data (a random sample), interval grouped data, and censored and/or truncated data. Grouped data and censored/truncated data are referred to as incomplete data. In this section we look at maximum likelihood estimation based on incomplete data.

### 22.1 MLE Based on Interval Grouped Data

As discussed in Section 21, given a data set, we try to find the distribution parameter (or parameters) that result in the maximum density or probability for that data set. Interval grouped data is in the following format. We are given a series of intervals, typically of the form

$$
(c_0, c_1], (c_1, c_2], \dots, (c_{r-1}, c_r], (c_r, \infty),
$$

and for each $j$ from 0 to $n$ we are given the integer $n_j$, which is the number of observations in interval $(c_{j-1}, c_j]$ (the values of the individual observation values are not known). The interval $(c_r, \infty)$ might not be part of some data sets, and occasionally the data set might include the interval $(-\infty, c_0]$. Unless otherwise indicated it will be assumed that $c_0 = 0$.

In the complete data case, the likelihood is measured by the density (or probability) $f(x_i)$ at the known data point $x_i$. The likelihood function is the product of those densities for the points in the sample. In the interval grouped data case, we measure likelihood of a point as the probability of the interval in which that point occurs. For a data point in the interval $(c_{j-1}, c_j]$, the probability of that interval is $[F(c_j; \theta) - F(c_{j-1}; \theta)]$. The likelihood function is the product of those interval probabilities for all of the sample points. Since there are $n_j$ sample points in the interval $(c_{j-1}, c_j]$, the likelihood function will include the factor $[F(c_j; \theta) - F(c_{j-1}; \theta)]^{n_j}$ for those $n_j$ points. The overall likelihood function is the product of all of those factors:

$$
L(\theta) = \prod_{j=1}^{r} [F(c_j; \theta) - F(c_{j-1}; \theta)]^{n_j}; \text{ intervals, interval } (c_{j-1}, c_j] \text{ has } n_j \text{ observations} \tag{22.1}
$$

We find the value of $\theta$ that maximizes this likelihood function.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 355 -->

Section 22 Maximum Likelihood Estimation Based On Incomplete Data

The general interval grouped data case has rarely come up on the exam, because it tends to be difficult to apply except in some very specialized situations. In the past on the FAM Exam there have been very few maximum likelihood estimation questions in which the data was in interval grouped form. There are a few special cases in which it is possible to obtain an algebraic solution when maximizing the loglikelihood function. The following is an illustration of maximum likelihood estimation applied to interval grouped data.

Example 22.1. A grouped data set has 8 data points

|  Interval | (0,5] | (5,10] | (10,25] | (25,∞)  |
| --- | --- | --- | --- | --- |
|  Number of data points | 2 | 2 | 2 | 2  |

Apply maximum likelihood estimation to estimate the parameter $\theta$ in the following two cases.

(i) Exponential distribution with parameter $\theta$.

(ii) Uniform distribution on the interval $(0, \theta)$.

Solution.

(i) If we assume that the distribution of $X$ is exponential with parameter $\theta$ then the cdf is $F(x; \theta) = 1 - e^{-x / \theta}$ and the likelihood function is

$$
\begin{array}{l}
L (\theta) = \prod_ {j = 1} ^ {r} [ F (c _ {j}; \theta) - F (c _ {j - 1}; \theta) ] ^ {n _ {j}} \\
= [ F (5) - F (0) ] ^ {2} \times [ F (1 0) - F (5) ] ^ {2} \times [ F (2 5) - F (1 0) ] ^ {2} \times [ F (\infty) - F (2 5) ] ^ {2} \\
= \left[ 1 - e ^ {- 5 / \theta} \right] ^ {2} \times \left[ e ^ {- 5 / \theta} - e ^ {- 1 0 / \theta} \right] ^ {2} \times \left[ e ^ {- 1 0 / \theta} - e ^ {- 2 5 / \theta} \right] ^ {2} \times \left(e ^ {- 2 5 / \theta}\right) ^ {2}.
\end{array}
$$

Taking the natural log and differentiating with respect to $\theta$ and setting equal to 0 results in an equation that requires numerical approximation usually done with a computer program, in order to solve for $\theta$. The approximate mle in this case is $\widehat{\theta} = 17.06$. It can be seen from this example that applying the maximum likelihood estimation method can be complicated with interval grouped data, even in the case of a relatively simple distribution like the exponential. Later we will review a special case in which it is possible to obtain an exact mle for the exponential distribution with data in interval grouped form.

(ii) If we assume that the distribution of $X$ is uniform on the interval $(0, \theta)$, then the cdf is $F(x; \theta) = \frac{x}{\theta}$ for $x \in (0, \theta)$.

The likelihood function is

$$
L (\theta) = \left(\frac {5}{\theta}\right) ^ {2} \left(\frac {5}{\theta}\right) ^ {2} \left(\frac {1 5}{\theta}\right) ^ {2} \left(\frac {\theta - 2 5}{\theta}\right) ^ {2} = \frac {1 4 0 , 6 2 5 (\theta - 2 5) ^ {2}}{\theta^ {8}}.
$$

The loglikelihood is $\ell(\theta) = \ln L(\theta) = \ln 140,625 + 2\ln (\theta - 25) - 8\ln \theta$.

Then $\frac{d}{d\theta}\ell (\theta) = \frac{2}{\theta - 25} -\frac{8}{\theta} = 0$ results in the mle $\widehat{\theta} = 33.33$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 356 -->

22.2 Maximum Likelihood Estimation Based On Censored and/or Truncated Data 341

## 22.2 Maximum Likelihood Estimation Based On Censored and/or Truncated Data

A left-truncated loss is a loss that is observed only because it is greater than some specified value. For a loss distribution, left-truncation (also called truncation from below) results if a policy has a deductible $d$ and the loss is only reported and observed if it is above the deductible (deductibles were reviewed earlier in this manual). Any losses below the deductible would not be reported. In general, the number of losses below $d$ would not be known, and their values would not be known. A left-truncated data point $x_i$ provides the actual loss amount $x_i$, but it is “conditional” information, conditional in the sense that it is only known if the condition $x_i > d$ is satisfied. It is also possible to have truncation from above (from the right). The mle procedure that will be introduced to deal with left-truncated data can be adapted to right-truncated data, but it is very rare that right-truncated data has occurred on an exam question.

A censored loss is a loss that is observed to occur, but whose value is not known. For a loss distribution, the usual way censoring occurs is from above (right-censoring) occurs if the amount paid by the insurer is subject to some limit $u$. Occurrences of losses above the limit would be known, but the actual loss amount would not be known. Grouped data is interval-censored in the sense that the actual amount of each loss is not known exactly, only the interval in which it lies is known.

### Likelihood Function for Loss Data Based on Policy Limit $u$ (right-censored data)

It is possible that a data set contains a combination of known data points ($x_i$’s) and right-censored data points. In the context of a loss random variable, a right-censored data point corresponds to a policy limit payment. If an insurance policy has a maximum policy limit of $u$ and a loss above the limit occurs, the insurer would quite possibly not know the full loss amount, so the information available is only that the loss was above $u$. This is actually interval data in that it is only know that the data point is in the interval $(u, \infty)$. As we have seen in the interval grouped situation, the likelihood factor for such a data point is the probability of the interval, which is $P[X > u] = 1 - F(u; \theta)$. The overall likelihood function would be a product of density functions for each of the known $x_i$ random sample points along with factors of the form $1 - F(u; \theta)$ for right-censored points $u$. In this case, the likelihood function will be of the form

$$
L(\theta) = \left[ \prod_{j=1}^{n} f(x_j; \theta) \right] \times [1 - F(u; \theta)]^m \tag{22.2}
$$

where $x_1, \ldots, x_n$ are the known payment amounts below the limit $u$, and $m$ is the number of limit payments equal to $u$ (these correspond to losses $\geq u$). If it happens that an exact loss amount is $x_i = u$, then we would use $f(x_i; \theta)$ in the likelihood function for that point.

It may be the case that the limit payments are observed for policies with different limit amounts. If the underlying distribution for all policies is the same, with pdf $f(x; \theta)$ and cdf $F(x; \theta)$, and the $m$ limit payments are $u_1, u_2, \ldots, u_m$, then the likelihood function is

$$
L(\theta) = \left[ \prod_{j=1}^{n} f(x_j; \theta) \right] \times \prod_{i=1}^{m} [1 - F(u_i; \theta)]. \tag{22.3}
$$

In Example 22.1, the final interval is $(25, \infty)$, which indicates that data points in that interval are right-censored at limit $u = 25$. The next example also involves limit payments.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 357 -->

Section 22 Maximum Likelihood Estimation Based On Incomplete Data

Example 22.2. A ground up loss random variable $X$ has a policy limit of 50. A random sample of $n = 12$ insurance payment amounts is given:

$$
3, 4, 8, 10, 12, 18, 22, 35, 50, 50, 50, 50
$$

assume that the four payments of amount 50 are limit payments.

(i) If $X$ is assumed to have an exponential distribution, apply maximum likelihood estimation to estimate the mean of $X$.

(ii) If $X$ is uniformly distributed on the interval $(0, \theta)$, find the mle of $\theta$.

Solution.

(i) The likelihood function would become $L(\theta) = \prod_{i=1}^{8} f(x_i; \theta) \times (P[X > 50])^4$

(we must include a factor of $P[X > 50]$ for each right-censored observation).

In the case of the exponential distribution this probability is $P[X > 50] = e^{-50 / \theta}$. The likelihood function becomes

$$
L(\theta) = \prod_{i=1}^{8} f(x_i; \theta) \times (P[X > 50])^4 = \frac{1}{\theta^8} e^{-112 / \theta} \times (e^{-50 / \theta})^4 = \frac{1}{\theta^8} e^{-312 / \theta}.
$$

The loglikelihood is $l(\theta) = -8\ln(\theta) - \frac{312}{\theta}$, and the mle of $\theta$ is $\widehat{\theta} = \frac{312}{8} = 39$. Note that this is not the sample mean of the data, but similar to the sample mean in that the numerator is the sum of all of the payment amounts, both non-limit payments and limit payments:

$$
312 = 3 + 4 + 8 + 10 + 12 + 18 + 22 + 35 + (4)(50)
$$

It is important to note, however, that the denominator is not 12, it is 8, which is the number of non-censored losses (known $x$-values). Some additional comments on this idea are made a little later in this manual.

(ii) The likelihood function is

$$
L(\theta) = \prod_{i=1}^{8} f(x_i; \theta) \times (P[X > 50])^4 = \left(\frac{1}{\theta}\right)^8 \left(\frac{\theta - 50}{\theta}\right)^4 = \frac{(\theta - 50)^4}{\theta^{12}}.
$$

Then $\frac{d}{d\theta}\ell(\theta) = \frac{4}{\theta - 50} - \frac{12}{\theta} = 0$ results in the mle $\widehat{\theta} = 75$.

It is possible to generalize the situation in Example 22.2(i) in the following way. Suppose that it is still assumed that the underlying loss distribution is exponential with mean $\theta$, but that the data is from a number of independent policies, which may have different limit amounts. Suppose that the 8 known loss amounts in 22.2 are the same, but that there are two limit payments of 50 from policies with limit 50, one limit payment of 60 from a policy with limit 60, and one limit payment of 80 from a policy with limit 80. The mle of $\theta$ would be still be of the form

$$
\begin{array}{l}
\widehat{\theta} = \frac{\text{total of all payment amounts}}{\text{number of non-censored payments}} \\
= \frac{3 + 4 + 8 + 10 + 12 + 18 + 22 + 35 + (2)(50) + 60 + 80}{8} = 44.
\end{array}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 358 -->

22.2 Maximum Likelihood Estimation Based On Censored and/or Truncated Data 343

## Likelihood Function for Loss Data Based on Policy Deductible $d$

Suppose that there is a deductible $d$ applied to losses. It would usually be the case that the loss data available is either in the form of

(a) the insurance payment amounts $> 0$ that were made, say $y_{1}, y_{2}, \ldots, y_{k}$, or
(b) the actual loss amounts that were larger than the deductible, say $x_{1}, x_{2}, \ldots, x_{k}$.

($x_{i}$ is the actual loss amount before the deductible, and $y_{i} = x_{i} - d$ is the payment amount after the deductible is applied).

Information in either form (a) or (b) is equivalent, because $x_{i} = y_{i} + d$ for each data point. Since losses below $d$ do not result in any insurance payments, we assume that they would never be reported and therefore would never be known. Therefore, data in either form (a) or (b) is regarded as truncated. The data is available only for those losses that are above $d$, so that this data should be considered as conditional data (given that $X > d$). If the ground up loss random variable $X$ has density function $f(x; \theta)$ then the likelihood function for the ground up loss based on the data is formulated with conditional densities of the form $f(x_{i}; \theta | X > d)$:

$$
L (\theta) = \prod_ {i = 1} ^ {k} \frac {f _ {X} \left(x _ {i} ; \theta\right)}{1 - F _ {X} (d ; \theta)} = \prod_ {i = 1} ^ {k} \frac {f _ {X} \left(y _ {i} + d ; \theta\right)}{1 - F _ {X} (d ; \theta)} (\text {conditional densities}) \tag {22.4}
$$

If the deductible had been a franchise deductible, the same likelihood function would be used.

In its most general form, a truncated data set may include $k$ truncated observations, each from a policy with a different deductible, so that $y_{i} > 0$ is the payment amount (or $x_{i}$ is the loss amount before deductible) from a policy with deductible $d_{i}$, for $i = 1,2,\ldots,k$. Assuming all of the policies have the same ground up loss distribution, the likelihood function is

$$
L (\theta) = \prod_ {i = 1} ^ {k} \frac {f _ {X} \left(x _ {i} ; \theta\right)}{1 - F _ {X} \left(d _ {i} ; \theta\right)} = \prod_ {i = 1} ^ {k} \frac {f _ {X} \left(y _ {i} + d _ {i} ; \theta\right)}{1 - F _ {X} \left(d _ {i} ; \theta\right)}. \tag {22.5}
$$

The likelihood functions in Equations 22.4 and 22.5 are constructed using the pdf and cdf of $X$, the ground-up loss random variable. As we have seen above, when a policy has a deductible, data may be in the form of the insurance payment amounts $> 0$ that were made, say $y_{1}, y_{2}, \ldots, y_{k}$ (these are payment amounts after the deductible has been applied). If we know or make an assumption about the distribution of the cost per payment random variable $Y_{P}$, so that we know the form of $f_{Y_{P}}(y)$ and $F_{Y_{P}}(y)$, then we can apply maximum likelihood estimation to an alternate likelihood function constructed from the distribution of $Y_{P}$. In other words, instead of using the likelihood function $\prod_{i=1}^{k} \frac{f_{X}(y_{i} + d; \theta)}{1 - F_{X}(d; \theta)}$, we use the likelihood function $\prod_{i=1}^{k} f_{Y_{p}}(y_{i}, \theta')$, based on the payment amounts $y_{1}, \ldots, y_{k}$. We would be estimating the parameter $\theta'$ in the distribution of $Y_{P}$, so in order for this to be a meaningful approach, we would need to know the relationship between $\theta$ in the distribution of $X$ and $\theta'$ in the distribution of $Y_{P}$.

The distribution of $Y_P$ in this context may be referred to as a shifted distribution of a shifted model. The resulting estimated distribution is the estimate for the amount paid after deductible, or the cost per payment random variable $Y_P$. The next examples illustrate these points.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 359 -->

Section 22 Maximum Likelihood Estimation Based On Incomplete Data

# Example 22.3.

A ground up loss $X$ has a deductible of 5 applied. A random sample of $n = 8$ insurance payments is given: 3, 4, 8, 10, 12, 18, 22, 35

Apply maximum likelihood estimation to the distribution of $X$ in each of the following cases.

(a) Assuming that $X$ has an exponential distribution, estimate the mean of $X$.
(b) Assuming that $X$ has a uniform distribution on $(0, \theta)$, estimate the mean of $X$.

## Solution.

The insurance payments given are $y_{i} = x_{i} - 5$ for each data point.

The ground up losses (the $x_{i}$'s) are 8, 9, 13, 15, 17, 23, 27, 40.

(a) We will denote the mean of $X$ for this part of the problem as $\theta_{a}$.

The likelihood function is the product of conditional densities:

$$
\begin{array}{l}
L(\theta_{a}) = \prod_{i=1}^{b} \frac{f_{X}(x_{i}; \theta_{a})}{1 - F_{X}(d; \theta_{a})} = \frac{\prod_{i=1}^{n} \frac{1}{\theta_{a}} e^{-x_{i}/\theta_{a}}}{(e^{-d/\theta_{a}})^{n}} \\
= \frac{1}{\theta_{a}^{8}} e^{-(\sum x_{i} - 8d)/\theta_{a}} \\
= \frac{1}{\theta_{a}^{8}} e^{-(152 - 40)/\theta_{a}} \\
= \frac{1}{\theta_{a}^{8}} e^{-112/\theta_{a}} \\
\end{array}
$$

$\ell(\theta_{a}) = \ln L(\theta_{a}) = -8 \ln \theta_{a} - \frac{112}{\theta_{a}} = 0 \rightarrow$ the mle of $\theta_{a}$ is $\widehat{\theta}_{a} = \frac{112}{8} = 14.0$, which is the estimated mean of $X$.

Note that the mle is average of 8 payment amounts. As mentioned before, some properties of the exponential distribution make applying maximum likelihood estimation quite efficient. These will be discussed in detail in the next section.

(b) $L(\theta_{b}) = \prod_{j=1}^{n} \frac{f(x_{j}; \theta_{b})}{1 - F(d; \theta_{b})} = \left[\frac{\frac{1}{\theta_{b}}}{1 - \frac{d}{\theta_{b}}}\right]^{n} = \left[\frac{1}{\theta_{b} - 5}\right]^{8}$.

The maximum of $L(\theta)$ occurs at the minimum possible feasible value of $\theta$. Since $X$ has a uniform distribution, it must be true that $x_{i} < \theta$ for each ground up loss value $x_{i}$. The minimum feasible value of $\theta_{b}$ is $\widehat{\theta}_{b} = 40$, since $\theta_{b}$ must be larger than each $x_{i}$. The estimated mean of $X$ is $\frac{\widehat{\theta}_{b}}{2} = 20$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 360 -->

22.2 Maximum Likelihood Estimation Based On Censored and/or Truncated Data 345

Example 22.4. A ground up loss $X$ has a deductible of 5 applied. A random sample of $n = 8$ insurance payments is given: 3, 4, 8, 10, 12, 18, 22, 35

Apply maximum likelihood estimation in each of the following cases.

(a) Assuming that the cost per payment $Y_{p}$ (the shifted model) has an exponential distribution, estimate the mean of $Y_{P}$.

(b) Assuming that cost per payment $Y_{P}$ (the shifted model) has a uniform distribution on $(0, \theta)$, estimate the mean of $Y_{P}$.

Solution.

(a) To estimate the shifted model, we use the insurance payment values (the $y_{i}$'s) and construct the likelihood function using the (unconditional) densities at the $y_{i}$'s:

$$
L (\theta_ {b}) = \prod_ {i = 1} ^ {n} \left(\frac {1}{\bar {\theta} _ {b}} e ^ {- y _ {i} / \theta_ {b}}\right) = \frac {1}{\bar {\theta} _ {b} ^ {8}} e ^ {- (\Sigma y _ {i}) / \theta_ {b}} = \frac {1}{\bar {\theta} _ {b} ^ {8}} e ^ {- (1 1 2) / \theta_ {b}}
$$

The mle of $\theta_{b}$ is $\bar{\theta}_{b} = \frac{112}{8} = 14.0$, which is the mean of $Y_{P}$. It is no coincidence that we get the same result as part (a) of Example 22.3 for the exponential distribution. This will be looked at in the next section when the exponential distribution is considered in more depth.

(b) We are assuming that $Y_{p}$ is uniformly distributed on $(0, \theta_{b})$. $L(\theta_{b}) = \left(\frac{1}{\theta_{b}}\right)^{8}$.

The mle of $\theta_{b}$ is the minimum feasible value of $\theta_{b}$. Since $y_{i} < \theta_{b}$ for each insurance payment, $\theta_{b}$ must be at least as large as any of the $y_{i}$ values. This means that $\theta_{b}$ is the maximum of the $y_{i}$ values. The minimum feasible value of $\theta_{b}$ is 35 and the estimated mean is $\frac{\bar{\theta}_{b}}{2} = 17.5$.

Likelihood Function for Loss Data

Based on Policy Deductible $d$ and Maximum Covered Loss $u$

With ordinary deductible $d$ and maximum covered loss $u$, the policy limit is $u - d$. As before, the cost per payment is the conditional random variable of the amount paid by the insurer, given that the loss is above the deductible. Any payment amount $y$ will be between 0 and $u - d$. If the payment amount is $y$, where $0 < y < u - d$, then the ground up loss amount is $x = y + d$, and this data point would be represented in the likelihood function as $\frac{f(x, \theta)}{1 - F(d, \theta)} = \frac{f(y + d, \theta)}{1 - F(d, \theta)}$.

If the payment amount is a limit payment $y = u - d$, then the actual loss amount is $x \geq u$, and this data point would be represented in the likelihood function as $\frac{1 - F(u, \theta)}{1 - F(d, \theta)}$. Note that this is still a conditional observation, it must be above the deductible to be observed.

If there are $n$ observed uncensored payment amounts $y_{1}, \ldots, y_{n}$ that satisfy $0 < y_{i} < u - d$ ($n$ data points that are not right-censored), then there will be $n$ corresponding loss amounts $x_{1}, \ldots, x_{n}$ where $x_{i} = y_{i} + d$; and if there are $m$ observed limit payments of amount $u - d$ then there will be $m$ corresponding losses $\geq u$ ($m$ data points that are right-censored). The likelihood function is of the form

$$
\frac {\left[ \prod_ {j = 1} ^ {n} f \left(x _ {j} ; \theta\right) \right] \times [ 1 - F (u ; \theta) ] ^ {m}}{[ 1 - F (d ; \theta) ] ^ {n + m}} = \frac {\left[ \prod_ {j = 1} ^ {n} f \left(y _ {j} + d ; \theta\right) \right] \times [ 1 - F (u ; \theta) ] ^ {m}}{[ 1 - F (d ; \theta) ] ^ {n + m}}. \tag {22.6}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 361 -->

Section 22 Maximum Likelihood Estimation Based On Incomplete Data

When the policy has a deductible $d$ and maximum covered loss $u$, we can also estimate the shifted model. Suppose that there are $n$ observed payment amounts $y_{1},\ldots ,y_{n}$ that satisfy $0 < y_{i} < u - d$, and if there are $m$ observed limit payments of amount $u - d$. The likelihood function would be of the form $\left[\prod_{j = 1}^{n}f_{Y_P}(y_j;\theta ')\right]\times [1 - F_{Y_P}(u - d;\theta ')]^m$ for the shifted model with parameter $\theta'$. The resulting estimated distribution is the estimate for the cost per payment random variable. Shifted models have rarely appeared on the FAM Exam.

Examples of maximum likelihood estimation in the presence of a maximum covered loss and/or a deductible will be considered in some detail for the exponential distribution in the next section. Some examples for other distributions will also be considered later on. It is also possible to consider data for which each data point has its own deductible $d_{i}$ and maximum covered loss $u_{i}$. This will be seen in the next section which focuses on the maximum likelihood applied to the exponential distribution.

Example 22.5. You are given the following:

- A portfolio contains two types of policies.
- Type Y policies have no deductible and a policy limit of $k$.
- Type Z policies have a deductible of $k$ and no policy limit.
- A total of 50 losses that are less than $k$ have been recorded on Type Y policies, $y_{1}, y_{2}, \ldots, y_{50}$
- A total of 75 losses that exceed $k$ have been recorded on Type Y policies.
- Losses that are less than $k$ are not recorded on Type Z policies.
- A total of 75 losses that exceed $k$ have been recorded on Type Z policies, $z_{1}, z_{2}, \ldots, z_{75}$
- The random variable $X$ underlying the losses on both types of policies has the density function $f(x; \theta)$ and cumulative distribution function $F(x; \theta)$.

Which of the following functions must be maximized to find the mle of $\theta$?

(A) $\left[\prod_{i = 1}^{50}f(y_i;\theta)\right]\times \left[\prod_{j = 1}^{75}f(z_j;\theta)\right]$
(B) $\left[\prod_{i = 1}^{50}f(y_i;\theta)\right]\times \left[\prod_{j = 1}^{75}f(z_j;\theta)\right][1 - F(k;\theta)]^{75}$
(C) $\frac{\left[\prod_{i = 1}^{50}f(y_i;\theta)\right]\times\left[\prod_{j = 1}^{75}f(z_j;\theta)\right]}{[1 - F(k;\theta)]^{75}}$
(D) $\frac{\left[\prod_{i = 1}^{50}f(y_i;\theta)\right]\times\left[\prod_{j = 1}^{75}f(z_j;\theta)\right][1 - F(k;\theta)]^{75}}{F(k;\theta)^{75}}$
(E) $\frac{\left[\prod_{i = 1}^{50}f(y_i;\theta)\right]\times\left[\prod_{j = 1}^{75}f(z_j;\theta)\right]F(k;\theta)^{75}}{[1 - F(k;\theta)]^{75}}$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 362 -->

22.2 Maximum Likelihood Estimation Based On Censored and/or Truncated Data 347

## Solution.

Type Y policies have a limit of $k$, and thus are censored on the right (from above). The likelihood for a Type Y policy loss would be $f(y; \theta)$ if $y \leq k$, and $1 - F(y; \theta)$ if $y > k$. The contribution to the likelihood function for the 125 Type Y policy observations is

$$
\prod_{i=1}^{50} [f(y_i; \theta)] \times [1 - F(k; \theta)]^{75}.
$$

Type Z policies have a deductible of $k$, and therefore are truncated from the left (from below). A Type Z payment is made only if the loss is greater than $k$ (conditional on the loss being greater than $k$). The likelihood for a Type Z policy payment based on loss amount $z$ is $\frac{f(z; \theta)}{1 - F(k; \theta)}$, and the likelihood function for the 75 recorded

Type Z losses is $\frac{\prod_{j=1}^{75} f(z_j; \theta)}{[1 - F(k; \theta)]^{75}}$. The overall likelihood function is

$$
\left[ \prod_{i=1}^{50} f(y_i; \theta) \right] [1 - F(k; \theta)]^{75} \times \frac{\prod_{j=1}^{75} f(z_j; \theta)}{[1 - F(k; \theta)]^{75}} = \left[ \prod_{i=1}^{50} f(y_i; \theta) \right] \times \left[ \prod_{j=1}^{75} f(z_j; \theta) \right].
$$

Example 22.6. Some background in life contingencies is required for this example. From a study of 100 lives on the age interval $(x, x + 1]$ you are given:

(i) Of the 70 lives who entered observation at age $x$, there were 16 deaths observed.

(ii) 30 of the 100 lives came under observation at age $x + .6$, and there were 4 deaths from those 30.

(iii) Mortality is assumed to satisfy the UDD assumption, so that $s q_{x + t} = \frac{s \times q_x}{1 - t \times q_x}$.

Find the mle estimate of $q_{x}$.

## Solution.

Suppose that $T$ denotes the time of death. 70 lives are scheduled to be under observation for the full year, and 16 of them die and 54 survive. The likelihood factor for each these deaths is $P[T \leq 1] = q$, for each of these survivors is $P[T > 1] = 1 - q$. 30 lives come under observation at $x + .6$, and 4 of them die and 26 of them survive. The likelihood factor for each of these deaths is the conditional probability $P[T \leq 1 | T > .6] = .4q_{x + .6} = \frac{.4q}{1 - .6q}$ (this is the UDD probability $q_{x + .6}$), and for each of these survivors the conditional probability of survival to age $x + 1$ is $1 - .4q_{x + .6} = 1 - \frac{.4q}{1 - .6q} = \frac{1 - q}{1 - .6q}$. The likelihood function is

$$
\begin{array}{l}
L(q) = q^{16}(1 - q)^{54} \left(\frac{.4q}{1 - .6q}\right)^{4} \left(\frac{1 - q}{1 - .6q}\right)^{26} = (.4)^{4} \times \frac{q^{30}(1 - q)^{80}}{(1 - .6q)^{30}} \\
\ln L(q) = 4 \ln (.4) + 20 \ln q + 80 \ln (1 - q) - 30 \ln (1 - .6q) \\
\rightarrow \frac{d}{dq} \ln L(q) = \frac{20}{q} - \frac{80}{1 - q} + \frac{30(.6)}{1 - .6q} = 0 \\
\rightarrow \frac{20(1 - q)(1 - .6q) - 80q(1 - .6q) + 18q(1 - q)}{q(1 - q)(1 - .6q)} = 0 \\
\rightarrow q = .238.
\end{array}
$$

The data in this example is based on interval grouping and left-truncation. For instance, there are 16 data points for death in the interval $T \leq 1$, with probability $q$, etc.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 363 -->

348 Section 22 Maximum Likelihood Estimation Based On Incomplete Data

# Section 22 Problem Set

## Maximum Likelihood Estimation Based On Incomplete Data

1. ☑ Suppose that the ground up loss has a uniform distribution on the interval $(0,\theta)$ and the following data set of insurance payments is available

$$
7, 12, 15, 19, 26, 27, 29, 29, 30, 30, 30, 30
$$

Assume the data set represents the insurance payments after a policy limit of 30 is imposed (no deductible). Find the mle of $\theta$.

2. ☑ A grouped data set has 8 data points

$$
(0,5] - n_1 = 2, \quad (5,10] - n_2 = 2, \quad (10,20] - n_3 = 2, \quad (20,\infty) - n_4 = 2.
$$

Find the mle of the exponential parameter $\theta$, for the exponential distribution.

(A) 12.8
(B) 13.3
(C) 14.0
(D) 14.7
(E) 15.2

3. ☑ This problem is related to Example 22.2. A ground up loss random variable $X$ has a policy limit of 50. A random sample of $n = 12$ insurance payment amounts is given:

$$
3, 4, 8, 10, 12, 18, 22, 35, 50, 50, 50, 50
$$

Suppose that one of the four payments of amount 50 is from a loss amount of 50 (not a limit payment).

(i) If $X$ is assumed to have an exponential distribution, apply maximum likelihood estimation to estimate the mean of $X$.

(ii) If $X$ is uniformly distributed on the interval $(0,\theta)$, find the mle of $\theta$.

4. ☑ You are given:

(i) The number of claims follows a Poisson distribution with mean $\lambda$.

(ii) Observations other than 0 and 1 have been deleted from the data.

(iii) The data contain an equal number of observations of 0 and 1.

Determine the maximum likelihood estimate of $\lambda$.

(A) 0.5
(B) 0.75
(C) 1.00
(D) 1.25
(E) 1.50

5. ☑ The random variable $X$ has survival function: $S_X(x) = \frac{\theta^4}{(\theta^2 + x^2)^2}$

Two values of $X$ are observed to be 2 and 4. One other value exceeds 4.

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 4.0
(B) At least 4.0, but less than 4.5
(C) At least 4.5, but less than 5.0
(D) At least 5.0, but less than 5.5
(E) At least 5.5

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 364 -->

Section 22 Problem Set
349

6. ☑ You are given the following information about a group of policies:

|  Claim Payment | Policy Limit  |
| --- | --- |
|  5 | 50  |
|  15 | 50  |
|  60 | 100  |
|  100 | 100  |
|  500 | 500  |
|  500 | 1000  |

Determine the likelihood function.

(A) $f(50)f(50)f(100)f(100)f(500)f(500)$
(B) $f(50)f(50)f(100)f(100)f(500)f(1000)/[1 - F(1000)]$
(C) $f(5)f(15)f(60)f(100)f(500)f(500)$
(D) $f(5)f(15)f(60)f(100)f(500)f(500)/[1 - F(1000)]$
(E) $f(5)f(15)f(60)[1 - F(100)][1 - F(500)]f(500)$

7. ☑ You are given:

(i) At time 4 hours, there are 5 working light bulbs.
(ii) The 5 bulbs are observed for $p$ more hours.
(iii) Three light bulbs burn out at times 5, 9, and 13 hours, while the remaining light bulbs are still working at time $4 + p$ hours.
(iv) The distribution of failure times is uniform on $(0,\omega)$.
(v) The maximum likelihood estimate of $w$ is 29.

Determine $p$.

(A) Less than 10
(B) At least 10, but less than 12
(C) At least 12, but less than 14
(D) At least 14, but less than 16
(E) At least 16

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 365 -->

350 Section 22 Maximum Likelihood Estimation Based On Incomplete Data

8. ☑ For a group of policies, you are given:

(i) Losses follow the distribution function

$$
F(x) = 1 - \frac{\theta}{x}, \quad \theta < x < \infty.
$$

(ii) A sample of 20 losses resulted in the following:

|  Interval | Number of Losses  |
| --- | --- |
|  $x \leq 10$ | 9  |
|  $10 < x \leq 25$ | 6  |
|  $x > 25$ | 5  |

Calculate the maximum likelihood estimate of $\theta$.

(A) 5.00
(B) 5.50
(C) 5.75
(D) 6.00
(E) 6.25

9. ☑ You are given the following claims settlement activity for a book of automobile claims as of the end of 1999:

|  Number of Claims Settled  |   |   |   |
| --- | --- | --- | --- |
|  Year Reported | Year Settled  |   |   |
|   |  1997 | 1998 | 1999  |
|  1997 | Unknown | 3 | 11  |
|  1998 |  | 5 | 2  |
|  1999 |  |  | 4  |

$L =$ (Year Settled–Year Reported) is a random variable describing the time lag in settling a claim. The probability function of $L$ is

$$
f_L(l) = (1 - p)p^l, \quad \text{for } l = 0, 1, 2, \dots.
$$

Determine the maximum likelihood estimate of the parameter $p$.

(A) $\frac{3}{11}$
(B) $\frac{7}{22}$
(C) $\frac{1}{3}$
(D) $\frac{3}{8}$
(E) $\frac{7}{15}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 366 -->

Section 22 Problem Set
351

10. ☑ A group consisting of ten independent lives has a health policy with an ordinary deductible of 250, coinsurance of 80%, and a maximum covered loss of 1,000 (before application of the deductible and coinsurance; the policy limit will be .8(1000 - 250) = 600). In the past year, the following individual payments were made to members of the group:

40, 120, 160, 280, 600, 600 (two limit payments)

Determine the likelihood function for estimating parameters of the ground-up loss distribution using $f(x)$ to represent the probability density function and $F(x)$ to represent the cumulative distribution function.

(A) $f(362.5) \times f(462.5) \times f(512.5) \times f(662.5) \times [1 - F(1000)]^2$
(B) $f(300) \times f(400) \times f(450) \times f(600) \times [1 - F(1000)]^2$
(C) $\frac{f(362.5) \times f(462.5) \times f(512.5) \times f(662.5) \times [1 - F(1000)]^2}{[1 - F(250)]^6}$
(D) $\frac{f(300) \times f(400) \times f(450) \times f(600) \times [1 - F(1000)]^2}{[1 - F(250)]^6}$
(E) $\frac{f(362.5) \times f(462.5) \times f(512.5) \times f(662.5) \times [1 - F(1000)]^2}{[1 - F(312.5)]^6}$

11. ☑ You are given the following

- three losses have been recorded as follows: 200, 300, 500
- losses below 100 have not been recorded
- the random variable $X$ underlying the losses has the density function $f(x; \theta)$ and the distribution function $F(x; \theta)$

Which of the following must be maximized to find the maximum likelihood estimate of $\theta$?

(A) $f[200; \theta] \times f[300; \theta] \times f[500; \theta]$
(B) $\frac{f[200; \theta] \times f[300; \theta] \times f[500; \theta]}{[f[100; \theta]]^3}$
(C) $\frac{f[200; \theta] \times f[300; \theta] \times f[500; \theta]}{[1 - f[100; \theta]]^3}$
(D) $\frac{f[200; \theta] \times f[300; \theta] \times f[500; \theta]}{[F[100; \theta]]^3}$
(E) $\frac{f[200; \theta] \times f[300; \theta] \times f[500; \theta]}{[1 - F[100; \theta]]^3}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 367 -->

Section 22 Maximum Likelihood Estimation Based On Incomplete Data

# Section 22 Problem Set Solutions

1. The density function of a ground up loss $x$ is $f(x) = \frac{1}{\theta}$, and the probability $P[X > 30]$ is $\frac{\theta - 30}{\theta}$. Since there are 8 uncensored losses and 4 limit payments, the likelihood function is $L(\theta) = \left[\prod_{i=1}^{8} f(x_i)\right] \times \left[\frac{\theta - 30}{\theta}\right]^4 = \frac{(\theta - 30)^4}{\theta^{12}}$. The loglikelihood is $\ln L(\theta) = 4 \ln (\theta - 30) - 12 \ln (\theta)$, and setting the derivative equal to 0 results in $\frac{d}{d\theta} \ln L(\theta) = \frac{4}{\theta - 30} - \frac{12}{\theta} = 0$, from which we get $\widehat{\theta} = 45$.

2. The likelihood function is $L(\theta) = [1 - e^{-5 / \theta}]^2 [e^{-5 / \theta} - e^{-10 / \theta}]^2 [e^{-10 / \theta} - e^{-20 / \theta}]^2 [e^{-20 / \theta}]^2$, which, with a little bit of factoring, can be written as $L(\theta) = e^{-70 / \theta}[1 - e^{-5 / \theta}]^4 [1 - e^{-10 / \theta}]^2$. The loglikelihood is $\ell (\theta) = \ln L(\theta) = -\frac{70}{\theta} +4\ln [1 - e^{-5 / \theta}] + 2\ln [1 - e^{-10 / \theta}]$ and $\frac{d}{d\theta}\ell (\theta) = \frac{70}{\theta^2} -\frac{20e^{-5 / \theta}}{\theta^2(1 - e^{-5 / \theta})} -\frac{20e^{-10 / \theta}}{\theta^2(1 - e^{-10 / \theta})}$. We solve $\ell (\theta) = 0$ for $\theta$ to get the mle.

$$
\frac{70}{\theta^2} -\frac{20e^{-5/\theta}}{\theta^2(1 - e^{-5/\theta})} -\frac{20e^{-10/\theta}}{\theta^2(1 - e^{-10/\theta})} = 0 \rightarrow 70 - \frac{20A}{1 - A} -\frac{20A^2}{1 - A^2} = 0, \text{ where } A = e^{-5/\theta}
$$

$$
\rightarrow \frac{70(1 - A^2) - 20A(1 + A) - 20A^2}{1 - A^2} = 0 \rightarrow A = e^{-5/\theta} = .7120, -.8938
$$

(discard the negative root) $\rightarrow \theta = 14.72$.

Note that we could have made the substitution $A = e^{-5 / \theta}$ a little earlier in $L(\theta)$, so that $L(\theta) = A^{14}(1 - A)^{4}(1 - A^{2})^{2}$. We would maximize with respect to $A$ in the same way as before.

Answer D

3. (i) The likelihood function is $L(\theta) = \prod_{i=1}^{9} f(x_i; \theta) \times (P[X > 50])^3$

(we must include a factor of $P[X > 50]$ for each of the three right-censored observation). In the case of the exponential distribution this probability is $P[X > 50] = e^{-50 / \theta}$. The likelihood function becomes

$$
L(\theta) = \prod_{i=1}^{9} f(x_i; \theta) \times (P[X > 50])^3 = \frac{1}{\theta^9} e^{-162 / \theta} \times (e^{-50 / \theta})^3 = \frac{1}{\theta^9} e^{-312 / \theta}.
$$

The loglikelihood is $l(\theta) = -9 \ln(\theta) - \frac{312}{\theta}$, with $\text{mle } \widehat{\theta} = \frac{312}{9} = 34.67$. As in Example 22.2, the estimate of $\theta$ is the total amount paid divided by the number of non-censored losses, which is 9.

(ii) The likelihood function is $L(\theta) = \prod_{i=1}^{9} f(x_i; \theta) \times (P[X > 50])^3 = \left(\frac{1}{\theta}\right)^9 \left(\frac{\theta - 50}{\theta}\right)^3 = \frac{(\theta - 50)^3}{\theta^{12}}$. Then $\frac{d}{d\theta} \ell(\theta) = \frac{3}{\theta - 50} - \frac{12}{\theta} = 0$ results in the mle $\widehat{\theta} = 66.67$.

4. Since only 0's and 1's are being used, the data must be regarded as conditional data given that $X = 0$ or 1. Suppose the Poisson parameter is $\lambda$. With $n$ data points in total, The likelihood function will be $L(\lambda) = \prod_{i=1}^{n} \frac{f(x_i)}{P[X=0 \text{ or } 1]}$. For the Poisson, $f(x) = \frac{e^{-\lambda} \lambda^x}{x!}$, which is $e^{-\lambda}$ for $x = 0$, and it is $e^{-\lambda} \lambda$ for $x = 1$. Also, $P[X = 0 \text{ or } 1] = e^{-\lambda} (1 + \lambda)$.

Since half of the data points are 0's and the other half are 1's,

the likelihood function becomes $L(\lambda) = \frac{(e^{-\lambda})^{n/2} \times (e^{-\lambda} \lambda)^{n/2}}{[e^{-\lambda}(1 + \lambda)]^n} = \left[\frac{\lambda}{(1 + \lambda)^2}\right]^{n/2}$.

This will be maximized where $\frac{\lambda}{(1 + \lambda)^2}$ is maximized.

Taking the natural log, we get $\ln \left(\frac{\lambda}{(1 + \lambda)^2}\right) = \ln \lambda - 2\ln (1 + \lambda)$, which has derivative $\frac{1}{\lambda} - \frac{2}{1 + \lambda}$. Setting this derivative equal to 0 and solving results in $\widehat{\lambda} = 1$ as the mle of $\lambda$.

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 368 -->

Section 22 Problem Set Solutions
353

5. The pdf of $X$ is $f_{X}(x) = -S_{X}^{\prime}(x) = \frac{4x\theta^{4}}{(\theta^{2} + x^{2})^{3}}$, and the natural log of the density is $\ln f(x) = \ln 4 + \ln x + 4\ln \theta - 3\ln (\theta^{2} + x^{2})$.

The derivative with respect to $\theta$ of $\ln f(x)$ is $\frac{d}{d\theta}\ln f(x) = \frac{4}{\theta} -\frac{6\theta}{\theta^2 + x^2}$.

The natural log of the survival function is $\ln S(x) = 4\ln \theta -2\ln (\theta^2 +x^2)$ and the derivative with respect to $\theta$ of $\ln S(x)$ is $\frac{d}{d\theta}\ln S(x) = \frac{4}{\theta} -\frac{4\theta}{\theta^2 + x^2}$.

The likelihood function is $f(2) \times f(4) \times S(4)$, and the derivative of the loglikelihood is $\frac{d}{d\theta} \ell = \frac{4}{\theta} - \frac{6\theta}{\theta^2 + 2^2} + \frac{4}{\theta} - \frac{6\theta}{\theta^2 + 4^2} + \frac{4}{\theta} - \frac{4\theta}{\theta^2 + 4^2} = \frac{12}{\theta} - \frac{6\theta}{\theta^2 + 2^2} - \frac{10\theta}{\theta^2 + 4^2}$.

Over a common denominator, this becomes $\frac{12(\theta^2 + 4)(\theta^2 + 16) - 6\theta \times \theta(\theta^2 + 16) - 10\theta \times \theta(\theta^2 + 4)}{\theta(\theta^2 + 4)(\theta^2 + 16)}$, and setting the numerator equal to 0 results in a quadratic equation in $\theta^2: -4\theta^4 + 104\theta^2 + 768 = 0$. The positive root is $\theta^2 = 32$, so that $\theta = \sqrt{32} = 5.7$. The algebra could have been simplified a little if we had substituted $\lambda = \theta^2$ in the original survival function, to find the mle of $\lambda$.

Answer E

6. If $x$ is the actual loss amount with no censoring or truncation then its contribution to the likelihood function is $f(x)$. If $x$ is a right-censored observation then its contribution to the likelihood function is $1 - F(x)$. The 4th (amount 100) and 5th (amount 500) payments are right-censored. The likelihood function is $f(5)f(15)f(60)[1 - F(100)][1 - F(500)]f(500)$.

Answer E

7. To formulate the likelihood function we must first note that since observation of the bulbs begins at 4 hours, all data is conditional given that $T > 4$. There are 3 known burnout times, so these would be included as conditional density in the likelihood function, and the 2 bulbs that survive $p$ more hours would be included as conditional survival probabilities. The likelihood function is $L = f(5|T > 4) \times f(9|T > 4) \times f(13|T > 4) \times [P(T > 4 + p|T > 4)]^2$.

For the uniform distribution on $(0,\omega)$, $f(t) = \frac{1}{\omega}$, $P(T > 4) = \frac{\omega - 4}{\omega}$,

so $f(t|T > 4) = \frac{1 / \omega}{(\omega - 4) / \omega} = \frac{1}{\omega - 4}$, and $P(T > 4 + p|T > 4) = \frac{\omega - 4 - p}{\omega - 4}$.

The likelihood function is $L = \left(\frac{1}{\omega - 4}\right)^{3} \left(\frac{\omega - 4 - p}{\omega - 4}\right)^{2} = \frac{(\omega - 4 - p)^{2}}{(\omega - 4)^{3}}$.

Then, $\ln L = 2\ln (\omega - 4 - p) - 5\ln (\omega - 4)$, and $\frac{d}{d\omega}\ln L = \frac{2}{\omega - 4 - p} - \frac{5}{\omega - 4}$.

The mle of $\omega$ occurs where $\frac{d}{d\omega}\ln L = 0$, so substituting $\omega = 29$ results in $\frac{2}{29 - 4 - p} - \frac{5}{29 - 4} = 0$, from which we get $p = 15$.

Answer D

8. The likelihood function is the product of probabilities for each interval.

The probability for the interval $x \leq 10$ is $P(X \leq 10) = F(10) = 1 - \frac{\theta}{10} = \frac{10 - \theta}{10}$.

The probability for the interval $10 < x \leq 25$ is $F(25) - F(10) = \frac{\theta}{10} - \frac{\theta}{25} = .06\theta$.

The probability for the interval $x > 25$ is $1 - F(25) = \frac{\theta}{25} = .04\theta$.

The likelihood function is

$L = [F(10)]^9 \times [F(25) - F(10)]^6 \times [1 - F(25)]^5 = (\frac{10 - \theta}{10})^9 (.06\theta)^6 (.04\theta)^5 = c(10 - \theta)^9 \theta^{11}$, where $c = (.1)^9 (.06)^6 (.04)^5$. The log of $L$ is $\ln L = \ln c + 9 \ln (10 - \theta) + 11 \ln \theta$, and the derivative is $\frac{d}{d\theta} \ln L = -\frac{9}{10 - \theta} + \frac{11}{\theta}$. Setting this equal to 0 and solving for $\theta$ results in the mle $\theta = \frac{11}{2}$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 369 -->

Section 22 Maximum Likelihood Estimation Based On Incomplete Data

9. For claims reported in 1997, only those settled in 1 or 2 years can be observed. The likelihood function will be formulated using conditional probabilities related to those events. The likelihood factor for a claim reported in 1997 and settled in 1 year is

$$
\frac{f_L(1)}{f_L(1) + f_L(2)} = \frac{(1 - p)p}{(1 - p)p + (1 - p)p^2} = \frac{1}{1 + p}
$$

and the likelihood factor for a claim reported in 1997 and settled in 2 years $\frac{f_L(2)}{f_L(1) + f_L(2)} = \frac{(1 - p)p^2}{(1 - p)p + (1 - p)p^2} = \frac{p}{1 + p}$.

The denominator $f_L(1) + f_L(2)$ is the probability that a claim was observed in years 1 or 2, so

$P[\text{claim observed in year 1} | \text{claim observed in year 1 or year 2}] = \frac{f_L(1)}{f_L(1) + f_L(2)}$, and

$P[\text{claim observed in year 2} | \text{claim observed in year 1 or year 2}] = \frac{f_L(2)}{f_L(1) + f_L(2)}$

is how the conditional probabilities above are formulated.

For claims reported in 1998, only those settled in 0 or 1 years are observed. The likelihood factor for a claim reported in 1998 and settled in 0 years is $\frac{f_L(0)}{f_L(0) + f_L(1)} = \frac{(1 - p)}{(1 - p) + (1 - p)p} = \frac{1}{1 + p}$, and the likelihood factor for a claim reported in 1998

and settled in 1 year is $\frac{f_L(1)}{f_L(0) + f_L(1)} = \frac{(1 - p)p}{(1 - p) + (1 - p)p} = \frac{p}{1 + p}$.

For claims reported in 1999, only those settled in 0 yrs are observed,

and the likelihood factor is $\frac{f_L(0)}{f_L(0)} = 1$.

The likelihood function for the data set given is

$$
L = \left[ \frac{1}{1 + p} \right]^3 \times \left[ \frac{p}{1 + p} \right]^1 \times \left[ \frac{1}{1 + p} \right]^5 \times \left[ \frac{p}{1 + p} \right]^2 \times [1]^4 = \frac{p^3}{(1 + p)^{11}}.
$$

The log of the likelihood function is $\ln L = 3 \ln p - 11 \ln (1 + p)$.

The maximum is found where $\frac{d}{dp} \ln L = 0 \rightarrow \frac{3}{p} - \frac{11}{1 + p} = 0 \rightarrow p = \frac{3}{8}$ is the maximum likelihood estimate.

Answer D

10. The likelihood function is a product of "likelihood factors", one for each loss recorded. The likelihood factor is the density or probability of that loss occurring. There are 6 losses recorded so the likelihood function will be a product of 6 factors. We use the relationship between the payment and the ground up loss to reconstruct the ground-up loss amount for each payment recorded. If the ground up loss is $x$, with $0 \leq x \leq 1000$, then the payment is $(.8)(x - 250)$, and if the ground up loss is $> 1000$, then the payment is $(.8)(1000 - 250) = 600$. For a payment of 40, the ground up loss is $x$ where $40 = (.8)(x - 250)$, so that $x = 300$. In the same way, we get the following:

|  Payment | 40 | 120 | 160 | 280 | 600  |
| --- | --- | --- | --- | --- | --- |
|  Ground up loss | 300 | 400 | 450 | 600 | ≥ 1000  |

Since only ground up losses above 250 will result in payments being made, all payments are conditional on the ground up loss being over 250. Thus, the likelihood factors for the first 4 payments are $\frac{f(300)}{1 - F(250)}$ (this the conditional density of the ground up loss being 300 given that it is at least 250), and $\frac{f(400)}{1 - F(250)}, \frac{f(450)}{1 - F(250)}, \frac{f(600)}{1 - F(250)}$. The likelihood factors for the last two payments are both $P[X \geq 1000] \times X \geq 250 = \frac{1 - F(1000)}{1 - F(250)}$. The overall likelihood function for the 6 payments listed is $\frac{f(300) \times f(400) \times f(450) \times f(600) \times [1 - F(1000)]^2}{[1 - F(250)]^6}$.

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 370 -->

Section 22 Problem Set Solutions
355

11. The likelihood function is the product of density function values when individual loss amounts are known, and probability values when intervals in which loss amounts occurred are known. When there is truncation from below - no loss below $c$ are recorded, then the conditional density and probability factors (conditional given that the loss is above $c$) are included in the likelihood function. That is the case in this question. As no losses below 100 are recorded, there is truncation from the left at 100. Since actual loss amount are given, we use the conditional density of 200, 300 and 500 given that the loss is above 100.

$$
L(\theta) = f(200; \theta | \text{loss is } >100) \times f(300; \theta | \text{loss is } >100) \times f(500; \theta | \text{loss is } >100)
= \frac{f[200; \theta]}{[1 - F[100; \theta]]} \times \frac{f[300; \theta]}{[1 - F[100; \theta]]} \times \frac{f[500; \theta]}{[1 - F[100; \theta]]}.
$$

Answer E

![img-0.jpeg](_assets/Section 22 Maximum Likelihood Estimation Based On Incomplete Data/p370-i0-img-0.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 371 -->

^{}[]
