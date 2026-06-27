<!-- source: 2024-10-exam-fam-l-sample-solutions.pdf | mistral ocr | tables inlined -->

# 2024-10-exam-fam-l-sample-solutions

<!-- page 0 -->

SOCIETY OF ACTUARIES

# FUNDAMENTALS OF ACTUARIAL MATHEMATICS
SYLLABUS TOPICS 7-10

# EXAM FAM SAMPLE SOLUTIONS

February 12, 2026

The weight of topics in these sample questions is not representative of the weight of topics on the exam. The syllabus indicates the exam weights by topic.

Versions:

July 1, 2022 Original version for FAM-L.

July 29, 2022 Updated term “expense reserve” to “expense policy value”.

August 8, 2022 Revised solution to questions 18.1 and 18.4

December 16, 2022 Added solutions for Fall 2022 exam questions

March 6, 2023 Fixed answer key typo in sample solution to 7.34 to match the exam answer key.

June 7, 2023 Fixed solution to 5.12.

July 19, 2024 Questions deleted for material removed from the syllabus (questions 3.10, 3.17, 18.1-18.11)

June 12, 2025 Question 7.41 added. (corrected February 12, 2026)

August 21, 2025 Question 5.13 added (corrected September 25, 2025)

November 12, 2025 Question 2.13 added

These solutions are written to provide evidence that the stated answer is correct and to offer at least one approach to solving the problem. There may be additional approaches that can be employed.

Copyright © Society of Actuaries

---

<!-- page 1 -->

Page 2
Copyright © Society of Actuaries

# Question 1.1

## Answer C

Answer C is false. If the purchaser of a single premium immediate annuity has higher mortality than expected, this reduces the number of payments that will be paid. Therefore, the Actuarial Present Value will be less and the insurance company will benefit. Therefore, single premium life annuities do not need to be underwritten.

The other items are true.

A: Life insurance is typically underwritten to prevent adverse selection as higher mortality than expected will result in the Actuarial Present Value of the benefits being higher than expected.

B: In some cases, such as direct marketed products for low face amounts, there may be very limited underwriting. The actuary would assume that mortality will be higher than normal, but the expenses related to selling the business will be low and partially offset the extra mortality.

D: If the insured’s occupation or hobby is hazardous, then the insured life may be rated.

E: If the purchaser of the pure endowment has higher mortality than expected, this reduces the number of endowments that will be paid. Therefore, the Actuarial Present Value will be less and the insurance company will benefit. Therefore, pure endowments do not need to be underwritten.

# Question 1.2

## Answer E

Insurers have an increased interest in combining savings and insurance products so Item E is false.

The other items are all true.

# Question 1.3

## Answer C

Key is that the benefit is linked to the performance of an investment fund. That is true only for C.

# Question 1.4

## Answer B

Key is that benefit is contingent upon being sick, but not related to long-term care. Replacing salary and benefits tied to being unable to work also fit best with B.

---

<!-- page 2 -->

# Question 2.1

## Answer: B

Since $S_0(t) = 1 - F_0(t) = \left(1 - \frac{t}{\omega}\right)^{\frac{1}{4}}$, we have $\ln [S_0(t)] = \frac{1}{4} \ln \left[\frac{\omega - t}{\omega}\right]$.

Then $\mu_t = -\frac{d}{dt} \log S_0(t) = \frac{1}{4} \frac{1}{\omega - t}$, and $\mu_{65} = \frac{1}{180} = \frac{1}{4} \frac{1}{\omega - 65} \Rightarrow \omega = 110$.

$$
e_{106} = \sum_{t=1}^{3} p_{106}, \text{ since } _{4} p_{106} = 0
$$

$$
p_{106} = \frac{S_0(106 + t)}{S_0(106)} = \frac{\left(1 - \frac{106 + t}{110}\right)^{1/4}}{\left(1 - \frac{106}{110}\right)^{1/4}} = \left(\frac{4 - t}{4}\right)^{1/4}
$$

$$
e_{106} = \sum_{i=1}^{i=4} p_{106} = \frac{1}{4^{0.25}} \left(1^{0.25} + 2^{0.25} + 3^{0.25}\right) = 2.4786
$$

Page 3

Copyright © Society of Actuaries

---

<!-- page 3 -->

# Question 2.2

## Answer: D

This is a mixed distribution for the population, since the vaccine will apply to all once available.

| Available? | S = # of survivors |
| --- | --- |
| (A) | Pr(A) | 2p | A | E(S|A) | Var(S|A) | E(S²|A) |
| Yes | 0.2 | 0.9702 | 97,020 | 2,891 | 9,412,883,291 |
| No | 0.8 | 0.9604 | 96,040 | 3,803 | 9,223,685,403 |
|  |  |  | E(S) |  | E(S²) |
|  |  |  | 96,236 |  | 9,261,524,981 |
|  |  |  | Var(S) | 157,285 |  |
|  |  |  | SD(S) | 397 |  |

As an example, the formulas for the "No" row are

$$
\Pr(\text{No}) = 1 - 0.2 = 0.8
$$

$_{2}p$ given $\mathrm{No} = (0.98$ during year 1)(0.98 during year 2) = 0.9604.$

$E(S \mid \mathrm{No}), \mathrm{Var}(S \mid \mathrm{No})$ and $E(S^2 \mid \mathrm{No})$ are just binomial, $n = 100,000$; p(success) = 0.9604

$E(S), E(S^2)$ are weighted averages,

$$
\mathrm{Var}(S) = E(S^2) - E(S)^2
$$

Or, by the conditional variance formula:

$$
\begin{array}{l}
\mathrm{Var}(S) = \mathrm{Var}[E(S \mid A)] + E[\mathrm{Var}(S \mid A)] \\
= 0.2(0.8)(97,020 - 96,040)^2 + 0.2(2,891) + 0.8(3,803) \\
= 153,664 + 3,621 = 157,285 \\
\end{array}
$$

$$
\mathrm{StdDev}(S) = 397
$$

Page 4

Copyright © Society of Actuaries

---

<!-- page 4 -->

# Question 2.3

Answer: A

$$
\begin{array}{l}
f_{x}(t) = -\frac{d}{dt} S_{x}(t) = -\frac{d}{dt} \left(e^{-\frac{B}{\ln c} (c^{x})(c^{t}-1)}\right) \\
= -e^{-\frac{B}{\ln c} (c^{x})(c^{t}-1)} \cdot \left(-\frac{B}{\ln c} \cdot c^{x}\right) \cdot c^{t} \cdot \ln c \\
= e^{-\frac{B}{\ln c} (c^{x})(c^{t}-1)} \cdot Bc^{x+t} \\
= 0.00027 \times 1.1^{x+t} \cdot e^{-\frac{0.00027}{\ln(1.1)} (1.1^{t}) (1.1^{t}-1)} \\
\end{array}
$$

$$
f_{50}(10) = 0.00027 \times 1.1^{50+10} \cdot e^{-\frac{0.00027}{\ln(1.1)} (1.1^{50}) (1.1^{10}-1)} = 0.04839
$$

Alternative Solution:

$$
f_{x}(t) = {}_{t} p_{x} \cdot \mu_{x+t}
$$

Then we can use the formulas given for Makeham with $A = 0$, $B = 0.00027$ and $c = 1.1$

$$
f_{x}(t) = \left(e^{-\frac{0.00027}{\ln(1.1)} (1.1^{50}) (1.1^{10}-1)}\right) \left(0.00027 \times 1.1^{50+10}\right) = 0.04839
$$

Copyright © Society of Actuaries

---

<!-- page 5 -->

Page 6
Copyright © Society of Actuaries

# Question 2.4

## Answer: E

$$
\begin{array}{l}
e_{75:10} = \int_{t=0}^{t=10} p_{75} dt \quad \text{where} \quad {}_t p_x = \frac{t+x}{x} \frac{p_0}{p_0} = \frac{1 - \frac{(t+x)^2}{10000}}{1 - \frac{x^2}{10000}} = \frac{10000 - (t+x)^2}{10000 - x^2} \quad \text{for} \quad 0 < t < 100 - x \\
= \int_{0}^{10} \frac{10000 - 75^2 - 150t - t^2}{10000 - 75^2} dt \\
= \frac{1}{4375} \cdot \left[ 4375t - 75t^2 - \frac{t^3}{3} \right]_{t=0}^{t=10} = 8.21
\end{array}
$$

# Question 2.5

## Answer: B

$$
\begin{array}{l}
e_{40} = e_{40:20} + {}_{20} p_{40} \cdot e_{60} \\
= 18 + (1 - 0.2)(25) \\
= 38 \\
\end{array}
$$

$$
\begin{array}{l}
e_{40} = e_{40:1} + p_{40} \cdot e_{41} \\
\Rightarrow e_{41} = \frac{e_{40} - e_{40:1}}{p_{40}} = \frac{e_{40} - p_{40}}{p_{40}} = \frac{38 - 0.997}{0.997} = 37.11434
\end{array}
$$

# Question 2.6

## Answer: C

$$
\begin{array}{l}
\mu_x = -\frac{d}{d_x} \ln S_0(x) = -\frac{1}{3} \frac{d}{d_x} \ln \left(1 - \frac{x}{60}\right) \\
= \frac{1}{180} \left(1 - \frac{x}{60}\right)^{-1} = \frac{1}{3(60 - x)}
\end{array}
$$

Therefore, $1000\mu_{35} = (1000)\frac{1}{3(25)} = \frac{1000}{75} = 13.3.$

---

<!-- page 6 -->

Page 7
Copyright © Society of Actuaries

# Question 2.7

## Answer: B

$$
\begin{array}{l}
{}_{20}q_{30} = \frac{S_0(30) - S_0(50)}{S_0(30)} = \frac{\left(1 - \frac{30}{250}\right) - \left(1 - \left[\frac{50}{100}\right]^2\right)}{1 - \frac{30}{250}} = \frac{\frac{220}{250} - \frac{3}{4}}{\frac{220}{250}} \\
= \frac{440 - 375}{440} = \frac{65}{440} = \frac{13}{88} = 0.1477
\end{array}
$$

# Question 2.8

## Answer: C

The 20-year female survival probability = $e^{-20\mu}$

The 20-year male survival probability = $e^{-30\mu}$

We want 1-year female survival = $e^{-\mu}$

Suppose that there were $M$ males and $3M$ females initially. After 20 years, there are expected to be $Me^{-30\mu}$ and $3Me^{-20\mu}$ survivors, respectively. At that time we have:

$$
\frac{3Me^{-20\mu}}{Me^{-30\mu}} = \frac{85}{15} \Rightarrow e^{10\mu} = \frac{85}{45} = \frac{17}{9} \Rightarrow e^{-\mu} = \left(\frac{9}{17}\right)^{1/10} = 0.938
$$

# Question 2.9

## Answer: E

The distribution is binomial with 10,000 trials.

$$
Var[L_{55}] = npq = 10,000(_{15}p_{50})(_{15}q_{50})
$$

$$
{}_{15}p_{50} = e^{[-\lambda(15) - \frac{B}{\ln C} \times e^{30(\lambda^{15} - 1)}]} = 0.837445
$$

$$
{}_{15}q_{50} = 1 - {}_{15}p_{50} = 0.162555
$$

$$
Var[L_{15}] = 10,000(0.837445)(0.162555) = 1361.3
$$

---

<!-- page 7 -->

Page 8
Copyright © Society of Actuaries

# Question 2.10

## Answer: A

$$
\begin{array}{l}
{}_{10} p_x = \frac{l_{x+10}}{l_x} = e^{-\int_{0}^{10} \mu_{y+z} \cdot dt} \Rightarrow \frac{400}{1000} = e^{-\int_{0}^{10} \beta t^2 \cdot dt} \Rightarrow 0.4 = e^{-\beta t^3 / 3} \int_{0}^{t} \\
\Rightarrow 0.4 = e^{-\beta \cdot 100^3 / 3} \Rightarrow \ln(0.4) = -\beta \left(\frac{1000}{3}\right) \Rightarrow \beta = -\ln(0.4)(0.003) = 0.0027489 \\
\end{array}
$$

# Question 2.11

## Answer: C

Let $l_{80} = 1000 \Rightarrow l_{81} = 960 \Rightarrow l_{82} = 902.4$

$$
\text{Answer} = \frac{l_{81.1} - l_{81.6}}{l_{80.6}} = \frac{(960)^{0.9} (902.4)^{0.1} - (960)^{0.4} (902.4)^{0.6}}{(0.4)(1000) + (0.6)(960)} = 0.02978
$$

The value for $l_{80}$ is arbitrary. Any other starting value gives the same result.

Another form for the survivors between 81 and 82 would be

$$
\begin{array}{l}
\mu = -\ln(902 / 960) = 0.0095833; \\
l_{81.1} = 960 \times e^{-0.1 \times 0.0095833} = 959.08; \\
l_{81.6} = 960 \times e^{-0.6 \times 0.0095833} = 954.496. \\
\end{array}
$$

# Question 2.12

## Answer: A

$$
\begin{array}{l}
E[T_0] = \int_{0}^{8} p_0 dt = \int_{0}^{8} \left(1 - \frac{t^2 + t}{72}\right) dt \rightarrow \frac{1}{72} \left[72t - \frac{t^3}{3} - \frac{t^2}{2}\right]_{0}^{8} = 5.1852 \\
E[T_0^2] = 2 \int_{0}^{8} \left( p_0 \times t \right) dt = \frac{2}{72} \int_{0}^{8} (72t - t^3 - t^2) dt = \frac{2}{72} \left[36t^2 - \frac{t^4}{4} - \frac{t^3}{3}\right]_{0}^{8} = 30.815 \\
\end{array}
$$

$$
\text{Var}[T_0] = E[T_0^2] - (E[T_0])^2 = 3.9287
$$

---

<!-- page 8 -->

Question 2.13

Answer: D

$$
\begin{array}{l}
\mu_{x} = 1.035 A^{SULT} + 0.01 + 1.035 B^{SULT} \times (c^{SULT})^{\mathrm{x}} = 1.035 \left[ A^{SULT} + B^{SULT} (c^{SULT})^{\mathrm{x}} \right] + 0.01 \\
\mu_{x} = 1.035 \mu^{SULT} + 0.01 \\
{}_{4} p_{89} = \exp \left[ - \int_{0}^{4} (1.035 \mu_{89+t}^{SULT} + 0.01) dt \right] = \exp \left[ - 1.035 \int_{0}^{4} \mu_{89+t}^{SULT} dt - \int_{0}^{4} 0.01 dt \right] \\
= \left[ {}_{4} p_{89}^{SULT} \right]^{1.035} e^{-4 \times 0.01} = \left[ \frac{29,183.3}{45,995.6} \right]^{1.035} (0.96079) = 0.59996 \\
{}_{4} q_{89} = 1 - 0.59996 = 0.40004 \\
\end{array}
$$

Page 9
Copyright © Society of Actuaries

---

<!-- page 9 -->

# Question 3.1

## Answer: B

Under constant force over each year of age, $l_{x+k} = (l_x)^{1-k}(l_{x+1})^k$ for $x$ an integer and $0 \leq k \leq 1$.

$$
{}_{2|3} q_{[60] + 0.75} = \frac{l_{[60] + 2.75} - l_{[60] + 5.75}}{l_{[60] + 0.75}}
$$

$$
l_{[60] + 0.75} = (80,000)^{0.25}(79,000)^{0.75} = 79,249
$$

$$
l_{[60] + 2.75} = (77,000)^{0.25}(74,000)^{0.75} = 74,739
$$

$$
l_{[60] + 5.75} = (67,000)^{0.25}(65,000)^{0.75} = 65,494
$$

$$
{}_{2|3} q_{[60] + 0.75} = \frac{l_{[60] + 2.75} - l_{[60] + 5.75}}{l_{[60] + 0.75}} = \frac{74,739 - 65,494}{79,249} = 0.11679
$$

$$
1000_{2|3} q_{[60] + 0.75} = 116.8
$$

# Question 3.2

## Answer: D

$$
l_{65+1} = 1000 - 40 = 960
$$

$$
l_{66+1} = 955 - 45 = 910
$$

$$
\hat{e}_{[65]} = \int_0^1 p_{[65]} dt + p_{[65]} \int_0^1 p_{66} dt + p_{[65]} p_{66} \hat{e}_{67}
$$

$$
15.0 = \left[1 - \left(\frac{1}{2}\right)\left(\frac{40}{1000}\right)\right] + \frac{960}{1000} \left[1 - \left(\frac{1}{2}\right)\left(\frac{50}{960}\right)\right] + \left(\frac{960}{1000}\right) \left(\frac{910}{960}\right) \hat{e}_{67}
$$

$$
\hat{e}_{67} = \frac{15(1000) - (980 + 935)}{910} = 14.37912
$$

$$
\hat{e}_{[66]} = \int_0^1 p_{[66]} dt + p_{[66]} \hat{e}_{67} = \left[1 - \left(\frac{1}{2}\right)\left(\frac{45}{955}\right)\right] + \left(\frac{910}{955}\right) \hat{e}_{67}
$$

$$
\hat{e}_{[66]} = \left[1 - \left(\frac{1}{2}\right)\left(\frac{45}{955}\right)\right] + \left(\frac{910}{955}\right) (14.37912) = 14.678
$$

Note that because deaths are uniformly distributed over each year of age, $\int_0^1 p_s dt = 1 - 0.5q_s$.

Page 10
Copyright © Society of Actuaries

---

<!-- page 10 -->

Page 11
Copyright © Society of Actuaries

# Question 3.3

## Answer: E

$$
\begin{array}{l}
{}_{2.2} q_{[51]+0.5} = \frac{l_{[51]+0.5} - l_{53.7}}{l_{[51]+0.5}} \\
l_{[51]+0.5} = 0.5 l_{[51]} + 0.5 l_{[51]+1} = 0.5(97,000) + 0.5(93,000) = 95,000 \\
l_{53.7} = 0.3 l_{53} + 0.7 l_{54} = 0.3(89,000) + 0.7(83,000) = 84,800 \\
{}_{2.2} q_{[51]+0.5} = \frac{95,000 - 84,800}{95,000} = 0.1074 \\
10,000
{}_{2.2} q_{[51]+0.5} = 1,074 \\
\end{array}
$$

# Question 3.4

## Answer: B

Let $S$ denote the number of survivors.

This is a binomial random variable with $n = 4000$ and success probability $\frac{21,178.3}{99,871.1} = 0.21206$

$$
E(S) = 4,000(0.21206) = 848.24
$$

The variance is $Var(S) = (0.21206)(1 - 0.21206)(4,000) = 668.36$

$$
StdDev(S) = \sqrt{668.36} = 25.853
$$

The 90% percentile of the standard normal is 1.282

Let $S^*$ denote the normal distribution with mean 848.24 and standard deviation 25.853. Since $S$ is discrete and integer-valued, for any integer $s$,

$$
\begin{array}{l}
\Pr(S \geq s) = \Pr(S > s - 0.5) \approx \Pr(S^* > s - 0.5) \\
= \Pr\left(\frac{S^* - 848.24}{25.853} > \frac{s - 0.5 - 848.24}{25.853}\right) \\
= \Pr\left(Z > \frac{s - 0.5 - 848.24}{25.853}\right) \\
\end{array}
$$

For this probability to be at least 90%, we must have $\frac{s - 0.5 - 848.24}{25.853} < -1.282$

$$
\Rightarrow s < 815.6
$$

So $s = 815$ is the largest integer that works.

---

<!-- page 11 -->

Page 12
Copyright © Society of Actuaries

# Question 3.5

## Answer: E

### Using UDD

$$
\begin{array}{l}
l_{63.4} = (0.6)66,666 + (0.4)(55,555) = 62,221.6 \\
l_{65.9} = (0.1)(44,444) + (0.9)(33,333) = 34,444.1 \\
\end{array}
$$

$$
{}_{3.4|2.5} q_{60} = \frac{l_{63.4} - l_{65.9}}{l_{60}} = \frac{62,221.6 - 34,444.1}{99,999} = 0.277778 \tag{a}
$$

### Using constant force

$$
\begin{array}{l}
l_{63.4} = l_{63} \left(\frac{l_{64}}{l_{63}}\right)^{0.4} = l_{63}^{0.6} l_{64}^{0.4} \\
= \left(66,666^{0.6}\right) \left(55,555^{0.4}\right) \\
= 61,977.2 \\
\end{array}
$$

