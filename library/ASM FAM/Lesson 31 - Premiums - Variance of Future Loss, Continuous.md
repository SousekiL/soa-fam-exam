<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 31 Premiums: Variance of Future Loss, Continuous -->



<!-- page 649 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 31

## Premiums: Variance of Future Loss, Continuous

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 6.3–6.4.1

## 31.1 Variance of net future loss

The formulas for the variance of loss at issue for fully continuous whole life insurance and endowment insurance are analogs of the formulas for fully discrete insurances. For whole life insurance, here are the equations analogous to equations (30.1) and (30.2).

$$
\operatorname{Var}\left(_{0}L\right) = \left(^{2}\bar{A}_{x} - \bar{A}_{x}^{2}\right) \left(b + \frac{\pi}{\delta}\right)^{2} \tag{31.1}
$$

$$
\operatorname{Var}\left(_{0}L\right) = b^{2} \left(\frac{^{2}\bar{A}_{x} - \bar{A}_{x}^{2}}{(1 - \bar{A}_{x})^{2}}\right) \quad \text{if } \pi \text{ is net premium} \tag{31.2}
$$

For endowment insurance, here are the equations analogous to equations (30.3) and (30.4)

$$
\begin{aligned}
\operatorname{Var}\left(_{0}L\right) &amp;= \left(^{2}\bar{A}_{x:\overline{m}} - (\bar{A}_{x:\overline{m}})^{2}\right) \left(b + \frac{\pi}{\delta}\right)^{2} \tag{31.3} \\
&amp;= b^{2} \left(\frac{^{2}\bar{A}_{x:\overline{m}} - (\bar{A}_{x:\overline{m}})^{2}}{(1 - \bar{A}_{x:\overline{m}})^{2}}\right) \quad \text{if } \pi \text{ is net premium} \tag{31.4}
\end{aligned}
$$

The reason we got such nice formulas for variance of future loss is because the function of the random variable in the insurance, $v^{T_{\varepsilon}}$, was the same as the function of the random variable in the annuity. On the other hand, calculating the variance of a term insurance or an $n$-pay life would involve two random variables, one for the insurance and one for the annuity, and would involve calculating covariance as well. As an alternative, you could calculate the second moment, which would be messy (you'd have to square the term corresponding to $v^{T_{\varepsilon}} \left(1 + \frac{P}{\delta}\right)$ and work out the sum). There was one written answer exam question on this topic a long time ago, which you may try to work out if you're ambitious (exercise 31.17). Needless to say, that question is far beyond what is expected on the FAM exam.

**EXAMPLE 31A** For a fully continuous 20-year endowment insurance

i) $\mu = 0.02$
ii) $\delta = 0.05$
iii) The annual premium is set to make the expected future loss equal to $-0.1$.

Calculate the variance of the future loss.

**SOLUTION:** We have

$$
\bar{A}_{x:\overline{2m}} = \frac{2}{7} \left(1 - e^{-1.4}\right) + e^{-1.4} = 0.461855
$$

and we want a premium $P$ such that

$$
\bar{A}_{x:\overline{2m}} - P \bar{a}_{x:\overline{2m}} = -0.1
$$



<!-- page 650 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

$$
\begin{array}{l}
P = \frac {\bar {A} _ {x : \underline {{\infty}}} + 0 . 1}{\bar {a} _ {x : \underline {{\infty}}}} = \frac {\delta (\bar {A} _ {x : \underline {{\infty}}} + 0 . 1)}{1 - \bar {A} _ {x : \underline {{\infty}}}} = \frac {0 . 0 5 (0 . 4 6 1 8 5 5 + 0 . 1)}{1 - 0 . 4 6 1 8 5 5} = 0. 0 5 2 2 0 3
\end{array}
$$

The variance of the loss is then

$$
\begin{array}{l}
\operatorname {V a r} (0 L) = \left(^ {2} \bar {A} _ {x: \underline {{\infty}}} - \bar {A} _ {x: \underline {{\infty}}} ^ {2}\right) \left(1 + \frac {P}{\delta}\right) ^ {2} \\
{ } ^ { 2 } \bar { A } _ { x : \underline { { \infty } } } = \frac { 2 } { 1 2 } \left( 1 - e ^ { - 2 . 4 } \right) + e ^ { - 2 . 4 } = 0 . 2 4 2 2 6 5 \\
\operatorname {V a r} (0 L) = (0. 2 4 2 2 6 5 - 0. 4 6 1 8 5 5 ^ {2}) \left(1 + \frac {0 . 0 5 2 2 0 3}{0 . 0 5}\right) ^ {2} \\
= (0. 0 2 8 9 5 5) (2. 0 4 4 0 5 9 ^ {2}) = \boxed {0. 1 2 0 9 7 9} \\
\end{array}
$$

EXAMPLE 31B The force of mortality is  $\mu$  and the force of interest is  $\delta$ . They are both constant.

For a fully continuous whole life insurance of 1 with premiums calculated using the equivalence principle, calculate  $\operatorname{Var}(0L)$ .

SOLUTION: Using equation (31.2),

$$
\begin{array}{l}
\operatorname {V a r} (0 L) = \frac {\frac {\mu}{\mu + 2 \delta} - \left(\frac {\mu}{\mu + \delta}\right) ^ {2}}{\left(\frac {\delta}{\mu + \delta}\right) ^ {2}} \\
= \frac {\frac {\mu (\mu + \delta) ^ {2}}{\mu + 2 \delta} - \mu^ {2}}{\delta^ {2}} \\
= \frac {\mu (\mu + \delta) ^ {2} - \mu^ {2} (\mu + 2 \delta)}{\delta^ {2} (\mu + 2 \delta)} \\
= \frac {\mu}{\mu + 2 \delta} \tag {31.5} \\
\end{array}
$$

So for constant force of mortality only, the variance of the future loss on whole life equals the second moment of the insurance. But as mentioned often in this manual, these formulas are rarely helpful on exams.

![img-0.jpeg](_assets/Lesson 31 - Premiums - Variance of Future Loss, Continuous/p650-i0-img-0.jpeg)

Quiz 31-1 For a fully continuous whole life insurance of 1 on (70), you are given:

i) Mortality is uniformly distributed with  $\omega = 110$
ii)  $\delta = 0.05$
iii) The premium is set so that the expected future loss at issue is 0.

Calculate the variance of the future loss.

## 31.2 Variance of gross future loss

Corresponding to formula (30.5), the variance of future gross loss for a fully continuous whole life insurance is

$$
\operatorname {V a r} (0 L) = \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) \left(b + E + \frac {G - e}{\delta}\right) ^ {2} \tag {31.6}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 651 -->

31.2. VARIANCE OF GROSS FUTURE LOSS

This formula applies if it is assumed that the excess of first year over renewal expense, including percent of premium expense, is payable at issue, and that all renewal expenses are paid continuously.

EXAMPLE 31C For a fully continuous whole life insurance of 10,000 on (45), you are given

i)  $\delta = 0.05$
ii)  $\tilde{A}_{45} = 0.25$
iii)  ${}^{2}\tilde{A}_{45} = 0.08$
iv) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 50% | 233  |
|  2+ | 10% | 20  |

v) Expenses are paid continuously, except that the excess of first year expenses over renewal expenses is paid at the beginning of the first year.
vi) The gross premium is determined using the equivalence principle.

Let  $_0L$  be the gross future loss random variable.

Calculate  $\operatorname{Var}(0L)$ .

SOLUTION: First we calculate  $G$ , the gross premium. The equivalence principle results in

$$
\tilde {a} _ {4 5} = \frac {1 - 0 . 2 5}{0 . 0 5} = 1 5
$$

$$
G \tilde {a} _ {4 5} = 0. 2 5 (1 0, 0 0 0) + 0. 4 G + 2 1 3 + (0. 1 G + 2 0) \tilde {a} _ {4 5}
$$

$$
G (1 5) = 2 5 0 0 + G \left(0. 4 + 0. 1 (1 5)\right) + \left(2 1 3 + 2 0 (1 5)\right)
$$

$$
G (1 3. 1) = 3 0 1 3
$$

$$
G = 2 3 0
$$

Renewal expenses are  $0.1(230) + 20 = 43$ . Using formula (31.6),

$$
\operatorname {V a r} (0 L) = (0. 0 8 - 0. 2 5 ^ {2}) \left(1 0, 0 0 0 + \frac {2 3 0 - 4 3}{0 . 0 5}\right) ^ {2} = \boxed {3, 3 0 3, 7 8 3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 652 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

Table 31.1: Formula summary for variance of future loss—continuous

|  Let 0L be net future loss at issue. The following equations are for fully continuous whole life and endowment insurances with premium π and face amount b. For whole life, drop m.  |   |
| --- | --- |
|  Var(0L) = (2A̅x:m - (A̅x:m)2)(b + π/δ)2 | (31.3)  |
|  Var(0L) = b2(2A̅x:m - (A̅x:m)2)/(1 - A̅x:m)2 | if equivalence principle premium is used (31.4)  |
|  Var(0L) = b2μ/μ + 2δ | for whole life with equivalence principle and constant force of mortality only (31.5)  |
|  Let 0L be gross future loss at issue. The following equation is for fully continuous whole life and endowment insurances with premium π and face amount b, and excess first year expenses payable at issue. For whole life, drop m.  |   |
|  Var(0L) = (2A̅x:m - (A̅x:m)2)(b + E + G - e/δ)2 | (31.6)  |
|  For two whole life or endowment insurances, one with b' units and gross premium π' and the other with b units and gross premium π, the relative variance of future loss of the first to the second is  |   |
|  (b'δ + π'/bδ + π)2  |   |

# Exercises

# Net future loss

31.1. You are given:

i) The force of mortality,  $\mu$ , and the force of interest,  $\delta$ , are constant.
ii)  $\tilde{A}_x = 0.2$
iii) Premiums are determined according to the equivalence principle.
iv)  ${}_{0}L$  is the present value of the loss at issue on a fully continuous whole life insurance on  $(x)$ .

Calculate  $\operatorname{Var}(0L)$ .

31.2. [150-81-94:10] For a fully continuous whole life insurance of 1 on  $(x)$ , you are given:

i)  $\mu_{x + t} = 0.04, t \geq 0$
ii)  $\tilde{A}_x = 0.4$
iii) Premiums are determined according to the equivalence principle.

Calculate the variance of the loss  $L$ .

(A) 0.09

(B) 0.16

(C) 0.25

(D) 0.30

(E) 0.36

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 653 -->

EXERCISES FOR LESSON 31
631

31.3. [3-F01:34] For a fully continuous whole life insurance of 1:
i) $\mu = 0.04, x > 0$
ii) $\delta = 0.08$
iii) $L$ is the loss-at-issue random variable based on the net premium.
Calculate $\operatorname{Var}(L)$.

(A) $1/10$
(B) $1/5$
(C) $1/4$
(D) $1/3$
(E) $1/2$

31.4. [SOA3-F04:3] For a fully continuous life insurance of 1 on $(x)$, you are given:
i) The forces of mortality and interest are constant.
ii) $\frac{2A_x}{3} = 0.20$
iii) The net premium is 0.03.
iv) ${}_0L$ is the loss-at-issue random variable based on the net premium.
Calculate $\operatorname{Var}({}_0L)$.

(A) 0.20
(B) 0.21
(C) 0.22
(D) 0.23
(E) 0.24

31.5. [150-81-94:22] For a fully continuous whole life insurance of 1 on $(x)$, you are given:
i) $\mu_{x + t} = 0.06, t \geq 0$
ii) $\delta = 0.09$
iii) Premiums are determined by the equivalence principle.
Which of the following are true?

I. The fully continuous net annual premium for this insurance is equal to 0.06.
II. The variance of the loss at issue, $L$, is equal to 0.25.
III. The variance of the loss under this insurance is smaller than the variance of the loss under a single premium whole life insurance on $(x)$ with benefit of 1 payable at the moment of death.

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

31.6. For a fully continuous 20-year endowment insurance of 1 on $(x)$, you are given:
i) $\frac{2A_{x\cdot201}}{2} = 0.35$
ii) The net premium is 0.055.
iii) $\delta = 0.045$
iv) ${}_0L$ is the loss-at-issue random variable based on the net premium.
Calculate $\operatorname{Var}({}_0L)$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 654 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

