<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 62 Aggregate Losses—Aggregate Deductible -->



<!-- page 1185 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 62

## Aggregate Losses—Aggregate Deductible

Reading: Loss Models Fifth Edition 9.3.2

This lesson discusses the expected aggregate payments in the presence of an aggregate deductible. An aggregate deductible is a deductible that is applied to aggregate losses rather than individual losses. Stop-loss reinsurance is structured this way. A stop-loss reinsurance contract reimburses aggregate losses only above a certain level. When we refer to aggregate losses, we mean the sum of individual claim payments after individual claim modifications such as policy limits and deductibles, but before consideration of aggregate modifications.

In the following, we shall continue to use the notation $N$ for the loss frequency distribution, $X$ for the loss severity distribution, and $S$ for the aggregate loss distribution. If frequency and severity are independent, then $\mathbf{E}[S] = \mathbf{E}[N]\mathbf{E}[X]$.

The expected value of aggregate losses above the deductible is called the net stop-loss premium. If $S$ is aggregate losses and $d$ is the deductible, we denote it by $\mathbf{E}\big[(S - d)_+ \big]$, the same notation as in Lesson 50. To simplify matters, we will assume that severity is discrete. Since frequency is discrete, aggregate loss is discrete. By equation (50.4),

$$
\mathbf {E} \left[ (S - d) _ {+} \right] = \mathbf {E} [ S ] - \mathbf {E} [ S \wedge d ],
$$

and since we can evaluate $\mathbf{E}[S]$ as the product of $\mathbf{E}[N]$ and $\mathbf{E}[X]$ if $N$ and $X$ are independent, we only have to deal with $\mathbf{E}[S \wedge d]$, a finite integral. We have two formulas for limited expected value, equation (49.3) and equation (49.6).

In the following, we shall continue using the notation of Lesson 61:

$$
p _ {n} = \Pr (N = n)
$$

$$
f _ {n} = \Pr (X = n)
$$

$$
g _ {n} = \Pr (S = n)
$$

We will assume that for some $h$, $\operatorname{Pr}(S = n)$ is nonzero only for $n$ a multiple of $h$.

The first step in evaluating $\mathbf{E}[S \wedge d]$ is to calculate $g_{n}$ for $n < d$ using the methods of Lesson 61. This gets harder and harder as $d$ increases. Exams will not make you evaluate more than four values of $g_{n}$.

After doing that, there are three methods you can use to evaluate $\mathbf{E}[S \wedge d]$, and none of them require formula memorization. It is helpful to see these formulas graphically. I will explain the three methods as part of solving the next example.

**EXAMPLE 62A** On an insurance coverage, the number of claims has a geometric distribution with mean 4. The distribution of claim sizes is as follows:

|  x | Pr(X = x)  |
| --- | --- |
|  2 | 0.45  |
|  4 | 0.25  |
|  6 | 0.20  |
|  8 | 0.10  |

i) Calculate $\mathbf{E}[(S - 2.8)_+]$.
ii) Calculate $\mathbf{E}[(S - 4)_+]$.

**SOLUTION**: In this example, $h = 2$; all severities are multiples of 2.



<!-- page 1186 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

Let's start by calculating $\mathbf{E}[S]$, and the probabilities of aggregate losses of 0 and 2, since this will be necessary regardless of the method used to calculate $\mathbf{E}[S \wedge d]$. We have

$$
\mathbf{E}[X] = 0.45(2) + 0.25(4) + 0.20(6) + 0.10(8) = 3.9
$$

$$
\mathbf{E}[S] = 4(3.9) = 15.6
$$

Claim counts follow a geometric distribution with mean $\beta = 4$. The probabilities of $N = 0$ and $N = 1$ are

$$
p_0 = \frac{1}{1 + 4} = 0.2
$$

$$
p_1 = 0.2\left(\frac{4}{1 + 4}\right) = 0.16
$$

The probability that aggregate losses are 0 is the same as the probability of no claims, or $g_0 = \operatorname{Pr}(S = 0) = 0.2$. The probability that aggregate losses are 2 is the probability of one claim of size 2, or $g_2 = \operatorname{Pr}(S = 2) = 0.16(0.45) = 0.072$. We can then calculate the aggregate survival function $S(x)$ for $x < 4$:

$$
S_S(0) = \Pr(S > 0) = 1 - g_0 = 1 - 0.2 = 0.8
$$

$$
S_S(2) = \Pr(S > 2) = S_S(0) - g_2 = 0.8 - 0.072 = 0.728
$$

and $S_S(x) = S_S(0)$ for $x < 2$, $S_S(x) = S_S(2)$ for $2 \leq x < 4$.

## 1. Using the definition of $\mathbf{E}[S \wedge d]$

Equation (49.3) is the definition of $\mathbf{E}[S \wedge d]$. For a discrete distribution in which the only possible values are multiples of $h$, it becomes

$$
\mathbf{E}[S \wedge d] = \sum_{j=0}^{n} hj g_{hj} + d \Pr(S \geq d)
$$

where $u = \lceil d / h \rceil - 1$, so the sum is over all multiples of $h$ less than $d$. The sum can actually start at $j = 1$ instead of $j = 0$, since the $j = 0$ term is 0. If $u - 1 < 0$ (for example if $d = 1$ and $h = 2$), the sum is empty and the limited expected value is $d \Pr(S \geq d)$.

For part (i), we sum up the probabilities of aggregate losses equal to values below 2.8 times the values, and then add 2.8 times the probability of aggregate losses greater than 2.8. In Subfigure 62.1a, this means summing rectangles A and B. The area of rectangle A is (0.072)(2) and the area of rectangle B is (0.728)(2.8). So we get

$$
\mathbf{E}[S \wedge 2.8] = 0.2(0) + 0.072(2) + 0.728(2.8) = 2.1824
$$

$$
\mathbf{E}[(S - 2.8)_+] = 15.6 - 2.1824 = \boxed{13.4176}
$$

