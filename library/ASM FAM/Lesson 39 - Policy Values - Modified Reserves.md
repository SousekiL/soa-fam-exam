<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 39 Policy Values: Modified Reserves -->



<!-- page 811 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 39

# Policy Values: Modified Reserves

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 7.8

When we discussed expense policy values, we mentioned that they're usually negative, since expenses are front loaded. As a result, the gross premium policy value is less than the net premium policy value. In the U.S., companies hold reserves based on net premium calculations. In order to lower the reserve to recognize expenses, the reserve is modified. A lower modified net premium is used in the calculation in the first year, and higher modified net premiums are used in the later years. Such a reserve is called a modified reserve.

One method for calculating modified reserves is **full preliminary term (FPT)**. The policy is treated as if it is a one-year term insurance followed by an insurance issued to a life one year older. For example, a whole life insurance on (55) would be treated as if it were a one-year term insurance on (55), followed by a whole life on (56). The reserve at the end of the first year is 0.

Calculating the FPT reserve is as easy as calculating the net premium reserve. After the first year, treat the policy as if it were issued one year later. In the first year, treat it as if it is a one-year term insurance.

In the full preliminary term method, the modified net premium per unit, which we'll call the **valuation premium**, is $P_{3:71}^{1}$ in the first year. This modified net premium is also called $\alpha$. The renewal valuation premium (which for whole life would be $P_{x+1}$) is called $\beta$. Thus $\alpha + \beta a_{x:\overline{\alpha-11}}$ equals the EPV of the insurance, assuming premiums are level and paid for $n$ years. (The symbols $\alpha$ and $\beta$ are not used in the textbook so you are not responsible for them.) The insurance company only needs to set aside $\alpha$, rather than $\beta$, as a payment to build up the reserve, and can use $\beta - \alpha$ to pay for acquisition expenses, so $\beta - \alpha$ is called the "expense allowance". The term "expense allowance", however, does not appear in the textbook and you are not responsible for it.

Sometimes we will use the term "net premium" to mean the valuation premium rather than the net premium computed using level premiums in all durations. When it is necessary to distinguish between the two, the latter will be called the "level net premium".

EXAMPLE 39A For an annual premium annual whole life policy of 1000 issued to (65):

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate the first year modified premium and renewal modified premium under the full preliminary term method, and calculate the reserve at the end of 5 years.

SOLUTION: The modified premium in the first year is $1000vq_{65} = 5.915 / 1.05 = \boxed{5.63333}$. The modified premium in renewal years is the net premium for (66), or

$$
P_{66} = \frac{1000A_{66}}{\bar{a}_{66}} = \frac{368.78}{13.2557} = \boxed{27.82048}
$$

The reserve at the end of 5 years is the net premium reserve at time 4 for a whole life issued on (66), which we can calculate with the annuity-ratio formula:

$$
sV^{\mathrm{FPT}} = 1000\left(1 - \frac{12.0083}{13.2557}\right) = \boxed{94.10}
$$

Other modifications to premium are possible. One could set $\beta - \alpha$ to some specific value. Another option is to set the first year valuation premium equal to $\alpha$ but to set the valuation premiums for the later years of the contract equal to the level annual net premium, so that the reserve equals the level net premium reserve in those later years. The equation that must hold for any modified reserve, the equivalence principle, states that if $\pi_k$ is the premium for year $k$, then the EPV of the benefits must equal the EPV of the $\pi_k$ s.



<!-- page 812 -->

39. POLICY VALUES: MODIFIED RESERVES

Table 39.1: Summary of modified reserves concepts

- For the full preliminary term method, the reserve at the end of the first year is 0. Thereafter, the reserve is the net premium reserve for an otherwise similar policy (with the same maturity date as the original policy) issued one year later.
- For any modified reserve method, the expected present value of the valuation premiums must equal the expected present value of the benefits

EXAMPLE 39B For a fully discrete whole life insurance of 1000 on (65):

i) Mortality follows the Standard Ultimate Life Table
ii)  $i = 0.05$
iii) Modified reserves are calculated by setting the excess of the renewal valuation premium over the first year valuation premium equal to half of the difference calculated using the full preliminary term method.

