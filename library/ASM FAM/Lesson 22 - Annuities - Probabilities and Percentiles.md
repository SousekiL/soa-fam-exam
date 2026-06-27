<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 22 Annuities: Probabilities and Percentiles -->



<!-- page 491 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 22

# Annuities: Probabilities and Percentiles

Reading: Not directly covered in Actuarial Mathematics for Life Contingent Risks 2nd edition

Even though this material is not covered by Actuarial Mathematics for Life Contingent Risks, it is important since it fulfills learning outcome 9b. The three sample questions listed at the end of the lesson are annuity probability questions. While there are no sample questions on percentiles, I see no reason they couldn't ask them.

## 22.1 Probabilities for continuous annuities

Unlike insurances, annuity random variables always increase as a function of survival time. They are always monotonically increasing. The longer one lives, the more annuity payments one receives. Therefore, to calculate the probability that the present value of an annuity Y is less than something, you calculate the probability that $T_{x}$ is less than something. The probability that the present value of an annuity is less than a value corresponds to the probability that $T_{x}$ is less than some value. An algebraic method for relating the distribution of Y to the distribution of $T_{x}$ is shown in Table 22.1. But it is easier to reason out the relationship for each problem. To reason out the relationship, it may help to graph Y on $T_{x}$ to get a better feel for what is going on. The graphs of Figure 22.1 graph Y on $T_{x}$ for the four standard annuities.

Most exam questions will be on whole life annuities or deferred life annuities.

**EXAMPLE 22A** For a continuous whole life annuity on (40):

i) Y is the present value random variable of the annuity.
ii) The probability of survival for (40) is

$$
{}_t p_{40} = \left(\frac{60 - t}{60}\right)^{0.5}
$$

iii) $\delta = 0.05$

Calculate $\operatorname{Pr}(Y \leq 10)$.

**SOLUTION**: Based on Figure 22.1a, $Y \leq 10$ means $T_{x} \leq t$ in that figure, which means we want ${}_t q_{40}$ for the $t$ satisfying $\tilde{a}_{\tilde{t}\tilde{l}} = 10$. Solve for $t$:

$$
\begin{array}{l}
\tilde{a}_{\tilde{t}\tilde{l}} = 10 \\
\frac{1 - v^t}{0.05} = 10 \\
1 - v^t = 0.5 \\
t = -\frac{\ln 0.5}{\delta} = \frac{\ln 2}{0.05} = 13.8629 \\
\end{array}
$$

The desired probability is

$$
{}_t q_{40} = 1 - \left(\frac{60 - 13.8629}{60}\right)^{0.5} = \boxed{0.1231}
$$

As with probabilities and percentiles for insurances, if mortality is exponential, you can skip logging, because you'll end up exponentiating back. If $\operatorname{Pr}(T_x > y) = e^{-\mu y}$, then $\operatorname{Pr}(v^{T_x} < v^y) = e^{-\mu y}$, and $v^y = e^{-\delta y}$, so $\operatorname{Pr}(v^{T_x} < u) = u^{\mu/\delta}$.

469



<!-- page 492 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

![img-0.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p492-i0-img-0.jpeg)
(a) Whole life annuity

![img-1.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p492-i1-img-1.jpeg)
(b) 10-year temporary life annuity

![img-2.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p492-i2-img-2.jpeg)
(c) 10-year deferred life annuity
Figure 22.1: Graphs of  $Y$  on  $T_{x}$ , assuming  $\delta = 0.05$

![img-3.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p492-i3-img-3.jpeg)
(d) 10-year certain-and-life annuity

EXAMPLE 22B For a continuous whole life annuity on (40):

i)  $Y$  is the present value random variable of the annuity.
ii)  $\mu_{40 + t} = 0.02$  for all  $t > 0$ .
iii)  $\delta = 0.04$

Calculate  $\operatorname{Pr}(Y > 16)$ .

SOLUTION: We need  $_{t}p_{40}$  where  $t$  satisfies  $\tilde{a}_{\Pi} = 16$ .

$$
\frac {1 - v ^ {t}}{0 . 0 4} = 1 6
$$

$$
1 - v ^ {t} = 0. 6 4
$$

$$
v ^ {t} = 0. 3 6
$$

$$
e ^ {- 0. 0 4 t} = 0. 3 6
$$

Then  $\operatorname{Pr}(Y > 16) = e^{-\mu t} = e^{-0.02t}$ , the square root of  $e^{-0.04t}$ , or  $\boxed{0.6}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 493 -->

22.2. DISTRIBUTION FUNCTIONS OF ANNUITY PRESENT VALUES
471

Table 22.1: Expressing $F_Y(y)$ in terms of $F_x(t)$

For the continuous whole life annuity present-value random variable $Y$, you can relate $F_Y(y)$ to $F_x(t)$ as follows:

$$
\begin{array}{l}
F_Y(y) = \Pr(Y \leq y) \\
= \Pr\left(\frac{1 - v^{T_x}}{\delta} \leq y\right) \\
= \Pr(v^{T_x} \geq 1 - \delta y) \\
= \Pr\left(T_x \ln v \geq \ln(1 - \delta y)\right) \\
= \Pr\left(-T_x \delta \geq \ln(1 - \delta y)\right) \\
= \Pr\left(T_x \leq -\frac{\ln(1 - \delta y)}{\delta}\right) \\
= F_x\left(-\frac{\ln(1 - \delta y)}{\delta}\right)
\end{array}
$$

EXAMPLE 22C ☑ For a continuous whole life annuity on $(x)$, $\mu_x = \mu$ is constant.

Derive a formula for the probability that the present value of the payments will be greater than the expected present value.

SOLUTION: We want the probability of the event $\tilde{a}_{\overline{T_x}1} > \tilde{a}_x = 1 / (\mu + \delta)$, equivalent to:

$$
\begin{array}{l}
\frac{1 - e^{-\delta t}}{\delta} > \frac{1}{\mu + \delta} \\
e^{-\delta t} < 1 - \frac{\delta}{\mu + \delta} = \frac{\mu}{\mu + \delta}
\end{array}
$$

The probability of this event is $e^{-\mu t}$, or $\left(\frac{\mu}{\mu + \delta}\right)^{\mu/\delta}$.

![img-4.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p493-i0-img-4.jpeg)

Quiz 22-1 ☑ For a continuous 10-year deferred life annuity on (70):

i) $Y$ is the present value random variable of the annuity.
ii) $\mu_{70 + t} = 0.02$ for all $t > 0$.
iii) $\delta = 0.03$

Calculate $\operatorname{Pr}(Y > 5)$.

