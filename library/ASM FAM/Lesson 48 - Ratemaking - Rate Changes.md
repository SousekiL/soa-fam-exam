<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 48 Ratemaking: Rate Changes -->



<!-- page 941 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 48

## Ratemaking: Rate Changes

**Reading:** Introduction to Ratemaking and Loss Reserving for Property and Casualty Insurance 4.8.1

**Rate changes** are calculated in three steps:

1. Calculate the overall average rate change
2. Update class **differentials**
3. Balance back

For each step, there are two methods: loss cost and loss ratio.

We will only discuss the first step. You will learn the other two steps if you take ASTAM. In this step, we combine all data from all classes.

The **loss cost method** develops the new average gross rate directly. We calculate average loss cost:

$$
\text{Average loss cost} = \frac{\text{Expected losses, trended and developed}}{\text{Number of earned exposures}}
$$

We then add in expenses to obtain the premium:

$$
\text{Average gross rate} = \frac{\text{Average loss cost} + F}{R}
$$

where $F$ is fixed expense per policy and $R$ is the permissible loss ratio. The rate change is

$$
\text{Indicated rate change} = \frac{\text{Average gross rate}}{\text{Current average gross rate}} - 1
$$

The **loss ratio method** compares the loss ratio experienced with current rates to the permissible loss ratio.

$$
\text{Indicated rate change} = \frac{\text{Effective loss ratio} + \text{Fixed expense ratio}}{R} - 1
$$

The effective loss ratio is

$$
\text{Effective loss ratio} = \frac{\text{Expected losses, trended and developed}}{\text{Earned premiums at current rates}}
$$

and the fixed expense ratio is

$$
\text{Fixed expense ratio} = \frac{\text{Fixed expenses per exposure}}{\frac{\text{Earned premiums at current rates}}{\text{Number of earned exposures}}}
$$

or

$$
\text{Fixed expense ratio} = \frac{\text{Total fixed expenses}}{\text{Earned premiums at current rates}}
$$

but the first formula is more likely to be used since it may be difficult to associate total fixed expenses with the block of business under consideration.

919



<!-- page 942 -->

48. RATEMAKING: RATE CHANGES

EXAMPLE 48A You are given the following information:

i) A rate filing is based on experience in AY2 and AY3, with 30% weight on AY2 and 70% weight on AY3.
ii) Developed losses for the two years are 505,000 and 642,000 respectively.
iii) Earned premiums at current rates are 725,000 in CY2 and 992,000 in CY3.
iv) The annual trend factor is 5%.
v) Rates are effective on 10/1/CY5 for one year.
vi) All policies are one-year policies.
vii) The permissible loss rate is 0.65.

Calculate the indicated rate change.

SOLUTION: We compute the loss ratio based on AY2 and based on AY3 and then take their weighted average. The textbook specifies this order of computation in their similar exercise 4.22. For AY2, trend goes from 7/1/CY2 to 10/1/CY6, or 4.25 years, and for AY3 trend is for 3.25 years. The loss ratio for AY2 is

$$
\frac {505,000(1.05^{4.25})}{725,000} = 0.857053
$$

The loss ratio for AY3 is

$$
\frac {642,000(1.05^{3.25})}{992,000} = 0.758383
$$

The weighted average is 0.3(0.857053) + 0.7(0.758383) = 0.787984. The rate change is 0.787984 / 0.65 - 1 = 0.212283.

EXAMPLE 48B You are given the following information:

i)

|   | Current Premium Rate | Earned Exposures | Losses Developed and Trended  |
| --- | --- | --- | --- |
|  Territory 1 | 200 | 5,000 | 700,000  |
|  Territory 2 | 300 | 3,000 | 500,000  |

ii) Fixed expenses are 10 per exposure.
iii) Permissible loss ratio is 0.6.

Calculate the indicated rate increase.

SOLUTION: Premium at current rates is 200(5,000) + 300(3,000) = 1,900,000. Losses are 700,000 + 500,000 = 1,200,000. The fixed expense ratio is 10/(1,900,000/8,000) = 0.042105. By the loss ratio method, the indicated rate change is

$$
\frac {1,200,000/1,900,000 + 0.042105}{0.6} - 1 = 0.1228
$$

![img-0.jpeg](_assets/Lesson 48 - Ratemaking - Rate Changes/p942-i0-img-0.jpeg)

Quiz 48-1 You are preparing a rate filing for 6-month policies effective 1/1/CY7 for 1 year. You use AY3 data.

Losses for AY3 developed to ultimate are 700,000. Earned premiums at current levels are 1,000,000. Annual trend is 4%.

