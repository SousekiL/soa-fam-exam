<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 52 Reinsurance -->



<!-- page 1015 -->

# Lesson 52

# Reinsurance

Reading: Introduction to Ratemaking 5.5

This lesson was put here because of its clever use of ILFs, and also because it would be a good idea to know something about stop-loss reinsurance before we study the calculation of expected payments under a stop-loss reinsurance contract in Lesson 62. But you may temporarily skip it if you wish.

Insurance companies often buy insurance that reimburses them for some of the payments they make to policyholders on the insurance contracts they write. This type of insurance is called reinsurance, and a company that buys reinsurance is said to cede the risk to the reinsurer. The reinsurer may cede the insurance to yet another company; that would be called retrocession. We will refer to the company that sold the original policy as the primary insurer.

Reinsurance does not relieve the insurance company of its obligation to the policyholder.

Functions of reinsurance are:

1. Capital relief. By reinsuring, the primary insurer does not have to hold reserves and other funds for the reinsured policies.
2. Increased underwriting capacity. Since the primary insurer lowers its risk by reinsuring, it can sell more insurance.
3. Catastrophe protection.
4. Stabilization of loss experience. Companies try to avoid large volatility of earnings, even if they don't bankrupt the company.
5. Diversification of risk. Excess risk concentration can be reinsured.
6. Technical expertise. Reinsurers have wide experience and may be in a better position to assess risk.
7. Withdrawal from a market or line of business. It is possible to reinsure an entire block of business if the primary company does not want to be in that market any more.

Reinsurance can be treaty or facultative:

- Treaty reinsurance is automatic; the treaty specifies how much of each future policy that the primary insurer sells once the contract is effective gets reinsured. The amount of the policy that is not reinsured is called the primary insurer's retention.
- Facultative reinsurance is not automatic. The primary insurer selects which policies it wants to reinsure, and the reinsurer then underwrites those policies and decides whether to reinsure them. The reinsurance agreement specifies the reinsurance premium that the primary insurer pays. This type of reinsurance is used for large complicated cases.

Treaty reinsurance is of the following types:

1. Proportional (or pro rata) reinsurance. For each policy sold, a fixed proportion of it is reinsured. For example, if the treaty specified a quota share of 80%, then 80% of each policy is reinsured. The primary insurer pays the reinsurer 80% of the premium, and the reinsurer pays 80% of each loss incurred on the policy. The premium paid by the insured to the primary insurer is called the "subject premium".

Proportional reinsurance can be quota share or surplus share. Quota share means that a fixed proportion of each policy is reinsured. Surplus share means that a fixed percentage of each policy above the primary

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1016 -->

52. REINSURANCE

insurer's retention is reinsured. For example, if the company retains 1,000,000 of each risk and uses 80% surplus share, then the reinsurance company pays 80% of the excess (if any) of loss over 1,000,000 on each risk.

The reinsurer pays the primary insurer a ceding commission when it assumes the risk. This reimburses the primary insurer for its sales and underwriting expenses.

2. Excess of loss reinsurance. The reinsurer pays the excess of "loss" over a specified amount. (This is equivalent to surplus share proportional reinsurance with a proportion of 100%, but proportional reinsurance would never have a 100% share.) The specified amount is called the attachment point. The word loss was put in quotes because there are several bases that may be used:

- It may be per claim: one covered claim from one policy. That's what we usually mean in the rest of this course when we use the term "loss".
- It may be per occurrence. If one fire wiped out an apartment building, the reinsurer would pay the excess of the sum of all claims from that event over the primary insurer's retention.¹
- It may be per period, usually per year. Stop-loss reinsurance reimburses a company for aggregate losses over a year in excess of the retention limit. We will discuss calculating expected annual payments on a stop loss reinsurance treaty in Lesson 62.

