<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 1 Basic Probability -->



<!-- page 25 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 1

## Basic Probability

Reading: Loss Models Fifth Edition 3.1–3.2

This lesson is a very brief summary of probability. If you aren't familiar with probability already, and find this summary inadequate, you can read chapters 2 and 3 in *Loss Models*. If that isn't enough, you'll have to study a probability textbook. (Did you ever take Exam P?)

## 1.1 Functions and moments

The cumulative distribution function of a random variable $X$, usually just called the distribution function, is the probability $F(x) = \operatorname{Pr}(X \leq x)$. It defines $X$, and is right-continuous, meaning $\lim_{h \to 0} F(x + h) = F(x)$ for $h$ positive.

Some random variables are discrete (there are isolated points $x_i$ at which $\operatorname{Pr}(X = x_i)$ is nonzero) and some are continuous (meaning $F(x)$ is continuous, and differentiable except at a countable number of points). Some are mixed—they are continuous except at a countable number of points.

Some probability functions are:

- $S(x)$ is the survival function, the complement of $F(x)$, the probability of surviving longer than $x$, $\operatorname{Pr}(X > x)$.
- For a continuous random variable, $f(x)$ is the probability density function. $f(x) = \frac{\mathrm{d}}{\mathrm{d}x} F(x)$.
- For a discrete random variable, $p(x)$ is the probability mass function. $p(x) = \operatorname{Pr}(X = x)$. Often, $f(x)$ satisfies the same relations for continuous variables as $p(x)$ does for discrete variables.
- $h(x)$ is the hazard rate function. $h(x) = \frac{f(x)}{S(x)} = -\frac{\mathrm{d}\ln S(x)}{\mathrm{d}x}$. In International Actuarial Notation, $\mu_x$ is used for this. $h(x)$ is like a conditional density function, the conditional density given survival to time $x$.
- $H(x)$ is the cumulative hazard rate function.

$$
H(x) = \int_{-\infty}^{x} h(t) \, \mathrm{d}t = -\ln S(x)
$$

The distributions we will use will almost always assume nonnegative values only; in other words, $\operatorname{Pr}(X < 0) = 0$.

When the probability of a negative number is 0, we can set the lower bound of the integral to 0 instead of $-\infty$.

A schematic relating these probability functions is shown in Figure 1.1.

Why do we bother differentiating $F$ to obtain $f$? Because the density is needed for calculating moments. Moments of a random variable measure its center and dispersion. The expected value of $X$ is defined by

$$
\mathbf{E}[X] = \int_{-\infty}^{\infty} x f(x) \, \mathrm{d}x
$$

and more generally the expected value of a function of a random variable is defined by

$$
\mathbf{E}[g(X)] = \int_{-\infty}^{\infty} g(x) f(x) \, \mathrm{d}x
$$

For discrete variables, the integrals are replaced with sums.

The $n^{\text{th}}$ raw moment of $X$ is defined as $\mu_n' = \mathbf{E}[X^n]$. $\mu = \mu_1'$ is the mean. The $n^{\text{th}}$ central moment of $X$ ($n \neq 1$) is defined as $\mu_n = \mathbf{E}[(X - \mu)^n]$. Usually $n$ is a positive integer, but it need not be.

¹This $\mu_n$ has no connection to $\mu_x$, the force of mortality, part of International Actuarial Notation used in the study of life contingencies.



<!-- page 26 -->

1. BASIC PROBABILITY

![img-0.jpeg](_assets/Lesson 01 - Basic Probability/p26-i0-img-0.jpeg)
Figure 1.1: Relationships between probability functions

Expectation is linear, so the central moments can be calculated from the raw moments by binomial expansion. In the binomial expansion, the last two terms always merge, so we have

$$
\mu_ {2} = \mu_ {2} ^ {\prime} - \mu^ {2} \quad \text {instead of} \mu_ {2} ^ {\prime} - 2 \mu_ {1} ^ {\prime} \mu + \mu^ {2} \tag {1.1}
$$

$$
\mu_ {3} = \mu_ {3} ^ {\prime} - 3 \mu_ {2} ^ {\prime} \mu + 2 \mu^ {3} \quad \text {instead of} \mu_ {3} ^ {\prime} - 3 \mu_ {2} ^ {\prime} \mu + 3 \mu_ {1} ^ {\prime} \mu^ {2} - \mu^ {3} \tag {1.2}
$$

$$
\mu_ {4} = \mu_ {4} ^ {\prime} - 4 \mu_ {3} ^ {\prime} \mu + 6 \mu_ {2} ^ {\prime} \mu^ {2} - 3 \mu^ {4} \quad \text {instead of} \mu_ {4} ^ {\prime} - 4 \mu_ {3} ^ {\prime} \mu + 6 \mu_ {2} ^ {\prime} \mu^ {2} - 4 \mu_ {1} ^ {\prime} \mu^ {3} + \mu^ {4}
$$

Special functions of moments are:

- The variance is  $\operatorname{Var}(X) = \mu_2$ , and is denoted by  $\sigma^2$ .
- The standard deviation  $\sigma$  is the positive square root of the variance.
- The skewness is  $\gamma_{1} = \mu_{3} / \sigma^{3}$ .
- The kurtosis is  $\gamma_{2} = \mu_{4} / \sigma^{4}$ .
- The coefficient of variation is  $\sigma / \mu$ .

Skewness measures how weighted a distribution is. Roughly speaking, positive skewness indicates heavier weight on numbers above the mean and negative skewness indicates higher weight on numbers below the mean. A normal distribution has skewness of 0.

Kurtosis measures how flat a distribution is. A distribution with more values further away from the mean has higher kurtosis. A normal distribution has kurtosis of 3.

Skewness, kurtosis, and coefficient of variation are dimensionless. This means that if a random variable is multiplied by a positive constant, these three quantities are unchanged.

We will discuss important things you should know about variance in Lesson 3. For the meantime, let's repeat formula (1.1) using different notation, since it's so important:

$$
\operatorname {V a r} (X) = \mathbf {E} [ X ^ {2} ] - \mathbf {E} [ X ] ^ {2}
$$

Many times this is the best way to calculate variance.

For two random variables  $X$  and  $Y$ :

- The covariance is defined by  $\operatorname{Cov}(X, Y) = \mathbf{E}\big[(X - \mu_X)(Y - \mu_Y)\big]$ .
- The correlation coefficient is defined by  $\rho_{XY} = \mathrm{Cov}(X,Y) / (\sigma_X\sigma_Y)$ .

As with the variance, another formula for covariance is

$$
\operatorname {C o v} (X, Y) = \mathbf {E} [ X Y ] - \mathbf {E} [ X ] \mathbf {E} [ Y ]
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 27 -->

1.1. FUNCTIONS AND MOMENTS

For independent random variables,  $\operatorname{Cov}(X,Y) = 0$ . Also, the covariance of a variable with itself is its variance:  $\operatorname{Cov}(X,X) = \operatorname{Var}(X)$ .

When there are two random variables, one can extract single variable distributions by summing (discrete) or integrating (continuous) over the other. These single-variable distributions are known as marginal distributions.

A  $100p^{\mathrm{th}}$  percentile is a number  $\pi_p$  such that  $F(\pi_p) \geq p$  and  $F(\pi_p^-) \leq p$ . If  $F$  is strictly increasing, it is the unique point at which  $F(\pi_p) = p$ . A median is a  $50^{\mathrm{th}}$  percentile. We'll say more about percentiles later in this lesson.

A mode is  $x$  such that  $f(x)$  (or  $\operatorname{Pr}(X = x)$  for a discrete distribution) is maximized.

The moment generating function is  $M_X(t) = \mathbf{E}[e^{tX}]$  and the probability generating function is  $P_X(t) = \mathbf{E}[t^X]$ . One useful thing proved with moment generating functions is that a sum of  $n$  independent exponential random variables with mean  $\theta$  is a gamma random variable with parameters  $\alpha = n$  and  $\theta$ .

EXAMPLE 1A \* For the gamma distribution, as defined in the Loss Models Appendix:2

1. Calculate the coefficient of variation.
2. Calculate the skewness.
3. Calculate the limit of the kurtosis as  $\alpha \to \infty$ .
4. If  $X$  has a gamma distribution with  $\alpha = 5$  and  $\theta = 0.1$ , calculate  $\mathbf{E}[e^{X}]$ .

SOLUTION: 1. The appendix indicates that  $\mathbf{E}[X^k] = (\alpha + k - 1)(\alpha + k - 2)\dots (\alpha)\theta^k$ . Hence

$$
\begin{array}{l} \mathbf {E} \left[ X ^ {2} \right] = (\alpha + 1) \alpha \theta^ {2} \\ \mathbf {E} [ X ] ^ {2} = \alpha^ {2} \theta^ {2} \\ \sigma^ {2} = \alpha \theta^ {2} \\ \end{array}
$$

So the coefficient of variation is  $\frac{\sqrt{\alpha}\theta}{\alpha\theta} = \frac{1}{\sqrt{\alpha}}$ .

2. Note that all terms in the numerator and denominator have a factor of  $\theta^3$ , which cancels and therefore may be ignored. So without loss of generality we will set  $\theta = 1$ . The numerator of the skewness fraction is

