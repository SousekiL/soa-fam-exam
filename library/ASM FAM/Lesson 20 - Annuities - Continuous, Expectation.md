<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 20 Annuities: Continuous, Expectation -->



<!-- page 441 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 20

## Annuities: Continuous, Expectation

**Reading:** Actuarial Mathematics for Life Contingent Risks 3rd edition 5.5,5.8,5.9

A continuous annuity is one that pays continuously throughout the year. It is an abstraction. It can be used to approximate a discrete annuity (an annuity-due or an annuity-immediate) with frequent payments, such as daily.

Most of the formulas in this lesson parallel those in the previous lesson.

The formula for an $n$-year certain continuous annuity is:

$$
\bar{a}_{\text{in}} = \frac{1 - v^n}{\delta}
$$

Standard types of annuities, and their International Actuarial Notation symbols, are the same as for discrete annuities except that a bar is put on the $a$.

**Whole life annuity** A continuous whole life annuity pays at a rate of 1 per annum until the death of the annuitant. Thus if the annuitant lives $T$ years, the total payments are $T$, where $T$ does not have to be an integer. The symbol for the expected present value of a continuous life annuity on $(x)$ is $\bar{a}_x$.

**Temporary life annuity** A continuous $n$-year temporary life annuity pays at a rate of 1 per annum until the earliest of death and time $n$, where $n$ is almost always an integer, although it doesn't have to be. The symbol for its expected present value is $\bar{a}_{x:\mathfrak{m}}$.

**Deferred whole life annuity** A continuous $n$-year deferred life annuity pays at a rate of 1 per annum starting at time $n$ and continuing until the death of $(x)$. If death occurs before time $n$, there are no payments. The symbol for its expected present value is $n|\bar{a}_x$.

**Deferred temporary life annuity** An $n$-year deferred $m$-year temporary life annuity pays at a rate of 1 per annum starting at time $n$ and continuing to time $n + m$, assuming the annuitant is alive. The symbol for its expected present value is $n|\bar{a}_{x:\mathfrak{m}}$.

**$n$-year certain-and-life annuity** A continuous $n$-year certain-and-life annuity pays at a rate of 1 per annum until the latest of death and time $n$. Thus the payments for the first $n$ years are certain. This annuity is a sum of an $n$-year certain annuity and an $n$-year deferred life annuity. The symbol for its expected present value is $\bar{a}_{\overline{x}:\overline{m}}$.

The above descriptions, along with the present values of each annuity, are summarized in Table 20.1.

## 20.1 Whole life annuity

A whole life annuity is an annuity for $T_x$ years, so using the certain annuity formula, it equals

$$
\bar{a}_{\overline{T_x}} = \frac{1 - v^{T_x}}{\delta} \tag{20.1}
$$

Notice that although the certain annuity formula was used, $\bar{a}_{\overline{T_x}}$ is still a random variable since $T_x$ is random.

Equation (20.1) expresses a whole life annuity in terms of $v^{T_x}$, a continuous insurance whole life insurance. Taking expected values of both sides,

$$
\bar{a}_x = \frac{1 - \bar{A}_x}{\delta} \tag{20.2}
$$

$$
\bar{A}_x = 1 - \delta \bar{a}_x \tag{20.3}
$$

¹An alternative symbol is $n \mid m \bar{a}_x$.



<!-- page 442 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

Table 20.1: Actuarial notation for standard types of annuity

|  Name | Payment per annum at time t | Present value | Symbol for expected present value  |
| --- | --- | --- | --- |
|  Whole life annuity | 1 t ≤ T | aT1 | aX  |
|  Temporary life annuity | 1 t ≤ min(T, n) | aT1 T ≤ n | aX:π1  |
|   |  0 t > min(T, n) | aπ1 T > n  |   |
|  Deferred life annuity | 0 t ≤ n or t > T | 0 T ≤ n | n|aX  |
|   |  1 n < t ≤ T | aT1 - aπ1 T > n  |   |
|  Deferred temporary life annuity | 0 t ≤ n or t > T | 0 T ≤ n | n|aX:π1  |
|   |  1 n < t ≤ n + m and t ≤ T | aT1 - aπ1 n < T ≤ n + m  |   |
|   |  0 T > n + m | aπ+π1 - aπ1 T > n + m  |   |
|  Certain-and-life | 1 t ≤ max(T, n) | aπ1 T ≤ n | aX:π1  |
|   |  0 t > max(T, n) | aT1 T > n  |   |

These formulas for going between whole life annuities and whole life insurances are very important. For an intuitive interpretation, rearrange (20.3) as

$$
\bar {A} _ {x} + \delta \bar {a} _ {x} = 1
$$

This statement says that the value of 1 paid immediately is equal to the present value of continuous interest paid on 1 while  $(x)$  is alive plus the present value of a payment of 1 at the death of  $(x)$ .

The direct way of calculating the expected present value of a whole life annuity is to integrate the value of the payments over the density function  ${}_t p_x \mu_{x + t}$ :

$$
\bar {a} _ {x} = \int_ {0} ^ {\infty} \bar {a} _ {\Pi t} p _ {x} \mu_ {x + t} d t \tag {20.4}
$$

This is not the normal way you would evaluate the expected value. Here's an artificial example of its use:

EXAMPLE 20A A life age  $x$  is subject to a constant force of mortality of 0.01. For an annuity on this life, you have determined that the present value of the annuity if the life lives exactly  $T$  years is  $10(1 - e^{-0.02T})$ .

Calculate the expected present value of this annuity.

SOLUTION: Let  $Y$  be the present value random variable. The density function  ${}_t p_x \mu_{x + t} = e^{-0.01t}(0.01)$ . From equation (20.4),

$$
\begin{array}{l} \mathbf {E} [ Y ] = \int_ {0} ^ {\infty} 1 0 (1 - e ^ {- 0. 0 2 t}) e ^ {- 0. 0 1 t} 0. 0 1 d t \\ = 0. 1 \left(\int_ {0} ^ {\infty} e ^ {- 0. 0 1 t} d t - \int_ {0} ^ {\infty} e ^ {- 0. 0 3 t} d t\right) \\ = \frac {0 . 1}{0 . 0 1} - \frac {0 . 1}{0 . 0 3} = \boxed {6 \frac {2}{3}} \\ \end{array}
$$

By plugging in  $\bar{a}_{\overline{T} ]} = (1 - v^T) / \delta$  and integrating by parts, equation (20.4) is transformed into

$$
\bar {a} _ {x} = \int_ {0} ^ {\infty} v ^ {t} _ {t} p _ {x} d t \tag {20.5}
$$

The expected present value of the annuity is the integral of the present value of each payment  $(v^{t})$  times the probability that the payment is made  $(_{t}p_{x})$ . This is the formula you'll usually use for calculating  $\bar{a}_{x}$ , assuming you

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 443 -->

20.1. WHOLE LIFE ANNUITY

