<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 8 Estimating Survival Models -->



<!-- page 378 -->

# Chapter 8

# Estimating Survival Models

## Objectives

1. To calculate non-parametric estimates of survival models using the Kaplan-Meier and Nelson-Aalen formulas
2. To calculate the MLE of survival probabilities assuming constant force of mortality during fractional age intervals
3. To calculate the variances of and construct confidence intervals for the estimators in the above

In this chapter, we turn our focus to the estimation of life tables.

There are generally two ways to construct a distribution from data. We can specify a parametric distribution (e.g. a Gamma distribution for $T_0$, or a Makeham force of mortality) and compute estimates of parameters. This is called parametric estimation. It is typically very hard to use a simple parametric distribution to model the whole distribution of $T_0$ because there are too many changes in the pattern of the force of mortality from age 0 to ages over 80 and it is more desirable to model the distribution in a piecewise manner. We can also estimate the survival distribution without making any assumptions on its specific form. This is called non-parametric estimation. In this chapter, we mainly focus on the second approach.

## 8.1 Complete and Grouped Data

The true / population survival distribution of $T$ is $S_0(t) = \operatorname{Pr}(T > t)$ and $F_0(t) = \operatorname{Pr}(T \leq t)$, which are unknown.

We have a set of observations $\{t_1, t_2, \ldots, t_n\}$, where $t_i$ is the time of death of the $i$th individual in the data set. Some of the $t_i$'s may be equal. We can estimate $S_0(t)$ and $F_0(t)$ using

