<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 4 Review of Random Variables III -->



<!-- page 68 -->

# Section 4

## Review of Random Variables III

Joint, Marginal and Conditional Distributions

The section provides review of additional topics that are needed for the later FAM syllabus material. The suggested time frame for this section is 2-3 hours.

### 4.1 Joint Distribution of Random Variables $X$ and $Y$

A joint distribution of two random variables has a probability function or probability density function $f(x,y)$ that is a function of two variables (sometimes denoted $f_{X,Y}(x,y)$). It is defined over a two-dimensional region. For joint distributions of continuous random variables $X$ and $Y$, the region of probability (the probability space) is usually a rectangle or triangle in the $x-y$ plane.

If $X$ and $Y$ are discrete random variables, then $f(x,y) = P[(X = x)\cap (Y = y)]$ is the joint probability function, and it must satisfy

(i) $0\leq f(x,y)\leq 1$ and (ii) $\sum_{\text{all } x}\sum_{\text{all } y}f(x,y) = 1.$ (4.1)

If $X$ and $Y$ are continuous random variables, then $f(x,y)$ must satisfy

(i) $f(x,y)\geq 0$ and (ii) $\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}f(x,y)\,dy\,dx = 1.$ (4.2)

It is possible to have a joint distribution in which one variable is discrete and one is continuous, or either has a mixed distribution. The joint distribution of two random variables can be extended to a joint distribution of any number of random variables.

If $A$ is a subset of two-dimensional space, then $P[(X,Y) \in A]$ is the summation (discrete case) or double integral (continuous case) of $f(x,y)$ over the region $A$.

Example 4.1. $X$ and $Y$ are discrete random variables which are jointly distributed with the following probability function $f(x,y)$ (in table form):

|  X | Y  |   |   |
| --- | --- | --- | --- |
|   |  -1 | 0 | 1  |
|  1 | $\frac{1}{18}$ | $\frac{1}{9}$ | $\frac{1}{6}$  |
|  0 | $\frac{1}{9}$ | 0 | $\frac{1}{6}$  |
|  -1 | $\frac{1}{6}$ | $\frac{1}{9}$ | $\frac{1}{9}$  |

Find (i) $P[X + Y = 1]$, (ii) $P[X = 0]$ and (iii) $P[X < Y]$.

From this table we see, for example, that

$$
P[X = 0, Y = -1] = f(0, -1) = \frac{1}{9}.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 69 -->

Section 4 Review of Random Variables III

## Solution.

(i) We identify the $(x,y)$-points for which $X + Y = 1$, and the probability is the sum of $f(x,y)$ over those points. The only $x,y$ combinations that sum to 1 are the points $(0,1)$ and $(1,0)$. Therefore, $P[X + Y = 1] = f(0,1) + f(1,0) = \frac{1}{9} + \frac{1}{6} = \frac{5}{18}$.

(ii) We identify the $(x,y)$-points for which $X = 0$. These are $(0, -1)$ and $(0,1)$ (we omit $(0,0)$ since there is no probability at that point).

$$
P[X = 0] = f(0, -1) + f(0,1) = \frac{1}{9} + \frac{1}{9} = \frac{2}{9}.
$$

(iii) The $(x,y)$-points satisfying $X < Y$ are $(-1,0), (-1,1)$ and $(0,1)$.

$$
\text{Then } P[X < Y] = f(-1,0) + f(-1,1) + f(0,1) = \frac{1}{9} + \frac{1}{18} + \frac{1}{9} = \frac{5}{18}.
$$

Example 4.2. Suppose that $f(x,y) = K(x^{2} + y^{2})$ is the density function for the joint distribution of the continuous random variables $X$ and $Y$ defined over the unit square bounded by the points $(0,0), (1,0), (1,1)$ and $(0,1)$, find $K$.

Find $P[X + Y \geq 1]$.

## Solution.

In order for $f(x, y)$ to be a properly defined joint density, the (double) integral of the density function over the region of density must be 1, so that

$$
\begin{array}{l}
1 = \int_{0}^{1} \int_{0}^{1} K(x^{2} + y^{2}) \, dy \, dx = K \times \frac{2}{3} \\
\Rightarrow K = \frac{3}{2} \Rightarrow f(x, y) = \frac{3}{2}(x^{2} + y^{2}) \text{ for } 0 \leq x \leq 1 \text{ and } 0 \leq y \leq 1.
\end{array}
$$

In order to find the probability $P[X + Y \geq 1]$, we identify the two dimensional region representing $X + Y \geq 1$. This is generally found by drawing the boundary line for the inequality, which is $x + y = 1$ (or $y = 1 - x$) in this case, and then determining which side of the line is represented in the inequality. We can see that $x + y \geq 1$ is equivalent to $y \geq 1 - x$. This is the shaded region in the graph below.

![img-0.jpeg](_assets/Section 4 Review of Random Variables III/p69-i0-img-0.jpeg)

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 70 -->

4.1 Joint Distribution of Random Variables $X$ and $Y$
55

The probability $P[X + Y \geq 1]$ is found by integrating the joint density over the two-dimensional region. It is possible to represent two-variable integrals in either order of integration. In some cases one order of integration is more convenient than the other. In this case there is not much advantage of one direction of integration over the other.

$$
\begin{array}{l}
P [ X + Y \geq 1 ] = \int_ {0} ^ {1} \int_ {1 - x} ^ {1} \frac {3}{2} \times (x ^ {2} + y ^ {2}) d y d x = \int_ {0} ^ {1} \frac {1}{2} \times \left(3 x ^ {2} y + y ^ {3} \Big | _ {y = 1 - x} ^ {y = 1}\right) d x \\
= \int_ {0} ^ {1} \frac {1}{2} \times \left[ 3 x ^ {2} + 1 - 3 x ^ {2} (1 - x) - (1 - x) ^ {3} \right] d x = \frac {3}{4}.
\end{array}
$$

Reversing the order of integration, we have $x \geq 1 - y$, so that

$$
P [ X + Y \geq 1 ] = \int_ {0} ^ {1} \int_ {1 - y} ^ {1} \frac {3}{2} \times (x ^ {2} + y ^ {2}) d x d y = \frac {3}{4}.
$$

