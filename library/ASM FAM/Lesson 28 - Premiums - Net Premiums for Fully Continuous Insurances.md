<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 28 Premiums: Net Premiums for Fully Continuous Insurances -->



<!-- page 597 -->

# Lesson 28

## Premiums: Net Premiums for Fully Continuous Insurances

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 6.1–6.4.1

This lesson discusses continuous premiums for continuous insurances, or *fully continuous insurances*. A *fully continuous* insurance is defined as an insurance funded with continuous premiums and paying a benefit at the moment of death. A fully continuous annuity is a continuous annuity that is funded with continuous premiums.

For whole life insurance on $(x)$, $P = \tilde{A}_x / \tilde{a}_x$. As with fully discrete insurances, formulas (20.2) and (20.3) allow expressing the premium in terms of $\tilde{a}_x$ or $\tilde{A}_x$ alone:

$$
P = \frac{1 - \delta \tilde{a}_x}{\tilde{a}_x} = \frac{1}{\tilde{a}_x} - \delta \tag{28.1}
$$

$$
P = \frac{\tilde{A}_x}{(1 - \tilde{A}_x) / \delta} = \frac{\delta \tilde{A}_x}{1 - \tilde{A}_x} \tag{28.2}
$$

For an $n$-year endowment insurance on $(x)$, $P = \tilde{A}_{x:\mathfrak{m}} / \tilde{a}_{x:\mathfrak{m}}$. Formulas (20.8) and (20.9) allow expressing the premium in terms of $\tilde{a}_{x:\mathfrak{m}}$ or $\tilde{A}_{x:\mathfrak{m}}$ alone:

$$
P = \frac{1}{\tilde{a}_{x:\mathfrak{m}}} - \delta \tag{28.3}
$$

$$
P = \frac{\delta \tilde{A}_{x:\mathfrak{m}}}{1 - \tilde{A}_{x:\mathfrak{m}}} \tag{28.4}
$$

**EXAMPLE 28A** For a fully continuous whole life insurance on (40) of 1, you are given:

i) Mortality is uniformly distributed with $\omega = 120$.
ii) Premiums are payable for life.
iii) $\delta = 0.05$

Calculate the annual net premium for the insurance.

**SOLUTION:** Calculating EPV’s of insurances under uniform survival is easier than calculating EPV’s of annuities, so we’ll use formula (28.2).

$$
\tilde{A}_{40} = \frac{\tilde{a}_{\text{SM}}}{80} = \frac{1 - e^{-0.05(80)}}{80(0.05)} = 0.245421
$$

$$
P = \frac{\delta \tilde{A}_{40}}{1 - \tilde{A}_{40}} = \frac{0.05(0.245421)}{1 - 0.245421} = \boxed{0.016262}
$$

![img-0.jpeg](_assets/Lesson 28 - Premiums - Net Premiums for Fully Continuous Insurances/p597-i0-img-0.jpeg)

**Quiz 28-1** For a fully continuous 20-year term insurance on (50) with unit face amount, you are given:

i) Premiums are payable for the entire duration of the policy.
ii) $\mu_{50 + t} = 1 / (50 - t)$.
iii) $\delta = 0.03$

Calculate the annual net premium for the term insurance.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 598 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

When the force of mortality is constant, there is a simple formula for the premium of whole life and term insurances.

**EXAMPLE 28B** For fully continuous insurances of 1, you are given:

i) Premiums are payable for life.
ii) The force of mortality, $\mu$, is constant.
iii) The force of interest is $\delta$.

Calculate the net premium for (a) whole life insurance and (b) $n$-year term insurance.

**SOLUTION**: For whole life insurance, $\tilde{A}_x = \mu / (\mu + \delta)$ and $\tilde{a}_x = 1 / (\mu + \delta)$, so $P = \boxed{\mu}$. For term insurance, $\tilde{A}_{1:m}^1 = \mu \left(1 - e^{-n(\mu + \delta)}\right) / (\mu + \delta)$ and $\tilde{a}_{x:m} = \left(1 - e^{-n(\mu + \delta)}\right) / (\mu + \delta)$, so once again the premium is $\boxed{\mu}$.

Both of these results are logical. With constant force of mortality, the system has no memory. Thus the net premium for an insurance with no endowment benefit is the current mortality cost.

![img-1.jpeg](_assets/Lesson 28 - Premiums - Net Premiums for Fully Continuous Insurances/p598-i0-img-1.jpeg)

**Quiz 28-2** You are given:

i) $\mu = 0.02$
ii) $\delta = 0.04$

Calculate the annual net premium for a fully continuous 20-year endowment insurance of 1.

Sometimes premiums are only payable for a limited period, as in the following example.

**EXAMPLE 28C** For a fully continuous whole life insurance of 1 on (50), premiums are payable for at most 20 years. You are given:

i) $\mu = 0.01$
ii) $\delta = 0.04$

Calculate the annual net premium.

**SOLUTION**: The equivalence principle gives $\tilde{A}_{50} = P\tilde{a}_{50:50}$. Using the usual constant force formulas for $\tilde{A}_{50}$ and $\tilde{a}_{50:50}$:

