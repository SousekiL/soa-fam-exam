<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 2 Parametric Distributions -->



<!-- page 51 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 2

## Parametric Distributions

Reading: Loss Models Fifth Edition 4, 5.3—5.4

A parametric distribution is one that is defined by a fixed number of parameters. Examples of parametric distributions are the exponential distribution (parameter $\theta$) and the Pareto distribution (parameters $\alpha, \theta$). Any distribution listed in the Loss Models appendix is parametric.

The alternative to a parametric distribution is a data-dependent distribution. A data-dependent distribution is one where the specification requires at least as many "parameters" as the number of data points in the sample used to create it; the bigger the sample, the more "parameters".

It is common to use parametric distributions for short term insurance claim counts (frequency) and loss size (severity). Parametric distributions have many advantages. One of the advantages of parametric distributions which makes them so useful for severity is that they handle inflation easily.

## 2.1 Scaling

A parametric distribution is a member of a scale family if any positive multiple of the random variable has the same form. In other words, the distribution function of $cX$, for $c$ a positive constant, is of the same form as the distribution function of $X$, but with different values for the parameters. Sometimes the distribution can be parametrized in such a way that only one parameter of $cX$ has a value different from the parameters of $X$. If the distribution is parametrized in this fashion, so that the only parameter of $cX$ having a different value from $X$ is $\theta$, and the value of $\theta$ for $cX$ is $c$ times the value of $\theta$ for $X$, then $\theta$ is called a scale parameter.

All of the continuous distributions in the tables (Appendix A) are scale families. The parametrizations given in the tables are often different from those you would find in other sources, such as your probability textbook. They are parametrized so that $\theta$ is the scale parameter. Thus when you are given that a random variable has any distribution in the appendix and you are given the parameters, it is easy to determine the distribution of a multiple of the random variable.

The only distributions not parametrized with a scale parameter are the lognormal and the inverse Gaussian. Even though the inverse Gaussian has $\theta$ as a parameter, it is not a scale parameter. The parametrization for the lognormal given in the tables is the traditional one. If you need to scale a lognormal, proceed as follows: if $X$ is lognormal with parameters $(\mu, \sigma)$, then $cX$ is lognormal with parameters $(\mu + \ln c, \sigma)$.

To scale a random variable not in the tables, you'd reason as follows. Let $Y = cX$, $c > 0$. Then

$$
F_Y(y) = \Pr(Y \leq y) = \Pr(cX \leq y) = \Pr\left(X \leq \frac{y}{c}\right) = F_X\left(\frac{y}{c}\right)
$$

One use of scaling is in handling inflation. In fact, handling inflation is the only topic in this lesson that is commonly tested directly. If loss sizes are inflated by $100r\%$, the inflated loss variable $Y$ will be $(1 + r)X$, where $X$ is the pre-inflation loss variable. For a scale family with a scale parameter, you just multiply $\theta$ by $(1 + r)$ to obtain the new distribution.

**EXAMPLE 2A** Claim sizes expressed in dollars follow a two-parameter Pareto distribution with parameters $\alpha = 5$ and $\theta = 90$. A euro is worth $1.50.

Calculate the probability that a claim will be for 20 euros or less.

**SOLUTION**: If claim sizes in dollars are $X$, then claim sizes in euros are $Y = X / 1.5$. The resulting euro-based random variable $Y$ for claim size will be Pareto with $\alpha = 5$, $\theta = 90 / 1.5 = 60$. The probability that a claim will be no more



<!-- page 52 -->

than 20 euros is

$\Pr(Y\leq 20)=F_{Y}(20)=1-\left(\frac{60}{60+20}\right)^{5}=\boxed{0.7627}$ ∎

###### Example 2B

Claim sizes in 2022 follow a lognormal distribution with parameters $\mu=4.5$ and $\sigma=2$. Claim sizes grow at 6% uniform inflation during 2023 and 2024.

Calculate $f(1000)$, the probability density function at 1000, of the claim size distribution in 2024.

Solution: If $X$ is the claim size random variable in 2022, then $Y=1.06^{2}X$ is the revised variable in 2024. The revised lognormal distribution of $Y$ has parameters $\mu=4.5+2\ln 1.06$ and $\sigma=2$. The probability density function at 1000 is

$f_{Y}(1000)$ $=\frac{1}{\sigma(1000)\sqrt{2\pi}}e^{-(\ln 1000-\mu)^{2}/2\sigma^{2}}$
$=\frac{1}{(2)(1000)\sqrt{2\pi}}e^{-[\ln 1000-(4.5+2\ln 1.06)]^{2}/2(2^{2})}$
$=(0.000199471)(0.518814)=\boxed{0.0001035}$ ∎

###### Example 2C

Claim sizes expressed in dollars follow a lognormal distribution with parameters $\mu=3$ and $\sigma=2$. A euro is worth $1.50.

Calculate the probability that a claim will be for 100 euros or less.

Solution: If claim sizes in dollars are $X$, then claim sizes in euros are $Y=X/1.5$. As discussed above, the distribution of claim sizes in euros is lognormal with parameters $\mu=3-\ln 1.5$ and $\sigma=2$. Then

$F_{Y}(100)=\Phi\left(\frac{\ln 100-3+\ln 1.5}{2}\right)=\Phi(1.01)=\boxed{0.8438}$ ∎

###### Example 2D

Claim sizes $X$ initially follow a distribution with distribution function:

$F_{X}(x)=1-\frac{1}{e^{0.01x}(1+0.01x)}\qquad x>0$

Claim sizes are inflated by 50% uniformly.

Calculate the probability that a claim will be for 60 or less after inflation.

Solution: Let $Y$ be the increased claim size. Then $Y=1.5X$, so $\Pr(Y\leq 60)=\Pr(X\leq 60/1.5)=F_{X}(40)$.

$F_{X}(40)=1-\frac{1}{1.4e^{0.4}}=\boxed{0.5212}$ ∎

### 2.2 Common parametric distributions

The tables provide a lot of information about the distributions, but if you don’t recognize the distribution, you won’t know to use the table. Therefore, it is a good idea to be familiar with the common distributions.

