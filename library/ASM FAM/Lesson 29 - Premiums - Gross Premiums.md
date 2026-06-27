<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 29 Premiums: Gross Premiums -->



<!-- page 613 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 29

## Premiums: Gross Premiums

**Reading:** Actuarial Mathematics for Life Contingent Risks 3rd edition 6.4.2

An insurance company must charge a premium high enough not only to cover benefits but also expenses.

There are various types of expenses. Categories of expenses we'll consider, and examples of each, are

**Per-premium expenses** Expenses which vary as a percent of premium. Examples are commissions and premium taxes.

**Per-policy expenses** Expenses which are a fixed amount per policy, regardless of policy size. Examples are premium collection expenses and policy issue expenses.

**Per-face amount expenses** Expenses which vary by size of policy. Usually expressed per 1000 of face amount. An example is underwriting (to some extent). We will usually specify the size of the policy we're considering and combine these with the per-policy expenses.

**Claim expenses, or settlement expenses** Expenses incurred in settling a death (or other) claim. These can depend on the size of the claim or they can be fixed.

Expenses other than claim expenses may vary between the first year of a policy and the other years, the *renewal* years. First year commissions are usually a higher percentage of premiums than renewal commissions. Many other expenses such as underwriting and policy issue occur only in the first year.

A *gross premium* is a premium actually charged by the company. It may take into account expenses and profits. It is not necessarily determined using the equivalence principle. Before we discuss how to calculate the gross premium, we'll discuss gross future loss.

### 29.1 Gross future loss

The *gross future loss at issue* $_0L$ is the random variable equal to the present value at issue of benefits plus expenses minus the present value at issue of gross premiums. Occasionally we will write it as $_0L^g$ to distinguish it from net future loss.

> On exams, if expenses are stated in the text of the question, they should be used to solve the question. Thus premiums would be gross premiums. But if expenses are not stated, they are 0.

We will assume expenses are expressed as a percent of the premium, which may differ between the first year and other years and which is payable at the same time as the premiums, plus a fixed amount per policy which may differ between first year and renewal, plus a fixed amount of settlement expenses at the time of death.¹

**EXAMPLE 29A** For a fully discrete whole life insurance of 1000 on (45), premiums of 22 are payable annually. You are given

i) $v = 0.96$
ii) Initial expenses are 50% of first year premium plus 100.
iii) Renewal expenses are 5% of renewal premiums plus 4, and are paid at the beginning of each year.

¹As mentioned above, we assume that per-1000 expenses are expressed as a fixed amount per policy.



<!-- page 614 -->

29. PREMIUMS: GROSS PREMIUMS

Calculate the gross future loss if the policyholder dies at time 30.2.

SOLUTION: Instead of expressing the expenses as $x$ in the first year and $y$ annually starting with the second year, we will find it more convenient to express the expenses as $y$ in every year including the first plus $x - y$ in the first year. Here, we would express them as $5\%$ of each premium plus 4, plus $45\%$ of first year premium plus 96. The gross future loss is $1000v^{31}$ for the benefit, plus $0.45(22) + 96$ for excess initial expense, plus $(0.05(22) + 4)\bar{a}_{5\Pi}$ for annual expenses, minus $22\bar{a}_{5\Pi}$ collected in premiums.

$$
\bar{a}_{5\Pi} = \frac{1 - 0.96^{31}}{0.04} = 17.94742
$$

$$
{ } _ { 0 } L ^ { g } = 1000(0.96^{31}) + \underbrace{0.45(22) + 96}_{105.9} + \underbrace{(0.05(22) + 4 - 22)}_{-16.9} (17.94742) = \boxed{84.692}
$$

EXAMPLE 29B For a fully discrete whole life insurance of 1000 on (50), you are given:

i) $A_{50} = 0.35$
ii) $\bar{a}_{50} = 13$
iii) The annual premium is 40.
iv) Expenses are payable at the beginning of the year.
v) The expenses are:

|   | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  First Year | 45% | 55.00  |
|  Renewal | 5% | 5.75  |

Calculate the expected gross future loss.

SOLUTION: The expected present value of premiums is $40(13) = 520$. The expected present value of benefits is 350. The expected present value of expenses is

$$
\underbrace{(0.4 + 0.05(13))(40)}_{\text{per premium}} + \underbrace{49.25 + 5.75(13)}_{\text{per policy}} = 166
$$

The expected gross future loss is $350 + 166 - 520 = \boxed{-4}$.

## 29.2 Gross premium

The gross premium may be calculated using the equivalence principle, setting $\mathbf{E}[_0L^g] = 0$.

EXAMPLE 29C For a fully discrete 10-pay whole life insurance of 10,000 on (45), you are given:

i) $A_{45} = 0.25$
ii) $\bar{a}_{45:\overline{101}} = 7$
iii) $d = 0.05$
iv) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 50% | 200  |
|  2+ | 10% | 20  |

v) Expenses are paid at the beginning of the year.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 615 -->

29.2. GROSS PREMIUM
593

Calculate the net and gross premium for this policy using the equivalence principle.