![img-0.jpeg](_assets/Lesson 20 - Annuities - Continuous, Expectation/p443-i0-img-0.jpeg)
(a)  $\bar{a}_x$  calculated from definition
Figure 20.1: Comparison of 2 methods of calculating  $\bar{a}_x$

![img-1.jpeg](_assets/Lesson 20 - Annuities - Continuous, Expectation/p443-i1-img-1.jpeg)
(b)  $\bar{a}_x$  calculated from alternative formula

can't use (20.2). It is a very useful formula, but can only be used for the expected value, not for higher moments. For higher moments, you must use a version of (20.4) with powers of the certain annuities in the integral.

Formula (20.5) is analogous to a similar formula for calculating life expectancy discussed on page 157 and illustrated in Figure 9.2. In Figure 20.1, the shaded areas are the value of the payments on the annuity. Compare the subfigures:

- In Subfigure 20.1a, each rectangle is the value of the payments until time  $t$  (the horizontal axis) times the probability of living exactly  $t$  (the vertical axis; the difference between  $F_{x}(t)$  at the top of the rectangle and at the bottom of the rectangle). This is the calculation based on the definition of expected value.
- In Subfigure 20.1b, each rectangle is the payment in the interval of time (the horizontal axis) times the probability of receiving the payment, the probability of survival to time  $t$  (the vertical axis). This is the calculation using the alternative formula.

Even the alternative formula's integral has an exponential variable in it, so it is difficult to calculate in closed form unless the survival function is exponential or uniform. So exam questions on continuous annuities will be rare and will mostly use exponential mortality, which is constant force of mortality. (Uniform mortality has not been used on exams for a long time.)

EXAMPLE 20B (Exponential mortality) A life is subject to a constant force of mortality  $\mu$ . The force of interest is  $\delta$ .

Evaluate  $\bar{a}_x$ .

SOLUTION: By now you've memorized that  $\tilde{A}_x = \mu / (\mu + \delta)$ , so you can apply formula (20.2) to immediately get

$$
\bar {a} _ {x} = \frac {1 - \frac {\mu}{\mu + \delta}}{\delta} = \frac {\frac {\delta}{\mu + \delta}}{\delta} = \frac {1}{\mu + \delta} \tag {20.6}
$$

Alternatively, you can evaluate the integral in (20.5)

$$
\bar {a} _ {x} = \int_ {0} ^ {\infty} e ^ {- \delta t} e ^ {- \mu t} d t = \frac {1}{\mu + \delta}
$$

EXAMPLE 20C (Uniform mortality) Mortality is uniformly distributed with limiting age  $\omega$ . The force of interest is  $\delta$ .

Evaluate  $\bar{a}_x$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 444 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

SOLUTION: It is not that easy to directly calculate annuities under uniform mortality. It is easier to calculate an insurance and use formula (20.2) to convert it into an annuity.

$$
\begin{array}{l}
\bar{a}_x = \frac{1 - \bar{A}_x}{\delta} \\
\bar{A}_x = \frac{\bar{a}_{\text{2}} = \pi}{\omega - x} \\
\bar{a}_x = \frac{1 - \bar{a}_{\text{2}} = \pi / (\omega - x)}{\delta} \\
= \frac{1 - (1 - v^{\omega - x}) / (\delta (\omega - x))}{\delta} \\
= \frac{1}{\delta} - \frac{1 - v^{\omega - x}}{\delta^2 (\omega - x)} \\
\end{array}
$$

## 20.2 Temporary and deferred life annuities

The random variable for an $n$-year temporary life annuity is

$$
\bar{a}_{\min(T_x, n)} = \frac{1 - v^{\min(T_x, n)}}{\delta} \tag{20.7}
$$

But $v^{\min(T_x, n)}$ is an $n$-year endowment insurance, so taking expected values on both sides, we get a nice relationship between the annuity and an endowment insurance:

$$
\bar{a}_{x: \pi} = \frac{1 - \bar{A}_{x: \pi}}{\delta} \tag{20.8}
$$

$$
\bar{A}_{x: \pi} = 1 - \delta \bar{a}_{x: \pi} \tag{20.9}
$$

![img-2.jpeg](_assets/Lesson 20 - Annuities - Continuous, Expectation/p444-i0-img-2.jpeg)

Quiz 20-1 You are given the following values:

$$
\bar{A}_{50} = 0.28 \quad \bar{A}_{50; \overline{10}} = 0.05 \quad \bar{A}_{60} = 0.46 \quad \bar{a}_{50} = 12
$$

Calculate $\bar{a}_{50; \overline{10}}$.

The random variable for an $n$-year deferred whole life annuity is

$$
v^n \bar{a}_{\max(0, T_x - n)} = \frac{v^n - v^{\max(n, T_x)}}{\delta}
$$

There is no similar concept for insurance where the maximum of two times is used, so we don't have a formula of the form (20.9) relating a deferred annuity to an insurance. However, a deferred annuity is the difference between a whole life annuity and a temporary life annuity, so that the expected values obey:

$$
n | \bar{a}_x = \bar{a}_x - \bar{a}_{x: \pi}
$$

and we can calculate the right hand side from insurances:

$$
n | \bar{a}_x = \frac{1 - \bar{A}_x}{\delta} - \frac{1 - \bar{A}_{x: \pi}}{\delta} = \frac{\bar{A}_{x: \pi} - \bar{A}_x}{\delta} \tag{20.10}
$$

A similar formula can be developed for a deferred temporary life annuity using

$$
n | \bar{a}_{x: \pi} = \bar{a}_{x: \pi + \pi} - \bar{a}_{x: \pi}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 445 -->

20.2. TEMPORARY AND DEFERRED LIFE ANNUITIES
423

The integrals for evaluating the expected present value of a temporary life annuity are:

$$
\bar {a} _ {x: \overline {{m}}} = \int_ {0} ^ {n} \bar {a} _ {\overline {{n}} t} p _ {x} \mu_ {x * t} d t + _ {n} p _ {x} \bar {a} _ {\overline {{m}}} = \int_ {0} ^ {n} v ^ {t} _ {t} p _ {x} d t
$$

If you need to integrate, you'll almost always use the latter expression.

The integrals for evaluating the expected present value of a deferred whole life annuity are

$$
{ } _ { n | } \bar { a } _ { x } = \int _ { n } ^ { \infty } ( \bar { a } _ { \overline { { n } } } - \bar { a } _ { \overline { { m } } } ) _ { t } p _ { x } \mu _ { x * t } d t = \int _ { n } ^ { \infty } v ^ { t } _ { t } p _ { x } d t
$$

Once again, you'll almost always use the latter expression.

Whole life, temporary, and deferred annuities have formulas that express their expected present value as integrals of pure endowments. The expected present value of a pure endowment is  $e^{-\left(\delta t + \int_0^t \mu_{x*n} \, \mathrm{d}n\right)}$ . In this expression, adding a constant to  $\mu_{x*t}$  has the same effect as adding a constant to  $\delta$ . Thus, for these types of annuities (whole life, temporary, deferred), adding a constant to  $\mu_{x*s}$  has the same effect as adding a constant to  $\delta$ . Adding a constant to  $\mu_{x*s}$  and subtracting the same constant from  $\delta$  will result in no change in the expected present value. This property is true even if benefits vary, but it is not true for certain-and-life annuities. It is only true for expected values, not for higher moments.