You should familiarize yourself with the *form* of each distribution, but not necessarily the constants. The constant is forced so that the density function will integrate to 1. If you know which distribution you are dealing with, you can figure out the constant. To emphasize this point, in the following discussion, we will use the letter $c$ for constants rather than spelling out what the constants are. You are not trying to recognize the constant; you are trying to recognize the form.

We will mention the means and variances or second moments of the distributions. You need not memorize any of these. The tables give you the raw moments. You can calculate the variance as $\mathbf{E}[X^{2}]-\mathbf{E}[X]^{2}$. However, for



<!-- page 53 -->

2.2. COMMON PARAMETRIC DISTRIBUTIONS

The gamma function

The gamma function $\Gamma(x)$ is a generalization to real numbers of the factorial function, defined by

$$
\Gamma(x) = \int_{0}^{\infty} u^{x-1} e^{-u} \, \mathrm{d}u
$$

For positive integers $n$,

$$
\Gamma(n) = (n - 1)!
$$

The most important relationship for $\Gamma(x)$ that you should know is

$$
\Gamma(x + 1) = x \Gamma(x)
$$

for any real number $x$.

EXAMPLE 2E * Evaluate $\frac{\Gamma(8.5)}{\Gamma(6.5)}$.

SOLUTION:

$$
\frac{\Gamma(8.5)}{\Gamma(6.5)} = \left(\frac{\Gamma(8.5)}{\Gamma(7.5)}\right) \left(\frac{\Gamma(7.5)}{\Gamma(6.5)}\right) = (7.5)(6.5) = \boxed{48.75}
$$

frequently used distributions, you may want to memorize the mean and variance to save yourself some time when working out questions.

We will graph the distributions. You are not responsible for graphs, but they may help you understand the distributions.

The tables occasionally use the gamma function $\Gamma(x)$ in the formulas for the moments. You should have a basic knowledge of the gamma function; if you are not familiar with this function, see the sidebar. The tables also define and use the incomplete gamma and incomplete beta functions, but you can get by without knowing them.¹

## 2.2.1 Uniform

A uniform distribution has a constant density on $[d, u]$:

$$
f(x; d, u) = \frac{1}{u - d} \quad d \leq x \leq u
$$

$$
F(x; d, u) = \begin{cases}
0 &amp; x \leq d \\
\frac{x - d}{u - d} &amp; d \leq x \leq u \\
1 &amp; x \geq u
\end{cases}
$$

You recognize a uniform distribution both by its finite support² and by the lack of an $x$ in the density function.

Its moments are

$$
\mathbf{E}[X] = \frac{d + u}{2}
$$

$$
\operatorname{Var}(X) = \frac{(u - d)^2}{12}
$$

¹But Excel provides these functions. if you are taking Exam ASTAM, an exam that provides you with a spreadsheet, you may need to use these functions.

²“Support” is the range of values for which the probability density function is nonzero.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 54 -->

Its mean, median, and midrange are equal. The best way to calculate the second moment is to add up the variance and the square of the mean. However, some students prefer to use the following easy-to-derive formula:

$\mathbf{E}[X^{2}]=\frac{1}{u-d}\int_{d}^{u}x^{2}\,\mathrm{d}x=\frac{u^{3}-d^{3}}{3(u-d)}=\frac{u^{2}+ud+d^{2}}{3}$ (2.1)

If $d=0$, then the formula reduces to $u^{2}/3$.

The uniform distribution is not directly in the tables, so I recommend you memorize the formulas for mean and variance. However, if $d=0$, then the uniform distribution is a special case of a beta distribution with $\theta=u$, $a=1$, $b=1$.

#### 2.2.2 Beta

The probability density function of a beta distribution with $\theta=1$ has the form

$f(x;a,b)=cx^{a-1}(1-x)^{b-1}\qquad 0\leq x\leq 1$

The parameters $a$ and $b$ must be positive. They may equal 1, in which case the corresponding factor is missing from the density function. Thus if $a=b=1$, the beta distribution is a uniform distribution.

You recognize a beta distribution both by its finite support—it’s the only common distribution for which the density is nonzero only on a finite range of values—and by factors with $x$ and $1-x$ raised to powers and no other use of $x$ in the density function.

If $\theta$ is arbitrary, then the form of the probability density function is

$f(x;a,b,\theta)=cx^{a-1}(\theta-x)^{b-1}\qquad 0\leq x\leq\theta$

The distribution function can be evaluated if $a$ or $b$ is an integer. The moments are

$\mathbf{E}[X]$ $=\frac{\theta a}{a+b}$
$\mathrm{Var}(X)$ $=\frac{\theta^{2}ab}{(a+b)^{2}(a+b+1)}$

The mode is $\theta(a-1)/(a+b-2)$ when $a$ and $b$ are both greater than 1, but you are not responsible for this fact.

Figure 2.1 graphs four beta distributions with $\theta=1$ all having mean $2/3$. You can see how the distribution becomes more peaked and normal looking as $a$ and $b$ increase.

#### 2.2.3 Exponential

The probability density function of an exponential distribution has the form

$f(x;\theta)=ce^{-x/\theta}\qquad x\geq 0$

$\theta$ must be positive.

You recognize an exponential distribution when the density function has $e$ raised to a multiple of $x$, and no other use of $x$.

The distribution function is easily evaluated. The moments are:

$\mathbf{E}[X]$ $=\theta$
$\mathrm{Var}(X)$ $=\theta^{2}$

Figure 2.2 graphs three exponential distributions. The higher the parameter, the more weight placed on higher numbers.



<!-- page 55 -->

2.2. COMMON PARAMETRIC DISTRIBUTIONS

![img-0.jpeg](_assets/Lesson 02 - Parametric Distributions/p55-i0-img-0.jpeg)
Figure 2.1: Probability density function of four beta distributions with  $\theta = 1$  and mean  $2/3$

![img-1.jpeg](_assets/Lesson 02 - Parametric Distributions/p55-i1-img-1.jpeg)
Figure 2.2: Probability density function of three exponential distributions

