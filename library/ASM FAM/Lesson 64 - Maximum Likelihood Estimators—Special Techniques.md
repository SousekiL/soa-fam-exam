<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 64 Maximum Likelihood Estimators—Special Techniques -->



<!-- page 1235 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 64

# Maximum Likelihood Estimators—Special Techniques

Reading: Loss Models Fifth Edition 11.2–11.4

Most of this lesson is devoted to shortcuts for calculating the maximum likelihood estimator. These may help save you time on exams.

## 64.1 Cases for which the maximum likelihood estimator of the mean equals the sample mean

For many distributions, the MLE of the mean equals the sample mean, making it easy to compute. The following list applies for estimation with complete individual data. It is hard to define the sample mean with grouped data!

1. For the exponential distribution, the MLE of $\theta$ is the sample mean.
2. For a gamma distribution with a fixed $\alpha$ (where you are only estimating $\theta$), $\hat{\theta} = \tilde{x} / \alpha$.
3. For a normal distribution, $\mu$ is estimated as the sample mean. $\hat{\sigma}$ is the square root of $\frac{1}{n}\sum (x_i - \hat{\mu})^2$.
4. For a Poisson distribution, the MLE of $\lambda$ is $\tilde{x}$, the sample mean.
5. For a negative binomial distribution, the maximum likelihood estimate of $r\beta$ is the sample mean, but calculating the maximum likelihood of each parameter individually requires a computer. Given one of the parameters, the maximum likelihood estimate of the other sets $r\beta = \tilde{x}$.

## 64.1.1 Exponential distribution

For the exponential distribution, even when truncated and censored, the MLE of the parameter $\theta$, the mean, is the quotient of exact exposure over number of uncensored observations. Exact exposure is defined as the difference between the observation (which may be censored) and the truncation point (which is 0 if the observation is not truncated).

**EXAMPLE 64A** An insurance coverage has an ordinary deductible of 500 and a maximum covered loss of 10,000. Reported losses (including the deductible) were 1000, 2000, 4000, 8000, and two losses above 10,000. The loss distribution is fitted to an exponential.

Determine the maximum likelihood estimator of the mean.

**SOLUTION**: The likelihood function is

$$
L(\theta) = \frac{(1/\theta^4)e^{-\left(1000 + 2000 + 4000 + 8000 + 2(10,000)\right)/\theta}}{e^{-6(500)/\theta}} = \frac{e^{-32,000/\theta}}{\theta^4}
$$



<!-- page 1236 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

Going through the usual steps,

$$
l(\theta) = -\frac{32,000}{\theta} - 4 \ln \theta
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{32,000}{\theta^2} - \frac{4}{\theta} = 0
$$

$$
\hat{\theta} = \frac{32,000}{4} = \boxed{8000}
$$

Let's express the answer in terms of the shortcut.

There are four uncensored observed events (the two above 10,000 are censored). The exact exposure is $x_i - 500$ for the four observed claims (the first 500 is not part of the exposure, because of the deductible), and 9500 for the losses above 10,000. The maximum likelihood estimator of the mean is therefore:

$$
\hat{\theta} = \frac{500 + 1500 + 3500 + 7500 + 2(9500)}{4} = \boxed{8000}.
$$

Notice the likelihood function in this example, since it comes up frequently. In general, if the likelihood function is

$$
L(\gamma) = \gamma^{-a} e^{-b/\gamma}
$$

then you immediately know that $\hat{\gamma} = b/a$. In fact, this likelihood function is a constant times the probability density function of an inverse gamma with $\theta = b$ and $\alpha = a - 1$, and the mode of an inverse gamma is listed in the tables as $\theta / (\alpha + 1)$.

**EXAMPLE 64B** There are three classes of policyholders.

i) In Class A, losses follow an exponential distribution with mean $\theta$.
ii) In Class B, losses follow an exponential distribution with mean $2\theta$.
iii) In Class C, losses follow a gamma distribution with parameters $\alpha = 4$ and $\theta$.

You observe the following losses:

A: 200, 300, 700
B: 100, 800
C: 400, 1000, 1200

Estimate $\theta$ using maximum likelihood.

**SOLUTION**: Dropping constants, the likelihood function is

$$
\begin{array}{l}
L(\theta) = \left(\frac{e^{-(200+300+700)/\theta}}{\theta^3}\right) \left(\frac{e^{-(100+800)/2\theta}}{\theta^2}\right) \left(\frac{e^{-(400+1000+1200)/\theta}}{\theta^{12}}\right) \\
= \frac{e^{-4250/\theta}}{\theta^{17}} \\
\end{array}
$$

Therefore, $\hat{\theta} = 4250/17 = \boxed{250}$.

## 64.2 Parametrization and shifting

### 64.2.1 Parametrization

MLE's are independent of parametrization. This means that if the parameters are transformed with a one-to-one transformation, the value of the transformed parameter that maximizes the likelihood function is the transformation of the value of the original parameter maximizing the likelihood function. Sometimes, an alternative parametrization is easier to differentiate and solve.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1237 -->

64.3. TRANSFORMATIONS
1215

As an example, let's redo Example 63A. By using the parametrization $\gamma = 1 / \beta$, we can avoid some of the fractions with $\beta$. The density function is then

$$
f (x; \gamma) = \gamma^ {2} x e ^ {- \frac {1}{2} (\gamma x) ^ {2}}
$$

and we proceed as before:

$$
\begin{array}{l} L (\gamma) = \gamma^ {1 0} \left(\prod_ {i = 1} ^ {5} x _ {i}\right) e ^ {- \frac {\gamma^ {2}}{2} \sum_ {i = 1} ^ {5} x _ {i} ^ {2}} \\ l (\gamma) = 1 0 \ln \gamma + \ln \prod_ {i = 1} ^ {5} x _ {i} - \frac {\gamma^ {2}}{2} \sum_ {i = 1} ^ {5} x _ {i} ^ {2} \\ \frac {\mathrm {d} l}{\mathrm {d} \gamma} = \frac {1 0}{\gamma} - \gamma \sum_ {i = 1} ^ {5} x _ {i} ^ {2} = 0 \\ \hat {\gamma} = \sqrt {\frac {1 0}{\sum_ {i = 1} ^ {5} x _ {i} ^ {2}}} = 0. 3 1 2 4 7 \\ \end{array}
$$

The estimated value of $\gamma$ is the reciprocal of the estimated value of $\beta$.

An exponential can be parametrized with $\lambda = 1 / \theta$ and density function

$$
f (x) = \lambda e ^ {- \lambda x}
$$

Building on the shortcut mentioned after Example 64A, whenever the likelihood function is

$$
L (\lambda) = \lambda^ {a} e ^ {- \lambda b}
$$

then you immediately know that the maximum likelihood estimate $\tilde{\lambda} = a / b$. In fact, this likelihood function is a constant times the probability density function of a gamma with $\alpha = a + 1$ and $\theta = 1 / b$, and the distribution tables list the mode of a gamma as $\theta (\alpha - 1)$.

## 64.2.2 Shifting

In the presence of truncation, you may either model the ground-up loss distribution using the above rules, or you may model the payments. These two approaches will usually not give you the same answer. They will give you the same answer for the memoryless exponential distribution.

We have already discussed the modifications needed to handle truncation if you are estimating the ground-up loss distribution.

Modeling payments is known as shifting, since you are fitting losses minus deductible, or shifting the numbers $d$ to the left.

## 64.3 Transformations

MLE's are invariant under one-to-one transformations. If you have a transformed variable, you can untransform it and calculate the MLE of the untransformed variable. Depending on how the parameters were modified when performing the transformation, you may have to modify the results. Three examples of this are the lognormal distribution, the inverse exponential distribution, and the Weibull distribution.

## 64.3.1 Lognormal distribution

The lognormal distribution is a transformed normal distribution. If $X$ has a normal distribution with parameters $\mu$ and $\sigma$, then $e^{X}$ has a lognormal distribution with the same parameters $\mu$ and $\sigma$. To calculate the maximum likelihood estimators of the parameters of a lognormal distribution, undo the transformation—log each of the observations—and then use shortcut #3 on page 1213 to obtain $\hat{\mu}$ and $\hat{\sigma}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1238 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

EXAMPLE 64C You are given the following observations of $X$: 4.9, 1.8, 3.4, 6.9, 4.0.

You fit a lognormal distribution to these observations using the maximum likelihood method.

Determine $\mu$ and $\sigma$.

SOLUTION: $\hat{\mu}$ is the average of the logs of the observations:

$$
\hat{\mu} = \frac{\ln 4.9 + \ln 1.8 + \ln 3.4 + \ln 6.9 + \ln 4.0}{5} = \boxed{1.343722}
$$

On a calculator, it may be faster to calculate the logarithm of the product:

$$
\ln(4.9 \cdot 1.8 \cdot 3.4 \cdot 6.9 \cdot 4.0) = \ln 827.6688 = 6.71861
$$

and then divide by 5.

The sample variance of the logs is:

$$
\frac{\ln^2 4.9 + \ln^2 1.8 + \ln^2 3.4 + \ln^2 6.9 + \ln^2 4.0}{5} - \hat{\mu}^2 = 0.19869
$$

$\hat{\sigma}$ is the square root of the sample variance.

$$
\hat{\sigma} = \sqrt{0.19869} = \boxed{0.4457}
$$

# 64.3.2 Inverse exponential distribution

If $X$ has an exponential distribution with mean $\theta$, then $Y = 1 / X$ has an inverse exponential distribution with parameter $1 / \theta$. Therefore, the MLE of $\theta$ for an inverse exponential is obtained by calculating the MLE of an exponential on the reciprocals of the data, and then inverting this MLE:

$$
\hat{\theta} = \frac{n}{\sum_{i=1}^{n} (1 / x_i)}
$$

or the harmonic mean.

EXAMPLE 64D In a study of insurance claims, you are given the following sample of four losses:

1280 2000 5000 6400

You are to fit an inverse exponential distribution with mean $\theta$ to this data using maximum likelihood methods.

Calculate the resulting estimate of the probability that a loss is less than 5000.

SOLUTION: Using the formula for the MLE given above,

$$
\hat{\theta} = \frac{4}{1/1280 + 1/2000 + 1/5000 + 1/6400} = 2442.75
$$

Therefore, the probability that a loss $X$ is less than 5000 is $F(5000) = e^{-2442.75/5000} = \boxed{0.6135}$.

The estimator can be generalized to right-truncated and left-censored data (the opposite of what we usually have). Suppose there are $n$ non-censored points and $c$ left-censored points. Let $x_i$ be the higher of the censoring point and the data, $i = 1,2,\ldots,n + c$, and let $d_i$ be the right-truncation point for each of the $n + c$ observations. Then

