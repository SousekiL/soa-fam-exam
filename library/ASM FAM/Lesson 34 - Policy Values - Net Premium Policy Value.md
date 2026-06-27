<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 34 Policy Values: Net Premium Policy Value -->



<!-- page 697 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 34

# Policy Values: Net Premium Policy Value

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 7.2.1–7.2.2, 7.3 (introduction only)

A life insurance contract may be funded by level premiums, but the cost of mortality usually increases as the insured ages. As a result, the insured overpays in the earlier years and underpays in the later years. The company must save the overpayments of the early years in order to pay the benefits of the later years. To put it a different way, if it is now $k$ years since an insurance contract was sold to $(x)$, the expected present value of the future premiums is usually less than the expected present value of the future benefits. The deficit must be made up with funds currently at hand. Such funds are a liability to the insurance company. The insurance company cannot regard these funds as its own, and cannot distribute them to its shareholders.

Another way to put it is from the perspective of the insured. If an insured bought a life insurance policy several years ago, the expected future benefit is probably worth more than the expected future premiums to be paid. The policy has a monetary value to the insured.

To measure the value, we generalize our definition of the future loss random variable. We define the future loss at time $t$, $tL$ as the random variable representing the present value of the company's future loss at time $t$; in other words, the excess of the present value of the benefits, and possible expenses, it will pay after time $t$ over the present value of the premiums it will receive. The equivalence principle is not assumed; the actual premium is used. The expected value of $tL$ will usually be positive because mortality increases as the duration of the policy increases.

The notation for loss is not standard. Actuarial Mathematics for Life Contingent Risks puts the subscript after the $L$: $L_{t}$. But the SOA in their questions sometimes puts the subscript before the $L$: $tL$. On the exam, the symbol will always be defined.

EXAMPLE 34A For a fully discrete whole life policy on (45) with face amount 1000:

i) Net premiums are calculated using the equivalence principle.
ii) Mortality is uniformly distributed with $\omega = 120$
iii) $i = 0.05$

1. Calculate ${}_{10}L$ if the policyholder dies at age 85.1.
2. Calculate $\mathbf{E}[{}_{10}L\mid T_{45} > 10].$

SOLUTION: 1. We need to calculate the net premium. We'll calculate it from the insurance formula, equation (26.2).

$$
\begin{array}{l}
A_{45} = \frac{1 - 1/1.05^{75}}{0.05(75)} = 0.259800 \\
P = \frac{1000(0.259800)(0.05)}{(1 - 0.259800)(1.05)} = 16.714 \\
\end{array}
$$

Death occurs at time 40.1, so the present value of future loss at time 10 is

$$
\frac{1000}{1.05^{31}} - 16.714 \bar{a}_{\overline{311}} = 220.36 - (16.714) \left( \frac{1 - 1/1.05^{31}}{0.05/1.05} \right) = 220.36 - (16.714)(16.37245) = \boxed{-53.28}
$$

1On older exams, the condition $T_{45} > 10$ was explicitly written in the expected value symbol. However, the current textbook and more recent exams simply write $\mathbf{E}[{}_{10}L]$ without indicating a condition. The condition is already incorporated in the definition of "prospective loss at time $t$".



<!-- page 698 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

2. At time 10, the expected value of future benefits is

$$
1000A_{55} = 1000\left(\frac{1 - 1/1.05^{65}}{0.05(65)}\right) = 294.79
$$

The expected value of future premiums at time 10 is

$$
\bar{a}_{55} = \frac{1 - 0.29479}{0.05/1.05} = 14.8095
$$

$$
P\bar{a}_{55} = (16.714)(14.8095) = 247.52
$$

Therefore, $\mathbf{E}[{}_{10}L \mid T_{45} > 10] = 294.79 - 247.52 = \boxed{47.27}$.

In this lesson, we'll study net future loss at times past issue.

The net premium policy value, is $\mathbf{E}[{}_{1}L \mid T_{x} > t]$, where the net premium is calculated based on the equivalence principle and using the same mortality and interest assumptions as are used in calculating the expected value of future loss. It is denoted by ${}_{t}V$, or sometimes ${}_{t}V^{tt}$ if it is necessary to distinguish this reserve from a gross premium reserve (to be defined later). Most actuaries use the term "reserve" to refer to the expected loss. But in this course, we will use the term reserve only to refer to the amount of capital a company sets aside to cover future losses. (Actuaries use the term "reserve" in this sense as well.) Thus the reserve may be greater than or less than the policy value.

For a policy with discrete premiums or payments, there is some ambiguity concerning ${}_{t}V$ if $t$ is the time of payment of a premium or benefit. The convention is to regard all death benefit payments at time $t$ to have occurred in the past, and all premium payments as occurring in the future. Annuity payments are tied to the year they logically belong to; an annuity-immediate pays at the end of the previous year, so it is not part of the future loss, whereas an annuity-due pays at the beginning of the next year, so it is part of the future loss. An endowment payment at time $t$ is considered to occur in the future so it is part of the future loss.

The initial net premium policy value for year $k$ is the net premium policy value at the end of year $k - 1$ plus the premium payable at time $k - 1$. For example, the initial net premium policy value for year 1 is the net premium paid at policy inception.

Our first few examples deal with fully continuous insurances.

**EXAMPLE 34B** For a fully continuous whole life insurance of 1, the force of mortality is constant and equal to $\mu$. The force of interest is $\delta$.

Calculate the net premium policy value at time $t$ for the policy.

**SOLUTION**: In previous lessons, we've shown that $\tilde{A}_{x + t} = \mu / (\mu + \delta)$ and $\tilde{a}_{x + t} = 1 / (\mu + \delta)$ for all $t$. Also, the net premium is $\mu$. Therefore, the policy value at time $t$ is

$$
{}_{t}V = \frac{\mu}{\mu + \delta} - \mu\left(\frac{1}{\mu + \delta}\right) = \boxed{0}
$$

Under exponential assumptions, prospective mortality doesn't change, so continuous whole life and term insurances with continuous premium have a policy value of 0.

**EXAMPLE 34C** For a fully continuous 20-year endowment insurance of 1 on $(x)$:

i) The force of mortality is 0.02.
ii) $\delta = 0.06$
iii) The premium is determined by the equivalence principle.

Calculate the net premium policy value at time 10, ${}_{10}V$.

**SOLUTION**: The net premium policy value is

