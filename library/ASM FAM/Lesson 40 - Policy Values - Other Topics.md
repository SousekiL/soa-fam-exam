<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 40 Policy Values: Other Topics -->



<!-- page 823 -->

Lesson 40

Policy Values: Other Topics

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 7.3, 7.4

# 40.1 Policy values on semicontinuous insurance

Suppose premiums are payable annually but the benefit is payable at the moment of death. Then in the prospective formula, $\tilde{A} - P\tilde{a}$, we need a continuous insurance for the first term, and $P = \tilde{A} / \tilde{a}$ requires a continuous insurance as well. For whole life or term insurance, if we assume uniform distribution of deaths, then $\tilde{A}_x = (i / \delta)A_x$ for all $x$, so both terms are multiplied by the same constant. Thus the semicontinuous policy value is $i / \delta$ times the fully discrete policy value.

For an endowment insurance with uniform distribution of deaths assumed, the semicontinuous policy value is not $i / \delta$ times the fully discrete policy value. However, it can be calculated using the prospective formula and multiplying insurances by $i / \delta$. Alternatively it can be decomposed into a term policy value and a pure endowment policy value; the former is multiplied by $i / \delta$.

EXAMPLE 40A For a 20-year endowment insurance of 1 on (45), you are given:

i) Benefits are payable at the moment of death, or at maturity.
ii) Premiums are payable annually.
iii) Mortality follows the Standard Ultimate Life Table, with uniform distribution of deaths between integral ages.
iv) $i = 0.05$

Calculate the net premium policy value at the end of year 5.

SOLUTION: Let's calculate the net premium policy value at time 5 for 20-year term insurance. We'll use actuarial notation for the policy values to distinguish between the term policy value and the pure endowment policy value.

$$
\begin{array}{l}
A _ {45: \underline {{2 0}}! 1} ^ {1} = A _ {45: \underline {{2 0}}! 1} - 2 0 E _ {4 5} = 0. 3 8 3 8 5 - 0. 3 5 9 9 4 = 0. 0 2 3 9 1 \\
\tilde {a} _ {4 5: \underline {{2 0}}! 1} = 1 2. 9 3 9 1 \\
P _ {4 5: \underline {{2 0}}! 1} ^ {1} = \frac {0 . 0 2 3 9 1}{1 2 . 9 3 9 1} = 0. 0 0 1 8 4 7 8 9 \\
1 5 E _ {5 0} = 5 E _ {5 0} 1 0 E _ {5 5} = (0. 7 7 7 7 2) (0. 5 9 3 4 2) = 0. 4 6 1 5 1 \\
A _ {5 0: \overline {{1 5}}! 1} ^ {1} = A _ {5 0} - 1 5 E _ {5 0} A _ {6 5} = 0. 1 8 9 3 1 - (0. 4 6 1 5 1) (0. 3 5 4 7 7) = 0. 0 2 5 5 8 \\
\tilde {a} _ {5 0: \overline {{1 5}}! 1} = \tilde {a} _ {5 0} - 1 5 E _ {5 0} \tilde {a} _ {6 5} = 1 7. 0 2 4 5 - (0. 4 6 1 5 1) (1 3. 5 4 9 8) = 1 0. 7 7 1 1 \\
5 V _ {4 5: \underline {{2 0}}! 1} ^ {1} = 0. 0 2 5 5 8 - (0. 0 0 1 8 4 7 8 9) (1 0. 7 7 1 1) = 0. 0 0 5 6 7 4 \\
\end{array}
$$

Calculate the net premium policy value at time 5 for a 20-year pure endowment.

$$
\begin{array}{l}
P _ {4 5: \underline {{2 0}}! 1} ^ {1} = \frac {2 0 E _ {4 5}}{\tilde {a} _ {4 5 : \underline {{2 0}}! 1}} = \frac {0 . 3 5 9 9 4}{1 2 . 9 3 9 1} = 0. 0 2 7 8 1 8 \\
5 V _ {4 5: \underline {{2 0}}! 1} ^ {1} = 1 5 E _ {5 0} - P _ {4 5: \underline {{2 0}}! 1} ^ {1} \tilde {a} _ {5 0: \overline {{1 5}}! 1} \\
= 0. 4 6 1 5 1 - (0. 0 2 7 8 1 8) (1 0. 7 7 1 1) = 0. 1 6 1 8 8 5 \\
\end{array}
$$

Thus the net premium policy value for an endowment insurance is

$$
5 V _ {4 5: \underline {{2 0}}! 1} = \frac {0 . 0 5}{\ln 1 . 0 5} (0. 0 0 5 6 7 4) + 0. 1 6 1 8 8 5 = \boxed {0. 1 6 7 7 0}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 824 -->

40. POLICY VALUES: OTHER TOPICS

![img-0.jpeg](_assets/Lesson 40 - Policy Values - Other Topics/p824-i0-img-0.jpeg)
Figure 40.1: Policy values for whole life insurance with annual premiums

## 40.2 Policy values between premium dates