$$
\hat{\theta} = \frac{n}{\sum_{i=1}^{n+c} \left((1/x_i) - (1/d_i)\right)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1239 -->

64.4. SPECIAL DISTRIBUTIONS
1217

## 64.3.3 Weibull distribution

The Weibull distribution is a transformed exponential distribution. If $X$ has an exponential distribution with mean $\theta$, then $X^{1/\tau}$ has a Weibull distribution. However, when performing this transformation, we do not get the parametrization in the Loss Models appendix, since Loss Models uses scale parametrization. The $\theta$ in the Loss Models parametrization is the $\tau^{\text{th}}$ root of the $\theta$ you get when you apply the transformation. Therefore, to calculate the MLE of $\theta$ of a Weibull distribution, if $\tau$ is fixed, you average the $\tau^{\text{th}}$ powers of the observations, or in other words you calculate the $\tau^{\text{th}}$ moment of the observations, but then you take the $\tau^{\text{th}}$ root of the result. Since the exponential shortcut works for censored and truncated data, this will work even for censored and truncated data. We'll redo Example 63A with this shortcut. Here, $\tau = 2$.

$$
\hat{\theta} = \sqrt{\frac{\sum_{i=1}^{5} x_i^2}{5}}
$$

But $\beta = \theta / \sqrt{2}$, so $\hat{\beta} = \sqrt{\frac{\sum_{i=1}^{5} x_i^2}{10}}$, the same formula as we developed above.

Once again: To fit a Weibull with fixed $\tau$ (an exponential would be the special case $\tau = 1$), the formula is

$$
\hat{\theta} = \sqrt{\frac{\sum x_i^2 - \sum d_i^2}{n}} \tag{64.1}
$$

where

$n$ is the number of uncensored observations
$x_i$ are both actual and censored observations
$d_i$ are truncation points (0 for data not truncated)

> Quiz 64-1  In a mortality study, you have the following data for five individuals:

|  i | di | ui | xi  |
| --- | --- | --- | --- |
|  1 | 0 | 35 | —  |
|  2 | 0 | — | 40  |
|  3 | 6 | 30 | —  |
|  4 | 10 | 40 | —  |
|  5 | 40 | — | 50  |

The data are fitted to a Weibull distribution with $\tau = 3$.

You are given that $\Gamma(4/3) = 0.89298$.

Determine the maximum likelihood estimate of mean survival time.

## 64.4 Special distributions

### 64.4.1 Uniform distribution

You should do at least one problem with the uniform distribution and complete individual data to appreciate the situation.

**EXAMPLE 64E**  You are given the following observations of $X$: 4.9, 1.8, 3.4, 6.9, 4.0.

You fit a uniform distribution on $[0, \theta]$ to this data using the maximum likelihood method.

Determine $\theta$.

**SOLUTION**: What is the likelihood function? The uniform density is the constant $\frac{1}{\theta}$, so the likelihood of the five observations is just this constant multiplied by itself 5 times, or

$$
L(\theta) = \frac{1}{\theta^5}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1240 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

Now you can see that logging and differentiating is unnecessary—this function will increase as long as  $\theta$  is decreased. So for what  $\theta$  is the maximum attained? Well, there is one important constraint; the likelihood of an observation is 0 if the observation is more than  $\theta$ . This means that if even one observation is more than  $\theta$ ,  $L(\theta) = 0$  which is certainly not a maximum! So we must set  $\theta$  to no less than the maximum of the observations, here 6.9. Hence  $\theta = \boxed{6.9}$ .

So we see that for a uniform distribution with complete individual data, the MLE is the maximum of the data.

If the data are grouped, or if some observations are censored at a single censoring point:

- If there is at least one censored observation, the MLE is the censoring point times the total number of observations divided by the number of observations below this censoring point. The breakdown of the observations below the censoring point has no effect on the MLE.

For example, if there are 10 observations below 90 and 1 above 90, the MLE is  $\frac{11}{10}(90) = 99$ .

- If the data are grouped but all groups are bounded (there is no group with an upper bound of infinity), then the MLE is the lower of the following two items:

1. The upper bound of the highest interval with data.
2. The lower bound of the highest interval with data, times the total number of observations divided by the number of observations below that number. In other words, the lower bound of the highest interval is treated as if it is the censoring point.

For example, if there are 20 observations between 0 and 100 and 30 between 100 and 200, the MLE is 200, because  $\frac{20 + 30}{20}(100)$  is greater than 200. If there are 20 observations between 0 and 100 and 10 between 100 and 200, the MLE is 150, which is  $\frac{20 + 10}{20}(100)$ .

![img-0.jpeg](_assets/Lesson 64 - Maximum Likelihood Estimators—Special Techniques/p1240-i0-img-0.jpeg)

Quiz 64-2 You have the following data for losses from an insurance coverage:

|  Range | Number of Observations  |
| --- | --- |
|  (0, 1000) | 18  |
|  [1000, 5000) | 32  |
|  [5000, 10000] | 30  |
|  (10000,∞) | 0  |

The underlying distribution is assumed to be uniform on  $(0,\theta]$ . The parameter  $\theta$  is estimated using maximum likelihood.

Determine  $\theta$

# 64.4.2 Pareto distribution

Let's derive a formula to fit  $\alpha$  for a Pareto distribution with fixed  $\theta$  using maximum likelihood. Let's say there are observations  $x_{1},\ldots x_{n}$  plus  $c$  observations censored from above at  $u$  and all observations truncated from below at  $d$ . (If there is no truncation, set  $d = 0$ .) Then the likelihood of the  $x_{i}$ 's, ignoring truncation, is  $\frac{\alpha\theta^{\alpha}}{(\theta + x_i)^{\alpha + 1}}$ . However, we can make the denominator  $(\theta +x_{i})^{\alpha}$  (in other words, drop the 1) since  $\theta +x_{i}$  is a multiplicative constant; only  $\alpha$  is a variable.

The likelihood of each censored observation, ignoring truncation, is  $\theta^{\alpha} / (\theta + u)^{\alpha}$ . Now you see why I dropped the 1 in the previous likelihood, so that I could combine those denominators with these.

For each observation, we must divide by  $1 - F(d)$  for truncation, or by  $\frac{\theta^{\alpha}}{(\theta + d)^{\alpha}}$ . The  $\theta^{\alpha}$ 's will cancel. The likelihood of the data is then

$$
L (\alpha) = \frac {\alpha^ {n} (\theta + d) ^ {(n + c) \alpha}}{\left(\left(\prod_ {i = 1} ^ {n} (\theta + x _ {i})\right) (\theta + u) ^ {c}\right) ^ {\alpha}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1241 -->

64.4. SPECIAL DISTRIBUTIONS
1219

Logging

$$
l(\alpha) = n \ln \alpha + \alpha \ln \frac{(\theta + d)^{n + c}}{\prod_{i=1}^{n+c} (\theta + x_i)}
$$

where $x_i = u$ for $i > n$. Let

$$
K = \ln \frac{(\theta + d)^{n + c}}{\prod_{i=1}^{n+c} (\theta + x_i)} = (n + c) \ln(\theta + d) - \sum_{i=1}^{n+c} \ln(\theta + x_i)
$$

Then

$$
\begin{array}{l}
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{n}{\alpha} + K = 0 \\
\hat{\alpha} = -\frac{n}{K}
\end{array}
$$

This is something like a geometric average.

The formula for $\hat{\alpha}$ for a two-parameter Pareto may be generalized for varying $d_i$ instead of a fixed $d$ by defining $K$ as follows:

$$
K = \sum_{i=1}^{n+c} \ln(\theta + d_i) - \sum_{i=1}^{n+c} \ln(\theta + x_i)
$$

EXAMPLE 64F ☑ An insurance coverage has an ordinary deductible of 500 and a maximum covered loss of 10,000. Reported losses (including the deductible) were 1000, 2000, 4000, 8000, and 2 losses above 10,000. The loss distribution is fitted to a Pareto with $\theta = 5000$.

Determine the maximum likelihood estimator of $\alpha$.

SOLUTION: Defining $K$ as above,

$$
K = \ln \frac{5500^6}{(6000)(7000)(9000)(13,000)(15,000^2)} = -3.68746
$$

Since there are 4 uncensored losses, $\hat{\alpha} = 4/3.68746 = 1.08476$.

For a single-parameter Pareto, set $K$ as follows:

$$
K = \left\{
\begin{array}{l}
\ln \frac{d^{n + c}}{\prod_{i=1}^{n+c} x_i} = (n + c) \ln d - \sum_{i=1}^{n+c} \ln x_i \quad \text{if } d > \theta \\
\ln \frac{\theta^{n + c}}{\prod_{i=1}^{n+c} x_i} = (n + c) \ln \theta - \sum_{i=1}^{n+c} \ln x_i \quad \text{if } d < \theta
\end{array}
\right.
$$

Then $\hat{\alpha} = -n/K$ again.

This formula can be generalized to allow for deductibles $d_i$ varying by observation, as follows:

$$
K = \sum_{i=1}^{n+c} \ln \max(\theta, d_i) - \sum_{i=1}^{n+c} \ln x_i
$$

![img-1.jpeg](_assets/Lesson 64 - Maximum Likelihood Estimators—Special Techniques/p1241-i0-img-1.jpeg)

Quiz 64-3 ☑ On an insurance coverage with ordinary deductible 500 and policy limit 10,000, there are losses of 1000, 3000, and 8000, and two losses at the limit.

Losses are fitted to a two-parameter Pareto with $\theta = 6000$ using maximum likelihood.

Determine the estimate of $\alpha$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1242 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

## 64.4.3 Beta distribution

Let's derive a formula to fit $a$ or $b$ for a beta distribution when the other parameter ($b$ or $a$ respectively) is 1 and $\theta$ is fixed.

If $b = 1$, then the density function is

$$
f(x) = \frac{a x^{a-1}}{\theta^a} \quad 0 < x < \theta
$$

so with $n$ observations $x_1, \ldots, x_n$:

$$
\begin{aligned}
L(a) &amp;= \frac{a^n \left(\prod_{i=1}^{n} x_i\right)^{a-1}}{\theta^{na}} \\
l(a) &amp;= n \ln a + (a - 1) \ln \prod_{i=1}^{n} x_i - n a \ln \theta \\
\frac{\mathrm{d}l}{\mathrm{d}a} &amp;= \frac{n}{a} + \ln \prod_{i=1}^{n} x_i - n \ln \theta = 0 \\
\hat{a} &amp;= \frac{n}{n \ln \theta - \ln \prod_{i=1}^{n} x_i} \\
&amp;= -\frac{n}{\ln \prod_{i=1}^{n} (x_i / \theta)}
\end{aligned}
$$

If $a = 1$, a similar formula can be developed for $b$:

$$
\hat{b} = -\frac{n}{\ln \prod_{i=1}^{n} (1 - x_i / \theta)}
$$

These formulas are like geometric averages.

**EXAMPLE 64G** $\clubsuit$ Losses follow a distribution with probability density function

$$
f(x; \theta) = 0.02(\theta + 1)(x / 50)^\theta \quad 0 < x \leq 50
$$

You are given the following sample of losses:

$$
\begin{array}{cccc}
5 &amp; 10 &amp; 30 &amp; 40 &amp; 40 \\
\end{array}
$$

Determine the maximum likelihood estimate of $\theta$.

**SOLUTION**: The parameter $\theta$ is what we called $a - 1$ above, and the upper bound of the range, what we called $\theta$ above, is 50. The estimate of $a$, dividing each observation by 50 and multiplying them, is

$$
\hat{a} = -\frac{5}{\ln(0.1 \cdot 0.2 \cdot 0.6 \cdot 0.8^2)} = -\frac{5}{\ln 0.00768} = -\frac{5}{-4.86914} = 1.02688
$$

so $\hat{\theta} = 1.02688 - 1 = \boxed{0.02688}$.

Table 64.1 summarizes most of the formulas developed in this lesson.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1243 -->

64.4. SPECIAL DISTRIBUTIONS

In this table,  $n$  is the number of uncensored observations,  $c$  is the number of censored observations,  $d_{i}$  is the truncation point for each observation (0 if untruncated),  $x_{i}$  is the observation if uncensored or the censoring point if censored. The last column (CT?) indicates whether the estimator may be used for right-censored or left-truncated data.

Table 64.1: Summary of maximum likelihood formulas

|  Distribution | Formula | CT?  |
| --- | --- | --- |
|  Exponential | \(\hat{\theta}=\frac{\sum_{i=1}^{n+c}(x_i-d_i)}{n}\) | Yes  |
|  Lognormal | \(\hat{\mu}=\frac{\sum_{i=1}^{n}\ln x_i}{n}\)\(\hat{\sigma}=\sqrt{\frac{\sum_{i=1}^{n}\ln^2x_i}{n}-\hat{\mu}^2}\) | No  |
|  Inverse exponential | \(\hat{\theta}=\frac{n}{\sum_{i=1}^{n}1/x_i}\) | Noa  |
|  Weibull, fixed τ | \(\hat{\theta}=\sqrt{\frac{\sum_{i=1}^{n+c}x_i^{\tau}-\sum_{i=1}^{n+c}d_i^{\tau}}{n}}\) | Yes  |
|  Uniform [0, θ] individual data | \(\hat{\theta}=\max x_i\) | No  |
|  Uniform [0, θ] grouped datab | \(\hat{\theta}=c_j(n/n_j)\)\(c_j=Upper bound of highest finite interval\)\(n_j=number of observations below c_j\) | No  |
|  Two-parameter Pareto, fixed θ | \(\hat{\alpha}=-n/K\)K = \(\sum_{i=1}^{n+c}\ln(\theta+d_i)-\sum_{i=1}^{n+c}\ln(\theta+x_i)\) | Yes  |
|  Single-parameter Pareto, fixed θ | \(\hat{\alpha}=-n/K\)K = \(\sum_{i=1}^{n+c}\ln\max(\theta,d_i)-\sum_{i=1}^{n+c}\ln x_i\) | Yes  |
|  Beta, fixed θ, b = 1 | \(\hat{a}=-n/K\)K = \(\sum_{i=1}^{n}\ln x_i-n\ln\theta\) | No  |
|  Beta, fixed θ, a = 1 | \(\hat{b}=-n/K\)K = \(\sum_{i=1}^{n}\ln(\theta-x_i)-n\ln\theta\) | No  |

aSee Subsection 64.3.2 for a generalization for censored and truncated data
bFormula works only if there is at least one observation above  $c_{j}$  . Otherwise, see Section 64.4.1.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1244 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

# 64.5 Bernoulli technique

Fitting discrete distributions using maximum likelihood will be discussed in Lesson 65, but for now let's calculate the MLE of a Bernoulli. Suppose you have  $m$  observations of 0 and  $n$  observations of 1. Then

$$
L (q) = (1 - q) ^ {m} q ^ {n}
$$

Continuing

$$
l (q) = m \ln (1 - q) + n \ln q
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} q} = - \frac {m}{1 - q} + \frac {n}{q} = 0
$$

$$
m q - n + n q = 0
$$

$$
\hat {q} = \frac {n}{m + n}
$$

Remember this result: whenever  $L(\theta) = \theta^m (1 - \theta)^n$ , the maximum likelihood estimate is  $\hat{\theta} = m / (m + n)$ . In fact,  $\theta^m (1 - \theta)^n$  is a constant times the probability density function of a beta distribution with  $\theta = 1$ ,  $a = m + 1$ , and  $b = n + 1$ , and the mode of a beta distribution is  $\theta (a - 1) / (a + b - 2)$  when  $a, b > 1$ . However, the mode of a beta is not listed in the distribution tables.

EXAMPLE 64H Claim counts follow a geometric distribution. You are given the following data for 261 policyholders:

|  Number of Claims | Number of Policyholders  |
| --- | --- |
|  0 | 186  |
|  1 | 50  |
|  2 | 15  |
|  3 | 7  |
|  4+ | 3  |

Calculate the maximum likelihood estimate of  $\beta$ .

SOLUTION: Let  $p = \beta / (1 + \beta)$ . Then  $p_n = (1 - p)p^n$  and  $\operatorname{Pr}(N \geq 4) = p^4$ . The likelihood function is

$$
\begin{array}{l} L (p) = (1 - p) ^ {1 8 6} \left(p (1 - p)\right) ^ {5 0} \left(p ^ {2} (1 - p)\right) ^ {1 5} \left(p ^ {3} (1 - p)\right) ^ {7} p ^ {4 (3)} \\ = (1 - p) ^ {2 5 8} p ^ {1 1 3} \\ \end{array}
$$

and therefore  $\hat{p} = 113 / (113 + 258) = 0.30458$ . Then

$$
\begin{array}{l} \frac {\beta}{1 + \beta} = 0. 3 0 4 5 8 \\ \hat {\beta} = \frac {0 . 3 0 4 5 8}{0 . 6 9 5 4 2} = \boxed {0. 4 3 8 0} \\ \end{array}
$$

For a Bernoulli, the maximum likelihood estimate of  $q$  is the observed frequency. When maximum likelihood can match the fitted frequencies with the actual exactly, it does!

Here is the principle we've discovered:

Whenever there is one parameter and only two classes of observations, maximum likelihood will assign each class the observed frequency, and you can then solve for the parameter.

Recent exam questions of this style have used Poisson distributions as the underlying distribution.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1245 -->

64.5. BERNOULLI TECHNIQUE
1223

EXAMPLE 64I Claim counts follow a Poisson distribution. You have the following information for a book of business:

|  Number of claims | Number of policyholders  |
| --- | --- |
|  0 claims | 65  |
|  1 or more claims | 35  |

The distribution is fitted using maximum likelihood.

Calculate the fitted probability of 2 claims.

SOLUTION: There are only two classes, so maximum likelihood will assign each class the observed frequency. So for the fitted function, $p_0 = e^{-\lambda} = 0.65$ and $\operatorname{Pr}(N \geq 1) = 1 - e^{-\lambda} = 0.35$. So $\lambda = -\ln 0.65$ and $p_2 = e^{-\lambda} \frac{\lambda^2}{2} = 0.65(-\ln 0.65)^2 / 2 = 0.060312$.

Although I doubt exam questions will go beyond fitting one parameter this way, it works even for more parameters. If you have $p$ parameters and $p + 1$ classes, maximum likelihood will pick the parameters that make fitted equal to observed in all classes.¹

EXAMPLE 64J Claim sizes follow a Weibull distribution. You have the following observations for a book of business:

|  Range | Number of claims in this range  |
| --- | --- |
|  0–1000 | 65  |
|  1000–2000 | 30  |
|  Over 2000 | 5  |

The parameters of the Weibull are fitted using maximum likelihood.

Determine the estimates of $\theta$ and $\tau$.

SOLUTION: Normally you couldn't fit both parameters of a Weibull without an iterative technique, but in this case you can. The fitted distribution will have $F(1000) = 0.65$ and $F(2000) = 0.95$, or $S(1000) = 0.35$ and $S(2000) = 0.05$, so let's solve for $\theta$ and $\tau$.

$$
e^{-(1000/\theta)^\tau} = 0.35 \quad e^{-(2000/\theta)^\tau} = 0.05
$$

$$
\left(\frac{1000}{\theta}\right)^{\tau} = -\ln 0.35 \quad \left(\frac{2000}{\theta}\right)^{\tau} = -\ln 0.05
$$

$$
2^{\tau} = \frac{\ln 0.05}{\ln 0.35}
$$

$$
\hat{\tau} = \frac{\ln \frac{\ln 0.05}{\ln 0.35}}{\ln 2} = 1.512764
$$

$$
\frac{1000}{\theta} = \sqrt[4]{-\ln 0.35}
$$

$$
\hat{\theta} = \frac{1000}{1.512764 - \ln 0.35} = 968.371
$$

![img-2.jpeg](_assets/Lesson 64 - Maximum Likelihood Estimators—Special Techniques/p1245-i0-img-2.jpeg)

Quiz 64-4 Claim sizes follow an exponential distribution. You have observed 535 claims for amounts 1000 and less and 465 claims for amounts greater than 1000.

Determine the maximum likelihood estimate of mean claim size.

We have discussed three likelihood functions you should recognize immediately whenever you see them; for each one, there is a boldface passage in this lesson. They are summarized in Table 64.2.

¹ Bernoulli shortcut is a misnomer in this case.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1246 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

Table 64.2: Common Likelihood Functions, and Their Resulting Estimates

|  When the likelihood function is ... | Then the MLE is ...  |
| --- | --- |
|  L(θ) = θ-a e-b/θ | θ = b/a  |
|  L(θ) = θa e-bθ | θ = a/b  |
|  L(θ) = θa (1 - θ)b | θ = a/a + b  |

# Exercises

64.1. [4B-S94:1] (1 point) You are given the following:

i) The random variable  $X$  has the exponential distribution given by