Calculate the modified reserve at the end of year 10.

SOLUTION: Based on the previous example, the difference in valuation premiums under Full Preliminary Term is  $27.82048 - 5.63333 = 22.18715$ . Let  $\beta$  be the renewal valuation premium for this example. Then  $\beta - 0.5(22.18715) = \beta - 11.09357$  is the first year valuation premium. By the equivalence principle,

$$
\begin{array}{l} 1 0 0 0 A _ {6 5} = \beta \bar {a} _ {6 5} - 1 1. 0 9 3 5 7 \\ 3 5 4. 7 7 = 1 3. 5 4 9 8 \beta - 1 1. 0 9 3 5 7 \\ \beta = \frac {3 5 4 . 7 7 + 1 1 . 0 9 3 5 7}{1 3 . 5 4 9 8} = 2 7. 0 0 1 4 0 \\ \end{array}
$$

The modified reserve at time 10 is

$$
{ } _ { 1 0 } V ^ { \mathrm { m o d } } = 1 0 0 0 A _ { 7 5 } - \beta \bar { a } _ { 7 5 } = 5 0 8 . 6 8 - 2 7 . 0 0 1 4 0 ( 1 0 . 3 1 7 8 ) = \boxed { 2 3 0 . 0 8 }
$$

![img-0.jpeg](_assets/Lesson 39 - Policy Values - Modified Reserves/p812-i0-img-0.jpeg)

Modified reserve methods, including full preliminary terms, never consider expenses in their calculation. Under all modified reserve methods, the expected present value of the valuation premiums equals the expected present value of the benefits.

# Exercises

39.1. [MLC-S12:8] For a fully discrete whole life insurance of 1000 on (80):

i)  $i = 0.06$
ii)  $\bar{a}_{80} = 5.89$
iii)  $\bar{a}_{90} = 3.65$
iv)  $q_{80} = 0.077$

Calculate  $_{10}V^{\mathrm{FPT}}$ , the full preliminary term reserve for this policy at the end of year 10.

(A) 340

(B) 350

(C) 360

(D) 370

(E) 380

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 813 -->

EXERCISES FOR LESSON 39
791

39.2. For a special fully discrete 3-year term life insurance of 10,000 on (50), you are given:

i) The annual effective rate of interest is 4%.
ii) The net premium in year 1 is $10,000A_{50:11}^{1}$.
iii) The net premium in years 2 and 3 are equal.
iv) The mortality table has the following values:

|  x | q_{x}  |
| --- | --- |
|  50 | 0.05  |
|  51 | 0.06  |
|  52 | 0.07  |
|  53 | 0.08  |

Calculate the net premium reserve at the end of year 2.

(A) 0
(B) 48.56
(C) 50.51
(D) 52.52
(E) 53.16

39.3. [150-S86:A11] You are given the following table of annuity-immediate values, $a_{x:1}$

|  x | t = 19 | t = 20 | t = 29 | t = 30  |
| --- | --- | --- | --- | --- |
|  70 | — | — | 9.328 | 9.339  |
|  71 | — | — | 9.020 | 9.028  |
|  — | — | — | — | —  |
|  79 | 6.433 | 6.464 | — | —  |
|  80 | 6.158 | 6.184 | — | —  |
|  81 | 5.885 | 5.906 | — | —  |

Calculate the FPT reserve at the end of year 10 for a fully discrete 30-year endowment insurance of 1000 on (70).

(A) 213
(B) 283
(C) 285
(D) 314
(E) 327

39.4. [Based on 150-F86:A14] For a fully discrete whole life insurance of 1 on (x), you are given:

i) Benefits are paid at the end of the year of death.
ii) The annual net premium is 0.113.
iii) $10V = 0.371$
iv) The full preliminary term reserve at the end of the tenth year is 0.343.
v) $i = 0.06$

Calculate the net premium for the first year under the full preliminary term method.

(A) 0.008
(B) 0.045
(C) 0.058
(D) 0.076
(E) 0.089

