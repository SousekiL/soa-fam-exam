<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 23 MLE For The Exponential Distribution -->



<!-- page 372 -->

# Section 23

# MLE For The Exponential Distribution

The material in this section relates to Chapter 11 “Loss Models”.

The suggested time frame for this section is 2 hours.

The exponential distribution has some properties that allow for fairly straightforward maximum likelihood estimation expressions when data is available in a variety of formats (complete random sample, right-censored, truncated, interval grouped). In this section we look at mle for the exponential when data is available in these various formats.

## 23.1 MLE of the Exponential Distribution Based on Complete Data

Example 21.4 in Section 21 showed that when applying the maximum likelihood method to the exponential distribution with mean $\theta$, if the data set consists of a random sample of observations $x_{1}, x_{2}, \ldots, x_{n}$ (complete individual data, with no censoring or truncation), then the maximum likelihood estimator of $\pmb{\theta}$ is the sample mean

$$
\widehat {\boldsymbol {x}} = \frac {1}{n} \times \Sigma \boldsymbol {x} _ {i} \tag {23.1}
$$

This can be seen as follows. The likelihood function is

$$
L (\theta) = \prod_ {i = 1} ^ {n} f (x _ {i}; \theta) = \prod_ {i = 1} ^ {n} \frac {1}{\theta} e ^ {- x _ {i} / \theta} = \frac {1}{\theta^ {n}} e ^ {- (\Sigma x _ {i}) / \theta}
$$

Then the log of the likelihood function is

$$
l (\theta) = \ln [ L (\theta) ] = - n \ln \theta - \frac {1}{\theta} \times \Sigma x _ {i}
$$

We can maximize $L(\theta)$ by maximizing $l(\theta)$.

$$
\frac {d}{d \theta} l (\theta) = - \frac {n}{\theta} + \frac {1}{\theta^ {2}} \times (\Sigma x _ {i}) = 0 \rightarrow \widehat {\theta} = \frac {1}{n} \times \Sigma x _ {i} = \widehat {x}
$$

Note that the mle of $\theta$ is the sample mean.

Another point to note that may be a useful observation is that if we consider the expression $\frac{1}{\theta^n} e^{-c / \theta}$, the value of $\theta$ that maximizes that expression is $\theta = \frac{c}{n}$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 373 -->

358
Section 23 MLE For The Exponential Distribution

In the maximum likelihood estimation done above, $c = \Sigma x_{i}$, which then results in a maximum likelihood estimate of $\theta$ equal to $\frac{\Sigma x_{i}}{n} = \bar{x}$. We are using the following principle:

$$
\text{given } c > 0, \text{ the value of } \theta \text{ that maximizes } \frac{e^{-c/\theta}}{\theta^{n}} \text{ is } \theta = \frac{c}{n} \tag{23.2}
$$

## 23.2 MLE of the Exponential Distribution Based on Policy Limit (Right-Censored) Data

In Example 22.2 in the previous section it was seen that for the exponential distribution with a data set that includes both known exact data points $x_{1}, x_{2}, \ldots, x_{n}$, and $m$ limit payments of amount $u$ each, the mle of the mean of $X$ is

$$
\widehat{\theta} = \frac{\Sigma x_{i} + m u}{n} = \frac{\text{total of all payment amounts}}{\text{number of non-censored payments}} \tag{23.3}
$$

The derivation is as follows. The likelihood function is

$$
L(\theta) = \prod_{i=1}^{n} f(x_{i}) \times [1 - F(u)]^{m} = \frac{1}{\theta^{n}} e^{-(\Sigma x_{i})/\theta} \times (e^{-u/\theta})^{m} = \frac{1}{\theta^{n}} e^{-(\Sigma x_{i} + m u)/\theta}.
$$

The loglikelihood is

$$
\ln L(\theta) = \ell(\theta) = -n \ln \theta - \frac{1}{\theta} \times (\Sigma x_{i} + m u),
$$

and

$$
\frac{d}{d\theta} l(\theta) = -\frac{n}{\theta} + \frac{1}{\theta^{2}} \times (\Sigma x_{i} + m u) = 0 \rightarrow \widehat{\theta} = \frac{\Sigma x_{i} + m u}{n}.
$$

This mle also can be found using Equation 23.2.

## 23.3 MLE of the Exponential Distribution Based on Policy Deductible Data

In Example 22.3 of the previous section, it was seen that for the exponential distribution ground up loss random variable with a deductible applied but no right-censoring, if the data available was the insurance payment amounts $y_{1},\ldots,y_{k}$, then the mle of the mean of the ground up loss distribution was

$$
\widehat{\theta} = \frac{\Sigma y_{i}}{n} = \frac{\text{total of all insurance payment amounts}}{\text{number of insurance payments}} \tag{23.4}
$$

The derivation is as follows. The likelihood function is

$$
L(\theta) = \prod_{i=1}^{n} \frac{f_{X}(x_{i})}{1 - F_{X}(d)} = \frac{\frac{1}{\theta^{n}} e^{-(\Sigma x_{i})/\theta}}{(e^{-d/\theta})^{n+m}} = \frac{1}{\theta^{n}} e^{-(\Sigma x_{i} - n d)/\theta}.
$$

Since $L(\theta)$ can be written in the form $\frac{1}{\theta^n} e^{-(\Sigma x_i - nd)/\theta} = \frac{1}{\theta^n} e^{-c/\theta}$ it follows from Equation 23.2 that the value of $\theta$ that maximizes this likelihood function is

$$
\theta = \frac{c}{n} = \frac{\Sigma x_{i} - nd}{n} = \frac{\Sigma(x_{i} - d)}{n} = \frac{\text{total of all payment amounts}}{\text{number of non-censored payments}}. \tag{23.5}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 374 -->

23.4 MLE of the Exponential Distribution Based on General Policy Limit and Deductible Data
359