$$
f (x) = \frac {1}{\theta} e ^ {- x / \theta}, x > 0.
$$

ii) A random sample of three observations of  $X$  yields the values

0.30, 0.55, 0.80.

Determine the value of  $\hat{\theta}$ , the maximum likelihood estimator of  $\theta$ .

(A) Less than 0.5
(B) At least 0.5, but less than 1.0
(C) At least 1.0, but less than 1.5
(D) At least 1.5, but less than 2.0
(E) At least 2.0

64.2. [160-S90:16] Ten laboratory mice are observed for a period of five days.

You are given:

i) Seven mice die during the observation period, with the following distribution of deaths:

|  Exact Time of Death in Days | Number of Deaths  |
| --- | --- |
|  2 | 1  |
|  3 | 2  |
|  4 | 1  |
|  5 | 3  |

ii) The lives in the study are subject to an exponential survival function with mean  $\theta$ .

Determine  $\hat{\theta}$  by the method of maximum likelihood.

(A) 4.0

(B) 4.5

(C) 5.0

(D) 5.5

(E) 6.0

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1247 -->

EXERCISES FOR LESSON 64
1225

64.3. [CAS3-S05:18] The following sample is taken from a distribution with density function

$$
f(x; \theta) = \left(\frac{1}{\theta}\right) e^{-x / \theta}
$$

|  Observation | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  x | 0.49 | 1.00 | 0.47 | 0.91 | 2.47 | 5.03 | 16.09  |

Determine the maximum likelihood estimator of $c$, where $\operatorname{Pr}(X > c) = 0.75$.

(A) Less than 1.0
(B) At least 1.0, but less than 1.2
(C) At least 1.2, but less than 1.4
(D) At least 1.4, but less than 1.6
(E) At least 1.6

64.4. [4B-S98:20] (1 point) You are given the following:

i) The random variable $X$ has the density function

$$
f(x) = \frac{1}{\lambda} e^{-x / \lambda}, \quad 0 < x < \infty, \quad \lambda > 0.
$$

ii) $\lambda$ is estimated by an estimator $\hat{\lambda}$ based on a large random sample of size $n$.
iii) $p$ is the proportion of the observations in the sample that are greater than 1.
iv) The probability that $X$ is greater than 1 is estimated by the estimator $e^{-\frac{1}{\lambda}}$.

Determine the estimator for the probability that $X$ is greater than 1 if $\hat{\lambda}$ is the maximum likelihood estimator.

(A) $\hat{X}$

(B) $e^{-1 / \hat{X}}$

(C) $p$

(D) $-\ln p$

(E) $-\frac{1}{\ln p}$

64.5. A policy has an ordinary deductible of 100 and a maximum covered loss of 1000. You observe the following 10 payments:

15 50 100 215 400 620 750 900 900 900

An exponential distribution is fitted to the ground-up distribution function, using maximum likelihood.

Determine the estimated parameter $\theta$.

64.6. [4-S01:7] You are given a sample of losses from an exponential distribution. However, if a loss is 1000 or greater, it is reported as 1000. The summarized sample is:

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

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 1248 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.7. You are given a sample of losses from an exponential distribution. However, if a loss is 1000 or greater, it is reported as 1000. The summarized sample is:

|  Reported Loss | Number  |
| --- | --- |
|  Less than 1000 | 62  |
|  1000 | 38  |
|  Total | 100  |

Determine the maximum likelihood estimate of $\theta$, the mean of the exponential distribution.

(A) Less than 650
(B) At least 650, but less than 850
(C) At least 850, but less than 1050
(D) At least 1050, but less than 1250
(E) At least 1250

64.8. [4-S01:30] The following are ten ground-up losses observed in 1999:

18 78 125 168 250 313 410 540 677 1100

You are given:

i) The sum of the ten losses equals 3679.
ii) Losses are modeled using an exponential distribution with maximum likelihood estimation.
iii) 5% inflation is expected in 2000 and 2001.
iv) All policies written in 2001 have an ordinary deductible of 100 and a maximum covered loss of 1000. (The maximum payment per loss is 900.)

Determine the expected amount paid per loss in 2001.

(A) 256
(B) 271
(C) 283
(D) 306
(E) 371

64.9. [4-F01:10, FAM-S Sample Question #11] You observe the following five ground-up claims from a data set that is truncated from below at 100:

125 150 165 175 250

You fit a ground-up exponential distribution using maximum likelihood estimation.

Determine the mean of the fitted distribution.

(A) 73
(B) 100
(C) 125
(D) 156
(E) 173

64.10. [4-F04:26, FAM-S Sample Question #39] You are given:

i) A sample of losses is

600 700 900

ii) No information is available about losses of 500 or less.
iii) Losses are assumed to follow an exponential distribution with mean $\theta$.

Determine the maximum likelihood estimate of $\theta$.

(A) 233
(B) 400
(C) 500
(D) 733
(E) 1233

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1249 -->

EXERCISES FOR LESSON 64
1227

64.11. You are given a sample of 7 items:

5 6 9 12 18 20 30

The underlying distribution for the population has hazard rate function

$$
h(x) = \begin{cases}
\lambda_1 &amp; 0 < x \leq 10 \\
\lambda_2 &amp; x > 10
\end{cases}
$$

Determine the maximum likelihood estimators of $\lambda_1$ and $\lambda_2$.

64.12. You are given a sample of 6 claims:

10 30 40 60 90 150

In addition, 2 claims are known to be greater than 200, but their exact amounts are unknown.

The underlying distribution for the population has hazard rate function

$$
h(x) = \begin{cases}
\lambda_1 &amp; 0 < x \leq 50 \\
\lambda_2 &amp; x > 50
\end{cases}
$$

Determine the maximum likelihood estimators of $\lambda_1$ and $\lambda_2$.

64.13. [160-81-99:14] For a study of the failure times of batteries, you are given:

i) Failures are assumed to follow a distribution with hazard rate function

$$
h(t) = \begin{cases}
\lambda_1 &amp; 0 \leq t < 2 \\
\lambda_2 &amp; t \geq 2
\end{cases}
$$

ii) You have the following information on the five batteries in the study:

|  Battery number | Time of failure | Time of withdrawal  |
| --- | --- | --- |
|  1 | 1.7 |   |
|  2 |  | φ2  |
|  3 |  | 2.6  |
|  4 | 3.3 |   |
|  5 |  | φ5  |

iii) $\phi_2 \leq 2; \phi_5 \leq 7.$

iv) The maximum likelihood estimates of $\lambda_1$ and $\lambda_2$ are 0.1087 and 0.2941 respectively.

Determine $|\phi_2 - \phi_5|$.

(A) 1.5
(B) 2.0
(C) 2.5
(D) 3.0
(E) 3.5

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1250 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.14. [4-F00:34] Phil and Sylvia are competitors in the light bulb business. Sylvia advertises that her light bulbs burn twice as long as Phil's. You were able to test 20 of Phil's bulbs and 10 of Sylvia's. You assumed that the distribution of the lifetime (in hours) of a light bulb is exponential, and separately estimated Phil's parameter as $\tilde{\theta}_P = 1000$ and Sylvia's parameter as $\tilde{\theta}_S = 1500$ using maximum likelihood estimation.

Determine $\theta^{*}$, the maximum likelihood estimate of $\theta_{P}$ restricted by Sylvia's claim that $\theta_{S} = 2\theta_{P}$.

(A) Less than 900
(B) At least 900, but less than 950
(C) At least 950, but less than 1000
(D) At least 1000, but less than 1050
(E) At least 1050

64.15. [4-F03:34, FAM-S Sample Question #4] You are given:

i) Low-hazard risks have an exponential claim size distribution with mean $\theta$.
ii) Medium-hazard risks have an exponential claim size distribution with mean $2\theta$.
iii) High-hazard risks have an exponential claim size distribution with mean $3\theta$.
iv) No claims from low-hazard risks are observed.
v) Three claims from medium-hazard risks are observed, of sizes 1, 2 and 3.
vi) One claim from a high-hazard risk is observed, of size 15.

Determine the maximum likelihood estimate of $\theta$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

64.16. [160-S88:17] You are given:

i) 4 lives are observed from time $t = 0$ until death.
ii) Deaths occur at times $t = 1,2,3$, and 4.
iii) The lives are assumed to follow a Weibull distribution with $\tau = 2$.

Determine the maximum likelihood estimator for $\theta$.

64.17. [160-83-94:14] For a complete data study, you are given:

i) The hazard rate function, $h(t) = kt$, $k > 0$, $t > 0$.
ii) The exact times of death are 1, 1, 2, 4, 5, 6, and 6.

Calculate the maximum likelihood estimate of $k$.

(A) 0.09
(B) 0.12
(C) 0.18
(D) 0.25
(E) 0.28

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1251 -->

EXERCISES FOR LESSON 64
1229

64.18. [4-S01:16] A sample of ten losses has the following statistics:

$$
\sum_{i=1}^{10} X^{-2} = 0.00033674
$$
$$
\sum_{i=1}^{10} X^{0.5} = 488.97
$$
$$
\sum_{i=1}^{10} X^{-1} = 0.023999
$$
$$
\sum_{i=1}^{10} X = 31,939
$$
$$
\sum_{i=1}^{10} X^{-0.5} = 0.34445
$$
$$
\sum_{i=1}^{10} X^2 = 211,498,983
$$

You assume that the losses come from a Weibull distribution with $\tau = 0.5$.

Determine the maximum likelihood estimate of the Weibull parameter $\theta$.

(A) Less than 500
(B) At least 500, but less than 1500
(C) At least 1500, but less than 2500
(D) At least 2500, but less than 3500
(E) At least 3500

Use the following information for questions 64.19 and 64.20:

An auto collision coverage has a deductible of 500. Under this coverage, you experience loss amounts (including the deductible) of 600, 700, 900, 1000, and 1500. Assume that claims for losses below the deductible are not submitted.

64.19. You fit the payments to a Weibull distribution with $\tau = 2$ using maximum likelihood.

Determine the median fitted loss size, including the deductible, for submitted claims.

64.20. You fit the original data to a Weibull with $\tau = 2$ using maximum likelihood.

Determine the median fitted loss size, including the deductible, for submitted claims.

64.21. You examine a set of claims on a policy with a policy limit of 100,000. The claims are:

200 1,000 5,000 10,000 20,000 50,000 100,000

The claim for 100,000 was censored at the policy limit.

You fit a Weibull distribution with a fixed $\tau = 2$ to the loss distribution (which includes losses greater than 100,000) using maximum likelihood.

Determine the resulting estimate of $\theta$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1252 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.22. [4-F00:22] You are given the following information about a random sample:

i) The sample size equals five.
ii) The sample is from a Weibull distribution with $\tau = 2$.
iii) Two of the sample observations are known to exceed 50, and the remaining three observations are 20, 30 and 45.

Calculate the maximum likelihood estimate of $\theta$.

(A) Less than 40
(B) At least 40, but less than 45
(C) At least 45, but less than 50
(D) At least 50, but less than 55
(E) At least 55

64.23. [C-S05:31, FAM-S Sample Question #49] Personal auto property damage claims in a certain region are known to follow the Weibull distribution:

$$
F(x) = 1 - e^{-(x/0)^{0.2}}, \quad x > 0
$$

A sample of four claims is:

130  240  300  540

The values of two additional claims are known to exceed 1000.

Determine the maximum likelihood estimate of $\theta$.

(A) Less than 300
(B) At least 300, but less than 1200
(C) At least 1200, but less than 2100
(D) At least 2100, but less than 3000
(E) At least 3000

64.24. [160-S87:16] Five mice are observed over the interval [0, 4]. The time at which each mouse dies is indicated below:

|  Mouse | Exact Time of Death  |
| --- | --- |
|  1 | 2  |
|  2 | 1  |
|  3 | 2  |
|  4 | —  |
|  5 | 3  |

Mouse 4 survives to the end of the observation period. The survival function is assumed to be a Weibull distribution with $\tau = 3$.

Determine the maximum likelihood estimator for $\theta$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1253 -->

EXERCISES FOR LESSON 64
1231

64.25. [C-F06:18, FAM-S Sample Question #54] You are given:

i) At time 4 hours, there are 5 working light bulbs.
ii) The 5 bulbs are observed for $p$ more hours.
iii) Three light bulbs burn out at times 5, 9, and 13 hours, while the remaining light bulbs are still working at time $4 + p$ hours.
iv) The distribution of failure times is uniform on $(0,\omega)$.
v) The maximum likelihood estimate of $\omega$ is 29.

Determine $p$.

(A) Less than 10
(B) At least 10, but less than 12
(C) At least 12, but less than 14
(D) At least 14, but less than 16
(E) At least 16

64.26. The following claim experience is observed:

|  Claim Size | Number of Claims  |
| --- | --- |
|  0–1000 | 30  |
|  1000–2000 | 25  |
|  2000–3000 | 20  |
|  3000+ | 25  |

You fit a uniform distribution $F(x) = x / \theta, 0 \leq x \leq \theta$ to claim sizes using maximum likelihood.

Determine the estimate for $\theta$.

64.27. [4B-S97:8] (2 points) You are given the following:

i) The random variable $X$ has a uniform distribution on the interval $[0, \theta]$.
ii) A random sample of three observations of $X$ has been recorded and grouped as follows:

|  Interval | Number of Observations  |
| --- | --- |
|  [0, k) | 1  |
|  [k, 5) | 1  |
|  [5, θ] | 1  |

Determine the maximum likelihood estimate for $\theta$.

(A) 5
(B) 7.5
(C) 10
(D) $5 + k$
(E) $10 - k$

64.28. [4B-S99:3] (2 points) You are given the following:

i) The random variable $X$ has a uniform distribution on the interval $(0, \theta), \theta > 2$.
ii) A random sample of four observations of $X$ has been recorded and grouped as follows:

|  Interval | Number of Observations  |
| --- | --- |
|  (0,1] | 1  |
|  (1,2] | 2  |
|  (2, θ) | 1  |

Determine the maximum likelihood estimate of $\theta$.

(A) 8/3
(B) 11/4
(C) 14/5
(D) 20/7
(E) 3

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 1254 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.29. [160-F87:3] You have observed 20 lives over the time interval (0, 15). Four deaths occurred during that interval, and the remaining 16 lives are active at $t = 15$.

You are modeling the experience using the following density function:

$$
f(t) = \frac{1}{w}, \quad 0 \leq t \leq w.
$$

Calculate the maximum likelihood estimate of $w$.

(A) 55

(B) 60

(C) 65

(D) 70

(E) 75

64.30. [160-83-97:11] Two research teams studied five diseased cows. You are given:

i) The survival function is $S(t) = (\omega - t) / \omega, 0 \leq t \leq \omega$.

ii) Each cow came under observation at $t = 0$.

iii) The times of death were 1, 3, 4, 4, 6.

iv) Research team X, impatient to publish results, terminated its observations at $t = 5$ and estimated $\omega$ using the method of maximum likelihood with incomplete data.

v) Research team Y waited for the last cow to die and estimated $\omega$ using the method of maximum likelihood with complete data.

Compute the absolute value of the difference between Research Team X's and Research Team Y's maximum likelihood estimates of $\omega$.

(A) 0.25

(B) 0.30

(C) 0.35

(D) 0.40

(E) 0.45

64.31. [160-83-97:13] For a study of four automobile engines, you are given:

i) The engines are subject to a uniform survival distribution with parameter $\omega$.

ii) Failures occurred at times 4, 5, and 7; the remaining engine was still operational at time $r$.

iii) The observation period was from time 3 to time $r$.

iv) The MLE of $\omega$ is 13.67.

Determine $r$.

(A) 11

(B) 12

(C) 13

(D) 14

(E) 15

64.32. [FAM-S Sample Question #88] You are given

i) The random variable $X$ has probability density function

$$
f(x) = \alpha (1500)^{\alpha} (1500 + x)^{-(\alpha + 1)}, \quad \alpha > 0 \text{ and } x > 0
$$

ii) Five sample observations are:

50  250  450  650  850

Calculate the maximum likelihood estimate of $\alpha$.

(A) 0.16

(B) 0.79

(C) 1.85

(D) 2.91

(E) 3.97

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1255 -->

EXERCISES FOR LESSON 64
1233

64.33. [FAM-S Sample Question #89] The following random sample of five claims is drawn from a Poisson distribution with parameters $\alpha$ (unknown) and $\theta = 1$:

1.2  1.6  1.4  and two other values that exceed 2.0

Calculate the maximum likelihood estimate of $\alpha$.

(A) 0.62
(B) 0.72
(C) 0.94
(D) 1.04
(E) 1.15

64.34. [4B-S98:6] (2 points) You are given the following:

i) The random variable $X$ has the density function

$$
f(x) = \alpha (x + 1)^{-a-1},\ 0 < x < \infty,\ a > 0.
$$

ii) A random sample of size $n$ is taken of the random variable $X$.

Determine the limit of $\hat{\alpha}$ as the sample mean goes to infinity, where $\hat{\alpha}$ is the maximum likelihood estimator of $\alpha$.

(A) 0
(B) $1/2$
(C) 1
(D) 2
(E) $\infty$

64.35. The following claim sizes are experienced on an insurance coverage:

100  500  2,000  5,000  10,000

You fit these claim sizes to the distribution

$$
F(x) = 1 - \left(\frac{100}{x}\right)^{\alpha}\quad x \geq 100
$$

using maximum likelihood.

Determine the estimate of $\alpha$.

64.36. A policy has an ordinary deductible of 100 and a maximum covered loss of 10,000. You observe the following six payments:

100  200  500  600  1000  5000

In addition, there are three payments at the limit.

You fit a single parameter Pareto distribution with $\theta = 50$ to the ground up distribution using maximum likelihood.

Determine the estimated parameter $\alpha$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1256 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.37. [C-S07:31] You are given:

i) An insurance company records the following ground-up loss amounts, which are generated by a policy with a deductible of 100:

120 180 200 270 300 1000 2500

ii) Losses less than 100 are not reported to the company.
iii) Losses are modeled using a Pareto distribution with parameters $\theta = 400$ and $\alpha$.

Use the maximum likelihood estimate of $\alpha$ to estimate the expected loss with no deductible.

(A) Less than 500
(B) At least 500, but less than 1000
(C) At least 1000, but less than 1500
(D) At least 1500, but less than 2000
(E) At least 2000

64.38. [160-81-96:14] Two patients were observed over $(0,5]$. You are given:

i) One died at $t = 4$.
ii) The other was still alive at $t = 5$.
iii) The survival function is of the form

$$
S(t) = \left(1 + \frac{t}{10}\right)^{-\theta}, \quad t > 0, \theta > 0.
$$

Determine the maximum likelihood estimate for $\theta$.

(A) 0.6
(B) 0.9
(C) 1.1
(D) 1.3
(E) 2.5

64.39. [4-S00:21] You are given the following five observations:

521 658 702 819 1217

You use the single-parameter Pareto with cumulative distribution function

$$
F(x) = 1 - \left(\frac{500}{x}\right)^{\alpha}, \quad x > 500, \alpha > 0
$$

Calculate the maximum likelihood estimate of the parameter $\alpha$.

(A) 2.2
(B) 2.5
(C) 2.8
(D) 3.1
(E) 3.4

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1257 -->

EXERCISES FOR LESSON 64
1235

64.40. [4-F02:10 A random sample of three claims from a dental insurance plan is given below:

225 525 950

Claims are assumed to follow a Pareto distribution with parameters $\theta = 150$ and $\alpha$.

Determine the maximum likelihood estimate of $\alpha$.

(A) Less than 0.6
(B) At least 0.6, but less than 0.7
(C) At least 0.7, but less than 0.8
(D) At least 0.8, but less than 0.9
(E) At least 0.9

64.41. [4-F03:6, FAM-S Sample Question #2] You are given:

i) Losses follow a Single-parameter Pareto distribution with density function:

$$
f(x) = \frac{\alpha}{x^{\alpha+1}}, \quad x > 1, \quad 0 < \alpha < \infty
$$

ii) A random sample of size five produces three losses with values 3, 6 and 14, and two losses exceeding 25.

Determine the maximum likelihood estimate of $\alpha$.

(A) 0.25
(B) 0.30
(C) 0.34
(D) 0.38
(E) 0.42

64.42. [C-S05:27, FAM-S Sample Question #48] You are given the following 20 bodily injury losses (before the deductible is applied):

|  Loss | Number of Losses | Deductible | Policy Limit  |
| --- | --- | --- | --- |
|  750 | 3 | 200 | ∞  |
|  200 | 3 | 0 | 10,000  |
|  300 | 4 | 0 | 20,000  |
|  > 10,000 | 6 | 0 | 10,000  |
|  400 | 4 | 300 | ∞  |

Past experience indicates that these losses follow a Pareto distribution with parameters $\alpha$ and $\theta = 10,000$.

Determine the maximum likelihood estimate of $\alpha$.

(A) Less than 2.0
(B) At least 2.0, but less than 3.0
(C) At least 3.0, but less than 4.0
(D) At least 4.0, but less than 5.0
(E) At least 5.0

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1258 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.43. [4-F04:18] Let $x_{1}, x_{2}, \ldots, x_{n}$ and $y_{1}, y_{2}, \ldots, y_{m}$ denote independent random samples of losses from Region 1 and Region 2, respectively. Single-parameter Pareto distributions with $\theta = 1$, but different values of $\alpha$, are used to model losses in these regions.

Past experience indicates that the expected value of losses in Region 2 is 1.5 times the expected value of losses in Region 1. You intend to calculate the maximum likelihood estimate of $\alpha$ for Region 1, using the data from both regions.

Which of the following equations must be solved?

(A) $\frac{n}{\alpha} - \sum \ln (x_i) = 0$
(B) $\frac{n}{\alpha} - \sum \ln (x_i) + \frac{m(\alpha + 2)}{3\alpha} - \frac{2\sum\ln(y_i)}{(\alpha + 2)^2} = 0$
(C) $\frac{n}{\alpha} - \sum \ln (x_i) + \frac{2m}{3\alpha(\alpha + 2)} - \frac{2\sum\ln(y_i)}{(\alpha + 2)^2} = 0$
(D) $\frac{n}{\alpha} - \sum \ln (x_i) + \frac{2m}{\alpha(\alpha + 2)} - \frac{6\sum\ln(y_i)}{(\alpha + 2)^2} = 0$
(E) $\frac{n}{\alpha} - \sum \ln (x_i) + \frac{3m}{\alpha(3 - \alpha)} - \frac{6\sum\ln(y_i)}{(3 - \alpha)^2} = 0$

64.44. [4B-S96:29, 4B-S97:10] (2 points) You are given the following:

i) Forty (40) observed losses from a long-term disability policy with a one-year elimination period have been recorded and are grouped as follows:

|  Years of Disability | Number of Losses  |
| --- | --- |
|  (1, 2) | 10  |
|  [2, ∞) | 30  |

ii) You wish to shift the observations by one year and fit them to a Pareto distribution with parameters $\theta$ (unknown) and $\alpha = 1$.

Determine $\hat{\theta}$, the maximum likelihood estimate of $\theta$.

(A) $1 / 3$

(B) $1 / 2$

(C) 1

(D) 2

(E) 3

64.45. The following claim sizes are observed on an insurance coverage:

100 500 1,000 5,000 10,000

You fit a lognormal distribution to this experience using maximum likelihood.

Determine the resulting estimate of $\sigma$.

64.46. You have the following information on claims on an insurance coverage:

|  Range | Number of claims in range  |
| --- | --- |
|  (0, 2500) | 250  |
|  [2500, 5000) | 150  |
|  [5000, ∞) | 100  |

Claims are fitted to a lognormal distribution using maximum likelihood.

Calculate the third quartile of the fitted distribution.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1259 -->

EXERCISES FOR LESSON 64
1237

64.47. [4B-S90:45] (1 point) Let $x_{1}, x_{2}, \ldots, x_{n}$ be a random sample taken from a normal distribution with mean $\mu = 0$ and variance $\sigma^2$. The normal distribution has its probability density function given by $f(x) = \frac{1}{\sigma\sqrt{2\pi}} \cdot e^{-\frac{1}{2} \left(\frac{x - \mu}{\sigma}\right)^2}$.

Which of the following is the maximum likelihood estimator of $\sigma$?

(A) $\sqrt{\frac{\sum x_i^2}{n}}$
(B) $\sqrt{\frac{\sum x_i^2}{n - 1}}$
(C) $\frac{\sum x_i^2}{n}$
(D) $\sqrt{\frac{\sum x_i^2}{n - 1}}$
(E) $\frac{\sum x_i^2}{n - 1}$

