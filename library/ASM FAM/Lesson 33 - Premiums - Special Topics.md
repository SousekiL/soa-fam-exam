<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 33 Premiums: Special Topics -->



<!-- page 687 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 33

## Premiums: Special Topics

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 6.6–6.7

### 33.1 The portfolio percentile premium principle

The portfolio percentile premium principle is an alternative to the equivalence principle. Rather than setting the premium equal to the expected value of future loss, set it so that the probability of a future loss is below a certain level. For example, set it so that the probability of future loss for a portfolio of $n$ policies is 5%, or equivalently, set it at the 95th percentile of the future loss of a portfolio of $n$ policies. Note:

1. For the case $n = 1$, namely one policy, we know how to calculate exact percentiles of future loss. However, the portfolio percentile principle may lead to silly results when $n = 1$. For example, the 95th percentile of the present value of benefits on a short-term term policy will be 0 if the probability of death is less than 5% in the term period. Then the portfolio percentile principle at the 95th percentile leads to a premium of 0.

2. For $n > 1$ policies, we cannot calculate the exact percentiles. Instead, we use a normal approximation. We know how to calculate the mean and variance of future loss.

3. The premium per policy based on the normal approximation is of the form $ \mathbf{E}[0L] + z_p \sqrt{\operatorname{Var}(0L) / n} $ since the variance of average future loss for a policy in a portfolio is the variance of the future loss for an individual policy divided by $n$. The premium depends on $n$, and is always higher than the equivalence principle premium, but converges to the equivalence principle premium as $n \to \infty$.

4. Both $ \mathbf{E}[0L] $ and $ \operatorname{Var}(0L) $ are functions of the premium.

On an exam, to make the calculation not too cumbersome, they would have to give you a policy that you could easily calculate the variance of the future loss for. Either it would be a whole life or endowment insurance, for which there are formulas, or a short term policy for which variance can be calculated directly. We'll do examples of both.

**EXAMPLE 33A** For a fully discrete 2-year term insurance on (60) with face amount 1000,

i) $ q_{60} = 0.01 $
ii) $ q_{60} = 0.02 $
iii) $ i = 0.05 $

The policy is sold to 100 policyholders.

Calculate the premium necessary so that the probability of a negative net future loss is 95%.

**SOLUTION**: The expected present value of the benefit per policy is

$$
1000 \left( \frac{0.01}{1.05} + \frac{0.02}{1.05^2} \right) = 27.6644
$$

The expected present value of the premiums is

$$
P \left(1 + \frac{0.99}{1.05}\right) = 1.942857P
$$

¹ $ z_p $ is the 100pth percentile of the standard normal distribution.



<!-- page 688 -->

33. PREMIUMS: SPECIAL TOPICS

So the expected future loss is $27.6644 - 1.942857P$.

The second moment of the future loss per policy is

$$
\begin{array}{l}
0.01 \left(\frac{1000}{1.05} - P\right)^2 + 0.02 \left(\frac{1000}{1.05^2} - P\left(1 + \frac{1}{1.05}\right)\right)^2 + 0.97 \left(-P\left(1 + \frac{1}{1.05}\right)\right)^2 \\
= 25,524 - 89.88230P + 3.783673P^2
\end{array}
$$

So the variance of future loss per policy is

$$
25,524 - 89.88230P + 3.783673P^2 - (27.6644 - 1.942857P)^2 = 24,759 + 17.61365P + 0.008980P^2
$$

Using the normal approximation, we set $P$ so that the $95^{\text{th}}$ percentile of the approximating normal distribution is 0, or

$$
\mathbf{E}[0L] + 1.645\sqrt{\operatorname{Var}(0L)/100} = 0
$$

or

$$
\begin{array}{l}
\mathbf{E}[0L]^2 = \frac{1.645^2 \operatorname{Var}(0L)}{100} \\
3.77469P^2 - 107.496P + 765.3190 = \frac{1.645^2}{100} (0.008980P^2 + 17.61365P + 24,759) \\
3.77445P^2 - 107.9730P + 95.33356 = 0 \\
P = \frac{107.9730 + \sqrt{10,218.75}}{2(3.77445)} = \boxed{27.694}
\end{array}
$$

The other root to the quadratic results in a loss $95\%$ of the time.

Compared to the equivalence principle premium of $27.6644 / 1.942857 = 14.239$, the premium seems high. But for larger portfolios, it converges to 14.239. For example, for 10,000 policies it would be 15.579.

EXAMPLE 33B For a fully continuous whole life insurance of 1 issued to $(x)$, you are given

i) $\tilde{A}_x = 0.16$
ii) $^2\tilde{A}_x = 0.06$
iii) $\tilde{a}_x = 21$

