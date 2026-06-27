<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 15 Additional Policy Adjustments -->



<!-- page 242 -->

# Section 15

## Additional Policy Adjustments

The material in this section relates to “Loss Models”, Section 8.3 and 8.5

The suggested time for this section is 1-2 hours.

### 15.1 Coinsurance and Copay

Coinsurance is also referred to as *proportional insurance*. Coinsurance is defined in terms of a *coinsurance factor*, which is a number $\alpha$, $0 < \alpha < 1$. The usual way in which a coinsurance factor is applied is to first apply any maximum covered loss and deductible on the insurance policy, and then the insurer pays proportion $\alpha$ of the amount resulting after applying those adjustments.

Maximum covered loss $u$ in combination with policy deductible $d < u$ and coinsurance factor $\alpha$ (policy limit $\alpha(u - d)$)

If the policy has deductible $d$ and maximum covered loss $u$ and a coinsurance factor $\alpha$,

the amount paid by the insurer (the cost per loss) is
$$
\begin{cases}
0 &amp; \text{if } X \leq d \\
\alpha(X - d) &amp; \text{if } d < X \leq u \\
\alpha(u - d) &amp; \text{if } X > u
\end{cases}
\tag{15.1}
$$

The maximum amount paid by the insurer (the policy limit) is $\alpha(u - d)$.

With coinsurance, the amount paid by the insurer is $\alpha$ multiplied by the amount that would have been paid by the insurer without coinsurance. The expected values of $Y_L$ and $Y_P$ after coinsurance are equal to $\alpha$ multiplied by those expected values before coinsurance, and the variances after coinsurance are equal to $\alpha^2$ multiplied by the variances before coinsurance.

Expected cost per loss
$$
ECL = E[Y_L] = \alpha \times (E[X \wedge u] - E[X \wedge d]) = \alpha \times \int_d^u [1 - F_X(x)] dx
\tag{15.2}
$$

Expected cost per payment
$$
ECP = E[Y_P] = \frac{E[Y_L]}{1 - F_X(d)} = \frac{\alpha \times (E[X \wedge u] - E[X \wedge d])}{1 - F_X(d)}
\tag{15.3}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 243 -->

228
Section 15 Additional Policy Adjustments

## Copay

- If an insurance loss amount is above the amount of the deductible, the copay amount is a specific dollar amount paid by the insured, with the insurer paying the rest of the loss. Deductible and copay differ in that, particularly for health insurance, there may be an annual deductible that applies to the sum of all loss amounts for the year. Once that deductible is exceeded by annual losses, the copay dollar amount would be paid for each additional individual loss during the year.

The following example illustrates the differences between coinsurance and copay.

### Example 15.1.

Determine the amount paid by the insurer for each of the following partial insurance coverages.

(a) A loss of 1000 occurs on a policy.

(i) No deductible, coinsurance of 20%.

(ii) Deductible of 200, coinsurance of 20%.

(iii) No deductible, copay of 100.

(iv) Deductible of 200, copay of 100.

(b) Two losses occur on a policy, the losses are both 500.

(i) No deductible, coinsurance of 20% on total loss.

(ii) Deductible of 200 on total loss, coinsurance of 20%.

(iii) No deductible, copay of 100 on each loss.

(iv) Deductible of 200 on each loss, copay of 100 on each loss.

(c) Suppose that the random variable $X$ representing a single loss is uniform on $(0,2000)$. For each of the insurance coverages in part (a) determine the expected insurance payment.

### Solution.

(a) (i) Policyholder covers coinsurance of $0.2 \times 1000 = 200$ and insurer pays $0.8 \times 1000 = 800$.

(ii) Policyholder covers deductible of 200 and coinsurance of $0.2 \times (1000 - 200) = 160$ and insurer pays $0.8 \times (1000 - 200) = 640$.

(iii) Policyholder covers copay of 100 and insurer pays $1000 - 100 = 900$.

(iv) Policyholder covers deductible of 200 and copay of 100 and insurer pays $1000 - 200 - 100 = 700$.

(b) (i) Policyholder covers coinsurance of $0.2 \times 1000 = 200$ and insurer pays $0.8 \times 1000 = 800$.

(ii) Policyholder covers deductible of 200 and coinsurance of $0.2 \times (1000 - 200) = 160$ and insurer pays $0.8 \times (1000 - 200) = 640$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 244 -->

15.2 Inflation
229

(iii) Policyholder covers copay of 100 on each loss and insurer pays $500 - 100 = 400$ on each loss for a total insurance payment of 800.

(iv) Policyholder covers deductible of 200 on each loss and copay of 100 on each loss and insurer pays $500 - 200 - 100 = 200$ on each loss for a total insurance payment of 400.

(c) The pdf of $X$ is $\frac{1}{2000} = 0.0005$

(i) $E[0.8 \times X] = 0.8 \times E[X] = 0.8 \times 1000 = 800$.

(ii) $0.8 \times E[(X - 200)_+] = 0.8 \times \int_{200}^{2000} 0.0005 \times (x - 200) \, dx = 648$.

For a single loss, copay is the same as a deductible. For (iii) this is like a deductible of 100 for an expected insurer payment of

$$
E[(X - 100)_+] = \int_{100}^{2000} 0.0005 \times (x - 100) \, dx = 902.5.
$$

For (iv) this is like a deductible of 300 for an expected insurer payment of

$$
E[(X - 300)_+] = \int_{300}^{2000} 0.0005 \times (x - 300) \, dx = 722.5.
$$

