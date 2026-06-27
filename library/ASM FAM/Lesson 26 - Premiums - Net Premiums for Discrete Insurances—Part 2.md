<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 26 Premiums: Net Premiums for Discrete Insurances—Part 2 -->



<!-- page 565 -->

Lesson 26

Premiums: Net Premiums for Discrete Insurances—Part 2

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 6.1–6.4.1

# 26.1 Premium formulas

Under the equivalence principle, the net premium is calculated by equating expected present values of premiums and benefits. For discrete premium payments, the net premium is the expected present value of the insurance benefit divided by the expected present value of an annuity-due of 1 per year for the premium-payment period.

For whole life and endowment insurances, there are formulas relating the insurance to an annuity, namely (19.1)–(19.4). These allow expressing the premium in terms of annuities only or in terms of insurances only.

For whole life insurance,

$$
P_x = \frac{A_x}{\bar{a}_x} = \frac{1 - d\bar{a}_x}{\bar{a}_x} = \frac{1}{\bar{a}_x} - d \tag{26.1}
$$

and

$$
P_x = \frac{A_x}{\bar{a}_x} = \frac{A_x}{(1 - A_x)/d} = \frac{dA_x}{1 - A_x} \tag{26.2}
$$

For endowment insurances,

$$
P_{x:\overline{m}} = \frac{1}{\bar{a}_{x:\overline{m}}} - d \tag{26.3}
$$

$$
P_{x:\overline{m}} = \frac{dA_{x:\overline{m}}}{1 - A_{x:\overline{m}}} \tag{26.4}
$$

EXAMPLE 26A * For a fully discrete whole life insurance of 100,000 on (45):

i) $\bar{a}_{45} = 14.85$
ii) $i = 0.06$

Calculate the annual net premium.

SOLUTION:

$$
P = 100,000 \left( \frac{1}{14.85} - \frac{0.06}{1.06} \right) = \boxed{1073.63}
$$

The next example discusses special formulas when $q_x$ is constant.

EXAMPLE 26B * $q_x$ is constant for all integral $x$.

Develop formulas for the net premiums for unit whole life and unit $n$-year term insurances on $(x)$.

SOLUTION: The EPV of a whole life annuity-due is

$$
\sum_{k=0}^{\infty} v^k \varepsilon p_x
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 566 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

The EPV of whole life insurance is

$$
\sum_{k=0}^{\infty} v^{k+1} \, {}_k p_x \, q_{x+k} = v q_x \sum_{k=0}^{\infty} v^k \, {}_k p_x
$$

Dividing the insurance by the annuity, we get

$$
P_x = \boxed{v q_x} \tag{26.5}
$$

For term insurance, the EPVs of the insurance and annuity are the same sums, except that the upper limit is $n = 1$ instead of infinity. The quotient is still $P_{1:m}^1 = \boxed{v q_x}$.

These formulas are logical. Due to lack of memory in the mortality function, the net premium is the cost of one year's term insurance.

These formulas are logical. Due to lack of memory in the mortality function, the net premium is the cost of one year's term insurance.

These formulas are not helpful for the following quiz, which should be done from first principles, since the insurance is semicontinuous.

? Quiz 26-1 * For a whole life insurance of 1 on $(x)$:

i) Premiums are payable annually at the beginning of each year.
ii) Benefits are paid at the moment of death.
iii) $\mu = 0.01$
iv) $\delta = 0.04$

Calculate the annual net premium.

There's no pleasant recursion relationship between premiums at different ages, but for fully discrete whole life and endowment insurances, premiums can be expressed in terms of insurances or annuities, and those have recursive formulas.

EXAMPLE 26C * For a standard insured, the net single premium for an annual whole life insurance is 0.4 and $q_{50} = 0.01$. For an applicant you are considering, there will be extra mortality risk in the first year so that $q_{50} = 0.05$, but mortality will be standard at all other ages. You are given that $i = 0.05$

Calculate the annual net premium for a fully discrete whole life insurance for this applicant.

SOLUTION: Using the recursive formula twice, with $A_{50}$ denoting the net single premium for the applicant,

$$
\begin{array}{l}
0.4 = \frac{0.01 + 0.99 A_{51}}{1.05} \\
A_{51} = \frac{1.05(0.4) - 0.01}{0.99} = \frac{0.41}{0.99} \\
A_{50} = \frac{0.05 + 0.95 A_{51}}{1.05} = \frac{0.05 + \binom{95}{05}(0.41)}{1.05} = 0.422318 \\
\end{array}
$$

The annual net premium is then

$$
P = \frac{d A_x}{1 - A_x} = \frac{0.422318(0.05)}{(1 - 0.422318)(1.05)} = \boxed{0.034812}
$$

? Quiz 26-2 * For a fully discrete whole life insurance policy of 1000 on (45) with annual premium 24, the expected future loss is -20.

You are given:

i) $q_{45} = 0.01$
ii) $d = 0.04$

Calculate the annual premium for a similar policy on (46) that would result in an expected future loss of -20.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 567 -->

26.2. EXPECTED VALUE OF FUTURE LOSS
545

# 26.2 Expected value of future loss

The expected value of the future loss at issue is the expected value of benefits minus the expected value of premiums. For the standard insurances, it has the form $A - \pi a$, where $\pi$ is the premium actually charged. We avoid using the letter $P$ in this equation¹ to emphasize that $\pi$ does not have to be the net premium.²

For whole life, both the insurance and the annuity are functions of $v^{K_x}$, simplifying matters. For a fully discrete whole life insurance on $(x)$, if $b$ is the face amount and $\pi$ is the premium, then

$$
{}_0L = b v^{K_x + 1} - \pi \bar{a}_{K_x + 1} = b v^{K_x + 1} - \pi \left(\frac{1 - v^{K_x + 1}}{d}\right) = v^{K_x + 1} \left(b + \frac{\pi}{d}\right) - \frac{\pi}{d} \tag{26.6}
$$

A similar formula with $K_x + 1$ replaced with $\min(K_x + 1, n)$ can be written for an $n$-year endowment insurance.

Applying expected values to equation (26.6), we obtain the following formula for the expected loss at issue on a whole life insurance:

$$
\mathbf{E}[_0L] = b A_x - \pi \bar{a}_x = A_x \left(b + \frac{\pi}{d}\right) - \frac{\pi}{d} \tag{26.7}
$$

A similar formula with $A_x$ replaced with $A_{x:\pi}$ can be written for an $n$-year endowment insurance. Formula (26.6) will be useful when we calculate the variance of future loss. However, these formulas are not worth memorizing, since it is easy to calculate expected future loss from first principles.

For other types of insurance or for limited-pay whole life, the future loss is calculated from first principles as the present value of the death benefit minus $\pi$ times an appropriate annuity. For example, for $n$-year term insurance, the formula would be

$$
{}_0L = Z - \pi \left(\frac{1 - v^{\min(K_x + 1, n)}}{d}\right)
$$

where $Z = \begin{cases} b v^{K_x + 1} &amp; K_x < n \\ 0 &amp; K_x \geq n \end{cases}$

The equivalence principle determines the premium such that $\mathbf{E}[_0L] = 0$.

**EXAMPLE 26D** For a unit fully discrete whole life insurance policy on (45):

i) $A_{45} = 0.250$
ii) $i = 0.05$
iii) The gross premium is 0.018.

Calculate the expected net future loss at issue.

**SOLUTION:**

