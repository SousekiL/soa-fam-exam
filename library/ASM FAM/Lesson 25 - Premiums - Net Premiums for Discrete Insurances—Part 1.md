<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 25 Premiums: Net Premiums for Discrete Insurances—Part 1 -->



<!-- page 543 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 25

## Premiums: Net Premiums for Discrete Insurances—Part 1

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 6.1–6.4.1

In return for potential future benefits from an insurance company, the purchaser of a policy pays the company premiums. In the following few lessons, we will discuss how premiums can be calculated.

Premiums may be paid in a lump sum upon purchase of the policy. Such a premium is called a single premium. We’ve already used the term “net single premium” in the sense of the expected present value of a policy. But usually premiums are paid on a regular basis—annually, semi-annually, quarterly, monthly. In the case of an annuity, it wouldn’t make much sense for money to be going in both directions at the same time, so an immediate annuity would usually be purchased with a single premium. A deferred annuity is often paid for with regular premiums over the deferral period.

How can the premium be determined? We will discuss one principle in the next few lessons. But before we define a principle, let’s discuss future loss.

## 25.1 Future loss

The premium principles we will discuss in this lesson will be based on future loss. Future loss is the present value of the benefits, and possibly expenses, paid under the contract minus the present value of the premiums collected. The premium that is collected from the policyholder is called the gross premium. Future loss is a random variable that depends on the time of death,¹ or $T_x$. For a whole life insurance contract with premiums payable regularly, the higher $T_x$ is, the lower the present value of the death benefit and the higher the present value of the premiums collected, so higher $T_x$ leads to lower future loss.

The present value of future benefits minus the present value of future premiums, ignoring expenses, is called the net future loss. Often we will leave out the word “net”.

We will use the letter “L” for future loss. This letter is not part of International Actuarial Notation, so there is no standard subscribing convention. Typically there is a 0 subscript to indicate that this is the future loss at time 0, the time of issue of the policy, but the 0 may either precede or succeed the symbol: $L_0$ or $_0L$. The exam may use either symbol, or not use a subscript at all, but will define the symbol when it uses it.

**EXAMPLE 25A** A whole life contract provides for a benefit of 1000 at the moment of death. The policyholder pays a premium of 20 at the beginning of each year for the contract.

The assumed interest rate is 0.05.

The policyholder dies at the end of 25.8 years.

Calculate the future loss at issue

**SOLUTION**: The present value of benefits is $1000 \times 25.8 = 1000 / 1.05^{25.8} = 284.00$. 26 premiums are paid, so the present value of the premiums is 20 times a 26-year certain annuity-due, or

$$
20 \bar{a}_{\text{261}} = \frac{20(1 - (1/1.05)^{26})}{0.05/1.05} = 20(15.09394) = 301.88
$$

Then the future loss at issue is $L = 284.00 - 301.88 = -17.88$. Note that we did not need a mortality assumption to calculate the future loss.

¹If expenses are included, we assume that they are fixed and their annual amount is known in advance.



<!-- page 544 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

![img-0.jpeg](_assets/Lesson 25 - Premiums - Net Premiums for Discrete Insurances—Part 1/p544-i0-img-0.jpeg)

Quiz 25-1 For a whole life insurance on (40) paying 1000 at the moment of death,

i) Mortality is uniformly distributed with $\omega = 100$.
ii) $\delta = 0.04$.
iii) The annual premium, payable continuously, is 30.
iv) The insured person dies at exact age 60.

Calculate the net future loss.

## 25.2 Net premium

The method we will use most of the time for calculating premium is the equivalence principle. Under the equivalence principle, the expected present value of the premiums is set equal to the expected present value of the insurance company's payments. In other words, the expected value of the future loss at issue is set equal to 0.

Let's ignore expenses and only calculate the amount of premium needed to fund the benefit—the death benefit or the annuity payments. When we set the expected value of future premiums equal to the expected value of future benefits, the premium that results is called the net premium. "Net single premium" is an example of this terminology. The textbook used for this course before 2012 used the term "benefit premium" for what we are calling the net premium, and you'll see that term used on older exams.

This lesson will deal with policies having premiums that are payable annually at the beginning of each year. In most of our examples, the insurance will be payable at the end of the year. A fully discrete insurance is one for which any premiums are payable at the beginning of each year of the premium payment period and benefits are paid at the end of the year of death. The word "fully" in "fully discrete" implies that premiums are payable annually. Whenever you see "fully discrete" in a question, it means that the policy is not paid for with a single premium. A semicontinuous insurance is one for which premiums are payable at the beginning of each year of the premium payment period and benefits are paid at the moment of death. A fully discrete annuity has premiums payable at the beginning of each year of the premium payment period and the benefit is either an annuity-due or an annuity-immediate. It would be unusual for money to go from the policyholder to the insurer and from the insurer to the policyholder at the same time, so for annuities the premium payment period will not intersect the annuity payment period. For example, for a 10-year deferred annuity, premiums would ordinarily be payable for 10 years only.

We will use $P$ for the net premium of a policy. Let $A$ be the expected present value of the benefits, and let $a$ be the expected present value of an annuity of 1 per year payable for the premium-payment period of the policy. The equivalence principle then requires

$$
Pa = A
$$

and this implies

$$
P = \frac{A}{a}
$$

For example, consider a fully discrete 20-payment whole life policy of 1000 on (45). By "20-payment", we mean that at most 20 premiums will be paid. If the person lives past 64, 20 premiums will be paid; otherwise premiums will be paid at the beginning of each year if the insured is alive at that time. The equivalence principle requires

$$
P \bar{a}_{45;201} = 1000 A_{45}
$$

so the net premium for this policy is

$$
P = \frac{1000 A_{45}}{\bar{a}_{45;201}}
$$

Let's go through formulas for fully discrete versions of the standard insurances, the ones paying 1 at the end of the year of death. For whole life, the net premium is

$$
P = \frac{A_{x}}{\bar{a}_{x}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 545 -->

25.2. NET PREMIUM

For $n$-year term insurance, the net premium is

$$
P = \frac {A _ {x : \text {i n}} ^ {1}}{\bar {a} _ {x : \text {i n}}}
$$

and for $n$-year deferred insurance, if premiums are payable only during the deferral period, the net premium is

$$
P = \frac {n ! A _ {x}}{\bar {a} _ {x : \text {i n}}}
$$

and if premiums are payable for life, the net premium is

$$
P = \frac {n ! A _ {x}}{\bar {a} _ {x}}
$$

For an $n$-year deferred annuity-due with premiums payable for $n$ years, the premium is the EPV of the annuity benefit divided by the EPV of an $n$-year temporary life annuity-due of 1 per year:

$$
P = \frac {n ! \bar {a} _ {x}}{\bar {a} _ {x : \text {i n}}}
$$

Now let's discuss exam-type questions.

For a fully discrete insurance, it is convenient to calculate premiums from a life table. In real life, a spreadsheet is helpful for this calculation. On an exam, they may give you a small mortality table and ask you to calculate the premium directly.

In the next example the word "special" is used. "Special" means that either the premiums are not level or the benefits are not constant.

**EXAMPLE 25B** A special annual 3-year endowment insurance on $(x)$ pays a death benefit of $1000t$ at the end of the year if death occurs in year $t$, $t = 1,2,3$, and pays 1500 if the insured survives 3 years. You are given

i) Premiums are payable at the beginning of the first 2 years only. The premium in the second year is half the premium of the first year.

