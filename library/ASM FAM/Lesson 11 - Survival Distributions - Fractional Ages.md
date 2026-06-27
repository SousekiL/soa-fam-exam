<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 11 Survival Distributions: Fractional Ages -->



<!-- page 217 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 11

## Survival Distributions: Fractional Ages

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 3.3

Life tables list mortality rates $(q_{x})$ or lives $(l_{x})$ for integral ages only. Often, it is necessary to determine $l_{x}$ for $x$ not an integer, or mortality rates for fractions of a year. We need some way to interpolate the life table between ages.

## 11.1 Uniform distribution of deaths

The easiest interpolation method is linear interpolation, or uniform distribution of deaths between integral ages (UDD). This means that the number of lives at age $x + s$, $0 \leq s \leq 1$, is a weighted average of the number of lives at age $x$ and the number of lives at age $x + 1$:

$$
l _ {x + s} = (1 - s) l _ {x} + s l _ {x + 1} = l _ {x} - s d _ {x} \tag {11.1}
$$

The graph of $l_{x + s}$ is a straight line between $s = 0$ and $s = 1$ with slope $-d_x$. The graph at the right portrays this for a mortality rate $q_{100} = 0.45$ and $l_{100} = 1000$.

Contrast UDD with an assumption of a uniform survival function. If age at death is uniformly distributed, then $l_{x}$ as a function of $x$ is a straight line. If UDD is assumed, $l_{x}$ is a straight line between integral ages, but the slope may vary for different ages. Thus if age at death is uniformly distributed, UDD holds at all ages, but not conversely.

Using $l_{x + s}$, we can compute $s q_{x}$:

$$
\begin{array}{l} { } _ { s } q _ { x } = 1 - { } _ { s } p _ { x } \\ = 1 - \frac {l _ {x + s}}{l _ {x}} = 1 - (1 - s q _ {x}) = s q _ {x} \tag {11.2} \\ \end{array}
$$

![img-0.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p217-i0-img-0.jpeg)

That is one of the most important formulas, so let's state it again:

$$
\boxed {s q _ {x} = s q _ {x}} \tag {11.2}
$$

More generally, for $0 \leq s + t \leq 1$,

$$
\begin{array}{l} { } _ { s } q _ { x + t } = 1 - { } _ { s } p _ { x + t } = 1 - \frac { l _ { x + s + t } } { l _ { x + t } } \\ = 1 - \frac {l _ {x} - (s + t) d _ {x}}{l _ {x} - t d _ {x}} = \frac {s d _ {x}}{l _ {x} - t d _ {x}} = \frac {s q _ {x}}{1 - t q _ {x}} \tag {11.3} \\ \end{array}
$$

where the last equation was obtained by dividing numerator and denominator by $l_{x}$. The important point to pick up is that while $s q_{x}$ is the proportion of the year $s$ times $q_{x}$, the corresponding concept at age $x + t$, $s q_{x + t}$, is not $s q_{x}$, but is in fact higher than $s q_{x}$. The number of lives dying in any amount of time is constant, and since there are fewer and fewer lives as the year progresses, the rate of death is in fact increasing over the year. The numerator of $s q_{x + t}$ is the proportion of the year being measured $s$ times the death rate, but then this must be divided by 1 minus the proportion of the year that elapsed before the start of measurement.

For most problems involving death probabilities, it will suffice if you remember that $l_{x + s}$ is linearly interpolated. It often helps to create a life table with an arbitrary radix. Try working out the following example before looking at the answer.



<!-- page 218 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

EXAMPLE 11A You are given:

i)  $q_{x} = 0.1$
ii) Uniform distribution of deaths between integral ages is assumed.

Calculate  $1 / 2q_{x + 1 / 4}$

SOLUTION: Let  $l_{x} = 1$ . Then  $l_{x + 1} = l_{x}(1 - q_{x}) = 0.9$  and  $d_{x} = 0.1$ . Linearly interpolating,

$$
l _ {x + 1 / 4} = l _ {x} - \frac {1}{4} d _ {x} = 1 - \frac {1}{4} (0. 1) = 0. 9 7 5
$$

$$
l _ {x + 3 / 4} = l _ {x} - \frac {3}{4} d _ {x} = 1 - \frac {3}{4} (0. 1) = 0. 9 2 5
$$

$$
1 / 2 q _ {x + 1 / 4} = \frac {l _ {x + 1 / 4} - l _ {x + 3 / 4}}{l _ {x + 1 / 4}} = \frac {0 . 9 7 5 - 0 . 9 2 5}{0 . 9 7 5} = \boxed {0. 0 5 1 2 8 2}
$$

You could also use equation (11.3) to work this example.

EXAMPLE 11B For two lives age  $(x)$  with independent future lifetimes,  $k_{1}q_{x} = 0.1(k + 1)$  for  $k = 0,1,2$ . Deaths are uniformly distributed between integral ages.

Calculate the probability that both lives will survive 2.25 years.

SOLUTION: Since the two lives are independent, the probability of both surviving 2.25 years is the square of  $2.25p_x$ , the probability of one surviving 2.25 years. If we let  $l_x = 1$  and use  $d_{x + k} = l_{xk|}q_x$ , we get

$$
q _ {x} = 0. 1 (1) = 0. 1
$$

$$
l _ {x + 1} = 1 - d _ {x} = 1 - 0. 1 = 0. 9
$$

$$
1 | q _ {x} = 0. 1 (2) = 0. 2
$$

$$
l _ {x + 2} = 0. 9 - d _ {x + 1} = 0. 9 - 0. 2 = 0. 7
$$

$$
2 | q _ {x} = 0. 1 (3) = 0. 3
$$

$$
l _ {x + 3} = 0. 7 - d _ {x + 2} = 0. 7 - 0. 3 = 0. 4
$$

Then linearly interpolating between  $l_{x + 2}$  and  $l_{x + 3}$ , we get

$$
l _ {x + 2. 2 5} = 0. 7 - 0. 2 5 (0. 3) = 0. 6 2 5
$$

$$
2. 2 5 p _ {x} = \frac {l _ {x + 2 . 2 5}}{l _ {x}} = 0. 6 2 5
$$

Squaring, the answer is  $0.625^{2} = \boxed{0.390625}$ .

The probability density function of  $T_{x}, s p_{x} \mu_{x + s}$ , is the constant  $q_{x}$ , the derivative of the conditional cumulative distribution function  $s q_{x} = s q_{x}$  with respect to  $s$ . That is another important formula, since the density is needed to compute expected values, so let's repeat it:

$$
s p _ {x} \mu_ {x + s} = q _ {x} \tag {11.4}
$$

It follows that the force of mortality is  $q_{x}$  divided by  $1 - sq_{x}$ :

$$
\mu_ {x + s} = \frac {q _ {x}}{s p _ {x}} = \frac {q _ {x}}{1 - s q _ {x}} \tag {11.5}
$$

![img-1.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p218-i0-img-1.jpeg)

The force of mortality increases over the year, as illustrated in the graph for  $q_{100} = 0.45$  to the right.

![img-2.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p218-i1-img-2.jpeg)

Quiz 11-1 You are given:

i)  $\mu_{50.4} = 0.01$
ii) Deaths are uniformly distributed between integral ages.

Calculate 0.6q50.4.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 219 -->

11.1. UNIFORM DISTRIBUTION OF DEATHS

# Complete Expectation of Life Under UDD

Under uniform distribution of deaths between integral ages, if the complete future lifetime random variable $T_{x}$ is written as $T_{x} = K_{x} + R_{x}$, where $K_{x}$ is the curtate future lifetime and $R_{x}$ is the fraction of the last year lived, then $K_{x}$ and $R_{x}$ are independent, and $R_{x}$ is uniform on [0, 1). If uniform distribution of deaths is not assumed, $K_{x}$ and $R_{x}$ are usually not independent. Since $R_{x}$ is uniform on [0, 1), $\mathbf{E}[R_x] = \frac{1}{2}$ and $\mathrm{Var}(R_x) = \frac{1}{12}$. It follows from $\mathbf{E}[R_x] = \frac{1}{2}$ that

