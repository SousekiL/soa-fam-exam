<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 15 Insurance: Continuous—Moments—Part 2 -->



<!-- page 327 -->

# Lesson 15

## Insurance: Continuous—Moments—Part 2

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 4.3, 4.4.1, 4.4.5–4.4.8

## 15.1 Uniform survival function

The material in this section appeared very frequently on exams before 2012, but has rarely shown up since. This material will only have limited use on the actual exam. You may skip this section.

You can evaluate the present value integral for insurance in closed form when survival time has a uniform distribution with limiting age $\omega$. Rather than evaluating the two factors in the expression $p_x \mu_{x+t}$ separately in the integral, keep in mind that the product is the density function, which is constant $f_x(t) = 1 / (\omega - x)$, and then use equation (14.1) instead of equation (14.2).

**EXAMPLE 15A** A 20-year deferred insurance on (35) pays a benefit of 10 at the moment of death if death occurs no earlier than 20 years from now. You are given:

i) Mortality for (35) is uniformly distributed with $\omega = 100$.
ii) $\delta = 0.06$
iii) $Z$ is the random variable for the present value of the insurance.

Calculate $\mathbf{E}[Z]$ and $\operatorname{Var}(Z)$.

**SOLUTION**: The expected value is

$$
\mathbf{E}[Z] = \int_{20}^{65} 10e^{-0.06t} \frac{1}{65} \, \mathrm{d}t
$$

Note that the density is $1/65$ for $t \leq 65$ and 0 for $t > 65$, so we set the upper bound of the integral equal to 65.

$$
\begin{aligned}
\mathbf{E}[Z] &amp;= 10 \left( -\frac{1}{65} \right) \left( \frac{1}{0.06} \right) e^{-0.06t} \Bigg|_{20}^{65} \\
&amp;= \frac{10}{3.9} \left( e^{-20(0.06)} - e^{-65(0.06)} \right) \\
&amp;= \frac{10}{3.9} (0.301194 - 0.020242) = \boxed{0.72039}
\end{aligned}
$$

$$
\begin{aligned}
\mathbf{E}[Z^2] &amp;= \int_{20}^{65} 10^2 e^{-0.12t} \frac{1}{65} \, \mathrm{d}t \\
&amp;= \left( \frac{100}{0.12(65)} \right) \left( e^{-20(0.12)} - e^{-65(0.12)} \right) \\
&amp;= \frac{100}{7.8} (0.090718 - 0.000410) = 1.15780
\end{aligned}
$$

$$
\operatorname{Var}(Z) = 1.15780 - 0.72039^2 = \boxed{0.63884}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 328 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

Table 15.1: Expected present value under constant force and uniform mortality for insurances payable at the moment of death

|  Type of insurance | Expected present value under constant force | Expected present value under uniform distribution  |
| --- | --- | --- |
|  Whole life | $\frac{\mu}{\mu+\delta}$ | $\frac{\bar{a}_{\omega-x}}{\omega-x}$  |
|  $n$-year term | $\frac{\mu}{\mu+\delta}\left(1-e^{-n(\mu+\delta)}\right)$ | $\frac{\bar{a}_{\overline{m}}}{\omega-x}$  |
|  $n$-year deferred life | $\frac{\mu}{\mu+\delta}e^{-(\mu+\delta)n}$ | $\frac{e^{-\delta n}\bar{a}_{\omega-(x+n)}}{\omega-x}$  |
|  $n$-year pure endowment | $e^{-(\mu+\delta)n}$ | $\frac{(e^{-\delta n})\left(\omega-(x+n)\right)}{\omega-x}$  |

If mortality is uniformly distributed, then expected insurance payments are level, at the rate of $1/(\omega - x)$ per year. It is therefore unnecessary to carry out integration. Under these assumptions, an insurance is equivalent to an annuity-certain of $1/(\omega - x)$ for the period of the insurance. To calculate the second moment of an insurance, double the force of interest in the annuity-certain and anywhere else it appears in the formula. The annuity-certain factor $(1 - v^n)/\delta$ becomes $(1 - v^{2n})/(2\delta)$. In the formulas for $n$-year deferred life and $n$-year pure endowment (see Table 15.1), $e^{-\delta n}$ becomes $e^{-2\delta n}$.

Table 15.1 summarizes results for standard insurances of 1 payable at the moment of death for constant force of mortality and uniform mortality assumptions.

EXAMPLE 15B A special whole life insurance on (30) pays 1000 at the moment of death if it occurs before age 60 and 500 at the moment of death if death occurs after age 60. You are given:

i) $\mu_{30+t} = 1/(70 - t)$
ii) $\delta = 0.05$

Let $Z$ be the present value random variable for this insurance.

Calculate $\operatorname{Var}(Z)$.

SOLUTION: As in the previous lesson, we'll split $Z$ into 1000 units of a 30-year term insurance ($Z_1$) and 500 units of a 30-year deferred whole life insurance ($Z_2$). Since the two are mutually exclusive, $\mathbf{E}[Z^2] = \mathbf{E}[Z_1^2] + \mathbf{E}[Z_2^2]$. Note that $\omega - x = 70$. For the 30-year term insurance:

$$
\mathbf{E}[Z_1] = \frac{\bar{a}_{\overline{30}}}{70} = \frac{1 - e^{-30(0.05)}}{70(0.05)} = 0.221963
$$

$$
\mathbf{E}[Z_1^2] = \frac{2\bar{a}_{\overline{30}}}{70} = \frac{1 - e^{-3}}{70(0.1)} = 0.135745
$$

For the 30-year deferred whole life insurance:

$$
\mathbf{E}[Z_2] = \frac{e^{-30(0.05)}\bar{a}_{\overline{40}}}{70} = \frac{e^{-1.5} - e^{-3.5}}{70(0.05)} = 0.0551237
$$

$$
\mathbf{E}[Z_2^2] = \frac{e^{-30(0.1)}2\bar{a}_{\overline{40}}}{70} = \frac{e^{-3} - e^{-7}}{70(0.1)} = 0.0069822
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 329 -->

15.2. VARIANCE OF ENDOWMENT INSURANCE

Combining 1000 units of term and 500 units of deferred:

$$
\mathbf {E} [ Z ] = \mathbf {E} [ 1 0 0 0 Z _ {1} + 5 0 0 Z _ {2} ] = 1 0 0 0 (0. 2 2 1 9 6 3) + 5 0 0 (0. 0 5 5 1 2 3 7) = 2 4 9. 5 2 5
$$

$$
\mathbf {E} [ Z ^ {2} ] = 1 0 0 0 ^ {2} (0. 1 3 5 7 4 5) + 5 0 0 ^ {2} (0. 0 0 6 9 8 2 2) = 1 3 7, 4 9 0
$$

$$
\operatorname {V a r} (Z) = 1 3 7, 4 9 0 - 2 4 9. 5 2 5 ^ {2} = \boxed {7 5, 2 2 8}
$$