## Expectation of a function of jointly distributed random variables

If $h(x,y)$ is a function of two variables, and $X$ and $Y$ are jointly distributed random variables, then the expected value of $h(X,Y)$ is defined to be

$$
\begin{array}{l}
E [ h (X, Y) ] = \sum_ {\text {all } x} \sum_ {\text {all } y} h (x, y) \times f (x, y) \text { in the discrete case, and} \\
E [ h (X, Y) ] = \int_ {- \infty} ^ {\infty} \int_ {- \infty} ^ {\infty} h (x, y) \times f (x, y) d y d x \text { in the continuous case.}
\end{array}
\tag {4.3}
$$

Example 4.3. $X$ and $Y$ are discrete random variables which are jointly distributed with the following probability function $f(x,y)$ (from Example 4.1):

|  Y | X  |   |   |
| --- | --- | --- | --- |
|   |  -1 | 0 | 1  |
|  1 | 1/18 | 1/9 | 1/6  |
|  0 | 1/9 | 0 | 1/6  |
|  -1 | 1/6 | 1/9 | 1/9  |

Find $E[X \times Y]$.

**Solution.**

$$
\begin{array}{l}
E [ X Y ] = \sum_ {x} \sum_ {y} x y \times f (x, y) = (- 1) (1) (\frac {1}{18}) + (- 1) (0) (\frac {1}{9}) + (- 1) (- 1) (\frac {1}{6}) \\
+ (0) (1) (\frac {1}{9}) + (0) (0) (0) + (0) (- 1) (\frac {1}{9}) + (1) (1) (\frac {1}{6}) + (1) (0) (\frac {1}{6}) + (1) (- 1) (\frac {1}{9}) = \frac {1}{6}.
\end{array}
$$

Note that the summation is taken over all pairs $(x,y)$ in the joint distribution.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 71 -->

Section 4 Review of Random Variables III

Example 4.4. Suppose that $f(x,y) = \frac{3}{2}(x^2 + y^2)$ is the density function for the joint distribution of the continuous random variables $X$ and $Y$ defined over the unit square defined on the region $0 \leq x \leq 1$ and $0 \leq y \leq 1$.

Find $E[X^2 + Y^2]$.

Solution.

$$
\begin{array}{l}
E \left[ X ^ {2} + Y ^ {2} \right] = \int_ {0} ^ {1} \int_ {0} ^ {1} \left(x ^ {2} + y ^ {2}\right) \times f (x, y) d y d x \\
= \int_ {0} ^ {1} \int_ {0} ^ {1} \left(x ^ {2} + y ^ {2}\right) \times \frac {3}{2} \times \left(x ^ {2} + y ^ {2}\right) d y d x \\
= \int_ {0} ^ {1} (1. 5 x ^ {4} + x ^ {2} +. 3) d x \\
= \frac {1 4}{1 5}. \\
\end{array}
$$

## 4.2 Marginal distribution of $X$ from a joint distribution of $X$ and $Y$

If $X$ and $Y$ have a joint distribution with joint density or probability function $f(x, y)$, then the marginal distribution of $X$ has a probability function or density function denoted $f_{X}(x)$, which is equal to

$f_{X}(x) = \sum_{\text{all } y} f(x, y)$ in the discrete case, and is equal to

$f_{X}(x) = \int_{-\infty}^{\infty}f(x,y)dy$ in the continuous case. (4.4)

The density function for the marginal distribution of $Y$ is found in a similar way, $f_{Y}(y)$ is equal to either

$$
f _ {Y} (y) = \sum_ {\text {all } x} f (x, y) \quad \text {or} \quad f _ {Y} (y) = \int_ {- \infty} ^ {\infty} f (x, y) d x.
$$

For instance, $f_{X}(1) = \sum_{\text{all } y} f(1, y)$ in the discrete case. What we are doing is "adding up" the probability for all points whose $x$-value is 1 to get the overall probability that $X$ is 1.

Marginal probability functions and marginal density functions must satisfy all the requirements of probability and density functions. A marginal probability function must sum to 1 over all points of probability and a marginal density function must integrate to 1. The marginal distribution of $X$ describes the behavior of $X$ alone without reference to $Y$ (and same for marginal of $Y$).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 72 -->

4.2 Marginal distribution of $X$ found from a joint distribution of $X$ and $Y$

Example 4.5. Find the marginal distributions of $X$ and $Y$ for the joint distribution in Example 4.1.

**Solution.**

The joint distribution was given as

| X |
| --- |
| Y | -1 | 0 | 1 |
| 1 | $\frac{1}{18}$ | $\frac{1}{9}$ | $\frac{1}{6}$ |
| 0 | $\frac{1}{9}$ | 0 | $\frac{1}{6}$ |
| -1 | $\frac{1}{6}$ | $\frac{1}{9}$ | $\frac{1}{9}$ |

To find the probability function of the marginal distribution of $X$, we first note that $X$ can be $-1, 0$ or $1$. We wish to find $f_{X}(-1) = P[X = -1]$, $f_{X}(0)$ and $f_{X}(1)$.

As noted above, to find $f_{X}(x)$ we sum over the other variable $Y$:

$$
f_{X}(-1) = \sum_{\text{all } y} f(-1, y) = f(-1, -1) + f(-1, 0) + f(-1, 1) = \frac{1}{6} + \frac{1}{9} + \frac{1}{18} = \frac{1}{3}.
$$

In a similar way we get $f_{X}(0) = \frac{1}{9} + 0 + \frac{1}{9} = \frac{2}{9}$ and $f_{X}(1) = \frac{1}{9} + \frac{1}{6} + \frac{1}{6} = \frac{4}{9}$.

In Example 4.1 we saw that $P[X = 0] = \frac{2}{9}$.

What we were finding was the marginal probability $f_{X}(0)$ that was just found here.

Note also that $\sum_{\text{all } x} f_{X}(x) = f_{X}(-1) + f_{X}(0) + f_{X}(1) = \frac{1}{3} + \frac{2}{9} + \frac{4}{9} = 1$.

This verifies that $f_{X}(x)$ satisfies the requirements of a probability function. The marginal probability function of $Y$ is found in the same way, except that we sum over $x$ (across each row in the table above).

