<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 7 Survival Distributions: Force of Mortality -->



<!-- page 131 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 7

# Survival Distributions: Force of Mortality

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 2.3

As discussed in the previous lesson, we are assuming that the distribution function of the time-to-death random variable $T_{x}$, or $F_{x}(t)$, is differentiable, and therefore the probability density function of the time-to-death random variable, or $f_{x}(t)$, is

$$
f _ {x} (t) = \frac {\mathrm {d} F _ {x} (t)}{\mathrm {d} t} = - \frac {\mathrm {d} S _ {x} (t)}{\mathrm {d} t}
$$

We can derive $F$ or $S$ from $f$ by integrating:

$$
F _ {x} (t) = \int_ {0} ^ {t} f _ {x} (u) d u
$$

$$
S _ {x} (t) = \int_ {t} ^ {\infty} f _ {x} (u) d u
$$

A function related to density is the force of mortality, denoted by $\mu_{x}$. For the time-to-death random variable $T_{x}$, this is the hazard rate function discussed in Lesson 1 on page 3. It measures the rate of mortality at age $x$, given survival to age $x$. It can also be defined as the probability of death in a small amount of time after age $x$, given survival to age $x$, or

$$
\mu_ {x} = \lim  _ {\mathrm {d} x \rightarrow 0 ^ {+}} \frac {1}{\mathrm {d} x} \Pr (T _ {0} \leq x + \mathrm {d} x \mid T _ {0} > x)
$$

Now,

$$
\Pr (T _ {0} \leq x + h \mid T _ {0} > x) = \frac {S _ {0} (x) - S _ {0} (x + h)}{S _ {0} (x)}
$$

so the force of mortality can be written as

$$
\begin{array}{l} \mu_ {x} = \frac {1}{S _ {0} (x)} \lim  _ {h \rightarrow 0} \frac {S _ {0} (x) - S _ {0} (x + h)}{h} \\ = - \frac {\mathrm {d} S _ {0} (x) / \mathrm {d} x}{S _ {0} (x)} \tag {*} \\ = \frac {f _ {0} (x)}{S _ {0} (x)} \quad \text {(*)} \\ \end{array}
$$

Since $S_{x}(t) = S_{0}(x + t) / S_{0}(x)$, differentiating this expression with respect to $t$, we get

$$
f _ {x} (t) = f _ {0} (x + t) / S _ {0} (x)
$$

It follows that

$$
\frac {f _ {x} (t)}{S _ {x} (t)} = \frac {f _ {0} (x + t) / S _ {0} (x)}{S _ {0} (x + t) / S _ {0} (x)} = \frac {f _ {0} (x + t)}{S _ {0} (x + t)}
$$

and by (**)

$$
\mu_ {x + t} = \frac {f _ {0} (x + t)}{S _ {0} (x + t)} = \frac {f _ {x} (t)}{S _ {x} (t)}
$$

Therefore

$$
\mu_ {x + t} = \frac {f _ {x} (t)}{S _ {x} (t)} \tag {7.1}
$$



<!-- page 132 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

regardless of which $x$ or $t$ you pick. As long as you hold the sum $x + t$ fixed, you're free to pick any $x$ and $t$ you wish in order to calculate $\mu_{x + t}$. For example, if you want to calculate $\mu_{50}$ and you are given probability functions $f_{30}(t)$ and $S_{30}(t)$, you may calculate $\mu_{50} = f_{30}(20) / S_{30}(20)$.

In the Bowers textbook formerly on the syllabus, despite the fact that $\mu_{x + t}$ is only a function of $x + t$ and not a function of $x$ and $t$ separately, they used the notation $\mu_x(t)$ to mean the same as what we mean by $\mu_{x + t}$. This emphasizes that $x$ is generally held fixed and only $t$ varies. For example, $\mu_{50} = \mu_{30}(20) = \mu_{15}(35)$. The "default" value of the argument $t$ is 0, not 1. $\mu_{20}$ is not $\mu_{20}(1)$. Sometimes, the notation $\mu (x)$ is used to mean $\mu_{x}$. In this manual, we will almost always use the notation $\mu_{x}$ and not $\mu_{x}(t)$ or $\mu (x)$, and the exam will always use that notation.

Since $S_{x}(t) = {}_{t}p_{x}$ and $F_{x}(t) = {}_{t}q_{x}$ so that $f_{x}(t) = \mathrm{d}_{t}q_{x} / \mathrm{d}t$, formula (7.1) can be written as

$$
\mu_{x + t} = \frac{\mathrm{d}_{t} q_{x} / \mathrm{d} t}{{}_{t} p_{x}} \tag{7.2}
$$

The derivative of the logarithm of a function equals the derivative of the function divided by the function:

$$
\frac{\mathrm{d} \ln h(x)}{\mathrm{d} x} = \frac{\mathrm{d} h(x) / \mathrm{d} x}{h(x)} \quad \text{for any function } h
$$

Therefore from $(^{*})$, we have

$$
\mu_{x} = - \frac{\mathrm{d} \ln S_{0}(x)}{\mathrm{d} x}
$$

or

$$
\begin{aligned}
\mu_{x + t} &amp;= - \frac{\mathrm{d} \ln S_{x}(t)}{\mathrm{d} t} \tag{7.3} \\
&amp;= - \frac{\mathrm{d} \ln {}_{t} p_{x}}{\mathrm{d} t} \tag{7.4}
\end{aligned}
$$

where we're free to choose any $x$ and $t$ that add up to the subscript of $\mu$. Going in the other direction

$$
S_{x}(t) = \exp \left(- \int_{0}^{t} \mu_{x + s} \, \mathrm{d}s\right) \tag{7.5}
$$

$$
{}_{t} p_{x} = \exp \left(- \int_{0}^{t} \mu_{x + s} \, \mathrm{d}s\right) \tag{7.6}
$$

$$
= \exp \left(- \int_{x}^{x + t} \mu_{s} \, \mathrm{d}s\right) \tag{7.7}
$$

The only difference between the last two expressions is the variable of integration; otherwise they are equivalent.

What you should remember about equations (7.6) and (7.7) is if you integrate $\mu_{x}$ from a lower bound to an upper bound, and then exponentiate the negative of the integral, you get the probability of survival to the age represented by the upper bound, conditional on survival to the age represented by the lower bound. You can calculate $t q_{x}$ as the complement of an exponentiated integral, but you cannot calculate $t \mid u q_{x}$ directly in this fashion. Instead, you express it as $t p_{x} - t + u p_{x}$ and calculate the two survival probabilities in terms of $\mu_{s}$.

EXAMPLE 7A You are given that $\mu_{35 + t} = 1 / (100 + t)$

1. Calculate ${}_{10}p_{35}$.
2. Calculate ${}_{20}q_{45}$.
3. Calculate ${}_{10|20}q_{40}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 133 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

SOLUTION: 1. We want the probability of survival to 45 given survival to 35, so we'll integrate $\mu$ from age 35 to age 45. $\mu_{35}(0)$ represents age 35 and $\mu_{35}(10)$ represents age 45.

$$
\begin{array}{l}
{}_{10}p_{35} = \exp \left(-\int_{0}^{10} \mu_{35+s} \, ds\right) \\
= \exp \left(-\int_{0}^{10} \frac{ds}{100 + s}\right) \\
= \exp \left(-\left(\ln 110 - \ln 100\right)\right) \\
= \exp \ln \frac{100}{110} = \boxed{\frac{10}{11}}
\end{array}
$$

2. We calculate the probability of survival to 65 given survival to 45 and then take the complement.

$$
\begin{array}{l}
{}_{20}p_{45} = \exp \left(-\int_{10}^{30} \mu_{35+s} \, ds\right) \\
= \exp \left(-\int_{10}^{30} \frac{ds}{100 + s}\right) \\
= \exp \left(-\left(\ln 130 - \ln 110\right)\right) \\
= \exp \ln \frac{110}{130} = \frac{11}{13}
\end{array}
$$

