<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 37 Policy Values: Variance of Loss -->



<!-- page 751 -->

Lesson 37

Policy Values: Variance of Loss

Reading: Actuarial Mathematics for Life Contingent Risks $3^{\mathrm{rd}}$ edition exercises 7.8, 7.10

So far we've talked about the expected value of the future loss at time $t$. We've also discussed the variance of the future loss at time 0 in lessons 31 and 30. The net future loss at time $t$ random variable $_tL$ is the present value of future insurance benefits at time $t$ minus the premium times the present value of the future premium annuity at time $t$. So for fully continuous whole life or endowment insurance with premiums $P$ not necessarily determined by the equivalence principle, the variance of the future loss is

$$
\operatorname{Var}(tL \mid T_x \geq t) = \operatorname{Var}(Z) \left(b + \frac{P}{\delta}\right)^2 \tag{37.1}
$$

where

- $\operatorname{Var}(Z)$ is $\frac{2\tilde{A}_{x+t} - \tilde{A}_{x+t}^2}{2}$ for a whole life insurance and $\frac{2\tilde{A}_{x+t:\overline{n-t}} - (\tilde{A}_{x+t:\overline{n-t}})^2}{2}$ for an $n$-year endowment insurance,
- $b$ is the face amount.

The same formulas apply for the future loss at time $t$ on a fully discrete insurance with benefits payable at the end of the year of death if $t$ is an integer, removing the bars from the insurances and replacing $\delta$ with $d$; for example, for an annual whole life insurance with premium $P$ and face amount $b$,

$$
\operatorname{Var}(kL \mid K_x \geq k) = \left(\frac{2A_{x+k} - A_{x+k}^2}{2}\right) \left(b + \frac{P}{d}\right)^2 \tag{37.2}
$$

If the equivalence principle is used to determine premiums, then for unit insurances:

$$
\operatorname{Var}(tL \mid T_x \geq t) = \frac{\frac{2\tilde{A}_{x+t} - \tilde{A}_{x+t}^2}{(1 - \tilde{A}_x)^2}}{2} \quad \text{for continuous premium continuous whole life insurance} \tag{37.3}
$$

$$
\operatorname{Var}(kL \mid K_x \geq k) = \frac{\frac{2A_{x+k} - A_{x+k}^2}{(1 - A_x)^2}}{2} \quad \text{for annual premium annual whole life insurance, integral } k \tag{37.4}
$$

$$
\operatorname{Var}(tL \mid T_x \geq t) = \frac{\frac{2\tilde{A}_{x+t:\overline{n-t}} - (\tilde{A}_{x+t:\overline{n-t}})^2}{(1 - \tilde{A}_{x:\pi})^2}}{2} \quad \text{for continuous premium continuous endowment insurance, } t < n \tag{37.5}
$$

$$
\operatorname{Var}(kL \mid K_x \geq k) = \frac{\frac{2A_{x+k:\overline{n-k}} - (A_{x+k:\overline{n-k}})^2}{(1 - A_{x:\pi})^2}}{2} \quad \text{for annual premium annual endowment insurance, integral } k < n \tag{37.6}
$$

These formulas are the same as the formulas of Lessons 31 and 30, except that the numerators are based on age $x + t$ instead of age $x$; the denominators are still based on age $x$. The variance of future loss usually goes to 0 as $t$ increases.

EXAMPLE 37A For a fully continuous whole life insurance of 1 on (65), you are given:

i) Mortality is uniformly distributed with $\omega = 100$.
ii) $\delta = 0.1$
iii) The annual premium is calculated with the equivalence principle.

Calculate $\operatorname{Var}(20L \mid T_{65} \geq 20)$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 752 -->

37. POLICY VALUES: VARIANCE OF LOSS

SOLUTION: First let's calculate  $\tilde{A}_x$  at  $x = 65$  and 85. Since we've done this so many times, I'll be brief here.

$$
\tilde {A} _ {6 5} = \frac {\tilde {a} _ {\overline {{3 5}} | 0 . 1}}{3 5} = \frac {1 - e ^ {- 3 . 5}}{3 . 5} = 0. 2 7 7 0 8 6
$$

$$
\tilde {A} _ {8 5} = \frac {\tilde {a} _ {\overline {{1 5}} | 0 . 1}}{1 5} = \frac {1 - e ^ {- 1 . 5}}{1 . 5} = 0. 5 1 7 9 1 3
$$

$$
{ } ^ { 2 } \tilde { A } _ { 8 5 } = \frac { \tilde { a } _ { \overline { { 1 5 } } | 0 . 2 } } { 1 5 } = \frac { 1 - e ^ { - 3 } } { 3 } = 0 . 3 1 6 7 3 8
$$

$$
\operatorname {V a r} \left(2 0 L \mid T _ {6 5} \geq 2 0\right) = \frac {0 . 3 1 6 7 3 8 - 0 . 5 1 7 9 1 3 ^ {2}}{(1 - 0 . 2 7 7 0 8 6) ^ {2}} = \boxed {0. 0 9 2 8 1 2}
$$

Here is an example not using the formulas.

EXAMPLE 37B A special fully discrete 3-year endowment insurance on  $(x)$  pays a death benefit of 500 if death occurs in the first year, 750 if death occurs in the second year, and 1000 if death occurs in the third year. The pure endowment benefit is 1000.

You are given:

i) Premiums of 300 are paid at the beginning of each year.
ii) Mortality rates are

|  k | qx+k  |
| --- | --- |
|  0 | 0.1  |
|  1 | 0.2  |
|  2 | 0.3  |

