<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 27 Premiums: Net Premiums Paid on a $1/m$thly Basis -->



<!-- page 587 -->

# Lesson 27

## Premiums: Net Premiums Paid on a 1/mthly Basis

**Reading:** Actuarial Mathematics for Life Contingent Risks 3rd edition 6.1–6.4.1

If premiums are payable 1/mthly, then calculating the annual net premium requires dividing by a 1/mthly annuity. If you are working with a life table having annual information only, 1/mthly annuities can be estimated either by assuming UDD between integral ages or by using Woolhouse’s formula, as discussed in Lesson 24.

### EXAMPLE 27A ➕ For a 20-year endowment insurance for 1000 on (60):

i) Mortality follows the Standard Ultimate Life Table, with uniform distribution of deaths between integral ages.
ii) Premiums are payable at the beginning of each year.
iii) Death benefits are paid at the moment of death.
iv) $i = 0.05$

Calculate the annual net premium.

### SOLUTION: From the Standard Ultimate Life Table, $_{20}E_{60} = 0.29508$.

$$
\begin{aligned}
1000A_{60:201}^{1} &amp;= 1000(A_{60:201} - _{20}E_{60}) = 1000(0.41040 - 0.29508) = 115.32 \\
1000\bar{A}_{60:201} &amp;= 1000\left(\frac{i}{\delta}\right)A_{60:201}^{1} + 1000_{20}E_{60} \\
&amp;= 1000(1.0248)(0.11532) + 1000(0.29508) = 413.26 \\
\bar{a}_{60:201} &amp;= 12.3816 \\
1000P(\bar{A}_{60:201}) &amp;= \frac{1000\bar{A}_{60:201}}{\bar{a}_{60:201}} = \frac{413.26}{12.3816} = \boxed{33.3769}
\end{aligned}
$$

### EXAMPLE 27B ➕ For a 20-year endowment insurance for 1000 on (60):

i) Mortality follows the Standard Ultimate Life Table, with uniform distribution of deaths between integral ages.
ii) Premiums are payable monthly.
iii) Death benefits are paid at the moment of death.
iv) $i = 0.05$

Calculate the monthly net premium.

### SOLUTION: As in the previous example, $1000\bar{A}_{60:201} = 413.26$ and $\bar{a}_{60:201} = 12.3816$. To convert the annuity to monthly, use formula (24.3).

$$
\begin{aligned}
\bar{a}_{60:201}^{(12)} &amp;= \alpha(12)\bar{a}_{60:201} - \beta(12)(1 - _{20}E_{60}) \\
&amp;= 1.0002(12.3816) - 0.46651(1 - 0.29508) = 12.0552 \\
1000P^{(12)}(\bar{A}_{60:201}) &amp;= \frac{413.26}{12.0552} = 34.2805
\end{aligned}
$$

That is the amount of premium payable annually. However, the question asks for monthly premium, so we must divide this number by 12: $34.2805 / 12 = \boxed{2.8567}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 588 -->

27. PREMIUMS: NET PREMIUMS PAID ON A 1/mTHLY BASIS

In Lesson 24, we listed two reasons that a continuous annuity or a $1/m$thly annuity-due has a lower expected present value than an annual annuity-due. For the same two reasons, the annual amount paid with a continuous or $1/m$thly premium is higher than an annual premium paying for the same benefit.

The style of question found in Actuarial Mathematics for Life Contingent Risks, and therefore the style you should expect on the exam, is very much like the previous example. You are either given a table, and asked to calculate a short-term insurance, or you are to use the Standard Ultimate Life Table. The question asks for the monthly or quarterly premium, so you must remember to divide the annual premium you compute by 12 or by 4.

**EXAMPLE 27C** For a 3-year endowment insurance of 10,000 on (70):

i) Death benefits are paid at the end of the year of death.
ii) Premiums are payable quarterly for the first 2 years only.
iii) $i = 0.05$.
iv)

|  t | t|q70  |
| --- | --- | --- |
|  0 | 0.023  |
|  1 | 0.027  |
|  2 | 0.033  |

v) Deaths are uniformly distributed over each year of age.