$$
{}_{20}q_{45} = \boxed{\frac{2}{13}}
$$

3. This can be evaluated as ${}_{10}p_{40} - {}_{30}p_{40}$ or as ${}_{10}p_{40} \cdot {}_{20}q_{50}$; either way, we need two integrals to evaluate this. We'll use the former expression. We already saw in the previous two solutions that for this force of mortality, ${}_{1}p_{x} = (65 + x) / (65 + x + t)$.

$$
\begin{array}{l}
{}_{10} \cdot {}_{20}q_{40} = {}_{10}p_{40} - {}_{30}p_{40} \\
= \frac{65 + 40}{65 + 50} - \frac{65 + 40}{65 + 70} \\
= \frac{105}{115} - \frac{105}{135} = \boxed{0.135266}
\end{array}
$$

![img-0.jpeg](_assets/Lesson 07 - Survival Distributions - Force of Mortality/p133-i0-img-0.jpeg)

# Quiz 7-1

The force of mortality is $\mu_x = 0.001\sqrt{x}$.

Calculate the probability of someone age 20 surviving 30 years and then dying in the next 10 years.

By equation (7.1), the density function for $T_x$ is

$$
f_x(t) = S_x(t) \mu_{x + t} = {}_1p_x \mu_{x + t} \tag{7.8}
$$

Thus, probabilities of $T_x$ being in a given range can be computed by integrating ${}_1p_x \mu_{x + t}$ over that range:

$$
\Pr \left(t < T_x \leq t + u\right) = {}_1u q_x = \int_{t}^{t + u} {}_s p_x \mu_{x + s} \, ds \tag{7.9}
$$

and in particular,

$$
{}_1q_x = \int_{0}^{t} {}_s p_x \mu_{x + s} \, ds \tag{7.10}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 134 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

In order for  $\mu_x$  to be a legitimate force of mortality, the survival function must go to zero as  $x$  goes to infinity, which by equation (7.5) means that  $\int_0^x \mu_t \, \mathrm{d}t$  must go to infinity as  $x$  goes to infinity.  $\mu_x$  itself does not have to go to infinity, although for a realistic mortality function it would keep increasing as  $x$  increases for  $x$  greater than 30 or so.

You should understand how a linear transformation of  $\mu$  affects  $p$ . Look at equation (7.6). Since  $\mu$  is exponentiated to get  $p$ , adding something to  $\mu$  corresponds to multiplying  $p_x$  by  $e$  to negative  $t$  times that something. Multiplying  $\mu$  by a constant corresponds to raising  $p$  to that power. In other words,

- Suppose one person has force of mortality  $\mu_{x + s}$  for  $0 \leq s \leq t$  and survival probability  $p_x$  and another one has force of mortality  $\mu_{x + s}'$  for  $0 \leq s \leq t$  and survival probability  $p_x'$ . Then a person who has force of mortality  $\mu_{x + s} + \mu_{x + s}'$  for  $0 \leq s \leq t$  has survival probability  $p_x p_x'$ . In particular, if  $\mu_{x + s}'$  is constant  $k$  for all  $s$ , then the survival probability for the third person is  $e^{-kt} p_x$ .
- If a force of mortality  $\mu_{x + s}$ ,  $0 \leq s \leq t$ , results in survival probability  $p_x$ , then a force of mortality of  $k\mu_{x + s}$ ,  $0 \leq s \leq t$  will result in survival probability  $(p_x)^k$ .

Note that the force of mortality must be multiplied or added throughout an entire range of values  $0 \leq s \leq t$  in order for these results to be true.

EXAMPLE 7B  $\star$  Sarah's force of mortality is  $\mu_{x}$ , and her probability of dying at age 70,  $q_{70}$ , is 0.01. Toby's force of mortality is  $\mu_{x}^{\prime} = 0.5\mu_{x} + 0.1$ .

Calculate Toby's probability of dying at age 70.

SOLUTION: As discussed above, multiplying the force of mortality by 0.5 results in raising the probability of survival to the 0.5 power. Adding 0.1 to the force of mortality for one year multiplies the survival probability by  $e^{-0.1}$ . So the answer will be  $1 - (1 - 0.01)^{0.5}e^{-0.1}$ . Once you get used to this, you will not have to carry out the math. But this time around, let's work it out step by step.

Denoting Toby's functions with primes, we have