# 2.2.4 Weibull

A Weibull distribution is a transformed exponential distribution. If  $Y$  is exponential with mean  $\mu$ , then  $X = Y^{1 / \tau}$  is Weibull with parameters  $\theta = \mu^{1 / \tau}$  and  $\tau$ . An exponential is a special case of a Weibull with  $\tau = 1$ .

The form of the density function is

$$
f (x; \tau , \theta) = c x ^ {\tau - 1} e ^ {- (x / \theta) ^ {\tau}} \quad x \geq 0
$$

Both parameters must be positive.

You recognize a Weibull distribution when the density function has  $e$  raised to a multiple of a power of  $x$ , and in addition has a corresponding power of  $x$ , one lower than the power in the exponential, as a factor.

The distribution function is easily evaluated, but the moments require evaluating the gamma function, which usually requires numerical techniques. The moments are

$$
\mathbf {E} [ X ] = \theta \Gamma (1 + 1 / \tau)
$$

$$
\mathbf {E} [ X ^ {2} ] = \theta^ {2} \Gamma (1 + 2 / \tau)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 56 -->

2. PARAMETRIC DISTRIBUTIONS

![img-2.jpeg](_assets/Lesson 02 - Parametric Distributions/p56-i0-img-2.jpeg)
Figure 2.3: Probability density function of three Weibull distributions with mean 50

Figure 2.3 graphs three Weibull distributions with mean 50. The distribution has a non-zero mode when  $\tau > 1$ . Notice that the distribution with  $\tau = 0.5$  puts a lot of weight on small numbers. To make up for this, it will also have to put higher weight than the other two distributions on very large numbers, so although it's not shown, its graph will cross the other two graphs for high  $x$

# 2.2.5 Gamma

The form of the density function of a gamma distribution is

$$
f (x; \alpha , \theta) = c x ^ {\alpha - 1} e ^ {- x / \theta} \quad x \geq 0
$$

Both parameters must be positive.

When  $\alpha$  is an integer, a gamma random variable with parameters  $\alpha$  and  $\theta$  is the sum of  $\alpha$  independent exponential random variables with parameter  $\theta$ . In particular, when  $\alpha = 1$ , the gamma random variable is exponential. The gamma distribution is called an Erlang distribution when  $\alpha$  is an integer.

You recognize a gamma distribution when the density function has  $e$  raised to a multiple of  $x$ , and in addition has  $x$  raised to a power. Contrast this with a Weibull, where  $e$  is raised to a multiple of a power of  $x$ .

The distribution function may be evaluated if  $\alpha$  is an integer; otherwise numerical techniques are needed. However, the moments are easily evaluated:

$$
\mathbf {E} [ X ] = \alpha \theta
$$

$$
\operatorname {V a r} (X) = \alpha \theta^ {2}
$$

Figure 2.4 graphs three gamma distributions with mean 50. As  $\alpha$  goes to infinity, the graph's peak narrows and the distribution converges to a normal distribution.

The gamma distribution is one of the few for which the moment generating function has a closed form. In particular, the moment generating function of an exponential has a closed form. The only other distributions in the tables with closed form moment generating functions are the normal distribution (not actually in the tables, but the formula for the lognormal moments is the MGF of a normal) and the inverse Gaussian.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 57 -->

2.2. COMMON PARAMETRIC DISTRIBUTIONS

![img-3.jpeg](_assets/Lesson 02 - Parametric Distributions/p57-i0-img-3.jpeg)
Figure 2.4: Probability density function of three gamma distributions with mean 50

# 2.2.6 Pareto

When we say "Pareto", we mean a two-parameter Pareto. On recent exams, they write out "two-parameter" to make it clear, but on older exams, you will often find the word "Pareto" with no qualifier. It always refers to a two-parameter Pareto, not a single-parameter Pareto.

The form of the density function of a two-parameter Pareto is

$$
f (x) = \frac {c}{(\theta + x) ^ {\alpha + 1}} \quad x \geq 0
$$

Both parameters must be positive.

You recognize a Pareto when the density function has a denominator with  $x$  plus a constant raised to a power.

The distribution function is easily evaluated. The moments are

$$
\mathbf {E} [ X ] = \frac {\theta}{\alpha - 1} \quad \alpha > 1
$$

$$
\mathbf {E} [ X ^ {2} ] = \frac {2 \theta^ {2}}{(\alpha - 1) (\alpha - 2)} \quad \alpha > 2
$$

When  $\alpha$  does not satisfy these conditions, the corresponding moments don't exist.

A shortcut formula for the variance of a Pareto is

$$
\operatorname {V a r} (X) = \mathbf {E} [ X ] ^ {2} \left(\frac {\alpha}{\alpha - 2}\right)
$$

Figure 2.5 graphs three Pareto distributions, one with  $\alpha < 1$  and the other two with mean 50. Although the one with  $\alpha = 0.5$  puts higher weight on small numbers than the other two, its mean is infinite; it puts higher weight on large numbers than the other two, and its graph eventually crosses the other two as  $x \to \infty$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 58 -->

2. PARAMETRIC DISTRIBUTIONS

![img-4.jpeg](_assets/Lesson 02 - Parametric Distributions/p58-i0-img-4.jpeg)
Figure 2.5: Probability density function of three Pareto distributions

# 2.2.7 Single-parameter Pareto

The form of the density function of a single-parameter Pareto is

$$
f (x) = \frac {c}{x ^ {\alpha + 1}} \quad x \geq \theta
$$

$\alpha$  must be positive.  $\theta$  is not considered a parameter since it must be selected in advance, based on what you want the range to be.

You recognize a single-parameter Pareto by the range of nonzero values for its density function—unlike most other distributions, this range does not start at 0—and by the form of the density function, which has a denominator with  $x$  raised to a power. A beta distribution may also have  $x$  raised to a negative power, but its density function is 0 above a finite number.

A single-parameter Pareto  $X$  is a two-parameter Pareto  $Y$  shifted by  $\theta$ :  $X = Y + \theta$ . Thus it has the same variance, and the mean is  $\theta$  greater than the mean of a two-parameter Pareto with the same parameters.

