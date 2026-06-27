<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 21 Annuities: Variance -->



<!-- page 461 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 21

# Annuities: Variance

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 5.4, 5.6–5.9

## 21.1 Whole life and temporary life annuities

The second moment of a life annuity is not so easy to calculate directly. For a continuous whole life annuity, the definition of **second moment** is

$$
\begin{aligned}
\mathbf{E}[\tilde{a}_{\overline{T_x}}^2] &amp;= \int_0^\infty \tilde{a}_{\overline{ft}^t}^2 p_x \mu_{x+t} \, dt \quad \text{(21.1)} \\
&amp;= \int_0^\infty \left( \frac{1 - v^t}{\delta} \right)^2 {}_t p_x \mu_{x+t} \, dt \quad \text{(21.2)}
\end{aligned}
$$

so you'd have to expand the square and then you'd get an expression involving $v^{2t}$ and $v^t$, which you could express in terms of first and second moments of insurance. It's doable, but takes work. Integrating by parts would reduce the square to a first power but remove $\mu_{x+t}$ and would get us something which is neither an insurance nor easy to integrate, so it isn't too useful.

However, for whole life annuities we can calculate the **variance** directly without going through the second moment by using the relationship to insurance (equation (20.1)):

$$
\begin{aligned}
\tilde{a}_{\overline{T_x}} &amp;= \frac{1 - v^{\overline{T_x}}}{\delta} \\
\operatorname{Var}(\tilde{a}_{\overline{T_x}}) &amp;= \frac{\operatorname{Var}(v^{\overline{T_x}})}{\delta^2} \\
&amp;= \frac{^2 \tilde{A}_x - (\tilde{A}_x)^2}{\delta^2} \quad \text{(21.3)}
\end{aligned}
$$

A similar formula applies for temporary life annuities. Let $Y$ be the random variable for a continuous $n$-year temporary life annuity on $(x)$. Then

$$
\operatorname{Var}(Y) = \frac{^2 \tilde{A}_{x:n} - (\tilde{A}_{x:n})^2}{\delta^2} \quad \text{(21.4)}
$$

The above formulas express the variance of an annuity in terms of moments of an insurance. But using the formula relating annuities to insurance, equation (20.3), but at twice the force of interest $(2\delta)$:

$$
^2 \tilde{A}_x = 1 - (2\delta)^2 \tilde{a}_x \quad \text{(21.5)}
$$

This allows expressing the variance of whole life annuities in terms of their first moments at two interest rates:

$$
\begin{aligned}
\operatorname{Var}(Y) &amp;= \frac{1 - (2\delta)^2 \tilde{a}_x - (1 - \delta \tilde{a}_x)^2}{\delta^2} \\
&amp;= \frac{1 - (2\delta)^2 \tilde{a}_x - 1 + 2\delta \tilde{a}_x - \delta^2 (\tilde{a}_x)^2}{\delta^2} \\
&amp;= \frac{2 (\tilde{a}_x - ^2 \tilde{a}_x)}{\delta} - (\tilde{a}_x)^2 \quad \text{(21.6)}
\end{aligned}
$$



<!-- page 462 -->

21. ANNUITIES: VARIANCE

By starting with

$$
{ } ^ { 2 } \bar { A } _ { x : \pi 1 } = 1 - ( 2 \delta ) { } ^ { 2 } \bar { a } _ { x : \pi 1 } \tag {21.7}
$$

and applying it to equation (21.4), we derive a similar formula relating temporary life annuities to their first moments at two interest rates:

$$
\begin{array}{l} \operatorname {V a r} (Y) = \frac {1 - (2 \delta) ^ {2} \bar {a} _ {x : \pi 1} - (1 - \delta \bar {a} _ {x : \pi 1}) ^ {2}}{\delta^ {2}} \\ = \frac {1 - (2 \delta) ^ {2} \bar {a} _ {x : \pi 1} - 1 + 2 \delta \bar {a} _ {x : \pi 1} - \delta^ {2} (\bar {a} _ {x : \pi 1}) ^ {2}}{\delta^ {2}} \\ = \frac {2 \left(\bar {a} _ {x : \pi 1} - ^ {2} \bar {a} _ {x : \pi 1}\right)}{\delta} - \left(\bar {a} _ {x: \pi 1}\right) ^ {2} \tag {21.8} \\ \end{array}
$$

Note that  $^2\bar{a}_x$  is simply the first moment of an annuity at twice the force of interest. It is not the second moment of an annuity.

The above formulas can be adapted to annuities-due by replacing  $\delta$  with  $d$ . However,  $d$  at twice the force of interest is  $2d - d^2$ . Formula (21.3) becomes

$$
\operatorname {V a r} \left(\bar {a} _ {\overline {{K _ {x} + 1}}}\right) = \frac {{} ^ {2} A _ {x} - \left(A _ {x}\right) ^ {2}}{d ^ {2}} \tag {21.9}
$$

If  $Y$  is the random variable for an  $n$ -year temporary life annuity-due, then

$$
\operatorname {V a r} (Y) = \frac {{} ^ {2} A _ {x : \pi 1} - \left(A _ {x : \pi 1}\right) ^ {2}}{d ^ {2}} \tag {21.10}
$$

Equation (21.5) becomes

$$
{ } ^ { 2 } A _ { x } = 1 - { } ^ { 2 } d { } ^ { 2 } \bar { a } _ { x } = 1 - ( 2 d - d ^ { 2 } ) { } ^ { 2 } \bar { a } _ { x } \tag {21.11}
$$

This results in the following version of equation (21.6):

$$
\operatorname {V a r} (Y) = \frac {2 \left(\bar {a} _ {x} - ^ {2} \bar {a} _ {x}\right)}{d} + ^ {2} \bar {a} _ {x} - \left(\bar {a} _ {x}\right) ^ {2} \tag {21.12}
$$

Equations (21.11) and (21.12) are also true for temporary life annuities-due if the subscripts  $x$  are changed to  $x: \pi$ .

EXAMPLE 21A For  $(x)$ , the force of mortality is  $\mu$ .

The force of interest is  $\delta$ .

Calculate the variance of a continuous 30-year temporary life annuity on  $(x)$ .

SOLUTION: As we've calculated many times:

$$
\begin{array}{l} \bar {A} _ {x: \overline {{3 0 1}}} = \bar {A} _ {\overline {{1}}: \overline {{3 0 1}}} + \bar {A} _ {x: \overline {{3 0 1}}}} \\ = \frac {\mu}{\mu + \delta} (1 - e ^ {- 3 0 (\delta + \mu)}) + e ^ {- 3 0 (\delta + \mu)} \\ \end{array}
$$

At double the force of interest:

$$
{ } ^ { 2 } \bar { A } _ { x : \overline { { 3 0 1 } } } = \frac { \mu } { \mu + 2 \delta } \left( 1 - e ^ { - 3 0 ( 2 \delta + \mu ) } \right) + e ^ { - 3 0 ( 2 \delta + \mu ) }
$$

So the variance of a 30-year temporary life annuity is

$$
\frac {\frac {\mu}{\mu + 2 \delta} \left(1 - e ^ {- 3 0 (2 \delta + \mu)}\right) + e ^ {- 3 0 (2 \delta + \mu)} - \left(\frac {\mu}{\mu + \delta} \left(1 - e ^ {- 3 0 (\delta + \mu)}\right) + e ^ {- 3 0 (\delta + \mu)}\right) ^ {2}}{\delta^ {2}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 463 -->

21.2. OTHER ANNUITIES
441

![img-0.jpeg](_assets/Lesson 21 - Annuities - Variance/p463-i0-img-0.jpeg)

Quiz 21-1 A continuous 20-year temporary life annuity on (40) pays at a rate of 100 per year. You are given:

i) $Y$ is the present-value random variable for the annuity.
ii) $\tilde{A}_{40:201}^{1} = 0.04$
iii) $\tilde{A}_{40:201} = 0.4$
iv) $\tilde{a}_{40:201} = 12$
v) $20p_{40} = 0.95$

Calculate $\operatorname{Var}(Y)$.

# 21.2 Other Annuities

A life annuity-immediate is a life annuity-due minus a certain payment of 1 at time 0, so it has the same variance.

The variance of an $n$-year temporary annuity-immediate is the same as the variance of an $n + 1$ year temporary life annuity-due, since they differ only by a time-0 certain payment of 1.

EXAMPLE 21B A 5-year temporary life annuity-immediate on $(x)$ pays 10 per year.

You are given:

i) $A_{x:51}^{1} = 0.04$
ii) $A_{x:51}^{1} = 0.03$
iii) $5p_{x} = 0.94$
iv) $i = 0.05$

Calculate the variance of the present value of the payments under this annuity.

SOLUTION: We'll calculate the variance of a 6-year temporary life annuity-due, whose present value we'll call $Y$. Notice that a 6-year endowment insurance pays 1 at the end of the sixth year if the insured lives more than 5 years, so it is unnecessary to know $q_{x+5}$ to compute it.

$$
\begin{array}{l}
A_{x:61} = A_{x:51}^{1} + v^{6} 5p_{x} \\
= 0.04 + \frac{0.94}{1.05^{6}} = 0.741442 \\
\end{array}
$$

$$
A_{x:61} = 0.03 + \frac{0.94}{1.05^{12}} = 0.553427
$$

$$
\operatorname{Var}(Y) = \frac{0.553427 - 0.741442^{2}}{(0.05 / 1.05)^{2}} = 1.627625
$$

The variance of the 5-year annuity immediate is $10^{2}(1.627625) = 162.7625$.

The derivation of the formula for a deferred annuity appeared on the Fall 2018 exam. It is a good example of the use of the conditional variance formula, so let's derive it. Assume it is an $n$-year deferred continuous life annuity of 1 per year on $(x)$. Then the random variable $Y$ for it is $\tilde{a}_{T_x} - \tilde{a}_{\pi_1}$ if $T_x > n$, 0 otherwise. But consider the conditional variable $Y \mid T_x > n$. Now that survival to time $n$ is guaranteed, this variable is $v^n \tilde{a}_{T_{x+n}}$. And of course the conditional variable $Y \mid T_x \leq n$ is the constant 0. For convenience, let $I = 0$ if $T_x \leq n$ and 1 otherwise. Then

$$
\begin{array}{l}
\mathbf{E}[Y \mid I = 0] = \operatorname{Var}[Y \mid I = 0] = 0 \\
\mathbf{E}[Y \mid I = 1] = v^{n} \tilde{a}_{x+n} \\
\operatorname{Var}(Y \mid I = 1) = v^{2n} \left(\frac{2 \tilde{A}_{x+n} - \tilde{A}_{x+n}^{2}}{\delta^{2}}\right) \\
\end{array}
$$

We use the conditional variance formula.