SOLUTION: Let $G$ be the gross premium. The expected present value of the premiums is $G\bar{a}_{45:\overline{101}}$, since it is a 10-payment policy. The expected present value of the benefits is $10,000A_{45}$. The expected present value of the per policy expenses is $20\bar{a}_{45} + 180$. The expected present value of the per-premium expenses is $G(0.1\bar{a}_{x:\overline{101}} + 0.4)$. Notice that the per premium expenses are limited to the premium payment period, or 10 years, while the per-policy expenses are for the life of the contract.

By the equivalence principle,

$$
\begin{array}{l}
G \bar {a} _ {4 5: \overline {{1 0 1}}} = 1 0, 0 0 0 A _ {4 5} + G (0. 4 + 0. 1 \bar {a} _ {4 5: \overline {{1 0 1}}}) + 1 8 0 + 2 0 \bar {a} _ {4 5} \\
\bar {a} _ {4 5} = \frac {1 - A _ {4 5}}{d} = \frac {1 - 0 . 2 5}{0 . 0 5} = 1 5 \\
(G) (7) = 2 5 0 0 + G (0. 4 + 0. 1 (7)) + 1 8 0 + 2 0 (1 5) \\
(G) (5. 9) = 2 9 8 0 \\
G = \boxed {5 0 5. 0 8}
\end{array}
$$

The net premium, which we'll call $P$, is

$$
P = 1 0, 0 0 0 \left(\frac {0 . 2 5}{7}\right) = \boxed {3 5 7. 1 4}
$$

EXAMPLE 29D A 10-year deferred life annuity-due on $(x)$ pays 100 per year, and is purchased with a single premium. The single premium is refunded with $5\%$ interest at the moment of death if death occurs within the first 10 years.

The company pays a $10\%$ commission, and has administrative expenses of $E$ at the time of each annuity payment, where $E$ is 1 at the time of the first payment and then increases at a $3\%$ rate compounded annually.

You are given:

i) The gross premium is calculated using the equivalence principle.
ii) Present values are calculated at $i = 0.05$.
iii) $p_x = 0.85$
iv) $\bar{a}_{x + 10} = 12.75$ at $i = 0.05$.
v) $\bar{a}_{x + 10} = 36.95$ at $i = 0.019417$.

Calculate the gross premium.

SOLUTION: Let $G$ be the gross premium. The present value of the refund of premium in the first 10 years is

$$
G \int_ {0} ^ {1 0} 1. 0 5 ^ {t} v _ {t} ^ {t} p _ {x} \mu_ {x + t} d t = G \int_ {0} ^ {1 0} _ {t} p _ {x} \mu_ {x + t} d t = G _ {1 0} q _ {x} = 0. 1 5 G
$$

A 10-year pure endowment has expected present value $0.85 / 1.05^{10} = 0.521826$. The EPV of the 10-year deferred life annuity is $_{10}E_x\bar{a}_{x + 10} = 0.521826(12.75) = 6.65328$.

The expenses increasing at $3\%$ are discounted at $5\%$, so they form an annuity at the following interest rate:

$$
\frac {1 . 0 5}{1 . 0 3} - 1 = 0. 0 1 9 4 1 7
$$

Thus the expected present value of the annual expenses is $(0.521826)(36.95) = 19.28148$. Putting everything together,

$$
\begin{array}{l}
G = 1 0 0 _ {1 0} E _ {x} \bar {a} _ {x + 1 0} + \mathrm {E P V} (\text {administrative expenses}) + \mathrm {E P V} (\text {commissions}) + \mathrm {E P V} (\text {refund of premium}) \\
= (6. 6 5 3 2 8) (1 0 0) + 1 9. 2 8 1 4 8 + 0. 1 G + 0. 1 5 G \\
\end{array}
$$

$$
G = \frac {6 6 5 . 3 2 8 + 1 9 . 2 8 1 4 8}{0 . 7 5} = \boxed {9 1 2. 8 1}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 616 -->

29. PREMIUMS: GROSS PREMIUMS

Table 29.1: Summary of expense concepts

|  To calculate the gross premium G by the equivalence principle, equate G times an annuity-due for the premium payment period with the sum of 1. An insurance for the face amount plus settlement expenses 2. G times an annuity-due for the premium payment period of renewal percent of premium expense, plus the excess of the first year percentage over the renewal percentage 3. An annuity-due for the coverage period of the renewal per-policy and per-1000 expenses, plus the excess of first year over renewal expenses  |
| --- |

![img-0.jpeg](_assets/Lesson 29 - Premiums - Gross Premiums/p616-i0-img-0.jpeg)

Quiz 29-1 For a fully discrete 20 year term insurance contract of 100,000 on  $(x)$ , you are given:

i)  $A_{x - 200} = 0.2$
ii)  $A_{x - 200}^{1} = 0.07$
iii)  $i = 0.1$
iv) Expenses per 1000 of face amount are 5.00 in the first year, 1.50 in other years, and are paid at the beginning of the year.
v) Commissions and taxes are  $40\%$  of the gross premium in the first year,  $10\%$  in other years, and are paid at the beginning of the year.
vi) Settlement expenses are  $0.1\%$  of the face amount and are paid at the time the benefit is paid.

Calculate the gross premium using the equivalence principle.

# Exercises

29.1. For a fully discrete 20-year endowment insurance of 10,000 on (45),