Companies usually have to value policies between premium dates. For example, if they want to produce a financial statement as of December 31, only a few policies will have a premium due on December 31.

The policy value between premium dates is defined the same way as the policy value on a premium date: the EPV of future benefits (and expenses for gross premium policy values) minus the EPV of future premiums. However, it may be awkward computing these EPV's off a premium date. The recursive formula is helpful.

For example, if a policy is fully discrete and we wish to compute the net premium policy value at time $k + s$, $k$ an integer and $0 < s < 1$, start with $_kV$, and follow these steps:

i) An annual premium is paid at the beginning of the year. Add $\pi_{k+1}$, the premium payable at time $k$ for year $k + 1$.
ii) The net premium policy value is accumulated for part of a year with interest. Multiply $_kV + \pi_{k+1}$ by $(1 + i)^s$.
iii) If death occurs, then the death benefit, discounted from the end of the year, is paid. Subtract $b_{k+1} s q_{x+k} v^{1-s}$.
iv) Express the result per survivor. Divide by $s p_{x+k}$.

The exact formula is

$$
k + s V = \frac {\left(k V + \pi_{k+1}\right) (1 + i) ^ {s} - b_{k+1} s q_{x+k} v ^ {1-s}}{s p_{x+k}} \tag{40.1}
$$

If uniform distribution of deaths between integral ages is assumed, this can be simplified to

$$
k + s V = \frac {\left(k V + \pi_{k+1}\right) (1 + i) ^ {s} - s b_{k+1} q_{x+k} v ^ {1-s}}{1 - s q_{x+k}} \tag{40.2}
$$

The traditional approximation method used by insurance companies for fractional durations is linear interpolation between the policy value at time $k^{+}$, which includes premiums and expenses paid at time $k$, and the policy value at time $k + 1$. In other words:

$$
k + s V = (1 - s) \left(k V + \pi_{k+1}\right) + s_{k+1} V \tag{40.3}
$$

Figure 40.1 shows the pattern of policy values for an annual premium whole life policy. The policy value jumps up each year as the premium is paid, and then moves pretty flatly due to offsetting increases with interest and decreases with mortality. The pattern looks more wobbly for term insurance (Figure 40.2), where the increase for interest is small due to the low policy values.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 825 -->

40.2. POLICY VALUES BETWEEN PREMIUM DATES

![img-1.jpeg](_assets/Lesson 40 - Policy Values - Other Topics/p825-i0-img-1.jpeg)
Figure 40.2: Policy values for term insurance with annual premiums

EXAMPLE 40B For a fully discrete insurance of 1000 on  $(x)$ , you are given:

i) Deaths are uniformly distributed between integral ages.
ii)  $9V = 100$
iii)  $q_{x + 9} = 0.05$
iv)  $i = 0.25$
v) The net premium is 20.

Calculate  $9.5V$  exactly and using the traditional approximation.

SOLUTION: For the exact method, the recursion is

$$
\begin{array}{l} { } _ { 9 . 5 } V = \frac { ( 9 V + \pi _ { 9 } ) ( 1 + i ) ^ { 0 . 5 } - 0 . 5 b _ { k + 1 } q _ { x + 9 } ( 1 + i ) ^ { - 0 . 5 } } { 1 - 0 . 5 q _ { x + 9 } } \\ = \frac {1 2 0 (1 . 2 5 ^ {0 . 5}) - 2 5 (1 . 2 5 ^ {- 0 . 5})}{0 . 9 7 5} = \boxed {1 1 4 . 6 7} \\ \end{array}
$$

For the traditional method, we'll develop  $_{10}V$  recursively.

$$
\begin{array}{l} { } _ { 1 0 } V = \frac { ( 9 V + \pi _ { k } ) ( 1 + i ) - 1 0 0 0 q _ { x + 9 } } { 1 - q _ { x + 9 } } \\ { } _ { 1 0 } V = \frac { 1 2 0 ( 1 . 2 5 ) - 5 0 } { 0 . 9 5 } = 1 0 5 . 2 6 3 2 \quad \square \\ \end{array}
$$

The traditional approximation is  $9.5V = 0.5(100 + 20 + 105.2632) = \boxed{112.63}$ .

![img-2.jpeg](_assets/Lesson 40 - Policy Values - Other Topics/p825-i1-img-2.jpeg)

Quiz 40-1 For a whole life insurance of 1 on (60), the net premium policy value after 12.25 years is 0.2559. You are given:

i) The net premium policy value was calculated with an approximation using linear interpolation.
ii)  $\bar{a}_{72} = 5.9$
iii)  $\bar{a}_{73} = 5.65$
iv)  $d = 0.05$

Determine  $\bar{a}_{60}$

While the above discussion dealt with annual premium and annual death benefit, similar methods can be used for  $1/m$ thly premiums and  $n$ thly death benefits, with  $m$  not necessarily equal to  $n$ . For example, if premiums are

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 826 -->

40. POLICY VALUES: OTHER TOPICS

Table 40.1: Summary of formulas and concepts in this lesson

