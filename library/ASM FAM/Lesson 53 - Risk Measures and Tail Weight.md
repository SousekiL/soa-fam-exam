<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 53 Risk Measures and Tail Weight -->



<!-- page 1023 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 53

# Risk Measures and Tail Weight

Reading: Loss Models Fifth Edition 3.4.1, 3.5, 5.3.4

Broadly speaking, a risk measure is a real-valued function of a random variable. We use the letter $\rho$ for a risk measure; $\rho(X)$ is the risk measure of $X$. You can probably think of several real-valued functions of random variables:

- Moments. $\operatorname{E}[X]$, $\operatorname{Var}(X)$, etc.
- Percentiles. For example, the median is a real valued function of $X$.
- Premium principles. For example, the premium may be set equal to the expected loss plus a constant times the standard deviation of a loss, or $\rho(X) = \mu_X + k\sigma_X$. This is called the standard deviation principle.

However, the risk measures we are interested in are measures for the solvency of a company. In the insurance context, they are high positive numbers indicating how high company reserves or surplus should be to give comfort to regulators and the public that they can cover losses in an adverse scenario. Among the functions listed above, high percentiles, or the premium principle $\rho(X) = \mu_X + c\sigma_X$ with a suitable $c$ may qualify as such a risk measure.

## 53.1 Coherent risk measures

Let's list four desirable properties of risk measures:

1. Translation invariance. Adding a positive¹ constant to the random variable should add the same constant to the risk measure. Or:

$$
\rho(X + c) = \rho(X) + c
$$

This is reasonable, since the amount of reserves or surplus needed for a fixed loss equals that loss, no more and no less. A company faced with having to pay the random amount $X + c$ could break up into two companies, one with the obligation to pay $X$ and another with the obligation to pay $c$. The second company would have a reserve of $c$ and the first company would have a reserve equal to the appropriate risk measure for $X$.

2. Positive homogeneity. Multiplying the random variable by a positive constant should multiply the risk measure by the same constant:

$$
\rho(cX) = c\rho(X)
$$

This is reasonable, since expressing the random variable in a different currency (for example) should not affect the surplus or reserve needed.

3. Subadditivity. For any two random losses $X$ and $Y$, the risk measure for $X + Y$ should not be greater than the sum of the risk measures for $X$ and $Y$ separately:

$$
\rho(X + Y) \leq \rho(X) + \rho(Y)
$$

This is reasonable, since combining losses may result in diversification and reducing the total risk measure, but it should not be possible by breaking a risk into two sub-risks to reduce the total risk measure.

¹I'm not sure why Loss Models says positive, since this holds for positive constants if and only if it holds for all constants.



<!-- page 1024 -->

53. RISK MEASURES AND TAIL WEIGHT

4. Monotonicity. For any two random losses $X$ and $Y$, if $X$ is always less than $Y$, or even if the probability that $X$ is less than or equal to $Y$ is 1, then the risk measure for $X$ should be no greater than the risk measure for $Y$.

$$
\rho (X) \leq \rho (Y) \quad \text{if } \Pr (X \leq Y) = 1
$$

This is reasonable, since the reserves or surplus needed to cover adverse scenarios of $Y$ will be adequate to cover $X$ as well with probability 1.

Risk measures satisfying all four of these properties are called coherent.

EXAMPLE 53A Which of the properties of coherence are satisfied by each of the following premium principles?

1. Equivalence principle: $\rho (X) = \mathbf{E}[X]$
2. Expected value principle: $\rho (X) = k\mathrm{E}[X],k > 0$
3. Variance principle: $\rho (X) = \mathbf{E}[X] + k\operatorname {Var}(X),k > 0$
4. Standard deviation: $\rho (X) = \mu_{X} + k\sigma_{X},k > 0$

SOLUTION: 1. The equivalence principle satisfies all four properties and is therefore coherent. By the properties of expected value,

Translation invariance $\mathbf{E}[X + c] = \mathbf{E}[X] + c$

Positive homogeneity $\mathbf{E}[cX] = c\mathbf{E}[X]$

Subadditivity $\mathbf{E}[X + Y] = \mathbf{E}[X] + \mathbf{E}[Y]$

Monotonicity If $\operatorname*{Pr}(X\leq Y) = 1$, then $\operatorname*{Pr}(X - Y\leq 0) = 1$, so $\mathbf{E}[X - Y]\leq 0$, which implies $\mathbf{E}[X]\leq \mathbf{E}[Y]$.

2. The expected value principle fails translation invariance since

$$
\rho (X + c) = k \mathbf {E} [ X + c ] = k \mathbf {E} [ X ] + k c \neq \rho (X) + c = k \mathbf {E} [ X ] + c
$$

However, the other three properties are satisfied:

Positive homogeneity $k\mathbf{E}[cX] = ck\mathbf{E}[X]$

Subadditivity $k\mathbf{E}[X + Y] = k\mathbf{E}[X] + k\mathbf{E}[Y]$

Monotonicity If $\operatorname*{Pr}(X\leq Y) = 1$, then $\operatorname*{Pr}(X - Y\leq 0) = 1$, so $k\mathbf{E}[X - Y]\leq 0$, which implies $k\mathbf{E}[X]\leq k\mathbf{E}[Y]$.

3. The variance principle only satisfies translation invariance.

Translation invariance $\rho (X + c) = \mathbf{E}[X + c] + k\operatorname {Var}(X + c) = \mathbf{E}[X] + c + k\operatorname {Var}(X) = \rho (X) + c$

Positive homogeneity $\rho (cX) = c\mathbf{E}[X] + kc^2\operatorname {Var}(X)\neq c\rho (X) = c\mathbf{E}[X] + kc\operatorname {Var}(X)$

Subadditivity The variance principle fails subadditivity since

$$
\operatorname {V a r} (X + Y) = \operatorname {V a r} (X) + \operatorname {V a r} (Y) + 2 \operatorname {C o v} (X, Y)
$$

so if $\operatorname{Cov}(X, Y) > 0$ the variance of the sum will be greater than the sum of the variances.

Monotonicity The variance principle fails monotonicity. For example, let $Y$ be a constant loss of 100 and let $X$ be a loss with mean 99, variance $2 / k$, and maximum 99.9. We can arrange for $X$ to have this mean and variance, regardless of how small $k > 0$ is, by setting $X$ equal to some small (possibly negative) number $x$ with probability $p$ and equal to 99.9 with probability $1 - p$, so as to make its variance large enough yet make its mean 99. $X$ is always less than $Y$, yet has a higher risk measure.

4. The standard deviation principle satisfies all properties except monotonicity.

Translation invariance $\rho (X + c) = \mu_{X + c} + k\sigma_{X + c} = \mu_X + c + k\sigma_X = \rho (X) + c.$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1025 -->

53.2. VALUE-AT-RISK (VAR)

Table 53.1: Coherence properties of four premium principles

|   | Equivalence | Expected value | Variance | Standard deviation  |
| --- | --- | --- | --- | --- |
|  Translation invariance | ✓ | ✗ | ✓ | ✓  |
|  Positive homogeneity | ✓ | ✓ | ✗ | ✓  |
|  Subadditivity | ✓ | ✓ | ✗ | ✓  |
|  Monotonicity | ✓ | ✓ | ✗ | ✗  |

Positive homogeneity  $\rho(cX) = c\mu_X + kc\sigma_X = c\rho(X)$ .

Subadditivity The correlation is always no greater than 1, so

$$
\operatorname {V a r} (X + Y) = \operatorname {V a r} (X) + \operatorname {V a r} (Y) + 2 \operatorname {C o r r} (X, Y) \sqrt {\operatorname {V a r} (X) \operatorname {V a r} (Y)} \leq \left(\sqrt {\operatorname {V a r} (X)} + \sqrt {\operatorname {V a r} (Y)}\right) ^ {2}
$$

