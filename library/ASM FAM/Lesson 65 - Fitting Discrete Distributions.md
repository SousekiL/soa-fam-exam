<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 65 Fitting Discrete Distributions -->



<!-- page 1277 -->

# Lesson 65

# Fitting Discrete Distributions

Reading: Loss Models Fifth Edition 6.5, 12.1-12.3

## 65.1 Poisson distribution

The Poisson distribution has one parameter, $\lambda$, and has probability function

$$
p_k = e^{-\lambda} \frac{\lambda^k}{k!}.
$$

with mean and variance $\lambda$. If the exact claim frequency is known for each insured, maximum likelihood sets $\hat{\lambda} = \tilde{x}$. (This fact was mentioned as shortcut 4 on page 1213). Sometimes claim frequency is grouped. The way this usually happens is that all insureds with more than a certain high number of claims are grouped together. In that case, the maximum likelihood equation usually requires a numeric technique to solve.

The variance of the sample mean is the variance of the distribution, $\lambda$, divided by $n$, the number in the sample; in other words, $\lambda / n$. This is therefore the variance of the maximum likelihood estimator when there is complete individual data.

**EXAMPLE 65A** You are given the following information for frequency of claims in one year:

|  Number of claims | Number of policies  |
| --- | --- |
|  0 | 131  |
|  1 | 125  |
|  2 | 64  |
|  3 | 23  |
|  4 | 7  |
|  5+ | 0  |

Estimate the mean number of claims using maximum likelihood.

**SOLUTION**: The maximum likelihood estimator of the mean is the sample mean, or

$$
\tilde{x} = \frac{125 + 64(2) + 23(3) + 7(4)}{131 + 125 + 64 + 23 + 7} = \frac{350}{350} = 1
$$

![img-0.jpeg](_assets/Lesson 65 - Fitting Discrete Distributions/p1277-i0-img-0.jpeg)

## 65.2 Negative binomial

The negative binomial distribution is a two-parameter distribution. If $r$ and $\beta$ are the parameters, the probability function is:

$$
p_k = \binom{r + k - 1}{k} \left( \frac{1}{1 + \beta} \right)^r \left( \frac{\beta}{1 + \beta} \right)^k
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1278 -->

65. FITTING DISCRETE DISTRIBUTIONS

with mean $r\beta$ and variance $r\beta(1 + \beta)$.

When estimating the parameters with maximum likelihood, the product of the estimators of $r$ and $\beta$ equals the sample mean, or $r\beta = \bar{x}$, but estimating the two parameters separately requires a numeric procedure. There will be a solution only if the biased sample variance (with division by $n$) is greater than the sample mean; otherwise, the likelihood will increase as $r \to \infty$ and $\beta \to 0$. If $r$ is known, maximum likelihood selects $\beta$ so that the product $r\beta$ is the sample mean, even if the sample variance is less than or equal to the sample mean.

EXAMPLE 65B For the data in Example 65A, you wish to fit a negative binomial distribution with $r = 10$, using maximum likelihood.

Determine $\beta$.

SOLUTION: The maximum likelihood estimator is the mean, so $10\beta = 1$, and $\beta = \boxed{\frac{1}{10}}$

# 65.3 Binomial

The binomial distribution is a two-parameter distribution. If $m$ and $q$ are the parameters, the probability function is:

$$
p_k = \begin{cases} \binom{m}{k} q^k (1 - q)^{m - k} &amp; k \leq m \\ 0 &amp; k > m \end{cases}
$$

$\mu = mq$ and $\sigma^2 = mq(1 - q)$.

Given $m$, maximum likelihood selects $q$ so that $mq = \bar{x}$. To maximize likelihood when both parameters are unknown, the loglikelihood is calculated for each $m$ greater than or equal to the highest number of claims for any insured. This is done for each $m$ until the loglikelihood reaches its maximum and starts declining. If the sample variance is not less than the sample mean, there will not be a maximum.

On the Fall 2006 exam, they asked to calculate the loglikelihood for a particular value of $m$.

# 65.4 Choosing between distributions in the $(a,b,0)$ class

Given a set of data which is to be fitted to a member of the $(a,b,0)$ class, one way to choose the distribution to fit is by comparing the mean to the sample variance. If the variance is greater than the mean, then use a negative binomial; if equal, use a Poisson; if less, use a binomial. Another method multiplies the $(a,b,0)$ class relationship by $k$:

$$
\frac{k p_k}{p_{k-1}} = a k + b
$$

If a sample has $n_k$ observations of $k$, and $\sum_{k=0}^{\infty} n_k = n$, then multiplying through by $n$, we have

$$
\frac{k n_k}{n_{k-1}} = a k + b \tag{65.1}
$$

so these fractions should be a line with slope $a$. If $a$ is positive, a negative binomial is indicated; if zero, a Poisson is indicated; if negative, a binomial is indicated. This method cannot be used when $n_k = 0$, and is less reliable if there is a small amount of data; in particular, one wouldn't expect a line for larger values of $k$. Of course, if the graph doesn't look like a line, then using a member of the $(a,b,0)$ class may be inappropriate.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1279 -->

65.4. CHOOSING BETWEEN DISTRIBUTIONS IN THE
(a,b,0)
CLASS

![img-1.jpeg](_assets/Lesson 65 - Fitting Discrete Distributions/p1279-i0-img-1.jpeg)
Figure 65.1: Graph of  $(a,b,0)$  ratios for observed data

EXAMPLE 65C You are given the following information for frequency of claims in one year:

|  Number of claims | Number of policies  |
| --- | --- |
|  0 | 672  |
|  1 | 660  |
|  2 | 260  |
|  3 | 55  |
|  4 | 7  |
|  5 | 1  |
|  6+ | 0  |
|  Total | 1655  |

Which distribution from the  $(a,b,0)$  class would best fit this data?

SOLUTION: The ratios are:

$$
\begin{array}{l} \frac {n _ {1}}{n _ {0}} = \frac {6 6 0}{6 7 2} = 0. 9 8 2 1 4 3 \\ \frac {2 n _ {2}}{n _ {1}} = \frac {2 (2 6 0)}{6 6 0} = 0. 7 8 7 8 7 9 \\ \frac {3 n _ {3}}{n _ {2}} = \frac {3 (5 5)}{2 6 0} = 0. 6 3 4 6 1 5 \\ \frac {4 n _ {4}}{n _ {3}} = \frac {4 (7)}{5 5} = 0. 5 0 9 0 9 1 \\ \frac {5 n _ {5}}{n _ {4}} = \frac {5 (1)}{7} = 0. 7 1 4 2 8 6 \\ \end{array}
$$

These are graphed in Figure 65.1. The decreasing slope indicates a binomial fit. There is a sudden increase at 5, but this is due to the small amount of data.

The sample mean is  $\left(660(1) + 260(2) + 55(3) + 7(4) + 1(5)\right) / 1655 = 0.8326$ , and the second moment is  $\left(660(1^{2}) + 260(2^{2}) + 55(3^{2}) + 7(4^{2}) + 1(5^{2})\right) / 1655 = 1.4091$ , so the sample variance is  $\frac{1.655}{1.654} (1.4091 - 0.8326^{2}) = 0.7163$  which is less than the sample mean, also indicating a binomial fit.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1280 -->

65. FITTING DISCRETE DISTRIBUTIONS

Table 65.1: Summary of Fitting Discrete Distributions

- For a Poisson with complete data, the maximum likelihood estimator of  $\lambda$  is  $\tilde{x}$ .
- For a negative binomial with complete data, maximum likelihood sets  $\hat{r}\hat{\beta} = \tilde{x}$ . If one of them is known, the other one is set equal to  $\tilde{x}$  divided by the known one.
- For a binomial with complete data, maximum likelihood proceeds by calculating a likelihood profile for each  $m \geq \max x_i$ . The maximum likelihood estimate of  $q$  given  $m$  is  $\tilde{x} / m$ . When the maximum likelihood for  $m + 1$  is less than the one for  $m$ , the maximum overall is attained at  $m$ .
- To choose between  $(a, b, 0)$  distributions to fit to data, two methods are available:

1. Compare the sample variance  $\delta^2$  to the sample mean  $\tilde{x}$ . Choose binomial if it is less, Poisson if equal, and negative binomial if greater.
2. Calculate  $kn_{k} / n_{k - 1}$ , and observe the slope as a function of  $k$ . Choose binomial if negative, Poisson if zero, and negative binomial if positive.

# Exercises

65.1. You are given the following claim frequency data:

|  Frequency | Number of Insureds  |
| --- | --- |
|  0 | 520  |
|  1 | 195  |
|  2 | 57  |
|  3 | 22  |
|  4 | 5  |
|  5 | 1  |
|  6+ | 0  |

A Poisson distribution is fitted to the data using maximum likelihood.

Determine the estimated probability of no claims.

65.2. You are given the following claims frequency data:

Frequency 0-1 2 3 4 5+

Number of insureds 35 10 4 1 0

Data for 0 and 1 claims has been combined.

A Poisson distribution is fitted to the data, using maximum likelihood.

Determine the resulting estimate of the mean.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1281 -->

EXERCISES FOR LESSON 65
1259

65.3. [4B-F98:17] (2 points) You are given the following:

- The number of claims per year for a given risk follows a distribution with probability function

$$
p(n) = \frac{\lambda^n e^{-\lambda}}{n!}, n = 0, 1, \dots, \lambda > 0.
$$

- Two claims were observed for this risk during Year 1, and one claim was observed for this risk during Year 2.

If $\lambda$ is known to be an integer, determine the maximum likelihood estimate of $\lambda$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

65.4. [C-F06:15] You are given:

i) A hospital liability policy has experienced the following numbers of claims over a 10-year period:

10 2 4 0 6 2 4 5 4 2

ii) Numbers of claims are independent from year to year.
iii) You use the method of maximum likelihood to fit a Poisson model.

Determine the estimated coefficient of variation of the estimator of the Poisson parameter.

(A) 0.10
(B) 0.16
(C) 0.22
(D) 0.26
(E) 1.00

65.5. You are given the following data for claim frequency:

|  Number of Claims | Number of Policies  |
| --- | --- |
|  0 | 134  |
|  1 | 45  |
|  2 | 15  |
|  3 | 5  |
|  4 | 1  |
|  5+ | 0  |

The data are fitted to a geometric distribution.

Determine the maximum likelihood estimate of $p_0$, the probability of 0 claims.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1282 -->

65. FITTING DISCRETE DISTRIBUTIONS

65.6. [CAS3-S06:2] Annual claim counts follow a negative binomial distribution. The following claim count observations are available:

|  Year | Claim Counts  |
| --- | --- |
|  2005 | 0  |
|  2004 | 3  |
|  2003 | 5  |

Assuming each year is independent, calculate the likelihood function of the sample.

(A)  $\left(\frac{1}{\beta + 1}\right)^{3r}\left(\frac{\beta}{\beta + 1}\right)^{8}\frac{r^2(r + 2)^2(r + 4)}{3!5!}$
(B)  $\left(\frac{1}{\beta + 1}\right)^{3r}\left(\frac{\beta}{\beta + 1}\right)^{8}\frac{r^2(r + 2)^2(r + 4)}{2!4!}$
(C)  $\left(\frac{1}{\beta + 1}\right)^{3r}\left(\frac{\beta}{\beta + 1}\right)^{8}\frac{r^2(r + 1)^2(r + 2)^2(r + 3)}{2!4!}$
(D)  $\left(\frac{1}{\beta + 1}\right)^{3r}\left(\frac{\beta}{\beta + 1}\right)^{8}\frac{r^2(r + 1)^2(r + 2)^2(r + 3)(r + 4)}{2!4!}$
(E)  $\left(\frac{1}{\beta + 1}\right)^{3r}\left(\frac{\beta}{\beta + 1}\right)^{8}\frac{r^2(r + 1)^2(r + 2)^2(r + 3)(r + 4)}{3!5!}$

