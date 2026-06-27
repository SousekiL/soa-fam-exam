# Day 4 — F2 Aggregate Models (Full Questions)

<!-- fam-set: {"topics":["F2"],"outcomes":['f2-a', 'f2-b', 'f2-c', 'f2-d', 'f2-e', 'f2-f', 'f2-g', 'f2-h', 'f2-i', 'f2-j', 'f2-k', 'f2-l', 'f2-m', 'f2-n'],"answers":"no"} -->

> T2 聚合模型限时练习 — 15 道 SOA FAM-S Sample 原题 | 限时 2h

---

## Question 1 (Sample 16)

16. Aggregate losses for a portfolio of policies are modeled as follows:

(i) The number of losses before any coverage modifications follows a Poisson distribution with mean $\lambda$.

(ii) The severity of each loss before any coverage modifications is uniformly distributed between 0 and $b$.

The insurer would like to model the effect of imposing an ordinary deductible, $d(0 < d < b)$, on each loss and reimbursing only a percentage, $c(0 < c \leq 1)$, of each loss in excess of the deductible.

It is assumed that the coverage modifications will not affect the loss distribution.

The insurer models its claims with modified frequency and severity distributions. The modified claim amount is uniformly distributed on the interval $[0, c(b - d)]$.

Determine the mean of the modified frequency distribution.

- [ ] 🚩
- [ ] **A.** $\lambda$
- [ ] **B.** $\lambda c$
- [ ] **C.** $\lambda \frac{d}{b}$
- [ ] **D.** $\lambda \frac{b - d}{b}$
- [ ] **E.** $\lambda c \frac{b - d}{b}$
<!-- fam: f2-a -->

---

## Question 2 (Sample 20)

20. Prescription drug losses, $S$, are modeled assuming the number of claims has a geometric distribution with mean 4, and the amount of each prescription is 40.

Calculate $E[(S - 100)_+]$.

- [ ] 🚩
- [ ] **A.** 60
- [ ] **B.** 82
- [ ] **C.** 92
- [ ] **D.** 114
- [ ] **E.** 146
<!-- fam: f2-b -->

---

## Question 3 (Sample 21)

21. At the beginning of each round of a game of chance the player pays 12.5. The player then rolls one die with outcome $N$. The player then rolls $N$ dice and wins an amount equal to the total of the numbers showing on the $N$ dice. All dice have 6 sides and are fair.

Calculate the probability that a player starting with 15,000 will have at least 15,000 after 1000 rounds using the normal approximation.

- [ ] 🚩
- [ ] **A.** 0.01
- [ ] **B.** 0.04
- [ ] **C.** 0.06
- [ ] **D.** 0.09
- [ ] **E.** 0.12
<!-- fam: f2-c -->

---

## Question 4 (Sample 24)

24. You own a light bulb factory. Your workforce is a bit clumsy – they keep dropping boxes of light bulbs. The boxes have varying numbers of light bulbs in them, and when dropped, the entire box is destroyed.

You are given:

- Expected number of boxes dropped per month: 50
- Variance of the number of boxes dropped per month: 100
- Expected value per box: 200
- Variance of the value per box: 400

You pay your employees a bonus if the value of light bulbs destroyed in a month is less than 8000.

Assuming independence and using the normal approximation, calculate the probability that you will pay your employees a bonus next month.

- [ ] 🚩
- [ ] **A.** 0.16
- [ ] **B.** 0.19
- [ ] **C.** 0.23
- [ ] **D.** 0.27
- [ ] **E.** 0.31
<!-- fam: f2-d -->

---

## Question 5 (Sample 25)

25. For a certain company, losses follow a Poisson frequency distribution with mean 2 per year, and the amount of a loss is 1, 2, or 3, each with probability $1/3$. Loss amounts are independent of the number of losses, and of each other.

An insurance policy covers all losses in a year, subject to an annual aggregate deductible of 2.

Calculate the expected claim payments for this insurance policy.

- [ ] 🚩
- [ ] **A.** 2.00
- [ ] **B.** 2.36
- [ ] **C.** 2.45
- [ ] **D.** 2.81
- [ ] **E.** 2.96
<!-- fam: f2-e -->

---

## Question 6 (Sample 31)

31. A company insures a fleet of vehicles. Aggregate losses have a compound Poisson distribution. The expected number of losses is 20. Loss amounts, regardless of vehicle type, have exponential distribution with $\theta = 200$.

To reduce the cost of the insurance, two modifications are to be made:

(i) A certain type of vehicle will not be insured. It is estimated that this will reduce loss frequency by $20\%$.
(ii) A deductible of 100 per loss will be imposed.

Calculate the expected aggregate amount paid by the insurer after the modifications.

- [ ] 🚩
- [ ] **A.** 1600
- [ ] **B.** 1940
- [ ] **C.** 2520
- [ ] **D.** 3200
- [ ] **E.** 3880
<!-- fam: f2-f -->

---

<!-- page 25 -->

---

## Question 7 (Sample 34)

34. Two types of insurance claims are made to an insurance company. For each type, the number of claims follows a Poisson distribution and the amount of each claim is uniformly distributed as follows:

|  Type of Claim | Poisson Parameter $\lambda$ for Number of Claims in one year | Range of Each Claim Amount  |
| --- | --- | --- |
|  I | 12 | (0, 1)  |
|  II | 4 | (0, 5)  |

The numbers of claims of the two types are independent and the claim amounts and claim numbers are independent.

Calculate the normal approximation to the probability that the total of claim amounts in one year exceeds 18.

- [ ] 🚩
- [ ] **A.** 0.37
- [ ] **B.** 0.39
- [ ] **C.** 0.41
- [ ] **D.** 0.43
- [ ] **E.** 0.45
<!-- fam: f2-g -->