![img-0.jpeg](_assets/Lesson 15 - Insurance - Continuous—Moments—Part 2/p329-i0-img-0.jpeg)

Quiz 15-1 A 20-year endowment insurance on (30) pays 1 at the moment of death or at age 50, whichever comes first. You are given

i) Mortality is uniformly distributed with  $\omega = 120$
ii)  $\delta = 0.04$

Calculate the expected present value of the endowment insurance.

# 15.2 Variance of endowment insurance

Any question using the techniques we're about to discuss can also be done by calculating first and second moments. However, exams may ask questions about covariance between two insurances, so it is worthwhile studying this section.

An endowment insurance is a sum of a term insurance and a pure endowment. If we let  $Z_{1}$  be the random variable for the term insurance,  $Z_{2}$  for the pure endowment, and  $Z_{3}$  for the endowment insurance, then

$$
Z _ {3} = Z _ {1} + Z _ {2}
$$

By the formula for the variance of a sum,

$$
\operatorname {V a r} \left(Z _ {3}\right) = \operatorname {V a r} \left(Z _ {1}\right) + \operatorname {V a r} \left(Z _ {2}\right) + 2 \operatorname {C o v} \left(Z _ {1}, Z _ {2}\right)
$$

Since the term insurance and the pure endowment are mutually exclusive,  $\mathbf{E}[Z_1Z_2] = 0$ , and therefore

$$
\operatorname {C o v} \left(Z _ {1}, Z _ {2}\right) = \mathbf {E} \left[ Z _ {1} Z _ {2} \right] - \mathbf {E} \left[ Z _ {1} \right] \mathbf {E} \left[ Z _ {2} \right] = - \mathbf {E} \left[ Z _ {1} \right] \mathbf {E} \left[ Z _ {2} \right]
$$

Thus if we know the means and variances for the term insurance and the pure endowment, we can calculate the variance of the endowment insurance.

A pure endowment's present value only has two values—0 or the discounted value of the maturity benefit. To calculate the moments of a pure endowment, the Bernoulli shortcut is helpful. See Subsection 3.3. An  $n$ -year pure endowment  $Z_{2}$  has present value 0 or  $v^{n}$ , with probabilities  ${}_{n}q_{x}$  and  ${}_{3}p_{x}$  respectively. Therefore,  $\operatorname{Var}(Z_2) = v^{2n}{}_{n}q_x{}_{n}p_x$ .

EXAMPLE 15C You are given:

i)  $\tilde{A}_{1:151}^{1} = 0.1$
ii)  ${}^{2}\tilde{A}_{1:151}^{1} = 0.09$
iii)  ${}_{15}p_{x} = 0.9$
iv)  $i = 0.04$
v)  $Z$  is the present value random variable for the payment under a 15-year endowment insurance.

Calculate  $\operatorname{Var}(Z)$ .

SOLUTION: The mean of the term insurance is given as 0.1, and the variance of the term insurance is  $0.09 - 0.1^2 = 0.08$ . Let  $Z_2$  be the present value random variable for the pure endowment. The mean of the pure endowment is

$$
\mathbf {E} \left[ Z _ {2} \right] = A _ {x: 1 5 1} ^ {1} = \frac {1 5 p _ {x}}{(1 + i) ^ {1 5}} = \frac {0 . 9}{1 . 0 4 ^ {1 5}} = 0. 4 9 9 7 3 8
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 330 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

As discussed above, the variance of the pure endowment is

$$
\operatorname{Var}(Z_2) = v^{2(15)} \cdot \frac{15p_x \cdot 15q_x}{1} = \frac{(0.9)(0.1)}{1.04^{30}} = 0.027749
$$

So the variance of the endowment insurance is

$$
\operatorname{Var}(Z) = 0.08 + 0.027749 - 2(0.1)(0.499738) = 0.007801
$$

This method can be used to calculate the variance of a whole life insurance from the means and variances of an $n$-year term insurance and an $n$-year deferred insurance.

We learned a different method for calculating the variance of an insurance broken down into two components, by using first and second moments, on page 283 (see Example 14B). Either method may be used.

**EXAMPLE 15D** Redo Example 15C using the method of Example 14B.

**SOLUTION**: The second moment of the pure endowment can be computed directly as

$$
\frac{15p_x}{1} v^{2(15)} = \frac{0.9}{1.04^{30}} = 0.277487
$$

Then

$$
\mathbf{E}[Z] = \mathbf{E}[Z_1] + \mathbf{E}[Z_2] = 0.1 + 0.499738 = 0.599738
$$

$$
\mathbf{E}[Z^2] = \mathbf{E}[Z_1^2] + \mathbf{E}[Z_2^2] = 0.09 + 0.277487 = 0.367487
$$

$$
\operatorname{Var}(Z) = 0.367487 - 0.599738^2 = 0.007801
$$

![img-1.jpeg](_assets/Lesson 15 - Insurance - Continuous—Moments—Part 2/p330-i0-img-1.jpeg)

**Quiz 15-2** $Z_1$ is the present value random variable for a 10-year term life insurance $(x)$, and $Z_2$ is the present value random variable for a 10-year endowment insurance on $(x)$. Each insurance pays at the moment of death. You are given:

i) $\mathbf{E}[Z_1] = 0.0820$
ii) $\mathbf{E}[Z_2] = 0.6518$
iii) $\operatorname{Var}(Z_1) = 0.0625$
iv) $\operatorname{Var}(Z_2) = 0.0158$

Determine the continuously compounded interest rate $\delta$ used to compute these values.

## 15.3 Normal approximation

For a large group of insureds, the distribution of the present value of benefit payments can be approximated as a normal distribution with mean and variance as calculated by the methods of this lesson. When working out such problems, remember that the variance of the present value of benefits for a coverage of $x$ on one insured is $x^2$ times the variance of the present value of benefits for a coverage of 1, but the variance of the present value of benefits for a coverage of 1 on $n$ insureds is only $n$ times the variance of the present value of benefits for a coverage of 1 on one insured.

**EXAMPLE 15E** A company sells an appliance with a 5-year warranty. The warranty pays 100 at the time of failure if the appliance fails within 5 years. You are given:

i) The force of failure is 0.1.
ii) $\delta = 0.05$
iii) 250 appliances are sold at one time.

Using the normal approximation, calculate the size of the fund needed at the time of sale in order to have a $95\%$ probability of having sufficient funds to pay for failures under the warranty.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 331 -->

EXERCISES FOR LESSON 15
309

Table 15.2: Formula summary for this lesson

|  Moments for Insurances under Uniform Survival
See Table 15.1 for a summary of expected present value formulas for standard insurances under uniform survival.
To calculate the second moment, double the force of interest δ, which also squares v in the annuity-certain included in the formula.

Variance
If Z_{3} = Z_{1} + Z_{2} and Z_{1}, Z_{2} are mutually exclusive, then Var(Z_{3}) = Var(Z_{1}) + Var(Z_{2}) - 2 E[Z_{1}] E[Z_{2}].  |
| --- |