$$
\operatorname{Var}(Y) = \mathbf{E}[\operatorname{Var}(Y \mid I)] + \operatorname{Var}(\mathbf{E}[Y \mid I])
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 464 -->

21. ANNUITIES: VARIANCE

$\operatorname{Pr}(I = 1) = {}_n p_x$. By the Bernoulli shortcut, the variance of the two expected values is the square of the difference between them times the probabilities of the two values. We get

$$
\operatorname {V a r} (Y) = {}_ {n} p _ {x} v ^ {2 n} \left(\frac {^ 2 \bar {A} _ {x + n} - \bar {A} _ {x + n} ^ {2}}{\delta^ {2}}\right) + {} _ {n} p _ {x n} q _ {x} v ^ {2 n} (\bar {a} _ {x + n}) ^ {2}
$$

## 21.3 Typical Exam Questions

Exam questions may ask you to calculate variances of whole life and temporary annuities by relating them to insurances. Let's discuss other types of questions you may encounter.

## Discrete annuities from first principles

This type of question asks you to calculate the variance of a discrete annuity from first principles. That means calculating the first moment, then calculating the second moment using the discrete version of formula (21.1), and then subtracting the square of the first moment from the second moment. For annuities-due, these would be the versions of equation (21.1):

$$
\mathbf {E} \left[ \bar {Y} _ {x} ^ {2} \right] = \sum_ {k = 1} ^ {\infty} \bar {a} _ {k 1} ^ {2} k - 1 | q _ {x} \tag {21.13}
$$

$$
\mathbf {E} \left[ \bar {Y} _ {x: \bar {m}} ^ {2} \right] = \sum_ {k = 1} ^ {n} \bar {a} _ {k 1} ^ {2} k - 1 | q _ {x} + {} _ {n} p _ {x} \bar {a} _ {\bar {m}} ^ {2} = \sum_ {k = 1} ^ {n - 1} \bar {a} _ {k 1} ^ {2} k - 1 | q _ {x} + {} _ {n - 1} p _ {x} \bar {a} _ {\bar {m}} ^ {2} \tag {21.14}
$$

The critical mistake to avoid is do not apply an imitation of equation (20.5) to calculate the second moment. The following equation is incorrect:

$$
\mathbf {E} \left[ \bar {Y} _ {x: \bar {m}} ^ {2} \right] = \sum_ {k = 0} ^ {n} v ^ {2 k} _ {k} p _ {x}
$$

WRONG!

${}_kp_x$ is not the probability function for the random variable, so squaring the other factor in the sum is not going to get you the second moment.

EXAMPLE 21C For a 3-year temporary life annuity-due on (60), you are given:

i) The annuity pays 1 in the first year, 2 in the second year, and 3 in the third year.

ii)

|  x | qx  |
| --- | --- |
|  60 | 0.011  |
|  61 | 0.014  |
|  62 | 0.018  |
|  63 | 0.025  |

iii)  $i = 0.05$
iv)  $Y$ is the present-value random variable for the annuity.

Calculate Var(Y).

SOLUTION: We calculate the first and second moments. The first moment can be calculated by the indicator variable technique. However, it will be necessary to calculate a  $k$ -year annuity-certain for each  $k$  in order to calculate the second moment. Therefore, let's calculate both moments directly from the definition of moments.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 465 -->

21.3. TYPICAL EXAM QUESTIONS
443

The present value of the annuity is 1 if death occurs in the first year. It is $1 + 2/1.05 = 2.90476$ if death occurs in the second year. It is $2.90476 + 3/1.05^2 = 5.62585$ if death occurs after the second year. The probability of death in the first year is 0.011. The probability of death in the second year is $(1 - 0.011)(0.014) = 0.013846$. The probability of death after the second year is $1 - 0.011 - 0.013846 = 0.975154$. The moments are

$$
\begin{array}{l}
\mathbf{E}[Y] = 0.011(1) + 0.013846(2.90476) + 0.975154(5.62585) = 5.53729 \\
\mathbf{E}[Y^2] = 0.011(1^2) + 0.013846(2.90476^2) + 0.975154(5.62585^2) \\
= 0.011(1) + 0.013846(8.43764) + 0.975154(31.65019) = 30.99164 \\
\end{array}
$$

$$
\operatorname{Var}(Y) = 30.99164 - 5.53729^2 = \boxed{0.33006}
$$

You can verify that $1 + (0.989)(2^2)/1.05^2 + (3^2)(0.989)(0.986)/1.05^4$ is not the second moment.

![img-1.jpeg](_assets/Lesson 21 - Annuities - Variance/p465-i0-img-1.jpeg)

**Quiz 21-2** A special annuity on (70) will pay 10 at the end of every tenth year, starting from today, if (70) is alive at that point. You are given:

i) $_{10}P_{70} = 0.8$
ii) $_{20}P_{70} = 0.5$
iii) $_{30}P_{70} = 0$
iv) $i = 0.04$

Calculate the variance of the present value of the payments on this annuity.

## Normal approximation

Using the normal approximation, you can calculate the amount of a fund needed to have a certain probability that the funds will suffice to pay all annuity benefits for a large population, as we did in Section 13.5.

**EXAMPLE 21D** Each member of a group of 500 independent people age (65) receives an annuity—due of 100 per year. Mortality is uniformly distributed with limiting age 100. $i = 0.03$.

Using the normal approximation, calculate the size of the fund needed so that there is a $95\%$ probability that the funds will be sufficient to pay all benefits.

**SOLUTION**: We'll calculate the first and second moments of insurances, since that's easier than calculating annuity moments. For a uniform mortality over 35 years, $k|q_{65} = 1/35$ for $k < 35$.

$$
\begin{array}{l}
A_{65} = \sum_{k=0}^{\infty} k|q_{65} v^{k+1} = \frac{1}{35} \sum_{k=0}^{34} \frac{1}{1.03^{k+1}} = \frac{a_{55|}}{35} \\
= \left(\frac{1}{35}\right) \frac{1 - (1/1.03)^{35}}{0.03} = 0.613921 \\
\end{array}
$$

$$
\begin{array}{l}
^2 A_{65} = \sum_{k=0}^{\infty} k|q_{65} v^{2(k+1)} = \frac{1}{35} \sum_{k=0}^{34} \frac{1}{1.03^{2(k+1)}} \\
= \frac{1}{35} \frac{1 - (1/1.03)^{70}}{1.03^2 - 1} = 0.409900 \\
\end{array}
$$

Let $Y$ be the present value random variable for the annuity.

$$
\mathbf{E}[Y] = \frac{1 - A_{65}}{d} = \frac{1 - 0.613921}{0.03/1.03} = 13.255394
$$

$$
\operatorname{Var}(Y) = \frac{^2 A_{65} - A_{65}^2}{d^2} = \frac{0.409900 - 0.613921^2}{(0.03/1.03)^2} = 38.901907
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 466 -->

21. ANNUITIES: VARIANCE

Table 21.1: Formula summary for annuity variance

In the following formulas, each decorated  $Y$  represents the present value random variable whose expected value is  $a$  with the same decorations.

General formulas for second moments

$$
\mathbf {E} \left[ \tilde {Y} _ {x} ^ {2} \right] = \int_ {0} ^ {\infty} \tilde {a} _ {\Pi t} ^ {2} p _ {x} \mu_ {x + t} d t \tag {21.1}
$$

$$
\mathbf {E} \left[ \tilde {Y} _ {x} ^ {2} \right] = \sum_ {k = 1} ^ {\infty} \tilde {a} _ {\bar {k} \bar {l}} ^ {2} k - 1 | q _ {x} \tag {21.13}
$$

$$
\mathbf {E} \left[ \tilde {Y} _ {x: \pi 1} ^ {2} \right] = \sum_ {k = 1} ^ {n} \tilde {a} _ {\bar {k} \bar {l}} ^ {2} k - 1 | q _ {x} + _ {n} p _ {x} \tilde {a} _ {\pi 1} ^ {2} = \sum_ {k = 1} ^ {n - 1} \tilde {a} _ {\bar {k} \bar {l}} ^ {2} k - 1 | q _ {x} + _ {n - 1} p _ {x} \tilde {a} _ {\pi 1} ^ {2} \tag {21.14}
$$

Special formulas for variance of whole life annuities and temporary annuities

$$
\operatorname {V a r} \left(\tilde {Y} _ {x}\right) = \frac {^ 2 \tilde {A} _ {x} - \left(\tilde {A} _ {x}\right) ^ {2}}{\delta^ {2}} \tag {21.3}
$$

$$
= \frac {2 \left(\tilde {a} _ {x} - ^ {2} \tilde {a} _ {x}\right)}{\delta} - \left(\tilde {a} _ {x}\right) ^ {2} \tag {21.6}
$$

$$
\operatorname {V a r} \left(\tilde {Y} _ {x: \pi 1}\right) = \frac {^ 2 \tilde {A} _ {x : \pi 1} - \left(\tilde {A} _ {x : \pi 1}\right) ^ {2}}{\delta^ {2}} \tag {21.4}
$$

$$
= \frac {2 (\tilde {a} _ {x : \pi 1} - ^ {2} \tilde {a} _ {x : \pi 1})}{\delta} - (\tilde {a} _ {x: \pi 1}) ^ {2}
$$

$$
\operatorname {V a r} \left(\tilde {Y} _ {x}\right) = \operatorname {V a r} \left(Y _ {x}\right) = \frac {^ 2 A _ {x} - \left(A _ {x}\right) ^ {2}}{d ^ {2}} \tag {21.10}
$$

$$
= \frac {2 \left(\tilde {a} _ {x} - ^ {2} \tilde {a} _ {x}\right)}{d} + ^ {2} \tilde {a} _ {x} - \left(\tilde {a} _ {x}\right) ^ {2} \tag {21.12}
$$

$$
\operatorname {V a r} \left(\tilde {Y} _ {x: \pi 1}\right) = \operatorname {V a r} \left(Y _ {x: n - 1 1}\right) = \frac {^ 2 A _ {x : \pi 1} - \left(A _ {x : \pi 1}\right) ^ {2}}{d ^ {2}} \tag {21.10}
$$

The fund needed is

$$
1 0 0 (5 0 0) (1 3. 2 5 5 3 9 4) + 1. 6 4 5 (1 0 0) \sqrt {5 0 0} \sqrt {3 8 . 9 0 1 9 0 1} = 6 6 2, 7 6 9. 6 8 + 1. 6 4 5 (1 3, 9 4 6. 6 7) = \boxed {6 8 5, 7 1 2}
$$

![img-2.jpeg](_assets/Lesson 21 - Annuities - Variance/p466-i0-img-2.jpeg)

Quiz 21-3 A company has 100 retirees each receiving a continuous pension of 5000 per year for life, starting immediately. The company creates a fund to pay all future pensions for these retirees. You are given:

i) For each retiree,  $\mu = 0.02$
ii)  $\delta = 0.08$
iii) The amount of the fund is determined, using the normal approximation, so that the probability that the fund is sufficient to make all payments is  $95\%$ .

Calculate the initial amount of the fund.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 467 -->

EXERCISES FOR LESSON 21
445

# Exercises

## Whole life and temporary annuities

21.1. [4-F86:23] You are given:

i)  $\delta = 0$
ii)  $\int_0^\infty t_t p_x \, \mathrm{d}t = g$
iii)  $\operatorname{Var}(\tilde{a}_{\overline{T_x1}}) = h$ , where  $T_{x}$  is the future lifetime random variable for  $(x)$ .

Express  $\hat{e}_x$  in terms of  $g$  and  $h$ .

(A)  $h - g$

(B)  $\sqrt{h - g}$

(C)  $\sqrt{g - h}$

(D)  $\sqrt{2g - h}$

(E)  $\sqrt{2h - g}$

21.2. [150-F87:12]  $Y$  is the present value random variable for a 30-year temporary life annuity of 1 payable at the beginning of each year while  $(x)$  survives.

You are given:

i)  $i = 0.05$
ii)  $30p_{x} = 0.7$
iii)  ${}^{2}A_{1 - \overline{\infty}} = 0.0694$
iv)  $A_{1 - \overline{\infty}} = 0.1443$

Calculate  $\mathbf{E}[Y^2]$

(A) 35.6

(B) 47.1

(C) 206.4

(D) 218.0

(E) 233.6

21.3. [150-F88:7]  $Z$  is the present-value random variable for an  $n$ -year endowment insurance of 1 issued to  $(x)$ . The death benefit is payable at the end of the year of death.

$Y$  is the present-value random variable for a special  $n$ -year temporary life annuity issued to  $(x)$ . A payment of 1 is made at the end of each year for  $n$  years if  $(x)$  is alive at the beginning of that year.

You are given:

i)  $\operatorname{Var}(Z) = 0.02$
ii)  $i = 0.05$

Calculate  $\operatorname{Var}(Y)$ .

(A) 8.0

(B) 8.4

(C) 8.8

(D) 9.2

(E) 9.6

21.4. [150-S89:18] You are given:

i)  $\operatorname{Var}(\tilde{a}_{\overline{T_x1}}) = 100 / 9$
ii)  $\mu_{x + t} = k$  for all  $t$
iii)  $\delta = 4k$

Calculate  $k$

(A) 0.005

(B) 0.010

(C) 0.015

(D) 0.020

(E) 0.025

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 468 -->

21. ANNUITIES: VARIANCE

21.5. [150-82-94:3] $Y$ is the present value random variable for a continuous whole life annuity of 1 on $(x)$.

You are given:

i) $\mu_{x + t} = \mu \qquad t\geq 0$
ii) $\bar{a}_x = 5$
iii) ${}^2\bar{a}_x = 4$

Calculate $\operatorname{Var}(Y)$.

(A) 15

(B) 25

(C) 35

(D) 45

(E) 55

21.6. You are given:

i) The second moment of a whole life continuous annuity of 1 on $(x)$ is 400.
ii) The second moment of a whole life insurance of 1 on $(x)$ with payment at the moment of death is 0.4.
iii) ${}^2\bar{a}_x = 15$

Determine $\bar{a}_x$

21.7. You are given:

i) $Y$ is the present value random variable for a whole life continuous annuity on $(x)$.
ii) $\operatorname{E}[Y] = 15$
iii) $\operatorname{E}[Y^2] = 240$
iv) $\delta = 0.05$

Calculate ${}^2\bar{A}_x$

21.8. You are given:

i) $Y$ is the present value random variable for a whole life annuity-due on $(x)$.
ii) $\operatorname{E}[Y] = 15$
iii) $\operatorname{E}[Y^2] = 288$
iv) $d = 0.05$

Calculate ${}^2A_x$

21.9. $Y$ is the present value random variable for a whole life continuous annuity of 1 on $(x)$.

$Z$ is the present value random variable for a whole life insurance of 1 on $(x)$ with payment at the moment of death.

You are given:

i) $\mu_{x + t} = \mu \qquad t > 0$
ii) $\delta = 0.06$
iii) $\operatorname{E}[Y^2] = 125$

Calculate $\operatorname{E}[Z^2]$

21.10. You are given:

i) $d = 0.05$
ii) $\bar{a}_x = 12$
iii) ${}^2\bar{a}_x = 8$
iv) $Y$ is the present value random variable for a whole life annuity-due of 1 on $(x)$.

Calculate $\operatorname{Var}(Y)$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 469 -->

EXERCISES FOR LESSON 21
447

21.11. [CAS4A-S92:11] (3 points) You are given:

i) $\bar{a}_x = 15$
ii) $^2\bar{a}_x = 9$
iii) $\delta = 0.05$
iv) $T_{x}$ is the random variable denoting the future lifetime of $(x)$.

Determine $\mathbf{E}[\bar{a}_{\overline{T_x}}^2 ]$.

(A) Less than 100
(B) At least 100, but less than 150
(C) At least 150, but less than 200
(D) At least 200, but less than 250
(E) At least 250

21.12. [150-83-96:1] You are given:

i) $T_{x}$ is the random variable for the future lifetime of $(x)$.
ii) $\mu_{x + t} = \mu, t \geq 0$ is the constant force of mortality.
iii) $\delta = \mu$

Determine $\operatorname{Var}(\bar{a}_{\overline{T_x}})$.

(A) $\frac{1}{12\mu\delta}$

(B) $\mu + \delta$

(C) $\frac{1}{6\mu\delta}$

(D) $\frac{1}{\delta^2}\left(\frac{\mu}{4\delta + 1}\right)$

(E) $\left(\frac{1}{6\mu\delta}\right)^2$

21.13. [150-F96:10] For a 3-year temporary life annuity-due on (30), you are given:

i) $S_0(x) = 1 - x / 80, 0 \leq x \leq 80$
ii) $i = 0.05$
iii) $Y = \left\{ \begin{array}{ll} \bar{a}_{\overline{K_{30} + 1}}, &amp; K_{30} = 0,1,2 \\ \bar{a}_{\overline{31}}, &amp; K_{30} = 3,4,5,\ldots \end{array} \right.$

Calculate $\operatorname{Var}(Y)$.

(A) 0.08

(B) 0.29

(C) 0.36

(D) 0.60

(E) 0.93

21.14. [CAS4A-S93:14] (1 point) You are given the following:

i) $\tilde{A}_x = 0.08$
ii) $\delta = 0.10$
iii) $\operatorname{Var}(\bar{a}_{\overline{T_1}}) = 4$

Determine the expected present value of a continuous whole life annuity of 1 payable while $(x)$ survives.

(A) Less than 1
(B) At least 1, but less than 4
(C) At least 4, but less than 7
(D) At least 7, but less than 10
(E) At least 10

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 470 -->

21. ANNUITIES: VARIANCE

Use the following information for questions 21.15 through 21.18:

For $(x)$, you are given:

i) $T_{x}$ is the random variable for the future lifetime of $(x)$.
ii) $\mu_{x + t} = 0.04, t \geq 0$
iii) $\delta = 0.06$

21.15. [150-83-96:43] Determine $\frac{\partial}{\partial n} (nE_x)$.

(A) $-0.1ne^{-0.1n}$

(B) $-0.1e^{-0.1n}$

(C) $-0.1e^{-0.1}$

(D) $0.1e^{-0.1n}$

(E) $0.1ne^{-0.1n}$

21.16. [150-83-96:44] Calculate the standard deviation of $\partial \tau_1$.

(A) 5.0

(B) 6.0

(C) 6.5

(D) 25.0

(E) 42.3

21.17. [150-83-96:45] Determine $\partial_{x:\pi}$.

(A) $10(1 - e^{-0.1})$

(B) $10(1 - e^{-0.1n})$

(C) $10(1 + e^{-0.1n})$

(D) $10(1 - 0.67e^{-0.1n})$

(E) $10(1 + 0.67e^{-0.1n})$

21.18. [150-83-96:46] Determine $\frac{\partial}{\partial z} (\partial_{x:\pi})$.

(A) $-2e^{-0.1n}$

(B) $-0.33e^{-0.1n}$

(C) 0

(D) $0.33e^{-0.1n}$

(E) $2e^{-0.1n}$

21.19. [CAS4A-F97:12] (2 points) $Y$ is the expected present value of an $n$-year temporary life annuity of 1 per annum, payable continuously while $(x)$ survives during the next $n$ years. That is to say $\mathbf{E}[Y] = \partial_{x:\pi}$. You are given that

$$
\partial_{x:\pi} = 4.9
$$

$$
{ } ^ { 2 } \partial_{x:\pi} = 3.6
$$

$$
\delta = 0.095
$$

Determine $\operatorname{Var}(Y)$.

(A) Less than 2.40
(B) At least 2.40, but less than 3.00
(C) At least 3.00, but less than 3.60
(D) At least 3.60, but less than 4.20
(E) At least 4.20

21.20. [3-F01:3] For a continuous whole life annuity of 1 on $(x)$:

i) $T_{x}$ is the future lifetime random variable for $(x)$.
ii) The force of interest and force of mortality are constant and equal.
iii) $\partial_x = 12.50$

Calculate the standard deviation of $\partial_{\tau_1}$.

(A) 1.67

(B) 2.50

(C) 2.89

(D) 6.25

(E) 7.22

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 471 -->

EXERCISES FOR LESSON 21
449

21.21. [MLC-S07:2] You are given:
i) $\mu_{x + t} = c, t \geq 0$
ii) $\delta = 0.08$
iii) $\tilde{A}_x = 0.3443$
iv) $T_{x}$ is the future lifetime random variable for $(x)$.

Calculate $\operatorname{Var}(\tilde{a}_{\overline{T_x}})$.

(A) 12
(B) 14
(C) 16
(D) 18
(E) 20

21.22. [3-F01:17] For a group of individuals all age $x$, you are given:
i) $30\%$ are smokers and $70\%$ are non-smokers.
ii) The constant force of mortality for smokers is 0.06.
iii) The constant force of mortality for non-smokers is 0.03.
iv) $\delta = 0.08$

Calculate $\operatorname{Var}\left(\tilde{a}_{\overline{T_x}}\right)$ for an individual chosen at random from this group.

(A) 13.0
(B) 13.3
(C) 13.8
(D) 14.1
(E) 14.6

21.23. [SOA3-F03:15] For a group of individuals all age $x$, of which $30\%$ are smokers and $70\%$ are non-smokers, you are given:
i) $\delta = 0.10$
ii) $\tilde{A}_x^{\mathrm{smoker}} = 0.444$
iii) $\tilde{A}_x^{\mathrm{non-smoker}} = 0.286$
iv) $T_{x}$ is the future lifetime of $(x)$
v) $\operatorname{Var}\left(\tilde{a}_{\overline{T_x}}\right) = 8.818$
vi) $\operatorname{Var}\left(\tilde{a}_{\overline{T_x}}\right) = 8.503$

