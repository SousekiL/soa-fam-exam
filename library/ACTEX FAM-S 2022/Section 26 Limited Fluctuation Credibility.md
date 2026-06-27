<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 26 Limited Fluctuation Credibility -->



<!-- page 434 -->

# Section 26

# Limited Fluctuation Credibility

The material in this section relates to Chapter 16 of "Loss Models".

The suggested time frame for this section is 3-4 hours.

## 26.1 Introductory Comments on Credibility Theory

The essential objective of credibility theory as it is covered on the FAM Exam is to estimate the mean of a random variable $X$ from a random sample $X_{1}, X_{2}, \ldots, X_{n}$. Credibility estimation can be applied to any random variable. There are several approaches to credibility estimation that are considered. The ASTAM exam cover several additional approaches to credibility beyond that considered here. The approach to credibility estimation that we consider here is "Limited Fluctuation Credibility", also called "classical credibility".

Frequency distributions were reviewed earlier in this manual. A frequency distribution is a non-negative integer valued random variable that represents the number of claims occurring in a specific period of time (claims per month, for instance). A "severity distribution" is a non-negative random variable that represents the size of an individual loss. The aggregate amount of claim in a period might be a compound distribution (a combination of a claim number, random variable $N$, and a severity per claim, random variable $Y$; compound distributions were reviewed earlier in this study guide).

In these notes the mean of a random variable $W$ will be denoted $E[W]$ or $\mu_W$ or $\mu$ (the "Loss Models" textbook uses $\xi$ to denote the mean of some random variables), and the variance will be denoted $Var[W]$ or $\sigma_W^2$ or $\sigma^2$. An observed value of $W$ may be referred to as an exposure (or exposure unit) of $W$. $W$ might be $N$, a frequency random variable, or $W$ might be $Y$, a severity random variable, or $W$ might be $S$, a compound random variable.

If $W = N$ is the number of claims on an insurance policy occurring in one month (the frequency per month), then an observation of $N$ is a non-negative integer of the number of claims for a particular month. "n exposures of $N$" can refer to either of the following two interpretations:

(i) a single insurance policy is observed for $n$ separate months; each month results in a number of claims, and $N_{1}$ would be the numbers of claims in month 1, $N_{2}$ would be the numbers of claims in month 2, ..., $N_{n}$ would be the numbers of claims in month $n$ (one policy, $n$ months, which is "n exposures of $N$"), or

(ii) $n$ separate insurance policies, all of the same type, are observed for one month; then $N_{1}, N_{2}, \ldots, N_{n}$ would be the numbers of claims in that month for policy 1, policy 2, ..., policy $n$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 435 -->

420
Section 26 Limited Fluctuation Credibility

If $W = Y$ is the amount of one loss on an insurance policy, then “$n$ exposures” of $Y$ is $n$ observed losses ($n$ occurrences of $Y$). These might be $n$ separate losses for a particular policy, or these might be one loss amount for each of $n$ separate policies of the same type.

If $W = S$ is the aggregate loss occurring in one month, then “$n$ exposures” can refer to the $n$ aggregate loss amounts that occur over the $n$ months (one aggregate loss amount each month, $S_i$, $i = 1, 2, \ldots, n$). “$n$ exposures” can also refer to aggregate losses from $n$ separate policies during one month with an aggregate loss for each policy.

In general, an exposure for a particular random variable is one observation of that random variable.

## 26.2 The Standard for Full Credibility

Suppose that the random variable being analyzed is $W$, with mean $E[W] = \mu$ (usually $\mu$ is unknown) and variance $Var[W] = \sigma^2$, and suppose that a sample of $n$ independent observations $W_1, W_2, \ldots, W_n$ is available. Suppose that there is a **manual premium** of amount $M$ for the claim distribution. The manual premium is an amount which has been determined by some past experience and underwriting expertise. $M$ is not necessarily equal to $E[W]$, but it is some preconceived estimate since we usually don’t know the value of $E[W]$. Note that $W$ may be referred to as the **pure premium**, and $\mu = E[W]$ may be referred to as the **expected pure premium**.

Under the **full credibility** approach, the estimate of $E[W]$ (also called the premium estimate for $W$) is chosen as one of the following two possible values:

(a) $\bar{W} = \frac{W_1 + \cdots + W_n}{n}$

(the sample mean of $W_1, W_2, \ldots, W_n$), and we say that **full credibility** is applied, or

(b) $M$

### Two Equivalent Full Credibility Standards

The decision as to which of $\bar{W}$ or $M$ is chosen to use as the estimate of $\mu$ is based on how “close” $\bar{W}$ is to $\mu$. If $|\bar{W} - \mu|$ is “small enough” then $\bar{W}$ is chosen as the estimate of $\mu$. “Small enough” in this context means that $|\bar{W} - \mu|$ is less than some chosen fraction $k$ (say, $k = .1$) of $\mu$; we want to have $|\bar{W} - \mu| < k\mu$. We know from the Central Limit Theorem of statistics that as the number of sample values $n$ gets larger $\bar{W}$ approaches $\mu$ as a limit, but since the $W_i$’s are random variables, we will never know when the closeness criterion is satisfied. What we can do is try to get a probability that the closeness requirement is satisfied related to the number of sample values. The meaning of “close” is based on two quantities

**range parameter $k$**: often $k = .05$, but other values of $k$ are possible, such as .02 or .1

**probability level $P$**: often $P = .90$, but other values of $P$ are possible, such as .95.

We say that the **full credibility standard** is **satisfied** if the probability relation

$$
P[|\bar{W} - \mu| < k\mu] \geq P \text{ is satisfied.} \tag{26.1}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 436 -->

26.2 The Standard for Full Credibility
421

This means that we have enough sample data so that the probability is at least $P$ that the absolute deviation of $\bar{W}$ from $\mu$ is less than the fraction $k$ of the mean $\mu$. We saw earlier in the estimation review that the sample mean of a random sample satisfies the following relationships:

$$
E[\bar{W}] = E[W] = \mu \text{ and } Var[\bar{W}] = \frac{Var[W]}{n} = \frac{\sigma^2}{n} \tag{26.2}
$$

As $n$ gets larger, $Var[\bar{W}]$ gets smaller, and $\bar{W}$ becomes more likely to be "close to" $\mu$. It is not surprising, therefore, that the application of full credibility is related to a "large enough" $n$, the number of sample values (or exposures) of $W$. If we have a large enough number of sample values of $W$, we can be confident that the sample mean $\bar{W}$ is "close enough" to $E[W] = \mu$ so that $\bar{W}$ can be used as a "credible" estimate of $\mu$. Thus, the full credibility requirement that "$\bar{W}$ is close enough to $\mu$" is translated into a requirement that "$n$, the number of sample observations of $W$ is large enough". The comments that follow make the notion of "large enough $n$" more precise algebraically.

The Central Limit Theorem of probability shows that as $n$, the number of sample values of $W$ increases, the distribution of the sample mean $\bar{W}$ approaches a normal distribution. In applying limited fluctuation credibility to the random variable $W$ we use the assumption that $\bar{W}$ has a normal distribution, so that $\frac{\bar{W} - \mu}{\sigma / \sqrt{n}}$ has a standard normal distribution.

Once $P$ is chosen we define $y$ to be the $\frac{1 + P}{2}$-percentile of the standard normal distribution. This means that $P[-y \leq Z \leq y] = P$. For instance, if $P = .90$ then $y = 1.645$ because $P[-1.645 \leq Z \leq 1.645] = .90$ for standard normal $Z$. $y = 1.645$ is the $\frac{1 + .9}{2} = .95$-th percentile of the standard normal distribution. If we choose $P = .95$, then $y = 1.96$, the 97.5 percentile of the standard normal distribution.

Once $k$ is chosen, we want to find the value of $n$ that satisfies the probability relationship $P[|\bar{W} - \mu| < k\mu] \geq P$. The variance of $\bar{W}$ is $\frac{\sigma^2}{n}$, so we can standardize the probability as

$P\left[\left|\frac{\bar{W} - \mu}{\sigma / \sqrt{n}}\right| < \frac{k\mu}{\sigma / \sqrt{n}}\right] \geq P$. From this we see that $\frac{k\mu}{\sigma / \sqrt{n}}$ is the $\frac{1 + P}{2}$-percentile of the standard normal distribution, which we have denoted $y$.

We solve for $n$ from the relationship $\frac{k\mu}{\sigma / \sqrt{n}} = y$. If $\mu, \sigma, k$ and $P$ are known, we can solve for $n$:

$$
n = \frac{y^2}{k^2} \times \frac{\sigma^2}{\mu^2}. \tag{26.3}
$$

A related factor that we define is $n_0$:

$$
n_0 = \left(\frac{y}{k}\right)^2 \quad (n_0 \text{ is denoted } \lambda_0 \text{ in "Loss Models"}), \tag{26.4}
$$

so that

$$
n = n_0 \times \frac{\sigma^2}{\mu^2}. \tag{26.5}
$$

If $P = 0.90$ and $k = 0.05$ (the two most commonly used values for a full credibility standard), then $n_0 = \left(\frac{1.645}{0.05}\right)^2 = 1082.41$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 437 -->

422
Section 26 Limited Fluctuation Credibility

$n$ (not $n_0$) is the minimum number of observations of $W$ needed for the probability inequality $P[|\bar{W} - \mu| < k\mu] \geq P$ to be satisfied. If the number of observations of $W$ is $n$, where

$$
n \geq n_0 \times \frac{\text{Var}[W]}{(E[W])^2},
$$

then the probability inequality is satisfied, and we regard the sample mean $\bar{W}$ to be a “fully credible” estimate of $E[W]$.

This is restated in the following way. For a random variable $W$, full credibility is given to $\bar{W}$ (meaning that $n$, the number of observations of $W$ is large enough so that $\bar{W}$ is chosen as the estimated premium), if the following condition is satisfied.

**The Standard For Full Credibility (1)**

$$
(1) \ n \geq n_0 \times \left(\frac{\sigma}{\mu}\right)^2 = n_0 \times \frac{\text{Var}[W]}{(E[W])^2} = n_0 \times CV_W^2
$$

(square of coefficient of variation) where $n$ is the number of observations of $W$)

(26.6)

The Standard for Full Credibility condition given in Equation 26.6 is equivalent to the following condition.

**Alternative, Equivalent Standard For Full Credibility (2)**

$$
(2) \ \text{the sum of all observed } W\text{-values} \geq n_0 \times \frac{\sigma^2}{\mu} = n_0 \times \frac{\text{Var}[W]}{E[W]}
$$

(26.7)

Suppose that we have chosen the $k = .05$ “closeness” criterion and the $P = 90\%$ probability criterion. Then the value of $n_0$ is $n_0 = 1083$, (the smallest integer $\geq 1082.41$, which is the typical value mentioned above which corresponds to $k = .05$ and $P = .90$). The explanation of why the two “Standards For Full Credibility” given in inequalities (1) and (2) are equivalent is the following.

We consider the following simple situation. Suppose the random variable $W$ has mean $E[W] = 2$ and variance $\text{Var}[W] = 1$. Using condition (1), we see that the requirement for full credibility is $n \geq (1083) \times \frac{1}{(2)^2} = 270.8$. This tells us that 271 or more observations of the random variable $W$ will be sufficient for full credibility, and the value of $\bar{W}$ for that sample of 271 observations will be regarded as being “close enough” to the true value of $E[W]$. There is a $P = 90\%$ probability that the inequality $|\bar{W} - 2| = |\bar{W} - E[W]| \leq k \times E[W] = .05 \times 2 = .1$ is satisfied (this is the inequality $|\bar{W} - E[W]| \leq .05 \times E[W]$).

Using condition (2), we have total amount or sum of all observed $W$'s, or $\Sigma W_i \geq (1083) \times \frac{1}{2} = 542$ (rounded). This says that when we have a sample of observations for which the sum of the observed values is at least 542, the sample will be sufficiently large for full credibility and again, the value of $\bar{W}$ for that sample of observations will be regarded as being “close enough” to the true value of $E[W]$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 438 -->

26.2 The Standard for Full Credibility
423

The difference between conditions (1) and (2) is that for inequality (1) we get the expected number of observations of $W$ needed for full credibility (271 in this case). For inequality (2) we get the expected sum of the observed values of $W$ needed (542). Since $E[W]$ was given to be 2 in this simple example, we can see that 271 observations should, on average, sum to about $271 \times 2 = 542$ (an average value of 2 per observation). The inequality in condition (2) however, doesn't specify the number of observations needed, but rather specifies the needed sum of observed values. Conditions (1) and (2) are equivalent in the sense that $n \geq 271$ is equivalent to $n \times E[W] = 271 \times 2 \geq 542$. The choice of which of criteria (1) and (2) would be used in a particular situation might be related to the form in which data is available. Equivalent full credibility standards (1) and (2) can be applied to any random variable.

In questions involving full credibility, it is important to first identify the random variable $W$ whose credibility estimate is being found. Then, in condition (1) for full credibility, $n_0 \times \frac{Var[W]}{(E[W])^2}$ is the number of occurrences, or observations, or exposures of $W$ needed to satisfy the standard for full credibility.

Each $W_i$ represents a single exposure of $W$, and $\Sigma W_i = n \times \bar{W}$ is the sum of all observations. $n \times \bar{W}$ is approximately equal to $n \times E[W]$, so that in condition (2) for full credibility, the right hand side $n_0 \times \frac{Var[W]}{E[W]}$ represents the sum of all observed values that must be reached in order to attain full credibility. We see that $n \geq n_0 \times \frac{Var[W]}{(E[W])^2}$ is equivalent to $n \times E[W] \geq n_0 \times \frac{Var[W]}{(E[W])^2} \times E[W] = n_0 \times \frac{Var[W]}{E[W]}$. If we replace $E[W]$ with $\bar{W}$ on the left side of the inequality, we have $\Sigma W_i = n \times \bar{W}$ and again see the equivalence of credibility standards (1) and (2).