31.7. [CAS4A-S96:3] (2 points) $L$ is the net future loss random variable for a fully continuous whole life insurance of 2 on $(x)$. This insurance has a total annual premium rate of 0.14.

You are given:
- $\mu_{x + t} = 0.03$ for $t \geq 0$
- $\delta = 0.05$

Determine $\operatorname{Var}(L)$.

(A) Less than 1.5
(B) At least 1.5, but less than 2.5
(C) At least 2.5, but less than 3.5
(D) At least 3.5, but less than 4.5
(E) At least 4.5

31.8. [CAS4A-F96:13] (2 points) $L$ is the net future loss random variable for a fully continuous whole life insurance of 2 on $(x)$. This insurance has a total annual premium rate of 0.09.

You are given:
i) $\mu_{x + t} = 0.04$ for $t \geq 0$
ii) $\delta = 0.06$

Calculate $\operatorname{Var}(L)$.

(A) Less than 1.0
(B) At least 1.0, but less than 1.2
(C) At least 1.2, but less than 1.4
(D) At least 1.4, but less than 1.6
(E) At least 1.6

31.9. [150-F97:23] For a fully continuous whole life insurance of 1 on (50), you are given:

i) The net future loss random variable $L$ is defined as follows:

$$
L = v ^ {T _ {x}} - (P + c) \tilde {a} _ {\overline {{T _ {x}}}}, \quad T _ {x} \geq 0, \quad c \text{ is a constant}
$$

where $P$ is the net continuous premium for the whole life insurance.

ii) $\mu_{50 + t} = 0.06, t \geq 0$
iii) $\delta = 0.10$
iv) $\mathbf{E}[L] = -0.1875$

Calculate $\mathbf{E}[L^2]$.

(A) 0.21
(B) 0.26
(C) 0.33
(D) 0.36
(E) 0.40

31.10. For a fully continuous whole life insurance on (45) of 1, you are given:

i) Premiums are calculated according to the equivalence principle.
ii) Mortality is uniformly distributed with $\omega = 110$.
iii) $\delta = 0.04$

Calculate $\operatorname{Var}(L)$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 655 -->

EXERCISES FOR LESSON 31
633

31.11. [150-81-94:21] The random variable $_0L$ is the future loss at issue for a fully continuous whole life insurance of 1 on (40).

You are given:

i) $\delta = 0.02$
ii) Mortality follows $l_{x} = 100 - x, 0 \leq x \leq 100$.
iii) $\frac{2}{\Delta} 40 = 0.379$
iv) Premiums are determined by the equivalence principle.

Calculate $\operatorname{Var}(0L)$.

(A) 0.040
(B) 0.095
(C) 0.150
(D) 0.184
(E) 0.228

31.12. For a fully continuous whole life insurance of 1 on $(x)$, you are given

i) If premiums are determined according to the equivalence principle, $\operatorname{Var}(0L) = 0.1073$.
ii) $\frac{2}{\Delta} x = 0.1$.
iii) For the actual premium $P$, $\mathbf{E}[0L] = -0.1$

Calculate $P / \delta$.

31.13. [4-F86:26] You are given the following values calculated at $\delta = 0.08$ for two fully continuous whole life policies issued to $(x)$:

|   | Death Benefit | Premium | Variance of Loss  |
| --- | --- | --- | --- |
|  Policy #1 | 4 | 0.18 | 3.25  |
|  Policy #2 | 6 | 0.22 |   |

Calculate the variance of the net future loss for policy #2.

(A) 4.33
(B) 5.62
(C) 6.37
(D) 6.83
(E) 9.74

31.14. [150-S87:13] $L$ is the loss-at-issue random variable for a fully continuous whole life insurance of 1 issued to $(x)$.

You are given:

i) The premium has been determined by the equivalence principle.
ii) $\operatorname{Var}(v^{\tau_x}) = 0.0344$
iii) $\mathbf{E}[v^{\tau_x}] = 0.166$

Calculate $\operatorname{Var}(L)$.

(A) 0.0239
(B) 0.0495
(C) 0.4896
(D) 0.8020
(E) 1.2470

31.15. [150-S87:18] An insurance company decides to waive all future premiums on a fully continuous whole life insurance of 1000 issued to $(x)$.

The variance of the loss random variable after the change is $81\%$ of the variance of the net future loss random variable before the change.

The force of interest is 0.03.

Calculate the net premium for the insurance.

(A) 3.00
(B) 3.33
(C) 3.67
(D) 3.90
(E) 4.20

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 656 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

31.16. [150-F88:2] $L$ is the loss-at-issue random variable for a fully continuous whole life insurance of 1 with premiums based on the equivalence principle.

You are given:

i) $\mathbf{E}[v^{2T_k}] = 0.34$
ii) $\mathbf{E}[v^{T_k}] = 0.40$

Calculate $\operatorname{Var}(L)$.

(A) 0.080
(B) 0.300
(C) 0.475
(D) 0.500
(E) 1.125

31.17. [150-F89:A3] $_0L$ is the net future loss-at-issue random variable for a fully continuous $n$-year term insurance of 1 on the life of $(x)$.

You are given:

i) Premiums are determined in accordance with the equivalence principle.
ii) $\tilde{A}_{1:m}^1 = 0.30; \tilde{A}_{1:m}^2 = 0.25$
iii) $\tilde{A}_{x:\overline{m}} = 0.60; \tilde{A}_{x:\overline{m}} = 0.40$

Calculate $\operatorname{Var}(0L)$.

Hint: Let $Z_{1}$ be the present value for the term insurance, and $Z_{2}$ the random variable for the endowment insurance. Express $0L$ in terms of $Z_{1}$ and $Z_{2}$.

31.18. [150-F96:8] For a fully continuous whole life insurance of 1 on $(x)$, you are given:

i) $Z$ is the present-value random variable at issue of the death benefit.
ii) $_0L$ is the net future loss-at-issue random variable.
iii) Premiums are determined using the equivalence principle.
iv) $\operatorname{Var}(Z) / \operatorname{Var}(0L) = 0.36$
v) $\tilde{a}_x = 10$

