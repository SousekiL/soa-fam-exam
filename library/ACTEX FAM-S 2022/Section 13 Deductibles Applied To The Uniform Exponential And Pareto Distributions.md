<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 13 Deductibles Applied To The Uniform Exponential And Pareto Distributions -->



<!-- page 204 -->

# Section 13

## Deductibles Applied To The Uniform, Exponential And Pareto Distributions

The material in this section relates to Sections 8.2, 5.3.3 and 5.3.4 of “Loss Models”.

The suggested time for this section is 2 hours.

### The moments of $Y_L$ and $Y_P$

Suppose that $d$ is an ordinary deductible applied to a loss random variable $X$. For many of the distributions in the FAM Exam Table, we are given $E[X \wedge d]$, so it is fairly mechanical to find the expected cost per loss,

$$
E[Y_L] = E[(X - d)_+] = E[X] - E[X \wedge d]. \tag{13.1}
$$

Finding $E[Y_L^2] = E[(X - d)_+^2]$ may not be quite so straightforward, depending on the distribution of $X$. We have seen in Section 12 that

$$
E[(X - d)_+^2] = E[X^2] - E[(X \wedge d)^2] - 2d[E[X] - E[X \wedge d]], \tag{13.2}
$$

so this is a way to find $E[Y_L^2] = E[(X - d)_+^2]$.

**Note that it is not true that** $E[(X - d)_+^2] = E[X^2] - E[(X \wedge d)^2]$.

The variance of the cost per loss is

$$
Var[Y_L] = Var[(X - d)_+] = E[(X - d)_+^2] - (E[(X - d)_+])^2 = E[Y_L^2] - (E[Y_L])^2. \tag{13.3}
$$

The cost per payment random variable $Y_P$ is the conditional distribution of $Y_L$ or $X - d$ (payment amount) given that $X > d$ (given that a payment is made). We have seen that the expected value of the cost per payment (also called the mean excess loss or the mean residual lifetime) is

$$
E[Y_P] = E[X - d] \times X > d = \frac{E[(X - d)_+]}{1 - F_X(d)} = \frac{E[Y_L]}{1 - F_X(d)} = \frac{\text{Expected cost per loss}}{P(X > d)}. \tag{13.4}
$$

It is also true that the second moment of the cost per payment can be formulated in terms of the second moment of the cost per loss:

$$
E[Y_P^2] = E[(X - d)^2] \times X > d = \frac{E[(X - d)_+^2]}{1 - F_X(d)} = \frac{E[Y_L^2]}{1 - F_X(d)} \tag{13.5}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 205 -->

190 Section 13 Deductibles Applied To The Uniform, Exponential And Pareto Distributions

Rewriting these expressions, we get

$$
E[Y_L] = E[(X - d)_+] = E[X - d] \times [1 - F_X(d)] = E[Y_P] \times [1 - F_X(d)] \tag{13.6}
$$

and

$$
E[Y_L^2] = E[(X - d)_+^2] = E[(X - d)^2] \times d \times [1 - F_X(d)] = E[Y_P^2] \times [1 - F_X(d)]. \tag{13.7}
$$

These can be useful simplifying relationships (particularly the second moment relationship) for some specific loss distributions when we are trying to find the variance of the cost per loss, $Y_L$.

The loss distributions for which this is a useful approach are the uniform, exponential and Pareto.

## The Distribution of Cost Per Payment $Y_P$ for the Uniform, Exponential and Pareto Distributions

If $X$ is a loss random variable and $d$ is an ordinary deductible, we have seen in Section 12 that the pdf of $Y_P$, the cost per payment random variable is

$$
f_{Y_P}(y) = \frac{f_X(y + d)}{1 - F_X(d)} \text{ for } y > 0. \tag{13.8}
$$

We apply this to the uniform, exponential and Pareto distributions.

### Uniform Distribution on $(0,\theta)$

Suppose that $X$ has a uniform distribution on $(0,\theta)$ and an ordinary deductible $d$ is applied. The pdf of $X$ is $f_X(t) = \frac{1}{\theta}$ for $0 \leq t \leq \theta$, and the cdf is $F_X(t) = \frac{t}{\theta}$ for $0 \leq t \leq \theta$.

The mean of $X$ is $\frac{\theta}{2}$, the second moment is $\frac{\theta^2}{3}$, and the variance is $\frac{\theta^2}{12}$.

The pdf of $Y_P$, cost per payment is

$$
f_{Y_P}(y) = \frac{f_X(y + d)}{1 - F_X(d)} = \frac{1/\theta}{1 - \frac{d}{\theta}} = \frac{1}{\theta - d} \text{ for } d \leq y + d \leq \theta. \tag{13.9}
$$

The inequality $d \leq y + d \leq \theta$ is the same as $0 \leq y \leq \theta - d$.

We see that the pdf of $Y_P$ is the pdf of a uniform distribution on the interval $(0,\theta - d)$, and therefore, $Y_P$ has that distribution.

Then

$$
E[Y_P] = \frac{\theta - d}{2}, \text{ and } E[Y_P^2] = \frac{(\theta - d)^2}{3},
$$

and the variance of $Y_P$ is

