<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 14 Insurance: Continuous—Moments—Part 1 -->



<!-- page 301 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 14

# Insurance: Continuous—Moments—Part 1

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 4.3, 4.4.1, 4.4.5–4.4.8

## 14.1 Definitions and general formulas

In this and the next lesson, we will discuss the evaluation of moments of insurances payable at the moment of death. The present value random variable for such an insurance is continuous. We sometimes say that the insurance is **continuous**. In the exercises, some questions use the term “fully continuous”. At this point, ignore the word “fully”. We will explain that word when we discuss premiums.

The IAN symbols for insurances payable at the moment of death are the same as the symbols for insurance payable at the end of the year of death, except that bars are placed on the A’s. Thus, the expected present value of:

Whole life insurance is denoted by $\bar{A}_x$, which represents the present value of $v^{T_x}$.

$n$-year term insurance is denoted by $\bar{A}_{x:m}^{1}$, which represents the present value of $v^{T_x}$ if $T_x \leq n$, 0 otherwise.

$n$-year deferred insurance is denoted by $n|\bar{A}_x$, which represents the present value of 0 if $T_x \leq n$, $v^{T_x}$ otherwise.

$n$-year deferred $m$-year term insurance is denoted by $n|\bar{A}_{x:m}^{1}$, which represents the present value of $v^{T_x}$ if $n < T_x \leq n + m$, 0 otherwise.

$n$-year endowment insurance is denoted by $\bar{A}_{x:m}$, which represents the present value of $v^{T_x}$ if $T_x \leq n$, $v^n$ otherwise.

Notice that pure endowments are never payable at death, so no bar would ever be put on $A_{x:m}$.

The first contract we’ll discuss is **whole life insurance**. Whole life insurance on $(x)$ pays a benefit at the time of $(x)$’s death, whenever $(x)$ dies. Let’s consider a whole life insurance of 1 on $(x)$ that pays 1 at the moment of death of $(x)$. When an insurance is payable at the moment of death, it is called **continuous**, since the random variables associated with its present value are continuous random variables. Let $Z$ denote the present value of this whole life insurance. We have defined $T_x$ as the time until death. Then $Z = v^{T_x}$. The expected value of $Z$ is obtained by integrating $v^{T_x}$ over the density function of $T_x$. So

$$
E[Z] = \bar{A}_x = \int_0^{\infty} v^t f_x(t) \, dt \tag{14.1}
$$

By equation (7.8) on page 111, the density function of $T_x$ is, $f_x(t) = {}_t p_x \mu_{x + t}$. Also, $v^t = e^{-\delta t}$. So the equation becomes

$$
\bar{A}_x = \int_0^{\infty} e^{-\delta t} {}_t p_x \mu_{x + t} \, dt \tag{14.2}
$$

We may also be interested in the variance, third moment, etc. of $Z$. To calculate these, we need to calculate higher moments of $Z$. Higher moments of $Z$ can be calculated by raising $v^{T_x}$ to powers while leaving the density function intact:

$$
E[Z^n] = \int_0^{\infty} e^{-n \delta t} {}_t p_x \mu_{x + t} \, dt
$$

Notice that $E[Z^n]$ at force of interest $\delta$ equals $E[Z]$ at force of interest $n\delta$. This is the “rule of moments”, which we already discussed on page 249.

The variance of $Z$ can be calculated as

$$
\operatorname{Var}(Z) = E[Z^2] - E[Z]^2 = {}^2 \bar{A}_x - \bar{A}_x^2 \tag{14.3}
$$



<!-- page 302 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

We'll develop a general formula for the $n^{\text{th}}$ moment of an insurance. Let $b_{t}$ be the benefit paid if death occurs at time $t$. For more generality, we'll allow interest to vary as well. Let $v_{t}$ be the appropriate discount factor for the present value of the benefit if death occurs at time $t$. If $Z$ is the present value random variable for an insurance providing a benefit of $b_{t}$ at time $t$, then

$$
\mathbf {E} [ Z ^ {n} ] = \int_ {0} ^ {\infty} b _ {t} ^ {n} v _ {t} ^ {n} _ {t} p _ {x} \mu_ {x + t} \mathrm {d} t
$$

Notice that, when calculating $n^{\mathrm{th}}$ moments, $b_{t}$ and $v_{t}$, but not $_{t}p_{x}\mu_{x + t}$, are raised to the $n^{\mathrm{th}}$ power.

To calculate the expected present value of a continuous insurance, one must carry out the integral of formula (14.2). This means a probability density function must be provided. In most cases, including plausible mortality functions such as Makeham, there is no closed form for the integral and it must be numerically approximated. On exams, you can only be expected to evaluate insurances for mortality functions that allow evaluation of the integrals in closed form. We will discuss two such mortality functions in detail: constant force of mortality and uniformly distributed age at death.

## 14.2 Constant force of mortality

! The material in this section appeared very frequently on exams before 2012, but is rare currently. This material will only have limited use on the actual exam. Skim it. Do have a look at the enumerated list on page 282, work out Quiz 14-1, and maybe do a few exercises. The $\mu / (\mu + \delta)$ formulas in that list will be useful for the occasional question that may appear on the exam, and if you take ALTAM it is sometimes used in multi-state models. But don't spend too much time on this material.

Constant force of mortality leads to simple integrals for evaluating expected present values.

Let's first work out the simplest case: constant face amount of 1, constant force of interest, constant force of mortality. The exponential distribution has no memory, so the results will not depend on the age of the insured.

**EXAMPLE 14A** The force of mortality for $(x)$ is $\mu$. The force of interest is $\delta$.

1. Let $Z_{1}$ be the random variable for 1 unit of whole life insurance. Calculate $\mathbf{E}[Z_1]$ and $\operatorname{Var}(Z_1)$.
2. Let $Z_{2}$ be the random variable for 1 unit of term insurance for 5 years. Calculate $\mathbf{E}[Z_2]$ and $\operatorname{Var}(Z_2)$.
3. Let $Z_{3}$ be the random variable for 1 unit of 10-year deferred whole life insurance. Calculate $\mathbf{E}[Z_3]$ and $\operatorname{Var}(Z_3)$.
4. Let $Z_{4}$ be the random variable for the present value of 20-year endowment insurance of 1. Suppose $\mu = 0.01$, $\delta = 0.04$. Calculate $\mathbf{E}[Z_4]$ and $\operatorname{Var}(Z_4)$.

**SOLUTION:** 1. Under constant force of mortality, $p_x = e^{-\mu t}$. We have

$$
\begin{array}{l}
\mathbf {E} [ Z _ {1} ] = \int_ {0} ^ {\infty} e ^ {- \delta t} e ^ {- \mu t} \mu d t \\
= \int_ {0} ^ {\infty} e ^ {- (\delta + \mu) t} \mu d t \\
= - \frac {\mu}{\mu + \delta} e ^ {- (\delta + \mu) t} \Bigg | _ {0} ^ {\infty} \\
= \frac {\mu}{\mu + \delta} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 303 -->

14.2. CONSTANT FORCE OF MORTALITY

By the rule of moments, we calculate the second moment by doubling  $\delta$ .

$$
\mathbf {E} \left[ Z _ {1} ^ {2} \right] = \frac {\mu}{\mu + 2 \delta}
$$

$$
\operatorname {V a r} \left(Z _ {1}\right) = \frac {\mu}{\mu + 2 \delta} - \left(\frac {\mu}{\mu + \delta}\right) ^ {2}
$$

2. The term insurance is the same as the whole life insurance, except that we integrate from 0 to 5 instead of from 0 to  $\infty$ .

$$
\begin{array}{l} \mathbf {E} \left[ Z _ {2} \right] = \int_ {0} ^ {5} e ^ {- \delta t} e ^ {- \mu t} \mu d t \\ = \frac {\mu}{\mu + \delta} \left(1 - e ^ {- 5 (\mu + \delta)}\right) \\ \end{array}
$$

$$
\mathbf {E} \left[ Z _ {2} ^ {2} \right] = \frac {\mu}{\mu + 2 \delta} \left(1 - e ^ {- 5 (\mu + 2 \delta)}\right)
$$

$$
\operatorname {V a r} \left(Z _ {2}\right) = \frac {\mu}{\mu + 2 \delta} \left(1 - e ^ {- 5 (\mu + 2 \delta)}\right) - \left(\left(\frac {\mu}{\mu + \delta}\right) \left(1 - e ^ {- 5 (\mu + \delta)}\right)\right) ^ {2}
$$

3. For the deferred insurance, we integrate from 10 to  $\infty$ .

$$
\begin{array}{l} \mathbf {E} \left[ Z _ {3} \right] = \int_ {1 0} ^ {\infty} e ^ {- \delta t} e ^ {- \mu t} \mu d t \\ = \frac {\mu}{\mu + \delta} \left(e ^ {- 1 0 (\mu + \delta)}\right) \\ \end{array}
$$

$$
\mathbf {E} \left[ Z _ {3} ^ {2} \right] = \frac {\mu}{\mu + 2 \delta} \left(e ^ {- 1 0 (\mu + 2 \delta)}\right)
$$

$$
\operatorname {V a r} \left(Z _ {3}\right) = \frac {\mu}{\mu + 2 \delta} \left(e ^ {- 1 0 (\mu + 2 \delta)}\right) - \left(\frac {\mu}{\mu + \delta} \left(e ^ {- 1 0 (\mu + \delta)}\right)\right) ^ {2}
$$

4. We are using numerical values for this part of the example to make it more concrete.

For the endowment insurance the expected value is the sum of the expected values of term insurance and a pure endowment. Let the term insurance be  $Z_{5}$  and the pure endowment  $Z_{6}$ . For term insurance, by substituting 20 for 5, we can use what we calculated above:

$$
\mathbf {E} \left[ Z _ {5} \right] = \frac {\mu}{\mu + \delta} \left(1 - e ^ {- 2 0 (\delta + \mu)}\right) = \frac {1}{5} \left(1 - e ^ {- 1}\right) = 0. 2 (1 - 0. 3 6 7 8 7 9) = 0. 1 2 6 4 2 4
$$

For the pure endowment,

$$
\mathbf {E} \left[ Z _ {6} \right] = _ {2 0} p _ {s} v ^ {2 0} = e ^ {- 2 0 (\mu + \delta)} = 0. 3 6 7 8 7 9
$$