Example 26.1. Suppose that $X$ represents the size of a claim amount, and has as exponential distribution with mean 5. Therefore $E[X] = 5$ and $Var[X] = 25$ (the variance of an exponential random variable is the square of the mean). With $P = 0.90$ and $k = 0.05$, condition (1) for the standard for full credibility can be formulated as

$$
n \geq 1082.41 \times \frac{Var[X]}{(E[X])^2} = 1082.41 \times \frac{25}{5^2} = 1082.41.
$$

Full credibility is reached as soon as 1083 $X'$s are observed.

An alternative equivalent formulation for full credibility is condition (2),

$$
\Sigma X_i \geq 1082.41 \times \frac{Var[X]}{E[X]} = 1082.41 \times \frac{25}{5} = 5412.05.
$$

This indicates that full credibility is reached when the sum of all observed $X'$s is 5412.05. This may occur a little before or after 1083 claims are observed, but should occur when about 1083 claims have occurred. For instance, the first claim might be $X_1 = 7$, the second claim might be $X_2 = 4$ for a total amount of claim of 11, etc. We keep a cumulative total continuing until that cumulative total reaches 5412.05. At that point we have enough claims for full credibility.

Note that if we are assuming that $X$ has an exponential distribution, then for condition (1) we don't need to know $E[X]$, because $Var[X] = (E[X])^2$, so condition (1) becomes $n \geq 1082.41 \times \frac{Var[X]}{(E[X])^2} = 1082.41$.

To apply condition (2) we do need to know $E[X]$.

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 439 -->

Section 26 Limited Fluctuation Credibility

# 26.3 Full credibility applied to a frequency distribution

Suppose that the random variable to which we are applying the full credibility method is  $N =$  number of claims in a single period, also called the frequency (often  $N$  is Poisson). Then  $E[N]$  is the expected number of claims in a single period, and  $n \times E[N]$  is the expected total number of claims in  $n$  claim periods. Also in this case, an "exposure" is one period of claims (one observation of  $N$ ), and the observation  $N_i$  is the number of claims for period  $i$ .

Full credibility condition (1) gives us the number of periods (not the number of observed claims) needed for full credibility. Condition (2) gives the sum of observations needed; the sum of all observations in this case is the total number of claims observed in all periods observed (i.e. number claims in period  $1 +$  number claims in period  $2 + \dots$ ). The difference between conditions (1) and (2) is that with condition (1) we count the number of periods of observation, in condition (2) we count the total number of claims in all of the periods observed.

Suppose we use the simple numerical example above in which  $E[N] = 2$  and  $Var[N] = 1$ , and suppose we interpret  $N$  as the number of claims in one week. Then full credibility is satisfied with 271 observed values of  $N$  (271 weeks, with an  $N_{i}$  for each week). Full credibility is also satisfied as soon as a total of 542 claims have been observed (which could occur sooner or later than 271 weeks, but would, on average, occur in 271 weeks).

Example 26.2. Suppose that  $X$  represents the number of claims that occur in one day, and suppose that the mean and variance of  $X$  are  $E[X] = 5$ ,  $Var[X] = 10$ . Each day represents one exposure of  $X$ , because each day we get a value of  $X$ , an integer number of claims for that day. We will continue to use the  $P = .90$  and  $k = .05$  values for full credibility.

Applying full credibility standard (1), we see that the number of observations of  $X$  needed (the number of days needed) for full credibility is  $1082.41 \times \frac{Var[X]}{(E[X])^2} = 1082.41 \times \frac{10}{5^2} = 433$ .

If we apply credibility standard (2), we see that the sum of  $X$ -values that we need for full credibility is  $1082.41 \times \frac{Var[X]}{E[X]} = 1082.41 \times \frac{10}{5} = 2,165$ . As soon as the total number of claims observed reaches 2,165, we have satisfied the standard for full credibility. That should occur in about 433 days (5 claims per day, on average) but we might reach a total of 2,165 claims a few days before or after 433 days.

Example 26.3. Suppose that  $X$  represents the number of claims that occur in one day, and suppose that  $X$  has a Poisson distribution with mean  $\lambda$ . The variance of the Poisson distribution is the same as the mean, so  $E[X] = Var[X] = \lambda$ .

If we apply credibility standard (1) (again with  $n_0 = 1082.41$ ), then full credibility is reached when the number of exposures of  $X$  (the number of days) is at least

$$
1 0 8 2. 4 1 \times \frac {V a r [ X ]}{(E [ X ]) ^ {2}} = 1 0 8 2. 4 1 \times \frac {\lambda}{\lambda^ {2}} = \frac {1 0 8 2 . 4 1}{\lambda}.
$$

We need to know, or estimate  $\lambda$  in order to know when full credibility is reached with standard (1).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 440 -->

26.3 Full credibility applied to a frequency distribution
425

If we apply credibility standard (2), we see that the total number of claims we need to observe (the sum of the $x$-values) must be $1082.41 \times \frac{Var[X]}{E[X]} = 1082.41 \times \frac{\lambda}{\lambda} = 1082.41$. As soon as we have observed a total of 1083 claims, we have satisfied the full credibility standard.

Note that we do not need to know the value of $\lambda$ in order to apply standard (2) to the Poisson distribution.

Example 26.4. Suppose that a single die is being tossed in groups of 10 tosses. $N_{i}$ is the number of 1's tossed in the $i$th group of 10 tosses, and the probability of tossing a 1 on any given toss is $q$ (assumed to be unknown). Then each $N$ has a binomial distribution with mean $\mu = E[N] = 10q$ and variance $\sigma^2 = Var[N] = 10q(1 - q)$. Each $N_{i}$ is an exposure, or single observation of $N$ and is a number from 0 to 10 (the number of 1's in 10 tosses). The random variable to which we are applying the full credibility method is the binomial random variable $N$.

The number of exposures of $N$ (the number of groups of tosses), say $m$, that is required to meet the standard for full credibility is found from $m \geq n_0 \times \frac{Var[N]}{(E[N])^2}$ (each group of 10 tosses is an exposure and results in an $N$ between 0 and 10). Using the usual values of $P = .9$ and $k = .05$, the standard for full credibility using condition (1) becomes

$$
m \geq 1082.41 \times \frac{Var[N]}{(E[N])^2} = 1082.41 \times \frac{10q(1 - q)}{(10q)^2} = 1082.41 \times \frac{1 - q}{10q}.
$$

This is the number of observations of $N$ that are needed for full credibility; it is the number of "groups of 10 tosses" that are needed.

The equivalent condition (2) tells us that full credibility is reached as soon as the total number of 1's observed is

$$
\Sigma N_{i} \geq 1082.41 \times \frac{Var[N]}{E[N]} = 1082.41 \times \frac{10q(1 - q)}{10q} = 1082.41 \times (1 - q).
$$

Since $q$ is unknown, the right-hand side using condition (2) could be as large as 1082.41 (as $q$ gets close to 0). The standard for full credibility based on condition (2) would be regarded as having been satisfied if $\Sigma N_{i} \geq 1083$. This means that the sum of the total observed number of 1's for all combined groups of 10 tosses must be at least 1083 (which insures that the number of 1's observed is $\geq 1082.41(1 - q)$). Using condition (2) the standard is based on the sum of the observations (the total number of 1's in all the groups of tosses), rather than the number of observations. An "observation" in this context is a number from 0 to 10; the number of 1's for the 10 tosses comprises an observation.

Note that if we know that the die was fair, then $q = \frac{1}{6}$, and full credibility standard (1) would tell us that we need $1082.41 \times \frac{1 - \frac{1}{6}}{10 \times \frac{1}{6}} = 541.2$ groups of 10 tosses (5,412 tosses).

Full credibility standard (2) tells us that we need to observe a total of $1082.41 \times (1 - \frac{1}{6}) = 902$ 1's in all the tosses.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 441 -->

426
Section 26 Limited Fluctuation Credibility

# 26.4 The Standard for Full Credibility Applied to Compound Distributions

Compound distributions were reviewed in some detail in Sections 10 and 11 of this study guide.

- A compound distribution has two component distributions:
- (i) $N$ is the “frequency” distribution, which is a non-negative integer random variable, and
- (ii) $Y$ is the “severity” distribution which is a non-negative random variable (may be continuous or discrete).

The compound distribution random variable is $S = Y_{1} + Y_{2} + \dots + Y_{N}$. The usual interpretation is that $N$ represents either the number of claims that occur in one period or the number of claims experienced by one policyholder, and $Y$ is the size of an individual claim. It is generally assumed, unless otherwise indicated, that $N$ and $Y_{1}, Y_{2}, \ldots$ are mutually independent random variables. $S$ is the aggregate of all claims occurring in the period. The following relationships were derived in Section 16.

The mean and variance of the compound distribution $S$ are

$$
E[S] = E[N] \times E[Y] \tag{26.8}
$$

and

$$
Var[S] = Var[N] \times (E[Y])^{2} + E[N] \times Var[Y]. \tag{26.9}
$$

Credibility methods can be applied to any random variable, including a compound distribution. It was pointed out earlier that for any random variable $W$ there are two equivalent full credibility standards. These two full credibility standards applied to the compound distribution $S$ are

(1) number of observations of $S$ needed

$$
n \geq n_{0} \times \frac{Var[S]}{(E[S])^{2}} = n_{0} \times \frac{Var[N] \times (E[Y])^{2} + E[N] \times Var[Y]}{(E[N] \times E[Y])^{2}} \tag{26.10}
$$

where $n$ is the number of observations (exposures) of $S$ needed, and

(2) sum of all observed $S$'s

$$
\Sigma S_{i} \geq n_{0} \times \frac{Var[S]}{E[S]} = n_{0} \times \frac{Var[N] \times (E[Y])^{2} + E[N] \times Var[Y]}{E[N] \times E[Y]} \tag{26.11}
$$

The interpretation applied earlier to $W$ applies here as well. Condition (1) gives the number of observations of $S$ needed (we get one $S$ per period, or perhaps we have separate policies of the same type, and we get one observed value of $S$ from each policy). Condition (2) gives us the value of $\Sigma S_{i}$ needed for full credibility.

When applying the full credibility method to a compound distribution, there is a third equivalent full credibility standard that can be used. For $S_{i}$, the $i$-th exposure of $S$, there will be an $N_{i}$ which is the number of claims that occurred for that $S_{i}$ and there will also be $N_{i}$ claim amounts $Y_{1}, Y_{2}, \ldots, Y_{N_{i}}$. The equivalent standard for full credibility that applies to compound distributions is as follows.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 442 -->

26.4 The Standard for Full Credibility Applied to Compound Distributions 427

(3) total number of observed claims

$$
\begin{array}{l}
\Sigma N_{i} \geq n_{0} \times \frac{\operatorname{Var}[S] \times E[N]}{(E[S])^{2}} = n_{0} \times \frac{\operatorname{Var}[S]}{E[N] \times (E[Y])^{2}} \\
= n_{0} \times \frac{\operatorname{Var}[N] \times (E[Y])^{2} + E[N] \times \operatorname{Var}[Y]}{E[N] \times (E[Y])^{2}} \tag{26.12}
\end{array}
$$

Suppose that our interpretation of the compound distribution $S$ is that $N$ represents the number of claims in one month (frequency), and $Y$ is the amount (severity) of one claim. Each month there will be some claims, and $N_{i}$ is the number of claims for month $i$. This third equivalent full credibility standard tells us the minimum $\Sigma N_{i}$ needed. This third standard only applies in the case of a compound distribution $S$.

Keep in mind that although full credibility can be reached in three equivalent ways, we are still ultimately trying to estimate $E[S]$, and when we have satisfied the full credibility requirement based on any of the three conditions, we will use $\hat{S}$ as our estimate of $E[S]$, so we need to know how many months were observed, and the aggregate claim amount $S_{i}$ for each month.

In general for a compound distribution $S$, an exposure is one period of claims, and an observation $S_{i}$ is the *total amount of claims for period $i$*.

Condition (1) gives us the number of periods (not the number of observed claims) needed for full credibility.

Condition (2) gives the sum $\Sigma S_{i}$, the sum needed of the observed values of $S$; the sum of all observations in this case is the total amount of claims observed in all periods.

Condition (3), which applies only to compound distributions, is based on the total number of claims needed in all periods; this is $\Sigma N_{i}$.

### Example 26.5.

Suppose we have a compound distribution $S$ in which $E[N] = 20$, $\operatorname{Var}[N] = 5$, $E[Y] = 5$ and $\operatorname{Var}[Y] = 25$, and suppose that $N$ is the number of claims in one month. Then $E[S] = 20 \times 5 = 100$, and $\operatorname{Var}[S] = 20 \times 25 + 5 \times 5^{2} = 625$.

Using the .05 “closeness” and .90 probability criteria, condition (1) for full credibility tells us that we need at least $1082.41 \times \frac{625}{100^{2}} = 67.7$ observations of $S$. That is 68 months (one $S$ per month) needed for full credibility.

Condition (2) tells us that we need at least $1082.41 \times \frac{625}{100} = 6,765$ in total claim amount for full credibility. This means that we continue observing successive months until $\Sigma S_{i} \geq 6,765$. When we reach that total we have enough observations for full credibility.

Condition (3) tells us that we need $1082.41 \times \frac{625}{(5)(100)} = 1353.01$ claims to occur for full credibility. This means that we continue observing successive months until $\Sigma N_{i} \geq 1354$ (total number of observed claims is at least 1354), and when we reach that point we have enough observations for full credibility.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 443 -->

Section 26 Limited Fluctuation Credibility

Equivalent conditions (1) and (2) for full credibility appear to require knowing the value of $E[W]$ in order to determine the full credibility standard. For certain distributions (particularly the exponential, the Poisson and the compound Poisson, as described below), algebraic simplification of the conditions will result in the value of $E[W]$ not always being required. Those distributions for $W$ (Poisson and compound Poisson) are the ones most likely to arise in an exam question involving full credibility.

## 26.5 Standard for Full Credibility Applied to Poisson Random Variable $N$

- Suppose that the number of claims (per period) $N$ has a Poisson distribution with parameter $\lambda$, so that $E[N] = Var[N] = \lambda$ (the random variable $W$ being considered for credibility is $N$ in this case). If we use factors $P = .9, k = .05$, then $n_0 = 1082.41$. Suppose $N_1, N_2, \ldots, N_n$ is a sample of the number of claims each period for the past $n$ periods.

The standard for full credibility based on condition (1) is

number of observed values of $N$ needed

$$
\begin{array}{l}
= \text{number of periods needed} \tag{26.13} \\
\geq n_0 \times \frac{Var[N]}{(E[N])^2} = n_0 \times \frac{\lambda}{\lambda^2} = \frac{n_0}{\lambda} = \frac{1082.41}{\lambda}.
\end{array}
$$

The standard for full credibility based on condition (2) is

total number of claims needed $\geq n_0 = 1082.41$. (26.14)

In order to apply condition (1) we would need to know the value of $\lambda$. Condition (2) can be applied without knowing the value of $\lambda$. This tells us that the standard for full credibility for a Poisson random variable simplifies to the following criterion: if the total number of observed claims (for all exposure periods combined) is at least 1083, then full credibility is satisfied. With different values of $P$ or $k$, $n_0$ would be some value other than 1082.41. Note that we are applying the full credibility method to the random variable $N$ (not $S$).

## 26.6 Standard For Full Credibility Applied to a Compound Poisson Distribution

Suppose that the claim frequency per period $N$ has a Poisson distribution with mean $\lambda$, and the claim severity distribution is $Y$, with mean and variance $E[Y]$ and $Var[Y]$, and suppose that we make the usual assumption of mutual independence of $N$ and the $Y_i$'s. The aggregate claim per period is $S$, and has a compound Poisson distribution with mean

$$
E[S] = E[N] \times E[Y] = \lambda \times E[Y] \tag{26.15}
$$

and with variance

$$
Var[S] = Var[N] \times (E[Y])^2 + E[N] \times Var[Y] = \lambda \left[ (E[Y])^2 + Var[Y] \right]. \tag{26.16}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 444 -->

26.6 Standard For Full Credibility Applied to a Compound Poisson Distribution 429

The standard for full credibility for $S$ using condition (1) is

(1) number of observations of $S$ needed $\geq n_0 \times \frac{Var[S]}{(E[S])^2}$.

This number of observations of $S$ needed can be written as

$$
\begin{array}{l}
n_0 \times \frac{Var[S]}{(E[S])^2} = n_0 \times \frac{\lambda \left[ (E[Y])^2 + Var[Y] \right]}{\left( \lambda E[Y]\right)^2} = n_0 \times \frac{1}{\lambda} \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right] \\
= n_0 \times \frac{1}{\lambda} \times \left[ 1 + \left( \text{Coeff. of Variation of } Y \right)^2 \right] \tag{26.17}
\end{array}
$$