SOLUTION: Let the present value of payment random variable be Z. Then

$$
\begin{array}{l}
\mathbf{E}[Z] = (100)\left(\frac{0.1}{0.1 + 0.05}\right)\left(1 - e^{-5(0.1 + 0.05)}\right) \\
= \frac{200}{3} \left(1 - e^{-0.75}\right) = \frac{200}{3} (1 - 0.472367) = 35.1756 \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[Z^2] = (100^2)\left(\frac{0.1}{0.1 + 0.1}\right)\left(1 - e^{-5(0.1 + 0.1)}\right) \\
= 5000 (1 - e^{-1}) = 5000 (1 - 0.367879) = 3160.6028 \\
\end{array}
$$

$$
\operatorname{Var}(Z) = 3160.6028 - 35.1756^2 = 1923.2826
$$

The 95th percentile of the standard normal distribution is 1.645. Therefore, the fund needed is

$$
250(35.1756) + 1.645\sqrt{(250)(1923.2826)} = \boxed{9934.55}.
$$

☐

# Exercises

i

The topic in the first section of this lesson is rarely tested, so just do a small number of exercises from those sections to verify that you understand the concepts. Exercise 15.6 is recommended since it is virtually identical to a question from the Spring 2013 MLC exam. Exercise 15.10 is recommended as a realistic exam question, since it only assumes uniformity between two integer ages.

# Uniform mortality

15.1. [CAS4A-F99:15] (2 points) If $l_x = 103 - x$ for $0 \leq x \leq 103$, and the force of interest is $\delta = 0.06$, calculate $\tilde{A}_{45:201}$.

(A) Less than 0.24
(B) At least 0.24, but less than 0.30
(C) At least 0.30, but less than 0.36
(D) At least 0.36, but less than 0.42
(E) At least 0.42

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 332 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

15.2. [CAS4A-S94:19] (2 points) You are given that a life is subject to a uniform survival function with terminal age 100 and force of interest $\delta = 0.06$.

Calculate $\bar{A}_{40:100}^1$.

(A) Less than 0.125
(B) At least 0.125, but less than 0.126
(C) At least 0.126, but less than 0.127
(D) At least 0.127, but less than 0.128
(E) At least 0.128

15.3. [Based on CAS4A-S95:3] (2 points) The survival distribution is uniform with $\omega = 80$. The force of interest is $\delta = 0.05$.

Determine the net single premium for a 5-year term insurance with benefit $1000 for a life age 40.

(A) Less than $75
(B) At least $75, but less than $85
(C) At least $85, but less than $95
(D) At least $95, but less than $105
(E) At least $105

15.4. [150-S87:5] A continuous whole life insurance is issued to (50).

$Z$ is the present value random variable for this insurance.

You are given:

i) Mortality follows a uniform distribution with $\omega = 100$
ii) Simple interest with $i = 0.01$
iii) $b_{t} = 1000 - 0.1t^{2}$

Calculate $E[Z]$.

(A) 250
(B) 375
(C) 500
(D) 625
(E) 750

15.5. Mortality for (40) follows a uniform distribution with $\omega = 100$. The random variable $Z$ represents the present value of a whole life insurance payable at the moment of death. $\delta = 0.06$.

Calculate $\operatorname{Var}(Z)$.

15.6. [150-S89:11] $Z$ is the present-value random variable for a special increasing whole life insurance with benefits payable at the moment of death of (50).

You are given:

i) $b_{t} = 1 + 0.1t$
ii) $v_{t} = (1 + 0.1t)^{-2}$
iii) ${}_{t}p_{50}\mu_{50 + t} = 0.02\quad 0\leq t < 50$

Calculate $\operatorname{Var}(Z)$.

(A) 0.01
(B) 0.02
(C) 0.03
(D) 0.04
(E) 0.05

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 333 -->

EXERCISES FOR LESSON 15
311

15.7. [150-82-94:20] A special 3-year endowment insurance is issued on (60).

The death benefit is 100 during policy year 1 and 200 thereafter. Death benefits are payable at the moment of death.

The pure endowment benefit is 200.

You are given:

i) Mortality follows a uniform distribution with $\omega = 70$.
ii) $i = 0$

Calculate the variance of this insurance.

(A) 0
(B) 900
(C) 3,600
(D) 6,500
(E) 15,700

15.8. A special 3-year term insurance is issued on (60).

The death benefit is 100 during policy year 1 and 200 thereafter. Death benefits are payable at the moment of death.

You are given:

i) Mortality follows a uniform distribution with $\omega = 70$.
ii) $i = 0$

Calculate the variance of this insurance.

15.9. [150-F97:20] For a 25-year term insurance of 1 on (25), you are given:

i) Benefits are payable at the moment of death.
ii) Z is the present value random variable at issue of the benefit payment.
iii) $s(x) = (100 - x) / 100, 0 \leq x \leq 100$
iv) $i = 0.10$

Calculate $1000\mathrm{Var}(Z)$.

(A) 30
(B) 47
(C) 53
(D) 87
(E) 122

15.10. You are given that the single net premium for a 20-year term insurance on a person currently age 40 with benefit of 1 payable at the moment of death is 0.065. You are also given

i) $\delta = 0.04$
ii) $20p_{40} = 0.88$
iii) $p_{60} = 0.99$
iv) Deaths occurring between ages 60 and 61 are uniformly distributed.

Calculate the single net premium for a 21-year endowment insurance on a person currently age 40 with benefit of 1 payable at the moment of death.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 334 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

# Variance of endowment insurance

15.11.  $Z_{1}$  is the present value of a 10-year term insurance payable at the moment of death.

$Z_{2}$  is the present value of a 10-year deferred insurance payable at the moment of death.

$Z_{3}$  is the present value of a whole life insurance payable at the moment of death.

You are given:

i)  $\mu_{x + t} = 0.01$  for  $0 < t \leq 10$ .
ii)  $\delta = 0.04$
iii)  $\mathbf{E}[Z_2] = 0.35$
iv)  $\operatorname{Var}(Z_2) = 0.23$ .

Calculate  $\operatorname{Var}(Z_3)$ .

15.12.  $\boxed{\mathbf{CAS3 - F03:6}}$  Let  $Z_{1}$  be the present value random variable for an  $n$ -year term insurance of 1 on  $(x)$ , and let  $Z_{2}$  be the present value random variable for an  $n$ -year endowment insurance of 1 on  $(x)$ . Claims are payable at the moment of death.

Given:

i)  $v^n = 0.250$
ii)  ${}_{n}p_{x} = 0.400$
iii)  $\mathbf{E}[Z_2] = 0.400$
iv)  $\operatorname{Var}(Z_2) = 0.055$

Calculate  $\operatorname{Var}(Z_1)$ .

(A) 0.025

(B) 0.100