|  Valuation between premium dates  |   |
| --- | --- |
|  Exact formula: |   |
|  k+sV = (kV + Pk+1)(1 + i)s - bk+1sqx+k v1-s | (40.1)  |
|  spx+k |   |
|  Exact formula with UDD: |   |
|  k+sV = (kV + Pk+1)(1 + i)s - sbk+1qx+k v1-s | (40.2)  |
|  1 - sqx+k |   |
|  Traditional approximation (linear interpolation): |   |
|  k+sV = (1 - s)(kV + Pk+1) + sk+1V | (40.3)  |

payable quarterly, and one wanted the policy value 5 months after the anniversary, the approximation would be  $1/3$  of the sum of the policy value at 3 months and  $1/4$  of an annual premium, plus  $2/3$  of the policy value at 6 months. If the policy value is 120 at 3 months and 126 at 6 months and the annual premium is 12, this adds up to  $1/3(120 + 3) + 2/3(126) = 125$ .

# Exercises

# Semicontinuous policy value

40.1. For a 10-year endowment insurance of 1000 on (50), you are given:

i)  $l_{x} = 10(100 - x), 0 \leq x \leq 100$
ii)  $i = 0.04$
iii) Benefits are payable at the moment of death.
iv) Deaths are uniformly distributed between integral ages.
v) Premiums are payable annually.

Calculate the net premium policy value at time 5 for the insurance.

40.2. You are given:

i)  $\tilde{A}_x = 0.23568$
ii)  $\tilde{A}_{x + t} = 0.28105$
iii)  $i = 0.05$
iv) Deaths are uniformly distributed between integral ages.

Calculate the semicontinuous policy value at time  $t$  for a whole life insurance on  $(x)$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 827 -->

EXERCISES FOR LESSON 40
805

40.3. You are given:
i) $5p_{35} = 0.98$
ii) $15p_{35} = 0.94$
iii) $\bar{a}_{40:\overline{101}} = 7.2$
iv) $\bar{a}_{35:\overline{151}} = 10.0$
v) $i = 0.05$
vi) Deaths are uniformly distributed between integral ages.

Calculate the net premium policy value at time 5 for a semicontinuous 15-year endowment insurance of 1 on (35).

40.4. You are given:
i) The net premium policy value at time 2 for a fully discrete 10-year endowment insurance of 1 on (40) is 0.0160.
ii) The net premium policy value at time 2 for a semicontinuous 10-year endowment insurance of 1 on (40) is 0.0163.
iii) $i = 0.05$
iv) Deaths are uniformly distributed between integral ages.

Calculate the net premium policy value at time 2 for a semicontinuous 10-year term insurance of 1 on (40).

40.5. [3-F02:38] A large machine in the ABC Paper Mill is 25 years old when ABC purchases a 5-year term insurance paying a benefit in the event the machine breaks down.

Given:
i) Annual net premiums of 6643 are payable at the beginning of the year.
ii) A benefit of 500,000 is payable at the moment of breakdown.
iii) Once a benefit is paid, the insurance is terminated.
iv) Machine breakdown follows $l_{x} = 100 - x$.
v) $i = 0.06$

Calculate the net premium policy value for this insurance at the end of the third year.

(A) -91
(B) 0
(C) 163
(D) 287
(E) 422

40.6. [M-F05:2] For a whole life insurance of 1 on $(x)$, you are given:
i) Benefits are payable at the moment of death.
ii) Level premiums are payable at the beginning of each year.
iii) Deaths are uniformly distributed over each year of age.
iv) $i = 0.10$
v) $\bar{a}_{x} = 8$
vi) $\bar{a}_{x+10} = 6$

Calculate the net premium policy value at the end of year 10 for this insurance.

(A) 0.18
(B) 0.25
(C) 0.26
(D) 0.27
(E) 0.30

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 828 -->

40. POLICY VALUES: OTHER TOPICS

# Policy values between premium dates

40.7. For a fully discrete whole life policy of 1000:

i) The net premium policy value at fractional durations is calculated with linear interpolation.
ii)  $24V = 301$
iii)  $24.25V = 332$
iv)  $25.75V = 387$
v)  $26V = 393$

Determine  $25V$

40.8. [4-S86:16] You are given:

i)  $i = (1.03^2) - 1$
ii)  $q_{x + 10} = 0.08$
iii)  $10V = 311.00$
iv)  $P = 60.00$
v)  $11V = 340.86$
vi) Deaths are uniformly distributed over each year of age.
vii)  $1000_{10.5}V$  is approximated by  $0.5(10V + 11V + P)$ .

Calculate the amount by which the approximation understates the exact policy value.

(A) 1.00

(B) 1.33

(C) 1.67

(D) 2.00

(E) 2.33

Use the following information for questions 40.9 through 40.12:

For a special fully discrete whole life insurance on  $(x)$ , you are given:

i) Deaths are uniformly distributed over each year of age.
ii)