$$
{}_{10}V = \tilde{A}_{x + 10:\overline{101}} - P\tilde{a}_{x + 10:\overline{101}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 699 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

We proceed to calculate the EPV of the endowment insurances, and the net premium.

$$
\begin{array}{l}
\hat{A}_{x+10:\overline{101}} = \frac{0.02}{0.02 + 0.06} \left(1 - e^{-10(0.02 + 0.06)}\right) + e^{-10(0.02 + 0.06)} \\
= 0.137668 + 0.449329 = 0.586997
\end{array}
$$

$$
\begin{array}{l}
\hat{A}_{x:\overline{501}} = \frac{1}{4} \left(1 - e^{-20(0.08)}\right) + e^{-20(0.08)} \\
= 0.199526 + 0.201897 = 0.401422
\end{array}
$$

$$
P = \frac{\delta \hat{A}_{x:\overline{501}}}{1 - \hat{A}_{x:\overline{501}}} = 0.0402376
$$

$$
\begin{array}{l}
\hat{a}_{x+10:\overline{101}} = \frac{1 - \hat{A}_{x+10:\overline{101}}}{\delta} = 6.883388 \\
_{10}V = 0.586997 - 0.0402376(6.883388) = \boxed{0.310026}
\end{array}
$$

![img-0.jpeg](_assets/Lesson 34 - Policy Values - Net Premium Policy Value/p699-i0-img-0.jpeg)

![img-1.jpeg](_assets/Lesson 34 - Policy Values - Net Premium Policy Value/p699-i1-img-1.jpeg)

For an insurance with discrete premiums, the net premium policy value increases by the amount of the net premium when a premium is paid. Right before the premium is paid, the future loss includes a subtractive term for the premium that is about to be paid, but right after the premium is paid the future loss does not have that subtractive term. Thus the net premium policy value at the end of the $n^{\text{th}}$ year (before a premium is paid) is not the same as the net premium policy value at the beginning of the $n + 1^{\text{st}}$ year (right after a premium is paid).

EXAMPLE 34D For a fully discrete whole life policy on (40),

i) The face amount is 1000.
ii) $A_{50} = 0.357$
iii) $\tilde{a}_{50} = 16.718$
iv) The net premium is 16.

Calculate the net premium policy value right before $(_{10}V)$ and right after $(_{10^{+}}V)$ the $11^{\mathrm{th}}$ premium is paid.

SOLUTION: Before the premium is paid,

$$
_{10}V = 1000A_{50} - P\tilde{a}_{50} = 357 - 16(16.718) = \boxed{89.512}
$$

After the premium is paid,

$$
_{10^{+}}V = 1000A_{50} - Pa_{50} = 357 - 16(15.718) = \boxed{105.512}
$$

For fully discrete insurances, if $q_{x}$ is constant for all integral $x$, then the net premium policy value for whole life and term insurances is 0 at all integral durations.

The next example illustrates calculating policy values using the Standard Ultimate Life Table.

EXAMPLE 34E For a fully discrete whole life insurance of 1000 on (40) with premiums payable for at most 20 years, you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) The premium is determined by the equivalence principle.

1. Calculate ${}_{20}V$, the net premium policy value at time 20.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 700 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

2. Calculate $_{15}V$, the net premium policy value at time 15.
3. Calculate $_{15'}V$, the net premium policy value at time 15 after the $16^{\text{th}}$ premium is paid.

SOLUTION: 1. At the $20^{\text{th}}$ duration, the policy is fully paid up, so the present value of future premiums is 0. Therefore, the net premium policy value is the expected present value of future benefits, or $1000A_{60} = 290.28$.

2. At the $15^{\text{th}}$ duration, the present value of future benefits is $1000A_{55}$. There are 5 more premiums to pay; the net premium policy value is calculated right before the annual premium payment. We must calculate $\tilde{a}_{55:51}$.

$$
\begin{array}{l}
\tilde{a}_{55:51} = \tilde{a}_{55} - {}_{5}E_{55} \tilde{a}_{60} \\
= 16.0599 - (0.77382)(14.9041) = 4.5268
\end{array}
$$

We must also calculate the net premium.

$$
P = \frac{1000A_{40}}{\tilde{a}_{40:51}} = \frac{121.06}{12.9935} = 9.31697
$$

Now we can calculate the policy value.

$$
\begin{array}{l}
{}_{15}V = 1000A_{55} - P \tilde{a}_{55:51} \\
= 235.24 - 9.31697(4.5268) = 193.06
\end{array}
$$

3. Adding the net premium to the answer to the previous question, we get $193.06 + 9.32 = 202.38$.

![img-2.jpeg](_assets/Lesson 34 - Policy Values - Net Premium Policy Value/p700-i0-img-2.jpeg)

Quiz 34-2 For a semicontinuous 10-year deferred whole life insurance of 1000 on (20):

i) Mortality is uniformly distributed with $\omega = 100$
ii) $i = 0.05$
iii) Premiums are payable in all years.

Calculate the net premium policy value at time 20.

A typical exam question may have an insurance with varying premiums or benefits.

EXAMPLE 34F A special fully discrete whole life insurance on (45) provides a benefit of 1000 for death in the first 20 years, 2000 for death thereafter, payable at the end of the year of death. Annual premiums are $P$ during the first 20 years and $2P$ thereafter, and are determined using the equivalence principle.

You are given:

i) $A_{45} = 0.3$
ii) $A_{45:51} = 0.05$
iii) $A_{45:51} = 0.5$
iv) $i = 0.04$
v) $kL$ is the net future loss at time $k$.

Calculate $\mathbf{E}[_{20}L\mid K_{45}\geq 20]$ for this insurance.

SOLUTION: Let's calculate the net premium. Since we are given the EPV of 20-year term insurance and not 20-year deferred insurance, the EPV of the benefits is best expressed as 2000 of whole life insurance minus 1000 of 20-year term insurance. The equivalence principle then results in the following equation:

$$
\begin{array}{l}
2000A_{45} - 1000A_{45:51} = P \tilde{a}_{45:51} + (2P)(\tilde{a}_{45} - \tilde{a}_{45:51}) \\
2000(0.3) - 1000(0.05) = P \tilde{a}_{45:51} + (2P)(\tilde{a}_{45} - \tilde{a}_{45:51}) \\
550 = P \tilde{a}_{45:51} + (2P)(\tilde{a}_{45} - \tilde{a}_{45:51})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 701 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

![img-3.jpeg](_assets/Lesson 34 - Policy Values - Net Premium Policy Value/p701-i0-img-3.jpeg)
Figure 34.1: Policy values for whole life