i) Commissions are  $40\%$  of the gross premium in the first year,  $5\%$  in other years, payable at the time premiums are paid.
ii) Claim settlement expenses are 100.
iii) Other expenses are 50 in the first year, 10 in other years, payable at the beginning of the year.
iv) The premium is 400.
v)  $v = 0.95$

Calculate the gross future loss at issue if the insured dies in the third year.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 617 -->

EXERCISES FOR LESSON 29
595

29.2. For a fully discrete 20-year endowment insurance of 10,000 on (50), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) The annual premium is 495.
iv) Expenses are payable at the beginning of the year.
v) The expenses are:

|   | Percent of Premium | Per Policy | Per 1000 of Insurance  |
| --- | --- | --- | --- |
|  First Year | 35% | 20 | 15.00  |
|  Renewal | 5% | 5 | 1.50  |

vi) $L$ is the loss-at-issue random variable.

Calculate $E[L]$.

29.3. For a fully discrete 30-year term insurance on (25) for 1000:

i) Expenses are
- 55% of premium plus 10 in year 1.
- 10% of premium plus 5 in other years.

ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$

Calculate the gross annual premium using the equivalence principle.

29.4. For a fully discrete whole life insurance of face amount 1000 on $(x)$:

i) Premiums are payable at the beginning of each year.
ii) Expenses are
- 50% of premium plus 10 in the first year
- 10% of premium plus $k$ in renewal years

iii) The gross annual premium calculated using the equivalence principle is 14.
iv) $A_{x} = 0.207$
v) $d = 0.04$

Determine $k$.

29.5. [150-F89:6] $G$ is the gross level annual premium determined by the equivalence principle for a fully discrete 20-payment whole life insurance of 1000 on the life of $(x)$.

You are given:

i) $G = 21$
ii) $1000A_{x} = 202$
iii) $\tilde{a}_{x:\overline{208}} = 11.6$
iv) $d = 0.06$
v) Expenses are incurred at the beginning of the year.
vi) Percent of premium expenses are 12% in the first year and 3% thereafter.
vii) Per policy expenses are $k$ in the first year and 2 in each year thereafter.

Calculate $k$.

(A) 5.8
(B) 6.8
(C) 7.8
(D) 8.9
(E) 11.2

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 618 -->

29. PREMIUMS: GROSS PREMIUMS

29.6. For a fully discrete 30-pay whole life insurance with face amount 1000 on $(x)$:

i) Expenses are $50\%$ of premium plus 15 in year 1, and $k\%$ of premium plus 2 in other years.
ii) The gross annual premium determined by the equivalence principle is 28.
iii) $\bar{a}_x = 15$.
iv) $\bar{a}_{x:\overline{50}} = 12$.
v) $d = 0.05$

Determine $k$.

29.7. [150-81-94:12] For a special fully discrete whole life insurance on $(x)$, you are given:

i) The net single premium is 450.
ii) The level annual gross premium determined by the equivalence principle is 85.
iii) Death is the only decrement.
iv) Expenses, which occur at the beginning of the policy year, are as follows:

|   | First Year | Renewal Years  |
| --- | --- | --- |
|  Percentage of premium | 80% | 10%  |
|  Per policy | 25 | 25  |

Calculate $a_{x}$.

(A) 8.06
(B) 8.89
(C) 9.06
(D) 9.89
(E) 10.06

29.8. [150-F97:24] For a fully discrete 5-payment 10-year deferred 20-year term insurance of 1000 on (30), you are given:

i) The following expenses:

|   | Year 1 |   | Years 2–10  |   |
| --- | --- | --- | --- | --- |
|   |  Percent of Premium | Per Policy | Percent of Premium | Per Policy  |
|  Taxes | 5% | 0 | 5% | 0  |
|  Sales commission | 25% | 0 | 10% | 0  |
|  Policy maintenance | 0 | 20 | 0 | 10  |

ii) Expenses are paid at the beginning of each policy year.
iii) The gross premium is determined using the equivalence principle.

Which of the following is a correct expression for the gross premium?

(A) $(1000_{10;20}A_{30} + 20 + 10a_{30:\overline{19}}) / (0.95\bar{a}_{30:5} - 0.25 - 0.10\bar{a}_{30:4})$
(B) $(1000_{10;20}A_{30} + 20 + 10a_{30:\overline{19}}) / (0.85\bar{a}_{30:5} - 0.15)$
(C) $(1000_{10;20}A_{30} + 20 + 10a_{30:\overline{19}}) / (0.95\bar{a}_{30:5} - 0.25 - 0.10\bar{a}_{30:4})$
(D) $(1000_{10;20}A_{30} + 20 + 10a_{30:\overline{9}}) / (0.95\bar{a}_{30:5} - 0.25 - 0.10\bar{a}_{30:4})$
(E) $(1000_{10;20}A_{30} + 20 + 10a_{30:\overline{9}}) / (0.85\bar{a}_{30:5} - 0.15)$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 619 -->

EXERCISES FOR LESSON 29
597

29.9. For a 10-payment 20-year endowment insurance of 1000 on (40), you are given:

i) The following expenses:

|   | First Year |   | Subsequent Years  |   |
| --- | --- | --- | --- | --- |
|   |  Percent of Premium | Per Policy | Percent of Premium | Per Policy  |
|  Taxes | 4% | 0 | 4% | 0  |
|  Sales Commission | 25% | 0 | 5% | 0  |
|  Policy Maintenance | 0 | 10 | 0 | 5  |

ii) Expenses are paid at the beginning of each policy year.
iii) Death benefits are payable at the moment of death.
iv) The premium is determined using the equivalence principle.

Which of the following is a correct expression for the premium?

(A)  $(1000\bar{A}_{40:\overline{201}} + 10 + 5a_{40:\overline{91}}) / (0.96\bar{a}_{40:\overline{101}} - 0.25 - 0.05\bar{a}_{40:\overline{91}})$
(B)  $(1000\bar{A}_{40:\overline{201}} + 10 + 5a_{40:\overline{91}}) / (0.91\bar{a}_{40:\overline{101}} - 0.2)$
(C)  $(1000\bar{A}_{40:\overline{201}} + 10 + 5a_{40:\overline{191}}) / (0.96\bar{a}_{40:\overline{101}} - 0.25 - 0.05\bar{a}_{40:\overline{91}})$
(D)  $(1000\bar{A}_{40:\overline{201}} + 10 + 5a_{40:\overline{191}}) / (0.91\bar{a}_{40:\overline{101}} - 0.2)$
(E)  $(1000\bar{A}_{40:\overline{201}} + 10 + 5a_{40:\overline{91}}) / (0.95\bar{a}_{40:\overline{101}} - 0.2 - 0.04\bar{a}_{40:\overline{201}})$

29.10. [MLC-S07:11] For a 10-payment, fully discrete, 20-year term insurance of 1000 on (40), with benefits paid at the end of the year of death, you are given:

i)  $i = 0.05$
ii) Mortality follows the Standard Ultimate Life Table.
iii) The following expenses, which are incurred at the beginning of each policy year:

|   | Year 1 |   | Years 2+  |   |
| --- | --- | --- | --- | --- |
|   |  % of premium | Constant | % of premium | Constant  |
|  Taxes | 4% | 0 | 4% | 0  |
|  Sales Commission | 25% | 0 | 5% | 0  |
|  Policy maintenance | 0% | 10 | 0% | 5  |

Calculate the gross premium using the equivalence principle.

29.11. [150-F96:16] For a fully discrete whole life insurance of 100,000 on  $(x)$ , you are given:

i) Expenses, paid at the beginning of the year, are as follows:

|  Year | Percent of Premium Expenses | Per 1000 Expenses | Per Policy Expenses  |
| --- | --- | --- | --- |
|  1 | 50% | 2.0 | 150  |
|  2+ | 4% | 0.5 | 25  |

ii)  $i = 0.04$
iii)  $\bar{a}_x = 10.8$
iv) Death is the only decrement.

Calculate the gross premium using the equivalence principle.

(A) 5800
(B) 5930
(C) 6010
(D) 6120
(E) 6270

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 620 -->

29. PREMIUMS: GROSS PREMIUMS

29.12. For a fully discrete 20-pay whole life policy on $(x)$, you are given:

i) $q_{x + k} = 0.01, k \geq 0$
ii) $i = 0.04$
iii) The death benefit is $10,000(1.03^{K_x})$.
iv) Expenses are $55\%$ of premium plus 80 in the first year, $5\%$ of premium plus 2 in renewal years.

Calculate the gross premium using the equivalence principle.

29.13. A 20-year deferred annuity-due on (45) pays 1000 per year. Annual premiums are payable at the beginning of the first 20 years. The company pays commissions of $6\%$ on each premium payment. The company's other expenses are 10 per premium collection and 20 per annuity payment.

You are given:

i) $\tilde{a}_{45} = 17.42$
ii) $\tilde{a}_{45 - \overline{50}} = 13.55$
iii) $20E_{45} = 0.3848$

Calculate the gross premium using the equivalence principle.

29.14. [M-S05:30] For a fully discrete whole life insurance of 1000 on (50), you are given:

i) The annual per policy expense is 1.
ii) There is an additional first year expense of 15.
iii) The claim settlement expense of 50 is payable when the claim is paid.
iv) All expenses, except the claim settlement expense, are paid at the beginning of the year.
v) $l_{x} = 20(100 - x),\quad 0\leq x\leq 100.$
vi) $i = 0.05$

Calculate the level gross premium using the equivalence principle.

(A) 27
(B) 28
(C) 29
(D) 30
(E) 31

29.15. [150-83-96:42] For a semicontinuous 20-year endowment insurance of 25,000 on $(x)$, you are given:

i) The following expenses are payable at the beginning of the year:

|   | Percent of Premium | Per 1000 Insurance | Per Policy  |
| --- | --- | --- | --- |
|  First Year | 25% | 2.00 | 15.00  |
|  Renewal | 5% | 0.50 | 3.00  |

ii) Deaths are uniformly distributed over each year of age.
iii) $\tilde{A}_{x - 50} = 0.4058$
iv) $A_{x - 50} = 0.3195$
v) $\tilde{a}_{x - 50} = 12.522$
vi) $i = 0.05$
vii) Premiums are determined using the equivalence principle.