|  k | Net premium at beginning of year k | Death benefit at end of year k | Interest rate used during year k | qx+k-1 | Policy value at end of year k  |
| --- | --- | --- | --- | --- | --- |
|  2 | — | — | — | — | 84  |
|  3 | 18 | 240 | 0.07 | — | 96  |
|  4 | 24 | 360 | 0.06 | 0.101 | —  |

40.9. Calculate  $q_{x + 2}$

(A) 0.046

(B) 0.051

(C) 0.055

(D) 0.084

(E) 0.091

40.10. Calculate the net premium policy value at the end of year 4.

(A) 101

(B) 102

(C) 103

(D) 104

(E) 105

40.11. Calculate  $0.5q_{x + 3.5}$

(A) 0.046

(B) 0.048

(C) 0.051

(D) 0.053

(E) 0.056

40.12. Calculate the net premium policy value at the end of 3.5 years.

(A) 100

(B) 104

(C) 107

(D) 109

(E) 112

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 829 -->

EXERCISES FOR LESSON 40
807

40.13. For a fully discrete insurance, you are given:

i) Deaths are uniformly distributed between integral ages.
ii) $i = 0.04$
iii) $q_{x + h} = 0.01$
iv) ${}_hV = 0.53$
v) ${}_{h + 1}V = 0.57$
vi) The benefit is 1.

The policy value at fractional duration $h + \frac{1}{4}$ is approximated by linear interpolation.

Calculate the amount by which the approximation overstates the exact policy value.

40.14. For a fully discrete whole life insurance of 1 on (55), you are given

i) $\mu_{55 + t} = \left\{ \begin{array}{ll}0.01 &amp; t < 10\\ 0.02 &amp; t\geq 10 \end{array} \right.$
ii) $i = 0.1$

Calculate $2.5V$ without using an approximation.

40.15. For a special fully discrete life insurance policy on (40):

i) Mortality follows the Standard Ultimate Life Table with uniform distribution of deaths between integral ages.
ii) The benefit for death in the sixth and seventh years is 10,000.
iii) $i = 0.12$
iv) $5.2V = 892$
v) $P = 220$

Calculate $6.2V$.

(A) 1216.8
(B) 1217.1
(C) 1217.5
(D) 1217.8
(E) 1118.0

40.16. For an insurance policy of 10,000 on (70):

i) Premiums are payable quarterly. The quarterly net premium is 175.
ii) Benefits are paid at the end of the year of death.
iii) $q_{78} = 0.04$, with constant force of mortality between integral ages.
iv) $i = 0.1$
v) $8.1V = 1122$

Calculate $8.7V$.

(A) 1330
(B) 1333
(C) 1336
(D) 1339
(E) 1342

40.17. For a fully discrete whole life insurance on (70) with face amount 50,000:

i) The net premium reserve at time 18.9 is 29,865.
ii) The net premium is 3,364.13.
iii) $q_{88} = 0.0347$, $q_{89} = 0.0422$.
iv) Deaths are uniformly distributed between integral ages.
v) $i = 0.04$

Calculate the net premium reserve at time 19.1 using the exact method.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 830 -->

40. POLICY VALUES: OTHER TOPICS

Additional old SOA Exam LTAM questions: F19:B1(d), F20:18,20, S21-1:15, F21-B:15

Multiple choice sample questions: 7.3, 7.5, 7.9, 7.15, 7.33, 7.34

# Solutions

40.1. The following calculations are for an insurance of 1.

$$
\begin{array}{l}
A _ {5 0: \overline {{1 0 1}}} ^ {1} = \frac {1 - 1 / 1 . 0 4 ^ {1 0}}{5 0 (0 . 0 4)} = 0. 1 6 2 2 1 7 9 \\
A _ {5 0: \overline {{1 0 1}}} = \frac {4 0 / 5 0}{1 . 0 4 ^ {1 0}} = 0. 5 4 0 4 5 1 3 \\
\bar {a} _ {5 0: \overline {{1 0 1}}} = \frac {1 - 0 . 1 6 2 2 1 7 9 - 0 . 5 4 0 4 5 1 3}{0 . 0 4 / 1 . 0 4} = 7. 7 3 0 5 9 9 5 \\
A _ {5 5: \overline {{5 1}}} ^ {1} = \frac {1 - 1 / 1 . 0 4 ^ {5}}{4 5 (0 . 0 4)} = 0. 0 9 8 9 2 9 4 \\
A _ {5 5: \overline {{5 1}}} = \frac {4 0 / 4 5}{1 . 0 4 ^ {5}} = 0. 7 3 0 6 0 1 9 \\
\bar {a} _ {5 5: \overline {{5 1}}} = \frac {1 - 0 . 0 9 8 9 2 9 4 - 0 . 7 3 0 6 0 1 9}{0 . 0 4 / 1 . 0 4} = 4. 4 3 2 1 8 7 3 \\
\end{array}
$$

The fully discrete term policy value is

$$
0. 0 9 8 9 2 9 4 - \left(\frac {0 . 1 6 2 2 1 7 9}{7 . 7 3 0 5 9 9 5}\right) (4. 4 3 2 1 8 7 3) = 0. 0 0 5 9 2 4 9
$$