For part (ii), we sum up the probabilities of getting values 0 and 2 times the values, and then add 4 times the probability of losses greater than or equal to 4. In Subfigure 62.1b, this means summing rectangles A and B. The area of rectangle A is (0.072)(2) and the area of rectangle B is (0.728)(4). So we get

$$
\mathbf{E}[S \wedge 4] = 0.2(0) + 0.072(2) + 0.728(4) = 3.056
$$

$$
\mathbf{E}[(S - 4)_+] = 15.6 - 3.056 = \boxed{12.544}
$$

## 2. Calculating $\mathbf{E}[S \wedge d]$ by integrating the survival function

Equation (49.6) for a discrete distribution in which the only possible values are multiples of $h$ becomes

$$
\mathbf{E}[S \wedge d] = \sum_{j=0}^{u-1} h S(hj) + (d - hu) S(hu)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1187 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

![img-0.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1187-i0-img-0.jpeg)
Figure 62.1: Calculating  $\mathbf{E}[S\wedge d]$  using the definition

![img-1.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1187-i1-img-1.jpeg)

![img-2.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1187-i2-img-2.jpeg)
Figure 62.2: Calculating  $\mathbf{E}[S\wedge d]$  by integrating the survival function

![img-3.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1187-i3-img-3.jpeg)

where once again  $u = \lceil d / h \rceil - 1$ . If  $u - 1 < 0$  (for example if  $d = 1$  and  $h = 2$ ), the sum is empty and the limited expected value is  $(d - hu)S(hu)$ . This formula sums up the probabilities of  $S$  being above each of the possible values below  $d$  times the distance between the possible values (the first term), and also the distance between the highest possible value below  $d$  and  $d$  (the second term). In Example 62A(i),  $d = 2.8$  and  $h = 2$ , so  $u = \left\lceil \frac{2.8}{2} \right\rceil - 1 = 1$  and there is one term in the sum plus one additional term. This is shown in Subfigure 62.2a, where we sum up rectangles C and D. Please don't memorize the formula; try to understand it graphically and you will be easily able to reproduce it.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1188 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

![img-4.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1188-i0-img-4.jpeg)
Figure 62.3: Calculating  $\mathbf{E}[S\wedge d]$  as  $d$  minus excesses of  $d$  over values of  $S$

![img-5.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1188-i1-img-5.jpeg)

The area of rectangle C is  $2(0.8) = 1.6$ , and the area of rectangle D is  $0.8(0.728) = 0.5824$ . So we have

$$
\begin{array}{l} \mathbf {E} [ S \wedge 2. 8 ] = 2 S (0) + 0. 8 S (2) \\ = 1. 6 + 0. 5 8 2 4 = 2. 1 8 2 4 \\ \end{array}
$$

$$
\mathbf {E} [ (S - 2. 8) _ {+} ] = 1 5. 6 - 2. 1 8 2 4 = \boxed {1 3. 4 1 7 6}
$$

In Example 62A(ii),  $d = 4$  and  $h = 2$ , so  $u = \left[\frac{4}{2}\right] - 1 = 1$ , and

$$
\mathbf {E} [ S \wedge 4 ] = 2 (0. 8) + 2 (0. 7 2 8) = 3. 0 5 6
$$

$$
\mathbf {E} [ (S - 4) _ {+} ] = 1 5. 6 - 3. 0 5 6 = \boxed {1 2. 5 4 4}
$$

Because  $S(hj)$  may be computed recursively (for example,  $S(4) = S(2) - g_4$ ), this is called the recursive formula.

# 3. Proceeding backwards

A variant of the second method for calculating  $\mathbf{E}[S\wedge d]$  is to express it as  $d$  minus something. The something is the sum of the probabilities of  $S = k$  for some  $k < d$ , times  $d - k$ . Thus in part (i), the deductible of 2.8 saves the insurance company 2.8 unless aggregate losses are 0 or 2. If aggregate losses are 0, the expected amount not saved is  $2.8g_{0}$ . If aggregate losses are 2, the expected amount not saved is  $0.8g_{2}$ , since the deductible only saves the company 2 rather than 2.8 in this case. So we have

$$
\mathbf {E} [ S \wedge 2. 8 ] = 2. 8 - 2. 8 g _ {0} - 0. 8 g _ {2} = 2. 8 - 2. 8 (0. 2) - 0. 8 (0. 0 7 2) = 2. 1 8 2 4
$$

The graph is Subfigure 62.3a. We start with the rectangle from  $(0,0)$  to  $(2.8,1)$  and then subtract rectangles E and F. In part (ii), the savings are  $4g_{0} + 2g_{2}$ , so

$$
\mathbf {E} [ S \wedge 4 ] = 4 - 4 g _ {0} - 2 g _ {2} = 4 - 4 (0. 2) - 2 (0. 0 7 2) = 3. 0 5 6
$$

The graph is Subfigure 62.3b. We start with the rectangle from  $(0,0)$  to  $(4,1)$  and then subtract rectangles E and F.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1189 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

1167

![img-6.jpeg](_assets/Lesson 62 - Aggregate Losses—Aggregate Deductible/p1189-i0-img-6.jpeg)

Quiz 62-1 Claim counts and sizes on an insurance coverage are independent and have the following distribution:

|  Claim Counts  |   |
| --- | --- |
|  Number of claims | Probability  |
|  0 | 0.5  |
|  1 | 0.3  |
|  2 | 0.1  |
|  3 | 0.1  |
|  Claim Sizes  |   |
| --- | --- |
|  Claim size | Probability  |
|  100 | 0.2  |
|  200 | 0.4  |
|  300 | 0.3  |
|  400 | 0.1  |

A stop-loss reinsurance contract pays the excess of aggregate losses over 200. The premium for the contract is 150% of expected payments.

Calculate the premium.

The second method is the best one for problems where you must solve for the deductible.

EXAMPLE 62B (Continuation of previous example.) On an insurance coverage, the number of claims has a geometric distribution with mean 4. The distribution of claim sizes is as follows:

|  x | Pr(X=x)  |
| --- | --- |
|  2 | 0.45  |
|  4 | 0.25  |
|  6 | 0.20  |
|  8 | 0.10  |