$$
\begin{array}{l}
\tilde{A}_{50} = \frac{\mu}{\mu + \delta} = 0.2 \\
\tilde{a}_{50:50} = \frac{1 - e^{-20(\mu + \delta)}}{\mu + \delta} = \frac{0.632121}{0.05} = 12.6424 \\
P = \frac{0.2}{12.6424} = \boxed{0.01582}
\end{array}
$$

**EXAMPLE 28D** Kevin, age 55, is purchasing a fully continuous whole life annuity that will pay 1000 per year starting at age 65. He will pay continuous premiums starting immediately for 10 years.

You are given:

i) $\mu = 0.01$
ii) $\delta = 0.05$

Calculate the premium determined by the equivalence principle.

**SOLUTION**: One unit of the deferred whole life annuity has EPV $e^{-10(0.06)} / 0.06 = 9.14686$. A 10-year temporary life annuity has EPV $(1 - e^{-10(0.06)}) / 0.06 = 7.51981$. Therefore, the net premium is the quotient, or $1000(9.14686) / 7.51981 = 1216.37$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 599 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES
577

EXAMPLE 28E
A special fully continuous whole life insurance pays a benefit of 1000 plus a refund of all premiums without interest at the moment of death. You are given:

i) $\mu = 0.01$
ii) $\delta = 0.05$

Calculate the annual net premium.

SOLUTION: If $P$ is the premium, the expected present value of the premiums is $P\bar{a}_x$. The expected present value of the benefits is $1000\bar{A}_x + P(\bar{I}\bar{A})_x$, since the refund of premiums is an increasing insurance that increases at the rate of $P$ per year. As usual, $\bar{A}_x = \mu / (\mu + \delta) = 1/6$. By formula (17.7),

$$
(\bar {I} \bar {A}) _ {x} = \frac {\mu}{(\mu + \delta) ^ {2}} = \frac {0 . 0 1}{0 . 0 6 ^ {2}} = \frac {2 5}{9}
$$

Therefore, the expected present value of the benefits is

$$
\frac {1 0 0 0}{6} + \frac {2 5 P}{9}
$$

The expected present value of the premiums is

$$
P \bar {a} _ {x} = \frac {P}{0 . 0 1 + 0 . 0 5} = \frac {5 0 P}{3}
$$

We equate the EPV of the benefits and EPV of the premiums and solve for $P$:

$$
\begin{array}{l} \frac {1 0 0 0}{6} + \frac {2 5 P}{9} = \frac {5 0 P}{3} \\ \frac {1 2 5 P}{9} = \frac {1 0 0 0}{6} \\ P = \boxed {1 2} \\ \end{array}
$$

Expected future loss for a fully continuous insurance is $A - Pa$. We can develop special formulas for expected future loss of whole life insurance that are similar to the formulas developed for fully discrete insurances, (26.6) and (26.7):

$$
_ {0} L = v ^ {T _ {s}} \left(b + \frac {\pi}{\delta}\right) - \frac {\pi}{\delta} \tag {28.5}
$$

$$
\mathbf {E} [ _ {0} L ] = \bar {A} _ {x} \left(b + \frac {\pi}{\delta}\right) - \frac {\pi}{\delta} \tag {28.6}
$$

and similar formulas can be developed for endowment insurances.

EXAMPLE 28F
For a fully continuous whole life insurance, the force of mortality is constant.

Determine the annual gross premium so that the expected value of the net future loss will be $l$.

SOLUTION: The expected future loss for a fully continuous whole life insurance with constant force of mortality $\mu$ with premium $P$ is

$$
\mathbf {E} [ _ {0} L ] = \frac {\mu}{\mu + \delta} - \frac {P}{\mu + \delta}
$$

Setting this equal to $l$, we get

$$
\begin{array}{l} \mu - P = l (\mu + \delta) \\ P = \boxed {\mu - l (\mu + \delta)} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 600 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

Table 28.1: Summary of formulas for this lesson

|  For whole life: |   |
| --- | --- |
|  P(˜Ax) = 1/˜ax - δ | (28.1)  |
|  P(˜Ax) = δ˜Ax/1 -˜Ax | (28.2)  |
|  For n-year endowment insurance: |   |
|  P(˜Ax:n) = 1/˜a x:n - δ | (28.3)  |
|  P(˜Ax:n) = δ˜A x:n/1 -˜A x:n | (28.4)  |
|  For constant force of mortality: |   |
|  The net premiums for fully continuous whole life and fully continuous term are equal to μ. |   |
|  Future loss formulas for whole life with face amount b: |   |
|  0L = vTx(b + π/δ) - π/δ | (28.5)  |
|  E[0L] = Ax(b + π/δ) - π/δ | (28.6)  |
|  Similar formulas are available for endowment insurances. |   |

![img-2.jpeg](_assets/Lesson 28 - Premiums - Net Premiums for Fully Continuous Insurances/p600-i0-img-2.jpeg)

Questions using constant force of mortality were common on exams before 2012 but are not common now. Despite the large number of exercises in this lesson in which you'll find the constant force formulas useful, don't expect too many questions using those formulas on your exam.

# Exercises

# Net premiums for fully continuous insurances

