<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 36 Policy Values: Special Formulas for Whole Life and Endowment Insurance -->



<!-- page 731 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 36

# Policy Values: Special Formulas for Whole Life and Endowment Insurance

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition exercise 7.12

The material in this lesson is almost entirely omitted from Actuarial Mathematics for Life Contingent Risks. Only the annuity-ratio formula is mentioned in that textbook, and only in an exercise. But these formulas are very helpful for calculating net premium policy values for whole life and endowment insurances. The annuity-ratio formula is the best way to calculate whole life and endowment insurance policy values from the Standard Ultimate Life Table. The textbook itself uses the annuity-ratio formula to calculate policy values in its Section 13.3. So Section 36.1 is important. The insurance-ratio formula of Section 36.2 may be useful as well. In fact, it was the best way to do one of the multiple choice questions on the Spring 2016 exam and one of the multiple-choice questions on the Fall 2016 exam.

For fully discrete and fully continuous whole life and endowment insurances there is a simple relationship between insurance and annuity. As a result, the net premium policy values can be expressed in terms of annuities only or insurances only.

In the following, the formulas will be stated for fully discrete endowment insurances. However, they also work for whole life insurances; just drop the  $\pi$ 's in all places, whatever  $u$  is. And they work for fully continuous insurances; just bar everything.

# 36.1 Annuity-ratio formula

Consider an  $n$ -year endowment insurance on  $(x)$ . Let's start with the prospective formula and then express everything in terms of annuities. For simplicity, assume the face amount is 1.

$$
\begin{array}{l} { } _ { k } V = A _ { x + k : \overline { { n - k } } } - P _ { x : \pi } \bar { a } _ { x + k : \overline { { n - k } } } \\ = 1 - d \bar {a} _ {x + k: \overline {{n - k}} ]} - \left(\frac {1}{\bar {a} _ {x : \overline {{m}}}}\right) - d) \bar {a} _ {x + k: \overline {{n - k}} ]} \\ = 1 - d \bar {a} _ {x + k: \overline {{n - k}} ]} - \frac {\bar {a} _ {x + k : \overline {{n - k}}}}{\bar {a} _ {x : \overline {{m}}}} + d \bar {a} _ {x + k: \overline {{n - k}} ]} \\ = 1 - \frac {\bar {a} _ {x + k : \overline {{n - k}}}}{\bar {a} _ {x : \overline {{m}}}} \tag {36.1} \\ \end{array}
$$

Notice that both annuities in the formula terminate at the maturity of the endowment insurance.

For whole life, drop  $\overline{n - k}$  and  $\overline{n}$ .

This formula is convenient, since it involves only two annuities. It is the fastest way to calculate a policy value using a table of annuities and insurances.

EXAMPLE 36A For a unit annual premium whole life insurance on (52), you are given:

i) Benefits are payable at the end of the year of death.
ii) Mortality follows the Standard Ultimate Life Table
iii)  $i = 0.05$

Calculate  $25V$



<!-- page 732 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

SOLUTION:

$$
{ } _ { 2 3 } V = 1 - \frac { \bar { a } _ { 7 5 } } { \bar { a } _ { 5 2 } } = 1 - \frac { 1 0 . 3 1 7 8 } { 1 6 . 6 6 0 6 } = \boxed { 0 . 3 8 0 7 1 }
$$

![img-0.jpeg](_assets/Lesson 36 - Policy Values - Special Formulas for Whole Life and Endowment Insurance/p732-i0-img-0.jpeg)

Quiz 36-1 For an annual premium endowment insurance of 10,000 maturing at age 65 on (35), you are given:

i) Death benefits are payable at the end of the year of death.
ii) Mortality follows the Standard Ultimate Life Table.
iii)  $i = 0.05$

Calculate the net premium policy value on this policy at the end of 10 years.

This formula also allows "chaining" policy values. Since  $1 - V$  is a ratio of annuities, if we let the right subscript on  $V$  indicate the issue age, we have

$$
1 - _ {m + n} V _ {x} = \left(1 - _ {m} V _ {x}\right) \left(1 - _ {n} V _ {x + m}\right)
$$

and the same holds for endowment insurances all maturing at the same age.

EXAMPLE 36B You are given the following table of net premium policy values for a whole life insurance of 1000 on (45):

|  Duration | 1 | 2 | 3 | 4 | 5  |
| --- | --- | --- | --- | --- | --- |
|  Policy Value | 13.30 | 27.00 | 41.50 | 56.70 | 71.00  |

Calculate the net premium policy value at time 3 for a whole life insurance of 1000 on (47).

SOLUTION: For a face amount of 1:

$$
\begin{array}{l} 1 - _ {5} V _ {4 5} = \left(1 - _ {2} V _ {4 5}\right) \left(1 - _ {3} V _ {4 7}\right) \\ (1 - 0. 0 7 1) = (1 - 0. 0 2 7) \left(1 - _ {3} V _ {4 7}\right) \\ \left(1 - _ {3} V _ {4 7}\right) = \frac {0 . 9 2 9}{0 . 9 7 3} = 0. 9 5 4 7 8 \\ \end{array}
$$

The requested policy value is  $1000(1 - 0.95478) = \boxed{45,22}$ .

# 36.2 Insurance-ratio formula

Let's start with the annuity-ratio formula and then express everything in terms of insurances:

$$
\begin{array}{l} { } _ { k } V = 1 - \frac { \bar { a } _ { x + k : n - k ! } } { \bar { a } _ { x : \mathfrak { M } } } \\ = 1 - \frac {1 - A _ {x + k : n - k !}}{1 - A _ {x : \mathfrak {M}}} \quad \text {The} d \text {’s cancel out}. \\ = \frac {A _ {x + k : n - k !} - A _ {x : \mathfrak {M}}}{1 - A _ {x : \mathfrak {M}}} \tag {36.2} \\ \end{array}
$$

Note that both insurances in the formula terminate at the endowment insurance's maturity.

EXAMPLE 36C (Same as Example 36A) For a unit annual premium whole life insurance on (52), you are given:

i) Benefits are payable at the end of the year of death.
ii) Mortality follows the Standard Ultimate Life Table
iii)  $i = 0.05$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 733 -->

EXERCISES FOR LESSON 36
711

Table 36.1: Summary of special formulas for whole life and endowment insurance policy values

The following formulas are for fully discrete insurances of 1 with $k$ an integer, but can be adapted for fully continuous insurances by barring all $a$'s and $A$'s.

|  Annuity-Ratio Formulas  |   |
| --- | --- |
|  Whole life | $kV = 1 - \frac{\bar{a}_{x+k}}{\bar{a}_x}$  |
|  Endowment insurance | $kV = 1 - \frac{\bar{a}_{x+k:n-1}}{\bar{a}_{x:m}}$  |
|  Insurance-Ratio Formulas  |   |
|  Whole life | $kV = \frac{A_{x+k} - A_x}{1 - A_x}$  |
|  Endowment insurance | $kV = \frac{A_{x+k:n-k1} - A_{x:m}}{1 - A_{x:m}}$  |

