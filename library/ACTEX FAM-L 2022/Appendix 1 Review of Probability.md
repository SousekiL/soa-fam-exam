<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Appendix 1 Review of Probability -->



<!-- page 436 -->

# Appendix 1 Review of Probability

## Objectives

1. To summarize useful results in probability and distributions
2. To calculate mean and variance using cumulative distribution function or survival function

## 1.1 Probability Laws

Probability is a function of events. It satisfies the following three axioms:

1. Non-negativity: $\operatorname{Pr}(E) \geq 0$ for any event $E$
2. Normalization: $\operatorname{Pr}(S) = 1$, where $S$ is the sample space
3. Additivity: If $A$ and $B$ are two disjoint events (i.e., they cannot both happen), then $\operatorname{Pr}(A \cup B) = \operatorname{Pr}(A) + \operatorname{Pr}(B)$.

Axioms 2. and 3. can be used to show the complementation law:

$$
\operatorname{Pr}(A) + \operatorname{Pr}(A') = \operatorname{Pr}(A \cup A') = \operatorname{Pr}(S) = 1.
$$

If $A$ and $B$ are not disjoint, then we have the following general addition law:

$$
\operatorname{Pr}(A \cup B) = \operatorname{Pr}(A) + \operatorname{Pr}(B) - \operatorname{Pr}(A \cap B).
$$

## Conditional Probability

The conditional probability of an event $A$, given that an event $E$ has occurred (with non-zero probability), is defined by

$$
\operatorname{Pr}(A \mid E) = \frac{\operatorname{Pr}(A \cap E)}{\operatorname{Pr}(E)}.
$$

The following properties hold for conditional probability. For $\operatorname{Pr}(E) > 0$,

(1) $\operatorname{Pr}(S \mid E) = 1$
(2) If $A$ and $B$ are disjoint events, then $\operatorname{Pr}(A \cup B \mid E) = \operatorname{Pr}(A \mid E) + \operatorname{Pr}(B \mid E)$.

The multiplication law for two events is a direct consequence of the definition of conditional probability:

$$
\operatorname{Pr}(A \cap B) = \operatorname{Pr}(B) \operatorname{Pr}(A \mid B).
$$

The multiplication law can be extended to more than 2 events. For three events,

$$
\operatorname{Pr}(A \cap B \cap C) = \operatorname{Pr}(C) \operatorname{Pr}(B \mid C) \operatorname{Pr}(A \mid B \cap C).
$$

## Independence

Two events $A$ and $B$ are independent if the occurrence of $B$ provides no information that would alter the probability that $A$ has occurred, i.e., $\operatorname{Pr}(A \mid B) = \operatorname{Pr}(A)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 437 -->

424
Appendix 1 Review of Probability

Equivalently, we also have $\operatorname{Pr}(B \mid A) = \operatorname{Pr}(A)$, or

$$
\operatorname{Pr}(A \cap B) = \operatorname{Pr}(A) \times \operatorname{Pr}(B).
$$

## 1.2 Random Variables and Expectations

A random variable is a well-defined rule for assigning a *numerical value* to each possible outcome of an experiment. In the study of life contingencies, the underlying source of randomness is the uncertain lifetime of an insured.

We differentiate between two main classes of random variables: discrete and continuous.

### Discrete Random Variable

- For a discrete random variable, the set of all possible values that it can assume (range) is a countable set. The *probability mass function* (pmf) of a discrete random variable $X$ is denoted by

$$
p(x) = \Pr(X = x).
$$

The pmf of any discrete random variable must satisfy the following properties:

(1) $p(x) \geq 0$ for any $x \in \mathbf{R}$,

(2) $\sum_{x} p(x) = 1$.

- The cumulative distribution function (cdf) of $X$ is defined by

$$
F(x) = \Pr(X \leq x) = \sum_{y \leq x} p(y).
$$

### Continuous Random Variable

- For a continuous random variable, the set of all possible values that it assumes forms a “continuum” with $\operatorname{Pr}(X = x) = 0$ for each $x$. Every continuous random variable is associated with its *probability density function* $f(x)$ that satisfies the following properties:

(1) $f(x) \geq 0$ for any $x \in \mathbf{R}$,

(2) $\int_{-\infty}^{\infty} f(x) \, dx = 1$,

(3) $\operatorname{Pr}(a < X < b) = \int_{a}^{b} f(x) \, dx$ for $a \leq b$.