Calculate the premium necessary so that the probability that the net future loss for a portfolio of 10,000 policies is negative is 0.95.

SOLUTION: The expected value of future loss is $0.16 - 21P$. From $\tilde{A}_x$ and $\tilde{a}_x$, we deduce that $\delta = 0.04$. The variance of future loss for one policy is

$$
(0.06 - 0.16^2) \left(1 + \frac{P}{0.04}\right)^2 = 0.0344 (1 + 25P)^2
$$

We set $\mathbf{E}[0L] + 1.645\sqrt{\mathrm{Var}(0L) / 10,000} = 0$ and solve.

$$
\begin{array}{l}
0.16 - 21P + 0.01(1.645)\sqrt{0.0344}(1 + 25P) = 0 \\
0.16 - 21P + 0.003051 + 25(0.003051)P = 0 \\
0.163051 - 20.9237P = 0 \\
P = \boxed{0.00779}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 689 -->

33.2. EXTRA RISKS
667

# 33.2 Extra risks

When an insurance company insures someone with substandard underwriting characteristics, such as health problems, they make some assumption regarding the higher mortality. Actuarial Mathematics for Life Contingent Risks discusses three possible assumptions.

The first possibility is age rating. That means adding something to the person's age. For example, a 45-year old is treated as if he's 50 years old. This simple approach allows using the standard mortality tables. However, the limiting age would be lower for this person. For example, if $\omega = 121$ for a standard risk, this risk would be assumed to die at age 116. If the insurance policy goes to age 121 and the person survives past age 116, the company would have to assume $q_{x} = 1$ for $x \geq 116$.

The second possibility is to add a constant to the force of mortality. This is appealing from a mathematical viewpoint, since it is easy to calculate insurances from the standard mortality tables, as the following example shows.

**EXAMPLE 33C** $\star$ For a person with standard mortality:

i) $\tilde{A}_{50} = 0.2$ when calculated at $\delta = 0.04$
ii) $\tilde{A}_{50} = 0.16$ when calculated at $\delta = 0.05$

A person age 50 is a substandard risk with force of mortality $\mu_{50 + t}^{\prime} = \mu_{50 + t} + 0.01$, where a prime indicates substandard mortality.

Calculate the net premium for a fully continuous whole life insurance policy of 1 for this person if $\delta = 0.04$.

**SOLUTION**: Adding a constant to the force of mortality multiplies the survival probability. In our case, $p_{50}^{\prime} = p_{50}e^{-0.01t}$. Then

$$
\begin{array}{l}
\bar{a}_{50}^{\prime} = \int_{0}^{\infty} v^{t} p_{50}^{\prime} \, dt \\
= \int_{0}^{\infty} e^{-0.04t} e^{-0.01t} p_{50} \, dt \\
\end{array}
$$

which is an annuity with standard mortality but computed at $5\%$.

$$
\bar{a}_{50} @ 5\% = \frac{1 - 0.16}{0.05} = 16.8
$$

The annual net premium, which is computed at $4\%$, is $1 / \bar{a}_{50} @ 5\% - \delta = 1 / 16.8 - 0.04 = \boxed{0.01952}$.

The third possibility, the traditional method, is to multiply the mortality probabilities by a constant. This method requires recalculating the tables. It is possible that some of the resulting mortality rates will be greater than 1; they are replaced with 1.

# Exercises

## Portfolio percentile premium principle

33.1. $\star$ A 1-year term life insurance on (65) pays 1000 at the end of the year of death.

You are given that $q_{65} = 0.01$ and $v = 0.95$.

The single premium is set so that the probability of a net future loss on a portfolio of 500 policies is $5\%$.

Determine the premium.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 690 -->

33. PREMIUMS: SPECIAL TOPICS

33.2. For a single-premium whole life annuity-immediate on (65):

i) The annuity makes annual payments of 1.
ii) $A_{65} = 0.25$
iii) $A_{65} = 0.15$
iv) $d = 0.05$

The premium is set so that the probability of a net future loss on a portfolio of 1000 policies is $5\%$.

Determine the premium.

33.3. For an annual premium whole life insurance of 1000 on (65):

i) Benefits are paid at the end of the year of death.
ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$

The premium is set so that the probability of a net future loss on a portfolio of 100 policies is $1\%$.

Determine the premium.

33.4. A special fully discrete 2-year endowment insurance on (80) pays 1000 at the end of the year if death occurs in the first year. Otherwise it pays 2000 at the end of the second year.

You are given

i) $d = 0.05$
ii) $q_{80} = 0.1$

The premium is set so that the probability of a net future loss on a portfolio of 100 such policies is 0.05.