The pure endowment policy value is

$$
0. 7 3 0 6 0 1 9 - \left(\frac {0 . 5 4 0 4 5 1 3}{7 . 7 3 0 5 9 9 5}\right) (4. 4 3 2 1 8 7 3) = 0. 4 2 0 7 4 4 7
$$

The semicontinuous policy value for the endowment insurance is

$$
1 0 0 0 \left((0. 0 0 5 9 2 4 9) (0. 0 4 / \ln (1. 0 4)) + 0. 4 2 0 7 4 4 7\right) = \boxed {4 2 6. 7 9}
$$

40.2. Translate  $\tilde{A}$ 's into  $A$ 's by dividing by  $i / \delta$ .

$$
A _ {x} = 0. 2 3 5 6 8 (\ln 1. 0 5) / 0. 0 5 = 0. 2 2 9 9 8
$$

$$
A _ {x + t} = 0. 2 8 1 0 5 (\ln 1. 0 5) / 0. 0 5 = 0. 2 7 4 2 5
$$

Use the insurance-ratio formula for a fully discrete policy value, and multiply by  $i / \delta$  for semicontinuous policy value.

$$
{ } _ { t } V = \left( \frac { 0 . 0 5 } { \ln 1 . 0 5 } \right) \left( \frac { 0 . 2 7 4 2 5 - 0 . 2 2 9 9 8 } { 1 - 0 . 2 2 9 9 8 } \right) = \boxed { 0 . 0 5 8 9 2 0 }
$$

40.3. Calculate the fully discrete endowment insurance policy value using the annuity ratio formula.

$$
{ } _ { 5 } V _ { 3 5 : \overline { { 1 5 } } } = 1 - \frac { \bar { a } _ { 4 0 : \overline { { 1 0 } } } } { \bar { a } _ { 3 5 : \overline { { 1 5 } } } } = 1 - \frac { 7 . 2 } { 1 0 . 0 } = 0 . 2 8
$$

Calculate the pure endowment policy value prospectively.

$$
A _ {4 0: \overline {{1 0 1}}} ^ {1} = \left(\frac {1}{1 . 0 5 ^ {1 0}}\right) \left(\frac {0 . 9 4}{0 . 9 8}\right) = 0. 5 8 8 8 5 6
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 831 -->

EXERCISE SOLUTIONS FOR LESSON 40
809

$$
\begin{array}{l}
P_{35:\overline{15}} = \frac{A_{35:\overline{15}}}{\bar{a}_{35:\overline{15}}} \\
= \frac{0.94 / 1.05^{15}}{10} = 0.0452156 \\
\end{array}
$$

$$
s V_{35:\overline{15}} = 0.588856 - (0.0452156)(7.2) = 0.263303
$$

To calculate the policy value for a semicontinuous endowment insurance, multiply the term insurance part by $i / \delta = 0.05 / \ln 1.05$.

$$
\begin{array}{l}
s V(\bar{A}_{35:\overline{15}}) = \left(\frac{i}{\delta}\right)(0.28 - 0.263303) + 0.263303 \\
= 1.024797(0.016697) + 0.263303 = \boxed{0.280414}
\end{array}
$$

40.4.

$$
0.0163 = s V(\bar{A}_{40:\overline{10}}) = \left(\frac{i}{\delta}\right) s V_{40:\overline{10}} + s V_{40:\overline{10}}
$$

while

$$
0.0160 = s V_{40:\overline{10}} = s V_{40:\overline{10}} + s V_{40:\overline{10}}
$$

Subtracting the second equation from the first

$$
\begin{array}{l}
0.0003 = \left(\frac{i}{\delta} - 1\right) s V_{40:\overline{10}} \\
s V_{40:\overline{10}} = \frac{0.0003}{0.024797} = 0.012098
\end{array}
$$

Multiplying by $i / \delta$,

$$
s V(\bar{A}_{40:\overline{10}}) = (0.012098)(1.024797) = \boxed{0.012398}
$$

40.5. At the end of the third year, the prospective probability of failure in each year is $1/72$. Prospective benefits on a paid-at-end-of-year basis have expected present value

$$
\frac{500,000}{72} \left(\frac{1}{1.06} + \frac{1}{1.06^2}\right) = 12,731.89
$$