$$
\mathbf{E}[_0L] = 0.250 \left(1 + \frac{0.018}{0.05 / 1.05}\right) - \frac{0.018}{0.05 / 1.05} = \boxed{-0.0335}
$$

**EXAMPLE 26E** For a fully discrete 10-year term insurance of 1000 on (60), you are given:

i) Premiums are payable in all years.
ii) $i = 0.06$
iii) $q_{60 + k} = \frac{1}{40 - k}, k = 0, 1, \ldots, 39$.

1. The gross premium is 25.

Calculate the expected value of the net future loss.

2. Determine the annual premium so that the expected value of the future loss will be $-1$.

¹although we sometimes use $P$ for a premium that is not a net premium
²$\pi$ is rarely used in this course to mean the ratio of the circumference of a circle to its diameter.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 568 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

SOLUTION: 1. The expected present value of the term insurance is $1000A_{60:\overline{101}}^{1}$

$$
A_{60:\overline{101}}^{1} = \frac{a_{\overline{101}}}{40} = \frac{1 - 1/1.06^{10}}{(40)(0.06)} = 0.184002
$$

For the expected present value of the premiums, we need $\tilde{a}_{60:\overline{101}}$. For uniform mortality it is easier to first calculate a 10-year endowment to get a 10-year temporary life annuity than to do it directly.

$$
A_{60:\overline{101}} = 0.184002 + _{10}E_{60} = 0.184002 + \frac{3}{4}\left(\frac{1}{1.06^{10}}\right) = 0.184002 + 0.418796 = 0.602798
$$

$$
\tilde{a}_{60:\overline{101}} = \frac{1 - A_{60:\overline{101}}}{d} = \frac{1 - 0.602798}{0.06/1.06} = 7.01723
$$

We're now ready to calculate $\mathbf{E}[_0L]$.

$$
\begin{array}{l}
\mathbf{E}[_0L] = 1000A_{60:\overline{101}}^1 - 25\tilde{a}_{60:\overline{101}} \\
= 184.002 - 25(7.01723) = \boxed{8.571}
\end{array}
$$

2. Notice that we are explicitly told not to use the equivalence principle, but rather to set the expected future loss to a nonzero number. We want the premium $P$ such that $_0L = 184.002 - P(7.01723) = -1$.

$$
P = \frac{185.002}{7.01723} = \boxed{26.364}
$$

EXAMPLE 26F A fully discrete whole life insurance for 1000 on (30) was priced using $A_{30} = 0.2$ and $5\%$ interest, but it turns out that $A_{30} = 0.3$.

Calculate the expected future loss if the incorrect premium is not changed.

SOLUTION: Of course the answer is not $1000(0.3 - 0.2)$. The problem is that in addition to a higher present value of death benefits, there's a lower present value of premiums.

The premium we're charging, $P$, can be calculated from equation (26.2):

$$
P = 1000\left(\frac{dA_x}{1 - A_x}\right) = 1000\left(\frac{0.2(0.05)}{(1 - 0.2)(1.05)}\right) = 11.9048
$$

The correct annuity factor for the premiums is $\tilde{a}_{30} = \frac{1 - A_{30}}{d} = \frac{(1 - 0.3)(1.05)}{0.05} = 14.70$. The expected value of the loss is

$$
\mathbf{E}[_0L] = 1000(0.3) - 11.9048(14.70) = \boxed{125}
$$

## 26.3 International Actuarial Premium Notation

International Actuarial Notation defines symbols for premiums on standard insurances of 1. The base symbol is $P$.

For insurances payable at the end of the year of death, subscripts on $P$ are the same as the corresponding subscripts on the $A$ which relates to the insurance. If there are no other decorations, the premium is annual and payable throughout the duration of the policy. Thus

- $P_x$ is the premium for a fully discrete whole life insurance, or $A_x / \tilde{a}_x$.
- $P_{x:\mathfrak{m}}^1$ is the premium for a fully discrete $n$-year term insurance, or $A_{x:\mathfrak{m}}^1 / \tilde{a}_{x:\mathfrak{m}}$.
- $P_{x:\mathfrak{m}}$ is the annual premium for an $n$-year pure endowment, or $A_{x:\mathfrak{m}} / \tilde{a}_{x:\mathfrak{m}}$.
- $P_{x:\mathfrak{m}}$ is the premium for a fully discrete $n$-year endowment insurance, or $A_{x:\mathfrak{m}} / \tilde{a}_{x:\mathfrak{m}}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 569 -->

EXERCISES FOR LESSON 26
547

Table 26.1: Formula and concept summary for discrete premiums

|  For fully discrete whole life:  |   |
| --- | --- |
|  P_{x} = $\frac{1}{\bar{a}_x}$ - $d$ | (26.1)  |
|  P_{x} = $\frac{dA_x}{1 - A_x}$ | (26.2)  |
|  For fully discrete endowment insurance:  |   |
|  P_{x}:$\pi$ = $\frac{1}{\bar{a}_x:\pi}$ - $d$ | (26.3)  |
|  P_{x}:$\pi$ = $\frac{dA_x:\pi}{1 - A_x:\pi}$ | (26.4)  |
|  For fully discrete whole life and term insurances:
If $q_x$ is constant, then $P = vq_x$.  |   |
|  Future loss at issue formulas for fully discrete whole life insurance with face amount $b$:  |   |
|  $_0L = v^{K_x+1} \left( b + \frac{\pi}{d} \right) - \frac{\pi}{d}$ | (26.6)  |
|  E[$_0L$] = $A_x \left( b + \frac{\pi}{d} \right) - \frac{\pi}{d}$ | (26.7)  |
|  Similar formulas are available for endowment insurances.  |   |

A presubscript indicates the premium payment period if it is not the same as the insurance period. Thus $_{20}P_x$ indicates a 20-pay whole life.

If the insurance is payable at the moment of death, the insurance must be shown separately, with a bar. For example, $P(\bar{A}_x)$ indicates a premium payable annually on a whole life insurance payable at the moment of death. A bar on the $P$ indicates continuous premiums. A parenthesized $A$ is also necessary for deferred insurances.

The exam will only use the four symbols in the bulleted list above, and will define any other notation it uses.

## Exercises

26.1. [CAS4A-S94:15] (2 points) For (0), you are given that $k \mid q_0 = 1/3$ for $k = 0, 1, 2$. An insurance policy pays 1 at the end of the year of death. The insured will pay net annual premiums at the beginning of the year for each year that he is alive. You are also given that the annual effective interest rate is $i = 0.05$.

Determine $P$, the annual premium necessary for the insurer to have an expected loss of 0.

(A) Less than 0.450
(B) At least 0.450, but less than 0.465
(C) At least 0.465, but less than 0.480
(D) At least 0.480, but less than 0.495
(E) At least 0.495

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 570 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.2. [CAS4A-F99:19] (2 points) A fully discrete whole life policy with a face amount of $180,000 on (30) can be paid for in any of three ways:

1. A net single premium of $45,000 paid when the policy is issued
2. Equal annual net premiums of $3,000 paid at the beginning of the year
3. Annual net premiums of $2,000 paid at the beginning of each year through age 39, and annual net premiums of $3,875 at the beginning of each year at age 40 and above.

Calculate the expected present value of a 10-year temporary life annuity—due of $5,000 issued to (30).

(A) Less than $33,500
(B) At least $33,500, but less than $34,500
(C) At least $34,500, but less than $35,500
(D) At least $35,500
(E) Not enough information is given.