Calculate $\operatorname{Var}\left(\tilde{a}_{\overline{T_x}}\right)$ for an individual chosen at random from this group.

(A) 8.5
(B) 8.6
(C) 8.8
(D) 9.0
(E) 9.1

21.24. [CAS4A-F99:17] (2 points) A company has just assumed responsibility for paying pensions to a group of 100 people who have just turned 65. The pension will pay each of them $25,000 annually, payable continuously while they are alive. Assume that all the lives are independent, and that the same mortality table applies to all of them. In addition, you are given:
- $\delta = 0.06$
- The expected present value of the portfolio of 100 pensions is $30,000,000.
- $\tilde{A}_{65} = 0.2$

Calculate the standard deviation of the total present value of the payments for these 100 pensions.

(A) Less than $1,000,000
(B) At least $1,000,000, but less than $1,250,000
(C) At least $1,250,000, but less than $1,500,000
(D) At least $1,500,000, but less than $1,750,000
(E) At least $1,750,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 472 -->

21. ANNUITIES: VARIANCE

21.25. A special life annuity on (35) pays 1 per year at the end of each year until five years after (35)'s death. In other words, the annuity makes five annual payments after (35)'s death in addition to any payments made during (35)'s life.

You are given:

i)  $Y$  is the present value random variable for this annuity.
ii) Mortality follows the Standard Ultimate Life Table.
iii)  $i = 0.05$

Calculate  $\operatorname{Var}(Y)$ .

21.26. You are given:

i)  $A_{x} = 0.3$
ii)  ${}^{2}A_{x} = 0.16$
iii)  $d = 0.04$
iv)  $Z$  is the present value random variable for a unit whole life insurance on  $(x)$  with benefits paid at the end of the year of death.
v)  $Y$  is the present value random variable for a unit whole life annuity-due on  $(x)$ .

Calculate  $\operatorname{Cov}(Y, Z)$ .

21.27. [150-F89:13]  $T_{x}$  is the random variable for the future lifetime of  $(x)$ .

Determine  $\operatorname{Cov}(\tilde{a}_{\overline{T_x} ]},v^{T_x})$

(A)  $(\tilde{A}_x^2 -\tilde{A}_x) / \delta$
(B)  $(\tilde{A}_x^2 -\tilde{A}_x)$
(C) 0
(D)  $(^{2}\tilde{A}_{x} - \tilde{A}_{x}^{2})$
(E)  $(^{2}\tilde{A}_{x} - \tilde{A}_{x}^{2}) / \delta$

# Variance from first principles

21.28. [3-F00:20]  $Y$  is the present-value random variable for a special 3-year temporary life annuity-due on  $(x)$ . You are given:

i)  ${}_{1}p_{x} = {0.9}^{t},t \geq  0$
ii)  $K_{x}$  is the curtate-future-lifetime random variable for  $(x)$ .

iii)  $Y = \left\{ \begin{array}{ll}1.00, &amp; K_x = 0\\ 1.87, &amp; K_x = 1\\ 2.72, &amp; K_x = 2,3,\ldots \end{array} \right.$

Calculate  $\operatorname{Var}(Y)$ .

(A) 0.19

(B) 0.30

(C) 0.37

(D) 0.46

(E) 0.55

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 473 -->

EXERCISES FOR LESSON 21
451

21.29. [SOA3-F04:40] For a special 3-year temporary life annuity-due on (x), you are given:

i)

|  t | Annuity Payment | p_{x+t}  |
| --- | --- | --- |
|  0 | 15 | 0.95  |
|  1 | 20 | 0.90  |
|  2 | 25 | 0.85  |

ii)  $i = 0.06$

Calculate the variance of the present value random variable for this annuity.

(A) 91
(B) 102
(C) 114
(D) 127
(E) 139

21.30. A deferred 3-year temporary life annuity on (55) will pay 1 per year at the beginning of each year with the first payment made when the annuitant reaches age 65. You are given

i)  $10p_{55} = 0.92$
ii)  $11p_{55} = 0.90$
iii)  $12p_{55} = 0.88$
iv)  $v = 0.95$

Calculate the variance of the present value random variable for this annuity.

21.31. [M-F05:24] For a special increasing whole life annuity-due on (40), you are given:

i)  $Y$  is the present-value random variable.
ii) Payments are made once every 30 years, beginning immediately.
iii) The payment in year 1 is 10, and payments increase by 10 every 30 years.
iv)  $p_0 = 1 - \frac{t}{110}, 0 \leq t \leq 110.$
v)  $i = 0.04$

Calculate  $\operatorname{Var}(Y)$ .

(A) 10.5
(B) 11.0
(C) 11.5
(D) 12.0
(E) 12.5

Normal approximation

21.32. Fifty individuals purchase whole life annuities-due paying 100 per year. The force of mortality is a constant 0.01 and the force of interest is 0.05.

Using the normal approximation, calculate the size of the initial fund needed so that there is a  $90\%$  probability that the fund will be sufficient to make all annuity payments.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 474 -->

21. ANNUITIES: VARIANCE

21.33. [3-S01:39] A government creates a fund to pay this year's lottery winners.

You are given:

i) There are 100 winners each age 40.
ii) Each winner receives payments of 10 per year for life, payable annually, beginning immediately.
iii) Mortality follows the Standard Ultimate Life Table.
iv) The lifetimes are independent.
v)  $i = 0.05$
vi) The amount of the fund is determined, using the normal approximation, such that the probability that the fund is sufficient to make all payments is  $95\%$ .

Calculate the initial amount of the fund.

21.34. [3-F00:26] A fund is established to pay annuities to 100 independent lives age  $x$ . Each annuitant will receive 10,000 per year continuously until death. You are given:

i)  $\delta = 0.06$
ii)  $\tilde{A}_x = 0.40$
iii)  ${}^{2}\tilde{A}_{x} = 0.25$

Calculate the amount (in millions) needed in the fund so that the probability, using the normal approximation, is 0.90 that the fund will be sufficient to provide the payments.

(A) 9.74

(B) 9.96

(C) 10.30

(D) 10.64

(E) 11.10

21.35. [M-F05:11] For a group of 250 individuals age  $x$ , you are given:

i) The future lifetimes are independent.
ii) Each individual is paid 500 at the beginning of each year, if living.
iii)  $A_{x} = 0.369131$
iv)  ${}^{2}A_{x} = 0.1774113$
v)  $i = 0.06$

Using the normal approximation, calculate the size of the fund needed at inception in order to be  $90\%$  certain of having enough money to pay the life annuities.

(A) 1.43 million

(B) 1.53 million

(C) 1.63 million

(D) 1.73 million

(E) 1.83 million

21.36. [M-F06:4] For a pension plan portfolio, you are given:

i) 80 individuals with mutually independent future lifetimes are each to receive a whole life annuity-due.
ii)  $i = 0.06$
iii)

|  Age | Number of annuitants | Annual annuity payment | a x | A x | 2A x  |
| --- | --- | --- | --- | --- | --- |
|  65 | 50 | 2 | 9.8969 | 0.43980 | 0.23603  |
|  75 | 30 | 1 | 7.2170 | 0.59149 | 0.38681  |

iv)  $X$  is the random variable for the present value of total payments to the 80 annuitants.

Using the normal approximation, calculate the  $95^{\text{th}}$  percentile of the distribution of  $X$ .

(A) 1220

(B) 1239

(C) 1258

(D) 1277

(E) 1296

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 475 -->

EXERCISES FOR LESSON 21
453

21.37. An insurance company is setting up a fund to pay annuities to 800 men age 65. You are given:

i) The annuities will pay 5000 per year at the beginning of each year to each annuitant if they are alive at the time of payment, with the first payment at age 66.
ii) Future lifetimes of these men are independent.
iii) The fund will accumulate at an annual effective interest rate of 4%.
iv) $\sum_{k=0}^{\infty} \frac{k p_{65}}{1.04^k} = 10.40$
v) $\sum_{k=0}^{\infty} \frac{k p_{65} q_{65+k}}{1.04^{2k}} = 0.44$

Using the normal approximation, determine the fund needed so that there is a 99% probability that the fund will be adequate to make all annuity payments.

Additional old SOA Exam LTAM questions: F18:2(c), S20:B3(b)-(d)

Multiple choice sample questions: 5.6, 5.11

# Solutions

21.1. Since $\delta = 0$:

- The first integral $g$ is the formula for half the second moment of future lifetime; see equation (9.3).
- The payout on a continuous annuity paying 1 per year for life is $T_x$. Since the interest rate is 0, the present value of the payout is also $T_x$. The variance of $\bar{a}_{\overline{T_x}1}$ is the variance of future lifetime $T_x$, which is $\mathbf{E}\left[T_x^2\right] - \hat{\epsilon}_x^2$.

Therefore,

$$
h = 2 g - \hat{\epsilon}_x^2
$$

$$
\hat{\epsilon}_x = \sqrt{2 g - h} \quad (\mathbf{D})
$$

21.2. We need $A_{x:\overline{50}1}$ and $^2 A_{x:\overline{50}1}$.

$$
A_{x:\overline{50}1} = 0.1443 + \frac{0.7}{1.05^{30}} = 0.306264
$$

$$
\mathbf{E}[Y] = \bar{a}_{x:\overline{50}1} = \frac{(1 - 0.3063)(1.05)}{0.05} = 14.5685
$$

$$
^2 A_{x:\overline{50}1} = 0.0694 + \frac{0.7}{1.05^{60}} = 0.106875
$$

$$
\begin{array}{l}
\operatorname{Var}(Y) = \frac{^2 A_{x:\overline{50}1} - A_{x:\overline{50}1}^2}{d^2} \\
= \frac{0.106875 - 0.306264^2}{(0.05/1.05)^2} = 5.7671 \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[Y^2] = \operatorname{Var}(Y) + \mathbf{E}[Y]^2 \\
= 5.7671 + 14.5685^2 = \boxed{218.01} \quad (\mathbf{D})
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 476 -->

21. ANNUITIES: VARIANCE

21.3. If the temporary life annuity $Y'$ were not special but paid benefits at the beginning of each year, then

$$
Y' = \frac{1 - Z}{d}
$$

Since $Y = vY'$

$$
Y = \frac{v(1 - Z)}{d} = \frac{1 - Z}{i}
$$

$$
\operatorname{Var}(Y) = \frac{\operatorname{Var}(Z)}{i^2} = \frac{0.02}{0.05^2} = \boxed{8.0} \quad \text{(A)}
$$

21.4. If $Z$ is the random variable for an insurance,