## 22.2 Distribution functions of annuity present values

The distribution function for a continuous annuity present-value random variable $Y$, in other words the function $F_Y(y) = \operatorname{Pr}(Y \leq y)$, will depend on mortality and interest. Typical patterns are shown in Figures 22.2 and 22.3. Let's discuss these patterns so that you'll understand them.

For a continuous whole life annuity, the present value of the annuity keeps increasing as the annuitant lives longer. However, the present value of later payments is less than the present value of earlier payments. For example, it may take six years to accumulate a present value of 5, but fourteen years to accumulate a present value of 10.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 494 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

If  $T_{x}$  were uniformly distributed, then in this case  $F_{Y}(10) = (14 / 6)F_{Y}(5)$ , so the distribution function grows more rapidly for higher values. However,  $T_{x}$  is not uniform for realistic mortality. As a result,  $F_{Y}(y)$  decelerates for high  $y$ . Figure 22.2a has a typical pattern.

Now let's discuss the distribution function of the present-value random variable  $\tilde{Y}_{x:\mathfrak{m}}$  of a continuous  $n$ -year temporary life annuity. The probability of  $\tilde{Y}_{x:\mathfrak{m}} \leq y$  is the same as the corresponding probability of a whole-life annuity random variable if  $y < \tilde{a}_{\mathfrak{m}}$ . However,  $\tilde{Y}_{x:\mathfrak{m}}$  can never be worth more than  $\tilde{a}_{\mathfrak{m}}$  no matter how long ( $x$ ) lives. So the distribution function rises to  $nq_{x}$  at  $y = \tilde{a}_{\mathfrak{m}}$  and then jumps to 1. Figure 22.2b has a typical pattern for a 15-year temporary life annuity.

Now let's discuss the distribution function of the present-value random variable  $n| \tilde{Y}_x$  of a continuous  $n$ -year deferred life annuity. This annuity pays nothing when  $T_x \leq n$ , and its present value is the present value of a whole-life annuity minus the value of an  $n$ -year temporary annuity if  $T_x > n$ . Accordingly, the probability of 0 is  $nq_x$  and  $F(0) = nq_x$ . The graph jumps to  $nq_x$  at 0 and afterwards is parallel to the graph of a whole life annuity shifted left by  $\tilde{a}_{\mathfrak{m}}$ . See Figure 22.3a for a typical pattern for a 15-year deferred life annuity.

Finally let's discuss the distribution function of the present value random variable  $\tilde{Y}_{x:\mathfrak{m}}$  of a continuous  $n$ -year certain and life annuity. This random variable is never less than  $\tilde{a}_{\mathfrak{m}}$ , because an  $n$ -year annuity-certain is guaranteed. If  $T_{x} > n$ , then  $Y_{x:\mathfrak{m}}$  is the same as  $Y$ , the random variable for a whole-life annuity. So the graph of the distribution function is 0 up to  $\tilde{a}_{\mathfrak{m}}$ , then jumps to  $nq_{x}$ , then is the same as the graph of  $Y$  to the right of that point. Figure 22.3b has a typical pattern of a 15-year certain and life annuity.

# 22.3 Probabilities for discrete annuities

I am using the term "discrete" annuity to mean an annuity that is not continuous. So we're discussing annuities-due and annuities-immediate.

For discrete annuities, the solution may begin with the methods discussed for continuous annuities, but then you must round the answer to an integer in a way consistent with what the question is asking for.

EXAMPLE 22D For a whole life annuity-due on (50):

i)  $Y$  is the present value random variable.
ii) Mortality follows the Standard Ultimate Life Table.
iii)  $d = 0.04$

Calculate  $\operatorname{Pr}(Y > 10)$ .

![img-5.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p494-i0-img-5.jpeg)
(a) Whole life annuity.  $F_{Y}(y)$  hits 1 at  $1 / \delta = 20$
Figure 22.2: Life annuity distribution functions—Part I. Assumes  $\delta = 0.05$

![img-6.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p494-i1-img-6.jpeg)
(b) 15-year temporary life annuity. Vertical part of graph occurs at  $\tilde{a}_{(\overline{\mathfrak{m}})} = 10.55267$ . At that point,  $F_{Y}(10.55267^{-}) = _{15}q_{x} = 0.11750$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 495 -->

22.3. PROBABILITIES FOR DISCRETE ANNUITIES

![img-7.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p495-i0-img-7.jpeg)
(a) 15-year deferred life annuity.  $F_{Y}(0) = 15q_{x} = 0.11750$ , and the graph hits 1 at  $\frac{1}{6} - \bar{a}_{\overline{151}} = 9.44733$ .
Figure 22.3: Life annuity distribution functions—Part II. Assumes  $\delta = 0.05$

![img-8.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p495-i1-img-8.jpeg)
(b) 15-year certain &amp; life annuity. The vertical part of the graph is at  $y = \bar{a}_{\overline{151}} = 10.55267$ , and  $F_{Y}(10.55267) = _{15}q_{x} = 0.11750$ .

SOLUTION:  $Y$  is  $\bar{a}_{\overline{K_{50} + 1}}$ , and we must compute the probability that this annuity has present value greater than 10.

$$
\frac {1 - v ^ {K _ {5 0} + 1}}{0 . 0 4} > 1 0
$$

$$
v ^ {K _ {5 0} + 1} <   0. 6
$$

$$
K _ {5 0} + 1 > - \frac {\ln 0 . 6}{\delta}
$$

and  $\delta = \ln (1 + i) = \ln \left(1 + d / (1 - d)\right) = \ln (1 + 1 / 24) = 0.040822$ . So  $K_{50} + 1 > -(1\ln 0.6) / 0.040822 = 12.51$ . So when  $K_{50} \geq 12$ , the annuity's present value is greater than 10. From the Standard Ultimate Life Table

$$
{ } _ { 1 2 } p _ { 5 0 } = \frac { l _ { 6 2 } } { l _ { 5 0 } } = \frac { 9 5 , 9 4 0 . 6 0 } { 9 8 , 5 7 6 . 3 7 } = \boxed { 0 . 9 7 3 3 }
$$

Many old exam questions ask for the probability that the sum of the annuity payments not discounted at interest is greater than the expected present value.

EXAMPLE 22E For a whole life annuity-immediate on (55):

i)  $\mu_{55 + t} = 1 / (50 - t)$  for  $0 < t < 50$
ii)  $i = 0.06$

Calculate the probability that the sum of the payments on the annuity is greater than the expected present value of the annuity.

