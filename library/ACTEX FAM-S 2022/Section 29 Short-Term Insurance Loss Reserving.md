<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 29 Short-Term Insurance Loss Reserving -->



<!-- page 488 -->

# Section 29

## Short-Term Insurance Loss Reserving

The material in this section relates to Chapter 3 of the Brown-Lennox Ratemaking text.

### 29.1 Basic Elements of Loss Reserving

Most of the basic factors used in in loss reserving are variations on concepts that have been introduced earlier in this manual. We review them here.

- average claim frequency: $f = \frac{\text{number of incurred claims}}{\text{units of earned exposure}}$
- average loss severity: $S = \frac{\text{dollars of incurred losses}}{\text{number of incurred claims}} = \text{average payment per claim}$
- aggregate loss distribution: combines frequency and severity
- pure premium is the expected loss per unit of exposure
- Loss Cost = $f \times S = \frac{\text{dollars of incurred losses}}{\text{units of earned exposure}}$
- an interest rate and an estimated payout pattern must be assumed

### Individual Claim File Estimates

An individual claim file will contain information on loss severity, time to settlement and final payment, and an inflation assumption. The case reserves for a particular year and line of business is the aggregate of individual claim files.

### 29.2 Case Reserves Plus and Expected Loss Ratio Methods

#### Case Reserves Plus

The case reserve is the aggregate of individual claim file estimates, which is also incurred but not paid loss amounts. The following amounts combined are called the bulk reserve or gross IBNR reserve.

- pure IBNR (Incurred But Not Reported)
- RBNR (Reported But Not Recorded)
- future adjustments of case reserves on known claims
- files that are closed but may reopen

The “case reserves plus” method combines case reserves and IBNR reserves.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 489 -->

474
Section 29 Short-Term Insurance Loss Reserving

## Expected Loss Ratio Method

For a particular block of business and policy period, we have the following definitions:

- Estimated Ultimate Losses$_{LR}$ = Expected Loss Ratio × Earned Premium (29.1)
- Estimated Loss Reserve$_{LR}$ = Expected Ultimate Losses$_{LR}$ - Losses Paid To Date (29.2)
- Total Estimated Loss Reserve = Σ Estimated Loss Reserve (29.3)

(where the sum is taken over all blocks of business and policy years)

This may be the only method appropriate for new lines of business. Also, there may be mandatory regulatory minimum loss ratios that must be applied. This method requires that an expected loss ratio be chosen and the earned premium calculated. The standard definition of earned premium is the amount of total premiums collected by an insurance company over a period that have been earned based on the ratio of the time passed on the policies to their effective life. This pro-rated amount of “paid in advance” premiums have been earned and now belong to the insurer.

## 29.3 Chain-Ladder (Loss Development Triangle) Method

This method is described in the following illustration.

Suppose that we have actual claims paid data for each year from 2010 up to and including 2017. For each claim occurrence year or accident year (AY) from 2010 to 2017 the claim loss settlement amount is known for that year (Column 0) and for each following year up to and including 2017. This is summarized in Table 29.1. “Development Year” refers to the number of years after AY. For instance, across the row for AY 2015, column 0 (development year 0 is calendar AY) is 3408 (340,800), the claims paid in 2015, column 1 is 3168 (316,800), the claims paid in 2016 for accidents that occurred in 2015 (development year 1 is calendar year AY+1, which is 2016 if AY = 2015) and column 2 is 2325 (232,500), the claims paid in 2017 for accidents that occurred in 2015 (development year 2 is calendar year AY+2, which is 2017 for AY = 2015). There are no entries to the right of the diagonal in the table because those claims paid are for later years (2018, ...) and data is only available to the end of 2017 in this example. The diagonal entries for each row (each AY) are the 2017 entry of claims (in 1,000’s) paid for that particular AY. “Incremental” refers to year-by-year payment.

|   | Incremental Loss Payments(1,000’s)  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year(DY) |   |   |   |   |  |  |   |
|  Year(AY) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 1725 | 1324 | 728 | 1011 | 442 | 231 | 67 | 20  |
|  2011 | 2057 | 1681 | 991 | 1183 | 645 | 329 | 78 |   |
|  2012 | 2313 | 1982 | 1343 | 1336 | 847 | 402 |  |   |
|  2013 | 2563 | 2288 | 1574 | 1522 | 1015 |  |  |   |
|  2014 | 2904 | 2687 | 1862 | 1736 |  |  |  |   |
|  2015 | 3408 | 3168 | 2325 |  |  |  |  |   |
|  2016 | 3934 | 5751 |  |  |  |  |  |   |
|  2017 | 4301 |  |  |  |  |  |  |   |

Table 29.1

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 490 -->

29.3 Chain-Ladder (Loss Development Triangle) Method
475

For a given AY, the cumulative claims up to and including a particular development year is the sum across the row to that development year in the table above. For instance, for AY 2014, the cumulative claim to DY 2 (2016) is $2904 + 2687 + 1862 = 7453$, which is the entry in Column 2 of Table

