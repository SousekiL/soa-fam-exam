<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 30 Premiums: Variance of Future Loss, Discrete -->



<!-- page 629 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 30

## Premiums: Variance of Future Loss, Discrete

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 6.3–6.4

## 30.1 Variance of net future loss

Calculating the variance of $_0L$, the future loss at issue random variable, is similar for discrete and continuous insurances, but is broken up into two lessons because of the large number of old exam questions on the topic.

The two methods for calculating the variance of the future loss are by formula or from first principles.

## 30.1.1 Variance of net future loss by formula

For fully discrete whole life and endowment insurances, the net future loss can be expressed as a linear function of one random variable, $v^{K_x + 1}$ for whole life and $v^{\min (n,K_x + 1)}$ for $n$-year endowment insurance. Since we know how to calculate the variance of these random variables, it is easy to write a formula for the variance of the net future loss.

Let's develop formulas for fully discrete whole life insurance. Let $\pi$ be the gross premium and let $b$ be the benefit. By formula (26.6),

$$
_0L = v^{K_x + 1} \left(b + \frac{\pi}{d}\right) - \frac{\pi}{d} \tag{26.6}
$$

We know that $\operatorname{Var}(v^{K_x + 1}) = {}^2A_x - A_x^2$. For any random variable $X$, $\operatorname{Var}(aX + c) = a^2\operatorname{Var}(X)$. Let $a = b + \pi/d$ and $c = -\pi/d$ and we get

$$
\operatorname{Var}(_0L) = \left({}^2A_x - A_x^2\right) \left(b + \frac{\pi}{d}\right)^2 \tag{30.1}
$$

If $\pi$ is the net premium $bP_x$, then $P_x = dA_x / (1 - A_x)$, and we can simplify formula (30.1) as follows:

$$
\begin{aligned}
\operatorname{Var}(_0L) &amp;= \left({}^2A_x - A_x^2\right) \left(b + \frac{b d A_x / (1 - A_x)}{d}\right)^2 \\
&amp;= \left({}^2A_x - A_x^2\right) b^2 \left(1 + \frac{A_x}{1 - A_x}\right)^2 \\
&amp;= b^2 \left(\frac{{}^2A_x - A_x^2}{(1 - A_x)^2}\right) \tag{30.2}
\end{aligned}
$$

A similar derivation for an endowment insurance with benefit $b$ and premium $\pi$ gives:

$$
\begin{aligned}
\operatorname{Var}(_0L) &amp;= \left({}^2A_{x:\pi} - (A_{x:\pi})^2\right) \left(b + \frac{\pi}{d}\right)^2 \tag{30.3} \\
&amp;= b^2 \left(\frac{{}^2A_{x:\pi} - (A_{x:\pi})^2}{(1 - A_{x:\pi})^2}\right) \quad \text{if } \pi \text{ is the net premium} \tag{30.4}
\end{aligned}
$$



<!-- page 630 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

EXAMPLE 30A For a whole life insurance of 1000 on (45):

i) Mortality follows the Standard Ultimate Life Table.
ii)  $i = 0.05$
iii) The gross premium is 21.45.

Calculate the variance of the future loss at issue.

SOLUTION: By formula (30.1),

$$
\operatorname {V a r} (0 L) = (0. 0 3 4 6 3 - 0. 1 5 1 6 1 ^ {2}) \left(1 0 0 0 + \frac {2 1 . 4 5}{0 . 0 5 / 1 . 0 5}\right) ^ {2} = \boxed {2 4, 4 9 7. 6}
$$

An exam question can have you compare the variances of future loss for two different premiums. If we are dealing with whole life insurance, then the first factor  $^2 A_x - A_x^2$  is the same, so it's a matter of comparing the second factor  $(b + \pi /d)^2$ .

EXAMPLE 30B For a fully discrete whole life insurance with face amount 1000, you are given:

i) If the annual premium is 60, the variance of the future loss is 375,000.
ii)  $d = 0.04$

Calculate the variance of the future loss if the annual premium is 80.

SOLUTION: With either premium, the variance of the future loss is  $(^{2}A_{x} - A_{x}^{2})$  times  $(1000 + \pi /d)^{2}$ . So the quotient of the variance of the future loss with premium  $\pi^{\prime}$  over the variance of the future loss with premium  $\pi$  is

$$
\left(\frac {b + \pi^ {\prime} / d}{b + \pi / d}\right) ^ {2} = \left(\frac {b d + \pi^ {\prime}}{b d + \pi}\right) ^ {2}
$$

which in our case is

$$
\left(\frac {4 0 + 8 0}{4 0 + 6 0}\right) ^ {2} = 1. 4 4
$$

and  $1.44(375,000) = \boxed{540,000}$ .

![img-0.jpeg](_assets/Lesson 30 - Premiums - Variance of Future Loss, Discrete/p630-i0-img-0.jpeg)

Quiz 30-1 For a fully discrete 20-year endowment insurance of 1, you are given:

i) If the annual premium is 0.06, then the variance of the future loss is 0.578.
ii) If the annual premium is 0.07, then the variance of the future loss is 0.722.

Calculate the variance of the future loss if the annual premium is 0.08.

# 30.1.2 Variance of net future loss from first principles

For special whole life and endowment insurances, or for other types of insurance, one can calculate the first and second moments of future loss directly and then calculate the variance. On an exam, the insurance would have to be of short duration to make this doable in a reasonable amount of time. The next example illustrates such a question, as well as the use of the normal approximation.

EXAMPLE 30C For a 3-year term insurance policy with face amount 10,000, you are given:

i)

|  t | qx+t-1  |
| --- | --- |
|  1 | 0.10  |
|  2 | 0.15  |
|  3 | 0.20  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 631 -->

30.1. VARIANCE OF NET FUTURE LOSS

ii)  $i = 0.05$
iii) The premium is 1500

Using the normal approximation, calculate the minimum number of policies that must be sold so that the probability that the net future loss is positive is no more than  $5\%$ .

SOLUTION: The present value of the net future loss is