64.48. The following are loss sizes of 6 claims:

100  100  150  250  1000  5000

You fit this to the distribution having density function

$$
f(x) = \frac{x}{\theta^2} e^{-x/\theta} \quad x \geq 0
$$

using maximum likelihood.

Determine the resulting estimate of $\operatorname{Pr}(X > 500)$.

64.49. [160-S91:18] You are given:

i) Four independent lives are observed from time $t = 0$ until death.
ii) Deaths occur at times $t = 1, 2, 3$, and 4.
iii) The lives are assumed to be subject to the probability density function

$$
f(t) = \frac{t e^{-t/c}}{c^2}, \qquad t > 0.
$$

Calculate the maximum likelihood estimate for $c$.

(A) 0.20
(B) 0.80
(C) 1.25
(D) 2.50
(E) 5.00

64.50. Auto liability policies sold by your company have a policy limit of 100,000. You have the following information on observed payments on these policies:

|  Range of payments | Number of losses in this range  |
| --- | --- |
|  0–50,000 | 125  |
|  50,000–100,000 | 75  |

Losses on this policy are believed to follow an inverse exponential distribution. The parameter is estimated using maximum likelihood.

Calculate the fitted probability that a loss is greater than 100,000.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1260 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.51. [4B-S94:12] (3 points) You are given the following:

i) Four observations have been made of a random variable having the density function

$$
f(x) = 2\lambda x e^{-\lambda x^2}, \quad x > 0.
$$

ii) Only one of the observations was less than 2.

Determine the maximum likelihood estimate of $\lambda$.

(A) Less than 0.05
(B) At least 0.05 but less than 0.06
(C) At least 0.06 but less than 0.07
(D) At least 0.07
(E) Cannot be determined from the given information

64.52. Auto collision policies are subject to a deductible of 1000. You have the following information on observed payments on these policies. There is no information for losses on which no payments are made.

|  Range of payments | Number of losses with payments in this range  |
| --- | --- |
|  (0, 1000) | 20  |
|  [1000, ∞) | 80  |

Losses on this policy are believed to follow an inverse exponential distribution with parameter $\theta$. The parameter $\theta$ is estimated using maximum likelihood.

Calculate the first quartile of losses in the fitted distribution.

64.53. [FAM-S Sample Question #90] You are given the following observations on 185 small business policies:

|  Number of Claims | Number of Policies  |
| --- | --- |
|  0 | 80  |
|  1 or more | 105  |

The number of claims per policy follows a Poisson distribution with parameter $\lambda$.

Using the maximum likelihood estimate of $\lambda$, determine the estimated probability of a policy having fewer than two claims.

(A) 0.79
(B) 0.84
(C) 0.89
(D) 0.95
(E) 0.98

64.54. Claim counts follow a Poisson distribution. You have the following information regarding claim counts:

i) 85 policyholders submitted 0 claims.
ii) The exact number of claims submitted for 15 policyholders is unknown, but may be either 1 or 2.
iii) Information for policyholders submitting more than 2 claims is unavailable.

Calculate the maximum likelihood estimate of the probability that a policyholder will submit exactly 1 claim.

(A) 0.127
(B) 0.130
(C) 0.133
(D) 0.136
(E) 0.139

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1261 -->

EXERCISES FOR LESSON 64
1239

64.55. For an insurance coverage with policy limit 5, you observe thirty claims for amounts below 5 with sum 45, and twelve claims for 5.

You fit this data to an exponential distribution with integral $\theta$ using maximum likelihood.

Determine $\theta$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

64.56. You are given the following 20 bodily injury losses (before the deductible is applied):

|  Loss | Number of Losses | Deductible | Policy Limit  |
| --- | --- | --- | --- |
|  750 | 3 | 200 | ∞  |
|  200 | 3 | 0 | 10,000  |
|  300 | 4 | 0 | 20,000  |
|  > 10,000 | 6 | 0 | 10,000  |
|  400 | 4 | 300 | ∞  |

Past experience indicates that these losses follow an exponential distribution.

Determine the maximum likelihood estimate of $\theta$.

(A) 3193
(B) 3218
(C) 3259
(D) 4561
(E) 4596

64.57. You are given the following data about loss sizes on an insurance coverage:

|  Range | Number of Losses  |
| --- | --- |
|  0–1000 | 25  |
|  1000–2000 | 15  |
|  2000+ | 10  |

The data are fitted to a Weibull distribution using maximum likelihood.

Determine the estimate of $\tau$.

(A) 0.8
(B) 1.0
(C) 1.2
(D) 1.4
(E) 1.6

## Solutions

64.1. The MLE of an exponential is the mean, or 0.55. (B)

64.2. Notice that there are 10 mice, 3 of whom survive the observation period of 5 days. Using the exponential shortcut, exposure is $1(2) + 2(3) + 1(4) + 3(5) + 3(5) = 42$, and there are 7 events. $42/7 = 6$. (E)

64.3. The maximum likelihood estimator for an exponential distribution is the mean, which is

$$
\hat{\theta} = \frac{0.49 + 1.00 + 0.47 + 0.91 + 2.47 + 5.03 + 16.09}{7} = \frac{26.46}{7} = 3.78
$$

We are asked for the $25^{\text{th}}$ percentile, the number $c$ such that the probability of being greater than $c$ is 0.75, so the probability of being less than $c$ is 0.25. This is $x$ such that:

$$
\begin{array}{l}
e^{-x/3.78} = 0.75 \\
\frac{-x}{3.78} = \ln 0.75 \\
x = -3.78 \ln 0.75 = 3.78(0.287682) = \boxed{1.087438} \quad \text{(B)}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1262 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.4. For an exponential, the MLE is the mean, so $\bar{\lambda} = \bar{X}$, and $e^{-1 / \lambda}$, the estimator of the probability that $X$ is greater than 1, is $e^{-1 / \bar{X}}$. (B)

64.5. The exponential shortcut tells us that the mean is the sum of exposure over the number of uncensored claims. Exposure is the sum of the payments (the payments already account for the limit and the deductible), and there are 7 uncensored claims, so the answer will be $\frac{\sum x_i}{7}$, $x_i$ being the 10 payments. But we'll work it out without the shortcut:

$$
L (\theta) = \left(\frac {1}{\theta}\right) ^ {7} e ^ {- (1 5 + 5 0 + 1 0 0 + 2 1 5 + 4 0 0 + 6 2 0 + 7 5 0) / \theta} \left(e ^ {- 3 (9 0 0) / \theta}\right)
$$

We can ignore the deductible only because this is an exponential distribution; otherwise we couldn't be so sloppy. For an exponential distribution, the conditional distribution of $X - 100 \mid X > 100$ is the same as the unconditional distribution of $X$.

$$
l (\theta) = - 7 \ln \theta - \frac {4 8 5 0}{\theta}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {7}{\theta} + \frac {4 8 5 0}{\theta^ {2}} = 0
$$

$$
- 7 \theta + 4 8 5 0 = 0
$$

$$
\hat {\theta} = \boxed {6 9 2 \frac {\theta}{7}}
$$

64.6. We use the exponential shortcut (page 1213). The exposure is 66,140, and there are 62 uncensored claims, so the MLE is $\hat{\theta} = 66,140 / 62 = \boxed{1066.7742}$. (D)

64.7. Now that you're not given the amounts, as you were in the previous exercise, there are only two categories of loss—less than 1000 and greater than 1000—so the Bernoulli technique is appropriate. Maximum likelihood sets the probability of $X < 1000$ equal to the sample proportion, or 0.62, and $\operatorname{Pr}(X < 1000) = 1 - e^{-1000 / \theta}$, so

$$
\begin{array}{l} 1 - e ^ {- 1 0 0 0 / \theta} = 0. 6 2 \\ \frac {1 0 0 0}{\theta} = - \ln 0. 3 8 = 0. 9 6 7 5 8 4 \\ \hat {\theta} = \frac {1 0 0 0}{0 . 9 6 7 5 8 4} = \boxed {1 0 3 3 . 5 0 2} \quad (\mathbf {C}) \\ \end{array}
$$

64.8. The exponential shortcut estimates $\hat{\theta} = 3679 / 10 = 367.9$. We inflate by multiplying scale parameter $\theta$ by $1.05^2$ to get 405.6096. The expected payment per loss considering deductible and limit is

$$
\begin{array}{l} \mathbf {E} [ X \wedge 1 0 0 0 ] - \mathbf {E} [ X \wedge 1 0 0 ] = 4 0 5. 6 0 9 5 (1 - e ^ {- 1 0 0 0 / 4 0 5. 6 0 9 5}) - 4 0 5. 6 0 9 5 (1 - e ^ {- 1 0 0 / 4 0 5. 6 0 9 5}) \\ = \boxed {2 8 2. 5 1 7 5} \quad (\mathbf {C}) \\ \end{array}
$$

where the LEV formulas are taken from the Loss Models Appendix.

64.9. Since the exponential is memoryless, a ground-up loss of 125 when the loss has to be more than 100 has the same meaning as a ground-up loss of 25 with no deductible. Putting it another way, the exponential shortcut says that the exposure is $25 + 50 + 65 + 75 + 150 = 365$, since claims below 100 are impossible. So the mean is $365 / 5 = \boxed{73}$. (A) If you answered E, make sure you understand why you're wrong.

64.10. Exposure is each loss minus 500, or $100 + 200 + 400 = 700$. $\theta = 700 / 3 = \boxed{233\frac{1}{2}}$. (A)

64.11. The cumulative hazard rate is the integral of $h(u)$ from 0 to $x$, or