|  p'70 = exp(-∫01μ'70+t dt) | by equation (7.6) applied to primed functions  |
| --- | --- |
|  = exp(-∫01(0.5μ70+t + 0.1)dt) | using the information given in the example to expand μ'  |
|  = (exp(-∫010.5μ70+t dt)) (exp(-∫010.1 dt)) |   |
|  = (exp(-0.5∫01μ70+t dt)) (e-0.1) |   |
|  = (exp(-∫01μ70+t dt))0.5 (e-0.1) |   |
|  = (p'70) (e-0.1) | by equation (7.6) applied to unprimed functions  |
|  = ((1 - q70)0.5) (e-0.1) |   |
|  = (0.990.5)(e-0.1) |   |
|  = 0.90030 |   |

Hence,  $q_{70}^{\prime} = \boxed{0.09970}$ .

Exam questions will expect you to go between  $\mu$  and  $S$ ,  $p$ , or  $q$ , in either direction. Table 7.1 reviews the relationships between these functions. Figure 7.1 diagrams the relationships, with the actuarial notation on top of each circle and the mathematical notation on the bottom.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 135 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

![img-1.jpeg](_assets/Lesson 07 - Survival Distributions - Force of Mortality/p135-i0-img-1.jpeg)
Figure 7.1: Relationships between  $_{tp_x}$ ,  $_{tq_x}$ , and  $\mu_{x + t}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 136 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

Table 7.1: Formula Summary for this lesson

|  μx+t = f(x(t)/Sx(t)) | (7.1)  |
| --- | --- |
|  = d_tq_x/dt /tp_x | (7.2)  |
|  = -d/dt ln Sx(t) | (7.3)  |
|  = -d ln tp_x /dt | (7.4)  |
|  Sx(t) = exp(-∫0^t μx+s ds) | (7.5)  |
|  tp_x = exp(-∫0^t μx+s ds) | (7.6)  |
|  = exp(-∫x^x+t μs ds) | (7.7)  |
|  f(x(t) = tp_x μx+t) | (7.8)  |
|  t|u q_x = ∫t^t+u s p_x μx+s ds | (7.9)  |
|  tq_x = ∫0^t s p_x μx+s ds | (7.10)  |

If  $\mu_{x + s}^{\prime} = \mu_{x + s} + k$  for  $0\leq s\leq t$ , then  $t p_x^\prime = t p_x e^{-kt}$ . More generally, if  $\mu_{x + s} = \hat{\mu}_{x + s} + \hat{\mu}_{x + s}$  for  $0\leq s\leq t$ , then  $t p_x = t \hat{p}_x t \hat{p}_x$

If  $\mu_{x + s}^{\prime} = k\mu_{x + s}$  for  $0\leq s\leq t$  , then  $t p_x^\prime = (t p_x)^k$

It follows from equation (7.5) that for  $\mu_{x}$  to be a valid force of mortality, we must have  $\lim_{t\to \infty}\int_0^t\mu_x\mathrm{d}x = \infty$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 137 -->

EXERCISES FOR LESSON 7
115

# Exercises

7.1.  $\star$  A person age 70 is subject to the following force of mortality:

$$
\mu_{70+t} = \begin{cases} 0.01 &amp; t \leq 5 \\ 0.02 &amp; t > 5 \end{cases}
$$

Calculate $_{20}p_{70}$ for this person.

7.2.  $\star$  [CAS4-S88:15] (1 point) The force of mortality is

$$
\mu_{x} = \frac{1}{100 - x}
$$

Calculate $_{10}p_{50}$.

(A) Less than 0.82
(B) At least 0.82, but less than 0.84
(C) At least 0.84, but less than 0.86
(D) At least 0.86, but less than 0.88
(E) At least 0.88

7.3.  $\star$  [CAS4A-F97:8] (1 point) Given that the force of mortality $\mu_x = 2x$, determine the cumulative distribution function for the random variable time until death, $F_0(x)$, the density function for that random variable, $f_0(x)$, and the survival function $S_0(x)$.

(A) $F_0(x) = 1 - e^{x^2}$  $f_0(x) = 2x e^{-x^2}$  $S_0(x) = e^{-x^2}$
(B) $F_0(x) = 1 - e^{-x^2}$  $f_0(x) = 2e^{-x^2}$  $S_0(x) = e^{x^2}$
(C) $F_0(x) = 1 - 2x$  $f_0(x) = 2e^{-x^2}$  $S_0(x) = e^{x^2}$
(D) $F_0(x) = 1 - e^{x^2}$  $f_0(x) = x e^{-x^2}$  $S_0(x) = e^{2x}$
(E) $F_0(x) = 1 - e^{-x^2}$  $f_0(x) = 2x e^{-x^2}$  $S_0(x) = e^{-x^2}$

7.4.  $\star$  [CAS4A-F99:12] (1 point) If $l_x = 100(k - 0.5x)^{2/3}$ and $\mu_{50} = \frac{1}{48}$, what is the value of $k$?

(A) Less than 40
(B) At least 40, but less than 42
(C) At least 42, but less than 44
(D) At least 44, but less than 46
(E) At least 46

7.5.  $\star$  The force of mortality for Kevin is $\mu_x = kx^2$. The force of mortality for Kira is $\hat{\mu}_x = 2$.

Determine the $k$ for which $_{5}p_{10}$ is the same for Kevin and Kira.

7.6.  $\star$  You are given that the force of mortality is $\mu_x = 1.5(1.1^x)$, $x > 0$.

Calculate $_{2}p_{1}$.

7.7.  $\star$  You are given that

$$
{}_x p_0 = \frac{-x^2 - 30x + 18000}{18,000} \quad 0 \leq x \leq 120
$$

Develop an expression for $\mu_x$ valid for $0 < x < 120$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 138 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.8. For a standard life, $5p_{45} = 0.98$. Since Boris, age 45, is recovering from surgery, he is subject to extra mortality. Therefore, the $\mu_x$ applying to Boris is increased for $x$ between 45 and 50. The increase over the $\mu_x$ for a standard life is 0.002 at $x = 45$, decreasing in a straight line to 0 at age 50.

Calculate $5p_{45}$ for Boris.

7.9. [4-S86:26] You are given $\mu_x = 2x / (10,000 - x^2)$ for $0 \leq x \leq 100$.

Determine $q_{x}$.

(A) $\frac{2x + 1}{10,000 - x^2}$
(B) $\frac{4x + 2}{10,000 - x^2}$
(C) $\frac{6x + 3}{10,000 - x^2}$
(D) $\frac{2x + 1}{29,999 - 3x^2 - 3x}$
(E) $\frac{6x + 1}{29,999 - 3x^2 - 3x}$

7.10. [4-S86:31] A mortality table has a force of mortality $\mu_{x + t}$ and mortality rate $q_{x}$. A second mortality table has a force of mortality $\mu_{x + t}^{*}$ and mortality rate $q_{x}^{*}$.

You are given $\mu_{x + t}^{*} = 0.5\mu_{x + t}$ for $0 \leq t \leq 1$.

Calculate $q_{x}^{*}$.

(A) $1 - \sqrt{1 - q_x}$

(B) $\sqrt{q_x}$

(C) $0.5q_{x}$

(D) $(q_{x})^{2}$

(E) $q_{x} - (q_{x})^{2}$

7.11. [CAS4A-S93:12] (2 points) A mortality table for a subset of the population with better than average health is constructed by dividing the force of mortality in the standard table by 2. The probability of an 80-year-old dying within the next year is defined in the standard table as $q_{80}$ and in the revised table it is defined as $q_{80}^{*}$. In the standard table $q_{80} = 0.30$.

Determine the value of $q_{80}^{*}$ in the revised table.

(A) Less than 0.150
(B) At least 0.150, but less than 0.155
(C) At least 0.155, but less than 0.160
(D) At least 0.160, but less than 0.165
(E) At least 0.165

7.12. [150-S88:1] You are given:

i) $\hat{\mu}_{x + t} = \mu_{x + t} - k, 0 \leq t \leq 1$
ii) $\hat{q}_x = 0$, where $\hat{q}_x$ is based on the force of mortality $\hat{\mu}_{x + t}$.

Determine $k$.

(A) $-\ln p_{x}$

(B) $\ln p_{x}$

(C) $-\ln q_{x}$

(D) $\ln q_{x}$

(E) $q_{x}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 139 -->

EXERCISES FOR LESSON 7
117

7.13. [150-F88:6] Which of the following functions can serve as a force of mortality?

I.  $Bc^{x}$  $B > 0, 0 < c < 1, x \geq 0$
II.  $B(x + 1)^{-0.5}$  $B > 0, x \geq 0$
III.  $k(x + 1)^n$  $k > 0, n > 0, x \geq 0$

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

7.14. [CAS4A-F99:13] (2 points) Which of the following equations define valid mortality functions?

1.  $\mu_{x} = (1 + x)^{-3}$  $x\geq 0$
2.  $\mu_{x} = 0.05(1.01)^{x}$  $x\geq 0$
3.  $f_{0}(x) = e^{-x / 2}$  $x\geq 0$

(A) 1
(B) 2
(C) 1,2
(D) 1,3
(E) 2,3

7.15. [CAS3-F04:7] Which of the following formulas could serve as a force of mortality?

1.  $\mu_{x} = BC^{x}$  $B > 0, C > 1$
2.  $\mu_{x} = a(b + x)^{-1}, a > 0, b > 0$
3.  $\mu_{x} = (1 + x)^{-3}, x \geq 0$

(A) 1 only
(B) 2 only
(C) 3 only
(D) 1 and 2 only
(E) 1 and 3 only

7.16. You are given:

i)  $f_{40}(15) = 0.0010$
ii)  $_{10}p_{40} = 0.96$

Calculate  $f_{50}(5)$

7.17. The probability density function for survival of a newborn is

$$
f _ {0} (t) = \frac {3 0 t ^ {4} (1 0 0 - t)}{1 0 0 ^ {6}}, \quad 0 <   t \leq 1 0 0
$$

Calculate  $\mu_{80}$

7.18. [150-F88:15] You are given  $F_0(x) = 1 - \frac{1}{x + 1}$  for  $x \geq 0$ . Which of the following are true?

I.  $_{x}p_{0} = 1 / (x + 1)$
II.  $\mu_{49} = 0.02$
III.  $_{10}p_{39} = 0.80$

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

7.19. [150-S90:12] You are given

i)  $\mu_{x} = A + e^{x}$  for  $x\geq 0$
ii)  $_{0.5}p_0 = 0.50$

Calculate  $A$

(A) -0.26
(B) -0.09
(C) 0.00
(D) 0.09
(E) 0.26

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 140 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.20. [3-F00:36] Given:

i)  $\mu_{x} = F + e^{2x}, x \geq 0$
ii)  $0.4p_{0} = 0.50$

Calculate  $F$

(A)  $-0.20$

(B)  $-0.09$

(C) 0.00

(D) 0.09

(E) 0.20

7.21. [150-81-94:48] You are given:

$$
S _ {0} (x) = \frac {(1 0 - x) ^ {2}}{1 0 0} \quad 0 \leq x \leq 1 0.
$$