Therefore  $\mathbf{E}[Z_4] = 0.126424 + 0.367879 = \boxed{0.494304}$ .

We now calculate the second moment.

$$
\begin{array}{l} \mathbf {E} \left[ Z _ {4} ^ {2} \right] = \int_ {0} ^ {2 0} e ^ {- 2 \delta t} e ^ {- \mu t} \mu d t + \int_ {2 0} ^ {\infty} e ^ {- 4 0 \delta} e ^ {- \mu t} \mu d t \\ = \frac {\mu}{\mu + 2 \delta} \left(1 - e ^ {- 2 0 (\mu + 2 \delta)}\right) + e ^ {- 4 0 \delta} e ^ {- 2 0 \mu} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 304 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

In the second integral, we pulled out the constant $e^{-40\delta}$ and were left with the integral of the density from 20 to $\infty$, which is the survival function. For an exponential, the survival function at $t$ is $e^{-\mu t}$. Continuing,

$$
\begin{array}{l}
\mathbf{E}[Z_4^2] = \frac{1}{9} (1 - e^{-1.8}) + e^{-1.8} \\
= \frac{1}{9} (1 - 0.165299) + 0.165299 = 0.258043 \\
\end{array}
$$

$$
\operatorname{Var}(Z_4) = 0.258043 - 0.494304^2 = \boxed{0.013707}
$$

The above example was meant to show you how you can calculate insurances from first principles, but you would never do so much work. For routine questions with constant force of mortality, you will speed up your work with shortcuts. Let's go through shortcuts for constant force of mortality only.

1. The expected present value of a whole life insurance of 1 with benefit paid at moment of death is $\tilde{A}_x = \mu / (\mu + \delta)$. Engrave that in your head.
2. An $n$-year deferred whole life insurance is a whole life insurance paid $n$ years later if the insured survives. In other words, it's an $n$-year pure endowment with a benefit equal to a whole life insurance at age $x + n$. So $n \mid \tilde{A}_x = {}_nE_x \tilde{A}_{x+n}$ for any mortality assumption. For constant force, ${}_nE_x = v^n {}_np_x = e^{-(\mu + \delta)n}$, and $\tilde{A}_{x+n} = \tilde{A}_x$ since the expected present value is independent of age. It follows that

$$
{}_n \mid \tilde{A}_x = e^{-n(\mu + \delta)} \frac{\mu}{\mu + \delta} \tag{14.4}
$$

3. A term life insurance is an immediate whole life insurance minus a deferred whole life insurance. $\tilde{A}_{x:m}^1 = \tilde{A}_x - {}_nE_x\tilde{A}_{x + n}$ for any mortality assumption. For constant force, since $\tilde{A}_{x + n} = \tilde{A}_x$, it follows that

$$
\tilde{A}_{x:m}^1 = \tilde{A}_x (1 - {}_nE_x) = \frac{\mu}{\mu + \delta} \left(1 - e^{-n(\mu + \delta)}\right) \tag{14.5}
$$

This equation works even if the force of mortality is not constant after the term period. In such a case, $\tilde{A}_{x + n} \neq \tilde{A}_x$, but you can still prove this formula by integrating over the $n$-year term period. Intuitively, the force of mortality after the term period cannot have any effect on the EPV of the term insurance, so you might as well assume that it is constant after the term period even if it isn't.

4. A deferred term insurance is the difference of two deferred whole life insurances:

$$
{}_n \mid \tilde{A}_{x:m}^1 = \tilde{A}_x ({}_nE_x - {}_{m + n}E_x) = \frac{\mu e^{-n(\mu + \delta)}}{\mu + \delta} \left(1 - e^{-m(\mu + \delta)}\right) \tag{14.6}
$$

5. An endowment insurance is a term life insurance plus a pure endowment. For constant force, it follows that

$$
\tilde{A}_{x:m} = \frac{\mu}{\mu + \delta} \left(1 - e^{-n(\mu + \delta)}\right) + e^{-n(\mu + \delta)} \tag{14.7}
$$

6. To calculate the $j^{\text{th}}$ moment, multiply $\delta$ by $j$ in each of these formulas.

![img-0.jpeg](_assets/Lesson 14 - Insurance - Continuous—Moments—Part 1/p304-i0-img-0.jpeg)

Quiz 14-1 An insurance contract on (30) will pay $1000 at the moment of death if (30) dies before reaching age 40. It will pay $2000 if the insured survives to age 40.

You are given:

i) The force of mortality is constant and equal to 0.01 at all durations.
ii) $\delta = 0.05$

Calculate the expected present value of this contract.

Table 15.1 on page 306 summarizes results for standard insurances (of 1) payable at the moment of death for constant force of mortality.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 305 -->

14.3. RELATIONSHIPS AMONG THE VARIOUS TYPES OF INSURANCE

# 14.3 Relationships Among the Various Types of Insurance

You may split a whole life insurance up into a term insurance and a deferred insurance. This allows calculating the expected value, since $\mathbf{E}[Z_1 + Z_2] = \mathbf{E}[Z_1] + \mathbf{E}[Z_2]$. This also allows calculating higher moments, because $Z_1$ and $Z_2$ are mutually exclusive. "Mutually exclusive" means that regardless of the time of death, only one of the two variables is nonzero. If death occurs during the term period, the deferred insurance is 0; if death occurs afterwards, the term insurance is 0. Therefore $\mathbf{E}\big[(Z_1 + Z_2)^n\big] = \mathbf{E}[Z_1^n] + \mathbf{E}[Z_2^n]$ (all the cross terms are zero). However, the variance of $Z_1 + Z_2$ is not the sum of the individual variances of $Z_1$ and $Z_2$. The variance should be calculated as second moment minus first moment squared.

EXAMPLE 14B An insurance contract on (70) will pay $5 if death occurs before age 90 and $1 if death occurs after age 90. The benefit is paid at the moment of death.

You are given:

i) $Z$ is the present value random variable for this contract.
ii) $\mu_{70 + t} = 0.02, t > 0$.
iii) $\delta = 0.04$

Calculate $\operatorname{Var}(Z)$.

SOLUTION: Let $Z_{1}$ and $Z_{2}$ be the present value random variables for a 20-year term insurance and a 20-year deferred insurance respectively. Then $Z = 5Z_{1} + Z_{2}$, and $Z_{1}Z_{2} = 0$. Using the shortcuts above,

$$
\begin{array}{l}
\mathbf {E} [ Z _ {1} ] = \frac {\mu}{\mu + \delta} \left(1 - e ^ {- n (\mu + \delta)}\right) = \frac {0 . 0 2}{0 . 0 6} \left(1 - e ^ {- 1. 2}\right) = 0. 2 3 2 9 3 5 \\
\mathbf {E} \left[ Z _ {1} ^ {2} \right] = \frac {\mu}{\mu + 2 \delta} \left(1 - e ^ {- n (\mu + 2 \delta)}\right) = \frac {0 . 0 2}{0 . 1 0} \left(1 - e ^ {- 2}\right) = 0. 1 7 2 9 3 3 \\
\mathbf {E} \left[ Z _ {2} \right] = e ^ {- n (\mu + \delta)} \frac {\mu}{\mu + \delta} = e ^ {- 1. 2} \frac {0 . 0 2}{0 . 0 6} = 0. 1 0 0 3 9 8 \\
\mathbf {E} \left[ Z _ {2} ^ {2} \right] = e ^ {- n (\mu + 2 \delta)} \frac {\mu}{\mu + 2 \delta} = e ^ {- 2} \frac {0 . 0 2}{0 . 1 0} = 0. 0 2 7 0 6 7 \\
\end{array}
$$

Therefore, the first and second moments and the variance of $Z$ are

$$
\begin{array}{l}
\mathbf {E} [ Z ] = 5 \mathbf {E} [ Z _ {1} ] + \mathbf {E} [ Z _ {2} ] = 5 (0. 2 3 2 9 3 5) + 0. 1 0 0 3 9 8 = 1. 2 6 5 0 7 \\
\mathbf {E} \left[ Z ^ {2} \right] = \mathbf {E} \left[ \left(5 Z _ {1} + Z _ {2}\right) ^ {2} \right] = 2 5 \mathbf {E} \left[ Z _ {1} ^ {2} \right] + \mathbf {E} \left[ Z _ {2} ^ {2} \right] = 2 5 (0. 1 7 2 9 3 3) + 0. 0 2 7 0 6 7 = 4. 3 5 0 3 9 \\
\operatorname {V a r} (Z) = 4. 3 5 0 3 9 - 1. 2 6 5 0 7 ^ {2} = \boxed {2. 7 5 0 0} \\
\end{array}
$$

Similarly, an endowment insurance can be split into a term insurance and a pure endowment. Once again the two benefits are mutually exclusive, so that the $k^{\text{th}}$ moment is the sum of the individual $k^{\text{th}}$ moments. We could've saved work calculating the second moment in Example 14A part 4 using this method, and calculating

$$
\mathbf {E} \left[ Z _ {6} ^ {2} \right] = _ {2 0} p _ {x} v ^ {4 0} = e ^ {- 0. 0 1 (2 0) - 0. 0 4 (4 0)} = e ^ {- 1. 8}
$$

where the discount factor is squared to double the force of interest. This would avoid the need to calculate the second integral $\int_{20}^{\infty}e^{-40\delta}_{t}p_{x}\mu_{x + t}\mathrm{d}t$.

Splitting an insurance into a term and a deferred insurance will be especially helpful if a parameter changes at some duration. For example, if the force of mortality or the force of interest changes at time $n$, you would evaluate a whole life insurance as an $n$-year term life insurance plus an $n$-year deferred whole life insurance. To evaluate the moments of the $n$-year deferred insurance, we use:

$$
\boxed {n} \tilde {A} _ {x} = n E _ {x} \tilde {A} _ {x + n} \tag {14.8}
$$

which is true for any mortality assumption (not just constant force).

The next few examples illustrate the idea of splitting an insurance into term and deferred in order to handle varying assumptions.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 306 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

EXAMPLE 14C An insurance company offers a retirement plan which pays a $1,000,000 lump sum to a person who survives to age 65. For a specific purchaser, you are given:

i) He is age 50.
ii) His force of mortality is 0.005 at all durations.
iii) $\delta = 0.05$

Calculate the expected present value of the retirement plan for this purchaser.