- The cumulative distribution function of $X$ is $F(x) = \operatorname{Pr}(X \leq x) = \int_{-\infty}^{x} f(y) \, dy$.

Probabilities of $X$ can be calculated using the cdf directly without using integration:

$$
\operatorname{Pr}(a < X < b) = F(b) - F(a).
$$

Given the cumulative distribution function of $X$, the density can be obtained from differentiation:

$$
f(x) = \frac{d}{dx} F(x).
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 438 -->

1.2 Random Variables and Expectations
425

The $p$-th percentile of a continuous random variable $X$ is the value $x_p$ such that $\mathbb{F}(x_p) = p$. The lower (upper) quartile is the 25(75)-th percentile. The median is the $50^{\text{th}}$ percentile. The mode is the value of $x$ such that the density attains a maximum.

## Expectation and Variance

The expectation (expected value) of a random variable $X$ is denoted by $\operatorname{E}(X)$:

$$
\operatorname{E}(X) = \begin{cases}
\sum_x x \operatorname{p}(x) &amp; X \text{ is discrete} \\
\int_{-\infty}^{\infty} x \operatorname{f}(x) \mathrm{d}x &amp; X \text{ is continuous}
\end{cases}
$$

Similarly, for $Y$ being a function of $X$, say, $Y = g(X)$, the expectation of $Y$ can be obtained from

$$
\operatorname{E}(Y) = \operatorname{E}[g(X)] = \begin{cases}
\sum_x g(x) \operatorname{p}(x) &amp; X \text{ is discrete} \\
\int_{-\infty}^{\infty} g(x) \operatorname{f}(x) \mathrm{d}x &amp; X \text{ is continuous}
\end{cases}
$$

There is no need to find the pmf or pdf of $Y$ in order to obtain $\operatorname{E}(Y)$.

The variance of a random variable is the average of the squared deviation of $X$:

$$
\operatorname{Var}(X) = \operatorname{E}\left[(X - \mu)^2\right] \text{ where } \mu = \operatorname{E}(X).
$$

Frequently, the variance of $X$ is obtained from the following short-cut:

$$
\operatorname{Var}(X) = \operatorname{E}(X^2) - [\operatorname{E}(X)]^2.
$$

The standard deviation of a random variable, $\operatorname{SD}(X)$, is the non-negative square root of $\operatorname{Var}(X)$.

Expectation and variance satisfy the following important properties. In the table below, $a$ and $b$ are constants, and $g$ and $h$ are real-valued functions.

|  Expectation | Variance  |
| --- | --- |
|  $\operatorname{E}(aX + b) = a\operatorname{E}(X) + b$ | $\operatorname{Var}(aX + b) = a^2\operatorname{Var}(X)$  |
|  $\operatorname{E}[g(X) + h(X)] = \operatorname{E}[g(X)] + \operatorname{E}[h(X)]$ | $\operatorname{Var}(X) = \operatorname{E}(X^2) - \operatorname{E}(X)^2$  |

Note also that

(1) $\operatorname{SD}(aX + b) = |a| \operatorname{SD}(X)$;
(2) Generally speaking, $\operatorname{Var}[g(X) + h(X)] \neq \operatorname{Var}[g(X)] + \operatorname{Var}[h(X)]$.

## Positive Continuous Random Variable

Positive continuous random variable plays a crucial role in life contingencies. Let $X$ be positive. Then for $d \geq 0$, we have the important property:

$$
\operatorname{E}\left[\min(X, d)^k\right] = \int_0^d k x^{k-1} [1 - \operatorname{F}(x)] \mathrm{d}x.
$$

Since you may very probably have not seen this formula before, let us show why it holds. It follows from the definition of expectation of a function of random variable

$$
\left(Y = \min(X, d)^k = \min(X^k, d^k)\right)
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 439 -->

426
Appendix 1 Review of Probability

that

$$
\begin{aligned}
\operatorname{E}\left[\min(X,d)^k\right] &amp;= \int_0^d x^k \operatorname{f}(x) \mathrm{d}x + \int_d^\infty d^k \operatorname{f}(x) \mathrm{d}x \\
&amp;= \int_0^d x^k \operatorname{f}(x) \mathrm{d}x + d^k \int_d^\infty \operatorname{f}(x) \mathrm{d}x \\
&amp;= \int_0^d x^k \operatorname{f}(x) \mathrm{d}x + d^k [1 - \operatorname{F}(d)].
\end{aligned}
$$