$$
\begin{array}{l} \mathbf {E} \left[ X ^ {3} \right] - 3 \mathbf {E} \left[ X ^ {2} \right] \mu + 2 \mu^ {3} = (\alpha + 2) (\alpha + 1) \alpha - 3 (\alpha + 1) \alpha^ {2} + 2 \alpha^ {3} \\ = \alpha^ {3} + 3 \alpha^ {2} + 2 \alpha - 3 \alpha^ {3} - 3 \alpha^ {2} + 2 \alpha^ {3} \\ = 2 \alpha \\ \end{array}
$$

The denominator is  $\alpha^{3/2}$ , so the skewness is  $\frac{2}{\sqrt{\alpha}}$ . This goes to 0 as  $\alpha$  goes to  $\infty$ .

3. Once again,  $\theta$  may be ignored since  $\theta^4$  appears in both numerator and denominator. Setting  $\theta = 1$ , the variance is  $\alpha$  and the denominator of the kurtosis fraction is  $\sigma^4 = \alpha^2$ . The numerator is

$$
\mathbf {E} \left[ X ^ {4} \right] - 4 \mathbf {E} \left[ X ^ {3} \right] \mu + 6 \mathbf {E} \left[ X ^ {2} \right] \mu^ {2} - 3 \mu^ {4} = (\alpha + 3) (\alpha + 2) (\alpha + 1) (\alpha) - 4 (\alpha + 2) (\alpha + 1) \alpha^ {2} + 6 (\alpha + 1) \alpha^ {3} - 3 \alpha^ {4}
$$

We only need the highest degree non-zero term, since this will dominate as  $\alpha \to \infty$ . The coefficient of  $\alpha^4$  ( $1 - 4 + 6 - 3$ ) is zero, as is the coefficient of  $\alpha^3$  ( $6 - 12 + 6$ ), leaving  $\alpha^2$ , whose coefficient is  $11 - 8 = 3$ . The denominator is  $\alpha^2$ , so the kurtosis goes to  $\boxed{3}$  as  $\alpha \to \infty$ .

4. This is the moment generating function of the gamma distribution evaluated at 1,  $M(1)$ , which you can look up in the appendix:

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 28 -->

1. BASIC PROBABILITY

However, we'll carry out the calculation directly to illustrate expected values.

$$
\begin{array}{l}
\mathbf {E} \left[ e ^ {X} \right] = \int_ {0} ^ {\infty} e ^ {x} f (x) d x \\
= \int_ {0} ^ {\infty} \frac {e ^ {x}}{\Gamma (5) 0 . 1 ^ {5}} x ^ {4} e ^ {- 1 0 x} d x \\
= \int_ {0} ^ {\infty} \frac {1 0 ^ {5}}{\Gamma (5)} x ^ {4} e ^ {- 9 x} d x \\
= \left(\frac {1 0}{9}\right) ^ {5} \int_ {0} ^ {\infty} \frac {9 ^ {5}}{\Gamma (5)} x ^ {4} e ^ {- 9 x} d x \\
= \boxed {\left(\frac {1 0}{9}\right) ^ {5}} \\
\end{array}
$$

because the final integral is the integral of a gamma density with  $\alpha = 5$  and  $\theta = \frac{1}{9}$ , which must integrate to 1.

EXAMPLE 1B For an auto liability coverage, claim size follows a two-parameter Pareto distribution with parameters  $\theta = 10,000$  and  $\alpha$ . Median claim size is 5000.

Determine the probability of a claim being greater than 25,000.

SOLUTION: By definition of median,  $F(5000) = 0.5$ . But  $F(x) = 1 - \left(\frac{\theta}{\theta + x}\right)^{\alpha}$ , so we have

$$
\begin{array}{l}
1 - \left(\frac {1 0 , 0 0 0}{1 0 , 0 0 0 + 5 0 0 0}\right) ^ {\alpha} = 0. 5 \\
\alpha \ln \frac {2}{3} = \ln 0. 5 \\
\alpha = 1. 7 0 9 6 \\
\end{array}
$$

The probability of a claim being greater than 25,000 is  $1 - F(25,000)$ .

$$
1 - F (2 5, 0 0 0) = \left(\frac {1 0 , 0 0 0}{1 0 , 0 0 0 + 2 5 , 0 0 0}\right) ^ {1. 7 0 9 6} = \boxed {0. 1 1 7 5}
$$

## 1.2 Percentiles

Percentiles are a way of summarizing a distribution, an alternative to moments. We will discuss a special use for them, the Value-at-Risk risk measure, in Lesson 53.

Many times, instead of saying "the  $100p^{\text{th}}$  percentile" (and having to remember to multiply by 100), we prefer to say "the  $p^{\text{th}}$  quantile", which means the same thing.

Percentiles are essentially an inverse function. Roughly speaking, if  $F(x)$  is the cumulative distribution for  $X$ , a  $q^{\text{th}}$  quantile is a number  $x$  such that  $F(x) = q$ , or in other words it is  $F^{-1}(q)$ .

Here's the precise definition again:

A  $100p^{\text{th}}$  percentile of a random variable  $X$  is a number  $\pi_p$  satisfying these two properties:

1.  $\operatorname{Pr}(X \leq \pi_p) \geq p$
2.  $\operatorname{Pr}(X < \pi_p) \leq p$

If the cumulative distribution function  $F$  is continuous and strictly increasing, it is the unique point at which  $\operatorname{Pr}(X \leq \pi_p) = p$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 29 -->

1.2. PERCENTILES

![img-1.jpeg](_assets/Lesson 01 - Basic Probability/p29-i0-img-1.jpeg)
Figure 1.2: Plot of  $F(x)$  in example 1C, illustrating  $15^{\text{th}}$ ,  $50^{\text{th}}$ , and  $90^{\text{th}}$  percentiles.

In other words, the  $100p^{\text{th}}$  percentile is the  $x$  for which the graph of the cumulative distribution function  $F(x)$  equals or crosses the vertical level  $p$ .

Common continuous distributions have a cumulative distribution function that is strictly increasing except when equal to 0 or 1. For these functions, the quantile (other than the 0 and 100 percentiles) is the inverse function, which is one-to-one. On the other hand, for a discrete distribution, or any distribution with point masses, the inverse may not be defined or well-defined. At points where the inverse is not defined, a single number will be a  $q^{\text{th}}$  quantile for many  $q$ 's; at points where the inverse is not well-defined, many numbers will qualify as the  $q^{\text{th}}$  quantile.

Consider the following example:

EXAMPLE 1C A random variable  $X$  has the following distribution:

$F(x) = 0.2x$ $0\leq x\leq 1$

$\operatorname{Pr}(X = 2) = 0.35$

$\operatorname{Pr}(X = 3) = 0.35$

$\operatorname{Pr}(X = 4) = 0.10$

$\operatorname{Pr}(X = x) = 0$  otherwise

Calculate the  $15^{\mathrm{th}}$ ,  $50^{\mathrm{th}}$ , and  $90^{\mathrm{th}}$  percentiles of  $X$ .

SOLUTION: A graph of the distribution function makes it easier to understand what is going on. On a graph, the inverse function consists of starting on the  $y$ -axis, going to the right until you hit the function, then going straight down. A graph of  $F(x)$  is shown in Figure 1.2.

The  $15^{\text{th}}$  percentile has a unique well-defined inverse, since  $F(x)$  is continuous in the area where it is equal to 0.15. The inverse is 0.75;  $F(0.75) = 0.15$ .

$F(1) = 0.2$  and  $F(2) = 0.55$ ; there is no  $x$  such that  $F(x) = 0.5$ . However, the arrow from 0.5 hits a wall at  $x = 2$ , so 2 is the unique  $50^{\text{th}}$  percentile. We can verify that 2 is the unique  $50^{\text{th}}$  percentile according to the definition given above:  $\operatorname{Pr}(X < 2)$  is no greater than 0.5 (it is 0.2), and  $\operatorname{Pr}(X \leq 2)$  is at least 0.5 (it is 0.55). 2 is also every percentile from the  $20^{\text{th}}$  to the  $55^{\text{th}}$ .

The arrow from 0.9 doesn't hit a wall; it hits a horizontal line going from 3 to 4. There is no unique  $90^{\text{th}}$  percentile; every number from 3 to 4 is a  $90^{\text{th}}$  percentile.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 30 -->

1. BASIC PROBABILITY

# 1.3 Conditional probability and expectation

The probability of event $A$ given $B$, assuming $\operatorname{Pr}(B) \neq 0$, is

$$
\Pr(A \mid B) = \frac{\Pr(A \cap B)}{\Pr(B)}
$$

where $\operatorname{Pr}(A \cap B)$ is the probability of both $A$ and $B$ occurring. A corresponding definition for continuous distributions uses the density function $f$ instead of $\operatorname{Pr}$:

$$
f_X(x \mid y) = \frac{f(x, y)}{f(y)}
$$

where $f(y) = \int f(x,y) \, \mathrm{d}x \neq 0$.

Two important theorems are Bayes' Theorem and the Law of Total Probability:

**Theorem 1.1 (Bayes' Theorem)**

$$
\Pr(A \mid B) = \frac{\Pr(B \mid A) \Pr(A)}{\Pr(B)}
$$

Correspondingly for continuous distributions

$$
f_X(x \mid y) = \frac{f_Y(y \mid x) f_X(x)}{f_Y(y)}
$$

**Theorem 1.2 (Law of Total Probability)** If $B_i$ is a set of exhaustive (in other words, $\operatorname{Pr}(\cup_i B_i) = 1$) and mutually exclusive (in other words $\operatorname{Pr}(B_i \cap B_j) = 0$ for $i \neq j$) events, then for any event $A$,

$$
\Pr(A) = \sum_i \Pr(A \cap B_i) = \sum_i \Pr(B_i) \Pr(A \mid B_i)
$$

Correspondingly for continuous distributions,

$$
\Pr(A) = \int \Pr(A \mid x) f(x) \, \mathrm{d}x
$$

Expected values can be factored through conditions too:

$$
\boxed{\text{Conditional Mean Formula}} \quad \mathbf{E}_X[X] = \mathbf{E}_Y[\mathbf{E}_X[X \mid Y]] \tag{1.3}
$$

This formula is one of the *double expectation* formulas.³ More generally for any function $g$

$$
\mathbf{E}_X[g(X)] = \mathbf{E}_Y[\mathbf{E}_X[g(X) \mid Y]]
$$

Here are examples of this important theorem.

**EXAMPLE 1D** There are two types of actuarial students, bright and not-so-bright. For each exam, the probability that a bright student passes it is 80%, and the probability that a not-so-bright student passes it is 40%. All students start with Exam 1 and take the exams in sequence, and drop out as soon as they fail one exam. An equal number of bright and not-so-bright students take Exam 1.

Determine the probability that a randomly selected student taking Exam 3 will pass.

³Conditional variance, formula (4.1), is the other one.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 31 -->

Solution: A common wrong answer to this question is $0.5(0.8)+0.5(0.4)=0.6$. This is an incorrect application of the Law of Total Probability. The probability that a student taking Exam 3 is bright is more than 0.5, because of the elimination of the earlier exams.

A correct way to calculate the probability is to first calculate the probability that a student is taking Exam 3 given the two types of students. Let $I_{1}$ be the event of being bright initially (before taking Exam 1) and $I_{2}$ the event of not being bright initially. Let $E$ be the event of taking Exam 3. Then by Bayes Theorem and the Law of Total Probability,

$\Pr(I_{1}\mid E)$ $=\frac{\Pr(E\mid I_{1})\Pr(I_{1})}{\Pr(E)}$
$\Pr(E)$ $=\Pr(E\mid I_{1})\Pr(I_{1})+\Pr(E\mid I_{2})\Pr(I_{2})$

Now, the probability that one takes Exam 3 if bright is the probability of passing the first two exams, or $0.8^{2}=0.64$. If not-so-bright, the probability is $0.4^{2}=0.16$. So we have

$\Pr(E)$ $=0.64(0.5)+0.16(0.5)=0.4$
$\Pr(I_{1}\mid E)$ $=\frac{(0.64)(0.5)}{0.4}=0.8$

and $\Pr(I_{2}\mid E)=1-0.8=0.2$ (or you could go through the above derivation with $I_{2}$ instead of $I_{1}$). Now we’re ready to apply the Law of Total Probability to the conditional distributions given $E$ to answer the question. Let $P$ be the event of passing Exam 3. Then

$\Pr(P\mid E)$ $=\Pr(P\mid I_{1}\&E)\Pr(I_{1}\mid E)+\Pr(P\mid I_{2}\&E)\Pr(I_{2}\mid E)$
$=(0.8)(0.8)+(0.4)(0.2)=\boxed{0.72}$ ∎

Now let’s do a continuous example.

###### Example 1E

Claim sizes follow an exponential distribution with mean $\theta$. The parameter $\theta$ varies by insured. Over all insureds, $\theta$ has a distribution with the following density function:

$f(\theta)=\frac{1}{\theta^{2}}\qquad 1\leq\theta<\infty$

Calculate the probability that a claim from a randomly selected insured will be greater than 0.5.

Solution: The probability that a claim is greater than 0.5 given an insured with claim sizes having an exponential distribution with mean $\theta$ is

$1-F(0.5\mid\theta)=1-\left(1-e^{-0.5/\theta}\right)=e^{-0.5/\theta}$

By the Law of Total Probability, the probability of a claim greater than 0.5 from a randomly selected insured is therefore

$\Pr(X>0.5)=\int_{1}^{\infty}e^{-0.5/\theta}\left(\frac{1}{\theta^{2}}\right)\mathrm{d}\theta$

This integral is calculated using the substitution $u=-0.5/\theta$. If you need a refresher on how to carry out the substitution, see the sidebar.

$\int_{1}^{\infty}e^{-0.5/\theta}\left(\frac{1}{\theta^{2}}\right)\mathrm{d}\theta$ $=2e^{-0.5/\theta}\Big{|}_{1}^{\infty}$
$=2\left(1-e^{-0.5}\right)=2(1-0.606531)=\boxed{0.786939}$

Incidentally, the distribution of $\theta$ is a single-parameter Pareto distribution with parameters $\theta=1$ (a different $\theta$) and $\alpha=1$. Recognizing distributions is helpful, since then you can look up the moments in the table if you need them, rather than calculating them.

The unconditional distribution of this example is a continuous mixture. Section 4.1 will discuss mixtures.



<!-- page 32 -->

1. BASIC PROBABILITY

Carrying out the substitution in Example 1E

We want to evaluate

$$
\int_ {1} ^ {\infty} e ^ {- 0. 5 / \theta} \left(\frac {1}{\theta^ {2}}\right) d \theta
$$

Set  $u = -0.5 / \theta$ . Then  $\mathrm{d}u = (0.5 / \theta^2)\mathrm{d}\theta$ , so the integrand is

$$
e ^ {u} \left(\frac {1}{\theta^ {2}}\right) \frac {\theta^ {2} \mathrm {d} u}{0 . 5} = 2 e ^ {u} \mathrm {d} u
$$

We must also change the bounds. When  $\theta = 1$ ,  $u = -0.5 / 1 = -0.5$ , and when  $\theta = \infty$ ,  $u = 0$ . The resulting integral is

$$
\int_ {- 0. 5} ^ {0} 2 e ^ {u} \mathrm {d} u = 2 e ^ {u} \Big | _ {- 0. 5} ^ {0} = 2 - 2 e ^ {- 0. 5}
$$

This is the same as in the text.

Once you are familiar with this procedure, you won't have to carry out all of these steps. Whenever you see an integrand comprising of the exponential of a function multiplied by the function's derivative, you will know that the antiderivative of that is just the exponential of the function.

# 1.4 The empirical distribution

There are many continuous and discrete probability distributions in the tables you get at the exam. However, every time you have a sample, you can create a probability distribution based on it.

Given a sample  $x_{1},\ldots ,x_{n}$ , the empirical distribution is the probability distribution assigning a probability of  $\frac{1}{n}$  to each item in the sample. It is a discrete distribution.

EXAMPLE 1F You are given the sample 1, 1, 2, 3, 5.

Calculate:

1. The empirical mean.
2. The empirical variance.
3. The empirical skewness.
4. The empirical  $80^{\mathrm{th}}$  percentile.
5. The empirical probability generating function.

SOLUTION: The empirical distribution assigns a probability of  $1/5$  to each point, so we have

|  x | 1 | 2 | 3 | 5  |
| --- | --- | --- | --- | --- |
|  Pr(X=x) | 0.4 | 0.2 | 0.2 | 0.2  |

1. The mean is  $0.4(1) + 0.2(2) + 0.2(3) + 0.2(5) = \boxed{2.4}$ .
2. The variance is

$$
\sigma^ {2} = 0. 4 (1 - 2. 4) ^ {2} + 0. 2 (2 - 2. 4) ^ {2} + 0. 2 (3 - 2. 4) ^ {2} + 0. 2 (5 - 2. 4) ^ {2} = \boxed {2. 2 4}
$$

Alternatively, you could calculate the second raw moment and subtract the square of the mean:

$$
\begin{array}{l} \mu_ {2} ^ {\prime} = 0. 4 \left(1 ^ {2}\right) + 0. 2 \left(2 ^ {2}\right) + 0. 2 \left(3 ^ {2}\right) + 0. 2 \left(5 ^ {2}\right) = 8 \\ \sigma^ {2} = 8 - 2. 4 ^ {2} = 2. 2 4. \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 33 -->

1.4. THE EMPIRICAL DISTRIBUTION

3. The raw third moment is

$$
\mu_ {3} ^ {\prime} = 0. 4 (1 ^ {3}) + 0. 2 (2 ^ {3}) + 0. 2 (3 ^ {3}) + 0. 2 (5 ^ {3}) = 3 2. 4
$$

The coefficient of skewness is

$$
\gamma_ {1} = \frac {3 2 . 4 - 3 (8) (2 . 4) + 2 (2 . 4 ^ {3})}{2 . 2 4 ^ {3 / 2}} = \boxed {0. 7 3 0 1 9 6}
$$

4. Any number  $x$  such that  $\operatorname{Pr}(X < x) \leq 0.8$  and  $\operatorname{Pr}(X \leq x) \geq 0.8$  is an  $80^{\text{th}}$  percentile. This is true for  $3 \leq x \leq 5$ . In fact, the graph of the distribution is horizontal between 3 and 5. So the set of  $80^{\text{th}}$  percentiles is  $[x : 3 \leq x \leq 5]$ .
5.  $P(z) = \mathbf{E}[z^x] = 0.4z + 0.2z^2 + 0.2z^3 + 0.2z^5$

Table 1.1: Summary of Probability Concepts

|  Probability Functions  |   |
| --- | --- |
|  F(x) = Pr(X ≤ x)  |   |
|  S(x) = 1 - F(x)  |   |
|  f(x) = dF(x)/dx  |   |
|  H(x) = -ln S(x)  |   |
|  h(x) = dH(x)/dx = f(x)/S(x)  |   |
|  Functions of random variables  |   |
|  Expected value | E[g(X)] = ∫∞-∞ g(x)f(x)dx  |
|  nthraw moment | μ′n = E[Xn]  |
|  nthcentral moment | μn = E[(X - μ)n]  |
|  Variance | σ2 = E[(X - μ)2] = E[X2] - μ2  |
|  Skewness | γ1 = μ3/σ3 = μ′3 - 3μ′2μ + 2μ3/σ3 μ′4 - 4μ′3μ  |
|  Kurtosis | γ2 = μ4/σ4 = +6μ′2μ2 - 3μ4/σ4  |
|  • Standard deviation (σ) is positive square root of variance  |   |
|  • Coefficient of variation is σ/μ.  |   |
|  • 100pth percentile π is any point satisfying F(π-) ≤ p and F(π) ≥ p. If F is continuous, it is the unique point satisfying F(π) = p.  |   |
|  • Median is 50th percentile; nthquartile is 25nth percentile.  |   |

- Mode is  $x$  which maximizes  $f(x)$ .
-  $M_X^{(n)}(0) = \operatorname{E}[X^n]$ , where  $M^{(n)}$  is the  $n^{\text{th}}$  derivative
$\frac{P_X^{(n)}(0)}{n!} = \operatorname{Pr}(X = n)$
-  $P_X^{(n)}(1)$  is the  $n^{\text{th}}$  factorial moment of  $X$ .
- Bayes' Theorem:

$$
\Pr (A \mid B) = \frac {\Pr (B \mid A) \Pr (A)}{\Pr (B)}
$$

$$
f _ {X} (x \mid y) = \frac {f _ {Y} (y \mid x) f _ {X} (x)}{f _ {Y} (y)}
$$

Law of Total Probability:

If  $B_{i}$  is a set of exhaustive (in other words,  $\operatorname{Pr}(\cup_{i}B_{i}) = 1$ ) and mutually exclusive (in other words  $\operatorname{Pr}(B_{i} \cap B_{j}) = 0$  for  $i \neq j$ ) events, then for any event  $A$ ,

$$
\Pr (A) = \sum_ {i} \Pr (A \cap B _ {i}) = \sum_ {i} \Pr (B _ {i}) \Pr (A \mid B _ {i})
$$

Correspondingly for continuous distributions,

$$
\Pr (A) = \int \Pr (A \mid x) f (x) d x
$$

- Conditional Expectation Formula:

$$
\mathbf {E} _ {X} [ X ] = \mathbf {E} _ {Y} \left[ E _ {X} [ X \mid Y ] \right] \tag {1.3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 34 -->

1. BASIC PROBABILITY

# Exercises

1.1. The random variable $X$ has a uniform distribution on $[0, 1]$.

Let $h(x)$ be its hazard rate function.

Calculate $h(0.75)$.

1.2. For a random variable $X$ you are given that

i) The mean is 4.
ii) The variance is 2.
iii) The raw third moment is 3.