A stop-loss reinsurance treaty sets the deductible so that expected payments under the contract are 12.

Calculate the deductible needed to satisfy this condition.

SOLUTION: We continue calculating recursively  $\mathbf{E}[(S - d)_+]$  until it is below 12. Since  $\mathbf{E}(S) = 15.6$ , we need  $\mathbf{E}[S \wedge d] \geq 15.6 - 12 = 3.6$ . We use the second method, and continue adding rectangles until the area adds up to 3.6. Using just  $S(2)$ , we can calculate

$$
\mathbf {E} [ S \wedge 4 ] = \mathbf {E} [ S \wedge 2 ] + 2 S (2) = 1. 6 + 2 (0. 7 2 8) = 3. 0 5 6
$$

In order to proceed, we will have to calculate additional  $g_{n}$ 's. For the geometric distribution, which is the same as in Example 62A, we calculated that the probabilities of 0 and 1 are  $p_0 = 0.2$  and  $p_1 = 0.16$  respectively. Then  $p_2 = 0.8p_1 = 0.128$ , and

$$
g _ {4} = 0. 1 6 (0. 2 5) + 0. 1 2 8 \left(0. 4 5 ^ {2}\right) = 0. 0 6 5 9 2
$$

$$
S (4) = 0. 7 2 8 - 0. 0 6 5 9 2 = 0. 6 6 2 0 8
$$

$$
\mathbf {E} [ S \wedge 6 ] = \mathbf {E} [ S \wedge 4 ] + 2 S (4) = 3. 0 5 6 + 2 (0. 6 6 2 0 8) > 3. 6
$$

We solve for  $d$ :

$$
3. 6 = \mathbf {E} [ S \wedge d ] = 3. 0 5 6 + (d - 4) (0. 6 6 2 0 8)
$$

$$
d = 4 + \frac {3 . 6 - 3 . 0 5 6}{0 . 6 6 2 0 8} = \boxed {4. 8 2 1 7}
$$

Note that between possible values of  $S$ ,  $\mathbf{E}[(S - u)_+]$  is a linear function of  $u$ .

EXAMPLE 62C For aggregate losses  $S$ , you are given:

i)  $\mathbf{E}[(S - 100)_+] = 4200$
ii)  $\mathbf{E}[(S - 150)_+] = 4180$
iii)  $S$  does not assume any value in the interval (100, 150).

Calculate  $\mathbf{E}[(S - 120)_+]$

SOLUTION:

$$
\mathbf {E} [ (S - 1 2 0) _ {+} ] = 0. 6 (4 2 0 0) + 0. 4 (4 1 8 0) = \boxed {4 1 9 2}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1190 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

# Exercises

62.1. [151-83-94:15] (2 points) Aggregate claims has a compound Poisson distribution with $\lambda = 2$, $\operatorname{Pr}(X = 1) = 0.4$, and $\operatorname{Pr}(X = 2) = 0.6$, where $X$ is individual claim size. An insurer charges a premium of 4.5 and returns a dividend of the excess, if any, of 2.7 over claims.

Determine the excess of premiums over expected claims and dividends.

(A) 0.4

(B) 0.5

(C) 0.6

(D) 0.7

(E) 0.8

62.2. [151-81-96:16] (2 points) A stop-loss reinsurance pays 80% of the excess of aggregate claims above 20, subject to a maximum payment of 5.

All claim amounts are non-negative integers.

For aggregate claims $S$, you are given:

$$
\mathbf {E} \left[ (S - 1 6) _ {+} \right] = 3. 8 9
$$

$$
\mathbf {E} \left[ (S - 2 5) _ {+} \right] = 2. 7 5
$$

$$
\mathbf {E} \left[ (S - 2 0) _ {+} \right] = 3. 3 3
$$

$$
\mathbf {E} \left[ (S - 2 6) _ {+} \right] = 2. 6 9
$$

$$
\mathbf {E} \left[ (S - 2 4) _ {+} \right] = 2. 8 4
$$

$$
\mathbf {E} \left[ (S - 2 7) _ {+} \right] = 2. 6 5
$$

Determine the total amount of claims the reinsurer expects to pay.

(A) 0.46

(B) 0.49

(C) 0.52

(D) 0.54

(E) 0.56

62.3. The number of claims on an insurance coverage has a negative binomial distribution with parameters $r = 2$ and $\beta = 1$. The claim size distribution is as follows:

|  Amount | Probability  |
| --- | --- |
|  1 | 0.4  |
|  2 | 0.3  |
|  3 | 0.2  |
|  4 | 0.1  |

Reinsurance covers the aggregate loss with an aggregate deductible of $d$. The deductible $d$ is set so that the expected reinsurance payment is 2.

Determine $d$.

62.4. [3-S01:30] You are the producer of a television quiz show that gives cash prizes. The number of prizes, $N$, and the prize amounts, $X$, have the following distributions:

|  n | Pr(N = n) | x | Pr(X = x)  |
| --- | --- | --- | --- |
|  1 | 0.8 | 0 | 0.2  |
|  2 | 0.2 | 100 | 0.7  |
|   |  | 1000 | 0.1  |

You buy stop-loss insurance for prizes with a deductible of 200. The cost of insurance is 275% of the expected claim cost.

Calculate the cost of the insurance.

(A) 204

(B) 227

(C) 245

(D) 273

(E) 357

62.5. The Late Night Quiz Show gives out 4 prizes per night. Each prize has a 0.8 probability of being 1000 and a 0.2 probability of being 2000.

Determine the probability that total prizes for a night will be 6000.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1191 -->

EXERCISES FOR LESSON 62
1169

Use the following information for questions 62.6 and 62.7:

The Late Night Quiz Show gives out prizes each night. The number of prizes given out is randomly distributed as follows:

|  Number of Prizes | Probability  |
| --- | --- |
|  1 | 0.20  |
|  2 | 0.35  |
|  3 | 0.30  |
|  4 | 0.15  |

Each prize has a 0.8 probability of being 1000 and a 0.2 probability of being 2000.

62.6. Determine the probability that total prizes are 6000.

