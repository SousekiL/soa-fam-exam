<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 8 Survival Distributions: Mortality Laws -->



<!-- page 155 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 8

## Survival Distributions: Mortality Laws

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 2.2, 2.3, 3.5, 3.6

There are two approaches to defining $S_0(x)$, the survival function for the age at death. One is to build a life table defining the probability of survival to each integral age, and then to interpolate between integral ages. We shall learn how to interpolate in Lesson 11. The other approach is to define $S_0(x)$ as a continuous function with parameters. Using a parametric function has the advantage of capturing the distribution with only a small number of parameters, which makes the table more portable. The function may have nice properties which simplify computations. Such parametric functions are called *mortality laws*.

This lesson will discuss two types of mortality laws.

The first type of mortality law is a parametric distribution that reasonably fits human mortality or some other type of failure over a wide range of ages. However, it is hard to write a deep exam question using such a function, and they rarely appear on exams.

The second type of mortality law is a simple parametric distribution that is quite unrealistic for human mortality, but is easy to work with. Two of the mortality laws we discuss in this section are virtually the only ones that allow easy computation of insurances and annuities in closed form without numerical methods. They appear frequently on pre-2012 exams. However, they rarely appear on current exams.

## 8.1 Mortality laws that may be used for human mortality

To get some idea of what the survival curve looks like, we will look at graphs. These graphs are imitations of the graphs in Actuarial Mathematics for Life Contingent Risks. However, they are based on U.S. 2013 Life Tables, whereas that textbook uses three other tables. The U.S. 2013 Life Tables are cut off at age 100; there is very little data above that age.

Figure 8.1 shows the survival function for females at three starting ages: 0, 40, and 80. These functions are related; for example $S_{40}(t) = S_0(40 + t) / S_0(40)$. So each curve is a truncated, shifted, and scaled version of the previous one. $S_{x}(t)$ is the same as $t p_x$, and if $x$ is fixed, then $l_{x + t} = l_x t p_x$ is a constant multiple of $t p_x$, so the curves for $t p_x$ and $l_{x + t}$ look the same as the curves for $S_{x}(t)$.

Figure 8.2 shows the probability density function for females at three starting ages: 0, 40, 80. In this graph and the following ones, I used simple approximations for $\mu_x$. The three curves are related in the same way as the three $S_x(t)$ curves are related: truncate and scale to go from one curve to another. We see that the most likely age at death is approximately 85. If we had drawn a curve for $f_x(t)$, $x > 85$, it would be monotonically decreasing. Since $f_x(t) = {}_t p_x \mu_{x + t}$, curves for $t p_x \mu_{x + t}$ and $l_x \mu_x$ would look the same.

The most interesting graph is the one for force of mortality. Figure 8.3 graphs male and female forces of mortality. But a clearer way to see the pattern is to use a logarithmic scale, as in Figure 8.4. Characteristics of the $\ln \mu_x$ curve, based on this graph, are

1. Mortality is higher for males than for females at all ages, except at around age 10 male mortality is (strangely) below female mortality. The lines appear to merge as age increases, and some believe male mortality may be lower than female at very high ages.
2. Mortality is very high at birth but quickly drops until about age 10.
3. For the male table only, there is an "accident hump" in the 20's. For both sexes, there is a rapid increase in mortality in the late teens. Both of these are caused by high accident rates, for example from youth driving.
4. Most importantly, the graphs are virtually linear starting at about age 40.

The last characteristic leads us to our first mortality law.



<!-- page 156 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

![img-0.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p156-i0-img-0.jpeg)
Figure 8.1: Survival function for three ages

![img-1.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p156-i1-img-1.jpeg)
Figure 8.2: Probability density function for three ages

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 157 -->

8.1. MORTALITY LAWS THAT MAY BE USED FOR HUMAN MORTALITY

![img-2.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p157-i0-img-2.jpeg)
Figure 8.3: Force of mortality for males and females

![img-3.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p157-i1-img-3.jpeg)
Figure 8.4: Force of mortality for males and females with logarithmic scale

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 158 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

## 8.1.1 Gompertz's law

If we assume $\ln \mu_x$ is a straight line, we can solve for the parameters (by linear regression or some other means):

$$
\ln \mu_x = \alpha + \beta x
$$

Exponentiating, we get Gompertz's law:

$$
\mu_x = B c^x \tag{8.1}
$$

with appropriate parameters $B$ and $c > 1$.

As we saw from Figure 8.4, this law fits ages 40 and above fairly well. Gompertz's law is a good approximation to mortality for ages past the accident hump.

The survival function under this law is

$$
\begin{aligned}
t p_x &amp;= \exp \left(- \int_0^t B c^{x + u} \, \mathrm{d}u\right) \\
&amp;= \exp \left(- \frac{B c^x (c^t - 1)}{\ln c}\right) \tag{8.2}
\end{aligned}
$$