Determine the skewness of $X$.

1.3. [C-F06:3] You are given a random sample of 10 claims consisting of two claims of 400, seven claims of 800, and one claim of 1600.

Determine the empirical skewness coefficient.

(A) Less than 1.0
(B) At least 1.0, but less than 1.5
(C) At least 1.5, but less than 2.0
(D) At least 2.0, but less than 2.5
(E) At least 2.5

1.4. A random variable $X$ has a gamma distribution with parameters $\alpha = 2, \theta = 100$.

Determine the kurtosis of $X$.

1.5. [4B-S93:34] (1 point) Claim severity has the following distribution:

|  Claim Size | Probability  |
| --- | --- |
|  100 | 0.05  |
|  200 | 0.20  |
|  300 | 0.50  |
|  400 | 0.20  |
|  500 | 0.05  |

Determine the distribution's skewness.

(A) $-0.25$
(B) 0
(C) 0.15
(D) 0.35
(E) Cannot be determined

1.6. [4B-F98:27] (2 points) Determine the skewness of a gamma distribution with a coefficient of variation of 1.

Hint: The skewness of a distribution is defined to be the third central moment divided by the cube of the standard deviation.

(A) 0
(B) 1
(C) 2
(D) 4
(E) 6

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 35 -->

EXERCISES FOR LESSON 1
13

1.7. ☐ For a dental policy, you are given

i) The policy pays for basic and major dental services.
ii) The number of basic dental services per year follows a binomial distribution with $m = 2$, $q = 0.3$.
iii) The number of major dental services per year follows a binomial distribution with $m = 2$, $q = 0.2$.
iv) The variance of the total number of services per year is 0.6.

Determine the covariance of the number of basic and the number of major dental services per year.

(A) $-0.14$
(B) $-0.07$
(C) $0.05$
(D) $0.10$
(E) $0.14$

1.8. ☐ You are given the following joint distribution of two random variables $X$ and $Y$:

|  (x,y) | Pr((X,Y) = (x,y)) | (x,y) | Pr((X,Y) = (x,y))  |
| --- | --- | --- | --- |
|  (0,0) | 0.45 | (1,0) | 0.20  |
|  (0,1) | 0.10 | (1,1) | 0.15  |
|  (0,2) | 0.05 | (2,1) | 0.05  |

Calculate the correlation of $X$ and $Y$.

1.9. ☐ You are given the following joint distribution of two random variables $X$ and $Y$:

|  (x,y) | Pr((X,Y) = (x,y)) | (x,y) | Pr((X,Y) = (x,y)) | (x,y) | Pr((X,Y) = (x,y))  |
| --- | --- | --- | --- | --- | --- |
|  (1,1) | 0.32 | (1,2) | 0.22 | (1,3) | 0.12  |
|  (2,1) | 0.24 | (2,3) | 0.10 |  |   |

Calculate the third central moment of $X$.

1.10. ☐ [4B-S95:28] (2 points) You are given the following:

- For any random variable $X$ with finite first three moments, the skewness of the distribution of $X$ is denoted $\operatorname{Sk}(X)$.
- $X$ and $Y$ are independent, identically distributed random variables with mean = 0 and finite second and third moments.

Which of the following statements must be true?

1. $2\operatorname{Sk}(X) = \operatorname{Sk}(2X)$
2. $-\operatorname{Sk}(Y) = \operatorname{Sk}(-Y)$
3. $|\operatorname{Sk}(X)| \geq |\operatorname{Sk}(X + Y)|$

(A) 2
(B) 3
(C) 1,2
(D) 2,3
(E) None of A, B, C, or D

1.11. ☐ [4B-S97:21] (2 points) You are given the following:

- Both the mean and the coefficient of variation of a particular distribution are 2.
- The third moment of this distribution about the origin is 136.

Determine the skewness of this distribution.

Hint: The skewness of a distribution is defined to be the third central moment divided by the cube of the standard deviation.

(A) $1/4$
(B) $1/2$
(C) 1
(D) 4
(E) 17

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 36 -->

1. BASIC PROBABILITY

1.12. [4-S01:3] You are given the following times of first claim for five randomly selected auto insurance policies observed from time $t = 0$:

1   2   3   4   5

Calculate the kurtosis of this sample.

(A) 0.0
(B) 0.5
(C) 1.7
(D) 3.4
(E) 6.8

1.13. [4B-S97:24] (2 points) The random variable $X$ has the density function

$$
f(x) = \frac{4x}{(1 + x^2)^3},\ 0 < x < \infty.
$$

Determine the mode of $X$.

(A) 0
(B) Greater than 0, but less than 0.25
(C) At least 0.25, but less than 0.50
(D) At least 0.50, but less than 0.75
(E) At least 0.75

1.14. [3-F01:37] For watches produced by a certain manufacturer:

i) Lifetimes follow a single-parameter Pareto distribution with $\alpha > 1$ and $\theta = 4$.
ii) The expected lifetime of a watch is 8 years.

Calculate the probability that the lifetime of a watch is at least 6 years.

(A) 0.44
(B) 0.50
(C) 0.56
(D) 0.61
(E) 0.67

1.15. [C-F06:9] You are given:

i) For $Q = q, X_1, X_2, \ldots, X_m$ are independent, identically distributed Bernoulli random variables with parameter $q$.
ii) $S_m = X_1 + X_2 + \cdots + X_m$
iii) The prior distribution of $Q$ is beta with $a = 1, b = 99$, and $\theta = 1$.

Determine the smallest value of $m$ such that the mean of the marginal distribution of $S_m$ is greater than or equal to 50.

(A) 1082
(B) 2164
(C) 3246
(D) 4950
(E) 5000

1.16. [4B-F99:29] (2 points) You are given the following:

- A is a random variable with mean 5 and coefficient of variation 1.
- B is a random variable with mean 5 and coefficient of variation 1.
- C is a random variable with mean 20 and coefficient of variation $1/2$.
- A, B, and C are independent.
- $X = A + B$.
- $Y = A + C$.

Determine the correlation coefficient between $X$ and $Y$.