To handle $\int_0^d x^k \mathrm{f}(x) \mathrm{d}x$, we let $u = x^k$, so that $u' = kx^{k-1}$, and $v = 1 - \operatorname{F}(x)$, so that $v' = -\operatorname{f}(x)$. By integration by parts,

$$
\begin{aligned}
\int_0^d x^k \operatorname{f}(x) \mathrm{d}x &amp;= -\int_0^d x^k [-\operatorname{f}(x)] \mathrm{d}x \\
&amp;= -\left\{x^k [1 - \operatorname{F}(x)]\right\}_0^d + \int_0^d kx^{k-1} [1 - \operatorname{F}(x)] \mathrm{d}x \\
&amp;= -d^k [1 - \operatorname{F}(d)] + \int_0^d kx^{k-1} [1 - \operatorname{F}(x)] \mathrm{d}x
\end{aligned}
$$

and hence the asserted result holds.

There are two important special cases of this result. The first case is when $d = \infty$ and $k = 1$. This gives

$$
\operatorname{E}(X) = \int_0^\infty [1 - \operatorname{F}(x)] \mathrm{d}x.
$$

The second case is when $k = 2$. This gives

$$
\operatorname{E}\left[\min(X,d)^2\right] = 2 \int_0^d x [1 - \operatorname{F}(x)] \mathrm{d}x.
$$

Why are these formulas useful? In life contingencies, very frequently we focus on the survival function of a random variable $S(x) = 1 - \operatorname{F}(x)$. (This is what you are going to study in Chapter 1!) These formulas say that expectation and variance of $X$ can be obtained from $S$ or $F$. The density function is not needed!

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 440 -->

1.3 Special Univariate Probability Distributions
427

# 1.3 Special Univariate Probability Distributions

Some probability distributions appear quite frequently in life contingencies. It would save you lots of time if you know the following formulas.

## (a) The binomial distribution

Let $p$ be the probability of obtaining a success in a single Bernoulli trial. The binomial probability $\operatorname{Pr}(X = x)$ is the probability of getting $x$ successes in $n$ repeated Bernoulli trials. The pmf is

$$
\operatorname{Pr}(X = x) = \binom{n}{x} p^x q^{n - x}, \quad 0 \leq x \leq n.
$$

The mean and variance of $X$ are $\operatorname{E}(X) = np$ and $\operatorname{Var}(X) = npq$.

## (b) The geometric distribution

Consider a series of Bernoulli trials. Let $X$ be the number of failures before getting the first success. (Warning: We only count failures. The trial that results in a success is not counted towards $X$. In your elementary course you may have defined $Y$ as the number of trials until the first success appears. Then $Y = X + 1$.) Then

$$
\operatorname{Pr}(X = x) = q^x p, \quad x = 0, 1, 2, \dots
$$

The mean of $X$ is $\operatorname{E}(X) = q/p$ and the variance of $X$ is $\operatorname{Var}(X) = q/p^2$.

## (c) The (continuous) uniform distribution

$X$ is said to follow $\mathrm{U}(a,b)$ if $\mathrm{f}(x) = \frac{1}{b - a}$ for $a < x < b$.

You can use a geometric argument to find probabilities of a uniform random variable. To find $\operatorname{Pr}(c < X < d)$, where $c$ and $d$ both belong to $[a, b]$, think in terms of the ratio of the length of region desired $(c, d)$ to that of the sample space $(a, b)$. Then you immediately get

$$
\operatorname{Pr}(c < X < d) = \frac{d - c}{b - a}.
$$

Moments of $X: \operatorname{E}(X) = \frac{a + b}{2}$ and $\operatorname{Var}(X) = \frac{1}{12} (b - a)^2$.

## (d) The normal distribution

$X$ is said to follow $\mathrm{N}(\mu, \sigma^2)$ (note: $\sigma^2$ is the variance, $\sigma$ is the standard deviation) if

$$
f(x) = \frac{1}{\sigma \sqrt{2\pi}} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right) \quad \text{for all real } x.
$$

Probabilities of $X$ are not obtained from integration but from a normal table:

$$
\operatorname{Pr}(a < X < b) = \operatorname{Pr}\left(\frac{a - \mu}{\sigma} < Z \leq \frac{b - \mu}{\sigma}\right) = \Phi\left(\frac{b - \mu}{\sigma}\right) - \Phi\left(\frac{a - \mu}{\sigma}\right).
$$

In the above, $Z \sim \mathrm{N}(0,1)$ is a standard normal random variable, and $\Phi$ is its cdf. To find the value of $\Phi(z)$ for any $z$:

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 441 -->