|  Year of death | Present value of loss  |
| --- | --- |
|  1 | 10,000/1.05 - 1500 = 8023.8095  |
|  2 | 10,000/1.052 - 1500(1 + 1/1.05) = 6141.7234  |
|  3 | 10,000/1.053 - 1500(1 + 1/1.05 + 1/1.052) = 4349.2603  |
|  >3 | -1500(1 + 1/1.05 + 1/1.052) = -4289.1156  |

We calculate the first and second moments of  $_0L$

|  Year of death | Probability | 0L | 0L2  |
| --- | --- | --- | --- |
|  1 | 0.100 | 8023.8095 | 64,381,519  |
|  2 | 0.135 | 6141.7234 | 37,720,766  |
|  3 | 0.153 | 4349.2603 | 18,916,066  |
|  >3 | 0.612 | -4289.1156 | 18,396,513  |
|  Probability-weighted total |  | -327.99 | 25,683,279  |

In the above table, the totals are weighted by probability. So the variance of the net future loss is 25,683,279 -  $327.99^2 = 25,575,703$ . To have a  $95\%$  chance of being non-positive, if  $n$  is the number of policies, we need

$$
- 3 2 7. 9 9 n + 1. 6 4 5 \sqrt {2 5 , 5 7 5 , 7 0 3 n} = 0
$$

Dividing out  $\sqrt{n}$ , this means

$$
\sqrt {n} = \frac {1 . 6 4 5 \sqrt {2 5 , 5 7 5 , 7 0 3}}{3 2 7 . 9 9} = 2 5. 3 6 4
$$

$$
n = 2 5. 3 6 4 ^ {2} = 6 4 3. 3 3 6
$$

So the number of policies that must be sold is 644.

![img-1.jpeg](_assets/Lesson 30 - Premiums - Variance of Future Loss, Discrete/p631-i0-img-1.jpeg)

Quiz 30-2 A 2-year pure endowment on  $(x)$  has benefit 1000. You are given:

i)

|  k | k-1|qx  |
| --- | --- | --- |
|  1 | 0.1  |
|  2 | 0.2  |

ii)  $\overline{d} = 0.05$
iii) Annual net premiums determined by the equivalence principle are paid at the beginning of each year. Calculate the variance of the net future loss.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 632 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

# 30.2 Variance of gross future loss

The variance of gross future loss at issue can be calculated from first principles or by formula. Our first example has a direct calculation of the variance of the gross future loss from first principles.

EXAMPLE 30D For a fully discrete 3-year endowment insurance of 1000 on (85):

i) Expenses are as follows:

|   | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  First year | 20% | 25  |
|  Renewal | 5% | 5  |

ii) The annual premium is 400.
iii)  $i = 0.05$
iv)  $q_{85} = 0.05;_{1|q_{85}} = 0.1$

Calculate the variance of the gross future loss.

SOLUTION: Calculate the present value of cumulative premiums net of expenses for each of years 1 through  $k$  recursively. Let  $e_k$  be the accumulation to year  $k$ .

$$
e _ {1} = 4 0 0 (0. 8) - 2 5 = 2 9 5
$$

$$
e _ {2} = 2 9 5 + \frac {4 0 0 (0 . 9 5) - 5}{1 . 0 5} = 6 5 2. 1 4
$$

$$
e _ {3} = 6 5 2. 1 4 + \frac {4 0 0 (0 . 9 5) - 5}{1 . 0 5 ^ {2}} = 9 9 2. 2 8
$$

Then the present value of the loss given death in year  $k$  is  $1000 / 1.05 - 295 = 657.3810$  in year 1,  $1000 / 1.05^2 - 652.14 = 254.8865$  in year 2, and  $1000 / 1.05^3 - 992.28 = -128.4413$  in year 3 or later. Then

$$
\mathbf {E} [ _ {0} L ] = 0. 0 5 (6 5 7. 3 8 1 0) + 0. 1 (2 5 4. 8 8 6 6) + 0. 8 5 (- 1 2 8. 4 4 1 3) = - 5 0. 8 1 7 4
$$

$$
\mathbf {E} \left[ _ {0} L ^ {2} \right] = 0. 0 5 (6 5 7. 3 8 1 0 ^ {2}) + 0. 1 (2 5 4. 8 8 6 6 ^ {2}) + 0. 8 5 (1 2 8. 4 4 1 3 ^ {2}) = 4 2, 1 2 6. 8
$$

$$
\operatorname {V a r} (0 L) = 4 2, 1 2 6. 8 - 5 0. 8 1 7 4 ^ {2} = \boxed {3 9, 5 4 4}
$$

The variance of the gross future loss for whole life and endowment insurances with level expenses past issue can be calculated by formula. The formulas will work even if there are higher expenses in the first year payable at the beginning of the year, but otherwise expenses should not vary by duration. Let  $G$  be the gross premium,  $e$  be the level renewal expense,  $e_f$  the first year expense,  $E$  the settlement expense, and  $b$  the face amount. Then the gross future loss for fully discrete whole life insurance is

$$
_ {0} L = (b + E) v ^ {K _ {x} + 1} + \left(e _ {f} - e\right) - (G - e) \mathbb {I} _ {\overline {{K _ {x} + 1}}}
$$

and  $e_f - e$  is a constant, which does not affect variance. Therefore, the variance is

$$
\operatorname {V a r} (0 L) = \left(^ {2} A _ {s} - A _ {s} ^ {2}\right) \left(b + E + \frac {G - e}{d}\right) ^ {2} \tag {30.5}
$$

Note the following:

1. If  $G$  is determined by the equivalence principle, expenses do not differ between first year and renewal, and there are no settlement expenses, then  $G - e$  is the net premium and the formula reduces to the formula for the variance of the future net loss.
2. A similar formula applies for endowment insurances.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 633 -->

30.2. VARIANCE OF GROSS FUTURE LOSS

Table 30.1: Formula summary for variance of future loss—discrete

The following equations are for fully discrete whole life and endowment insurances with premium  $\pi$  and face amount  $b$ . For whole life, drop  $\mathfrak{m}$ .