This requires knowing both $\lambda$ and the coefficient of variation of $Y$.

The standard for full credibility of $S$ using condition (2) is

(2) total amount of all observed $S$'s needed is $\Sigma S_i \geq n_0 \times \frac{Var[S]}{E[S]}$.

This total amount $\Sigma S_i$ needed can be written as

$$
n_0 \times \frac{Var[S]}{E[S]} = n_0 \times \frac{\lambda \left[ (E[Y])^2 + Var[Y] \right]}{\lambda E[Y]} = n_0 \times \left[ E[Y] + \frac{Var[Y]}{E[Y]} \right] \tag{26.18}
$$

Note that this requires that we know the mean and variance of $Y$, but we do not need to know the value of $\lambda$.

The standard for full credibility of $S$ using condition (3) is

(3) total number of observed claims needed is $\Sigma N_i \geq n_0 \times \frac{Var[S]}{E[Y] \times E[S]}$.

This total number of observed claims $\Sigma N_i$ needed can be written as

$$
n_0 \times \frac{Var[S]}{E[Y] \times E[S]} = n_0 \times \frac{\lambda \left[ (E[Y])^2 + Var[Y] \right]}{\lambda (E[Y])^2} = n_0 \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right] \tag{26.19}
$$

Note that this requires knowing only the coefficient of variation of $Y$, but we do not need to know the value of $\lambda$ (keep in mind that $\frac{Var[Y]}{(E[Y])^2}$ is the square of $CV_Y$).

These equivalent full credibility standards for the compound Poisson distribution $S$ can be summarized as follows (for $k = .05$ and $P = .90$). Full credibility is satisfied if any one of the following conditions is satisfied:

(1) if the total **number of exposure periods** is at least $1082.41 \times \frac{1}{\lambda} \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right]$, or
(2) if the total amount or sum of observed claims (for all periods or exposures combined) is at least $1082.41 \times \left[ E[Y] + \frac{Var[Y]}{E[Y]} \right]$, or
(3) if the total **number of observed claims** (for all periods or exposures combined) is at least $1082.41 \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right]$.

Since $\lambda$ is usually unknown, but $E[Y]$ and $Var[Y]$ are more likely to be known, condition (1) is usually not possible to check, so (2) or (3) is used. Again, $n_0$ might not be 1082.41 if different values of $P$ or $k$ are used.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 445 -->

Section 26 Limited Fluctuation Credibility

Example 26.6. Assume that claim frequency, $N$, per week has Poisson distribution with mean 20, and claim severity, $Y$, has an exponential distribution with a mean of 5. Frequency and severity are assumed to be independent. In this example we investigate the various equivalent forms of the full credibility standard for the frequency $(N)$, severity $(Y)$ and aggregate claim $(S)$ distributions.

We will use the values $P = 0.90$ and $k = 0.05$, so that $n_0 = 1082.41$.

The aggregate claim per week has mean $E[S] = E[N] \times E[Y] = 100$

and variance $Var[S] = E[N] \times Var[Y] + Var[N] \times (E[Y])^2 = 1000$.

(a) Frequency $N$. The number of weeks (exposures of $N$) needed for full credibility for frequency $N$ is

$$
n_0 \times \frac{Var[N]}{(E[N])^2} = n_0 \times \frac{1}{\lambda} = 1082.41 \times \frac{1}{20} = 54.12.
$$

This is condition (1) applied to $N$.

The number of claims needed for full credibility of $N$ is

$$
n_0 \times \frac{Var[N]}{E[N]} = n_0 \times \frac{\lambda}{\lambda} = 1082.41.
$$

This is condition (2) applied to $N$.

Therefore, either 55 weeks or 1083 claims will satisfy the full credibility standard for $N$. Note that we didn't need the value of $\lambda$ to apply condition (2), because $Var[N] = E[N]$ for the Poisson.

(b) Severity $Y$. The number of observations of $Y$ needed for full credibility for severity $Y$ is

$$
n_0 \times \frac{Var[Y]}{(E[Y])^2} = 1082.41 \times \frac{25}{5^2} = 1082.41.
$$

This is condition (1) applied to $Y$.

The total amount of claims needed for full credibility of $Y$ is

$$
n_0 \times \frac{Var[Y]}{E[Y]} = 1082.41 \times \frac{25}{5} = 5412.05.
$$

This is condition (2) applied to $Y$.

Therefore, either 1083 observed values of $Y$, or a total amount of claims $(\Sigma Y_i)$ of 5412 will satisfy the full credibility standard for $Y$. Note that we did not need to know the mean and variance of $Y$ to apply condition (1). This is true for the exponential distribution since $Var[Y] = (E[Y])^2$, and so we get cancellation in the expression for condition (1).

(c) Aggregate Claim $S$. Condition (1) applied to $S$. The number of weeks needed for full credibility for $S$ is $n_0 \times \frac{Var[S]}{(E[S])^2} = 1082.41 \times \frac{1000}{100^2} = 108.24$.

Since $S$ has a compound Poisson distribution, this can also be written as

$$
n \geq 1082.41 \times \frac{1}{\lambda} \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right] = 1082.41 \times \frac{1}{20} \times \left[ 1 + \frac{25}{5^2} \right] = 108.24.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 446 -->

26.6 Standard For Full Credibility Applied to a Compound Poisson Distribution 431

Condition (2) applied to $S$. The total amount of claims needed for full credibility for $S$ is $n_0 \times \frac{Var[S]}{E[S]} = 1082.41 \times \frac{1000}{100} = 10,824.1$.

Since $S$ has a compound Poisson distribution, this can also be written as

$$
n_0 \times \left[ E[Y] + \frac{Var[Y]}{E[Y]} \right] = 1082.41 \times \left[ 5 + \frac{25}{5} \right] = 10,824.1.
$$

Condition (3) applied to $S$. The number of claims needed for full credibility for $S$ is

$$
n_0 \times \frac{E[N] \times Var[Y] + Var[N] \times (E[Y])^2}{E[N] \times (E[Y])^2} = n_0 \times \frac{Var[S]}{E[Y] \times E[S]} = 1082.41 \times \frac{1000}{5 \times 100} = 2164.82.
$$

Since $S$ has a compound Poisson distribution, this can also be written as

$$
n_0 \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right] = 1082.41 \times \left[ 1 + \frac{25}{5^2} \right] = 2,165.
$$

Therefore, either 109 weeks, or a total amount of claims of 10,825, or a total number of 2165 claims will satisfy the full credibility standard for $S$. Note that since $N$ has a Poisson distribution and $Y$ has an exponential distribution, in applying condition (3) we do not actually need the value of $\lambda$ for $N$ and we don't need the mean of $Y$. Since $N$ is Poisson, condition (3) reduces to $1082.41 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$, and since $Y$ is exponential, $\frac{Var[Y]}{(E[Y])^2} = 1$, so that condition (3) becomes $1082.41(1 + 1) = 2165$ is the total number of claims needed for full credibility.

Note: When claims follow a compound Poisson distribution (claim frequency Poisson, claim severity independent of frequency), the number of exposures (or periods) needed for full credibility for the claim frequency random variable $N$ is $\frac{n_0}{\lambda}$, and the number of exposures (or periods) needed for full credibility for the aggregate claims random variable $S$ (or aggregate claim amount) is $\frac{n_0}{\lambda} \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$. It is important to be clear about which random variable is being considered for full credibility. If a situation involves a compound distribution $S$, then that is usually the random variable to which full credibility is being applied.

Also, language that is often used in a full credibility context is something like “the observed pure premium should be within 2% of the expected pure premium 90% of the time”, or “the full credibility standard is for aggregate losses to be within 5% of the expected with probability 0.90”.

Example 26.7. You are given the following:

- The number of claims follows a Poisson distribution.
- Claim sizes follow a lognormal distribution with parameters $\mu$ and $\sigma$.
- The number of claims and claim sizes are independent.
- 13,000 claims are needed for full credibility.
- The full credibility standard has been selected so that the actual aggregate claims costs will be within 5% of expected aggregate claim costs 90% of the time.

Determine $\sigma$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 447 -->

432
Section 26 Limited Fluctuation Credibility

## Solution.

It is implied by the wording “full credibility standard ... actual aggregate claims costs” that the 13,000 claims is the full credibility standard for credibility applied to aggregate claims random variable $S$. From the information given we see that $S$ has a compound Poisson distribution. We have seen three possible equivalent standards for full credibility for compound Poisson $S$ summarized above. The one that we are able to use depends on the information available. We are told that 13,000 claims are needed for full credibility of $S$. This suggests that we must use condition (3), which is based on the total number observed claims. The full credibility standard (3) for compound Poisson aggregate claims $S$ is given above as $n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$ claims, where $Y$ is the claim size distribution. We are given that $P = .9$ (90%) and, $k = .05$ (5%), so that $n_0 = 1082.41$.

For the lognormal distribution with parameters $\mu$ and $\sigma$, we have $E[Y] = e^{\mu + \frac{1}{2}\sigma^2}$, and

$$
Var[Y] = E[Y^2] - (E[Y])^2 = e^{2\mu + 2\sigma^2} - (e^{\mu + \frac{1}{2}\sigma^2})^2 = e^{2\mu + \sigma^2}(e^{\sigma^2} - 1).
$$

Then $\frac{Var[Y]}{(E[Y])^2} = e^{\sigma^2} - 1$, and the full credibility standard based on condition (3) is

$n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] = (1082.41)e^{\sigma^2}$, which we are given is 13,000. Therefore, $\sigma = 1.58$. ☐

## Example 26.8.

Suppose that for a compound Poisson claims distribution $S$ with severity $Y$, the standard for full credibility for $S$ based on expected total amount of claims is 1800. If the severity distribution was changed to be a constant equal to the original $E[Y]$, the standard for full credibility for $S$ based on expected total amount of claims would be 1200. Assuming $E[Y] = 400$, find the variance of the severity distribution for the original $Y$.

## Solution.

We are given $E[Y] = 400$, where $Y$ is the claim amount random variable.

The value of 1800 is the total claim amount needed for full credibility for $S$, the random variable of aggregate claim per period when $Var[Y] > 0$. This is full credibility standard (2) for the random variable $S$. Thus,