☐

## 15.2 Inflation

A factor that can arise when forecasting future losses and insurer payments is inflation. An inflation rate $r$, or growth factor $(1 + r)$ might be applied to the current loss distribution in order to model the loss distribution for the next period. The “inflated” loss variable next period will be $(1 + r)X$, and insurer payments next period are made based on the inflated loss random variable for the next period. The reason that this may be useful is that some aspects of the behavior or distribution of the inflated loss random variable may be similar to the original (current) loss random variable. For instance, if the current loss random variable is uniformly distributed on the interval $(0, 1000)$, and if the inflation factor between now and next period is $10\%$, then general reasoning suggests that the loss random variable next period will also be uniformly distributed, but on the interval $(0, 1100)$. Also, most of the distributions in the FAM Exam table are scale distributions, and if a scale distribution is multiplied by a constant, the resulting random variable is of the same type with an adjusted scale parameter.

For instance if $X$ has a Pareto distribution with parameters $\alpha$ and $\theta$, then $(1 + r)X$ has a Pareto distribution with parameters $\alpha$ and $(1 + r)\theta$.

If $X$ is the current loss random variable and $X_n = (1 + r)X$ is the loss random variable after inflation. We see that $E[X_n] = (1 + r)E[X]$ and $Var[X_n] = (1 + r)^2 Var[X]$ (15.4) (mean and variance).

The following relationships also help to identify and analyze the after-inflation loss random variable:

$$
F_{X_n}(c) = P[X_n \leq c] = P\left[X \leq \frac{c}{1 + r}\right] = F_X\left(\frac{c}{1 + r}\right) \text{ (distribution function)} \tag{15.5}
$$

$$
f_{X_n}(x) = F_{X_n}'(x) = \frac{1}{1 + r} \times F_X'\left(\frac{x}{1 + r}\right) = \frac{1}{1 + r} \times f_X\left(\frac{x}{1 + r}\right) \text{ (density function)} \tag{15.6}
$$

$$
M_{X_n}(c) = E\left[e^{cX_n}\right] = E\left[e^{c(1 + r)X}\right] = M_X[c(1 + r)] \text{ (moment generating function)} \tag{15.7}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 245 -->

230

Section 15 Additional Policy Adjustments

- A ground up loss random variable $X$ will usually be defined on either the interval $(0, \infty)$ or the interval $(0, k]$, where $k < \infty$. The after-inflation random variable $X_n = (1 + r)X$ will be defined on either $(0, \infty)$, or $(0, (1 + r)k]$, respectively.

## Example 15.2.

Using the pdf of the loss random variable, find the distribution of the after-inflation loss random variable when inflation is 10% for the following pre-inflation loss random variables:

(i) continuous uniform distribution on the interval $(0, 1000)$;

(ii) exponential distribution with mean 1000;

(iii) Pareto distribution with parameters $\alpha$ and $\theta$.

### Solution.

With an inflation factor of $r$, the after-inflation loss random variable $X_n$ will have pdf $f_{X_n}(x) = \frac{1}{1 + r} \times f_X\left(\frac{x}{1 + r}\right)$.

(i) If $X$ has a uniform distribution on the interval $(0, 1000)$, then the pdf of $X$ is $f_X(x) = \frac{1}{1000}$ for $0 < x < 1000$.

With an inflation factor of 10%, the after-inflation loss random variable $X_n$ will have pdf $f_{X_n}(x) = \frac{1}{1.1} \times \frac{1}{1000} = \frac{1}{1100}$ for $0 < x < (1000)(1.1)$.

This is the pdf of a uniform distribution on the interval $(0, 1100)$.

(ii) The pdf of the exponential distribution with mean 1000 is $f_{X}(x) = 0.001e^{-0.001x}$ for $x > 0$.

The pdf of $X_n$ is $f_{X_n}(x) = \frac{1}{1.1} \times 0.001e^{-0.001x / 1.1} = \frac{1}{1100} \times e^{-x / 1100}$ for $x > 0$. This is the pdf for the exponential distribution with mean 1100. Another way to see this is that since the exponential distribution is a scale distribution with scale parameter $\theta$ (the mean), $1.1X$ will also be exponential with mean $1.1\theta$.

(iii) The pdf of $X$ is $f_{X}(x) = \frac{\alpha\theta^{\alpha}}{(x + \theta)^{\alpha + 1}}$ for $x > 0$.

The pdf of $X_n$ is $f_{X_n}(x) = \frac{1}{1 + r} \times \frac{\alpha\theta^{\alpha}}{(1 + r + \theta)^{\alpha + 1}} = \frac{\alpha[\theta(1 + r)]^{\alpha}}{[x + \theta(1 + r)]^{\alpha + 1}}$ for $x > 0$.

This is the pdf for the Pareto distribution with parameters $\alpha$ and $\theta(1 + r)$.

Another way to see this is that since the Pareto distribution is a scale distribution with scale parameter $\theta$, $1.1X$ will also be Pareto with mean the same $\alpha$ and $\theta' = (1 + r)\theta$.

## A limited loss expected value formula for inflation

Care must be taken when combining inflation with the policy adjustments of deductible and maximum covered loss. It is important to determine what deductible and maximum covered loss are being applied to the after-inflation loss variable; they may be the same as those applied to the current loss variable, or they might not be the same (for instance, they may not or may not be subject to the same inflation factor).

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 246 -->

