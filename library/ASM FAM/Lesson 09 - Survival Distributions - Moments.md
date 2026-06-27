<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 9 Survival Distributions: Moments -->



<!-- page 173 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 9

# Survival Distributions: Moments

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 2.5–2.6

## 9.1 Complete

### 9.1.1 General

In International Actuarial Notation (IAN), the expected value of future lifetime for $(x)$, $\mathbf{E}[T_x]$ is denoted by $\hat{e}_x$. There is no symbol in International Actuarial Notation for $\operatorname{Var}(T_x)$. Expected future lifetime is also known as the **complete expectation of life**, or as **complete life expectancy**.

The **expected value of a random variable** $X$ is defined as $\int_{-\infty}^{\infty} x f(x) \, \mathrm{d}x$. Since $T_x$ has density $_t p_x \mu_{x+t}$ and the density is positive only for $x \geq 0$, complete expectation of life is

$$
\hat{e}_x = \int_0^{\infty} t \, {}_t p_x \mu_{x+t} \, \mathrm{d}t \tag{9.1}
$$

Similarly, the second moment of $T_x$ is

$$
\mathbf{E} \left[ T_x^2 \right] = \int_0^{\infty} t^2 \, {}_t p_x \mu_{x+t} \, \mathrm{d}t
$$

The variance of $T_x$ is the second moment minus the mean squared.

However, under the three additional assumptions for survival functions discussed on page 92, alternative formulas that are easier to evaluate can be derived by integration by parts:

$$
\hat{e}_x = \int_0^{\infty} {}_t p_x \, \mathrm{d}t \tag{9.2}
$$

$$
\mathbf{E} \left[ T_x^2 \right] = 2 \int_0^{\infty} t \, {}_t p_x \, \mathrm{d}t \tag{9.3}
$$

$$
\operatorname{Var}(T_x) = 2 \int_0^{\infty} t \, {}_t p_x \, \mathrm{d}t - \hat{e}_x^2 \tag{9.4}
$$

Figure 9.1 shows life expectancy for a typical mortality table.

Sometimes we're interested in the average number of years lived within the next $n$ years. In other words, let $X$ be the minimum of the number of years one lives and $n$, where $n$ doesn't have to be an integer but usually is. We would like the expected value of $X$, or $\mathbf{E}\left[\min(T_x, n)\right]$. The IAN symbol for this concept is $\hat{e}_{x:\overline{n}!}$. It is called the **$n$-year temporary complete life expectancy**. The formula based on the definition of expectation is

$$
\hat{e}_{x:\overline{n}!} = \mathbf{E} \left[ \min(T_x, n) \right] = \int_0^n t \, {}_t p_x \mu_{x+t} \, \mathrm{d}t + n \, {}_n p_x \tag{9.5}
$$

Those who die within $n$ years are represented in the integral, and the survivors are represented by the second summand $n \, {}_n p_x$.

The second moment of $\min(T_x, n)$ is

$$
\mathbf{E} \left[ \left(\min(T_x, n)\right)^2 \right] = \int_0^n t^2 \, {}_t p_x \mu_{x+t} \, \mathrm{d}t + n^2 \, {}_n p_x
$$



<!-- page 174 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

![img-0.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p174-i0-img-0.jpeg)
Figure 9.1: Graph of  $\hat{e}_x$

Once again, integrating by parts yields a simpler formula in which no summand is added to the integral:

$$
\hat {e} _ {x: m} = \int_ {0} ^ {n} t p _ {x} d t \tag {9.6}
$$

$$
\mathbf {E} \left[ (\min  \left(T _ {x}, n\right)) ^ {2} \right] = 2 \int_ {0} ^ {n} t _ {t} p _ {x} d t \tag {9.7}
$$

EXAMPLE 9A For (30), you are given

$$
\mu_ {3 0 + t} = \left\{ \begin{array}{l l} 0. 0 1 &amp; 0 <   t \leq 1 0 \\ 0. 0 2 &amp; t > 1 0 \end{array} \right.
$$

Calculate  $\hat{e}_{30}$

SOLUTION: Let's calculate  $t p_{30}$ . For  $t \leq 10$ :

$$
{ } _ { t } p _ { 3 0 } = \exp \left( - \int _ { 0 } ^ { t } 0 . 0 1 \, \mathrm{d}u \right) = e ^ { - 0 . 0 1 t }
$$

For  $t > 10$ :

$$
{ } _ { t } p _ { 4 0 } = \exp \left( - \int _ { 0 } ^ { t } 0 . 0 2 \, \mathrm{d}u \right) = e ^ { - 0 . 0 2 t }
$$

$$
{ } _ { t } p _ { 3 0 } = ( { } _ { 1 0 } p _ { 3 0 } ) ( { } _ { t - 1 0 } p _ { 4 0 } ) = e ^ { - 0 . 1 - 0 . 0 2 t + 0 . 2 } = e ^ { 0 . 1 - 0 . 0 2 t }
$$

Using formula (9.2),

$$
\begin{array}{l} \hat {e} _ {3 0} = \int_ {0} ^ {\infty} t p _ {3 0} d t \\ = \int_ {0} ^ {1 0} e ^ {- 0. 0 1 t} d t + \int_ {1 0} ^ {\infty} e ^ {0. 1 - 0. 0 2 t} d t \\ = 1 0 0 (1 - e ^ {- 0. 1}) + 5 0 e ^ {0. 1} (e ^ {- 0. 2}) = \boxed {5 4. 7 5 8 1} \\ \end{array}
$$

![img-1.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p174-i1-img-1.jpeg)

$$
\mu_ {x} = \frac {1}{2} \left(\frac {x ^ {- 1 / 2}}{1 0 - \sqrt {x}}\right) \quad x <   1 0 0
$$

Calculate  $\hat{e}_{50}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 175 -->

9.1. COMPLETE
153

## 9.1.2 Special mortality laws

### Constant force of mortality

If $\mu$ is constant, then future lifetime is exponential, so

$$
\hat{e}_x = \frac{1}{\mu} \tag{9.8}
$$

$$
\operatorname{Var}(T_x) = \frac{1}{\mu^2} \tag{9.9}
$$

The $n$-year temporary complete life expectancy is:

$$
\hat{e}_{x:\overline{m}} = \int_0^n e^{-\mu t} \, dt = \frac{1 - e^{-\mu n}}{\mu}
$$

and the variance of temporary future lifetime can be calculated by calculating the second moment:

$$
\begin{aligned}
\mathbf{E}\left[\left(\min(T_x, n)\right)^2\right] &amp;= 2 \int_0^n t e^{-\mu t} \, dt \\
\int_0^n t e^{-\mu t} \, dt &amp;= - \left. \frac{t e^{-\mu t}}{\mu} \right|_0^n + \frac{1}{\mu} \int_0^n e^{-\mu t} \, dt \\
&amp;= - \frac{n e^{-\mu n}}{\mu} + \frac{1 - e^{-\mu n}}{\mu^2} \\
&amp;= \frac{1 - (1 + \mu n) e^{-\mu n}}{\mu^2}
\end{aligned}
$$

and then calculating $\operatorname{Var}\bigl(\min(T_x, n)\bigr) = \mathbf{E}\bigl[\bigl(\min(T_x, n)\bigr)^2\bigr] - \hat{e}_{x:\overline{m}}^2$.

Temporary moments for exponentials do not appear often on exams.

### Uniform and beta

If age at death is uniformly distributed on $(0, \omega]$ then remaining lifetime for $(x)$ follows a uniform distribution. The mean is $(\omega - x)/2$, and is the same as the midrange and the median, and the variance is $(\omega - x)^2/12$. If survival follows a beta distribution with parameters $\alpha$ and $\omega$, or $\mu_x = \alpha / (\omega - x)$, then

$$
\mathbf{E}[T_x] = \frac{\omega - x}{\alpha + 1} \tag{9.10}
$$

and

$$
\operatorname{Var}(T_x) = \frac{\alpha (\omega - x)^2}{(\alpha + 1)^2 (\alpha + 2)} \tag{9.11}
$$

**EXAMPLE 9B** Future lifetime of (20) is subject to force of mortality $\mu_x = 0.5 / (100 - x)$, $x < 100$.

Calculate $\hat{e}_{20}$.

**SOLUTION:** We recognize the mortality distribution as beta with $\alpha = 0.5$, $\omega = 100$. As discussed above,

$$
\mathbf{E}[T_x] = \frac{\omega - x}{\alpha + 1} = \frac{80}{3/2} = \boxed{53\frac{1}{3}}
$$

**EXAMPLE 9C** Kevin and Kira are age 30.

i) Kevin's future lifetime is uniformly distributed with $\omega = 100$.

ii) The force of mortality for Kira is

$$
\mu_{30+1} = \frac{\alpha}{70 - t}
$$

iii) Kira's probability of survival to age 80 is twice as high as Kevin's.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 176 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

Determine Kira's expected future lifetime.

SOLUTION: Probability Kevin survives to 80 is

$$
S O P 3 0 = \frac {\omega - 8 0}{\omega - x} = \frac {1 0 0 - 8 0}{1 0 0 - 3 0} = \frac {2}{7}
$$

Kira's survival is beta, so  $_tp_y$  for her is  $\left(\frac{\omega - y - t}{\omega - y}\right)^{\alpha}$ , and here  $\omega = 100$ ,  $y = 30$ , and  $t = 50$ , so from (iii),

$$
\begin{array}{l} \left(\frac {7 0 - 5 0}{7 0}\right) ^ {\alpha} = 2 \left(\frac {2}{7}\right) \\ \alpha \ln (2 / 7) = \ln (4 / 7) \\ \alpha (- 1. 2 5 2 7 6) = - 0. 5 5 9 6 2 \\ \alpha = \frac {- 0 . 5 5 9 6 2}{- 1 . 2 5 2 7 6} = 0. 4 4 6 7 \\ \end{array}
$$

Then since Kira's survival is beta, the expected value is

$$
\hat {e} _ {3 0} = \frac {\omega - y}{\alpha + 1} = \frac {7 0}{1 . 4 4 6 7} = \boxed {4 8. 3 9}
$$

To calculate temporary life expectancy under a uniform distribution, it is not necessary to integrate. Instead, use the double expectation formula (equation (1.3) on page 8). The condition is whether  $T_{x} > n$  or not. For those lives surviving  $n$  years,  $\min(T_{x}, n) = n$ . For those lives not surviving  $n$  years, average future lifetime is  $n/2$ , since future lifetime is uniformly distributed. Therefore,

$$
\begin{array}{l} \hat {e} _ {x: \text {I f f}} = _ {n} p _ {x} (n) + _ {n} q _ {x} (n / 2) \\ = \frac {\omega - x - n}{\omega - x} (n) + \frac {n}{\omega - x} \left(\frac {n}{2}\right) \tag {9.12} \\ \end{array}
$$