$$
\hat {e} _ {x} = e _ {x} + \frac {1}{2} \tag {11.6}
$$

Let's discuss temporary complete life expectancy. You can always evaluate the temporary complete expectancy, whether or not UDD is assumed, by integrating $_{t}p_{x}$, as indicated by formula (9.6) on page 152. For UDD, $_{t}p_{x}$ is linear between integral ages. Therefore, a rule we learned in Lesson 9 applies for all integral $x$:

$$
\hat {e} _ {x: \overline {{1 1}}} = p _ {x} + 0. 5 q _ {x} \tag {9.13}
$$

This equation will be useful. In addition, the method for generating this equation can be used to work out questions involving temporary complete life expectancies for short periods. The following example illustrates this. This example will be reminiscent of calculating temporary complete life expectancy for uniform mortality.

EXAMPLE 11C You are given

i) $q_{x} = 0.1$
ii) Deaths are uniformly distributed between integral ages.

Calculate $\hat{e}_{x:\overline{0.41}}$

SOLUTION: We will discuss two ways to solve this: an algebraic method and a geometric method.

The algebraic method is based on the double expectation theorem, equation (1.3). It uses the fact that for a uniform distribution, the mean is the midpoint. If deaths occur uniformly between integral ages, then those who die within a period contained within a year survive half the period on the average.

In this example, those who die within 0.4 survive an average of 0.2. Those who survive 0.4 survive an average of 0.4 of course. The temporary life expectancy is the weighted average of these two groups, or $_{0.4}q_x(0.2) + _{0.4}p_x(0.4)$. This is:

$$
\begin{array}{l} { } _ { 0 . 4 } q _ { x } = ( 0 . 4 ) ( 0 . 1 ) = 0 . 0 4 \\ { } _ { 0 . 4 } p _ { x } = 1 - 0 . 0 4 = 0 . 9 6 \\ \hat {e} _ {x: \overline {{0 . 4 1}}} = 0. 0 4 (0. 2) + 0. 9 6 (0. 4) = \boxed {0. 3 9 2} \\ \end{array}
$$

An equivalent geometric method, the trapezoidal rule, is to draw the $_{t}p_{x}$ function from 0 to 0.4. The integral of $_{t}p_{x}$ is the area under the line, which is the area of a trapezoid: the average of the heights times the width. The following is the graph (not drawn to scale):

![img-3.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p219-i0-img-3.jpeg)

Trapezoid A is the area we are interested in. Its area is $\frac{1}{2} (1 + 0.96)(0.4) = \boxed{0.392}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 220 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

![img-4.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p220-i0-img-4.jpeg)

Quiz 11-2 As in Example 11C, you are given

i)  $q_{x} = 0.1$
ii) Deaths are uniformly distributed between integral ages.

Calculate  $\hat{e}_{x + 0.4;0.6}$

Let's now work out an example in which the duration crosses an integral boundary.

EXAMPLE 11D You are given:

i)  $q_{x} = 0.1$
ii)  $q_{x + 1} = 0.2$
iii) Deaths are uniformly distributed between integral ages.

Calculate  $\hat{e}_{x + 0.5;\overline{1}}$

SOLUTION: Let's start with the algebraic method. Since the mortality rate changes at  $x + 1$ , we must split the group into those who die before  $x + 1$ , those who die afterwards, and those who survive. Those who die before  $x + 1$  live 0.25 on the average since the period to  $x + 1$  is length 0.5. Those who die after  $x + 1$  live between 0.5 and 1 years; the midpoint of 0.5 and 1 is 0.75, so they live 0.75 years on the average. Those who survive live 1 year.

Now let's calculate the probabilities.

$$
\begin{array}{l} 0. 5 q _ {x + 0. 5} = \frac {0 . 5 (0 . 1)}{1 - 0 . 5 (0 . 1)} = \frac {5}{9 5} \\ 0. 5 p _ {x + 0. 5} = 1 - \frac {5}{9 5} = \frac {9 0}{9 5} \\ 0. 5 (0. 5 q _ {x + 0. 5} = \left(\frac {9 0}{9 5}\right) (0. 5 (0. 2)) = \frac {9}{9 5} \\ 1 p _ {x + 0. 5} = 1 - \frac {5}{9 5} - \frac {9}{9 5} = \frac {8 1}{9 5} \\ \end{array}
$$

These probabilities could also be calculated by setting up an  $l_{x}$  table with radix 100 at age  $x$  and interpolating within it to get  $l_{x + 0.5}$  and  $l_{x + 1.5}$ . Then

$$
\begin{array}{l} l _ {x + 1} = 0. 9 l _ {x} = 9 0 \\ l _ {x + 2} = 0. 8 l _ {x + 1} = 7 2 \\ l _ {x + 0. 5} = 0. 5 (9 0 + 1 0 0) = 9 5 \\ l _ {x + 1. 5} = 0. 5 (7 2 + 9 0) = 8 1 \\ 0. 5 q _ {x + 0. 5} = 1 - \frac {9 0}{9 5} = \frac {5}{9 5} \\ 0. 5 (0. 5 q _ {x + 0. 5} = \frac {9 0 - 8 1}{9 5} = \frac {9}{9 5} \\ 1 p _ {x + 0. 5} = \frac {l _ {x + 1 . 5}}{l _ {x + 0 . 5}} = \frac {8 1}{9 5} \\ \end{array}
$$

Either way, we're now ready to calculate  $\hat{e}_{x + 0.5;\overline{1}}$

$$
\hat {e} _ {x + 0. 5; \overline {{1 1}}} = \frac {5 (0 . 2 5) + 9 (0 . 7 5) + 8 1 (1)}{9 5} = \boxed {\frac {8 9}{9 5}}
$$

For the geometric method we draw the following graph:

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 221 -->

11.2. CONSTANT FORCE OF MORTALITY

![img-5.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p221-i0-img-5.jpeg)

The heights at  $x + 1$  and  $x + 1.5$  are as we computed above. Then we compute each area separately. The area of A is  $\frac{1}{2}\left(1 + \frac{90}{95}\right)(0.5) = \frac{185}{95(4)}$ . The area of B is  $\frac{1}{2}\left(\frac{90}{95} + \frac{81}{95}\right)(0.5) = \frac{171}{95(4)}$ . Adding them up, we get  $\frac{185 + 171}{95(4)} = \boxed{\frac{89}{95}}$

![img-6.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p221-i1-img-6.jpeg)

Quiz 11-3 The probability that a battery fails by the end of the  $k^{\text{th}}$  month is given in the following table:

|  k | Probability of battery failure by the end of month k  |
| --- | --- |
|  1 | 0.05  |
|  2 | 0.20  |
|  3 | 0.60  |

Between integral months, time of failure for the battery is uniformly distributed.

Calculate the expected amount of time the battery survives within 2.25 months.

To calculate  $\hat{e}_{x:\mathfrak{m}}$  in terms of  $e_{x:\mathfrak{m}}$  when  $x$  and  $n$  are both integers, note that those who survive  $n$  years contribute the same to both. Those who die contribute an average of  $\frac{1}{2}$  more to  $\hat{e}_{x:\mathfrak{m}}$  since they die on the average in the middle of the year. Thus the difference is  $\frac{1}{2} n q_x$ :

$$
\hat {e} _ {x: \mathfrak {m}} = e _ {x: \mathfrak {m}} + 0. 5 _ {n} q _ {x} \tag {11.7}
$$

EXAMPLE 11E You are given:

i)  $q_{x} = 0.01$  for  $x = 50,51,\ldots ,59$
ii) Deaths are uniformly distributed between integral ages.

Calculate  $\hat{e}_{50:\overline{100}}$