$$
Var[Y_P] = \frac{(\theta - d)^2}{12}. \tag{13.10}
$$

From Equation 13.6, we get the expected cost per loss

$$
E[Y_L] = E[Y_P] \times [1 - F_X(d)] = \frac{\theta - d}{2} \times \left[1 - \frac{d}{\theta}\right] = \frac{(\theta - d)^2}{2\theta}. \tag{13.11}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 206 -->

The Distribution of Cost Per Payment $Y_P$ for the Uniform, Exponential and Pareto Distributions 191

From Equation 13.7, we get the second moment of the cost per loss,

$$
E[Y_L^2] = E[Y_P^2] \times [1 - F_X(d)] = \frac{(\theta - d)^2}{3} \times \left[1 - \frac{d}{\theta}\right] = \frac{(\theta - d)^3}{3\theta}. \tag{13.12}
$$

These relationships are also relatively easy to get directly from the definitions

$$
E[Y_L] = \int_d^\theta (t - d) \times f_X(t) \, dt = \int_d^\theta (t - d) \times \frac{1}{\theta} \, dt = \frac{(\theta - d)^2}{2\theta}
$$

and

$$
E[Y_L^2] = \int_d^\theta (t - d)^2 \times f_X(t) \, dt = \int_d^\theta (t - d)^2 \times \frac{1}{\theta} \, dt = \frac{(\theta - d)^3}{3\theta}.
$$

We would then get $Var[Y_L] = E[Y_L^2] - (E[Y_L])^2 = \frac{(\theta - d)^3}{3\theta} - \left[\frac{(\theta - d)^2}{2\theta}\right]^2$. \tag{13.13}

## Exponential distribution

Suppose that $X$ has an exponential distribution with mean $\theta$.

The pdf of $X$ is $f_X(x) = \frac{1}{\theta} e^{-x/\theta}$ for $x > 0$, and the cdf is $F_X(x) = 1 - e^{-x/\theta}$ for $x > 0$. The mean of $X$ is $\theta$, the second moment is $2\theta^2$, and the variance is $\theta^2$.

The pdf of $Y_P$, cost per payment is

$$
f_{Y_P}(y) = \frac{f_X(y + d)}{1 - F_X(d)} = \frac{\frac{1}{\theta} e^{-(y + d)/\theta}}{e^{-d/\theta}} = \frac{1}{\theta} e^{-y/\theta} \text{ for } y > 0. \tag{13.14}
$$

This is the pdf of the exponential distribution with mean $\theta$. Therefore, $Y_P$ has an exponential distribution with mean $\theta$. This is a consequence of a special property of the exponential distribution called the “lack of memory” property. For an exponential random variable $X$, the lack of memory property can be stated as

$$
P[X > y + d \mid X > d] = P[X - d > y \mid X > d] = P[X > y].
$$

The main consequence for our purposes is that the distribution of the cost per payment $Y_P = X - d \mid X > d$, is the same as the original exponential distribution of $X$, exponential with mean $\theta$.

Therefore,

$$
E[Y_P] = \theta, E[Y_P^2] = 2\theta^2, \text{ and } Var[Y_P] = \theta^2. \tag{13.15}
$$

From Equation 13.6, we get the expected cost per loss

$$
E[Y_L] = E[Y_P] \times [1 - F_X(d)] = \theta e^{-d/\theta}. \tag{13.16}
$$

From Equation 13.7, we get the second moment of the cost per loss,

$$
E[Y_L^2] = E[Y_P^2] \times [1 - F_X(d)] = 2\theta^2 e^{-d/\theta}. \tag{13.17}
$$

We then get

$$
Var[Y_L] = E[Y_L^2] - (E[Y_L])^2 = 2\theta^2 e^{-d/\theta} - \left[\theta e^{-d/\theta}\right]^2 = \theta^2 e^{-d/\theta} \times (2 - e^{-d/\theta}). \tag{13.18}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 207 -->

192 Section 13 Deductibles Applied To The Uniform, Exponential And Pareto Distributions

## Pareto distribution

Suppose that $X$ has a Pareto distribution with parameters $\alpha$ and $\theta$, and suppose that $\alpha > 1$ (if $\alpha = 1$, then $E[X] = \infty$). The pdf of $X$ is $f_{X}(x) = \frac{\alpha\theta^{\alpha}}{(x + \theta)^{\alpha + 1}}$ for $x > 0$, and the cdf is $F_{X}(x) = 1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha}$ for $x > 0$.

The mean of $X$ is $E[X] = \frac{\theta}{\alpha - 1}$, the second moment is $E\left[X^{2}\right] = \frac{2\theta^{2}}{(\alpha - 1)(\alpha - 2)}$

and the variance is $Var[X] = \frac{\alpha\theta^2}{(\alpha - 1)^2(\alpha - 2)}$. The pdf of $Y_{P}$, cost per payment is

$$
f_{Y_{P}}(y) = \frac{f_{X}(y + d)}{1 - F_{X}(d)} = \frac{\alpha\theta^{\alpha}}{(y + d + \theta)^{\alpha + 1}} / \left(\frac{\theta}{d + \theta}\right)^{\alpha} = \frac{\alpha(\theta + d)^{\alpha}}{(y + d + \theta)^{\alpha + 1}} \text{ for } y > 0. \tag{13.19}
$$