$$
\mathbf {E} [ X ] = \frac {\alpha \theta}{\alpha - 1} \quad \alpha > 1
$$

$$
\mathbf {E} [ X ^ {2} ] = \frac {\alpha \theta^ {2}}{\alpha - 2} \quad \alpha > 2
$$

# 2.2.8 Lognormal

The form of the density function of a lognormal distribution is

$$
f (x) = \frac {c e ^ {- (\ln x - \mu) ^ {2} / 2 \sigma^ {2}}}{x} \quad x > 0
$$

$\sigma$  must be nonnegative.

You recognize a lognormal by the  $\ln x$  in the exponent.

If  $Y$  is normal, then  $X = e^{Y}$  is lognormal with the same parameters  $\mu$  and  $\sigma$ . Thus, to calculate the distribution function, use

$$
F _ {X} (x) = F _ {Y} (\ln x) = \Phi \left(\frac {\ln x - \mu}{\sigma}\right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 59 -->

2.3. THE LINEAR EXPONENTIAL FAMILY

![img-5.jpeg](_assets/Lesson 02 - Parametric Distributions/p59-i0-img-5.jpeg)
Figure 2.6: Probability density function of three lognormal distributions with mean 50

where  $\Phi (x)$  is the standard normal distribution function, for which you are given tables. The moments of a lognormal are

$$
\mathbf {E} [ X ] = e ^ {\mu + 0. 5 \sigma^ {2}}
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = e ^ {2 \mu + 2 \sigma^ {2}}
$$

More generally,  $\mathbf{E}[X^k] = \mathbf{E}[e^{kY}] = M_Y(k)$ , where  $M_Y(k)$  is the moment generating function of the corresponding normal distribution.

Figure 2.6 graphs three lognormals with mean 50. The mode is  $\exp (\mu -\sigma^2)$ , as stated in the tables. For  $\mu = 2$ , the mode is off the graph. As  $\sigma$  gets lower, the distribution flattens out.

Table 2.1 is a summary of the forms of probability density functions for common distributions.

# 2.3 The linear exponential family

The following material is based on Loss Models 5.4 which is on the syllabus. It won't play any role in this course, but the linear exponential family is commonly used for generalized linear models $^3$ , which you'll study when working on Exam SRM. I doubt anything in this section will be tested on directly, so you may skip it.

A set of parametric distributions is in the linear exponential family if it can be parametrized with a parameter  $\theta$  in such a way that in its density function, the only interaction between  $\theta$  and  $x$  is in the exponent of  $e$ , which is  $x$  times a function of  $\theta$ . In other words, its density function  $f(x; \theta)$  can be expressed as

$$
f (x; \theta) = \frac {p (x) e ^ {r (\theta) x}}{q (\theta)}
$$

The set may have other parameters.  $q(\theta)$  is the normalizing constant which makes the integral of  $f$  equal to 1.  $r(\theta)$  is called the canonical parameter of the distribution.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 60 -->

2. PARAMETRIC DISTRIBUTIONS

Table 2.1: Forms of probability density functions for common distributions

|  Distribution | Probability density function  |   |
| --- | --- | --- |
|  Uniform | c | d ≤ x ≤ u  |
|  Beta | cxa-1(θ-x)b-1 | 0 ≤ x ≤ θ  |
|  Exponential | ce-x/θ | x ≥ 0  |
|  Weibull | cxτ-1e-xτ/θτ | x ≥ 0  |
|  Gamma | cxa-1e-x/θ | x ≥ 0  |
|  Pareto | c/(x+θ)a+1 | x ≥ 0  |
|  Single-parameter Pareto | c/xa+1 | x ≥ θ  |
|  Lognormal | ce-(ln x-μ)2/2σ2/x | x > 0  |

Examples of the linear exponential family are:

Gamma distribution The pdf is

$$
f (x; \mu , \sigma) = \frac {x ^ {\alpha - 1} e ^ {- x / \theta}}{\Gamma (\alpha) \theta^ {\alpha}}
$$

Let  $r(\theta) = -1 / \theta$ ,  $p(x) = x^{\alpha - 1}$ , and  $q(\theta) = \Gamma(\alpha)\theta^{\alpha}$ .

Normal distribution The pdf is

$$
f (x; \theta) = \frac {e ^ {- (x - \mu) ^ {2} / 2 \sigma^ {2}}}{\sigma \sqrt {2 \pi}}
$$

Let  $\theta = \mu$ . The denominator of the pdf does not have  $x$  or  $\theta$  so it can go into  $q(\theta)$  or into  $p(x)$ . The exponent can be expanded into

$$
- \frac {x ^ {2}}{2 \sigma^ {2}} + \frac {x \theta}{\sigma^ {2}} - \frac {\theta^ {2}}{2 \sigma^ {2}}
$$

and only the second summand involves both  $x$  and  $\theta$ , and  $x$  appears to the first power. Thus we can set  $p(x) = e^{-x^2 / 2\sigma^2}$ ,  $r(\theta) = \theta / \sigma^2$ , and  $q(\theta) = e^{\theta^2 / 2\sigma^2}\sigma \sqrt{2\pi}$ .

Discrete distributions are in the linear exponential family if we can express the probability function in the linear exponential form.

Poisson distribution For a Poisson distribution, the probability function is

$$
f (x; \lambda) = e ^ {- \lambda} \frac {\lambda^ {x}}{x !} = e ^ {- \lambda} \frac {e ^ {x \ln \lambda}}{x !}
$$

We can let  $\theta = \lambda$ , and then  $p(x) = 1 / x!$ ,  $r(\theta) = \ln \theta$ , and  $q(\theta) = e^{\theta}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 61 -->

2.4. LIMITING DISTRIBUTIONS
39

The textbook develops the following formulas for the mean and variance of a distribution from the linear exponential family:

$$
\mathbf {E} [ X ] = \mu (\theta) = \frac {q ^ {\prime} (\theta)}{r ^ {\prime} (\theta) q (\theta)} = \frac {\left(\ln q (\theta)\right) ^ {\prime}}{r ^ {\prime} (\theta)}
$$

$$
\operatorname {V a r} (X) = v (\theta) = \frac {\mu^ {\prime} (\theta)}{r ^ {\prime} (\theta)}
$$

Thus, in the above examples:

**Gamma distribution**

$$
\frac {\mathrm {d} \ln q}{\mathrm {d} \theta} = \frac {\alpha}{\theta}
$$

$$
\frac {\mathrm {d} r}{\mathrm {d} \theta} = \frac {1}{\theta^ {2}}
$$

$$
\mathbf {E} [ X ] = \frac {\alpha / \theta}{1 / \theta^ {2}} = \alpha \theta
$$

$$
\operatorname {V a r} (X) = \frac {\alpha}{1 / \theta^ {2}} = \alpha \theta^ {2}
$$

**Normal distribution**

$$
\left(\ln q (\theta)\right) ^ {\prime} = \frac {2 \theta}{2 \sigma^ {2}} = \frac {\theta}{\sigma^ {2}}
$$

$$
r ^ {\prime} (\theta) = \frac {1}{\sigma^ {2}}
$$

$$
\mathbf {E} [ X ] = \frac {\theta / \sigma^ {2}}{1 / \sigma^ {2}} = \theta
$$

$$
\operatorname {V a r} (X) = \frac {1}{1 / \sigma^ {2}} = \sigma^ {2}
$$

**Poisson distribution**

$$
\left(\ln q (\theta)\right) ^ {\prime} = 1
$$

$$
r ^ {\prime} (\theta) = \frac {1}{\theta}
$$

$$
\mathbf {E} [ X ] = \frac {1}{1 / \theta} = \theta
$$

$$
\operatorname {V a r} (X) = \frac {1}{1 / \theta} = \theta
$$

## 2.4 Limiting distributions

The following material is based on Loss Models 5.3.3. I don't think it has ever appeared on the exam and doubt it ever will.

In some cases, as the parameters of a distribution go to infinity, the distribution converges to another distribution. To demonstrate this, we will usually have to use the identity

$$
\lim _ {\alpha \rightarrow \infty} \left(1 + \frac {r}{\alpha}\right) ^ {\alpha} = e ^ {r}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 62 -->

2. PARAMETRIC DISTRIBUTIONS

Equivalently, if $c$ is a constant (not dependent on $\alpha$), then

$$
\lim_{\alpha \to \infty} \left(1 + \frac{r}{\alpha}\right)^{\alpha + c} = \lim_{\alpha \to \infty} \left(1 + \frac{r}{\alpha}\right)^{\alpha} \left(1 + \frac{r}{\alpha}\right)^{c} = e^{r}
$$

As a simple example (not in the textbook) of a limiting distribution, consider a gamma distribution with a fixed mean $\mu$, and let $\alpha \to \infty$. Then $\theta = \mu / \alpha$. The moment generating function is

$$
M(t) = (1 - \theta t)^{-\alpha} = \frac{1}{\left(1 - \frac{\mu t}{\alpha}\right)^{\alpha}}
$$

and as $\alpha \to \infty$, the denominator goes to $e^{-\mu t}$, so $M(t) \to e^{\mu t}$, which is the moment generating function of the constant $\mu$. So as $\alpha \to \infty$, the limiting distribution of a gamma is a distribution equal to the mean with probability 1.

As another example, let's carry out textbook exercise 5.21, which asks you to demonstrate that the limiting distribution of a Pareto with $\theta / \alpha$ constant as $\alpha \to \infty$ is an exponential. Let $k = \theta / \alpha$. The density function of a Pareto is

$$
\begin{aligned}
f(x; \alpha, \theta) &amp;= \frac{\alpha \theta^{\alpha}}{(\theta + x)^{\alpha + 1}} = \frac{\alpha (\alpha k)^{\alpha}}{(\alpha k + x)^{\alpha + 1}} \\
&amp;= \frac{k^{\alpha}}{(k + x / \alpha)^{\alpha + 1}} = \frac{1}{k \left(1 + (x / k) / \alpha\right)^{\alpha + 1}}
\end{aligned}
$$

and the limit as $\alpha \to \infty$ is $(1 / k)e^{-x / k}$. That is the density function of an exponential with mean $k$. Notice that as $\alpha \to \infty$, the mean of the Pareto converges to $k$.

Table 2.2: Summary of Parametric Distribution Concepts

- If $X$ is a member of a scale family with scale parameter $\theta$ with value $s$, then $cX$ is in the same family and has the same parameter values as $X$ except that the scale parameter $\theta$ has value $cs$.
- All distributions in the tables are scale families with scale parameter $\theta$ except for lognormal and inverse Gaussian.
- If $X$ is lognormal with parameters $\mu$ and $\sigma$, then $cX$ is lognormal with parameters $\mu + \ln c$ and $\sigma$.
- If $X$ is normal with parameters $\mu$ and $\sigma^2$, then $e^{X}$ is lognormal with parameters $\mu$ and $\sigma$.
- See Table 2.1 to learn the forms of commonly occurring distributions. Useful facts are

Uniform on [d,u] $\mathbf{E}[X] = \frac{d + u}{2}$

$$
\operatorname{Var}(X) = \frac{(u - d)^2}{12}
$$

Uniform on [0,u] $\mathbf{E}[X^2] = \frac{u^2}{3}$

Gamma $\operatorname{Var}(X) = \alpha \theta^2$

- If $Y$ is single-parameter Pareto with parameters $\alpha$ and $\theta$, then $Y - \theta$ is two-parameter Pareto with the same parameters.
- $X$ is in the linear exponential family if its probability density function can be expressed as

$$
f(x; \theta) = \frac{p(x) e^{r(\theta) x}}{q(\theta)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 63 -->

EXERCISES FOR LESSON 2
41

# Exercises

2.1.  $\star$  Loss sizes for an insurance coverage follow an inverse gamma distribution with mean 6 and mode 4.

Calculate the coefficient of skewness for the losses.

(A) 3.1

(B) 3.2

(C) 3.3

(D) 3.4

(E) 3.5

2.2.  $\star$  For a commercial fire coverage

- In 2023, loss sizes follow a two-parameter Pareto distribution with parameters $\alpha = 4$ and $\theta$.
- In 2024, there is uniform inflation at rate $r$.
- The $65^{\text{th}}$ percentile of loss size in 2024 equals the mean loss size in 2023.

Determine $r$.

2.3.  $\star$ [CAS3-S06:26] The aggregate losses of Eiffel Auto Insurance are denoted in euro currency and follow a lognormal distribution with $\mu = 8$ and $\sigma = 2$.

Given that 1 euro = 1.3 dollars, which set of lognormal parameters describes the distribution of Eiffel's losses in dollars?

(A) $\mu = 6.15, \sigma = 2.26$
(B) $\mu = 7.74, \sigma = 2.00$
(C) $\mu = 8.00, \sigma = 2.60$
(D) $\mu = 8.26, \sigma = 2.00$
(E) $\mu = 10.40, \sigma = 2.60$

2.4.  $\star$ [4B-S90:37] (2 points) Liability claim severity follows a Pareto distribution with a mean of 25,000 and parameter $\alpha = 3$.

If inflation increases all claims by $20\%$, the probability of a claim exceeding 100,000 increases by what amount?

(A) Less than 0.02
(B) At least 0.02, but less than 0.03
(C) At least 0.03, but less than 0.04
(D) At least 0.04, but less than 0.05
(E) At least 0.05

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 64 -->

2. PARAMETRIC DISTRIBUTIONS

2.5. [4B-F97:26] (3 points) You are given the following:

- In 1996, losses follow a lognormal distribution with parameters $\mu$ and $c$.
- In 1997, losses follow a lognormal distribution with parameters $\mu + \ln k$ and $\sigma$, where $k$ is greater than 1.
- In 1996, $100p\%$ of the losses exceed the mean of the losses in 1997.

Determine $\sigma$.

Note: $z_p$ is the $100p^{\text{th}}$ percentile of a normal distribution with mean 0 and variance 1.

(A) $2\ln k$
(B) $-z_{p} \pm \sqrt{z_{p}^{2} - 2\ln k}$
(C) $z_{p} \pm \sqrt{z_{p}^{2} - 2\ln k}$
(D) $\sqrt{-z_p \pm \sqrt{z_p^2 - 2\ln k}}$
(E) $\sqrt{z_p \pm \sqrt{z_p^2 - 2\ln k}}$

2.6. [4B-S94:16] (1 point) You are given the following:

- Losses in 1993 follow the density function

$$
f(x) = 3x^{-4}, \quad x \geq 1,
$$

where $x =$ losses in millions of dollars.

- Inflation of $10\%$ impacts all claims uniformly from 1993 to 1994.

Determine the probability that losses in 1994 exceed 2.2 million.

(A) Less than 0.05
(B) At least 0.05, but less than 0.10
(C) At least 0.10, but less than 0.15
(D) At least 0.15, but less than 0.20
(E) At least 0.20

2.7. [4B-F95:6] (2 points) You are given the following:

- In 1994, losses follow a Pareto distribution with parameters $\theta = 500$ and $\alpha = 1.5$.
- Inflation of $5\%$ impacts all losses uniformly from 1994 to 1995.

What is the median of the portion of the 1995 loss distribution above 200?

(A) Less than 600
(B) At least 600, but less than 620
(C) At least 620, but less than 640
(D) At least 640, but less than 660
(E) At least 660

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 65 -->

EXERCISES FOR LESSON 2
43

2.8. [CAS3-S04:34] Claim severities are modeled using a continuous distribution and inflation impacts claims uniformly at an annual rate of $i$.

Which of the following are true statements regarding the distribution of claim severities after the effect of inflation?

1. An Exponential distribution will have scale parameter $(1 + i)\theta$
2. A 2-parameter Pareto distribution will have scale parameters $(1 + i)\alpha$ and $(1 + i)\theta$.
3. A Paralogistic distribution will have scale parameter $\theta / (1 + i)$

(A) 1 only
(B) 3 only
(C) 1 and 2 only
(D) 2 and 3 only
(E) 1, 2, and 3

2.9. [CAS3-F05:21] Losses during the current year follow a Pareto distribution with $\alpha = 2$ and $\theta = 400,000$. Annual inflation is $10\%$.

Calculate the ratio of the expected proportion of claims that will exceed $750,000 next year to the proportion of claims that exceed $750,000 this year.

(A) Less than 1.105
(B) At least 1.105, but less than 1.115
(C) At least 1.115, but less than 1.125
(D) At least 1.125, but less than 1.135
(E) At least 1.135

2.10. [4B-S99:17] You are given the following:

- In 1998, claim sizes follow a Pareto distribution with parameters $\theta$ (unknown) and $\alpha = 2$.
- Inflation of $6\%$ affects all claims uniformly from 1998 to 1999.
- $r$ is the ratio of the proportion of claims that exceed $d$ in 1999 to the proportion of claims that exceed $d$ in 1998.

Determine the limit of $r$ as $d$ goes to infinity.

(A) Less than 1.05
(B) At least 1.05, but less than 1.10
(C) At least 1.10, but less than 1.15
(D) At least 1.15, but less than 1.20
(E) At least 1.20

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 66 -->

2. PARAMETRIC DISTRIBUTIONS

2.11. [4B-F94:28] (2 points) You are given the following:

- In 1993, the claim amounts for a certain line of business were normally distributed with mean $\mu = 1000$ and variance $\sigma^2 = 10,000$;

$$
f(x) = \frac{1}{\sigma \sqrt{2\pi}} \exp \left(- \frac{1}{2} \left(\frac{x - \mu}{\sigma}\right)^2\right) \quad -\infty < x < \infty, \quad \mu = 1000, \sigma = 100.
$$

- Inflation of $5\%$ impacted all claims uniformly from 1993 to 1994.

What is the distribution for claim amounts in 1994?

(A) No longer a normal distribution
(B) Normal with $\mu = 1000$ and $\sigma = 102.5$.
(C) Normal with $\mu = 1000$ and $\sigma = 105.0$.
(D) Normal with $\mu = 1050$ and $\sigma = 102.5$.
(E) Normal with $\mu = 1050$ and $\sigma = 105.0$.

2.12. [4B-S93:11] (1 point) You are given the following:

i) The underlying distribution for 1992 losses is given by a lognormal distribution with parameters $\mu = 17.953$ and $\sigma = 1.6028$.
ii) Inflation of $10\%$ impacts all claims uniformly the next year.

