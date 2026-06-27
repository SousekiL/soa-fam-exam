<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 6 Distribution Tail Behavior -->



<!-- page 96 -->

# Section 6

## Distribution Tail Behavior

The material in this section relates to Section 3.4.1 - 3.4.2 of “Loss Models”. The suggested time frame for this section is 1 hour. There has been very infrequent reference to this topic on the exam. Later topics do not depend on this material, and it can be postponed and covered at a later time.

## 6.1 Measuring Tail Weight Using Existence of Moments

A right tail of the distribution for random variable $X$ is an interval of the form $(x, \infty)$. The right-tail probability is

$$
P[X > x] = S_X(x) = 1 - F_X(x) = \int_{x}^{\infty} f_X(t) \, dt
$$

($S_X$ is the survival function of $X$). A random variable with a lot of probability in the right tails is said to have “heavy right tails”, or just heavy tails. Heavy tails are characteristic of a random variable that has relatively high probability for large numerical outcomes. The opposite would be true for a light-tailed distribution. There are various ways of classifying tails as heavy or light.

One classification considers the moments of $X$. Under this classification, distributions for which $E[X^k]$ is finite for all $k > 0$ indicate a light right tail, and distributions for which $E[X^k]$ is infinite for $k$ above a certain value indicate a heavy right tail. Any distribution on $(0, \infty)$ whose pdf is proportional (or asymptotically proportional) to $\frac{1}{x^n}$ will have heavy right tails because $E[X^k]$ will be infinite for $k \geq n - 1$. Any distribution $(0, \infty)$ whose pdf is proportional to $x^n e^{-bx}$, with $b > 0$, will have a light right tail since

$$
\int_{0}^{\infty} x^n \times e^{-bx} \, dx < \infty \text{ if } n > 0 \text{ and } b > 0.
$$

Heavy right-tailed distributions from the FAM Exam table of distributions based on this existence of moments classification are: Pareto, inverse Pareto, loglogistic, paralogistic, inverse paralogistic, inverse gamma (and inverse exponential) and inverse Weibull.

Light right-tailed distributions from the FAM Exam table of distributions based on this existence of moments classification are: gamma (and exponential), Weibull, normal, lognormal, and inverse Gaussian.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 97 -->

82
Section 6 Distribution Tail Behavior

## 6.2 Comparing the Tail Weights of Two Distributions

The tail weights of two distributions can be compared by taking the limit of the ratio of their survival functions. Suppose that $X$ and $Y$ are two continuous random variables. Then

$$
\lim_{x \rightarrow \infty} \frac{S_X(x)}{S_Y(x)} = \lim_{x \rightarrow \infty} \frac{f_X(x)}{f_Y(x)} \text{ (this follows from l'Hospital's rule).} \tag{6.1}
$$

Suppose that the limit is $\lim_{x \to \infty} \frac{S_X(x)}{S_Y(x)} = \lim_{x \to \infty} \frac{f_X(x)}{f_Y(x)} = c$.

- We define the relative tail weights of $X$ and $Y$ as follows:
- if $c = 0$, we say that $X$ has a lighter right tail than $Y$
- if $0 < c < \infty$, we say that $X$ and $Y$ have similar (proportional) right tails
- if $c = \infty$, we say that $X$ has a heavier right tail than $Y$

**Example 6.1.** Compare the tail weights of the inverse Pareto distribution and the inverse gamma distribution (assume the inverse gamma distribution has $\alpha > 1$).

**Solution.**

$$
\frac{f_{\text{invPareto}}(x)}{f_{\text{invgamma}}(x)} = \frac{\tau \theta x^{\tau - 1}}{(x + \theta)^{\tau + 1}} \times \frac{x \times \Gamma(\alpha)}{(\theta^* / x)^{\alpha} \times e^{-\theta^* / x}} = \frac{\tau \theta \times \Gamma(\alpha)}{(\theta^*)^{\alpha}} \times \frac{x^{\tau + \alpha} \times e^{\theta^* / x}}{(x + \theta)^{\tau + 1}}.
$$

