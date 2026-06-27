<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 8 Mixture Of n Distributions -->



<!-- page 116 -->

# Section 8

## Mixture Of $n$ Distributions

The material in this section relates to Section 4.2.3 of “Loss Models”. The suggested time frame for this section is 2 hours. The topic of distribution mixtures is not mentioned in the learning objectives for the FAM exam but all of Chapter 4 of “Loss Models” is listed in the reference reading.

### 8.1 Mixture of $n$ Distributions

A mixture of two distributions can be generalized in a straightforward way. Given random variables $X_{1},X_{2},\ldots ,X_{n}$ and non-negative numbers $a_{i}$ such that $a_1 + a_2 + \dots +a_n = 1$, suppose that the random variable $Y$ has pdf

$$
f _ {Y} (y) = a _ {1} \times f _ {X _ {1}} (y) + a _ {2} \times f _ {X _ {2}} (y) + \dots + a _ {n} \times f _ {X _ {n}} (y) = \sum_ {i = 1} ^ {n} a _ {i} \times f _ {X _ {i}} (y). \tag {8.1}
$$

The $a_{i}$'s are the “weights”. The cdf will be the weighted average

$$
F _ {Y} (y) = a _ {1} F _ {X _ {1}} (y) + a _ {2} F _ {X _ {2}} (y) + \dots + a _ {n} F _ {X _ {n}} (y) = \sum_ {i = 1} ^ {n} a _ {i} \times F _ {X _ {i}} (y). \tag {8.2}
$$

$Y$ is called an $n$-point mixture of the $X_{i}$'s. The probabilities and moments can be formulated in the same “weighted-average” way:

$$
\begin{array}{l} P (c <   Y \leq d) = a _ {1} \times P (c <   X _ {1} \leq d) + a _ {2} \times P (c <   X _ {2} \leq d) \\ + \dots + a _ {n} \times P (c <   X _ {n} \leq d) \\ \end{array}
$$

$$
E \left[ Y ^ {k} \right] = a _ {1} \times E \left[ X _ {1} ^ {k} \right] + a _ {2} \times E \left[ X _ {2} ^ {k} \right] + \dots + a _ {n} \times E \left[ X _ {n} ^ {k} \right] = \sum_ {i = 1} ^ {n} a _ {i} \times E \left[ X _ {i} ^ {k} \right] \tag {8.4}
$$

$$
E \left[ c ^ {Y} \right] = a _ {1} \times E \left[ c ^ {X _ {1}} \right] + a _ {2} \times E \left[ c ^ {X _ {2}} \right] + \dots + a _ {n} \times E \left[ c ^ {X _ {n}} \right] = \sum_ {i = 1} ^ {n} a _ {i} \times E \left[ c ^ {X _ {i}} \right] \tag {8.5}
$$

As in the case of a mixture of two distributions, for any mixture of distributions, the variance of the mixed distribution IS NOT, in general, the weighted average of the variances of the component distributions. To find $Var[Y]$, we use $E[Y^2] - (E[Y])^2$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 117 -->

Section 8 Mixture Of $n$ Distributions

Also as in the case of a mixture of two distributions, an alternative way of looking at the mixture of $n$ distributions is to define an $n$-point random variable $\Theta$ with probability function $P[\Theta = i] = a_i$ for $i = 1,2,\ldots,n$. Then for each $i$ from 1 to $n$ we think of $X_i$ as being the conditional distribution of $Y$ given $\Theta = i$. In this interpretation, for each $i = 1,2,\ldots,n$ we have

$$
F_{X_i}(y) = F_{Y|\Theta}(y|\Theta = i) \text{ and } f_{X_i}(y) = f_{Y|\Theta}(y|\Theta = i). \tag{8.6}
$$

Then

$$
F_Y(y) = \sum_{i=1}^{n} a_i \times F_{X_i}(y) = \sum_{i=1}^{n} F(y|\Theta = i) \times P[\Theta = i], \tag{8.7}
$$

and

$$
f_Y(y) = \sum_{i=1}^{n} a_i \times f_{X_i}(y) = \sum_{i=1}^{n} f(y|\Theta = i) \times P[\Theta = i]. \tag{8.8}
$$

The distribution function and density function of $Y$ can be conditioned over the possible values of $\Theta$. The distribution of $\Theta$ is called the mixing (or prior) distribution.

The indication that a situation involves a finite (usually two-point or three-point) mixture of distributions is usually the use of language of the following form:

“30% of a population are Type 1 and 70% are Type 2”, or

“with probability .3, $Y$ has distribution 1, with probability .3, $Y$ has distribution 2, and with probability .4, $Y$ distribution 3”.

The percentages, proportions or probabilities are the mixing weights, and the distribution types are the component distributions $X_1$, $X_2$, etc.

