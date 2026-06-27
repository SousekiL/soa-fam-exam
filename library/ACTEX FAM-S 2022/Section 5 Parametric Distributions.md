<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 5 Parametric Distributions -->



<!-- page 84 -->

# Section 5

## Parametric Distributions

The material in this section relates to Sections 4.2.1-4.2.2, 5.3 and 5.4 of “Loss Models”. The suggested time frame for this section is 2 hours. There has been very infrequent reference to this topic on the exam. Later topics do not depend on this material, and it can be postponed and covered at a later time.

## 5.1 Parametric Distributions

For any random variable, the mean and variance, skewness, etc., are “parameters” of the distribution (some of these might be infinite) that can be calculated if the form of the distribution is known, or they can be estimated when a sample of data is available. There is also the notion of a parametric distribution, which means that the random variable $X$ has a pdf, pf or cdf which is formulated in terms of parameters. In this definition, “parametric distribution” refers to a collection of distributions based on the set of all possible values of the parameters. Some examples are as follows.

(i) The uniform distribution on the interval $[0, \theta]$ has pdf $f(x) = \begin{cases} 1 / \theta &amp; \text{if } 0 \leq x \leq \theta \\ 0 &amp; \text{otherwise} \end{cases}$.

This is a parametric distribution with parameter $\theta$. The mean is $\frac{\theta}{2}$, and other distribution quantities such as variance, skewness, etc. are formulated in terms of the parameter $\theta$.

(ii) The normal distribution has parameters $\mu$ (mean) and $\sigma$ (standard deviation) has pdf $f(x) = \frac{e^{-(x - \mu)^2 / 2\sigma^2}}{\sigma\sqrt{2\pi}}$ for $-\infty < x < \infty$.

(iii) The Poisson distribution with mean (parameter) $\lambda > 0$ is a discrete, non-negative integer-valued random variable with pf $f(x) = P[X = x] = \frac{e^{-\lambda} \lambda^x}{x!}$ for $x = 0,1,2,\ldots$.

(iv) The exponential distribution with mean (parameter) $\theta > 0$ has pdf $f(x) = \frac{1}{\theta} e^{-x / \theta}$ for $x > 0$ and cdf $F(x) = 1 - e^{-x / \theta}$.

There are a large number of parametric distributions in the Tables for the FAM Exam (taken from an Appendix of the “Loss Models” book). Information on the pdf, cdf, moments, etc. is given there.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 85 -->

70
Section 5 Parametric Distributions

## Scale distribution and scale parameter

- A continuous parametric distribution is a scale distribution if $cX$ is a member of the set of distributions whenever $X$ is a member and $c > 0$ is a constant. $\theta$ is called a scale parameter if the corresponding parameter for the distribution of $cX$ is $c\theta$. It is possible for a distribution to be a scale distribution and yet not have a scale parameter (the lognormal distribution is an example).

Example 5.1. The exponential distribution has a pdf of the form $f(x; \theta) = \frac{1}{\theta} e^{-x / \theta}$, or equivalently, cdf of the form $F(x; \theta) = 1 - e^{-x / \theta}$, $\theta > 0$.
Show that this is a scale distribution and that $\theta$ is the scale parameter.

### Solution.

If $Y = cX$ and $c > 0$, then $P[Y \leq y] = P[X \leq y / c] = 1 - e^{-(y / c) / \theta} = 1 - e^{-y / c\theta}$.
$Y$ has the cdf of an exponential distribution with parameter $c\theta$. Therefore the exponential family is a scale family and the exponential parameter $\theta$ is a scale parameter.

The FAM Exam table of distributions has a number of distributions which involve the parameter $\theta$. The table has been arranged so that $\theta$ always is a scale parameter. Any distribution that has the parameter $\theta$ in the table is a scale distribution. The only continuous distributions in the table that do not have a parameter $\theta$ are the lognormal and the log-t distributions.

- The Pareto distribution is another example of a scale distribution. Suppose that $X$ has a Pareto distribution with parameters $\theta$ and $\alpha$, and suppose that $c > 0$ is a constant. Let $Y = cX$. Then $Y$ also has a Pareto distribution with parameters $c\theta$ and $\alpha$ ($\theta$ is the scale parameter, $\alpha$ is unchanged).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 86 -->

5.2 Families of Distributions
71