Since the law has two parameters, you can solve for all functions if you are given two values of mortality.

**EXAMPLE 8A** Mortality for a life age 20 follows Gompertz's law. You are given $\mu_{30} = 0.001$ and $\mu_{80} = 0.15$.

Determine $_{50}p_{20}$.

**SOLUTION**: Set up two equations for ages 30 and 80.

$$
\begin{aligned}
\ln B + 30 \ln c &amp;= \ln 0.001 \\
\ln B + 80 \ln c &amp;= \ln 0.15 \\
50 \ln c &amp;= \ln 150 \\
c &amp;= e^{(\ln 150)/50} = 1.105406 \\
\ln B &amp;= \ln 0.15 - 80 \left(\frac{\ln 150}{50}\right) = -9.914136 \\
B &amp;= 0.0000494704
\end{aligned}
$$

Using formula (8.2),

$$
_{50}p_{20} = \exp \left(- \frac{0.0000494704(1.105406^{20})(1.105406^{50} - 1)}{\ln 1.105406}\right) = \boxed{0.57937}
$$

## 8.1.2 Makeham's law

Makeham improved Gompertz's law by adding a third parameter $A$:

$$
\mu_x = A + B c^x \tag{8.3}
$$

$A$ represents the constant part of the force of mortality, mortality that is independent of age and is due to accidental causes. $Bc^x$, with $c > 1$, represents mortality resulting from deterioration and degeneration, which increases exponentially by age. Makeham's law provides a good fit for ages above 20.

As we know, adding $A$ to $\mu$ multiplies the survival function by $e^{-At}$, so building on equation (8.2),

$$
t p_x = \exp \left(- A t - \frac{B c^x (c^t - 1)}{\ln c}\right) \tag{8.4}
$$

This formula is one of the five on the formula sheet you get at the exam.

Since the law has three parameters, you can solve for all functions if you are given three values of mortality. However, numerical methods may be needed to solve for the parameters.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 159 -->

8.1. MORTALITY LAWS THAT MAY BE USED FOR HUMAN MORTALITY

EXAMPLE 8B Mortality follows Makeham's law. You are given $\mu_{10} = 0.0014$, $\mu_{20} = 0.0024$, and $\mu_{30} = 0.0042$.

Determine $50p_{20}$.

SOLUTION: Write out the three equations for the three $\mu$'s

$$
\begin{array}{l}
A + B c^{10} = 0.0014 \\
A + B c^{20} = 0.0024 \\
A + B c^{30} = 0.0042 \\
B c^{10} (c^{10} - 1) = 0.0010 \\
B c^{20} (c^{10} - 1) = 0.0018 \\
c^{10} = 1.8 \\
c = e^{(\ln 1.8)/10} = 1.060540 \\
B (1.8) (0.8) = 0.0010 \\
B = 0.000694444 \\
A + 0.000694444(1.8) = 0.0014 \\
A = 0.00015 \\
\end{array}
$$

Therefore, the probability of surviving 50 years is (In the following expression, we use $c^{10} = 1.8$, so $c^{20} = (c^{10})^2 = 1.8^2$ and $c^{30} = (c^{10})^3 = 1.8^3$.)

$$
50p_{20} = \exp \left(-0.00015(50) - \frac{0.000694444(1.8^2)(1.8^5 - 1)}{\ln 1.060540}\right) = \boxed{0.50031}
$$

Actuarial Mathematics for Life Contingent Risks mentions a generalization of Makeham's law: $\mathrm{GM}(r,s)$ (GM standing for Gompertz-Makeham) having the form

$$
\mu_{x} = h_{r}^{1}(x) + \exp \left\{h_{s}^{2}(x) \right\}
$$

where $h_r^1$ and $h_s^2$ are polynomials of degrees $r$ and $s$ respectively. Makeham's law is $\mathrm{GM}(0,1)$ and Gompertz's law adds the further constraint that $h_0^1 = 0$. Survival probabilities usually cannot be computed in closed form for these $\mu_x$'s, so I doubt they will appear on an exam.

## 8.1.3 Weibull distribution

Rarely an exam question will use the Weibull distribution, although it won't be called that. The exam question would just say $\mu_x = kx^n$ using some specific $k$ and $n$.

For the Weibull distribution, the cumulative distribution function is

$$
F(x) = 1 - e^{-(x / \theta)^\tau}
$$

If you log, negate, and differentiate the survival function, you will obtain $\mu_x = \frac{\tau}{\theta} \left( \frac{x}{\theta} \right)^{\tau - 1}$.

The above parametrization is the one you'll use on Exam STAM. The more traditional parametrization of the Weibull is $\mu_x = kx^n$, where $n > -1$ and need not be an integer. You can then derive probability functions in the usual manner.

