<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 10 Survival Distributions: Percentiles and Recursions -->



<!-- page 203 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 10

## Survival Distributions: Percentiles and Recursions

**Reading:** Not directly discussed in *Actuarial Mathematics* for Life Contingent Risks

The material in this lesson is not discussed in *Actuarial Mathematics* for Life Contingent Risks. So you may skip this lesson. You will need to calculate percentiles of survival time when you work out questions regarding percentiles of insurances, annuities, or loss in later lessons. And while you may not need to use recursions to work out life expectancies, you will need recursions to work out expected values of insurances and annuities. So you may want to try something easier first.

## 10.1 Percentiles

A $100\pi$ percentile of complete survival time is the time $t$ such that there is a $100\pi\%$ probability that survival time is less than $t$. In other words, it is $t$ such that $tq_x = \pi$, or $t p_x = 1 - \pi$. Notice that high percentiles correspond to low probabilities of survival.

A special case is the median remaining lifetime at age $x$, which is $t$ such that $t p_x = t q_x = 0.50$.

If future survival time is uniformly distributed with limiting age $\omega$, median remaining lifetime at age $x$ is the midrange, half way from $x$ to $\omega$, or $(\omega - x)/2$. If survival has a constant force of mortality $\mu$, meaning that it follows an exponential distribution, we must find $t$ such that $e^{-\mu t} = 0.5$. Solving this, we have that $t = (\ln 2)/\mu$. It doesn't matter what $x$ is in this case since the exponential distribution is memoryless. Here's an example that's a little harder:

**EXAMPLE 10A** A person age 70 is subject to the following force of mortality:

$$
\mu_{70 + t} = \begin{cases} 0.1 &amp; t \leq 5 \\ 0.2 &amp; t > 5 \end{cases}
$$

Calculate median future lifetime for this person.

**SOLUTION:** We want $t p_x = 0.5$. For $t \leq 5$, $t p_x = e^{-0.1t}$. Plugging in $t = 5$, we get $e^{-0.5} = 0.606531$, which is greater than 0.5, so the median is greater than 5. For $t > 5$, $t p_x = e^{-0.5} e^{-0.2(t - 5)}$. We solve:

$$
\begin{aligned}
e^{-0.5} e^{-0.2(t - 5)} &amp;= 0.5 \\
-0.5 - 0.2t + 1 &amp;= \ln 0.5 \\
t &amp;= \frac{-\ln 0.5 + 0.5}{0.2} = \boxed{5.9657}
\end{aligned}
$$

---

**Quiz 10-1** Future lifetime is subject to force of mortality

$$
\mu_{x + t} = \frac{1}{t + 50}
$$

Determine the third quartile of future lifetime.

181



<!-- page 204 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

If you are using a life table, then the $100\pi$ percentile of future lifetime at age $x$ is the age $x + t$ at which $l_{x + t}$ is equal to $(1 - \pi)l_{x}$. For example, if $l_{x} = 1,000,000$, then the $20^{\text{th}}$ percentile is the $t$ such that $l_{x + t} = 800,000$. Usually there will be no $t$ satisfying this exactly, so you will only know the median is between two integral ages. To get an exact answer, it will be necessary to make some assumption about mortality between the two ages and then to interpolate between the ages. Interpolation is discussed in the next lesson.

The exact definition of percentile is

**DEFINITION 10.A** The $100p^{\text{th}}$ percentile of a random variable $X$ is the number $\pi$ such that $\operatorname{Pr}(X < \pi) \leq p$ and $\operatorname{Pr}(X \leq \pi) \geq p$.

This definition may result in non-unique percentiles.

This definition should be used for non-continuous random variables, such as curtate future lifetime, as illustrated by the next example.

**EXAMPLE 10B** Mortality follows the Standard Ultimate Life Table.

Calculate the $90^{\text{th}}$ percentile of curtate future lifetime for a person age 30.

**SOLUTION**: Remember that the survival function is the complement of the distribution function, so we need $S_{30}(x) = 0.1$. $l_{30} = 99,727.29$, so we need the age $x$ such that $l_x = 0.1l_{30} = 9,972.729$. We see that $l_{98} = 11,102.53$ is higher and $l_{99} = 8,469.73$ is lower; the probability of surviving 68 years is greater than $10\%$ and the probability of surviving 69 years is less than $10\%$. Thus median curtate future lifetime is **69** years; the probability of death in less than 69 years is less than $90\%$, and the probability of death in less than or equal to 69 years is greater than $90\%$.

? Quiz 10-2 Mortality follows the Standard Ultimate Life Table. Calculate median curtate future lifetime for a person age 50.

## 10.2 Recursive formulas for life expectancy

For both complete and curtate future lifetime, we have formulas expressing them as the sums or integrals of probabilities of survival. We can break the formula for the life expectancy of $(x)$ up into a component for temporary life expectancy for a period of $n$ years, plus a component involving the life expectancy of $(x + n)$ times the probability of surviving $n$ years. A special case is when $n = 1$.

For complete life expectancy, **the decomposition looks like this**:

$$
\hat{e}_x = \hat{e}_{x:m} + {}_np_x \hat{e}_{x+n} \tag{10.1}
$$