62.7. The prize payment for a night, minus an aggregate deductible of 1500, is insured. The premium for the insurance equals 120% of expected claims.

Calculate the premium.

62.8. The number of claims per year on a homeowner's policy follows a Poisson distribution with mean 0.2 per year. The claim size distribution has the following probability function:

$$
f(x) = \frac{1}{4} \left(\frac{4}{5}\right)^x \quad x = 1, 2, 3, \dots.
$$

Reinsurance pays 90% of claims for a year subject to an aggregate deductible of 2. The deductible is applied after multiplying the claims by 90%.

Determine the expected reinsurance payment per year.

62.9. For an insurance coverage, aggregate losses have the following distribution:

|  Amount | Probability  |
| --- | --- |
|  0 | 0.50  |
|  1000 | 0.10  |
|  2000 | 0.15  |
|  3000 | 0.10  |
|  4000 or more | 0.15  |

Average aggregate losses are 2800.

An insurance coverage pays 80% of aggregate losses, minus a deductible of 1000. The deductible is applied after the 80% factor.

Determine the average payment of the insurance coverage.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1192 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

62.10. You have a $10 gift card for use at Amigo's Department Store. You plan to buy several items there. The number of items you will buy has the following distribution:

|  Number of items | Probability  |
| --- | --- |
|  0 | 0.2  |
|  1 | 0.4  |
|  2 | 0.3  |
|  3 | 0.1  |

The price of each item is $4(X + 1)$, where $X$ is a random variable having a binomial distribution with parameters $m = 2, q = 0.2$.

You will use the gift card, regardless of the value of the amount spent.

Calculate the expected amount of money you spend net of the value of the gift card.

62.11. A group life insurance policy covers 40 lives. Each policy is for 100,000. The probability of death for each life covered is 0.01.

A reinsurance contract reimburses the insurance company for 80% of aggregate losses, subject to an aggregate deductible of 200,000. The aggregate deductible is subtracted after multiplying aggregate losses by 80%. The reinsurance premium is 110% of expected reinsurance payments.

Calculate the reinsurance premium.

62.12. [151-82-92:16] A group policyholder's aggregate claims, $S$, has a compound Poisson distribution with $\lambda = 1$ and all claim amounts equal to 2.

The insurer pays the group the following dividend:

$$
D = \left\{ \begin{array}{l l} 6 - S &amp; S < 6 \\ 0 &amp; S \geq 6 \end{array} \right.
$$

Determine $\mathbf{E}[D]$.

(A) 3

(B) $\frac{5}{2e} + 3$

(C) 4

(D) $\frac{11}{e}$

(E) $\frac{11}{2e} + 3$

62.13. [3-S00:11] A company provides insurance to a concert hall for losses due to power failure. You are given:

i) The number of power failures in a year has a Poisson distribution with mean 1.

ii) The distribution of ground up losses due to a single power failure is:

|  x | Probability of x  |
| --- | --- |
|  10 | 0.3  |
|  20 | 0.3  |
|  50 | 0.4  |

iii) The number of power failures and the amounts of losses are independent.

iv) There is an annual deductible of 30.

Calculate the expected amount of claims paid by the insurer in one year.

(A) 5

(B) 8

(C) 10

(D) 12

(E) 14

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1193 -->

EXERCISES FOR LESSON 62
1171

62.14. [3-F01:18, FAM-S Sample Question #25] For a certain company, losses follow a Poisson frequency distribution with mean 2 per year, and the amount of a loss is 1, 2, or 3, each with probability $1/3$. Loss amounts are independent of the number of losses, and of each other.

An insurance policy covers all losses in a year, subject to an annual aggregate deductible of 2.

Calculate the expected claim payments for this insurance policy.

(A) 2.00
(B) 2.36
(C) 2.45
(D) 2.81
(E) 2.96

62.15. [3-S01:19, FAM-S Sample Question #29] For a stop-loss insurance on a three person group:

i) Loss amounts are independent.
ii) The distribution of loss amount for each person is:

|  Loss Amount | Probability  |
| --- | --- |
|  0 | 0.4  |
|  1 | 0.3  |
|  2 | 0.2  |
|  3 | 0.1  |

iii) The stop-loss insurance has a deductible of 1 for the group.

Calculate the net stop-loss premium.

(A) 2.00
(B) 2.03
(C) 2.06
(D) 2.09
(E) 2.12

62.16. [151-82-93:21] (4 points) A two person group buys an insurance policy which pays a dividend equal to the premium less the sum of retained claims, reinsurance costs, and administrative expenses, if positive.

You are given:

i) Individual claim distribution:

|  Claim Amount | Probability  |
| --- | --- |
|  0 | 0.4  |
|  1 | 0.3  |
|  2 | 0.2  |
|  3 | 0.1  |

ii) Premium is 3.
iii) Reinsurance reimburses claims for each person over a deductible of 2. The reinsurance premium is $110\%$ of the expected claims.
iv) Administrative expenses are $20\%$ of the premium

Determine the expected dividend.

(A) 0.69
(B) 0.71
(C) 0.73
(D) 0.75
(E) 0.77

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1194 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

62.17. [3-F01:36] WidgetsRUs owns two factories. It buys insurance to protect itself against major repair costs. Profit equals revenues, less the sum of insurance premiums, retained major repair costs, and all other expenses. WidgetsRUs will pay a dividend equal to the profit, if it is positive.

You are given:

i) Combined revenue for the two factories is 3.
ii) Major repair costs at the factories are independent.
iii) The distribution of major repair costs for each factory is

|  k | Prob(k)  |
| --- | --- |
|  0 | 0.4  |
|  1 | 0.3  |
|  2 | 0.2  |
|  3 | 0.1  |

iv) At each factory, the insurance policy pays the major repair costs in excess of that factory's ordinary deductible of 1. The insurance premium is 110% of the expected claims.
v) All other expenses are 15% of revenues.

Calculate the expected dividend.

(A) 0.43

(B) 0.47

(C) 0.51

(D) 0.55

(E) 0.59

