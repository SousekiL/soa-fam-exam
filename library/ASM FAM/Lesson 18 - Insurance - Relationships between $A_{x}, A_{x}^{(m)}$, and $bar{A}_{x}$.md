<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 18 Insurance: Relationships between $A_{x}, A_{x}^{(m)}$, and $\bar{A}_{x}$ -->



<!-- page 399 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 18

# Insurance: Relationships between $A_{x}$, $A_{x}^{(m)}$, and $\bar{A}_{x}$

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 4.5

In practice, mortality rates are available only for integral ages. This only allows computation of insurance payable at the end of the year. However, insurance pays at the moment of death. Hence a formula to go from the former to the latter is needed.

We will also discuss formulas relating $1/m$thly insurances (those with superscript $(m)$) to end-of-year insurances.

We will discuss two methods.

## 18.1 Uniform distribution of deaths

The first method assumes uniform distribution of deaths between integral ages. You will recognize questions of this type on the exam because they always state that uniform distribution of deaths within each year of age is assumed.

Let's start with insurances payable at moment of death as a function of insurances payable at end of year of death. Under UDD, the fractional portion of the death time is independent of the year of death, so it suffices to work with the present value of the benefit paid if death occurs in a specific year. If the benefit is paid at the end of the year, the present value at the beginning of the year is $vq_x$. If it is paid at the moment of death, the present value of the benefit at the beginning of the year is

$$
\int_{0}^{1} v^{t} _{t} p_{x} \mu_{x + t} \, \mathrm{d}t = \int_{0}^{1} v^{t} q_{x} \, \mathrm{d}t = q_{x} \frac{v - 1}{\ln v} = q_{x} \left(\frac{d}{\delta}\right)
$$

Therefore, the ratio of the EPV of $\bar{A}_x$ to $A_{x}$ is

$$
\frac{q_{x} d / \delta}{q_{x} v} = \frac{i}{\delta}
$$

and $\bar{A}_x = \frac{i}{\delta} A_x$.

This formula applies to whole life, term life, deferred life, and even to annually increasing and decreasing insurances. All of the following formulas are correct under UDD:

$$
\bar{A}_{x} = \frac{i}{\delta} A_{x} \tag{18.1}
$$

$$
\bar{A}_{x;m}^{1} = \frac{i}{\delta} A_{x;m}^{1} \tag{18.2}
$$

$$
_{m}^{1} \bar{A}_{x} = \frac{i}{\delta} _{m}^{1} A_{x} \tag{18.3}
$$

For endowment insurances, only the term insurance is multiplied by $i / \delta$, not the pure endowment:

$$
\bar{A}_{x;m} = \frac{i}{\delta} A_{x;m}^{1} + A_{x;m} \tag{18.4}
$$

Notice that under uniform distribution of deaths, a one-year term insurance payable at the moment of death has expected present value

$$
\bar{A}_{x;m}^{1} = \left(\frac{i}{\delta}\right) A_{x;m}^{1} = \frac{i v q_{x}}{\delta} = \frac{d q_{x}}{\delta}
$$



<!-- page 400 -->

18. INSURANCE: RELATIONSHIPS BETWEEN $A_{x}, A_{x}^{(m)}$, AND $\tilde{A}_{x}$

Similarly, for an $1/m$thly insurance, the present value of the benefits at the beginning of each year is $q_{x}$ times

$$
\sum_{j=1}^{m} \frac{v^{j/m}}{m} = \frac{1}{m} \frac{v^{1/m} - v^{(m+1)/m}}{1 - v^{1/m}} = \frac{v^{1/m} d}{d^{(m)}}
$$

where in the denominator, we used $v = (1 - d^{(m)}/m)^{m}$. Dividing this by $v$, and using that $i^{(m)}v^{1/m} = d^{(m)}$, we get

$$
A_{x}^{(m)} = \frac{i}{i^{(m)}} A_{x} \tag{18.5}
$$

and formulas similar (18.1)-(18.4) may be written for term insurance, deferred insurance, and endowment insurance.

You can use the formulas for converting insurances payable at the end of the year of death to insurances payable at moment of death to evaluate the variance of insurances payable at the moment of death. Recall that $\tilde{A}_x$ and $\tilde{A}_x$ are insurances at twice the force of interest, so the former is equal to the latter times $\tilde{i} / \tilde{o}$, where the presuperscript 2 on $i$ and $\tilde{o}$ means to evaluate the function at twice the force of interest. Since $\tilde{o}$ is the force of interest, $\tilde{o} = 2\tilde{o}$. Since $1 + i = e^{\tilde{o}}$,