$$
\begin{array}{l}
l_{65.9} = l_{65}^{0.1} l_{66}^{0.9} = \left(44,444^{0.1}\right) \left(33,333^{0.9}\right) \\
= 34,305.9 \\
\end{array}
$$

$$
\begin{array}{l}
{}_{3.4|2.5} q_{60} = \frac{61,977.2 - 34,305.9}{99.999} \\
= 0.276716 \tag{b} \\
\end{array}
$$

$$
100,000(a - b) = 100,000(0.277778 - 0.276716) = 106
$$

# Question 3.6

## Answer: D

$$
\begin{array}{l}
e_{[61]} = e_{[61]\bar{3}]} + {}_{3} p_{[61]}(e_{64}) \\
p_{[61]} = 0.90, \\
{}_{2} p_{[61]} = 0.9(0.88) = 0.792, \\
{}_{3} p_{[61]} = 0.792(0.86) = 0.68112 \\
\end{array}
$$

$$
\begin{array}{l}
e_{[61]\bar{3}]} = \sum_{\bar{k}=1}^{3} {}_{k} p_{[61]} = 0.9 + 0.792 + 0.68112 = 2.37312 \\
e_{[61]} = 2.37312 + 0.68112 e_{64} = 2.37312 + 0.68112(5.10) = 5.847 \\
\end{array}
$$

---

<!-- page 12 -->

Page 13
Copyright © Society of Actuaries

# Question 3.7

## Answer: B

$$
\begin{array}{l}
{}_{2.5} q_{[50]+0.4} = 1 - {}_{2.5} p_{[50]+0.4} = 1 - {}_{2.9} p_{[50]} / \left(p_{[50]}\right)^{0.4} \\
= 1 - \left\{p_{[50]} p_{[50]+1} \left(p_{52}\right)^{0.9} \right\} / \left(1 - q_{[50]}\right)^{0.4} \\
= 1 - \left\{\left(1 - q_{[50]}\right) \left(1 - q_{[50]+1}\right) \left(1 - q_{52}\right)^{0.9} \right\} / \left(1 - q_{[50]}\right)^{0.4} \\
= 1 - \left\{\left(1 - 0.0050\right) \left(1 - 0.0063\right) \left(1 - 0.0080\right)^{0.9} \right\} / \left(1 - 0.0050\right)^{0.4} \\
= 0.01642
\end{array}
$$

$$
1000_{2.5} q_{[50]+0.4} = 16.42
$$

# Question 3.8

## Answer: B

$$
E(N) = 1000 \left(_{40} p_{35} + {}_{40} p_{45}\right) = 1000 \left(\frac{85,203.5}{99,556.7} + \frac{61,184.9}{99,033.9}\right) = 1473.65
$$

$$
Var(N) = 1000_{40} p_{35} \left(1 - {}_{40} p_{35}\right) + 1000_{40} p_{45} \left(1 - {}_{40} p_{45}\right) = 359.50
$$

$$
\text{Since } 1473.65 + 1.645\sqrt{359.50} = 1504.84
$$

$$
N = 1505
$$

---

<!-- page 13 -->

Page 14
Copyright © Society of Actuaries

Question 3.9

Answer: E

From the SULT, we have:

$$
\begin{array}{l}
{}_{25}P_{20} = \frac{l_{45}}{l_{20}} = \frac{99,033.9}{100,000.0} = 0.99034 \\
{}_{25}P_{45} = \frac{l_{70}}{l_{45}} = \frac{91,082.4}{99,033.9} = 0.91971 \\
\end{array}
$$

The expected number of survivors from the sons is 1980.68 with variance 19.133.

The expected number of survivors from fathers is 1839.42 with variance 147.687.

The total expected number of survivors is therefore 3820.10.

The standard deviation of the total expected number of survivors is therefore

$$
\sqrt{19.133 + 147.687} = \sqrt{166.82} = 12.916
$$

The $99^{\text{th}}$ percentile equals $3820.10 + (2.326)(12.916) = 3850$

Question 3.10 DELETED

---

<!-- page 14 -->

Question 3.11

Answer: B

$$
{ } _ { 2 . 5 } q _ { 5 0 } = { } _ { 2 } q _ { 5 0 } + { } _ { 2 } p _ { 5 0 } \quad { } _ { 0 . 5 } q _ { 5 2 } = 0 . 0 2 + ( 0 . 9 8 ) \left( \frac { 0 . 5 } { 2 } \right) ( 0 . 0 4 ) = 0 . 0 2 9 8
$$

Question 3.12

Answer: C

$$
\begin{array}{l}
{ } _ { 3 . 5 } p _ { [ 6 1 ] } - { } _ { 3 . 5 } p _ { [ 6 0 ] + 1 } = { } _ { 0 . 5 } p _ { 6 4 } \left( { } _ { 3 } p _ { [ 6 1 ] } - { } _ { 3 } p _ { [ 6 0 ] + 1 } \right) \\
= \left(\frac {l _ {6 5}}{l _ {6 4}}\right) ^ {0. 5} \left(\frac {l _ {6 4}}{l _ {[ 6 1 ]}} - \frac {l _ {6 4}}{l _ {[ 6 0 ] + 1}}\right) \\
= \left(\frac {4 0 1 6}{5 7 3 7}\right) ^ {0. 5} \left(\frac {5 7 3 7}{8 6 5 4} - \frac {5 7 3 7}{9 6 0 0}\right) \\
= 0. 0 5 4 6 6 \\
\end{array}
$$

Question 3.13

Answer: B

$$
\begin{array}{l}
\hat {e} _ {[ 5 8 ] + 2} = e _ {[ 5 8 ] + 2} + 0. 5 \\
e _ {[ 5 8 ] + 2} = p _ {[ 5 8 ] + 2} \left(1 + e _ {6 1}\right) = p _ {[ 5 8 ] + 2} \left[ 1 + \frac {e _ {6 0}}{p _ {6 0}} - 1 \right] \\
= \frac {l _ {6 1}}{l _ {[ 5 8 ] + 2}} \times \frac {e _ {6 0}}{p _ {6 0}} = \frac {2 2 1 0}{3 5 4 8} \times \frac {1}{(2 2 1 0 / 3 9 0 4)} = \frac {3 9 0 4}{3 5 4 9} = 1. 1 0 0 3 3 8 \\
\hat {e} _ {[ 5 8 ] + 2} = 1. 1 0 0 3 3 8 + 0. 5 = 1. 6 \\
\end{array}
$$

Copyright © Society of Actuaries

---

<!-- page 15 -->

# Question 3.14

## Answer: C

We need to determine  $3|2.5q_{90}$ .

$$
{ } _ { 3 | 2 . 5 } q _ { 9 0 } = \frac { l _ { 9 0 + 3 } - l _ { 9 0 + 3 + 2 . 5 } } { l _ { 9 0 } } = \frac { l _ { 9 3 } - l _ { 9 5 . 5 } } { l _ { 9 0 } } = \frac { l _ { 9 3 } - ( l _ { 9 5 } - 0 . 5 d _ { 9 5 } ) } { l _ { 9 0 } } = \frac { 8 2 5 - [ 6 0 0 - 0 . 5 ( 2 4 0 ) ] } { 1 , 0 0 0 } = 0 . 3 4 5 0
$$

where  $l_{90} = 1,000, l_{93} = 825$ ,  $l_{97} = \frac{d_{97}}{q_{97}} = \frac{72}{1} = 72$ ,  $l_{96} = \frac{l_{97}}{p_{96}} = \frac{72}{0.2} = 360$ ,

$$
l _ {9 5} = \frac {l _ {9 6}}{p _ {9 5}} = \frac {3 6 0}{1 - 0 . 4} = 6 0 0, \text { and } d _ {9 5} = l _ {9 5} - l _ {9 6} = 6 0 0 - 3 6 0 = 2 4 0.
$$

# Question 3.15

## Answer: A

$$
\mu_ {2 5} = \frac {- s ^ {\prime} (2 5)}{s (2 5)} = \frac {0 . 5 (0 . 0 1) (1 - 0 . 0 1 \times 2 5) ^ {- 0 . 5}}{(1 - 0 . 0 1 \times 2 5) ^ {0 . 5}} = 0. 0 0 6 6 7
$$

# Question 3.16

## Answer: C

|  [x] | q_{[x]} | q_{[x]+1} | q_{[x]+2} | q_{[x+3]} | x+3  |
| --- | --- | --- | --- | --- | --- |
|  52 | 0.030 | 0.043 | 0.057 | 0.072 | 55  |

$$
1 0 0 0 \left(0. 6 | 1. 5 q _ {[ 5 2 ] + 1. 7}\right) = 1 0 0 0 \frac {l _ {[ 5 2 ] + 2 . 3} - l _ {[ 5 2 ] + 3 . 8}}{l _ {[ 5 2 ] + 1 . 7}}
$$

$l_{[52]} = 1000$  (arbitrary, for convenience; any other value would work and give the same answer)

$$
l _ {[ 5 2 ] + 1} = 1 0 0 0 (1 - 0. 0 3) = 9 7 0
$$

$$
l _ {[ 5 2 ] + 2} = 9 7 0 (1 - 0. 0 4 3) = 9 2 8. 2 9
$$

$$
l _ {5 5} = 9 2 8. 2 9 (1 - 0. 0 5 7) = 8 7 5. 3 7 7 5
$$

$$
l _ {5 6} = 8 7 5. 3 7 7 5 (1 - 0. 0 7 2) = 8 1 2. 3 5 0 3
$$

$$
l _ {[ 5 2 ] + 2. 3} = (0. 7) l _ {[ 5 2 ] + 2} + (0. 3) l _ {5 5} = 9 1 2. 4 2
$$

$$
l _ {[ 5 2 ] + 3. 8} = l _ {5 5. 8} = (0. 2) l _ {5 5} + (0. 8) l _ {5 6} = 8 2 4. 9 6
$$

$$
l _ {[ 5 2 ] + 1. 7} = (0. 3) l _ {[ 5 2 ] + 1} + (0. 7) l _ {[ 5 2 ] + 2} = 9 4 0. 8 0
$$

$$
1 0 0 0 \left(0. 6 | 1. 5 q _ {[ 5 2 ] + 1. 7}\right) = 1 0 0 0 \frac {9 1 2 . 4 2 - 8 2 4 . 9 6}{9 4 0 . 8 0} = 9 2. 9 6
$$

Page 16
Copyright © Society of Actuaries

---

<!-- page 16 -->

Page 17
Copyright © Society of Actuaries

Question 3.17 DELETED

---

<!-- page 17 -->

Page 18
Copyright © Society of Actuaries

# Question 4.1

## Answer: A

$$
E[Z] = 2 \cdot A_{40} - {}_{20}E_{40} \cdot A_{60} = (2)(0.36987) - (0.51276)(0.62567) = 0.41892
$$

$E[Z^2] = 0.24954$ which is given in the problem.

$$
Var(Z) = E[Z^2] - (E[Z])^2 = 0.24954 - 0.41892^2 = 0.07405
$$

$$
SD(Z) = \sqrt{0.07405} = 0.27212
$$

An alternative way to obtain the mean is $E[Z] = 2A_{40:201}^{1} + {}_{20}A_{40}$. Had the problem asked for the evaluation of the second moment, a formula is

$$
E[Z^2] = (2^2)\left(^{2}A_{40:201}^{1}\right) + (v^2)^{20}\left(_{20}p_{40}\right)\left(^{2}A_{60}\right)
$$

# Question 4.2

## Answer: D

|  Half-year | PV of Benefit | $PV > 277,000$ if and only if (x) dies in the $2^{\text{nd}}$ or $3^{\text{rd}}$ half years.  |
| --- | --- | --- |
|  1 | $300,000v^{0.5} = (300,000)(1.09)^{-1} = 275,229$  |   |
|  2 | $330,000v^{1} = (330,000)(1.09)^{-2} = 277,754$  |   |
|  3 | $360,000v^{1.5} = (360,000)(1.09)^{-3} = 277,986$  |   |
|  4 | $390,000v^{2} = (390,000)(1.09)^{-4} = 276,286$  |   |

Under CF assumption, $_{0.5}p_x = {}_{0.5}p_{x+0.5} = (0.84)^{0.5} = 0.9165$ and

$_{0.5}p_{x+1} = {}_{0.5}p_{x+1.5} = (0.77)^{0.5} = 0.8775$. Then the probability of dying in the $2^{\text{nd}}$ or $3^{\text{rd}}$ half-years is

$$
\left(_{0.5}p_x\right)\left(1 - {}_{0.5}p_{x+0.5}\right) + \left(p_x\right)\left(1 - {}_{0.5}p_{x+1}\right) = (0.9165)(0.0835) + (0.84)(0.1225) = 0.1794
$$

---

<!-- page 18 -->

Page 19
Copyright © Society of Actuaries

# Question 4.3

## Answer: D

$$
A_{60:\bar{3}i} = q_{60}v + (1 - q_{60})q_{60+1}v^2 + (1 - q_{60})(1 - q_{60+1})v^3 = 0.86545
$$

$$
q_{60+1} = \frac{A_{60:\bar{3}i} - q_{60}v - (1 - q_{60})v^3}{(1 - q_{60})v^2 - (1 - q_{60})v^3} = \frac{0.86545 - \frac{0.01}{1.05} - \frac{0.99}{1.05^3}}{\frac{0.99}{1.05^2} - \frac{0.99}{1.05^3}} = 0.017 \text{ when } v = 1/1.05.
$$

The primes indicate calculations at $4.5\%$ interest.

$$
\begin{array}{l}
A_{60:\bar{3}i}' = q_{60}v' + (1 - q_{60})q_{60+1}v'^2 + (1 - q_{60})(1 - q_{60+1})v'^3 \\
= \frac{0.01}{1.045} + \frac{0.99(0.017)}{1.045^2} + \frac{0.99(0.983)}{1.045^3} \\
= 0.87777 \\
\end{array}
$$

# Question 4.4

## Answer: A

$$
\begin{array}{l}
Var(Z) = E(Z^2) - E(Z)^2 \\
E(Z) = E\left[(1 + 0.2T)(1 + 0.2T)^{-2}\right] = E\left[(1 + 0.2T)^{-1}\right] \\
= \int_{0}^{40} \frac{1}{(1 + 0.2t)} f_T(t) dt = \frac{1}{40} \int_{0}^{40} \frac{1}{1 + 0.2t} dt \\
= \frac{1}{40} \left. \frac{1}{0.2} \ln (1 + 0.2t) \right|_{0}^{40} = \frac{1}{8} \ln(9) = 0.27465 \\
\end{array}
$$

$$
\begin{array}{l}
E(Z^2) = E\left\{(1 + 0.2T)^2 \left[(1 + 0.2T)^{-2}\right]^2\right\} = E\left[(1 + 0.2T)^{-2}\right] \\
= \int_{0}^{40} \frac{1}{(1 + 0.2t)^2} f_T(t) = \frac{1}{40} \left. \frac{1}{0.2} \left[ \frac{-1}{(1 + 0.2t)} \right]_{0}^{40} \right. \\
= \frac{1}{8} \left(1 - \frac{1}{9}\right) = \frac{1}{9} = 0.11111 \\
\end{array}
$$

$$
Var(Z) = 0.11111 - (0.27465)^2 = 0.03568
$$

---

<!-- page 19 -->

Page 20
Copyright © Society of Actuaries

# Question 4.5

## Answer: C

The earlier the death (before year 30), the larger the loss. Since we are looking for the $95^{\text{th}}$ percentile of the present value of benefits random variable, we must find the time at which $5\%$ of the insureds have died. The present value of the death benefit for that insured is what is being asked for.

$$
\begin{array}{l}
l_{45} = 99,033.9 \Rightarrow 0.95 l_{45} = 94,082.2 \\
l_{65} = 94,579.7 \\
l_{66} = 94,020.3 \\
\end{array}
$$

So, the time is between ages 65 and 66, i.e., time 20 and time 21.

$$
\begin{array}{l}
l_{65} - l_{66} = 94,579.7 - 94,020.3 = 559.4 \\
l_{65 + t} - l_{66} = 94,579.7 - 94,082.2 = 497.5 \\
497.5 / 559.4 = 0.8893 \\
\end{array}
$$

The time just before the last $5\%$ of deaths is expected to occur is: $20 + 0.8893 = 20.8893$

The present value of death benefits at this time is:

$$
100,000 e^{-20.8893(0.05)} = 35,188
$$

# Question 4.6

## Answer: B

|  Time | Age | $q_s^{SULT}$ | Improvement factor | $q_s$  |
| --- | --- | --- | --- | --- |
|  0 | 70 | 0.010413 | 100.00% | 0.010413  |
|  1 | 71 | 0.011670 | 95.00% | 0.011087  |
|  2 | 72 | 0.013081 | 90.25% | 0.011806  |

$$
\begin{array}{l}
v = 1 / 1.05 = 0.952381 \\
EPV = 1,000 [0.010413v + 0.989587(0.011087)v^2 + 0.989587(0.988913)(0.011806)v^3] \\
= 29.85 \\
\end{array}
$$

---

<!-- page 20 -->

Page 21
Copyright © Society of Actuaries

# Question 4.7

## Answer: B

$$
\begin{array}{l}
\operatorname{Var}(Z) = 0.10E[Z] \Rightarrow v^{50}_{25} p_x (1 - {}_{25} p_x) = 0.10 \cdot v^{25}_{25} p_x \\
\Rightarrow \frac{(1 - 0.57)}{(1 + i)^{50}} = 0.10 \times \frac{1}{(1 + i)^{25}} \\
\Rightarrow (1 + i)^{25} = \frac{0.43}{0.10} = 4.3 \Rightarrow i = 0.06
\end{array}
$$

# Question 4.8

## Answer: C

Let $A_{51}^{SULT}$ designate $A_{51}$ using the Standard Ultimate Life Table at 5%.

$$
\begin{array}{l}
\mathrm{APV} \text{ (insurance)} = 1000 \left(\frac{1}{1.04}\right) \left(q_{50} + p_{50} A_{51}^{SULT}\right) \\
= 1000 \left(\frac{1}{1.04}\right) \left[ 0.001209 + (1 - 0.001209)(0.19780) \right] \\
= 191.12
\end{array}
$$

# Question 4.9

## Answer: D

$$
\begin{array}{l}
A_{55} = A_{35:15}^{1} + A_{35:15}^{1} A_{50} \\
0.32 = 0.25 + 0.14 A_{50} \\
A_{50} = \frac{0.07}{0.14} = 0.50
\end{array}
$$

---

<!-- page 21 -->

# Question 4.10

## Answer: D

Drawing the benefit payment pattern:

![img-0.jpeg](_assets/2024-10-exam-fam-l-sample-solutions/p21-i0-img-0.jpeg)

$$
E [ Z ] = _ {1 0} E _ {s} \times \bar {A} _ {x + 1 0} + _ {2 0} E _ {s} \times \bar {A} _ {x + 2 0} - 2 _ {3 0} E _ {s} \times \bar {A} _ {x + 3 0}
$$

# Question 4.11

## Answer: A

$$
\begin{array}{l} V a r \left(Z _ {2}\right) = (1 0 0 0) ^ {2} \left[ ^ {2} A _ {x: n ]} - \left(A _ {x: n ]}\right) ^ {2} \right] = 1 5, 0 0 0 \\ = (1 0 0 0) ^ {2} \left(^ {2} A _ {x: n ]} ^ {1} + ^ {2} A _ {x: n ]} ^ {1}\right) - (1 0 0 0) ^ {2} \left[ A _ {x: n ]} ^ {1} + A _ {x n ]} ^ {1} \right] ^ {2} \\ = (1 0 0 0) ^ {2} ^ {2} A _ {x: n ]} ^ {1} + (1 0 0 0) ^ {2} ^ {2} A _ {x: n ]} ^ {1} - (1 0 0 0) ^ {2} \left(A _ {x: n ]} ^ {1}\right) ^ {2} - (1 0 0 0) ^ {2} \left(A _ {x n ]} ^ {1}\right) ^ {2} \\ - 2 (1 0 0 0) ^ {2} \left(A _ {x: n ]} ^ {1}\right) \left(A _ {x n ]} ^ {1}\right) \\ = (1 0 0 0) ^ {2} \left[ ^ {2} A _ {x: n ]} ^ {1} - \left(A _ {x: n ]} ^ {1}\right) ^ {2} \right] + \left(1 0 0 0 ^ {2} ^ {2} A _ {x: n ]} ^ {1}\right) - \left(1 0 0 0 A _ {x: n ]} ^ {1}\right) ^ {2} \\ - \left(1 0 0 0 A _ {x: n ]} ^ {1}\right) ^ {2} - (2) \left(1 0 0 0 A _ {x: n ]} ^ {1}\right) \left(1 0 0 0 A _ {x n ]} ^ {1}\right) \\ = V \left(Z _ {1}\right) + (1 0 0 0) \left(1 0 0 0 ^ {2} A _ {x: n ]} ^ {1}\right) - \left(1 0 0 0 A _ {x n ]} ^ {1}\right) ^ {2} - \left(1 0 0 0 A _ {x: n ]} ^ {1}\right) ^ {2} \\ - (2) \left(1 0 0 0 A _ {x: n ]} ^ {1}\right) \left(1 0 0 0 A _ {x n ]} ^ {1}\right) \\ \end{array}
$$

