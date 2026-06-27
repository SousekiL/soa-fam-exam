<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 47 Ratemaking: Preliminary Calculations -->



<!-- page 923 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 47

# Ratemaking: Preliminary Calculations

Reading: Introduction to Ratemaking and Loss Reserving for Property and Casualty Insurance 4.1–4.7

## 47.1 Basic concepts of ratemaking

### Objectives of ratemaking

Essential objectives of ratemaking are:

1. Cover expected losses and expenses.
2. Allow for contingencies.
3. Encourage loss control. A classification system can lower premiums to policyholders who take measures to minimize loss.
4. Satisfy regulators.

Desirable objectives of ratemaking are:

1. Produce rates that are stable. Fluctuations in experience should be smoothed out.
2. Produce rates that are reasonably responsive to change. To some extent this conflicts with the previous objective.
3. Be simple and easy to understand. Loss control is not promoted if a policyholder cannot understand the factors that increase or decrease rates.

### Years

There are at least three types of year that we talk about:

1. Calendar year (CY). Events that occur in a calendar year are associated with that calendar year. In a calendar year, we receive written premiums for policies sold in that year and make payments for accidents that may have occurred in the current year or several years back. Incurred losses in the calendar year equal paid losses plus the change in reserve for calendar year $z$, Incurred losses for CY$z$ = Payments in CY$z$ + Reserve on 12/31/CY$z$ - Reserve on 12/31/CY$z$ - 1
2. Accident year (AY). Accidents that occur in a specific calendar year are associated with that accident year, regardless of when the policy was sold.¹
3. Policy year (PY). The policy year is the calendar year during which the policy was sold. A one-year policy sold in PY1, unless it was sold on 1/1/PY1, will extend into CY2.

Ideally we would associate premiums and losses with the policies sold in a specific policy year. But this would delay the compilation of data, since one-year policies issued in PY$z$ can be in force as late as 12/31/PY$z$ + 1. To use more recent information, we associate accidents in AY$z$ with the earned premiums of CY$z$. We defined earned premium on page 881.

¹We tend to look at automobile insurance as the typical insurance, and thus talk about accidents. But for other lines of insurance, AY can refer to the year of any insurance incident—such as the year damage occurred to a dwelling under homeowner’s insurance, or the year a car was stolen or vandalized under auto comprehensive insurance.



<!-- page 924 -->

Exposure unit

Rates are calculated per exposure unit. A good exposure unit should Correlate with the amount of potential loss Be easy to determine Be difficult to manipulate Be easy to record and administer Be understandable to the policyholder

For auto insurance, the exposure unit is usually a vehicle year. Mileage driven may be a better exposure unit in that it correlates better with the amount of potential loss, but usually is hard to determine and administer. However, some companies are now offering devices that allow them to monitor mileage so that they can use mileage as an exposure unit in calculating premiums.

### 0.47.2 Preliminary calculations for ratemaking

A rate filing’s main purpose is to indicate the change in rates needed. For example, a rate filing may indicate that an increase of 5.2% is indicated. It must determine the expected losses during the period the rate filing is in effect as a function of expected premiums. We’ll now discuss preliminary calculations needed to project losses and premiums.

#### 0.47.2.1 Loss development and trend

As we discussed in Lesson 46, accident claims can take many years to close. We receive data with incurred claims and paid-to-date claims, but we must project these numbers to their ultimate level. Optionally we can discount future payments. Loss development is the projection of claims to their ultimate level. Rates must be based on the total amount that eventually gets paid.

Usually age-to-ultimate development factors are greater than 1, but they may be less than 1 if: Projection is based on incurred claims and case reserves were too conservative.Some losses are recovered through subrogation and salvage.

Trend may be estimated from historical data by linear regression on the logarithm of past loss costs, which assumes exponential (or compound) growth. We will assume a constant rate of growth, or exponential growth, in most of our examples.

Let’s discuss the number of years over which costs must be trended. If we use accident year date, we assume the loss occurred in the middle of the calendar year of the accident. We are calculating rates that will be effective at some future date. Suppose the new rates will be effective for one year, and that they apply to one-year policies. As usual, we’ll assume policy sales and accident occurrences occur uniformly throughout any period. Then the average policy will be sold 6 months after the effective date, and the average accident will occur 6 months after the policy is sold, so the average accident will occur 1 year after the effective date.

###### Example 0.47.1.

You are using AY2017 data to calculate rates, effective Oct. 1, 2020 for one year, on one-year policies.

Developed losses per exposure for AY2017 are 500. The annual effective trend is 4.5%.

Calculate the losses used to calculate the rates.

Solution: For AY2017, the average accident date is 7/1/2017. The average accident date for the new rates is 10/1/2021, as derived in the paragraph preceding this example. That means trend is over a $4\frac{1}{4}$ year period. The trended loss cost is $500(1.045^{4.25})=\boxed{602.86}$.