The Weibull distribution is flexible in that $n$ (or $\tau$) can be set to allow mortality or failure rate to have a reasonable pattern. If $n = 0$ ($\tau = 1$), the Weibull reduces to an exponential distribution, which is not a reasonable mortality assumption. But if $n > 0$ (or $\tau > 1$), the force of mortality increases with age, so it becomes more reasonable. Rather than using it for human mortality, it is more commonly used for other types of failure, like machine breakdown.

After studying the constant force of mortality law in the next section, a confusion to avoid is that $\mu_x = kx$ is the force of mortality for a Weibull, not an exponential, distribution. The reason this may be confusing is that when going from force of mortality to survival rate, you integrate the force of mortality, and for an exponential, the integral of the force of mortality has the form $kx$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 160 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

EXAMPLE 8C You are given the force of failure for a battery is $0.1x$, with $x$ measured in hours of use.

Calculate the probability that the battery will last 10 hours.

SOLUTION: The survival probability to time $x$ is

$$
\exp \left(- \int_ {0} ^ {x} 0. 1 u d u\right) = \exp (- 0. 0 5 x ^ {2})
$$

so $10p_0 = e^{-0.05(10^2)} = e^{-5} = 0.006738$.

## 8.2 Mortality laws for easy computation

### 8.2.1 Exponential distribution, or constant force of mortality

If the force of mortality is the constant $\mu$, the distribution of survival time is exponential. Survival probabilities are then independent of age; $p_x$ does not depend on $x$. The constant force of mortality $\mu$ is the reciprocal of mean survival time; in other words, a life with constant force of mortality $\mu$ has expected future lifetime $\frac{1}{\mu}$, regardless of the life's current age.

Here are the probability functions for $T_{x}$ if $T_{x}$ has constant force of mortality $\mu$. Notice that none of these functions vary with $x$.

$$
F _ {x} (t) = 1 - e ^ {- \mu t}
$$

$$
S _ {x} (t) = e ^ {- \mu t}
$$

$$
f _ {x} (t) = \mu e ^ {- \mu t}
$$

$$
\mu_ {x} = \mu \tag {8.5}
$$

$$
p _ {x} = e ^ {- \mu t} \tag {8.6}
$$

### 8.2.2 Uniform distribution

The former syllabus for LTAM went out of its way to tell you to skip the part of the textbook discussing deMoivre's law, which is what this subsection discusses. (The current syllabus doesn't exclude that part of the textbook.) And they haven't asked questions about it for over a decade. So you may skip this section.

The uniform distribution on $[0, \theta]$ has a mean of $\theta / 2$, which is its median and midrange. Its variance is $\theta^2 / 12$. It is traditional to use the letter $\omega$ to indicate the upper limit of a mortality table. For a uniform model, age at death $T_0$ is uniformly distributed on $(0, \omega]$.

While the uniform distribution has memory—after all, you can't live beyond $\omega$, so the older one is, the less time until certain death—it has the following property that simplifies calculation: if age at death is uniform on $(0, \omega]$, then survival time for $(x)$ is uniform on $(0, \omega - x]$.

Here are the probability functions for $T_{x}$ if $T_{0}$ is uniform on $(0, \omega]$: After working out several problems, you should recognize the uniform distribution on sight.

$$
F _ {x} (t) = \frac {t}{\omega - x}
$$

$$
S _ {x} (t) = \frac {\omega - x - t}{\omega - x}
$$

$$
f _ {x} (t) = \frac {1}{\omega - x}
$$

$$
\mu_ {x} = \frac {1}{\omega - x} \tag {8.7}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 161 -->

8.2. MORTALITY LAWS FOR EASY COMPUTATION

$$
{}_t p_x = \frac{\omega - x - t}{\omega - x} \tag{8.8}
$$

$$
{}_t q_x = \frac{t}{\omega - x} \tag{8.9}
$$

$$
{}_{t|u} q_x = \frac{u}{\omega - x} \tag{8.10}
$$

EXAMPLE 8D The force of mortality for (30) is

$$
\mu_x = \frac{1}{100 - x} \quad x > 30
$$

Calculate the probability of (30) dying in his 70's.

SOLUTION: We recognize this mortality law as uniform on $(0, 100]$. For (30), remaining lifetime is uniform on $(0, 70]$. We need $40p_{30} - 50p_{30}$.

$$
\begin{array}{l}
40p_{30} = \frac{70 - 40}{70} = \frac{3}{7} \\
50p_{30} = \frac{70 - 50}{70} = \frac{2}{7} \\
\end{array}
$$

So the answer is $\frac{3}{7} - \frac{2}{7} = 1$