Time of breakdown is uniformly distributed between integral years. (In fact, it's globally uniform.) Multiplying by $i / \delta$ to convert it to moment-of-breakdown payment, the benefits have expected present value

$$
1.02971(12,731.89) = 13,110
$$

The expected present value of future premiums is

$$
6643 \left(1 + \left(\frac{71}{72}\right) \left(\frac{1}{1.06}\right)\right) = 6643(1.930294) = 12,823
$$

The net premium policy value is $13,110 - 12,823 = \boxed{287}$. (D)

Note: You can verify that 6643 is the net premium as follows:

$$
\begin{array}{l}
A_{25:\overline{5}} = \frac{a_{\overline{5}}}{75} = \frac{1 - 1/1.06^5}{75(0.06)} = 0.056165 \\
A_{25:\overline{5}} = \frac{70}{75} \left(\frac{1}{1.06^5}\right) = 0.697441
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 832 -->

40. POLICY VALUES: OTHER TOPICS

$$
\begin{array}{l}
A_{25:51} = 0.056165 + 0.697441 = 0.753606 \\
\tilde{a}_{25:51} = \frac{1 - 0.753606}{0.06 / 1.06} = 4.352964 \\
P = \frac{(500,000)(1.02971)(0.056165)}{4.352964} = 6643 \\
\end{array}
$$

40.6. By the annuity ratio formula, equation (36.1) on page 709,

$$
_{10}V = 1 - \frac{\tilde{a}_{x+10}}{\tilde{a}_x} = 1 - \frac{6}{8} = 0.25
$$

To convert a net premium policy value on an annual insurance to a net premium policy value on a continuous insurance with (benefits payable at the moment of death), multiply by $i / \delta$: $0.25(0.1 / \ln 1.1) = \boxed{0.2623}$. (C)

40.7. From the linear interpolation formula for policy values:

$$
\begin{array}{l}
0.75(_{24}V + P) + 0.25_{25}V = 332 \\
0.75(301) + 0.75P + 0.25_{25}V = 332 \\
0.75P + 0.25_{25}V = 106.25 \\
\end{array}
$$

and

$$
\begin{array}{l}
0.25(_{25}V + P) + 0.75_{26}V = 387 \\
0.25_{25}V + 0.25P + 0.75(393) = 387 \\
0.25_{25}V + 0.25P = 92.25 \\
\end{array}
$$

Multiplying the second equation by 3 and subtracting the first from it,

$$
\begin{array}{l}
0.5_{25}V = 3(92.25) - 106.25 = 170.5 \\
_{25}V = \boxed{341} \\
\end{array}
$$

40.8. The approximation is $0.5(311.00 + 340.86 + 60.00) = 355.93$. The true value is developed by recursion. Notice that half a year's interest is $3\%$.

$$
_{10.5}V = \frac{(311.00 + 60)(1.03) - 40 / 1.03}{1 - 0.04} = 357.60
$$

The understatement is therefore $357.60 - 355.93 = \boxed{1.67}$. (C)

40.9. We will use policy value recursion to back out $q_{x+2}$.

$$
\begin{array}{l}
(_{2}V + P)(1 + i) - q_{x+2}b_3 = _{3}V(1 - q_{x+2}) \\
(84 + 18)(1.07) - 240q_{x+2} = 96(1 - q_{x+2}) \\
109.14 - 96 = (240 - 96)q_{x+2} \\
q_{x+2} = \frac{13.14}{144} = \boxed{0.09125} \tag{E} \\
\end{array}
$$

40.10. Use policy value recursion.

$$
\begin{array}{l}
_{4}V = \frac{(_{3}V + P)(1 + i) - q_{x+3}b_4}{1 - q_{x+3}} \\
= \frac{(96 + 24)(1.06) - (0.101)(360)}{1 - 0.101} = \boxed{101.05} \tag{A} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 833 -->

EXERCISE SOLUTIONS FOR LESSON 40
811

40.11. By the uniform distribution of deaths assumption,

$$
{}_{0.5}q_{x+3.5} = \frac{0.5q_{x+3}}{1 - 0.5q_{x+3}} = \frac{0.5(0.101)}{1 - 0.5(0.101)} = \boxed{\mathbf{0.05319}} \quad \mathbf{(D)}
$$

40.12. Use recursion. By UDD, $_{0.5}q_{x+3} = 0.5q_{x+3}$

$$
\begin{aligned}
{}_{3.5}V &amp;= \frac{(3V + P)(1 + i)^{0.5} - 0.5q_{x+3}v^{0.5}b_4}{1 - 0.5q_{x+3}} \\
&amp;= \frac{(96 + 24)(1.06^{0.5}) - 0.5(0.101)1.06^{-0.5}(360)}{1 - 0.5(0.101)} = \boxed{\mathbf{111.52}} \quad \mathbf{(E)}
\end{aligned}
$$

The official solution uses a simpler method which discounts from the end of the year, thus avoiding considering the premium. Thus

$$
{}_{3.5}V = v^{0.5}(_{0.5}p_{x+3.5}4V + _{0.5}q_{x+3.5}b_4)
$$

and $_{0.5}q_{x+3.5}$ was calculated in the previous exercise.

40.13. The premium is backed out of a policy value recursion.

$$
(0.53 + P)(1.04) - 0.01 = 0.99(0.57)
$$

$$
(0.53 + P)(1.04) = 0.5743
$$

$$
P = \frac{0.5743}{1.04} - 0.53 = 0.022212
$$

The policy value after the premium is paid is $0.53 + 0.022212 = 0.552212$. The approximation is $0.75(0.552212) + 0.25(0.57) = 0.556659$.

The exact value, by recursion, is

$$
{}_{h+1/4}V = \frac{(0.53 + 0.022212)(1.04^{0.25}) - 0.0025/1.04^{0.75}}{1 - 0.0025} = 0.556617
$$

The overstatement is $0.556659 - 0.556617 = \boxed{\mathbf{0.000042}}$.

40.14. The net premium and net premium policy value at the end of 2 years is

$$
\begin{aligned}
\bar{a}_{55} &amp;= \sum_{k=0}^{9} \frac{e^{-0.01k}}{1.1^k} + \frac{e^{-0.1}}{1.1^{10}} \sum_{k=0}^{\infty} \frac{e^{-0.02k}}{1.1^k} \\
&amp;= \frac{1 - (e^{-0.01}/1.1)^{10}}{1 - e^{-0.01}/1.1} + \frac{e^{-0.1}}{1.1^{10}} \left(\frac{1}{1 - e^{-0.02}/1.1}\right) = 9.71754 \\
P &amp;= \frac{1}{\bar{a}_{55}} - d = \frac{1}{9.71754} - \frac{0.1}{1.1} = 0.011998 \\
\bar{a}_{57} &amp;= \sum_{k=0}^{7} \frac{e^{-0.01k}}{1.1^k} + \frac{e^{-0.08}}{1.1^8} \sum_{k=0}^{\infty} \frac{e^{-0.02k}}{1.1^k} \\
&amp;= \frac{1 - (e^{-0.01}/1.1)^8}{1 - e^{-0.01}/1.1} + \frac{e^{-0.08}}{1.1^8} \left(\frac{1}{1 - e^{-0.02}/1.1}\right) = 9.65026 \\
{}_{2}V &amp;= 1 - \frac{9.65026}{9.71754} = 0.006924
\end{aligned}
$$

Using recursion, the policy value at the end of 2.5 years is

$$
{}_{0.5}q_{57} = 1 - e^{-0.5(0.01)} = 0.004988
$$

$$
{}_{2.5}V = \frac{(0.006924 + 0.011998)(1.1^{0.5}) - 0.004988(1.1^{-0.5})}{1 - 0.004988} = \boxed{\mathbf{0.015165}}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 834 -->

40. POLICY VALUES: OTHER TOPICS

40.15. First we do a recursion to time 6.

$$
{ } _ { 6 } V = \frac { 5 . 2 V ( 1 + i ) ^ { 0 . 8 } - 1 0 , 0 0 0 _ { 0 . 8 } q _ { 4 5 . 2 } } { 0 . 8 P _ { 4 5 . 2 } }
$$

$$
{ } _ { 0 . 8 q _ { 4 5 . 2 } } = \frac { 0 . 8 ( 0 . 0 0 0 7 7 1 ) } { 1 - 0 . 2 ( 0 . 0 0 0 7 7 1 ) } = 0 . 0 0 0 6 1 6 9 0
$$

$$
{ } _ { 6 } V = \frac { 8 9 2 ( 1 . 1 2 ^ { 0 . 8 } ) - 6 . 1 6 9 0 } { 1 - 0 . 0 0 0 6 1 6 9 0 } = 9 7 1 . 0 8
$$

Then we do a recursion to time 6.2.

$$
{ } _ { 6 . 2 } V = \frac { ( 6 V + P ) ( 1 . 1 2 ^ { 0 . 2 } ) - ( 1 0 , 0 0 0 / 1 . 1 2 ^ { 0 . 8 } ) _ { 0 . 2 } q _ { 4 6 } } { 0 . 2 P _ { 4 6 } }
$$

$$
{ } _ { 0 . 2 q _ { 4 6 } } = 0 . 2 ( 0 . 0 0 0 8 3 9 ) = 0 . 0 0 0 1 6 7 8
$$

$$
{ } _ { 6 . 2 } V = \frac { ( 9 7 1 . 0 8 + 2 2 0 ) ( 1 . 1 2 ^ { 0 . 2 } ) - ( 1 0 , 0 0 0 / 1 . 1 2 ^ { 0 . 8 } ) ( 0 . 0 0 0 1 6 7 8 ) } { 1 - 0 . 0 0 0 1 6 7 8 } = \boxed { 1 2 1 7 . 0 5 4 } \tag {B}
$$

40.16. We'll do three recursions.

$$
{ } _ { 8 . 2 5 } V = \frac { 8 . 1 V ( 1 . 1 ^ { 0 . 1 5 } ) - 1 0 , 0 0 0 _ { 0 . 1 5 } q _ { 7 8 . 1 } / 1 . 1 ^ { 0 . 7 5 } } { 1 - _ { 0 . 1 5 } q _ { 7 8 . 1 } }
$$

$$
{ } _ { 0 . 1 5 q _ { 7 8 . 1 } } = 1 - ( 1 - 0 . 0 4 ) ^ { 0 . 1 5 } = 0 . 0 0 6 1 0 5
$$

$$
{ } _ { 8 . 2 5 } V = \frac { 1 1 2 2 ( 1 . 0 1 4 3 9 9 ) - 1 0 , 0 0 0 ( 0 . 0 0 6 1 0 5 ) / 1 . 0 7 4 0 9 9 } { 1 - 0 . 0 0 6 1 0 5 } = 1 0 8 7 . 9 6
$$

$$
{ } _ { 8 . 5 } V = \frac { ( 8 . 2 5 V + P ) ( 1 . 1 ^ { 0 . 2 5 } ) - 1 0 , 0 0 0 _ { 0 . 2 5 } q _ { 7 8 . 2 5 } / 1 . 1 ^ { 0 . 5 } } { 1 - _ { 0 . 2 5 } q _ { 7 8 . 2 5 } }
$$

$$
{ } _ { 0 . 2 5 q _ { 7 8 . 2 5 } } = 1 - ( 1 - 0 . 0 4 ) ^ { 0 . 2 5 } = 0 . 0 1 0 1 5 4
$$

$$
{ } _ { 8 . 5 } V = \frac { ( 1 1 2 2 + 1 7 5 ) _ { 8 . 2 5 } V + P } { 1 . 1 ^ { 0 . 2 5 } } - \frac { 1 0 , 0 0 0 ( 0 . 0 1 0 1 5 4 / 1 . 0 4 8 8 0 9 ) } { 1 - 0 . 0 1 0 1 5 4 } = 1 2 0 8 . 8 8
$$

$$
{ } _ { 8 . 7 } V = \frac { ( 8 . 5 V + P ) ( 1 . 1 ^ { 0 . 2 } ) - 1 0 , 0 0 0 _ { 0 . 2 } q _ { 7 8 . 5 } / 1 . 1 ^ { 0 . 3 } } { 1 - _ { 0 . 2 } q _ { 7 8 . 5 } } }
$$

