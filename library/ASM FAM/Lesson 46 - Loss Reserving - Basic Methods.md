<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 46 Loss Reserving: Basic Methods -->



<!-- page 903 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 46

# Loss Reserving: Basic Methods

Reading: Introduction to Ratemaking and Loss Reserving for Property and Casualty Insurance 3.1–3.6.4

## 46.1 Case reserves and IBNR reserves

Claims on first-party coverages tend to be paid out in a fairly short time. Liability claims, however, can take a long time to settle. The largest claims can take as much as 10 years to settle. Losses may not even be reported that rapidly. The insurer must hold a reserve for losses that have occurred and that have not been fully paid.

A company’s incurred claim expense during a year is the amount the company has paid on the claim plus the change in reserve over the period. For example, consider a loss with the following history:

- Reported 11/1/2021
- Reserve on 12/31/2021: 15,000
- Payment of 4,000 made on 4/15/2022
- Reserve on 12/31/2022: 35,000
- Payment of 10,000 made on 6/12/2023
- Reserve on 12/31/2023: 30,000
- Payment of 30,000 made on 10/5/2024 and the claim is closed

Then the company’s expense for this loss in 2021 is the reserve set up at the end of the year, 15,000. The expense in 2022 is the 4,000 payment plus the increase in reserve, or $4,000 + 35,000 - 15,000 = 24,000$. The expense in 2023 is the 10,000 payment plus the increase in reserve, or $10,000 + 30,000 - 35,000 = 5,000$. The expense in 2024 is the payment of 30,000 minus the release of the 30,000 reserve, or 0.

The claim adjuster estimates the future payments on a claim and sets up a reserve for the claim. Those reserves are called **case reserves**. However, additional reserves are needed for:

1. Provision for future adjustments to known claims
2. Provision for claim files that are closed but may reopen
3. Provision for incurred but not reported claims (pure IBNR)
4. Provision for reported but not recorded claims (RBNR)

These additional reserves are called **gross IBNR reserves** or **bulk reserves**. We’ll call them IBNR reserves and use the qualifier “pure” if we are referring to the third provision of the list. As the “bulk” name indicates, these reserves cannot be developed on a claim-by-claim basis (after all, some of the claims are not even known) but are developed on a bulk basis, by analyzing development trends for blocks of business.

An old non-actuarial method for calculating IBNR reserves is **case reserves plus**. The IBNR reserve is set as a percentage of the case reserve in some judgmental fashion. This method is subject to manipulation, with percentages raised or lowered as needed to smooth a company’s earnings. It is therefore rarely used.

Before we go discuss other methods for calculating the IBNR reserve, let’s define a couple of terms.



<!-- page 904 -->

46. LOSS RESERVING: BASIC METHODS

Written premium and earned premium Written premium is the amount of premium on a policy sold during a period of time. If a one-year policy with annual premium 900 is issued on 6/1/2023, then the written premium on that policy during 2023 is 900. However, the company provides coverage on that policy through 5/31/2024, so the company has not earned the entire premium in 2023. Only 7/12 of the premium is earned in 2023, while the remaining 5/12 of the premium is earned over the 5 months in 2024 that the policy is in force. Earned premium is  $900(7 / 12) = 525$  in 2023 and  $900(5 / 12) = 375$  in 2024. Earned premium for a calendar period is the written premium for a policy currently in force regardless of when the premium was paid, times the portion of the policy's duration that is within the calendar period (year, month, etc.) being considered.

EXAMPLE 46A An insurance company sells one-year policies from July 1, 2023 through December 31, 2023. Sales are uniformly distributed over the 6 month period. Written premium is 300,000.

Calculate earned premium on these policies for 2023.

SOLUTION: On average, the policies are in force for 3 months in 2023, so earned premium is  $0.25(300,000) = \boxed{75,000}$ . The remainder of the written premium is earned in 2024.

![img-0.jpeg](_assets/Lesson 46 - Loss Reserving - Basic Methods/p904-i0-img-0.jpeg)

# Quiz 46-1

A six-month policy is sold on 11/15/2024. The written premium is 600.

Calculate earned premium in 2025 on this policy.

CY and AY We will be using the abbreviation CY for calendar year. Calendar year accounting refers to when a transaction occurs or is incurred. For example, calendar year earned premium would be calculated as described before Example 46A. Losses paid or incurred (through an increase in reserve) in a year would be associated with that calendar year, regardless of when the underlying accident occurred.

Later on, we will be using the abbreviation AY for accident year. Accident years pertain only to costs related to accidents. For an accident that occurs between January 1 and December 31 of a year, payments and reserve increases are associated with that accident year, regardless of when the payments made or the increases in reserve occur.

Both of these abbreviations (CY and AY) will be used on exams.

Loss ratio The loss ratio is the ratio of losses to earned premiums. This concept is used in at least three ways:

1. The permissible loss ratio is the loss ratio that is used for pricing. It is the complement of the ratio of expenses and provisions for contingencies and profit. The premium rate is computed so that expected future losses are equal to the premium rate times the permissible loss ratio.
2. The expected loss ratio is the expected losses divided by the premium. While this may be the same as the permissible loss ratio, it may be different if the premium rate was not based on the permissible loss ratio for whatever reason (marketing considerations, regulatory constraints).
3. The experience loss ratio is the actual loss ratio experienced on the block of business. Typically, it is calculated as losses for accident year  $x$  divided by earned premiums for calendar year  $x$ .
For loss reserving, we will be using the expected loss ratio. The other two loss ratios will be used for ratemaking.

# 46.2 Three methods for calculating IBNR reserves

To help you understand what the three methods we will discuss for calculating IBNR reserves do, I'd like to discuss an unrelated calculation I used to do as a life insurance actuary. I worked on financial projection, which included projecting mortality experience. Thus I might project 40 million of death claims for the next year, 10 million per

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 905 -->

46.2. THREE METHODS FOR CALCULATING IBNR RESERVES
883

quarter. After the first quarter of the year, after actual results came in, I then was expected to update my projection. Suppose in the first quarter, the company incurred 11 million of death claims. Assuming that there was no other reason to update my mortality projection, what should my new forecast be? Well, there are three alternatives:

1. Continue to project 40 million in death claims for the full year. In other words, project 29 million for the remainder of the year. This is in fact what the CFO wanted me to do. But being an actuary, my rejoinder was "Do you think that worse-than-expected mortality experience in the first quarter implies better-than expected mortality experience for the rest of the year?"²
2. Keep my projection of 30 million in death claims for the rest of the year, so that total death claims for the year will be 41 million. As an actuary, who believes that death claims in each quarter are independent random variables, I found this method appealing.
3. Update my projection to 11 million per quarter, or 33 million in death claims for the rest of the year, 44 million total. This method would be appealing if I felt that my projection was weak and that actual experience was fully credible and the best guide for the future.³

The three methods we're about to study for IBNR reserving correspond to these three alternatives. The first alternative corresponds to the loss ratio method. The second alternative corresponds to the Bornhuetter-Ferguson method. And the third alternative corresponds to the chain ladder method.