(C) 0.115

(D) 0.190

(E) 0.215

15.13. Let  $X$  be the present value random variable for an  $n$ -year term insurance with unit face amount. Let  $Y$  be the present value random variable for an  $n$ -year endowment insurance with unit face amount. Let  $Z$  be the present value random variable for an  $n$ -year pure endowment with unit face amount. You are given:

i)  $\mathbf{E}[X] = 0.04$
ii)  $\operatorname{Var}(X) = 0.12$
iii)  $\mathbf{E}[Y] = 0.65$
iv)  $\operatorname{Var}(Y) = 0.08$

Determine  $\operatorname{Var}(Z)$ .

15.14.  $\boxed{\mathbf{150 - S89:1}}$  $Z$  is the present-value random variable for an  $n$ -year term insurance payable at the moment of death of  $(x)$  with  $b_{t} = (1 + i)^{t}$ .

Determine  $\operatorname{Var}(Z)$ .

(A) 0

(B)  ${}_{n}q_{x}$

(C)  $\tilde{A}_x - {}_nq_x$

(D)  ${}_{n}q_{x} \cdot {}_{n}p_{x}$

(E)  $^2\tilde{A}_x - (nq_x)^2$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 335 -->

EXERCISES FOR LESSON 15
313

15.15. [MLC-S07:27] For a special whole life insurance, you are given:

i) $b_{t} = e^{-t}, t > 0$
ii) $\mu$ is constant.
iii) $\delta = 0.06$
iv) $Z = e^{-T_x}v^{T_x}$, where $T_{x}$ is the future lifetime random variable.
v) $\mathbf{E}[Z] = 0.03636$

Calculate $\operatorname{Var}(Z)$.

(A) 0.017
(B) 0.021
(C) 0.025
(D) 0.029
(E) 0.033

15.16. [150-S87:A1](3 points) Let $Z$ denote the present value random variable for a 10-year insurance issued to (30). $Z$ is calculated at the rate of interest $i$.

The policy pays the following benefits:

i) If (30) dies in year $k = 1$, a death benefit of 1 payable at the end of the year;
ii) If (30) dies in year $k = 2, 3, 4, \ldots, 10$, a death benefit, payable at the end of the year, equal to $(1 + i)$ times the previous year's death benefit; and
iii) 1 at the end of year 10 if (30) is still alive.

Demonstrate that $\operatorname{Var}(Z) = {}_{10}p_{30} \cdot {}_{10}q_{30} \cdot d^{2} \cdot a_{qq}^{2}$.

15.17. [150-F87:A6](4 points) $Z^A$ is the present value random variable for a whole life insurance issued to $(x)$ which pays 2 at the moment of death if death occurs within $n$ years and 1 at the moment of death if death occurs after $n$ years.

$Z^B$ is the present value random variable for a whole life insurance issued to $(x)$ which pays 1 at the moment of death if death occurs within $n$ years and 2 at the moment of death if death occurs after $n$ years.

You are given $\mathbf{E}[Z^A] = \mathbf{E}[Z^B]$.

(a) Write expressions for $Z^A$ and $Z^B$ in terms of $v^T$ where $T = T_x$.
(b) Determine $\mathbf{E}[Z^A]$ in terms of net single premiums.
(c) Determine $\mathbf{E}[(Z^A)^2]$ and $\mathbf{E}[(Z^B)^2]$ in terms of net single premiums.
(d) Demonstrate that

$$
\operatorname{Var}(Z^A) - \operatorname{Var}(Z^B) = 3\left(\frac{2\tilde{A}_{x:n!}^{1}}{n} - \frac{2\tilde{A}_{x}}{n}\right)
$$

## Normal approximation

15.18. A 5-year warranty on refrigerators pays 500 upon the breakdown of a refrigerator. There are 1000 refrigerators having this warranty.

The probability that a refrigerator will not break down before time $x$ is:

$$
e^{-x/25} \quad 0 \leq x \leq 3
$$

$$
\left(\frac{20 - x}{17}\right) e^{-3/25} \quad 3 < x \leq 20
$$

$\delta = 0.05$

Calculate the size of the initial fund needed to satisfy claims $95\%$ of the time, using the normal approximation.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 336 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

15.19. [CAS4A-S94:10] (2 points) 100 independent lives, each age 35, wish to establish a fund that will pay a benefit of 10 at the moment of death of each life. They will each contribute an equal amount at the inception of the fund and will then make no further payments to the fund. You are given:

$$
\begin{array}{l}
\mu_{x} = 0.05 \text{ for } x \geq 0 \\
\delta = 0.03
\end{array}
$$

Using the normal approximation, determine the minimum amount that must be contributed to the fund by the group to have 95% confidence that all claims will be paid.

(A) Less than 600
(B) At least 600, but less than 625
(C) At least 625, but less than 650
(D) At least 650, but less than 675
(E) At least 675

15.20. [1999 C3 Sample:1, CAS4A-F97:9] A manufacturer offers a warranty paying 1000 at the time of failure for each machine that fails within 5 years of purchase. One customer purchases 500 machines. The manufacturer establishes a fund for warranty claims from this customer. The manufacturer wants to have at least a 95% probability that the fund is sufficient to pay the warranty claims.

You are given:

i) The constant force of failure for each machine is $\mu = 0.02$
ii) The force of interest is $\delta = 0.02$
iii) The times until failure of the machines are independent.

Using the normal approximation, determine the minimum size of the fund.

(A) 27,900
(B) 55,600
(C) 78,200
(D) 86,400
(E) 90,600

15.21. A 5-year endowment insurance of 1000 is payable at the moment of death. You are given:

i) $\delta = 0.05$
ii) $\mu_{x + t} = 0.03$ for all $t$

An initial fund of 800 per insured is set up.

Using the normal approximation, calculate the number of insureds needed so that there is a 95% chance that the fund is sufficient.

15.22. [3-S00:13] An investment fund is established to provide benefits on 400 independent lives age $x$.

i) On January 1, 2001, each life is issued a 10-year deferred whole life insurance of 1000, payable at the moment of death.
ii) Each life is subject to a constant force of mortality of 0.05.
iii) The force of interest is 0.07.

Calculate the amount needed in the investment fund on January 1, 2001, so that the probability, as determined by the normal approximation, is 0.95 that the fund will be sufficient to provide these benefits.

(A) 55,300
(B) 56,400
(C) 58,500
(D) 59,300
(E) 60,100

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 337 -->

EXERCISES FOR LESSON 15
315

15.23. [CAS3-F04:4] A fund will pay death benefits of $10,000 on each of 900 independent lives age 30. You are given:
- $\delta = 0.04$
- $\mu = 0.01$
- The death benefits are payable at the moment of death.

The initial amount of the fund is established so that the probability is 0.95 that sufficient funds will be on hand to withdraw the benefit payment at the death of each individual.

Calculate the initial fund amount.