$$
1 5, 0 0 0 = \operatorname {V a r} \left(Z _ {1}\right) + (1 0 0 0) (1 3 6) - (2 0 9) ^ {2} - 2 (5 2 8) (2 0 9)
$$

Therefore,  $Var\left(Z_{1}\right) = 15,000 - 136,000 + 43,681 + 220,704 = 143,385$ .

Page 22
Copyright © Society of Actuaries

---

<!-- page 22 -->

Page 23
Copyright © Society of Actuaries

# Question 4.12

## Answer: C

$$
Z _ {3} = 2 Z _ {1} + Z _ {2} \text{ so that } \operatorname{Var} \left(Z _ {3}\right) = 4 \operatorname{Var} \left(Z _ {1}\right) + \operatorname{Var} \left(Z _ {2}\right) + 4 \operatorname{Cov} \left(Z _ {1}, Z _ {2}\right)
$$

where $\operatorname{Cov}\left(Z_1,Z_2\right) = \underbrace{E\left[Z_1Z_2\right]}_{=0} - E\left[Z_1\right]E\left[Z_2\right] = -(1.65)(10.75)$

$$
\begin{array}{l}
\operatorname{Var} \left(Z _ {3}\right) = 4 (46.75) + 50.78 - 4 (1.65) (10.75) \\
= 166.83 \\
\end{array}
$$

# Question 4.13

## Answer: C

$$
\begin{array}{l}
2 | 2 A _ {65} = \underbrace {\nu^ {3}}_{\text{payment year 3}} \underbrace {2 P _ {[ 65 ]}} _ {\text{Lives 2 years}} \times \underbrace {q _ {[ 65 ] + 2}} _ {\text{Die year 3}} \\
+ \underbrace {\nu^ {4}}_{\text{payment year 4}} \underbrace {3 P _ {[ 65 ]}} _ {\text{Lives 3 years}} \times \underbrace {q _ {65 + 3}} _ {\text{Die year 4}} \\
= \left(\frac {1}{1.04}\right) ^ {3} (0.92) (0.9) (0.12) \\
+ \left(\frac {1}{1.04}\right) ^ {4} (0.92) (0.9) (0.88) (0.14) \\
= 0.088 + 0.087 = 0.176 \\
\end{array}
$$

The actuarial present value of this insurance is therefore $2000 \times 0.176 = 352$.

---

<!-- page 23 -->

Page 24
Copyright © Society of Actuaries

# Question 4.14

## Answer: E

Out of 400 lives initially, we expect $400_{25}p_{60} = 400\frac{l_{65}}{l_{60}} = 400\left(\frac{61,184.9}{96,634.1}\right) = 253.26$ survivors

The standard deviation of the number of survivors is $\sqrt{400_{25}p_{60}(1 - _{25}p_{60})} = 9.639$

To ensure $86\%$ funding, using the normal distribution table, we plan for $253.26 + 1.08(9.639) = 263.67$

The initial fund must therefore be $F = (264)(5000)\left(\frac{1}{1.05}\right)^{25} = 389,800$.

# Question 4.15

## Answer: E

$$
\begin{array}{l}
E [ Z ] = \int_ {0} ^ {\infty} b _ {t} \cdot v ^ {t} \cdot_ {t} p _ {x} \cdot \mu_ {x + t} d t = \int_ {0} ^ {\infty} e ^ {0. 0 2 t} \cdot e ^ {- 0. 0 6 t} \cdot e ^ {- 0. 0 4 t} \cdot 0. 0 4 d t \\
= 0. 0 4 \int_ {0} ^ {\infty} e ^ {- 0. 0 8 t} d t = \frac {0 . 0 4}{0 . 0 8} = \frac {1}{2} \\
\end{array}
$$

$$
E \left[ Z ^ {2} \right] = \int_ {0} ^ {\infty} \left(b _ {t} \cdot v ^ {t}\right) ^ {2} \cdot_ {t} p _ {x} \cdot \mu_ {x + t} d t = \int_ {0} ^ {\infty} \left(e ^ {0. 0 4 t}\right) \left(e ^ {- 0. 1 2 t}\right) \left(0. 0 4 e ^ {- 0. 0 4}\right) d t = \frac {0 . 0 4}{0 . 1 2} = \frac {1}{3}
$$

$$
\operatorname {Var} [ Z ] = \frac {1}{3} - \left(\frac {1}{2}\right) ^ {2} = \frac {1}{1 2} = 0. 0 8 3 3
$$

---

<!-- page 24 -->

Page 25
Copyright © Society of Actuaries

# Question 4.16

## Answer: D

$$
A _ {[ 5 0 ]: 3 ]} ^ {1} = v q _ {[ 5 0 ]} + v ^ {2} p _ {[ 5 0 ]} q _ {[ 5 0 ] + 1} + v ^ {3} p _ {[ 5 0 ]} p _ {[ 5 0 ] + 1} q _ {5 2}
$$

where:  $\nu = \frac{1}{1.04}$

$$
\begin{array}{l} q _ {[ 5 0 ]} = 0. 7 (0. 0 4 5) = 0. 0 3 1 5 \\ p _ {[ 5 0 ]} = 1 - q _ {[ 5 0 ]} = 0. 9 6 8 5 \\ q _ {[ 5 0 ] + 1} = 0. 8 (0. 0 5 0) = 0. 0 4 0 \\ p _ {[ 5 0 ] + 1} = 1 - q _ {[ 5 0 ] + 1} = 0. 9 6 0 \\ q _ {5 2} = 0. 0 5 5 \\ \end{array}
$$

So:  $A_{[50]:3]}^{1} = 0.1116$

# Question 4.17

## Answer: A

The median of  $K_{48}$  is the integer  $m$  for which

$$
P \left(K _ {4 8} <   m\right) \leq 0. 5 \text { and } P \left(K _ {4 8} > m\right) \leq 0. 5.
$$

This is equivalent to finding  $m$  for which

$$
\frac {l _ {4 8 + m}}{l _ {4 8}} \geq 0. 5 \text { and } \frac {l _ {4 8 + m + 1}}{l _ {4 8}} \leq 0. 5.
$$

Based on the SULT and  $l_{48}(0.5) = (98,783.9)(0.5) = 49,391.95$ , we have  $m = 40$  since

$$
l _ {8 8} \geq 4 9, 3 9 1. 9 5 \text { and } l _ {8 9} \leq 4 9, 3 9 1. 9 5.
$$

$$
\begin{array}{l} \text {S o :} A P V = 5 0 0 0 A _ {4 8} + 5 0 0 0 _ {4 0} E _ {4 8} A _ {8 8} = 5 0 0 0 A _ {4 8} + 5 0 0 0 \cdot_ {2 0} E _ {4 8} \cdot_ {2 0} E _ {6 8} \cdot A _ {8 8} \\ = 5 0 0 0 (0. 1 7 3 3 0) + 5 0 0 0 (0. 3 5 3 7 0) (0. 2 0 3 4 3) (0. 7 2 3 4 9) = 1 1 2 6. 7 9 \\ \end{array}
$$

---

<!-- page 25 -->

Page 26
Copyright © Society of Actuaries

# Question 4.18

## Answer: A

The present value random variable $\mathrm{PV} = 1,000,000e^{-0.05T}$, $2 \leq T \leq 10$ is a decreasing function of $T$ so that its $90^{\text{th}}$ percentile is

$1,000,000e^{-0.05p}$ where $p$ is the solution to $\int_{2}^{p} 0.4t^{-2}dt = 0.10$.

$$
\int_{2}^{p} 0.4t^{-2}dt = -0.4\left(\frac{t^{-1}}{-1}\right)_{2}^{p} = 0.4\left(\frac{1}{2} - \frac{1}{p}\right) = 0.10
$$

$$
p = 4
$$

$$
1,000,000e^{-0.05 \times 4} = 81,873.08
$$

# Question 4.19

## Answer: B

Superscript SULT refers to values from the SULT. Values without superscripts refer to this select life.

$$
q_{80} = 0.8q_{80}^{SULT} = 0.0261264 \Rightarrow p_{80} = 0.9738736
$$

$$
\begin{aligned}
A_{80} &amp;= v q_{80} + v p_{80} A_{81}^{SULT} \\
&amp;= (1.05)^{-1}(0.0261264) + (1.05)^{-1}(0.9738736)(0.60984) = 0.59051
\end{aligned}
$$

$$
100,000A_{80} = 59,051
$$

# Question 4.20

## Answer: D

$$
\begin{aligned}
E(Z) &amp;= \int_{0}^{\infty} p_{s} \times \mu \times e^{0.05 \times t} e^{-\delta \times t} dt \\
&amp;= \int_{0}^{\infty} e^{-0.03 \times t} \times 0.03 \times e^{0.05 \times t} e^{-0.06 \times t} dt \\
&amp;= \left. \frac{0.03}{0.04} \times e^{-0.04t} \right|_{0}^{\infty} = 0.75
\end{aligned}
$$

$$
\begin{aligned}
E(Z^{2}) &amp;= \int_{0}^{\infty} p_{s} \times \mu \times e^{0.05 \times 2 \times t} e^{-\delta \times 2 \times t} dt \\
&amp;= \int_{0}^{\infty} e^{-0.03 \times t} \times 0.03 \times e^{0.05 \times 2 \times t} e^{-0.06 \times 2 \times t} dt \\
&amp;= \left. \frac{0.03}{0.04} \times e^{-0.05t} \right|_{0}^{\infty} = 0.6
\end{aligned}
$$

$$
\operatorname{Var}(Z) = E(Z^{2}) - [E(Z)]^{2} = 0.6 - 0.75^{2} = 0.375
$$

---

<!-- page 26 -->

Page 27
Copyright © Society of Actuaries

# Question 4.21

## Answer: E

$$
E(Z) = \frac{i}{\delta} \left[ v q_x + v^2 p_x q_{x+1} \right] = \frac{0.04}{\ln(1.04)} \left[ \frac{1}{1.04}(0.04) + \frac{1}{1.04^2}(0.96)(0.06) \right] = 0.09353831
$$

$$
E(Z^2) = \frac{(1 + i)^2 - 1}{2\delta} \left[ v^2 q_x + v^4 p_x q_{x+1} \right] = \frac{(1.04^2 - 1)}{2 \ln(1.04)} \left[ \frac{1}{1.04^2}(0.04) + \frac{1}{1.04^4}(0.96)(0.06) \right] = 0.08969072
$$

$$
\operatorname{Var}(Z) = E(Z^2) - [E(Z)]^2 = 0.08969072 - (0.09353831)^2 = 0.0809413
$$

# Question 4.22

## Answer: A

Probability (50) survives one year under Standard Ultimate Life Table = $1 - 0.001209 = 0.998791$

Probability (50) survives one year following surgery = $0.55 \times 0.998791 = 0.5493 = p_{50}$

$$
q_{50} = 1 - p_{50} = 0.4507
$$

$$
\begin{aligned}
A_{50; \overline{3}} &amp;= q_{50} \left(\frac{1}{1.05}\right) + p_{50} q_{51} \left(\frac{1}{1.05^2}\right) + p_{50} p_{51} q_{52} \left(\frac{1}{1.05^3}\right) \\
&amp;= (0.4507) \left(\frac{1}{1.05}\right) + (0.5493)(0.001331) \left(\frac{1}{1.05^2}\right) + (0.5493)(0.99867)(0.001469) \left(\frac{1}{1.05^3}\right) \\
&amp;= 0.4306
\end{aligned}
$$

Therefore, answer = $100,000 \times 0.4306 \approx 43,000$ (A)

# Question 5.1

## Answer: A

$$
\begin{aligned}
E(Y) &amp;= \bar{a}_{\overline{10}} + e^{-\delta(10)} e^{-\mu(10)} \bar{a}_{x+10} \\
&amp;= \frac{\left(1 - e^{-0.6}\right)}{0.06} + e^{-0.7} \frac{1}{0.07} \\
&amp;= 14.6139
\end{aligned}
$$

$$
\begin{aligned}
Y &amp;> E(Y) \Rightarrow \left(\frac{1 - e^{-0.06T}}{0.06}\right) > 14.6139 \\
\Rightarrow T &amp;> 34.90
\end{aligned}
$$

$$
\Pr[Y > E(Y)] = \Pr(T > 34.90) = e^{-34.90(0.01)} = 0.705
$$

---

<!-- page 27 -->

Page 28
Copyright © Society of Actuaries

# Question 5.2

## Answer: B

$$
A_{x:n} = A_{x:n} + {}_nE_xA_{x+n}
$$

$$
0.3 = A_{x:n} + (0.35)(0.4) \Rightarrow A_{x:n} = 0.16
$$

$$
A_{x:n} = A_{x:n} + {}_nE_x = 0.16 + 0.35 = 0.51
$$

$$
\ddot{a}_{x:n} = \frac{1 - A_{x:n}}{d} = \frac{1 - 0.51}{(0.05 / 1.05)} = 10.29
$$

$$
a_{x:n} = \ddot{a}_{x:n} - 1 + {}_nE_x = 10.29 - 0.65 = 9.64
$$

# Question 5.3

## Answer: C

$$
\left(\bar{\bar{t}} \bar{a}\right)_{40:\bar{t}} = \int_0^t s_s p_{40} v^s ds \Rightarrow \frac{d\left(\bar{\bar{t}} \bar{a}\right)_{40:\bar{t}}}{dt} = t_t p_{40} v^t
$$

At $t = 10.5$,

$$
\begin{aligned}
10.5_{10.5} E_{40} &amp;= 10.5_{10} p_{40 0.5} p_{50} v^{10.5} \\
&amp;= 10.5_{10} E_{40 0.5} p_{50} v^{0.5} \\
&amp;= 10.5 \times 0.60920 \times (1 - 0.5 \times 0.001209)(0.975900073) \\
&amp;= 6.239
\end{aligned}
$$

---

<!-- page 28 -->

# Question 5.4

## Answer: A

$\hat{e}_{40} = \frac{1}{\mu} = 50$ So, receive $K$ for 50 years guaranteed and for life thereafter.

$$
\begin{array}{l}
10,000 = K \left[ \bar{a}_{50} + _{50} \bar{a}_{40} \right] \\
\bar{a}_{50} = \int_{0}^{50} e^{-\delta t} = \frac{1 - e^{-50\delta}}{\delta} = \frac{1 - e^{-50(0.01)}}{0.01} = 39.35 \\
_{50} \bar{a}_{40} = _{50} E_{40} \bar{a}_{40+50} = e^{-(\delta + \mu)50} \frac{1}{\mu + \delta} = e^{-1.5} \frac{1}{0.03} = 7.44 \\
K = \frac{10,000}{39.35 + 7.44} = 213.7 \\
\end{array}
$$

# Question 5.5

## Answer: A

$$
\begin{array}{l}
\ddot{a}_{45}^{S} = 1 + \nu p_{45}^{S} \ddot{a}_{46}^{SULT} \\
p_{45}^{S} = e^{-\int_{0}^{1} \mu_{45+1}^{S} dt} = e^{-\int_{0}^{1} (\mu_{45+1}^{SULT} + 0.05) dt} = e^{-\int_{0}^{1} (\mu_{45+1}^{SULT}) dt} + \int_{0}^{1} (0.05) dt = p_{45}^{SULT} \cdot e^{-0.05} = \left( \frac{98,957.6}{99,033.9} \right) e^{-0.05} = 0.9504966 \\
\ddot{a}_{45}^{S} = 1 + \nu p_{45}^{S} \ddot{a}_{46}^{SULT} = 1 + (1.05)^{-1} (0.9504966)(17.6706) = 17.00 \\
100 \ddot{a}_{45}^{S} = 1700 \\
\end{array}
$$

Page 29
Copyright © Society of Actuaries

---

<!-- page 29 -->

Page 30
Copyright © Society of Actuaries

# Question 5.6

## Answer: D

Let $Y_{i}$ be the present value random variable of the payment to life $i$.

$$
E[Y_i] = \ddot{a}_x = \frac{1 - A_x}{d} = 11.55 \quad Var[Y_i] = \frac{^2 A_x - (A_x)^2}{d^2} = \frac{0.22 - 0.45^2}{(0.05 / 1.05)^2} = 7.7175
$$

Then $Y = \sum_{i=1}^{100} Y_i$ is the present value of the aggregate payments.

$$
E[Y] = 100E[Y_i] = 1155 \text{ and } Var[Y] = 100Var[Y_i] = 771.75
$$

$$
\Pr[Y \leq F] = \Pr\left[Z \leq \frac{F - 1155}{\sqrt{771.75}}\right] = 0.95 \Rightarrow \frac{F - 1155}{\sqrt{771.75}} = 1.645
$$

$$
\Rightarrow F = 1155 + 1.645\sqrt{771.75} = 1200.699
$$

# Question 5.7

## Answer: C

$$
\ddot{a}_{35:\overline{301}}^{(2)} \approx \ddot{a}_{35:\overline{301}} - \frac{(m - 1)}{2m} \left(1 - v^{30}_{30} p_{35}\right)
$$

$$
\begin{array}{l}
\ddot{a}_{35:\overline{301}} = \frac{1 - A_{35:\overline{301}}}{d} = \frac{1 - A_{35:\overline{301}}^{1} - 30E_{35}}{d} \\
= \frac{1 - \left(A_{35} - 30E_{35} \times A_{65}\right) - 30E_{35}}{d}
\end{array}
$$

Since $_{30}E_{35} = v^{30}_{30}p_{35} = 0.2722$, then

$$
\begin{array}{l}
\ddot{a}_{35:\overline{301}} = \frac{1 - \left(A_{35} - v^{30}_{30} p_{35} \times A_{65}\right) - v^{30}_{30} p_{35}}{d} \\
= \frac{1 - (0.188 - (0.2722)(0.498)) - 0.2722}{(0.04 / 1.04)} \\
= 17.5592
\end{array}
$$

$$
\ddot{a}_{35:\overline{301}}^{(2)} \approx 17.5592 - \frac{1}{4} (1 - 0.2722) = 17.38
$$

$$
1000\ddot{a}_{35:\overline{301}}^{(2)} \approx 1000 \times 17.38 = 17,380
$$

---

<!-- page 30 -->

Page 31
Copyright © Society of Actuaries

# Question 5.8

## Answer: C

The expected present value is:

$$
\bar{a}_{\text{51}} + {}_5E_{55}\bar{a}_{60} = 4.54595 + 0.77382 \times 14.9041 = 16.07904
$$

The probability that the sum of the undiscounted payments will exceed the expected present value is the probability that at least 17 payments will be made. This will occur if (55) survives to age 71. The probability is therefore:

$$
{ } _ { 1 6 } p _ { 5 5 } = \frac { l _ { 7 1 } } { l _ { 5 5 } } = \frac { 9 0 , 1 3 4 . 0 } { 9 7 , 8 4 6 . 2 } = 0 . 9 2 1 1 8
$$

# Question 5.9

## Answer: C

$$
\bar{a}_{[x];\overline{n}} = 1 + v p_{[x]} \bar{a}_{x+1:n-1} = 1 + (1+k) \left(v p_x \bar{a}_{x+1:n-1}\right) = 1 + (1+k) \left(\bar{a}_{x:n}\right) - 1
$$

Therefore, we have

$$
k = \frac {\bar {a} _ {[ x ] : \bar {n} ]} - 1}{\bar {a} _ {x : \bar {n} ]} - 1} - 1 = \frac {2 1 . 1 6 7}{2 0 . 8 5 4} - 1 = 0. 0 1 5
$$

