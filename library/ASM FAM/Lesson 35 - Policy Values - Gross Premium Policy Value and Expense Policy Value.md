<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 35 Policy Values: Gross Premium Policy Value and Expense Policy Value -->



<!-- page 717 -->

Lesson 35

Policy Values: Gross Premium Policy Value and Expense Policy Value

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 7.2.1–7.2.2, 7.3 (introduction only)

Note: This topic is heavily weighted on exams.

# 35.1 Gross premium policy value

The gross future loss $tL$ is the present value at time $t$ of future benefits and expenses minus future gross premiums assuming the policy is in force at that time. Unlike the net future loss, expenses are taken into account. The gross premiums are not necessarily calculated using the equivalence principle.

The gross premium policy value at time $t$, $tV^g$, is $\mathbf{E}[tL \mid T_x \geq t]$. It is calculated using a set of mortality and interest assumptions called the policy value basis. Even if the gross premium is calculated using the equivalence principle, the assumptions used for calculating the gross premium may be different from those used for calculating the policy value. Sometimes the assumptions used for calculating the gross premium include margins, providing an implicit profit; for insurance, the mortality assumption may be higher than expected mortality and the interest assumption may be lower than expected interest. The set of assumptions used for calculating the gross premium is called the premium basis. Thus the gross premium policy value at time 0 is not necessarily 0 even when the equivalence principle is used. However, you should assume the premium and policy value assumptions are always the same unless told otherwise, so whenever a question states that the equivalence principle was used to calculate the gross premium, you may deduce that the gross premium policy value at time 0 is 0.

The gross premium policy value is often negative in early durations, since expenses are higher in the first year than they are in renewal years.

EXAMPLE 35A For a fully discrete 10-pay whole life insurance of 10,000 on (45), you are given:

i) $A_{45} = 0.25$
ii) $A_{50} = 0.28$
iii) $\tilde{a}_{45:\overline{101}} = 7$
iv) $\tilde{a}_{50:51} = 4$
v) $d = 0.05$
vi) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 50% | 200  |
|  2+ | 10% | 20  |

vii) Expenses are paid at the beginning of the year.
viii) The gross premium is calculated using the equivalence principle.
ix) The policy value basis is the same as the premium basis.

Calculate the gross premium policy value at the end of year 5.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 718 -->

35. POLICY VALUES: GROSS PREMIUM POLICY VALUE AND EXPENSE POLICY VALUE

SOLUTION: The data are the same as in Example 29C, page 592, where we calculated $G = 505.08$. At the fifth duration, the EPV of future expenses is $0.1G\bar{a}_{50:51} + 20\bar{a}_{50}$, and $\bar{a}_{50} = (1 - 0.28) / 0.05 = 14.4$, so the EPV of future expenses is $0.1(505.08)(4) + 20(14.4) = 490.032$. The gross premium policy value is therefore

$$
10,000A_{50} + 490.032 - 505.08\bar{a}_{50:51} = 2800 + 490.032 - 505.08(4) = \boxed{1269.712}
$$

Here is an example in which the policy value basis differs from the premium basis.

EXAMPLE 35B For a fully discrete 20-year term policy on (45) with face amount 1000:

i) First year expenses are $50\%$ of first year premium plus 20.
ii) Renewal expenses are $3\%$ of premium plus 5.
iii) Expenses are paid at the beginning of the year.
iv) The gross premium is calculated using the equivalence principle with the following premium basis:

- $q_{45+k} = 0.01, 0 \leq k \leq 19$
- $i = 0.04$

v) The policy value basis is

- $q_{45+k} = 0.008, 0 \leq k \leq 19$
- $i = 0.05$

Calculate $0V^g$ and $10V^g$.

SOLUTION: Let's calculate the gross premium $G$.