What is the underlying loss distribution after one year of inflation?

(A) Lognormal with $\mu' = 19.748$ and $\sigma' = 1.6028$.
(B) Lognormal with $\mu' = 18.048$ and $\sigma' = 1.6028$.
(C) Lognormal with $\mu' = 17.953$ and $\sigma' = 1.7631$.
(D) Lognormal with $\mu' = 17.953$ and $\sigma' = 1.4571$.
(E) No longer a lognormal distribution

2.13. $X$ follows an exponential distribution with mean 10.

Determine the mean of $X^4$.

2.14. You are given

i) $X$ is exponential with mean 2.
ii) $Y = X^{1.5}$.

Calculate $\operatorname{E}[Y^2]$.

2.15. $X$ follows a gamma distribution with parameters $\alpha = 2.5$ and $\theta = 10$.

$Y = 1/X$.

Evaluate $\operatorname{Var}(Y)$.

# Solutions

2.1. Looking up the tables for the inverse gamma distribution, we see that the mode is $\frac{\theta}{\alpha + 1}$ and the mean is $\frac{\theta}{\alpha - 1}$, so

$$
\frac{\theta}{\alpha + 1} = 4
$$

$$
\frac{\theta}{\alpha - 1} = 6
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 67 -->

EXERCISE SOLUTIONS FOR LESSON 2
45