39.5. [150-F87:25] You are given:

i) $i = 0.06$
ii) $1000q_{46} = 4.24$
iii) $A_{47:18} = 0.382$
iv) $\tilde{a}_{47:18} = 10.918$

Calculate the FPT reserve at the end of year 2 for a fully discrete 20-year endowment insurance of 1 on (45).

(A) 0.026
(B) 0.027
(C) 0.028
(D) 0.029
(E) 0.030

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 814 -->

39. POLICY VALUES: MODIFIED RESERVES

39.6. [150-S88:21] You are given:

i)  $i = 0.06$
ii)  $\bar{a}_{52} = 12.88785$
iii)  $A_{51:11}^{1} = 0.00606$

Calculate the FPT reserve at the end of year 2 for a fully discrete whole life insurance of 1000 on (50).

(A) 14.50

(B) 14.60

(C) 14.70

(D) 14.80

(E) 14.90

39.7. [150-S89:25] You are given:

i)  $A_{55} = 0.305$
ii)  $A_{65} = 0.440$
iii)  $1000q_{55} = 6.5$
iv)  $i = 0.05$

Consider a fully discrete whole life policy of 1000 on (55).

Calculate the excess at time 10 of the net premium reserve over the FPT reserve.

(A) 9

(B) 10

(C) 11

(D) 12

(E) 13

39.8. [150-F89:26] You are given:

i)  $q_{31} = 0.002$
ii)  $\bar{a}_{32:131} = 9$
iii)  $i = 0.05$

Calculate the FPT reserve at time 2 for a fully discrete 15-year endowment insurance of 1 on (30).

(A) 0.057

(B) 0.058

(C) 0.059

(D) 0.060

(E) 0.061

39.9. [150-F96:20] You are given:

i)  $i = 0.06$
ii)  $\bar{a}_{37} = 15.17666$
iii)  $\bar{a}_{40} = 14.81661$
iv)  $A_{36:11}^{1} = 0.00202$

Calculate the FPT reserve at time 5 for a fully discrete whole life insurance of 1000 on (35).

(A) 21

(B) 27

(C) 31

(D) 33

(E) 36

39.10. [150-81-94:37] For a fully discrete 30-year endowment insurance of 1000 on (15), you are given:

i)  $1000A_{15:11}^{1} = 0.867$
ii)  $\bar{a}_{15:501} = 15.924$
iii)  $\bar{a}_{17:281} = 15.434$
iv)  $1000P_{15:501} = 15.178$
v)  $1000P_{16:291} = 16.137$

Calculate the full preliminary term reserve at the end of year 2.

(A) 5

(B) 7

(C) 12

(D) 16

(E) 20

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 815 -->

EXERCISES FOR LESSON 39
793

39.11. [150-83-96:7] For a fully discrete ten-year endowment insurance of 1 on $(x)$, you are given:

i) The full preliminary term reserve at time 5 is 0.25.
ii) The net premium past duration 1 under the full preliminary term method is 0.05.
iii) $d = 0.06$
iv) $q_{x + 4} = 0.01$

Calculate the level net premium reserve at time 3 for a similar nine-year endowment insurance of 1000 on $(x + 1)$.

(A) 183
(B) 192
(C) 194
(D) 224
(E) 242

39.12. For a special fully discrete whole life insurance on (49):

i) The benefit is 10000 if death occurs before age 65 and 5000 if death occurs afterwards.
ii) The gross premium is level.
iii) Expenses are

|   | Per premium | Per policy  |
| --- | --- | --- |
|  First year | 90% | 80  |
|  Renewal | 5% | 3  |

iv) Mortality follows the Standard Ultimate Life Table
v) $i = 0.05$

Calculate the full preliminary term reserve at time 16.

39.13. [Based on 150-S98:7] For a fully discrete ten-year endowment insurance of 1 on $(x)$, you are given:

i) The full preliminary term reserve at time 6 is 0.30.
ii) The premium past duration 1 under the full preliminary term method is 0.09.
iii) $d = 0.06$
iv) $q_{x + 5} = 0.02$