$$
\begin{array}{l}
G(0.97\bar{a}_{45:51} - 0.47) = 1000A_{45:51}^{1} + 5\bar{a}_{45:51} + 15 \\
\bar{a}_{45:51} = \sum_{k=0}^{19} \left(\frac{0.99}{1.04}\right)^{k} = \frac{1 - (0.99/1.04)^{20}}{1 - 0.99/1.04} = 13.03573 \\
A_{45:51} = 1 - \left(\frac{0.04}{1.04}\right)(13.03573) = 0.498626 \\
1000A_{45:51} = 1000\left(0.498626 - \left(\frac{0.99}{1.04}\right)^{20}\right) = 125.3436 \\
G = \frac{125.3436 + 5(13.03573) + 15}{0.97(13.03573) - 0.47} = 16.88115 \\
\end{array}
$$

The revised insurance and annuity values at time 0 using the policy value basis is:

$$
\bar{a}_{45:51} = \sum_{k=0}^{19} \left(\frac{0.992}{1.05}\right)^{k} = \frac{1 - (0.992/1.05)^{20}}{1 - 0.992/1.05} = 12.29301
$$

$$
A_{45:51} = 1 - \left(\frac{0.05}{1.05}\right)(12.29301) = 0.414618
$$

$$
1000A_{45:51} = 1000\left(0.414618 - \left(\frac{0.992}{1.05}\right)^{20}\right) = 93.6610
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 719 -->

35.2. EXPENSE POLICY VALUE

The insurance and annuity values at time 10 using the policy value basis is:

$$
\tilde{a}_{55:101} = \sum_{k=0}^{9} \left(\frac{0.992}{1.05}\right)^{k} = \frac{1 - (0.992/1.05)^{10}}{1 - 0.992/1.05} = 7.84728
$$

$$
A_{55:101} = 1 - \left(\frac{0.05}{1.05}\right)(7.84728) = 0.626320
$$

$$
1000A_{55:101}^{1} = 1000\left(0.626320 - \left(\frac{0.992}{1.05}\right)^{10}\right) = 59.7888
$$

The gross premium policy value at time 0 is

$$
_{0}V^{g} = 93.6610 + 15 + 5(12.29301) - 16.88115(0.97(12.29301) - 0.47) = \boxed{-23.2343}
$$

It is negative because the premium is higher than the equivalence principle premium calculated with the policy value basis.

The gross premium policy value at time 10 is

$$
_{10}V^{g} = 59.7888 + 5(7.84728) - 16.88115(0.97)(7.84728) = \boxed{-29.4718}
$$

Because of the constant mortality rate assumption, the policy value does not become positive.

![img-0.jpeg](_assets/Lesson 35 - Policy Values - Gross Premium Policy Value and Expense Policy Value/p719-i0-img-0.jpeg)

Quiz 35-1 For a fully discrete whole life policy of 100,000 on (50):

i) The gross premium is 2200.
ii) Expenses are 80% of first year premium plus 100 at initiation, plus 5% of renewal premiums plus 20 at the beginning of each renewal year, plus settlement expenses of 250.
iii) $A_{50} = 0.31$
iv) $A_{70} = 0.55$
v) $d = 0.04$

Calculate the gross premium policy value at time 20, before the 21st premium payment.

# 35.2 Expense policy value

When the gross premium is calculated using the equivalence principle and the premium basis is the same as the policy value basis, then $_{0}V^{g} = 0$. At issue, the present value of future benefits and expenses equals the present value of future premiums. It is then possible to split the gross premium into the net premium $P^n$ and the expense loading or expense premium $P^e$, so that $P^g = P^n + P^e$, where $P^g$ is the gross premium and $P^n$ is the net premium. We can then calculate an expense policy value $V^e$, which is the expected present value of future expenses minus the expected present value of future expense loadings. The gross premium policy value equals the net premium policy value plus the expense policy value.

The expense policy value is usually negative, because expenses are front-loaded. Since accountants hate negative numbers, they define the deferred acquisition cost or DAC to be the negative of the expense policy value.