Calculate $_{23}V$.

SOLUTION: Using the insurance-ratio formula this time.

$$
{}_{23}V_{52} = \frac{A_{75} - A_{52}}{1 - A_{52}} = \frac{0.50868 - 0.20664}{1 - 0.20664} = \boxed{0.38071}
$$

![img-1.jpeg](_assets/Lesson 36 - Policy Values - Special Formulas for Whole Life and Endowment Insurance/p733-i0-img-1.jpeg)

Quiz 36-2 ☑ For fully discrete endowment insurances of 1, you are given:

i) The net premium policy value for a 30-year endowment insurance of 1000 on (40) at the end of 20 years is 500.
ii) The net single premium for a 10-year endowment insurance of 1000 on (60) is 700.

Calculate the net single premium for a 30-year endowment insurance of 1000 on (40).

# Exercises

## Annuity-ratio formula

36.1. ☑ You are given:

i) $\bar{a}_{60:1\overline{1}\overline{1}} = 0.7\bar{a}_{50:2\overline{0}\overline{1}}$
ii) $_{10}E_{60} = 0.9$
iii) $_{20}E_{50} = 0.86$

Calculate the net premium policy value at time 10 for a fully discrete 20-year term insurance of 1 on (50).

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 734 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

36.2. [CAS4-F82:32] Which of the following expressions are equal to the net premium policy value at the end of year $t$ for a fully discrete whole life insurance of 1 on $(x)$?

1. $1 - \frac{\bar{a}_{s + t}}{\bar{a}_s}$
2. $A_{x + t} - P_x\cdot \bar{a}_x$
3. $P_{x}\cdot \bar{s}_{x:\overline{t}} - _{t}k_{x}$, where $t k_{x}$ is the accumulated cost of insurance at time $t$.

(A) 1 only
(B) 3 only
(C) 1 and 3 only
(D) 2 and 3 only
(E) 1, 2 and 3

36.3. [CAS4-S84:18] The net amount at risk at duration $k$ is defined as the death benefit payable at the end of year $k$ minus the net premium policy value at the end of year $k$

For an annual premium 20-year endowment insurance of 1000 on (45), you are given:

|  Policy Year | Net Amount At Risk  |
| --- | --- |
|  2 | 923.80  |
|  3 | 884.30  |
|  17 | 201.00  |
|  18 | 112.60  |

The net premium policy value at time 15 of a 50,000 endowment insurance maturing at age 65 on (47) is $\frac{15}{15}V$.

Calculate $\frac{15}{15}V$.

(A) Less than 38,500
(B) At least 38,500 but less than 39,000
(C) At least 39,000 but less than 39,500
(D) 39,500 or more
(E) Cannot be determined from the data given

36.4. [CAS4-S90:13] (2 points) You are given:

i) $\bar{a}_{30:\overline{315}} = 14.63$
ii) $\bar{a}_{35:\overline{15}} = 12.34$
iii) $\delta = 0.06$

Calculate the net premium policy value at time 5 for a fully continuous 20-year endowment insurance of 1 on (30).

(A) Less than 0.155
(B) At least 0.155, but less than 0.160
(C) At least 0.160, but less than 0.165
(D) At least 0.165, but less than 0.170
(E) At least 0.170

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 735 -->

EXERCISES FOR LESSON 36
713

36.5. [CAS4A-S95:12] (2 points) On his 30th birthday, Jim purchases a 15-year convertible term life insurance policy with level annual premiums and a face value of $10,000 payable at the end of the year of death. After 5 years, just before making his sixth premium payment, he decides to convert to a whole life policy with level annual premiums for life. Jim must make a lump-sum payment of the difference in net premium policy values to the insurance company.

You are given the following data:

|  A_{30:151} = 0.0351 | A_{30} = 0.3162 | $\bar{a}_{30:151} = 12.0957$ | $\bar{a}_{30} = 23.4776$  |
| --- | --- | --- | --- |
|  A_{35:101} = 0.0291 | A_{35} = 0.3587 | $\bar{a}_{35:101} = 8.6745$ | $\bar{a}_{35} = 22.0193$  |
|  A_{40:51} = 0.0190 | A_{40} = 0.4066 | $\bar{a}_{40:51} = 4.6820$ | $\bar{a}_{40} = 20.3739$  |
|  $i = 0.03$  |   |   |   |

Determine the amount of the lump-sum payment that Jim will make to the insurance company.

(A) Less than $300
(B) At least $300, but less than $400
(C) At least $400, but less than $500
(D) At least $500, but less than $600
(E) At least $600

36.6. [CAS4A-F97:15] (2 points) For fully discrete whole life insurances of 1, you are given:

i) $\bar{a}_{30} = 20$
ii) The policy value at time 3 for a whole life insurance on 30 is 0.1.
iii) The policy value at time 1 for a whole life insurance on 32 is 0.05.

Determine $1 - \frac{\bar{a}_{30:11}}{a_{32}}$.

(A) Less than 0.9400
(B) At least 0.9400, but less than 0.9425
(C) At least 0.9425, but less than 0.9450
(D) At least 0.9450, but less than 0.9475
(E) At least 0.9475

36.7. [4-F86:28] A fully discrete whole life insurance of 1 is issued to $(x)$. You are given:

i) $P_{x} = 4 / 11$
ii) $tV = 0.5$
iii) $\bar{a}_{x + t} = 1.1$

Calculate $i$.

(A) 0
(B) 0.04
(C) 0.05
(D) 0.10
(E) 0.25

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 736 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

36.8. [CAS4A-S98:20] (2 points) You are given the following table of life annuity values:

|  x | a_x  |
| --- | --- |
|  28 | 11.0  |
|  29 | 10.5  |
|  30 | 10.0  |
|  31 | 9.5  |
|  32 | 9.0  |
|  33 | 8.5  |
|  34 | 8.1  |
|  35 | 7.6  |
|  36 | 7.2  |

An insurer issued 3 continuous whole life policies with a benefit of 1 and continuous premiums, each issued at time  $t = 0$  to lives ages 30, 32, and 34 at issuance.

Determine the net premium policy value at time  $t = 2$  for this portfolio of 3 policies.

(A) Less than 0.20
(B) At least 0.20, but less than 0.25
(C) At least 0.25, but less than 0.30
(D) At least 0.30, but less than 0.35
(E) At least 0.35

36.9. [CAS4A-F99:20] (2 points) You are given the following information:

$\bar{a}_{50} = 17$
$\bar{a}_{60} = 15$
-  $\delta = 0.05$

Calculate the net premium policy value on a fully continuous whole life policy issued to (50), 10 years after issue.

(A) Less than 0.12
(B) At least 0.12, but less than 0.14
(C) At least 0.14, but less than 0.16
(D) At least 0.16, but less than 0.18
(E) At least 0.18

36.10. [M-F05:36] For a fully continuous whole life insurance of 1 on (30), you are given:

i) The force of mortality is 0.05 in the first 10 years and 0.08 thereafter.
ii)  $\delta = 0.08$

Calculate the net premium policy value at time 10 for this insurance.

