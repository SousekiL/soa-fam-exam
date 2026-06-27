<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 30 Short-Term Insurance Ratemaking -->



<!-- page 516 -->

# Section 30

# Short-Term Insurance Ratemaking

The material in this section relates to Chapter 4 of the Brown-Lennox Ratemaking text.

## 30.1 Objectives of Ratemaking

- premium rates along with investment income should cover expected losses and expenses and provide for contingencies within each risk class and not require subsidy from another risk class
- loss control can be encouraged by providing premium discounts for good drivers for auto insurance, sprinkler and burglar alarm systems for property insurance, rehab for workers compensation insurance
- actuaries must be prepared to show to regulators that rates are fair, not excessive and not discriminatory
- rates should be stable over time while also being responsive to external regulatory and loss trend changes
- rating schemes should be understandable to policyholders and regulators

## 30.2 Data for Ratemaking

Policies will be assumed to be for a 12-month period.

### Data Formats

**Accident Year**: Loss events that occur in accident year $Z$ are accounted for in year $Z$. Paid-to-date losses and reserves are first reported as of Dec. 31, $Z$ and updated after that. Average date of accident is June 30, $Z$.

**Policy Year**: Policies can become effective from Jan. 1, $Z$ to Dec. 31, $Z$ and a loss for policy year $Z$ policy can be as early as Jan. 1, $Z$ and as late as Dec. 31, $Z + 1$. Complete data for policy year $Z$ is not available until Dec. 31, $Z + 1$. Policies written some time in calendar year $Z$ can have claims occurring over that two year period. Average date of accident for policy year $Z$ policy is Dec. 31, $Z$.

**Calendar Year**: Calendar year $Z$ accounting is done Dec. 31, $Z$ for all policies irrespective of issue or accident date. Incurred losses for calendar year $Z$ is the sum of paid losses for that year plus the change in reserves from the end of $Z - 1$ to the end of $Z$. Accounting can be done at the end of Calendar Year $Z$ for individual previous policy years.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 517 -->

502
Section 30 Short-Term Insurance Ratemaking

## Premium Data

- For a policy issued or written in calendar year $Z$, the full premium would be the written premium and the earned premium for calendar year $Z$ would be the part of the written premium prorated for the fraction of the year from the date the policy is issued until the end of the year, with the unearned premium being the part prorated into the next calendar year.

## Exposure Units

- For auto insurance an exposure unit could be a car-year or annual mileage, for homeowner insurance it would be per 1000 of dwelling value and a premium rate would be the rate per exposure unit. A good exposure base will automatically adjust to inflation.

## 30.3 Loss-Development and Trend Factors

- In Section 29 we considered paid loss triangles. Incurred losses have similar triangles. Recall that incurred losses at a particular Accident Year (AY) and Development Year (DY) combination includes paid losses plus estimated reserves but not IBNR (incurred but not reported) losses. Rates should be set so that ultimate incurred loss development is included. It is not necessary to repeat the format of the triangles that were reviewed in Section 29.
- The calculation of development factors and ultimate losses is exactly the same for incurred losses as for paid losses. Note that for a particular AY, the paid loss entries cannot decrease for successive DY’s because cumulative paid losses can not get smaller in future development years. In the case of incurred losses, they are paid losses plus estimated reserves. A conservative estimate may be overly large and actual paid (and incurred) losses later on might be smaller than estimate. Also, salvage and subrogation can provide future income that is unforeseen at the current time. As a result, it is possible for incurred loss development factors to be less than 1.

Trends in cost must be estimated and inflation and the effect of judicial decisions must be considered. Past experience is adjusted to future levels using estimated trend factors. After the fully developed ultimate losses, the ultimate number of incurred claims and the earned exposure units are known (or estimated), we can calculate

$$
\text{Average Claim Frequency} = \frac{\text{ultimate number of incurred claims}}{\text{earned exposure units}}
$$

$$
\text{Average Loss Severity} = \frac{\text{ultimate losses}}{\text{ultimate number of incurred claims}}, \text{ and}
$$

$$
\text{Loss Cost Per Unit Exposure} = \frac{\text{ultimate losses}}{\text{earned exposure units}} = \text{Average Claim Frequency} \times \text{Average Loss Severity}.
$$

The textbook refers to regression analysis in Chapter 4 and Example 4.1 in the textbook includes the result of a linear regression. The technical details of regression are not included. The approved calculators for the exam have linear regression capabilities, so it is advisable to be familiar with those. The basic idea in a simple linear regression is that data is presented in the form of “independent” and “dependent” variables. For our purpose, the independent variable is

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 518 -->