Monotonicity The standard deviation principle fails for the same reason as the variance principle fails: a variable  $X$  may always be lower than a constant  $Y$  and yet have an arbitrarily high standard deviation.

Table 53.1 summarizes these results.

# 53.2 Value-at-Risk (VaR)

As indicated above, any percentile (or quantile) is a risk measure. This risk measure has a fancy name: Value-at-Risk, or VaR.

DEFINITION 53.A The Value-at-Risk at security level  $p$  for a random variable  $X$ , denoted  $\mathrm{VaR}_p(X)$ , is the  $100p^{\text{th}}$  percentile of  $X$ :

$$
\operatorname {V a R} _ {p} (X) = \pi_ {p} = F _ {X} ^ {- 1} (p)
$$

In practice,  $p$  is selected to be close to 1:  $95\%$  or  $99\%$  or  $99.5\%$ .

For simplicity, the textbook only deals with continuous  $X$ , for which percentiles are well-defined.

The tables list VaR for almost any distribution it can be calculated in closed form for. The only distributions for which VaR is not listed are lognormal and normal. We will calculate VaR for these two distributions, and for educational purposes we'll also calculate VaR for other distributions.

VaR for normal and lognormal distribution Let  $z_{p}$  be the  $100p^{\text{th}}$  percentile of a standard normal distribution. Then, if  $X$  is normal,  $\operatorname{VaR}_{p}(X) = \mu + z_{p}\sigma$ . VaR reduces to a standard deviation principle.

If  $X$  is lognormal, then  $\operatorname{VaR}_p(X) = e^{\mu + z_p \sigma}$ .

EXAMPLE 53B Losses have a lognormal distribution with mean 10 and variance 300.

Calculate the VaR at security levels  $95\%$  and  $99\%$ .

SOLUTION: Let  $X$  be the loss random variable. We back out parameters  $\mu$  and  $\sigma$  by matching moments. The second moment is  $\operatorname{Var}(X) + \operatorname{E}[X]^2 = 300 + 10^2 = 400$ .

$$
e ^ {\mu + 0. 5 \sigma^ {2}} = 1 0
$$

$$
e ^ {2 \mu + 2 \sigma^ {2}} = 4 0 0
$$

$$
\mu + 0. 5 \sigma^ {2} = \ln 1 0
$$

$$
2 \mu + 2 \sigma^ {2} = \ln 4 0 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1026 -->

53. RISK MEASURES AND TAIL WEIGHT

Subtracting twice the first equation from the second equation,

$$
\begin{array}{l}
\sigma^{2} = \ln 400 - 2 \ln 10 = 5.9915 - 2(2.3026) = 1.3863 \\
\sigma = \sqrt{1.3863} = 1.1774 \\
\mu = \ln 10 - 0.5\sigma^{2} = 2.3026 - 0.5(1.3863) = 1.6094 \\
\end{array}
$$

The $95^{\text{th}}$ percentile is

$$
\mathrm{VaR}_{0.95} = e^{\mu + 1.645\sigma} = e^{1.6094 + (1.645)(1.1774)} = \boxed{34.68}
$$

The $99^{\text{th}}$ percentile is

$$
\mathrm{VaR}_{0.99} = e^{1.6094 + (2.326)(1.1774)} = \boxed{77.36}
$$

VaR for exponential distribution For $X$ exponential with mean $\theta$, if $F(x) = p$, then

$$
\begin{array}{l}
e^{-x / \theta} = 1 - p \\
x = -\theta \ln(1 - p) \\
\end{array}
$$

so $\mathrm{VaR}_p(X) = -\theta \ln(1 - p)$.

VaR for Pareto distribution For $X$ following a two-parameter Pareto distribution with parameters $\alpha$ and $\theta$, if $F(x) = p$, then

$$
\begin{array}{l}
\left(\frac{\theta}{\theta + x}\right)^{\alpha} = 1 - p \\
\frac{\theta}{\theta + x} = \sqrt[3]{1 - p} \\
\theta + x = \frac{\theta}{\sqrt[3]{1 - p}} \\
x = \frac{\theta \left(1 - \sqrt[3]{1 - p}\right)}{\sqrt[3]{1 - p}} \\
\end{array}
$$

so $\mathrm{VaR}_p(X) = \frac{\theta(1 - \sqrt[3]{1 - p})}{\sqrt[3]{1 - p}}.$

EXAMPLE 53C Losses follow a Pareto distribution with mean 10 and variance 300.

Calculate the VaR at security levels $95\%$ and $99\%$.

SOLUTION: Let $X$ be the loss random variable. We back out parameters $\alpha$ and $\theta$ by matching moments.

$$
\begin{array}{l}
\mathbf{E}[X] = \frac{\theta}{\alpha - 1} = 10 \\
\mathbf{E}[X^2] = \frac{2\theta^2}{(\alpha - 1)(\alpha - 2)} = 400 \\
\end{array}
$$

We divide the square of the first equation into the second.

$$
\begin{array}{l}
\frac{2(\alpha - 1)}{\alpha - 2} = 4 \\
2\alpha - 2 = 4\alpha - 8 \\
\alpha = 3 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1027 -->

53.3. TAIL-VALUE-AT-RISK (TVAR)

Plugging this into the equation for  $\mathbf{E}[X]$ , we get  $\theta = 20$ . The  $95^{\text{th}}$  percentile of the Pareto distribution is  $x$  such that  $S(x) = 0.05$ .

$$
\begin{array}{l} S (x) = \left(\frac {\theta}{\theta + x}\right) ^ {3} = 0. 0 5 \\ \left(\frac {2 0}{2 0 + x}\right) ^ {3} = 0. 0 5 \\ \frac {2 0}{2 0 + x} = \sqrt [ 3 ]{0. 0 5} = 0. 3 6 8 4 0 3 \\ 2 0 + x = \frac {2 0}{0 . 3 6 8 4 0 3} = 5 4. 2 8 8 4 \\ \mathrm {V a R} _ {0. 9 5} = x = \boxed {3 4. 2 9} \\ \end{array}
$$

Similarly, the  $99^{\mathrm{th}}$  percentile is  $x$  such that  $S(x) = 0.01$ .

$$
\begin{array}{l} \left(\frac {2 0}{2 0 + x}\right) ^ {3} = 0. 0 1 \\ \left(\frac {2 0}{2 0 + x}\right) = \sqrt [ 3 ]{0. 0 1} = 0. 2 1 5 4 4 3 \\ \mathrm {V a R} _ {0. 9 9} = x = \frac {2 0}{0 . 2 1 5 4 4 3} - 2 0 = \boxed {7 2. 8 3} \\ \end{array}
$$

![img-0.jpeg](_assets/Lesson 53 - Risk Measures and Tail Weight/p1027-i0-img-0.jpeg)

![img-1.jpeg](_assets/Lesson 53 - Risk Measures and Tail Weight/p1027-i1-img-1.jpeg)

![img-2.jpeg](_assets/Lesson 53 - Risk Measures and Tail Weight/p1027-i2-img-2.jpeg)

VaR is not coherent. It satisfies translation invariance, positive homogeneity, and monotonicity, but not subadditivity. To see that it does not satisfy subadditivity, assume that  $X$  and  $Y$  are two mutually exclusive losses. Each one has a  $3\%$  probability of occurring, and each loss size is 1000 if it occurs. Then the  $95^{\text{th}}$  percentiles of  $X$  and  $Y$  are 0, while the  $95^{\text{th}}$  percentile of  $X + Y$  is 1000 since the loss of 1000 has a  $6\%$  probability of occurring. While  $X$  and  $Y$  are not continuous random variables, the  $95^{\text{th}}$  percentile is well-defined for  $X, Y$ , and  $X + Y$  in this example.

This example is relevant for the insurance industry, particularly the segment insuring against catastrophes. It would be absurd for an insurance company to hold no reserve or surplus for a catastrophe whose probability of occurring is less than the VaR threshold. Therefore, VaR is not considered a good risk measure for insurance.