$$
\begin{aligned}
\operatorname{Var}(\tilde{a}_{\overline{T1}}) &amp;= \frac{\operatorname{Var}(Z)}{\delta^2} \\
&amp;= \frac{\frac{2\tilde{A}_x - A_x^2}{\delta^2}}{\delta^2} \\
&amp;= \frac{\mu / (\mu + 2\delta) - (\mu / (\mu + \delta))^2}{\delta^2} \\
&amp;= \frac{\frac{1}{9} - \left(\frac{1}{5}\right)^2}{16k^2} \\
&amp;\quad \frac{100}{9} = \frac{1}{225k^2} \\
&amp;k = \frac{1}{50} = \boxed{0.02} \quad \text{(D)}
\end{aligned}
$$

21.5. We'll express $Y$ in terms of insurance, then use $\tilde{A}_x = 1 - \delta \tilde{a}_x$. First we need $\delta$.

$$
\begin{aligned}
5 &amp;= \tilde{a}_x = \frac{1}{\mu + \delta} \\
4 &amp;= 2\tilde{a}_x = \frac{1}{\mu + 2\delta} \\
0.2 &amp;= \mu + \delta \\
0.25 &amp;= \mu + 2\delta \\
\delta &amp;= 0.05 \\
\mu &amp;= 0.15
\end{aligned}
$$

Now we can calculate $\operatorname{Var}(Y)$.

$$
\begin{aligned}
\operatorname{Var}(Y) &amp;= \frac{\frac{2\tilde{A}_x - \tilde{A}_x^2}{\delta^2}}{\delta^2} \\
&amp;= \frac{(1 - 2\delta^2 \tilde{a}_x) - (1 - \delta \tilde{a}_x)^2}{\delta^2} \\
&amp;= \frac{1 - 2(0.05)(4) - (1 - 0.05(5))^2}{0.05^2} = \boxed{15} \quad \text{(A)}
\end{aligned}
$$

If you memorized equation (21.6) you could calculate $\operatorname{Var}(Y)$ directly, but I don't think it's worth memorizing it.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 477 -->

EXERCISE SOLUTIONS FOR LESSON 21
455

21.6. Since $\bar{a}_x = (1 - \bar{A}_x) / 2\delta$ (formula (21.5)), we can back out $\delta$:

$$
\begin{array}{l}
\frac{1 - 0.4}{2\delta} = 15 \\
0.6 = 30\delta \\
\delta = 0.02
\end{array}
$$

By a version of formula (21.6) without the $m$'s, with $Y$ being the random variable for our annuity,

$$
\operatorname{Var}(Y) = \frac{2(\bar{a}_x - \bar{a}_x)}{\delta} - (\bar{a}_x)^2
$$

so the second moment of $Y$, the variance plus the mean squared, is the first summand of this expression, and we have

$$
\begin{array}{l}
\frac{2(\bar{a}_x - 15)}{0.02} = 400 \\
2(\bar{a}_x - 15) = 8 \\
\bar{a}_x = \boxed{19}
\end{array}
$$

21.7. The variance of the annuity is $\operatorname{Var}(Y) = \mathbf{E}[Y^2] - \mathbf{E}[Y]^2 = 240 - 15^2 = 15$. Using equation (21.3),

$$
\begin{array}{l}
15 = \frac{2\bar{A}_x - \bar{A}_x^2}{0.05^2} \\
0.0375 = 2\bar{A}_x - \bar{A}_x^2
\end{array}
$$

However, $\bar{A}_x = 1 - \delta \bar{a}_x = 1 - 0.05(15) = 0.25$. Therefore, $\bar{A}_x = 0.0375 + 0.25^2 = \boxed{0.1}$. Alternatively, using formula (21.6):

$$
\begin{array}{l}
\operatorname{Var}(Y) = \frac{2(\bar{a}_x - \bar{a}_x)}{\delta} - \bar{a}_x^2 \\
\mathbf{E}[Y^2] = \frac{2(\bar{a}_x - \bar{a}_x)}{\delta} \\
240 = \frac{2(15 - \bar{a}_x)}{0.05} \\
12 = 2(15 - \bar{a}_x) \\
\bar{a}_x = 9
\end{array}
$$

Then using the relationship $\bar{A}_x = 1 - 2\delta \bar{a}_x$, we get

$$
2\bar{A}_x = 1 - 0.1(9) = \boxed{0.1}
$$

21.8. The variance of the annuity is $\operatorname{Var}(Y) = \mathbf{E}[Y^2] - \mathbf{E}[Y]^2 = 288 - 15^2 = 63$. Using equation (21.10),

$$
\begin{array}{l}
63 = \frac{2A_x - A_x^2}{0.05^2} \\
0.1575 = 2A_x - A_x^2
\end{array}
$$

However, $A_x = 1 - d\bar{a}_x = 1 - 0.05(15) = 0.25$. Therefore, $2A_x = 0.1575 + 0.25^2 = \boxed{0.22}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 478 -->

21. ANNUITIES: VARIANCE

Alternatively, using formula (21.12):

$$
\operatorname {V a r} (Y) = \frac {2 (\bar {a} _ {x} - \bar {a} _ {x})}{d} + \bar {a} _ {x} - \bar {a} _ {x} ^ {2}
$$

$$
\mathbf {E} [ Y ^ {2} ] = \frac {2 (\bar {a} _ {x} - \bar {a} _ {x})}{d} + \bar {a} _ {x}
$$

$$
2 8 8 = \frac {2 (1 5 - \bar {a} _ {x})}{0 . 0 5} + \bar {a} _ {x} = 6 0 0 - 3 9 (\bar {a} _ {x})
$$

$$
{ } ^ { 2 } \bar { a } _ { x } = \frac { 3 1 2 } { 3 9 } = 8
$$

Then using the relationship  ${}^2 A_x = 1 - {}^2 d{}^2\bar{a}_x$ , we get

$$
{ } ^ { 2 } A _ { x } = 1 - \left( 2 ( 0 . 0 5 ) - 0 . 0 5 ^ { 2 } \right) ( 1 0 ) = \boxed { 0 . 2 2 }
$$

21.9. By formula (21.3), the variance of  $Y$  is

$$
\operatorname {V a r} (Y) = \frac {\bar {A} _ {x} - \bar {A} _ {x} ^ {2}}{\delta^ {2}}
$$

and the numerator of that is

$$
\begin{array}{l} \frac {\mu}{\mu + 2 \delta} - \left(\frac {\mu}{\mu + \delta}\right) ^ {2} = \frac {\mu (\mu + \delta) ^ {2} - \mu^ {2} (\mu + 2 \delta)}{(\mu + 2 \delta) (\mu + \delta) ^ {2}} \\ = \frac {\mu^ {3} + 2 \mu^ {2} \delta + \mu \delta^ {2} - \mu^ {3} - 2 \mu^ {2} \delta}{(\mu + 2 \delta) (\mu + \delta) ^ {2}} \\ = \frac {\mu \delta^ {2}}{(\mu + 2 \delta) (\mu + \delta) ^ {2}} \\ \end{array}
$$

Divide this by  $\delta^2$ , and add the square of the mean of  $Y$  to obtain the second moment.

$$
\begin{array}{l} \mathbf {E} [ Y ^ {2} ] = \frac {\mu}{(\mu + 2 \delta) (\mu + \delta) ^ {2}} + \left(\frac {1}{\mu + \delta}\right) ^ {2} \\ = \frac {\mu + \mu + 2 \delta}{(\mu + 2 \delta) (\mu + \delta) ^ {2}} \\ = \frac {2}{(\mu + 2 \delta) (\mu + \delta)} \\ \end{array}
$$

Substitute  $\delta = 0.06$  and set the second moment equal to 125.

$$
\begin{array}{l} \frac {2}{(\mu + 0 . 1 2) (\mu + 0 . 0 6)} = 1 2 5 \\ \mu^ {2} + 0. 1 8 \mu + 0. 0 0 7 2 = \frac {1}{6 2 . 5} = 0. 0 1 6 \\ \mu^ {2} + 0. 1 8 \mu - 0. 0 0 8 8 = 0 \\ \end{array}
$$

$$
\mu = \frac {- 0 . 1 8 + \sqrt {0 . 1 8 ^ {2} + 4 (0 . 0 0 8 8)}}{2} = 0. 0 4
$$

Alternatively, use formula (21.6):

$$
\mathbf {E} [ Y ^ {2} ] = \frac {2 (\bar {a} _ {x} - \bar {a} _ {x})}{\delta}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 479 -->

EXERCISE SOLUTIONS FOR LESSON 21
457

$$
62.5 = \frac{1/(0.06 + \mu) - 1/(0.12 + \mu)}{0.06}
$$

where in the numerator we used that for constant force of mortality, $\tilde{a}_x = 1 / (\mu + \delta)$. Solving for $\mu$,

$$
\begin{array}{l}
3.75 = \frac{1}{0.06 + \mu} - \frac{1}{0.12 + \mu} = \frac{0.06}{(0.06 + \mu)(0.12 + \mu)} \\
\mu^2 + 0.18\mu + (0.06)(0.12) - \frac{0.06}{3.75} = 0 \\
\mu^2 + 0.18\mu - 0.0088 = 0 \\
\mu = \frac{-0.18 + 0.26}{2} = 0.04 \\
\end{array}
$$

The second moment of a whole life insurance is $\mu / (\mu + 2\delta) = 0.04 / 0.16 = \boxed{0.25}$.

21.10. This exercise is most easily done with formula (21.12).

$$
\operatorname{Var}(Y) = \frac{2(12 - 8)}{0.05} + 8 - 12^2 = \boxed{24}
$$

If you didn't memorize that formula, you could calculate insurance moments:

$$
\begin{array}{l}
A_x = 1 - 0.05(12) = 0.4 \\
^2 d = 2d - d^2 = 0.1 - 0.05^2 = 0.0975 \\
^2 A_x = 1 - 0.0975(8) = 0.22 \\
\operatorname{Var}(Y) = \frac{0.22 - 0.4^2}{0.05^2} = \boxed{24} \\
\end{array}
$$

21.11. We will calculate the variance of $\tilde{a}_{\overline{T_x}]}$. The second moment is the sum of the variance and the mean (15) squared. We will express the annuity in terms of insurance.

$$
\begin{array}{l}
\operatorname{Var}(\tilde{a}_{\overline{T_x}]}) = \frac{^2 \tilde{A}_x - \tilde{A}_x^2}{0.05^2} \\
= \frac{1 - 0.1(9) - (1 - 0.05(15))^2}{0.05^2} \\
= \frac{0.0375}{0.05^2} = 15 \\
\mathbf{E}[\tilde{a}_{\overline{T_x}]}^2] = 15 + 15^2 = \boxed{240} \quad (\mathbf{D}) \\
\end{array}
$$

Once again, it's slightly faster with equation (21.6).

21.12.