$$
1 + \tilde{i} = e^{2\tilde{o}} = (1 + i)^{2} = 1 + 2i + i^{2}
$$

so $\tilde{i} = 2i + i^{2}$. Therefore

$$
\tilde{A}_{x} = \frac{2i + i^{2}}{2\tilde{o}} \tilde{A}_{x} \tag{18.6}
$$

Since this derivation is easy, you may prefer not to bother memorizing this formula.

**EXAMPLE 18A** You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) Deaths are uniformly distributed between integral ages.
iii) $i = 0.04$

Calculate $\tilde{A}_{67:21}$.

**SOLUTION**: Since the interest rate isn't 0.05, we can only use the table's mortality functions.

$$
\begin{array}{l}
q_{67} = 0.00741 \\
q_{68} = 0.00830 \\
\phantom{0.00741} \frac{1}{q_{67}} = (1 - 0.00741)(0.00830) = 0.00824 \\
\phantom{0.00824} 2p_{67} = 1 - q_{67} - \frac{1}{1} q_{67} = 1 - 0.00741 - 0.00824 = 0.98435 \\
A_{67:21}^{1} = \frac{0.00741}{1.04} + \frac{0.00824}{1.04^{2}} = 0.01474 \\
A_{67:21}^{1/2} = \frac{0.98435}{1.04^{2}} = 0.91009 \\
\tilde{A}_{67:21} = \frac{i}{\tilde{o}} A_{67:21}^{1} + A_{67:21} \\
= \left(\frac{0.04}{\ln 1.04}\right) 0.01474 + 0.91009 = \boxed{0.92512}
\end{array}
$$

![img-0.jpeg](_assets/Lesson 18 - Insurance - Relationships between $A_{x}, A_{x}^{(m)}$, and $bar{A}_{x}$/p400-i0-img-0.jpeg)

**Quiz 18-1** A 20-year endowment insurance on (45) pays 1000 at the moment of death if death occurs within 10 years, 500 at the moment of death if it occurs after 10 years, and 500 at the end of 20 years if the insured is alive. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) Deaths are uniformly distributed between integral ages.
iii) $i = 0.05$

Calculate the expected present value of the endowment insurance.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 401 -->

18.2. CLAIMS ACCELERATION APPROACH
379

Table 18.1: Summary of formulas relating insurances payable at moment of death to insurances payable at the end of the year of death assuming uniform distribution of deaths

|  $\bar{A}_x = \frac{i}{\delta} A_x$ | (18.1)  |
| --- | --- |
|  $\bar{A}_{1:m}^1 = \frac{i}{\delta} A_{1:m}^1$ | (18.2)  |
|  $n|\bar{A}_x = \frac{i}{\delta} n| A_x$ | (18.3)  |
|  $\bar{A}_{x:m} = \frac{i}{\delta} A_{1:m}^1 + A_{x:m}$ | (18.4)  |
|  $A_x^{(m)} = \frac{i}{i^{(m)}} A_x$ | (18.5)  |
|  $\bar{A}_x^2 = \frac{2i + i^2}{2\delta} A_x$ | (18.6)  |

An exam question would want you to do more than multiply $i / \delta$ by something, so this topic would be combined with something else.

## 18.2 Claims acceleration approach

So far there have been no exam questions on the claims acceleration approach.

A more ad hoc method for relating continuous and $1/m$thly insurances to annual ones is to estimate the discount factor between the end of the year and the benefit payment time. It is assumed that for deaths occurring in a given year, on the average the benefit (or "claim") is paid at the average of the times it could be paid at. A benefit paid at the moment of death could be paid at any time, so the average payment time is the midpoint of the year and one-half a year's interest is gained, so

$$
\bar{A}_x = (1 + i)^{0.5} A_x
$$

For a $1/m$thly benefit, the average time of payment for the benefit over a year, since there are $m$ possible times for payment, is

$$
\frac{1}{m} \sum_{j=1}^{m} \frac{j}{m} = \frac{m(m+1)}{2m^2} = \frac{m+1}{2m}
$$

so the acceleration of the benefit is the complement of this, or $(m-1)/2m$, and

$$
A_x^{(m)} = (1 + i)^{(m-1)/2m} A_x
$$

Just like in the first approach, the acceleration factor is only applied to the insurance part, not the pure endowment part of an endowment insurance.

**EXAMPLE 18B** [Same data as Example 18A] You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.04$