# 53.3 Tail-Value-at-Risk (TVaR)

DEFINITION 53.B The tail-value-at-risk of a continuous random variable  $X$  at security level  $p$ , denoted  $\mathrm{TVaR}_p(X)$ , is the expectation of the variable given that it is above its  $100p^{\text{th}}$  percentile:

$$
\mathrm {T V a R} _ {p} (X) = \mathbf {E} [ X \mid X > \mathrm {V a R} _ {p} (X) ]
$$

We will not discuss TVaR for discrete random variables, although if the  $100p^{\mathrm{th}}$  percentile is well-defined the above definition may be used.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1028 -->

This measure is also called Conditional Tail Expectation (CTE), Tail Conditional Expectation (TCE), and Expected Shortfall (ES). On later life exams, as well as life insurance regulations and literature, it is called CTE; however, on the P/C side it is often called TVaR.

TVaR can be calculated directly from the definition as

$\mathrm{TVaR}_{p}(X)=\frac{\int_{\mathrm{VaR}_{p}(X)}^{\infty}xf(x)\mathrm{d}x}{1-F\big{(}\mathrm{VaR}_{p}(X)\big{)}}$

The numerator is called the partial expectation of $X$ given that $X$ is greater than $\mathrm{VaR}_{p}(X)$. The term “partial expectation” is not used in the textbook and you are not responsible for it, but it is a convenient description of the numerator and I will use it.

Recall that $\mathrm{VaR}_{p}(X)=F_{X}^{-1}(p)$, so the above equation can be rewritten as

$\mathrm{TVaR}_{p}(X)=\frac{\int_{F_{X}^{-1}(p)}^{\infty}xf(x)\mathrm{d}x}{1-p}$ (53.1)

If we substitute $y=F(x)$, then $x=F^{-1}(y)=\mathrm{VaR}_{y}(X)$ and $\mathrm{d}y=F^{\prime}(x)\mathrm{d}x=f(x)\mathrm{d}x$. The lower limit of the integral becomes $F\big{(}F^{-1}(p)\big{)}=p$, and the upper limit becomes $F(\infty)=1$, so we get

$\mathrm{TVaR}_{p}(X)=\frac{\int_{p}^{1}\mathrm{VaR}_{y}(X)\mathrm{d}y}{1-p}$ (53.2)

So TVaR can be calculated by integrating percentiles. However, I do not find this equation useful for calculating TVaR, since for most distributions percentiles are difficult to integrate. The only distributions for which percentiles are easy to integrate are beta distributions in which either $a$ or $b$ is 1, and it’s easy enough to calculate partial expectations for those using the original formula.

###### Example 53.4.

$X$ is a uniform distribution on $[0,100]$.

Calculate $\mathrm{TVaR}_{0.95}(X)$.

Solution: We will use equation (53.2). For $X$, the $100p^{\mathrm{th}}$ percentile is $100p$. (This is rather obvious, but if you must do this with algebra, note that $F_{X}(x)=0.01x$ and then solve for the $x$ that makes $F_{X}(x)=p$.) So

$\mathrm{TVaR}_{0.95}(X)$ $=\frac{\int_{0.95}^{1}100y\;\mathrm{d}y}{1-0.95}$
$=\frac{(100y^{2}/2)\big{|}_{0.95}^{1}}{0.05}$
$=\frac{50-45.125}{0.05}=\boxed{97.5}$

However, this result is intuitively obvious; the conditional expectation of a uniform given that it is between 95 and 100 is the midpoint.

A more useful equation comes from noting that the difference between the mean excess loss at $\mathrm{VaR}_{p}(X)$, $e_{X}\big{(}\mathrm{VaR}_{p}(X)\big{)}$, and $\mathrm{TVaR}_{p}(X)$ is that the former averages only the excess over $\mathrm{VaR}_{p}(X)$ whereas the latter averages the entire $X$. Therefore

$\mathrm{TVaR}_{p}(X)=\mathrm{VaR}_{p}(X)+e_{X}\big{(}\mathrm{VaR}_{p}(X)\big{)}$ (53.3)

Figure 53.1 illustrates this equation. The area under the curve is the integral of $S(x)$, the total expected value. The shaded region at the right is the partial expectation above $\mathrm{VaR}_{p}(X)$, or $(1-p)e_{X}\big{(}\mathrm{VaR}_{p}(X)\big{)}$. The shaded rectangle at the left is $(1-p)\;\mathrm{VaR}_{p}(X)$.

##



<!-- page 1029 -->

53.3. TAIL-VALUE-AT-RISK (TVAR)

![img-3.jpeg](_assets/Lesson 53 - Risk Measures and Tail Weight/p1029-i0-img-3.jpeg)
Figure 53.1: Illustration of  $\mathrm{TVaR}_{0.95}$  for a continuous loss distribution. The shaded area is (1 - 0.95)  $\mathrm{TVaR}_{0.95}$ , and consists of (1 - 0.95)  $e\left(\mathrm{VaR}_{0.95}(X)\right)$  plus (1 - 0.95)  $\mathrm{VaR}_{0.95}(X)$ .

Formula (53.3) is especially useful for distributions where  $e(x)$  has a simple formula, such as exponential and Pareto distributions.

The tables list TVaR for any distribution for which this can be calculated, except for normal and lognormal distributions. Thus there is no need for you to calculate it for other distributions. However, for educational purposes, we'll calculate TVaR for other distributions as well.

TVaR for exponential distribution We derived above that  $\mathrm{VaR}_p(X) = -\theta \ln (1 - p)$ . Therefore

$$
\mathrm {T V a R} _ {p} (X) = - \theta \ln (1 - p) + \theta = \theta (1 - \ln (1 - p))
$$

EXAMPLE 53E X is exponentially distributed with mean 1000.

Calculate  $\mathrm{TVaR}_{0.95}(X)$  and  $\mathrm{TVaR}_{0.99}(X)$ .

SOLUTION: Using the formula we just derived,

$$
\mathrm {T V a R} _ {0. 9 5} = 1 0 0 0 (1 - \ln 0. 0 5) = \boxed {3 9 9 6}
$$

$$
\mathrm {T V a R} _ {0. 9 9} = 1 0 0 0 (1 - \ln 0. 0 1) = \boxed {5 6 0 5}
$$

TVaR for Pareto distribution We derived the following formula for  $\mathrm{VaR}_p(X)$  above.

$$
\mathrm {V a R} _ {p} (X) = \frac {\theta \left(1 - \sqrt [ p ]{1 - p}\right)}{\sqrt [ p ]{1 - p}}
$$

For a Pareto,  $e(x) = (\theta + x) / (\alpha - 1)$  (equation (50.10) on page 949). Thus

$$
\begin{array}{l} \mathrm {T V a R} _ {p} (X) = \mathrm {V a R} _ {p} (X) + \frac {\theta + \mathrm {V a R} _ {p} (X)}{\alpha - 1} \\ = \operatorname {V a R} _ {p} (X) \left(\frac {\alpha}{\alpha - 1}\right) + \frac {\theta}{\alpha - 1} \\ = \operatorname {E} [ X ] \left(1 + \frac {\alpha (1 - \sqrt [ p ]{1 - p})}{\sqrt [ p ]{1 - p}}\right) \tag {53.4} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1030 -->

53. RISK MEASURES AND TAIL WEIGHT

EXAMPLE 53F Losses follow a two-parameter Pareto distribution with mean 10 and variance 300.

Calculate the tail-value-at-risk for the losses at security levels 95% and 99%.

SOLUTION: In example 53C, we calculated $\theta = 20$ and $\alpha = 3$. Using the above formula,

$$
\mathrm{TVaR}_{0.95}(X) = 10 \left(1 + \frac{3 \left(1 - \sqrt[4]{0.05}\right)}{\sqrt[4]{0.05}}\right) = \boxed{61.433}
$$