$$
H (x) = \left\{ \begin{array}{l l} x \lambda_ {1} &amp; 0 <   x \leq 1 0 \\ 1 0 \lambda_ {1} + (x - 1 0) \lambda_ {2} &amp; x > 1 0 \end{array} \right.
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1263 -->

EXERCISE SOLUTIONS FOR LESSON 64
1241

The survival function is the negative exponential of $H(x)$, or

$$
S(x) = \begin{cases} e^{-x\lambda_1} &amp; 0 < x \leq 10 \\ e^{-10\lambda_1 - (x - 10)\lambda_2} &amp; x > 10 \end{cases}
$$

The probability density function is the negative derivative of $S(x)$, or

$$
f(x) = \begin{cases} \lambda_1 e^{-x\lambda_1} &amp; x \leq 10 \\ \lambda_2 e^{-10\lambda_1 - (x - 10)\lambda_2} &amp; x > 10 \end{cases}
$$

Let $x_i$ be the 3 observations up to 10 and $y_i$ be the other 4 observations. Then the likelihood function is

$$
L(\lambda_1, \lambda_2) = \lambda_1^3 e^{-\lambda_1 \sum x_i} \lambda_2^4 e^{-40\lambda_1} e^{(40 - \sum y_i)\lambda_2}
$$

Notice that the $\lambda_1$ and $\lambda_2$ terms are in separate factors, and so can be maximized separately. We can use the second formula in Table 64.2 for each parameter. For $\lambda_1$, the function to maximize is $\lambda_1^3 e^{-\lambda_1 (40 + \sum x_i)}$, so $\hat{\lambda}_1 = 3 / (40 + \sum x_i) = \boxed{0.05}$. For $\lambda_2$, the function to maximize is $\lambda_2^4 e^{-(\sum y_i - 40)\lambda_2}$, so $\hat{\lambda}_2 = 4 / (\sum y_i - 40) = \boxed{0.1}$.

A way to get the answer quickly is to treat the study as if it were two separate studies: one from time 0 to 10, another from time 10 and on. For each study, the parameter is the number of observations in the range of the study divided by the total exposure of all observations contained within the study. Thus the first 10 of every observation counts as part of the (0, 10] study and not as part of the $(10, \infty)$ study when measuring exposure.

64.12. By integrating the hazard rate function and then exponentiating it, we get the survival function:

$$
S(x) = \begin{cases} e^{-\lambda_1 x} &amp; x \leq 50 \\ e^{-50\lambda_1 - (x - 50)\lambda_2} &amp; x > 50 \end{cases}
$$

and then by differentiating and negating, we get the density function

$$
f(x) = \begin{cases} \lambda_1 e^{-\lambda_1 x} &amp; x \leq 50 \\ \lambda_2 e^{-50\lambda_1 - (x - 50)\lambda_2} &amp; x > 50 \end{cases}
$$

The likelihood of the observations is $f(x)$, except that for the two observations censored at 200 it is $S(200)$. The observations up to 50 sum to 80 and the uncensored ones above 50 sum to 300. The likelihood function is

$$
\begin{aligned}
L(\lambda_1, \lambda_2) &amp;= \lambda_1^3 e^{-80\lambda_1} \lambda_2^3 e^{-150\lambda_1 - (300 - 150)\lambda_2} \left(e^{-2(50)\lambda_1} e^{-2(200 - 50)\lambda_2}\right) \\
&amp;= \lambda_1^3 e^{-330\lambda_1} \lambda_2^3 e^{-450\lambda_2}
\end{aligned}
$$

where the parenthesized term on the first line represents the likelihood of the two censored observations. Since $\lambda_1$ and $\lambda_2$ are in two separate factors, they can be maximized separately. Each one has an expression of the form of the second line of Table 64.2. For $\lambda_1$, we have $\lambda_1^3 e^{-330\lambda_1}$, which is maximized for $\hat{\lambda}_1 = 3/330 = \boxed{1/110}$. For $\lambda_2$, we have $\lambda_2^3 e^{-450\lambda_2}$, which is maximized at $\hat{\lambda}_2 = 3/450 = \boxed{1/150}$.

As in the previous question, the shortcut would be to divide the observations into two studies, and each parameter is the count of uncensored observations within the study over the exposure of all observations within the study period.

64.13. Since exponentials have no memory, we can treat this like two separate studies, one for times 0 to 2 and another for times past 2. For each study, we will use the exponential shortcut. Note that the hazard rate function is the reciprocal of the parameter $\theta$. For the [2,7] study, only batteries 3 through 5 are involved (we're not sure about battery 5), exposure is $0.6 + 1.3 + \max(0, \phi_5 - 2)$ and there is one event, so $1/0.2941 = 3.4 = 1.9 + \max(0, \phi_5 - 2)$ forcing $\phi_5 = 3.5$. For the [0,2] study, there is one event and exposure is $1.7 + \phi_2 + 2 + 2 + 2 = 7.7 + \phi_2 = 1/0.1087 = 9.2$, so $\phi_2 = 9.2 - 7.7 = 1.5$, and $|\phi_2 - \phi_5| = 3.5 - 1.5 = \boxed{2.0}$. (B)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1264 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.14. The exponential shortcut helps, since you know the mean of Phil's bulbs is 1000 and the mean of Sylvia's is 1500. The likelihood for each of Phil's bulbs is

$$
\frac {e ^ {- x / \theta_ {P}}}{\theta_ {P}}
$$

and for Sylvia's, if  $\theta_{S} = 2\theta_{P}$

$$
\frac {e ^ {- x / 2 \theta_ {P}}}{2 \theta_ {P}}
$$

Let  $x_{i}$  be the 20 observations for Phil's bulbs and  $y_{i}$  the 10 observations for Sylvia's bulbs. We know that  $\sum x_{i} = 20\tilde{x} = 20,000$  and  $\sum y_{i} = 10\tilde{y} = 15,000$ . Multiplying 20 of Phil's and 10 of Sylvia's, and dropping the 2's in the denominator as a multiplicative constant:

$$
\begin{array}{l} L (\theta_ {P}) = \frac {e ^ {- \left(\sum x _ {i} / \theta_ {P} + \sum y _ {i} / 2 \theta_ {P}\right)}}{\theta_ {P} ^ {3 0}} \\ = \frac {e ^ {- 2 7 , 5 0 0 / \theta_ {P}}}{\theta_ {P} ^ {3 0}} \\ \end{array}
$$

$$
l (\theta_ {P}) = - 3 0 \ln \theta_ {P} - \frac {2 7 , 5 0 0}{\theta_ {P}}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta_ {P}} = \frac {- 3 0}{\theta_ {P}} + \frac {2 7 , 5 0 0}{\theta_ {P} ^ {2}} = 0
$$

$$
\theta^ {*} = \frac {2 7 , 5 0 0}{3 0} = \boxed {9 1 7} \quad (\mathbf {B})
$$

64.15. The likelihood for medium-hazard risk is  $\frac{1}{20} e^{-x / (2\theta)}$ , and for high-hazard risk replace the 2's with 3's. Ignoring the 2's and 3's in the denominators as multiplicative constants,

$$
L (\theta) = \frac {e ^ {- \left(\frac {1 + 2 + 3}{2 \theta} + \frac {1 5}{2 \theta}\right)}}{\theta^ {4}} = \frac {e ^ {- 8 / \theta}}{\theta^ {4}}
$$

$$
l (\theta) = - 4 \ln \theta - \frac {8}{\theta}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = - \frac {4}{\theta} + \frac {8}{\theta^ {2}} = 0
$$

$$
\hat {\theta} = \boxed {2} \quad (\mathbf {B})
$$

64.16.  $S(x;\theta) = e^{-(x / \theta)^2}$

$$
f (x; \theta) \propto \frac {1}{\theta^ {2}} e ^ {- (x / \theta) ^ {2}}
$$

We'll pretend it's equal; you can ignore multiplicative constants when maximizing likelihood.

$$
L (\theta) = \frac {1}{\theta^ {8}} e ^ {- (1 + 4 + 9 + 1 6) / \theta^ {2}}
$$

$$
l (\theta) = - 8 \ln \theta - \frac {3 0}{\theta^ {2}}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {- 8}{\theta} + \frac {6 0}{\theta^ {3}} = 0
$$

$$
- 8 \theta^ {2} + 6 0 = 0
$$

$$
\theta^ {2} = \frac {1 5}{2}
$$

$$
\hat {\theta} = \boxed {2.7386}
$$

Alternatively, we can use the Weibull shortcut here:  $\theta = \sqrt{\frac{\sum x_i^2}{4}}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1265 -->

EXERCISE SOLUTIONS FOR LESSON 64
1243

64.17. This is a Weibull with $\tau = 2$. If we integrate and exponentiate the hazard rate function to get the survival function, we find that $S(t) = e^{-kt^2 /2}$. Reparametrizing with parameter $\theta$, the form is $S(t) = e^{-(\frac{t}{\theta})^2}$, so $k = \frac{2}{\theta^2}$.

Using our shortcut to solve for $\theta$:

$$
\hat{\theta}^2 = \frac{1^2 + 1^2 + 2^2 + 4^2 + 5^2 + 6^2 + 6^2}{7} = \frac{119}{7} = 17.
$$

So $k = \frac{2}{17} = \boxed{0.12}$. (B)

64.18. We use the Weibull shortcut on page 1217. This says that we take the $\tau$'th root (which would be squaring here) of the $\tau$'th moment (488.97/10 in our case). So the answer is $48.897^2 = \boxed{2390.9166}$. (C)

64.19. Using the Weibull shortcut, $\hat{\theta} = \sqrt{\frac{100^2 + 200^2 + 400^2 + 500^2 + 1000^2}{5}} = \sqrt{\frac{1,460,000}{5}} = 540.37$. The median of the payment is the point such that $e^{-(\frac{x}{\theta})^2} = \frac{1}{2}$, or $(\frac{x}{\theta})^2 = \ln 2$, or $\frac{x}{\theta} = \sqrt{\ln 2}$, or $x = \theta \sqrt{\ln 2}$, and the claim size is 500 higher than the payment, so the answer is $500 + 540.37\sqrt{\ln 2} = \boxed{949.89}$.

64.20. The data are truncated at 500, so the likelihood is $\frac{F(x; \theta)}{1 - F(500; \theta)}$. From basic principles:

$$
L(\theta) = \frac{e^{-\frac{1}{\theta^2}} \left(\sum x_i^2\right) \theta^{-10}}{e^{-\frac{1}{\theta^2} (5) (500^2)}}
$$

$$
l(\theta) = -\frac{1}{\theta^2} \left(\sum x_i^2 - 5(500^2)\right) - 10 \ln \theta
$$

$$
\sum x_i^2 - 5(500^2) = 3,660,000
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{2}{\theta^3} (3,660,000) - \frac{10}{\theta} = 0
$$

$$
\hat{\theta} = \sqrt{\frac{3,660,000}{5}} = 855.57
$$

Alternatively, we could use the Weibull shortcut. Undoing the transformation from an exponential means squaring the observations and the deductible, so we'd divide $\sum x_i^2 - 5(500^2)$ by the number of uncensored observations. Here, all 5 observations are uncensored. So we get $\frac{\sum x_i^2 - 5(500^2)}{5}$. As usual, we have to take the $\tau^{\text{th}}$ root of this to get $\theta$.

The median of the claims is $x$ such that $F(x)$ is halfway between $F(500)$ and 1.

$$
F(500) = 1 - e^{-(500/855.57)^2} = 0.2893
$$

Therefore the median is $x$ such that $F(x) = \frac{1 + 0.2893}{2} = 0.6447$. We have:

$$
1 - e^{-(x / \hat{\theta})^2} = 0.6447
$$

$$
e^{-(x / \hat{\theta})^2} = 0.3553
$$

$$
\left(\frac{x}{\hat{\theta}}\right)^2 = -\ln 0.3553
$$

$$
x = \hat{\theta} \sqrt{-\ln 0.3553} = 855.57 \sqrt{-\ln 0.3553} = \boxed{870.33}
$$

64.21. The Weibull shortcut, which works even with censoring, tells us to divide the sum of the squares of all observations (including the censored one) by the number of uncensored observations (6), and then to take the $\tau^{\text{th}}$ root, to obtain

$$
\theta = \sqrt{\frac{\sum x_i^2}{6}} = \sqrt{\frac{1.302604 \cdot 10^{10}}{6}} = \boxed{46594}.
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1266 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

To work it out from first principles: The density function is $f(x_{i}) = \frac{2(x_{i} / \theta)^{2}e^{-(x_{i} / \theta)^{2}}}{x_{i}}$. Multiplying this over the 6 uncensored observations, we get

$$
\frac {2 ^ {6} \left(\prod_ {i = 1} ^ {6} x _ {i}\right) e ^ {- \sum_ {i = 1} ^ {6} x _ {i} ^ {2} / \theta^ {2}}}{\theta^ {1 2}}
$$

The distribution function at 100,000 is $F(100,000) = 1 - e^{-(100,000 / \theta)^2}$. Multiplying this by the above product results in the likelihood function. If we drop the constants and let $x_7 = 100,000$, we get:

$$
L (\theta) = \left(\frac {1}{\theta^ {1 2}}\right) e ^ {- \sum_ {i = 1} ^ {7} x _ {i} ^ {2} / \theta^ {2}}
$$

$$
l (\theta) = - 1 2 \ln \theta - \frac {\sum_ {i = 1} ^ {7} x _ {i} ^ {2}}{\theta^ {2}}
$$

$$
\frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {- 1 2}{\theta} + \frac {2 \sum_ {i = 1} ^ {7} x _ {i} ^ {2}}{\theta^ {3}} = 0
$$

$$
\theta = \sqrt {\frac {\sum_ {i = 1} ^ {7} x _ {i} ^ {2}}{6}} \quad \text{and} \quad \sum_ {i = 1} ^ {7} x _ {i} ^ {2} = 1.302604 \cdot 10 ^ {10}
$$

$$
\hat {\theta} = \boxed {4 6, 5 9 4}
$$

64.22. We could use the Weibull shortcut, but we'll do it from first principles. The density is

$$
f (x; \theta) = \frac {2 x}{\theta^ {2}} e ^ {- (x / \theta) ^ {2}}
$$

and the probability of exceeding 50 is the survival function, or

$$
\Pr (X > 5 0) = e ^ {- (5 0 / \theta) ^ {2}}.
$$

Multiplying the three observations and two factors for the censored distributions, and dropping some multiplicative constants,

$$
L (\theta) = \frac {1}{\theta^ {6}} e ^ {- (2 0 ^ {2} + 3 0 ^ {2} + 4 5 ^ {2}) / \theta^ {2}} e ^ {- 2 (5 0 ^ {2}) / \theta^ {2}} = \frac {1}{\theta^ {6}} e ^ {- 8 3 2 5 / \theta^ {2}}
$$

$$
l (\theta) = - 6 \ln \theta - \frac {8 3 2 5}{\theta^ {2}}
$$

$$
\begin{array}{l} \frac {\mathrm {d} l}{\mathrm {d} \theta} = \frac {- 6}{\theta} + \frac {2 (8 3 2 5)}{\theta^ {3}} = 0 \\ - 6 \left(\theta^ {2}\right) + 1 6, 6 5 0 = 0 \\ \hat {\theta} = \sqrt {\frac {1 6, 6 5 0}{6}} = \boxed {5 2, 6 7 8 3} \quad (\mathbf {D}) \\ \end{array}
$$

64.23. This exercise can be done from first principles, or using our Weibull shortcut.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1267 -->

EXERCISE SOLUTIONS FOR LESSON 64
1245

Directly, the likelihood, ignoring constants, is

$$
L(\theta) = \left(\frac{1}{\theta^{0.2}}\right)^4 e^{\left[-130^{0.2} - 240^{0.2} - 300^{0.2} - 540^{0.2} - 2(1000^{0.2})\right] / \theta^{0.2}} = \frac{1}{\theta^{0.8}} e^{-20.25053 / \theta^{0.2}}
$$

$$
l(\theta) = -0.8 \ln \theta - \frac{20.25053}{\theta^{0.2}}
$$

$$
l'(\theta) = \frac{-0.8}{\theta} + 0.2 \frac{20.25053}{\theta^{1.2}} = 0
$$

$$
20.25053 - 4 \theta^{0.2} = 0
$$

$$
\hat{\theta} = \left(\frac{20.25053}{4}\right)^5 = \boxed{3325.69} \quad \text{(E)}
$$

The shortcut would allow us to write the last line immediately: take the sum of all observations, including censored observations, raised to the 0.2, and divide by the number of uncensored observations (4), then take the $0.2^{\text{th}}$ root (or the $5^{\text{th}}$ power) of the result.

64.24. Using the Weibull shortcut,

$$
\hat{\theta} = \sqrt[3]{\frac{2^3 + 1^3 + 2^3 + 4^3 + 3^3}{4}} = \sqrt[3]{\frac{108}{4}} = \boxed{3}
$$

64.25. First shift everything from 4 to 0. Then, as we discussed in Subsection 64.4.1, the shortcut is that the maximum likelihood estimate is the censoring point times total observation count divided by uncensored observation count. Here there are 3 uncensored and 5 total observations, and the shifted estimate is $29 - 4 = 25$, so

$$
\left(\frac{5}{3}\right) p = 25
$$

$$
p = \boxed{15} \quad \text{(D)}
$$

64.26. This exercise can be done using the shortcut for the uniform distribution mentioned in the lesson. There are 100 total observations and 75 below 3000, so $\hat{\theta} = \frac{100}{75}(3000) = \boxed{4000}$.

The following shows you how to do it from first principles. $\theta$ must be at least 3000, or else the likelihood is 0. The likelihood of an observation being in a bounded interval of length $c$ is $\frac{c}{\theta}$. The intervals up to 3000 in this problem all have length $c = 1000$. The likelihood of an observation being in an interval above 3000, since it also has to be below $\theta$, is $\frac{\theta - 3000}{\theta}$.

$$
L(\theta) = \left(\frac{1000}{\theta}\right)^{75} \left(\frac{\theta - 3000}{\theta}\right)^{25}
$$

$$
l(\theta) = -100 \ln \theta + 25 \ln(\theta - 3000) \quad \text{ignoring constants}
$$

$$
\frac{dl}{d\theta} = \frac{-100}{\theta} + \frac{25}{\theta - 3000} = 0
$$

$$
100\theta - 300,000 = 25\theta
$$

$$
\hat{\theta} = \boxed{4000}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1268 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.27. The shortcut for the uniform distribution says to multiply the lower bound of the interval going to $\infty$, 5, by the ratio of total number of observations, 3, over total number of observations below the lower bound, 2, leading to the answer $\hat{\theta} = \frac{3}{2}(5) = \boxed{7.5}$.

Doing it the long way:

$$
\begin{array}{l}
L(\theta) = \frac{k}{\theta} \frac{5 - k}{\theta} \frac{\theta - 5}{\theta} \\
l(\theta) = \ln(\theta - 5) - 3 \ln \theta \quad \text{(ignoring constants)} \\
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{1}{\theta - 5} - \frac{3}{\theta} = 0 \\
-2\theta + 15 = 0 \\
\hat{\theta} = \boxed{7.5} \quad \text{(B)}
\end{array}
$$

64.28. Using the shortcut for the uniform distribution, we multiply the lower bound of the interval going to $\infty$, 2, by the ratio of the total number of observations, 4, over the number of observations below the lower bound, 3. Then $\hat{\theta} = \frac{4}{3}(2) = \boxed{\frac{5}{3}}$. (A)

64.29. The distribution is uniform on $[0, \omega]$. The uniform shortcut applies, so we multiply the lower bound of the unbounded interval, 15, by the total number of lives, 20, divided by the number of observations below 15, 4, to get

$$
(15) \left(\frac{20}{4}\right) = \boxed{75} \quad \text{(E)}
$$

64.30. The distribution is uniform on $[0, \omega]$. The uniform shortcut applies. For research team Y, $\hat{\omega}$ is the maximum or 6. For research team X, $\hat{\omega}$ is the lower bound of the unbounded interval, 5, times the total number of lives, 5, divided by the number of uncensored observations, 4. Then $\left(\frac{5}{4}\right)(5) = 6.25$. Thus the difference in the estimates is $6.25 - 6 = \boxed{0.25}$. (A)

64.31. The distribution is uniform between 3 and $\omega$, so we can still use the uniform shortcut with care. If we subtract 3 from all times, we have the usual situation for the uniform shortcut, with a uniform distribution on $[0, \omega - 3]$. The MLE is then the censoring point, $r - 3$ (we've subtracted 3 from all times) times $4/3$. We then add back 3, so the MLE is $3 + \frac{4}{3}(r - 3)$. We can now back out $r$.

$$
\begin{array}{l}
3 + \left(\frac{4}{3}\right)(r - 3) = 13.67 \\
r - 3 = 8 \\
r = \boxed{11} \quad \text{(A)}
\end{array}
$$

64.32. We recognize the distribution as Pareto with $\theta = 1500$. Using the formula in Table 64.1, the maximum likelihood estimate of $\alpha$ is

$$
\begin{array}{l}
K = 5 \ln 1500 - \ln 1550 - \ln 1750 - \ln 1950 - \ln 2150 - \ln 2350 = -1.258258 \\
\hat{\alpha} = \frac{5}{1.258258} = \boxed{3.9737} \quad \text{(E)}
\end{array}
$$

64.33. Using the formula in Table 64.1, the maximum likelihood estimate of $\alpha$ is

$$
\begin{array}{l}
K = 5 \ln 1 - \ln 2.2 - \ln 2.6 - \ln 2.4 - 2 \ln 3 = 4.81666 \\
\hat{\alpha} = \frac{3}{4.81666} = \boxed{0.6228} \quad \text{(A)}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1269 -->

EXERCISE SOLUTIONS FOR LESSON 64
1247

64.34. This is a Pareto with $\theta = 1$. As indicated in Table 64.1, the maximum likelihood estimator is

$$
\hat{\alpha} = \frac{n}{\sum \ln(1 + x_i)}
$$

If the sample mean $\sum x_i / n = \bar{x}$, then at least one of the $x_i$s is greater than or equal to $\bar{x}$. The other $x_i$s are nonnegative. So $\sum_{i=1}^{n} \ln(1 + x_i) \geq \ln(1 + \bar{x})$. As $\bar{x} \to \infty$, $\ln(1 + \bar{x}) \to \infty$. Therefore $\hat{\alpha} \to 0$. (A)

64.35. This is a single parameter Pareto with $\theta = 100$. The density function is found in the Loss Models appendix, or you could differentiate $F$ with respect to $x$.

$$
f(x) = \frac{100^\alpha \alpha}{x^{\alpha + 1}}
$$

$$
L(\alpha) = \frac{100^{5\alpha} \alpha^5}{\left(\prod x_i\right)^{\alpha + 1}}
$$

$$
l(\alpha) = 5\alpha \ln 100 + 5 \ln \alpha - (\alpha + 1) \ln \prod x_i
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = 5 \ln 100 + \frac{5}{\alpha} - \ln \prod x_i
$$

$$
\ln \prod x_i = 36.1482
$$

$$
\hat{\alpha} = \frac{5}{36.1482 - 5 \ln 100} = \boxed{0.3810}
$$

64.36. The density function for a single parameter Pareto with $\theta = 50$ is

$$
f(x; \alpha) = \frac{\alpha (50^\alpha)}{x^{\alpha + 1}}
$$

and the distribution function is

$$
F(x; \alpha) = 1 - \left(\frac{50}{x}\right)^\alpha \quad x \geq 50.
$$

The likelihood of each of the 6 uncensored payments $x_i$ is

$$
\frac{f(x_i + 100)}{1 - F(100)} = \frac{\frac{\alpha 50^\alpha}{(x + 100)^{\alpha + 1}}}{\frac{50^\alpha}{100^\alpha}} = \frac{100^\alpha \alpha}{(x_i + 100)^{\alpha + 1}}
$$

The likelihood of the three censored payments of 9900 is

$$
\frac{1 - F(10,000)}{1 - F(100)} = \frac{\left(\frac{50}{10,000}\right)^\alpha}{\left(\frac{50}{100}\right)^\alpha} = \frac{1}{100^\alpha}
$$

Multiplying these 9 likelihoods together we get the likelihood function.

$$
L(\alpha) = \frac{100^{6\alpha} \alpha^6}{\prod_{i=1}^{6} (x_i + 100)^{\alpha + 1}} \left(\frac{1}{100^{3\alpha}}\right) = \frac{100^{3\alpha} \alpha^6}{\prod_{i=1}^{6} (x_i + 100)^{\alpha + 1}}
$$

$$
l(\alpha) = 3\alpha \ln 100 + 6 \ln \alpha - (\alpha + 1) \ln \prod_{i=1}^{6} (x_i - 100)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1270 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

$$
\begin{array}{l}
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = 3 \ln 100 + \frac{6}{\alpha} - \ln \prod_{i=1}^{6} (x_i + 100) = 0 \\
\frac{6}{\alpha} = 25.6747 \\
\hat{\alpha} = \boxed{0.23369}
\end{array}
$$

Alternatively, you can use the formula in Table 64.1 for a single-parameter Pareto with fixed $\theta$:

$$
K = \ln 200 + \ln 300 + \ln 600 + \ln 700 + \ln 1100 + \ln 5100 + 3 \ln 10,000 - 9 \ln 100 = 25.67466
$$

$$
\hat{\alpha} = \frac{6}{25.67466} = \boxed{0.23369}
$$

64.37. By the Pareto shortcut,

$$
\begin{array}{l}
K = \ln \frac{500^7}{\prod (400 + x_i)} = \ln 0.02267 = -3.7866 \\
\hat{\alpha} = -\frac{7}{K} = 1.8486
\end{array}
$$

The expected loss with no deductible is

$$
\frac{\theta}{\hat{\alpha} - 1} = \frac{400}{0.8486} = \boxed{471.35} \tag{A}
$$

64.38. This is a Pareto distribution. The density function is

$$
f(t; \theta) = \theta \left(1 + \frac{t}{10}\right)^{-\theta - 1} \left(\frac{1}{10}\right)
$$

The likelihood of the death is

$$
f(4; \theta) = \frac{1}{10} \frac{\theta}{1.4^{\theta + 1}} = C \frac{\theta}{1.4^{\theta}}
$$

where $C$ is a constant.

The likelihood of surviving to 5 is

$$
S(5; \theta) = 1.5^{-\theta}
$$

Multiplying these two together and ignoring the constant, we have

$$
\begin{array}{l}
L(\theta) = \frac{\theta}{(1.4^{\theta})(1.5^{\theta})} \\
l(\theta) = \ln \theta - \theta \ln 2.1 \\
\frac{dl}{d\theta} = \frac{1}{\theta} - \ln 2.1 = 0 \\
\hat{\theta} = \frac{1}{\ln 2.1} = \boxed{1.3478} \tag{D}
\end{array}
$$

64.39. The density function for the single-parameter Pareto (you can either differentiate $F(x)$ or look up the tables) is

$$
f(x) = \frac{\alpha (500^{\alpha})}{x^{\alpha + 1}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1271 -->

EXERCISE SOLUTIONS FOR LESSON 64
1249

Let the five observations be $x_i$. The likelihood is the product of the 5 densities, or

$$
L(\alpha) = \frac{\alpha^5 500^{5\alpha}}{(\prod_i x_i)^{\alpha+1}}
$$

$$
l(\alpha) = 5 \ln \alpha + \alpha \left(5 \ln 500 - \ln \prod_i x_i\right)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{5}{\alpha} + 5 \ln 500 - \ln \prod_i x_i = 0
$$

$$
\frac{5}{\alpha} = -5 \ln 500 + \ln \prod_i x_i = -5(6.2146) + 33.1111 = 2.0381
$$

$$
\hat{\alpha} = \frac{5}{2.0381} = \boxed{2.4533} \quad (\mathbf{B})
$$

64.40. Let $x_i$ be the three observations (225, 525, 950). Then

$$
L(\alpha) = \frac{\alpha^3 (150)^{3\alpha}}{\prod (150 + x_i)^{\alpha+1}}
$$

$$
l(\alpha) = 3 \ln \alpha + \alpha (3 \ln 150) - (\alpha + 1) \ln \prod (150 + x_i)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{3}{\alpha} + 3 \ln 150 - \ln \prod (150 + x_i) = 0
$$

$$
\begin{array}{l}
\frac{3}{\alpha} = -3 \ln 150 + \ln \prod (150 + x_i) \\
= -3(5.0107) + \ln(375 \cdot 675 \cdot 1100) \\
= -3(5.0107) + 19.4470 = 4.4128 \\
\end{array}
$$

$$
\hat{\alpha} = \frac{3}{4.4128} = \boxed{0.6798} \quad (\mathbf{B})
$$

64.41. The survival function is

$$
1 - F(x) = \left(\frac{1}{x}\right)^{\alpha}
$$

so the likelihood of the 3 losses and the 2 censored losses is

$$
L(\alpha) = \frac{\alpha^3}{(3 \cdot 6 \cdot 14 \cdot 25^2)^{\alpha} (3)(6)(14)}
$$

$$
l(\alpha) = 3 \ln \alpha - \alpha \ln 157,500 - \ln 252
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{3}{\alpha} - \ln 157,500 = 0
$$

$$
\hat{\alpha} = \frac{3}{\ln 157,500} = \boxed{0.2507} \quad (\mathbf{A})
$$

64.42. Based on subsection 64.4.2, we must calculate $K$. We are given that $\theta = 10,000$.

$$
\begin{array}{l}
K = \ln \frac{(\theta + 200)^3 \theta^{13} (\theta + 300)^4}{(\theta + 750)^3 (\theta + 200)^3 (\theta + 300)^4 (\theta + 10,000)^6 (\theta + 400)^4} \\
= \ln \frac{10,000^{13}}{(10,750^3)(20,000^6)(10,400^4)} \\
= -4.532728 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1272 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

There are $n = 14$ uncensored observations, so

$$
\hat{\alpha} = \frac{14}{4.532728} = \boxed{3.08865} \quad \text{(C)}
$$

64.43. Let $\alpha_{2}$ be $\alpha$ for Region 2. The expected value of a single-parameter Pareto with $\theta = 1$ is $\frac{\alpha}{\alpha - 1}$, so

$$
\frac{\alpha_{2}}{\alpha_{2} - 1} = \frac{1.5\alpha}{\alpha - 1}
$$

$$
\alpha_{2}(\alpha - 1) = 1.5\alpha(\alpha_{2} - 1)
$$

$$
\alpha\alpha_{2} - \alpha_{2} = 1.5\alpha\alpha_{2} - 1.5\alpha
$$

$$
\alpha_{2}(1 + 0.5\alpha) = 1.5\alpha
$$

$$
\alpha_{2} = \frac{3\alpha}{2 + \alpha}
$$

The likelihood equation is

$$
L(\alpha) = \left(\frac{\alpha^{n}}{(\prod x_{i})^{\alpha}}\right) \left(\frac{(3\alpha/(2 + \alpha))^{m}}{\prod y_{i}^{3\alpha/(2 + \alpha)}}\right)
$$

$$
l(\alpha) = n \ln \alpha - \alpha \sum \ln x_{i} + m \ln 3\alpha - m \ln(2 + \alpha) - \frac{3\alpha}{2 + \alpha} \sum \ln y_{i}
$$

The derivative of $f(\alpha) = \frac{3\alpha}{2 + \alpha}$ is

$$
f'(\alpha) = \frac{(2 + \alpha)(3) - (3\alpha)}{(2 + \alpha)^{2}} = \frac{6}{(2 + \alpha)^{2}}
$$

so the derivative of the loglikelihood function is

$$
\frac{\mathrm{d}l}{\mathrm{d}\alpha} = \frac{n}{\alpha} - \sum \ln x_{i} + \frac{m}{\alpha} - \frac{m}{2 + \alpha} - \frac{6 \sum \ln y_{i}}{(\alpha + 2)^{2}}
$$

which reduces to (D).

64.44. The losses are truncated at 1, but this plays no role, since we are shifting the distribution and only fitting the amount of time for which payments are made. After shifting the 10 observations for (1,2) become 10 observations for (0,1), and the 30 observations for $[2,\infty)$ become 30 observations for $[1,\infty)$, and there is no truncation.

This is a perfect question for the Bernoulli technique. $F(1) = \frac{10}{10 + 30} = 0.25$, so

$$
F(1) = 1 - \frac{\theta}{\theta + 1} = 0.25
$$

$$
\frac{\theta}{\theta + 1} = 0.75
$$

$$
\hat{\theta} = \boxed{3} \quad \text{(E)}
$$

The following is if you wanted to do it the long way.

The distribution function for a Pareto with $\alpha = 1$ is

$$
F(x) = 1 - \frac{\theta}{\theta + x}.
$$

The likelihood of each of the 10 losses in $(0,1)$ is

$$
F(1) - F(0) = F(1) = 1 - \frac{\theta}{\theta + 1},
$$

while the likelihood of the each of the 30 losses in $[1,\infty)$ is

$$
1 - F(1) = \frac{\theta}{\theta + 1}.
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1273 -->

EXERCISE SOLUTIONS FOR LESSON 64
1251

We are ready to calculate the likelihood function.

$$
L(\theta) = \left(1 - \frac{\theta}{\theta + 1}\right)^{10} \left(\frac{\theta}{\theta + 1}\right)^{30} = \left(\frac{1}{\theta + 1}\right)^{10} \left(\frac{\theta}{\theta + 1}\right)^{30}
$$

$$
l(\theta) = 30 \ln \theta - 40 \ln (\theta + 1)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{30}{\theta} - \frac{40}{\theta + 1} = 0
$$

$$
30 (\theta + 1) = 40 \theta
$$

$$
10 \theta = 30
$$

$$
\hat{\theta} = \boxed{3} \quad \text{(E)}
$$

64.45. This can be done using the shortcut for the lognormal distribution mentioned in the Transformation subsection of the lesson. We have

$$
\hat{\mu} = \frac{\sum \ln x_i}{5} = \frac{\ln(100 \cdot 500 \cdot 1000 \cdot 5000 \cdot 10,000)}{5} = 7.091013
$$

$$
\sum_{i=1}^{5} \ln^2 x_i = 21.2076 + 38.6214 + 47.7171 + 72.5426 + 84.8304 = 264.9190
$$

$$
\hat{\sigma}^2 = \frac{264.9190}{5} - 7.091013^2 = 2.7013
$$

$$
\hat{\sigma} = \sqrt{2.7013} = \boxed{1.6436}
$$

64.46. Since there are three ranges and two parameters to fit, we use the Bernoulli technique. Thus for claim size $X$, $\operatorname{Pr}(X < 2500) = 250 / 500 = 0.5$ and $\operatorname{Pr}(X < 5000) = (250 + 150) / 500 = 0.8$. The question is reduced to percentile matching at the $50^{\text{th}}$ and $80^{\text{th}}$ percentiles. For the standard normal distribution, the $50^{\text{th}}$ percentile is 0 and the $80^{\text{th}}$ percentile is 0.842.

$$
\hat{\mu} = \ln 2500 = 7.824
$$

$$
\mu + 0.842 \sigma = \ln 5000
$$

$$
\hat{\sigma} = \frac{\ln 5000 - \ln 2500}{0.842} = 0.823
$$

The third quartile, or $75^{\text{th}}$ percentile, of a standard normal distribution is 0.67. Therefore the third quartile of the fitted lognormal distribution is $e^{7.824 + 0.67(0.823)} = \boxed{4339}$.

64.47. We know (A) is the correct answer because that's what shortcut 3 said. But if you want to prove this (don't forget that $\mu = 0$):

$$
L(\sigma) = \frac{1}{\sigma^n} e^{-0.5 \sum x_i^2 / \sigma^2} \quad \text{omitting the constant}
$$

$$
l(\sigma) = -n \ln \sigma - \frac{\sum x_i^2}{2 \sigma^2}
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\sigma} = \frac{-n}{\sigma} + \frac{\sum x_i^2}{\sigma^3} = 0
$$

$$
\hat{\sigma}^2 = \frac{\sum x_i^2}{n}
$$

$$
\hat{\sigma} = \sqrt{\frac{\sum x_i^2}{n}} \tag{A}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1274 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.48. This is a gamma distribution with $\alpha = 2$. We could use the shortcut mentioned in the lesson, that the MLE of $\theta$ is $\tilde{x} / \alpha$, so that $2\theta = \tilde{x} = 1100$, and $\tilde{\theta} = 550$.

If we want to calculate $\tilde{\theta}$ without using the shortcut, we have:

$$
L(\theta) = \frac{1}{\theta^{12}} e^{-\sum x_i / \theta} \quad \text{Ignore} \prod x_i, \text{a constant}
$$

$$
l(\theta) = -12 \ln \theta - \frac{1}{\theta} \sum x_i
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}\theta} = \frac{-12}{\theta} + \frac{1}{\theta^2} \sum x_i = 0
$$