Calculate $\bar{A}_{67:21}$ using the claims acceleration approach.

**SOLUTION**: Everything is the same as the solution to Example 18A except for the last two lines:

$$
\bar{A}_{67:21} = 1.04^{0.5} A_{67:21}^{1} + A_{67:21}^{1} = (1.01980)(0.01474) + 0.91009 = 0.92512
$$

Same answer to 5 decimal places, because the mortality component is small. Note that $i / \delta = 1.01987$ and $(1 + i)^{0.5} = 1.01980$, a very small difference.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 402 -->

18. INSURANCE: RELATIONSHIPS BETWEEN
A_{x}, A_{x}^{(m)}, AND \tilde{A}_{x}

Table 18.2: Summary of Formulas Relating Insurances Payable at Moment of Death to Insurances Payable at the End of the Year of Death Using Claims Acceleration Approach

|  A̅x = (1 + i)0.5Ax  |
| --- |
|  A̅x̂:π = (1 + i)0.5A̅x̂:π  |
|  n|A̅x = (1 + i)0.5n|Ax  |
|  A̅x̂:π = (1 + i)0.5A̅x̂:π + A̅x̂:π  |
|  A̅x̂(m) = (1 + i)(m-1)/2mAx  |
|  2A̅x = (1 + i)(2Ax)  |

No questions on the claim acceleration approach have appeared on the exams, and none of the SOA sample questions uses it.

# Exercises

18.1. [150-81-94:1] You are given:

i) Deaths are uniformly distributed over each year of age.
ii)  $i = 0.10$
iii)  $q_{x} = 0.05$
iv)  $q_{x + 1} = 0.08$

Calculate  $\tilde{A}_{1 - 21}^1$

(A) 0.103

(B) 0.108

(C) 0.111

(D) 0.114

(E) 0.119

18.2. [150-81-94:25] You are given:

i)  $S_0(40) = 0.500$
ii)  $S_0(41) = 0.475$
iii)  $i = 0.06$
iv)  $\tilde{A}_{41} = 0.54$
v) Deaths are uniformly distributed over each year of age.

Calculate  $A_{40}$

(A) 0.483

(B) 0.517

(C) 0.523

(D) 0.531

(E) 0.645

18.3. You are given:

i) Mortality follows the Standard Ultimate Mortality Model.
ii) Deaths are uniformly distributed between integral ages.
iii)  $i = 0.05$

Calculate  $A_{50}^{(12)}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 403 -->

EXERCISES FOR LESSON 18
381

18.4. You are given:
i) $1000A_{60:2\overline{1}1} = 389.00$
ii) $v = 0.95$
iii) $20p_{60} = 0.75000$

Calculate $1000A_{60:2\overline{1}1}^{(2)}$ using the claims acceleration approach.

18.5. Let $Z$ be the present-value random variable for a standard 30-year endowment insurance on $(x)$ which pays a death benefit of 1000 at the moment of death.

You are given:
i) A special 30-year endowment insurance on $(x)$ pays a death benefit of 1000 at the end of the year of death. The pure endowment is 500. The expected present value of this endowment is 260.
ii) Another special 30-year endowment insurance on $(x)$ pays a death benefit of 1000 at the end of the year of death. The pure endowment is 750. The expected present value of this endowment is 320.
iii) Deaths are assumed to be uniformly distributed between integral ages.
iv) $i = 0.04$

Calculate $E[Z]$.

18.6. [150-F88:25] You are given:
i) $A_{x} = 0.25$
ii) $A_{x + 20} = 0.40$
iii) $A_{x:2\overline{1}1} = 0.55$
iv) $i = 0.03$

Assume deaths are uniformly distributed over each year of age.

Calculate $1000\hat{A}_{x:2\overline{1}1}$.

(A) 550
(B) 551
(C) 552
(D) 553
(E) 554

18.7. [CAS4-F82:21] The net single premium of a $10,000 20-year endowment insurance policy issued to a life age 45 is $5,880$.

The insurance provides for the payment of the death benefit at the end of the year of death. The effective annual rate of interest is $3\%$.

Calculate the net single premium for the same policy if the death benefit is payable at the moment of death.

(A) Less than $5,910
(B) At least $5,910 but less than $5,940
(C) At least $5,940 but less than $5,970
(D) At least $5,970
(E) Cannot be determined from the information given

18.8. A special whole life insurance policy on (40) pays a benefit of 1000. The benefit is paid at the end of the year of death if death occurs within 20 years. Otherwise it is paid at the moment of death.