$$
\mathrm{TVaR}_{0.99}(X) = 10 \left(1 + \frac{3 \left(1 - \sqrt[4]{0.01}\right)}{\sqrt[4]{0.01}}\right) = \boxed{119.248}
$$

![img-4.jpeg](_assets/Lesson 53 - Risk Measures and Tail Weight/p1030-i0-img-4.jpeg)

For random variables $X$ following other distributions for which the tables give $\mathbf{E}[X \wedge x]$, we can translate equation (53.3) into

$$
\mathrm{TVaR}_p(X) = \mathrm{VaR}_p(X) + \frac{\mathrm{E}[X] - \mathrm{E}[X \wedge \mathrm{VaR}_p(X)]}{1 - p} \tag{53.5}
$$

TVaR for lognormal distribution For a lognormal distribution with parameters $\mu$ and $\sigma$, the tables have

$$
\mathbf{E}[X \wedge x] = \mathbf{E}[X] \Phi\left(\frac{\ln x - \mu - \sigma^2}{\sigma}\right) + x(1 - F(x))
$$

Since $F(\mathrm{VaR}_p(X)) = p$,

$$
\mathbf{E}[X \wedge \mathrm{VaR}_p(X)] = \mathbf{E}[X] \Phi\left(\frac{\ln \mathrm{VaR}_p(X) - \mu - \sigma^2}{\sigma}\right) + \mathrm{VaR}_p(X)(1 - p)
$$

In equation (53.5), this expression is divided by $1 - p$ and subtracted. The last summand of this expression, $\mathrm{VaR}_p(X)(1 - p)$, when divided by $1 - p$, cancels against the first summand of equation (53.5), $\mathrm{VaR}_p(X)$. Also, $1 - \Phi(x) = \Phi(-x)$. So the formula for TVaR for a lognormal reduces to

$$
\begin{aligned}
\mathrm{TVaR}_p(X) &amp;= \mathbf{E}[X] \left(\frac{1 - \Phi\left(\left(\ln \mathrm{VaR}_p(X) - \mu - \sigma^2\right) / \sigma\right)}{1 - p}\right) \\
&amp;= \mathbf{E}[X] \left(\frac{1 - \Phi\left(\frac{\ln\left(\exp(\mu + z_p \sigma)\right) - \mu - \sigma^2}{\sigma}\right)}{1 - p}\right) \\
&amp;= \mathrm{E}[X] \left(\frac{\Phi(\sigma - z_p)}{1 - p}\right) \tag{53.6}
\end{aligned}
$$

where, as usual, $z_p = \Phi^{-1}(p)$ is the $100p^{\text{th}}$ percentile of a standard normal distribution.

Since TVaR is not listed in the tables for the lognormal distribution, you'll have to decide whether to memorize equation (53.6) or to be prepared to derive it as needed.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1031 -->

53.3. TAIL-VALUE-AT-RISK (TVAR)

EXAMPLE 53G  Losses have a lognormal distribution with mean 10 and variance 300.

Calculate the Tail-Value-at-Risk for these losses at the 95% and 99% security levels.

SOLUTION: In example 53B, we backed out $\mu = 1.6094$ and $\sigma = 1.1774$. Therefore

$$
\mathrm{TVaR}_{0.95}(X) = 10\left(\frac{\Phi(1.1774 - 1.645)}{0.05}\right) = 10\left(\frac{\Phi(-0.47)}{0.05}\right) = \frac{(10)(0.3192)}{0.05} = \boxed{63.84}
$$

$$
\mathrm{TVaR}_{0.99}(X) = 10\left(\frac{\Phi(1.1774 - 2.326)}{0.01}\right) = 10\left(\frac{\Phi(-1.15)}{0.01}\right) = \frac{(10)(0.1251)}{0.01} = \boxed{125.1}
$$

TVaR for normal distribution The tables do not include the normal distribution. For a normal random variable $X$ with mean $\mu$ and variance $\sigma^2$, $X = \mu + \sigma Z$ where $Z$ is standard normal, so

$$
\mathbf{E}[X \mid X > x] = \mathbf{E}\left[\mu + \sigma Z \mid Z > \frac{x - \mu}{\sigma}\right] = \mu + \sigma \mathbf{E}\left[Z \mid Z > \frac{x - \mu}{\sigma}\right]
$$

so if we calculate the TVaR for a standard normal random variable, we can transform it to get the TVaR for any normal random variable. We will calculate TVaR using the definition, equation (53.1). In the following derivation, $\mathrm{VaR}_p(Z)$ is the $100p^{\mathrm{th}}$ percentile of a standard normal distribution, not of $X$. The numerator is

$$
\begin{array}{l}
(1 - p) \mathrm{TVaR}_p(Z) = \frac{1}{\sqrt{2\pi}} \int_{\mathrm{VaR}_p(Z)}^{\infty} x e^{-x^2/2} dx \\
= \left. \frac{1}{\sqrt{2\pi}} \left(-e^{-x^2/2}\right) \right|_{\mathrm{VaR}_p(Z)}^{\infty} \\
= \frac{e^{-\mathrm{VaR}_p(Z)^2/2}}{\sqrt{2\pi}}
\end{array}
$$

so $\mathrm{TVaR}_p(Z)$ is the final expression divided by $1 - p$. Also, $\mathrm{VaR}_p(Z) = \Phi^{-1}(p) = z_p$. So for $X$ following a general normal distribution,

$$
\begin{array}{l}
\mathrm{TVaR}_p(X) = \mu + \frac{\sigma}{1 - p} \frac{e^{-z_p^2/2}}{\sqrt{2\pi}} \\
= \mu + \sigma \frac{\phi(z_p)}{1 - p} \tag{53.7}
\end{array}
$$

This is a standard deviation principle.³

Since TVaR is not listed in the tables for the normal distribution, you'll have to decide whether to memorize equation (53.7) or to be prepared to derive it as needed.

EXAMPLE 53H  Losses have a normal distribution with mean 10 and variance 300

Calculate the Tail-Value-at-Risk at the 95% and 99% security levels for the loss distribution.

³Notice that $\phi(x)$ is not the same as $\Phi(x)$. The former is the probability density function of a standard normal distribution:

$$
\phi(x) = \frac{e^{-x^2/2}}{\sqrt{2\pi}}
$$

The standard normal distribution function $\Phi(x)$ is the integral from $-\infty$ to $x$ of the density function.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1032 -->

53. RISK MEASURES AND TAIL WEIGHT

Solution: Using formula (53.7),

$$
\begin{array}{l}
\operatorname{TVaR}_{0.95}(X) = 10 + \frac{\sqrt{300}}{0.05} \frac{\exp(-1.645^2/2)}{\sqrt{2\pi}} \\
= 10 + \frac{17.3205}{0.05} (0.1031) = \boxed{45.73} \\
\end{array}
$$

$$
\begin{array}{l}
\operatorname{TVaR}_{0.99}(X) = 10 + \frac{\sqrt{300}}{0.01} \frac{\exp(-2.326^2/2)}{\sqrt{2\pi}} \\
= 10 + \frac{17.3205}{0.01} (0.02665) = \boxed{56.16} \\
\end{array}
$$

Note the following properties of TVaR:

1. TVaR is coherent.
2. $\mathrm{TVaR}_0(X) = \mathbf{E}[X]$.
3. $\mathrm{TVaR}_p(X) \geq \mathrm{VaR}_p(X)$, with equality holding only if $\mathrm{VaR}_p(X) = \max(X)$.

## 53.4 Tail weight

Questions on the material in this section appear in pre-2007 CAS 3 exams, but it is a less common topic on current exams.

Parametric distributions are often used to model loss size. Parametric distributions vary in the degree to which they allow for very large claims. Tail weight describes how much weight is placed on the tail of the distribution. The bigger the tail weight of the distribution, the more provision for high claims.

One way to measure tail weight is to consider the number of positive moments that a distribution has. The more positive raw or central moments exist, the less the tail weight. Here are some examples:

- Gamma distribution For a gamma distribution, all positive raw moments exist, so all have similar tail weight.
- Pareto distribution For a Pareto with parameter $\alpha$, the $k^{\text{th}}$ moment exists only for $k < \alpha$. Thus the lower the $\alpha$ of the Pareto, the fatter the tail. For example, a Pareto with $\alpha = 2$ has heavier tail weight than a Pareto with $\alpha = 3$.
- Inverse Weibull distribution For an inverse Weibull, the $k^{\text{th}}$ moment exists for $k \leq \tau$. So the lower $\tau$, the heavier the tail weight.

## 53.5 Extreme value distributions

We will discuss two types of distributions that are used for risk management purposes. These are called extreme value distributions.

The first type of distribution arises as the limit of the maximum of a set of observations as the size of the set goes to infinity. The Fisher-Tippett Theorem states that this limit has only one of three possible distributions. Of the three, we will mention only one of them, the Fréchet distribution. This is the same as the inverse Weibull distribution. The inverse Weibull distribution has a heavy tail.

Note that the maximum of $n$ independent random variables having inverse Weibull distributions with parameters $\theta$ and $\tau$ has an inverse Weibull distribution. Let $X_1, X_2, \ldots, X_n$ have inverse Weibull distributions and let $Y =$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1033 -->

EXERCISES FOR LESSON 53
1011

$\max(X_1, X_2, \ldots, X_n)$. Then

$$
\begin{array}{l}
F_Y(x) = \Pr(Y \leq x) \\
= \Pr(X_1 \leq x) \Pr(X_2 \leq x) \cdots \Pr(X_n \leq x) \\
= \left(e^{-(\theta / x)^\tau}\right)^n \\
= e^{-n(\theta / x)^\tau}
\end{array}
$$

so $Y$ has an inverse Weibull distribution with parameters $\theta' = \theta \sqrt{\tau} n$ and $\tau' = \tau$.

The second distribution arises as the limit of the excess loss random variable as the truncation point (the deductible) goes to infinity. The Balkema-de Haan-Pickands Theorem states that this limit has only one of three possible distributions. We will mention only two of them. You could guess what these two are. We've learned that the excess loss of an exponential is exponential and the excess loss of a Pareto is Pareto, so these two are certainly limiting distributions. And in fact, an exponential distribution is the limiting distribution for excess loss for lighter-tailed distributions, while the Pareto distribution is a limiting distribution for excess loss for other distributions. Thus a Pareto distribution may be a good model for high-deductible insurances. (The exponential distribution is not heavy-tailed.

Extreme value theory calls the set of limiting distributions for mean excess loss "generalized Pareto", but this is not the same distribution as the generalized Pareto in the Loss Models appendix.

The coverage of extreme value distributions in the FAM syllabus is very brief, and it's difficult to come up with an exam question on it, or even to get excited about it. Extreme value distributions are covered in much greater depth in the Exam ASTAM syllabus. If you take that exam, you will learn how the parameters of these distributions are estimated from the data and how the distributions can be used to estimate VaR and TVaR.

# Exercises

## Risk measures: coherence

53.1. [FAM-S Sample Question #87] You are asked to consider whether the risk measure $\rho(X) = \mathbf{E}[X]$ is coherent.

Determine which of the following statements is correct.

(A) $\rho(X)$ does NOT possess subadditivity.
(B) $\rho(X)$ does NOT possess monotonicity.
(C) $\rho(X)$ does NOT possess positive homogeneity.
(D) $\rho(X)$ does NOT possess translation invariance.
(E) $\rho(X)$ is a coherent risk measure.

53.2. Consider the exponential premium principle:

$$
\rho(X) = \frac{\ln \mathbf{E}[e^{\alpha X}]}{\alpha}, \quad \alpha > 0
$$

Which of the four coherence properties does the exponential premium principle satisfy?

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1034 -->

53. RISK MEASURES AND TAIL WEIGHT

Table 53.2: Summary of Risk Measures

| Coherent Risk Measures |
| --- |
| 1. Translation independent: ρ(X + c) = ρ(X) + c |
| 2. Positive homogeneous: ρ(cX) = cρ(X) |
| 3. Subadditive: ρ(X + Y) ≤ ρ(X) + ρ(Y) |
| 4. Monotonic: ρ(X) ≤ ρ(Y) if Pr(X ≤ Y) = 1 |
| Value-at-Risk: VaRp(X) = πp = FX-1(p) |
| Tail-Value-at-Risk: |
| TVaRp(X) = E[X | X > VaRp(X)] |
| = ∫VaRp(X)√(x) d x / (1 - F(VaRp(X))) |
| = ∫p1VaRp(X) d y / (1 - p) |
| = VaRp(X) + eX(VaRp(X)) |
| = VaRp(X) + E[X] - E[X ∧ VaRp(X)] / (1 - p) |
| Distribution VaRp(X) TVaRp(X) |
| Exponential | -θ ln(1 - p) |
| Pareto | θ(1 - √1 - p) / √1 - p |
| Normal | μ + zpσ |
| Lognormal | eμ+σzp |

The tables you get at the exam have exponential and Pareto VaR's and TVaR's listed, but not normal or lognormal ones.

Table 53.3: Summary of Tail Weight and Extreme Value Distributions

|  Tail Weight The more positive moments, the lower the tail weight. Extreme Value Distributions A limiting distribution function for the maximum of a sample is the inverse Weibull (or Fréchet) distribution. A limiting distribution function for excess loss as deductible goes to infinity is the Pareto distribution. (Exponential for light-tailed distributions.)  |
| --- |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1035 -->

EXERCISES FOR LESSON 53
1013

53.3. [FAM-S Sample Question #102] You are given:

i) For any random variable $X$, the risk measure is $\rho(X) = \mu_X + k\sigma_X$.
ii) The variables $Y$ and $Z$ are defined as follows:

|  y | P(Y = y)  |
| --- | --- |
|  0 | 0.2  |
|  1 | 0.8  |

and $Z$ is constant with $Z = 1$.

Calculate the largest value of $k$ such that $\rho$ has the monotonicity property with respect to $Y$ and $Z$.

(A) 0.50
(B) 0.75
(C) 1.00
(D) 1.25
(E) 1.50

## Risk measures: VaR and TVaR

53.4. Losses follow a Weibull distribution with $\tau = 2$, $\theta = 500$.

Calculate the Value-at-Risk of losses at the $95\%$ security level, $\mathrm{VaR}_{0.95}(X)$.

(A) Less than 875
(B) At least 875, but less than 900
(C) At least 900, but less than 925
(D) At least 925, but less than 950
(E) At least 950

53.5. Losses follow an inverse exponential distribution with $\theta = 1000$.

Determine the Value at Risk at $99\%$.

53.6. Losses follow a single-parameter Pareto distribution.

Let $X$ be the random variable for losses. You are given:

i) $\operatorname{VaR}_{0.95}(X) = 11,052$
ii) $\operatorname{VaR}_{0.99}(X) = 32,317$

Determine $\mathrm{VaR}_{0.995}(X)$.

53.7. For an insurance company, losses follow a mixture of two Pareto distributions with equal weights. For the first Pareto distribution, $\alpha = 1$ and $\theta = 1000$. For the second Pareto distribution, $\alpha = 2$ and $\theta = 1000$.

Calculate the Value at Risk at $99\%$ for the mixture.

53.8. $X$ follows a mixture distribution with two components of equal weight. The first component is exponential with mean 500. The second component is a shifted exponential of the form:

$$
F_2(x) = 1 - e^{-(x - 500)/500} \quad x \geq 500
$$

Calculate the Value-at-Risk of $X$ at the $95\%$ security level.

(A) 1748
(B) 1758
(C) 1778
(D) 1798
(E) 1808

53.9. $X$ is a random variable for losses. $X$ follows a beta distribution with $\theta = 1000$, $a = 2$, $b = 1$.