$$
\begin{array}{l}
\operatorname{Var}(\tilde{a}_{\overline{T_x}]}) = \frac{(\mu / (\mu + 2\delta) - (\mu / (\mu + \delta))^2)}{\delta^2} \\
= \frac{\frac{1}{3} - \left(\frac{1}{2}\right)^2}{\mu^2} \\
= \frac{1}{12\mu^2} \\
\end{array}
$$

which is the same as (A).

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 480 -->

21. ANNUITIES: VARIANCE

21.13. Since this annuity is for only 3 years, there are only 3 alternatives for the value of the payment, so this could be worked out directly, and the official solution did so. However, it looks a little easier to use the formula relating temporary annuities to endowment insurances. We calculate the moments of a 3-year endowment insurance when $ \frac{1}{10} \frac{A_{30:51}}{30} = \frac{1}{50} \sum_{t=1}^{3} \frac{1}{1.05^t} + \frac{47}{50} \left( \frac{1}{1.05^3} \right) $

$$
\begin{array}{l}
= \frac{1}{50} \left( \frac{1 - (1/1.05)^3}{0.05} \right) + \frac{0.94}{1.05^3} \\
= 0.02(2.723248) + 0.94(0.863838) = 0.866472
\end{array}
$$

$$
\begin{array}{l}
^2 A_{30:51} = \frac{1}{50} \sum_{t=1}^{3} \frac{1}{1.05^{2t}} + \frac{47}{50} \left( \frac{1}{1.05^6} \right) \\
= \frac{1}{50} \left( \frac{1 - (1/1.05)^6}{1.05^2 - 1} \right) + \frac{0.94}{1.05^6} \\
= 0.02(2.475947) + 0.94(0.746215) = 0.750961
\end{array}
$$

Now we can use the formula for variance of annuities in terms of endowment insurances.

$$
\begin{array}{l}
\operatorname{Var}(Y) = \frac{^2 A_{30:51} - (A_{30:51})^2}{d^2} \\
= \frac{0.750961 - 0.866472^2}{(0.05/1.05)^2} \\
= \frac{1.05^2(0.00018717)}{0.05^2} = \boxed{0.082541} \tag{A}
\end{array}
$$

21.14.

$$
\begin{array}{l}
4 = \operatorname{Var}(\tilde{a}_{\overline{71}}) = \frac{^2 \tilde{A}_x - \tilde{A}_x^2}{0.10^2} \\
0.04 = 0.08 - \tilde{A}_x^2 \\
\tilde{A}_x = 0.2 \\
\tilde{a}_x = \frac{1 - 0.2}{0.1} = \boxed{8} \tag{D}
\end{array}
$$

21.15.

$$
{}_n E_x = e^{-(0.04 + 0.06)n}
$$

$$
\frac{\partial}{\partial n} \left( {}_n E_x \right) = \boxed{-0.1e^{-0.1n}} \tag{B}
$$

21.16.

$$
\operatorname{Var}(\tilde{a}_{\overline{71}}) = \frac{\frac{0.04}{0.04 + 2(0.06)} - \left( \frac{0.04}{0.04 + 0.06} \right)^2}{0.06^2} = 25
$$

The standard deviation is $\sqrt{25} = \boxed{5}$. (A)

21.17. Under constant force of mortality,

$$
\begin{array}{l}
\tilde{a}_{x:m} = \frac{1 - e^{-(\mu + \delta)n}}{\mu + \delta} \\
= \frac{1 - e^{-(0.04 + 0.06)n}}{0.04 + 0.06} \\
= \boxed{10(1 - e^{-0.1n})} \tag{B}
\end{array}
$$

21.18. Based on the previous answer, (C) But even if you didn't get the last answer, since $\mu$ and $\delta$ are independent of $x$, $\tilde{a}_{x:m}$ must also be.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 481 -->

EXERCISE SOLUTIONS FOR LESSON 21
459

21.19. The exercise would have the same solution if all the $\pi$'s were removed.

We use $\tilde{A}_{x:\pi} = 1 - \delta \tilde{a}_{x:\pi}$. Doubling the force of interest, $\tilde{A}_{x:\pi} = 1 - 2\delta (\tilde{a}_{x:\pi})$. By formula (21.4),

$$
\begin{array}{l}
\operatorname{Var}(Y) = \frac{2\tilde{A}_{x:\pi} - \tilde{A}_{x:\pi}^2}{\delta^2} \\
= \frac{1 - 2\delta (2\tilde{a}_{x:\pi}) - (1 - \delta \tilde{a}_{x:\pi})^2}{\delta^2} \\
= \frac{1 - 0.19(3.6) - (1 - 0.095(4.9))^2}{0.095^2} \\
= \frac{0.030310}{0.095^2} = \boxed{3.3584} \quad \text{(C)}
\end{array}
$$

21.20. The mean of an exponential annuity is $1 / (\mu + \delta)$ and $\delta = \mu$, so

$$
\begin{array}{l}
\frac{1}{2\mu} = 12.5 \\
\mu = \delta = 0.04 \\
\tilde{A}_x = \frac{\mu}{2\mu} = \frac{1}{2} \\
\tilde{A}_x = \frac{\mu}{3\mu} = \frac{1}{3} \\
\operatorname{Var}(\tilde{a}_{\overline{T}_x}) = \frac{\frac{1}{3} - \frac{1}{4}}{0.04^2} = \frac{25^2}{12}
\end{array}
$$

The standard deviation is $25 / \sqrt{12} = \boxed{7.2169}$. (E)

21.21. We will use formula (21.3) on page 439. First we back out $c$. For an exponential insurance, $\tilde{A}_x = \mu / (\mu + \delta)$.

$$
\begin{array}{l}
0.3443 = \frac{c}{c + 0.08} \\
= 1 - \frac{0.08}{c + 0.08} \\
\end{array}
$$

$$
\begin{array}{l}
\frac{0.08}{c + 0.08} = 1 - 0.3443 = 0.6557 \\
c + 0.08 = \frac{0.08}{0.6557} \\
c = \frac{0.08}{0.6557} - 0.08 = 0.0420
\end{array}
$$

Now we can calculate the variance.

$$
2\tilde{A}_x = \frac{\mu}{\mu + 2\delta} = \frac{0.0420}{0.0420 + 0.16} = 0.2079
$$

$$
\operatorname{Var}\left(\tilde{a}_{\overline{T}_x}\right) = \frac{2\tilde{A}_x - \tilde{A}_x^2}{\delta^2} = \frac{0.2079 - 0.3443^2}{0.08^2} = \boxed{13.962} \quad \text{(B)}
$$

21.22. We'll use the formula relating annuities to insurances. The first and second moments are weighted averages of the moments for smokers and the moments for non-smokers. For non-smokers, $\tilde{A}_x = 3/11$ and $\tilde{A}_x = 3/19$, while for smokers $\tilde{A}_x = 6/14$ and $\tilde{A}_x = 6/22$. So overall

$$
\tilde{A}_x = 0.3\left(\frac{6}{14}\right) + 0.7\left(\frac{3}{11}\right) = 0.319481
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 482 -->

21. ANNUITIES: VARIANCE

$$
{}^2 \tilde{A}_x = 0.3 \left(\frac{6}{22}\right) + 0.7 \left(\frac{3}{19}\right) = 0.192344
$$

$$
\operatorname{Var} \left(\tilde{a}_{\overline{T_x} |}\right) = \frac{0.192344 - 0.319481^2}{0.08^2} = \boxed{14.1056} \quad \text{(D)}
$$

Note that the variance of the annuity is not the weighted average of the variances of the components. See Section 4.2 for a discussion of the conditional variance formula, the correct method of calculating the variance using the moments of the components.

21.23. The official solution has many methods for doing this. I prefer the method they call the shortest method, the one using the conditional variance formula. Unlike them, I would also use the Bernoulli shortcut and shorten the solution even more!

The conditional variance formula says that

$$
\operatorname{Var} \left(\tilde{a}_{\overline{T_x} |}\right) = \mathbf{E} \left[ \operatorname{Var} \left(\tilde{a}_{\overline{T_x} |} \mid S\right) \right] + \operatorname{Var} \left(\mathbf{E} \left[ \tilde{a}_{\overline{T_x} |} \mid S \right]\right)
$$

where $S$ is smoking habit. We calculate the expected values of the annuities using formula (20.2).

$$
\tilde{a}_x^{\text{smoker}} = \frac{1 - 0.444}{0.1} = 5.56
$$

$$
\tilde{a}_x^{\text{non-smoker}} = \frac{1 - 0.286}{0.1} = 7.14
$$

By the Bernoulli shortcut, the variance of these expected values over the two smoking habits is

$$
\left((7.14 - 5.56)^2\right)(0.3)(0.7) = 0.5242.
$$

The expected value of the variances of the annuities over the two smoking habits is $0.3(8.818) + 0.7(8.503) = 8.5975$. Therefore, the answer is $8.5975 + 0.5242 = \boxed{9.1217}$. (E)

The second method they present uses the fact that any moment of a mixture$^2$ is the weighted average of the individual moments. We can obtain the second moments of each component by adding the variance and mean squared, and at the end we can get the variance by subtracting the mean squared from the second moment. In the following, $a$'s and $A$'s without superscripts are for a randomly drawn individual.

$$
\mathbf{E} \left[ \tilde{a}_{\overline{T_x} |}^{\text{smoker}} \right] = \tilde{a}_x^{\text{smoker}} = \frac{1 - \tilde{A}_x^{\text{smoker}}}{\delta} = \frac{1 - 0.444}{0.10} = 5.56
$$

$$
\mathbf{E} \left[ \tilde{a}_{\overline{T_x} |}^{\text{non-smoker}} \right] = \tilde{a}_x^{\text{non-smoker}} = \frac{1 - \tilde{A}_x^{\text{non-smoker}}}{\delta} = \frac{1 - 0.286}{0.10} = 7.14
$$

$$
\mathbf{E} \left[ \tilde{a}_{\overline{T_x} |} \right] = 0.3(5.56) + 0.7(7.14) = 6.666
$$

$$
\mathbf{E} \left[ \left(\tilde{a}_{\overline{T_x} |}^{\text{smoker}}\right)^2 \right] = 8.818 + 5.56^2 = 39.7316
$$

$$
\mathbf{E} \left[ \left(\tilde{a}_{\overline{T_x} |}^{\text{non-smoker}}\right)^2 \right] = 8.503 + 7.14^2 = 59.4826
$$

$$
\mathbf{E} \left[ \left(\tilde{a}_{\overline{T_x} |}\right)^2 \right] = 0.3(39.7316) + 0.7(59.4826) = 53.5573
$$

$$
\operatorname{Var} \left(\tilde{a}_{\overline{T_x} |}\right) = 53.5573 - 6.666^2 = \boxed{9.1217}
$$