65.7. [4-F02:6, FAM-S Sample Question #7] The number of claims follows a negative binomial distribution with parameters  $\beta$  and  $r$ , where  $\beta$  is unknown and  $r$  is known. You wish to estimate  $\beta$  based on  $n$  observations, where  $\bar{x}$  is the mean of those observations.

Determine the maximum likelihood estimate of  $\beta$ .

(A)  $\bar{x} /r^2$

(B)  $\bar{x} /r$

(C)  $\bar{x}$

(D)  $r\bar{x}$

(E)  $r^2\bar{x}$

65.8. You are given the following claim frequency data:

|  Number of Claims | 0 | 1 | 2 | 3+  |
| --- | --- | --- | --- | --- |
|  Number of Policies | 34 | 50 | 16 | 0  |

Calculate the maximum value of the loglikelihood function of the binomial distribution at  $m = 4$ .

65.9. [CAS3-F05:4] When Mr. Jones visits his local race track, he places three independent bets. In his last 20 visits, he lost all of his bets 10 times, won one bet 7 times, and won two bets 3 times. He has never won all three of his bets.

Calculate the maximum likelihood estimate of the probability that Mr. Jones wins an individual bet.

(A) 13/60

(B) 4/15

(C) 19/60

(D) 11/30

(E) 5/12

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1283 -->

EXERCISES FOR LESSON 65
1261

65.10. [C-F06:12, FAM-S Sample Question #53] You are given:

i) The distribution of the number of claims per policy during a one-year period for 10,000 insurance policies is:

|  Number of Claims per Policy | Number of Policies  |
| --- | --- |
|  0 | 5000  |
|  1 | 5000  |
|  2 or more | 0  |

ii) You fit a binomial model with parameters m and q using the method of maximum likelihood.

Determine the maximum value of the loglikelihood function when $m = 2$.

(A) -10,397
(B) -7,781
(C) -7,750
(D) -6,931
(E) -6,730

65.11. [4-F04:32, FAM-S Sample Question #40] You are given:

i) The number of claims follows a Poisson distribution with mean $\lambda$.
ii) Observations other than 0 and 1 have been deleted from the data.
iii) The data contain an equal number of observations of 0 and 1.

Determine the maximum likelihood estimate of $\lambda$.

(A) 0.50
(B) 0.75
(C) 1.00
(D) 1.25
(E) 1.50

65.12. You are given:

i) The number of claims follows a Poisson distribution with mean $\lambda$.
ii) Half of the observations in the data are 0.

Determine the maximum likelihood estimate of $\lambda$.

65.13. You are given:

i) The number of claims follows a geometric distribution with mean $\beta$.
ii) Half of the observations of number of claims are 0.

Determine the maximum likelihood estimate of $\beta$.

65.14. You are given the following claims settlement activity for a book of automobile claims as of the end of 2023:

|  Year Reported | Number of Claims Reported | Number of Claims Settled  |   |   |
| --- | --- | --- | --- | --- |
|   |   |  Year Settled  |   |   |
|   |   |  2021 | 20227 | 2023  |
|  2021 | 6 | 4 | 2 | 0  |
|  2022 | 8 |  | 5 | 3  |
|  2023 | 6 |  |  | 6  |

$L =$ Year Settled – Year Reported is a random variable describing the time lag in settling a claim. $L$ follows a Poisson distribution.

Determine the maximum likelihood estimate of mean lag in settling a claim, $\mathbf{E}[L]$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1284 -->

65. FITTING DISCRETE DISTRIBUTIONS

65.15. You are given the following claims settlement activity for a book of automobile claims as of the end of 2023:

|  Number of Claims Settled  |   |   |   |
| --- | --- | --- | --- |
|  Year Reported | Year Settled  |   |   |
|   |  2021 | 2022 | 2023  |
|  2021 | 4 | 2 | Unknown  |
|  2022 |  | 5 | 3  |
|  2023 |  |  | 6  |

$L =$  Year Settled - Year Reported is a random variable describing the time lag in settling a claim.  $L$  follows a Poisson distribution.

Determine the maximum likelihood estimate of mean lag in settling a claim,  $\mathbf{E}[L]$ .

65.16. [4-S01:34] You are given the following claims settlement activity for a book of automobile claims as of the end of 1999:

|  Number of Claims Settled  |   |   |   |
| --- | --- | --- | --- |
|  Year Reported | Year Settled  |   |   |
|   |  1997 | 1998 | 1999  |
|  1997 | Unknown | 3 | 1  |
|  1998 |  | 5 | 2  |
|  1999 |  |  | 4  |

$L =$  Year Settled - Year Reported is a random variable describing the time lag in settling a claim. The probability function of  $L$  is  $f_{L}(l) = (1 - p)p^{l}$ , for  $l = 0,1,2,\ldots$ .

Determine the maximum likelihood estimate of the parameter  $p$ .

(A) 3/11

(B) 7/22

(C) 1/3

(D) 3/8

(E) 7/15

65.17. You are given the following claims settlement activity for a book of automobile claims as of the end of 2023:

|  Year Reported | Number of Claims Reported | Number of Claims Settled |   |   | Number of Claims Not Settled  |
| --- | --- | --- | --- | --- | --- |
|   |   |  Year Settled  |   |   |   |
|   |   |  2021 | 2022 | 2023  |   |
|  2021 | 7 | 4 | 2 | 0 | 1  |
|  2022 | 10 |  | 5 | 3 | 2  |
|  2023 | 12 |  |  | 6 | 6  |

$L =$  Year Settled - Year Reported is a random variable describing the time lag in settling a claim.  $L$  follows a geometric distribution.

Determine the maximum likelihood estimate of mean lag in settling a claim,  $\mathbf{E}[L]$ .

65.18. The variable  $X$  follows a Poisson distribution with mean  $\lambda$ .

Determine the information matrix for 50 observations of  $X$  if  $\lambda = 20$ .

65.19. A sample of 50 is drawn from a Poisson distribution with mean  $\lambda = 2$

Calculate the information matrix for  $\lambda$

65.20. A sample of 60 is drawn from a geometric distribution with mean  $\beta = 5$ .

Calculate the information matrix for  $\beta$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1285 -->

EXERCISES FOR LESSON 65
1263

65.21. [C-S07:18] You are given:

i) The distribution of the number of claims per policy during a one-year period for a block of 3000 insurance policies is:

|  Number of Claims per Policy | Number of Policies  |
| --- | --- |
|  0 | 1000  |
|  1 | 1200  |
|  2 | 600  |
|  3 | 200  |
|  4+ | 0  |

ii) You fit a Poisson model to the number of claims per policy using the method of maximum likelihood.
iii) You construct the large-sample 90% confidence interval for the mean of the underlying Poisson model that is symmetric around the mean.

Determine the lower end-point of the confidence interval.

(A) 0.95
(B) 0.96
(C) 0.97
(D) 0.98
(E) 0.99

65.22. [4B-F92:21] (1 point) A portfolio of 10,000 risks yields the following:

|  Number of Claims | Number of Insureds  |
| --- | --- |
|  0 | 6,070  |
|  1 | 3,022  |
|  2 | 764  |
|  3 | 126  |
|  4 | 18  |

Based on the portfolio's sample moments, which of the following distributions provides the best fit to the portfolio's number of claims?

(A) Binomial
(B) Poisson
(C) Negative binomial
(D) Lognormal
(E) Pareto

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1286 -->

65. FITTING DISCRETE DISTRIBUTIONS

65.23. [4-S00:40] You are given the following accident data from 1000 insurance policies:

|  Number of accidents | Number of policies  |
| --- | --- |
|  0 | 100  |
|  1 | 267  |
|  2 | 311  |
|  3 | 208  |
|  4 | 87  |
|  5 | 23  |
|  6 | 4  |
|  7+ | 0  |
|  Total | 1000  |

Which of the following distributions would be the most appropriate model for this data?

(A) Binomial
(B) Poisson
(C) Negative Binomial
(D) Normal
(E) Gamma

65.24. You are given the following claim frequency data:

|  Number of Claims | 0 | 1 | 2 | 3 | 4  |
| --- | --- | --- | --- | --- | --- |
|  Number of Insureds | 20 | 14 | 10 | 6 | 3  |

Which probability distribution is suggested by this data based on (i) successive ratios of probabilities, and (ii) moments?

(A) (i) Binomial, (ii) Binomial
(B) (i) Poisson, (ii) Binomial
(C) (i) Negative binomial, (ii) Poisson
(D) (i) Negative binomial, (ii) Negative binomial
(E) The correct answer is not given by (A), (B), (C), or (D).

65.25. You are given the following claim frequency data:

|  Number of Claims | 0 | 1 | 2 | 3 | 4  |
| --- | --- | --- | --- | --- | --- |
|  Number of Insureds | 536 | 400 | 150 | 37 | 7  |

Which probability distribution is suggested by this data based on (i) successive ratios of probabilities, and (ii) moments?

(A) (i) Binomial, (ii) Binomial
(B) (i) Poisson, (ii) Binomial
(C) (i) Negative binomial, (ii) Poisson
(D) (i) Negative binomial, (ii) Negative binomial
(E) The correct answer is not given by (A), (B), (C), or (D).

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1287 -->

EXERCISES FOR LESSON 65
1265

