<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 3 Variance -->



<!-- page 71 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 3

# Variance

You learned everything in this lesson in your probability course. Nevertheless, many students miss a lot of these points. They are very important.

There won't necessarily be any exam questions testing you directly on this material (although there could be). Rather, this material is background needed for the rest of the course.

## 3.1 Additivity

Expected value is linear, meaning that $\mathbf{E}[aX + bY] = a\mathbf{E}[X] + b\mathbf{E}[Y]$, regardless of whether $X$ and $Y$ are independent or not. Thus $\mathbf{E}\big[(X + Y)^2\big] = \mathbf{E}[X^2] + 2\mathbf{E}[XY] + \mathbf{E}[Y^2]$, for example. This means that $\mathbf{E}\big[(X + Y)^2\big]$ is not equal to $\mathbf{E}\big[X^2\big] + \mathbf{E}\big[Y^2\big]$, unless $\mathbf{E}[XY] = 0$.

Also, it is not true in general that $\mathbf{E}\big[g(X)\big] = g\big(\mathbf{E}[X]\big)$. So $\mathbf{E}[X^2] \neq \big(\mathbf{E}[X]\big)^2$.

Since variance can be expressed in terms of expected value as $\operatorname{Var}(X) = \mathbf{E}\left[X^2\right] - \mathbf{E}[X]^2$, this allows us to develop a formula for $\operatorname{Var}(aX + bY)$. If you work it out, you get

$$
\operatorname{Var}(aX + bY) = a^2 \operatorname{Var}(X) + 2ab \operatorname{Cov}(X, Y) + b^2 \operatorname{Var}(Y) \tag{3.1}
$$

In particular, if $\operatorname{Cov}(X,Y) = 0$ (which is true if $X$ and $Y$ are independent), then

$$
\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)
$$

and generalizing to $n$ independent variables,

$$
\operatorname{Var}\left(\sum_{i=1}^{n} X_i\right) = \sum_{i=1}^{n} \operatorname{Var}(X_i)
$$

If all the $X_i$'s are independent and have identical distributions, and we set $X = X_i$ for all $i$, then

$$
\operatorname{Var}\left(\sum_{i=1}^{n} X_i\right) = n \operatorname{Var}(X)
$$

However, $\operatorname{Var}(nX) = n^2 \operatorname{Var}(X)$, not $n \operatorname{Var}(X)$. You must distinguish between these two situations, which are quite different. Think of the following example. The stock market goes up or down randomly each day. We will assume that each day's change is independent of the previous day's, and has the same distribution. Compare the variance of the following possibilities:

1. You put $1 in the market, and leave it there for 10 days.
2. You put $10 in the market, and leave it there for 1 day.

In the first case, there are going to be potential ups and downs each day, and the variance of the change of your investment will be 10 times the variance of one day's change because of this averaging. In the second case, however, you are magnifying a single day's change by 10—there's no dampening of the change by 10 different independent random events, the change depends on a single random event. Therefore the variance is multiplied by 100.

In the more general case where the variables are not independent, you need to know the covariance. This can be provided in a covariance matrix. If you have $n$ random variables $X_1, \ldots, X_n$, this $n \times n$ matrix $\mathbf{A}$ has $a_{ij} = \operatorname{Cov}(X_i, X_j)$ for $i \neq j$. For $i = j$, $a_{ii} = \operatorname{Var}(X_i)$. This matrix is symmetric and positive semi-definite. However, the covariance of two random variables may be negative.



<!-- page 72 -->

3. VARIANCE

Example 3A For a loss $X$ on an insurance policy, let $X_1$ be the loss amount and $X_2$ the loss adjustment expenses, so that $X = X_1 + X_2$. The covariance matrix for these random variables is

$$
\left( \begin{array}{cc} 25 &amp; 5 \\ 5 &amp; 2 \end{array} \right)
$$

Calculate the variance in total cost of a loss including loss adjustment expenses.

Solution: In formula (3.1), $a = b = 1$, so $25 + 2(5) + 2 = 37$.

A sample is a set of observations from $n$ independent identically distributed random variables. The sample mean $\bar{X}$ is the sum of the observations divided by $n$. The variance of the sample mean of $X_1, \ldots, X_n$, which are observations from the random variable $X$, is