ii)

|  k | q_{x+k}  |
| --- | --- |
|  0 | 0.10  |
|  1 | 0.15  |
|  2 | 0.25  |

iii) $d = 0.05$

Calculate the premium payable in the first year using the equivalence principle.

**SOLUTION**: Let $P$ be the first year premium. The expected present value of the premiums is

$$
P (1 + 0.5 v p _ {x}) = P (1 + (0.5) (0.95) (1 - 0.10)) = 1.4275 P
$$

We use the fact that $v = 1 - d$. The expected present value of the benefits is

$$
1000 v q _ {x} + 2000 v ^ {2} _ {1!} q _ {x} + 3000 v ^ {3} _ {2!} q _ {x} + 1500 v ^ {3} _ {3!} p _ {x}
$$

We must calculate these mortality probabilities.

$$
\begin{array}{l}
{ } _ { 1 ! } q _ { x } = p _ { x } q _ { x + 1 } = ( 0 . 9 ) ( 0 . 1 5 ) = 0 . 1 3 5 \\
{ } _ { 2 ! } q _ { x } = { } _ { 2 } p _ { x } q _ { x + 2 } = ( 0 . 9 ) ( 0 . 8 5 ) ( 0 . 2 5 ) = 0 . 1 9 1 2 5 \\
{ } _ { 3 } p _ { x } = ( 0 . 9 ) ( 0 . 8 5 ) ( 0 . 7 5 ) = 0 . 5 7 3 7 5 \\
\end{array}
$$

The expected present value of the death benefits is therefore

$$
\begin{array}{l}
1000 (0.95) (0.10) + 2000 (0.95 ^ {2}) (0.135) + 3000 (0.95 ^ {3}) (0.19125) + 1500 (0.95 ^ {3}) (0.57375) \\
= 95.0000 + 243.6750 + 491.9189 + 737.8784 = 1568.4723 \\
\end{array}
$$

The premium is therefore $1568.4723 / 1.4275 = \boxed{1098.75}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 546 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

? Quiz 25-2 A special 3-year term insurance on $(x)$ pays a death benefit of 1000 if death occurs in the first two years and 5000 if death occurs in the third year. The benefit is paid at the end of the year of death. Level premiums are payable at the beginning of each year.

The ultimate mortality table has $q_{x} = 0.1$, $q_{x+1} = 0.2$, and $q_{x+2} = 0.3$. The selection period is two years, with $q_{\{x\} + k} = 0.9^{2 - k} q_{x + k}$, $k = 0, 1$.

Calculate the net premium at $5\%$ effective annual interest.

An exam question for a long-duration contract may use the Standard Ultimate Life Table.

EXAMPLE 25C A deferred life annuity on (45) pays benefits of 120 at the beginning of each year with the first payment at age 65. Premiums for this annuity are paid at the beginning of each year for 20 years.

You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate the annual net premium.

SOLUTION: The expected present value of the deferred annuity is

$$
120(\bar{a}_{45} - \bar{a}_{45.2\overline{11}}) = 120(17.8162 - 12.9391) = 585.252
$$

Let $P$ be the premium. The expected present value of the premiums is

$$
P\bar{a}_{45.2\overline{11}} = 12.9391P
$$

The premium is therefore $P = 525.252 / 12.9391 = 45.2313$.

# Exercises

## Future loss

25.1. For a whole life insurance policy on $(x)$:

i) A benefit of 100,000 is payable at the moment of death.
ii) Premium of 3000 is payable annually at the beginning of each year for 20 years.
iii) $i = 0.04$

Calculate the net future loss if $T_{x} = 34$.

25.2. A 20-year endowment insurance pays $b_{t}$ at the end of the year of death if death occurs at time $t$, where

$$
b_{t} = \begin{cases}
2000 &amp; t \leq 10 \\
1000 &amp; 10 < t \leq 20
\end{cases}
$$

The benefit upon survival for 20 years is 1000. You are given:

i) A premium of 40 per year is payable quarterly.
ii) $i = 0.06$

Calculate the net future loss if the insured dies at time 14.5, right before the quarterly premium is paid.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 547 -->

EXERCISES FOR LESSON 25
525

25.3. For a 10-year deferred annual annuity-due of 1 per year:
i) Premiums of 0.6 per year are payable at the beginning of each year for 10 years.
ii) $i = 0.05$
Calculate the net future loss if the annuitant dies at time 25.1.

25.4. [3-S01:2] On January 1, 2002, Pat, age 40, purchases a 5-payment, 10-year term insurance of 100,000:
i) Death benefits are payable at the moment of death.
ii) Gross premiums of 4000 are payable annually at the beginning of each year for 5 years.
iii) $i = 0.05$
iv) $L$ is the loss random variable at time of issue.
Calculate the value of $L$ if Pat dies on June 30, 2004.

(A) 77,100
(B) 80,700
(C) 82,700
(D) 85,900
(E) 88,000

## Net premium

25.5. [3-F01:12] A fund is established by collecting an amount $P$ from each of 100 independent lives age 70. The fund will pay the following benefits:
- 10, payable at the end of the year of death, for those who die before age 72, or
- $P$, payable at age 72, to those who survive.

You are given:
i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.08$
Calculate $P$, using the equivalence principle.

25.6. For a 30-year fully discrete term life insurance with face amount 1000 on (35), you are given:
i) Premiums are calculated using the equivalence principle.
ii) Premiums are payable for 15 years.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$
Calculate the annual net premium.

25.7. For a special fully discrete 3-year term insurance with benefit $b_{k}$ in year $k$ payable at the end of the year of death, you are given:

i)
|  k | q_{x+k-1} | b_{k}  |
| --- | --- | --- |
|  1 | 0.05 | 1000  |
|  2 | 0.10 | 2000  |
|  3 | 0.15 | 3000  |

ii) $i = 0.07$
iii) Premiums are calculated using the equivalence principle.
Calculate the annual net premium for this term insurance.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 548 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

25.8. [CAS4-F82:19] Experience on certain $20,000 luxury sports cars shows probabilities, $q_x$, of theft within a one year period to be as follows:

|  Age x | $q_x$  |
| --- | --- |
|  0 | 0.15  |
|  1 | 0.10  |
|  2 | 0.08  |
|  3 | 0.03  |