$$
1800 = n_0 \times \left[E[Y] + \frac{Var[Y]}{E[Y]}\right].
$$

The value of 1200 is the total claim amount needed for full credibility for $S$ when $Var[Y] = 0$. Thus,

$$
1200 = n_0 \times \left[E[Y] + \frac{0}{E[Y]}\right] = n_0 \times E[Y]
$$

when $Var[Y] = 0$.

Then,

$$
\frac{1800}{1200} = 1 + \frac{Var[Y]}{(E[Y])^2} = 1 + \frac{Var[Y]}{400^2} \rightarrow Var[Y] = 80,000.
$$

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 448 -->

26.6 Standard For Full Credibility Applied to a Compound Poisson Distribution 433

Example 26.9. • A compound Poisson random variable $S$ has severity random variable $Y$. If the expected number of exposures of $Y$ required for severity to be fully credible is $x$ and if the total number of claims required for full credibility for the compound distribution $S$ is $x + 1000$, calculate the expected number of claims required for the frequency random variable to be fully credible. Assume the same $k$ and $P$ for all full credibility standards.

Solution.

If $Y$ represents the severity distribution, then

$$
x + 1000 = n_0 \times \left[1 + \frac{\text{Var}[Y]}{(E[Y])^2}\right] \text{ and } x = n_0 \times \frac{\text{Var}[Y]}{(E[Y])^2} \rightarrow n_0 = 1000.
$$

Since frequency is Poisson, the standard for full credibility for frequency based on number of claims needed is $n_0 = 1000$ claims.

Example 26.10. • The distribution of aggregate claims per period is a compound Poisson distribution for which the coefficient of variation of the loss severity distribution is .894. A full credibility standard for claim frequency $N$ is applied in which the total number of exposures of $N$ is within 5% of the expected number with a probability of 98%. If the same number of exposures needed in the frequency standard was applied as the number of exposures needed for a full credibility standard for total cost of claims, then the actual total cost would be within 100k% of the expected total cost with 95% probability. Using the normal approximation to aggregate claims, find $k$.

Solution.

With Poisson parameter $\lambda$, and "closeness" 0.05, and probability 0.98, we have

$$
y = 2.33, \text{ and } n_0 = \left(\frac{2.33}{0.05}\right)^2 = 2171.56.
$$

The full credibility standard for claim frequency (using condition (1) for claim frequency) is an exposure number of $\frac{n_0}{\lambda} = \frac{2172}{\lambda}$. We now want the full credibility standard for total claims to be based on $P = .95$, with and closeness factor $k$ to be determined, so that $n_0 = \left(\frac{1.96}{k}\right)^2$. The coefficient of variation of the severity distribution $Y$ is $\frac{\sqrt{\text{Var}[Y]}}{E[Y]} = .894$ (given), so that the full credibility standard based on number of exposures for the aggregate cost of claims is

$$
\frac{n_0}{\lambda} \times \left[1 + \frac{\text{Var}[Y]}{(E[Y])^2}\right] = \frac{(1.96/k)^2}{\lambda} \times [1 + (0.894)^2].
$$

If this is numerically equal to $\frac{2172}{\lambda}$ (the standard for number of exposures for claim frequency), then

$$
\frac{(1.96/k)^2}{\lambda} \times [1 + (0.894)^2] = \frac{2172}{\lambda},
$$

from which we get $k = 0.056$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 449 -->

434
Section 26 Limited Fluctuation Credibility

# 26.7 Partial Credibility

In the full credibility approach, the premium is chosen to be either $\tilde{W}$ or $M$ (where $W$ is the random variable to which the credibility estimate is being applied and $M$ is the “manual premium”, which can be a rough estimate). The partial credibility approach sets the premium to be $Q = Z\tilde{W} + (1 - Z)M$, a weighted average of the sample mean and the manual premium. $Z$ is called the credibility factor and is in the interval [0,1] and $Q$ is the credibility premium. The general way in which we formulate $Z$ is

$$
Z = \sqrt{\frac{\text{information available}}{\text{information needed for full credibility}}}. \tag{26.20}
$$

Since there are 2 equivalent full credibility standards for any random variable $W$, and there is a third equivalent standard for a compound distribution $S$, the denominator in $Z$ refers to the full credibility standard for whichever equivalent standard we are using, and the numerator refers to the partial value of that standard available from sample information.

For any random variable $W$, the partial credibility factor $Z$ will be either

(1) $\sqrt{\frac{\text{number of observations (exposures) available}}{\text{number of observations (exposures) needed for full credibility}}}$ if we are using condition (1), or
(2) $\sqrt{\frac{\text{sum of available observations}}{\text{total sum of observations needed for full credibility}}}$ if we are using condition (2).

Furthermore, if the random variable is a compound distribution $S$, then $Z$ can also be

(3) $\sqrt{\frac{\text{number of available observations}}{\text{total number of observations needed for full credibility}}}$ if we are using condition (3).

Keep in mind that if the full credibility standard is satisfied then we have $Z = 1$ ($Z$ will never be larger than 1). The form in which information is given may force us to use a specific one of the formulations for $Z$ given above.

Example 26.11. Past experience with a production process which produces 6-sided dice has shown that most of the dice are fair (each face has a $\frac{1}{6}$ chance of turning up when a die is tossed). A game is played in which a single die (randomly chosen from those produced by the process mentioned) is tossed, and the player wins the number of dollars equal to the number that turns up. In 100 previous tosses, there were 18-1’s, 16-2’s, 21-3’s, 15-4’s, 15-5’s and 15-6’s. We wish to find the credibility premium for playing this game using the partial credibility approach.

If $N$ is the number turning up when a die is tossed, then assuming a fair die, $M = E[N] = \frac{1}{6} \times (1 + 2 + 3 + 4 + 5 + 6) = \frac{7}{8}$ is the manual premium, and $E[N^2] = \frac{1}{6} \times (1 + 4 + 9 + 16 + 25 + 36) = \frac{91}{6}$, so that $\sigma^2 = Var[N] = \frac{35}{12}$.

With the usual assumptions of $r = .05$, $p = .9$, $n_0 = 1082.41$, the full credibility standard for the number of tosses needed (assuming the die is fair) is $(1082.41) \times \frac{35}{(1 \frac{1}{2})^2} = 257.7$.

With 100 tosses, the partial credibility factor is $Z = \sqrt{\frac{100}{257.7}} = .62$.

From the given data, $\tilde{N} = \frac{18 + 16 \times 2 + 21 \times 3 + 15 \times 4 + 15 \times 5 + 15 \times 6}{100} = 3.38$. The credibility premium for playing this game is $Z\tilde{N} + (1 - Z)M = 0.62 \times 3.38 + 0.38 \times 3.5 = 3.43$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 450 -->

26.7 Partial Credibility
435

Example 26.12. For a particular group of insureds, the prior estimate of total losses per exposure period is 10,000,000 (the manual premium). The standard for number of exposures for full credibility of total claim amount has been established at 175 exposures. Over the course of 100 exposure periods it is found that the observed average total claim amount per exposure period is 12,500,000. Find the partial credibility premium for the next exposure period.

Solution.

$M = 10,000,000$ and $\bar{X} = 12,500,000$, where $X$ is the aggregate claim random variable for one exposure. The partial credibility factor is

$$
Z = \sqrt{\frac{\text{number of observations (exposures) available}}{\text{number of observations (exposures) needed for full credibility}}} = \sqrt{\frac{100}{175}} = .756.
$$

The partial credibility premium is

$$
.756 \times 12,500,000 + (1 - .756) \times 10,000,000 = 11,890,000.
$$

Note that we must use this form of $Z$ since we are not given any information about the total amount of loss observed or needed for full credibility.

When applying the limited fluctuation credibility method, it must be clear which random variable the standard is applied to, and which of the 2 (or 3 in the compound distribution case) full credibility standards is being applied.

As a final comment on this limited fluctuation credibility topic, it should be noted that in the past exams there have been about 1 question per exam on this topic. The coverage provided in this past section may be a little disproportionate to the weight the topic has received on those exams.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 451 -->

436
Section 26 Limited Fluctuation Credibility

# Section 26 Problem Set

## Limited Fluctuation Credibility

1. ☑ The criterion for the number of exposures needed for full credibility is changed from requiring $\bar{X}$ to be within $.05E[\bar{X}]$ with probability .9, to requiring $\bar{X}$ to be within $kE[\bar{X}]$ with probability .95. Find the value of $k$ that results in no change in the standard for full credibility for number of exposures of $X$.

(A) 0.0524
(B) 0.0548
(C) 0.0572
(D) 0.0596
(E) 0.0620

2. ☑ The partial credibility factor for random variable $X$ based on 100 exposures of $X$ is $Z = .40$. How many additional exposures are needed to increase the partial credibility factor to at least .50?

(A) 55
(B) 56
(C) 57
(D) 58
(E) 59

3. ☑ Total claims per period $S$ has a compound Poisson distribution. You have found that a sample of 2670 claims is necessary for full credibility for total claims per period if the severity distribution is constant. If the severity distribution is lognormal with mean 1000 and variance 1,500,000, find the number of claims needed for full credibility of total claims per period.

(A) 6650
(B) 6675
(C) 6700
(D) 6725
(E) 6750

4. ☑ You are given the following:

- The number of claims follows a Poisson distribution.
- The variance of the number of claims is 10.
- The variance of the claim size distribution is 10.
- The variance of aggregate claim costs is 500.
- The number of claims and claim sizes are independent.
- The full credibility standard has been selected so that actual aggregate claim costs per period will be within 5% of expected aggregate claim costs 95% of the time.

Using the methods of limited fluctuation credibility determine the number of claims required for full credibility of aggregate claim costs per period.

5. ☑ You are given

(i) The number of claims has probability function: $p(x) = \binom{m}{x} q^x (1 - q)^{m - x}, x = 0, 1, \ldots, m$
(ii) The actual number of claims must be within 1% of the expected number of claims with probability 0.95.
(iii) The expected number of claims for full credibility is 34,574.

Determine $q$.

(A) 0.05
(B) 0.10
(C) 0.20
(D) 0.40
(E) 0.80

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 452 -->

Section 26 Problem Set
437

6.  $\boxed{S}$  has a compound distribution with frequency  $N$  and severity  $Y$ .  $N$  and all claim amounts are independent of one another. Limited fluctuation credibility is being applied to  $S$ , with the full credibility standard based on the sample mean of  $S$  being within  $5\%$  of the true mean of  $S$  with probability  $90\%$ . The following information is given regarding the three equivalent full credibility standards for  $S$ .

The expected number of exposures of  $S$  needed for full credibility is 108.24.

The expected aggregate amount of claim needed for full credibility is 10,824.

The expected total number of claims needed for full credibility is 541.2.

Find all of the following quantities:  $E(S), Var(S), E(N)$  and  $E(Y)$ .

Show that  $N$  cannot have a Poisson distribution and  $Y$  cannot have an exponential distribution.

7.  $\boxed{N}$  is the distribution of the number of claims occurring per week.  $N$  has a Poisson distribution with an unknown mean. The standard for full credibility for  $N$  is based on the sample mean of  $N$  being within  $5\%$  of the true mean of  $N$  with probability  $90\%$ . With 400 observed claims in 20 weeks, the credibility premium based on partial credibility is  $P$ . With 500 observed claims in 30 weeks, the credibility premium based on partial credibility is  $P - 1.91$ . Find the credibility premium based on partial credibility if there are 550 observed claims in 35 weeks. Assume that the same manual premium is used in all cases.

8.  You are given:

(i)  $X_{\text{partial}} =$  pure premium calculated from partially credible data
(ii)  $\mu = E[X_{\text{partial}}]$
(iii) Fluctuations are limited to  $\pm k\mu$  of the mean with probability  $P$
(iv)  $Z =$  credibility factor

Which of the following is equal to  $P$ ?

(A)  $P[\mu - k\mu \leq X_{\text{partial}} \leq \mu + k\mu]$
(B)  $P[Z\mu - k \leq \mathbb{Z}X_{\text{partial}} \leq Z\mu + k]$
(C)  $P[Z\mu - \mu \leq \mathbb{Z}X_{\text{partial}} \leq Z\mu + \mu]$
(D)  $P[1 - k \leq \mathbb{Z}X_{\text{partial}} + (1 - Z)\mu \leq 1 + k]$
(E)  $P[\mu - k\mu \leq \mathbb{Z}X_{\text{partial}} + (1 - Z)\mu \leq \mu + k\mu]$

9.  The partial credibility approach is applied to a data set of 50 claim amounts. It is assumed that the claim amount distribution is uniform on the interval  $[0, \theta]$ . The full credibility standard is to be within  $5\%$  of the expected claim amount  $90\%$  of the time. The partial credibility factor  $Z$  is found. After 25 additional claim amounts are recorded, the claim amount distribution is revised to be uniform on the interval  $[0, 1.2\theta]$ . The revised partial credibility factor  $Z'$  is found. Find the ratio  $Z'/Z$ .

(A)  $\frac{1}{1.5}$

(B)  $\sqrt{\frac{1}{1.5}}$

(C) 1

(D)  $\sqrt{1.5}$

(E) 1.5

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 453 -->

438
Section 26 Limited Fluctuation Credibility

10. Number of claims per year follows a Poisson distribution. A number of claims are recorded over a specified period of time. A full credibility standard is set so as to be within 5% of expected claims per year 90% of the time. Based on the observed number of claims, the full credibility standard is not met, but the partial credibility factor is $Z = 0.68$. Find the maximum value of $k$ (nearest .5) so that this same number of claims satisfies a full credibility standard within 10% of expected claims per year $k\%$ of the time.

(A) 99.5
(B) 99
(C) 98
(D) 97.5
(E) 96