Calculate the level annual premium.

(A) 884
(B) 888
(C) 893
(D) 909
(E) 913

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 621 -->

EXERCISES FOR LESSON 29
599

29.16. [150-S98:26] For a special single premium 2-year endowment insurance on (x), you are given:

i) Death benefits, payable at the end of the year of death, are:
b₁ = 3000
b₂ = 2000

ii) The maturity benefit is 1000.

iii) Expenses, payable at the beginning of the year:
(a) Taxes are 2% of the gross single premium.
(b) Commissions are 3% of the gross single premium.
(c) Other expenses are 15 in the first year and 2 in the second year.

iv) i = 0.04
v) pₓ = 0.9; pₓ+1 = 0.8

Calculate the single gross premium using the equivalence principle.

(A) 670
(B) 940
(C) 1000
(D) 1300
(E) 1370

29.17. [M-S05:4] For a fully discrete whole life insurance of 100,000 on (35) you are given:

i) Percent of premium expenses are 10% per year.
ii) Per policy expenses are 25 per year.
iii) Per thousand expenses are 2.50 per year.
iv) All expenses are paid at the beginning of the year.
v) 1000P₃₅ = 8.36.

Calculate the level gross premium using the equivalence principle.

(A) 930
(B) 1041
(C) 1142
(D) 1234
(E) 1352

29.18. [M-F05:15] For a fully discrete 15-payment whole life insurance of 100,000 on (x), you are given:

i) The level gross annual premium using the equivalence principle is 4669.95.
ii) 100,000Aₓ = 51,481.97
iii) $\bar{a}_{x:\overline{151}} = 11.35$
iv) d = 0.02913
v) Expenses are incurred at the beginning of the year.
vi) Percent of premium expenses are 10% in the first year and 2% thereafter.
vii) Per policy expenses are K in the first year and 5 in each year thereafter until death.

Calculate K.

(A) 10.0
(B) 16.5
(C) 23.0
(D) 29.5
(E) 36.5

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 622 -->

29. PREMIUMS: GROSS PREMIUMS

29.19. [M-F05:29] For a fully discrete whole life insurance of 1000 on (60), you are given:

i) The expenses, payable at the beginning of the year, are:

|  Expense Type | First Year | Renewal Years  |
| --- | --- | --- |
|  % of Premium | 20% | 6%  |
|  Per Policy | 8 | 2  |

ii) The level gross premium is 41.20.
iii)  $i = 0.05$
iv)  ${}_{0}L$  is the present value of the loss random variable at issue.

Calculate the value of  ${}_{0}L$  if the insured dies in the third policy year.

(A) 770

(B) 790

(C) 810

(D) 830

(E) 850

29.20. [150-S88:A3(a)] A fully-discrete whole life insurance issued to (30) provides a death benefit of 1000 in year 1, 2000 in year 2, 3000 in year 3, ..., 9000 in year 9, and 10,000 thereafter.

You are given:

i)  $\ddot{a}_{30} = 15$
ii) The net single premium for this policy is 600.
iii)  $q_{30} = 0.001$
iv)  $q_{31} = 0.002$
v)  $i = 0.05$
vi) Expenses are incurred at the beginning of the year. Expenses are  $20\%$  of the gross premium in year 1,  $5\%$  of the gross premium each year thereafter, and 5 per policy each year.

Calculate the level annual gross premium using the equivalence principle.

29.21. For a whole life insurance on (50) with benefits of 10,000 payable at the end of the year of death:

i)  $A_{50} = 0.3950$
ii)  $i = 0.05$
iii)  $\mu_{50} = 0.007$
iv) Premiums are payable quarterly at the beginning of each quarter.
v) The following expenses are payable:

|   | Percent of Premium | Per 1000 Insurance | Per Policy  |
| --- | --- | --- | --- |
|  First Year | 65% | 2.00 | 25.00  |
|  Renewal | 5% | 0.50 | 5.00  |

vi) Per policy expenses are payable at the beginning of each year.
vii) Renewal per 1000 expenses are payable at the rate of 0.125 at the beginning of each quarter. An additional 1.50 per 1000 is payable at policy issue.
viii) Percent of premium expenses of  $5\%$  are payable at the time premiums are paid. An additional  $60\%$  of first year premium is payable at policy issue.
ix) The gross premium is calculated using the equivalence principle.

Using Woolhouse's formula to three terms, calculate the gross premium payable annually.

Additional old SOA Exam LTAM questions: F18:13,B4(b)(i), S19:13,B1(a), F19:11,B1(a),B4(b)-(c),(e)-(f),B6(a), S20:11,B5(a), F20:12,B5(a)-(b), S21-1:B2(a), F21-A:B1(a)-(b), F21-B:10,11,B1(b),B5(a)

Multiple choice sample questions: 6.2, 6.8, 6.9, 6.16, 6.23, 6.25, 6.28, 6.29, 6.34, 6.35, 6.36, 6.37, 6.43, 6.47, 6.49, 6.52, 6.53, 6.56

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 623 -->

EXERCISES FOR LESSON 29
601

# Solutions

29.1. The present value of benefits and settlement expenses is $10,100(0.95^3) = 8659.488$. The present value of expenses is