<!-- page 925 -->

47.2. PRELIMINARY CALCULATIONS FOR RATEMAKING

903

![img-0.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p925-i0-img-0.jpeg)

Quiz 47-1 You are using AY2 data to calculate rates, effective 5/1/CY5 for two years, on six-month policies. The annual effective trend is 5%. Calculate the trend factor that AY2 losses are multiplied by.

Notice that trend and loss development are not redundant. They are two distinct adjustments. Loss development projects losses of a specific accident year to their final value. Trend compares different accident years and accounts for increases in costs from year to year.

## 47.2.2 Expenses

Some expenses are considered to be associated with the losses and are combined with the losses when ratemaking. These expenses are called loss adjustment expenses (LAE). Some loss adjustment expenses, such as legal costs to defend a policyholder, are tied with specific losses and are called allocated loss adjustment expenses (ALAE). Other loss adjustment expenses, such as the salary of the manager of the home office claim department, are not associated with specific losses. They are called unallocated loss adjustment expenses (ULAE). They are allocated to losses by formula. You are responsible for knowing the meanings of the abbreviations ALAE and ULAE. U.S. statutory accounting splits expenses differently, into Defense and Cost Containment (DCC), such as legal defense, and Adjusting and Other Expenses (AAO), such as adjusters. According to the textbook, DCC is generally considered ALAE and AAO is generally considered ULAE. But this classification is not universal; companies may differ in how they classify LAE.

Other expenses, such as commissions and premium taxes, as well as a provision for contingencies and profit, are provided for through the loss ratio. Let $L$ be the loss cost, developed and trended and including LAE. Let $V$ be the proportion of premium needed for expenses, contingencies, and profit. Then the gross premium rate is

$$
\text{Gross rate} = \frac{L}{1 - V}
$$

$1 - V$ is the permissible loss ratio. Let $R = 1 - V$ be the permissible loss ratio, then the gross rate is

$$
\text{Gross rate} = \frac{L}{R}
$$

Sometimes expenses are broken down into variable expenses, which are expenses that vary directly with premium (such as commissions and premium taxes), and fixed expenses, expenses that do not vary directly with premium, such as the salaries of the actuarial department. Let $F$ be the fixed expense per policy. Then the gross premium rate is

$$
\text{Gross rate} = \frac{L + F}{R}
$$

If $F$ is an amount fixed by state regulation and the regulation does not allow $F$ to be grossed up by the loss ratio, then

$$
\text{Gross rate} = \frac{L}{R} + F
$$

## 47.2.3 Credibility

In property/casualty lines data gets stale quickly due to changing regulations and changing environment. Often an actuary only has sparse data available for ratemaking, data with limited statistical significance. In such a case, the actuary assigns a certain weight to the data and assigns the complement of the weight to assumptions underlying the previously used rates, or to intercompany data. The weight assigned to data is called the credibility of the data, and is denoted by $Z$. If $Z = 1$, we say that the data is fully credible. Otherwise it is partially credible.

We will study credibility in detail later on in Part XIII. For the meantime, we will use one of the following two formulas for calculating credibility. The first formula is