$$
\operatorname {V a r} (0 L) = \left(^ {2} A _ {\pm ; \mathfrak {m}} - \left(A _ {\pm ; \mathfrak {m}}\right) ^ {2}\right) \left(b + \frac {\pi}{d}\right) ^ {2} \tag {30.3}
$$

$$
\operatorname {V a r} (0 L) = b ^ {2} \left(\frac {^ {2} A _ {\pm ; \mathfrak {m}} - \left(A _ {\pm ; \mathfrak {m}}\right) ^ {2}}{\left(1 - A _ {\pm ; \mathfrak {m}}\right) ^ {2}}\right) \quad \text {if equivalence principle premium is used} \tag {30.4}
$$

For fully discrete endowment insurance with face amount  $b$ , settlement expenses  $E$ , and level renewal expenses  $e$ ,

$$
\operatorname {V a r} (0 L) = \left(^ {2} A _ {\pm ; \mathfrak {m}} - \left(A _ {\pm ; \mathfrak {m}}\right) ^ {2}\right) \left(b + E + \frac {G - e}{d}\right) ^ {2} \tag {30.5}
$$

For fully discrete whole life insurance, the same formula with the  $\mathfrak{m}$ 's dropped applies.

For two fully discrete whole life or endowment insurances, one with  $b'$  units and premium  $\pi'$  and the other with  $b$  units and premium  $\pi$ , the relative variance of net future loss of the first to the second is

$$
\left(\frac {b ^ {\prime} d + \pi^ {\prime}}{b d + \pi}\right) ^ {2}
$$

EXAMPLE 30E For a fully discrete whole life insurance of 10,000 on (45), you are given

i) The gross premium is 280.
ii) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 60% | 250  |
|  2+ | 5% | 15  |

iii) Expenses of 120 are incurred at the time of payment of claims.
iv) Mortality follows the Standard Ultimate Life Table.
v)  $i = 0.05$

Let  $0L$  be the gross future loss random variable.

Calculate  $\operatorname{Var}(0L)$ .

SOLUTION:

$$
\operatorname {V a r} (0 L) = (0. 0 3 4 6 3 - 0. 1 5 1 6 1 ^ {2}) \left(1 0, 0 0 0 + 1 2 0 + \frac {2 8 0 (0 . 9 5) - 1 5}{0 . 0 5 / 1 . 0 5}\right) ^ {2} = \boxed {2, 7 5 8, 3 6 1}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 634 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

# Exercises

## Net future loss

30.1. For a fully discrete whole life insurance of 1 on (50), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Premiums are calculated with the equivalence principle.

Calculate $\operatorname{Var}(0L)$.

30.2. For a fully discrete 3-year term insurance with a benefit of 1, you are given:

i)

|  t | q_{x+t-1}  |
| --- | --- |
|  1 | 0.04  |
|  2 | 0.06  |
|  3 | 0.10  |

ii) The annual premium is 0.07.
iii) $i = 0.06$

Calculate the variance of the net future loss at issue.

30.3. [MLC-S07:4] For a fully discrete whole life insurance of 150,000 on $(x)$, you are given:

i) $^2 A_x = 0.0143$
ii) $A_{x} = 0.0653$
iii) The annual premium is determined using the equivalence principle.
iv) $L$ is the future loss random variable.

Calculate the standard deviation of $L$.

(A) 14,000
(B) 14,500
(C) 15,100
(D) 15,600
(E) 16,100

30.4. [150-F87:17] $L$ is the loss random variable for a fully discrete 2-year term insurance of 1 issued to $(x)$.

The net level annual premium is calculated using the equivalence principle.

You are given:

i) $q_{x} = 0.1$
ii) $q_{x + 1} = 0.2$
iii) $v = 0.9$

Calculate $\operatorname{Var}(L)$.

(A) 0.119
(B) 0.143
(C) 0.160
(D) 0.187
(E) 0.202

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 635 -->

EXERCISES FOR LESSON 30
613

30.5. [150-S88:17] For a fully discrete whole life insurance of 1000 issued to $(x)$, you are given:

i) $^2 A_x = 0.08$
ii) $A_x = 0.2$
iii) The annual premium is determined using the equivalence principle.

$S$ is the sum of the net future loss-at-issue random variables for 100 such independent policies.

Calculate the standard deviation of $S$.

(A) 1,000
(B) 2,500
(C) 7,000
(D) 10,000
(E) 25,000

30.6. [150-F88:12] A fully discrete whole life insurance of 1 with a level annual premium is issued to $(x)$.

You are given:

i) $L$ is the loss-at-issue random variable if the premium is determined in accordance with the equivalence principle.
ii) $\operatorname{Var}(L) = 0.75$
iii) $L^*$ is the net future loss-at-issue random variable if the premium is determined such that $\mathbf{E}[L^*] = -0.5$.

Calculate $\operatorname{Var}(L^*)$.

(A) 0.3333
(B) 0.5625
(C) 0.7500
(D) 1.1250
(E) 1.6875

30.7. [150-S91:16]$_0 L$ is the loss-at-issue random variable for a fully discrete whole life insurance of 1 on (49).

You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) $\operatorname{Var}(0L) = 0.10$

Calculate $\mathbf{E}[0L]$

30.8. [CAS4A-S92:20] (2 points) For a fully discrete whole life insurance on $(x)$, you are given:

i) $d = 0.06$
ii) $A_x = 0.4$
iii) $^2 A_x = 0.2$
iv) The annual premium is $5\%$ of the amount of insurance.
v) $L$ is the net future loss random variable at the time of issue for a policy of this type with amount of insurance 1.

Determine $\mathbf{E}[L]$.

(A) Less than $-1.0$
(B) At least $-1.0$, but less than $-0.75$
(C) At least $-0.75$, but less than $-0.50$
(D) At least $-0.50$, but less than $-0.25$
(E) At least $-0.25$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 636 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

30.9. [150-81-94:24]  $_0L$  is the loss-at-issue random variable for a fully discrete  $n$ -year endowment insurance of 1 on  $(x)$  with premium  $P_{x:\mathfrak{m}}$ .

You are given:

i)  ${}^{2}{A}_{x : \mathrm{{m}}} = {0.1774}$
ii)  $P_{x:\mathfrak{m}} / d = 0.5850$

Calculate  $\operatorname{Var}(0L)$ .

(A) 0.065

(B) 0.103

(C) 0.140

(D) 0.174

(E) 0.201

Use the following information for questions 30.10 and 30.11:

For a fully discrete whole life insurance on  $(x)$ , you are given:

i)  $d = 0.05$
ii)  $A_{x} = 0.4$
iii)  ${}^{2}A_{x} = 0.2$
iv) The annual premium is 0.05 times the amount of insurance.

30.10. [150-S90:A5(a)]  $L$  is the loss-at-issue random variable for a policy of this type of amount 1.

Calculate  $\mathbf{E}[L]$  and  $\operatorname{Var}(L)$ .

30.11. [150-S90:A5(b)] An insurance company issues 145 policies of this type with the following amounts of insurance:

|  Amounts of Insurance | Number of Policies  |
| --- | --- |
|  1 | 135  |
|  3 | 10  |

Assume the losses are independent.

Use the normal approximation to calculate the probability that the present value at issue of the insurer's total gain on these policies will exceed 45.

30.12. [4-S86:27] You are given  $K_{i}q_{x} = 0.5^{K + 1}$  for  $K = 0,1,2,\ldots$

$P$  is the annual net premium for a fully discrete whole life insurance of 1.

Determine the variance of the net future loss random variable  $v^{K + 1} - P\bar{a}_{\overline{K + 1}}$  for  $i > 0$ .

(A)  $\frac{1}{2} \cdot \frac{v}{2 - v}$

(B)  $\frac{1}{2} \cdot \left(\frac{2}{2 - v}\right)^2$

(C)  $\frac{1}{2} \cdot \left(\frac{v}{2 - v}\right)^2$

(D)  $\frac{1}{2} \cdot \frac{v^2}{2 - v^2}$

(E)  $\frac{v^2}{2 - v^2}$

30.13.  $L(x)$  is the net future loss random variable for a fully discrete whole life policy of 1 on  $(x)$  for which the annual premium is determined from the equivalence principle. You are given:

i)  $A_{60} = 0.5$
ii)  $q_{60} = 0.01$
iii)  $\operatorname{Var}\big(L(60)\big) = 0.2$
iv)  $i = 0.05$

Calculate  $\operatorname{Var}(L(61))$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 637 -->

EXERCISES FOR LESSON 30
615

30.14. You are given:
i) $A_{50} = 0.2$
ii) $^2 A_{50} = 0.06$
iii) $d = 0.05$

The annual premium for a fully discrete whole life insurance on (50) with face amount 1000 is 13. The probability of a net future loss on a portfolio of $n$ policies, using the normal approximation, is $5\%$.

Determine $n$.

30.15. [150-F97:9] A fully discrete 40-year endowment insurance of 1 is issued to each of $n$ people age $x$. Premiums are payable at the beginning of each year. You are given:
i) The premium mistakenly charged is the net premium for a fully discrete 40-year term insurance of 1 on $(x)$.
ii) $d = 0.057$
iii) $A_{x:401}^{1} = 0.257$
iv) $A_{x:401} = 0.268$
v) $^2 A_{x:401} = 0.0745$
vi) Losses are independent and the total portfolio of losses is assumed to follow the normal distribution.
vii) The probability of a positive loss on the total portfolio is $95\%$.

Calculate $n$.

(A) 110
(B) 120
(C) 130
(D) 140
(E) 150

30.16. [150-S98:12, CAS4-S90:18] For a fully discrete whole life insurance of 1 on $(x)$, you are given:
i) $A_{x} = 0.190$
ii) $^2 A_x = 0.064$
iii) $d = 0.057$
iv) The level annual premium payable is $\pi_{x} = 0.019$.
v) The insurer issues $N$ such insurances.
vi) The losses are independent.
vii) $N$ is the smallest number of such insurances for which the probability, using the normal approximation, of a positive aggregate loss is less than 0.05.

Calculate $N$.

(A) 15
(B) 16
(C) 18
(D) 20
(E) 21

30.17. [SOA3-F03:31] For a block of fully discrete whole life insurances of 1 on independent lives age $x$, you are given:
i) $i = 0.06$
ii) $A_{x} = 0.24905$
iii) $^2 A_x = 0.09476$
iv) $\pi = 0.025$, where $\pi$ is the gross premium for each policy.
v) Losses are based on the gross premium.

Using the normal approximation, calculate the minimum number of policies the insurer must issue so that the probability of a positive total loss on the policies issued is less than or equal to 0.05.

(A) 25
(B) 27
(C) 29
(D) 31
(E) 33

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 638 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

Use the following information for questions 30.18 through 30.21:

|  An insurance company issued the following fully discrete n-year endowment insurances, all at issue age x:  |   |   |   |
| --- | --- | --- | --- |
|   | Face amount | Annual Premium | Number of policies  |
|   | 2 | 0.16 | 100  |
|   | 4 | 0.32 | 100  |
|  You are given:  |   |   |   |
|  i) | d = 0.05 |  |   |
|  ii) | A_{x}:m = 0.60 |  |   |
|  iii) | ²A_{x}:m = 0.40 |  |   |
|  iv) | Losses are independent. |  |   |
|  v) | There are no expenses. |  |   |

30.18. [150-82-94:38] Calculate the expected value of the loss-at-issue random variable of one insurance with a face amount of 2.

(A) -0.08

(B) -0.04

(C) -0.02

(D) -0.01

(E) 0.00

30.19. [150-82-94:39] Calculate the variance of the loss-at-issue random variable of one insurance with a face amount of 2.

(A) 0.25

(B) 0.27

(C) 0.71

(D) 1.00

(E) 1.08

30.20. [150-82-94:40] Calculate the variance of the total expected loss-at-issue of the insurance company.

(A) 160

(B) 430

(C) 540

(D) 650

(E) 1420

30.21. [150-82-94:41] Using the normal approximation, calculate the probability that the present value at issue of total gains for the insurance company will exceed 0.