The car neither appreciates nor depreciates in value and, once stolen, is never recovered.

A 3 year non-cancelable (except for theft of the vehicle) theft policy that provides for the payment of an annual net level premium $P$ is issued on one of these cars when purchased new.

If the claim is payable at the end of the year of theft and interest is earned at an effective annual rate of $10\%$, what is $P$?

(A) Less than $2,050
(B) At least $2,050, but less than $2,150
(C) At least $2,150, but less than $2,250
(D) At least $2,250, but less than $2,350
(E) At least $2,350

25.9. [1999 C3 Sample:9] You are given:

i) Jim buys a new car for 20,000. He intends to keep the car for 3 years.
ii) A device called Car-Tracker can be attached to Jim's car. Car-Tracker will help police locate the car if stolen.
iii) The probability that the car will be stolen without Car-Tracker is 0.2 in each year. ($q_k = 0.2, k = 0, 1, 2$)
iv) The probability that the car will be stolen with Car-Tracker is 0.1 in each year. ($q_k^{\mathrm{CT}} = 0.1, k = 0, 1, 2$)
v) Theft is the only decrement.
vi) Insurance against theft is purchased with a single premium determined by the equivalence principle.
vii) If the car is stolen in year $j$, the insurance company will pay $25,000 - 5000j$ at the end of the year, for $j = 1,2,3$. After the third year, no benefit is paid.
viii) $i = 0.06$

Using the equivalence principle, calculate the greatest premium reduction that the insurance company can give if Jim buys Car-Tracker.

(A) 3000

(B) 3200

(C) 3400

(D) 4000

(E) 4100

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 549 -->

EXERCISES FOR LESSON 25
527

25.10. [CAS3-S04:13] An insurer offers a three-year warranty for a certain piece of equipment.

- A premium payment for the warranty is made at the start of each year.
- All premium payments are the same.
- Once the machine breaks, a benefit payment is made at the end of that year and the policy is canceled (no further payments, neither premium nor benefit, are made).

|  Age(x) | Probability of breakdown (q_{x}) | Year-end benefit payment  |
| --- | --- | --- |
|  0 | 10% | 100  |
|  1 | 20% | 100  |
|  2 | 20% | 50  |

- $i = 12\%$

Calculate the annual net premium.

(A) Less than 5.00
(B) At least 5.00, but less than 7.50
(C) At least 7.50, but less than 10.00
(D) At least 10.00, but less than 12.50
(E) At least 12.50

25.11. [SOA3-F04:39] For a special fully discrete 3-year term insurance on $(x)$:

i) The death benefit payable at the end of year $k + 1$ is

$$
b_{k+1} = \begin{cases} 0 &amp; \text{for } k = 0 \\ 1,000(11 - k) &amp; \text{for } k = 1, 2 \end{cases}
$$

ii) $\frac{k}{0} = \frac{q_{x+k}}{0.200}$

1 0.100
2 0.097

iii) $i = 0.06$

Calculate the level annual net premium for this insurance.

(A) 518
(B) 549
(C) 638
(D) 732
(E) 799

25.12. [SOA3-F03:8] For a special fully discrete whole life insurance of 1000 on (40):

i) The level net premium for each of the first 20 years is $\pi$.
ii) The net premium payable thereafter at age $x$ is $1000vq_x$, $x = 60, 61, 62, \ldots$.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$

Calculate $\pi$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 550 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

25.13. [SOA3-F03:37] Two actuaries use the same mortality table to price a fully discrete 2-year endowment insurance of 1000 on $(x)$.

i) Kevin calculates non-level net premiums of 608 for the first year and 350 for the second year.
ii) Kira calculates level annual net premiums of $\pi$.
iii) $d = 0.05$

Calculate $\pi$.

(A) 482

(B) 489

(C) 497

(D) 508

(E) 517

25.14. For a fully discrete 10-year deferred whole life insurance of 1 on (25), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Premiums are payable for the entire lifetime of (25).

Calculate the annual premium for which the expected value of the net future loss is $-0.02$.

Use the following information for questions 25.15 through 25.17:

For a deferred temporary life annuity on (57), you are given:

i) $\mu = 0.04$
ii) $\delta = 0.06$
iii) The premiums are payable continuously for the first two years at the rate of $P$.
iv) Annuity benefits are paid at the beginning of the year.
v) The following annuity payment schedule:

|  Year | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 and later  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Annuity benefit | 0 | 0 | 0 | 10 | 8 | 6 | 4 | 2 | 0  |

25.15. [150-81-94:43] Calculate the expected present value at issue of premiums in terms of $P$.

(A) $1.513P$

(B) $1.613P$

(C) $1.713P$

(D) $1.813P$

(E) $1.913P$

25.16. [150-81-94:45] Using the equivalence principle, calculate $P$.

(A) 9.9

(B) 10.2

(C) 10.5

(D) 10.8

(E) 11.1

25.17. [150-81-94:46] Calculate the standard deviation of the present value at issue of the premium payments in terms of $P$.

(A) $0.3P$

(B) $0.4P$

(C) $0.5P$

(D) $0.6P$

(E) $0.7P$

25.18. [3-S01:40] For a special fully discrete 35-payment whole life insurance on (30):

i) The death benefit is 1 for the first 20 years and is 5 thereafter.
ii) The initial net premium paid during each of the first 20 years is one fifth of the net premium paid during each of the 15 subsequent years.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$
v) $\tilde{a}_{30:351} = 17.0537$

Calculate the initial annual net premium.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 551 -->

EXERCISES FOR LESSON 25
529

Use the following information for questions 25.19 through 25.22:

For a special 2-payment 3-year insurance on (x) and (y), you are given:

i)  $q_{x + k} = 0.02(k + 1)\qquad k = 0,1,2$
ii)  $q_{y + k} = 1.5q_{x + k}$
iii) The following death benefits, payable at the end of the year of death:

|  k | If x dies: bk+1 | If y dies: bk+1  |
| --- | --- | --- |
|  0 | 150,000 | 200,000  |
|  1 | 175,000 | 200,000  |
|  2 | 200,000 | 200,000  |

iv) The insurance coverage on the other life continues after the first death.
v) A premium is payable at the start of the second year if (y) is alive; it is equal to one-half the premium paid at issue.
vi) Premiums are determined using the equivalence principle.
vii)  $i = 0.06$
viii) Z is the present-value random variable at issue for the 3-year increasing term insurance on (x).

25.19. [150-83-96:26] Calculate  $\mathbf{E}[Z]$ , the expected present value at issue of  $(x)$ 's benefits.

(A) 16,045

(B) 18,225

(C) 18,415

(D) 19,319

(E) 19,519

25.20. [150-83-96:27] Calculate the expected present value at issue of  $(y)$ 's benefits.

(A) 20,230

(B) 21,444

(C) 25,454

(D) 29,800