Example 8.1. $\star X_1, X_2$ and $X_3$ have exponential distributions with parameters (means) $\theta$ equal to 1, 2 and 3, respectively. A mixture of these distributions is created with cdf

$F_Y(y) = \frac{1}{3} \times \sum_{i=1}^{3} F_{X_i}(y)$. Find the pdf, mean and variance of $Y$.

Solution.

$$
f_Y(y) = \frac{1}{3} \times \sum_{i=1}^{3} f_{X_i}(y) = \frac{1}{3} \times \sum_{i=1}^{3} \frac{1}{i} e^{-y/i} = \frac{1}{3} \times [e^{-y} + \frac{1}{2} e^{-y/2} + \frac{1}{3} e^{-y/3}],
$$

$$
E[Y] = \frac{1}{3} \times \sum_{i=1}^{3} E[X_i] = \frac{1}{3} \times [1 + 2 + 3] = 2, \quad E[Y^2] = \frac{1}{3} \times \sum_{i=1}^{3} E[X_i^2] = \frac{1}{3} \times [2 + 8 + 18] = \frac{28}{3},
$$

$$
Var[Y] = \frac{28}{3} - 2^2 = \frac{16}{3}.
$$

Note that $\frac{1}{3} \times \sum_{i=1}^{3} Var[X_i] = \frac{1}{3} \times [1 + 4 + 9] = \frac{14}{3} \neq Var[Y]$, so in this example, the variance of $Y$ is not the weighted average of the variances of the component distributions.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 118 -->

8.2 Two Important Rules of Probability
103

# 8.2 Two Important Rules of Probability

Mixing of distributions can be considered from an alternative point of view that uses some important rules of probability involving conditional expectation and conditional variance.

If $Y$ and $W$ are any random variables, then

$$
E[Y] = E[E[Y|W]] \text{ and } \tag{8.9}
$$

$$
Var[Y] = E[Var[Y|W]] + Var[E[Y|W]]. \tag{8.10}
$$

These rules are illustrated in the following example.

Example 8.2. Suppose that $W$ is the 3-point discrete uniform random variable $\{1,2,3\}$, with $P[W=1] = P[W=2] = P[W=3] = \frac{1}{3}$, and suppose that the conditional distribution of $Y$ given $W = w$ is exponential with mean $w$.

Find the (unconditional) mean and (unconditional) variance of $Y$.

Solution.

The conditional pdf of $Y$ given $W = w$ is $f_{Y|W}(y|W = w) = \frac{1}{w} e^{-y/w}$.

Also, we are given $E[Y|W = w] = w$, so that $E[Y|W] = \begin{cases} 1 &amp; \text{if } W = 1, \text{ prob. } \frac{1}{3} \\ 2 &amp; \text{if } W = 2, \text{ prob. } \frac{1}{3} \\ 3 &amp; \text{if } W = 3, \text{ prob. } \frac{1}{3} \end{cases}$.

We see that $E[Y|W]$ is a 3-point random variable.

Let us use the notation $Z = E[Y|W]$ for this 3-point random variable.

Then $E[Z] = E[E[Y|W]] = 1 \times \frac{1}{3} + 2 \times \frac{1}{3} + 3 \times \frac{1}{3} = 2$.

This is $E[Y]$ according to the rule cited above.

Also, as a random variable, $Z = E[Y|W]$ has a variance:

$$
\begin{aligned}
Var[Z] &amp;= Var[E[Y|W]] = E[Z^2] - (E[Z])^2 = E[(E[Y|W])^2] - (E[E[Y|W]])^2 \\
&amp;= \left[1^2 \times \frac{1}{3} + 2^2 \times \frac{1}{3} + 3^2 \times \frac{1}{3}\right] - 2^2 = \frac{2}{3}
\end{aligned}
$$

The variance of an exponential random variable is the square of the mean, so since the conditional distribution of $Y$ given $W$ is exponential with mean $w$, the conditional variance of $Y$ given $W = w$ is $Var[Y|W = w] = w^2$. As with the conditional mean of $Y|W$, the conditional variance of $Y|W$ is a random variable dependent on the outcome of $W$.

$$
Var[Y|W] = \begin{cases}
Var[Y|W=1] = 1 &amp; \text{if } W = 1, \text{ prob. } \frac{1}{3} \\
Var[Y|W=2] = 4 &amp; \text{if } W = 2, \text{ prob. } \frac{1}{3} \\
Var[Y|W=3] = 9 &amp; \text{if } W = 3, \text{ prob. } \frac{1}{3}
\end{cases}
$$

$Var[Y|W]$ is a three-point random variable. Let us use the notation $U = Var[Y|W]$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 119 -->

104
Section 8 Mixture Of $n$ Distributions

Then $E[U] = E[Var[Y|W]]$