(A) 0.50

(B) 0.69

(C) 0.85

(D) 0.90

(E) 0.98

## Gross future loss

30.22. For a fully discrete whole life insurance of 10,000 on (40):

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) Expenses are

(a) $50\%$ of gross premium plus 100 in the first year.
(b) $4\%$ of gross premium plus 10 in renewal years.

iv) The gross premium is 121.20.
v) $_0L$ is the loss-at-issue random variable.

Calculate the standard deviation of $_0L$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 639 -->

EXERCISES FOR LESSON 30
617

30.23. For a fully discrete whole life insurance of 10,000 on $(x)$, you are given:

i) $i = 0.06$
ii) $A_{x} = 0.240$
iii) $\operatorname{Var}(v^{K_x + 1}) = 0.042$
iv) Expenses are

|   | Percent of premium | Per policy  |
| --- | --- | --- |
|  First year | 65% | 150  |
|  Renewal | 5% | 15  |

v) The gross premium is 260.

Using the normal approximation, calculate the probability of a positive loss for a portfolio of 100 such policies.

Additional old SOA Exam LTAM questions: F19:B4(d), S21-1:12,B3(d), F21-A:10

Multiple choice sample questions: 6.6, 6.12, 6.19, 6.30, 6.33, 6.54

# Solutions

30.1. This is an immediate application of formula (30.2). We look up $A_{50} = 0.18931$ and $^{2}A_{50} = 0.05108$ in the Standard Ultimate Life Table.

$$
\begin{array}{l}
\operatorname{Var}(0L) = \frac{^{2}A_{50} - A_{50}^{2}}{(1 - A_{50})^{2}} \\
= \frac{0.05105 - 0.18931^{2}}{(1 - 0.18931)^{2}} = \boxed{0.02319}
\end{array}
$$

30.2. We will calculate the first moment and the second moment of the loss. The following table tabulates the loss for each possible value of $K$: the present value of the insurance (which is 0 if $K \geq 3$) minus the present value of the annuity (0.07 each year for $K + 1$ years). Please note that $p_k$ in the following table merely means $\operatorname{Pr}(K = k)$ and is not standard actuarial notation.

|  k | Pr(K=k)p_k | Present value of insurance | Present value of annuity | Future loss l_k | p_k × l_k | p_k × l_k^2  |
| --- | --- | --- | --- | --- | --- | --- |
|  0 | 0.04 | 0.943396 | 0.07 | 0.873396 | 0.034936 | 0.030513  |
|  1 | 0.0576 | 0.889996 | 0.136038 | 0.753959 | 0.043428 | 0.032743  |
|  2 | 0.09024 | 0.839619 | 0.198337 | 0.641282 | 0.057869 | 0.037111  |
|  ≥ 3 | 0.81216 | 0 | 0.198337 | -0.198337 | -0.161081 | 0.031949  |
|  Total |  |  |  |  | -0.024848 | 0.132315  |

The variance is therefore $0.132315 - (-0.024848)^2 = \boxed{0.131697}$.

30.3. Use formula (30.2).

$$
\begin{array}{l}
\operatorname{Var}(L) = 150,000^{2} \left(\frac{^{2}A_{x} - A_{x}^{2}}{(1 - A_{x})^{2}}\right) = 150,000^{2} \left(\frac{0.0143 - 0.0653^{2}}{(1 - 0.0653)^{2}}\right) = 150,000^{2} (0.011487) \\
\sqrt{\operatorname{Var}(0L)} = 150,000 \sqrt{0.011487} = 150,000 (0.107178) = \boxed{16,077} \quad \text{(E)}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 640 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

30.4. The present value of the insurance is

$$
A _ {\lambda : 2 ]} ^ {1} = (0. 1) (0. 9) + (0. 9) (0. 2) \left(0. 9 ^ {2}\right) = 0. 2 3 5 8
$$

The present value of the annuity is

$$
\tilde {a} _ {x: 2 ]} = 1 + (0. 9) (0. 9) = 1. 8 1
$$

So the premium is  $0.2358 / 1.81 = 0.130276$ . The expected loss is 0, so the variance is the second moment. The following table calculates the second moment:

|  k | Pr(K=k)p_k | Present value of insurance | Present value of annuity | Future loss l_k | p_k×l_k^2  |
| --- | --- | --- | --- | --- | --- |
|  0 | 0.10 | 0.90 | 0.130276 | 0.769724 | 0.059247  |
|  1 | 0.18 | 0.81 | 0.247525 | 0.562475 | 0.056948  |
|  ≥2 | 0.72 | 0 | 0.247525 | -0.247525 | 0.044113  |
|  Total |  |  |  |  | 0.160309  |

$$
\operatorname {V a r} (L) = \boxed {0. 1 6 0 3 0 9}. \quad (\mathbf {C})
$$

30.5. We can use the formula

$$
\begin{array}{l} \operatorname {V a r} (0 L) = \frac {^ 2 A _ {x} - A _ {x} ^ {2}}{(1 - A _ {x}) ^ {2}} \\ = \frac {0 . 0 8 - 0 . 2 ^ {2}}{(1 - 0 . 2) ^ {2}} = 0. 0 6 2 5 \\ \end{array}
$$

The standard deviation for one policy for 1 is 0.25. This is multiplied by 1000 since the face amount of each policy is 1000, and by 10, the square root of 100, since the variance of 100 policies is 100 times the variance of one policy (so the standard deviation of 100 policies is  $\sqrt{100}$  times the standard deviation of one policy). The answer is  $10,000(0.25) = \boxed{2500}$ . (B)

30.6. If we let  $P^*$  denote the revised premium determined such that  $\mathbf{E}[L^*] = -0.5$ , then

$$
\begin{array}{l} A _ {x} - P ^ {*} \tilde {a} _ {x} = - 0. 5 \\ A _ {x} = P ^ {*} \tilde {a} _ {x} - 0. 5 \\ P ^ {*} = \frac {A _ {x} + 0 . 5}{\tilde {a} _ {x}} = \frac {1 . 5}{\tilde {a} _ {x}} - d \\ \end{array}
$$