Calculate the difference between the force of mortality at age 1, and the probability that (1) dies before age 2.

(A) 0.007

(B) 0.010

(C) 0.012

(D) 0.016

(E) 0.024

7.22. [CAS4-S86:17] (1 point) A subgroup of lives is subject to twice the normal force of mortality. In other words,

$$
\mu_ {x} ^ {\prime} = 2 \mu_ {x}
$$

where a prime indicates the rate for the subgroup.

Express  $q_{x}^{\prime}$  in terms of  $q_{x}$ .

(A)  $(q_{x})^{2}$
(B)  $(q_{x})^{2} - 2q_{x}$
(C)  $2q_{x} - (q_{x})^{2}$
(D)  $2(q_{x})^{2} - q_{x}$
(E)  $2q_{x} + (q_{x})^{2}$

7.23. [CAS4A-S92:16] (2 points) You are given that  $p_{30} = 0.95$  for a standard insured with force of mortality  $\mu_{30 + t}$ ,  $0 \leq t \leq 1$ . For a preferred insured, the force of mortality is  $\mu_{30 + t} - c$  for  $0 \leq t \leq 1$ .

Determine  $c$  such that the probability that (30) will die within one year is  $25\%$  lower for a preferred insured than for a standard.

(A) Less than 0.014
(B) At least 0.014, but less than 0.015
(C) At least 0.015, but less than 0.016
(D) At least 0.016, but less than 0.017
(E) At least 0.017

7.24. [CAS4A-S96:16] (2 points) A life table for severely disabled lives is created by modifying an existing life table by doubling the force of mortality at all ages.

In the original table,  $q_{75} = 0.12$ .

Calculate  $q_{75}$  in the modified table.

(A) Less than 0.21
(B) At least 0.21, but less than 0.23
(C) At least 0.23, but less than 0.25
(D) At least 0.25, but less than 0.27
(E) At least 0.27

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 141 -->

EXERCISES FOR LESSON 7
119

7.25. [CAS4A-F92:2] (1 point) You are given $S_0(x) = e^{-x^3 / 12}$ for $x \geq 0$.

Determine $\mu_x$.

(A) $-x^{2} / 4$

(B) $1 - x^{2} / 4$

(C) $x^{2} / 4$

(D) $(x^{2} / 4)e^{-x^{2} / 12}$

(E) $-x^{3} / 12$

7.26. You are given that $_{t}p_{x} = 1 - t^{2} / 100$ for $0 < t \leq 10$.

Calculate $\mu_{x + 5}$

7.27. [150-83-96:15] You are given:

i) $\mu_{35 + t} = \mu, 0 \leq t \leq 1$.

ii) $p_{35} = 0.985$

iii) $\mu_{35 + t}^{\prime}$ is the force of mortality for (35) subject to an additional hazard, $0 \leq t \leq 1$.

iv) $\mu_{35 + t}^{\prime} = \mu + c, 0 \leq t \leq 0.5$

v) The additional force of mortality decreases uniformly from $c$ to 0 between age 35.5 and 36.

Determine the probability that (35) subject to the additional hazard will not survive to age 36.

(A) $0.015e^{-0.25c}$

(B) $0.015e^{0.25c}$

(C) $1 - 0.985e^{-c}$

(D) $1 - 0.985e^{-0.5c}$

(E) $1 - 0.985e^{-0.75c}$

7.28. You are given the force of failure for a battery is $0.1x$, with $x$ measured in hours of use.

Calculate the probability that the battery will last 10 hours.

7.29. [3-S01:28] For a population of individuals, you are given:

i) Each individual has a constant force of mortality.

ii) The forces of mortality are uniformly distributed over the interval $(0, 2)$.

Calculate the probability that an individual drawn at random from this population dies within one year.

(A) 0.37

(B) 0.43

(C) 0.50

(D) 0.57

(E) 0.63

7.30. [CAS4A-F96:8] (2 points) At birth, infants are subject to a decreasing force of mortality during the early months of life. Assume a newborn infant is subject to a force of mortality given by

$$
\mu_{x} = \frac{1}{10 + x} \quad \text{for } x \geq 0, \text{ where } x \text{ is expressed in months}.
$$

Calculate the probability that a newborn infant will survive 5 months and die in the ensuing 15 months.

(A) Less than 0.15

(B) At least 0.15, but less than 0.20

(C) At least 0.20, but less than 0.25

(D) At least 0.25, but less than 0.30

(E) At least 0.30

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 142 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.31. [CAS4A-F97:11] (2 points) You are given a life, age 30, subject to a force of mortality of

$$
\mu_{x} = 0.02x^{0.5} \quad \text{for } 20 \leq x \leq 50
$$

Determine the probability that this life will survive 5 years and die during the following year.

(A) Less than 0.044
(B) At least 0.044, but less than 0.052
(C) At least 0.052, but less than 0.060
(D) At least 0.060, but less than 0.068
(E) At least 0.068

7.32. [150-F97:17] You are given:

i) The force of mortality is a constant, $\mu$.
ii) $\mu \leq 1$.
iii) $\frac{3}{3} \cdot \frac{3}{2} \cdot 33 = 0.0030$

Calculate $1000\mu$.

(A) 0.8
(B) 0.9
(C) 1.0
(D) 1.1
(E) 1.2

7.33. You are given that $p_x = 0.85$ for a person whose future lifetime has force of mortality $\mu_{x+s}$ for $s \leq 1$. For another person, future lifetime has force of mortality $\mu_{x+s}' = 1.1\mu_{x+s} - 0.05$ for $s \leq 1$.

Calculate $p_x$ for this other person.

7.34. For a certain individual, mortality follows the Standard Ultimate Life Table, except that the force of mortality is double the force of mortality underlying the Standard Ultimate Life Table between the $45^{\text{th}}$ and $50^{\text{th}}$ birthdays.

Calculate $\frac{5}{5} \cdot \frac{5}{42}$ for this individual.

7.35. [3-S00:17] The future lifetimes of a certain population can be modeled as follows:

i) Each individual's future lifetime is exponentially distributed with constant hazard rate $\theta$.
ii) Over the population, $\theta$ is uniformly distributed over (1, 11).

Calculate the probability of surviving to time 0.5, for an individual randomly selected at time 0.

(A) 0.05
(B) 0.06
(C) 0.09
(D) 0.11
(E) 0.12

7.36. [3-F02:1] Given: The survival function $S_0(x)$, where

$$
S_0(x) =
\begin{cases}
1, &amp; 0 \leq x < 1 \\
1 - \left(e^{x} / 100\right), &amp; 1 \leq x < 4.5 \\
0, &amp; 4.5 \leq x
\end{cases}
$$

Calculate $\mu_4$.

(A) 0.45
(B) 0.55
(C) 0.80
(D) 1.00
(E) 1.20

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 143 -->

EXERCISES FOR LESSON 7
121

7.37. [150-82-94:15] You are given:

i)  $R = 1 - e^{-\int_0^1 \mu_{x + t} \, \mathrm{d}t}$ .
ii)  $S = 1 - e^{-\int_0^1 (\mu_{x + t} - k)\mathrm{d}t}$ .
iii)  $k$  is a positive constant

Determine an expression for  $k$  such that  $S = \frac{2}{3} R$ .

(A)  $\ln \left( \frac{(1 - p_x)}{(1 - \frac{2}{3}q_x)} \right)$
(B)  $\ln \left( \frac{(1 - \frac{2}{3}q_x)}{(1 - p_x)} \right)$
(C)  $\ln \left( \frac{(1 - \frac{2}{3}p_x)}{(1 - p_x)} \right)$
(D)  $\ln \left( \frac{(1 - q_x)}{(1 - \frac{2}{3}q_x)} \right)$
(E)  $\ln \left( \frac{(1 - \frac{2}{3}q_x)}{(1 - q_x)} \right)$