$$
\begin{array}{l}
= Var[Y|w=1] \times \frac{1}{3} + Var[Y|w=2] \times \frac{1}{3} + Var[Y|w=3] \times \frac{1}{3} \\
= 1 \times \frac{1}{3} + 4 \times \frac{1}{3} + 9 \times \frac{1}{3} = \frac{14}{3}.
\end{array}
$$

Using the variance rule cited above, we have

$$
Var[Y] = E[Var[Y|W]] + Var[E[Y|W]] = E[U] + Var[Z] = \frac{14}{3} + \frac{2}{3} = \frac{16}{3}.
$$

Example 8.2 represents the mixing distribution situation presented in Example 8.1 in an alternative, but equivalent conditional distribution form. The three random variables $X_{1}$, $X_{2}$ and $X_{3}$ are the conditional random variables $Y|W = 1$, $Y|W = 2$ and $Y|W = 3$.

In Example 8.2 we found $E[Y] = \frac{1}{3} \times \sum_{i=1}^{3} E[X_i] = \frac{1}{3} \times [1 + 2 + 3] = 2$, which can be written as

$$
\begin{array}{l}
E[Y] = \frac{1}{3} \times \sum_{i=1}^{3} E[Y|W = i] \\
= E[Y|W=1] \times P[W=1] + E[Y|W=2] \times P[W=2] + E[Y|W=3] \times P[W=3] \\
= E[E[Y|W]].
\end{array}
$$

This is the form that has been applied in example 8.2.

Note that $W$ plays the role of $\Theta$ in the comments made before Example 8.1.

The expectation rule $E[Y] = E[E[Y|W]]$ can be applied to find the expected value of a function of $Y$: $E[g(Y)] = E[E[g(Y)|W]]$. Applying this rule to find $E[Y^2]$ for the distributions in Example 8.2, we have

$$
E[Y^2] = E[E[Y^2|W = w]] = E[2W^2] = 2 \times \left[1^2 \times \frac{1}{3} + 2^2 \times \frac{1}{3} + 3^2 \times \frac{1}{3}\right] = \frac{28}{3}.
$$

Then, $Var[Y] = E[Y^2] - (E[Y])^2 = \frac{28}{3} - 2^2 = \frac{16}{3}$.

## One more comment on the variance of a mixed distribution

We have mentioned several times that the variance of a mixed distribution is not, in general, equal to the weighted average of the variances of the component distributions. The conditioning approach we have just looked at provides a little more insight into this. In Example 8.2, we saw that $Var[Y|W]$ was a 3-point random variable, and we found its mean to be

$$
E[Var[Y|W]] = Var[Y|w=1] \times \frac{1}{3} + Var[Y|w=2] \times \frac{1}{3} + Var[Y|w=3] \times \frac{1}{3} = \frac{14}{3}.
$$

This is the weighted average of the variances of the component distributions in the mixture.

From the probability rule for variance of $Y$ by conditioning over $W$, we know that

$$
Var[Y] = E[Var[Y|W]] + Var[E[Y|W]].
$$

Therefore, $E[Var[Y|W]]$, the weighted average of the variance of the component distributions, is only part of $Var[Y]$. The full variance of $Y$ must also include $Var[E[Y|W]]$, which we saw was $\frac{2}{3}$ in Example 8.2.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 120 -->

8.2 Two Important Rules of Probability
105

There is a special case in which the variance of the mixed distribution is equal to the weighted average of the variances of the component distributions. That case occurs if $Var[E[Y|W]] = 0$.

What this means is that $E[Y|W]$ is the same numerical value for all possible value of $W = w$.

As an example to illustrate this, suppose we consider a mixture of an exponential distribution with mean 100 and a Pareto distribution with $\alpha = 3$ and $\theta = 200$, and with mixing weights of $\frac{1}{3}$ for the exponential distribution and $\frac{2}{3}$ for the Pareto distribution.

The mean of the Pareto is $\frac{\theta}{\alpha - 1} = 100$. Suppose that we define the random variable $W = \{1,2\}$ to have probabilities $P[W = 1] = \frac{1}{3}$ and $P[W = 2] = \frac{2}{3}$. Then suppose that we define $Y$ conditionally as $Y|W = 1$ is exponential with mean 100, and $Y|W = 2$ is Pareto with $\alpha = 3$, $\theta = 200$. Now we apply the relationship $Var[Y] = E[Var[Y|W]] + Var[E[Y|W]]$.

Since $E[Y|W = 1] = E[Y|W = 2] = 100$, it follows that $Var[E[Y|W]] = 0$. Then $Var[Y] = E[Var[Y|W]] = Var[Y|W = 1] \times \frac{1}{3} + Var[Y|W = 2] \times \frac{2}{3}$ is the weighted average of the variances of the component distributions.