$$
\lim_{x \rightarrow \infty} e^{\theta^* / x} = e^0 = 1; \quad \frac{x^{\tau + \alpha}}{(x + \theta)^{\tau + 1}} = \left(\frac{x}{x + \theta}\right)^{\tau + 1} \times x^{\alpha - 1} \rightarrow \infty \text{ as } x \rightarrow \infty \text{ (since } \alpha > 1\text{)}.
$$

The inverse Pareto has a heavier tail than the inverse gamma with $\alpha > 1$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 98 -->

Section 6 Problem Set
83

# Section 6 Problem Set

## Distribution Tail Behavior

1. *Using the criterion of existence of moments, determine which of the following distributions have heavy tails.*

I. Normal distribution with mean $\mu$, variance $\sigma^2$.
II. Lognormal distribution with parameters $\mu$ and $\sigma^2$.
III. Single parameter Pareto.

(A) I only
(B) II only
(C) III only
(D) All but I
(E) All but II

2. *You are given that $X$ has pdf $f(x) = \frac{4/x}{1+x^x}$ for $0 < x < \infty$. How many of the following distributions have heavier right tail weight than $X$?*

I. Pareto with $\alpha = 1$
II. Pareto with $\alpha > 1$
III. Paralogistic with $\alpha = 1$
IV. Inverse paralogistic with $\tau > 1$

(A) 0
(B) 1
(C) 2
(D) 3
(E) 4

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 99 -->

84
Section 6 Distribution Tail Behavior

## Section 6 Problem Set Solutions

1. I. All moments of a normal distribution exist, so the tail is not heavy.

II. From the FAM Exam table, the $k$th moment of the lognormal is $E[X^k] = e^{\mu k + \frac{1}{2}\sigma^2 k^2}$, which is finite for every $k$. All moments exist, so the tail is not heavy.

III. From the FAM Exam table, the $k$th moment of the single parameter Pareto with parameters $\alpha$ and $\theta$ is $E[X^k] = \frac{\alpha\theta^k}{\alpha - k}$, which exists only for $k < \alpha$. The tail is heavy.

Answer C

2. I. $\frac{f(x)}{f_1(x)} = \frac{4/\pi}{1+x^2} \times \frac{(x+\theta)^2}{\theta} \rightarrow \frac{4}{\pi\theta}$ as $x \to \infty$. Same right tail weight.

II. $\frac{f(x)}{f_{11}(x)} = \frac{4/\pi}{1+x^2} \times \frac{(x+\theta)^{\alpha+1}}{\alpha\theta^{\alpha}} = \frac{4}{\pi\alpha\theta^{\alpha}} \times \frac{(x+\theta)^2}{1+x^2} \times (x+\theta)^{\alpha-1} \rightarrow \infty$ as $x \to \infty$. $X$ has heavier right tail weight.

III. $\frac{f(x)}{f_{111}(x)} = \frac{4/\pi}{1+x^2} \times \theta[1 + (x/\theta)]^2 = \frac{4\theta}{\pi} \times \frac{[1 + (x/\theta)]^2}{1+x^2} \rightarrow \frac{4\theta}{\pi}$ as $x \to \infty$. Same right tail weight.

IV. $\frac{f(x)}{f_{1\nu}(x)} = \frac{4/\pi}{1+x^2} \times \frac{x[1 + (x/\theta)^*]^{\tau+1}}{\tau^2(x/\theta)^{\tau^2}} = \frac{4}{\pi\tau^2} \times \frac{x[1 + (x/\theta)^*]^{\tau+1}}{1+x^2} \rightarrow \infty$ as $x \to \infty$ since $\tau > 1$. $X$ has heavier right tail weight.

Answer C

![img-0.jpeg](_assets/Section 6 Distribution Tail Behavior/p99-i0-img-0.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