Think about the meaning of this equation. It says that the average number of years of future life equals the average number of years of future life over the next $n$ years, plus the probability of survival for $n$ years times the average number of years of future life past $n$ years. You can easily derive the equation algebraically, but understanding what it means will help you reproduce it.

For curtate life expectancy, **the decomposition looks like this**:

$$
\begin{aligned}
e_x &amp;= e_{x:m} + {}_np_x e_{x+n} \tag{10.2} \\
&amp;= e_{x:n-1} + {}_np_x (1 + e_{x+n}) \tag{10.3}
\end{aligned}
$$

and when $n = 1$

$$
e_x = p_x + {}_np_x e_{x+1} = p_x (1 + e_{x+1}) \tag{10.4}
$$

Equation (10.4) is the most commonly used equation of the four presented here, and does not require calculation of any temporary life expectancies. It allows recursive construction of a table of life expectancies at all ages. To construct such a table, start with the end of the table $\omega$, at which $e_{\omega} = 0$, and then calculate $e_{x-1}$ from $e_x$ repeatedly starting with $x = \omega$ and ending with $x = 1$.

The recursive formulas allow fast computation of life expectancy when you are given a piecewise constant force of mortality, as the next example shows.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 205 -->

10.2. RECURSIVE FORMULAS FOR LIFE EXPECTANCY

EXAMPLE 10C A person age 70 is subject to the following force of mortality:

$$
\mu_{70+t} = \begin{cases} 0.01 &amp; t \leq 5 \\ 0.02 &amp; t > 5 \end{cases}
$$

Calculate $\hat{e}_{70}$ for this person.

SOLUTION: This is the same as exercise 9.1, but we will now do it without integrals.

By the recursive formula,

$$
\hat{e}_{70} = \hat{e}_{70:51} + s p_{70} \hat{e}_{75}
$$

Now, $\hat{e}_{75}$ is the life expectancy of someone with constant force of mortality 0.02, or exponential mortality, and we know that the life expectancy for exponential mortality is the reciprocal of the force, or $\hat{e}_{75} = 1/0.02 = 50$. Also, $sp_{70} = e^{-0.01(5)} = e^{-0.05}$.

Now, consider a person age 70 subject to the constant force of mortality 0.01. We will use primes for this person's mortality functions. By the recursive formula,

$$
\hat{e}_{70}' = \hat{e}_{70:51}' + s p_{70}' \hat{e}_{75}'
$$

However, $\hat{e}_{70}' = \hat{e}_{75}' = 1/0.01 = 100$ and $sp_{70}' = e^{-0.05}$, so $\hat{e}_{70:51}' = 100(1 - e^{-0.05})$. And now the punch line: $\hat{e}_{70:51}' = \hat{e}_{70:51}$. Why? Because for the first five years, the forces of mortality for the person in our example and the person with constant force 0.01 are the same, and $\hat{e}_{70:51}$ is a function only of the force of mortality in the first five years. So we have

$$
\hat{e}_{70} = 100(1 - e^{-0.05}) + 50 e^{-0.05} = 4.8771 + 47.5615 = \boxed{52.4386}
$$

A common use of recursive computation on exam questions is calculating the effect on life expectancy of changing the mortality assumption for a year or for a period. You would start with the original $e_x$, then advance to the age $x + n$ that is beyond the change in mortality, then work back to $e_x$ using the revised mortality assumptions.

EXAMPLE 10D For $(x)$, standard curtate life expectancy is 72 years and standard $q_x = 0.01$. Because $(x)$ has better underwriting characteristics, $q_x = 0.005$ for $(x)$, but mortality for ages $x + 1$ and higher is standard.

Calculate curtate life expectancy for $(x)$.

SOLUTION: We calculate $e_{x+1}$ by rearranging equation (10.4):

$$
\begin{aligned}
e_{x+1} &amp;= \frac{e_x - p_x}{p_x} \\
&amp;= \frac{72 - 0.99}{0.99} = 71.72727
\end{aligned}
$$

Then for $(x)$, we have

$$
e_x = 0.995 + 0.995(71.72727) = \boxed{72.36364}
$$

The recursive formulas also work for temporary life expectancies on the left side of the equation. For example, equations (10.2) and (10.3) become

$$
\begin{aligned}
e_{x:m} &amp;= e_{x:m} + m p_x e_{x+m:n-m} \quad m < n \quad \text{(10.5)} \\
&amp;= e_{x:m-1} + m p_x (1 + e_{x+m:n-m}) \quad m < n \quad \text{(10.6)}
\end{aligned}
$$

and equation (10.4) becomes

$$
e_{x:m} = p_x + p_x e_{x+1:n-1} = p_x (1 + e_{x+1:n-1}) \quad \text{(10.7)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 206 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

![img-0.jpeg](_assets/Lesson 10 - Survival Distributions - Percentiles and Recursions/p206-i0-img-0.jpeg)

Quiz 10-3 You are given:

i)  $e_0 = 70$
ii)  $e_1 > e_0$

Determine the least upper bound for  $p_0$ .

The formulas in this lesson are summarized in Table 10.1.

Table 10.1: Formula summary for this lesson