Alternatively, reason it out: mortality is uniform, and the interval [70, 80] is one-seventh the size of the interval of all possible ages at death [30, 100], so the probability of $X$ being in that interval is $1/7$.

When you work with a force of mortality like

$$
\mu_x = \frac{1}{100 - x} + \frac{1}{50 - x}
$$

the principle we learned in the last lesson, that the survival probability is the product of the survival probabilities corresponding to each summand in the force, is useful.

The hypothesis that mortality follows a uniform distribution is sometimes called "de Moivre's law".

## 8.2.3 Beta distribution

You may skip this section.

A generalized version of the uniform distribution has two parameters $\alpha > 0$ and $\omega$ and force of mortality:

$$
\mu_x = \frac{\alpha}{\omega - x} \quad 0 \leq x < \omega \tag{8.11}
$$

where $\alpha$ is a positive real number. (For a uniform distribution, $\alpha = 1$.) The force of mortality is $\alpha$ times the force of mortality for a uniform distribution, so survival is uniform survival raised to the $\alpha$ power:

$$
{}_t p_x = \left(\frac{\omega - x - t}{\omega - x}\right)^\alpha \tag{8.12}
$$

This distribution is a special case of a beta distribution. It has the nice property that if survival time for (0) has a beta distribution, then future lifetime for $(x)$ also has a beta distribution with the same $\alpha$ parameter and $\omega - x$ instead of $\omega$ as the second parameter. However, for a beta distribution, the density function is not a constant, making computations of insurance and annuity functions from basic principles impossible to do in closed form.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 162 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

If $T_0$ follows a beta distribution with parameters $\omega$ and $\alpha$, then $T_x$ has the following characteristics for $t < \omega - x$:

$$
S_x(t) = \left(\frac{\omega - x - t}{\omega - x}\right)^\alpha
$$

$$
f_x(t) = \frac{\alpha (\omega - x - t)^{\alpha - 1}}{(\omega - x)^\alpha}
$$

$$
\mu_x = \frac{\alpha}{\omega - x}
$$

$$
{}_t p_x = \left(\frac{\omega - x - t}{\omega - x}\right)^\alpha
$$

EXAMPLE 8E You are given that the force of mortality is

$$
\mu_x = \frac{0.5}{100 - x}
$$

Calculate the probability that (36) survives to age 75.

SOLUTION: We recognize this as a beta with $\alpha = 0.5$ and $\omega = 100$, so the answer is

$$
{}_{39}p_{36} = \left(\frac{\omega - x - t}{\omega - x}\right)^\alpha = \sqrt{\frac{100 - 36 - 39}{100 - 36}} = \sqrt{\frac{25}{64}} = \boxed{0.625}
$$

![img-4.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p162-i0-img-4.jpeg)

Quiz 8-1 You are given that the force of mortality for (45) is

$$
\mu_{45 + t} = \frac{1}{270 - 3t} \quad t < 90
$$

Calculate the probability that (45) dies within the next ten years.

## 8.3 British mortality tables

The textbook, in Section 3.5 (which is on the syllabus), compares the ELTM 17 (English Life Table 15) with the CMI A14 (UK Continuous Mortality Investigation). While I doubt the exam will test you on these trivia, here they are in case you need them.

CMI mortality rates are much lower. Here are three reasons (but the first reason is a reason for why they should be higher.)

1. CMI is based on earlier data. (2010–2012 for ELTM 17 vs. 1999–2002 for CMI). Since mortality decreases with time, this is a reason that CMI mortality rates should be higher!
2. CMI is based on term insurance policyholders; ELTM 17 is based on the general population. People who buy term insurance are wealthier and healthier.
3. CMI is based on term policyholders who purchased a policy. People who purchase a policy are underwritten and selected. In the early years selection lowers the mortality rates. (See Lesson 12 for a discussion of select mortality.)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 163 -->

EXERCISES FOR LESSON 8
141

Table 8.1: Summary of mortality laws

|  Gompertz's law | μx = Bc^x, c > 1 | (8.1)  |
| --- | --- | --- |
|   | tpx = exp(-Bcx(c^t - 1)/ln c) | (8.2)  |
|  Makeham's law | μx = A + Bc^x, c > 1 | (8.3)  |
|   | tpx = exp(-At - Bc^x(c^t - 1)/ln c) | (8.4)  |
|  Weibull Distribution | μx = kx^n
S_0(x) = e^{-kx^{n+1}/(n+1)} |   |
|  Constant force of mortality | μx = μ | (8.5)  |
|   | tpx = e^{-\mu t} | (8.6)  |
|  Uniform distribution | μx = 1/ω - x
0 ≤ x < ω | (8.7)  |
|   | tpx = (ω - x - t)/ω - x
0 ≤ t ≤ ω - x | (8.8)  |
|   | tqx = t/ω - x
0 ≤ t ≤ ω - x | (8.9)  |
|   | t|wqx = u/ω - x
0 ≤ t + u ≤ ω - x | (8.10)  |
|  Beta distribution | μx = α/ω - x
0 ≤ x < ω | (8.11)  |
|   | tpx = (ω - x - t)/ω - x
0 ≤ t ≤ ω - x | (8.12)  |