$$
\operatorname{Var}(\bar{X}) = \operatorname{Var}\left(\frac{\sum_{i=1}^{n} X_i}{n}\right) = \frac{n \operatorname{Var}(X)}{n^2} = \frac{\operatorname{Var}(X)}{n} \tag{3.2}
$$

## 3.2 Normal approximation

The Central Limit Theorem says that for any distribution with finite variance, the sample mean of a set of independent identically distributed random variables approaches a normal distribution. By the previous section, the mean of the sample mean of observations of $X$ is $\operatorname{E}[X]$ and the variance is $\sigma^2 / n$. These parameters uniquely determine the normal distribution that the sample mean converges to. A random variable $Y$ with normal distribution with mean $\mu$ and variance $\sigma^2$ can be expressed in terms of a standard normal random variable $Z$ in the following way:

$$
Y = \mu + \sigma Z
$$

and you can obtain the distribution of $Z$ using the normal distribution calculator you get at the exam.

The normal approximation consists of calculating percentiles of a random variable by assuming that it has a normal distribution. Let $\Phi(x)$ be the cumulative distribution function of the standard normal distribution. (The standard normal distribution has $\mu = 0$, $\sigma = 1$. $\Phi$ is the symbol generally used for this distribution function.) Suppose we are given that $X$ is a normal random variable with mean $\mu$, variance $\sigma^2$; we will write $X \sim n(\mu, \sigma^2)$ to describe $X$. And suppose we want to calculate the $95^{\text{th}}$ percentile of $X$; in other words, we want a number $x$ such that $\operatorname{Pr}(X \leq x) = 0.95$. We would reason as follows:

$$
\begin{aligned}
\operatorname{Pr}(X \leq x) &amp;= 0.95 \\
\operatorname{Pr}\left(\frac{X - \mu}{\sigma} \leq \frac{x - \mu}{\sigma}\right) &amp;= 0.95 \\
\Phi\left(\frac{x - \mu}{\sigma}\right) &amp;= 0.95 \\
\frac{x - \mu}{\sigma} &amp;= \Phi^{-1}(0.95) \\
x &amp;= \mu + \sigma \Phi^{-1}(0.95)
\end{aligned}
$$

Note that $\Phi^{-1}(0.95) = 1.645$ is a commonly used percentile of the normal distribution.

You should internalize the above reasoning so you don't have to write it out each time. Namely, to calculate a percentile of a random variable being approximated normally, find the value of $x$ such that $\Phi(x)$ is that percentile. Then scale $x$: multiply by the standard deviation, and then translate $x$: add the mean.

This method will be used repeatedly throughout the course.

Example 3B A big fire destroyed a building in which 100 of your insureds live. Each insured has a fire insurance policy. The losses on this policy follow a Pareto distribution with $\alpha = 3, \theta = 2000$. Even though all the insureds live in the same building, the losses are independent. You are now setting up a reserve for the cost of these losses.

Using the normal approximation, calculate the size of the reserve you should put up if you want to have a $95\%$ probability of having enough money in the reserve to pay all the claims.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 73 -->

3.2. NORMAL APPROXIMATION

SOLUTION: The mean of each loss is  $\frac{2000}{2} = 1000$  and the variance is

$$
\mathbf {E} \left[ X ^ {2} \right] - \mathbf {E} [ X ] ^ {2} = \frac {2 (2 0 0 0 ^ {2})}{2} - 1 0 0 0 ^ {2} = 3, 0 0 0, 0 0 0
$$

The mean of the sum is the sum of the means, or  $(100)(1000) = 100,000$ . The variance of the sum is the sum of the variances, or  $100(3,000,000) = 3 \times 10^{8}$ .  $\sigma = \sqrt{3 \times 10^{8}} = 17,320.51$ . For a standard normal distribution, the  $95^{\text{th}}$  percentile is 1.645. We scale this by 17,320.51 and translate it by 100,000:  $100,000 + 17,320.51(1.645) = \boxed{128,492.24}$ .

The normal approximation is sometimes called the large sample estimate, since it is based on the Central Limit Theorem, which describes the behavior of the distribution of a sample as its size goes to infinity.

