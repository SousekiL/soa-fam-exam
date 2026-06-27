<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 19 Annuities: Discrete, Expectation -->



<!-- page 413 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 19

## Annuities: Discrete, Expectation

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 5.4,5.6–5.9

You have learned about annuities in the Financial Mathematics course. There are annuities-immediate, whose present value is

$$
a_{m} = \frac{1 - v^{n}}{i}
$$

and annuities-due, whose present value is

$$
\bar{a}_{m} = \frac{1 - v^{n}}{d}
$$

We will call these annuities certain annuities. The annuities we deal with in this course are life annuities. When we say "annuity" with no modifier, we mean a life annuity, not a certain annuity. A life annuity pays only while the annuitant is alive.

## 19.1 Annuities-due

We begin with life annuities-due. We cover annuities-due before we cover annuities-immediate because

1. They arise more frequently, because payments for insurance contracts are payable at the beginning of each period.
2. They have nicer mathematical relationships to insurances.

Timelines may be helpful in understanding the payment patterns of annuities. With life annuities, payments may or may not be certain, and we need some way to distinguish. The conventions used for the timelines in this lesson are given in Table 19.1.

Let's describe the standard life annuities, the ones that pay 1 per year. For each one, we'll show a timeline and an IAN symbol. In general, the IAN symbol will have an $a$ and a subscript with the age of the annuitant and possibly an angle to indicate the duration of the annuity.

## Whole life annuities

A standard whole life annuity-due pays 1 per year at the beginning of every year the annuitant is alive. The expected present value of a whole life annuity-due is denoted by $\bar{a}_x$. Here is a timeline:

Table 19.1: Conventions used in timelines in this lesson

- Payments are preceded by a dollar sign.
- Payments are only made if the annuitant is alive, unless the payment is in boldface in which case it is certain.
- An arrow at the right indicates payments continue forever, as long as the annuitant is alive.
- A circle instead of a tick mark indicates the valuation date.
- The numbers on the bottom are either durations or ages. They are ages if they have $x$ in them.



<!-- page 414 -->

19. ANNUITIES: DISCRETE, EXPECTATION

![img-0.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p414-i0-img-0.jpeg)

The present value of a whole life annuity-due is  $\bar{a}_{\overline{K_x + 1}}$ , where  $K_{x}$  is curtate lifetime. Although  $\bar{a}_{\overline{K_x + 1}}$  is a certain annuity, its period is a random variable, so it is a random variable as well. Using the formula for a certain annuity-due:

$$
\bar {a} _ {\overline {{K _ {x} + 1}}} = \frac {1 - v ^ {K _ {x} + 1}}{d},
$$

and  $v^{K_x + 1}$  is a whole life insurance payable at the end of the year of death. Taking the expected values of both sides yields the very important formulas

![img-1.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p414-i1-img-1.jpeg)

# Temporary life annuities

A standard  $n$ -year temporary life annuity-due pays 1 per year at the beginning of the first  $n$  years, with the last payment at time  $n - 1$ , if the annuitant is alive. The expected present value of an  $n$ -year temporary life annuity-due is denoted by  $\bar{a}_{x:\mathfrak{m}}$ . Here is a timeline:

![img-2.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p414-i2-img-2.jpeg)

The present value of an  $n$ -year temporary life annuity-due is

$$
\bar {a} _ {\overline {{K _ {x} + 1}}} = \frac {1 - v ^ {K _ {x} + 1}}{d} \quad K _ {x} \leq n - 1
$$

$$
\bar {a} _ {\mathfrak {m}} = \frac {1 - v ^ {n}}{d} \quad K _ {x} \geq n
$$

and the expected present value is denoted by  $\bar{a}_{x:\mathfrak{m}}$ . Since  $v^{\min(K_x + 1, n)}$  is the present value of an  $n$ -year endowment insurance, we have the following formulas after taking present values:

$$
\bar {a} _ {x: \mathfrak {m}} = \frac {1 - A _ {x : \mathfrak {m}}}{d} \tag {19.3}
$$

$$
A _ {x: \mathfrak {m}} = 1 - d \bar {a} _ {x: \mathfrak {m}} \tag {19.4}
$$

# Deferred whole life annuities

A standard  $n$ -year deferred whole life annuity-due pays 1 per year starting at  $n$  if the annuitant is alive. The expected present value is denoted by  $_{n} \bar{a}_{x}$ . Here is a timeline:

![img-3.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p414-i3-img-3.jpeg)

The present value of an  $n$ -year deferred whole life annuity-due is

$$
0 \quad K _ {x} \leq n - 1 \tag {19.5}
$$

$$
\bar {a} _ {\overline {{K _ {x} + 1}}} - \bar {a} _ {\mathfrak {m}} = \frac {v ^ {n} - v ^ {K _ {x} + 1}}{d} \quad K _ {x} \geq n \tag {19.6}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 415 -->

19.1. ANNUITIES-DUE
393

# Certain-and-life annuities

A standard $n$-year certain-and-life annuity-due pays 1 per year at the beginning of the first $n$ years regardless of whether the annuitant is alive, and after that (starting at time $n$) 1 per year if the annuitant is alive. The expected present value is denoted by $\tilde{a}_{\overline{x:\overline{m}}}$. Here is a timeline:

![img-4.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p415-i0-img-4.jpeg)

An $n$-year certain-and-life annuity-due has present value

$$
\tilde{a}_{\overline{m}} = \frac{1 - v^n}{d} \quad K_x \leq n - 1 \tag{19.7}
$$

$$
\tilde{a}_{\overline{K_x + 1}} = \frac{1 - v^{K_x + 1}}{d} \quad K_x \geq n \tag{19.8}
$$

A summary of the annuities that we've discussed, plus deferred temporary life annuities, is in Table 19.2.

Table 19.2: Actuarial notation for standard types of annuity-due

|  Name | Annual payment at time k | Present value | Symbol for expected present value  |
| --- | --- | --- | --- |
|  Whole life annuity | 1 0 ≤ k ≤ K_x | $\tilde{a}_{\overline{K_x + 1}}$ | $\tilde{a}_x$  |
|  Temporary life annuity | 1 0 ≤ k ≤ min(K_x, n - 1) | $\tilde{a}_{\overline{K_x + 1}} \cdot K_x < n$ | $\tilde{a}_{x:\overline{m}}$  |
|   |  0 k > min(K_x, n - 1) | $\tilde{a}_{\overline{m}} \cdot K_x \geq n$  |   |
|  Deferred life annuity | 0 0 ≤ k < n or k > K_x | 0 $\cdot K_x < n$ | $n|\tilde{a}_x$  |
|   |  1 n ≤ k ≤ K_x | $\tilde{a}_{\overline{K_x + 1}} - \tilde{a}_{\overline{m}} \cdot K_x \geq n$  |   |
|  Deferred temporary life annuity | 0 0 ≤ k < n | 0 $\cdot K_x < n$ | $n|\tilde{a}_{x:\overline{m}}$  |
|   |  1 n ≤ k < min(n + m, K_x + 1) | $\tilde{a}_{\overline{K_x + 1}} - \tilde{a}_{\overline{m}} \cdot n \leq K_x < n + m$  |   |
|   |  0 k ≥ min(n + m, K_x + 1) | $\tilde{a}_{\overline{n + m}} - \tilde{a}_{\overline{m}} \cdot K_x \geq n + m$  |   |
|  Certain-and-life annuity | 1 0 ≤ k < max(K_x + 1, n) | $\tilde{a}_{\overline{m}} \cdot K_x < n$ | $\tilde{a}_{x:\overline{m}}$  |
|   |  0 k ≥ max(K_x + 1, n) | $\tilde{a}_{\overline{K_x + 1}} \cdot K_x \geq n$  |   |

As for insurance, traditional actuarial notation is available only for the expected present value, not for the random variable itself. The random variable for the present value is usually denoted by $Y$, just as it was denoted by $Z$ for insurance. Professor Crofts introduced the following notation: the present value random variable for an annuity by $Y$ has the same decorations as the corresponding expected value. For example, $Y_{40:\overline{50}}$ is the present value random variable for a 20-year temporary life annuity on (40). While this notation can be useful, it is not standard actuarial notation, and is not used by Actuarial Mathematics for Life Contingent Risks, so it will not appear on the exam. We will rarely use this $Y$ notation.

There are several relationships between the standard annuities and their expected present values.

An $n$-year certain-and-life annuity equals an $n$-year certain annuity plus an $n$-year deferred annuity.

$$
\tilde{a}_{\overline{x:\overline{m}}} = \tilde{a}_{\overline{m}} + n|\tilde{a}_x \tag{19.9}
$$

An $n$-year deferred annuity is a pure endowment times a whole life annuity on someone $n$ years older.

$$
n|\tilde{a}_x = n E_x \tilde{a}_{x+n} \tag{19.10}
$$

A whole life annuity is the sum of an $n$-year temporary annuity plus an $n$-year deferred annuity.

$$
\tilde{a}_x = \tilde{a}_{x:\overline{m}} + n|\tilde{a}_x \tag{19.11}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 416 -->

19. ANNUITIES: DISCRETE, EXPECTATION

An $n$-year temporary annuity is a whole life annuity minus an $n$-year deferred annuity.

$$
\bar{a}_{x: \mathfrak{m}} = \bar{a}_{x} - {}_{n}E_{x} \bar{a}_{x + n} \tag{19.12}
$$

Let's now discuss how to evaluate expected present values of life annuities. The definition of expected value is that the expected value of the annuity is the sum of the products of the probability of living a certain number of years times the present value of the amount paid if the annuitant lives exactly that long. In the case of an $n$-year temporary life annuity-due, for $k < n$, the probability of living $k - 1$ full years but not $k$ full years is $_{k-1}p_x q_{x+k-1}$, and if the annuitant lives that long, we pay $\bar{a}_{\overline{k}]}$. The remaining possibility is that the annuitant lives $n$ years or longer, and then we pay $\bar{a}_{\overline{m}}$. So the expected present value is