(E) 31,588

25.21. [150-83-96:28] Calculate the premium payment required at issue.

(A) 31,453

(B) 32,973

(C) 33,079

(D) 34,951

(E) 35,064

25.22. [150-83-96:29] Calculate  $\operatorname{Var}(Z)$ .

(A)  $2.60 \times 10^{9}$

(B)  $2.69 \times 10^{9}$

(C)  $2.86 \times 10^{9}$

(D)  $3.05 \times 10^{9}$

(E)  $3.21 \times 10^{9}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 552 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

25.23. [CAS4A-S96:22] (2 points) Smith, age 40, purchases a continuous 5-year deferred whole life annuity that will pay Jones, currently age 30, $1,000 per year as long as Jones is alive. Jones's mortality is given by μ = 0.04 and Smith's is given by the life table below:

|  Age | l_{x}  |
| --- | --- |
|  39 | 40,000  |
|  40 | 39,000  |
|  41 | 38,000  |
|  42 | 37,000  |
|  43 | 36,000  |
|  44 | 35,000  |
|  45 | 34,000  |

Smith will make 3 equal payments, each at the end of the year, if he is alive at that time, such that the expected present values of the benefits and premiums are equal.

Assume i = 0.06.

Calculate the annual premium that Smith pays.

(A) Less than $2,400
(B) At least $2,400, but less than $2,700
(C) At least $2,700, but less than $3,000
(D) At least $3,000, but less than $3,300
(E) At least $3,300

25.24. [3-F01:24] For a special 2-payment whole life insurance on (80):

i) Premiums of π are paid at the beginning of years 1 and 3.
ii) The death benefit is paid at the end of the year of death.
iii) There is a partial refund of premium feature:
If (80) dies in either year 1 or year 3, the death benefit is 1000 + π/2.
Otherwise, the death benefit is 1000.
iv) Mortality follows the Standard Ultimate Life Table.
v) i = 0.05

Calculate π, using the equivalence principle.

25.25. [Based on 4-S86:14] A deferred annuity is issued to (55) for an annual income of 10,000 commencing at age 65. Annual net premiums are to be paid during the deferred period. The death benefit during the premium paying period is the return of the annual net premiums without interest.

You are given:

|  t | t_{1}a_{55} | t_{1}(1A)_{55}  |
| --- | --- | --- |
|  0 | 12.00 | 8.25  |
|  1 | 11.00 | 7.75  |
|  10 | 5.25 | 4.00  |
|  11 | 4.75 | 3.75  |

The death benefit is payable at the end of the year of death.

Calculate the annual net premium.

(A) 9,500
(B) 10,000
(C) 10,500
(D) 11,000
(E) 11,500

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 553 -->

EXERCISES FOR LESSON 25
531

25.26. [150-S98:20] For a special fully discrete 5-year term insurance on (20), you are given:

i) The death benefit is 2000 during the first 3 years and 1000 thereafter. In addition, in the event of death, all premiums are refunded without interest.
ii) Mortality is uniformly distributed with $\omega = 100$.
iii) $i = 0$
iv) Net premiums are payable according to the following schedule:

|  Policy year | Net Premiums  |
| --- | --- |
|  1 | P  |
|  2 | 2P  |
|  3 | 3P  |
|  4 and later | 0  |

Calculate $P$.

(A) 16.95
(B) 17.39
(C) 17.78
(D) 21.19
(E) 21.74

25.27. [3-S00:31] Company ABC issued a fully discrete three-year term insurance of 1000 on Pat whose stated age at issue was 30. You are given:

i)

|  x | q_{x}  |
| --- | --- |
|  30 | 0.01  |
|  31 | 0.02  |
|  32 | 0.03  |
|  33 | 0.04  |

ii) $i = 0.04$
iii) Premiums are determined using the equivalence principle and are payable at the beginning of each year.

During year 3, Company ABC discovers that Pat was really 31 when the insurance was issued. Using the equivalence principle, Company ABC adjusts the death benefit to the level death benefit it should have been at issue, given the premium charged.

Calculate the adjusted death benefit.

(A) 646
(B) 664
(C) 712
(D) 750
(E) 963

25.28. A special fully discrete 3-year term insurance on $(x)$ has a face amount of 1000. If the insured survives 3 years, the net premiums are refunded without interest.

You are given

i) $q_{x} = 0.02, q_{y} = 0.03$, and $q_{x} = 0.05$.
ii) $i = 0.08$

Calculate the annual net premium.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 554 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

25.29. [3-F01:39] For a special 3-year deferred whole life annuity-due on $(x)$:

i) $i = 0.04$
ii) The first annual payment is 1000.
iii) Payments in the following years increase by $4\%$ per year.
iv) There is no death benefit during the three year deferral period.
v) Level net premiums are payable at the beginning of each of the first three years.
vi) $c_{x} = 11.05$ is the curtate expectation of life for $(x)$.
vii)

|  k | 1 | 2 | 3  |
| --- | --- | --- | --- |
|  kp x | 0.99 | 0.98 | 0.97  |

Calculate the annual net premium.

(A) 2625

(B) 2825

(C) 3025

(D) 3225

(E) 3425

25.30. [M-S05:35] For a special fully discrete 5-year deferred whole life insurance of 100,000 on (40), you are given:

i) The death benefit during the 5-year deferral period is return of net premiums paid without interest.
ii) Annual net premiums are payable only during the deferral period.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$
v) $(IA)_{\frac{1}{40} \cdot 51} = 0.00804$

Calculate the annual net premiums.

25.31. [Sample Question 6.40] For a special fully discrete whole life insurance, you are given:

i) The death benefit is $1000(1.03)^k$ for death in policy year $k$, for $k = 1,2,3,\ldots$
ii) $q_{x} = 0.05$
iii) $i = 0.06$
iv) $\bar{a}_{x + 1} = 7.00$
v) The annual net premium for this insurance at issue age $x$ is 110.

Calculate the annual net premium for this insurance at issue age $x + 1$.

(A) 110

(B) 112

(C) 116

(D) 120

(E) 122

Additional old SOA Exam LTAM questions: F18:11,12,B5(c)-(d), F19:7, F20:B3(e)(ii), S21-1:10, F21-A:11, F21-B:12

Multiple choice sample questions: 6.1, 6.5, 6.7, 6.10, 6.11, 6.14, 6.18, 6.20, 6.21, 6.26, 6.39, 6.40, 6.41, 6.44, 6.46, 6.48, 6.50, 6.51, 6.55

## Solutions

25.1. The present value of the benefit is $100,000 / 1.04^{34} = 26,355.21$. The present value of the 20-year annuity due of premiums is

$$
3000 \left(\frac{1 - (1/1.04^{20})}{0.04 / 1.04}\right) = 3000(14.13394) = 42,401.82
$$

The net future loss is $26,355.21 - 42,401.82 = -16,046.61$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 555 -->