62.18. [3-F02:16, FAM-S Sample Question #20] Prescription drug losses, $S$, are modeled assuming the number of claims has a geometric distribution with mean 4, and the amount of each prescription is 40.

Calculate $\mathbf{E}\big[(S - 100)_+ \big]$.

(A) 60

(B) 82

(C) 92

(D) 114

(E) 146

62.19. [CAS3-S04:37] An insurance portfolio produces $N$ claims with the following distribution:

|  n | P(N = n)  |
| --- | --- |
|  0 | 0.1  |
|  1 | 0.5  |
|  2 | 0.4  |

Individual claim amounts have the following distribution:

|  x | f_{X}(x)  |
| --- | --- |
|  0 | 0.7  |
|  10 | 0.2  |
|  20 | 0.1  |

Individual claim amounts and claim counts are independent.

Calculate the probability that the ratio of aggregate claim amounts to expected aggregate claim amounts will exceed 4.

(A) Less than 3%
(B) At least 3%, but less than 7%
(C) At least 7%, but less than 11%
(D) At least 11%, but less than 15%
(E) At least 15%

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1195 -->

EXERCISES FOR LESSON 62
1173

62.20. [M-S05:18, FAM-S Sample Question #42] For a collective risk model:

i) The number of losses has a Poisson distribution with $\lambda = 2$.
ii) The common distribution of the individual losses is:

|  x | f_{X}(x)  |
| --- | --- |
|  1 | 0.6  |
|  2 | 0.4  |

An insurance covers aggregate losses subject to a deductible of 3.

Calculate the expected aggregate payments of the insurance.

(A) 0.74
(B) 0.79
(C) 0.84
(D) 0.89
(E) 0.94

62.21. [M-F05:19] In a given week, the number of projects that require you to work overtime has a geometric distribution with $\beta = 2$. For each project, the distribution of the number of overtime hours in the week is the following:

|  x | f(x)  |
| --- | --- |
|  5 | 0.2  |
|  10 | 0.3  |
|  20 | 0.5  |

The number of projects and number of overtime hours are independent. You will get paid for overtime hours in excess of 15 hours in the week.

Calculate the expected number of overtime hours for which you will get paid in the week.

(A) 18.5
(B) 18.8
(C) 22.1
(D) 26.2
(E) 28.0

62.22. [M-F06:7] A compound Poisson claim distribution has $\lambda = 5$ and individual claim amounts distributed as follows:

|  x | f_{X}(x)  |
| --- | --- |
|  5 | 0.6  |
|  k | 0.4  |

Where $k > 5$

The expected cost of an aggregate stop-loss insurance subject to a deductible of 5 is 28.03.

Calculate $k$.

(A) 6
(B) 7
(C) 8
(D) 9
(E) 10

# Solutions

62.1. We use convolutions to calculate $g_{j}$. Expected claims are (2) $\big((0.4)(1) + (0.6)(2)\big) = 3.2$.

$$
\begin{array}{l}
g_{0} = e^{-2} = 0.135335 \\
g_{1} = 2e^{-2}(0.4) = 0.108269 \\
g_{2} = 2e^{-2}(0.4^{2}) + 2e^{-2}(0.6) = 0.205710 \\
\end{array}
$$

The expected value of the dividend is $2.7g_{0} + 1.7g_{1} + 0.7g_{2} = 0.6935$. Therefore, the excess of premiums over expected dividends and claims is $4.5 - 3.2 - 0.6935 = \boxed{0.6}$. (C)

62.2. First of all, ignore the $80\%$ coinsurance. Then the reinsurer pays for the amount of each claim between 20 and 26.25, since $0.8(6.25) = 5$. Because all claims are integers, $E[(S - s)_{+}]$ for non-integer $s$ can be derived by linear interpolation. Thus

$$
\mathbf{E}[(S - 26.25)_{+}] = 0.75 \mathbf{E}[(S - 26)_{+}] + 0.25 \mathbf{E}[(S - 27)_{+}] = 0.75(2.69) + 0.25(2.65) = 2.68
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1196 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

Then the answer is

$$
0.8(\mathbf{E}[(S - 20)_+] - \mathbf{E}[(S - 26.25)_+]) = 0.8(3.33 - 2.68) = 0.8(0.65) = \boxed{0.52} \quad \text{(C)}
$$

62.3. Let $N$ be the number of claims and $S$ the aggregate loss. We will calculate the probabilities of values of $S$ directly and use the recursive method for calculating $\mathbf{E}[(S - x)_+]$.

$$
\mathbf{E}[S] = 2(2) = 4
$$

$$
\Pr(N = 0) = \left(\frac{1}{2}\right)^2 = 0.25
$$

$$
\Pr(S = 0) = 0.25
$$

$$
S_S(0) = 1 - 0.25 = 0.75
$$

$$
\mathbf{E}[(S - 1)_+] = 4 - 0.75 = 3.25
$$

$$
\Pr(N = 1) = 2\left(\frac{1}{2}\right)^3 = 0.25
$$

$$
\Pr(S = 1) = 0.25(0.4) = 0.1
$$

$$
S_S(1) = 0.75 - 0.1 = 0.65
$$

$$
\mathbf{E}[(S - 2)_+] = 3.25 - 0.65 = 2.60
$$

$$
\Pr(N = 2) = 3\left(\frac{1}{2}\right)^4 = 0.1875
$$

$$
\Pr(S = 2) = 0.25(0.3) + 0.1875(0.4^2) = 0.105
$$

$$
S_S(2) = 0.65 - 0.105 = 0.545
$$

$$
\mathbf{E}[(S - 3)_+] = 2.60 - 0.545 = 2.055
$$

$$
\Pr(N = 3) = 4\left(\frac{1}{2}\right)^5 = 0.125
$$

$$
\Pr(S = 3) = 0.25(0.2) + 0.1875(2)(0.4)(0.3) + 0.125(0.4^3) = 0.103
$$

$$
S_S(3) = 0.545 - 0.103 = 0.442
$$

$$
\mathbf{E}[(S - 4)_+] = 2.055 - 0.442 = 1.613
$$

Interpolating between 3 and 4,