# 5.2 Families of Distributions

Section 5.3 of "Loss Models" outlines how families of probability distributions can be organized. In addition, it is shown that there is a very general 4-parameter distribution, the Transformed Beta, that has most of the other distributions in the FAM Exam Table as limits or special cases. There has not been any reference to this on released exams, so it may not be necessary to devote much time to it.

A couple of simple observations that can be made are that the exponential distribution is a special case of the gamma distribution and it is also a special case of the Weibull distribution.

Suppose $X$ has a gamma distribution with parameters $\theta$ and $\alpha$.

The pdf of $X$ is $f(x) = \frac{x^{\alpha - 1}e^{-x / \theta}}{\theta^{\alpha}1(\alpha)}$.

If $\alpha = 1$, the pdf becomes $f(x) = \frac{e^{-x / \theta}}{\theta}$; this is the pdf of the exponential distribution with parameter $\theta$.

Suppose $X$ has a Weibull distribution with parameters $\theta$ and $\tau$.

The pdf of $X$ is $f(x) = \frac{\tau(x / \theta)^{\tau}e^{-(x / \theta)^{\tau}}}{x}$. If $\tau = 1$, the pdf becomes $f(x) = \frac{e^{-x / \theta}}{\theta}$.

This is the pdf of the exponential distribution with parameter $\theta$.

There are some other examples in Section 5.3 of "Loss Models" in which limits of pdf's are taken as a parameter goes to 0 or $\infty$, and the limiting distribution is of a recognizable form.

## 5.2.1 The Linear Exponential Family

A random variable with probability function or a density function that can be written in the form $f(x; \theta) = \frac{p(x) e^{x(\theta) x}}{q(\theta)}$, where $p(x)$ does not depend on $\theta$ is said to be from the exponential family. Also, the region on which the random variable is defined cannot depend on $\theta$. Some examples of random variables that are exponential family members are:

(i) Poisson with parameter $\lambda$:

$$
f (x; \lambda) = \frac {e ^ {- \lambda} \lambda^ {x}}{x !} = \frac {e ^ {- \lambda} e ^ {(\ln \lambda) x}}{x !}, \quad p (x) = \frac {1}{x !}, \quad r (\lambda) = \ln \lambda \quad \text{and} \quad q (\lambda) = e ^ {\lambda}.
$$

(ii) Binomial with $m$ trials and parameter $p$:

$$
f (x; p) = \binom {m} {x} p ^ {x} (1 - p) ^ {m - x} = \binom {m} {x} \left(\frac {p}{1 - p}\right) ^ {x} (1 - p) ^ {m} = \frac {\binom {m} {x} e ^ {\ln \left(\frac {p}{1 - p}\right) x}}{(1 - p) ^ {- m}},
$$

$$
p (x) = \binom {m} {x}, \quad r (p) = \ln \left(\frac {p}{1 - p}\right), \quad q (p) = (1 - p) ^ {- m}
$$

(iii) Exponential with parameter $\theta$: $f(x; \theta) = \frac{e^{-x / \theta}}{\theta}$, $p(x) = 1$, $r(\theta) = -\frac{1}{\theta}$, $q(\theta) = \theta$

The textbook shows that the normal distribution is a member of the linear exponential family if the mean is the parameter. Also, the gamma distribution is also a member of the linear exponential family.

We have the following general rules for a member of the linear exponential family:

$$
E (X) = \mu (\theta) = \frac {q ^ {\prime} (\theta)}{r ^ {\prime} (\theta) \times q (\theta)} \quad \text{and} \quad V a r (X) = \frac {\mu^ {\prime} (\theta)}{r ^ {\prime} (\theta)} \tag {5.1}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 87 -->

72
Section 5 Parametric Distributions

Example 5.2. $\bullet$ Use Equation 5.1 to find the mean and variance of a binomial random variable.

**Solution.**

For a binomial random variable with $m$ trials and probability $p$ of success, the parameter for the linear exponential family representation is $\theta = p$.

$$
f(x; p) = \frac{\binom{m}{x} e^{\ln(\frac{p}{1-p}) x}}{(1-p)^{-m}}
$$

where

$$
p(x) = \binom{m}{x}, \quad r(p) = \ln\left(\frac{p}{1-p}\right), \quad q(p) = (1-p)^{-m},
$$