# Exercises

Gompertz's law and Makeham's law

8.1. Mortality follows Gompertz's law with $B = 0.001$ and $c = 1.05$.

Determine $x$ such that $l_{x}\mu_{x}$ is maximized.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 164 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

8.2. [CAS4-S85:17] (1 point) Mortality follows Makeham's law, $\mu_{x} = A + Bc^{x}$.

Which of the following represents $\int_{1}^{\infty}t p_{x}\mu_{x + t}\mathrm{d}t$?

(A) $p_{x}$

(B) $q_{x}$

(C) 1

(D) 0

(E) $\mu_{x}$

8.3. [150-82-94:24] You are given:

i) $\mu_x^G$ denotes the force of mortality under Gompertz's law at age $x$ where $B = 0.05$ and $c = 10^{0.04}$.

ii) $\mu_{x}^{\mathrm{W}} = 0.1x^{n}$

iii) $\mu_{50}^{G} = \mu_{50}^{W}$

Calculate $n$.

(A) 0.5

(B) 1.0

(C) 1.5

(D) 2.0

(E) 2.5

8.4. Mortality follows Gompertz's law. You are given that $5p_{60} = 0.95$ and $10p_{60} = 0.87$.

Determine $30p_{60}$.

8.5. Mortality follows Gompertz's law. You are given that $q_{50} = 0.008$ and $q_{51} = 0.009$.

Determine $\mu_{50}$.

8.6. For Kira, mortality follows Gompertz's law with $B = 0.00025$ and $c = 1.03$.

The force of mortality for Kevin is twice the force of mortality for Kira.

For all $x$, $\mu_{x}$ for Kevin can be expressed as $\mu_{x + k}$ for Kira.

Determine $k$.

8.7. Mortality follows Makeham's law. You are given that $q_{55} = 0.01$, $q_{65} = 0.02$, and $q_{75} = 0.05$.

Determine $\mu_{65}$.

## Constant force

8.8. [CAS4-F82:16] In a certain population, the force of mortality is constant.

If the probability that a life age 60 will survive to age 80 is 0.10, what is the force of mortality?

(A) Less than 0.10
(B) At least 0.10, but less than 0.12
(C) At least 0.12, but less than 0.14
(D) At least 0.14, but less than 0.16
(E) At least 0.16

8.9. The probability of survival to age 80 for a newborn is 0.2. Below age 80, the force of mortality is constant.

Calculate the force of mortality below age 80.

## Uniform distribution

8.10. [CAS4-S86:16] (1 point) Age at death is uniformly distributed on $(0, 105)$

Calculate $10|20q_{25}$.

(A) $1 / 8$

(B) $1 / 6$

(C) $1 / 5$

(D) $1 / 4$

(E) $3 / 8$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 165 -->

EXERCISES FOR LESSON 8
143

8.11. The force of mortality is $\mu_{x} = 1 / (120 - x)$, $x < 120$.

Calculate 4/5q30.

8.12. Age at death is uniformly distributed on $(0, \omega]$. You are given that $q_{10} = 1/45$.

Determine $\mu_{10}$.

8.13. [CAS4A-F96:5] (2 points) A population of 20,000 lives has two subpopulations. The first subpopulation has 10,000 lives, all age 30. Age at death is uniformly distributed on (30, 100]. The other subpopulation has 10,000 lives, all age 40, with age at death uniformly distributed on (40, 90].

Determine the expected number of people from this population of 20,000 who will die between the ages 50 and 60.

(A) Less than 3,300
(B) At least 3,300, but less than 3,500
(C) At least 3,500, but less than 3,700
(D) At least 3,700, but less than 3,900
(E) At least 3,900

8.14. Yolanda is subject to force of mortality $\mu_{x}$, where

$$
\mu_{x} = \frac{1}{100 - x} \quad x < 100
$$

Zinny is subject to a force of mortality $\mu_x'$, where $\mu_x' = \mu_x + A$.

Zinny's mortality rate at age 15, $q_{15}'$, is twice Yolanda's.

Determine $A$.

8.15. The force of mortality is

$$
\mu_{x} = \frac{1}{120 - x} + \frac{1}{160 - x} \quad 0 < x < 120
$$

Calculate the probability that (60) will die within the next 10 years.

## Beta

8.16. [CAS4A-S99:14] (1 point) If $\mu_{x} = 1 / (2(100 - x))$, calculate 40p25.

