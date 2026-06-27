<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 23 Annuities: Varying Annuities, Recursive Formulas -->



<!-- page 511 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 23

## Annuities: Varying Annuities, Recursive Formulas

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 5.10, 5.11.1

## 23.1 Increasing and decreasing Annuities

### 23.1.1 Geometrically increasing annuities

A geometrically increasing annuity is one whose payment rate grows at a compounded rate. An example would be an annual-payment annuity—due that pays $(1 + j)^k$ at time $k$ starting with $k = 0$.

To compute the expected value, offset the rate of increase in payments against the valuation interest rate. This will work as long as the increases have the same frequency as the annuity payments. An example requiring more complicated calculations would be an annuity making $1/m$thly payments, $m > 1$, whose annual rate of payment increases once a year.

**EXAMPLE 23A** A whole life annuity—immediate on (50) pays 1000 in the first year. Subsequent payments increase at a compounded rate of $4\%$. You are given:

i) $\mu_{50 + t} = 0.02, t > 0$
ii) $i = 0.05$

Calculate the expected present value of this annuity.

**SOLUTION**: As discussed at the beginning of Section 17.2, the equivalent interest rate is

$$
i' = \frac{1.05}{1.04} - 1 = 0.00961538
$$

Let $a$ be the expected present value. The first payment is 1000, not 1000(1.04), so we must divide the sum by 1.04.

$$
\begin{array}{l}
a = \frac{1000}{1.04} \sum_{k=1}^{\infty} e^{-0.02k} 1.00961538^{-k} \\
= \frac{1000}{1.04} \sum_{k=1}^{\infty} e^{-(0.02 + \ln 1.00961538)k} = \sum_{k=1}^{\infty} e^{-0.029569k} \\
= \frac{1000}{1.04} \left(\frac{e^{-0.029569}}{1 - e^{-0.029569}}\right) = \boxed{32039.57} \\
\end{array}
$$

### 23.1.2 Arithmetically increasing annuities

The symbols for expected values of increasing and decreasing annuities are parallel to the corresponding symbols for increasing and decreasing insurances:

- $(\tilde{I}\tilde{a})_x$ denotes the expected present value of a continuous life annuity with a continuously increasing rate of payment, paying $t$ per year at time $t$. For a temporary increasing life annuity, $(\tilde{I}\tilde{a})_{x:\pi i}$ is used.



<!-- page 512 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

-  $(I\bar{a})_x$  denotes the expected present value of a continuous life annuity which pays at a rate of  $t$  per year in year  $t$ .
-  $(Ia)_x$  denotes the expected present value of a life annuity that pays  $k$  at the end of year  $k$ .

![img-0.jpeg](_assets/Lesson 23 - Annuities - Varying Annuities, Recursive Formulas/p512-i0-img-0.jpeg)

-  $(I\bar{a})_x$  denotes the expected value of a life annuity that pays  $k$  at the beginning of year  $k$ .

![img-1.jpeg](_assets/Lesson 23 - Annuities - Varying Annuities, Recursive Formulas/p512-i1-img-1.jpeg)

-  $(\bar{D}\bar{a})_{x:\mathfrak{m}}$  denotes the expected present value of a continuously decreasing continuous life annuity that pays at a rate of  $n - t$  at time  $t$  until time  $n$ .
-  $(D\bar{a})_{x:\mathfrak{m}}$  denotes the expected present value of a continuous life annuity that pays at a rate of  $n - t + 1$  in year  $t$  until time  $n$ .
-  $(Da)_{x:\mathfrak{m}}$  denotes the expected present value of a life annuity that pays  $n - k + 1$  at the end of year  $k$  until time  $n$ .

![img-2.jpeg](_assets/Lesson 23 - Annuities - Varying Annuities, Recursive Formulas/p512-i2-img-2.jpeg)

-  $(D\bar{a})_{x:\mathfrak{m}}$  denotes the expected value of a life annuity that pays  $n - k + 1$  at the beginning of year  $k$  until time  $n$ .

![img-3.jpeg](_assets/Lesson 23 - Annuities - Varying Annuities, Recursive Formulas/p512-i3-img-3.jpeg)

Assuming a person getting a continuously increasing continuous annuity is alive for the full year  $k$ , how much money does he get in that year? You must integrate  $t$  over that year:

$$
\int_ {k - 1} ^ {k} t \mathrm {d} t = \left. \frac {t ^ {2}}{2} \right| _ {k - 1} ^ {k} = \frac {2 k - 1}{2}
$$

This is less than  $k$ , so  $(\bar{I}\bar{a})_x < (I\bar{a})_x$ . By similar reasoning,  $(\bar{D}\bar{a})_{x:\mathfrak{m}} < (D\bar{a})_{x:\mathfrak{m}}$ .