A whole life annuity can be decomposed into  $n$ -year temporary and deferred life annuities:

$$
\bar {a} _ {x} = \bar {a} _ {x: \overline {{m}}} + _ {n |} \bar {a} _ {x}
$$

and the deferred whole life annuity can be expressed as  ${}_{n|}\bar{a}_x = {}_nE_x\bar{a}_{x*n}$ , so

$$
\bar {a} _ {x} = \bar {a} _ {x: \overline {{m}}} + _ {n} E _ {x} \bar {a} _ {x * n}
$$

For constant-force mortality,  $\bar{a}_x = \bar{a}_{x + n}$  for any  $n$ . We've already computed  $\bar{a}_x = 1 / (\mu +\delta)$  in Example 20B. As a result, we have formulas for deferred and temporary annuities with constant force of mortality:

$$
{ } _ { n | } \bar { a } _ { x } = { } _ { n } E _ { x } \bar { a } _ { x } = \frac { e ^ { - ( \mu + \delta ) n } } { \mu + \delta } \tag {20.11}
$$

$$
\bar {a} _ {x: \overline {{m}}} = \bar {a} _ {x} \left(1 - _ {n} E _ {x}\right) = \frac {1 - e ^ {- (\mu + \delta) n}}{\mu + \delta} \tag {20.12}
$$

For uniform mortality, use formula (20.8) to express the annuity in terms of endowment insurances.

**EXAMPLE 20D** For (35), you are given:

i) Mortality is uniformly distributed with  $\omega = 100$ .
ii)  $\delta = 0.05$

Evaluate  $\bar{a}_{35:\overline{2m}}$

**SOLUTION:** The easier way is to use equation (20.8). The expected present value of 20-year temporary life insurance is

$$
\begin{array}{l} \bar {A} _ {3 5: 2 \overline {{m}}} ^ {\frac {1}{2}} = \frac {\bar {a} _ {2 \overline {{m}}}}{6 5} \\ = \frac {2 0}{6 5} (1 - e ^ {- 1}) \\ \end{array}
$$

and the expected present value of the pure endowment is  ${}_{20}p_{35}v^{20} = \frac{45}{65} e^{-1}$ , so

$$
\begin{array}{l} \bar {A} _ {3 5: 2 \overline {{m}}} = \frac {2 0}{6 5} (1 - e ^ {- 1}) + \frac {4 5}{6 5} e ^ {- 1} \\ = \frac {2 0}{6 5} + \frac {2 5}{6 5} e ^ {- 1}. \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 446 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

Then using equation (20.8),

$$
\begin{array}{l}
\partial_{35: \overline{201}} = \frac{1 - \bar{A}_{35: \overline{201}}}{\delta} \\
= \frac{\frac{45}{65} - \frac{25}{65} e^{-1}}{0.05} \\
= \frac{900}{65} - \frac{500}{65} e^{-1} = \boxed{11.0163}
\end{array}
$$

But as we've noted when discussing insurances, current exams almost never ask questions involving uniform mortality.

![img-3.jpeg](_assets/Lesson 20 - Annuities - Continuous, Expectation/p446-i0-img-3.jpeg)

Quiz 20-2 A continuous whole life annuity on $(x)$ makes payments at a rate of 100 per year.

You are given:

i) $\mu_{x + t} = \left\{ \begin{array}{ll} 0.03 &amp; t < 10 \\ 0.06 &amp; t \geq 10 \end{array} \right.$
ii) $\delta = 0.04$

Calculate the expected present value of this annuity.

EXAMPLE 20E A continuous deferred life annuity pays at the rate of $1.04^t$ at time $t$ starting 5 years from now. You are given:

i) $\mu_{x + t} = \left\{ \begin{array}{ll} 0.01 &amp; t < 5 \\ 0.02 &amp; t \geq 5 \end{array} \right.$
ii) $\delta = 0.07$

Calculate the expected present value of this annuity.

SOLUTION: The rate of increase in the benefit offsets $\delta$, so we calculate the deferred annuity with $\delta = 0.07 - \ln 1.04 = 0.030779$. Discounting from time 5 to time 0 uses $\mu = 0.01$. If $Y$ is the present value random variable, then

$$
\mathbf{E}[Y] = \frac{e^{-(0.01 + 0.030779)(5)}}{0.02 + 0.030779} = \boxed{16.061}
$$

20.3 $n$-year certain-and-life annuity

An $n$-year certain-and-life annuity is a sum of an $n$-year annuity-certain and an $n$-year deferred life annuity, and its expected present value may be calculated in this fashion.

EXAMPLE 20F An annuity on $(x)$ pays continuously at a rate of 1 per year until the later of the death of $(x)$ and 10 years.

You are given:

i) $\mu_{x + t} = 1 / (30 - t)$
ii) $\delta = 0.05$

Calculate the expected present value of this annuity.

SOLUTION: The 10-year certain annuity has present value

$$
\partial_{\overline{101}} = \frac{1 - e^{-0.5}}{0.05} = 7.86939
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 447 -->

20.3. n-YEAR CERTAIN-AND-LIFE ANNUITY
425

The 10-year deferred annuity will be evaluated as the difference between a whole life and a 10-year temporary life annuity, with each annuity evaluated using insurance formulas.

$$
\begin{array}{l}
\bar{a}_x - \bar{a}_{x:\overline{101}} = \frac{\bar{A}_{x:\overline{101}} - \bar{A}_x}{\delta} \\
= \frac{\bar{A}_{\overline{1}:\overline{101}} + \bar{A}_{x:\overline{101}} - \bar{A}_x}{\delta} \\
= \frac{\bar{a}_{\overline{101}}}{30\delta} + \frac{10E_x}{\delta} - \frac{\bar{a}_{\overline{301}}}{30\delta} \\
= \frac{1 - v^{10}}{30\delta^2} + \frac{2v^{10}}{3\delta} - \frac{1 - v^{30}}{30\delta^2} \\
v^{10} = e^{-0.5} = 0.606531 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_x - \bar{a}_{x:\overline{101}} = \frac{1 - 0.606531}{30(0.05^2)} + \frac{2(0.606531)}{0.15} - \frac{1 - 0.606531^3}{30(0.05^2)} \\
= 5.24626 + 8.08708 - 10.35826 = 2.97508 \\
\end{array}
$$

The expected present value of the annuity is $7.86939 + 2.97508 = \boxed{10.8445}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 448 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

Table 20.2: Summary of formulas for continuous annuities