## 46.2.1 Expected loss ratio method

Under the expected loss ratio method for calculating reserves, the reserve is equal to the expected loss ratio times earned premium minus the amount paid to date. The loss ratio may be the one originally assumed in pricing or may be judgmentally modified. In other words, you assume that at the end of the day (or actually, the end of many years) losses will be some amount that is projected based on some reasonable loss ratio, and if you paid more than expected so far, you'll pay less than expected in the future.

EXAMPLE 46B * In 2019, earned premiums were 5 million. For accidents occurring in 2019, 1 million was paid in 2019 and 0.8 million was paid in 2020. Case reserves on this block of business were 0.9 million on 12/31/2020. The expected loss ratio for this block of business is 60%.

For this block of business calculate

(a) Total reserves as of 12/31/2020
(b) IBNR reserves as of 12/31/2020

SOLUTION: Expected losses are 5,000,000(0.6) = 3,000,000. Subtracting the 1,800,000 that was paid, the total reserve is 1,200,000. The IBNR reserve is 1,200,000 - 900,000 = 300,000.

The loss ratio method is crude. If past cumulative payments are higher than expected, it isn't reasonable to assume that future payments will therefore be lower than expected. However, sometimes it is the only method available. For example, on a new line of business with no claims experience, it would be the only method to use.

## 46.2.2 The chain-ladder or loss development triangle method

The chain-ladder method ignores the loss ratio, and projects future payments purely off past payments.

For a claim with a long time to settlement, the cumulative amount paid usually grows from year to year. This growth is called loss development. The ratio of cumulative amount paid through year $x$ to cumulative amount paid through year $x - 1$ is called an age-to-age development factor, where the age of a claim is the amount of time since the loss occurred; the age is 0 in the year it occurred, 1 in the next year, and so on. This is the convention of the Brown/Lennox textbook, but other textbooks express the age in months and call the age "12 months" at the end

²The CFO was an accountant. Accountants believe in offsetting errors—if an error is made in one direction, as I did here by under-forecasting mortality, there will be an offsetting error in the rest of the year.
³Incidentally, at the end of the year, the CFO turned out to be right—we had about 40 million in claims for the year.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 906 -->

46. LOSS RESERVING: BASIC METHODS

of one year, "24 months" at the end of two years, and so on. (See exercise 46.15, a sample question from the SOA, which follows this convention.) An age-to-ultimate development factor is the ratio of the ultimate payment to the cumulative payment at an age.

In the chain-ladder method, the actuary estimates the age-to-age development factors based on history, and uses these to develop immature claims to their ultimate cost.

Let's do an example. Suppose you are given the following triangle, showing cumulative payments for each accident year through various development years:

Table 46.1: Cumulative Payment Loss Triangle

|  Cumulative Payments  |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Accident Year | Development Years  |   |   |   |   |
|   |  0 | 1 | 2 | 3 | 4  |
|  AY1 | 1000 | 1200 | 1300 | 1400 | 1435  |
|  AY2 | 1040 | 1280 | 1400 | 1540 |   |
|  AY3 | 1100 | 1400 | 1470 |  |   |
|  AY4 | 1200 | 1500 |  |  |   |
|  AY5 | 1250 |  |  |  |   |

Assume that losses are mature at the end of development year 4; cumulative payments at that time represent the total loss. It is now  $12/31/CY5$ , and we wish to calculate the reserve. We calculate development factors by dividing cumulative payments in year  $t$  by cumulative payments in year  $t - 1$ . For example, for AY1, the ratio of development year 1 to development year 0 is  $1200/1000 = 1.2$ ; the ratio of development year 2 to development year 1 is  $1300/1200 = 1.083$ . We obtain the following table of development factors:

|  Loss Development Factors Based on Cumulative Payments  |   |   |   |   |
| --- | --- | --- | --- | --- |
|  Accident Year | Development Years  |   |   |   |
|   |  1/0 | 2/1 | 3/2 | 4/3  |
|  AY1 | 1.200 | 1.083 | 1.077 | 1.025  |
|  AY2 | 1.231 | 1.094 | 1.100 |   |
|  AY3 | 1.273 | 1.050 |  |   |
|  AY4 | 1.250 |  |  |   |

We average these factors. We can simply take the arithmetic average of the factors. For example, for  $1/0$ , the arithmetic average is

$$
\frac {1 . 2 0 0 + 1 . 2 3 1 + 1 . 2 7 3 + 1 . 2 5 0}{4} = 1. 2 3 8
$$

We obtain the following table of average factors. These factors, regardless of how they are calculated, are called link ratios.

|  Link Ratios (Arithmetic Average)  |   |   |   |
| --- | --- | --- | --- |
|  Development Years  |   |   |   |
|  1/0 | 2/1 | 3/2 | 4/3  |
|  1.238 | 1.076 | 1.088 | 1.025  |

This method is called the arithmetic average method. It may also be called the average method or the average factor method.

An alternative method is to divide the sum of cumulative payments to year  $t$  by the sum of corresponding cumulative payments to year  $t - 1$ . For example, for the  $1/0$  ratio,

$$
\frac {1 2 0 0 + 1 2 8 0 + 1 4 0 0 + 1 5 0 0}{1 0 0 0 + 1 0 4 0 + 1 1 0 0 + 1 2 0 0} = 1. 2 4 0
$$

We obtain the following table of link ratios:

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 907 -->

46.2. THREE METHODS FOR CALCULATING IBNR RESERVES
885

|  Link Ratios (Volume-Weighted Average)  |   |   |   |
| --- | --- | --- | --- |
|  Development Years  |   |   |   |
|  1/0 | 2/1 | 3/2 | 4/3  |
|  1.240 | 1.075 | 1.089 | 1.025  |

This method is called the **volume-weighted average** method. It may also be called the **mean** method or the **mean factor** method. Since volume usually increases by accident year, it has the effect of giving more weight to recent data.

To use more recent data, we may average only recent years. For example, a 2-year arithmetic average method would average the 2 most recent years to compute the link ratios. For $1/0$, the link ratio would be $(1.273 + 1.25)/2 = 1.261$ and for $2/1$, the link ratio would be $(1.094 + 1.05)/2 = 1.072$.

Once we have calculated link ratios, we project the bottom half of the payment triangle using these link ratios. For example, suppose we are using the arithmetic average method. For AY4, we would project cumulative payments as $1500(1.076) = 1614$, $1614(1.088) = 1756$, $1756(1.025) = 1800$. After similar computations for the other accident years, the filled in triangle looks like this:

Table 46.2: Projected Cumulative Payments

|  Cumulative Payments  |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Accident Year | Development Years  |   |   |   |   |
|   |  0 | 1 | 2 | 3 | 4  |
|  AY1 | 1000 | 1200 | 1300 | 1400 | 1435  |
|  AY2 | 1040 | 1280 | 1400 | 1540 | 1579  |
|  AY3 | 1100 | 1400 | 1470 | 1600 | 1640  |
|  AY4 | 1200 | 1500 | 1614 | 1756 | 1800  |
|  AY5 | 1250 | 1548 | 1665 | 1812 | 1857  |