$$
f_{Y}(-1) = \frac{1}{6} + \frac{1}{9} + \frac{1}{9} = \frac{7}{18}, \quad f_{Y}(0) = \frac{1}{9} + 0 + \frac{1}{6} = \frac{5}{18} \quad \text{and} \quad f_{Y}(1) = \frac{1}{18} + \frac{1}{9} + \frac{1}{6} = \frac{1}{3}.
$$

Example 4.6. Find the marginal distributions of $X$ and $Y$ for the joint distribution in Example 4.2.

**Solution.**

The joint density function is $f(x, y) = \frac{3}{2}(x^2 + y^2)$ for $0 \leq x \leq 1$ and $0 \leq y \leq 1$.

The density function of the marginal distribution of $X$ is found by integrating out the other variable $y$.

$$
f_{X}(x) = \int_{\text{all } y} f(x, y) \, dy = \int_{0}^{1} f(x, y) \, dy = \int_{0}^{1} \frac{3}{2}(x^2 + y^2) \, dy = \frac{3}{2}x^2 + \frac{1}{2} \quad \text{for} \quad 0 \leq x \leq 1.
$$

We can verify that this is a proper density function by checking that $\int_0^1 f_X(x) \, dx = 1$.

In a similar way, $f_{Y}(y) = \frac{3}{2}y^2 + \frac{1}{2}$ for $0 \leq y \leq 1$.

□

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 73 -->

Section 4 Review of Random Variables III

## 4.3 Independence of Random Variables $X$ and $Y$

- Random variables $X$ and $Y$ with density functions $f_{X}(x)$ and $f_{Y}(y)$ are said to be independent (or stochastically independent) if the probability space is rectangular ($a \leq x \leq b$, $c \leq y \leq d$), where the endpoints can be infinite) and if the joint density function is of the form

$$
f(x, y) = f_{X}(x) \times f_{Y}(y). \tag{4.5}
$$

If $X$ and $Y$ are independent, then for any functions $g$ and $h$,

- $E[g(X) \times h(Y)] = E[g(X)] \times E[h(Y)]$, and in particular, $E[X \times Y] = E[X] \times E[Y]$. (4.6)

For the discrete joint distribution in Example 4.1 we can see that $X$ and $Y$ are not independent, because, for instance, $f(-1, -1) = \frac{1}{6} \neq \frac{1}{3} \times \frac{7}{18} = f_X(-1) \times f_Y(-1)$. For the continuous joint distribution of Example 4.2, we see that

$f(x, y) = \frac{3}{2}(x^2 + y^2) \neq \left(\frac{3}{2}x^2 + \frac{1}{2}\right)\left(\frac{3}{2}y^2 + \frac{1}{2}\right) = f_X(x) \times f_Y(y)$, so $X$ and $Y$ are not independent.

Example 4.7. Suppose that $X$ and $Y$ are independent continuous random variables with the following density functions: $f_{X}(x) = 1$ for $0 < x < 1$ and $f_{Y}(y) = 2y$ for $0 < y < 1$. Find $P[Y < X]$.

**Solution.**

Since $X$ and $Y$ are independent, the density function of the joint distribution of $X$ and $Y$ is $f(x, y) = f_{X}(x) \times f_{Y}(y) = 2y$, and is defined on the rectangle created by the intervals for $X$ and $Y$, which, in this case, is the unit square.

$$
P[Y < X] = \int_{0}^{1} \int_{0}^{x} 2y\,dy\,dx = \frac{1}{3}
$$

## 4.4 Conditional Distribution of $Y$ Given $X = x$

- Conditional distributions are very important in the loss models and credibility material and must be understood well.

The way in which a conditional distribution is defined follows the basic definition of conditional probability, $P[A|B] = \frac{P[A \cap B]}{P[B]}$. In fact, given discrete joint distribution, this is exactly how a conditional distribution is defined. Example 4.1 described a discrete joint distribution of $X$ and $Y$, and then Example 4.5 showed how to formulate the marginal distributions of $X$ and $Y$. We will now formulate a conditional distribution. For instance, for the joint distribution of Example 4.1, suppose we wish to describe the conditional distribution of $X$ given $Y = 1$. What we are trying to describe are conditional probabilities of the form $P[X = x|Y = 1]$.

We find these conditional probabilities in the usual way that conditional probability is defined.

$$
P[X = -1 | Y = 1] = \frac{P[(X = -1) \cap (Y = 1)]}{P[Y = 1]}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 74 -->

4.4 Conditional Distribution of $Y$ Given $X = x$
59

The denominator is the marginal probability that $Y = 1$, $f_{Y}(1) = \frac{1}{3}$. The numerator is the joint probability $f(-1,1) = \frac{1}{18}$, which is found in the joint probability table. Then,

$$
P[X = -1|Y = 1] = \frac{f(-1,1)}{f_{Y}(1)} = \frac{1/18}{1/3} = \frac{1}{6}.
$$

We would denote this conditional probability

$$
f_{X|Y}(-1|Y = 1).
$$

In a similar way, we can get $f_{X|Y}(0|Y = 1) = \frac{f(0,1)}{f_{Y}(1)} = \frac{1/9}{1/3} = \frac{1}{3}$, and

$$
f_{X|Y}(1|Y = 1) = \frac{f(1,1)}{f_{Y}(1)} = \frac{1/6}{1/3} = \frac{1}{2}.
$$

This completely describes the conditional distribution of $X$ given $Y = 1$. As with any discrete distribution, probabilities must add to 1, and this is the case for this conditional distribution, since

$$
f_{X|Y}(-1|Y = 1) + f_{X|Y}(0|Y = 1) + f_{X|Y}(1|Y = 1) = \frac{1}{6} + \frac{1}{3} + \frac{1}{2} = 1.
$$

A conditional distribution satisfies all the same properties of any distribution. We can find a conditional mean, a conditional variance, etc. For instance, the conditional mean of $X$ given $Y = 1$ in the example we have just been considering is