Calculate $\mathrm{TVaR}_{0.90}(X)$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1036 -->

53. RISK MEASURES AND TAIL WEIGHT

53.10. For an insurance company, losses follow a lognormal distribution with parameters $\mu = 5$, $\sigma = 2$.
Calculate the Tail-Value-at-Risk at the 90% security level.

53.11. Annual losses follow a Pareto distribution with mean 100, variance 20,000.
Calculate the Tail-Value-at-Risk at the 65% security level.

53.12. Annual losses follow a Pareto distribution with parameters $\alpha = 2$ and $\theta = 100$. The Tail-Value-at-Risk at a certain security level is 1900.
Determine the security level.

53.13. Loss sizes $X$ follow a lognormal distribution with parameters $\mu = 3$, $\sigma = 2$.
Calculate $\mathrm{TVaR}_{0.99}(X)$.
(A) Less than 4,000
(B) At least 4,000, but less than 5,000
(C) At least 5,000, but less than 6,000
(D) At least 6,000, but less than 7,000
(E) At least 7,000

53.14. Annual losses follow a normal distribution with mean 100, variance 900. A company calculates its risk measure as the Tail-Value-at-Risk of losses at the 90% security level. It would calculate the same risk measure if it used Value-at-Risk at the $p$ security level.
Determine $p$.
Use the following information for questions 53.15 and 53.16:
Annual aggregate losses follow an exponential distribution with mean 1000. Let $X$ be the random variable for annual aggregate losses.

53.15. Calculate the difference between $\mathrm{TVaR}_{0.95}(X)$ and $\mathrm{VaR}_{0.95}(X)$.

53.16. Calculate the absolute difference between $\mathrm{TVaR}_{0.99}(X)$ and $\mathrm{TVaR}_{0.95}(X)$.

53.17. Losses $X$ follow a normal distribution. You are given
i) $\mathrm{TVaR}_{0.5}(X) = 67.55$
ii) $\mathrm{TVaR}_{0.8}(X) = 80.79$
Determine $\mathrm{TVaR}_{0.9}(X)$.

53.18. For loss size, you are given:
i) $h(x) = \frac{\alpha}{100 + x}, \quad x > 0.$
ii) $\mathbf{E}[X] = 50$
Calculate $\mathrm{TVaR}_{0.9}(X)$.
(A) 223
(B) 230
(C) 237
(D) 244
(E) 250

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1037 -->

EXERCISES FOR LESSON 53
1015

# Tail weight and extreme value distributions

53.19. [CAS3-F03:16] Which of the following are true based on the existence of moments test?

I. The Loglogistic Distribution has a heavier tail than the Gamma Distribution.
II. The Paralogistic Distribution has a heavier tail than the Lognormal Distribution.
III. The Inverse Exponential has a heavier tail than the Exponential Distribution.

(A) I only
(B) I and II only
(C) I and III only
(D) II and III only
(E) I, II, and III

53.20. Consider the following distributions:

I. Inverse gamma distribution with $\alpha = 3$
II. Inverse Weibull distribution with $\tau = 2$
III. Paralogistic distribution with $\alpha = 2$

Order the tail weights of these distributions from lowest to highest, based on the existence of moments.

53.21. A catastrophe reinsurance policy has a high deductible. You are modeling payments per loss for this policy.

Based on extreme value theory, which of the following probability density functions may be appropriate for this model?

(A) $f(x) = \frac{5x^4e^{-x^5 / 10^5}}{10^5}$
(B) $f(x) = \frac{5 \times 10^5 e^{-10^5 / x^5}}{x^6}$
(C) $f(x) = \frac{5 \times 10^5}{(10 + x)^6}$
(D) $f(x) = \frac{500x^4}{(100 + x)^6}$
(E) $f(x) = \frac{100^5 e^{-100 / x}}{24x^6}$

# Solutions

53.1. As discussed in the first part of Example 53A on page 1002, $\rho(X)$ is coherent. (E)

53.2.

- Translation invariance.

$$
\rho (X + c) = \frac {\ln \mathbf {E} [ e ^ {\alpha (X + c)} ]}{\alpha} = \frac {\ln e ^ {\alpha c} + \ln \mathbf {E} [ e ^ {\alpha X} ]}{\alpha} = c + \rho (X) \quad \checkmark
$$

- Positive homogeneity.

$$
\rho (c X) = \frac {\ln \mathbf {E} [ e ^ {c \alpha X} ]}{\alpha}
$$

A simple counterexample for $\alpha = 1$ is if $X$ only assumes the values 0 and 1 with probabilities 0.5 and $c = 2$. Then

$$
\rho (2 X) = \ln 0.5 (1 + e ^ {2}) \neq 2 \rho (X) = 2 \ln 0.5 (1 + e) \quad \times
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1038 -->

53. RISK MEASURES AND TAIL WEIGHT

- Subadditivity.

$$
\rho (X + Y) = \frac {\ln \mathbf {E} [ e ^ {\alpha (X + Y)} ]}{\alpha}
$$

If $X$ and $Y$ are independent, then $\rho(X + Y) = \rho(X) + \rho(Y)$. However, if $X$ and $Y$ are not independent, there is no reason $\rho(X + Y) \leq \rho(X) + \rho(Y)$. For example, if we use the counterexample for positive homogeneity for $X$ and let $Y = X$, then $\rho(2X) = \ln 0.5(1 + e^2) = 1.4338 > 2\rho(X) = 2\ln 0.5(1 + e) = 1.2402$. ☐

- Monotonicity. If $X \leq Y$ always, then $e^{\alpha X} \leq e^{\alpha Y}$, from which it follows that $\mathbf{E}[e^{\alpha X}] \leq \mathbf{E}[e^{\alpha Y}]$. ☑

Only translation invariance and monotonicity are satisfied.

53.3. $Y$ is always no greater than $Z$. If monotonicity holds, its risk measure should be no greater than $Z$'s. But $\rho(Z) = 1$, while $\mu_Y = 0.8$ and $\sigma_Y = \sqrt{(0.2)(0.8)} = 0.4$. Now, $0.8 + 0.4k > 1$ if $k > 0.5$, so we need $k \leq 0.5$ for monotonicity. (A)

53.4. You can look this up in the tables.

$$
\operatorname {V a R} _ {0. 9 5} (X) = \theta (- \ln (1 - 0. 9 5)) ^ {1 / \tau} = 5 0 0 (- \ln 0. 0 5) ^ {1 / 2} = \boxed {8 6 5. 4 1} \quad (\mathbf {A})
$$

53.5. We need the $99^{\mathrm{th}}$ percentile of the loss distribution. Let it be $x$. Then

$$
\begin{array}{l} e ^ {- 1 0 0 0 / x} = 0. 9 9 \\ \frac {1 0 0 0}{x} = - \ln 0. 9 9 \\ x = - \frac {1 0 0 0}{\ln 0 . 9 9} = \boxed {9 9, 4 9 9} \\ \end{array}
$$

53.6. The formula for VaR, from the tables, is

$$
\operatorname {V a R} _ {p} (X) = \theta (1 - p) ^ {- 1 / \alpha}
$$

Therefore,

$$
\begin{array}{l} \theta (0. 0 5) ^ {- 1 / \alpha} = 1 1, 0 5 2 \\ \theta (0. 0 1) ^ {- 1 / \alpha} = 3 2, 3 1 7 \\ \end{array}
$$

Dividing the second into the first,

$$
\begin{array}{l} 5 ^ {- 1 / \alpha} = 0. 3 4 1 9 8 7 \\ - \frac {1}{\alpha} \ln 5 = \ln 0. 3 4 1 9 8 7 \\ - \frac {1}{\alpha} \ln 2 = \ln 0. 3 4 1 9 8 7 \left(\frac {\ln 5}{\ln 2}\right) \\ 2 ^ {- 1 / \alpha} = 0. 3 4 1 9 8 7 ^ {\ln 5 / \ln 2} = 0. 6 2 9 9 5 4 \\ \end{array}
$$