11. A compound distribution $(S)$ has a Poisson frequency distribution $(N)$ with mean $\lambda$. For parts (a) and (b), assume that the severity distribution $(Y)$ is uniform on the interval $[0, \theta]$.

(a) Limited fluctuation credibility is applied to $Y$ based on the sample mean of $Y$ being within 5% of the true mean of $Y$ with probability 90%. Find expressions for

(i) the expected number of observations of $Y$ needed for full credibility, and
(ii) the expected sum of the observed values of $Y$ needed for full credibility.

(b) Limited fluctuation readability is applied to $S$ based on the sample mean of $S$ being within 5% of the true mean of $Y$ with probability 90%. Find expressions for

(i) the expected number of observations of $S$ needed for full credibility, and
(ii) the expected sum of the observed values of $S$ needed for full credibility, and
(iii) the expected total number of claims needed for full credibility.

12. $W$ is a random variable with mean $E[W]$ and variance $Var[W]$. In a partial credibility analysis of $W$, the manual premium used is $M = 1000$. A sample of 350 observations of $W$ is available and the sum of the observed values is 300,000. Partial credibility is applied to determine a credibility premium based on the "5% closeness" and "90% probability" criteria. If the credibility standard used is the one based on the expected number of observations of $W$ needed, then the partial readability premium is 884.40. If the credibility standard used is the one based on the expected sum of the observed values of $W$ needed, then the partial readability premium is 887.19. Using this information, find the variance of $W$.

13. $X$ and $Y$ are both Poisson random variables.

Sample values of $X$ and $Y$ are drawn together in pairs $(x_i, y_i)$ $z_i = x_i + y_i$.

The random variable $Z$ is the sum of $X$ and $Y$, and the $z_i$'s are the sample values of $Z$.

Limited fluctuation credibility is applied to $Z$ based on the sample mean of $Z$ being within 5% of the true mean of $Z$ with probability 90%. You are given that the expected number of sample values of $Z$ needed for full credibility is 118.4, and the expected sum of the observed values of $Z$ needed for full credibility is 947.1. Find the covariance between $X$ and $Y$.

14. Aggregate claims per period $S$ has a compound Poisson distribution. You have determined that a sample size of 4000 claims is necessary for full credibility for aggregate claims per period if the severity distribution is constant. If the severity distribution is exponential with mean 1000, find the number of claims needed for full credibility of aggregate claims per period.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 454 -->

Section 26 Problem Set
439

15. ☐ A compound distribution $S$ consists of negative binomial frequency $N$ with parameters $r$ and $\beta$, and exponential severity with mean $\theta$. Limited fluctuation credibility is applied to $N$, $X$ and $S$ using the 5% and .90 probability factors. Recall that the negative binomial random variable has mean $r\beta$ and variance $r\beta(1 + \beta)$. You are given the following information:

- if credibility is applied to $N$, and 300 exposures of $N$ are available, the partial credibility factor $Z$ is .832049
- if credibility is applied to $X$, and the sum of the observed values of $X$ is 1,000,000, the partial credibility factor is .607906
- if credibility is applied to $S$, and 400 exposures of $S$ are available, the partial credibility factor is .889883

If credibility is applied to $S$ and the sum of the observed values is 12,000,000.

Find the partial credibility factor.

16. ☐ You are given:

(i) The number of claims follows a Poisson distribution.
(ii) Claim sizes follow a gamma distribution with parameters $\alpha$ (unknown) and $\theta = 10,000$.
(iii) The number of claims and claim sizes are independent.
(iv) The full credibility standard has been selected so that actual aggregate losses will be within 10% of expected aggregate losses 95% of the time.

Using limited fluctuation (classical) credibility, determine the expected number of claims required for full credibility.

(A) Less than 400
(B) At least 400, but less than 450
(C) At least 450, but less than 500
(D) At least 500
(E) The expected number of claims required for full credibility cannot be determined from the information given.

17. ☐ You are given:

(i) Number of claims has a negative binomial distribution with parameters $r$ and $\beta = 3$.
(ii) Claim severity has the following distribution:

|  Claim Size: | 1 | 10 | 100  |
| --- | --- | --- | --- |
|  Probability: | 0.4 | 0.4 | 0.2  |

(iii) Number of claims is independent of the severity of claims.

Determine the expected number of claims needed for the aggregate losses to be within 10% of the expected aggregate losses with 95% probability.

(A) Less than 1200
(B) At least 1200, but less than 1600
(C) At least 1600, but less than 2000
(D) At least 2000, but less than 2400
(E) At least 2400

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 455 -->

440
Section 26 Limited Fluctuation Credibility

18. ☑ A company has determined that the limited fluctuation full credibility standard is 2000 claims if:

(i) The total number of claims is to be within 3% of the true value with probability $p$.

(ii) The number of claims follows a Poisson distribution.

The standard is changed so that the total cost of claims is to be within 5% of the true value with probability $p$, where claim severity has probability density function:

$$
f(x) = \frac{1}{10,000} \text{ for } 0 \leq x \leq 10,000
$$

Using limited fluctuation credibility, determine the expected number of claims necessary to obtain full credibility under the new standard.

(A) 720
(B) 960
(C) 2160
(D) 2667
(E) 2880

19. ☑ You are given:

(i) Claim counts follow a Poisson distribution.

(ii) Claim sizes follow a lognormal distribution with coefficient of variation 3.

(iii) Claim sizes and claim counts are independent.

(iv) The number of claims in the first year was 1000.

(v) The aggregate loss in the first year was 6.75 million.

(vi) The manual premium for the first year was 5.00 million.

(vii) The exposure in the second year is identical to the exposure in the first year.

(viii) The full credibility standard is to be within 5% of the expected aggregate loss 95% of the time.

Determine the limited fluctuation credibility net premium (in millions) for the second year.

(A) Less than 5.5
(B) At least 5.5, but less than 5.7
(C) At least 5.7, but less than 5.9
(D) At least 5.9, but less than 6.1
(E) At least 6.1

20. ☑ You are given the following information about a commercial auto liability book of business:

(i) Each insured's claim count has a Poisson distribution with mean $\lambda$, where $\lambda$ has a gamma distribution with $\alpha = 1.5$ and $\theta = 0.2$.

(ii) Individual claim size amounts are independent and exponentially distributed with mean 5000.

(iii) The full credibility standard is for aggregate losses to be within 5% of the expected with probability 0.90.

Using classical credibility, find the expected number of claims required for full credibility.

(A) 2165
(B) 2381
(C) 3514
(D) 7216
(E) 7938

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 456 -->

Section 26 Problem Set
441

21. You are given:

(i) The number of claims has a Poisson distribution.
(ii) Claim sizes have a Pareto distribution with parameters $\theta = 0.5$ and $\alpha = 6$.
(iii) The number of claims and claim sizes are independent.
(iv) The observed pure premium should be within $2\%$ of the expected pure premium $90\%$ of the time.

Determine the expected number of claims needed for full credibility.

(A) Less than 7,000
(B) At least 7,000, but less than 10,000
(C) At least 10,000, but less than 13,000
(D) At least 13,000, but less than 16,000
(E) At least 16,000

22. You are given the following information about a general liability book of business comprised of 2500 insureds:

(i) $X_{i} = \sum_{j = 1}^{N_{i}}Y_{ij}$ is a random variable representing the annual loss of the $i^{th}$ insured.
(ii) $N_{1}, N_{2}, \ldots, N_{2500}$ are independent and identically distributed random variables following a negative binomial distribution with parameters $r = 2$ and $\beta = .2$.
(iii) $Y_{i1}, Y_{i2}, \ldots, Y_{iN_i}$ are independent and identically distributed random variables following a Pareto distribution with $\alpha = 3.0$ and $\theta = 1000$.
(iv) The full credibility standard is within $5\%$ of the expected aggregate losses $90\%$ of the time.

Using classical credibility theory, determine the partial credibility of the annual loss experience for this book of business.

(A) 0.34
(B) 0.42
(C) 0.47
(D) 0.50
(E) 0.53

23. $S$ has a compound distribution in which claim frequency $N$ follows a Poisson distribution and claim severity $X$ is independent of claim frequency and has the following distribution: $f(x) = \frac{5}{2} x^{-7/2}, x > 1$. A full credibility standard for the claim frequency random variable $N$ is determined so that the total number of claims is within $5\%$ of the expected number with probability $98\%$. If that same number of claims is used as a full credibility standard for the number of claims needed for the total cost of claims $S$, the standard would be that of the total claim amount being within $100r\%$ of the expected cost with probability $95\%$. Using a normal approximation to the aggregate loss distribution, determine $r$.

(A) Less than 0.04
(B) At least 0.04, but less than 0.05
(C) At least 0.05, but less than 0.06
(D) At least 0.06, but less than 0.07
(E) At least 0.07

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 457 -->

442
Section 26 Limited Fluctuation Credibility

24. Aggregate claims per period are assumed to follow a compound Poisson distribution with Poisson frequency parameter $\lambda = 1$ and a per claim severity distribution that is gamma with parameters $\alpha = 1$ and $\theta = 1$. The standard for full credibility of aggregate claims per period based on number of exposure periods is $c$, where the standard has been selected so that aggregate claims per period will be within $10\%$ of expected aggregate claims per period $99\%$ of the time. A similar situation is considered but in which $\lambda, \alpha, \theta$ are all doubled. Find the standard for full credibility of aggregate claims per period based on number of exposure periods in the new situation.

(A) $\frac{3c}{8}$

(B) $\frac{3c}{4}$

(C) $\frac{3c}{2}$

(D) $2c$

(E) $3c$

25. You are given that the total claims distribution per period follows a compound Poisson distribution. The claim size follows a Pareto distribution with parameters $\alpha = 4$ and $\theta = 3000$ (distribution function $F(x) = 1 - \left(\frac{3000}{x + 3000}\right)^4$).

A full credibility standard is established so that the actual number of claims will be within $5\%$ of the expected number of claims $95\%$ of the time. Determine the number of expected claims needed for $60\%$ partial credibility for the distribution of number of claims.

(A) Less than 500

(B) At least 500, but less than 600

(C) At least 600, but less than 700

(D) At least 700, but less than 800

(E) At least 800

26. An insurer has two separate classes of policies. The characteristics of the loss per insured in each of the two classes during a one year period are as follows:

Class I: Expected claim per insured is 100. To be within $5\%$ of expected loss $90\%$ of the time, the standard for number of insureds needed for full credibility is 1082.4.

Class II: Expected claim per insured is 200. To be within $5\%$ of expected loss $90\%$ of the time, the standard for number of insureds needed for full credibility is 1082.4. Class I has twice the number of insureds as Class II. The two classes of insureds are combined and regarded as a single class with the appropriate adjusted loss per insured during a one year period. Find the full credibility standard for the minimum number of insureds required in the combined portfolio, where the full credibility is to be within $5\%$ of expected loss $90\%$ of the time.

(A) 1082.4

(B) 1190.7

(C) 1244.8

(D) 1298.9

(E) 1353.0

27. The number of claims per exposure follows a Poisson distribution with a mean of 10. Claim sizes follow a lognormal distribution with parameters $\mu = 1$ and $\sigma = 1$. The number of claims per exposure and claim sizes are independent. The method of limited fluctuation credibility is used, and the full credibility standard has been selected so that total claim dollars per exposure will be within $10\%$ of expected total claim dollars per exposure $95\%$ of the time.

The partial credibility factor $Z$ is calculated for each of the following three approaches:

(a) based on 60 exposures, (b) based on 700 claims, (c) based on total claim amount of 3,000

Which of the following is the correct ranking of the three factors $Z_{a}, Z_{b}, Z_{c}$?

(A) $Z_{a} < Z_{b} < Z_{c}$

(B) $Z_{a} < Z_{c} < Z_{b}$

(C) $Z_{b} < Z_{a} < Z_{c}$

(D) $Z_{b} < Z_{a} < Z_{c}$

(E) $Z_{c} < Z_{a} < Z_{b}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 458 -->

Section 26 Problem Set
443

28. ☑ You are given the following:
- The number of claims per period follows a Poisson distribution.
- Claim sizes follow a lognormal distribution with parameters $\mu$ (unknown) and $\sigma^2 = 4$
- The number of claims and claim sizes are independent.
- 6,600 expected claims are needed for full credibility of aggregate claims per period.
- The full credibility standard has been selected so that actual aggregate claim costs per period will be within 10% of expected aggregate claim costs per period $P\%$ of the time.

Using the methods of limited fluctuation credibility to determine the value of $P$.

(A) Less than 75
(B) At least 75, but less than 77
(C) At least 77, but less than 79
(D) At least 79, but less than 81
(E) At least 81

29. ☑ $W$ is a random variable with mean $E[W]$ and variance $Var[W]$. In a partial credibility analysis of $W$, the manual premium used is $M = 1000$. A sample of 350 observations of $W$ is available and the sum of the observed values is 300,000. Partial credibility is applied to determine a credibility premium based on the "5% closeness" and "90% probability" criteria. If the credibility standard used is the one based on the expected number of observations of $W$ needed, then the partial readability premium is 884.40. If the credibility standard used is the one based on the expected sum of the observed values of $W$ needed, then the partial credibility premium is 887.19. Using this information, determine the mean of $W$.

(A) Less than 750
(B) At least 750, but less than 850
(C) At least 850, but less than 950
(D) At least 950, but less than 1050
(E) At least 1050