$$
\hat{S}(t) = \frac{\text{number of observations} > t}{n} = \frac{\#(t_i > t)}{n}, \quad \hat{F}(t) = \frac{\#(t_i \leq t)}{n} = 1 - \hat{S}(t)
$$

Proof. In the above, $\#(t_i > t)$ follows the binomial distribution $\mathrm{B}(n, S_0(t))$ with mean $nS_0(t)$. Hence,

$$
\operatorname{E}[\hat{S}(t)] = \frac{nS_0(t)}{n} = S_0(t),
$$

and this means that $\hat{S}(t)$ is an unbiased estimator of $S_0(t)$. Then $\hat{F}(t)$ is also unbiased.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 379 -->

366 Chapter 8 Estimating Survival Models

Similarly, the variance of $\hat{S}(t)$ is $\frac{1}{n^2} \times n S_0(t)[1 - S_0(t)] = \frac{S_0(t)[1 - S_0(t)]}{n}$. Since $S_0(t)$ is unknown, we can estimate the variance of the estimator above by

$$
\widehat{\operatorname{Var}}[\hat{S}(t)] = \frac{\hat{S}(t)[1 - \hat{S}(t)]}{n},
$$

and hence the standard error of the estimate is $\sqrt{\frac{\hat{S}(t)[1 - \hat{S}(t)]}{n}}$.

Example 8.1. For the following data set of 100 batteries:

|  Time to fall (in months) | Number of observations  |
| --- | --- |
|  0 | 20  |
|  1 | 23  |
|  2 | 29  |
|  3 | 12  |
|  4 | 10  |
|  5 | 3  |
|  6 | 3  |
|   | 100  |

(a) Construct the empirical survival function for the data set.
(b) Find the standard error of the estimate of $S_0(1.5)$.
(c) Find the empirical estimate of the probability $\operatorname{Pr}(3 \leq T \leq 5)$ and its standard error.

Solution:

(a) $\#(t_i > 0) = 23 + 29 + 12 + 10 + 3 + 3 = 80$, $\#(t_i > 1) = 29 + 12 + 10 + 3 + 3 = 57$, Similarly,

|  $t$ | $\#(t_i > t)$  |
| --- | --- |
|  0 | 80  |
|  1 | 57  |
|  2 | 28  |
|  3 | 16  |
|  4 | 6  |
|  5 | 3  |
|  6 | 0  |

$$
\hat{S}(t) =
\begin{cases}
1 &amp; t < 0 \\
0.8 &amp; 0 \leq t < 1 \\
0.57 &amp; 1 \leq t < 2 \\
0.28 &amp; 2 \leq t < 3 \\
0.16 &amp; 3 \leq t < 4 \\
0.06 &amp; 4 \leq t < 5 \\
0.03 &amp; 5 \leq t < 6 \\
0 &amp; t \geq 6
\end{cases}
$$

Note that the graph is right-continuous.

(b) $S_0(1.5)$ is estimated by 0.57.

The standard error is $\sqrt{\frac{0.57 \times (1 - 0.57)}{100}} = 0.04951$.

(c) The estimator is $\frac{Z}{100}$ where $Z$ is the number of observations that would be equal to 3, 4 or 5. The estimate is $(12 + 10 + 3)/100 = 0.25$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 380 -->

8.1 Complete and Grouped Data
367

The variance is $\frac{100 \times \operatorname{Pr}(3 \leq T \leq 5)[1 - \operatorname{Pr}(3 \leq T \leq 5)]}{100^2}$.

Plugging in the estimate and taking square root, we get

$$
\text{Standard error} = \sqrt{\frac{0.25(1 - 0.25)}{100}} = 0.0433.
$$

For grouped data such as

|  Time to fail (in hours) | Frequency  |
| --- | --- |
|  0 - 1000 | 7  |
|  1000 - 2500 | 6  |
|  2500 - 5000 | 7  |
|   | 20  |

we cannot pin down the empirical survival function even at a class boundary because sometimes we do not know a data at the class boundary (e.g. $t_i = 1000$) would be assigned to which class. A crude way is to let $\hat{S}(1000) = \frac{13}{20}$, $\hat{S}(2500) = \frac{7}{20}$, and $\hat{S}(5000) = 0$, and then join the end points of $\hat{S}(t)$ at boundaries by straight lines. This would give us an ogive empirical survival function.

### Ogive Empirical Survival Function

For $c_{j-1} < t < c_j$,

$$
\hat{S}(t) = \frac{c_j - t}{c_j - c_{j-1}} \hat{S}(c_{j-1}) + \frac{t - c_{j-1}}{c_j - c_{j-1}} \hat{S}(c_j)
$$

### Example 8.2.

Find the ogive empirical survival function for the grouped data at 100 and 300:

|  Time to fail (in hours) | Frequency  |
| --- | --- |
|  0 - 100 | 5  |
|  100 - 300 | 6  |
|  300 - 500 | 8  |

Find also the ogive empirical survival function at 250 and 350.

**Solution:** At boundaries,

$$
\hat{S}(100) = \frac{6 + 8}{5 + 6 + 8} = \frac{14}{19}, \quad \hat{S}(300) = \frac{8}{5 + 6 + 8} = \frac{8}{19}, \quad \hat{S}(500) = 0.
$$

By linear interpolation,

$$
\hat{S}(250) = \frac{50}{200} \times \frac{14}{19} + \frac{150}{200} \times \frac{8}{19} = \frac{1}{2}, \quad \hat{S}(350) = \frac{150}{200} \times \frac{8}{19} + \frac{50}{200} \times 0 = \frac{6}{19}.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 381 -->

368 Chapter 8 Estimating Survival Models

We can define the ogive empirical distribution function analogously. Notice that if the last class is not closed (300 – 500 is replaced with 300+), then we cannot construct the ogive survival and distribution function for the range $t \geq 300$.

## 8.2 Likelihood Contribution

Mortality data is seldom collected in the form presented in Section 8.1. Very frequently, mortality data contains data points that are **complete, censored and/or truncated**.

- **Complete data**: If the time of the event to occur (death in this chapter) is known precisely, then it is complete.

- **Censored data**: A data point is censored if the time of event is not known precisely but is only known to be in a certain interval. A censored data can be right-censored, left-censored or interval-censored.

Right censoring: A data point is above a certain value but it is unknown by how much. When a policyholder withdraws or surrenders, then the life insurance company would not be able to know the exact time of death, and right censoring occurs.

Left censoring: A data point is below a certain value but it is unknown by how much. When you collect data for the time for a baby to say its first words, you would obtain left censored data such as “I am not sure, must be before entering nursery school” or “before age 2”.

Interval censoring: The grouped data in Example 8.2 are interval-censored.

### Different ways of right censoring:

Type I censoring: The observer stops the experiment at a predetermined (non-random) time, at which point any subjects remaining are right-censored.

Type II censoring: The observer stops the experiment when a predetermined number of deaths amongst the subjects has occurred, and then the subjects remaining are right-censored. Type II censoring is commonly seen in quality control but uncommon in mortality studies.

Random censoring: Each subject has a censoring time that is random rather than fixed.

In some experimental designs, random censoring and Type I censoring can co-exist. The official textbook gives the following example. A life office collects lifetime data from a portfolio of 10-year term insurance policyholders. Type I censoring exists because each life can only be observed for at most 10 years. Random censoring also exists because lapse can happen.

If the (random) time to censorship is independent of the time to death, then the mathematical treatment of random censoring is the same as that of Type I censoring. Such independence, however, may not hold in life office data: Policyholders who are in poor health are likely to die sooner and they also have a greater incentive to lapse! For Type II censoring, the censoring time is random and is dependent to the times of failure.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 382 -->

8.2 Likelihood Contribution
369

Truncated data: A data point is truncated if there is a condition which screens the data so that the observer is not aware of its existence. A truncated data can be right-truncated or left-truncated.

Left truncation: If the data point is below a certain value, then it would not be observed. An example is the lifetime analysis conducted in a retirement community. People can be admitted to the community only if they live to an age at entrance (say 60). So all the lifetimes collected would have been screened by a left truncation point of 60.

Right truncation: If the data point is above a certain value, then it would not be observed by the investigator. This can arise when we use death records from a relatively recent period to record age at death. Lives who have not yet died may not be observed.

For a life office, data collected are usually left truncated and / or right censored because lives are usually not observed from birth and until death.

## Notation: the triplet $(x,t,\delta)$

For every data we use the triplet $(x,t,\delta)$ to denote truncation and censoring.

- $x$ is the age at entry to the study. If $x = 0$, then there is no left truncation.
- $t$ is the time of observation. The age at exit is $x + t$.
- $\delta$ is the death indicator variable. If $\delta = 0$, then the life is right censored at age $x + t$. If $\delta = 1$, then the life dies at age $x + t$.

For example, consider a data set of size 7:

|  i | $x_i$ | $t_i$ | $\delta_i$  |
| --- | --- | --- | --- |
|  1 | 0 | 5 | 0  |
|  2 | 0 | 4 | 0  |
|  3 | 0 | 3 | 1  |
|  4 | 1 | 2 | 1  |
|  5 | 1 | 2 | 0  |
|  6 | 2 | 2 | 1  |
|  7 | 3 | 1 | 0  |

We can represent the above by using the graph below. An arrow pointing to the right refers to a right-censored data and a stroke | towards the right end refers to death.

![img-0.jpeg](_assets/Chapter 8 Estimating Survival Models/p382-i0-img-0.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 383 -->

370 Chapter 8 Estimating Survival Models

## Further Notation: the triplet $(t,d,r)$

Define the **age at death** (i.e. those $x + t$ with $\delta = 1$) arranged in ascending order as

$$
t_{(1)} < t_{(2)} < \dots < t_{(\max)}.
$$

(You may recall that the () notation refers to order statistics in Exam P.) For each $t_{(j)}$, define:

$d_j$ number of deaths at age of death $t_{(j)}$

$r_j$ “number at risk”, which is the number of individuals under observation at that time (including those who would die at the same time, but excluding those just entering the study at the same time)

Mathematically,

$$
r_j = (\text{number of } (x + t)_i \text{ s} \geq t_{(j)}) - (\text{number of } x_i \text{ s} \geq t_{(j)})
$$

In the data set above, the set of death times is $t_{(1)} = 3$ and $t_{(2)} = 4$. We have

$$
(d_1 = 2, r_1 = 6),
$$

where the 6 individuals in $r_1$ here refers to $i = 1,2,3,4,5,6$ (the $7^{\text{th}}$ data point has not entered at time 3-), and

$$
(d_2 = 1, r_2 = 4),
$$

where the 4 individuals in $r_2$ here refers to $i = 1,2,6,7$.

$r$'s can also be computed recursively. Letting $c_j$ be the number of right censored observations minus the number of left truncated observations in $[t_{(j)}, t_{(j+1)})$, then $r_{j+1} = r_j - d_j - c_j$. In the data set above, we have $c_0 = 0 - 3 = -3$, $c_1 = 1 - 1 = 0$. Starting from $r_0 = 3$, we have $r_1 = 3 - 0 - (-3) = 6$, $r_2 = 6 - 2 - 0 = 4$.

## Example 8.3.

Summarize the following data set into a table for $t_{(j)}$, $d_j$ and $r_j$

|  Data | x | t | x+t | δ | Data | x | t | x+t | δ  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  1 | 0 | 2 | 2 | 1 | 9 | 0 | 4 | 4 | 0  |
|  2 | 0 | 3 | 3 | 1 | 10 | 0 | 5 | 5 | 0  |
|  3 | 0 | 3 | 3 | 1 | 11 | 1 | 2 | 3 | 1  |
|  4 | 0 | 4 | 4 | 1 | 12 | 2 | 2 | 4 | 1  |
|  5 | 0 | 4 | 4 | 1 | 13 | 2 | 3 | 5 | 1  |
|  6 | 0 | 5 | 5 | 1 | 14 | 4 | 2 | 6 | 0  |
|  7 | 0 | 6 | 6 | 1 | 15 | 4 | 3 | 7 | 0  |
|  8 | 0 | 6 | 6 | 1 | 16 | 5 | 1 | 6 | 1  |

**Solution:** Firstly, we identify the ages at death by looking at the $x + t$ column. They are 2, 3, 4, 5 and 6.

Then we count the number of deaths to construct the $d$ column:

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 384 -->

8.2 Likelihood Contribution
371

|  j | t_{(j)} | d_{j}  |
| --- | --- | --- |
|  1 | 2 | 1  |
|  2 | 3 | 3  |
|  3 | 4 | 3  |
|  4 | 5 | 2  |
|  5 | 6 | 3  |

Finally, we count the risk set $r_i$ for each of the time of death. For $t_{(1)} = 2$, we count data 1 to 11. For $t_{(2)} = 3$, we count data 2 to 13. For $t_{(3)} = 4$, we count data 4 to 10, 12 and 13. For $t_{(4)} = 5$, we count data 6, 7, 8, 10, 13 to 15. For $t_{(5)} = 6$, we count data 7, 8, 14, 15, 16.

|  j | t_{(j)} | d_{j} | r_{j}  |
| --- | --- | --- | --- |
|  1 | 2 | 1 | 11  |
|  2 | 3 | 3 | 12  |
|  3 | 4 | 3 | 9  |
|  4 | 5 | 2 | 7  |
|  5 | 6 | 3 | 5  |

□

## Likelihood Contribution

Suppose that the underlying mortality law has survival function $S_0$ and density $f_0$. The survival function and density of $T_x$ are

$$
S_x(t) = \frac{S_0(x + t)}{S_0(x)} \text{ and } f_x(t) = \frac{f_0(x + t)}{S_0(x)}.
$$

The following table shows the likelihood contribution of various types of data:

|  Data type | Representation | Likelihood contribution  |
| --- | --- | --- |
|  Complete | (0, t, 1) | $f_0(t)$  |
|  Right censored | (0, t, 0) | $S_0(t)$  |
|  Left truncated | (x, t, 1) | $f_x(t) = {}_t p_x \mu_{x+t}$  |
|  Left truncated and right censored | (x, t, 0) | $S_x(t) = {}_t p_x$  |
|  Interval censored and left truncated | $(x, (t_1, t_2), 1) *$ | $S_x(t_1) - S_x(t_2)$  |

* The life enters the study at age $x$, and $t_1 \leq T_x \leq t_2$. The textbook treats this case as $\delta = 1$.

The following formula summarizes the likelihood contribution of the first 4 data types:

$$
\text{Likelihood contribution} = {}_t p_x \mu_{x+t}^{\delta}
$$

The likelihood function of a data set is the product of likelihood contribution of each data point.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 385 -->

372 Chapter 8 Estimating Survival Models

# Example 8.4.

You are given the following data from a mortality study:

|  Data (i) | $x_i$ | $t_i$ | $\delta_i$  |
| --- | --- | --- | --- |
|  1 | 64 | 8 | 0  |
|  2 | 71 | 6.5 | 1  |
|  3 | 67.5 | (3,4) | 1  |
|  4 | 68 | 4 | 1  |
|  5 | 66 | 6 | 0  |
|  6 | 65.5 | 10 | 1  |

Assuming that censoring times are independent of age at death, write down the likelihood contribution for each data point in standard actuarial notation. If the force of mortality is a constant $\mu$, express the likelihood function in terms of $\mu$.

## Solution:

The likelihood contributions are

$$
8P64: 6.5P71\mu77.5; 3P67.5 - 4P67.5; 4P68\mu72: 6P66; 10P65.5\mu75.5.
$$

If the force of mortality is constant, then the likelihood contributions can be simplified into

$$
e^{-8\mu}, \mu e^{-6.5\mu}, e^{-3\mu} - e^{-4\mu}, \mu e^{-4\mu}, e^{-6\mu}, \mu e^{-10\mu}.
$$

The likelihood function is

$$
L(\mu) = e^{-8\mu} \times \mu e^{-6.5\mu} \times (e^{-3\mu} - e^{-4\mu}) \times \mu e^{-4\mu} \times e^{-6\mu} \times \mu e^{-10\mu} = \mu^3 e^{-37.5\mu} (1 - e^{-\mu}).
$$

☐

We can estimate $\mu$ in Example 8.4 using the method of maximum likelihood. To this end, the log-likelihood function is

$$
l(\mu) = \ln L(\mu) = 3 \ln \mu - 37.5\mu + \ln(1 - e^{-\mu}),
$$

and the score function is $S(\mu) = \frac{\mathrm{d}l(\mu)}{\mathrm{d}\mu} = \frac{3}{\mu} - 37.5 + \frac{e^{-\mu}}{1 - e^{-\mu}} = \frac{3}{\mu} - 37.5 + \frac{1}{e^{\mu} - 1}$.

The observed information is $-\frac{\mathrm{d}S(\mu)}{\mathrm{d}\mu} = \frac{3}{\mu^2} + \frac{e^{\mu}}{(e^{\mu} - 1)^2}$.

By using standard numerical method, it is easy to verify that $l(\mu)$ (equivalently, $L(\mu)$) is maximized at $\mu = 0.105287$. Since the observed information at MLE is 360.7501, the standard error of the estimate of $\mu$ is $1/360.7501^{1/2} = 0.05265$.

The approach above can be used to estimate the parameters of any parametric model (e.g. Makeham law of mortality).

© ACTEX Learning

FA'...-L Study Manual 2022



<!-- page 386 -->

8.3 The Kaplan-Meier Estimator
373

# 8.3 The Kaplan-Meier Estimator

The KM (or product-limit) estimator is a non-parametric method to estimate the survival function. “Non-parametric” means that the structure of the underlying distribution is not specified by a parametric model. There are no “parameters”. We only assume that the survival function is decreasing from 1 to 0.

**KM Estimator of $S_0(t)$**

$$
\hat{S}(t) = \prod_{t_{(j)} \leq t} \left(1 - \frac{d_j}{r_j}\right)
$$

is unbiased estimator of $S_0(t)$, with variance of the estimate given by Greenwood’s approximation

$$
\widehat{\operatorname{Var}}[\hat{S}(t)] = \hat{S}^2(t) \sum_{t_{(j)} \leq t} \frac{d_j}{r_j(r_j - d_j)}.
$$

The proof of the KM estimator is deferred to the end of this section. (The chance that the proof would be examined is slim.) Greenwood’s approximation is provided in the formula sheet of the exam.

## Notice that

1. For $t < t_1$, $\hat{S}(t) = 1$. (An empty product is defined as 1 in mathematics.) The variance is 0.
2. $\hat{S}(t)$ is a step function that is right-continuous and is constant between ages of death.
3. If data are all complete, then $r_{j+1} = r_j - d_j$ and this gives $\hat{S}(t) = \#(t_i > t) / (\text{total number of deaths})$, which is completely the same as the usual empirical survival function.
4. If all individuals are dead by the last age of death $t_{(\max)}$, then $d_{\max} = r_{\max}$, and $\hat{S}(t) = 0$ for $t > t_{(\max)}$.

## Example 8.5.

Refer to the data set in Example 8.3. Estimate the survival function using Kaplan-Meier estimator and compute the standard errors of the estimates.

### Solution:

$$
\hat{S}(t) =
\begin{cases}
1 &amp; 0 \leq t < 2 \\
1 \times \left(1 - \frac{1}{11}\right) = \frac{10}{11} &amp; 2 \leq t < 3 \\
\frac{10}{11} \times \left(1 - \frac{3}{12}\right) = \frac{15}{22} &amp; 3 \leq t < 4 \\
\frac{15}{22} \times \left(1 - \frac{3}{9}\right) = \frac{5}{11} &amp; 4 \leq t < 5 \\
\frac{5}{11} \times \left(1 - \frac{2}{7}\right) = \frac{25}{77} &amp; 5 \leq t < 6 \\
\frac{25}{77} \times \left(1 - \frac{3}{5}\right) = \frac{10}{77} &amp; t = 6
\end{cases}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 387 -->

374 Chapter 8 Estimating Survival Models

To find the standard errors for estimates other than 1 (for $0 \leq t < 2$), we first compute the sum $\sum_{t_{(j)} \leq t} \frac{d_j}{r_j(r_j - d_j)}$, take square root and finally multiply the result by the survival function.

|  Time | $\sum_{t_{(j)} \leq t} \frac{d_j}{r_j(r_j - d_j)}$ | SE[$\hat{S}(t)$] = $\hat{S}(t) \sqrt{\sum_{t_{(j)} \leq t} \frac{d_j}{r_j(r_j - d_j)}}$  |
| --- | --- | --- |
|  $2 \leq t < 3$ | $\frac{1}{11 \times 10} = \frac{1}{110} = 0.0090909091$ | $\frac{10}{11} \sqrt{0.0090909091} = 0.086678$  |
|  $3 \leq t < 4$ | $0.0090909091 + \frac{3}{12 \times 9} = 0.036868687$ | $\frac{15}{22} \sqrt{0.036868687} = 0.130917$  |
|  $4 \leq t < 5$ | $0.036868687 + \frac{3}{9 \times 6} = 0.0924242424$ | $\frac{5}{11} \sqrt{0.0924242424} = 0.138188$  |
|  $5 \leq t < 6$ | $0.0924242424 + \frac{2}{7 \times 5} = 0.1495671$ | $\frac{25}{77} \sqrt{0.1495671} = 0.125565$  |
|  $t = 6$ | $0.1495671 + \frac{3}{5 \times 2} = 0.4495671$ | $\frac{10}{77} \sqrt{0.4495671} = 0.087078$  |

As in Example 8.5, if there are right censored observations at $t_{(max)}$, then $r_{max} > d_{max}$, and

$$
\hat{S}(t_{(max)}) > 0.
$$

KM estimator does not tell us how to estimate $S$ beyond $t_{(max)}$. In the example, it is reasonable to argue that $\hat{S}(t) = 0.4495671$ for $6 \leq t < 7$. The textbook briefly mentions how to extrapolate beyond the last age for which censoring occurs using the following two methods:

- **Linear interpolation**

Let $\hat{S}(t) = 0$ for $t \geq \gamma$, where $\gamma$ is a plausible limit for the underlying lifetime. For example, we can use $\gamma = 110$. Then we can interpolate the missing values of $\hat{S}(t)$ for $t_{end} \leq t \leq \gamma$ linearly.

- **Exponential extrapolation (Brown, Hollander, and Korwar’s exponential correction)**

Let $\hat{S}(t)$ be exponentially decreasing beyond $t_{end}$. This gives $\hat{S}(t) = [\hat{S}(t_{end})]^{t / t_{end}}$.

In Example 8.5, we can set $\hat{S}(t) = 0.4495671^{t / 7}$ for $t > 7$.

- **Confidence Intervals**

Based on the point estimate and the standard error, one can construct confidence intervals. For example, the symmetric $90\%$ linear confidence interval for $S_0(3)$ for Example 8.5 is

$$
\left(\frac{15}{22} - 1.645 \times 0.130917, \frac{15}{22} + 1.645 \times 0.130917\right) = (0.4665, 0.8972).
$$

The same logic of calculation leads to the following $95\%$ linear symmetric confidence interval for $S_0(2)$ and $S_0(6)$:

$$
(0.7665, 1.0517), (-0.0134, 0.2731).
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 388 -->

8.3 The Kaplan-Meier Estimator
375

Since $0 \leq S_0(t) \leq 1$, such naïve construction is usually not satisfactory, especially for extreme values of $t$. In this case, one can first construct a linear CI for $\mathrm{g}[S_0(t)] = \ln[-\ln S_0(t)]$. Noting that $\ln S_0(t) \leq 0$, we have $-\infty < \ln[-\ln S(t)] < \infty$ and a normal approximation for the CI works well for $\mathrm{g}[S_0(t)]$. We can then invert the limits of the CI for $\mathrm{g}[S_0(t)]$ using $\mathrm{g}^{-1}(s) = \exp[-\exp(s)]$. This yields the following:

Log-confidence Interval for $S_0(t)$ Based on the KM Estimator

Let $U = \frac{z_{\alpha/2} \mathrm{SE}[\hat{S}(t)]}{\hat{S}(t) \ln \hat{S}(t)} = \frac{z_{\alpha/2}}{\ln \hat{S}(t)} \sqrt{\sum_{t_{(j)} \leq t} \frac{d_j}{r_j(r_j - d_j)}}$.

Then the log-transformed confidence interval for $S_0(t)$ is $(\hat{S}(t)^{\exp(-U)}, \hat{S}(t)^{\exp(U)})$.

Notice that the CI is not $(\hat{S}(t)\exp(-U), \hat{S}(t)\exp(U))$.

Proof. We have $\mathrm{g}(s) = \ln(-\ln s)$, so that $\mathrm{g}'(s) = -\frac{1}{\ln s} \frac{\mathrm{d}}{\mathrm{d}s} (-\ln s) = \frac{1}{s \ln s}$. By the delta method$^{1}$, the variance of the MLE of $\mathrm{g}[S_0(t)]$ is approximately given by

$$
\left[ \frac {1}{\hat {S} (t) \ln \hat {S} (t)} \right] ^ {2} \overline {{\operatorname {Var}}} [ \hat {S} (t) ] = \frac {1}{[ \ln \hat {S} (t) ] ^ {2}} \sum_ {t _ {(j)} \leq t} \frac {d _ {j}}{r _ {j} (r _ {j} - d _ {j})}.
$$

Taking a square root (and noting that $\sqrt{[\ln\hat{S}(t)]^2} = -\ln \hat{S}(t)$ as $\hat{S}(t) < 1$), the standard error is

$$
- \frac {1}{\ln \hat {S} (t)} \sqrt {\sum_ {t _ {(j)} \leq t} \frac {d _ {j}}{r _ {j} (r _ {j} - d _ {j})}}.
$$

This means that the symmetric, linear $100(1 - \alpha)\%$ confidence interval for $g[S_0(t)]$ is

$$
\mathrm {g} [ \hat {S} (t) ] \pm z _ {\alpha / 2} \mathrm {S E} \{\mathrm {g} [ \hat {S} (t) ] \} = \ln [ - \ln \hat {S} (t) ] \mp \frac {z _ {\alpha / 2}}{\ln \hat {S} (t)} \sqrt {\sum_ {t _ {(j)} \leq t} \frac {d _ {j}}{r _ {j} (r _ {j} - d _ {j})}} = \ln [ - \ln \hat {S} (t) ] \mp U.
$$

Finally we invert the two endpoints:

$$
\exp \{- e ^ {\ln [ - \ln \hat {S} (t) ] \mp U} \} = \exp \{\ln \hat {S} (t) e ^ {\mp U} \} = \hat {S} (t) ^ {\exp \mp U}.
$$

Example 8.6. [Example 8.5 (Continued)]

Construct the $90\%$ log-confidence interval for $S_0(6)$.

Solution: $U = \frac{1.645}{\ln(10/77)} \sqrt{0.4495671} = -0.5403477$. The log transformed CI is

$$
\left(\left(10 / 77\right) ^ {\exp (0.5403477)}, \left(10 / 77\right) ^ {\exp (-0.5403477)}\right) = (0.030079, 0.304494).
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 389 -->

376 Chapter 8 Estimating Survival Models

## Derivation of KM Estimator (Only if you have time!)

We derive the KM estimator as the non-parametric MLE of the survival function when data are not truncated (so that every life has $x = 0$, time of death = age at death). First let us justify why the MLE is a step function that is constant between times of death. Denote the series of times at right censoring within each interval $(t_{(j)}, t_{(j+1)})$ by $s_{j1}, s_{j2}, \ldots$. The number of right censored observations are $c_{j1}, c_{j2}, \ldots$. Then the likelihood function is given by

$$
L = \left( \text{Likelihood contribution for individual who dies or censors at times } t_{(1)}, t_{(2)}, \dots . t_{(\max)} \right) \times \left( \text{Likelihood contribution at times of censoring that do not overlap with } t_{(j)}'s \right)
$$

Consider an observation with $(0, s_{j1}, 0)$. The likelihood contribution is $S_0(s_{j1})$. Recalling that there are $c_{j1}$ such right censored observations, the likelihood contribution due to right censoring at $s_{j1}$ is

$$
[S_0(s_{j1})]^{c_{j1}}.
$$

Gathering all the other right censored observations in the interval, the likelihood contribution for all individuals censored in $(t_{(j)}, t_{(j+1)})$ is

$$
\prod_{k \geq 1} \left[ S_0(s_{jk}) \right]^{c_{jk}}.
$$

No other terms would yield values of $S_0$ at $s_{jk}$ for this $j$ and $k \geq 1$. In order to maximize this expression, the MLE of $S_0(s_{j1})$ should be as large as possible. Since $S_0$ is non-increasing, we should set $\hat{S}_0(s_{j1}) = \hat{S}(t_{(j)})$ and this forces the MLE of $S_0$ to be constant in $[t_{(j)}, s_{j1})$. Similarly, the MLE of $S_0(s_{j2})$ should be as large as possible, and this implies $\hat{S}(s_{j2}) = \hat{S}(s_{j1}) = \hat{S}(t_{(j)})$. Continuing this argument, we see that the MLE of $S_0$ in $(t_{(j)}, t_{(j+1)})$ must equal $\hat{S}(t_{(j)})$.

Now that the MLE of the survival function is piecewise constant, we only need to estimate the values of $S_0(t_{(j)})$ for all $j$. Recall that there are $d_j$ deaths at $t_{(j)}$ and $c_j$ right-censoring in $[t_{(j)}, t_{(j+1)})$.

Likelihood contribution for $d_j$ deaths and $c_j$ right-censoring

$$
= [S_0(t_{(j)})]^{c_j} [S_0(t_{(j)}-) - S_0(t_{(j)})]_j^d = [S_0(t_{(j)})]^{c_j} [S_0(t_{(j-1)}) - S_0(t_{(j)})]^{d_j},
$$

$$
L = \prod_{j=1}^{\max} [S_0(t_{(j)})]^{c_j} [S_0(t_{(j-1)}) - S_0(t_{(j)})]^{d_j}, \text{ for which define } t_{(0)} = 0 \text{ so that } S_0(t_{(0)}) = 1.
$$

To this end, let us denote $p_{(j)} = S_0(t_{(j)}) / S_0(t_{(j-1)})$. Then

$$
S_0(t_{(j)}) = \prod_{i=1}^{j} p_{(i)} \text{ and } S_0(t_{(j-1)}) - S_0(t_{(j)}) = (1 - p_{(j)}) \prod_{i=1}^{j-1} p_{(i)}.
$$

Finally we have

$$
L = \prod_{j=1}^{\max} \left[ \prod_{i=1}^{j} p_{(i)} \right]^{c_j} \left[ (1 - p_{(j)}) \prod_{i=1}^{j-1} p_{(i)} \right]^{d_j} = \prod_{j=1}^{\max} p_{(j)}^{r_j - d_j} (1 - p_{(j)})^{d_j}.
$$

(The power of $p_{(j)}$ follows from $\sum_{k \geq j} c_i + \sum_{k > j} d_i = \sum_{k \geq j} (c_i + d_j) - d_j = r_j - d_j$.)

The log-likelihood function is $l = \sum_{j=1}^{\max} \left[ (r_j - d_j) \ln p_{(j)} + d_j \ln (1 - p_{(j)}) \right]$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 390 -->

8.4 The Nelson-Aalen Estimator
377

Taking partial derivative with respect to $p_{(i)}$ gives $\frac{\partial l}{\partial p_{(i)}} = \frac{r_i - d_i}{p_{(i)}} - \frac{d_i}{1 - p_{(i)}}$.

Setting this to zero and solving, we get the MLE $\hat{p}_{(i)} = \frac{r_i - d_i}{r_i}$, and hence $\hat{S}(t_{(j)}) = \prod_{i=1}^{j} \left(1 - \frac{d_i}{r_i}\right)$.

Greenwood’s formula can be obtained by using asymptotical efficiency of MLE and the delta method.

## 8.4 The Nelson-Aalen Estimator

In some applications it is useful to estimate the cumulative hazard function $H(t) = \int_0^t \mu_x \, \mathrm{d}x = -\ln S_0(t)$. Recall that $\mu_x = \frac{f_0(x)}{S_0(x)}$ and hence we have

$$
H(t) = \int_0^t \frac{f_0(x)}{S_0(x)} \, \mathrm{d}x = \int_0^t \frac{l_0 f_0(x)}{l_x} \, \mathrm{d}x = \int_0^t \frac{-\mathrm{d}(x \, d_0)}{l_x}.
$$

Under a single decrement model where surrender is not possible, the (absolute) change of $d_x$ at time $t_i$ can be approximated by its discrete version $d_i$, and $l_x$ can be approximated by $r_i$. This suggests heuristically that an unbiased estimator for $H(t)$ is given by

**The Nelson-Aalen estimator**

$$
\hat{H}(t) = \sum_{t_{(j)} \leq t} \frac{d_j}{r_j} \text{ for } t < t_{(max)}
$$

is an unbiased estimator of $H(t)$, with the estimated variance

$$
\widehat{\operatorname{Var}}[\hat{H}(t)] = \sum_{t_{(j)} \leq t} \frac{d_j (r_j - d_j)}{r_j^3}.
$$

The usual (linear) $100(1 - \alpha)\%$ CI for $H(t)$ can be constructed by using

$$
(\hat{H}(t) - z_{\alpha/2} \operatorname{SE}[\hat{H}(t)], \quad \hat{H}(t) + z_{\alpha/2} \operatorname{SE}[\hat{H}(t)]), \text{ where } \operatorname{SE}[\hat{H}(t)] = \sqrt{\widehat{\operatorname{Var}}[\hat{H}(t)]},
$$

the result of which is an application of normal approximation of $\hat{H}(t)$. Since the lower bound can be negative for small $t$, one can first consider the linear CI for $g[H(t)] = \ln H(t)$ which ranges from $-\infty$ to $\infty$ and then invert the two limits using $g^{-1}$. This results in

**Log-confidence Interval for $H(t)$ Based on the NA Estimator**

The log-transformed CI is $(\hat{H}(t) \exp(-V), \hat{H}(t) \exp(V))$ where $V = \frac{z_{\alpha/2} \operatorname{SE}[\hat{H}(t)]}{\hat{H}(t)}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 391 -->

378 Chapter 8 Estimating Survival Models

After computing the NA estimate, one can estimate the survival function by $\tilde{S}(t) = \exp[-\hat{H}(t)]$. The result would be slightly different from (actually larger than) the KM estimate because KM is unbiased for $S_0(t)$ and NA is unbiased for $H(t)$. For the resulting standard errors, we have, by the delta method,

$$
\mathrm{SE}(\tilde{S}(t)) = \tilde{S}(t)\mathrm{SE}(\hat{H}(t)) = \tilde{S}(t)\sqrt{\sum_{t(j) \leq t} \frac{d_j(r_j - d_j)}{r_j^3}}.
$$

This formula is provided in the formula sheet of the exam.

## Example 8.7.

Refer to the set up in Example 8.3. Estimate $S_0(3)$ and compute its standard error using the Nelson-Aalen estimator for cumulative hazard function. Find also a $90\%$ confidence interval for $S_0(3)$ based on the log-confidence interval for the Nelson-Aalen estimator of $H(3)$.

**Solution:** We have $\hat{H}(3) = \frac{1}{11} + \frac{3}{12} = 0.340909$ and hence $\tilde{S}(3) = e^{-0.340909} = 0.711124$ (c.f. KM estimator $15/22 = 0.681818$).

The standard error is $0.711124\sqrt{\frac{1 \times 10}{11^3} + \frac{3 \times 9}{12^3}} = 0.711124 \times 0.1521123 = 0.108171$.

The $90\%$ log-CI for $H(3)$ can be computed as follows: $V = \frac{1.645 \times 0.1521123}{0.340909} = 0.7339927$,

$$
\mathrm{CI} = (0.340909e^{-0.7339927}, 0.340909e^{0.7339927}) = (0.163632, 0.710244).
$$

The corresponding CI for $S_0(3)$ is $(e^{-0.710244}, e^{-0.163632}) = (0.49152, 0.84905).

☐

The NA estimator can be used to derive the force of mortality of a population: After obtaining the cumulative hazard function (which is stepwise increasing), one can smooth it and then numerically differentiate it to get $\mu_t$.

## 8.5 Estimation of Force of Mortality

One can use the KM and NA estimators to estimate $S_0(x)$ and compute $q_x$ from $1 - S_0(x + 1)/S_0(x)$. This, however, is usually time-consuming. Moreover, since only $S_0(x)$ at integer values of $x$ are finally used to compute $q_x$, a lot of efforts are wasted. Against this background, we introduce the exact exposure to estimate $q_x$ and $\mu_x$ directly without relying on $S_0(x)$.

### Exact Exposure

Assumption: The force of mortality over each year of age is constant. The parameters of the survival models are $\mu_0, \mu_1, \mu_2, \ldots$ where $\mu_x$ is the constant force of mortality over age $x$.

We can estimate $\mu_x$ (and the associated standard error using the observed information matrix) by maximum likelihood estimation. We first present the result and we will give the proof afterwards.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 392 -->

8.5 Estimation of Force of Mortality
379

Let $d_x$ be the total number of deaths over the age interval of $(x, x + 1]$ for a fixed $x$. If a death occurs at exact 35, then it would count towards $d_{34}$. (This is slightly different from the definition of $d_x$ in Chapter 2.) For individual $i$ in the sample, let $t_i$ be the "exposure" (also called "waiting time" in the textbook) over $(x, x + 1)$. For example, a life A is observed from age 70.4 to 75.3, and a life B is observed from age 72.1 to 72.6. Then we have the following series of exposures:

|  Age x | 70 | 71 | 72 | 73 | 74 | 75  |
| --- | --- | --- | --- | --- | --- | --- |
|  Exposure of A | 0.6 | 1 | 1 | 1 | 1 | 0.3  |
|  Exposure of B | 0 | 0 | 0.5 | 0 | 0 | 0  |

The total waiting time $w_x$ is the sum of all individual exposures over $(x, x + 1)$. It is also denoted by $E_x^c$, which is traditionally called the *central exposed to risk*.

**Exact Exposure**

The MLE of $\mu_x$ is $\hat{\mu}_x = \frac{d_x}{w_x}$, with standard error $\frac{\sqrt{d_x}}{w_x}$.

The MLE of $q_x$ is $\hat{q}_x = 1 - \exp(-\hat{\mu}_x)$, with standard error $\mathrm{SE}(\hat{q}_x) \approx (1 - \hat{q}_x) \frac{\sqrt{d_x}}{w_x}$.

**Example 8.8.**

For a particular multinational company, every employee would only retire or quit the company at ages $y$ and $y + 0.5$ for $y = 30, 31, 32, \ldots$.

A department of the company is estimating $q_{65}$ for its employees. It is observed that there are 17 such employees at age 65 exact. The following are their experiences:

Employees 1, 2, ..., 8: live to age 66 and continue to work beyond that

Employees 9, 10, 11: retire at age 65.5

Employee 12: die at age 65.2

Employee 13: die at age 65.4

Employees 14, 15, 16, 17: retire at age 66

Estimate $q_{65}$ based on exact exposure and compute the standard error of the resulting estimate.

**Solution:** Each of the employees numbered 1, 2, ..., 8, 14, 15, 16, 17 contributes to 1 year of exposure.

Employee 9, 10 and 11 contributes to an exposure of 0.5 each.

Employee 12 and employer 13 contribute to an exposure of 0.2 and 0.4.

So, $w_{65} = (8 + 4) \times 1 + 3 \times 0.5 + 0.2 + 0.4 = 14.1$. Also, $d_{65} = 2$.

Then $\hat{q}_{65} = 1 - e^{-2/14.1} = 0.13224$, and the standard error is $(1 - 0.13224) \times \frac{\sqrt{2}}{14.1} = 0.08704$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 393 -->

380
Chapter 8 Estimating Survival Models

## Derivation of Results on Exact Exposure for $\mu_x$ and $q_x$

Under the constant force assumption, the likelihood contribution of the $i$th individual for $\mu_x$ is $\mu_x^{\delta_i} e^{-\mu_x t_i}$.

The likelihood during $(x, x + 1)$ is $L(\mu_x) = \prod_l \mu_x^{\delta_i} e^{-\mu_x t_i} = \prod_l \mu_x^{\delta_i} \prod_l e^{-\mu_x t_i} = \mu_x^{d_x} e^{-\mu_x w_x}$.

The log-likelihood is $l(\mu_x) = \ln L(\mu_x) = d_x \ln \mu_x - \mu_x w_x$, with $l'(\mu_x) = \frac{d_x}{\mu_x} - w_x$.

Setting $l'(\mu_x)$ to 0, we obtain the MLE $\hat{\mu}_x = \frac{d_x}{w_x}$. Further differentiation gives $l''(\mu_x) = -\frac{d_x}{\mu_x^2}$, and hence

$$
\widehat{\operatorname{Var}}(\hat{\mu}_x) \approx - \left(- \frac {\hat {\mu} _ {x} ^ {2}}{d _ {x}}\right) = \frac {d _ {x} ^ {2} / w _ {x} ^ {2}}{d _ {x}} = \frac {d _ {x}}{w _ {x} ^ {2}}.
$$

Since $q_{x} = 1 - e^{-\mu x}$, by the invariance property of MLE, the MLE of $q_{x}$ is $\hat{q}_{x} = 1 - e^{-\hat{\mu}_{x}}$. Finally, consider the transformation $g(\mu) = 1 - e^{-\mu}$. Since $g'(\mu) = e^{-\mu}$, by the delta method,

$$
\widehat {\operatorname {Var}} (\hat {q} _ {x}) \approx e ^ {- 2 \hat {\mu} _ {x}} \times \frac {d _ {x} ^ {2}}{w _ {x}} = (1 - \hat {q} _ {x}) ^ {2} \frac {d _ {x}}{w _ {x} ^ {2}}.
$$

## Actuarial Estimate

The actuarial estimate of $q_{x}$ is $\tilde{q}_{x} = \frac{d_{x}}{E_{x}}$, in which $E_{x}$ is the *initial* exposed to risk, and can be estimated by $E_{x}^{c} + \frac{d_{x}}{2}$ under a fractional age assumption known as the Balducci assumption. Since this assumption is not covered in the FAM-L syllabus, the textbook uses an alternative argument to justify this. Under UDD, it is easy to show that $q_{x} = \frac{\mu_{x+0.5}}{1 + 0.5\mu_{x+0.5}}$. The result drops out upon the substitution of $\hat{\mu}_{x+0.5} = \hat{\mu}_{x} = \frac{d_{x}}{E_{x}^{c}}$ (which is based on the constant force assumption and not consistent with UDD).

### Example 8.9.

For a particular multinational company, every employee would only retire or quit the company at ages $y$ and $y + 0.5$ for $y = 30, 31, 32, \ldots$.

A department of the company is estimating $q_{40}$ for its employees. It is observed that there are 251 employees who work for the department at some part of their live over the interval (40, 41]. The following are their experiences:

- Employees 1, 2, ..., 242: working at age 40 and continue to work beyond age 41
- Employee 243: employed at age 40.2 and continued to work beyond age 41
- Employee 244: employed at age 40.5 and continued to work beyond age 41
- Employees 245 and 246: working at age 40 and quit at age 40.5
- Employees 247 and 248: working at age 40 and quit at age 41
- Employee 249: employed at age 40.3 and quitted at age 41
- Employee 250: working at age 40 and died at age 40.7
- Employee 251: employed at age 40.4 and died at age 40.75

Calculate the actuarial estimate of $q_{40}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 394 -->

8.5 Estimation of Force of Mortality
381

**Solution:** The total exposure is $w_{40} = 242 + 0.8 + 0.5 + 0.5 \times 2 + 1 \times 2 + 0.7 + 0.7 + 0.375 = 248.075$.

Also, $d_{40} = 2$. This gives $\hat{q}_{40} = \frac{2}{248.075 + 2/2} = 0.0080297$.

☐

The estimate based on exact exposure is $\hat{q}_{40} = 1 - e^{-2/248.075} = 0.008029667$. So the two methods give nearly identical results.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 395 -->

382 Chapter 8 Estimating Survival Models

# 8.6 Exercise 8

1. ☐ (2005 May Exam C #26 modified) You are given the following information regarding time of death for 100 batteries:

|  Time to fail | Number of failure  |
| --- | --- |
|  0 – 1,000 | 16  |
|  1,000 – 3,000 | 22  |
|  3,000 – 5,000 | 25  |
|  5,000 – 10,000 | 18  |
|  10,000 – 25,000 | 10  |
|  25,000 – 50,000 | 5  |
|  50,000 – 100,000 | 3  |
|  over 100,000 | 1  |

Use the ogive empirical survival function to estimate the probability that a randomly chosen battery fails between 2,000 and 6,000.

(A) 0.36
(B) 0.40
(C) 0.45
(D) 0.47
(E) 0.50

2. ☐ (2005 Nov Exam C #33 modified) For 500 widgets, you are given the following distribution:

|  Time to fail | Number of failure  |
| --- | --- |
|  [0, 500) | 200  |
|  [500, 1,000) | 110  |
|  [1,000, 2,000) | x  |
|  [2,000, 5,000) | y  |
|  [5,000, 10,000) | ?  |
|  [10,000, 25,000) | ?  |
|  [25,000, ∞) | ?  |

You are also given the following values taken from the ogive empirical survival function:

$$
\hat{S}(1500) = 0.311, \hat{S}(3500) = 0.161
$$

Determine $y$.

(A) Less than 65
(B) At least 65, but less than 70
(C) At least 70, but less than 75
(D) At least 75, but less than 80
(E) At least 80

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 396 -->

8.6 Exercise 8
383

3. ☐ (Exam LTAM Sample LM.5) In a study of workplace retention for a large employer, the following grouped data were collected from 1000 new entrants.

|  Time to exit | Number of employees  |
| --- | --- |
|  0 – 5 years | 28  |
|  5 – 10 years | 19  |
|  10 – 20 years | 15  |
|  20 – 30 years | 30  |
|  Over 30 years | 8  |

Calculate the probability that an employee exits within the first 12 years, using the ogive empirical distribution function.

(A) 0.49
(B) 0.50
(C) 0.51
(D) 0.52
(E) 0.53

4. ☐ (Exam LTAM Sample LM.2) In a study of 1,000 people with a particular illness, 200 died within one year of diagnosis.

Calculate a 95% (linear) confidence interval for the one-year empirical survival function.

(A) (0.745, 0.855)
(B) (0.755, 0.845)
(C) (0.765, 0.835)
(D) (0.775, 0.825)
(E) (0.785, 0.815)

5. ☐ Consider a data set with $n$ data points that are possibly left truncated and right censored. The $i$th point has representation $(x_i, t_i, \delta_i)$.

If the underlying population is exponential, find the MLE of the constant force of mortality $\mu$. Estimate the mean of the population and also compute its standard error using delta method.

6. ☐ (Exam LTAM Sample LM.1) An employer is modelling time to retirement of workers using the Kaplan-Meier estimator. You are given the following information.

(i) There are 1000 workers in force at time 0.
(ii) At time 10, there are 600 workers remaining.
(iii) The Kaplan-Meier estimate of the survival function for retirement at time 10 is 0.8.
(iv) The next retirement after time 10 occurred at time 12, when 100 workers retired.
(v) During the period from time 10 to time 12, a total of 200 workers dropped out for various other reasons.

Calculate the Kaplan-Meier estimate of the survival function at time 12.

(A) 0.40
(B) 0.45
(C) 0.50
(D) 0.55
(E) 0.60

© ACTEX Learning
FAM-L Studv Manual 2022



<!-- page 397 -->

384 Chapter 8 Estimating Survival Models

7. ☑ Initially, 600 lives, each aged 20, were included in a mortality study. You are given the following information about the participants at the first five death times:

|  j | t_{(j)} | Number of deaths at t_{(j)} | Exits in (t_{(j)+1}+1)  |
| --- | --- | --- | --- |
|  0 | 0 | 0 | 4  |
|  1 | 12 | 1 | 10  |
|  2 | 21.5 | 1 | 35  |
|  3 | 33.5 | 1 | 0  |
|  4 | 39 | 2 | 0  |
|  5 | 43 | 1 | 0  |

Using the Kaplan-Meier estimator, estimate the survival probability $43P_{20}$.

8. ☑ (2002 Nov Exam M #25 slightly modified) The lifetimes on a sample of ten policies are:

$$
2 \quad 3 \quad 3 \quad 5 \quad 5^+ \quad 6 \quad 7 \quad 7^+ \quad 9 \quad 10^+
$$

(+ indicates that the lifetime is right-censored)

Using the Kaplan-Meier estimator, calculate the probability that the lifetime on a policy exceeds 8.

(A) 0.20
(B) 0.25
(C) 0.30
(D) 0.36
(E) 0.40

9. ☑ (a) Estimate the variance of the estimate in the previous question.
(b) Estimate $S_0(12)$ using exponential correction.

10. ☑ (2007 May Exam C #38 modified) You are given:

(i) All members of a mortality study are observed from birth. Some leave the study by means other than death.
(ii) $d_3 = 1, d_4 = 3$
(iii) The following Kaplan-Meier product-limit estimates were obtained:

$$
\hat{S}(t_{(3)}) = 0.65, \hat{S}(t_{(4)}) = 0.50, \hat{S}(t_{(5)}) = 0.25
$$

(iv) Between times $t_{(4)}$ and $t_{(5)}$, six observations were censored.
(v) Assume no observations were censored at the times of deaths.

Determine $d_5$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 398 -->

8.6 Exercise 8
385

11. ☐ (2000 May Exam 3 #38) A mortality study is conducted on 50 lives observed from time zero. You are given:

(i)

|  Time t | Number of deaths | Number censored  |
| --- | --- | --- |
|  15 | 2 | 0  |
|  17 | 0 | 3  |
|  25 | 4 | 0  |
|  30 | 0 | c_{30}  |
|  32 | 8 | 0  |
|  40 | 2 | 0  |

(ii) $\hat{S}(35)$ is the Kaplan-Meier estimate of $S(35)$
(iii) $\hat{V}[\hat{S}(35)]$ is the estimate of the variance of $\hat{S}(35)$ using Greenwood's formula.
(iv) $\frac{\hat{V}[\hat{S}(35)]}{[\hat{S}(35)]^2} = 0.011467$

Determine $c_{30}$, the number censored at time 30.

(A) 3
(B) 6
(C) 7
(D) 8
(E) 11

12. ☐ (Exam LTAM Sample LM.4 modified) You are given the following data based on 60 observations that are possibly right censored but not left truncated:

|  i | t_{(i)} | d_{i} | number of right censored observations in [t_{(j)}, t_{(j+1)})  |
| --- | --- | --- | --- |
|  0 | 0 | - | 0  |
|  1 | 5 | 5 | 7  |
|  2 | 8 | 6 | 7  |
|  3 | 13 | 7 | 7  |
|  4 | 16 | 6 | 5  |
|  5 | 21 | 6 | 4  |

Calculate the upper limit of the $80\%$ confidence interval for $S(21)$ using the Kaplan-Meier estimate and Greenwood's approximation.

(A) 0.249
(B) 0.283
(C) 0.311
(D) 0.335
(E) 0.351

13. ☐ Find the $100(1 - \alpha)\%$ linear confidence interval for $\ln H(t)$ using the Nelson-Aalen estimator. Hence, derive the log-confidence interval for $H(t)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 399 -->

386 Chapter 8 Estimating Survival Models

14. ☑ The following is a sample of 10 lifetimes

$$
4 \quad 4 \quad 5^{+} \quad 5^{+} \quad 5^{+} \quad 8 \quad 10^{+} \quad 10^{+} \quad 12 \quad 15
$$

where $+$ indicates that a lifetime is right-censored.

Determine the Nelson-Aalen estimate of $H(11)$ and compute its estimated variance. Hence, determine the Nelson-Aalen estimate of $S_0(11)$ and also compute the standard error of the estimate.

Compare the two values with the estimates computed based on the Kaplan-Meier estimator and Greenwood’s approximation of variance.

15. ☑ (Exam LTAM Sample LM.3) A cohort of 100 newborns is observed from birth. During the first year, 10 drop out of the study and one dies at time 1. Nine more drop out during the next six months, then, at time 1.5, three deaths occur.

Compute the Nelson-Aalen estimator of the survival function, $S_0(1.5)$.

(A) 0.950
(B) 0.951
(C) 0.952
(D) 0.953
(E) 0.954

16. ☑ Prove that the Nelson-Aalen estimate of the survival function never under-estimates the population survival function.

17. ☑ (2001 Nov Exam 3 #37) A survival study gave (1.63, 2.55) as the 95% linear confidence interval for the cumulative hazard function $H(t_0)$.

Calculate the 95% log-confidence interval for $H(t_0)$.

(A) (0.49, 0.94)
(B) (0.84, 3.34)
(C) (1.58, 2.60)
(D) (1.68, 2.50)
(E) (1.68, 2.60)

18. ☑ Consider the following dataset:

|  i | x_{i} | x_{i} + t_{i} | δ_{i}  |
| --- | --- | --- | --- |
|  1 | 0 | 2 | 0  |
|  2 | 0 | 3 | 0  |
|  3 | 0 | 4 | 1  |
|  4 | 1 | 2 | 1  |
|  5 | 1 | 3 | 1  |
|  6 | 1 | 3 | 0  |
|  7 | 2 | 3 | 1  |
|  8 | 2 | 4 | 0  |
|  9 | 2 | 4 | 1  |

Using Nelson-Aalen estimator, estimate the cumulative hazard function at time 4.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 400 -->

8.6 Exercise 8
387

19. ☑ A mortality study is conducted on 12 individuals of age $x$ initially. You are given:

(i) In addition to the 12 individuals of age $x$, one individual apiece enters the study at ages $x + 0.4$, $x + 0.8$ and $x + 1.0$.

(ii) One individual leaves the study alive at age $x + 1.2$.

(iii) One individual leaves the study alive at age $x + 1.4$.

(iv) One death apiece occurs at ages $x + 0.3$, $x + 1.3$, and $x + 1.6$.

(v) Two deaths occur at age $x + 0.5$.

The duration of the study is 2 years.

(a) Estimate the probability that a life age $x$ would survive 2 years using

(i) Kaplan-Meier estimator;

(ii) Nelson-Aalen estimator.

(b) Compute the standard error for the estimate in (a)(ii).

(c) Construct a 90% log-confidence interval for the estimate in (a)(i).

20. ☑ (Exam LTAM Sample WA.24) As part of a mortality study, ten newborns were observed until each either died or withdrew from the study. The table below shows the age at death or withdrawal of each individual.

|  Individual | Age at death | Age at Withdrawal  |
| --- | --- | --- |
|  1 | 12 |   |
|  2 | 35 |   |
|  3 |  | 55  |
|  4 | 59 |   |
|  5 |  | 61  |
|  6 |  | 66  |
|  7 | 73 |   |
|  8 | 73 |   |
|  9 | 80 |   |
|  10 |  | 90  |

(a) Show that the Kaplan-Meier estimate of $S_0(80)$ is 0.2 to the nearest 0.1. You should calculate the value to the nearest 0.001.

(b) (i) Construct an approximate 95% linear confidence interval for the Kaplan-Meier estimate of $S(80)$, using a normal approximation and Greenwood’s approximation to the variance of this estimator.

(ii) Construct an approximate 95% log-confidence interval for the Kaplan-Meier estimate of $S(80)$.

(iii) Explain briefly why the log-confidence interval is a better estimate in this case.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 401 -->

388 Chapter 8 Estimating Survival Models

(c) Let $\hat{S}(y)$ denote the Kaplan-Meier estimate of $S(y)$ for $y \geq 80$, using Brown, Hollander and Korwar’s tail correction, and let $\hat{S}^*(y)$ denote the Kaplan-Meier estimate of $S_0(y)$ for $y \geq 80$ using Efron’s tail correction (so that the limiting age of the population is 90).

Sketch a graph of $\hat{S}(y) - \hat{S}^*(y)$ for $y \geq 80$. Clearly label the axes and show all key values.

$$
[3 + 4 + 2 = 9 \text{ points}]
$$

21. (Exam C Sample 303) An actuary observed a sample of 1000 policyholders during the interval from age 30 to age 31 and found that 98 of them died in this age interval. Based on the assumption of constant hazard rate in this age interval, the actuary obtained a maximum likelihood estimate of 0.100 for the conditional probability that a policyholder alive at age 30 dies before age 31.

Calculate the estimate of the variance of this maximum likelihood estimator.

(A) 0.000079
(B) 0.000083
(C) 0.000086
(D) 0.000092
(E) 0.000097

22. A pension plan assigns every employee an integral age on their date of hire. Because of the nature of the employee contracts, employees can only quit their job on annual anniversaries of being hired or six months after an anniversary. They can die at any age.

Using assigned ages, a mortality study observed employees from age 45 to age 46. They were 5760 who began at age 45. Of them, 30 died between ages 45 and 45.5 at an average age of 45.21, 101 quit at age 45.5, 39 died between ages 45.5 and 46 at an average age of 45.83, and the remaining 5590 were alive and employed at age 46.

Using both exact exposure and actuarial estimate, estimate $q_{45}$. Calculate also the standard error of the estimate based on exact exposure.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 402 -->

8.7 Solutions to Exercise 8
389

# 8.7 Solutions to Exercise 8

1. Construct the cumulative frequency as follows:

|  Time to fail | Number of failure  |
| --- | --- |
|  0 - 1,000 | 16  |
|  ≤ 3,000 | 16 + 22 = 38  |
|  ≤ 5,000 | 38 + 25 = 63  |
|  ≤ 10,000 | 63 + 18 = 81  |

We have $\hat{S}(1000) = 1 - 0.16 = 0.84$, $\hat{S}(3000) = 1 - 0.38 = 0.62$, and hence

$$
\hat{S}(2000) = 0.5(0.84 + 0.62) = 0.73.
$$

Also, $\hat{S}(5000) = 1 - 0.63 = 0.37$, $\hat{S}(10000) = 1 - 0.81 = 0.19$, and hence

$$
\hat{S}(6000) = 0.8 \times 0.37 + 0.2 \times 0.19 = 0.334.
$$

The required probability is $0.73 - 0.334 = 0.396$. Hence the correct answer is (B).

2. Instead of working on the empirical survival function, let us use the empirical distribution. Let $F_{500}(x) = \#(x_i \leq x)/500 = 1 - \hat{S}(x)$.

|  Time to fail | Number of failure  |
| --- | --- |
|  [0, 500) | 200  |
|  < 1,000 | 310  |
|  < 2,000 | 310 + x  |
|  < 5,000 | 310 + x + y  |

We have $F_{500}(1000) = 310/500 = 0.62$, $F_{500}(2000) = (310 + x)/500 = 0.62 + 0.002x$, and hence

$$
F_{500}(1500) = 0.5(0.62 + 0.62 + 0.002x) = 0.62 + 0.001x.
$$

Setting the above to $1 - 0.311 = 0.689$, we get $x = 69$.

Also $F_{500}(3500) = (310 + x + y)/500 = 0.62 + 0.002x + 0.002y$, and hence

$$
\begin{array}{l}
F_{500}(3500) = \frac{5000 - 3500}{3000}(0.62 + 0.002x) + \frac{3500 - 2000}{3000}(0.62 + 0.002x + 0.002y) \\
= 0.62 + 0.002x + 0.001y = 0.758 + 0.001y
\end{array}
$$

Since $0.758 + 0.001y = 1 - 0.161 = 0.839$, we get $y = 81$. Hence the correct answer is (E).

3. We have $\hat{F}(10) = (28 + 19)/100 = 0.47$, $\hat{F}(20) = (47 + 15)/100 = 0.62$.

By linear interpolation, $\hat{F}(12) = 0.8 \times 0.47 + 0.2 \times 0.62 = 0.50$.

Hence the correct answer is (B).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 403 -->

390
Chapter 8 Estimating Survival Models

4. Because there is no censoring, the number of survivors after 1 year, $L_1$, is exactly binomial distributed with parameters 1000 and $p_1$. The estimator is $L_1 / 1000$. The point estimate of $L_1$ is 800. So the estimate of $S_0(1)$ is $1 - 200 / 1000 = 0.8$.

The variance of the estimate is $\mathrm{Var}\left(\frac{L_1}{1000}\right) = \frac{\mathrm{Var}(L_1)}{1000^2} = \frac{1000p_1(1 - p_1)}{1000^2} = \frac{p_1(1 - p_1)}{1000}$.

So the variance estimate is $\frac{0.8 \times (1 - 0.8)}{1000} = 0.00016$.

The correct answer is (D).

5. The likelihood contribution of the $i$th data point is $\mu_{x_i + t_i t_i}^{\delta_i} p_{x_i} = \mu^{\delta_i} e^{-\mu t_i}$, independent of $x_i$. The likelihood function is

$$
L (\mu) = \prod_{1}^{n} \mu^{\delta_i} e^{-\mu t_i} = \prod_{1}^{n} \mu^{\delta_i} \prod_{1}^{n} e^{-\mu t_i} = \mu^d e^{-\mu w},
$$

where $d$ is the total number of deaths and $w$ is the total time of observation. Then

$$
l (\mu) = d \ln \mu - \mu w,
$$

with $l'(\mu) = d / \mu - w$. Setting this to 0 and solving, we get the MLE

$$
\mu_{\mathrm{MLE}} = d / w.
$$

Then $l''(\mu) = -d / \mu^2$. This means the observed information is $-\left[-\frac{d}{(d / w)^2}\right] = \frac{w^2}{d}$.

The estimated variance of $\mu_{\mathrm{MLE}}$ is $d / w^2$.

Since the mean of the population is $1 / \mu$, and for $\mathrm{g}(\mu) = 1 / \mu$, $\mathrm{g}'(\mu) = -1 / \mu^2$, the required standard error is

$$
\frac{1}{(d / w)^2} \frac{\sqrt{d}}{w} = \frac{w}{d^{3/2}}.
$$

6. The number at risk at time 12 is $600 - 200 = 400$. The number of retirement at time 12 is $100$. $\hat{S}(12) = \hat{S}(10) \times \left(1 - \frac{100}{400}\right) = 0.8 \times 0.75 = 0.6$.

7. We use Kaplan-Meier estimator to estimate the conditional survival distribution $S_{20}(t)$. We have $r_{i+1} = r_i - d_i - c_i$.

|  t(j) | dj | ci | rj | $\hat{S}(t), t_{(j)} \leq t < t_{(j+1)}$  |
| --- | --- | --- | --- | --- |
|  0 | 0 | 4 | 600 | 1  |
|  21.5 | 1 | 10 | $600 - 4 = 596$ | $1 - 1/596 = 0.998322$  |
|  11.5 | 1 | 35 | $596 - 1 - 19 = 585$ | $0.998322(1 - 1/585) = 0.996616$  |
|  33.5 | 1 | 0 | $585 - 1 - 35 = 549$ | $0.996616(1 - 1/549) = 0.9948$  |
|  39 | 2 | 0 | $549 - 1 = 548$ | $0.9948(1 - 2/548) = 0.99117$  |
|  43 | 1 | 0 | $548 - 2 = 546$ | $0.99117(1 - 1/546) = 0.989354$  |

So the estimate is 0.989354.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 404 -->

8.7 Solutions to Exercise 8
391

8. We have

|  t(i) | di | ri  |
| --- | --- | --- |
|  2 | 1 | 10  |
|  3 | 2 | 9  |
|  5 | 1 | 7  |
|  6 | 1 | 5  |
|  7 | 1 | 4  |
|  9 | 1 | 2  |

$\hat{S}(8) = \hat{S}(7)$ because the Kaplan-Meier estimator is constant between 7 and 9.

$\hat{S}(7) = \left(1 - \frac{1}{10}\right)\left(1 - \frac{2}{9}\right)\left(1 - \frac{1}{7}\right)\left(1 - \frac{1}{5}\right)\left(1 - \frac{1}{4}\right) = 0.36$. Hence the correct answer is (D).

9. (a) $\sum_{t_{(i)}\leq 7}\frac{d_i}{r_i(r_i - d_i)} = \frac{1}{10\times 9} +\frac{2}{9\times 7} +\frac{1}{7\times 6} +\frac{1}{5\times 4} +\frac{1}{4\times 3} = 0.2$. So the estimated variance is $0.36^{2}\times 0.2 = 0.2592$.

(b) 10 is the greatest right-censored time point.

$$
\hat {S} (1 0) = \hat {S} (9) = 0. 3 6 \times \left(1 - \frac {1}{2}\right) = 0. 1 8, \hat {S} (1 2) = \hat {S} (1 0) ^ {1 2 / 1 0} = 0. 1 8 ^ {1 2 / 1 0} = 0. 1 2 7 7 4.
$$

10. We know that $\hat{S}(t_{(4)}) = \hat{S}(t_{(3)})\left(1 - \frac{d_4}{r_4}\right)$ and hence $0.5 = 0.65\left(1 - \frac{3}{r_4}\right)$. This gives $r_4 = 13$.

We also know that

$r_5 = r_4 -$ (those who dies at $t_4$ + those who exit the study during $t_4$ and $t_5$) = 13 - 6 - 3 = 4

Then by $\hat{S}(t_{(5)}) = \hat{S}(t_{(4)})\left(1 - \frac{d_5}{r_5}\right), \quad 0.25 = 0.5 \times \left(1 - \frac{d_5}{4}\right) \Rightarrow d_5 = 2.$

11. From statement (iv), we know that

$$
\begin{array}{l}
\sum_{t_{(i)}\leq 35}\frac{d_{i}}{r_{i}(r_{i} - d_{i})} = \frac{2}{50\times 48} +\frac{4}{45\times 41} +\frac{8}{(41 - c_{30})(41 - c_{30} - 8)} = 0.011467. \\
(41 - c_{30})(33 - c_{30}) = 944.9959 \\
\end{array}
$$

On solving the quadratic equation $c_{30}^2 - 74c_{30} + 408.0041 = 0$, we get $c_{30} = 68$ or 6. Since $c_{30} \leq 41$, we get $c_{30} = 6$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 405 -->

392 Chapter 8 Estimating Survival Models

12. We start with $r_1 = 60 - 0 = 60$.

$r_2 = 60 - 5 - 7 = 48$. (Take out the 7 censored observations in [5, 8) and 5 deaths at time 5.) $r_3 = 48 - 6 - 7 = 35$, $r_4 = 35 - 7 - 7 = 21$, $r_5 = 21 - 6 - 5 = 10$.

$$
S_{60}(21) = \left(1 - \frac{5}{60}\right) \left(1 - \frac{6}{48}\right) \left(1 - \frac{7}{35}\right) \left(1 - \frac{6}{21}\right) \left(1 - \frac{6}{10}\right) = \frac{11}{60}.
$$

The standard error of the estimate is, by Greenwood's formula,

$$
\frac{11}{60} \sqrt{ \frac{5}{60 \times 55} + \frac{6}{48 \times 42} + \frac{7}{35 \times 28} + \frac{6}{21 \times 15} + \frac{6}{10 \times 4} } = 0.077929.
$$

The $90^{\text{th}}$ percentile of $\mathbf{N}(0,1)$ is 1.282. So the upper limit, based on a linear approximation, is $\frac{11}{60} + 1.282 \times 0.077929 = 0.283238$.

13. Consider $\mathbf{g}(h) = \ln h$ with $\mathbf{g}'(h) = 1/h$. By delta method, $\widehat{\mathrm{Var}}\ln[\hat{H}(t)] \approx \frac{1}{\hat{H}^2(t)}\widehat{\mathrm{Var}}[\hat{H}(t)]$.

This means that the linear CI of $\ln H(t)$ is

$$
\ln \hat{H}(t) \pm \frac{z_{\alpha/2}}{\hat{H}(t)} \mathrm{SE}[\hat{H}(t)] = \ln \hat{H}(t) \pm V,
$$

where $V$ is as defined in the main text.

The log-transformed CI of $H(t)$ is $\exp\{\ln \hat{H}(t) \pm V\} = \hat{H}(t)e^{\pm V}$.

14. This is a sample with no left truncation. We have

|  $t_{(i)}$ | $d_i$ | $r_i$  |
| --- | --- | --- |
|  4 | 2 | 10  |
|  8 | 1 | 5  |
|  12 | 1 | 2  |
|  15 | 1 | 1  |

$\hat{H}(11) = \hat{H}(8) = \frac{2}{10} + \frac{1}{5} = 0.4$. The estimated variance is $\frac{2(10 - 2)}{10^3} + \frac{1(5 - 1)}{5^3} = 0.048$.

The Nelson-Aalen estimate of $S_0(11)$ is $\hat{S}(11) = e^{-0.4} = 0.67032$.

The estimated standard error is $0.67032 \times 0.048^{0.5} = 0.14686$.

The Kaplan-Meier estimator is $\hat{S}(8) = (1 - 2/10) \times (1 - 1/5) = 0.64$.

The estimated standard error is $0.64 \sqrt{ \frac{2}{10 \times 8} + \frac{1}{5 \times 4} } = 0.175271$.

15. The number at risk at time 1 is $100 - 10 = 90$.

The number at risk at time 1.5 is $90 - 1 - 9 = 80$.

So $\hat{H}(1.5) = \frac{1}{90} + \frac{3}{80} = 0.048611$. Using $S(t) = e^{-H(t)}$, the required estimate is $e^{-0.048611} = 0.952551$. The correct answer is (D).

© ACTEX Learning

FAM-L Study manual 2022



<!-- page 406 -->

8.7 Solutions to Exercise 8
393

16. We note that the Nelson-Aalen estimator is an unbiased estimator of the population cumulative hazard function $H(t)$ and hence $\operatorname{E}[\hat{H}(t)] = H(t)$ for any $t$. Consider the Nelson-Aalen estimator of the survival function $\tilde{S}(t) = e^{-\hat{H}(t)}$.

Jenson's inequality says that for any convex function $f$ and any random variable $X$,

$$
\operatorname{E}[f(X)] \geq f[\operatorname{E}(X)].
$$

The transformation $f(x) = e^{-x}$ has $f'(x) = -e^{-x}$ and $f''(x) = e^{-x} > 0$, so that $f$ is convex. Letting $X = \hat{H}(t)$, we have

$$
\operatorname{E}[e^{-\hat{H}(t)}] \geq \exp\{-\operatorname{E}[\hat{H}(t)]\}
$$

$$
\operatorname{E}[\tilde{S}(t)] \geq \exp[-H(t)] = S_0(t)
$$

This means that the Nelson-Aalen estimator either over-estimates or equals the true survival function.

17. Based on the linear CI, we have

$$
\hat{H}(t_0) = \frac{1.63 + 2.55}{2} = 2.09, \text{ and } \operatorname{SE}[\hat{H}(t_0)] = \frac{2.55 - 2.09}{1.96} = 0.2347.
$$

For the log-confidence interval, we have $U = \frac{1.96 \times 0.2347}{2.09} = 0.2201$,

and the CI is $(2.09e^{-0.2201}, 2.09e^{0.2201}) = (1.677, 2.605)$. So the correct answer is (E).

18. The 9 data is of the form

|  t(i) | r_i | d_i  |
| --- | --- | --- |
|  2 | 6 | 1  |
|  3 | 7 | 2  |
|  4 | 3 | 2  |

$$
\hat{H}(4) = \frac{1}{6} + \frac{2}{7} + \frac{2}{3} = 1.1190
$$

19. The 12 data is of the form

|  t(i) | r_i | d_i  |
| --- | --- | --- |
|  0.3 | 12 | 1  |
|  0.5 | 12 - 1 + 1 = 12 | 2  |
|  1.3 | 12 - 2 + 2 - 1 = 11 | 1  |
|  1.6 | 11 - 1 - 1 = 9 | 1  |

(a) $\hat{S}(2) = \frac{11}{12} \times \frac{10}{12} \times \frac{10}{11} \times \frac{8}{9} = \frac{50}{81} = 0.617284$

$$
\hat{H}(2) = \frac{1}{12} + \frac{2}{12} + \frac{1}{11} + \frac{1}{9} = 0.4520202, \text{ and the estimate is } e^{-0.4520202} = 0.636341
$$

(b) $\operatorname{SE}[\hat{H}(2)] = \sqrt{\frac{1 \times 11}{12^3} + \frac{2 \times 10}{12^3} + \frac{1 \times 10}{11^3} + \frac{1 \times 8}{9^3}} = 0.19086$, hence the standard error of the probability estimate is $0.636341 \times 0.19086 = 0.121452$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 407 -->

394 Chapter 8 Estimating Survival Models

(c) $\widehat{\mathrm{Var}}[\hat{S}(2)]=0.617284^2 \times \left(\frac{1}{12 \times 11}+\frac{2}{12 \times 10}+\frac{1}{11 \times 10}+\frac{1}{9 \times 8}\right)=0.01799353$

$$
U = 1.645 \times 0.01799353^{1/2} / 0.617284 / \ln 0.617284 = -0.740983
$$

The CI is $(0.617284^{\exp(0.740983)}, 0.617284^{\exp(-0.740983)}) = (0.363445, 0.794576)$.

20. (a) We have

|  t_{(i)} | r_{i} | d_{i}  |
| --- | --- | --- |
|  12 | 10 | 1  |
|  35 | 9 | 1  |
|  59 | 7 | 1  |
|  73 | 4 | 2  |
|  80 | 2 | 1  |

$$
\hat{S}(80) = \frac{9}{10} \times \frac{8}{9} \times \frac{6}{7} \times \frac{2}{4} \times \frac{1}{2} = \frac{6}{35}
$$

which is approximately 0.1714.

(b) The standard error is $\frac{6}{35} \sqrt{\frac{1}{10 \times 9} + \frac{1}{9 \times 8} + \frac{1}{7 \times 6} + \frac{2}{4 \times 2} + \frac{1}{2 \times 1}} = 0.153216$.

The linear 95% CI is $0.1714 \pm 1.96 \times 0.153216 = (-0.1289, 0.4717)$.

$$
U = \frac{1.96 \times 0.153216}{0.1714 \ln 0.1714} = -0.9933
$$

The 95% log-CI is $0.1714^{\exp(\pm0.9933)} = (0.0085, 0.5204)$.

The linear CI gives a lower bound that is below 0. The log-CI is, however, guaranteed to generate CI that is in $(0, 1)$.

(c) Both methods give the same estimate 6/35 for $80 \leq y < 90$. So there is no difference in this range. The graph in this range is 0.

For $y \geq 90$, under exponential correction, $\hat{S}(y) = \left(\frac{6}{35}\right)^{y/90}$.

Under Efron’s tail correction, $\hat{S}^*(y) = 0$. So the graph for $y \geq 90$ is an exponential decaying curve $e^{-0.019595y}$ that starts at 6/35 at $t = 90$.

21. The constant hazard rate assumption means exact exposure method. The MLE of $q_{30}$ is 0.1.

Hence, $e^{-d_{30}/w_{30}} = 0.9$, or $d_{30}/w_{30} = \ln(10/9)$. We also know that $d_{30} = 98$, and hence $w_{30} = 98/\ln(10/9) = 930.14$.

The standard error is $(1 - \hat{q}_{30})\frac{\sqrt{d_{30}}}{w_{30}} = 0.9 \times \frac{\sqrt{98}}{930.14} = 0.009579$.

The estimated variance $9.175 \times 10^{-5}$.

22. $w_{45} = 30 \times 0.21 + 101 \times 0.5 + 39 \times 0.83 + 5590 \times 1 = 5679.17, d_{45} = 69$.

Hence, $\hat{q}_{45} = 1 - e^{-69/5679.17} = 0.012076$, and $\mathrm{SE}(\hat{q}_{45}) = (1 - 0.012076)\frac{\sqrt{69}}{5679.17} = 0.001445$.

The actuarial estimate is $q_{45} = \frac{69}{5679.17 + 69/2} = \frac{69}{5713.67} = 0.012076$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 408 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #actexstudybreak

Not all important questions are mathematical; creative thinking is an important skill to practice!

In order to protect themselves from poachers, African Elephants have been evolving without tusks, which unfortunately also hurts their species.

![img-1.jpeg](_assets/Chapter 8 Estimating Survival Models/p408-i0-img-1.jpeg)

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 409 -->

^{}[]
