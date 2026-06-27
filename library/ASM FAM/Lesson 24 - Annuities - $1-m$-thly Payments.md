<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 24 Annuities: $1/m$-thly Payments -->



<!-- page 525 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 24

## Annuities: $1/m$-thly Payments

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 5.11.2–5.11.3

Annuities with $1/m$thly payments are common in practice, yet mortality tables provide mortality rates only at integer ages. A method is needed to develop the EPV of a $1/m$thly annuity from the EPV of an annual annuity.

The differences between an annual annuity-due and a $1/m$thly annuity-due are:

1. The $1/m$thly annuity-due will make its payments later. The value of delaying payments is a life annuity of the difference between a 1-year $1/m$thly annuity-certain and a payment of 1, or $\left(d / d^{(m)} - 1\right)\bar{a}_x$.
2. The $1/m$thly annuity-due will not pay past the $1/m$thly period of death in the year of death.

A traditional approximation for the EPV of a $1/m$thly annuity-due in terms of an annual annuity-due is

$$
\bar{a}_x^{(m)} \approx \bar{a}_x - \frac{m - 1}{2m} \tag{24.1}
$$

which is correct if $i = 0$ and deaths are uniformly distributed over each year of age. Similarly for immediate annuities,

$$
a_x^{(m)} \approx a_x + \frac{m - 1}{2m}
$$

However, these formulas don't work well with high interest rates. We will discuss two approaches for approximating the expected present value of a $1/m$thly annuity.

## 24.1 Uniform distribution of deaths assumption

The first approach is to assume uniform distribution of deaths between integral ages. We can then derive formulas for annuities-due from the corresponding formulas for $A_x^{(m)}$, using $\bar{a}_x^{(m)} = (1 - A_x^{(m)}) / d^{(m)}$. To state formulas we define

$$
\alpha(m) = \frac{id}{i^{(m)} d^{(m)}}
$$

$$
\beta(m) = \frac{i - i^{(m)}}{i^{(m)} d^{(m)}}
$$

These formulas were on the former LTAM mortality tables that you get at the exam. I do not expect those tables to change, to they will probably be in the tables you get as well. You are given values of $\alpha(m)$ and $\beta(m)$ for $i = 0.05$ and $m = 2, 4, 12$.

Both of these functions, $\alpha(m)$ and $\beta(m)$, depend purely on $m$ and the interest rate, not on the mortality rate. The formula for the EPV of a $1/m$thly whole life annuity-due in terms of an annual whole life annuity due is

$$
\bar{a}_x^{(m)} = \alpha(m) \bar{a}_x - \beta(m) \tag{24.2}
$$

In corresponding formulas for temporary life and deferred life annuities, $\beta(m)$ is multiplied by 1 minus the pure endowment or by the pure endowment:

$$
\bar{a}_{x;\overline{m}}^{(m)} = \alpha(m) \bar{a}_{x;\overline{m}} - \beta(m) (1 - {}_nE_x) \tag{24.3}
$$

$$
{}_n | \bar{a}_x^{(m)} = \alpha(m) {}_{n|} \bar{a}_x - \beta(m) {}_nE_x \tag{24.4}
$$



<!-- page 526 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

To calculate the EPV of $1/m$thly annuities-immediate, express the $1/m$thly annuity-immediate in terms of an $1/m$thly annuity-due, use the formulas above, then turn the annual annuity-due into an annuity-immediate. As an example

$$
a _ {x} ^ {(m)} = \bar {a} _ {x} ^ {(m)} - \frac {1}{m} = \alpha (m) \bar {a} _ {x} - \beta (m) - \frac {1}{m} = \alpha (m) a _ {x} - \beta (m) + \left(\alpha (m) - \frac {1}{m}\right)
$$

$\alpha(m)$ is a little more than 1 and $\beta(m)$ is a little more than $(m - 1)/2m$. If you calculate these and don't get values in this range, check your calculation.

The tables given out at the exam have $\alpha(m)$ and $\beta(m)$ at $5\%$ for $m = 1, 2, 4, 12$, and $\infty$. They also have the formulas for $\alpha(m)$ and $\beta(m)$.

**EXAMPLE 24A** Assume uniform distribution of deaths between integral ages.

Calculate $\bar{a}_{55}^{(4)}$ based on the Standard Ultimate Life Table with $i = 0.05$.

**SOLUTION**: We look up the tables and see that $\alpha(4) = 1.00019$ and $\beta(4) = 0.38272$. Also, $\bar{a}_{55} = 16.0599$. So

$$
\begin{array}{l}
\bar {a} _ {5 5} ^ {(4)} = \alpha (4) \bar {a} _ {5 5} - \beta (4) \\
= 1. 0 0 0 1 9 (1 6. 0 5 9 9) - 0. 3 8 2 7 2 = \boxed {1 5. 6 8 0 2}
\end{array}
$$

Using the simple approximation of equation (24.1) would yield $16.0599 - 0.375 = 15.6849$, which might be good enough on a multiple-choice exam question.

To do this from the insurance formulas,

$$
A _ {5 5} ^ {(4)} = \frac {i}{i ^ {(4)}} A _ {5 5} = 1. 0 1 8 5 6 (0. 2 3 5 2 4) = 0. 2 3 9 6 1
$$

$$
\bar {a} _ {5 5} ^ {(4)} = \frac {1 - A _ {5 5} ^ {(4)}}{d ^ {(4)}} = \frac {1 - 0 . 2 3 9 6 1}{0 . 0 4 8 4 9} = \boxed {1 5. 6 8 0 2}
$$

# 24.2 Woolhouse's formula