(A) 0.144

(B) 0.155

(C) 0.166

(D) 0.177

(E) 0.188

36.11. [150-F87:13] For unit annual premium whole life insurances with benefits payable at the end of the year of death, you are given:

i) The net premium policy value at time 10 for an insurance on (25) is 0.1.
ii) The net premium policy value at time 10 for an insurance on (35) is 0.2.

Calculate the net premium policy value at time 20 for an insurance on (25).

(A) 0.22

(B) 0.24

(C) 0.26

(D) 0.28

(E) 0.30

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 737 -->

EXERCISES FOR LESSON 36
715

36.12. [3-F01:4] For a special fully discrete whole life insurance on $(x)$:

i) The death benefit is 0 in the first year and 5000 thereafter.
ii) Level net premiums are payable for life.
iii) $q_{x} = 0.05$
iv) $v = 0.90$
v) $\bar{a}_{x} = 5.00$
vi) The net premium policy value at the end of year 10 for a fully discrete whole life insurance of 1 on $(x)$ is 0.20.
vii) ${}_{10}V$ is the net premium policy value at the end of year 10 for this special insurance.

Calculate ${}_{10}V$.

(A) 795
(B) 1000
(C) 1090
(D) 1180
(E) 1225

36.13. [MLC-S07:19] For a whole life insurance of 1 on (40), you are given:

i) $i = 0.06$
ii) $p_{50} = p_{51} = p_{52}$
iii) ${}_{10}V = {}_{13}V$
iv) $\bar{a}_{50} = 10.0$

Calculate $p_{50}$.

(A) 0.942
(B) 0.946
(C) 0.950
(D) 0.954
(E) 0.958

36.14. [150-F89:10] For fully discrete endowment insurances of 1, you are given:

i) $k < 0.5n, k$ and $n$ are integers.
ii) The net premium policy value at time $k$ for an $n$-year endowment insurance on $(x)$ is 0.2.
iii) $\bar{a}_{x:\mathfrak{m}} + \bar{a}_{x + 2k:\overline{n - 2k} ]} = 2\bar{a}_{x + k:\overline{n - k} ]}$

Calculate the net premium policy value at time $k$ for an $n - k$-year endowment insurance on $(x + k)$.

(A) 0.20
(B) 0.25
(C) 0.30
(D) 0.35
(E) 0.40

36.15. [150-S91:6] For fully discrete whole life insurances of 1, you are given:

i) $\bar{a}_{x + t} = 10.0$
ii) For an insurance on $(x)$, $_tV = 0.100$
iii) For an insurance on $(x)$, $t + 1V = 0.127$
iv) For an insurance on $(x + t + 1), P = 0.043$

Calculate $d$.

(A) 0.050
(B) 0.055
(C) 0.060
(D) 0.065
(E) 0.070

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 738 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

36.16. [3-S01:38] Lottery Life issues a special fully discrete whole life insurance on (25):

i) At the end of the year of death there is a random drawing. With probability 0.2, the death benefit is 1000. With probability 0.8, the death benefit is 0.
ii) At the start of each year, including the first, while (25) is alive, there is a random drawing. With probability 0.8, the level premium  $\pi$  is paid. With probability 0.2, no premium is paid.
iii) The random drawings are independent.
iv) Mortality follows the Standard Ultimate Life Table.
v)  $i = 0.05$
vi)  $\pi$  is determined using the equivalence principle.

Calculate the net premium policy value at the end of year 10.

36.17. [CAS3-F04:3] Net premium policy values are calculated for two individuals aged  $x$  and  $y$ . You are given:

|  t | a x+t | a y+t  |
| --- | --- | --- |
|  0 | 16.10 | 20.00  |
|  : | : | :  |
|  10 | 13.20 | 16.10  |
|  11 | 12.80 | 15.80  |
|  12 | 12.40 | 15.30  |
|  13 | 11.95 | 14.80  |
|  14 | 11.45 | 14.30  |

For discrete whole life policies of 1 on  $(x)$  and  $(y)$  with benefits payable at the end of the year of death, which of the following are true?

1. The net premium policy value at time 10 is lower for the policy on  $(x)$  than it is for the policy on  $(y)$ .
2. The net premium policy value at time 11 is lower for the policy on  $(x)$  than it is for the policy on  $(y)$ .
3. The net premium policy value at time 12 is lower for the policy on  $(x)$  than it is for the policy on  $(y)$ .
4. The net premium policy value at time 13 is lower for the policy on  $(x)$  than it is for the policy on  $(y)$ .

(A) None are true

(B) 1 only

(C) 1 and 2 only

(D) 1, 2, and 3 only

(E) All are true

36.18. [150-S87:A3](5 points) Net premium policy values at  $5\%$  interest have been calculated for a fully-discrete level annual premium whole life insurance of 1 issued to (30). In reviewing the work, you notice that the mortality rate used at age 39 is incorrect. The rate used is 0.00325; the correct value is 0.00535. Show that the correct net premium policy value at the end of the twentieth year is

$$
(2 0 V _ {3 0} - K) / (1 - K)
$$

where  ${}_{k}V_{30}$  is the net premium policy value at time  $k$  for this policy,  $K = {0.002}_{9}{E}_{30}\left( {1 - {}_{10}{V}_{30}}\right)$  and  ${}_{9}{E}_{30},{}_{10}{V}_{30}$  ,and  ${}_{20}{V}_{30}$  are calculated using the original (incorrect) table.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 739 -->

EXERCISES FOR LESSON 36
717

# Insurance-ratio formula

36.19. [CAS4-S83:18] The net single premium for a $10,000 whole life insurance policy issued to (40) is $4,000.

At the end of 10 years, the net premium policy value on a $50,000 whole life insurance policy issued to (30) is $7,000.

The net single premium for a $10,000 whole life insurance policy issued to (30) is $P$.

Determine $P$.

(A) Less than $2,850
(B) At least $2,850, but less than $2,900
(C) At least $2,900, but less than $2,950
(D) At least $2,950, but less than $3,000
(E) At least $3,000

36.20. [CAS4A-F93:18] (2 points) You are given:

i) $A_{x} = 20 / (100 - x)$
ii) $i = 0.05$

Calculate the net premium policy value at time 30 for a fully discrete whole life insurance of 1000 on (20).

(A) Less than 25
(B) At least 25, but less than 75
(C) At least 75, but less than 125
(D) At least 125, but less than 175
(E) At least 175

36.21. [CAS4A-S94:13] (2 points) You are given the following:

$$
\begin{array}{l}
\bar {A} _ {x + t} = \frac {t}{1 0 0 - x} + \left(1 - \frac {t}{1 0 0 - x}\right) \bar {A} _ {x} \quad \text{for } x < 100 \text{ and } 0 < t < 100 - x \\
\delta = 0.10 \\
\bar {A} _ {5 0} = 0.125 \\
\end{array}
$$

Determine the net premium policy value at time 25 for a fully continuous whole life insurance on (50) of 1.