Just remember the logic behind this equation, not the equation itself.

EXAMPLE 9D Future lifetime of (20) is subject to force of mortality  $\mu_{x} = \frac{1}{100 - x}, x < 100$ .

Calculate  $\hat{e}_{20:50}$

SOLUTION: The survival function is uniform with  $\omega = 100$ . For those who survive 50 years,  $\min (T_{20},50) = 50$ . For those who don't, the average future lifetime is 25. Therefore

$$
\begin{array}{l} \hat {e} _ {2 0: 5 0} = s o p _ {2 0} (5 0) + s o q _ {2 0} (2 5) \\ = \frac {3}{8} (5 0) + \frac {5}{8} (2 5) = \frac {2 7 5}{8} = \boxed {3 4. 3 7 5} \\ \end{array}
$$

Another method for computing temporary life expectancies under a uniform distribution is the trapezoidal rule. The idea of this rule is that to compute  $\int_0^n {}_tp_x\mathrm{d}t$ , since the function is linear, we evaluate the area of the trapezoid bounded horizontally by the  $t$ -axis and the slanted line  $t p_{x}$  and vertically by the two lines  $t = 0$  and  $t = n$ . The area of this trapezoid is  $\hat{e}_{x:\mathrm{ff}} = 0.5(1 + {}_n p_x)(n)$ . You can easily show that this formula is equivalent to equation (9.12).

Let's apply the trapezoidal rule to Example 9D. We need to integrate  $_tp_{20}$  from  $t = 0$  to  $t = 50$ . The integral is the area of this trapezoid:

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 177 -->

9.1. COMPLETE

![img-2.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p177-i0-img-2.jpeg)

At $t = 0$, $p_{20} = 1$. At $t = 50$, $p_{20} = 3/8$. We multiply the average of these two heights, $0.5(1 + 3/8) = 11/16$, by the width of the trapezoid, 50, to obtain $50(11/16) = 275/8 = 34.375$.

We will discuss the trapezoidal rule in more detail on page 197.

? Quiz 9-2 Future lifetime for (20) follows a uniform distribution with $\omega = 120$. The $n$-year temporary complete life expectancy for (20) is 48. Determine $n$.

We can calculate the variance of temporary future lifetime under uniform survival time using the conditional variance formula (equation (4.1) on page 62).

EXAMPLE 9E [Continuation of Example 9D] Future lifetime of (20) is subject to force of mortality $\mu_{x} = \frac{1}{100 - x}$, $x < 100$.

Calculate $\operatorname{Var}\bigl( \min(T_{20}, 50) \bigr)$.

SOLUTION: The condition $l$ is $T_{20} > 50$. Using this condition,

$$
\begin{array}{l}
\operatorname{E}[\min(T_{20}, 50) \mid T_{20} > 50] = 50 \\
\operatorname{Var}\bigl( \min(T_{20}, 50) \mid T_{20} > 50 \bigr) = 0 \\
\operatorname{E}[\min(T_{20}, 50) \mid T_{20} \leq 50] = 25 \\
\operatorname{Var}\bigl( \min(T_{20}, 50) \mid T_{20} \leq 50 \bigr) = \frac{50^2}{12} \\
\end{array}
$$

For the previous line, we used the fact that $\min(T_{20}, 50) \mid T_{20} \leq 50$ is uniformly distributed on $[0, 50]$.

$$
\begin{array}{l}
\operatorname{Var}\bigl( \min(T_{20}, 50) \bigr) = \operatorname{E}[0, 50^2/12] + \operatorname{Var}(50, 25) \\
= 50q_{20}\left(\frac{50^2}{12}\right) + 50p_{20} 50q_{20}(50 - 25)^2 \\
\end{array}
$$

For the previous line, we used the Bernoulli shortcut (Section 3.3) to evaluate the variance.

$$
\operatorname{Var}\bigl( \min(T_{20}, 50) \bigr) = \left(\frac{5}{8}\right)\left(\frac{2500}{12}\right) + \left(\frac{3}{8}\right)\left(\frac{5}{8}\right)(625) = \boxed{276.6927}
$$

These methods for calculating mean and variance of future lifetime work not only for uniform mortality, but for any case in which mortality is uniformly distributed throughout the temporary period. An important case, which

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 178 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

will be discussed in Lesson 11, is when mortality is uniform for one year. Suppose mortality for $(x)$ is uniformly distributed over the next year. Then formula (9.12) with $n = 1$ becomes

$$
\hat{e}_{x:\overline{11}} = p_x + 0.5 q_x \tag{9.13}
$$

EXAMPLE 9F You are given that mortality for $(x)$ for the next year is uniformly distributed over the year.

Demonstrate that

$$
\operatorname{Var}\bigl(\min(T_x, 1)\bigr) = \frac{p_x q_x}{4} + \frac{q_x}{12}
$$

SOLUTION: The mean of a uniform random variable on $(0,1]$ is $1/2$ and the variance is $1/12$. Using the conditional variance formula.

$$
\begin{array}{l}
\operatorname{Var}\bigl(\min(T_x, 1)\bigr) = \operatorname{Var}\bigl(\mathbf{E}[\min(T_x, 1) \mid I]\bigr) + \mathbf{E}\bigl[\operatorname{Var}\bigl(\min(T_x, 1) \mid I\bigr)\bigr] \\
= \operatorname{Var}(1/2, 1) + \mathbf{E}[1/12, 0]
\end{array}
$$

In each summand, the probability of the first case is $q_x$ and the probability of the second case is $p_x$. The variance of $1/2$ and 1, by the Bernoulli shortcut (page 52) is $p_x q_x (1 - 1/2)^2$, and the expected value of $1/12$ and 0 is $(1/12) q_x + (0) p_x$, so we have

$$
\operatorname{Var}\bigl(\min(T_x, 1)\bigr) = \frac{p_x q_x}{4} + \frac{q_x}{12}
$$

# 9.2 Curitate

So far we have only dealt with the random variable $T_x$, the complete survival time. We now introduce $K_x$, the random variable measuring future lifetime not counting the last fraction of a year. In other words, if time until death is 39.4, $K_x$ would be 39. With symbols:

$$
K_x = \lfloor T_x \rfloor
$$

where $\lfloor x \rfloor$ is the greatest integer less than or equal to $x$. $K_x$ is called the curtate lifetime (K stands for kurtate.) $K_x$ is a discrete random variable; in fact $K_x$ assumes integer values only.

The expected value of $K_x$ is denoted by $e_x$ (without the circle on the $e$) and is called the curtate life expectation. The expected value of $\min(K_x, n)$ is called the $n$-year temporary curtate life expectancy and is denoted by $e_{x:\overline{m}}$.

From the definition of moments, formulas for the first and second moments of $K_x$ and $\min(K_x, n)$ are:

$$
e_x = \sum_{k=0}^{\infty} k_{k!} q_x \tag{9.14}
$$

$$
e_{x:\overline{m}} = \sum_{k=0}^{n-1} k_{k!} q_x + n_n p_x \tag{9.15}
$$

$$
\mathbf{E}\left[K_x^2\right] = \sum_{k=0}^{\infty} k^2_{k!} q_x \tag{9.16}
$$

$$
\mathbf{E}\left[\left(\min(K_x, n)\right)^2\right] = \sum_{k=0}^{n-1} k^2_{k!} q_x + n_n^2 p_x \tag{9.17}
$$

In all of these formulas, the sum can be started at $k = 1$ instead of $k = 0$. The variance of $K_x$ can be calculated as $\mathbf{E}\left[K_x^2\right] - e_x^2$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 179 -->

9.2. CURTATE

![img-3.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p179-i0-img-3.jpeg)
(a) Using formula (9.14)
Figure 9.2: Graphic explanation of equivalence of the two formulas for  $e_{x}$

![img-4.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p179-i1-img-4.jpeg)
(b) Using formula (9.18)

As with complete expectation, better formulas can be obtained through summation by parts:

$$
e _ {x} = \sum_ {k = 1} ^ {\infty} _ {k} p _ {x} \tag {9.18}
$$

$$
e _ {x: \overline {{m}}} = \sum_ {k = 1} ^ {n} _ {k} p _ {x} \tag {9.19}
$$

$$
\mathbf {E} \left[ K _ {x} ^ {2} \right] = \sum_ {k = 1} ^ {\infty} (2 k - 1) _ {k} p _ {x} \tag {9.20}
$$

$$
\mathbf {E} \left[ \left(\min  \left(K _ {x}, n\right)\right) ^ {2} \right] = \sum_ {k = 1} ^ {n} (2 k - 1) _ {k} p _ {x} \tag {9.21}
$$

To help you better understand the two alternative formulas for life expectancy, we shall demonstrate the formula graphically. Let's use a simple example. Suppose mortality follows the following distribution:

|  t | t-1|qx | tqx | tpx  |
| --- | --- | --- | --- | --- |
|  1 | 0.1 | 0.1 | 0.9  |
|  2 | 0.2 | 0.3 | 0.7  |
|  3 | 0.3 | 0.6 | 0.4  |
|  4 | 0.4 | 1.0 | 0.0  |

To calculate  $e_{x}$  using formula (9.14), we add up  $k$  times the probability of living exactly (truncated to the next lowest integer)  $k$  years. This means

$$
e _ {x} = 1 (0. 2) + 2 (0. 3) + 3 (0. 4) = 2. 0
$$

This is illustrated in Figure 9.2a. The first rectangle from the left is 0.2 wide (the difference between  $_{2}q_{x}$  and  $_{1}q_{x}$ ) and 1 high, representing the first term in the sum, and so on.

To calculate  $e_{x}$  using formula (9.18), we add up the probabilities of living at least 1 year, 2 years, 3 years, and 4 years, or

$$
e _ {x} = 0. 9 + 0. 7 + 0. 4 + 0 = 2. 0
$$

This is illustrated in Figure 9.2b. Instead of splitting the area into vertical rectangles, we now split the area into horizontal rectangles. The first rectangle from the bottom represents the probability of living at least 1 year, and so on.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 180 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

The same graphical representation can be used to demonstrate the equivalence of the two formulas for complete expectation of life, equations (9.1) and (9.2). Instead of using intervals of 1 for  $t$ , let the size of the intervals go to zero and then the graph, instead of being a set of steps, turns into a continuous curve.

EXAMPLE 9G You are given the following mortality table:

|  x | qx  |
| --- | --- |
|  90 | 0.10  |
|  91 | 0.12  |
|  92 | 0.15  |
|  93 | 0.20  |
|  94 | 1.00  |

Calculate the curtate life expectancy of (90).

SOLUTION: Calculate  $t p_{90}$  as cumulative products of  $1 - q_{x}$ :

$p_{90} = 0.90$