Now we calculate the variance of  $L^{*}$

$$
\begin{array}{l} \operatorname {V a r} \left(L ^ {*}\right) = \left(^ {2} A _ {x} - A _ {x} ^ {2}\right) \left(1 + \frac {P ^ {*}}{d}\right) ^ {2} \\ = \left(^ {2} A _ {x} - A _ {x} ^ {2}\right) \left(\frac {1 . 5}{d \tilde {a} _ {x}}\right) ^ {2} \\ = 2. 2 5 \operatorname {V a r} (L) = \boxed {1. 6 8 7 5} \tag {E} \\ \end{array}
$$

30.7. We back out  $G$ , the gross premium.

$$
\left(^ {2} A _ {4 9} - A _ {4 9} ^ {2}\right) \left(1 + \frac {G}{d}\right) ^ {2} = 0. 1 0
$$

$$
\left(0. 0 4 7 2 7 - 0. 1 8 1 1 4 ^ {2}\right) \left(1 + \frac {G}{d}\right) ^ {2} = 0. 1 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 641 -->

EXERCISE SOLUTIONS FOR LESSON 30
619

$$
0.014458 \left(1 + \frac{G}{d}\right)^2 = 0.10
$$

$$
1 + \frac{G}{d} = \sqrt{0.10 / 0.014458} = 2.62991
$$

$$
\frac{G}{d} = 1.62991
$$

Now we calculate $\mathbf{E}[L]$.

$$
\begin{array}{l}
\mathbf{E}[L] = A_{49} - G \bar{a}_{49} \\
= 0.18114 - \left(\frac{G}{d}\right)(1 - A_{49}) \\
= 0.18114 - 1.62991(1 - 0.18114) = \boxed{-1.1535}
\end{array}
$$

30.8. $\mathbf{E}[L] = A_x - P\bar{a}_x$

$$
\begin{array}{l}
\bar{a}_x = \frac{1 - A_x}{d} = \frac{1 - 0.4}{0.06} = 10 \\
= 0.4 - 0.05(10) = \boxed{-0.1} \quad (\mathbf{E})
\end{array}
$$

The information on $^2A_x$ is extraneous. Perhaps the CAS question writers were copying the next exercise and forgot to omit this when they removed the part about variance.

30.9. We back out $A_{x:\overline{m}}$ from $P_{x:\overline{m}} / d$.

$$
0.5850 = \frac{P_{x:\overline{m}}}{d} = \frac{A_{x:\overline{m}}}{\bar{a}_{x:\overline{m}}d} = \frac{A_{x:\overline{m}}}{1 - A_{x:\overline{m}}}
$$

$$
0.5850 - 0.5850A_{x:\overline{m}} = A_{x:\overline{m}}
$$

$$
A_{x:\overline{m}} = 0.369085
$$

$$
\begin{array}{l}
\operatorname{Var}(0L) = \left(^2A_{x:\overline{m}} - A_{x:\overline{m}}^2\right)\left(1 + \frac{P_{x:\overline{m}}}{d}\right)^2 \\
= (0.1774 - 0.369085^2)(1.5850^2) = \boxed{0.103444} \quad (\mathbf{B})
\end{array}
$$

30.10. $\mathbf{E}[L] = 0.4 - 0.05\left(\frac{1 - 0.4}{0.05}\right) = \boxed{-0.2}$

$$
\begin{array}{l}
\operatorname{Var}(L) = (0.2 - 0.4^2)\left(1 + \frac{0.05}{0.05}\right)^2 \\
= (0.04)(2^2) = \boxed{0.16}
\end{array}
$$

30.11. Let $S$ be the gain random variable (the negative of the loss random variable) for the entire book of business. The expected gain per issue per unit is the negative of $-0.2$ which was calculated in the previous exercise, or 0.2, and the variance of the gain per issue per unit is the same as the variance of the loss per issue per unit, or 0.16. We multiply 0.2 by the number of units and 0.16 by the number of units squared:

$$
\begin{array}{l}
\mathbf{E}[S] = (135 + 3(10))(0.2) = 33 \\
\operatorname{Var}(S) = (135(1^2) + 10(3^2))(0.16) = 36 \\
\Pr(S > 45) = \Pr\left(\frac{S - 33}{\sqrt{36}} > \frac{45 - 33}{\sqrt{36}}\right) = \Pr\left(\frac{S - 33}{6} > 2\right) \\
= 1 - \Phi(2) \quad \text{where } \Phi \text{ is the standard normal cumulative distribution function} \\
= 1 - 0.9772 = \boxed{0.0228}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 642 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

30.12.
$$
A_x = \sum_{k=0}^{\infty} (0.5v)^{k+1} = \frac{0.5v}{1 - 0.5v} = \frac{v}{2 - v}
$$
$$
^2A_x = \frac{0.5v^2}{1 - 0.5v^2} = \frac{v^2}{2 - v^2}
$$
$$
1 - A_x = \frac{1 - v}{1 - 0.5v} = \frac{2(1 - v)}{2 - v}
$$
$$
\begin{aligned}
\operatorname{Var}(L) &amp;= \frac{^2A_x - A_x^2}{(1 - A_x)^2} \\
&amp;= \left(\frac{v^2}{2 - v^2} - \frac{v^2}{(2 - v)^2}\right) \left(\frac{(2 - v)^2}{4(1 - v)^2}\right) \\
&amp;= \left(\frac{v^2}{2 - v^2}\right) \left(\frac{1}{4(1 - v)^2}\right) \left((2 - v)^2 - (2 - v^2)\right) \\
&amp;= \left(\frac{v^2}{2 - v^2}\right) \left(\frac{1}{4(1 - v)^2}\right) (4 - 4v + v^2 - 2 + v^2) \\
&amp;= \left(\frac{v^2}{2 - v^2}\right) \left(\frac{1}{2}\right) \quad \text{(D)}
\end{aligned}
$$

30.13. Back out $^2A_{60}$ from $\operatorname{Var}(L(60))$ and $A_{60}$.