Calculate the quarterly net premium.

**SOLUTION**: The EPV of the benefits is

$$
10,000 \left( \frac{0.023}{1.05} + \frac{0.027}{1.05^2} + \frac{1 - 0.023 - 0.027}{1.05^3} \right) = 8670.403
$$

For the premium annuity:

$$
\begin{array}{l}
\bar{a}_{70:\underline{21}} = 1 + \frac{0.977}{1.05} = 1.930476 \\
{}_2E_{70} = \frac{1 - 0.023 - 0.027}{1.05^2} = 0.861678 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{70:\underline{21}}^{(4)} = \alpha(4)(\bar{a}_{70:\underline{21}}) - \beta(4)(1 - {}_2E_{70}) \\
= 1.00019(1.930476) - 0.38272(1 - 0.861678) = 1.87790 \\
\end{array}
$$

The quarterly premium is $8670.403 / 4(1.87790) = \boxed{1154.27}$.

The approximation of the force of mortality at the initial age used in the Woolhouse formula is not available if select mortality is used, since $q_{[x] - 1}$ has no meaning.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 589 -->

EXERCISES FOR LESSON 27
567

# Exercises

27.1. The annual net premium for a fully discrete whole life insurance of 1 at $i = 0.055$ is 0.08.

Assume that deaths are uniformly distributed between integral ages.

Calculate the net premium per year payable quarterly for a whole life insurance of 1 payable at the moment of death.

27.2. For a 25-year endowment insurance of 1 on (40) with death benefits payable at the moment of death:

i) Mortality follows the Standard Ultimate Life Table.
ii) Deaths are uniformly distributed over each year of age.
iii) $i = 0.05$
iv) Premiums are payable monthly.

Calculate the net premium per year payable for the endowment insurance.

27.3. For a whole life insurance of 1000 with benefits payable at the moment of death:

i) Premiums are payable quarterly.
ii) $\mu = 0.02$
iii) $\delta = 0.05$
iv) $\alpha(4) = 1.000195$
v) $\beta(4) = 0.382836$

Jane calculates the exact net premium payable each year based on these assumptions.

Michelle calculates the exact net single premium for the insurance, but calculates the annuity-due for the premium payments assuming that deaths are uniformly distributed between integral ages.

Calculate the excess per year of Jane’s calculated premiums over Michelle’s calculated premiums.

27.4. [150-S88:29] You are given:

i) Deaths are uniformly distributed over each year of age.
ii) $i = 0.05$
iii) $\bar{a}_x = 1.68$

Calculate the annual net premium for a fully continuous whole life insurance on $(x)$.

(A) 0.5
(B) 0.6
(C) 0.7
(D) 0.8
(E) 0.9

27.5. [150-S89:13] You are given:

i) Deaths are uniformly distributed over each year of age.
ii) $i = 0.04$
iii) ${}_nE_x = 0.600$
iv) $\hat{A}_{x:\overline{n}} = 0.804$

Calculate the annual net premium for a semicontinuous $n$-year endowment insurance on $(x)$ with face amount 1000.

(A) 153
(B) 155
(C) 157
(D) 159
(E) 161

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 590 -->

27. PREMIUMS: NET PREMIUMS PAID ON A 1/mTHLY BASIS

27.6. [150-S90:19] For a 10-year term insurance of 10,000 with death benefits payable at the end of the year of death of (30), you are given:

i) $A_{30:\overline{101}}^1 = 0.015$
ii) $\bar{a}_{30:\overline{101}} = 8$
iii) $_{10}E_{30} = 0.604$
iv) $i = 0.05$
v) Deaths are uniformly distributed over each year of age.
vi) Level net premiums are determined in accordance with the equivalence principle.

Calculate the additional annual premium for this insurance if premiums are paid in monthly rather than semi-annual installments.

(A) 0.05
(B) 0.10
(C) 0.015
(D) 0.20
(E) 0.25

27.7. [150-S91:8] Which of the following are true for a continuous whole life insurance on $(x)$?