You are given:
i) Mortality follows the Standard Ultimate Life Table.
ii) Deaths are uniformly distributed within each year of age.
iii) $i = 0.05$

Calculate the expected present value of the insurance.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 404 -->

18. INSURANCE: RELATIONSHIPS BETWEEN $A_{x}, A_{x}^{(m)}$, AND $\tilde{A}_{x}$

18.9. [150-83-96:8] You are given:

i) $q_{x} = 0.10$
ii) $q_{x + 1} = 0.20$
iii) $i = 0.12$
iv) Deaths are uniformly distributed over each year of age.

Calculate $\tilde{A}_{x;\underline{2}}$. (A) 0.206

(B) 0.209

(C) 0.218

(D) 0.224

(E) 0.232

18.10. [150-S98:8] You are given:

i) $q_{x} = 0.20$
ii) $q_{x + 1} = 0.40$
iii) $i = 0.12$
iv) Deaths are uniformly distributed over each year of age.

Calculate $\tilde{A}_{x;\underline{2}}$. (A) 0.369

(B) 0.384

(C) 0.398

(D) 0.407

(E) 0.414

18.11. You are given that $_{20} \tilde{A}_x = 0.45458$ and $i = 0.06$.

Using the claims acceleration approach, compute $_{20} A_{x}^{(6)}$.

18.12. Z is the present-value random variable for a 10-year endowment insurance on (38) paying 1 at the earlier of the moment of death and the end of 10 years.

You are given:

i) Mortality follows the Standard Ultimate Life Table
ii) Deaths are uniformly distributed between integral ages.
iii) $i = 0.05$

Calculate $\operatorname{Var}(Z)$.

18.13. You are given:

i) Z is the present value random variable of a 20-year term life insurance of 1 on (x) paying death benefits at the moment of death.
ii) Deaths are uniformly distributed over each year of age.
iii) The following values:

$$
A_{x;\underline{20}} = 0.558
$$

$$
A_{x;\underline{20}}^2 = 0.332
$$

$$
A_{x;\underline{20}}^2 = 0.115
$$

$$
20p_x = 0.8
$$

Calculate $\operatorname{Var}(Z)$

Additional old SOA Exam LTAM questions: F19:B1(b), S21-1:7

Multiple choice sample questions: 4.5, 4.21

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 405 -->

EXERCISE SOLUTIONS FOR LESSON 18
383

# Solutions

18.1. Calculate the EPV of a 2-year term insurance, then multiply it by $i / \delta$.

$$
A _ {\pm : 2 1} ^ {1} = \frac {0 . 0 5}{1 . 1 0} + \frac {(0 . 9 5) (0 . 0 8)}{1 . 1 0 ^ {2}} = 0. 1 0 8 2 6 4
$$

$$
\bar {A} _ {\pm : 2 1} ^ {1} = \frac {0 . 1}{\ln 1 . 1} (0. 1 0 8 2 6 4) = \boxed {0. 1 1 3 5 9 2} \quad (\mathbf {D})
$$

18.2. We first calculate $A_{41}$:

$$
A _ {4 1} = 0. 5 4 \left(\frac {\delta}{i}\right) = \frac {0 . 5 4}{1 . 0 2 9 7 1} = 0. 5 2 4 4 2
$$

and then calculate $A_{40}$ recursively.

$$
A _ {4 0} = v q _ {4 0} + v p _ {4 0} A _ {4 1}
$$

$$
q _ {4 0} = \frac {0 . 5 0 0 - 0 . 4 7 5}{0 . 5 0 0} = 0. 0 5
$$

$$
A _ {4 0} = \frac {0 . 0 5}{1 . 0 6} + \left(\frac {0 . 9 5}{1 . 0 6}\right) (0. 5 2 4 4 2) = \boxed {0. 5 1 7 1 7} \quad (\mathbf {B})
$$

18.3. By equation (18.5),

$$
i / i ^ {(1 2)} = 1. 0 2 2 7 1
$$

$$
A _ {5 0} ^ {(1 2)} = 1. 0 2 2 7 1 (0. 1 8 9 3 1) = \boxed {0. 1 9 3 6 1}
$$

18.4. The claim acceleration is $(1 + i)^{1/4} = (1/0.95)^{0.25} = 1.012906$. We need to separate the pure endowment from the endowment insurance.

$$
2 0 E _ {6 0} = 0. 9 5 ^ {2 0} (0. 7 5 0 0 0) = 0. 2 6 8 8 6
$$