|  Recursive formulas  |   |
| --- | --- |
|  ˆx =ˆx:m + npxˆx+n | (10.1)  |
|  ˆx:m =ˆx:m + mpxˆx+m:n=m, m < n |   |
|  ex = ex:m + npx ex+n | (10.2)  |
|  = ex:n-1 + npx(1 + ex+n) | (10.3)  |
|  ex = px + px ex+1 = px(1 + ex+1) | (10.4)  |
|  ex:m = ex:m + mpx ex+m:n=m, m < n | (10.5)  |
|  = ex:m-1 + mpx(1 + ex+m:n=m) m < n | (10.6)  |
|  ex:m = px + px ex+1:n-1 = px(1 + ex+1:n-1) | (10.7)  |

# Exercises

# Percentiles

10.1. Mortality follows Gompertz's law, with  $\mu_x = Bc^x$ . You are given that the 10th percentile of future lifetime at birth is 40 and the 70th percentile is 80.

Determine  $c$ .

10.2. Mortality follows

$$
S _ {0} (x) = \left(\frac {1 2 0 - x}{1 2 0}\right) ^ {1 / 2} \quad 0 \leq x \leq 1 2 0
$$

Calculate the median future lifetime for (30).

10.3. [4-F86:14] You are given  $S_0(x) = 1 / (1 + x)$ .

Determine the median future lifetime of  $(y)$ .

(A)  $y + 1$

(B)  $y$

(C) 1

(D)  $\frac{1}{y}$

(E)  $\frac{1}{1 + y}$

10.4. [150-S87:7; 150-S90:7 is virtually identical] Which of the following are true?

I.  $t + uq_{x}\geq_{u}q_{x + t}$  for  $t\geq 0$  and  $u\geq 0$
II.  $uq_{x + t}\geq t|uq_{x}$  for  $t\geq 0$  and  $u\geq 0$
III. If  $S_0(x)$  follows a uniform distribution, the median future lifetime of  $(x]$  equals the mean future lifetime of  $(x)$ .

(A) I and II only

(B) I and III only

(C) II and III only

(D) I, II and III

(E) The correct answer is not given by (A), (B), (C), or (D).

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 207 -->

EXERCISES FOR LESSON 10
185

10.5. [CAS4A-F93:20] (2 points) You are given a survival function $S_0(x) = 1 - 0.01x$ for $0 < x \leq 100$.

Determine the median future lifetime of a life age 10.

(A) Less than 42
(B) At least 42, but less than 44
(C) At least 44, but less than 46
(D) At least 46, but less than 48
(E) At least 48

10.6. [150-F96:1] You are given $\mu_{x} = \sqrt{\frac{1}{80 - x}}$, $0 \leq x < 80$.

Calculate the median future lifetime of (20).

(A) 5.25
(B) 6.08
(C) 8.52
(D) 26.08
(E) 30.00

10.7. [SOA3-F03:18] A population has $30\%$ who are smokers with a constant force of mortality 0.2 and $70\%$ who are non-smokers with a constant force of mortality 0.1.

Calculate the $75^{\text{th}}$ percentile of the distribution of the future lifetime of an individual selected at random from this population.

(A) 10.7
(B) 11.0
(C) 11.2
(D) 11.6
(E) 11.8

10.8. A life age 45 is subject to Gompertz's law with $B = 0.0003$, and $c = 1.065$.

Determine the $60^{\text{th}}$ percentile of future lifetime for this life.

(A) 24
(B) 28
(C) 32
(D) 36
(E) 40

## Recursive Formulas

10.9. You are given the following mortality rates:

|  x | q_{x}  |
| --- | --- |
|  65 | 0.010  |
|  66 | 0.015  |
|  67 | 0.020  |
|  68 | 0.030  |
|  69 | 0.035  |

You are also given that $e_{65} = 24$.

Calculate $e_{68}$.

10.10. [SOA3-F03:35] For $T$, the future lifetime random variable for (0):

i) $\omega > 70$
ii) $40p_0 = 0.6$
iii) $\mathbf{E}[T] = 62$
iv) $\mathbf{E}\left[\min (T,t)\right] = t - 0.005t^2, 0 < t < 60$

Calculate the complete expectation of life at 40.

(A) 30
(B) 35
(C) 40
(D) 45
(E) 50

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 208 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

10.11. [3-F00:4] Mortality for Audra, age 25, follows $l_{x} = 50(100 - x)$, $0 \leq x \leq 100$.

If she takes up hot air ballooning for the coming year, her assumed mortality will be adjusted so that for the coming year only, she will have a constant force of mortality of 0.1.

Calculate the decrease in the 11-year temporary complete life expectancy for Audra if she takes up hot air ballooning.

(A) 0.10

(B) 0.35

(C) 0.60

(D) 0.80

(E) 1.00

10.12. [3-F00:25] Given:

i) Superscripts $M$ and $N$ identify two forces of mortality and the curtate expectations of life calculated from them.

ii) $\mu_{25 + t}^{N} = \left\{ \begin{array}{ll}\mu_{25 + t}^{M} + 0.1(1 - t) &amp; 0\leq t\leq 1\\ \mu_{25 + t}^{M} &amp; t > 1 \end{array} \right.$

iii) $e_{25}^{M} = 10.0$

Calculate $e_{25}^{N}$.

(A) 9.2

(B) 9.3

(C) 9.4