I. The annual net premium payable annually is less than or equal to the continuous net premium.
II. The annual net premium payable semiannually is less than or equal to the annual net premium payable annually.
III. The continuous net premium is less than or equal to the annual net premium payable semiannually.

(A) None
(B) I only
(C) II only
(D) III only
(E) The correct answer is not given by (A), (B), (C), or (D).

27.8. You are given:

i) Mortality follows the Standard Ultimate Life Table, with uniform distribution of deaths between integral ages.
ii) $i = 0.05$

For a 10-year deferred 20-year term insurance on (58):

i) The face amount is 100,000.
ii) Benefits are paid at the moment of death.
iii) Premiums are payable semiannually for 30 years.

Calculate the semiannual net premium.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 591 -->

EXERCISES FOR LESSON 27
569

27.9. You are given the following mortality table:

|  x | q_{x} | μ_{x}  |
| --- | --- | --- |
|  80 | 0.03 | 0.028  |
|  81 | 0.04 | 0.038  |
|  82 | 0.06 | 0.057  |
|  83 | 0.08 | 0.076  |

For a 3-year term insurance with face amount 50,000 on (80):

i) The death benefit is payable at the moment of death.
ii) Premiums are paid quarterly.
iii) Premiums are computed using the equivalence principle.
iv) The claims acceleration approach is used to adjust the expected present value of the death benefit.
v) Woolhouse's formula to 3 terms is used to calculate the expected present value of the premiums.
vi) $i = 0.06$

Determine the quarterly premium.

27.10. For a 10-year term insurance with sum insured of 100,000 on (62):

i) Premiums are payable monthly.
ii) Benefits are paid at the moment of death.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$

Use Woolhouse's formula to two terms for both the insurance and the annuity values.

Calculate the monthly net premium.

27.11. The annual net premium for a fully discrete whole life insurance on $(x)$ is 21.48 per 1000 face amount. You are given:

i) $i = 0.06$
ii) Deaths are uniformly distributed over each year of age.

Calculate the annual net premium for a fully continuous whole life insurance on $(x)$ per 1000 face amount.

27.12. [3-S00:18] The pricing actuary at Company XYZ sets the continuous premium for a fully continuous whole life insurance of 1000 on (80) using the equivalence principle and the following assumptions:

i) The force of mortality is 0.08.
ii) $i = 0.05$

The pricing actuary's supervisor believes that the Standard Ultimate Life Table with deaths uniformly distributed over each year of age is a better mortality assumption.

Calculate the insurer's expected loss at issue if the premium is not changed and the supervisor is right.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 592 -->

27. PREMIUMS: NET PREMIUMS PAID ON A 1/mTHLY BASIS

27.13. You are given:

i)  $A_{50}^{(2)} = 0.3$
ii)  ${}_{15}p_{35} = 0.9$
iii)  $i = 0.08$
iv) The annual net premium payable semiannually for a discrete 15-pay whole life insurance of 1 on (35) is 0.06.
v) Deaths are uniformly distributed over each year of age.
vi)  $d^{(2)} = 0.075499$
vii)  $i / i^{(2)} = 1.019615$

Calculate the annual net premium for a 15-year endowment insurance of 1 on (35) with benefits payable at the end of the year of death or at maturity if earlier.

27.14. [M-S05:8] For a special 3-year term insurance on (30), you are given:

i) Premiums are payable semiannually.
ii) Premiums are payable only in the first year.
iii) Benefits, payable at the end of the year of death, are:

|  k | b_{k+1}  |
| --- | --- |
|  0 | 1000  |
|  1 | 500  |
|  2 | 250  |

iv) Mortality follows the Standard Ultimate Life Table.
v) Deaths are uniformly distributed within each year of age.
vi)  $i = 0.05$

Calculate the amount of each semiannual net premium for this insurance.

Multiple choice sample questions: 6.15, 6.22, 6.32

# Solutions

27.1. We calculate  $\bar{A}_x$  and  $\bar{a}_x^{(4)}$ .

$$
\bar {a} _ {x} = \frac {1}{P _ {x} + d}
$$

$$
d = \frac {0 . 0 5 5}{1 . 0 5 5} = 0. 0 5 2 1 3 2 7
$$