Questions on mixtures of distributions have appeared frequently on many of the released exams. This is an important topic with which to be familiar. The conditioning approach used to describe a mixed distribution is particularly important in the case of continuous mixing which will be considered in the next section. Also, the two important probability rules discussed in this subsection have a wide range of application. In particular, they are important in analyzing compound distributions that we will look at a little later in this study guide.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 121 -->

Section 8 Mixture Of
n
Distributions

# Section 8 Problem Set

## Mixture Of $n$ Distributions

1.  A carnival gambling game involves spinning a wheel and then tossing a coin. The wheel lands on one of three colors, red, white or blue. There is a $1/2$ chance that the wheel lands on red, and there is a $3/8$ chance of white and a $1/8$ chance of blue. A coin of the color indicated by the wheel is then tossed. Red coins have a $50\%$ chance of tossing a head, white coins have a $3/4$ chance of tossing a head, and blue coins have a $7/8$ chance of tossing a head. If the game player tosses a head, she wins $100, if she does not toss a head she wins 0.

(a) Find the cost to play the game so that the carnival wins an average of $1 per play of the game.

(b) Let the amount won on one play of the game be $Y$. Find the variance of $Y$ in each of the following ways:

(i) $E[Y^2] - (E[Y])^2$, and (ii) $E[Var[Y|color]] + Var[E[Y|color]]$.

2.  Annual claim counts for each policyholder are independent and follow a common Negative Binomial distribution. A priori, the parameters for this distribution are $(r,\beta) = (1,4)$ or $(r,\beta) = (2,2)$ or $(r,\beta) = (4,1)$.

Each parameter set is considered equally likely. A policy file is sampled at random.

(a) Find the probability of at least one claim in the coming year.

(b) Find the variance of the number of claims for the policy in the coming year.

3.  A portfolio of insurance policies consists of two types of policies. Losses on Type 1 policies have a Pareto distribution with parameters $\alpha = 2, \theta = 100$. Losses on policies of Type 2 have an Inverse Pareto distribution with parameters $\tau = 2, \theta = 100$. The policies are evenly divided between the two types. A policy is chosen at random from the portfolio.

Show that the distribution of the loss on the randomly chosen policy is a Pareto distribution and identify the parameters.

4.  $X_{i}$ has a uniform distribution on the interval $[0,2^{i}]$ for $i = 1,2,3,\ldots$

$Y$ is a mixture of $X_{1},X_{2},X_{3},\ldots$ with mixing weights $a_1 = \frac{2}{3}, a_2 = \frac{2}{3^2}, a_3 = \frac{2}{3^3}, \ldots$

Find the mean and variance of $Y$ and $F_{Y}(1)$.

5.  $Y_{1}$ is a mixture of $X_{1}$ and $X_{2}$ with mixing weights $a$ and $1 - a$.

$Y_{2}$ is a mixture of $X_{3}$ and $X_{4}$ with mixing weights $b$ and $1 - b$.

$Z$ is a mixture of $Y_{1}$ and $Y_{2}$ with mixing weights $c$ and $1 - c$.

Show that $Z$ is a mixture of $X_{1}, X_{2}, X_{3}$ and $X_{4}$, and find the mixing weights.

6.  The random variable $X_{i}$ has the uniform distribution on the interval $(i - 1, i)$ for $i \geq 1$. Determine the distribution and density functions for a variable mixture of $X_{i}$'s.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 122 -->

Section 8 Problem Set
107

7. ☑ An insurer selects risks from a population that consists of three independent groups.
- The claims generation process for each group is Poisson.
- The first group consists of 50% of the population. These individuals are expected to generate one claim per year.
- The second group consists of 35% of the population. These individuals are expected to generate two claims per year.
- Individuals in the third group are expected to generate three claims per year.

An individual is chosen at random from the population, and the individual is observed until a claim occurs.

(i) The number of full years with no claims until the first claim year is denoted $Y$.
Find $E[Y]$.

(ii) Find the expected number of full years with no claims until the first claim year for each separate group. Find the weighted average of those 3 numbers.

8. ☑ You are given $E[X|Y = y] = 3y$ and $Var[X|Y = y] = 2$, where $Y$ has an exponential distribution with a mean of $\frac{1}{3}$. Find $Var[X]$.

(A) $\frac{1}{3}$

(B) 1

(C) $\frac{3}{2}$

(D) 2

(E) 3

9. ☑ The repair costs for boats in a marina have the following characteristics:

|  Boat Type | Number of boats | Probability that repair is needed | Mean of repair cost given a repair | Variance of repair cost given a repair  |
| --- | --- | --- | --- | --- |
|  Power Boats | 100 | 0.3 | 300 | 10,000  |
|  Sailboats | 300 | 0.1 | 1000 | 400,000  |
|  Luxury Yachts | 50 | 0.6 | 5000 | 2,000,000  |