28.1. For a 10-year deferred fully continuous whole life insurance of 1000:

i)  $\mu = 0.04$
ii)  $\delta = 0.02$
iii) Premiums are payable for life.
iv) The premium is determined by the equivalence principle.

Calculate the net future loss at issue if the policyholder dies at the end of 20 years.

28.2. [150-82-94:1] For a fully continuous 2-year deferred whole life insurance of 1 on  $(x)$ , you are given:

i)  $\delta = 0.05$
ii)  $\mu_{x + t} = 0.15, t \geq 0$

Calculate the fully continuous net premium,  $\sum_{x}\bar{A}_{x} / \bar{a}_{x}$

(A) 0.031

(B) 0.041

(C) 0.101

(D) 0.123

(E) 0.150

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 601 -->

EXERCISES FOR LESSON 28
579

28.3. [CAS4A-F93:15] (2 points) An insured, age 25, purchases a 10-year continuous payment, continuous whole life insurance policy with a benefit of 1. You are given that the insured is subject to a constant force of mortality equal to 0.025 and a constant force of interest equal to 0.075.

Determine the net annual premium for this policy.

(A) Less than 0.050
(B) At least 0.050, but less than 0.150
(C) At least 0.150, but less than 0.250
(D) At least 0.250, but less than 0.350
(E) At least 0.350

28.4. [150-S89:29] You are given:

i) Fully continuous whole life insurances of 1 are issued to both Matthew and Zachary.
ii) Fully continuous net level annual premiums for each insurance are determined in accordance with the equivalence principle.
iii) Matthew is subject to a constant force of mortality $\mu_1$.
iv) Because of his hanggliding hobby, Zachary is subject to a constant force of mortality $\mu_1 + \mu_2$.
v) The force of interest is $\delta$ for both insurances.

Determine the excess of Zachary's premium over Matthew's premium.

(A) $\mu_1$
(B) $\mu_2$
(C) $\mu_1 - \mu_2$
(D) $\frac{\delta\mu_2}{(\mu_1 + \mu_2 + \delta)(\mu_1 + \delta)}$
(E) $\frac{\mu_1\mu_2 + \mu_2^2 - \delta\mu_1}{(\mu_1 + \mu_2)(\mu_1 + \mu_2 + \delta)}$

28.5. [CAS4A-S92:21] (2 points) For a fully continuous 2 year term insurance on (80), you are given:

i) The benefit is 1000.
ii) $\mu = 0.4$
iii) $\delta = 0.1$
iv) The premium is calculated using the equivalence principle.

Determine the annual net premium.

(A) Less than 275
(B) At least 275, but less than 325
(C) At least 325, but less than 375
(D) At least 375, but less than 425
(E) At least 425

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 602 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

28.6. [CAS4A-F97:14] (2 points) A person age 25 is subject to a constant force of mortality, $\mu = 0.03$. This person wishes to purchase a 10-year endowment insurance with a benefit of $10,000, payable at the moment of death. $\delta = 0.07$

Using the equivalence principle, determine the continuous net annual premium.

(A) Less than $825
(B) At least $825, but less than $850
(C) At least $850, but less than $875
(D) At least $875, but less than $900
(E) At least $900

28.7. [CAS4A-S99:19] (2 points) Calculate the annual net premium for a fully continuous, instantaneously increasing whole life insurance with benefit $b_{t} = t$, assuming premiums are level and fully continuous. Assume $\mu_{x + t} = \mu$ and $\delta_t = \delta$ for all $t\geq 0$.

(A) $\mu$
(B) $\mu / (\mu + \delta)$
(C) $\mu / (\mu + \delta)^2$
(D) $\mu^2$
(E) None of the above

Use the following information for questions 28.8 and 28.9:

You are given:

i) Premiums are calculated using the equivalence principle.
ii) $\mu = \begin{cases} 0.01 &amp; 0 \leq t \leq 10 \\ 0.02 &amp; t > 10 \end{cases}$
iii) $\delta = 0.05$

28.8. Calculate the annual net premium for a fully continuous whole life insurance.
28.9. Calculate the annual net premium for a fully continuous 15-year endowment insurance.

28.10. For a fully continuous whole life insurance on $(x)$:

i) The death benefit is $1000(1.025^{K_x})$.
ii) $\delta = 0.05$
iii) $\mu = 0.02$
iv) Level premiums are determined using the equivalence principle.

Determine the annual net premium.

28.11. You are given:

i) Premiums are calculated using the equivalence principle and are continuous.
ii) $\mu_{x} = 1 / (100 - x)$
iii) $\delta = 0.05$

Calculate the 10-year annual net premium for a 10-year deferred fully continuous life annuity of 1 per year on (55).

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 603 -->

EXERCISES FOR LESSON 28
581

28.12. For a special fully continuous 2-year endowment insurance on (80):

i) The benefit is 10,000 if death occurs in the first year and 15,000 if death occurs in the second year.
ii) The pure endowment benefit is 15,000.
iii) Premiums are level.
iv) $q_{80} = 0.2$ and $1/4q_{80} = 0.4$
v) Deaths are uniformly distributed between integral ages.
vi) $\delta = 0.05$