$$
\bar{a}_{x: \mathfrak{m}} = \sum_{k = 1}^{n} \bar{a}_{\overline{k}] k - 1} p_{x} q_{x + k - 1} + \bar{a}_{\overline{m} n} p_{x}
$$

For an annuity-due, the annuitant gets $\bar{a}_{\overline{m}}$ after surviving $n - 1$ years, so the formula's sum can be reduced by one term:

$$
\bar{a}_{x: \mathfrak{m}} = \sum_{k = 1}^{n - 1} \bar{a}_{\overline{k}] k - 1} p_{x} q_{x + k - 1} + \bar{a}_{\overline{m} n - 1} p_{x} \tag{19.13}
$$

EXAMPLE 19A You are given the following information regarding mortality rates and present values of annuities-due certain:

|  k | k|qx | $\bar{a}_{\overline{k+1}}$  |
| --- | --- | --- | --- |
|  0 | 0.10 | 1  |
|  1 | 0.15 | 1.92  |
|  2 | 0.20 | 2.75  |
|  3 | 0.25 | 3.45  |

Calculate $\bar{a}_{x:\overline{3}]}$.

SOLUTION: The probabilities of death in each of the first two years is given in the second column of the table, since $k|q_x = k p_x q_{x+k}$. The probability of survival for 2 years is $2p_x = 1 - 0.10 - 0.15 = 0.75$. Using formula (19.13), the expected present value of the 3-year temporary life annuity is

$$
\bar{a}_{x: \overline{3}]} = 0.10(1) + 0.15(1.92) + 0.75(2.75) = \boxed{2.4505}
$$

It is rare that you will use formula (19.13). You will more commonly use the alternative technique for calculating the expected present value of an annuity. The alternative formula for an $n$-year temporary life annuity-due is

$$
\bar{a}_{x: \mathfrak{m}} = \sum_{k = 0}^{n - 1} v^{k} {}_{k} p_{x} \tag{19.14}
$$

The proof of this formula is in exercise 19.1(b).

More generally, if $b_{k}$ is the payment at time $k$, the beginning of year $k + 1$, and $Y$ is the present value random variable, the formula is

$$
\mathbf{E}[Y] = \sum_{k = 0}^{\infty} b_{k} v^{k} {}_{k} p_{x}
$$

For example, for an $n$-year deferred whole life annuity-due,

$$
{}_{n|} \bar{a}_{x} = \sum_{k = n}^{\infty} v^{k} {}_{k} p_{x}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 417 -->

19.2. ANNUITIES-IMMEDIATE

EXAMPLE 19B You are given the following mortality rates:

|  x | qx  |
| --- | --- |
|  75 | 0.01  |
|  76 | 0.02  |
|  77 | 0.04  |

$i = 0.05$

Calculate  $\bar{a}_{75:51}$

SOLUTION: Using equation (19.14)

$$
\bar {a} _ {7 5: 5 1} = 1 + \frac {0 . 9 9}{1 . 0 5} + \frac {(0 . 9 9) (0 . 9 8)}{1 . 0 5 ^ {2}} = \boxed {2. 8 2 2 9}
$$

EXAMPLE 19C Mortality follows the Standard Ultimate Life Table. The interest rate is  $i = 0.05$ .

Calculate  $\bar{a}_{35:501}$

SOLUTION: We express the temporary life annuity as a whole life annuity minus a deferred life annuity. We look up in the Standard Ultimate Life Table the two values  $\bar{a}_{35} = 18.9728$  and  $\bar{a}_{65} = 13.5498$ .

$$
\begin{array}{l} \bar {a} _ {3 5: 5 0 1} = \bar {a} _ {3 5} - 3 0 1 \bar {a} _ {3 5} \\ = 1 8. 9 7 2 8 - _ {3 0} E _ {3 5} \bar {a} _ {6 5} \\ \end{array}
$$

As usual, we express  $_{30}E_{35} = _{10}E_{35}_{20}E_{45}$ .

$$
\begin{array}{l} { } _ { 3 0 } E _ { 3 5 } = ( 0 . 6 1 0 6 9 ) ( 0 . 3 5 9 9 4 ) = 0 . 2 1 9 8 1 \\ \bar {a} _ {3 5: 5 0 1} = 1 8. 9 7 2 8 - (0. 2 1 9 8 1) (1 3. 5 4 9 8) = \boxed {1 5. 9 9 4 4} \\ \end{array}
$$

# 19.2 Annuities-immediate

A whole life annuity-immediate makes a payment at the end of each year if the annuitant is alive at that time. The IAN symbol for an annuity-immediate is the same as for the corresponding annuity-due without the double-dot on the  $a$ .

# Whole life annuities

A standard annual whole life annuity-immediate pays 1 per year at the end of each year as long as the annuitant is alive at the end of the year. The expected present value is denoted by  $a_{x}$ . Here is a timeline:

$a_{x}$

![img-5.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p417-i0-img-5.jpeg)

Letting  $K_{x}$  be curtate lifetime, the present value of a standard whole life annuity-immediate is

$$
a _ {\overline {{K _ {x}}} |} = \frac {1 - v ^ {K _ {x}}}{i}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 418 -->

19. ANNUITIES: DISCRETE, EXPECTATION

This annuity is not as easy to express in terms of insurance as an annuity-due is, because $v^{K_x}$ is nothing special. We would have to multiply the equation by $v$ to get $v^{K_x + 1}$, a whole life insurance. Then taking expected values:

$$
\begin{array}{l}
v a _ {x} = \frac {v - A _ {x}}{i} \\
a _ {x} = \frac {1 - (1 + i) A _ {x}}{i} \\
A _ {x} = \frac {1 - i a _ {x}}{1 + i} \\
\end{array}
$$

Notice that the only difference between a whole-life annuity-due and a whole-life annuity-immediate is the initial payment of 1. In other words, $a_{x} = \bar{a}_{x} - 1$. Rather than memorizing these formulas, use $a_{x} = \bar{a}_{x} - 1$ to convert an annuity-immediate into an annuity-due, then use the easier annuity-due formulas.

## Temporary life annuities

An $n$-year temporary life annuity-immediate pays 1 per year at the end of each year with the first payment at time 1 and the last payment at time $n$ if the annuitant is alive at the time of payment. Its expected present value is denoted by $a_{x:\mathfrak{m}}$. Here is a timeline:

![img-6.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p418-i0-img-6.jpeg)

To relate it to insurance, start with the insurance relationship for temporary life annuities-due, equation (19.3):

$$
\bar {a} _ {x: \mathfrak {m}} = \frac {1 - A _ {x : \mathfrak {m}}}{d}
$$

The difference between an $n$-year temporary life annuity-immediate and an $n$-year temporary life annuity-due is that the former does not pay at time 0 and makes an additional payment at time $n$ if the annuitant is alive then. So $\bar{a}_{x:\mathfrak{m}} = a_{x:\mathfrak{m}} + 1 - {}_nE_x$.

$$
\begin{array}{l}
a _ {x: \mathfrak {m}} + 1 - {}_n E _ {x} = \frac {(1 + i) - (1 + i) A _ {x : \mathfrak {m}}}{i} \\
a _ {x: \mathfrak {m}} = \frac {1 - (1 + i) A _ {x : \mathfrak {m}} + i {}_n E _ {x}}{i} \\
= \frac {1 - A _ {x : \mathfrak {m}} - i A _ {x : \mathfrak {m}} ^ {1}}{i} \\
\end{array}
$$

or

$$
1 = i a _ {x: \mathfrak {m}} + A _ {x: \mathfrak {m}} + i A _ {x: \mathfrak {m}} ^ {1} \quad (*)
$$

The interpretation of this is: the value of 1 right now is equal to interest on 1 at the end of the year if alive at that point for the next $n$ years, plus the return of 1 with interest for that year if death occurs before the end of year $n$, plus the return of 1 only if $(x)$ lives $n$ years. There is no need to add interest if $(x)$ lives for $n$ years, since the annuity already pays interest for year $n$ in that case. Another way of putting it is that the right side pays $i$ at the end of each year if alive and up to year $n - 1$, plus $1 + i$ at the end of the earliest of the year of death and $n$ years.

Rather than memorizing this formula, you're probably better off translating the annuity-due formula as needed.

A useful formula to relate an $n$-year term insurance to annuities-due and immediate is

$$
A _ {x: \mathfrak {m}} ^ {1} = v \bar {a} _ {x: \mathfrak {m}} - a _ {x: \mathfrak {m}} \tag {19.15}
$$

In other words, an insurance pays 1 at the end of the year if the insured is alive at the beginning of the year and not alive at the end of the year.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 419 -->

19.2. ANNUITIES-IMMEDIATE
397

# Deferred whole life annuities

An $n$-year deferred whole life annuity-immediate makes payments starting at time $n + 1$ if the annuitant is alive. Its expected present value is denoted by $n|a_x$. Here is a timeline:

![img-7.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p419-i0-img-7.jpeg)

# Certain-and-life annuities

An $n$-year certain-and-life annuity-immediate makes certain payments from time 1 to time $n$ and then starting at time $n + 1$ payments contingent on the annuitant being alive. Its expected present value is denoted by $a_{\overline{x:\overline{m}}}$. Here is a timeline:

![img-8.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p419-i1-img-8.jpeg)

Here are some relationships between annuities-due and annuities-immediate. Some were already mentioned above.

$$
\bar{a}_x = a_x + 1 \tag{19.16}
$$

$$
\bar{a}_{x:\overline{m}} = a_{x:\overline{n-1}} + 1 \tag{19.17}
$$

$$
\bar{a}_{x:\overline{m}} = a_{x:\overline{m}} + 1 - {}_nE_x \tag{19.18}
$$

$$
{}_n|\bar{a}_x = {}_n|a_x + {}_nE_x \tag{19.19}
$$

You should be able to reason these relationships out.

## EXAMPLE 19D ☑ You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate $a_{65:\overline{50}}$.

## SOLUTION: The SULT provides annuities-due. To get this annuity-immediate, use