$$
\begin{array}{l}
E[X|Y = 1] = \sum_{\text{all } x} x \times f_{X|Y}(x|Y = 1) \\
= (-1)f_{X|Y}(-1|Y = 1) + (0)f_{X|Y}(0|Y = 1) + (1)f_{X|Y}(1|Y = 1) \\
= (-1) \times \frac{1}{6} + 0 \times \frac{1}{3} + 1 \times \frac{1}{2} = \frac{1}{3}.
\end{array}
$$

We can find the second conditional moment in a similar way,

$$
E[X^2|Y = 1] = \sum_{\text{all } x} x^2 \times f_{X|Y}(x|Y = 1).
$$

Then the conditional variance would be $Var[X|Y = 1] = E[X^2|Y = 1] - (E[X|Y = 1])^2$.

The expression for conditional probability that was used above in the discrete case was

$$
f_{X|Y}(x|Y = y) = \frac{f(x,y)}{f_{Y}(y)}.
$$

This can be applied to find a conditional distribution of $Y$ given $X = x$ also, so that we define

$$
f_{Y|X}(y|X = x) = \frac{f(x,y)}{f_{X}(x)}. \tag{4.7}
$$

We also apply this same algebraic form to define the conditional density in the continuous case, with $f(x,y)$ being the joint density and $f_{X}(x)$ being the marginal density. In the continuous case, the conditional mean of $Y$ given $X = x$ would be

$$
E[Y|X = x] = \int y \times f_{Y|X}(y|X = x) \, dy \tag{4.8}
$$

where the integral is taken over the appropriate interval for the conditional distribution of $Y$ given $X = x$. The conditional density/probability is also written as $f_{Y|X}(y|x)$, or $f(y|x)$.

If $X$ and $Y$ are independent random variables, then $f_{Y|X}(y|X = x) = f_{Y}(y)$

and $f_{X|Y}(x|Y = y) = f_{X}(x)$, which indicates that the density of $Y$ does not depend on $X$ and vice-versa. The conditional density function must satisfy the usual requirement of a density function, $f_{-\infty}^{\infty} f_{Y|X}(y|x) dy = 1$. Note also that if the marginal density $f_{X}(x)$ of $X$ is known, and the conditional density of $Y$ given $X = x$, $f_{Y|X}(y|X = x)$ is also known, then the joint density of $X$ and $Y$ can be formulated as

$$
f(x,y) = f_{Y|X}(y|X = x) \times f_{X}(x). \tag{4.9}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 75 -->

60
Section 4 Review of Random Variables III

Example 4.8. Find the conditional distribution of $Y$ given $X = -1$ for the joint distribution of Example 4.1. Find the conditional expectation of $Y$ given $X = -1$.

**Solution.**

The marginal probability function for $X$ was found in Example 4.5, where it was found that $f_{X}(-1) = \frac{1}{3}$. The conditional probability function of $Y$ given $X = -1$ is

$$
f_{Y|X}(y|X = -1) = \frac{f(-1,y)}{f_{X}(-1)} = \frac{f(-1,y)}{1/3}.
$$

Then, $f_{Y|X}(-1|X = -1) = \frac{f(-1,-1)}{1/3} = \frac{1/6}{1/3} = \frac{1}{2}$, $f_{Y|X}(0|X = -1) = \frac{f(-1,0)}{1/3} = \frac{1/9}{1/3} = \frac{1}{3}$,

and $f_{Y|X}(1|X = -1) = \frac{f(-1,1)}{1/3} = \frac{1/18}{1/3} = \frac{1}{6}$.

$$
E[Y|X = -1] = \sum_{\text{all } y} y \times f_{Y|X}(y|X = -1) = (-1)\left(\frac{1}{2}\right) + (0)\left(\frac{1}{3}\right) + (1)\left(\frac{1}{6}\right) = -\frac{1}{3}.
$$

Example 4.9. Find the conditional density and conditional expectation and conditional variance of $X$ given $Y = .3$ for the joint distribution of Example 4.2.

**Solution.**

$$
f_{X|Y}(x|Y = 0.3) = \frac{f(x,.3)}{f_{Y}(.3)} = \frac{\frac{3}{3}(x^2 + 0.3^2)}{\frac{3}{2}(0.3)^2 + \frac{1}{2}} = \frac{\frac{3}{2}(x^2 + 0.09)}{0.635}
$$

The conditional expectation is

$$
E[X|Y = 0.3] = \int_{0}^{1} x \times f_{X|Y}(x|Y = 0.3) \, dx = \int_{0}^{1} x \times \frac{\frac{3}{2}(x^2 + 0.09)}{0.635} \, dx = 0.697.
$$

The conditional second moment of $X$ given $Y = 0.3$ is

$$
E[X^2|Y = 0.3] = \int_{0}^{1} x^2 \times f_{X|Y}(x|Y = 0.3) \, dx = \int_{0}^{1} x^2 \times \frac{\frac{3}{2}(x^2 + 0.09)}{0.635} \, dx = 0.543.
$$

The conditional variance is

$$
Var[X|Y = 0.3] = E[X^2|Y = 0.3] - (E[X|Y = 0.3])^2 = 0.543 - (0.697)^2 = 0.057.
$$

We can construct the joint density $f(x,y)$ from knowing the conditional density $f_{Y|X}(y|x)$ and the marginal density $f_{X}(x)$ using the relationship $f(x,y) = f(y|x) \times f_{X}(x)$. When doing this, care must be taken to ensure that proper two-dimensional region is being formulated for the joint distribution.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 76 -->

4.5 Covariance Between Random Variables $X$ and $Y$

Example 4.10. Suppose that $X$ has a continuous distribution with pdf $f_{X}(x) = 2x$ on the interval (0,1), and $f_{X}(x) = 0$ elsewhere. Suppose that $Y$ is a continuous random variable such that the conditional distribution of $Y$ given $X = x$ is uniform on the interval (0,x).

Find the mean and variance of (the marginal distribution of) $Y$.

**Solution.**

We find the unconditional (marginal) distribution of $Y$. We are given $f_{X}(x) = 2x$ for $0 < x < 1$, and $f_{Y|X}(y|X = x) = \frac{1}{x}$ for $0 < y < x$.

Then, $f(x,y) = f(y|x)\times f_X(x) = \frac{1}{x}\times 2x = 2$ for $0 < y < x < 1$.

The unconditional (marginal) distribution of $Y$ has pdf