Calculate the annual net premium.

28.13. [CAS4A-S95:10] (2 points) A life, aged 35, purchases a whole life insurance policy with a benefit of $10 payable immediately upon death. Premiums are paid continuously for life.

The mortality for the life is uniform with $l_{x} = 100 - x$. The effective interest rate is $6\%$.

Assume that there are no expenses.

Determine the continuous annual premium for the insurer to have an expected loss of 0.

(A) Less than 0.22
(B) At least 0.22, but less than 0.28
(C) At least 0.28, but less than 0.34
(D) At least 0.34, but less than 0.40
(E) At least 0.40

28.14. [CAS4A-S97:6] (2 points) For a life age 50, mortality is uniformly distributed with $\omega = 100$. This life purchases a fully continuous $100,000 10-year term life insurance policy with level annual premiums determined by the equivalence principle. $\delta = 0.08$.

Calculate the net premium.

(A) Less than $2,000
(B) At least $2,000, but less than $2,500
(C) At least $2,500, but less than $3,000
(D) At least $3,000, but less than $3,500
(E) At least $3,500

28.15. [4-S86:30] $\tilde{P} (\tilde{A}_x)$ is the net premium for a fully continuous whole life insurance on $(x)$.

A special fully continuous whole life insurance is issued to $(x)$ with annual premium $\tilde{P} (\tilde{A}_x) + K$. On the death of $(x)$, the benefit is 1 plus the sum of the premiums paid.

Determine $K$.

(A) $\frac{\tilde{P}(\tilde{A}_x)(\tilde{I}\tilde{A})_x}{\delta(\tilde{a}_x - (\tilde{I}\tilde{A})_x)}$
(B) $\frac{\tilde{P}(\tilde{A}_x)}{\delta} \cdot \frac{\tilde{a}_x - (\tilde{I}\tilde{a})_x}{(\tilde{I}\tilde{a})_x}$
(C) $\frac{\tilde{A}_x}{\tilde{a}_x - (\tilde{I}\tilde{A})_x}$
(D) $\frac{\tilde{P}(\tilde{A}_x)}{(\tilde{I}\tilde{a})_x - \tilde{a}_x}$
(E) $\frac{\tilde{P}(\tilde{A}_x)(\tilde{I}\tilde{A})_x}{\tilde{a}_x - (\tilde{I}\tilde{A})_x}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 604 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

28.16. [CAS4A-S98:19] (2 points) A person age 30 wishes to purchase a 20-year endowment policy with a benefit of $100,000. The premiums are fully continuous and the benefit is payable at the moment of death.

Assume that the force of interest is constant $\delta = 0.06$, and the net single premium for a 20-year endowment policy with a benefit of $1 payable at the moment of death for the same person is 0.125.

Determine the continuous net annual premium for this endowment.

(A) Less than $600
(B) At least $600, but less than $675
(C) At least $675, but less than $750
(D) At least $750, but less than $825
(E) At least $825

28.17. [CAS4A-F92:9] (1 point) You are given the following:

i) $\tilde{A}_x = 0.40$
ii) $\delta = 0.06$

Determine the annual net premium for a fully continuous whole life insurance on $(x)$.

(A) Less than 0.036
(B) At least 0.036, but less than 0.037
(C) At least 0.037, but less than 0.038
(D) At least 0.038, but less than 0.039
(E) At least 0.039

28.18. For a fully continuous 20-year term life insurance on $(x)$ with face amount 1000, you are given:

i) The net single premium is 150.
ii) The annual net premium is 15.15.
iii) $\delta = 0.06$

Determine $_{20}p_x$.

28.19. [3-S00:35] The distribution of Jack's future lifetime is a two-point mixture:

i) With probability 0.60, Jack's future lifetime follows the Standard Ultimate Life Table, with deaths uniformly distributed over each year of age.
ii) With probability 0.40, Jack's future lifetime follows a constant force of mortality with $\mu = 0.02$.

A fully continuous whole life insurance of 1000 is issued on Jack at age 62.

Calculate the net premium for this insurance at $i = 0.05$.

28.20. For a fully continuous whole life insurance of 1000 on (45),

i) The probability of survival is

$$
_1 p_{45} = 0.6 e^{-0.01t} + 0.4 e^{-0.03t}, \quad t > 0
$$

ii) $\delta = 0.06$

Calculate the net premium for this policy.

(A) 16.83
(B) 16.92
(C) 17.01
(D) 17.10
(E) 17.19

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 605 -->

EXERCISES FOR LESSON 28
583

28.21. [3-S01:32, 150-S88:7] For a special fully continuous whole life insurance on $(x)$:

i) The level premium is determined using the equivalence principle.
ii) Death benefits are given by $b_{t} = (1 + i)^{t}$ where $i$ is the interest rate.
iii) $L$ is the loss random variable at $t = 0$ for the insurance.
iv) $T$ is the future lifetime random variable of $(x)$.

Which of the following expressions is equal to $L$?