At most one repair is required per boat each year. The marina budgets an amount, $Y$, equal to the aggregate mean repair costs plus the standard deviation of the aggregate repair costs. Calculate $Y$.

(A) 200,000

(B) 210,000

(C) 220,000

(D) 230,000

(E) 240,000

10. ☑ $X$ is a mixture of Poisson distributions with means 1, 2 and 3.
The mean of $X$ is 2.1 and the variance of $X$ is 2.59. Find $P[X = 0]$.

11. ☑ Random variable $Y$ is defined as the mixture of three uniform random variables:
Uniform on [0,1], Uniform on [0,2], Uniform on [0,4].
The median of $Y$ is $\frac{20}{21}$ and the mean of $Y$ is 1.2.
Find the variance of $Y$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 123 -->

108

Section 8 Mixture Of $n$ Distributions

# Section 8 Problem Set Solutions

1. The amounts won for each coin type are the component distributions:

Red coin: $X_R = \begin{cases} 100 &amp; \text{prob. } \frac{1}{2} \\ 0 &amp; \text{prob. } \frac{1}{2} \end{cases}$, White coin: $X_W = \begin{cases} 100 &amp; \text{prob. } \frac{3}{4} \\ 0 &amp; \text{prob. } \frac{1}{4} \end{cases}$,

Blue coin: $X_B = \begin{cases} 100 &amp; \text{prob. } \frac{7}{8} \\ 0 &amp; \text{prob. } \frac{1}{8} \end{cases}$.

$P[\text{Red}] = \frac{1}{2}$, $P[\text{White}] = \frac{3}{8}$, $P[\text{Blue}] = \frac{1}{8}$.

$Y =$ amount won is a mixture of $X_R, X_W$ and $X_B$, with the mixing weights above.

Then

$$
\begin{aligned}
P[Y = 100] &amp;= P[X_R = 100] \times P[\text{Red}] + P[X_W = 100] \times P[\text{White}] + P[X_B = 100] \times P[\text{Blue}] \\
&amp;= \left(\frac{1}{2}\right) \left(\frac{1}{2}\right) + \left(\frac{3}{4}\right) \left(\frac{3}{8}\right) + \left(\frac{7}{8}\right) \left(\frac{1}{8}\right) = \frac{41}{64}, \text{ and } P[Y = 0] = \frac{23}{64}.
\end{aligned}
$$

(a) The expected amount won is $100 \times \frac{41}{64} = 64.0625$ on a play of the game, so the carnival should charge the player 65.0625 per play.

(b) (i) $E[Y^2] = E[X_R^2] \times P[\text{Red}] + E[X_W^2] \times P[\text{White}] + E[X_B^2] \times P[\text{Blue}]$

$$
(100^2) \left(\frac{1}{2}\right) \left(\frac{1}{2}\right) + (100^2) \left(\frac{3}{4}\right) \left(\frac{3}{8}\right) + (100^2) \left(\frac{7}{8}\right) \left(\frac{1}{8}\right) = 6,406.25,
$$

or alternatively, $E[Y^2] = 100^2 \times \frac{41}{64} = 6,406.25$.

$Var[Y] = 6,406.25 - 64.0625^2 = 2,302.25$.

(ii) $Var[Y|\text{color}] = \begin{cases} 100^2 \times \frac{1}{2} \times \frac{1}{2} = 2500 &amp; \text{Red, prob. } \frac{1}{2} \\ 100^2 \times \frac{3}{4} \times \frac{1}{4} = 1875 &amp; \text{White, prob. } \frac{3}{8} \\ 100^2 \times \frac{7}{8} \times \frac{1}{8} = 1093.75 &amp; \text{Blue, prob. } \frac{1}{8} \end{cases}$

$E[Var[Y|\text{color}]] = 2500 \times \frac{1}{2} + 1875 \times \frac{3}{8} + 1093.75 \times \frac{1}{8} = 2089.84375$.

$E[Y|\text{color}] = \begin{cases} 100 \times \frac{1}{2} = 50 &amp; \text{Red, prob. } \frac{1}{2} \\ 100 \times \frac{3}{4} = 75 &amp; \text{White, prob. } \frac{3}{8} \\ 100 \times \frac{7}{8} = 87.5 &amp; \text{Blue, prob. } \frac{1}{8} \end{cases}$

$$
\begin{aligned}
Var[E[Y|\text{color}]] &amp;= (50^2) \left(\frac{1}{2}\right) + (75^2) \left(\frac{3}{8}\right) + (87.5^2) \left(\frac{1}{8}\right) - \left[(50) \left(\frac{1}{2}\right) + (75) \left(\frac{3}{8}\right) + (87.5) \left(\frac{1}{8}\right)\right]^2 \\
&amp;= 212.402344.
\end{aligned}
$$

