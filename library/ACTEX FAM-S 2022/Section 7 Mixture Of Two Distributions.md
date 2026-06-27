<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 7 Mixture Of Two Distributions -->



<!-- page 100 -->

# Section 7

## Mixture Of Two Distributions

The material in this section relates to Section 4.2.3 of “Loss Models”. The suggested time frame for this section is 2 hours. The topic of distribution mixtures is not mentioned in the learning objectives for the FAM exam but all of Chapter 4 of “Loss Models” is listed in the reference reading.

### 7.1 Mixture of Two Distributions

We begin with a formal algebraic definition of how a mixture of two distributions is constructed, and later we will look at how a mixture distribution is described by general reasoning.

Given random variables $X_1$ and $X_2$, with pdf’s or pf’s $f_{X_1}(x)$ and $f_{X_2}(x)$, and given $0 < a < 1$, we construct the random variable $Y$ with pdf

$$
f_Y(y) = a \times f_{X_1}(y) + (1 - a) \times f_{X_2}(y) \tag{7.1}
$$

$Y$ is called a mixture distribution or a two-point mixture of the distributions of $X_1$ and $X_2$. ☑

The two-point mixture random variable $Y$ can also be defined in terms of the cdf,

$$
F_Y(y) = a \times F_{X_1}(y) + (1 - a) \times F_{X_2}(y) \tag{7.2}
$$

$X_1$ and $X_2$ are the component distributions of the mixture, and the factors $a$ and $1 - a$ are referred to as mixing weights. It is important to understand that we are not adding $aX_1$ and $(1 - a)X_2$, $Y$ is not a sum of random variables. $Y$ is defined in terms of a pdf (or cdf) that is a weighted average of the pdf’s (or cdf’s) of $X_1$ and $X_2$. We are adding $af_{X_1}$ and $(1 - a)f_{X_2}$ to get $f_Y$.

Example 7.1. ☑ As a simple illustration of a mixture distribution, consider two bowls. Bowl A has 5 balls with the number 1 on them and 5 balls with the number 2 on them, and bowl B has 3 balls with the number 1 and 7 balls with the number 2. Let $X_1$ denote the number on a ball randomly chosen from bowl A, and let $X_2$ denote the number on a ball randomly chosen from bowl B. The probability functions of $X_1$ and $X_2$ are

$$
f_{X_1}(1) = f_{X_1}(2) = 0.5 \text{ and } f_{X_2}(1) = 0.3, \quad f_{X_2}(2) = 0.7.
$$

Suppose we create the mixture distribution with mixing weights $a = 0.5$ and $1 - a = 0.5$. The mixture distribution $Y$ has probability function $f_Y(1) = 0.5 \times 0.5 + 0.5 \times 0.3 = 0.4$, $f_Y(2) = 0.5 \times 0.5 + 0.5 \times 0.7 = 0.6$.

Note that the outcomes (ball numbers) of the mixture distribution $Y$ come from the possible outcomes of the component distributions $X_1$ and $X_2$. ☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 101 -->

86

Section 7 Mixture Of Two Distributions

An alternative way of looking at this mixture distribution is by means of conditioning on a “parameter”. This will be important when we look at continuous mixing. The parameter approach to describe the mixture distribution in Example 7.1 is as follows.

Suppose that a fair coin is tossed. If the toss is a head, a ball is chosen at random from bowl A and if the toss is a tail, a ball is chosen at random from bowl B. We define the random variable $Z$ to be the number on the ball. We will see that $Z$ has the same distribution as the mixture distribution labeled $Y$ above.

The random variable $Z$ can be interpreted as follows. Consider the 2-point random variable $\Theta$, for which $\Theta = \text{Bowl A}$ if the coin toss is a head, and $\Theta = \text{Bowl B}$ if the toss is a tail. Then $P(\Theta = A) = P(\Theta = B) = .5$ (since the coin is fair). $\Theta$ is used to indicate which bowl the ball will be chosen from depending on the outcome of the coin toss.

If the toss is a head, the bowl is A, and then $Z$ has the $X_{1}$ distribution for the number on the ball, so $f_{X_1}(1) = P(Z = 1|\Theta = A) = 0.5$ and $f_{X_1}(2) = P(Z = 2|\Theta = A) = 0.5$. In a similar way, if the toss is a tail, the bowl is B, and then $Z$ has the $X_{2}$ distribution for the number on the ball, so $f_{X_2}(1) = P(Z = 1|\Theta = B) = 0.3$ and $f_{X_2}(2) = P(Z = 2|\Theta = B) = 0.7$.

$Z$ is described as a combination of two conditional distributions based on the parameter $\Theta$.

To find the overall, or unconditional distribution of $Z$, we use some basic rules of probability. Since $\Theta$ must be A or B, we can think of bowl B as the “complement” of bowl A, and then

$$
\begin{aligned}
P(Z = 1) &amp;= P[(Z = 1) \cap (\Theta = A)] + P[(Z = 1) \cap (\Theta = B)] \\
&amp;= P(Z = 1|\Theta = A) \times P(\Theta = A) + P(Z = 1|\Theta = B) \times P(\Theta = B) \\
&amp;= 0.5 \times 0.5 + 0.5 \times 0.3 = 0.4
\end{aligned}
$$