(A) $-2 / \sqrt{10}$
(B) $-1 / \sqrt{10}$
(C) 0
(D) $1 / \sqrt{10}$
(E) $2 / \sqrt{10}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 37 -->

EXERCISES FOR LESSON 1
15

1.17. [CAS3-F03:17] Losses have an Inverse Exponential distribution. The mode is 10,000.

Calculate the median.

(A) Less than 10,000
(B) At least 10,000, but less than 15,000
(C) At least 15,000, but less than 20,000
(D) At least 20,000, but less than 25,000
(E) At least 25,000

1.18. [CAS3-F03:19] For a loss distribution where $x \geq 2$, you are given:

i) The hazard rate function: $h(x) = z^2 / 2x$, for $x \geq 2$
ii) A value of the distribution function: $F(5) = 0.84$

Calculate $z$.

(A) 2
(B) 3
(C) 4
(D) 5
(E) 6

1.19. A Pareto distribution has parameters $\alpha = 4$ and $\theta = 1$.

Determine its skewness.

(A) Less than 7.0
(B) At least 7.0, but less than 7.5
(C) At least 7.5, but less than 8.0
(D) At least 8.0, but less than 8.5
(E) At least 8.5

1.20. [CAS3-S04:28] A pizza delivery company has purchased an automobile liability policy for its delivery drivers from the same insurance company for the past five years. The number of claims filed by the pizza delivery company as the result of at-fault accidents caused by its drivers is shown below:

|  Year | Claims  |
| --- | --- |
|  2002 | 4  |
|  2001 | 1  |
|  2000 | 3  |
|  1999 | 2  |
|  1998 | 15  |

Calculate the skewness of the empirical distribution of the number of claims per year.

(A) Less than 0.50
(B) At least 0.50, but less than 0.75
(C) At least 0.75, but less than 1.00
(D) At least 1.00, but less than 1.25
(E) At least 1.25

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 38 -->

1. BASIC PROBABILITY

1.21. [CAS3-F04:28] A large retailer of personal computers issues a warranty contract with each computer that it sells. The warranty covers any cost to repair or replace a defective computer within the first 30 days of purchase. 40% of all claims are easily resolved with minor technical help and do not involve any cost to replace or repair. If a claim involves some cost to replace or repair, the claim size is distributed as a Weibull with parameters $\tau = 1/2$ and $\theta = 30$.

Which of the following statements are true?

1. The expected cost of a claim is $60.
2. The survival function at $60 is 0.243.
3. The hazard rate at $60 is 0.012.

(A) 1 only.
(B) 2 only.
(C) 3 only.
(D) 1 and 2 only.
(E) 2 and 3 only.

1.22. You are given for the random variable $X$:

i) $\mathbf{E}[X] = 3$
ii) $\operatorname{Var}(X) = 100$
iii) $\mathbf{E}[X^3] = 30$

Calculate the skewness of $X$.

(A) Less than $-1$
(B) At least $-1$, but less than $-0.5$
(C) At least $-0.5$, but less than 0
(D) At least 0, but less than 0.5
(E) At least 0.5

1.23. [CAS3-S06:25] Calculate the skewness of a Pareto distribution with $\alpha = 4$ and $\theta = 1,000$.

(A) Less than 2
(B) At least 2, but less than 4
(C) At least 4, but less than 6
(D) At least 6, but less than 8
(E) At least 8

1.24. The variable $X$ follows a normal distribution with mean 15 and variance 100.

Calculate the fourth central moment of $X$.

1.25. [CAS3-F06:25] You are given the following information about the probability generating function for a discrete distribution:

i) $P'(1) = 2$
ii) $P''(1) = 6$

Calculate the variance of the distribution.

(A) Less than 1.5
(B) At least 1.5, but less than 2.5
(C) At least 2.5, but less than 3.5
(D) At least 3.5, but less than 4.5
(E) At least 4.5

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 39 -->

EXERCISES FOR LESSON 1
17

1.26. You are given the following:

- $X$ is a random variable with probability density function

$$
f(x) = \left(\frac{\alpha}{\beta}\right) \left(\frac{\beta}{x}\right)^{\alpha+1} \quad x \geq \beta, \alpha > 0, \beta > 0
$$

- $\operatorname{E}[X] = 7500$.
- $\operatorname{E}[X^2] = 75,000,000$.
- $m$ is the median of $X$.

Determine the value of $f(m)$.

(A) Less than 0.00020
(B) At least 0.00020, but less than 0.00025
(C) At least 0.00025, but less than 0.00030
(D) At least 0.00030, but less than 0.00035
(E) At least 0.00035

1.27. [4-F00:32] You are given the following for a sample of five observations from a bivariate distribution:

i)

|  x | y  |
| --- | --- |
|  1 | 4  |
|  2 | 2  |
|  4 | 3  |
|  5 | 6  |
|  6 | 4  |

ii) $\bar{x} = 3.6, \bar{y} = 3.8$.

$A$ is the covariance of the empirical distribution $F_e$ as defined by these five observations.

$B$ is the maximum possible covariance of an empirical distribution with identical marginal distributions to $F_e$.

Determine $B - A$.

(A) 0.9
(B) 1.0
(C) 1.1
(D) 1.2
(E) 1.3

1.28. [CAS3-F04:24] A pharmaceutical company must decide how many experiments to run in order to maximize its profits.

- The company will receive a grant of $1 million if one or more of its experiments is successful.
- Each experiment costs $2,900.
- Each experiment has a 2% probability of success, independent of the other experiments.
- All experiments run simultaneously.
- Fixed expenses are $500,000.
- Ignore investment income.

The company performs the number of experiments that maximizes its expected profit.

Determine the company's expected profit before it starts the experiments.

(A) 77,818
(B) 77,829
(C) 77,840
(D) 77,851
(E) 77,862

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 40 -->

1. BASIC PROBABILITY

1.29. Claim size for an insurance coverage follows a lognormal distribution with mean 1000 and median 800.

Determine the probability that a claim will be greater than 1200.

1.30. Claim sizes for Kevin follow an exponential distribution with mean 6. Claim sizes for Kira follow an exponential distribution with mean 12. Claim sizes for Kevin and Kira are independent.

Kevin and Kira submit one claim apiece.

Calculate the probability that the sum of the two claims is greater than 20.

1.31. At a train station, two train lines stop there, the A and the C. You take the first train that arrives. The probability that the A comes first is 50%.

The number of friends you meet on the train, given the train line, has the following distribution:

|  Number of friends | Probability for  |   |
| --- | --- | --- |
|   |  A train | C train  |
|  0 | 0.5 | 0.6  |
|  1 | 0.2 | 0.3  |
|  2 | 0.2 | 0.1  |
|  3 | 0.1 | 0  |

Let  $X$  be the number of friends you meet.

Which of the following intervals constitutes the range of all  $80^{\text{th}}$  percentiles of  $X$ ?

(A) [1, 1]

(B) [2, 2]

(C) [1, 2)

(D) (1, 2]

(E) [1, 2]

1.32. Losses for an insurance coverage have the following cumulative distribution function:

$F(0) = 0$

$F(1,000) = 0.2$

$F(5,000) = 0.4$

$F(10,000) = 0.9$

$F(100,000) = 1$

with linear interpolation between these values.

Calculate the hazard rate at 9,000,  $h(9,000)$ .

(A) 0.0001

(B) 0.0004

(C) 0.0005

(D) 0.0007

(E) 0.0010

## Solutions

1.1. For a uniform distribution,  $F(x) = x$  for  $0 \leq x \leq 1$ . We then calculate  $S, f$ , and then  $h = f / S$ :

$$
S (x) = 1 - F (x) = 1 - x
$$

$$
f (x) = \frac {\mathrm {d} F}{\mathrm {d} x} = 1
$$

$$
h (x) = \frac {f (x)}{S (x)} = \frac {1}{1 - x}
$$

$$
h (0.75) = \frac {1}{1 - 0.75} = \boxed{4}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 41 -->

EXERCISE SOLUTIONS FOR LESSON 1

1.2. We will use formula (1.2) for the numerator, $\mu_3$.

$$
\mu = 4 \quad \mu_2' = 2 + 4^2 = 18
$$

$$
\mu_3 = 3 - 3(18)(4) + 2(4^3) = -85
$$

$$
\sigma^3 = 2\sqrt{2}
$$

$$
\gamma_1 = \frac{-85}{2\sqrt{2}} = \boxed{-30.052}
$$

1.3. The coefficient of skewness is unaffected when multiplying observations by a positive constant or adding a constant, so divide all claims by 100 and then subtract 8, which gives us 2 claims of $-4$, 7 claims of 0, and 1 claim of 8. This has a mean of 0, which is convenient when using formula (1.2), both for calculating $\sigma^2$ and for calculating the numerator; with $\mu = 0$, the formula reduces to $\frac{\mu_2'}{\left(\mu_2'\right)^{3/2}}$.

$$
\mu_2' = \frac{2(-4)^2 + 8^2}{10} = 9.6
$$

$$
\mu_3' = \frac{2(-4)^3 + 8^3}{10} = 38.4
$$

$$
\gamma = \frac{38.4}{9.6^{1.5}} = \boxed{1.29099} \quad \text{(B)}
$$

1.4. Using the Loss Models tables, we have $\mathbf{E}[X^k] = \theta^k (\alpha + k - 1) \cdots \alpha$. So

$$
\mu = 200
$$