iii)  $i = 0.05$

Calculate the variance of the future loss at time  $k = 1$  if  $(x)$  is alive at that time.

SOLUTION: This question is easy, since the future loss has only two possibilities: either death occurs in the second year, and then the present value of the loss is

$$
\frac {7 5 0}{1 . 0 5} - 3 0 0 = 4 1 4. 2 8 5 7
$$

or death occurs after the second year, and then the present value is

$$
\frac {1 0 0 0}{1 . 0 5 ^ {2}} - 3 0 0 \left(1 + \frac {1}{1 . 0 5}\right) = 3 2 1. 3 1 5 2
$$

Hence the loss random variable has a Bernoulli distribution, one that can take only two values. We use the Bernoulli shortcut (Subsection 3.3). The probability of death in the second year is 0.2, so the variance is

$$
(0. 2) (0. 8) (4 1 4. 2 8 5 7 - 3 2 1. 3 1 5 2) ^ {2} = \boxed {1 3 8 2. 9 6}
$$

If a term insurance were used in the previous example instead of an endowment insurance, then there would be a third possibility, survival past the term period, resulting in a negative loss variable since you only collect premiums but don't pay a benefit. Then you'd calculate the variance by calculating the first and second moments of the loss.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 753 -->

EXERCISES FOR LESSON 37
731

? Quiz 37-1 For a fully discrete 4-year endowment insurance of 1000 on $(x)$, you are given:

i)

|  k | k₁qₓ  |
| --- | --- |
|  0 | 0.02  |
|  1 | 0.03  |
|  2 | 0.04  |
|  3 | 0.05  |

ii) $v = 0.95$
iii) The annual premium is determined using the equivalence principle.
iv) ${}_{1}L$ is the net future loss random variable at the end of 1 year.

Calculate $\operatorname{Var}({}_{1}L \mid K_{x} \geq 1)$.

For gross future loss of whole life and endowment insurances, we can use formula (30.5) with the $x$'s replaced with $x + k$'s:

$$
\operatorname{Var}({}_{k}L^{g} \mid T_{x} > k) = \left(^{2}A_{x + k:\overline{n - k}} - (A_{x + k:\overline{n - k}})^{2}\right) \left(b + E + \frac{G - e}{d}\right)^{2} \tag{37.7}
$$

EXAMPLE 37C For a fully discrete whole life insurance on (40) with face amount 1000:

i) Annual gross premiums are 25.
ii) Per premium expenses are $95\%$ of first year premium and $5\%$ of renewal premium.
iii) Other expenses are 20 in the first year and 3 in renewal years, paid at the beginning of each year.
iv) Settlement expenses are 30.
v) Mortality follows the Standard Ultimate Life Table.
vi) $i = 0.05$

Calculate the variance of the gross future loss at the end of 20 years.

SOLUTION: Settlement expenses must be added to the face amount when using formula (37.7), for a total of 1030. Then

$$
\begin{array}{l}
\operatorname{Var}({}_{20}L \mid K_{x} \geq 20) = \left(^{2}A_{60} - A_{60}^{2}\right) \left(1030 + \frac{1.05(25 - e)}{0.05}\right)^{2} \\
e = 3 + 25(0.05) = 4.25 \\
\end{array}
$$

$$
\begin{array}{l}
\operatorname{Var}({}_{20}L \mid K_{x} \geq 20) = (0.10834 - 0.29028^{2}) \left(1030 + \frac{1.05(20.75)}{0.05}\right)^{2} \\
= (0.0240775)(1,465.75^{2}) = \boxed{51,729} \quad \square
\end{array}
$$

# Exercises

37.1. For a fully continuous 3-year endowment insurance on $(x)$, $\mu = 0.05$ and $\delta = 0.15$. Premiums are determined by the equivalence principle.

Let ${}_{2}L$ be the prospective loss on the insurance at time 2.

Calculate $\operatorname{Var}({}_{2}L \mid T_{x} \geq 2)$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 754 -->

37. POLICY VALUES: VARIANCE OF LOSS

37.2. For a special fully discrete 3-year term insurance on $(x)$:

i) $K_{x}$ is the curtate future lifetime random variable.

ii)

|  t | bt | t-1|qx  |
| --- | --- | --- | --- |
|  1 | 1000 | 0.01  |
|  2 | 800 | 0.02  |
|  3 | 600 | 0.03  |

iii) Premiums are determined by the equivalence principle.
iv) $i = 0.06$

Calculate $\operatorname{Var}(1L \mid K_x \geq 1)$

37.3. [150-S87:9] You are given:

i) $v^{2} = 0.75$
ii) $q_{x + t} = 0.2$
iii) $A_{x + t + 1} = 0.5$
iv) ${}^{2}A_{x + t + 1} = 0.3$
v) ${}_{k}L$ is the random variable representing the net future loss at the end of $k$ years for a fully discrete whole life insurance of 1 issued to $(x)$ if the premium is the net premium.

Calculate $\frac{\operatorname{Var}(tL \mid T_x \geq t)}{\operatorname{Var}(t+1L \mid T_x > t + 1)}.$

(A) 0.9

(B) 1.0

(C) 1.1

(D) 1.2

(E) 1.3

37.4. For a fully continuous whole life insurance of 1 on (35):

i) $\mathbf{E}[5L \mid T_{35} > 5] = 0.05$
ii) $\operatorname{Var}(5L \mid T_{35} > 5) = 0.230$
iii) The premium is determined using the equivalence principle.
iv) $\hat{A}_{40} = 0.21$

Determine the net single premium of the insurance.