SOLUTION: Let's calculate the expected present value of the annuity. Since mortality is uniform, it is easier to work with insurances.

$$
\begin{array}{l} A _ {5 5} = \frac {a _ {\overline {{5 1 5}}}}{5 0} \\ = \frac {1 - v ^ {5 0}}{5 0 (0 . 0 6)} = \frac {1 - 1 / 1 . 0 6 ^ {5 0}}{3} = 0. 3 1 5 2 3 7 \\ \end{array}
$$

$$
\bar {a} _ {5 5} = \frac {1 - 0 . 3 1 5 2 3 7}{0 . 0 6 / 1 . 0 6} = 1 2. 0 9 7 5
$$

$$
a _ {5 5} = 1 2. 0 9 7 5 - 1 = 1 1. 0 9 7 5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 496 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

The payments are greater if there are at least 12 payments, or if (55) survives 12 years. But $_{12}p_{55} = (50 - 12) / 50 = 0.76$.

![img-9.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p496-i0-img-9.jpeg)

Quiz 22-2 For a 10-year certain-and-life annuity-due on (60):

i) $\mu_{60 + t} = 1 / (40 - t)$ for $0 < t < 40$
ii) $i = 0.05$

Calculate the probability that the sum of the payments on the annuity is greater than the expected present value of the annuity.

## 22.4 Percentiles

Since annuities monotonically increase in value as survival time increases, calculating an annuity percentile reduces to calculating the percentile of $T_{x}$ and then calculating $\tilde{a}_{T_x}$ for that value.

EXAMPLE 22F A continuous whole life annuity on (40) pays at a rate of 2 per year until age 65 and 1 per year thereafter. You are given:

i) $Y$ is the present value random variable for the annuity.
ii) $\mu_{40 + t} = 0.01\sqrt{t}$
iii) $\delta = 0.05$

Determine the third quartile of $Y$.

SOLUTION: We need the third quartile for $T_{40}$, the $t$ for which $_{t}q_{x} = 0.75$, or $_{t}p_{x} = 0.25$.

$$
\begin{array}{l}
\int_{0}^{t} 0.01 \sqrt{u} \, \mathrm{d}u = (0.02/3) t^{3/2} \\
\quad_{t} p_{40} = \exp \left(-0.02 t^{3/2} / 3\right) = 0.25 \\
\frac{0.02 t^{3/2}}{3} = -\ln 0.25 \\
t = \left(\frac{-3 \ln 0.25}{0.02}\right)^{2/3} = 35.09925 \\
\end{array}
$$

The value of the annuity-certain paying 2 per year for 25 years and 1 per year from $t = 25$ to $t = 35.09925$ is

$$
\frac{1 - e^{-0.05(25)}}{0.05} + \frac{1 - e^{-0.05(35.09925)}}{0.05} = 14.2699 + 16.5417 = \boxed{30.8116}
$$

For annuities with annual (instead of continuous) payments, you can determine $\pi_{T_x}^p$, the $100p^{\text{th}}$ percentile of $T_x$, and then calculate the present value of an annuity-certain for someone who dies at time $\pi_{T_x}^p$.

EXAMPLE 22G An annuity-due on (35) pays 1 per annum until age 65, and then 2 per annum starting on the $65^{\text{th}}$ birthday. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate the 60th percentile of the present value of this annuity.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 497 -->

22.4. PERCENTILES
475

SOLUTION: Let's determine the 60th percentile of survival. We need $t$ such that

$$
\begin{array}{l}
t q_{35} = 0.6 \\
1 - \frac{l_{35 + t}}{l_{35}} = 0.6 \\
\frac{l_{35 + t}}{l_{35}} = 0.4 \\
l_{35 + t} = 0.4 l_{35}
\end{array}
$$

Looking up the Standard Ultimate Life Table, $l_{35} = 99,556.75$, so that $0.4(99,556.75) = 39,822.70$. Then $l_{90} = 41,841.05$ and $l_{91} = 37,618.56$, so the $60^{\text{th}}$ percentile is somewhere between ages 90 and 91. Therefore the $60^{\text{th}}$ percentile of the annuity-due will be the annuity-certain that makes all payments up to and including the one at age 90. The present value of that is

$$
\begin{array}{l}
\bar{a}_{501} + 2_{301} \bar{a}_{261} = \frac{1 - (1/1.05)^{30}}{0.05/1.05} + \left(\frac{2}{1.05^{30}}\right) \left(\frac{1 - (1/1.05)^{26}}{0.05/1.05}\right) \\
= 16.1411 + 0.462755(15.0939) = \boxed{23.126}
\end{array}
$$

EXAMPLE 22H For a whole life annuity-immediate, you are given:

i) $S_0(x) = 1 - x / 105, x \leq 105$
ii) $i = 0.04$

Calculate the amount of time (45) must live so that the present value of annuity benefits exceeds the expected present value of the annuity.

SOLUTION: The expected present value of a whole life insurance with benefits paid at the end of the year of death is

$$
\begin{array}{l}
A_x = \frac{1}{60} \sum_{t=1}^{60} \frac{1}{1.04^t} \\
= \left(\frac{1}{60}\right) \left(\frac{1 - 1/1.04^{60}}{0.04}\right) = 0.377058
\end{array}
$$

Therefore

$$
a_x = \frac{1 - (1 + i) A_x}{i} = \frac{1 - 1.04(0.377058)}{0.04} = 15.19649
$$

We want the present value of a $t$-year annuity immediate certain to exceed 15.19649.

$$
\begin{array}{l}
a_{\overline{11}} > 15.19649 \\
\frac{1 - (1/1.04)^t}{0.04} > 15.19649 \\
1 - \left(\frac{1}{1.04}\right)^t > 0.60789 \\
1.04^t > 2.55011 \\
t \ln 1.04 > \ln 2.55011 \\
t > 23.8684
\end{array}
$$

Therefore, (45) must live at least 24 years, to the $69^{\text{th}}$ birthday.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 498 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

Table 22.2: Summary of formulas and concepts for this lesson

|  Probabilities and Percentiles  |
| --- |
|  ·To calculate a probability for an annuity, calculate the t for which āt has the desired property. Then calculate the probability t is in that range.  |
|  ·To calculate a percentile of an annuity, calculate the percentile of Tx, then calculate āTx1.  |
|  ·Some adjustments may be needed for discrete annuities or non-whole-life annuities, as discussed in the lesson.  |
|  ·If forces of mortality and interest are constant, then the probability that the present value of payments on a continuous whole life annuity will be greater than its expected present value is  |
|  Pr(āTx1 > āx) = (μ/μ + δ)μ/δ  |