SOLUTION: The retirement plan is a pure endowment. The expected present value of a pure endowment under constant force of mortality is $nE_x = e^{-(\mu + \delta)nt}$. Therefore, the expected present value of the pure endowment in this example is

$$
1,000,000_{15}E_{50} = 1,000,000e^{-(0.005 + 0.05)15} = \boxed{438,235}
$$

EXAMPLE 14D An insurance company offers a retirement insurance plan. This plan pays $1,000,000 at the time of death, if death occurs after age 65. For a specific purchaser, you are given:

i) He is age 50.
ii) His force of mortality is

$$
\mu_{50 + t} = \begin{cases}
0.005 &amp; t \leq 15 \\
0.02 &amp; t > 15
\end{cases}
$$

iii) $\delta = 0.05$

Calculate the expected present value of the retirement insurance plan for this purchaser.

SOLUTION: In the previous example, we calculated the value of a 15-year pure endowment for this purchaser as 0.438235. This factor discounts to age 50 the value of any benefit the person receives at age 65. Once the purchaser reaches age 65, the value of the insurance is

$$
1,000,000\bar{A}_{65} = 1,000,000\frac{\mu}{\mu + \delta} = 1,000,000\left(\frac{0.02}{0.02 + 0.05}\right) = \frac{2,000,000}{7}
$$

Notice that at age 65, the lower force of mortality before age 65 is irrelevant to the calculation.

The expected present value of the retirement insurance plan at age 50 is

$$
1,000,000_{15}\bar{A}_{50} = _{15}E_{50}(1,000,000\bar{A}_{65}) = 0.438235\left(\frac{2,000,000}{7}\right) = \boxed{125,210}
$$

Students sometimes mistakenly think that the $\mu$ of the second period (0.02) in the above example should be used for computing the discount factor $_{15}p_{50}$ to apply to the deferred insurance in the above example. If you understand the above two examples, you will avoid this mistake. The pure endowment discount factor uses the $\mu$ and $\delta$ of the discount period, regardless of what you are discounting.

Now we're ready for an example of a whole life insurance with varying force of mortality, in which you would split the whole life into a term and deferred insurance.

EXAMPLE 14E A whole life insurance on $(x)$ provides a benefit of 1000 at the moment of death. You are given

i) $\mu_{x + t} = \begin{cases}
0.01 &amp; t < 5 \\
0.02 &amp; t \geq 5
\end{cases}$
ii) $\delta = 0.06$

Let $Z$ be the present value of the insurance.

Calculate $\operatorname{Var}(Z)$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 307 -->

14.3. RELATIONSHIPS AMONG THE VARIOUS TYPES OF INSURANCE

SOLUTION: The variance with a benefit of 1000 is $1000^2$ times the variance with a benefit of 1. We'll let $Z'$ be the present value of an insurance with a benefit of 1, for which the rule of moments applies.

Split the insurance $Z'$ up into a 5-year term life insurance $(Z_1)$ and a 5-year deferred whole life insurance $(Z_2)$. Then, for the term insurance, $\mu = 0.01$ and $\delta = 0.06$. We use equation (14.5). As indicated on page 282, we can use this equation even though the force of mortality is not constant after the term period.

$$
\mathbf{E}[Z_1] = \frac{\mu}{\mu + \delta} \left(1 - e^{-\pi (\mu + \delta)}\right) = \frac{1}{7} \left(1 - e^{-5(0.07)}\right) = 0.042187
$$

$$
\mathbf{E}[Z_1^2] = \frac{\mu}{\mu + 2\delta} \left(1 - e^{-\pi (\mu + 2\delta)}\right) = \frac{1}{13} \left(1 - e^{-5(0.13)}\right) = 0.036766
$$

For the deferred insurance, we will use formula (14.8). First we calculate the 5-year pure endowment at $\delta$ and $2\delta$; $\mu = 0.01$ in this period.

$$
{}_5E_x = e^{-5(0.01 + 0.06)} = 0.704688
$$

$$
{}^2_5E_x = e^{-5(0.01 + 0.12)} = 0.522046
$$

Then we calculate $A_{x+5}$ at $\delta$ and $2\delta$; $\mu = 0.02$ in this period.

$$
\bar{A}_{x+5} = \frac{\mu}{\mu + \delta} = \frac{0.02}{0.02 + 0.06} = 0.25
$$

$$
{}^2\bar{A}_{x+5} = \frac{\mu}{\mu + 2\delta} = \frac{0.02}{0.02 + 0.12} = \frac{1}{7}
$$

It follows that

$$
\mathbf{E}[Z_2] = {}_5E_x \bar{A}_{x+5} = (0.704688)(0.25) = 0.176172
$$

$$
\mathbf{E}[Z_2^2] = {}^2_5E_x {}^2\bar{A}_{x+5} = (0.522046)\left(\frac{1}{7}\right) = 0.074578
$$

$$
\mathbf{E}[Z'] = \mathbf{E}[Z_1] + E[Z_2] = 0.042187 + 0.176172 = 0.218359
$$

$$
\mathbf{E}[Z'^2] = \mathbf{E}\left[(Z_1 + Z_2)^2\right] = \mathbf{E}[Z_1^2] + \mathbf{E}[Z_2^2] = 0.036766 + 0.074578 = 0.111344
$$

where in the last line, the cross term $\mathbf{E}[Z_1Z_2]$ is zero since $Z_1$ and $Z_2$ are mutually exclusive.

We calculate the variance as the second moment of $Z$ minus the first moment squared.

$$
\operatorname{Var}(Z') = 0.111344 - 0.218359^2 = 0.063663
$$

$$
\operatorname{Var}(Z) = 1,000,000(0.063663) = \boxed{63,663}
$$

A hard exam question could vary everything: interest rate, force of mortality, benefit.

EXAMPLE 14F An insurance provides a benefit of 100 at the moment of death if death occurs in the first 10 years and 50 at the moment of death if death occurs after 10 years. You are given:

i) $\mu_{x+t} = \begin{cases} 0.01 &amp; t \leq 10 \\ 0.02 &amp; t > 10 \end{cases}$

ii) $\delta_t = \begin{cases} 0.05 &amp; t \leq 10 \\ 0.04 &amp; t > 10 \end{cases}$

Let $Z$ be the random variable for the present value of this insurance.

Calculate $\operatorname{Var}(Z)$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 308 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

SOLUTION: Let $Z_{1}$ be a 10-year term life insurance for 100 and $Z_{2}$ a 10-year deferred whole life insurance for 50. The appropriate rate to discount a whole life insurance deferred for 10 years back to $t = 0$ is $e^{-10(\mu + \delta)} = e^{-10(0.01 + 0.05)} = e^{-0.6}$, and we will use this in the calculation of the moments of $Z_{2}$. Then

$$
\mathbf {E} \left[ Z _ {1} \right] = 1 0 0 \left(\frac {0 . 0 1}{0 . 0 1 + 0 . 0 5}\right) \left(1 - e ^ {- 1 0 (0. 0 1 + 0. 0 5)}\right) = 1 0 0 \left(\frac {1 - e ^ {- 0 . 6}}{6}\right)
$$

$$
\mathbf {E} \left[ Z _ {2} \right] = 5 0 e ^ {- 0. 6} \left(\frac {0 . 0 2}{0 . 0 2 + 0 . 0 4}\right) = 5 0 \left(\frac {e ^ {- 0 . 6}}{3}\right)
$$

$$
\mathbf {E} [ Z ] = 1 0 0 \left(\frac {1 - e ^ {- 0 . 6}}{6}\right) + 5 0 \left(\frac {e ^ {- 0 . 6}}{3}\right) = \frac {5 0}{3}
$$

Because of the way the parameters were rigged, the expected value came out rational, but the second moment won't be so nice.

$$
\mathbf {E} \left[ Z _ {1} ^ {2} \right] = 1 0 0 ^ {2} \left(\frac {0 . 0 1}{0 . 0 1 + 0 . 1 0}\right) \left(1 - e ^ {- 1 0 (0. 0 1 + 0. 1 0)}\right) = 1 0, 0 0 0 \left(\frac {1 - e ^ {- 1 . 1}}{1 1}\right)
$$

$$
\mathbf {E} \left[ Z _ {2} ^ {2} \right] = 5 0 ^ {2} e ^ {- 1. 1} \left(\frac {0 . 0 2}{0 . 0 2 + 0 . 0 8}\right) = 2, 5 0 0 \left(\frac {e ^ {- 1 . 1}}{5}\right)
$$

$$
\mathbf {E} \left[ Z ^ {2} \right] = \frac {1 0 , 0 0 0}{1 1} + e ^ {- 1. 1} \left(5 0 0 - \frac {1 0 , 0 0 0}{1 1}\right) = 7 7 2. 9 1 6 4
$$

The variance is therefore $772.9164 - (50 / 3)^2 = \boxed{495.1386}$

An occasional exam theme is a benefit increasing at a continuously compounded rate. You can offset that rate of increase against $\delta$ and then proceed as above.

EXAMPLE 14G A term life insurance provides a benefit at the moment of death of $e^{0.02t}$ if death occurs at time $t$, $t \leq 10$. You are given:

i) $\mu = 0.01$
ii) $\delta = 0.05$

$Z$ is the present value of the term life insurance.

Calculate $\operatorname{Var}(Z)$.

SOLUTION: The net force of interest after subtracting the rate of benefit increase is $0.05 - 0.02 = 0.03$. Doubling this net force of interest will yield the second moment.

$$
\mathbf {E} [ Z ] = \frac {0 . 0 1}{0 . 0 1 + 0 . 0 3} \left(1 - e ^ {- (0. 0 1 + 0. 0 3) (1 0)}\right) = \frac {1 - e ^ {- 0 . 4}}{4} = 0. 0 8 2 4 2 0
$$

$$
\mathbf {E} \left[ Z ^ {2} \right] = \frac {0 . 0 1}{0 . 0 1 + 2 (0 . 0 3)} \left(1 - e ^ {- (0. 0 1 + 2 (0. 0 3)) (1 0)}\right) = \frac {1 - e ^ {- 0 . 7}}{7} = 0. 0 7 1 9 1 6
$$

$$
\operatorname {V a r} (Z) = 0. 0 7 1 9 1 6 - 0. 0 8 2 4 2 0 ^ {2} = \boxed {0. 0 6 5 1 2 3}
$$

![img-1.jpeg](_assets/Lesson 14 - Insurance - Continuous—Moments—Part 1/p308-i0-img-1.jpeg)

