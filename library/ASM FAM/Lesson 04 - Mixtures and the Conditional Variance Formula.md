<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 4 Mixtures and the Conditional Variance Formula -->



<!-- page 81 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 4

# Mixtures and the Conditional Variance Formula

Reading: Loss Models Fifth Edition 4.2.3, 5.2.4, 5.2.6

## 4.1 Mixtures

### 4.1.1 Discrete mixtures

A (finite) **mixture distribution** is a random variable $X$ whose distribution function can be expressed as a weighted average of $n$ distribution functions of random variables $X_{i}, i = 1, \ldots, n$. In other words,

$$
F _ {X} (x) = \sum_ {i = 1} ^ {n} w _ {i} F _ {X _ {i}} (x)
$$

with the weights $w_{i} \geq 0$ adding up to 1. Since the density function is the derivative of the distribution function, the density function is the same weighted average of the individual density functions:

$$
f _ {X} (x) = \sum_ {i = 1} ^ {n} w _ {i} f _ {X _ {i}} (x)
$$

If discrete variables are mixed, the probabilities of the mixture are the weighted averages of the component probabilities.

For example, suppose $X$ is a mixture of an **exponential distribution** with mean 100 and weight 60% and an exponential distribution with mean 200 and weight 40%. Then the probability that $X \leq 100$ is

$$
\Pr (X \leq 100) = 0.6(1 - e^{-100/100}) + 0.4(1 - e^{-100/200}) = 0.6(0.6321) + 0.4(0.3935) = \boxed{0.5367}
$$

**A mixture is not the same as a sum of random variables!** The distribution function for a sum of random variables—even when they are identically distributed—is usually difficult to calculate. It is important not to confuse the two. Let's consider the situations where each would be appropriate.

A **sum of random variables** is an appropriate model for a situation where several distinct events occur, and you are interested in the sum. Each event may have the same distribution, or may not. Examples of sums of random variables are:

1. The total of a random sample of $n$ items is a sum of random variables. For a random sample, the items are independent and identically distributed.
2. Aggregate loss on a policy with multiple coverages is a sum of random variables, one for each coverage. If a homeowner's policy has coverage for fire, windstorm, and theft, the aggregate loss for each of these three coverages could have its own distribution $X_{i}$, and then the aggregate loss for the entire policy would be $X_{1} + X_{2} + X_{3}$. These distributions would be different, and may or may not be independent.

A mixture distribution is an appropriate model for a situation where a single event occurs. However, the single event may be of many different types, and the type is random. For example, let $X$ be the cost of a dental claim. This is a single claim and $X$ has a distribution function. However, this claim could be for **preventative work** (cleaning



<!-- page 82 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

and scaling), basic services (fillings), or major services (crowns). Each type of work has a distribution  $X_{i}$ . If  $40\%$  of the claims are for preventative work,  $35\%$  for basic services, and  $25\%$  for major services, then the distribution of  $X$  will be a weighted average of the distributions of the  $3X_{i}$ 's:  $F_{X}(x) = 0.4F_{X_{1}}(x_{1}) + 0.35F_{X_{2}}(x_{2}) + 0.25F_{X_{3}}(x_{3})$ . It is not true that  $X = 0.4X_{1} + 0.35X_{2} + 0.25X_{3}$ . In fact, the type of work that occurred is random; it is not true that every claim is  $40\%$  preventative,  $35\%$  basic, and  $25\%$  major. If that were true, there would be less variance in claim size!

Since a mixture is a single random variable, it can be used as a model even when there is no justification as given in the last paragraph, if it fits the data well.

For calculating means, the mean of a mixture is the weighted average of the means of the components. Since the densities are weighted averages and the expected values are integrals of densities, the expected value of a mixture is the weighted average of the expected values of the components. This is true for any raw moment, not just the first moment. But this immediately implies that the variance of a mixture is not the weighted average of the variances of its components. You must compute the variance by computing the second moment and then subtracting the square of the mean.

EXAMPLE 4A  $\star$  Losses on an auto liability coverage follow a distribution that is a mixture of two Paretos. Each distribution in the mixture has equal weight. One distribution has parameters  $\alpha = 3$  and  $\theta = 1000$ , and the other has parameters  $\alpha = 3$  and  $\theta = 10,000$ .

Calculate the variance of a loss.

SOLUTION: Let  $X$  be loss size. We have

$$
\mathbf {E} [ X ] = 0. 5 \left(\frac {1 0 0 0}{2}\right) + 0. 5 \left(\frac {1 0 , 0 0 0}{2}\right) = 2 7 5 0
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = 0. 5 (1 0 0 0 ^ {2}) + 0. 5 (1 0, 0 0 0 ^ {2}) = 5 0, 5 0 0, 0 0 0
$$

$$
\operatorname {V a r} (X) = \mathbf {E} [ X ^ {2} ] - \mathbf {E} [ X ] ^ {2} = 5 0, 5 0 0, 0 0 0 - 2 7 5 0 ^ {2} = \boxed {4 2, 9 3 7, 5 0 0}
$$

EXAMPLE 4B  $\star$  The severity distribution for losses on an auto collision coverage is as follows:

$$
F (x) = 1 - 0. 7 \left(\frac {2 0 0 0}{2 0 0 0 + x}\right) ^ {3} - 0. 3 \left(\frac {7 5 0 0}{7 5 0 0 + x}\right) ^ {4} \quad x \geq 0
$$

Calculate the coefficient of variation of loss size.

SOLUTION: This distribution is a mixture of two Pareto distributions, the first with parameters  $\alpha = 3$ ,  $\theta = 2000$  and the second with  $\alpha = 4$ ,  $\theta = 7500$ . We calculate the first two moments:

$$
\mathbf {E} [ X ] = 0. 7 \left(\frac {2 0 0 0}{2}\right) + 0. 3 \left(\frac {7 5 0 0}{3}\right) = 1 4 5 0
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = 0. 7 \left(\frac {2 (2 0 0 0) ^ {2}}{(2) (1)}\right) + 0. 3 \left(\frac {2 (7 5 0 0 ^ {2})}{(3) (2)}\right) = 8, 4 2 5, 0 0 0
$$

$$
\operatorname {V a r} (X) = \mathbf {E} \left[ X ^ {2} \right] - \mathbf {E} \left[ X \right] ^ {2} = 8, 4 2 5, 0 0 0 - 1 4 5 0 ^ {2} = 6, 3 2 2, 5 0 0
$$

It then follows that the coefficient of variation is

$$
\mathrm {C V} = \frac {\sqrt {6 , 3 2 2 , 5 0 0}}{1 4 5 0} = \boxed {1. 7 3 4 1}
$$

EXAMPLE 4C  $\star$  On an auto collision coverage, there are two classes of policyholders, A and B.  $70\%$  of drivers are in class A and  $30\%$  in class B. The means and variances of losses for the drivers are:

|  Class | Mean | Variance  |
| --- | --- | --- |
|  A | 300 | 30,000  |
|  B | 800 | 50,000  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 83 -->

4.1. MIXTURES

A claim is submitted by a randomly selected driver.

Calculate the variance of the size of the claim.

SOLUTION: This is a mixture situation—a single claim, with probabilities of being one type or another. Let $X$ be claim size.