$$
1 0 0 0 A _ {6 0: 2 0 1} ^ {(2)} = 1. 0 1 2 9 0 6 (3 8 9. 0 0 - 2 6 8. 8 6) + 2 6 8. 8 6 = \boxed {3 9 0. 5 5}
$$

18.5. From (i) and (ii), 250 of pure endowment is worth $320 - 260 = 60$, so the term insurance is worth $260 - 120 = 140$. At the moment of death it is worth $(0.04 / \ln 1.04)(140) = 142.78$. The endowment insurance for 1000 is worth $142.78 + 4(60) = 382.78$.

18.6. Back out $A_{\pm 201}^{1}$ by recursion techniques, splitting whole life into term insurance and deferred insurance.

$$
0. 2 5 = A _ {\pm 2 0 1} ^ {1} + \left(0. 5 5 - A _ {\pm 2 0 1} ^ {1}\right) (0. 4 0)
$$

$$
0. 0 3 = 0. 6 A _ {\pm 2 0 1} ^ {1}
$$

$$
A _ {\pm 2 0 1} ^ {1} = 0. 0 5
$$

Multiply the term insurance by $i / \delta$.

$$
1 0 0 0 \bar {A} _ {\pm : 2 0 1} = 1 0 0 0 \left(\frac {0 . 0 3}{\ln 1 . 0 3} (0. 0 5) + (0. 5 5 - 0. 0 5)\right) = \boxed {5 5 0. 7 5} \quad (\mathbf {B})
$$

18.7. This appears to be the rare case where (E) is the right answer. Without knowing $_{20}p_{45}$, it is impossible to determine the value of the pure endowment. Moreover, the question does not even state that uniform distribution of deaths is assumed.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 406 -->

18. INSURANCE: RELATIONSHIPS BETWEEN $A_{x}, A_{x}^{(m)}$, AND $\tilde{A}_{x}$

18.8. Split the insurance into a 20-year term plus a 20-year deferred whole life.

$$
1000A_{40:\overline{20}} = 1000(A_{40:\overline{20}} - _{20}E_{40}) = 1000(0.38126 - 0.36663) = 14.630
$$

$$
1000_{20|A_{40}} = 1000_{20}E_{40}A_{60} = 1000(0.36663)(0.29028) = 106.43
$$

Multiply the deferred insurance by $i/\delta = 1.0248$ to reflect immediate payment of death benefits. The expected present value of the special whole life insurance policy is $14.630 + 1.0248(106.43) = \boxed{123.69}$.

18.9. We calculate the interest rate corresponding to double the force of interest.

$$
1.12^2 - 1 = 0.2544
$$

We calculate $^2 A_{1:\overline{21}}^1$ using this interest rate.

$$
^2 A_{1:\overline{21}}^1 = \frac{0.10}{1.2544} + \frac{(0.90)(0.20)}{1.2544^2} = 0.194113
$$

We calculate $^2 \tilde{A}_{1:\overline{21}}^1$ based on uniform distribution of deaths by multiplying $^2 A_{1:\overline{21}}^1$ by $^2 i / ^2 \delta$.

$$
^2 \tilde{A}_{1:\overline{21}}^1 = \left(\frac{0.2544}{\ln 1.2544}\right)(0.194113) = \boxed{0.217872} \quad (\mathbf{C})
$$

18.10. A repeat of the previous exercise with different numbers.

We double the force of interest. The $i$ to use is $1.12^2 - 1 = 0.2544$. Then $\delta = \ln 1.2544 = 0.226657$ and $i / \delta = 1.12240$. The insurance payable at the end of the year of death is:

$$
^2 A_{1:\overline{21}}^1 = v q_x + v^2 p_x q_{x+1} = \frac{0.2}{1.2544} + \frac{(0.8)(0.4)}{1.2544^2} = 0.362805
$$

so $^2 \tilde{A}_{1:\overline{21}}^1 = 1.12240(0.362805) = \boxed{0.40721}$. (D)

18.11. The acceleration factor is $1.06^{(6-1)/12}$ for the 1/6thly insurance and $1.06^{0.5}$ for the continuous insurance, so the ratio of the former to the latter is $1.06^{-1/12}$, and ${}_{20|}A_x^{(6)} = 1.06^{-1/12}(0.45458) = \boxed{0.45238}$.

18.12. We calculate first and second moments.