Calculate the level net premium reserve at time 4 for a similar nine-year endowment insurance of 1000 on $(x + 1)$.

39.14. For a fully discrete whole life insurance of 10,000 on (45), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) Premiums are payable for at most 20 years.
iv) The difference between the first year valuation premium and the renewal valuation premium is half of what it would be under the full preliminary term method.

Calculate the reserve at the end of year 15.

39.15. For a fully discrete whole life insurance of 1000 on (40), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) Modified reserves are calculated using these rules:
- The first year valuation premium is the first year valuation premium under Full Preliminary Term.
- The valuation premium in years 21 and later is the level annual net premium.
- Valuation premiums in years 2–20 are level.

Calculate $15V^{\mathrm{mod}}$, the modified reserve at the end of year 15 for this insurance.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 816 -->

39. POLICY VALUES: MODIFIED RESERVES

39.16. For a fully discrete whole life insurance of 100,000 on (55), you are given:

i) The valuation premium in the first year is the same as under the full preliminary term method.
ii) The valuation premium in years 21 and later is the level net annual premium for the policy.
iii) The valuation premium in years 2–20 is level.
iv) The following values:

$$
\bar{a}_{55} = 14.3561 \quad \bar{a}_{75} = 9.6749
$$

$$
q_{55} = 0.00901 \quad 20q_{55} = 0.30265
$$

v)  $i = 0.05$

Calculate the valuation premium in years 2–20.

Additional old SOA Exam LTAM questions: F18:17,B4(c)–(d), F19:13, S20:8, F20:B5(e), S21-1:B2(c)–(d), F21-A:15, F21-B:14,B5(c)–(d)

Multiple choice sample questions: 7.13, 7.20, 7.23, 7.25, 7.35, 7.40

# Solutions

39.1. The time-10 full preliminary term reserve is the time-9 level net premium reserve for a whole life on (81). We can use the annuity ratio formula once we calculate $\bar{a}_{81}$, which can be done with annuity recursion.

$$
\bar{a}_{81} = \frac{(\bar{a}_{80} - 1)(1 + i)}{p_{80}} = \frac{(5.89 - 1)(1.06)}{1 - 0.077} = 5.6158
$$

The reserve is

$$
{}_{10}V^{\mathrm{FPT}} = 1000 \left(1 - \frac{\bar{a}_{90}}{\bar{a}_{81}}\right) = 1000 \left(1 - \frac{3.65}{5.6158}\right) = \boxed{350.05} \quad \text{(B)}
$$

39.2. Since the net premium in year 1 equals the EPV of the year-1 death benefit, the first year can be ignored in the calculation of the premium. In fact, this is a full preliminary term reserve. So we can calculate the premium starting at the end of 1 year, looking prospectively at the next 2 years.

$$
A_{51:21}^1 = 10,000 \left(\frac{0.06}{1.04} + \frac{(0.94)(0.07)}{1.04^2}\right) = 1185.28
$$

$$
\bar{a}_{51:21} = 1 + \frac{0.94}{1.04} = 1.903846
$$

$$
P = \frac{1185.28}{1.903846} = 622.572
$$

$$
{}_{2}V = \frac{10,000(0.07)}{1.04} - 622.572 = \boxed{50.5051} \quad \text{(C)}
$$

39.3. The FPT reserve equals the level net premium reserve at the end of year 9 for a 29-year endowment insurance on (71). By the annuity-ratio formula, that is $1 - \bar{a}_{80:201} / \bar{a}_{71:201}$. Unfortunately, you are given annuities-immediate. $\bar{a}_{80:201} = a_{80:191} + 1$ because the only difference between the two is the extra payment at time 0 for the first one, so $\bar{a}_{80:201} = 7.158$. The other annuity, $\bar{a}_{71:201}$, is harder. It has a payment of 1 from ages 71 through 99 inclusive, and so does $a_{70:201}$, but the latter discounts the former by one year, so $vp_{70} \bar{a}_{71:201} = a_{70:201}$ and