26.3. [150-F97:32] For 140 special 3-payment 10-year term insurances of 1000, you are given:

i) 80 insurances are on lives age 40.
ii) 60 insurances are on lives age 50.
iii) All 140 lives are independent.
iv) $\mu_{40 + t} = 0.04, t \geq 0$
v) $\mu_{50 + t} = 0.06, t \geq 0$
vi) $\delta = 0.06$
vii) Premiums are payable at the beginning of the year, and are determined using the equivalence principle.
viii) For each issue age, the premium for each of years 1 and 2 is twice the premium for year 3.
ix) Death benefits are payable at the moment of death.

Calculate the total first year premium for these insurances.

(A) 16,700
(B) 17,900
(C) 18,800
(D) 21,900
(E) 23,500

26.4. [CAS4A-S95:8] (2 points) A life, aged 60, purchases a 4-year-deferred continuous whole life insurance with a benefit of $10,000. The insured will pay 5 equal annual premiums, of amount $P$, beginning immediately. The final premium coincides with the end of the deferral period. You are given the survival function:

$$
\begin{array}{l}
S_{0}(x) = 1 - \frac{x}{100}, \quad \text{for } 0 \leq x \leq 100, \text{ and} \\
\delta = 0.05
\end{array}
$$

Determine $P$.

(A) Less than 800
(B) At least 800, but less than 840
(C) At least 840, but less than 880
(D) At least 880, but less than 920
(E) At least 920

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 571 -->

EXERCISES FOR LESSON 26
549

26.5. [CAS3-F04:5] For a special decreasing 15-year term life insurance on a person age 30, you are given:
- $\mu_{30 + t} = 1 / (70 - t), 0 \leq t \leq 70$
- The benefit payment is 2,000 for the first 10 years and 1,000 for the last 5 years.
- The death benefit is payable at the end of the year of death.
- $v = 0.95$

Calculate the level annual net premium for this insurance.

(A) 14.90
(B) 18.60
(C) 19.58
(D) 25.96
(E) 27.33

26.6. [150-F89:16] For a special fully discrete whole life insurance of 1000 issued on the life of (75), increasing premiums, $\pi_k$, are payable at time $k$, for $k = 0, 1, 2, \ldots$.

You are given:
i) $\pi_{k} = \pi_{0}(1 + i)^{k}$
ii) Mortality is uniformly distributed with $\omega = 105$
iii) $i = 0.05$
iv) Premiums are calculated in accordance with the equivalence principle.

Calculate $\pi_0$.

(A) 33.1
(B) 39.7
(C) 44.3
(D) 51.2
(E) 56.4

26.7. [150-82-94:17] You are given:
i) $k! q_{x} = (0.90)^{k + 1} / 9 \quad k = 0, 1, 2, \ldots$
ii) $i = 0.08$
iii) The force of mortality, $\mu$, is constant.

Let $\tilde{P} (\tilde{A}_x)$ be the annual net premium for a unit fully continuous whole life insurance on $(x)$.

Calculate $1000\big(\tilde{P} (\tilde{A}_x) - P_x\big)$.

(A) 11.34
(B) 11.94
(C) 12.77
(D) 13.17
(E) 13.76

26.8. [M-S05:14] For a special fully discrete 2-year endowment insurance of 1000 on $(x)$, you are given:
i) The first year net premium is 668.
ii) The second year net premium is 258.
iii) $d = 0.06$

Calculate the level annual premium using the equivalence principle.

(A) 469
(B) 479
(C) 489
(D) 499
(E) 509

26.9. [150-83-96:24] For $(x)$, you are given:
i) The premium for a 20-year endowment insurance of 1 is 0.0349.
ii) The premium for a 20-year pure endowment of 1 is 0.0230.
iii) The premium for a 20-year deferred whole life annuity-due of 1 per year is 0.2087.
iv) All premiums are fully discrete net level premiums.
v) $i = 0.05$

Calculate the premium for a 20-payment whole life insurance of 1.

(A) 0.0131
(B) 0.0198
(C) 0.0245
(D) 0.0250
(E) 0.0317

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 572 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.10. [CAS4-S90:21] (2 points) An insured age 40 buys a whole life policy with the death benefit initially set at 1. The interest rate is 5%. The insured's net premiums and death benefits increase each year at a compound rate of 5%. The death benefit is payable at the end of the year of death. $c_{40} = 35$.

Calculate the net premium payable at the beginning of the first year.

(A) Less than 0.025
(B) At least 0.025, but less than 0.026
(C) At least 0.026, but less than 0.027
(D) At least 0.027, but less than 0.028
(E) At least 0.028

26.11. [M-F05:9] For a special fully discrete 30-payment whole life insurance on (45), you are given:

i) The death benefit of 1000 is payable at the end of the year of death.
ii) The net premium for this insurance is equal to $1000P_{45}$ for the first 15 years followed by an increased level annual premium of $\pi$ for the remaining 15 years.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$

Calculate $\pi$

26.12. [M-F06:18] For a special fully discrete 20-year term insurance on (30):

i) The death benefit is 1000 during the first ten years and 2000 during the next ten years.
ii) The net premium is $\pi$ for each of the first ten years and $2\pi$ for each of the next ten years.
iii) $\bar{a}_{30:\overline{200}} = 15.0364$
iv)

|  x | $\bar{a}_{x:\overline{100}}$ | $1000A_{x:\overline{100}}^{1}$  |
| --- | --- | --- |
|  30 | 8.7201 | 16.66  |
|  40 | 8.6602 | 32.61  |

Calculate $\pi$

(A) 2.9
(B) 3.0
(C) 3.1
(D) 3.2
(E) 3.3

26.13. [150-S90:28] A fully discrete whole life insurance with annual premiums payable for 10 years is issued to (30). You are given:

i) The death benefit is equal to 1000 plus the refund of the net level annual premiums paid without interest.
ii) Premiums are calculated in accordance with the equivalence principle.

Determine the net annual premium for this insurance.

(A) $\frac{1000A_{30}}{\bar{a}_{30:\overline{100}} + 10 \cdot {}_{10}[A_{30}}$
(B) $\frac{1000A_{30}}{\bar{a}_{30:\overline{100}} - 10 \cdot {}_{10}[A_{30}}$
(C) $\frac{1000A_{30}}{\bar{a}_{30:\overline{100}} - (IA)_{\overline{30}:\overline{100}}^1}$
(D) $\frac{1000A_{30}}{\bar{a}_{30:\overline{100}} - (IA)_{\overline{30}:\overline{100}}^1 + 10 \cdot {}_{10}[A_{30}}$
(E) $\frac{1000A_{30}}{\bar{a}_{30:\overline{100}} - (IA)_{\overline{30}:\overline{100}}^1 - 10 \cdot {}_{10}[A_{30}}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 573 -->

EXERCISES FOR LESSON 26
551

26.14. [3-F01:40] For a special fully discrete 10-payment whole life insurance on (30) with level annual net premium π:

i) The death benefit is equal to 1000 plus the refund, without interest, of the net premiums paid.
ii) $A_{30} = 0.102$
iii) $10|A_{30} = 0.088$
iv) $(IA)_{\frac{1}{30};\overline{101}}^1 = 0.078$
v) $\bar{a}_{30;\overline{101}} = 7.747$

Calculate π.

(A) 14.9
(B) 15.0
(C) 15.1
(D) 15.2
(E) 15.3