(A) Less than 0.64
(B) At least 0.64, but less than 0.66
(C) At least 0.66, but less than 0.68
(D) At least 0.68, but less than 0.70
(E) At least 0.70

8.17. The force of mortality is

$$
\mu_{x} = \frac{1}{3(120 - x)} \quad 0 \leq x \leq 120
$$

Calculate 4/5q30.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 166 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

8.18. [CAS3-F03:4] Given:

$$
\mu_ {x} = \frac {2}{1 0 0 - x}, \quad \text {for} 0 \leq x <   1 0 0
$$

Calculate  $10 / q_{65}$

(A)  $1 / 25$

(B)  $1 / 35$

(C)  $1 / 45$

(D)  $1 / 55$

(E)  $1 / 65$

8.19. For (60), the probability of survival is  $p_{60} = \left( (60 - t) / 60 \right)^{0.4}$ .

Calculate  $\mu_{80}$

# Other mortality laws

8.20. [CAS4A-S98:14] (1 point) Calculate the probability that a 40-year-old will survive to age 42 if the force of mortality is  $\mu_{x} = kx^{n}$  with  $k = 1 / 100$  and  $n = 1$ .

(A) Less than 0.20
(B) At least 0.20, but less than 0.30
(C) At least 0.30, but less than 0.40
(D) At least 0.40, but less than 0.50
(E) At least 0.50

8.21. [3-S01:14] The following graph is related to current human mortality:

![img-5.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p166-i0-img-5.jpeg)

Which of the following functions of age does the graph most likely show?

(A)  $\mu_{x}$

(B)  $l_{x}\mu_{x}$

(C)  $l_{x}p_{x}$

(D)  $l_{x}$

(E)  $l_{x}^{2}$

Additional old SOA Exam LTAM questions: S19:3

Multiple choice sample questions: 2.3, 2.9

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 167 -->

EXERCISE SOLUTIONS FOR LESSON 8
145

# Solutions

8.1.  $l_{x}\mu_{x}$  is proportional to the density function, so we will calculate the density function.

$$
\begin{array}{l} S _ {0} (x) = \exp \left(- \int_ {0} ^ {x} 0. 0 0 1 (1. 0 5) ^ {t} d t\right) \\ = \exp \left(\frac {- 0 . 0 0 1 (1 . 0 5 ^ {x} - 1)}{\ln 1 . 0 5}\right) \\ \end{array}
$$

$$
f (x) = \exp \left(\frac {- 0 . 0 0 1 (1 . 0 5 ^ {x} - 1)}{\ln 1 . 0 5}\right) (0. 0 0 1 (1. 0 5) ^ {x})
$$

For maximization purposes, we can ignore the constant 0.001. We can bring the second factor,  $1.05^x$ , into the exponent as  $\exp(x \ln 1.05)$  to get

$$
\exp \left(\frac {- 0 . 0 0 1 (1 . 0 5 ^ {x} - 1)}{\ln 1 . 0 5} + x \ln 1. 0 5\right)
$$

and we just have to maximize the exponent. We differentiate the exponent to get

$$
\begin{array}{l} - 0. 0 0 1 (1. 0 5 ^ {x}) + \ln 1. 0 5 = 0 \\ 1. 0 5 ^ {x} = 1 0 0 0 \ln 1. 0 5 \\ x \ln 1. 0 5 = \ln 1 0 0 0 + \ln \ln 1. 0 5 \\ x = \frac {\ln 1 0 0 0 + \ln \ln 1 . 0 5}{\ln 1 . 0 5} = \boxed {7 9. 6 7 8 5} \\ \end{array}
$$

8.2. A silly question, since it has nothing to do with Makeham's law. By equation (7.9), the integral is the probability of death for  $(x)$  between time 1 and  $\infty$ , which is the same as the probability of survival until time 1. So the answer is (A).

8.3. Equate the Gompertz force of mortality at 50 with the other one.

$$
\begin{array}{l} (0. 0 5) \left(1 0 ^ {0. 0 4}\right) ^ {5 0} = \mu_ {5 0} ^ {G} = \mu_ {5 0} ^ {W} = (0. 1) (5 0 ^ {n}) \\ (0. 0 5) (1 0 0) = (0. 1) (5 0 ^ {n}) \\ 5 0 = 5 0 ^ {n} \\ n = \boxed {1} \quad (\mathbf {B}) \\ \end{array}
$$

8.4. Using a logged version of equation (8.2) in conjunction with the two probabilities we are given,

$$
\begin{array}{l} \frac {B c ^ {6 0} \left(c ^ {5} - 1\right)}{\ln c} = - \ln 0. 9 5 \\ \frac {B c ^ {6 0} \left(c ^ {1 0} - 1\right)}{\ln c} = - \ln 0. 8 7 \\ \end{array}
$$

Dividing the first into the second,