Quiz 14-2 A whole life insurance pays a benefit of $10e^{0.05t}$ at the moment of death if death occurs at time $t$. You are given:

i) $\mu = 0.02$
ii) $\delta = 0.04$

Calculate the expected present value of the benefit.

A question can also have the benefit depend on the net single premium. You then solve for the net single premium.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 309 -->

EXERCISES FOR LESSON 14
287

EXAMPLE 14H ☑ A special whole life insurance on (x) pays a benefit of 1 plus a refund of the net single premium without interest at the moment of death. You are given:

i) $\mu_{x + t} = 0.01$ for $t > 0$
ii) $\delta = 0.03$

Calculate the net single premium.

SOLUTION: Let $\tilde{A}$ (with no subscript) be the net single premium.

$$
\begin{array}{l}
\tilde{A} = \tilde{A}_x (1 + \tilde{A}) \\
= \frac{\mu}{\mu + \delta} (1 + \tilde{A}) \\
= \frac{1 + \tilde{A}}{4} \\
\end{array}
$$

$$
\tilde{A} = \begin{array}{c} \boxed{1} \\ \boxed{3} \end{array}
$$

---

# Exercises

⚠️ Pre-2012 exams have lots of questions that can be easily solved using the formulas in this lesson. On the other hand, current exams rarely use these formulas. Among the SOA sample questions, only 4.15 uses these formulas. There is no need to do all the exercises. Just get comfortable with the concepts.

14.1. ☑ You are given:

i) The benefit of 1 on a ten-year endowment insurance is payable at the moment of death, or at the end of 10 years if (x) survives 10 years.
ii) $\mu_{x + t} = 0.01$ for $t > 0$
iii) $\delta = 0.06$

Calculate the expected present value.

14.2. ☑ The expected present value of an $n$-year term insurance paying 1 at the moment of death to $(x)$ is 0.05720.

You are given:

i) $\mu_{x + t} = 0.007, t > 0$
ii) $\delta = 0.05$

Determine $n$.

14.3. ☑ [150-F87:16] You are given:

i) $\tilde{A}_{1:\mathfrak{m}}^1 = 0.4275$
ii) $\delta = 0.055$
iii) $\mu_{x + t} = 0.045$ for all $t$

Calculate $\tilde{A}_{x:\mathfrak{m}}$.

(A) 0.4600
(B) 0.4775
(C) 0.4950
(D) 0.5245
(E) 0.5725

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 310 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.4. [SOA3-F03:2] For a whole life insurance of 1000 on $(x)$ with benefits payable at the moment of death:

i) The force of interest at time $t$, $\delta_t = \begin{cases} 0.04, &amp; 0 < t \leq 10 \\ 0.05, &amp; 10 < t \end{cases}$

ii) $\mu_{x + t} = \begin{cases} 0.06, &amp; 0 < t \leq 10 \\ 0.07, &amp; 10 < t \end{cases}$

Calculate the single net premium for this insurance.

(A) 379

(B) 411

(C) 444

(D) 519

(E) 594

14.5. A 3-year deferred insurance of 1 is payable at the moment of death. You are given that

$$
\mu_{x + t} = \begin{cases} 0.01 &amp; 0 \leq t \leq 2 \\ 0.02 &amp; t > 2 \end{cases}
$$

$$
\delta_t = \begin{cases} 0.05 &amp; 0 \leq t \leq 2 \\ 0.06 &amp; t > 2 \end{cases}
$$

Calculate the expected present value of this insurance.

14.6. [CAS4A-S93:16] (3 points) Dave wants to purchase a 5 year pure endowment with a net single premium. The amount of the endowment is $1,000. His insurance agent convinces him instead to use the same money to purchase a 5 year endowment insurance policy which pays at the moment of death or at the end of five years, whichever comes first. You are given that $\mu = 0.04$ and $\delta = 0.06$.

Calculate the benefit amount for this 5 year endowment.

(A) Less than $800
(B) At least $800, but less than $850
(C) At least $850, but less than $900
(D) At least $900, but less than $950
(E) At least $950

14.7. [CAS4A-F96:10] (2 points) Bryon, a nonactuary, estimates the net single premium for a continuous whole life policy with a benefit of $100,000 on (30) by calculating the present value of $100,000 paid at the expected time of death.

(30) is subject to a constant force of mortality $\mu_x = 0.05$, and the force of interest is $\delta = 0.08$.

Determine the absolute value of the error of Bryon's estimate.

(A) Less than $15,000
(B) At least $15,000, but less than $20,000
(C) At least $20,000, but less than $25,000
(D) At least $25,000, but less than $30,000
(E) At least $30,000

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 311 -->

EXERCISES FOR LESSON 14
289

14.8. [CAS4A-S97:21] (2 points) For some length of term, $n$, the expected value of an $n$-year term insurance with benefit payable at the moment of death equals the expected value of an $n$-year pure endowment.

The force of interest and the force of mortality are constant.

Determine $n$.

(A) $\frac{\ln\left(\frac{\mu}{2\mu + \delta}\right)}{\mu + \delta}$
(B) $\frac{\ln(2\mu + \delta) - \ln(\mu)}{\mu + \delta}$
(C) $\frac{\ln(\delta) - \ln(\mu)}{\mu + \delta}$
(D) $\frac{1}{\mu + 2\delta}$
(E) None of A, B, C, or D is correct

14.9. [CAS4A-F97:10] (2 points) The benefit under an $m$-year deferred whole life policy, with benefit payable at the moment of death, is twice that of a similar nondeferred whole life insurance. The expected present value for these insurances are equal.

You are given that $\mu = 0.08$ and $\delta = 0.06$.

Determine $m$.

(A) Less than 2
(B) At least 2, but less than 4
(C) At least 4, but less than 6
(D) At least 6, but less than 8
(E) At least 8

14.10. [CAS4A-F98:17] (2 points) Which of the following is an expression for the expected present value of a continuous whole life insurance, assuming a constant force of mortality $\mu$, and that the effective rate of interest is unknown, but is known to be constant and uniformly distributed over the interval [0, 0.10]?

(A) $\int_0^\infty \mu e^{-\mu t}e^{-t\ln (1.05)}\mathrm{d}t$
(B) $\frac{\mu}{\mu + \ln(1.05)}$
(C) $(0.10)\int_0^\infty \int_0^{0.10}(1 + i)^{-t}\mu e^{-\mu t}\mathrm{d}i\mathrm{d}t$
(D) $\int_0^{0.10}\int_0^\infty (1 + i)^{-t}\mu e^{-\mu t}\mathrm{d}t\mathrm{d}i$
(E) $(10\mu)\int_0^{0.10}\frac{\mathrm{d}i}{\mu + \ln(1 + i)}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 312 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.11. [CAS3-F03:7] Given:

i)  $i = 5\%$
ii) The force of mortality is constant.
iii)  $\hat{c}_x = 16.0$

Calculate  $20\left(\hat{A}_x\right)$

(A) Less than 0.050
(B) At least 0.050, but less than 0.075
(C) At least 0.075, but less than 0.100
(D) At least 0.100, but less than 0.125
(E) At least 0.125

14.12. You are given:

i)  $T_{x}$  is the random variable for future lifetime for  $(x)$ .
ii)  $\mu_{x + t} = 0.02, t > 0.$
iii)  $Z$  is the present value random variable for an insurance on  $(x)$ .
iv)  $Z = \left\{ \begin{array}{ll}\left(\frac{1}{1.04}\right)^{T_x} &amp; T_x <   30\\ 0.5 &amp; T_x\geq 30 \end{array} \right.$

Calculate the expected value of  $Z$ .

14.13.  $T_{x}$  is the future lifetime random variable for  $(x)$ .

An insurance pays 1000 at the moment of death if the integral part of  $T_{x}$  is odd. Otherwise no benefit is paid.

You are given:

i)  $\mu_{x} = 0.04$  for all  $x$ .
ii)  $\delta = 0.02$

Calculate the expected present value of the insurance.

14.14. A deferred endowment insurance provides the following benefits:

i) A payment of 1 at the moment of death if death occurs between time  $t = 5$  and time  $t = 12$ .
ii) A payment of 2 if the insured survives 12 years.

No benefit is paid if death occurs before time  $t = 5$ .

You are given:

i)  $\mu_{x + t} = \left\{ \begin{array}{ll}0.05 &amp; t\leq 8\\ 0.10 &amp; t > 8 \end{array} \right.$
ii)  $\delta = 0.10$

Calculate the expected present value of this endowment.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 313 -->

EXERCISES FOR LESSON 14
291

14.15. You are given:

i) $\tilde{A}_{40:551}^{1} = 0.368$
ii) $35p_{40} = 0.85$
iii) $q_{75} = 0.01$
iv) $\delta = 0.04$
v) The force of mortality between integral ages is constant.

Calculate $\tilde{A}_{40:561}^{1}$.

14.16. [CAS4A-S97:18] (2 points) A continuous whole life insurance is issued to a life age 30. This insurance pays an increasing benefit, starting at 1 at time of issue, increasing continuously at a rate of $10\%$ per annum for the first 10 years, and increasing $5\%$ per annum thereafter. You are given:

i) $\mu = 0.05$
ii) $\delta = 0.06$

Determine the net single premium for this insurance.

(A) Less than 1.25
(B) At least 1.25, but less than 1.75
(C) At least 1.75, but less than 2.25
(D) At least 2.25, but less than 2.75
(E) At least 2.75

14.17. [1999 C3 Sample:11] A special insurance program is designed to pay a benefit in the event a product fails. You are given:

i) Benefits are payable at the moment of failure.

ii) $b_{t} = \begin{cases} 300, &amp; 0 \leq t < 25 \\ 100, &amp; t \geq 25 \end{cases}$
iii) $\mu_t = 0.04, t \geq 0$
iv) $\delta_{t} = \begin{cases} 0.02, &amp; 0 \leq t < 25 \\ 0.03, &amp; t \geq 25 \end{cases}$

Calculate the expected present value of this special insurance.

(A) 165
(B) 168
(C) 171
(D) 210
(E) 213

14.18. [150-S98:18] For a special whole life insurance on (0), you are given:

i) Benefits are payable at the moment of death.