(A) $(v^{T} - \tilde{A}_{x}) / (1 + \tilde{A}_{x})$
(B) $(v^{T} - \tilde{A}_{x})(1 - \tilde{A}_{x})$
(C) $v^{T} - \tilde{A}_{x}$
(D) $(v^{T} - \tilde{A}_{x})(1 + \tilde{A}_{x})$
(E) $(v^{T} - \tilde{A}_{x}) / (1 - \tilde{A}_{x})$

28.22. For a 20-pay 30-year term life insurance of 1000 on (50):

i) Benefits are payable at the moment of death.
ii) $\mu_{x} = 1 / (100 - x), x < 100.$
iii) $\delta = 0.04$

Determine the continuous premium per year resulting in an expected loss at issue of $-10$.

28.23. [M-S05:37] Company ABC sets the gross premium for a continuous life annuity of 1 per year on $(x)$ equal to the net single premium calculated using:

i) $\delta = 0.03$
ii) $\mu_{x + t} = 0.02, t \geq 0$

However, a revised mortality assumption reflects future mortality improvement and is given by

$$
\mu_{x + t} = \left\{ \begin{array}{l l} 0.02 &amp; \text{for } t \leq 10 \\ 0.01 &amp; \text{for } t > 10 \end{array} \right.
$$

Calculate the expected loss at issue for ABC (using the revised mortality assumption) as a percentage of the gross premium.

(A) $2\%$
(B) $8\%$
(C) $15\%$
(D) $20\%$
(E) $23\%$

28.24. [CAS4A-S99:20] (2 points) Your company has just sold a fully continuous whole life policy of $1 million to (40), but you have charged her the rate for (30) by accident. Assuming that the error cannot be corrected, how much money has this error cost you in present value? Assume $\tilde{A}_t = t / (60 + t)$, for $t > 20$.

(A) Less than $80,000
(B) At least $80,000, but less than $85,000
(C) At least $85,000, but less than $90,000
(D) At least $90,000, but less than $95,000
(E) At least $95,000

Multiple choice sample questions: 6.27, 6.31, 6.38

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 606 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

# Solutions

28.1. The continuous net premium is

$$
1000_{10}; \tilde{A}_x = \frac{1000(0.04e^{-0.06(10)})}{0.04 + 0.02} = 365.874
$$

$$
\tilde{a}_x = \frac{1}{0.06}
$$

$$
P = 365.874(0.06) = 21.952
$$

The net future loss at issue for death at 20 years is

$$
1000v^{20} - P\tilde{a}_{2\overline{0}1} = 1000e^{-0.4} - 21.952\left(\frac{1 - e^{-0.4}}{0.02}\right) = \boxed{308.46}
$$

28.2. As the notation indicates, the premiums are payable for life, not just for the deferral period.

$$
\begin{array}{l}
{}_{2} \tilde{A}_x = \frac{0.15}{0.05 + 0.15}(e^{-2(0.20)}) = 0.502740 \\
\tilde{a}_x = \frac{1}{0.05 + 0.15} = 5 \\
\frac{2} \tilde{A}_x}{\tilde{a}_x} = \frac{0.502740}{5} = \boxed{0.100548} \quad \text{(C)}
\end{array}
$$

28.3. We calculate a 10-year temporary annuity for the denominator and a whole-life insurance for the numerator, using the usual constant force formulas.

$$
\tilde{a}_{25; \overline{10}1} = \frac{1 - e^{-10(\mu + \delta)}}{\mu + \delta} = 10(1 - e^{-1})
$$

$$
\tilde{A}_{25} = \frac{\mu}{\mu + \delta} = \frac{0.025}{0.025 + 0.075} = \frac{1}{4}
$$

$$
P = \frac{1/4}{10(1 - e^{-1})} = \boxed{0.03955} \quad \text{(A)}
$$

28.4. For fully continuous insurances with constant force of mortality, the net level annual premium is the force of mortality, so the premium for Matthew is $\mu_1$, the premium for Zachary is $\mu_1 + \mu_2$, and the excess of Zachary's premium over Matthew's is $\mu_2$. (B)

28.5. For constant force term, the net premium for 1 is $\mu$, so the premium for 1000 is $1000(0.4) = \boxed{400}$. (D)

28.6. For an endowment insurance, use formula (28.3):

$$
P = \frac{1}{\tilde{a}_{x; \overline{m}}} - \delta
$$

Therefore

$$
\tilde{a}_{x; \overline{10}1} = \frac{1}{0.03 + 0.07}(1 - e^{-(0.03 + 0.07)10}) = 6.321206
$$

$$
P = \frac{1}{6.321206} - 0.07 = 0.088198
$$

The answer is $10,000(0.088198) = \boxed{881.98}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 607 -->

EXERCISE SOLUTIONS FOR LESSON 28
585

28.7. For the expected present value of the insurance, use formula (17.7):

$$
(\bar{I}\bar{A})_x = \frac{\mu}{(\mu + \delta)^2}
$$

The expected present value of the annual net premiums is $1/(\mu + \delta)$. It follows that the answer is

$$
\frac{\mu/(\mu + \delta)^2}{1/(\mu + \delta)} = \frac{\mu}{\mu + \delta} \quad \text{(B)}
$$

28.8. There are many formulas we could use. We'll use