$$
{ } _ { 0 . 2 q _ { 7 8 . 5 } } = 1 - ( 1 - 0 . 0 4 ) ^ { 0 . 2 } = 0 . 0 0 8 1 3 1
$$

$$
{ } _ { 8 . 5 } V = \frac { ( 1 1 2 2 + 1 7 5 ) _ { 8 . 5 } V + P } { 1 . 1 ^ { 0 . 2 } } - \frac { 1 0 , 0 0 0 ( 0 . 0 0 8 1 3 1 ) / 1 . 0 2 9 0 0 0 6 } { 1 - 0 . 0 0 8 1 3 1 } = \boxed { 1 3 4 2 . 4 1 } \tag {E}
$$

40.17.

$$
{ } _ { 0 . 1 } q _ { 8 8 . 9 } = \frac { 0 . 1 ( 0 . 0 3 4 7 ) } { 1 - 0 . 9 ( 0 . 0 3 4 7 ) } = 0 . 0 0 3 5 8
$$

$$
{ } _ { 1 9 } V = \frac { 2 9 , 8 6 5 ( 1 . 0 4 ^ { 0 . 1 } ) - 0 . 0 0 3 5 8 ( 5 0 , 0 0 0 ) } { 1 - 0 . 0 3 5 8 2 } = 2 9 , 9 1 0 . 4 0
$$