$$
d = 3 + \frac{2.055 - 2}{2.055 - 1.613} = \boxed{3.124}
$$

62.4. $\mathbf{E}[S] = \mathbf{E}[N]\mathbf{E}[X] = (1.2)(170) = 204$. Now, we calculate probabilities that $S$, aggregate prizes, is 0 or 100.

$$
g_0 = 0.8(0.2) + 0.2(0.2^2) = 0.168
$$

$$
g_{100} = 0.8(0.7) + 2(0.2)(0.2)(0.7) = 0.616
$$

In the calculation of $g_{100} = \operatorname{Pr}(S = 100)$, we added the probability of one prize of 100 and of two prizes, either the first 0 and the second 100 or the first 100 and the second 0 (hence the multiplication by 2).

$\operatorname{Pr}(S \geq 200) = 1 - 0.168 - 0.616 = 0.216$. So

$$
\mathbf{E}[S \wedge 200] = 0.616(100) + 0.216(200) = 104.8
$$

$$
\mathbf{E}[(S - 200)_+] = 204 - 104.8 = 99.2
$$

The answer is $2.75(99.2) = \boxed{272.8}$. (D).

62.5. If $X$ is binomial with $m = 4$, $q = 0.2$, the loss variable is $1000X + 4000$. The probability that this is equal to 6000 is the probability $X = 2$, or $\binom{4}{2}(0.8^2)(0.2^2) = \boxed{0.1536}$.

62.6. Total prizes are 6000 if three prizes are 2000 or if two prizes are 2000 and two are 1000. The probability of this is $(0.3)(0.2^3) + (0.15)\binom{4}{2}(0.2^2)(0.8^2) = \boxed{0.02544}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1197 -->

EXERCISE SOLUTIONS FOR LESSON 62
1175

62.7. If $S$ is total prizes, then $\operatorname{Pr}(S = 1000) = 0.2(0.8) = 0.16$. The average prize is 1200 and the average number of prizes is $1(0.20) + 2(0.35) + 3(0.30) + 4(0.15) = 2.4$, so $\mathbf{E}[S] = 2.4(1200) = 2880$. Then $\mathbf{E}\big[(S - 1500)_+\big] = 2880 - 1000(0.16) - 1500(0.84) = 1460$. Multiplying by $120\%$, $(1460)(1.2) = 1752$.

62.8. The size of claims $X$ is 1 plus a geometric distribution with $\beta = 4$. Using this, or directly summing the geometric series, we have $\mathbf{E}[X] = 5$. The probabilities are $f_{1} = 0.2$, $f_{2} = 0.16$. Letting $S$ be aggregate losses, $\mathbf{E}[S] = 0.2(5) = 1$. Subtracting 2 after multiplying by $90\%$ is equivalent to first subtracting $\frac{2}{0.9} = \frac{20}{9}$ and then multiplying by $90\%$, so the reinsurance payment is $0.9(S - \frac{20}{9})_+$. The aggregate probabilities are

$$
\begin{array}{l}
g_{0} = e^{-0.2} = 0.8187 \\
g_{1} = 0.2(0.2)e^{-0.2} = 0.04e^{-0.2} = 0.0327 \\
g_{2} = \left(\frac{0.2^{2}}{2}(0.2^{2}) + (0.2)(0.16)\right)e^{-0.2} = 0.02685 \\
\operatorname{Pr}(S > 2) = 1 - 0.8187 - 0.0327 - 0.02685 = 0.1217 \\
\mathbf{E}\left[(S - \frac{20}{9})_{+}\right] = 1 - 0.0327 - 0.02685(2) - 0.1217\left(\frac{20}{9}\right) = 0.6432 \\
0.9 \mathbf{E} \left[(S - \frac{20}{9})_{+}\right] = (0.9)(0.6432) = \boxed{0.5788}
\end{array}
$$

62.9. If $S$ is the loss variable, the payment variable is $0.8(S - 1250)_+$. We calculate $\mathbf{E}[(S - t)_+]$ recursively. $\mathbf{E}[(S - 1250)_+]$ is obtained by linear interpolation between $\mathbf{E}[(S - 1000)_+]$ and $\mathbf{E}[(S - 2000)_+]$.

$$
\begin{array}{l}
S(0) = 0.5 \quad S(1000) = 0.4 \\
\mathbf{E}[(S - 1000)_{+}] = 2800 - 0.5(1000) = 2300 \\
\mathbf{E}[(S - 2000)_{+}] = 2300 - 0.4(1000) = 1900 \\
\mathbf{E}[(S - 1250)_{+}] = 0.75(2300) + 0.25(1900) = 2200 \\
\mathbf{E}[0.8(S - 1250)_{+}] = 0.8(2200) = \boxed{1760}
\end{array}
$$

An alternative solution² is to calculate $\mathbf{E}[0.8S] - \mathbf{E}[0.8S \wedge 1000]$. Since we are given that $\mathbf{E}[S] = 2800$, then $\mathbf{E}[0.8S] = 0.8(2800) = 2240$. Now, $0.8S \wedge 1000$ is 0 with probability 0.5, 800 with probability 0.1, and 1000 with probability 0.4, so

$$
\mathbf{E}[0.8S \wedge 1000] = 0.1(800) + 0.4(1000) = 480
$$

The answer is $2240 - 480 = \boxed{1760}$.

62.10. $\mathbf{E}[N] = 1(0.4) + 2(0.3) + 3(0.1) = 1.3$, so without the card expected spending would be (1.3)(1.4)(4) = 7.28. The gift card reduces the amount spent by 10, except that it reduces the amount spent by 0 if $S = 0$, etc. We calculate (using the third method)

$$
\begin{array}{l}
g_{0} = 0.2 \\
g_{4} = (0.8^{2})(0.4) = 0.256 \\
g_{8} = (0.4)(0.32) + (0.3)(0.64^{2}) = 0.25088
\end{array}
$$

So the expected amount covered by the gift card is $10 - 0.2(10) - 0.256(6) - 0.25088(2) = 5.96224$. The expected amount spent is $7.28 - 5.96224 = \boxed{1.31776}$.