$$
\begin{aligned}
P &amp;= \frac{1}{\bar{a}_x} - \delta \\
\bar{a}_x &amp;= \bar{a}_{x:\overline{101}} + _{10}E_x \bar{a}_{x+10} \\
&amp;= \frac{1 - e^{-0.6}}{0.06} + \frac{e^{-0.6}}{0.07} \\
&amp;= 7.519806 + 7.840166 = 15.359972 \\
P &amp;= \frac{1}{15.359972} - 0.05 = \boxed{0.015104}
\end{aligned}
$$

A plausible answer, since we know that if $\mu$ were constant 0.01, the answer would be 0.01, and if $\mu$ were constant 0.02, the answer would be 0.02.

28.9. We'll do this similarly to the previous exercise.

$$
\begin{aligned}
P &amp;= \frac{1}{\bar{a}_{x:\overline{151}}} - \delta \\
\bar{a}_{x:\overline{151}} &amp;= \bar{a}_{x:\overline{101}} + _{10}E_x \bar{a}_{x+10:51} \\
&amp;= \frac{1 - e^{-0.6}}{0.06} + e^{-0.6} \left(\frac{1 - e^{-0.35}}{0.07}\right) \\
&amp;= 7.519806 + 2.315294 = 9.8351 \\
P &amp;= \frac{1}{9.8351} - 0.05 = \boxed{0.051677}
\end{aligned}
$$

28.10. We will first calculate the value of a unit 1-year term insurance. From Table 15.1,

$$
\bar{A}_{\frac{1}{x:\overline{11}}} = \frac{0.02(1 - e^{-0.07})}{0.07} = 0.019316
$$

Our insurance provides 1-year term insurances geometrically increasing at the effective rate 0.025. Each year is discounted for interest and mortality at the continuous rate $0.02 + 0.05 = 0.07$. Therefore, the EPV of the insurance is

$$
\sum_{k=0}^{\infty} 1000(0.019316) \left(1.025e^{-0.07}\right)^k = 19.316 \left(\frac{1}{1 - 1.025e^{-0.07}}\right) = 19.316(22.5752) = 436.06
$$

A unit continuous annuity has EPV $1/(0.02 + 0.05)$, so the annual net premium is $436.06(0.07) = \boxed{30.52}$.

28.11. Mortality is uniform with $\omega = 100$.

The easiest way to do this exercise is to calculate $\bar{A}_{55}$ and $\bar{A}_{55:\overline{101}}$, and to use those to calculate the two annuities we need.

$$
\bar{A}_{55} = \frac{\bar{a}_{\overline{451}}}{45}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 608 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

$$
\begin{array}{l}
= \frac{1 - e^{-45(0.05)}}{0.05(45)} = 0.397600 \\
\bar{a}_{55} = \frac{1 - 0.397600}{0.05} = 12.048 \\
\bar{A}_{55;\overline{101}}^1 = \frac{\bar{a}_{\overline{101}}}{45} \\
= \frac{4}{9}(1 - e^{-0.5}) = 0.174875 \\
_{10}E_{55} = \frac{7}{9}e^{-10(0.05)} = 0.471746 \\
\bar{A}_{55;\overline{101}} = 0.174875 + _{10}E_{55} = 0.174875 + 0.471746 = 0.646621 \\
\bar{a}_{55;\overline{101}} = \frac{1 - 0.646621}{0.05} = 7.06758 \\
_{10}\bar{a}_{55} = 12.048 - 7.06758 = 4.98042 \\
P = \frac{4.98042}{7.06758} = \boxed{0.70469}
\end{array}
$$

28.12. Note that $_{2}p_{80} = 1 - q_{80} - _{1|}q_{80} = 1 - 0.2 - 0.4 = 0.4$. The term insurance benefit, if it were paid at the end of the year, has EPV

$$
10,000(0.2)e^{-0.05} + 15,000(0.4)e^{-0.1} = 7331.483
$$

Multiplying by $i/\delta$, $7331.483(e^{0.05} - 1)/0.05 = 7517.864$. Adding the pure endowment benefit, the EPV of benefits is $7517.864 + 15,000(0.4)e^{-0.1} = 12,946.89$.

The EPV of a level unit 2-year endowment insurance is

$$
\frac{i}{\delta} (0.2e^{-0.05} + 0.4e^{-0.1}) + 0.4e^{-0.1} = 0.928153
$$

so the EPV of a 2-year continuous temporary life annuity is $(1 - 0.928153)/0.05 = 1.436934$. The net premium is $12,946.89/1.436934 = \boxed{9010.08}$.

28.13. We are being asked for the equivalence-principle premium, $P = 10\bar{A}_{35} / \bar{a}_{35}$. For uniform survival, it is easier to compute insurances than annuities, so we use the formula

$$
P = 10\left(\frac{\delta\bar{A}_{35}}{1 - \bar{A}_{35}}\right)
$$

Since $\omega = 100$, the density function for survival is $\frac{1}{\omega - x} = \frac{1}{100 - 35} = \frac{1}{65}$. Since an effective rate of interest $i$ is given, we convert it to $\delta$ using $\delta = \ln(1 + i)$.