Let's evaluate the EPV's of the needed annuities.

$$
\begin{array}{l} \bar {a} _ {4 5} = \frac {1 - A _ {4 5}}{d} = \frac {(1 - 0 . 3) (1 . 0 4)}{0 . 0 4} = 1 8. 2 \\ \bar {a} _ {4 5 \cdot \overline {{2 0 1}}} = \frac {1 - A _ {4 5 \cdot \overline {{2 0 1}}}}{d} \\ = \frac {(1 - 0 . 0 5 - 0 . 5) (1 . 0 4)}{0 . 0 4} = 1 1. 7 \\ 5 5 0 = P (1 1. 7) + 2 P (1 8. 2 - 1 1. 7) = 2 4. 7 P \\ P = 2 2. 2 6 7 2 0 6 5 \\ \end{array}
$$

Now let's calculate  $A_{65}$  and  $\bar{a}_{65}$

$$
\begin{array}{l} A _ {4 5} = A _ {4 5 \cdot \overline {{2 0 1}}} ^ {1} + A _ {4 5 \cdot \overline {{2 0 1}}} A _ {6 5} \\ 0. 3 = 0. 0 5 + 0. 5 A _ {6 5} \\ A _ {6 5} = 0. 5 \\ \bar {a} _ {6 5} = \frac {1 - A _ {6 5}}{d} = \frac {1 - 0 . 5}{0 . 0 4 / 1 . 0 4} = 1 3 \\ 2 0 V = 2 0 0 0 A _ {6 5} - 2 P \bar {a} _ {6 5} \\ = 2 0 0 0 (0. 5) - 2 (2 2. 2 6 7 2 0 6 5) (1 3) = \boxed {4 2 1. 0 5 2 6} \\ \end{array}
$$

To conclude the lesson, here are graphs (similar to the ones in Actuarial Mathematics for Life Contingent Risks) showing typical patterns for net premium policy values. Figure 34.1 shows the pattern for whole life: gradually increasing. Figure 34.2 shows the pattern for term: a humpback pattern which comes down to 0 at the end. Both figures assume continuous premiums.

# International Actuarial Policy Values Notation

International Actuarial Notation defines a complete system of notation for net premium policy values on traditional insurances. This notation is not on the syllabus, so you may skip this section. However, if you wish to read old unrewritten exam questions (such as old CAS exam questions), it will be helpful to know this notation.

Whenever  $V$  has more than just a presubscript, it is the net premium for a policy value on an insurance policy of 1. The presubscript indicates the time at which the policy value is calculated.

For a fully discrete insurance, the postsubscript is the same as the postsubscript of the underlying insurance policy. If the payment period is not the same as the benefit period, the payment period is put in the presuperscript.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 702 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

![img-4.jpeg](_assets/Lesson 34 - Policy Values - Net Premium Policy Value/p702-i0-img-4.jpeg)
Figure 34.2: Policy values for term

Thus $\frac{10}{5} V_{20}$ is the net premium policy value for a fully discrete 10-pay whole life insurance on (20) at the end of year 5.

For continuous insurances or deferred insurances, a parenthesized $A$ indicating the insurance type is used. Thus $\frac{10}{5} V(\bar{A}_{50:2\overline{1}\overline{1}})$ is the net premium policy value for a semicontinuous 20-year endowment insurance at the end of year 10. If the premium is continuous, a bar is placed on the $V$.

For annuities, a parenthesized $a$ indicating the annuity type is used. For example, $\frac{10}{5} V(\bar{a}_{30:2\overline{1}\overline{1}})$ is the net premium policy value at time 10 for a 20-year temporary life annuity on 30.

# Exercises

34.1. For a 2-year fully discrete endowment insurance with a pure endowment of 3000 on $(x)$, level premiums are determined using the equivalence principle. You are given:

i)

|  Year (t) | Death Benefits (bt) | q_{x+t-1}  |
| --- | --- | --- |
|  1 | 1000 | 0.1  |
|  2 | 2000 | 0.1  |

ii) $i = 0.06$

Calculate the net premium policy value at time 1 before the second premium is paid.

34.2. For an annual premium 10-pay 30-year term life insurance contract of 1 on (35), you are given:

i) Benefits are payable at the end of the year of death.
ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$

Calculate the net premium policy value at time 10.

34.3. A fully discrete insurance on (45) pays a death benefit of 1000 if death occurs in the first 20 years, 2000 if death occurs thereafter. Benefits are paid at the end of the year of death. The annual net premium is $1000P_{45}$ after 20 years, and higher in the first 20 years. You are given:

i) $A_{45} = 0.14$
ii) $A_{65} = 0.24$

Calculate the net premium policy value at time 20, before the $21^{\mathrm{st}}$ premium is paid.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 703 -->

EXERCISES FOR LESSON 34
681

34.4. For an annual premium 20-year deferred life annuity—due of 1 per year on (40), annual premiums are payable at the beginning of the first 10 years. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate the net premium policy value at time 10 for this annuity.

34.5. [M-F06:3] For a fully discrete whole life insurance of 1000 on (50), you are given:

i) $1000P_{50} = 25$
ii) $1000A_{61} = 440$
iii) $1000q_{60} = 20$
iv) $i = 0.06$

Calculate the net premium policy value at the end of year 10.

(A) 170
(B) 172
(C) 174
(D) 176
(E) 178

34.6. [M-S05:29] For a fully discrete 3-year endowment insurance of 1000 on $(x)$:

i) $i = 0.05$
ii) $p_x = p_{x+1} = 0.7$

Calculate the net premium policy value at the end of year 2.

(A) 526
(B) 632
(C) 739
(D) 845
(E) 952

34.7. [M-F06:34] For a special fully discrete 20-year endowment insurance on (40):

i) The death benefit is 1000 for the first 10 years and 2000 thereafter. The pure endowment benefit is 2000.
ii) The annual net premium is 40 for each of the first 10 years and 100 for each year thereafter.
iii) $q_{40+k} = 0.001k + 0.001, k = 8, 9, \ldots, 13$
iv) $i = 0.05$
v) $\bar{a}_{51:91} = 7.1$

Calculate the net premium policy value at the end of year 10.

(A) 490
(B) 500
(C) 530
(D) 550
(E) 560

34.8. For a fully discrete 5-year deferred 10-year term insurance of 1 on $(x)$, premiums are payable for 15 years and are determined based on the equivalence principle. You are given:

i) $q_{x+k} = 0.1$ for $k = 0, 1, \ldots, 15$.
ii) $i = 0$.
iii) $K_x$ is the future lifetime random variable.
iv) ${}_tL$ is the random variable for the present value at time $t$ of net future losses.

Calculate $\mathbf{E}[{}_{10}L\mid K_x\geq 10]$.

34.9. [150-S90:3] For a fully discrete $n$-year endowment insurance:

i) $A_{x:81} = 0.20$
ii) $d = 0.08$

Calculate the net premium policy value at time $n - 1$.

(A) 0.90
(B) 0.92
(C) 0.94
(D) 0.96
(E) 0.98

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 704 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

34.10. [150-81-94:44] For a deferred temporary life annuity on (57), you are given:

i)  $\mu = 0.04$
ii)  $\delta = 0.06$
iii) The premiums are payable continuously for the first two years at the rate of  $P$ .
iv) Annuity benefits are paid at the beginning of the year.
v) The following annuity payment schedule:

|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 and later  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Annuity benefit | 0 | 0 | 0 | 10 | 8 | 6 | 4 | 2 | 0  |

Calculate the net premium policy value at the end of year 3.

(A) 23.95

(B) 24.95

(C) 25.45

(D) 25.95

(E) 26.45

34.11. For insurances with benefits payable at the end of the year and annual premiums:

i) The net premium policy value at the end of year 9 for a 10-year term insurance of 1000 on  $(x)$  is 40.
ii) The annual net premium for a 10-year pure endowment of 1 on  $(x)$  is 0.06.
iii)  $i = 0.05$
iv)  $q_{x + 9} = 0.05$

Calculate the net premium policy value at the end of year 9 for a 10-year endowment insurance of 1000 on  $(x)$ .

34.12. [150-F97:2] For a fully discrete 20-payment, 35-year endowment insurance of 1000 on (30), you are given:

i) The following annuity factors:

|  n | a30:m | a40:m  |
| --- | --- | --- |
|  10 | 7.75 | 7.70  |
|  20 | 11.96 | 11.76  |
|  25 | 13.25 | 12.95  |
|  35 | 14.84 | 14.27  |

ii)  $d = 0.06$

Calculate the net premium policy value at the end of the tenth year.

(A) 91

(B) 112

(C) 127

(D) 152

(E) 166

34.13. For a special fully discrete 3-year term life insurance of 10,000 on (50), you are given:

i) The annual effective rate of interest is  $4\%$ .
ii) The net premium in each of years 1 and 2 is one-half the net premium in year 3.
iii) Net premiums are calculated using the equivalence principle.
iv) The mortality table has the following values:

|  x | qx  |
| --- | --- |
|  50 | 0.05  |
|  51 | 0.06  |
|  52 | 0.07  |
|  53 | 0.08  |

Calculate the net premium policy value at the end of year 2.

(A) 673.08

(B) 102.28

(C) 0.98

(D) -102.28

(E) -204.12

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 705 -->

EXERCISES FOR LESSON 34
683

34.14. [150-F97:4] For a special 3-year deferred life annuity-due on (x), you are given:

i) The first annual payment is 500.
ii) Subsequent annual payments increase 5% per year compounded.
iii) There are no death benefits.
iv) Level annual net premiums are payable for 3 years.
v) $i = 0.05$
vi)

|  n | e_{x+n} | p_{x+n}  |
| --- | --- | --- |
|  0 | 30.3 | —  |
|  1 | 29.6 | —  |
|  2 | 29.2 | 0.97  |

Calculate the net premium policy value at the end of year 2.

(A) 9,000
(B) 9,300
(C) 9,600
(D) 9,800
(E) 10,000

34.15. For a fully discrete 10-year term insurance on (40) with face amount 1000, you are given the following values:

$$
\begin{array}{l}
A_{40:51} = 0.695 \\
A_{40:51}^1 = 0.045 \\
A_{45:51} = 0.725 \\
A_{45:51}^1 = 0.050 \\
d = 0.08 \\
\end{array}
$$

Calculate the net premium policy value at time 5.

34.16. [150-S98:17] For a fully continuous 25-year 15-pay endowment insurance on (35) with face amount 1000, you are given:

i) $\mu_{35 + t} = 0.03, t \geq 0$
ii) $\delta = 0.05$
iii) $1000 \tilde{A}_{35:251}^1 = 324.25$
iv) $\tilde{a}_{35:151} = 8.7351$

Calculate the net premium policy value at time 5.

(A) 44
(B) 92
(C) 139
(D) 192
(E) 246

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 706 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

34.17. [CAS4A-F98:21] (2 points) An insured age 45 purchases a 5-year term insurance policy. A $100,000 benefit is payable at the end of the year of death. Premiums on the policy are level and due at the beginning of each year for the term of the policy. If the insured survives, the net premium policy value three years from inception will be $1,500 (just before the 4th premium payment). You are given the discount factor $v = 0.92$, and:

$$
l_{47} = 4,800
$$

$$
l_{48} = 4,700
$$

$$
l_{49} = 4,600
$$

$$
l_{50} = 4,450
$$

Determine the annual net premium for this policy.

(A) Less than $1,550
(B) At least $1,550, but less than $1,600
(C) At least $1,600, but less than $1,650
(D) At least $1,650, but less than $1,700
(E) At least $1,700

34.18. [3-F01:25] For a special fully continuous whole life insurance on (65):

i) The death benefit at time $t$ is $b_{t} = 1000e^{0.04t}$, $t \geq 0$
ii) Level net premiums are payable for life.
iii) $\mu_{65 + t} = 0.02, t \geq 0$
iv) $\delta = 0.04$

Calculate the net premium policy value at the end of year 2.

(A) 0
(B) 29
(C) 37
(D) 61
(E) 83

34.19. [CAS3-F04:6] For a fully continuous whole life insurance on (40), you are given:

- The level annual premium is 66, payable for the first 20 years.
- The death benefit is 2,000 for the first 20 years and 1,000 thereafter.

- $\delta = 0.06$
- $1,000\bar{A}_{50} = 333.33$
- $1,000\bar{A}_{50:101}^{1} = 197.81$
- $1,000_{10}E_{50} = 406.57$

Calculate $_{10}V$, the net premium policy value for this insurance at time 10.

(A) Less than 75
(B) At least 75, but less than 175
(C) At least 175, but less than 275
(D) At least 275, but less than 375
(E) At least 375

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 707 -->