Then $E[Var[Y|\text{color}]] + Var[E[Y|\text{color}]] = 2302.25$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 124 -->

Section 8 Problem Set Solutions
109

2. For a negative binomial distribution $X$ with parameters $r$ and $\beta$,
$P[X \geq 1] = 1 - P[X = 0] = 1 - (1 + \beta)^{-r}$. The mean of the negative binomial is $r\beta$, and the variance is $r\beta(1 + \beta)$. $Y$ is the mixture of three negative binomial random variables, with mixing weights of $\frac{1}{3}$ for each component.

(a) $P[Y \geq 1] = 1 - P[Y = 0]$
$$
\begin{aligned}
&amp;= 1 - \left[ P \left[ X _ {1} = 0 \right] \times \frac {1}{3} + P \left[ X _ {2} = 0 \right] \times \frac {1}{3} + P \left[ X _ {1} = 0 \right] \times \frac {1}{3} \right] \\
&amp;= 1 - \frac {1}{3} \times \left[ \frac {1}{1 + 4} + \frac {1}{(1 + 2) ^ {2}} + \frac {1}{(1 + 1) ^ {4}} \right] = .875463.
\end{aligned}
$$

(b) $Var[Y] = E[Var[Y|\text{component}]] + Var[E[Y|\text{component}]]$.