Calculate the net premium.

(A) 0.03
(B) 0.04
(C) 0.05
(D) 0.06
(E) 0.07

31.19. [3-F00:22, 150-S89:3] For a continuous whole life insurance of 1 on $(x)$:

i) $\pi$ is the net premium.
ii) $L$ is the loss-at-issue random variable with the premium equal to $\pi$.
iii) $L^{*}$ is the loss-at-issue random variable with the premium equal to $1.25\pi$.
iv) $\tilde{a}_x = 5.0$
v) $\delta = 0.08$
vi) $\operatorname{Var}(L) = 0.5625$

Calculate the sum of the expected value and the standard deviation of $L^{*}$.

(A) 0.59
(B) 0.71
(C) 0.86
(D) 0.89
(E) 1.01

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 657 -->

EXERCISES FOR LESSON 31
635

31.20. [M-F06:28] For a fully continuous whole life insurance of 1 on $(x)$:

i) $\tilde{A}_x = 1/3$
ii) $\delta = 0.10$
iii) $L$ is the loss at issue random variable using the premium based on the equivalence principle.
iv) $\operatorname{Var}(L) = 1/5$.
v) $L'$ is the loss at issue random variable using the premium $\pi$.
vi) $\operatorname{Var}(L') = 16/45$.

Calculate $\pi$.

(A) 0.05
(B) 0.08
(C) 0.10
(D) 0.12
(E) 0.15

31.21. For a fully continuous whole life insurance of 1 on $(x)$, you are given:

i) $\tilde{A}_x = 0.3$
ii) $^2\tilde{A}_x = 0.2$
iii) $\delta = 0.06$
iv) $_0L$ is the net future loss random variable.

Determine the annual premium that minimizes $\mathbf{E}[_0L^2]$.

31.22. For a fully continuous whole life insurance of 1000, you are given:

i) $\tilde{A}_x = 0.515$
ii) $^2\tilde{A}_x = 0.305$
iii) $\delta = 0.05$
iv) Premiums are payable continuously at a rate of 60 per year.

Let $\alpha$ be the probability that the future loss on a portfolio of these insurances is greater than zero.

Using the normal approximation, calculate the minimum number of policies that must be sold so that $\alpha \leq 0.05$.

31.23. [150-S87:A6] (5 points) A fully-continuous level premium 10-year term insurance issued to $(x)$ pays a benefit at death of 1 plus the return of all premiums paid accumulated with interest. The interest rate used in calculating the death benefit is the same as that used to determine the present value of the insurer's loss. Let $G$ denote the rate of annual premium paid for this policy.

(a) Write an expression for the insurer's loss random variable $L$.
(b) Derive an expression for $\operatorname{Var}(L)$.
(c) Show that, if $G$ is determined by the equivalence principle, then

$$
\operatorname{Var}(L) = \frac{^2\tilde{A}_{1:101}^1 + (\tilde{A}_{1:101}^1)^2}{10p_x}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 658 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

# Gross future loss

31.24. [150-S87:16] For a fully continuous whole life insurance of 1 issued to $(x)$, you are given:

i) $\delta = 0.05$
ii) $\bar{a}_x = 12$
iii) $\operatorname{Var}(v^{T_x}) = 0.1$
iv) Expenses are 0.0010 per year, payable continuously.
v) The gross premium is the net premium plus 0.0033.
vi) ${}_{0}L$ is the gross loss-at-issue random variable.

Calculate $\operatorname{Var}({}_{0}L)$.

(A) 0.252
(B) 0.263
(C) 0.278
(D) 0.293
(E) 0.300

31.25. For a fully continuous whole life insurance of 1 on $(x)$, you are given:

i) $\delta = 0.04$
ii) $\bar{a}_x = 12$
iii) $\operatorname{Var}(v^{T_x}) = 0.10$
iv) Expenses are
(a) 0.02 initial expense
(b) 0.003 per year, payable continuously
v) The gross premium is the net premium plus 0.0066.
vi) ${}_{0}L$ is the loss variable at issue.

Calculate $\operatorname{Var}({}_{0}L)$.

(A) 0.208
(B) 0.217
(C) 0.308
(D) 0.434
(E) 0.472

31.26. For a fully continuous whole life insurance of 1000 on $(x)$:

i) Expenses are at a continuous rate of $6\%$ of premium plus 1 in all years, plus an additional $50\%$ of annual premium plus 10 incurred at the beginning of the first year.
ii) $\bar{A}_x = 0.22$
iii) $2\bar{A}_x = 0.10$
iv) $\bar{a}_x = 19.5$
v) Gross premiums are based on the equivalence principle.

Calculate the variance of the gross future loss, $\operatorname{Var}({}_{0}L)$.

Additional old SOA Exam LTAM questions: F20:B5(c)-(d), F21-B:9

Multiple choice sample questions: 6.24

# Solutions

31.1.

$$
0.2 = \bar{A}_x = \frac{\mu}{\mu + \delta} \Rightarrow \delta = 4\mu
$$

Using the special shortcut for exponential whole life,

$$
\operatorname{Var}({}_{0}L) = \frac{\mu}{\mu + 2\delta} = \frac{\mu}{9\mu} = \boxed{\frac{1}{9}}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 659 -->

EXERCISE SOLUTIONS FOR LESSON 31
637

31.2.
$$
0.4 = \bar{A}_x = \frac{\mu}{\mu + \delta} \Rightarrow \delta = 1.5\mu
$$
Using the special shortcut for exponential whole life,
$$
\operatorname{Var}(0L) = \frac{\mu}{\mu + 2\delta} = \frac{\mu}{4\mu} = \boxed{0.25} \quad \text{(C)}
$$

31.3. Using the special shortcut for exponential whole life,
$$
\operatorname{Var}(L) = \frac{\mu}{\mu + 2\delta} = \frac{0.04}{0.04 + 2(0.08)} = \boxed{\frac{1}{5}} \quad \text{(B)}
$$