$$
a_{65:\overline{50}} = \bar{a}_{65:\overline{51}} - 1
$$

We'll calculate $21E_{65} = 20E_{65}(1 - q_{85})/1.05$.

$$
\begin{array}{l}
21E_{65} = (0.24381)(1 - 0.05766)/1.05 = 0.21881 \\
a_{65:\overline{50}} = \bar{a}_{65} - 21E_{65}\bar{a}_{86} - 1 \\
= 13.5498 - 0.21881(6.4619) - 1 = \boxed{11.1359}
\end{array}
$$

More easily, you may calculate $a_{65:\overline{50}} = \bar{a}_{65:\overline{50}} - 1 + 20E_{65}$, and $\bar{a}_{65:\overline{50}}$ is in the tables.

$$
\bar{a}_{65:\overline{50}} = 11.8920
$$

$$
a_{65:\overline{50}} = 11.8920 - 1 + 0.24381 = \boxed{11.1358}
$$

The slight difference in answers is because of rounding in the SULT.

## EXAMPLE 19E ☑ You are given:

i) $a_{40:\overline{100}} = 6.7$
ii) $A_{40:\overline{100}}^1 = 0.1$
iii) $d = 0.06$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 420 -->

19. ANNUITIES: DISCRETE, EXPECTATION

Calculate $_{10}E_{40}$.

SOLUTION: We have $\bar{a}_{40:\overline{101}} = 6.7 + 1 - {}_{10}E_{40}$, so

$$
A_{40:\overline{101}} = 1 - 0.06(7.7 - {}_{10}E_{40}) = 0.538 + 0.06 {}_{10}E_{40}
$$

The other equation we have is $A_{40:\overline{101}} = A_{40:\overline{101}}^{1} + {}_{10}E_{40}$:

$$
A_{40:\overline{101}} = 0.1 + {}_{10}E_{40}
$$

Substituting that into the previous equation,

$$
\begin{array}{l}
0.1 + {}_{10}E_{40} = 0.538 + 0.06 {}_{10}E_{40} \\
{}_{10}E_{40} = \frac{0.438}{0.94} = \boxed{0.46596}
\end{array}
$$

The direct way to calculate the expected value of an annuity-immediate is to add up the payments times their probabilities:

$$
a_{x:\overline{m}} = \sum_{t=1}^{n} v^{t} {}_{t}p_{x}
$$

This formula can be generalized to any series of payments $b_{t}$; the sum then becomes

$$
\sum_{t=1}^{n} b_{t} v^{t} {}_{t}p_{x}
$$

![img-9.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p420-i0-img-9.jpeg)

Quiz 19-1 You are given:

i) $\mu_{x + t} = 1 / (50 - t), t < 50$
ii) $i = 0.05$

Calculate $a_{x}$.

# 19.3 1/mthly annuities

A unit $1/m$thly annuity makes a payment of $1/m$ at the beginning (for due) or end (for immediate) of each $1/m$ years. Most retirement annuities make monthly payments, so $1/12$thly annuities are common.

Actuarial notation has a superscript $(m)$ on the $a$ or $\bar{a}$ to indicate an $1/m$thly annuity.

For a whole life $1/m$thly annuity-due, the expected value can be calculated as

$$
\bar{a}_{x}^{(m)} = \sum_{k=0}^{\infty} \frac{1}{m} v^{k/m} {}_{k/m}p_{x}
$$

For the corresponding annuity-immediate, start the sum at $k = 1$. For $n$-year temporary annuities, stop the sum at $nm - 1$ for an annuity-due or at $nm$ for an annuity immediate. ($m$ is always an integer.)

Formulas (19.1) and (19.2) translate into

$$
\begin{array}{l}
\bar{a}_{x}^{(m)} = \frac{1 - A_{x}^{(m)}}{d^{(m)}} \\
A_{x}^{(m)} = 1 - d^{(m)} \bar{a}_{x}^{(m)}
\end{array}
$$

The translation of formulas (19.3) and (19.4) is left to the reader.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 421 -->

19.3. 1/mTHLY ANNUITIES
399

EXAMPLE 19F For a life currently age 40, you are given:
i) $Y$ is the present value random variable for an annuity that pays 100 every six months, starting immediately.
ii) $\mu_{40 + t} = 0.005, t > 0$
iii) $\delta = 0.07$

Calculate E[Y].

SOLUTION:
$$
\begin{array}{l}
\bar{a}_{40}^{(2)} = \sum_{k=0}^{\infty} \frac{1}{2} e^{-0.07k/2} e^{-0.005k/2} \\
= \frac{1}{2(1 - e^{-0.0375})} = 13.5849
\end{array}
$$

The answer is 200(13.5849) = 2716.98.

Table 19.3: Summary of annuity expected value formulas

|  Relationships between annuities and insurances  |   |
| --- | --- |
|  $\bar{a}_x = \frac{1 - A_x}{d}$ | (19.1)  |
|  $A_x = 1 - d\bar{a}_x$ | (19.2)  |
|  $\bar{a}_{x:\overline{m}} = \frac{1 - A_{x:\overline{m}}}{d}$ | (19.3)  |
|  $A_{x:\overline{m}} = 1 - d\bar{a}_{x:\overline{m}}$ | (19.4)  |
|  $A_{x:\overline{m}}^1 = v\bar{a}_{x:\overline{m}} - a_{x:\overline{m}}$ | (19.15)  |
|  Relationships between annuities-due  |   |
|  $\bar{a}_{x:\overline{m}} = \bar{a}_{\overline{m}} + n|\bar{a}_x$ | (19.9)  |
|  $\bar{a}_{x:\overline{m}} = \bar{a}_x - nE_x\bar{a}_{x+n}$ | (19.12)  |
|  $n|\bar{a}_x = nE_x\bar{a}_{x+n}$ | (19.10)  |
|  $\bar{a}_x = \bar{a}_{x:\overline{m}} + n|\bar{a}_x$ | (19.11)  |
|  Relationships between annuities-due and annuities-immediate  |   |
|  $\bar{a}_x = a_x + 1$ | (19.16)  |
|  $\bar{a}_{x:\overline{m}} = a_{x:\overline{n-1}} + 1$ | (19.17)  |
|  $\bar{a}_{x:\overline{m}} = a_{x:\overline{m}} + 1 - nE_x$ | (19.18)  |
|  $n|\bar{a}_x = n|a_x + nE_x$ | (19.19)  |
|  Other annuity formulas  |   |
|  $\bar{a}_{x:\overline{m}} = \sum_{k=1}^{n-1} \bar{a}_{\overline{k}| k-1} p_x q_{x+k-1} + \bar{a}_{\overline{m} n-1} p_x$ | (19.13)  |
|  $\bar{a}_{x:\overline{m}} = \sum_{k=0}^{n-1} v^k k p_x$ | (19.14)  |

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 422 -->

19. ANNUITIES: DISCRETE, EXPECTATION

# Exercises

19.1. [150-S88:A1](4 points) The actuarial present value of a life annuity can be calculated using the definition of expected value or using an alternative formula.

(a) Describe the steps used in applying each technique.
(b) For a discrete life annuity-due of 1 issued to  $(x)$ :

i) Define the actuarial present value using both techniques; and
ii) Demonstrate that the two definitions are equivalent.

19.2. [150-F89:1] You are given:

|  k | a̅E̅l | k-1|q̅x  |
| --- | --- | --- | --- |
|  1 | 1.00 | 0.33  |
|  2 | 1.93 | 0.24  |
|  3 | 2.80 | 0.16  |
|  4 | 3.62 | 0.11  |

Calculate  $\bar{a}_{x:\overline{4} l}$

(A) 1.6

(B) 1.8

(C) 2.0

(D) 2.2

(E) 2.4

19.3. [3-S00:5] An insurance company has agreed to make payments to a worker age  $x$  who was injured at work.

i) The payments are 150,000 per year, paid annually, starting immediately and continuing for the remainder of the worker's life.
ii) After the first 500,000 is paid by the insurance company, the remainder will be paid by a reinsurance company.

iii)  $p_x = \begin{cases} 0.7^t, &amp; 0 \leq t \leq 5.5 \\ 0, &amp; 5.5 < t \end{cases}$

iv)  $i = 0.05$

Calculate the expected present value of the payments to be made by the reinsurer.

(A) Less than 50,000
(B) At least 50,000, but less than 100,000
(C) At least 100,000, but less than 150,000
(D) At least 150,000, but less than 200,000
(E) At least 200,000

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 423 -->

EXERCISES FOR LESSON 19
401

19.4. [CAS3-S04:12] You are given the following:

- The probability that a newborn lives to be 25 is 70%
- The probability that a newborn lives to be 35 is 50%
- The following annuities—due each have an expected present value equal to 60,000:
- a life annuity—due of 7,500 on (25)
- a life annuity—due of 12,300 on (35)
- a life annuity—due of 9,400 on (25) that makes at most 10 payments

What is the interest rate?

(A) 8.0%
(B) 8.1%
(C) 8.2%
(D) 8.3%
(E) 8.4%

19.5. [CAS4A-F96:7] (2 points) A life, age 65, is subject to mortality as described in the following excerpt from a 3-year select-and-ultimate table:

|  x | l[x] | l[x]+1 | l[x]+2 | lx+3  |
| --- | --- | --- | --- | --- |
|  65 | 5,000 | 4,750 | 4,500 | 4,200  |
|  66 | 4,800 | 4,550 | 4,250 | 3,800  |
|  67 | 4,600 | 4,275 | 3,900 | 3,300  |
|  68 | 4,300 | 4,000 | 3,500 | 2,800  |

For some interest rate $i$, the expected present value of a 2-year temporary life annuity—immediate for this life equals the expected present value of a 2-year deferred, 3-year temporary life annuity—immediate for the same life.

Determine the range in which the interest rate, $i$, lies.

(A) Less than 7%
(B) At least 7%, but less than 8%
(C) At least 8%, but less than 9%
(D) At least 9%, but less than 10%
(E) At least 10%