$$
400(0.4) + 50 + (400(0.05) + 10)(0.95 + 0.95^2) = 265.575
$$

The present value of premiums is $400(1 + 0.95 + 0.95^2) = 1141$. The gross future loss is therefore $8659.488 + 265.575 - 1141 = 7784.063$.

29.2. The expected present value of premiums is $495\bar{a}_{50:50} = 495(12.8428) = 6357.19$. The expected present value of benefits is 3884.4. The expected present value of expenses is

$$
495(0.05(12.8428) + 0.3) + (5 + 15)(12.8428) + (15 + 135) = 873.22
$$

The expected loss at issue is $3884.4 + 873.22 - 6357.19 = -1599.57$.

29.3. First we calculate $A_{25:50}^{1}$ and $\bar{a}_{25:50}$.

$$
\begin{array}{l}
1000A_{25:50}^{1} = 1000A_{25} - 1000_{30}E_{25} A_{55} \\
\quad_{30}E_{25} = _{10}E_{25} \cdot 20E_{35} = (0.61198)(0.37041) = 0.22668 \\
1000A_{25:50}^{1} = 1000(0.06147 - (0.22668)(0.23524)) = 8.14497 \\
A_{25:50} = 0.0814497 + 0.22668 = 0.23483 \\
\bar{a}_{25:50} = \frac{1 - A_{25:50}}{d} = \frac{1 - 0.23483}{0.04762} = 16.0686 \\
\end{array}
$$

By the equivalence principle,

$$
\begin{array}{l}
G\bar{a}_{25:50} = 1000A_{25:50}^{1} + 0.45G + 5 + 0.1G\bar{a}_{25:50} + 5\bar{a}_{25:50} \\
16.0686G = G \underbrace{(0.45 + 0.1(16.0686))}_{2.05686} + \underbrace{8.14497 + 5 + 5(16.0686)}_{93.4880} \\
G(16.0686 - 2.05686) = 93.4880 \\
G = \frac{93.4880}{16.0686 - 2.05686} = 6.6721 \\
\end{array}
$$

29.4. By the equivalence principle

$$
\begin{array}{l}
G\bar{a}_{x} = 1000A_{x} + (0.4G + 10 - k) + (0.1G + k)\bar{a}_{x} \\
14\bar{a}_{x} = 207 + 17 + (1.4 + k)(\bar{a}_{x} - 1) \\
\end{array}
$$

However,

$$
\begin{array}{l}
\bar{a}_{x} = \frac{1 - A_{x}}{d} = \frac{1 - 0.207}{0.04} = 19.825 \\
\bar{a}_{x} - 1 = 18.825 \\
\end{array}
$$

Therefore

$$
\begin{array}{l}
14(19.825) = 224 + 1.4(18.825) + 18.825k \\
k = \frac{27.195}{18.825} = 1.444622 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 624 -->

29. PREMIUMS: GROSS PREMIUMS

29.5. The equation for $G$ is

$$
G \bar{a}_{x: \overline{501}} = 1000 A_{x} + 0.09 G + 0.03 G \bar{a}_{x: \overline{501}} + k + 2 a_{x}
$$

Note that renewal per-policy expenses are multiplied by $a_{x}$, not $a_{x:\overline{19}}$, since they apply even after the premium payment period. Calculate $a_{x}$:

$$
a_{x} = \frac{1 - 0.202}{0.06} - 1 = 12.3
$$

Calculate $k$.

$$
\begin{array}{l}
21(11.6) = 202 + 0.09(21) + 0.03(21)(11.6) + k + 2(12.3) \\
k = 243.6 - 235.798 = \boxed{7.802} \quad \text{(C)}
\end{array}
$$

29.6. Note that the expense of 2 in other years applies even after the premium payment period. By the equivalence principle,

$$
\begin{array}{l}
G \bar{a}_{x: \overline{501}} = 1000 A_{x} + (0.5 G + 15) + 100 k G a_{x: \overline{501}} + 2 a_{x} \\
A_{x} = 1 - d \bar{a}_{x} = 1 - 0.05(15) = 0.25 \\
28(12) = 250 + 29 + 100 k(28)(11) + 2(14) \\
29 = 308(100 k) \\
k = \boxed{9.4156\%}
\end{array}
$$

29.7. Since the insurance is special, the benefits are not level and $\bar{a}_{x}$ cannot be derived directly from $A_{x}$ even if you knew the interest rate. Let NSP be the net single premium. By the equivalence principle:

$$
\begin{array}{l}
G \bar{a}_{x} = \mathrm{NSP} + (0.8 G + 25) + (0.1 G + 25) a_{x} \\
85(a_{x} + 1) = 450 + 93 + 33.5 a_{x} \\
a_{x}(85 - 33.5) = 450 + 93 - 85 = 458 \\
a_{x} = \frac{458}{51.5} = \boxed{8.8932} \quad \text{(B)}
\end{array}
$$

29.8. The equation for the gross premium $G$ is