The second approach uses Woolhouse's formula. Woolhouse's formula expresses an integral in terms of a sum plus an infinite number of correction terms. This is just what we need, since $\bar{a}_x$ is the integral of $v^t_i p_x$ whereas $\bar{a}_x^{(m)}$ is the sum of $v^t_i p_x$ over multiples of $1/m$. We evaluate $\bar{a}_x$ and $\bar{a}_x^{(m)}$ and compare the two. This is discussed in a sidebar. If only the first two terms of the infinite series are retained, then the result is the simple approximation of formula (24.1):

$$
\bar {a} _ {x} ^ {(m)} \approx \bar {a} _ {x} - \frac {m - 1}{2 m} \tag {24.1}
$$

This is *Woolhouse's formula to two terms*. But if the first three terms are retained, the approximation is improved, and the resulting formula is

$$
\bar {a} _ {x} ^ {(m)} \approx \bar {a} _ {x} - \frac {m - 1}{2 m} - \frac {m ^ {2} - 1}{1 2 m ^ {2}} \left(\mu_ {x} + \delta\right) \tag {24.5}
$$

This formula is on the formula sheet you get at the exam, so you don't have to memorize it. Interestingly, most exam questions using Woolhouse ask you to use only two terms.

The only catch to the three-term formula is that you need $\mu_x$, which often is not available. However, since $\mu_x$ is negative the derivative of $\ln p_x$, it can often be approximated by approximate differentiation:

$$
\mu_ {x} \approx - \frac {1}{2} (\ln p _ {x - 1} + \ln p _ {x}) \tag {24.6}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 527 -->

24.2. WOOLHOUSE'S FORMULA
505

# Woolhouse's formula

Woolhouse's formula expresses the integral of $f(t)$ in terms of a sum as follows:

$$
\int_{0}^{\infty} f(t) \, \mathrm{d}t = h \sum_{k=0}^{\infty} f(kh) - \frac{h}{2} f(0) + \frac{h^{2}}{12} f'(0) - \cdots
$$

If we let $f(t) = v^{t}{}_{t}p_{x}$, then the integral is $\bar{a}_{x}$. If we let $h = 1 / m$, the first term on the right is $\bar{a}_{x}^{(m)}$. The second term is $\frac{1}{2m}$, since $v^{0}{}_{0}p_{x} = 1$. This gives us Woolhouse's formula to two terms:

$$
\bar{a}_{x} = \bar{a}_{x}^{(m)} - \frac{1}{2m}
$$

If we set $m = 1$, then

$$
\bar{a}_{x} = \bar{a}_{x} - \frac{1}{2}
$$

Equating the two expressions for $\bar{a}_x$, we get

$$
\bar{a}_{x}^{(m)} = \bar{a}_{x} - \frac{m - 1}{2m}
$$

To use the third term of Woolhouse's formula, we need to differentiate $v^{t}{}_{t}p_{x}$ and evaluate the derivative at $t = 0$. Now

$$
v^{t}{}_{t}p_{x} = \exp \left(-\delta t - \int_{0}^{t} \mu_{x + u} \, \mathrm{d}u\right)
$$

and the derivative of an exponential equals the exponential times the derivative of the exponent. The derivative of $\delta t$ is $\delta$, while the derivative of an integral is the function so the derivative of $\int_0^t \mu_{x + u} \, \mathrm{d}u$ is $\mu_{x + t}$. So the derivative of $v^{t}{}_{t}p_{x}$ is $-v^{t}{}_{t}p_{x}(\mu_{x + t} + \delta)$. At $t = 0$, this is $-(\mu_x + \delta)$. So Woolhouse's formula to three terms is

$$
\bar{a}_{x} = \bar{a}_{x}^{(m)} - \frac{1}{2m} + \frac{1}{12m^{2}} \left(-(\mu_{x} + \delta)\right)
$$

Setting $m = 1$,

$$
\bar{a}_{x} = \bar{a}_{x} - \frac{1}{2} + \frac{1}{12} \left(-(\mu_{x} + \delta)\right)
$$

Equating the two expressions for $\bar{a}_x$ we get

$$
\bar{a}_{x}^{(m)} = \bar{a}_{x} - \frac{m - 1}{2m} - \frac{m^{2} - 1}{12m^{2}} (\mu_{x} + \delta)
$$

Formulas for temporary and deferred annuities can be obtained by expressing them in terms of whole life annuities.

$$
\bar{a}_{x:\overline{m}}^{(m)} \approx \bar{a}_{x:\overline{m}} - \frac{m - 1}{2m} (1 - {}_{n}E_{x}) - \frac{m^{2} - 1}{12m^{2}} \left(\mu_{x} + \delta - {}_{n}E_{x} (\mu_{x + n} + \delta)\right) \tag{24.7}
$$

$$
{}_{n}\bar{a}_{x}^{(m)} \approx {}_{n}\bar{a}_{x} - \frac{m - 1}{2m} {}_{n}E_{x} - \frac{m^{2} - 1}{12m^{2}} {}_{n}E_{x} (\mu_{x + n} + \delta) \tag{24.8}
$$

EXAMPLE 24B (Same situation as Example 24A) Calculate $\bar{a}_{55}^{(4)}$ based on the Standard Ultimate Life Table with $i = 0.05$ using Woolhouse's formula, in two ways:

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 528 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

1. Using the exact value of $\mu_{55}$. The Standard Ultimate Life Table is based on Makeham's law with $A = 0.00022$, $B = 2.7 \times 10^{-6}$, and $c = 1.124$.
2. Approximating $\mu_{55}$ from the table.

SOLUTION: Based on the Makeham parameters,

$$
\mu_{55} = 0.00022 + 0.0000027(1.124^{55}) = 0.00189306
$$

Also, $\delta = \ln 1.05 = 0.048790$. Then

$$
\tilde{a}_{55}^{(4)} \approx 16.0599 - 0.375 - \frac{15}{192}(0.00189306 + 0.048790) = \boxed{15.6809404}
$$