$$
\begin{array}{l} c ^ {5} + 1 = \frac {\ln 0 . 8 7}{\ln 0 . 9 5} = 2. 7 1 5 0 1 5 \\ c = \sqrt [ 6 ]{1 . 7 1 5 0 1 5} = 1. 1 1 3 9 2 \\ c ^ {3 0} - 1 = 2 4. 4 4 5 3 \\ \frac {B c ^ {6 0} \left(c ^ {3 0} - 1\right)}{\ln c} = \left(\frac {B c ^ {6 0} \left(c ^ {5} - 1\right)}{\ln c}\right) \left(\frac {c ^ {3 0} - 1}{c ^ {5} - 1}\right) \\ = - \ln_ {5} p _ {6 0} \left(\frac {c ^ {3 0} - 1}{c ^ {5} - 1}\right) \\ = (- \ln 0. 9 5) \left(\frac {c ^ {3 0} - 1}{c ^ {5} - 1}\right) = 1. 7 5 3 6 4 1 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 168 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

$$
_{30}p_{60} = e^{-1.753641} = \boxed{0.1731}
$$

8.5. From the logged version of equation (8.2),

$$
\frac{Bc^{50}(c - 1)}{\ln c} = -\ln 0.992
$$

$$
\frac{Bc^{51}(c - 1)}{\ln c} = -\ln 0.991
$$

Dividing the first into the second,

$$
c = \frac{\ln 0.991}{\ln 0.992} = 1.125567
$$

$$
\mu_{50} = Bc^{50} = \frac{(-\ln 0.992)(\ln 1.125567)}{0.125567} = \boxed{0.007566}
$$

8.6. The force of mortality for Kevin is $2Bc^x$. We want to express this as $Bc^{x + k}$

$$
2Bc^x = Bc^{x + k} = Bc^x c^k
$$

$$
c^k = 2
$$

$$
1.03^k = 2
$$

$$
k = \frac{\ln 2}{\ln 1.03} = \boxed{23.45}
$$

8.7. Using the logged version of equation (8.4),

$$
A + \frac{Bc^{55}(c - 1)}{\ln c} = -\ln 0.99
$$

$$
A + \frac{Bc^{65}(c - 1)}{\ln c} = -\ln 0.98
$$

$$
A + \frac{Bc^{75}(c - 1)}{\ln c} = -\ln 0.95
$$

Subtracting the first from the second and the second from the third,

$$
\frac{Bc^{55}(c^{10} - 1)(c - 1)}{\ln c} = \ln 0.99 - \ln 0.98 = 0.010152
$$

$$
\frac{Bc^{65}(c^{10} - 1)(c - 1)}{\ln c} = \ln 0.98 - \ln 0.95 = 0.031091
$$

Dividing the first into the second,

$$
c^{10} = \frac{0.031091}{0.010152} = 3.062397
$$

$$
c = 1.118423
$$

$$
\frac{B(1.118423^{55})(2.062397)(0.118423)}{\ln 1.118423} = 0.010152
$$

$$
B = \frac{(0.010152)(\ln 1.118423)}{(1.118423^{55})(2.062397)(0.118423)} = 0.0000098702
$$

$$
A = -\ln 0.99 - \frac{0.0000098702(1.118423^{55})(0.118423)}{\ln 1.118423} = 0.005128
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 169 -->

EXERCISE SOLUTIONS FOR LESSON 8
147

The desired force of mortality is

$$
\mu_{65} = 0.005128 + 0.0000098702(1.118423^{65}) = \boxed{0.01937}
$$

8.8. We have $e^{-20\mu} = 0.1$, so $\mu = -(\ln 0.1)/20 = \boxed{0.11513}$. (B)

8.9. For a constant force of mortality, $S_0(x) = e^{-x\mu}$. So we need $e^{-80\mu} = 0.2$. Then $\mu = -\frac{\ln 0.2}{80} = \boxed{0.02012}$.

8.10. Future lifetime at (25), or $T_{25}$, is uniform with parameter $105 - 25 = 80$. The probability of dying over a 20 year period is therefore $\frac{20}{80} = \boxed{0.25}$. (D)

8.11. Future lifetime at (30), or $T_{30}$, is uniform with parameter $120 - 30 = 90$. The probability of dying over a 5 year period is then $5/90 = \boxed{1/18}$.

8.12. $q_{10} = 1 / (\omega - 10) = 1/45$, so $\omega = 55$. Then $\mu_{10} = \frac{1}{\omega - 10} = \frac{1}{55 - 10} = \boxed{\frac{1}{45}}$.

8.13. For the age 30 subpopulation, the uniform distribution has parameter $100 - 30 = 70$, so the probability of dying over 10 years is $1/7$. For the age 40 subpopulation, the uniform distribution has parameter $90 - 40 = 50$, so the probability of dying over 10 years is $1/5$. The total number of deaths is