$$
\bar{a}_{71:201} = \frac{a_{70:201}}{vp_{70}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 817 -->

EXERCISE SOLUTIONS FOR LESSON 39
795

To get $vp_{70}$, we can use $vp_{70} \tilde{a}_{71:50} = a_{70:50}$ and $\tilde{a}_{71:50} = a_{71:29} + 1$. So

$$
vp_{70} = \frac{a_{70:50}}{1 + a_{71:29}}
$$

Carrying out these calculations,

$$
\begin{array}{l}
vp_{70} (9.020 + 1) = 9.339 \\
vp_{70} = \frac{9.339}{10.020} \\
\tilde{a}_{71:29} = 9.328 \left(\frac{10.020}{9.339}\right) = 10.008 \\
{ }_{9}V^{\mathrm{FPT}} = 1 - \frac{7.158}{10.008} = 0.28479 \\
\end{array}
$$

The answer is $1000(0.28479) = 284.79$. (C)

39.4. From the net premium, we can back out $\tilde{a}_x$:

$$
\begin{array}{l}
P = \frac{1}{\tilde{a}_x} - d \\
\tilde{a}_x = \frac{1}{P + d} = \frac{1}{0.113 + 0.06 / 1.06} = 5.8961 \\
\end{array}
$$

Then from the level net premium reserve, we can back out $\tilde{a}_{x+10}$ using the annuity-ratio formula.

$$
\begin{array}{l}
{}_{10}V = 1 - \frac{\tilde{a}_{x+10}}{\tilde{a}_x} \\
0.371 = 1 - \frac{\tilde{a}_{x+10}}{5.8961} \\
\tilde{a}_{x+10} = 0.629(5.8961) = 3.7086 \\
\end{array}
$$

The full preliminary term reserve is the net premium reserve for a policy issued to $(x + 1)$, so we can back out $\tilde{a}_{x+1}$ using the annuity-ratio formula.

$$
\begin{array}{l}
0.343 = 1 - \frac{\tilde{a}_{x+10}}{\tilde{a}_{x+1}} \\
0.657 = \frac{3.7086}{\tilde{a}_{x+1}} \\
\tilde{a}_{x+1} = \frac{3.7086}{0.657} = 5.6448 \\
\end{array}
$$

Since we have $\tilde{a}_x$ and $\tilde{a}_{x+1}$, we can use annuity recursion to back out $q_x$.

$$
\begin{array}{l}
\tilde{a}_x = 1 + vp_x \tilde{a}_{x+1} \\
5.8961 = 1 + \frac{p_x}{1.06} (5.6448) \\
p_x = \frac{4.8961(1.06)}{5.6448} = 0.9194 \\
q_x = 1 - 0.9194 = 0.0806 \\
\end{array}
$$

The first year net premium under full preliminary term is the present value of a one-year term policy on $(x)$, or $vq_x = 0.0806 / 1.06 = 0.0760$. (D)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 818 -->

39. POLICY VALUES: MODIFIED RESERVES

39.5. The FPT reserve at time 2 is the time 1 level net premium reserve for a 19-year endowment insurance on (46), so we need $\tilde{a}_{46;\overline{19l}}$, which we'll get by recursion on annuities.

$$
\tilde{a}_{46;\overline{19l}} = 1 + \frac{1 - 0.00424}{1.06} (10.918) = 11.25633
$$

Then by the annuity-ratio formula for net premium reserves, $2V^{\mathrm{FPT}} = 1 - 10.918 / 11.25633 = \boxed{0.030}$. (E)

39.6. We want the time 1 level net premium reserve for a whole life on (51). We'll need $\tilde{a}_{51}$, which we'll get by annuity recursion. $A_{51;\overline{11}}^{1} = vq_{51} = v - vp_{51}$, so $vp_{51} = 1 / 1.06 - 0.00606 = 0.937336$.

$$
\begin{array}{l}
\tilde{a}_{51} = 1 + 0.937336 (12.88785) = 13.08025 \\
2V^{\mathrm{FPT}} = 1000 \left(1 - \frac{12.88785}{13.08025}\right) = \boxed{14.71} \tag{C}
\end{array}
$$

39.7. By the insurance-ratio formula, the level net premium reserve is

$$
10V = 1000 \left(\frac{0.440 - 0.305}{1 - 0.305}\right) = 194.24
$$

For the FPT reserve, we'll need $A_{56}$, which we'll get by insurance recursion.

$$
\begin{array}{l}
A_{55} = vq_{55} + vp_{55} A_{56} \\
A_{56} = \frac{1.05A_{55} - 0.0065}{1 - 0.0065} = 0.315803 \\
10V^{\mathrm{FPT}} = 1000 \left(\frac{0.440 - 0.315803}{1 - 0.315803}\right) = 181.52 \\
\end{array}
$$

The difference is $194.24 - 181.52 = \boxed{12.72}$. (E)

39.8. We would like to use the annuity-ratio formula at 1 age older, since the FPT reserve is the net premium reserve for a policy issued to someone 1 age older with the same maturity age. The annuity-ratio formula is

$$
2V^{\mathrm{FPT}} = 1 - \frac{\tilde{a}_{32;\overline{13l}}}{\tilde{a}_{31;\overline{14l}}}
$$

We need $\tilde{a}_{31;\overline{14l}}$. We use annuity recursion to calculate it.

$$
\begin{array}{l}
\tilde{a}_{31;\overline{14l}} = 1 + vp_{31} \tilde{a}_{32;\overline{13l}} \\
= \frac{0.998}{1.05} (9) = 9.55429 \\
\end{array}
$$

We can now use the annuity-ratio formula.

$$
2V^{\mathrm{FPT}} = 1 - 9 / 9.55429 = \boxed{0.05801} \tag{B}
$$

39.9. The FPT reserve is the level net premium reserve for a policy issued on (36). We need $\tilde{a}_{36}$. Note that $A_{36;\overline{11}}^{1} = vq_{36} = v - vp_{36}$, so $vp_{36} = v - A_{36;\overline{11}}^{1}$.

$$
\begin{array}{l}
\tilde{a}_{36} = 1 + vp_{36} \tilde{a}_{37} = 1 + \left(\frac{1}{1.06} - 0.00202\right) (15.17666) = 15.28695 \\
5V^{\mathrm{FPT}} = 1000 \left(1 - \frac{14.81661}{15.28695}\right) = \boxed{30.77} \tag{C}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 819 -->

EXERCISE SOLUTIONS FOR LESSON 39
797

39.10. We can back out $d$ from (ii) and (iv).

$$
P = \frac {1}{\bar {a} _ {1 5 : \overline {{5 0}}}}} - d
$$