(A) Less than $1.90 million
(B) At least $1.90 million, but less than $1.95 million
(C) At least $1.95 million, but less than $2.00 million
(D) At least $2.00 million, but less than $2.05 million
(E) At least $2.05 million

Use the following information for questions 15.24 and 15.25:

A builder offers lifetime-of-the-house fire protection on houses that he builds. The force of failure due to fire is a constant equal to 0.0005.
i) $\delta = 0.10$
ii) Any fire loss will be a total loss and coverage remains in effect regardless of a change in ownership.
iii) There are no other causes of loss.
iv) Payments are made at the time of the fire.

15.24. [CAS4-S88:19] (2 points) Calculate the expected present value of this benefit for a $100,000 house.

(A) Less than $350
(B) At least $350, but less than $400
(C) At least $400, but less than $450
(D) At least $450, but less than $500
(E) At least $500

15.25. [CAS4-S88:20] (2 points) The builder has 150 $100,000 houses on which he plans to offer this protection. In addition to putting the expected present value of the benefit in a reserve, the builder will set aside additional funds so that the probability is 0.95 that the funds will cover all losses.

Calculate the amount of additional funds needed for each house.

(A) Less than $600
(B) At least $600, but less than $800
(C) At least $800, but less than $1000
(D) At least $1000, but less than $1200
(E) At least $1200

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 338 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

15.26. [3-F01:8] Each of 100 independent lives purchase a single premium 5-year deferred whole life insurance of 10 payable at the moment of death. You are given:

i) $\mu = 0.04$
ii) $\delta = 0.06$
iii) $F$ is the aggregate amount the insurer receives from the 100 lives.

Using the normal approximation, calculate $F$ such that the probability the insurer has sufficient funds to pay all claims is 0.95.

(A) 280
(B) 390
(C) 500
(D) 610
(E) 720

15.27. [CAS4A-F92:4] (1 point) Let $Z$ be the present value random variable for a 10-year term insurance with a benefit of 10 payable at the moment of death of (30). You are given that $\mathbf{E}[Z] = 5$ and $\operatorname{Var}(Z) = 375$.

Determine $\frac{2\bar{A}_1}{30:100}$.

(A) Less than 3.6
(B) At least 3.6, but less than 3.7
(C) At least 3.7, but less than 3.8
(D) At least 3.8, but less than 3.9
(E) At least 3.9

Additional old SOA Exam LTAM questions: S21-1:11

Multiple choice sample questions: 4.11, 4.12, 4.14

# Solutions

15.1. Recognize this as uniform survival with $\omega = 103$. As we mentioned, a (term or whole life) insurance then equals a continuous annuity-certain divided by length of time to $\omega$, here $103 - 45 = 58$. For an endowment insurance, we must add a pure endowment.

$$
\begin{array}{l}
\bar{A}_{45:201} = \frac{\partial_{201}}{58} + 20 E_{45} \\
= \frac{1 - e^{-1.2}}{(58)(0.06)} + \frac{38 e^{-1.2}}{58} \\
= 0.200806 + 0.197334 = \boxed{0.398140} \tag{D}
\end{array}
$$

15.2. Time to $\omega$ is $100 - 40 = 60$.

$$
\begin{array}{l}
\bar{A}_{40:101}^{1} = \frac{\partial_{101}}{60} \\
= \frac{1 - e^{-0.6}}{(60)(0.06)} \\
= \boxed{0.125330} \tag{B}
\end{array}
$$

15.3. Time to $\omega$ is $80 - 40 = 40$.

$$
\begin{array}{l}
1000 \bar{A}_{40:51}^{1} = 1000 \frac{\partial_{51}}{40} \\
= 1000 \left(\frac{1 - e^{-0.25}}{(40)(0.05)}\right) \\
= \boxed{110.60} \tag{E}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 339 -->

EXERCISE SOLUTIONS FOR LESSON 15
317

15.4. We use the general formula for an insurance, $\int b_t v_t f_T(t) \, \mathrm{d}t$, where $v_t$ is the appropriate discounting factor for time $t$. Simple interest means money accumulates linearly so that 1 becomes $1 + it$ at time $t$. Therefore with $1\%$ simple interest, $v_t = 1 / (1 + 0.01t)$. The density function is a constant $f_T(t) = 1 / 50$.

$$
\begin{array}{l}
\mathbf{E}[Z] = \int_0^{50} \frac{1000 - 0.1t^2}{1 + 0.01t} \left(\frac{1}{50}\right) \mathrm{d}t \\
= \frac{1000}{50} \int_0^{50} \frac{1 - 0.0001t^2}{1 + 0.01t} \mathrm{d}t \\
= 20 \int_0^{50} (1 - 0.01t) \mathrm{d}t \\
= 20 \left(50 - 0.01\left(\frac{50^2}{2}\right)\right) = \boxed{750} \tag{E}
\end{array}
$$

15.5. Time to $\omega$ is $100 - 40 = 60$. The mean of $Z$ is

$$
\begin{array}{l}
\mathbf{E}[Z] = \frac{\bar{a}_{\overline{60} \leq 0.06}}{60} \\
= \frac{1 - e^{-3.6}}{(60)(0.06)} = 0.270188
\end{array}
$$

and the second moment is computed the same way but doubling the force of interest:

$$
\begin{array}{l}
\mathbf{E}[Z^2] = \frac{\bar{a}_{\overline{60} \leq 0.12}}{60} \\
= \frac{1 - e^{-7.2}}{(60)(0.12)} = 0.138785
\end{array}
$$

So $\operatorname{Var}(Z) = 0.138785 - 0.270188^2 = \boxed{0.06578}$.

15.6. The density function is constant, 0.02. The mean is

$$
\begin{array}{l}
\mathbf{E}[Z] = 0.02 \int_0^{50} \frac{1}{1 + 0.1t} \mathrm{d}t \\
= \left. \frac{0.02}{0.1} \ln(1 + 0.1t) \right|_0^{50} \\
= 0.2 \ln 6
\end{array}
$$

The second moment is

$$
\begin{array}{l}
\mathbf{E}[Z^2] = 0.02 \int_0^{50} \frac{1}{(1 + 0.1t)^2} \mathrm{d}t \\
= -\left. \left(\frac{0.02}{0.1}\right) \left(\frac{1}{1 + 0.1t}\right) \right|_0^{50} \\
= 0.2 \left(1 - \frac{1}{6}\right) = \frac{1}{6}
\end{array}
$$

$$
\operatorname{Var}(Z) = \frac{1}{6} - (0.2 \ln 6)^2 = \boxed{0.03825} \tag{D}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 340 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

15.7. Because interest is zero, there are only two possible present values: 100 if death occurs in the first year and 200 otherwise. So the present value random variable is a Bernoulli variable—a variable which can only assume one of two values. By the Bernoulli shortcut (Subsection 3.3), the variance of such a variable is the product of the probabilities of each of the two values, times the square of the difference between the values. The probability of dying in the first year is $\frac{1}{10}$, and the probability of not dying in the first year is $\frac{9}{10}$. So the variance is