SOLUTION: As we just said,  $\hat{e}_{50:\overline{100}} = e_{50:\overline{100}} + 0.5_{10}q_{50}$ . The first summand,  $e_{50:\overline{100}}$ , is the sum of  $kp_{50} = 0.99^k$  for  $k = 1,\ldots,10$ . This sum is a geometric series:

$$
e _ {5 0: \overline {{1 0 1}}} = \sum_ {k = 1} ^ {1 0} 0. 9 9 ^ {k} = \frac {0 . 9 9 - 0 . 9 9 ^ {1 1}}{1 - 0 . 9 9} = 9. 4 6 6 1 7
$$

The second summand, the probability of dying within 10 years is  $_{10}q_{50} = 1 - 0.99^{10} = 0.095618$ . Therefore

$$
\hat {e} _ {5 0: \overline {{1 0 1}}} = 9. 4 6 6 1 7 + 0. 5 (0. 0 9 5 6 1 8) = \boxed {9. 5 1 3 9 8}
$$

# 11.2 Constant force of mortality

The constant force of mortality interpolation method sets  $\mu_{x + s}$  equal to a constant for  $x$  an integral age and

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 222 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

$0 < s \leq 1$ . Since  $p_x = \exp \left(-\int_0^1 \mu_{x + s} \, \mathrm{d}s\right)$  and  $\mu_{x + s} = \mu$  is constant,

$$
p _ {x} = e ^ {- \mu} \tag {11.8}
$$

$$
\mu = - \ln p _ {x} \tag {11.9}
$$

Therefore

$$
{ } _ { s } p _ { x } = e ^ { - \mu s } = ( p _ { x } ) ^ { s } \tag {11.10}
$$

In fact,  $_{s}p_{x + t}$  is independent of  $t$  for  $0\leq t\leq 1 - s$ .

$$
{ } _ { s } p _ { x + t } = ( p _ { x } ) ^ { s } \tag {11.11}
$$

for any  $0 \leq t \leq 1 - s$ . Figure 11.1 shows  $l_{100 + s}$  and  $\mu_{100 + s}$  for  $l_{100} = 1000$  and  $\zeta_{100} = 0.45$  if constant force of mortality is assumed.

![img-7.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p222-i0-img-7.jpeg)
(a)  $l_{100 + s}$
Figure 11.1: Example of constant force of mortality

![img-8.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p222-i1-img-8.jpeg)
(b)  $\mu_{100 + s}$

Contrast constant force of mortality between integral ages to global constant force of mortality, which was introduced in Subsection 8.2.1. The method discussed here allows  $\mu_{x}$  to vary for different integers  $x$ .

We will now repeat some of the earlier examples but using constant force of mortality.

EXAMPLE 11F You are given:

i)  $q_{x} = 0.1$
ii) The force of mortality is constant between integral ages.

Calculate  $1 / 2q_{x + 1 / 4}$

SOLUTION:

$$
{ } _ { 1 / 2 } q _ { x + 1 / 4 } = 1 - { } _ { 1 / 2 } p _ { x + 1 / 4 } = 1 - p _ { x } ^ { 1 / 2 } = 1 - 0 . 9 ^ { 1 / 2 } = 1 - 0 . 9 4 8 6 8 3 = \boxed { 0 . 0 5 1 3 1 7 }
$$

EXAMPLE 11G You are given:

i)  $q_{x} = 0.1$
ii)  $q_{x + 1} = 0.2$
iii) The force of mortality is constant between integral ages.

Calculate  $\hat{e}_{x + 0.5:1}$

SOLUTION: We calculate  $\int_0^1 p_{x + 0.5} \, \mathrm{d}t$ . We split this up into two integrals, one from 0 to 0.5 for age  $x$  and one from 0.5 to 1 for age  $x + 1$ . The first integral is

$$
\int_ {0} ^ {0. 5} _ {t} p _ {x + 0. 5} \mathrm {d} t = \int_ {0} ^ {0. 5} p _ {x} ^ {t} \mathrm {d} t = \int_ {0} ^ {0. 5} 0. 9 ^ {t} \mathrm {d} t = - \frac {1 - 0 . 9 ^ {0 . 5}}{\ln 0 . 9} = 0. 4 8 7 0 5 8
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 223 -->

EXERCISES FOR LESSON 11
201

Table 11.1: Summary of formulas for fractional ages

|  Function | Uniform distribution of deaths | Constant force of mortality  |
| --- | --- | --- |
|  $l_{x+s}$ | $l_x - s d_x$ | $l_x p_x^s$  |
|  $s q_x$ | $s q_x$ | $1 - p_x^s$  |
|  $s p_x$ | $1 - s q_x$ | $p_x^s$  |
|  $s q_{x+t}$ | $s q_x / (1 - t q_x)$ | $1 - p_x^s$  |
|  $\mu_{x+s}$ | $q_x / (1 - s q_x)$ | $-\ln p_x$  |
|  $s p_x \mu_{x+s}$ | $q_x$ | $-p_x^s \ln p_x$  |
|  $\hat{e}_x$ | $e_x + 0.5$ |   |
|  $\hat{e}_{x:\overline{m}}$ | $e_{x:\overline{m}} + 0.5 n q_x$ |   |
|  $\hat{e}_{x:\overline{n}}$ | $p_x + 0.5 q_x$ |   |

For $t > 0.5$,

$$
t p_{x+0.5} = 0.5 p_{x+0.5} t - 0.5 p_{x+1} = 0.9^{0.5} t - 0.5 p_{x+1}
$$

so the second integral is

$$
0.9^{0.5} \int_{0.5}^{1} t - 0.5 p_{x+1} \, dt = 0.9^{0.5} \int_{0}^{0.5} 0.8^t \, dt = - (0.9^{0.5}) \left( \frac{1 - 0.8^{0.5}}{\ln 0.8} \right) = (0.948683)(0.473116) = 0.448837
$$

The answer is $\hat{e}_{x+0.5:\overline{n}} = 0.487058 + 0.448837 = \boxed{0.935895}$.

Although constant force of mortality is not used as often as UDD, it can be useful for simplifying formulas under certain circumstances. Calculating the expected present value of an insurance where the death benefit within a year follows an exponential pattern (this can happen when the death benefit is the discounted present value of something) may be easier with constant force of mortality than with UDD.

The formulas for this lesson are summarized in Table 11.1.

## Exercises

### Uniform distribution of death

11.1. [CAS4-S85:16] (1 point) Deaths are uniformly distributed between integral ages.

Which of the following represents $3/4p_x + \frac{1}{2}1/2p_x \mu_{x+1/2}$?

(A) $3/4p_x$

(B) $3/4q_x$

(C) $1/2p_x$

(D) $1/2q_x$

(E) $1/4p_x$

11.2. [Based on 150-S88:25] You are given:

i) $0.25q_{x+0.75} = 3/31$

ii) Mortality is uniformly distributed within age $x$.

Calculate $q_x$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 224 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

Use the following information for questions 11.3 and 11.4:

You are given:
i) Deaths are uniformly distributed between integral ages.
ii) $q_{x} = 0.10$.
iii) $q_{x + 1} = 0.15$.

11.3. Calculate $_{1/2}q_{x+3/4}$.
11.4. Calculate $_{0.3|0.5}q_{x+0.4}$.

11.5. You are given:
i) Deaths are uniformly distributed between integral ages.
ii) Mortality follows the Standard Ultimate Life Table.

Calculate the median future lifetime for (45.5).

11.6. [160-F90:5] You are given:
i) A survival distribution is defined by
$$
l_{x} = 1000 \left(1 - \left(\frac{x}{100}\right)^{2}\right), 0 \leq x \leq 100.
$$
ii) $\mu_{x}$ denotes the actual force of mortality for the survival distribution.
iii) $\mu_{x}^{L}$ denotes the approximation of the force of mortality based on the uniform distribution of deaths assumption for $l_{x}, 50 \leq x < 51$.