65.26. [4-F03:32, FAM-S Sample Question #3] The distribution of accidents for 84 randomly selected policies is as follows:

|  Number of Accidents | Number of Policies  |
| --- | --- |
|  0 | 32  |
|  1 | 26  |
|  2 | 12  |
|  3 | 7  |
|  4 | 4  |
|  5 | 2  |
|  6 | 1  |
|  Total | 84  |

Which of the following models best represents these data?

(A) Negative binomial
(B) Discrete uniform
(C) Poisson
(D) Binomial
(E) Either Poisson or Binomial

65.27. [Sample C4:3] A fleet of cars has had the following experience for the last three years:

|  Earned Car Years | Number of Claims  |
| --- | --- |
|  500 | 70  |
|  750 | 60  |
|  1,000 | 100  |

The Poisson distribution is used to model this process.

Determine the maximum likelihood estimate of the Poisson parameter for a single car year.

65.28. [C-S05:13] You are given claim count data for which the sample mean is roughly equal to the sample variance. Thus you would like to use a claim count model that has its mean equal to its variance. An obvious choice is the Poisson distribution.

Determine which of the following models may also be appropriate.

(A) A mixture of two binomial distributions with different means
(B) A mixture of two Poisson distributions with different means
(C) A mixture of two negative binomial distributions with different means
(D) None of (A), (B) or (C)
(E) All of (A), (B) and (C)

# Solutions

65.1.

$$
n = 520 + 195 + 57 + 22 + 5 + 1 = 800
$$

Since the maximum likelihood estimator is the sample mean,

$$
\begin{array}{l}
\widehat{x} = \frac{195(1) + 57(2) + 22(3) + 5(4) + 1(5)}{800} = 0.5 \\
e^{-0.5} = \boxed{0.6065}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1288 -->

65. FITTING DISCRETE DISTRIBUTIONS

65.2. The shortcut cannot be used here because of the grouped data. The likelihood of 0 or 1 claims is

$$
\Pr (N = 0 \text{ or } 1) = e ^ {- \lambda} (1 + \lambda)
$$

so we have:

$$
\begin{array}{l}
L (\lambda) = e ^ {- 5 0 \lambda} (1 + \lambda) ^ {3 5} \lambda^ {2 (1 0) + 3 (4) + 4 (1)} \\
l (\lambda) = - 5 0 \lambda + 3 5 \ln (1 + \lambda) + 3 6 \ln \lambda \\
\frac {\mathrm {d} l}{\mathrm {d} \lambda} = - 5 0 + \frac {3 5}{1 + \lambda} + \frac {3 6}{\lambda} = 0 \\
5 0 \lambda^ {2} - 2 1 \lambda - 3 6 = 0 \\
\lambda = \frac {2 1 + \sqrt {4 4 1 + 7 2 0 0}}{1 0 0} = \boxed {1. 0 8 4 1} \\
\end{array}
$$

65.3. If not for the constraint that $\lambda$ has to be an integer, the answer would be the sample mean over 2 years, or $\frac{2 + 1}{2} = 1.5$. We thus should check 1 and 2. The likelihood of 1 claim is $e^{-\lambda \frac{\lambda}{1!}}$ and the likelihood of 2 claims is $e^{-\lambda \frac{\lambda^2}{2!}}$. Multiplying these together, we have

$$
\begin{array}{l}
L (\lambda) = e ^ {- 2 \lambda} \frac {\lambda^ {3}}{2} \\
L (1) = \frac {1}{2} e ^ {- 2} = 0. 0 6 8 \\
L (2) = 4 e ^ {- 4} = 0. 0 7 3 \\
\end{array}
$$

The answer is 2. (B)

65.4. The maximum likelihood estimator is the sample mean, which here is

$$
\frac {1 0 + 2 + 4 + 0 + 6 + 2 + 4 + 5 + 4 + 2}{1 0} = 3. 9
$$

The variance of the sample mean is the distribution variance divided by the number of observations. For a Poisson, the distribution variance equals the mean, which we estimated as 3.9. So the estimated coefficient of variation is

$$
\frac {\hat {\sigma}}{\hat {\mu}} = \frac {\sqrt {3 . 9 / 1 0}}{3 . 9} = \frac {1}{\sqrt {3 9}} = \boxed {0. 1 6 0 1} \quad (\mathbf {B})
$$

65.5.

$$
\hat {x} = \frac {4 5 (1) + 1 5 (2) + 5 (3) + 1 (4)}{1 3 4 + 4 5 + 1 5 + 5 + 1} = \frac {9 4}{2 0 0} = 0. 4 7.
$$

The maximum likelihood estimator sets the mean equal to the sample mean, so the mean of the geometric distribution, $\beta$, is 0.47. Then $p_0 = \frac{1}{1.47} = \boxed{0.6803}$.

65.6. The likelihood of a negative binomial observation of $n$ has 3 factors: $\binom{r-1+n}{n}$, $\left(\frac{1}{\beta+1}\right)^r$, and $\left(\frac{\beta}{\beta+1}\right)^n$. Let's consider these factors separately.

The second factor is not a function of the observations, and occurs 3 times in the 3 years. Thus we see $\left(\frac{1}{\beta + 1}\right)^{3r}$ in all 5 choices.

The third factor is $\frac{\beta}{\beta + 1}$ raised to the number of observations. The number of observations over all 3 years is 8, so this is the second factor in all 5 choices.

The first factor, the binomial coefficient, is 1 for $n = 0$, or year 2005. For the other years, it is the product of $n$ consecutive numbers starting going from $r$ up to $r - 1 + n$, divided by $n!$. Thus it is $\frac{r(r + 1)(r + 2)}{3!}$ for 2004 and $\frac{r(r + 1)(r + 2)(r + 3)(r + 4)}{5!}$ for 2003. We see the answer is (E).

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1289 -->

EXERCISE SOLUTIONS FOR LESSON 65
1267

65.7. The maximum likelihood estimator of the mean $r\beta$ is the sample mean, $\bar{x}$, so $\beta = \frac{\bar{x}}{r}$. (B)

$$
L = \prod \binom{4}{x_i} q^{\sum x_i} (1 - q)^{400 - \sum x_i}
$$

$$
l = \sum \ln \binom{4}{x_i} + 82 \ln q + 318 \ln (1 - q)
$$

$$
q = \frac{82}{400} = 0.205
$$

$$
\sum \ln \binom{4}{x_i} = 50 \ln 4 + 16 \ln 6 = 97.9829
$$

$$
l = 97.9829 + 82 \ln (0.205) + 318 \ln (0.795) = \boxed{-104.92}
$$

65.9. Each bet is Bernoulli. The maximum likelihood estimator of a Bernoulli is the method of moments estimator, which sets $\hat{q} = \bar{x}$. There are 20 visits or 60 bets, of which Mr. Jones wins $7(1) + 3(2) = 13$. So the average number of bets won is $\boxed{13/60}$. (A)

65.10. The likelihood with $m = 2$ is

$$
L(q) = \prod \binom{2}{x_i} (1 - q)^{2 - x_i} q^{x_i}
$$

$$
l(q) = \sum \ln \binom{2}{x_i} + [\ln (1 - q)] \sum (2 - x_i) + (\ln q) \sum x_i
$$

Plugging in $x_i$'s, which are 5000 0's and 5000 1's,

$$
l(q) = 5000 \ln 2 + [\ln (1 - q)](10,000 + 5,000) + (\ln q)(5000)
$$

$$
\frac{\mathrm{d}l}{\mathrm{d}q} = -\frac{15,000}{1 - q} + \frac{5000}{q} = 0
$$

$$
\hat{q} = \frac{1}{4}
$$

$$
\begin{array}{l}
l\left(\frac{1}{4}\right) = 5000 \ln 2 + 15,000 \ln \frac{3}{4} + 5000 \ln \frac{1}{4} \\
= 3465.74 - 4315.23 - 6931.47 = \boxed{-7780.96} \tag{B}
\end{array}
$$

You can skip the derivation of $\hat{q}$, since we know that the maximum likelihood estimate for a binomial equates the mean with the sample mean. Here the sample mean is $1/2$ and the mean is $mq = 2q$, so we immediately know that $\hat{q} = 1/4$.

65.11. Since there are only two classes (0 or 1), this question is best done using the Bernoulli technique (Section 64.5). By that technique, the fitted probabilities equal the sample probabilities, so $\operatorname{Pr}(N = 0 \mid N < 2) = \operatorname{Pr}(N = 1 \mid N < 2)$, or

$$
\begin{array}{l}
\frac{p_0}{p_0 + p_1} = \frac{p_1}{p_0 + p_1} \\
p_0 = p_1 \\
e^{-\lambda} = \lambda e^{-\lambda} \\
\lambda = \boxed{1} \quad \text{(C)}
\end{array}
$$

65.12. Using the Bernoulli technique, $p_0 = e^{-\lambda}$ is the observed frequency, or $\frac{1}{2}$, so $\lambda = -\ln(1/2) = \boxed{0.6931}$.

65.13. Using the Bernoulli technique, $\operatorname{Pr}(N = 0) = 0.5$. However, for a geometric, $\operatorname{Pr}(N = 0) = \frac{1}{1 + \beta}$, so $\beta = \boxed{1}$.

65.14. Putting all the data together, there were 20 claims, of which 15 were settled with $L = 0$ and 5 with $L = 1$. The Poisson maximum likelihood estimate is the sample mean, or $\hat{\lambda} = (15(0) + 5(1)) / 20 = \boxed{0.25}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1290 -->

65. FITTING DISCRETE DISTRIBUTIONS

65.15. This time, the data are truncated to the right; you have no information whatsoever about claims settled in later years. Thus this question is similar to exercise 65.11. Note that 2023 claims provide no information: the likelihood of a lag of 0 in settling a claim, given that the lag is no more than 0, is of course 1. From 2021 and 2022, there are 9 claims with $L = 0$ and 5 claims with $L = 1$. Thus maximum likelihood (using the Bernoulli technique) sets $p_1 = \frac{5}{9} p_0$. Let $\lambda$ be the Poisson parameter. $p_1 = \lambda e^{-\lambda} = \lambda p_0$, so $\lambda = \boxed{\frac{5}{9}}$.

65.16. A lot of students had difficulty with this question.

The data are truncated both on the left and on the right. For claims reported in 1997, you only have data for $L = 1$ and $L = 2$. If $L > 2$, you have no data at all, since the study is stopped in 1999. This is not censoring, where you know how many claims weren't settled by 1999; this is right truncation. And the lack of knowledge about 1997 ($L = 0$) is left truncation. This means that in calculating the likelihood, you must divide by the condition that the $L = 1$ or $L = 2$. The likelihood for the 3 settlements in 1998 is

$$
\left(\frac {(1 - p) p}{(1 - p) p + (1 - p) p ^ {2}}\right) ^ {3}
$$

and for the settlement in 1999

$$
\frac {(1 - p) p ^ {2}}{(1 - p) p + (1 - p) p ^ {2}}
$$

since the probability of $L = 1$ or 2 is $(1 - p)p + (1 - p)p^2$.

The data in 1998 is right truncated as well; you only have it if $L = 0$ or 1, so you must divide by the probability of $L = 0$ or 1, which is $(1 - p) + (1 - p)p$. The likelihood of the 5 settled in 1998 is

$$
\left(\frac {(1 - p)}{(1 - p) + (1 - p) p}\right) ^ {5}
$$

and for the two claims settled in 1999

$$
\left(\frac {(1 - p) p}{(1 - p) + (1 - p) p}\right) ^ {2}
$$

The data in 1999 has likelihood 1. The probability that a claim reported in 1999 was settled in 1999, given that it was settled no later than 1999, is 1.

Multiplying the five likelihoods together, with a little simplification, we get

$$
\begin{array}{l}
L (p) = \left(\frac {1 - p}{1 - p ^ {2}}\right) ^ {3} \left(\frac {p - p ^ {2}}{1 - p ^ {2}}\right) \left(\frac {1 - p}{1 - p ^ {2}}\right) ^ {5} \left(\frac {p - p ^ {2}}{1 - p ^ {2}}\right) ^ {2} \\
= \frac {p ^ {3} (1 - p) ^ {1 1}}{(1 - p ^ {2}) ^ {1 1}} \\
= \frac {p ^ {3}}{(1 + p) ^ {1 1}} \\
\end{array}
$$

$$
\begin{array}{l}
l (p) = 3 \ln p - 1 1 \ln (1 + p) \\
\frac {\mathrm {d} l}{\mathrm {d} p} = \frac {3}{p} - \frac {1 1}{1 + p} = 0 \\
3 + 3 p - 1 1 p = 0 \\
\hat {p} = \boxed {\frac {3}{8}} \quad (\mathbf {D}) \\
\end{array}
$$

That was the hard way to solve it. The easy way was to use the Bernoulli technique. We need two facts:

1. As discussed above, the claim reported in 1999 has no information.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1291 -->

EXERCISE SOLUTIONS FOR LESSON 65
1269

2. A geometric distribution has no memory at the integers. This means $\operatorname{Pr}(N \geq m \mid N \geq k) = \operatorname{Pr}(N \geq m - k)$ for $m \geq k$.

With the given truncation, the claims settled in 1998 have the same likelihood regardless of whether they were reported in 1997 and 1998, and the same for claims settled in 1999. Thus there are only 2 possibilities: settled in 1998 and settled in 1999. With 2 ranges and 1 parameter, maximum likelihood gives each range the observed proportion. Thus the probability of settlement in year 0 given settlement in year 0 or 1 is $\frac{3 + 5}{3 + 5 + 1 + 2} = \frac{8}{11}$ and the probability of settlement in year 1 given settlement in year 0 or 1 is $\frac{2}{11}$. However, $\operatorname{Pr}(N = 1 \mid N = 0 \text{ or } 1) = p \operatorname{Pr}(N = 0 \mid N = 0 \text{ or } 1)$, so $p = \frac{3/11}{8/11} = \frac{3}{8}$. A lot of insight was needed to solve it this way, but the math was easy.

65.17. Unlike in the previous exercise, the Bernoulli technique is unavailable because there are more than two possibilities for claim lag in the sample. Let $\beta$ be the mean, and let $p = \beta / (1 + \beta)$. For $L$ following a geometric distribution with parameter $\beta$ and $n$ an integer, $\operatorname{Pr}(L \geq n) = (\beta / (1 + \beta))^n = p^n$; see equation (56.1). Therefore, the likelihoods are

$$
\begin{array}{l}
\operatorname{Pr}(L = 0) = 1 - p \\
\operatorname{Pr}(L = 1) = (1 - p)p \\
\operatorname{Pr}(L > 0) = p \\
\operatorname{Pr}(L > 1) = p^2 \\
\operatorname{Pr}(L > 2) = p^3 \\
\end{array}
$$

The likelihood function is

$$
(1 - p)^{15} \left((1 - p)p\right)^{5} \left(p^{6}\right) \left((p^{2})^{2}\right) \left(p^{3}\right) = (1 - p)^{20} p^{18}
$$

We know that whenever the likelihood function is of the form $p^a (1 - p)^b$, the maximum will be $a / (a + b)$; see the discussion at the beginning of Section 64.5. So $\hat{p} = 18 / 38 = 9 / 19$. The mean is

$$
\begin{array}{l}
\hat{p} = \frac{\hat{\beta}}{1 + \hat{\beta}} \\
\hat{\beta} = \frac{\hat{p}}{1 - \hat{p}} = \frac{9/19}{10/19} = \boxed{\frac{9}{10}} \\
\end{array}
$$

65.18. The likelihood function, ignoring division by $\prod x_{i}!$, is

$$
L(\lambda) = e^{-50\lambda} \lambda^{\sum_{i=1}^{50} x_i}
$$

Logging and differentiating twice,

$$
\begin{array}{l}
l(\lambda) = -50\lambda + \left(\sum_{i=1}^{50} x_i\right) \ln \lambda \\
\frac{\mathrm{d}l}{\mathrm{d}\lambda} = -50 + \frac{\sum_{i=1}^{50} x_i}{\lambda} \\
\frac{\mathrm{d}^2l}{\mathrm{d}\lambda^2} = -\frac{\sum_{i=1}^{50} x_i}{\lambda^2} \\
\end{array}
$$

The information matrix is the expected value of the negative of the second derivative. The expected value of $x_{i}$ is $\lambda$, so the information matrix is $50\lambda / \lambda^2 = 50 / \lambda$. If $\lambda = 20$, this is 2.5.

Since the MLE is the sample mean, the variance of the MLE is the distribution variance over the size of the sample, or $\lambda / 50$. The information matrix is the reciprocal of the variance.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1292 -->

65. FITTING DISCRETE DISTRIBUTIONS

65.19. Let the sample be $x_{1}, \ldots, x_{50}$. The probability of each item, dropping the constant $1 / x_{i}!$, is $e^{-\lambda} \lambda^{x_{i}}$, with logarithm $-\lambda + x_{i} \ln \lambda$, so the loglikelihood, which is the sum of these logarithms, is

$$
l (\lambda) = - 5 0 \lambda + 5 0 \bar {x} \ln \lambda
$$

where we've used $\bar{x} = \sum x_{i} / 50$. The negative second derivative of this is $50\bar{x} /\lambda^2$. The expected value of $\bar{x}$ is $\lambda$, so this is $50 / \lambda$. Since $\lambda = 2$, the information matrix is 25.

Since the MLE is the sample mean, the variance of the MLE is the variance of the distribution divided by $n$. The variance of a Poisson is $\lambda$ and $n = 50$, so the variance of the MLE is $\lambda / 50$. The inverse of this is $50 / \lambda$. This is the inverse of the true variance and the information matrix is the inverse of the asymptotic variance, so potentially they could be different, but to my knowledge, when the MLE is the sample mean, the information matrix is always equal to $n$ divided by the distribution's variance.

65.20. Let the sample be $x_{1}, \ldots, x_{60}$. The probability of each item is $\beta^{x_i} / (1 + \beta)^{x_i + 1}$, with logarithm $x_i \ln \beta - (x_i + 1) \ln (1 + \beta)$, so the loglikelihood, which is the sum of these expressions, is

$$
l (\beta) = 6 0 \bar {x} \ln \beta - 6 0 (\bar {x} + 1) \ln (1 + \beta)
$$

where we've used $\bar{x} = \sum x_{i} / 60$. The negative second derivative of this is

$$
\frac {6 0 \bar {x}}{\beta^ {2}} - \frac {6 0 (\bar {x} + 1)}{(1 + \beta) ^ {2}}
$$

The expected value of $\bar{x}$ is $\beta$, so this is

$$
\frac {6 0}{\beta} - \frac {6 0}{1 + \beta} = \frac {6 0}{\beta (1 + \beta)} = 2
$$

Since the MLE is the sample mean, the variance of the MLE is the variance of the distribution divided by $n$. The variance of a geometric is $\beta(1 + \beta)$ and $n = 60$, so the variance of the MLE is $\beta(1 + \beta)/60$. The inverse of this is $60 / (\beta(1 + \beta))$. As in the previous exercise, the inverse of the true variance is equal to the information matrix.

65.21. Total number of policies is 3000. The MLE for a Poisson is the sample mean:

$$
\frac {1 2 0 0 (1) + 6 0 0 (2) + 2 0 0 (3)}{3 0 0 0} = 1
$$

Since it is Poisson, the variance of one observation is the mean, and the variance of the average of 3000 observations is the mean over 3000. So the lower end-point of the confidence interval is $1 - 1.645\sqrt{1 / 3000} = \boxed{0.97}$. (C)

65.22. $\bar{x} = \frac{5,000}{10,000} = 0.5$

$$
\begin{array}{l} \sum k ^ {2} n _ {k} = 7, 5 0 0 \\ \hat {\sigma} ^ {2} = \frac {7 , 5 0 0}{1 0 , 0 0 0} - 0. 5 ^ {2} = 0. 5 \\ \end{array}
$$

**Poisson (B)**

You could adjust the sample variance to make it unbiased by multiplying by $\frac{10,000}{9,999}$, but it hardly makes a difference.

65.23. The mean is

$$
\bar {x} = \frac {1 0 0 (0) + 2 6 7 (1) + 3 1 1 (2) + 2 0 8 (3) + 8 7 (4) + 2 3 (5) + 4 (6)}{1 0 0 0} = 2
$$

The second moment is

$$
\mu_ {2} ^ {\prime} = \frac {1 0 0 (0) + 2 6 7 (1) + 3 1 1 (4) + 2 0 8 (9) + 8 7 (1 6) + 2 3 (2 5) + 4 (3 6)}{1 0 0 0} = 5. 4 9 4
$$

The variance is $5.494 - 2^2 = 1.494$. If you wish, you could multiply this by $\frac{1000}{999}$ to obtain the unbiased sample variance, but it hardly makes a difference. The variance is significantly less than the mean, making the binomial the most

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1293 -->

EXERCISE SOLUTIONS FOR LESSON 65
1271

appropriate distribution for this model of the three discrete distributions. The normal and gamma distributions are continuous and therefore inappropriate.

Alternatively, you could use the $(a,b,0)$ class criterion. Calculating $\frac{kn_k}{n_{k-1}}$, you get

|  k | 1 | 2 | 3 | 4 | 5 | 6  |
| --- | --- | --- | --- | --- | --- | --- |
|  $\frac{kn_k}{n_{k-1}}$ | 2.67 | 2.33 | 2.01 | 1.67 | 1.32 | 1.04  |

These ratios steadily decrease, implying $a < 0$ (in the $(a,b,0)$ class expression $ak + b$, formula (65.1)) which implies the distribution is binomial. (A)

65.24.

(i)

|  k | 1 | 2 | 3 | 4  |
| --- | --- | --- | --- | --- |
|  $\frac{kn_k}{n_{k-1}}$ | 0.7 | 1.43 | 1.8 | 2  |

**Negative binomial** (ii)

$$
\bar{x} = \frac{64}{53} = 1.2075
$$

$$
\hat{\sigma}^2 = \frac{156}{53} - \left(\frac{64}{53}\right)^2 = 1.4853 > 1.2075
$$

**Negative binomial** (D)

Adjusting the sample variance by multiplying by $\frac{53}{52}$ would make it even higher.

65.25.

(i)

|  k | 1 | 2 | 3 | 4  |
| --- | --- | --- | --- | --- |
|  $\frac{kn_k}{n_{k-1}}$ | 0.746 | 0.75 | 0.74 | 0.757  |

**Poisson**

(ii)

$$
\bar{x} = \frac{839}{1130} = 0.7425
$$

$$
\mu_2' = \frac{400 + 150(2^2) + 37(3^2) + 7(4^2)}{1130} = \frac{1445}{1130} = 1.2788
$$

$$
\hat{\sigma}^2 = 1.2788 - 0.7425^2 = 0.7275
$$

**Binomial** (B)

If we calculate $s^2 = \frac{1130}{1129} \hat{\sigma}^2 = 0.7281$, it is closer to the mean, but still far enough to use a binomial.

65.26. The mean is

$$
\bar{x} = \frac{32(0) + 26(1) + 12(2) + 7(3) + 4(4) + 2(5) + 1(6)}{84} = 1.2262
$$

The second moment is

$$
\mu_2' = \frac{32(0) + 26(1) + 12(4) + 7(9) + 4(16) + 2(25) + 1(36)}{84} = 3.4167
$$

The variance is $3.4167 - 1.2262^2 = 1.9131$. If you wish, you could multiply this by $\frac{84}{83}$ to obtain the unbiased sample variance, but it doesn't make a difference. The variance is significantly greater than the mean, making the negative binomial the most appropriate distribution for this model of the three discrete distributions.

Alternatively, you could use the $(a,b,0)$ class criterion. Calculating $\frac{kn_k}{n_{k-1}}$, you get

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1294 -->

65. FITTING DISCRETE DISTRIBUTIONS

|  k | 1 | 2 | 3 | 4 | 5 | 6  |
| --- | --- | --- | --- | --- | --- | --- |
|  knk/nk-1 | 0.8125 | 0.9231 | 1.75 | 2.2857 | 2.5 | 3  |

These ratios steadily increase, implying  $a > 0$  (in the  $(a,b,0)$  class expression  $ak + b$ , formula (65.1)) which implies the distribution is negative binomial. (A)

65.27. The maximum likelihood estimate is the sample mean, or

$$
\frac {7 0 + 6 0 + 1 0 0}{5 0 0 + 7 5 0 + 1 0 0 0} = \frac {2 3 0}{2 2 5 0} = \boxed {0. 1 0 2 2}
$$

65.28. The variance of a mixture is always at least as large as the weighted average of the variances of the components, and usually greater. This follows from the conditional variance formula, equation (4.1) on page 62. If we let  $X$  be the mixed random variable and  $I$  the component of the mixture  $X$  belongs to, then

$$
\operatorname {V a r} (X) = \mathbf {E} _ {I} \left[ \operatorname {V a r} _ {X} (X \mid I) \right] + \operatorname {V a r} _ {I} \left(\mathbf {E} _ {X} [ X \mid I ]\right)
$$

and the weighted average of the variances is the first summand only.

Since a binomial has a variance less than its mean, mixing two may make the variance equal to the mean, making (A) a possibility. The other mixtures wouldn't work because in each case the variance would be greater than the mean.

# Quiz Solutions

65-1. Since the estimator is the sample mean, the variance is  $\lambda / n$ , which can be estimated by using the fitted value of  $\lambda$  as  $\boxed{1/350}$ .

![img-2.jpeg](_assets/Lesson 65 - Fitting Discrete Distributions/p1294-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1295 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Exercise is a proven way to boost your verbal memory, thinking, and learning. [1]

![img-3.jpeg](_assets/Lesson 65 - Fitting Discrete Distributions/p1295-i0-img-3.jpeg)

# Extended Child

## Yoga - for your Back

*Hold each pose for three long breaths, breathing in through your nose and out through your mouth.

Note that we are mathematicians, not yogi: attempt poses at your own risk!

a/s/m

Actuarial Study Materials



<!-- page 1296 -->

^{}[]



<!-- page 1297 -->

# Part XIII
## Credibility



<!-- page 1298 -->

1276

Credibility is the degree to which the data of an individual policyholder is used in determining the premium rate. In other words, it is the degree to which the experience from the policyholder is "believed". Premiums are determined by collecting data from the universe of policyholders. Often even experience from outside the company is considered. If a policyholder has better experience than the universe, the policyholder will request a lower premium based on its experience. If the policyholder has a lot of experience—say, a group health insurance on a policyholder who is a large employer with hundreds of employees—then perhaps the experience of the policyholder is representative of future experience. Then it would be fair to charge the policyholder a lower than standard premium. If the policyholder has worse experience than the universe, and the experience is credible, then it should be charged a higher than standard premium. Credibility theory determines the degree to which the policyholder's experience is used to determine the premium rate.

Credibility theory has been on the CAS syllabus longer than I've been a fellow. The SOA started giving credit for taking credibility on the CAS syllabus in the 1990s, and it became a popular option. In 2000, when the two organizations decided to jointly sponsor preliminary exams, credibility became a requirement for SOA students. As a result of this topic being a CAS topic before 2000, loads of released exam questions are available, and these questions are still useful and relevant for most of the current syllabus, which has hardly changed.

On this exam, we only discuss the limited fluctuation credibility method. Some authors call this credibility method "classical credibility". Other methods are covered in the Exam ASTAM syllabus.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