$$
\bar {a} _ {x} = \frac {1}{0 . 0 8 + 0 . 0 5 5 / 1 . 0 5 5} = 7. 5 6 8 1 4 9
$$

$$
A _ {x} = 1 - d \bar {a} _ {x} = 1 - \left(\frac {0 . 0 5 5}{1 . 0 5 5}\right) (7. 5 6 8 1 4 9) = 0. 6 0 5 4 5 2
$$

$$
\begin{array}{l} \bar {A} _ {x} = \frac {i}{\delta} A _ {x} = \left(\frac {0 . 0 5 5}{\ln 1 . 0 5 5}\right) (0. 6 0 5 4 5 2) \\ = (1. 0 2 7 2 5 5) (0. 6 0 5 4 5 2) = 0. 6 2 1 9 5 3 \\ \end{array}
$$

$$
i ^ {(4)} = 4 (1. 0 5 5 ^ {0. 2 5} - 1) = 0. 0 5 3 9 0 0 7 0
$$

$$
d ^ {(4)} = 4 \left(1 - (1 - 0. 0 5 2 1 3 2 7) ^ {0. 2 5}\right) = 0. 0 5 3 1 8 4 0 3
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 593 -->

EXERCISE SOLUTIONS FOR LESSON 27
571

$$
A _ {x} ^ {(4)} = \frac {i}{i ^ {(4)}} A _ {x} = \frac {0 . 0 5 5}{0 . 0 5 3 9 0 0 7 0} (0. 6 0 5 4 5 2) = 0. 6 1 7 8 0 0
$$

$$
\bar {a} _ {x} ^ {(4)} = \frac {1 - 0 . 6 1 7 8 0 0}{0 . 0 5 3 1 8 4 0 3} = 7. 1 8 6 3 6 5
$$

$$
P = \frac {0 . 6 2 1 9 5 3}{7 . 1 8 6 3 6 5} = \boxed {0. 0 8 6 5 4 6}
$$

27.2. First we'll calculate the expected present value of the discrete endowment.

$$
A _ {4 0: \underline {{2 5}} ]} = 1 - d \bar {a} _ {4 0: \underline {{2 5}} ]}
$$

$$
\bar {a} _ {4 0: \underline {{2 5}} ]} = \bar {a} _ {4 0} - _ {2 5} E _ {4 0} \bar {a} _ {6 5}
$$

$$
{ } _ { 2 5 } E _ { 4 0 } = { } _ { 5 } E _ { 4 0 } { } _ { 2 0 } E _ { 4 5 } = ( 0 . 7 8 1 1 3 ) ( 0 . 3 5 9 9 4 ) = 0 . 2 8 1 1 6
$$

$$
\bar {a} _ {4 0: \underline {{2 5}} ]} = 1 8. 4 5 7 8 - (0. 2 8 1 1 6) (1 3. 5 4 9 8) = 1 4. 6 4 8 1
$$

$$
A _ {4 0: \underline {{2 5}} ]} = 1 - \frac {0 . 0 5}{1 . 0 5} (1 4. 6 4 8 1) = 0. 3 0 2 4 7
$$

$$
A _ {4 0: \underline {{2 5}} ]} ^ {1} = A _ {4 0: \underline {{2 5}} ]} - _ {2 5} E _ {4 0} = 0. 3 0 2 4 7 - 0. 2 8 1 1 6 = 0. 0 2 1 3 1
$$

Now we'll translate the endowment insurance into a continuous endowment insurance.

$$
\tilde {A} _ {4 0: \underline {{2 5}} ]} = \frac {0 . 0 5}{\ln 1 . 0 5} (0. 0 2 1 3 1) + 0. 2 8 1 1 6 = 0. 3 0 3 0 0
$$

Now we'll calculate the monthly annuity.

$$
\alpha (1 2) = 1. 0 0 0 2 0 \quad \beta (1 2) = 0. 4 6 6 5 1
$$