EXAMPLE 35C For a fully discrete whole life insurance of 1000 on (55):

i) $\tilde{a}_{60} = 10$
ii) Commission expenses are 55% in the first year, 5% in other years.
iii) Other expenses are 20 in the first year, 4 in other years.
iv) All expenses are paid at the beginning of the year.
v) The gross premium is 47, and is calculated using the equivalence principle.
vi) The annual net premium is 40.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 720 -->

35. POLICY VALUES: GROSS PREMIUM POLICY VALUE AND EXPENSE POLICY VALUE

Table 35.1: Summary of gross premium policy value concepts

- The gross premium policy value at time  $t$  is calculated as expected present value of future benefits and expenses minus future gross premiums at time  $t$ , given that the policy is in force.
- The gross premium used in the calculation does not have to be determined by the equivalence principle. Even if it is, it may use different assumptions than used in calculating the gross premium policy value.
- If the gross premium is calculated using the equivalence principle on the same basis as the policy value, then the expense loading is the excess of the gross premium over the net premium.
- The expense policy value at time  $t$  is the expected present value of future expenses minus the expected present value of future expense loadings.

Calculate the expense policy value at the end of the fifth year.

SOLUTION: Annual renewal expenses are  $0.05(47) + 4 = 6.35$ . The present value of future renewal expenses is  $6.35(10) = 63.50$ . The present value of future renewal expense premiums is  $(47 - 40)(10) = 70$ . The expense policy value at the end of the fifth year is  $63.50 - 70 = -6.50$ .

EXAMPLE 35D For an annual premium 20-year endowment insurance of 10,000 on (55), you are given:

i) Benefits are paid at the end of the year of death.
ii)  $A_{55 - \overline{50}} = 0.40$
iii)  $A_{60:\overline{50}} = 0.45$
iv)  $\bar{a}_{55 - \overline{50}} = 15$
v)  $\bar{a}_{60:\overline{50}} = 13.75$
vi) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 40% | 100  |
|  2+ | 10% | 15  |

vii) Expenses are paid at the beginning of the year.
viii) The gross premium is calculated using the equivalence principle.
ix) The policy value basis is the same as the premium basis.

Calculate the expense loading, and the expense policy value at the end of the fifth year.

SOLUTION: The net premium is  $P = 10,000(0.40) / 15 = 266.67$ . The gross premium is

$$
\begin{array}{l} G \left(0. 9 \bar {a} _ {5 5 - \overline {{5 0 0}}} - 0. 3\right) = 4 0 0 0 + 1 5 \bar {a} _ {5 5 - \overline {{5 0 0}}} + 8 5 \\ G = \frac {4 0 0 0 + 1 5 (1 5) + 8 5}{0 . 9 (1 5) - 0 . 3} = 3 2 6. 5 2 \\ \end{array}
$$

The expense loading is  $326.52 - 266.67 = \boxed{59.85}$ .

The expense policy value is the expected present value of future expenses minus expense premiums, or

$$
{ } _ { 5 } V ^ { \epsilon } = ( 1 5 + 0 . 1 ( 3 2 6 . 5 2 ) - 5 9 . 8 5 ) ( 1 3 . 7 5 ) = \boxed { - 1 6 7 . 7 3 }
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 721 -->

EXERCISES FOR LESSON 35
699

# Exercises

## Gross premium policy value

35.1. For a whole life insurance policy of 100,000 on (60), you are given:

i) Mortality is uniformly distributed with $\omega = 100$.
ii) $i = 0.05$
iii) Gross premiums are paid annually, and are determined using the equivalence principle.
iv) Death benefits are paid at the moment of death.
v) Commissions are 50% of gross premiums in the first year, 5% in renewal years. They are paid at the same time as the premium is paid.
vi) Settlement expenses are 100. They are paid at the time the death benefit is paid.
vii) Other expenses are 200 in the first year, 10 in renewal years. They are paid at the beginning of the year.