$$
Z = \min \left(\sqrt{\frac{n}{1082}}, 1\right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 926 -->

47. RATEMAKING: PRELIMINARY CALCULATIONS

where  $n$  is the number of units of data we have, usually the number of claims. The magic number 1082, which we'll derive when we study credibility, is the one most commonly used, but if the data has a lot of variability (as measured by the coefficient of variation), a higher number may be used. This formula for partial credibility is called the "square root rule".

The second formula that may be used is

$$
Z = \frac {E}{E + K}
$$

where  $E$  is some measure of exposure. The textbook suggests  $E$  could be premium income but has no suggestion for  $K$ . This formula never grants full credibility unless  $K = 0$ .

Credibility will be used in the following ways:

1. To estimate loss cost, we use a weighted average of our data and intercompany data.
2. To estimate class differentials, we use a weighted average of our recent experience and our previous class differentials.

## 47.2.4 Premium at current rates

To project premiums during the rate filing period, we must start with earned premiums at current rates.

We mentioned that in order to use recent data, we compare AYz data to earned premium in CYz. However, premiums may have increased since CYz. Even if  $z$  is the current year, premiums may have changed during years  $z - 1$  and  $z$ , and earned premiums in CYz for one-year policies are based on written premiums in years  $z - 1$  and  $z$ .

Thus it is necessary to adjust the earned premiums to bring them up to current rates. To do this exactly, we go through every combination of rate level, class, and territory, and multiply the earned exposure for each combination by the current premium rate for that combination, then add up the products. Earned exposure is derived from exposure the same way earned premium is derived from written premium. For example, for a one-year policy, 1/12 of exposure is earned each month.

An approximate method for adjusting earned premium is the parallelogram method. It assumes that earned premium at each rate level flows in uniformly throughout the year, as it would if the volume of business did not grow or shrink.

Suppose all policies are one-year policies, and we are given the following earned premium data:

|  Year | Earned Premium  |
| --- | --- |
|  CY2 | 8,000  |
|  CY3 | 9,000  |
|  CY4 | 11,000  |

Rate increases occurred on the following dates:

|  Date | Rate increase  |
| --- | --- |
|  7/1/CY1 | +5.0%  |
|  10/1/CY2 | +4.2%  |
|  3/1/CY4 | +6.5%  |

Policies sold before 7/1/CY1 continue to earn premium in CY2, since they earn premium for a full year after they are issued. We draw a diagonal line from (7/1/CY1, 0) to (7/1/CY2, 1). To the left of this line, the premium is  $P$ ; to the right of this line it is  $1.05P$ . We do the same for the second and third rate increases. Cumulative rates are (1.05)(1.042)  $P = 1.0941P$  after the second rate increase and (1.0941)(1.065)  $P = 1.165217P$  after the third rate increase. The result is Figure 47.1.

Now we calculate the average premium rate in each calendar year by calculating the areas in which each rate level is effective. For CY2, the area of the upper left triangle is  $\left(\frac{1}{2}\right)\left(\frac{1}{2}\right)\left(\frac{1}{2}\right) = \frac{1}{8}$  and the area of the lower right triangle

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 927 -->

47.2. PRELIMINARY CALCULATIONS FOR RATEMAKING

![img-1.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p927-i0-img-1.jpeg)
Figure 47.1: Parallelogram method

is  $\left(\frac{1}{2}\right)\left(\frac{1}{4}\right)\left(\frac{1}{4}\right) = \frac{1}{32}$ . The area of the rest of the CY2 square is  $1 - \frac{1}{8} - \frac{1}{32} = \frac{27}{32}$ . The average premium rate for CY2 is

$$
\left(\frac {1}{8} (1) + \frac {2 7}{3 2} (1. 0 5) + \frac {1}{3 2} (1. 0 9 4 1)\right) P = 1. 0 4 5 1 2 8 P
$$

For CY3, the upper left triangle ends at  $10/1/\mathrm{CY}3$ . The area of that triangle is  $\left(\frac{1}{2}\right)\left(\frac{3}{4}\right)\left(\frac{3}{4}\right) = \frac{9}{32}$ . The average premium rate for CY3 is

$$
\left(\frac {9}{3 2} (1. 0 5) + \frac {2 3}{3 2} (1. 0 9 4 1)\right) P = 1. 0 8 1 6 9 7 P
$$

For CY4, the area of the lower right triangle is  $\left(\frac{1}{2}\right)\left(\frac{5}{6}\right)\left(\frac{5}{6}\right) = \frac{25}{72}$ . The average premium rate for CY4 is

$$
\left(\frac {4 7}{7 2} (1. 0 9 4 1) + \frac {2 5}{7 2} (1. 1 6 5 2 1 7)\right) P = 1. 1 1 8 7 9 3 P
$$

The current rate level is 1.165217P. We divide that by the average rate level in each year to obtain the multiplier for that calendar year's earned premiums. That multiplier is called the on-level factor. Earned premiums at current levels are

$$
\left(\frac {8 , 0 0 0}{1 . 0 4 5 1 2 8} + \frac {9 , 0 0 0}{1 . 0 8 1 6 9 7} + \frac {1 1 , 0 0 0}{1 . 1 1 8 7 9 3}\right) (1. 1 6 5 2 1 7) = \boxed {3 0, 0 7 1}
$$

If the term of the policies is not one year, the height of the rectangle represents the proportion of the policy period. For example, for a calculation with 6-month policies, the rectangle is still one unit high, with the top representing 6 months, the height of 0.5 units representing 3 months, and so on.

![img-2.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p927-i1-img-2.jpeg)

Quiz 47-2 Rates for one-year policies effective on  $5/1/\mathrm{CY4}$  are increased by  $8\%$ . There are no other rate changes in CY3 or CY4. It is currently 12/1/CY4.

Calculate the on-level factor to express CY4 earned premiums at current rates.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 928 -->

47. RATEMAKING: PRELIMINARY CALCULATIONS

# Exercises

47.1. A loss on a policy issued on 3/10/CY2 occurs on 12/15/CY2. It is reported on 1/10/CY3. The following are payments and amounts of reserves set up subsequently:

|  Date | Paid on that date | Reserve on that date  |
| --- | --- | --- |
|  12/31/CY3 | 0 | 32,000  |
|  3/15/CY4 | 5,000 | 32,000  |
|  12/31/CY4 | 0 | 55,000  |
|  6/30/CY5 | 40,000 | 0  |

The case is closed on 6/30/CY5.

Calculate the incurred loss by policy year, accident year, and calendar year.

47.2. You are using data from accident year 2021 to set rates for one-year policies sold between Sept. 1, 2025 and Aug. 31, 2026.

Calculate the number of years of trend to apply to the data.

47.3. You are using data from accident year 2022 to set rates for six-month policies. The rates are effective July 1, 2025 for two years.

Calculate the number of years of trend to apply to the data.

47.4. You are given the following ratemaking data:

|  Accident Year | Earned Exposure Units | Ultimate Losses (Fully Developed)  |
| --- | --- | --- |
|  AY1 | 2,123 | 675,300  |
|  AY2 | 2,241 | 722,040  |
|  AY3 | 2,525 | 851,875  |
|  AY4 | 2,784 | 982,800  |

Trend is 3.5%.

You are calculating rates on one-year policies effective for the year beginning Feb. 1, CY7 using a weighted average of the four accident years, with weights of 10%, 20%, 30%, and 40% on AY1, AY2, AY3, and AY4 respectively.

Calculate the trended loss cost used for calculating those rates.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 929 -->

EXERCISES FOR LESSON 47

47.5. [FAM-S Sample Question #76] Company XYZ sells homeowners insurance policies. You are given:

i) The loss costs by accident year are:

|  Accident Year | Loss Cost  |
| --- | --- |
|  AY1 | 1300  |
|  AY2 | 1150  |
|  AY3 | 1550  |
|  AY4 | 1800  |

ii) The slope of the straight line fitted to the natural log of the loss costs is 0.1275.
iii) Experience periods are 12 months in length. In each accident year the average accident date is July 1.
iv) The current experience period is weighted 80% and the prior experience period is weighted 20% for rate development.