$$
\bar {a} _ {4 0: \underline {{2 5}} ]} ^ {(1 2)} = \alpha (1 2) \bar {a} _ {4 0: \underline {{2 5}} ]} - \beta (1 2) (1 - _ {2 5} E _ {4 0})
$$

$$
= 1. 0 0 0 2 0 (1 4. 6 4 8 1) - 0. 4 6 6 5 1 (1 - 0. 2 8 1 1 6) = 1 4. 3 1 5 7
$$

We're now ready to calculate the premium.

$$
P = \frac {0 . 3 0 3 0 0}{1 4 . 3 1 5 7} = \boxed {0. 0 2 1 1 6 6}
$$

27.3.  $1000\tilde{A}_x = 1000\big(0.02 / (0.02 + 0.05)\big) = 2000 / 7.$  The exact quarterly annuity is

$$
\frac {1}{4} \sum_ {t = 0} ^ {\infty} e ^ {- 0. 0 1 7 5 t} = \frac {1}{4 (1 - e ^ {- 0 . 0 1 7 5})} = 1 4. 4 1 1 0 8
$$

So Jane's premium is  $(2000 / 7) / 14.41108 = 19.82602$ .

The annual annuity is

$$
\sum_ {t = 0} ^ {\infty} e ^ {- 0. 0 7 t} = \frac {1}{1 - e ^ {- 0 . 0 7}} = 1 4. 7 9 1 5 5
$$

With quarterly payments and uniform distribution of deaths, the annuity is

$$
\bar {a} _ {x} ^ {(4)} = 1. 0 0 0 1 9 5 (1 4. 7 9 1 5 5) - 0. 3 8 2 8 3 6 = 1 4. 4 1 1 6 0
$$

So Michelle's premium is  $(2000 / 7) / 14.41160 = 19.82531$ .

The difference is  $19.82602 - 19.82531 = \boxed{0.00071}$ .

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 594 -->

27. PREMIUMS: NET PREMIUMS PAID ON A 1/mTHLY BASIS

27.4. The low annuity value accentuates the effect of continuous premiums. We'll convert everything into insurances and apply $i / \delta$.

$$
A _ {x} = 1 - \frac {0 . 0 5}{1 . 0 5} (1. 6 8) = 0. 9 2
$$

$$
\bar {A} _ {x} = \frac {0 . 0 5}{\ln 1 . 0 5} (0. 9 2) = 0. 9 4 2 8 1 3
$$

$$
P = \frac {(\ln 1 . 0 5) (0 . 9 4 2 8 1 3)}{1 - 0 . 9 4 2 8 1 3} = \boxed {\mathbf {0 . 8 0 4 3 8}} \quad (\mathbf {D})
$$

27.5. A discrete premium for a continuous insurance.

$$
\begin{array}{l} A _ {x: \pi} = A _ {x: \pi} ^ {1} + A _ {x: \pi} \\ = \frac {\dot {0}}{i} \bar {A} _ {x: \pi} ^ {1} + A _ {x: \pi} \\ = \left(\frac {\ln 1 . 0 4}{0 . 0 4}\right) (0. 8 0 4 - 0. 6 0 0) + 0. 6 0 0 = 0. 8 0 0 0 \\ \end{array}
$$

$$
\bar {a} _ {x: \pi} = \frac {1 - A _ {x : \pi}}{d} = \frac {1 - 0 . 8 0 0 0}{0 . 0 4 / 1 . 0 4} = 5. 2
$$

$$
P = 1 0 0 0 \left(\frac {\bar {A} _ {x : \pi}}{\bar {a} _ {x : \pi}}\right) = 1 0 0 0 \left(\frac {0 . 8 0 4}{5 . 2}\right) = \boxed {1 5 4. 6 2} \quad (\mathbf {B})
$$

27.6.

$$
\alpha (2) = \frac {(0 . 0 5) (0 . 0 4 7 6 1 9)}{(0 . 0 4 9 3 9 0) (0 . 0 4 8 2 0 0)} = 1. 0 0 0 1 4 9
$$

$$
\beta (2) = \frac {0 . 0 5 - 0 . 0 4 9 3 9 0}{(0 . 0 4 9 3 9 0) (0 . 0 4 8 2 0 0)} = 0. 2 5 6 1 3 6
$$