When a policy has a deductible $d$, we can also consider the “shifted distribution”. This is just the cost per payment random variable $Y_p$. We can fit a distribution to the data set of non-zero payment amounts. If we assume that the shifted distribution is exponential, then the mle of the mean of the shifted distribution will be the same as that of the ground up loss distribution. The reason that this is true is that if $X$ has an exponential distribution with mean $\theta$, then the conditional distribution of $Y_p = X - d$ given that $X > d$ also has an exponential distribution with the same mean $\theta$. This is due to the “lack of memory property” of the exponential distribution. We can also describe this by saying that if a ground up loss $X$ has an exponential distribution with mean $\theta$, then for any deductible amount $d$, the mean excess loss is also $E[X - d|X > d] = \theta$, and the excess-loss distribution is exponential with the same mean as the ground up loss.

## 23.4 MLE of the Exponential Distribution Based on General Policy Limit and Deductible Data

We now consider a collection of independent losses, all of which are exponential with mean $\theta$, and an insurance policy for each loss. Each policy has its own deductible and maximum covered loss, so that policy $i$ has deductible $d_i$ (which may be 0) and maximum covered loss $u_i$ (which may be $\infty$). We separate policies into four categories:

Category 1: a known loss amount $x_i$, no censoring (no limit) and no truncation (no deductible, $d_i = 0$),

Category 2: a right-censored data value $u_i$, (policy limit payment $u_i < \infty$), no truncation (no deductible, $d_i = 0$),

Category 3: a known data value $x_i$, before application of deductible $d_i > 0$ (truncation at $d_i$), no censoring (no policy limit), and

Category 4: deductible $d_i > 0$, maximum covered loss $u_i < \infty$, policy limit payment $u_i - d_i$.

The likelihood $L$ will be a product of factors based on data from each of the four categories. A data point from Category 1 would be a known loss amount $x_i$ (no truncation or censoring) and would contribute the pdf $f(x_i) = \frac{1}{\theta} e^{-x_i / \theta}$ to $L$.

A data point from Category 2 would be a limit payment $u_i$, and would contribute the survival probability $S(u_i) = e^{-u_i / \theta}$ to $L$.

A data point from Category 3 would be a known loss amount $x_i$ (before deductible) on a policy with deductible $d_i$, and would contribute the conditional pdf

$$
f(x_i | X > d_i) = \frac{\frac{1}{\theta} e^{-x_i / \theta}}{e^{-d_i / \theta}} = \frac{1}{\theta} e^{-(x_i - d_i) / \theta} \text{ to } L.
$$

A data point from Category 4 would be a limit payment based on maximum covered loss $u_i$ for a policy with deductible $d_i$, and would contribute the conditional survival probability

$$
S(u_i | X > d_i) = \frac{e^{-u_i / \theta}}{e^{-d_i / \theta}} = e^{-(u_i - d_i) / \theta} \text{ to } L.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 375 -->

360
Section 23 MLE For The Exponential Distribution

Therefore, $L$ would be of the form

$$
L = \prod_{\mathrm{Cat.}\ 1} \frac{1}{\theta} e^{-x_i/\theta} \times \prod_{\mathrm{Cat.}\ 2} e^{-u_i/\theta} \times \prod_{\mathrm{Cat.}\ 3} \frac{1}{\theta} e^{-(x_i - d_i)/\theta} \times \prod_{\mathrm{Cat.}\ 4} e^{-(u_i - d_i)/\theta}.
$$

Notice that the exponent for each category is the *amount paid* by the insurance policy; for Category 1 the amount paid is the actual loss $x_i$, for Category 2 the amount paid is the limit $u_i$, for Category 3 the amount paid is $x_i - d_i$ (after deductible), and for Category 4 the amount paid is the policy limit $u_i - d_i$. The likelihood function is $L = \frac{1}{\theta^k} \times e^{-A/\theta}$, where $k$ is the total number of data points from Categories 1 and 3 combined (the uncensored, or no-limit data points), and $A$ = total amount paid on all policies. From Equation 23.2 above, we see that the value of $\theta$ that maximizes $L$ is

$$
\widetilde{\theta} = \frac{A}{k} = \frac{\text{total amount of insurance payments}}{\text{number of uncensored observations}} \tag{23.6}
$$

In all cases, with or without policy limit, and with or without policy deductible, this is the mle of the mean $\theta$ of an exponential distribution.

If the shifted distribution is assumed to be exponential, then the mle of its mean will be the same.

Example 23.1. A policy has a deductible of $d = 2$, and a maximum covered loss of $u = 16$. 8 observations of amounts paid by the insurer are available:

1, 2, 6, 8, 10, 14, 14, 14 (the payments of amount 14 are limit payments)

(i) Suppose that the ground up loss distribution is exponential with parameter $\theta$. Find the maximum likelihood estimate of $\theta$.

(ii) Suppose that the shifted loss distribution is exponential with parameter $\theta'$. Find the maximum likelihood estimate of $\theta'$ (when regarding the data as being from a shifted model with a limit of 14 but no deductible).

**Solution.**

Note that we are assuming that the data points are insurance payment amounts after the maximum covered loss of 16 and the deductible of 2 had been imposed.

(i) From the given insurer payments, we find the ground up loss amounts are 3, 4, 8, 10, 12 and 3 ground up losses greater than 16 (resulting in the limit payments of $u - d = 14$). The maximum likelihood estimate is found by maximizing the likelihood function

$$
\begin{aligned}
L(\theta) &amp;= \frac{f_X(3)f_X(4)f_X(8)f_X(10)f_X(12)[1 - F_X(16)]^3}{[1 - F_X(2)]^8} \\
&amp;= \frac{\frac{1}{\theta^5} e^{-(3+4+8+10+12)/\theta}[e^{-16/\theta}]^3}{[e^{-2/\theta}]^8} \\
&amp;= \frac{e^{-69/\theta}}{\theta^5}.
\end{aligned}
$$