26.15. [3-F02:18] For a special whole life insurance on (35), you are given:

i) The annual net premium is payable at the beginning of each year.
ii) The death benefit is equal to 1000 plus the return of all net premiums paid in the past without interest.
iii) The death benefit is paid at the end of the year of death.
iv) $A_{35} = 0.42898$
v) $(IA)_{35} = 6.16761$
vi) $i = 0.05$

Calculate the annual net premium for this insurance.

(A) 73.66
(B) 75.28
(C) 77.42
(D) 78.95
(E) 81.66

26.16. For a 10-year life deferred annuity-due on (20) paying 1000 per year with annual net premium $P$ payable at the beginning of each year for 10 years:

i) If the annuitant dies within 10 years, the premiums are refunded without interest at the end of the year of death.
ii) Mortality is uniformly distributed with $\omega = 100$.
iii) $i = 0.05$

Calculate $P$.

26.17. [150-S87:23] $P^A$ is the net annual premium for a fully discrete whole life insurance of 1 calculated using mortality table $A$ and interest rate $i$.

$P^B$ is the net annual premium for a fully discrete whole life insurance of 1 calculated using mortality table $B$ and interest rate $i$.

For all ages, the probability of survival from age $x$ to age $x + 1$ has the following relationship: $p_x^A = (1 + c)p_x^B$, where the superscript identifies the table.

Determine an expression for $P^A - P^B$ in terms of functions based on table $B$.

(A) $A_{x}$ (at interest $i$) $- A_{x}$ (at interest $(i - c) / (1 + c)$)
(B) $A_{x}$ (at interest $(i - c) / (1 + c)$) $- A_{x}$ (at interest $i$)
(C) $1 / \bar{a}_x$ (at interest $i$) $- 1 / \bar{a}_x$ (at interest $(i - c) / (1 + c)$)
(D) $1 / \bar{a}_x$ (at interest $(i - c) / (1 + c)$) $- 1 / \bar{a}_x$ (at interest $i$)
(E) $P_{x}$ (at interest $i$) $- P_{x}$ (at interest $(i - c) / (1 + c)$)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 574 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.18. [150-F87:3] You are given:

i) The annual net premium for a 20-pay annual whole life on (25) is 0.046.
ii) The annual net premium for a 20-year annual endowment insurance on (25) is 0.064.
iii) $A_{45} = 0.640$

Calculate the annual net premium for a 20-year annual term insurance on (25).

(A) 0.008
(B) 0.014
(C) 0.023
(D) 0.033
(E) 0.039

26.19. [150-S89:10] You are given:

i) The annual net premium for a 15-pay annual whole life on (30) is 0.030.
ii) The annual net premium for a 15-year annual endowment insurance on (30) is 0.046.
iii) The annual net premium for a 15-year annual term insurance on (30) is 0.006.

Calculate $A_{45}$.

(A) 0.462
(B) 0.600
(C) 0.692
(D) 0.785
(E) 0.900

26.20. [CAS4-S85:22] (2 points) Which of the following represents the annual net premium for an $n$-pay annual whole life insurance on $(x)$?

(A) $\frac{A_x}{1 - dA_{x:\overline{m}}}$
(B) $\frac{dA_x}{1 - A_{x:\overline{m}}}$
(C) $\frac{A_{x:\overline{m}}^1}{1 - dA_{x:\overline{m}}}$
(D) $\frac{dA_{x:\overline{m}}^1}{1 - A_{x:\overline{m}}}$
(E) $\frac{dA_x}{1 - A_{x:\overline{m}}^1}$

26.21. [CAS4-S86:23] (2 points) Given:

i) $A_{x} = 0.6$
ii) ${}_{n|}A_{x} = 0.4$
iii) $P_{x} = 0.1$
iv) $P_{x + n} = 0.2$

Calculate $P_{x:\overline{m}}^1$.

(A) Less than 0.06
(B) At least 0.06, but less than 0.07
(C) At least 0.07, but less than 0.08
(D) At least 0.08, but less than 0.09
(E) At least 0.09

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 575 -->

EXERCISES FOR LESSON 26
553

26.22. [CAS4-S87:22] (2 points) Which of the following statements are true?

(1)  $\frac{P_x(1 - A_x)}{A_x} = d$
(2)  $\frac{P_x}{A_x - P_x(1 - A_x)} = i$
(3)  $\frac{A_x - P_x(1 - A_x)}{A_x} = v$

(A) 1

(B) 1,2

(C) 1,3

(D) 2,3

(E) 1,2,3

26.23. [CAS3-F03:8] Given:

i)  $i = 6\%$
ii)  $10E_{40} = 0.540$
iii)  $1000A_{40} = 168$
iv)  $1000A_{50} = 264$

Calculate the annual net premium for a 10-payment annual whole life insurance of 1000 on (40).

(A) 21.53

(B) 21.88

(C) 22.19

(D) 22.51

(E) 22.83

26.24. Premiums are calculated using the equivalence principle. The annual net premium for a fully discrete whole life insurance of 1 on (20) is 0.023, based on  $p_{20} = 0.99$ .  $d = 0.05$ .

Determine the revised annual net premium if  $p_{20}$  is decreased to 0.98.

26.25. [3-F02:26] For a fully discrete whole life insurance of 1000 on (60), you are given

i)  $i = 0.05$
ii) Mortality follows the Standard Ultimate Life Table, except that there are extra mortality risks at age 60 such that  $q_{60} = 0.015$ .

Calculate the annual net premium for this insurance.

26.26. [M-F05:37] For a 10-payment, 20-year term insurance of 100,000 on Pat:

i) Death benefits are payable at the moment of death.
ii) Gross premiums of 1600 are payable annually at the beginning of each year for 10 years.
iii)  $i = 0.05$
iv)  $L$  is the loss random variable at the time of issue.

Calculate the minimum value of  $L$  as a function of the time of death of Pat.

(A)  $-21,000$

(B)  $-17,000$

(C)  $-13,000$

(D)  $-12,400$

(E)  $-12,000$

26.27. For a fully discrete 10-payment 20-year term insurance of 100,000 on (55):

i) Mortality follows the Standard Ultimate Life Table.
ii)  $i = 0.05$
iii)  $L$  is the loss random variable at the time of issue.

Calculate the gross premium  $G$  for which  $\mathbf{E}[L] = -G$ .

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 576 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.28. For a fully discrete whole life policy on (55),

i) $A_{55} = 0.4$
ii) The gross premium is 1200.
iii) $i = 0.05$
iv) The expected loss at issue is $-100$.

Determine the gross premium needed to make the expected loss at issue equal to $-200$.

26.29. [3-F02:11] For a fully discrete whole life insurance of 1000 on (60), the annual net premium was calculated using the following:

i) $i = 0.06$
ii) $q_{60} = 0.01376$
iii) $1000A_{60} = 369.33$
iv) $1000A_{61} = 383.00$

A particular insured is expected to experience a first-year mortality rate ten times the rate used to calculate the annual net premium. The expected mortality rates for all other years are the ones originally used.

Calculate the expected loss for this insured, based on the original net premium.

(A) 72
(B) 86
(C) 100
(D) 114
(E) 128

26.30. [150-F96:14] You are an actuary reviewing a tentative pricing calculation for a fully discrete whole life insurance of 1000 on (60). The tentative net premium seems surprisingly high. You discover that an incorrect value for $q_{60}$ was used.

You are given:

i) $i = 0.06$
ii) The incorrect value of $q_{60} = 0.10$ was used.
iii) Based on that incorrect value, $1000A_{60} = 405.54$.
iv) The correct value is $q_{60} = 0.01$.
v) For all other ages, the correct mortality rates were used.
vi) $L_{*}$ denotes the insurer's future loss random variable, assuming the tentative net premium is not corrected.

Calculate $\mathbf{E}[L^{*}]$.

(A) $-110$
(B) $-105$
(C) $-100$
(D) $-95$
(E) $-90$

Additional old SOA Exam LTAM questions: S21-1:B3(c), F21-A:9

Multiple choice sample questions: 6.13, 6.17

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 577 -->

EXERCISE SOLUTIONS FOR LESSON 26
555

# Solutions

26.1. Note that this is a whole life insurance since there is no survival past 3 years. We will use formula (26.2), although (26.1) could be used as well.

$$
\begin{array}{l}
A _ {0} = \sum_ {k = 1} ^ {3} \sum_{k = 1}^{k - 1} q _ {0} v ^ {k} \\
= \frac {1}{3} \sum_{k = 1}^{3} \frac {1}{1.05 ^ {k}} = 0.907749 \\
\end{array}
$$

$$
P _ {0} = \frac {d A _ {0}}{1 - A _ {0}} = \frac {(0.05 / 1.05) (0.907749)}{1 - 0.907749} = \boxed{0.468573} \tag{C}
$$

26.2. From $45,000 = 3000\bar{a}_{30}$, we get $\bar{a}_{30} = 15$.

From $3000\bar{a}_{30} = 2000\bar{a}_{30} + 1875_{10j}\bar{a}_{30}$ and $\bar{a}_{30} = 15$, we get $_{10j}\bar{a}_{30} = 15,000 / 1875 = 8$.

Then

$$
\bar {a} _ {30: \overline{10j}} = \bar {a} _ {30} - _ {10j} \bar {a} _ {30} = 15 - 8 = 7
$$

and the answer is $5000(7) = \$35,000$. (C)

26.3. This is semicontinuous: the death benefit is payable at the moment of death but the premiums are discrete. The expected present value of each insurance is

$$
\frac {\mu}{\mu + \delta} \left(1 - e ^ {- 10 (\mu + \delta)}\right)
$$

So the insurances on age 40 have present value $1000\left(\frac{0.04}{0.04 + 0.06}\right)(1 - e^{-1}) = 252.848$, and the insurances on age 50 have present value $1000\left(\frac{0.06}{0.06 + 0.06}\right)(1 - e^{-1.2}) = 349.403$. An annuity-due of 1 for two years and 0.5 for the third year imitates the premium pattern; the premiums are the first year premium times this pattern. This annuity-due has present value

$$
1 + v p _ {x} + 0.5 v ^ {2} _ {2} p _ {x}
$$

which is

$$
1 + e ^ {- 0.06} e ^ {- 0.04} + 0.5 e ^ {- 2 (0.06)} e ^ {- 2 (0.04)} = 2.314203
$$

for lives age 40 and

$$
1 + e ^ {- 0.06} e ^ {- 0.06} + 0.5 e ^ {- 2 (0.06)} e ^ {- 2 (0.06)} = 2.280234
$$

for lives age 50. Therefore, the first year premium is $252.848 / 2.314203 = 109.259$ for lives age 40 and $349.403 / 2.280234 = 153.231$ for lives age 50. Adding up,

$$
80(109.259) + 60(153.231) = \boxed{17,935} \tag{B}
$$

26.4. The continuous 4-year deferred insurance under uniform mortality is computed as

$$
_ {4j} \bar {A} _ {60} = e ^ {- 0.05(4)} \frac {\bar {a} _ {50}}{40} = \frac {e ^ {- 0.2} - e ^ {-2}}{40(0.05)} = 0.341698
$$

We need the 5-year annuity-due of premiums. For uniform mortality, it is easier to compute a 5-year endowment and then use the annuity-to-insurance formula. A 5-year discrete term insurance is, by the usual formula for the sum of a geometric progression,

$$
A _ {60: \overline{51}} ^ {1} = \frac {a _ {\overline{51}}}{40} = \frac {1 - e ^ {- 0.25}}{40 (e ^ {0.05} - 1)} = 0.107858
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 578 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

A 5-year pure endowment is

$$
{ } _ { 5 } p _ { 6 0 } e ^ { - 5 \delta } = \frac { 7 e ^ { - 0 . 2 5 } } { 8 } = 0 . 6 8 1 4 5 1
$$

So a discrete 5-year endowment is  $A_{60:51} = 0.107858 + 0.681451 = 0.78931$ . Using the annuity-to-insurance formula,

$$
\begin{array}{l} \bar {a} _ {6 0: \overline {{5 1}}} = \frac {1 - A _ {6 0 : \overline {{5 1}}}}{d} \\ d = 1 - v = 1 - e ^ {- 0. 0 5} = 1 - 0. 9 5 1 2 2 9 = 0. 0 4 8 7 7 1 \\ \end{array}
$$

$$
\bar {a} _ {6 0: \overline {{5 1}}} = \frac {1 - 0 . 7 8 9 3 1}{0 . 0 4 8 7 7 1} = 4. 3 2 0 1
$$

It follows that

$$
P = \frac {1 0 , 0 0 0 _ {4} | \bar {A} _ {6 0}}{\bar {a} _ {6 0 : \overline {{5}} |}} = \frac {3 , 4 1 6 . 9 8}{4 . 3 2 0 1} = \boxed {7 9 1} \quad (\mathbf {A})
$$

26.5. This can be treated as a sum of a 15-year level term insurance for 1000 and a 10-year level term insurance for 1000. Under uniform mortality, the expected present values of these are

$$
\begin{array}{l} A _ {5 0: \overline {{m}}} ^ {1} = \sum_ {t = 1} ^ {n} \frac {1}{\omega - 3 0} v ^ {t} = \frac {1}{7 0} a _ {\overline {{m}}} = \frac {1 - v ^ {*}}{7 0 i} \\ i = \frac {1}{0 . 9 5} - 1 = 0. 0 5 2 6 3 2 \\ \end{array}
$$

$$
\begin{array}{l} A _ {3 0: \overline {{1 0 1}}} ^ {1} = \frac {1 - 0 . 9 5 ^ {1 0}}{7 0 (0 . 0 5 2 6 3 2)} = 0. 1 0 8 9 1 4 \\ A _ {3 0: \overline {{1 5 1}}} ^ {1} = \frac {1 - 0 . 9 5 ^ {1 5}}{7 0 (0 . 0 5 2 6 3 2)} = 0. 1 4 5 6 7 8 \\ \end{array}
$$

So the expected present value of the insurance is  $1000(0.108914 + 0.145678) = 254.592$ .

To calculate the expected present value of the premium annuity, we know that with uniform mortality it is easier to calculate an endowment insurance and then convert it, especially since we've already calculated the term insurance! So

$$
\begin{array}{l} A _ {3 0: \overline {{1 5 1}}} = 0. 1 4 5 6 7 8 + _ {1 5} E _ {3 0} = 0. 1 4 5 6 7 8 + (0. 9 5 ^ {1 5}) \left(\frac {5 5}{7 0}\right) = 0. 5 0 9 6 9 3 \\ \bar {a} _ {3 0: \overline {{1 5 1}}} = \frac {1 - 0 . 5 0 9 6 9 3}{0 . 0 5} = 9. 8 0 6 1 4 7 \\ \end{array}
$$