31.4. From the special shortcut for exponential whole life, we know that $\operatorname{Var}(0L) = {}^2\bar{A}_x = \boxed{0.2}$. (A)

31.5. (A)
I. True, since for constant force of mortality the premium is $\mu$. ☑
II. True, since the variance of the future loss at issue is $\frac{\mu}{\mu + 2\delta} = \frac{0.06}{0.06 + 2(0.09)} = 0.25$. ☑
III. False, since the variance of a single premium whole life insurance equals the first factor ${}^2\bar{A}_x - \bar{A}_x^2$ only of equation (31.1), and the second factor is greater than 1. The annual premium adds variance since the amount of premium collected is no longer a constant. ✗

31.6. To use formula (31.2), we must back out the net single premium.
$$
P = \frac{\delta \bar{A}_x \cdot \overline{\sin}}{1 - \bar{A}_x \cdot \overline{\sin}}
$$
$$
0.055 = \frac{0.045 \bar{A}_x \cdot \overline{\sin}}{1 - \bar{A}_x \cdot \overline{\sin}}
$$
$$
0.055 - 0.055 \bar{A}_x \cdot \overline{\sin} = 0.045 \bar{A}_x \cdot \overline{\sin}
$$
$$
\bar{A}_x \cdot \overline{\sin} = 0.55
$$

Now we can calculate the variance of the future loss.
$$
\operatorname{Var}(0L) = \frac{{}^2\bar{A}_x \cdot \overline{\sin} - (\bar{A}_x \cdot \overline{\sin})^2}{(1 - \bar{A}_x \cdot \overline{\sin})^2} = \frac{0.35 - 0.55^2}{(1 - 0.55)^2} = \boxed{0.2346}
$$

31.7. Since we are not working with the equivalence principle premium, we cannot use a shortcut. We use equation (31.1).
$$
\begin{aligned}
\operatorname{Var}(L) &amp;= \left({}^2\bar{A}_x - \bar{A}_x^2\right) \left(2 + \frac{0.14}{0.05}\right)^2 \\
&amp;= \left(\frac{3}{13} - \left(\frac{3}{8}\right)^2\right) (4.8^2) = \boxed{2.0769} \quad \text{(B)}
\end{aligned}
$$