$$
\begin{array}{l}
\bar{A}_{35} = \frac{\bar{a}_{\overline{65}}}{65} \\
= \frac{1 - e^{-65\delta}}{65\delta} \\
= \frac{1 - (1/1.06^{65})}{65\delta} \\
\delta = \ln 1.06 = 0.058269 \\
\bar{A}_{35} = \frac{0.977347}{65(0.058269)} = 0.258046 \\
P = \frac{(2.58046)(0.058269)}{1 - 0.258046} \\
= \boxed{0.2027} \quad (\mathbf{A})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 609 -->

EXERCISE SOLUTIONS FOR LESSON 28
587

28.14. The present value of the insurance is

$$
\bar{A}_{50:\overline{101}} = \frac{\bar{a}_{\overline{101}}}{50} = \left(\frac{1}{(50)(0.08)}\right)\left(1 - e^{-0.8}\right) = 0.137668
$$

To calculate the value of the annuity, we use

$$
\bar{a}_{50:\overline{101}} = \frac{1 - \bar{A}_{50:\overline{101}}}{\delta}
$$

$$
\begin{array}{l}
\bar{A}_{50:\overline{101}} = 0.137668 + {}_{10}E_{50} \\
= 0.137668 + \frac{4}{5}e^{-0.8} = 0.497131 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{50:\overline{101}} = \frac{1 - 0.497131}{0.08} = 6.285863 \\
P = \frac{0.137668}{6.285863} = 0.0219012 \\
\end{array}
$$

The answer is $100,000(0.0219012) = \$2190.12$. (B)

28.15. Let $\pi$ be the premium for the special whole life insurance. To equate premium and benefits, we have the equation:

$$
\pi \bar{a}_x = \bar{A}_x + \pi (\bar{I}\bar{A})_x
$$

$$
\pi \left(\bar{a}_x - (\bar{I}\bar{A})_x\right) = \bar{A}_x
$$

$$
\pi = \frac{\bar{A}_x}{\bar{a}_x - (\bar{I}\bar{A})_x}
$$

$$
\bar{P}(\bar{A}_x) + K = \frac{\bar{A}_x}{\bar{a}_x - (\bar{I}\bar{A})_x}
$$

$$
\begin{array}{l}
K = \frac{\bar{A}_x}{\bar{a}_x - (\bar{I}\bar{A})_x} - \frac{\bar{A}_x}{\bar{a}_x} \\
= \frac{\bar{A}_x (\bar{I}\bar{A})_x}{(\bar{a}_x)(\bar{a}_x - (\bar{I}\bar{A})_x)} \\
= \boxed{\frac{\bar{P}(\bar{A}_x)(\bar{I}\bar{A})_x}{\bar{a}_x - (\bar{I}\bar{A})_x}} \tag{E}
\end{array}
$$

28.16. We're given $\bar{A}_{x:\overline{501}} = 0.125$. We use formula (28.2).

$$
P = \frac{\delta \bar{A}_{x:\overline{501}}}{1 - \bar{A}_{x:\overline{501}}} = \frac{(0.125)(0.06)}{1 - 0.125} = 0.00857143
$$

The answer is $100,000(0.00857143) = \$857.14$. (E)

28.17. We use formula (28.2).

$$
P = \frac{\delta \bar{A}_x}{1 - \bar{A}_x} = \frac{(0.40)(0.06)}{1 - 0.40} = \boxed{0.040} \tag{E}
$$

28.18. The annual net premium is

$$
\frac{1000 \bar{A}_{1:\overline{501}}^1}{\bar{a}_{x:\overline{501}}} = \frac{1000 \delta \bar{A}_{1:\overline{501}}^1}{1 - \bar{A}_{x:\overline{501}}} = \frac{150(0.06)}{1 - \bar{A}_{x:\overline{501}}} = 15.15
$$

and therefore

$$
\bar{A}_{x:\overline{501}} = 1 - \frac{9}{15.15} = 0.40594
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 610 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

Then $A_{x:\overline{201}} = 0.40594 - 0.15 = 0.25594 = _{20}p_x e^{-20(0.06)}$, so

$$
_{20}p_x = 0.25594e^{1.2} = \boxed{0.8498}
$$

28.19. We have here a mixture of two distributions. The expected value of a mixture—or any of the moments of a mixture—can be calculated as the weighted average of the expected values of each of the components of the mixture. However, the premium of the mixture is not the weighted average of the premiums of each component!

$$
\begin{array}{l}
\bar{A}_{62} = 0.6\left(\frac{i}{\delta}\right)(0.31495) + 0.4\left(\frac{0.02}{0.02 + \delta}\right) \\
= 0.6\left(\frac{0.05}{\ln 1.05}\right)(0.31495) + 0.4\left(\frac{0.02}{0.02 + \ln 1.05}\right) = 0.3099515 \\
\end{array}
$$

$$
P = 1000\left(\frac{\delta\bar{A}_{62}}{1 - \bar{A}_{62}}\right) = 1000\left(\frac{(\ln 1.05)(0.3099515)}{1 - 0.3099515}\right) = \boxed{21.92}
$$

28.20. It is easier to calculate the EPV of an annuity than it is to calculate the EPV of an insurance for this survival function.

