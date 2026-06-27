# Day 5 — F5 Pricing & Reserving (Full Questions)

<!-- fam-set: {"topics":["F5"],"outcomes":['f5-a', 'f5-b', 'f5-c', 'f5-d', 'f5-e'],"answers":"no"} -->

> T5 定价/准备金限时练习 — 10 道 SOA FAM-S Sample 原题 | 限时 1.5h

---

## Question 1 (Sample 8)

8. You are given the following information about a commercial auto liability book of business:

(i) Each insured’s claim count has a Poisson distribution with mean $\lambda$, where $\lambda$ has a gamma distribution with $\alpha = 1.5$ and $\theta = 0.2$.

(ii) Individual claim size amounts are independent and exponentially distributed with mean 5000.

(iii) The full credibility standard is for aggregate losses to be within $5\%$ of the expected with probability 0.90.

Calculate the expected number of claims required for full credibility using limited fluctuated credibility.

- [ ] 🚩
- [ ] **A.** 2165
- [ ] **B.** 2381
- [ ] **C.** 3514
- [ ] **D.** 7216
- [ ] **E.** 7938
<!-- fam: f5-a -->

---

## Question 2 (Sample 12)

12. You are given the following information about a general liability book of business comprised of 2500 insureds:

(i) $X_{i} = \sum_{j = 1}^{N_{i}}Y_{ij}$ is a random variable representing the annual loss of the $i$th insured.

(ii) $N_{1}, N_{2}, \ldots, N_{2500}$ are independent and identically distributed random variables following a negative binomial distribution with parameters $r = 2$ and $\beta = 0.2$.

(iii) $Y_{i1}, Y_{i2}, \ldots, Y_{iN_i}$ are independent and identically distributed random variables following a Pareto distribution with $\alpha = 3$ and $\theta = 1000$.

(iv) The full credibility standard is to be within $5\%$ of the expected aggregate losses $90\%$ of the time.

Calculate the partial credibility of the annual loss experience for this book of business using limited fluctuation credibility theory.

- [ ] 🚩
- [ ] **A.** 0.34
- [ ] **B.** 0.42
- [ ] **C.** 0.47
- [ ] **D.** 0.50
- [ ] **E.** 0.53
<!-- fam: f5-b -->

---

<!-- page 10 -->

---

## Question 3 (Sample 18)

18. A towing company provides all towing services to members of the City Automobile Club. You are given:

|  Towing Distance | Towing Cost | Frequency  |
| --- | --- | --- |
|  0-9.99 miles | 80 | 50%  |
|  10-29.99 miles | 100 | 40%  |
|  30+ miles | 160 | 10%  |

(i) The automobile owner must pay 10% of the cost and the remainder is paid by the City Automobile Club.

(ii) The number of towings has a Poisson distribution with mean of 1000 per year.

(iii) The number of towings and the costs of individual towings are all mutually independent.

Calculate the probability that the City Automobile Club pays more than 90,000 in any given year using the normal approximation for the distribution of aggregate towing costs.

- [ ] 🚩
- [ ] **A.** 3%
- [ ] **B.** 10%
- [ ] **C.** 50%
- [ ] **D.** 90%
- [ ] **E.** 97%
<!-- fam: f5-c -->

---

## Question 4 (Sample 38)

38. You are given:

(i) The number of claims has probability function:

$$
p(x) = \binom{m}{x} q^x (1 - q)^{m - x}, \quad x = 0, 1, \dots, m
$$

(ii) The actual number of claims must be within $1\%$ of the expected number of claims with probability 0.95.

(iii) The expected number of claims for full credibility is 34,574.

Calculate $q$.

- [ ] 🚩
- [ ] **A.** 0.05
- [ ] **B.** 0.10
- [ ] **C.** 0.20
- [ ] **D.** 0.40
- [ ] **E.** 0.80
<!-- fam: f5-d -->

---

## Question 5 (Sample 48)

48. You are given the following 20 bodily injury losses before the deductible is applied:

|  Loss | Number of Losses | Deductible | Policy Limit  |
| --- | --- | --- | --- |
|  750 | 3 | 200 | ∞  |
|  200 | 3 | 0 | 10,000  |
|  300 | 4 | 0 | 20,000  |
|  >10,000 | 6 | 0 | 10,000  |
|  400 | 4 | 300 | ∞  |

Past experience indicates that these losses follow a Pareto distribution with parameters  $\alpha$  and  $\theta = 10,000$ .

Calculate the maximum likelihood estimate of  $\alpha$ .