$$
\mu_2' = 60000 \quad \sigma^2 = 60000 - 200^2 = 20000
$$

$$
\mu_3' = 24 \cdot 10^6
$$

$$
\mu_4' = 120 \cdot 10^8
$$

$$
\mu_4 = 10^8 \left(120 - 4(24)(2) + 6(6)(2^2) - 3(2^4)\right) = 24 \cdot 10^8
$$

$$
\gamma_2 = \frac{24 \cdot 10^8}{4 \cdot 10^8} = \boxed{6}
$$

Om tje next ;cc. we will learn about scale factors. $\theta$ is a scale factor and kurtosis is scale-free, so we could have set $\theta = 1$ to simplify the calculations and would have gotten the same answer.

1.5. The distribution is symmetric, so its skewness is $\boxed{0}$. (B) If this is not obvious to you, calculate the mean, which is 300. Then note that

$$
\mu_3 = 0.05(100 - 300)^3 + 0.20(200 - 300)^3 + 0.20(400 - 300)^3 + 0.05(500 - 300)^3 = 0
$$

so the coefficient of skewness, which is $\mu_3$ divided by $\sigma^3$, is 0.

1.6. $\sigma^2 = \alpha \theta^2$

$$
\mu = \alpha \theta
$$

$$
1 = \frac{\sigma}{\mu} = \frac{1}{\sqrt{\alpha}} \Rightarrow \alpha = 1
$$

$$
\gamma_1 = \frac{\theta^3(1)(2)(3) - 3\theta^3(1)(2) + 2\theta^3(1^3)}{\left((1)(\theta^2)\right)^{3/2}} = \frac{6 - 6 + 2}{1} = \boxed{2} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 42 -->

1. BASIC PROBABILITY

1.7. Let $X$ be payments for basic services, $Y$ payments for major services, $Z$ total payments. Then $Z = X + Y$ and

$$
\operatorname {V a r} (X) = m q (1 - q) = 2 (0. 3) (0. 7) = 0. 4 2
$$

$$
\operatorname {V a r} (Y) = m q (1 - q) = 2 (0. 2) (0. 8) = 0. 3 2
$$

$$
\operatorname {V a r} (Z) = \operatorname {V a r} (X) + \operatorname {V a r} (Y) + 2 \operatorname {C o v} (X, Y)
$$

$$
0. 6 = 0. 4 2 + 0. 3 2 + 2 \operatorname {C o v} (X, Y)
$$

$$
\operatorname {C o v} (X, Y) = \boxed {- 0. 0 7} \quad (\mathbf {B})
$$

1.8. For the covariance, use $\operatorname{Cov}(X,Y) = \mathbf{E}[XY] - \mathbf{E}[X]\mathbf{E}[Y]$.

$$
\mathbf {E} [ X ] = (0. 4 5 + 0. 1 0 + 0. 0 5) (0) + (0. 2 0 + 0. 1 5) (1) + 0. 0 5 (2) = 0. 4 5
$$

$$
\mathbf {E} [ Y ] = (0. 4 5 + 0. 2 0) (0) + (0. 1 0 + 0. 1 5 + 0. 0 5) (1) + 0. 0 5 (2) = 0. 4
$$

$$
\mathbf {E} [ X Y ] = (0. 4 5 + 0. 2 0 + 0. 1 0 + 0. 0 5) (0) + (0. 1 5) (1) + 0. 0 5 (2) = 0. 2 5
$$

$$
\operatorname {C o v} (X, Y) = 0. 2 5 - (0. 4 5) (0. 4) = 0. 0 7
$$

Calculate the raw second moments, and then the variances, of $X$ and $Y$.

$$
\mathbf {E} \left[ X ^ {2} \right] = (0. 2 0 + 0. 1 5) \left(1 ^ {2}\right) + 0. 0 5 \left(2 ^ {2}\right) = 0. 5 5
$$

$$
\operatorname {V a r} (X) = 0. 5 5 - 0. 4 5 ^ {2} = 0. 3 4 7 5
$$

$$
\mathbf {E} [ Y ^ {2} ] = (0. 1 0 + 0. 1 5 + 0. 0 5) (1 ^ {2}) + 0. 0 5 (2 ^ {2}) = 0. 5
$$

$$
\operatorname {V a r} (Y) = 0. 5 - 0. 4 ^ {2} = 0. 3 4
$$

$$
\rho_ {X Y} = \frac {0 . 0 7}{\sqrt {(0 . 3 4 7 5) (0 . 3 4)}} = \boxed {0. 2 0 3 6}
$$

1.9. Ignore $Y$ and use the marginal distribution of $X$. From the given data, $p_1 = 0.32 + 0.22 + 0.12 = 0.66$ and $p_2 = 0.34$. So $\mu = \mathbf{E}[X] = 0.66(1) + 0.34(2) = 1.34$ and $\mathbf{E}[(X - \mu)^3] = 0.66(1 - 1.34)^3 + 0.34(2 - 1.34)^3 = \boxed{0.071808}$.

1.10. Skewness is dimensionless; doubling a random variable has no effect on skewness, since it multiplies the numerator and denominator by $2^{3} = 8$. So 1 is false.

Negating a random variable negates the numerator, without affecting the denominator since $\sigma$ is always positive, so 2 is true.

One would expect statement 3 to be true, since as more identical random variables get added together, the distribution becomes more and more normal (which has skewness 0). To demonstrate statement 3: in the denominator, $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) = 2\sigma_X^2$, so $\sigma_{X + Y}^3 = 2^{3/2}\sigma_X^3$. In the numerator,

$$
\mathbf {E} [ (X + Y) ^ {3} ] = \mathbf {E} [ X ^ {3} ] + 3 \mathbf {E} [ X ^ {2} ] \mathbf {E} [ Y ] + 3 \mathbf {E} [ X ] \mathbf {E} [ Y ^ {2} ] + \mathbf {E} [ Y ^ {3} ] = 2 \mathbf {E} [ X ^ {3} ]
$$

where the last equality results from the fact that $\mathbf{E}[X] = \mathbf{E}[Y] = 0$. So

$$
\operatorname {S k} (X + Y) = \frac {2 \mathbf {E} [ X ^ {3} ]}{2 ^ {3 / 2} \sigma_ {X} ^ {3}} = \frac {\operatorname {S k} (X)}{\sqrt {2}}
$$

making 3 true. (D)

1.11. From the coefficient of variation, we have

$$
\frac {\sigma}{\mu} = 2
$$

$$
\sigma = 4
$$

$$
\sigma^ {2} = 1 6
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = 1 6 + \mu^ {2} = 2 0
$$

$$
\sigma^ {3} = 6 4
$$

$$
\gamma_ {1} = \frac {1 3 6 - 3 (2 0) (2) + 2 (8)}{6 4} = \boxed {\frac {1}{2}} \quad (\mathbf {B})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 43 -->

EXERCISE SOLUTIONS FOR LESSON 1

1.12. The variance is

$$
\sigma^ {2} = \frac {(1 - 3) ^ {2} + (2 - 3) ^ {2} + (4 - 3) ^ {2} + (5 - 3) ^ {2}}{5} = 2
$$

The fourth central moment is

$$
\mu_ {4} = \frac {(1 - 3) ^ {4} + (2 - 3) ^ {4} + (4 - 3) ^ {4} + (5 - 3) ^ {4}}{5} = 6. 8
$$

Kurtosis is

$$
\gamma_ {2} = \frac {\mu_ {4}}{\sigma^ {4}} = \frac {6 . 8}{2 ^ {2}} = \boxed {1. 7} \quad (\mathbf {C})
$$

1.13. This is a Burr distribution with  $\gamma = 2$ ,  $\alpha = 2$ ,  $\theta = 1$ . According to the tables, the mode is

$$
\theta \left(\frac {\gamma - 1}{\alpha \gamma + 1}\right) ^ {1 / \gamma} = \left(\frac {1}{5}\right) ^ {1 / 2} = \boxed {0. 4 4 7 2} \quad (\mathbf {C})
$$

If you wish to do the exercise directly, differentiate the density function, or better, differentiate its log.

$$
\ln f (x) = \ln 4 x - 3 \ln (1 + x ^ {2})
$$

$$
\frac {\mathrm {d} \ln f (x)}{\mathrm {d} x} = \frac {1}{x} - \frac {6 x}{1 + x ^ {2}} = 0
$$

$$
1 + x ^ {2} - 6 x ^ {2} = 0
$$

$$
5 x ^ {2} = 1
$$

$$
x = \sqrt {0 . 2} = \boxed {0. 4 4 7 2} \quad (\mathbf {C})
$$

1.14. For a single-parameter Pareto,  $\mathbf{E}[X] = \alpha \theta / (\alpha - 1)$ , so

$$
8 = \left(\frac {\alpha}{\alpha - 1}\right) (4)
$$

$$
\alpha = 2
$$

Then  $S(6) = (4 / 6)^2 = \boxed{4 / 9}$ . (A)

1.15. The expectation of a sum is the sum of the expectations, even when the variables are not independent. (This is not true of variance, as students discovered on a similar question on the Spring 2007 exam.) So

$$
\mathbf {E} [ S _ {m} ] = \sum_ {i = 1} ^ {m} \mathbf {E} [ X _ {i} ] = m \mathbf {E} [ X _ {1} ]
$$