Excess of loss reinsurance may have its own policy limit. For example, it may cover losses above 1,000,000, but only the amount of the loss below 10,000,000. We then say that the reinsurance covers "9,000,000 excess of 1,000,000". We refer to the part of a loss that is between two numbers as a layer (even when we're not talking about reinsurance). For example, suppose the loss amount is 6200. Suppose there are three layers; 0-5000, 5000-10000, and over 10000. Then for that loss, 5000 is in the first layer, 1200 is in the second layer, and 0 is in the third layer.

EXAMPLE 52A You are given the following losses:

4000 6000 7000 9000

Calculate the total amount of the losses in the (5000, 7000) layer.

SOLUTION: The 4000 loss is less than 5000 so none of it is in the (5000, 7000) layer.

For the 6000 loss, 1000 of it is above 5000 so it contributes 1000 to the (5000, 7000) layer.

For the 7000 and 9000 losses, 2000 of each loss is between 5000 and 7000.

The total amount of losses in the (5000, 7000) layer is $0 + 1000 + 2000 + 2000 = \boxed{5000}$.

Reserving for reinsurance is complicated by the following factors:

1. Claims are large and therefore have long development periods.
2. Reinsurance often is for unique claims. It may be hard to find statistically credible experience.
3. Information received from the primary insurer may be limited.

Pricing reinsurance can be done in several ways. To price proportional reinsurance, the reinsurer would collect historical data excluding catastrophic cases, develop and trend it, compute a loss ratio (based on the primary insurer's premium rate, since that is what the reinsurer gets), add a provision for catastrophes, and compute an expense ratio. The reinsurer would add the loss ratio and the expense ratio to obtain the combined ratio. The reinsurer would then adjust the ceding commission to meet its pricing goals.

For excess of loss treaties, two methods for computing the loss ratio are possible. The first method is experience rating. The reinsurer uses the primary insurer's experience, trended and developed, to compute the loss ratio of the layer that is being reinsured.

Here is an example similar to the textbook's. We use the term "subject premium" to refer to the primary company's premium.

¹After 9/11, there was a court case regarding whether the destruction of the World Trade Center was one occurrence or two occurrences, one for each building.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1017 -->

52. REINSURANCE

EXAMPLE 52B An excess of loss reinsurance treaty pays 80% of losses above 1,000,000, with a maximum covered loss of 2,000,000.

Over AY2020–AY2021, the following five incurred losses have trend included but are not fully developed. They are the only losses over 1,000,000.

AY2020 1,251,000, 1,894,200, 1,407,000

AY2021 2,167,000, 1,035,000

You are given the following subject premiums at current rate level and loss development factors (LDFs):

|  Year | Subject Premium | LDF  |
| --- | --- | --- |
|  2020 | 8,000,000 | 1.10  |
|  2021 | 8,500,000 | 1.20  |

Calculate the reinsurance loss ratio.

SOLUTION: For each loss, we will determine the amount in the (1,000,000, 2,000,000) layer.

|  Year | Loss | Reinsured Loss  |
| --- | --- | --- |
|  2020 | 1,251,000 | 251,000  |
|  2020 | 1,894,200 | 894,200  |
|  2020 | 1,407,000 | 407,000  |
|  Total 2020 |  | 1,552,200  |
|  2021 | 2,167,000 | 1,000,000  |
|  2021 | 1,035,000 | 35,000  |
|  Total 2021 |  | 1,035,000  |

Now we develop the losses and compare to subject premium.

|  Year | Losses | Developed Losses | Subject Premium | Loss Ratio  |
| --- | --- | --- | --- | --- |
|  2020 | 1,552,200 | 1,707,420 | 8,000,000 | 0.2134  |
|  2021 | 1,035,000 | 1,242,000 | 8,500,000 | 0.1461  |
|  Total |  | 2,949,420 | 16,500,000 | 0.1788  |

It looks a little strange that we develop the reinsured losses and ignore that the development makes one of them, the one for 1,894,200, greater than 2,000,000, and also increases the AY2021 loss that is already at the limit. This is done to compensate for other undeveloped losses below 1,000,000 that may grow to over 1,000,000 after development.

Since 80% is the reinsurance percentage, the reinsurance loss ratio is 0.1430. The reinsurer would then consider expenses and profit provision in setting the proportion of subject premium to charge.

The other method is exposure rating. The reinsurer uses industry data to develop a distribution of claim severity, and then the expected losses in the layer are estimated using increased limits factors or simulation.

Let's discuss how to use increased limits factors to calculate the proportion of losses in each layer.²

For many lines of insurance, policies are available with several policy limits. First the premium is determined for the lowest policy limit available. This is the base premium. An increased limits factor (ILF) for limit L is the ratio of the premium for a policy with policy limit L to the base premium.

EXAMPLE 52C Losses follow an exponential distribution with mean 1000.

²The syllabus includes Introduction to Ratemaking and Loss Reserving for Property and Casualty Insurance 5.3 as background only. That reading discusses the calculation of ILFs. I believe the only reason that section is on the syllabus is to define ILFs for the purpose of the reinsurance calculation here. You will not be tested on the method for calculating ILFs discussed in that reading.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1018 -->

52. REINSURANCE

An insurance policy is available with a base limit of 2000 and an increased limit of 5000.

Calculate the increased limits factor for the policy with limit 5000, based on pure premiums.

SOLUTION: Let $X$ be the loss random variable.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 2000] = 1000(1 - e^{-2000/1000}) = 864.66 \\
\mathbf{E}[X \wedge 5000] = 1000(1 - e^{-5000/1000}) = 993.26 \\
\mathrm{ILF} = \frac{994.26}{864.66} = 1.1487 \\
\end{array}
$$

The ILF is the ratio of the expected loss at the limit of interest to the expected loss at the basic level. Thus the proportion of losses in layer $(a, b)$ is equal to $\frac{\mathrm{ILF}_b - \mathrm{ILF}_a}{\mathrm{ILF}_{\infty}}$. If all losses are below $U$, we can replace $\mathrm{ILF}_{\infty}$ with $\mathrm{ILF}_U$. We can divide the ILFs by $\mathrm{ILF}_U$, and then the proportion of losses in each layer is the difference between the resulting ratios at the top and bottom of that layer.

EXAMPLE 52D You are given the following increased limits factors:

|  Limit | ILF  |
| --- | --- |
|  100,000 | 1.00  |
|  500,000 | 1.54  |
|  1,000,000 | 1.76  |
|  2,500,000 | 1.88  |
|  5,000,000 | 2.00  |

The maximum coverage for a policy is 5,000,000.

Calculate the proportion of losses in the (500,000, 1,000,000) layer.

SOLUTION: Since 5,000,000 is the maximum loss, we divide the ILFs by the ILF for 5,000,000, which is 2, resulting in the following table:

|  Limit | ILF  |
| --- | --- |
|  100,000 | 0.50  |
|  500,000 | 0.77  |
|  1,000,000 | 0.88  |
|  2,500,000 | 0.94  |
|  5,000,000 | 1.00  |

The proportion of losses in the (500,000, 1,000,000) layer is $0.88 - 0.77 = 0.11$.

# Exercises

52.1. You are given the following increased limits factors:

|  Limit | ILF  |
| --- | --- |
|  50,000 | 1.00  |
|  100,000 | 1.28  |
|  500,000 | 1.54  |

Determine the proportion of losses below 500,000 that are in the (50,000, 100,000) layer.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1019 -->

EXERCISES FOR LESSON 52
997

52.2. A reinsurance treaty pays 80% of 1,000,000 excess of 2,000,000 and 90% of 1,000,000 excess of 3,000,000.
Calculate the amount paid for a loss of 3,500,000.

52.3. [FAM-S Sample Question #74] A primary insurance company has a 100,000 retention limit. The company purchases a catastrophe reinsurance treaty, which provides the following coverage
Layer 1: 85% of 100,000 excess of 100,000
Layer 2: 90% of 100,000 excess of 200,000
Layer 3: 95% of 300,000 excess of 300,000

The primary insurance company experiences a catastrophe loss of 450,000.
Calculate the total loss retained by the primary insurance company.

(A) 100,000
(B) 112,500
(C) 125,000
(D) 132,500
(E) 150,000

52.4. You are given the following ILFs:

|  Limit | ILF  |
| --- | --- |
|  10,000 | 1.00  |
|  50,000 | 1.65  |
|  100,000 | 1.95  |
|  500,000 | 2.50  |

Consider an excess-of-loss reinsurance with a maximum covered loss of 500,000.
Calculate the relativity of an attachment point of 100,000 to an attachment point of 50,000.

52.5. [FAM-S Sample Question #75] A primary property insurer has a book of business with the following characteristics:
- All policies have a policy limit of 500,000
- The expected loss ratio is 60% on premiums of 4,000,000.

A reinsurer provides an excess of loss treaty for the layer 300,000 excess of 100,000.
The following table of increased limits factors is available:

|  Limit | ILF  |
| --- | --- |
|  100,000 | 1.00  |
|  200,000 | 1.25  |
|  300,000 | 1.45  |
|  400,000 | 1.60  |
|  500,000 | 1.70  |

Calculate the amount the primary insurer pays for this coverage before expenses.

(A) 840,000
(B) 847,000
(C) 850,000
(D) 862,000
(E) 871,000

52.6. Losses follow a Pareto distribution with $\alpha = 4$ and $\theta = 600,000$.
A proportional reinsurance treaty calls for a 60% surplus share. The primary insurer's retention is 1,000,000.
Calculate the reinsurance expected payment per loss.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1020 -->

52. REINSURANCE

52.7. An insurance company purchases excess of loss reinsurance. The reinsurance pays the excess of each loss over 1,000,000. For AY3, there were four large losses. Before trend and development, they were

500,000 800,000 1,200,000 2,500,000

Trend is 5% annual effective. Loss development factor is 1.3.

On-level earned subject premium for CY3 was 8,000,000.

Reinsurance will be for one-year policies sold during CY6.

Calculate the reinsurer's loss ratio.

52.8. You are given the following information regarding a line of insurance:

i) The basic policy limit is 50,000.
ii) The increased limits factor for a policy limit of 100,000 is 1.4.
iii) The increased limits factor for a policy without a policy limit is 3.0.
iv) 20% of losses are in the (100,000, 200,000) layer.