$$
\begin{array}{l}
\mathbf{E}[X] = 0.7(300) + 0.3(800) = 450 \\
\mathbf{E}[X^2] = 0.7(30,000 + 300^2) + 0.3(50,000 + 800^2) = 291,000 \\
\operatorname{Var}(X) = 291,000 - 450^2 = \boxed{88,500} \\
\end{array}
$$

□

## 4.1.2 Continuous mixtures

The material in this subsection, which was on the pre-2022 syllabus, has been removed from the syllabus. But it may be helpful for understanding later material, so it has been retained. Feel free to skip it.

So far we've discussed discrete mixtures. It is also possible for mixtures to be continuous. This means that the distribution function of the mixture is an integral of parametric distribution functions of random variables, and a parameter varies according to a distribution function. The latter distribution is called a mixing distribution. One example which we'll discuss in detail in Lesson 57 is a random variable based on a Poisson distribution with parameter $\lambda$, where $\lambda$ varies according to a gamma distribution with parameters $\alpha$ and $\theta$. Here is another example.

EXAMPLE 4D The number of losses on a homeowner's policy is binomially distributed with parameters $m = 5$ and $q$. The parameter $q$ varies by policyholder uniformly between 0 and 0.4.

Calculate the probability of 2 or more losses for a policyholder.

SOLUTION: For a single policyholder,

$$
\begin{array}{l}
\Pr(X = 0 \mid q) = (1 - q)^5 \\
\Pr(X = 1 \mid q) = 5q(1 - q)^4 \\
\end{array}
$$

To calculate the probability for a randomly selected policyholder, we integrate over $q$ using the uniform density function, which here is $\frac{1}{0.4}$, as the weight.

$$
\begin{array}{l}
\Pr(X = 0) = \frac{1}{0.4} \int_0^{0.4} (1 - q)^5 \, \mathrm{d}q \\
= -\frac{1}{0.4} \frac{(1 - q)^6}{6} \Bigg|_{0}^{0.4} \\
= \frac{1}{2.4}(1 - 0.6^6) \\
= \frac{5}{12}(1 - 0.6^6) \\
\end{array}
$$

$$
\Pr(X = 1) = \frac{5}{0.4} \int_0^{0.4} q(1 - q)^4 \, \mathrm{d}q
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 84 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

This is easier to integrate by substituting $u = 1 - q$.

$$
\begin{array}{l}
= \frac {5}{0 . 4} \int_ {0. 6} ^ {1} (1 - u) u ^ {4} d u \\
= 1 2. 5 \left(\frac {u ^ {5}}{5} - \frac {u ^ {6}}{6}\right) \bigg | _ {0. 6} ^ {1} = 1 2. 5 \left(\frac {1 - 0 . 6 ^ {5}}{5}\right) - 1 2. 5 \left(\frac {1 - 0 . 6 ^ {6}}{6}\right) \\
= 2. 5 (1 - 0. 6 ^ {5}) - \frac {2 5}{1 2} (1 - 0. 6 ^ {6}) \\
\end{array}
$$

$$
\begin{array}{l}
\Pr (X = 0) + \Pr (X = 1) = 2. 5 (1 - 0. 6 ^ {5}) - \frac {2 0}{1 2} (1 - 0. 6 ^ {6}) \\
= 2. 3 0 5 6 - 1. 5 8 8 9 = 0. 7 1 6 7 \\
\end{array}
$$

Therefore, the probability of 2 or more losses is the complement of 0.7167, which is $1 - 0.7167 = \boxed{0.2833}$.

## 4.2 Conditional variance

In Section 1.3, we discussed the conditional mean formula. A useful formula for conditional variance can be developed by calculating the second moment and subtracting the first moment squared using that formula:

$$
\begin{array}{l}
\operatorname {V a r} (X) = \mathbf {E} [ X ^ {2} ] - \mathbf {E} [ X ] ^ {2} \\
= \mathbf {E} \left[ \mathbf {E} \left[ X ^ {2} \mid I \right] \right] - \mathbf {E} \left[ \mathbf {E} \left[ X \mid I \right] \right] ^ {2} \\
= \mathbf {E} \left[ \mathbf {E} \left[ X ^ {2} \mid I \right] - \mathbf {E} \left[ X \mid I \right] ^ {2} \right] + \left(\mathbf {E} \left[ \mathbf {E} \left[ X \mid I \right] ^ {2} \right] - \mathbf {E} \left[ \mathbf {E} \left[ X \mid I \right] \right] ^ {2}\right) \\
= \mathbf {E} \left[ \operatorname {V a r} (X \mid I) \right] + \operatorname {V a r} (\mathbf {E} [ X \mid I ]) \\
\end{array}
$$

We've derived the conditional variance formula.

$$
\begin{array}{l}
\text {Conditional Variance Formula} \\
\operatorname {V a r} _ {X} (X) = \operatorname {V a r} _ {I} \left(E _ {X} [ X \mid I ]\right) + \mathbf {E} _ {I} \left[ \operatorname {V a r} _ {X} (X \mid I) \right] \\
\end{array}
\tag {4.1}
$$

This formula is also known as a double expectation formula.

This is a very important equation which will be used repeatedly throughout the course. It is especially useful for calculating variance of mixtures. In a mixture, the condition $I$ will indicate the component of the mixture. Let's apply conditional variance to Example 4C.

**EXAMPLE 4C** *(Repeated for convenience)* On an auto collision coverage, there are two classes of policyholders, A and B. $70\%$ of drivers are in class A and $30\%$ in class B. The means and variances of losses for the drivers are:

|  Class | Mean | Variance  |
| --- | --- | --- |
|  A | 300 | 30,000  |
|  B | 800 | 50,000  |

A claim is submitted by a randomly selected driver.

Calculate the variance of the size of the claim.

**SOLUTION**: Let $X$ be claim size. Let the indicator variable $I$ be the class. It has a probability of 0.7 of being class A and 0.3 of being class B. $I$ is Bernoulli, so we'll apply the previous section's shortcut.

$$
\begin{array}{l}
\mathbf {E} \left[ \operatorname {V a r} (X \mid I) \right] = 0. 7 (3 0, 0 0 0) + 0. 3 (5 0, 0 0 0) = 3 6, 0 0 0 \\
\operatorname {V a r} (\mathbf {E} [ X \mid I ]) = (0. 7) (0. 3) (8 0 0 - 3 0 0) ^ {2} = 5 2, 5 0 0 \\
\operatorname {V a r} (X) = 3 6, 0 0 0 + 5 2, 5 0 0 = \boxed {8 8, 5 0 0} \\
\end{array}
$$

Same answer as before.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 85 -->

###### Example 4E

Claim sizes range between 0 and 1500. The probability that a claim is no greater than 500 is 0.8. Claim sizes are uniformly distributed on (0, 500] and on (500, 1500].

Calculate the coefficient of variation of claim sizes.

Solution: Let $X$ be claim size. We will condition on the claim size being greater than or less than 500. Let $I$ be 0 if claim size is in (0, 500] and 1 if claim size is in (500, 1500].

The mean claim size given that it is no greater than 500 is 250, since the mean of a uniform is the midrange. Similarly, mean claim size given that it is greater than 500 is 1000. By the conditional mean formula

$\mathbf{E}[X]=\mathbf{E}\big{[}\mathbf{E}[X\mid I]\big{]}=0.8(250)+0.2(1000)=400$