EXERCISES FOR LESSON 34
685

34.20. For a modified premium whole life insurance of 1 on (45), you are given:

i) Net premiums are $P$ for the first 20 years and $2P$ thereafter, and are payable at the beginning of each year.
ii) Death benefits are paid at the end of the year of death.
iii)

|  x | Ax | äx  |
| --- | --- | --- |
|  45 | 0.30 | 21.875  |
|  65 | 0.46 | 16.875  |

iv) $\tilde{a}_{45 - \overline{318}} = 13.950$

Calculate $20V$.

34.21. For a fully continuous whole life insurance of 1000 on $(x)$:

i) $\mu_{x + t} = 0.04$
ii) $\delta = 0.02$
iii) The premium is $120\%$ of the annual net premium determined from the equivalence principle.

Calculate the expected net future loss at the end of the fifth year, given that the insurance is in force at the end of five years.

34.22. [SOA3-F03:14] For a fully discrete whole life insurance of 1000 on (40), the gross premium is the level annual net premium based on the mortality assumption at issue. At time 10, the actuary decides to increase the mortality rates for ages 50 and higher.

You are given:

i) $d = 0.05$
ii) Mortality assumptions:

|  At issue | $k|q_{40} = 0.02, k = 0,1,2,\ldots,49$  |
| --- | --- | --- |
|  Revised prospectively at time 10 | $k|q_{50} = 0.04, k = 0,1,2,\ldots,24$  |

iii) $10L$ is the prospective loss random variable at time 10 using the gross premium.
iv) $K_{40}$ is the curtate future lifetime of (40) random variable.

Calculate $\mathbf{E}[10L\mid K_{40}\geq 10]$ using the revised mortality assumption.

(A) Less than 225
(B) At least 225, but less than 250
(C) At least 250, but less than 275
(D) At least 275, but less than 300
(E) At least 300

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 708 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

34.23. [SOA3-F04:10] For a special fully discrete whole life insurance of 1000 on (42):

i) The gross premium for the first 4 years is equal to the level net premium for a fully discrete whole life insurance of 1000 on (40).
ii) The gross premium after the fourth year is equal to the level net premium for a fully discrete whole life insurance of 1000 on (42).
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$
v) $_3L$ is the future loss random variable at time 3, based on the gross premium.
vi) $K_{42}$ is the curtate future lifetime of (42).

Calculate $\mathbf{E}[3L\mid K_{42}\geq 3]$.

34.24. [M-S05:1] For a fully discrete 3-year endowment insurance of 1000 on $(x)$, you are given:

i) $_kL$ is the prospective loss random variable at time $k$.
ii) $i = 0.10$
iii) $\ddot{a}_{x;31} = 2.70182$
iv) Premiums are determined by the equivalence principle.

Calculate $_1L$, given that $(x)$ dies in the second year from issue.

(A) 540
(B) 630
(C) 655
(D) 720
(E) 910

Additional old SOA Exam LTAM questions: F18:15, F19:14, F20:B1(b),B3(c)

Multiple choice sample questions: 7.1, 7.16, 7.28, 7.30, 7.37

# Solutions

34.1. The net premium policy value at time 1 is the expected present value of future benefits, which is 2000 if the insured dies or 3000 if the insured lives, discounted one year, minus the expected present value of future net premiums, which is exactly one annual net premium.

Let's calculate the annual net premium. Let $A$ be the expected present value of the insurance, $P$ the annual net premium.

$$
A = \frac{(1000)(0.1)}{1.06} + \frac{(2000)(0.09) + (3000)(0.81)}{1.06^2} = 2417.23
$$

$$
\ddot{a}_{x;21} = 1 + \frac{0.9}{1.06} = 1.849057
$$

$$
P = \frac{2417.23}{1.849057} = 1307.28
$$

Then the net premium policy value at time 1 is

$$
{}_1V = \frac{(2000)(0.1) + (3000)(0.9)}{1.06} - 1307.28 = \boxed{1428.57}
$$

34.2. Since the term contract is paid up after 10 years, the net premium policy value equals the net single premium of a 20-year term life insurance contract to (45).

$$
\begin{array}{l}
A_{45;201}^1 = A_{45} - {}_{20}E_{45} A_{65} \\
= 0.15161 - (0.35994)(0.35477) = \boxed{0.02391}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 709 -->

EXERCISE SOLUTIONS FOR LESSON 34
687

34.3. We use the prospective formula. Let $_{20}V$ be the net premium policy value. After 20 years, future benefits are the same as for a whole life insurance for 2000.

$$
\begin{array}{l}
_{20}V = 2000A_{65} - 1000P_{45}\bar{a}_{65} \\
1000P_{45} = \frac{1000dA_{45}}{1 - A_{45}} = \left(\frac{140d}{0.86}\right) \\
\bar{a}_{65} = \frac{1 - A_{65}}{d} = \frac{0.76}{d} \\
_{20}V = 2000(0.24) - \left(\frac{140}{0.86}\right)(0.76) = \boxed{356.2791}
\end{array}
$$

34.4. Since no premiums are payable after 10 years, using the prospective formula, the net premium policy value is $_{10}\bar{a}_{50}$.

$$
_{10}\bar{a}_{50} = _{10}E_{50}\bar{a}_{60} = (0.60182)(14.9041) = \boxed{8.9696}
$$

34.5. Annuity recursion (equation (17.1)) gives us

$$
\begin{array}{l}
1000A_{60} = 1000vq_{60} + 1000vp_{60}A_{61} \\
= \frac{20}{1.06} + \frac{0.98(440)}{1.06} = 425.66
\end{array}
$$

The prospective formula for the net premium policy value gives us

$$
\begin{array}{l}
_{10}V = 1000A_{60} - 1000P_{50}\bar{a}_{60} \\
= 425.66 - 25\left(\frac{1 - 0.42566}{0.06/1.06}\right) = \boxed{171.99} \tag{B}
\end{array}
$$

34.6. We need the net premium. The unconditional probability of death in the second year is $_{1}q_{x} = p_{x} - _{2}p_{x} = 0.7 - 0.7^{2} = 0.21$, so the EPV of the benefits is (note that the probability of collecting 1000 in the third year is $_{2}p_{x} = 0.49$)