37.5. [M-F06:27] For a fully discrete 2-year term insurance of 1 on $(x)$:

i) $q_{x} = 0.1, q_{x + 1} = 0.2$
ii) $v = 0.9$
iii) $K_{x}$ is the curtate future lifetime of $(x)$.
iv) ${}_{1}L$ is the prospective loss random variable at time 1 using the premium determined by the equivalence principle.

Calculate $\operatorname{Var}(1L \mid K_x > 0)$

(A) 0.05

(B) 0.07

(C) 0.09

(D) 0.11

(E) 0.13

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 755 -->

EXERCISES FOR LESSON 37
733

37.6. For a fully continuous whole life insurance on (25):

i) Premiums are determined by the equivalence principle.
ii) $\operatorname{Var}(3L \mid T_x > 3) = 0.023$.
iii) $\tilde{A}_{25} = 0.041$.
iv) $\delta = 0.05$.

Calculate the premium for which $\operatorname{Var}(3L \mid T_x > 3) = 0.022$.

Use the following information for questions 37.7 and 37.8:

$kL$ is the prospective-loss-at-time-$k$ random variable for a fully discrete whole life insurance of 1000 issued to $(x)$.

You are given:

i) $A_{x} = 0.125$
ii) $A_{x + n} = 0.400$
iii) ${}^{2}A_{x + n} = 0.200$
iv) $d = 0.05$

37.7. [150-S88:A5(a)] Assume premiums are calculated based on the equivalence principle.

(a) Calculate $\mathbf{E}[nL \mid K_x \geq n]$.
(b) Calculate $\operatorname{Var}(nL \mid K_x \geq n)$.
(c) Calculate the total net premium policy value at time $n$ for 100 policies of this type.

37.8. [150-S88:A5(b)] An insurer has 100 policies of this type at time $n$. Assume the future losses on the 100 policies are independent. Use the approximation that the aggregate loss is normally distributed.

(a) Calculate the aggregate amount the insurer must have at time $n$ so that the probability of meeting its obligations for these policies is 0.95.
(b) The premium can be changed at time $n$. Calculate the level annual premium the insurer must charge beginning at time $n$ on each policy so that, together with the policy value calculated in part (c) of the previous exercise, the probability of meeting its obligations for these policies is 0.95.

37.9. [150-82-94:6] For a fully discrete 3-year endowment insurance of 1000 on $(x)$, you are given:

i) Benefits are payable at the end of the year.
ii) $i = 0.065$
iii) $1000P_{x:\overline{31}} = 298.35$
iv) The insured is alive at the end of two years.

Which of the following are correct?

I. If the insured survives to the end of the third year, the value of $2L$ is 641, rounded to the nearest integer.
II. $\mathbf{E}[2L] = 0$
III. $\operatorname{Var}(2L) = 0$

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 756 -->

37. POLICY VALUES: VARIANCE OF LOSS

Use the following information for questions 37.10 through 37.13:

For a fully discrete whole life insurance of 1 on  $(x)$  with premiums determined by the equivalence principle, you are given:

i)  $i = 0.06$

ii)

|  k | a_{x+k} | A_{x+k} | P_{x+k} | kV | 2A_{x+k}  |
| --- | --- | --- | --- | --- | --- |
|  0 | — | — | — | — | —  |
|  5 | 14.112 | 0.20120 | — | — | —  |
|  10 | 13.267 | 0.24905 | — | — | 0.09476  |
|  15 | — | — | 0.02486 | 0.17149 | —  |
|  20 | 11.145 | — | — | 0.24782 | —  |

iii)  ${}_{k}L$  is the random variable for the net future loss at time  $k$  .

37.10. [150-82-94:42] Calculate  $\bar{u}_x$ .

(A) 13.487

(B) 13.817

(C) 14.147

(D) 14.487

(E) 14.817

37.11. [150-82-94:43] Calculate the premium.

(A) 0.01089

(B) 0.01255

(C) 0.01422

(D) 0.01588

(E) 0.01754

37.12. [150-82-94:44] Calculate the net premium policy value at time 5.

(A) 0.044

(B) 0.048

(C) 0.058

(D) 0.063

(E) 0.065

37.13. [150-82-94:45] Calculate  $\operatorname{Var}({}_{10}L \mid K_x \geq 10)$ .

(A) 0.0390

(B) 0.0431

(C) 0.0457

(D) 0.0465

(E) 0.0473

37.14. [150-F97:29] For a fully continuous whole life insurance of 1 on (25), you are given:

i) Mortality is uniform with  $l_{x} = 115 - x$ .
ii)  $i = 0.05$
iii) Premiums are determined using the equivalence principle.

Calculate  $\operatorname{Var}({}_{25}L \mid T_{25} > 25)$ .

(A) 0.07

(B) 0.08

(C) 0.09

(D) 0.10

(E) 0.11

37.15. For a fully discrete 20-year endowment insurance of 1000 on (50),

i) Gross premiums are determined using the equivalence principle.
ii) Expenses are  $40\%$  of gross premium plus 100 in the first year,  $5\%$  of gross premium plus 5 in renewal years, paid at the beginning of each year.
iii)  $A_{50:25} = 0.525$
iv)  ${}^{2}A_{50:25} = 0.312$
v)  $A_{55:15} = 0.600$
vi)  ${}^{2}A_{55:15} = 0.380$ .
vii)  $i = 0.04$

Calculate the variance of the gross future loss at time 5.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 757 -->

EXERCISES FOR LESSON 37
735

Use the following information for questions 37.16 through 37.19:

For a 5-year endowment insurance of 1 on (35), you are given:
i) The death benefit is payable at the moment of death.
ii) Premiums, payable continuously, are determined using the equivalence principle.
iii) $\mu_{35 + t} = 0.05, t \geq 0$
iv) $\delta = 0.04$
v) ${}_tL$ is the net future loss at time $t$.

37.16. [150-F96:49] Calculate the premium for 1000 units of the endowment insurance.

(A) 151
(B) 173
(C) 198
(D) 208
(E) 226

37.17. [150-F96:50] Calculate $\frac{2}{\Delta_{35:51}}$.

(A) 0.606
(B) 0.638
(C) 0.706
(D) 0.739
(E) 0.839

37.18. [150-F96:51] Calculate $\mathbf{E}[4L \mid T_{35} > 4]$.

(A) 0.76
(B) 0.77
(C) 0.78
(D) 0.79
(E) 0.80

37.19. [150-F96:52] Calculate $\operatorname{Var}(0L)$.

(A) 0.01
(B) 0.04
(C) 0.06
(D) 0.08
(E) 0.12

37.20. [150-S91:A3](6 points) An insurance company has 200 3-year term insurance policies all of which were issued at age x. Each policy is fully discrete with annual premiums and a death benefit of 1000. Of the 200 policies, 100 are at the end of their first policy year and 100 at the end of their second policy year.

You are given:
i) $i = 0.10$
ii) ${}_kL$ is the random variable for the insurer's prospective loss at time $k$ for a single policy.
iii) The losses are independent.
iv) $\operatorname{Var}(2L) = 206,612$
v) The premiums were determined using the equivalence principle.

You are also given:

|  h | q_{x+h} | h+1V  |
| --- | --- | --- |
|  0 | 0.3 | 95.833  |
|  1 | 0.4 | 120.833  |
|  2 | 0.5 | 0.000  |

(a) Calculate the insurer's aggregate net level policy value.
(b) Demonstrate that $\operatorname{Var}(1L) = 255,761$.
(c) Calculate the variance of the insurer's aggregate prospective losses.
(d) Calculate the amount which, on the basis of the normal distribution, will give the insurer a probability of 0.95 of meeting the obligations of these policies.
(e) Redo the calculation in (d) assuming there are 10,000 policies at the end of each policy year, rather than 100.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 758 -->

37. POLICY VALUES: VARIANCE OF LOSS

Use the following information for questions 37.21 through 37.23:

For a portfolio of 1200 insurances, you are given:

i) Each insurance is a fully discrete 5-year term insurance on (50).
ii) Premiums are determined using the equivalence principle.
iii) The composition of the portfolio on January 1, 1997 is as follows:

|  Issue date | Number | Face amount  |
| --- | --- | --- |
|  January 1, 1996 | 300 | 3000  |
|  January 1, 1995 | 300 | 1000  |
|  January 1, 1994 | 400 | 3000  |
|  January 1, 1994 | 200 | 2000  |

iv)  ${}_{k}L$  is the future loss random variable for a 5-year term insurance of 1000 on (50).
v)

|  k | Net premium policy value per 1000 face amount at time k | Var(kL)  |
| --- | --- | --- |
|  1 | 1.04 | 21,330  |
|  2 | 1.64 | 17,715  |
|  3 | 1.73 | 13,096  |

vi) The losses are independent.

37.21. [150-F97:39] Calculate the aggregate net premium policy value on January 1, 1997.

(A) 1842

(B) 2260

(C) 3656

(D) 3988

(E) 4196

37.22. [150-F97:40] Calculate the variance of the future losses for the portfolio on January 1, 1997.

(A) 27,400,000

(B) 43,100,000

(C) 45,500,000

(D) 115,900,000

(E) 120,500,000

37.23. [150-F97:41] Using the normal approximation, calculate the amount as of January 1, 1997 which will give the insurer a probability of 0.99 of meeting the future obligations on this block of business.

(A) 15,300

(B) 19,900

(C) 22,300

(D) 29,700

(E) 31,300

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 759 -->

EXERCISES FOR LESSON 37
737

37.24. For a fully discrete 3-year term insurance for 1000 on $(x)$:

i) Benefits are paid at the end of the year of death.
ii) Mortality rates are:

|  t | q_{x+t−1}  |
| --- | --- |
|  1 | 0.1  |
|  2 | 0.2  |
|  3 | 0.2  |

iii) Expenses are 20% of premium plus 20 in year 1, 5% of premium plus 2 in renewal years, all paid at the beginning of the year.
iv) The premium is 200.
v) $i = 0.06$

Calculate $\operatorname{Var}(_1L \mid K_x \geq 1)$, the variance of the gross future loss at duration 1.

Additional old SOA Exam LTAM questions: S19:17

Multiple choice sample questions: 7.17, 7.22, 7.32

# Solutions

37.1. By formula (37.5), the variance of the loss at time 2 is

$$
\operatorname{Var}(_2L) = \frac{^2 \bar{A}_{x+2:\Pi} - (\bar{A}_{x+2:\Pi})^2}{(1 - \bar{A}_{x:\Pi})^2}
$$

Let's compute $\bar{A}_{x:\Pi}$, $\bar{A}_{x+2:\Pi}$, and $^2\bar{A}_{x+2:\Pi}$.

$$
\bar{A}_{x:\Pi} = \frac{0.05}{0.05 + 0.15} \left(1 - e^{-3(0.05 + 0.15)}\right) + e^{-0.60} = 0.661609
$$

$$
\bar{A}_{x+2:\Pi} = \frac{0.05}{0.05 + 0.15} \left(1 - e^{-(0.05 + 0.15)}\right) + e^{-0.20} = 0.864048
$$