Calculate $\mu_{50.25} - \mu_{50.25}^{L}$.

(A) $-0.00016$
(B) $-0.00007$
(C) 0
(D) $0.00007$
(E) $0.00016$

11.7. A survival distribution is defined by
i) $S_0(k) = 1 / (1 + 0.01k)^4$ for $k$ a non-negative integer.
ii) Deaths are uniformly distributed between integral ages.

Calculate $_{0.4}q_{20.2}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 225 -->

EXERCISES FOR LESSON 11
203

11.8. [Based on 150-S89:15] You are given:

i) Deaths are uniformly distributed over each year of age.
ii) $\begin{array}{ll}x &amp; l_{x}\\ \hline 35 &amp; 100\\ 36 &amp; 99\\ 37 &amp; 96\\ 38 &amp; 92\\ 39 &amp; 87 \end{array}$

Which of the following are true?

I. $1|2q_{36} = 0.091$
II. $\mu_{37.5} = 0.043$
III. $0.33q_{38.5} = 0.021$

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

11.9. [150-82-94:5] You are given:

i) Deaths are uniformly distributed over each year of age.
ii) $0.75p_{x} = 0.25$

Which of the following are true?

I. $0.25q_{x + 0.5} = 0.5$
II. $0.5q_{x} = 0.5$
III. $\mu_{x + 0.5} = 0.5$

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

11.10. [3-S00:12] For a certain mortality table, you are given:

i) $\mu_{80.5} = 0.0202$
ii) $\mu_{81.5} = 0.0408$
iii) $\mu_{82.5} = 0.0619$
iv) Deaths are uniformly distributed between integral ages.

Calculate the probability that a person age 80.5 will die within two years.

(A) 0.0782
(B) 0.0785
(C) 0.0790
(D) 0.0796
(E) 0.0800

11.11. You are given:

i) Deaths are uniformly distributed between integral ages.
ii) $q_{x} = 0.1$
iii) $q_{x + 1} = 0.3$

Calculate $\hat{e}_{x + 0.7:1}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 226 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

11.12. You are given:

i) Deaths are uniformly distributed between integral ages.
ii) $q_{45} = 0.01$.
iii) $q_{46} = 0.011$.

Calculate $\operatorname{Var}\left(\min \left(T_{45}, 2\right)\right)$.

11.13. You are given:

i) Deaths are uniformly distributed between integral ages.
ii) $10p_x = 0.2$.

Calculate $\hat{e}_{x:\overline{10}l} - e_{x:\overline{10}l}$.

11.14. [4-F86:21] You are given:

i) $q_{60} = 0.020$
ii) $q_{61} = 0.022$
iii) Deaths are uniformly distributed over each year of age.

Calculate $\hat{e}_{60:\overline{1.5}l}$.

(A) 1.447
(B) 1.457
(C) 1.467
(D) 1.477
(E) 1.487

11.15. [150-F89:21] You are given:

i) $q_{70} = 0.040$
ii) $q_{71} = 0.044$
iii) Deaths are uniformly distributed over each year of age.

Calculate $\hat{e}_{70:\overline{1.5}l}$.

(A) 1.435
(B) 1.445
(C) 1.455
(D) 1.465
(E) 1.475

11.16. [3-S01:33] For a 4-year college, you are given the following probabilities for dropout from all causes:

$$
\begin{array}{l}
q_0 = 0.15 \\
q_1 = 0.10 \\
q_2 = 0.05 \\
q_3 = 0.01 \\
\end{array}
$$

Dropouts are uniformly distributed over each year.

Compute the temporary 1.5-year complete expected college lifetime of a student entering the second year, $\hat{e}_{1:\overline{1.5}l}$.

(A) 1.25
(B) 1.30
(C) 1.35
(D) 1.40
(E) 1.45

11.17. You are given:

i) Deaths are uniformly distributed between integral ages.
ii) $\hat{e}_{x+0.5:\overline{0.5}l} = 5/12$.

Calculate $q_x$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 227 -->

EXERCISES FOR LESSON 11
205

11.18. You are given:
i) Deaths are uniformly distributed over each year of age.
ii) $\hat{c}_{55.2;0.41} = 0.396$.
Calculate $\mu_{55.2}$.

11.19. [150-S87:21] You are given:
i) $d_x = k$ for $x = 0,1,2,\ldots,\omega - 1$
ii) $\hat{c}_{20;201} = 18$
iii) Deaths are uniformly distributed over each year of age.
Calculate $30|10q_{30}$.

(A) 0.111
(B) 0.125
(C) 0.143
(D) 0.167
(E) 0.200

11.20. [150-S89:24] You are given:
i) Deaths are uniformly distributed over each year of age.
ii) $\mu_{45.5} = 0.5$
Calculate $\hat{c}_{45;11}$.

(A) 0.4
(B) 0.5
(C) 0.6
(D) 0.7
(E) 0.8

11.21. [CAS3-S04:10] 4,000 people age (30) each pay an amount, $P$, into a fund. Immediately after the $1,000^{\text{th}}$ death, the fund will be dissolved and each of the survivors will be paid $50,000.

- Mortality follows the Standard Ultimate Life Table, using linear interpolation at fractional ages.
- $i = 12\%$
Calculate $P$.

Constant force of mortality

11.22. [160-F87:5] Based on given values of $l_x$ and $l_{x+1}, 1/4p_{x+1/4} = 49/50$ under the assumption of constant force of mortality.
Calculate $1/4p_{x+1/4}$ under the uniform distribution of deaths hypothesis.

(A) 0.9799
(B) 0.9800
(C) 0.9801
(D) 0.9802
(E) 0.9803

11.23. [160-S89:5] A mortality study is conducted for the age interval $(x, x + 1]$.
If a constant force of mortality applies over the interval, $0.25q_{x+0.1} = 0.05$.
Calculate $0.25q_{x+0.1}$ assuming a uniform distribution of deaths applies over the interval.

(A) 0.044
(B) 0.047
(C) 0.050
(D) 0.053
(E) 0.056

11.24. [150-F89:29] You are given that $q_x = 0.25$.
Based on the constant force of mortality assumption, the force of mortality is $\mu_{x+s}^A$, $0 < s < 1$.
Based on the uniform distribution of deaths assumption, the force of mortality is $\mu_{x+s}^B$, $0 < s < 1$.
Calculate the smallest $s$ such that $\mu_{x+s}^B \geq \mu_{x+s}^A$.

(A) 0.4523
(B) 0.4758
(C) 0.5001
(D) 0.5239
(E) 0.5477

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 228 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

11.25. [160-S91:4] From a population mortality study, you are given:

i) Within each age interval, $[x + k, x + k + 1)$, the force of mortality, $\mu_{x+k}$, is constant.

ii) $\begin{array}{c|c|c}k&amp;e^{-\mu_{x+k}}&amp;\frac{1 - e^{-\mu_{x+k}}}{\mu_{x+k}}\\ \hline 0&amp;0.98&amp;0.99\\ 1&amp;0.96&amp;0.98\end{array}$

Calculate $\hat{e}_{x,21}$, the expected lifetime in years over $(x, x + 2]$.

(A) 1.92

(B) 1.94

(C) 1.95

(D) 1.96

(E) 1.97

11.26. You are given:

i) $q_{80} = 0.1$
ii) $q_{81} = 0.2$
iii) The force of mortality is constant between integral ages.

Calculate $\hat{e}_{80.4:0.81}$.

11.27. [3-S01:27] An actuary is modeling the mortality of a group of 1000 people, each age 95, for the next three years.

The actuary starts by calculating the expected number of survivors at each integral age by

$$
l_{95+k} = 1000_k p_{95}, \quad k = 1, 2, 3
$$

The actuary subsequently calculates the expected number of survivors at the middle of each year using the assumption that deaths are uniformly distributed over each year of age.

This is the result of the actuary's model:

|  Age | Survivors  |
| --- | --- |
|  95 | 1000  |
|  95.5 | 800  |
|  96 | 600  |
|  96.5 | 480  |
|  97 | —  |
|  97.5 | 288  |
|  98 | —  |

The actuary decides to change his assumption for mortality at fractional ages to the constant force assumption. He retains his original assumption for each $k p_{95}$.

Calculate the revised expected number of survivors at age 97.5.

(A) 270

(B) 273

(C) 276

(D) 279

(E) 282

11.28. [M-F06:16] You are given the following information on participants entering a 2-year program for treatment of a disease:

i) Only $10\%$ survive to the end of the second year.
ii) The force of mortality is constant within each year.
iii) The force of mortality for year 2 is three times the force of mortality for year 1.

Calculate the probability that a participant who survives to the end of month 3 dies by the end of month 21.

(A) 0.61

(B) 0.66

(C) 0.71

(D) 0.75

(E) 0.82

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 229 -->

EXERCISES FOR LESSON 11
207

11.29. You are given:

i)  $\mu_{x} = \sqrt{\frac{1}{80 - x}}, 0 \leq x \leq 80$
ii)  $F$  is the exact value of  $S_0(10.5)$ .
iii)  $G$  is the value of  $S_0(10.5)$  using the constant force assumption for interpolation between ages 10 and 11.

Calculate  $F - G$

(A)  $-0.01083$

(B)  $-0.00005$

(C) 0

(D)  $0.00003$

(E)  $0.00172$

Additional old SOA Exam LTAM questions: F21-A:2

Multiple choice sample questions: 2.11, 3.5, 3.11, 3.14

# Solutions

11.1. In the second summand,  $1/2p_x \mu_{x+1/2}$  is the density function, which is the constant  $q_x$  under UDD. The first summand  $3/4p_x = 1 - \frac{3}{4} q_x$ . So the sum is  $1 - \frac{1}{4} q_x$ , or  $\boxed{1/4p_x}$ . (E)

11.2. Using equation (11.3),

$$
\begin{array}{l} \frac {3}{3 1} = 0. 2 5 q _ {x + 0. 7 5} = \frac {0 . 2 5 q _ {x}}{1 - 0 . 7 5 q _ {x}} \\ \frac {3}{3 1} - \frac {2 . 2 5}{3 1} q _ {x} = 0. 2 5 q _ {x} \\ \frac {3}{3 1} = \frac {1 0}{3 1} q _ {x} \\ q _ {x} = \boxed {0. 3} \\ \end{array}
$$

11.3. We calculate the probability that  $(x + \frac{3}{4})$  survives for half a year. Since the duration crosses an integer boundary, we break the period up into two quarters of a year. The probability of  $(x + 3/4)$  surviving for 0.25 years is, by equation (11.3),

$$
1 / 4 p _ {x + 3 / 4} = \frac {1 - 0 . 1 0}{1 - 0 . 7 5 (0 . 1 0)} = \frac {0 . 9}{0 . 9 2 5}
$$

The probability of  $(x + 1)$  surviving to  $x + 1.25$  is

$$
1 / 4 p _ {x + 1} = 1 - 0. 2 5 (0. 1 5) = 0. 9 6 2 5
$$

The answer to the question is then the complement of the product of these two numbers:

$$
1 / 2 q _ {x + 3 / 4} = 1 - 1 / 2 p _ {x + 3 / 4} = 1 - 1 / 4 p _ {x + 3 / 4} 1 / 4 p _ {x + 1} = 1 - \left(\frac {0 . 9}{0 . 9 2 5}\right) (0. 9 6 2 5) = \boxed {0. 0 6 3 5 1}
$$

Alternatively, you could build a life table starting at age  $x$ , with  $l_{x} = 1$ . Then  $l_{x+1} = (1 - 0.1) = 0.9$  and  $l_{x+2} = 0.9(1 - 0.15) = 0.765$ . Under UDD,  $l_{x}$  at fractional ages is obtained by linear interpolation, so

$$
\begin{array}{l} l _ {x + 0. 7 5} = 0. 7 5 (0. 9) + 0. 2 5 (1) = 0. 9 2 5 \\ l _ {x + 1. 2 5} = 0. 2 5 (0. 7 6 5) + 0. 7 5 (0. 9) = 0. 8 6 6 2 5 \\ 1 / 2 p _ {3 / 4} = \frac {l _ {x + 1 . 2 5}}{l _ {x + 0 . 7 5}} = \frac {0 . 8 6 6 2 5}{0 . 9 2 5} = 0. 9 3 6 4 9 \\ 1 / 2 q _ {3 / 4} = 1 - 1 / 2 p _ {3 / 4} = 1 - 0. 9 3 6 4 9 = \boxed {0. 0 6 3 5 1} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 230 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

11.4. $_{0.3|0.5}q_{x+0.4}$ is $_{0.3}p_{x+0.4} - _{0.8}p_{x+0.4}$. The first summand is

$$
_{0.3}p_{x+0.4} = \frac{1 - 0.7q_x}{1 - 0.4q_x} = \frac{1 - 0.07}{1 - 0.04} = \frac{93}{96}
$$

The probability that $(x + 0.4)$ survives to $x + 1$ is, by equation (11.3),

$$
_{0.6}p_{x+0.4} = \frac{1 - 0.10}{1 - 0.04} = \frac{90}{96}
$$

and the probability $(x + 1)$ survives to $x + 1.2$ is

$$
_{0.2}p_{x+1} = 1 - 0.2q_{x+1} = 1 - 0.2(0.15) = 0.97
$$

So

$$
_{0.3|0.5}q_{x+0.4} = \frac{93}{96} - \left(\frac{90}{96}\right)(0.97) = \boxed{0.059375}
$$

Alternatively, you could use the life table from the solution to the last question, and linearly interpolate:

$$
l_{x+0.4} = 0.4(0.9) + 0.6(1) = 0.96
$$

$$
l_{x+0.7} = 0.7(0.9) + 0.3(1) = 0.93
$$

$$
l_{x+1.2} = 0.2(0.765) + 0.8(0.9) = 0.873
$$

$$
_{0.3|0.5}q_{x+0.4} = \frac{0.93 - 0.873}{0.96} = \boxed{0.059375}
$$

11.5. Under uniform distribution of deaths between integral ages, $l_{x+0.5} = \frac{1}{2}(l_x + l_{x+1})$, since the survival function is a straight line between two integral ages. Therefore, $l_{45.5} = \frac{1}{2}(99,033.9 + 98,957.6) = 98,995.75$. Median future lifetime occurs when $l_x = \frac{1}{2}(98,995.75) = 49,497.9$. This happens between ages 88 and 89. We interpolate between the ages to get the exact median:

$$
l_{88} - s(l_{88} - l_{89}) = 49,497.9
$$

$$
50,038.6 - s(50,038.6 - 45,995.6) = 49,497.9
$$

$$
50,038.6 - 4,043.0s = 49,497.9
$$

$$
s = \frac{50,038.6 - 49,497.9}{4,043.0} = 0.13374
$$

So the median age at death is 88.13374, and median future lifetime is $88.13374 - 45.5 = \boxed{42.63374}$.

11.6. $_{x}p_{0} = \frac{l_{x}}{l_{0}} = 1 - \left(\frac{x}{100}\right)^{2}$. The force of mortality is calculated as the negative derivative of $\ln_{x}p_{0}$:

$$
\mu_{x} = - \frac{\mathrm{d} \ln_{x} p_{0}}{\mathrm{d} x} = \frac{2 \left(\frac{x}{100}\right) \left(\frac{1}{100}\right)}{1 - \left(\frac{x}{100}\right)^{2}} = \frac{2x}{100^{2} - x^{2}}
$$

$$
\mu_{50.25} = \frac{100.5}{100^{2} - 50.25^{2}} = 0.0134449
$$

For UDD, we need to calculate $q_{50}$.