(A) Less than 0.38
(B) At least 0.38, but less than 0.46
(C) At least 0.46, but less than 0.54
(D) At least 0.54, but less than 0.62
(E) At least 0.62

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 740 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

Use the following information for questions 36.22 through 36.24:

A whole life insurance pays 1000 at the end of the year of death of (10). Premiums are payable annually to age 55. The net premium for the first 15 years is $1000P_{10}$, followed by an increased level net premium for the next 30 years.

You are given:

i) $A_{10} = 0.04$
ii) $A_{25} = 0.08$
iii) $\bar{a}_{10} = 16$
iv) $\bar{a}_{10:\overline{151}} = 10$
v) $\bar{a}_{10:\overline{451}} = 15$
vi) $\bar{a}_{25:\overline{501}} = 12.78$

36.22. [150-F89:A1(a)] Calculate the level net premium payable at ages 25 through 54.

36.23. [150-F89:A1(b)] Calculate the policy value at the end of year 15.

36.24. [150-F89:A1(c)] At the end of 15 years, the policyholder has the option to continue with the same net premium as in the first 15 years until age 55 in return for a reduction of the death benefit to $B$ for death after age 25.

Calculate $B$.

36.25. For a fully discrete whole life insurance of 1 on (40) with benefits payable at the end of the year of death, you are given:

i) The policy value at time 10 is 0.2.
ii) $A_{40:\overline{101}}^1 = 0.05$
iii) $A_{40:\overline{101}} = 0.50$
iv) $d = 0.06$

Calculate the annual net premium for a fully discrete 10-pay whole life insurance of 1 on (40).

36.26. [CAS4A-S95:13] (2 points) Joey, age 20, purchases a whole life policy. He pays annual premiums at the beginning of each year, and the death benefit is payable at the end of the year of death. After 30 years, the net premium policy value is $250.

You are given that:

$$
i = 0.05
$$

$$
A_x = \frac{1}{100 - x} \cdot \frac{1}{i} \text{ for } x < 80
$$

Determine the death benefit.

(A) Less than $1,200
(B) At least $1,200, but less than $1,300
(C) At least $1,300, but less than $1,400
(D) At least $1,400, but less than $1,500
(E) At least $1,500

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 741 -->

EXERCISES FOR LESSON 36
719

36.27. A special whole life insurance on (40) pays a benefit at the end of the year of death. The benefit is 1000 during the first 20 years and 2000 thereafter. Premiums are payable annually for life. The annual net premium for the first 20 years is the same as for a similar whole life insurance policy with level face amount of 1000, and is $P$ thereafter.

You are given:

i) $A_{40} = 0.2$
ii) The initial net premium is 9.5.
iii) $A_{60} = 0.4$

Determine $P$.

36.28. [MLC-S07:3] For a fully discrete whole life insurance of 1000 on the select life [60]:

i) Ultimate mortality follows the Standard Ultimate Life Table.
ii) The select period is 3 years.
iii) $i = 0.05$
iv) $1000A_{[60]} = 269.00$

Calculate $S/V$, the net premium policy value at the end of year 5 for this insurance.

36.29. [150-F87:5, 150-S91:5, CAS4A-F96:15, and 1999 C3 Sample:4] $0L$ is the loss at issue random variable for a fully continuous whole life insurance of 1 on (30). The premium is determined by the equivalence principle.

You are given:

- The expected present value of 1 payable at the moment of death of (50) is 0.70.
- The second moment of the present value of 1 payable at the moment of death of (30) is 0.30.
- The variance of $0L$ is 0.20.

Calculate the net premium policy value at time 20 for a fully continuous whole life insurance of 1 on (30).

(A) 0.2
(B) 0.3
(C) 0.4
(D) 0.5
(E) 0.6

36.30. [150-S89:16] You are given:

i) $\tilde{A}_{1:11}^{1} = 0.135$
ii) $tE_x = 0.45$
iii) $\tilde{A}_{x + t} = 0.52$

Calculate the net premium policy value at time $t$ for a fully continuous whole life insurance of 1 on $(x)$.

(A) 0.22
(B) 0.24
(C) 0.30
(D) 0.39
(E) 0.49

36.31. [3-F01:16] For a fully continuous whole life insurance of 1 on (40), you are given:

i) Mortality follows $l_{x} = 10(100 - x)$, $0 \leq x \leq 100$.
ii) $i = 0.05$
iii) The following annuity-certain values:

$$
\begin{array}{l}
\tilde{a}_{401} = 17.58 \\
\tilde{a}_{501} = 18.71 \\
\tilde{a}_{601} = 19.40 \\
\end{array}
$$

Calculate the net premium policy value at the end of year 10 for this insurance.

(A) 0.075
(B) 0.077
(C) 0.079
(D) 0.081
(E) 0.083

Multiple choice sample questions: 7.18

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 742 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

# Solutions

36.1. policy values are expected values of future losses and therefore are additive: the policy value of a combination of benefits is the sum of the policy values for each benefit separately. Therefore the policy value for an endowment insurance is the sum of the policy value for the pure endowment and the policy value for the term insurance.

Let's calculate the policy value for a 20-year endowment insurance on (50) using the annuity-ratio formula.

$$
{ } _ { 1 0 } V = 1 - \frac { \bar { a } _ { 6 0 : \overline { { 1 0 } } } } { \bar { a } _ { 5 0 : \overline { { 5 0 } } } } = 1 - 0 . 7 = 0 . 3
$$

The 20-year pure endowment on (50) has annual net premium  $_{20}E_{50} / \bar{a}_{50:\overline{50}}$ , so its policy value is

$$
{ } _ { 1 0 } V = { } _ { 1 0 } E _ { 6 0 } - \left( \frac { { } _ { 2 0 } E _ { 5 0 } } { \bar { a } _ { 5 0 : \overline { { 5 0 } } } } \right) \bar { a } _ { 6 0 : \overline { { 1 0 } } } = 0 . 9 - ( 0 . 8 6 ) ( 0 . 7 ) = 0 . 2 9 8
$$

So the net premium policy value of a 20-year term insurance on (50) is  $0.3 - 0.298 = \boxed{0.002}$ .

It is also possible to get the answer in a straightforward manner using the prospective formula:

$$
\begin{array}{l} { } _ { 1 0 } V = A _ { 6 0 : \overline { { 1 0 } } } ^ { 1 } - P \bar { a } _ { 6 0 : \overline { { 1 0 } } } \\ = A _ {6 0: \overline {1 0 1}} - _ {1 0} E _ {6 0} - \frac {A _ {5 0 : \overline {5 0 1}} ^ {1}}{\bar {a} _ {5 0 : \overline {5 0 1}}} \bar {a} _ {6 0: \overline {1 0 1}} \\ = 1 - d \bar {a} _ {6 0: \overline {1 0 1}} - 0. 9 - \left(\frac {1 - d \bar {a} _ {5 0 : \overline {5 0 1}} - 0 . 8 6}{\bar {a} _ {5 0 : \overline {5 0 1}}}\right) \bar {a} _ {6 0: \overline {1 0 1}} \\ = 0. 1 - d \bar {a} _ {6 0: \overline {1 0 1}} - 0. 1 4 (0. 7) + d \bar {a} _ {6 0: \overline {1 0 1}} \\ = 0. 1 - 0. 0 9 8 = \boxed {0. 0 0 2} \\ \end{array}
$$