EXERCISE SOLUTIONS FOR LESSON 25
533

25.2. The present value of the benefit is $1000 / 1.06^{15} = 417.27$. The present value of the premiums is

$$
d^{(4)} = 4(1 - 1/1.06^{0.25}) = 0.057847
$$

$$
\bar{a}_{14.5\parallel}^{(4)} = \frac{1 - (1/1.06^{14.5})}{0.057847} = 9.860559
$$

$$
40\bar{a}_{14.5\parallel}^{(4)} = 394.42
$$

The net future loss is $417.27 - 394.42 = 22.85$.

25.3. The present value of the benefits, which are a 10-year deferred certain annuity-due for 16 years (16 payments are made) is

$$
\frac{1/1.05^{10} - 1/1.05^{26}}{0.05/1.05} = 6.98612
$$

The present value of the premiums, which are a 10-year temporary life annuity-due, is

$$
0.6\left(\frac{1 - (1/1.05^{10})}{0.05/1.05}\right) = 0.6(8.10782) = 4.86469
$$

The net future loss is $6.98612 - 4.86469 = 2.12143$.

25.4. $L = \frac{100,000}{1.05^{2.5}} - 4000\left(\frac{1 - (1/1.05)^3}{0.05/1.05}\right)$

$$
= 88,517.01 - 4000(2.85941) = 77,079.37 \quad (\mathbf{A})
$$

25.5. We will need from the Standard Ultimate Life Table $q_{70} = 0.010413$ and $q_{71} = 0.011670$. Then

$$
\begin{array}{l}
_{1\parallel} q_{70} = p_{70} q_{71} = (1 - 0.010413)(0.011670) = 0.011548 \\
_{2p_{70}} = 1 - q_{70} - _{1\parallel} q_{70} = 1 - 0.010413 - 0.011548 = 0.978039 \\
\end{array}
$$

The present value of the payments per life is

$$
\begin{array}{l}
10\left(\frac{q_{70}}{1.08} + \frac{1\parallel q_{70}}{1.08^2}\right) + \frac{P_{2p_{70}}}{1.08^2} \\
= 10\left(\frac{0.010413}{1.08} + \frac{0.011548}{1.08^2}\right) + \frac{P(0.978039)}{1.08^2} \\
= 0.195422 + 0.838510P \\
\end{array}
$$

This is set equal to $P$, resulting in $P = 0.195422 / (1 - 0.838510) = 1.2101$.

25.6. By the equivalence principle, the annual net premium is the quotient of the insurance over the premium annuity, or

$$
_{15}P_{35:\overline{50\parallel}}^{1} = \frac{A_{35:\overline{50\parallel}}^{1}}{\bar{a}_{35:\overline{15\parallel}}}
$$

The expected present value of the insurance is

$$
A_{35:\overline{50\parallel}}^{1} = A_{35} - _{30}E_{35} A_{65}
$$

$_{30}E_{35}$ can be calculated using the Standard Ultimate Life Table as $_{10}E_{35}$ $_{20}E_{45}$.

$$
_{30}E_{35} = (0.61069)(0.35994) = 0.21981
$$

$$
A_{35:\overline{50\parallel}}^{1} = 0.09653 - (0.21981)(0.35477) = 0.01855
$$

The expected present value of the annuity is

$$
\bar{a}_{35:\overline{15\parallel}} = \bar{a}_{35} - _{15}E_{35} \bar{a}_{50}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 556 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

15 $E_{35}$ can be calculated as $_{10}E_{35} \cdot 5E_{45}$.

$$
\begin{array}{l}
_{15}E_{35} = (0.61069)(0.77991) = 0.47628 \\
\bar{a}_{35:\overline{151}} = 18.9728 - (0.47628)(17.0245) = 10.8643 \\
\end{array}
$$

The annual net premium is

$$
1000_{15}P_{35:\overline{301}} = 1000\left(\frac{0.01855}{10.8643}\right) = \boxed{1.7072}.
$$

25.7. The annual net premium is the quotient of the insurance over the premium annuity. Let $A$ be the expected present value of the term insurance.

$$
\begin{array}{l}
A = \sum_{k=1}^{3} b_{k \cdot k-1} p_x q_{x+k-1} v^k \\
= \frac{1000(0.05)}{1.07} + \frac{(2000)(0.95)(0.10)}{1.07^2} + \frac{(3000)(0.95)(0.90)(0.15)}{1.07^3} \\
= 46.728972 + 165.953358 + 314.070608 = 526.752938 \\
\end{array}
$$

The premium annuity of 1 per year is a standard 3-year temporary life annuity.

$$
\begin{array}{l}
\bar{a}_{x:\overline{31}} = \sum_{k=0}^{2} {}_{k}p_{x} v^{k} \\
= 1 + \frac{0.95}{1.07} + \frac{(0.95)(0.90)}{1.07^2} \\
= 1 + 0.88785 + 0.74679 = 2.63464 \\
\end{array}
$$

The annual net premium is $\frac{A}{\bar{a}_{x:\overline{31}}} = \frac{526.752938}{2.63464} = \boxed{199.9335}$.

25.8. The expected present value of the insurance is

$$
\begin{array}{l}
\$20,000 \left(\frac{0.15}{1.1} + \frac{(0.85)(0.1)}{1.1^2} + \frac{(0.85)(0.9)(0.08)}{1.1^3}\right) \\
= \$20,000(0.13636 + 0.07024 + 0.04598) = \$5051.84 \\
\end{array}
$$

The value of an annuity of 1 per year for 3 years is

$$
1 + \frac{0.85}{1.1} + \frac{(0.85)(0.9)}{1.1^2} = 1 + 0.772727 + 0.632231 = 2.404959
$$

$P$ is $\$5051.84 / 2.404959 = \$2100.59$. (B)

25.9. The question assumes that the car can only be stolen once.

The present value of insurance without Car-Tracker is

$$
\frac{0.2(20,000)}{1.06} + \frac{0.16(15,000)}{1.06^2} + \frac{0.128(10,000)}{1.06^3} = 3773.58 + 2135.99 + 1074.71 = 6984.29
$$

The present value of insurance with Car-Tracker is

$$
\frac{0.1(20,000)}{1.06} + \frac{0.09(15,000)}{1.06^2} + \frac{0.081(10,000)}{1.06^3} = 1886.79 + 1201.50 + 680.09 = 3768.38
$$

The difference is $6984.29 - 3768.38 = \$3215.91$. (B)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 557 -->

EXERCISE SOLUTIONS FOR LESSON 25
535

25.10. The expected present value of the premiums is the annual premium times

$$
1 + v p _ {0} + v ^ {2} _ {2} p _ {0} = 1 + \frac {0 . 9}{1 . 1 2} + \frac {(0 . 9) (0 . 8)}{1 . 1 2 ^ {2}} = 2. 3 7 7 6
$$