For a uniform distribution, the variance is the range squared divided by 12. So the variance of claim size given that it is no greater than 500 is $500^{2}/12$ and the variance of claim size given that it is greater than 500 is $1000^{2}/12$. Therefore

$\mathbf{E}[\text{Var}(X\mid I)]=0.8(500^{2}/12)+0.2(1000^{2}/12)=33,333\frac{1}{3}$

The variance of the expected values can be calculated with the Bernoulli shortcut.

$\text{Var}(\mathbf{E}[X\mid I])=(0.8)(0.2)(1000-250)^{2}=90,000$

We conclude that $\text{Var}(X)=33,333\frac{1}{3}+90,000=123,333\frac{1}{3}$, and the coefficient of variation is $\sqrt{123,333\frac{1}{3}}\left/400=\right.\boxed{0.8780}$.

You could also calculate the variance as the second moment minus the first moment squared. The second moment given that claims are in (0, 500] is $500^{2}/3$, and the second moment given that claims are in (500, 1500] is the variance of the uniform plus the mean squared, or $1000^{2}/12+1000^{2}$. Therefore

$\mathbf{E}[X^{2}]=0.8(500^{2}/3)+0.2(1000^{2}/12+1000^{2})=283,333\frac{1}{3}$

The variance is $283,333\frac{1}{3}-400^{2}=123,333\frac{1}{3}$, the same as calculated above.

Let’s do an example where $I$ is continuous.

###### Example 4F

(Same situation as Example 4D.) The number of losses on a homeowner’s policy is binomially distributed with parameters $m=5$ and $Q$. $Q$ varies by policyholder uniformly between 0 and 0.4.

Calculate the variance of the number of losses for a randomly selected policyholder.

Solution: The indicator variable here is $Q$. Using the Loss Models appendix tables, given $Q$, the expected number of losses is $5Q$ and the variance is $5Q(1-Q)$. Then $\text{Var}(5Q)=25\,\text{Var}(Q)$, and $\mathbf{E}\big{[}5Q(1-Q)\big{]}=5\,\mathbf{E}[Q]-5\,\mathbf{E}\left[Q^{2}\right]$. For a random variable $U$ having a uniform distribution on $[0,1]$, the mean is $\frac{1}{2}$, the second moment is $\frac{1}{3}$, and the variance is $\frac{1}{12}$. Since $Q=0.4U$,

$\mathbf{E}[Q]=\mathbf{E}[0.4U]=0.4\big{(}\frac{1}{2}\big{)}=0.2$
$\mathbf{E}[Q^{2}]=\mathbf{E}\left[(0.4U)^{2}\right]=0.16\big{(}\frac{1}{2}\big{)}=\frac{16}{300}$
$\text{Var}(Q)=\text{Var}(0.4U)=\frac{0.16}{12}=\frac{4}{300}$

So, letting $N$ be the number of losses random variable,

$\mathbf{E}\big{[}\text{Var}(N\mid Q)\big{]}=5\,\mathbf{E}[Q]-5\,\mathbf{E}[Q^{2}]=1-\frac{80}{300}=\frac{11}{15}$
$\text{Var}\big{\{}\mathbf{E}[N\mid Q]\big{\}}=25\bigg{(}\frac{4}{300}\bigg{)}=\frac{1}{3}$
$\text{Var}(N)=\frac{11}{15}+\frac{1}{3}=\frac{\boxed{16}}{\boxed{15}}$



<!-- page 86 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

![img-0.jpeg](_assets/Lesson 04 - Mixtures and the Conditional Variance Formula/p86-i0-img-0.jpeg)

Quiz 4-1 The random variable  $S$  is defined by

$$
S = \sum_ {i = 1} ^ {5 0} X _ {i}
$$

The variables  $X_{i}$  follow a Poisson distribution with mean  $\theta$ , and are independent given  $\theta$ . The parameter  $\theta$  is uniformly distributed on [1, 3].

Calculate the variance of  $S$ .

# Exercises

# Mixtures

4.1. The random variable  $X$  is a mixture of an exponential distribution with mean 5, with weight  $\frac{2}{3}$ , and an inverse exponential distribution with  $\theta = 5$ , with weight  $\frac{1}{3}$ .

Let  $H(x)$  be the cumulative hazard function of  $X$ .

Calculate  $H(3)$

4.2. You are given the following information about a portfolio of insurance risks:

- There are three classes of risks: A, B, and C.
- The number of risks in each class, and the mean and standard deviation of claim frequency for each class, are given in the following chart:

|  Class | Number of Risks | Claim Frequency  |   |
| --- | --- | --- | --- |
|   |   |  Mean | Standard Deviation  |
|  A | 500 | 0.10 | 0.20  |
|  B | 300 | 0.12 | 0.25  |
|  C | 200 | 0.15 | 0.35  |

Determine the standard deviation of claim frequency for a risk randomly selected from the portfolio.

(A) Less than 0.240
(B) At least 0.240, but less than 0.244
(C) At least 0.244, but less than 0.248
(D) At least 0.248, but less than 0.252
(E) At least 0.252

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 87 -->

EXERCISES FOR LESSON 4
65

4.3. A group of policyholders has three classes. The probability that policyholder is in each class, add mean and standard deviations for each class, are given in the following table.

|  Probability of class | Mean loss | Standard deviation of loss  |
| --- | --- | --- |
|  0.5 | 10 | 12  |
|  0.3 | 20 | 30  |
|  0.2 | 30 | 60  |

The number of claims submitted by each policyholder is identically distributed for all classes.

1000 claims are submitted from this group. For each claim, the class of policyholder submitting the claim is unknown.

Using the normal approximation, calculate $x$ such that there is a 95% probability that the sum of the claims is less than $x$.

4.4. For a group of 1000 policyholders in three classes, you are given:

|  Number of policyholders | Mean loss | Standard deviation of loss  |
| --- | --- | --- |
|  500 | 10 | 12  |
|  300 | 20 | 30  |
|  200 | 30 | 60  |

The number of claims submitted by each policyholder is identically distributed for all policyholders.

1000 claims are submitted from this group.

Using the normal approximation, calculate $x$ such that there is a 95% probability that the sum of the claims is less than $x$.

Each policyholder submits one claim.

Using the normal approximation, calculate $x$ such that there is a 95% probability that the sum of the claims is less than $x$.

4.5. You are given a portfolio of 100 risks in two classes, A and B, each having 50 risks. The losses of the risks in class A have a mean of 10 and a standard deviation of 5. For the entire portfolio, the mean loss is 20 and the standard deviation is 15.

Calculate the standard deviation of losses for risks in class B.

(A) Less than 9
(B) At least 9, but less than 13
(C) At least 13, but less than 17
(D) At least 17, but less than 21
(E) At least 21

4.6. Losses for an insurance coverage follow a distribution which is a mixture of an exponential distribution with mean 10 with 75% weight and an exponential distribution with mean 100 with 25% weight.

Calculate the probability that a loss is greater than 50.

4.7. Losses for an insurance coverage follow a distribution which is a mixture of an exponential distribution with mean 5 and an exponential distribution with mean $\theta$. The mean loss size is 7.5. The variance of loss size is 75.

Determine the coefficient of skewness of the loss distribution.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 88 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