$$
\frac{10,000}{7} + \frac{10,000}{5} = \boxed{3429} \quad \text{(B)}
$$

8.14. $q_{15}$ for Yolanda is $\frac{1}{100 - 15} = \frac{1}{85}$, so it is $\frac{2}{85}$ for Zinny. Letting $p_{15}' = 1 - q_{15}'$, this means $p_{15}' = \frac{83}{85}$. As we know from the previous lesson, adding a constant $k$ to the force of mortality multiplies the survival probability by $e^{-k}$, so

$$
\frac{83}{85} = e^{-A} \left(\frac{84}{85}\right)
$$

$$
\ln 83 = -A + \ln 84
$$

$$
A = \ln 84 - \ln 83 = \boxed{0.011976}
$$

8.15. Since the force of mortality is the sum of two uniform forces, the survival probability is the product of the corresponding uniform probabilities, or

$$
_{10} p_{60} = \left(\frac{50}{60}\right) \left(\frac{90}{100}\right) = 0.75
$$

so the answer is $_{10} q_{60} = 1 - 0.75 = \boxed{0.25}$.

Note: this exercise was set up to make it easy to solve. Suppose, instead, you were given

$$
\mu_x = \frac{40}{19,200 - 280x + x^2} \quad 0 < x < 120
$$

Then you'd have to decompose it into partial fractions.

8.16. This is beta with $\alpha = 1/2$ and $\omega = 100$ so

$$
_{40} p_{25} = \sqrt{\frac{100 - 25 - 40}{100 - 25}} = \sqrt{35/75} = \boxed{0.6831} \quad \text{(D)}
$$

8.17. This is beta with $\alpha = 1/3$, $\omega = 120$, so

$$
_{4} p_{30} = \left(\frac{120 - 30 - 4}{120 - 30}\right)^{1/3} = 0.98496
$$

$$
_{9} p_{30} = \left(\frac{120 - 30 - 9}{120 - 30}\right)^{1/3} = 0.96549
$$

$$
_{4|5} q_{30} = 0.98496 - 0.96549 = \boxed{0.01947}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 170 -->

8. SURVIVAL DISTRIBUTIONS: MORTALITY LAWS

8.18. This is beta with $\alpha = 2$, $\omega = 100$, so

$$
\begin{array}{l}
{}_{10}p_{65} = \left(\frac{100 - 65 - 10}{100 - 65}\right)^2 = \left(\frac{25}{35}\right)^2 \\
{}_{11}p_{65} = \left(\frac{100 - 65 - 11}{100 - 65}\right)^2 = \left(\frac{24}{35}\right)^2 \\
{}_{10}q_{65} = \frac{25^2 - 24^2}{35^2} = \frac{49}{1225} = \boxed{\frac{1}{25}} \quad \text{(A)}
\end{array}
$$

8.19. This is beta with $\omega - 60 = 60$ and $\alpha = 0.4$, so $\mu_{80} = 0.4 / (60 - 20) = \boxed{0.01}$.

8.20. We use equation (7.7).

$$
\begin{array}{l}
{}_{2}p_{40} = \exp \left(- \int_{40}^{42} \frac{1}{100} x \, dx\right) \\
= \exp \left(-0.005(42^2 - 40^2)\right) \\
= \exp(-0.82) = \boxed{0.4404} \quad \text{(D)}
\end{array}
$$

8.21. This looks like a density function, or (B). $\mu_{x}$ would go to infinity. $l_{x}p_{x} = l_{x + 1}$ and would look like $l_{x}$, both functions monotonically decreasing for all $x$; the same for $l_{x}^{2}$.

## Quiz Solutions

8-1. Dividing numerator and denominator by 3,

$$
\mu_{45 + t} = \frac{1/3}{90 - t}
$$

so this is beta (at least starting at age 45) with $\omega - 45 = 90$ and $\alpha = 1/3$. Then

$$
\begin{array}{l}
{}_{10}p_{45} = \left(\frac{90 - 10}{90}\right)^{1/3} = 0.961500 \\
{}_{10}q_{45} = 1 - 0.961500 = \boxed{0.038500}
\end{array}
$$

![img-6.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p170-i0-img-6.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 171 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Exercise is a proven way to boost your verbal memory, thinking, and learning. [1]

![img-7.jpeg](_assets/Lesson 08 - Survival Distributions - Mortality Laws/p171-i0-img-7.jpeg)

# Downward Facing Dog (var 1)

Yoga - for your Back

*Hold each pose for three long breaths, breathing in through your nose and out through your mouth.

Note that we are mathematicians, not yogi: attempt poses at your own risk!

a/s/m

Actuarial Study Materials



<!-- page 172 -->

^{}[]