15.3 Policy Deductible $d$ in Combination With Maximum Covered Loss $u$ and Coinsurance Factor $\alpha$ and Inflation Factor $r$

231

The formulations of after-inflation expected cost per loss and expected cost per payment can make use of the following relationship. Suppose that $c > 0$ and $X$ is a loss random variable. Then

$$
E[cX \wedge u] = c \times E\left[X \wedge \frac{u}{c}\right] \tag{15.8}
$$

Suppose that $X$ is the before-inflation random variable and there is a policy deductible $d$ and maximum covered loss of $u$. Then the expected cost per loss (before inflation) is $E[X \wedge u] - E[X \wedge d]$. If the same deductible and limit apply after inflation at rate $r$, then the expected cost per loss after inflation is

$$
E[(1 + r)X \wedge u] - E[(1 + r)X \wedge d] = (1 + r) \times \left(E\left[X \wedge \frac{u}{1 + r}\right] - E\left[X \wedge \frac{d}{1 + r}\right]\right) \tag{15.9}
$$

$$
\text{and } P[(1 + r)X > d] = P\left[X > \frac{d}{1 + r}\right] = 1 - F_X\left(\frac{d}{1 + r}\right) \tag{15.10}
$$

$(1 + r$ replaces $c$ in this formulation).

Keep in mind that if $X$ has a scale distribution, then we may be able to use FAM Table formulations to find $E[(1 + r)X \wedge d]$. For instance, if $X$ is exponential with mean 100 and inflation of $10\%$ is applied, and then a policy limit of 200 is imposed after inflation, the limited expected value would be $E[1.1X \wedge 200] = E[Z \wedge 200]$, where $Z$ has an exponential distribution with mean 110. Using the Table formulation for limited expected value, we see that $E[Z \wedge 200] = 110(1 - e^{-200/110})$. We could also have used the formulation from the previous paragraph, $E[1.1X \wedge 200] = 1.1 \times E\left[X \wedge \frac{200}{1.1}\right]$. Since $X$ is exponential with mean 100, this becomes $1.1 \times 100(1 - e^{-\frac{200}{1.1}/100}) = 110(1 - e^{-200/110})$ again.

# 15.3 Policy Deductible $d$ in Combination with Maximum Covered Loss $u$ and Coinsurance Factor $\alpha$ and Inflation Factor $r$

We summarize formulations for the expected value of the after-inflation cost per loss random variable $Y_{L}$ and cost per payment random variable $Y_{P}$ when there is a maximum covered loss $u$, a policy deductible $d$, a coinsurance factor $\alpha$ and inflation factor $r$. These formulations assume that the same policy deductible $d$ and the same maximum covered loss $u$ are applicable to both the before-inflation and the after-inflation losses. The objective of these formulations is to express the after inflation $E[Y_{L}]$ and $E[Y_{P}]$ in terms of the before-inflation ground up loss random variable $X$. Note that for the after-inflation $Y_{L}$,

$$
P[Y_{L} > 0] = P[(1 + r)X > d] = P\left[X > \frac{d}{1 + r}\right] = 1 - F_{X}\left(\frac{d}{1 + r}\right) \tag{15.11}
$$

Expected cost per loss $= ECL = E[Y_L]$

$$
= \alpha(1 + r)\left(E\left[X \wedge \frac{u}{1 + r}\right] - E\left[X \wedge \frac{d}{1 + r}\right]\right). \tag{15.12}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 247 -->

232
Section 15 Additional Policy Adjustments

$$
\begin{array}{l}
\diamond \text{cost per payment} = ECP = E[Y_P] = E[Y_L \mid Y_L > 0] = E\left[Y_L \mid X > \frac{d}{1 + r}\right] \\
= \frac{ECL}{P[Y_L > 0]} = \frac{E[Y_L]}{1 - F_X\left(\frac{d}{1 + r}\right)} \\
= \frac{\alpha(1 + r)\left(E[X \wedge \frac{u}{1 + r}] - E[X \wedge \frac{d}{1 + r}]\right)}{1 - F_X\left(\frac{d}{1 + r}\right)}. \tag{15.13}
\end{array}
$$

The second moment of $Y_L$ is

$$
\begin{array}{l}
E[Y_L^2] = \alpha^2(1 + r)^2\left(E\left[(X \wedge \frac{u}{1 + r})^2\right] - E\left[\left(X \wedge \frac{d}{1 + r}\right)^2\right]\right) \\
- 2\alpha^2 \times d \times (1 + r) \times \left(E\left[X \wedge \frac{u}{1 + r}\right] - E\left[X \wedge \frac{d}{1 + r}\right]\right), \tag{15.14}
\end{array}
$$

and the second moment of $Y_P$ is $E[Y_P^2] = \frac{E[Y_L^2]}{1 - F_X\left(\frac{d}{1 + r}\right)}$ \tag{15.15}

Note that since the after-inflation loss is $X_n = (1 + r)X$, it follows that $X_n > d$ is true if $X > \frac{d}{1 + r}$ (similarly for $u$). That is how the factors $\frac{d}{1 + r}$ and $\frac{u}{1 + r}$ arise in formulating after-inflation expectations in terms of the before-inflation loss random variable $X$. The amount $Y_L$ (cost per loss) paid by the insurer can be expressed in terms of either $X_n$ or $X$