31.8. A variation of the previous exercise, and again we use equation (31.1).
$$
\begin{aligned}
\left(b + \frac{P}{\delta}\right)^2 &amp;= \left(2 + \frac{0.09}{0.06}\right)^2 = 3.5^2 \\
\operatorname{Var}(L) &amp;= 3.5^2 \left({}^2\bar{A}_x - \bar{A}_x^2\right) \\
&amp;= 12.25 \left(\frac{4}{16} - \left(\frac{4}{10}\right)^2\right) = \boxed{1.1025} \quad \text{(B)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 660 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

31.9. Based on (i), the gross premium used in calculating the loss $L$ is $P + c$. The second moment of $L$ is the first moment squared plus the variance:

$$
\mathbf {E} [ L ^ {2} ] = \mathbf {E} [ L ] ^ {2} + \operatorname {V a r} (L)
$$

and we're given $\mathbf{E}[L] = -0.1875$, so we only need to calculate the variance:

$$
\operatorname {V a r} (L) = \left(^ {2} \tilde {A} _ {5 0} - \tilde {A} _ {5 0} ^ {2}\right) \left(1 + \frac {P + c}{\delta}\right) ^ {2}
$$

Consider the expected value of $L$, which is

$$
\mathbf {E} [ L ] = \tilde {A} _ {5 0} - (P + c) \tilde {a} _ {5 0} \tag {*}
$$

By the usual formulas for constant force of mortality,

$$
\tilde {A} _ {5 0} = \frac {\mu}{\mu + \delta} = \frac {0 . 0 6}{0 . 0 6 + 0 . 1 0} = \frac {3}{8}
$$

and $\tilde{a}_{50} = \frac{1}{0.06 + 0.10} = \frac{1}{0.16}$. Plugging into $(^{*})$,

$$
- 0. 1 8 7 5 = \frac {3}{8} - \frac {P + c}{0 . 1 6}
$$

$$
P + c = 0. 0 9
$$

Then

$$
\operatorname {V a r} (L) = \left(\frac {0 . 0 6}{0 . 0 6 + 2 (0 . 1 0)} - \left(\frac {3}{8}\right) ^ {2}\right) \left(1 + \frac {0 . 0 9}{0 . 1 0}\right) ^ {2} = 0. 3 2 5 4 2 1
$$

$$
\mathbf {E} \left[ L ^ {2} \right] = 0. 3 2 5 4 2 1 + 0. 1 8 7 5 ^ {2} = \boxed {0. 3 6 0 6} \quad (\mathbf {D})
$$

31.10. We'll use the formula (31.2).

$$
\tilde {A} _ {4 5} = \frac {\tilde {a} _ {\text {部 1}}}{6 5} = \frac {1 - e ^ {- 2 . 6}}{2 . 6} = 0. 3 5 6 0 4 9
$$

$$
{ } ^ { 2 } \tilde { A } _ { 4 5 } = \frac { \tilde { a } _ { \text { 部 1 } 0 . 0 8 } } { 6 5 } = \frac { 1 - e ^ { - 5 . 2 } } { 5 . 2 } = 0. 1 9 1 2 4 7
$$

$$
\operatorname {V a r} (L) = \frac {0 . 1 9 1 2 4 7 - 0 . 3 5 6 0 4 9 ^ {2}}{(1 - 0 . 3 5 6 0 4 9) ^ {2}} = \boxed {0. 1 5 5 4 8 7}
$$

31.11. We'll use formula (31.2).

$$
\tilde {A} _ {4 0} = \frac {\tilde {a} _ {\text {部 1}}}{6 0} = \frac {1 - e ^ {- 1 . 2}}{1 . 2} = 0. 5 8 2 3 3 8
$$

$$
\operatorname {V a r} (0 L) = \frac {0 . 3 7 9 - 0 . 5 8 2 3 3 8 ^ {2}}{(1 - 0 . 5 8 2 3 3 8) ^ {2}} = \boxed {0. 2 2 8 6 2 9} \quad (\mathbf {E})
$$

Although the answer rounds to 0.229 rather than to 0.228, if a less rounded $^2\tilde{A}_{40}$ were used (like 0.378868), the answer would round to 0.228.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 661 -->

EXERCISE SOLUTIONS FOR LESSON 31
639

31.12. Let $y = \bar{A}_x$. Using (i) to solve for $\bar{A}_x$,

$$
0.1073 = \operatorname{Var}(0L) = \frac{2\bar{A}_x - y^2}{(1 - y)^2}
$$

$$
0.1 - y^2 = 0.1073 - 0.2146y + 0.1073y^2
$$

$$
1.1073y^2 - 0.2146y + 0.0073 = 0
$$

$$
y = \frac{0.2146 \pm \sqrt{0.2146^2 - 4(1.1073)(0.0073)}}{2(1.1073)} = 0.150, 0.044
$$

But $\bar{A}_x$ can only be 0.150, since it must be greater than $2\bar{A}_x = 0.1$.

$$
-0.1 = \operatorname{E}[0L] = (0.150)\left(1 + \frac{P}{\delta}\right) - \frac{P}{\delta}
$$

$$
-0.1 = 0.150 - 0.850\frac{P}{\delta}
$$

$$
\frac{P}{\delta} = \boxed{\frac{5}{17}}
$$

31.13. As we discussed, the relative variance is the ratio of $(P + \delta)^2$ for each unit, where $P$ is the premium per unit. The premium per unit for policy #1 is $0.18/4 = 0.045$ and the premium per unit for policy #2 is $0.22/6$. The variance for $y$ units is $y^2$ times the variance for one unit, so we'll also have to multiply by $(6/4)^2$. Putting these factors together, the answer is

$$
\left(\frac{6}{4}\right)^2 \left(\frac{0.22/6 + 0.08}{0.045 + 0.08}\right)^2 = 1.96(3.25) = \boxed{6.37} \quad \text{(C)}
$$

If you prefer, you could derive a relationship from equation (31.1). The ratio of variances is

$$
\left(\frac{b' + \pi'/\delta}{b + \pi/\delta}\right)^2 = \left(\frac{b'\delta + \pi'}{b\delta + \pi}\right)^2
$$

where $\pi$ is the total premium (not the premium per unit). So in this question, the appropriate ratio would be

$$
\left(\frac{6(0.08) + 0.22}{4(0.08) + 0.18}\right)^2 = \left(\frac{0.7}{0.5}\right)^2 = 1.96
$$

leading to the same answer.

31.14. We use the formula

$$
\operatorname{Var}(L) = \frac{\operatorname{Var}(v^T)}{(1 - \bar{A}_x)^2} = \frac{0.0344}{(1 - 0.166)^2} = \boxed{0.0494568} \quad \text{(B)}
$$

31.15. For a whole life of 1000 without future premiums, $\operatorname{Var}(0L) = 1000^2 \operatorname{Var}(v^T)$, while for a whole life of 1000 with future premiums, $\operatorname{Var}(0L) = 1000^2 \operatorname{Var}(v^T) \left(1 + P / \delta\right)^2$. Dividing the first expression into the second,

$$
\left(1 + \frac{P}{\delta}\right)^2 = \frac{1}{0.81}
$$

$$
1 + \frac{P}{0.03} = \frac{1}{0.9}
$$

$$
\bar{P}(\bar{A}_x) = \frac{1}{300}
$$

$$
1000\bar{P}(\bar{A}_x) = \frac{10}{3} = \boxed{3.33} \quad \text{(B)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 662 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

31.16.
$$
\begin{array}{l}
\operatorname{Var}(L) = \frac{\partial \bar{A}_x - \bar{A}_x^2}{(1 - \bar{A}_x)^2} \\
= \frac{0.34 - 0.40^2}{0.60^2} = \boxed{0.5} \quad \text{(D)}
\end{array}
$$

31.17. Let $P$ be $\tilde{P}(\bar{A}_{x;\mathfrak{m}}^1)$. It is equal to
$$
P = \frac{\bar{A}_{x;\mathfrak{m}}^1}{\bar{a}_{x;\mathfrak{m}}} = \frac{\delta \bar{A}_{x;\mathfrak{m}}^1}{1 - \bar{A}_{x;\mathfrak{m}}} = \frac{3\delta}{4}
$$
Using the hint,
$$
\begin{array}{l}
{}_0L = Z_1 - P\left(\frac{1 - Z_2}{\delta}\right) \\
= Z_1 - \frac{3}{4}(1 - Z_2)
\end{array}
$$

The official solution calculated the second moment of ${}_0L$, and since $\mathbf{E}[{}_0L] = 0$, this is the variance. However, I think it's a little easier to calculate the variance directly. To do so, we'll need $\mathrm{Cov}(Z_1,Z_2) = \mathbf{E}[Z_1Z_2] - \mathbf{E}[Z_1]\mathbf{E}[Z_2]$. But since $Z_1 = v^{T_x}$ for $T_x \leq n$ and 0 otherwise and $Z_2 = v^{T_x}$ for $T_x \leq n$ and $v^n$ otherwise, multiplying them together gets $Z = v^{2T_x}$ for $T_x \leq n$ and 0 otherwise, or the second moment of the term insurance, and we're given that the second moment of the term insurance is 0.25. So
$$
\begin{array}{l}
\mathrm{Cov}(Z_1, Z_2) = 0.25 - (0.3)(0.6) = 0.07 \\
\mathrm{Var}({}_0L) = \mathrm{Var}(Z_1) + 2\left(\frac{3}{4}\right)\mathrm{Cov}(Z_1, Z_2) + \left(\frac{3}{4}\right)^2\mathrm{Var}(Z_2) \\
= (0.25 - 0.3^2) + \left(\frac{3}{2}\right)(0.07) + \left(\frac{3}{4}\right)^2(0.4 - 0.6^2) = \boxed{0.2875}
\end{array}
$$

31.18. By equation (31.2), $\mathrm{Var}({}_0L) = \mathrm{Var}(Z) / (1 - \bar{A}_x)^2$. Then
$$
\begin{array}{l}
\frac{\mathrm{Var}(Z)}{\mathrm{Var}(L)} = (1 - \bar{A}_x)^2 = 0.36 \\
1 - \bar{A}_x = 0.6 \\
\bar{A}_x = 0.4 \\
P = \frac{\bar{A}_x}{\bar{a}_x} = \frac{0.4}{10} = \boxed{0.04} \quad \text{(B)}
\end{array}
$$

31.19. $\bar{A}_x = 1 - 0.08(5) = 0.6$
$$
\pi = \frac{0.6}{5} = 0.12
$$
$$
\mathbf{E}[L^*] = 0.6 - 1.25(0.12)(5) = -0.15
$$
$$
0.5625 = \mathrm{Var}(L) = \mathrm{Var}\left(v^{T_x}\right)\left(1 + \frac{0.12}{0.08}\right)^2
$$
$$
\mathrm{Var}(L^*) = \mathrm{Var}\left(v^{T_x}\right)\left(1 + \frac{0.15}{0.08}\right)^2
$$
$$
= \frac{2.875^2}{2.5^2}(0.5625)
$$
$$
\sqrt{\mathrm{Var}(L^*)} = \frac{2.875}{2.5}(0.75) = 0.8625
$$

The answer is $-0.15 + 0.8625 = \boxed{0.7125}$. (B)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 663 -->

EXERCISE SOLUTIONS FOR LESSON 31
641

31.20. The equivalence-principle premium $P$ by formula (28.2) is

$$
P = \frac {\delta \bar {A} _ {x}}{1 - \bar {A} _ {x}} = \frac {0 . 1 (1 / 3)}{2 / 3} = 0. 0 5
$$

By formula (31.1),

$$
\operatorname {V a r} (L) = \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) \left(1 + \frac {\pi}{\delta}\right) ^ {2}
$$

so the ratio of $\operatorname{Var}(L')$ to $\operatorname{Var}(L)$, which is given as $(16/45)/(1/5) = 16/9$, is

$$
\left(\frac {1 + \pi / 0 . 1}{1 + 0 . 0 5 / 0 . 1}\right) ^ {2} = \frac {1 6}{9}
$$

Solving for $\pi$,

$$
\begin{array}{l} \frac {0 . 1 + \pi}{0 . 1 + 0 . 0 5} = \frac {4}{3} \\ \pi = \frac {4}{3} (0. 1 5) - 0. 1 = \boxed {0. 1} \quad (\mathbf {C}) \\ \end{array}
$$

31.21. Let $P$ be the annual premium and $y = P / \delta$. We want to minimize

$$
\begin{array}{l} \operatorname {V a r} (0 L) + \mathbf {E} [ 0 L ] ^ {2} = \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) (1 + y) ^ {2} + \left(\bar {A} _ {x} (1 + y) - y\right) ^ {2} \\ = (0. 2 - 0. 3 ^ {2}) (1 + 2 y + y ^ {2}) + (0. 3 - 0. 7 y) ^ {2} \\ = 0. 1 1 + 0. 2 2 y + 0. 1 1 y ^ {2} + 0. 0 9 - 0. 4 2 y + 0. 4 9 y ^ {2} \\ = 0. 6 y ^ {2} - 0. 2 y + 0. 2 \\ \end{array}
$$

The minimum of a quadratic $ax^2 + bx + c$ is assumed at $-b/2a$, which here is $0.2/1.2 = 1/6$. So $P/\delta = 1/6$ and $P = \boxed{0.01}$.

31.22. Let $P$ be the premium

$$
\begin{array}{l} \mathbf {E} [ L ] = 1 0 0 0 \bar {A} _ {x} - 6 0 \left(\frac {1 - \bar {A} _ {x}}{\delta}\right) \\ = 5 1 5 - 6 0 \left(\frac {0 . 4 8 5}{0 . 0 5}\right) = - 6 7 \\ \end{array}
$$

$$
\begin{array}{l} \operatorname {V a r} (L) = \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) \left(1 0 0 0 + \frac {6 0}{\delta}\right) ^ {2} \\ = (0. 3 0 5 - 0. 5 1 5 ^ {2}) (2 2 0 0 ^ {2}) = 1 9 2, 5 1 1 \\ \end{array}
$$

