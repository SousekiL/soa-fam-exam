<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 2 Review of Random Variables I -->



<!-- page 34 -->

# Section 2

# Review of Random Variables I

Probability, Density and Distribution Functions

This section covers preliminary topics needed for the later FAM syllabus material and Section 2.7 relates to Section 4.2.4 in the "Loss Models" book. Suggested time frame for covering this section is two hours. A brief review of some basic calculus relationships is presented first.

## 2.1 Calculus Review

Natural logarithm and exponential functions

$\ln (x) = \log (x)$ is the logarithm to the base $e$ ;

$$
\ln (e) = 1, \quad \ln (1) = 0, \quad e ^ {0} = 1,
$$

$$
\ln \left(e ^ {y}\right) = y, \quad e ^ {\ln (x)} = x, \quad \ln \left(a ^ {y}\right) = y \times \ln (a), \tag {2.1}
$$

$$
\ln (y \times z) = \ln (y) + \ln (z), \quad \ln \left(\frac {y}{z}\right) = \ln (y) - \ln (z), \quad e ^ {x} e ^ {z} = e ^ {x + z},
$$

$$
(e ^ {x}) ^ {w} = e ^ {x w}
$$

## Differentiation

For the function $f(x)$, $f'(x) = \frac{df}{dx} = \lim_{h\to 0}\frac{f(x + h) - f(x)}{h}$  (2.2)

Product rule: $\frac{d}{dx} [g(x)\times h(x)] = g'(x)\times h(x) + g(x)\times h'(x)$  (2.3)

Quotient rule: $\frac{d}{dx}\left[\frac{g(x)}{h(x)}\right] = \frac{h(x)\times g'(x) - g(x)\times h'(x)}{[h(x)]^2}$  (2.4)