$$
\bar {a} _ {3 0: \overline {{1 0 1}}} ^ {(2)} = 1. 0 0 0 1 4 9 (8) - 0. 2 5 6 1 3 6 (1 - 0. 6 0 4) = 7. 8 9 9 7 6 1
$$

$$
\alpha (1 2) = \frac {(0 . 0 5) (0 . 4 7 6 1 9)}{(0 . 0 4 8 8 8 9) (0 . 0 4 8 6 9 1)} = 1. 0 0 0 1 9 7
$$

$$
\beta (1 2) = \frac {0 . 0 5 - 0 . 0 4 8 8 8 9}{(0 . 0 4 8 8 8 9) (0 . 0 4 8 6 9 1)} = 0. 4 6 6 5 0 8
$$

$$
\bar {a} _ {3 0: \overline {{1 0 1}}} ^ {(1 2)} = 1. 0 0 0 1 9 7 (8) - 0. 4 6 6 5 0 8 (1 - 0. 6 0 4) = 7. 8 1 6 8 3 8
$$

The difference in the premiums is $10,000(0.015)\left(\frac{1}{7.816838} -\frac{1}{7.899761}\right) = \boxed{0.20143}$. (D)

27.7.

I. A continuous premium is paid later than a discrete premium, so it must be higher. ☑
II. A semiannual premium is paid later than an annual premium, so it must be higher. ☐
III. A continuous premium is paid later than a semiannual premium, so it must be higher. ☐ (B)

27.8.

$$
\begin{array}{l} { } _ { 1 0 2 0 } A _ { 5 8 } = { } _ { 1 0 } E _ { 5 8 } \left( A _ { 6 8 } - { } _ { 2 0 } E _ { 6 8 } A _ { 8 8 } \right) \\ = 0. 5 8 5 5 6 (0. 3 9 7 8 3 - 0. 2 0 3 4 3 (0. 7 2 3 4 9)) = 0. 1 4 6 7 7 1 \\ \end{array}
$$

$$
1 0 0, 0 0 0 _ {1 0 2 0} \bar {A} _ {5 8} = 1 0 0, 0 0 0 (1. 0 2 4 8) (0. 1 4 6 7 7 1) = 1 5, 0 4 1. 0 3
$$

$$
\bar {a} _ {5 8} ^ {(2)} = 1. 0 0 0 1 5 (1 5. 3 9 0 1) - 0. 2 5 6 1 7 = 1 5. 1 3 6 2
$$

$$
\bar {a} _ {8 8} ^ {(2)} = 1. 0 0 0 1 5 (5. 8 0 6 8) - 0. 2 5 6 1 7 = 5. 5 5 1 5
$$

$$
\bar {a} _ {5 8: \overline {{5 0 1}}} ^ {(2)} = 1 5. 1 3 6 2 - (0. 5 8 5 5 6) (0. 2 0 3 4 3) (5. 5 5 1 5) = 1 4. 4 7 4 9
$$

The semiannual net premium is $15,041.03 / (2(14.4749)) = \boxed{519.55}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 595 -->

EXERCISE SOLUTIONS FOR LESSON 27
573

27.9.
$$
50,000 A_{80:31}^{1} = 50,000 \left( \frac{0.03}{1.06} + \frac{0.97(0.04)}{1.06^2} + \frac{(0.97)(0.96)(0.06)}{1.06^3} \right) = 5487.25
$$
$$
50,000 \tilde{A}_{80:31}^{1} = 5487.25 (1.06^{0.5}) = 5649.47
$$
$$
\tilde{a}_{80:31} = 1 + \frac{0.97}{1.06} + \frac{(0.97)(0.96)}{1.06^2} = 2.743859
$$
$$
{}_3E_{80} = \frac{(0.97)(0.96)(0.94)}{1.06^3} = 0.734942
$$
$$
\tilde{a}_{80:31}^{(4)} = 2.743859 - \frac{3}{8} (1 - 0.734942) - \frac{15}{192} \left( 0.028 + \ln 1.06 - (0.734942)(0.076 + \ln 1.06) \right)
$$
$$
= 2.645432
$$
The quarterly premium is $5649.47 / (4(2.645432)) = \boxed{533.89}$.