(D) 9.5

(E) 9.6

10.13. You are given that $e_{35} = 49$ and $p_{35} = 0.995$.

If $\mu_{x}$ is doubled for $35\leq x\leq 36$, what is the revised value of $e_{35}$?

10.14. [CAS4-F82:33] Which of the following statements is true concerning the inequality $e_{x+1} > e_x$?

(A) The inequality cannot be true.

(B) The inequality is true if and only if

$$
e _ {x + 1} > \frac {p _ {x}}{q _ {x + 1}}
$$

(C) The inequality is true if and only if

$$
e _ {x + 1} > \frac {p _ {x}}{p _ {x + 1} q _ {x + 1}}
$$

(D) The inequality is true if and only if

$$
e _ {x + 1} > \frac {p _ {x} + 1}{q _ {x}}
$$

(E) The inequality is true if and only if

$$
e _ {x + 1} > \frac {p _ {x}}{q _ {x}}
$$

10.15. [CAS4A-F97:20] (1 point) For a life age 50, the curtate expectation of life $e_{50} = 20$. For that same life, you are also given that $p_{50} = 0.97$.

Determine $e_{51}$.

(A) Less than 18.75

(B) At least 18.75, but less than 19.00

(C) At least 19.00, but less than 19.25

(D) At least 19.25, but less than 19.50

(E) At least 19.50

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 209 -->

EXERCISES FOR LESSON 10
187

10.16. [CAS4-S86:26] (2 points) Consider a subgroup of lives that have been exposed to a certain disease. It is estimated that this subgroup will have a higher than normal rate of mortality for two years following exposure to this disease. The mortality rate is 10% higher than normal during the first year and 5% higher during the second year. After that the mortality rate returns to normal.

You are given:
i) $q_{x} = 0.07$
ii) $q_{x + 1} = 0.10$
iii) $q_{x + 2} = 0.11$
iv) $e_{x + 3} = 5$

Calculate the reduction in curtate life expectancy, in years, for a person age $(x)$ who has just been exposed to this disease.

(A) Less than 0.050
(B) At least 0.050, but less than 0.075
(C) At least 0.075, but less than 0.100
(D) At least 0.100, but less than 0.125
(E) At least 0.125

10.17. You are given
i) $\hat{e}_{40} = 35$
ii) $\hat{e}_{40:\overline{108}} = 9$
iii) $10p_{40} = 0.85$
iv) $1p_{50} = 1 - 0.01t$ for $0 \leq t \leq 1$.

Improvements in mortality at age 50 cause $1p_{50}$ to change to $1 - 0.009t$ for $0 \leq t \leq 1$.

Calculate the revised value of $\hat{e}_{40}$.

10.18. You are given:
i) $S_0(20) = 0.9$
ii) $S_0(60) = y$
iii) The survival distribution function is linear between ages 20 and 60.
iv) $\hat{e}_{20} = 60$
v) $\hat{e}_{60} = 25$

Determine $y$.

10.19. You are given:
i) $\hat{e}_{40} = 75$
ii) $\hat{e}_{60} = 70$
iii) The force of mortality $\mu_{x}$ for $x\in [40,60]$ is $1 / (k - x)$ for some $k$.

Determine $k$.

10.20. Mortality follows Gompertz's law with $B = 0.001$ and $c = 1.05$.

You are given that $e_{40} = 34.97$.

Determine $e_{41}$.

10.21. Mortality follows Gompertz's law. You are given $e_{80} = 5.665$, $e_{81} = 5.362$ and $e_{82} = 5.071$.

Determine $e_{83}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 210 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

10.22. You are given:

i)  $c_{35.7} = 45$
ii)  $0.7p_{35} = 0.99$
iii)  $0.3p_{34.7} = 0.995$

Calculate  $c_{34.7}$

# Solutions

10.1. Under Gompertz's law,

$$
\begin{array}{l} S _ {0} (x) = \exp \left(- \int_ {0} ^ {x} B c ^ {t} d t\right) \\ = \exp \left(\frac {- B (c ^ {x} - 1)}{\ln c}\right) \\ \end{array}
$$

We set  $S_0(40) = 0.9$  (the  $90^{\text{th}}$  percentile of the survival function is the  $10^{\text{th}}$  percentile of future lifetime at birth) and  $S_0(80) = 0.3$ .

$$
\begin{array}{l} \exp \left(\frac {- B (c ^ {4 0} - 1)}{\ln c}\right) = 0. 9 \\ \frac {B \left(c ^ {4 0} - 1\right)}{\ln c} = - \ln 0. 9 \tag {*} \\ \end{array}
$$

$$
\begin{array}{l} \exp \left(\frac {- B (c ^ {8 0} - 1)}{\ln c}\right) = 0. 3 \\ \frac {B \left(c ^ {8 0} - 1\right)}{\ln c} = - \ln 0. 3 \tag {**} \\ \end{array}
$$

Dividing  $(^{*})$  into  $(^{**})$  and using  $c^{80} - 1 = (c^{40} + 1)(c^{40} - 1)$