$2p_{90} = (0.90)(0.88) = 0.792$

$3p_{90} = (0.792)(0.85) = 0.6732$

$4p_{90} = (0.6732)(0.80) = 0.53856$

$5p_{90} = 0$

Then  $e_{90} = 0.90 + 0.792 + 0.6732 + 0.53856 = \boxed{2.90376}$ .

![img-5.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p180-i0-img-5.jpeg)

Quiz 9-3 You are given the following life table:

|  x | lx  |
| --- | --- |
|  90 | 100  |
|  91 | 98  |
|  92 | 95  |
|  93 | 0  |

Calculate the variance of curtate future lifetime of (90).

Usually curtate future lifetime  $e_x$  is calculated for integer  $x$ . However, it is possible to calculate it for non-integer  $x$ ; it has the same definition, the expected value of the integral number of years of future survival. In the case of temporary curtate future lifetime  $e_{x:\overline{y}|}$ , only the integer part of  $y$  matters; for example,  $e_{32.4:5|\overline{5}|}$  is the same as  $e_{32.4:5|}$ .

EXAMPLE 9H You are given that  $\mu_{x} = 0.001x$

Calculate  $e_{35.3:5}$

SOLUTION: We calculate the three survival probabilities that we need.

$t p_{x} = \exp \left(-\int_{0}^{t}\mu_{x + s}\mathrm{d}s\right) = \exp \left(-0.0005((x + t)^{2} - x^{2})\right)$

$p_{35.3} = e^{-0.0005(36.3^2 - 35.3^2)} = 0.964833$

$2p_{35.3} = e^{-0.0005(37.3^2 - 35.3^2)} = 0.929973$

$3p_{35.3} = e^{-0.0005(38.3^2 - 35.3^2)} = 0.895476$

$e_{35.3:5} = 0.964833 + 0.929973 + 0.895476 = \boxed{2.790282}$



<!-- page 181 -->

9.2. CURTATE

If future lifetime is exponential, the sum $_{i}p_{x}$ is a geometric series.

**EXAMPLE 9I** The force of mortality for $(x)$ is the constant $\mu = 0.01$.

Calculate the curtate life expectancy of $(x)$.

**SOLUTION**: The probability of survival is $_{k}p_{x} = e^{-0.01k}$. Then

$$
e_{x} = \sum_{k=1}^{\infty} e^{-0.01k} = \frac{e^{-0.01}}{1 - e^{-0.01}} = \boxed{99.5008}
$$

More generally, if future lifetime is exponential with constant force $\mu$, then

$$
e_{x} = \sum_{k=1}^{\infty} e^{-k\mu} = \frac{e^{-\mu}}{1 - e^{-\mu}} \tag{9.22}
$$

Curtate life expectancy ignores the fraction of the last year of life, while complete life expectancy includes it. That fraction of the last year can range from 0 to 1, but it tends to be about $1/2$ for a reasonable mortality function. Therefore, curtate future lifetime expectancy is about one half year less than complete future lifetime expectancy. If future lifetime is uniformly distributed and the limiting age $\omega$ is an integral number of years away, this relationship is exact. In symbols, the following equation holds for uniform mortality:

$$
\hat{e}_{x} = e_{x} + 0.5 \quad \text{if } \omega - x \text{ is a non-negative integer} \tag{9.23}
$$

A similar equation for temporary life expectancy holds for uniform mortality:

$$
\hat{e}_{x:\pi} = e_{x:\pi} + 0.5_{n}q_{x} \quad \text{if } n \text{ is an integer and } x + n \leq \omega \tag{9.24}
$$

This is proved as follows: If $T_x \geq n$, then temporary curtate and complete future lifetimes are both $n$. If $T_x < n$, then average temporary complete future lifetime is $n/2$ and average temporary curtate future lifetime is $n/2 - 1/2$ since on the average each person dies in the middle of the year. Thus the difference between temporary curtate and complete future lifetimes is $1/2$ times the probability of death before time $n$, or $0.5_n q_x$.

**EXAMPLE 9J** (Same data as Example 9D) Future lifetime of (20) is subject to force of mortality $\mu_{x} = \frac{1}{100 - x}, x < 100$.

1. Calculate $e_{20}$.
2. Calculate $e_{20:5\pi}$.
3. Calculate $\mathrm{Var}(K_{20})$.

**SOLUTION**: 1. For uniform mortality, $\hat{e}_{20} = (\omega - 20)/2 = (100 - 20)/2 = 40$. Since $e_{20} = \hat{e}_{20} - 0.5$, the answer is $e_{20} = \boxed{39.5}$.

2. In Example 9D we computed $\hat{e}_{20:5\pi} = 34.375$. Then

$$
\begin{aligned}
e_{20:5\pi} &amp;= \hat{e}_{20:5\pi} - 0.5_{50}q_{20} \\
&amp;= 34.375 - 0.5(5/8) = \boxed{34.0625}
\end{aligned}
$$

3. We will use (9.16) to calculate the second moment.

$$
\begin{aligned}
\mathbf{E} \left[ K_{20}^{2} \right] &amp;= \sum_{k=0}^{79} k^{2} \varepsilon_{1}q_{20} \\
&amp;= \frac{1}{80} \sum_{k=0}^{79} k^{2} \\
&amp;= \frac{1}{80} \left( \frac{(79)(80)(159)}{6} \right) = 2093.5
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 182 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

because  $\sum_{k=1}^{n} k^2 = n(n+1)(2n+1)/6$ . It is doubtful that an exam would expect you to know this formula.

The variance is then  $2093.5 - 39.5^2 = \boxed{533.25}$ .

![img-6.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p182-i0-img-6.jpeg)

# Quiz 9-4

For a life age 20,  $\mu_{20 + t} = 1 / (\omega - 20 - t)$ . The 24-year temporary curtate life expectancy is 20.25.

Determine  $\omega$

Table 9.1: Formula summary for Survival Moments

|  Complete Future Life time | Curtate Future Lifetime  |
| --- | --- |
|  ˆx = ∫0∞ ttpx μx+t dt | ex = ∑k=1∞ kklqx  |
|  ˆx = ∫0∞ tpx dt | ex = ∑k=1∞ kpx  |
|  ˆx = 1/μ for constant force of mortality | ex = ˆx - 0.5 for uniform  |
|  ˆx = ω - x/2 for uniform | E[(Kx)2] = ∑k=1∞ (2k-1)kpx  |
|  ˆx = ω - x/α + 1 for beta | Var(Kx) = Var(Tx) - 1/12 for uniform  |
|  E[(Tx)2] = 2 ∫0∞ ttpx dt | n-year Temporary Curtate Future Lifetime  |
|  Var(Tx) = 1/μ2 for constant force of mortality | ex:π = ∑k=1n-1kklqx + npx  |
|  Var(Tx) = (ω - x)2/12 for uniform | ex:π = ∑k=1n kpx  |
|  Var(Tx) = α(ω - x)2/(α + 1)2(α + 2) for beta | ex:π = ∑k=1n kpx  |
|  n-year Temporary Complete Future Lifetime | E[(min(Xx,n))2] = ∑k=1n (2k-1)kpx  |
|  ˆx:π = ∫0n ttpx μx+t dt + npx |   |
|  ˆx:π = ∫0n tpx dt |   |
|  ˆx:π = npx(n) + nqx(n/2) for uniform |   |
|  ˆx:Π = px + 0.5qx for uniform |   |
|  E[(min(Tx,n))2] = 2 ∫0n ttpx dt |   |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 183 -->

EXERCISES FOR LESSON 9
161

# Exercises

9.1. A person age 70 is subject to the following force of mortality:

$$
\mu_{70+t} = \begin{cases} 0.01 &amp; t \leq 5 \\ 0.02 &amp; t > 5 \end{cases}
$$

Calculate $\hat{c}_{70}$ for this person.

9.2. [3-F01:1] You are given:

$$
\mu_{x} = \begin{cases} 0.04, &amp; 0 < x < 40 \\ 0.05, &amp; x > 40 \end{cases}
$$

Calculate $\hat{c}_{25-70}$.

(A) 14.0
(B) 14.4
(C) 14.8
(D) 15.2
(E) 15.6

9.3. [CAS4A-F97:13] (2 points) You are given the following information about two lives:

|  Life | Future Lifetime Random Variable  |
| --- | --- |
|  x | Constant force of mortality $\mu_x = 0.10$  |
|  y | Constant force of mortality $\mu_y = 0.20$  |

Determine the ratio of $(x)$'s expected future lifetime between ages $x$ and $x + 10$ to $(y)$'s expected future lifetime between ages $y$ and $y + 10$.

(A) Less than 1.00
(B) At least 1.00, but less than 1.25
(C) At least 1.25, but less than 1.50
(D) At least 1.50, but less than 1.75
(E) At least 1.75

9.4. A life is subject to a constant force of mortality $\mu$. You are given that $c_{50} = 24$.

Determine $\mu$.

9.5. [4-S86:22] You are given:

i) Age at death is uniformly distributed.
ii) $\hat{c}_{30} = 30$

Calculate $q_{30}$.

(A) $1/30$
(B) $1/60$
(C) $1/61$
(D) $1/62$
(E) $1/70$

9.6. [CAS3-F03:5] Given:

i) Age at death is uniformly distributed.
ii) $\hat{c}_{20} = 30$

Calculate $q_{20}$.

(A) $1/60$
(B) $1/70$
(C) $1/80$
(D) $1/90$
(E) $1/100$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 184 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.7. [150-F97:1] For the current type of refrigerator, you are given:

i)  $S_0(x) = 1 - x / \omega, 0 \leq x \leq \omega$
ii)  $\hat{e}_0 = 20$

For a proposed new type, with the same  $\omega$ , the new survival function is:

$$
S _ {0} ^ {*} (x) = \left\{ \begin{array}{l l} 1, &amp; 0 \leq x \leq 5 \\ (\omega - x) / (\omega - 5), &amp; 5 <   x \leq \omega \end{array} \right.
$$

Calculate the increase in life expectancy at time 0.

(A) 2.25

(B) 2.50

(C) 2.75

(D) 3.00

(E) 3.25

9.8. [1999 C3 Sample:6] You are given:

- Hens lay an average of 30 eggs each month until death.
- The survival function for hens is  $S_0(m) = 1 - \frac{m}{72}, 0 \leq m \leq 72$ , where  $m$  is in months.
- 100 hens have survived to age 12 months.

Calculate the expected total number of eggs to be laid by these 100 hens in their remaining lifetimes.

(A) 900

(B) 3000

(C) 9000

(D) 30,000

(E) 90,000

9.9. [3-S01:1] For a given life age 30, it is estimated that an impact of a medical breakthrough will be an increase of 4 years in  $\hat{e}_{30}$ , the complete expectation of life.

Prior to the medical breakthrough,  $S_0(t) = 1 - \frac{t}{100}, 0 \leq t \leq 100$ .

After the medical breakthrough,  $S_0(t) = 1 - \frac{t}{\omega}, 0 \leq t \leq \omega$ .

Calculate  $\omega$

(A) 104

(B) 105

(C) 106

(D) 107

(E) 108

9.10. Future lifetime for (20) follows a uniform distribution. You are given:

i)  $\hat{e}_{20:2n} = 25$
ii)  $\hat{e}_{20:4n} = 40$
iii)  $n < (\omega - 20) / 4$