## Continuity correction

When a discrete distribution is approximated with the normal distribution, a continuity correction is required. If the discrete distribution can assume values  $a$  and  $b$  but cannot assume values in between  $a$  and  $b$ , and you want the probability of being strictly above  $a$ , you estimate it with the probability that the normal variable is greater than  $(a + b) / 2$ . Use the complement of that if you want the probability of being less than or equal to  $a$ . The same goes for  $b$ ; if you want the probability of being strictly less than  $b$  (notice that this is identical to the probability that the variable is less than or equal to  $a$ ), use the probability that the normal variable is less than  $(a + b) / 2$ . If you want the probability that the variable is greater than or equal to  $b$  (which is identical to the probability that the variable is strictly greater than  $a$ ), use the probability that the normal random variable is greater than  $(a + b) / 2$ .

EXAMPLE 3C The distribution of loss sizes is

|  Size | Probability  |
| --- | --- |
|  1000 | 0.50  |
|  1500 | 0.25  |
|  2500 | 0.25  |

Calculate the probability that the average of 100 losses is less than 1550 using the normal approximation.

SOLUTION: The mean is 1500. The variance is the second moment minus the mean squared:

$$
\sigma^ {2} = 0. 5 (1 0 0 0 ^ {2}) + 0. 2 5 (1 5 0 0 ^ {2} + 2 5 0 0 ^ {2}) - 1 5 0 0 ^ {2} = 3 7 5, 0 0 0
$$

The variance of the sample mean is the variance of the distribution divided by 100, or 3750.

Losses are always multiples of 500. Adding up 100 of them and dividing by 100, the average is a multiple of 5. Therefore, to calculate the probability of the average being less than 1550, we calculate the probability that the normal variable is less than 1547.5, the midpoint between the possible values for the mean, 1545 and 1550.

$$
\Pr (X <   1 5 4 7. 5) = \Phi \left(\frac {1 5 4 7 . 5 - 1 5 0 0}{\sqrt {3 7 5 0}}\right) = \Phi (0. 7 7 5 6 7) = \boxed {0. 7 8 1 0 3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 74 -->

3. VARIANCE

# 3.3 Bernoulli shortcut

A Bernoulli distribution is one where the random variable is either 0 or 1. It is 1 with probability $q$ and 0 with probability $1 - q$. Its mean is $q$, and its variance is $q(1 - q)$. These are in your tables, but you'll use these so often you shouldn't have to look it up.

However, any random variable which can only assume two values is a scaled and translated Bernoulli. If $X$ is Bernoulli and $Y$ can only assume the values $a$ and $b$, with $a$ having probability $q$, then $Y = (a - b)X + b$. This means that the variance of $Y$ is $(a - b)^2\operatorname{Var}(X) = (a - b)^2q(1 - q)$. Remember this!

To repeat, for any random variable which assumes only two values, the variance is the squared difference between the two values, times the probabilities of the two values. This is faster than slogging through a calculation of $\mathbf{E}[X]$ and $\mathbf{E}[X^2]$.

OK, so quickly—if a random variable is equal to 20 with probability 0.7 and 120 with probability 0.3, what's its variance? (Answer below!)

This shortcut will be used repeatedly throughout the course.

EXAMPLE 3D For a one-year term life insurance policy of 1000:

i) The premium is 30.
ii) The probability of death during the year is 0.02.
iii) The company has expenses of 2.
iv) If the insured survives to the end of the year, the company pays a dividend of 3.

Ignore interest.

Calculate the variance in the amount of profit the company makes on this policy.

SOLUTION: There are only two possibilities—either the insured dies or he doesn't—so we have a Bernoulli here. We can ignore premium and expenses, since these don't vary, so they generate no variance. Either the company pays 1000 (probability 0.02) or it pays 3 (probability 0.98). The variance is therefore

$$
(1000 - 3)^2(0.02)(0.98) = \boxed{19,482.5764}.
$$

A random variable which can only assume one of two values is called a two point mixture. We will learn about mixtures in Section 4.1.

# Exercises