Check the official solution if you are interested in a third method.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 483 -->

EXERCISE SOLUTIONS FOR LESSON 21
461

21.24. Let $Y$ be the random variable for a pension of 1. Note that by the second bullet, $\tilde{a}_{65} = \frac{30,000,000}{(25,000)(100)} = 12$.

$$
\begin{array}{l}
\operatorname{Var}(Y) = \frac{\sqrt[2]{A_{65}} - \tilde{A}_{65}^{2}}{0.06^{2}} \\
= \frac{0.2 - (1 - 0.06(12))^{2}}{0.06^{2}} \\
= 33 \frac{7}{9}
\end{array}
$$

The standard deviation of total payments is

$$
25,000 \sqrt{(100)(33\frac{7}{9})} = 1,452,966 \quad \text{(C)}
$$

21.25. This annuity can be viewed as a 4-year certain annuity-immediate followed by a whole life annuity-due for which each payment is made five years later than usual. For example, if the annuitant dies in the first year, payments are made at times 1, 2, 3, 4, 5. The first 4 of these payments are a 5-year certain annuity-immediate, and the fifth payment is a 5-year postponed life annuity-due. If the annuitant dies in the second year, the same five payments are made, and in addition a payment is made at time 6, so the 5-year postponed life annuity-due pays at times 5 and 6.

The certain annuity-immediate has no variance. The postponed whole life annuity-due is $v^5$ times a whole life annuity-due starting at time 0, so its variance is $v^{10}$ times the variance of a whole life annuity-due on (35), which is

$$
\frac{\sqrt[2]{A_{35}} - A_{35}^{2}}{d^{2}} = \frac{0.01601 - 0.09653^{2}}{(0.05/1.05)^{2}} = 2.95115
$$

The answer is $\operatorname{Var}(Y) = 2.95115 / 1.05^{10} = 1.81175$.

Another method for solving this question is to express this annuity as a whole life annuity-immediate plus a whole life insurance. The whole life insurance pays a 5-year certain annuity-due at the end of the year of death. Let $Y$ be a whole life annuity-immediate of 1 per year and $Z$ a whole life insurance paying 1 at the end of the year of death. Then we want

$$
\operatorname{Var}(Y + Z \tilde{a}_{\text{51}}) = \operatorname{Var}(Y) + (\tilde{a}_{\text{51}})^{2} \operatorname{Var}(Z) + 2 \tilde{a}_{\text{51}} \operatorname{Cov}(Y, Z)
$$

First, $\tilde{a}_{\text{51}} = (1 - 1/1.05^5) / (0.05/1.05) = 4.545951$. Then using the Standard Ultimate Life Table:

$$
\operatorname{Var}(Z) = \sqrt[2]{A_{35}} - A_{35}^{2} = 0.01601 - 0.9653^{2} = 0.006692
$$

$$
\operatorname{Var}(Y) = \frac{\operatorname{Var}(Z)}{d^{2}} = \frac{0.006692(1.05^{2})}{0.05^{2}} = 2.951154
$$

Now, $Y = (1 - Z)/d$, so $\mathbf{E}[YZ] = \mathbf{E}[Z - Z^2]/d$. So

$$
\mathbf{E}[Z] = 0.09653
$$

$$
\mathbf{E}[Y] = 18.9728
$$

$$
\mathbf{E}[YZ] = \frac{(0.09653 - 0.01601)(1.05)}{0.05} = 1.69092
$$

$$
\operatorname{Cov}(Y, Z) = 1.69092 - (18.9728)(0.09653) = -0.140524
$$

So the variance we want to calculate is

$$
\operatorname{Var}(Y + Z \tilde{a}_{\text{51}}) = 2.951154 + (4.545951^{2})(0.006692) + 2(-0.140524)(4.545951) = 1.81181
$$

The difference between this and the previous answer is due to rounding in the Standard Ultimate Life Table.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 484 -->

21. ANNUITIES: VARIANCE

Alternatively³, to avoid calculating covariance, you may express the annuity as an insurance as follows. Let $Y^*$ be the random variable for our special annuity. Then

$$
\begin{array}{l}
Y^* = Y + \bar{a}_{\text{SI}} Z \\
= \left(\frac{1 - v^{K+1}}{d} - 1\right) + \bar{a}_{\text{SI}} v^{K+1} \\
= \left(\frac{1}{d} - 1\right) - \left(\frac{1}{d} - \bar{a}_{\text{SI}}\right) v^{K+1} \\
\operatorname{Var}(Y^*) = \left(\frac{1}{d} - \bar{a}_{\text{SI}}\right)^2 \operatorname{Var}(Z)
\end{array}
$$

Using the values we calculated above,

$$
\operatorname{Var}(Y^*) = \left(\frac{1.05}{0.05} - 4.545951\right)^2 (0.006692) = \boxed{1.81176}
$$

21.26.

$$
\begin{array}{l}
\operatorname{Cov}(Y, Z) = \operatorname{Cov}\left(v^{K_x + 1}, \frac{1 - v^{K_x + 1}}{d}\right) \\
= -\frac{1}{d} \operatorname{Cov}\left(v^{K_x + 1}, v^{K_x + 1}\right) \\
= -\frac{2A_x - A_x^2}{d} \\
= -\frac{0.16 - 0.3^2}{0.04} = \boxed{-1.75}
\end{array}
$$

21.27. A varied repeat of the previous exercise.