EXAMPLE 23B You are given

i)  $\mu = 0.005$
ii)  $\delta = 0.06$

Calculate  $(\bar{I}\bar{a})_x$

SOLUTION: The expected present value is

$$
(\bar {I} \bar {a}) _ {x} = \int_ {0} ^ {\infty} t e ^ {- 0. 0 6 5 t} d t
$$

Integration by parts leads to  $(1 / 0.065)^2 = \boxed{236.6864}$

More generally, under constant force  $\delta$ ,  $(\bar{I}\bar{a})_x = 1 / (\mu + \delta)^2$ .

The relationships between increasing and decreasing insurances work for annuities as well:

$$
\begin{array}{l} (\bar {I} \bar {a}) _ {x: \mathfrak {m}} + (\bar {D} \bar {a}) _ {x: \mathfrak {m}} = n \bar {a} _ {x: \mathfrak {m}} \\ (I a) _ {x: \mathfrak {m}} + (D a) _ {x: \mathfrak {m}} = (n + 1) a _ {x: \mathfrak {m}} \\ \end{array}
$$

The decreasing annuity symbols  $(Da)$ ,  $(D\bar{a})$ , etc., are not defined in Actuarial Mathematics for Life Contingent Risks.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 513 -->

23.2. RECURSIVE FORMULAS
491

# 23.2 Recursive formulas

We can relate annuities at age $x$ to those at age $x + 1$. The following states the rules for the four standard annuities with three versions apiece: annuities-due, annuities-immediate, and continuous annuities.

**Whole life annuities** For an annuity-due $\tilde{a}_x$ is $\tilde{a}_{x+1}$ discounted one year, with an immediate payment of 1 added, so

$$
\tilde{a}_x = v p_x \tilde{a}_{x+1} + 1 \tag{23.1}
$$

For a $1/m$thly annuity due, $\tilde{a}_x^{(m)}$ is $\tilde{a}_{x+1/m}^{(m)}$ discounted for $1/m$ years, plus an immediate payment of $1/m$:

$$
\tilde{a}_x^{(m)} = v^{1/m} \underset{1/m}{1/m} p_x \tilde{a}_{x+1/m}^{(m)} + \frac{1}{m} \tag{23.2}
$$

For an annuity-immediate $a_x$ is $a_{x+1}$ discounted one year with a payment of 1 at the end of the year added:

$$
a_x = v p_x a_{x+1} + v p_x
$$

For a continuous annuity, $\tilde{a}_x$ is $\tilde{a}_{x+1}$ discounted one year with $\tilde{a}_{x:\overline{1}}$ added:

$$
\tilde{a}_x = v p_x \tilde{a}_{x+1} + \tilde{a}_{x:\overline{1}}
$$

**Temporary annuities** For an annuity-due, $\tilde{a}_{x:\overline{m}}$ is $\tilde{a}_{x+1:\overline{n-1}}$ discounted one year with an immediate payment of 1 added:

$$
\tilde{a}_{x:\overline{m}} = v p_x \tilde{a}_{x+1:\overline{n-1}} + 1 \tag{23.3}
$$

For an annuity-immediate, $a_{x:\overline{m}}$ is $a_{x+1:\overline{n-1}}$ discounted one year with a payment of 1 at the end of the year added:

$$
a_{x:\overline{m}} = v p_x a_{x+1:\overline{n-1}} + v p_x
$$

For a continuous annuity, $\tilde{a}_{x:\overline{m}}$ is $\tilde{a}_{x+1:\overline{n-1}}$ discounted one year plus a 1-year continuous life annuity:

$$
\tilde{a}_{x:\overline{m}} = v p_x \tilde{a}_{x+1:\overline{n-1}} + \tilde{a}_{x:\overline{1}}
$$

**Deferred life annuities** When bringing these back through the deferral period, the next year's amount is discounted, but nothing is added.

$$
\begin{aligned}
n|\tilde{a}_x &amp;= v p_x \underset{n-1}{n-1} \tilde{a}_{x+1} \\
n|a_x &amp;= v p_x \underset{n-1}{n-1} a_{x+1} \\
n|\tilde{a}_x &amp;= v p_x \underset{n-1}{n-1} \tilde{a}_{x+1}
\end{aligned}
$$

**n-year certain-and-life annuities** During the certain period, there is an immediate payment of 1. If death occurs, there is still an annuity-certain benefit. The formula for an annuity-due is

$$
\tilde{a}_{\overline{x:\overline{m}}} = 1 + v q_x \tilde{a}_{\overline{n-1}} + v p_x \tilde{a}_{\overline{x+1:\overline{n-1}}}
$$

For an annuity-immediate, the formula is

$$
a_{\overline{x:\overline{m}}} = v + v q_x a_{\overline{n-1}} + v p_x a_{\overline{x+1:\overline{n-1}}}
$$