Determine  $\hat{e}_{20:3n}$

9.11. [150-S88:11] You are given:

i)  $l_{x} = (100 - x)^{0.5}, 0 \leq x \leq 100$
ii)  $\hat{e}_{36:281} = 24.67$

Calculate  $\int_0^{28}t_ip_{36}\mu_{36 + t}\mathrm{d}t$

(A) 3.67

(B) 5.00

(C) 11.33

(D) 19.67

(E) 24.67

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 185 -->

EXERCISES FOR LESSON 9
163

9.12. [150-S91:23] A survival function, $S_0(x)$, is defined as follows:

$$
S_0(x) = \left(1 - \frac{x}{\omega}\right)^r \quad 0 \leq x \leq \omega, r > 0
$$

For age $y$, $0 \leq y < \omega$, you are given:

i) $\mu_y = 0.1$
ii) $\hat{e}_y = 8.75$

Calculate $r$.

(A) 1
(B) 3
(C) 5
(D) 7
(E) 9

9.13. [150-81-94:8] You are given:

$$
S_0(x) = \left(1 - \frac{x}{\omega}\right)^\alpha, \quad 0 \leq x < \omega, \text{ where } \alpha \text{ is a positive constant}
$$

Calculate $\mu_x \cdot \hat{e}_x$.

(A) $\frac{\alpha}{\alpha + 1}$
(B) $\frac{\alpha \omega}{\alpha + 1}$
(C) $\frac{\alpha^2}{\alpha + 1}$
(D) $\frac{\alpha^2}{\omega - x}$
(E) $\frac{\alpha(\omega - x)}{(\alpha + 1)\omega}$

9.14. [150-83-96:25] You are given:

i) $S_0(x) = \frac{\sqrt{k^2 - x}}{k}, 0 \leq x \leq k^2, k > 0$
ii) $\hat{e}_{40} = 2\hat{e}_{80}$

Calculate $\hat{e}_{60}$.

(A) 10
(B) 20
(C) 30
(D) 40
(E) 50

9.15. [150-S98:25] You are given:

i) $S_0(x) = \frac{(k^3 - x)^{1/3}}{k}, 0 \leq x \leq k^3, k > 0$
ii) $\hat{e}_{40} = 2\hat{e}_{80}$

Calculate $\hat{e}_{60}$.

(A) 40
(B) 45
(C) 50
(D) 55
(E) 60

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 186 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.16. [3-F00:31] For an industry-wide study of patients admitted to hospitals for treatment of cardiovascular illness in 1998, you are given:

i)

|  Duration In Days | Number of Patients Remaining Hospitalized  |
| --- | --- |
|  0 | 4,386,000  |
|  5 | 1,461,554  |
|  10 | 486,739  |
|  15 | 161,805  |
|  20 | 53,488  |
|  25 | 17,384  |
|  30 | 5,349  |
|  35 | 1,337  |
|  40 | 0  |

ii) Discharges from the hospital are uniformly distributed between durations shown in the table.

Calculate the mean residual time remaining hospitalized, in days, for a patient who has been hospitalized for 21 days.

(A) 4.4

(B) 4.9

(C) 5.3

(D) 5.8

(E) 6.3

9.17. [SOA3-F04:24] The future lifetime of (0) follows

$$
S _ {0} (x) = \left(\frac {5 0}{5 0 + x}\right) ^ {3} \quad x > 0
$$

Calculate  $\hat{e}_{20}$

(A) 5

(B) 15

(C) 25

(D) 35

(E) 45

9.18. A life is subject to force of mortality

$$
\mu_ {x} = \frac {1}{2 0 0 - x} + \frac {1}{1 0 0 - x} \quad x <   1 0 0
$$

Calculate the complete life expectancy at age 0 for this life.

9.19. For a life whose survival function is

$$
S _ {0} (x) = \frac {\omega - x}{\omega}
$$

you are given that  $e_{10:2\overline{0}1} = 18$

Determine  $\omega$

9.20. [CAS4-S90:2] (1 point) Mortality follows  $l_{x} = 1000(1 - \frac{x}{100})$  for  $0 \leq x \leq 100$ .

Calculate  $e_{90}$

(A) Less than 4.2
(B) At least 4.2, but less than 4.4
(C) At least 4.4, but less than 4.6
(D) At least 4.6, but less than 4.8
(E) At least 4.8

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 187 -->

EXERCISES FOR LESSON 9
165

9.21. The force of mortality for a life is

$$
\mu_{x} = \begin{cases} 0.01 &amp; 0 \leq x < 50 \\ 0.01 + \frac{1}{100 - x} &amp; 50 \leq x < 100 \end{cases}
$$

Calculate $\hat{c}_{40}$.

9.22. Light bulbs have the following distribution for the amount of time until burning out:

|  Time t in hours | F(t)  |
| --- | --- |
|  0–4800 | 0  |
|  4800–6000 | (t − 4800)/1200  |
|  6000 | 1  |

Each bulb uses 0.015 kilowatt-hours of electricity per hour.

Calculate the expected number of kilowatt-hours used by 50 bulbs in their first 5000 hours.

9.23. [CAS4-S90:11] (2 points) You are given:

i) Future survival time is uniformly distributed.
ii) $\hat{c}_{20} = 45$

Calculate the variance of the future lifetime of a person age 20, $\mathrm{Var}(T_{20})$, to the nearest integer.

(A) 108
(B) 275
(C) 350
(D) 675
(E) 700

9.24. [150-F87:11] You are given:

i) Age at death is uniformly distributed.
ii) $\mathrm{Var}(T_{50}) = 192$

Calculate $\omega$.

(A) 98
(B) 100
(C) 107
(D) 110
(E) 114

9.25. [CAS4A-S94:3] (2 points) You are given:

$$
S_{0}(x) = 1 - \frac{x}{100} \text{ for } 0 \leq x \leq 100
$$

Determine $\mathrm{Var}(T_{20})$.

(A) Less than 600
(B) At least 600, but less than 800
(C) At least 800, but less than 1,000
(D) At least 1,000, but less than 1,200
(E) At least 1,200

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 188 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.26. For a life with survival function

$$
S _ {0} (x) = \frac {\omega - x}{\omega} \quad x \leq \omega
$$

you are given

i)  $\omega > 40$
ii) For a life age 30, the variance of the number of years lived between 30 and 40 is 3.5755.

Determine  $\omega$

9.27. [150-S89:A1] You are given the survival function  $S_0(x) = e^{-0.05x}$  for  $x \geq 0$ . Calculate each of the following.

i)  $510q_{30}$
ii)  $F_{0}(30)$
iii)  $\hat{e}_{30}$
iv)  $\operatorname{Var}(T_{30})$

9.28. [150-F89:2] You are given:

i) Age at death is uniformly distributed.
ii)  $\operatorname{Var}(T_{15}) = 675$

Calculate  $\hat{e}_{25}$

(A) 37.5

(B) 40.0

(C) 42.5

(D) 45.0

(E) 47.5

9.29. [3-S00:1] Given:

i)  $\hat{e}_0 = 25$
ii)  $l_{x} = \omega - x, 0 \leq x \leq \omega$
iii)  $T_{x}$  is the future lifetime random variable.

Calculate  $\operatorname{Var}(T_{10})$ .

(A) 65

(B) 93

(C) 133

(D) 178

(E) 333

9.30. Mortality follows the Standard Ultimate Life Table.

Calculate the variance of the number of complete years lived by (67) before reaching age 70.

9.31. You are given that  $q_{x} = 0.3$ ,  $q_{x + 1} = 0.5$ ,  $q_{x + 2} = 0.7$ , and  $q_{x + 3} = 1$ .

Calculate the variance of curtate future lifetime,  $\operatorname{Var}(K_x)$ .

9.32. You are given:

i) The force of mortality is the constant  $\mu$
ii)  $e_{35} = 49$

Calculate the revised value of  $e_{35}$  if the force of mortality is changed to the constant  $\mu + 0.01$ .

9.33. [SOA3-F03:28] For  $(x)$ :

i)  $K$  is the curtate future lifetime random variable.
ii)  $q_{x + k} = 0.1(k + 1),\qquad k = 0,1,2,\ldots ,9$
iii)  $X = \min (K,3)$

Calculate  $\operatorname{Var}(X)$ .

(A) 1.1

(B) 1.2

(C) 1.3

(D) 1.4

(E) 1.5

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 189 -->

EXERCISES FOR LESSON 9
167

9.34. [M-S05:21] You are given:
i) $\hat{c}_{30: \overline{40}} = 27.692$
ii) $S_0(x) = 1 - \frac{x}{\omega}$, $0 \leq x \leq \omega$
iii) $T_x$ is the future lifetime variable for $(x)$.

Calculate $\operatorname{Var}(T_{30})$.

(A) 332
(B) 352
(C) 372
(D) 392
(E) 412

9.35. The force of mortality for a life is

$$
\mu_x = \frac{1}{0.5(110 - x)} \quad 0 \leq x < 110
$$

You are given

$$
\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}
$$

Calculate the curtate expectation of life for (30).

(A) 26.17
(B) 26.42
(C) 26.67
(D) 26.92
(E) 27.17

9.36. [M-F05:13] The actuarial department for the SharpPoint Corporation models the lifetime pencil sharpeners from purchase using $S_0(x) = (1 - x/\omega)^\alpha$, for $\alpha > 0$ and $0 \leq x \leq \omega$.

A senior actuary examining mortality tables for pencil sharpeners has determined that the original value of $\alpha$ must change. You are given:
i) The new complete expectation of life at purchase is half what it was originally.
ii) The new force of mortality for pencil sharpeners is 2.25 times the previous force of mortality for all durations.
iii) $\omega$ remains the same.

Calculate the original value of $\alpha$.

(A) 1
(B) 2
(C) 3
(D) 4
(E) 5

9.37. [M-F05:14] You are given:
i) $T$ is the future lifetime random variable.
ii) $\mu_x = \mu, x \geq 0$
iii) $\operatorname{Var}(T) = 100$
iv) $X = \min(T, 10)$

Calculate $\mathbf{E}[X]$.

(A) 2.6
(B) 5.4
(C) 6.3
(D) 9.5
(E) 10.0