ii) $b_{t} = \begin{cases} 200 &amp; 0 \leq t < 65 \\ 100 &amp; t \geq 65 \end{cases}$
iii) $\mu_t = 0.03, t \geq 0$
iv) $\delta_{t} = \begin{cases} 0.01, &amp; 0 \leq t < 65 \\ 0.02, &amp; t \geq 65 \end{cases}$

Calculate the expected present value of this insurance.

(A) 140
(B) 141
(C) 142
(D) 143
(E) 144

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 314 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.19. [150-S87:15] For a continuous whole life insurance $(Z = v^{T}, T \geq 0)$, $\mathbf{E}[Z] = 0.25$.

Assume the forces of mortality and interest are each constant.

Calculate $\operatorname{Var}(Z)$.

(A) 0.04

(B) 0.08

(C) 0.11

(D) 0.12

(E) 0.19

14.20. [150-S90:5] $Z$ is the present-value random variable for a whole life insurance of 1 payable at the moment of death of $(x)$.

You are given:

i) $\mu_{x + t} = 0.05$ for $t\geq 0$
ii) $\delta = 0.10$

Which of the following are true?

I. $\frac{\mathrm{d}}{\mathrm{d}x}\hat{A}_x = 0$
II. $\mathbf{E}[Z] = 1 / 3$
III. $\operatorname{Var}(Z) = 1 / 5$

(A) I and II only

(B) I and III only

(C) II and III only

(D) I, II and III

(E) The correct answer is not given by (A), (B), (C), or (D).

14.21. [150-S91:3] $Z$ is the present-value random variable for a whole life insurance of $b$ payable at the moment of death of $(x)$.

You are given:

i) $\mu_{x + t} = 0.01\quad t\geq 0$
ii) $\delta = 0.05$
iii) The net single premium for this insurance is equal to $\operatorname{Var}(Z)$.

Calculate $b$.

(A) 1.36

(B) 1.68

(C) 2.00

(D) 2.32

(E) 2.64

14.22. [CAS4-S88:18] (2 points) A five-year deferred whole life insurance policy pays 10,000 at the moment of death for a person age 30. You are given:

i) The force of mortality is constant, $\mu = 0.05$
ii) $\delta = 0.10$

Calculate the standard deviation of the present value of the benefit payment.

(A) Less than 1820
(B) At least 1820, but less than 1840
(C) At least 1840, but less than 1860
(D) At least 1860, but less than 1880
(E) At least 1880

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 315 -->

EXERCISES FOR LESSON 14
293

14.23. [CAS4A-S97:11] (1 point) A whole life insurance pays a benefit of 10 at the moment of death. $\delta = 0.05$ and $\mu_{x} = 0.04$ for all $x$.

Determine the variance of the present value for this insurance.

(A) Less than 2.0
(B) At least 2.0, but less than 4.0
(C) At least 4.0, but less than 6.0
(D) At least 6.0, but less than 8.0
(E) At least 8.0

14.24. [CAS3-F04:2] For a 5-year deferred whole life insurance of 1, payable at the moment of death of $(x)$, you are given:

- $Z$ is the present value random variable of this insurance.
- $\delta = 0.10$
- $\mu = 0.04$

Calculate $\operatorname{Var}(Z)$.

(A) Less than 0.035
(B) At least 0.035, but less than 0.045
(C) At least 0.045, but less than 0.055
(D) At least 0.055, but less than 0.065
(E) At least 0.065

14.25. [150-F87:26] $Z$ is the present value random variable for a special continuous whole life insurance issued to $(x)$. You are given for all $t$:

i) $\mu_{x + t} = 0.01$
ii) $\delta_t = 0.06$
iii) $b_{t} = e^{0.05t}$

Calculate $\operatorname{Var}(Z)$.

(A) 0.033
(B) 0.037
(C) 0.057
(D) 0.065
(E) 0.083

14.26. [150-F96:11] For a special whole life insurance on $(x)$, you are given:

i) $\mu_{x + t} = \mu, t \geq 0$
ii) $\delta_t = \mu, t \geq 0$
iii) The death benefit, payable at the moment of death, is 1 for the first 10 years and 0.5 thereafter.
iv) The net single premium is 0.3324.
v) $Z$ is the present-value random variable at issue of the death benefit.

Calculate $\operatorname{Var}(Z)$.

(A) Less than 0.07
(B) At least 0.07, but less than 0.08
(C) At least 0.08, but less than 0.09
(D) At least 0.09, but less than 0.10
(E) At least 0.10

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 316 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.27. [CAS4A-S94:17] (2 points) A life insurance policy has a death benefit of 20 payable at the moment of death. $Z$ is the present value at policy issue of the benefit payments. You are given:

$$
\mu_{x} = 0.06 \text{ for } x \geq 0
$$

$$
\delta = 0.12
$$

Determine $\operatorname{Var}(Z)$ for this whole life insurance policy.

(A) Less than 22.5
(B) At least 22.5, but less than 27.5
(C) At least 27.5, but less than 32.5
(D) At least 32.5, but less than 37.5
(E) At least 37.5

14.28. [SOA3-F04:1] For a special whole life insurance on $(x)$, payable at the moment of death:

i) $\mu_{x + t} = 0.05, t > 0$
ii) $\delta = 0.08$
iii) The death benefit at time $t$ is $b_{t} = e^{0.06t}, t > 0$.
iv) $Z$ is the present value random variable for this insurance at issue.

Calculate $\operatorname{Var}(Z)$.

(A) 0.038
(B) 0.041
(C) 0.043
(D) 0.045
(E) 0.048

14.29. [CAS4A-S92:12] (3 points) $Z$ is the present value random variable for a whole life insurance with variable death benefit $b_{t}$ payable at the moment of death. For $t > 0$, you are given:

i) $\mu_{x + t} = 0.03$
ii) $\delta_t = 0.05$
iii) $b_{t} = e^{0.04t}$

Determine $\operatorname{Var}(Z)$.

(A) Less than 0.03
(B) At least 0.03, but less than 0.04
(C) At least 0.04, but less than 0.05
(D) At least 0.05, but less than 0.06
(E) At least 0.06

14.30. A special insurance pays a death benefit of 1 plus the net single premium with no interest at the moment of death. You are given that $\mu_{x + t} = 0.04$ for all $t$ and $\delta = 0.03$.

Calculate the variance of the present value of this insurance.

14.31. [150-S88:30, 150-81-94:17] A continuous whole life insurance provides a death benefit of 1 plus a return of the net single premium with interest at $\delta = 0.04$.

The net single premium for this insurance is calculated using $\mu = 0.04$ and force of interest $2\delta$.

Calculate the net single premium.

(A) $1/4$
(B) $1/2$
(C) $2/3$
(D) $3/4$
(E) 1

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 317 -->

EXERCISES FOR LESSON 14
295

14.32. [150-S91:30] A whole life insurance provides a death benefit at the moment of death equal to 1 plus a return of the net single premium with interest at $\delta = 0.08$.

The net single premium for this insurance is calculated using $\mu = 0.04$ and force of interest $2\delta$.

Calculate the net single premium.

(A) 0.25
(B) 0.30
(C) 0.36
(D) 0.42
(E) 0.48

14.33. A whole life insurance provides a death benefit at the moment of death equal to 1. If death occurs after 20 years, an additional death benefit equal to the net single premium accumulated at a continuously compounded rate of 0.04 is paid at the moment of death.

You are given:

i) The net single premium of the insurance is calculated at $\delta = 0.06$.
ii) $\mu = 0.02$

Calculate the net single premium.

14.34. [CAS4A-S99:16] (2 points) Your chief actuary is concerned about the skewness of your book of business.

You are given:

i) The forces of mortality and interest are constant.
ii) $\tilde{A}_{20} = 0.25$

Compute the third moment around the origin of the present value random variable for a whole life policy issued to (50).

(A) Less than 0.04
(B) At least 0.04, but less than 0.08
(C) At least 0.08, but less than 0.12
(D) At least 0.12, but less than 0.16
(E) At least 0.16

14.35. [M-S05:7] $Z$ is the present-value random variable for a whole-life insurance of $b$ payable at the moment of death of $(x)$.

You are given:

i) $\delta = 0.04$
ii) $\mu_{x + t} = 0.02, t \geq 0$
iii) The net single premium for this insurance is equal to $\operatorname{Var}(Z)$.

Calculate $b$.

(A) 2.75
(B) 3.00
(C) 3.25
(D) 3.50
(E) 3.75

14.36. [M-F05:1] For a special whole life insurance on $(x)$, you are given:

i) $Z$ is the present value random variable for this insurance.
ii) Death benefits are paid at the moment of death.
iii) $\mu_{x + t} = 0.02, t \geq 0$
iv) $\delta = 0.08$
v) The death benefit at time $t$ is $b_{t} = e^{0.03t}, t \geq 0$

Calculate $\operatorname{Var}(Z)$.

(A) 0.075
(B) 0.080
(C) 0.085
(D) 0.090
(E) 0.095

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 318 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.37. [M-F06:12] For a whole life insurance of 1 on $(x)$ with benefits payable at the moment of death, you are given:

i) $\delta_t$, the force of interest at time $t$ is $\delta_t = \begin{cases} 0.02, &amp; t < 12 \\ 0.03, &amp; t \geq 12 \end{cases}$

ii) $\mu_{x + t} = \begin{cases} 0.04, &amp; t < 5 \\ 0.05, &amp; t \geq 5 \end{cases}$

Calculate the actuarial present value of this insurance.

(A) 0.59

(B) 0.61

(C) 0.64

(D) 0.66

(E) 0.68

Multiple choice sample questions: 4.4, 4.15

# Solutions

14.1. Using formula (14.7),

$$
\begin{array}{l}
\bar{A}_x: \overline{101} = \frac{\mu}{\mu + \delta} \left(1 - e^{-10(\mu + \delta)}\right) + e^{-10(\mu + \delta)} \\
= \left(\frac{1}{7}\right) \left(1 - e^{-0.7}\right) + e^{-0.7} \\
= 0.071916 + 0.496585 = \boxed{0.5685}
\end{array}
$$

14.2. Using formula (14.5),

$$
\begin{array}{l}
0.05720 = \frac{\mu}{\mu + \delta} \left(1 - e^{-n(\mu + \delta)}\right) \\
= \frac{0.007}{0.057} \left(1 - e^{-0.057n}\right)
\end{array}
$$

Solving for $n$,