$$
\operatorname{Var}(L(60)) = \frac{^2A_{60} - A_{60}^2}{(1 - A_{60})^2}
$$
$$
0.2 = \frac{^2A_{60} - 0.25}{0.25}
$$
$$
^2A_{60} = 0.25(0.2) + 0.25 = 0.3
$$

Use recursion to calculate $A_{61}$ and $^2A_{61}$.

$$
A_{60} = v(q_{60} + p_{60}A_{61})
$$
$$
0.5(1.05) = 0.01 + 0.99A_{61}
$$
$$
A_{61} = \frac{0.5(1.05) - 0.01}{0.99} = 0.520202
$$
$$
^2A_{60} = v^2(q_{60} + p_{60}^2A_{61})
$$
$$
0.3(1.05^2) = 0.01 + 0.99^2A_{61}
$$
$$
^2A_{61} = \frac{0.3(1.05^2) - 0.01}{0.99} = 0.323990
$$

Calculate $\operatorname{Var}(L(61))$ using equation (30.2).

$$
\operatorname{Var}(L(61)) = \frac{^2A_{61} - A_{61}^2}{(1 - A_{61})^2} = \frac{0.323990 - 0.520202^2}{(1 - 0.520202)^2} = \boxed{0.2319}
$$

30.14. The EPV of the premium annuity is $P(1 - 0.2)/0.05 = 16P$. The expected future loss is $200 - 16(13) = -8$. The variance of future loss is $(0.06 - 0.2^2)(1000 + 20P)^2 = 31,752$. Therefore we want to solve the following for $n$:

$$
-8 + \frac{1.645}{\sqrt{n}} \sqrt{31,752} = 0
$$

Let's proceed.

$$
1.645\sqrt{31,752} = 8\sqrt{n}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 643 -->

EXERCISE SOLUTIONS FOR LESSON 30
621

$$
\sqrt{n} = \frac{293.124}{8} = 36.64
$$

$$
n = \boxed{1343}
$$

30.15. The expected value of the loss for each person is $0.268 - 0.257 = 0.011$, since the probabilities of premium payments don't change. This is in contrast to a situation in which a mistake is made in the survival probability and the expected value of the loss is therefore greater than the difference in single premiums since the probabilities of premium payments also change.

The variance of the loss for each person is

$$
\begin{aligned}
\operatorname{Var}(0L) &amp;= \left(1 + \frac{p}{d}\right)^2 \left(^2 A_{x:401} - A_{x:401}^2\right) \\
&amp;= \left(1 + \frac{0.057 A_{x:401}^2}{(1 - A_{x:401}) 0.057}\right)^2 (0.0745 - 0.268^2) \\
&amp;= \left(1 + \frac{0.257}{1 - 0.268}\right)^2 (0.002676) \\
&amp;= (1.351092^2)(0.002676) = 0.004885
\end{aligned}
$$

We want $n$ such that $0.011n - 1.645\sqrt{0.004885n} = 0$. Divide through by $\sqrt{n}$ to obtain

$$
\begin{aligned}
0.011\sqrt{n} &amp;= 1.645\sqrt{0.004885} \\
\sqrt{n} &amp;= 10.4521 \\
n &amp;= \boxed{109.25} \quad \text{(A)}
\end{aligned}
$$

30.16. The expected value of the premium payments is

$$
\pi_x \bar{a}_x = 0.019 \left(\frac{1 - 0.190}{0.057}\right) = 0.27
$$

and the expected value of the insurance is $A_x = 0.19$, so the expected net future loss is $0.19 - 0.27 = -0.08$. The variance of $0L$ is:

$$
\begin{aligned}
\operatorname{Var}(0L) &amp;= \left(1 + \frac{\pi_x}{\bar{d}}\right)^2 \left(^2 A_x - A_x^2\right) \\
&amp;= \left(1 + \frac{0.19}{0.57}\right)^2 (0.064 - 0.190^2) = 0.0496
\end{aligned}
$$

We want $N$ such that $-0.08N + 1.645\sqrt{0.0496N} = 0$. Then