The approximation for $\mu_{55}$ is $-0.5\ln l_{56} / l_{54} = -0.5\ln(97,651.2/98,022.4) = -0.5\ln 0.996213 = 0.00189704$. Then

$$
\tilde{a}_{55}^{(4)} \approx 16.0599 - 0.375 - \frac{15}{192}(0.00189704 + 0.048790) = \boxed{15.6809401}
$$

which is the same as the exact answer to 6 decimal places.

For continuous annuities $(m = \infty)$, the Woolhouse formula expressing them in terms of annual annuities is

$$
\tilde{a}_x \approx \tilde{a}_x - \frac{1}{2} - \frac{1}{12}(\mu_x + \delta) \tag{24.9}
$$

Actuarial Mathematics for Life Contingent Risks thinks Woolhouse's formula is so good, it could be a better way to calculate $A^{(m)}$ than assuming UDD. To use Woolhouse for whole life insurance and endowment insurance, calculate the EPV of a whole life annuity or a temporary annuity respectively, then use the annuity-to-insurance relationship to convert the annuity into an insurance. To use Woolhouse to calculate the EPV of a term insurance, calculate the EPV of the corresponding endowment insurance using Woolhouse and then subtract a pure endowment.

The next example compares using UDD to using Woolhouse to calculate the EPV of an insurance with benefits payable at the moment of death.

**EXAMPLE 24C** You are given

i) $A_{65} = 0.325$
ii) $i = 0.06$
iii) $p_{64} = 0.992$
iv) $p_{65} = 0.983$

Approximate $\tilde{A}_{65}$ in two ways:

1. Assuming uniform distribution of deaths between integral ages.
2. Using Woolhouse's formula on annuities.

SOLUTION: Using UDD, $\tilde{A}_{65} = \frac{0.06}{\ln 1.06}(0.325) = \boxed{0.33466}$. Using Woolhouse,

$$
\begin{aligned}
\tilde{a}_{65} &amp;= \frac{1 - 0.325}{0.06/1.06} = 11.925 \\
\mu_{65} &amp;\approx -0.5(\ln 0.992 + \ln 0.983) = 0.0125892 \\
\tilde{a}_{65} &amp;\approx 11.925 - 0.5 - \frac{1}{12}(\ln 1.06 + 0.0125892) = 11.419095 \\
\tilde{A}_{65} &amp;\approx 1 - (\ln 1.06)(11.419095) = \boxed{0.33462}
\end{aligned}
$$

A whole life annuity-immediate is 1 less than whole life annuity-due. If $i = 0$, $a_x$ is curtate life expectancy and $\tilde{a}_x$ is complete life expectancy, so we get

$$
\hat{e}_x \approx e_x + \frac{1}{2} - \frac{1}{12}\mu_x \tag{24.10}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 529 -->

24.2. WOOLHOUSE'S FORMULA
507

Table 24.1: Summary of formulas relating $1/m$thly annuities to annual annuities

|  Assuming UDD |   |
| --- | --- |
|  $\bar{a}_{x}^{(m)} = \alpha(m)\bar{a}_{x} - \beta(m)$ | (24.2)  |
|  $\bar{a}_{x;\overline{m}}^{(m)} = \alpha(m)\bar{a}_{x;\overline{m}} - \beta(m)(1 - {}_{n}E_{x})$ | (24.3)  |
|  $_{n}|\bar{a}_{x}^{(m)} = \alpha(m)_{n|}\bar{a}_{x} - \beta(m)_{n}E_{x}$ | (24.4)  |
|  where |   |
|  $\alpha(m) = \frac{id}{i^{(m)}d^{(m)}}$ |   |
|  $\beta(m) = \frac{i - i^{(m)}}{i^{(m)}d^{(m)}}$ |   |
|  Woolhouse formula with two terms |   |
|  $\bar{a}_{x}^{(m)} \approx \bar{a}_{x} - \frac{m-1}{2m}$ | (24.1)  |
|  $\bar{a}_{x} \approx \bar{a}_{x} - \frac{1}{2}$ |   |
|  $\bar{a}_{x;\overline{m}}^{(m)} \approx \bar{a}_{x;\overline{m}} - \frac{m-1}{2m}(1 - {}_{n}E_{x})$ |   |
|  $_{n}|\bar{a}_{x}^{(m)} \approx {}_{n}|\bar{a}_{x} - \frac{m-1}{2m}{}_{n}E_{x}$ |   |
|  Woolhouse formula with three terms |   |
|  $\bar{a}_{x}^{(m)} \approx \bar{a}_{x} - \frac{m-1}{2m} - \frac{m^{2}-1}{12m^{2}}(\mu_{x}+\delta)$ | (24.5)  |
|  $\bar{a}_{x} \approx \bar{a}_{x} - \frac{1}{2} - \frac{1}{12}(\mu_{x}+\delta)$ | (24.9)  |
|  $\bar{a}_{x;\overline{m}}^{(m)} \approx \bar{a}_{x;\overline{m}} - \frac{m-1}{2m}(1 - {}_{n}E_{x}) - \frac{m^{2}-1}{12m^{2}}\left(\mu_{x}+\delta - {}_{n}E_{x}(\mu_{x+n}+\delta)\right)$ | (24.7)  |
|  $_{n}|\bar{a}_{x}^{(m)} \approx {}_{n}|\bar{a}_{x} - \frac{m-1}{2m}{}_{n}E_{x} - \frac{m^{2}-1}{12m^{2}}{}_{n}E_{x}(\mu_{x+n}+\delta)$ | (24.8)  |
|  $\hat{e}_{x} \approx e_{x} + \frac{1}{2} - \frac{1}{12}\mu_{x}$ | (24.10)  |
|  When an exact value of $\mu_{x}$ is not available, use the following approximation: |   |
|  $\mu_{x} \approx -\frac{1}{2}(\ln p_{x-1} + \ln p_{x})$ | (24.6)  |

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 530 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