9.38. [M-F06:2] You are given the survival function

$$
S_0(t) = 1 - (0.01t)^2 \quad 0 \leq t < 100
$$

Calculate $\hat{c}_{30:50}$, the 50-year temporary complete expectation of life for (30).

(A) 27
(B) 30
(C) 34
(D) 37
(E) 41

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 190 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.39. [M-F06:23] You are given 3 mortality assumptions:

i) Standard Ultimate Life Table (SULT)
ii) Constant force model (CF), where $S_0(t) = e^{-\mu t}$, $x \geq 0$
iii) DeMoivre model (DM), where $S_0(t) = 1 - \frac{t}{\omega}$, $0 \leq t \leq \omega$, $\omega \geq 72$.

For the constant force and DeMoivre models, $_{2}p_{70}$ is the same as for the Standard Ultimate Life Table.

Rank $e_{70:21}$ for these 3 models.

(A) SULT $< \mathrm{CF} < \mathrm{DM}$
(B) SULT $< \mathrm{DM} < \mathrm{CF}$
(C) $\mathrm{CF} < \mathrm{DM} < \mathrm{SULT}$
(D) $\mathrm{DM} < \mathrm{CF} < \mathrm{SULT}$
(E) $\mathrm{DM} < \mathrm{SULT} < \mathrm{CF}$

9.40. [MLC-S07:21] You are given the following information about a new model for buildings with limiting age $\omega$.

i) The expected number of buildings surviving at age $x$ will be $l_{x} = (\omega - x)^{\alpha}$, $x < \omega$.
ii) The new model predicts a $33\frac{1}{3}\%$ higher complete life expectancy (over the previous uniform model with the same $\omega$) for buildings aged 30.
iii) The complete life expectancy for buildings aged 60 under the new model is 20 years.

Calculate the complete life expectancy under the previous uniform model for buildings aged 70.

(A) 8

(B) 10

(C) 12

(D) 14

(E) 16

Additional old SOA Exam LTAM questions: F20:2, F21-A:4(a)-(c)

Multiple choice sample questions: 2.1, 2.4, 2.5

# Solutions

9.1. Use equation (9.2).

$$
\dot {e} _ {7 0} = \int_ {0} ^ {\infty} _ {t} p _ {7 0} d t
$$

To calculate $_{t}p_{70}$, we consider two cases: $t \leq 5$ and $t > 5$. For $t \leq 5$, $_{t}p_{70} = e^{-0.01t}$. For $t > 5$, $_{t}p_{70}$ is the exponential of the negative integral of $\mu_{70 + t}$. That integral is $e^{-0.01t}$ for $t \leq 5$ and $e^{-0.05 - 0.02(t - 5)}$ for $t > 5$. (See exercise 7.1 for an example of how to calculate $_{20}p_{70}$.) So

$$
\begin{array}{l}
\dot {e} _ {7 0} = \int_ {0} ^ {5} e ^ {- 0. 0 1 t} d t + \int_ {5} ^ {\infty} e ^ {- 0. 0 5 - 0. 0 2 (t - 5)} d t \\
= 1 0 0 \left(1 - e ^ {- 0. 0 5}\right) + e ^ {- 0. 0 5} \int_ {5} ^ {\infty} e ^ {- 0. 0 2 (t - 5)} d t \\
= 1 0 0 \left(1 - e ^ {- 0. 0 5}\right) + e ^ {- 0. 0 5} (5 0) \\
= 4. 8 7 7 1 + 4 7. 5 6 1 5 = \boxed {5 2. 4 3 8 6}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 191 -->

EXERCISE SOLUTIONS FOR LESSON 9
169

9.2. We want to use equation (9.6), so we have to compute $_{1}p_{25}$.

$$
\begin{array}{l}
_{1}p_{25} = e^{-\int_{0}^{t} \mu_{25+u} \, \mathrm{d}u} \\
= e^{-0.04t} \quad t \leq 15 \\
= e^{-0.04(15)} e^{-\int_{15}^{t} \mu_{25+u} \, \mathrm{d}u} \\
= e^{-0.6 - 0.05(t - 15)} \quad t > 15 \\
\end{array}
$$

Now we calculate $\hat{e}_{25:25]}$.

$$
\begin{array}{l}
\hat{e}_{25:25]} = \int_{0}^{15} _{1}p_{25} \, \mathrm{d}t + \int_{15}^{25} _{1}p_{25} \, \mathrm{d}t \\
= \int_{0}^{15} e^{-0.04t} \, \mathrm{d}t + \int_{15}^{25} e^{-0.6 - 0.05(t - 15)} \, \mathrm{d}t \\
= 25(1 - e^{-0.6}) + 20 e^{-0.6}(1 - e^{-0.5}) \\
= 25 - 5 e^{-0.6} - 20 e^{-1.1} \\
= 25 - 5(0.548812) - 20(0.332871) = \boxed{15.598520} \tag{E}
\end{array}
$$

9.3. We will use equation (9.6). For $(x)$,

$$
\begin{array}{l}
\hat{e}_{x:101} = \int_{0}^{10} e^{-0.1t} \, \mathrm{d}t \\
= 10(1 - e^{-1}) = 6.3212 \\
\end{array}
$$

For $(y)$,

$$
\begin{array}{l}
\hat{e}_{y:101} = \int_{0}^{10} e^{-0.2t} \, \mathrm{d}t \\
= 5(1 - e^{-2}) = 4.3233 \\
\end{array}
$$

The ratio is $6.3212 / 4.3233 = \boxed{1.4621}$. (C)

9.4. Use formula (9.18).

$$
e_{50} = \sum_{t=1}^{\infty} e^{-t\mu} = 24
$$

Summing up the geometric series with ratio $e^{-\mu}$:

$$
\begin{array}{l}
\frac{e^{-\mu}}{1 - e^{-\mu}} = 24 \\
e^{-\mu} = \frac{24}{25} \\
\mu = -\ln 0.96 = \boxed{0.040822} \\
\end{array}
$$

9.5. Under uniform distribution, life expectancy is the midrange. If life expectancy at 30 is 30, then $\omega$ must be $30 + 2(30) = 90$. Then $q_{30} = \frac{1}{\omega - x} = \boxed{\frac{1}{60}}$. (B)

9.6. A repeat of the previous question with the age changed.

Under uniform distribution, life expectation is half of remaining life, so $\omega = 20 + 2(30) = 80$. Then $q_{20} = \frac{1}{80 - 20} = \boxed{\frac{1}{60}}$. (A)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 192 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

![img-7.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p192-i0-img-7.jpeg)
Figure 9.3: Diagram for exercise 9.7

9.7. The current type is uniform, so  $\omega = 2\hat{e}_0 = 40$ . The new type is sure to survive 5 years, then survival is uniform over 35 years thereafter, so the conditional expectation after surviving 5 years is  $\frac{1}{2}(35) = 17.5$ , for total expected survival time of  $5 + 17.5 = 22.5$ , which is 2.5 years longer. (B)

Once you determine  $\omega$ , you may work out the exercise graphically. See Figure 9.3. The original survival function is shown as a solid line and the new one is shown as a dashed line. The gray area is the difference. It is a triangle with base 5 and height 1, so its area is 2.5.

9.8. This is a uniform distribution with  $\omega = 72$  in months. Remaining time to  $\omega$  (72) is 60, so life expectancy is 30. The number of eggs is then the number of hens times eggs per month times life expectancy, or  $(100)(30)(30) = 90,000$ . (E)
9.9. Under uniform distribution, life expectancy is half the limiting age, so if expectancy increases 4, the limiting age increases by 8. 108 (E)
9.10. Use equation (9.12). From the given information, we have two equations for  $\omega - 20$  and  $n$ :

$$
\frac {(\omega - 2 0 - 2 n) (2 n)}{\omega - 2 0} + \frac {4 n ^ {2}}{2 (\omega - 2 0)} = 2 5
$$

$$
\frac {(\omega - 2 0 - 4 n) (4 n)}{\omega - 2 0} + \frac {1 6 n ^ {2}}{2 (\omega - 2 0)} = 4 0
$$

or

$$
2 n (\omega - 2 0) - 2 n ^ {2} = 2 5 (\omega - 2 0)
$$

$$
4 n (\omega - 2 0) - 8 n ^ {2} = 4 0 (\omega - 2 0)
$$

Solve for  $\omega$  in both equations.

$$
\omega - 2 0 = \frac {8 n ^ {2}}{4 n - 4 0} = \frac {2 n ^ {2}}{2 n - 2 5}
$$

Solve this for  $n$ .

$$
2 (4 n - 4 0) = 8 (2 n - 2 5)
$$

$$
- 8 0 + 8 n = - 2 0 0 + 1 6 n
$$

$$
8 n = 1 2 0
$$

$$
n = 1 5
$$

$$
\omega - 2 0 = \frac {2 (1 5 ^ {2})}{2 (1 5) - 2 5} = \frac {4 5 0}{5} = 9 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 193 -->

EXERCISE SOLUTIONS FOR LESSON 9
171

Then

$$
\hat{e}_{20: \overline{451}} = \frac{1}{2}(45) + \frac{1}{2}(22.5) = \boxed{33.75}
$$

9.11. By equation (9.5), the difference between $\hat{e}_{36: \overline{281}}$ and $\int_0^{28} t_t p_{36} \mu_{36 + t} \, dt$ is $28_{28} p_{36}$. We calculate:

$$
\begin{array}{l}
28_{28} p_{36} = 28 \left(\frac{l_{64}}{l_{36}}\right) \\
= 28 \sqrt{\frac{36}{64}} = 21
\end{array}
$$

Hence $\int_0^{28} t_t p_{36} \mu_{36 + t} \, dt = 24.67 - 21 = \boxed{3.67}$. (A).

9.12. For the beta distribution, we know that $\mu_y = \frac{r}{\omega - y}$ and $\hat{e}_y = (\omega - y)/(r + 1)$. Therefore, using what we are given,

$$
\begin{array}{l}
\frac{r}{\omega - y} = 0.1 \\
\frac{\omega - y}{r + 1} = 8.75
\end{array}
$$

Multiplying these two equations together:

$$
\begin{array}{l}
\frac{r}{r + 1} = 0.875 \\
r = \boxed{7} \quad \text{(D)}
\end{array}
$$

9.13. For the beta distribution, $\mu_x = \alpha / (\omega - x)$ and $\hat{e}_x = (\omega - x) / (\alpha + 1)$. Multiplying together gets (A).

9.14. We are given $S_0(x) = \left(\frac{k^2 - x}{k^2}\right)^{1/2}$. This is a beta with $\omega = k^2$ and $\alpha = 1/2$. Therefore,

$$
\hat{e}_x = \frac{\omega - x}{\alpha + 1} = \frac{k^2 - x}{3/2}
$$