7.38. [3-F02:35] You are given:

i)  $\mu_{x + t}$  is the force of mortality.
ii)  $R = 1 - e^{-\int_0^1 \mu_{x + t} \, \mathrm{d}t}$
iii)  $S = 1 - e^{-\int_0^1 (\mu_{x + t} + k)\mathrm{d}t}$
iv)  $k$  is a constant such that  $S = 0.75R$

Determine an expression for  $k$ .

(A)  $\ln \left( \frac{(1 - q_x)}{(1 - 0.75q_x)} \right)$
(B)  $\ln \left( \frac{(1 - 0.75q_x)}{(1 - p_x)} \right)$
(C)  $\ln \left( \frac{(1 - 0.75p_x)}{(1 - p_x)} \right)$
(D)  $\ln \left( \frac{(1 - p_x)}{(1 - 0.75q_x)} \right)$
(E)  $\ln \left( \frac{(1 - 0.75q_x)}{(1 - q_x)} \right)$

7.39. [CAS3-F04:8] Given  $S_0(x) = \left(1 - (x / 100)\right)^{1/2}$ , for  $0 \leq x \leq 100$ , calculate the probability that a life age 36 will die between ages 51 and 64.

(A) Less than 0.15
(B) At least 0.15, but less than 0.20
(C) At least 0.20, but less than 0.25
(D) At least 0.25, but less than 0.30
(E) At least 0.30

7.40. [SOA3-F04:4] For a population which contains equal numbers of males and females at birth:

i) For males,  $\mu_x^m = 0.10$ ,  $x \geq 0$
ii) For females,  $\mu_x^f = 0.08$ ,  $x \geq 0$

Calculate  $q_{60}$  for this population.

(A) 0.076
(B) 0.081
(C) 0.086
(D) 0.091
(E) 0.096

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 144 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.41. [M-S05:33] You are given:

$$
\mu_{x} = \begin{cases} 0.05 &amp; 50 \leq x < 60 \\ 0.04 &amp; 60 \leq x < 70 \end{cases}
$$

Calculate $\frac{4}{14}q_{50}$.

(A) 0.38

(B) 0.39

(C) 0.41

(D) 0.43

(E) 0.44

7.42. [M-F05:32] For a group of lives aged 30, containing an equal number of smokers and non-smokers, you are given:

i) For non-smokers, $\mu_x^{\mathrm{u}} = 0.08, x \geq 30$

ii) For smokers, $\mu_x^{\mathrm{s}} = 0.16, x \geq 30$

Calculate $q_{80}$ for a life randomly selected from those surviving to age 80.

(A) 0.078

(B) 0.086

(C) 0.095

(D) 0.104

(E) 0.112

7.43. [MLC-S07:1] You are given:

i) $3p_{70} = 0.95$

ii) $2p_{71} = 0.96$

iii) $\int_{71}^{75} \mu_x \, \mathrm{d}x = 0.107$

Calculate $5p_{70}$.

(A) 0.85

(B) 0.86

(C) 0.87

(D) 0.88

(E) 0.89

Additional old SOA Exam LTAM questions: F18:2, F20:B2, S21-1:2,3, F21-B:2,B4(a)

Multiple choice sample questions: 2.6, 2.8, 2.10, 3.15

## Solutions

7.1. We can use equation (7.6) to calculate $_{20}p_{70}$. Namely,

$$
_{20}p_{70} = \exp \left(- \int_{0}^{20} \mu_{70+s} \, \mathrm{d}s\right)
$$

Break the integral up into two parts:

$$
\int_{0}^{5} \mu_{70+t} \, \mathrm{d}t = \int_{0}^{5} 0.01 \, \mathrm{d}t = 0.05
$$

$$
\int_{5}^{20} \mu_{70+t} \, \mathrm{d}t = \int_{5}^{20} 0.02 \, \mathrm{d}t = 0.3
$$

It follows that $_{20}p_{70}$ is the product of the negative exponentiated integrals, $_{20}p_{70} = e^{-0.05 - 0.3} = 0.70469$.

7.2. We will discuss this force of mortality in Subsection 8.2.2. For now, we do this exercise from first principles, using

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 145 -->

EXERCISE SOLUTIONS FOR LESSON 7
123

equation (7.6):

$$
\begin{array}{l}
{}_{10}p_{50} = \exp \left(-\int_{0}^{10} \mu_{50+s} \, ds\right) \\
= \exp \left(-\int_{0}^{10} \frac{ds}{50-s}\right) \\
= \exp \left(\ln(50 - 10) - \ln(50)\right) \\
= \frac{40}{50} = \boxed{0.8} \quad \text{(A)}
\end{array}
$$

7.3. The choices are so poor that only (E) has $S_0(x) = 1 - F_0(x)$, so it is the only choice that could possibly be right, regardless of the mortality assumption.

Anyhow, the integral of $2t$ from 0 to $x$ is $x^2$. We then negate and exponentiate to obtain $S_0(x) = e^{-x^2}$, which after complementing and differentiating verifies all three parts of (E).

7.4. $l_x$ doesn't work for $x > 2k$ (it's negative), so the question is not totally accurate.

We calculate $S_0(x) = {}_x p_0 = l_x / l_0$ and then use equation (7.3).

$$
\begin{array}{l}
S_0(x) = \frac{100(k - 0.5x)^{2/3}}{100k^{2/3}} \\
\ln S_0(x) = \frac{2}{3} \left(\ln(k - 0.5x) - \ln k\right) \\
\mu_x = -\frac{d}{dx} \ln S_0(x) = \frac{2}{3} \cdot \frac{0.5}{k - 0.5x} \\
\mu_{50} = \frac{1}{3(k - 25)} = \frac{1}{48} \\
k = \boxed{41} \quad \text{(B)}
\end{array}
$$

7.5. Since for both Kevin and Kira $sp_{10}$ will be the exponential of negative an integral, it suffices to compare the integrals. For Kira, the integral of 2 from 10 to 15 is 10. For Kevin,

$$
\int_{10}^{15} k x^2 \, dx = \frac{k(15^3 - 10^3)}{3} = 791.6667k
$$

So $k = 10 / 791.6667 = \boxed{0.01263}$.

7.6. This is a Gompertz force of mortality, as we'll learn in the next lesson.

$$
\begin{array}{l}
{}_2p_1 = \exp \left(-\int_{1}^{3} \mu_x \, dx\right) \\
= \exp \left(-\int_{1}^{3} 1.5(1.1^x) \, dx\right) \\
= \exp \left(-\frac{1.5(1.1^3 - 1.1)}{\ln 1.1}\right) \\
= e^{-3.63550} = \boxed{0.02637}
\end{array}
$$

7.7. Notice that the numerator of ${}_x p_0$ factors as

$$
{}_s p_0 = \frac{-1}{18000}(x - 120)(x + 150)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 146 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

Thus $\ln_{x}p_{0} = -\ln 18000 + \ln (120 - x) + \ln (x + 150)$. Notice that $120 - x$ is positive in the range $0 < x < 120$. Differentiating and negating,

$$
\mu_{x} = \frac{1}{120 - x} - \frac{1}{x + 150} = -\frac{1}{x - 120} - \frac{1}{x + 150}
$$

If you desire to put this over one denominator, you get

$$
\mu_{x} = -\frac{2x + 30}{x^{2} + 30x - 18000}
$$

7.8. As indicated at the bottom of Table 7.1, if $\mu_{x + t} = \tilde{\mu}_{x + t} + \tilde{\mu}_{x + t}$, then $_{t}p_{x} = _{t}\tilde{p}_{x t}\tilde{p}_{x}$. So we need to multiply 0.98 by the $_{t}p_{x}$ based on the increase in force.