Dividing the second line into the first,

$$
\frac {\alpha - 1}{\alpha + 1} = \frac {4}{6}
$$

$$
\alpha = 5 \quad \theta = 24
$$

Then ($\gamma_{1}$ is the coefficient of skewness).

$$
\mathbf {E} \left[ X ^ {2} \right] = \frac {\theta^ {2}}{(\alpha - 1) (\alpha - 2)} = \frac {24^ {2}}{12} = 48
$$

$$
\operatorname {Var} (X) = 48 - 6 ^ {2} = 12
$$

$$
\mathbf {E} \left[ X ^ {3} \right] = \frac {\theta^ {3}}{(\alpha - 1) (\alpha - 2) (\alpha - 3)} = \frac {24 ^ {3}}{24} = 576
$$

$$
\gamma_ {1} = \frac {576 - 3(48)(6) + 2(6 ^ {3})}{12^{1.5}}
$$

$$
= \frac {144}{12^{1.5}} = \sqrt {12} = \boxed {3.4641} \quad (\mathbf {E})
$$

2.2. The mean in 2023 is $\theta /3$. By definition, the $65^{\mathrm{th}}$ percentile is the number $\pi_{65}$ such that $F(\pi_{65}) = 0.65$, so $F(\theta /3) = 0.65$ for the 2024 version of $F$. In 2024, $F$ is two-parameter Pareto with inflated parameter $\theta' = (1 + r)\theta$ and $\alpha = 4$, so