$$
\begin{array}{l}
0.465771 = 1 - e^{-0.057n} \\
0.534229 = e^{-0.057n} \\
n = -\frac{\ln 0.534229}{0.057} = \boxed{11}
\end{array}
$$

14.3. The difference between $\bar{A}_x:\mathfrak{m}$ and $\bar{A}_{x:\mathfrak{m}}^1$ is an $n$-year pure endowment, or $e^{-0.1n}$. We have to back out $e^{-0.1n}$. For constant force of mortality, by equation (14.5),

$$
\bar{A}_{x:\mathfrak{m}}^1 = \bar{A}_x (1 - {}_nE_x)
$$

Therefore,

$$
\begin{array}{l}
0.4275 = \frac{0.045}{0.045 + 0.055} \left(1 - e^{-(0.045 + 0.055)n}\right) \\
\frac{0.4275}{0.45} = 1 - e^{-0.1n} \\
0.95 = 1 - e^{-0.1n} \\
0.05 = e^{-0.1n} = A_x: \frac{1}{m} \\
\bar{A}_x:\mathfrak{m} = \bar{A}_{x:\mathfrak{m}}^1 + A_x: \frac{1}{m} \\
= 0.4275 + 0.05 = \boxed{0.4775} \quad (\mathbf{B})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 319 -->

EXERCISE SOLUTIONS FOR LESSON 14
297

14.4. The key to computing the expected present value is to split the insurance into a 10-year term insurance that uses the first set of interest and mortality forces, and a 10-year deferred insurance, which is the product of a pure endowment that uses the first set of interest and mortality rates and a whole life insurance entirely after 10 years that uses the second set of interest and mortality rates.

Let $\mu^{(1)}$ and $\delta^{(1)}$ be the rates for the first ten years and $\mu^{(2)}$ and $\delta^{(2)}$ be the rates after 10 years. The single net premium for an insurance with a benefit of 1 is,

$$
\begin{array}{l}
\bar{A}_x = \bar{A}_{\frac{1}{2};\overline{101}} + {}_{10}E_x \bar{A}_{x+10} \\
= \frac{\mu^{(1)}}{\mu^{(1)} + \delta^{(1)}} \left(1 - {}_{10}E_x\right) + {}_{10}E_x \frac{\mu^{(2)}}{\mu^{(2)} + \delta^{(2)}}
\end{array}
$$

where the pure endowment is computed using $\mu^{(1)}$ and $\delta^{(1)}$. The pure endowment's expected present value is ${}_{10}E_x = e^{-10(0.04 + 0.06)} = e^{-1}$.

$$
\begin{array}{l}
\bar{A}_x = \frac{0.06}{0.06 + 0.04} \left(1 - e^{-1}\right) + e^{-1} \frac{0.07}{0.07 + 0.05} \\
= 0.6(1 - 0.367879) + (0.367879) \left(\frac{7}{12}\right) \\
= 0.379272 + 0.214596 = 0.593868
\end{array}
$$

Therefore, the net single premium for a benefit of 1000 is $1000(0.593868) = \boxed{593.868}$. (E)

14.5. Forces of interest and mortality are constant for $\bar{A}_{x+3}$, so $\bar{A}_{x+3} = 0.02 / (0.02 + 0.06) = 0.25$. However, the 3-year pure endowment uses mixed rates of mortality and interest.

$$
\begin{array}{l}
{}_{3j}\bar{A}_x = {}_3E_x \bar{A}_{x+3} = 0.25{}_3E_x \\
{}_3E_x = e^{-2(0.01 + 0.05) - (0.02 + 0.06)} = e^{-0.2} \\
{}_{3j}\bar{A}_x = 0.25e^{-0.2} = \boxed{0.204683}
\end{array}
$$

14.6. $A_{x;51} = e^{-5(0.04 + 0.06)} = 0.606531$, whereas $A_{x;51} = \frac{0.04}{0.1}(1 - e^{-0.5}) + e^{-0.5} = 0.763918$, so the benefit amount for endowment insurance is $1000(0.606531 / 0.763918) = \boxed{793.97}$. (A)

14.7. The expected value of an exponential distribution is the reciprocal of the force, or $1 / 0.05 = 20$. The value of $100,000$ paid in 20 years is $100,000e^{-20(0.08)} = 100,000e^{-1.6} = 20,190$. The true value of $100,000\bar{A}_{30}$ is $100,000\left(\frac{0.05}{0.05 + 0.08}\right) = 38,462$. The error is $\boxed{\mathbf{S}18,272}$. (B)

14.8. The $n$-year term insurance has expected value

$$
\bar{A}_{\frac{1}{n};91}^1 = A_x \left(1 - e^{-n(\mu + \delta)}\right) = \frac{\mu}{\mu + \delta} \left(1 - e^{-n(\mu + \delta)}\right)
$$

whereas the pure endowment has expected value $e^{-(\mu + \delta)n}$. Setting them equal

$$
\begin{array}{l}
\frac{\mu}{\mu + \delta} \left(1 - e^{-(\mu + \delta)n}\right) = e^{-(\mu + \delta)n} \\
e^{-(\mu + \delta)n} \left(1 + \frac{\mu}{\mu + \delta}\right) = \frac{\mu}{\mu + \delta} \\
e^{-(\mu + \delta)n} = \frac{\mu}{2\mu + \delta} \\
-(\mu + \delta)n = \ln \mu - \ln(2\mu + \delta) \\
n = \frac{\ln(2\mu + \delta) - \ln \mu}{\mu + \delta} \quad \text{(B)}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 320 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.9. Let the benefit under the deferred whole life policy be $b_{d}$ and the benefit under the nondeferred policy $b_{n}$. Then $b_{d} = 2b_{n}$ and $b_{d\ m|\tilde{A}_{x}} = b_{n}\ \tilde{A}_{x}$. It follows that $m|\tilde{A}_{x} = 0.5\tilde{A}_{x}$.

$$
m | \tilde {A} _ {x} = 0. 5 \tilde {A} _ {x}
$$

$$
e ^ {- (\mu + \delta) m} \tilde {A} _ {x} = 0. 5 \tilde {A} _ {x}
$$

$$
e ^ {- (\mu + \delta) m} = 0. 5
$$

$$
e ^ {- 0. 1 4 m} = \frac {1}{2}
$$

$$
m = \frac {\ln 2}{0 . 1 4} = \boxed {4. 9 5 1 1} \quad \left(\mathbf {C}\right)
$$

14.10. For a fixed $i$, the expected present value of a whole life insurance is

$$
\frac {\mu}{\mu + \delta} = \frac {\mu}{\mu + \ln (1 + i)}
$$

The uniform distribution on $[0, 0.10]$ has density 10. Integrating the expected present value over this uniform distribution,

$$
1 0 \int_ {0} ^ {0. 1 0} \frac {\mu \mathrm {d} i}{\mu + \ln (1 + i)} = 1 0 \mu \int_ {0} ^ {0. 1 0} \frac {\mathrm {d} i}{\mu + \ln (1 + i)} \quad (\mathbf {E})
$$

14.11. The mean of an exponential distribution is the reciprocal of the force, as explained on page 153. Here mean survival time is 16, so the force of mortality is $1/16$. The force of interest $\delta = \ln(1 + i) = \ln 1.05$. Under constant force of mortality, $\tilde{A}_{x+20} = \tilde{A}_x$. Thus we have:

$$
\begin{array}{l}
2 0 | \tilde {A} _ {x} = 2 0 E _ {x} \tilde {A} _ {x} \\
= e ^ {- (\ln 1. 0 5 + 1 / 1 6) (2 0)} \left(\frac {(1 / 1 6)}{(1 / 1 6) + \ln 1 . 0 5}\right) \\
= e ^ {- 2 0 (0. 0 6 2 5 + 0. 0 4 8 7 9)} \left(\frac {0 . 0 6 2 5}{0 . 0 6 2 5 + 0 . 0 4 8 7 9}\right) \\
= (0. 1 0 8 0) (0. 5 6 1 6) = \boxed {0. 0 6 0 6 5} \quad (\mathbf {B}) \\
\end{array}
$$

14.12. The 30-year term insurance has $\delta = \ln (1 + i) = \ln 1.04$, so its expected present value is

$$
\frac {0 . 0 2}{0 . 0 2 + \ln 1 . 0 4} (1 - e ^ {- 3 0 (0. 0 2 + \ln 1. 0 4)}) = 0. 2 8 0 5 7 5
$$

The pure endowment paid when $T \geq 30$ has present value 0.5 if paid and expected present value $0.5e^{-30(0.02)} = 0.274406$. The total expected value of $Z$ is $\mathbf{E}[Z] = 0.280575 + 0.274406 = \boxed{0.55498}$.

14.13. The expected present value of an insurance of 1 paid for death in $(k, k + 1]$ is the difference of a $k$-year and a $k + 1$-year deferred insurance, or

$$
\left(k E _ {x} - k + 1 E _ {x}\right) \tilde {A} _ {x} = \left(e ^ {- (0. 0 4 + 0. 0 2) k} - e ^ {- (0. 0 4 + 0. 0 2) (k + 1)}\right) \left(\frac {0 . 0 4}{0 . 0 4 + 0 . 0 2}\right) = \frac {2 e ^ {- 0 . 0 6 k}}{3} \left(1 - e ^ {- 0. 0 6}\right)
$$

Let $\tilde{A}$ be the expected present value of the insurance. Sum up the above expression over odd values of $k$. It is a geometric series.

$$
\begin{array}{l}
\tilde {A} = 1 0 0 0 \left(\frac {2 (1 - e ^ {- 0 . 0 6})}{3}\right) \sum_ {k = 0} ^ {\infty} e ^ {- 0. 0 6 (2 k + 1)} \\
= 3 8. 8 2 3 6 \left(\frac {e ^ {- 0 . 0 6}}{1 - e ^ {- 0 . 1 2}}\right) \\
= 3 8. 8 2 3 6 (8. 3 2 8 3 3 5) = \boxed {3 2 3. 3 3} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 321 -->

EXERCISE SOLUTIONS FOR LESSON 14
299

Another way to do this² is to note that, under constant force of mortality, an insurance paying for death in odd years is a one-year deferred insurance paying in even years, and the sum of those two insurances is a standard whole life insurance. We are calculating the EPV of an insurance paying in even years. So