Calculate the gross premium policy value at the end of the tenth year.

35.2. For a fully continuous whole life policy of 10,000 on (35):

i) $\mu = 0.01$
ii) $\delta = 0.04$
iii) Percent-of-premium expenses are 55% in the first year and 5% in renewal years, paid continuously.
iv) Per-policy expenses are 250 at policy issue plus 50 per year paid continuously.
v) Gross premiums are calculated using the equivalence principle.
vi) The policy value basis is the same as the premium basis.

Calculate the gross premium policy value at the end of 10 years.

35.3. For a special fully discrete whole life insurance on (65):

i) The death benefit is 1000 if death occurs before age 85, otherwise 2000.
ii) Mortality follows the Standard Ultimate Life Table.
iii) Expenses are 100% of first year premium and 5% of renewal premium.
iv) Gross premiums are determined using the equivalence principle.
v) $i = 0.05$

Calculate the gross premium policy value at time $t = 30$.

35.4. For a fully discrete 30-year term insurance on (25) of 100,000:

i) Benefits are paid at the end of the year of death.
ii) $\tilde{a}_{45:\overline{101}} = 8.2$
iii) $i = 0.03$
iv) $_{10}p_{45} = 0.96$
v) Expenses are 25% of premium plus 50 at issue, plus 5% of premium for each renewal premium.
vi) The gross premium is 260.

Calculate the gross premium policy value at time $t = 20$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 722 -->

35. POLICY VALUES: GROSS PREMIUM POLICY VALUE AND EXPENSE POLICY VALUE

35.5. For a whole life policy on (40) with benefits payable at the moment of death:

i) The face amount is 10,000.
ii) Premiums are payable annually for 20 years.
iii) First year expenses are 60% of first year premium plus 100, paid at issue.
iv) Renewal expenses are 4% of premium plus 5, payable at the beginning of every year.
v) $\bar{A}_{45} = 0.305$
vi) $\bar{a}_{45} = 14$
vii) $\bar{a}_{45 / [5]} = 10.2$
viii) $d = 0.05$
ix) The gross premium policy value at time 5 is 966.

Determine the gross premium.

## Expense premium and policy value

35.6. For a fully discrete whole life insurance on (55):

i) The face amount is 1000.
ii) First year expenses are 70% of premium.
iii) Renewal expenses are 5% of premium plus 10, paid at the beginning of each year except the first.
iv) Settlement expenses are 50.
v) $A_{55} = 0.310$
vi) $\bar{a}_{55} = 16.5$

Calculate the expense premium.

35.7. For a fully discrete 20-year endowment insurance of 50,000 on (45):

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) Percent of premium expenses are 30% in the first year, 5% in years 2–10, and 2% in years 11–20.
iv) Per policy expenses are 100 in the first year and 10 in renewal years.

Calculate the expense premium.

35.8. For a fully discrete whole life insurance of 10,000 on (45):

i) Both net and gross premiums are reduced by half starting with the 21st premium.
ii) Expenses are 50% of premium in the first year, 10% of premium in renewal years.
iii) $A_{45} = 0.15, A_{65} = 0.24, A_{75} = 0.40$
iv) $d = 0.04$
v) $20p_{45} = 0.90$
vi) $30p_{45} = 0.75$

Calculate the expense policy value at time 30.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 723 -->

EXERCISES FOR LESSON 35
701

35.9. For a fully discrete 20-year term insurance of 100,000 on (50):

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) You are given the following table of expenses:

|   | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  First year | 40% | 50  |
|  Renewal | 4% | 5  |

iv) Expenses are paid at the beginning of the year.

Calculate the expense policy value at time 15.

35.10. [MLC-S13:16] For a fully discrete whole life insurance policy of 2000 on (45), you are given:

i) The gross premium is calculated using the equivalence principle.
ii) Expenses, payable at the beginning of the year, are:

|   | % of Premium | Per 1000 | Per Policy  |
| --- | --- | --- | --- |
|  First year | 25% | 1.5 | 30  |
|  Renewal years | 5% | 0.5 | 10  |

iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$

Calculate the expense policy value at the end of policy year 10.

35.11. [150-S90:A3](6 points) For a fully discrete, 2-payment, 3-year term insurance of 20,000 on (x), you are given:

i) $i = 0.10$
ii) $q_{x} = 0.2, q_{x + 1} = 0.25, q_{x + 2} = 0.5$
iii) There are no withdrawals.
iv) Expenses, paid at the beginning of the policy year, are:

|   | Per Policy | Per 1000 of Insurance | Fraction of Premium  |
| --- | --- | --- | --- |
|  First Year | 50 | 4.50 | 0.18  |
|  Second Year | 15 | 1.50 | 0.10  |
|  Third Year | 15 | 1.50 | —  |

v) Settlement expenses, paid at the end of the year of death, are 30 per policy plus 1 per 1000 of insurance.

(a) The gross premium is calculated using the equivalence principle.
Verify that the gross premium per 1000 for this insurance is 395.84.
(b) Calculate the gross premium policy value per 1000 for this insurance at duration 1.
(c) Assume the company has an initial surplus of 500. The company actually charges a premium rate of 420 per 1000, and issues 10 policies of 20,000 each on the same day. Calculate its expected total surplus after three years, assuming no further issues.

Additional old SOA Exam LTAM questions: F18:B4(b)(ii), S19:16,18, F19:B1(c), S20:B5(c)-(d), F20:14, S21-1:B1(a),B2(b), F21-A:B1(c), F21-B:B1(c),B5(b)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 724 -->

35. POLICY VALUES: GROSS PREMIUM POLICY VALUE AND EXPENSE POLICY VALUE

Multiple choice sample questions: 7.4, 7.6, 7.7, 7.10, 7.14, 7.19, 7.24, 7.27, 7.29, 7.31, 7.38

# Solutions

35.1. Let's calculate $A_{60}$ and $A_{70}$, their continuous counterparts, and $\tilde{a}_{60}$ and $\tilde{a}_{70}$

$$
A_{60} = \frac{a_{\overline{501}}}{40} = \frac{1 - 1/1.05^{40}}{40(0.05)} = 0.428977
$$

$$
A_{70} = \frac{a_{\overline{501}}}{30} = \frac{1 - 1/1.05^{30}}{30(0.05)} = 0.512415
$$

$$
\tilde{A}_{60} = (i/\delta)(0.428977) = \left(\frac{0.05}{\ln 1.05}\right)(0.428977) = (1.024797)(0.428977) = 0.439614
$$

$$
\tilde{A}_{70} = (1.024797)(0.512415) = 0.525121
$$

$$
\tilde{a}_{60} = \frac{1 - 0.428977}{0.05/1.05} = 11.99148
$$

$$
\tilde{a}_{70} = \frac{1 - 0.512415}{0.05/1.05} = 10.23928
$$

Now we can calculate the gross premium.

$$
G\tilde{a}_{60} = 100,100\tilde{A}_{60} + (0.45 + 0.05\tilde{a}_{60})G + 190 + 10\tilde{a}_{60}
$$

$$
11.99148G = 100,100(0.439614) + 1.049574G + 309.9148
$$

$$
G = \frac{44,315.28}{10.94191} = 4050.05
$$

We calculate the gross premium policy value:

$$
\begin{array}{l}
_{10}V = 100,100\tilde{A}_{70} + (0.05G + 10)\tilde{a}_{70} - G\tilde{a}_{70} \\
= 52,564.61 + 102.3928 - 0.95(4050.05)(10.23928) = \boxed{13,270.9}
\end{array}
$$

35.2. We know that on an exponential-mortality policy the net premium policy value is 0, so we can ignore benefits in this calculation. Therefore, let $P^e$ be the expense loading—not the gross premium. Since the net premium is $10,000\mu = 100$, $G = P^e + 100$. By the equivalence principle,