36.2. 1 is the annuity-ratio formula and is correct. ☑

2 would be the prospective formula if it had  $\bar{a}_{x + t}$  instead of  $\bar{a}_x$ .

3 is the retrospective formula and is correct. ☑(C)

36.3. The net amount of risk is 1000 minus the policy value. This is convenient for use with the annuity-ratio formula, which is based on the complement of the policy value. In the following solution, International Actuarial Notation for policy values (which you're not responsible for) is used. In this notation, the right subscript is the subscript of the endowment which the policy value is for. You are not responsible for this notation, but it helps distinguish the three policy values we work with.

$$
\begin{array}{l} 1 - _ {1 7} V _ {4 5: \overline {{5 0 1}}} = (1 - _ {2} V _ {4 5: \overline {{5 0 1}}}) (1 - _ {1 5} V _ {4 7: \overline {{1 8 1}}}) \\ 0. 2 0 1 = 0. 9 2 3 8 \left(1 - _ {1 5} V _ {4 7: \overline {{1 8 1}}}\right) \\ 1 - _ {1 5} V _ {4 7: \overline {1 8 1}} = \frac {0 . 2 0 1}{0 . 9 2 3 8} = 0. 2 1 7 5 8 0 \\ \end{array}
$$

The answer is  $_{15}V = 50,000(1 - 0.217580) = \boxed{39,121.02}$ . (C)

36.4. Use the annuity-ratio formula.

$$
{ } _ { 5 } \tilde { V } ( \tilde { A } _ { 3 0 : \overline { { 5 0 1 } } } ) = 1 - \frac { \bar { a } _ { 3 5 : \overline { { 1 5 } } } } { \bar { a } _ { 3 0 : \overline { { 5 0 1 } } } } = 1 - \frac { 1 2 . 3 4 } { 1 4 . 6 3 } = \boxed { 0 . 1 5 6 5 2 8 } . \quad ( B )
$$

$\delta$  was provided to confuse you.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 743 -->

EXERCISE SOLUTIONS FOR LESSON 36
721

36.5. The policy value for a unit whole life is calculated using the annuity-ratio formula:

$$
{ } _ { 5 } V = 1 - \frac { \bar { a } _ { 3 5 } } { \bar { a } _ { 3 0 } } = 1 - \frac { 2 2 . 0 1 9 3 } { 2 3 . 4 7 7 6 } = 0 . 0 6 2 1 2
$$

The policy value for a unit 15-year term is calculated using the prospective method:

$$
\begin{array}{l} { } _ { 5 } V = A _ { 3 5 : \overline { { 1 0 } } } ^ { 1 } - \frac { A _ { 3 0 : \overline { { 1 5 } } } ^ { 1 } } { \bar { a } _ { 3 0 : \overline { { 1 5 } } } } \bar { a } _ { 3 5 : \overline { { 1 0 } } } \\ = 0. 0 2 9 1 - \frac {0 . 0 3 5 1}{1 2 . 0 9 5 7} (8. 6 7 4 5) = 0. 0 0 3 9 3 \\ \end{array}
$$

The difference for a $10,000 policy is 10,000(0.06212 - 0.00393) = 582. (D)

36.6. We use the annuity-ratio formula with chaining. In the following, the right subscript on $V$ indicates the issue age.

$$
\begin{array}{l} 1 - _ {3} V _ {3 0} = \left(1 - _ {2} V _ {3 0}\right) \left(1 - _ {1} V _ {3 2}\right) \\ 0. 9 = \left(\frac {\bar {a} _ {3 2}}{\bar {a} _ {3 0}}\right) (0. 9 5) \\ \left(\frac {\bar {a} _ {3 2}}{\bar {a} _ {3 0}}\right) = \frac {1 8}{1 9} \\ \bar {a} _ {3 2} = \frac {1 8 (2 0)}{1 9} = 1 8. 9 4 7 3 7 \\ a _ {3 2} = \bar {a} _ {3 2} - 1 = 1 7. 9 4 7 3 7 \\ \bar {a} _ {3 0: \overline {{1 1}}} = 1 \\ 1 - \frac {\bar {a} _ {3 0 : \overline {{1 1}}}}{a _ {3 2}} = 1 - \frac {1}{1 7 . 9 4 7 3 7} = \boxed {0. 9 4 4 2 8 2} \quad (C) \\ \end{array}
$$

36.7. We use ${}_{1}V_{x} = 1 - \bar{a}_{x + 1} / \bar{a}_{x}$

$$
\begin{array}{l} 0. 5 = 1 - \frac {1 . 1}{\bar {a} _ {x}} \\ \bar {a} _ {x} = 2. 2 \\ P = \frac {1}{\bar {a} _ {x}} - d \\ \frac {4}{1 1} = \frac {1}{2 . 2} - d \\ d = \frac {1}{1 1} \\ i = \frac {d}{1 - d} = \boxed {0. 1 0} \quad (D) \\ \end{array}
$$

36.8. Each policy value is calculated using the annuity-ratio formula. In the following, the right subscript on $V$ is the issue age.

$$
\begin{array}{l} { } _ { 2 } V _ { 3 0 } = 1 - \frac { 9 } { 1 0 } = 0 . 1 \\ { } _ { 2 } V _ { 3 2 } = 1 - \frac { 8 . 1 } { 9 } = 0 . 1 \\ { } _ { 2 } V _ { 3 4 } = 1 - \frac { 7 . 2 } { 8 . 1 } = \frac { 1 } { 9 } \\ 0. 1 + 0. 1 + \frac {1}{9} = \boxed {0. 3 1 1 1 1} \quad (D) \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 744 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

36.9. Use the annuity-ratio formula.

$$
{ } _ { 1 0 } V = 1 - \frac { 1 5 } { 1 7 } = \boxed { 0 . 1 1 7 6 4 7 } \quad ( \mathbf { A } )
$$

36.10. The annuity-ratio formula, equation (36.1), seems as good as any to use here.

$$
\begin{array}{l}
\bar {a} _ {4 0} = \frac {1}{0 . 0 8 + 0 . 0 8} = 6. 2 5 \\
\bar {a} _ {3 0} = \int_ {0} ^ {1 0} e ^ {- (0. 0 8 + 0. 0 5) t} d t + e ^ {- 1. 3} \bar {a} _ {4 0} \\
= \frac {1 - e ^ {- 1 . 3}}{0 . 1 3} + e ^ {- 1. 3} (6. 2 5) = 7. 2 9 9 2 \\
\end{array}
$$

$$
{ } _ { 1 0 } V = 1 - \frac { 6 . 2 5 } { 7 . 2 9 9 2 } = \boxed { 0 . 1 4 3 7 } \quad ( \mathbf { A } )
$$

36.11. Chain the policy values using the annuity-ratio formula. In the following, the right subscript on $V$ indicates the issue age.

$$
\begin{array}{l}
1 - _ {2 0} V _ {2 5} = \left(1 - _ {1 0} V _ {2 5}\right) \left(1 - _ {1 0} V _ {3 5}\right) \\
1 - _ {2 0} V _ {2 5} = (0. 9) (0. 8) = 0. 7 2 \\
\end{array}
$$

$$
{ } _ { 2 0 } V _ { 2 5 } = \boxed { 0 . 2 8 } \quad ( \mathbf { D } )
$$

36.12. To use the prospective formula, we need $\bar{a}_{x + 10}$, $A_{x + 10}$, and the premium. We use the annuity-ratio formula to get $\bar{a}_{x + 10}$.

$$
\begin{array}{l}
1 - \frac {\bar {a} _ {x + 1 0}}{\bar {a} _ {x}} = 0. 2 \\
1 - \frac {\bar {a} _ {x + 1 0}}{5} = 0. 2 \\
\bar {a} _ {x + 1 0} = 4 \\
\end{array}
$$

To get the premium, we note that $A_{x} = 1 - d\bar{a}_{x} = 1 - (0.10)(5) = 0.5$. Since this policy doesn't have a death benefit in the first year, the present value of the benefits is $5000(A_{x} - vq_{x}) = 5000(0.5 - 0.9(0.05)) = 2275$, so the premium is $2275 / 5 = 455$. $A_{x + 10} = 1 - d\bar{a}_{x + 10} = 1 - 0.1(4) = 0.6$. The net premium policy value is

$$
{ } _ { 1 0 } V = 5 0 0 0 ( 0 . 6 ) - 4 5 5 ( 4 ) = \boxed { 1 1 8 0 } \quad ( \mathbf { D } )
$$

36.13. By the annuity-ratio formula for net premium policy values, equation (36.1) on page 709, condition (iii) implies $1 - \bar{a}_{50} / \bar{a}_{40} = 1 - \bar{a}_{53} / \bar{a}_{40}$, so $\bar{a}_{53} = \bar{a}_{50}$. Let $y = vp_x$ with $x = 50, 51, 52$. By annuity recursion, equation (23.1) on page 491 extended to 3 years,

$$
\bar {a} _ {5 0} = 1 + y + y ^ {2} + y ^ {3} \bar {a} _ {5 3} = 1 + y + y ^ {2} - y ^ {3} \bar {a} _ {5 0}
$$

$$
\begin{array}{l}
1 0 (1 - y ^ {3}) = 1 + y + y ^ {2} \\
1 0 (1 - y) = 1 \quad \text {using} \quad 1 - y ^ {3} = (1 - y) (1 + y + y ^ {2}) \\
y = 0. 9 \\
\frac {p _ {5 0}}{1 . 0 6} = 0. 9 \\
p _ {5 0} = \boxed {0. 9 5 4} \quad (\mathbf {D}) \\
\end{array}
$$

The official solution has a slicker alternative; you can prove $_nV$ is constant for $n = 10, 11, 12, 13$, and then you only have to do a one-year recursion on annuities instead of a three-year recursion.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 745 -->

EXERCISE SOLUTIONS FOR LESSON 36
723

36.14. By the annuity-ratio formula, the policy value of the endowment insurance on $(x)$ can be expressed as

$$
{}_kV = 1 - \frac{\bar{a}_{x+k:\overline{n-k}}}{\bar{a}_x:\overline{n}}
$$

Thus, its complement, the ratio of the two annuities, is 0.8. Similarly, the complement of the policy value of the endowment on $(x + k)$ is the ratio of an annuity on $(x + 2k)$ over an annuity on $(x + k)$. However, we're given

$$
\begin{array}{l}
\frac{\bar{a}_{x+2k:\overline{n-2k}}}{\bar{a}_{x+k:\overline{n-k}}} = \frac{2\bar{a}_{x+k:\overline{n-k}} - \bar{a}_x:\overline{n}}{\bar{a}_{x+k:\overline{n-k}}} \\
= 2 - \frac{1}{0.8} = 0.75
\end{array}
$$

Therefore, the policy value of the endowment insurance on $(x + k)$ is $1 - 0.75 = \boxed{0.25}$. (B)

36.15. We calculate $\bar{a}_x$ and then $\bar{a}_{x+t+1}$ using the annuity-ratio formula.

$$
\begin{array}{l}
1 - {}_tV = 0.900 = \frac{10.0}{\bar{a}_x} \\
\bar{a}_x = \frac{100}{9} \\
1 - {}_{t+1}V = 0.873 = \frac{\bar{a}_{x+t+1}}{100/9} \\
\bar{a}_{x+t+1} = 9.7
\end{array}
$$

Now we use the $P = 1 / \bar{a}_{x + t + 1} - d$ formula to back out $d$.

$$
\begin{array}{l}
0.043 = P = \frac{1}{9.7} - d \\
d = \frac{1}{9.7} - 0.043 = \boxed{0.0601} \tag{C}
\end{array}
$$

36.16. Net premium policy value is expected value. The expected value of the loss is the expected value of the expected value of the loss given the year of death. So we can use the expected value of the death benefit given the year of death as if it is equal to $0.2(1000) = 200$ and is not random. The same applies to premium; we can treat the premium as if it is level and equal to its expected value each year. We calculate the policy value using the annuity-ratio formula.

$$
\begin{array}{l}
{}_{10}V = 200 \left(1 - \frac{\bar{a}_{35}}{\bar{a}_{25}}\right) \\
= 200 \left(1 - \frac{18.9728}{19.7090}\right) = \boxed{7.47}
\end{array}
$$

36.17. For the policy value on $(x)$ to be less than the policy value on $(y)$, we need

$$
\begin{array}{l}
1 - \frac{\bar{a}_{x+t}}{\bar{a}_x} < 1 - \frac{\bar{a}_{y+t}}{\bar{a}_y} \\
\frac{\bar{a}_{x+t}}{\bar{a}_x} > \frac{\bar{a}_{y+t}}{\bar{a}_y} \\
\frac{\bar{a}_{x+t}}{\bar{a}_{y+t}} > \frac{\bar{a}_x}{\bar{a}_y}
\end{array}
$$

We compute the five ratios of annuities.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 746 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

|  t | $\bar{a}_{x+t}/\bar{a}_{y+t}$  |
| --- | --- |
|  0 | 0.80500  |
|  10 | 0.81988  |
|  11 | 0.81013  |
|  12 | 0.81046  |
|  13 | 0.80743  |

We see the ratios at times 10–13 are all higher than the ratio at 0. (E)

36.18. We will use primes for functions based on corrected mortality. The net premium policy value at time 20 is $1 - \bar{a}_{50} / \bar{a}_{30}$, and $\bar{a}_{50}$ is unaffected by the error. To determine the effect on $\bar{a}_{30}$, we express it in terms of $\bar{a}_{39}$ and then $\bar{a}_{40}$:

$$
\bar{a}_{30} = \bar{a}_{30:91} + 9 E_{30} \bar{a}_{39} \tag{*}
$$

and

$$
\bar{a}_{39} = 1 + v p_{39} \bar{a}_{40}
$$

But $p_{39}' = p_{39} - 0.0021$ and $v = 1/1.05$, so

$$
\begin{aligned}
\bar{a}_{39}' &amp;= 1 + v p_{39}' \bar{a}_{40} \\
&amp;= 1 + v (p_{39} - 0.0021) \bar{a}_{40} \\
&amp;= 1 + v p_{39} \bar{a}_{40} - 0.0021 v \bar{a}_{40} \\
&amp;= \bar{a}_{39} - 0.002 \bar{a}_{40}
\end{aligned}
$$

Plugging into equation $(^{*})$,

$$
\bar{a}_{30}' = \bar{a}_{30:91} + 9 E_{30} (\bar{a}_{39} - 0.002 \bar{a}_{40}) = \bar{a}_{30} - 9 E_{30} (0.002 \bar{a}_{40})
$$

Note that in the $K$ formula, $1 - _{10}V_{30} = \bar{a}_{40} / \bar{a}_{30}$ by the annuity-ratio formula. So $K$ can be expressed as $0.002(9E_{30})\bar{a}_{40} / \bar{a}_{30}$, and

$$
\bar{a}_{30}' = \bar{a}_{30} (1 - K)
$$

Then

$$
\begin{aligned}
_{20}V_{30}' &amp;= 1 - \frac{\bar{a}_{50}}{\bar{a}_{30}'} \\
&amp;= \frac{\bar{a}_{30}' - \bar{a}_{50}}{\bar{a}_{30}'} \\
&amp;= \frac{\bar{a}_{30} (1 - K) - \bar{a}_{30}}{\bar{a}_{30} (1 - K)} \\
&amp;= \frac{1 - K - \bar{a}_{50} / \bar{a}_{30}}{1 - K} \\
&amp;= \frac{_{20}V_{30} - K}{1 - K}
\end{aligned}
$$