![img-10.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p498-i0-img-10.jpeg)

Quiz 22-3 For a 10-year temporary life annuity-due on (40),

i)  $Y$  is the present value random variable.
ii) Mortality is uniformly distributed with  $\omega = 120$ .
iii)  $i = 0.06$

Calculate the  $25^{\mathrm{th}}$  percentile of this annuity.

# Exercises

# Probabilities

22.1. [150-S98:15] For a 5-year certain-and-life annuity of 1 on  $(x)$ , payable continuously, you are given:

i)  $Y$  is the present-value random variable.
ii)  $F_{Y}$  is the distribution function for  $Y$
iii)  $\mu_{x + t} = 0.01$ $t\geq 0$
iv)  $\delta = 0.04$

Calculate  $F_{Y}(30) - F_{Y}(5)$ .

(A) 0.71

(B) 0.88

(C) 0.91

(D) 0.95

(E) 1.00

22.2. [150-S88:12] A 10-year deferred life annuity-due of 1 per annum is issued to (50).

You are given:

i) Mortality is uniformly distributed with  $\omega = 100$
ii)  $i = 0$

Calculate the probability that the sum of the payments made under the annuity will exceed the expected present value, at issue, of the annuity.

(A) 0.46

(B) 0.48

(C) 0.50

(D) 0.52

(E) 0.54

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 499 -->

EXERCISES FOR LESSON 22
477

22.3. [150-S91:12] For a 10-year deferred life annuity-due of 1 per year on (60), you are given:
i) Mortality is uniformly distributed with $\omega = 100$.
ii) $i = 0$

Calculate the probability that the sum of the payments made under the annuity will exceed the expected present value, at issue, of the annuity.

(A) 0.475
(B) 0.500
(C) 0.525
(D) 0.550
(E) 0.575

22.4. [3-F02:31] For a 20-year deferred whole life annuity-due of 1 per year on (45), you are given:
i) $l_{x} = 10(105 - x), 0 \leq x \leq 105$
ii) $i = 0$

Calculate the probability that the sum of the annuity payments actually made will exceed the actuarial present value at issue of the annuity.

(A) 0.425
(B) 0.450
(C) 0.475
(D) 0.500
(E) 0.525

22.5. $Y$ is the present value of a 10-year deferred 30-year temporary life annuity-immediate on (30). You are given:
i) Mortality is uniformly distributed with $\omega = 100$.
ii) $i = 0$

Calculate the probability that the sum of the payments will exceed $\mathbf{E}[Y]$.

22.6. For an increasing whole life annuity-due on (40) paying $k$ at the beginning of every year $k$ for $k \geq 1$, you are given:
i) Mortality is uniformly distributed with $\omega = 120$.
ii) $i = 0$
iii) $\sum_{j=1}^{n} j^{2} = n(n + 1)(2n + 1)/6.$

Calculate the probability that the sum of the annuity payments actually made will exceed the expected present value at issue of the annuity.

22.7. For a 10-year deferred whole life annuity-due paying 1 per year on (40), you are given:
i) $\mu_{40 + t} = 0.01$
ii) $i = 0$

Calculate the probability that the sum of the annuity payments actually made will exceed the expected present value at issue of the annuity.

22.8. [150-83-96:12] For a 5-year deferred whole life annuity-due of 1 on $(x)$, you are given:
i) $\mu_{x + t} = 0.01, t \geq 0$
ii) $i = 0.04$
iii) $\bar{a}_{x:51} = 4.542$
iv) The random variable $S$ denotes the sum of the annuity payments.

Calculate $\operatorname{Pr}(S > s_i \bar{a}_x)$.

(A) 0.81
(B) 0.82
(C) 0.83
(D) 0.84
(E) 0.85

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 500 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

22.9. Y is the present value random variable for a continuous 10-year temporary life annuity on $(x)$. You are given:

i) $\mu_{x + t} = 0.02$ for all $t$
ii) $\delta = 0.04$

Calculate the probability that total payments on this annuity will exceed $\mathbf{E}[Y]$.

22.10. Y is the present value of a whole life annuity—due on (20). You are given:

i) $\mu_{20 + t} = 1 / (80 - t), t < 80$
ii) $i = 0.06$

Calculate the probability that the sum of the payments will exceed $\mathbf{E}[Y]$.

22.11. Kira purchases a 3-year deferred whole life annuity with continuous payments.

You are given:

i) $\mu_{x} = 0.02$ for all $x$
ii) $\delta = 0.05$

Calculate the probability that the present value of the payments on this annuity will exceed the expected present value of the annuity.

Use the following information for questions 22.12 through 22.15:

You are given:

i) $\delta = 0.05$
ii) Mortality is uniformly distributed with $\omega = 100$

22.12. [150-S98:31] Calculate $\hat{A}_{35}$.

(A) 0.1536
(B) 0.1597
(C) 0.1648
(D) 0.1701
(E) 0.1755

22.13. [150-S98:32] Calculate $\tilde{a}_{35}$.

(A) 14.08
(B) 14.57
(C) 14.96
(D) 15.35
(E) 15.74

22.14. [150-S98:33] Calculate $\Pr (\tilde{a}_{\overline{T_{35}}}] > \tilde{a}_{35})$.

(A) 0.54
(B) 0.59
(C) 0.63
(D) 0.65
(E) 0.69

22.15. [150-S98:34] Calculate $\mathrm{Var}(\tilde{a}_{\overline{T_{35}}})$.

(A) 24
(B) 26
(C) 28
(D) 30
(E) 32

22.16. [3-S00:39] For a continuous whole life annuity of 1 on $(x)$:

i) $T_{x}$, the future lifetime of $(x)$, follows a constant force of mortality 0.06.
ii) The force of interest is 0.04.

Calculate $\operatorname{Pr}(\tilde{a}_{\overline{T_x}} > \tilde{a}_x)$.

(A) 0.40
(B) 0.44
(C) 0.46
(D) 0.48
(E) 0.50

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 501 -->

EXERCISES FOR LESSON 22
479

22.17. [CAS4A-F93:8] (3 points) You are given that $(x)$ is subject to a constant force of mortality, $\mu_{x} = 0.06$, and that the force of interest is also a constant, $\delta = 0.04$. $T_{x}$ is the time until death random variable.

Calculate the probability that $\tilde{a}_{\overline{T_x} ]} > 1.50\tilde{a}_x$.

(A) Less than 0.20
(B) At least 0.20, but less than 0.40
(C) At least 0.40, but less than 0.60
(D) At least 0.60, but less than 0.80
(E) At least 0.80