$$
P^e \tilde{a}_{35} = G(0.5\tilde{a}_{35:\overline{1}}) + 0.05\tilde{a}_{35} + 250 + 50\tilde{a}_{35}
$$

$$
\tilde{a}_{35} = \frac{1}{0.01 + 0.04} = 20
$$

$$
\tilde{a}_{35:\overline{1}} = 20(1 - e^{-0.05}) = 0.975412
$$

$$
0.5\tilde{a}_{35:\overline{1}} + 0.05\tilde{a}_{35} = 1.487706
$$

$$
20P^e = (P^e + 100)(1.487706) + 1250
$$

$$
P^e = \frac{1250 + 148.7706}{20 - 1.487706} = 75.55901
$$

The gross premium policy value at the end of 10 years is

$$
\begin{array}{l}
_{10}V = (0.05G + 50)\tilde{a}_{45} - P^e\tilde{a}_{45} \\
= (0.05(175.55901) + 50)(20) - 75.55901(20) = \boxed{-335.621}
\end{array}
$$

If you didn't want to ignore the net premium policy value, you could calculate the gross premium as

$$
G\tilde{a}_{35} = \tilde{A}_{35} + (0.05\tilde{a}_{35} + 0.5\tilde{a}_{35:\overline{1}})G + 250 + 50\tilde{a}_{35}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 725 -->

EXERCISE SOLUTIONS FOR LESSON 35
703

$$
\bar{A}_{35} = 10,000 \left(\frac{0.01}{0.01 + 0.04}\right) = 2000
$$

$$
G = \frac{2000 + 250 + 1000}{20 - 1.487706} = 175.55901
$$

$$
\begin{array}{l}
10V = \bar{A}_{45} + 50\bar{a}_{45} - 0.95G\bar{a}_{45} \\
= 2000 + 1000 - 0.95(175.55901)(20) = \boxed{-335.621}
\end{array}
$$

Notice that the gross premium policy value is constant after the first year.

35.3. Let's calculate the gross premium.

$$
G(0.95\bar{a}_{65} - 0.95) = 1000A_{65} + 1000_{20}E_{65}A_{85}
$$

$$
G = \frac{354.77 + 0.24381(676.22)}{0.95(13.5498) - 0.95} = 43.5854
$$

Now we calculate the EPV of benefits and expenses at time 30.

$$
2000A_{95} + 0.05G\bar{a}_{95} = 2(818.97) + 0.05(43.5854)(3.8017) = 1646.22
$$

The gross premium policy value is $1646.22 - 43.5854(3.8017) = \boxed{1480.53}$.

35.4. The present value of future benefits and expenses at time 20 is

$$
A_{45;\overline{101}} = 1 - \frac{0.03}{1.03}(8.2) = 0.761165
$$

$$
A_{45;\overline{101}}^1 = 0.761165 - \frac{0.96}{1.03^{10}} = 0.046835
$$

$$
100,000A_{45;\overline{101}}^1 + 0.05(260)\bar{a}_{45;\overline{101}} = 4683.5 + 13(8.2) = 4790.1
$$

The gross premium policy value is $4790.1 - 260(8.2) = \boxed{2658.1}$.

35.5. Note that renewal expenses are payable even past the premium payment period, although the percent of premium expenses are 0 after the premium payment period. The gross premium policy value in terms of the gross premium is

$$
\begin{array}{l}
5V = 10,000\bar{A}_{45} + 5\bar{a}_{45} - 0.96G\bar{a}_{45;\overline{151}} \\
966 = 3050 + 5(14) - 0.96(10.2)G = 3120 - 9.792G \\
G = \frac{3120 - 966}{9.792} = \boxed{219.98}
\end{array}
$$

35.6. The net premium is $310/16.5 = 18.7879$. The gross premium $G$ is