# Question 5.10

## Answer: C

$$
\bar {a} _ {6 5: 1 0 1} = \bar {a} _ {1 0 1} + {}_10E_{65} \times \bar {a} _ {7 5} = 8. 1 0 7 8 2 + 0. 5 5 3 0 5 \times 1 0. 3 1 7 8 = 1 3. 8 1 4 1
$$

Assuming payments of 1 (any other payment amount would just cancel, giving the same number of years), 14 payments are needed for the sum of payments to exceed 13.8141. That requires surviving to the start of year 14, thus surviving 13 years.

$$
{ } _ { 1 3 } p _ { 6 5 } = \frac { l _ { 7 8 } } { l _ { 6 5 } } = \frac { 8 0 , 0 0 6 . 2 } { 9 4 , 5 7 9 . 7 } = 0 . 8 4 6
$$

---

<!-- page 31 -->

Page 32
Copyright © Society of Actuaries

# Question 5.11

Answer: B

|  Discounted Payment | Probability  |
| --- | --- |
|  10 | (1-0.95) = 0.05  |
|  10+10v = 19.3 | (0.95)(1-0.9) = 0.095  |
|  10+10v+10v²=27.949 | (0.95)(0.9) = 0.855  |

$$
\begin{array}{l}
\operatorname{Var}(X) = E(X^2) - [E(X)]^2 \\
E(X) = 10(1 - 0.95) + 10 + 10v^2 (1 - 0.9) + 10 + 10v + 10v^2 (0.95)(0.9) = 26.23 \\
E(X^2) = 10^2(1 - 0.95) + [10 + 10v]^2 (0.95)(1 - 0.9) + [10 + 10v + 10v^2]^2 (0.95)(0.9) = 708.27 \\
\operatorname{Var}(X) = 708.27 - (26.23)^2 = 20.26 \\
\end{array}
$$

Standard Deviation = $(20.26)^{1/2} = 4.5$

It's not significantly less work, but since everyone receives the first 10, you could use the formula $\operatorname{Var}(X\text{-constant}) = \operatorname{Var}(X)$, and work with the three payment amounts as 0, $10v$, $10v + 10v^2$, and you would get the same answer.

# Question 5.12

Answer: E

Any of these ways of viewing the benefit structure would be fine; all give the same answer:

(i) A temporary life annuity—due of $X$ plus a deferred life annuity—due of $0.75X$.

(ii) A whole life annuity—due of $0.75X$ plus a temporary deferred life annuity—due of $0.25X$.

(iii) A whole life annuity—due of $X$ minus a deferred life annuity—due of $0.25X$.

This solution views it the first way.

$$
\begin{array}{l}
X \ddot{a}_{55.10} + 0.75 X \ddot{a}_{65} \cdot {}_{10} E_{55} = 8.0192X + (0.75X)(0.59342)(13.5498) = 14.05X = 250,000 \\
\Rightarrow X = 17,794 \\
\end{array}
$$

---

<!-- page 32 -->

# Question 5.13

## Answer: D

$$
\begin{array}{l}
\ddot{a}_{35:30}^{(12)} \approx \ddot{a}_{35:30} - \frac{11}{24} \left(1 - {}_{30} E_{35}\right) - \frac{143}{1728} \left(\delta + \mu_{35} - {}_{30} E_{35} (\delta + \mu_{65})\right) \\
{}_{30} P_{35} = e^{-\int_{0}^{30} \frac{0.15}{75 - t} dt} = e^{0.15 \ln (75 - t) \frac{1}{30}} = e^{0.15 \ln 45 - 0.15 \ln 75} = e^{0.15 \ln (45 / 75)} = (45 / 75)^{0.15} \\
{}_{30} E_{35} = \frac{1}{1.06^{30}} \left(\frac{45}{75}\right)^{0.15} = 0.161267 \\
\delta = \ln(1.06) = 0.058269 \\
\mu_{35} = 0.15 / 75 = 0.002 \\
\mu_{65} = 0.15 / 45 = 0.003333 \\
\ddot{a}_{35:30}^{(12)} \approx 14.2546 - \frac{11}{24} \left(1 - 0.161267\right) - \frac{143}{1728} \left(0.058269 + 0.002 - 0.161267(0.058269 + 0.003333)\right) \\
= 13.866 \\
\end{array}
$$

Page 33
Copyright © Society of Actuaries

---

<!-- page 33 -->

Page 34
Copyright © Society of Actuaries

# Question 6.1

## Answer: D

The equation of value is given by

$$
\text{Actuarial Present Value of Premiums} = \text{Actuarial Present Value of Death Benefits}.
$$

The death benefit in the first year is $1000 + P$. The death benefit in the second year is $1000 + 2P$.

The formula is $P \ddot{a}_{80:2} = 1000 A_{80:2}^1 + P(IA)_{80:2}^1$.

Solving for $\mathbf{P}$ we obtain $P = \frac{1000A_{80:2}^1}{\ddot{a}_{80:2} - (IA)_{80:2}^1}$.

$$
\ddot{a}_{80:2} = 1 + p_{80} v = 1 + \frac{0.967342}{1.03} = 1.93917
$$

$$
1000 A_{80:2}^1 = 1000 \left(v q_{80} + v^2 p_{80} q_{81}\right) = 1000 \left(\frac{0.032658}{1.03} + \frac{(0.967342)(0.036607)}{1.03^2}\right) = 65.08552
$$

$$
(IA)_{80:2}^1 = v q_{80} + 2 v^2 p_{80} q_{81} = \frac{0.032658}{1.03} + (2) \frac{(0.967342)(0.036607)}{1.03^2} = 0.09846
$$

$$
P = \frac{65.08552}{1.93917 - 0.09846} = 35.36 \rightarrow D
$$

# Question 6.2

## Answer: E

$$
G \ddot{a}_{x:10^1} = 100,000 A_{x:10^1}^1 + G(IA)_{x:10^1}^1 + 0.45 G + 0.05 G \ddot{a}_{x:10^1} + 200 \ddot{a}_{x:10^1}
$$

$$
G = \frac{(100,000)(0.17094) + 200(6.8865)}{(1 - 0.05)(6.8865) - 0.96728 - 0.45} = 3604.23
$$

---

<!-- page 34 -->

Page 35
Copyright © Society of Actuaries

# Question 6.3

## Answer: C

Let $C$ be the annual contribution, then $C = \frac{20E_{45}\ddot{a}_{65}}{\ddot{a}_{45:\overline{201}}}$

Let $K_{65}$ be the curtate future lifetime of (65). The required probability is

$$
\Pr \left(\frac {C \ddot {a} _ {4 5 : \overline {{2 0 1}}}}{2 0 E _ {4 5}} > \ddot {a} _ {\overline {{K _ {6 5} + 1 1}}}\right) = \Pr \left(\frac {2 0 E _ {4 5} \ddot {a} _ {6 5} \ddot {a} _ {4 5 : \overline {{2 0 1}}}}{2 0 E _ {4 5}} > \ddot {a} _ {\overline {{K _ {6 5} + 1 1}}}\right) = \Pr \left(\ddot {a} _ {6 5} > \ddot {a} _ {\overline {{K _ {6 5} + 1 1}}}\right) = \Pr \left(1 3. 5 4 9 8 > \ddot {a} _ {\overline {{K _ {6 5} + 1 1}}}\right)
$$

Thus, since $\ddot{a}_{\overline{211}} = 13.4622$ and $\ddot{a}_{\overline{221}} = 13.8212$ we have

$$
\Pr \left(\ddot {a} _ {K _ {6 5} + 1 1} <   1 3. 5 4 9 8\right) = \Pr \left(K _ {6 5} + 1 \leq 2 1\right) = 1 - _ {2 1} p _ {6 5} = 1 - \frac {l _ {8 6}}{l _ {6 5}} = 1 - \frac {5 7 , 6 5 6 . 7}{9 4 , 5 7 9 . 7} = 0. 3 9 0
$$

# Question 6.4

## Answer: E

Let $X_{i}$ be the present value of a life annuity of 1/12 per month on life $i$ for $i = 1,2,\ldots ,200$.

Let $S = \sum_{i=1}^{200} X_i$ be the present value of all the annuity payments.

$$
E \left[ X _ {i} \right] = \ddot {a} _ {6 2} ^ {(1 2)} = \frac {1 - A _ {6 2} ^ {(1 2)}}{d ^ {(1 2)}} = \frac {1 - 0 . 4 0 7 5}{0 . 0 5 8 1 3} = 1 0. 1 9 2 6 7
$$

$$
V a r \left(X _ {i}\right) = \frac {^ 2 A _ {6 2} ^ {(1 2)} - \left(A _ {6 2} ^ {(1 2)}\right) ^ {2}}{\left(d ^ {(1 2)}\right) ^ {2}} = \frac {0 . 2 1 0 5 - (0 . 4 0 7 5) ^ {2}}{(0 . 0 5 8 1 3) ^ {2}} = 1 3. 1 5 2 5 5
$$

$$
E [ S ] = (2 0 0) (1 8 0) (1 0. 1 9 2 6 7) = 3 6 6, 9 3 6. 1 2
$$

$$
V a r (S) = (2 0 0) (1 8 0) ^ {2} (1 3. 1 5 2 5 5) = 8 5, 2 2 8, 5 2 4
$$

With the normal approximation, for $\operatorname*{Pr}(S\leq M) = 0.90$

$$
M = E [ S ] + 1. 2 8 2 \sqrt {V a r (S)} = 3 6 6, 9 3 6. 1 2 + 1. 2 8 2 \sqrt {8 5 , 2 2 8 , 5 2 4} = 3 7 8, 7 7 1. 4 5
$$

$$
\text {S o} \pi = \frac {3 7 8 , 7 7 1 . 4 5}{2 0 0} = 1 8 9 3. 8 6
$$

---

<!-- page 35 -->

# Question 6.5

## Answer: D

Let $k$ be the policy year, so that the mortality rate during that year is $q_{30+k-1}$. The objective is to determine the smallest value of $k$ such that

$$
v^{k-1} \left(_{k-1} p_{30} \right) (1000 P_{30}) < v^k \left(_{k-1} p_{30} \right) q_{30+k-1} (1000)
$$

$$
P_{30} < v q_{30+k-1}
$$

$$
\frac{0.07698}{19.3834} < \frac{q_{29+k}}{1.05}
$$

$$
q_{29+k} > 0.00417
$$

$$
29 + k > 61 \Rightarrow k > 32
$$

Therefore, the smallest value that meets the condition is 33.

# Question 6.6

## Answer: B

$$
\text{Net Premium} = 10,000 A_{62} / \ddot{a}_{62} = 10,000(0.31495) / 14.3861 = 218.93
$$

$$
G = 218.93(1.03) = 225.50
$$

Let $_0 L^*$ be the present value of future loss at issue for one policy.

$$
\begin{aligned}
&amp;_0 L^* = 10,000 v^{K+1} - (G - 5) \ddot{a}_{K+1} + 0.05 G \\
&amp;= 10,000 v^{K+1} - (225.50 - 5) \frac{1 - v^{K+1}}{d} + 0.05 (225.50) \\
&amp;= (10,000 + 4630.50) v^{K+1} - 4630.50 + 11.28 \\
&amp;= 14,630.50 v^{K+1} - 4619.22
\end{aligned}
$$

$$
E \left( _0 L^* \right) = 14,630.50 A_{62} - 4619.22 = 14,630.50(0.31495) - 4619.22 = -11.34
$$

$$
Var \left( _0 L^* \right) = (14,630.50)^2 \left(^2 A_{62} - A_{62}^2 \right) = (14,630.50)^2 \left(0.12506 - 0.31495^2 \right) = 5,536,763
$$

Let $_0 L$ be the aggregate loss for 600 such policies.

$$
E \left( _0 L \right) = 600 E \left( _0 L^* \right) = 600(-11.34) = -6804
$$

$$
Var \left( _0 L \right) = 600 Var \left( _0 L^* \right) = 600(5,536,763) = 3,322,057,800
$$

$$
\text{StdDev} \left( _0 L \right) = 3,322,057,800^{0.5} = 57,637
$$

$$
\Pr \left( _0 L < 40,000 \right) = \Phi \left( \frac{40,000 + 6804}{57,637} \right) = \Phi (0.81) = 0.7910
$$

Page 36

Copyright © Society of Actuaries

---

<!-- page 36 -->

Page 37
Copyright © Society of Actuaries

# Question 6.7

## Answer: C

There are four ways to approach this problem. In all cases, let $\pi$ denote the net premium.

The first approach is an intuitive result. The key is that in addition to the pure endowment, there is a benefit equal in value to a temporary interest only annuity due with annual payment $\pi$. However, if the insured survives the 20 years, the value of the annuity is not received.

$$
\pi \ddot{a}_{40: \overline{201}} = 100,000 \quad {}_{20} E_{40} + \pi \ddot{a}_{40: \overline{201}} - {}_{20} p_{40} \ddot{a}_{\overline{201}5\%} \pi
$$

Based on this equation,

$$
\pi = \frac{100,000_{20} E_{40}}{{}_{20} p_{40} \ddot{a}_{\overline{201}}} = \frac{100,000 v^{20}}{\ddot{a}_{\overline{201}}} = \frac{100,000}{\ddot{x}_{\overline{201}}} = \frac{100,000}{34.71925} = 2880
$$

The second approach is also intuitive. If you set an equation of value at the end of 20 years, the present value of benefits is 100,000 for all the people who are alive at that time. The people who have died have had their premiums returned with interest. Therefore, the premiums plus interest that the company has are only the premiums for those alive at the end of 20 years. The people who are alive have paid 20 premiums. Therefore $\pi \ddot{x}_{\overline{201}} = 100,000$.

The third approach uses random variables to derive the expected present value of the return of premium benefit. Let $K$ be the curtate future lifetime of (40). The present value random variable is then