$$
\tilde{\theta} = 550
$$

Now we calculate the estimated probability of $X > 500$.

$$
\begin{aligned}
\widehat{\operatorname{Pr}}(X > 500) &amp;= \int_{500}^{\infty} \frac{x}{550^2} e^{-x / 550} \, \mathrm{d}x \\
&amp;= \frac{1}{550^2} \left( -550x e^{-x / 550} \Big|_{500}^{\infty} + 550 \int_{500}^{\infty} e^{-x / 550} \, \mathrm{d}x \right) \\
&amp;= \frac{1}{550^2} \left( 550(500) e^{-10 / 11} + (550)^2 e^{-10 / 11} \right) \\
&amp;= \frac{21}{11} e^{-10 / 11} = \boxed{0.7692}
\end{aligned}
$$

64.49. This is a gamma distribution with $\alpha = 2$, $\theta = c$, so by the shortcut the MLE of $\theta$ is $\tilde{x} / 2$. Average death time of 2.5 equals $2c$ (the mean of the gamma distribution); $\hat{c} = \boxed{1.25}$ (C)

64.50. The policy limit plays no role, since in any case we only know which losses are above or below 50,000, but have no more detail.

Let $X$ be loss size. Using the Bernoulli technique, $\widehat{\operatorname{Pr}}(X \leq 50,000) = \frac{125}{125 + 75} = 0.625$. For an inverse exponential, $F(x) = e^{-\theta / x}$. Therefore