# Exercises

## Uniform distribution of deaths assumption

24.1. [Based on 4-F86:15] You are given that deaths are uniformly distributed over each year of age.

The function  $_{10}\bar{a}_{25;\overline{10}]}^{(12)}$  equals  $\alpha (12)_{10}\bar{a}_{25;\overline{10} ]} - \beta (12)k$ .

Determine  $k$ .

(A)  $_{10}E_{25}$

(B)  $_{20}E_{25}$

(C)  $1 - _{10}E_{25}$

(D)  $1 - _{20}E_{25}$

(E)  $_{10}E_{25} - _{20}E_{25}$

24.2. You are given

i) Deaths are uniformly distributed over each year of age.

ii)  $_{5}\bar{a}_{x:\overline{10} ]} = 8$

iii)  $_{5}E_{x} = 0.90$

iv)  $_{15}E_{x} = 0.75$

v)  $i = 0$

Calculate  $_{5}\bar{a}_{x:\overline{10}]}^{(12)}$

24.3. You are given

i) Deaths are uniformly distributed over each year of age.

ii)  $_{5}\bar{a}_{x:\overline{10} ]} = 5.3$

iii)  $_{5}E_{x} = 0.60$

iv)  $_{15}E_{x} = 0.20$

v)  $i = 0.10$

Calculate  $_{5}\bar{a}_{x:\overline{10}]}^{(12)}$

24.4. You are given

i) Deaths are uniformly distributed over each year of age.

ii)  $A_{x}^{(2)} = 0.21$

iii)  $A_{x + 5}^{(2)} = 0.2125$

iv)  $A_{\overline{1}:\overline{5} ]}^{(2)} = 0.04$

v)  $d = 0.04$

Calculate  $\bar{a}_{x:\overline{5}]}^{(2)}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 531 -->

EXERCISES FOR LESSON 24
509

24.5. [150-S88:24] You are given:
i) $A_{x:\mathfrak{m}}^1 = 0.01419$
ii) $_nE_x = 0.54733$
iii) $i = 0.05$
iv) $\alpha(4) = 1.00019$
v) $\beta(4) = 0.38272$

Assume deaths are uniformly distributed over each year of age.

Calculate $\tilde{a}_{x:\mathfrak{m}}^{(4)}$.

(A) 8.83
(B) 9.00
(C) 9.04
(D) 9.10
(E) 9.38

24.6. [150-81-94:11] Which of the following is true, regardless of the assumption about deaths within each year of age?

I. $\tilde{A}_x = \frac{i}{\delta} A_x$
II. $\tilde{a}_x = \tilde{a}_{x:\overline{1} + \delta p_x \tilde{a}_{x+1}}$
III. $\tilde{a}_x = \alpha(\infty)\tilde{a}_x - \beta(\infty)$
IV. $\tilde{A}_x = 1 - \delta \tilde{a}_x$

(A) None
(B) I only
(C) II only
(D) III only
(E) IV only

Use the following information for questions 24.7 through 24.9:

|  You are given:  |
| --- |
|  i) $i = 0.05$  |
|  ii) Deaths are uniformly distributed over each year of age.  |
|  iii) $a_{x}^{(2)} = 14.500$  |

24.7. [150-82-94:34] Calculate $A_{x}^{(2)}$.

(A) 0.253
(B) 0.264
(C) 0.277
(D) 0.288
(E) 0.299

24.8. [150-82-94:35] Calculate $\tilde{a}_x$.

(A) 14.75
(B) 15.00
(C) 15.25
(D) 15.50
(E) 15.74

24.9. [150-82-94:36] Calculate $\tilde{A}_x$.

(A) 0.28
(B) 0.29
(C) 0.30
(D) 0.31
(E) 0.32

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 532 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

24.10. [Based on 4-F86:18] You are given

i)

|  x | āx | (Iā)x  |
| --- | --- | --- |
|  70 | 8.5688 | 59.9259  |
|  80 | 5.9348 | 29.5516  |

ii)  $_{10}E_{70} = 0.3286$
iii)  $\alpha (12) = 1.00028$
iv)  $\beta (12) = 0.46812$
v) Deaths are distributed uniformly over each year of age.

Calculate  $(I\bar{a})_{70:10}^{12}$ .

(A) 27

(B) 28

(C) 29

(D) 30

(E) 31

24.11. [150-F96:19] You are given:

i)  $\bar{a}_{88}^{(4)} = 17.287$
ii)  $A_{x} = 0.1025$
iii) Deaths are uniformly distributed over each year of age.

Calculate  $\bar{a}_x^{(4)}$

(A) 15.48

(B) 15.51

(C) 15.75

(D) 15.82

(E) 15.86

24.12. [SOA3-F03:9] For an annuity payable semiannually, you are given:

i) Deaths are uniformly distributed over each year of age.
ii)  $q_{69} = 0.03$
iii)  $i = 0.06$
iv)  $1000\bar{A}_{70} = 530$

Calculate  $\bar{a}_{69}^{(2)}$

(A) 8.35

(B) 8.47

(C) 8.59

(D) 8.72

(E) 8.85

24.13. You are given

i)  $\bar{a}_{\overline{x:101}} = 12.5$
ii)  $_{10}E_{x} = 0.6$
iii)  $i = 0.05$
iv) Deaths are uniformly distributed over each year of age.

Calculate  $\bar{a}_{\overline{x:101}}^{(4)}$

24.14. A special life annuity-immediate on (50) pays 10 per year on each anniversary starting with 1 year after the contract is purchased and 4 per year 6 months after the anniversary starting with 6 months after the contract is purchased.