$$
^2\bar{A}_{x+2:\Pi} = \frac{0.05}{0.05 + 0.30} \left(1 - e^{-(0.05 + 0.30)}\right) + e^{-1.05} = 0.746876
$$

Therefore, the variance of the loss at time 2 is

$$
\operatorname{Var}(_2L \mid T_x \geq 2) = \frac{0.746876 - 0.864048^2}{(1 - 0.661609)^2} = \boxed{0.00259}
$$

Because the numerator is small, the final answer varies with rounding, but you get 0.000259 with rounding to 6 digits or more.

37.2. We calculate the premium. Let $A$ be the expected present value of the insurance benefits, $\pi$ the premium.

$$
\begin{array}{l}
A = \frac{(1000)(0.01)}{1.06} + \frac{(800)(0.02)}{1.06^2} + \frac{(600)(0.03)}{1.06^3} \\
= 9.43396 + 14.23994 + 15.11315 = 38.78705
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{x:\Pi} = 1 + \frac{0.99}{1.06} + \frac{0.97}{1.06^2} = 2.79726 \\
\pi = \frac{38.78705}{2.79726} = 13.86609
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 760 -->

37. POLICY VALUES: VARIANCE OF LOSS

There are three possibilities—death at time 2, at time 3, or no death. The conditional probabilities of death,  $t_1q_{x + 1}$ , are 2/99 for  $t = 0$  and 3/99 for  $t = 1$ , with a 94/99 probability of surviving 2 years. The following table calculates the conditional first and second moments of the loss. Note that in this table,  $q_t$  and  $l_t$  are not standard IAN notation.

|  t | qt= t|qx+1 | PV benefit | PV premiums | Loss (lt) | lt×qt | lt2×qt  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  0 | 2/99 | 754.71698 | 13.86609 | 740.85089 | 14.96668 | 11088.082  |
|  1 | 3/99 | 533.99786 | 26.94731 | 507.05055 | 15.36517 | 7790.917  |
|  >1 | 94/99 | 0 | 26.94731 | -26.94731 | -25.58634 | 689.483  |
|  Total |  |  |  |  | 4.74551 | 19568.480  |

So the variance of net future loss at time 1 is  $19,568.48 - 4.74551^2 = \boxed{19,545.96}$ .

37.3. We calculate the ratio of the variances of  $^2 A - A^2$ , since the other factor,  $\left(1 + \frac{p}{d}\right)^2$  doesn't vary by duration.

$$
{ } ^ { 2 } A _ { x + t + 1 } - A _ { x + t + 1 } ^ { 2 } = 0 . 3 - 0 . 5 ^ { 2 } = 0 . 0 5
$$

We use insurance recursion to get  $A_{x + t}$  and  $^2 A_{x + t}$  from  $A_{x + t + 1}$  and  $^2 A_{x + t + 1}$ .

$$
A _ {x + t} = v q _ {x + t} + v p _ {x + t} A _ {x + t + 1} = \sqrt {0 . 7 5} (0. 2 + (0. 8) (0. 5)) = 0. 6 \sqrt {0 . 7 5}
$$

$$
{ } ^ { 2 } A _ { x + t } = v ^ { 2 } q _ { x + t } + v ^ { 2 } p _ { x + t } { } ^ { 2 } A _ { x + t + 1 } = ( 0 . 7 5 ) \big ( 0 . 2 + ( 0 . 8 ) ( 0 . 3 ) \big ) = 0 . 7 5 ( 0 . 4 4 ) = 0 . 3 3
$$

$$
{ } ^ { 2 } A _ { x + t } - A _ { x + t } ^ { 2 } = 0 . 3 3 - 0 . 3 6 ( 0 . 7 5 ) = 0 . 0 6
$$

$$
\frac {0 . 0 6}{0 . 0 5} = \boxed {1. 2} \quad (\mathbf {D})
$$

37.4. We're given

$$
\frac {\tilde {A} _ {4 0} - \tilde {A} _ {3 5}}{1 - \tilde {A} _ {3 5}} = 0. 0 5
$$

$$
\frac {0 . 2 1 - \tilde {A} _ {4 0} ^ {2}}{(1 - \tilde {A} _ {3 5}) ^ {2}} = 0. 2 3 0
$$

From the first equation,

$$
0. 0 5 - 0. 0 5 \tilde {A} _ {3 5} = \tilde {A} _ {4 0} - \tilde {A} _ {3 5}
$$

$$
0. 9 5 \tilde {A} _ {3 5} = \tilde {A} _ {4 0} - 0. 0 5
$$

$$
\tilde {A} _ {4 0} = 0. 9 5 \tilde {A} _ {3 5} + 0. 0 5
$$

Substituting into the second equation,

$$
0. 2 1 - 0. 9 5 ^ {2} \tilde {A} _ {3 5} ^ {2} - 0. 0 9 5 \tilde {A} _ {3 5} - 0. 0 0 2 5 = 0. 2 3 0 (1 - \tilde {A} _ {3 5}) ^ {2}
$$

$$
1. 1 3 2 5 \tilde {A} _ {3 5} ^ {2} - 0. 3 6 5 \tilde {A} _ {3 5} + 0. 0 2 2 5 = 0
$$

$$
\tilde {A} _ {3 5} = \frac {0 . 3 6 5 \pm \sqrt {0 . 0 3 1 3}}{2 (1 . 1 3 2 5)} = 0. 0 8 3, 0. 2 3 9
$$

However, if  $\tilde{A}_{35} = 0.083$ , then