$$
G(0.95\bar{a}_{55} - 0.65) = 1050A_{55} + 10(\bar{a}_{55} - 1)
$$

$$
G = \frac{1050(0.310) + 10(15.5)}{0.95(16.5) - 0.65} = 31.9800
$$

The expense premium is $31.9800 - 18.7879 = \boxed{13.1921}$.

35.7. The net premium is

$$
50,000\left(\frac{1}{\bar{a}_{45;\overline{501}}} - d\right) = 50,000\left(\frac{1}{12.9391} - \frac{0.05}{1.05}\right) = 1483.30
$$

The gross premium is

$$
G = \frac{50,000A_{45;\overline{501}} + 10\bar{a}_{45;\overline{501}} + 90}{0.98\bar{a}_{45;\overline{501}} - 0.03\bar{a}_{45;\overline{101}} - 0.25} = \frac{50,000(0.38385) + 10(12.9391) + 90}{0.98(12.9391) - 0.03(8.0751) - 0.25} = 1592.70
$$

The expense premium is $1592.70 - 1483.30 = \boxed{109.39}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 726 -->

35. POLICY VALUES: GROSS PREMIUM POLICY VALUE AND EXPENSE POLICY VALUE

35.8. The net premium $P$ and gross premium $G$ are

$$
\bar{a}_{45} = \frac{1 - 0.15}{0.04} = 21.25
$$

$$
\bar{a}_{65} = \frac{1 - 0.24}{0.04} = 19
$$

$$
{}_{20i}\bar{a}_{45} = v^{20} {}_{20}p_{45}\bar{a}_{65} = (0.96^{20})(0.90)(19) = 7.5582
$$

$$
\bar{a}_{45:\overline{20}i} = 21.25 - 7.5582 = 13.6918
$$

$$
P = \frac{10,000(0.15)}{21.25 - 0.5(7.5582)} = 85.86
$$

$$
G = \frac{1500}{0.9(21.25 - 0.5(7.5582)) - 0.4} = 97.89
$$

The expense premium for the first 20 years is $97.89 - 85.86 = 12.03$. The expense policy value is the EPV of future expenses minus expense premiums at time 30. Don't forget that both the gross and the expense premiums are reduced by half after 20 years.

$$
\bar{a}_{75} = \frac{1 - 0.4}{0.04} = 15
$$

$$
{}_{30}V^{\epsilon} = \big((0.1)(0.5)(97.89) - (0.5)(12.03)\big)(15) = \boxed{-16.81}
$$

35.9. Calculate the net premium and the gross premium.

$$
100,000A_{50:\overline{20}i}^{1} = 100,000(A_{50:\overline{20}i} - _{20}E_{50}) = 100,000(0.38844 - 0.34824) = 4,020.0
$$

$$
\bar{a}_{50:\overline{20}i} = 12.8428
$$

$$
P = \frac{4,020.0}{12.8428} = 313.02
$$

$$
G = \frac{4,020.0 + 5(12.8428) + 45}{0.96(12.8428) - 0.36} = 344.99
$$

The expense premium is $344.99 - 313.02 = 31.97$. The expense policy value is the EPV of future expenses minus expense premiums at time 15, or

$$
\bar{a}_{65:\overline{5}i} = 13.5498 - (0.75455)(12.0083) = 4.4889
$$

$$
{}_{15}V^{\epsilon} = \big(0.04(344.99) + 5 - 31.97\big)(4.4889) = \boxed{-59.14}
$$

35.10. We will use the second approach of the official solution. First we must calculate the gross premium. Note that per-policy and per-1000 expenses add up to $10 + 2(0.5) = 11$ in renewal years, $30 + 2(1.5) = 33$ in the first year.

$$
G = \frac{2000A_{45} + 11\bar{a}_{45} + 22}{0.95\bar{a}_{45} - 0.2} = \frac{2000(0.15161) + 11(17.8162) + 22}{0.95(17.8162) - 0.2} = 31.1621
$$