428
Appendix 1 Review of Probability

(a) If $ z \geq 0 $, then use the normal table directly.

(Note: no linear interpolation is required for Exam FAM-L.)

(b) If $ z < 0 $, then use $ \Phi(z) = 1 - \Phi(-z) $.

It is worthwhile to remember the following three percentiles of the standard normal distribution.

$$
90^{\text{th}} \text{ percentile} = \Phi^{-1}(0.90) = 1.282
$$

$$
95^{\text{th}} \text{ percentile} = \Phi^{-1}(0.95) = 1.645
$$

$$
97.5^{\text{th}} \text{ percentile} = \Phi^{-1}(0.975) = 1.960
$$

These numbers can be used when you apply the central limit theorem (Section 2.6 of this appendix). You can also find these numbers from the normal table given in the exam. The table looks like this:

Values of $ z $ for selected values of $ \Pr(Z < z) $

|  z | 0.842 | 1.036 | 1.282 | 1.645 | 1.960 | 2.326 | 2.576  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Pr(Z < z) | 0.8 | 0.85 | 0.9 | 0.95 | 0.975 | 0.99 | 0.995  |

(e) The exponential distribution

A random variable $ X $ is said to follow an exponential distribution $ \operatorname{Exp}(\mu) $ with rate $ \mu $ if

$$
\mathrm{F}(x) = 1 - e^{-\mu x}, \text{ or equivalently, } \mathrm{f}(x) = \mu e^{-\mu x}, \text{ for } x \geq 0.
$$

Since the density is strictly decreasing, the mode of $ X $ is 0.

The median of $ X $ is obtained by solving $ 1 - e^{-\mu x} = 0.5 $, and this gives $ x = \frac{\ln 2}{\mu} $.

Now let us take a short detour to derive the mean and variance of $ X $ using the special formulas in Section 1 of this appendix. We have $ S(x) = 1 - \mathrm{F}(x) = e^{-\mu x} $. This means

$$
\mathrm{E}(X) = \int_{0}^{\infty} [1 - \mathrm{F}(x)] \mathrm{d}x = \int_{0}^{\infty} e^{-\mu x} \mathrm{d}x = -\frac{1}{\mu} \left[ e^{-\mu x} \right]_{0}^{\infty} = \frac{1}{\mu}.
$$

Also,

$$
\mathrm{E}(X^2) = 2 \int_{0}^{\infty} x [1 - \mathrm{F}(x)] \mathrm{d}x = 2 \int_{0}^{\infty} x e^{-\mu x} \mathrm{d}x = \frac{2}{\mu} \int_{0}^{\infty} x \overbrace{(\mu e^{-\mu x})}^{\mathrm{f}(x)} \mathrm{d}x = \frac{2}{\mu} \mathrm{E}(X) = \frac{2}{\mu^2}.
$$

This gives $ \operatorname{Var}(X) = \frac{2}{\mu^2} - \left( \frac{1}{\mu} \right)^2 = \frac{1}{\mu^2} $. Observe that no any integration by parts is needed!

You may have used the parameterization $ \mathrm{f}(x) = \frac{1}{\theta} e^{-x / \theta} $ (where $ \theta $ is the mean) in your elementary probability course before. However, in the study of life contingencies we would never use this form because it is the rate of death (or the force of mortality) that we would like to model.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 442 -->

1.4 Joint Distribution
429

The memoryless property of $\operatorname{Exp}(\mu)$ :

This is a very useful property for the study of lifetime distribution. Suppose that $X \sim \operatorname{Exp}(\mu)$. If we know that $X > x$, what is the probability that $X > x + h$, for $h$ being a positive constant? This is nothing but a question in conditional probability:

$$
\begin{array}{l}
\Pr (X > x + h \mid X > x) = \Pr (X > x + h \text{ and } X > x) / \Pr (X > x) \\
= \Pr (X > x + h) / \Pr (X > x) \\
= e^{-\mu (x + h) / e^{-\mu x}} \\
= e^{-\mu h}.
\end{array}
$$

This is the same as $\operatorname{Pr}(X > h)$. Putting in another way, given $X$ is greater than $x$, the excess of $X$ over $x$, which is $X - x$, has the same distribution as the original $X$:

$$
\Pr (X - x > h \mid X > x) = \Pr (X > h).
$$

It seems that $X$ has forgotten that it has already exceeded $x$.

## 1.4 Joint Distribution

### Two independent random variables