$$
\begin{array}{l}
\bar{a}_{x:\overline{31}} = 1 + vp_{x} + v^{2}zp_{x} \\
= 1 + \frac{0.7}{1.05} + \frac{0.7^{2}}{1.05^{2}} = 2.11111 \\
P = 1000\left(\frac{1}{\bar{a}_{x}} - d\right) \\
= 1000\left(\frac{1}{2.11111} - \frac{0.05}{1.05}\right) = 426.0652
\end{array}
$$

Prospectively, the policy value is

$$
1000A_{x+2:\overline{11}} - P\bar{a}_{x+2:\overline{11}} = 1000v - P = \frac{1000}{1.05} - 426.07 = \boxed{526.31} \tag{A}
$$

34.7. We perform an annuity recursion, equation (23.1) on page 491, to get $\bar{a}_{50:\overline{11}\overline{11}}$

$$
q_{50} = 0.001(10) + 0.001 = 0.011
$$

$$
\bar{a}_{50:\overline{11}\overline{11}} = 1 + vp_{50}\bar{a}_{51:\overline{91}} = 1 + \frac{0.989(7.1)}{1.05} = 7.6875
$$

$$
A_{50:\overline{11}\overline{11}} = 1 - \frac{0.05}{1.05}(7.6875) = 0.633927
$$

Now we can calculate the net premium policy value prospectively.

$$
_{10}V = 2000(0.633927) - 100(7.6875) = \boxed{499.10} \tag{B}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 710 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

34.8. $\mathbf{E}[{}_{10}L\mid K_x\geq 10]$ is the net premium policy value at time 10. We will use the prospective formula. The expected present value of the benefit at $t = 10$ is

$$
0.1 + (0.9)(0.1) + \cdots + (0.9^4)(0.1) = 1 - 0.9^5 = 0.40951
$$

The expected present value of the benefit at issue is

$$
0.1(0.9^5 + 0.9^6 + \cdots + 0.9^{14}) = 0.9^5 - 0.9^{15} = 0.384599
$$

The expected present value of the premiums at issue is

$$
1 + 0.9 + 0.9^2 + \cdots + 0.9^{14} = \frac{1 - 0.9^{15}}{1 - 0.9} = 7.941089
$$

The expected present value of the premiums at time $t = 10$ is

$$
1 + 0.9 + \cdots + 0.9^4 = \frac{1 - 0.9^5}{1 - 0.9} = 4.0951
$$

So the net premium policy value is

$$
0.40951 - \frac{0.384599}{7.941089}(4.0951) = \boxed{0.211178}
$$

34.9. The net premium is

$$
P = \frac{dA_{x:\overline{n}}}{1 - A_{x:\overline{n}}} = \frac{(0.20)(0.08)}{1 - 0.20} = 0.02
$$

Prospectively, there is a certain benefit of 1 after 1 year (present value $1 - d = 0.92$) and a certain premium of 0.02 payable immediately, so the net premium policy value at time $n - 1$ is

$$
n - 1 = 0.92 - 0.02 = \boxed{0.90} \quad \text{(A)}
$$

34.10. The premium payment pattern isn't relevant if a prospective formula is used, since there are no future premiums to pay. Note that the payments are at the beginning of the year, so the payment for year 4 is immediate, the payment for year 5 occurs after one year, etc. The net premium policy value at time 3 is the present value of the annuity at the end of year 3, which is

$$
10 + 8e^{-0.1} + 6e^{-0.2} + 4e^{-0.3} + 2e^{-0.4} = 10 + 7.2387 + 4.9124 + 2.9633 + 1.3406 = \boxed{26.4550} \quad \text{(E)}
$$

34.11. The net premium policy value for a 10-year pure endowment on $(x)$ calculated on a prospective basis is

$$
9V = 1000vp_{x+9} - 1000P_{x:\overline{101}} = \frac{1000(1 - 0.05)}{1.05} - 60 = 844.762
$$

The net premium policy value for the 10-year endowment insurance is the sum of the net premium policy values for the term insurance and the pure endowment, or $844.762 + 40 = \boxed{884.762}$.

34.12. We calculate the net premium policy value prospectively, using equation (19.1) as needed. We will use International Actuarial Notation for premiums and policy values. The net premium policy value for 1 unit of endowment insurance is

$$
\begin{aligned}
\frac{20}{10}V_{30:\overline{551}} &amp;= A_{40:\overline{251}} - 20P_{30:\overline{551}}\bar{a}_{40:\overline{101}} \\
&amp;= (1 - d\bar{a}_{40:\overline{251}}) - \left(\frac{A_{30:\overline{351}}}{\bar{a}_{30:\overline{201}}}\right)(7.70) \\
&amp;= 1 - 0.06(12.95) - \left(\frac{1 - d\bar{a}_{30:\overline{351}}}{11.96}\right)(7.70) \\
&amp;= 0.223 - \left(\frac{1 - 0.06(14.84)}{11.96}\right)(7.70) \\
&amp;= 0.223 - 0.00916388(7.70) = 0.152438
\end{aligned}
$$

The net premium policy value for 1000 is $1000(0.152438) = \boxed{152.438}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 711 -->

EXERCISE SOLUTIONS FOR LESSON 34
689

34.13. $q_{53}$ is extraneous.

Calculate the net premium. The EPV's of the death benefits and the premium annuity $a$ are

$$
\begin{array}{l}
A_{50:51}^{1} = 10,000 \left( \frac{0.05}{1.04} + \frac{(0.95)(0.06)}{1.04^{2}} + \frac{(0.95)(0.94)(0.07)}{1.04^{3}} \right) = 1563.48 \\
a = 0.5 \left(1 + \frac{0.95}{1.04} \right) + \frac{(0.95)(0.94)}{1.04^{2}} = 1.7823595 \\
\end{array}
$$

Thus $P = 1563.48 / 1.7823595 = 877.196$. Then by the prospective policy value formula,

$$
{}_{2}V = \frac{10,000(0.07)}{1.04} - 877.196 = \boxed{-204.12} \quad \text{(E)}
$$

This question illustrates negative policy values. They arise here because the premiums are low in the first 2 years.

34.14. The net premium policy value is the expected present value of future benefits at time 2 minus the expected present value of future net premiums at time 2

Since the payments increase at the rate of $i$, the present value of each payment is 500 at time 3. The expected present value of the deferred annuity at time 2 is

$$
500v \sum_{k=1}^{\infty} {}_k p_x = \frac{500}{1.05} e_{x+2} = \frac{500}{1.05} (29.2) = 13,904.76
$$

The expected present value of future premiums at time 2 is one premium, since nothing is payable after time 2. So we need to calculate the expected present value of benefits and of premiums at time 0.