3.1. [4B-S93:9] (1 point) If $X$ and $Y$ are independent random variables, which of the following statements are true?

1. $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$
2. $\operatorname{Var}(X - Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$
3. $\operatorname{Var}(aX + bY) = a^2\mathbf{E}[X^2] - a(\mathbf{E}[X])^2 + b^2\mathbf{E}[Y^2] - b(\mathbf{E}[Y])^2$

(A) 1

(B) 1,2

(C) 1,3

(D) 2,3

(E) 1,2,3

3.2. [4B-F95:28] (2 points) Two numbers are drawn independently from a uniform distribution on $[0,1]$.

What is the variance of their product?

(A) 1/144

(B) 3/144

(C) 4/144

(D) 7/144

(E) 9/144

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 75 -->

EXERCISES FOR LESSON 3
53

3.3. [4B-F99:7] (2 points) A player in a game may select one of two fair, six-sided dice. Die A has faces marked with 1, 2, 3, 4, 5 and 6. Die B has faces marked with 1, 1, 1, 6, 6, and 6. If the player selects Die A, the payoff is equal to the result of one roll of Die A. If the player selects Die B, the payoff is equal to the mean of the results of $n$ rolls of Die B.

The player would like the variance of the payoff to be as small as possible.

Determine the smallest value of $n$ for which the player should select Die B.

(A) 1

(B) 2

(C) 3

(D) 4

(E) 5

3.4. [151-82-92:4] A company sells group travel-accident life insurance with $b$ payable in the event of a covered individual's death in a travel accident.

The gross premium for a group is set equal to the expected value plus the standard deviation of the group's aggregate claims.

The standard premium is based on the following assumptions:

i) All individual claims within the group are mutually independent; and
ii) $b^{2}q(1 - q) = 2500$, where $q$ is the probability of death by travel accident for an individual.

In a certain group of 100 lives, the independence assumption fails because three specific individuals always travel together. If one dies in an accident, all three are assumed to die.

Determine the difference between this group's premium and the standard premium.

(A) 0

(B) 15

(C) 30

(D) 45

(E) 60

3.5. You are given the following information about the random variables $X$ and $Y$:

i) $\operatorname{Var}(X) = 9$
ii) $\operatorname{Var}(Y) = 4$
iii) $\operatorname{Var}(2X - Y) = 22$

Determine the correlation coefficient of $X$ and $Y$.

(A) 0

(B) 0.25

(C) 0.50

(D) 0.75

(E) 1

3.6. [151-82-93:9] (1 point) For a health insurance policy, trended claims will be equal to the product of the claims random variable $X$ and a trend random variable $Y$.

You are given:

i) $\mathbf{E}[X] = 10$
ii) $\operatorname{Var}(X) = 100$
iii) $\mathbf{E}[Y] = 1.20$
iv) $\operatorname{Var}(Y) = 0.01$
v) $X$ and $Y$ are independent

Determine the variance of trended claims.

(A) 144

(B) 145

(C) 146

(D) 147

(E) 148

3.7. $X$ and $Y$ are two independent exponentially distributed random variables. You are given that $\operatorname{Var}(X) = 25$ and $\operatorname{Var}(XY) = 7500$.

Determine $\operatorname{Var}(Y)$.

(A) 25

(B) 50

(C) 100

(D) 200

(E) 300

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 76 -->

3. VARIANCE

# Solutions

3.1. The first and second statements are true by formula (3.1). The third statement should have squares on the second $a$ and second $b$, since

$$
\operatorname{Var}(aX) = \mathbf{E}[(aX)^2] - \mathbf{E}[aX]^2 = a^2 \mathbf{E}[X^2] - a^2 \mathbf{E}[X]^2
$$

for example. (B)

3.2. The mean of the uniform distribution is $\frac{1}{2}$ and the second moment is $\frac{3}{3}$. So

$$
\begin{aligned}
\operatorname{Var}(XY) &amp;= \mathbf{E}[X^2 Y^2] - \mathbf{E}[X]^2 \mathbf{E}[Y]^2 \\
&amp;= \left(\frac{1}{3}\right)\left(\frac{1}{3}\right) - \left(\frac{1}{4}\right)\left(\frac{1}{4}\right) \\
&amp;= \frac{1}{9} - \frac{1}{16} = \boxed{\frac{7}{144}} \quad \text{(D)}
\end{aligned}
$$