$$
\begin{array}{l}
\operatorname{Cov}(\bar{a}_{\text{Tx}}', v^{\text{Tx}}) = \operatorname{Cov}\left(\frac{1 - v^{\text{Tx}}}{\delta}, v^{\text{Tx}}\right) \\
= -\frac{1}{\delta} \operatorname{Cov}\left(v^{\text{Tx}}, v^{\text{Tx}}\right) \\
= -\frac{\operatorname{Var}(v^{\text{Tx}})}{\delta} \\
= \frac{\bar{A}_x^2 - 2\bar{A}_x}{\delta} \quad \text{(A)}
\end{array}
$$

21.28. We calculate the first and second moments. Note that $q_x = 0.1$, $_{1|}q_x = 0.09$, and $_{2}p_x = 0.81$.

$$
\mathbf{E}[Y] = 0.1(1) + 0.09(1.87) + 0.81(2.72) = 2.4715
$$

$$
\mathbf{E}[Y^2] = 0.1(1^2) + 0.09(1.87^2) + 0.81(2.72^2) = 6.407425
$$

$$
\operatorname{Var}(Y) = 6.407425 - 2.4715^2 = \boxed{0.299113} \quad \text{(B)}
$$

21.29. Let $Y$ be the present value random variable. It's easy to calculate the mean with this data:

$$
\mathbf{E}[Y] = 15 + 20\left(\frac{0.95}{1.06}\right) + 25\left(\frac{(0.95)(0.90)}{1.06^2}\right) = 51.9482
$$

but as mentioned in example 21C, calculating the second moment requires using the definition. The annuity is worth 15 if death occurs in the first year, $15 + 20/1.06 = 33.8679$ if death occurs in the second year, and $33.8679 + 25/1.06^2 =$

³Shown to me by Mario Mendiola

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 485 -->

EXERCISE SOLUTIONS FOR LESSON 21
463

56.1178 if death occurs later. The probabilities are $q_{x} = 0.05$ for death in the first year, $\frac{1}{11} q_{x} = (0.95)(0.1) = 0.095$ for death in the second year, and $1 - 0.05 - 0.095 = 0.855$ for death after the second year. So

$$
\mathbf {E} [ Y ^ {2} ] = 0. 0 5 (1 5 ^ {2}) + 0. 0 9 5 (3 3. 8 6 7 9 ^ {2}) + 0. 8 5 5 (5 6. 1 1 7 8 ^ {2}) = 2 8 1 2. 7 9 4
$$

$$
\operatorname {V a r} (Y) = \mathbf {E} [ Y ^ {2} ] - \mathbf {E} [ Y ] ^ {2} = 2 8 1 2. 7 9 4 - 5 1. 9 4 8 2 ^ {2} = \boxed {1 1 4. 1 8} \quad (\mathbf {C})
$$

To simplify the calculations, you can ignore the constant payment of 15, and calculate the variance of payments of 0, 5, and 10 in years 0, 1, and 2.

21.30. The possible present values of the annuity are 0 (probability 0.08), $v^{10}$ (probability 0.02), $v^{10} + v^{11}$ (probability 0.02), and $v^{10} + v^{11} + v^{12}$ (probability 0.88). We calculate the moments. Let $Y$ be the random variable.

$$
v ^ {1 0} = 0. 5 9 8 7 3 7
$$

$$
v ^ {1 0} + v ^ {1 1} = 1. 1 6 7 5 3 7
$$

$$
v ^ {1 0} + v ^ {1 1} + v ^ {1 2} = 1. 7 0 7 8 9 7
$$

$$
\mathbf {E} [ Y ] = 0. 0 2 (0. 5 9 8 7 3 7 + 1. 1 6 7 5 3 7) + 0. 8 8 (1. 7 0 7 8 9 7) = 1. 5 3 8 2 7 5
$$

$$
\mathbf {E} [ Y ^ {2} ] = 0. 0 2 (0. 5 9 8 7 3 7 ^ {2} + 1. 1 6 7 5 3 7 ^ {2}) + 0. 8 8 (1. 7 0 7 8 9 7 ^ {2}) = 2. 6 0 1 3 1 6
$$

$$
\operatorname {V a r} (Y) = 2. 6 0 1 3 1 6 - 1. 5 3 8 2 7 5 ^ {2} = \boxed {0. 2 3 5 0 3}
$$

21.31. It is not true that $\mathbf{E}[Y^2] = \sum v_t^t p_x b_t^2$. Instead, we'll calculate the three possibilities and their probabilities and calculate the variance directly.

For one payment, the value is 10 and the probability is the probability of survival less than 30 years, or $3/7$.

For two payments, the value is $10 + 20 / 1.04^{30} = 16.16637$ and the probability is the probability of survival 30-60 years, or $\frac{3}{7}$.

For three payments, the value is $16.16637 + 30 / 1.04^{60} = 19.01819$ and the probability is $1/7$.

$$
\mathbf {E} [ Y ] = \frac {3}{7} (1 0) + \frac {3}{7} (1 6. 1 6 6 3 7) + \frac {1}{7} (1 9. 0 1 8 1 9) = 1 3. 9 3 1 0
$$

$$
\mathbf {E} [ Y ^ {2} ] = \frac {3}{7} (1 0 ^ {2}) + \frac {3}{7} (1 6. 1 6 6 3 7 ^ {2}) + \frac {1}{7} (1 9. 0 1 8 1 9 ^ {2}) = 2 0 6. 5 3 5 2
$$

$$
\operatorname {V a r} (Y) = 2 0 6. 5 3 5 2 - 1 3. 9 3 1 0 ^ {2} = \boxed {1 2. 4 6} \quad (\mathbf {E})
$$

To simplify the calculations, you may ignore the constant payment of 10 at time 0, and calculate the variance of payments of 0, 10, and 20 at times 0, 30, and 60.

21.32. The mean of an annual insurance of 1 is

$$
\begin{array}{l}
A _ {x} = \sum_ {k = 0} ^ {\infty} v ^ {k + 1} _ {k} p _ {x} q _ {x + k} \\
= \sum_ {k = 0} ^ {\infty} e ^ {- 0. 0 5 (k + 1)} e ^ {- 0. 0 1 k} \left(1 - e ^ {- 0. 0 1}\right) \\
= e ^ {- 0. 0 5} \left(1 - e ^ {- 0. 0 1}\right) \sum_ {k = 0} ^ {\infty} e ^ {- 0. 0 6 k} \\
= \frac {e ^ {- 0 . 0 5} \left(1 - e ^ {- 0 . 0 1}\right)}{1 - e ^ {- 0 . 0 6}} = 0. 1 6 2 5 2 8 \\
\end{array}
$$

The second moment of an annual insurance of 1 is the same formula at twice the interest rate, or

$$
{ } ^ { 2 } A _ { x } = \frac { e ^ { - 0 . 1 0 } \left( 1 - e ^ { - 0 . 0 1 } \right) } { 1 - e ^ { - 0 . 1 1 } } = 0. 0 8 6 4 3 2
$$

We need $d$, and $\delta = \ln (1 + i)$, so

$$
1 + i = e ^ {0. 0 5} = 1. 0 5 1 2 7 1
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 486 -->

21. ANNUITIES: VARIANCE

$$
d = 1 - \frac {1}{1 + i} = 0.048771
$$

So the mean and variance of an annuity-due of 1, random variable $Y$, are

$$
\begin{array}{l}
\mathbf{E}[Y] = \frac{1 - A_x}{d} = \frac{1 - 0.162528}{0.048771} = 17.172 \\
\operatorname{Var}(Y) = \frac{^2A_x - A_x^2}{d^2} \\
= \frac{0.086432 - 0.162528^2}{0.048771^2} = 25.232 \\
\end{array}
$$

Therefore, the fund needed is for 50 annuities of 100 per year is

$$
(50)(100)(17.172) + (100)(1.282)\sqrt{(50)(25.232)} = \boxed{90,412}.
$$

21.33. Apparently an annuity-due was intended. We calculate the mean and variance of an annuity of 1. The mean is $\bar{a}_{40} = 18.4578$. By formula (21.10), the variance is

$$
\frac{^2A_{40} - A_{40}^2}{d^2} = \frac{0.02347 - 0.12106^2}{(0.05/1.05)^2} = 3.8872
$$

The fund is

$$
(100)(10)(18.4578) + (10)(1.645)\sqrt{(100)(3.8872)} = \boxed{18,782}
$$

21.34. For an annuity of 1, the mean is $(1 - 0.40)/0.06 = 10$ and the variance is $(0.25 - 0.40^2)/0.06^2 = 25$. The fund is

$$
(100)(10,000)(10) + 10,000(1.282)\sqrt{(100)(25)} = \boxed{10,641,000} \quad (\mathbf{D})
$$

21.35. Let $Y$ be an annuity of 1 on one individual. By formula (19.1),

$$
\mathbf{E}[Y] = \frac{1 - A_x}{d} = \frac{(1 - 0.369131)(1.06)}{0.06} = 11.14535
$$

By formula (21.3),

$$
\operatorname{Var}(Y) = \frac{^2A_x - A_x^2}{d^2} = \frac{(0.1774113 - 0.369131^2)(1.06^2)}{0.06^2} = 12.84450
$$

The mean of 250 annuities of 500 is $250(500)(11.14535) = 1,393,169$. The standard deviation of 250 annuities of 500 is $500\sqrt{250}\sqrt{12.84450} = 28,333$. The normal approximation of the $90^{\text{th}}$ percentile is $1,393,169 + 1.282(28,333) =$

$$
\boxed{1,429,492} \quad (\mathbf{A})
$$

21.36. Let $Y_x$ be the present value random variable for an annuity to $(x)$. For the variance, use formula (21.3), $\operatorname{Var}(Y_x) = \left( \frac{^2A_x - A_x^2}{d^2} \right) / d^2$.

$$
\mathbf{E}[Y_{65}] = \bar{a}_{65} = 9.8969
$$

$$
\operatorname{Var}(Y_{65}) = \frac{0.23603 - 0.43980^2}{(0.06/1.06)^2} = 13.29779
$$

$$
\mathbf{E}[Y_{75}] = \bar{a}_{75} = 7.2170
$$

$$
\operatorname{Var}(Y_{75}) = \frac{0.38681 - 0.59149^2}{(0.06/1.06)^2} = 11.53237
$$

For the entire portfolio:

$$
\mathbf{E}\left[\sum_{i=1}^{50} 2Y_{65} + \sum_{i=1}^{30} Y_{75}\right] = 100(9.8969) + 30(7.2170) = 1206.20
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 487 -->

QUIZ SOLUTIONS FOR LESSON 21
465

$$
\operatorname{Var}\left(\sum_{i=1}^{50} 2Y_{65} + \sum_{i=1}^{30} Y_{75}\right) = 50(4)(13.29779) + 30(11.53237) = 3005.53
$$

The 95th percentile is approximated as $1206.2 + 1.645\sqrt{3005.53} = \boxed{1296.38}$. (E)

21.37. (iv) is $\tilde{a}_{65}$, so the expected present value of the annuities-immediate is

$$
800(5000)(10.40 - 1) = 37,600,000
$$

For the variance, we can calculate $A_{65}$ from (iv):

$$
A_{65} = 1 - d\tilde{a}_{65} = 1 - \frac{0.04(10.40)}{1.04} = 0.6
$$

Note that (v) is $1.04^2$ times ${}^2A_{65}$, since ${}^2A_{65} = \sum_{k=0}^{\infty} v^{2(k+1)} \, {}_k p_{65} \, q_{65+k}$ and (v) multiplies by $v^{2k}$ instead of $v^{2(k+1)}$, so

$$
{}^2A_{65} = \frac{0.44}{1.04^2} = 0.406805
$$

$$
\operatorname{Var}(Y_{65}) = \frac{0.406805 - 0.6^2}{(0.04/1.04)^2} = 31.64
$$

and the standard deviation of 800 annuities of 5000 is

$$
5000\sqrt{800(31.64)} = 795,487
$$

Therefore, the fund needed is $37,600,000 + 2.326(795,487) = \boxed{39,450,303}$.

# Quiz Solutions

21-1. Let's back out the force of interest.

$$
{}^2\tilde{A}_{40:2\overline{0}1} = 1 - (2\delta)^2 \tilde{a}_{40:2\overline{0}1}
$$

$$
0.4 = 1 - 2(12)\delta
$$

$$
\delta = 0.025
$$

Then a 20-year endowment insurance has present value

$$
\begin{array}{l}
\tilde{A}_{40:2\overline{0}1} = \tilde{A}_{40:2\overline{0}1}^1 + v^{20} \, {}_{20}p_{40} \\
= 0.04 + e^{-20(0.025)}(0.95) = 0.616204 \\
\end{array}
$$

The variance of a continuous 20-year temporary life annuity that pays 1 per year (which is $1/100$ of $Y$) is

$$
\begin{array}{l}
\operatorname{Var}(Y/100) = \frac{{}^2\tilde{A}_{40:2\overline{0}1} - \tilde{A}_{40:2\overline{0}1}^2}{\delta^2} \\
= \frac{0.4 - 0.616204^2}{0.025^2} = 32.47 \\
\end{array}
$$

so the variance of $Y$ is $\boxed{324,700}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 488 -->

21. ANNUITIES: VARIANCE

21-2. Since $_{30}p_{70} = 0$, there are three possibilities: no payments (probability $_{10}q_{70} = 0.2$), one payment (probability $_{10}p_{70} - _{20}p_{70} = 0.3$), or two payments (probability $_{20}p_{70} - _{30}p_{70} = 0.5$). The values of the annuities in these three cases are 0, $10v^{10}$, and $10(v^{10} + v^{20})$. Let $Y$ be the present value. Then

$$
\mathbf {E} [ Y ] = 0. 3 (1 0 v ^ {1 0}) + 0. 5 \left(1 0 (v ^ {1 0} + v ^ {2 0})\right) = \frac {3}{1 . 0 4 ^ {1 0}} + 5 \left(\frac {1}{1 . 0 4 ^ {1 0}} + \frac {1}{1 . 0 4 ^ {2 0}}\right) = 7. 6 8 6 4 5
$$

$$
\mathbf {E} [ Y ^ {2} ] = 0. 3 (1 0 v ^ {1 0}) ^ {2} + 0. 5 \left(1 0 (v ^ {1 0} + v ^ {2 0})\right) ^ {2} = \frac {3 0}{1 . 0 4 ^ {2 0}} + 5 0 \left(\frac {1}{1 . 0 4 ^ {3 0}} + \frac {1}{1 . 0 4 ^ {2 0}}\right) ^ {2} = 7 7. 7 5 7 2 7
$$

$$
\operatorname {V a r} (Y) = 7 7. 7 5 7 2 7 - 7. 6 8 6 4 5 ^ {2} = \boxed {1 8. 6 7 5 7 9}
$$

21-3. For each retiree, the mean present value of 1 per year is $1 / (0.02 + 0.08) = 10$. Let $Y$ be the variance of 1 per year for one retiree. The variance is

$$
\begin{array}{l}
\operatorname {V a r} (Y) = \frac {\sqrt [ 2 ]{A _ {X}} - \bar {A} _ {X} ^ {2}}{\delta^ {2}} \\
= \frac {0 . 0 2 / (0 . 0 2 + 2 (0 . 0 8)) - (0 . 0 2 / (0 . 0 2 + 0 . 0 8)) ^ {2}}{0 . 0 8 ^ {2}} \\
= \frac {1 / 9 - 1 / 2 5}{(2 / 2 5) ^ {2}} = \frac {1 0 0}{9}
\end{array}
$$

For 100 retirees receiving 5000 apiece, the mean is (100)(5000)(10) = 5,000,000 and the standard deviation is (10)(5000) $\sqrt{100/9} = 166,667$. The fund needed is 5,000,000 + 1.645(166,667) = 5,274,167.

![img-3.jpeg](_assets/Lesson 21 - Annuities - Variance/p488-i0-img-3.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 489 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Not all important questions are mathematical; creative thinking is an important skill to practice!

At birth, a baby panda is smaller than a mouse.

![img-4.jpeg](_assets/Lesson 21 - Annuities - Variance/p489-i0-img-4.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 490 -->

^{}[]