The increase in force, which we'll call $\tilde{\mu}_x$, is a linear function with slope $-0.0004$ and equal to 0 at 50, so it can be written as (The constant 0.02 is selected as $50(0.0004)$ so that $\tilde{\mu}_{50} = 0$.)

$$
\tilde{\mu}_{x} = 0.02 - 0.0004x
$$

Then

$$
\int_{45}^{50} \tilde{\mu}_{x} \, dx = \int_{45}^{50} (0.02 - 0.0004x) \, dx = 0.02(5) - 0.0004\left(\frac{50^{2} - 45^{2}}{2}\right) = 0.005
$$

and $_{5}\tilde{p}_{45} = e^{-0.005}$. So $_{5}p_{45} = 0.98e^{-0.005} = \boxed{0.9751}$.

One way to do the above integral quickly is to note that since the function is linear, its average value is its median, or 0.001 (half way between 0.002 and 0), and multiplying this average by the length of the interval from 45 to 50, we get 0.005.

7.9. Using equation (7.7),

$$
\begin{aligned}
q_{x} &amp;= 1 - \exp \left(- \int_{x}^{x+1} \mu_{t} \, dt\right) \\
&amp;= 1 - \exp \left(- \int_{x}^{x+1} \frac{2t}{10,000 - t^{2}} \, dt\right) \\
&amp;= 1 - \frac{10,000 - (x + 1)^{2}}{10,000 - x^{2}} \\
&amp;= \frac{(x + 1)^{2} - x^{2}}{10,000 - x^{2}} \\
&amp;= \boxed{\frac{2x + 1}{10,000 - x^{2}}} \quad \text{(A)}
\end{aligned}
$$

7.10. As we discussed, halving $\mu$ means taking the square root of $p$.

$$
q_{x}^{*} = 1 - p_{x}^{*} = 1 - \sqrt{p_{x}} = \boxed{1 - \sqrt{1 - q_{x}}} \quad \text{(A)}
$$

7.11. This is the same situation as the previous exercise. $q_{80}^{*} = 1 - \sqrt{1 - 0.30} = \boxed{0.1633}$. (D)

7.12.

$$
\begin{aligned}
1 = \hat{p}_{x} &amp;= \exp \left(- \int_{0}^{1} (\mu_{t} - k) \, dt\right) \\
&amp;= p_{x} \exp \left(- \int_{0}^{1} (-k) \, dt\right) \\
&amp;= p_{x} e^{k}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 147 -->

EXERCISE SOLUTIONS FOR LESSON 7
125

So $e^k = 1 / p_x$, and $k = -\ln p_x$. (A)

Note: The only way $q_x$ can be 0 is if $p_x$ is 1, which means the integral of $\mu$ is 0 for an interval of length 1. Barring negative $\mu$, which would be an invalid force of mortality, this can only happen if $\mu$ is 0 almost everywhere (to use the language of measure theory). So this exercise represents an artificial situation.

7.13. All of these functions are nonnegative. We need $\int_0^\infty \mu_x\mathrm{d}x = \infty$.

I. $\int_0^\infty Bc^x\mathrm{d}x = \left.\frac{Bc^x}{\ln c}\right|_0^\infty = -\frac{B}{\ln c}\neq \infty$, since $0 < c < 1$. ☐
II. $\int_0^\infty B(x + 1)^{-0.5}\mathrm{d}x = 2B(x + 1)^{0.5}\Big|_0^\infty = \infty$. ☑
III. $\int_0^\infty k(x + 1)^n\mathrm{d}x = \left.\frac{k(x + 1)^{n + 1}}{n + 1}\right|_0^\infty = \infty$. ☑

(C)

7.14.

1. $\int_0^\infty \mu_x\mathrm{d}x = \int_0^\infty (1 + x)^{-3}\mathrm{d}x = -\frac{1}{2(1 + x)^2}\Big|_0^\infty = \frac{1}{2}$

The integral does not go to infinity. ☐

2. $\int_0^\infty 0.05(1.01)^x\mathrm{d}x = \frac{0.05(1.01^x)}{\ln 1.01}\to \infty$ ☑

This is a Gompertz law, which we'll learn more about in subsection 8.1.1, page 136.

3. $\int_0^\infty f(x)\mathrm{d}x = \int_0^\infty e^{-x / 2}\mathrm{d}x = 2$

A proper density function integrated from 0 to $\infty$ should integrate to 1. ☐

If 3 had an extra factor $1/2$, then it would be OK.

(B)

7.15. 1 and 2 are non-negative and integrate to infinity. 3, however, has a finite integral. (D)

7.16. Since $f_{x}(t) = {}_{t}p_{x}\mu_{x + t}$, we have

$$
{}_{15}p_{40}\mu_{55} = 0.0010
$$

$$
f_{50}(5) = {}_{5}p_{50}\mu_{55}
$$

However, $_{15}p_{40} = {}_{10}p_{40}$ $_{5}p_{50}$, so

$$
f_{50}(5) = \frac{_{15}p_{40}}{_{10}p_{40}}\mu_{55} = \frac{0.0010}{0.96} = \boxed{0.001042}
$$

You can also do this without using force of mortality, as follows:

$$
f_{50}(5) = -\left.\frac{\mathrm{d}}{\mathrm{d}t} S_{50}(t)\right|_{t=5} = -\left.\frac{\mathrm{d}}{\mathrm{d}t} \frac{S_{40}(t)}{S_{40}(10)}\right|_{t=15} = \frac{f_{40}(15)}{_{10}p_{40}} = \frac{0.0010}{0.96} = \boxed{0.001042}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 148 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.17. We need  $f_0(80) / S_0(80)$ . Let's integrate  $f_0$  to obtain  $S_0$ . Since 100 is the upper limit, the integral goes up to 100 rather than  $\infty$ .

$$
\begin{array}{l} S _ {0} (8 0) = \int_ {8 0} ^ {1 0 0} f _ {0} (t) \mathrm {d} t \\ = \int_ {8 0} ^ {1 0 0} \frac {3 0 (1 0 0 t ^ {4} - t ^ {5}) \mathrm {d} t}{1 0 0 ^ {6}} \\ = \frac {3 0}{1 0 0 ^ {6}} \left(\frac {1 0 0 (1 0 0 ^ {5} - 8 0 ^ {5})}{5} - \frac {1 0 0 ^ {6} - 8 0 ^ {6}}{6}\right) = 0. 3 4 4 6 4 0 \\ \end{array}
$$

$$
f _ {0} (8 0) = \frac {3 0 (8 0 ^ {4}) (2 0)}{1 0 0 ^ {6}} = 0. 0 2 4 5 7 6
$$

$$
\mu_ {8 0} = \frac {0 . 0 2 4 5 7 6}{0 . 3 4 4 6 4 0} = \boxed {0. 0 7 1 3 0 9}
$$

7.18.  ${}_{x}p_{0} = S_{0}(x) = 1 - F_{0}(x)$ , so I is true.  $\ln S_0(x) = -\ln (x + 1)$ , and then  $\mu_{x} = \frac{1}{x + 1}$ , so  $\mu_{49} = 0.02$ , making II true.  $P_{39} = \frac{S_0(49)}{S_0(39)} = \frac{40}{50} = 0.80$  making III true. (D)

7.19. We use equation (7.7).

$$
\begin{array}{l} 0. 5 0 = _ {0. 5} p _ {0} = \exp \left(- \int_ {0} ^ {0. 5} (A + e ^ {x}) d x\right) \\ \ln 2 = \int_ {0} ^ {0. 5} (A + e ^ {x}) d x \\ 0. 6 9 3 1 4 7 = 0. 5 A + (e ^ {0. 5} - 1) \\ 0. 6 9 3 1 4 7 = 0. 5 A + 0. 6 4 8 7 2 1 \\ A = \frac {0 . 6 9 3 1 4 7 - 0 . 6 4 8 7 2 1}{0 . 5} = \boxed {0. 0 8 8 8 5} \quad (\mathbf {D}) \\ \end{array}
$$