$$
\begin{array}{l}
Y = \left\{
\begin{array}{ll}
\pi \ddot{x}_{K+1} v^{K+1}, &amp; K < 20 \\
0, &amp; K \geq 20
\end{array}
\right. \\
= \left\{
\begin{array}{ll}
\pi \ddot{a}_{K+1}, &amp; K < 20 \\
0, &amp; K \geq 20
\end{array}
\right. \\
= \left\{
\begin{array}{ll}
\pi \ddot{a}_{K+1} - 0, &amp; K < 20 \\
\pi \ddot{a}_{\overline{201}} - \pi \ddot{a}_{\overline{20}}, &amp; K \geq 20
\end{array}
\right.
\end{array}
$$

The first term is the random variable that corresponds to a 20-year temporary annuity. The second term is the random variable that corresponds to a payment with a present value of $\pi \ddot{a}_{\overline{201}}$ contingent on surviving 20 years. The expected present value is then $\pi \ddot{a}_{40: \overline{201}} - {}_{20} p_{40} \ddot{a}_{\overline{201}} \pi$.

---

<!-- page 37 -->

The fourth approach takes the most steps.

$$
\begin{array}{l}
\pi \ddot{a}_{40: \overline{201}} = 100,000_{20} E_{40} + \pi \sum_{k=0}^{19} v^{k+1} \ddot{x}_{\overline{k+1}}|_{k|} q_{40} = 100,000_{20} E_{40} + \pi \sum_{k=0}^{19} v^{k+1} \frac{(1 + i)^{k+1} - 1}{d}_{k|} q_{40} \\
= 100,000_{20} E_{40} + \frac{\pi}{d} \left( \sum_{k=0}^{19} {}_{k|} q_{40} - v^{k+1}_{k|} q_{40} \right) = 100,000_{20} E_{40} + \frac{\pi}{d} \left( {}_{20} q_{40} - A_{40: \overline{201}}^{1} \right) \\
= 100,000_{20} E_{40} + \frac{\pi}{d} \left( {}_{20} q_{40} - 1 + d \ddot{a}_{40: \overline{201}} + v^{20}_{20} p_{40} \right) \\
= 100,000_{20} E_{40} + \pi \ddot{a}_{40: \overline{201}} - \pi_{20} p_{40} \frac{1 - v^{20}}{d} \\
= 100,000_{20} E_{40} + \pi \ddot{a}_{40: \overline{201}} - {}_{20} p_{40} \ddot{a}_{\overline{201}6\%} \pi.
\end{array}
$$

## Question 6.8

**Answer: B**

$$
\ddot{a}_{60: \overline{101}} = 7.9555
$$

$$
\ddot{a}_{60: \overline{201}} = 12.3816
$$

Annual level amount = $\frac{40 + 5\ddot{a}_{60: \overline{101}} + 5\ddot{a}_{60: \overline{201}}}{\ddot{a}_{60}} = \frac{141.686}{14.9041} = 9.51$

## Question 6.9

**Answer: D**

$$
\ddot{a}_{50: \overline{101}} = 8.0550
$$

$$
A_{50: \overline{201}}^{1} = A_{50: \overline{201}} - {}_{20} E_{50} = 0.38844 - 0.34824 = 0.04020
$$

$$
\ddot{a}_{50: \overline{201}} = 12.8428
$$

APV of Premiums = APV Death Benefit + APV Commission and Taxes + APV Maintenance

$$
G \ddot{a}_{50: \overline{101}} = 100,000 A_{50: \overline{201}}^{1} + 0.12 G \ddot{a}_{50: \overline{101}} + 0.3 G + 25 \ddot{a}_{50: \overline{201}} + 50
$$

$$
8.0550 G = 4020 + 1.2666 G + 371.07
$$

$$
6.7883 G = 4391.07
$$

$$
\Rightarrow G = 646.86
$$

Copyright © Society of Actuaries

---

<!-- page 38 -->

Page 39
Copyright © Society of Actuaries

# Question 6.10

## Answer: D

$$
\ddot{a}_{x:3\underline{3}} = \frac{\text{Actuarial PV of the benefit}}{\text{Level Annual Premium}} = \frac{152.85}{56.05} = 2.727
$$

$$
\begin{array}{l}
\ddot{a}_{x:3\underline{3}} = 1 + \frac{0.975}{1.06} + \frac{0.975(p_{x+1})}{(1.06)^2} = 2.727 \\
\Rightarrow p_{x+1} = 0.93
\end{array}
$$

Actuarial PV of the benefit =

$$
\begin{array}{l}
152.85 = 1,000 \left[ \frac{0.025}{1.06} + \frac{0.975(1 - 0.93)}{(1.06)^2} + \frac{0.975(0.93)\left(q_{x+2}\right)}{(1.06)^3} \right] \\
\Rightarrow q_{x+2} = 0.09 \Rightarrow p_{x+2} = 0.91
\end{array}
$$

# Question 6.11

## Answer: C

For calculating $P$

$$
A_{50} = v q_{50} + v p_{50} A_{51} = v(0.0048) + v(1 - 0.0048)(0.39788) = 0.38536
$$

$$
\ddot{a}_{50} = \left(1 - A_{50}\right) / d = 15.981
$$

$$
P = A_{50} / \ddot{a}_{50} = 0.02411
$$

For this particular life,

$$
A_{50}' = v q_{50}' + v p_{50}' A_{51} = v(0.048) + (1 - 0.048)(0.39788) = 0.41037
$$

$$
\ddot{a}_{50}' = \left(1 - A_{50}'\right) / d = 15.330
$$

Expected PV of loss = $A_{50}' - P \ddot{a}_{50}' = 0.41037 - 0.02411(15.330) = 0.0408$

---

<!-- page 39 -->

# Question 6.12

## Answer: E

1,020 in the solution is the 1,000 death benefit plus the 20 death benefit claim expense.

$$
A _ {x} = 1 - d \ddot {a} _ {x} = 1 - d (12.0) = 0.320755
$$

$$
G \ddot {a} _ {x} = 1,020 A _ {x} + 0.65 G + 0.10 G \ddot {a} _ {x} + 8 + 2 \ddot {a} _ {x}
$$

$$
G = \frac{1,020 A _ {x} + 8 + 2 \ddot {a} _ {x}}{\ddot {a} _ {x} - 0.65 - 0.10 \ddot {a} _ {x}} = \frac{1,020(0.320755) + 8 + 2(12.0)}{12.0 - 0.65 - 0.10(12.0)} = 35.38622
$$

Let $ Z = v^{K_x + 1} $ denote the present value random variable for a whole life insurance of 1 on $ (x) $.

Let $ Y = \ddot{a}_{\overline{K_x + 1}} $ denote the present value random variable for a life annuity-due of 1 on $ (x) $.

$$
\begin{array}{l}
L = 1,020 Z + 0.65 G + 0.10 G Y + 8 + 2 Y - G Y \\
= 1,020 Z + (2 - 0.9 G) Y + 0.65 G + 8 \\
= 1,020 v ^ {K _ {x} + 1} + (2 - 0.9 G) \frac {1 - v ^ {K _ {x} + 1}}{d} + 0.65 G + 8 \\
= \left(1,020 + \frac {0.9 G - 2}{d}\right) v ^ {K _ {x} + 1} + \frac {2 - 0.9 G}{d} + 0.65 G + 8 \\
\end{array}
$$

$$
\begin{array}{l}
\operatorname {Var} (L) = \left[ ^ {2} A _ {x} - \left(A _ {x}\right) ^ {2} \right] \left(1,020 + \frac {0.9 G - 2}{d}\right) ^ {2} \\
= (0.14 - 0.320755 ^ {2}) \left(1,020 + \frac {0.9 (35.38622) - 2}{d}\right) ^ {2} \\
= 0.037116(2,394,161) \\
= 88,861 \\
\end{array}
$$

Page 40
Copyright © Society of Actuaries

---

<!-- page 40 -->

# Question 6.13

## Answer: D

If $ T_{45} = 10.5 $, then $ K_{45} = 10 $ and $ K_{45} + 1 = 11 $.

$$
{}_0L = 10,000\nu^{K_{45}+1} - G(1 - 0.10)\ddot{a}_{\overline{K_{45}+1}} + G(0.80 - 0.10) = 10,000\nu^{11} - 0.9G\ddot{a}_{\overline{11}} + 0.7G
$$

$$
4953 = 10,000(0.58468) - 0.9G(8.72173) + 0.7G
$$

$$
G = (5846.8 - 4953)/(7.14956) = 125.01
$$

$$
\begin{aligned}
E(_0L) &amp;= 10,000A_{45} - (1 - 0.1)G\ddot{a}_{45} + (0.8 - 0.1)G \\
&amp;= (10,000)(0.15161) - (0.9)(125.01)(17.8162) + (0.7)(125.01)
\end{aligned}
$$

$$
E(_0L) = -400.87
$$

# Question 6.14

## Answer: D

$$
100,000A_{40} = P[\ddot{a}_{40:\overline{10}} + 0.5_{10}\ddot{a}_{40:\overline{10}}]
$$

$$
P = \frac{100,000A_{40}}{\ddot{a}_{40:\overline{10}} + 0.5_{10}\ddot{a}_{40:\overline{10}}} = \frac{100,000(0.12106)}{8.0863 + 0.5(4.9071)} = \frac{12,106}{10.53985} = 1148.59
$$

where

$$
{}_{10}\ddot{a}_{40:\overline{10}} = {}_{10}E_{40}\left[\ddot{a}_{50:\overline{10}}\right] = 0.60920[8.0550] = 4.9071
$$

There are several other ways to write the right-hand side of the first equation.

Page 41
Copyright © Society of Actuaries

---

<!-- page 41 -->

# Question 6.15

## Answer: B

$$
\text{Woolhouse:} \quad {}^{W} \ddot{a}_{x}^{(4)} = 3.4611 - \frac{3}{8} = 3.0861
$$

$$
{}^{UDD} \ddot{a}_{x}^{(4)} = \alpha(4) \ddot{a}_{x} - \beta(4)
$$

$$
\begin{array}{l}
\text{UDD:} = 1.00019(3.4611) - 0.38272 \\
= 3.0790
\end{array}
$$

$$
\text{and} \quad A_{x} = 1 - d \ddot{a}_{x} = 1 - (0.04762)(3.4611) = 0.83518
$$

$$
P^{(W)} = \frac{1000(0.83518)}{3.0861} = 270.63
$$

$$
P^{(UDD)} = \frac{1000(0.83518)}{3.0790} = 271.25
$$

$$
\frac{P^{(UDD)}}{P^{(W)}} = \frac{271.25}{270.63} = 1.0023
$$

# Question 6.16

## Answer: A

$$
P_{30: \overline{20!}} = \frac{1}{\ddot{a}_{30: \overline{20!}}} - d \Rightarrow \frac{2,143}{100,000} + 0.05 = \frac{1}{\ddot{a}_{30: \overline{20!}}} \Rightarrow \ddot{a}_{30: \overline{20!}} = 14
$$

$$
A_{30: \overline{20!}} = 1 - d \ddot{a}_{30: \overline{20!}} = 1 - 0.05(14) = 0.3
$$

$$
G \ddot{a}_{30: \overline{20!}} = 100,000 A_{30: \overline{20!}} + (200 + 50 \ddot{a}_{30: \overline{20!}}) + (0.33G + 0.06G \ddot{a}_{30: \overline{20!}})
$$

$$
14G = 100,000(0.3) + [200 + 50(14)] + (0.33G + 0.84G)
$$

$$
12.83G = 30,900
$$

$$
G = 2408
$$

Page 42

Copyright © Society of Actuaries

---

<!-- page 42 -->

Page 43
Copyright © Society of Actuaries

# Question 6.17

## Answer: A

$$
q _ {x} ^ {\mathrm {N S}} = q _ {x + 1} ^ {\mathrm {N S}} = 1 - e ^ {- 0. 1} = 0. 0 9 5
$$

Then the annual premium for the non-smoker policies is $P^{\mathrm{NS}}$, where

$$
\begin{array}{l} P ^ {\mathrm {N S}} \left(1 + v p _ {x} ^ {\mathrm {N S}}\right) = 1 0 0, 0 0 0 v q _ {x} ^ {\mathrm {N S}} + 1 0 0, 0 0 0 v ^ {2} p _ {x} ^ {\mathrm {N S}} q _ {x + 1} ^ {\mathrm {N S}} + 3 0, 0 0 0 v ^ {2} p _ {x} ^ {\mathrm {N S}} p _ {x + 1} ^ {\mathrm {N S}} \\ P ^ {\mathrm {N S}} = \frac {1 0 0 , 0 0 0 (0 . 9 2 6) (0 . 0 9 5) + 1 0 0 , 0 0 0 (0 . 8 5 7) (0 . 9 0 5) (0 . 0 9 5) + 3 0 , 0 0 0 (0 . 8 5 7) (0 . 9 0 5) ^ {2}}{1 + (0 . 9 2 6) (0 . 9 0 5)} \\ P ^ {\mathrm {N S}} = 2 0, 2 5 1 \\ \end{array}
$$

And then $P^{\mathrm{S}} = 40,502$

$$
\begin{array}{l} q _ {x} ^ {S} = q _ {x + 1} ^ {S} = 1. 5 \left(1 - e ^ {- 0. 1}\right) = 0. 1 4 3 \\ E P V \left(L ^ {\mathrm {S}}\right) = 1 0 0, 0 0 0 v q _ {x} ^ {\mathrm {S}} + 1 0 0, 0 0 0 v ^ {2} p _ {x} ^ {\mathrm {S}} q _ {x + 1} ^ {\mathrm {S}} + 3 0, 0 0 0 v ^ {2} p _ {x} ^ {\mathrm {S}} p _ {x + 1} ^ {\mathrm {S}} - P ^ {\mathrm {S}} - P ^ {\mathrm {S}} v p _ {x} ^ {\mathrm {S}} \\ = 1 0 0, 0 0 0 (0. 9 2 6) (0. 1 4 3) + 1 0 0, 0 0 0 (0. 8 5 7) (0. 8 5 7) (0. 1 4 3) \\ + 3 0, 0 0 0 (0. 8 5 7) (0. 8 5 7) ^ {2} - 4 0, 5 0 2 - 4 0, 5 0 2 (0. 9 2 6) (0. 8 5 7) \\ = - 3 0, 0 1 7 \\ \end{array}
$$

# Question 6.18

## Answer: D

$$
\begin{array}{l} P = 3 0, 0 0 0 _ {2 0 \mid} \bar {a} _ {4 0} + P A _ {4 0: 2 0 \mid} ^ {1} \\ \Rightarrow \quad P = 3 0, 0 0 0 _ {2 0 \mid} \bar {a} _ {4 0} / \left(1 - A _ {4 0: 2 0 \mid} ^ {1}\right) \\ = 3 0, 0 0 0 (5. 4 6 4 2 9) / (1 - 0. 0 1 4 6 3 4 6) = 1 6 6, 3 6 3 \\ \end{array}
$$

---

<!-- page 43 -->

Page 44
Copyright © Society of Actuaries

# Question 6.19

## Answer: C

Let $\pi$ be the annual premium, so that $\pi \ddot{a}_{50} = A_{50} + 0.01 \ddot{a}_{50} + 0.19$

$$
\Rightarrow \pi = \frac{A_{50} + 0.19}{\ddot{a}_{50}} + 0.01 = \frac{0.18931 + 0.19}{17.0245} + 0.01 = 0.03228
$$

Loss at issue: $L_0 = v^{k+1} - (\pi - 0.01) \ddot{a}_{\overline{k+1}} (1 - v^{k+1}) / d + 0.19$

$$
\begin{array}{l}
\Rightarrow Var\left[L_0\right] = \left(1 + \frac{(\pi - 0.01)}{d}\right)^2 \left(^2 A_{50} - A_{50}^2\right) \\
= (2.15467)(0.05108 - 0.18931^2) \\
= (2.15467)(0.015242) \\
= 0.033 \\
\end{array}
$$

# Question 6.20

## Answer: B

EPV(premiums) = EPV(benefits)

$$
P\left(1 + v p_s + v^2_2 p_s\right) = P\left(v q_s + 2 v^2 p_s q_{s+1}\right) + 10000 \left(v^3_2 p_s q_{s+2}\right)
$$

$$
P\left(1 + \frac{0.9}{1.04} + \frac{0.9 \times 0.88}{1.04^2}\right) = P\left(\frac{0.1}{1.04} + \frac{2 \times 0.9 \times 0.12}{1.04^2}\right) + 10000 \left(\frac{0.9 \times 0.88 \times 0.15}{1.04^3}\right)
$$

$$
2.5976P = 0.29588P + 1056.13
$$

$$
P = 459
$$

# Question 6.21

## Answer: C

$$
P \times \ddot{a}_{\gamma_5: \overline{15}} = 1000 \left(A_{\gamma_5: \overline{15}}^1 + 15 \times P \times A_{\gamma_5: \overline{15}}^1\right) \rightarrow P = \frac{1000 A_{\gamma_5: \overline{15}}^1}{\ddot{a}_{\gamma_5: \overline{15}} - 15 \times A_{\gamma_5: \overline{15}}^1}
$$

$$
A_{\gamma_5: \overline{15}}^1 = A_{\gamma_5: \overline{15}} - A_{\gamma_5: \overline{15}}^1 = 0.7 - 0.11 = 0.59
$$

$$
\ddot{a}_{\gamma_5: \overline{15}} = \frac{1 - A_{\gamma_5: \overline{15}}}{d} = (1 - 0.7) / 0.04 = 7.5
$$

$$
\text{So } P = \frac{590}{7.5 - 15(0.11)} = 100.85
$$

---

<!-- page 44 -->

Page 45
Copyright © Society of Actuaries

# Question 6.22

## Answer: C

Let the monthly net premium = $\pi$

$$
12\pi = \frac{100,000 \overline{A}_{45}}{\overline{a}_{45:20}^{(12)}} \quad \begin{array}{l}
\alpha(12) = 1.00020 \\
\beta(12) = 0.46651 \\
\frac{i}{\delta} = 1.02480
\end{array}
$$

$$
100,000 \overline{A}_{45} = 100,000 \frac{i}{\delta} A_{45} = (1.02480)(15,161) = 15,536.99
$$

$$
\begin{array}{l}
\bar{a}_{45:20}^{(12)} = \alpha(12) \bar{a}_{45:20} - \beta(12) \left(1 - _{20} E_{45}\right) \\
= 1.00020 [12.9391] - 0.46651 (1 - 0.35994) \\
= 12.6431
\end{array}
$$

$$
\begin{array}{l}
12\pi = \frac{15,536.99}{12.6431} \\
12\pi = 1228.891 \\
\pi = 102.41
\end{array}
$$

# Question 6.23

## Answer: D

$$
\begin{array}{l}
G \ddot{a}_{x:30} = \mathrm{APV} \left[ \text{gross premium} \right] = \mathrm{APV} \left[ \text{Benefits} + \text{expenses} \right] \\
= F A_{x} + \left(30 + 30 \ddot{a}_{x}\right) + G \left(0.6 + 0.10 \ddot{a}_{x:30} + 0.10 \ddot{a}_{x:13}\right)
\end{array}
$$

$$
\begin{array}{l}
G = \frac{F A_{x} + 30 + 30 \ddot{a}_{x}}{\ddot{a}_{x:30} - 0.6 - 0.1 \ddot{a}_{x:30} - 0.1 \ddot{a}_{x:13}} \\
= \frac{F A_{x} + 30 + 30 (15.3926)}{14.0145 - 0.6 - 0.1 (14.0145) - 0.1 (10.1329)} \\
= \frac{F A_{x} + 491.78}{10.9998} \\
= \frac{F A_{x}}{10.9998} + \frac{491.78}{10.9998} = \frac{F A_{x}}{10.9998} + 44.71
\end{array}
$$

$$
\Rightarrow h = 44.71
$$

---

<!-- page 45 -->

Page 46
Copyright © Society of Actuaries

# Question 6.24

## Answer: E

In general, the loss at issue random variable can be expressed as:

$$
L = \bar{Z}_x - P \times \bar{Y}_x = \bar{Z}_x - P \times \left(\frac{1 - \bar{Z}_x}{\delta}\right) = \bar{Z}_x \times \left(1 + \frac{P}{\delta}\right) - \frac{P}{\delta}
$$

Using actuarial equivalence to determine the premium rate:

$$
P = \frac{\bar{A}_x}{\bar{a}_x} = \frac{0.3}{(1 - 0.3) / 0.07} = 0.03
$$

$$
\operatorname{Var}(L) = \left(1 + \frac{P}{\delta}\right)^2 \times \operatorname{Var}\left(\bar{Z}_x\right) = \left(1 + \frac{0.03}{0.07}\right)^2 \times \operatorname{Var}\left(\bar{Z}_x\right) = 0.18
$$

$$
\operatorname{Var}\left(\bar{Z}_x\right) = \frac{0.18}{\left(1 + \frac{0.03}{0.07}\right)^2} = 0.088
$$

$$
\operatorname{Var}(L^*) = \left(1 + \frac{P^*}{\delta}\right)^2 \times \operatorname{Var}\left(\bar{Z}_x\right) = \left(1 + \frac{0.06}{0.07}\right)^2 (0.088) = 0.304
$$

# Question 6.25

## Answer: C

Need EPV(Ben + Exp) - EPV(Prem) = -800

$$
\operatorname{EPV}(\text{Prem}) = G \ddot{a}_{55:10} = 8.0192G
$$

$$
\begin{aligned}
\operatorname{EPV}(\text{Ben} + \text{Exp}) &amp;= 12,000_{10} \ddot{a}_{55}^{(12)} + 300 \ddot{a}_{55} \\
&amp;= 12,000_{10} E_{55} \ddot{a}_{65}^{(12)} + 300 \ddot{a}_{55} \\
&amp;= 12,000_{10} E_{55} \left(\ddot{a}_{65} - \frac{m - 1}{2m}\right) + 300 \ddot{a}_{55} \\
&amp;= 12,000(0.59342) \left(13.5498 - \frac{11}{24}\right) + 300(16.0599) \\
&amp;= 98,042.83
\end{aligned}
$$

Therefore, 98,042.83 - 8.0192G = -800

$$
G = 12,326
$$

---

<!-- page 46 -->

Page 47
Copyright © Society of Actuaries

# Question 6.26

## Answer: D

$$
\mathrm{EPV}(\text{Premiums}) = P a_{90} = P (\bar{a}_{90} - 1) = (4.1835)P
$$

$$
\mathrm{EPV}(\text{Benefits}) = 1000 A_{90} = 1000(0.75317) = 753.17
$$

Therefore,

$$
P = \frac{753.17}{4.1835} = 180.03
$$

# Question 6.27

## Answer: D

$$
\mathrm{EPV}(\text{Premiums}) = \mathrm{EPV}(\text{Benefits})
$$

$$
\begin{aligned}
\mathrm{EPV}(\text{Premiums}) &amp;= 3P \bar{a}_x - 2P_{20} E_x \bar{a}_{x+20} \\
&amp;= 3P \left( \frac{1}{\mu + \delta} \right) - 2P \left( e^{-20(\mu + \delta)} \right) \left( \frac{1}{\mu + \delta} \right) \\
&amp;= 3P \left( \frac{1}{0.09} \right) - 2P e^{-1.8} - \frac{1}{0.09} \\
&amp;= 29.66P
\end{aligned}
$$

$$
\begin{aligned}
\mathrm{EPV}(\text{Benefits}) &amp;= 1,000,000 \bar{A}_x - 500,000_{20} E_x \bar{A}_{x+20} \\
&amp;= 1,000,000 \left( \frac{\mu}{\mu + \delta} \right) - 500,000 e^{-20(\mu + \delta)} \frac{\mu}{\mu + \delta} \\
&amp;= 1,000,000 \left( \frac{0.03}{0.09} \right) - 500,000 e^{-1.8} \frac{0.03}{0.09} \\
&amp;= 305,783.5
\end{aligned}
$$

$$
\begin{aligned}
29.66P &amp;= 305,783.5 \\
P &amp;= \frac{305,783.5}{29.66} \\
P &amp;= 10,309.62
\end{aligned}
$$

# Question 6.28

## Answer: B

$$
G \bar{a}_{40:5} = 1000 A_{40} + 0.15G + 0.05G \bar{a}_{40:5} + 5 + 5 \bar{a}_{40:5}
$$

$$
\bar{a}_{40:5} = \bar{a}_{40} - {}_{5}E_{40} \cdot \bar{a}_{45} = 18.4578 - (0.78113)(17.8162) = 4.5410
$$

$$
G = \frac{121.06 + 5 + 5(4.5410)}{-0.15 + 0.95(4.5410)} = 35.73
$$

---

<!-- page 47 -->

Page 48
Copyright © Society of Actuaries

---

<!-- page 48 -->

Page 49
Copyright © Society of Actuaries

# Question 6.29

## Answer: B

Per equivalence Principle:

$$
G \ddot{a}_{35} = 100,000 A_{35} + 0.4 G + 150 + 0.1 G \ddot{a}_{35} + 50 \ddot{a}_{35}
$$

$$
1770 \ddot{a}_{35} = 100,000 \left(1 - d \ddot{a}_{35}\right) + 0.4 (1770) + 150 + 0.1 (1770) \ddot{a}_{35} + 50 \ddot{a}_{35}
$$

$$
1770 \ddot{a}_{35} = 100,000 + 708 + 150 + \ddot{a}_{35} \left(177 + 50 - 100,000 \left(\frac{0.035}{1.035}\right)\right)
$$

Solving for $\ddot{a}_{35}$, we have

$$
\ddot{a} = \frac{100,858}{1770 + 3154.64} = \frac{100,858}{4924.64} = 20.48
$$

# Question 6.30

## Answer: A

The loss at issue is given by:

$$
\begin{aligned}
L_0 &amp;= 100 v^{K+1} + 0.05 G + 0.05 G \ddot{a}_{K+1} - G \ddot{a}_{K+1} \\
&amp;= 100 v^{K+1} + 0.05 G - 0.95 G \left(\frac{1 - v^{K+1}}{d}\right) \\
&amp;= \left(100 + \frac{0.95 G}{d}\right) v^{K+1} + 0.05 G - 0.95 \frac{G}{d}
\end{aligned}
$$

Thus, the variance is

$$
\begin{aligned}
\operatorname{Var}\left(L_0\right) &amp;= \left[100 + \frac{0.95(2.338)}{0.04 / 1.04}\right]^2 \left(^2 A_s - \left(A_s\right)^2\right) \\
&amp;= \left[100 + \frac{0.95(2.338)}{0.04 / 1.04}\right]^2 \left(0.17 - \left(1 - \frac{0.04}{1.04} (16.50)\right)^2\right) \\
&amp;= 908.1414
\end{aligned}
$$

---

<!-- page 49 -->

Page 50
Copyright © Society of Actuaries

# Question 6.31

## Answer: D

$$
\begin{array}{l}
\bar{A}_{35} = \left(1 - e^{-35(\mu + \delta)}\right) \times \left(\frac{\mu}{\mu + \delta}\right) + e^{-35(\mu + \delta)} \bar{A}_{70} = 0.063421 + 0.146257 = 0.209679 \\
\bar{a}_{35} = \frac{1 - \bar{A}_{35}}{\delta} = \frac{1 - 0.209679}{0.05} = 15.80642 \\
\bar{P}_{35} = \frac{\bar{A}_{35}}{a_{35}} = \frac{0.209679}{15.80642} = 0.0132654 \\
\end{array}
$$

The annual net premium for this policy is therefore $100,000 \times 0.0132654 = 1,326.54$

# Question 6.32

## Answer: C

Assuming UDD

Let $P =$ monthly net premium

$$
\begin{array}{l}
\mathrm{EPV}(\text{premiums}) = 12 P \ddot{a}_{x}^{(12)} \cong 12 P \left[ \alpha(12) \dot{a}_{x} - \beta(12) \right] \\
= 12 P \left[ 1.00020(9.19) - 0.46651 \right] \\
= 104.7039 P \\
\end{array}
$$

$$
\begin{array}{l}
\mathrm{EPV}(\text{benefits}) = 100,000 \bar{A}_{x} \\
= 100,000 \frac{i}{\delta} A_{x} = 100,000 \frac{i}{\delta} \left(1 - d \ddot{a}_{x}\right) \\
= 100,000 \frac{0.05}{\ln(1.05)} \left(1 - \frac{0.05}{1.05}(9.19)\right) \\
= 57,632.62 \\
\end{array}
$$

$$
P = \frac{57,632.62}{104.7039} = 550.43
$$

---

<!-- page 50 -->

Page 51
Copyright © Society of Actuaries

# Question 6.33

## Answer: B

The probability that the endowment payment will be made for a given contract is:

$$
\begin{array}{l}
{}_{15} p_x = \exp \left(- \int_{0}^{15} 0.02t \, dt\right) \\
= \exp \left(- 0.01 t^{2} \Big|_{0}^{15}\right) \\
= \exp \left(- 0.01 (15)^{2}\right) \\
= 0.1054
\end{array}
$$

Because the premium is set by the equivalence principle, we have $E[_{0}L] = 0$. Further,

$$
\begin{array}{l}
\operatorname{Var} \left(_{0} L\right) = 500 \left[ \left(10,000 v^{15}\right)^{2} \left(_{15} p_x\right) \left(1 - _{15} p_x\right) \right] \\
= 1,942,329,000
\end{array}
$$

Then, using the normal approximation, the approximate probability that the aggregate losses exceed 50,000 is

$$
P \left(_{0} L > 50,000\right) = P \left(Z > \frac{50,000 - 0}{\sqrt{1,942,329,000}}\right) = P(Z > 1.13) = 0.13
$$

# Question 6.34

## Answer: A

Let B be the amount of death benefit.

$$
\mathrm{EPV}(\text{Premiums}) = 500 \ddot{a}_{61} = 500 (14.6491) = 7324.55
$$

$$
\mathrm{EPV}(\text{Benefits}) = B \cdot A_{61} = (0.30243)B
$$

$$
\mathrm{EPV}(\text{Expenses}) = (0.12)(500) + (0.03)(500) \ddot{a}_{61} = (0.12)(500) + (0.03)(7324.55) = 279.74
$$

$$
\mathrm{EPV}(\text{Premiums}) = \mathrm{EPV}(\text{Benefits}) + \mathrm{EPV}(\text{Expenses})
$$

$$
7324.55 = (0.30243)B + 279.74
$$

$$
7044.81 = (0.30243)B
$$

$$
B = 23,294
$$

---

<!-- page 51 -->

Page 52
Copyright © Society of Actuaries

# Question 6.35

## Answer: D

Let $G$ be the annual gross premium. By the equivalence principle, we have

$$
G \ddot{a}_{35} = 100,000A_{35} + 0.15G + 0.04G \ddot{a}_{35}
$$

so that

$$
G = \frac{100,000A_{35}}{0.96 \ddot{a}_{35} - 0.15} = \frac{100,000(0.09653)}{0.96(18.9728) - 0.15} = 534.38
$$

# Question 6.36

## Answer: B

By the equivalence principle,

$$
4500 \overline{a}_{x:2\overline{0}} = 100,000 \overline{A}_{x:2\overline{0}}^{1} + R \overline{a}_{x:2\overline{0}}
$$

where

$$
\overline{A}_{x:2\overline{0}}^{1} = \frac{\mu}{\mu + \delta} \left(1 - e^{-20(\mu + \delta)}\right) = \frac{0.04}{0.12} \left(1 - e^{-20(0.12)}\right) = 0.3031
$$

$$
\overline{a}_{x:2\overline{0}} = \frac{1 - e^{-20(\mu + \delta)}}{\mu + \delta} = \frac{1 - e^{-20(0.12)}}{0.12} = 7.5774
$$

Solving for $R$, we have

$$
R = 4500 - 100,000 \left(\frac{0.3031}{7.5774}\right) = 500
$$

# Question 6.37

## Answer: D

By the equivalence principle, we have

$$
G \ddot{a}_{35:1\overline{0}} = 50,000A_{35} + 100a_{35} + 100A_{35}
$$

so

$$
G = \frac{50,100A_{35} + 100(\ddot{a}_{35} - 1)}{\ddot{a}_{35:1\overline{0}}} = \frac{50,100(0.09653) + 100(17.9728)}{8.0926} = 819.69
$$

---

<!-- page 52 -->

# Question 6.38

## Answer: B

Let $P$ be the annual net premium

$$
P = \frac{1000\overline{A}_{x:n]}}{\overline{a}_{x:n]} = \frac{1000(0.192)}{\overline{a}_{x:n}}
$$

where

$$
\overline{a}_{x:n]} = \frac{1 - A_{x:n]}}{d} = \frac{(1.05)}{(0.05)}\left(1 - A_{x:n]}^{1} - A_{x:n]}\right)
$$