The survival probabilities $p_x$ and ${}_2p_x$ are backed out of the $e_{x+n}$'s.

$$
\begin{array}{l}
30.3 = p_x (1 + 29.6) \Rightarrow p_x = 0.990196 \\
29.6 = p_{x+1} (1 + 29.2) \Rightarrow p_{x+1} = 0.980132 \\
\end{array}
$$

Therefore, the expected present value of the deferred annuity at issue is the expected present value at time 2

$$
\frac{13,904.76 (0.990196) (0.980132)}{1.05^{2}} = 12,240.26
$$

The present value of a 3-year temporary life annuity—due is $1 + p_x / 1.05 + {}_2p_x / 1.05^2$, or

$$
1 + \frac{0.990196}{1.05} + \frac{(0.990196)(0.980132)}{1.05^{2}} = 2.823337
$$

The level net premium is therefore $12,240.26 / 2.823337 = 4335.39$.

The net premium policy value is

$$
13,904.76 - 4335.39 = \boxed{9569.37} \quad \text{(C)}
$$

34.15. First we'll calculate the annual net premium for a 10-year term insurance. The net single premium for a 10-year term insurance is

$$
\begin{array}{l}
A_{40:101}^{1} = A_{40:51}^{1} + {}_5E_{40} A_{45:51}^{1} \\
{}_5E_{40} = A_{40:51} - A_{40:51}^{1} = 0.695 - 0.045 = 0.650 \\
A_{40:101}^{1} = 0.045 + (0.650)(0.050) = 0.0775 \\
\end{array}
$$

The expected present value of a 10-year temporary life annuity—due to (40) is

$$
A_{40:101} = A_{40:101}^{1} + {}_10E_{40}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 712 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

$$
\begin{array}{l}
{}_{10}E_{40} = {}_{5}E_{40} \cdot {}_{5}E_{45} \\
{}_{5}E_{45} = A_{45:5} - A_{45:5}^{1} = 0.725 - 0.050 = 0.675 \\
{}_{10}E_{40} = (0.650)(0.675) = 0.43875 \\
A_{40:101} = 0.0775 + 0.43875 = 0.51625 \\
\tilde{a}_{40:101} = \frac{1 - 0.51625}{0.08} = 6.046875 \\
\end{array}
$$

So the annual net premium for a 10-year term insurance of 1000 is $P = 1000(0.0775) / 6.046875 = 12.817$.

The expected present value of a 5-year temporary life annuity—due to (45) is

$$
\tilde{a}_{45:51} = \frac{1 - 0.725}{0.08} = 3.4375
$$

The net premium policy value is

$$
\begin{array}{l}
{}_{5}V = 1000A_{45:51}^{1} - P\tilde{a}_{45:51} \\
= 1000(0.050) - 12.817(3.4375) = \boxed{5.94} \\
\end{array}
$$

34.16. The prospective formula gives

$$
{}_{5}V = 1000\tilde{A}_{40:201} - \frac{1000\tilde{A}_{35:251}}{\tilde{a}_{35:151}}\tilde{a}_{40:101}
$$

Let's calculate all the insurances and annuities, using what's given.

$$
\begin{array}{l}
1000\tilde{A}_{35:251} = 324.25 + 1000A_{35:251}^{1} \\
= 324.25 + 1000e^{-2} \\
= 324.25 + 135.34 = 459.59 \\
\end{array}
$$

$$
\begin{array}{l}
1000\tilde{A}_{40:201} = 1000\left(\left(\frac{3}{8}\right)(1 - e^{-1.6}) + e^{-1.6}\right) \\
= 1000(0.29929 + 0.20190) = 501.19 \\
\end{array}
$$

$$
\begin{array}{l}
\tilde{a}_{40:101} = \frac{1 - e^{-0.8}}{0.08} = 6.8834 \\
{}_{5}\tilde{V} = 501.19 - \frac{459.59}{8.7351}(6.8834) = \boxed{139.03} \quad \text{(C)} \\
\end{array}
$$

34.17. We use the prospective formula for net premium policy values. Let $P$ be the annual net premium for a unit insurance.

$$
\begin{array}{l}
A_{48:21}^{1} = \frac{4700 - 4600}{4700}(0.92) + \frac{4600 - 4450}{4700}(0.92^{2}) \\
= 0.019574 + 0.027013 = 0.046587 \\
\end{array}
$$

$$
\begin{array}{l}
\tilde{a}_{48:21} = 1 + \frac{4600}{4700}(0.92) = 1.90043 \\
0.046587 - P(1.90043) = 0.015 \\
P = 0.0166211 \\
\end{array}
$$

The answer is $100,000(0.0166211) = \boxed{1662.11}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 713 -->

EXERCISE SOLUTIONS FOR LESSON 34
691

34.18. Since the benefits grow at the rate of interest, at issue, the present value of death benefits is 1000. (Think about it: at death, the death benefit will be 1000 with interest. Regardless of when death is, the discounted value of the death benefit is 1000, and the expected value of this constant discounted value is the same constant, 1000.) The present value of 1 per year at issue is $1/0.06$. So the net premium is $1000 / (1/0.06) = 1000(0.06)$. After two years, the present value of 1 per year is still $1/0.06$. The present value of the death benefits at time 2 is $1000e^{0.08}$, regardless of when they are paid. So the net premium policy value is

$$
{}_2V = 1000e^{0.08} - \left(\frac{1}{0.06}\right)(1000)(0.06) = 1000(e^{0.08} - 1) = \boxed{83.2871} \quad \text{(E)}
$$

34.19. The expected present value of future benefits is

$$
1000\tilde{A}_{50} + 1000\tilde{A}_{50;\overline{101}}^1 = 333.33 + 197.81 = 531.14
$$

The expected present value of future premiums is $66\tilde{a}_{50;\overline{101}}$, which we'll have to compute.

$$
\begin{array}{l}
\tilde{A}_{50;\overline{101}} = \tilde{A}_{50;\overline{101}}^1 + {}_10E_{50} = 0.19781 + 0.40657 = 0.60438 \\
\tilde{a}_{50;\overline{101}} = \frac{1 - \tilde{A}_{50;\overline{101}}}{\tilde{o}} = \frac{1 - 0.60438}{0.06} = 6.59367 \\
{}_{10}V = 531.14 - 66(6.59367) = \boxed{95.958} \quad \text{(B)}
\end{array}
$$