7.20. By equation (7.7),

$$
\begin{array}{l} 0. 5 0 = \exp \left(- 0. 4 F - \int_ {0} ^ {0. 4} e ^ {2 x} d x\right) \\ \ln 0. 5 0 = - 0. 4 F - \frac {e ^ {0 . 8} - 1}{2} = - 0. 4 F - 0. 6 1 2 7 7 \\ F = \frac {- 0 . 6 1 2 7 7 - \ln 0 . 5 0}{0 . 4} = \boxed {0. 2 0 0 9 4} \quad (\mathbf {E}) \\ \end{array}
$$

7.21. The probability that (1) dies before age 2 is

$$
q _ {1} = \frac {S _ {0} (1) - S _ {0} (2)}{S _ {0} (1)} = \frac {0 . 8 1 - 0 . 6 4}{0 . 8 1} = 0. 2 0 9 9
$$

The force of mortality at age 1 is

$$
\mu_ {1} = - \frac {\mathrm {d}}{\mathrm {d} x} \ln \left(\frac {(1 0 - x) ^ {2}}{1 0 0}\right) \Bigg | _ {1} = \left. \frac {2}{1 0 - x} \right| _ {1} = \frac {2}{9} = 0. 2 2 2 2
$$

So the difference is  $0.2222 - 0.2099 = \boxed{0.0123}$  (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 149 -->

EXERCISE SOLUTIONS FOR LESSON 7
127

7.22. $p_x' = (p_x)^2$ since doubling the force of mortality squares the survival rate.

$$
\begin{array}{l}
1 - q_x' = (1 - q_x)^2 \\
= 1 - 2q_x + q_x^2 \\
q_x' = 2q_x - (q_x)^2 \quad \text{(C)}
\end{array}
$$

7.23. Let primes be used for preferred insureds. Subtracting $c$ from the force of mortality multiplies the survival probability by $e^c$.

$$
\begin{array}{l}
1 - 0.75(0.05) = p_{30}' = p_{30}e^c = 0.95e^c \\
\frac{0.9625}{0.95} = e^c \\
c = \ln\left(\frac{0.9625}{0.95}\right) = \boxed{0.013072} \quad \text{(A)}
\end{array}
$$

7.24. Let primes be used for substandard insureds. Doubling the force of mortality squares the survival probability.

$$
\begin{array}{l}
p_{75}' = (1 - q_{75})^2 = 0.7744 \\
q_{75}' = 1 - 0.7744 = \boxed{0.2256} \quad \text{(B)}
\end{array}
$$

7.25. Using equation (7.3), we log $e^{-x^3/12}$ getting $-x^3/12$, negate the expression getting $x^3/12$, and differentiate getting $\boxed{x^2/4}$. (C)

7.26. Using equation (7.4),

$$
\mu_{x+t} = -\frac{\mathrm{d}(1 - t^2/100)/\mathrm{d}t}{1 - t^2/100} = \frac{2t}{100 - t^2}
$$

so $\mu_{x+5} = \frac{10}{75} = \boxed{0.13333}$.

7.27. Let $p_{35}'$ be the modified probability of survival. Then, by equation (7.7),

$$
p_{35}' = e^{-\int_0^1 \mu_{35+t}'\mathrm{d}t} = e^{-\int_0^1 \mu_{35+t}'\mathrm{d}t} e^{-\int_0^1 (\mu_{35+t}' - \mu_{35+t})\mathrm{d}t} = p_{35}e^{-\int_0^1 (\mu_{35+t}' - \mu_{35+t})\mathrm{d}t}
$$

So $p_x' = p_x$ times $e$ raised to the integral of negative the additional force of mortality from 0 to 1. The additional force of mortality is the difference between the two lines in the figure to the right. Its integral is the area of the shaded trapezoid, which has legs of lengths 0.5 and 1 and height $c$. This area is $0.5(0.5 + 1)c = 0.75c$. So $p_x' = 0.985e^{-0.75c}$. The answer is therefore (E).

![img-2.jpeg](_assets/Lesson 07 - Survival Distributions - Force of Mortality/p149-i0-img-2.jpeg)

7.28. The survival probability to time $x$ is

$$
\exp\left(-\int_0^x 0.1u\,\mathrm{d}u\right) = \exp(-0.05x^2)
$$

so $_{10}p_0 = e^{-0.05(10^2)} = e^{-5} = \boxed{0.006738}$.

7.29. The law of total probability says that $P(X) = \int P(X \mid y)f(y)\,\mathrm{d}y$, where

$$
\int_0^2 \frac{1}{2}(1 - e^{-\mu})\mathrm{d}\mu = \frac{1}{2}(2 + e^{-2} - 1) = \boxed{0.5677} \quad \text{(D)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 150 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.30. We'll use monthly subscripts. Then we need $5p_0$ and $20p_0$.

$$
\begin{array}{l}
5p_0 = \exp \left(- \int_0^5 \frac{1}{10 + x} \, dx\right) \\
= \exp (\ln 10 - \ln 15) = \frac{2}{3} \\
\end{array}
$$

$$
\begin{array}{l}
20p_0 = \exp \left(- \int_0^{20} \frac{1}{10 + x} \, dx\right) \\
= \exp (\ln 10 - \ln 30) = \frac{1}{3} \\
\end{array}
$$

$$
\frac{2}{3} - \frac{1}{3} = \frac{1}{3} = \boxed{0.3333} \quad \text{(E)}
$$

7.31. We need $5p_{30}$ and $6p_{30}$.

$$
\begin{array}{l}
5p_{30} = \exp \left(- \int_{30}^{35} 0.02x^{0.5} \, dx\right) \\
= \exp \left(- \frac{0.02}{1.5} (35^{1.5} - 30^{1.5})\right) \\
= \exp \left(- \left(\frac{0.02}{1.5}\right) (42.74603)\right) = 0.565555 \\
\end{array}
$$

$$
\begin{array}{l}
6p_{30} = \exp \left(- \left(\frac{0.02}{1.5}\right) (36^{1.5} - 30^{1.5})\right) \\
= \exp \left(- \left(\frac{0.02}{1.5}\right) (51.68323)\right) = 0.502023 \\
\end{array}
$$

$$
0.565555 - 0.502023 = \boxed{0.063533} \quad \text{(D)}
$$

7.32. Let $3p$ be the probability of surviving 3 years; since $\mu$ is constant, $3p$ does not vary with $x$. Then

$$
\begin{array}{l}
3p(1 - 3p) = 0.0030 \\
3p^2 - 3p + 0.0030 = 0 \\
3p = \frac{1 \pm \sqrt{1 - 0.012}}{2} = 0.996991, 0.003009 \\
\end{array}
$$

But $\mu = -\ln p = -\frac{\ln 3p}{3} = 0.001005, 1.935376$. Since only the first solution is not greater than 1, the answer is 1.005. (C)

7.33. Let $p_x'$ be $p_x$ for the other person. As discussed in the lesson, the adjustment to survival probabilities is

$$
p_x' = e^{0.05} \left(p_x\right)^{1.1} = e^{0.05} (0.85^{1.1}) = \boxed{0.8792}
$$

7.34. Doubling the force of mortality corresponds to squaring the survival rate. We need $5p_{42.5}q_{47}$.

$$
\begin{array}{l}
5p_{42} = 3p_{42.2}p_{45} \\
= \left(\frac{99,033.9}{99,229.8}\right) \left(\frac{98,874.5}{99,033.9}\right)^2 = 0.994816 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 151 -->

EXERCISE SOLUTIONS FOR LESSON 7
129

$$
\begin{array}{l}
S p _ {4 7} = 3 p _ {4 7} 2 p _ {5 0} \\
= \left(\frac {9 8 , 5 7 6 . 4}{9 8 , 8 7 4 . 5}\right) ^ {2} \left(\frac {9 8 , 3 2 6 . 2}{9 8 , 5 7 6 . 4}\right) = 0. 9 9 1 4 5 6 \\
\end{array}
$$

$$
S / 5 q _ {4 2} = 0. 9 9 4 8 1 6 (1 - 0. 9 9 1 4 5 6) = \boxed {0. 0 0 8 4 9 9}
$$

7.35. $\theta$ serves the same function as $\mu_{x}$. The probability of survival to time 0.5 for a given individual is $0.5p_{x} = e^{-0.5\theta}$. To obtain the probability of survival for a randomly chosen individual, by the Law of Total Probability, we must integrate this over the uniform distribution of the population, which has density 0.1 on the interval [1, 11].

$$
\begin{array}{l}
0. 1 \int_ {1} ^ {1 1} e ^ {- 0. 5 \theta} d \theta = - 0. 2 e ^ {- 0. 5 \theta} \Big | _ {1} ^ {1 1} \\
= 0. 2 \left(e ^ {- 0. 5} - e ^ {- 5. 5}\right) = \boxed {0. 1 2 0 5} \tag {E}
\end{array}
$$

7.36. Use equation (7.3).

$$
\ln S _ {0} (x) = \ln \left(1 - \left(\frac {e ^ {x}}{1 0 0}\right)\right)
$$

$$
\mu_ {x} = \frac {- \mathrm {d} \ln S _ {0} (x)}{\mathrm {d} x} = \left(\frac {e ^ {x}}{1 0 0}\right) \left(\frac {1}{1 - e ^ {x} / 1 0 0}\right) = \frac {e ^ {x}}{1 0 0 - e ^ {x}}
$$

$$
\mu_ {4} = \frac {e ^ {4}}{1 0 0 - e ^ {4}} = \boxed {1. 2 0 2 6} \tag {E}
$$

7.37. $R = 1 - p_{x}$, and $S = 1 - p_{x}e^{k}$, so

$$
1 - p _ {x} e ^ {k} = \frac {2}{3} (1 - p _ {x})
$$

$$
e ^ {k} = \frac {1 - \frac {2}{3} (1 - p _ {x})}{p _ {x}}
$$

$$
k = \ln \left(\frac {1 - \frac {2}{3} (1 - p _ {x})}{1 - q _ {x}}\right) \tag {E}
$$

7.38. By equation (7.7), $R = 1 - p_{x} = q_{x}$. Also,

$$
1 - S = e ^ {- \int_ {0} ^ {1} (\mu_ {x + t} + k) d t} = e ^ {- \int_ {0} ^ {1} \mu_ {x + t} d t} e ^ {- k} = (1 - R) e ^ {- k}
$$

Substituting $S = 0.75R$:

$$
1 - 0. 7 5 R = (1 - R) e ^ {- k}
$$

$$
e ^ {- k} = \frac {1 - 0 . 7 5 R}{1 - R}
$$

$$
k = \ln \frac {1 - R}{1 - 0 . 7 5 R} = \boxed {\ln \frac {1 - q _ {x}}{1 - 0 . 7 5 q _ {x}}} \tag {A}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 152 -->

7. SURVIVAL DISTRIBUTIONS: FORCE OF MORTALITY

7.39. Calculate the values of $S_0(x)$ that we need:

$$
\begin{array}{l}
S_0(36) = 0.64^{1/2} = 0.8 \\
S_0(51) = 0.49^{1/2} = 0.7 \\
S_0(64) = 0.36^{1/2} = 0.6 \\
\end{array}
$$

So

$$
_{15/13} q_{36} = \frac{0.7 - 0.6}{0.8} = \boxed{0.125} \quad \text{(A)}
$$

7.40. The population contains equal numbers at birth, but the numbers are not equal at age 60 due to different survivorship, so you can't simply average $q_{60}^{m}$ and $q_{60}^{f}$.

Survivorship from birth to age 60 is $e^{-6} = 0.002479$ for males, $e^{-4.8} = 0.008230$ for females, so these are the relative proportions in the population.

For males, $q_{60}^{m} = 1 - p_{60} = 1 - e^{-0.1} = 0.095163$ and for females $q_{60}^{f} = 1 - e^{-0.08} = 0.076884$. Weighting these rates with the proportions in the population,

$$
q_{60} = \frac{0.002479(0.095163) + 0.008230(0.076884)}{0.002479 + 0.008230} = \boxed{0.081115} \quad \text{(B)}
$$

As an alternative, you can calculate weighted survivorship at 60 and 61:

$$
\begin{array}{l}
S_0(60) = 0.5\left(e^{-0.10(60)} + e^{-0.08(60)}\right) = 0.5(0.010708) \\
S_0(61) = 0.5\left(e^{-0.10(61)} + e^{-0.08(61)}\right) = 0.5(0.009840) \\
\end{array}
$$

and then compute $q_{60} = 1 - 0.009840 / 0.010708 = \boxed{0.081115}$.

7.41.

$$
\begin{array}{l}
_{4/14} q_{50} = _{4p_{50}} _{14} q_{54} \\
= e^{-0.05(4)} \left(1 - e^{-0.05(6) - 0.04(8)}\right) \\
= e^{-0.2} - e^{-0.82} = \boxed{0.378299} \quad \text{(A)} \\
\end{array}
$$

7.42. Calculate the probability of survival to age 80 and the probability of survival to age 81. The difference, divided by the probability of survival to age 80, is the probability that someone surviving to age 80 does not survive to age 81, which is the definition of $q_{80}$.

$$
\begin{array}{l}
_{51} p_{30} = 0.5\left(e^{-51(0.08)} + e^{-51(0.16)}\right) = 0.0085967 \\
_{50} p_{30} = 0.5\left(e^{-50(0.08)} + e^{-50(0.16)}\right) = 0.0093256 \\
q_{80} = \frac{_{50} p_{30} - _{51} p_{30}}{_{50} p_{30}} = \frac{0.0093256 - 0.0085967}{0.0093256} = \boxed{0.078160} \quad \text{(A)} \\
\end{array}
$$

7.43. By equation (7.7),

$$
_{4p_{71}} = e^{-\int_{71}^{70} \mu_r \, dx} = e^{-0.107} = 0.898526
$$

Then

$$
_{5p_{70}} = _{3p_{70}} _{2p_{73}} = 0.95 \left(\frac{_{4p_{71}}}{_{2p_{71}}}\right) = \frac{0.95(0.898526)}{0.96} = \boxed{0.889166} \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 153 -->

QUIZ SOLUTIONS FOR LESSON 7
131

# Quiz Solutions

7-1. We need $_{30}p_{20} - _{40}p_{20}$. We must integrate $\mu_{x}$ from 20 to 50 and from 20 to 60.

$$
\begin{array}{l}
{}_{1}p_{20} = \exp \left(- \int_{20}^{20 + t} \mu_{s} \, ds\right) \\
= \exp \left(- \int_{20}^{20 + t} 0.001 \sqrt{s} \, ds\right) \\
= \exp \left(- \frac{0.001}{1.5} \left((20 + t)^{1.5} - 20^{1.5}\right)\right) \\
{}_{30}p_{20} = \exp \left(- \frac{0.001}{1.5} \left(50^{1.5} - 20^{1.5}\right)\right) \\
= e^{-0.176074} = 0.838556 \\
{}_{40}p_{20} = \exp \left(- \frac{0.001}{1.5} \left(60^{1.5} - 20^{1.5}\right)\right) \\
= e^{-0.250210} = 0.778637 \\
{}_{30|10|120} = 0.838556 - 0.778637 = \boxed{0.05992}
\end{array}
$$

![img-3.jpeg](_assets/Lesson 07 - Survival Distributions - Force of Mortality/p153-i0-img-3.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 154 -->

^{}[]