The net premium is $2000A_{45} / \bar{a}_{45} = 2000(0.15161) / 17.8162 = 17.0193$. The expense premium is therefore $31.1621 - 17.0193 = 14.1428$. The expense policy value is the EPV of expenses minus expense premiums at time 10, or

$$
(11 + 0.05G - 14.1428)\bar{a}_{55} = \big(11 + 0.05(31.1621) - 14.1428\big)(16.0599) = \boxed{-25.45}
$$

The official solution provides a shortcut. Level expenses have no effect on the policy value, so they can be ignored. We can calculate the expense premium using only first year expenses, and then the expense policy value will be negative the expected present value of expense premiums. The expense premium using only first year expenses is $(22 + 0.2G) / \bar{a}_{45} = (22 + 0.2(31.1621)) / 17.8162 = 1.5846$. The expense policy value at time 10 is $-1.5846(16.0599) = \boxed{-25.45}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 727 -->

QUIZ SOLUTIONS FOR LESSON 35
705

35.11.

(a) Note that $p_x = 0.8$ and $2p_x = (0.8)(0.75) = 0.6$.

$$
G \left(0.82 + \frac{0.9(0.8)}{1.1}\right) = (20,000 + 30 + 20)A_{\pm 31}^{1} + 50 + 4.5(20) + \frac{(15 + 1.5(20))(0.8)}{1.1} + \frac{(15 + 1.5(20))(0.6)}{1.1^2}
$$

$$
1.474545G = 20,050A_{\pm 31}^{1} + 195.0413
$$

$$
A_{\pm 31}^{1} = \frac{0.2}{1.1} + \frac{(0.8)(0.25)}{1.1^2} + \frac{0.6(0.5)}{1.1^3} = 0.572502
$$

$$
G = \frac{20,050(0.572502) + 195.0413}{1.474545} = 7916.82
$$

Dividing by 20, the per-1000 gross premium is $7916.82/20 = 395.84$.

(b) At time 1, the EPV of future benefits plus settlement expenses is $20,050(0.25/1.1 + (0.75)(0.5)/1.1^2) = 10,770.66$. The EPV of future per-policy and per-1000 expenses is $45(1 + 0.75/1.1) = 75.6818$. The EPV of future gross premiums net of per-premium expenses is $7916.82(0.9) = 7125.138$. So the gross premium policy value is $10,770.66 + 75.68 - 7125.14 = 3721.20$. Per 1000, it is $3721.20/20 = 186.06$

(c) Per 1000, the company collects $420 - 395.84 = 24.16$ beyond what it needs to pay expenses and benefits, but per-premium expense results in retaining only $0.82(24.16)$ in the first year and $0.9(24.16)$ in the second year for each policy in force at the beginning of the year. Initially, it gets 10 times this amount; at the beginning of year 2, it gets $10p_x = 8$ times this amount. This accumulates with interest. So surplus is

$$
500(1.1^3) + 20(24.16(0.82)(10)(1.1^3) + 8(24.16)(0.9)(1.1^2)) = 10,148.88
$$

## Quiz Solutions

35-1.

$$
\tilde{a}_{70} = \frac{1 - 0.55}{0.04} = 11.25
$$

$$
20V = 0.55(100,000 + 250) + 20(11.25) - 0.95(2200)(11.25) = 31,850
$$

![img-1.jpeg](_assets/Lesson 35 - Policy Values - Gross Premium Policy Value and Expense Policy Value/p727-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 728 -->

^{}[]



<!-- page 729 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Self-reflection is a means to observe and analyze oneself in order to grow as a person and actuary!

You have a flair for adding a fanciful dimension to any story.

![img-2.jpeg](_assets/Lesson 35 - Policy Values - Gross Premium Policy Value and Expense Policy Value/p729-i0-img-2.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 730 -->

^{}[]