$$
\begin{array}{l}
\mathbf{E}[Z] = \frac{i}{\delta} (A_{38} - _{10}E_{38}A_{48}) + _{10}E_{38} \\
= \frac{0.05}{\ln 1.05} \left(0.11059 - (0.60990)(0.17330)\right) + 0.60990 = 0.61491 \\
\end{array}
$$

In the following, $^2 i$ denotes $i$ at twice the force of interest corresponding to $i = 0.05$, and equals $^2 i = 1.05^2 - 1 = 0.1025$. For the second moment, we'll have to calculate $^2 i / ^2 \delta$ and ${}_{10}^2 E_{38}$.

$$
\begin{array}{l}
\mathbf{E}[Z^2] = \frac{^2 i}{2\delta} (^2 A_{38} - v^{20} _{10}p_{38}^2 A_{48}) + _{10}^2 E_{38} \\
{}_{10}^2 E_{38} = v^{10} _{10}E_{38} = \frac{0.60990}{1.05^{10}} = 0.37443 \\
\frac{^2 i}{2\delta} = \frac{0.1025}{2 \ln 1.05} = 1.050417 \\
\mathbf{E}[Z^2] = 1.050417 \left(0.02012 - (0.37443)(0.04374)\right) + 0.37443 = 0.37836 \\
\mathrm{Var}(Z) = 0.37836 - 0.61491^2 = \boxed{0.00023} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 407 -->

QUIZ SOLUTIONS FOR LESSON 18
385

18.13. We can get $A_{x:201}$ from the given values:

$$
A_{x:201} = A_{x:201} - A_{x:201} = 0.558 - 0.115 = 0.443
$$

Then we can back out the interest rate.

$$
\begin{array}{l}
A_{x:201} = v^{20}_{20} p_x \\
0.443 = 0.8 v^{20} \\
v^{20} = \frac{0.443}{0.8} = 0.55375 \\
1 + i = \sqrt[20]{0.8 / 0.443} = 1.03 \\
i = 0.03 \\
\end{array}
$$

Let $Z_2$ be the present value of the pure endowment. We can compute the variance of the pure endowment using the Bernoulli shortcut, and then the second moment.

$$
\operatorname{Var}(Z_2) = v^{40} p_x q_x = 0.55375^2(0.8)(0.2) = 0.04906
$$

$$
\mathbf{E}[Z_2^2] = 0.04906 + 0.443^2 = 0.24531
$$

Next we compute the second moment of a 20-year term payable at the end of the year of death from the second moments of the endowment insurance and pure endowment.

$$
^2 A_{x:201} = 0.332 - 0.24531 = 0.08669
$$

We'll multiply the expected value of the term insurance by $i / \delta$ and the second moment of the term insurance by $^2 i / ^2 \delta$, and then calculate the variance of $Z$.

$$
\mathbf{E}[Z] = \left(\frac{0.03}{\ln 1.03}\right)(0.115) = 0.11672
$$

$$
\mathbf{E}[Z^2] = \left(\frac{0.0609}{2 \ln 1.03}\right)(0.08669) = 0.08930
$$

$$
\operatorname{Var}(Z) = 0.08930 - 0.11672^2 = \boxed{0.07568}
$$

## Quiz Solutions

18-1. Let $A$ be the value of the term insurance. Value the term insurance as a whole life of 1000 minus 500 of whole life after 10 years minus another 500 of whole life after 20 years:

$$
\begin{array}{l}
A = 1000 A_{45} - 500_{10} E_{45} A_{55} - 500_{20} E_{45} A_{65} \\
= 151.61 - 0.5(0.60655)(235.24) - 0.5(0.35994)(354.77) = 16.4196 \\
\end{array}
$$

The expected present value is

$$
\frac{i}{\delta} (16.4196) + 0.5 (359.94) = \frac{0.05}{\ln 1.05} (16.4196) + 179.97 = \boxed{196.80}
$$

![img-1.jpeg](_assets/Lesson 18 - Insurance - Relationships between $A_{x}, A_{x}^{(m)}$, and $bar{A}_{x}$/p407-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 408 -->

^{}[]



<!-- page 409 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Inspiration for when you need a little push and some fuel to help you keep going.

![img-2.jpeg](_assets/Lesson 18 - Insurance - Relationships between $A_{x}, A_{x}^{(m)}$, and $bar{A}_{x}$/p409-i0-img-2.jpeg)

"When you have a dream, you've got to grab it and never let go."

Carol Burnett

a/s/m

Actuarial Study Materials



<!-- page 410 -->

^{}[]



<!-- page 411 -->

# Part V

# Annuities



<!-- page 412 -->

^{}[]