19.6. The number of full years of future lifetime of $(x)$ has the following distribution:

|  Full years of future lifetime | Probability  |
| --- | --- |
|  0 | 0.1  |
|  1 | 0.1  |
|  2 | 0.2  |
|  3 | 0.2  |
|  4 | 0.4  |

$i = 0.03$

Calculate $a_{\frac{x - 3}{x}}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 424 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.7. [CAS4A-F97:21] (2 points) Two lives, ages 50 and 51, were selected at their current ages and are subject to mortality as described in the following excerpt from a 3-year select and ultimate mortality table:

|  x | l[x] | l[x]+1 | l[x]+2 | lx+3  |
| --- | --- | --- | --- | --- |
|  50 | 5,000 | 4,750 | 4,500 | 4,200  |
|  51 | 4,700 | 4,400 | 4,100 | 3,775  |
|  52 | 4,325 | 4,000 | 3,675 | 3,350  |
|  53 | 3,600 | 3,275 | 2,950 | 2,625  |

For some annual interest rate  $i$ , the expected present value of a 1-year deferred, 2-year temporary life annuity-immmediate for the life age 50 equals the expected present value of a 2-year deferred, 3-year temporary annuity-immmediate for the life age 51.

Determine the annual rate of interest,  $i$ .

(A) Less than  $12.0\%$
(B) At least  $12.0\%$ , but less than  $12.5\%$
(C) At least  $12.5\%$ , but less than  $13.0\%$
(D) At least  $13.0\%$ , but less than  $13.5\%$
(E) At least  $13.5\%$

19.8. [CAS4-F82:25] An annuity of 1, issued at age 35, is payable at the beginning of each year until age 65. The annuity payments are certain for the first 15 years.

You are given:

$\bar{a}_{151} = 11.94$ $\bar{a}_{35:151} = 11.62$ $\bar{a}_{35} = 21.02$

$\bar{a}_{501} = 19.60$ $\bar{a}_{35:501} = 18.13$ $\bar{a}_{50} = 15.66$

$\bar{a}_{65} = 9.65$

Calculate the present value of the annuity.

(A) Less than 18.00
(B) At least 18.00, but less than 18.50
(C) At least 18.50, but less than 19.00
(D) At least 19.00, but less than 19.50
(E) At least 19.50

19.9. [CAS4A-F98:18] (2 points) Mortality follows the Standard Ultimate Life Table.  $i = 0.05$

Determine  $\bar{a}_{\overline{65:101}}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 425 -->

EXERCISES FOR LESSON 19
403

19.10. [CAS4A-S97:2] (2 points) John (age (x)) and Paul (age (y)) are coworkers who are injured in a common occurrence. John's first-year medical expenses are $200,000, with subsequent years' expenses increased by 12% annual inflation. Paul's first-year indemnity payment is $50,000, with subsequent years' payments increased by 7% annual inflation. Their expected mortality is described in the following table:

|  Expected Mortality for:  |   |   |
| --- | --- | --- |
|  t | John
l_{x+t} | Paul
l_{y+t}  |
|  0 | 1,000 | 1,000  |
|  1 | 800 | 900  |
|  2 | 700 | 800  |
|  3 | 600 | 650  |
|  4 | 450 | 500  |

John receives no indemnity payments and Paul receives no medical benefits. Payments are made at the end of each year the claimant survives.

Determine the insurer's expected total payment at the end of the third year after the accident (t = 3).

(A) Less than $175,000
(B) At least $175,000, but less than $190,000
(C) At least $190,000, but less than $205,000
(D) At least $205,000, but less than $220,000
(E) At least $220,000

19.11. For a 10-year deferred annuity-due on (55), you are given

i) Survival time is uniformly distributed with limiting age 110.
ii) i = 0.

Calculate the expected present value of the annuity.

The following exercise is probably too theoretical for a modern exam, and may be skipped.

19.12. [150-F97:6] You are given:

i) G denotes the value of the integral expression for $\tilde{a}_{x:\overline{m}}$ using the formula that has $p_x$ in the integral, evaluated by a trapezoidal approximation using a single trapezoid over each year of age.
ii) H denotes the exact value of $a_{x:\overline{m}}$, evaluated by the same interest and mortality as used to determine G.

Determine $\lim_{n\to \infty}|G - H|$.

(A) 0
(B) $\frac{1}{2}$
(C) $i - \delta$
(D) $\frac{i}{2\delta}$
(E) $\frac{i}{\delta}$

19.13. [CAS4A-S99:18] (2 points) Mike is 30 years old. Beginning one year from today, he will receive $5,000 annually for as long as he lives.

$p_x = k$ for all $x$.

The present value of the annuity is $22,500. Using i = 0.10, calculate k

(A) Less than 0.800
(B) At least 0.800, but less than 0.825
(C) At least 0.825, but less than 0.850
(D) At least 0.850, but less than 0.875
(E) At least 0.875

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 426 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.14. [CAS4A-F93:3] (2 points) You are given the following insurance and annuity options for a single insured:

1. 10-year pure endowment insurance of 1.
2. Whole life annuity immediate with annual payments of 1.
3. Whole life annuity due with annual payments of 1.
4. 10-year temporary life annuity immediate with annual payments of 1.

Rank the expected present value of each option from the largest to the smallest.

(A) $4. > 3. > 2. > 1.$
(B) $3. > 2. > 1. > 4.$
(C) $2. > 4. > 3. > 1.$
(D) $2. > 3. > 4. > 1.$
(E) $3. > 2. > 4. > 1.$

19.15. [CAS3-F04:1] A special 30-year annuity-due on a person age 30 pays 10 for the first 10 years, 20 for the next 10 years and 30 for the last 10 years.

Given:

- $20E_{30} = m$
- $\bar{a}_{30:101} = u$
- $\bar{a}_{30:301} = v$
- $\bar{a}_{50:101} = w$

Which of the following represents the expected present value of this annuity?

(A) $20v + 10w(1 - m)$
(B) $10u + 20v + 10w$
(C) $10u + 20v + 10mw$
(D) $-10u + 20v + 10mw$
(E) $-20u + 20v + 10w$

19.16. [CAS4-S87:18] (2 points) Which of the following is equal to

$$
\frac {n ] \bar {a} _ {x - n}}{n E _ {x - n}} - \bar {a} _ {x: \pi 1} - a _ {x + n n} E _ {x}?
$$

(A) $-nE_{x}$
(B) $nE_{x}$
(C) $n + 1E_{x}$
(D) $-n + 1E_{x}$
(E) The correct answer is not given by (A), (B), (C), or (D).

19.17. [150-F96:4] Which of the following is equivalent to:

$$
i a _ {x: \pi 1} + (1 + i) A _ {x: \pi 1} - 1?
$$

(A) 0
(B) $i_nE_x$
(C) $i$
(D) $nE_x$
(E) 1

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 427 -->

EXERCISES FOR LESSON 19
405

19.18. [4-F86:27] Simplify

$$
\left(\sum_{k=1}^{n-1} (1 - v^{k+1})_k p_x q_{x+k}\right) + d_n p_x \bar{a}_\pi.
$$

(A) $d\bar{a}_{x;\pi}$
(B) $d\bar{a}_{x;\pi - q_x}$
(C) $d\bar{a}_{x;\pi} + v q_x$
(D) $d(\bar{a}_{x;\pi} - q_x)$
(E) $d\bar{a}_{x;\overline{n+1}} - v^n_n p_x$

19.19. [CAS4A-S98:18] (2 points) Which of the following is NOT an expression for $\bar{a}_x$?

(A) $\sum_{k=0}^{\infty} v^k_k p_x$
(B) $\frac{1 - (1 + i)A_x}{i} - 1$
(C) $\sum_{k=0}^{\infty} (k p_x)(q_{x+k}) \bar{a}_{\overline{k+1}}$
(D) $\frac{1 - A_x}{d}$
(E) All of A, B, C, and D are correct

19.20. [CAS4A-F99:16] (2 points) Which of the following identities are correct?

1. $n \mid \bar{a}_x = a_x - a_{x:\overline{n-1}}$
2. $1 + a_{x:\overline{n-1}} = (1 + i)a_{x;\pi}$
3. $A_{x;\pi} = v\bar{a}_{x;\pi} - a_{x:\overline{n-1}}$

(A) 1
(B) 1, 2
(C) 1, 3
(D) 2, 3
(E) 1, 2, 3

19.21. [SOA3-F04:11] Your company is competing to sell a life annuity—due with an actuarial present value of 500,000 to a 50-year old individual.

Based on your company's experience, typical 50-year old annuitants have a complete life expectancy of 25 years. However, this individual is not as healthy as your company's typical annuitant, and your medical experts estimate that his complete life expectancy is only 15 years.

You decide to price the benefit using the issue age that produces a complete life expectancy of 15 years. You also assume:

i) For typical annuitants of all ages, $l_x = 100(\omega - x), 0 \leq x \leq \omega$.
ii) $i = 0.06$

Calculate the annual benefit that your company can offer to this individual.

(A) 38,000
(B) 41,000
(C) 46,000
(D) 49,000
(E) 52,000

19.22. [150-S98:9] You are given:

i) $A_x = 0.22$
ii) $A_{x+25} = 0.46$
iii) $A_{x;\overline{25}} = 0.20$
iv) $i = 0.06$

Calculate $a_{x;\overline{25}}$.

(A) 9.8
(B) 10.1
(C) 10.4
(D) 10.9
(E) 11.1

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 428 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.23. [3-F01:26] You are given:

i)  $A_{x} = 0.28$
ii)  $A_{x + 20} = 0.40$
iii)  $A_{x:20} = 0.25$
iv)  $i = 0.05$

Calculate  $a_{x:20}$

(A) 11.0

(B) 11.2

(C) 11.7

(D) 12.0

(E) 12.3

19.24. You are given:

i)  $\bar{a}_{x:20} = 17.1$
ii)  $\bar{a}_{x:30} = 17.4$
iii)  $\bar{a}_{x:31} = 17.6$
iv)  $d = 0.03$