4.8. [M-S05:34, FAM-S Sample Question #46] The distribution of a loss, $X$, is a two-point mixture:

i) With probability 0.8, $X$ has a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 100$.
ii) With probability 0.2, $X$ has a two-parameter Pareto distribution with $\alpha = 4$ and $\theta = 3000$.

Calculate $\operatorname{Pr}(X \leq 200)$.

(A) 0.76
(B) 0.79
(C) 0.82
(D) 0.85
(E) 0.88

4.9. [M-F06:39] The random variable $N$ has a mixed distribution:

i) With probability $p$, $N$ has a binomial distribution with $q = 0.5$ and $m = 2$.
ii) With probability $1 - p$, $N$ has a binomial distribution with $q = 0.5$ and $m = 4$.

Which of the following is a correct expression for $\operatorname{Prob}(N = 2)$?

(A) $0.125p^{2}$
(B) $0.375 + 0.125p$
(C) $0.375 + 0.125p^{2}$
(D) $0.375 - 0.125p^{2}$
(E) $0.375 - 0.125p$

4.10. [CAS3-F06:20] An insurance company sells hospitalization reimbursement insurance. You are given:

i) Benefit payment for a standard hospital stay follows a lognormal distribution with $\mu = 7$ and $\sigma = 2$.
ii) Benefit payment for a hospital stay due to an accident is twice as much as a standard benefit.
iii) $25\%$ of all hospitalizations are for accidental causes.

Calculate the probability that a benefit payment will exceed $15,000$.

(A) Less than 0.12
(B) At least 0.12, but less than 0.14
(C) At least 0.14, but less than 0.16
(D) At least 0.16, but less than 0.18
(E) At least 0.18

4.11. A dental policy pays for basic and major dental services. You are given:

i) $60\%$ of payments are for basic services and $40\%$ are for major services.
ii) Claim sizes for basic services follow a Pareto distribution with parameters $\alpha = 1$ and $\theta = 500$.
iii) Claim sizes for major medical services follow a Pareto distribution with parameters $\alpha = 1$ and $\theta = 800$.

Determine the median claim size on this policy.

(A) 597
(B) 603
(C) 616
(D) 620
(E) 632

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 89 -->

EXERCISES FOR LESSON 4
67

4.12. A class takes an exam. Half the students are good and half the students are bad. For good students, grades are distributed according to the probability density function

$$
f(x) = \frac{4}{100} \left(\frac{x}{100}\right)^3 \quad 0 \leq x \leq 100
$$

For bad students, grades are distributed according to the probability density function

$$
f(x) = \frac{2x}{100^2} \quad 0 \leq x \leq 100
$$

Determine the median grade on this exam.

The following three exercises are on continuous mixtures. That topic is not on the syllabus, so they may be skipped.

4.13. [151-82-93:11] (2 points) A population is equally divided into two classes of drivers. The number of accidents per individual driver is Poisson for all drivers.

For a driver selected at random from Class 1, the expected number of accidents is uniformly distributed over $(0.2, 1.0)$.

For a driver selected at random from Class 2, the expected number of accidents is uniformly distributed over $(0.4, 2.0)$.

For a driver selected at random from this population, determine the probability of zero accidents.

(A) 0.41
(B) 0.42
(C) 0.43
(D) 0.44
(E) 0.45

4.14. For a liability coverage, you are given

i) Losses for each insured follow an exponential distribution with mean $\gamma$.
ii) $\gamma$ varies by insured.
iii) $\gamma$ follows a single-parameter Pareto distribution with parameters $\alpha = 1$ and $\theta = 1000$.

Calculate the probability that a loss will be less than 500.

4.15. [CAS3-F06:19] In 2006, annual claim frequency follows a negative binomial distribution with parameters $\beta$ and $r$. $\beta$ follows a uniform distribution on the interval (0,2) and $r = 4$.

Calculate the probability that there is at least 1 claim in 2006.

(A) Less than 0.85
(B) At least 0.85, but less than 0.88
(C) At least 0.88, but less than 0.91
(D) At least 0.91, but less than 0.94
(E) At least 0.94

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 90 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

# Conditional variance

4.16. The size of a loss has mean $3\lambda$ and variance $\lambda^2$. $\lambda$ has the following density function:

$$
f(x) = 0.00125 \left(\frac{4000}{x}\right)^6 \quad x \geq 4000.
$$

Calculate the variance of the loss.

(A) Less than 22,000,000
(B) At least 22,000,000, but less than 27,000,000
(C) At least 27,000,000, but less than 32,000,000
(D) At least 32,000,000, but less than 37,000,000
(E) At least 37,000,000

4.17. [4B-S95:14] (3 points) You are given the following:

- For a given risk, the number of claims for a single exposure period will be 1, with probability $3/4$; or 2, with probability $1/4$.
- If only one claim is incurred, the size of the claim will be 80, with probability $2/3$; or 160, with probability $1/3$.
- If two claims are incurred, the size of each claim, independent of the other, will be 80, with probability $1/2$; or 160 with probability $1/2$.

Determine the variance of the pure premium¹ for this risk.

(A) Less than 3600
(B) At least 3600, but less than 4300
(C) At least 4300, but less than 5000
(D) At least 5000, but less than 5700
(E) At least 5700

4.18. [4B-F98:8] (2 points) You are given the following:

- A portfolio consists of 75 liability risks and 25 property risks.
- The risks have identical claim count distributions.
- Loss sizes for liability risks follow a Pareto distribution with parameters $\theta = 300$ and $\alpha = 4$.
- Loss sizes for property risks follow a Pareto distribution with parameters $\theta = 1,000$ and $\alpha = 3$.

Determine the variance of the claim size distribution for this portfolio for a single claim.

(A) Less than 150,000
(B) At least 150,000, but less than 225,000
(C) At least 225,000, but less than 300,000
(D) At least 300,000, but less than 375,000
(E) At least 375,000

¹For the definition of pure premium, see page 926.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 91 -->

EXERCISES FOR LESSON 4
69

4.19. The number of claims on a policy has a Poisson distribution with mean $P$. $P$ varies by policyholder. $P$ is uniformly distributed on [1, 2].

Calculate the variance of the number of claims.

(A) 3/2
(B) 19/12
(C) 5/3
(D) 7/4
(E) 23/12

4.20. Claim size is exponentially distributed with mean $\lambda$. $\lambda$ varies by insured, and follows a Pareto distribution with parameters $\alpha = 5$ and $\theta$. Variance of claim size is 9.75.

Determine $\theta$.

(A) 4
(B) 5
(C) 6
(D) 7
(E) 8

4.21. [4B-F92:23] (2 points) You are given the following:

- A portfolio of risks consists of 2 classes, $A$ and $B$.
- For an individual risk in either class, the number of claims follows a Poisson distribution.

|  Class | Number of Exposures | Distribution of Claim Frequency  |   |
| --- | --- | --- | --- |
|   |   |  Mean | Standard Deviation  |
|  A | 500 | 0.050 | 0.227  |
|  B | 500 | 0.210 | 0.561  |
|  Total Portfolio | 1,000 |  |   |

Determine the standard deviation of the claim frequency for the total portfolio.

(A) Less than 0.390
(B) At least 0.390, but less than 0.410
(C) At least 0.410, but less than 0.430
(D) At least 0.430, but less than 0.450
(E) At least 0.450