$$
1 - \left(\frac {\theta^ {\prime}}{\theta^ {\prime} + (\theta / 3)}\right) ^ {4} = 0.65
$$

$$
\frac {(1 + r) \theta}{(1 + r) \theta + \theta / 3} = \sqrt [ 4 ]{0.35}
$$

$$
\frac {1 + r}{4 / 3 + r} = \sqrt [ 4 ]{0.35}
$$

$$
r (1 - \sqrt [ 4 ]{0.35}) = \frac {4}{3} \sqrt [ 4 ]{0.35} - 1
$$

$$
r = \frac {(4 / 3) \sqrt [ 4 ]{0.35} - 1}{1 - \sqrt [ 4 ]{0.35}} = \boxed {0.1107}
$$

2.3. To scale a lognormal, you leave $\sigma$ and add the logarithm of the scale to $\mu$. So already, B and D are the only possibilities, and the question is whether you add or subtract $\ln 1.3$. But clearly the mean in dollars is higher than the mean in euros, so you add $\ln 1.3$ and get (D).

2.4. Let $X$ be the original variable, $Z = 1.2X$. Since the mean is 25,000, the parameter $\theta$ is $25,000(\alpha - 1) = 50,000$.

$$
\Pr (X > 100,000) = \left(\frac {50}{150}\right) ^ {3} = \frac {1}{27}
$$

$$
\Pr (Z > 100,000) = \left(\frac {60}{160}\right) ^ {3} = \frac {27}{512}
$$

$$
\frac {27}{512} - \frac {1}{27} = \boxed {0.0157} \quad (\mathbf {A})
$$

2.5. The key is to understand (iii). If (for example) $30\%$ of losses exceed $10000, what percentage does not exceed $10000? (Answer: $70\%$) And what percentile of the distribution of losses is $10000? (Answer: $70^{\text{th}}$). So statement (iii) is saying that the $100(1 - p)^{\text{th}}$ percentile of losses in 1996 equals the mean of losses in 1997. Got it?

The mean of 1997 losses is $\exp (\mu +\ln k + \frac{\sigma^2}{2})$. The $100(1 - p)$th percentile is $\exp (\mu -z_p\sigma)$. So:

$$
\mu - z _ {p} \sigma = \mu + \ln k + \frac {\sigma^ {2}}{2}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 68 -->

2. PARAMETRIC DISTRIBUTIONS

$$
\sigma = \frac {\frac {\sigma^ {2}}{2} + \sigma z _ {p} + \ln k = 0}{- z _ {p} \pm \sqrt {z _ {p} ^ {2} - 2 \ln k}} \quad (\mathbf {B})
$$