For a continuous annuity, the formula is

$$
\tilde{a}_{\overline{x:\overline{m}}} = \tilde{a}_{\overline{1}} + v q_x \tilde{a}_{\overline{n-1}} + v p_x \tilde{a}_{\overline{x+1:\overline{n-1}}}
$$

Recursion formulas are useful if a change is made to an assumption for a short period.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 514 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

Table 23.1: Summary of formulas for this lesson

|  Increasing/decreasing annuities  |   |
| --- | --- |
|   | (Ia)x=1/(μ+δ)2 if μ is constant  |
|   | (Ia)x:m+(Da)x:m=nāx:m  |
|   | (Ia)x:m+(Da)x:m=(n+1)a x:m  |
|  Recursive Formulas  |   |
|  a x = vpx a x+1 + 1 | n|a x = vpx n-1|a x+1  |
|  a x = vpx a x+1 + vpx | n|a x = vpx n-1|a x+1  |
|  a x = vpx a x+1 + a x:Π | n|a x = vpx n-1|a x+1  |
|  a x:m = vpx a x+1:n-1 + 1 | a x:m = 1 + vqx a n-1 + vpx a x+1:n-1  |
|  a x:m = vpx a x+1:n-1 + vpx | a x:m = v + vqx a n-1 + vpx a x+1:n-1  |
|  a x:m = vpx a x+1:n-1 + a x:Π | a x:m = aΠ + vqx a n-1 + vpx a x+1:n-1  |

EXAMPLE 23C For a 10-year temporary life annuity-due on  $(x)$ , you are given

i)  $q_{x} = 0.01$
ii)  $i = 0.07$
iii)  $\bar{a}_{x:\overline{101}} = 5$

Calculate the change in the expected present value of this annuity due if  $q_{x}$  is increased by 0.03.

SOLUTION:  $\bar{a}_{x:\overline{101}} = 1 + v p_x\bar{a}_{x + 1:\overline{91}}$  , so

$$
\begin{array}{l} 5 = 1 + \frac {0 . 9 9}{1 . 0 7} \bar {a} _ {x + 1: \overline {{9 1}}} \\ \bar {a} _ {x + 1: \overline {{9 1}}} = 4. 3 2 3 2 3 \\ \end{array}
$$

If we change  $q_{x}$ , the revised present value is

$$
1 + \frac {0 . 9 6}{1 . 0 7} (4. 3 2 3 2 3) = 4. 8 7 8 7 9
$$

The change is therefore  $4.87879 - 5 = \boxed{-0.12121}$ .

A whole life annuity on  $(x)$  may be split into an  $n$ -year temporary life annuity plus an  $n$ -year pure endowment factor times an annuity on  $x + n$ .

$$
\bar {a} _ {x} = \bar {a} _ {x: \overline {{m}}} + _ {n} E _ {x} \bar {a} _ {x + n}
$$

and we used this formula in previous lessons.

There are recursive formulas for increasing annuities as well. These are similar to the ones we developed for increasing insurances in Section 17.2. For example,

$$
(I \bar {a}) _ {x} = \bar {a} _ {x} + v p _ {x} (I \bar {a}) _ {x + 1}
$$

You should be able to develop such formulas as needed.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 515 -->

EXERCISES FOR LESSON 23
493

# Exercises

## Varying annuities

23.1. A continuous 10-year deferred life annuity on $(x)$ pays at a rate of $1000(e^{0.05(t-10)})$, where the time $t$ is measured from the current time. You are given

i) $\mu_{x + t} = 0.015$
ii) $\delta = 0.06$

Calculate the expected present value of the annuity.

23.2. For a 2-year certain-and-life annuity immediate on (65), payments are $1.05^k$ at time $k$. You are given:

i) Survival time is uniformly distributed with limiting age 115.
ii) $i = 0.05$

Calculate the expected present value of this annuity.

23.3. A special temporary 3-year life annuity—due on (30) pays $k$ at the beginning of year $k$, $k = 1, 2, 3$. You are given:

i) $q_{30} = 0.01$
ii) $q_{31} = 0.015$
iii) $q_{32} = 0.02$
iv) $i = 0.04$

Compute the expected present value of this annuity.

23.4. [CAS4-S83:17] Smith, age 65, is evaluating three temporary life annuities, each of which provides annual payments.

For each annuity, the last payment is at age 75.

The first annuity pays $5,000 at age 66; subsequent payments decrease by $500 per year. The expected present value of this annuity is $14,000.

The second annuity pays $1,000 at age 65; subsequent payments increase by $1,000 per year through age 75. The expected present value of this annuity is $21,000.

The third annuity pays $1,000 each year beginning at age 65 and continuing to age 75. The expected present value of this annuity is $P$.