The total reserve is the excess of the final column over the cumulative payments to date, or

$$
(1435 + 1579 + 1640 + 1800 + 1857) - (1435 + 1540 + 1470 + 1500 + 1250) = 1116
$$

The IBNR reserve is 1116 minus the case reserves.

This method may also be used with an incurred losses triangle. **Incurred losses** include case reserves. We would expect link ratios to be lower, possibly even below 1, since case reserves increase the earlier numbers. After performing the calculation, the difference between the developed ultimate numbers and the incurred-to-date numbers is the IBNR reserve.

![img-1.jpeg](_assets/Lesson 46 - Loss Reserving - Basic Methods/p907-i0-img-1.jpeg)

Quiz 46-2 You have developed the following link ratios based on cumulative payments.

|  Link Ratios  |   |   |   |
| --- | --- | --- | --- |
|  Development Years  |   |   |   |
|  1/0 | 2/1 | 3/2 | 4/3  |
|  1.500 | 1.215 | 1.180 | 1.050  |

Losses are mature at the end of development year 4..

It is now 12/31/CY5. Earned premium in AY3 is 1,000,000. For losses in AY3, paid-to-date is 600,000.

Let $R$ be the reserve calculated using the chain-ladder method. Let $R_{LR}$ be the reserve calculated using the expected loss ratio method.

Calculate the expected loss ratio that results in $R = R_{LR}$.

The chain ladder method is not stable. Large payments or large case reserves in a year usually generate even higher reserves, since paid-to-date or incurred-to-date is usually multiplied by factors greater than 1. In some sense it is the opposite of the loss ratio method, which lowers future projected payments in response to higher earlier payments.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 908 -->

46. LOSS RESERVING: BASIC METHODS

## 46.2.3 The Bornhuetter-Ferguson method

The Bornhuetter-Ferguson method is a compromise between the loss ratio method and the chain ladder method. The idea of the method is: suppose based on the link ratios the development factor to ultimate levels is $f_{ult}$. Then $1 / f_{ult}$ of the ultimate loss has been paid (or incurred) so far and $1 - 1 / f_{ult}$ of the ultimate loss remains to be paid (or incurred). To calculate the amount remaining to be paid (or incurred), assume future payments or incurred losses are in accordance with the expected loss ratio. In other words,

$$
\text{Reserve} = \text{Earned Premium} \times \text{Expected Loss Ratio} \times \left(1 - \frac{1}{f_{ult}}\right) \tag{46.1}
$$

where $f_{ult} = \prod_j f_j$, and $f_j$ are link ratios from year $j - 1$ to year $j$. The product begins one year after the current year.

With this method higher past payments do not reduce future payments, as would occur with the loss ratio method. Nor do they raise future payments, as would occur with the chain ladder method. (However, if future link ratios are increased, that will lower the proportion paid so far and thus will still increase the reserve.)

As with the chain-ladder method, this method may be used on cumulative payment triangles to generate the total reserve or on incurred loss triangles to generate the IBNR reserve.

Let's redo the calculation of the reserve from Table 46.1 with arithmetic average factors. We need an assumption for earned premium and loss ratios. Let's assume earned premium was:

|  Calendar year | CY1 | CY2 | CY3 | CY4 | CY5  |
| --- | --- | --- | --- | --- | --- |
|  Earned premium | 2100 | 2400 | 2700 | 3000 | 3300  |

and the expected loss ratio is 0.60.

For convenience, we'll repeat the link ratio table.

|  Link Ratios (Arithmetic Average)  |   |   |   |
| --- | --- | --- | --- |
|  Development Years  |   |   |   |
|  1/0 | 2/1 | 3/2 | 4/3  |
|  1.238 | 1.076 | 1.088 | 1.025  |

The ultimate link factors $f_{ult}$ are $f_4 = 1.025$ for 4/3, (1.025)(1.088) = 1.116 for 4/2, (1.116)(1.076) = 1.200 for 4/1, and (1.200)(1.238) = 1.486 for 4/0. So the total reserve is

$$
0.6(2400)\left(1 - \frac{1}{1.025}\right) + 0.6(2700)\left(1 - \frac{1}{1.116}\right) + 0.6(3000)\left(1 - \frac{1}{1.200}\right) + 0.6(3300)\left(1 - \frac{1}{1.486}\right) = 1150.98
$$

For comparison, the loss ratio method, would generate

$$
0.6(2400 + 2700 + 3000 + 3300) - (1540 + 1470 + 1500 + 1250) = 1080
$$

No reserve is generated for AY1, since it is mature.

For any accident year, let $f_{ult}$ be the ultimate development factor. Let

$R_{LR}$ be the expected loss ratio method reserve

$R_{CL}$ be the chain ladder method reserve

$R_{BF}$ be the Bornhuetter-Ferguson reserve

Then

$$
R_{BF} = \left(1 - \frac{1}{f_{ult}}\right) R_{LR} + \frac{1}{f_{ult}} R_{CL} \tag{46.2}
$$

This formula follows from the fact that for every current unit, the ultimate losses will be $f_{ult}$, so $1 / f_{ult}$ of the losses have already occurred and the remaining $1 - 1 / f_{ult}$ of losses will occur in the future. The Bornhuetter-Ferguson method assumes that future payments will be in accordance with the loss ratio method, and that is the first term, while past payments are whatever they were, and that is the second term since $R_{CL}$ multiplies past payments by $f_{ult}$. The textbook proves this algebraically. The formula shows that for each accident year the Bornhuetter-Ferguson reserve is a weighted average of the loss ratio and chain ladder reserves and states the weights.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 909 -->

EXERCISES FOR LESSON 46
887

# Exercises

46.1. A one-year policy is sold on 9/1/CY1. The policyholder pays premiums on an installment basis: 800 on 9/1/CY1 and 400 on 3/1/CY2.

Calculate earned premiums for CY1.

46.2. A company sells one-year auto insurance policies. The amount of written premium in months of 2024 is

|  January | 5,000 | July | 8,500  |
| --- | --- | --- | --- |
|  February | 6,500 | August | 8,500  |
|  March | 7,000 | September | 7,000  |
|  April | 7,000 | October | 7,500  |
|  May | 8,000 | November | 6,000  |
|  June | 10,000 | December | 6,500  |

For December 2023, written premium is 6,000.

Assume that all policies are sold in the middle of the month.

Calculate earned premium for December 2024.

46.3. On September 1, 2024, a company introduces a 1-year policy. Written premium for this policy in 2024 is 240,000. Written premium is uniformly distributed over the last 4 months of 2024.

Calculate earned premium in 2024 for this policy.

46.4. For a block of business, the expected loss ratio is 0.6. All policies are issued for one year, with premiums payable at the beginning of the year. Policies are sold uniformly throughout the year.

You are given the following sales:

|  Year | Sales  |
| --- | --- |
|  2020 | 4000  |
|  2021 | 5000  |
|  2022 | 5500  |
|  2023 | 6000  |

For accident year 2021, cumulative incurred losses are:

|  Cumulative Incurred Losses  |   |   |   |   |
| --- | --- | --- | --- | --- |
|   | Development Year  |   |   |   |
|   |  0 | 1 | 2 | 3  |
|  AY2021 | 1500 | 1800 | 2000 | 2050  |

Calculate the IBNR reserve for accident year 2021 as of 12/31/2024 using the expected loss ratio method.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 910 -->

46. LOSS RESERVING: BASIC METHODS

46.5. [FAM-S Sample Question #93] You are given the following information on losses paid for each of AY1 through AY4:

|   |  |  | Incremental Loss Payments through Development Year  |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|  Accident Year | Earned Premium | Expected Loss Ratio | 0 | 1 | 2 | 3  |
|  AY1 | 35,500 | 0.71 | 10,500 | 7,500 | 4,800 | 1,340  |
|  AY2 | 31,200 | 0.73 | 13,050 | 5,025 | 1,400 |   |
|  AY3 | X | 0.75 | 12,500 | 7,250 |  |   |
|  AY4 | X + 5,000 | 0.75 | 18,400 |  |  |   |

The estimated loss reserve using the expected loss ratio method is 43,412.

Calculate  $X$

(A) 48,964

(B) 49,674

(C) 51,875

(D) 52,174

(E) 54,785

Use the following information for questions 46.6 and 46.7:

You are given the following paid claims triangle:

|  Cumulative Loss Payments  |   |   |   |   |
| --- | --- | --- | --- | --- |
|  Accident Year | Development Years  |   |   |   |
|   |  0 | 1 | 2 | 3  |
|  2020 | 1200 | 2400 | 2700 | 3000  |
|  2021 | 1500 | 2500 | 3000 |   |
|  2022 | 1600 | 2400 |  |   |
|  2023 | 1800 |  |  |   |

There is no development after development year 3.

46.6. Calculate the loss reserve on 12/31/2023 using the chain ladder method with arithmetic average loss development factors.

46.7. Calculate the loss reserve on 12/31/2023 using the chain ladder method with volume-weighted average loss development factors.

Use the following information for questions 46.8 and 46.9:

You are given the following information for the development of cumulative loss payments:

|  Accident Year | Development Years  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3 | 4  |
|  AY1 | 200 | 360 | 500 | 700 | 800  |
|  AY2 | 250 | 400 | 500 | 680 |   |
|  AY3 | 300 | 500 | 700 |  |   |
|  AY4 | 400 | 600 |  |  |   |
|  AY5 | 500 |  |  |  |   |

Losses are mature at the end of development year 4.

46.8. Calculate the loss reserve using the chain ladder method with volume-weighted average loss development factors.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 911 -->

EXERCISES FOR LESSON 46
889

46.8-9. (Repeated for convenience) Use the following information for questions 46.8 and 46.9:

You are given the following information for the development of cumulative loss payments:

|  Accident Year | Development Years  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3 | 4  |
|  AY1 | 200 | 360 | 500 | 700 | 800  |
|  AY2 | 250 | 400 | 500 | 680 |   |
|  AY3 | 300 | 500 | 700 |  |   |
|  AY4 | 400 | 600 |  |  |   |
|  AY5 | 500 |  |  |  |   |

Losses are mature at the end of development year 4.

46.9. Earned premium for CY4 is 1500.

Assuming that future payments on AY4 losses equal the reserve calculated in exercise 46.8, calculate the expected loss ratio for AY4.

46.10. You are given the following information regarding incurred loss development:

|  Accident Year | Development Years  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3 | 4  |
|  AY1 | 600 | 650 | 600 | 650 | 700  |
|  AY2 | 620 | 640 | 680 | 690 |   |
|  AY3 | 650 | 670 | 690 |  |   |
|  AY4 | 700 | 800 |  |  |   |
|  AY5 | 800 |  |  |  |   |

Losses are mature at the end of development year 4.

IBNR reserves are calculated using the chain ladder method with arithmetic average loss development factors.

Calculate IBNR reserves.

46.11. The following table shows link ratios for cumulative payments based on the chain ladder method:

|  Development Years | Link Ratio  |
| --- | --- |
|  1/0 | 1.5  |
|  2/1 | 1.2  |
|  3/2 | 1.1  |
|  4/3 | 1.1  |

Claims mature at the end of development year 4.

The following amounts were paid through 12/31/2024 for recent accident years:

|  Accident Year | Cumulative Payments Through 12/31/2024  |
| --- | --- |
|  2021 | 500  |
|  2022 | 450  |
|  2023 | 425  |
|  2024 | 400  |

Calculate the reserve under the chain ladder method on 12/31/2024.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 912 -->

46. LOSS RESERVING: BASIC METHODS

46.12. The following table shows cumulative payments as of December 31, 2024 for losses by accident year, and the reserve held for each accident year.

|  Accident Year | Paid to Date | Reserve  |
| --- | --- | --- |
|  2020 | 550 | 400  |
|  2021 | 450 | 500  |
|  2022 | 400 | 600  |
|  2023 | 400 | 720  |
|  2024 | 320 | 960  |

Reserves were calculated using the chain ladder method.

Determine the link ratios between development years 1 to 0, 2 to 1, 3 to 2, and 4 to 3.

46.13. You have the following information for cumulative paid losses:

|  Accident Year | Development Years  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3  |
|  AY1 | 400 | 600 | 700 | 800  |
|  AY2 | 350 | 600 | 750 |   |
|  AY3 | 450 | 800 |  |   |
|  AY4 | 500 |  |  |   |

You have the following information for incurred losses:

|  Accident Year | Development Years  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3  |
|  AY1 | 600 | 650 | 725 | 800  |
|  AY2 | 600 | 650 | 775 |   |
|  AY3 | 700 | 900 |  |   |
|  AY4 | 800 |  |  |   |

Losses are mature at the end of development year 3.

Use the chain ladder method with volume-weighted average loss development factors on the paid losses triangle.

Calculate the IBNR reserve.

46.14. You have computed the following link factors between development years:

1/0: 1.48  2/1: 1.23  3/2: 1.11  4/3: 1.05

Losses mature at the end of development year 4.

For AY2 development year 1, losses paid-to-date is 4 million.

Earned premium for CY2 is 10 million and the expected loss ratio is 70%.

Calculate the reserve for AY2 as of 12/31/CY3 using the Bornhuetter-Ferguson method.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 913 -->

EXERCISES FOR LESSON 46
891

46.15. [FAM-S Sample Question #71] You are given the following information:

|   |  |  | Cumulative Loss Payments through Development Month  |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|  Accident Year | Earned Premium | Expected Loss Ratio | 12 | 24 | 36 | 48  |
|  AY5 | 19,000 | 0.90 | 4,850 | 9,700 | 14,100 | 16,200  |
|  AY6 | 20,000 | 0.85 | 5,150 | 10,300 | 14,900 |   |
|  AY7 | 21,000 | 0.91 | 5,400 | 10,800 |  |   |
|  AY8 | 22,000 | 0.88 | 7,200 |  |  |   |

There is no development past 48 months.

Calculate the indicated actuarial reserve using the Bornhuetter-Ferguson method and volume-weighted average loss development factors.

(A) 22,600
(B) 23,400
(C) 24,200
(D) 25,300
(E) 26,200

Use the following information for questions 46.16 and 46.17:

You are given the following information regarding the development of cumulative loss payments:

|  Accident Year | Earned Premium | Cumulative Loss Payments through Development Year  |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|   |   |  0 | 1 | 2 | 3 | 4  |
|  AY1 | 1400 | 200 | 360 | 500 | 700 | 800  |
|  AY2 | 1500 | 250 | 400 | 500 | 680 |   |
|  AY3 | 1600 | 300 | 500 | 700 |  |   |
|  AY4 | 1700 | 400 | 600 |  |  |   |
|  AY5 | 1800 | 500 |  |  |  |   |

Losses are mature at the end of development year 4.

The expected loss ratio is 60%.

46.16. Calculate the loss reserve using the Bornhuetter-Ferguson method with volume-weighted average loss development factors.

46.17. Calculate the loss reserve using the Bornhuetter-Ferguson method with arithmetic average loss development factors.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 914 -->

46. LOSS RESERVING: BASIC METHODS

46.18. [FAM-S Sample Question #72] You are given:

i)

|  Accident Year | Cumulative Paid Losses through Development Year |   |   |   |   |   | Earned premium  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3 | 4 | 5  |   |
|  AY4 | 1,400 | 5,200 | 7,300 | 8,800 | 9,800 | 9,800 | 18,000  |
|  AY5 | 2,200 | 6,400 | 8,800 | 10,200 | 11,500 |  | 20,000  |
|  AY6 | 2,500 | 7,500 | 10,700 | 12,600 |  |  | 25,000  |
|  AY7 | 2,800 | 8,700 | 12,900 |  |  |  | 26,000  |
|  AY8 | 2,500 | 7,900 |  |  |  |  | 27,000  |
|  AY9 | 2,600 |  |  |  |  |  | 28,000  |

ii) The expected loss ratio for each Accident Year is 0.550.

Calculate the total loss reserve using the Bornhuetter-Ferguson method and three-year arithmetic average paid loss development factors.

(A) 21,800

(B) 22,500

(C) 23,600

(D) 24,700

(E) 25,400

46.19. The following table shows cumulative payments as of December 31, 2024 for losses by accident year, and the reserve held on December 31, 2024 for each accident year.

|  Accident Year | Earned Premium | Paid to Date | Reserve  |
| --- | --- | --- | --- |
|  2020 | 1500 | 550 | 100  |
|  2021 | 1500 | 450 | 200  |
|  2022 | 1600 | 400 | 400  |
|  2023 | 2000 | 400 | 800  |
|  2024 | 2000 | 320 | 1000  |

Reserves were calculated using the Bornhuetter-Ferguson method. The expected loss ratio is 60%.

Losses mature at the end of development year 5.

Determine the link ratios between development years 0 and 1, development years 1 and 2, development years 2 and 3, development years 3 and 4, and development years 4 and 5.

46.20. [FAM-S Sample Question #73] You are given:

i) An insurance company was formed to write workers compensation business in CY1.
ii) Earned premium in CY1 was 1,000,000.
iii) Earned premium growth through CY3 has been constant at 20% per year (compounded).
iv) The expected loss ratio for AY1 is 60%.
v) As of December 31, CY3, the company's reserving actuary believes the expected loss ratio has increased two percentage points each accident year since the company's inception.
vi) Selected incurred loss development factors are as follows:

|  12 to 24 months | 1.500  |
| --- | --- |
|  24 to 36 months | 1.336  |
|  36 to 48 months | 1.126  |
|  48 to 60 months | 1.057  |
|  60 to 72 months | 1.050  |
|  72 to ultimate | 1.000  |

Calculate the total IBNR reserve as of December 31, CY3 using the Bornhuetter-Ferguson method.

(A) 964,000

(B) 966,000

(C) 968,000

(D) 970,000

(E) 972,000

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 915 -->

EXERCISES FOR LESSON 46
893

46.21. You have the following information for losses:

|  Accident Year | Paid to date 12/31/2024 | Loss Reserve 12/31/2024  |
| --- | --- | --- |
|  2020 | 200 | 150  |
|  2021 | 160 | 200  |
|  2022 | 150 | 250  |

The loss reserves in this table were computed using the expected loss ratio method.

Losses mature at the end of development year 5.

Link factors are 1/0: 1.6  2/1: 1.3  3/2: 1.2  4/3: 1.1  5/4: 1.05

Calculate the Bornhuetter-Ferguson method reserve on 12/31/2024 for accident years 2020-2022.

46.22. [FAM-S Sample Question #94] An actuary is establishing reserves for a group of policies as of December 31, CY3. You are given the following table of reserve estimates for AY1 and AY2:

|   | Reserve estimates as of December 31, CY3  |   |   |
| --- | --- | --- | --- |
|   |  R_{BF} | R_{LR} | R_{CL}  |
|  AY1 | 400,000 | 250,000 | 437,500  |
|  AY2 | 1,120,000 | 1,200,000 | 1,050,000  |

where $R_{BF}$ is the loss reserve under the Bornhuetter-Ferguson method, $R_{LR}$ is the loss reserve under the Expected Loss Ratio method, and $R_{CL}$ is the loss reserve under the Chain Ladder method.

Calculate $f_{2}$, the loss development factor from the paid-loss-development triangle at duration 2.

(A) 1.250
(B) 1.500
(C) 1.875
(D) 2.150
(E) 2.500

46.23. [FAM-S Sample Question #97] You are given the following information:

i) Case reserves = 187,047
ii) Losses paid-to-date = 243,005
iii) Age-to-ultimate reported loss development factor = 1.08
iv) IBNR using Bornhuetter-Ferguson method = 47,387

Calculate the absolute difference in the IBNR based on the chain-ladder method and the expected loss ratio method.

(A) 12,983
(B) 43,787
(C) 98,101
(D) 146,754
(E) 175,268

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 916 -->

46. LOSS RESERVING: BASIC METHODS

46.24. You have the following information for cumulative paid losses:

|  Accident Year | Development Years  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3  |
|  AY1 | 400 | 600 | 700 | 800  |
|  AY2 | 350 | 600 | 750 |   |
|  AY3 | 450 | 800 |  |   |
|  AY4 | 500 |  |  |   |

You have the following information for incurred losses:

|  Accident Year | Development Years  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  0 | 1 | 2 | 3  |
|  AY1 | 600 | 650 | 725 | 800  |
|  AY2 | 600 | 650 | 775 |   |
|  AY3 | 700 | 900 |  |   |
|  AY4 | 800 |  |  |   |

Losses are mature at the end of development year 3.

Expected ultimate losses based on the loss ratios are 850 for AY2, 1000 for AY3, and 1200 for AY4.

Use the Bornhuetter-Ferguson method with volume-weighted average factors.

Calculate the IBNR reserve.

# Solutions

46.1. The total premium for the year is 1200, and the policy is in force for 4 months in CY1, so earned premium is $(4/12)(1200) = 400$ in CY1.