$$
Y_L = \left\{
\begin{array}{ll}
0, &amp; \text{if } X_n \leq d \\
\alpha[X_n - d] &amp; \text{if } d < X_n < u \\
\alpha(u - d) &amp; \text{if } X_n \geq u
\end{array}
\right.
= \left\{
\begin{array}{ll}
0, &amp; \text{if } X \leq \frac{d}{1 + r} \\
\alpha[(1 + r)X - d] &amp; \text{if } \frac{d}{1 + r} < X < \frac{u}{1 + r} \\
\alpha(u - d) &amp; \text{if } X \geq \frac{u}{1 + r}
\end{array}
\right. \tag{15.16}
$$

Note also that if the after-inflation policy deductible or limit are, say $d'$ and $u' - d'$ (instead of being equal to the before-inflation values $d$ and $u - d$), then the expressions for after-inflation $E[Y_L]$ and $E[Y_P]$ remain the same, except that $u'$ replaces $u$ and $d'$ replaces $d$.

**Example 15.3.** You are given the following:

- Losses follow a distribution (prior to the application of any deductible) with cumulative distribution function and limited expected values as follows:

|  Loss Size (x) | F(x) | E(X ∧ x)  |
| --- | --- | --- |
|  10,000 | 0.60 | 6,000  |
|  15,000 | 0.70 | 7,700  |
|  22,500 | 0.80 | 9,500  |
|  ∞ | 1.00 | 200,000  |

- There is a deductible of 15,000 per loss and no policy limit. The amount paid by the insurer per payment made is $Y_P$.

(a) Determine the expected value of $Y_P$.

(b) After several years of inflation, all losses have increased in size by 50%, but the deductible has remained the same. Determine the expected value of $Y_P$ (after-inflation).

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 248 -->

15.3 Policy Deductible $d$ in Combination With Maximum Covered Loss $u$ and Coinsurance Factor $\alpha$ and Inflation Factor $r$

# Solution.

(a) $Y_{L} =$ insurer's payment if loss is $X$, so that $Y_{L} = 0$ if $X < 15,000$ and

$Y_{L} = X - 15,000$ if $X \geq 15,000$. $Y_{P}$ is the amount paid given that a payment is made. With a deductible of $d$ and no policy limit, the conditional expectation of payment amount given that a payment is made is the mean excess loss

$$
E [ Y _ {P} ] = \frac {E [ X ] - E [ X \wedge d ]}{1 - F (d)} = \frac {E [ X \wedge \infty ] - E [ X \wedge 1 5 , 0 0 0 ]}{1 - F (1 5 , 0 0 0)} = 4 1, 0 0 0.
$$

(b) With deductible $d$ and inflation rate $r$ and no policy limit, let $Y_{L}$ and $Y_{P}$ be the after $50\%$ inlation cost per loss and cost per payment.

$$
\begin{array}{l}
E [ Y _ {P} ] = E \left[ Y _ {L} | X > \frac {d}{1 + r} \right] = \frac {(1 + r) (E [ X ] - E [ X \wedge \frac {d}{1 + r} ])}{1 - F [ \frac {d}{1 + r} ]} \\
= \frac {1 . 5 \times \left(E [ X ] - E \left[ X \wedge \frac {1 5 , 0 0 0}{1 . 5} \right]\right)}{1 - F (\frac {1 5 , 0 0 0}{1 . 5})} \\
= \frac {1 . 5 \times (2 0 , 0 0 0 - 6 , 0 0 0)}{1 - 0 . 6} = 5 2, 5 0 0.
\end{array}
$$

Note the expected cost per loss grows from $E[X] - E[X \wedge 15,000] = 12,300$ before inflation, to $E[Y_L] = 1.5 \times \left(E[X] - E\left[X \wedge \frac{15,000}{1.5}\right]\right) = 21,000$ after inflation, increasing over $50\%$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 249 -->

234
Section 15 Additional Policy Adjustments

# Section 15 Problem Set

## Additional Policy Adjustments

1.  $\star X$ has a uniform distribution on the interval [0,1000]. With an inflation rate of $r = 0.05$, a deductible of $d = 100$, and a maximum covered loss of $u = 500$ (before application of deductible), find the expected cost per payment after inflation.

(A) 286
(B) 301
(C) 316
(D) 331
(E) 346

2.  $\star$ A group dental policy has a negative binomial claim count distribution with mean 300 and variance 800. Ground-up severity is given by the following table:

|  Severity | Probability  |
| --- | --- |
|  40 | 0.25  |
|  80 | 0.25  |
|  120 | 0.25  |
|  200 | 0.25  |

You expect severity to increase 50% with no change in frequency. You decide to impose a per claim deductible of 100. Calculate the expected total claim payment after these changes.

(A) Less than 18,000
(B) At least 18,000, but less than 20,000
(C) At least 20,000, but less than 22,000
(D) At least 22,000, but less than 24,000
(E) At least 24,000

3.  $\star$ Loss amounts have the distribution function

$$
F(x) =
\begin{cases}
(x/100)^2 &amp; 0 \leq x \leq 100 \\
1 &amp; 100 < x
\end{cases}
$$

An insurance pays 80% of the amount of the loss in excess of an ordinary deductible of 20, subject to a maximum payment of 60 per loss. Calculate the conditional expected claim payment, given that a payment has been made.

(A) 37
(B) 39
(C) 43
(D) 47
(E) 49

4.  $\star$ A risk has a loss amount which has a Poisson distribution with mean 3. An insurance covers the risk with an ordinary deductible of 2. An alternative insurance replaces the deductible with coinsurance of $\alpha$, which is the proportion of the loss paid by the insurance, so that the expected insurance cost remains the same. Calculate $\alpha$.

(A) 0.22
(B) 0.27
(C) 0.32
(D) 0.37
(E) 0.42

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 250 -->

Section 15 Problem Set
235

5. ☑ In 2005 a risk has a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 3000$. In 2006 losses inflate by $20\%$. An insurance on the risk has a deductible of 600 in each year. $P_{i}$, the premium in year $i$, equals 1.2 times expected claims. The risk is reinsured with a deductible that stays the same in each year. $R_{i}$, the reinsurance premium in year $i$, equals 1.1 times the expected reinsured claims. $R_{2005} / P_{2005} = 0.55$.

Calculate $R_{2006} / P_{2006}$.

(A) 0.46
(B) 0.52
(C) 0.55
(D) 0.58
(E) 0.66

6. ☑ The inflation rate for the coming year is assumed to have a distribution that is uniform on the interval (0.02, 0.03). Employee bonuses are paid at the end of the year. If there will be no inflation in the coming year, the per employee bonus to be paid at the end of the coming year is assumed to have a uniform distribution on the interval [1000, 2000]. The inflation factor for the coming year will be applied to determine the actual bonus per employee at year end. It is assumed that the baseline distribution of bonus (in the absence of inflation) is independent of the inflation rate for the coming year. Find the standard deviation of the after-inflation bonus to be paid at the end of the coming year.

(A) 290
(B) 293
(C) 296
(D) 299
(E) 302

7. ☑ The ground up loss random variable $X$ for a health insurance policy in 2006 is modeled with an exponential distribution with mean 1000. An insurance policy pays the loss above an ordinary deductible of 100, with a maximum annual payment of 500. The ground up loss random variable is expected to be $5\%$ larger in 2007, but the insurance in 2007 has the same deductible and maximum payment as in 2006. Find the percentage increase in the expected cost per payment from 2006 to 2007.

(A) 1.005
(B) 1.008
(C) 1.011
(D) 1.014
(E) 1.017

8. ☑ Payfast Auto insures sub-standard drivers.

- Each driver has the same non-zero probability of having an accident.
- Each accident does damage that is exponentially distributed with $\theta = 200$.
- There is a $100 per accident deductible and insureds only “report” claims that are larger than the deductible.
- Next year each individual accident will cost 20% more.
- Next year Payfast will insure 10% more drivers.

What will be the percentage increase in the number of “reported” claims next year?

(A) Less than 15%
(B) At least 15%, but less than 20%
(C) At least 20%, but less than 25%
(D) At least 25%, but less than 30%
(E) At least 30%

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 251 -->

Section 15 Additional Policy Adjustments

9. You are given the following:
- losses in 1999 follow the density function $f(x) = 3x^{-4}$, $x \geq 1$
- inflation of $10\%$ impacts all claims uniformly from 1999 to 2000

Determine the probability that losses in 2000 exceed 2.2.

(A) Less than 0.05
(B) At least 0.05, but less than 0.10
(C) At least 0.10, but less than 0.15
(D) At least 0.15, but less than 0.20
(E) At least 0.20

10. A health plan implements an incentive to physicians to control hospitalization under which the physicians will be paid a bonus $B$ equal to $c$ times the amount by which total hospital claims are under 400 ($0 \leq c \leq 1$). The effect the incentive plan will have on underlying hospital claims is modeled by assuming that the new total hospital claims will follow a two parameter Pareto distribution with $\alpha = 2$ and $\theta = 300$. You are also given $E[B] = 100$.

Calculate $c$.

(A) 0.44
(B) 0.48
(C) 0.52
(D) 0.56
(E) 0.60

11. Dental Insurance Company sells a policy that covers two types of dental procedures: root canals and fillings. There is a limit of one root canal per year and a separate limit of two fillings per year. The number of root canals a person needs in a year follows a Poisson distribution with $\lambda = 1$, and the number of fillings a person needs in a year follows a Poisson distribution with $\lambda = 2$. The company is considering replacing the single limits with a combined limit of 3 claims per year, regardless of the type of claim. Determine the change in the expected number of claims per year if the combined limit is adopted.

(A) No change
(B) More than 0.00 but less than 0.20 more claims
(C) At least 0.20 but less than 0.25 more claims
(D) At least 0.25 but less than 0.30 more claims
(E) At least 0.30 more claims

12. Claim sizes this year are described by a 2-parameter Pareto distribution with parameters $\theta = 3,000$ and $\alpha = 4$. What is the expected claim size per loss next year after $20\%$ inflation and the introduction of a $200 deductible?

(A) Less than 980
(B) At least 980, but less than 1000
(C) At least 1000, but less than 1020
(D) At least 1020, but less than 1040
(E) At least 1040

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 252 -->

Section 15 Problem Set Solutions
237

# Section 15 Problem Set Solutions

1. The loss distribution after inflation is uniform on $[0,1050]$ with cdf $F_{n} = \frac{t}{1050}$. With the same deductible and limit, the expected cost per payment is

$$
\frac {\int_ {100}^{500} [ 1 - F _ {n} (t) ] d t}{1 - F (95.24)} = \frac {\int_ {100}^{500} [ 1 - \frac {t}{1050} ] d t}{1 - (95.24 / 1000)} = 315.82.
$$

Alternatively, $E[Y] = \frac{(1 + r)\left(E[X\wedge\frac{u}{1 + r}] - E[X\wedge\frac{d}{1 + r}]\right)}{1 - F(\frac{d}{1 + r})}$

$$
\begin{array}{l}
= \frac {(1.05) \left(E [ X \wedge \frac {500}{1.05} ] - E [ X \wedge \frac {100}{1.05} ]\right)}{1 - F (\frac {100}{1.05})} \\
= \frac {(1.05) (E [ X \wedge 476.19 ] - E [ X \wedge 95.24 ])}{1 - F (95.24)} \\
= \frac {(1.05) \int_ {95.24} ^ {476.19} [ 1 - F (t) ] d t}{1 - F (95.24)}.
\end{array}
$$

The cdf for the uniform distribution on $[0,\theta]$ is $F(t) = \frac{t}{\theta}$, so that

$$
E [ Y ] = \frac {(1.05) \int_ {95.24} ^ {476.19} \left[ 1 - \frac {t}{1000} \right] d t}{1 - \frac {95.24}{1000}} = 315.82.
$$

Answer C

2. After the $50\%$ increase, severity is

|  Severity | 60 | 120 | 180 | 300  |
| --- | --- | --- | --- | --- |
|  Probability | 0.25 | 0.25 | 0.25 | 0.25  |

Expected total claim is $E[N] \times (E[X] - E[X \wedge 100])$, where $X$ is the severity after the 50% increase. We are given $E[N] = 300$.

From the severity (after increase) we get

$E[X] = (60 + 120 + 180 + 300)(0.25) = 165$, and $E[X \wedge 100] = (60)(0.25) + (100)(0.75) = 90$.

The expected total claim is $(300)(165 - 90) = 22,500$.

Answer D

3. The maximum payment of 60 is triggered by a loss of 95 (95 minus 20 is 75, and 80% of 75 is the maximum payment of 60).

The cost per loss is $Y_{L} = \left\{ \begin{array}{ll}0 &amp; \text{if } X\leq 20\\ 0.8\times (X - 20) &amp; \text{if } 20 < X\leq 95\\ 60 &amp; \text{if } X > 95 \end{array} \right. = 0.8\times [(X\wedge 95) - (X\wedge 20)]$

The expected cost per loss is

$$
\begin{array}{l}
E [ Y _ {L} ] = .8 \times (E [ X \wedge 95 ] - E [ X \wedge 20 ]) = 0.8 \times \int_ {20} ^ {95} [ 1 - F (x) ] d x \\
= 0.8 \times \int_ {20} ^ {95} [ 1 - .0001 x ^ {2} ] d x = 0.8 \times (75 - 28.3125) = 37.35
\end{array}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 253 -->

238
Section 15 Additional Policy Adjustments

The expected cost per payment is $E[Y_P] = \frac{E[Y_L]}{F(X > 20)} = \frac{37.35}{1 - F(20)} = \frac{37.35}{0.96} = 38.91$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 254 -->

Section 15 Problem Set Solutions
239

4. The expected cost of the original insurance is $E[(X - 2)_+] = E[X] - E[X \wedge 2]$, where $X$ has a Poisson distribution with mean $E[X] = 3$. Then

$$
\begin{array}{l}
E [ X \wedge 2 ] = P (X = 1) + 2 P (X \geq 2) = P (X = 1) + 2 [ 1 - P (X = 0, 1) ] \\
= 3 e ^ {- 3} + 2 \left[ 1 - \left(e ^ {- 3} + 3 e ^ {- 3}\right) \right] = 2 - 5 e ^ {- 3}.
\end{array}
$$

The expected insurance cost is $3 - (2 - 5e^{-3}) = 1.249$.

The alternative insurance has expected cost $\alpha E[X] = 3\alpha$.

In order for this to be the same expected cost as the original insurance, we must have $\alpha = \frac{1.249}{3} = 0.42$.

Answer E

5. Suppose that $X$ is the risk in 2005. Expected claims in 2005 is

$$
E \left[ (X - 600)_+ \right] = E [ X ] - E [ X \wedge 600 ] = \frac{3000}{2 - 1} - \frac{3000}{2 - 1} \left[ 1 - \left(\frac{3000}{600 + 3000}\right) \right] = 2500.
$$

The premium in 2005 is $P_{2005} = 1.2 \times 2500 = 3000$.

In 2006, the risk is $1.2X$. This will be Pareto with $\alpha = 2$ and $\theta = 1.2 \times 3000 = 3600$ (the Pareto is a scale distribution with scale parameter $\theta$).

With deductible 600 in 2006, the premium in 2006 is

$P_{2006} = 1.2 \times \left(\frac{3600}{2 - 1}\right) \left(\frac{3600}{600 + d + 3000}\right) = 3703$. Suppose that the deductible for the reinsurance is $d$.

Then the reinsurance based on risk $X$ has a deductible of $600 + d$.

The reinsurance premium in 2005 is

$$
R_{2005} = 1.1 \times \left(\frac{3000}{2 - 1}\right) \left(\frac{3000}{600 + d + 3000}\right).
$$

We are given that $1.1 \times \left(\frac{3000}{2 - 1}\right) \left(\frac{3000}{600 + d + 3000}\right) / 3000 = 0.55$, so that $d = 2400$.

With a reinsurance deductible of 2400 in 2006, we have

$$
R_{2006} = 1.1 \times \left(\frac{3600}{2 - 1}\right) \left(\frac{3600}{600 + 2400 + 3600}\right) = 2160, \text{ and } R_{2006} / P_{2006} = 0.583.
$$

Answer D

6. The bonus is $B = (1 + R) \times X$, where $R$ is the coming year's inflation rate, and $X$ is the bonus in the absence of inflation. $Var[B] = E[B^2] - (E[B])^2$. Because of independence,

$$
\begin{array}{l}
E [ B ] = E [ (1 + R) X ] = (1 + E [ R ]) \times E [ X ] = 1.025 \times 1500 = 1537.5, \text{ and} \\
E [ B^2 ] = E [ (1 + R)^2 X^2 ] = E [ (1 + R)^2 ] E [ X^2 ] = 1.050633 \times 2,333,333 = 2,451,477 \\
(E [ (1 + R)^2 ] = \int_{.02}^{.03} (1 + r)^2 \times \frac{1}{0.01} \, dr = 1.050633, \quad E [ X^2 ] = \int_{1000}^{2000} x^2 \times \frac{1}{1000} \, dx = 2,333,333) \\
\end{array}
$$

Then, $Var[B] = 2,451,477 - 1537.5^2 = 87,571$, and the standard deviation is

$$
\sqrt{Var[B]} = \sqrt{87,571} = 295.92.
$$

Answer C

7. In 2006 the deductible is $d = 100$ and the maximum covered loss is $u = 600$ (policy limit of $u - d = 500$). The expected cost per loss in 2006 is $E[X \wedge u] - E[X \wedge d]$, and the expected cost per payment is $\frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)}$. For the exponential distribution with mean $\theta$, we have

$$
F_X(x) = 1 - e^{-x/\theta} \text{ and } E[X \wedge x] = \theta (1 - e^{-x/\theta}).
$$

The expected cost per payment in 2006 is

$$
\frac{E[X \wedge 600] - E[X \wedge 100]}{1 - F_X(100)} = \frac{1000(1 - e^{-600/1000}) - 1000(1 - e^{-100/1000})}{1 - (1 - e^{-100/1000})} = 1000(1 - e^{-500/1000}).
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 255 -->

Section 15 Additional Policy Adjustments

In 2007 the loss random variable is $Y = 1.05X$. The exponential distribution is a scale distribution, which means that a constant multiple is also exponential with a scaled mean.

Therefore, $Y$ has an exponential distribution with mean 1050.

The expected cost per payment in 2007 (same deductible and policy limit as 2006)

$$
\frac {E [ Y \wedge 6 0 0 ] - E [ Y \wedge 1 0 0 ]}{1 - F _ {Y} (1 0 0)} = \frac {1 0 5 0 (1 - e ^ {- 6 0 0 / 1 0 5 0}) - 1 0 5 0 (1 - e ^ {- 1 0 0 / 1 0 5 0})}{1 - (1 - e ^ {- 1 0 0 / 1 0 5 0})} = 1 0 5 0 (1 - e ^ {- 5 0 0 / 1 0 5 0}).
$$

The ratio of expected cost per payment in 2007 to that of 2006 is

$$
\frac {1 0 5 0 (1 - e ^ {- 5 0 0 / 1 0 5 0})}{1 0 0 0 (1 - e ^ {- 5 0 0 / 1 0 0 0})} = 1. 0 1 1, \text { an increase of } 1. 1 \% \text { from } 2 0 0 6 \text { to } 2 0 0 7.
$$

An alternative way to find the expected cost per payment in 2007 is as follows.

If $Y = (1 + r)X$ and a maximum covered loss of $u$ is applied to $Y$, then it is possible to formulate the expected cost per loss for $Y$ in terms of $X$: $E[Y \wedge u] = (1 + r)E[X \wedge \frac{u}{1 + r}]$.

Also, the distribution function of $Y$ is $F_{Y}(y) = F_{X}\left(\frac{y}{1 + r}\right)$ .

If there is a policy deductible of $d$ and a maximum covered loss of $u$ applied to $Y$, then the expected cost per loss is $E[Y \wedge u] - E[Y \wedge d] = (1 + r)(E[X \wedge \frac{u}{1 + r}] - E[X \wedge \frac{d}{1 + r}])$.

The expected cost per payment is $\frac{E[Y\wedge u] - E[Y\wedge d]}{1 - F_Y(d)} = \frac{(1 + r)(E[X\wedge\frac{u}{1 + r}] - E[X\wedge\frac{d}{1 + r}])}{1 - F_X(\frac{d}{1 + r})}$.

Applying this to exponential random variable $X$ with $r = .05, \theta = 1000, d = 100$ and $u = 600$, we get an expected cost per payment in 2007 of

$$
\frac {(1 . 0 5) (E [ X \wedge \frac {6 0 0}{1 . 0 5} ] - E [ X \wedge \frac {1 0 0}{1 . 0 5} ])}{1 - F _ {X} (\frac {1 0 0}{1 . 0 5})} = \frac {(1 . 0 5) [ 1 0 0 0 (1 - e ^ {- 6 0 0 / 1 0 5 0}) - 1 0 0 0 (1 - e ^ {- 1 0 0 / 1 0 5 0}) ]}{1 - (1 - e ^ {- 1 0 0 / 1 0 5 0})}.
$$

This reduces to the same expression as the first approach.

Answer C

8. We denote by $X$ an exponential random variable with $\theta = 200$.

This year, a claim will be reported if the loss damage is over 100. The probability of this occurring is $P[X > 100] = e^{-100 / 200} = e^{-.5}$. This probability can also be interpreted as the proportion of claims that are reported this year. If there are a total of $C$ drivers this year, then the number of reported claims this year will be $e^{-.5} \times C$.

Next year the loss amount is $1.2X$. The probability that a loss next year is reported (with the same deductible of 100 as this year) is $P[1.2X > 100] = P[X > \frac{100}{1.2}] = e^{-(\frac{100}{1.2}) / 200} = e^{-5 / 12}$.

$1.1C$ are insured next year, so the number of reported losses next year will be $1.1Ce^{-5/12}$. The percentage increase in the number of reported claims is

$$
\frac {1 . 1 C e ^ {- 5 / 1 2}}{C e ^ {- . 5}} - 1 = 1. 1 e ^ {1 / 1 2} - 1 = 0. 1 9 6.
$$

Answer B

9. Let $X^{00}$ be the post inflation loss random variable, and $X$ the pre-inflation loss random variable. Then $X^{00} = 1.1X$ and $P[X^{00} > 2.2] = P[X > 2] = \int_{2}^{\infty}3x^{-4}dx = \frac{1}{8} = 0.125$

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 256 -->

Section 15 Problem Set Solutions
241

10. Suppose that $X$ denotes total claims. Then the bonus is $B = \begin{cases} c \times (400 - X) &amp; \text{if } X \leq 400 \\ 0 &amp; \text{if } 400 < X \end{cases}$

This can be written in the form $B = c \times [400 - (X \wedge 400)]$,
and the expected bonus is $E[B] = 100 = c \times [400 - E(X \wedge 400)]$. For the Pareto distribution with $\alpha = 2$ and $\theta = 300$ (from the Tables for the FAM Exam) we have

$$
E(X \wedge 400) = \frac{300}{2 - 1} \times \left[1 - \left(\frac{300}{400 + 300}\right)^{2 - 1}\right] = 171.43.
$$

Then $100 = c[400 - 171.43] \rightarrow c = 0.4375$.

Answer A

11. Under the current limits, with $N_r$ denoting the number of root canals a person needs in a year, the number of root canal claims is either 0 or 1, with

$P(0 \text{ root canal claims in one year}) = P(N_r = 0) = e^{-1}$ and

$P(1 \text{ root canal claim in one year}) = P[N_r \geq 1] = 1 - P[N_r = 0] = 1 - e^{-1} = 0.632121.$

The expected number of root canal claims in one year is $1 - e^{-1}$ (this is not the same as the expected number of root canals a person needs, which is Poisson with a mean of 1).

Under the current limits, with $N_f$ denoting the number of fillings a person needs in a year, the number of filling claims is either 0 or 1 or 2, with

$P[0 \text{ filling claims in one year}] = P[N_f = 0] = e^{-2}$ and

$P[1 \text{ filling claim in one year}] = P[N_f = 1] = \frac{e^{-2} \times 2^1}{1!} = 2e^{-2}$, and

$P[2 \text{ filling claims in one year}] = P[N_f \geq 2] = 1 - P[N_f = 0,1] = 1 - e^{-2} - 2e^{-2}$

The expected number of filling claims in one year is

$$
2e^{-2} + 2(1 - e^{-2} - 2e^{-2}) = 2 - 4e^{-2} = 1.458659.
$$

Under the new limit, the number of root canals and fillings combined needed in one year is $N_c$, which is Poisson with a mean of 3. The number of claims in one year is 0,1,2 or 3, with probabilities

$P[0 \text{ claims in one year}] = P[N_c = 0] = e^{-3}$,

$P[1 \text{ claim in one year}] = P[N_c = 1] = e^{-3} \times 3$,

$P[2 \text{ claims in one year}] = P[N_c = 2] = \frac{e^{-2} \times 3^2}{2!}$, and

$P[3 \text{ claims in one year}] = P[N_c \geq 3] = 1 - P[N_c = 0,1,2] = 1 - 8.5e^{-3}$.

The expected number of claims in 1 year is

$$
e^{-3} \times 3 + 2\left(\frac{e^{-3} \times 3^2}{2!}\right) + 3(1 - 8.5e^{-3}) = 3 - 13.5e^{-3} = 2.327875.
$$

Under the original limit scheme, the expected number of claims per year is

$$
.632121 + 1.458659 = 2.091.
$$

The new limit scheme has an expected number of claims per year that is .237 larger than the original limit scheme.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 257 -->

242
Section 15 Additional Policy Adjustments

12. Expected claim size per loss next year will be

$$
E[(1.2X - 200)_+] = E[1.2X] - E[1.2X \wedge 200] = 1.2 \times \left(E[X] - E\left[X \wedge \frac{200}{1.2}\right]\right).
$$

$$
E[X] = \frac{\theta}{\alpha - 1} = \frac{3000}{4 - 1} = 1000, \quad E[X \wedge d] = \frac{\theta}{\alpha - 1} \times \left[1 - \left(\frac{\theta}{d + \theta}\right)^{\alpha - 1}\right]
$$

(from the FAM Exam Table), so that

$$
E[X \wedge \frac{200}{1.2}] = \frac{3000}{4 - 1} \times \left[1 - \left(\frac{3000}{\frac{200}{1.2} + 3000}\right)^{4 - 1}\right] = 149.74.
$$

$$
E[(1.2X - 200)_+] = 1.2 \times [1000 - 149.74] = 1020.
$$

Answer D

![img-0.jpeg](_assets/Section 15 Additional Policy Adjustments/p257-i0-img-0.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