You are given that  $i = 0.05$  and mortality follows the Standard Ultimate Life Table, with uniform distribution of deaths between integral ages.

Calculate the expected present value of this annuity.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 533 -->

EXERCISES FOR LESSON 24
511

# Woolhouse's formula

24.15. You are given:
i) $\tilde{a}_x = 12.5432$
ii) $\mu_x = 0.01$
iii) $\delta = 0.05$

Estimate $a_x$

(a) using Woolhouse's formula with two terms.
(b) using Woolhouse's formula with three terms.

24.16. You are given:
i) $A_{x:\overline{m}} = 0.693$
ii) ${}_nE_x = 0.566$
iii) $\mu_x = 0.008$
iv) $\mu_{x + n} = 0.025$
v) $\delta = 0.04$

Estimate $\tilde{a}_{x:\overline{m}}^{(4)}$

(a) using Woolhouse's formula with two terms.
(b) using Woolhouse's formula with three terms.

24.17. You are given:
i) $\tilde{a}_{x:\overline{101}} = 7.2500$
ii) $\delta = 0.05$
iii) ${}_{10}p_x = 0.8$
iv) $\mu_x = 0.011$
v) $\mu_{x + 10} = 0.032$

Estimate $\tilde{a}_{x:\overline{101}}^{(2)}$

(a) using Woolhouse's formula with two terms.
(b) using Woolhouse's formula with three terms.

24.18. John approximates values of $\tilde{a}_{80}^{(m)}$ using Woolhouse's formula with three terms. His results are:
$$
\tilde{a}_{80}^{(2)} = 8.29340 \quad \text{and} \quad \tilde{a}_{80}^{(4)} = 8.16715
$$

Calculate $\tilde{a}_{80}^{(12)}$ using Woolhouse's formula with three terms and using the same mortality and interest rate assumptions as John.

(A) 8.12525
(B) 8.10415
(C) 8.08345
(D) 8.06275
(E) 8.04135

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 534 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

24.19. You are given:

i) $\mu_{x} = 1 / (100 - x), 0 \leq x < 100$
ii) $\delta = 0.1$

Determine the absolute difference between the exact value of $\bar{a}_{60}$ and the value of $\bar{a}_{60}$ computed using the exact value of $\bar{a}_{60}$ in conjunction with Woolhouse's formula with three terms.

24.20. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Estimate $\frac{1}{20} \bar{a}_{45}^{(4)}$ using Woolhouse's formula with three terms and an approximation for the force of mortality.

24.21. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

(a) Calculate the actuarial present value of a 20-year term insurance on (55) using Woolhouse's formula to two terms.
(b) The force of mortality in the Standard Ultimate Life Table is based on $\mu_{x} = 0.00022 + 0.0000027(1.124^{x})$.

Calculate the actuarial present value of a 20-year term insurance on (55) using Woolhouse's formula to three terms.

Additional old SOA Exam LTAM questions: F18:2(d), F19:19, S20:10, F20:B1(a)

Multiple choice sample questions: 5.7

# Solutions

24.1. $\bar{a}_{35}^{(12)} = \alpha (12)\bar{a}_{35} - \beta (12)$

$$
\bar {a} _ {4 5} ^ {(1 2)} = \alpha (1 2) \bar {a} _ {4 5} - \beta (1 2)
$$

$$
{ } _ { 1 0 } \bar { a } _ { 2 5 : \overline { { 1 0 } } } = { } _ { 1 0 } E _ { 2 5 } \bar { a } _ { 3 5 } - { } _ { 2 0 } E _ { 2 5 } \bar { a } _ { 4 5 }
$$

$$
{ } _ { 1 0 } \bar { a } _ { 2 5 : \overline { { 1 0 } } } ^ { ( 1 2 ) } = { } _ { 1 0 } E _ { 2 5 } \bar { a } _ { 3 5 } ^ { ( 1 2 ) } - { } _ { 2 0 } E _ { 2 5 } \bar { a } _ { 4 5 } ^ { ( 1 2 ) }
$$

$$
= \alpha (1 2) _ {1 0} \bar {a} _ {2 5: \overline {{1 0}} ]} - \beta (1 2) (1 0 E _ {2 5} - 2 0 E _ {2 5}) \tag {E}
$$

24.2. With $i = 0$ and uniform distribution of deaths, the formulas using $\alpha$ and $\beta$ do not work. However, the simple approximation (formula (24.1)) is exact in this case, so

$$
{ } _ { 5 } \bar { a } _ { x : \overline { { 1 0 } } } ^ { ( 1 2 ) } = 8 - \frac { 1 1 } { 2 4 } ( 0 . 9 0 - 0 . 7 5 ) = \boxed { 7 , 9 3 1 2 5 }
$$

Otherwise, you could work it out from first principles. Since $i = 0$, the present value of the annuity is the sum of the payments. Within each year, $\frac{1}{12}$ of the deaths for that year occur each month. Those who die in the first month get $\frac{11}{12}$ less with the monthly annuity; those who die in the second month get $\frac{10}{12}$ less; etc. So the difference between the annuities is the probability of dying between duration 5 and 15, which is $0.90 - 0.75 = 0.15$ (since when $i = 0$, $E_x = p_x$), times

$$
\frac {1}{1 2} \left(\frac {1 1}{1 2} + \frac {1 0}{1 2} + \dots + \frac {1}{1 2} + 0\right) = \frac {1 1}{2 4}
$$

Thus we get the above solution.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 535 -->

EXERCISE SOLUTIONS FOR LESSON 24
513