30. ☑ $N$ is the distribution of the number of claims occurring per week. $N$ has a Poisson distribution with an unknown mean. The standard for full credibility for $N$ is based on the sample mean of $N$ being within 5% of the true mean of $N$ with probability 90%. With 400 observed claims in 20 weeks, the premium based on partial credibility is $P$. With 500 observed claims in 30 weeks, the premium based on partial credibility is $P - 1.91$. Find the premium based on partial credibility if there are 550 observed claims in 35 weeks. Assume that the same manual premium is used in all cases.

(A) Less than 15.1
(B) At least 15.1, but less than 15.2
(C) At least 15.2, but less than 15.3
(D) At least 15.3, but less than 15.4
(E) At least 15.4

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 459 -->

444
Section 26 Limited Fluctuation Credibility

31. An insurer uses the following model for the compound distribution of aggregate claims per year.

(i) The frequency distribution ($N$, number of claims per year) is binomial.

(ii) The severity distribution ($X$, size of individual claim) is lognormal.

(iii) The full credibility standard for the distribution of $N$ based on number of exposures of $N$ is 72 if number of claims is to be within $5\%$ of the true value with probability .95.

(iv) The full credibility standard for the distribution of $N$ based on total number of claims is 4320 if number of claims is to be within $5\%$ of the true value with probability .95.

(v) The full credibility standard for the aggregate amount of claims ($S$, the compound distribution) based on the number of exposures of $S$ is 22 if aggregate amount of claims is to be within $5\%$ of the true value with probability .95.

Determine the full credibility standard for the distribution of the aggregate amount of claims based on total number of claims if aggregate amount of claims is to be within $5\%$ of the true value with probability .95.

(A) Less than 1150
(B) At least 1150, but less than 1200
(C) At least 1200, but less than 1250
(D) At least 1250, but less than 1300
(E) At least 1300

32. On one side of a coin is the number 1 and on the other side is the number 0. The probability of tossing a 1, denoted $p$, is not known. The coin is tossed until the first 1 appears, and the number of tosses is recorded as $X_1$ (if the first 1 occurs on the first toss, then $X_1 = 1$, etc.). This is done repeatedly; the coin is tossed again until the first 1 appears, and $X_2$ is the number of tosses, and this is again repeated to get $X_3$, etc. The random variable $X$ is the number of tosses until the first 1 appears. A full credibility standard is established for the random variable $X$ with a “nearness” factor of .05 and probability .90. What the full credibility standard based on the number of exposures of $X$ needed?

(A) $1082.4(1 - p)$
(B) $1082.4p$
(C) $1082.4(1 - p)p$
(D) $1082.4 \times \frac{1 - p}{p}$
(E) $1082.4 \times \frac{p}{1 - p}$

33. A gambler claims to have a strategy that results in a probability of winning a particular game with a probability of .51: $X = 0$ (lose) prob. .49, $X = 1$ (win) prob. .51. Assuming that the gambler is correct, determine the standard for full credibility that the number of wins is within $5\%$ of the expected number of wins $95\%$ of the time, based on the total number of wins the gambler would need in successive independent plays of the game.

(A) Less than 675
(B) At least 675, but less than 700
(C) At least 700, but less than 725
(D) At least 725, but less than 750
(E) At least 750

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 460 -->

Section 26 Problem Set Solutions
445

# Section 26 Problem Set Solutions

1. Since $\mu = E[X]$ and $\sigma^2 = Var[X]$, are unchanged, the standard for full credibility will be unchanged if $n_0 = \left(\frac{y}{k}\right)^2$ is unchanged. With $k = 0.05$, $P = .9$ we have $y_9 = 1.645$, and $\frac{y}{k} = \frac{1.645}{.05} = 32.9$. With $p = 0.95$, $y_{.95}$ is the $\frac{1 + 0.95}{2} = 0.975$ percentile of the standard normal distribution, so that $y_{.95} = 1.96$. In order for $n_0$ to remain unchanged, we must have $\frac{1.96}{k} = 32.9 \rightarrow k = 0.0596$.

Answer D

2. The partial credibility factor with $n = 100$ is $Z = .40 = \sqrt{\frac{100}{n_F}}$, where $n_F$ is the full credibility standard for number of exposures needed. The credibility factor with $n = 100 + k$ is $Z = .50 = \sqrt{\frac{100 + k}{n_F}}$. Then, $\sqrt{\frac{100 + k}{100}} = \frac{0.5}{0.4} = 1.25 \rightarrow k = 56.25 \rightarrow 57$.

Answer C

3. If the severity distribution has variance $Var[Y] = 0$, then $2670 = n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] = n_0$. If $Var[Y] = 1,500,000$, $E[Y] = 1,000$, then the standard for full credibility of aggregate claims based on number of claims is $n_0 \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] = 2670 \left[1 + \frac{1,500,000}{(1000)^2}\right] = 6675$.

Answer B

4. If the claim number distribution is Poisson, the full credibility standard for aggregate claim costs based on number of claims is $n_0 \times [1 + \frac{Var[Y]}{(E[Y])^2}]$, where $Y$ is the claim size distribution, and $n_0 = (\frac{1.96}{0.05})^2 = 1536.64$. We are given $Var[Y] = 10$. For the compound Poisson aggregate claims distribution, $Var[S] = \lambda E[Y^2] \rightarrow 500 = 10E[Y^2] \rightarrow E[Y^2] = 50$

$$
\begin{array}{l}
\rightarrow (E[Y])^2 = E[Y^2] - Var[Y] = 50 - 10 = 40 \\
\rightarrow n_0 \times [1 + \frac{Var[Y]}{(E[Y])^2}] = (1536.64)(1 + \frac{10}{40}) = 1921.
\end{array}
$$

5. The random variable $X$ has a binomial distribution. Each exposure of $X$ will give some claims. The standard for full credibility based on number of claims (not number of exposures) with the 95% and 1% values, the standard for full credibility is an expected number of claims (sum of the $X$'s) of $(\frac{1.96}{0.01})^2 \times \frac{Var[X]}{E[X]} = (\frac{1.96}{0.01})^2 \times \frac{mq(1-q)}{mq} = 38,416(1 - q)$.

We are told that this number is 34,574. Therefore, $q = 1 - \frac{34,574}{38,416} = .10$.

Answer B

6. $1082.4 \times \frac{Var(S)}{[E(S)]^2} = 108.24 \rightarrow \frac{Var(S)}{[E(S)]^2} = .1$, $1082.4 \times \frac{Var(S)}{E(S)} = 10,824 \rightarrow \frac{Var(S)}{E(S)} = 10$.

Then, $E(S) = \left[\frac{Var(S)}{E(S)}\right] / \frac{Var(S)}{[E(S)]^2} = 10 / 0.1 = 100$, and then $Var(S) = 10E(S) = 1000$.

$1082.4 \times \frac{Var(S)}{[E(S)]^2} \times E(N) = 541.2 \rightarrow E(N) = 5$.

Since $E(S) = E(N) \times E(Y)$, we have $100 = 5E(Y) \rightarrow E(Y) = 20$.

If $N$ is Poisson, then $Var(N) = E(N) = 5$.

Then $Var(S) = E(N) \times E(Y^2) \rightarrow 1000 = 5 \times E(Y^2)$

$\rightarrow E(Y^2) = 200 \rightarrow Var(Y) = E(Y^2) - [E(Y)]^2 = 200 - 20^2 = -200$, which is not possible.

If $Y$ has an exponential distribution, then $Var(Y) = [E(Y)]^2 = 400$.

Then $Var(S) = E(N) \times Var(Y) + Var(N) \times [E(Y)]^2$

$\rightarrow 1000 = 5 \times 400 + Var(N) \times 400 \rightarrow Var(N) = -2.5$, which is not possible.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 461 -->

Section 26 Credibility - Limited Fluctuation Credibility

7. Since $N$ is Poisson, the full credibility standard for estimating the mean of $N$ is either

(i) $1082.4 \times \frac{Var(N)}{[E(N)]^2} = 1082.4 \times \frac{\lambda}{\lambda^2} = \frac{1082.4}{\lambda}$ as the expected number of exposures of $N$ (weeks) needed, or
(ii) $1082.4 \times \frac{Var(N)}{E(N)} = 1082.4 \times \frac{\lambda}{\lambda} = 1082.4$ as the total expected number of claims needed. Since we do not know the value of $\lambda$, the only standard we can apply is (ii).

With 400 claims in 20 weeks, the average number of claims per week (sample mean) is $\bar{N} = \frac{400}{20} = 20$. Using credibility standard (ii) above, the partial credibility factor is

$Z = \sqrt{\frac{400}{1082.4}} = .6079$, and the partial credibility premium is

$Z \times \bar{N} + (1 - Z) \times M = 12.16 + .3921M = P$, where $M$ is the manual premium.

With 500 claims in 30 weeks, the average number of claims per week (sample mean) is $\bar{N} = \frac{500}{30} = 16.6667$. Using credibility standard (ii) above, the partial credibility factor is

$Z = \sqrt{\frac{500}{1082.4}} = .6797$, and the partial credibility premium is

$Z \times \bar{N} + (1 - Z) \times M = 11.33 + .3203M = P - 1.91$, where $M$ is the manual premium.

From the two equations, $12.16 + .3921M = P$ and $11.33 + .3203M = P - 1.91$, we get $M = 15.04$ and $P = 18.04$. Then, with 550 claims in 35 weeks, we have $\bar{N} = \frac{550}{35} = 15.7143$. Using credibility standard (ii) above, the partial credibility factor is

$Z = \sqrt{\frac{550}{1082.4}} = .7128$, and the partial credibility premium is

$Z \times \bar{N} + (1 - Z) \times M = (.7128)(15.7143) + (.2872)(15.04) = 15.52$.

8. (E) is correct. This is the formula at the bottom of page 514 in the Mahler-Dean Credibility study note. Answer E

9. The partial credibility approach sets the credibility factor to be

$Z = \min \left\{\sqrt{n / \left(n_0 \times \frac{Var[X]}{(E[X])^2}\right)}, 1\right\}$. In this example $n_0 = (\frac{1.645}{.05})^2 = 1082.41$.

Based on the original assumption of $X$ being uniform on $[0, \theta]$, and $n = 50$,

we get $Z = \sqrt{50 / \left(1082.41 \times \frac{\theta^2 / 12}{(\theta / 2)^2}\right)} = .3723$. Based on the revised assumption of $X$ being uniform on $[0, 1.2\theta]$, and $n = 75$, we get $Z' = \sqrt{75 / \left(1082.41 \times \frac{1.44\theta^2 / 12}{(1.2\theta / 2)^2}\right)} = .4560$.

$Z' / Z = \sqrt{75 / 50} = \sqrt{1.5}$. Answer D

10. The full credibility standard within $5\%$ of expected number claims per year $90\%$ of the time has $r = .05$ (5%) and $y_{p} = 1.645$ (95th percentile of the standard normal distribution). For the annual claim number distribution being Poisson, the number of claims (not exposures) needed for full credibility is $n_0 = \left(\frac{y_p}{r}\right)^2 = \left(\frac{1.645}{.05}\right)^2 = 1082.41$.

The partial credibility factor is $Z = \sqrt{\frac{\text{actual number of observations}}{\text{number needed for full credibility}}}$. We are told that $Z = .68$, from which we get $\frac{\text{actual number of observations}}{\text{number needed for full credibility}} = (0.68)^2 = 0.462$, so that actual number of observations $= (.462)(1082.41) = 500.5$. 500.5 is the full credibility standard with $r = .1$ and $y_p$, where $500.5 = \left(\frac{y_p}{r}\right)^2 = \left(\frac{y_p}{1}\right)^2 = 100y_p^2$, so that $y_p = \sqrt{5.005} = 2.24$.

From reference to the standard normal table, 2.23 is the 98.71th percentile. Therefore, the probability that the 500 observed claims will satisfy the full credibility standard within $10\%$ of expected number of claims per year is $2 \times (0.9871) - 1 = 0.9742$.

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 462 -->

Section 26 Problem Set Solutions
447

11. (a) (i) $1082.4 \times \frac{Var(Y)}{[E(Y)]^2} = 1082.4 \times \frac{\theta^2 / 12}{[\theta / 2]^2} = 360.8.$
(ii) $1082.4 \times \frac{Var(Y)}{E(Y)} = 1082.4 \times \frac{\theta^2 / 12}{\theta / 2} = 180.4\theta.$
(b) (i) $1082.4 \times \frac{Var(S)}{[E(S)]^2} = 1082.4 \times \frac{\lambda E[Y^2]}{[\lambda E(Y)]^2} = 1082.4 \times \frac{\lambda \theta^2 / 3}{[\lambda \theta / 2]^2} = 1443.2 \times \frac{1}{\lambda}.$
(ii) $1082.4 \times \frac{Var(S)}{E(S)} = 1082.4 \times \frac{\lambda E[Y^2]}{\lambda E(Y)} = 1082.4 \times \frac{\lambda \theta^2 / 3}{\lambda \theta / 2} = 721.6\theta.$
(iii) $1082.4 \times \frac{Var(S)}{[E(S)]^2} \times E[N] = 1443.2 \times \frac{1}{\lambda} \times \lambda = 1443.2.$

12. The full credibility standard based on the number of observations needed is $1082.4 \frac{Var[W]}{(E[W])^2}$ and based on the sum of the observed values it is $1082.4 \frac{Var[W]}{E[W]}$.

From the given information, the sample mean of the observed values is $\bar{W} = \frac{300,000}{350} = 857.14$. The credibility premium based on partial credibility using is $Z\bar{W} + (1 - Z)M$, where $\bar{W} = 857.14$, $M = 1000$ and $Z$ is the partial credibility factor.

Using the credibility standard based on the expected number of observations needed, $Z = \sqrt{\frac{350}{1082.4\frac{Var[W]}{(E[W])^2}}}$, so that $857.14Z + 1000(1 - Z) = 884.40$, from which we get $Z = 0.809$, and therefore $\frac{350}{1082.4\frac{Var[W]}{(E[W])^2}} = 0.654$, so that $\frac{Var[W]}{(E[W])^2} = 0.494$.

Using the credibility standard based on the expected sum of the observed values needed, $Z = \sqrt{\frac{300,000}{1082.4\frac{Var[W]}{E[W]}}}$, so that $857.14Z + 1000(1 - Z) = 887.19$, from which we get $Z = .790$, and therefore $\frac{300,000}{1082.4\frac{Var[W]}{E[W]}} = .623$, so that $\frac{Var[W]}{E[W]} = 445$.

Then, $E[W] = \frac{Var[W] / E[W]}{Var[W] / (E[W])^2} = \frac{445}{0.494} = 901$, and $Var[W] = 401,000$.

13. $1082.4 \times \frac{Var(X + Y)}{[E(X + Y)]^2} = 118.4$ and $1082.4 \times \frac{Var(X + Y)}{E(X + Y)} = 947.1$.

It follows that $E(X + Y) = E(X) + E(Y) = 8.0$.

Since $X$ and $Y$ are Poisson, we have $Var(X) + Var(Y) = 8.0$.

But we also have $Var(X + Y) = 947.1 \times \frac{8}{1082.4} = 7.0$.

From $Var(X + Y) = Var(X) + Var(Y) + 2Cov(X,Y)$, we get $7 = 8 + 2Cov(X,Y)$ so that $Cov(X,Y) = -\frac{1}{2}$.

14. If the severity distribution has variance $Var[Y] = 0$, then $4000 = n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] = n_0$. If $Var[Y] = 1,500,000$, $E[Y] = 1,000$, then the standard for full credibility of aggregate claims based on number of claims is