Calculate  $A_{1:30}^{1}$

19.25. [150-S90:6] For a 30-year deferred, annual life annuity-due of 1 on (35), you are given:

i)  $R$  is the net single premium for this annuity if the net single premium is refunded at the end of the year of death for death during the deferral period.
ii)  $N$  is the net single premium for this annuity if the net single premium is not refunded.

Which of the following correctly expresses  $R - N$ ?

I.  $\frac{A_{35:301} \cdot 301\bar{a}_{35}}{1 - A_{35:301}^1}$
II.  $\frac{A_{35:301}^{1}(A_{35:301} - A_{35})}{d(1 - A_{35:301}^{1})}$
III.  $\frac{(1 - d\bar{a}_{35:301})_{301}\bar{a}_{35}}{d\bar{a}_{35:301}}$

(A) None

(B) I only

(C) II only

(D) III only

(E) The correct answer is not given by (A), (B), (C), or (D).

19.26. You are given

i)  $A_{25:101} = 0.84$
ii)  $A_{25:201} = 0.69$
iii)  $i = 0.02$

Calculate  $A_{25:101}$

19.27. [150-F87:1] You are given:

i)  $10E_{30} = 0.35$
ii)  $a_{30:91} = 5.6$
iii)  $i = 0.10$

Calculate  $A_{30:101}^{1}$

(A) 0.05

(B) 0.10

(C) 0.15

(D) 0.20

(E) 0.25

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 429 -->

EXERCISES FOR LESSON 19
407

19.28. [150-81-94:19] Consider the following present-value random variables, where $K$ is the curtate future lifetime of $(x)$:

$$
Y = \bar{a}_{\overline{K+1}} \quad K \geq 0
$$

$$
Z = \begin{cases}
\bar{a}_{\overline{K+1}} &amp; 0 \leq K < n \\
\bar{a}_{\overline{m}} &amp; K \geq n
\end{cases}
$$

You are given:

i) $i = 0.06$
ii) $A_{x} = 0.20755$
iii) $a_{x:\overline{n-1}} = 6$

Calculate $\mathbf{E}[Y] - \mathbf{E}[Z]$.

(A) 4
(B) 5
(C) 6
(D) 7
(E) 8

19.29. Consider the following present-value random variable, where $K$ is the curtate future lifetime of (45):

$$
Y = \begin{cases}
0 &amp; K < 10 \\
\bar{a}_{\overline{K+1}} &amp; K \geq 10
\end{cases}
$$

You are given:

i) Mortality follows Standard Ultimate Mortality Model.
ii) $i = 0.05$

Calculate $\mathbf{E}[Y]$.

19.30. [150-S89:23] You are given:

i) $1000A_{x:\overline{m}} = 563$
ii) $1000A_{x} = 129$
iii) $d = 0.057$
iv) $1000_{n}E_{x} = 543$

Calculate $n|a_{x}$.

(A) 7.07
(B) 7.34
(C) 7.61
(D) 7.78
(E) 7.94

19.31. [150-S87:3, 3-F00:3] A person age 40 wins 10,000 in the actuarial lottery. Rather than receiving the money at once, the winner is offered the actuarially equivalent option of receiving an annual payment of $K$ (at the beginning of each year) guaranteed for 10 years and continuing thereafter for life.

You are given:

i) $i = 0.04$
ii) $A_{40} = 0.30$
iii) $A_{50} = 0.35$
iv) $A_{40:\overline{101}} = 0.09$

Calculate $K$.

(A) 538
(B) 541
(C) 545
(D) 548
(E) 551

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 430 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.32. [3-F00:35] For a special 30-year deferred annual whole life annuity-due of 1 on (35):

i) If death occurs during the deferral period, the net single premium is refunded without interest at the end of the year of death.
ii) $\tilde{a}_{65} = 9.90$
iii) $A_{35:50} = 0.21$
iv) $A_{35:50} = 0.07$

Calculate the net single premium for this special deferred annuity.

(A) 1.3

(B) 1.4

(C) 1.5

(D) 1.6

(E) 1.7

19.33. [CAS4-S87:21] (2 points) Which of the following is equal to $i_{n|a_x}$?

(A) ${}_nE_x - {}_{n|}A_x$
(B) ${}_nE_x - i_{n|}A_x$
(C) $(1 + i)_nE_x - (1 + i)_{n|}A_x$
(D) $(1 + i)_nE_x - {}_{n|}A_x$
(E) ${}_nE_x - (1 + i)_{n|}A_x$

19.34. [CAS4A-F93:14] (1 point) A life age 50 purchases a 10-year temporary life annuity of 1 payable at the beginning of each year if he is alive. You are given that $i = 0.06$ and $A_{50:101} = 0.5713$.

Calculate the expected present value of this annuity.

(A) Less than 5.50
(B) At least 5.50, but less than 6.50
(C) At least 6.50, but less than 7.50
(D) At least 7.50, but less than 8.50
(E) At least 8.50

19.35. [CAS3-S04:2] Given:

- $v = 0.95$
- $_{10}p_{25} = 0.87$
- $\tilde{a}_{25:151} = 9.868$
- $\tilde{a}_{35:51} = 4.392$

Calculate $A_{25:101}$.

(A) Less than 0.16
(B) At least 0.16, but less than 0.32
(C) At least 0.32, but less than 0.48
(D) At least 0.48, but less than 0.64
(E) At least 0.64

19.36. A person age 85 purchases a 2-year temporary life monthly annuity-immediate paying 1 per month. You are given:

i) $q_{85} = 0.15$ and $q_{86} = 0.20$
ii) $i = 0.06$
iii) The force of mortality is constant between integral ages.

Calculate the expected present value of the annuity.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 431 -->

EXERCISES FOR LESSON 19
409

19.37. A monthly annuity-immmediate on a life currently age 65 pays 1 per month for 20 years. You are given
i) Survival time is uniformly distributed with limiting age 110.
ii) $i = 0.05$
Calculate the expected present value of the annuity.

19.38. [MLC-S07:24] For a three-year temporary life annuity due of 100 on (75), you are given:
i) $\int_0^x\mu_t\mathrm{d}t = 0.01x^{1.2},x > 0$
ii) $i = 0.11$
Calculate the expected present value of this annuity.

(A) 264
(B) 266
(C) 268
(D) 270
(E) 272

19.39. [MLC-S07:29] For a special fully discrete, 30-year deferred, annual life annuity-due of 200 on (30), you are given:
i) The net single premium is refunded without interest at the end of the year of death if death occurs during the deferral period.
ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$
Calculate the net single premium for this annuity.

19.40. You are given:
i) The force of mortality follows Makeham's law where $A = 0.00020$, $B = 0.000003$, and $c = 1.10000$.
ii) The annual effective rate of interest is $5\%$.
Calculate $\frac{1}{4} a_{70:2}$.

(A) 1.73
(B) 1.76
(C) 1.79
(D) 1.82
(E) 1.85

19.41. [150-F88:A3](5 points) You are given:
i) Table A is a Gompertz table with force of mortality $\mu_x^A$. Annuities based on table A are denoted by $a_x^A$.
ii) Table B has force of mortality $\mu_x^B = (1 + k)\mu_x^A$ for all $x$, where $k$ is a positive constant. Annuities based on table B are denoted by $a_x^B$.
iii) $_{1}p_{x}^{A}$ and $_{1}p_{x}^{B}$ are based on table A and B respectively.
iv) $p_{30}^{B} = p_{30 + r}^{A}$.

(a) Determine an expression for $r$ in terms of $k$ and Gompertz constants.
(b) Demonstrate that $a_{30}^{B} = a_{30 + r}^{A}$.

Additional old SOA Exam LTAM questions: S20:12, F20:B1(c), S21-1:6
Multiple choice sample questions: 5.2, 5.12

## Solutions

19.1. The following is the official solution.

(a) I. Definition
- Find present value of all payments using interest only for a death which occurs at time $t$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 432 -->

19. ANNUITIES: DISCRETE, EXPECTATION

- Multiply the present value above by the probability of death at time  $t$ .
- Add (integrate) over all times of death  $t$ .

## II. Alternative

- Find amount of payment to be made at time  $t$  if death has not occurred.
- Find present value using interest and survivorship for payments to be made at time  $t$ .
- Add (integrate) over all payment times  $t$ .

(b) i) Definition

$$
\tilde {a} _ {x} = \sum_ {n = 1} ^ {\infty} \tilde {a} _ {\overline {{m}}} \cdot {} _ {n - 1 |} q _ {x}
$$

Alternative

$$
\tilde {a} _ {x} = \sum_ {n = 0} ^ {\infty} v ^ {n} _ {n} p _ {x}
$$

ii)

$$
\begin{array}{l} \tilde {a} _ {x} = \sum_ {n = 1} ^ {\infty} \tilde {a} _ {\overline {{m}}} \cdot {} _ {n - 1 |} q _ {x} = \sum_ {n = 1} ^ {\infty} \tilde {a} _ {\overline {{m}}} ( {} _ {n - 1} p _ {x} - {} _ {n} p _ {x}) \\ = \sum_ {n = 0} ^ {\infty} \tilde {a} _ {\overline {{n + 1}} | n} p _ {x} - \sum_ {n = 1} ^ {\infty} \tilde {a} _ {\overline {{m}} n} p _ {x} \\ = 1 + \sum_ {n = 1} ^ {\infty} \left(\tilde {a} _ {\overline {{n + 1}} |} - \tilde {a} _ {\overline {{m}}}\right) _ {n} p _ {x} \\ = 1 + \sum_ {n = 1} ^ {\infty} v ^ {n} _ {n} p _ {x} \\ = \sum_ {n = 0} ^ {\infty} v ^ {n} _ {n} p _ {x} \\ \end{array}
$$

19.2. We add up the probability of living exactly  $k$  years times  $\tilde{a}_{\overline{k}}$ , as indicated by equation (19.13).