27.10.
$$
\tilde{a}_{62:101}^{(12)} = \tilde{a}_{62:101} - \frac{11}{24} (1 - {}_{10}E_{62}) \\
= 7.9181 - \frac{11}{24} (1 - 0.57003) = 7.7210
$$
$$
\tilde{a}_{62:101} = 7.9181 - \frac{1}{2} (1 - 0.57003) = 7.7031
$$
$$
\tilde{A}_{62:101} = 1 - (\ln 1.05)(7.7031) = 0.62416
$$
$$
\tilde{A}_{62:101}^{1} = \tilde{A}_{62:101} - {}_{10}E_{62} \\
= 0.62416 - 0.57003 = 0.05413
$$
$$
P = \frac{100,000(0.05413)}{12(7.7210)} = \boxed{58.43}
$$

27.11. Using formula (26.2),

$$
P_x = \frac{dA_x}{1 - A_x}
$$
$$
0.02148 = \frac{0.06A_x}{1.06(1 - A_x)}
$$
$$
\left( \frac{1.06(0.02148)}{0.06} \right)(1 - A_x) = A_x
$$
$$
0.37948 - 0.37948A_x = A_x
$$
$$
A_x = \frac{0.37948}{1.37948} = 0.27509
$$

Multiply by $i/\delta$ and then use formula (26.2) to derive the premium.

$$
\tilde{A}_x = 1.02971(0.27509) = 0.28326
$$
$$
P = \frac{1000(\ln 1.06)(0.28326)}{1 - 0.28326} = \boxed{23.03}
$$

27.12. Recall from Example 28B that when the force of mortality is constant, the continuous premium is $\mu$. So the pricing actuary set the premium at $1000\mu = 80$. Based on the supervisor's assumptions:

$$
\tilde{A}_{80} = \frac{0.05}{\ln 1.05} (0.59293) = 0.60763
$$
$$
\tilde{a}_{80} = \frac{1 - \tilde{A}_{80}}{\delta} = \frac{1 - 0.59293}{\ln 1.05} = 8.0419
$$

Thus the loss would be $607.63 - 80(8.0419) = \boxed{-35.72}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 596 -->

27. PREMIUMS: NET PREMIUMS PAID ON A 1/mTHLY BASIS

27.13. Let $P^{(2)}$ be the semiannual premium, or 0.06.

If we had $A_{35:\overline{15}}$, we could calculate the premium. We can calculate $_{15}E_{35}$ from (ii) and (iii).

$$
{ } _ { 1 5 } E _ { 3 5 } = \frac { 0 . 9 } { 1 . 0 8 ^ { 1 5 } } = 0 . 2 8 3 7 1 8
$$

What we need to calculate is $A_{35:15}^{1}$. We'll get that by recursion from $A_{35}$ and $A_{50}$.

$$
A _ {5 0} = \left(\frac {i ^ {(2)}}{i}\right) A _ {5 0} ^ {(2)} = \frac {0 . 3}{1 . 0 1 9 6 1 5} = 0. 2 9 4 2 2 9
$$

$$
P ^ {(2)} = \frac {A _ {3 5}}{\bar {a} _ {3 5 : \overline {{1 5}}} ^ {(2)}} = 0. 0 6
$$

$$
A _ {3 5} = 0. 0 6 \left(\frac {1 - A _ {3 5 : \overline {{1 5}}} ^ {(2)}}{d ^ {(2)}}\right)
$$

$$
\begin{array}{l} A _ {3 5: \overline {{1 5}}} ^ {1} + _ {1 5} E _ {3 5} A _ {5 0} = \frac {0 . 0 6}{d ^ {(2)}} \left(1 - A _ {\frac {1}{3 5: \overline {{1 5}}}} ^ {(2)} - _ {1 5} E _ {3 5}\right) \\ = \frac {0 . 0 6}{d ^ {(2)}} \left(1 - \frac {i}{i ^ {(2)}} A _ {3 5: \overline {{1 5}}} ^ {1} - _ {1 5} E _ {3 5}\right) \\ \end{array}
$$