We need $n$ such that

$$
\begin{array}{l} 1. 6 4 5 \sqrt {\frac {1 9 2 , 5 1 1}{n}} = 6 7 \\ \frac {1 9 2 , 5 1 1}{n} = \left(\frac {6 7}{1 . 6 4 5}\right) ^ {2} \\ n = \frac {(1 9 2 , 5 1 1) (1 . 6 4 5 ^ {2})}{6 7 ^ {2}} = 1 1 6. 0 5 \\ \end{array}
$$

Hence 117 policies are needed.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 664 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

31.23.

(a) If $T_x > 10$, then the insurer keeps the premiums and the loss is $-G\bar{a}_{\overline{10}}$. Otherwise the insurer returns all the premiums and pays the death benefit, so the loss is the death benefit, $v^{T_x}$.

(b) Let's compute the first and second moments of the loss. The first moment of the loss is

$$
\mathbf{E}[L] = \mathbf{E}[L \mid T_x \leq 10] \Pr(T_x \leq 10) + \mathbf{E}[L \mid T_x > 10] \Pr(T_x > 10)
$$

The expected value of the loss given that $T_x \leq 10$ is

$$
\frac{\int_0^{10} v^{T_x} \, t \, p_x \, \mu_{x+t} \, \mathrm{d}t}{\Pr(T_x \leq 10)} = \frac{\bar{A}_{\frac{1}{2};\overline{10}}}{10 q_x}
$$

The value of the loss given that $T_x > 10$ is $-G\bar{a}_{\overline{10}}$. So

$$
\begin{array}{l}
\mathbf{E}[L] = \left(\frac{\bar{A}_{\frac{1}{2};\overline{10}}}{10 q_x}\right)_{10 q_x} - G\bar{a}_{\overline{10}} \, 10 p_x \\
= \bar{A}_{\frac{1}{2};\overline{10}} - G\bar{a}_{\overline{10}} \, 10 p_x \\
\end{array}
$$

The second moment of the loss is