46.2. 1/12 of each month's premium is earned in December 2024, except that 1/24 of December 2023 and December 2024 premium is earned since for policies sold in December 2023 the premium is only earned through December 15, 2024 (the middle of the month) and for policies sold in December 2024 the premium is only earned starting on December 15, 2024 when the policy is sold. Earned premium for December 2024 is therefore

$$
\frac{5,000 + 6,500 + 7,000 + 7,000 + 8,000 + 10,000 + 8,500 + 8,500 + 7,000 + 7,500 + 6,000 + 0.5(6,000 + 6,500)}{12} = 7,270.83
$$

46.3. Earned premium is $(4 - x)/12$ of written premium, where $x$ is the number of months (including fractions) that the issue date is after September. Integrating this from 0 to 4, times the density of the uniform distribution (1/4), we get

$$
\int_{0}^{4} \frac{1}{4} \frac{(4 - x)dx}{12} = \frac{1}{6}
$$

1/6 of the written premium, or 40,000, is earned.

Another way to get this result is to observe that since the earned proportion ranges from $1/3$ to 0 uniformly, on the average $1/6$ of the written premium is earned.

46.4. Since policies are sold uniformly throughout the year, half of premium written in 2020 is earned in 2021 and half of premium written in 2021 is earned in 2021. Earned premium in 2021 is $0.5(4000 + 5000) = 4500$. The expected loss ratio method sets the ultimate reserve equal to $0.6(4500) = 2700$. Since 2050 includes the case reserves, the IBNR reserve is $2700 - 2050 = 650$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 917 -->

EXERCISE SOLUTIONS FOR LESSON 46
895

46.5. Loss reserve for AY1 is

$$
0.71(35,500) - 10,500 - 7,500 - 4,800 - 1,340 = 1,065
$$

Loss reserve for AY2 is

$$
0.73(31,200) - 13,050 - 5,025 - 1,400 = 3,301
$$

That leaves 43,412 - 1,065 - 3,301 = 39,046 for AY3 and AY4.

$$
\begin{array}{l}
0.75(X + X + 5,000) - 12,500 - 7,250 - 18,400 = 39,046 \\
1.5X - 34,400 = 39,046 \\
1.5X = 73,446 \\
X = 48,964 \quad (\mathbf{A})
\end{array}
$$

46.6. The average factors are

|  Accident Year | Development Years  |   |   |
| --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2  |
|  2020 | 2 | 1.125 | 1.111  |
|  2021 | 1.667 | 1.2 |   |
|  2022 | 1.5 |  |   |
|  Average | 1.722 | 1.163 | 1.111  |

The resulting ultimate losses are 3000(1.111) = 3333 for 2021, 2400(1.163)(1.111) = 3100 for 2022, and for 2023 they are 1800(1.722)(1.163)(1.111) = 4004. They add up to 10,438. 3000 + 2400 + 1800 = 7200 has been paid, so the reserve is 3238.

46.7. The development factors are (2400 + 2500 + 2400)/(1200 + 1500 + 1600) = 1.698 for 1/0, (2700 + 3000)/(2400 + 2500) = 1.163 for 2/1, and 1.111 for 3/2. The resulting ultimate losses are 3333 for 2021, 2400(1.163)(1.111) = 3102 for 2022, and 1800(1.698)(1.163)(1.111) = 3950 for 2023, which add up to 10,385. Subtracting 7200 that was paid, the reserve is 3185.

46.8. Loss development factors are:

$$
\begin{array}{l}
1/0: \quad \frac{360 + 400 + 500 + 600}{200 + 250 + 300 + 400} = 1.617391 \\
2/1: \quad \frac{500 + 500 + 700}{360 + 400 + 500} = 1.349206 \\
3/2: \quad \frac{700 + 680}{500 + 500} = 1.38 \\
4/3: \quad \frac{800}{700} = 1.142857 \\
\end{array}
$$

Thus the reserves are

AY2:  $680(1.142857 - 1) = 97.14$

AY3:  $700((1.38)(1.142857) - 1) = 404$

AY4:  $600((1.349206)(1.38)(1.142857) - 1) = 676.73$

AY5:  $500((1.617391)(1.349206)(1.38)(1.142857) - 1) = 1220.82$

These four reserves sum up to 2398.69.

46.9. Total expected payments are  $600 + 676.73 = 1276.73$ . The expected loss ratio is  $1276.73 / 1500 = 0.851156$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 918 -->

46. LOSS RESERVING: BASIC METHODS

46.10. By taking quotients of numbers in each column over numbers in the preceding column, we get

|  Accident Year | 1/0 | 2/1 | 3/2 | 4/3  |
| --- | --- | --- | --- | --- |
|  AY1 | 1.083333 | 0.923077 | 1.083333 | 1.076923  |
|  AY2 | 1.032258 | 1.062500 | 1.014706 |   |
|  AY3 | 1.030769 | 1.029851 |  |   |
|  AY4 | 1.142857 |  |  |   |

The column averages are 1.072304, 1.005143, 1.049020, 1.076923 respectively. The IBNR reserves for AY2-AY5, which are total projected payout minus incurred to date, are

AY2:  $690(1.076923 - 1) = 53.0769$

AY3:  $690((1.049020)(1.076923) - 1) = 89.5023$

AY4:  $800((1.005143)(1.049020)(1.076923) - 1) = 108.4184$

AY5:  $800((1.072304)(1.005143)(1.049020)(1.076923) - 1) = 174.1011$

The sum of these IBNR reserves is 425.10.

46.11. For AY 2021, there is one more year of development to go, so the reserve is  $500(1.1 - 1) = 50$ . For AY 2022, there are two years to go:  $450((1.1)(1.1) - 1) = 94.5$ . For AY 2023,  $425((1.2)(1.1)(1.1) - 1) = 192.1$ . For AY 2024,  $400((1.5)(1.2)(1.1)(1.1) - 1) = 471.2$ . The four numbers sum to 807.8.

46.12. We are not given the development year at which the claims mature, but it doesn't matter. The ratio from development year 4 to maturity is  $(550 + 400) / 550 = 1.727273$ . The ratio from development year 3 to maturity is  $(450 + 500) / 450 = 2.111111$ , so link ratio  $4/3$  is  $2.111111 / 1.727273 = 1.222222$ . The ratio from development year 2 to maturity is  $1000 / 400 = 2.5$ , so link ratio  $3/2$  is  $2.5 / 2.111111 = 1.184211$ . The ratio from development year 1 to maturity is  $1120 / 400 = 2.8$ , so link ratio  $2/1$  is  $2.8 / 2.5 = 1.12$ . The ratio from development year 0 to maturity is  $1280 / 320 = 4$ . so link ratio  $1/0$  is  $4 / 2.8 = 1.428571$ .

46.13. The mean factors are

1/0:  $\frac{600 + 600 + 800}{400 + 350 + 450} = 1.666667$
2/1:  $\frac{700 + 750}{600 + 600} = 1.208333$
3/2:  $\frac{800}{700} = 1.142857$