For $X$ and $Y$ being independent, the joint density and cdf of $X$ and $Y$ are simply given by the product of the marginal densities and cdfs:

$$
\begin{array}{l}
F_{X,Y}(x,y) = \Pr (X \leq x \text{ and } Y \leq y) = F_{X}(x) F_{Y}(y), \\
f_{X,Y}(x,y) = \frac{\partial^{2}}{\partial x \partial y} F_{X,Y}(x,y) = f_{X}(x) f_{Y}(y)
\end{array}
$$

Also, we have

$$
\operatorname{E}(XY) = \operatorname{E}(X) \operatorname{E}(Y)
$$

and

$$
\operatorname{Var}(aX + bY) = a^{2} \operatorname{Var}(X) + b^{2} \operatorname{Var}(Y).
$$

### Two dependent random variables

The chance that you need to use the formula for dependent random variables in Exam FAM-L is very low. What you need to know are just two formulas to compute variance and covariance. If $X$ and $Y$ are dependent, then

$$
\operatorname{Var}(aX + bY) = a^{2} \operatorname{Var}(X) + 2ab \operatorname{Cov}(X,Y) + b^{2} \operatorname{Var}(Y),
$$

where

$$
\operatorname{Cov}(X,Y) = \operatorname{E}[(X - \mu_{x})(Y - \mu_{y})] = \operatorname{E}(XY) - \operatorname{E}(X) \operatorname{E}(Y).
$$

(In the above, $\mu_{x} = \operatorname{E}(X)$ and $\mu_{y} = \operatorname{E}(Y)$.)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 443 -->

430
Appendix 1 Review of Probability

# 1.5 Conditional and Double Expectation

The conditional expectation of a random variable $X$, given that $Y = y$, is computed from the conditional probability mass function or conditional density of $X$ given $Y = y$:

$$
\operatorname{E}(X \mid Y = y) = \left\{ \begin{array}{c c} \sum_{x} x \mathrm{p}_{X \mid Y}(x \mid y) &amp; X \text{ is discrete} \\ \int_{-\infty}^{\infty} x \mathrm{f}_{X \mid Y}(x \mid y) \mathrm{d}x &amp; X \text{ is continuous} \end{array} \right.
$$

(The conditional probability mass function and conditional density function can be computed from

$$
\mathrm{p}_{X \mid Y}(x \mid y) = \mathrm{P}(X = x \mid Y = y) = \frac{\mathrm{p}_{XY}(x, y)}{\mathrm{p}_{Y}(y)}
$$

if $X$ and $Y$ are both discrete and

$$
\mathrm{f}_{X \mid Y}(x \mid y) = \frac{\mathrm{f}_{XY}(x, y)}{\mathrm{f}_{Y}(y)}
$$

if $X$ and $Y$ are both continuous. For Exam FAM-L, the conditional distribution is usually given.)

The conditional expectation of a function of a random variable $X$ given $Y = y$ is similarly defined as

$$
\operatorname{E}(\mathrm{g}(X) \mid Y = y) = \left\{ \begin{array}{c c} \sum_{x} \mathrm{g}(x) \mathrm{p}_{X \mid Y}(x \mid y) &amp; X \text{ is discrete} \\ \int_{-\infty}^{\infty} \mathrm{g}(x) \mathrm{f}_{X \mid Y}(x \mid y) \mathrm{d}x &amp; X \text{ is continuous} \end{array} \right.
$$

Rules for ordinary expectations hold for conditional expectations. For example,

$$
\begin{array}{l}
\operatorname{E}(aX + bZ + c \mid Y = y) = a \operatorname{E}(X \mid Y = y) + b \operatorname{E}(Z \mid Y = y) + c, \\
\operatorname{Var}(aX + b \mid Y = y) = a^{2} \operatorname{Var}(X \mid Y = y), \\
\operatorname{Var}(X \mid Y = y) = \operatorname{E}(X^{2} \mid Y = y) - [\operatorname{E}(X \mid Y = y)]^{2}.
\end{array}
$$

Notice that $\operatorname{E}(X \mid Y = y)$ is a function of $y$. It is not a random variable. The random variable version of conditional expectation is obtained by replacing $y$ with $Y$. For example, if $\operatorname{E}(X \mid Y = y) = 2y$, then $\operatorname{E}(X \mid Y) = 2Y$.

The double expectation formula and variance decomposition formulas say that

$$
\operatorname{E}[\mathrm{g}(X)] = \operatorname{E}[\operatorname{E}(\mathrm{g}(X) \mid Y)], \quad \operatorname{Var}(X) = \operatorname{E}[\operatorname{Var}(X \mid Y)] + \operatorname{Var}[\operatorname{E}(X \mid Y)].
$$

**Example 1.1.** Suppose that $\mathrm{f}_{X \mid Y}(x \mid y) = \frac{1}{y} e^{-x / y}$ for $x, y > 0$, and $Y \sim \operatorname{Exp}(1)$.

Find $\operatorname{E}(X)$, $\operatorname{Var}(X)$ and $\operatorname{Cov}(X, Y)$.

**Solution:** We know that conditional on $Y = y$, $X$ follows $\operatorname{Exp}(1/y)$. This means

$$
\operatorname{E}(X \mid Y = y) = y \quad \text{and} \quad \operatorname{Var}(X \mid Y = y) = y^{2}.
$$

The random variable versions are

$$
\operatorname{E}(X \mid Y) = Y \quad \text{and} \quad \operatorname{Var}(X \mid Y) = Y^{2}.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 444 -->

1.6 The Central Limit Theorem
431

We also note that since $Y \sim \operatorname{Exp}(1), \operatorname{E}(Y) = 1$ and $\operatorname{Var}(Y) = 1$.

So,

$$
\begin{array}{l}
\operatorname{E}(X) = \operatorname{E}[\operatorname{E}(X \mid Y)] = \operatorname{E}[Y] = 1, \\
\operatorname{E}(XY) = \operatorname{E}[\operatorname{E}(XY \mid Y)] = \operatorname{E}[Y\operatorname{E}(X \mid Y)] = \operatorname{E}(Y^2) = [\operatorname{E}(Y)]^2 + \operatorname{Var}(Y) = 2, \\
\operatorname{Var}(X) = \operatorname{E}[\operatorname{Var}(X \mid Y)] + \operatorname{Var}[\operatorname{E}(X \mid Y)] = \operatorname{E}(Y^2) + \operatorname{Var}(Y) = [\operatorname{E}(Y)]^2 + 2\operatorname{Var}(Y) = 3, \\
\operatorname{Cov}(X, Y) = \operatorname{E}(XY) - \operatorname{E}(X)\operatorname{E}(Y) = 2 - 1 \times 1 = 1,
\end{array}
$$

□

A very useful property that comes from conditioning is the following:

**Random Sum**

Let $\{X_i : i \geq 1\}$ be an independent and identically distributed sequence of random variables with mean $\mu_X$ and variance $\sigma_X^2$, and $N$ be a random variable taking values in $0,1,2,\ldots$. Let

$$
S = \sum_{i=1}^{N} X_i \quad (S = 0 \text{ if } N = 0).
$$

Then

$$
\operatorname{E}(S) = \operatorname{E}(N)\mu_X \quad \text{and} \quad \operatorname{Var}(S) = \operatorname{E}(N)\sigma_X^2 + \operatorname{Var}(N)(\mu_X)^2
$$

*Proof.* First we condition on the value of $N$. When $N$ is not random, it follows from elementary properties of expectation and variance of independent random variables that

$$
\operatorname{E}(S \mid N) = N\mu_X, \quad \operatorname{Var}(S \mid N) = N\sigma_X^2.
$$

So,

$$
\begin{array}{l}
\operatorname{E}(S) = \operatorname{E}(N\mu_X) = \operatorname{E}(N)\mu_X, \quad \text{and} \\
\operatorname{Var}(S) = \operatorname{E}\left(N\sigma_X^2\right) + \operatorname{Var}(N\mu_X) = \operatorname{E}(N)\sigma_X^2 + \operatorname{Var}(N)(\mu_X)^2.
\end{array}
$$

□

## 1.6 The Central Limit Theorem

Let $X_1, X_2, \ldots$ be a sequence of independent and identically distributed random variables each having mean $\mu$ and standard deviation $\sigma$, and let $S_n = X_1 + X_2 + \ldots + X_n$.

Then

$$
\frac{S_n - \operatorname{E}(S_n)}{\sqrt{\operatorname{Var}(S_n)}} = \frac{X_1 + \cdots + X_n - n\mu}{\sigma\sqrt{n}}
$$

is approximately $\mathbf{N}(0,1)$ distributed when $n$ is sufficiently large. That is,

$$
\Pr\left(\frac{X_1 + \cdots + X_n - n\mu}{\sigma\sqrt{n}} \leq a\right) \approx \Phi(a).
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 445 -->

^{}[]