4.22. [1999 C3 Sample:10] An insurance company is negotiating to settle a liability claim. If a settlement is not reached, the claim will be decided in the courts 3 years from now.

You are given:

- There is a $50\%$ probability that the courts will require the insurance company to make a payment. The amount of the payment, if there is one, has a lognormal distribution with mean 10 and standard deviation 20.
- In either case, if the claim is not settled now, the insurance company will have to pay 5 in legal expenses, which will be paid when the claim is decided, 3 years from now.
- The most that the insurance company is willing to pay to settle the claim is the expected present value of the claim and legal expenses plus 0.02 times the variance of the present value.
- Present values are calculated using $i = 0.04$.

Calculate the insurance company's maximum settlement value for this claim.

(A) 8.89
(B) 9.93
(C) 12.45
(D) 12.89
(E) 13.53

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 92 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

4.23. [151-83-94:6] (2 points) For number of claims $N$ and aggregate claims $S$, you are given:

i) $\operatorname{Pr}(N = i) = \frac{1}{3}, i = 0, 1, 2;$
ii) $\mathbf{E}[S\mid N = 1] = 3;$
iii) $\mathbf{E}[S\mid N = 2] = 9;$
iv) $\operatorname{Var}(S \mid N = 1) = 9$; and
v) $\operatorname{Var}(S \mid N = 2) = 18.$

Determine $\operatorname{Var}(S)$.

(A) 19

(B) 21

(C) 23

(D) 25

(E) 27

4.24. [C-S07:3] You are given:

i) Conditional on $Q = q$, the random variables $X_{1}, X_{2}, \ldots, X_{m}$ are independent and follow a Bernoulli distribution with parameter $q$.
ii) $S_{m} = X_{1} + X_{2} + \dots + X_{m}$.
iii) The distribution of $Q$ is beta with $a = 1, b = 99$, and $\theta = 1$.

Determine the variance of the marginal distribution of $S_{101}$.

(A) 1.00

(B) 1.99

(C) 9.09

(D) 18.18

(E) 25.25

## Solutions

4.1. We first write down the survival function:

$$
S(x) = \frac{2}{3}(e^{-x/5}) + \frac{1}{3}(1 - e^{-5/x})
$$

and then calculate its logarithm at 3:

$$
\begin{array}{l}
H(3) = -\ln S(3) \\
= -\ln\left(\frac{2}{3}(e^{-3/5}) + \frac{1}{3}(1 - e^{-5/3})\right) \\
= -\ln 0.6362 = \boxed{0.4522}
\end{array}
$$

4.2. This is a mixture distribution. The first moment is

$$
\mathbf{E}[X] = 0.5(0.10) + 0.3(0.12) + 0.2(0.15) = 0.116
$$

The second moment is

$$
\mathbf{E}[X^2] = 0.5(0.10^2 + 0.20^2) + 0.3(0.12^2 + 0.25^2) + 0.2(0.15^2 + 0.35^2) = 0.07707
$$

The variance is $0.07707 - 0.116^2 = 0.063614$. The standard deviation is $\sqrt{0.063614} = \boxed{0.252218}$. (E)

4.3. Since there are 1000 random claims "from the group", this is a sum of 1000 mixture random variables. The random variable for a single claim is a mixture with mean

$$
0.5(10) + 0.3(20) + 0.2(30) = 17
$$

and second moment

$$
0.5(244) + 0.3(1300) + 0.2(4500) = 1412
$$

so the variance is $1412 - 17^2 = 1123$. The mean and variance are multiplied by 1000 for 1000 claims, and the normal approximation requires

$$
x = 1000(17) + 1.645\sqrt{1000(1123)} = \boxed{18,743.23}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 93 -->

EXERCISE SOLUTIONS FOR LESSON 4
71

4.4. Now we have a sum, not a mixture. The mean of the 1000 claims is the same as before, although technically it's calculated as

$$
\mathbf {E} [ X ] = 5 0 0 (1 0) + 3 0 0 (2 0) + 2 0 0 (3 0) = 1 7, 0 0 0
$$

The variance is the sum of the variances, or

$$
\operatorname {V a r} (X) = 5 0 0 \left(1 2 ^ {2}\right) + 3 0 0 \left(3 0 ^ {2}\right) + 2 0 0 \left(6 0 ^ {2}\right) = 1, 0 6 2, 0 0 0
$$

The normal approximation requires

$$
x = 1 7, 0 0 0 + 1. 6 4 5 \sqrt {1 , 0 6 2 , 0 0 0} = \boxed {1 8, 6 9 5. 2 3}
$$

The variance is lower than in the previous exercise (where it is 1123 per claim, or 1,123,000 for 1000 claims) because the uncertainty on who is submitting the claims has been removed.

4.5. Let $\mu_B$ be the mean loss for class B, and let $\sigma_B^2$ be the variance of loss for class B. Since the classes are equal in size, the raw moments of loss for the entire portfolio are equally weighted raw moments of the losses for each class. The first moment of losses for the entire portfolio is $20 = \frac{1}{2} (10 + \mu_B)$, so $\mu_B = 30$. The second moment of losses for the entire portfolio is

$$
\begin{array}{l} 2 0 ^ {2} + 1 5 ^ {2} = \frac {1}{2} (1 0 ^ {2} + 5 ^ {2} + 3 0 ^ {2} + \sigma_ {B} ^ {2}) \\ 6 2 5 = \frac {1}{2} (1 0 2 5 + \sigma_ {B} ^ {2}) \\ \end{array}
$$

from which it follows that $\sigma_B = \boxed{15}$. (C)

4.6. The probability that a loss is greater than 50 is the weighted average of the probability that each component of the mixture is greater than 50. Let $X$ be a loss. If $X_{1}$ is exponential with mean 10 and $X_{2}$ is exponential with mean 100, then

$$
\begin{array}{l} \Pr \left(X _ {1} > 5 0\right) = e ^ {- 5 0 / 1 0} = 0. 0 0 6 7 3 8 \\ \Pr \left(X _ {2} > 5 0\right) = e ^ {- 5 0 / 1 0 0} = 0. 6 0 6 5 3 1 \\ \Pr (X > 5 0) = 0. 7 5 (0. 0 0 6 7 3 8) + 0. 2 5 (0. 6 0 6 5 3 1) = \boxed {0. 1 5 6 7} \\ \end{array}
$$

4.7. Let $w$ be the weight of the exponential with mean $\theta$. The second moment is $75 + 7.5^2 = 131.25$. From equating the first moments,

$$
\begin{array}{l} 5 (1 - w) + \theta w = 7. 5 \\ 5 - 5 w + \theta w = 7. 5 \\ w (\theta - 5) = 2. 5 \end{array} \tag {*} \quad (^ {\ast})
$$

From equating the second moments,

$$
\begin{array}{l} 5 0 (1 - w) + 2 w \theta^ {2} = 1 3 1. 2 5 \\ - 5 0 w + 2 w \theta^ {2} = 8 1. 2 5 \\ 2 w \left(\theta^ {2} - 2 5\right) = 8 1. 2 5 \\ \end{array}
$$

Dividing the first moment equation into the second moment equation eliminates $w$:

$$
\begin{array}{l} 2 (\theta + 5) = \frac {8 1 . 2 5}{2 . 5} \\ \theta = \frac {8 1 . 2 5}{2 . 5 (2)} - 5 = 1 1. 2 5 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 94 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

Plugging into $(^{*})$,

$$
w(6.25) = 2.5
$$

$$
w = \frac{2.5}{6.25} = 0.4
$$

To calculate skewness, we only need $\mathbf{E}[X^3]$, since we already know the first and second moments and the variance. For an exponential, $\mathbf{E}[X^3] = 6\theta^3$, so

$$
\begin{aligned}
\mathbf{E}[X^3] &amp;= 6(0.6(5^3) + 0.4(11.25^3)) = 3867.1875 \\
\gamma_1 &amp;= \frac{\mathbf{E}[X^3] - 3\mathbf{E}[X^2]\mu + 2\mu^3}{\sigma^3} \\
&amp;= \frac{3867.1875 - 3(131.25)(7.5) + 2(7.5^3)}{75^{3/2}} \\
&amp;= \frac{3867.1875 - 2953.125 + 843.75}{75^{3/2}} = \boxed{2.70633}
\end{aligned}
$$

4.8. The probability of the mixture is the mixed probability. For a two-parameter Pareto with $\alpha = 2$, $\theta = 100$, the probability is $\operatorname{Pr}(X \leq 200 \mid (\mathrm{i})) = 1 - \left(\frac{100}{200}\right)^2 = \frac{8}{9}$. For a two-parameter Pareto with $\alpha = 4$, $\theta = 3000$, it is $\operatorname{Pr}(X \leq 200 \mid (\mathrm{ii})) = 1 - \left(\frac{3000}{3200}\right)^4 = 0.227524$. The mixed probability is $\operatorname{Pr}(X \leq 200) = 0.8(8/9) + 0.2(0.227524) = \boxed{0.756616}$. (A)

4.9. $\operatorname{Pr}(N = 2)$ for the first component is $0.5^2 = 0.25$, and for the second component $\binom{4}{2}0.5^4 = 0.375$, so mixing them, $0.25p + 0.375(1 - p) = \boxed{0.375 - 0.125p}$. (E)

4.10. This is a mixture distribution. If we let $F_{1}(x)$ be the standard hospital stay distribution and $F_{2}(x)$ the accident stay distribution, we add $\ln 2$ to scale the distribution up to $F_{2}(x)$, so $F_{2}(x)$ is lognormal with $\mu = 7 + \ln 2$ and $\sigma = 2$. Equivalently, we could calculate $S_{2}(7500)$. By the Law of Total Probability,

$$
\begin{aligned}
\Pr(X > 15,000) &amp;= 0.75S_1(15,000) + 0.25S_2(15,000) \\
&amp;= 0.75\left[1 - \Phi\left(\frac{\ln 15,000 - 7}{2}\right)\right] + 0.25\left[1 - \Phi\left(\frac{\ln 7,500 - 7}{2}\right)\right] \\
&amp;= 0.75[1 - \Phi(1.31)] + 0.25[1 - \Phi(0.96)] \\
&amp;= 0.75(1 - 0.9049) + 0.25(1 - 0.8315) = \boxed{0.1135} \quad \text{(A)}
\end{aligned}
$$

4.11. We have a mixture of 2 Pareto distributions, and would like to find $x$ such that $F(x) = 0.5$, or equivalently $S(x) = 0.5$.

$$
S(x) = 0.6\left(\frac{500}{500 + x}\right) + 0.4\left(\frac{800}{800 + x}\right) = 0.5
$$

Multiplying out denominators,