If we define $\theta' = d + \theta$, then the pdf of $Y_P$ is $f_{Y_P}(y) = \frac{\alpha(\theta')^\alpha}{(y + \theta')^{\alpha + 1}}$ for $y > 0$. (13.20)

We see that the pdf of $Y_P$ is the same as the pdf of a Pareto distribution with parameters $\alpha$ and $\theta' = d + \theta$, and therefore, $Y_P$ has that Pareto distribution.

Therefore, $E[Y_P] = \frac{d + \theta}{\alpha - 1}$ and the second moment is $E\left[Y_P^2\right] = \frac{2(d + \theta)^2}{(\alpha - 1)(\alpha - 2)}$. (13.21)

From Equation 13.6, we get the expected cost per loss

$$
E\left[Y_{L}\right] = E\left[Y_{P}\right] \times \left[1 - F_{X}(d)\right] = \left(\frac{d + \theta}{\alpha - 1}\right) \times \left(\frac{\theta}{d + \theta}\right)^{\alpha}. \tag{13.22}
$$

From Equation 13.7, we get the second moment of the cost per loss,

$$
E\left[Y_{L}^{2}\right] = E\left[Y_{P}^{2}\right] \times \left[1 - F_{X}(d)\right] = \frac{2(d + \theta)^2}{(\alpha - 1)(\alpha - 2)} \times \left(\frac{\theta}{d + \theta}\right)^{\alpha}. \tag{13.23}
$$

We would then get $Var\left[Y_{L}\right] = E\left[Y_{L}^{2}\right] - (E\left[Y_{L}\right])^{2}$.

## Single parameter Pareto distribution

Suppose that $X$ has a single parameter Pareto distribution with parameters $\alpha$ and $\theta$, and suppose that $\alpha > 1$ (if $\alpha = 1$, then $E[X] = \infty$). The pdf of $X$ is $f_{X}(x) = \frac{\alpha\theta^{\alpha}}{x^{\alpha + 1}}$ for $x > \theta$, and the cdf is $F_{X}(x) = 1 - \left(\frac{\theta}{x}\right)^{\alpha}$ for $x > \theta$.

The mean of $X$ is $E[X] = \frac{\alpha\theta}{\alpha - 1}$, the second moment is $E\left[X^{2}\right] = \frac{2\theta^{2}}{\alpha - 2}$.

We consider two cases: either $d < \theta$, or $d \geq \theta$.

### Case 1: $d \leq \theta$

Since $X$ is defined on the interval $x > \theta$, it must be true that $x > d$ (so there is really no deductible). Also, $F_{X}(d) = 0$, since no losses are below $d$. Therefore there is no conditioning that occurs, and

$$
Y_{P} = Y_{L} = X - d. \text{ Then } E\left[Y_{P}\right] = E\left[Y_{L}\right] = E[X - d] = E[X] - d = \frac{\alpha\theta}{\alpha - 1} - d \tag{13.24}
$$

and

$$
Var\left[Y_{P}\right] = Var\left[Y_{L}\right] = Var[X - d] = Var[X]. \tag{13.25}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 208 -->

The Distribution of Cost Per Payment $Y_P$
for the Uniform, Exponential and Pareto Distributions
193

# Case 2: $d > \theta$

The pdf of $Y_P$, cost per payment is

$$
f_{Y_P}(y) = \frac{f_X(y + d)}{1 - F_X(d)} = \frac{\alpha \theta^{\alpha}}{(y + d)^{\alpha + 1}} / \left(\frac{\theta}{d}\right)^{\alpha} = \frac{\alpha d^{\alpha}}{(y + d)^{\alpha + 1}} \text{ for } y > 0. \tag{13.26}
$$

This is the pdf for a (two parameter) Pareto distribution with parameters $\alpha$ and $\theta = d$, so that $Y_P$ has that distribution.

Therefore, $E[Y_P] = \frac{d}{\alpha - 1}$, and the second moment is $E[Y_P^2] = \frac{2d^2}{(\alpha - 1)(\alpha - 2)}$.

From Equation 13.6, we get the expected cost per loss

$$
E[Y_L] = E[Y_P] \times [1 - F_X(d)] = \left(\frac{d}{\alpha - 1}\right) \times \left(\frac{\theta}{d}\right)^{\alpha}. \tag{13.27}
$$

From Equation 13.7, we get the second moment of the cost per loss,

$$
E[Y_L^2] = E[Y_P^2] \times [1 - F_X(d)] = \frac{2d^2}{(\alpha - 1)(\alpha - 2)} \times \left(\frac{\theta}{d}\right)^{\alpha}. \tag{13.28}
$$

We would then get $Var[Y_L] = E[Y_L^2] - (E[Y_L])^2$.

**Example 13.1.** For the distributions in (a), (b) and (c) below for ground up loss random variable $X$, find the expected value and variance of the cost per loss $Y_L$ and the cost per payment $Y_P$.

(a) $X$ has a uniform distribution on the interval $(0,200)$, and there is an ordinary deductible of 20.

(b) $X$ has an exponential distribution with a mean of 100 and there is an ordinary deductible of 20.

(c) $X$ has a Pareto distribution with parameters $\alpha = 4$ and $\theta = 300$, and there is an ordinary deductible of 20.

## Solution.

In each case, we will find the mean and variance of $Y_P$ first.

(a) From the comments earlier in this section, we know that $Y_P$ has a uniform distribution on the interval $(0,200 - 20) = (0,180)$. Then,

$$
E[Y_P] = \frac{180}{2} = 90, \quad E[Y_P^2] = \frac{180^2}{3} = 10,800, \quad \text{and} \quad Var[Y_P] = \frac{180^2}{12} = 2700
$$

In the case of the uniform distribution we can find $E[Y_L]$ and $E[Y_L^2]$ directly.

$$
E[Y_L] = E[(X - 20)_+] = \int_{20}^{200} (x - 20) \times 0.005\,dx = 81
$$

$$
\text{and} \quad E[Y_L^2] = E[(X - 20)_+^2] = \int_{20}^{200} (x - 20)^2 \times 0.005\,dx = 9720.
$$

Then, $Var[Y_L] = 9720 - 81^2 = 3159$

We have a few other ways to find $E[Y_L]$:

(i) $E[Y_L] = E[Y_P] \times [1 - F_X(20)] = 90 \times (1 - .1) = 81$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 209 -->

194 Section 13 Deductibles Applied To The Uniform, Exponential And Pareto Distributions

(ii) $E[Y_L] = \int_{20}^{200}[1 - F_X(t)]dt = \int_{20}^{200}[1 - .005t]dt = 81$

(iii) $E[Y_L] = E[(X - 20)_+] = E[X] - E[X \wedge 20]$, where $E[X] = \frac{200}{2} = 100$ and $E[X \wedge 20] = \int_0^{20}x \times 0.005dx + 20 \times [1 - F_X(20)]) = 19$

From the comments preceding this example, we have an alternative way to find $E[Y_L^2]$. $E[Y_L^2] = E[Y_P^2] \times [1 - F_X(20)] = 10,800 \times (1 - .1) = 9720$

Actually, we also have the relationship

$$
\begin{array}{l}
E \left[ Y _ {L} ^ {2} \right] = E \left[ (X - 2 0) _ {+} ^ {2} \right] \\
= E \left[ X ^ {2} \right] - E \left[ (X \wedge 2 0) ^ {2} \right] - 2 \times 2 0 \times \left[ E [ X ] - E [ X \wedge 2 0 ] \right] \\
= \frac {2 0 0 ^ {2}}{3} - \frac {1 1 2 0}{3} - 4 0 \times [ 1 0 0 - 1 9 ] = 9 7 2 0 \\
\end{array}
$$

but this would be less convenient to apply.

Notice that once we identified that the distribution of $Y_P$ was uniform on $(0,180)$, the calculations to find $E[Y_L]$ and $E[Y_L^2]$ could be done quickly.

(b) Since $X$ is exponential with mean $100$, $Y_P$ is also exponential with mean 100 (for any deductible $d$). Then $E[Y_P] = 100$, $E[Y_P^2] = 2 \times 100^2 = 20,000$ and

$$
Var \left[ Y _ {P} \right] = 1 0 0 ^ {2} = 1 0, 0 0 0
$$

As in part (a), we can find $E[Y_L]$ directly.

$$
E \left[ Y _ {L} \right] = E \left[ (X - 2 0) _ {+} \right] = \int_ {2 0} ^ {2 0 0} (x - 2 0) \times (. 0 1 e ^ {- . 0 1 x}) d x
$$

This integral can be simplified using integration by parts, or we can apply the change of variable $z = x - 20$. Integration by parts is not difficult, but also it is not necessary.

Using the change of variable, the integral becomes

$$
\int_ {0} ^ {\infty} z \times (. 0 1 e ^ {- . 0 1 (z + 2 0)}) d z = e ^ {- . 2} \times \int_ {0} ^ {\infty} z \times (. 0 1 e ^ {- . 0 1 z}) d z = 1 0 0 e ^ {- . 2} = 8 1. 8 7.
$$

We have a few other ways to find $E[Y_L]$:

(i) $E[Y_L] = E[Y_P] \times [1 - F_X(20)] = 100 \times (e^{-20 / 100}) = 81.87$

(ii) $E[(X - 20)_+] = \int_{20}^{\infty}[1 - F_X(t)]dt = \int_{20}^{\infty}e^{-.01t}dt = 100e^{-.2} = 81.87$

(iii) $E[Y_L] = E[(X - 20)_+] = E[X] - E[X \wedge 20]$. For the exponential distribution, the FAM Exam table gives $E[X \wedge d] = \theta (1 - e^{-d / \theta})$.

Then, $E[Y_L] = 100 - 100(1 - e^{-20 / 100}) = 100e^{-.2} = 81.87$

To find $Var[Y_L]$, we first find $E[Y_L^2] = E[(X - 20)_+^2] = \int_{20}^{\infty}(x - 20)^2 (.01e^{-.01x})dx$. Again, we can apply integration by parts. We can also apply the same substitution that we used to find $E[Y_L], z = x - 20$. The integral becomes

$$
\begin{array}{l}
\int_ {0} ^ {\infty} z ^ {2} \times (. 0 1 e ^ {- . 0 1 (z + 2 0)}) d z = e ^ {-. 2} \times \int_ {0} ^ {\infty} z ^ {2} \times (. 0 1 e ^ {-. 0 1 z}) d z \\
= e ^ {-. 2} \times (2 \times 1 0 0 ^ {2}) = 2 0, 0 0 0 e ^ {-. 2} = 1 6, 3 7 4. 6 2 \\
\end{array}
$$

(the last integral is the second moment of an exponential distribution with mean 100, which is then multiplied by $e^{-.2}$).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 210 -->

The Distribution of Cost Per Payment $Y_P$ for the Uniform, Exponential and Pareto Distributions 195

An easier alternative is to use

$$
E \left[ Y _ {L} ^ {2} \right] = E \left[ Y _ {P} ^ {2} \right] \times \left[ 1 - F _ {X} (2 0) \right] = 2 0,000 \times \left(e ^ {- 2 0 / 1 0 0}\right) = 1 6,374.62.
$$

Then $Var[Y_L] = 20,000e^{-.2} - (100e^{-.2})^2 = 10,000e^{-.2} \times (2 - e^{-.2}) = 9671.4$.

(c) The pdf of $X$ is $f_{X}(x) = \frac{4 \times 300^{4}}{(x + 300)^{5}}$ for $x > 0$, the cdf of $X$ is $F_{X}(x) = 1 - \left(\frac{300}{x + 300}\right)^{4}$ for $x > 0$ and $E[X] = \frac{300}{4 - 1} = 100$

Again from the comments preceding this example, we know that if $X$ has a Pareto distribution with parameters $\alpha = 4$ and $\theta = 300$, and a deductible $d = 20$ is applied, then $Y_{P}$ has a Pareto distribution with parameters $\alpha = 4$ and $\theta' = d + \theta = 320$

Then $E[Y_P] = \frac{20 + 300}{4 - 1} = 106.67$ and $E[Y_P^2] = \frac{2 \times (20 + 300)^2}{(4 - 1)(4 - 2)} = 34,133.33$, and

$$
Var \left[ Y _ {P} \right] = 34,133.33 - 106.67^2 = 22,755.
$$

We can find $E[Y_L]$ directly from $E[Y_L] = E[(X - 20)_+] = \int_{20}^{\infty}(x - 20)\times \frac{4\times(300^4)}{(x + 300)^5} dx$. This integral is awkward (the change of variable $z = x - 20$ would help a little, but integration by parts would still be needed).

As in parts (a) and (b), we have other approaches to find $E[Y_L]$.

(i) $E[Y_L] = E[Y_P]\times [1 - F_X(20)] = 106.67\times \left(\frac{300}{20 + 300}\right)^4 = 82.4$

(ii) $E[(X - 20)_+] = \int_{20}^{\infty}[1 - F_X(t)]dt = \int_{20}^{\infty}\left(\frac{300}{t + 300}\right)^4 dt = 82.4$

(iii) $E[Y_L] = E[(X - 20)_+] = E[X] - E[X\wedge 20]$

For the Pareto distribution, the FAM Exam table gives

$$
E [ X \wedge d ] = \frac {3 0 0}{4 - 1} \times \left[ 1 - \left(\frac {3 0 0}{d + 3 0 0}\right) ^ {3} \right]. \text{ Then, } E [ Y _ {L} ] = 1 0 0 - 1 0 0 \times \left[ 1 - \left(\frac {3 0 0}{2 0 + 3 0 0}\right) ^ {3} \right] = 8 2. 4.
$$

To find $Var[Y_L]$, we first find $E[Y_L^2] = E[(X - 20)_+^2] = \int_{20}^{\infty}(x - 20)^2 \times \frac{4 \times 300^4}{(x + 300)^5} dx$. This integral is awkward. However, we know that $Y_P$ has a Pareto distribution with $\alpha = 4$ and $\theta = 320$, and we know that

$$
E \left[ Y _ {L} ^ {2} \right] = E \left[ Y _ {P} ^ {2} \right] \times \left[ 1 - F _ {X} (2 0) \right] = \frac {2 \times \left(3 2 0 ^ {2}\right)}{\left(4 - 1\right) \left(4 - 2\right)} \times \left(\frac {3 0 0}{2 0 + 3 0 0}\right) ^ {4} = 2 6,367.
$$

Then, $Var[Y_L] = 26,367 - 82.4^2 = 19,577$.

An alternative way to find $E[Y_L^2]$ is

$$
E \left[ Y _ {L} ^ {2} \right] = E \left[ (X - 2 0) _ {+} ^ {2} \right] = E \left[ X ^ {2} \right] - E \left[ (X \wedge 2 0) ^ {2} \right] - 4 0 [ E [ X ] - E [ X \wedge 2 0 ] ]
$$

but this approach gets complicated because it involves the incomplete beta function needed in the formulation of $E[(X\wedge 20)^2]$ for the Pareto distribution.

The main theme throughout this section is that there is a shortcut available for finding $E[Y_L^2]$ when there is an ordinary deductible $d$ if $X$ has an exponential or Pareto distribution. The shortcut is to use the relationship $E[Y_L^2] = E[Y_P^2] \times [1 - F_X(d)]$. The shortcut also involves recognizing that $Y_P$ is exponential with mean $\theta$ if $X$ is exponential with mean $\theta$, and $Y_P$ is Pareto with parameters $\alpha$ and $\theta' = d + \theta$ is $X$ is Pareto with parameters $\alpha$ and $\theta$.

The shortcut also applies to the uniform distribution on $[0, \theta]$, but because the uniform distribution is so simple, the shortcut is not really necessary.

The shortcut also applies to finding $E[Y_L] = E[Y_P] \times [1 - F_X(d)]$, but we can use

$$
E \left[ Y _ {L} \right] = E [ X ] - E [ X \wedge d ] \text{ fairly easily, because } E [ X \wedge d ] \text{ is given in the FAM Exam table.}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 211 -->

196 Section 13 Deductibles Applied To The Uniform, Exponential And Pareto Distributions

## Extreme Value Distributions

Given a random sample of observations from a distribution, the maximum value in the sample is called the largest order statistic of the sample (or $n$-th order statistic if the sample size is $n$). The distribution of the largest order statistic depends on the underlying distribution from which the sample is drawn, but it tends to be a heavy tailed distribution. A theorem of probability shows that as the sample size increases, the distribution of the largest order statistic approaches one of three possible distributions. One of these three is the *inverse Weibull* (also called Frechet), which justifies its use as a model for a heavy-tailed distribution.

- If $X$ is a loss distribution and a deductible of $d$ is applied, the cost per payment random variable $Y_P$ is also called the excess loss distribution, the conditional distribution of $X - d$ given that $X > d$. It can be shown that for many loss distributions, the excess loss random variable converges to one of three distributions as the deductible (truncation point) increases. One of these three distributions is the exponential, which is the limit if the original distribution is light tailed. Another of these limiting distributions is the Pareto. Note the following, which was seen earlier in this section:

- if $X$ has an exponential distribution with mean $\theta$, then the excess loss distribution based on deductible $d$ is also exponential with mean $\theta$, for any $d$.
- if $X$ has a Pareto distribution with parameters $\alpha$ and $\theta$, then the excess loss distribution based on deductible $d$ is also Pareto, but with parameters $\alpha$ and $d + \theta$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 212 -->

Section 13 Problem Set
197

# Section 13 Problem Set

## Deductibles Applied To The Uniform, Exponential And Pareto Distributions

1.  $\star X$  has a uniform distribution on  $(0,\theta)$ .

(a) Find the ordinary deductible  $d$  so that  $E[Y_P] = \frac{1}{2} \times E[X]$ .
(b) Find the ordinary deductible  $d$  so that  $Var[Y_P] = \frac{1}{2} \times Var[X]$ .
(c) Find the ordinary deductible  $d$  so that  $E[Y_L] = \frac{1}{2} \times E[X]$ .

2.  $\star$  Ground up losses are modeled according to an exponential distributions with a mean of 100.

An insurer considers the following two policies.

Policy 1 has no limit but has a deductible of 20.

Policy 2 has no limit but has a deductible of 50.

For each of the two policies the insurer calculates the coefficient of variation for the cost per payment, say  $c_{1}$  (coefficient of variation for Policy 1) and  $c_{2}$ .

By what percentage of  $c_{2}$  is  $c_{2}$  below  $c_{1}$ ?

(A)  $40\%$

(B)  $30\%$

(C)  $0\%$

(D)  $-30\%$

(E) -40

3.  $\star$  Auto liability losses for a group of insureds (Group R) follow a Pareto distribution with  $\alpha = 2$  and  $\theta = 2000$ . Losses from a second group (Group S) follow a Pareto distribution with  $\alpha = 2$  and  $\theta = 3000$ . Group R has an ordinary deductible of 500, Group S has a franchise deductible of 200. Calculate the amount that the expected cost per payment for Group S exceeds that for Group R.

(A) Less than 350
(B) At least 350, but less than 650
(C) At least 650, but less than 950
(D) At least 950, but less than 1,250
(E) At least 1,250

4.  $\star$  Claim sizes this year are described by a 2-parameter Pareto distribution with parameters  $\theta = 1,500$  and  $\alpha = 4$ . What is the expected claim size per loss next year after  $20\%$  inflation and the introduction of a $100 deductible?

(A) Less than 480
(B) At least 480, but less than 500
(C) At least 500, but less than 520
(D) At least 520, but less than 540
(E) At least 540

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 213 -->

Section 13 Deductibles Applied To The Uniform, Exponential And Pareto Distributions

5.  $X$  has a single parameter Pareto distribution with  $\alpha = 4$  and  $\theta = 100$ . An ordinary deductible of 120 is applied to  $X$ . Find the expected value and the variance of the cost per loss.

6. A loss  $X$  follows a 2-parameter Pareto distribution with  $\alpha = 2$  and unspecified parameter  $\theta$ . You are given:  $E[X - 100|X > 100] = \frac{5}{3} \times E[X - 50|X > 50]$ . Calculate  $E[X - 150|X > 150]$ .

(A) 150

(B) 175

(C) 200

(D) 225

(E) 250

7. The loss random variable  $X$  follows a two-parameter Pareto distribution with  $\theta = 50$  and  $\alpha = 3$ . Calculate mean excess loss based on an ordinary deductible of 20.

(A) 5

(B) 15

(C) 25

(D) 35

(E) 45

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 214 -->

Section 13 Problem Set Solutions
199

# Section 13 Problem Set Solutions

1.  $E[X] = \frac{\theta}{2}$  and  $Var[X] = \frac{\theta^2}{12}$ .

$$
E [ Y _ {P} ] = \frac {\theta - d}{2} \text { and } V a r [ Y _ {P} ] = \frac {(\theta - d) ^ {2}}{1 2}.
$$

$$
E \left[ Y _ {L} \right] = \frac {(\theta - d) ^ {2}}{2 \theta}.
$$

(a) If  $E[Y_P] = \frac{1}{2} E[X]$ , then  $\frac{\theta - d}{2} = \frac{1}{2} \times \frac{\theta}{2}$ , so that  $\theta - d = \frac{\theta}{2}$ , and then  $d = \frac{\theta}{2}$ .
(b)  $Var[Y_P] = \frac{1}{2} Var[X]$ , then  $\frac{(\theta - d)^2}{12} = \frac{1}{2} \times \frac{\theta^2}{12}$ , so that  $(\theta - d)^2 = \frac{\theta^2}{2}$ , and then  $d = \theta (1 - \frac{1}{\sqrt{2}}) = .292893\theta$ .
(c) If  $E[Y_L] = \frac{1}{2} E[X]$ , then  $\frac{(\theta - d)^2}{2\theta} = \frac{1}{2} \times \frac{\theta}{2}$ , so that  $(\theta - d)^2 = \frac{\theta^2}{2}$ , and then  $d = \theta (1 - \frac{1}{\sqrt{2}}) = .292893\theta$ .

2. If  $X$  is exponential with parameter  $\theta$  and  $Y_P$  is the cost per payment made when there is a deductible of  $d$  and no policy limit, then  $Y_P$  is also exponential with parameter  $\theta$ .

Therefore for both deductibles the cost per payment made has an exponential distribution with mean 100 and therefore both policies have the same coefficient of variation.

Answer C

3. Since  $X_R$  has a Pareto distribution with parameters  $\alpha = 2$  and  $\theta = 2000$ , the cost per payment with an ordinary deductible of 500 for Group R also has a Pareto distribution with  $\alpha = 2$  and  $\theta' = 500 + 2000 = 2500$ . The expected cost per payment for Group R is  $\frac{2500}{2 - 1} = 2500$ .

When a franchise deductible  $d$  is applied to  $X$ , the expected cost per payment is  $d$  larger than the expected cost per payment for an ordinary deductible of amount  $d$ . Therefore, for Group S which has  $X_S$  as Pareto with  $\alpha = 2$  and  $\theta = 3000$ , the expected cost per payment with an ordinary deductible of 200 would be  $\frac{200 + 3000}{2 - 1} = 3200$ . For a franchise deductible of 200, the expected cost per payment would be  $3200 + 200 = 3400$ .

The amount by which the expected cost per payment for Group S exceeds that for Group R is  $3400 - 2500 = 900$ .

Answer C

4. This year the loss random variable  $X$  has a Pareto distribution with  $\alpha = 4$  and  $\theta = 1500$ .

The claim size random variable next year will be  $Z = 1.2X$ .

Since the Pareto is a scale distribution and  $\theta$  is the scale parameter,  $Z$  also has a Pareto distribution with  $\alpha = 4$  and  $\theta' = 1.2(1500) = 1800$ . The cdf of  $Z$  is  $F_Z(t) = 1 - \left(\frac{1800}{t + 1800}\right)^4$ .

A way in which we can find the expected cost per loss next year, is to use the relationship  $E[Y_L] = E[Y_P] \times [1 - F_Z(d)]$ . With a deductible of 100 applied to  $Z$ ,  $Y_P$  has a Pareto distribution with  $\alpha = 4$  and  $\theta'' = 1800 + 100 = 1900$ .

Then  $E[Y_L] = \frac{1900}{4 - 1} \times \left( \frac{1800}{100 + 1800} \right)^4 = 510.2$ .

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 215 -->

200 Section 13 Deductibles Applied To The Uniform, Exponential And Pareto Distributions

5. The cdf of $X$ is $F_{X}(t) = 1 - \left(\frac{100}{t}\right)^{4}$ for $t > 100$.

Since the deductible is greater than $\theta$, the cost per payment variable is two parameter Pareto with $\alpha = 4$ and $\theta = d = 120$. Then,

$$
E \left[ Y _ {L} \right] = E \left[ Y _ {P} \right] \times \left[ 1 - F _ {X} (2 0 0) \right] = \frac {1 2 0}{4 - 1} \times \left(\frac {1 0 0}{1 2 0}\right) ^ {4} = 1 9. 2 9, \text { and}
$$

$$
E \left[ Y _ {L} ^ {2} \right] = E \left[ Y _ {P} ^ {2} \right] \times \left[ 1 - F _ {X} (2 0 0) \right] = \frac {2 (1 2 0 ^ {2})}{(4 - 1) (4 - 2)} \times \left(\frac {1 0 0}{1 2 0}\right) ^ {4} = 2 3 1 4. 8 1.
$$

$$
V a r \left[ Y _ {L} \right] = 2 3 1 4. 8 1 - (1 9. 2 9) ^ {2} = 1 9 4 3.
$$

6. From the table of distributions, we have $F(x) = 1 - \left(\frac{\theta}{x + \theta}\right)^{\alpha} = 1 - \left(\frac{\theta}{x + \theta}\right)^{2}$

and $E[X] = \frac{\theta}{\alpha - 1} = \theta$

and $E[X \wedge c] = \frac{\theta}{\alpha - 1} \times \left[1 - \left(\frac{\theta}{c + \theta}\right)^{\alpha - 1}\right] = \theta \times \left[1 - \left(\frac{\theta}{c + \theta}\right)\right]$, since $\alpha = 2$.

We use the relationship $E[X - c|X > c] = \frac{E[(X - c)_+]}{1 - F(c)} = \frac{E[X] - E[X \wedge c]}{1 - F(c)}$ to get

$$
E [ X - 1 0 0 | X > 1 0 0 ] = \frac {E [ (X - 1 0 0) _ {+} ]}{1 - F (1 0 0)} = \frac {E [ X ] - E [ X \wedge 1 0 0 ]}{1 - F (1 0 0)} = \frac {\theta - \theta \times \left[ 1 - \left(\frac {\theta}{1 0 0 + \theta}\right) \right]}{\left(\frac {\theta}{1 0 0 + \theta}\right) ^ {2}},
$$

which simplifies to $100 + \theta$.

In a similar way, $E[X - 50|X > 50] = 50 + \theta$.

We are given that $100 + \theta = \frac{5}{3} \times (50 + \theta)$, from which we get $\theta = 25$.

Then (as above), $E[X - 150|X > 150] = 150 + 25 = 175$.

A quicker solution than this uses the following property of the Pareto distribution.

If $X$ is Pareto with parameters $\alpha$ and $\theta$, and if $d$ is an ordinary deductible, then the distribution if $Y_P$, the cost per payment (conditional distribution of $Y - d$ given $Y > d$) is also Pareto with the same $\alpha$, but with $\theta' = \theta + d$. Therefore, $E[Y - d|Y > d] = \frac{\theta + d}{\alpha - 1}$. Applying this property to this question, we see that

$$
E \left[ X - 1 0 0 \mid X > 1 0 0 \right] = \frac {\theta + 1 0 0}{2 - 1},
$$

$$
E \left[ X - 5 0 \mid X > 5 0 \right] = \frac {\theta + 5 0}{2 - 1}, \text { and}
$$

$$
E \left[ X - 1 5 0 \mid X > 1 5 0 \right] = \frac {\theta + 1 5 0}{2 - 1}.
$$

Then, $\frac{\theta + 100}{2 - 1} = \frac{5}{3} \times \frac{\theta + 50}{2 - 1}$, from which we get $\theta = 25$, and therefore, $\frac{\theta + 150}{2 - 1} = 175$.

Answer B

7. $E[X - 20|X > 20]$ is the mean excess loss with a deductible of 20.

This can be written as $\frac{E[(X - 20)_+]}{P[X > 20]} = \frac{E[X] - E[X \wedge 20]}{P[X > 20]}$.

Using the Pareto distribution, we have

$$
E [ X ] = \frac {5 0}{3 - 1} = 2 5, \text { and } E [ X \wedge 2 0 ] = (\frac {5 0}{3 - 1}) \times [ 1 - (\frac {5 0}{2 0 + 5 0}) ^ {3 - 1} ] = 1 2. 2 4.
$$

Also, $P[X > 20] = 1 - F_{X}(20) = \left(\frac{50}{20 + 50}\right)^{3} = 0.3644$.

The mean excess loss is $\frac{25 - 12.24}{0.3644} = 35$.

The quick solution to this problem uses that fact that for the Pareto distribution with parameters $\alpha$ and $\theta$, based on an ordinary deductible of $d$, the cost per payment random variable is also Pareto with parameters $\alpha$ and $\theta + d$, so the expected cost per payment (which is the mean excess loss) is $\frac{\theta + d}{\alpha - 1}$. In this problem, that becomes $\frac{50 + 20}{3 - 1} = 35$.

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 216 -->

#

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with
#actexstudybreak

Self-reflection is a means to observe and analyze oneself in order to grow as a person and actuary!

Normal is nothing more than a cycle on a washing machine.

![img-0.jpeg](_assets/Section 13 Deductibles Applied To The Uniform Exponential And Pareto Distributions/p216-i0-img-0.jpeg)

#

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 217 -->

^{}[]