where we used $_{20}V_{30} = 1 - \bar{a}_{50} / \bar{a}_{30}$ in the last step.

36.19. We use the insurance-ratio formula.

$$
_{10}V_{30} = \frac{A_{40} - A_{30}}{1 - A_{30}}
$$

$$
\frac{7000}{50,000} = \frac{4000 / 10,000 - A_{30}}{1 - A_{30}}
$$

$$
0.14 - 0.14 A_{30} = 0.4 - A_{30}
$$

$$
A_{30} = \frac{0.26}{0.86} = 0.302326
$$

$$
P = 10,000 A_{30} = \$3023.26 \tag{E}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 747 -->

EXERCISE SOLUTIONS FOR LESSON 36
725

36.20. $A_{20} = 0.25$ and $A_{50} = 0.4$. We use the insurance-ratio formula.

$$
1000_{30}V = 1000\left(\frac{0.4 - 0.25}{1 - 0.25}\right) = \boxed{200} \quad \text{(E)}
$$

$i$ is extraneous.

36.21. $\tilde{A}_{75} = \frac{25}{50} + \left(1 - \frac{25}{50}\right)(0.125) = \frac{9}{16}$. We use the insurance-ratio formula.

$$
{}_25\tilde{V}(\tilde{A}_{50}) = \frac{\frac{9}{16} - \frac{1}{8}}{1 - \frac{1}{8}} = \frac{1}{2} = \boxed{0.5} \quad \text{(C)}
$$