$$
\tilde {A} _ {4 0} = 0. 9 5 \tilde {A} _ {3 5} + 0. 0 5 = 0. 1 2 9 <   0. 2 1 = ^ {2} \tilde {A} _ {4 0}
$$

which is impossible. So  $\tilde{A}_{35} = \boxed{0.239}$ .

37.5. There is no need to calculate the premium. Either a death occurs in year 2 or it doesn't, so we have a Bernoulli variable with value 0.9 probability 0.2 and 0 otherwise, and the variance is  $0.9^{2}(0.2)(0.8) = \boxed{0.1296}$ . (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 761 -->

EXERCISE SOLUTIONS FOR LESSON 37
739

37.6. The formula for the $\operatorname{Var}(3L)$ is

$$
\operatorname{Var}(3L) = \left(^2 \tilde{A}_{28} - \tilde{A}_{28}^2\right) \left(1 + \frac{P}{\delta}\right)^2
$$

The only thing that changes is $P$. We must make the second factor 22/23 of what it is now. Let's calculate what it is now.

$$
\frac{P}{\delta} = \frac{\tilde{A}_{25}}{1 - \tilde{A}_{25}} = \frac{0.041}{0.959}
$$

$$
\left(1 + \frac{P}{\delta}\right)^2 = \left(\frac{1}{0.959}\right)^2 = 1.08733
$$

Setting it equal to $\frac{22}{23}(1.08733) = 1.04006$ yields

$$
1 + \frac{P}{\delta} = \sqrt{1.04006} = 1.01983
$$

$$
P = (0.05)(1.01983 - 1) = \boxed{0.0009916}
$$

37.7. (a) is $1000\,nV$, which by the insurance-ratio formula is

$$
1000 \left(\frac{0.400 - 0.125}{1 - 0.125}\right) = \boxed{314.286}
$$

(b) is calculated based on formula (37.4) as follows:

$$
\operatorname{Var}(nL) = (1000^2) \left(\frac{0.200 - 0.400^2}{(1 - 0.125)^2}\right) = \boxed{52244.9}
$$

(c) is 100 times (a), or $\boxed{31,428.6}$.

37.8. (a) is calculated as $31,428.6 + 1.645\sqrt{52,244.9(100)} = \boxed{35,188.57}$.

(b) We calculate $\mathbf{E}[nL \mid K_x \geq n]$ and $\operatorname{Var}(nL \mid K_x \geq n)$ in terms of the premium.

$$
\mathbf{E}[nL \mid K_x \geq n] = A_{x+n} - P \bar{a}_{x+n}
$$

$$
\bar{a}_{x+n} = \frac{1 - 0.400}{0.05} = 12
$$

$$
\mathbf{E}[nL \mid K_x \geq n] = 0.400 - 12P
$$

$$
\begin{aligned}
\operatorname{Var}(nL \mid K_x \geq n) &amp;= (0.200 - 0.400^2) \left(1 + \frac{P}{0.05}\right)^2 \\
&amp;= 0.04(1 + 20P)^2
\end{aligned}
$$

For 100 policies of 1000, we need that the expectation plus 1.645 times the standard deviation is equal to the policy value.

$$
\begin{aligned}
(40,000 - 1,200,000P) + (1.645)(0.2)(10,000)(1 + 20P) &amp;= 31,428.6 \\
1,134,200P &amp;= 11,861.4 \\
P &amp;= \frac{11861.4}{1,134,200} = 0.0104580
\end{aligned}
$$

$1000P$ is $\boxed{10.46}$.

37.9. If the insured survives, the loss is $1000/1.065 - 298.35 = 640.62$, so I is correct.

II is incorrect, since the loss is 640.62 whether the insured survives or not, making that the expected value. Also, III is correct since the loss will always be 640.62. (B)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 762 -->

37. POLICY VALUES: VARIANCE OF LOSS

37.10. By the annuity-ratio formula for net premium policy values applied for $k = 20$,

$$
1 - 0.24782 = \frac{11.145}{\bar{a}_x}
$$

$$
\bar{a}_x = \frac{11.145}{0.75218} = \boxed{14.81693} \tag{E}
$$

37.11. From the previous exercise, $P = \frac{1}{\bar{a}_x} - \frac{0.06}{1.06} = \boxed{0.010887}$. (A)

37.12. We use the prospective formula and the solution to the previous exercise.

$$
{}_{5}V = A_{x+5} - P_x \bar{a}_{x+5} = 0.20120 - 0.010887(14.112) = \boxed{0.047563} \tag{B}
$$

37.13.

$$
\operatorname{Var}(_{10}L \mid K_x \geq 10) = (0.09476 - 0.24905^2) \left(1 + \frac{(0.010887)(1.06)}{0.06}\right)^2 = \boxed{0.046536} \tag{D}
$$

37.14. The formula is

$$
\operatorname{Var}(_{25}L \mid T_{25} > 25) = \frac{^2\bar{A}_{50} - \bar{A}_{50}^2}{(1 - \bar{A}_{25})^2}
$$

We calculate the needed items.

$$
\delta = \ln 1.05 = 0.048790
$$

$$
\bar{A}_{25} = \frac{\bar{a}_{\overline{50}} \pm 0.05}{90} = \frac{1 - (1/1.05^{90})}{90\delta} = 0.224912
$$

$$
\bar{A}_{50} = \frac{\bar{a}_{\overline{65}} \pm 0.05}{65} = \frac{1 - (1/1.05^{65})}{65\delta} = 0.302095
$$