$$
n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right] = 4,000 \times \left[1 + \frac{1,000,000}{(1000)^2}\right] = 8,000.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 463 -->

448
Section 26 Credibility - Limited Fluctuation Credibility

15. Full credibility standard for $N$ based on number of exposures is
$$
1082.4 \times \frac{V(N)}{[E(N)]^2} = 1082.4 \times \frac{r\beta(1+\beta)}{(r\beta)^2} = 1082.4 \times \frac{1+\beta}{r\beta}.
$$

We are given that $\sqrt{300 / (1082.4 \times \frac{1+\beta}{r\beta})} = .832049$ from which we get $\frac{1+\beta}{r\beta} = .400$.

Full credibility standard for $X$ based on sum of observed values is
$$
1082.4 \times \frac{V(X)}{E(X)} = 1082.4 \times \frac{\theta^2}{\theta} = 1082.4\theta.
$$

We are given that $\sqrt{1,000,000 / (1082.4\theta)} = .607906$ from which we get $\theta = 2500.0$.

Full credibility standard for $S$ based on number of exposures is
$$
1082.4 \times \frac{V(S)}{[E(S)]^2} = 1082.4 \times \frac{r\beta\theta^2 + r\beta(1+\beta)\theta^2}{(r\beta\theta)^2} = 1082.4 \times \frac{2+\beta}{r\beta}.
$$

We are given that $\sqrt{400 / (1082.4 \times \frac{2+\beta}{r\beta})} = .889883$ from which we get $\frac{2+\beta}{r\beta} = .46667$.

Using the equations $\frac{1+\beta}{r\beta} = .400$ and $\frac{2+\beta}{r\beta} = .46667$, we get $\beta = 5$ and $r = 3$.

The full credibility standard applied to $S$ based on the sum of observed values has a standard of $1082.4 \times \frac{V(S)}{E(S)} = 1082.4 \times \frac{r\beta\theta^2 + r\beta(1+\beta)\theta^2}{r\beta\theta} = 1082.4[\theta + (1+\beta)\theta] = 18,942,000$.

With observed value sum 12,000,000, the partial credibility factor is $\sqrt{\frac{12,000,000}{18,942,000}} = 0.796$.

16. For the compound Poisson distribution $S$ with Poisson parameter $\lambda$ and severity distribution $X$, the expected number of claims needed for full credibility is
$$
\left(\frac{1.96}{0.1}\right)^2 \times \frac{Var[S]}{(E[S])^2} \times E[N] = (384.16) \times \frac{\lambda E[X^2]}{(\lambda E[X])^2} \times \lambda = 384.16 \times \frac{\alpha + 1}{\alpha}.
$$

Since we have no way of finding $\alpha$, we cannot determine the number of expected claims needed for full credibility.

Answer E

17. We are using the full credibility standard based on the number of claims needed for full credibility of aggregate losses of a compound distribution $S$. This standard is
$$
\left(\frac{1.96}{0.1}\right)^2 \times \frac{Var[S]}{(E[S])^2} \times E[N]
$$
where $S$ is aggregate losses and $N$ is the frequency distribution (negative binomial in this case). The factor 1.96 comes from the 95% probability requirement (1.96 is the 97.5-percentile of the standard normal). With a severity random variable $Y$, the mean of the compound distribution $S$ is $E[S] = E[N] \times E[Y]$
and the variance is $Var[S] = E[N] \times Var[Y] + Var[N] \times (E[Y])^2$.

For this problem, $E[N] = r\beta = 3r$ and $Var[N] = r\beta(1+\beta) = 12r$,
$$
E[Y] = (1)(0.4) + (10)(0.4) + (100)(0.2) = 24.4,
$$
$$
E[Y^2] = (1)^2(04) + (10)^2(0.4) + (100)^2(0.2) = 2040.4,
$$
and
$$
Var[Y] = 2040.4 - (24.4)^2 = 1445.04.
$$

Then, $E[S] = (3r)(24.4) = 73.2r$ and $Var[S] = (3r)(1445.04) + (12r)(24.4)^2 = 11,479.44r$.

The standard for full credibility becomes $(384.16) \times \frac{11,479.44r}{(73.2r)^2} \times (3r) = 2469.1$.

The expected number of claims needed is at least 2470.

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 464 -->

Section 26 Problem Set Solutions
449

18. $N$ (number of claims) is Poisson and we are told that the standard for full credibility for $N$ based on total number of claims (not total number of exposures of $N$) is 2000. This standard is $\left(\frac{z_p}{0.03}\right)^2 \times \frac{Var[N]}{E[N]} = 2000$.

Since $N$ is Poisson, we have $Var[N] = E[N]$, so that $(\frac{z_p}{0.03})^2 = 2000$.

Note that $z_p$ is the standard normal value such that $P(-z_p < Z < z_p) = p$.

Note also that in the first part of this problem we are applying limited fluctuation credulity to the claim number random variable $N$. In the second part of the problem, we are applying credibility to the compound aggregate claims distribution $S$ (with frequency $N$ and severity $X$ that is uniform from 0 to 10,000). The standard applied to $S$ has "closeness" parameter 5% and the same probability $p$.

The standard is based on expected number of claims (not expected exposures of $S$), and that standard is $(\frac{z_p}{0.05})^2 \times \frac{Var[S]}{(E[S])^2} \times E[N]$. Since $N$ is Poisson, $Var[S] = E[N] \times E[X^2]$, and using $E[S] = E[N] \times E[X]$, the standard becomes $(\frac{z_p}{0.05})^2 \times \frac{E[X^2]}{(E[X])^2}$.

From $(\frac{z_p}{0.03})^2 = 2000$ we get $z_p^2 = 1.8$, and from the uniform distribution for $X$ we get $E[X] = 5000$, $E[X^2] = \frac{10,000^2}{3}$.

The expected number of claims needed for full credibility of $S$ under this standard is

$$
\left(\frac {z _ {p}}{0 . 0 5}\right) ^ {2} \times \frac {E [ X ^ {2} ]}{(E [ X ]) ^ {2}} = \frac {1 . 8}{(0 . 0 5) ^ {2}} \times \frac {1 0 , 0 0 0 ^ {2} / 3}{(5 0 0 0) ^ {2}} = 9 6 0.
$$

Answer B

19. When considering the compound Poisson aggregate claims distribution $S$ with claim size distribution $Y$, we have three ways of setting the standard for full credibility:

(i) the number of exposures (periods of $S$) is $\geq n_0 \times \frac{1}{\lambda} \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$
(ii) the number of claims is $\geq n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$, or
(iii) the aggregate amount of claims is $\geq n_0 \times \left[E[Y] + \frac{Var[Y]}{E[Y]}\right]$.

We do not know $\lambda$ or $E[Y]$ in this case, and therefore (i) and (iii) cannot be used. We are given that $Y$ has coefficient of variation 3, so that $\frac{\sqrt{Var[Y]}}{E[Y]} = 3$, and $\frac{Var[Y]}{(E[Y])^2} = 9$, and we can use standard (ii). The credibility criterion has $n_0 = \left(\frac{y_p}{r}\right)^2 = \left(\frac{1.96}{0.05}\right)^2 = 1536.64$, since $p = 0.95$ and $r = 0.05$. The standard for full credibility is $1536.64(1 + 9) = 15,366.4$ as the number of claims needed. Since only 1000 claims occurred in the first year, we have not met the standard for full credibility, and we apply the method of partial credibility.

The credibility factor $Z$ is $Z = \min \left\{ \sqrt{\frac{1000}{15,366.4}}, 1 \right\} = .255$.

We are trying to determine the credibility premium for aggregate claims for the second year. We have only one exposure for aggregate claims, that being the first year, $\text{so}\bar{s} = 6.75$ million. The manual premium is given to be $M = 5$ million. The credibility premium for the second year is $Z \times \bar{s} + (1 - Z) \times M = (.255)(6,750,000) + (.745)(5,000,000) = 5,446,250$.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 465 -->

450
Section 26 Credibility - Limited Fluctuation Credibility

20. The random variable being analyzed for the full credibility standard is the aggregate losses $S$, which is modeled as a compound distribution. The frequency $N$ is defined in Bayesian form with a gamma prior distribution for $\lambda$, and a claim number distribution that is Poisson with mean $\lambda$. This combination results in a negative binomial marginal distribution for $N$, with $r = \alpha = 1.5$, and $\beta = \theta = 0.2$. The severity distribution $Y$ is exponential with mean 5000. The full credibility standard is based on $n_0 = 1082.41 = \left(\frac{1.645}{.05}\right)^2$ (from the 5% "closeness" and 90% probability requirements). There are 3 equivalent standard for full credibility for a compound distribution. The standard can be described in terms