$$
A_{x:n]} = \frac{i}{\delta}\left(A_{x:n]}^{1}\right) + {}_nE_x
$$

$$
\Rightarrow 0.192 = \frac{0.05}{0.04879}\left(A_{x:n]}^{1}\right) + 0.172
$$

$$
\Rightarrow A_{x:n]}^{1} = 0.019516
$$

$$
\Rightarrow \overline{a}_{x:n]} = \frac{1.05}{0.05}(1 - 0.019516 - 0.172) = 16.978
$$

Therefore, we have

$$
P = \frac{1000(0.192)}{16.978} = 11.31
$$

Page 53
Copyright © Society of Actuaries

---

<!-- page 53 -->

# Question 6.39

## Answer: A

Premium at issue for (40): $\frac{1000A_{40}}{\ddot{a}_{40}} = \frac{121.06}{18.4578} = 6.5587$

Premium at issue for (80): $\frac{1000A_{80}}{\ddot{a}_{80}} = \frac{592.93}{8.5484} = 69.3615$

Lives in force after ten years:

Issued at age 40: $10,000_{10}p_{40} = 10,000 \times \frac{98,576.4}{99,338.3} = 9923.30$

Issued at age 80: $10,000_{10}p_{80} = 10,000 \times \frac{41,841.1}{75,657.2} = 5530.35$

The total number of lives after ten years is therefore: $9923.30 + 5530.35 = 15,453.65$

The average premium after ten years is therefore: $\frac{(6.5587 \times 9923.30) + (69.3615 \times 5530.35)}{15,453.65} = 29.03$

Copyright © Society of Actuaries

---

<!-- page 54 -->

Page 55
Copyright © Society of Actuaries

# Question 6.40

## Answer: C

Let $P$ be the annual net premium at $x + 1$. Also, let $A_{y}^{*}$ be the expected present value for the special insurance described in the problem issued to $(y)$.

$$
P \ddot{a}_{x+1} = 1000 \sum_{k=0}^{\infty} (1.03)^{k+1} v^{k+1}_{k!} q_{x+1} = 1000 A_{x+1}^{*}
$$

We are given

$$
110 \ddot{a}_{x} = 1000 \sum_{k=0}^{\infty} (1.03)^{k+1} v^{k+1}_{k!} q_{x} = 1000 A_{x}^{*}
$$

Which implies that

$$
110 \left(1 + v p_{x} \ddot{a}_{x+1}\right) = 1000 \left(1.03 v q_{x} + 1.03 v p_{x} A_{x+1}^{*}\right)
$$

Solving for $A_{x+1}^{*}$, we get

$$
A_{x+1}^{*} = \frac{\frac{110}{1000} \left[1 + v (0.95)(7)\right] - 1.03 v (0.05)}{1.03 v (0.95)} = 0.8141032
$$

Thus, we have

$$
P = \frac{1000 (0.8141032)}{7} = 116.3005
$$

# Question 6.41

## Answer: B

Let $P$ be the net premium for year 1.

Then:

$$
P + 1.01 P v p_{x} = 100,000 v q_{x} + (1.01) (100,000) v^{2} p_{x} q_{x+1}
$$

$$
P \left[1 + \frac{1.01}{1.05} 0.99\right] = 100,000 \left(\frac{0.01}{1.05} + \frac{(1.01)(0.99)(0.02)}{(1.05)^{2}}\right) \Rightarrow P = 1416.93
$$

---

<!-- page 55 -->

Page 56
Copyright © Society of Actuaries

# Question 6.42

## Answer: D

The policy is fully discrete, so all cash flows occur at the start or end of a year.

Die Year $1 \Rightarrow L_0 = 1000\nu - 315.80 = 625.96$

Die Year $2 \Rightarrow L_0 = 1000\nu^2 - 315.80(1 + \nu) = 273.71$

Survive Year $2 \Rightarrow L_0 = 1000\nu^3 - 315.80(1 + \nu + \nu^2) = -58.03$

There is a loss if death occurs in year 1 or year 2, otherwise the policy was profitable.

$\operatorname{Pr}\left(\text{death in year 1 or } 2\right) = 1 - e^{-2\mu} = 0.113$

# Question 6.43

## Answer: C

$$
\begin{aligned}
&amp; APV(\text{expenses}) = 0.35G + 8 + 0.15Ga_{30:3} + 4a_{30:9} \\
&amp; = 0.20G + 4 + 0.15G\bar{a}_{30:3} + 4\bar{a}_{30:10} \\
&amp; G\bar{a}_{30:3} = 0.20G + 4 + 0.15G\bar{a}_{30:3} + 4\bar{a}_{30:10} + 200,000A_{30:10}^{1} \\
&amp; G = \frac{200,000A_{30:10}^{1} + 4 + 4\bar{a}_{30:10}}{0.85\bar{a}_{30:3} - 0.20} \\
&amp; 200,000A_{30:10}^{1} = 200,000\left[A_{30:10}^{1} - _{10}E_{30}\right] \\
&amp; = 200,000(0.61447 - 0.61152) = 590 \\
&amp; G = \frac{590 + 4 + 4(8.0961)}{0.85(4.5431) - 0.20} = 171.07
\end{aligned}
$$

---

<!-- page 56 -->

Question# 6.44

Answer: D

Let $P$ be the premium per 1 of insurance.

$$
P \ddot{a}_{50: \overline{10!}} = P (I A)_{50: \overline{10!}}^{1} + {}_{10} E_{50} A_{60}
$$

$$
\ddot{a}_{50: \overline{10!}} = \ddot{a}_{50} - {}_{10} E_{50} \ddot{a}_{60} = 17.0 - 0.60 \times 15.0 = 8
$$

$$
A_{60} = 1 - d \ddot{a}_{60} = 1 - \left(\frac{0.05}{1.05}\right) 15 = 0.285714
$$

$$
P \left(\ddot{a}_{50: \overline{10!}} - (I A)_{50: \overline{10!}}^{1}\right) = {}_{10} E_{50} A_{60}
$$

$$
P = \frac{{}_{10} E_{50} A_{60}}{\ddot{a}_{50: \overline{10!}} - (I A)_{50: \overline{10!}}^{1}} = \frac{0.6 \times 0.285714}{8 - 0.15} = 0.021838
$$

$$
100P = 2.18
$$

Copyright © Society of Actuaries

---

<!-- page 57 -->

Page 58
Copyright © Society of Actuaries

# Question 6.45

## Answer: E

$$
L _ {0} = 100,000 v ^ {T} - 560 \bar {a} _ {\bar {T} |} = \left(100,000 + \frac {560}{\delta}\right) e ^ {- \delta T} - \frac {560}{\delta}
$$

Since $L_{0}$ is a decreasing function of $T$, the $75^{\text{th}}$ percentile of $L_{0}$ is $L_{0}(t)$ where $t$ is such that $\operatorname{Pr}[T_{35} > t] = 0.75$.

$$
\frac {l _ {35 + t}}{l _ {35}} = 0.75
$$

$$
l _ {35 + t} = 0.75 l _ {35} = 0.75 \times 99,556.7 = 74,667.5
$$

$$
l _ {81} < 74,667.5 < l _ {80}
$$

$$
t = (80 - 35) + s
$$

$$
l _ {80 + s} = s l _ {81} + (1 - s) l _ {80}
$$

$$
74,667.5 = 73,186.3s + 75,657.2(1 - s)
$$

$$
s = 0.40054
$$

$$
t = 45.40054
$$

$$
L _ {0} (45.40054) = \left(100,000 + \frac {560}{\ln (1.05)}\right) e ^ {- 45.40054 \ln (1.05)} - \frac {560}{\ln (1.05)} = 689.25
$$

# Question 6.46

## Answer: E

Let $P$ be the premium per 1 of insurance.

$$
P \ddot {a} _ {55: \widetilde {10} \widetilde {0}} = 0.51213 P + v ^ {10} _ {10} p _ {55} \ddot {a} _ {65}
$$

$$
\ddot {a} _ {55} = \ddot {a} _ {55: \widetilde {10}} + v ^ {10} _ {10} p _ {55} \ddot {a} _ {65} \Rightarrow v ^ {10} _ {10} p _ {55} \ddot {a} _ {65} = 12.2758 - 7.4575 = 4.8183
$$

$$
7.4575 P = 0.51213 P + 4.8183 \Rightarrow P = 0.693742738
$$

$$
300 P = 208.12
$$

---

<!-- page 58 -->

Question 6.47

Answer: D

$$
G \ddot{a}_{70:10} = 100,000_{10} E_{70} \ddot{a}_{80} + 0.05 G \ddot{a}_{70:10} + 0.7 G
$$

$$
7.6491 G = (100,000)(0.50994)(8.5484) + 0.05 G(7.6491) + 0.7 G
$$

$$
\Rightarrow G = 66,383.54
$$

Question 6.48

Answer: A

Actuarial present value of insured benefits:

$$
100,000 \left[ \frac{0.95 \times 0.02}{1.06^6} + \frac{0.95 \times 0.98 \times 0.03}{1.06^7} + \frac{0.95 \times 0.98 \times 0.97 \times 0.04}{1.06^8} \right] = 5,463.32
$$

$$
\Rightarrow P\left(1 + \frac{0.95}{1.06^5}\right) = 5,463.32 \Rightarrow P = 3,195.12
$$

Question 6.49

Answer: C

$$
G \ddot{a}_{40:20}^{(12)} = 100,000 \left(\frac{i}{\delta}\right) A_{40} + 200 + 0.04 G \ddot{a}_{40:20}^{(12)}
$$

$$
\begin{array}{l}
\ddot{a}_{40:20}^{(12)} = \alpha(12) \ddot{a}_{40:20} - (1 - {}_{20} E_{40}) \beta(12) \\
= 1.00020 \cdot 12.9935 - (1 - 0.36663) \cdot 0.46651 = 12.700625
\end{array}
$$

$$
G = \frac{(100,000)(1.02480)(0.12106) + 200}{0.96 \times 12.700625} = 1033.92
$$

$$
\Rightarrow G / 12 = 86.16
$$

Page 59
Copyright © Society of Actuaries

---

<!-- page 59 -->

Page 60
Copyright © Society of Actuaries

Question 6.50

Answer: A

$$
1,000P = 1,000 \frac{A_{55}}{\bar{a}_{55}} = \frac{96.53}{18.9728} = 5.0878
$$

Benefits paid during July 2018:

$$
10,000 \times 1,000 \times q_{35} = 10,000 \times 0.391 = 3910
$$

Premiums payable during July 2018:

$$
10,000 \times (1 - q_{35}) \times 5.0878 = 9,996.09 \times 5.0878 = 50,858.10
$$

Cash flow during July 2018:

$$
3910 - 50,858 = -46,948
$$

Question 6.51

Answer: D

Under the Equivalence Principle

$$
P \ddot{a}_{62: \bar{i} \bar{0} \bar{i}} = 50,000 \left( \ddot{a}_{62} - \ddot{a}_{62: \bar{i} \bar{0} \bar{i}} \right) + P \left( (IA)_{62: \bar{i} \bar{0} \bar{i}} \right)
$$

where $(IA)_{62:\bar{i}\bar{0}\bar{i}}^{\mathrm{1}} = 11A_{62:\bar{i}\bar{0}\bar{i}}^{\mathrm{1}} - \sum_{k=1}^{10} A_{62:\bar{k}\bar{i}}^{\mathrm{1}} = 11(0.091) - 0.4891 = 0.5119$

So

$$
P = \frac{50,000 \left( \ddot{a}_{62} - \ddot{a}_{62: \bar{i} \bar{0} \bar{i}} \right)}{\ddot{a}_{62: \bar{i} \bar{0} \bar{i}} - (IA)_{62: \bar{i} \bar{0} \bar{i}}}^{\mathrm{1}} = \frac{50,000(12.2758 - 7.4574)}{7.4574 - 0.5119} = 34,687
$$

---

<!-- page 60 -->

Question 6.52

Answer: E

$$
G \ddot {a} _ {4 5: \overline {{1 0 1}}} = H A _ {4 5} + G + 0. 0 5 G \ddot {a} _ {4 5: \overline {{1 0 1}}} + 8 0 + 1 0 \ddot {a} _ {4 5} + 1 0 \ddot {a} _ {4 5: \overline {{1 0 1}}}
$$

$$
G = \frac {H A _ {4 5} + 8 0 + 1 0 \left(\ddot {a} _ {4 5} + \ddot {a} _ {4 5 : \overline {{1 0 1}}}\right)}{0 . 9 5 \ddot {a} _ {4 5 : \overline {{1 0 1}}}} - 1
$$

$$
G = \frac {H A _ {4 5} + 8 0 + 1 0 (1 7 . 8 1 6 2 + 8 . 0 7 5 1)}{(0 . 9 5 \times 8 . 0 7 5 1) - 1}
$$

$$
G = \frac {A _ {4 5}}{(0 . 9 5 \times 8 . 0 7 5 1) - 1} H + \frac {8 0 + 1 0 (1 7 . 8 1 6 2 + 8 . 0 7 5 1)}{(0 . 9 5 \times 8 . 0 7 5 1) - 1}
$$

$$
g = \frac {A _ {4 5}}{(0 . 9 5 \times 8 . 0 7 5 1) - 1}
$$

$$
f = \frac {8 0 + 1 0 (1 7 . 8 1 6 2 + 8 . 0 7 5 1)}{(0 . 9 5 \times 8 . 0 7 5 1) - 1} = 5 0. 8 0
$$

Question 6.53

Answer: D

$$
G = 0. 3 5 G + 2 0 0 0 \left(\frac {0 . 1}{1 . 0 8} + \frac {0 . 9 \times 0 . 1}{1 . 0 8 ^ {2}} + \frac {0 . 9 \times 0 . 9 \times 0 . 1}{1 . 0 8 ^ {3}}\right)
$$

$$
0. 6 5 G = 4 6 8. 1 0 7
$$

$$
G = 7 2 0. 1 6
$$

Copyright © Society of Actuaries

---

<!-- page 61 -->

Page 62
Copyright © Society of Actuaries

# Question 6.54

## Answer: A

On a unit basis, $Var(L_0) = \left(1 + \frac{P}{d}\right)^2 \left[^2 A_{45} - (A_{45})^2\right] = \left(1 + \frac{A_{45}}{d\ddot{u}_{45}}\right)^2 \left[^2 A_{45} - (A_{45})^2\right]$