Determine $P$.

(A) Less than $4,000
(B) At least $4,000, but less than $4,400
(C) At least $4,400, but less than $4,800
(D) At least $4,800, but less than $5,200
(E) At least $5,200

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 516 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

23.5. [CAS4-S84:17] You are given:

i) $a_{30:151} = 6$
ii) The actuarial present value of a 16 year temporary increasing life annuity-due on (30) providing a first payment of 5000 and subsequent annual payments increasing 1000 per year is 75,000.
iii) $Z$ is the present value random variable for a 15 year temporary decreasing life annuity-immediate on (30) providing a first payment of 7500 and subsequent annual payments decreasing by 500 per year.

Calculate $E[Z]$.

(A) Less than 24,000
(B) At least 24,000, but less than 26,000
(C) At least 26,000, but less than 28,000
(D) At least 28,000, but less than 30,000
(E) At least 30,000

23.6. [CAS3-F03:9] $(Ia)$ and $(I\bar{a})$ represent the standard increasing annuities. A person aged 20 buys a special five-year temporary annuity-due, with payments of 1, 3, 5, 7, and 9. Given:

i) $\bar{a}_{20:41} = 3.41$
ii) $a_{20:41} = 3.04$
iii) $(I\bar{a})_{20:41} = 8.05$
iv) $(Ia)_{20:41} = 7.17$

Calculate the net single premium.

(A) Less than 18.0
(B) At least 18.0, but less than 18.5
(C) At least 18.5, but less than 19.0
(D) At least 19.0, but less than 19.5
(E) At least 19.5

23.7. A life annuity-immediate provides payments of 10, 8, 6, and 4 in the first 4 years, followed by payments of 2 per year thereafter.

You are given

i) $A_{x} = 0.26$
ii) $A_{x + 5} = 0.30$
iii) $(Ia)_{x:51} = 12$
iv) $A_{x:51} = 0.8$
v) $5p_x = 0.98$

Calculate the expected present value of the annuity.

23.8. A special continuously increasing life annuity has a death benefit consisting of the refund of the net single premium without interest at the moment of death. You are given:

i) $Y$ is the present-value random variable for this annuity.
ii) $\mu = 0.03$
iii) $\delta = 0.05$

Calculate $E[Y]$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 517 -->

EXERCISES FOR LESSON 23
495

# Recursions

23.9. [3-S00:29] For a whole life annuity—due of 1 on $(x)$, payable annually:

i) $q_{x} = 0.01$
ii) $q_{x + 1} = 0.05$
iii) $i = 0.05$
iv) $\bar{a}_{x + 1} = 6.951$

Calculate the change in the expected present value of this annuity—due if $p_{x+1}$ is increased by 0.03.

(A) 0.16
(B) 0.17
(C) 0.18
(D) 0.19
(E) 0.20

23.10. [150-S88:5] You are given:

i) $\bar{a}_x = 8$ for all integral $x$.
ii) $i = 0.08$

Calculate $8q_{30}$.

(A) 0.263
(B) 0.364
(C) 0.537
(D) 0.636
(E) 0.737

23.11. [CAS4A-S99:17] (1 point) You are given:

i) $\bar{a}_{30} = 15.85$
ii) $a_{30:41} = 3.45$
iii) $i = 0.06$

Calculate the expected present value of a 5-year deferred whole life annuity—due issued to (30).

(A) Less than 10.0
(B) At least 10.0, but less than 10.5
(C) At least 10.5, but less than 11.0
(D) At least 11.0, but less than 11.5
(E) At least 11.5

23.12. [CAS4-S84:21] An annuity is issued to Sally, who is age $x$. $a_{x}$ is the expected present value of an annuity assuming standard mortality, but Sally's mortality in the $n + 1$st year, $q_{x + n}^{\prime}$, is equal to $q_{x + n} + c$, where $q_{x + n}$ is standard mortality.

Which of the following expressions must be added to $a_{x}$ to obtain the expected present value of Sally's annuity?

(A) $-cv^{n}\cdot_{n}p_{x}\cdot \bar{a}_{x + n + 1}$
(B) $-cv^{n + 1}\cdot_{n}p_{x}\cdot \bar{a}_{x + n + 1}$
(C) $-cv^{n}\cdot_{n}p_{x}\cdot a_{x + n + 1}$
(D) $-cv^{n + 1}\cdot_{n}p_{x}\cdot a_{x + n + 1}$
(E) The correct answer is not given by (A), (B), (C), or (D).

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 518 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

23.13. [CAS4A-F92:21] (2 points) You are given the following life table data:

|  x | lx | qx | dx  |
| --- | --- | --- | --- |
|  50 |  |  | 508  |
|  51 |  | 0.00600 |   |
|  52 | 91,365 |  |   |