It follows that the VaR at $99.5\%$ is

$$
\begin{array}{l} \operatorname {V a R} _ {0. 9 9 5} (X) = \theta (0. 0 0 5) ^ {- 1 / \alpha} \\ = \frac {\theta (0 . 0 1) ^ {- 1 / \alpha}}{2 ^ {- 1 / \alpha}} \\ = \frac {3 2 , 3 1 7}{0 . 6 2 9 9 5 4} = \boxed {5 1, 3 0 1} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1039 -->

EXERCISE SOLUTIONS FOR LESSON 53
1017

53.7. We need the $99^{\text{th}}$ percentile of the mixture. The survival function of the mixture is the weighted average of the survival functions of the components. The survival function is 0.01 when the cumulative distribution function is 0.99. Letting $x$ be the $99^{\text{th}}$ percentile,

$$
S(x) = 0.5 \left(\frac{1000}{1000 + x}\right) + 0.5 \left(\frac{1000}{1000 + x}\right)^2 = 0.01
$$

For convenience, let $y = 1000 / (1000 + x)$.

$$
\begin{array}{l}
0.5y^2 + 0.5y = 0.01 \\
y^2 + y - 0.02 = 0 \\
\end{array}
$$

$$
y = \frac{-1 + \sqrt{1 + 0.08}}{2} = 0.01961524
$$

$y$ must be positive, so we reject the negative solution to the quadratic.

$$
\begin{array}{l}
\frac{1000}{1000 + x} = 0.01961524 \\
x = \frac{1000}{0.01961524} - 1000 = \boxed{49,980.76} \\
\end{array}
$$

53.8. We set the survival function of the mixture equal to 0.05.

$$
\begin{array}{l}
0.5e^{-x/500} + 0.5e^{-(x-500)/500} = 0.05 \\
e^{-x/500} + e^{500/500}e^{-x/500} = 0.1 \\
e^{-x/500}(1 + e^1) = 0.1 \\
e^{-x/500} = \frac{0.1}{1 + e^1} = 0.02689 \\
x = -500 \ln 0.02689 = \boxed{1807.92} \quad \text{(E)} \\
\end{array}
$$

53.9. The density function for this beta is $f(x) = 2x / 1000^2$, $0 \leq x \leq 1000$. First we calculate the $90^{\text{th}}$ percentile.

$$
\begin{array}{l}
F(x) = \int_0^x \frac{2u \, \mathrm{d}u}{1000^2} = \left(\frac{x}{1000}\right)^2 = 0.9 \\
x = 1000\sqrt{0.9} \\
\end{array}
$$

The partial expectation above $x = 1000\sqrt{0.9}$ is

$$
\begin{array}{l}
(1 - p) \operatorname{TVaR}_{0.9}(X) = \int_x^{1000} \frac{2u^2 \, \mathrm{d}u}{1000^2} \\
= \left. \frac{2u^3}{3(1000^2)} \right|_x^{1000} \\
= \frac{2000(1 - 0.9^{3/2})}{3} = 97.4567 \\
\end{array}
$$

Dividing by $1 - p = 0.1$, we get 974.567.

The same result could be obtained using equation (53.2). The $100y^{\text{th}}$ percentile is

$$
F(x) = \left(\frac{x}{1000}\right)^2 = y
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1040 -->

53. RISK MEASURES AND TAIL WEIGHT

$$
x = 1000\sqrt{y}
$$

and integrating this,

$$
(1 - p) \operatorname{TVaR}_{0.9}(X) = 1000 \int_{0.9}^{1} \sqrt{y} \, \mathrm{d}y = 1000 \left. \frac{2}{3} y^{3/2} \right|_{0.9}^{1} = \frac{2000 (1 - 0.9^{3/2})}{3}
$$

as above.

53.10. By formula (53.6),

$$
\begin{aligned}
\operatorname{TVaR}_{0.9}(X) &amp;= e^{\mu + 0.5\sigma^2} \left( \frac{\Phi(\sigma - z_{0.9})}{0.1} \right) \\
&amp;= 10 e^{5 + 0.5(2)^2} \Phi(2 - 1.282) \\
&amp;= 10,966 \Phi(0.72) = \boxed{8380}
\end{aligned}
$$

53.11. Let $X$ be annual losses.

If we wish to do this by first principles, our first task is to calculate the $65^{\text{th}}$ percentile of $X$. The second moment is $\mathbf{E}[X^2] = \operatorname{Var}(X) + \mathbf{E}[X]^2 = 20,000 + 100^2 = 30,000$. We back out the Pareto parameters.

$$
\mathbf{E}[X] = \frac{\theta}{\alpha - 1} = 100
$$

$$
\mathbf{E}[X^2] = \frac{2\theta^2}{(\alpha - 1)(\alpha - 2)} = 30,000
$$

Dividing the square of the first into the second,

$$
\begin{aligned}
\frac{2(\alpha - 1)}{\alpha - 2} &amp;= 3 \\
3\alpha - 6 &amp;= 2\alpha - 2 \\
\alpha &amp;= 4
\end{aligned}
$$

From the equation for $\mathbf{E}[X]$,

$$
\frac{\theta}{4 - 1} = 100
$$

$$
\theta = 300
$$

The $65^{\text{th}}$ percentile is $x$ such that $F(x) = 0.65$ or $S(x) = 0.35$.

$$
S(x) = \left( \frac{300}{300 + x} \right)^4 = 0.35
$$

$$
\frac{300}{300 + x} = 0.35^{1/4}
$$

$$
x = \frac{300}{0.35^{1/4}} - 300 = 90.0356
$$

For a Pareto, the mean excess loss is $e(x) = (\theta + x) / (\alpha - 1)$. The TVaR is $x + e(x)$. Here we have

$$
\operatorname{TVaR}_{0.65}(X) = 90.0356 + \frac{300 + 90.0356}{3} = \boxed{220.047}
$$

To do this using formula (53.4), we would back out $\alpha$ and then have

$$
\operatorname{TVaR}_{0.65}(X) = 100 \left(1 + \frac{4 \left(1 - \sqrt[4]{0.35}\right)}{\sqrt[4]{0.35}}\right) = 220.047
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1041 -->

EXERCISE SOLUTIONS FOR LESSON 53
1019

53.12. Let's call the security level $p$. By equation (53.4),

$$
\begin{array}{l}
100 \left(1 + \frac{2(1 - \sqrt{1 - p})}{\sqrt{1 - p}}\right) = 1900 \\
\frac{2(1 - \sqrt{1 - p})}{\sqrt{1 - p}} = 18 \\
1 - \sqrt{1 - p} = 9\sqrt{1 - p} \\
\sqrt{1 - p} = 0.1 \\
1 - p = 0.1^2 = 0.01 \\
p = \boxed{0.99}
\end{array}
$$

53.13. The VaR at $99\%$ is $\exp(\mu + z_{0.99}\sigma) = \exp(3 + 2.326(2)) = e^{7.652} = 2105$. Then

$$
\begin{array}{l}
\mathbf{E}[X] = e^{3 + 0.5(2^2)} = 148.4 \\
\mathbf{E}[X \wedge 2105] = 148.4 \Phi\left(\frac{\ln 2105 - 3 - 2^2}{2}\right) + 0.01(2105) \\
= 148.4 \Phi(0.33) + 21.05 \\
= 148.4(0.6293) + 21.05 = 114.4
\end{array}
$$

Then

$$
\mathrm{TVaR}_{0.99}(X) = 2105 + \frac{148.4 - 114.4}{0.01} = 2105 + 3400 = \boxed{5505} \quad (\mathbf{C})
$$

53.14. By equation (53.7),

$$
\mathrm{TVaR}_{0.9}(X) = \mu + \sigma\left(\frac{\phi(z_{0.9})}{0.1}\right)
$$