$$
\tilde {a} _ {x: \overline {{k}} |} = 0. 3 3 (1. 0 0) + 0. 2 4 (1. 9 3) + 0. 1 6 (2. 8 0) + (1 - 0. 3 3 - 0. 2 4 - 0. 1 6) (3. 6 2) = \boxed {2. 2 1 8 6} \quad (\mathbf {D})
$$

The last probability is not 0.11, since if the insured survives three years he gets four payments regardless of whether or not he dies in the fourth year.

19.3. The insurer pays 150,000 for 3 years followed by 50,000 in the fourth year. The reinsurer pays 100,000 in the fourth year followed by 150,000 afterwards, but the worker cannot survive past the fifth year (the sixth payment). The expected present value of the payments made by the reinsurer is

$$
\begin{array}{l} 1 0 0, 0 0 0 _ {3} E _ {x} + 1 5 0, 0 0 0 _ {4} E _ {x} + 1 5 0, 0 0 0 _ {5} E _ {x} \\ { } _ { 3 } E _ { x } = \frac { 0 . 7 ^ { 3 } } { 1 . 0 5 ^ { 3 } } = 0 . 2 9 6 2 9 6 \\ { } _ { 4 } E _ { x } = \frac { 0 . 7 ^ { 4 } } { 1 . 0 5 ^ { 4 } } = 0 . 1 9 7 5 3 1 \\ { } _ { 5 } E _ { x } = \frac { 0 . 7 ^ { 5 } } { 1 . 0 5 ^ { 5 } } = 0 . 1 3 1 6 8 7 \\ \end{array}
$$

$$
\text {E P V} = 1 0 0, 0 0 0 (0. 2 9 6 2 9 6) + 1 5 0, 0 0 0 (0. 1 9 7 5 3 1) + 1 5 0, 0 0 0 (0. 1 3 1 6 8 7) = \boxed {7 9, 0 1 2} \tag {B}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 433 -->

EXERCISE SOLUTIONS FOR LESSON 19
411

19.4. Translating the first two bullets into actuarial symbols, $s(25) = 0.7$ and $S_0(35) = 0.5$, so $\frac{0.5}{0.7} = \frac{5}{7}$. Then we have 3 annuities—due:

$$
\bar{a}_{25} = \frac{60,000}{7,500} = 8
$$

$$
\bar{a}_{35} = \frac{60,000}{12,300} = 4.878
$$

$$
\bar{a}_{25:\overline{101}} = \frac{60,000}{9,400} = 6.383
$$

Now we use the fact that the sum of a temporary and deferred annuity is a whole life annuity.

$$
\bar{a}_{25} = \bar{a}_{25:\overline{101}} + v^{10} {}_{10}p_{25} \bar{a}_{35}
$$

$$
8 = 6.383 + v^{10} \left(\frac{5}{7}\right) (4.878)
$$

$$
v^{10} = \left(\frac{8 - 6.383}{4.878}\right) \left(\frac{7}{5}\right)
$$

$$
v = 0.9261
$$

$$
i = \frac{1}{v} - 1 = \boxed{0.0798} \quad (\mathbf{A})
$$

19.5. The equation can be set up as

$$
4750v + 4500v^2 = 4200v^3 + 3800v^4 + 3300v^5
$$

where we've multiplied $p_{[x]}$ through by $l_{[65]} = 5000$. I don't see how to solve this quartic equation (after dividing out $v$) with the calculators allowed at the time of this exam other than by trial and error; you're not expected to know the quartic equation, and it's pretty messy to use anyway! Plugging in $7\%$, $8\%$, and $9\%$ shows that the solution is between $8\%$ and $9\%$. (C)

19.6. There is a 0.6 probability of three payments and a 0.4 probability of four payments.

$$
\begin{array}{l}
a_{x:\overline{51}} = 0.6a_{\overline{31}} + 0.4a_{\overline{41}} \\
= \frac{\left(0.6(1 - (1/1.03)^3) + 0.4(1 - (1/1.03)^4)\right)}{0.03} \\
= \frac{0.6(0.084858) + 0.4(0.111513)}{0.03} = \boxed{3.184}
\end{array}
$$

19.7. This time, the equation is

$$
\frac{4500v^2 + 4200v^3}{5000} = \frac{3775v^3 + 3350v^4 + 2625v^5}{4700}
$$

which is "only" a cubic. Trial and error demonstrates that the interest rate that solves this is higher than $13.5\%$. (E)

I wonder what the CAS had in mind in these two questions (19.5 and this one), whether they really expected students to plug in four possibilities or whether there is some shortcut that I am not aware of. With modern calculators like the BA-II, however, you can solve for a rate of return.

19.8. This annuity is the sum of a 15-year annuity-certain and a 15-year deferred 15-year temporary life annuity on (35). The former is 11.94, and the latter is equal to a 30-year annuity minus a 15-year annuity on (35), or $18.13 - 11.62$. The sum of the two annuities is $11.94 + 18.13 - 11.62 = \boxed{18.45}$. (B)

19.9.

$$
\bar{a}_{\overline{65:\overline{101}}} = \bar{a}_{65} - \bar{a}_{65:\overline{101}} + \bar{a}_{\overline{101}}
$$

$$
\bar{a}_{\overline{101}} = \frac{1 - 1/1.05^{10}}{0.05/1.05} = 8.1078
$$

$$
\bar{a}_{\overline{65:\overline{101}}} = 13.5498 - 7.8435 + 8.1078 = \boxed{13.8141}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 434 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.10. There are two years of inflation by the third year. The answer is

$$
200,000(1.12^2)(0.6) + 50,000(1.07^2)(0.65) = \boxed{187,737.25} \quad \text{(B)}
$$

19.11. Conditioning on 10-year survival (to age 65), the annuity will make a minimum of 1 payment and a maximum of 45 payments. Due to uniform distribution, the average number of payments is 23. Letting $Y$ be the expected present value of the annuity,

$$
\mathbf{E}[Y] = _{10}p_{55}(23) + _{10}q_{55}(0) = \frac{45}{55}(23) = \boxed{18.8182}
$$

19.12. The indicator variable method expresses $a_{x:\overline{m}}$ as a sum of $v_{t}^{t}p_{x}$. The same expression is integrated for $\bar{a}_{x:\overline{m}}$. So the trapezoids would evaluate the integral as

$$
\frac{1}{2} \left( \sum_{t=0}^{n-1} v_{t}^{t} p_{x} + \sum_{t=1}^{n} v_{t}^{t} p_{x} \right) = \frac{1}{2} + \sum_{t=1}^{n-1} v_{t}^{t} p_{x} + \left( \frac{1}{2} \right) v_{n}^{p_{x}}
$$

The difference between this and $a_{x:\overline{m}} = \sum_{t=1}^{n} v_{t}^{t} p_{x}$ is $\frac{1}{2} - \left( \frac{1}{2} \right) v_{n}^{p_{x}}$. As $n \to \infty$, the second term goes to zero, leaving only $\boxed{1/2}$ as the difference. (B)

19.13. $a_{x} = 22,500 / 5000 = 4.5$. Then

$$
\begin{array}{l}
4.5 = a_{x} = \sum_{n=1}^{\infty} \left( \frac{k}{1.1} \right)^{n} \\
= \frac{k}{1.1} \\
= \frac{k}{1.1 - k} \\
5.5k = 4.95 \\
k = \boxed{0.9} \quad \text{(E)}
\end{array}
$$

19.14. The annuity-due provides one more payment than the whole life annuity immediate, which provides more payments than a 10-year annuity. The pure endowment provides the least payments, only 1 at duration 10. (E)

19.15. We have $10u$ for the first 10 payments and $30mw$ for the last 10. The middle 10 are harder. We decompose $v$:

$$
\begin{array}{l}
\bar{a}_{30:\overline{30}} = \bar{a}_{30:\overline{30}} + _{20}E_{30} \bar{a}_{50:\overline{10}} \\
= \bar{a}_{30:\overline{10}} + _{10} \bar{a}_{30:\overline{10}} + _{20}E_{30} \bar{a}_{50:\overline{10}} \\
v = u + _{10} \bar{a}_{30:\overline{10}} + mw
\end{array}
$$

So we need $20(v - u - mw)$ for the present value of the middle 10 payments. The total expected present value is then $10u + 30mw + 20(v - u - mw) = \boxed{-10u + 20v + 10mw}$. (D)

19.16. $n|\bar{a}_{x-n} = {}_nE_{x-n} \bar{a}_x$, so the first fraction is $\bar{a}_x$.

$\bar{a}_{x:\overline{m}} + {}_nE_x \bar{a}_{x+n} = \bar{a}_x$, so the last two summands are lower than $\bar{a}_x$ by the present value of the $n^{\text{th}}$ payment, ${}_nE_x$. So the expression reduces to