$$
p_{50} = \frac{l_{51}}{l_{50}} = \frac{1 - 0.51^{2}}{1 - 0.50^{2}} = 0.986533
$$

$$
q_{50} = 1 - 0.986533 = 0.013467
$$

so under UDD,

$$
\mu_{50.25}^{L} = \frac{q_{50}}{1 - 0.25q_{50}} = \frac{0.013467}{1 - 0.25(0.013467)} = 0.013512.
$$

The difference between $\mu_{50.25}$ and $\mu_{50.25}^{L}$ is $0.013445 - 0.013512 = \boxed{-0.000067}$. (B)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 231 -->

EXERCISE SOLUTIONS FOR LESSON 11

11.7.  $S_0(20) = 1 / 1.2^4$  and  $S_0(21) = 1 / 1.21^4$ , so  $q_{20} = 1 - (1.2 / 1.21)^4 = 0.03265$ . Then

$$
{ } _ { 0 . 4 } q _ { 2 0 . 2 } = \frac { 0 . 4 q _ { 2 0 } } { 1 - 0 . 2 q _ { 2 0 } } = \frac { 0 . 4 ( 0 . 0 3 2 6 5 ) } { 1 - 0 . 2 ( 0 . 0 3 2 6 5 ) } = \boxed { 0 . 0 1 3 1 5 }
$$

11.8.

I. Calculate  $1|2q_{36}$ .

$$
{ } _ { 1 | 2 } q _ { 3 6 } = \frac { 2 d _ { 3 7 } } { l _ { 3 6 } } = \frac { 9 6 - 8 7 } { 9 9 } = 0 . 0 9 0 9 1 \checkmark
$$

This statement does not require uniform distribution of deaths.

II. By equation (11.5),

$$
\mu_ {3 7. 5} = \frac {q _ {3 7}}{1 - 0 . 5 q _ {3 7}} = \frac {4 / 9 6}{1 - 2 / 9 6} = \frac {4}{9 4} = 0. 0 4 2 5 5 3 \checkmark
$$

III. Calculate  $0.33q_{38.5}$

$$
{ } _ { 0 . 3 3 } q _ { 3 8 . 5 } = \frac { 0 . 3 3 d _ { 3 8 . 5 } } { l _ { 3 8 . 5 } } = \frac { ( 0 . 3 3 ) ( 5 ) } { 8 9 . 5 } = 0 . 0 1 8 4 3 6 \times
$$

I can't figure out what mistake you'd have to make to get 0.021. (A)

11.9. First calculate  $q_{x}$ .

$$
1 - 0. 7 5 q _ {x} = 0. 2 5
$$

$$
q _ {x} = 1
$$

Then by equation (11.3),  $0.25q_{x + 0.5} = 0.25 / (1 - 0.5) = 0.5$ , making I true.

By equation (11.2),  $0.5q_{x} = 0.5q_{x} = 0.5$ , making II true.

By equation (11.5),  $\mu_{x + 0.5} = 1 / (1 - 0.5) = 2$ , making III false. (A)

11.10. We use equation (11.5) to back out  $q_{x}$  for each age.

$$
\mu_ {x + 0. 5} = \frac {q _ {x}}{1 - 0 . 5 q _ {x}} \Rightarrow q _ {x} = \frac {\mu_ {x + 0 . 5}}{1 + 0 . 5 \mu_ {x + 0 . 5}}
$$

$$
q _ {8 0} = \frac {0 . 0 2 0 2}{1 . 0 1 0 1} = 0. 0 2
$$

$$
q _ {8 1} = \frac {0 . 0 4 0 8}{1 . 0 2 0 4} = 0. 0 4
$$

$$
q _ {8 2} = \frac {0 . 0 6 1 9}{1 . 0 3 0 9 5} = 0. 0 6
$$

Then by equation (11.3),  $0.5p_{80.5} = 0.98 / 0.99$ .  $p_{81} = 0.96$ , and  $0.5p_{82} = 1 - 0.5(0.06) = 0.97$ . Therefore

$$
{ } _ { 2 } q _ { 8 0 . 5 } = 1 - \left( \frac { 0 . 9 8 } { 0 . 9 9 } \right) ( 0 . 9 6 ) ( 0 . 9 7 ) = \boxed { 0 . 0 7 8 2 } \tag {A}
$$