The expected present value of the benefits is

$$
1 0 0 v q _ {0} + 1 0 0 v ^ {2} _ {1 |} q _ {0} + 5 0 v ^ {3} _ {2 |} q _ {0} = \frac {1 0 0 (0 . 1)}{1 . 1 2} + \frac {1 0 0 (0 . 9) (0 . 2)}{1 . 1 2 ^ {2}} + \frac {5 0 (0 . 9) (0 . 8) (0 . 2)}{1 . 1 2 ^ {3}} = 2 8. 4 0 2 9
$$

The premium is therefore  $28.4029 / 2.3776 = \boxed{11.946}$ . (D)

25.11. The expected present value of the death benefits is

$$
\frac {1 0 , 0 0 0 (0 . 8) (0 . 1)}{1 . 0 6 ^ {2}} + \frac {9 , 0 0 0 (0 . 8) (0 . 9) (0 . 0 9 7)}{1 . 0 6 ^ {3}} = 1 2 3 9. 7 4 8 2
$$

The expected present value of the premiums is the level annual premium times

$$
1 + \frac {0 . 8}{1 . 0 6} + \frac {0 . 7 2}{1 . 0 6 ^ {2}} = 2. 3 9 5 5
$$

So the level annual premium is  $1239.7482 / 2.3955 = \boxed{517.53}$ . (A).

25.12. The equivalence principle says that the expected present value of premiums must equal the expected present value of benefits. Splitting up each side of the equality into "before age 60" and "after age 60", we have

EPV (premiums before 60) + EPV (premiums after 60) = EPV (benefits before 60) + EPV (benefits after 60)

However, note that the EPV of premiums after 60 equals the EPV of benefits after 60, on a year-by-year basis no less! So we can cancel them from both sides, and get

EPV (premiums before 60) = EPV (benefits before 60)

$$
\pi \bar {a} _ {4 0: \underline {{5 0 1}}} = 1 0 0 0 A _ {4 0: \underline {{5 0 1}}}
$$

$$
\pi = \frac {1 0 0 0 A _ {4 0 : \underline {{5 0 1}}}}{\bar {a} _ {4 0 : \underline {{5 0 1}}}}
$$

We have

$$
A _ {4 0: \underline {{5 0 1}}} ^ {1} = A _ {4 0: \underline {{5 0 1}}} - _ {2 0} E _ {4 0} = 0. 3 8 1 2 6 - 0. 3 6 6 6 3 = 0. 0 1 4 6 3
$$

$$
\bar {a} _ {4 0: \underline {{5 0 1}}} = 1 2. 9 9 3 5
$$

$$
\pi = \frac {1 4 . 6 3}{1 2 . 9 9 3 5} = \boxed {1. 1 2 5 9}
$$

25.13. The present value of the endowment insurance is (note that  $v = 1 - d = 0.95$ )

$$
1 0 0 0 v q _ {x} + 1 0 0 0 v ^ {2} p _ {x} = 9 5 0 (1 - p _ {x}) + 9 0 2. 5 p _ {x} = 9 5 0 - 4 7. 5 p _ {x}
$$

Equate this with Kevin's premiums to solve for  $p_x$ .

$$
9 5 0 - 4 7. 5 p _ {x} = 6 0 8 + 3 5 0 v p _ {x} = 6 0 8 + 3 3 2. 5 p _ {x}
$$

$$
3 4 2 = 3 8 0 p _ {x}
$$

$$
p _ {x} = 0. 9
$$

So the endowment's present value is  $950 - 47.5(0.9) = 907.25$ . Then equating Kira's premiums with 907.25,

$$
\pi (1 + v p _ {x}) = 9 0 7. 2 5
$$

$$
\pi \left(1 + 0. 9 5 (0. 9)\right) = 9 0 7. 2 5
$$

$$
\pi = \frac {9 0 7 . 2 5}{1 . 8 5 5} = \boxed {4 8 9. 0 8 3 6} \quad (\mathbf {B})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 558 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

25.14. We need $P$ such that

$$
\begin{array}{l}
10|A_{25} - P\bar{a}_{25} = -0.02 \\
P = \frac{0.02 + 10|A_{25}}{\bar{a}_{25}}
\end{array}
$$

Let's calculate $10|A_{25}$ and look up $\bar{a}_{25}$.

$$
\begin{array}{l}
10|A_{25} = 10E_{25}A_{35} = (0.61198)(0.09653) = 0.05907 \\
\bar{a}_{25} = 19.7090 \\
P = \frac{0.02 + 0.05907}{19.7090} = \boxed{0.0040121}
\end{array}
$$

25.15. The coefficient of $P$ is $\bar{a}_{57:21}$.

$$
\bar{a}_{57:21} = \frac{1}{0.04 + 0.06} \left(1 - e^{-2(0.04 + 0.06)}\right) = \boxed{1.812692} \tag{D}
$$

25.16. The benefits have expected present value

$$
10e^{-0.3} + 8e^{-0.4} + 6e^{-0.5} + 4e^{-0.6} + 2e^{-0.7} = 19.59834
$$

so the premium is $19.59834 / 1.812692 = \boxed{10.81173}$. (D)

25.17. The variance of the two-year annuity is²

$$
\begin{array}{l}
\frac{2\bar{A}_{x:21} - \bar{A}_{x:21}^2}{\delta^2} = \frac{\left(0.25(1 - e^{-0.32}) + e^{-0.32}\right) - \left(0.4(1 - e^{-0.2}) + e^{-0.2}\right)^2}{0.06^2} \\
= \frac{0.794611778 - 0.891238452^2}{0.06^2} \\
= 0.084944
\end{array}
$$

The square root of 0.084944 is 0.29145, making the answer (A).

25.18. The EPV of the special insurance is

$$
A_{30:211} + 5(A_{30} - A_{30:211})
$$

We calculate this expression. In the Standard Ultimate Life Table, $A_{30} = 0.07698$, and

$$
\begin{array}{l}
A_{30:211}^1 = A_{30:211} - 20E_{30} \\
= 0.37900 - 0.37254 = 0.00646
\end{array}
$$

EPV of insurance $= 0.00646 + 5(0.07698 - 0.00646) = 0.35906$

We calculate the expected present value of a premium annuity of 1 for 20 years, 5 for 15 years afterwards. In the Standard Ultimate Life Table, $\bar{a}_{30:211} = 13.0410$.

$$
\begin{array}{l}
\text{EPV of annuity} = \bar{a}_{30:211} + 5(\bar{a}_{30:211} - \bar{a}_{30:211}) \\
= 13.0410 + 5(17.0537 - 13.04101) = 33.1045
\end{array}
$$

The initial annual net premium is therefore $0.35906 / 33.1045 = \boxed{0.01085}$.

25.19.