$$
\begin{array}{l}
G \bar{a}_{30: \overline{51}} = 1000_{10|20} A_{30} + 20 + 0.3 G + 10 a_{30: \overline{91}} + 0.15 G a_{30: \overline{41}} \\
= 1000_{10|20} A_{30} + 20 + 10 a_{30: \overline{91}} + G(0.3 + 0.15 a_{30: \overline{41}}) \\
G(\bar{a}_{30: \overline{51}} - 0.3 - 0.15 a_{30: \overline{41}}) = 1000_{10|20} A_{30} + 20 + 10 a_{30: \overline{91}}
\end{array}
$$

The numerator matches choices (D) and (E). To get the denominator,

$$
\begin{array}{l}
\bar{a}_{30: \overline{51}} - 0.3 - 0.15 a_{30: \overline{41}} = \bar{a}_{30: \overline{51}} - 0.3 - 0.15 (\bar{a}_{30: \overline{51}} - 1) \\
= 0.85 \bar{a}_{30: \overline{51}} - 0.15
\end{array}
$$

which is the denominator of (E), which is therefore the correct answer.

29.9. The numerator of the formula for computing the gross premium has all non-percent-of-premium expenses: benefits of $1000 \bar{A}_{40: \overline{501}}$ and per-policy expenses of $10 + 5 a_{40: \overline{19}}$ since those expenses are payable in all years including years in which premiums are not paid. So the correct answer choice is either (C) or (D). The denominator has the net premiums after percent of premium expenses. Those are $9\%$ every year plus another $20\%$ in the first year, so the denominator should be $(1 - 0.09) \bar{a}_{40: \overline{101}} - 0.2$. The answer is (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 625 -->

EXERCISE SOLUTIONS FOR LESSON 29
603

29.10. The expected present value of benefits and expenses not a percentage of premium is

$$
\begin{array}{l}
1000(A_{40: \overline{50}} - 20E_{40}) + 5 + 5\bar{a}_{40: \overline{50}} \\
= 1000(0.38126 - 0.36663) + 10 + 5(12.9935) = 84.5975
\end{array}
$$

The expected present value of a payment of 1 per year for 10 years minus 29% in the first year and 9% in the other 9 years is

$$
\begin{array}{l}
0.91\bar{a}_{40: \overline{10}} - 0.20 \\
= 0.91(8.0863) - 0.20 = 7.158533
\end{array}
$$

The quotient is $84.5975 / 7.158533 = \boxed{11.8177}$.

29.11. Since the policy's face amount is 100,000, per-1000 expenses are multiplied by 100. The net single premium for the insurance is

$$
100,000A_x = 100,000(1 - d\bar{a}_x) = 100,000\left(1 - \left(\frac{0.04}{1.04}\right)(10.8)\right) = 58,462
$$

The equation for $G$, the gross premium, is

$$
G(10.8) = 58,462 + 0.5G + 0.04G(9.8) + (200 + 150) + (50 + 25)(9.8)
$$

$$
G(9.908) = 59,547
$$

$$
G = \boxed{6010} \quad (\mathbf{C})
$$

29.12. The EPV of the insurance is

$$
A = 10,000 \sum_{k=0}^{\infty} 0.99^k(0.01) \frac{1.03^k}{1.04^{k+1}} = \frac{100}{1.04} \left(\frac{1}{1 - (0.99)(1.03)/1.04}\right) = 4926.108
$$

The EPV of a 20-year annuity-due is

$$
\bar{a}_{x: \overline{20}} = \sum_{k=0}^{19} \left(\frac{0.99}{1.04}\right)^k = \frac{1 - (0.99/1.04)^{20}}{1 - 0.99/1.04} = 13.03573
$$

The EPV of a whole life annuity-due is

$$
\bar{a}_x = \frac{1}{1 - 0.99/1.04} = 20.8
$$

Putting everything together,

$$
G\bar{a}_{x: \overline{20}} = 4926.108 + G(0.5 + 0.05\bar{a}_{x: \overline{20}}) + 78 + 2\bar{a}_x
$$

$$
G(0.95(13.03573) - 0.5) = 4926.108 + 78 + 2(20.8) = 5045.708
$$

$$
G = \frac{5045.708}{11.88395} = \boxed{424.58}
$$

29.13. Let $P$ be the gross premium.

$$
\begin{array}{l}
20|\bar{a}_{45} = 17.42 - 13.55 = 3.87 \\
P(13.55)(0.94) = 3.87(1000) + 10(13.55) + 20(3.87) = 4082.9 \\
P = \frac{4082.9}{(13.55)(0.94)} = \boxed{320.55}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 626 -->

29. PREMIUMS: GROSS PREMIUMS

29.14. The benefits are $1000A_{50}$ and the expenses are:

(i) 1 per year, or $\bar{a}_{50}$.
(ii) 15
(iii) $50A_{50}$

The level gross premium is therefore $(1050A_{50} + \bar{a}_{50} + 15) / \bar{a}_{50}$. Since mortality is uniform, we would like to express everything in terms of $A_{50}$, which is easier to calculate than $\bar{a}_{50}$. Using $\bar{a}_{50} = 1 - A_{50} / d$, we get (G is the gross premium)

$$
G = \frac{1050A_{50} + \bar{a}_{50} + 15}{\bar{a}_{50}} = 1 + \frac{(1050A_{50} + 15)d}{1 - A_{50}}
$$

Let's calculate this.

$$
A_{50} = \frac{a_{50}}{50} = \frac{1 - (1/1.05)^{50}}{2.5} = 0.365119
$$

$$
G = 1 + \frac{(1050(0.365119) + 15)(1/21)}{1 - 0.365119} = \boxed{30,880} \quad \text{(E)}
$$

29.15.

$$
G = \frac{25,000(0.4058) + (25)(1.5) + 12 + (25(0.5) + 3)(12.522)}{12.522(0.95) - 0.2} = \frac{10,388.59}{11.6959} = \boxed{888.23} \quad \text{(B)}
$$

29.16. The expected present value of the insurance is

$$
\frac{(3000)(0.1)}{1.04} + \frac{(2000)(0.9)(0.2)}{1.04^2} + \frac{1000(0.9)(0.8)}{1.04^2} = 1286.982
$$

The gross premium $G$ is determined from

$$
G = 1286.982 + 15 + \frac{2(0.9)}{1.04} + 0.05G
$$

$$
G = \frac{1303.713}{0.95} = \boxed{1372.33} \quad \text{(E)}
$$

29.17. Since all expenses are level, we just have to add them to the annual net premium. We add $25 + 100(2.5) = 275$ per policy to get $836 + 275 = 1111$. If $G$ is the gross premium, we need $G = 1111 + 0.1G$ for the percent of premium expenses, so $G = 1111 / 0.9 = \boxed{1234.44}$. (D)

29.18. Equating the gross premium to the sum of the benefits and expenses:

$$
(4669.95)(11.35) = \overbrace{51,481.97}^{\text{(ii)}} + \overbrace{0.08(4669.95) + 0.02(4669.95)(11.35)}^{(\text{vii})} + \overbrace{K + 5a_x}^{(\text{vii})}
$$

We need $a_{x}$.

$$
\bar{a}_{x} = \frac{1 - A_{x}}{d} = \frac{1 - 0.5148197}{0.02913} = 16.65569
$$

$$
a_{x} = 16.65569 - 1 = 15.65569
$$

Let's solve for $K$.

$$
\overbrace{4669.95(0.98)(11.35) - 0.08)}^{51,570.26} - 51,481.97 = K + \overbrace{5(15.65569)}^{78.28}
$$