Chain rule: $\frac{d}{dx} f(g(x)) = f'(g(x)) \times g'(x), \quad \frac{d}{dx} \ln [g(x)] = \frac{g'(x)}{g(x)}$

$$
\frac {d}{d x} [ g (x) ] ^ {n} = n \times [ g (x) ] ^ {n - 1} \times g ^ {\prime} (x), \quad \frac {d}{d x} a ^ {x} = a ^ {x} \times \ln (a) \tag {2.5}
$$

## Integration

$$
\int x ^ {n} d x = \frac {x ^ {n + 1}}{n + 1} + c, \quad \int a ^ {x} d x = \frac {a ^ {x}}{\ln (a)} + c, \quad \int \frac {1}{a + b x} d x = \frac {1}{b} \times \ln [ a + b x ] + c \tag {2.6}
$$

## Integration by parts

for definite integrals: $\int_{a}^{b}u(t)dv(t) = u(b)\times v(b) - u(a)\times v(a) - \int_{a}^{b}v(t)du(t)$  (2.7)

for indefinite integrals: $\int u dv = uv - \int v du$

(this is derived by integrating both sides of the product rule).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 35 -->

Section 2 Review of Random Variables I

Note that $dv(t) = v'(t) dt$ and $du(t) = u'(t) dt$.

Some additional relationships involving integration:

$$
\frac {d}{d x} \int_ {a} ^ {x} g (t) d t = g (x), \quad \frac {d}{d x} \int_ {x} ^ {b} g (t) d t = - g (x) \tag {2.8}
$$

$$
\frac {d}{d x} \int_ {h (x)} ^ {l (x)} g (t) d t = g (j (x)) \times j ^ {\prime} (x) - g (h (x)) \times h ^ {\prime} (x) \tag {2.9}
$$

$$
\int_ {0} ^ {\infty} x ^ {n} e ^ {- k x} d x = \frac {n !}{k ^ {n + 1}} \quad \text {if} \quad k > 0 \quad \text {and} \ n \text {is an integer} \geq 0 \tag {2.10}
$$

- The word "model" used in the context of a loss model, usually refers to the distribution of a loss random variable. Random variables are the basic components used in actuarial modeling. In this section we review the definitions and illustrate the variety of random variables that we will encounter in the FAM Exam material.

- A random variable is a numerical quantity that is related to the outcome of some random experiment on a probability space. For the most part, the random variables we will encounter are the numerical outcomes of some loss related event such as the dollar amount of claims in one year from an auto insurance policy, or the number of tornados that touch down in Kansas in a one year period.

## 2.2 Discrete Random Variable

- The random variable $X$ is discrete and is said to have a discrete distribution if it can take on values only from a finite or countably infinite sequence (usually the integers or some subset of the integers). As an example, consider the following two random variables related to successive tosses of a coin:

$X = 1$ if the first head occurs on an even-numbered toss, $X = 0$ if the first head occurs on an odd-numbered toss;

$Y = n$, where $n$ is the number of the toss on which the first head occurs.

Both $X$ and $Y$ are discrete random variables, where $X$ can take on only the values 0 or 1, and $Y$ can take on any positive integer value.

## Probability function of a discrete random variable

- The probability function (pf) of a discrete random variable is usually denoted $p(x)$ (or $f(x)$), and is equal to $P[X = x]$. As its name suggests, the probability function describes the probability of individual outcomes occurring.

The probability function must satisfy the following two conditions:

$$
(i) \ 0 \leq p (x) \leq 1 \quad \text{for all } x, \quad \text{and} \quad (ii) \sum_ {\text{all } x} p (x) = 1 \tag {2.11}
$$

For the random variable $X$ above, the probability function is $p(0) = \frac{2}{3}$, $p(1) = \frac{1}{3}$,

and for $Y$ it is $p(k) = \frac{1}{2^k}$ for $k = 1,2,3,\ldots$.

An event $A$ is a subset of the set of all possible outcomes of $X$, and the probability of event $A$ occurring is $P[A] = \sum_{x \in A} p(x)$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 36 -->

2.3 Continuous Random Variable

For $Y$ above, $P[Y \text{ is even}] = P[Y = 2,4,6,\ldots] = \frac{1}{2^2} + \frac{1}{2^4} + \frac{1}{2^6} + \cdots = \frac{1}{3}$,

and this is also equal to $P[X = 1]$.

Some specific discrete random variables will be considered in some detail a little later in this manual, but the following is a brief description of a few important discrete distributions.

## Discrete uniform distribution

If $N$ is an integer $\geq 1$, the discrete uniform distribution on the integers from 1 to $N$ has probability function $P[X = k] = p(k) = \frac{1}{N}$ for $k = 1, \dots, N$ and $p(k) = 0$ otherwise. The discrete uniform distribution with $N = 6$ would apply to the outcome of the toss of a fair die.

## Binomial distribution

The binomial distribution with parameters $m$ (integer $\geq 1$) and number $q$ ($0 < q < 1$) has probability function $P[X = k] = p(k) = \binom{m}{k} q^k (1 - q)^{m - k}, k = 0, 1, \ldots, m$ where $\binom{m}{k} = \frac{m!}{k! \times (m - k)!}$ is the "binomial coefficient", and $p(k) = 0$ otherwise. The binomial distribution describes the number of "successful outcomes" out of $m$ trials of a random "experiment" in which trials are mutually independent and each trial results in a successful outcome with probability $q$ or unsuccessful outcome with probability $1 - q$.

## Poisson distribution

The Poisson distribution with parameter $\lambda$ has probability function

$P[X = k] = \frac{e^{-\lambda} \lambda^k}{k!}$ for $k \geq 0$, where $k$ is an integer. The Poisson distribution is a very important distribution in actuarial applications to the modeling of the number of events occurring in a specified period of time.

## 2.3 Continuous Random Variable

A continuous random variable usually can assume numerical values from an interval of real numbers, perhaps the entire set of real numbers. As an example, the length of time between successive streetcar arrivals at a particular (in service) streetcar stop could be regarded as a continuous random variable (assuming that time measurement can be made perfectly accurate).

## Probability density function

A continuous random variable $X$ has a probability density function (pdf) denoted $f(x)$ or $f_{X}(x)$ (or sometimes denoted $p(x)$), which is a continuous function (except possibly at a finite or countably infinite number of points). For a continuous random variable, we do not describe probability at single points. We describe probability in terms of intervals. In the streetcar example, we would not define the probability that the next street car will arrive in exactly 1.23 minutes, but rather we would define a probability such as the probability that the streetcar will arrive between 1 and 1.5 minutes from now.

Probabilities related to $X$ are found by integrating the density function over an interval.

$$
P [ X \in (a, b) ] = P [ a < X < b ] \text{ is defined to be equal to } \int_{a}^{b} f (x) \, dx.
$$

A pdf $f(x)$ must satisfy (i) $f(x) \geq 0$ for all $x$ and (ii) $\int_{-\infty}^{\infty} f(x) \, dx = 1$ (2.12)

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 37 -->

Section 2 Review of Random Variables I

Often, the region of non-zero density is a finite interval, and $f(x) = 0$ outside that interval. If $f(x)$ is continuous except at a finite number of points, then probabilities are defined and calculated as if $f(x)$ was continuous everywhere (the discontinuities are ignored).

For example, suppose that $X$ has density function $f(x) = \begin{cases} 2x &amp; \text{for } 0 < x < 1 \\ 0 &amp; \text{elsewhere} \end{cases}$.

Then $f$ satisfies the requirements for a density function, since $\int_{-\infty}^{\infty} f(x) \, dx = \int_0^1 2x \, dx = 1$.

Then, for example $P[\cdot, 5 < X < 1] = \int_{0.5}^{1} 2x \, dx = x^2 \Big|_{0.5}^{1} = 0.75$. This is illustrated in the shaded area in the graph below.

![img-0.jpeg](_assets/Section 2 Review of Random Variables I/p37-i0-img-0.jpeg)

For a continuous random variable $X$,

$$
P [ a <   X <   b ] = P [ a \leq X <   b ] = P [ a <   X \leq b ] = P [ a \leq X \leq b ],
$$

so that when calculating the probability for a continuous random variable on an interval, it is irrelevant whether or not the endpoints are included. For a continuous random variable, $P[X = a] = 0$ for any point $a$; non-zero probabilities only exist over an interval, not at a single point.

Some specific continuous distributions will be considered in some detail later in this manual, but the following is a brief description of a few important continuous distributions.

## Continuous uniform distribution

- If $a$ and $b$ are real numbers with $a < b$, the continuous uniform distribution on the interval $(a, b)$ has pdf $f(x) = \frac{1}{b - a}$ for $a < x < b$, and $f(x) = 0$, otherwise.

## Exponential distribution

- If $\lambda > 0$ is a real number, then the exponential distribution with mean $\lambda$ has pdf $f(x) = \frac{e^{-\lambda x}}{\lambda}$ for $x > 0$, and $f(x) = 0$, otherwise. The exponential distribution and generalizations of it are very important in actuarial modelling.

Another very important distribution, central to probability and statistics, is the normal distribution. This distribution will be considered in some detail a little later in this section.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 38 -->

2.4 Mixed Distribution
23

# 2.4 Mixed Distribution

A random variable may have some points with non-zero **probability** mass and with a continuous pdf elsewhere. Such a distribution may be referred to as a mixed distribution, but the more general notion of mixtures of distributions will be covered later. The sum of the probabilities at the discrete points of probability plus the integral of the density function on the continuous region for $X$ must be 1. For example, suppose that $X$ has probability of 0.5 at $X = 0$, and $X$ is a continuous random variable on the interval (0,1) with density function $f(x) = x$ for $0 < x < 1$, and $X$ has no density or probability elsewhere. This satisfies the requirements for a random variable since the total probability is

$$
P[X = 0] + \int_{0}^{1} f(x) \, dx = 0.5 + \int_{0}^{1} x \, dx = 0.5 + 0.5 = 1.
$$

Then,

$$
P[0 < X < 0.5] = \int_{0}^{.5} x \, dx = 0.125,
$$

and

$$
P[0 \leq X < 0.5] = P[X = 0] + P[0 < X < 0.5] = 0.5 + 0.125 = 0.625.
$$

Notice that for this random variable $P[0 < X < 0.5] \neq P[0 \leq X < 0.5]$ because there is a probability mass at $X = 0$.

# 2.5 Cumulative Distribution, Survival and Hazard Functions

Given a random variable $X$, the cumulative distribution function of $X$ (also called the distribution function, or cdf) is $F(x) = P[X \leq x]$ (also denoted $F_{X}(x)$).

The cdf $F(x)$ is the "left-tail" probability, or the probability to the left of and including $x$.

The survival function is the complement of the distribution function,

$$
S(x) = 1 - F(x) = P[X > x]. \tag{2.13}
$$

The event $X > x$ is referred to as a "tail" or right tail of the distribution.

For any cdf $P[a < X \leq b] = F(b) - F(a)$, $\lim_{x \to \infty} F(x) = 1$, $\lim_{x \to -\infty} F(x) = 0$. \tag{2.14}

For a discrete random variable with probability function $p(x)$, $F(x) = \sum_{w \leq x} p(w)$, and

in this case $F(x)$ is a "step function" (see Example 2.1 below); it has a jump (or step increase) at each point that has non-zero probability, while remaining constant until the next jump. Note that for a discrete random variable, $F(x)$ includes the probability at the point $x$ as well as the sum of the probabilities of all the points to the left of $x$.

If $X$ has a continuous distribution with density function $f(x)$, then

$$
F(x) = P(X \leq x) = \int_{-\infty}^{x} f(t) \, dt \quad \text{and} \quad S(x) = P(X > x) = \int_{x}^{\infty} f(t) \, dt \tag{2.15}
$$

and $F(x)$ is a continuous, differentiable, non-decreasing function such that

$$
\frac{d}{dx} F(x) = F'(x) = -S'(x) = f(x).
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 39 -->

24
Section 2 Review of Random Variables I

- Also, for a continuous random variable, the hazard rate or failure rate is

$$
h(x) = \frac{f(x)}{1 - F(x)} = \frac{f(x)}{S(x)} = -\frac{d}{dx} \ln S(x). \tag{2.16}
$$

The cumulative hazard function is

$$
H(x) = \int_{0}^{x} h(t) \, dt \tag{2.17}
$$

If $X$ is continuous and $X \geq 0$, then the survival function satisfies

$$
S(0) = 1 \quad \text{and} \quad S(x) = e^{-\int_{0}^{x} h(t) \, dt} = e^{-H(x)}.
$$

If $X$ has a mixed distribution with some discrete points and some continuous regions, then $F(x)$ is continuous except at the points of non-zero probability mass, where $F(x)$ will have a jump.

The region of positive probability of a random variable is called the support of the random variable.

## 2.6 Examples of Distribution Functions

The following examples illustrate the variety of distribution functions that can arise from random variables. The support of a random variable is the set of points over which there is positive probability or density.

### Example 2.1. Finite Discrete Random Variable (finite support)

$W$ = number turning up when tossing one fair die. $W$ has probability function

$$
p_{W}(w) = P[W = w] = \frac{1}{6} \quad \text{for} \quad w = 1,2,3,4,5,6
$$

$$
F_{W}(w) = P[W \leq w] =
\begin{cases}
0 &amp; \text{if} \quad w < 1 \\
\frac{1}{6} &amp; \text{if} \quad 1 \leq w < 2 \\
\frac{2}{6} &amp; \text{if} \quad 2 \leq w < 3 \\
\frac{3}{6} &amp; \text{if} \quad 3 \leq w < 4 \\
\frac{4}{6} &amp; \text{if} \quad 4 \leq w < 5 \\
\frac{5}{6} &amp; \text{if} \quad 5 \leq w < 6 \\
1 &amp; \text{if} \quad w \geq 6
\end{cases}
$$

The graph of the cdf is a step-function that increases at each point of probability by the amount of probability at that point (all 6 points have probability $\frac{1}{6}$ in this example). Since the support of $W$ is finite (the support is the set of integers from 1 to 6), $F_{W}(w)$ reaches 1 at the largest point $W = 6$ (and stays at 1 for all $w \geq 6$).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 40 -->

2.6 Examples of Distribution Functions

![img-1.jpeg](_assets/Section 2 Review of Random Variables I/p40-i0-img-1.jpeg)

## Example 2.2. Infinite Discrete Random Variable (infinite support)

$X =$ the toss number of successive independent tosses of a fair coin on which the first head turns up.

$X$ can be any integer $\geq 1$, and the probability function of $X$ is $p_{X}(x) = \frac{1}{2^{x}}$.

The cdf is $F_{X}(x) = \sum_{k=1}^{x} \frac{1}{2^{k}} = 1 - \frac{1}{2^{x}}$ for $x = 1,2,3,\ldots$.

The graph of the cdf is a step-function that increases at each point of probability by the amount of probability at that point. Since the support of $X$ is infinite (the support is the set of integers $\geq 1$) $F_{X}(x)$ never reaches 1, but approaches 1 as a limit as $x \to \infty$. The graph of $F_{X}(x)$ is

![img-2.jpeg](_assets/Section 2 Review of Random Variables I/p40-i1-img-2.jpeg)

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 41 -->

Section 2 Review of Random Variables I

# Example 2.3.

Continuous Random Variable on a Finite Interval

$Y$  is a continuous random variable on the interval  $(0,1)$  with density function

$$
f _ {Y} (y) = \left\{ \begin{array}{l l} 3 y ^ {2} &amp; \text {f o r} \quad 0 <   y <   1 \\ 0 &amp; \text {e l s e w h e r e} \end{array} \right.. \quad \text {T h e n} \quad F _ {Y} (y) = \left\{ \begin{array}{l l} 0 &amp; \text {i f} \quad y <   0 \\ y ^ {3} &amp; \text {i f} \quad 0 \leq y <   1. \\ 1 &amp; \text {i f} \quad y \geq 1 \end{array} \right.
$$

![img-3.jpeg](_assets/Section 2 Review of Random Variables I/p41-i0-img-3.jpeg)

![img-4.jpeg](_assets/Section 2 Review of Random Variables I/p41-i1-img-4.jpeg)

# Example 2.4.

Continuous Random Variable on an Infinite Interval

$U$  is a continuous random variable on the interval  $(0,\infty)$  with density function

$$
f _ {U} (u) = \left\{ \begin{array}{l l} u e ^ {- u} &amp; \text {f o r} \quad u > 0 \\ 0 &amp; \text {f o r} \quad u \leq 0 \end{array} \right.. \quad \text {T h e n} \quad F _ {U} (u) = \left\{ \begin{array}{l l} 0 &amp; \text {f o r} \quad u \leq 0 \\ 1 - (1 + u) e ^ {- u} &amp; \text {f o r} \quad u > 0 \end{array} \right.
$$

![img-5.jpeg](_assets/Section 2 Review of Random Variables I/p41-i2-img-5.jpeg)

\odot
 ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 42 -->

2.7 The Empirical Distribution
27

## Example 2.5. Mixed Random Variable

$Z$ has a mixed distribution on the interval $[0,1)$. $Z$ has probability of 0.5 at $Z = 0$, and $Z$ has density function $f_{Z}(z) = z$ for $0 < z < 1$, and $Z$ has no density or probability elsewhere. Then,

$$
F_{Z}(z) = \begin{cases}
0 &amp; \text{if } z < 0 \\
0.5 &amp; \text{if } z = 0 \\
0.5 + \frac{1}{2} z^2 &amp; \text{if } 0 < z < 1 \\
1 &amp; \text{if } z \geq 1
\end{cases}
$$

![img-6.jpeg](_assets/Section 2 Review of Random Variables I/p42-i0-img-6.jpeg)

## 2.7 The Empirical Distribution

The empirical distribution is a discrete random variable constructed from a random sample. Suppose that the random sample consists of $n$ observations, say $x_{1}, x_{2}, \ldots, x_{n}$. If the data is from a loss distribution, then the $x_{i}$'s are loss amounts, and if the data is from a survival distribution, they are times of death or failure. Either way, knowing the exact value of each outcome is what is referred to as complete data.

The empirical distribution assigns a probability of $\frac{1}{n}$ to each $x_{j}$. There may be some repeated numerical values of the observations, so let us suppose that there are $k$ distinct numerical values that have been observed (some possibly repeated). Let us assume that these $k$ values have been ordered from smallest to largest as $y_{1} < y_{2} < \ldots < y_{k}$, with $s_{j} =$ number of observations equal to $y_{j}$ (so that $s_{1} + s_{2} + \dots + s_{k} = n$, the total number of observed values).

For instance, if we have a sample of $n = 8$ points, say $x_{1}, \ldots, x_{8}$ that are 7, 2, 4, 4, 6, 2, 1, 9, then we have $k = 6$ distinct values (in numerical order) $y_{1} = 1$, $y_{2} = 2$, $y_{3} = 4$, $y_{4} = 6$, $y_{5} = 7$, $y_{6} = 9$, with $s_{1} = 1$, $s_{2} = 2$, $s_{3} = 2$, $s_{4} = 1$, $s_{5} = 1$, $s_{6} = 1$. This empirical distribution is a 6-point discrete random variable based on the numerical values of the $y$'s, and it has all the properties of a discrete random variable.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 43 -->

Section 2 Review of Random Variables I

The empirical distribution probability function is defined to be

$$
p_n(y_j) = \frac{\text{number of } x_i\text{'s that are equal to } y_j}{n} = \frac{s_j}{n} \tag{2.18}
$$

(a probability of $\frac{1}{n}$ is assigned to each of the $n$ observations, and $s_j$ denotes the number of observations equal to $y_j$). In the example above, $p_8(1) = \frac{1}{8}$, $p_8(2) = \frac{2}{8}$, $p_8(4) = \frac{2}{8}$, $p_8(6) = \frac{1}{8}$, $p_8(7) = \frac{1}{8}$, $p_8(9) = \frac{1}{8}$.

- The empirical distribution function is the distribution function of the empirical random variable that we have just defined:

$$
F_n(t) = \frac{\text{number of } x_i\text{'s} \leq t}{n}. \tag{2.19}
$$

In the example above, $F_8(4) = \frac{5}{8}$. The subscript "8" in $F_8$ just indicates the total number of data points in the sample.

Example 2.6. A random sample of $n = 8$ values from distribution of $X$ is given: 3, 4, 8, 10, 12, 18, 22, 35

Formulate the empirical distribution function $F_8(x)$ and draw the graph of $F_{10}(x)$.

**Solution.**

There are no repeated points. $F_8(t) = \frac{\text{number of } x_i\text{'s} \leq t}{8}$.

The empirical distribution function has values

$F_8(3) = .125, F_8(4) = .25, F_8(8) = .375, \ldots, F_8(22) = .875, F_8(35) = 1.0$.

The graph of the empirical distribution function $F_8(x)$ is a step function, rising by .125 at each of the sample $x$-values. The following is the graph of the empirical distribution function.

![img-7.jpeg](_assets/Section 2 Review of Random Variables I/p43-i0-img-7.jpeg)

## 2.8 Gamma Function and Related Functions

Many of the continuous distributions described in the FAM Exam Tables make reference to the gamma function and the incomplete gamma function. The definitions of these functions are

- gamma function: $\Gamma(\alpha) = \int_0^\infty t^{\alpha - 1} e^{-t} dt$ for $\alpha > 0$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 44 -->

2.8 Gamma Function and Related Functions
29

- incomplete gamma function: $\Gamma(\alpha; x) = \frac{1}{\Gamma(\alpha)} \times \int_{0}^{x} t^{\alpha - 1} e^{-t} dt$ for $\alpha > 0, x > 0$ (2.20)

Some important points to note about these functions are the following:

- if $n$ is an integer and $n \geq 1$, then $\Gamma(n) = (n - 1)!$ (2.21)
- $\Gamma(\alpha + 1) = \alpha \times \Gamma(\alpha)$ and $\Gamma(\alpha + k) = (\alpha + k - 1) \times (\alpha + k - 2) \cdots \times \alpha \times \Gamma(\alpha)$ (2.22)

for any $\alpha > 0$ and integer $k \geq 1$.

- $\int_{0}^{\infty} x^{k} e^{-cx} dx = \frac{\Gamma(k + 1)}{c^{k + 1}}$ for $k \geq 0$ and $c > 0$ (use substitution $u = cx$) (2.23)
- $\int_{0}^{\infty} \frac{1}{x^{k}} e^{-c/x} dx = \frac{\Gamma(k - 1)}{c^{k - 1}}$ for $k > 1$ and $c > 0$ (use substitution $u = \frac{c}{x}$) (2.24)

Some of the table distributions make reference to the incomplete beta function:

$$
\beta(a, b; x) = \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \int_{0}^{x} t^{a - 1} \times (1 - t)^{b - 1} dt \quad \text{for} \quad 0 \leq x \leq 1, \quad a, b > 0 \tag{2.25}
$$

References to the gamma function have been rare and the incomplete functions have not been referred to on the released exams.

It is useful to remember the integral relationship $\int_{0}^{\infty} x^{k} e^{-cx} dx = \frac{\Gamma(k + 1)}{c^{k + 1}}$, particularly in the case in which $k$ is a non-negative integer. In that case, we get $\int_{0}^{\infty} x^{k} e^{-cx} dx = \frac{k!}{c^{k + 1}}$, which can occasionally simplify integral relationships. This relationship is embedded in the definition of the gamma distribution in the FAM Exam Table.

The pdf of the gamma distribution with parameters $\alpha$ and $\theta$ is $f(t) = \frac{t^{\alpha - 1} e^{-t / \theta}}{\theta^{\alpha} \Gamma(\alpha)}$, defined on the interval $t > 0$. This means that $\int_{0}^{\infty} \frac{t^{\alpha - 1} e^{-t / \theta}}{\theta^{\alpha} \Gamma(\alpha)} dt = 1$, which can be reformulated as $\int_{0}^{\infty} t^{\alpha - 1} e^{-t / \theta} dx = \theta^{\alpha} \times \Gamma(\alpha)$.

If we let $\theta = \frac{1}{c}$ and $k = \alpha - 1$, we get the relationship seen above,

$$
\int_{0}^{\infty} x^{k} e^{-cx} dx = \frac{\Gamma(k + 1)}{c^{k + 1}} \tag{2.26}
$$

Looking at the various continuous distributions in the FAM Exam Table gives some hints at calculating a number of integral forms. For instance, the pdf of the beta distribution with parameters $a, b, \theta = 1$ is

$$
f(x) = \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \times x^{a - 1} (1 - x)^{b - 1} \quad \text{for} \quad 0 < x < 1.
$$

Therefore, $\int_0^1 \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \times x^{a - 1} (1 - x)^b dx = 1$, from which we get

$$
\int_{0}^{1} x^{a - 1} (1 - x)^{b - 1} dx = \frac{\Gamma(a) \Gamma(b)}{\Gamma(a + b)}.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 45 -->

30
Section 2 Preliminary Review - Random Variables I

# Section 2 Problem Set

## Preliminary Review - Random Variables I

1. ☑ Let $X$ be a discrete random variable with probability function

$$
P[X = x] = \frac{2}{3^x} \quad \text{for} \quad x = 1,2,3,\ldots
$$

What is the probability that $X$ is even?

(A) $\frac{1}{4}$

(B) $\frac{2}{7}$

(C) $\frac{1}{3}$

(D) $\frac{2}{3}$

(E) $\frac{3}{4}$

2. ☑ For a certain discrete random variable on the non-negative integers, the probability function satisfies the relationships $P(0) = P(1)$ and $P(k + 1) = \frac{1}{k} \times P(k)$ for $k = 1,2,3,\ldots$

Find $P(0)$.

(A) $\ln e$

(B) $e - 1$

(C) $(e + 1)^{-1}$

(D) $e^{-1}$

(E) $(e - 1)^{-1}$

3. ☑ Let $X$ be a continuous random variable with density function

$$
f(x) = \begin{cases}
6x(1 - x) &amp; \text{for} \quad 0 < x < 1 \\
0 &amp; \text{otherwise}
\end{cases}
$$

Calculate $P[|X - \frac{1}{2}| > \frac{1}{4}]$.

(A) 0.0521

(B) 0.1563

(C) 0.3125

(D) 0.5000

(E) 0.8000

4. ☑ Let $X$ be a random variable with distribution function

$$
F(x) = \begin{cases}
0 &amp; \text{for} \quad x < 0 \\
\frac{x}{8} &amp; \text{for} \quad 0 \leq x < 1 \\
\frac{1}{4} + \frac{x}{8} &amp; \text{for} \quad 1 \leq x < 2 \\
\frac{3}{4} + \frac{x}{12} &amp; \text{for} \quad 2 \leq x < 3 \\
1 &amp; \text{for} \quad x \geq 3
\end{cases}
$$

Calculate $P[1 \leq X \leq 2]$.

(A) $\frac{1}{8}$

(B) $\frac{3}{8}$

(C) $\frac{7}{16}$

(D) $\frac{13}{24}$

(E) $\frac{19}{24}$

5. ☑ Let $X_1, X_2$ and $X_3$ be three independent continuous random variables each with density function

$$
f(x) = \begin{cases}
\sqrt{2} - x &amp; \text{for} \quad 0 < x < \sqrt{2} \\
0 &amp; \text{otherwise}
\end{cases}
$$

What is the probability that exactly 2 of the 3 random variables exceeds 1?

(A) $\frac{3}{2} - \sqrt{2}$

(B) $3 - 2\sqrt{2}$

(C) $3(\sqrt{2} - 1)(2 - \sqrt{2})^2$

(D) $\left(\frac{3}{2} - \sqrt{2}\right)^2 \left(\sqrt{2} - \frac{1}{2}\right)$

(E) $3\left(\frac{3}{2} - \sqrt{2}\right)^2 \left(\sqrt{2} - \frac{1}{2}\right)$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 46 -->

Section 2 Problem Set
31

6. ☐ Let $X_1, X_2$ and $X_3$ be three independent, identically distributed random variables each with density function $f(x) = \begin{cases} 3x^2 &amp; \text{for } 0 \leq x \leq 1 \\ 0 &amp; \text{otherwise} \end{cases}$.
Let $Y = \max\{X_1, X_2, X_3\}$. Find $P\left[Y > \frac{1}{2}\right]$.
(A) $\frac{1}{64}$
(B) $\frac{37}{64}$
(C) $\frac{343}{512}$
(D) $\frac{7}{8}$
(E) $\frac{511}{512}$

7. ☐ Let the distribution function of $X$ for $x > 0$ be $F(x) = 1 - \sum_{k=0}^{3} \frac{x^k e^{-x}}{k!}$.
What is the density function of $X$ for $x > 0$?
(A) $e^{-x}$
(B) $\frac{x^2 e^{-x}}{2}$
(C) $\frac{x^3 e^{-x}}{6}$
(D) $\frac{x^3 e^{-x}}{6} - e^{-x}$
(E) $\frac{x^3 e^{-x}}{6} + e^{-x}$

8. ☐ Let $X$ have the density function $f(x) = \frac{3x^2}{\theta^3}$ for $0 < x < \theta$, and $f(x) = 0$, otherwise.
If $P[X > 1] = \frac{7}{8}$, find the value of $\theta$.
(A) $\frac{1}{2}$
(B) $\left(\frac{7}{8}\right)^{1/3}$
(C) $\left(\frac{8}{7}\right)^{1/3}$
(D) $2^{1/3}$
(E) 2

9. ☐ A large wooden floor is laid with strips 2 inches wide and with negligible space between strips. A uniform circular disk of diameter 2.25 inches is dropped at random on the floor. What is the probability that the disk touches three of the wooden strips?
(A) $\frac{1}{\sqrt{\pi}}$
(B) $\frac{1}{\pi}$
(C) $\frac{1}{4}$
(D) $\frac{1}{8}$
(E) $\frac{1}{\pi^2}$

10. ☐ If $X$ has a continuous uniform distribution on the interval from 0 to 10, then what is $P\left[X + \frac{10}{X} > 7\right]$?
(A) $\frac{3}{10}$
(B) $\frac{31}{70}$
(C) $\frac{1}{2}$
(D) $\frac{39}{70}$
(E) $\frac{7}{10}$

11. ☐ For a loss distribution where $x \geq 2$, you are given:
i) The hazard rate function: $h(x) = \frac{z^2}{2x}$, for $x \geq 2$
ii) A value of the distribution function: $F(5) = 0.84$
Calculate $z$.
(A) 2
(B) 3
(C) 4
(D) 5
(E) 6

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 47 -->

32
Section 2 Preliminary Review - Random Variables I

# Section 2 Problem Set Solutions

1.  $P[X \text{ is even}] = P[X = 2] + P[X = 4] + P[X = 6] + \dots = \frac{2}{3} \times \left[\frac{1}{3} + \frac{1}{3^3} + \frac{1}{3^5} + \dots\right] = \frac{2}{3^3} \times \frac{1}{1 - \frac{1}{3^3}} = \frac{1}{4}$

Answer A

2.  $P(2) = P(1) = P(0),\quad P(3) = \frac{1}{2}\times P(2) = \frac{1}{2!}\times P(0),\ldots P(k) = \frac{1}{(k - 1)!}\times P(0).$

The probability function must satisfy the requirement  $\sum_{i=0}^{\infty} P(i) = 1$  so that

$$
P (0) + \sum_ {i = 1} ^ {\infty} \frac {1}{(i - 1) !} \times P (0) = P (0) (1 + e) = 1
$$

(this uses the series expansion for  $e^x$  at  $x = 1$ ). Then,  $P(0) = \frac{1}{e + 1}$ .

Answer C

3.  $P\left[\left|X - \frac{1}{2}\right| \leq \frac{1}{4}\right] = P\left[-\frac{1}{4} \leq X - \frac{1}{2} \leq \frac{1}{4}\right] = P\left[\frac{1}{4} \leq X \leq \frac{3}{4}\right] = \int_{1/4}^{3/4} 6x(1 - x) \, dx = .6875$

$$
\Rightarrow P \left[ \left| X - \frac {1}{2} \right| > \frac {1}{4} \right] = 1 - P \left[ \left| X - \frac {1}{2} \right| \leq \frac {1}{4} \right] = 0.3125.
$$

Answer C

4.  $P[1 \leq X \leq 2] = P[X \leq 2] - P[X < 1] = F(2) - \lim_{x \to 1^-} F(x) = \frac{11}{12} - \frac{1}{8} = \frac{19}{24}.$

Answer E

5.  $P[X \leq 1] = \int_0^1 (\sqrt{2} - x) \, dx = \sqrt{2} - \frac{1}{2}$ $P[X > 1] = 1 - P[X \leq 1] = \frac{3}{2} - \sqrt{2}.$

With 3 independent random variables,  $X_{1}, X_{2}$  and  $X_{3}$ , there are 3 ways in which exactly 2 of the  $X_{i}$ 's exceed 1 (either  $X_{1}, X_{2}$  or  $X_{1}, X_{3}$  or  $X_{2}, X_{3}$ ).

Each way has probability  $(P[X > 1])^2 \times P[X \leq 1] = \left(\frac{3}{2} - \sqrt{2}\right)^2 \left(\sqrt{2} - \frac{1}{2}\right)$

for a total probability of  $3 \times \left(\frac{3}{2} - \sqrt{2}\right)^2 \left(\sqrt{2} - \frac{1}{2}\right)$ .

Answer E

6.  $P\left[Y > \frac{1}{2}\right] = 1 - P\left[Y \leq \frac{1}{2}\right] = 1 - P\left[\left(X_{1} \leq \frac{1}{2}\right) \cap \left(X_{2} \leq \frac{1}{2}\right) \cap \left(X_{3} \leq \frac{1}{2}\right)\right]$

$$
= 1 - \left(P \left[ X \leq \frac {1}{2} \right]\right) ^ {3} = 1 - \left[ \int_ {0} ^ {1 / 2} 3 x ^ {2} \, dx \right] ^ {3} = 1 - \left(\frac {1}{8}\right) ^ {3} = \frac {511}{512}
$$

Answer E

7.  $f(x) = F'(x) = -\sum_{k=0}^{3} \frac{kx^{k-1}e^{-x} - x^k e^{-x}}{k!} = e^{-x} \times \sum_{k=0}^{3} \left[\frac{x^k - kx^{k-1}}{k!}\right]$ .

$$
= e ^ {- x} \times \left[ 1 + \frac {x - 1}{1} + \frac {x ^ {2} - 2 x}{2} + \frac {x ^ {3} - 3 x ^ {2}}{6} \right] = \frac {e ^ {- x} x ^ {3}}{6}
$$

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 48 -->

Section 2 Problem Set Solutions
33

8. Since $f(x) = 0$ if $x > \theta$, and since $P[X > 1] = \frac{7}{8}$, we must conclude that $\theta > 1$.

Then, $P[X > 1] = \int_{1}^{\theta} f(x) \, dx = \int_{1}^{\theta} \frac{3x^{2}}{\theta^{3}} \, dx = 1 - \frac{1}{\theta^{3}} = \frac{7}{8}$, or equivalently, $\theta = 2$.

Answer E

9. Let us focus on the left-most point $p$ on the disk. Consider two adjacent strips on the floor. Let the interval [0,2] represent the distance as we move across the left strip from left to right. If $p$ is between 0 and 1.75, then the disk lies within the two strips.

If $p$ is between 1.75 and 2, the disk will lie on 3 strips (the first two and the next one to the right). Since any point between 0 and 2 is equally likely as the left most point $p$ on the disk (i.e. uniformly distributed between 0 and 2) it follows that the probability that the disk will touch three strips is $\frac{0.25}{2} = \frac{1}{8}$.

Answer D

10. Since the density function for $X$ is $f(x) = \frac{1}{10}$ for $0 < x < 10$, we can regard $X$ as being positive. Then

$$
\begin{array}{l}
P \left[ X + \frac{10}{X} > 7 \right] = P \left[ X^{2} - 7X + 10 > 0 \right] = P \left[ (X - 5)(X - 2) > 0 \right] \\
= P[X > 5] + P[X < 2] = \frac{5}{10} + \frac{2}{10} = \frac{7}{10}
\end{array}
$$

(since $(t - 5)(t - 2) > 0$ if either both $t - 5$, $t - 2 > 0$ or both $t - 5$, $t - 2 < 0$)

Answer E

11. The survival function $S(y)$ for a random variable can be formulated in terms of the hazard rate function: $S(y) = \exp \left[ -\int_{-\infty}^{y} h(x) \, dx \right]$.

In this question, $S(5) = 1 - F(5) = 0.16 = \exp \left[ -\int_{2}^{5} \frac{z^{2}}{2x} \, dx \right] = \exp \left[ -\frac{z^{2}}{2} \ln \left( \frac{5}{2} \right) \right]$.

Taking natural log of both sides of the equation results in $-\frac{z^2}{2} \ln \left( \frac{5}{2} \right) = \ln (0.16)$, and solving for $z$ results in $z = 2$.

Answer A

![img-8.jpeg](_assets/Section 2 Review of Random Variables I/p48-i0-img-8.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 49 -->

^{}[]