$$
\begin{array}{l}
\bar{a}_{45} = \int_{0}^{\infty} v^{t}_i p_{45} \, dt \\
= \int_{0}^{\infty} (0.6e^{-0.07t} + 0.4e^{-0.09t}) \, dt \\
= \frac{0.6}{0.07} + \frac{0.4}{0.09} = 13.0159 \\
\end{array}
$$

$$
\begin{array}{l}
P = 1000\left(\frac{1}{\bar{a}_{45}} - \delta\right) \\
= 1000\left(\frac{1}{13.0159} - 0.06\right) \\
= \boxed{16.83} \quad (\mathbf{A})
\end{array}
$$

28.21. The present value of the death benefit is $(1 + i)^T v^T = 1$ regardless of $T$, so the expected present value of the insurance is 1.

The annual net premium is $1 / \bar{a}_x$.

The loss random variable is

$$
\begin{array}{l}
1 - \left(\frac{1}{\bar{a}_x}\right) \bar{a}_{\overline{T1}} = 1 - \frac{1 - v^T}{\delta \bar{a}_x} \\
= 1 - \frac{1 - v^T}{1 - \bar{A}_x} \\
= \boxed{\frac{v^T - \bar{A}_x}{1 - \bar{A}_x}} \quad (\mathbf{E})
\end{array}
$$

28.22. The expected present values of a 30-year insurance and a 20-year annuity are

$$
\bar{A}_{50:\overline{501}} = \frac{\bar{a}_{\overline{501}}}{50} = \frac{1 - e^{-0.04(30)}}{50(0.04)} = 0.349403
$$

$$
\bar{A}_{50:\overline{201}} = \frac{\bar{a}_{\overline{201}}}{50} = \frac{1 - e^{-0.04(20)}}{50(0.04)} = 0.275336
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 611 -->

QUIZ SOLUTIONS FOR LESSON 28
589

$$
\bar{A}_{50:201} = 0.275336 + 0.6e^{-0.04(20)} = 0.544933
$$

$$
\bar{a}_{50:201} = \frac{1 - 0.544933}{0.04} = 11.3767
$$

The expected loss at issue for premium $\pi$ is

$$
1000\bar{A}_{50:301}^1 - \pi\bar{a}_{50:201} = 349.403 - 11.3767\pi
$$

Setting this equal to $-10$,

$$
\pi = \frac{359.403}{11.3767} = \boxed{31.59}
$$

28.23. The gross premium is $\frac{1}{0.03 + 0.02} = 20$. The revised net single premium is

$$
\begin{array}{l}
\bar{a}_x' = \bar{a}_{x:101} + _{101} \bar{a}_x \\
= 20(1 - e^{-10(0.03 + 0.02)}) + \frac{e^{-10(0.05)}}{0.03 + 0.01} = 23.0327 \\
\end{array}
$$

The expected future loss at issue as a percentage of the gross premium is $23.0327/20 - 1 = \boxed{15.16\%}$. (C)

28.24. $\bar{A}_{30} = \frac{1}{3}$ and $\bar{A}_{40} = 0.4$. Thus the premiums charged per unit are

$$
\frac{\delta \bar{A}_{30}}{1 - \bar{A}_{30}} = \frac{\delta}{2}
$$

and the present value of these premiums is

$$
\left(\frac{\delta}{2}\right) \left(\frac{1 - \bar{A}_{40}}{\delta}\right) = 0.3
$$

so the present value of the premiums your company receives is $1,000,000(0.3) = 300,000$. However, the present value of the insurance is $1,000,000\bar{A}_{40} = 400,000$. Thus your company loses $\S 100,000$. (E)

# Quiz Solutions

28-1. Let's calculate the EPV of the insurance.

$$
\bar{A}_{50:201}^1 = \frac{\bar{a}_{201}}{50} = \frac{1 - e^{-0.03(20)}}{50(0.03)} = 0.300792
$$

Calculate the EPV of an endowment insurance and then use $\bar{A}_{50:201} = 1 - \delta \bar{a}_{50:201}$ to derive the EPV of a temporary life annuity. Note that $_{20}p_{50} = 0.6$.

$$
\bar{A}_{50:201} = 0.300792 + 0.6e^{-0.03(20)} = 0.630079
$$

$$
\begin{array}{l}
\bar{a}_{50:201} = \frac{1 - 0.630079}{0.03} = 12.3307 \\
P = \frac{0.300792}{12.3307} = \boxed{0.02439} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 612 -->

28. PREMIUMS: NET PREMIUMS FOR FULLY CONTINUOUS INSURANCES

28-2. By using formula (28.3), we only need to calculate $\tilde{a}_{x:201}$, not $\tilde{A}_{x:201}$.

$$
\tilde{a}_{x:201} = \frac{1 - e^{-(0.02 + 0.04)(20)}}{0.02 + 0.04} = 11.64676
$$

$$
P = \frac{1}{11.64676} - 0.04 = \boxed{0.04586}
$$

![img-3.jpeg](_assets/Lesson 28 - Premiums - Net Premiums for Fully Continuous Insurances/p612-i0-img-3.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