$$
(100^2) \frac{1}{10} \frac{9}{10} = \boxed{900} \quad \text{(B)}
$$

15.8. Unlike the previous question, the Bernoulli shortcut cannot be used, since there are three possible values for the present value: 0 (after year 3), 100 (year 1), and 200 (years 2 and 3). So we calculate the first and second moments. We have (calling the term insurance $Z$)

$$
\Pr(Z = 0) = {}_3p_{60} = 0.7
$$

$$
\Pr(Z = 100) = q_{60} = 0.1
$$

$$
\Pr(Z = 200) = {}_{1|2}q_{60} = 0.2
$$

Therefore,

$$
\mathbf{E}[Z] = 0.1(100) + 0.2(200) = 50
$$

$$
\mathbf{E}[Z^2] = 0.1(100^2) + 0.2(200^2) = 9000
$$

$$
\operatorname{Var}(Z) = 9000 - 50^2 = \boxed{6500}
$$

15.9. Age at death is uniformly distributed with $\omega = 100$, and time to $\omega$ at age 25 is 75. $\delta = \ln(1 + i) = \ln 1.1$. Therefore

$$
\begin{aligned}
\mathbf{E}[Z] &amp;= \frac{\bar{d}_{\overline{251}} \ln 1.1}{75} \\
&amp;= \frac{1}{75(0.095310)} \left(1 - \frac{1}{1.1^{25}}\right) \\
&amp;= (0.139894)(0.907704) = 0.126982
\end{aligned}
$$

$$
\begin{aligned}
\mathbf{E}[Z^2] &amp;= \frac{\bar{d}_{\overline{251}} 2 \ln 1.1}{75} \\
&amp;= \frac{1}{150 \ln 1.1} \left(1 - \frac{1}{1.1^{50}}\right) \\
&amp;= (0.069947)(0.991481) = 0.069351
\end{aligned}
$$

$$
1000 \operatorname{Var}(Z) = 1000(0.069351 - 0.126982^2) = \boxed{53.2267} \quad \text{(C)}
$$

15.10. Decompose the 21-year endowment insurance:

$$
\tilde{A}_{40:\overline{211}} = \tilde{A}_{40:\overline{201}} + {}_{20}E_{40} \tilde{A}_{60:\overline{11}} + {}_{21}E_{40}
$$

For the second component, note that the probability density function over age 60 is $q_{60} = 0.01$, so

$$
\begin{aligned}
\tilde{A}_{60:\overline{11}} &amp;= \int_0^1 0.01 e^{-0.04t} \, dt \\
&amp;= 0.01 \left(\frac{1 - e^{-0.04}}{0.04}\right) = 0.009803
\end{aligned}
$$

Also, the pure endowments are ${}_{20}E_{40} = e^{-0.04(20)}(0.88) = 0.395409$ and ${}_{21}E_{40} = e^{-0.04(21)}(0.88)(0.99) = 0.376106$. The single net premium for a 21-endowment insurance is

$$
\tilde{A}_{40:\overline{211}} = 0.065 + (0.395409)(0.009803) + 0.376106 = \boxed{0.444982}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 341 -->

EXERCISE SOLUTIONS FOR LESSON 15
319

15.11.
$$
\mathbf{E}[Z_1] = \frac{0.01}{0.01 + 0.04}(1 - e^{-10(0.05)}) = 0.078694
$$
$$
\mathbf{E}[Z_1^2] = \frac{0.01}{0.01 + 0.08}(1 - e^{-10(0.09)}) = 0.065937
$$
$$
\operatorname{Var}(Z_1) = 0.065937 - 0.078694^2 = 0.059744
$$
$$
\operatorname{Cov}(Z_1, Z_2) = \mathbf{E}[Z_1Z_2] - \mathbf{E}[Z_1]\mathbf{E}[Z_2] = 0 - (0.078694)(0.35) = -0.027540
$$
$$
\operatorname{Var}(Z_3) = \operatorname{Var}(Z_1) + \operatorname{Var}(Z_2) + 2\operatorname{Cov}(Z_1, Z_2)
$$
$$
= 0.059744 + 0.23 + 2(-0.027540) = \boxed{0.2347}
$$

15.12. Let $Z_3$ be an $n$-year pure endowment. Then we have, as discussed in Section 15.2,

$$
\operatorname{Var}(Z_2) = \operatorname{Var}(Z_1) + \operatorname{Var}(Z_3) - 2\mathbf{E}[Z_1]\mathbf{E}[Z_3]
$$

$Z_3$ is a Bernoulli-type variable, with mean $n p_x v^n = (0.400)(0.250) = 0.1$ and variance

$$
n p_x (1 - n p_x) v^{2n} = (0.400)(0.600)(0.250^2) = 0.015.
$$

Since $Z_2 = Z_1 + Z_3$, $\mathbf{E}[Z_1] = \mathbf{E}[Z_2] - \mathbf{E}[Z_3] = 0.4 - 0.1 = 0.3$. So we have

$$
0.055 = \operatorname{Var}(Z_1) + 0.015 - 2(0.3)(0.1)
$$
$$
\operatorname{Var}(Z_1) = 0.055 - 0.015 + 2(0.3)(0.1) = \boxed{0.1} \quad (\mathbf{B})
$$

15.13. Since $X$ and $Z$ are mutually exclusive and $Y = X + Z$,

$$
\mathbf{E}[Z] = \mathbf{E}[Y] - \mathbf{E}[X] = 0.65 - 0.04 = 0.61
$$
$$
\operatorname{Var}(Y) = \operatorname{Var}(X) + \operatorname{Var}(Z) + 2\operatorname{Cov}(X, Z) = \operatorname{Var}(X) + \operatorname{Var}(Z) - 2\mathbf{E}[X]\mathbf{E}[Z]
$$
$$
0.08 = 0.12 + \operatorname{Var}(Z) - 2(0.04)(0.61)
$$
$$
\operatorname{Var}(Z) = 0.08 + 2(0.04)(0.61) - 0.12 = \boxed{0.0088}
$$

15.14. Because the discount factor is $(1 + i)^{-t}$, the present value of the benefit is 1 if death occurs within $n$ years, 0 otherwise. This is a Bernoulli variable (it only has two possible values). The probability that it equals 1 is the probability of death within $n$ years, or $n q_x$. So the variance of the insurance is $n q_x (1 - n q_x) = n q_x \cdot n p_x$, or (D).

15.15. We solve for $\mu$ using $\mathbf{E}[Z]$. The shortcut is to treat the compound growth rate of the benefit $(-1)$ as an addition to $\delta$; in effect, set $\delta = 1.06$ instead of 0.06 to account for the changing benefit. Putting it another way, $v^t e^{-t} = e^{-0.06t} e^{-t} = e^{-1.06t}$, so we can treat the product as if $\delta = 1.06$.