$$
\mathbf{E}[L^2] = \mathbf{E}[L^2 \mid T_x \leq 10] \Pr(T_x \leq 10) + \mathbf{E}[L^2 \mid T_x > 10] \Pr(T_x > 10)
$$

The second moment of the loss given that $T_x \leq 10$ is

$$
\frac{\int_0^{10} v^{2T_x} \, t \, p_x \, \mu_{x+t} \, \mathrm{d}t}{\Pr(T_x \leq 10)} = \frac{2\bar{A}_{\frac{1}{2};\overline{10}}}{10 q_x}
$$

So

$$
\mathbf{E}[L^2] = 2\bar{A}_{\frac{1}{2};\overline{10}} + 10 p_x (G\bar{a}_{\overline{10}})^2
$$

The variance of the loss is

$$
\begin{array}{l}
\operatorname{Var}(L) = 2\bar{A}_{\frac{1}{2};\overline{10}} + 10 p_x (G\bar{a}_{\overline{10}})^2 - (\bar{A}_{\frac{1}{2};\overline{10}})^2 + 2\bar{A}_{\frac{1}{2};\overline{10}} \cdot 10 p_x G\bar{a}_{\overline{10}} - G^2(\bar{a}_{\overline{10}})^2(10 p_x)^2 \\
= 2\bar{A}_{\frac{1}{2};\overline{10}} + G^2(\bar{a}_{\overline{10}})^2_{10} p_x_{10} q_x - (\bar{A}_{\frac{1}{2};\overline{10}})^2 + 2\bar{A}_{\frac{1}{2};\overline{10}} \cdot 10 p_x G\bar{a}_{\overline{10}} \\
\end{array}
$$

where the fourth term on the second line combines the second and fifth terms on the first line.

(c) Setting the expression we developed for $\mathbf{E}[L]$ in (b) to 0, we get

$$
G = \frac{\bar{A}_{\frac{1}{2};\overline{10}}}{\bar{a}_{\overline{10}} \, 10 p_x}
$$

Also, $\operatorname{Var}(L) = \mathbf{E}[L^2]$ since $\mathbf{E}[L] = 0$. Using the expression for $\mathbf{E}[L^2]$ that we developed in (b),

$$
\begin{array}{l}
\mathbf{E}[L^2] = 2\bar{A}_{\frac{1}{2};\overline{10}} + 10 p_x \left( \left( \frac{\bar{A}_{\frac{1}{2};\overline{10}}}{\bar{a}_{\overline{10}} \, 10 p_x} \right) \bar{a}_{\overline{10}} \right)^2 \\
= 2\bar{A}_{\frac{1}{2};\overline{10}} + \frac{(\bar{A}_{\frac{1}{2};\overline{10}})^2}{10 p_x} \\
\end{array}
$$

31.24. The net premium is

$$
P = \frac{1}{\bar{a}_x} - \bar{\delta} = \frac{1}{12} - 0.05 = 0.033333
$$

The gross premium is $0.033333 + 0.0033$ and expenses are 0.0010, so by equation (30.5),

$$
\begin{array}{l}
\operatorname{Var}(0L) = \operatorname{Var}(v^{T_x}) \left(1 + \frac{0.033333 + 0.0033 - 0.0010}{0.05} \right)^2 \\
= 0.1(1.71266^2) = \boxed{0.29332} \quad \text{(D)} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 665 -->

QUIZ SOLUTIONS FOR LESSON 31
643

31.25. To use equation (30.5), we need the net premium $P$.

$$
P = \frac {1}{\bar {a} _ {x}} - \delta = \frac {1}{12} - 0.04 = \frac {13}{300}
$$

Then the variance is

$$
\begin{array}{l}
\operatorname {Var} (0 L) = \operatorname {Var} \left(v ^ {T _ {0}}\right) \left(1 + \frac {G - e}{\delta}\right) ^ {2} \\
= 0.1 \left(1 + \frac {13/300 + 0.0066 - 0.0050}{0.04}\right) ^ {2} \\
= 0.1 (2.173333^2) = \boxed {0.47234} \quad (\mathrm {E})
\end{array}
$$

31.26. First let's calculate $G$, the gross premium.

$$
G \bar {a} _ {x} = 1000 \bar {A} _ {x} + (0.06 G + 1) \bar {a} _ {x} + 0.5 G + 10
$$

$$
G (19.5) = 220 + 19.5 + 10 + G \left(0.06 (19.5) \div 0.5\right)
$$

$$
G (17.83) = 249.5
$$

$$
G = 13.9933
$$

We'll also need $\delta$.

$$
\bar {a} _ {x} = \frac {1 - \bar {A} _ {x}}{\delta}
$$

$$
\delta = \frac {1 - 0.22}{19.5} = 0.04
$$

By equation (30.5), the variance is

$$
\begin{array}{l}
\operatorname {Var} (0 L) = \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) \left(1000 + \frac {0.94 (13.9933) - 1}{0.04}\right) ^ {2} \\
= (0.10 - 0.22^2) (1303.843^2) = \boxed {87,720}
\end{array}
$$

# Quiz Solutions

31-1. We'll use formula (31.2).

$$
\bar {A} _ {70} = \frac {\bar {a} _ {\overline {{4 0 1}}}}{4 0} = \frac {1 - e ^ {- 2}}{2} = 0.432332
$$

$$
{ } ^ { 2 } \bar { A } _ { 7 0 } = \frac { \bar { a } _ { \overline { { 4 0 } } 0 . 1 0 } } { 4 0 } = \frac { 1 - e ^ { - 4 } } { 4 } = 0.245421
$$

$$
\begin{array}{l}
\operatorname {Var} (0 L) = \frac {^ {2} \bar {A} _ {7 0} - \bar {A} _ {7 0} ^ {2}}{(1 - \bar {A} _ {7 0}) ^ {2}} \\
= \frac {0.245421 - 0.432332^2}{(1 - 0.432332)^2} = \boxed {0.1816}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 666 -->

31. PREMIUMS: VARIANCE OF FUTURE LOSS, CONTINUOUS

![img-1.jpeg](_assets/Lesson 31 - Premiums - Variance of Future Loss, Continuous/p666-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