The permissible loss ratio is 0.66.

Calculate the indicated rate change.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 943 -->

EXERCISES FOR LESSON 48
921

# Exercises

48.1. You are filing a rate change from current rates in effect since 5/1/2018. To determine the overall rate change required, you use the loss ratio method. The rate change is based on experience on policies issued in 2017 and 2018. Fixed expenses are 50 per policy. Earned premiums and number of exposures for 2017 and 2018 were

|  Calendar Year | Earned Premiums | Number of Exposures  |
| --- | --- | --- |
|  2017 | 378,250 | 750  |
|  2018 | 450,000 | 900  |

All policies are one-year policies and are issued uniformly throughout the year.

Previous rate changes were +4.5% on 5/1/2016, +3.5% on 5/1/2017, and +6% on 5/1/2018.

Calculate the fixed expense ratio used for the rate change calculation.

48.2. Current insurance rates, earned exposures, and loss experience are

|  Territory | Earned Exposures | Premium Rate | Ultimate Losses, Trended  |
| --- | --- | --- | --- |
|  Territory 1 | 5000 | 385.00 | 1,530,000  |
|  Territory 2 | 4000 | 492.00 | 1,375,000  |
|  Territory 3 | 1000 | 711.00 | 645,000  |

The fixed expense ratio is 0.05. The permissible loss ratio is 0.70.

Calculate the indicated overall rate change.

48.3. You are calculating the indicated overall rate change for one-year policies to be effective for the year beginning 7/1/2019, using data from policy year 2017. You are given:

i) Trend is 5% per year.
ii) Incurred losses for policy year 2017 were 450,000 as of 12/31/2018.
iii) Loss development factors for incurred losses for a policy year are 1/0: 1.4
2/1: 1.1

where the years are measured off the policy year. For example, year 0 is incurred losses as of 12/31/2017 and year 1 is incurred losses as of 12/31/2018.

Losses are mature after 2 years.

iv) Earned premiums for policy year 2017 were 600,000.
v) On 10/1/2017 there was a rate change of +7%.
vi) The permissible loss ratio is 0.75.

Calculate the overall rate change.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 944 -->

48. RATEMAKING: RATE CHANGES

48.4. [FAM-S Sample Question #69] You use the following information to determine a rate change.

i)

|  Accident Year | Earned Premium at Current Rates | Incurred Losses | Weight Given to Accident Year  |
| --- | --- | --- | --- |
|  AY8 | 4252 | 2260 | 40%  |
|  AY9 | 5765 | 2610 | 60%  |

ii) Trend Factor:  $7\%$  per annum effective
iii) Loss Development Factor (to Ultimate): AY8: 1.08

AY9: 1.18

iv) Permissible Loss Ratio: 0.657
v) All policies are one-year policies, are issued uniformly through the year, and rates will be in effect for one year.
vi) Proposed Effective Date: July 1, CY10

Calculate the required portfolio-wide rate change.

(A)  $-26\%$

(B)  $-16\%$

(C)  $-8\%$

(D)  $-1\%$

(E)  $7\%$

# Solutions

48.1. We have to calculate earned premium at current rates. Cumulative rate ratios are 1.045 after the first rate change,  $1.045(1.035) = 1.081575$  after the second change, and  $1.081875(1.06) = 1.14647$  after the third change. The diagram is

![img-1.jpeg](_assets/Lesson 48 - Ratemaking - Rate Changes/p944-i0-img-1.jpeg)

The upper left triangles for 2017 and 2018 have area  $\left(\frac{1}{2}\right)\left(\frac{1}{3}\right)\left(\frac{1}{3}\right) = \frac{1}{18}$ . The lower right triangles for 2017 and 2018 have area  $\left(\frac{1}{2}\right)\left(\frac{2}{3}\right)\left(\frac{2}{3}\right) = \frac{4}{18}$ . Average premium in 2017 is

$$
\left(\frac {1 + 1 3 (1 . 0 4 5) + 4 (1 . 0 8 1 5 7 5)}{1 8}\right) P = 1. 0 5 0 6 2 8 P
$$

The on-level factor is  $1.14647 / 1.050628 = 1.09122$ . Average premium in 2018 is

$$
\left(\frac {1 . 0 4 5 + 1 3 (1 . 0 8 1 5 7 5) + 4 (1 . 1 4 6 4 7)}{1 8}\right) P = 1. 0 9 3 9 6 4 P
$$

The on-level factor is  $1.14647 / 1.093964 = 1.048$ .

Earned premium at current rates is