$$
\begin{aligned}
&amp;= \left(\frac{d\ddot{u}_{45} + 1 - d\ddot{u}_{45}}{d\ddot{u}_{45}}\right)^2 \left[^2 A_{45} - (A_{45})^2\right] = \frac{^2 A_{45} - (A_{45})^2}{(d\ddot{u})^2} \\
&amp;= \frac{0.03463 - 0.15161^2}{\left(\frac{0.05}{1.05} \times 17.8162\right)^2} = 0.016178038
\end{aligned}
$$

The standard deviation of $L_0 = 0.127193$

(200,000)(The standard deviation of $L_0) = 25,439$

# Question 6.55

## Answer: D

$$
\begin{aligned}
\mathrm{EPV}(\text{benefits}) &amp;= 1000 \times A_{45.201}^1 + 2500 \times \frac{1}{20} \ddot{u}_{45} \\
&amp;= 1000(0.15161 - 0.35994 \times 0.35477) + 2500 \times 0.35994 \times 13.5498 = 12,216.7
\end{aligned}
$$

$$
\mathrm{EPV}(\text{premiums}) = P \times (17.8161 - 0.35994 \times 13.5498) = P \times 12.9391
$$

$$
P = \frac{12216.7}{12.9391} = 944.17
$$

---

<!-- page 62 -->

# Question 6.56

Answer: D

$$
\begin{array}{l}
A_{35:20i} = 0.37981 \\
\ddot{a}_{35:20i} = 13.0240 \\
\end{array}
$$

APV of Premium = APV of Benefits + APV of Expenses

APV of Benefits + APV of $ Expenses = 1,000,000 × $ $A_{35:20i} + 50 × \ddot{a}_{35:20i} + 100 = 380,561.20$

APV of Premium - APV of % Expenses = (0.95) × $P \times \ddot{a}_{35:20i} - (0.5) \times P = 11.8728 \times P$

$$
P = \frac{380,561.20}{11.8728} = 32,053.20
$$

Copyright © Society of Actuaries

---

<!-- page 63 -->

Page 64
Copyright © Society of Actuaries

Question 7.1

Answer: C

$$
\begin{array}{l}
{}_{10}V = 50,000 \left( A_{50} + {}_{10}E_{50}A_{60} \right) - (875) \left[ \ddot{a}_{50\ddot{i}\ddot{a}} \right] \\
= 50,000 \left[ 0.18931 + (0.60182)(0.29028) \right] - 875 \left[ 8.0550 \right] \\
= 11,152
\end{array}
$$

Question 7.2

Answer: C

$$
\begin{array}{l}
{}_{0}V = 0 \\
{}_{2}V = 2000
\end{array}
$$

Year 1:  $\left( {}_{0}V + P \right) \left( {1 + i}\right)  = {q}_{x}\left( {{2000} + {}_{1}V}\right)  + {p}_{x - 1}V$

$$
\begin{array}{l}
P (1.1) = 0.15 \left(2000 + {}_{1}V\right) + 0.85 \left( {}_{1}V\right) \\
1.1P - 300 = {}_{1}V
\end{array}
$$

Year 2:  $\left( {}_{1}V + P \right) \left( {1 + i}\right)  = {q}_{x + 1}\left( {{2000} + {}_{2}V}\right)  + {p}_{x + 1}\left( {2000}\right)$

$$
\begin{array}{l}
(1.1P - 300 + P)(1.1) = 0.165(2000 + 2000) + 0.835(2000) \\
2.31P - 330 = 2330
\end{array}
$$

$$
P = \frac{2330 + 330}{2.31} = 1152
$$

---

<!-- page 64 -->

# Question 7.3

## Answer: E

$i^{(4)} = 0.08$ means an interest rate of $j = 0.02$ per quarter. This problem can be done with two quarterly recursions or a single calculation.

Using two recursions:

$$
{}_{10.75}V = \frac{[_{10.5}V + 60(1 - 0.1)](1.02) - \frac{800 - 706}{800}(1000)}{\frac{706}{800}}
$$

$$
753.72 = \frac{[_{10.5}V + 54](1.02) - 117.50}{0.8825} \Rightarrow_{10.5}V = 713.31
$$

$$
{}_{10.5}V = \frac{[_{10.25}V](1.02) - \frac{898 - 800}{898}(1000)}{\frac{800}{898}} \Rightarrow 713.31 = \frac{[_{10.25}V](1.02) - 109.13}{0.8909}
$$

$$
{}_{10.25}V = 730.02
$$

Using a single step, ${}_{10.25}V$ is the $EPV$ of cash flows through time 10.75 plus ${}_{0.5}E_{80.25}$ times the $EPV$ of cash flows thereafter (that is, ${}_{10.75}V$).

$$
{}_{10.25}V = (1000)\left[\frac{898 - 800}{898(1.02)} + \frac{800 - 706}{898(1.02)^2}\right] - (60)(1 - 0.1)\left[\frac{800}{898(1.02)}\right] + \left[\frac{706}{898(1.02)^2}\right](753.72) = 730
$$

Page 65
Copyright © Society of Actuaries

---

<!-- page 65 -->

Page 66
Copyright © Society of Actuaries

# Question 7.4

## Answer: B

EPV of benefits at issue = $1000A_{40} + 4_{11}E_{40}(1000A_{51})$

$$
= 121.06 + (4)(0.57949)(197.80) = 579.55
$$

EPV of expenses at issue = $100 + 10(\ddot{a}_{40} - 1) = 100 + 10(17.4578) = 274.58$

$$
\pi = (579.55 + 274.58)/\ddot{a}_{40} = 854.13 / 18.4578 = 46.27
$$

$$
G = 1.02\pi = 47.20
$$

EPV of benefits at time $1 = 1000A_{41} + 4_{10}E_{41} \times 1000A_{51}$

$$
= 126.65 + (4)(0.60879)(197.80) = 608.32
$$

EPV of expenses at time $1 = 10(\ddot{a}_{41}) = 10(18.3403) = 183.40$

Gross Prem Policy Value = $608.32 + 183.40 - G\ddot{a}_{41} = 791.72 - 47.20(18.3403) = -73.94$

# Question 7.5

## Answer: E

$4.5V = v^{0.5}_{0.5}p_{x+4.5} v + v^{0.5}_{0.5}q_{x+4.5} b$, where $b = 10,000$ is the death benefit during year 5

$0.5q_{x+4.5} = \frac{0.5q_{x+4}}{1 - 0.5q_{x+4}} = \frac{0.5(0.04561)}{1 - 0.5(0.04561)} = 0.02334$

$0.5p_{x+4.5} = 0.97666$

$5V = \frac{(4V + P)(1.03) - q_{x+4}b}{p_{x+4}}$

$5V = \frac{(1,405.08 + 647.46)(1.03) - 0.04561(10,000)}{0.95439} = 1,737.25$

$4.5V = (1.03)^{-0.5}(0.97666)(1,737.25) + (1.03)^{-0.5}(0.02334)(10,000)$

$= 1,671.81 + 229.98 = 1,902$

$4.5V$ can also be calculated recursively:

$0.5q_{x+4} = 0.5(0.04561) = 0.02281$

$4.5V = \frac{(1,405.08 + 647.16)(1.03)^{0.5} - 0.02281(10,000)/(1.03)^{0.5}}{1 - 0.02281} = 1,902$

The interest adjustment on the death benefit term is needed because the death benefit will not be paid for another one-half year.

---

<!-- page 66 -->

# Question 7.6

## Answer: E

Gross premium = $G$

$$
G \ddot{a}_{45} = 2000 A_{45} + \underbrace{1 \left(\frac{2000}{1000}\right)}_{22} + 20 + \underbrace{0.5 \left(\frac{2000}{1000}\right)}_{11} + 10 \ddot{a}_{45} + 0.20 G + 0.05 G \ddot{a}_{45}
$$

$$
\left(0.95 \ddot{a}_{45} - 0.20\right) G = 2000 A_{45} + 22 + 11 \ddot{a}_{45}
$$

$$
G = \frac{2000 A_{45} + 22 + 11 \ddot{a}_{45}}{0.95 \ddot{a}_{45} - 0.20} = \frac{2000(0.15161) + 22 + 11(17.8162)}{0.95(17.8162) - 0.20} = 31.16
$$

There are two ways to proceed. The first is to calculate the gross premium policy value (with equivalence principle gross premium and original assumptions, both of which do apply here) and the net premium policy value and take the difference.

The net premium is $\frac{2000 A_{45}}{\ddot{a}_{45}} = \frac{2000(0.15161)}{17.8162} = 17.02$

The net premium policy value is $2000 A_{55} - 17.02 \ddot{a}_{55} = 2000(0.23524) - 17.02(16.0599) = 197.14$

The gross premium policy value is

$$
\begin{array}{l}
2000 A_{55} + \left[0.05(31.16) + 0.5(2000/1000) + 10\right] \ddot{a}_{55} - 31.16 \ddot{a}_{55} \\
= 2000(0.23524) + (12.56 - 31.16)(16.0599) = 171.77
\end{array}
$$

Expense policy value is $171.77 - 197.14 = -25$

The second is to calculate the expense policy value directly based on the pattern of expenses. The first step is to determine the expense premium.

The present value of expenses is

$$
\begin{array}{l}
[0.05 G + 0.5(2000/1000) + 10] \ddot{a}_{45} + 0.20 G + 1.0(2000/1000) + 20 \\
= 12.558(17.8162) + 28.232 = 251.97
\end{array}
$$

The expense premium is $251.97 / 17.8162 = 14.14$

The expense policy value is the expected present value of future expenses less future expense premiums, that is,

$$
[0.05 G + 0.5(2000/1000) + 10] \ddot{a}_{55} - 14.14 \ddot{a}_{55} = -1.582(16.0599) = -25
$$

Page 67

Copyright © Society of Actuaries

---

<!-- page 67 -->

There is a shortcut with the second approach based on recognizing that expenses that are level throughout create no expense policy value (the level expense premium equals the actual expenses). Therefore, the expense policy value in this case is created entirely from the extra first year expenses. They occur only at issue, so the expected present value is $0.20(31.16) + 1.0(2000 / 1000) + 20 = 28.232$. The expense premium for those expenses is then $28.232 / 17.8162 = 1.585$ and the expense policy value is the present value of future non-level expenses (0) less the present value of those future expense premiums, which is $1.585(16.0599) = 25$ for a reserve of $-25$.

## Question 7.7

**Answer: D**

$$
\ddot{a}_{x+10} = (1 - A_{x+10}) / d = (1 - 0.4) / (0.05 / 1.05) = 12.6
$$

$$
\ddot{a}_{x+10}^{(12)} \approx 12.6 - 11 / 24 = 12.142
$$

$$
{}_{10}V = 10,000A_{x+10} + 100\ddot{a}_{x+10} - 12\ddot{a}_{x+10}^{(12)}(30)(1 - 0.05)
$$

$$
{}_{10}V = 10,000(0.4) + 100(12.6) - 12(12.142)(28.50)
$$

$$
{}_{10}V = 1107
$$

## Question 7.8

**Answer: C**

The simplest solution is recursive:

${}_{0}V = 0$ since the policy values are net premium policy values.

$$
q_{[70]} = (0.7)(0.010413) = 0.007289
$$

$$
{}_{1}V = \frac{(0 + 35.168)(1.05) - (1000)(0.007289)}{1 - 0.007289} = 29.86
$$

Prospectively, $q_{[70]+1} = (0.8)(0.011670) = 0.009336$; $q_{[70]+2} = (0.9)(0.013081) = 0.011773$

$$
\begin{array}{l}
A_{[70]+1} = (0.009336)v + (1 - 0.009336)(0.011773)v^{2} \\
\quad + (1 - 0.009336)(1 - 0.011773)(0.47580)v^{2} = 0.44197 \\
\end{array}
$$

$$
\ddot{a}_{[70]+1} = \left(1 - A_{[70]+1}\right) / d = (1 - 0.44197) / (0.05 / 1.05) = 11.7186
$$

$$
{}_{1}V = (1000)(0.44197) - (11.7186)(35.168) = 29.85
$$

Page 68
Copyright © Society of Actuaries

---

<!-- page 68 -->

Page 69
Copyright © Society of Actuaries

# Question 7.9

## Answer: A

Let $P = 0.00253$ be the monthly net premium per 1 of insurance.

$$
\begin{array}{l}
{}_{10}V = 100,000 \left[ \frac{i}{\delta} A_{55:\overline{10}}^1 + A_{55:\overline{10}}^{-1} - 12P\bar{a}_{55:\overline{10}}^{(12)} \right] \\
= 100,000 \left[ 1.02480(0.02471) + 0.59342 - (12)(0.00253)(7.8311) \right] \\
\approx 38,100
\end{array}
$$

Where

$$
\begin{array}{l}
A_{55:\overline{10}}^1 = A_{55:\overline{10}}^{-} - {}_{10}E_{55} = 0.61813 - 0.59342 = 0.02471 \\
A_{55:\overline{10}}^{-1} = {}_{10}E_{55} = 0.59342 \\
\bar{a}_{55:\overline{10}} = 8.0192 \\
\bar{a}_{55:\overline{10}}^{(12)} = \alpha(12)\bar{a}_{55:\overline{10}}^{-} - \beta(12)\left[1 - {}_{10}E_{55}\right] \\
= 1.00020(8.0192) - 0.46651(1 - 0.59342) = 7.8311
\end{array}
$$

---

<!-- page 69 -->

Page 70
Copyright © Society of Actuaries

# Question 7.10

## Answer: C

Use superscript $g$ for gross premiums and gross premium policy values.

Use superscript $n$ (representing "net") for net premiums and net premium policy values.

Use superscript $e$ for expense premiums and expense policy values.

$$
P^g = 977.60 \text{ (given)}
$$

$$
\begin{array}{l}
P^e = \frac{0.58P^g + 450 + (0.02P^g + 50)\bar{a}_{45}}{\bar{a}_{45}} \\
= \frac{0.58(977.60) + 450 + [0.02(977.60) + 50]17.8162}{17.8162} = 126.64 \\
\end{array}
$$

Alternatively,

$$
P^n = \frac{100,000A_{45}}{\bar{a}_{45}} = 850.97 \quad P^e = P^g - P^n = 126.63
$$

$$
{}_5V^e = (0.02P^g + 50)\bar{a}_{50} - P^e\bar{a}_{50} = [0.02(977.60) + 50](17.0245) - 126.64(17.0245) = -972
$$

Alternatively,

$$
\begin{array}{l}
{}_5V^n = 100,000A_{50} - P^n\bar{a}_{50} \\
= 100,000(0.18931) - 850.97(17.0245) = 4443.66 \\
{}_5V^g = 100,000A_{50} + (50 + 0.02P^g - P^g)\bar{a}_{50} \\
= 100,000(0.18931) + [50 + 0.02(977.60) - 977.60](17.0245) = 3471.93 \\
{}_5V^e = {}_5V^g - {}_5V^n = -972 \\
\end{array}
$$

# Question 7.11

## Answer: B

$$
\begin{array}{l}
L = 10,000v^{K_{45}+1} - P\bar{a}_{\overline{K_{45}+1}} = 10,000v^{11} - P\bar{a}_{\overline{11}} \\
4450 = 10,000(0.58468) - 8.7217P \\
P = (5,846.8 - 4,450)/8.7217 = 160.15 \\
A_{55} = 1 - d\bar{a}_{55} = 1 - (0.05/1.05)(13.4205) = 0.36093 \\
{}_{10}V = 10,000A_{55} - P\bar{a}_{55} = (10,000)(0.36093) - (160.15)(13.4205) = 1,460 \\
\end{array}
$$

---

<!-- page 70 -->

Page 71
Copyright © Society of Actuaries

# Question 7.12

## Answer: E

In the final year: $(_{24}V + P)(1 + \mathrm{i}) = b_{25}(q_{68}) + 1(p_{68})$

Since $b_{25} = 1$, this reduces to $(_{24}V + P)(1 + i) = 1 \Rightarrow (0.6 + P)(1.04) = 1 \Rightarrow P = 0.36154$

Looking back to the $12^{\text{th}}$ year: $(_{11}V + P)(1 + i) = b_{12}(q_{55}) + {}_{12}V(p_{55})$

$$
\Rightarrow (5.36154)(1.04) = 14(0.15) + {}_{12}V(0.85) \Rightarrow {}_{12}V = 4.089
$$

# Question 7.13

## Answer: A

This first solution recognizes that the full preliminary term reserve at the end of year 10 for a 30 year endowment insurance on (40) is the same as the net premium policy value at the end of year 9 for a 29 year endowment insurance on (41). Then, using superscripts of FPT for full preliminary term reserve and NLP for net premium policy value to distinguish the symbols, we have

$$
\begin{aligned}
1000_{10} V^{FPT} &amp;= 1000_{9} V^{NLP} = 1000(A_{50:29} - P_{41:29}) \ddot{a}_{50:29}) \\
&amp;= 1000[0.38844 - 0.01622(12.8428)] = 180
\end{aligned}
$$

$$
\mathrm{or} = 1000\left(1 - \frac{\ddot{a}_{50:29}}{\ddot{a}_{41:29}}\right) = 1000\left(1 - \frac{12.8428}{15.6640}\right) = 180
$$

where

$$
\begin{aligned}
\ddot{a}_{41:29} &amp;= \ddot{a}_{41} - {}_{29}E_{41} \ddot{a}_{70} \\
&amp;= 18.3403 - (0.2228726)(12.0083) \\
&amp;= 15.6640
\end{aligned}
$$

$$
A_{41:29} = 1 - d(15.6640) = 0.254095
$$

$$
{}_{29}E_{41} = v^{29} \left(\frac{l_{70}}{l_{41}}\right) = (0.242946) \left(\frac{91,082.4}{99,285.9}\right) = 0.2228726
$$

$$
P_{41:29} = \frac{0.254095}{15.6640} = 0.01622
$$

---

<!-- page 71 -->

Alternatively, working from the definition of full preliminary term reserves as having  $V^{FPT} = 0$  and the discussion of modified net premium reserves in the Notation and Terminology Study Note, let  $\alpha$  be the valuation premium in year 1 and  $\beta$  be the valuation premium thereafter. Then (with some of the values taken from above),

$$
\alpha = 1000vq_{40} = 0.5019
$$

$$
\mathrm{APV} (\text{valuation premiums}) = \mathrm{APV} (\text{benefits})
$$

$$
\alpha + {}_{1}E_{40}(\ddot{a}_{41:20}) \beta = 1000A_{40:301}
$$

$$
0.5019 + 0.95188(15.6640)\beta = 242.37
$$

$$
\beta = \frac{242.37 - 0.5019}{14.9102} = 16.22
$$

Where

$$
{}_{1}E_{40} = (1 - 0.000527)v = 0.95188
$$

$$
\begin{aligned}
A_{40:301} &amp;= A_{40} + {}_{20}E_{40}({}_{10}E_{60})(1 - A_{70}) \\
&amp;= 0.12106 + 0.36663(0.57864)(1 - 0.42818) = 0.24237
\end{aligned}
$$

$$
{}_{10}V^{FPT} = 1000A_{50:201} - \beta \ddot{a}_{50:201} = 1000(0.38844) - 16.22(12.8427) = 180
$$

## Question 7.14

**Answer: A**

$$
\left( {}_{5}V + 0.96G - 50 \right)(1.05) = q_{50}(100, 200) + p_{50} V
$$

$$
(5500 + 0.96G - 50)(1.05) = (0.009)(100, 200) + (1 - 0.009)(7100)
$$

$$
(1.05)(0.96)G + 5722.5 = 7937.9
$$

$$
(1.05)(0.96)G = 2215.4
$$

$$
G = 2197.8
$$

## Question 7.15

**Answer: E**

$$
{}_{15.6}V(1 + i)^{0.4} = {}_{0.4}p_{x+15.6} \quad {}_{10}V + {}_{0.4}q_{x+15.6} \quad 100
$$

$$
{}_{15.6}V(1.05)^{0.4} = 0.957447(49.78) + 0.042553(100)
$$

$$
{}_{15.6}V = 50.91
$$

Copyright © Society of Actuaries

---

<!-- page 72 -->

Page 73
Copyright © Society of Actuaries

# Question 7.16

## Answer: D

$$
\mathrm{APV} \text{ future benefits} = 1000 \left[ 0.04v + 0.05 \times 0.96v^2 + 0.96 \times 0.95 \times (0.06 + 0.94 \times 0.683)v^3 \right] = 630.25
$$