$$
\begin{array}{l}
\frac{\bar{A}}{E_x} + \bar{A} = 1000\bar{A}_x \\
\bar{A} \left(1 + \frac{1 + i}{p_x}\right) = 1000 \left(\frac{\mu}{\mu + \delta}\right) \\
\bar{A} \left(1 + e^{\mu + \delta}\right) = 1000 \left(\frac{0.04}{0.04 + 0.02}\right) \\
\bar{A} = 1000 \left(\frac{2/3}{1 + e^{0.06}}\right) = \boxed{323.33}
\end{array}
$$

14.14. We will calculate the expected present value of the endowment in three pieces:

(1) the benefit for times 5–8,
(2) the benefit for times 8–12, and
(3) the pure endowment benefit.

The expected present value of the first benefit is:

$$
\int_{5}^{8} e^{(-0.05 - 0.10)t} 0.05 \, \mathrm{d}t = \frac{0.05}{0.15} \left(e^{-0.75} - e^{-1.2}\right) = 0.05706
$$

Because of the changing mortality, it is awkward to use shortcuts for the first benefit.

The second benefit is a deferred term policy, or the difference between an 8-year deferred whole life insurance and a 12-year deferred whole life insurance. Keep in mind that $_{8}E_{x}$ must be computed using $\mu_{x + t} = 0.05$, while $_{12}E_{x} = _{8}E_{x4}E_{x + 8}$, with each pure endowment using a different $\mu$. Since the force of mortality is constant for $t \geq 8$, $\bar{A}_{x + t}$ is constant for $t \geq 8$.

$$
\begin{array}{l}
_{8}E_{x} \bar{A}_{x + 8} - {}_{12}E_{x} \bar{A}_{x + 12} = {}_{8}E_{x} \left(1 - {}_{4}E_{x + 8}\right) \bar{A}_{x + 8} \\
= e^{-8(0.05 + 0.10)} \left(1 - e^{-4(0.10 + 0.10)}\right) \left(\frac{0.10}{0.10 + 0.10}\right) \\
= e^{-1.2} \left(1 - e^{-0.8}\right) (0.5) = 0.08293
\end{array}
$$

The expected present value of the third benefit is

$$
2_{8}E_{x4}E_{x + 8} = 2e^{-8(0.15) - 4(0.20)} = 2e^{-2} = 0.27067
$$

The net single premium is $0.05706 + 0.08293 + 0.27067 = \boxed{0.41066}$

14.15. Decompose the 36-year insurance into 35 years and the $36^{\text{th}}$ year.

$$
\bar{A}_{40:351}^{1} = \bar{A}_{40:351}^{1} + {}_{35}E_{40} \bar{A}_{75:11}^{1}
$$

Due to constant force of mortality between integral ages, $\mu_{75 + s} = -\ln p_{75} = -\ln 0.99$ for $0 < s < 1$. Therefore

$$
\begin{array}{l}
_{35}E_{40} = 0.85e^{-0.04(35)} = 0.209607 \\
\bar{A}_{75:11}^{1} = \frac{(-\ln 0.99)(1 - e^{-0.04 + \ln 0.99})}{0.04 - \ln 0.99} = 0.00980297
\end{array}
$$

So the expected present value of the 36-year insurance is $0.368 + 0.209607(0.00980297) = \boxed{0.370055}$.

2Shown to me by Mario Mendiola

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 322 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

14.16. Let $A$ be the net single premium. The continuous rate of increase offsets the interest. It is unclear from the question whether the rate of increase of the benefits is at an annual effective rate or at a continuous rate. If it is at a continuous rate, we have $\delta = 0.06 - 0.1 = -0.04$ in the first 10 years and $\delta = 0.06 - 0.05 = 0.01$ thereafter. Then

$$
\bar{A} = \frac{0.05}{0.05 - 0.04}(1 - e^{-0.01(10)}) + e^{-0.01(10)} \frac{0.05}{0.05 + 0.01} = \boxed{1.2298} \quad \text{(A)}
$$

If the increase is at an annual effective rate, then we have $\delta = 0.06 - \ln 1.1 = -0.03531$ in the first 10 years and $\delta = 0.06 - \ln 1.05 = 0.01121$ thereafter. Then

$$
\bar{A} = \frac{0.05}{0.05 - 0.03531}(1 - e^{-10(0.05 - 0.03531)}) + e^{-10(0.05 + 0.01121)} \frac{0.05}{0.05 + 0.01121} = \boxed{1.1703} \quad \text{(A)}
$$

14.17. Let $A$ be the expected present value of the insurance.

$$
\begin{aligned}
A &amp;= 300 \bar{A}_{\frac{1}{2.251}} + 100_{25} E_x \bar{A}_{x+25} \\
&amp;= 300 \left(\frac{0.04}{0.04 + 0.02}\right) \left(1 - e^{-25(0.04 + 0.02)}\right) + 100 e^{-25(0.04 + 0.02)} \left(\frac{0.04}{0.04 + 0.03}\right) \\
&amp;= 300 \left(\frac{2}{3}\right) (1 - 0.223130) + 100 (0.223130) \left(\frac{4}{7}\right) \\
&amp;= 155.374 + 12.750 = \boxed{168.124} \quad \text{(B)}
\end{aligned}
$$

14.18. Let $A$ be the expected present value of the insurance.

$$
\begin{aligned}
A &amp;= 200 \bar{A}_{0.651}^1 + 100_{65} E_0 \bar{A}_{65} \\
&amp;= 200 \frac{0.03}{0.03 + 0.01} \left(1 - e^{-(0.01 + 0.03)(65)}\right) + 100 e^{-(0.01 + 0.03)(65)} \left(\frac{0.03}{0.03 + 0.02}\right) \\
&amp;= 150 (1 - 0.074274) + 60 (0.074274) \\
&amp;= 138.859 + 4.456 = \boxed{143.315} \quad \text{(D)}
\end{aligned}
$$

14.19. Since $\mathbf{E}[Z] = \mu / (\mu + \delta) = 0.25$, it follows that $\delta = 3\mu$. Then

$$
\mathbf{E}[Z^2] = \frac{\mu}{\mu + 2\delta} = \frac{1}{7}
$$

$$
\operatorname{Var}(Z) = \frac{1}{7} - \left(\frac{1}{4}\right)^2 = \boxed{0.0804} \quad \text{(B)}
$$

14.20. I is true because $\mu$ and $\delta$ do not vary with $x$, so $\bar{A}_x$ does not vary with $x$. For constant force of mortality we know that

$$
\mathbf{E}[Z] = \frac{\mu}{\mu + \delta} = \frac{1}{3}
$$

and

$$
\operatorname{Var}(Z) = \frac{\mu}{\mu + 2\delta} - \mathbf{E}[Z]^2 = \frac{1}{5} - \left(\frac{1}{3}\right)^2
$$