while $\mathrm{VaR}_p(X) = \mu + \sigma z_p$. So we can ignore $\mu$ and $\sigma$ and set $z_p = \phi(z_{0.9}) / 0.1$.

$$
\begin{array}{l}
\frac{\phi(z_{0.9})}{0.1} = \frac{e^{-1.282^2/2}}{0.1\sqrt{2\pi}} = \frac{0.4397}{0.2507} = 1.7540 \\
z_p = 1.7540 \\
p = \Phi(1.75) = \boxed{0.9599}
\end{array}
$$

53.15. $\mathrm{TVaR}_{0.95}(X) = \mathrm{VaR}_{0.95}(X) + e_{\mathrm{VaR}_{0.95}(X)}$. But for an exponential, mean excess loss $e(x) = \theta$ regardless of $x$. So $\mathrm{TVaR}_{0.95}(X) = \mathrm{VaR}_{0.95}(X) + \theta$ and the difference is $\theta = \boxed{1000}$.

53.16. As we saw in the previous exercise, we can equivalently calculate the absolute difference between the $\mathrm{VaR}_{0.99}(X)$ and $\mathrm{VaR}_{0.95}(X)$, since $\mathrm{TVaR}_p(X)$ is always the $p^{\text{th}}$ quantile plus 1000. The $p^{\text{th}}$ quantile $\mathrm{VaR}_p(X)$ is

$$
\begin{array}{l}
e^{-\mathrm{VaR}_p(X)/1000} = 1 - p \\
\mathrm{VaR}_p(X) = -1000 \ln(1 - p) \\
\mathrm{VaR}_{0.95}(X) = -1000 \ln(0.05) = 2995.73 \\
\mathrm{VaR}_{0.99}(X) = -1000 \ln(0.01) = 4605.17
\end{array}
$$

The difference is $4605.17 - 2995.73 = \boxed{1609.44}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1042 -->

53. RISK MEASURES AND TAIL WEIGHT

53.17. We calculate $k_{p} = \phi (z_{p}) / (1 - p)$ for $p = 0.5, 0.8, 0.9$.

$$
k_{0.5} = \frac{\phi(z_{0.5})}{0.5} = \frac{e^{-0^{2}/2}}{0.5\sqrt{2\pi}} = 0.7979
$$

$$
k_{0.8} = \frac{\phi(z_{0.8})}{0.2} = \frac{e^{-0.842^{2}/2}}{0.2\sqrt{2\pi}} = 1.3994
$$

$$
k_{0.9} = \frac{\phi(z_{0.9})}{0.1} = \frac{e^{-1.282^{2}/2}}{0.1\sqrt{2\pi}} = 1.7540
$$

From equation (53.7), $\mathrm{TVaR}_p(X) = \mu + k_p\sigma$. It follows that

$$
\sigma = \frac{\mathrm{TVaR}_{0.9}(X) - \mathrm{TVaR}_{0.5}(X)}{k_{0.9} - k_{0.5}} = \frac{\mathrm{TVaR}_{0.8}(X) - \mathrm{TVaR}_{0.5}(X)}{k_{0.8} - k_{0.5}}
$$

so

$$
\begin{array}{l}
\mathrm{TVaR}_{0.9}(X) = \mathrm{TVaR}_{0.5}(X) + \left(\mathrm{TVaR}_{0.8}(X) - \mathrm{TVaR}_{0.5}(X)\right) \left(\frac{k_{0.9} - k_{0.5}}{k_{0.8} - k_{0.5}}\right) \\
= 67.55 + (80.79 - 67.55) \left(\frac{1.7540 - 0.7979}{1.3994 - 0.7979}\right) = \boxed{88.55}
\end{array}
$$

53.18. The survival function is developed as follows:

$$
\begin{array}{l}
H(x) = \int_{0}^{x} h(u) \, \mathrm{d}u = \int_{0}^{x} \frac{\alpha}{\ln(100 + u)} = \left. \alpha \ln(100 + u) \right|_{0}^{x} = \alpha \ln \frac{100 + x}{100} \\
S(x) = e^{-H(x)} = \left(\frac{100}{100 + x}\right)^{\alpha}
\end{array}
$$

We recognize this as a two-parameter Pareto with $\theta = 100$. Since $\mathbf{E}[X] = 50$, then $\theta / (\alpha - 1) = 50$, so $\alpha = 3$. Using the tables,

$$
\begin{array}{l}
\mathrm{VaR}_{0.9}(X) = 100 \left(0.1^{-1/3} - 1\right) = 115.44 \\
\mathrm{TVaR}_{0.9}(X) = 115.44 + \frac{100 + 115.44}{2} = \boxed{223.17} \tag{A}
\end{array}
$$

53.19.

I. The loglogistic distribution only has some positive moments and the gamma has all, so I is true. ☑
II. The paralogistic distribution only has some positive moments and the lognormal has all, so II is true. ☑
III. The inverse exponential distribution has no $k^{\text{th}}$ moments for $k \geq 1$ and the exponential has all, so III is true. ☑

(E)

53.20. The inverse gamma distribution has positive moments for $k < \alpha$, which here means $k < 3$. The inverse Weibull distribution has positive moments for $k < \tau$, which here means $k < 2$. The paralogistic distribution has positive moments for $k < \alpha^2$, which here means $k < 4$. $\boxed{\mathrm{III} < \mathrm{I} < \mathrm{II}}$

53.21. A Pareto distribution would be appropriate for the limit of the mean excess loss as the deductible goes to infinity. (C) is a Pareto density with $\alpha = 5$ and $\theta = 10$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1043 -->

QUIZ SOLUTIONS FOR LESSON 53
1021

# Quiz Solutions

53-1. By the Pareto formula that we developed, the $99^{\text{th}}$ percentile of the Pareto is $1000(1 - \sqrt{0.01}) / \sqrt{0.01} = 9000$. After deducting 2000, the VaR is 7000.

53-2. From the tables,

$$
\mathrm{VaR}_p(X) = \theta\left((1 - p)^{-1/\alpha} - 1\right)^{1/\alpha}
$$

Substituting $p = 0.99$, $\alpha = 2$, $\theta = 1000$,

$$
\mathrm{VaR}_{0.99}(X) = 1000(0.01^{-1/2} - 1)^{1/2} = \boxed{3000}
$$

Or from basic principles:

We want the $99^{\text{th}}$ percentile, so set $F(x) = 0.99$ and solve for $x$.

$$
\begin{array}{l}
1 - \left(\frac{1}{1 + (x/1000)^2}\right)^2 = 0.99 \\
\frac{1}{1 + (x/1000)^2} = \sqrt{0.01} = 0.1 \\
1 + \left(\frac{x}{1000}\right)^2 = 10 \\
\frac{x}{1000} = \sqrt{9} = 3 \\
x = \boxed{3000}
\end{array}
$$

53-3. From the tables,

$$
\mathrm{TVaR}_p(X) = \frac{\alpha\theta(1 - p)^{-1/\alpha}}{\alpha - 1}
$$

Substituting $p = 0.65$, $\alpha = 3$, and $\theta = 10$,

$$
\mathrm{TVaR}_{0.65}(X) = \frac{30(0.35)^{-1/3}}{2} = \boxed{21.2847}
$$

Or from first principles:

The $65^{\text{th}}$ percentile is $x$ such that

$$
\begin{array}{l}
\left(\frac{10}{x}\right)^3 = 0.35 \\
x = \frac{10}{\sqrt[4]{0.35}} = 14.1898
\end{array}
$$

For a single-parameter Pareto, $e(x) = x / (\alpha - 1)$, which is $14.1898 / 2 = 7.0949$ here. So $\mathrm{TVaR}_{0.65}(X) = 14.1898 + 7.0949 = \boxed{21.2848}$.

![img-5.jpeg](_assets/Lesson 53 - Risk Measures and Tail Weight/p1043-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1044 -->

^{}[]