Determine the premium.

33.5. [SOA3-F04:21] For a fully discrete whole life insurance of 100,000 on each of 10,000 lives age 60, you are given:

i) The future lifetimes are independent.
ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$
iv) $\pi$ is the premium for each insurance of 100,000.

Using the normal approximation, calculate $\pi$ such that the probability of a positive loss is $1\%$.

33.6. [150-F87:A3] (7 points) $\pi(n)$ is a special level annual premium for a fully-discrete whole life insurance of 1000 issued to $(x)$. Using the normal approximation, $\pi(n)$ has been determined such that the probability of a positive total loss on $n$ independent such policies is 0.05. You are given:

i) $A_{x} = 0.125$
ii) $A_{x} = 0.035$
iii) $d = 0.05$

(a) Write an expression for the loss random variable for a single policy with premium $\pi(n)$.
(b) Determine the expected value and the variance of the loss random variable for such a policy in terms of $\pi(n)$.
(c) Determine an expression for $\pi(n)$ in terms of $n$.
(d) Calculate $H = \lim_{n\to \infty}\pi (n)$ and show that the annual net premium determined using the equivalence principle is equal to $H$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 691 -->

EXERCISES FOR LESSON 33
669

## Extra risks

33.7. The net single premium of a continuous annuity on $(x)$ is 15.5 at $\delta = 0.04$ and 10.2 at $\delta = 0.06$, assuming standard mortality.

A substandard risk has a force of mortality that is 0.02 higher than the standard force of mortality at all ages.

Calculate the net single premium for a unit continuous whole life insurance on this risk at $\delta = 0.04$

33.8. A fully discrete whole life insurance of 1 is sold to someone age $x$ whose force of mortality is 0.005 higher than the standard force at all durations.

The expected present value of the insurance is calculated at $i = 0.05$. It can be expressed as

$$
b + c \bar{a}_x
$$

where $\bar{a}_x$ is computed using standard mortality but a revised interest rate.

Determine $b, c$, and the revised interest rate.

Additional old SOA Exam LTAM questions: S19:B1(b),(c)

Multiple choice sample questions: 6.4

## Solutions

33.1. The expected loss is $1000(0.01)(0.95) - P = 9.5 - P$. The variance is $1000^2(0.01)(0.99)(0.95^2) = 8934.8$. Thus

$$
P = 9.5 + 1.645\sqrt{8934.8 / 500} = \boxed{16.45}
$$

33.2. Since the premium is paid at the beginning for sure, the only variance is from the benefit. The expected value of the future loss is

$$
a_{65} - P = \frac{1 - 0.25}{0.05} - 1 - P = 14 - P
$$

The variance of future loss is

$$
\frac{0.15 - 0.25^2}{0.05^2} = 35
$$

So the premium is $14 + 1.645\sqrt{35 / 1000} = \boxed{14.3078}$.

33.3. The expected future loss per policy is

$$
1000A_{65} - P \bar{a}_{65} = 354.77 - 13.5498P
$$

The variance of future loss per policy is

$$
(^2 A_{65} - A_{65}^2) \left(S + \frac{P}{d}\right)^2 = (0.15420 - 0.35477^2)(1000 + 21P)^2 = 0.0283382(1000 + 21P)^2
$$

The $99^{\text{th}}$ percentile of a standard normal is 2.326. We set $\mathbf{E}[0L] + 2.326\sqrt{\operatorname{Var}(0L) / 100} = 0$.

$$
\begin{array}{l}
354.77 - 13.5498P + 2.326\sqrt{0.0283382}(100 + 2.1P) = 0 \\
393.93 - 12.7275P = 0 \\
P = \boxed{30.95}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 692 -->

33. PREMIUMS: SPECIAL TOPICS

33.4. The expected future loss is

$$
1000(0.1)(0.95) + 2000(0.9)(0.95^2) - P(1 + (0.95)(0.9)) = 1719.5 - 1.855P
$$

The loss if death occurs in the first year is $1000(0.95) - P = 950 - P$. Otherwise, the loss is $2000(0.95^2) - 1.95P = 1805 - 1.95P$. The difference is $855 - 0.95P$. By the Bernoulli shortcut, the variance of this Bernoulli variable is therefore $(0.1)(0.9)(855 - 0.95P)^2$. In calculating the standard deviation, we have to be a little careful, since we want it to be positive, so we use $\sqrt{(0.1)(0.9)} (0.95P - 855)$ in order to make it positive, since $P$ is higher than the equivalence premium of $1719.5 / 1.855 = 926.95$. Then we set up an equation for $P$ and solve.