Actually, you don't need $\tilde{A}_{50}$. From the recursive formula with $x = 50$ and $t = 25$,

$$
\tilde{A}_{75} = \frac{25}{50} + \frac{25}{50}\tilde{A}_{50} = 0.5 + 0.5\tilde{A}_{50}
$$

and from the recursive formula,

$$
{}_25\tilde{V} = \frac{0.5 - 0.5\tilde{A}_{50}}{1 - \tilde{A}_{50}} = \boxed{0.5}
$$

36.22. Let $P$ be the premium for ages 25 through 54.

First, let's consider a shortcut approach. First do the next exercise, which is fast. From the next exercise, we conclude that $_{15}V = 41\frac{2}{3}$. Now, by the prospective formula,

$$
\begin{array}{l}
{}_{15}V = 1000A_{25} - P\tilde{a}_{25:50} \\
41\frac{2}{3} = 80 - P(12.78) \\
P = \frac{80 - 41\frac{2}{3}}{12.78} = \boxed{3}
\end{array}
$$

If you're not happy with doing part (b) before part (a), here's a first principles method to calculate $P$. We begin with setting the insurance equal to the sum of the 45 premiums:

$$
1000A_{10} = 1000P_{10}\tilde{a}_{10:15} + P_{15}\tilde{a}_{10:50} \quad (*)
$$

To derive $_{15}\tilde{a}_{10:50}$, we split the 45-year annuity into two pieces:

$$
\begin{array}{l}
\tilde{a}_{10:45} = \tilde{a}_{10:15} + {}_{15}\tilde{a}_{10:50} \\
15 = 10 + {}_{15}\tilde{a}_{10:50} \\
{}_{15}\tilde{a}_{10:50} = 5
\end{array}
$$

Also, $1000P_{10} = 1000A_{10}/\tilde{a}_{10} = 40/16 = 2.5$. We now substitute known values into $(*)$ and solve for $P$.

$$
\begin{array}{l}
40 = (2.5)(10) + (P)(5) \\
5P = 15 \\
P = \boxed{3}
\end{array}
$$

36.23. In the first 15 years the given insurance has the same premiums and benefits as a whole life insurance for 1000, so the given insurance's policy value is the same as the policy value for whole life. To calculate the whole life policy value, we can use the insurance-ratio formula, equation (36.2):

$$
{}_15V = 1000\left(\frac{A_{25} - A_{10}}{1 - A_{10}}\right) = \frac{40}{0.96} = \frac{1000}{24} = \boxed{41\frac{2}{3}}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 748 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

36.24. At age 25, we equate the policy value plus the expected present value of future premiums to the expected present value of future benefits. As before, $P_{10}$ is the initial premium, which now is the annual premium in all years.

$$
\begin{array}{l}
{}_{15}V + 1000P_{10} \bar{a}_{25: \overline{501}} = BA_{25} \\
\frac{1000}{24} + \frac{1000}{400}(12.78) = B(0.08) \\
B = \frac{73.617}{0.08} = \boxed{920.21}
\end{array}
$$

36.25. From $_{10}V = 0.2$, we have by the insurance-ratio formula

$$
\begin{array}{l}
0.2 = \frac{A_{50} - A_{40}}{1 - A_{40}} \\
0.2(1 - A_{40}) = A_{50} - A_{40} \\
A_{50} = 0.8A_{40} + 0.2
\end{array}
$$

From the term insurance and pure endowment to (40), we have

$$
A_{40} = A_{40: \overline{101}} + A_{40: \overline{101}} \cdot A_{50} = 0.05 + 0.5A_{50}
$$

We solve for $A_{40}$