Total expected payments for AY2-AY4 are  $750(1.142857) = 857.1429$ ,  $800(1.208333)(1.142857) = 1104.7619$ , and  $500(1.666667)(1.208333)(1.142857) = 1150.7937$ . The sum is 3112.70. Subtracting incurred losses of  $775 + 800 + 900 = 2475$ , the IBNR reserve is 637.70.

46.14. For AY2, development year 0 is CY2 and development year 1 is CY3. So the reserve is losses projected at the end of development year 1 to ultimate, development year 4.

Expected ultimate losses are 7 million. The link ratio from year 1 to 4 is (1.23)(1.11)(1.05) = 1.433565. Using the Bornhuetter-Ferguson method, the reserve is

$$
7,000,000 \left(1 - \frac {1}{1.433565}\right) = \boxed {2,117,068}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 919 -->

EXERCISE SOLUTIONS FOR LESSON 46
897

46.15. Link ratios are

$$
f _ {1} = \frac {9 , 7 0 0 + 1 0 , 3 0 0 + 1 0 , 8 0 0}{4 , 8 5 0 + 5 , 1 5 0 + 5 , 4 0 0} = 2
$$

$$
f _ {2} = \frac {1 4 , 1 0 0 + 1 4 , 9 0 0}{9 , 7 0 0 + 1 0 , 3 0 0} = 1. 4 5
$$

$$
f _ {3} = \frac {1 6 , 2 0 0}{1 4 , 1 0 0} = 1. 1 4 8 9 3 6
$$

Accumulating products of these, development factors to ultimate are

$$
f _ {3, u l t} = 1. 1 4 8 9 3 6
$$

$$
f _ {2, u l t} = 1. 1 4 8 9 3 6 (1. 4 5) = 1. 6 6 5 9 5 7
$$

$$
f _ {1, u l t} = 1. 6 6 5 9 5 7 (2) = 3. 3 3 1 9 1 5
$$

Expected losses are  $0.85(20,000) = 17,000$  for AY6,  $0.91(21,000) = 19,110$  for AY7, and  $0.88(22,000) = 19,360$  for AY8. The reserve is

$$
\begin{array}{l} 1 7, 0 0 0 \left(1 - \frac {1}{1 . 1 4 8 9 3 6}\right) + 1 9, 1 1 0 \left(1 - \frac {1}{1 . 6 6 5 9 5 7}\right) + 1 9, 3 6 0 \left(1 - \frac {1}{3 . 3 3 1 9 1 5}\right) \\ = 2, 2 0 3 + 7, 6 3 9 + 1 3, 5 5 0 = \boxed {2 3, 3 9 2} \quad (\mathbf {B}) \\ \end{array}
$$

46.16. Development factors are

$$
f _ {1} = \frac {3 6 0 + 4 0 0 + 5 0 0 + 6 0 0}{2 0 0 + 2 5 0 + 3 0 0 + 4 0 0} = 1. 6 1 7 3 9 1
$$

$$
f _ {2} = \frac {5 0 0 + 5 0 0 + 7 0 0}{3 6 0 + 4 0 0 + 5 0 0} = 1. 3 4 9 2 0 6
$$

$$
f _ {3} = \frac {7 0 0 + 6 8 0}{5 0 0 + 5 0 0} = 1. 3 8
$$

$$
f _ {4} = \frac {8 0 0}{7 0 0} = 1. 1 4 2 8 5 7
$$

Cumulative products of the factors are 1.142857, (1.142857)(1.38) = 1.577143, (1.577143)(1.349206) = 2.127891, and (2.127891)(1.617391) = 3.441633. Expected ultimate losses are  $0.6(1500) = 900$  for AY2,  $0.6(1600) = 960$  for AY3,  $0.6(1700) = 1020$  for AY4, and  $0.6(1800) = 1080$  for AY5. The reserve is

$$
\begin{array}{l} 9 0 0 \left(1 - \frac {1}{1 . 1 4 2 8 5 7}\right) + 9 6 0 \left(1 - \frac {1}{1 . 5 7 7 1 4 3}\right) + 1 0 2 0 \left(1 - \frac {1}{2 . 1 2 7 8 9 1}\right) + 1 0 8 0 \left(1 - \frac {1}{3 . 4 4 1 6 3 3}\right) \\ = 1 1 2. 5 + 3 5 1. 3 0 4 3 + 5 4 0. 6 5 2 2 + 7 6 6. 1 9 5 4 = \boxed {1 7 7 0. 6 5} \\ \end{array}
$$

46.17. Average factors are:

|  Accident Year | Development Years  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  1 | 2 | 3 | 4  |
|  AY1 | 1.8 | 1.38889 | 1.4 | 1.142857  |
|  AY2 | 1.6 | 1.25 | 1.36 |   |
|  AY3 | 1.66667 | 1.4 |  |   |
|  AY4 | 1.5 |  |  |   |
|  Average | 1.641667 | 1.346296 | 1.38 | 1.142857  |
|  Cum Prod | 3.485753 | 2.123302 | 1.577143 | 1.142857  |

The reserve is

$$
\begin{array}{l} 9 0 0 \left(1 - \frac {1}{1 . 1 4 2 8 5 7}\right) + 9 6 0 \left(1 - \frac {1}{1 . 5 7 7 1 4 3}\right) + 1 0 2 0 \left(1 - \frac {1}{2 . 1 2 3 3 0 2}\right) + 1 0 8 0 \left(1 - \frac {1}{3 . 4 8 5 7 5 3}\right) \\ = 1 1 2. 5 + 3 5 1. 3 0 4 3 + 5 3 9. 6 1 6 1 + 7 7 0. 1 6 7 4 = \boxed {1 7 7 3. 5 9} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 920 -->

46. LOSS RESERVING: BASIC METHODS

46.18. Losses are fully developed after 4 years, since the ratio of AY4 development year 5 to development year 4 is 1. So there is no reserve for AY4 and AY5.

The ratios of paid losses in each year to the previous year are

|  Accident Year | Ratios of Cumulative Paid Losses  |   |   |   |
| --- | --- | --- | --- | --- |
|   |  1/0 | 2/1 | 3/2 | 4/3  |
|  AY4 | 3.7143 | 1.4038 | 1.2055 | 1.1136  |
|  AY5 | 2.9091 | 1.3750 | 1.1591 | 1.1275  |
|  AY6 | 3.0000 | 1.4267 | 1.1776 |   |
|  AY7 | 3.1071 | 1.4828 |  |   |
|  AY8 | 3.1600 |  |  |   |

Three year averages are

1/0:  $(3 + 3.1071 + 3.16) / 3 = 3.0890$
2/1:  $(1.375 + 1.4267 + 1.4828) / 3 = 1.4281$
3/2:  $(1.2055 + 1.1591 + 1.1776) / 3 = 1.1807$
4/3:  $(1.1136 + 1.1275) / 2 = 1.1205$

Accumulating these, we get

$$
f _ {3, u l t} = 1. 1 2 0 5
$$