We have used the rule $P(C) = P[C \cap D] + P[C \cap D'] = P(C|D) \times P(D) + P(C|D') \times P(D')$.

This shows that the distribution of $Z$ is the same as the mixture distribution $Y$ in Example 7.1. The mixing weights for the two bowls are the probabilities of the coin indicating bowl A or bowl B.

## Language used on exam questions that identifies a mixture distribution

There is some typical language that is used in exam questions that indicates that a mixture of distributions is being considered. This language will be illustrated using the distributions involved in the bowl example.

Suppose that we are told that there are two types of individuals. Type A individuals have a mortality probability of .5 (and survival probability of .5) in the coming year, and Type B individuals have a mortality probability of .3 in the coming year. In a large group of these individuals, 50% are Type A and 50% are Type B. An individual is chosen at random from the group. We want to find this randomly chosen individual’s mortality probability.

We can use the usual rules of conditional probability to formulate this probability, just as above:

$$
\begin{aligned}
P(\text{dying this year}) &amp;= P(\text{dying} \cap \text{Type A}) + P(\text{dying} \cap \text{Type B}) \\
&amp;= P(\text{dying}|\text{Type A}) \times P(\text{Type A}) + P(\text{dying} \cap \text{Type B}) \times P(\text{Type B}) \\
&amp;= 0.5 \times 0.5 + 0.5 \times 0.3 = 0.4.
\end{aligned}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 102 -->

7.1 Mixture of Two Distributions
87

This is exactly $f_{Y}(1) = f_{X_{1}}(1) \times a + f_{X_{2}}(1) \times (1 - a)$ where “1” corresponds to the event of dying within the year. Note that the phrase “50% are Type A” is interpreted as meaning that if an individual is chosen from the large group, the probability of being Type A is 0.5. This is language that is often used in exam questions to indicate a mixture.

## Mixture of a discrete and a continuous distribution

In Section 2 of this study guide we looked at “mixed distributions”. In that section, a mixed distribution referred to a random variable that was continuous on part of its probability space and also had one or more discrete points. The concept of mixed distribution just introduced in this section can be used to describe the Section 2 type of mixed distribution. The following example uses the example from Section 2 to illustrate this.

Example 7.2. Suppose that $X$ is defined in the following piecewise way: $X$ has a discrete point of probability of .5 at $X = 0$, and on the interval (0,1) $X$ is a continuous random variable with density function $f(x) = x$ for $0 < x < 1$, and $X$ has no density or probability elsewhere. Show that this random variable can be described as a mixture of two distributions with appropriate definitions for component distributions $X_{1}, X_{2}$ and mixing weights $a$ and $1 - a$.

### Solution.

Let $X_{1} = 0$ be a constant (not actually a random variable, sometimes called a degenerate random variable), so that $f_{X_1}(0) = P(X_1 = 0) = 1$ and $f_{X_1}(x) = 0$ for $x\neq 0$.

Let $X_{2}$ be continuous on $(0,1)$ with pdf $f_{X_2}(x) = 2x$.

With mixing weights of $a = 0.5$ and $1 - a = 0.5$, using the definition of the mixture of two distributions, we have the mixed random variable $Y$ satisfying

$$
\begin{array}{l}
f_{Y}(0) = a \times f_{X_{1}}(0) + (1 - a) \times f_{X_{2}}(0) = (0.5)(0.1) + 0 = 0.5, \text{ and} \\
f_{Y}(x) = a \times f_{X_{1}}(x) + (1 - a) \times f_{X_{2}}(x) = 0.5 \times 0 + 0.5 \times 2x = x \text{ for } 0 < x < 1.
\end{array}
$$

We should be a little careful about the situation in Example 7.2. When we are mixing discrete probability points with a continuous density, for any particular discrete point we always assign a probability of 0 at that point for any continuous component distribution. For instance, in Example 7.2, if $X_{1}$ was at the single point 0.4, then $f_{X_1}(0.4) = 1$ and $f_{X_1}(x) = 0$ elsewhere, and for the mixture distribution, then $f_{Y}(0.4) = 0.5 \times 1 = 0.5$ (we do not add $0.5 \times f_{X_2}(0.4)$).

## Some important relationships for mixture distributions

We have already seen the defining relationships

$$
f_{Y}(y) = a f_{X_{1}}(y) + (1 - a) f_{X_{2}}(y)
$$

and

$$
F_{Y}(y) = a F_{X_{1}}(y) + (1 - a) F_{X_{2}}(y).
$$

We can interpret these relationships by saying that the pdf and cdf of $Y$ are weighted averages of the component pdf’s and cdf’s. This weighted average interpretation can be applied to a number of other distribution related quantities.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 103 -->

Section 7 Mixture Of Two Distributions

- if $C$ is any event related to $Y$, then $P(C) = a \times P_{X_1}(C) + (1 - a) \times P_{X_2}(C)$; (7.3)
$P_{X_1}(C)$ is the event probability based on random variable $X_1$, and the same for $X_2$
- If $g$ is any function (that doesn't involve the parameters of $Y$), then (7.4)
$$
E[g(Y)] = a \times E[g(X_1)] + (1 - a) \times E[g(X_2)]
$$

The justification for this relationship follows from the form of the mixed density;

$$
\begin{array}{l}
E[g(Y)] = \int g(y) f_Y(y) \, dy = \int g(y) \times [a \times f_{X_1}(y) + (1 - a) \times f_{X_2}(y)] \, dy \\
= a \times \int g(y) \times f_{X_1}(y) \, dy + (1 - a) \times \int g(y) \times f_{X_2}(y) \, dy \\
= a \times E[g(X_1)] + (1 - a) \times E[g(X_2)]
\end{array}
$$

Some of the important examples of these weighted average relationships are:

Interval Probability: the event $C$ is $c < Y \leq d$

$$
P(c < Y \leq d) = a \times P(c < X_1 \leq d) + (1 - a) \times P(c < X_2 \leq d) \tag{7.5}
$$

$k$th moment of $Y$: the function $g$ is $g(Y) = Y^k$

$$
E[Y^k] = a \times E[X_1^k] + (1 - a) \times E[X_2^k] \tag{7.6}
$$

## 7.2 Formulating a Mixture Distribution as a Combination of Conditional Distributions

The relationships above can also be formulated as applications of probability rules involving conditional probability and conditional expectation.

(i) For any random variable $Y$ and event $D$,

$$
f_Y(y) = f(y|D) \times P(D) + f(y|D') \times P(D') \tag{7.7}
$$

(ii) For any events $C$ and $D$,

$$
P[C] = P[C \cap D] + P[C \cap D'] = P[C|D] \times P[D] + P[C|D'] \times P[D']. \tag{7.8}
$$

(iii) For any random variable $Y$ and any event $D$,

$$
E[Y] = E[Y|D] \times P[D] + E[Y|D'] \times P[D'] \tag{7.9}
$$

We can define the random variable $\Theta$ to be 1 or 2, indicating whether or not event $D$ has occurred, so $\Theta = 1 \equiv D$ has occurred, and $\Theta = 2 \equiv D'$ has not occurred.

We can think of $X_1$ as the conditional distribution of $Y$ given $\Theta = 1$ (event $D$) and we can think of $X_2$ as the conditional distribution of $Y$ given $\Theta = 2$ (event $D'$), so that

$$
f(y|D) = f(y|\Theta = 1) = f_{X_1}(y) \quad \text{and} \quad f(y|D') = f(y|\Theta = 2) = f_{X_2}(y).
$$

The cdf, pdf and expectation of $Y$ are adaptations of the conditional probability rules above. For instance, the mean of the mixed distribution is the "mixture of the means" of the component distributions.

$$
E[Y] = E[Y|\Theta = 1] \times P[\Theta = 1] + E[Y|\Theta = 2] \times P[\Theta = 2] = E[X_1] \times a + E[X_2] \times (1 - a).
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 104 -->

7.3 The Variance of a Mixed Distribution IS (usually) NOT the Weighted Average of the Variances
89

Example 7.3. A collection of insurance policies consists of two types. 25% of policies are Type 1 and 75% of policies are Type 2. For a policy of Type 1, the loss amount per year follows an exponential distribution with mean 200, and for a policy of Type 2, the loss amount per year follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 200$. For a policy chosen at random from the entire collection of both types of policies, find the probability that the annual loss will be less than 100, and find the average loss.

**Solution.**

The two types of losses are the random variables $X_{1}$ and $X_{2}$.

$X_{1}$ has an exponential distribution with mean 200, so it has cdf $F_{X_1}(x) = 1 - e^{-x / 200}$.

$X_{2}$ has cdf $F_{X_2}(x) = 1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha} = 1 - \left(\frac{200}{x + 200}\right)^3$.

These are the component distributions. The mixing weights are the proportions of policies of each type, so that $a = 0.25$ (the proportion of Type 1 policies) and $1 - a = 0.75$. The loss random variable $Y$ of the randomly chosen policy has a distribution that is the mixture of $X_{1}$ and $X_{2}$. In this context, "randomly chosen" is taken to mean that the probabilities of choosing a Type 1 or Type 2 policy are the proportions of those policy types in the full collection of policies.

The cdf of $Y$ is

$$
\begin{array}{l}
F_{Y}(y) = a \times F_{X_{1}}(y) + (1 - a) \times F_{X_{2}}(y) \\
= 0.25 \times (1 - e^{-y/200}) + 0.75 \times \left(1 - \left(\frac{200}{y + 200}\right)^3\right).
\end{array}
$$

Then, $F_{Y}(100) = 0.626$.

The mean of $Y$ is $0.25 \times E[X_1] + 0.75 \times E[X_2] = 0.25 \times 200 + 0.75 \times \frac{200}{3 - 1} = 125$.

□

## 7.3 The Variance of a Mixed Distribution IS (usually) NOT the Weighted Average of the Variances

For a mixture of two random variables, the weighted average pattern applies to most quantities for the mixed distribution.

One important exception to this rule is the formulation of the variance of the mixture. If $Y$ is any random variable, then we can formulate the variance of $Y$ as $Var[Y] = E[Y^2] - (E[Y])^2$.

If $Y$ is the mixture of $X_{1}$ and $X_{2}$ with mixing weights $a$ and $1 - a$, then we know that $E[Y] = a \times E[X_1] + (1 - a) \times E[X_2]$ and $E[Y^2] = a \times E[X_1^2] + (1 - a) \times E[X_2^2]$.

It is tempting to guess that $Var[Y]$ is the weighted average of $Var[X_1]$ and $Var[X_2]$.

This is **not true** in general (we will see a special case later for which it is true).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 105 -->

90
Section 7 Mixture Of Two Distributions

Example 7.4. Find the variance of the loss on the policy chosen at random in Example 7.3, and compare it to the weighted average of the variances of the two component loss distributions.

**Solution.**

The mean of $Y$ is $0.25 \times E[X_1] + 0.75 \times E[X_2] = 0.25 \times 200 + 0.75 \times \frac{200}{3 - 1} = 125$,

and the second moment of $Y$ is

$$
0.25 \times E[X_1^2] + 0.75 \times E[X_2^2] = 0.25 \times 2 \times 200^2 + 0.75 \times \frac{200^2 \times 2}{(3 - 1)(3 - 2)} = 50,000, \text{ so}
$$

$$
Var[Y] = E[Y^2] - (E[Y])^2 = 34,375.
$$

$Var[X_1] = 40,000$ (variance of an exponential distribution is the square of the mean).

$$
Var[X_2] = \frac{200^2 \times 2}{(3 - 1)(3 - 2)} - 100^2 = 30,000.
$$

The weighted average of the two variances is $0.25 \times 40,000 + 0.75 \times 30,000 = 32,500$, which is not the variance of $Y$.

Weighted average does not apply to percentiles in a mixture distribution

In Example 7.3, the 50th percentile of $X_1$ is $m_1$, the solution of the equation

$$
F_{X_1}(m_1) = 1 - e^{-m_1/200} = 0.5, \text{ so that } m_1 = 138.63.
$$

The 50th percentile of $X_2$ is $m_2$, the solution of $F_{X_2}(m_2) = 1 - \left(\frac{200}{m_2 + 200}\right)^3 = 0.5$, so that $m_2 = 51.98$.

The weighted average of the two 50th percentiles is $0.25 \times 138.63 + 0.75 \times 51.98 = 73.64$.

The cdf of the mixed distribution $Y$ is $F_Y(y) = 0.25 \times F_{X_1}(y) + 0.75 \times F_{X_2}(y)$, and

$F_Y(73.64) = 0.53$, so 73.64 is not the 50th percentile of $Y$.

To find the 50th percentile, say $m$, of the mixed distribution in Example 7.3, we must solve the equation

$$
\begin{aligned}
.50 &amp;= F_Y(m) = 0.25 \times F_{X_1}(m) + 0.75 \times F_{X_2}(m) \\
&amp;= 0.25 \times (1 - e^{-m/200}) + 0.75 \times \left(1 - \left(\frac{200}{m + 200}\right)^3\right).
\end{aligned}
$$

There is no algebraic solution, and $m$ would have to be found by a numerical approximation method. The 50th percentile turns out to be about 65.7.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 106 -->

Section 7 Problem Set
91

# Section 7 Problem Set

## Mixture Of Two Distributions

1.  A portfolio of insurance policies is divided into low and high risk policies. 80% of the policies are low risk and the rest are high risk. The annual number of claims on a low risk policy has a Poisson distribution with a mean of .25 and the annual number of claims on a high risk policy has a Poisson distribution with a mean of 2. A policy is randomly chosen from the portfolio.

(a) Find the mean and variance of the number of annual claims for the policy.
(b) Find the probability that the policy has at most 1 claim in the coming year.

2.  The distribution of a loss, $X$, is a two-point mixture:

(i) With probability 0.8, $X$ has a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 100$.
(ii) With probability 0.2, $X$ has a two-parameter Pareto distribution with $\alpha = 4$ and $\theta = 3000$.

Calculate $Pr(X \leq 200)$.

(A) 0.76
(B) 0.79
(C) 0.82
(D) 0.85
(E) 0.88

3.  The random variable $N$ has a mixed distribution:

(i) With probability $p$, $N$ has a binomial distribution with $q = 0.5$ and $m = 2$.
(ii) With probability $1 - p$, $N$ has a binomial distribution with $q = 0.5$ and $m = 4$.

Which of the following is a correct expression for $\operatorname{Prob}(N = 2)$?

(A) $0.125p^2$
(B) $0.375 + 0.125p$
(C) $0.375 + 0.125p^2$
(D) $0.375 - 0.125p^2$
(E) $0.375 - 0.125p$

4.  $Y$ is a mixture of two exponential distributions, $f_{Y}(y) = \frac{1}{2} e^{-y} + \frac{1}{6} e^{-y/3}$.

The random variable $Z$ defined by the equation $Z = 2Y$.

$Z$ is a mixture of two exponentials. The means of those two exponential distributions are

(A) 1 and 3
(B) 1 and 6
(C) 2 and 3
(D) 2 and 6
(E) 3 and 6

5.  $X_{1}$ has a uniform distribution on the interval (0,1000) and $X_{2}$ has a uniform distribution on the interval (0,2000). $Y$ is defined as a mixture of $X_{1}$ and $X_{2}$ with mixing weights of .5 for each mixture component. Find the pdf, cdf and median (50th percentile) of $Y$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 107 -->

92
Section 7 Mixture Of Two Distributions

6. ☑ A population of people aged 50 consists of twice as many non-smokers as smokers. Non-smokers at age 50 have a mortality probability of .1 and smokers at age 50 have a mortality probability of .2. Two 50-year old individuals are chosen at random from the population.

(a) Find the probability that at least one of them dies before age 51.

(b) Suppose that the mortality probabilities for smokers and non-smokers remain the same at age 51. Find the mortality probability of a randomly chosen survivor at age 51 in this population.

7. ☑ $Y$ is the mixture of an exponential random variable with mean 1 and mixing weight $\frac{2}{3}$, and an exponential distribution with mean 2 and mixing weight $\frac{1}{3}$.

Find the pdf, cdf, mean, variance and 90th percentile of $Y$.

8. ☑ Which of the following statements are true?

I. A mixture of two different exponentials with the mixture having a mean 2 has a heavier right tail than a single exponential distribution with mean 2.

II. If $f_{Y}(y) = a_{1} \times f_{X_{1}}(y) + a_{2} \times f_{X_{2}}(y)$, where $0 < a_{1} < 1$ and $0 < a_{2} < 1$, then $e_{Y}(d) = a_{1} \times e_{X_{1}}(d) + a_{2} \times e_{X_{2}}(d)$.

9. ☑ You are given two independent estimates of an unknown quantity, $\mu$:

(i) Estimate A: $E(\mu_A) = 1000$ and $\sigma(\mu_A) = 400$

(ii) Estimate B: $E(\mu_B) = 1200$ and $\sigma(\mu_B) = 200$

Estimate C is a weighted average of the two estimates A and B, such that:

$$
\mu_C = w \times \mu_A + (1 - w) \times \mu_B
$$

Determine the value of $w$ that minimizes $\sigma(\mu_C)$.

(A) 0
(B) $1/5$
(C) $1/4$
(D) $1/3$
(E) $1/2$

10. ☑ You are given the claim count data for which the sample mean is roughly equal to the sample variance. Thus you would like to use a claim count model that has its mean equal to its variance. An obvious choice is the Poisson distribution. Determine which of the following models may also be appropriate.

(A) A mixture of two binomial distributions with different means.

(B) A mixture of two Poisson distributions with different means.

(C) A mixture of two negative binomial distributions with different means.

(D) None of A, B, or C

(E) All of A, B, and C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 108 -->

Section 7 Problem Set
93

11. *Losses come from an equally weighted mixture of an exponential distribution with mean $m_1$, and an exponential distribution with mean $m_2$. Determine the least upper bound for the coefficient of variation of this distribution.*

(A) 1
(B) $\sqrt{2}$
(C) $\sqrt{3}$
(D) 2
(E) $\sqrt{5}$

12. *$X$ has the following distribution: $Pr[X = 0] = 0.4$, $Pr[X = 1] = 0.6$. The distribution of $Y$ is conditional on the value of $X$: if $X = 0$, then the distribution of $Y$ is $Pr[Y = 0] = 0.6$, $Pr[Y = 1] = 0.2$, $Pr[Y = 2] = 0.2$, and if $X = 1$, then the distribution of $Y$ is $Pr[Y = 0] = 0.2$, $Pr[Y = 1] = 0.3$, $Pr[Y = 2] = 0.5$. $Z$ is the sum of $Y$ independent normal random variables, each with mean and variance 2.

What is $Var[Z]$?

(A) 5.0
(B) 6.0
(C) 7.0
(D) 8.0
(E) 9.0

13. **Subway trains arrive at your station at a Poisson rate of 20 per hour. 25% of the trains are express and 75% are local. The types and number of trains arriving are independent. An express gets you to work in 16 minutes and a local gets you there in 28 minutes. You always take the first train to arrive. Your co-worker always takes the first express. You are both waiting at the same station.**

Calculate the conditional probability that you arrive at work before your co-worker, given that a local arrives first.

(A) 37%
(B) 40%
(C) 43%
(D) 46%
(E) 49%

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 109 -->

94

# Section 7 Problem Set Solutions

1. (a) $Y$ is the mixture of two Poisson distributions.

$$
E[Y] = 0.8 \times E[X_L] + 0.2 \times E[X_H] = 0.8 \times 0.250 + 0.2 \times 2 = 0.6.
$$

To find the second moment of $Y$, we recall that for a Poisson distribution with mean $\lambda$, the variance is also $\lambda$. Since $Var[X] = E[X^2] - (E[X])^2$, it follows that

$$
E[X^2] = Var[X] + (E[X])^2 = \lambda + \lambda^2 \text{ for a Poisson distribution}.
$$

Then, $E[Y^2] = 0.8 \times E[X_L^2] + 0.2 \times E[X_H^2] = 0.8 \times (0.25 + 0.25^2) + 0.2 \times (2 + 2^2) = 1.45$.

Then $Var[Y] = 1.45 - (0.6)^2 = 1.09$.

(b) $P(Y \leq 1) = 0.8 \times P(X_1 \leq 1) + 0.2 \times P(X_2 \leq 1)$

$$
= 0.8 \times [e^{-0.25} + 0.25e^{-0.25}] + 0.2 \times [e^{-2} + 2e^{-2}] = 0.860.
$$

2. The probability is a mixture of the probabilities for the two components.

$P(X \leq 200) = 0.8 \times P(X_1 \leq 200) + 0.2 \times P(X_2 \leq 200)$, where $X_1$ and $X_2$ are the two Pareto distributions.

$$
P(X_1 \leq 200) = 1 - \left(\frac{100}{200 + 100}\right)^2 = 0.8889, \text{ and}
$$

$$
P(X_2 \leq 200) = 1 - \left(\frac{3000}{200 + 3000}\right)^4 = 0.2275.
$$

$$
P(X \leq 200) = (0.8 \times 0.8889) + (0.2 \times 0.2275) = 0.757.
$$

Answer A

3. $P(N = 2) = p \times P(N_1 = 2) + (1 - p) \times P(N_2 = 2)$

$$
= p \times (0.5)^2 + (1 - p) \times 6 \times (0.5)^4 = 0.375 - 0.125p.
$$

We have used the binomial probabilities of the form $\binom{m}{k}q^k(1 - q)^{m - k}$.

Answer E

4. $f_Y(y) = \frac{1}{2} \times e^{-y} + \frac{1}{2} \times \frac{1}{3}e^{-y/3}$. $F_Y(y) = \frac{1}{2} \times (1 - e^{-y}) + \frac{1}{2} \times (1 - e^{-y/3})$.

$$
F_Z(z) = F_Y(\frac{z}{2}) = \frac{1}{2} \times (1 - e^{-z/2}) + \frac{1}{2} \times (1 - e^{-z/6}).
$$

$Z$ is a mixture of two exponentials with means 2 and 6.

Answer D

5. $f_Y(y) = 0.5 \times f_{X_1}(y) + 0.5 \times f_{X_2}(y)$

$$
= \begin{cases}
0.5 \times 0.001 + 0.5 \times 0.0005 = 0.00075 &amp; \text{if } 0 < y < 1000 \\
0.5 \times 0.0005 = 0.00025 &amp; \text{if } 1000 \leq y < 2000
\end{cases}
$$

$$
F_Y(y) = 0.5 \times F_{X_1}(y) + 0.5 \times F_{X_2}(y)
$$

$$
= \begin{cases}
0.5 \times 0.001x + 0.5 \times 0.0005x = 0.00075x &amp; \text{if } 0 < y < 1000 \\
0.5 \times 1 + 0.5 \times 0.0005x = 0.5 + 0.00025x &amp; \text{if } 1000 \leq y < 2000
\end{cases}
$$

The median of $Y$, $m$, must satisfy the equation $F_Y(m) = 0.5$.

We see that at $y = 1000$, $F_Y(1000) = 0.75$. Therefore, $m < 1000$, so that

$$
F_Y(m) = 0.00075m = 0.5.
$$

Therefore, $m = 666.67$.

Note that the mean of $Y$ is $0.5 \times 500 + 0.5 \times 1000 = 750$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 110 -->

Section 7 Problem Set Solutions
95

6. For a randomly chosen individual at age 50, the mortality probability is the mixture of the mortality probabilities for non-smokers and smokers. This is $q = \frac{2}{3} \times 0.1 + \frac{1}{3} \times 0.2 = \frac{2}{15}$.

The probability that both of two independent 50-year old individuals survive the year is $(1 - \frac{2}{15})^2 = 0.7511$. The probability at least one of them dies by age 51 is $1 - 0.7511 = 0.25$.

Suppose that there are 1000 non-smokers and 500 smokers at age 50.

The expected number of surviving non-smokers at age 51 is $1000 \times 0.9 = 900$, and the number of surviving smokers is $500 \times 0.8 = 400$.

A randomly chosen survivor at age 51 has a $\frac{9}{13}$ chance of being a non-smoker and a $\frac{4}{13}$ chance of being a smoker.

The mortality probability at age 51 for the randomly chosen survivor is $\frac{9}{13} \times 0.1 + \frac{4}{13} \times 0.2 = .131$.

7. $f_{Y}(y) = \frac{2}{3} \times e^{-y} + \frac{1}{3} \times \frac{1}{2} e^{-y/2}$.

$$
F_{Y}(y) = \frac{2}{3} \times (1 - e^{-y}) + \frac{1}{3} \times (1 - e^{-y/2}).
$$

$$
E[Y] = \frac{2}{3} \times 1 + \frac{1}{3} \times 2 = \frac{4}{3}.
$$

$$
E[Y^2] = \frac{2}{3} \times (2 \times 1^2) + \frac{1}{3} \times (2 \times 2^2) = 4 \rightarrow Var[Y] = 4 - \left(\frac{4}{3}\right)^2 = \frac{20}{9}.
$$

The 90th percentile of $Y$ is $c$, which must satisfy the equation

$$
F_{Y}(c) = \frac{2}{3} \times (1 - e^{-c}) + \frac{1}{3} \times (1 - e^{-c/2}) = 0.9.
$$

If we let $r = e^{-c/2}$, then this becomes a quadratic equation in $r$, $\frac{2}{3} \times (1 - r^2) + \frac{1}{3} \times (1 - r) = 0.9$, or equivalently, $2r^2 + r - .3 = 0$.

Solving for $r$ results in $r = .21$ or $r = -0.71$.

We ignore the negative root, since $r = e^{-c/2}$ must be positive.

Then $c = -2 \ln r = -2 \ln .21 = 3.12$ is the 90th percentile of $Y$.

8. I. If $f_{Y}(y) = a_{1} \times f_{X_{1}}(y) + a_{2} \times f_{X_{2}}(y) = a_{1} \times \frac{1}{\theta_{1}} e^{-y / \theta_{1}} + a_{2} \times \frac{1}{\theta_{2}} e^{-y / \theta_{2}}$, and $a_{1}\theta_{1} + a_{2}\theta_{2} = 2$. Then $\theta_{1} < 2 < \theta_{2}$ (or vice-versa).

For an exponential distribution with mean 2, we have $f_{Z}(y) = \frac{1}{2} e^{-y / 2}$

$$
\frac{f_{Y}(y)}{f_{Z}(y)} = \frac{a_{1} \times \frac{1}{\theta_{1}} e^{-y / \theta_{1}} + a_{2} \times \frac{1}{\theta_{2}} e^{-y / \theta_{2}}}{\frac{1}{2} e^{-y / 2}} = \frac{2a_{1}}{\theta_{1}} e^{y \left(\frac{1}{2} - \frac{1}{\theta_{1}}\right)} + \frac{2a_{2}}{\theta_{2}} e^{y \left(\frac{1}{2} - \frac{1}{\theta_{2}}\right)}.
$$

Since $\theta_{1} < 2 < \theta_{2}$, it follows that $\frac{1}{\theta_1} < \frac{1}{2} < \frac{1}{\theta_1}$. Therefore, $\frac{1}{2} - \frac{1}{\theta_2} > 0$

so that $\lim_{y\to \infty}\frac{f_Y(y)}{f_Z(y)} = \lim_{y\to \infty}\frac{2a_1}{\theta_1} e^{y\left(\frac{1}{2} -\frac{1}{\theta_1}\right)} + \frac{2a_2}{\theta_2} e^{y\left(\frac{1}{2} -\frac{1}{\theta_2}\right)} = 0 + \infty$. True.

II. Suppose that $f_{Y}(y) = \frac{1}{2} e^{-y} + \frac{1}{6} e^{-y / 3}$. Then $S_{Y}(y) = \frac{1}{2} e^{-y} + \frac{1}{2} e^{-y / 3}$, so that $Y$ is a mixture of exponentials with means of 1 and 3, with equal mixing weights of $\frac{1}{2}$.

$$
e_{Y}(d) = \frac{\int_{d}^{\infty} S(y) \, dy}{S(d)} = \frac{\frac{1}{2} e^{-d} + \frac{3}{2} e^{-d / 3}}{\frac{1}{2} e^{-d} + \frac{1}{2} e^{-d / 3}}.
$$

$$
e_{X_{1}}(d) = 1, \, e_{X_{3}}(d) = 3 \rightarrow \frac{1}{2} \times e_{X_{1}}(d) + \frac{1}{2} \times e_{X_{3}}(d) = 2. \text{ False}.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 111 -->

96
Section 7 Mixture Of Two Distributions

9. Since the two estimates are independent,

$$
\begin{array}{l}
Var[\mu_C] = Var[w \times \mu_A + (1 - w) \times \mu_B] = w^2 \times Var[\mu_A] + (1 - w)^2 \times Var[\mu_B] \\
= w^2 \times 400^2 + (1 - w)^2 \times 200^2 = 200,000w^2 - 80,000w + 40,000.
\end{array}
$$

This is a quadratic expression in $w$ with positive coefficient of $w^2$. The minimum can be found by differentiating with respect to $w$ and setting equal to 0:

$400,000w - 80,000 = 0 \rightarrow w = \frac{1}{5}$ is the value of $w$ that minimizes $Var[\mu_c]$.

Answer B

10. If $Y$ is a mixture of $X_1$ and $X_2$ with mixing weights $a$ and $1 - a$, we can define the parameter $\Theta = \{1,2\}$, with $P[\Theta = 1] = a$, $P[\Theta = 2] = 1 - a$.

Then $E[Y] = E[E[Y|\Theta]] = E[Y|\Theta = 1] \times P[\Theta = 1] + E[Y|\Theta = 2] \times P[\Theta = 2]$

$$
= E[X_1] \times a + E[X_2] \times (1 - a)
$$

(this is the usual way the mean of a finite mixture is formulated).

$Var[Y] = E[Var[Y|\Theta]] + Var[E[Y|\Theta]]$, where

$E[Var[Y|\Theta]] = Var[X_1] \times a + Var[X_2] \times (1 - a)$ and

$Var[E[Y|\Theta]] = (E[X_1] - E[X_2])^2 \times a \times (1 - a)$.

The last equality follows from the fact that if $Z$ is a two-point random variable

$$
Z = \begin{cases}
u &amp; \text{prob.} p \\
v &amp; \text{prob.} 1 - p
\end{cases}, \text{ then } Var[Z] = (u - v)^2 \times p \times (1 - p); \; E[Y|\Theta] \text{ is}
$$

a two-point random variable $E[Y|\Theta] = \begin{cases}
E[X_1] &amp; \text{prob.} a \\
E[X_2] &amp; \text{prob.} 1 - a
\end{cases}$.

Therefore $Var[Y] = Var[X_1] \times a + Var[X_2] \times (1 - a) + (E[X_1] - E[X_2])^2 \times a \times (1 - a)$.

B) If $X_1, X_2$ are Poisson random variables then $E[X_1] = Var[X_1]$ and $E[X_2] = Var[X_2]$, so that $E[Y] = E[X_1] \times a + E[X_2] \times (1 - a) = Var[X_1] \times a + Var[X_2] \times (1 - a)$.

It follows that

$Var[Y] = Var[X_1] \times a + Var[X_2] \times (1 - a) + (E[X_1] - E[X_2])^2 \times a \times (1 - a) > E[Y]$.

C) For a negative binomial random variable with parameters $r$ and $\beta$, the mean is $r\beta$ and the variance is $r\beta(1 + \beta)$, so the variance is larger than the mean. If $X_1$ and $X_2$ have negative binomial distributions, the $E[X_1] < Var[X_1]$ and $E[X_2] < Var[X_2]$.

Therefore, $E[Y] = E[X_1] \times a + E[X_2] \times (1 - a) < Var[X_1] \times a + Var[X_2] \times (1 - a)$, and

$Var[X_1] \times a + Var[X_2] \times (1 - a)$

$$
< Var[X_1] \times a + Var[X_2] \times (1 - a) + (E[X_1] - E[X_2])^2 \times a(1 - a) = Var[Y];
$$

therefore $E[Y] < Var[Y]$.

A) For a binomial random variable with parameters $m$ and $q$, the mean is $mq$ and the variance is $mq(1 - q)$, which is smaller than the mean.

Therefore $E[Y] = E[X_1] \times a + E[X_2] \times (1 - a) > Var[X_1] \times a + Var[X_2] \times (1 - a)$, and it is possible that when we add $(E[X_1] - E[X_2])^2 \times a \times (1 - a)$ to the right side, we get approximate equality.

So it is possible that $E[Y] = Var[Y]$ for a mixture of binomials.

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 112 -->

Section 7 Problem Set Solutions
97

11. The mean will be $\frac{1}{2} \times (m_1 + m_2)$ and the variance will be $\frac{1}{2} \times (2m_1^2 + 2m_2^2) - [\frac{1}{2} \times (m_1 + m_2)]^2$. The coefficient of variation is the ratio of standard deviation to mean.

The square of the coefficient of variation is

$$
\begin{array}{l}
\frac{\frac{1}{2} \times (2m_1^2 + 2m_2^2) - [\frac{1}{2} \times (m_1 + m_2)]^2}{[\frac{1}{2} \times (m_1 + m_2)]^2} = \frac{3m_1^2 - 2m_1m_2 + 3m_2^2}{(m_1 + m_2)^2} \\
= \frac{3m_1^2 + 6m_1m_2 + 3m_2^2 - 8m_1m_2}{(m_1 + m_2)^2} \\
= 3 - \frac{8m_1m_2}{(m_1 + m_2)^2}.
\end{array}
$$

The maximum square of the coefficient of variation is 3, and it occurs at the minimum of $\frac{8m_1m_2}{(m_1 + m_2)^2}$, which is 0 (if $m_1$ or $m_2$ is 0).

The least upper bound of the coefficient of variation is $\sqrt{3}$.

Answer C

12. $Var[Z] = Var[E[Z \mid Y]] + E[Var[Z \mid Y]]$.

$E[Z \mid Y] = 2 \times Y$ (a sum of $Y$ independent normal random variables each with mean 2), and $Var[Z \mid Y] = 2 \times Y$ (a sum of $Y$ independent normal random variables each with a variance of 2).

Thus, $Var[Z] = Var[2 \times Y] + E[2 \times Y] = 4 \times Var[Y] + 2 \times E[Y]$.

$Var[Y] = Var[E[Y \mid X]] + E[Var[Y \mid X]]$.

Since $E[Y] = 0.6$ with prob. $0.4(X = 0)$ and $E[Y] = 1.3$ with prob. $0.6(X = 1)$, it follows that $Var[E[Y \mid X]] = (0.6)^2 \times 0.4 + (1.3)^2 \times 0.6 - (1.02)^2 = 0.1176$.

Also, if $X = 0$, the variance of $Y$ is $1^2 \times 0.2 + 2^2 \times 0.2 - (0.6)^2 = 0.64$,

and if $X = 1$, the variance of $Y$ is $1^2 \times 0.3 + 2^2 \times 0.5 - (1.3)^2 = 0.61$. Thus,

$E[Var[Y \mid X]] = 0.64 \times 0.4 + .61 \times .6 = 0.622$, and so $Var[Y] = 0.1176 + 0.622 = 0.7396$.

Then, the variance of $Z$ is $4 \times 0.7396 + 2 \times 1.02 = 4.9984$. Note that $Var[Y]$ can also be found from $E[Y^2] - (E[Y])^2$. Again, $E[Y] = 1.02$, as above, and now,

$E[Y^2] = E[E[Y^2 \mid X]] = 1 \times 0.4 + 2.3 \times 0.6 = 1.78$, so that $Var[Y] = 0.7396$.

Answer A

13. Given that a local train arrives first, you will get to work 28 minutes after that local train arrives, since you will take it. Your co-worker will wait for first express train. You will get to work before your co-worker if the next express train (after the local) arrives more than 12 minutes after the local. We expect 5 express trains per hour, so the time between express trains is exponentially distributed with a mean of $\frac{1}{5}$ of an hour, or 12 minutes. Because of the lack of memory property of the exponential distribution, since we are given that the next train is local, the time until the next express train after that is exponential with a mean of 12 minutes. Therefore, the probability that after the local, the next express arrives in more than 12 minutes is $P[T > 12]$, where $T$ has an exponential distribution with a mean of 12. This probability is $e^{-12/12} = e^{-1} = 0.368$ (37%).

Answer A

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 113 -->

98
Section 7 Mixture Of Two Distributions

![img-0.jpeg](_assets/Section 7 Mixture Of Two Distributions/p113-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 114 -->

#

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with
#actexstudybreak

Exercise is a proven way to boost your verbal memory, thinking, and learning. [1]

![img-1.jpeg](_assets/Section 7 Mixture Of Two Distributions/p114-i0-img-1.jpeg)

## Pyramid with Arms Extended

### Yoga - Sun Salutations

*Hold each pose for three long breaths, breathing in through your nose and out through your mouth.

Note that we are mathematicians, not yogi: attempt poses at your own risk!

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 115 -->

^{}[]