$$
^2\bar{A}_{50} = \frac{\bar{a}_{\overline{65}} \pm 0.10}{65} = \frac{1 - (1/1.05^{130})}{130\delta} = 0.157384
$$

$$
\begin{array}{l}
\operatorname{Var}(_{25}L \mid T_{25} > 25) = \frac{0.157384 - 0.302095^2}{(1 - 0.224912)^2} \\
= \frac{0.066122}{0.600761} = \boxed{0.110064} \tag{E}
\end{array}
$$

37.15. The gross premium is

$$
\bar{a}_{50: \overline{50}} = \frac{1 - 0.525}{0.04 / 1.04} = 12.35
$$

$$
P = \frac{1000(0.525) + 5(12.35) + 95}{0.95(12.35) - 0.35} = 59.8946
$$

The variance of the gross future loss at time 5 is

$$
E = 0.05(59.8946) + 5 = 7.9947
$$

$$
\operatorname{Var}(_{5}L \mid K_{50} \geq 5) = (0.380 - 0.600^2) \left(1000 + \frac{59.8946 - 7.9947}{0.04 / 1.04}\right)^2 = \boxed{110,393}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 763 -->

EXERCISE SOLUTIONS FOR LESSON 37
741

37.16.
$$
\begin{array}{l}
\bar{A}_{35:51} = \frac{0.05}{0.05 + 0.04} (1 - e^{-0.09(5)}) + e^{-0.09(5)} \\
= \frac{5(1 - 0.637628)}{9} + 0.637628 \\
= 0.201318 + 0.637628 = 0.838946 \\
\end{array}
$$

$$
\begin{array}{l}
P = \frac{1000 \delta \bar{A}_{35:51}}{1 - \bar{A}_{35:51}} \\
= \frac{40(0.838946)}{1 - 0.838946} = \boxed{208.3637} \tag{D}
\end{array}
$$

37.17.
$$
\begin{array}{l}
^2 \bar{A}_{35:51} = \frac{0.05}{0.05 + 2(0.04)} \left(1 - e^{-0.13(5)}\right) + e^{-0.13(5)} \\
= \frac{5(1 - 0.522046)}{13} + 0.522046 = \boxed{0.70587} \tag{C}
\end{array}
$$

37.18. This is the net premium policy value at time 4. We already computed $\bar{A}_{35:51}$ in exercise 37.16, so we'll use the insurance-ratio formula.

$$
\bar{A}_{39:11} = \frac{5}{9} (1 - e^{-0.09}) + e^{-0.09} = \frac{5}{9} (1 - 0.913931) + 0.913931 = 0.961747
$$

$$
\mathbf{E}[4L \mid T_{35} > 4] = \frac{0.961747 - 0.838946}{1 - 0.838946} = \boxed{0.76248} \tag{A}
$$

37.19. We computed $\bar{A}_{35:51} = 0.70587$ in exercise 37.17 and $\bar{A}_{35:51} = 0.838946$ in exercise 37.16.

$$
\begin{array}{l}
\operatorname{Var}(0L) = \frac{^2 \bar{A}_{35:51} - \bar{A}_{35:51}^2}{(1 - A_{35:51})^2} \\
= \frac{0.70587 - 0.838946^2}{(1 - 0.838946)^2} = \boxed{0.078809} \tag{D}
\end{array}
$$

37.20.

(a) Using the table, the policy value is $100_1V + 100_2V = 100(95.833) + 100(120.833) = \boxed{21,666.6}$.
(b) The question was intended to be done by Hattendorf's Theorem, which is not on the current syllabus. But it is educational to do it from first principles. To do that, we need to back out the premium. Using policy value recursion from time 0 to time 1,

$$
\begin{array}{l}
P(1 + i) = q_x(1000) + (1 - q_x)_1V \\
1.1P = 0.3(1000) + 0.7(95.833) \\
P = \frac{367.0831}{1.1} = 333.7119
\end{array}
$$

At time 1, there are 3 possible future outcomes: death in second year, death in third year, or later death. The future losses in these three cases are, respectively

$$
\begin{array}{l}
- 333.7119 + \frac{1000}{1.1} = 575.379 \\
- 333.7119 \left(1 + \frac{1}{1.1}\right) + \frac{1000}{1.1^2} = 189.360 \\
- 333.7119 \left(1 + \frac{1}{1.1}\right) = -637.086
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 764 -->

37. POLICY VALUES: VARIANCE OF LOSS

The probabilities of the 3 outcomes are  $0.4, 0.6(0.5) = 0.3$ , and  $(0.6)(0.5) = 0.3$  respectively. The expected value of the future loss is  $1V$  which is given as 120.833, although you may want to verify this by calculating it explicitly. The second moment is

$$
0. 4 (5 7 5. 3 7 9 ^ {2}) + 0. 3 (1 8 9. 3 6 0 ^ {2}) + 0. 3 (- 6 3 7. 0 8 6) ^ {2} = 2 6 4, 9 4 5. 2 6
$$

So the variance of future loss at time 1 is  $264,945.26 - 95.833^2 = 255,761$ .

(c)  $100(206,612) + 100(255,761) = \boxed{46,237,300}$
(d) The aggregate net level policy value from part (a) is the mean and the amount calculated in part (c) is the variance.

$$
2 1, 6 6 6. 6 + 1. 6 4 5 \sqrt {4 6 , 2 3 7 , 3 0 0} = \boxed {3 2, 8 5 2. 2 7}
$$

(e)

$$
2, 1 6 6, 6 6 0 + 1. 6 4 5 \sqrt {4 , 6 2 3 , 7 3 0 , 0 0 0} = \boxed {2, 2 7 8, 5 1 6. 7 0}
$$