You are given that  $i = 0.06$  and  $a_{51} = 11.888$ .

Determine  $a_{50}$

(A) Less than 12.083
(B) At least 12.083, but less than 12.089
(C) At least 12.089, but less than 12.095
(D) At least 12.095, but less than 12.101
(E) At least 12.101

23.14. [CAS4-S85:18] (2 points) Given:

i)  $\ddot{a}_{19} = 25.04$
ii)  $\ddot{a}_{20} = 24.85$
iii)  $i = 0.03$

Calculate  $p_{19}$

(A) Less than 0.9900
(B) At least 0.9900, but less than 0.9925
(C) At least 0.9925, but less than 0.9950
(D) At least 0.9950, but less than 0.9975
(E) At least 0.9975

23.15. For an annuity-immediate on  $(x)$ , you are given:

i)  $a_{x} = 18.4$
ii)  $E_{x} = 0.96$
iii)  $q_{x + 1} = 0.012$

The mortality rate assumption  $q_{x + 1}$  is then changed to 0.009.

Calculate the revised value of  $a_{x}$

23.16. The expected present value of a 5 year deferred continuous whole life annuity evaluated at  $\delta = 0.06$  is 10. The interest assumption for the first 5 years only is then changed to  $\delta'$ .

Determine the value of  $\delta^\prime$  for which the expected present value of this annuity is 10.2.

23.17. For  $(x)$ , you are given

i)  $\ddot{a}_{\frac{x}{x + 100}} = 15$
ii)  $q_{x} = 0.01$
iii)  $v = 0.95$

The mortality assumption for age  $x$  only is then changed to  $q_{x} = 0.03$ .

Calculate the revised value of  $\ddot{a}_{\frac{x + 100}{x + 100}}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 519 -->

EXERCISES FOR LESSON 23
497

23.18. [150-F97:14] You are given:

i)  $u(x) = vp_{x} + vp_{x}u(x + 1), x = 0,1,2,\ldots$
ii)  $u(65) = 0$

Which of the following expressions is equal to  $u(40)$ ?

(A)  $a_{40:251}$

(B)  $a_{40:261}$

(C)  $\tilde{a}_{40:251}$

(D)  $\tilde{a}_{40:261}$

(E) The correct answer is not given by (A), (B), (C), or (D).

23.19. [SOA3-F04:29] At interest rate  $i$ :

i)  $\tilde{a}_x = 5.6$
ii) The expected present value of a 2-year certain-and-life annuity-due of 1 on  $(x)$  is  $\tilde{a}_{x:21} = 5.6459$ .
iii)  $c_{x} = 8.83$
iv)  $c_{x + 1} = 8.29$

Calculate  $i$

(A) 0.077

(B) 0.079

(C) 0.081

(D) 0.083

(E) 0.084

Additional old SOA Exam LTAM questions: F20:7

Multiple choice sample questions: 6.4, 5.9

## Solutions

23.1. The effective continuous interest rate is  $0.06 - 0.05 = 0.01$ , starting at time 10. The deferred annuity is discounted for 10 years at interest and mortality. So the answer is

$$
\frac {1000e^{-10(0.075)}}{0.015 + 0.01} = \boxed{18,895}
$$

23.2. Since the rate of increase equals the interest rate, the effective interest rate is 0. The first two payments have present value 1 apiece, or a total of 2. The payments after that have present value

$$
\sum_{k=3}^{49} k p_{65} = \sum_{k=3}^{49} 1 - \frac{k}{50} = 47 - \frac{(49 + 3)(47)}{2(50)} = 22.56
$$

In the previous line, we used the formula for the sum of an arithmetic progression: average of first and last terms times number of terms. The EPV of the annuity is  $2 + 22.56 = \boxed{24.56}$ . Compare this to  $c_{65} = 24.5$ , which would be the value of the annuity if there were no certain period.

23.3. The value is

$$
1 + \frac{0.99}{1.04}(2) + \frac{(0.99)(0.985)}{1.04^2}(3) = 1 + 1.903846 + 2.704743 = \boxed{5.608589}
$$

23.4. The timelines for the three annuities are:

|   | $5,000 | $4,500 | $4,000 | $3,500 | $3,000 | $2,500 | $2,000 | $1,500 | $1,000 | $500  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  ○ |  |  |  |  |  |  |  |  |  |   |
|  65 | 66 | 67 | 68 | 69 | 70 | 71 | 72 | 73 | 74 | 75  |
|  $1,000 | $2,000 | $3,000 | $4,000 | $5,000 | $6,000 | $7,000 | $8,000 | $9,000 | $10,000 | $11,000  |
|  ○ |  |  |  |  |  |  |  |  |  |   |
|  65 | 66 | 67 | 68 | 69 | 70 | 71 | 72 | 73 | 74 | 75  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 520 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