22.18. [150-F97:26] You are given:

i) $\mu_{x + t} = 0.01, t \geq 0$
ii) $\delta = 0.05$
iii) $T_{x}$ is the future lifetime of $(x)$.

Calculate the probability that $\tilde{a}_{\overline{T_x} ]}$ will exceed $\tilde{a}_x\cdot \overline{200}$

(A) 0.70
(B) 0.77
(C) 0.84
(D) 0.91
(E) 0.98

22.19. [M-S05:26] You are given:

i) $\mu_{x + t} = 0.03, t \geq 0$
ii) $\delta = 0.05$
iii) $T_{x}$ is the future lifetime random variable.
iv) $g$ is the standard deviation of $\tilde{a}_{\overline{T_x} ]}$

Calculate $\operatorname*{Pr}(\tilde{a}_{\overline{T_x}]} > \tilde{a}_x - g)$

(A) 0.53
(B) 0.56
(C) 0.63
(D) 0.68
(E) 0.79

## Percentiles

22.20. $Y$ is the present value random variable for a continuous whole life annuity on (60). You are given:

i) $S_0(x) = 1 - x / 110, x \leq 110.$
ii) $\delta = 0.06$

Calculate the $90^{\mathrm{th}}$ percentile of $Y$.

22.21. You are given:

i) $Y$ is the present value random variable for a whole life annuity-due.
ii) $q_{x} = 0.1$ for all $x$.
iii) The force of mortality is constant.
iv) $i = 0.05$

Calculate the $60^{\mathrm{th}}$ percentile of $Y$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 502 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

22.22. [CAS4A-S96:12] (2 points) A life, age $x$, wants to fund a life annuity with a deposit of amount $P$. This life is subject to a constant force of mortality, $\mu = 0.06$. $\delta = 0.08$.

Determine $P$ such that the probability is $95\%$ that $P$ will be sufficient to fund a life annuity of $100 per year payable continuously.

(A) Less than $1,000
(B) At least $1,000, but less than $1,100
(C) At least $1,100, but less than $1,200
(D) At least $1,200, but less than $1,300
(E) At least $1,300

22.23. You are given:

i) $\mu_{x} = 0.01$ for all $x$.
ii) $\delta = 0.045$

Let $Y$ be the present value random variable for a 5-year deferred continuous life annuity.

Calculate the median of $Y$.

22.24. A 20-year deferred whole life annuity on $(x)$ pays 1 per year continuously. If $(x)$ dies within 20 years, the net single premium for the annuity with interest accumulated at $\delta = 0.06$ is refunded.

You are given:

i) $\mu_{x + t} = 0.02$ for all $t > 0$.
ii) $\delta = 0.06$
iii) $Y$ is the present value random variable for the annuity.

Determine the median of $Y$.

22.25. [M-F06:33] You are given:

i) $Y$ is the present value random variable for a continuous whole life annuity of 1 per year on (40).
ii) Mortality follows $S_0(t) = 1 - \frac{t}{120}$, $0 \leq t \leq 120$.
iii) $\delta = 0.05$

Calculate the $75^{\text{th}}$ percentile of the distribution of $Y$.

(A) 12.6
(B) 14.0
(C) 15.3
(D) 17.7
(E) 19.0

Additional old SOA Exam LTAM questions: F18:2(e)

Multiple choice sample questions: 5.1, 5.8, 5.10

# Solutions

22.1. We must calculate the probability that the present value of the annuity is between 5 and 30, or $\operatorname{Pr}(5 < Y \leq 30) = \operatorname{Pr}(Y \leq 30) - \operatorname{Pr}(Y \leq 5)$. Note that a perpetuity would have present value $\frac{1}{\delta} = 25$, so the present value is always less than 30, and $\operatorname{Pr}(Y \leq 30) = 1$. Hence we need

$$
1 - \Pr (Y \leq 5) = \Pr (Y > 5)
$$

The annuity would have present value less than 5 if death occurs during the certain period, so the probability of the present value being greater than 5 is less than 1. We need the time $t$ such that the present value of the annuity is

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 503 -->

EXERCISE SOLUTIONS FOR LESSON 22
481

exactly 5, or $t$ such that $\tilde{a}_{\Pi} = 5$, and then the answer will be $_{t}p_{x} = e^{-0.01t}$.

$$
\begin{array}{l}
\frac{1 - v^{t}}{\delta} = 5 \\
1 - e^{-0.04t} = 5\delta = 0.2 \\
e^{-0.04t} = 0.8 \\
_{t}p_{x} = e^{-0.01t} \\
= 0.8^{0.25} = \boxed{0.9457} \quad \text{(D)}
\end{array}
$$

22.2. With an interest rate of zero, the annuity-due's expected present value is the expected sum of its payments. If (50) lives less than 10 years, that is 0, and if (50) lives more than 10 years, the average number of payments is 20.5, since it ranges uniformly from 1 to 40, so the average is the midpoint or 20.5. Therefore, the expected sum of the payments is

$$
_{10}q_{50}(0) + _{10}p_{50}(20.5) = 0.8(20.5) = 16.4
$$

To exceed this, 17 payments are needed. To get 17 payments, the annuitant must live beyond age 76. The probability of that, $_{26}p_{50}$, is $\boxed{0.48}$. (B)

22.3. Virtually the same as the previous question.

With an interest rate of zero, the annuity-due's expected present value is the expected sum of its payments. If (60) lives less than 10 years, that is 0, and if (60) lives more than 10 years, the average number of payments is 15.5, since it ranges uniformly from 1 to 30, so the average is the midpoint or 15.5. Therefore, the expected sum of the payments is

$$
_{10}q_{60}(0) + _{10}p_{60}(15.5) = 0.75(15.5) = 11.625
$$

To exceed this, 12 payments are needed. To get 12 payments, the annuitant must live beyond age 81. The probability of that, $_{21}p_{60}$, is $19/40 = \boxed{0.475}$. (A)

22.4. With an interest rate of zero, the annuity-due's expected present value is the expected sum of its payments. If (45) lives less than 20 years, that is 0, and if (45) lives more than 20 years, the average number of payments is 20.5, since it ranges uniformly from 1 to 40, so the average is the midpoint or 20.5. Therefore, the expected sum of the payments is

$$
_{20}q_{45}(0) + _{20}p_{45}(20.5) = (2/3)(20.5) = \frac{41}{3}
$$

To exceed this, 14 payments are needed. To get 14 or more payments requires living at least to age $45 + 20 + 14 - 1 = 78$, or 33 years, and the probability of that is $(60 - 33)/60 = \boxed{0.45}$. (B)