$$
\begin{aligned}
0.08\sqrt{N} &amp;= 1.645\sqrt{0.0496} \\
\sqrt{N} &amp;= \frac{1.645}{0.08} \sqrt{0.0496} \\
N &amp;= \left(\frac{1.645}{0.08}\right)^2 (0.0496) = \boxed{20.9717} \quad \text{(E)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 644 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

30.17. The mean loss per policy is

$$
\mathbf {E} [ _ {0} L ] = A _ {x} - \pi \bar {a} _ {x} = 0. 2 4 9 0 5 - 0. 0 2 5 \frac {(1 - 0 . 2 4 9 0 5) (1 . 0 6)}{0 . 0 6} = 0. 2 4 9 0 5 - (0. 0 2 5) (1 3. 2 6 6 7 8) = - 0. 0 8 2 6 2
$$

The variance of the loss is

$$
\begin{array}{l} \operatorname {V a r} (_ {0} L) = \left(^ {2} A _ {x} - A _ {x} ^ {2}\right) \left(1 + \frac {\pi}{d}\right) ^ {2} \\ = (0. 0 9 4 7 6 - 0. 2 4 9 0 5 ^ {2}) \left(1 + \frac {0 . 0 2 5 (1 . 0 6)}{0 . 0 6}\right) ^ {2} \\ = (0. 0 3 2 7 3 4) (2. 0 7 8 4 0 3) = 0. 0 6 8 0 3 5 \\ \end{array}
$$

We need  $n$  policies such that

$$
\begin{array}{l} n \mathbf {E} [ _ {0} L ] + 1. 6 4 5 \sqrt {n \operatorname {V a r} (_ {0} L)} = 0 \\ - 0. 0 8 2 6 2 + \frac {1 . 6 4 5 (0 . 2 6 0 8 3 5)}{\sqrt {n}} = 0 \\ - 0. 0 8 2 6 2 + \frac {0 . 4 2 9 0 7}{\sqrt {n}} = 0 \\ \sqrt {n} = \frac {0 . 4 2 9 0 7}{0 . 0 8 2 6 2} \\ n = 2 6. 9 7 0 9 \\ \end{array}
$$

Thus at least 27 policies are needed. (B)

30.18.

$$
\mathbf {E} [ L ] = 2 (0. 6 0) - 0. 1 6 \left(\frac {1 - 0 . 6 0}{0 . 0 5}\right) = \boxed {- 0. 0 8} \quad (\mathbf {A})
$$

30.19. As discussed in the previous lesson, you can use the premium per unit (0.08) as  $P$  and multiply the resulting variance by units squared, or  $2^2$ :

$$
\operatorname {V a r} (L) = 4 \left(0. 4 0 - 0. 6 0 ^ {2}\right) \left(1 + \frac {0 . 0 8}{0 . 0 5}\right) ^ {2} = \boxed {1. 0 8 1 6} \quad (\mathbf {E})
$$

Alternatively, you can use the factor  $(S + bP / d)^2 = (2 + 0.16 / 0.05)^2$  instead of  $(1 + 0.08 / 0.05)^2$  in the formula.

30.20. Let  $S$  be the total loss. Doubling the face amount (to 4) quadruples the variance.

$$
\operatorname {V a r} (S) = (1. 0 8 1 6) (1 0 0) + 2 ^ {2} (1. 0 8 1 6) (1 0 0) = \boxed {5 4 0. 8} \quad (\mathbf {C})
$$

30.21. The expected value of the loss is  $-0.08$  for a policy of 2 and  $-0.16$  for a policy of 4. The total expected value is

$$
\mathbf {E} [ S ] = (1 0 0) (- 0. 0 8) + 1 0 0 (- 0. 1 6) = - 2 4
$$

The probability that the present value at issue of total gains exceeds 0, or in other words that the present value of losses is less than 0, is

$$
\Phi \left(\frac {2 4}{\sqrt {5 4 0 . 8}}\right) = \Phi (1. 0 3) = \boxed {0. 8 4 8 5} \quad (\mathbf {C})
$$

30.22. We use equation (30.5). Renewal expenses are  $0.04G + 10 = 0.04(121.20) + 10 = 14.848$ .

$$
\begin{array}{l} \operatorname {V a r} (_ {0} L) = \left(^ {2} A _ {4 0} - A _ {4 0} ^ {2}\right) \left(b + \frac {G - e}{d}\right) ^ {2} \\ = (0. 0 2 3 4 7 - 0. 1 2 1 0 6 ^ {2}) \left(1 0, 0 0 0 + \frac {1 2 1 . 2 0 - 1 4 . 8 4 8}{0 . 0 5 / 1 . 0 5}\right) ^ {2} = 1, 3 1 9, 1 3 8. 2 2 \\ \end{array}
$$

$$
\sqrt {\operatorname {V a r} (_ {0} L)} = \boxed {1, 1 4 8. 5 4}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 645 -->

QUIZ SOLUTIONS FOR LESSON 30
623

30.23. Let $L$ be the future loss on one policy, $e_f$ first year expenses, $e_r$ renewal expenses.

$$
\begin{array}{l}
\ddot{a}_x = \frac{1 - 0.24}{0.06 / 1.06} = 13.42667 \\
\mathbf{E}[L] = 10,000A_x - (G - e_r)\ddot{a}_x + (e_f - e_r) \\
= 2400 - (260(0.95) - 15)(13.42667) + 260(0.6) + 135 = -423.987 \\
\mathrm{Var}(L) = \mathrm{Var}(v^{K_x + 1})\left(b + \frac{G - e_r}{d}\right)^2 \\
= 0.042\left(10,000 + \frac{260(0.95) - 15}{0.06 / 1.06}\right)^2 = 8,348,441 \\
\end{array}
$$

For 100 policies, multiply mean and variance by 100. The probability that the loss will be greater than 0 is

$$
1 - \Phi\left(\frac{0 - (-42398.7)}{\sqrt{834,844,100}}\right) = 1 - \Phi(1.47) = \boxed{0.0708}
$$

# Quiz Solutions

30-1. The relative variance of future loss for premiums of 0.07 to 0.06 is

$$
\begin{array}{l}
\left(\frac{0.07 + d}{0.06 + d}\right)^2 = \frac{0.722}{0.578} = 1.249135 \\
\frac{0.07 + d}{0.06 + d} = \sqrt{1.249135} = 1.117647 \\
0.07 + d = 1.117647(0.06) + 1.117647\delta \\
d = \frac{0.07 - 1.117647(0.06)}{0.117647} = 0.025 \\
\end{array}
$$

The variance of the future loss if the continuous premium is 0.08 is 0.722 times the relative variance to 0.07:

$$
0.722\left(\frac{0.08 + 0.025}{0.07 + 0.025}\right)^2 = \boxed{0.882}
$$

30-2. Note that $_{2}p_{x} = 1 - 0.1 - 0.2 = 0.7$. The net premium is

$$
\ddot{a}_{x;21} = 1 + (1 - 0.1)(0.95) = 1.855
$$

$$
1000P_{x;21} = \frac{1000(0.95^2)(0.7)}{1.855} = 340.5660
$$

The present value of the net future loss is

- 340.5660 if death occurs in the first year.
- 340.5660(1 + 0.95) = -664.1038 if death occurs in the second year.
- 1000(0.95²) - 664.1038 = 238.3962 if the insured survives two years.

Since the equivalence principle is used, the variance of the net future loss equals the second moment, which is

$$
\mathrm{Var}(0L) = 0.1(-340.5660)^2 + 0.2(-664.1038)^2 + 0.7(238.3962)^2 = \boxed{139,588}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 646 -->

30. PREMIUMS: VARIANCE OF FUTURE LOSS, DISCRETE

![img-2.jpeg](_assets/Lesson 30 - Premiums - Variance of Future Loss, Discrete/p646-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 647 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION:

Which god is considered the “destroyer” and is part of the Hindu Trinity

Answer: Shiva

![img-3.jpeg](_assets/Lesson 30 - Premiums - Variance of Future Loss, Discrete/p647-i0-img-3.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 648 -->

^{}[]