New rates take effect November 1, CY5 for one-year policies and will be in effect for one year.

Calculate the expected loss cost for these new rates.

(A) 2124

(B) 2217

(C) 2264

(D) 2381

(E) 2413

47.6. [FAM-S Sample Question #95] You use the following information to calculate projected loss costs:

i) Based on historical experience, the slope of the straight line fitted to the natural log of the loss cost is 0.182.
ii) The loss cost per unit exposure for the two most recent experience periods is:

|  Accident Year | Loss Cost per Unit Exposure  |
| --- | --- |
|  AY3 | 400  |
|  AY4 | 450  |

iii) The current experience period is weighted 90% and the prior experience period is weighted 10%.

New rates for one-year policies take effect May 1, CY5 and are in effect for one year.

Calculate the projected loss cost for these new rates.

(A) 527

(B) 577

(C) 615

(D) 632

(E) 666

47.7. [FAM-S Sample Question #96] An insurance company uses the following information to set new rates:

i) The projected loss cost grows at an annual effective rate of 7% per year.
ii) The table below shows loss cost data for two policy years, with corresponding weights:

|  Policy Year | Loss Cost | Weight  |
| --- | --- | --- |
|  PY3 | 600 | 1 - p  |
|  PY4 | 670 | p  |

iii) New rates will be effective on April 1, CY9. Policies are one-year policies and rates will be in effect for one year.

The projected expected loss cost is 951.

Calculate p.

(A) 0.089

(B) 0.119

(C) 0.567

(D) 0.881

(E) 0.911

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 930 -->

47. RATEMAKING: PRELIMINARY CALCULATIONS

47.8. For an insurance line of business, you are given the following costs and expenses per exposure:

Losses 800

Allocated loss adjustment expenses 10% of loss

Unallocated loss adjustment expenses 5% of loss

Fixed expenses 60

Variable expenses, provision for contingencies and profit 30%

Calculate the gross rate.

47.9. You are to calculate rates effective for the year beginning Jan. 1, 2020 for one-year policies using the loss cost method. You are given the following data:

|  Accident Year | Earned Exposure Units | Earned Premium | Ultimate Losses (Fully Developed)  |
| --- | --- | --- | --- |
|  2017 | 855 | 750,015 | 572,850  |
|  2018 | 886 | 780,120 | 564,825  |

You are also given:

i) Rates are based on a weighted average with weights of 40% on 2017 and 60% on 2018.
ii) Trend is 5%.
iii) The permissible loss ratio is 65%.

Calculate the gross rate.

47.10. You are to calculate rates effective for the two years beginning July. 1, 2020 for one-year policies using the loss cost method. You are given the following data:

|  Accident Year | Earned Exposure Units | Ultimate Number of Claims | Ultimate Losses  |
| --- | --- | --- | --- |
|  2017 | 1015 | 672 | 771,400  |
|  2018 | 1030 | 625 | 813,700  |

You are also given:

i) Rates are based on a weighted average with weights of 30% on 2017 and 70% on 2018.
ii) Trend is 4%.
iii) Fixed expenses per exposure is 50.
iv) The permissible loss ratio is 60%.