22.5. First calculate the expected sum of payments. The probability of 0 (survival less than 11 years) is $11/70$. The probability of 30 (survival at least 40 years) is $3/7$. Otherwise, the payment is between 1 and 29, average 15, with probability $29/70$. So

$$
\mathbf{E}[Y] = (29/70)(15) + (3/7)(30) = 19.07143
$$

To achieve 20 payments, the annuitant must survive 30 years. The probability of that is $\boxed{4/7}$.

22.6. The expected sum of the payments on the annuity is

$$
\begin{array}{l}
\sum_{k=1}^{80} \frac{k(81 - k)}{80} = \frac{81\sum_{k=1}^{80} k - \sum_{k=1}^{80} k^2}{80} \\
= \frac{81(80)(81)/2 - (80)(81)(161)/6}{80} = 1107
\end{array}
$$

We want $k(k + 1)/2 > 1107$. Rather than solving a quadratic, it's easier to do this by estimating $k^2 > 2(1107)$ so $k > 47$. Trying $k = 47$ gets $(47)(48)/2 = 1128$, so 47 payments exceed 1107 and 46 payments doesn't. So the desired probability is $_{46}p_{40} = (80 - 46)/80 = \boxed{0.425}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 504 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

22.7. The expected present value of the deferred annuity is,

$$
\sum_{k=10}^{\infty} e^{-0.01k} = \frac{e^{-0.1}}{1 - e^{-0.01}} = 90.937
$$

The probability of more than 90 payments is the probability of surviving 100 years, or $e^{-0.01(100)} = 0.3678$.

22.8. Calculate $\bar{a}_x$

$$
\bar{a}_x = \sum_{k=0}^{\infty} \frac{e^{-0.01k}}{1.04^k} = \frac{1}{1 - e^{-0.01}/1.04} = 20.821
$$

Then $\frac{1}{5} \bar{a}_x = 20.821 - 4.542 = 16.279$. To get 17 annuity payments, the annuitant must survive 21 years. The probability of that is $\frac{21}{17} p_x = e^{-0.21} = 0.8105$ (A)

22.9.

$$
\mathbf{E}[Y] = \frac{1}{0.02 + 0.04} \left(1 - e^{-10(0.02 + 0.04)}\right) = 7.519806
$$

The probability of payments over a period of at least 7.519806 years is $e^{-0.02(7.519806)} = 0.860367$.

22.10. It is easier to calculate the expected value of $A_{20}$ and then to calculate $\bar{a}_{20}$ from it.

$$
\begin{aligned}
A_{20} &amp;= \frac{1}{80(1.06)} \sum_{t=0}^{79} \frac{1}{1.06^t} \\
&amp;= \left(\frac{1}{80(1.06)}\right) \left(\frac{1 - (1/1.06^{80})}{1 - (1/1.06)}\right) \\
&amp;= 0.011792(17.49968) = 0.206364
\end{aligned}
$$

$$
\bar{a}_{20} = \frac{1 - A_{20}}{d} = \frac{1 - 0.206364}{0.06/1.06} = 14.0209
$$

The probability of 15 payments is the probability of surviving 14 years, or $1 - \frac{14}{80} = 0.825$.

22.11. The expected present value of the annuity is

$$
\frac{3}{3} \bar{a}_x = \frac{e^{-3(\mu + \delta)}}{\mu + \delta} = e^{-0.21}/0.07 = 11.5798
$$

We want the $t$ for which a 3-year deferred continuous annuity with payments until time $t$ has 11.5798 as its present value, and then the probability that the present value of the payments will exceed 11.5798 will be $p_x = e^{-0.02t}$.

$$
\frac{3}{3} \bar{a}_{t-31} = 11.5798
$$

$$
\frac{v^3 - v^t}{\delta} = 11.5798
$$

$$
e^{-0.15} - e^{-0.05t} = 0.05(11.5798) = 0.578989
$$

$$
e^{-0.05t} = e^{-0.15} - 0.578989 = 0.28172
$$

$$
e^{-0.02t} = 0.28172^{2/5} = 0.6025
$$

22.12. As usual with uniform survival, this is an annuity-certain for period $\omega - x$ divided by $\omega - x$.

$$
\begin{aligned}
^2 \bar{A}_{35} &amp;= \frac{\bar{a}_{6510.10}}{65} \\
&amp;= \frac{10}{65} \left(1 - e^{-0.10(65)}\right) = 0.1536 \quad \text{(A)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 505 -->

EXERCISE SOLUTIONS FOR LESSON 22
483

22.13. Calculate $\tilde{A}_{35}$ and then transform it with equation (20.2).

$$
\begin{array}{l}
\tilde{A}_{35} = \frac{\tilde{a}_{\overline{65} \mid 0.05}}{65} \\
= \frac{20}{65} \left(1 - e^{-0.05(65)}\right) = 0.295762 \\
\end{array}
$$

$$
\tilde{a}_{35} = \frac{1 - 0.295762}{0.05} = \boxed{14.0848} \tag{A}
$$

22.14. We need $t$ such that $\tilde{a}_{\tilde{\Pi}} = \tilde{a}_{35} = 14.0848$ (from the previous exercise), and then the required probability will be $p_{35}$.

$$
\begin{array}{l}
\frac{1 - v^t}{0.05} = 14.0848 \\
v^t = 1 - 0.05(14.0848) = 0.29576 \\
t \ln v = \ln 0.29576 = -1.218207 \\
t = \frac{-1.218207}{\ln v} = \frac{1.218207}{\delta} = \frac{1.218207}{0.05} = 24.3642 \\
\end{array}
$$

$$
24.3642 p_{35} = 1 - \frac{24.3642}{65} = \boxed{0.6252} \tag{C}
$$

22.15. From the previous exercises we already have the first and second moments for a whole life insurance, so we'll use

$$
\begin{array}{l}
\operatorname{Var}(\tilde{a}_{\overline{T_{35}}}) = \frac{^2 \tilde{A}_{35} - \tilde{A}_{35}^2}{\delta^2} \\
= \frac{0.1536 - 0.295762^2}{0.05^2} = \boxed{26.4559} \tag{B}
\end{array}
$$

22.16. For a continuous whole life annuity, we derived in Example 22C that the probability is

$$
\left(\frac{\mu}{\mu + \delta}\right)^{\mu/\delta} = \left(\frac{0.06}{0.06 + 0.04}\right)^{1.5} = \boxed{0.4648} \tag{C}
$$

22.17. $\tilde{a}_x = 1 / (\mu + \delta) = 10$. We want the probability $p_x$, where $t$ satisfies:

$$
\begin{array}{l}
\frac{1 - e^{-\delta t}}{\delta} = 15 \\
\frac{1 - e^{-0.04t}}{0.04} = 15 \\
e^{-0.04t} = 0.4 \\
\end{array}
$$

The probability is

$$
p_x = e^{-0.06t} = 0.4^{3/2} = \boxed{0.2530} \tag{B}
$$

22.18. First we calculate $\tilde{a}_{x:\overline{20} \mid}$.

$$
\begin{array}{l}
\tilde{a}_{x:\overline{20} \mid} = \int_0^{20} e^{-(0.05 + 0.01)t} \, dt \\
= \frac{1 - e^{-0.06(20)}}{0.06} = 11.646763 \\
\end{array}
$$

Now let's find the $t$ such that $\tilde{a}_{\tilde{\Pi}} = 11.646763$.

$$
\tilde{a}_{\tilde{\Pi}} = \frac{1 - v^{\tilde{T}_x}}{0.05} = 11.646763
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 506 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

$$
e^{-0.05t} = 1 - 0.05(11.646763) = 0.417662
$$

We need $\operatorname{Pr}(T_x > t) = e^{-0.01t}$.

$$
e^{-0.01t} = 0.417662^{0.2} = \boxed{0.839779} \quad \text{(C)}
$$

22.19. Let's calculate $\tilde{a}_x$ and $g$.

$$
\tilde{a}_x = \frac{1}{\mu + \delta} = \frac{1}{0.03 + 0.05} = 12.5
$$

$$
\begin{aligned}
\operatorname{Var}(\tilde{a}_{\overline{T_x}})} &amp;= \frac{2\tilde{A}_x - \tilde{A}_x^2}{\delta^2} \\
&amp;= \frac{\frac{\mu}{\mu + 2\delta} - \left(\frac{\mu}{\mu + \delta}\right)^2}{0.05^2} \\
&amp;= \frac{(3/13) - (3/8)^2}{0.05^2} = 36.0577
\end{aligned}
$$