Since the first annuity decreases at a rate of 500 and the second annuity increases at a rate of 1000, we double the first annuity so that the second annuity's annual increase will be offset by the first annuity's annual decrease. Adding twice the first annuity to the second annuity results in an annuity that makes a level payment of 12,000 from ages 66 to 75, but only pays 1000 at age 65. We add a payment of 11,000 at 65, so that the resulting annuity pays 12,000 a year for 11 years, from age 65 to age 75.

If we call the expected present value of the $i^{\text{th}}$ annuity $a_i$, then we have

$$
P = a_3 = \frac{11,000 + 2a_1 + a_2}{12} = \frac{11,000 + 2(14,000) + 21,000}{12} = \boxed{\$5000}. \quad (\mathbf{D})
$$

23.5. Similar to the previous exercise. The timelines of the two annuities in (ii) and (iii) are

![img-4.jpeg](_assets/Lesson 23 - Annuities - Varying Annuities, Recursive Formulas/p520-i0-img-4.jpeg)

We double the second annuity so that its decreases will cancel the first annuities increases. The sum of the first annuity plus twice the second annuity is a level payment of $6000 + 2(7500) = 21,000$ for years 1 to 15, plus a payment of 5000 in year 0. Labeling the two EPVs of the two annuities in (ii) and (iii) as $a_1$ and $a_2$ respectively, we have

$$
\begin{array}{l}
a_1 + 2a_2 - 5000 = 21,000a_{30:151} \\
75,000 + 2a_2 = 131,000 \\
\mathbf{E}[Z] = a_2 = \frac{131,000 - 75,000}{2} = \boxed{28,000} \quad (\mathbf{D})
\end{array}
$$

One of the rare cases where the answer is at the border of a range.

23.6. The initial payment of 1 has present value 1. To get payments at times 1, 2, 3, and 4, we are best off working with immediate annuities; the due ones have payments at times 0, 1, 2, 3. By adding up two increasing annuities—immediate, we get payments of 2, 4, 6, 8 at times 1, 2, 3, 4. We add to that a level annuity of 1 to get the desired payments of 3, 5, 7, 9. So the answer is

$$
1 + 2(Ia)_{20:41} + a_{20:41} = 1 + 2(7.17) + 3.04 = \boxed{18.38} \quad (\mathbf{B})
$$

Note that there is a slight inconsistency in the four annuity values given, due to rounding. A 4-year pure endowment can be backed out from the two level annuities:

$$
\begin{array}{l}
\bar{a}_{20:41} - a_{20:41} = 1 - {}_4E_{20} \\
3.41 - 3.04 = 1 - {}_4E_{20} \\
{}_4E_{20} = 0.63
\end{array}
$$

On the other hand, using the increasing annuities,

$$
\begin{array}{l}
(I\bar{a})_{20:41} - (Ia)_{20:41} = \bar{a}_{20:41} - 4{}_4E_{20} \\
8.05 - 7.17 = 3.41 - 4{}_4E_{20} \\
0.88 = 3.41 - 4{}_4E_{20} \\
{}_4E_{20} = 0.6325
\end{array}
$$

Thus you may get a slightly different answer if you do the calculation differently.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 521 -->

EXERCISE SOLUTIONS FOR LESSON 23
499

23.7. The timeline of payments is

|   | $10 | $8 | $6 | $4 | $2 | $2 | $2 | $2  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  ○ | 1 | 1 | 1 | 1 | 1 | 1 | 1 | →  |
|  0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8  |

The easier way to do this is to express the annuity $a$ as

$$
a = 10a_{x:5} - 2(Ia)_{x:5} + 2a_{x}
$$

This combination is easily seen to have the appropriate payments:

|   | Year  |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|   |  1 | 2 | 3 | 4 | 5 | 6  |
|  10a_{x:5} | 10 | 10 | 10 | 10 | 10 |   |
|  -2(Ia)_{x:5} | -2 | -4 | -6 | -8 | -10 |   |
|  2a_{x} | 2 | 2 | 2 | 2 | 2 | 2  |
|  Sum | 10 | 8 | 6 | 4 | 2 | 2  |

We calculate the annuities. First we must back out $d$.

$$
\begin{array}{l}
A_{x:5} = 0.8 = {}_t p_x v^5 \\
v^5 = \frac{0.8}{0.98} \\
v = 0.960224 \\
d = 1 - 0.960224 = 0.039776 \\
\end{array}
$$

Now we calculate the annuities