Notice that $p$ must be less than 0.5, by the following reasoning. In general, the median of a lognormal $(e^{\mu})$ is less than (or equal to, if $\sigma = 0$) the mean $(e^{\mu + \sigma^2 / 2})$, so the median of losses in 1996 is no more than the mean of losses in 1996, which in turn is less than the mean of losses in 1997 since $k > 1$, so $100p$ must be less than 50. Since $p$ is less than 0.5, it follows that $z_p$ will be negative, and $\sigma$ is therefore positive, as it should be.

2.6. We recognize the 1993 distribution as a single-parameter Pareto with $\theta = 1$, $\alpha = 3$. The inflated parameters are $\theta = 1.1$, $\alpha = 3$. $\left(\frac{1.1}{2.2}\right)^3 = \boxed{0.125}$. (C)

2.7. Let $X$ be the inflated variable, with $\theta = 525$, $\alpha = 1.5$. $\operatorname{Pr}(X > 200) = \left(\frac{525}{525 + 200}\right)^{1.5} = 0.6162$. Let $F$ be the original distribution function, $F^{*}$ the distribution of $X \mid X > 200$. Then $F(200) = 1 - 0.6162 = 0.3838$ and

$$
F ^ {*} (x) = \Pr (X \leq x \mid X > 200) = \frac {\Pr (200 < X \leq x)}{\Pr (X > 200)} = \frac {F (x) - F (200)}{1 - F (200)}
$$

So to calculate the median, we set $F^{*}(x) = 0.5$, which means

$$
\frac {F (x) - F (200)}{1 - F (200)} = 0.5
$$

$$
\frac {F (x) - 0.3838}{0.6162} = 0.5
$$

$$
F (x) = 0.5(0.6162) + 0.3838 = 0.6919
$$

We must find $x$ such that $F(x) = 0.6919$.

$$
1 - \left(\frac {525}{525 + x}\right) ^ {1.5} = 0.6919
$$

$$
\frac {525}{525 + x} = 0.4562
$$

$$
\frac {525 - 525(0.4562)}{0.4562} = x
$$

$$
x = \boxed{625.87} \quad (\mathbf{C})
$$

2.8. All the distributions are parameterized so that $\theta$ is the scale parameter and is multiplied by $1 + i$; no other parameters change, and you should never divide by $1 + i$. Therefore **only 1** is correct. (A)

2.9. The Pareto is a scale distribution with scale parameter $\theta$, so annual inflation of $10\%$ increases $\theta$ by $10\%$, making it 440,000. The proportion of claims above 750,000 is $S(750,000) = \left(\frac{\theta}{\theta + 750,000}\right)^{\alpha}$. Hence, the proportion this year is $\left(\frac{400,000}{400,000 + 750,000}\right)^2 = 0.120983$ and the proportion next year is $\left(\frac{440,000}{440,000 + 750,000}\right)^2 = 0.136714$. The ratio is $\frac{0.136714}{0.120983} = \boxed{1.1300}$. (D)

2.10. This is:

$$
\frac {\left(\frac {1.06\theta}{1.06\theta + d}\right) ^ {2}}{\left(\frac {\theta}{\theta + d}\right) ^ {2}} = \frac {1.06^ {2} (\theta + d) ^ {2}}{(1.06\theta + d) ^ {2}} \rightarrow 1.06^ {2} = \boxed{1.1236}. \quad (\mathbf{C})
$$

2.11. If $X$ is normal, then $aX + b$ is normal as well. In particular, $1.05X$ is normal. So the distribution of claims after $5\%$ uniform inflation is normal.

For any distribution, multiplying the distribution by a constant multiplies the mean and standard deviation by that same constant. Thus in this case, the new mean is 1050 and the new standard deviation is 105. (E)

2.12. Add $\ln 1.1$ to $\mu$: $17.953 + \ln 1.1 = 18.048$. $\sigma$ does not change. (B)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 69 -->

EXERCISE SOLUTIONS FOR LESSON 2
47

2.13. The $k^{\text{th}}$ moment for an exponential is given in the tables:

$$
\mathbf {E} [ X ^ {k} ] = k! \theta^ {k}
$$

for $k = 4$ and the mean $\theta = 10$, this is $4!(10^4) = \boxed{240,000}$.

2.14. While $Y$ is Weibull, you don't need to know that. It's simpler to use $Y^2 = X^3$ and look up the third moment of an exponential.

$$
\mathbf {E} [ X ^ {3} ] = 3! \theta^ {3} = 6 (2 ^ {3}) = \boxed {4 8}
$$

2.15. We calculate $\mathbf{E}[Y]$ and $\mathbf{E}[Y^2]$, or $\mathbf{E}[X^{-1}]$ and $\mathbf{E}[X^{-2}]$. Note that the special formula in the tables for integral moments of a gamma, $\mathbf{E}[X^k] = \theta^k (\alpha + k - 1) \cdots \alpha$ only applies when $k$ is a positive integer, so it cannot be used for the $-1$ and $-2$ moments. Instead, we must use the general formula for moments given in the tables,

$$
\mathbf {E} [ X ^ {k} ] = \frac {\theta^ {k} \Gamma (\alpha + k)}{\Gamma (\alpha)}
$$

For $k = -1$, this is

$$
\mathbf {E} [ X ^ {- 1} ] = \frac {\theta^ {- 1} \Gamma (\alpha - 1)}{\Gamma (\alpha)} = \frac {1}{\theta (\alpha - 1)}
$$

since $\Gamma (\alpha) = (\alpha -1)\Gamma (\alpha -1)$. For $k = -2$,

$$
\mathbf {E} [ X ^ {- 2} ] = \frac {1}{\theta^ {2} (\alpha - 1) (\alpha - 2)}
$$

Therefore,

$$
\operatorname {V a r} (Y) = \frac {1}{1 0 ^ {2} (1 . 5) (0 . 5)} - \left(\frac {1}{1 0 (1 . 5)}\right) ^ {2} = \boxed {0. 0 0 8 8 8 8 8 9}
$$

![img-6.jpeg](_assets/Lesson 02 - Parametric Distributions/p69-i0-img-6.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 70 -->

^{}[]