Calculate the gross rate.

47.11. Earned premium for one year policies during CY2-CY5 is

|  Calendar Year | Earned Premium  |
| --- | --- |
|  CY2 | 1,200  |
|  CY3 | 1,800  |
|  CY4 | 1,954  |
|  CY5 | 2,184  |

Rate changes over CY1-CY5 were +4.6% on 1/1/CY2, +8.5% on 4/1/CY3, and +3.0% on 10/1/CY4.

Calculate the earned premium at current rates as of 12/31/CY5 for each of the four calendar years CY2 through CY5 using the parallelogram method.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 931 -->

EXERCISES FOR LESSON 47
909

47.12. [FAM-S Sample Question #68] You are given the following earned premiums for three calendar years:

|  Calendar Year | Earned Premium  |
| --- | --- |
|  CY5 | 7,706  |
|  CY6 | 9,200  |
|  CY7 | 10,250  |

All policies have a one-year term and policy issues are uniformly distributed through each year.

The following rate changes have occurred:

|  Date | Rate Change  |
| --- | --- |
|  July 1, CY3 | +7%  |
|  Nov. 15, CY5 | -4%  |
|  October 1, CY6 | +5%  |

Rates are currently at the level set on October 1, CY6.

Calculate the earned premium at the current rate level for CY6.

(A) 9300
(B) 9400
(C) 9500
(D) 9600
(E) 9700

47.13. [FAM-S Sample Question #70] You are given:

i) Policies are written uniformly throughout the year.
ii) Policies have a term of 6 months.
iii) The following rate changes have occurred:

|  Date | Amount  |
| --- | --- |
|  October 1, CY1 | +7%  |
|  July 1, CY2 | +10%  |
|  September 1, CY3 | -6%  |

Calculate the factor needed to adjust CY2 earned premiums to December 31, CY3 level.

(A) 0.97
(B) 0.98
(C) 0.99
(D) 1.00
(E) 1.01

47.14. For CY3, earned premiums were 3000. All policies are for six months, and are sold uniformly throughout the year. Rate changes from CY2 through CY4 were:

|  Date | Rate Change  |
| --- | --- |
|  May 1, CY3 | +6%  |
|  May 1, CY4 | +3%  |

Calculate earned premiums at current rates for CY3 as of December 31, CY4.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 932 -->

47. RATEMAKING: PRELIMINARY CALCULATIONS

47.15. [FAM-S Sample Question #98] An insurance company sells one-year policies that have uniformly distributed effective dates.

The following rate changes have occurred:

|  Date | Rate Change  |
| --- | --- |
|  June 1, CY1 | +10%  |
|  August 1, CY2 | r  |

Rates are currently at the level set on August 1, CY2.

The earned premium at current rates for CY2 is 1.03 times the CY2 earned premium.

Calculate  $r$ .

(A)  $1.7\%$

(B)  $2.4\%$

(C)  $3.3\%$

(D)  $5.3\%$

(E)  $7.5\%$

47.16. [FAM-S Sample Question #99] Company XYZ sells dental insurance policies. You are given:

i) All policies have a one-year term.
ii) Policy effective dates are uniformly distributed.
iii) The earned premium for Calendar Year 3 is 600.

The following rate changes have occurred:

|  Date | Rate change  |
| --- | --- |
|  September 1, CY1 | 3.0%  |
|  May 15, CY3 | 2.0%  |
|  August 1, CY4 | 5.0%  |

Rates are currently at the level set on August 1, CY4.

Calculate the earned premium at current rates for CY3.

(A) 610

(B) 617

(C) 632

(D) 640

(E) 659

# Solutions

47.1. The entire loss of 45,000 is for policy year 2 and for accident year 2.

By calendar year, incurred losses are 32,000 in CY3, 5,000 + 55,000 - 32,000 = 28,000 in CY4, and 40,000 - 55,000 = -15,000 in CY5.

47.2. The average accident date for 2021 accidents is July 1, 2021 and the average accident date for policies sold in the 9/1/2025-8/31/2026 period is Sept. 1, 2026. Therefore  $5 \frac{1}{6}$  years years of trend should be used.
47.3. The average accident date for the data is July 1, 2022. The average accident date for the policies sold during the two-year period is 3 months after the midpoint of the two-year period, or Oct. 1, 2026. The number of years of trend is  $4 \frac{1}{4}$  years.
47.4. The loss cost per exposure is  $675,300 / 2123 = 318.09$  for AY1,  $722,040 / 2241 = 322.20$  for AY2, and so on. The number of years of trend for AY1 is from  $7 / 1 / \mathrm{CY1}$  to  $2 / 1 / \mathrm{CY8}$ , or  $6\frac{7}{12}$  years, and  $5\frac{7}{12}$  years for AY2, etc. Thus loss cost for AY1 is  $318.09(1.035^{6}\frac{7}{12}) = 398.94$ . The following table summarizes the calculations for the 4 accident years:

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 933 -->