$$
f _ {2, u l t} = 1. 1 2 0 5 (1. 1 8 0 7) = 1. 3 2 3 0
$$

$$
f _ {1, u l t} = 1. 3 2 3 0 (1. 4 2 8 1) = 1. 8 8 9 5
$$

$$
f _ {0, u l t} = 1. 8 8 9 5 (3. 0 8 9 0) = 5. 8 3 6 7
$$

Multiply the earned premiums by the loss ratio of 0.550 to obtain expected losses. The Bornhuetter-Ferguson reserve is

$$
\begin{array}{l} 25,000(0.55)\left(1 - \frac{1}{1.1205}\right) + 26,000(0.55)\left(1 - \frac{1}{1.3230}\right) \\ + 27,000(0.55)\left(1 - \frac{1}{1.8895}\right) + 28,000(0.55)\left(1 - \frac{1}{5.8367}\right) = \boxed{24,723} \tag{D} \\ \end{array}
$$

46.19. Let  $f_{i}$  be the link ratio from year  $i - 1$  to year  $i$ . Expected losses for 2014 are  $1500(0.6) = 900$ , so

$$
\begin{array}{l} 900 \left(1 - \frac{1}{f_{5}}\right) = 100 \\ \frac{1}{f_{5}} = \frac{8}{9} \\ f _ {5} = \boxed{1.125} \\ \end{array}
$$

Continuing with the other link ratios,

$$
200 = 900 \left(1 - \frac{1}{f_{4} f_{5}}\right)
$$

$$
f _ {4} f _ {5} = \frac{9}{7}
$$

$$
400 = 960 \left(1 - \frac{1}{f_{3} f_{4} f_{5}}\right)
$$

$$
f _ {3} f _ {4} f _ {5} = \frac{1}{0.583333} = 1.714286
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 921 -->

EXERCISE SOLUTIONS FOR LESSON 46
899

$$
800 = 1200 \left(1 - \frac{1}{f_2 f_3 f_4 f_5}\right)
$$

$$
f_2 f_3 f_4 f_5 = 3
$$

$$
1000 = 1200 \left(1 - \frac{1}{f_1 f_2 f_3 f_4 f_5}\right)
$$

$$
f_1 f_2 f_3 f_4 f_5 = 6
$$

Taking successive quotients,

$$
f_4 = \frac{9/7}{9/8} = \boxed{1.142857}
$$

$$
f_3 = \frac{1.714286}{9/7} = \boxed{1.333333}
$$

$$
f_2 = \frac{3}{1.714286} = \boxed{1.75}
$$

$$
f_1 = \frac{6}{3} = \boxed{2}
$$

46.20. The value you get depends on how much the intermediate numbers are rounded. However, you should get the same answer to the nearest 1000 no matter how you do it.

The cumulative factor from third development year to ultimate is $1.126(1.057)(1.050) = 1.250$. The IBNR reserve for AY1 is

$$
1,000,000(0.6) \left(1 - \frac{1}{1.25}\right) = 120,000
$$

The cumulative factor from second development year to ultimate is $1.250(1.336) = 1.670$. The IBNR reserve for AY2 is

$$
1,000,000(1.2)(0.62) \left(1 - \frac{1}{1.670}\right) = 298,381
$$

The cumulative factor from first development year to ultimate is $1.670(1.500) = 2.504$. The IBNR reserve for AY3 is

$$
1,000,000(1.2^2)(0.64) \left(1 - \frac{1}{2.504}\right) = 553,605
$$

The IBNR reserve is $120,000 + 298,381 + 553,605 = \boxed{971,867}$. (E)

46.21. Loss reserves under the expected loss ratio method are total amount expected to be paid minus amount paid so far. The Bornhuetter-Ferguson reserve is the proportion of losses under the expected loss ratio method that hasn't been paid yet, or $1 - \frac{1}{f_{ult}}$ times losses using the expected loss ratio. We compute those products:

$$
(200 + 150) \left(1 - \frac{1}{1.05}\right) = 16.66667
$$

$$
(160 + 200) \left(1 - \frac{1}{(1.05)(1.1)}\right) = 48.31169
$$

$$
(150 + 250) \left(1 - \frac{1}{(1.05)(1.1)(1.2)}\right) = 111.3997
$$

These sum up to 176.38.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 922 -->

46. LOSS RESERVING: BASIC METHODS

46.22. Use formula (46.2) to obtain $f_{1,ult}$ and $f_{2,ult}$. Then $f_{2}$ is the quotient of these two numbers.

For development year $i$,

$$
f_{i,ult} = \frac{R_{CL} - R_{LR}}{R_{BF} - R_{LR}}
$$

AY1 is in year 2 during CY3. We have

$$
f_{2,ult} = \frac{437,500 - 250,000}{400,000 - 250,000} = 1.25
$$

AY2 is in year 1 during CY3. We have

$$
f_{1,ult} = \frac{1,050,000 - 1,200,000}{1,120,000 - 1,200,000} = 1.875
$$

It follows that $f_{2} = 1.875 / 1.25 = \boxed{1.500}$. (B)

46.23. The development factor 1.08 is based on incurred losses, not paid losses. So for the chain ladder method, since incurred losses are $187,047 + 243,005$, reserves are $0.08(187,047 + 243,005) = 34,404.2$. For Bornhuetter-Ferguson, using formula (46.1), the reserve equals the expected loss ratio total ultimate payout times $(1 - 1/1.08)$, so the expected loss ratio IBNR reserve is the total payout minus losses paid-to-date minus case reserves, or

$$
\frac{47,387}{1 - 1/1.08} - 243,005 - 187,047 = 209,672.5
$$

The difference is $209,672.5 - 34,04.2 = \boxed{175,268.3}$. (E)

46.24. The total reserve using Bornhuetter-Ferguson is calculated from the paid loss triangle. We calculated the link ratios from this triangle in exercise 46.13: 1.666667 for $1/0$, 1.208333 for $2/1$, and 1.142857 for $3/2$. The cumulative products are $1.208333(1.142857) = 1.380952$ for $3/1$ and $1.380952(1.666667) = 2.301587$ for $3/0$. The reserve is

$$
850 \left(1 - \frac{1}{1.142857}\right) + 1000 \left(1 - \frac{1}{1.380952}\right) + 1200 \left(1 - \frac{1}{2.301587}\right) = 1060.73
$$

The case reserve held as part of incurred losses is the excess of incurred over paid, or $(775 - 750) + (900 - 800) + (800 - 500) = 425$. The IBNR reserve is $1060.73 - 425 = \boxed{635.73}$.

## Quiz Solutions

46-1. The policy is in force 4.5 months in 2025, so the earned premium in 2025 is $4.5/6$ of the written premium, or $(4.5/6)(600) = \boxed{450}$.

46-2. It is now the end of development year 2, so there are 2 more years of development to go. Ultimate losses are estimated to be $600,000(1.180)(1.050) = 743,400$. Dividing by earned premiums of $1,000,000$, the expected loss ratio is $\boxed{74.34\%}$.

![img-2.jpeg](_assets/Lesson 46 - Loss Reserving - Basic Methods/p922-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