(i) the number of exposures (observations) of $S$ needed, or
(ii) the aggregate amount of claims (sum of $S_{i}$'s) needed, or
(iii) the total number of claims needed.

We are asked to find the expected number of claims required for full credibility. This is standard (iii). For the compound distribution $S$ with frequency $N$ and severity $Y$, the full credibility standard based on number of claims required is $n_0 \times \frac{Var[N] \times (E[Y])^2 + E[N] \times Var[Y]}{E[N] \times (E[Y])^2}$. In this example, $E[N] = r\beta = .3$, $Var[N] = r\beta(1 + \beta) = .36$, $E[Y] = 5000$, $Var[Y] = 5000^2$. The number of claims needed for full credibility is $(1082.41) \times \frac{(.36)(5000)^2 + (.3)(5000^2)}{(.3) \times (5000)^2} = 2,381$. Note that $S$ does not have a compound Poisson distribution, since $N$ is not Poisson. Also, note that since $Y$ had an exponential distribution, the factor $5000^2$ canceled in the numerator and denominator (the exponential mean could have been any number and the resulting full credibility standard would have been the same).

21. The random variable for which we are finding full credibility $S$ has a compound distribution with frequency distribution $N$ that is Poisson and severity distribution $Y$ that is Pareto. There are three possible full credibility standards for a compound distribution. The standard based on expected number of claims is $n_0 \times \frac{Var[S]}{E[Y] \times E[S]}$. If $S$ has a compound Poisson distribution, then this expression becomes $n_0 \times \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$. In this example, $n_0 = \left(\frac{1.645}{0.02}\right)^2 = 6765.1$ (1.645 is from the 90% probability requirement). Also, $E[Y] = \frac{\theta}{\alpha - 1} = 0.1$, $E[Y^2] = \frac{2\theta^2}{(\alpha - 1)(\alpha - 2)} = .025$, so that $Var[Y] = .025 - (0.1)^2 = .015$. The expected number of claims needed for full credibility is $6765.1 \times [1 + \frac{.015}{(0.1)^2}] = 16,913$.

Answer E

22. $X$ is the random variable to which credibility is applied.

Since $X$ compound distribution, there are three possible standards for full credibility:

(i) based on number of exposures of $X$, with full credibility standard $n_0 \times \frac{Var[X]}{(E[X])^2}$;
(ii) based on aggregate amount of all claims (sum of observed $X_{i}$'s), with full credibility standard $n_0 \times \frac{Var[X]}{E[X]}$; and
(iii) based on total number of claims (sum of the $N_{i}$'s) with full credibility standard $n_0 \times \frac{Var[X]}{(E[X])^2} \times E[N]$.

In order to apply these full credibility standards to determine the partial credibility factor, we need to know the number of exposures of $X$ for standard (i), the sum of the observed $X$'s for standard (ii), and the total number of claims for standard (iii).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 466 -->

Section 26 Problem Set Solutions
451

The information only tells us that we have 2500 observed $X_{i}$'s, but we don't know the sum of them or the total number of claims that occurred from these 2500 $X_{i}$'s (each $X_{i}$ has a compound distribution, and will have an $N_{i}$, the number of claims for that $X_{i}$). Our only option is to use standard 1. The number of exposures of $X$ needed for full credibility is $n_0 \times \frac{Var[X]}{(E[X])^2}$. To be within $5\%$ of aggregate losses $90\%$ of the time the value of $n_0$ is

$n_0 = \left(\frac{1.945}{0.05}\right)^2 = 1082.41$. Each $X_i$ has a compound distribution with

$E[X] = E[N] \times E[Y] = (r\beta)\left(\frac{\theta}{\alpha - 1}\right) = (2)(0.2)\left(\frac{1000}{3 - 1}\right) = 200,$

and $Var[X] = Var[N] \times (E[Y])^2 + E[N] \times Var[Y]$.

For the negative binomial, $Var[N] = r\beta(1 + \beta) = .48$, and for the Pareto,

$Var[Y] = E[Y^2] - (E[Y])^2 = \frac{2\theta^2}{(\alpha - 1)(\alpha - 2)} - \left(\frac{\theta}{\alpha - 1}\right)^2 = 750,000.$

Then $Var[X] = (0.48)(500)^2 + (0.4)(750,000) = 420,000.$

The number of exposures of $X$ needed for full credibility is $1082.41 \times \frac{420,000}{(200)^2} = 11,365.3$.

The partial credibility factor based on 2500 exposures is $\sqrt{\frac{2500}{11,365.3}} = .47$.

Answer C

23. Since $N$ has a Poisson distribution, the standard for full credibility for number of claims $N$ is $\left(\frac{2.327}{0.05}\right)^2 = 2166$. If this number is used as the number of claims needed for the standard for full credibility for total claim costs $S$, then $\left(\frac{y}{r}\right)^2 \times \left[1 + \frac{Var[X]}{(E[X])^2}\right] = 2166$, where $X$ is the severity distribution. $E[X] = \int_{1}^{\infty} y \times \frac{5}{2} \times y^{-7/2} dy = \frac{5}{3}$, $E[X^2] = \int_{1}^{\infty} y^2 \times \frac{5}{2} \times y^{-7/2} dy = 5 \rightarrow Var[X] = 5 - \left(\frac{5}{3}\right)^2 = \frac{20}{9}$.

Since we want total claims to be within $100r\%$ of total expected claims $95\%$ of the time, we have $\left(\frac{1.96}{r}\right)^2 \left[1 + \frac{20/9}{(5/3)^2}\right] = 2166 \rightarrow r = .0565$.

Answer C

24. The standard based on number of exposures for the compound Poisson distribution $S$ is $n_0 \times \frac{Var[S]}{(E[S])^2} = n_0 \times \frac{1}{\lambda} \left[1 + \frac{Var[Y]}{(E[Y])^2}\right]$.

For the gamma distribution $Y$, we have $E[Y] = \alpha \theta$ and $Var[Y] = \alpha \theta^2$.

The standard becomes $n_0 \times \frac{1}{\lambda} \left[1 + \frac{\alpha \theta^2}{(\alpha \theta)^2}\right] = n_0 \times \frac{1}{\lambda} \left[1 + \frac{1}{\alpha}\right] = n_0 \times \frac{1}{1} \left[1 + \frac{1}{1}\right] = 2n_0 = c$.

If $\lambda, \alpha$, and $\theta$ are doubled, then the standard becomes

$$
n_0 \times \frac{1}{2\lambda} \left[1 + \frac{1}{2\alpha}\right] = n_0 \times \frac{1}{2} \left[1 + \frac{1}{2}\right] = \frac{3}{4} n_0 = \frac{3}{8} c.
$$

Answer A

25. The claim amount distribution is irrelevant in establishing the standard for full credibility for expected number of claims. With a Poisson claim number distribution, the standard for full credibility of expected number of claims is $n_0 = \left(\frac{9y}{r}\right)^2$. In this question, with $p = 0.95$ and $r = 0.05$, $n_0 = \left(\frac{1.96}{0.05}\right)^2 = 1536.64$. The number of expected claims needed for $60\%$ credibility is $k$ where $\sqrt{\frac{k}{1536.64}} = .6$, so that $k = 553.2$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 467 -->

452
Section 26 Credibility - Limited Fluctuation Credibility

26. Class I: $1082.41 = \left(\frac{1.645}{.05}\right)^2 \times \frac{\sigma_I^2}{(100)^2} \rightarrow \sigma_I^2 = 10,000 = E[X_I^2] - (100)^2$

$$
\rightarrow E[X_I^2] = 20,000.
$$

Class II: $1082.41 = \left(\frac{1.645}{.05}\right)^2 \times \frac{\sigma_{II}^2}{(200)^2} \rightarrow \sigma_{II}^2 = 40,000 = E[X_{II}^2] - (200)^2$

$$
\rightarrow E[X_{II}^2] = 80,000.
$$

For the combined portfolio of policies, the loss per insured is $X$, is a mixture of $X_I$ and $X_{II}$, with $\frac{2}{3}$ and $\frac{1}{3}$ weighting applied, respectively. Then $E[X] = \left(\frac{2}{3}\right)(100) + \left(\frac{1}{3}\right)(200) = \frac{400}{3}$ and $E[X^2] = \left(\frac{2}{3}\right)(20,000) + \left(\frac{1}{3}\right)(80,000) = 40,000$, so that $Var[X] = 40,000 - \left(\frac{400}{3}\right)^2 = \frac{200,000}{9}$. The full credibility standard for $X$ is $\left(\frac{1.645}{.05}\right)^2 \times \frac{Var[X]}{(E[X])^2} = \left(\frac{1.645}{.05}\right)^2 \times \frac{200,000/9}{(400/3)^2} = 1353$.

Answer E

27. The partial credibility factor is $Z = \min \left\{ \sqrt{\frac{n}{A}}, 1 \right\}$, where $A$ is the standard for full credibility and $n$ is the observed value for that standard. For the compound Poisson distribution, the three versions of the standard for full credibility are

(a) $n_0 \times \frac{1}{\lambda} \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right]$, standard based on exposure periods observed,

(b) $n_0 \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right]$, standard based on number of claims observed,

(c) $n_0 \times \left[ E[Y] + \frac{Var[Y]}{E[Y]} \right]$, standard based on total amount of claims observed.

In this case,

$$
n_0 = \left(\frac{1.96}{.1}\right)^2 = 384.16, \lambda = 10, E[Y] = e^{\mu + \frac{1}{3}\sigma^2} = 4.4817,
$$

$$
Var[Y] = E[Y^2] - (E[Y])^2 = e^{2\mu + 2\sigma^2} - (e^{\mu + \frac{1}{3}\sigma^2}) = 34.513.
$$

The standards are (a) 104.4, (b) 1044, (c) 4685.

With 60 exposures, we get $Z_a = \sqrt{\frac{60}{104.4}} = 0.758$.

With 700 claims we get $Z_b = \sqrt{\frac{700}{1044}} = 0.819$.

With total claims of 3000 we get $Z_c = \sqrt{\frac{3000}{4685}} = .800$. $Z_a < Z_c < Z_b$.

Answer B

28. When the claim number distribution is Poisson, the standard for full credibility for aggregate claims per period based on number of claims is $n_0 \times \left[ 1 + \frac{Var[Y]}{(E[Y])^2} \right] = n_0 \times \left[ \frac{E[Y^2]}{(E[Y])^2} \right]$, where $Y$ is the claim amount random variable. For the lognormal, $E[Y] = \exp(\mu + \frac{1}{3}\sigma^2)$ and $E[Y^2] = \exp(2\mu + 2\sigma^2)$. Therefore,

$$
6600 = n_0 \times \frac{\exp(2\mu + 2\sigma^2)}{[\exp(\mu + \frac{1}{3}\sigma^2)]^2} = n_0 e^{\sigma^2} = n_0 e^4 \rightarrow n_0 = 120.9.
$$

Since $n_0 = \left(\frac{y}{6.1}\right)^2$, we have $y = 1.10$. But $y$ is the $\frac{1 + P}{2}$-percentile of the standard normal distribution. From the normal table, we have $P[W < 1.10] = 0.8643 - \frac{1 + P}{2}$, where $W$ is standard normal. Therefore, $P = 0.73$.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 468 -->

Section 26 Problem Set Solutions
453

29. The full credibility standard based on the number of observations needed is $1082.4 \frac{Var[W]}{(E[W])^2}$ and based on the sum of the observed values it is $1082.4 \times \frac{Var[W]}{E[W]}$. From the given information, the sample mean of the observed values is $\bar{W} = \frac{300,000}{350} = 857.14$. The credibility premium based on partial credibility is $Z\bar{W} + (1 - Z)M$, where $\bar{W} = 857.14$, and $M = 1000$. Using the credibility standard based on the expected number of observations, $Z = \sqrt{\frac{350}{1082.4} \frac{Var[W]}{(E[W])^2}}$, so that $857.14Z + 1000(1 - Z) = 884.40$, from which we get $Z = .809$, and therefore $\frac{350}{1082.4 \frac{Var[W]}{(E[W])^2}} = .654$, so that $\frac{Var[W]}{(E[W])^2} = 0.494$. Using the credibility standard based on the expected sum of the observed values needed, $Z = \sqrt{\frac{300,000}{1082.4 \frac{Var[W]}{E[W]}}}$ so that $857.14Z + 1000(1 - Z) = 887.19$, and then $Z = .790$. Therefore $\frac{300,000}{1082.4 \frac{Var[W]}{E[W]}} = 0.623$, so that $\frac{Var[W]}{E[W]} = 445$. Then, $E[W] = \frac{Var[W] / E[W]}{Var[W] / (E[W])^2} = \frac{445}{0.494} = 901$.

Answer C

30. Since $N$ is Poisson, the full credibility standard for estimating the mean of $N$ is either

(i) $1082.4 \times \frac{Var(N)}{[E(N)]^2} = 1082.4 \times \frac{\lambda}{\lambda^2} = \frac{1082.4}{\lambda}$ as the expected number of exposures of $N$ (weeks) needed, or
(ii) $1082.4 \times \frac{Var(N)}{E(N)} = 1082.4 \times \frac{\lambda}{\lambda} = 1082.4$ as the total expected number of claims needed.

Since we do not know the value of $\lambda$, the only standard we can apply is (ii).

With 400 claims in 20 weeks, the average number of claims per week (sample mean) is $\bar{N} = \frac{400}{20} = 20$. Using credibility standard (ii) above, the partial credibility factor is $Z = \sqrt{\frac{400}{1082.4}} = .6079$, and the partial credibility premium is $Z \times \bar{N} + (1 - Z) \times M = 12.16 + .3921M = P$, where $M$ is the manual premium.

With 500 claims in 30 weeks, the average number of claims per week (sample mean) is $\bar{N} = \frac{500}{30} = 16.6667$.

Using credibility standard (ii) above, the partial credibility factor is $Z = \sqrt{\frac{500}{1082.4}} = .6797$, and the partial credibility premium is $Z \times \bar{N} + (1 - Z) \times M = 11.33 + .3203M = P - 1.91$, where $M$ is the manual premium.

From the two equations, $12.16 + .3921M = P$ and $11.33 + .3203M = P - 1.91$, we get $M = 15.04$ and $P = 18.04$. Then, with 550 claims in 35 weeks, we have $\bar{N} = \frac{550}{35} = 15.7143$. Using credibility standard (ii) above, the partial credibility factor is $Z = \sqrt{\frac{550}{1082.4}} = .7128$, and the partial credibility premium is $Z \times \bar{N} + (1 - Z) \times M = 11.20 + (.2872)(15.04) = 15.52$.

Answer E

31. The distribution types are irrelevant in this question.

From (iii) we have $1082.41 \times \frac{Var[N]}{(E[N])^2} = 72$ and from (iv) we have $1082.41 \times \frac{Var[N]}{E[N]} = 4320$. It follows that $E[N] = 60$.

From (v) we have $1082.41 \times \frac{Var[S]}{(E[S])^2} = 22$. It follows that the full credibility standard for $S$ based on total number of claims is $1082.41 \times \frac{Var[S]}{(E[S])^2} \times E[N] = 22 \times 60 = 1320$.

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 469 -->

Section 26 Credibility - Limited Fluctuation Credibility

32. The probability function for  $X$  is  $P[X = k] = (1 - p)^{k - 1} \times p$ .

If  $Y = X - 1$ , then  $P[Y = j] = P[X = j + 1] = (1 - p)^j \times p$ , which has a negative binomial distribution with  $r = 1$  (a geometric distribution) and  $\frac{\beta}{1 + \beta} = 1 - p$ , or  $p = \frac{1}{1 + \beta}$  and  $\beta = \frac{1 - p}{p}$ .

Then  $E[Y] = \beta = \frac{1 - p}{p}$  and  $Var[Y] = \beta (1 + \beta) = \frac{1 - p}{p^2}$ .

Then  $E[X] = E[Y] + 1$  and  $Var[X] = Var[Y] = \frac{1 - p}{p^2}$ .

The full credibility standard for  $X$  for number of exposures of  $X$  is

$$
1 0 8 2. 4 \times \frac {V a r [ X ]}{(E [ X ]) ^ {2}} = 1 0 8 2. 4 \times \left(\frac {1 - p}{p ^ {2}}\right) / \left(\frac {1}{p}\right) ^ {2} = 1 0 8 2. 4 (1 - p).
$$

Answer A

33. The full credibility standard for the sum of the  $X$ 's (total number of wins) is

$$
\left(\frac {1 . 9 6}{. 0 5}\right) ^ {2} \times \frac {V a r [ X ]}{E [ X ]} = \left(\frac {1 . 9 6}{. 0 5}\right) ^ {2} \times \frac {. 5 1 \times . 4 9}{. 5 1} = 7 5 3.
$$

Answer E

![img-0.jpeg](_assets/Section 26 Limited Fluctuation Credibility/p469-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