$$
e^{-\tilde{\theta} / 50,000} = 0.625
$$

We need $\widehat{\operatorname{Pr}}(X > 100,000)$, and

$$
\widehat{\operatorname{Pr}}(X > 100,000) = 1 - e^{-\tilde{\theta} / 100,000} = 1 - \left( e^{-\tilde{\theta} / 50,000} \right)^{0.5} = 1 - 0.625^{0.5} = \boxed{0.2094}
$$

64.51. This is grouped data with two intervals (below 2, above 2) and one parameter, so the Bernoulli technique applies. Maximum likelihood will set $\operatorname{Pr}(X < 2) = 0.25$, since $1/4$ of the observations are below 2. Therefore

$$
\begin{aligned}
\operatorname{Pr}(X < 2) &amp;= \int_{0}^{2} 2\lambda x e^{-\lambda x^2} \, \mathrm{d}x = 0.25 \\
\int_{0}^{2} 2\lambda x e^{-\lambda x^2} \, \mathrm{d}x &amp;= -e^{-\lambda x^2} \Big|_{0}^{2} = 1 - e^{-4\lambda} \\
e^{-4\lambda} &amp;= 0.75 \\
\hat{\lambda} &amp;= -\frac{\ln 0.75}{4} = \boxed{0.07192} \quad \text{(D)}
\end{aligned}
$$

64.52. The conditional probability of a payment greater than 1000, given that the loss is above 1000, is

$$
\operatorname{Pr}(X > 2000 \mid X > 1000) = \frac{1 - F(2000)}{1 - F(1000)} = \frac{1 - e^{-\theta / 2000}}{1 - e^{-\theta / 1000}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1275 -->

EXERCISE SOLUTIONS FOR LESSON 64
1253

Let $x = e^{-\theta / 2000}$. Then we can express this probability as

$$
\Pr(X > 2000 \mid X > 1000) = \frac{1 - x}{1 - x^2} = \frac{1}{1 + x}
$$

By the Bernoulli technique, this probability is the proportion of payments in the range, or $\frac{80}{80 + 20} = 0.8$. Then

$$
\begin{array}{l}
\frac{1}{1 + x} = 0.8 \\
x = 0.25 \\
e^{-\theta / 2000} = 0.25 \\
\end{array}
$$

The first quartile of (ground up) losses, or the $25^{\text{th}}$ percentile, is $\pi$ such that $F(\pi) = 0.25$, or

$$
e^{-\theta / \pi} = 0.25
$$

But we have already shown that $e^{-\theta / 2000} = 0.25$, so $\hat{\pi} = \boxed{2000}$.

64.53. By the Bernoulli technique, $\hat{p}_0 = 80 / (80 + 105) = 0.43243$, so

$$
\begin{array}{l}
e^{-\lambda} = 0.43243 \\
\lambda = -\ln 0.43243 = 0.83833 \\
\end{array}
$$

The probability of 0 or 1 is $0.43243(1 + 0.83833) = \boxed{0.79495}$. (A)

64.54. We can use the Bernoulli technique. The fitted probability of 1 or 2, $\operatorname{Pr}(N = 1 \text{ or } 2 \mid N \leq 2)$ must equal $15/85$ of the fitted probability of 0, $\operatorname{Pr}(N = 0 \mid N \leq 2)$. $\operatorname{Pr}(N = 0 \mid N \leq 2) = p_0 / (p_0 + p_1 + p_2)$ where $p_k$ are the probabilities for an untruncated Poisson distribution, and $\operatorname{Pr}(N = 1 \text{ or } 2 \mid N \leq 2) = (p_1 + p_2) / (p_0 + p_1 + p_2)$. Since we are equating these two probabilities, we can ignore the denominator $p_0 + p_1 + p_2$.

$$
\begin{array}{l}
\frac{15}{85} e^{-\lambda} = e^{-\lambda} \left(\lambda + \frac{\lambda^2}{2}\right) \\
0.5\lambda^2 + \lambda - \frac{15}{85} = 0 \\
\hat{\lambda} = -1 + \sqrt{1 + 30/85} = 0.163160 \\
\end{array}
$$

The probability of exactly 1 claim is $0.163160 e^{-0.163160} = \boxed{0.1386}$. (E)

64.55. You can use the exponential shortcut; exposure is $45 + 12(5) = 105$, and there are 30 untruncated claims, so $\frac{105}{30} = 3.5$. However, we want an integer $\theta$, so we must actually write down the likelihood function or its logarithm and see which integer maximizes it. The likelihood function is $\left(\frac{1}{\theta}\right) e^{-x_i / \theta}$ for each of the claims below 5 and $e^{-5 / \theta}$ for the claims of 5, and the product of these terms is

$$
\begin{array}{l}
L(\theta) = \frac{1}{\theta^{30}} e^{[-45 - 12(5)] / \theta} = \frac{e^{-105 / \theta}}{\theta^{30}} \\
l(\theta) = -30 \ln \theta - \frac{105}{\theta} \\
\end{array}
$$

Plugging in values around 3.5, we get:

|  θ | l(θ)  |
| --- | --- |
|  2 | -73.294  |
|  3 | -67.958  |
|  4 | -67.839  |
|  5 | -69.283  |

The answer is therefore 4. (D)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1276 -->

64. MAXIMUM LIKELIHOOD ESTIMATORS—SPECIAL TECHNIQUES

64.56. Exposure is

$$
3(750 - 200) + 3(200) + 4(300) + 6(10,000) + 4(400 - 300) = 63,850
$$

There are 14 uncensored claims. Therefore, $\theta = 63,850 / 14 = \boxed{4560.7}$. (D)

64.57. Since there are only three intervals, or two probabilities, to fit, and two parameters, the maximum likelihood estimate matches the fitted and actual probabilities. To set up two equations in two unknowns, it is convenient to use $\operatorname{Pr}(X > 1000) = 0.5$ and $\operatorname{Pr}(X > 2000) = 0.2$. Then

$$
\begin{array}{l}
e^{-(1000 / \theta)^\mathrm{T}} = 0.5 \quad e^{-(2000 / \theta)^\mathrm{T}} = 0.2 \\
\left(\frac{1000}{\theta}\right)^{\mathrm{T}} = -\ln 0.5 \quad \left(\frac{2000}{\theta}\right)^{\mathrm{T}} = -\ln 0.2 \\
\left(\frac{1}{2}\right)^{\mathrm{T}} = \frac{\ln 0.5}{\ln 0.2} = 0.430677 \\
\hat{\tau} = \frac{\ln 0.430677}{\ln 0.5} = \boxed{1.21532} \quad (\mathbf{C})
\end{array}
$$

## Quiz Solutions

64-1. There are two uncensored observations, #2 and #5.

$$
\hat{\theta} = \sqrt[3]{\frac{35^3 + 40^3 + 30^3 + 40^3 + 50^3 - 6^3 - 10^3 - 40^3}{2}} = 50.5055
$$

Mean survival time is $\Gamma(4/3)(50.5055) = (0.89298)(50.5055) = \boxed{45.10}$.

64-2. The total number of observations is 80, and the number of observations below 5000 is 50. The upper bound of the highest interval is 10,000, and is compared to $\frac{80}{50}(5000) = 8000$, which is less than 10,000, so $\theta = \boxed{8000}$.

64-3. Maximum covered claim is 10,500.

$$
\begin{array}{l}
K = \ln \frac{6500^5}{7000 \cdot 9000 \cdot 14,000 \cdot 16,500^2} = -3.02990 \\
\hat{\alpha} = -\frac{3}{-3.02990} = \boxed{0.9901}
\end{array}
$$

64-4. Fitted probabilities match the sample, so $\widehat{\operatorname{Pr}}(X > 1000) = e^{-1000 / \theta} = 0.465$, and

$$
\hat{\theta} = -1000 / \ln 0.465 = \boxed{1305.96}
$$

![img-3.jpeg](_assets/Lesson 64 - Maximum Likelihood Estimators—Special Techniques/p1276-i0-img-3.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