Then the loglikelihood is $l(\theta) = -\frac{69}{\theta} - 5 \ln \theta$, so that $l'(\theta) = \frac{69}{\theta^2} - \frac{5}{\theta} = 0$, and the mle of $\theta$ is $\widetilde{\theta} = \frac{69}{5} = 13.8$. Using Equation 23.2 would avoid differentiation.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 376 -->

23.5 Interval Grouped Data and MLE Estimation of the Exponential Distribution 361

We see that, as indicated in the comments before this example, the mle of $\theta$ is

$$
\begin{array}{l}
\bar{\theta} = \frac{\text{total amount of insurance payments}}{\text{number of non-right-censored data points}} \\
= \frac{1 + 2 + 6 + 8 + 10 + (3)(14)}{5} = 13.8.
\end{array}
$$

Note that the estimated expected cost per payment is then $\frac{E[X \wedge 16] - E[X \wedge 2]}{1 - F_X[2]}$, where

$$
E[X \wedge 16] - E[X \wedge 2] = \int_{2}^{16} [1 - F_X(x)] \, dx = \int_{2}^{16} e^{-x/13.8} \, dx = 7.61,
$$

so that $\frac{E[X \wedge 16] - E[X \wedge 2]}{1 - F_X[2]} = \frac{7.61}{e^{-x/13.8}} = 8.80$. The estimated expected cost per payment with maximum covered loss of 16 and a deductible of 2 is 8.8.

(ii) We can estimate the exponential parameter for the shifted model, in which we treat the observations of the amounts paid as if they were from an exponential model of $Y$ with policy limit 14 and no deductible. The likelihood function would be