$$
\begin{array}{l}
\mathbf{E}[Z] = \frac{(150,000)(0.02)}{1.06} + \frac{(175,000)(0.98)(0.04)}{1.06^2} + \frac{(200,000)(0.98)(0.96)(0.06)}{1.06^3} \\
= 2,830.19 + 6,105.38 + 9,478.97 = \boxed{18,414.53} \quad (\mathbf{C})
\end{array}
$$

²⁹-place precision is maintained in the intermediate values in order to have 5 places after dividing by $0.06^2$, but of course no exam question would require maintaining this much precision.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 559 -->

EXERCISE SOLUTIONS FOR LESSON 25
537

25.20.
$$
200,000 \left( \frac{0.03}{1.06} + \frac{(0.97)(0.06)}{1.06^2} + \frac{(0.97)(0.94)(0.09)}{1.06^3} \right) = \boxed{29,800.10} \quad \text{(D)}
$$

25.21. The value of 1 unit of the premium at issue is 1. The value of 1 unit of the second premium is
$$
0.5(0.97)/1.06 = 0.457547.
$$
The answer is
$$
\frac{18,414.53 + 29,800.10}{1.457547} = \boxed{33,079.30} \quad \text{(C)}
$$

25.22. We calculate the second moment.
$$
\mathbf{E}[Z^2] = \frac{150,000^2(0.02)}{1.06^2} + \frac{175,000^2(0.98)(0.04)}{1.06^4} + \frac{200,000^2(0.98)(0.96)(0.06)}{1.06^6}
$$
$$
= 400,498,398 + 950,908,443 + 1,591,744,503 = 2,943,151,344
$$
$$
\operatorname{Var}(Z) = 2,943,151,344 - 18,414.53^2 = \boxed{2,604,056,425} \quad \text{(A)}
$$

25.23. The value of the whole life annuity on Jones is $(\$1,000e^{-5(0.04 + \ln 1.06)})/(0.04 + \ln 1.06) = \$6,225.81$. The value of the annuity Smith pays is
$$
\frac{1}{39,000} \left( \frac{38,000}{1.06} + \frac{37,000}{1.06^2} + \frac{36,000}{1.06^3} \right) = 2.53860
$$
The annual premium Smith pays is $\$6,225.81/2.53860 = \boxed{\$2,452.46}$. (B)

25.24.
$$
2p_{80} = \frac{l_{82}}{l_{80}} = \frac{70,507.20}{75,657.20} = 0.93193
$$
The expected present value of the premiums is $\pi$ times
$$
1 + v^2_{2}p_{80} = 1 + \left( \frac{1}{1.06^2} \right) \left( \frac{l_{82}}{l_{80}} \right) = 1 + \left( \frac{0.93193}{1.05^2} \right) = 1.845288
$$
To calculate the expected present value of the insurance, we need $_{2j}q_{80}$.
$$
_{2j}q_{80} = _{2}p_{80}q_{82} = (0.93193)(0.041025) = 0.038232
$$
The expected present value of the insurance is
$$
1000A_{80} + 0.5\pi \left( vq_{80} + v^3_{2j}q_{80} \right) = 592.93 + 0.5\pi \left( \frac{0.032658}{1.05} + \frac{0.038232}{1.05^3} \right) = 592.93 + 0.032065\pi
$$
Equating the two,
$$
1.845288\pi = 592.93 + 0.032065\pi
$$
$$
\pi = \frac{592.93}{1.813223} = \boxed{327.00}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 560 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

25.25. This exercise has the commutation function feeling, even though I removed those functions from the question. And the calculations come out nice and even, as was typical in the pre-calculator era.

If we let $P$ be the annual net premium, then we're trying to solve

$$
P \ddot{a}_{55: \overline{101}} = 10,000_{10} \ddot{a}_{55} + P(IA)_{55: \overline{101}}^{1}
$$

$$
P = \frac{10,000_{10} \ddot{a}_{55}}{\ddot{a}_{55: \overline{101}} - (IA)_{55: \overline{101}}^{1}}
$$

We're given $_{10} \ddot{a}_{55} = 5.25$. We calculate the other values needed.

$$
\ddot{a}_{55: \overline{101}} = \ddot{a}_{55} - {}_{10} \ddot{a}_{55} = 12.00 - 5.25 = 6.75
$$

$$
{}_{10} A_{55} = {}_{10} (IA)_{55} - {}_{11} (IA)_{55} = 4.00 - 3.75 = 0.25
$$

$$
\begin{array}{l}
(IA)_{55: \overline{101}}^{1} = (IA)_{55} - {}_{10} (IA)_{55} - 10_{10} A_{55} \\
= 8.25 - 4.00 - 10(0.25) = 1.75
\end{array}
$$

$$
P = \frac{(10,000)(5.25)}{6.75 - 1.75} = \boxed{10,500} \quad (\mathbf{C})
$$

25.26. There is a $1/80$ chance of death each year. If death occurs in the first year, the premium refund is $P$; in the second year, it's $3P$; in the third year or later, the refund is $6P$. Therefore, the expected present value of the insurance is

$$
\frac{(2000 + P) + (2000 + 3P) + (2000 + 6P) + (1000 + 6P) + (1000 + 6P)}{80} = \frac{8000 + 22P}{80}
$$

The probabilities of survival are $p_{20} = 79/80$, $_{2} p_{20} = 78/80$. The premium annuity is worth

$$
P + \left(\frac{79}{80}\right)(2P) + \left(\frac{78}{80}\right)(3P) = \frac{472P}{80}
$$

By equating the annuity with the insurance, we get

$$
472P = 8000 + 22P
$$

$$
P = \frac{8000}{450} = \boxed{17.7778} \quad (\mathbf{C})
$$

25.27. The fact that discovery occurs in year 3 is irrelevant, since the premium is adjusted based on what it should have been at issue.

We calculate the value of the term insurance, and then calculate the value of the 3-year endowment insurance in order to calculate the value of the 3-year temporary life annuity. The value of the annuity could also be calculated directly. Let $P_x$ be the correct net premium at age $x$.

$$
A_{30: \overline{31}} = \frac{0.01}{1.04} + \frac{(0.99)(0.02)}{1.04^2} + \frac{(0.99)(0.98)(0.03)}{1.04^3} = 0.053797
$$

$$
A_{31: \overline{31}} = \frac{0.02}{1.04} + \frac{(0.98)(0.03)}{1.04^2} + \frac{(0.98)(0.97)(0.04)}{1.04^3} = 0.080216
$$

$$
A_{30: \overline{31}} = 0.053797 + \frac{(0.99)(0.98)(0.97)}{1.04^3} = 0.053797 + 0.836629 = 0.890426
$$

$$
\ddot{a}_{30: \overline{31}} = \frac{1 - A_{30: \overline{31}}}{0.04 / 1.04} = 2.848928
$$

$$
P_{30} = \frac{0.053797}{2.848928} = 0.018883
$$