Calculate the increased limits factor for a policy limit of 200,000.

(A) 1.60

(B) 1.65

(C) 1.75

(D) 2.00

(E) 2.10

# Solutions

52.1. Divide all the ILFs by 1.54 to obtain the cumulative proportion below each limit, then take the difference of the proportions below 100,000 and 500,000.

$$
\frac{1.28 - 1.00}{1.54} = \boxed{0.1818}
$$

52.2. It pays 80% of the million from 2,000,000 to 3,000,000 and 90% of the 500,000 from 3,000,000 to 3,500,000.

$$
0.8(1,000,000) + 0.9(500,000) = \boxed{1,250,000}
$$

52.3. This question is the same as exercise 5.15 in Introduction to Ratemaking, except that all the numbers are divided by 1000. The company retains the first 100,000, 15% of the next 100,000, 10% of the next 100,000, and 5% of the rest:

$$
100,000 + 0.15(100,000) + 0.1(100,000) + 0.05(150,000) = \boxed{132,500} \quad (\mathbf{D})
$$

52.4. Divide the ILFs by 2.5 to obtain the proportions of losses in the layers below the limits:

|  x | ILF(x)/2.5  |
| --- | --- |
|  10,000 | 0.40  |
|  50,000 | 0.66  |
|  100,000 | 0.78  |
|  500,000 | 1.00  |