62.11. We have

$$
\begin{array}{l}
p_{0} = 0.99^{40} = 0.66897 \\
p_{1} = 40(0.99^{39})(0.01) = 0.27029 \\
p_{2} = 780(0.99^{38})(0.01^{2}) = 0.05324
\end{array}
$$

²shown to me by Bryn Clarke

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1198 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

The mean payment before deductible is $(40)(100,000)(0.01) = 40,000$. Ignoring the coinsurance, the deductible removes $250,000$ (which is multiplied by $80\%$), unless there are 0, 1, or 2 deaths. We have

$$
\mathbf{E} \left[ \max (0, 250,000 - X) \right] = 0.66897(250,000) + 0.27029(150,000) + 0.05324(50,000) = 210,448.65
$$

Hence the expected reinsurance payment before coinsurance is $40,000 - 250,000 + 210,448.65 = 448.65$. Multiplying this by $80\%$ and then by $110\%$, we get **394.81**.

62.12. The dividend is 6 if no claims, 4 if one claim, 2 if two claims, otherwise 0, so the expected value is

$$
6e^{-1} + 4e^{-1} + 2\left(\frac{e^{-1}}{2}\right) = \boxed{\frac{11}{e}} \quad \text{(D)}
$$

62.13. Without the deductible, $\mathbf{E}[S] = 0.3(10) + 0.3(20) + 0.4(50) = 29$. The probabilities of aggregate losses of 0, 10, and 20 (computed directly, without the recursive formula) are:

$$
\begin{array}{l}
g_0 = e^{-1} = 0.367879 \\
g_{10} = e^{-1}(0.3) = 0.110364 \\
g_{20} = e^{-1}(0.3) + \frac{e^{-1}}{2}(0.3^2) = 0.126918 \\
\end{array}
$$

The probability of 30 or greater is $1 - 0.367879 - 0.110364 - 0.126918 = 0.394838$. So $\mathbf{E}[S \wedge 30]$, using the first method, is

$$
\mathbf{E}[S \wedge 30] = 0.110364(10) + 0.126918(20) + 0.394838(30) = 15.4872
$$

The expected amount of claims over 30 is $29 - 15.4872 = **13.5128**. (E)

62.14. The probabilities that aggregate losses are 0 or 1 are

$$
\begin{array}{l}
g_0 = e^{-2} = 0.135335 \\
g_1 = e^{-2}(2)\left(\frac{1}{3}\right) = 0.090224 \\
\end{array}
$$

So the probability that aggregate losses are 2 or more is $1 - 0.135335 - 0.090224 = 0.774441$. Then

$$
\begin{array}{l}
\mathbf{E}[S] = 2(2) = 4 \\
\mathbf{E}[S \wedge 2] = 0.090224(1) + 0.774441(2) = 1.639106 \\
\mathbf{E} \left[ (S - 2)_+ \right] = 4 - 1.639106 = \boxed{2.360894} \quad \text{(B)}
\end{array}
$$

62.15. $\mathbf{E}[S] = 3(0.3(1) + 0.2(2) + 0.1(3)) = 3$

$$
\begin{array}{l}
\Pr(S = 0) = 0.4^3 = 0.064 \\
\mathbf{E}[S \wedge 1] = (1 - 0.064) = 0.936 \\
\mathbf{E} \left[ (S - 1)_+ \right] = 3 - 0.936 = \boxed{2.064} \quad \text{(C)}
\end{array}
$$

62.16. Retained claims are claims not paid by the reinsurer.

Reinsurance pays 0 unless a member of the group has claims of 3, in which case it pays 1. The probability of a claim of 3 is 0.1, so the average reinsurance payment per person is $(0.1)(1) = 0.1$, and total reinsurance claims for the group is $2(0.1) = 0.2$. The reinsurance premium is therefore $(1.1)(0.2) = 0.22$.

The dividend is 3 minus administrative expenses of $(0.2)(3) = 0.6$, reinsurance premium of 0.22, and claims, or $3 - 0.6 - 0.22$ – retained claims, or 2.18 – retained claims, but not less than 0. If retained claims are greater than 2, the dividend will be 0.

The probability of retained claims of 0 is the probability that both members have claims of 0, which is $(0.4)(0.4) = 0.16$. The probability of retained claims of 1 is the probability that one member has claims of 0 and the other has

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1199 -->

EXERCISE SOLUTIONS FOR LESSON 62
1177

claims of 1, or $2(0.4)(0.3) = 0.24$. Since reinsurance pays the amount of the claim above 2, the probability that retained claims for a member are 2 is the probability that claims are 2 or greater, or 0.3. The probability that retained claims for the group are 2 is the probability of 0 for one and 2 retained for the other, or $2(0.4)(0.3) = 0.24$, plus the probability of 1 for both, or $(0.3)(0.3) = 0.09$, so the total probability of retained claims of 2 is $0.24 + 0.09 = 0.33$. Summarizing:

|  Retained Claims | Probability | Dividend  |
| --- | --- | --- |
|  0 | 0.16 | 2.18  |
|  1 | 0.24 | 1.18  |
|  2 | 0.33 | 0.18  |

The expected value of the dividend is therefore

$$
(0.16)(2.18) + (0.24)(1.18) + (0.33)(0.18) = \boxed{0.6914} \quad (\mathbf{A})
$$

62.17. At each factory, expected repair costs are $\mathbf{E}[X] = 0.3(1) + 0.2(2) + 0.1(3) = 1$, and the limited expected value at 1 is $\mathbf{E}[X \wedge 1] = 0.6$. Therefore, insurance premium is $1.1(1 - 0.6) = 0.44$. Nonrandom profit is then $3 - 0.15(3) - 2(0.44) = 1.67$. Profits will be non-negative if

1. both factories have 0 repair cost, probability $0.4^2 = 0.16$, or
2. if one factory has non-zero repair costs and the other has 0 repair costs, probability $2(0.4)(0.6) = 0.48$.

Expected value of non-negative profit is $0.16(1.67) + 0.48(0.67) = \boxed{0.5888}$. (E)