|  Relationships between insurances and annuities  |   |
| --- | --- |
|  a_x = 1 - A_x/δ | (20.2)  |
|  A_x = 1 - δa_x | (20.3)  |
|  a_x:π = 1 - A_x:π/δ | (20.8)  |
|  A_x:π = 1 - δa_x:π | (20.9)  |
|  n|a_x = A_x:π - A_x/δ | (20.10)  |
|  General formulas for expected value  |   |
|  a_x = ∫_0∞ a_π t p_x μ_x+t dt | (20.4)  |
|  a_x = ∫_0∞ v^t t p_x dt | (20.5)  |
|  a_x:π = ∫_0n v^t t p_x dt |   |
|  n|a_x = ∫_n∞ v^t t p_x dt |   |
|  Formulas under constant force of mortality  |   |
|  a_x = 1/μ + δ | (20.6)  |
|  a_x:π = 1 - e^{-(μ+δ)n}/μ + δ | (20.11)  |
|  n|a_x = e^{-(μ+δ)n}/μ + δ | (20.12)  |
|  Formulas under constant force of mortality are frequently useful for pre-2012 exam questions, but annuity questions involving constant force of mortality are rare on current exams.  |   |
|  Relationships between annuities  |   |
|  a_x = a_x:π + nE_x a_x+n |   |
|  a_x:π = a_π + n|a_x |   |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 449 -->

EXERCISES FOR LESSON 20
427

# Exercises

![img-4.jpeg](_assets/Lesson 20 - Annuities - Continuous, Expectation/p449-i0-img-4.jpeg)

Continuous annuities with constant force of mortality and uniform mortality assumptions rarely appear on current exams. Do a few exercises, but do not spend too much time on this topic.

20.1. [CAS4-S88:22] (1 point) Which of the following is true?

1.  $\bar{A}_x = 1 - \delta \bar{a}_x$
2.  $n\left| {\bar{a}}_{x} = \frac{\bar{A}_{x} - {\bar{A}}_{x : \overline{m}}}{\delta }\right.$
3.  $A_{x} = v\bar{a}_{x} - a_{x}$

(A) 1

(B) 2

(C) 1,2

(D) 1,3

(E) 2,3

20.2. You are given:

i)  $\bar{A}_x = 0.3$
ii)  $\bar{A}_{x:\overline{2m}} = 0.4$
iii)  $i = 0.05$
iv)  $20p_{x} = 0.7$

Calculate  $\bar{a}_{x:\overline{2m}}$

20.3. [CAS4A-S96:10] (1 point) For (30), the force of mortality is constant,  $\mu = 0.03$ . The force of interest is constant, and the net single premium for a continuous whole life insurance of amount $1 at age 30 equals 0.375.

Calculate the expected present value of a whole life annuity of $1 per year payable continuously at age 30.

(A) Less than $11.25
(B) At least $11.25, but less than $11.75
(C) At least $11.75, but less than $12.25
(D) At least $12.25, but less than $12.75
(E) At least $12.75

20.4. You are given:

i)  $\bar{A}_{40} = 0.4$
ii)  $\bar{A}_{40:\overline{1m}} = 0.7$
iii) The force of interest at time  $t$ ,  $\delta_t = \begin{cases} 0.05 &amp; t \leq 10 \\ 0.04 &amp; t > 10 \end{cases}$
iv)  $10p_{40} = 0.9$

Calculate  $\bar{a}_{40}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 450 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

20.5. [3-F02:39] For a whole life insurance of 1 on $(x)$, you are given:

i) The force of mortality is $\mu_{x + t}$.
ii) The benefits are payable at the moment of death.
iii) $\delta = 0.06$
iv) $\tilde{A}_x = 0.60$

Calculate the revised expected present value of this insurance assuming $\mu_{x + t}$ is increased by 0.03 for all $t$ and $\delta$ is decreased by 0.03.

(A) 0.5
(B) 0.6
(C) 0.7
(D) 0.8
(E) 0.9

20.6. [150-F88:17] You are given:

i) $\tilde{A}_x$ and $\tilde{a}_x$ are based on force of interest $\delta$ and force of mortality $\mu_{x + t}$.
ii) $\tilde{A}_x'$ and $\tilde{a}_x'$ are based on force of interest $k + \delta$ and force of mortality $\mu_{x + t}$.
iii) $\tilde{A}_x''$ is based on force of interest $\delta$ and force of mortality $k + \mu_{x + t}$.

Determine $\tilde{A}_x^{\prime \prime} - \tilde{A}_x$

(A) $k\tilde{a}_x$
(B) $\tilde{A}_x' - \tilde{A}_x$
(C) $\tilde{A}_x' + k\tilde{a}_x'$
(D) $(k - \delta)\tilde{a}_x' + \delta \tilde{a}_x$
(E) $\delta (\tilde{a}_x - \tilde{a}_x^{\prime})$

20.7. [CAS4A-F93:11] (2 points) You are given the following values for the net single premium of a whole life insurance policy:

1. $\tilde{A}_x$ with force of mortality $\mu_x$ and constant force of interest $\delta$.
2. $\tilde{A}_x^\prime$ with $\mu_x^{\prime} = \mu_x + c$, $\delta^{\prime} = \delta$, $c$ is a constant and $c > 0$.
3. $\tilde{A}_x^{\prime \prime}$ where $\mu_x^{\prime \prime} = \mu_x$, $\delta^{\prime \prime} = \delta + c$, $c$ is the same constant as in item 2 above.

Determine which statement is true.

(A) $1. > 2. > 3$
(B) $2. > 1. > 3$
(C) $3. > 1. > 2$
(D) $2. = 3. > 1$
(E) $1. = 2. = 3$

20.8. [150-S90:1, CAS4A-S92:9] $Y$ is the present-value random variable for a benefit based on $(x)$ such that:

$$
Y = \left\{ \begin{array}{l l} \tilde{a}_{\text{图}}, &amp; 0 \leq T_x \leq n \\ \tilde{a}_{\text{图}}, &amp; T_x > n \end{array} \right.
$$

Determine $\mathbf{E}[Y]$.

(A) $\tilde{a}_{x:\text{图}}$
(B) $\tilde{a}_{x:\text{图} + n|\tilde{a}_x}$
(C) $\tilde{a}_{\text{图} + n|\tilde{a}_x}$
(D) $\tilde{a}_{\text{图}} + v^n \cdot \tilde{a}_{x + n}$
(E) $n q_x \cdot \tilde{a}_{\text{图}} + n |\tilde{a}_x$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 451 -->

EXERCISES FOR LESSON 20
429

20.9. [CAS4A-S90:9] (2 points) You are given:

i)  $\mu_{x} = 0.03$  for all  $x > 0$ .
ii)  $\bar{A}_x = 0.25$
iii)  $\delta$  is constant

Calculate  $\bar{a}_x$

(A) Less than 10.0
(B) At least 10.0, but less than 12.0
(C) At least 12.0, but less than 14.0
(D) At least 14.0, but less than 16.0
(E) At least 16.0

20.10. [150-S91:13] You are given:

i)  $\mu_{x + t} = \mu \qquad t\geq 0$
ii)  $\delta_t = \delta \qquad t\geq 0$

Which of the following is a correct expression for  $\bar{a}_{x:\overline{\Pi}}$ ?