so II is true and III is false. (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 323 -->

EXERCISE SOLUTIONS FOR LESSON 14
301

14.21. For one unit, $\mathbf{E}[Z] = \frac{\mu}{\mu + \delta} = \frac{1}{6}$ and

$$
\operatorname{Var}(Z) = \frac{\mu}{\mu + 2\delta} - \mathbf{E}[Z]^2 = \frac{1}{11} - \left(\frac{1}{6}\right)^2 = \frac{25}{396}
$$

so we need $b$ such that

$$
\frac{b}{6} = \frac{25b^2}{396}
$$

$$
b = \frac{396}{(6)(25)} = \boxed{2.64} \quad (\mathbf{E})
$$

14.22. The mean for one unit is

$$
{}_5E_{30} \tilde{A}_{35} = e^{-0.15(5)} \left(\frac{0.05}{0.15}\right) = \frac{e^{-0.75}}{3} = 0.157456
$$

and the second moment for one unit is (As usual, pre-superscript 2 both on $E$ and on $\tilde{A}$ means double the force of interest.)

$$
{}_5^2 E_{30}^2 \tilde{A}_{35} = e^{-0.25(5)} \left(\frac{0.05}{0.25}\right) = \frac{e^{-1.25}}{5} = 0.057301
$$

so the variance for 10,000 is

$$
10,000^2 (0.057301 - 0.157456^2) = 3,250,900
$$

and the standard deviation is the square root of the variance, or $\boxed{1803}$. (A)

14.23. The variance for one unit is

$$
\frac{\mu}{\mu + 2\delta} - \left(\frac{\mu}{\mu + \delta}\right)^2 = \frac{0.04}{0.04 + 2(0.05)} - \left(\frac{0.04}{0.04 + 0.05}\right)^2 = 0.08818
$$

So the variance of 10 units is $100(0.08818) = \boxed{8.818}$. (E)

14.24. We have

$$
\mathbf{E}[Z] = {}_5E_x \tilde{A}_x = \frac{0.04}{0.04 + 0.10} e^{-5(0.04 + 0.10)} = \frac{2}{7} (0.496585) = 0.141882
$$

$$
\mathbf{E}[Z^2] = {}_5^2 E_x^2 \tilde{A}_x = \frac{0.04}{0.04 + 0.20} e^{-5(0.04 + 0.20)} = \frac{1}{6} e^{-1.2} = \frac{0.301194}{6} = 0.050199
$$

$$
\operatorname{Var}(Z) = 0.050199 - 0.141882^2 = \boxed{0.030068} \quad (\mathbf{A})
$$

14.25. The increase in benefit rate can be treated as negative interest, so effectively the net force of interest is $0.06 - 0.05 = 0.01$. We can use the usual formulas with $\delta = 0.01$.

$$
\operatorname{Var}(Z) = \frac{0.01}{0.01 + 2(0.01)} - \left(\frac{0.01}{0.01 + 0.01}\right)^2 = \frac{1}{3} - \left(\frac{1}{2}\right)^2 = \frac{1}{12} = \boxed{0.08333} \quad (\mathbf{E})
$$

14.26. An unusual SOA question in that it uses ranges for answer choices, something more typical for the CAS. The second moment is

$$
\mathbf{E}[Z^2] = {}^2 \tilde{A}_{\frac{1}{2}, \overline{101}} + 0.5^2 \frac{2}{10} E_x^2 \tilde{A}_x
$$

Note that the 0.5 benefit is squared when calculating the second moment.

$$
= \frac{\mu}{\mu + 2\mu} \left(1 - e^{-10(\mu + 2\mu)}\right) + (0.5^2) e^{-10(\mu + 2\mu)} \left(\frac{\mu}{\mu + 2\mu}\right)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 324 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

$$
= \frac{1}{3} \left(1 - e^{-30\mu}\right) + \frac{1}{12} e^{-30\mu} = \frac{1}{3} - \frac{1}{4} e^{-30\mu}
$$

Thus we must back out $e^{-30\mu}$ from the given information. The expected value is

$$
\begin{aligned}
0.3324 = \mathbf{E}[Z] &amp;= \int_{0}^{10} e^{(-\mu - \mu)t} \mu \, dt + \int_{10}^{\infty} (0.5) e^{(-\mu - \mu)t} \mu \, dt \\
&amp;= \frac{1}{2} (1 - e^{-20\mu}) + \frac{1}{4} e^{-20\mu} = \frac{1}{2} - \frac{1}{4} e^{-20\mu} \\
e^{-20\mu} &amp;= 4(0.5 - 0.3324) = 0.6704
\end{aligned}
$$

It is unnecessary to back out $\mu$ itself (although it was arranged that it come out even), since we can calculate directly $e^{-30\mu} = (e^{-20\mu})^{1.5} = 0.6704^{1.5} = 0.548910$. Therefore

$$
\mathbf{E}[Z^2] = \frac{1}{3} - \frac{1}{4} (0.548910) = 0.196106
$$

$$
\operatorname{Var}(Z) = 0.196106 - 0.3324^2 = \boxed{0.0856161} \quad \text{(C)}
$$

14.27. For one unit, the variance is

$$
\frac{0.06}{0.06 + 2(0.12)} - \left(\frac{0.06}{0.06 + 0.12}\right)^2 = \frac{4}{45}
$$

so for 20 units it is $20^2 \left(\frac{4}{45}\right) = \boxed{35\frac{3}{9}}$. (D)

14.28. Taking the death benefit rate of increase into account, the net force of interest is $0.08 - 0.06 = 0.02$.

$$
\mathbf{E}[Z] = \frac{0.05}{0.05 + 0.02} = \frac{5}{7}
$$

$$
\mathbf{E}[Z^2] = \frac{0.05}{0.05 + 2(0.02)} = \frac{5}{9}
$$

$$
\operatorname{Var}(Z) = \frac{5}{9} - \left(\frac{5}{7}\right)^2 = \boxed{0.04535} \quad \text{(D)}
$$

14.29. The net force of interest after netting the rate of benefit increase is $0.05 - 0.04 = 0.01$. The variance is then

$$
\operatorname{Var}(Z) = \frac{0.03}{0.03 + 2(0.01)} - \left(\frac{0.03}{0.03 + 0.01}\right)^2 = \boxed{0.0375} \quad \text{(B)}
$$

14.30. Let $A$ be the net single premium. Then

$$
\begin{aligned}
A &amp;= (1 + A) \left(\frac{\mu}{\mu + \delta}\right) \\
&amp;= (1 + A) \left(\frac{4}{7}\right) \\
\frac{3}{7} A &amp;= \frac{4}{7} \\
A &amp;= \frac{4}{3}
\end{aligned}
$$

This means that the amount insured is $1 + A = \frac{7}{3}$. The variance is then $\left(\frac{7}{3}\right)^2$ times the variance for one unit of insurance, or

$$
\left(\frac{7}{3}\right)^2 \left(\left(\frac{0.04}{0.04 + 2(0.03)}\right) - \left(\frac{0.04}{0.04 + 0.03}\right)^2\right) = \left(\frac{7}{3}\right)^2 \left(\frac{4}{10} - \left(\frac{4}{7}\right)^2\right) = \boxed{0.4}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 325 -->

EXERCISE SOLUTIONS FOR LESSON 14
303

14.31. Let $A$ be the net single premium. Then

$$
\begin{array}{l}
A = \int_{0}^{\infty} (1 + Ae^{0.04t}) e^{-0.12t} (0.04) \, dt \\
= \frac{0.04}{0.12} + \frac{0.04}{0.08} A \\
\end{array}
$$

$$
\begin{array}{l}
A = \frac{1}{3} + \frac{1}{2} A \\
A = \boxed{\frac{2}{3}} \quad \text{(C)}
\end{array}
$$

You can also write down the second displayed line without integrating. The expected present value of an insurance of 1 is $\mu / (\mu + 0.08) = 0.04 / 0.12$. For the insurance of $Ae^{0.04t}$, subtract 0.04 from $\delta$ to get the net interest rate, and then its expected present value is $A(0.04 / (0.04 + 0.04))$.

14.32. Let $A$ be the net single premium. Since discounting is at $2\delta = 0.16$, then $v_t^t \mu_x = e^{-0.16t} e^{-0.04t} = e^{-0.20t}$.

$$
\begin{array}{l}
A = \int_{0}^{\infty} (1 + Ae^{0.08t}) e^{-0.20t} (0.04) \, dt \\
= \frac{0.04}{0.20} + \frac{0.04}{0.12} A \\
\end{array}
$$

$$
\begin{array}{l}
A = \frac{1}{5} + \frac{1}{3} A \\
A = \boxed{\frac{3}{10}} \quad \text{(B)}
\end{array}
$$

14.33. The expected present value of an insurance of 1 is $0.02 / (0.02 + 0.06) = 0.25$. The refund is valued at a net interest rate of $0.06 - 0.04 = 0.02$, and is a 20-year deferred whole life, so the expected present value of 1 unit of it is

$$
e^{-20(0.02 + 0.02)} \left(\frac{0.02}{0.02 + 0.02}\right) = 0.224664
$$

Therefore

$$
\begin{array}{l}
A = 0.25 + 0.224664 A \\
A = \frac{0.25}{1 - 0.224664} = \boxed{0.3224}
\end{array}
$$

14.34. Since $\frac{\mu}{\mu + \delta} = 0.25$, it follows that $\delta = 3\mu$. The third moment around the origin (or the third raw moment) is obtained by tripling the force of interest (in order to cube the discount factor), so the third moment is

$$
\frac{\mu}{\mu + 3\delta} = \frac{\mu}{10\mu} = \boxed{0.1} \quad \text{(C)}
$$

14.35. If $X$ is the random variable for an exponential insurance of 1 payable at the moment of death, the formulas are (see example 14A on page 280)

$$
\begin{array}{l}
\mathbf{E}[X] = \frac{\mu}{\mu + \delta} \\
\mathbf{E}[X^2] = \frac{\mu}{\mu + 2\delta}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 326 -->

14. INSURANCE: CONTINUOUS—MOMENTS—PART 1

Here, $Z = bX$, and by (iii),

$$
\begin{array}{l}
b \left(\frac {\mu}{\mu + \delta}\right) = b ^ {2} \left(\frac {\mu}{\mu + 2 \delta} - \left(\frac {\mu}{\mu + \delta}\right) ^ {2}\right) \\
b \left(\frac {1}{3}\right) = b ^ {2} \left(\frac {2}{10} - \frac {1}{9}\right) = b ^ {2} \left(\frac {8}{90}\right) \\
b = \frac {1 / 3}{8 / 90} = \frac {15}{4} = \boxed {3.75} \quad \text{(E)}
\end{array}
$$

14.36. The increase rate in benefits of 0.03 offsets $\delta$, since the integrand becomes $e^{0.03t}e^{(-0.08 - 0.02)t}(0.02)$, and the increase rate gets doubled when calculating the second moment just like $\delta$. So

$$
\mathbf {E} [ Z ] = \frac {\mu}{\mu + \delta - 0 . 0 3} = \frac {0 . 0 2}{0 . 0 2 + 0 . 0 8 - 0 . 0 3} = \frac {2}{7}
$$

and

$$
\mathbf {E} [ Z ^ {2} ] = \frac {\mu}{\mu + 2 \delta - 2 (0 . 0 3)} = \frac {0 . 0 2}{0 . 0 2 + 0 . 1 6 - 0 . 0 6} = \frac {1}{6}
$$

making the variance $\operatorname{Var}(Z) = \frac{1}{6} - \binom{2}{7}^2 = \boxed{0.085034}$. (C)

14.37. $\tilde{A}_x$ is the actuarial present value of the insurance. Split it up into three time intervals: (0, 5), (5, 12), (12, $\infty$).

$$
\begin{array}{l}
\tilde {A} _ {x} = \tilde {A} \frac {1}{1 - 5 1} + 5 1 7 \tilde {A} _ {x} + 1 2 1 \tilde {A} _ {x} \\
= \frac {0 . 0 4}{0 . 0 4 + 0 . 0 2} (1 - e ^ {- 0. 0 6 (5)}) + e ^ {- 0. 0 6 (5)} \left(\frac {0 . 0 5}{0 . 0 5 + 0 . 0 2}\right) (1 - e ^ {- 0. 0 7 (7)}) + e ^ {- 0. 3 - 0. 4 9} \left(\frac {0 . 0 5}{0 . 0 5 + 0 . 0 3}\right) \\
= \frac {4}{6} (1 - e ^ {- 0. 3}) + \frac {5}{7} (e ^ {- 0. 3} - e ^ {- 0. 7 9}) + \frac {5}{8} (e ^ {- 0. 7 9}) \\
= 0. 1 7 2 7 9 + 0. 2 0 4 9 8 + 0. 2 8 3 6 5 = \boxed {0. 6 6 1 4 2} \quad \text{(D)}
\end{array}
$$

## Quiz Solutions

14-1. The expected present value of one unit of the 10-year term benefit is

$$
\tilde {A} _ {3 0: 1 0 1} ^ {\frac {1}{1}} = \frac {\mu}{\mu + \delta} \left(1 - e ^ {- 1 0 (\mu + \delta)}\right) = \frac {0 . 0 1}{0 . 0 6} \left(1 - e ^ {- 0. 6}\right) = 0. 0 7 5 1 9 8
$$

The expected present value of one unit of the pure endowment benefit is

$$
A _ {3 0: 1 0 1} ^ {\frac {1}{1}} = e ^ {- 1 0 (\mu + \delta)} = e ^ {- 0. 6} = 0. 5 4 8 8 1 2
$$

The expected present value for the contract is $1000(0.075198) + 2000(0.548812) = \boxed{1172.82}$.

14-2. Netting the 0.05 rate of benefit increase against $\delta = 0.04$ yields a net interest rate of $-0.01$. Letting $\tilde{A}$ be the expected present value of the benefit,

$$
\tilde {A} = 1 0 \left(\frac {0 . 0 2}{0 . 0 1}\right) = \boxed {2 0}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