$f_{Y}(y) = \int_{-\infty}^{\infty}f(x,y)dx = \int_{y}^{1}2dx = 2(1 - y)$ for $0 < y < 1$ (and $f_{Y}(y)$ is 0 elsewhere).

Then $E[Y] = \int_0^1 y\times 2(1 - y)dy = \frac{1}{3}$, $E[Y^2 ] = \int_0^1 y^2\times 2(1 - y)dy = \frac{1}{6}$, and

$Var[Y] = E[Y^2] - (E[Y])^2 = \frac{1}{6} -(\frac{1}{3})^2 = \frac{1}{18}.$

The idea applied in Example 4.10 is quite important in the continuous Bayesian credibility approach that will be covered later in the manual.

## 4.5 Covariance Between Random Variables $X$ and $Y$

If random variables $X$ and $Y$ are jointly distributed with joint density/probability function $f(x, y)$, the covariance between $X$ and $Y$ is

$$
\begin{array}{l}
\operatorname{Cov}[X, Y] = E[(X - E[X])(Y - E[Y])] = E[(X - \mu_X)(Y - \mu_Y)] \tag{4.10} \\
= E[XY] - E[X] \times E[Y].
\end{array}
$$

Note that $\operatorname{Cov}[X, X] = \operatorname{Var}[X]$. If $X$ and $Y$ are independent, then

$$
E[X \times Y] = E[X] \times E[Y] \text{ and } \operatorname{Cov}[X, Y] = 0. \tag{4.11}
$$

For constants $a, b, c, d, e, f$ and random variables $X, Y, Z$ and $W$,

$$
\begin{array}{l}
\operatorname{Cov}[aX + bY + c, dZ + eW + f] \tag{4.12} \\
= ad\operatorname{Cov}[X, Z] + ae\operatorname{Cov}[X, W] + bd\operatorname{Cov}[Y, Z] + be\operatorname{Cov}[Y, W]
\end{array}
$$

An important application of the covariance is in finding the variance of the sum of $X$ and $Y$. Suppose that $a$, $b$ and $c$ are constants. Then

$$
Var[aX + bY + c] = a^2Var[X] + b^2Var[Y] + 2ab\operatorname{Cov}[X, Y] \tag{4.13}
$$

If $X$ and $Y$ are independent, then $Var[X + Y] = Var[X] + Var[Y]$.

If $X_{1},X_{2},\ldots ,X_{n}$ are independent, then $Var\left[\sum_{i = 1}^{n}X_{i}\right] = \sum_{i = 1}^{n}Var[X_{i}]$. \tag{4.14}

If $X_{1},X_{2},\ldots ,X_{n}$ are independent, and if $S = \sum_{i = 1}^{n}X_{i}$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 77 -->

62
Section 4 Review of Random Variables III

## 4.6 Coefficient of correlation between random variables $X$ and $Y$

- The coefficient of correlation between random variables $X$ and $Y$ is defined to be

$$
\rho(X,Y) = \rho_{X,Y} = \frac{\operatorname{Cov}[X,Y]}{\sigma_X \sigma_Y}, \tag{4.15}
$$

where $\sigma_X$ and $\sigma_Y$ are the standard deviations of $X$ and $Y$ respectively.

Note that $-1 \leq \rho_{X,Y} \leq 1$ always.

Example 4.11. Find $\operatorname{Cov}[X,Y]$ for the jointly distributed discrete random variables in Example 4.1 above.

**Solution.**

$\operatorname{Cov}[X,Y] = E[XY] - E[X] \times E[Y]$. In Example 4.3 it was found that $E[XY] = \frac{1}{6}$.

The marginal probability function for $X$ is $P[X = 1] = \frac{1}{6} + \frac{1}{6} + \frac{1}{9} = \frac{4}{9}$,

$P[X = 0] = \frac{2}{9}$ and $P[X = -1] = \frac{1}{3}$, and the mean of the marginal distribution of $X$ is

$$
E[X] = (1)\left(\frac{4}{9}\right) + (0)\left(\frac{2}{9}\right) + (-1)\left(\frac{1}{3}\right) = \frac{1}{9}.
$$

In a similar way, the probability function of $Y$ is found to be

$$
P[Y = 1] = \frac{1}{3}, \quad P[Y = 0] = \frac{5}{18}, \quad \text{and} \quad P[Y = -1] = \frac{7}{18},
$$

with a mean of $E[Y] = -\frac{1}{18}$. Then, $\operatorname{Cov}[X,Y] = \frac{1}{6} - \left(\frac{1}{9}\right)\left(-\frac{1}{18}\right) = \frac{14}{81}$.

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 78 -->

Section 4 Problem Set
63

# Section 4 Problem Set

## Preliminary Review - Random Variables III

1. ☑ Let $X$ and $Y$ be discrete random variables with joint probability function

$$
f(x, y) = \begin{cases} \dfrac{2^{x+1-y}}{9} &amp; \text{for } x = 1, 2 \text{ and } y = 1, 2 \\ 0, &amp; \text{otherwise} \end{cases}
$$

Calculate $E[\dfrac{X}{Y}]$.

(A) $\dfrac{8}{9}$

(B) $\dfrac{5}{4}$

(C) $\dfrac{4}{3}$

(D) $\dfrac{25}{18}$

(E) $\dfrac{5}{3}$

2. ☑ Let $X$ and $Y$ be continuous random variables with joint cumulative distribution function

$$
F(x, y) = \frac{1}{250}(20xy - x^2y - xy^2)
$$

for $0 \leq x \leq 5$ and $0 \leq y \leq 5$.

Determine $P[X > 2]$.

(A) $\dfrac{3}{125}$

(B) $\dfrac{11}{50}$

(C) $\dfrac{12}{25}$

(D) $\dfrac{1}{250}(39y - 3y^2)$

E $\dfrac{1}{250}(36y - 2y^2)$

3. ☑ Let $X$ and $Y$ be discrete random variables with joint probabilities given by

|   | $X$ | 1 | 5  |
| --- | --- | --- | --- |
|   | 2 | $\theta_1 + \theta_2$ | $\theta_1 + 2\theta_2$  |
|  $Y$ | 4 | $\theta_1 + 2\theta_2$ | $\theta_1 + \theta_2$  |