I.  $\frac{1 - e^{-(\mu + \delta)}}{\mu + \delta^2}$
II.  $\frac{\bar{a}_{x:\overline{\Pi}} + a_{x:\overline{\Pi}}}{2}$
III.  $\frac{\bar{a}_{x:\overline{\Pi}} - a_{x:\overline{\Pi}}}{-\ln a_{x:\overline{\Pi}}}$
IV.  $\frac{1 - e^{-(\mu + \delta)}}{\ln a_{x:\overline{\Pi}}}$

(A) None
(B) I only
(C) II only
(D) III only
(E) IV only

20.11. For a continuous 30-year temporary life annuity of 1 per year on (40), you are given

i) Mortality is uniformly distributed with  $\omega = 120$
ii)  $\delta = 0$

Calculate the expected present value of this annuity.

20.12. For a continuous 10-year certain-and-life annuity of 1 per year on (50), you are given:

i) Mortality is uniformly distributed with  $\omega = 120$
ii)  $\delta = 0$

Calculate the expected present value of this annuity.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 452 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

20.13. [CAS4A-S97:5] (2 points) A retiree is offered the choice of two continuous annuities:

1. a life annuity, paying $30,000 per year
2. a life annuity with a 5-year certain period, i.e., an annuity paying benefits for life, but with a minimum payout period of 5 years.

The benefit amount for the second annuity is chosen so that the expected present value of the two annuities is the same.

$$
\delta = 0.02 \text{ and } \mu = 0.07
$$

Determine the annual benefit amount on the second annuity.

(A) Less than $26,000
(B) At least $26,000, but less than $27,000
(C) At least $27,000, but less than $28,000
(D) At least $28,000, but less than $29,000
(E) At least $29,000

20.14. [CAS4A-S97:19] (2 points) George, age 50, is considering purchasing two annuities:

- a 20-year annuity certain with an annual benefit of $10,000 payable continuously, or
- a 20-year temporary life annuity with an annual benefit of $10,000 payable continuously.

The cost for either annuity is its net single premium.

George opts for the temporary life annuity, and he invests the savings (the difference in net single premiums) immediately. George survives 20 years.

You are given that $\mu = 0.04$ and $\delta = 0.06$.

Determine the value of the invested savings after 20 years.

(A) Less than $80,000
(B) At least $80,000, but less than $105,000
(C) At least $105,000, but less than $130,000
(D) At least $130,000, but less than $155,000
(E) At least $155,000

20.15. [CAS4A-S98:17] (2 points) A man age 35 has a choice between two continuous life annuities:

1. A whole life annuity priced assuming a constant force of mortality $\mu_1 = 0.06$ and a constant force of interest $\delta_1 = 0.07$.
2. A two-year deferred whole life annuity priced assuming a constant force of mortality $\mu_2 = 0.06$ and a constant force of interest $\delta_2$.

Both annuities pay benefits at the same annual rate.

Determine $\delta_2$ such that the expected present values of the two annuities are equal.

(A) Less than 0.04
(B) At least 0.04, but less than 0.05
(C) At least 0.05, but less than 0.06
(D) At least 0.06, but less than 0.07
(E) At least 0.07

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 453 -->

EXERCISES FOR LESSON 20
431

20.16. [3-F02:4] You are given:
i) $\mu_{x + t} = 0.01, 0 \leq t < 5$
ii) $\mu_{x + t} = 0.02, 5 \leq t$
iii) $\delta = 0.06$

Calculate $\tilde{a}_x$.

(A) 12.5
(B) 13.0
(C) 13.4
(D) 13.9
(E) 14.3

20.17. [CAS4A-S93:5] (3 points) You are given the following:

$$
\delta = 0.05
$$

$$
\mu_{x} = \begin{cases}
0.05 &amp; \text{for } 0 \leq x \leq 50 \\
0.10 &amp; \text{for } 50 \leq x \leq 110
\end{cases}
$$

Determine the expected present value of a 50 year continuous temporary life annuity of 1 for an insured age 30.

(A) Less than 8.25
(B) At least 8.25, but less than 8.75
(C) At least 8.75, but less than 9.25
(D) At least 9.25, but less than 9.75
(E) At least 9.75

20.18. You are given:
i) $\delta = \begin{cases}
0.04 &amp; 0 \leq t \leq 5 \\
0.03 &amp; t > 5
\end{cases}$
ii) $\mu = 0.01$

Calculate $\tilde{a}_{x:\overline{101}}$.

20.19. For a 10-year certain-and-life annuity on $(x)$ paying at a continuous rate of 1 per year, you are given:
i) $\mu_{x + t} = \begin{cases}
0.01t &amp; t \leq 5 \\
0.05 &amp; t > 5
\end{cases}$
ii) $\delta = 0.02$

Calculate the expected present value for this annuity.

20.20. [CAS4-F82:18] Mortality is uniformly distributed with $\omega = 100$; that is, $l_{2} = l_{0}\left(1 - \frac{x}{100}\right)$.

Which of the following expressions represents $\tilde{A}_{40:\overline{101}}^1$?

(A) $\frac{\tilde{a}_{40} - v^{10}\tilde{a}_{50}}{60}$
(B) $\frac{\tilde{a}_{40:\overline{101}}}{40}$
(C) $\frac{\tilde{a}_{40:\overline{101}}}{60}$
(D) $\frac{\tilde{a}_{\overline{101}}}{60}$
(E) The correct answer is not given by (A), (B), (C), or (D).

20.21. Mortality is uniformly distributed with $\omega = 100$. The force of interest, $\delta$, is 0.05.

Calculate $\tilde{a}_{35}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 454 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

20.22. A continuous temporary life annuity on (30) pays at a rate of 10 per year for 20 years. You are given

i)  $\mu_{30 + t} = 1 / (80 - t), t < 80$
ii)  $\delta = 0.08$

Calculate the expected present value of this annuity.

20.23. [M-F05:20] For a group of lives age  $x$ , you are given:

i) Each member of the group has a constant force of mortality that is drawn from the uniform distribution on  $[0.01, 0.02]$ .
ii)  $\delta = 0.01$

For a member selected at random from this group, calculate the actuarial present value of a continuous lifetime annuity of 1 per year.

(A) 40.0

(B) 40.5

(C) 41.1

(D) 41.7

(E) 42.3

20.24. [M-F06:5] Your company sells a product that pays the cost of nursing home care for the remaining lifetime of the insured.

i) Insureds who enter a nursing home remain there until death.
ii) The force of mortality,  $\mu$ , for each insured who enters a nursing home is constant.
iii)  $\mu$  is uniformly distributed on the interval [0.5, 1].
iv) The cost of nursing home care is 50,000 per year payable continuously.
v)  $\delta = 0.045$

Calculate the actuarial present value of this benefit for a randomly selected insured who has just entered a nursing home.

(A) 60,800

(B) 62,900

(C) 65,100

(D) 67,400

(E) 69,800

Additional old SOA Exam LTAM questions: F18:8,2(a),2(b), S19:10, S20:B3(a)