$$
\mathrm{APV} \text{ future premiums} = 130(1 + 0.96v) = 248.56
$$

$$
E_{3}L = 630.25 - 248.56 = 381.69
$$

# Question 7.17

## Answer: D

$$
\frac{V \left[ \begin{array}{l} 10 L \\ \hline \end{array} \right]}{V \left[ \begin{array}{l} 11 L \\ \hline \end{array} \right]} = \frac{\left(1 + \frac{p}{d}\right)^2 \left(^2 A_{x+10} - A_{x+10}^2\right)}{\left(1 + \frac{p}{d}\right)^2 \left(^2 A_{x+11} - A_{x+11}^2\right)}
$$

$$
\begin{aligned}
A_{x+10} &amp;= v q_{x+10} + v p_{x+10} A_{x+11} \\
&amp;= (0.90703)^{1/2} (0.02067) + (0.90703)^{3/2} (1 - 0.02067) (0.52536) = 0.50969 \\
^2 A_{x+10} &amp;= v^2 q_{x+10} + v^2 p_{x+10}^2 A_{x+11} \\
&amp;= (0.90703)(0.02067) + (0.90703)(1 - 0.02067)(0.30783) = 0.29219 \\
\Rightarrow \frac{\operatorname{Var}\left( {kL} \right)}{\operatorname{Var}\left( {k+1}L \right)} &amp;= \frac{(0.29219) - (0.50969)^2}{(0.30783) - (0.52536)^2} = \frac{0.03241}{0.03183} = 1.018
\end{aligned}
$$

---

<!-- page 73 -->

Page 74
Copyright © Society of Actuaries

# Question 7.18

## Answer: A

$$
\begin{array}{l}
{ } _ { 1 } V _ { x } = A _ { x + 1 } - P _ { x } \ddot { a } _ { x + 1 } = 1 - d \ddot { a } _ { x + 1 } - P _ { x } \ddot { a } _ { x + 1 } \\
= 1 - \underbrace {\left(P _ {x} + d\right)} _ {= \ddot {a} _ {x}} \ddot {a} _ {x + 1} = 1 - \underbrace {\ddot {a} _ {x + 1}} _ {= \ddot {a} _ {x}} \\
\Rightarrow \ddot {a} _ {x} \left(1 - _ {1} V _ {x}\right) = \ddot {a} _ {x + 1} \\
\end{array}
$$

Since $\ddot{a}_x = 1 + vp_x\ddot{a}_{x + 1}$ substituting we get

$$
\ddot {a} _ {x} \left(1 - _ {1} V _ {x}\right) = \frac {\ddot {a} _ {x} - 1}{v p _ {x}} \Rightarrow \ddot {a} _ {x} \left(1 - _ {1} V _ {x}\right) v p _ {x} = \ddot {a} _ {x} - 1
$$

Solving for $\ddot{a}_x$, we get $\ddot{a}_x = \frac{1}{1 - (1 - _1V_x)vp_x} = \frac{1}{1 - (1 - 0.012)\left(\frac{1}{1.04}\right)(1 - 0.009)}$

$$
= 17.07942
$$

# Question 7.19

## Answer: D

Let $G$ be the annual gross premium.

Using the equivalence principle, $0.90G\ddot{a}_{40} - 0.40G = 100,000A_{40} + 300$

$$
\text{So } G = \frac{100,000(0.12106) + 300}{0.90(18.4578) - 0.40} = 765.2347
$$

The gross premium policy value after the first year and immediately after the second premium and associated expenses are paid is

$$
\begin{array}{l}
100,000A_{41} - 0.90G(\ddot{a}_{41} - 1) \\
= 12,665 - 0.90(765.2347)(17.3403) \\
= 723 \\
\end{array}
$$

---

<!-- page 74 -->

Page 75
Copyright © Society of Actuaries

# Question 7.20

## Answer: A

If $G$ denotes the gross premium, then

$$
G = \frac{1000A_{35} + 30\bar{a}_{35} + 270}{0.96\bar{a}_{35} - 0.26} = \frac{1000(0.09653) + 30(18.9728) + 270}{0.96(18.9728) - 0.26} = 52.12
$$

So that,

$$
\begin{array}{l}
R = 1000A_{36} + (30 - 0.96G)\bar{a}_{36} \\
= 1000(0.10101) + (30 - 0.96 \times 52.12)(18.8788) = -277.23 \\
\end{array}
$$

Note that $S = 0$ as per definition of FPT reserve.

# Question 7.21

## Answer: D

$$
\pi = \frac{1000}{\bar{a}_{55\bar{3}\bar{0}\bar{1}}} \frac{\left| \ddot{a}_{55} - (IA) \right|^2}{8.0192 - 0.14743} = 1021.46
$$

$$
\begin{array}{l}
{ }_{9}V = 1000 \quad {}_{1}\left| \ddot{a}_{64} + 10\pi A_{64;\bar{1}}^{1} - \pi \ddot{a}_{64;\bar{1}}\right| \\
= 1000 \frac{1}{1.05} \left( \frac{94,579.7}{95,082.5} \right) 13.5498 + 10(1021.46) \frac{1}{1.05} (0.005288) - 1021.46 \\
= 11,866 \\
\end{array}
$$

# Question 7.22

## Answer: C

$$
V \left[ L_{0} \#1 \right] = \left( B_{1} + \frac{P_{1}}{d} \right)^{2} \left( ^{2}A_{x} - A_{x}^{2} \right) = 20.55 \quad \Longrightarrow \left( 8 + \frac{1.25(1.06)}{0.06} \right)^{2} \left( ^{2}A_{x} - A_{x}^{2} \right) = 20.55
$$

$$
{ }_{2}^{2}A_{x} - A_{x}^{2} = \frac{20.55}{\left( 8 + \frac{1.25(1.06)}{0.06} \right)^{2}} = 0.0227
$$

$$
V \left[ L_{0} \#2 \right] = \left( 12 + \frac{1.875(1.06)}{0.06} \right)^{2} \left( ^{2}A_{x} - A_{x}^{2} \right) = \left( 12 + \frac{1.875(1.06)}{0.06} \right)^{2} (0.0227) = 46.24
$$

---

<!-- page 75 -->

Page 76
Copyright © Society of Actuaries

# Question 7.23

## Answer: D

We have Present Value of Modified Premiums = Present Value of level net premiums

$$
\begin{array}{l}
v q _ {x} + \beta (\ddot {a} _ {2 5: \overline {{2 0}} |} - 1) + P \cdot {} _ {2 0} E _ {2 5} \cdot \ddot {a} _ {4 5: \overline {{2 0}} |} = P \ddot {a} _ {2 5: \overline {{4 0}} |} \\
\Rightarrow \beta = \frac {P \left(\ddot {a} _ {2 5 : \overline {{4 0}}}\right) - P \cdot {} _ {2 0} E _ {2 5} \cdot \ddot {a} _ {4 5 : \overline {{2 0}}} - v q _ {x}}{\ddot {a} _ {2 5 : \overline {{2 0}}}} - 1 = \frac {P \ddot {a} _ {2 5 : \overline {{2 0}}} - v q _ {x}}{\ddot {a} _ {2 5 : \overline {{2 0}}}} - 1 \\
\end{array}
$$

We are given that $P = 0.0216$

$$
\Rightarrow \beta = \frac {0 . 0 2 1 6 (1 1 . 0 8 7) - (1 . 0 4) ^ {- 1} (0 . 0 0 5)}{1 1 . 0 8 7 - 1} = 0. 0 2 3 2 6 5
$$

For insurance of 10,000, $\beta = 233$

# Question 7.24

## Answer: C

$P^{g} = P^{n} + P^{e}$ where $P^{e}$ is the expense loading

$$
P ^ {n} = 1, 0 0 0, 0 0 0 \frac {A _ {5 0}}{\ddot {a} _ {5 0}} = 1, 0 0 0, 0 0 0 \left(\frac {0 . 1 8 9 3 1}{1 7 . 0 2 4 5}\right) = 1 1, 1 1 9. 8 6
$$

$$
P ^ {e} = P ^ {g} - P ^ {n} = 1 1, 8 0 0 - 1 1, 1 2 0 = 6 8 0
$$

# Question 7.25

## Answer: B

$$
\begin{array}{l}
V ^ {F P T} = 1 0 0, 0 0 0 A _ {[ 5 5 ] + 3} - 1 0 0, 0 0 0 P _ {[ 5 5 ] + 1} \ddot {a} _ {[ 5 5 ] + 3} \\
= 1 0 0, 0 0 0 A _ {5 8} - 1 0 0, 0 0 0 \frac {A _ {[ 5 5 ] + 1}}{\ddot {a} _ {[ 5 5 ] + 1}} \ddot {a} _ {5 8} \\
= 1 0 0, 0 0 0 \left(0. 2 7 - \frac {0 . 2 4}{\frac {1 - 0 . 2 4}{d}} \cdot \frac {1 - 0 . 2 7}{d}\right) \\
= 3 9 4 7. 3 7 \\
\end{array}
$$

---

<!-- page 76 -->

Page 77
Copyright © Society of Actuaries

# Question 7.26

## Answer: D

$$
{ } _ { 1 } V = \left( { } _ { 0 } V + P \right) ( 1 + i ) - ( 2 5 , 0 0 0 + { } _ { 1 } V - { } _ { 1 } V ) q _ { x } = P ( 1 + i ) - ( 2 5 , 0 0 0 ) q _ { x }
$$

$$
{ } _ { 2 } V = \left( { } _ { 1 } V + P \right) ( 1 + i ) - ( 5 0 , 0 0 0 + { } _ { 2 } V - { } _ { 2 } V ) q _ { x + 1 } = 5 0 , 0 0 0
$$

$$
\left(\left(P (1 + i) - 2 5, 0 0 0 q _ {x}\right) + P\right) (1 + i) - 5 0, 0 0 0 q _ {x + 1} = 5 0, 0 0 0
$$

$$
\left(\left(P (1.05) - 25,000(0.15)\right) + P\right) (1.05) - 50,000(0.15) = 50,000
$$

Solving for $P$, we get

$$
P = \frac {61,437.50}{2.1525} = 28,542.39
$$

# Question 7.27

## Answer: B

Since $G$ is determined using the equivalence principle, ${}_{0}V = 0$

$$
\begin{array}{l}
\text{Then, } _{1}V^{e} = \frac{\left(0 + \overbrace{G - 187}^{P^{e}} - 0.25G - 10\right)(1.03)}{0.992} = -38.7 \\
\Rightarrow 0.75G = \frac{-38.7(0.992)}{1.03} + 187 + 10 = 159.72 \\
\Rightarrow G = 212.97 \\
\end{array}
$$

---

<!-- page 77 -->

# Question 7.28

## Answer: D

$$
{ } _ { 2 0 } V = 0 \Longrightarrow 1 0 0 0 A _ { 6 5 } = ( P + W ) \times \ddot { a } _ { 6 5 }
$$

At issue, present value of benefits must equal present value of premium, so:

$$
1 0 0 0 A _ {4 5} = P \ddot {a} _ {4 5} + W _ {2 0} E _ {4 5} \times \ddot {a} _ {6 5}
$$

$$
3 5 4 . 7 7 = (P + W) (1 3 . 5 4 9 8) \Rightarrow P + W = 2 6 . 1 8 2 6 7 4 \Rightarrow P = 2 6 . 1 8 2 6 7 4 - W
$$

$$
1 5 1 . 6 1 = 1 7 . 8 1 6 2 P + W (0. 3 5 9 9 4) (1 3. 5 4 9 8)
$$

$$
1 5 1 . 6 1 = 1 7 . 8 1 6 2 (2 6 . 1 8 2 6 7 4 - W) + W (0. 3 5 9 9 4) (1 3. 5 4 9 8)
$$

$$
\Rightarrow W = 2 4. 3 3 4 4 7
$$

Page 78
Copyright © Society of Actuaries

---

<!-- page 78 -->

Page 79
Copyright © Society of Actuaries

Question 7.29

Answer: E

$$
\begin{array}{l}
V_{10} = 2,290 = B \left(1 - \frac{\ddot{a}_{x+10}}{\ddot{a}_x}\right) = B \left(1 - \frac{11.4}{14.8}\right) \Rightarrow B = 9,968.24 \\
G \ddot{a}_x = 25 + 5 \ddot{a}_x + B \times A_x \\
A_x = 1 - d \ddot{a}_x = 1 - \left(\frac{0.04}{1.04} \times 14.8\right) = 0.430769231 \\
G \times 14.8 = 25 + 5 \times 14.8 + 9,968.24 \times 0.430769231 \\
\Rightarrow G = 296.82 \\
{}_{10}V^g = 9,968.24 A_{x+10} + 5 \ddot{a}_{x+10} - 296.82 \ddot{a}_{x+10} \\
A_{x+10} = 1 - d \ddot{a}_{x+10} = 1 - \left(\frac{0.04}{1.04} \times 11.4\right) = 0.561538462 \\
{}_{10}V^g = 9,968.24 \times 0.561538462 + 5 \times 11.4 - 296.82 \times 11.4 \\
\Rightarrow {}_{10}V^g = 2,270.80 \\
\end{array}
$$

Alternatively, the expense net premium is based on the extra expenses in year 1, so

$$
P^e = (30 - 5) / 14.8 = 1.68919
$$

$$
{}_{10}V^e = 0 - 1.68919(11.4) = -19.26
$$

$$
{}_{10}V^g = {}_{10}V^n + {}_{10}V^e = 2290 - 19.26 = 2270.74
$$

Question 7.30

Answer: E

$$
\begin{array}{l}
L_{10} = 10,000 A_{15} = 965.30 \\
L_{10}^* = 10,000 \\
L_{10}^* - L_{10} = 10,000 - 965.30 = 9034.70 \\
\end{array

---

<!-- page 79 -->

Page 80
Copyright © Society of Actuaries

Question 7.31

Answer: E

Future expenses at $x + 2 = 0.08G + 5$

Expense load at $x + 2 = P^{e}$

$$
-23.64 = (0.08G + 5) - P^{e}
$$

$$
\Rightarrow P^{e} = 58.08
$$

$$
1000P_{x:\overline{31}} = 368.05 - 58.08 = 309.97
$$

Question 7.32

Answer: B

$$
L_{A} = v^{T} - 0.10\overline{a}_{\overline{71}} = \left(1 + \frac{10}{6}\right)v^{T} - \frac{10}{6}
$$

$$
Var(L_{A}) = \left(1 + \frac{10}{6}\right)^{2} Var(v^{T}) = 0.455 \Rightarrow Var(v^{T}) = 0.06398
$$

$$
L_{B} = 2v^{T} - 0.16\overline{a}_{\overline{71}} = \left(2 + \frac{16}{6}\right)v^{T} - \frac{16}{6}
$$

$$
Var(L_{B}) = \left(2 + \frac{16}{6}\right)^{2} Var(v^{T}) = \left(2 + \frac{16}{6}\right)^{2} (0.06398) = 1.39
$$

Question 7.33

Answer: C

$$
A_{80:\overline{101}}^{1} = A_{80:\overline{101}} - {}_{10}E_{80} = 0.67674 - 0.33952 = 0.33722
$$

$$
\overline{A}_{80:\overline{101}}^{1} = \frac{0.05}{\ln(1.05)} 0.33722 = 0.34559
$$

EPV future benefits $= 1000(0.34559) + 500(0.33952) = 515.35$

EPV future net premiums $= \ddot{a}_{80:\overline{101}}P = 6.7885(35.26) = 239.36$

Policy value $= 515.36 - 239.36 = 276$

---

<!-- page 80 -->

Page 81
Copyright © Society of Actuaries

# Question 7.34

## Answer: D

$$
\begin{array}{l}
(_{10.5} V + P)(1 + i)^{0.25} = 1,000,000 \times _{0.25} q_{50.5} + _{0.25} p_{50.5} \times _{50.75} V \\
(10,000 + 750)(1 + 0.05)^{0.25} = 1,000,000 \times \left(1 - \frac{(1 - 0.75 \times 0.01)}{(1 - 0.5 \times 0.01)}\right) + \left(\frac{(1 - 0.75 \times 0.01)}{(1 - 0.5 \times 0.01)}\right) \times _{50.75} V \\
\end{array}
$$

$$
_{50.75} V = 8,390
$$

# Question 7.35

## Answer: D

The modified net premium reserve at duration 2 is: $_{2} V^{\mathrm{mod}} = 100000 A_{62} - P^{\mathrm{mod}} \ddot{a}_{62}$

$$
P^{\mathrm{mod}} = 100000 \frac{A_{62}}{\ddot{a}_{62}} = 100000 \left(\frac{0.31495}{14.3861}\right) = 2189
$$

# Question 7.36

## Answer: B

There is no change to $_{9} V$ because there were no errors after time 9.

An equation for $_{8} V^{\text{orig}}$ is $_{8} V^{\text{orig}} + P - e = 1000(0.003736) / 1.05 + 100(0.996264) / 1.05$

An equation for $_{8} V^{\text{nov}}$ is $_{8} V^{\text{nov}} + P - e = 1000(0.002736) / 1.05 + 100(0.997264) / 1.05$

By subtraction, $_{8} V^{\text{nov}} - _{8} V^{\text{orig}} = 1000(-0.001) / 1.05 + 100(0.001) / 1.05 = -0.86$

$$
_{8} V^{\text{nov}} = 86.74 - 0.86 = 85.88 \text{ (B)}
$$

In those equations, $P - e$, which cancels, represents the gross premium less all expenses. You could think of $P$ as the gross premium less commissions, and $e$ as the flat expenses. However you think of representing them, they cancel.

# Question 7.37

## Answer: D

$$
\ddot{a}_{65.5} = \ddot{a}_{65} - {}_{5} E_{65} \times \ddot{a}_{70} = 13.5498 - 0.75455(12.0083) = 4.4889
$$

EPV future net premiums = 4.4889 (5,808) = 26,072

130,580 = EPV future benefits – EPV future net premiums = EPV future benefits – 26,072

EPV future benefits = 156,652

---

<!-- page 81 -->

Page 82
Copyright © Society of Actuaries

# Question 7.38

## Answer: A

There is no change in the EPV of future benefits or of future gross premiums. Each year that a premium is due, the expense changes by (3% - 2%) of 16, or 0.16. Since at the end of year 10, the insured is 60 with 20 remaining premiums, the EPV of future expense rises by

$$
0.16 \ddot{a}_{60:20} = 0.16(12.3816) = 1.981
$$

The new reserve is $110 + 1.981 = 112$

# Question 7.39

## Answer: C

$$
\begin{array}{l}
(_{18} V + P)(1 + i) = p_{[45] + 18} \times_{19} V \\
{}_{18} V = 0.976956 \times 575,000 / 1.05 - 20,000 = 515,000 \\
\end{array}
$$

# Question 7.40

## Answer: A

The policy value at duration 2 is $_{2}V^{\mathrm{mod}} = 1000A_{62} - (P^{\mathrm{mod}})(\ddot{a}_{62}) = 0$

$$
P^{\mathrm{mod}} = 1000A_{62} / \ddot{a}_{62} = 1000(0.31495) / 14.3861 = 21.89
$$

$$
{}_{5} V^{\mathrm{mod}} = 1000A_{65} - (P^{\mathrm{mod}})(\ddot{a}_{65}) = 1000(0.35477) - 21.89(13.5498) = 58
$$

# Question 7.41

## Answer: C

For deaths in the first fifteen years, the values of the loss function decrease. The loss if the policyholder survives the term is not part of that pattern. The value of this loss is:

$$
\begin{array}{l}
{}_{5} L = v^{15}6750 \ddot{x}_{20} - 0.95(6750) \ddot{a}_{15} = 0.48102(6750)(34.71925) - 0.95(6750)(10.89864) \\
= 112,729.41 - 69,887.53 = 42,842. \\
\end{array}
$$

Assume that the $90^{\text{th}}$ percentile is higher than this value. Then, we want the first $10\%$ of deaths. $0.90l_{75} = 76,683.15$ which is between $l_{79}$ and $l_{80}$. The loss for deaths between these ages is:

$$
100,000 v^{5} = 0.95(6750) \ddot{a}_{5} = 100,000(0.78353) - 0.95(6750)(4.54595) = 78,353 - 29,151 = 49,202.
$$

Because this value is larger than 42,842, it is the solution.

# ALL QUESTIONS FROM CHAPTER 18 HAVE BEEN DELETED