The premium is  $254.592 / 9.806147 = \boxed{25.96}$ . (D)

26.6. The expected present value of one unit of the insurance is

$$
\frac {1}{3 0} \sum_ {k = 1} ^ {3 0} \left(\frac {1}{1 . 0 5}\right) ^ {k} = \frac {1 - (1 / 1 . 0 5) ^ {3 0}}{3 0 (0 . 0 5)} = 0. 5 1 2 4 1 5
$$

Notice that the present value of each premium is  $\pi$ , since the  $(1 + i)^{k}$  factor cancels the  $v^{k}$  discounting factor. The expected present value of the premiums is therefore  $(1 + e_{75})\pi_{0}$ , which under uniform mortality is

$$
(1 + \dot {e} _ {7 5} - 0. 5) \pi_ {0} = (0. 5 + (\omega - 7 5) / 2) \pi_ {0} = 1 5. 5 \pi_ {0}
$$

Setting these equal and multiplying by 1000 units,  $\pi_0 = 1000(0.512415) / 15.5 = \boxed{33.05903}$ . (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 579 -->

EXERCISE SOLUTIONS FOR LESSON 26
557

26.7. For a fully continuous insurance with constant force, $\bar{P}(\bar{A}_x) = \mu$. Since $q_x = 0.9/9 = 0.1$, $p_x = 0.9$, so $e^{-\mu} = 0.9$ and $\mu = -\ln 0.9 = 0.105361$. Therefore, $1000\bar{P}(\bar{A}_x) = 105.36$.

For the annual insurance, use formula (26.5).

$$
P_x = v q_x = \frac{0.1}{1.08}
$$

Therefore $1000P_x = 92.59$. The difference is $105.36 - 92.59 = \boxed{12.77}$. (C)

26.8. We need to back out $vp_x$. Equating the EPV of the net premiums to the EPV of the benefits, and using that $v = 1 - d = 0.94$,

$$
\begin{array}{l}
668 + 258vp_x = v(1000q_x + 1000vp_x) \\
= 940 - 1000vp_x + 1000v^2p_x \\
= 940 - 60vp_x \\
(258 + 60)vp_x = 940 - 668 \\
vp_x = 0.855346 \\
\end{array}
$$

The EPV of the level premiums is $1 + vp_x = 1.855346$. Using equation (26.3), the answer is

$$
P = 1000\left(\frac{1}{\bar{a}_{x:21}} - d\right) = 1000\left(\frac{1}{1.85534} - 0.06\right) = \boxed{478.98} \quad \text{(B)}
$$

26.9. We calculate $1 / \bar{a}_{x:201}$ from (i). Let $P_1, P_2$ and $P_3$ be the three premiums in (i), (ii), and (iii), and $P$ the premium we're calculating.

$$
\begin{array}{l}
0.0349 = P_1 = \frac{1}{\bar{a}_{x:201}} - d \\
\frac{1}{\bar{a}_{x:201}} = 0.0349 + \frac{0.05}{1.05} = 0.0825190 \\
\end{array}
$$

Now we use (iii):

$$
\begin{array}{l}
\bar{a}_x = \bar{a}_{x:201} + 201\bar{a}_x \\
\frac{\bar{a}_x}{\bar{a}_{x:201}} = 1 + P_3 \\
\frac{1 - A_x}{d\bar{a}_{x:201}} = 1.2087 \\
0.0825190 - P = 1.2087d \\
P = 0.0825190 - 0.0575571 = \boxed{0.0249619} \quad \text{(D)} \\
\end{array}
$$

(ii) is not needed. Interestingly, the official solution provided by the SOA used (ii), so the ones who wrote this question thought you needed it!

26.10. The expected present value of the death benefit is $1/1.05$ regardless of which year it is paid in, since it grows each year at $5\%$ and is then discounted at the same $5\%$.

The expected present value of the premiums, per 1 of initial premium, is $1 + 35 = 36$, since the present value of each premium payment is 1, and a premium payment is received for each full year of future lifetime, plus a payment at policy issue. Algebraically, let $\bar{a}$ be the expected present value of the premiums.

$$
\bar{a} = \sum_{t=0}^{\infty} {}_t p_{40} v^t (1.05)^t = 1 + e_{40} = 1 + 35 = 36
$$

The answer is therefore $1 / (1.05(36)) = \boxed{0.026455}$. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 580 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.11. Using the equivalence principle,

$$
1000A_{45} = 1000P_{45}\bar{a}_{45;\overline{151}} + \pi_{15}E_{45}\bar{a}_{60;\overline{151}}
$$

However, by the definition of $P_{45}$, it is also true that

$$
1000A_{45} = 1000P_{45}\bar{a}_{45} = 1000P_{45}\bar{a}_{45;\overline{151}} + 1000P_{4515}E_{45}\bar{a}_{60}
$$

Subtracting one of these from the other, we get

$$
\pi\bar{a}_{60;\overline{151}} = 1000P_{45}\bar{a}_{60}
$$

So let's calculate $1000P_{45}$ and then $\pi$.

$$
\begin{array}{l}
1000P_{45} = \frac{1000A_{45}}{\bar{a}_{45}} = \frac{1000(0.15161)}{17.8162} = 8.5097 \\
\bar{a}_{60;\overline{151}} = \bar{a}_{60} - _{15}E_{60}\bar{a}_{75} \\
= 14.9041 - _{5}E_{60} _{10}E_{65}(10.3178) \\
= 14.9041 - (0.76687)(0.55305)(10.3178) = 10.5281 \\
\end{array}
$$

$$
\pi = \frac{(8.5097)(14.9041)}{10.5281} = \boxed{12.0467}
$$

26.12. We're missing $_{10}E_{30}$, but can back it out from the annuity values.

$$
\begin{array}{l}
\bar{a}_{30;\overline{201}} = \bar{a}_{30;\overline{101}} + _{10}E_{30}\bar{a}_{40;\overline{101}} \\
15.0364 = 8.7201 + _{10}E_{30}(8.6602) \\
_{10}E_{30} = \frac{15.0364 - 8.7201}{8.6602} = 0.72935 \\
\end{array}
$$

We can now solve for $\pi$.

$$
\begin{array}{l}
\pi(8.7201 + 2(15.0364 - 8.7201)) = 16.66 + 2(0.72935)(32.61) \\
21.3527\pi = 64.2281 \\
\pi = \frac{64.2281}{21.3527} = \boxed{3.008} \quad \text{(B)}
\end{array}
$$

26.13. Let $P$ be the annual net premium. The equation for $P$ is

$$
P\bar{a}_{30;\overline{101}} = 1000A_{30} + P\left((IA)_{30;\overline{101}}^{1} + 10 \cdot _{10}A_{30}\right)
$$

Solving for $P$ immediately results in (E).

26.14. As is traditional on SOA exams, the last question (#40) is an easy one. All the data you need is given pretty clearly.

The present value of the premium annuity is $7.747\pi$. The basic death benefit's (not including refund of premium) present value is $1000A_{30} = 102$. The refund of premium is an increasing insurance for 10 years, and then levels off as an insurance of $10\pi$ afterwards, so its value is $(\pi)\left((IA)_{30;\overline{101}}^{1} + 10_{10}A_{30}\right) = \pi(0.078 + 0.88) = 0.958\pi$. Equating the premiums and benefits:

$$
\begin{array}{l}
7.747\pi = 102 + 0.958\pi \\
\pi = \frac{102}{6.789} = \boxed{15.0243} \quad \text{(B)} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 581 -->

EXERCISE SOLUTIONS FOR LESSON 26
559

26.15. Let $P$ be the annual net premium. The present value of the death benefit is $1000A_{35} + P(IA)_{35} = 428.98 + 6.16761P$. The present value of the premiums is

$$
P \bar{a}_{35} = P \left(\frac{1 - A_{35}}{d}\right) = P \left(\frac{(1 - 0.42898)(1.05)}{0.05}\right) = 11.99142P
$$

Equating death benefits and premiums.

$$
\begin{array}{l}
428.98 + 6.16761P = 11.99142P \\
P = \frac{428.98}{5.82381} = \boxed{73.6597} \tag{A}
\end{array}
$$

26.16. The equivalence principle equation is

$$
P \bar{a}_{20:\overline{101}} = P(IA)_{20:\overline{101}}^1 + 1000_{10} \bar{a}_{20} \tag{*}
$$

Let's calculate the annuities.

$$
\begin{array}{l}
A_{20:\overline{101}} = \frac{a_{\overline{101}}}{80} + {}_{10}P_{20}v^{10} = \frac{1 - (1/1.05^{10})}{80(0.05)} + \frac{7/8}{1.05^{10}} = 0.096522 + 0.537174 = 0.633696 \\
\bar{a}_{20:\overline{101}} = \frac{1 - 0.633696}{0.05/1.05} = 7.692389 \\
A_{30} = \frac{a_{7\overline{10}}}{70} = \frac{1 - (1/1.05^{70})}{70(0.05)} = 0.276324 \\
{}_{10}\bar{a}_{20} = {}_{10}E_{20}\bar{a}_{30} = 0.537174 \left(\frac{1 - 0.276324}{0.05/1.05}\right) = 8.163541 \\
\end{array}
$$

The increasing insurance under uniform mortality is a 10-year increasing annuity divided by 80.

$$
(IA)_{20:\overline{101}}^1 = \frac{1}{80} \sum_{k=1}^{10} kv^k = \frac{(Ia)_{\overline{101}}}{80} = \frac{\bar{a}_{\overline{101}} - 10/1.05^{10}}{80(0.05)} = \frac{8.107822 - 6.139133}{4} = 0.492172
$$

Substituting into $(^{*})$,

$$
\begin{array}{l}
7.692389P = 0.492172P + 8163.541 \\
P = \frac{8163.541}{7.692389 - 0.492172} = \boxed{1133.79} \\
\end{array}
$$

26.17. The most promising formula for premium is $P = 1 / \bar{a}_x - d$, since the $d$'s will cancel out when we take the difference of the two premiums. Then $P^B = 1 / \bar{a}_x - d$, and

$$
\begin{array}{l}
\bar{a}_x^A = \sum_{k=0}^{\infty} {}_{k}P_x^A v^k \\
= \sum_{k=0}^{\infty} {}_{k}P_x^B \left((1 + c)v\right)^k \\
\left((1 + c)v\right)^k = \left(\frac{1}{(1 + i)/(1 + c)}\right)^k \\
= \left(\frac{1}{1 + (i - c)/(1 + c)}\right)^k \\
\end{array}
$$

So $\bar{a}_x^A$ is an $\bar{a}_x$ on table B with interest rate $(i - c)/(1 + c)$. Answer (D) follows.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 582 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.18. We'll use International Actuarial Notation for the premiums.

Use the insurance recursion formula

$$
A_{25} = A_{25:20} - 20E_{25} + 20E_{25}A_{45}
$$

Divide through by $\tilde{a}_{25:20}$ to obtain premiums.

$$
\begin{array}{l}
20P_{25} = P_{25:20} - P_{25:20}(1 - A_{45}) \\
0.046 = 0.064 - P_{25:20}(1 - 0.640) \\
P_{25:20} = 0.05 \\
P_{25:20} = 0.064 - 0.05 = \boxed{0.014} \quad \text{(B)}
\end{array}
$$

26.19. Use International Actuarial Notation for the premiums. As in the previous question, use the insurance recursion formula.

$$
A_{30} = A_{30:15} + 15E_{30}A_{45}
$$

Divide both sides by $\tilde{a}_{30:15}$.

$$
\begin{array}{l}
15P_{30} = P_{30:15} + (P_{30:15} - P_{30:15})A_{45} \\
0.030 = 0.006 + (0.046 - 0.006)A_{45} \\
A_{45} = \boxed{0.600} \quad \text{(B)}
\end{array}
$$

26.20. Let $P$ be the premium of the question.

$$
P = \frac{A_x}{\tilde{a}_{x:m}} = \frac{dA_x}{1 - A_{x:m}} \quad \text{(B)}
$$

26.21. The premium we seek is $P_{x:m}^{1} = A_{x:m}^{1} / \tilde{a}_{x:m}$. The numerator is $A_{x:m}^{1} = A_{x - n}|A_{x} = 0.6 - 0.4 = 0.2$. We need to calculate $\tilde{a}_{x:m}$, which is the denominator.

$$
\begin{array}{l}
P_{x+n} = \frac{A_{x+n}}{\tilde{a}_{x+n}} = \frac{n|A_{x}/nE_{x}}{n|\tilde{a}_{x}/nE_{x}} = \frac{n|A_{x}}{n|\tilde{a}_{x}} \\
0.2 = \frac{0.4}{n|\tilde{a}_{x}} \\
n|\tilde{a}_{x} = 2 \\
\tilde{a}_{x} = \frac{A_{x}}{P_{x}} = \frac{0.6}{0.1} = 6 \\
\tilde{a}_{x} = \tilde{a}_{x:m} + n|\tilde{a}_{x} \\
6 = \tilde{a}_{x:m} + 2 \\
\tilde{a}_{x:m} = 4 \\
P_{x:m}^{1} = \frac{A_{x:m}^{1}}{\tilde{a}_{x:m}} = \frac{0.2}{4} = \boxed{0.05} \quad \text{(A)}
\end{array}
$$

26.22. Use $P_{x} = dA_{x}/(1 - A_{x})$ to expand $P$ in all of these. (1) follows immediately. For (2):

$$
\begin{array}{l}
\frac{P_{x}}{A_{x} - P_{x}(1 - A_{x})} = \frac{dA_{x}}{(1 - A_{x})(A_{x} - dA_{x})} \\
= \frac{d}{(1 - A_{x})v} = \frac{i}{1 - A_{x}}
\end{array}
$$

So (2) is false. For (3):

$$
\frac{A_{x} - P_{x}(1 - A_{x})}{A_{x}} = \frac{A_{x} - dA_{x}}{A_{x}} = v
$$

so (3) is true. (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 583 -->

EXERCISE SOLUTIONS FOR LESSON 26
561

26.23. The premium $P = 1000A_{40} / \bar{a}_{40;\overline{101}}$. We need $\bar{a}_{40;\overline{101}}$. We get this from $A_{40;\overline{101}}$

$$
\begin{array}{l}
A_{40;\overline{101}} = A_{40} - 10E_{40} A_{50} + 10E_{40} \\
= 0.168 - 0.54(0.264) + 0.54 = 0.56544
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{40;\overline{101}} = \frac{1 - A_{40;\overline{101}}}{d} \\
= \frac{(1 - 0.56544)(1.06)}{0.06} = 7.67723
\end{array}
$$

$$
P = \frac{168}{7.67723} = \boxed{21.8829} \quad \text{(B)}
$$

26.24. Let $P$ be the original premium. Since $P = 1 / \bar{a}_{20} - d$,

$$
\begin{array}{l}
0.023 = \frac{1}{\bar{a}_{20}} - 0.05 \\
0.073 = \frac{1}{\bar{a}_{20}} \\
\bar{a}_{20} = \frac{1}{0.073} = 13.69863
\end{array}
$$

Using primes for the revised mortality rate,

$$
\begin{array}{l}
\bar{a}_{20} = 1 + v p_{20} \bar{a}_{21} \\
\bar{a}_{20}' = 1 + v(0.98) \left( \frac{13.69863 - 1}{0.99v} \right) = 13.57036
\end{array}
$$

The answer is

$$
P' = \frac{1}{13.57036} - 0.05 = \boxed{0.02369}
$$

26.25. The fastest way to do this is to use annuities rather than insurances (although using insurances doesn't take too long either). We'll use primes for the special actuarial functions with this mortality. The annuity recursive formula is equation (23.1) on page 491:

$$
\bar{a}_{60}' = 1 + v p_{60} \bar{a}_{61} = 1 + \left( \frac{0.985}{1.05} \right) (14.6491) = 14.7423
$$

The premium is then

$$
1000 \left( \frac{1}{\bar{a}_{60}'} - d \right) = 1000 \left( \frac{1}{14.7423} - \frac{0.05}{1.05} \right) = \boxed{20.21}
$$

If you prefer to use insurances, you would use the recursive formula for insurances, equation (17.1). Then

$$
A_{60}' = v q_{60} + v p_{60} A_{61} = \frac{0.015}{1.05} + \frac{0.985(0.30243)}{1.05} = 0.29799
$$

The premium is then

$$
1000 \left( \frac{d A_{60}'}{1 - A_{60}'} \right) = 1000 \left( \frac{0.05(0.29799)}{1.05(1 - 0.29799)} \right) = \boxed{20.21}
$$

26.26. The minimum value of future loss is if death occurs after 20 years. Then the insurance company receives 10 payments of 1600 without paying anything, so the loss is

$$
-1600 \bar{a}_{\overline{101}} = -1600 \left( \frac{1 - (1/1.05)^{10}}{0.05/1.05} \right) = -1600(8.10782) = \boxed{-12,973} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 584 -->

26. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 2

26.27. We want $100,000A_{55: \overline{50}}^1 - G\bar{a}_{55: \overline{10}} = -G$, or

$$
G = \frac{100,000A_{55: \overline{50}}^1}{\bar{a}_{55: \overline{10}} - 1}
$$

$$
A_{55: \overline{50}}^1 = A_{55: \overline{50}} - 20E_{55} = 0.06830
$$

$$
\bar{a}_{55: \overline{10}} = 8.0192
$$

$$
G = \frac{6,830}{8.0192 - 1} = \boxed{973.05}
$$

26.28. The expected loss at issue is $bA_{55} - G\bar{a}_{55}$, so we need to increase $G$ by $100 / \bar{a}_{55}$.

$$
\bar{a}_{55} = \frac{1 - 0.4}{0.05 / 1.05} = 12.6
$$

The revised gross premium is $1200 + 100 / 12.6 = \boxed{1207.94}$.

26.29. Let's use primes for the special functions for this particular insured. We use the recursive formula, equation (17.1) on page 349, to get the revised $A_{60}^{\prime}$.

$$
\begin{array}{l}
A_{60}^{\prime} = v q_{60}^{\prime} + v p_{60}^{\prime} A_{61} \\
= \frac{0.1376}{1.06} + \left(\frac{0.8624}{1.06}\right) 0.383 = 0.44141 \\
\end{array}
$$

The revised annuity (which we'll need for the premiums) is

$$
\bar{a}_{60}^{\prime} = \frac{1 - A_{60}^{\prime}}{d} = \frac{1.06(1 - 0.44141)}{0.06} = 9.86835
$$

The premium we are charging is based on the regular (unprimed) functions:

$$
P = \frac{1000dA_{60}}{1 - A_{60}} = \frac{0.06(369.33)}{1.06(1 - 0.36933)} = 33.14804
$$

The expected value of the loss is therefore

$$
\mathbf{E}[L] = 1000A_{60}^{\prime} - P \bar{a}_{60}^{\prime} = 441.41 - 33.14804(9.86835) = \boxed{114.298} \quad (\mathbf{D})
$$

26.30. We use the recursive formula for $A_x$, (17.1) on page 349, to get the corrected value which we'll call $A_{60}^c$.

$$
\begin{array}{l}
A_{60} = \frac{0.1 + 0.9A_{61}}{1.06} \\
A_{60}^c = \frac{0.01 + 0.99A_{61}}{1.06} \\
= \frac{0.01 + \left(\frac{0.99}{0.9}\right)(1.06(0.40554) - 0.1)}{1.06} = 0.35175 \\
\end{array}
$$

The premium we're charging is

$$
P = \frac{1000dA_{60}}{1 - A_{60}} = \frac{(0.06)(405.54)}{1.06(1 - 0.40554)} = 38.615.
$$

Therefore

$$
\begin{array}{l}
\mathbf{E}[L^*] = 1000A_{60}^c - P \left(\frac{1 - A_{60}^c}{d}\right) \\
= 1000(0.35175) - 38.615 \left(\frac{(1 - 0.35175)(1.06)}{0.06}\right) = \boxed{-90.478} \quad (\mathbf{E})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 585 -->

QUIZ SOLUTIONS FOR LESSON 26
563

# Quiz Solutions

26-1. Using the usual formulas for the net single premiums under constant force,

$$
\bar{A}_x = \frac{\mu}{\mu + \delta} = \frac{0.01}{0.05} = 0.2
$$

$$
\bar{a}_x = \frac{1 + i}{q + i} = \frac{e^{0.04}}{1 - e^{-0.01} + e^{0.04} - 1} = 20.50417
$$

$$
P = \frac{0.2}{20.50417} = \boxed{0.009754}
$$

26-2. Clearly the premium given in this question is not the net premium.

The future loss is

$$
1000A_{45} - 24\bar{a}_{45} = 1000A_{45} - 24\left(\frac{1 - A_{45}}{d}\right) = \left(1000 + \frac{24}{0.04}\right)A_{45} - \frac{24}{0.04} = 1600A_{45} - 600
$$

Setting this equal to $-20$, $A_{45} = 580/1600 = 0.3625$. Using insurance recursion, equation (17.1),

$$
A_{45} = v q_{45} + v p_{45} A_{46}
$$

$$
0.3625 = 0.96(0.01 + 0.99A_{46})
$$

$$
A_{46} = \frac{0.3625/0.96 - 0.01}{0.99} = 0.371317
$$

Setting the future loss equal to $-20$ for age 46 and solving for the premium $P$,

$$
1000(0.371317) - P\left(\frac{1 - 0.371317}{0.04}\right) = -20
$$

$$
P = \frac{20 + 371.317}{(1 - 0.371317)/0.04} = \frac{391.317}{15.71707} = \boxed{24.90}
$$

![img-0.jpeg](_assets/Lesson 26 - Premiums - Net Premiums for Discrete Insurances—Part 2/p585-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 586 -->

^{}[]