34.20. We just need to calculate $P$ using the equivalence principle. The premium annuity is $P(2\tilde{a}_{45} - \tilde{a}_{45;\overline{201}})$, or $(2(21.875) - 13.950)P = 29.8P$. Therefore

$$
P = \frac{0.3}{29.8} = 0.010067
$$

Using the prospective formula, the net premium policy value is

$$
{}_{20}V = A_{65} - 2P\tilde{a}_{65} = 0.46 - 2(0.010067)(16.875) = \boxed{0.1202}
$$

34.21. Since the annual net premium is $\mu$, the premium is $1200\mu = 1200(0.04) = 48$. Then the expected loss (which is independent of duration) is

$$
1000\tilde{A}_{x+5} - 48\tilde{a}_{x+5} = 1000\left(\frac{0.04}{0.06}\right) - \frac{48}{0.06} = \boxed{-133.33}
$$

34.22. Both mortality assumptions are uniform. We'll use primes for the revised assumptions. We need the premium based on the original assumptions, $P$, and $A_{50}'$, $\tilde{a}_{50}'$.

$$
\begin{array}{l}
A_{40} = \frac{a_{501}}{50} = \frac{(1 - 0.95^{50})(0.95)}{50(0.05)} = 0.350761 \\
P = \frac{dA_{40}}{1 - A_{40}} = \frac{0.05(0.350761)}{1 - 0.350761} = 0.027013 \\
A_{50}' = \frac{a_{251}}{25} = \frac{(1 - 0.95^{25})(0.95)}{25(0.05)} = 0.549184 \\
\tilde{a}_{50}' = \frac{1 - A_{50}'}{d} = \frac{1 - 0.549184}{0.05} = 9.016322 \\
\mathbf{E}[{}_{10}L \mid K_{40} \geq 10] = 1000A_{50}' - 1000P\tilde{a}_{50}' \\
= 1000(0.549184) - 27.013(9.016322) = \boxed{305.63} \quad \text{(E)}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 714 -->

34. POLICY VALUES: NET PREMIUM POLICY VALUE

34.23. Let $P_{x}$ be the premium for the whole life insurance on $(x)$ for $x = 40, 42$. We calculate $P_{40}$ and $P_{42}$

$$
P_{40} = 1000 \left(\frac{A_{40}}{\bar{a}_{40}}\right) = \frac{121.06}{18.4578} = 6.5587
$$

$$
P_{42} = 1000 \left(\frac{A_{42}}{\bar{a}_{42}}\right) = \frac{132.49}{18.2176} = 7.2726
$$

$$
\begin{array}{l}
\mathbf{E}[3L \mid K_{42} \geq 3] = 1000 A_{45} - P_{40} - P_{42}(\bar{a}_{45} - 1) \\
= 151.61 - 6.5587 - 7.2726(17.8162 - 1) = \boxed{22.75}
\end{array}
$$

34.24. The future loss at time 1 if death occurs before time 2 is the present value of the death benefit minus the one premium collected. The present value of the death benefit, which is paid at the end of the second year, as of time 1 is $1000 / 1.1 = 909.09$. To calculate the annual net premium, use formula (26.3) on page 543:

$$
P = \frac{1}{\bar{a}_{x:31}} - d = \frac{1}{2.70182} - \frac{0.1}{1.1} = 0.27921
$$

The future loss at time 1 is ${}_{1}L = 909.09 - 1000(0.27921) = \boxed{629.88}$. (B)

## Quiz Solutions

34-1. The net premium policy value at time 20 is

$$
{}_{20}V = \bar{A}_{60} - P\bar{a}_{60}
$$

We calculate the EPV of the insurance and the continuous net premium.

$$
\bar{A}_{40} = \frac{\bar{a}_{601}}{60} = \frac{1 - e^{-3}}{3} = 0.316738
$$

$$
\bar{A}_{60} = \frac{\bar{a}_{401}}{40} = \frac{1 - e^{-2}}{2} = 0.432332
$$

$$
\bar{P} = \frac{\bar{\delta} \bar{A}_{40}}{1 - \bar{A}_{40}} = \frac{0.05(0.316738)}{1 - 0.316738} = 0.023178
$$

$$
\bar{a}_{60} = \frac{1 - \bar{A}_{60}}{\bar{\delta}} = \frac{1 - 0.432332}{0.05} = 11.35335
$$

$$
{}_{20}V = 0.432332 - 0.023178(11.35335) = \boxed{0.16918}
$$

We will learn a shorter method, the insurance ratio formula, in Section 36.2, page 710.

34-2. The net premium policy value is the expected present value of future benefits minus the expected present value of future net premiums, or

$$
{}_{20}V = 1000 \bar{A}_{40} - P\bar{a}_{40}
$$

where

$$
P = \frac{1000_{10i} \bar{A}_{20}}{\bar{a}_{20}}
$$

We calculate the continuous insurances and discrete annuities that we need.

$$
\begin{array}{l}
{}_{10i} \bar{A}_{20} = {}_{10} E_{20} \bar{A}_{30} \\
= \left(\frac{7}{8}\right) \left(\frac{1}{1.05^{10}}\right) \left(\frac{\bar{a}_{701}}{70}\right) \\
= \frac{0.875}{1.05^{10}} \left(\frac{1 - (1/1.05^{70})}{70 \ln 1.05}\right) = 0.152115
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 715 -->

QUIZ SOLUTIONS FOR LESSON 34
693

$$
A_{20} = \frac{a_{\text{sim}}}{80} = \frac{1 - (1/1.05^{80})}{80(0.05)} = 0.244956
$$

$$
\bar{a}_{20} = \frac{1 - 0.244956}{0.05/1.05} = 15.85593
$$

$$
\bar{A}_{40} = \frac{\bar{a}_{\text{sim}}}{60} = \frac{1 - 1/1.05^{60}}{60 \ln 1.05} = 0.323311
$$

$$
A_{40} = \frac{\delta}{t} (0.323311) = \frac{\ln 1.05}{0.05} (0.323311) = 0.315488
$$

$$
\bar{a}_{40} = \frac{1 - 0.315488}{0.05/1.05} = 14.37475
$$

$$
20V = 1000 \left(0.323311 - \left(\frac{0.152115}{15.85593}\right)(14.37475)\right) = \boxed{185.41}
$$

![img-5.jpeg](_assets/Lesson 34 - Policy Values - Net Premium Policy Value/p715-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 716 -->

^{}[]