$$
g = \sqrt{\operatorname{Var}(\tilde{a}_{\overline{T_x}})} = \sqrt{36.0577} = 6.0048
$$

$$
\tilde{a}_x - g = 12.5 - 6.0048 = 6.4952
$$

$\tilde{a}_{\overline{T_x}} = (1 - v^{T_x}) / \delta$. Let's see which $T_x$ makes the annuity greater than $\tilde{a}_x - g$.

$$
\frac{1 - v^{T_x}}{0.05} > 6.4952
$$

$$
v^{T_x} < 1 - 6.4952(0.05) = 0.675240
$$

$$
e^{-0.05T_x} < 0.675240
$$

Since $\operatorname{Pr}(T_x > y) = e^{-0.03y}$, we have $\operatorname{Pr}\left(e^{-0.05T_x} < a\right) = a^{0.03/0.05}$, so the probability we want is

$$
\operatorname{Pr}\left(\tilde{a}_{\overline{T_x}} > \tilde{a}_x - g\right) = 0.675240^{3/5} = \boxed{0.7901} \quad \text{(E)}
$$

22.20. The $90^{\text{th}}$ percentile of $T_{60}$ for this uniform distribution on $[0, 50]$ is 45. The present value of a 45-year continuous annuity is

$$
\tilde{a}_{\overline{45}} = \frac{1 - e^{-0.06(45)}}{0.06} = \boxed{15.546575}
$$

22.21. The survival probability $k p_x = 0.9^k$. We want $k q_x = 0.6$, so set $k p_x$ equal to $1 - 0.6 = 0.4$

$$
0.9^k = 0.4
$$

$$
k = \frac{\ln 0.4}{\ln 0.9} = 8.69672
$$

The $60^{\text{th}}$ percentile occurs when time to death is 8.69672 years, in which case there are 9 payments (times 0 through 8). Then $\tilde{a}_{\overline{9}} = \left(1 - \frac{1}{1.05^9}\right) / \left(0.05 / 1.05\right) = \boxed{7.4632}$. This is the $60^{\text{th}}$ percentile because $\operatorname{Pr}(K_x < 8) < 0.6$ and $\operatorname{Pr}(K_x \leq 8) > 0.6$.

22.22. We want the $95^{\text{th}}$ percentile of $T_x$. We want $t$ such that $t q_x = 1 - e^{-0.06t} = 0.95$, or $e^{-0.06t} = 0.05$. Then $P$ will be

$$
P = 100 \tilde{a}_{\overline{T}} = \frac{100(1 - e^{-0.08t})}{0.08} = 1250(1 - e^{-0.08t})
$$

However, since $e^{-0.06t} = 0.05$, it follows that $e^{-0.08t} = \left(e^{-0.06t}\right)^{4/3} = 0.05^{4/3}$, so