$$
\begin{aligned}
Var[Y|\text{component}] &amp;= \left\{
\begin{array}{ll}
Var[X_1] &amp;= 20 \quad \text{prob. } \frac{1}{3} \\
Var[X_2] &amp;= 12 \quad \text{prob. } \frac{1}{3} \\
Var[X_3] &amp;= 8 \quad \text{prob. } \frac{1}{3}
\end{array}
\right. \\
&amp;\rightarrow E[Var[Y|\text{component}]] = (20 \times \frac{1}{3} + 12 \times \frac{1}{3} + 8 \times \frac{1}{3}) = \frac{40}{3}.
\end{aligned}
$$

$$
E[Y|\text{component}] = \left\{
\begin{array}{ll}
E[X_1] &amp;= 4 \quad \text{prob. } \frac{1}{3} \\
E[X_2] &amp;= 4 \quad \text{prob. } \frac{1}{3} \\
E[X_3] &amp;= 4 \quad \text{prob. } \frac{1}{3}
\end{array}
\right.
\rightarrow Var[E[Y|\text{component}]] = 0.
$$

$$
Var[Y] = \frac {40}{3} + 0 = \frac {40}{3}.
$$

3. If $Y$ is the loss on the randomly chosen policy, then $Y$ is the mixture of the Pareto with $\alpha = 2$, $\theta = 100$ and the Inverse Pareto with $\tau = 2$, $\theta = 100$.
The mixing weights are $\frac{1}{2}$ for each component. The pdf of $Y$ is
$$
f_{Y}(y) = .5 \times \frac{2 \times 100^{2}}{(x + 100)^{3}} + .5 \times \frac{2 \times 100 \times x}{(x + 100)^{3}} = \frac{10,000 + 100 \times x}{(x + 100)^{3}} = \frac{100}{(x + 100)^{2}}.
$$

This is the pdf for a Pareto distribution with $\alpha = 1$, $\theta = 100$.

4. For each $i$, $E[X_i] = \frac{0 + 2^i}{2} = 2^{i-1}$ and $E[X_i^2] = \frac{(2^i)^2}{3} = \frac{4^i}{3}$.

$$
\begin{aligned}
E[Y] &amp;= \sum_{i=1}^{\infty} a_i \times E[X_i] = \sum_{i=1}^{\infty} \frac{2}{3^i} \times 2^{i-1} = \sum_{i=1}^{\infty} \frac{2^i}{3^i} \\
&amp;= \sum_{i=1}^{\infty} \left(\frac{2}{3}\right)^{i} = \frac{2}{3} \times \left[ 1 + \frac{2}{3} + \left(\frac{2}{3}\right)^{2} + \cdots \right] = \frac{2}{3} \times \frac{1}{1 - \frac{2}{3}} = 2
\end{aligned}
$$

$$
E[Y^2] = \sum_{i=1}^{\infty} a_i \times E[X_i^2] = \sum_{i=1}^{\infty} \frac{2}{3^i} \times \frac{4^i}{3} = \frac{2}{3} \times \sum_{i=1}^{\infty} \left(\frac{4}{3}\right)^{i}
$$

This sum is infinite, so $E[Y^2] = \infty$, and therefore $Var[Y] = \infty$.

$$
F_{Y}(1) = \sum_{i=1}^{\infty} a_i \times F_{X_i}(1) = \sum_{i=1}^{\infty} \frac{2}{3^i} \times \frac{1}{2^i} = \sum_{i=1}^{\infty} \frac{2}{6^i} = \frac{2}{6} \times \left[ 1 + \frac{1}{6} + \left(\frac{1}{6}\right)^{2} + \cdots \right] = \frac{2}{5}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 125 -->

110
Section 8 Mixture Of $n$ Distributions

5. $f_{Z}(z) = c \times f_{Y_{1}}(z) + (1 - c) \times f_{Y_{2}}(z)$
$$
\begin{aligned}
&amp;= c \times [a f_{X_{1}}(z) + (1 - a) f_{X_{2}}(z)] + (1 - c) \times [b f_{X_{3}}(z) + (1 - b) f_{X_{4}}(z)] \\
&amp;= c a f_{X_{1}}(z) + c (1 - a) f_{X_{2}}(z) + (1 - c) b f_{X_{3}}(z) + (1 - c) (1 - b) f_{X_{4}}(z)
\end{aligned}
$$

6. Suppose the mixture is based on $X_{1}, X_{2}, \ldots, X_{K}$ with mixing weights $a_{1}, a_{2}, \ldots, a_{K}$,
where $0 \leq a_{i} \leq 1$.
Then $f(x) = a_{i}$ for $i - 1 < x < i$, because $f_{X_{j}}(x) = 0$ for all $x$ not in interval $(j - 1, j)$.
$F(x) = \sum_{k=1}^{i-1} a_{k} + a_{i} \times (x - i + 1)$ for $i - 1 < x < i$, because
$F_{X_{j}}(x) = 1$ for $j < i$ and $F_{X_{j}}(x) = 0$ for $j > i$ when $i - 1 < x < i$.

7. (i) There are 3 component distributions in this mixture $W$. They are
$X_{1}$: Poisson mean 1, mixing weight .5,
$X_{2}$: Poisson mean 2, mixing weight .35, and
$X_{3}$: Poisson 3, mixing weight .15.
$W$ is the number of claims occurring in one year for the randomly chosen individual
We first consider the probability of no claims occurring in a one year period.
$$
\begin{aligned}
P[W = 0] &amp;= P[X_{1} = 0] \times P[\text{Type 1}] + P[X_{2} = 0] \times P[\text{Type 2}] \\
&amp;\quad + P[X_{3} = 0] \times P[\text{Type 3}] \\
&amp;= e^{-1} \times .5 + e^{-2} \times .35 + e^{-3} \times .15 = .238775.
\end{aligned}
$$
If $Y$ is the number of full years with no claim until the first claim year, then
$P[Y = k] = (.238775)^{k} \times .761225$.
This is a geometric distribution with $p_{0} = \frac{1}{1 + \beta} = .761225$, so that $\beta = .3137 = E[Y]$.

(ii) Group 1. $P[X_1 = 0] = e^{-1}$.
$P[k$ years with no claims until 1st claim year] $= e^{-k} \times (1 - e^{-1})$.
#years with no claims until 1st claim year has geometric distribution with $\frac{1}{1 + \beta} = 1 - e^{-1}$,
so $\beta_{1} = .581977 = E[\# \text{years with no claims until 1st claim year}]$.
Group 2: $P[X_2 = 0] = e^{-2}$.
$P[k$ years with no claims until 1st claim year] $= e^{-2k} \times (1 - e^{-2})$.
#years with no claims until 1st claim year has geometric distribution with $\frac{1}{1 + \beta} = 1 - e^{-2}$,
so $\beta_{2} = .156518 = E[\# \text{years with no claims until 1st claim year}]$.
Group 3: $P[X_3 = 0] = e^{-3}$.
$P[k$ years with no claims until 1st claim year] $= e^{-3k} \times (1 - e^{-3})$.
#years with no claims until 1st claim year has geometric distribution with $\frac{1}{1 + \beta} = 1 - e^{-3}$,
so $\beta_{3} = .052396 = E[\# \text{years with no claims until 1st claim year}]$.
Weighted average is $.581977 \times .5 + .156518 \times .35 + .052396 \times .15 = .3536$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 126 -->

Section 8 Problem Set Solutions
111

8. $Var[X] = Var[E[X|Y]] + E[Var[X|Y]] = Var[3Y] + E[2] = 9Var[Y] + 2 = 9 \times \frac{1}{9} + 2 = 3$ (the variance of an exponential random variable is the square of the mean).

Answer E

9. For each boat type we find the mean and the variance of the repair cost. The mean of the aggregate repair costs is the sum of the mean repair costs for the 450 boats, and assuming independence of boat repair costs for all 450 boats, the variance of the aggregate cost is the sum of the variances for the 450 boats.

For each type of boat, the repair cost is a mixture of 0 (if no repair is needed) and $X_{i}$ (repair cost variable for boat $i$ if a repair is needed). The mean repair cost for boat $i$ is

$E[X_i] \times \text{prob.}$ repaid is needed for boat $i$, and the second moment of the repair cost for boat $i$ is $E[X_i^2] \times \text{prob.}$ repaid is needed for boat $i$ (note that $E[X_i^2] = Var[X_i] + (E[X_i])^2$).

The variance of the repaid cost for boat $i$ is the second moment minus the square of the first moment.

Power boats:

Mean repair cost for one boat = $300(.3) = 90$,

second moment of repair cost for one boat = $[10,000 + 300^2](.3) = 30,000$.

Variance of repair cost for one power boat = $30,000 - 90^2 = 21,900$.

Sailboats:

Mean repair cost for one boat = $1000(.1) = 100$,

second moment of repair cost for one boat = $[400,000 + 1000^2](.1) = 140,000$.

Variance of repair cost for one power boat = $140,000 - 100^2 = 130,000$.

Luxury Yachts:

Mean repair cost for one boat = $5000(.6) = 3000$,

second moment of repair cost for one boat = $[2,000,000 + 5000^2](.6) = 16,200,000$.

Variance of repair cost for one power boat = $16,200,000 - 3000^2 = 7,200,000$.

The mean of the aggregate repair cost is $100(90) + 300(100) + 50(3000) = 189,000$, and the variance is $100(21,900) + 300(130,000) + 50(7,200,000) = 401,190,000$.

The amount budgeted by the marina is $189,000 + \sqrt{401,190,000} = 209,030$.

Answer B

10. With mixing weight $a$ applied to the Poisson with mean 1 and mixing weight $b$ applied to the Poisson with mean 2, the mean of $X$ is $E(X) = a + 2b + 3(1 - a - b) = 2.1$.

The second moment of $X$ is $E(X^2) = 2a + 6b + 12(1 - a - b) = 2.59 + 2.1^2 = 7.0$.

We get the two equations $2a + b = .9$ and $10a + 6b = 5$.

Solving these two equations results in $a = .2$ and $b = .5$.

Then $P[X = 0] = .2e^{-1} + .5e^{-2} + .3e^{-3} = .156$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 127 -->

Section 8 Mixture Of $\mathfrak{n}$ Distributions

11. We will denote the mixing weights as $a_1$ for the uniform [0,1] and $a_2$ for the uniform [0,2]. Then the mixing weight for uniform [0,4] is $a_3 = 1 - a_1 - a_2$. The cdf's of the mixing components are

$$
F_1(x) = x \text{ for } 0 \leq x \leq 1 \text{ for uniform } [0,1],
$$

$$
F_2(x) = \frac{x}{2} \text{ for } 0 \leq x \leq 2 \text{ for uniform } [0,2], \text{ and}
$$

$$
F_3(x) = \frac{x}{4} \text{ for } 0 \leq x \leq 4 \text{ for uniform } [0,4].
$$

The cdf for $Y$ is

$$
\begin{array}{l}
F_Y(x) = a_1 \times F_1(x) + a_2 \times F_2(x) + (1 - a_1 - a_2) \times F_3(x) \\
= a_1 \times x + a_2 \times \frac{x}{2} + (1 - a_1 - a_2) \times \frac{x}{4} = (3a_1 + a_2 + 1) \times \frac{x}{4}.
\end{array}
$$

Then $F_Y(\frac{20}{21}) = (3a_1 + a_2 + 1) \times \frac{5}{21} = .5$.

This equation can be written as $15a_1 + 5a_2 = 5.5$.

The means of the mixing components are

.5 for uniform [0,1], 1 for uniform [0,2], 2 for uniform [0,4].

The mean of $Y$ is $a_1 \times .5 + a_2 \times 1 + (1 - a_1 - a_2) \times 2 = 2 - 1.5a_1 - a_2 = 1.2$.

This equation can be written as $1.5a_1 + a_2 = .8$.

Solving the equations for $a_1$ and $a_2$ results in $a_1 = .2$ and $a_2 = .5$,

so $1 - a_1 - a_2 = .3$ (these are the mixing weights).

The 2nd moment of a uniform distribution on $[a,b]$ is $\frac{b^3 - a^3}{3(b - a)}$, so the 2nd moments of the mixing distributions are $\frac{1}{3}$ for uniform [0,1]. $\frac{4}{3}$ for uniform [0,2], $\frac{16}{3}$ for uniform [0,4].

The 2nd moment of $Y$ is the mixture of these 2nd moments, so

$$
E[Y^2] = .2 \times \frac{1}{3} + .5 \times \frac{4}{3} + .3 \times \frac{16}{3} = \frac{7}{3}.
$$

The variance of $Y$ is $E[Y^2] - (E[Y])^2 = \frac{7}{3} - (1.2)^2 = \frac{67}{75}$.

![img-0.jpeg](_assets/Section 8 Mixture Of n Distributions/p127-i0-img-0.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