$$
0. 0 1 5 1 7 8 = \frac {1}{1 5 . 9 2 4} - d
$$

$$
d = \frac {1}{1 5 . 9 2 4} - 0. 0 1 5 1 7 8 = 0. 0 4 7 6 2
$$

Now we can calculate the reserve prospectively.

$$
A _ {1 7: \overline {{2 8}}} = 1 - 0. 0 4 7 6 2 (1 5. 4 3 4) = 0. 2 6 5 0 3
$$

$$
{ } _ { 2 } V ^ { \mathrm { F P T } } = 2 6 5 . 0 3 - 1 6 . 1 3 7 ( 1 5 . 4 3 4 ) = \boxed { 1 5 . 9 7 } \quad ( \mathbf { D } )
$$

39.11. The time 5 FPT reserve is the time 4 net premium reserve for a nine-year endowment insurance. We need to do one reserve recursion. Note that the FPT reserve and premium are multiplied by 1000 since the question is about an insurance for 1000.

$$
(3 V + 5 0) (1 + i) - 1 0 = 0. 9 9 _ {4} V
$$

$$
{ } _ { 3 } V = \left( 0 . 9 9 ( 2 5 0 ) + 1 0 \right) ( 0 . 9 4 ) - 5 0 = \boxed { 1 9 2 . 0 5 } \quad ( \mathbf { B } )
$$

39.12. The expenses are extraneous. Full preliminary term is based purely on benefits.