$$
\begin{array}{l}
\bar{a}_x = \frac{1 - A_x}{d} = \frac{0.74}{0.039776} = 18.60442 \\
a_x = 18.60442 - 1 = 17.60442 \\
A_{x:5} = A_x - A_{x:5} A_{x+5} + A_{x:5} \\
= 0.26 - 0.8(0.30) + 0.8 = 0.82 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{x:5} = \frac{1 - 0.82}{0.039776} = 4.5254 \\
a_{x:5} = \bar{a}_{x:5} - 1 + A_{x:5} \\
= 4.525399 - 1 + 0.8 = 4.3254 \\
\end{array}
$$

The answer is

$$
a = 10(4.3254) - 2(12) + 2(17.60442) = \boxed{54.4628}
$$

An alternative solution is to express the annuity as

$$
a = 12a_{x:5} - 2(Ia)_{x:5} + 2_{5} \bar{a}_x - 2A_{x:5}
$$

You can calculate, using $A_{x+5}$ and $A_{x:5}$, that ${}_{5} \bar{a}_x = 14.07902$, and it is then seen that you get the same answer.

23.8. The expected value is the sum of the value of the annuity and the value of the death benefit. We'll use the current payment method for the annuity (the first term in the following sum).

$$
\begin{array}{l}
\mathbf{E}[Y] = \int_0^{\infty} tv^t e^{-0.03t} dt + \int_0^{\infty} \mathbf{E}[Y] e^{-0.08t} 0.03 dt \\
= \int_0^{\infty} t e^{-0.08t} dt + \left(\frac{3}{8}\right) \mathbf{E}[Y] \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 522 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

$$
\frac{5}{8} \mathbf{E}[Y] = \int_{0}^{\infty} t e^{-0.08t} \, dt
$$

By the formula for gamma integrands in Table 15.2, the integral is $1/0.08^2 = 156.25$.

$$
\frac{5}{8} \mathbf{E}[Y] = 156.25
$$

$$
\mathbf{E}[Y] = \boxed{250}
$$

23.9. We use primes for the revised values.

$$
6.951 = 1 + \frac{1 - 0.05}{1.05} \bar{a}_{x+2}
$$

$$
6.57742 = \bar{a}_{x+2} = \bar{a}_{x+2}^{\prime}
$$

$$
\bar{a}_{x+1}^{\prime} = 1 + \frac{0.98}{1.05} (6.57742) = 7.13893
$$

The original $\bar{a}_x$ is $1 + (0.99/1.05)(6.951) = 7.5538$. The revised $\bar{a}_x'$ is $1 + (0.99/1.05)(7.13893) = 7.730988$. The difference is $7.730988 - 7.5538 = \boxed{0.1772}$ (C)

23.10. We can relate $\bar{a}_x$ to $\bar{a}_{x+1}$ with recursion, then use that they're both 8.

$$
\bar{a}_x = 1 + v p_x \bar{a}_{x+1}
$$

$$
8 = 1 + \left(\frac{p_x}{1.08}\right)(8)
$$

$$
p_x = \frac{(7)(1.08)}{8} = 0.945
$$

$$
8 q_{30} = 1 - 0.945^8 = \boxed{0.36400} \quad (\mathbf{B})
$$

23.11. $\bar{a}_{30} = \bar{a}_{30:51} + 5\frac{1}{2} \bar{a}_{30}$

$$
15.85 = 1 + 3.45 + 5\frac{1}{2} \bar{a}_{30}
$$

$$
5\frac{1}{2} \bar{a}_{30} = \boxed{11.4} \quad (\mathbf{D})
$$

The interest rate is extraneous.

23.12. $a_x = a_{x:m} + v^{n+1} n p_x (1 - q_{x+n})(1 + a_{x+n+1})$

$$
a_x' = a_{x:m} + v^{n+1} n p_x (1 - q_{x+n}') (1 + a_{x+n+1})
$$

The difference is $-cv^{n+1}n p_x (1 + a_{x+n+1}) = -cv^{n+1}n p_x \bar{a}_{x+n+1}$, which is (B).

23.13. $a_{50} = v p_{50} + v p_{50} a_{51}$

$$
l_{51} = \frac{91,365}{0.994} = 91,916.5
$$

$$
l_{50} = 91,916.5 + 508 = 92,424.5
$$

$$
p_{50} = \frac{91,916.5}{92,424.5} = 0.9945
$$

$$
a_{50} = \frac{0.9945}{1.06} (1 + 11.888)
$$

$$
= \boxed{12.092} \quad (\mathbf{C})
$$

23.14. $\bar{a}_{19} = 1 + v p_{19} \bar{a}_{20}$

$$
25.04 = 1 + \frac{p_{19}}{1.03} (24.85)
$$

$$
p_{19} = \frac{(24.04)(1.03)}{24.85} = \boxed{0.996427} \quad (\mathbf{D})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 523 -->

EXERCISE SOLUTIONS FOR LESSON 23
501

23.15. We use primes for revised values.

$$
18.4 = 0.96 + 0.96v(0.988)(1 + a_{x+2})
$$