Let the parameters $\theta_1$ and $\theta_2$ satisfy the usual assumption associated with a joint probability distribution and the additional constraints $-.25 \leq \theta_1 \leq .25$ and $0 \leq \theta_2 \leq .35$. If $X$ and $Y$ are independent, then $(\theta_1, \theta_2) =$

(A) $\left(0, \dfrac{1}{6}\right)$

(B) $\left(\dfrac{1}{4}, 0\right)$

(C) $\left(-\dfrac{1}{4}, \dfrac{1}{3}\right)$

(D) $\left(-\dfrac{1}{8}, \dfrac{1}{4}\right)$

(E) $\left(\dfrac{1}{16}, \dfrac{1}{8}\right)$

4. ☑ Let $X$ and $Y$ be continuous random variables with joint density function

$$
f(x, y) = \begin{cases} 2 &amp; \text{for } 0 < x < y < 1 \\ 0, &amp; \text{otherwise} \end{cases}
$$

Determine the density function of the conditional distribution of $Y$ given $X = x$, where $0 < x < 1$.

(A) $\dfrac{1}{1-x}$ for $x < y < 1$

(B) $2(1-x)$ for $x < y < 1$

(C) $2$ for $x < y < 1$

(D) $\dfrac{1}{y}$ for $x < y < 1$

(E) $\dfrac{1}{1-y}$ for $x < y < 1$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 79 -->

64
Section 4 Preliminary Review - Random Variables III

5. ☑ A wheel is spun with the numbers 1, 2 and 3 appearing with equal probability of $\frac{1}{3}$ each. If the number 1 appears, the player gets a score of 1.0; if the number 2 appears, the player gets a score of 2.0; if the number 3 appears, the player gets a score of $X$, where $X$ is a normal random variable with mean 3 and standard deviation 1. If $W$ represents the player's score on 1 spin of the wheel, then what is $P[W \leq 1.5]$?

(A) 0.13
(B) 0.33
(C) 0.36
(D) 0.40
(E) 0.64

6. ☑ Let $X$ and $Y$ be continuous random variables with joint density function

$$
f(x, y) = \begin{cases} x + y &amp; \text{for } 0 < x < 1, \; 0 < y < 1 \\ 0, &amp; \text{otherwise} \end{cases}
$$

What is the marginal density function for $X$, where nonzero?

(A) $y + \frac{1}{2}$
(B) $2x$
(C) $x$
(D) $\frac{x + x^2}{2}$
(E) $x + \frac{1}{2}$

7. ☑ Let $X$ and $Y$ be discrete random variables with joint probability function

$$
f(x, y) = \begin{cases} \frac{(x+1)(y+2)}{54} &amp; \text{for } x = 0, 1, 2; \; y = 0, 1, 2 \\ 0, &amp; \text{otherwise} \end{cases}
$$

What is $E[Y|X = 1]$?

(A) $\frac{11}{27}$
(B) 1
(C) $\frac{11}{9}$
(D) $\frac{y + 2}{9}$
(E) $\frac{y^2 + 2y}{9}$

8. ☑ Let $X$ and $Y$ be continuous random variables with joint density function

$$
f(x, y) = \begin{cases} 6x &amp; \text{for } 0 < x < y < 1 \\ 0, &amp; \text{otherwise} \end{cases}
$$

Note that $E[X] = \frac{1}{2}$ and $E[Y] = \frac{3}{4}$.

What is $Cov[X,Y]$?

(A) $\frac{1}{40}$
(B) $\frac{1}{20}$
(C) $\frac{1}{10}$
(D) $\frac{1}{5}$
(E) 1

9. ☑ The distribution of Smith’s future lifetime is $X$, an exponential random variable with mean $\alpha$, and the distribution of Brown’s future lifetime is $Y$, an exponential random variable with mean $\beta$. Smith and Brown have future lifetimes that are independent of one another.

Find the probability that Smith outlives Brown.

(A) $\frac{\alpha}{\alpha + \beta}$
(B) $\frac{\beta}{\alpha + \beta}$
(C) $\frac{\alpha - \beta}{\alpha}$
(D) $\frac{\beta - \alpha}{\beta}$
(E) $\frac{\alpha}{\beta}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 80 -->

Section 4 Problem Set
65

10. ☑ In reviewing some data on smoking ($X$, number of packages of cigarettes smoked per year), income ($Y$, in thousands per year) and health ($Z$, number of visits to the family physician per year) for a sample of males, it is found that

$E[X] = 10, Var[X] = 25, E[Y] = 50, Var[Y] = 100, E[Z] = 6, Var[Z] = 4,$

$Cov(X,Y) = -10$ and $Cov(X,Z) = 2.5$.

Dr. N.A. Ively, a young statistician, attempts to describe the variable $Z$ in terms of $X$ and $Y$ by the relation $Z = X + cY$, where $c$ is a constant to be determined. Dr. Ively’s methodology for determining $c$ is to find the value of $c$ for which $Cov(X,Z)$ remains equal to 2.5 when $Z$ is replaced by $X + cY$.

What value of $c$ does Dr. Ively find?

(A) 2.00
(B) 2.25
(C) 2.50
(D) -2.00
(E) -2.25

11. ☑ In order to simplify an actuarial analysis, Actuary A uses an aggregate distribution

$S = X_1 + \cdots + X_N$, where $N$ has a Poisson distribution with mean 10 and loss $X_i = 1.5$ for all $i$. Actuary A’s work is criticized because the actual loss distribution is given by

$Pr(Y_i = 1) = P(Y_i = 2) = 0.5$, for all $i$, where the $Y$’s are independent.

Calculate the correlation coefficient between $S$ and $S^*$.

(A) 0.75
(B) 0.80
(C) 0.85
(D) 0.90
(E) 0.95

12. ☑ Let $X$ be a continuous random variable with density function

$$
f(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}
$$

for $-\infty < x < \infty$.

Calculate $E[X|X \geq 0]$.

(A) 0
(B) $\frac{1}{\sqrt{2\pi}}$
(C) $\frac{1}{2}$
(D) $\sqrt{\frac{2}{\pi}}$
(E) 1

13. ☑ You are given:

(i) $Z_1$ and $Z_2$ are independent $N(0,1)$ random variables.
(ii) $a, b, c, d, e, f$ are constants such that not both $e$ and $f$ are 0.
(iii) $Y = a + bZ_1 + cZ_2$ and $X = d + eZ_1 + fZ_2$

Determine $E(Y|X)$.

(A) $a$
(B) $a + (b + c)(X - d)$
(C) $a + (be + cf)(X - d)$
(D) $a + \left[\frac{be + cf}{e^2 + f^2}\right]X$
(E) $a + \left[\frac{be + cf}{e^2 + f^2}\right](X - d)$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 81 -->

66
Section 4 Preliminary Review - Random Variables III

# Section 4 Problem Set Solutions

1.  $E\left[\frac{X}{Y}\right] = \sum_{x=1}^{2} \sum_{y=1}^{2} \frac{X_i}{Y_i} \times p(X_i, Y_i) = 1 \times \frac{2}{9} + \frac{1}{2} \times \frac{1}{9} + 2 \times \frac{4}{9} + 1 \times \frac{2}{9} = \frac{25}{18}$

Answer D

2.  $F_{X}(2) = P[X\leq 2] = \lim_{y\to \infty}F(2,y) = F(2,5) = \frac{130}{250} = \frac{13}{25},$

so that  $P[X > 2] = 1 - P[X \leq 2] = \frac{12}{25}$ .

Answer C

3. Since the total probability must be 1, we have  $4\theta_{1} + 6\theta_{2} = 1$ . The marginal distributions of  $X$  and  $Y$  have  $P[X = 1] = P[X = 5] = P[Y = 2] = P[Y = 4] = 2\theta_{1} + 3\theta_{2} = \frac{1}{2}$ . Then, because of independence,  $P[X = 1, Y = 2] = P[X = 1] \times P[Y = 2] = \frac{1}{4} = \theta_{1} + \theta_{2}$ . Solving the two equations in  $\theta_{1}$  and  $\theta_{2}$  ( $4\theta_{1} + 6\theta_{2} = 1$  and  $\theta_{1} + \theta_{2} = \frac{1}{4}$ ) results in  $\theta_{1} = \frac{1}{4}, \theta_{2} = 0$ .

Answer B

4. The region of joint density is the triangular region above the line  $y = x$  and below the horizontal line  $y = 1$  for  $0 < x < 1$ . The conditional density of  $y$  given  $X = x$  is

$f(y \mid X = x) = \frac{f(x,y)}{f_X(x)}$ , where  $f_{X}(x)$  is the marginal density function of  $x$ .

$f_{X}(x) = \int_{-\infty}^{\infty} f(x, y) \, dy = \int_{x}^{1} 2 \, dy = 2(1 - x)$ , so that  $f(y \mid X = x) = \frac{2}{2(1 - x)} = \frac{1}{1 - x}$ .

and the region of density for the conditional distribution of  $Y$  given  $X = x$  is  $x < y < 1$ . It is true in general that if a joint distribution is uniform (has constant density in a region) then any conditional (though not necessarily marginal) distribution will be uniform on it restricted region of probability - the conditional distribution of  $Y$  given  $X = x$  is uniform on the interval  $x < y < 1$ , with constant density  $\frac{1}{1 - x}$ .

Answer A

5. Let  $N$  denote the number that appears on the wheel, so that

$P[N = 1] = P[N = 2] = P[N = 3] = \frac{1}{3}.$

Then, conditioning over  $N$

$$
\begin{array}{l}
P [ W \leq 1. 5 ] = P [ W \leq 1. 5 | N = 1 ] \times P [ N = 1 ] + ] P [ W \leq 1. 5 | N = 2 ] \times P [ N = 2 ] \\
+ P [ W \leq 1. 5 | N = 3 ] \times P [ N = 3 ].
\end{array}
$$

If  $N = 1$  then  $W = 1$ , so that  $P[W \leq 1.5|N = 1] = 1$ , and

if  $N = 2$  then  $W = 2$ , so that  $P[W \leq 1.5|N = 2] = 0$ .

If  $N = 3$  then  $W\sim N(3,1)$  so that

$P[W\leq 1.5|N = 3] = P[\frac{W - 3}{1}\leq \frac{1.5 - 3}{1} |N = 3] = P[Z\leq -1.5] = .07$

$(Z$  has a standard normal distribution - the probability is found from the table).

Then,  $P[W \leq 1.5] = 1 \times \frac{1}{3} + 0 \times \frac{1}{3} + (.07) \times \frac{1}{3} = .357$ .

Answer C

6.  $f_{X}(x) = \int_{0}^{1} (x + y) \, dy = x + \frac{1}{2}$ .

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 82 -->

Section 4 Problem Set Solutions
67

7. $f_{X}(1) = P[X = 1] = \sum_{y = -\infty}^{\infty}f(1,y) = f(1,0) + f(1,1) + f(1,2) = \frac{1}{3}$.

Then we have conditional probabilities $P[Y = 0|X = 1] = \frac{f(1,0)}{P[X = 1]} = \frac{4/54}{1/3} = \frac{2}{9}$, and similarly, $P[Y = 1|X = 1] = \frac{1}{3}$ and $P[Y = 2|X = 1] = \frac{4}{9}$.

Then, $E[Y|X = 1] = 0 \times \frac{2}{9} + 1 \times \frac{1}{3} + 2 \times \frac{4}{9} = \frac{11}{9}$.

Answer C

8. $Cov[X,Y] = E[XY] - E[X] \times E[Y]$

The region of probability is the triangle above the line $y = x$ in the unit square $0 \leq x \leq 1$, $0 \leq y \leq 1$.

$$
\begin{array}{l}
E [ X Y ] = \int_ {0} ^ {1} \int_ {0} ^ {y} x y \times 6 x d x d y = \frac {2}{5} \\
\rightarrow \quad C o v [ X, Y ] = \frac {2}{5} - \frac {1}{3} \times \frac {3}{4} = \frac {1}{4 0}.
\end{array}
$$

Alternatively,

$$
E [ X Y ] = \int_ {0} ^ {1} \int_ {x} ^ {1} x y \times 6 x d y d x = \frac {2}{5}.
$$