We must calculate the renewal net premium $\beta$. The renewal net premium is the net level premium for a similar policy starting at age 50. Let $A$ be the expected present value of benefits at age 50.

$$
\begin{array}{l} A = 1 0, 0 0 0 A _ {5 0} - 5 0 0 0 _ {1 5} E _ {5 0} A _ {6 5} \\ = 1 0, 0 0 0 A _ {5 0} - 5 0 0 0 _ {5} E _ {5 0} \text {10} E _ {5 5} A _ {6 5} \\ = 1 8 9 3. 1 - 5 0 0 0 (0. 7 7 7 7 2) (0. 5 9 3 4 2) (0. 3 5 4 7 7) = 1 0 7 4. 4 4 \\ \end{array}
$$

$$
\beta = \frac {A}{\bar {a} _ {5 0}} = \frac {1 0 7 4 . 4 4}{1 3 . 2 6 6 8} = 6 3. 1 1
$$

The FPT reserve at time 15 is

$$
\begin{array}{l} { } _ { 1 5 } V ^ { \mathrm { F P T } } = 5 0 0 0 A _ { 6 5 } - \beta \bar { a } _ { 6 5 } \\ = 5 0 0 0 (0. 3 5 4 7 7) - 6 3. 1 1 (1 3. 5 4 9 8) = \boxed {9 1 8 . 7 0} \\ \end{array}
$$

39.13. The level net premium reserve at time 4 is the FPT reserve at time 5, so we do one reserve recursion.

$$
\begin{array}{l} (4 V + 9 0) (1 + i) - 2 0 = 3 0 0 (0. 9 8) = 2 9 4 \\ { } _ { 4 } V = 3 1 4 ( 0 . 9 4 ) - 9 0 = \boxed { 2 0 5 . 1 6 } \\ \end{array}
$$

39.14. Under full preliminary term,

$$
\begin{array}{l} \alpha = 1 0, 0 0 0 v q _ {4 5} = \frac {1 0 , 0 0 0 (0 . 0 0 0 7 7 1)}{1 . 0 5} = 7. 3 4 2 9 \\ \bar {a} _ {4 5: \overline {{2 0 1}}} = 1 2. 9 3 9 1 \\ \bar {a} _ {4 6: \overline {{1 9 1}}} = \frac {(1 + i) (\bar {a} _ {4 5 : \overline {{2 0 1}}}} - 1)}{1 - q _ {4 5}} = \frac {1 . 0 5 (1 2 . 9 3 9 1)}{1 - 0 . 0 0 0 7 7 1} = 1 2. 5 4 5 7 \\ \beta = \frac {1 0 , 0 0 0 A _ {4 6}}{\bar {a} _ {4 6 : \overline {{1 9 1}}}} = \frac {1 5 8 5 . 4}{1 2 . 5 4 5 7} = 1 2 6. 3 6 9 7 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 820 -->

39. POLICY VALUES: MODIFIED RESERVES

The expense allowance under FPT is $126.3697 - 7.3429 = 119.0269$. Half of this is 59.5134. The valuation premium is computed as follows:

$$
\begin{array}{l}
10,000A_{45} = (\alpha - \beta) + \beta \bar{a}_{45:\overline{59}} \\
1516.1 = -59.5134 + 12.9391\beta \\
\beta = \frac{1516.1 + 59.5134}{12.9391} = 121.77 \\
\end{array}
$$

The reserve at the end of year 15 is

$$
\begin{array}{l}
\bar{a}_{60:\overline{5}} = \bar{a}_{60} - {}_{5}E_{60} \bar{a}_{65} \\
= 14.9041 - (0.76687)(13.5498) = 4.5132 \\
\end{array}
$$

$$
\begin{array}{l}
{}_{15}V^{\mathrm{mod}} = 10,000A_{60} - \beta \bar{a}_{60:\overline{5}} \\
= 2902.8 - (121.77)(4.5132) = \boxed{2353.23} \\
\end{array}
$$

39.15. Let $\alpha$, $\beta$, and $P$ be the valuation premiums for year 1, years 2–20, and years 21 and later respectively. By the equivalence principle,