$$
q'(p) = m(1-p)^{-m-1}
$$

and

$$
r'(p) = \frac{1}{p} + \frac{1}{1-p}
$$

so that $\frac{q'(\theta)}{r(\theta) \times q(\theta)} = \frac{m(1-p)^{-m-1}}{\left(\frac{1}{p} + \frac{1}{1-p}\right) \times (1-p)^{-m}} = mp = \mu(p)$ (mean of the binomial).

Then $\mu'(p) = m$ so that $\frac{\mu'(p)}{r'(p)} = \frac{m}{\frac{1}{p} + \frac{1}{1-p}} = mp(1-p)$ (variance of the binomial). ☐

## 5.3 The Single Parameter Pareto and Two Parameter Pareto Distributions

$\bullet$ The FAM Exam table gives information on the Pareto distribution, which has parameters $\theta$ and $\alpha$, and pdf $f(x) = \frac{\alpha\theta^{\alpha}}{(x+\theta)^{\alpha+1}}$ for $x > 0$. The Single Parameter Pareto distribution is also defined in the table, with pdf $g(y) = \frac{\alpha\theta^{\alpha}}{y^{\alpha+1}}$ for $y > \theta$.

These two distributions are essentially the same. They are related through the relation $Y = X + \theta$. The Single Parameter Pareto is the same as the Two-Parameter Pareto shifted to the right by a distance of $\theta$. If $y = x + \theta$, then $y > \theta$ is equivalent to $x > 0$.

Note that the mean of the Pareto is $E[X] = \frac{\theta}{\alpha - 1}$, and the mean of the Single Parameter Pareto is $E[Y] = \frac{\alpha\theta}{\alpha - 1}$, which is equal to $E[X] + \theta$ (as should be the case if $Y = X + \theta$).

If a Pareto distribution is mentioned in the FAM Exam context, it refers to the two-parameter version; that is the default meaning of Pareto. The Single Parameter Pareto distribution will likely be explicitly named as such if that is the version being intended.

Both versions of the Pareto distribution arise in the estimation topics to be covered later in the FAM Exam material. In the case of the Single Parameter Pareto, the value of $\theta$ would be given, so only the one parameter $\alpha$ is estimated. In the case of the default (two parameter) Pareto distribution, both $\theta$ and $\alpha$ might be estimated.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 88 -->

5.4 A Note on the Poisson Distribution
73

# 5.4 A Note on the Poisson Distribution

The Poisson distribution is defined at the start of this section as follows:

the Poisson distribution with parameter $\lambda > 0$ is a discrete, non-negative integer-valued random variable with $\text{pf } f(x) = P[X = x] = \frac{e^{-\lambda \lambda x}}{x!}$ for $x = 0,1,2,\ldots$; the mean and variance are both equal to $\lambda$.

The Poisson distribution is one of the distributions summarized in the FAM Table. This distribution is important in an actuarial context. The Poisson distribution is often used as the model for the number of events, such as insurance claims that occur in a unit of time, so $\lambda$ is the average number of events in the unit of time and $f(x) = P[X = x] = \frac{e^{-\lambda \lambda x}}{x!}$ is the probability that $x$ events occur in the unit of time. If we measure time between events, it can be shown that the times between successive events are independent of one another. Furthermore, the time from one event to a successive event will be a random variable which follows an exponential distribution with a mean of $\frac{1}{\lambda}$ units of time.

When the occurrence of events over continuing time is modeled, an extension of the Poisson distribution is often used in the following way. With a specified unit of time, say one day or one month, the Poisson process with mean rate $\lambda$ per unit time is defined in the following way. The number of events occurring in $t$ units of time has a Poisson distribution with a mean of $\lambda t$. Another important property of the Poisson process is that the numbers of events that occur in two disjoint periods of time are independent of one another. For instance, suppose we consider the number of events between time 1 and time 2. Since the length of this period is one unit of time, the expected number of events in the period will have a Poisson distribution with a mean of $\lambda$. Suppose we then consider the number of events between time 3 and time 6. The number of events will have Poisson distribution with a mean of $3\lambda$ since the length of time is 3 units of time. Furthermore, since the time period from time 1 to time 2 and the time period from time 3 to time 6 are disjoint from one another, the numbers of events in those two periods of time will be independent (Poisson) random variables. Reference to Poisson processes will occur from time to time in this study manual.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 89 -->

74
Section 5 Parametric Distributions

# Section 5 Problem Set

## Parametric Distributions

1. ☑ Claim severities are modeled using a continuous distribution and inflation impacts claims uniformly at an annual rate of $i$. Which of the following are true statements regarding the distribution of claim severities after the effect of inflation?

1. An Exponential distribution will have scale parameter $(1 + i)\theta$
2. A 2-parameter Pareto distribution will have scale parameters $(1 + i)\alpha$ and $(1 + i)\theta$
3. A Paralogistic distribution will have a scale parameter $\theta/(1 + i)$

(A) 1 only
(B) 3 only
(C) 1 and 2 only
(D) 2 and 3 only
(E) 1, 2 and 3

2. ☑ Calculate the skewness of a Pareto distribution with $\alpha = 4$ and $\theta = 1,000$.

(A) Less than 2
(B) At least 2, but less than 4
(C) At least 4, but less than 6
(D) At least 6, but less than 8
(E) At least 8

3. ☑ Losses have an Inverse Exponential distribution. The mode is 10,000. Calculate the median.

(A) Less than 10,000
(B) At least 10,000, but less than 15,000
(C) At least 15,000, but less than 20,000
(D) At least 20,000, but less than 25,000
(E) At least 25,000

4. ☑ The time elapsed between claims processed is modeled such that $V_k$ represent the time elapsed between processing the $k - 1^{th}$ and the $k^{th}$ claim. ($V_1$ = time until the first claim is processed).

You are given:

(i) $V_1, V_2, \ldots$ are mutually independent.
(ii) The pdf of each $V_k$ is $f(t) = 0.2e^{-0.2t}$, $t > 0$, where $t$ is measured in minutes.

Calculate the probability of at least two claims being processed in a ten minute period.

(A) 0.2
(B) 0.3
(C) 0.4
(D) 0.5
(E) 0.6

5. ☑ A Mars probe has two batteries. Once a battery is activated, its future lifetime is exponential with mean 1 year. The first battery is activated when the probe lands on Mars. The second battery is activated when the first fails. Battery lifetimes after activation are independent. The probe transmits data until both batteries have failed.

Calculate the probability the probe is transmitting data three years after landing.

(A) 0.05
(B) 0.10
(C) 0.15
(D) 0.20
(E) 0.25

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 90 -->

Section 5 Problem Set
75

6. Suppose that the continuous random variable $X$ has the density function

$$
f(x) = \frac{\Gamma(a + b)}{\Gamma(a)\Gamma(b)} x^{a - 1}(1 - x)^{b - 1}
$$

for $0 < x < 1$, where $a > 0$ and $b > 0$.

If $b = 6$ and $a = 5$, what is the expected value of $(1 - X)^{-4}$?

(A) 42
(B) 63
(C) 210
(D) 252
(E) 315

7. A customer service operator accepts calls continuously throughout the work day. The length of each call is exponentially distributed with an average of 3 minutes. Calculate the probability that at least one call will be completed in the next 2 minutes.

(A) Less than 0.50
(B) At least 0.50, but less than 0.55
(C) At least 0.55, but less than 0.60
(D) At least 0.60, but less than 0.65
(E) At least 0.65

8. Beginning with the first full moon in October deer are hit by cars at a Poisson rate of 20 per day. The time between when a deer is hit and when it is discovered by highway maintenance has an exponential distribution with a mean of 7 days. The number hit and the times until they are discovered are independent. Calculate the expected number of deer that will be discovered in the first 10 days following the first full moon in October.

(A) 78
(B) 82
(C) 86
(D) 90
(E) 94

9. $X_{1}$ has a normal distribution with a known mean of $\mu$ and a known variance of $\sigma^2$. For $k = 2,3,\ldots$, we define the conditional distribution of $X_{k}$ given $X_{k-1}$ to be normal with a mean of $X_{k-1}$ and a variance of $X_{k-1}^2$. Which of the following is the variance of $X_{10}$?

(A) $511\sigma^{2} + 511\mu^{2}$
(B) $511\sigma^{2} + 512\mu^{2}$
(C) $512\sigma^{2} + 511\mu^{2}$
(D) $512\sigma^{2} + 512\mu^{2}$
(E) $512\sigma^{2}$

10. A safe has two electronic locks which operate independently. For each lock the time until failure is a random variable, and the hazard rate for the time until failure is constant and identical for each lock. The probability that both locks will fail over a 3-year period is 0.09. Determine the hazard rate for each lock.

(A) Less than 0.05
(B) At least 0.05, but less than 0.10
(C) At least 0.10, but less than 0.15
(D) At least 0.15, but less than 0.20
(E) At least 0.20

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 91 -->

76
Section 5 Parametric Distributions

# Section 5 Problem Set Solutions

1. To say that random variable $X$ has scale parameter $\theta$ means that if $c$ is a constant and $Y = cX$, then $Y$ has the same distributional form as $X$ with $\theta$ replaced by $c\theta$. In this case, after inflation the loss is $Y = (1 + i)X$, and so will have the same distributional type with scale parameter $(1 + i)\theta$.

The distributions in the FAM Exam Table have been formulated so that the parameter $\theta$ is a scale parameter (the only continuous distribution in the table that do not use the parameter $\theta$ is the lognormal, all others have scale parameter $\theta$).

1. The exponential distribution has scale parameter $\theta$, so after inflation $Y = (1 + i)X$ will be exponential with parameter $(1 + i)\theta$. **True**

2. The Pareto has scale parameter $\theta$, so after inflation $Y = (1 + i)X$ will have a Pareto distribution with scale parameter $(1 + i)\theta$ (the Pareto distribution also has parameter $\alpha$, which is not a scale parameter). **False**

3. The Paralogistic distribution has scale parameter $\theta$, $Y = (1 + i)X$ will have a Paralogistic distribution with scale parameter $(1 + i)\theta$ (the Paralogistic distribution also has parameter $\alpha$, which is not a scale parameter). **False**

Answer A

2. The skewness is

$$
\frac {E [ (X - E [ X ]) ^ {3} ]}{(V a r [ X ]) ^ {3 / 2}} = \frac {E [ X ^ {3} ] - 3 E [ X ^ {2} ] \times E [ X ] + 2 (E [ X ]) ^ {3}}{[ E [ X ^ {2} ] - (E [ X ]) ^ {2} ] ^ {3 / 2}}.
$$

For the Pareto distribution, we have

$$
E [ X ] = \frac {\theta}{\alpha - 1} = \frac {1000}{3},
$$

$$
E [ X ^ {2} ] = \frac {2 \theta^ {2}}{(\alpha - 2) (\alpha - 1)} = \frac {1000^2}{3}, \text{ and}
$$

$$
E [ X ^ {3} ] = \frac {6 \theta^ {3}}{(\alpha - 3) (\alpha - 2) (\alpha - 1)} = \frac {6 \times 1000^3}{6}.
$$

The skewness is

$$
\frac {1000 ^ {3} - 3 (1000 ^ {2} / 3) (1000 / 3) + 2 (1000 / 3) ^ {3}}{[ 1000 ^ {2} / 3 - (1000 / 3) ^ {2} ] ^ {3 / 2}} = \frac {1 - \frac {1}{3} + \frac {2}{27}}{[ \frac {1}{3} - (\frac {1}{3}) ^ {2} ] ^ {3 / 2}} = 7.07.
$$

Answer D

3. For an Inverse Exponential distribution with parameter $\theta$, the mode is $\frac{\theta}{2}$. We are given that the mode is 10,000, so that $\theta = 20,000$. The median, say $m$, is the point for which $P[X \leq m] = F(m) = .5$.

For the Inverse Exponential, $F(x) = e^{-\theta / x}$. We solve for $m$ from $e^{-20,000 / m} = .5$.

Taking the natural log of both sides results in $\frac{-20,000}{m} = \ln (.5)$, so that $m = 28,854$.

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 92 -->

Section 5 Problem Set Solutions
77

4. Any 10-minute period can be considered. In order for there to be at least two claims in a 10 minute period, there must be a first claim, say at time $t < 10$, and then a second claim within $10 - t$ minutes after the first claim. $A =$ event that there are 2 claims within the 10 min. period.

$$
\begin{array}{l}
P(A) = \int_{0}^{10} P(\text{1st claim is at time } t \cap 2\text{nd claim is within } 10 - t \text{ minutes after 1st claim}) dt \\
= \int_{0}^{10} P(\text{2nd claim within } 10 - t \text{ minutes after 1st claim } |\text{1st claim at } t\rangle \times f(t) dt \\
= \int_{0}^{10} P(T_2 < 10 - t) \times f_{T_1}(t) dt = \int_{0}^{10} [1 - e^{-.2(10 - t)}] (.2e^{-.2t}) dt
\end{array}
$$

We use the independence of successive claim processing times, to get that

$$
\begin{array}{l}
P(\text{2nd claim within } 10 - t \text{ minutes after 1st claim } |\text{1st claim at } t\rangle \\
= P(\text{2nd claim within } 10 - t \text{ minutes after 1st claim}) = F(10 - t) = e^{-.2(10 - t)}
\end{array}
$$

The integral is $\int_0^{10} [.2e^{-.2t} - .2e^{-2}] dt = 1 - 3e^{-2} = .594$.

Alternatively, because the time between successive claims processed is exponential with mean $\frac{1}{2} = 5$, the number of claims processed follows a Poisson process with rate $\lambda = .2$ per minute. The number of claims processed in a 10 minute period has a Poisson distribution with a mean of 2. The probability of at least 2 claims being processed in a 10 minute period is the complement of 0 or 1 claims processed, which is $1 - P(N = 0) - P(N = 1) = 1 - e^{-2} - 2e^{-2} = 1 - 3e^{-2}$.

Answer E

5. There are a few ways to approach this problem. One approach is the convolution approach to finding the distribution function of the sum of random variables $X$ and $Y$. If $X$ and $Y$ are continuous independent non-negative random variables, then

$F_{X + Y}(t) = \int_0^t f_X(x)\times F_Y(t - x)dx$. Since $X$ and $Y$ are both exponential with mean 1, with $t = 3$ we have $\int_0^3 e^{-x}\times [1 - e^{-(3 - x)}]dx = \int_0^3 e^{-x}dx - e^{-3}\int_0^3 1dx = 1 - e^{-3} - 3e^{-3} = 0.80$.

This is the probability that the total time until failure of both batteries is $\leq 3$.

The probability that total time until failure is greater than 3 is $1 - 0.80 = 0.20$.

An alternative solution is based on the observation that if $X$ and $Y$ are independent exponential random variables both with mean 1, then $X + Y$ has a gamma distribution with $\alpha = 2$ and $\theta = 1$, and the pdf of $X + Y$ is $f_{X + Y}(t)te^{-t}$.

Then $P[X + Y > 3] = \int_{3}^{\infty} te^{-t} dt = -te^{-t} - e^{-t}\Big|_{t=3}^{\infty} = 4e^{-3} = 0.20$.

Yet another approach is to note that with exponential inter-event time with mean 1 year, the number of failures forms a Poisson process with a rate of 1 per year. The probe will be transmitting in 3 years if there is at most one battery failure in the 3 year period. The number of failures in a 3-year period, $N(3)$, is Poisson with mean 3, so the probability is $P[N(3) \leq 1] = e^{-3} + e^{-3} \times 3 = 4e^{-3}$.

Answer D

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 93 -->

78
Section 5 Parametric Distributions

6. $f(x)$ is the density function of a beta distribution with parameters $a$ and $b$.

Thus, since $\int_0^1 f(x)dx = 1$ it follows that $\int_0^1 x^{a - 1}(1 - x)^{b - 1}dx = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a + b)}$. Then,

$$
\begin{aligned}
E[(1 - X)^{-4}] &amp;= \int_0^1 (1 - x)^{-4} f(x) dx \\
&amp;= \frac{\Gamma(a + b)}{\Gamma(a)\Gamma(b)} \int_0^1 x^{a - 1} (1 - x)^{b - 4 - 1} dx \\
&amp;= \frac{\Gamma(a + b)}{\Gamma(a)\Gamma(b)} \times \frac{\Gamma(a)\Gamma(b - 4)}{\Gamma(a + b - 4)} \\
&amp;= \frac{\Gamma(a + b)}{\Gamma(b)} \times \frac{\Gamma(b - 4)}{\Gamma(a + b - 4)} \\
\end{aligned}
$$

Then using the relationship $\Gamma(n) = (n - 1)!$ for any integer $n \geq 1$, or using the relationship $\Gamma(t) = (t - 1) \times \Gamma(t - 1)$ for $t > 1$, the expression $\frac{\Gamma(a + b)}{\Gamma(b)} \times \frac{\Gamma(b - 4)}{\Gamma(a + b - 4)}$ reduces to $\frac{(a + b - 1)(a + b - 2)(a + b - 3)(a + b - 4)}{(b - 1)(b - 2)(b - 3)(b - 4)}$. With $a = 5$ and $b = 6$, this becomes 42.

Answer A

7. Since calls are accepted continuously, we assume that the operator starts a call as soon as the previous one is completed. From the lack of memory property of the exponential distribution, it is irrelevant how long the current call has taken, the remaining time until the call is completed is exponential with a mean of 3 minutes. $P(T \leq 2) = F_T(2) = 1 - e^{-2/3} = .487$.

Answer A

8. We expect a deer to be hit by a car every $\frac{1}{20} = .05$ days. For the deer that is expected to be hit at $.05k$ days, the chance of being discovered within the first 10 days is the probability of being discovered within $10 - .05k$ days after being hit. Since time of discovery after being hit has an exponential distribution with mean 7 days, this probability is $1 - e^{-(10 - .05k)/7}$ (the prob. $P[T < 10 - .05k]$, where $T$ is exponential with mean 7). The expected number of deer discovered within 10 days following the first full moon in October is $\sum_{k=1}^{199}[1 - e^{-(10 - .05k)/7}]$, since each term in the sum is the expected number of deer discovered for the one deer hit at time $k$.

The sum goes to 199 since the 200th deer is expected to be hit just at time 10, and cannot be discovered before time 10.

$$
\begin{aligned}
\sum_{k=1}^{199}[1 - e^{-(10 - .05k)/7}] &amp;= 199 - e^{-10/7} \times e^{.05/7}[1 + e^{.05/7} + (e^{.05/7})^2 + \dots + (e^{.05/7})^{198}] \\
&amp;= 199 - e^{-9.95/7} \times \frac{(e^{.05/7})^{199} - 1}{e^{.05/7} - 1} \\
&amp;= 93.2 \text{ (round up to the next integer value 94)}.
\end{aligned}
$$

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 94 -->

Section 5 Problem Set Solutions
79

9. $Var[X_k] = Var[E[X_k|X_{k-1}]] + E[Var[X_k|X_{k-1}]] = Var[X_{k-1}] + E[X_{k-1}^2]$, and
$E[X_k] = E[E[X_k|X_{k-1}]] = E[X_{k-1}]$.

Note that $E[X_{k-1}^2] = Var[X_{k-1}] + (E[X_{k-1}])^2$, so that $Var[X_k] = 2Var[X_{k-1}] + (E[X_{k-1}])^2$.

We also note that since $E[X_k] = E[X_{k-1}]$, it follows that $E[X_k] = \mu$ for all $k$ so that $Var[X_k] = 2Var[X_{k-1}] + \mu^2$.

We find these successively for $k = 2,3,\ldots$ to be if a pattern is established.

$$
\begin{array}{l}
Var[X_2] = 2Var[X_1] + \mu^2 = 2\sigma^2 + \mu^2. \\
Var[X_3] = 2Var[X_2] + \mu^2 = 2(2\sigma^2 + \mu^2) + \mu^2 = 2^2\sigma^2 + (2^2 - 1)\mu^2. \\
Var[X_4] = 2Var[X_3] + \mu^2 = 2(2^2\sigma^2 + (2^2 - 1)\mu^2) + \mu^2 = 2^3\sigma^2 + (2^3 - 1)\mu^2... \\
Var[X_{10}] = 2^9\sigma^2 + (2^9 - 1)\mu^2 = 512\sigma^2 + 511\mu^2.
\end{array}
$$

Answer C

10. With hazard rate $\mu$ for each lock, the probability of failure for one lock within 3 years is $1 - e^{-3\mu}$. The probability that both locks will fail within 3 years is
$[1 - e^{-3\mu}] \times [1 - e^{-3\mu}] = [1 - e^{-3\mu}]^2 = 0.09$. Then $\mu = \frac{-\ln[1 - \sqrt{0.09}]}{3} = 0.119$.

Answer C

![img-0.jpeg](_assets/Section 5 Parametric Distributions/p94-i0-img-0.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 95 -->

^{}[]