$$
\mathbf{E}[Z] = \frac{\mu}{\mu + 1.06}
$$
$$
\mu = 0.03636\mu + 1.06(0.03636)
$$
$$
\mu = \frac{1.06(0.03636)}{1 - 0.03636} = 0.04
$$

Now we calculate the second moment by doubling $1 + \delta$.

$$
\mathbf{E}[Z^2] = \frac{\mu}{\mu + 2\delta + 2} = \frac{0.04}{0.04 + 2.12} = 0.01852
$$
$$
\operatorname{Var}(Z) = 0.01852 - 0.03636^2 = \boxed{0.01720} \quad (\mathbf{A})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 342 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

15.16. The death benefit is $(1 + i)^{k - 1}$ if death occurs in year $1 \leq k \leq 10$. The present value of the death benefit is $v^{k}(1 + i)^{k - 1} = v$. If the insured survives 10 years, the present value of the benefit is $v^{10}$. Thus there are only two possible values for $Z$, either $v$ or $v^{10}$. For a variable with only two possible values, the variance is the difference in values squared times the two probabilities. The probability of survival for 10 years is $_{10}p_{30}$. So the variance is

$$
_{10}p_{30} \cdot _{10}q_{30}(v - v^{10})^2
$$

Now,

$$
d^2 \cdot a_{\text{图}}^2 = d^2 \left(\frac{1 - v^9}{i}\right)^2 = d^2 \left(\frac{v(1 - v^9)}{vi}\right)^2 = d^2 \left(\frac{(v - v^{10})^2}{d^2}\right) = (v - v^{10})^2
$$

We see that $_{10}p_{30} \cdot _{10}q_{30}(v - v^{10})^2 = _{10}p_{30} \cdot _{10}q_{30} \cdot d^2 \cdot a_{\text{图}}^2$, completing the demonstration.

15.17. (a)

$$
Z^A = \begin{cases}
2v^T &amp; T \leq n \\
v^T &amp; T > n
\end{cases}
$$

$$
Z^B = \begin{cases}
v^T &amp; T \leq n \\
2v^T &amp; T > n
\end{cases}
$$

(b)

$$
\mathbf{E}[Z^A] = 2\tilde{A}_{\pm;\text{图}}^1 + {}_n \tilde{A}_x
$$

(c)

$$
\mathbf{E}[(Z^A)^2] = 4(^2\tilde{A}_{\pm;\text{图}}^1) + {}_n^2\tilde{A}_x
$$

$$
\mathbf{E}[(Z^B)^2] = {}^2\tilde{A}_{\pm;\text{图}}^1 + 4({}_n^2\tilde{A}_x)
$$

(d) The variance is the second moment minus first moment squared for $Z^A$ and $Z^B$. However, since $\mathbf{E}[Z^A] = \mathbf{E}[Z^B]$, we only need to take the difference of the second moments. Comparing (b) and (c), we see that the difference is 3 times the first summand minus 3 times the second summand, which is the formula we are trying to demonstrate.

15.18. Let $Z$ be the value of 1 for one refrigerator that breaks down. Note that the density is constant, $\frac{e^{-0.12}}{17}$, between 3 and 5. Although it's worked out from first principles below, you could use exponential shortcuts for [0, 3] and uniform shortcuts for [3, 5].

$$
\begin{aligned}
\mathbf{E}[Z] &amp;= \int_0^3 e^{-(0.04 + 0.05)t} 0.04 \, \mathrm{d}t + \int_3^5 e^{-0.05t} \frac{e^{-0.12}}{17} \, \mathrm{d}t \\
&amp;= \frac{4}{9}(1 - e^{-0.27}) + \frac{20}{17} e^{-0.12}(e^{-0.15} - e^{-0.25}) \\
&amp;= 0.105165 + 0.085465 = 0.19063
\end{aligned}
$$

$$
\begin{aligned}
\mathbf{E}[Z^2] &amp;= \int_0^3 e^{-(0.04 + 0.10)t} 0.04 \, \mathrm{d}t + \int_3^5 e^{-0.10t} \frac{e^{-0.12}}{17} \, \mathrm{d}t \\
&amp;= \frac{4}{14}(1 - e^{-0.42}) + \frac{10}{17} e^{-0.12}(e^{-0.30} - e^{-0.50}) \\
&amp;= 0.097987 + 0.070060 = 0.168047
\end{aligned}
$$

$$
\operatorname{Var}(Z) = 0.168047 - 0.19063^2 = 0.131707
$$

For 1000 refrigerators and 500 per refrigerator, the mean is

$$
1000(500)(0.19063) = 95,315
$$

and the variance is

$$
1000(500^2)(0.131707) = 32,926,804
$$

so the fund needed for $95\%$ confidence is

$$
95,315 + 1.645\sqrt{32,926,804} = \boxed{104,754}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 343 -->

EXERCISE SOLUTIONS FOR LESSON 15
321

15.19. The expected value of the payments is

$$
100(10) \frac{\mu}{\mu + \delta} = \frac{5000}{8} = 625
$$

and the variance is

$$
100(10^2) \left(\frac{\mu}{\mu + 2\delta} - \left(\frac{\mu}{\mu + \delta}\right)^2\right) = 10,000 \left(\frac{5}{11} - \left(\frac{5}{8}\right)^2\right) = 639.2045
$$

So the fund needed for 95% confidence is

$$
625 + 1.645 \sqrt{639.2045} = \boxed{666.59} \quad (\mathbf{D})
$$

15.20. Let $Z$ be the expected value of 1 at the time of failure of one machine.

$$
\mathbf{E}[Z] = \frac{0.02}{0.02 + 0.02}(1 - e^{-5(0.04)}) = 0.090635
$$

$$
\mathbf{E}[Z^2] = \frac{0.02}{0.02 + 2(0.02)}(1 - e^{-5(0.06)}) = 0.086394
$$

$$
\operatorname{Var}(Z) = 0.086394 - 0.090635^2 = 0.078179
$$

The expected value of 1000 for 500 machines is

$$
1000(500)(0.090635) = 45,317.5
$$

and the variance is

$$
1000^2(500)(0.078179) = 39,089,500
$$

so the fund needed for 95% confidence is

$$
45,317.5 + 1.645 \sqrt{39,089,500} = \boxed{55,602} \quad (\mathbf{B})
$$

15.21. Let $Z$ be the present value of a 5-year endowment insurance of 1. We will calculate the first moment, the second moment, and then the variance.

$$
\begin{array}{l}
\mathbf{E}[Z] = \frac{0.03}{0.03 + 0.05}(1 - e^{-5(0.03 + 0.05)}) + e^{-5(0.03 + 0.05)} \\
= \frac{3}{8}(1 - e^{-0.4}) + e^{-0.4} = 0.793950 \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[Z^2] = \frac{0.03}{0.03 + 2(0.05)}\left(1 - e^{-5[0.03 + 2(0.05)]}\right) + e^{-5[0.03 + 2(0.05)]} \\
= \frac{3}{13}(1 - e^{-0.65}) + e^{-0.65} = 0.632343 \\
\end{array}
$$