$$
1000A_{40} = \alpha + \beta_{1|}\bar{a}_{40:\overline{19}} + P_{20|}\bar{a}_{40} \tag{*}
$$

Let's calculate the needed values.

$$
\begin{array}{l}
\alpha = 1000vq_{40} = \frac{0.527}{1.05} = 0.50190 \\
_{1|}\bar{a}_{40:\overline{19}} = \bar{a}_{40:\overline{20}} - 1 \\
= 12.9935 - 1 = 11.9935 \\
P = 1000\left(\frac{1}{\bar{a}_{40}} - d\right) = 1000\left(\frac{1}{18.4578} - \frac{0.05}{1.05}\right) = 6.5586 \\
_{20|}\bar{a}_{40} = a_{40} - a_{40:\overline{20}} = 18.4578 - 12.9935 = 5.4643 \\
\end{array}
$$

Now we can calculate $\beta$, using equation (*).

$$
\begin{array}{l}
121.06 = 0.50190 + 11.9935\beta + 6.5586(5.4643) = 36.3401 + 11.9935\beta \\
\beta = \frac{121.06 - 36.3401}{11.9935} = 7.0638 \\
\end{array}
$$

The modified reserve at time 15 is

$$
{}_{15}V^{\mathrm{mod}} = 1000A_{55} - \beta \bar{a}_{55:\overline{5}} - P_{5|}\bar{a}_{55}
$$

We calculate the needed values.

$$
\begin{array}{l}
_{5|}\bar{a}_{55} = {}_{5}E_{55} \bar{a}_{60} = (0.77382)(14.9041) = 11.5331 \\
\bar{a}_{55:\overline{5}} = \bar{a}_{55} - {}_{5|}\bar{a}_{55} = 16.0599 - 11.5331 = 4.5268 \\
{}_{15}V^{\mathrm{mod}} = 235.24 - (7.0638)(4.5268) - (6.5586)(11.5331) = \boxed{127.62} \\
\end{array}
$$

The reserve method of this question is called the New Jersey method.

39.16. Let $\alpha$ be the first year valuation premium and $\beta$ the valuation premium in years 2–20. $P$ will be the level net premium. The equivalence principle gives

$$
100,000A_{55} = \alpha + \beta_{1|}\bar{a}_{55:\overline{19}} + P_{20|}\bar{a}_{55}
$$

Let's calculate $\alpha$, $P$, and the needed expected present values of insurances and annuities.

$$
\alpha = 100,000vq_{55} = \frac{100,000(0.00901)}{1.05} = 858.10
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 821 -->

EXERCISE SOLUTIONS FOR LESSON 39
799

$$
P = 100,000 \left(\frac{1}{\bar{a}_{55}} - d\right) = 100,000 \left(\frac{1}{14.3561} - \frac{0.05}{1.05}\right) = 2203.78
$$

$$
A_{55} = 1 - d\bar{a}_{55} = 1 - \left(\frac{0.05}{1.05}\right)(14.3561) = 0.3163762
$$

$$
20E_{55} = v^{20} \cdot 20p_{55} = \frac{1 - 0.30265}{1.05^{20}} = 0.262824
$$

$$
\bar{a}_{55: \overline{201}} = \bar{a}_{55} - 20E_{55} \cdot \bar{a}_{75} = 14.3561 - (0.262824)(9.6749) = 11.8133
$$

$$
1 \mid \bar{a}_{55: \overline{191}} = \bar{a}_{55: \overline{201}} - 1 = 10.8133
$$

$$
20 \mid \bar{a}_{55} = \bar{a}_{55} - \bar{a}_{55: \overline{201}} = 14.3561 - 11.8133 = 2.5428
$$

We're now ready to calculate $\beta$.

$$
31,637.62 = 858.10 + 10.8133\beta + 2.5428(2203.78)
$$

$$
\beta = \frac{31,637.62 - 858.10 - 2.5428(2203.78)}{10.8133} = \boxed{2328.22}
$$

![img-1.jpeg](_assets/Lesson 39 - Policy Values - Modified Reserves/p821-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 822 -->

^{}[]