24.3.
$$
i^{(12)} = 12(1.1^{1/12} - 1) = 0.0956897
$$
$$
d^{(12)} = 12(1 - (1/1.1)^{1/12}) = 0.0949327
$$
$$
\alpha(12) = \frac{(0.1^2)/1.1}{(0.0956897)(0.0949327)} = 1.000752
$$
$$
\beta(12) = \frac{0.1 - 0.0956897}{(0.0956897)(0.0949327)} = 0.474491
$$
$$
5|\tilde{a}_{x:\overline{10}|}^{(12)} = (1.000752)(5.3) - 0.474491(0.60 - 0.20) = \boxed{5.114189}
$$

24.4. We need $A_{x:5|}^{(2)}$.

$$
A_{x}^{(2)} = A_{\frac{1}{2},5|}^{(2)} + 5E_{x} A_{x+5}^{(2)}
$$
$$
0.21 = 0.04 + 5E_{x}(0.2125)
$$
$$
5E_{x} = 0.8
$$
$$
A_{x:5|}^{(2)} = 0.04 + 0.8 = 0.84
$$
$$
d^{(2)} = 2(1 - (1 - 0.04)^{0.5}) = 0.040408
$$
$$
\tilde{a}_{x:5|}^{(2)} = \frac{1 - A_{x:5|}^{(2)}}{d^{(2)}}
$$
$$
= \frac{1 - 0.84}{0.040408} = \boxed{3.95959}
$$

Uniform distribution of deaths is not needed here.

24.5.
$$
\tilde{a}_{x:11} = \frac{1 - (0.01419 + 0.54733)}{0.05/1.05} = 9.20808
$$
$$
\tilde{a}_{x:11|}^{(4)} = 1.00019(9.20808) - 0.38272(1 - 0.54733) = \boxed{9.0366} \quad \text{(C)}
$$

24.6. I and III require uniform distribution of deaths; II is false since $\delta$ should be $v$. (E)

24.7.
$$
\tilde{a}_{x}^{(2)} = a_{x}^{(2)} + 0.5 = 15
$$
$$
A_{x}^{(2)} = 1 - d^{(2)}\tilde{a}_{x}^{(2)} = 1 - 0.04820(15) = \boxed{0.27700} \quad \text{(C)}
$$

24.8.
$$
\tilde{a}_{x}^{(2)} = a_{x}^{(2)} + \frac{1}{2} = 15
$$
$$
\tilde{a}_{x} = \frac{15 + 0.25617}{1.00015} = \boxed{15.2585} \quad \text{(C)}
$$

More precise values of $\alpha(2)$ and $\beta(2)$ would result in an answer that rounds to 15.25. Perhaps the tables used at the time of this exam had those functions to 6 decimal places instead of 5.

24.9. We have $A_{x}^{(2)}$ from two exercises ago. Then

$$
\tilde{A}_{x} = \frac{i^{(2)}}{\delta} A_{x}^{(2)} = \frac{0.04939}{0.04879}(0.277) = \boxed{0.2804} \quad \text{(A)}
$$

24.10. The increasing annuity can be written as a sum of a 10-year annuity starting at 70, a 9-year annuity starting at 71, etc. Thus to transform it into monthly values, it is multiplied by $\alpha(12)$, and $\beta(12)$ times an appropriate difference of pure endowment factors is subtracted:

$$
(I\tilde{a}_{70:\overline{10}|}^{(12)} = \sum_{n=0}^{9} n|\tilde{a}_{70:\overline{10-n}|}^{(12)}) \\
= \sum_{n=0}^{9} \alpha(12)_{n}|\tilde{a}_{70:\overline{10-n}|} - \beta(12) \sum_{n=0}^{9} \left(nE_{70} - 10E_{70}\right)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 536 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

$$
= \alpha (12)(I \bar{a})_{70;\overline{101}} - \beta (12)(\bar{a}_{70;\overline{101}} - 10_{10}E_{70})
$$

$$
(I \bar{a})_{70;\overline{101}} = 59.9259 - 0.3286(29.5516 + 10(5.9348)) = 30.7135
$$

$$
\bar{a}_{70;\overline{101}} = 8.5688 - 0.3286(5.9348) = 6.6186
$$

$$
(I \bar{a})_{70;\overline{101}}^{(12)} = 1.00028(30.7135) - 0.46812(6.6186 - 3.286) = \boxed{29.1620} \quad \text{(C)}
$$

24.11. $\bar{a}_{\overline{101}}^{(4)} = 1 / d^{(4)}$, so $d^{(4)} = 1 / 17.287 = 0.05785$. You can derive $i$ from

$$
d^{(4)} = \frac{1}{17.287} = 0.05785
$$

$$
v = (1 - d^{(4)}/4)^4 = 0.94340
$$

$$
i = \frac{1}{v} - 1 = 0.06
$$

Therefore,

$$
i^{(4)} = 4(1.06^{1/4} - 1) = 0.05870
$$

$$
A_x^{(4)} = \frac{i}{i^{(4)}} A_x = \frac{0.06}{0.05870}(0.1025) = 0.10478
$$

$$
\bar{a}_x^{(4)} = \frac{1 - A_x^{(4)}}{d^{(4)}} = (1 - 0.10478)(17.287) = \boxed{15.4757} \quad \text{(A)}
$$

24.12. The official solution uses the formulas for converting annual annuities into $1/m$thly annuities, and that is the shortest method. And at the time the exam was given, the interest tables were for $6\%$ interest. As an alternative for those who prefer not to memorize them, however, let's do this by converting annual insurances into $1/m$thly insurances.

We first turn $\bar{A}_{70}$ into curtate.

$$
1000A_{70} = (1000)\frac{\ln 1.06}{0.06}\bar{A}_{70} = \frac{0.05827}{0.06}(530) = 514.72
$$

We recursively calculate $A_{69}$.

$$
A_{69} = v q_{69} + v p_{69} A_{70} = \frac{0.03 + 0.97(0.51472)}{1.06} = 0.49932
$$