$$
1. 0 9 1 2 2 (3 7 8, 2 5 0) + 1. 0 4 8 (4 5 0, 0 0 0) = 8 8 4, 3 5 3
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 945 -->

QUIZ SOLUTIONS FOR LESSON 48
923

for $750 + 900 = 1650$ exposures. The fixed expense ratio is

$$
\frac{50}{884,353/1,650} = \boxed{0.093289}
$$

48.2. Since the fixed expense ratio is given, we'll use the loss ratio method. The experience loss ratio at current rates is

$$
\frac{1,530,000 + 1,375,000 + 645,000}{5000(385) + 4000(492) + 1000(711)} = 0.771069
$$

The indicated rate change is

$$
\frac{0.771069 + 0.05}{0.70} - 1 = \boxed{0.1730}
$$

48.3. Losses have to be developed and trended. The development factor is 1.1. Average date of loss for PY2017 is $1/1/2018$, and average accident date for new rates is $7/1/2020$, so trend factor is $1.05^{2.5}$. Ultimate losses developed and trended are $450,000(1.1)(1.05^{2.5}) = 559,215$.

Earned premiums must be brought up to current level. Notice that policy year data for earned premiums rather than calendar year data is given, which makes the calculation of the proportion of premium at each rate simpler. Since the rate change was on $10/1/2017$, $25\%$ of the policies paid the higher rate, so earned premium rate was $(0.75 + 0.25(1.07))P = 1.0175P$, and current premium rate is $1.07P$. Earned premiums at current rates are $600,000(1.07/1.0175) = 630,958$. The experience loss ratio is $559,215/630,958 = 0.886294$. The indicated rate change is $0.886294/0.75 - 1 = \boxed{0.1817}$.

48.4. AY8 is centered at $7/1/CY8$ and AY9 is centered at $7/1/CY9$. Rates are effective for one year policies issued on the average on $1/1/CY11$, so average accident date for those policies is $7/1/CY11$. Thus there are 3 years of trend for AY8 and two years of trend for AY9. Trended and developed losses are $2260(1.08)(1.07^3) = 2990$ for AY8 and $2610(1.18)(1.07^2) = 3526$ for AY9. Loss ratios are $2990/4252 = 0.7032$ for AY8 and $3526/5765 = 0.6116$ for AY9. Average loss ratio is $0.4(0.7032) + 0.6(0.6116) = 0.6483$. The indicated rate change is $0.6483/0.657 - 1 = \boxed{-0.0133}$. (D)

## Quiz Solutions

48-1. Losses are trended from $7/1/CY3$ to $10/1/CY7$, or 4.25 years. The loss ratio is

$$
\frac{700,000(1.04^{4.25})}{1,000,000} = 0.826970
$$

The indicated rate change is $0.826970 / 0.66 - 1 = \boxed{0.2530}$.

![img-2.jpeg](_assets/Lesson 48 - Ratemaking - Rate Changes/p945-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 946 -->

^{}[]



<!-- page 947 -->

# Part XI

# Severity, Frequency, and Aggregate Loss



<!-- page 948 -->

926

In this part, we discuss an approach to ratemaking different from that in the previous part. Instead of looking at past experience directly, we assume that we have fitted parametric distributions to our past data. We use these distributions to price the product.

It is convenient to decompose losses into frequency and severity components. Let's define severity, frequency, and aggregate loss.

- **Severity** is the (average) size of a loss. If the average auto liability loss size is 27,000, then 27,000 is the severity.
- **Frequency** is the (average) number of claims per time period, usually per year. If a group of 100 policyholders submits an average of 5 claims per year, frequency is 0.05.
- **Aggregate loss** is the total losses paid per time period, usually per year. If a claim of 200 and a claim of 500 are submitted in a year, aggregate losses are 700.
- **Pure premium** is the (expected) aggregate loss per policyholder per time period, usually per year. If on the average 0.05 claims are submitted per year and each claim averages 10,000, and frequency and severity are independent, then pure premium is $(0.05)(10,000) = 500$.

In the above definitions, the words "average" and "expected" are in parentheses. The above terms are not that precise; sometimes they refer to a random variable and sometimes they refer to the expected value. It is OK to say pure premium is 500 (as we said above), but it is also OK to speak about the variance of pure premium. You will have to figure out the precise meaning from the context.

We split aggregate losses into frequency and severity because these components behave differently. Frequency is a discrete random variable, and is a function of the general environment, the propensity for accidents. Severity is a continuous random variable, and while it depends on the general environment too, it is also impacted by inflation. Modeling them separately is therefore advisable.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