EXERCISE SOLUTIONS FOR LESSON 47

|  Accident Year | Exposure Units | Ultimate Losses | Loss Per Exposure | Trend Factor | Trended Loss  |
| --- | --- | --- | --- | --- | --- |
|  AY1 | 2,123 | 675,300 | 318.09 | 1.254173 | 398.94  |
|  AY2 | 2,241 | 722,040 | 322.20 | 1.211761 | 390.42  |
|  AY3 | 2,525 | 851,875 | 337.38 | 1.170784 | 394.99  |
|  AY4 | 2,784 | 982,800 | 353.02 | 1.131192 | 399.33  |

The trended loss cost is  $0.1(398.94) + 0.2(390.42) + 0.3(394.99) + 0.4(399.33) = \boxed{396.21}$ .

47.5. Let  $L$  be loss cost. We are given

$$
\ln L = \alpha + 0. 1 2 7 5 t
$$

or

$$
L = e ^ {\alpha} e ^ {0. 1 2 7 5 t}
$$

so the trend factor is  $e^{0.1275}$ . The average accident for AY3 is on 7/1/AY3 and the average accident on policies at the new rates is on 11/1/CY6, so there are  $3\frac{1}{3}$  years of trend for those losses. Similarly there are  $2\frac{1}{3}$  years of trend on AY4 losses. Thus the expected loss cost at new rates is

$$
0. 2 \left(1 5 5 0 e ^ {0. 1 2 7 5 \left(3 \frac {1}{3}\right)}\right) + 0. 8 \left(1 8 0 0 e ^ {0. 1 2 7 5 \left(2 \frac {1}{3}\right)}\right) = \boxed {2 4 1 3. 1 2} \tag {E}
$$

47.6. We project AY3 from 7/1/CY3 to 5/1/CY6, or  $2\frac{5}{6}$  years. Similarly, AY4 is projected  $1\frac{5}{6}$  years. So projected loss cost is

$$
0. 9 (4 5 0) \left(e ^ {0. 1 8 2 \left(1 \frac {5}{6}\right)}\right) + 0. 1 (4 0 0) e ^ {0. 1 8 2 \left(2 \frac {5}{6}\right)} = \boxed {6 3 2. 4 0} \tag {D}
$$

47.7. For policy years, the average loss occurs 1 year after the beginning of the year, since the average policy is issued in the middle of the year and the average loss occurs 6 months after the policy is issued. So for PY3 policies, we project from  $1/1/CY4$  to  $4/1/CY10$ , or 6.25 years, and for PY4 policies we project for 5.25 years. So

$$
(1 - p) (6 0 0) \left(1. 0 7 ^ {6. 2 5}\right) + 6 7 0 p \left(1. 0 7 ^ {5. 2 5}\right) = 9 5 1
$$

We solve this for  $p$ .

$$
3 9. 9 4 1 3 6 p + 9 1 5. 7 9 8 3 6 = 9 5 1
$$

$$
p = \frac {9 5 1 - 9 1 5 . 7 9 8 3 6}{3 9 . 9 4 1 3 6} = \boxed {0. 8 8 1 3 3} \quad (\mathrm {D})
$$

47.8. Losses plus loss adjustment expenses (LAE) are  $800(1.15) = 920$ . Adding fixed expenses and then dividing by the ratio for other expenses and provisions:

$$
\frac {9 2 0 + 6 0}{0 . 7} = \boxed {1 4 0 0}
$$

47.9. Earned premium is not needed.

Loss cost is ultimate losses divided by exposure units, or  $572,850 / 855 = 670$  for AY2017 and  $564,825 / 886 = 637.5$  for AY2018. Years of trend for AY2017 is from July 1, 2017 to Jan. 1, 2021 or 3.5 years, and for AY2018 it is 2.5 years. So projected losses are

$$
0. 4 (6 7 0) \left(1. 0 5 ^ {3. 5}\right) + 0. 6 (6 3 7. 5) \left(1. 0 5 ^ {2. 5}\right) = 7 5 0. 0 3
$$

The gross premium rate is  $750.03 / 0.65 = \boxed{1153.89}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 934 -->

47. RATEMAKING: PRELIMINARY CALCULATIONS

47.10. Number of claims is not needed.

Loss cost is ultimate losses divided by exposure units, or  $\frac{771,400}{1,015} = 760$  for AY2017 and  $\frac{813,700}{1,030} = 790$  for AY2018. Years of trend for AY2017 begin at 7/1/2017 and go to the midpoint of the two year period beginning 7/1/2020 plus the midpoint of the one year period of those policies, or to 1/1/2022, for a total of 4.5 years. Years of trend for AY2018 are 3.5 years. The projected loss cost is