The proportion of losses below 50,000 is 0.66 and the proportion of losses below 100,000 is 0.78. Thus the reinsurance with deductible 50,000 pays 0.34 of losses and the reinsurance with deductible 100,000 pays 0.22 of losses. The relativity is 0.22/0.34 = \boxed{0.64706}.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1021 -->

EXERCISE SOLUTIONS FOR LESSON 52
999

52.5. Expected losses are $0.6(4,000,000) = 2,400,000$. The proportion of losses in the layer $(100,000, 400,000)$ is estimated from the ILFs by dividing them by the highest limit's ILF:

$$
\frac{1.60 - 1.00}{1.70} = 0.352941
$$

Expected losses in the layer $(100,000, 400,000)$ are $0.352941(2,400,000) = 847,059$. (B)

52.6. The reinsurer pays $60\%$ of the excess of the loss over 1 million.

$$
\mathbf{E}[X] = \frac{600,000}{3} = 200,000
$$

$$
\mathbf{E}[X \wedge 1,000,000] = 200,000 \left(1 - \left(\frac{600,000}{1,600,000}\right)^3\right)
$$

$$
\mathbf{E}[X] - \mathbf{E}[X \wedge 1,000,000] = 200,000 \left(\frac{600,000}{1,600,000}\right)^3 = 10,546.875
$$

Reinsurance expected payment per loss is $0.6(10,546.875) = 6,328.125$.

52.7. The average accident date on policies sold in CY6 is $1/1/\mathrm{CY7}$ and the average experience accident date is $7/1/\mathrm{AY3}$, so trend is for 3.5 years. The trended and developed losses are

|  Loss X | Developed Loss 1.3X | Trended and Developed Loss (1.3(1.05^{3.5})X) | Reinsured Loss  |
| --- | --- | --- | --- |
|  500,000 | 650,000 | 771,038 | 0  |
|  800,000 | 1,040,000 | 1,233,661 | 233,661  |
|  1,200,000 | 1,560,000 | 1,850,492 | 850,492  |
|  2,500,000 | 3,250,000 | 3,855,191 | 2,855,191  |

The reinsured losses add up to 3,939,344. The reinsurance loss ratio is $3.939,344 / 8,000,000 = 0.4924$.

52.8.

$$
\frac{\mathrm{ILF}_{200,000} - \mathrm{ILF}_{100,000}}{\mathrm{ILF}_{\infty} = 0.20}
$$

$$
\frac{\mathrm{ILF}_{200,000} - 1.4}{3} = 0.20
$$

$$
\mathrm{ILF}_{200,000} = 2 \quad (\mathrm{D})
$$

![img-0.jpeg](_assets/Lesson 52 - Reinsurance/p1021-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1022 -->

^{}[]