$$
{ } _ { 1 9 . 1 } V = \frac { ( 2 9 , 9 1 0 . 4 0 + 3 , 3 6 4 . 1 3 ) ( 1 . 0 4 ^ { 0 . 1 } ) - 0 . 0 0 4 2 2 ( 5 0 , 0 0 0 ) ( 1 . 0 4 ^ { - 0 . 9 } ) } { 1 - 0 . 0 0 4 2 2 } = \boxed { 3 3 , 3 4 2 . 3 1 }
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 835 -->

QUIZ SOLUTIONS FOR LESSON 40
813

# Quiz Solutions

40-1. The traditional approximation is

$$
_{12.25}V_{60} = 0.75_{12}V_{60} + 0.75P_{60} + 0.25_{13}V_{60}
$$

so

$$
\begin{array}{l}
0.2559 = 0.75 \left(1 - \frac{\bar{a}_{72}}{\bar{a}_{60}}\right) + 0.75 \left(\frac{1}{\bar{a}_{60}} - d\right) + 0.25 \left(1 - \frac{\bar{a}_{73}}{\bar{a}_{60}}\right) \\
= 0.75 \left(1 - \frac{5.9}{\bar{a}_{60}}\right) + 0.75 \left(\frac{1}{\bar{a}_{60}} - 0.05\right) + 0.25 \left(1 - \frac{5.65}{\bar{a}_{60}}\right) \\
= 1 - 0.75(0.05) + \frac{1}{\bar{a}_{60}} \left(-0.75(5.9) + 0.75 - 0.25(5.65)\right) \\
= 0.9625 - \frac{5.0875}{\bar{a}_{60}} \\
\end{array}
$$

$$
\bar{a}_{60} = \frac{5.0875}{0.9625 - 0.2559} = \boxed{7.2}
$$

![img-3.jpeg](_assets/Lesson 40 - Policy Values - Other Topics/p835-i0-img-3.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 836 -->

^{}[]