$$
\begin{array}{l}
A_{40} = 0.05 + 0.5(0.8A_{40} + 0.2) = 0.15 + 0.4A_{40} \\
A_{40} = \frac{0.15}{0.6} = 0.25
\end{array}
$$

To calculate the 10-pay premium, we need $\bar{a}_{40: \overline{101}}$.

$$
\begin{array}{l}
\bar{a}_{40: \overline{101}} = \frac{1 - A_{40: \overline{101}}}{d} = \frac{1 - 0.05 - 0.50}{0.06} = 7.5 \\
P = \frac{A_{40}}{\bar{a}_{40: \overline{101}}} = \frac{0.25}{7.5} = \boxed{0.0333333}
\end{array}
$$

36.26. $A_{20} = 1 / (80(0.05)) = 0.25$ and $A_{50} = 1 / (50(0.05)) = 0.4$, so by the insurance-ratio formula,

$$
{}_{30}V = \frac{0.4 - 0.25}{1 - 0.25} = 0.2
$$

The death benefit is therefore $\$250/0.2 = \boxed{\$1,250}$. (B)

36.27. The retrospective policy value for our policy is the same as for a standard whole life insurance of 1000. Using the insurance-ratio formula, that is

$$
1000_{20}V_{40} = 1000\left(\frac{0.4 - 0.2}{1 - 0.2}\right) = 250
$$

Prospectively, the net premium policy value for our special policy can be expressed as $2000A_{60} - P\bar{a}_{60} = 800 - P\bar{a}_{60}$. Let's calculate $\bar{a}_{60}$. To do this, let's back out $d$.

$$
\begin{array}{l}
0.0095 = \frac{dA_{40}}{1 - A_{40}} \\
0.0095 = \frac{0.2d}{0.8} \\
d = \frac{0.0095(0.8)}{0.2} = 0.038 \\
\bar{a}_{60} = \frac{1 - A_{60}}{d} = \frac{1 - 0.4}{0.038} = 15.78947
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 749 -->

EXERCISE SOLUTIONS FOR LESSON 36
727

Now we can back out $P$ from the time-20 policy value.

$$
250 = 800 - 15.78947P
$$

$$
P = \frac{550}{15.78947} = \boxed{34.83}
$$

36.28. The insurance-ratio formula, formula 36.2 on page 710, seems like the easiest one to use, since we have $A_{65}$ in the table and we're given $A_{[60]}$.

$$
1000_5 V_{[60]} = 1000 \left(\frac{A_{65} - A_{[60]}}{1 - A_{[60]}}\right) = 1000 \left(\frac{0.35477 - 0.269}{1 - 0.269}\right) = \boxed{117.33}
$$

36.29. We will use the insurance-ratio formula, but first we must calculate $\tilde{A}_{30}$

$$
\operatorname{Var}(0L) = \frac{\tilde{A}_{30} - \tilde{A}_{30}^2}{(1 - \tilde{A}_{30})^2}
$$

$$
0.2 = \frac{0.3 - \tilde{A}_{30}^2}{(1 - \tilde{A}_{30})^2}
$$

$$
0.3 - \tilde{A}_{30}^2 = 0.2(1 - \tilde{A}_{30})^2 = 0.2\tilde{A}_{30}^2 - 0.4\tilde{A}_{30} + 0.2
$$

$$
1.2\tilde{A}_{30}^2 - 0.4\tilde{A}_{30} - 0.1 = 0
$$

$$
\tilde{A}_{30} = \frac{0.4 + \sqrt{0.4^2 + 4(1.2)(0.1)}}{2(1.2)} = \frac{1}{2}
$$

Now we use the insurance-ratio formula.

$$
\begin{array}{l}
_20V = \frac{\tilde{A}_{50} - \tilde{A}_{30}}{1 - \tilde{A}_{30}} \\
= \frac{0.70 - 0.50}{1 - 0.50} = \boxed{0.4} \tag{C}
\end{array}
$$

36.30. We need $\tilde{A}_x$ so that we can use the insurance-ratio formula. We use the recursive relation

$$
\begin{array}{l}
\tilde{A}_x = \tilde{A}_{x:\overline{1}}^1 + {}_t E_x \tilde{A}_{x+t} \\
= 0.135 + (0.45)(0.52) = 0.369
\end{array}
$$

Now we use the insurance-ratio formula.

$$
\begin{array}{l}
{}_t V = \frac{\tilde{A}_{x+t} - \tilde{A}_x}{1 - \tilde{A}_x} \\
= \frac{0.52 - 0.369}{1 - 0.369} = \boxed{0.2393} \tag{B}
\end{array}
$$

36.31. For uniform mortality, $\tilde{A}_x = \tilde{a}_{\overline{\omega} = \overline{31}} / (\omega - x)$. We'll use the insurance-ratio formula to calculate policy values.

$$
\begin{array}{l}
{}_{10}\bar{V} = \frac{\tilde{A}_{50} - \tilde{A}_{40}}{1 - \tilde{A}_{40}} \\
\tilde{A}_{40} = \frac{19.40}{60} = 0.3233 \\
\tilde{A}_{50} = \frac{18.71}{50} = 0.3742 \\
{}_{10}\bar{V}(\tilde{A}_{40}) = \frac{0.3742 - 0.3233}{1 - 0.3233} = \boxed{0.0752} \tag{A}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 750 -->

36. POLICY VALUES: SPECIAL FORMULAS FOR WHOLE LIFE AND ENDOWMENT INSURANCE

# Quiz Solutions

36-1. We'll evaluate $_{30}E_{35}$ as $_{10}E_{3520}E_{45}$ on the second line of the following.

$$
\begin{array}{l}
\bar{a}_{35: \overline{501}} = \bar{a}_{35} - {}_{30}E_{35} \bar{a}_{65} \\
= 18.9728 - (0.61069)(0.35994)(13.5498) = 15.9944
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{45: \overline{501}} = \bar{a}_{45} - {}_{20}E_{45} \bar{a}_{65} \\
= 17.8162 - (0.35994)(13.5498) = 12.9391
\end{array}
$$

$$
_{10}V = 10,000 \left(1 - \frac{12.9391}{15.9944}\right) = \boxed{1910.24}
$$

36-2. Using the insurance-ratio formula on policy in (i),

$$
\begin{array}{l}
_{20}V = \frac{A_{60: \overline{101}} - A_{40: \overline{501}}}{1 - A_{40: \overline{501}}} \\
0.5 = \frac{0.7 - A_{40: \overline{501}}}{1 - A_{40: \overline{501}}} \\
1 - 0.5 = 1 - \frac{0.7 - A_{40: \overline{501}}}{1 - A_{40: \overline{501}}} \\
0.5 = \frac{1 - 0.7}{1 - A_{40: \overline{501}}} \\
1 - A_{40: \overline{501}} = \frac{0.3}{0.5} = 0.6
\end{array}
$$

So the net single premium for a 30-year endowment of 1000 on (40) is $1000(1 - 0.6) = \boxed{400}$.

![img-2.jpeg](_assets/Lesson 36 - Policy Values - Special Formulas for Whole Life and Endowment Insurance/p750-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