$$
\begin{aligned}
300(800) + 300x + 320(500) + 320x &amp;= 0.5(400,000 + 1300x + x^2) \\
400,000 + 620x &amp;= 0.5x^2 + 650x + 200,000 \\
0.5x^2 + 30x - 200,000 &amp;= 0 \\
x &amp;= -30 + \sqrt{900 + 400,000} = \boxed{603.167} \quad \text{(B)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 95 -->

EXERCISE SOLUTIONS FOR LESSON 4
73

4.12. For the overall mixture distribution

$$
\begin{array}{l}
f(x) = 0.5 \left[ \frac {4}{100} \left(\frac {x}{100}\right) ^ {3} \right] + 0.5 \left(\frac {2 x}{100^{2}}\right) \\
F(x) = 0.5 \int_ {0} ^ {x} f(u) \, du \\
= 0.5 \left[ \left(\frac {x}{100}\right) ^ {4} + \left(\frac {x}{100}\right) ^ {2} \right]
\end{array}
$$

Setting this equal to 0.5 obtains the median.

$$
0.5 \left[ \left(\frac {x}{100}\right) ^ {4} + \left(\frac {x}{100}\right) ^ {2} \right] = 0.5
$$

Let $ y = \left(\frac{x}{100}\right)^2 $

$$
\begin{array}{l}
y^{2} + y - 1 = 0 \\
y = \frac {- 1 + \sqrt{5}}{2} = 0.618034 \\
x = 100 \sqrt{y} = \boxed{78.6151} \quad \text{(D)}
\end{array}
$$

4.13. The probability of 0 accidents is $ e^{-\lambda} $. We integrate this over the uniform distribution for each class:

Class 1: $ \frac{1}{0.8} \int_{0.2}^{1} e^{-\lambda} \, \mathrm{d}\lambda = \frac{e^{-0.2} - e^{-1}}{0.8} = 0.5636 $

Class 2: $ \frac{1}{1.6} \int_{0.4}^{2} e^{-\lambda} \, \mathrm{d}\lambda = \frac{e^{-0.4} - e^{-2}}{1.6} = 0.3344 $

The average is $ \frac{1}{2} (0.5636 + 0.3344) = \boxed{0.4490} $. (E)

4.14. The conditional probability of a loss less than 500 given $ \gamma $ is $ F(500 \mid \gamma) = 1 - e^{-500 / \gamma} $. We integrate this over $ \gamma $, using the density function of a single-parameter Pareto.

$$
\Pr (X < 500) = \int_{1000}^{\infty} \left(1 - e^{-500 / \gamma}\right) \frac{1000}{\gamma^{2}} \, \mathrm{d}\gamma
$$

We evaluate the integral.

$$
\begin{array}{l}
\Pr (X < 500) = - \frac{1000}{\gamma} - 2 e^{-500 / \gamma} \Bigg|_{1000}^{\infty} \\
= -2 + \frac{1000}{1000} + 2 e^{-500 / 1000} \\
= -1 + 2 e^{-1/2} = \boxed{0.2131}
\end{array}
$$

4.15. If $ N $ is the number of claims, $ 1 - \operatorname{Pr}(N = 0) = 1 - \frac{1}{(1 + \beta)^4} $. We integrate this over the mixing uniform distribution, which has density $ \frac{1}{2} $.

$$
1 - \Pr (N = 0) = \frac {1}{2} \int_{0}^{2} \left(1 - \frac {1}{(1 + \beta)^{4}}\right) \, \mathrm{d}\beta
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 96 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

$$
\begin{array}{l}
= \frac {1}{2} \left(2 + \left\lfloor \frac {1}{3 (1 + \beta) ^ {3}} \right\rfloor_ {0} ^ {2}\right) \\
= 1 + \frac {1}{2} \left(\frac {1}{81} - \frac {1}{3}\right) = \boxed {0.839506} \tag {A}
\end{array}
$$

4.16. We recognize the distribution as a single-parameter Pareto with $\theta = 4000$ and $\alpha = 5$. The mean, $\mathbf{E}[\lambda] = \frac{(5)(4000)}{4} = 5000$ and the second moment $\mathbf{E}[\lambda^2] = \frac{(5)(4000^2)}{3} = \frac{80,000,000}{3}$. Therefore, the variance of the distribution, $\mathrm{Var}(\lambda) = \frac{80,000,000}{3} - 5000^2 = \frac{5,000,000}{3}$. We will need this information for the formula:

$$
\begin{array}{l}
\operatorname {Var} (X) = \mathbf {E} \left[ \operatorname {Var} (X \mid \lambda) \right] + \operatorname {Var} \left(\mathbf {E} [ X \mid \lambda ]\right) \\
= \mathbf {E} [ \lambda^ {2} ] + \operatorname {Var} (3 \lambda) \\
= \frac {8 0 , 0 0 0 , 0 0 0}{3} + (9) \frac {5 , 0 0 0 , 0 0 0}{3} = \boxed {4 1, 6 6 6, 6 6 7} \tag {E}
\end{array}
$$

4.17. Let $PP$ be the pure premium.

$$
\operatorname {Var} (P P) = \operatorname {Var} \left(\mathbf {E} [ P P \mid N ]\right) + \mathbf {E} \left[ \operatorname {Var} (P P \mid N) \right]
$$

We will use the Bernoulli shortcut discussed in Section 3.3 on page 52.

$\mathbf{E}[PP \mid N]$ is a random variable. If $N = 1$, it assumes the value of $\frac{2}{3}(80) + \frac{1}{3}(160) = \frac{320}{3}$. When $N = 2$, each claim has expected value $\frac{1}{2}(80) + \frac{1}{2}(160) = 120$, so $PP$, which is the sum of 2 claims, has expected value $2(120) = 240$. The variance of this random variable is the product of the probabilities of $N = 1$ and $N = 2$ times the square of the difference between $\frac{320}{3}$ and 240:

$$
\operatorname {Var} \left(\mathbf {E} [ P P \mid N ]\right) = \left(\frac {3}{4}\right) \left(\frac {1}{4}\right) \left(\frac {3 2 0}{3} - 2 4 0\right) ^ {2} = 3 3 3 3 \frac {1}{3}
$$

$\operatorname{Var}(PP \mid N)$ is a random variable. When $N = 1$, the conditional variance is the product of the probabilities of 80 and 160 times the square of the difference between 160 and 80:

$$
\operatorname {Var} (P P \mid N = 1) = \left(\frac {2}{3}\right) \left(\frac {1}{3}\right) (1 6 0 - 8 0) ^ {2} = \frac {1 2 . 8 0 0}{9}
$$

When $N = 2$, the conditional variance of each loss is the product of the probabilities of 80 and 160 times the square of the difference between 160 and 80. Since there are two losses, this is multiplied by 2.

$$
\operatorname {Var} (P P \mid N = 2) = 2 \left(\frac {1}{2}\right) \left(\frac {1}{2}\right) (1 6 0 - 8 0) ^ {2} = 3 2 0 0
$$

The expected value of the $\operatorname{Var}(PP \mid N)$ is then

$$
\mathbf {E} \left[ \operatorname {Var} (P P \mid N) \right] = \frac {3}{4} \left(\frac {1 2 , 8 0 0}{9}\right) + \frac {1}{4} (3 2 0 0) = 1 8 6 6 \frac {2}{3}
$$

Putting it all together

$$
\operatorname {Var} (P P) = 3 3 3 3 \frac {1}{3} + 1 8 6 6 \frac {2}{3} = \boxed {5 2 0 0} \quad (\mathbf {D})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 97 -->

EXERCISE SOLUTIONS FOR LESSON 4
75

4.18. Let $I$ be the indicator of whether the risk is liability or property.

$$
\operatorname{Var}(X) = \operatorname{Var}\left(\mathbf{E}[X \mid I]\right) + \mathbf{E}\left[\operatorname{Var}(X \mid I)\right]
$$

$$
\mathbf{E}[X \mid \text{liability}] = \frac{300}{4 - 1} = 100
$$

$$
\operatorname{Var}(X \mid \text{liability}) = \frac{2 \cdot 300^2}{3 \cdot 2} - 100^2 = 20,000
$$

$$
\mathbf{E}[X \mid \text{property}] = \frac{1,000}{3 - 1} = 500
$$

$$
\operatorname{Var}(X \mid \text{property}) = \frac{2 \cdot 1,000^2}{2 \cdot 1} - 500^2 = 750,000
$$

By the Bernoulli shortcut (Section 3.3, page 52), since the two expected values are 400 apart and have probabilities $\frac{3}{4}$ and $\frac{1}{4}$,

$$
\operatorname{Var}\left(\mathbf{E}[X \mid I]\right) = \left(\frac{3}{4}\right)\left(\frac{1}{4}\right)(500 - 100)^2 = 30,000
$$

Also,

$$
\mathbf{E}\left[\operatorname{Var}(X \mid I)\right] = \left(\frac{3}{4}\right)(20,000) + \left(\frac{1}{4}\right)(750,000) = 202,500
$$

So the answer is

$$
\operatorname{Var}(X) = 30,000 + 202,500 = \boxed{232,500} \quad (\mathbf{C})
$$

4.19. $\operatorname{Var}(N) = \operatorname{Var}\left(\mathbf{E}[N \mid P]\right) + \mathbf{E}\left[\operatorname{Var}(N \mid P)\right] = \operatorname{Var}(P) + \mathbf{E}[P] = \frac{1}{12} + \frac{3}{2} = \boxed{\frac{19}{12}}$. (B)

4.20. $9.75 = \mathbf{E}\left[\operatorname{Var}(X \mid \lambda)\right] + \operatorname{Var}\left(\mathbf{E}[X \mid \lambda]\right)$

$$
\begin{array}{l}
= \mathbf{E}\left[\lambda^2\right] + \operatorname{Var}(\lambda) \\
= \frac{2\theta^2}{12} + \left(\frac{2\theta^2}{12} - \frac{\theta^2}{16}\right) = \frac{13}{48}\theta^2 \\
\end{array}
$$

$$
\theta^2 = 36
$$

$$
\theta = \boxed{6} \quad (\mathbf{C})
$$

4.21. Let $I =$ the random variable indicating the class.

$$
\operatorname{Var}(N) = \operatorname{Var}\left(\mathbf{E}[N \mid I]\right) + \mathbf{E}\left[\operatorname{Var}(N \mid I)\right]
$$

$\mathbf{E}[N \mid I]$ is a random variable which assumes the value 0.050 half the time and 0.210 half the time. The probabilities of 0.050 and 0.210 are each 0.50, and the difference of the two values is $0.210 - 0.050 = 0.160$, so by the Bernoulli shortcut, the variance of $\mathbf{E}[N \mid I]$ is $(0.50)(0.50)(0.160^2) = 0.0064$.

Similarly, $\operatorname{Var}(N \mid I)$ is a random variable which assumes two values, $0.227^2$ and $0.561^2$, each one half the time. The expected value of this random variable is $\frac{1}{2}(0.227^2 + 0.561^2) = 0.183125$.

Putting it all together

$$
\operatorname{Var}(N) = 0.0064 + 0.183125 = 0.189525
$$

$$
\sigma_N = \sqrt{0.189525} = \boxed{0.4353} \quad (\mathbf{D})
$$

This exercise can also be worked out by calculating first and second moments.

$$
\mathbf{E}[N] = 0.5(0.05) + 0.5(0.21) = 0.13
$$

$$
\mathbf{E}[N^2] = 0.5(0.05^2 + 0.227^2) + 0.5(0.21^2 + 0.561^2) = 0.206425
$$

$$
\operatorname{Var}(N) = 0.206425 - 0.13^2 = 0.189525
$$

$$
\sigma_N = \sqrt{0.189525} = \boxed{0.4353} \quad (\mathbf{D})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 98 -->

4. MIXTURES AND THE CONDITIONAL VARIANCE FORMULA

4.22. The expected present value of the claim is $0.5(10 / 1.04^3)$, and the present value of legal fees is $5 / 1.04^3$, for a total of $10 / 1.04^3 = 8.89$. We will compute the variance using the conditional variance formula. The legal expenses are not random and have no variance, so we'll ignore them. Let $I$ be the indicator variable for whether a payment is required, and $X$ the settlement value.

$$
\operatorname {V a r} (X) = \operatorname {V a r} \left(\mathbf {E} [ X \mid I ]\right) + \mathbf {E} \left[ \operatorname {V a r} (X \mid I) \right]
$$

The expected value of the claim is 0 with probability $50\%$ and $10 / 1.04^3$ with probability $50\%$. Thus the expected value can only have one of two values. It is a Bernoulli random variable. The Bernoulli shortcut says that its variance is

$$
\operatorname {V a r} \left(\mathbf {E} [ X \mid I ]\right) = (0. 5) (0. 5) \left(\frac {1 0}{1 . 0 4 ^ {3}}\right) ^ {2} = 1 9. 7 5 7 9
$$

The variance of the claim is 0 with probability $50\%$ and $(20 / 1.04^3)^2$ with probability $50\%$. The expected value of the variance is therefore

$$
\mathbf {E} \left[ \operatorname {V a r} (X \mid I) \right] = (0. 5) \left(0 + \left(\frac {2 0}{1 . 0 4 ^ {3}}\right) ^ {2}\right) = 1 5 8. 0 6 2 9
$$

Therefore, $\operatorname{Var}(X) = 19.7579 + 158.0629 = 177.8208$. The answer is

$$
8. 8 9 + 0. 0 2 (1 7 7. 8 2 0 8) = \boxed {1 2. 4 4 6 4} \quad (\mathbf {C})
$$

4.23. Naturally, if $N = 0$, both mean and variance are zero.

Using the conditional variance formula,

$$
\mathbf {E} \left[ \operatorname {V a r} (S \mid N) \right] = \frac {0 + 9 + 1 8}{3} = 9
$$

$$
\mathbf {E} \left[ \mathbf {E} [ S \mid N ] \right] = \frac {0 + 3 + 9}{3} = 4
$$

$$
\mathbf {E} \left[ \mathbf {E} [ S \mid N ] ^ {2} \right] = \frac {0 + 9 + 8 1}{3} = 3 0
$$

$$
\operatorname {V a r} \left(\mathbf {E} [ S \mid N ]\right) = 3 0 - 4 ^ {2} = 1 4
$$

$$
\operatorname {V a r} (S) = 9 + 1 4 = \boxed {2 3} \quad (\mathbf {C})
$$

4.24. A common error on this question was to calculate the variance of each $X_{i}$ and multiply by 101. Since the $X_{i}$'s are not unconditionally independent, the variance of $S_{101}$ is not the sum of the variances.

We use the conditional variance formula.

$$
\operatorname {V a r} \left(S _ {1 0 1}\right) = \mathbf {E} \left[ \operatorname {V a r} \left(S _ {1 0 1} \mid Q\right) \right] + \operatorname {V a r} \left(\mathbf {E} \left[ S _ {1 0 1} \mid Q \right]\right)
$$

$$
\mathbf {E} \left[ S _ {1 0 1} \mid Q \right] = 1 0 1 \mathbf {E} \left[ X _ {i} \mid Q \right] = 1 0 1 Q
$$

$$
\operatorname {V a r} \left(S _ {1 0 1} \mid Q\right) = 1 0 1 \operatorname {V a r} \left(X _ {i} \mid Q\right) = 1 0 1 Q (1 - Q)
$$

$$
\mathbf {E} [ Q ] = \frac {1}{1 + 9 9} = 0. 0 1
$$

$$
\mathbf {E} [ Q ^ {2} ] = \frac {a (a + 1)}{(a + b) (a + b + 1)} = \frac {2}{1 0 0 (1 0 1)}
$$

$$
\operatorname {V a r} (Q) = \frac {a b}{(a + b) ^ {2} (a + b + 1)} = \frac {9 9}{1 0 0 ^ {2} (1 0 1)}
$$

$$
\mathbf {E} \left[ 1 0 1 Q (1 - Q) \right] = 1 0 1 \left(\mathbf {E} [ Q ] - \mathbf {E} [ Q ^ {2} ]\right) = 1 0 1 \left(0. 0 1 - \frac {2}{1 0 0 (1 0 1)}\right) = 0. 9 9
$$

$$
\operatorname {V a r} (1 0 1 Q) = 1 0 1 ^ {2} \operatorname {V a r} (Q) = 0. 9 9 9 9
$$

$$
\operatorname {V a r} \left(S _ {1 0 1}\right) = 0. 9 9 + 0. 9 9 9 9 = \boxed {1. 9 8 9 9} \quad (\mathbf {B})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 99 -->

QUIZ SOLUTIONS FOR LESSON 4
77

# Quiz Solutions

4-1. The $X_{i}$'s are independent given $\theta$ but are not independent, so we can't just add up the individual variances. Instead, we'll use conditional variance, with $\theta$ being the condition.

$$
\mathbf {E} [ S \mid \theta ] = 5 0 \mathbf {E} [ X _ {i} \mid \theta ] = 5 0 \theta
$$

$$
\operatorname {V a r} (S \mid \theta) = 5 0 \operatorname {V a r} \left(X _ {i} \mid \theta\right) = 5 0 \theta
$$

Using conditional variance,

$$
\begin{array}{l}
\operatorname {V a r} (S) = \mathbf {E} [ \operatorname {V a r} (S \mid \theta) ] + \operatorname {V a r} (\mathbf {E} [ S \mid \theta ]) \\
= E _ {\theta} (5 0 \theta) + \operatorname {V a r} _ {\theta} (5 0 \theta) \\
= 5 0 \mathbf {E} [ \theta ] + 2 5 0 0 \operatorname {V a r} (\theta) \\
= 5 0 (2) + 2 5 0 0 \left(2 ^ {2} / 1 2\right) = \boxed {9 3 3 \frac {1}{3}} \\
\end{array}
$$

![img-1.jpeg](_assets/Lesson 04 - Mixtures and the Conditional Variance Formula/p99-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 100 -->

^{}[]



<!-- page 101 -->

## Part II

## Background Material for Long Term Coverages



<!-- page 102 -->

^{}[]