since all  $X_{i}$ 's are identically distributed. By the conditional mean formula, formula 1.3 on page 8,  $\mathbf{E}[X_1] = \mathbf{E}\big[\mathbf{E}[X_1\mid Q]\big] = \mathbf{E}[Q]$ , and a mean of a beta distribution is  $\frac{\partial a}{a + b} = \frac{1}{100} = 0.01$  here. We want  $m(0.01)\geq 50$ , making  $m = \boxed{5000}$ . (E)

1.16. Using the means and coefficients of variations, we have

$$
\sigma_ {A} = \sigma_ {B} = 5
$$

$$
\mathsf {V a r} (A) = \mathsf {V a r} (B) = 2 5
$$

$$
\mathbf {E} [ A ^ {2} ] = \mathbf {E} [ B ^ {2} ] = 5 ^ {2} + 2 5 = 5 0
$$

$$
\sigma_ {C} = 1 0
$$

$$
\operatorname {V a r} (C) = 1 0 0
$$

Also

$$
\operatorname {C o v} \left((A + B), (A + C)\right) = \operatorname {C o v} (A, A) + \operatorname {C o v} (A, C) + \operatorname {C o v} (B, A) + \operatorname {C o v} (\tilde {a}, C) = \operatorname {V a r} (A) + 0 + 0 + 0 = 2 5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 44 -->

1. BASIC PROBABILITY

because $A, B$, and $C$ are independent. Therefore,

$$
\begin{array}{l}
\sigma_{A + B} = \sqrt{25 + 25} = \sqrt{50} \\
\sigma_{A + C} = \sqrt{25 + 100} = \sqrt{125} \\
\rho = \frac{25}{\sqrt{(50)(125)}} = \frac{25}{25\sqrt{10}} = \boxed{\frac{1}{\sqrt{10}}} \quad (\mathbf{D})
\end{array}
$$

1.17. For the inverse exponential distribution, the mode is $\frac{\theta}{2}$, so $\theta = 20,000$. The median is $x$ such that $e^{-\theta / x} = 0.5$. Then

$$
\begin{array}{l}
\frac{-20,000}{x} = \ln 0.5 = -\ln 2 \\
x = \frac{20,000}{\ln 2} = \boxed{28,854} \quad (\mathbf{E})
\end{array}
$$

1.18. The survival function is $S(5) = \exp \left(-\int_{2}^{5} h(u) \, \mathrm{d}u\right)$, so

$$
\begin{array}{l}
1 - 0.84 = \exp \left(- \int_{2}^{5} \frac{z^{2}}{2u} \, \mathrm{d}u\right) \\
0.16 = \exp \left(- \left. \frac{z^{2}}{2} \ln u \right|_{2}^{5}\right) \\
= \exp \left(- \frac{z^{2}}{2} (\ln 5 - \ln 2)\right) \\
= \exp \left(\frac{z^{2}}{2} \ln 2/5\right) \\
= \left(\frac{2}{5}\right)^{z^{2}/2} \\
\frac{z^{2}}{2} = \frac{\ln 0.16}{\ln 0.4} = 2 \\
z = \boxed{2} \quad (\mathbf{A})
\end{array}
$$

$z$ could also be $-2$, but that was not one of the five answer choices. Fortunately for the CAS, they didn't give range choices with a range including $-2$ and not $2$, since they'd have to accept two answers then.

1.19. Using the tables, we have

$$
\begin{array}{l}
\mathbf{E}[X^{3}] = \frac{6\theta^{3}}{(3)(2)(1)} = 1 \\
\mathbf{E}[X^{2}] = \frac{2\theta^{2}}{(3)(2)} = \frac{1}{3} \\
\mathbf{E}[X] = \frac{1}{3} \\
\operatorname{Var}(X) = \frac{1}{3} - \frac{1}{9} = \frac{2}{9} \\
\gamma_{1} = \frac{1 - 3\left(\frac{1}{2}\right)\left(\frac{1}{2}\right) + 2\left(\frac{1}{3}\right)^{3}}{\left(\frac{2}{9}\right)^{3/2}} = \boxed{7.0711} \quad (\mathbf{B})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 45 -->

EXERCISE SOLUTIONS FOR LESSON 1

1.20. For the empirical distribution, each observation is treated as having probability $\frac{1}{n} = \frac{1}{5}$, so we calculate empirical first, second, and third raw moments:

$$
\mu = \frac{4 + 1 + 3 + 2 + 15}{5} = 5
$$

$$
\mu_2' = \frac{16 + 1 + 9 + 4 + 225}{5} = 51
$$

$$
\mu_3' = \frac{64 + 1 + 27 + 8 + 3375}{5} = 695
$$

$$
\mu_2 = 51 - 5^2 = 26
$$

Then the skewness is

$$
\gamma_1 = \frac{695 - 3(51)(5) + 2(5^3)}{26^{1.5}} = \boxed{1.3577} \quad \text{(E)}
$$

1.21. For the Weibull, the expected value is (using the tables)

$$
\mathbf{E}[X] = 30\Gamma(1 + 2) = 30(2) = 60
$$

However, there is a $40\%$ chance of not paying a claim, so the expected cost of a claim is less than 60 (in fact, it is 0.6(60)) making 1 false.

The survival function is $\operatorname{Pr}(X > 0)\operatorname{Pr}(X > 60 \mid X > 0)$. The first factor is $60\%$. The second factor is the survival function of a Weibull at 60, which is

$$
e^{-(x/\theta)^\tau} = e^{-(60/30)^{0.5}} = e^{-\sqrt{2}} = 0.243
$$

so the survival function of the cost is 0.6(0.243), making 2 false.

By the choices given, you already know the answer has to be (C), since that is the only choice that has 1 and 2 false, but let's discuss why. The hazard rate function of the Weibull is the quotient of the density over the survival, or

$$
h(x) = \frac{f(x)}{S(x)} = \frac{\tau(x/\theta)^\tau e^{-(x/\theta)^\tau}/x}{e^{-(x/\theta)^\tau}} = \frac{\tau(x/\theta)^\tau}{x} = \frac{(1/2)x^{-1/2}}{30^{1/2}}
$$

$$
h(60) = \frac{0.5}{\sqrt{(60)(30)}} = 0.011785
$$

The $60\%$ probability of a cost affects $f(x)$ and $S(x)$ equally. Both functions are multiplied by 0.60, since there is a 0.40 probability of 0. Thus the hazard rate we are interested in involves multiplying and dividing the Weibull hazard rate by 0.6. These two operations cancel out, leaving us with 0.011785 as the hazard rate.

Another way to see this is to look at the alternative formula for $h(x)$:

$$
h(x) = -\frac{\mathrm{d} \ln S(x)}{\mathrm{d} x}
$$

$S(x)$ is 0.6 of the Weibull survival function. When you log it, $\ln S(x)$ is the log of Weibull survival plus $\ln 0.6$. When you differentiate with respect to $x$, the constant $\ln 0.6$ drops out.

1.22.