$$
A_{31: \overline{31}} = 0.080216 + \frac{(0.98)(0.97)(0.96)}{1.04^3} = 0.080216 + 0.811277 = 0.891493
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 561 -->

EXERCISE SOLUTIONS FOR LESSON 25
539

$$
\bar{a}_{31:51} = \frac{1 - A_{31:51}}{0.04 / 1.04} = 2.821191
$$

$$
P_{31} = \frac{0.080216}{2.821191} = 0.028433
$$

$$
1000 \left(\frac{0.018883}{0.028433}\right) = \boxed{664.12} \quad (\mathbf{B})
$$

25.28. The expected present value of a unit of premium annuity is $1 + 0.98 / 1.08 + 0.95 / 1.08^2 = 2.721879$. By the equivalence principle, we need

$$
1000 \left(\frac{0.02}{1.08} + \frac{0.03}{1.08^2} + \frac{0.05}{1.08^3}\right) + \frac{0.9(3P)}{1.08^3} - 2.721879P = 0
$$

Let's solve for $P$

$$
83.9303 + 2.143347P - 2.721879P = 0
$$

$$
P = \frac{83.9303}{2.721879 - 2.143347} = \boxed{145.07}
$$

25.29. The present value of the premiums is $P$, the level annual premium, times

$$
1 + v p_x + v^2_2 p_x = 1 + \frac{0.99}{1.04} + \frac{0.98}{1.04^2} = 2.8580
$$

The present value of the benefits is

$$
\sum_{t=3}^{\infty} \mu p_x \frac{1000(1.04)^{t-3}}{1.04^t} = \frac{1000}{1.04^3} \sum_{t=3}^{\infty} \mu p_x
$$

Recall that $e_x = \sum_{k=1}^{\infty} k p_x$, so $\sum_{k=3}^{\infty} k p_x = 11.05 - 0.99 - 0.98 = 9.08$. Then the present value of the benefits is $1000(9.08) / 1.04^3 = 8072.087$. Equating the present values of the benefits and premiums,

$$
2.8580P = 8072.087
$$

$$
P = \boxed{2824.4} \quad (\mathbf{B})
$$

25.30. Let $P$ be the premium. The EPV of the premiums received is $P\bar{a}_{40:51}$ and the EPV of the benefits (including refund of premiums) is $P(IA)_{40:51}^1 + 100,000_{51}A_{40}$. Let's calculate these quantities.

$$
\begin{array}{l}
\bar{a}_{40:51} = \bar{a}_{40} - {}_5E_{40} \bar{a}_{45} \\
= 18.4578 - 0.78113(17.8162) = 4.5410 \\
\end{array}
$$

$$
\begin{array}{l}
{}_{51}A_{40} = {}_5E_{40} A_{45} \\
= 0.78113(0.15161) = 0.11843 \\
\end{array}
$$

The answer is $100,000(0.11843) / (4.5410 - 0.00804) = \boxed{2612.56}$.

25.31. Although the exercises usually don't include sample questions, I've placed this here in order to provide the solution in a more systematic fashion than the SOA solution. Recursion is the natural way to work out this exercise. The steps are:

1. Use recursion to go from $\bar{a}_{x+1}$ to $\bar{a}_x$.
2. Use $P$ and $\bar{a}_x$ to derive the EPV of the insurance on $x$.
3. Use recursion to go from the EPV of the insurance on $x$ to the EPV of the insurance on $x + 1$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 562 -->

25. PREMIUMS: NET PREMIUMS FOR DISCRETE INSURANCES—PART 1

4. Divide the result of the previous step by $\bar{a}_{x+1}$.

Step 1

$$
\bar{a}_x = 1 + v p_x \bar{a}_{x+1} = 1 + \frac{0.95(7)}{1.06} = 7.273585
$$

Step 2 We'll use $\mathrm{EPV}_x$ to indicate the EPV of the insurance on $x$, and $P_x$ to indicate the net premium for this policy at issue age $x$. (Not the IAN definition of $P_x$.)

$$
\mathrm{EPV}_x = P_x \bar{a}_x = 110(7.273585) = 800.0943
$$

Step 3 Comparing the insurances issued at age $x$ and age $x + 1$, the latter is missing the benefit for dying at age $x$, and pays the benefit divided by 1.03 for death at higher ages. Let $\mathrm{EPV}_x$ be the EPV of the insurance issued at age $x$. Then

$$
\mathrm{EPV}_x = v q_x (1000)(1.03) + v p_x (1.03 \mathrm{EPV}_{x-1})
$$

$$
800.0943 = \frac{0.05(1030) + 0.95(1.03) \mathrm{EPV}_{x+1}}{1.06}
$$

$$
\mathrm{EPV}_{x+1} = \frac{800.0943(1.06) - 0.05(1030)}{(0.95)(1.03)} = 814.1032
$$

Step 4

$$
P_{x+1} = \frac{814.1032}{7} = \boxed{116.3005} \quad (\mathbf{C})
$$

## Quiz Solutions

25-1. Given the time of death, the present value of the death benefit is $1000e^{-0.04(20)}$. The present value of the premiums is a continuous 20-year annuity-certain of 30. The net future loss at issue is therefore

$$
_0 L = 1000e^{-0.8} - 30\left(\frac{1 - e^{-0.8}}{0.04}\right) = \boxed{36.3257}
$$

Note that the uniform assumption played no role. Once the time of death $T_{40}$ is known, the distribution of $T_{40}$ no longer matters.

25-2. First we need to calculate the mortality rates.

$$
q_{[x]} = 0.9^2(0.1) = 0.081
$$

$$
q_{[x]+1} = 0.9(0.2) = 0.18
$$

$$
q_{x+2} = 0.3
$$

$$
p_{[x]} = 0.919
$$

$$
_2 p_{[x]} = 0.919(0.82) = 0.75358
$$

The EPV of the insurance is

$$
\frac{1000(0.081)}{1.05} + \frac{1000(0.919)(0.18)}{1.05^2} + \frac{5000(0.75358)(0.3)}{1.05^3} = 77.1429 + 150.0408 + 976.4561 = 1203.64
$$

The EPV of a unit annuity-due is

$$
1 + \frac{0.919}{1.05} + \frac{0.75358}{1.05^2} = 2.55876
$$

The net premium is $1203.64 / 2.55876 = \boxed{470.40}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 563 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Exercise is a proven way to boost your verbal memory, thinking, and learning. [1]

![img-1.jpeg](_assets/Lesson 25 - Premiums - Net Premiums for Discrete Insurances—Part 1/p563-i0-img-1.jpeg)

# Extended Child

## Yoga - for your Back

*Hold each pose for three long breaths, breathing in through your nose and out through your mouth.

Note that we are mathematicians, not yogi: attempt poses at your own risk!

a/s/m

Actuarial Study Materials



<!-- page 564 -->

^{}[]