$$
\operatorname{Var}(Z) = 0.632343 - 0.793950^2 = 0.001986
$$

The fund needed for 95% confidence for $n$ insureds is

$$
(1000n)(0.793950) + 1.645(1000) \sqrt{0.001986n}
$$

Set this equal to 800 per insured. For one insured, it is

$$
793.950 + \frac{73.3087}{\sqrt{n}} = 800
$$

$$
n = \left(\frac{73.3087}{800 - 793.950}\right)^2 = 12.1172^2 = 146.825
$$

147 insureds are needed for 95% confidence.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 344 -->

15. INSURANCE: CONTINUOUS—MOMENTS—PART 2

15.22. Let $Z$ be the present value of a 10-year deferred insurance of 1.

$$
\mathbf{E}[Z] = \frac{0.05}{0.05 + 0.07} e^{-10(0.12)} = 0.125498
$$

$$
\mathbf{E}[Z^2] = \frac{0.05}{0.05 + 2(0.07)} e^{-10(0.19)} = 0.039360
$$

$$
\operatorname{Var}(Z) = 0.039360 - 0.125498^2 = 0.023611
$$

The fund for 95% confidence is

$$
(400)(1000)(0.125498) + 1.645(1000) \sqrt{(400)(0.023611)} = 50,199 + 5,055 = \boxed{55,254} \quad (\mathbf{A})
$$

15.23. Let $Z$ be the present value of insurance of 1 for 1 life.

$$
\bar{A}_{30} = \frac{0.01}{0.01 + 0.04} = 0.2
$$

$$
^2\bar{A}_{30} = \frac{0.01}{0.01 + 2(0.04)} = \frac{1}{9}
$$

$$
\operatorname{Var}(Z) = \frac{1}{9} - 0.2^2 = 0.071111
$$

If $S$ is the present value of aggregate death benefits,

$$
\mathbf{E}[S] = 900(10,000)(0.2) = 1,800,000
$$

$$
\operatorname{Var}(S) = 900(10^8)(0.071111) = 64 \times 10^8
$$

$$
\sqrt{\operatorname{Var}(S)} = 80,000
$$

So the answer is $1,800,000 + 1.645(80,000) = \boxed{1,931,600}$. (B)

15.24. The expected present value is

$$
\$100,000 \left(\frac{\mu}{\mu + \delta}\right) = \$100,000 \left(\frac{0.0005}{0.1005}\right) = \boxed{\$497.51} \quad (\mathbf{D})
$$

15.25. The variance for a single house is

$$
10^{10} \left(\frac{\mu}{\mu + 2\delta} - \left(\frac{\mu}{\mu + \delta}\right)^2\right) = 24,690,137
$$

For 150 houses, the variance is 150 times this. The additional funds needed for all 150 houses equal the 1.645 times the square root of the variance for 150 houses, or

$$
1.645 \sqrt{150 \times 24,690,137} = 100,109
$$

Per house, this comes out to $100,109 / 150 = \boxed{667.39}$. (B)

15.26. Let $Z$ be the present value of the insurance for each life. The moments for each life is

$$
\mathbf{E}[Z] = 10 \left(\frac{0.04}{0.04 + 0.06}\right) e^{-0.1(5)} = 4 e^{-0.5} = 2.426123
$$

$$
\mathbf{E}[Z^2] = 10^2 \left(\frac{0.04}{0.04 + 2(0.06)}\right) e^{-0.16(5)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 345 -->

QUIZ SOLUTIONS FOR LESSON 15
323

$$
\begin{array}{l}
= 25e^{-0.8} = 11.233224 \\
\operatorname{Var}(Z) = 11.233224 - 2.426123^2 = 5.347153 \\
\end{array}
$$

Using the normal approximation, the insurer would need

$$
100(2.426123) + 1.645\sqrt{100(5.347153)} = \boxed{280.6511} \quad (\mathbf{A})
$$

15.27.

$$
{}^2 \tilde{A}_{30:101} = \mathbf{E}[Z^2] = \operatorname{Var}(Z/10) + \mathbf{E}[Z/10]^2 = \frac{375}{100} + \left(\frac{5}{10}\right)^2 = \boxed{4.0} \quad (\mathbf{E})
$$

The moments of the insurance in this question are absurd. $\tilde{A}bp2_{30:101}^1$ can only be greater than 1 if interest rates are negative, and they have to be quite negative to get $\operatorname{Var}(Z)$ to be as high as 375.

## Quiz Solutions

15-1. Add up a term insurance and a pure endowment. Note that $\omega - x = 120 - 30 = 90$.

$$
\begin{array}{l}
\tilde{A}_{30:201} = \frac{\tilde{a}_{201}}{90} = \frac{1 - e^{-0.04(20)}}{90(0.04)} = 0.152964 \\
\tilde{A}_{30:201} = e^{-0.04(20)}\left(\frac{70}{90}\right) = 0.349478 \\
\tilde{A}_{30:201} = 0.152964 + 0.349478 = \boxed{0.5024} \\
\end{array}
$$

15-2. Let $Z_3$ be a 10-year pure endowment. Then

$$
\mathbf{E}[Z_3] = \mathbf{E}[Z_2] - \mathbf{E}[Z_1] = 0.6518 - 0.0820 = 0.5698 = v^{10}_{10}p_x \quad (*)
$$

and

$$
\begin{array}{l}
\operatorname{Var}(Z_2) = \operatorname{Var}(Z_1) + \operatorname{Var}(Z_3) - 2\mathbf{E}[Z_1]\mathbf{E}[Z_3] \\
0.0158 = 0.0625 + \operatorname{Var}(Z_3) - 2(0.0820)(0.5698) \\
\operatorname{Var}(Z_3) = 0.0158 - 0.0625 + 2(0.0820)(0.5698) = 0.046747 = v^{20}_{10}p_x(1 - _{10}p_x) \quad (**)
\end{array}
$$

We divide (**) by (*) to get

$$
v^{10}(1 - _{10}p_x) = \frac{0.046747}{0.5698} = 0.082041
$$

Adding this result to (*), we get

$$
\begin{array}{l}
v^{10} = 0.082041 + 0.5698 = 0.651841 \\
\delta = - \ln v = - \frac{\ln 0.651841}{10} = \boxed{0.04280} \\
\end{array}
$$

![img-2.jpeg](_assets/Lesson 15 - Insurance - Continuous—Moments—Part 2/p345-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 346 -->

^{}[]



<!-- page 347 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION: Who invented the LBD?

Answer: Coco Chanel

![img-3.jpeg](_assets/Lesson 15 - Insurance - Continuous—Moments—Part 2/p347-i0-img-3.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 348 -->

^{}[]