Multiple choice sample questions: 5.4, 5.5

# Solutions

20.1. 1 is a well-known formula.  $\checkmark$

2 is backwards.

$$
{ } _ { n } | \bar { a } _ { x } = \bar { a } _ { x } - \bar { a } _ { x : \overline { { n } } } = \frac { ( 1 - \bar { A } _ { x } ) - ( 1 - \bar { A } _ { x : \overline { { n } } } ) } { \delta }
$$

so the order of the numerator should be reversed.  $\times$

3 is true, since

$$
\begin{array}{l} A _ {x} = 1 - d \bar {a} _ {x} \\ = 1 - (1 - v) \bar {a} _ {x} \\ = v \bar {a} _ {x} + 1 - \bar {a} _ {x} \\ = v \bar {a} _ {x} - a _ {x} \checkmark \\ \end{array}
$$

(D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 455 -->

EXERCISE SOLUTIONS FOR LESSON 20
433

20.2. We express the certain-and-life annuity as a certain annuity plus a life annuity minus a temporary annuity for the certain period.

$$
\begin{array}{l}
\bar{a}_{x: \overline{201}} = \bar{a}_{x} + \bar{a}_{\overline{201}} - \bar{a}_{x: \overline{201}} \\
\bar{a}_{x} = \frac{1 - \bar{A}_{x}}{\delta} = \frac{1 - 0.3}{\ln 1.05} = 14.347154 \\
\bar{a}_{\overline{201}} = \frac{1 - 1/1.05^{20}}{\ln 1.05} = 12.771232 \\
\bar{a}_{x: \overline{201}} = \frac{1 - \bar{A}_{x: \overline{201}}}{\delta} = \frac{1 - 0.4}{\ln 1.05} = 12.297561 \\
\bar{a}_{\overline{x: \overline{201}}} = 14.347154 + 12.771232 - 12.297561 = \boxed{14.820826}
\end{array}
$$

20.3. Back out $\delta$ from $\bar{A}_{30}$

$$
\begin{array}{l}
0.375 = \bar{A}_{30} = \frac{0.03}{0.03 + \delta} \\
\delta = 0.05
\end{array}
$$

Calculate $\bar{a}_{30}$ using equation (20.2).

$$
\bar{a}_{30} = \frac{1 - \bar{A}_{30}}{\delta} = \frac{1 - 0.375}{0.05} = \boxed{12.50} \quad \text{(D)}
$$

20.4. For the first 10 years interest is constant so $\bar{a}_{40: \overline{101}} = (1 - \bar{A}_{40: \overline{101}}) / \delta = 0.3 / 0.05 = 6$

We can value $\bar{a}_{50}$ using $\bar{A}_{50}$, since the interest rate is constant after the tenth year.

$$
\begin{array}{l}
\bar{A}_{40} = \bar{A}_{40: \overline{101}} + {}_{10}E_{40} \bar{A}_{50} \\
= \bar{A}_{40: \overline{101}} - {}_{10}E_{40} + {}_{10}E_{40} \bar{A}_{50} \\
0.4 = 0.7 + {}_{10}E_{40} (\bar{A}_{50} - 1) \\
\bar{A}_{50} = 1 - \frac{0.3}{{}_{10}E_{40}} \\
\bar{a}_{50} = \frac{1 - \bar{A}_{50}}{0.04} = \frac{7.5}{{}_{10}E_{40}}
\end{array}
$$

The original annuity $\bar{a}_{40}$ is then

$$
\bar{a}_{40} = \bar{a}_{40: \overline{101}} + {}_{10}E_{40} \bar{a}_{50} = 6 + 7.5 = \boxed{13.5}
$$

20.5. Although this is an insurance question, annuity properties play a role, so this question belongs here.

One could cheat and assume $\mu_{x + t}$ has a constant value of $\mu$, since whatever the answer to the question is, it has to work for any $\mu_{x + t}$, including the constant one. If $\mu_{x + t} = \mu$, then

$$
\begin{array}{l}
\bar{A}_{x} = \frac{\mu}{\mu + \delta} = 0.6 \\
\frac{\mu}{\mu + 0.06} = 0.6 \\
\mu = 0.09
\end{array}
$$

The revised values are $\mu' = \mu + 0.03 = 0.09 + 0.03 = 0.12$ and $\delta' = \delta - 0.03 = 0.06 - 0.03 = 0.03$, resulting in $\bar{A}_x' = 0.12 / (0.12 + 0.03) = \boxed{0.8}$. (D)

Without cheating, we should not assume $\mu_{x + t}$ is constant. As we mentioned on page 423, whole life annuities are unchanged by increasing $\mu$ and decreasing $\delta$ by the same amount. So it is logical to use the formula $\bar{A}_x = 1 - \delta \bar{a}_x$ and compare annuities instead of comparing insurances. The original insurance is $1 - \delta \bar{a}_x$. The revised insurance is $1 - (\delta - 0.03)\bar{a}_x$. In both cases, $\bar{a}_x = (1 - \bar{A}_x) / \delta = (1 - 0.60) / 0.06 = 20 / 3$. The revision to the insurance is $+0.03\bar{a}_x = 0.03(20 / 3) = 0.2$. The revised value of the insurance is $0.60 + 0.2 = \boxed{0.8}$. (D)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 456 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

20.6. You could cheat by assuming constant force of mortality and see which of the five choices works. But we will do the exercise in a general fashion.

Define $\tilde{a}_x''$ to be based on force of interest $\delta$ and force of mortality $k + \mu_{x + t}$. Then

$$
\tilde{A}_x = 1 - \delta \tilde{a}_x
$$

$$
\tilde{A}_x'' = 1 - \delta \tilde{a}_x''
$$

$$
\tilde{A}_x'' - \tilde{A}_x = \delta (\tilde{a}_x - \tilde{a}_x'')
$$

However, by the property discussed on page 423, adding a constant to the force of mortality has the same effect on a whole life annuity as adding a constant to the force of interest. So $\tilde{a}_x'' = \tilde{a}_x'$, even though $\tilde{A}_x'' \neq \tilde{A}_x'$. We conclude that

$$
\boxed{\tilde{A}_x'' - \tilde{A}_x = \delta (\tilde{a}_x - \tilde{a}_x')} \quad \text{(E)}
$$

20.7. Intuitively, increasing interest rates lowers the value of insurance and increasing mortality increases the value of insurance, so $2. > 1. > 3$. (B) But let's prove it.

First consider adding a constant to $\delta$. Since $\tilde{A}_x = \mathbf{E}[v^T]$, $\tilde{A}_x'' = \mathbf{E}[v^T e^{-cT}]$. For any two functions $g_1(t)$ and $g_2(t)$ of a random variable $T$, if $g_1(t) < g_2(t)$ always, then $\mathbf{E}[g_1(t)] < \mathbf{E}[g_2(t)]$. Here, $g_1(t) = e^{-cT} v^t$ and $g_2(t) = v^t$, and $g_1(t) < g_2(t)$ since $e^{-cT} < 1$. So $\mathbf{E}[v^T e^{-cT}] < \mathbf{E}[v^T]$ and we have proved that $\tilde{A}_x'' < \tilde{A}_x$.

Now consider adding a constant to $\mu$. For $\tilde{a}_x$, adding a constant to $\mu$ results in a lower value, since $\tilde{a}_x = \int_0^\infty v_t p_x \, \mathrm{d}t$, and adding a constant to $\mu$ lowers $p_x$. However, $\tilde{A}_x = 1 - \delta \tilde{a}_x$, so making $\tilde{a}_x$ lower results in making $\tilde{A}_x$ higher.

20.8. This is $\tilde{a}_{\overline{x:\overline{n}1}}$, and thus (C) is the correct answer.

20.9. Back out $\delta$ from $^2\tilde{A}_x$.

$$
0.25 = {}^2\tilde{A}_x = \frac{\mu}{\mu + 2\delta} = \frac{0.03}{0.03 + 2\delta}
$$

$$
\delta = 0.045
$$

$$
\tilde{a}_x = \frac{1}{\mu + \delta} = \frac{1}{0.075} = \boxed{13\frac{1}{3}} \quad \text{(C)}
$$

20.10. For expressions III and IV:

$$
\ln a_{x:\overline{\Pi}} = \ln e^{-(\mu + \delta)} = -(\mu + \delta)
$$

The correct expression for $\tilde{a}_{x:\overline{\Pi}}$ is

$$
\frac{1 - e^{-(\mu + \delta)}}{\mu + \delta}
$$

I should not have a square on $\delta$. It is only an approximation. IV is no good because of the missing negative sign in the denominator. Since $\tilde{a}_{x:\overline{\Pi}} = 1$ and $a_{x:\overline{\Pi}} = v p_x = e^{-(\mu + \delta)}$, III is correct. (D)

20.11. The question is asking for $\hat{e}_{40:\overline{30}}$. We use the methods we learned in Lesson 9. Condition on surviving 30 years. Let $Y$ be the present value random variable. Then

$$
\mathbf{E}[Y] = \mathbf{E}[Y \mid T_{40} \leq 30] \Pr(Y \leq 30) + \mathbf{E}[Y \mid T_{40} > 30] \Pr(Y > 30)
$$

Now, the expected value of $Y$ given that $T_{40} > 30$ is 30, since 30 years of payments with no interest are made. And the expected value of $Y$ given $T_{40} \leq 30$ is 15, since the average of a uniform distribution on $[0, x]$ is $x/2$. The probability of survival 30 years is $(80 - 30)/80 = 5/8$. So

$$
\mathbf{E}[Y] = \frac{3}{8}(15) + \frac{5}{8}(30) = \boxed{24\frac{3}{8}}
$$

Alternatively, you can use formula (20.5) with $v^t = 1$:

$$
\tilde{a}_{40:\overline{30}} = \int_0^{30} {}_t p_{40} \, \mathrm{d}t = \int_0^{30} \left( \frac{80 - t}{80} \right) \mathrm{d}t
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 457 -->

EXERCISE SOLUTIONS FOR LESSON 20
435

Since $(80 - t)/80$ is a straight line, the integral is the average value, assumed at $t = 15$, times the length of the integration range, 30, or $(65/80)(30) = 24\frac{3}{8}$.

20.12. As in the previous exercise, we condition on surviving 10 years, which has probability $(70 - 10)/70 = 6/7$. Let $Y$ be the present value random variable. If $T_{50} > 10$, then it is between 10 and 70, and the midpoint is 40.

$$
\begin{array}{l}
\mathbf{E}[Y] = \mathbf{E}[Y \mid T_{50} \leq 10] \Pr(T_{50} \leq 10) + \mathbf{E}[Y \mid T_{50} > 10] \Pr(T_{50} > 10) \\
= 10\left(\frac{1}{7}\right) + 40\left(\frac{6}{7}\right) = 35.7143
\end{array}
$$

20.13. The expected present value of the life annuity is $1/(\mu + \delta) = 1/(0.02 + 0.07) = 11.111111$. The expected present value of the 5-year certain-and-life annuity is

$$
\bar{a}_{\overline{x:51}} = \bar{a}_{51} + _{51}\bar{a}_x
$$

and

$$
\begin{array}{l}
\bar{a}_{51} = \frac{1 - e^{-5(0.02)}}{0.02} = 4.758129 \\
_{51}\bar{a}_x = \frac{e^{-5(0.02 + 0.07)}}{0.02 + 0.07} = 7.084757 \\
\bar{a}_{\overline{x:51}} = 4.758129 + 7.084757 = 11.842886
\end{array}
$$

So the annual benefit amount of the second annuity is

$$
\$30,000\left(\frac{11.111111}{11.842886}\right) = \$28,146.29 \tag{D}
$$

20.14. The two annuities are worth:

$$
10,000\bar{a}_{2\overline{0}1} = 10,000\left(\frac{1 - e^{-20(0.06)}}{0.06}\right) = 116,467.63
$$

$$
10,000\bar{a}_{50:2\overline{0}1} = 10,000\left(\frac{1 - e^{-(0.06 + 0.04)(20)}}{0.06 + 0.04}\right) = 86,466.47
$$

The accumulated value of the difference is then

$$
(116,467.63 - 86,466.47)e^{20(0.06)} = 99,607.36 \quad (\mathbf{B})
$$

20.15. The first annuity has present value $1/0.13$, while the second annuity has present value

$$
_{21}\bar{a}_{35} = \frac{e^{-2(0.06 + \delta_2)}}{0.06 + \delta_2} = \frac{e^{-0.12 - 2\delta_2}}{0.06 + \delta_2}
$$

One can equate the two, to get

$$
e^{-0.12 - 2\delta_2} = \frac{6}{13} + \frac{\delta_2}{0.13}
$$

Apparently the intended method of solution was trial and error, since the calculators allowed on the exam in 1998 did not have equation solvers. Trying $\delta_{2} = 0.04$ (right side higher than left side) and $\delta_{2} = 0.05$ (right side lower than left side) shows that equality occurs between these values. However, if you want to be fancy, you can estimate the solution by estimating from the first terms of a Taylor series

$$
e^{-0.12 - 2\delta_2} \approx 1 - 0.12 - 2\delta_2 = 0.88 - 2\delta_2
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 458 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

and solve

$$
0.88 - 2\delta_2 \approx \frac{6}{13} + \frac{100\delta_2}{13}
$$

$$
11.44 - 26\delta_2 \approx 6 + 100\delta_2
$$

$$
126\delta_2 \approx 5.44
$$

$$
\delta_2 \approx 0.043175 \quad (\mathbf{B})
$$

20.16. Split the annuity into 5-year temporary life and 5-year deferred and use the formulas for constant force for each. The temporary life annuity's expected present value is

$$
\bar{a}_{x:51} = \frac{1 - e^{-5(0.01 + 0.06)}}{0.01 + 0.06} = 4.21874
$$

The deferred annuity must be discounted from year 5 to year 0 using $\mu = 0.01$.

$$
_5j \bar{a}_x = \frac{e^{-5(0.01 + 0.06)}}{0.02 + 0.06} = 8.80860
$$

The answer is $4.21874 + 8.80860 = \boxed{13.0273}$. (B)

20.17. Since we're starting at age 30, the switch in mortality at age 50 is at duration 20. We'll evaluate 20-year term and deferred term annuities.

$$
\bar{a}_{30:201} = \frac{1 - e^{-(0.05 + 0.05)(20)}}{0.05 + 0.05} = 8.64665
$$

$$
_{20|30} \bar{a}_{30} = \frac{e^{-2} - e^{-2 - (0.10 + 0.05)(30)}}{0.10 + 0.05} = 0.89221
$$

$$
\bar{a}_{30:501} = 8.64665 + 0.89221 = \boxed{9.53886} \quad (\mathbf{D})
$$

20.18. Express the annuity as a 5-year temporary life annuity plus a 5-year deferred temporary life annuity.

$$
\begin{array}{l}
\bar{a}_{x:101} = \bar{a}_{x:51} + {}_5E_x \bar{a}_{x+5:51} \\
= \frac{1 - e^{-(0.01 + 0.04)5}}{0.01 + 0.04} + \frac{e^{-(0.01 + 0.04)5}(1 - e^{-(0.01 + 0.03)5})}{0.01 + 0.03} \\
= 20(1 - e^{-0.25}) + 25(e^{-0.25} - e^{-0.45}) \\
= \boxed{7.953300}
\end{array}
$$

20.19. We evaluate the 10-year certain-and-life annuity as a 10-year annuity certain plus a 10-year deferred life annuity.

$$
\bar{a}_{\overline{101}} = \frac{1 - e^{-0.02(10)}}{0.02} = 9.06346
$$

$$
\bar{a}_{x+10} = \frac{1}{0.05 + 0.02} = 14.28571
$$

$$
\begin{array}{l}
{}_{10}p_x = \exp\left(-\int_0^5 0.01t \, dt - 5(0.05)\right) \\
= e^{-0.125 - 0.25} = e^{-0.375}
\end{array}
$$

$$
{}_{10}E_x = v^{10} {}_{10}p_x = e^{-0.2} e^{-0.375} = e^{-0.575}
$$

$$
\bar{a}_{\overline{x:101}} = 9.06346 + e^{-0.575}(14.28571) = \boxed{17.1021}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 459 -->

QUIZ SOLUTIONS FOR LESSON 20
437

20.20. The mortality density function is $1/60$, so

$$
\bar{A}_{40:\overline{101}} = \int_{0}^{10} \frac{v^{t}}{60} \, \mathrm{d}t = \frac{\bar{a}_{\overline{101}}}{60} \quad \text{(D)}
$$

20.21. Calculate an insurance and use formula (20.2).

$$
\begin{array}{l}
\bar{A}_{35} = \frac{\bar{a}_{650}}{65} \\
= \frac{1 - e^{-3.25}}{65(0.05)} = 0.295762 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{35} = \frac{1 - \bar{A}_{35}}{\delta} \\
= \frac{1 - 0.295762}{0.05} = 14.084764 \\
\end{array}
$$

20.22.

$$
\begin{array}{l}
\bar{A}_{30:\overline{301}} = \frac{\bar{a}_{\overline{501}}}{80} + 20E_{30} \\
= \frac{1 - e^{-1.6}}{80(0.08)} + 0.75e^{-1.6} = 0.124704 + 0.151422 = 0.276126 \\
\end{array}
$$

$$
10\bar{a}_{30:\overline{301}} = 10\left(\frac{1 - A_{30:\overline{301}}}{\delta}\right) = \frac{10(1 - 0.276126)}{0.08} = 90.484
$$

20.23. Given $\mu$, an annuity's conditional expected present value is $\frac{1}{\mu + \delta} = \frac{1}{\mu + 0.01}$. To calculate the overall expected value, we use the double expectation theorem, formula (1.3). We calculate the expected value of the conditional expected value by integrating it over the uniform distribution on $[0.01, 0.02]$, which has density 100.

$$
\int_{0.01}^{0.02} 100\left(\frac{\mathrm{d}\mu}{\mu + 0.01}\right) = 100 \ln(\mu + 0.01)\big|_{0.01}^{0.02} = 100 (\ln 0.03 - \ln 0.02) = 40.5465 \quad \text{(B)}
$$

20.24. A continuous annuity with constant force of mortality has expected present value $1/(\mu + \delta)$. Here, we must integrate this expression, with $\delta = 0.045$, over a uniform distribution on $[0.5, 1]$. This uniform distribution has density 2, so the overall expected value is

$$
\int_{0.5}^{1} \frac{2 \, \mathrm{d}\mu}{\mu + 0.045} = 2 (\ln 1.045 - \ln 0.545)
$$

Multiplying by 50,000, we get $100,000(\ln 1.045 - \ln 0.545) = 65,099$. (C)

## Quiz Solutions

20-1. Since $\bar{A}_{50} = \bar{A}_{50:\overline{101}}^1 + 10E_{50}\bar{A}_{60}$, we have $10E_{50} = (0.28 - 0.05)/0.46 = 0.5$. Then $\bar{A}_{50:\overline{101}} = 0.05 + 0.5 = 0.55$. Also, since $\bar{A}_x = 1 - \delta\bar{a}_x$, we have $\delta = (1 - 0.28)/12 = 0.06$. Therefore

$$
\bar{a}_{50:\overline{101}} = \frac{1 - \bar{A}_{50:\overline{101}}}{\delta} = \frac{1 - 0.55}{0.06} = 7\frac{1}{2}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 460 -->

20. ANNUITIES: CONTINUOUS, EXPECTATION

20-2. Split the annuity into 10-year temporary and deferred annuities. The expected present value of the temporary life annuity is

$$
\tilde {a} _ {x: \overline {{1 0 1}}} = \frac {1 - e ^ {- (0 . 0 3 + 0 . 0 4) (1 0)}}{0 . 0 3 + 0 . 0 4} = 7. 1 9 1 6 4
$$

The expected present value of the whole life annuity at time 10 is  $1 / (\mu + \delta) = 1 / (0.06 + 0.04)$ . However, this value is discounted from time 10 to time 0 using  $\mu = 0.03$ , the force of mortality that is applicable during the first 10 years. Therefore, the expected present value of the 10-year deferred annuity is

$$
{ } _ { 1 0 | } \tilde { a } _ { x } = \frac { e ^ { - ( 0 . 0 3 + 0 . 0 4 ) ( 1 0 ) } } { 0 . 0 6 + 0 . 0 4 } = 4 . 9 6 5 8 5
$$

The whole life annuity's expected present value is  $100(7.19164 + 4.96585) = \boxed{1215.75}$ .

![img-5.jpeg](_assets/Lesson 20 - Annuities - Continuous, Expectation/p460-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