$$
\gamma_1 = \frac{30 - 3(100 + 3^2)(3) + 2(3^3)}{100^{1.5}} = -\frac{897}{1000} = \boxed{-0.897} \quad \text{(B)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 46 -->

1. BASIC PROBABILITY

1.23. Skewness is scale-free, so instead of using $\theta = 1000$, let's use $\theta = 3$ which will avoid fractions. The three moments are then ($\gamma_{1}$ denotes skewness)

$$
\mathbf{E}[X] = \frac{3}{3} = 1
$$

$$
\mathbf{E}[X^2] = \frac{2(3^2)}{(3)(2)} = 3
$$

$$
\mathbf{E}[X^3] = \frac{3!(3^3)}{(3)(2)(1)} = 27
$$

$$
\operatorname{Var}(X) = 3 - 1^2 = 2
$$

$$
\gamma_1 = \frac{27 - 3(3)(1) + 2(1^3)}{2^{3/2}} = \boxed{7.071} \quad \text{(D)}
$$

1.24. The kurtosis of a normal distribution is 3. By definition, the kurtosis is the fourth central moment divided by the variance squared. So $\mathbf{E}[(X - \mu)^4] = 3(100^2) = \boxed{30,000}$.

1.25. Let $X$ be the random variable.

$$
P'(1) = \mathbf{E}[X] = 2
$$

$$
P''(1) = \mathbf{E}[X(X - 1)] = 6
$$

$$
\mathbf{E}[X^2] - \mathbf{E}[X] = 6
$$

$$
\mathbf{E}[X^2] = 8
$$

$$
\begin{aligned}
\operatorname{Var}(X) &amp;= \mathbf{E}[X^2] - \mathbf{E}[X]^2 \\
&amp;= 8 - 4 = \boxed{4} \quad \text{(D)}
\end{aligned}
$$

1.26. You could recognize that this is a single parameter Pareto and look it up in the tables. It isn't too hard to integrate either.

$$
F(x) = \left(\frac{\alpha}{\beta}\right)\beta^{\alpha + 1} \int_{\beta}^{x} \frac{\mathrm{d}u}{u^{\alpha + 1}} = 1 - \left(\frac{\beta}{x}\right)^{\alpha}
$$

$$
\mathbf{E}[X] = \left(\frac{\alpha}{\beta}\right)\beta^{\alpha + 1} \int_{\beta}^{\infty} \frac{\mathrm{d}x}{x^{\alpha}} = \frac{\alpha\beta}{\alpha - 1}
$$

$$
\mathbf{E}[X^2] = \left(\frac{\alpha}{\beta}\right)\beta^{\alpha + 1} \int_{\beta}^{\infty} \frac{\mathrm{d}x}{x^{\alpha - 1}} = \frac{\alpha\beta^2}{\alpha - 2}
$$

So we have

$$
\frac{\alpha\beta}{\alpha - 1} = 7500 \tag{*}
$$

$$
\frac{\alpha\beta^2}{\alpha - 2} = 75,000,000
$$

Dividing the second expression by the square of the first,

$$
\frac{(\alpha - 1)^2}{(\alpha - 2)\alpha} = \frac{4}{3}
$$

$$
3(\alpha - 1)^2 = 4\alpha(\alpha - 2)
$$

$$
3\alpha^2 - 6\alpha + 3 = 4\alpha^2 - 8\alpha
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 47 -->

EXERCISE SOLUTIONS FOR LESSON 1

$$
\alpha^ {2} - 2 \alpha - 3 = 0
$$

$$
\alpha = 3, - 1
$$

and we reject $-1$ since $\alpha > 0$. Then from $(^{*})$, $\frac{3}{2}\beta = 7500$, so $\beta = \frac{2}{3}(7500) = 5000$. The median is determined from $F(m) = 0.5$, or

$$
\left(\frac {5 0 0 0}{m}\right) ^ {3} = 0. 5
$$

$$
m = \frac {5 0 0 0}{\sqrt [ 4 ]{0 . 5}} = 6 2 9 9. 6 1
$$

$$
f (m) = \left(\frac {3}{5 0 0 0}\right) \left(\frac {5 0 0 0}{6 2 9 9 . 6 1}\right) ^ {4} = \boxed {0. 0 0 0 2 3 8 1} \quad (\mathbf {B})
$$

1.27. The empirical distribution assigns a probability of $\frac{1}{n}$ to each of $n$ observations.

The covariance is the sum of the products of the observations minus the products of the means times the probabilities, which are all $\frac{1}{n} = \frac{1}{5}$. To maximize the covariance, the $y$'s should be in the same order as the $x$'s. The sum of the products is $(1)(4) + (2)(2) + (4)(3) + (5)(6) + (6)(4) = 74$. If the $y$'s were ordered in increasing order, the sum would be $(1)(2) + (2)(3) + (4)(4) + (5)(4) + (6)(6) = 80$. We must subtract $\bar{x}\bar{y}$ from each and divide by 5, but since we're just comparing $A$ and $B$, we won't bother subtracting $\bar{x}\bar{y}$. Then $0.2(80 - 74) = \boxed{1.2}$. (D)

1.28. The probability of success for $n$ experiments is $1 - 0.98^{n}$, so the profit, ignoring fixed expenses, is

$$
1,000,000(1 - 0.98^{n}) - 2900n
$$

Differentiating this and setting it equal to 0:

$$
\begin{array}{l}
- 10^{6} (0.98^{n}) (\ln 0.98) - 2900 = 0 \\
0.98^{n} = \frac{-2900}{10^{6} \ln 0.98} \\
n = \frac{\ln \frac{-2900}{10^{6} \ln 0.98}}{\ln 0.98} = 96.0815 \\
\end{array}
$$

Thus either 96 or 97 experiments are needed. Plugging those numbers into the original expression

$$
g (n) = 1,000,000(1 - 0.98^{n}) - 2900n
$$

gets $g(96) = 577,818.4$ and $g(97) = 577,794.0$, so 96 is best, and the expected profit is $577,818.4 - 500,000 = \boxed{77,818.4}$. (A)

An alternative to calculus that is more appropriate for this discrete problem is to note that as $n$ increases, at first expected profit goes up and then it goes down. Let $X_{n}$ be the expected profit with $n$ experiments. Then

$$
X _ {n} = 10 ^ {6} (1 - 0.98 ^ {n}) - 2900n - 500,000
$$

and the incremental profit generated by experiment $\# n$ is

$$
X _ {n} - X _ {n - 1} = 10 ^ {6} \left(0.98 ^ {n - 1} - 0.98 ^ {n}\right) - 2900.
$$

We want this difference to be greater than 0, which occurs when

$$
\begin{array}{l}
10^{6} \left(0.98^{n - 1} - 0.98^{n}\right) > 2900 \\
0.98^{n - 1} (0.02) > 0.0029 \\
0.98^{n - 1} > \frac{0.0029}{0.02} = 0.145 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 48 -->

$(n-1)\ln 0.98>\ln 0.145$
$n-1<\frac{\ln 0.145}{\ln 0.98}=\frac{-1.93102}{-0.02020}=95.582$

On the last line, the inequality got reversed because we divided by $\ln 0.98$, a negative number. We conclude that the $n^{\text{th}}$ experiment increases profit only when $n<96.582$, or $n\leq 96$, the same conclusion as above.
1.29. Since the median is $800$, $e^{\mu}=800$ and $\mu=\ln 800$. Since the mean is $1000$, $e^{\mu+\sigma^{2}/2}=1000$. Therefore:

$800e^{\sigma^{2}/2}$ $=1000$
$e^{\sigma^{2}/2}$ $=1.25$
$\sigma^{2}$ $=0.4463$
$\sigma$ $=0.6680$

The probability of a claim greater than $1200$ is

$1-F(1200)=1-\Phi\Bigg{(}\frac{\ln 1200-\ln 800}{0.6680}\Bigg{)}=1-\Phi(0.61)=\boxed{0.2709}$
1.30. By the Law of Total Probability, the probability that the sum of two claims is greater than $20$ is the integral over all $x$ of the probability that the sum is greater than $20$ given that Kira’s claim is $x$ times the density of Kira’s distribution. (The problem can also be done integrating over Kevin’s distribution.) If $X$ is Kira’s claim and $Y$ is Kevin’s claim, then

$\Pr(X+Y>20)$ $=\int_{0}^{\infty}\Pr(X+Y>20\mid x)f(x)\mathrm{d}x$
$=\int_{0}^{\infty}\Pr(X+Y>20\mid x)\frac{1}{12}e^{-x/12}\mathrm{d}x$

Now, $\Pr(X+Y>20)=1$ if $X>20$ since $Y$ can’t be negative. If $X<20$, then $Y>20-X$, and the probability of that under an exponential distribution with mean $6$ is

$\Pr(Y>20-X)=e^{-(20-x)/6}$

So we split the integral up into $x\geq 20$ and $0\leq x\leq 20$.

$\Pr(X+Y>20)=\int_{20}^{\infty}\frac{1}{12}e^{-x/12}\mathrm{d}x+\int_{0}^{20}e^{-(20-x)/6}\frac{1}{12}e^{-x/12}\mathrm{d}x$

The first integral, the probability of an exponential random variable with mean $12$ being greater than $20$, is $1-F_{X}(20)=e^{-20/12}$. The second integral is

$\frac{1}{12}\int_{0}^{20}e^{-(20-x)/6}e^{-x/12}\mathrm{d}x$ $=\frac{1}{12}\int_{0}^{20}e^{-(40-x)/12}\mathrm{d}x$
$=\left.\frac{1}{12}(12)e^{-(40-x)/12}\right|_{0}^{20}$
$=e^{-20/12}-e^{-40/12}$

So the final answer is

$\Pr(X+Y>20)=e^{-20/12}+e^{-20/12}-e^{-40/12}=0.188876+0.188876-0.035674=\boxed{0.34208}$

##



<!-- page 49 -->

EXERCISE SOLUTIONS FOR LESSON 1

1.31. Since the trains are equally likely, the joint probabilities of the number of friends is 0.5 times the conditional probabilities, and adding these up gives the marginal probabilities of meeting a number of friends:

|  Number of friends | Joint probability for |   | Total probability | Cumulative probability  |
| --- | --- | --- | --- | --- |
|   |  A | C  |   |   |
|  0 | 0.25 | 0.30 | 0.55 | 0.55  |
|  1 | 0.10 | 0.15 | 0.25 | 0.80  |
|  2 | 0.10 | 0.05 | 0.15 | 0.95  |
|  3 | 0.05 | 0 | 0.05 | 1.00  |

Thus the cumulative distribution function  $F(x)$  is 0.8 for  $x \in [1,2)$ . Thus for any  $x \in [1,2]$ ,  $\operatorname{Pr}(X < x) \leq 0.8$  and  $\operatorname{Pr}(X \leq x) \geq 0.8$ , and any  $x \in [1,2]$  is an  $80^{\text{th}}$  percentile. (E)

1.32.  $F(9,000) = 0.4 + \left(\frac{9,000 - 5,000}{10,000 - 5,000}\right)(0.9 - 0.4) = 0.8$ . Then  $S(9,000) = 0.2$ . The hazard rate is  $\frac{f(x)}{S(x)}$ . The density function is the derivative of  $F$ , which at 9,000 is the slope of the line from 5,000 to 10,000, which is  $-\frac{0.9 - 0.4}{10,000 - 5,000} = 0.0001$ . The answer is

$$
h (9, 0 0 0) = \frac {f (9 , 0 0 0)}{S (9 , 0 0 0)} = \frac {0 . 0 0 0 1}{0 . 2} = \boxed {0. 0 0 0 5} \quad (\mathbf {C})
$$

![img-2.jpeg](_assets/Lesson 01 - Basic Probability/p49-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 50 -->

^{}[]