We are given that $\hat{e}_{40} = 2\hat{e}_{80}$, so

$$
\begin{array}{l}
\frac{k^2 - 40}{3/2} = \frac{2(k^2 - 80)}{3/2} \\
k^2 = 120
\end{array}
$$

Then $\hat{e}_{60} = \frac{120 - 60}{3/2} = \boxed{40}$. (D)

9.15. We can write the denominator $k$ as $(k^3)^{1/3}$, so

$$
S_0(x) = \frac{(k^3 - x)^{1/3}}{(k^3)^{1/3}} = \left(\frac{k^3 - x}{k^3}\right)^{1/3}
$$

This is a beta with $\omega = k^3$ and $\alpha = 1/3$. Therefore,

$$
\hat{e}_x = \frac{\omega - x}{\alpha + 1} = \left(\frac{3}{4}\right)(k^3 - x)
$$

We are given that $\hat{e}_{40} = 2\hat{e}_{80}$, so

$$
\begin{array}{l}
k^3 - 40 = 2(k^3 - 80) \\
k^3 = 120
\end{array}
$$

Then $\hat{e}_{60} = \left(\frac{3}{4}\right)(k^3 - 60) = \left(\frac{3}{4}\right)(60) = \boxed{45}$. (B)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 194 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.16. The total number of patients hospitalized 21 days or longer is obtained by linear interpolation between 20 days and 25 days:

$$
l_{21} = 0.8(53,488) + 0.2(17,384) = 46,267.2
$$

That will be the denominator. The numerator is the number of days past day 21 hospitalized times the number of patients hospitalized for that period. Within each interval of durations, the average patient released during that interval is hospitalized for half the period. So $46,267.2 - 17,384 = 28,883.2$ patients are hospitalized for 2 days after day 21, $17,384 - 5,349 = 12,035$ for $4 + 2.5 = 6.5$ days, $5,349 - 1,337 = 4,012$ for 11.5 days, and 1,337 for 16.5 days. Add it up:

$$
28,883.2(2) + 12,035(6.5) + 4,012(11.5) + 1,337(16.5) = 204,192.4
$$

The mean residual time is $204,192.4 / 46,267.2 = \boxed{4.41333}$. (A)

9.17. If you recognized that the survival function is a two-parameter Pareto, the question is easy. For full lifetime $\theta = 50$ and $\alpha = 3$. We condition on survival to age 20, so the conditioned Pareto, by formula (50.10), has $\theta' = \theta + 20$. It immediately follows that