$$
\begin{array}{l} \frac {c ^ {8 0} - 1}{c ^ {4 0} - 1} = c ^ {4 0} + 1 = \frac {- \ln 0 . 3}{- \ln 0 . 9} = 1 1. 4 2 7 1 7 3 \\ c = \sqrt [ 4 ]{1 1. 4 2 7 1 7 3 - 1} = \boxed {1. 0 6 0 3 6 2} \\ \end{array}
$$

10.2. For this beta,  $_{tp30} = \sqrt{(90 - t) / 90}$ . Setting this equal to 0.5,

$$
\begin{array}{l} \left(\frac {9 0 - t}{9 0}\right) ^ {0. 5} = 0. 5 \\ \frac {9 0 - t}{9 0} = 0. 5 ^ {2} = 0. 2 5 \\ t = 9 0 - 2 2. 5 = \boxed {6 7. 5} \\ \end{array}
$$

10.3. The median future lifetime for  $(y)$  is the age  $z$  such that the probability of living to age  $z$ , given living to age  $y$ , is 0.5. Now,  $S_0(z) = \frac{1}{1 + z}$  and  $S_0(y) = \frac{1}{1 + y}$ , so we want

$$
\frac {1}{1 + z} = 0. 5 \left(\frac {1}{1 + y}\right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 211 -->

EXERCISE SOLUTIONS FOR LESSON 10
189

Let's solve for $z$.

$$
\frac{1}{1 + x} = \frac{1}{2(1 + z)} \\
z = 1 + 2y
$$

$z$ is the median age at death for $(y)$. Median future lifetime for $(y)$ is $z - y = (1 + 2y) - y = 1 + y$. (A)

This survival function is a Pareto. You can see why a Pareto distribution is not a plausible distribution for human life: the older $(y)$ is, the longer $(y)$'s median future lifetime!

10.4.

I. We can compare the complements, $t + u p_x$ and $u p_{x + t}$. The former is the latter times $t p_x$, and is therefore less than or equal to the latter. It follows the complements have the reverse relationship and I is true. ☑
II. $t|u q_x = t p_x u q_{x + t}$, and $t p_x \leq 1$, so II is true. ☑
III. Both mean and median are equal to the midrange, so III is true. ☑

(D)

10.5. Survival is uniform with $\omega = 100$, so the median is the midrange, $\frac{100 - 10}{2} = 45$ (C)
10.6. The conditional survival function is

$$
\begin{array}{l}
t p_{20} = \exp \left(- \int_{0}^{t} \sqrt{\frac{1}{80 - 20 - u}} \, \mathrm{d}u\right) \\
= \exp \left(2 \sqrt{60 - u}\right) \Big|_{0}^{t} \\
= \exp \left(2 \left(\sqrt{60 - t} - \sqrt{60}\right)\right)
\end{array}
$$

We set this equal to 0.5 to get the median.

$$
\begin{array}{l}
2 \left(\sqrt{60 - t} - \sqrt{60}\right) = \ln 0.5 \\
\sqrt{60 - t} = \sqrt{60} + \frac{\ln 0.5}{2} = 7.7460 - \frac{0.6931}{2} = 7.3994 \\
60 - t = 7.3994^2 = 54.751 \\
t = 60 - 54.751 = 5.249 \quad (\mathbf{A})
\end{array}
$$

10.7. The population has a mixture distribution; the probability of lifetime greater than $x$ is $0.3e^{-0.2x} + 0.7e^{-0.1x}$. We want to set this equal to 0.25, so that there will be a $25\%$ chance of living longer than $x$ and therefore a $75\%$ chance of living less. Let $y = e^{-0.1x}$. Then we have

$$
\begin{array}{l}
0.3y^2 + 0.7y - 0.25 = 0 \\
y = \frac{-0.7 + \sqrt{0.49 + 0.3}}{0.6} = 0.31470 \\
e^{-0.1x} = 0.31470 \\
x = -10 \ln 0.31470 = 11.5614 \quad (\mathbf{D})
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 212 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

10.8. Since the $60^{\text{th}}$ percentile is the $t$ for which $F(t) = 0.6$, we set $F_{45}(t) = 0.6$, or in other words $_{t}p_{45} = 0.4$.

$$
\begin{array}{l}
\exp \left(- 0.0003 (1.065^{45}) \left(\frac{1.065^{t} - 1}{\ln 1.065}\right)\right) = 0.4 \\
0.0003 (1.065^{45}) \left(\frac{1.065^{t} - 1}{\ln 1.065}\right) = - \ln 0.4 \\
1.065^{t} - 1 = \frac{(-\ln 0.4)(\ln 1.065)}{0.0003(1.065^{45})} = 11.30698 \\
t = \frac{\ln 12.30698}{\ln 1.065} = \boxed{39.86} \quad (\mathbf{E})
\end{array}
$$

10.9. We will do three recursions, one age at a time. Since $e_x = p_x(1 + e_{x+1})$, it follows that $e_{x+1} = (e_x / p_x) - 1$.

$$
\begin{array}{l}
e_{66} = 24 / 0.99 - 1 = 23.24242 \\
e_{67} = 23.24242 / 0.985 - 1 = 22.59637 \\
e_{68} = 22.59637 / 0.98 - 1 = \boxed{22.0575}
\end{array}
$$

10.10. The complete expectation of life is the complete expectation bounded by $t$ plus the probability of survival to $t$ times the complete expectation of life after $t$ years (formula (10.1)).

$$
\begin{array}{l}
\mathbf{E}[T] = \mathbf{E}\left[\min(T, 40)\right] + \hat{e}_{40}(40 p_0) \\
62 = (40 - 0.005(40^{2})) + \hat{e}_{40}(0.6) \\
= 32 + \hat{e}_{40}(0.6) \\
\hat{e}_{40} = \frac{62 - 32}{0.6} = \boxed{50} \quad (\mathbf{E})
\end{array}
$$

10.11. The original 11-year temporary complete life expectancy is computed using equation (9.12):

$$
\begin{array}{l}
\hat{e}_{25: \overline{111}} = {}_{11}p_{25}(11) + {}_{11}q_{25}(5.5) \\
= \frac{64(11)}{75} + \frac{11(5.5)}{75} = 10.193333
\end{array}
$$

The 10-year temporary complete life expectancy for (26) is

$$
\begin{array}{l}
\hat{e}_{26: \overline{101}} = {}_{10}p_{26}(10) + {}_{10}q_{26}(5) \\
= \frac{64(10)}{74} + \frac{10(5)}{74} = 9.324324
\end{array}
$$

We recursively develop the modified $\hat{e}_{25:\overline{111}}$ using equation (10.1). We'll use a prime to denote the modified functions.

$$
\begin{array}{l}
\hat{e}_{25: \overline{111}}' = \hat{e}_{25: \overline{11}}' + p_{25}' \hat{e}_{26: \overline{101}} \\
p_{25}' = e^{-0.1} \\
\hat{e}_{25: \overline{11}}' = \int_{0}^{1} e^{-0.1t} \, \mathrm{d}t = 10(1 - e^{-0.1}) \\
\hat{e}_{25: \overline{111}}' = 10(1 - e^{-0.1}) + e^{-0.1}(9.324324) \\
= 0.951626 + 8.436997 = 9.388623
\end{array}
$$

The difference in mortality is $10.193333 - 9.388623 = \boxed{0.8047}$ (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 213 -->

EXERCISE SOLUTIONS FOR LESSON 10
191

10.12. As discussed in Table 7.1 at the bottom, adding an expression to $\mu_x$ multiplies survival probabilities by the exponential of negative its integral, so

$$
\begin{array}{l}
p_{25}^N = p_{25}^M \exp \left(- \int_0^1 0.1(1 - t) \, dt\right) \\
= p_{25}^M \exp \left(-0.05(1 - t)^2 \Big|_0^1\right) \\
= e^{-0.05} p_{25}^M
\end{array}
$$

Since $_{1}p_{26}^{N} = _{1}p_{26}^{M}$ for all $t$, it follows that $e_{26}^{N} = e_{26}^{M}$. We use recursive formula (10.4).

$$
\begin{array}{l}
e_{25}^N = p_{25}^N (1 + e_{26}^N) \\
= e^{-0.05} p_{25}^M (1 + e_{26}^M) \\
= e^{-0.05} e_{25}^M \\
= 10 e^{-0.05} = \boxed{9.5123} \quad \text{(D)}
\end{array}
$$

10.13. As discussed at the bottom of Table 7.1, doubling $\mu$ squares $p_{35}$. Using primes for revised values, $p_{35}' = 0.995^2$. Then using the recursion of formula (10.4)

$$
1 + e_{36} = \frac{e_{35}}{p_{35}} = \frac{e_{35}}{0.995}
$$

and since $e_{36} = e_{36}'$

$$
e_{35}' = p_{35}' (1 + e_{36}) = 0.995^2 (1 + e_{36}) = \frac{0.995^2}{0.995} e_{35}
$$

so we conclude

$$
e_{35}' = 49(0.995) = \boxed{48.755}
$$

10.14. By equation (10.4)

$$
e_x = p_x + p_x e_{x+1}
$$

So we want

$$
\begin{array}{l}
e_{x+1} > p_x + p_x e_{x+1} = p_x + e_{x+1} - q_x e_{x+1} \\
0 > p_x - q_x e_{x+1} \\
e_{x+1} > \frac{p_x}{q_x} \quad \text{(E)}
\end{array}
$$

10.15. Using formula (10.4),

$$
\begin{array}{l}
e_{50} = p_{50} + p_{50} e_{51} \\
20 = 0.97 + 0.97 e_{51} \\
e_{51} = \frac{20}{0.97} - 1 = \boxed{19.6186} \quad \text{(E)}
\end{array}
$$

10.16. Note that mortality rate refers to $q_x$, not $\mu_x$. The latter, $\mu_x$, would be called force of mortality.

Using primes to indicate modified functions for the subgroup of lives exposed to the disease,

$$
e_x = \sum_{k=1}^{\infty} {}_k p_x = p_x + {}_2 p_x + {}_3 p_x (1 + e_{x+3}) = p_x + {}_2 p_x + 6 {}_3 p_x
$$

so the difference between the two life expectancies is

$$
p_x - p_x' + {}_2 p_x - {}_2 p_x' + 6 \left( {}_3 p_x - {}_3 p_x' \right)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 214 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

Let's calculate the needed survival probabilities.

$$
q _ {x} ^ {\prime} = 0. 0 7 (1. 1) = 0. 0 7 7
$$

$$
p _ {x} ^ {\prime} = 0. 9 2 3
$$

$$
q _ {x + 1} ^ {\prime} = 0. 1 0 (1. 0 5) = 0. 1 0 5
$$

$$
p _ {x} ^ {\prime} = 0. 8 9 5
$$

$$
p _ {x} = 0. 9 3
$$

$$
p _ {x} ^ {\prime} = 0. 9 2 3
$$

$$
p _ {x} - p _ {x} ^ {\prime} = 0. 0 0 7
$$

$$
2 p _ {x} = (0. 9 3) (0. 9) = 0. 8 3 7
$$

$$
2 p _ {x} ^ {\prime} = (0. 9 2 3) (0. 8 9 5) = 0. 8 2 6 0 8 5
$$

$$
2 p _ {x} - 2 p _ {x} ^ {\prime} = 0. 0 1 0 9 1 5
$$

$$
3 p _ {x} = (0. 8 3 7) (0. 8 9) = 0. 7 4 4 9 3
$$

$$
3 p _ {x} ^ {\prime} = (0. 8 2 6 0 8 5) (0. 8 9) = 0. 7 3 5 2 1 6
$$

$$
3 p _ {x} - 3 p _ {x} ^ {\prime} = 0. 0 0 9 7 1 4
$$

The answer is  $0.007 + 0.010915 + 6(0.009714) = \boxed{0.07620}$ . (C)

10.17. First we use the recursive formula to calculate  $\hat{e}_{50}$ .

$$
\hat {e} _ {4 0} = \hat {e} _ {4 0: \overline {{1 0 1}}} + _ {1 0} p _ {4 0} \hat {e} _ {5 0}
$$

$$
3 5 = 9 + 0. 8 5 \hat {e} _ {5 0}
$$

$$
\hat {e} _ {5 0} = \frac {2 6}{0 . 8 5} = 3 0. 5 8 8 2 3 5
$$

Then we use the recursive formula to calculate  $\hat{e}_{51}$ . By substituting  $t = 1$  into condition (iv), we see that  $p_{50} = 0.99$ . Since deaths are uniformly distributed over age 50, by either using the trapezoidal rule or the formula  $\hat{e}_{50:\overline{1}} = 0.5q_{50} + p_{50}$  (equation (9.12)), we get  $\hat{e}_{50:\overline{1}} = 0.5(1 + 0.99) = 0.995$ . Then

$$
\hat {e} _ {5 0} = \hat {e} _ {5 0: \overline {{1 1}}} + p _ {5 0} \hat {e} _ {5 1}
$$

$$
3 0. 5 8 8 2 3 5 = 0. 9 9 5 + 0. 9 9 \hat {e} _ {5 1}
$$

$$
\hat {e} _ {5 1} = 2 9. 8 9 2 1 5 7
$$

We use primes for the revised functions. Substituting  $t = 1$  into  $_tp_{50}' = 1 - 0.009t$ , we get  $p_{50}' = 0.991$ . Using the trapezoidal rule or equation (9.12),  $\hat{e}_{50:\overline{1}}' = 0.5(1 + 0.991) = 0.9955$ .

$$
\hat {e} _ {5 0} ^ {\prime} = 0. 9 9 5 5 + 0. 9 9 1 (2 9. 8 9 2 1 5 7) = 3 0. 6 1 8 6 2 7
$$

$$
\hat {e} _ {4 0} ^ {\prime} = 9 + 0. 8 5 (3 0. 6 1 8 6 2 7) = \boxed {3 5. 0 2 5 8 3 3}
$$

10.18. Split the universe into two groups, the ones that survive to age 60 and the ones who don't. The ones who survive to age 60 have an expected lifetime of 40 plus  $\hat{e}_{60}$ , or 65. The ones who don't survive to age 60 have an expected lifetime of 20, since survival is uniform between ages 20 and 60. Expected lifetime at 20 is the weighted average of the expected lifetime of these two groups:

$$
\hat {e} _ {2 0} = _ {4 0} p _ {2 0} (6 5) + (1 - _ {4 0} p _ {2 0}) (2 0)
$$

$$
6 0 = 2 0 + 4 5 _ {4 0} p _ {2 0}
$$

$$
{ } _ { 4 0 } p _ { 2 0 } = \frac { 4 0 } { 4 5 } = \frac { 8 } { 9 }
$$

But  $_{40}p_{20} = S_0(60) / S_0(20)$ , so it follows that  $S_0(60) = (8/9)S_0(20) = \boxed{0.8}$ .

10.19. Note that mortality has a uniform distribution between 40 and 60, since  $\mu_{x}$  has the form  $1 / (\omega - x)$  in that interval. (This is not saying that mortality is uniform globally; it may be non-uniform above 60. All we're saying is that  $tq_{40} = tq_{40}$  for  $t \leq 20$ .) To show this rigorously, for  $0 \leq t \leq 20$ :

$$
\begin{array}{l} { } _ { t } p _ { 4 0 } = \exp \left( - \int _ { 0 } ^ { t } \mu _ { 4 0 + s } \mathrm { d } s \right) \\ = \exp \left(- \int_ {0} ^ {t} \frac {\mathrm {d} s}{k - 4 0 - s}\right) \\ = \exp \left(\ln (k - 4 0 - t) - \ln (k - 4 0)\right) \\ = \frac {k - 4 0 - t}{k - 4 0} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 215 -->

EXERCISE SOLUTIONS FOR LESSON 10
193

$$
{}_t q_{40} = \frac{t}{k - 40}
$$

This is a linear function of $t$. Whenever we have uniform mortality, the double expectation theorem is very helpful for calculating expectation:

$$
\hat{e}_{40} = \Pr(T_{40} > 60) \, \mathbf{E}[T_{40} \mid T_{40} > 60] + \Pr(T_{40} \leq 60) \, \mathbf{E}[T_{40} \mid T_{40} \leq 60]
$$

$$
75 = {}_{20}p_{40}(20 + 70) + {}_{20}q_{40} \, \mathbf{E}[T_{40} \mid T_{40} \leq 60]
$$

Notice that $\mathbf{E}[T_{40} \mid T_{40} > 60]$ is 20 years (from age 40 to age 60) plus the expected future lifetime of a 60-year old, or $20 + \hat{e}_{60} = 20 + 70 = 90$. Since $T_{40}$ is uniform between 0 and 20, its average, given that it is in that range, is the midpoint, or 10. So the previous equation becomes

$$
75 = (1 - {}_{20}q_{40})(90) + {}_{20}q_{40}(10) = 90 - 80_{20}q_{40}
$$

$$
{}_{20}q_{40} = \frac{15}{80} = \frac{3}{16}
$$

$$
\frac{20}{k - 40} = \frac{3}{16}
$$

$$
3k - 120 = 320
$$

$$
k = \frac{440}{3} = \boxed{146\frac{2}{3}}
$$

10.20. Let's calculate $p_{40}$.

$$
p_{40} = \exp\left(-\frac{0.001(1.05^{40})(0.05)}{\ln 1.05}\right) = 0.992811
$$

Then from the recursive formula,

$$
e_{40} = p_{40}(1 + e_{41})
$$

$$
34.97 = 0.992811(1 + e_{41})
$$

$$
e_{41} = \frac{34.97}{0.992811} - 1 = \boxed{34.22}
$$

10.21. Back out $p_{80}$ and $p_{81}$ from the recursive formula.

$$
e_{80} = p_{80}(1 + e_{81})
$$

$$
p_{80} = \frac{5.665}{6.362} = 0.890443
$$

$$
p_{81} = \frac{5.362}{6.071} = 0.883215
$$

Now back out the $c$ parameter of Gompertz's law.

$$
\frac{Bc^{80}(c - 1)}{\ln c} = -\ln 0.890443
$$

$$
\frac{Bc^{81}(c - 1)}{\ln c} = -\ln 0.883215
$$

$$
c = \frac{\ln 0.883215}{\ln 0.890443} = 1.070240
$$

We need $Bc^{82}/(c - 1)$, but that is $c$ times $Bc^{81}/(c - 1)$

$$
Bc^{82} = (-\ln 0.883215)(1.070240) = 0.132909
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 216 -->

10. SURVIVAL DISTRIBUTIONS: PERCENTILES AND RECURSIONS

Now we can calculate  $p_{82}$ .

$$
p _ {8 2} = \exp (- 0. 1 3 2 9 0 9) = 0. 8 7 5 5 4
$$

$$
e _ {8 3} = \frac {e _ {8 2}}{p _ {8 2}} - 1 = \frac {5 . 0 7 1}{0 . 8 7 5 5 4} - 1 = \boxed {4. 7 9 1 8}
$$

10.22. By the recursive formula,

$$
e _ {3 4. 7} = p _ {3 4. 7} (1 + e _ {3 5. 7}) = (0. 9 9) (0. 9 9 5) (1 + 4 5) = \boxed {4 5. 3 1 2 3}
$$

## Quiz Solutions

10-1. The third quartile is the  $75^{\text{th}}$  percentile. The survival probability is

$$
\begin{array}{l} { } _ { t } p _ { x } = \exp \left( - \int _ { 0 } ^ { t } \frac { \mathrm { d } u } { u + 5 0 } \right) \\ = \exp \left(- \ln (t + 5 0) + \ln (5 0)\right) = \frac {5 0}{5 0 + t} \\ \end{array}
$$

This equals 0.25 at:

$$
\begin{array}{l} \frac {5 0}{5 0 + t} = 0. 2 5 \\ t = \boxed {1 5 0} \\ \end{array}
$$

10-2.  $l_{50} = 98,576.4$ , and  $0.5l_{50} = 49,288.2$ , which is between  $l_{88}$  and  $l_{89}$ . So median curtate future lifetime is [39]; the probability of dying in less than 39 years is less than 0.5, and the probability of dying in 39 years or less is greater than 0.5.

10-3. Since  $e_0 = p_0(1 + e_1)$ , we have  $e_1 = 70 / p_0 - 1 > 70$ , so

$$
\begin{array}{l} \frac {7 0}{p _ {0}} > 7 1 \\ p _ {0} <   \boxed {\frac {7 0}{7 1}} \\ \end{array}
$$

![img-1.jpeg](_assets/Lesson 10 - Survival Distributions - Percentiles and Recursions/p216-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