$$
\begin{array}{l}
L(\theta') = f_Y(1) f_Y(2) f_Y(6) f_Y(8) f_Y(10) [1 - F_X(14)]^3 \\
= \frac{1}{(\theta')^5} e^{-(1 + 2 + 6 + 8 + 10)/\theta'} \times [e^{-14/\theta'}]^3 = \frac{e^{-69/\theta}}{(\theta')^5}.
\end{array}
$$

13.8 can be regarded as the estimate of the average cost per payment after deductible 2.

☐

## 23.5 Interval Grouped Data and MLE Estimation of the Exponential Distribution

Another point to note about maximum likelihood estimation with the exponential distribution relates to data in grouped form when intervals are of the same length.

Suppose that in Example 23.1 the intervals were all of equal length (except the final interval, which has an infinite right side). Now assume that the data set is

|  Interval | (0,5] | (5,10] | (10,15] | (15,∞)  |
| --- | --- | --- | --- | --- |
|  Number of data points | 2 | 2 | 2 | 2  |

The likelihood function is

$$
L(\theta) = [1 - e^{-5/\theta}]^2 \times [e^{-5/\theta} - e^{-10/\theta}]^2 \times [e^{-10/\theta} - e^{-15/\theta}]^2 \times [e^{-15/\theta}]^2.
$$

Since the intervals are of equal length (except for the final interval), $L(\theta)$ can be factored in the form

$$
L(\theta) = (e^{-5/\theta})^2 \times (e^{-10/\theta})^2 \times (e^{-15/\theta})^2 \times [1 - e^{-5/\theta}]^6 = e^{-60/\theta} \times [1 - e^{-5/\theta}]^6,
$$

and then

$$
\ln L(\theta) = -\frac{60}{\theta} + 6 \ln(1 - e^{-5/\theta}).
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 377 -->

362
Section 23 MLE For The Exponential Distribution

Differentiating with respect to $\theta$ and setting to 0 results in

$$
\frac{d}{d\theta} \ln L(\theta) = \frac{60}{\theta^2} - \frac{30 e^{-5/\theta}}{\theta^2 (1 - e^{-5/\theta})} = 0,
$$

resulting in

$$
e^{-5/\theta} = \frac{2}{3}, \text{ or } \widehat{\theta} = 12.33.
$$

Note that if we let $x = e^{-5/\theta}$, the likelihood function becomes

$$
L = (1 - x)^2 (x - x^2)^2 (x^2 - x^3)^2 (x^3)^2 = x^{12} (1 - x)^6,
$$

and

$$
\ln L = 12 \ln x + 6 \ln (1 - x).
$$

Then

$$
\frac{d}{dx} \ln L = \frac{12}{x} - \frac{6}{1 - x} = 0.
$$

results in

$$
x = e^{-5/\theta} = \frac{2}{3} \text{ as before}.
$$

In this example, it is coincidental that the intervals all have the same number of data points. That was not a necessary assumption in order to solve for $\theta$ (but we did need equal sized intervals).

The following example illustrates maximum likelihood estimation with data based on insurance payments from a policy with a franchise deductible.

---

**Example 23.2.**

A ground up loss $X$ has a *franchise* deductible of 5 applied. A random sample of $n = 8$ insurance payments is given:

$$
6, 7, 7, 9, 11, 17, 21, 34
$$

Assuming that $X$ has an exponential distribution, find the mle of the mean of $X$.

**Solution.**

Since the deductible is a franchise deductible, the payment amounts are the actual loss amounts (the $x_i$'s). In the likelihood function we must still use conditional densities, since loss amounts are only known if they are above deductible of 5. The likelihood function is

$$
L(\theta) = \frac{\prod_{i=1}^{n} \left( \frac{1}{\theta} e^{-x_i/\theta} \right)}{(e^{-d/\theta})^n} = \frac{1}{\theta^8} e^{-(\Sigma x_i - 8d)/\theta} = \frac{1}{\theta^8} e^{-(112 - 40)/\theta} = \frac{1}{\theta^8} e^{-(72)/\theta}.
$$

The mle of $\theta$ is $\widehat{\theta} = \frac{72}{8} = 9.0$.

This mle is the same as the mle if the deductible would have been an ordinary deductible. ☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 378 -->

23.5 Interval Grouped Data and MLE Estimation of the Exponential Distribution 363

For an exponential loss distribution with a franchise deductible applied, the mle of $\theta$ will be the same as the mle for an ordinary deductible.

## Example 23.3.

A mortality study of the first year after diagnosis of a certain disease is made on two groups of mice. There are 5 mice in each group. The first group of mice is given a treatment to help cure the disease or prolong life, and the second group is given no treatment. The underlying mortality distribution for untreated mice is assumed to be exponential with constant hazard rate $\lambda$, and the underlying mortality distribution for mice who receive the treatment is assumed to be exponential with constant hazard rate $c\lambda$. Of the group of mice who are given the treatment, there are 2 deaths during the year, these being at times .4 and .7. Of the mice not given the treatment, there are 4 deaths during the year, at times .2, .3, .5 and .7. Find the mle's of $c$ and $\lambda$.

### Solution.

The likelihood function is

$$
\begin{array}{l}
L = c \lambda e ^ {- . 4 c \lambda} \times c \lambda e ^ {-. 7 c \lambda} \times e ^ {- 3 c \lambda} \times \lambda e ^ {-. 2 \lambda} \times \lambda e ^ {-. 3 \lambda} \times \lambda e ^ {-. 5 \lambda} \times \lambda e ^ {-. 7 \lambda} \times e ^ {- \lambda} \\
= \lambda^ {6} \times c ^ {2} \times e ^ {- 4. 1 c \lambda} \times e ^ {- 2. 7 \lambda}.
\end{array}
$$

In constructing this likelihood function we have used the density function $c\lambda e^{-tc\lambda}$ for a treated mouse who dies at time $t$, we have used $e^{-c\lambda}$, the probability of survival to time 1 for a treated mouse who survives the year, we have used the density $\lambda e^{-s\lambda}$ for an untreated mouse who dies at time $s$, and we have used $e^{-\lambda}$, the probability of survival to time 1 for an untreated mouse who survives the year.

Then,

$$
\ln (L) = 6 \ln \lambda + 2 \ln c - 4. 1 c \lambda - 2. 7 \lambda ,
$$

so that

$$
\frac {\partial}{\partial \lambda} \ln (L) = \frac {6}{\lambda} - 4. 1 c - 2. 7 = 0, \quad \frac {\partial}{\partial c} \ln (L) = \frac {2}{c} - 4. 1 \lambda = 0.
$$

Solving these two equations results in $c = 0.3293$ and $\lambda = 1.4815$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 379 -->

364
Section 23 MLE For The Exponential Distribution

# Section 23 Problem Set

## MLE For The Exponential Distribution

Questions 1 to 3 are based on the following random sample of 12 data points from a population distribution $X$: 7, 12, 15, 19, 26, 27, 29, 29, 30, 33, 38, 53

1. ☐ For the exponential distribution, use the maximum likelihood estimate of the mean to estimate the distribution variance.

(A) 300
(B) 400
(C) 500
(D) 600
(E) 700

2. ☐ A policy limit of 30 is imposed on insurance payments. Using the insurance payment data after the limit has been imposed on an exponential ground up distribution $X$, find the mean of $X$ estimated by maximum likelihood estimation.

3. ☐ Apply maximum likelihood estimation in the following situations. In all cases, assume that data is conditional given that $X >$ deductible.

|  Data is | Deductible is | mle applied to  |
| --- | --- | --- |
|  (a) ground up losses | ordinary $d = 5$ | mean of exponential ground up loss  |
|  (b) ground up losses | ordinary $d = 5$ | mean of exponential shifted distribution  |
|  (c) insurance pmts | ordinary $d = 5$ | mean of exponential ground up loss  |
|  (d) insurance pmts | ordinary $d = 5$ | mean of exponential shifted distribution  |
|  (e) ground up losses | franchise $d = 5$ | mean of exponential ground up loss  |

4. ☐ For a dental policy, you are given:

(i) Ground-up losses follow an exponential distribution with mean $\theta$.

(ii) Losses under 50 are not reported to the insurer.

(iii) For each loss over 50, there is a deductible of 50 and a policy limit of 350.

(iv) A random sample of five claim payments for this policy is:

$$
50 \quad 150 \quad 200 \quad 350^{+} \quad 350^{+}
$$

where $+$ indicates that the original loss exceeds 400. Determine the likelihood function $L(\theta)$.

(A) $\frac{1}{\theta^5} e^{-1100/\theta}$

(B) $\frac{1}{\theta^5} e^{-1300/\theta}$

(C) $\frac{1}{\theta^5} e^{-1350/\theta}$

(D) $\frac{1}{\theta^3} e^{-1100/\theta}$

(E) $\frac{1}{\theta^3} e^{-1350/\theta}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 380 -->

Section 23 Problem Set
365

5. Apply maximum likelihood estimation in the following two situations. In both cases, assume that there is an ordinary deductible of 5 and a maximum covered loss of 35, and that data is conditional given that $X > 5$. Assume that the data represents insurance payments:

7, 12, 15, 19, 26, 27, 29, 29, 30, 30, 30, 30 (four limit payments)

(a) Assuming that the ground up loss $X$ is exponential, find the mle of the mean of $X$.
(b) Assuming that the shifted distribution is exponential, find the mle of the mean of the shifted distribution.

6. You are given:

(i) Low-hazard risks have an exponential claim size distribution with mean $\theta$.
(ii) Medium-hazard risks have an exponential claim size distribution with mean $2\theta$.
(iii) High-hazard risks have an exponential claim size distribution with mean $3\theta$.
(iv) No claims from low hazard risks are observed.
(v) Three claims from medium-hazard risks are observed of sizes 1, 2 and 3.
(vi) One claim from a high hazard risk is observed, of size 15.

Determine the maximum likelihood estimate of $\theta$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

7. For a portfolio of policies, you are given:

(i) There is no deductible and the policy limit varies by policy.
(ii) A sample of ten claims is: 350 350 500 500 500+ 1000 1000+ 1000+ 1200 1500 where the + indicates that the loss exceeds the policy limit.
(iii) $\widehat{S}_1(1250)$ is the product limit estimate of $S(1250)$.
(iv) $\widehat{S}_2(1250)$ is the maximum likelihood estimate of $S(1250)$ under the assumption that the losses follow an exponential distribution.

(A) 0.00
(B) 0.03
(C) 0.05
(D) 0.07
(E) 0.09

8. The following six losses were observed in 2005: 100, 300, 300, 400, 700, 1000.

The following three losses have been observed in 2006: 200, 300, 800.

The model for the loss random variable in 2005 is exponential with a mean of $\theta$.

It is assumed that there is $10\%$ inflation in loss amounts from 2005 to 2006.

Two actuaries estimate $\theta$ using maximum likelihood estimation.

Actuary A uses an exponential distribution with mean $1.1\theta$ as the model for the three losses in 2006 combined with the data for 2005 to estimate $\theta$. The estimate is $\widehat{\theta}_A$.

Actuary B also uses an exponential distribution with mean $1.1\theta$ as the model for losses in 2006. Actuary B scales each of the losses for 2005 by $10\%$ and uses those as equivalent losses in 2006 along with the actual three losses in 2006 to estimate $\theta$. The estimate is $\widehat{\theta}_B$.

Find $\widehat{\theta}_B - \widehat{\theta}_A$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 381 -->

366
Section 23 MLE For The Exponential Distribution

9. You are given:
(i) A sample of losses is: 600 700 900
(ii) No information is available about losses of 500 or less.
(iii) Losses are assumed to follow an exponential distribution with mean $\theta$.
Determine the maximum likelihood estimate of $\theta$.

(A) 233
(B) 400
(C) 500
(D) 733
(E) 1233

10. You are given:
(i) A sample of three losses is: 600, 700 and $\geq 900$ (the third loss is known only to be at least 900)
(ii) No information is available about losses of 500 or less.
(iii) Losses are assumed to follow an exponential distribution with mean $\theta$.
Determine the maximum likelihood estimate of $\theta$.

(A) Less than 500
(B) At least 500, but less than 600
(C) At least 600, but less than 700
(D) At least 700, but less than 800
(E) At least 800

11. You are given:
(i) Losses follow an exponential distribution with mean $\theta$.
(ii) A random sample of 20 losses is distributed as follows:

|  Loss Range | Frequency  |
| --- | --- |
|  [0, 1000] | 7  |
|  [(1000, 2000)] | 6  |
|  (2000, ∞) | 7  |

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 1950
(B) At least 1950, but less than 2100
(C) At least 2100, but less than 2250
(D) At least 2250, but less than 2400
(E) At least 2400

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 382 -->

Section 23 Problem Set
367

12. ☑ The random variable $X$ has density function $f(x) = \frac{1}{\lambda} e^{-x / \lambda}$ for $x > 0$. A random sample of three observations of $X$ yields the values $x_{1}, x_{2}$ and $x_{3}$. Find the maximum likelihood estimator of $\lambda$.

(A) $\frac{x_1 + x_2 + x_3}{3}$

(B) $\frac{\log x_1 + \log x_2 + \log x_3}{3}$

(C) $\frac{\frac{1}{x_1} + \frac{1}{x_2} + \frac{1}{x_3}}{3}$

(D) $\exp \left[-\frac{x_1 + x_2 + x_3}{3}\right]$

(E) $(x_{1}x_{2}x_{3})^{1 / 3}$

13. ☑ You are given:

(i) Losses follow an exponential distribution with mean $\theta$.

(ii) A random sample of 25 losses is distributed as follows:

|  Loss Range | Frequency  |
| --- | --- |
|  [0, 1000] | 12  |
|  [(1000, 3000)] | 10  |
|  (3000, ∞) | 3  |

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 1400

(B) At least 1400, but less than 1450

(C) At least 1450, but less than 1500

(D) At least 1500, but less than 1550

(E) At least 1550

14. ☑ Phil and Sylvia are competitors in the light bulb business. Sylvia advertises that her light bulbs burn twice as long as Phil's. You were able to test 20 of Phil's bulbs and 10 of Sylvia's. You assumed that the distribution of the lifetime (in hours) of a light bulb is exponential, and separately estimated Phil's parameter as $\overline{\theta}_P = 1000$ and Sylvia's parameter as $\overline{\theta}_S = 1500$ using maximum likelihood estimation.

Determine $\theta^{*}$, the maximum likelihood estimate of $\theta_{P}$ restricted by Sylvia's claim that $\theta_{S} = 2\theta_{P}$.

(A) Less than 900

(B) At least 900, but less than 950

(C) At least 950, but less than 1000

(D) At least 1000, but less than 1050

(E) At least 1050

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 383 -->

368
Section 23 MLE For The Exponential Distribution

15. ☑ The following claim payment information is available for a collection of policies for which the ground up loss distribution is exponential with mean $\theta$ (all policies have the same ground up loss distribution). Claim payments for 10 policies with no deductible, and no policy limit:

$$
22, 28, 31, 38, 38, 45, 49, 50, 55, 73
$$

Claim payments for 5 policies with no deductible, but with policy limit 50:

$$
18, 29, 37, 42, 50 \text{ (limit payment)}
$$

Claim payments for 5 policies with deductible of 10 and with policy limit 40

(maximum covered loss is 50): 21, 24, 33, 40 (limit payment), 40 (limit payment)

The likelihood function is of the form $\frac{e^{-A/\theta}}{\theta^B}$. Determine $A + B$.

(A) 780
(B) 783
(C) 786
(D) 789
(E) 792

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 384 -->

Section 23 Problem Set Solutions
369

# Section 23 Problem Set Solutions

1. For the exponential distribution with parameter $\theta$, the mle is $\widehat{\theta} = \bar{x} = 26.5$.
The variance of the exponential distribution is the $\theta^2$, so the estimated variance is 702.25.
Answer E

2. After applying the policy limit of 30, the payment amounts will be
7, 12, 15, 19, 26, 27, 29, 29, 30, 30, 30, 30
For the exponential ground up loss distribution $X$, the maximum likelihood estimate of the mean of $X$ is
$$
\frac{\text{total amount paid}}{\text{number of uncensored observations}} = \frac{7 + 12 + 15 + 19 + 26 + 27 + 29 + 29 + 4(30)}{9} = 31.56.
$$

3. Since only losses above the deductible are observed, the data is conditional given that $X > 5$.
(a) and (b) Since the data is ground up losses, the data points are the actual loss amounts (the $x$'s).
The payment amounts are 2, 7, 10, 14, 21, 22, 24, 24, 25, 28, 33, 48.
If the ground up loss $X$ is exponential then the mle of the mean of $X$ is
$$
\frac{\text{total amount paid}}{\text{number of observations}} = 21.5.
$$
If the shifted distribution is exponential, then the mle of the mean of the shifted distribution is the sample mean of the payment amounts, 21.5.

(c) and (d) (Similar to (a) and (b)) If the data represents payment amounts, then the mle of the mean of a ground up exponential distribution is the sample mean of the payment amounts 26.5.
If the shifted distribution is assumed to be exponential then the mle of the mean of the shifted distribution is also the sample mean of the payment amounts 26.5.

(e) Since the data represents ground up losses conditional on $X > 5$, the likelihood function is $\prod_{i=1}^{12} \frac{f(x_i)}{1 - F(d)} = \frac{e^{-(\Sigma x_i) / \theta}}{(e^{-d / \theta})^{12}} = \frac{1}{\theta^{12}} e^{-(\Sigma x_i - 12d) / \theta} = \frac{1}{\theta^{12}} e^{-(318 - 60) / \theta}$,
which is the same as the likelihood function in (a). The mle of $\theta$ is again 21.5.

4. Since there is left truncation at 50, each uncensored loss $x$ contributes to the likelihood function a conditional density factor $f(x|X > 50) = \frac{f(x)}{S(50)} = \frac{\frac{1}{\theta} e^{-x / \theta}}{e^{-50 / \theta}} = \frac{1}{\theta} e^{-(x - 50) / \theta}$,
and each right-censored loss $x$ contributes a conditional survival factor
$P(X > x|X > 50) = \frac{S(x)}{S(50)} = \frac{e^{-x / \theta}}{e^{-50 / \theta}} = e^{-(x - 50) / \theta}$.
$x$ refers to the actual censored loss amount before application of the deductible of 50.
We are given claim payments, so the actual loss amount $x$ is claim payment + 50 for the uncensored claim payments, and the right censored loss amount are 400 (censored claim payment of 350 plus 50). The uncensored losses are 100, 200, 250, and there are two censored loss of 400. The likelihood function is
$$
\begin{array}{l}
L(\theta) = \frac{1}{\theta} e^{-(100 - 50) / \theta} \times \frac{1}{\theta} e^{-(200 - 50) / \theta} \times \frac{1}{\theta} e^{-(250 - 50) / \theta} \times e^{-(400 - 50) / \theta} \times e^{-(400 - 50) / \theta} \\
= \frac{1}{\theta^3} e^{-(1100) / \theta}.
\end{array}
$$
Answer D

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 385 -->

370 Section 23 Parametric Models Mle For The Exponential Distribution

5. (a) and (b) As pointed out in the notes, for an exponential ground up loss, the mle of $\theta$ is $\frac{\text{total amount of insurance payments}}{\text{number of uncensored observations}} = \frac{284}{8} = 35.5$. If the shifted distribution is assumed to be exponential, then the mle of the mean of the shifted distribution is also 35.5.

6. The likelihood function is
$$
L = \frac{1}{2\theta} e^{-1/2\theta} \times \frac{1}{2\theta} e^{-2/2\theta} \times \frac{1}{2\theta} e^{-3/2\theta} \times \frac{1}{3\theta} e^{-15/3\theta} = \frac{1}{24} \times \frac{1}{\theta^2} \times e^{-8/\theta}.
$$
$$
\ln L = -\ln 24 - 4 \ln \theta - \frac{\theta}{\theta}.
$$
$$
\frac{d}{d\theta} \ln L = -\frac{4}{\theta} + \frac{8}{\theta^2} = 0 \rightarrow \widehat{\theta} = \frac{8}{4} = 2.
$$

Answer B

7. The claim amounts, numbers of claims and number at risk at each amount are
$$
y_1 = 350, s_1 = 2, r_1 = 10, y_2 = 500, s_2 = 2, r_2 = 8,
$$
$$
y_3 = 1000, s_3 = 1, r_3 = 5, y_2 = 1200, s_4 = 1, r_4 = 2.
$$

The next claim size is 1500.

The product-limit estimate of $S(1250)$ is the estimate to the largest claim size that is $\leq 1250$, which is 1200. $\widehat{S}_1(1200) = (1 - \frac{2}{10})(1 - \frac{2}{8})(1 - \frac{1}{5})(1 - \frac{1}{2}) = .24$.

Assuming exponential claim size, the maximum likelihood estimate of the mean $\theta$ is
$$
\widehat{\theta} = \frac{\text{total amount paid by insurer}}{\text{number of non-censored claims}} = \frac{350 + 350 + 500 + 500 + 500 + 1000 + 1000 + 1000 + 1200 + + 1500}{7} = 1,129.
$$

The estimate of $S(125)$ under the exponential model is $e^{-1250/1129} = .33$.

The difference between the two estimates is $.33 - .24 = .09$.

Answer E

8. The pdf of the 2005 loss random variable is $\frac{1}{\theta} e^{-x/\theta}$, and the log is $-\ln \theta - \frac{x}{\theta}$.

The pdf of the 2006 loss random variable is $\frac{1}{1.1\theta} e^{-x/1.1\theta}$, and the log is $-\ln 1.1\theta - \frac{x}{1.1\theta}$.

We denote losses as $x_1, \ldots, x_6$ in 2005 and $y_1, y_2, y_3$ in 2006. For Actuary A, the log-likelihood for the 2005 data is $-6 \ln \theta - \frac{\Sigma x_1}{\theta}$, and for the 2006 data it is $-3 \ln 1.1\theta - \frac{\Sigma y_1}{1.1\theta}$.

Actuary A's total log-likelihood is
$$
-6 \ln \theta - \frac{\Sigma x_1}{\theta} - 3 \ln 1.1\theta - \frac{\Sigma y_1}{1.1\theta} = -3 \ln 1.1 - 9 \ln \theta - \frac{\Sigma x_2}{\theta} - \frac{\Sigma y_2}{1.1\theta}.
$$

Actuary B uses scaled losses $1.1x_1, \ldots, 1.1x_6$ and losses $y_1, y_2, y_3$ for the exponential distribution with mean $1.1\theta$. The log-likelihood function for Actuary B is
$$
-9 \ln 1.1\theta - \frac{1.1\Sigma x_1}{1.1\theta} - \frac{\Sigma y_1}{1.1\theta} = -9 \ln 1.1 - 9 \ln \theta - \frac{\Sigma x_2}{\theta} - \frac{\Sigma y_2}{1.1\theta}.
$$

Since the two log-likelihood functions differ by a constant, they will both be maximized at the same value of $\theta$. Therefore $\widehat{\theta}_A = \widehat{\theta}_B$.

9. When we have truncated losses for an exponential distribution, the mle of the ground up exponential mean $\theta$ is $\widehat{\theta} = \frac{\text{total insurance payment}}{\text{number of losses (non-censored)}}$. In this case, the insurance payments are 100, 200 and 400. The mle of $\theta$ is $\frac{100 + 200 + 400}{3} = 233.3$.

Answer A

10. When we have truncated and censored losses for an exponential distribution, the mle of the ground up exponential mean $\theta$ is $\widehat{\theta} = \frac{\text{total insurance payment}}{\text{number of losses (non-censored)}}$. In this case, the insurance payments are 100, 200 and 400. The mle of $\theta$ is $\frac{100 + 200 + 400}{2} = 350$.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 386 -->

Section 23 Problem Set Solutions
371

11. Since the data is in interval grouped form, the likelihood function is
$$
L = \left[ F(1000) - F(0) \right]^7 \times \left[ F(2000) - F(1000) \right]^6 \times \left[ F(\infty) - F(2000) \right]^7
$$
$$
= \left[ 1 - e^{-1000/\theta} \right]^7 \times \left[ e^{-1000/\theta} - e^{-2000/\theta} \right]^6 \times \left[ e^{-2000/\theta} \right]^7
$$

The likelihood function can be factored into
$$
L = \left[ 1 - e^{-1000/\theta} \right]^7 \times \left[ 1 - e^{-1000/\theta} \right]^6 \left[ e^{-1000/\theta} \right]^6 \times \left[ e^{-14,000/\theta} \right]
$$
$$
= \left[ 1 - e^{-1000/\theta} \right]^{13} \times e^{-20,000/\theta} = (1 - y)^{13} \times y^{20}, \text{ where } y = e^{-1000/\theta}
$$

Since $0 < \theta < \infty$, the range for $y$ is $0 < y < 1$.
$$
\frac{dL}{dy} = -13(1 - y)^{12} \times y^{20} + 20(1 - y)^{13} \times y^{19}
$$
$$
= (1 - y)^{12} \times y^{19} \times \left[ 20(1 - y) - 13y \right] = (1 - y)^{12} \times y^{19} \times (20 - 33y).
$$

Setting $\frac{dL}{dy} = 0$ results in critical points $y = 0, \frac{20}{33}, 1$.
$L$ is maximized at $y = e^{-1000/\theta} = \frac{20}{33}$, so that the mle of $\theta$ is $\hat{\theta} = -\frac{1000}{\ln\left(\frac{20}{33}\right)} = 1997$.
Alternatively, from $L = (1 - y)^{13} \times y^{20}$, we get $\ln L = 13 \ln(1 - y) + 20 \ln y$, and then solving $\frac{d}{dy} \ln L = \frac{-13}{1 - y} + \frac{20}{y} = 0$ results in $y = \frac{20}{33}$, as before.

Answer B

12. The mle of the mean of an exponential random variable is the sample mean.
The likelihood function is $L(\lambda) = \left(\frac{1}{\lambda} e^{-x_1/\lambda}\right) \left(\frac{1}{\lambda} e^{-x_2/\lambda}\right) \left(\frac{1}{\lambda} e^{-x_3/\lambda}\right) = \frac{e^{-(x_1 + x_2 + x_3)/\lambda}}{\lambda^3}$.
The loglikelihood is $\ell(\lambda) = \log L(\lambda) = -\frac{x_1 + x_2 + x_3}{\lambda} - 3 \log \lambda$, and the maximum likelihood equation is $\frac{d}{d\lambda} \ell(\lambda) = 0 \rightarrow \frac{x_1 + x_2 + x_3}{3^3} - \frac{3}{\lambda} = 0 \rightarrow \hat{\lambda} = \frac{x_1 + x_2 + x_3}{3} = \hat{X}$.
This is just the mle for the exponential distribution, which is the sample mean.

Answer A

13. Since the data is in interval grouped form, the likelihood function is
$$
L = \left[ F(1000) - F(0) \right]^{12} \times \left[ F(3000) - F(1000) \right]^{10} \times \left[ F(\infty) - F(3000) \right]^{3}
$$
$$
= \left[ 1 - e^{-1000/\theta} \right]^{12} \times \left[ e^{-1000/\theta} - e^{-3000/\theta} \right]^{10} \times \left[ e^{-3000/\theta} \right]^{3}
$$

If we let $y = e^{-1000/\theta}$, then $L = (1 - y)^{12}(y - y^3)^{10}(y^3)^3$, which can be factored into $L = (1 - y)^{22}(1 + y)^{10}y^{19}$. Since $0 < \theta < \infty$, the range for $y$ is $0 < y < 1$.
$\ln L = 22 \ln(1 - y) + 10 \ln(1 + y) + 19 \ln y$, and $\frac{d \ln L}{dy} = \frac{-22}{1 - y} + \frac{10}{1 + y} + \frac{19}{y}$.
Setting this equal to 0 results in $\frac{-22(1 + y)y + 10(1 - y)y + 19(1 - y)(1 + y)}{(1 - y)(1 + y)y} = 0$.
Setting the numerator equal to 0 results in the quadratic equation $-51y^2 - 12y + 19 = 0$.
The solutions are $y = .504$ and $-.739$. We reject the negative root for $y$ since $0 < y < 1$.
Then from $y = e^{-1000/\theta} = .504$, we get $\theta = 1459$.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 387 -->

Section 23 Parametric Models Mle For The Exponential Distribution

14. The likelihood function for Phil's mle is $L_{P}(\theta_{P}) = \prod_{i=1}^{20} \frac{1}{\theta_{p}} e^{-x_{i}/\theta_{p}} = \frac{1}{\theta_{p}^{20}} e^{-\Sigma x_{i}/\theta_{p}}$,

and the likelihood function for Sylvia's mle is $L_{S}(\theta_{S}) = \prod_{j=1}^{10} \frac{1}{\theta_{S}} e^{-y_{j}/\theta_{S}} = \frac{1}{\theta_{S}^{10}} e^{-\Sigma y_{j}/\theta_{S}}$.

The mle of the exponential distribution mean $\theta$ is the sample mean of the data points.

Therefore, $\Sigma x_{i} = 20\widehat{\theta}_{P} = 20,000$, and $\Sigma y_{j} = 10\widehat{\theta}_{S} = 15,000$.

The combined likelihood function, using the restriction $\theta_{S} = 2\theta_{P}$ is

$$
\begin{array}{l}
L = \frac{1}{\theta_{P}^{20}} e^{-\Sigma x_{i}/\theta_{P}} \times \frac{1}{(2\theta_{P})^{10}} e^{-\Sigma y_{j}/2\theta_{P}} = \frac{1}{\theta_{P}^{20}} e^{-20,000/\theta_{P}} \times \frac{1}{(2\theta_{P})^{10}} e^{-15,000/2\theta_{P}} \\
= \frac{1}{2^{10}} \times \frac{1}{\theta_{P}^{30}} e^{-27,500/\theta_{P}}.
\end{array}
$$

Then, $\ln L = -10 \ln 2 - 30 \ln \theta_{P} - \frac{27,500}{\theta_{P}}$, and $\frac{d}{d\theta_{P}} \ln L = -\frac{30}{\theta_{P}} + \frac{27,500}{\theta_{P}^{2}}$.

Setting $\frac{d}{d\theta_P}\ln L = 0$ and solving for $\theta_{P}$ results in $\widehat{\theta}_P = 916.7$.

Note that once the function we wish to maximize is in the form $\frac{1}{2^{10}} e^{-k/\lambda}$, the maximum occurs at $\lambda = \frac{k}{n}$. Thus, when we have $L = \frac{1}{2^{10}} \times \frac{1}{\theta_{P}^{20}} e^{-27,500/\theta_{P}}$, we see that the maximum will occur at $\theta_{p} = \frac{27,500}{30} = 916.7$.

Answer B

15. For a claim payment of amount $x$ that is not a limit payment from a policy with no deductible, the likelihood factor is the pdf $\frac{e^{-x/\theta}}{\theta}$. For a limit payment of 50 from a policy with no deductible but with limit 50, the likelihood factor is $e^{-50/\theta}$.

For a claim payment of amount $x$ that is not a limit payment from a policy with deductible 10, the likelihood factor is the conditional pdf $\frac{e^{-(x+10)/\theta}}{\theta} = \frac{e^{-x/\theta}}{\theta}$. For a limit payment of 40 from a policy with deductible 10 and policy limit 40 (maximum covered loss 50), the likelihood factor is the conditional probability $\frac{e^{-(40+10)/\theta}}{\theta} = e^{-40/\theta}$.

The overall likelihood function will be

$$
\begin{array}{l}
\frac{e^{-22/\theta}}{\theta} \times \frac{e^{-39/\theta}}{\theta} \times \cdots \times \frac{e^{-73/\theta}}{\theta} \times \frac{e^{-18/\theta}}{\theta} \times \cdots \times \frac{e^{-42/\theta}}{\theta} \times e^{-50/\theta} \times \frac{e^{-21/\theta}}{\theta} \times \cdots \times \frac{e^{-33/\theta}}{\theta} \times e^{-40/\theta} \times e^{-40/\theta} \\
= \frac{e^{-763/\theta}}{\theta^{17}}.
\end{array}
$$

$A = 763$, $B = 17$, so that $A + B = 780$.

Answer A

![img-0.jpeg](_assets/Section 23 MLE For The Exponential Distribution/p387-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