- [ ] 🚩
- [ ] **A.** Less than 2.0
- [ ] **B.** At least 2.0, but less than 3.0
- [ ] **C.** At least 3.0, but less than 4.0
- [ ] **D.** At least 4.0, but less than 5.0
- [ ] **E.** At least 5.0
<!-- fam: f5-e -->

---

<!-- page 39 -->

---

## Question 6 (Sample 54)

54. You are given:

(i) At time 4 hours, there are 5 working light bulbs.
(ii) The 5 bulbs are observed for $p$ more hours.
(iii) Three light bulbs burn out at times 5, 9, and 13 hours, while the remaining light bulbs are still working at time $4 + p$ hours.
(iv) The distribution of failure times is uniform on $(0,\omega)$.
(v) The maximum likelihood estimate of $\omega$ is 29.

Calculate $p$.

- [ ] 🚩
- [ ] **A.** Less than 10
- [ ] **B.** At least 10, but less than 12
- [ ] **C.** At least 12, but less than 14
- [ ] **D.** At least 14, but less than 16
- [ ] **E.** At least 16
<!-- fam: f5-a -->

---

<!-- page 44 -->

---

## Question 7 (Sample 56)

56. For a group of policies, you are given:

(i) Losses follow the distribution function

$$
F(x) = 1 - \theta / x, \quad x > \theta.
$$

(ii) A sample of 20 losses resulted in the following:

|  Interval | Number of Losses  |
| --- | --- |
|  (0,10] | 9  |
|  (10, 25] | 6  |
|  (25,∞) | 5  |

Calculate the maximum likelihood estimate of $\theta$.

- [ ] 🚩
- [ ] **A.** 5.00
- [ ] **B.** 5.50
- [ ] **C.** 5.75
- [ ] **D.** 6.00
- [ ] **E.** 6.25
<!-- fam: f5-b -->

---

## Question 8 (Sample 68)

68. You are given the following earned premiums for three calendar years:

|  Calendar Year | Earned Premium  |
| --- | --- |
|  CY5 | 7,706  |
|  CY6 | 9,200  |
|  CY7 | 10,250  |

All policies have a one-year term and policy issues are uniformly distributed through each year.

The following rate changes have occurred:

|  Date | Rate Change  |
| --- | --- |
|  July 1, CY3 | + 7%  |
|  Nov. 15, CY5 | – 4%  |
|  October 1, CY6 | + 5%  |

Rates are currently at the level set on October 1, CY6.

Calculate the earned premium at the current rate level for CY6.

- [ ] 🚩
- [ ] **A.** 9300
- [ ] **B.** 9400
- [ ] **C.** 9500
- [ ] **D.** 9600
- [ ] **E.** 9700
<!-- fam: f5-c -->

---

<!-- page 53 -->

---

## Question 9 (Sample 70)

70. You are given:

i) Policies are written uniformly throughout the year.
ii) Policies have a term of 6 months.
iii) The following rate changes have occurred:

|  Date | Amount  |
| --- | --- |
|  October 1, CY1 | +7%  |
|  July 1, CY2 | +10%  |
|  September 1, CY3 | –6%  |

Rates are currently at the September 1, CY3 level.

Calculate the on-level factor needed to adjust CY2 earned premiums to the current rate level.

- [ ] 🚩
- [ ] **A.** 0.97
- [ ] **B.** 0.98
- [ ] **C.** 0.99
- [ ] **D.** 1.00
- [ ] **E.** 1.01
<!-- fam: f5-d -->

---

## Question 10 (Sample 71)

71. You are given the following information:

|  Accident Year | Earned Premium | Expected Loss Ratio | Cumulative Loss Payments through Development Month  |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|   |   |   |  12 | 24 | 36 | 48  |
|  AY5 | 19,000 | 0.90 | 4,850 | 9,700 | 14,100 | 16,200  |
|  AY6 | 20,000 | 0.85 | 5,150 | 10,300 | 14,900 |   |
|  AY7 | 21,000 | 0.91 | 5,400 | 10,800 |  |   |
|  AY8 | 22,000 | 0.88 | 7,200 |  |  |   |

There is no development past 48 months.

Calculate the indicated loss reserve using the Bornhuetter-Ferguson method and volume-weighted average loss development factors.

- [ ] 🚩
- [ ] **A.** 22,600
- [ ] **B.** 23,400
- [ ] **C.** 24,200
- [ ] **D.** 25,300
- [ ] **E.** 26,200
<!-- fam: f5-e -->

---

## Answer Sheet

| Q | Your Answer | Confidence | Mark |
|---|-------------|------------|------|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |

**Mark**: ✅ = sure, 🚩 = guessed, ❓ = no idea

---

## Solutions

FAM-S Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`

Search for the corresponding question number.