$$
K = 51,570.26 - 51,481.97 - 78.28 = \boxed{10.01} \quad \text{(A)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 627 -->

QUIZ SOLUTIONS FOR LESSON 29
605

29.19. The discounted cost of death benefits and per-policy expenses is

$$
\frac{1000}{1.05^3} + 8 + \frac{2}{1.05} + \frac{2}{1.05^2} = 875.5564
$$

The discounted gain from premiums, after removing per-premium expenses, is

$$
41.20 \left(0.8 + \frac{0.94}{1.05} + \frac{0.94}{1.05^2}\right) = 104.9712
$$

The loss at issue is $875.5564 - 104.9712 = 770.59$. (A)

29.20. The equivalence principle says:

$$
G(0.95\bar{a}_{30} - 0.15) = \mathrm{NSP} + 5\bar{a}_{30}
$$

It follows that $G = \frac{600 + 5(15)}{0.95(15) - 0.15} = 47.8723$.

(iii), (iv), and (v) were necessary for part (b) of this question, which is not on the current FAM syllabus.

29.21.

$$
\bar{a}_{50} = \frac{1 - A_{50}}{d} = \frac{1 - 0.3950}{0.05 / 1.05} = 12.705
$$

$$
\bar{a}_{50}^{(4)} = 12.705 - \frac{3}{8} - \frac{15}{192} (0.007 + \ln 1.05) = 12.32564
$$

The equivalence principle calculates the gross premium $G$ as follows:

$$
G\bar{a}_{50}^{(4)} = 10,000A_{50} + G(0.05\bar{a}_{50}^{(4)} + 0.6) + 5\bar{a}_{50}^{(4)} + 15 + 5\bar{a}_{50} + 20
$$

Therefore,

$$
G = \frac{3950 + 5(12.32564) + 5(12.705) + 35}{0.95(12.32564) - 0.6} = 369.97
$$

## Quiz Solutions

29-1. First of all, calculate $\bar{a}_{x:\overline{\mathrm{SIII}}}$.

$$
\bar{a}_{x:\overline{\mathrm{SIII}}} = \frac{1 - 0.2}{0.1 / 1.1} = 8.8
$$

The EPV of per-1000 expenses is $150\bar{a}_{x:\overline{\mathrm{SIII}}} + 350 = 1670$. The EPV of per-premium expenses is $G(0.1\bar{a}_{x:\overline{\mathrm{SIII}}} + 0.3) = 1.18G$. Settlement expenses are $100,000(0.001) = 100$. By the equivalence principle,

$$
G\bar{a}_{x:\overline{\mathrm{SIII}}} = 100,100A_{x:\overline{\mathrm{SIII}}} + 1670 + 1.18G
$$

$$
(8.8 - 1.18) = 7007 + 1670 = 8677
$$

$$
G = \frac{8677}{7.62} = 1138.71
$$

![img-1.jpeg](_assets/Lesson 29 - Premiums - Gross Premiums/p627-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 628 -->

^{}[]