$$
0. 3 (7 6 0) \left(1. 0 4 ^ {4. 5}\right) + 0. 7 (7 9 0) \left(1. 0 4 ^ {3. 5}\right) = 9 0 6. 3 8
$$

We add 50 of fixed costs to this. The gross rate is

$$
\frac {9 0 6 . 3 8 + 5 0}{0 . 6} = \boxed {1 5 9 3. 9 6}
$$

47.11. The rate is originally  $P$  and then becomes  $1.046P$  on  $1/1/CY2$ ,  $(1.046P)(1.085) = 1.13491P$  on  $4/1/CY3$ , and  $(1.13491P)(1.03) = 1.168957P$  on  $10/1/CY4$ . The parallelogram diagram is:

![img-3.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p934-i0-img-3.jpeg)

In CY2, the average premium is  $0.5(1 + 1.046)P = 1.023P$ .

In CY3, the higher premium is effective in the triangle with area  $\left(\frac{1}{2}\right)\left(\frac{3}{4}\right)\left(\frac{1}{4}\right) = \frac{9}{32}$ . The average premium for CY3 is  $\left((23(1.046) + 9(1.13491)) / 32\right)P = 1.071006P$ .

In CY4, the  $1/1/CY2$  rate is effective in the upper left triangle with area  $\left(\frac{1}{2}\right)\left(\frac{1}{4}\right)\left(\frac{1}{4}\right) = \frac{1}{32}$  and the  $10/1/CY4$  rate is effective in the lower right triangle with area  $\left(\frac{1}{2}\right)\left(\frac{1}{4}\right)\left(\frac{1}{4}\right) = \frac{1}{32}$ . The average premium for CY4 is

$$
\left(\frac {1 . 0 4 6 + 3 0 (1 . 1 3 4 9 1) + 1 . 1 6 8 9 5 7}{3 2}\right) P = 1. 1 3 3 1 9 6 P
$$

In CY5 the  $4/1/CY3$  rate is effective in a triangle with area  $\left(\frac{1}{2}\right)\left(\frac{3}{4}\right)\left(\frac{3}{4}\right) = \frac{9}{32}$ . The average premium for CY5 is

$$
\left(\frac {9 (1 . 1 3 4 9 1) + 2 3 (1 . 1 6 8 9 5 7)}{3 2}\right) P = 1. 1 5 9 3 8 1 P
$$

So the on-level factors are

|  Calendar Year | Earned Premium | On-Level Factor | Earned Premium at Current Rates  |
| --- | --- | --- | --- |
|  CY2 | 1200 | 1.168957/1.023 = 1.142676 | 1371.21  |
|  CY3 | 1800 | 1.168957/1.071006 = 1.091457 | 1964.62  |
|  CY4 | 1954 | 1.168957/1.133196 = 1.031558 | 2015.66  |
|  CY5 | 2184 | 1.168957/1.159381 = 1.008259 | 2202.04  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 935 -->

EXERCISE SOLUTIONS FOR LESSON 47
913

47.12. We can ignore CY3's rate change altogether since it affects all earned premium in all years, and start with $P$ at the beginning of CY5. If you did not ignore CY3's rate change, you'd simply end up with premium multipliers that are 1.07 times the ones shown in this solution, and then when you brought each year's premium up to CY6 levels the 1.07s in numerator and denominator would cancel.

Using $P$ for the initial premium in CY5, rates become $0.96P$ on Nov. 15, CY5 and $0.96(1.05)P = 1.008P$ on Oct. 1, CY6. The diagram is:

![img-4.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p935-i0-img-4.jpeg)

In CY6, the first rate is effective for $\left(\frac{1}{2}\right)\left(\frac{7}{8}\right)^2 = \frac{49}{128}$ of the year and the third rate is effective $\left(\frac{1}{2}\right)\left(\frac{1}{4}\right)^2 = \frac{4}{128}$ of the year, with the second rate effective $1 - \left(\frac{49}{128}\right) - \left(\frac{4}{128}\right) = \frac{73}{128}$ of the year. The average rate earned in CY6 is

$$
\frac{49}{128}(1) + \frac{75}{128}(0.96) + \frac{4}{128}(1.008) = 0.976813
$$

Dividing this into the current rate 1.008, we get $9,200(1.008)/0.976813 = 9494$ (C)

47.13. The rate changes lead to premiums of $1.07P$ starting $10/1/CY1$, $1.07(1.1)P = 1.177P$ starting $7/1/CY2$, and $1.177(0.94)P = 1.10638P$ starting $9/1/CY3$. See the following diagram:

![img-5.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p935-i1-img-5.jpeg)