37.21. Add up the policy values for the four groups:

$$
3 0 0 (3) (1. 0 4) + 3 0 0 (1) (1. 6 4) + 4 0 0 (3) (1. 7 3) + 2 0 0 (2) (1. 7 3) = \boxed {4 1 9 6} \quad (\mathbf {E})
$$

37.22. Since the losses are independent, we can just add up the variances for each group. The sums insured must be squared, since  $\operatorname{Var}(kX) = k^2\operatorname{Var}(X)$ .

$$
3 0 0 \left(3 ^ {2}\right) (2 1, 3 3 0) + 3 0 0 \left(1 ^ {2}\right) (1 7, 7 1 5) + 4 0 0 \left(3 ^ {2}\right) (1 3, 0 9 6) + 2 0 0 \left(2 ^ {2}\right) (1 3, 0 9 6) = \boxed {1 2 0, 5 2 7, 9 0 0} \tag {E}
$$

37.23. The  $99^{\text{th}}$  percentile of the standard normal distribution is 2.326. Therefore, the insurer would need

$$
4 1 9 6 + 2. 3 2 6 \sqrt {1 2 0 , 5 2 7 , 9 0 0} = \boxed {2 9, 7 3 2} \quad (\mathbf {D})
$$

37.24. Premium minus expenses in years after the first is  $200 - 0.05(200) - 2 = 188$ . The possibilities are:

|  Year of death | Probability | PV of loss  |
| --- | --- | --- |
|  2 | 0.20 | 1000/1.06 - 188 = 755.3962  |
|  3 | 0.16 | 1000/1.062 - 188 (1 + 1/1.06) = 524.6380  |
|  Later | 0.64 | -188 (1 + 1/1.06) = -365.3585  |

Then

$$
\mathbf {E} [ _ {1} L ^ {g} ] = 0. 2 (7 5 5. 3 9 6 2) + 0. 1 6 (5 2 4. 6 3 8 0) + 0. 6 4 (- 3 6 5. 3 5 8 5) = 1. 1 9 1 8 8
$$

$$
\mathbf {E} \left[ \left(1 L ^ {g}\right) ^ {2} \right] = 0. 2 (7 5 5. 3 9 6 2 ^ {2}) + 0. 1 6 (5 2 4. 6 3 8 0 ^ {2}) + 0. 6 4 (- 3 6 5. 3 5 8 5 ^ {2}) = 2 4 3, 5 9 5. 5
$$

$$
\operatorname {V a r} \left(1 L ^ {g}\right) = 2 4 3, 5 9 5. 5 - 1. 1 9 1 8 8 ^ {2} = \boxed {2 4 3, 5 9 4. 0}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 765 -->

QUIZ SOLUTIONS FOR LEAKAGE
748

# Quiz Solutions

37.1. We'll use formula (1) to calculate the variance of the future loss. At time 1, the conditional probabilities of death are the given $\mu_{\mathrm{g}}$ divided by $p_{\mathrm{a}} = 0.98$. We'll use regression for $A_{1,\mu_{\mathrm{g}}}$ after calculating $A_{\mu_{\mathrm{g}}}$.

$$
A_{\mu_{\mathrm{g}}} = 0.95(0.02) + 0.95^{2}(0.01) + 0.95^{3}(0.01) + 0.95^{4}(0.01) = 0.821571
$$

$$
A_{\mu_{\mathrm{g}}} = \pi(q_{\mu} + p_{\mu} A_{1,\mu_{\mathrm{g}}})
$$

$$
0.821571 = 0.95(0.02 + 0.98 A_{1,\mu_{\mathrm{g}}})
$$

$$
A_{1,\mu_{\mathrm{g}}} = \frac{0.821571 / 0.98 - 0.02}{0.98} = 0.862057
$$

$$
A_{1,\mu_{\mathrm{g}}} = \frac{0.85^{2}(0.01) + 0.85^{3}(0.01) + 0.95^{4}(0.01)}{0.98} = 0.743458
$$

$$
\operatorname{Var}(x, L) | K_{\mu} \geq 11 = \frac{0.743458 - 0.862057^{2}}{(1 - 0.821571)^{2}} = 0.010173
$$

The variance for a face amount of 1000 is $9000^{2}(0.010173) = 18.373$.

We can also read out this question directly. First calculate the premium.

$$
P = \frac{dA_{\mu_{\mathrm{g}}}}{1 - A_{\mu_{\mathrm{g}}}} = \frac{0.85(0.821571)}{1 - 0.821571} = 0.230223
$$

|  Survival time | Probability | Loss | Loss squared  |
| --- | --- | --- | --- |
|  1 | 3/98 | 0.85(1000) - 250.223 = 719.777 | 318.077  |
|  2 | 4/98 | 0.85(1000) - 250.223(1.98) = 453.565 | 205.723  |
|  3 | 91/98 | 0.85(1000) - 250.223(1.98) + 0.85(1) = 200.668 | 80.266  |

$$
\begin{array}{l}
E(x, L) = \frac{3(719.777) + 4(453.565) + 91(200.668)}{98} = 228.978 \\
E(x, L^{2}) = \frac{3(318.079) + 4(285.721) + 91(40.268)}{98} = 61.649 \\
\operatorname{Var}(x, L) = 66.649 - 226.978^{2} = 18.373
\end{array}
$$

![img-0.jpeg](_assets/Lesson 37 - Policy Values - Variance of Loss/p765-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© 2017 John Henry, Inc. All rights reserved.



<!-- page 766 -->

^{}[]