We turn $A_{69}$ into semiannual.

$$
A_{69}^{(2)} = \frac{i}{i^{(2)}} A_{69} = \frac{0.06}{0.05913}(0.49932) = 0.50668
$$

We turn this into an annuity.

$$
\bar{a}_{69}^{(2)} = \frac{1 - A_{69}^{(2)}}{d^{(2)}} = \frac{1 - 0.50668}{0.05743} = \boxed{8.59} \quad \text{(C)}
$$

24.13. Split the annuity into a 10-year certain annuity and a deferred life annuity.

$$
\bar{a}_{\overline{101}} = \frac{1 - (1/1.05^{10})}{0.05/1.05} = 8.10782
$$

$$
_{101}\bar{a}_x = 12.5 - 8.10782 = 4.39218
$$

Convert each piece to quarterly.

$$
\bar{a}_{\overline{101}}^{(4)} = \frac{d}{d^{(4)}}\bar{a}_{\overline{101}} = 0.98196(8.10782) = 7.96156
$$

$$
_{101}\bar{a}_x^{(4)} = \alpha(4)_{101}\bar{a}_x - \beta(4)_{101}E_x = 1.00019(4.39218) - 0.38272(0.6) = 4.16338
$$

$$
\bar{a}_{\overline{x};\overline{101}}^{(4)} = 7.96156 + 4.16338 = \boxed{12.1249}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 537 -->

EXERCISE SOLUTIONS FOR LESSON 24
515

24.14. Here are two methods for solving this.

One method is to calculate $10a_{50} + 4_{0.5i}\bar{a}_{50}$, where the symbol $0.5i\bar{a}_{50}$ is used to indicate the expected present value at age 50 of payments of 1 at age 50.5, 51.5, 52.5, ... (This is not the standard meaning of the symbol.) $a_{50} = \bar{a}_{50} - 1 = 17.0245 - 1 = 16.0245$ from the Standard Ultimate Life Table, while

$$
\begin{array}{l}
_{0.5i}\bar{a}_{50} = \sum_{t=0}^{\infty} v^{t+0.5} \frac{l_{50.5+t}}{l_{50}} \\
= v^{0.5} \sum_{t=0}^{\infty} v^{t} \frac{l_{50.5+t}}{l_{50}}
\end{array}
$$

By uniform distribution of deaths, $l_{50.5 + t} = (l_{50 + t} + l_{51 + t}) / 2$, so

$$
\begin{array}{l}
_{0.5i}\bar{a}_{50} = \frac{v^{0.5}}{2} \sum_{t=0}^{\infty} v^{t} \left(\frac{l_{50+t}}{l_{50}} + \frac{l_{51+t}}{l_{50}}\right) \\
= \frac{v^{0.5}}{2} \left(\bar{a}_{50} + (1 + i) \sum_{t=0}^{\infty} v^{t+1} \frac{l_{51+t}}{l_{50}}\right) \\
= \frac{v^{0.5}}{2} \left(\bar{a}_{50} + (1 + i) \sum_{t=1}^{\infty} v^{t} \frac{l_{50+t}}{l_{50}}\right) \\
= \frac{v^{0.5}}{2} (\bar{a}_{50} + (1 + i)a_{50}) \\
= \frac{1}{2(1.05^{0.5})} (17.0245 + 1.05(16.0245)) \\
= 0.487950(17.0245 + 16.8257) = 16.5172
\end{array}
$$

The EPV of the annuity is then $10(16.0245) + 4(16.5172) = 226.3138$.

Another method is to calculate $6a_{50} + 8a_{50}^{(2)}$, since the payments can be looked at as an annual life annuity-immmediate of 6 per year plus a semi-annual life annuity-immmediate of 8 per year (or 4 per half-year).

$$
a_{50} = \bar{a}_{50} - 1 = 17.0245 - 1 = 16.0245
$$

$$
\alpha(2) = \frac{(0.05)(0.047619)}{(0.0493902)(0.0481999)} = 1.0001488
$$

$$
\beta(2) = \frac{0.05 - 0.0493902}{(0.0493902)(0.0481999)} = 0.2561738
$$

$$
\begin{array}{l}
a_{50}^{(2)} = \bar{a}_{50}^{(2)} - 0.5 \\
= \alpha(2) \bar{a}_{50} - \beta(2) - 0.5 \\
= 1.0001488(17.0245) - 0.2561738 - 0.5 = 16.2709
\end{array}
$$

Then $6(16.0245) + 8(16.2709) = 226.3139$. The slight difference is due to rounding.

24.15. With two terms:

$$
\bar{a}_x \approx \bar{a}_x + \frac{1}{2} = 13.0432
$$

$$
a_x \approx 13.0482 - 1 = 12.0432
$$

With three terms:

$$
\begin{array}{l}
\bar{a}_x \approx \bar{a}_x + \frac{1}{2} + \frac{1}{12} (\mu_x + \delta) \\
= 12.5432 + 0.5 + 0.005 = 13.0482
\end{array}
$$

$$
a_x \approx 13.0482 - 1 = 12.0482
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 538 -->

24. ANNUITIES: 1/m-THLY PAYMENTS

24.16.
$$
d = 1 - e^{-\delta} = 1 - e^{-0.04} = 0.039211
$$
$$
\bar{a}_{x;m} = \frac{1 - 0.693}{0.039211} = 7.829523
$$
With two terms:
$$
\bar{a}_{x;m}^{(4)} = 7.829523 - \frac{3}{8}(1 - 0.566) = \boxed{7.6668}
$$
With three terms:
$$
\bar{a}_{x;m}^{(4)} = 7.829523 - \frac{3}{8}(1 - 0.566) - \frac{4^2 - 1}{12(4^2)}\left(0.04 + 0.008 - 0.566(0.04 + 0.025)\right) = \boxed{7.6659}
$$