$$
\bar{a}_{x} - (\bar{a}_{x} - {}_nE_{x}) = {}_nE_{x} \quad \text{(B)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 435 -->

EXERCISE SOLUTIONS FOR LESSON 19
413

19.17. We worked this out on page 396; see the equation with the star on that page. However, here's how you could reason if you didn't remember that formula. Use the formula $\bar{a}_{x:\mathfrak{m}} = (1 - A_{x:\mathfrak{m}}) / d$.

$$
a_{x:\overline{m}} = \bar{a}_{x:\overline{m}} - 1 + {}_nE_x
$$

$$
\begin{array}{l}
ia_{x:\overline{m}} = i \left( \frac{1 - A_{x:\overline{m}}}{d} - 1 + {}_nE_x \right) \\
= (1 + i)(1 - A_{x:\overline{m}}) - i + i {}_nE_x \\
\end{array}
$$

$$
ia_{x:\overline{m}} + (1 + i)A_{x:\overline{m}} - 1 = 1 + i - i + i {}_nE_x - 1 = \boxed{i {}_nE_x} \quad \text{(B)}
$$

19.18. Each term of the first summand pays a certain annuity-due of $d$ with $k + 1$ payments if one survives exactly $k$ years, $0 < k < n$. The second summand pays a certain annuity-due of $d$ with $n$ payments if one survives at least $n$ years. So the sum of the two summands pays $d\bar{a}_{x:\overline{m}}$, except if one survives zero years. The probability of surviving zero years is $q_x$, and in that case payments included in $d\bar{a}_{x:\overline{m}}$ are $d$. So the answer is (D).

19.19. (B) would be correct if 1 were added rather than subtracted; then it would be $a_x + 1$.

19.20. 1 provides payments of 1 starting at duration $n$ on both sides of the equation, and so is correct.

2 is not correct. Even though both sides provide payments of 1 from duration 0 to duration $n - 1$, the left side conditions the payments on being alive at the beginning of the year whereas the right side conditions the payment at the beginning of each year on being alive at the end of the year.

3 is correct, and can be derived from

$$
\begin{array}{l}
A_{x:\overline{m}} = 1 - d\bar{a}_{x:\overline{m}} \\
= 1 - (1 - v)\bar{a}_{x:\overline{m}} \\
= v\bar{a}_{x:\overline{m}} - (\bar{a}_{x:\overline{m}} - 1) \\
= v\bar{a}_{x:\overline{m}} - a_{x:\overline{n-1}} \quad \text{(C)}
\end{array}
$$

19.21. Since the complete life expectancy for typical annuitants is 25, under uniform mortality this must be half of the maximum lifetime, which is therefore 50, and $\omega = 100$. For a life expectancy of 15, you'd make the issue age $100 - 2(15) = 70$ so that maximum future lifetime would be twice expectancy. We've mentioned that for uniform mortality, it is easier to calculate insurance and then to use formula (19.1) to convert it to an annuity-due. The density is $1/30$, so

$$
\begin{array}{l}
A_{70} = \frac{1}{30} \sum_{t=1}^{30} \frac{1}{1.06^t} = \frac{1}{30} a_{5\overline{m}} \\
= \left( \frac{1}{30} \right) \left( \frac{1 - (1/1.06^{30})}{0.06} \right) \\
= \frac{0.8259}{(30)(0.06)} = 0.458828
\end{array}
$$

$$
\begin{array}{l}
\bar{a}_{70} = \frac{1 - A_{70}}{d} \\
= \frac{1 - 0.458828}{0.06/1.06} = 9.5607
\end{array}
$$

The benefit is then $500,000 / 9.5607 = \boxed{52,297}$. (E)

19.22. First let's calculate $A_{x:\overline{251}}$. To calculate this endowment insurance, we take whole life, remove the discounted value of insurance after 25 years, and add in a pure endowment.

$$
A_{x:\overline{251}} = 0.22 - 0.20(0.46) + 0.20 = 0.328
$$

Then we convert it into an annuity-due.

$$
\bar{a}_{x:\overline{251}} = \frac{1 - 0.328}{0.06/1.06} = 11.872
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 436 -->

19. ANNUITIES: DISCRETE, EXPECTATION

Finally we convert that into an annuity-immediate by removing the initial payment of 1 and adding a payment at the end of the $25^{\text{th}}$ year.

$$
a_{x:25|} = 11.872 - 1 + 0.20 = \boxed{11.072} \quad (\mathbf{E})
$$

19.23. Use equation (19.3).

$$
\begin{array}{l}
A_{x:20|} = 0.28 - 0.25(0.40) + 0.25 = 0.43 \\
\tilde{a}_{x:20|} = \frac{1 - 0.43}{0.05 / 1.05} = 11.97 \\
a_{x:20|} = 11.97 - 1 + 0.25 = \boxed{11.22} \quad (\mathbf{B})
\end{array}
$$

19.24. Use formula (19.15).

$$
\begin{array}{l}
a_{x:30|} = \tilde{a}_{x:311} - 1 = 16.6 \\
A_{x:301}^{1} = v \tilde{a}_{x:301} - a_{x:301} \\
= (1 - 0.03)(17.4) - 16.6 = \boxed{0.278}
\end{array}
$$

19.25. The annuity with a refund is

$$
\begin{array}{l}
R = A_{35:301}^{1} R + {}_{301} \tilde{a}_{35} \\
R = \frac{{}_{301} \tilde{a}_{35}}{1 - A_{35:301}^{1}}
\end{array}
$$

The difference is then

$$
\frac{{}_{301} \tilde{a}_{35} A_{35:301}^{1}}{1 - A_{35:301}^{1}}
$$

and $_{301}\tilde{a}_{35}$ can be expressed as

$$
\begin{array}{l}
{}_{301} \tilde{a}_{35} = \tilde{a}_{35} - \tilde{a}_{35:301} \\
= \frac{A_{35:301} - A_{35}}{d}
\end{array}
$$

Putting the last two expressions together gets II. The other expressions don't work. I is obviously mistaken. III is wrong because there is no general way to convert a term insurance into $d$ times an annuity. (C)

19.26. A 10-year deferred 10-year temporary life annuity-due makes payments at the beginning of years 10, 11, ..., 19, so it can be expressed as a 20-year temporary life annuity-due minus a 10-year temporary life annuity-due.

$$
\begin{array}{l}
{}_{101} \tilde{a}_{25:101} = \tilde{a}_{25:201} - \tilde{a}_{25:101} \\
= \frac{1 - A_{25:201}}{d} - \frac{1 - A_{25:101}}{d} \\
= \left(\frac{1.02}{0.02}\right) \left(A_{25:101} - A_{25:201}\right) \\
= \frac{(1.02)(0.15)}{0.02} = \boxed{7.65}
\end{array}
$$

19.27.

$$
\tilde{a}_{30:101} = 5.6 + 1 = 6.6
$$

$$
A_{30:101}^{1} = 1 - \left(\frac{0.1}{1.1}\right) 6.6 - 0.35 = \boxed{0.05} \quad (\mathbf{A})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 437 -->

EXERCISE SOLUTIONS FOR LESSON 19
415

19.28. $\mathbf{E}[Y]$ is $\bar{a}_x$, whereas $\mathbf{E}[Z]$ is $\bar{a}_{x:\pi}$.

$$
\bar{a}_x = \frac{1 - A_x}{d} = \frac{(1 - 0.20755)(1.06)}{0.06} = 14
$$

$$
\bar{a}_{x:\pi} = a_{x:\overline{n-1}} + 1 = 7
$$

So the difference is $14 - 7 = 7$. (D)

19.29. The annuity is like a 10-year deferred annuity due except that it also pays $\bar{a}_{101}$ if (45) survives 10 years. Therefore

$$
\begin{aligned}
\mathbf{E}[Y] &amp;=_{10}E_{45}\bar{a}_{55} + _{10}p_{45}\bar{a}_{\overline{101}} \\
&amp;= (0.60655)(16.0599) + \left(\frac{97,846.20}{99,033.94}\right)\left(\frac{1 - (1/1.05^{10})}{0.05/1.05}\right) \\
&amp;= 9.74113 + (0.988007)(8.107822) = 17.75
\end{aligned}
$$

19.30. To convert $n|\bar{a}_x$ to $n|a_x$, use $n|a_x = n|\bar{a}_x - nE_x$.

$$
\bar{a}_x = \frac{1 - 0.129}{0.057} = 15.280702
$$

$$
\bar{a}_{x:\pi} = \frac{1 - 0.563}{0.057} = 7.666667
$$

$$
n|\bar{a}_x = 15.280702 - 7.666667 = 7.614035
$$

$$
n|a_x = 7.614035 - 0.543 = 7.071035 \tag{A}
$$

19.31. We need $\bar{a}_{\overline{40:101}}$.

$$
\begin{aligned}
\bar{a}_{\overline{40:101}} &amp;=_{10}|\bar{a}_{40} + \bar{a}_{\overline{101}} \\
A_{40} &amp;= A_{40:101}^{1} + A_{40:101}^{1}A_{50} \\
0.30 &amp;= 0.09 + A_{40:101}^{1}(0.35) \\
A_{40:101} &amp;= 0.6 \\
A_{40:101} &amp;= 0.09 + 0.6 = 0.69 \\
_{10}|\bar{a}_{40} &amp;= \frac{A_{40:101} - A_{40}}{d} \\
&amp;= \frac{(0.69 - 0.3)(1.04)}{0.04} = 10.14 \\
\bar{a}_{\overline{101}} &amp;= \frac{(1 - 1/1.04^{10})(1.04)}{0.04} = 8.435332 \\
\bar{a}_{\overline{40:101}} &amp;= 10.14 + 8.435332 = 18.575332
\end{aligned}
$$

Thus $K = 10,000/18.575332 = 538.35$. (A)

19.32. Let $Y$ be the present value random variable for the annuity.

$$
\begin{aligned}
\mathbf{E}[Y] &amp;=_{30}|\bar{a}_{35} + \mathbf{E}[Y]A_{35:501}^{1} \\
&amp;= \left(A_{35:501}^{1}\bar{a}_{65}\right) + 0.07\mathbf{E}[Y] \\
&amp;= (0.21 - 0.07)(9.90) + 0.07\mathbf{E}[Y] \\
\mathbf{E}[Y] &amp;= \frac{(0.14)(9.90)}{1 - 0.07} \\
&amp;= 1.490323 \quad \text{(C)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 438 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.33.

$$
\begin{array}{l}
{ } _ { n | } a _ { x } = { } _ { n } E _ { x } a _ { x + n } \\
= {} _ { n } E _ { x } \left( \frac { 1 - ( 1 + i ) A _ { x + n } } { i } \right) \\
= \frac { {} _ { n } E _ { x } - ( 1 + i ) _ { n } E _ { x } A _ { x + n } } { i } \\
\end{array}
$$

19.34.

$$
\ddot {a} _ {5 0: \overline {{1 0 1}}} = \frac {1 - A _ {5 0 : \overline {{1 0 1}}}}{d} = \frac {(1 - 0 . 5 7 1 3) (1 . 0 6)}{0 . 0 6} = \boxed {7. 5 7 3 7} \quad (\mathbf {D})
$$

19.35. The 15-year annuity on (25) can be broken down into the first 10 years and the last 5 years:

$$
\ddot {a} _ {2 5: \overline {{1 5 1}}} = \ddot {a} _ {2 5: \overline {{1 0 1}}} + v ^ {1 0} _ {1 0} p _ {2 5} \ddot {a} _ {3 5: \overline {{5 1}}}
$$

$$
9. 8 6 8 = \ddot {a} _ {2 5: \overline {{1 0 1}}} + 0. 9 5 ^ {1 0} (0. 8 7) (4. 3 9 2)
$$

$$
\ddot {a} _ {2 5: \overline {{1 0 1}}} = 9. 8 6 8 - 2. 2 8 8 = 7. 5 8 0
$$

Then we convert this into a 10-year endowment on (25):

$$
A _ {2 5: \overline {{1 0 1}}} = 1 - (1 - v) (7. 5 8 0) = 1 - 0. 0 5 (7. 5 8 0) = 0. 6 2 1
$$

Finally we remove the pure endowment at (35). Apparently the ranges in the solution were spread out a lot to allow someone forgetting to do this to answer (D).

$$
A _ {2 5: \overline {{1 0 1}}} ^ {1} = 0. 6 2 1 - 0. 9 5 ^ {1 0} (0. 8 7) = \boxed {0. 1 0 0} \quad (\mathbf {A})
$$

19.36. By adapting formula (19.14),

$$
1 2 a _ {8 5: \overline {{2 1}}} = \sum_ {k = 1} ^ {2 4} v ^ {k / 1 2} _ {k / 1 2} p _ {8 5}
$$

Split the sum up into  $1 \leq k \leq 12$  and  $13 \leq k \leq 24$ . By equation (11.10),  $s p_{85} = p_{85}^{s} = 0.85^{s}$  for  $s \leq 1$ , and  $s p_{85} = 0.85(0.8^{s-1})$  for  $1 \leq s \leq 2$ .

$$
1 2 a _ {8 5: \overline {{2 1}}} = \sum_ {k = 1} ^ {1 2} \frac {0 . 8 5 ^ {k / 1 2}}{1 . 0 6 ^ {k / 1 2}} + \frac {0 . 8 5}{1 . 0 6} \sum_ {k = 1} ^ {1 2} \frac {0 . 8 ^ {k / 1 2}}{1 . 0 6 ^ {k / 1 2}}
$$

Sum the two geometric series

$$
\begin{array}{l}
1 2 a _ {8 5: \overline {{2 1}}} = \left(\frac {0 . 8 5}{1 . 0 6}\right) ^ {1 / 1 2} \left(\frac {1 - 0 . 8 5 / 1 . 0 6}{1 - (0 . 8 5 / 1 . 0 6) ^ {1 / 1 2}}\right) + \frac {0 . 8 5}{1 . 0 6} \left(\frac {0 . 8}{1 . 0 6}\right) ^ {1 / 1 2} \left(\frac {1 - 0 . 8 / 1 . 0 6}{1 - (0 . 8 / 1 . 0 6) ^ {1 / 1 2}}\right) \\
= (0. 9 8 1 7 6 9) (1 0. 8 6 6 9 8) + \frac {0 . 8 5}{1 . 0 6} (0. 9 7 6 8 2 2) (1 0. 5 8 2 4 9) = \boxed {1 8. 9 6}
\end{array}
$$

19.37. We'll learn formulas for handling this in Lesson 24. But let's do it from first principles.

We'll first calculate a monthly term insurance. The time to the limiting age is  $110 - 65 = 45$ .

$$
\begin{array}{l}
A _ {6 5: \overline {{2 0 1}}} ^ {(1 2)} = \frac {1 - v ^ {2 0}}{4 5 i ^ {(1 2)}} \\
= \frac {1 - 1 / 1 . 0 5 ^ {2 0}}{4 5 (1 2) (1 . 0 5 ^ {1 / 1 2} - 1)} = 0. 2 8 3 2 2 9
\end{array}
$$

We add a pure endowment to obtain an endowment insurance.

$$
A _ {6 5: \overline {{2 0 1}}} ^ {(1 2)} = 0. 2 8 3 2 2 9 + v ^ {2 0} _ {2 0} p _ {6 5} = 0. 2 8 3 2 2 9 + \frac {2 5 / 4 5}{1 . 0 5 ^ {2 0}} = 0. 2 8 3 2 2 9 + 0. 2 0 9 3 8 3 = 0. 4 9 2 6 1 2
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 439 -->

EXERCISE SOLUTIONS FOR LESSON 19
417

Then we translate this into an annuity-due

$$
\bar{a}_{65:201}^{(12)} = \frac{1 - A_{65:201}^{(12)}}{d^{(12)}}
$$

$$
d^{(12)} = 12(1 - (1 - d)^{1/12}) = 12\left(1 - \frac{1}{1.05^{1/12}}\right) = 0.048691
$$

$$
\bar{a}_{65:201}^{(12)} = \frac{1 - 0.492612}{0.048691} = 10.4206
$$

To turn it into an annuity-immediate paying 12 per year, we multiply by 12, subtract 1, and add a 20-year pure endowment.

$$
a_{65:201}^{(12)} = 12(10.4206) - 1 + 0.209383 = \boxed{124.26}
$$

19.38. The expected present value of the annuity is $\sum_{k=0}^{2} (k p_{75}) / 1.11^k$ (equation (19.14)). To go from $\mu$ to $p$, we have from equation (7.7)

$$
k p_x = \exp\left(-\int_x^{x+k} \mu_t \, dt\right)
$$

Therefore

$$
\begin{aligned}
p_{75} &amp;= \exp\left(-\int_{75}^{76} \mu_t \, dt\right) \\
&amp;= \exp\left(-0.01(76^{1.2} - 75^{1.2})\right) \\
&amp;= e^{-0.028495} = 0.97191
\end{aligned}
$$

$$
\begin{aligned}
2p_{75} &amp;= \exp\left(-0.01(77^{1.2} - 75^{1.2})\right) \\
&amp;= e^{-0.057065} = 0.94453
\end{aligned}
$$

$$
100\bar{a}_{75:31} = 100\left(1 + \frac{0.97191}{1.11} + \frac{0.94453}{1.11^2}\right) = \boxed{264.22} \quad (\mathbf{A})
$$

19.39. Let $P$ be the premium. Then we need

$$
P = P A_{30:301}^{1} + 200_{301} \bar{a}_{30}
$$

$$
30E_{30} = 10E_{30} \cdot 20E_{40} = (0.61152)(0.36663) = 0.22420
$$

$$
A_{30:301}^{1} = A_{30} - 30E_{30} A_{60} = 0.07698 - (0.22420)(0.29028) = 0.01190
$$

$$
301 \bar{a}_{30} = 30E_{30} \bar{a}_{60} = (0.22420)(14.9041) = 3.3415
$$

$$
P = \frac{200_{301} \bar{a}_{30}}{1 - A_{30:301}^{1}} = \frac{(200)(3.3415)}{1 - 0.01190} = \boxed{676.35}
$$

19.40. The annuity we need the expected value for pays 1 at times 2 and 3, so we need $v^2 \cdot 2p_{70} + v^3 \cdot 3p_{70}$.

$$
2p_{70} = \exp\left(-2A - B c^{70} \left(\frac{c^2 - 1}{\ln c}\right)\right) = \exp\left(-0.00040 - 0.000003(1.1^{70}) \left(\frac{1.1^2 - 1}{\ln 1.1}\right)\right) = 0.9943955
$$

$$
3p_{70} = \exp\left(-0.00060 - 0.000003(1.1^{70}) \left(\frac{1.1^3 - 1}{\ln 1.1}\right)\right) = 0.9912108
$$

$$
11a_{70:21} = \frac{0.9943955}{1.05^2} + \frac{0.9912108}{1.05^3} = \boxed{1.758191} \quad (\mathbf{B})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 440 -->

19. ANNUITIES: DISCRETE, EXPECTATION

19.41.

1. Under Gompertz, $\mu_{x} = Bc^{x}$. So for table $B$, the $B$ parameter is multiplied by $1 + k$. Then for any $p_x$,

$$
p _ {x} = \exp \left(- B c ^ {x} \left(\frac {c - 1}{\ln c}\right)\right)
$$

Using (iv), and equating $-\ln p_{30}^{B}$ to $-\ln p_{30 + r}^{A}$,

$$
B (1 + k) c ^ {3 0} \left(\frac {c - 1}{\ln c}\right) = B c ^ {3 0 + r} \left(\frac {c - 1}{\ln c}\right)
$$

It follows that $1 + k = c^{r}$, so $r = \ln (1 + k) / \ln c$.

2. Notice that 30 plays no role in the relationship between $p_{30}^{B}$ and $p_{30 + r}^{A}$; in (a), we solved for $r$ and saw that it was only a function of $k$ and $c$, not the age. So $p_{x}^{B} = p_{x + r}^{A}$ for all $x$. But $a_{30 + r}^{A} = \sum v^{t}_{i}p_{30 + r}^{A}$ and $a_{30}^{B} = \sum v^{t}_{i}p_{30}$. Since all the $p$'s are equal, the $a$'s are equal.

## Quiz Solutions

19-1. We'll calculate $A_{x}$, then $\tilde{a}_{x}$, and then subtract 1.

$$
A _ {x} = \frac {a _ {\text {5 0 1}}}{5 0} = \frac {1 - (1 / 1 . 0 5 ^ {5 0})}{5 0 (0 . 0 5)} = 0. 3 6 5 1 1 9
$$

$$
\tilde {a} _ {x} = \frac {1 - A _ {x}}{d} = \frac {(1 - 0 . 3 6 5 1 1 9) (1 . 0 5)}{0 . 0 5} = 1 3. 3 3 2 5
$$

$$
a _ {x} = 1 3. 3 3 2 5 - 1 = \boxed {1 2. 3 3 2 5}
$$

![img-10.jpeg](_assets/Lesson 19 - Annuities - Discrete, Expectation/p440-i0-img-10.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