|   | Incremental Loss Payments(1,000's)  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year(DY) |   |   |   |   |  |  |   |
|  Year(AY) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 1725 | 3049 | 3777 | 4788 | 5230 | 5461 | 5528 | 5548  |
|  2011 | 2057 | 3738 | 4729 | 5912 | 6557 | 6886 | 6964 |   |
|  2012 | 2313 | 4295 | 5638 | 6974 | 7821 | 8223 |  |   |
|  2013 | 2563 | 4851 | 6425 | 7947 | 8962 |  |  |   |
|  2014 | 2904 | 5591 | 7453 | 9189 |  |  |  |   |
|  2015 | 3408 | 6576 | 8901 |  |  |  |  |   |
|  2016 | 3934 | 9685 |  |  |  |  |  |   |
|  2017 | 4301 |  |  |  |  |  |  |   |

Table 29.2

In Table 29.3 below, age-to-age ("age" in the sense of time since AY) growth in cumulative claims for a particular AY are the successive ratios of entries across that AY row. For instance, for AY 2014, the "2/1" entry is 1.33304, which is the ratio "cumulative claims to DY 2, 2016" over "cumulative claims to DY 1, 2015". From Table 29.2 this is $\frac{7453}{5591} = 1.33304$, which is the entry in Table 29.3. These ratios may be referred to as link ratios.

The bottom three rows of Table 29.3 show, for each pair of successive development years:

(i) the average factor for each column (a simple average of the values in the column), and
(ii) the 5-year average (average of up to 5 most recent years in the column), and
(iii) the "mean" (also called the volume-weighted average).

The "mean" entries in Table 29.3 are found as follows. For instance, the entry in the "mean" row for column $3/2$ is 1.24224. In the cumulative loss settlement table we find the total in the column for development year 3 (this is for AY's 2010 to 2014), which is $4788 + 5912 + 6974 + 7947 + 9189 = 34,810$. We then find the total for development year 2 for those same AY's, which is 28,022. The ratio is $\frac{34,810}{28,022} = 1.242$, which is the entry in the table (values have been rounded to three decimal places, but full Excel accuracy is used in the calculations).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 491 -->

476
Section 29 Short-Term Insurance Loss Reserving

|   | Age-to-Age Paid Loss Development Factors Based on Cumulative Payments  |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  AY | 1/0 | 3/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
|  2010 | 1.768 | 1.239 | 1.268 | 1.092 | 1.044 | 1.012 | 1.004  |
|  2011 | 1.817 | 1.265 | 1.250 | 1.109 | 1.050 | 1.011 |   |
|  2012 | 1.857 | 1.313 | 1.237 | 1.121 | 1.051 |  |   |
|  2013 | 1.893 | 1.324 | 1.237 | 1.128 |  |  |   |
|  2014 | 1.925 | 1.333 | 1.233 |  |  |  |   |
|  2015 | 1.930 | 1.354 |  |  |  |  |   |
|  2016 | 2.462 |  |  |  |  |  |   |
|  Average | 1.950 | 1.305 | 1.245 | 1.113 | 1.049 | 1.012 | 1.004  |
|  5-Yr Avg | 2.013 | 1.318 | 1.245 | 1.113 | 1.049 | 1.012 | 1.004  |
|  Mean | 1.999 | 1.314 | 1.242 | 1.115 | 1.049 | 1.012 | 1.004  |

Table 29.3

- In the Chain-Ladder method of estimating loss reserves, we estimate the entries below the diagonal in Table 29.2 by applying development factors for successive years. We choose a development factor (one of Average, 5-Yr Average, or Mean) to be applied as the model. In this context, “applying a development factor” means multiplying successive values across each row using the chosen development factor for that column. Table 29.4 below is an extension of Table 29.2 and illustrates the concept. For the illustration we use Average Paid Loss Development factors, which is the following row excerpted from Table 29.3.

|  AY | 1/0 | 3/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Average | 1.950 | 1.305 | 1.245 | 1.113 | 1.049 | 1.012 | 1.004  |

These are the factors that are applied to get the boldface entries in Table 41.4. As an example of how the boldface entries are found in Table 29.4, we look at the row for AY 2015. The last known cumulative paid claim amount is 8901 in column 2 (for 2017). The 3/2 development factor is the estimated proportional increase in cumulative claims from 2017 to 2018 (development year 2 to year 3 after AY 2015). The 3/2 development factor in the “Average” row is 1.245, so the estimated (cumulative) paid losses to “year 3” (which would be 2018) are year 2 cumulative losses×“3/2” development factor= 8901 × 1.245 = 11,081.

The 4/3 development factor for AY 2015 in the “Average” row is 1.113, so the estimated paid losses to year 4 (2019) are 11,081 × 1.113 = 12,329. Other entries in the table are found in a similar way.

For each AY, the entry in the Estimated Ultimate Losses column in Table 29.4 is found by first taking the last non-boldface entry in the row (which is the latest known cumulative paid losses for that AY) and multiplying by successive “average” development factor ratios to get the successive boldface entries in that row. The final entry on the right under DY 7 is the estimated ultimate loss for that row (AY). For instance, for AY 2015, the estimated ultimate loss of 13128 is found in the following way: 8901 × 1.245 × 1.113 × 1.049 × 1.012 × 1.004 = 13,128.

=loss to date for 2017×f₃ ×f₄ ×f₅ ×f₆ ×f₇

2017 → 2018 → 2019 → 2020 → 2021 → 2022

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 492 -->

29.3 Chain-Ladder (Loss Development Triangle) Method
477

|   | Estimated Paid Losses and Loss Reserves by Claim Occurrence Year |   |   |   |   |   |   |   |  |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   | Average Paid Loss Development Factors From Table 29.3 |   |   |   |   |   |   | Estimated | Paid | Estimated  |
|   | Development Year(DY) |   |   |   |  |  |  | Ultimate | To | Loss  |
|  Year(AY) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Losses | Date | Reserve  |
|  2010 | 3049 | 3777 | 4788 | 5230 | 5461 | 5528 | 5548 | 5548 | 5548 | 0  |
|  2011 | 3738 | 4729 | 5912 | 6557 | 6886 | 6964 | 6989 | 6989 | 6964 | 25  |
|  2012 | 4295 | 5638 | 6974 | 7821 | 8223 | 8320 | 8350 | 8350 | 8223 | 127  |
|  2013 | 4851 | 6425 | 7947 | 8962 | 9397 | 9508 | 9542 | 9542 | 8962 | 580  |
|  2014 | 5591 | 7463 | 9189 | 10224 | 10721 | 10848 | 10887 | 10887 | 9189 | 1698  |
|  2015 | 6576 | 8901 | 11081 | 12329 | 12928 | 13081 | 13128 | 13128 | 8901 | 4227  |
|  2016 | 9685 | 12635 | 15730 | 17502 | 18352 | 18569 | 18636 | 18636 | 9685 | 8951  |
|  2017 | 8388 | 10943 | 13623 | 15158 | 15894 | 16082 | 16140 | 16140 | 4301 | 11839  |
|  TOTAL |  |  |  |  |  |  |  | 89220 | 61773 | 27447  |

Table 29.4

8901 is the actual cumulative loss to 2017 for AY 2015 and the multiplication by successive development factors ($f_j$ is the development factor from DY $j-1$ to DY $j$) give the estimated cumulative losses for successive years after that to 2022 (7 development years after AY 2015). The age-to-ultimate loss development for AY 2015 is the growth from 8901 to the ultimate loss of 13,128.

In practice, an assumption would be made for development factors beyond the existing loss triangle, but in a simple extension to the Chain-Ladder Method, it could be assumed that the development factors past development year 7 are 1. Therefore, for a particular AY, no additional future losses are expected beyond year 7 after that AY. Then we have, for a particular AY, Estimated Loss Reserve=Estimated Ultimate Losses-Paid-To-Date Losses.

For instance, for AY 2015, we have an estimate loss reserve of 4227, which is $13128 - 8901$. The 13128 figure is the final estimate of ultimate losses for AY 2015, and 8901 is the claim amount paid-to-date for 2015 (the last non-boldface entry in a particular row/occurrence year is the paid-to-date claims for that occurrence year). We define the factor $f_{\mathrm{ult}}$ as the product of all development factors from the last known paid-to-date year for a particular AY. For instance, for AY 2015, the last known paid-to-date cumulative losses is for 2017 and is 8901. In this case, $f_{\mathrm{ult}} = f_3 \times f_4 \times f_5 \times f_6 \times f_7 = 1.47489$. We are assuming that $f_j = 1$ for $j = 8, 9, \ldots$. Then estimated ultimate losses based on the chain-ladder method are

$$
\text{Estimated Ultimate Losses}_{CL} = \text{Losses Paid-To-Date} \times f_{\mathrm{ult}} \tag{29.4}
$$

$$
\begin{array}{l}
\text{and Estimated Loss Reserve}_{CL} = \text{Losses Paid-To-Date} \times f_{\mathrm{ult}} \\
= \text{Estimated Ultimate Losses}_{CL} \times \left(1 - \frac{1}{f_{\mathrm{ult}}}\right) \tag{29.5}
\end{array}
$$

We could have created tables similar to Table 29.4 using the other two development factors, 5-Year Average, and Mean, found in Table 29.3. This illustration of the Chain-Ladder method has used paid loss data, which is actually known. A similar set of tables can be created using incurred loss data, which requires subjective estimates. Incurred losses are paid losses plus case reserves.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 493 -->

Section 29 Short-Term Insurance Loss Reserving

In the following generalization of Table 29.2 the entries in italic boldface are unknown. In this table, the highest development year is K, and the loss reserve for a particular Accident Year $i$ is $R_{i} = L_{i,K} - L_{i,K - i + 1}$, where $L_{i,K - i + 1}$ is the latest known cumulative loss (or losses paid-to-date) for AY $i$.

|   | Cumulative Loss Payments |   |   |  |  |  |  |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   | DY (K) |  |  |  |  |  |  |   |
|  AY(i) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 (K)  |
|  1 | L1,0 | L1,1 | L1,2 | L1,3 | L1,4 | L1,5 | L1,6 | L1,7  |
|  2 | L2,0 | L2,1 | L2,2 | L2,3 | L2,4 | L2,5 | L2,6 | L2,7  |
|  3 | L3,0 | L3,1 | L3,2 | L3,3 | L3,4 | L3,6 | L3,6 | L3,7  |
|  4 | L4,0 | L4,1 | L4,2 | L4,3 | L4,4 | L4,5 | L4,6 | L4,7  |
|  5 | L5,0 | L5,1 | L5,2 | L5,3 | L5,4 | L5,5 | L5,6 | L5,7  |
|  6 | L6,0 | L6,1 | L6,2 | L6,3 | L6,4 | L6,5 | L6,6 | L6,7  |
|  7 | L7,0 | L7,1 | L7,2 | L7,3 | L7,4 | L7,5 | L7,6 | L7,7  |
|  8 | L8,0 | L8,1 | L8,2 | L8,3 | L8,4 | L8,5 | L8,6 | L8,7  |

The entries in italic boldface are unknown. In this table, the highest development year is K, and the loss reserve for a particular Accident Year $i$ is $R_{i} = L_{i,K} - L_{i,K - i + 1}$, where $L_{i,K - i + 1}$ is the latest known cumulative loss (or losses paid-to-date) for AY $i$.

There were a few methods presented in this section on how to determine $f_{j}$ the paid-loss development factor for development year $j - 1$ to $j$. Using the table above, and the mean (or volume-weighted average) method we get, for instance, $f_{3} = \frac{L_{1,2} + L_{3,2} + L_{3,3} + L_{4,3} + L_{5,3}}{L_{1,2} + L_{2,2} + L_{3,2} + L_{4,3} + L_{5,2}}$. We can then estimate the cumulative loss at development year 3 for accident year 6 to be $L_{6,2} \times f_{3} = L_{6,3}$ (L6,2 being known).

With development factors through development year 7 (up to $f_7 = \frac{L_{1,7}}{L_{2,7}}$), we get estimated

Estimated Ultimate Losses (to development year 7) = Losses Paid-To-Date $\times \prod_{j}^{7} f_{j}$,

or more precisely, $L_{i,K} = L_{i,K - i + 1} \times \prod_{j = K - i + 2}^{K} f_{j}$, so that, for example with $K = 7$,

$$
L_{5,7} = L_{5,3} \times f_{4} \times f_{5} \times f_{6} \times f_{7}.
$$

The cumulative losses can be regarded as random variables, with the future estimated loss having mean $E[L_{i,j}|L_{i,0}, L_{i,1}, \ldots, L_{i,j-1}] = L_{i,j-1} \times f_j$ and having variance

$Var[L_{i,j}|L_{i,0}, L_{i,1}, \ldots, L_{i,j-1}] = L_{i,j-1} \times \alpha_j^2$, along with the assumption that losses are independent from one accident year (row) to another. These assumptions imply that $L_{i,j} / L_{i,j-1}$ is an unbiased estimate of $f_j$ and also that for any weights

$$
w_{1,j}, \dots, w_{K-j+1,j} \text{ such that } \sum_{i=1}^{K-j+1} w_{i,j} = 1, \text{ the estimate } \widehat{f}_j = \sum_{i=1}^{K-j+1} w_{i,j} \times \frac{L_{i,j}}{L_{i,j-1}}
$$

In the case that $w_{i,j} = \frac{1}{K - j + 1}$, the value of $\widehat{f}_j$ is just the average development factor described above. For instance, the average factor for development year $j = 3$ in the table above is the average

$$
\frac{1}{7 - 3 + 1} \times \left[ \frac{L_{1,3}}{L_{1,2}} + \frac{L_{2,3}}{L_{2,2}} + \frac{L_{3,3}}{L_{3,2}} + \frac{L_{4,3}}{L_{4,2}} + \frac{L_{5,3}}{L_{5,2}} \right] \text{ (note that } K - j + 1 = 7 - 3 + 1 = 5\text{)}.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 494 -->

29.4 Bornhuetter Ferguson Method
479

It can be shown that the variance of the weighted average estimate is minimized if the weights are $w_{i,j} = \frac{L_{i,j}}{\sum_{i=1}^{K-j+1} L_{i,j-1}}$, which results in $\widehat{f}_j = \frac{\sum_{i=1}^{K-j+1} L_{i,j}}{\sum_{i=1}^{K-j+1} L_{i,j-1}}$, and this is the same as the mean development factor for development year $j$.

The “ultimate” development factor from development year $j$ to year $K$ is $f_{j,ult} = f_j \times f_{j+1} \times \cdots \times f_K$, and then $L_{i,K} = L_{i,j} \times f_{j,ult}$ estimates ultimate losses. If we define $r_j = \frac{1}{f_{j,ult}}$, we have $L_{i,j} = r_j \times L_{i,K}$, which we can interpret as an expected value based on the statistical relationship $L_{i,j} = r_j \times L_{i,K} + e_{i,j}$, where $e_{i,j}$ is an error term.

## 29.4 Bornhuetter Ferguson Method

This method combines the Expected Loss Ratio Method with the Chain-Ladder Method. For a particular AY we calculate Estimated Ultimate Losses $_{LR} = \text{Expected Loss Ratio} \times \text{Earned Premium } 29.1$.

This is from the Expected Loss Ratio Method. Then using this value of estimated ultimate losses, we use the $f_{ult}$ factor for that AY from the Chain-Ladder method to get

$$
\text{Estimated Loss Reserve}_{BF} = \text{Estimated Ultimate Losses}_{LR} \times \left(1 - \frac{1}{f_{ult}}\right) \tag{29.6}
$$

It may appear that the Bornhuetter Ferguson method and the Chain-Ladder method will give the same estimated total reserve since Equations 29.5 and 29.6 appear to be identical. The difference between the two equations is that the Estimated Ultimate Losses $_{CL}$ in Equation 29.5 comes from multiplying losses paid-to-date by development factors found in the chain ladder method, but the Estimated Ultimate Losses $_{LR}$ in Equation 29.6 comes from multiplying the expected loss ratio by earned premium. Earned premium is the amount of total premiums collected by an insurance company over a period that have been earned based on the ratio of the time passed on the policies to their effective life. This pro-rated amount of “paid in advance” premiums have been earned and now belong to the insurer.

Example 29.1. Estimate the loss reserve for AY 2015 in Table 29.2 by each of the following methods:

(i) Expected Loss Ratio method, assuming an expected loss ratio of .70, and earned premium of 25,000,

(ii) Chain-Ladder method using average paid loss development factors from Table 29.3,

(iii) Bornhuetter Ferguson method using an expected loss ratio of .70, earned premium of 25,000, and paid loss development factors from Table 29.3.

**Solution.**

(i) $.70 \times 25,000 - 8901 = 8599$.

(ii) $f_{ult} = 1.47489$ so that estimated ultimate reserves are $8901 \times 1.47489 - 8901 = 4227$.

(iii) $.70 \times 25,000 \times \left(1 - \frac{1}{1.47489}\right) = 5635$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 495 -->

Section 29 Short-Term Insurance Loss Reserving

Example 3.2 of the Brown-Lennox text has some features that were not explained earlier in the text. In the Chain-Ladder part of the example, the term ΣIndividual Claim File Estimates (§Paid+Reserves) is given as 500,000, and then the estimated ultimate losses is found by multiplying $\prod f_j = 1.1$ by that value to get 550,000. It is not explained why “Paid+Reserves” needs to be multiplied further by 1.1. In the Bornhuetter Ferguson part of the example, the estimated loss reserves are 49,455 which is added to the “Reserves in Case Files” of 200,000 to get Total Actuarial Reserve of 249,455. In the information given for the example, the Paid+Reserves is 500,000 and the paid-to-date is 300,000 so “reserves” in that expression are 200,000.

Example 3.3 of the text shows that $R_{BF} = \left(1 - \frac{1}{f}\right) \times R_{LR} + \left(\frac{1}{f} \times R_{CL}\right)$. (29.7)

## 29.5 Discounted Reserves

To apply the method of discounted reserves an interest rate would be chosen and then standard present value factors applied to future age-by-age estimate reserve amounts. An assumption of when those future amounts would be paid (mid-year on average, perhaps) would also have to be made. The following example illustrates the discounted reserve method.

## Example 29.2.

A liability insurance policy was issued on January 1, 2018. Expected losses are 5,000,000 with the following expected payment pattern.

|  December 31 of year | 2018 | 2019 | 2020 | 2021 | 2022  |
| --- | --- | --- | --- | --- | --- |
|  Cumulative Percentage Paid | 25% | 50% | 75% | 90% | 100%  |

1,250,000 has been paid as of Dec. 31,2018. Assuming future annual loss payments are made at mid-year, calculate the discounted loss reserve carried by the company as of December 31,2018 using annual effective interest rate 5%

(A) Less than 3,500,000
(B) At least 3,500,000 but less than 3,550,000
(C) At least 3,550,000 but less than 3,600,000
(D) At least 3,600,000 but less than 3,650,000
(E) At least 3,650,000

## Solution.

From the given information 1,250,000 paid to the end of 2018 is 25% of the total, so the total eventually paid is 5,000,000. The incremental amount paid in 2019 and 2020 are both also both 25% of the total of 5,000,000 and so they are both 1,250,000. The incremental amount paid for 2021 is 15% of 5,000,000 which is 750,000 and the incremental amount paid for 2022 is 500,000.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 496 -->

29.6 Additional Notes and Comments On Chapter 3 of the Text
481

Since we are finding the discounted reserve as of the end of 2018, there is no discounting applied to the 1,250,000 paid in 2018. Since loss payments are assumed to be paid at mid-year, the payment of 1,250,000 made for 2019 is discounted for one-half year, and is $1,250,000 \times 1.05^{-.5} = 1,219,875$. The remaining discounted incremental reserves are found in a similar way.

|  Year | Incremental Amount Paid | Discount Factor | Discounted Amount  |
| --- | --- | --- | --- |
|  2018 | 1,250,000 |  | Already Paid  |
|  2019 | 1,250,000 | (1.05)^{-.5} | 1,219,875  |
|  2020 | 1,250,000 | (1.05)^{-1.5} | 1,161,786  |
|  2021 | 750,000 | (1.05)^{-2.5} | 663,878  |
|  2022 | 500,000 | (1.05)^{-3.5} | 421,510  |
|   |  | Total | 3,467,049  |

Answer A

☐

## 29.6 Additional Notes and Comments

### On Chapter 3 of the Text

- incurred claim is paid claim plus reserve estimate, but ultimately incurred loss is equal to paid loss
- salvage and/or subrogation can result in negative development in later development years on a claim file and a final loss development factor of less than one
- development factors for paid losses are generally larger than those for incurred losses
- for a particular pair of successive development years, development factors for all of the accident years should be somewhat consistent - these are the development values in a particular column in the development factor table; for instance, in Table 29.3, looking at column 2/3 we see that the entries are all close to 1.3

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 497 -->

Section 29. Pricing And Reserving Short-term Insurance Loss Reserving

# Section 29 Problem Set

## Pricing And Reserving Short-term Insurance Loss Reserving

1. You are given the following table of data for cumulative loss payments made through development years.

|   | Cumulative Paid Losses  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 1825 | 3249 | 4077 | 5188 | 5730 | 6061 | 5228 | 6348  |
|  2011 | 2157 | 3938 | 5029 | 6312 | 7057 | 7486 | 7674 |   |
|  2012 | 2413 | 4495 | 5938 | 7374 | 8321 | 8823 |  |   |
|  2013 | 2663 | 5051 | 6725 | 8347 | 9462 |  |  |   |
|  2014 | 3004 | 5791 | 7753 | 9589 |  |  |  |   |
|  2015 | 3508 | 6776 | 9201 |  |  |  |  |   |
|  2016 | 4034 | 9885 |  |  |  |  |  |   |
|  2017 | 4401 |  |  |  |  |  |  |   |

Estimate the loss reserve as Dec. 31, 2017 using each of the following.

(a) Average factor model.
(b) A 3-year average factor model.
(c) a mean factor model.
(d) For the average factor model, use annual effective interest rate of 5% to calculate the estimated discounted loss reserve as of Dec. 31, 2017. Assume that loss payments for a particular year are made at mid-year.

2. For a particular accident year you are given the following: Losses paid-to-date = 6000
Loss reserve on the Loss Ratio basis = 1000
Loss reserve on the Bornhuetter Ferguson basis = 1400

(a) Calculate the reserve for that accident year on the Chain-Ladder basis.
(b) Suppose that the reserve values given above assumed a Loss Ratio of 0.70. In each of the following cases recalculate the reserve on each basis

(i) The Loss Ratio is changed to 0.68, but the Earned Premium, Losses paid-to-date and f are unchanged.
(ii) The Earned Premium is decreased by 100, but the Loss Ratio, Losses paid-to-date and f are unchanged.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 498 -->

Section 29 Problem Set
483

3. ☐ You are given the following information on cumulative incurred losses through development years,

|   | Cumulative Incurred Losses |   |   |   |   | Paid to Date  |
| --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  | as of Dec. 31, 2017  |
|  AY \ DY | 0 | 1 | 2 | 3 | 4 |   |
|  2010 | 1825 | 2504 | 2781 | 2920 | 2975 | 2975  |
|  2011 | 2157 | 2809 | 2993 | 3112 | 3140 | 3140  |
|  2012 | 2413 | 2717 | 2950 | 3089 | 3120 | 3120  |
|  2013 | 2663 | 3308 | 3607 | 3727 | 3759 | 3759  |
|  2014 | 3004 | 3794 | 4101 | 4403 |  |   |
|  2015 | 3508 | 4309 | 4641 |  |  |   |
|  2016 | 4034 | 5160 |  |  |  |   |
|  2017 | 4401 |  |  |  |  |   |

Estimate the loss reserve as Dec. 31, 2017 using each of the following.

(a) Average factor model.
(b) A 3-year average factor model.
(c) a mean factor model.

4. ☐ The following information on earned premium, expected loss ratio and paid losses is given.

|  Year | Earned | Expected  |
| --- | --- | --- |
|   | Premium | Loss Ratio  |
|  2013 | 6000 | 0.64  |
|  2014 | 6850 | 0.60  |
|  2015 | 7500 | 0.65  |
|  2016 | 8000 | 0.62  |
|  2017 | 9300 | 0.65  |
|   | Cumulative Paid Losses |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |  |   |
|  Year | 0 | 1 | 2 | 3 | 4  |
|  2013 | 2663 | 3302 | 3578 | 3578 | 3578  |
|  2014 | 3004 | 3716 | 4096 | 4096 |   |
|  2015 | 3508 | 4452 | 4788 |  |   |
|  2016 | 4034 | 4901 |  |  |   |
|  2017 | 4401 |  |  |  |   |

(a) Estimate the total loss reserve at the end of 2017 using the Expected Loss Ratio method.
(b) Using the average factor model with no development past development year 2, calculate the reserve liability at the end of 2017 using the Bornhuetter Ferguson method.
(c) Suppose that each earned premium is increased by 2% and all other information is unchanged. Determine the percentage change in the reserves in parts (a) and (b).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 499 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

5. You are given the following cumulative paid losses triangle:

|   | Cumulative Paid Losses  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |   |
|  Year | 0 | 1 | 2 | 3 | 4  |
|  AY1 | 3000 | 9000 | 13500 | 16800 | 21000  |
|  AY2 | 3900 | 10260 | 16380 | 23400 |   |
|  AY3 | 3570 | 13440 | 21600 |  |   |
|  AY4 | 4680 | 16350 |  |  |   |
|  AY5 | 5700 |  |  |  |   |

(a) Suppose that every entry in Development Column 0 was underreported by a factor of 10%, i.e., the actual values should all be 10% larger than in the table above.

(i) Calculate the change in the total year-end reserve to DY 4 from underreported to properly reported data under the Chain-Ladder method if the average development factors are used.

(ii) Repeat (i) if the mean development factors are used.

(b) Repeat (a) with the 10% underreporting occurring in Development Column 2 instead.

(c) The earned premium and loss ratios for years AY 2 through AY 5 are

|   | AY 2 | AY 3 | AY 4 | AY 5  |
| --- | --- | --- | --- | --- |
|  Earned Premium | 45,000 | 57,660 | 67,637 | 72,924  |
|  Loss Ratio | .65 | .63 | .64 | .67  |

Calculate the total reserve using the Bornhuetter Ferguson method for the original underreported loss data for DY 0 and then the corrected data for DY 0. Assume the $f_{\mathrm{ult}}$ is based on average development factors and that the Earned Premium and Loss Ratios do not change.

6. You are given the following data on incremental accident and development year loss payments and incremental closed claims through development years. Apply the all-years average method to determine the loss reserve on Dec. 31, 2017 as outlined below.

|   | Incremental Paid Losses (1,000's)  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 150 | 190 | 160 | 150 | 130 | 110 | 70 | 50  |
|  2011 | 170 | 210 | 190 | 180 | 150 | 140 | 100 |   |
|  2012 | 200 | 330 | 290 | 260 | 220 | 190 |  |   |
|  2013 | 260 | 400 | 310 | 250 | 200 |  |  |   |
|  2014 | 350 | 500 | 420 | 340 |  |  |  |   |
|  2015 | 480 | 670 | 600 |  |  |  |  |   |
|  2016 | 610 | 900 |  |  |  |  |  |   |
|  2017 | 800 |  |  |  |  |  |  |   |

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 500 -->

Section 29 Problem Set
485

|   | Incremental Closed Claims Through Development Years  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 600 | 300 | 200 | 150 | 100 | 50 | 30 | 20  |
|  2011 | 700 | 350 | 300 | 250 | 150 | 50 | 20 |   |
|  2012 | 800 | 400 | 300 | 200 | 100 | 50 |  |   |
|  2013 | 900 | 450 | 250 | 150 | 100 |  |  |   |
|  2014 | 1000 | 400 | 200 | 100 |  |  |  |   |
|  2015 | 1050 | 450 | 200 |  |  |  |  |   |
|  2016 | 1100 | 500 |  |  |  |  |  |   |
|  2017 | 1150 |  |  |  |  |  |  |   |

(a) Calculate the average development factor table for the cumulative closed claims triangle and estimate the ultimate number of claims for each accident year. Assume a development factor of 1 beyond development year 7.

(b) Calculate the cumulative paid loss per ultimate claims by first calculating the cumulative paid loss table and divide entries by the corresponding ultimate number of claims for that AY. Calculate the average development factors for this table and estimate the future payments per ultimate claim. Assume a development factor of 1 beyond development year 7. Calculate the reserve as of Dec. 31, 2017.

(c) Find average development factors for the cumulative paid loss table found in part (b) and apply the Chain-Ladder method to estimate reserves at Dec. 31, 2017.

(d) Apply the all-years method to determine the estimated reserves as of Dec. 31, 2017 in the following way. For each AY, DY pair, calculate the 'cumulative average paid loss by dividing the cumulative paid loss by the cumulative closed claims for that AY, DY pair (this is the average paid loss for all claims paid to the end of that DY for that particular AY. This is found from the cumulative paid loss triangle and the cumulative closed claims triangle, which can be found from the incremental triangles given at the start of the problem. Calculate the average development factors for that average cumulative loss triangle and find the estimated average cumulative losses for the rest of the triangle. Using the estimated cumulative closed claims for DY 7 found in part (a) and the estimated average cumulate paid losses for DY 7 just found, calculate the estimated ultimate losses and reserves as of Dec. 21, 2017.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 501 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

# Section 29 Problem Set Solutions

1. From the data set we calculate the table of successive development factors.

|  Accident | Ratio of Successive Development Years  |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1/0 | 2/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
|  2010 | 1.780 | 1.255 | 1.273 | 1.104 | 1.058 | 1.028 | 1.019  |
|  2011 | 1.826 | 1.277 | 1.255 | 1.118 | 1.061 | 1.025 |   |
|  2012 | 1.863 | 1.321 | 1.242 | 1.128 | 1.060 |  |   |
|  2013 | 1.897 | 1.331 | 1.241 | 1.134 |  |  |   |
|  2014 | 1.928 | 1.339 | 1.237 |  |  |  |   |
|  2015 | 1.932 | 1.358 |  |  |  |  |   |
|  2016 | 2.450 |  |  |  |  |  |   |
|  Avg | 1.954 | 1.314 | 1.249 | 1.121 | 1.060 | 1.026 | 1.019  |
|  3-yr Avg | 2.103 | 1.343 | 1.240 | 1.127 | 1.060 | 1.026 | 1.019  |
|  Mean | 1.999 | 1.322 | 1.247 | 1.123 | 1.060 | 1.026 | 1.019  |

The development tables we get are:

(a)

|  Accident | Development Table (Average) |   |   |   |   |   |   | Est. Ult | Paid | Est Res  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7 |  | to Date |   |
|  2011 |  |  |  |  |  |  | 7822 | 7822 | 7674 | 148  |
|  2012 |  |  |  |  |  | 9055 | 9230 | 9230 | 8823 | 407  |
|  2013 |  |  |  |  | 10026 | 10290 | 10489 | 10489 | 9462 | 1027  |
|  2014 |  |  |  | 10750 | 11392 | 11691 | 11917 | 11917 | 9589 | 2328  |
|  2015 |  |  | 11497 | 12889 | 13658 | 14017 | 14287 | 14287 | 9201 | 5086  |
|  2016 |  | 12984 | 16223 | 18188 | 19273 | 19781 | 20162 | 20162 | 9885 | 10277  |
|  2017 | 8598 | 11293 | 14111 | 15820 | 16763 | 17205 | 17536 | 17536 | 4401 | 13135  |
|  Total Loss Reserve |   |   |   |   |   |   |   | 91442 | 59035 | 32407  |

(b)

|  Accident | Development Table (3 Year Average) |   |   |   |   |   |   | Est. Ult | Paid | Est Res  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7 |  | to Date |   |
|  2011 |  |  |  |  |  |  | 7822 | 7822 | 7674 | 148  |
|  2012 |  |  |  |  |  | 9055 | 9230 | 9230 | 8823 | 407  |
|  2013 |  |  |  |  | 10026 | 10290 | 10489 | 10489 | 9462 | 1027  |
|  2014 |  |  |  | 10750 | 11392 | 11691 | 11917 | 11917 | 9589 | 2328  |
|  2015 |  |  | 11497 | 12889 | 13658 | 14017 | 14287 | 14287 | 9201 | 5086  |
|  2016 |  | 12985 | 16223 | 18188 | 19273 | 19781 | 20162 | 20162 | 9885 | 10277  |
|  2017 | 8598 | 11293 | 14111 | 15820 | 16763 | 17205 | 17536 | 17536 | 4401 | 13135  |
|  Total Loss Reserve |   |   |   |   |   |   |   | 93565 | 59035 | 34530  |

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 502 -->

Section 29 Problem Set Solutions
487

(c)

|  Accident | Development Table (mean) |   |   |   |   |   |   | Est. Ult | Paid | Est Res  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7 |  | to Date |   |
|  2011 |  |  |  |  |  |  | 7822 | 7822 | 7674 | 148  |
|  2012 |  |  |  |  |  | 9055 | 9230 | 9230 | 8823 | 407  |
|  2013 |  |  |  |  | 10028 | 10290 | 10489 | 10489 | 9462 | 1027  |
|  2014 |  |  |  | 10769 | 11413 | 11712 | 11937 | 11937 | 9589 | 2348  |
|  2015 |  |  | 11472 | 12884 | 13654 | 14012 | 14282 | 14282 | 9201 | 5081  |
|  2016 |  | 13064 | 16289 | 18293 | 19387 | 19895 | 20278 | 20278 | 9885 | 10393  |
|  2017 | 8797 | 11626 | 14496 | 16279 | 17253 | 17705 | 18046 | 18046 | 4401 | 13645  |
|  Total Loss Reserve |   |   |   |   |   |   |   | 92084 | 59035 | 33049  |

(d) From the estimated development table based on the average development factors (part (a)) we find the table of estimated undiscounted incremental loss payments (below). The entries are found as follows. The 4197 entry in AY 2017, DY 1 is $8598 - 4401 = 4197$. This is the AY 2017, DY 1 entry in the table in the solution to part (a) above minus the known loss payment in AY 2017, DY 0 (from the original table in the statement of the problem. As another example, the AY 2014, DY 6 entry of 300 is $11,691 - 11,392 = 299$ (the Excel calculation accuracy was to more decimals, so the more accurate value is 300). This is DY 6 minus DY 5 entry for AY 2014 in the table in the solution to part (a) above. The full table follows.

|  Undiscounted Incremental Accident Development Table (Average)  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2011 |  |  |  |  |  |  | 148  |
|  2012 |  |  |  |  |  | 232 | 174  |
|  2013 |  |  |  |  | 564 | 264 | 198  |
|  2014 |  |  |  | 1161 | 641 | 300 | 225  |
|  2015 |  |  | 2296 | 1393 | 769 | 360 | 270  |
|  2016 |  | 3099 | 3239 | 1965 | 1085 | 508 | 381  |
|  2017 | 4197 | 2695 | 2818 | 1709 | 943 | 441 | 332  |

To get the discounted table we are assuming that payments are at mid-year. We discount back to Dec. 31, 2017 as follows. The AY 2017, DY 1 entry of 4197 in the table above is the estimate for loss paid in 2018. Since this is at mid-year, it is discounted (divided) by a factor of $(1.05)^{.5}$ to get a discounted value of $\frac{4197}{(1.05)^{.5}} = 4096$. The AY 2016, DY 2 entry in the table above is the estimated loss payment for 2 years after 2016, which is 2018, therefore we use the same discount factor of $(1.05)^{.5}$ to discount back to Dec. 31, 2017. This is true for every entry as we move of the diagonal (AY decreases by 1 and DY increases by 1, so the payment time is still mid-year 2018).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 503 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

For the AY 2017, DY 2 entry, the estimated loss payment of 2695 occurs at mid-year 2019, so it will be discounted for 1.5 years to give a discounted value of $\frac{2695}{(1.05)^{1.5}} = 2505$, which is the AY 2017, DY 2 entry in the discounted loss payment table that follows. Entries moving diagonally up and to the right from AY 2017, DY 2 all represent estimated payments a mid-year 2019 and so have the same discount factor of $(1.05)^{1.5}$.

The rest of the table is found in a similar way. The sum across each AY year row gives the discounted reserve for that AY and the sum of those gives the total discounted reserve as of Dec. 31, 2017.

|  Discounted Incremental Accident Development Table (Average)  |   |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7 |   |
|  2011 |  |  |  |  |  |  | 144 | 144  |
|  2012 |  |  |  |  |  | 227 | 162 | 389  |
|  2013 |  |  |  |  | 551 | 245 | 176 | 972  |
|  2014 |  |  |  | 1133 | 596 | 266 | 190 | 2185  |
|  2015 |  |  | 2240 | 1294 | 680 | 303 | 217 | 4735  |
|  2016 |  | 3024 | 3011 | 1739 | 914 | 407 | 291 | 9388  |
|  2017 | 4096 | 2505 | 2494 | 1441 | 757 | 338 | 241 | 11872  |
|  Total Discounted Loss Reserve |   |   |   |   |   |  |  | 29683.9  |

2. (a) Chain-Ladder reserve = (Losses paid-to-date) × (f - 1) = 6000 × (f - 1)

Loss Ratio reserve = (Earned Premium) × (Loss Ratio) - Losses paid-to-date

$$
= (\text{Earned Premium}) \times (\text{Loss Ratio}) - 6000 = 1000
$$

given Bornhuetter Ferguson reserve = (Earned Premium) × (Loss Ratio) × $\left(1 - \frac{1}{f}\right)$

$$
= 1400.
$$

From this we get (Earned Premium) × (Loss Ratio) = 7000, and then

$1 - \frac{1}{f} = \frac{1400}{7000}$, from which we get $f = 1.25$.

The Chain-Ladder reserve is (Losses paid-to-date) × (f - 1) = 6000 × .25 = 1500.

(b) (i) We were originally given (Earned Premium) × (Loss Ratio) = 7000. Since we had a Loss Ratio of 0.70, it follows that Earned Premium = 10,000. If the Loss Ratio is changed to 0.58, then

(Earned Premium) × (Loss Ratio) = 10,000 × .68 = 6800.

Loss Ratio Method Reserve = 6800 - 6000 = 800.

Chain-Ladder Reserve is unchanged at 1500 (since $f$ is unchanged).

Bornhuetter Ferguson reserve is $6800 \times .2 = 1360$.

(ii) Loss Ratio remains at 0.70 and Earned Premium is changed to 9900. Then

(Earned Premium) × (Loss Ratio) = 9900 × 0.70 = 6930.

Loss Ratio Method Reserve = 6930 - 6000 = 930.

Chain-Ladder Reserve is unchanged at 1500 (since $f$ is unchanged).

Bornhuetter Ferguson reserve is $6930 \times .2 = 1386$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 504 -->

Section 29 Problem Set Solutions
489

3. From the data set we calculate the table of successive development factors.

|  Accident | Ratio of Successive Development Years  |   |   |   |
| --- | --- | --- | --- | --- |
|  Year | 1/0 | 2/1 | 3/2 | 4/3  |
|  2010 | 1.372 | 1.111 | 1.050 | 1.019  |
|  2011 | 1.302 | 1.066 | 1.040 | 1.009  |
|  2012 | 1.126 | 1.086 | 1.047 | 1.010  |
|  2013 | 1.242 | 1.090 | 1.033 | 1.009  |
|  2014 | 1.263 | 1.081 | 1.074 |   |
|  2015 | 1.228 | 1.077 |  |   |
|  2016 | 1.279 |  |  |   |
|  Avg | 1.259 | 1.085 | 1.049 | 1.012  |
|  3-yr Avg | 1.257 | 1.083 | 1.051 | 1.009  |
|  Mean | 1.255 | 1.084 | 1.050 | 1.011  |

The development tables are:

(a) Average:

|  Accident | Development Table (Average) |   |   |   | Est. Ult | Paid | Est Res  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | to Date | to Date |   |
|  2014 |  |  |  | 4451 | 4454 | 4403 | 51  |
|  2015 |  |  | 4867 | 4924 | 4924 | 4641 | 283  |
|  2016 |  | 5599 | 5872 | 5940 | 5940 | 5160 | 780  |
|  2017 | 5541 | 6012 | 6305 | 6378 | 6378 | 4401 | 1977  |
|  Total Discounted Loss Reserve |   |   |   |   |  |  | 3091  |

(b) 3 Year Average:

|  Accident | Development Table (3 Year Average) |   |   |   | Est. Ult | Paid | Est Res  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | to Date | to Date |   |
|  2014 |  |  |  | 4444 | 4444 | 4403 | 41  |
|  2015 |  |  | 4879 | 4924 | 4924 | 4641 | 283  |
|  2016 |  | 5587 | 5874 | 5928 | 5928 | 5160 | 768  |
|  2017 | 5531 | 5989 | 6297 | 6355 | 6355 | 4401 | 1954  |
|  Total Discounted Loss Reserve |   |   |   |   |  |  | 3046  |

(c) Mean:

|  Accident | Development Table (Mean) |   |   |   | Est. Ult | Paid | Est Res  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Year | 1 | 2 | 3 | 4 | to Date | to Date |   |
|  2014 |  |  |  | 4453 | 4453 | 4403 | 50  |
|  2015 |  |  | 4872 | 4928 | 4928 | 4641 | 287  |
|  2016 |  | 5593 | 5872 | 5939 | 5939 | 5160 | 779  |
|  2017 | 5523 | 5986 | 6285 | 6385 | 6356 | 4401 | 1955  |
|  Total Discounted Loss Reserve |   |   |   |   |  |  | 3017  |

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 505 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

4. (a) Reserves for successive years starting are

2013: $6000 \times .64 - 3578 = 262$

2014: $6850 \times .6 - 4096 = 14$

2015: $7500 \times .65 - 4788 = 87$

2016: $8000 \times .62 - 4901 = 59$

2017: $9300 \times .65 - 4401 = 1644$

Total reserve is 2066.

(b) The B-F reserve is $ELR \times EP \times \left(1 - \frac{1}{f_{ult}}\right)$.

For each of development years 2, 3 and 4, we have development factor of 1. Therefore, for AY 2013, 2014 and 2015 we have $f_{ult} = 1$, and the B-H reserve is 0 for those AY's. The following is the table to determine the average development factors.

|  Accident | Ratio of Successive Development Years  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Year | 1/0 | 2/1 | 3/2 | 4/3 | 5/4  |
|  2013 | 1.240 | 1.084 |  |  |   |
|  2014 | 1.237 | 1.102 |  |  |   |
|  2015 | 1.269 | 1.075 |  |  |   |
|  2016 | 1.215 |  |  |  |   |
|  Avg | 1.240 | 1.087 | 1 | 1 | 1  |

For AY 2016 we have $f_{ult} = 1.087$ and for AY 2017 we have $f_{ult} = 1.240 \times 1.087 = 1.348$. The Dec. 31, 2017 B-H reserve for AY 2016 is $.62 \times 8000 \times \left(1 - \frac{1}{1.087}\right) = 397$ and for 2017 it is $.65 \times 9300 \times \left(1 - \frac{1}{1.348}\right) = 1561$.

(c) The 2013 to 2017 reserves in part (a) are increased by

$.02 \times (6000 \times .64 + 6850 \times .6 + 7500 \times .65 + 8000 \times .62 + 9300 \times .65) = 477$, which is a $23\%$ increase over the original reserve value of 2066.

The reserves in (b) are increased by $2\%$.

5. (a) (i) With the original losses in DY 0, the development factors are

|   | 1/0 | 2/1 | 3/2 | 4/3  |
| --- | --- | --- | --- | --- |
|  Avg | 3.22227 | 1.56788 | 1.33651 | 1.25  |
|  Mean | 3.23762 | 1.57431 | 1.34538 | 1.25  |

and with the losses increased in the DY 0 column by $10\%$ the development factors are

|  Avg | 2.92933 | 1.56788 | 1.33651 | 1.25  |
| --- | --- | --- | --- | --- |
|  Mean | 2.94329 | 1.57431 | 1.34538 | 1.25  |

General reasoning would suggest that the 1/0 entries in the first table are 1.1 times larger than those in the second table and development factors of 2/1, 3/2 and 4/3 are unchanged.

The original estimated loss table for the average method is

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 506 -->

Section 29 Problem Set Solutions
491

|   | Cumulative Paid Losses  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |  |   |
|  Year | 0 | 1 | 2 | 3 | 4  |
|  AY1 | 3000 | 9000 | 13500 | 16800 | 21000  |
|  AY2 | 3900 | 10260 | 16380 | 23400 | 29250  |
|  AY3 | 3570 | 13340 | 21600 | 28868.6 | 36085.7  |
|  AY4 | 5700 | 16350 | 25634.8 | 34261.1 | 42826.4  |
|  AY5 |  | 18366.9 | 28797.1 | 38487.5 | 48109.4  |

The revised table based on the 10% increase in the DY 0 column is

|   | Cumulative Paid Losses  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |   |
|  Year | 0 | 1 | 2 | 3 | 4  |
|  AY1 | 3000 | 9000 | 13500 | 16800 | 21000  |
|  AY2 | 4290 | 10260 | 16380 | 23400 | 29250  |
|  AY3 | 3927 | 13340 | 21600 | 28868.6 | 36085.7  |
|  AY4 | 5148 | 16350 | 25634.8 | 34261.1 | 42826.4  |
|  AY5 | 6270 | 18366.9 | 28797.1 | 38487.5 | 48109.4  |

Again, by general reasoning it should be expected that the DY 4 column will be the same before and after the 10% adjustment. This is clear for AY 1 to AY 4 since the development factor is only change for the 1/0 development. But also, the 10% increase in the DY 0 column is exactly cancelled by the 10% decrease in the average factor for 1/0. The only AY for which the reserve will change is AY 5, since the paid-to-date losses are 6270 instead of 5700, so that the reserve will drop by 570. A very similar result will occur for case (ii), the mean development factor method.

(b) As a result of the 1.1 increase and decrease in the development factors for 2/1 and 3/2, the DY 4 column is unchanged from the original in both (i) and (ii). The reserve will change as a result of the change in paid-to-date losses. The change will occur for AY 3, DY 2. Instead of the original paid-to date loss of 21,600, it will be 10% higher at 23,760, and the reserve will decrease by 2160.

(c) The B-F reserve for a particular AY is Est. Ult. Loss × $\left(1 - \frac{1}{f_{ult}}\right)$, where Est. Ult. Loss = Earned Prem. × Loss Ratio. Since there are no changes in the Earned Premium and Loss Ratios, the Estimated Ultimate Losses are the unchanged for each AY. Also, the only change in development factors occurs in the 1/0 factor $f_1$, which changes from 3.22227 based on original data to 2.92933 based on updated data. The $f_{ult}$ for AY 2, AY 3 and AY 4 are unchanged as they do not involve $f_1$, so there is no change in the B-F reserve for AY 2, AY 3 or AY 4. The $f_{ult}$ for AY 5 is $f_1 \times f_2 \times f_3 \times f_4$, which is

$3.22227 \times 1.56788 \times 1.33651 \times 1.25 = 8.44025$ based on original data, and is

$2.92933 \times 1.56788 \times 1.33651 \times 1.25 = 7.67295$ based on updated data.

The B-F reserve for AY 5 based on original data is $72,924 \times .67 \times \left(1 - \frac{1}{8.44025}\right) = 43,070$, and based on updated data it is $72,924 \times .67 \times \left(1 - \frac{1}{7.67295}\right) = 42,491$. The reserve decreases by 579.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 507 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

6. (a) Average development factor table:

|   | Development Factors for Closed Claims  |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |   |
|  Year | 1/0 | 2/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
|  2010 | 1.500 | 1.222 | 1.136 | 1.080 | 1.037 | 1.021 | 1.014  |
|  2011 | 1.500 | 1.286 | 1.185 | 1.094 | 1.029 | 1.011 |   |
|  2012 | 1.500 | 1.250 | 1.133 | 1.059 | 1.028 |  |   |
|  2013 | 1.500 | 1.185 | 1.094 | 1.057 |  |  |   |
|  2014 | 1.400 | 1.143 | 1.063 |  |  |  |   |
|  2015 | 1.429 | 1.133 |  |  |  |  |   |
|  2016 | 1.455 |  |  |  |  |  |   |
|  Average | 1.469 | 1.203 | 1.122 | 1.072 | 1.031 | 1.016 | 1.014  |

Cumulative closed claims table based on average method:

|   | Cumulative Closed Claims Through Development Years |   |   |   |   |   |   | EU  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  AY \ DY | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 600 | 900 | 1100 | 1250 | 1350 | 1400 | 1430 | 1450  |
|  2011 | 700 | 1050 | 1350 | 1600 | 1750 | 1800 | 1820 | 1845.45  |
|  2012 | 800 | 1200 | 1500 | 1700 | 1800 | 1850 | 1880.1 | 1875.87  |
|  2013 | 900 | 1350 | 1600 | 1750 | 1850 | 1907.59 | 1938.62 | 1965.75  |
|  2014 | 1000 | 1400 | 1600 | 1700 | 1823.129 | 1879.88 | 1910.47 | 1937.19  |
|  2015 | 1050 | 1500 | 1700 | 1907.78 | 2045.964 | 2109.65 | 2143.98 | 2173.96  |
|  2016 | 1100 | 1600 | 1925.15 | 2160.45 | 2316.934 | 2389.06 | 2427.93 | 2461.88  |
|  2017 | 1150 | 1689.37 | 2032.68 | 2281.13 | 2446.348 | 2522.5 | 2563.54 | 2599.39  |
|  Year | 2010 | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Estimated Ultimate Number of Claims | 1450 | 1845 | 1876 | 1966 | 1937 | 2174 | 2462 | 2599  |

(b) Cumulative paid loss table:

|   | Cumulative Paid Losses (1,000's)  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 150 | 340 | 500 | 650 | 780 | 890 | 960 | 1010  |
|  2011 | 170 | 380 | 570 | 750 | 900 | 1040 | 1140 |   |
|  2012 | 200 | 530 | 820 | 1060 | 1280 | 1470 |  |   |
|  2013 | 260 | 660 | 970 | 1220 | 1420 |  |  |   |
|  2014 | 350 | 850 | 1270 | 1610 |  |  |  |   |
|  2015 | 480 | 1150 | 1750 |  |  |  |  |   |
|  2016 | 610 | 1510 |  |  |  |  |  |   |
|  2017 | 800 |  |  |  |  |  |  |   |

Payment per claim table based on cumulative closed claims and payments:

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 508 -->

Section 29 Problem Set Solutions
493

|   | Payment Per Ultimate Claim Through Development Year  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 103.448 | 234.483 | 344.828 | 448.276 | 537.931 | 613.793 | 662.069 | 696.552  |
|  2011 | 92.1182 | 205.911 | 308.867 | 406.404 | 487.6847 | 563.547 | 617.734 |   |
|  2012 | 106.617 | 282.535 | 437.13 | 565.07 | 682.3486 | 783.635 |  |   |
|  2013 | 132.266 | 335.752 | 493.453 | 620.632 | 722.375 |  |  |   |
|  2014 | 180.674 | 438.781 | 655.59 | 831.102 |  |  |  |   |
|  2015 | 220.795 | 528.988 | 804.982 |  |  |  |  |   |
|  2016 | 247.778 | 613.351 |  |  |  |  |  |   |
|  2017 | 307.764 |  |  |  |  |  |  |   |

Entries in this table are not in 1,000's. For instance the AY 2010, DY 0 entry is $\frac{150,000}{1450} = 103.448$.

Note that this is the "average payment" in AY 201, DY per ultimate number of claims. The average development factors for the previous table are:

|   | Payment Per Ultimate Claim Development Factors  |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |   |
|  Year | 1/0 | 2/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
|  2010 | 2.267 | 1.471 | 1.300 | 1.200 | 1.141 | 1.079 | 1.052  |
|  2011 | 2.235 | 1.500 | 1.316 | 1.200 | 1.156 | 1.096 |   |
|  2012 | 2.650 | 1.547 | 1.293 | 1.208 | 1.148 |  |   |
|  2013 | 2.538 | 1.470 | 1.258 | 1.164 |  |  |   |
|  2014 | 2.428 | 1.494 | 1.268 |  |  |  |   |
|  2015 | 2.396 | 1.522 |  |  |  |  |   |
|  2016 | 2.475 |  |  |  |  |  |   |
|  Average | 2.427 | 1.501 | 1.287 | 1.193 | 1.148 | 1.087 | 1.052  |

Estimated (boldface below diagonal) payment per ultimate claims:

|   | Payment Per Ultimate Claim Through Development Year  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2011 | 92.1182 | 205.911 | 308.867 | 406.404 | 487.6847 | 563.547 | 617.734 | 649.908  |
|  2012 | 106.617 | 282.535 | 437.13 | 565.07 | 682.3486 | 783.635 | 852.127 | 896.508  |
|  2013 | 132.266 | 335.752 | 493.453 | 620.632 | 722.375 | 829.532 | 902.035 | 949.016  |
|  2014 | 180.674 | 438.781 | 655.59 | 831.102 | 991.3973 | 1138.46 | 1237.97 | 1302.44  |
|  2015 | 220.795 | 528.988 | 804.982 | 1035.84 | 1235.621 | 1418.91 | 1542.93 | 1623.29  |
|  2016 | 247.778 | 613.351 | 920.366 | 1184.31 | 1412.731 | 1622.29 | 1764.09 | 1855.97  |
|  2017 | 307.764 | 746.998 | 1120.91 | 1442.37 | 1720.558 | 1975.78 | 2148.47 | 2260.37  |

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 509 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

Reserve calculation results in a reserve of 11,543,450:

|   | Paid to | Ultimate | Liability | Ultimate | Reserve  |
| --- | --- | --- | --- | --- | --- |
|  Accident | date per | loss per | per claim | Number | for Year  |
|  Year | ultimate | claim |  | of Claims | 1000's  |
|  2010 | 696.552 | 696.552 | 0 | 1450 | 0  |
|  2011 | 617.734 | 649.908 | 32.1736 | 1845.45 | 59.375  |
|  2012 | 783.635 | 896.508 | 112.873 | 1875.87 | 211.7363  |
|  2013 | 722.375 | 949.016 | 226.641 | 1965.74 | 445.5172  |
|  2014 | 831.102 | 1302.44 | 471.34 | 1937.19 | 913.0743  |
|  2015 | 804.102 | 1623.29 | 818.308 | 2173.96 | 1778.97  |
|  2016 | 613351 | 1855.97 | 1242.62 | 2461.88 | 3059.176  |
|  2017 | 307.764 | 2260.37 | 1952.61 | 2599.39 | 5075.601  |
|  Total Reserve |   |   |   |  | 11543.45  |

(c) Development factors for cumulative paid losses:

|   | Development Factors for Cumulative Paid Losses  |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |   |
|  Year | 1/0 | 2/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
|  2010 | 2.267 | 1.471 | 1.300 | 1.200 | 1.141 | 1.079 | 1.052  |
|  2011 | 2.235 | 1.500 | 1.316 | 1.200 | 1.156 | 1.096 |   |
|  2012 | 2.650 | 1.547 | 1.293 | 1.208 | 1.148 |  |   |
|  2013 | 2.538 | 1.470 | 1.258 | 1.164 |  |  |   |
|  2014 | 2.429 | 1.494 | 1.268 |  |  |  |   |
|  2015 | 2.396 | 1.522 |  |  |  |  |   |
|  2016 | 2.475 |  |  |  |  |  |   |
|  Average | 2.427 | 1.501 | 1.287 | 1.193 | 1.087 | 1.148 | 1.052  |

Estimated cumulative paid losses and reserves:

|   | Cumulative Paid Losses (1,000's)  |   |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |  | Reserve  |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |   |
|  2010 | 150 | 340 | 500 | 650 | 780 | 890 | 960 | 1010 | 0  |
|  2011 | 170 | 380 | 570 | 750 | 900 | 1040 | 1140 | 1199.38 | 59.375  |
|  2012 | 200 | 530 | 820 | 1060 | 1280 | 1470 | 1598.48 | 1681.74 | 211.7363  |
|  2013 | 260 | 660 | 970 | 1220 | 1420 | 1630.64 | 1773.16 | 1865.52 | 445.5172  |
|  2014 | 350 | 850 | 1270 | 1610 | 1920.521 | 2205.41 | 2398.17 | 2523.07 | 913.0743  |
|  2015 | 480 | 1150 | 1750 | 2251.87 | 2686.192 | 3084.66 | 3354.27 | 3528.97 | 1778.97  |
|  2016 | 610 | 1510 | 2265.83 | 2915.64 | 3477.979 | 3993.9 | 4342.98 | 4569.18 | 3059.176  |
|  2017 | 800 | 1941.74 | 2913.68 | 3749.28 | 4472.408 | 5135.84 | 5584.73 | 5875.6 | 5075.601  |
|  Total Reserve |   |   |   |   |   |   |  |  | 11543.45  |

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 510 -->

Section 29 Problem Set Solutions
495

The reserves are 11,543,450, which is identical to the reserves found in part (b). It is no coincidence that this is the case. What has happened is that the entries across the row for a particular year in the payment per claim table in (b) is equal to the corresponding entry in the row for that year in the cumulative paid losses table in (c) divided by the estimated ultimate number of claims for that year found in part (a). For instance for 2014, if we divide each of the first three entries by 1937.19, which is the estimated ultimate number of claims for 2014 (and multiply by 1000), we get

$$
1000 \times \frac{350}{1937.19} = 180.67,1000 \times \frac{8500}{1937.17} = 438.78,1000 \times \frac{1270}{1937.17} = 655.59.
$$

It follows that the development factor table will be identical for each of those tables, and the estimates produced by those development factors will be identical. The method in (b) is the same as the Chain Ladder method and the information on the number of claims is irrelevant. This problem was fashioned after Exercise 3.10 in the text, but this equivalence was not mentioned in the text solution to that problem in the text. Another point to note is that the method in text Exercise 3.10 is not the same as the example given at the start of Section 3.6.5 in the text. In that example, a table is calculated of cumulative loss payments divided by cumulative closed claim numbers for each AY, DY (Table 3.10 in the text).

(d) The cumulative paid loss table is found at the start of the solution to part (b) above. The cumulative closed claims table is the non-bold part of the second table in the solution to part (a) above. We divide entry by entry to get

|   | Average Cumulative Paid Losses  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 250 | 377.778 | 454.545 | 520 | 577.778 | 635.714 | 671.329 | 696.552  |
|  2011 | 242.857 | 361.905 | 422.222 | 468.75 | 514.286 | 577.778 | 626.374 |   |
|  2012 | 250 | 441.667 | 546.667 | 623.529 | 711.111 | 794.595 |  |   |
|  2013 | 288.889 | 488.889 | 606.25 | 697.143 | 767.568 |  |  |   |
|  2014 | 350 | 607.143 | 793.75 | 947.059 |  |  |  |   |
|  2015 | 457.143 | 766.667 | 1029.41 |  |  |  |  |   |
|  2016 | 554.545 | 943.75 |  |  |  |  |  |   |
|  2017 | 695.652 |  |  |  |  |  |  |   |

The development factor table from this table with average development factor at the bottom is

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 511 -->

Section 29 Pricing And Reserving Short-term Insurance Loss Reserving

|   | Average Cumulative Paid Losses Development Factors  |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |   |
|  Year | 1/0 | 2/1 | 3/2 | 4/3 | 5/4 | 6/5 | 7/6  |
|  2010 | 1.511 | 1.203 | 1.144 | 1.111 | 1.100 | 1.056 | 1.038  |
|  2011 | 1.490 | 1.167 | 1.110 | 1.097 | 1.123 | 1.084 |   |
|  2012 | 1.767 | 1.238 | 1.141 | 1.140 | 1.117 |  |   |
|  2013 | 1.692 | 1.240 | 1.150 | 1.101 |  |  |   |
|  2014 | 1.735 | 1.307 | 1.193 |  |  |  |   |
|  2015 | 1.677 | 1.343 |  |  |  |  |   |
|  2016 | 1.702 |  |  |  |  |  |   |
|  Average | 1.653 | 1.250 | 1.148 | 1.112 | 1.114 | 1.070 | 1.038  |

Applying the average development factors gives the estimate average cumulative paid losses:

|   | Average Cumulative Paid Losses  |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Accident | Development Year |   |   |   |  |  |  |   |
|  Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7  |
|  2010 | 250 | 377.778 | 454.545 | 520 | 577.778 | 635.714 | 671.329 | 696.552  |
|  2011 | 242.857 | 361.905 | 422.222 | 468.75 | 514.286 | 577.778 | 626.374 | 649.908  |
|  2012 | 250 | 441.667 | 546.667 | 623.529 | 711.111 | 794.595 | 850.268 | 882.214  |
|  2013 | 288.889 | 488.889 | 606.25 | 697.143 | 767.568 | 854.848 | 914.743 | 949.112  |
|  2014 | 350 | 607.143 | 793.75 | 947.059 | 1053.54 | 1173.34 | 1255.55 | 1302.72  |
|  2015 | 457.143 | 766.667 | 1029.41 | 1181.33 | 1314.15 | 1463.58 | 1566.13 | 1624.97  |
|  2016 | 554.545 | 943.75 | 1179.33 | 1353.37 | 1505.53 | 1676.73 | 1794.73 | 1861.62  |
|  2017 | 695.652 | 1150.2 | 1437.32 | 1649.43 | 1834.88 | 2043.52 | 2186.7 | 2268.86  |

The estimated ultimate loss for a particular AY is the DY 7 entry for that AY multiplied by the DY 7 entry from the cumulative closed claims table. For instance for AY 2014, the estimated ultimate loss is $1032.72 \times 1937 = 2,523,370$ (entered as 2524.37 in 1000's in the following table). The reserve for that year is, as usual, the estimated ultimate loss minus the losses paid to date (found in the cumulative paid loss table). The resulting reserve is 11,556,200.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 512 -->

Section 29 Problem Set Solutions
497

|  Accident Year | Est. Avg. Ult Cumulative Loss |  | Est. Avg Ult. Closed Claims |  | Est. Ult. Loss 1000's | Paid to Date 1000's | Reserve  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  2010 | 696.522 |  | 1450 |  | 1010 |  |   |
|  2011 | 649.908 |  | 1845 |  | 1199.08 | 1140 | 59.0796  |
|  2012 | 882.214 |  | 1876 |  | 1655.03 | 1470 | 185.034  |
|  2013 | 949.112 |  | 1966 |  | 1865.95 | 1420 | 445.953  |
|  2014 | 1302.72 |  | 1937 |  | 2523.37 | 1610 | 913.372  |
|  2015 | 1624.97 |  | 2174 |  | 3532.68 | 1750 | 1782.68  |
|  2016 | 1861.62 |  | 2462 |  | 4583.31 | 1510 | 3073.31  |
|  2017 | 2268.86 |  | 2599 |  | 5896.77 | 800 | 5096.77  |
|   |  |  |  |  |  |  | 11556.2  |

![img-0.jpeg](_assets/Section 29 Short-Term Insurance Loss Reserving/p512-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 513 -->

^{}[]



<!-- page 514 -->

#

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #actexstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION:

Which car is often called the first muscle car?

Answer: The Pontiac GTO

![img-1.jpeg](_assets/Section 29 Short-Term Insurance Loss Reserving/p514-i0-img-1.jpeg)

#

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 515 -->

^{}[]