24.17.
$$
_{10}E_x = 0.8e^{-10(0.05)} = 0.485225
$$
With two terms:
$$
\bar{a}_{x;101}^{(2)} = 7.2500 - \frac{1}{4}(1 - 0.485225) = \boxed{7.1213}
$$
With three terms:
$$
\bar{a}_{x;101}^{(2)} = 7.2500 - \frac{1}{4}(1 - 0.485225) - \frac{3}{48}\left(0.05 + 0.011 - 0.485225(0.05 + 0.032)\right) = \boxed{7.1200}
$$

24.18. By Woolhouse's formula,
$$
\bar{a}_{80}^{(2)} = \bar{a}_{80} - \frac{1}{4} - \frac{3}{48}(\mu_{80} + \delta)
$$
$$
\bar{a}_{80}^{(4)} = \bar{a}_{80} - \frac{3}{8} - \frac{15}{192}(\mu_{80} + \delta)
$$
Plug in the given values and subtract the second equation from the first to obtain $\mu_{80} + \delta$.
$$
8.29340 = \bar{a}_{80} - 0.25 - \frac{1}{16}(\mu_{80} + \delta)
$$
$$
8.16715 = \bar{a}_{80} - 0.375 - \frac{15}{192}(\mu_{80} + \delta)
$$
$$
0.12625 = 0.125 + \frac{3}{192}(\mu_{80} + \delta)
$$
$$
\mu_{80} + \delta = \frac{0.00125}{3/192} = 0.08
$$
Now we can calculate $\bar{a}_{80}^{(12)}$.
$$
\begin{aligned}
\bar{a}_{80}^{(12)} &amp;= \bar{a}_{80} - \frac{11}{24} - \frac{143}{1728}(\mu_{80} + \delta) \\
&amp;= \bar{a}_{80}^{(2)} + \frac{1}{4} + \frac{1}{16}(\mu_{80} + \delta) - \frac{11}{24} - \frac{143}{1728}(\mu_{80} + \delta) \\
&amp;= 8.29340 + 0.25 + 0.0625(0.08) - \frac{11}{24} - \frac{143}{1728}(0.08) = \boxed{8.08345} \quad \text{(C)}
\end{aligned}
$$

24.19. Using the formulas for uniform survival distribution, the exact value is
$$
\bar{A}_{60} = \frac{1 - e^{-40(0.1)}}{40(0.1)} = 0.245421
$$
$$
\bar{a}_{60} = \frac{1 - 0.245421}{0.1} = 7.545789
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 539 -->

EXERCISE SOLUTIONS FOR LESSON 24
517

The exact value of $\bar{a}_{60}$ is

$$
\begin{array}{l}
d = 1 - e^{-0.1} = 0.095163 \\
i = \frac{1}{v} - 1 = 0.105171 \\
A_{60} = \frac{1 - e^{-40(0.1)}}{40(0.105171)} = 0.233355 \\
\bar{a}_{60} = \frac{1 - 0.233355}{0.095163} = 8.056165 \\
\end{array}
$$

Using Woolhouse's formula,

$$
\bar{a}_{60} \approx 8.056165 - 0.5 - \frac{0.1 + 1/40}{12} = 7.545749
$$

The difference is 0.00004.

24.20.

$$
\begin{array}{l}
20|\bar{a}_{45} = \bar{a}_{45} - \bar{a}_{45:20} = 17.8162 - 12.9526 = 4.8771 \\
\mu_{65} \approx -0.5 \ln \left(\frac{94,020.3}{95,082.5}\right) = 0.0056171 \\
20|\bar{a}_{45}^{(4)} \approx 4.8771 - \frac{3}{8}(0.35994) - \frac{15}{192}(0.35994)(0.0056171 + \ln 1.05) = \boxed{4.7406} \\
\end{array}
$$

24.21.

(a)

$$
\begin{array}{l}
\bar{a}_{55:20} = 12.6737 \\
\bar{a}_{55:20} = a_{55:20} - 0.5(1 - 20E_{55}) \\
= 12.6737 - 0.5(1 - 0.32819) = 12.3378 \\
\end{array}
$$

$$
\begin{array}{l}
\bar{A}_{55:20} = 1 - \delta \bar{a}_{55:20} \\
= 1 - (\ln 1.05)(12.3378) = 0.39804 \\
\bar{A}_{55:20}^1 = 0.39804 - 0.32819 = \boxed{0.06985} \\
\end{array}
$$

(b)

$$
\mu_{55} = 0.00022 + 0.0000027(1.124^{55}) = 0.001893
$$

$$
\mu_{75} = 0.00022 + 0.0000027(1.124^{75}) = 0.017552
$$

$$
\begin{array}{l}
\bar{a}_{55:20} = 12.6737 - 0.5(1 - 20E_{55}) - \frac{1}{12}(\mu_{55} + \delta - 20E_{55}(\mu_{75} + \delta)) \\
= 12.3378 - \frac{1}{12}(0.001893 + \ln 1.05 - 0.32819(0.017552 + \ln 1.05)) \\
= 12.3354 \\
\end{array}
$$

$$
\bar{A}_{55:20} = 1 - (\ln 1.05)(12.3354) = 0.39816
$$

$$
\bar{A}_{55:20}^1 = 0.39816 - 0.32819 = \boxed{0.06997}
$$

For comparison, under UDD, $\bar{A}_{55:20}^1 = (0.05 / 1.05)(0.39649 - 0.32819) = 0.06999$.

![img-0.jpeg](_assets/Lesson 24 - Annuities - $1-m$-thly Payments/p539-i0-img-0.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 540 -->

^{}[]



<!-- page 541 -->

# Part VI

# Premiums



<!-- page 542 -->

^{}[]