$$
P = 1250(1 - 0.05^{4/3}) = \boxed{1226.975} \quad \text{(D)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 507 -->

EXERCISE SOLUTIONS FOR LESSON 22

![img-11.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p507-i0-img-11.jpeg)
Figure 22.4: Present value of deferred annuity  $Y$  of exercise 22.24 as function of survival time  $T_{x}$ .

22.23. From the fact that  $\mu_x = 0.01$  for all  $x$ ,  $\operatorname{Pr}(T_x > t) = {}_t p_x = e^{-0.01t}$ . We want to determine  $t$  such that  $\operatorname{Pr}(T_x > t) = 0.5$ , or  $e^{-0.01t} = 0.5$ . Then we'll calculate the median of  $Y$  as

$$
\bar {a} _ {\bar {t} \bar {1}} - \bar {a} _ {\bar {S} \bar {1}} = \frac {e ^ {- 5 (0 . 0 4 5)} - e ^ {- 0 . 0 4 5 t}}{0 . 0 4 5}
$$

However,  $e^{-0.045t} = \left(e^{-0.01t}\right)^{4.5} = 0.5^{0.045 / 0.01} = 0.5^{4.5} = 0.044194$ , so the median is

$$
\frac {e ^ {- 0 . 2 2 5} - 0 . 0 4 4 1 9 4}{0 . 0 4 5} = \frac {0 . 7 9 8 5 1 6 - 0 . 0 4 4 1 9 4}{0 . 0 4 5} = \boxed {1 6. 7 6 2 7}
$$

22.24. Let  $T_{x}$  be survival time. The present value of this annuity is equal to the net single premium if  $T_{x} \leq 20$ . It drops to 0 at  $T_{x} = 20$  and gradually increases afterwards. The pattern is shown in Figure 22.4. Let the net single premium be  $P$ . The median of  $Y$  occurs when  $T_{x}$  is in one of three ranges:

1.  $T_{x} \in (20, y)$ , where  $y$  is the time for which  $Y = P$ . The median will be in this range if  $\operatorname{Pr}(20 < T < y) > 0.5$ .
2.  $T_{x} \in (0, 20)$ . The median will be in this range if  $\operatorname{Pr}(20 < T_{x} < y) < 0.5$  but  $\operatorname{Pr}(0 < T_{x} < y) > 0.5$ .
3.  $T_{x}\in (y,\infty)$  . The median will be in this range if  $\operatorname *{Pr}(0 <   T_x <   y) <   0.5$

Let's calculate the net single premium  $P$ . We equate  $P$  to the probability of dying in the first 20 years times  $P$ , plus the probability of surviving 20 years and receiving payments.

$$
P = _ {2 0} q _ {x} P + v ^ {2 0} _ {2 0} p _ {x} \bar {a} _ {x + 2 0}
$$

$$
{ } _ { 2 0 } q _ { x } = 1 - e ^ { - 0 . 0 2 ( 2 0 ) }
$$

$$
v ^ {2 0} _ {2 0} p _ {x} = e ^ {- (0. 0 6 + 0. 0 2) (2 0)}
$$

$$
\bar {a} _ {x + 2 0} = \frac {1}{\mu + \delta} = \frac {1}{0 . 0 6 + 0 . 0 2}
$$

$$
P = \left(1 - e ^ {- 0. 0 2 (2 0)}\right) P + \frac {e ^ {- (0 . 0 6 + 0 . 0 2) (2 0)}}{0 . 0 8}
$$

$$
P e ^ {- 0. 4} = \frac {e ^ {- 1 . 6}}{0 . 0 8}
$$

$$
P = \frac {e ^ {- 1 . 2}}{0 . 0 8} = 3. 7 6 4 9 3
$$

Let's find the  $y$  corresponding to  $Y = P$ .

$$
\bar {a} _ {\bar {T} \bar {1}} - \bar {a} _ {\bar {S} \bar {0} \bar {1}} = \frac {e ^ {- 1 . 2} - e ^ {- 0 . 0 6 y}}{0 . 0 6}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 508 -->

22. ANNUITIES: PROBABILITIES AND PERCENTILES

Setting this equal to 3.76493,

$$
\begin{array}{l}
e^{-1.2} - e^{-0.06y} = 0.06(3.76493) = 0.225896 \\
e^{-0.06y} = e^{-1.2} - 0.225896 = 0.075299 \\
y = -\frac{\ln 0.075299}{0.06} = 43.1049 \\
\end{array}
$$

The probability of survival to 43.1049 is $e^{-0.02(43.1049)} = 0.422275$. The probability of survival to 20 is $e^{-0.02(20)} = 0.670320$. Looking at the three ranges discussed above, $\operatorname{Pr}(20 < T_x < y) = 0.670320 - 0.422275 < 0.5$, but $\operatorname{Pr}(0 < T_x < y) = 0.670320 > 0.5$. We conclude that the median of $Y$ is assumed when $T_x < 20$ and is equal to the present value of the refund of net single premium with interest, or the net single premium. The median of $Y$ is $P = \boxed{3.76493}$.

22.25. The longer survival $(T_{40})$, the higher the annuity value, so we need an annuity-certain for the $75^{\text{th}}$ percentile of $T_{40}$. With uniform survival time, that is $75\%$ of the distance to $\omega$, or $0.75(120 - 40) = 60$.

$$
\bar{a}_{\overline{601}} = \frac{1 - e^{-60(0.05)}}{0.05} = \boxed{19.0043} \tag{E}
$$

## Quiz Solutions

22-1. The expected present value of the payments if death occurs at $t$ is

$$
\bar{a}_{\overline{11}} - \bar{a}_{\overline{101}} = \frac{v^{10} - v^t}{\delta}
$$

and we want the $t$ making this equal to 5. The answer will be ${}_t p_{70} = e^{-0.02t}$.

$$
\begin{array}{l}
v^{10} - v^t = 0.03(5) = 0.15 \\
v^t = v^{10} - 0.15 = e^{-0.3} - 0.15 = 0.590818 \\
e^{-0.03t} = 0.590818 \\
\end{array}
$$

Then $e^{-0.02t} = 0.590818^{2/3} = \boxed{0.70410}$

22-2. We have $\bar{a}_{\overline{60};\overline{101}} = \bar{a}_{\overline{101}} + {}_{10}\bar{a}_{60}$. Since mortality is uniform, we'll calculate the expected present value of the deferred annuity using insurances.

$$
\begin{array}{l}
A_{60} = \frac{a_{\overline{401}}}{40} = \frac{1 - (1/1.05^{40})}{40(0.05)} = 0.428977 \\
A_{60;\overline{101}} = \frac{a_{\overline{101}}}{40} + {}_{10}E_{60} \\
= \frac{1 - (1/1.05^{10})}{40(0.05)} + \frac{0.75}{1.05^{10}} = 0.653478 \\
{}_{10}\bar{a}_{60} = \frac{A_{60;\overline{101}} - A_{60}}{d} \\
= \frac{0.653478 - 0.428977}{0.05/1.05} = 4.71452 \\
\end{array}
$$

The 10-year certain annuity has expected present value

$$
\bar{a}_{\overline{101}} = \frac{1 - (1/1.05^{10})}{0.05/1.05} = 8.10782
$$

The expected present value of the 10-year certain-and-life annuity-due is $4.71452 + 8.10782 = 12.82$. Therefore, 13 payments are needed to top this value, which happens when the annuitant survives 12 years. In other words, the answer is ${}_{12}p_{60} = (40 - 12)/40 = \boxed{0.7}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 509 -->

QUIZ SOLUTIONS FOR LESSON 22
487

22-3. The $25^{\text{th}}$ percentile of $T_{40}$ is 20. The annuity assumes its maximum value at 20 (or at any value of $T_{40} \geq 10$), but that doesn't matter; $\bar{a}_{\overline{101}}$ is any percentile from $12.5^{\text{th}}$ to $100^{\text{th}}$.

$$
\bar{a}_{\overline{101}} = \frac{1 - (1/1.06^{10})}{0.06/1.06} = \boxed{7.80169}
$$

![img-12.jpeg](_assets/Lesson 22 - Annuities - Probabilities and Percentiles/p509-i0-img-12.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 510 -->

^{}[]