$$
\begin{array}{l}
1719.5 - 1.855P + 1.645(0.3)(0.95P - 855)(0.1) = 0 \\
1677.306 - 1.80812P = 0 \\
P = \boxed{927.65}
\end{array}
$$

33.5. The mean loss per policy is

$$
100,000A_{60} - \pi \bar{a}_{60} = 29,028 - 14.9041\pi
$$

The standard deviation for a single policy is

$$
\begin{array}{l}
\left(\sqrt{2A_{60} - A_{60}^2}\right) \left(100,000 + \frac{\pi}{d}\right) \\
= \sqrt{0.10834 - 0.29028^2} \left(100,000 + \frac{1.05}{0.05}\pi\right) \\
= \sqrt{0.0240775} \left(100,000 + \frac{1.05}{0.05}\pi\right) \\
= 15,516.93 + 3.25856\pi
\end{array}
$$

For 10,000 policies, the standard deviation per policy is divided by 100. The $99^{\text{th}}$ percentile of the standard normal distribution is 2.326. Therefore, we need

$$
29,028 - 14.9041\pi + \frac{2.326}{100} (15,516.93 + 3.25856\pi) = 0
$$

$$
29,388.92 - 14.8283\pi = 0\pi = \frac{29,388.92}{14.8283} = \boxed{1982}
$$

33.6.

1. $L = 1000v^{T_x} - \pi(n)\bar{a}_{T_x}$

2.

$$
\begin{array}{l}
\mathbf{E}[L] = 1000A_x - \pi(n)\bar{a}_x \\
= 125 - \left(\frac{1 - 0.125}{0.05}\right)\pi(n) \\
= 125 - 17.5\pi(n)
\end{array}
$$

$$
\begin{array}{l}
\operatorname{Var}(L) = \left(^2A_x - A_x^2\right) \left(1000 + \frac{\pi(n)}{d}\right)^2 \\
= (0.035 - 0.125^2) \left(1000 + \frac{\pi(n)}{0.05}\right)^2 \\
= 0.019375(1000 + 20\pi(n))^2
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 693 -->

EXERCISE SOLUTIONS FOR LESSON 33
671

3. We want the $95^{\text{th}}$ percentile of the loss to be 0. For the normal approximation, that means $\mathbf{E}[L] + 1.645\sqrt{\operatorname{Var}(L)/n} = 0$. The reason $\operatorname{Var}(L)$ is divided by $n$ is that the variance for the portfolio of $n$ policies is $n$ times the variance of $L$. When calculated on a per-policy basis, this is divided by $n^2$. So the variance per policy for the portfolio is the variance for one policy divided by $n$.

Let's now derive an expression for $\pi (n)$.

$$
\begin{array}{l}
125 - 17.5\pi(n) + 1.645\left(\sqrt{0.019375/n} (1000 + 20\pi(n))\right) = 0 \\
125 + \frac{228.9743}{\sqrt{n}} + \pi(n)\left(-17.5 + \frac{4.579486}{\sqrt{n}}\right) = 0 \\
\pi(n) = \frac{125\sqrt{n} + 228.9743}{17.5\sqrt{n} - 4.579486} \\
\end{array}
$$

4. As $n \to \infty$, the $\sqrt{n}$ terms dominate the constants, so $H = 125/17.5 = 7\frac{1}{7}$. $H = 1000A_x / \bar{a}_x$, which is the equivalence principle premium.

33.7. We'll use primes for substandard functions.

$$
\begin{array}{l}
\bar{a}_x' = \int_0^\infty v_t^p p_x' \, dt \\
= \int_0^\infty e^{-0.06t} p_x \, dt = 10.2 \\
\bar{A}_x' = 1 - 0.04(10.2) = \boxed{0.592} \\
\end{array}
$$

33.8.

$$
\begin{array}{l}
\bar{a}_x' = \sum_{k=0}^\infty v^k \chi p_x' \\
= \sum_{k=0}^\infty \frac{e^{-0.005k}}{1.05^k} \chi p_x \\
\end{array}
$$

This is an annuity at interest rate $j$. The equivalent interest rate $j$ is

$$
\begin{array}{l}
1 + j = \frac{1.05}{e^{-0.005}} = 1.0552631 \\
j = \boxed{0.0552631} \\
\end{array}
$$

The expected present value of the insurance is $1 - d\bar{a}_x = 1 - (0.05/1.05)\bar{a}_x$. We conclude that $b = \boxed{1}$ and $c = -0.05/1.05 = \boxed{-0.047619}$.

![img-0.jpeg](_assets/Lesson 33 - Premiums - Special Topics/p693-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 694 -->

^{}[]



<!-- page 695 -->

# Part VII

## Policy Values



<!-- page 696 -->

^{}[]