30.3 Loss-Development and Trend Factors
503

likely to be “time”, most likely measured in years as an integer variable $X = 0,1,2,\ldots$. The dependent variable $Y$ will be total annual losses, or annual number of claims, with a $Y$-value for each $X$-value. The objective is to apply least-squares regression to estimate a relationship between $Y$ and $X$, usually of the form $Y = a + bX$, where $a$ and $b$ are to be estimated.

In estimating the trend in losses over time, the following considerations arise.

- estimate frequency and severity trends separately (and then combine them for total annual losses)
- estimate total annual loss trend directly
- whatever is being estimated (frequency, severity or total), the estimation is based on ultimate (fully developed) amounts
- choice of data format, accident year data or policy year data
- estimate the dependent variable either linearly or exponentially, $Y = a + bX$ where $Y$ is either frequency, severity, or total loss or natural log of frequency, severity or total loss

Keep in mind that trend factors are distinct from development factors.

Example 30.1. The following data is available for ratemaking purposes. All values are estimated ultimate values.

|  AY | Earned Exposure Units | Estimated Ultimate Losses (1000's) | Ultimate Number of Incurred Claims No. Claims  |
| --- | --- | --- | --- |
|  2010 | 36,188 | 5548 | 1450  |
|  2011 | 36,941 | 6989 | 2000  |
|  2012 | 37,810 | 8350 | 2100  |
|  2013 | 38,311 | 9542 | 2200  |
|  2014 | 39,804 | 10,887 | 2200  |
|  2015 | 41,191 | 13,128 | 2250  |
|  2016 | 43,582 | 18,636 | 2300  |
|  2017 | 44,606 | 16,140 | 2400  |

(a) Calculate the table of average frequency, average loss severity and loss cost per unit exposure for each of the accident years.

(b) The variable $X$ is defined to be $X = AY - 2010$.

(i) Determine the regression line for $Y =$ loss cost per unit exposure (in the form $Y = a + bX$).

(ii) Repeat (i) for $Z = \ln(\text{loss cost per unit exposure})$ (in the form $Z = a + bX$).

(c) Assume that the given data is accident year data with average accident date June 30 each year. Estimate the expected loss cost per unit exposure for rates that will take effect October 1, 2018 using each of the estimations found in (b).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 519 -->

504
Section 30 Short-Term Insurance Ratemaking

## Solution.

### (a)

|  AY | Average Claim Frequency | Average Loss Severity | Loss Cost per Unit Exposure  |
| --- | --- | --- | --- |
|  2010 | 0.040 | 3826.207 | 153.310  |
|  2011 | 0.054 | 3494.500 | 189.194  |
|  2012 | 0.056 | 3976.190 | 220.841  |
|  2013 | 0.057 | 4337.273 | 249.967  |
|  2014 | 0.055 | 4948.636 | 273.515  |
|  2015 | 0.055 | 5834.667 | 318.710  |
|  2016 | 0.053 | 8102.609 | 427.608  |
|  2017 | 0.054 | 6725.000 | 361.835  |

### (b)

(i) The regression has $X = 0,1,\ldots,7$ and $Y$ is the last column in the table above. The least squares line is $Y = 150.52 + 35.35X$.

(ii) The regression has $X = 0,1,\ldots,7$ and $Z$ is the natural log of the entries in the last column in the table above. The least squares line is $Z = 5.094 + .1343X$. The projected loss cost would be $e^{Z} = e^{5.094} \times e^{-1343X} = 163.0 \times 1.1437^{X}$.

### (c)

For a rate that takes effect for the year beginning October 1, 2018, the average accident cost would occur October 1, 2019 (policies would be issued from Oct. 1, 2018 to Oct. 1, 2019 with accidents occurring uniformly from Oct. 1, 2018 to Oct. 1, 2020 on those policies). Since we are assuming that the given data is accident year data with average loss occurring on June 30 of the accident year, Oct. 1, 2019 corresponds to $X = 9.25$. For regression (i) the estimated loss cost is $150.52 + 35.35 \times 9.25 = 477.51$.

For regression (ii) the estimated loss cost is $163.0 \times 1.1437^{9.25} = 564.4$.

---

## 30.4 Expenses, Profit and Contingency Loading

Ultimate losses should also include expenses. Some expenses are allocated to a particular claim, such as lawyer fees and court costs and some are unallocated such as salaries. Another category of expenses are those that are a percentage of the gross premium rate, such as commissions, premium taxes, allowance for contingencies. Insurers may formulate all expenses (except loss adjustment expenses) as a percentage of the gross rate. This gives the “Expense Ratio”. We have the following definitions:

- **Expense Ratio** = All expenses other than loss adjustment expenses as a percentage of gross rate
- **Permissible Loss Ratio** = 1 - Expense Ratio
- **Gross Rate** = $\frac{\text{Incurred Loss Cost per Unit of Exposure}}{\text{Permissible Loss Ratio}}$

The insurer will often add an explicit percentage of the gross rate for profit and contingencies.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 520 -->

30.5 Credibility Factors
505

# 30.5 Credibility Factors

Credibility theory was discussed in detail earlier in this manual. The credibility factor $Z$ is a fraction between 0 and 1 that represents the weight or credibility that is put on past experience data. As the amount of past data increases, it should become more credible and $Z$ should increase, with $Z = 1$ representing fully credible data. Two measures of credibility are

(i) $Z = \frac{E}{E + K}$, where $E$ measures the exposure and $K$ measures inherent variability of a risk, and
(ii) $Z = \min \left(\sqrt{\frac{n}{k}}, 1\right)$, where $n$ is the number of claims in the data available and $k$ is the number of claims needed for full credibility.

Credibility factor $Z$ should satisfy (i) $0 \leq Z \leq 1$, (ii) $\frac{dZ}{dE} > 0$, and (iii) $\frac{d^2Z}{dE^2} < 0$.

# 30.6 Overall Rate Changes

Two methods are presented in the text that are equivalent.

## Loss Cost (Pure Premium) Method

New Average Loss Cost = $\frac{\text{Expected Dollar Losses in Effective Period (trended and developed)}}{\text{Number of Earned Exposure Units}}$

New Average Gross Rate = $\frac{\text{New Average Loss Cost} + \text{Fixed Expense per Exposure}}{\text{Permissible Loss Ratio}}$

Permissible Loss Ratio = $\frac{1 - \text{Variable Expense Ratio} - \text{Profit and Contingencies Ratio}}{\text{Less Ratio Method}}$

Expected Effective Loss Ratio = $\frac{\text{Expected Dollar Losses in Effective Period (trended and developed)}}{\text{Dollars of Earned Premium at Current Rates}}$

Fixed Expense Ratio = $\frac{\text{Fixed Expense Per Exposure}}{\left(\frac{\text{Dollars of Earned Premium at Current Rates}}{\text{Number of Earned Exposure Units}}\right)}$

Indicated Rate Change Factor = $\frac{\text{Expected Effective Loss Ratio} + \text{Fixed Expense Ratio}}{\text{Permissible Loss Ratio}}$

Indicated (or New) Average Gross Rate

= $\frac{\text{Earned Premium at Current Rates}}{\text{Earned Exposure Units}} \times \text{Indicated Rate Change Factor}$

$\frac{\text{Earned Premium at Current Rates}}{\text{Earned Exposure Units}}$ may be referred to as the Present Average Manual Rate.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 521 -->

Section 30 Short-Term Insurance Ratemaking

The Expected Dollar Losses in Effective Period (trended and developed) is found by compounding the change due to the loss trend factors usually found from an incurred loss triangle with the assumed change due to trend that include inflation and related considerations.

We first show the equivalence between the methods and then indicate methods for finding the Dollars of Earned Premium At Current Rates.

We define the following variables:

$A =$ Expected Dollar (Incurred) Losses (Trended and Developed)

$B =$ Number of Earned Exposure Units

$C =$ Dollars of Earned Premium at Current Rates

$D =$ Fixed Expenses Per Exposure Unit $= \frac{\text{Fixed Expenses}}{\text{Earned Exposure Units}}$

$E =$ Fixed Expenses

$F =$ Permissible Loss Ratio

According to the Lost Cost Method, the New Average Gross Rate is $\frac{A + E}{B}$.

According to the Loss Ratio Method, the New Average Gross Rate is $\frac{C}{B} \times \frac{A + \frac{E(B)}{B}}{F} = \frac{A + E}{F}$, showing that the two are equal.

One way of defining Dollars of Earned Premium at Current Rates is as $\sum_{i,j,k} CR_{ijk} \times e_{ijk}$, where $CR_{ijk}$ is current rate for class $i,j,k$ and $e_{ijk}$ is earned exposure for that class.

- The other method for finding Dollars of Earned Premium at Current Rates is the parallelogram method. Under this method, for a particular calendar year, we identify each point in that year at which a rate change came into effect and represent those points in the year as decimal fractions since the beginning of the year. Consider the following diagram. The area of each subregion of the $1 \times 1$ squares is indicated.

![img-0.jpeg](_assets/Section 30 Short-Term Insurance Ratemaking/p521-i0-img-0.jpeg)
Table 30.1

We assume that policies are issued uniformly throughout each calendar year. A diagonal line rises from $0\%$ to $100\%$ of policies subject to a new rate.

Suppose that the premium rate is $P$ from the start of CY 1 and there is a rate increase of $5\%$ on Sept. 1, CY 1 (.75 of the year), so the premium rate changes to $1.05P$. Then on Apr. 1, CY 2 (.25 of the year) there is a rate increase of $10\%$ so the premium rate is $1.10 \times 1.05P = 1.155P$. Then on Aug. 15, CY 3 (.625 of the year) there is a rate increase of $6\%$ to $1.2243P$. For each CY we calculate an adjustment factor for the premium received in that year. The areas created by the diagonal lines separate a CY into different rate regions which combine to allow us to determine average earned premium for that year.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 522 -->

30.6 Overall Rate Changes
507

In the square representing CY 1, the area above the diagonal is .96875 and the area below is .03125. The average earned premium for CY 1 is $.96875P + .03125 \times 1.05P = 1.0015625P$. The average earned for a particular year is found by multiplying the area of each region by the premium rate for that region and adding (P to the left of Sept .1, CY 1, and $1.05P$ for the rest of the year).

For CY 2, there are three regions. The area of the upper left is .28125, the middle is .4375 and the lower right is .28125. The average earned premium for CY 2 is $(.28125 + .4375 \times 1.05 + .28125 \times 1.155)P = 1.06549P$.

For CY 3, there are three regions with areas of .03125 (upper left), .8984375 (middle), and .0703125 (lower right). The average earned premium is $(.03125 \times 1.05 + .8984375 \times 1.155 + .0703125 \times 1.2243)P = 1.15659P$.

For CY 4, the average earned premium is $(.1953125 \times 1.155 + .8046875 \times 1.2243)P = 1.21076P$.

We can now calculate the dollars of earned premium at current rates, current to CY 4. We multiply the actual earned premium in CY j by the corresponding growth factor from CY j to CY 4 as follows (untrended Earned Premium is given for each CY). The growth factors is also referred to as the on-level factor.

|  Year | Earned Premium | Growth Factor | Earned Premium at Current Rates  |
| --- | --- | --- | --- |
|  CY 1 | 4000 | $\frac{1.2243}{1.0015625} = 1.2224$ | $4000 \times 1.2224 = 4890$  |
|  CY 2 | 4500 | $\frac{1.2243}{1.06549} = 1.1490$ | $4500 \times 1.1490 = 5171$  |
|  CY 3 | 5200 | $\frac{1.2243}{1.15659} = 1.0585$ | $5200 \times 1.0585 = 5504$  |
|  CY 4 | 6400 | $\frac{1.2243}{1.21076} = 1.0112$ | $6400 \times 1.0112 = 6472$  |

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 523 -->

508
Section 30 Short-Term Insurance Ratemaking

# Section 30 Problem Set

## Short-Term Insurance Ratemaking

1. ☐ Use the data of Example 30.1 to find regression lines separately for average claim frequency and average loss severity. Again assume that the given data is accident year data with average accident date June 30 each year. Estimate the expected loss cost per unit exposure for rates that will take effect October 1, 2018 using these estimates.

2. ☐ You are given the following calendar year earned premium:

CY1: 3000,  CY2: 3500,  CY3: 4200,  CY4: 5000

You are given the following rate changes

May 1, CY1: +8%,  September 1, CY2: +4%,  July 1, CY4: +12%

Assuming a uniform distribution of policy issue dates over each calendar year, determine the earned premium at current rates for each of the years.

3. ☐ You are given the following information for a particular.

Expected Effective Period Incurred Losses (Trended and Developed) 100,000,000
Earned Exposure Units 2,000,000
Fixed Expenses 20,000,000
Earned Premium at Current Rates 130,000,000
Permissible Loss Ratio 0.70

Calculate the new average gross rate by both the Loss Cost and Loss Ratio Methods

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 524 -->

Section 30 Problem Set Solutions
509

# Section 30 Problem Set Solutions

1. The regression line for average claim frequency is $.0494 + .0010X$ and for average loss severity it is $3092.3 + 589.5X$. October 1, 2018 is $X = 9.25$, and the estimated expected loss per unit of exposure is $(.0494 + .0010 \times 9.25) \times (3092.3 + 589.5 \times 9.25) = 501.2$.

2. May 1 is .3333 in the year, September 1.6667 in the year and July 1 is .50 in the year. Premium rate is $P$ prior to May 1, CY1, then it is $1.08P$ until September 1, CY2, and then it is $(1.08(1.04)P = 1.1232P$ until July 1, CY 4, and it is $(1.1232)(1.12)P = 1.257984P$ after that.

We use the proportional areas in each CY as indicated in the following diagram.

![img-1.jpeg](_assets/Section 30 Short-Term Insurance Ratemaking/p524-i0-img-1.jpeg)

For CY1: $\frac{(\frac{4}{3})^2}{2} = \frac{2}{9}$ at $1.08P$ and $1 - \frac{2}{9} = \frac{7}{9}$ at $P$ resulting in Average Earned Premium of $\frac{7}{9}P + \frac{2}{9} \times 1.08P = 1.0178P$. The CY1 Earned Premium at Current Rates is

$$
\frac{1.257984}{1.0178} \times 3000 = 3708.03.
$$

For CY2: $\frac{1}{18}$ at $P$, $\frac{8}{9}$ at $1.08P$ and $\frac{1}{18}$ at $1.1232P$ resulting in Average Earned Premium of

$$
\frac{1}{18} P + \frac{8}{9} \times 1.08P + \frac{1}{18} \times 1.1232P = 1.0780P.
$$

The CY2 Earned Premium at Current Rates is

$$
\frac{1.257984}{1.0780} \times 3500 = 4084.53.
$$

For CY3: $\frac{2}{9}$ at $1.08P$ and $\frac{7}{9}$ at $1.1232P$ resulting in Average Earned Premium of

$$
\frac{2}{9} \times 1.08P + \frac{7}{9} \times 1.1232P = 1.1136P.
$$

The CY3 Earned Premium at Current Rates is

$$
\frac{1.257984}{1.1136} \times 4200 = 4744.55.
$$

For CY4: $\frac{7}{8}$ at $1.1232P$ and $\frac{1}{8}$ at $1.257984P$ resulting in Average Earned Premium of

$$
\frac{7}{8} \times 1.1232P + \frac{1}{8} \times 1.257984P = 1.1400P.
$$

The CY4 Earned Premium at Current Rates is

$$
\frac{1.257984}{1.1400} \times 5000 = 5517.24.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 525 -->

510 Section 30 Short-Term Insurance Ratemaking

3. Loss Cost Method:

$$
\text{Indicated Average Gross Rate} = \frac{\text{New Average Loss Cost} + \text{Fixed Expense per Exposure}}{\text{Permissible Loss Ratio}} = \frac{\text{Expected Dollar Losses in Effective Period (trended and developed)} + \text{Fixed Expenses}}{\text{Number of Earned Exposure Units}} + \frac{\text{Permissible Loss Ratio}}{0.70} = \frac{\frac{100,000,000}{2,000,000} + \frac{20,000,000}{2,000,000}}{0.70} = 85.71
$$

Loss Ratio Method:

$$
\text{Indicated (or New) Average Gross Rate} = \frac{\text{Earned Premium at Current Rates}}{\text{Earned Exposure Units}} \times \text{Indicated Rate Change Factor}
$$

$$
\text{Indicated Rate Change Factor} = \frac{\text{Expected Effective Loss Ratio} + \text{Fixed Expense Ratio}}{\text{Permissible Loss Ratio}} = \frac{\text{Expected Dollar Losses in Effective Period (trended and developed)} + \text{Fixed Expense Per Exposure}}{\text{Dollars of Earned Premium at Current Rates}} + \frac{\text{Number of Earned Exposure Units}}{\text{Permissible Loss Ratio}} = \frac{\frac{100,000,000}{130,000,000} + \left(\frac{20,000,000}{2,000,000}\right)}{0.70} = \frac{\frac{120,000,000}{130,000,000}}{0.70} = \frac{130,000,000}{0.70}
$$

$$
\text{Indicated (or New) Average Gross Rate} = \frac{130,000,000}{20,000,000} \times \frac{\frac{120,000,000}{130,000,000}}{0.70} = 85.71
$$

![img-2.jpeg](_assets/Section 30 Short-Term Insurance Ratemaking/p525-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