$$
\hat{e}_{20} = \frac{\theta'}{\alpha - 1} = \frac{50 + 20}{3 - 1} = \boxed{35}
$$

To solve it from basic principles:

$$
\begin{aligned}
t p_{20} &amp;= \frac{S_0(20 + t)}{S_0(20)} \\
&amp;= \frac{50^3 / (50 + (20 + t))^3}{50^3 / (50 + 20)^3} \\
&amp;= \left(\frac{70}{70 + t}\right)^3
\end{aligned}
$$

From equation (9.2),

$$
\begin{aligned}
\hat{e}_{20} &amp;= \int_0^{\infty} t p_{20} \, dt \\
&amp;= \int_0^{\infty} \left(\frac{70}{70 + t}\right)^3 \, dt \\
&amp;= \frac{70^3}{(2)(70^2)} = \boxed{35} \quad \text{(D)}
\end{aligned}
$$

9.18. The survival probability is

$$
t p_0 = \frac{(200 - t)(100 - t)}{20,000} = \frac{(100 - t)^2 + 100(100 - t)}{20,000}
$$

where the second equality, based on $200 - t = 100 - t + 100$, is used to make the coming integration easier. Then

$$
\begin{aligned}
\hat{e}_0 &amp;= \frac{1}{20,000} \left( \int_0^{100} \left((100 - t)^2 + 100(100 - t)\right) dt \right) \\
&amp;= \frac{1}{20,000} \left( \frac{100^3}{3} + \frac{100^3}{2} \right) = \frac{833,333\frac{1}{2}}{20,000} = \boxed{41\frac{2}{3}}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 195 -->

EXERCISE SOLUTIONS FOR LESSON 9
173

9.19. Mortality is uniformly distributed. By equation (9.24),

$$
e_{10: \overline{201}} = \hat{e}_{10: \overline{201}} - 0.5_{20} q_{10}
$$

However, by equation (9.12),

$$
\hat{e}_{10: \overline{201}} = 20_{20} p_{10} + 10_{20} q_{10}
$$

Putting these two equations together,

$$
e_{10: \overline{201}} = 20_{20} p_{10} + 9.5_{20} q_{10}
$$

We are given that $e_{10: \overline{201}} = 18$, so

$$
\begin{array}{l}
18 = 20_{20} p_{10} + 9.5_{20} q_{10} \\
= 20 - 10.5_{20} q_{10} \\
\end{array}
$$

$$
20 q_{10} = \frac{2}{10.5} = \frac{4}{21}
$$

For uniform mortality, $t q_x = t / (\omega - x)$, so $20 q_{10} = 20 / (\omega - 10)$.

$$
\begin{array}{l}
\frac{20}{\omega - 10} = \frac{4}{21} \\
\omega = \boxed{115} \\
\end{array}
$$

9.20. Survival time is uniformly distributed with $\omega = 100$. Therefore

$$
\begin{array}{l}
\hat{e}_{90} = \frac{10}{2} = 5 \\
e_{90} = \hat{e}_{90} - 0.5 = \boxed{4.5} \quad \text{(C)}
\end{array}
$$

9.21. Calculating $t p_{40} = 10 p_{40t - 10} p_{50}$ for $t > 10$, we get

$$
t p_{40} = \begin{cases}
e^{-0.01t} &amp; t \leq 10 \\
e^{-0.01(10)} e^{-0.01(t - 10)} \left( \frac{50 - (t - 10)}{50} \right) = e^{-0.01t} \left( \frac{60 - t}{50} \right) &amp; t \geq 10
\end{cases}
$$

We integrate $t p_{40}$ to calculate $\hat{e}_{40}$.

$$
\hat{e}_{40} = \int_{0}^{10} e^{-0.01t} \, dt + \int_{10}^{60} e^{-0.01t} \left( \frac{60 - t}{50} \right) dt
$$

The first integral is $100(1 - e^{-0.1})$. The second integral is integrated by parts. We integrate $\int u \, dv = uv - \int v \, du$, where $u = \left( \frac{60 - t}{50} \right)$ and $dv = e^{-0.01t} \, dt$.

$$
\begin{array}{l}
\int_{10}^{60} e^{-0.01t} \left( \frac{60 - t}{50} \right) dt = \left( \frac{e^{-0.01t}}{-0.01} \right) \left( \frac{60 - t}{50} \right) \Bigg|_{10}^{60} - \int_{10}^{60} \left( \frac{e^{-0.01t}}{0.01} \right) \left( \frac{1}{50} \right) dt \\
= 100 e^{-0.1} - \left. \frac{e^{-0.01t}}{-0.01^2 (50)} \right|_{10}^{60} \\
= 100 e^{-0.1} - 200 (e^{-0.1} - e^{-0.6}) \\
= -100 e^{-0.1} + 200 e^{-0.6}
\end{array}
$$

Putting everything together,

$$
\begin{array}{l}
\hat{e}_{40} = 100 (1 - e^{-0.1}) - 100 e^{-0.1} + 200 e^{-0.6} \\
= 100 - 200 e^{-0.1} + 200 e^{-0.6} = \boxed{28.7948}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 196 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.22. We use equation (9.6):

$$
\mathbf {E} [ \min (X, 5 0 0 0) ] = \int_ {0} ^ {5 0 0 0} S _ {0} (x) \mathrm {d} x = \int_ {0} ^ {4 8 0 0} 1 \mathrm {d} x + \int_ {4 8 0 0} ^ {5 0 0 0} \left(1 - \frac {t - 4 8 0 0}{1 2 0 0}\right) \mathrm {d} x
$$

The first integral is 4800. The second integral is the integral of a trapezoid with heights 1 at 4800 and $5/6$ at 5000, and width 200. The area of the trapezoid is $200\left(\frac{1}{2}\right)\left(\frac{11}{6}\right) = 183\frac{1}{3}$. The complete temporary life expectancy to 5000 is $\mathbf{E}[\min(X, 5000)] = 4800 + 183\frac{1}{3} = 4983\frac{1}{3}$. The number of kilowatt-hours used by 50 bulbs is $50(0.015)(4983\frac{1}{3}) = \boxed{3737.5}$.

Here is a more intuitive way to solve the question. Survival for 4800 hours is definite. After 4800 hours, survival is uniform for 1200 hours. Therefore, $5/6$ of the bulbs survive to time 5000 (1/6 of the interval [4800,6000]), and the remaining 1/6 of the bulbs survive for half of the interval [4800,5000], or to time 4900 on the average. Therefore, average survival for all bulbs is $5/6(5000) + 1/6(4900) = 4983\frac{1}{3}$, and the number of kilowatt-hours used by 50 bulbs is once again $50(0.015)(4983\frac{1}{3}) = \boxed{3737.5}$.

9.23. Since $\hat{\varepsilon}_{20} = 45$, $\omega = 20 + 2(45) = 110$, and future lifetime is uniform over $[0, 90]$. Then the variance is the length of the interval squared over 12, or $90^2 / 12 = \boxed{675}$. (D)

9.24. Variance is $(\omega - 50)^2 / 12 = 192$, so $\omega - 50 = 48$, $\omega = \boxed{98}$. (A)

9.25. Future lifetime is uniformly distributed on $[0, 80]$, so the variance is $80^2 / 12 = \boxed{533\frac{1}{2}}$. (A)

9.26. Let $\theta = \omega - 30$.

The straightforward approach is to calculate the first and second moments of the minimum of 10 and future lifetime for (30). Since mortality is uniform, this may be calculated by conditioning on survival to time 40. The first moment is

$$
\begin{array}{l}
\hat {\varepsilon} _ {3 0: \overline {{1 0}} |} = _ {1 0} p _ {3 0} (1 0) + _ {1 0} q _ {3 0} \mathbf {E} [ T _ {3 0} \mid T _ {3 0} \leq 1 0 ] \\
= \left(\frac {\theta - 1 0}{\theta}\right) (1 0) + \left(\frac {1 0}{\theta}\right) (5) = \frac {1 0 \theta - 5 0}{\theta} \\
\end{array}
$$

To calculate the second moment, for a uniform distribution on $[0, n]$, the second moment is $n^2 / 3$, so given that death occurs within 10 years, the second moment of survival time is $100 / 3$.

$$
\mathbf {E} [ \min (T _ {3 0}, 1 0) ^ {2} ] = \left(\frac {\theta - 1 0}{\theta}\right) (1 0 ^ {2}) + \left(\frac {1 0}{\theta}\right) \left(\frac {1 0 0}{3}\right) = \frac {3 0 0 \theta - 2 0 0 0}{3 \theta}
$$

Alternatively, the first and second moments can be calculated using integration. The first moment is

$$
\begin{array}{l}
\mathbf {E} [ \min (T _ {3 0}, 1 0) ] = \int_ {0} ^ {1 0} t p _ {3 0} d t \\
= \int_ {0} ^ {1 0} \frac {(\theta - t) \mathrm {d} t}{\theta} = 1 0 - \frac {5 0}{\theta} \\
\end{array}
$$

and the second moment, using formula (9.7) on page 152 is

$$
\begin{array}{l}
\mathbf {E} \left[ \left(\min  \left(T _ {3 0}, 1 0\right)\right) ^ {2} \right] = 2 \int_ {0} ^ {1 0} t _ {t} p _ {3 0} d t \\
= 2 \int_ {0} ^ {1 0} \frac {t (\theta - t) \mathrm {d} t}{\theta} \\
= \frac {2}{\theta} \left(5 0 \theta - \frac {1 0 0 0}{3}\right) \\
= 1 0 0 - \frac {2 0 0 0}{3 \theta} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 197 -->

EXERCISE SOLUTIONS FOR LESSON 9
175

Either way, the variance is then

$$
\begin{array}{l}
\operatorname{Var}\bigl(\min (T_{30}, 10)\bigr) = 100 - \frac{2000}{3\theta} - 100 + \frac{1000}{\theta} - \frac{2500}{\theta^{2}} \\
= -\frac{2500}{\theta^{2}} + \frac{1000}{3\theta}
\end{array}
$$

This is set equal to 3.5755 and the quadratic is solved.

An alternative way to get the same quadratic which may be easier is to use the conditional variance formula (4.1) on page 62. We condition on surviving 10 years. Given that (30) survives 10 years, the amount of time (30) survives in the next 10 years is exactly 10 years, so the expected value of the amount of time survived in the next 10 years is 10 and the variance is 0. If (30) does not survive 10 years, death time is uniformly distributed on $[0, 10]$. The expected value of a uniform distribution is the midrange or 5, and the variance is the range squared divided by 12, or $\frac{10^2}{12} = \frac{25}{3}$. The probability of dying within 10 years is $\frac{10}{\theta}$. Therefore:

- The expected value of the two variances is $\left(\frac{10}{\theta}\right)\left(\frac{25}{3}\right)$.
- The variance of the expected values (using the Bernoulli shortcut, Section 3.3 on page 52) is $\left(\frac{10}{\theta}\right)\left(\frac{\theta - 10}{\theta}\right)$(25).

So the variance of 10-year future lifetime for (30) is

$$
\begin{array}{l}
\left(\frac{10}{\theta}\right)\left(\frac{\theta - 10}{\theta}\right)(25) + \left(\frac{10}{\theta}\right)\left(\frac{25}{3}\right) = 3.5755 \\
\frac{250}{\theta} - \frac{2500}{\theta^{2}} + \frac{250}{3\theta} = 3.5755 \\
\frac{2500}{\theta^{2}} - \frac{1000}{3\theta} + 3.5755 = 0
\end{array}
$$

Either way yields this quadratic. Using the quadratic formula for $\frac{1}{\theta}$, we get the solutions

$$
\begin{array}{l}
\frac{1}{\theta} = \frac{-\frac{1000}{3} \pm \sqrt{\left(\frac{1000}{3}\right)^{2} - 35,755}}{2(2500)} \\
\frac{1}{\theta} = 0.011765, 0.121569 \\
\theta = 85.00, 8.22579
\end{array}
$$

Since we are given that $\omega > 40$, the answer is $30 + 85.00 = \boxed{115.00}$.

Note that if $\omega$ were less than 40, then the variance in number of years lived between 30 and 40 is variance of complete future lifetime. The variance of a uniform distribution on $[0, \theta]$ is $\frac{\theta^2}{12}$. Since future lifetime is uniformly distributed, the variance is the maximum number of future years squared over 12. So we'd have

$$
\begin{array}{l}
\frac{\theta^2}{12} = 3.5755 \\
\theta = 6.5503
\end{array}
$$

and $\omega$ would then be 36.5503.

9.27. This came from a written answer question. Using the properties of an exponential distribution, this can be answered quickly as follows:

For (i), because of the lack of memory of an exponential distribution, we can evaluate it as $S(10)\theta_0$:

$$
\frac{S_0(5) - S_0(15)}{S_0(0)} = e^{-0.25} - e^{-0.75} = \boxed{0.306434}
$$

(ii) is $1 - S_0(30) = 1 - e^{-1.5} = \boxed{0.776870}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 198 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

(iii) is the reciprocal of the force of mortality, or 20.

For (iv), variance is the square of the mean for an exponential, or 400.

However, the published solution worked it out from first principles, so perhaps you'd have to do that on a current exam to get full credit. Here's a solution not using exponential properties:

(i)

$$
\frac {S (3 5) - S (4 5)}{S (3 0)} = \frac {e ^ {- 0 . 0 5 (3 5)} - e ^ {- 0 . 0 5 (4 5)}}{e ^ {- 0 . 0 5 (3 0)}}
$$

and multiplying numerator and denominator by  $e^{-0.05(30)}$  you get the same fraction as above.

(ii) The above solution is sufficient.

(iii)

$$
\begin{array}{l} \int_ {0} ^ {\infty} \frac {e ^ {- 0 . 0 5 (3 0 + t)} \mathrm {d} t}{e ^ {- 0 . 0 5 (3 0)}} = \int_ {0} ^ {\infty} e ^ {- 0. 0 5 t} \mathrm {d} t \\ = \left. \frac {e ^ {- 0 . 0 5 t}}{- 0 . 0 5} \right| _ {0} ^ {\infty} = \frac {1}{0 . 0 5} = 2 0 \\ \end{array}
$$

(iv)

$$
\begin{array}{l} \mathbf {E} \left[ T _ {3 0} ^ {2} \right] = 2 \int_ {0} ^ {\infty} t S _ {3 0} (t) d t \\ = 2 \int_ {0} ^ {\infty} t e ^ {- 0. 0 5 t} d t \\ = 2 \left(\frac {t e ^ {- 0 . 0 5 t}}{- 0 . 0 5} \Bigg | _ {0} ^ {\infty} + \frac {1}{0 . 0 5} \int_ {0} ^ {\infty} e ^ {- 0. 0 5 t} d t\right) \\ = \frac {2}{0 . 0 5 ^ {2}} = 8 0 0 \\ \end{array}
$$

$$
\operatorname {V a r} \left(T _ {3 0}\right) = 8 0 0 - 2 0 ^ {2} = 4 0 0
$$

9.28. The variance of a uniform distribution is the square of time to  $\omega$  divided by 12.

$$
\begin{array}{l} \frac {(\omega - 1 5) ^ {2}}{1 2} = 6 7 5 \\ (\omega - 1 5) ^ {2} = 8 1 0 0 \\ \omega = 1 0 5 \\ \end{array}
$$

The complete expectation of life is half the maximum remaining life  $(\omega - 25 = 80)$ , or 40. (B)

9.29. Age at death is uniformly distributed with  $\omega = 2\hat{e}_0 = 50$ . Then

$$
\operatorname {V a r} \left(T _ {1 0}\right) = \frac {(5 0 - 1 0) ^ {2}}{1 2} = \boxed {1 3 3 \frac {1}{4}} \quad (\mathbf {C})
$$

9.30. This is variance of curtate lifetime. We'll use formula (9.19). Expected value is

$$
\begin{array}{l} e _ {6 7: 3 1} = p _ {6 7} + _ {2} p _ {6 7} + _ {3} p _ {6 7} \\ = \frac {l _ {6 8} + l _ {6 9} + l _ {7 0}}{l _ {6 7}} \\ = \frac {9 2 , 7 0 6 . 1 + 9 1 , 9 3 6 . 9 + 9 1 , 0 8 2 . 4}{9 3 , 3 9 8 . 1} = 2. 9 5 2 1 5 2 \\ \end{array}
$$

The second moment is

$$
\mathbf {E} \left[ \left(\min  \left(K _ {6 7}, 3\right)\right) ^ {2} \right] = p _ {6 7} + 3 _ {2} p _ {6 7} + 5 _ {3} p _ {6 7}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 199 -->

EXERCISE SOLUTIONS FOR LESSON 9
177

$$
\begin{array}{l}
= \frac {l _ {6 8} + 3 l _ {6 9} + 5 l _ {7 0}}{l _ {6 7}} \\
= \frac {9 2 , 7 0 6 . 1 + 3 (9 1 , 9 3 6 . 9) + 5 (9 1 , 0 8 2 . 4)}{9 3 , 3 9 8 . 1} = 8. 8 2 1 6 8 7 \\
\end{array}
$$

The variance is  $8.821687 - 2.952152^{2} = \boxed{0.106485}$ .

9.31. The survival probabilities are

$$
p _ {x} = 0. 7
$$

$$
2 p _ {x} = (0. 7) (0. 5) = 0. 3 5
$$

$$
3 p _ {x} = (0. 3 5) (0. 3) = 0. 1 0 5
$$

$$
4 p _ {x} = 0
$$

The moments are

$$
\mathbf {E} \left[ K _ {x} \right] = 0. 7 + 0. 3 5 + 0. 1 0 5 = 1. 1 5 5
$$

$$
\mathbf {E} \left[ K _ {x} ^ {2} \right] = 2 (0. 7 + 0. 3 5 (2) + 0. 1 0 5 (3)) - 1. 1 5 5 = 2. 2 7 5
$$

$$
\operatorname {V a r} \left(K _ {x}\right) = 2. 2 7 5 - 1. 1 5 5 ^ {2} = \boxed {0. 9 4 0 9 7 5}
$$

9.32. For constant force of mortality, the curtate life expectancy is  $e^{-\mu} / (1 - e^{-\mu})$  by equation (9.22). Setting  $e_{35} = 49$  and solving for  $\mu$ , we get

$$
4 9 = \frac {e ^ {- \mu}}{1 - e ^ {- \mu}}
$$

$$
4 9 - 4 9 e ^ {- \mu} = e ^ {- \mu}
$$

$$
e ^ {- \mu} = \frac {4 9}{5 0}
$$

$$
\mu = 0. 0 2 0 2 0 3
$$

Using primes for revised functions, adding 0.01, the revised  $\mu^{\prime}$  is 0.030203. Then

$$
e _ {3 5} ^ {\prime} = \frac {e ^ {- 0 . 0 3 0 2 0 3}}{1 - e ^ {- 0 . 0 3 0 2 0 3}} = \boxed {3 2. 6 1 2 1 3}
$$

9.33. This could be done from the definition, and such a solution is provided in the official solutions. But we will use formulas (9.19) and (9.21). The survival probabilities are

$$
p _ {x} = 0. 9
$$

$$
2 p _ {x} = (0. 9) (0. 8) = 0. 7 2
$$

$$
3 p _ {x} = (0. 9) (0. 8) (0. 7) = 0. 5 0 4
$$

The moments are

$$
\mathbf {E} [ X ] = 0. 9 + 0. 7 2 + 0. 5 0 4 = 2. 1 2 4
$$

$$
\mathbf {E} \left[ X ^ {2} \right] = 0. 9 (1) + 0. 7 2 (3) + 0. 5 0 4 (5) = 5. 5 8
$$

$$
\operatorname {V a r} (X) = 5. 5 8 - 2. 1 2 4 ^ {2} = \boxed {1. 0 6 8 6 2 4} \quad (\mathbf {A})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 200 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

9.34. Survival is uniform. Complete temporary life expectancy to age 70 is therefore equal to the probability of death before age 70 times the median time to death (20), plus 40 times the probability of death after age 70. Setting this equal to 27.692,

$$
\begin{array}{l}
20_{40} q_{30} + 40 (1 - _{40} q_{30}) = 27.692 \\
40 - 20_{40} q_{30} = 27.692 \\
_{40} q_{30} = \frac{40 - 27.692}{20} = 0.6154 \\
\end{array}
$$

But $_{40} q_{30} = \frac{40}{(\omega - 30)}$, so $\omega - 30 = \frac{40}{0.6154} = 65$. The variance of a uniform distribution is the interval squared over 12. Here the interval for (30) is $\omega - 30 = 65$, so the answer is $65^2 / 12 = 352 \frac{1}{12}$. (B)

9.35. Use formula (9.18). Mortality follows a beta distribution with $\alpha = 2$ (multiply numerator and denominator of $\mu_x$ by 2 to see this). Therefore

$$
{}_{k} p_{30} = \left(\frac{80 - k}{80}\right)^2
$$

$$
c_{30} = \sum_{k=1}^{79} \left(\frac{80 - k}{80}\right)^2
$$

Notice that the numerators constitute a sum of squares from 1 to 79.

$$
c_{30} = \frac{1}{80^2} \sum_{k=1}^{79} k^2 = \frac{(79)(80)(159)}{(80^2)(6)} = 26.16875 \tag{A}
$$

You would get the correct answer choice using the approximation $c_{30} \approx \hat{c}_{30} - 0.5$.

9.36. Mortality follows a beta distribution. In the paragraph before example 9B on page 153 we mention that if $X$ follows a beta distribution, then

$$
\mathbf{E}[X] = \hat{c}_0 = \frac{\omega}{\alpha + 1}
$$

$$
\mu_x = \frac{\alpha}{\omega - x}
$$

Let $\alpha'$ be the revised $\alpha$. We are given

$$
\frac{\omega}{\alpha' + 1} = \frac{\omega}{2(\alpha + 1)} \quad \text{from (i)}
$$

$$
\frac{\alpha'}{\omega - x} = \frac{2.25\alpha}{\omega - x} \quad \text{from (ii)}
$$

From the second equation, $\alpha' = 2.25\alpha$. From the first equation,

$$
2.25\alpha + 1 = 2\alpha + 2
$$

$$
0.25\alpha = 1
$$

$$
\alpha = \boxed{4} \quad \text{(D)}
$$

9.37. Mortality is exponential with variance 100 and therefore mean $\sqrt{100} = 10$; $p_x = e^{-x/10}$. To calculate $\mathbf{E}[\min(T, 10)]$, the 10-year temporary complete life expectancy, we use formula (9.6).

$$
\int_{0}^{10} e^{-x/10} \mathrm{d}x = 10(1 - e^{-1}) = 6.3212 \quad \text{(C)}
$$

Alternatively, $\mathbf{E}[X]$ is the complete expectation now minus the probability of survival for 10 years times the complete expectation 10 years from now, or

$$
E[X] = \hat{c}_{x:\overline{10}} = \hat{c}_x - {}_{10} p_x \hat{c}_{x+10} = 10(1 - e^{-10(0.1)}) = 6.3212
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 201 -->

QUIZ SOLUTIONS FOR LESSON 9
179

9.38. We use equation (9.6) in conjunction with $_{1}p_{30} = S_{0}(30 + t) / S_{0}(30)$.

$$
\begin{array}{l}
\hat{e}_{30:50} = \int_{0}^{50} _{1}p_{30} \, dt \\
= \frac{\int_{30}^{80} (1 - (0.01t)^2) \, dt}{S_{0}(30)} \\
S_{0}(30) = 1 - \left(0.01(30)\right)^2 = 0.91 \\
\end{array}
$$

$$
\begin{array}{l}
\int_{30}^{80} (1 - (0.01t)^2) \, dt = 50 - \frac{0.01^2(80^3 - 30^3)}{3} = 33\frac{5}{6} \\
\hat{e}_{30:50} = \frac{33\frac{5}{6}}{0.91} = \boxed{37.179} \quad \text{(D)}
\end{array}
$$

9.39. Since $_{2}p_{70}$ is equal for all three models and $e_{70:21} = p_{70} + _{2}p_{70}$, the answer depends purely on $p_{70}$. The curve $_{1}p_{70}$ for $t \in [0,2]$ is a line for DM and a convex curve lying below the line for CF (since they intersect at $t = 0$ and $t = 2$), so $\mathrm{CF} < \mathrm{DM}$. For SULT, we find that $d_{70} = 91,082.40 - 90,134.00 = 948.40$ while $d_{71} = 90,134.00 - 89,082.10$. The number of deaths under DM is the same in both years, so it must be less than SULT in the first year, making $p_{70}^{\mathrm{SULT}} > p_{70}^{\mathrm{DM}}$ and $\mathrm{DM} > \mathrm{CF}$. Thus (C) is the correct choice.

9.40. The new model is beta, so the expected lifetime is $\hat{e}_x = (\omega - x) / (\alpha + 1)$ and can set up simultaneous equations to solve for $\omega$:

$$
\frac{\omega - 30}{\alpha + 1} = \frac{4}{3} \left(\frac{\omega - 30}{2}\right) \quad \text{from (ii)}
$$

$$
\frac{\omega - 60}{\alpha + 1} = 20 \quad \text{from (iii)}
$$

From the second equation, $\alpha + 1 = (\omega - 60) / 20$ which we plug into the first equation.

$$
\begin{array}{l}
\frac{20(\omega - 30)}{\omega - 60} = \frac{4}{3} \left(\frac{\omega - 30}{2}\right) \\
\frac{20}{\omega - 60} = \frac{4}{6} = \frac{2}{3} \\
\omega - 60 = \frac{20}{2/3} = 30 \\
\omega = 90 \\
\end{array}
$$

Then in the previous uniform model, $\hat{e}_{70} = (90 - 70) / 2 = \boxed{10}$. (B) It is not necessary to solve for $\alpha$, but $\alpha = 0.5$.

## Quiz Solutions

9-1. Calculate $_{1}p_{50}$.

$$
\begin{array}{l}
\int_{50}^{50 + t} \mu_x \, dx = - \ln (10 - \sqrt{x}) \Big|_{50}^{50 + t} \\
= \ln \left(10 - \sqrt{50}\right) - \ln \left(10 - \sqrt{50 + t}\right) \\
_{1}p_{50} = \exp \left(- \int_{50}^{50 + t} \mu_x \, dx\right) = \frac{10 - \sqrt{50 + t}}{10 - \sqrt{50}} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 202 -->

9. SURVIVAL DISTRIBUTIONS: MOMENTS

Calculate  $\hat{e}_{50}$  using formula (9.2).

$$
\begin{array}{l} \hat {e} _ {5 0} = \int_ {0} ^ {5 0} \frac {1 0 - \sqrt {5 0 + t}}{1 0 - \sqrt {5 0}} d t \\ = \frac {1}{1 0 - \sqrt {5 0}} \left(5 0 0 - \frac {2}{3} (5 0 + t) ^ {3 / 2} \Bigg | _ {0} ^ {5 0}\right) \\ = \frac {1}{1 0 - \sqrt {5 0}} \left(5 0 0 - \frac {2}{3} (1 0 0 ^ {3 / 2} - 5 0 ^ {3 / 2})\right) \\ = \frac {6 9 . 0 3 5 5 9}{2 . 9 2 8 9 3} = \boxed {2 3. 5 7} \\ \end{array}
$$

9-2. Set up the equation for  $\hat{e}_{20;\mathfrak{m}}$ .

$$
\hat {e} _ {2 0; \mathfrak {m}} = \frac {1 0 0 - n}{1 0 0} (n) + \frac {n}{1 0 0} \left(\frac {n}{2}\right)
$$

$$
4 8 0 0 = 1 0 0 n - n ^ {2} + 0. 5 n ^ {2} = - 0. 5 n ^ {2} + 1 0 0 n
$$

We therefore have the quadratic  $n^2 - 200n + 9600 = 0$ . Solutions are  $n = \boxed{80}$  and  $n = 120$ . However, 120 is spurious since  $20 + n$  must be less than  $\omega$ .

9-3. First calculate the mean:

$$
e _ {9 0} = 0. 9 8 + 0. 9 5 = 1. 9 3
$$

Then the second moment, using formula (9.20):

$$
\mathbf {E} \left[ K _ {9 0} ^ {2} \right] = 0. 9 8 + 0. 9 5 (3) = 3. 8 3
$$

The variance is  $\operatorname{Var}(K_{90}) = 3.83 - 1.93^2 = \boxed{0.1051}$ .

9-4. Using  $\hat{e}_{20;\overline{241}} = 24_{24}p_{20} + 12_{24}q_{20}$  and  $e_{20;\overline{241}} = \hat{e}_{20;\overline{241}} - 0.5_{24}q_{20}$ , we have

$$
\begin{array}{l} 2 0. 2 5 = 2 4 _ {2 4} p _ {2 0} + 1 1. 5 _ {2 4} q _ {2 0} \\ = 2 4 - 2 4 _ {2 4} q _ {2 0} + 1 1. 5 _ {2 4} q _ {2 0} \\ \end{array}
$$

$$
{ } _ { 2 4 } q _ { 2 0 } = \frac { 3 . 7 5 } { 1 2 . 5 } = 0 . 3
$$

$$
\begin{array}{l} \frac {2 4}{\omega - 2 0} = 0. 3 \\ \omega - 2 0 = 8 0 \\ \omega = \boxed {1 0 0} \\ \end{array}
$$

![img-8.jpeg](_assets/Lesson 09 - Survival Distributions - Moments/p202-i0-img-8.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