$$
\begin{array}{l} A _ {3 5: \overline {{1 5}}} ^ {1} \left(d ^ {(2)} + 0. 0 6 \left(\frac {i}{i ^ {(2)}}\right)\right) = 0. 0 6 \left(1 - _ {1 5} E _ {3 5} - _ {1 5} E _ {3 5} A _ {5 0} \left(\frac {d ^ {(2)}}{0 . 0 6}\right)\right) \\ A _ {3 5: \overline {{1 5}}} ^ {1} \left(0. 0 7 5 4 9 9 + 0. 0 6 (1. 0 1 9 6 1 5)\right) = 0. 0 6 \left(1 - 0. 2 8 3 7 1 8 - 0. 2 8 3 7 1 8 (0. 2 9 4 2 2 9) \left(\frac {0 . 0 7 5 4 9 9}{0 . 0 6}\right)\right) \\ 0. 1 3 6 6 7 6 A _ {3 5: \overline {{1 5}}} ^ {1} = 0. 0 3 6 6 7 4 \\ A _ {3 5: \overline {{1 5}}} ^ {1} = 0. 2 6 8 3 3 \\ \end{array}
$$

Now we can calculate $P$

$$
A _ {3 5: \overline {{1 5}}} = A _ {3 5: \overline {{1 5}}} ^ {1} + _ {1 5} E _ {3 5} = 0. 2 6 8 3 3 + 0. 2 8 3 7 1 8 = 0. 5 5 2 0 5
$$

$$
P = \frac {d A _ {3 5 : \overline {{1 5}}}}{1 - A _ {3 5 : \overline {{1 5}}}} = \frac {0 . 0 8 (0 . 5 5 2 0 5)}{1 . 0 8 (1 - 0 . 5 5 2 0 5)} = \boxed {0. 0 9 1 2 9}
$$

27.14. To calculate the expected present value of the benefits, we need $_{1|q_{30}}$. We have

$$
q _ {3 0} = 0. 0 0 0 3 1 5
$$

$$
\begin{array}{l} { } _ { 1 | } q _ { 3 0 } = p _ { 3 0 } q _ { 3 1 } = ( 1 - 0 . 0 0 0 3 1 5 ) ( 0 . 0 0 0 3 2 7 ) = 0 . 0 0 0 3 2 6 9 \\ { } _ { 2 | } q _ { 3 0 } = { } _ { 2 } p _ { 3 0 } q _ { 3 2 } = ( 1 - 0 . 0 0 3 1 5 ) ( 1 - 0 . 0 0 0 3 2 7 ) ( 0 . 0 0 0 3 4 1 ) = 0 . 0 0 0 3 4 0 7 8 \\ \end{array}
$$

So the expected present value of the benefits is

$$
A _ {3 0: \overline {{1 1}}} ^ {1} = \frac {0 . 0 0 3 1 5 (1 0 0 0)}{1 . 0 5} + \frac {0 . 0 0 0 3 2 6 9 (5 0 0)}{1 . 0 5 ^ {2}} + \frac {0 . 0 0 0 3 4 0 7 8 (2 5 0)}{1 . 0 5 ^ {3}} = 0. 5 2 1 8 5
$$

The expected present value of the premium annuity is $1 + v^{1/2}_{1/2}p_{30}$. By UDD,

$$
{ } _ { 1 / 2 } p _ { 3 0 } = 1 - 0 . 5 q _ { 3 0 } = 1 - 0 . 5 ( 0 . 0 0 0 3 1 5 ) = 0 . 9 9 9 8 4 2 5
$$

So the expected present value of the premium annuity is

$$
2 \bar {a} _ {3 0: \overline {{1 1}}} ^ {(2)} = 1 + \frac {0 . 9 9 9 8 4 2 5}{1 . 0 5 ^ {1 / 2}} = 1. 9 7 5 7 4 6
$$

The answer is $0.52185 / 1.975746 = \boxed{0.26413}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