3.3. The variance of Die A is

$$
\frac{1}{6} \left( \left(1 - \frac{7}{2}\right)^2 + \left(2 - \frac{7}{2}\right)^2 + \left(3 - \frac{7}{2}\right)^2 + \left(4 - \frac{7}{2}\right)^2 + \left(5 - \frac{7}{2}\right)^2 + \left(6 - \frac{7}{2}\right)^2 \right) = \frac{35}{12}
$$

Die B is Bernoulli, with only two possible values of 1 and 6 with probabilities $\frac{1}{2}$, so the variance of one toss is $5^2 \left( \frac{1}{2} \right)^2 = \frac{25}{4}$. The variance of the mean is the variance of one toss over $n$ (equation (3.2)). So

$$
\begin{aligned}
\frac{25}{4n} &amp;< \frac{35}{12} \\
140n &amp;> 300 \\
n &amp;> 300 / 140 > 2
\end{aligned}
$$

The answer is 3. (C)

3.4. The number of fatal accidents for each life, $N$, has a Bernoulli distribution with mean $q$ and variance $q(1 - q)$, so the variance in one life's aggregate claims is the variance of $bN$. $\operatorname{Var}(bN) = b^2 \operatorname{Var}(N) = b^2 q(1 - q) = 2500$. For 100 independent lives, aggregate claims are $100bN$, with variance $100 \operatorname{Var}(bN) = 100(2500)$.

For three lives always traveling together, aggregate claims are $3bN$ with variance $3^2 \operatorname{Var}(bN) = 9(2500)$. If we add this to the variance of aggregate claims for the other 97 independent lives, the variance is $9(2500) + 97(2500) = 106(2500)$. The expected value of aggregate claims, however, is no different from the expected value of the totally independent group's aggregate claims.

The difference in premiums is therefore

$$
\sqrt{106(2500)} - \sqrt{100(2500)} = \boxed{14.7815} \quad \text{(B)}
$$

3.5. $22 = \operatorname{Var}(2X - Y) = 4(9) + 4 - 2(2) \operatorname{Cov}(X, Y)$

$$
\operatorname{Cov}(X, Y) = 4.5
$$

$$
\rho_{XY} = \frac{4.5}{\sqrt{9}\sqrt{4}} = \boxed{0.75} \quad \text{(D)}
$$

3.6. $\mathbf{E}[XY] = (10)(1.20) = 12$

$$
\mathbf{E}[(XY)^2] = \left( \mathbf{E}[X^2] \right) \left( \mathbf{E}[Y^2] \right) = (10^2 + 100)(1.20^2 + 0.01) = 290
$$

$$
\operatorname{Var}(XY) = 290 - 12^2 = \boxed{146} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 77 -->

EXERCISE SOLUTIONS FOR LESSON 3
55

3.7. For an exponential variable, the variance is the square of the mean. Let $\theta$ be the parameter for $Y$

$$
\operatorname{Var}(XY) = \mathbf{E}[X^2] \mathbf{E}[Y^2] - \mathbf{E}[X]^2 \mathbf{E}[Y]^2
$$

$$
\begin{array}{l}
7500 = (25 + 25)(2\theta^2) - 25\theta^2 \\
= 75\theta^2
\end{array}
$$

$$
\theta = 10
$$

$$
\operatorname{Var}(Y) = \theta^2 = \boxed{100} \quad (\mathbf{C})
$$

![img-0.jpeg](_assets/Lesson 03 - Variance/p77-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 78 -->

^{}[]



<!-- page 79 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Exercise is a proven way to boost your verbal memory, thinking, and learning. [1]

![img-1.jpeg](_assets/Lesson 03 - Variance/p79-i0-img-1.jpeg)

# Downward Facing Dog (var 1)

Yoga - for your Back

*Hold each pose for three long breaths, breathing in through your nose and out through your mouth.

Note that we are mathematicians, not yogi: attempt poses at your own risk!

a/s/m

Actuarial Study Materials



<!-- page 80 -->

^{}[]