11.11. To do this algebraically, we split the group into those who die within 0.3 years, those who die between 0.3 and 1 years, and those who survive one year. Under UDD, those who die will die at the midpoint of the interval (assuming the interval doesn't cross an integral age), so we have

|  Group | Survival time | Probability of group | Average survival time  |
| --- | --- | --- | --- |
|  I | (0,0.3] | 1 - 0.3px+0.7 | 0.15  |
|  II | (0.3,1] | 0.3px+0.7 - 1px+0.7 | 0.65  |
|  III | (1,∞) | 1px+0.7 | 1  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 232 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

We calculate the required probabilities.

$$
\begin{array}{l}
{}_{0.3} p_{x+0.7} = \frac{0.9}{0.93} = 0.967742 \\
{}_{1} p_{x+0.7} = \frac{0.9}{0.93} (1 - 0.7(0.3)) = 0.764516 \\
1 - {}_{0.3} p_{x+0.7} = 1 - 0.967742 = 0.032258 \\
{}_{0.3} p_{x+0.7} - {}_{1} p_{x+0.7} = 0.967742 - 0.764516 = 0.203226 \\
\hat{e}_{x+0.7;\overline{11}} = 0.032258(0.15) + 0.203226(0.65) + 0.764516(1) = \boxed{0.901452}
\end{array}
$$

Alternatively, we can use trapezoids. We already know from the above solution that the heights of the first trapezoid are 1 and 0.967742, and the heights of the second trapezoid are 0.967742 and 0.764516. So the sum of the area of the two trapezoids is

$$
\begin{array}{l}
\hat{e}_{x+0.7;\overline{11}} = (0.3)(0.5)(1 + 0.967742) + (0.7)(0.5)(0.967742 + 0.764516) \\
= 0.295161 + 0.606290 = \boxed{0.901451}
\end{array}
$$

11.12. For the expected value, we'll use the recursive formula. (The trapezoidal rule could also be used.)

$$
\begin{array}{l}
\hat{e}_{45;\overline{21}} = \hat{e}_{45;\overline{11}} + p_{45} \hat{e}_{46;\overline{11}} \\
= (1 - 0.005) + 0.99(1 - 0.0055) \\
= 1.979555
\end{array}
$$

We'll use equation (9.7) to calculate the second moment.

$$
\begin{array}{l}
\mathbf{E}[\min(T_{45}, 2)^2] = 2 \int_{0}^{2} t_t p_x \, dt \\
= 2 \left( \int_{0}^{1} t(1 - 0.01t) \, dt + \int_{1}^{2} t(0.99)(1 - 0.011(t - 1)) \, dt \right) \\
= 2 \left( \frac{1}{2} - 0.01\left(\frac{1}{3}\right) + 0.99 \left( \frac{(1.011)(2^2 - 1^2)}{2} - 0.011\left(\frac{2^3 - 1^3}{3}\right) \right) \right) \\
= 2(0.496667 + 1.475925) = 3.94518
\end{array}
$$

So the variance is $3.94518 - 1.979555^2 = \boxed{0.02654}$.

11.13. As discussed on page 199, by equation (11.7), the difference is

$$
\frac{1}{2} {}_{10} q_x = \frac{1}{2}(1 - 0.2) = \boxed{0.4}
$$

11.14. Those who die in the first year survive $\frac{1}{2}$ year on the average and those who die in the first half of the second year survive 1.25 years on the average, so we have

$$
\begin{array}{l}
p_{60} = 0.98 \\
{}_{1.5} p_{60} = 0.98(1 - 0.5(0.022)) = 0.96922 \\
\hat{e}_{60;\overline{1.51}} = 0.5(0.02) + 1.25(0.98 - 0.96922) + 1.5(0.96922) = \boxed{1.477305} \quad \text{(D)}
\end{array}
$$

Alternatively, we use the trapezoidal method. The first trapezoid has heights 1 and $p_{60} = 0.98$ and width 1. The second trapezoid has heights $p_{60} = 0.98$ and $_{1.5}p_{60} = 0.96922$ and width $1/2$.

$$
\begin{array}{l}
\hat{e}_{60;\overline{1.51}} = \frac{1}{2}(1 + 0.98) + \left(\frac{1}{2}\right)\left(\frac{1}{2}\right)(0.98 + 0.96922) \\
= \boxed{1.477305} \quad \text{(D)}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 233 -->

EXERCISE SOLUTIONS FOR LESSON 11

11.15. $p_{70} = 1 - 0.040 = 0.96$, $p_{70} = (0.96)(0.956) = 0.91776$, and by linear interpolation, $1.5p_{70} = 0.5(0.96 + 0.91776) = 0.93888$. Those who die in the first year survive 0.5 years on the average and those who die in the first half of the second year survive 1.25 years on the average. So

$$
\hat{c}_{70;\overline{1.5}} = 0.5(0.04) + 1.25(0.96 - 0.93888) + 1.5(0.93888) = \boxed{1.45472} \quad \text{(C)}
$$

Alternatively, we can use the trapezoidal method. The first year's trapezoid has heights 1 and 0.96 and width 1 and the second year's trapezoid has heights 0.96 and 0.93888 and width $1/2$, so

$$
\hat{c}_{70;\overline{1.5}} = 0.5(1 + 0.96) + 0.5(0.5)(0.96 + 0.93888) = \boxed{1.45472} \quad \text{(C)}
$$

11.16. First we calculate $p_1$ for $t = 1,2$.

$$
\begin{array}{l}
p_1 = 1 - q_1 = 0.90 \\
2p_1 = (1 - q_1)(1 - q_2) = (0.90)(0.95) = 0.855 \\
\end{array}
$$

By linear interpolation, $1.5p_1 = (0.5)(0.9 + 0.855) = 0.8775$.

The algebraic method splits the students into three groups: first year dropouts, second year (up to time 1.5) dropouts, and survivors. In each dropout group survival on the average is to the midpoint (0.5 years for the first group, 1.25 years for the second group) and survivors survive 1.5 years. Therefore

$$
\hat{c}_{1;\overline{1.5}} = 0.10(0.5) + (0.90 - 0.8775)(1.25) + 0.8775(1.5) = \boxed{1.394375} \quad \text{(D)}
$$

Alternatively, we could sum the two trapezoids making up the shaded area at the right.

$$
\begin{array}{l}
\hat{c}_{1;\overline{1.5}} = (1)(0.5)(1 + 0.9) + (0.5)(0.5)(0.90 + 0.8775) \\
= 0.95 + 0.444375 = \boxed{1.394375} \quad \text{(D)} \\
\end{array}
$$

![img-9.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p233-i0-img-9.jpeg)

11.17. Those who die survive 0.25 years on the average and survivors survive 0.5 years, so we have

$$
\begin{array}{l}
0.25_{0.5}q_x + 0.5 + 0.5_{0.5}p_x + 0.5 = \frac{5}{12} \\
0.25\left(\frac{0.5q_x}{1 - 0.5q_x}\right) + 0.5\left(\frac{1 - q_x}{1 - 0.5q_x}\right) = \frac{3}{12} \\
0.125q_x + 0.5 - 0.5q_x = \frac{5}{12} - \frac{5}{24}q_x \\
\frac{1}{2} - \frac{5}{12} = \left(- \frac{5}{24} + \frac{1}{2} - \frac{1}{8}\right)q_x \\
\frac{1}{12} = \frac{q_x}{6} \\
q_x = \boxed{\frac{1}{2}} \\
\end{array}
$$

Alternatively, complete life expectancy is the area of the trapezoid shown on the right, so

$$
\frac{5}{12} = 0.5(0.5)(1 + 0.5p_x + 0.5)
$$

Then $0.5p_x + 0.5 = \frac{2}{3}$, from which it follows

$$
\begin{array}{l}
\frac{2}{3} = \frac{1 - q_x}{1 - \frac{1}{2}q_x} \\
q_x = \boxed{\frac{1}{2}} \\
\end{array}
$$

![img-10.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p233-i1-img-10.jpeg)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 234 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

11.18. Survivors live 0.4 years and those who die live 0.2 years on the average, so

$$
0.396 = 0.4_{0.4} p_{55.2} + 0.2_{0.4} q_{55.2}
$$

Using the formula $_{0.4}q_{55.2} = 0.4q_{55} / (1 - 0.2q_{55})$ (equation (11.3)), we have

$$
0.4 \left(\frac{1 - 0.6q_{55}}{1 - 0.2q_{55}}\right) + 0.2 \left(\frac{0.4q_{55}}{1 - 0.2q_{55}}\right) = 0.396
$$

$$
0.4 - 0.24q_{55} + 0.08q_{55} = 0.396 - 0.0792q_{55}
$$

$$
0.0808q_{55} = 0.004
$$

$$
q_{55} = \frac{0.004}{0.0808} = 0.0495
$$

$$
\mu_{55.2} = \frac{q_{55}}{1 - 0.2q_{55}} = \frac{0.0495}{1 - 0.2(0.0495)} = \boxed{0.05}
$$

11.19. Since $d_x$ is constant for all $x$ and deaths are uniformly distributed within each year of age, mortality is uniform globally. We back out $\omega$ using equation (9.12), $\dot{e}_{x:\overline{m}} = {}_np_x(n) + {}_nq_x(n/2)$:

$$
10_{20}q_{20} + 20_{20}p_{20} = 18
$$

$$
10\left(\frac{20}{\omega - 20}\right) + 20\left(\frac{\omega - 40}{\omega - 20}\right) = 18
$$

$$
200 + 20\omega - 800 = 18\omega - 360
$$

$$
2\omega = 240
$$

$$
\omega = 120
$$

Alternatively, we can back out $\omega$ using the trapezoidal rule. Complete life expectancy is the area of the trapezoid shown to the right.

$$
\begin{array}{l}
\hat{e}_{20:\overline{201}} = 18 = (20)(0.5) \left(1 + \frac{\omega - 40}{\omega - 20}\right) \\
0.8 = \frac{\omega - 40}{\omega - 20} \\
\end{array}
$$

$$
\begin{array}{l}
0.8\omega - 16 = \omega - 40 \\
0.2\omega = 24 \\
\omega = 120 \\
\end{array}
$$

![img-11.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p234-i0-img-11.jpeg)

Once we have $\omega$, we compute

$$
30|10q_{30} = \frac{10}{\omega - 30} = \frac{10}{90} = \boxed{0.1111} \tag{A}
$$

11.20. We use equation (11.5) to obtain

$$
0.5 = \frac{q_x}{1 - 0.5q_x}
$$

$$
q_x = 0.4
$$

Then $\hat{e}_{45:\overline{11}} = 0.5(1 + (1 - 0.4)) = \boxed{0.8}$. (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 235 -->

EXERCISE SOLUTIONS FOR LESSON 11
213

11.21. According to the Standard Ultimate Life Table, $l_{30} = 99,727.30$, so we are looking for the age $x$ such that $l_x = 0.75(99,727.30) = 74,795.475$. This is between ages 80 and 81. Using linear interpolation, since $l_{80} = 75,657.20$ and $l_{81} = 73,186.30$, we have

$$
x = 80 + \frac{74,795.475}{75,657.20 - 73,186.30} = 80.3487
$$

This is 50.3487 years into the future. $\frac{3}{4}$ of the people collect 50,000. We need $50,000\left(\frac{3}{4}\right)\left(\frac{1}{1.12^{50.3487}}\right) = 124.73$ per person.

11.22. Under constant force, $s p_{x + t} = p_x^s$, so $p_x = \frac{1}{4} p_{x + 1/4}^4 = 0.98^4 = 0.922368$ and $q_x = 1 - 0.922368 = 0.077632$. Under uniform distribution of deaths,

$$
\begin{array}{l}
1/4 p_{x + 1/4} = 1 - \frac{(1/4) q_x}{1 - (1/4) q_x} \\
= 1 - \frac{(1/4) (0.077632)}{1 - (1/4) (0.077632)} \\
= 1 - 0.019792 = 0.980208 \quad \text{(D)}
\end{array}
$$

11.23. Under constant force, $s p_{x + t} = p_x^s$, so $p_x = 0.95^4 = 0.814506$, $q_x = 1 - 0.814506 = 0.185494$. Then under a uniform assumption,

$$
0.25 q_{x + 0.1} = \frac{0.25 q_x}{1 - 0.1 q_x} = \frac{(0.25) (0.185494)}{1 - 0.1 (0.185494)} = 0.047250 \quad \text{(B)}
$$

11.24. Using constant force, $\mu^A$ is a constant equal to $-\ln p_x = -\ln 0.75 = 0.287682$. Then

$$
\begin{array}{l}
\mu_{x + s}^B = \frac{q_x}{1 - s q_x} = 0.287682 \\
\frac{0.25}{1 - 0.25 s} = 0.287682 \\
0.2877 - 0.25 (0.287682) s = 0.25 \\
s = \frac{0.287682 - 0.25}{(0.25) (0.287682)} = 0.5239 \quad \text{(D)}
\end{array}
$$

11.25. We integrate $t p_x$ from 0 to 2. Between 0 and 1, $t p_x = e^{-t \mu_x}$.

$$
\int_0^1 e^{-t \mu_x} \, dt = \frac{1 - e^{-\mu_x}}{\mu_x} = 0.99
$$

Between 1 and 2, $t p_x = p_{x t - 1} p_{x + 1} = 0.98 e^{-(t - 1) \mu_{x + 1}}$.

$$
\int_1^2 e^{-(t - 1) \mu_{x + 1}} \, dt = \frac{1 - e^{-\mu_{x + 1}}}{\mu_{x + 1}} = 0.98
$$

So the answer is $0.99 + 0.98(0.98) = 1.9504$. (C)

11.26.

$$
\begin{array}{l}
\hat{e}_{80.4:0.81} = \hat{e}_{80.4:0.61} + 0.6 p_{80.4} \, \hat{e}_{81:0.21} \\
= \frac{\int_{0.4}^1 0.9^t \, dt}{0.9^{0.4}} + 0.9^{0.6} \int_0^{0.2} 0.8^t \, dt \\
= \frac{0.9^{0.6} - 1}{\ln 0.9} + (0.9^{0.6}) \frac{0.8^{0.2} - 1}{\ln 0.8} \\
= 0.581429 + (0.938740)(0.195603) = 0.765049
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 236 -->

11. SURVIVAL DISTRIBUTIONS: FRACTIONAL AGES

11.27. Under uniform distribution, the numbers of deaths in each half of the year are equal, so if 120 deaths occurred in the first half of $x = 96$, then 120 occurred in the second half, and $l_{97} = 480 - 120 = 360$. Then if $_{0.5}q_{97} = (360 - 288) / 360 = 0.2$, then $q_{97} = 2_{0.5}q_{97} = 0.4$, so $p_{97} = 0.6$. Under constant force, $_{1/2}p_{97} = p_{97}^{0.5} = \sqrt{0.6}$. The answer is $360\sqrt{0.6} = 278.8548$. (D)

11.28. Let $\mu$ be the force of mortality in year 1. Then $10\%$ survivorship means

$$
e^{-\mu - 3\mu} = 0.1
$$

$$
e^{-4\mu} = 0.1
$$

The probability of survival 21 months given survival 3 months is the probability of survival 9 months after month 3, or $e^{-(3/4)\mu}$, times the probability of survival another 9 months given survival 1 year, or $e^{-(3/4)3\mu}$, which multiplies to $e^{-3\mu} = (e^{-4\mu})^{3/4} = 0.1^{3/4} = 0.177828$, so the death probability is $1 - 0.177828 = \boxed{0.822172}$. (E)

11.29. The exact value is:

$$
F = {}_{10.5}p_0 = \exp \left(-\int_0^{10.5} \mu_x \, dx\right)
$$

$$
\begin{array}{l}
\int_0^{10.5} (80 - x)^{-0.5} \, dx = -2(80 - x)^{0.5} \Big|_{0}^{10.5} \\
= -2 \left(69.5^{0.5} - 80^{0.5}\right) = 1.215212 \\
{}_{10.5}p_0 = e^{-1.215212} = 0.296647 \\
\end{array}
$$

To calculate $S_0(10.5)$ with constant force interpolation between 10 and 11, we have $_{0.5}p_{10} = p_{10}^{0.5}$, and $_{10.5}p_0 = {}_{10}p_{0.5}p_{10}$, so

$$
\begin{array}{l}
\int_0^{10} (80 - x)^{-0.5} \, dx = -2 \left(70^{0.5} - 80^{0.5}\right) = 1.155343 \\
\int_{10}^{11} (80 - x)^{-0.5} \, dx = -2 \left(69^{0.5} - 70^{0.5}\right) = 0.119953 \\
G = {}_{10.5}p_0 = e^{-1.155343 - 0.5(0.119953)} = 0.296615 \\
\end{array}
$$

Then $F - G = 0.296647 - 0.296615 = \boxed{0.000032}$. (D)

## Quiz Solutions

11-1. Notice that $\mu_{50.4} = \frac{q_{50}}{1 - 0.4q_{50}}$ while $_{0.6}q_{50.4} = \frac{0.6q_{50}}{1 - 0.4q_{50}}$, so $_{0.6}q_{50.4} = 0.6(0.01) = \boxed{0.006}$

11-2. The algebraic method goes: those who die will survive 0.3 on the average, and those who survive will survive 0.6.

$$
\begin{array}{l}
_{0.6}q_{x+0.4} = \frac{0.6(0.1)}{1 - 0.4(0.1)} = \frac{6}{96} \\
_{0.6}p_{x+0.4} = 1 - \frac{6}{96} = \frac{90}{96} \\
\hat{e}_{x+0.4:\overline{0.6}} = \frac{6}{96}(0.3) + \frac{90}{96}(0.6) = \frac{55.8}{96} = \boxed{0.58125} \\
\end{array}
$$

The geometric method goes: we need the area of a trapezoid having height 1 at $x + 0.4$ and height $90/96$ at $x + 1$, where $90/96$ is $_{0.6}p_{x+0.4}$, as calculated above. The width of the trapezoid is 0.6. The answer is therefore $0.5(1 + 90/96)(0.6) = \boxed{0.58125}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 237 -->

QUIZ SOLUTIONS FOR LESSON 11
215

11-3. Batteries failing in month 1 survive an average of 0.5 month, those failing in month 2 survive an average of 1.5 months, and those failing in month 3 survive an average of 2.125 months (the average of 2 and 2.25). By linear interpolation, $2.25q_0 = 0.25(0.6) + 0.75(0.2) = 0.3$. So we have

$$
\begin{array}{l}
\hat {e} _ {0. 5} [ 9 8 ] = q _ {0} (0. 5) + _ {1 |} q _ {0} (1. 5) + _ {2 | 0. 2 5} q _ {0} (2. 1 2 5) + _ {2. 2 5} p _ {0} (2. 2 5) \\
= (0. 0 5) (0. 5) + (0. 2 0 - 0. 0 5) (1. 5) + (0. 3 - 0. 2) (2. 1 2 5) + 0. 7 0 (2. 2 5) = \boxed {2. 0 3 7 5}
\end{array}
$$

![img-12.jpeg](_assets/Lesson 11 - Survival Distributions - Fractional Ages/p237-i0-img-12.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 238 -->

^{}[]