For CY2, the $P$ rate is effective in the upper left triangle with area $\left(\frac{1}{2}\right)\left(\frac{1}{4}\right)\left(\frac{1}{2}\right) = \frac{1}{16}$ of a square unit. The $1.177P$ rate is effective in the lower right triangle with area $\left(\frac{1}{2}\right)\left(\frac{1}{2}\right) = \frac{1}{4}$ of a unit. That leaves $1 - \frac{1}{16} - \frac{1}{4}$ units, or $\frac{11}{16}$ units for $1.07P$. The average premium in CY2 was $P$ times

$$
\left(\frac{1}{16}\right)(1) + \left(\frac{11}{16}\right)(1.07) + \left(\frac{4}{16}\right)(1.177) = 1.092375
$$

To bring these rates up to current level, divide 1.092375 into 1.10638: $1.10638/1.092375 = 1.0128$. (E)

47.14. The premium is initially $P$, then $1.06P$ starting $5/1/CY3$, then $(1.06)(1.03)P = 1.0918P$ starting $5/1/CY4$. With six-month policies, the parallelograms have lines that start at $(x, 0)$ and end at $(x + 0.5, 1)$. Here is the diagram:

![img-6.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p935-i2-img-6.jpeg)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 936 -->

47. RATEMAKING: PRELIMINARY CALCULATIONS

The trapezoid containing  $P$  has area  $0.5(1/3 + 5/6) = 7/12$ . The average premium for CY3 is  $(7/12) + (5/12)(1.06) = 1.025$ . The on-level factor is  $1.0918 / 1.025 = 1.065171$ . Earned premium for CY3 at current rates is  $3000(1.065171) = 3195.51$ .

47.15.

![img-7.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p936-i0-img-7.jpeg)

Based on the parallelogram method,  $0.5(5/12)^2 = 25/288$  of CY2 premiums is paid at initial rates and  $25/288$  of CY2 premiums is paid at post-August 1, CY2 rates. The remaining  $238/288$  of CY2 premiums are paid at June 1, CY1 rates.

Current rates are  $1.1(1 + r)$  times initial rates. The equation we need to solve is

$$
1. 1 (1 + r) = 1. 0 3 \left(\frac {2 5}{2 8 8} (1) + \frac {2 3 8}{2 8 8} (1. 1) + \frac {2 5}{2 8 8} (1. 1) (1 + r)\right)
$$

Let's solve it!

$$
1. 0 3 \left(\frac {2 5 + 2 3 8 (1 . 1)}{2 8 8}\right) = \left(1. 1 - \left(\frac {2 5}{2 8 8}\right) (1. 1) (1. 0 3)\right) (1 + r)
$$

$$
1. 0 2 5 7 0 8 3 = 1. 0 0 1 6 4 9 (1 + r)
$$

$$
1 + r = 1. 0 2 4 0 1 9
$$

$$
r = \boxed {2.40 \%} \quad (\mathbf{B})
$$

47.16. We can ignore pre-September 1, CY1 rates, since all policies under consideration are post-September 1, CY1. So current rates are  $(1.02)(1.05)P = 1.071P$ , where  $P$  is the September 1, CY1 rate.

![img-8.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p936-i1-img-8.jpeg)

Based on the parallelogram method, the triangle with base May 15, CY3 to Dec. 31, CY3 pays  $1.02P$ , and that is  $(1/2)(5/8)^2 = 25/128$  of the CY3 square. The other  $103/128$  of the square pays  $P$ . So average rates for CY3 are

$$
\frac {2 5}{1 2 8} (1. 0 2) + \frac {1 0 3}{1 2 8} = 1. 0 0 3 9 0 6 2 5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 937 -->

QUIZ SOLUTIONS FOR LESSON 47
915

Earned premium for CY3 at current rates is $600(1.071 / 1.00390625) = 640.10$. (D)

## Quiz Solutions

47-1. AY2 data is centered at $7/1/AY2$. The average accident date for the new rates is $5/1/CY5 + 1$ year + 3 months, or $8/1/CY6$. That is 4 years 1 month after the accident data date. So we multiply AY2 losses by $1.05^{4.0833} = 1.22046$.

47-2.

![img-9.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p937-i0-img-9.jpeg)

The area of the lower triangle of CY4 is $\left(\frac{1}{2}\right)\left(\frac{2}{3}\right)\left(\frac{2}{3}\right) = \frac{2}{9}$. Average rate in CY4 is

$$
\frac{7}{9}(P) + \frac{2}{9}(1.08P) = 1.017778P
$$

The on-level factor is $1.08 / 1.017778 = 1.061135$.

![img-10.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p937-i1-img-10.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 938 -->

^{}[]



<!-- page 939 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION:

Night Crawler, member of the X-Men, has what kind of powers?

Answer: He can teleport

![img-11.jpeg](_assets/Lesson 47 - Ratemaking - Preliminary Calculations/p939-i0-img-11.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 940 -->

^{}[]