---

<!-- page 28 -->

---

## Question 8 (Sample 35)

35. The number of annual losses has a Poisson distribution with a mean of 5. The size of each loss has a Pareto distribution with $\theta = 10$ and $\alpha = 2.5$. An insurance policy for the losses has an ordinary deductible of 5 per loss.

Calculate the expected value of the aggregate annual payments for this policy.

- [ ] 🚩
- [ ] **A.** 8
- [ ] **B.** 13
- [ ] **C.** 18
- [ ] **D.** 23
- [ ] **E.** 28
<!-- fam: f2-h -->

---

## Question 9 (Sample 41)

41. For a collective risk model the number of losses, $N$, has a Poisson distribution with $\lambda = 20$.

The common distribution of the individual losses has the following characteristics:

(i) $E[X] = 70$
(ii) $E[X \wedge 30] = 25$
(iii) $\operatorname{Pr}(X > 30) = 0.75$
(iv) $E[X^2 \mid X > 30] = 9000$

An insurance covers aggregate losses subject to an ordinary deductible of 30 per loss.

Calculate the variance of the aggregate payments of the insurance.

- [ ] 🚩
- [ ] **A.** 54,000
- [ ] **B.** 67,500
- [ ] **C.** 81,000
- [ ] **D.** 94,500
- [ ] **E.** 108,000
<!-- fam: f2-i -->

---

<!-- page 33 -->

---

## Question 10 (Sample 42)

42. For a collective risk model:

(i) The number of losses has a Poisson distribution with  $\lambda = 2$
(ii) The common distribution of the individual losses is:

|  x | f_{x}(x)  |
| --- | --- |
|  1 | 0.6  |
|  2 | 0.4  |

An insurance covers aggregate losses subject to a deductible of 3.

Calculate the expected aggregate payments of the insurance.

- [ ] 🚩
- [ ] **A.** 0.74
- [ ] **B.** 0.79
- [ ] **C.** 0.84
- [ ] **D.** 0.89
- [ ] **E.** 0.94
<!-- fam: f2-j -->

---

<!-- page 34 -->

---

## Question 11 (Sample 27)

27. The random variable for a loss, $X$, has the following characteristics:

|  x | F(x) | E(X ∧ x)  |
| --- | --- | --- |
|  0 | 0.0 | 0  |
|  100 | 0.2 | 91  |
|  200 | 0.6 | 153  |
|  1000 | 1.0 | 331  |

Calculate the mean excess loss for a deductible of 100.

- [ ] 🚩
- [ ] **A.** 250
- [ ] **B.** 300
- [ ] **C.** 350
- [ ] **D.** 400
- [ ] **E.** 450
<!-- fam: f2-k -->

---

<!-- page 22 -->

---

## Question 12 (Sample 28)

28. A dam is proposed for a river that is currently used for salmon breeding. You have modeled:

(i) For each hour the dam is opened the number of salmon that will pass through and reach the breeding grounds has a distribution with mean 100 and variance 900.

(ii) The number of eggs released by each salmon has a distribution with mean 5 and variance 5.

(iii) The number of salmon going through the dam each hour it is open and the numbers of eggs released by the salmon are independent.

Calculate the least number of whole hours the dam should be left open so the probability that 10,000 eggs will be released is greater than 95% using the normal approximation for the aggregate number of eggs released.

- [ ] 🚩
- [ ] **A.** 20
- [ ] **B.** 23
- [ ] **C.** 26
- [ ] **D.** 29
- [ ] **E.** 32
<!-- fam: f2-l -->

---

## Question 13 (Sample 45)

45. For an insurance policy:

(i) Losses can be 100, 200 or 300 with respective probabilities 0.2, 0.2, and 0.6.
(ii) The policy has an ordinary deductible of 150 per loss.
(iii) $Y^{P}$ is the claim payment per payment random variable.

Calculate $\operatorname{Var}(X^P)$.

- [ ] 🚩
- [ ] **A.** 1500
- [ ] **B.** 1875
- [ ] **C.** 2250
- [ ] **D.** 2625
- [ ] **E.** 3000
<!-- fam: f2-m -->

---

## Question 14 (Sample 58)

58. Aggregate losses are modeled as follows:

(i) The number of losses has a Poisson distribution with $\lambda = 3$.
(ii) The amount of each loss has a Burr distribution with $\alpha = 3, \theta = 2, \gamma = 1$.
(iii) The number of losses and the amounts of the losses are mutually independent.

Calculate the variance of aggregate losses.

- [ ] 🚩
- [ ] **A.** 12
- [ ] **B.** 14
- [ ] **C.** 16
- [ ] **D.** 18
- [ ] **E.** 20
<!-- fam: f2-n -->

---

<!-- page 47 -->

---

## Question 15 (Sample 64)

64. You are given the following loss data:

|  Size of Loss | Number of Claims | Ground-Up Total Losses  |
| --- | --- | --- |
|  0 – 99 | 1100 | 58,500  |
|  100 – 249 | 400 | 70,000  |
|  250 – 499 | 300 | 120,000  |
|  500 – 999 | 200 | 150,000  |
|  > 999 | 100 | 200,000  |
|  Total | 2100 | 598,500  |

Calculate the percentage reduction in loss costs by moving from a 100 deductible to a 250 deductible.

- [ ] 🚩
- [ ] **A.** 25%
- [ ] **B.** 27%
- [ ] **C.** 29%
- [ ] **D.** 31%
- [ ] **E.** 33%
<!-- fam: f2-a -->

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
| 11 | | | |
| 12 | | | |
| 13 | | | |
| 14 | | | |
| 15 | | | |

**Mark**: ✅ = sure, 🚩 = guessed, ❓ = no idea

---

## Solutions

FAM-S Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`

Search for the corresponding question number.