![img-1.jpeg](_assets/Section 4 Review of Random Variables III/p82-i0-img-1.jpeg)
Answer A

9. $P[Y < X] = \int_0^\infty \int_y^\infty f_X(x)f_Y(y)dxdy$ (since $X$ and $Y$ are independent, the joint density function of $X$ and $Y$ is the product of the two separate density functions).

The density function of $X$ is $\frac{1}{\alpha} e^{-x / \alpha}$, and of $Y$ is $\frac{1}{\beta} e^{-x / \beta}$, so that

$$
P [ Y <   X ] = \int_ {0} ^ {\infty} \int_ {y} ^ {\infty} \frac {1}{\alpha} e ^ {- x / \alpha} \frac {1}{\beta} e ^ {- y / \beta} d x d y = \int_ {0} ^ {\infty} \frac {1}{\beta} e ^ {- y / \beta} e ^ {- y / \alpha} d y = \frac {\frac {1}{\beta}}{\frac {1}{\alpha} + \frac {1}{\beta}} = \frac {\alpha}{\alpha + \beta}.
$$

Answer A

10. $Cov(X, X + cY) = Cov(X, X) + cCov(X, Y) = Var[X] + cCov(X, Y) = 25 - 10c.$

This is set equal to $Cov(X,Z) = 2.5$, so that $25 - 10c = 2.5 \rightarrow c = 2.25$.

Answer B

11. The covariance between $S$ and $S^{*}$ is $E[SS^{*}] - E[S] \times E[S^{*}]$.

$$
\begin{array}{l}
E [ S ] = E [ N ] \times E [ X ] = (1 0) (1. 5) = 1 5, \\
E [ S ^ {*} ] = E [ N ] \times E [ Y ] = (1 0) (1. 5) = 1 5.
\end{array}
$$

We use the double expectation rule $E[S \times S^{*}] = E[E[S \times S^{*}|N]]$.

$$
\begin{array}{l}
E [ S \times S ^ {*} | N ] = E [ (X _ {1} + \dots + X _ {N}) (Y _ {1} + \dots + Y _ {N}) | N ] \\
= E [ 1. 5 N (Y _ {1} + \dots + Y _ {N}) | N ] = (1. 5 N) (N \times E [ Y ]) = 1. 5 N ^ {2} \times (1. 5) = 2. 2 5 N ^ {2}.
\end{array}
$$

Then

$$
E [ S \times S ^ {*} ] = E [ 2. 2 5 N ^ {2} ] = 2. 2 5 E [ N ^ {2} ] = 2. 2 5 (V a r [ N ] + (E [ N ]) ^ {2}) = 2. 2 5 (1 0 + 1 0 0) = 2 4 7. 5.
$$

$$
C o v [ S, S ^ {*} ] = E [ S \times S ^ {*} ] - E [ S ] \times E [ S ^ {*} ] = 2 4 7. 5 - (1 5) (1 5) = 2 2. 5.
$$

$$
\begin{array}{l}
V a r [ S ] = V a r [ 1. 5 N ] = 2. 2 5 V a r [ N ] = 2 2. 5, \\
V a r [ S ^ {*} ] = V a r [ N ] (E [ Y ]) ^ {2} + E [ N ] V a r [ Y ] = 1 0 E [ Y ^ {2} ] (\text {s i n c e N i s P o i s s o n}) \\
= (1 0) \left[ \left(1 ^ {2}\right) (. 5) + \left(2 ^ {2}\right) (. 5) \right] = 2 5.
\end{array}
$$

Then the correlation coefficient between $S$ and $S^{*}$ is $\frac{Cov[S, S^{*}]}{\sqrt{Var[S] \times Var[S^{*}]}} = \frac{22.5}{\sqrt{(22.5)(25)}} = .949$.

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 83 -->

68
Section 4 Preliminary Review - Random Variables III

12. $X$ has a $N(0,1)$ distribution, so that the density function of the conditional distribution is $f(x|X > 0) = \frac{f(x)}{P[X > 0]} = \frac{f(x)}{1/2} = 2f(x)$. The conditional expectation is

$$
\int_{0}^{\infty} x \times f(x \mid X > 0) \, dx = \int_{0}^{\infty} 2x \times \frac{1}{\sqrt{2\pi}} e^{-x^2/2} \, dx = -\left. \frac{2}{\sqrt{2\pi}} e^{-x^2/2} \right|_{x=0}^{x=\infty} = \frac{2}{\sqrt{2\pi}} = \sqrt{\frac{2}{\pi}}.
$$

Answer D

13. This problem can be solved by eliminating answers based on a careful choice of the constant values. Suppose that $f = 0$. Then $X = d + eZ_1$, or equivalently, $Z_1 = (X - d)/e$. Then, $E(Y|X) = E[a + bZ_1 + cZ_2|X] = E[a + bZ_1 + cZ_2|Z_1 = (X - d)/e] = a + b[(X - d)/e]$ (since $Z_2$ does not appear in $X$, it follows that $E[Z_2] = 0$).

The only answer consistent with this expectation is E, since with $f = 0$ Answer E becomes

$$
a + [(be)/(e^2)](X - d) = a + b[(X - d)/e].
$$

There is an alternative solution to this problem. If $U$ and $W$ are any two normal random variables with means $\mu_{U}$ and $\mu_{W}$, and variances $\sigma_{U}^{2}$ and $\sigma_{W}^{2}$ and covariance $\sigma_{UW}$, then it is true that

$$
E[Y|X = x] = \mu_{Y} + \frac{\sigma_{XY}}{\sigma_{X}^{2}} \times (x - \mu_{X}).
$$

In this example, $X$ and $Y$ are normal with $\mu_{X} = d$, $\mu_{Y} = a$, $\sigma_{X}^{2} = e^{2} + f^{2}$, and $\sigma_{XY} = \text{Cov}[a + bZ_{1} + cZ_{2}, d + eZ_{1} + fZ_{2}] = be + cf$. Then,

$$
E[Y|X] = a + \frac{be + cf}{e^{2} + f^{2}} \times (X - d).
$$

Answer E

![img-2.jpeg](_assets/Section 4 Review of Random Variables III/p83-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