$$
0.96v(0.988)(1 + a_{x+2}) = 17.44
$$

$$
0.96v(0.991)(1 + a_{x+2}) = \frac{17.44(0.991)}{0.988} = 17.4930
$$

$$
a_x' = 0.96 + 17.4930 = \boxed{18.4530}
$$

23.16.

$$
\begin{aligned}
5p_x e^{-5(0.06)} \bar{a}_{x+5} &amp;= 10 \\
5p_x e^{-5\delta'} \bar{a}_{x+5} &amp;= 10.2 \\
e^{-5(\delta' - 0.06)} &amp;= \frac{10.2}{10} = 1.02 \\
-5\delta' + 0.3 &amp;= \ln 1.02 = 0.019803 \\
\delta' &amp;= \frac{0.3 - 0.019803}{5} = \boxed{0.056039}
\end{aligned}
$$

23.17. We use primes for revised values. We can express the annuity as the value of the current payment of 1 plus the values of the certain annuity if death occurs or the 9-year-certain and life annuity if survival occurs.

$$
\begin{aligned}
15 = \bar{a}_{\overline{x:\overline{101}}} &amp;= 1 + v q_x \bar{a}_{\overline{91}} + v p_x \bar{a}_{\overline{x+1:91}} \\
\bar{a}_{\overline{91}} &amp;= \frac{1 - 0.95^9}{1 - 0.95} = 7.395012 \\
15 &amp;= 1 + (0.95)(0.01)(7.395012) + (0.95)(0.99) \bar{a}_{\overline{x+1:91}} \\
&amp;= 1.07025 + 0.9405 \bar{a}_{\overline{x+1:91}} \\
14.81100 &amp;= \bar{a}_{\overline{x+1:91}} \\
\bar{a}_{\overline{x:\overline{101}}'}' &amp;= 1 + (0.95)(0.03)(7.395012) + (0.95)(0.97)(14.81100) \\
&amp;= 1 + 0.21076 + 13.64834 = \boxed{14.8591}
\end{aligned}
$$

Alternatively, we can express the annuity as a 10-year annuity certain plus a deferred life annuity, and use recursion on the deferred annuity:

$$
\begin{aligned}
15 = \bar{a}_{\overline{x:\overline{101}}} &amp;= \bar{a}_{\overline{101}} + 10 \bar{a}_x \\
\bar{a}_{\overline{101}} &amp;= \frac{1 - 0.95^{10}}{1 - 0.95} = 8.025261 \\
10 \bar{a}_x &amp;= 15 - 8.025261 = 6.974739 \\
10 \bar{a}_x &amp;= v p_x \bar{a}_{x+1} \\
&amp;= (0.95)(0.99)_{91} \bar{a}_{x+1} \\
91 \bar{a}_{x+1} &amp;= \frac{6.974739}{(0.95)(0.99)} = 7.41599 \\
10 \bar{a}_x' &amp;= (0.95)(0.97)(7.41599) = 6.833835 \\
\bar{a}_{\overline{x:\overline{101}}'}' &amp;= 8.025261 + 6.833835 = \boxed{14.8591}
\end{aligned}
$$

23.18. We start with no present value at 65. Going back one year, we discount the amount and add on a payment at the end of the year if the life survives $(vp_x)$. Hence this annuity will pay one at the end of each year up to and including the year the life turns 65, since at 64, $u(64) = vp_{64}$. So the answer is (A)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 524 -->

23. ANNUITIES: VARYING ANNUITIES, RECURSIVE FORMULAS

23.19. First we note that by the recursive equation for  $e_x$ , equation (10.4) on page 182:

$$
8. 8 3 = p _ {x} (1 + 8. 2 9)
$$

$$
p _ {x} = \frac {8 8 3}{9 2 9}
$$

Comparing a life annuity to a 2-year certain-and-life annuity, we find that

$$
\ddot {a} _ {x} = 1 + v p _ {x} + \sum_ {t = 2} ^ {\infty} v ^ {t} _ {t} p _ {x}
$$

$$
\ddot {a} _ {\frac {1}{x . 2 1}} = 1 + v + \sum_ {t = 2} ^ {\infty} v ^ {t} _ {t} p _ {x}
$$

so the difference is  $v(1 - p_x)$ . Then we have

$$
5. 6 4 5 9 - 5. 6 = v \left(1 - \frac {8 8 3}{9 2 9}\right)
$$

$$
0. 0 4 5 9 = \frac {4 6 v}{9 2 9}
$$

$$
v = 0. 9 2 6 9 8
$$

$$
i = \frac {1}{v} - 1 = \boxed {0. 0 7 8 8} \tag {3}
$$

![img-5.jpeg](_assets/Lesson 23 - Annuities - Varying Annuities, Recursive Formulas/p524-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