62.18. $\mathbf{E}[S] = 4(40) = 160$. To calculate $\mathbf{E}[S \wedge 100]$ we need the probabilities of 0, 40, and 80, which are the geometric distribution's probabilities $(p_n)$ of 0, 1, and 2, which can be calculated recursively by repeated multiplication by $\beta/(1 + \beta) = 0.8$

$$
p_0 = \left(\frac{1}{1 + 4}\right) = 0.2
$$

$$
p_1 = 0.8(0.2) = 0.16
$$

$$
p_2 = 0.8(0.16) = 0.128
$$

So $\operatorname{Pr}(N > 2) = 1 - 0.2 - 0.16 - 0.128 = 0.512$.

$$
\mathbf{E}[S \wedge 100] = 0.16(40) + 0.128(80) + 0.512(100) = 67.84
$$

$$
\mathbf{E}[(S - 100)_+] = 160 - 67.84 = \boxed{92.16} \quad (\mathbf{C})
$$

62.19. Expected aggregate claims, $S$, is $\mathbf{E}[N] \cdot \mathbf{E}[X] = (1.3)(4) = 5.2$. To exceed $4(5.2) = 20.8$ there must be two claims, either one for 20 and one for 10, probability $2(0.4)(0.1)(0.2) = 0.016$, or two for 20, probability $0.4(0.1^2) = 0.004$, so the total probability is $0.016 + 0.004 = \boxed{2\%}$. (A)

62.20. We need the aggregate probabilities of 0, 1, 2. We'll calculate them directly.

$$
g_0 = e^{-2}
$$

$$
g_1 = 2e^{-2}(0.6) = 1.2e^{-2}
$$

$$
g_2 = 2e^{-2}(0.4) + 2e^{-2}(0.6^2) = 1.52e^{-2}
$$

We'll use the second method of this lesson. The average loss is $0.6 + 2(0.4) = 1.4$ so the expected value of the aggregate distribution is $1.4\lambda = 1.4(2) = 2.8$. The survival function at 0, 1, and 2 is

$$
S(0) = 1 - e^{-2} = 0.864665
$$

$$
S(1) = 0.864665 - 1.2e^{-2} = 0.702262
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1200 -->

62. AGGREGATE LOSSES—AGGREGATE DEDUCTIBLE

$$
S(2) = 0.702262 - 1.52e^{-2} = 0.496553
$$

The sum of these, which constitutes the integral of $S(x)$ from 0 to 3, is $\mathbf{E}[S \wedge 3] = 0.864665 + 0.702262 + 0.496553 = 2.063480$. Therefore, $\mathbf{E}\big[(S - 3)_+\big] = 2.8 - 2.063480 = \boxed{0.736520}$. (A)

62.21. Using $S$ for total overtime hours,

$$
\mathbf{E}[S] = 2\left[0.2(5) + 0.3(10) + 0.5(20)\right] = 28
$$

The probabilities of 0, 1, 2 projects are

$$
p_0 = \frac{1}{1 + \beta} = \frac{1}{3} \quad p_1 = \left(\frac{1}{3}\right) \left(\frac{\beta}{1 + \beta}\right) = \frac{2}{9} \quad p_2 = \left(\frac{2}{9}\right) \left(\frac{\beta}{1 + \beta}\right) = \frac{4}{27}
$$

The probabilities of 0, 5, 10 hours are

$$
\begin{array}{l}
g_0 = \frac{1}{3} \\
g_1 = \frac{2}{9}(0.2) = 0.044444 \\
g_2 = \frac{2}{9}(0.3) + \frac{4}{27}(0.2^2) = 0.072593 \\
\end{array}
$$

The survival function of $S$ is $\frac{2}{3}$ on $[0, 5)$, $\frac{2}{3} - 0.044444 = 0.622222$ on $[5, 10)$, and $0.622222 - 0.072593 = 0.549629$ on $[10, 15)$. Integrating $S_S(x)$ from 0 to 15, we get

$$
\mathbf{E}[S \wedge 15] = 5\left(\frac{2}{3} + 0.622222 + 0.549629\right) = 9.1926
$$

Therefore $\mathbf{E}[S] - \mathbf{E}[S \wedge 15] = 28 - 9.1926 = \boxed{18.8074}$. (B)

62.22. Let $S$ be aggregate losses, and as usual $N$ will be claim counts and $X$ claim amounts.

$$
\begin{array}{l}
\mathbf{E}[S] = \mathbf{E}[N] \mathbf{E}[X] = 5((0.6)5 + (0.4)k) = 15 + 2k \\
\mathbf{E}[S \wedge 5] = 5(1 - e^{-5}) \\
\end{array}
$$

because with a limit of 5, $S \wedge 5$ is 0 when there are no claims, otherwise it is 5, and the probability of no claims is $e^{-5}$. We are given $\mathbf{E}[S] - \mathbf{E}[S \wedge 5] = 28.03$.

$$
\begin{array}{l}
15 + 2k - 5(1 - e^{-5}) = 28.03 \\
10 + 5e^{-5} + 2k = 28.03 \\
10.03 + 2k = 28.03 \\
k = \boxed{9} \quad \text{(D)} \\
\end{array}
$$

# Quiz Solutions

62-1. We'll use the second method.

$$
\begin{array}{l}
\mathbf{E}[S] = (0.3 + 0.1(2) + 0.1(3))(0.2(100) + 0.4(200) + 0.3(300) + 0.1(400)) = (0.8)(230) = 184 \\
g_0 = 0.5 \quad S_S(0) = 0.5 \\
g_{100} = (0.3)(0.2) = 0.06 \quad S_S(100) = 0.5 - 0.06 = 0.44 \\
\mathbf{E}[S \wedge 200] = (100)(0.5) + (100)(0.44) = 94 \\
\mathbf{E}[(S - 200)_+] = 184 - 94 = 90 \\
\end{array}
$$

The stop-loss reinsurance premium is $1.5(90) = \boxed{135}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1201 -->

# Part XII

# Parametric Estimation



<!-- page 1202 -->

^{}[]
