<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 18 Stop Loss Insurance -->



<!-- page 308 -->

# Section 18

## Stop Loss Insurance

The material in this section relates to “Loss Models”, Sections 9.3. Stop-loss insurance is not specifically listed in the FAM syllabus learning objectives, but Section 9.3 is in the readings.

The suggested time for this section is 2 hours.

When a deductible is applied to aggregate losses (not individual losses), the insurance payment will be the aggregate loss in excess of the deductible. If aggregate losses are $S$ for a period, and the deductible for the period is $d$, then the stop-loss insurance payment is

$$
Max\{S - d, 0\} = (S - d)_+ = S - (S \wedge d) = \begin{cases} 0 &amp; \text{if } S \leq d \\ S - d &amp; \text{if } S > d \end{cases} \tag{18.1}
$$

This is algebraically identical to ordinary deductible covered in Section 11 of this study guide.

The expected value of stop-loss insurance paid is the net stop-loss premium, which is equal to $E[(S - d)_+]$. This can be formulated various ways.

$$
E[(S - d)_+] = \int_{d}^{\infty} (y - d) \times f_S(y) \, dy \text{ if } S \text{ is continuous}, \tag{18.2}
$$

$$
\text{or} \quad \sum_{k=d+1}^{\infty} (k - d) \times f_S(k) \text{ if } S \text{ is discrete and integer valued} \tag{18.3}
$$

We also have the formulations $E[(S - d)_+] = E[S] - E[S \wedge d] = \int_{d}^{\infty} [1 - F_S(x)] \, dx$. \tag{18.4}

Equation 18.4 is valid for any non-negative distribution of $S$, continuous or discrete. For most exam questions, the formulation $E[(S - d)_+] = E[S] - E[S \wedge d]$ is usually quite efficient to use.

Insurance with a deductible was considered earlier in Section 11 of this study guide, and we are considering the same idea here, except that the random variable to which the deductible is applied is the aggregate loss $S$.

The following illustration will provide some insight into the mechanics of applying a deductible to a loss. Suppose that $S$ has the following discrete distribution:

|  y: | 0 | 1 | 2 | 4 | 6.5 | 8  |
| --- | --- | --- | --- | --- | --- | --- |
|  f_{S}(y): | .1 | .3 | .2 | .1 | .2 | .1  |
|  F_{S}(y): | .1 | .4 | .6 | .7 | .9 | 1.0  |
|  1 - F_{S}(y): | .9 | .6 | .4 | .3 | .1 | 0  |

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 309 -->

Section 18 Stop Loss Insurance

The mean of $S$ can be found from

$$
E [ S ] = \sum_ {\text {all } y} y \times f _ {S} (y) = (0) (. 1) + (1) (. 3) + (2) (. 2) + (4) (. 1) + (6. 5) (. 2) + (8) (. 1) = 3. 2.
$$

The mean is also equal to $E[S] = \int_0^\infty [1 - F_S(s)]ds$. In the case that $S$ has a discrete distribution, the distribution function and its complement are step-functions.

The graph of $F_{S}(s)$ described above is in Figure 18.1.

![img-0.jpeg](_assets/Section 18 Stop Loss Insurance/p309-i0-img-0.jpeg)
Figure 18.1

Note that $F_{S}(8) = 1$ and $F_{S}(y) = 1$ for $y \geq 8$.

The graph of the function $1 - F_{S}(s)$ is given below in Figure 18.2.

![img-1.jpeg](_assets/Section 18 Stop Loss Insurance/p309-i1-img-1.jpeg)
Figure 18.2

Note that $1 - F_{S}(8) = 0$.

Therefore, in this case $E[S] = \int_0^\infty [1 - F_S(s)]ds = \int_0^8 [1 - F_S(s)]ds$.

Since $1 - F_{S}(s)$ is a step function, $\int_0^8 [1 - F_S(s)]ds$ is the area under the curve, which becomes the area of a series of rectangles, which is the area of the shaded region in Figure 18.2:

$$
\int_ {0} ^ {8} [ 1 - F _ {S} (s) ] d s = (1) (. 9) + (1) (. 6) + (2) (. 4) + (2. 5) (. 3) + (1. 5) (. 1) = 3. 2.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 310 -->

Section 18 Stop Loss Insurance
295

Suppose that we wish to apply a deductible of $d = 1$ to create the stop loss insurance $(S - 1)_+$ for this example. We can find $E[(S - 1)_+]$ from $E[(S - 1)_+] = E[S] - E[S \wedge 1]$, where

$$
S \wedge 1 = \left\{ \begin{array}{l l} S &amp; \text{if } S < 1 \\ 1 &amp; \text{if } S \geq 1 \end{array} \right. = \left\{ \begin{array}{l l} 0 &amp; \text{if } S = 0, f_S(0) = .1 \\ 1 &amp; \text{if } S \geq 1, P[S \geq 1] = .9 \end{array} \right..
$$

Then, $E[S \wedge 1] = 0 \times f_S(0) + 1 \times P[S > 1] = .9$, and

$$
E[(S - 1)_+] = E[S] - E[S \wedge 1] = 3.2 - .9 = 2.3.
$$

We can also use the relation $E[(S - d)_+] = \int_d^\infty [1 - F_S(y)] dy$.

With a deductible of 1, this becomes $E[(S - 1)_+] = \int_1^\theta [1 - F_S(y)] dy$. The integral is the area of the following region in Figure 18.3 (the region to the "right" of 1), again a series of rectangles.

![img-2.jpeg](_assets/Section 18 Stop Loss Insurance/p310-i0-img-2.jpeg)
Figure 18.3

$$
E[(S - 1)_+] = \int_1^\theta [1 - F_S(y)] dy = (1)(.6) + (2)(.4) + (2.5)(.3) + (1.5)(.1) = 2.3.
$$

Notice that

$$
E[(S - 1)_+] = \int_1^\theta [1 - F_S(y)] dy = \int_0^\theta [1 - F_S(y)] dy - \int_0^1 [1 - F_S(y)] dy = E[S] - [1 - F_S(0)].
$$

This is true because $1 - F_S(y) = 1 - F_S(0) = .9$ is constant for $0 \leq y < 1$, so the area of the unshaded rectangle in Figure 18.3 is $[1 - F_S(0)] \times 1 = .9$.

From the graphical point of view, $E[(S - 1)_+]$ is found by subtracting the area of that first rectangle (the unshaded rectangle) on the left of Figure 18.3 from the full area under the step function.

Now suppose that we wish to apply a deductible of $d = 2$ to create the stop loss insurance $(S - 2)_+$ for this example. Again, to find $E[(S - 2)_+]$ we can use the relationship

$$
E[(S - 2)_+] = E[S] - E[S \wedge 2], \text{ where } S \wedge 2 = \left\{ \begin{array}{l l} 0 &amp; S = 0, f_S(0) = .1 \\ 1 &amp; S = 1, f_S(1) = .3 \\ 2 &amp; S \geq 2, P[S \geq 2] = .6 \end{array} \right..
$$

Then $E[S \wedge 2] = (0)(.1) + (1)(.3) + (2)(.6) = 1.5$, and $E[(S - 2)_+] = 3.2 - 1.5 = 1.7$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 311 -->

Section 18 Stop Loss Insurance

We can also use the relation $E[(S - 2)_+] = \int_2^\infty [1 - F_S(x)]dx$. In this case, this becomes $E[(S - 2)_+] = \int_2^8 [1 - F_S(x)]dx$. The integral is the area of the shaded region in Figure 18.4.

$$
E \left[ (S - 2) _ {+} \right] = \int_ {2} ^ {8} [ 1 - F _ {S} (x) ] d x = (2) (. 4) + (2. 5) (. 3) + (1. 5) (. 1) = 1. 7.
$$

Notice that $E[(S - 2)_+] = \int_2^8 [1 - F_S(x)]dx = \int_1^8 [1 - F_S(x)]dx - \int_1^2 [1 - F_S(x)]dx$

$$
= E \left[ (S - 1) _ {+} \right] - \left[ 1 - F _ {S} (1) \right] = 2. 3 - . 6 = 1. 7.
$$

This is true because $1 - F_{S}(x) = 1 - F_{S}(1) = .6$ is constant for $1 \leq x < 2$.

![img-3.jpeg](_assets/Section 18 Stop Loss Insurance/p311-i0-img-3.jpeg)
Figure 18.4

We see that the stop-loss premium with deductible 2 is the full area under the step function $1 - F_{S}(s)$ minus the area under the rectangles to the left of 2. We see that

$$
\begin{array}{l} E \left[ (S - 2) _ {+} \right] = \int_ {2} ^ {8} = \int_ {0} ^ {8} - \int_ {0} ^ {2} = \int_ {0} ^ {8} - \int_ {0} ^ {1} - \int_ {1} ^ {2} \\ = E [ S ] - \left[ 1 - F _ {S} (0) \right] - \left[ 1 - F _ {S} (1) \right] = E \left[ (S - 1) _ {+} \right] - \left[ 1 - F _ {S} (1) \right] \\ \end{array}
$$

Now suppose that we wish to apply a deductible of $d = 4$ to create the stop loss insurance $(S - 4)_+$ for this example. Again, to find $E[(S - 4)_+]$ we can use the relationship

$$
E \left[ (S - 4) _ {+} \right] = E [ S ] - E [ S \wedge 4 ], \text { where } S \wedge 4 = \left\{ \begin{array}{l l} 0 &amp; S = 0, f _ {S} (0) = . 1 \\ 1 &amp; S = 1, f _ {S} (1) = . 3 \\ 2 &amp; S = 2, f _ {S} (2) = . 2 \\ 4 &amp; S \geq 4, P [ S \geq 2 ] = . 4 \end{array} \right.
$$

Then $E[S \wedge 4] = (0)(.1) + (1)(.3) + (2)(.2) + (4)(.4) = 2.3$, and $E[(S - 2)_+] = 3.2 - 2.3 = 0.9$.

Again we can formulate

$$
\begin{array}{l} E \left[ (S - 4) _ {+} \right] = \int_ {4} ^ {8} = \int_ {0} ^ {8} - \int_ {0} ^ {4} = \int_ {0} ^ {8} - \int_ {0} ^ {1} - \int_ {1} ^ {2} - \int_ {2} ^ {4} \\ = E [ S ] - \left[ 1 - F _ {S} (0) \right] - \left[ 1 - F _ {S} (1) \right] - 2 \times \left[ 1 - F _ {S} (2) \right] \\ = E \left[ (S - 1) _ {+} \right] - \left[ 1 - F _ {S} (1) \right] - 2 \times \left[ 1 - F _ {S} (2) \right] = E \left[ (S - 2) _ {+} \right] - 2 \times \left[ 1 - F _ {S} (2) \right] \\ = 1. 7 - 2 \times . 4 = . 9. \\ \end{array}
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 312 -->

Section 18 Stop Loss Insurance
297

Note that this time we subtract the area of a rectangle with a height of $1 - F_S(2)$ and a base of 2.

![img-4.jpeg](_assets/Section 18 Stop Loss Insurance/p312-i0-img-4.jpeg)
Figure 18.5

Now suppose that we wish to apply a deductible of $d = 2.5$ to create the stop loss insurance $(S - 2.5)_+$ for this example. We can use $E[(S - 2.5)_+] = E[S] - E[S \wedge 2.5]$, and $E[S \wedge 2.5] = (0)(.1) + (1)(.3) + (2)(.2) + (2.5)(.4) = 1.7$, so that $E[(S - 2.5)_+] = 3.2 - 1.7 = 1.5$.

We can also use the relation $E[(S - 2.5)_+] = \int_{2.5}^{\infty}[1 - F_S(x)]dx$. In this case, this becomes $E[(S - 2.5)_+] = \int_{2.5}^{8}[1 - F_S(x)]dx$. The integral is the area of the following shaded region, again a series of rectangles, but one of the rectangles is a part of the rectangle whose base runs from $x = 2$ to $x = 4$.

![img-5.jpeg](_assets/Section 18 Stop Loss Insurance/p312-i1-img-5.jpeg)
Figure 18.6

$$
E[(S - 2.5)_+] = \int_{2.5}^{8}[1 - F_S(x)]dx = (1.5)(.4) + (2.5)(.3) + (1.5)(.1) = 1.5.
$$

Notice that $E[(S - 2.5)_+] = \int_{2.5}^{8}[1 - F_S(x)]dx = \int_{2}^{8}[1 - F_S(x)]dx - \int_{2}^{2.5}[1 - F_S(x)]dx$

$$
= E[(S - 2)_+] - (.5)(1 - F_S(2)).
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 313 -->

Section 18 Stop Loss Insurance

This is true because $1 - F_{S}(x) = 1 - F_{S}(2) = .4$ is constant for $2 \leq x < 4$.

The general point being made by the example above using the graphical approach can be described in the following way. Suppose that $S$ has a discrete distribution, and suppose that $a$ and $b$ are two successive values of $S$ (so that $a < b$, and there are no values of $S$ between $a$ and $b$). Since $S$ has a discrete distribution, $F_{S}(x)$ is a step function which steps up at each successive point of probability of $S$. Then for any number $x$ between $a$ and $b$ (actually, for $a \leq x < b$), we have $F_{S}(x) = F_{S}(a)$ since the next step after $a$ is at $b$ and there is no probability between $a$ and $b$. This can be seen in the following diagram.

![img-6.jpeg](_assets/Section 18 Stop Loss Insurance/p313-i0-img-6.jpeg)

Therefore, it is also true that if $a \leq x < b$ then $1 - F_{S}(x) = 1 - F_{S}(a)$.

Now suppose that $d$ is a deductible such that $a \leq d \leq b$, and suppose we know the expected stop loss payment when the deductible is $a$ (that is, we know $E[(S - a)_+]$).

We wish to find $E[(S - d)_{+}]$. We use the relationship

$$
E \left[ (S - d) _ {+} \right] = \int_ {d} ^ {\infty} [ 1 - F _ {S} (x) ] d x.
$$

This can be written in the form

$$
E [ (S - d) _ {+} ] = \int_ {d} ^ {\infty} [ 1 - F _ {S} (x) ] d x = \int_ {a} ^ {\infty} [ 1 - F _ {S} (x) ] d x - \int_ {a} ^ {d} [ 1 - F _ {S} (x) ] d x. \tag {18.5}
$$

We assume that we know that $E[(S - a)_{+}] = \int_{a}^{\infty}[1 - F_{S}(x)]dx$.

Also, since $1 - F_{S}(x) = 1 - F_{S}(a)$ for $a \leq x < b$, we have

$$
\int_ {a} ^ {d} [ 1 - F _ {S} (x) ] d x = \int_ {a} ^ {d} [ 1 - F _ {S} (a) ] d x = (d - a) \times [ 1 - F _ {S} (a) ]
$$

(this is the integral of a constant over the interval from $a$ to $d$). Therefore,

$$
E [ (S - d) _ {+} ] = E [ (S - a) _ {+} ] - (d - a) \times [ 1 - F _ {S} (a) ]. \tag {18.6}
$$

This relationship is valid for any $d$ between the successive probability points $a$ and $b$.

In particular, $E[(S - b)_{+}] = E[(S - a)_{+}] - (b - a)[1 - F_{S}(a)]$ if $a$ and $b$ are successive points of probability for $S$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 314 -->

Section 18 Stop Loss Insurance
299

The most typical illustration of this relationship occurs when $S$ is integer-valued. If that is so, then for successive integer deductibles we have

$$
E[(S - 1)_+] = E[S] - [1 - F_S(0)], \tag{18.7}
$$

$$
E[(S - 2)_+] = E[(S - 1)_+] - [1 - F_S(1)], \dots \tag{18.8}
$$

$$
E[[S - (d + 1)]_+] = E[(S - d)_+] - [1 - F_S(d)], \text{ for any integer } d \geq 0 \tag{18.9}
$$

This has come up regularly on past exams.

Some additional properties of stop-loss insurance are as follows.

(i) If $S$ is continuous for $S > 0$, then $E[(S - d)_+] = \int_{d}^{\infty}(x - d) \times f_S(x) \, dx$.

(ii) If $S$ is discrete, then $E[(S - d)_+] = \sum_{x > d} (x - d) \times f_S(x)$.

(iii) If $P[a < S < b] = 0$ and $a \leq d \leq b$, then

$$
\begin{array}{l}
E[(S - d)_+] = E[(S - a)_+] - (d - a)[1 - F_S(a)] \\
= \frac{b - d}{b - a} \times E[(S - a)_+] + \frac{d - a}{b - a} \times E[(S - b)_+].
\end{array}
$$

This is linear interpolation between the deductibles of $a$ and $b$, and it is valid if $S$ cannot assume values (has no density) between $a$ and $b$.

(iv) If $a < b$, then

$$
(S - a)_+ - (S - b)_+ = \begin{cases}
0 &amp; \text{if } S \leq a \\
S - a &amp; \text{if } a < S \leq b \\
b - a &amp; \text{if } S > b
\end{cases}
$$

The maximum paid under this modified stop-loss arrangement is $b - a$.

This is a combination of maximum covered loss $b$ and policy deductible $a$ that was considered in Section 15 of the study guide.

Example 18.1. For aggregate claims, $S$, you are given:

(i) $S$ can assume values that are multiples of 10

(ii) $E[(S - 10)_+] = 0.6$

(iii) $E[(S - 20)_+] = 0.2$

Find $F_S(10)$.

Solution.

Since $S = 10$ and $S = 20$ are successive points of probability,

$$
\begin{array}{l}
E([S - (20)]_+) = E[(S - 10)_+] - 10 \times [1 - F_S(10)] \\
\rightarrow .2 = .6 - (10)[1 - F_S(10)] \rightarrow F_S(10) = .96.
\end{array}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 315 -->

300
Section 18 Stop Loss Insurance

Example 18.2. Under a stop-loss insurance arrangement, the insurance amount paid is 80% of the excess of aggregate claims above 20, subject to a maximum payment of 5. All claim amounts are non-negative integers. You are given:

|  Deductible: | 16 | 20 | 24 | 25 | 26 | 27  |
| --- | --- | --- | --- | --- | --- | --- |
|  Net stop-loss premium: | 3.89 | 3.33 | 2.84 | 2.75 | 2.69 | 2.65  |

Determine the expected amount paid by the insurer.

## Solution.

The maximum payment is triggered if 80% of claims above 20 is 5, or equivalently, if aggregate claims is above 26.25 (for then the excess over 20 is 6.25 or more, and 80% of 6.25 is 5). The payment made by the insurer can be expressed as

$$.8 \times [(S - 20)_+ - (S - 26.25)_+]$$

and the expected amount paid by the insurer will be

$$.8 \times (E[(S - 20)_+] - E[(S - 26.25)_+])$$

. We are given $E[(S - 20)_+] = 3.33$.

Since all claim amounts are integer-valued, $P[26 < S < 27] = 0$ (S must be an integer).

Using the linear interpolation relationship (iii) above,

$$
\begin{aligned}
E[(S - 26.25)_+] &amp;= \frac{27 - 26.25}{27 - 26} \times E[(S - 26)_+] + \frac{26.25 - 26}{27 - 26} \times E[(S - 27)_+] \\
&amp;= (.75)(2.69) + (.25)(2.65) = 2.68.
\end{aligned}
$$

The expected amount paid by the insurer is $$.8 \times (3.33 - 2.68) = .52$$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 316 -->

Section 18 Problem Set
301

# Section 18 Problem Set

## Stop Loss Insurance

1. ☐ Annual aggregate losses $S$ follow a compound distribution with annual frequency $N$ and severity $X$ (the usual assumption of independence of $N$ and the $X$'s applies). The probability function of $N$ is uniform on the integers from 0 to 4. $X$ has a uniform distribution on the integers from 1 to 5. Annual stop loss insurance on aggregate losses has a deductible of 2. The insurer collects a premium equal to the sum of the mean and standard deviation of the stop loss. Find the stop loss premium.

2. ☐ An aggregate claim distribution has the following characteristics:

$$
P[S = i] = \frac{1}{6} \quad \text{for } i = 1, 2, \dots, 6.
$$

A stop-loss insurance with deductible amount $d$ has an expected insurance payment of 1.5. Find $d$.

(A) 1.75
(B) 2.00
(C) 2.25
(D) 2.50
(E) 2.75

3. ☐ For aggregate claims, $S$. you are given:

(i) $S$ takes on only positive integer values;
(ii) $E[S] = \frac{5}{3}$;
(iii) $E[(S - 2)_+] = \frac{1}{6}$;
(iv) $E[(S - 3)_+] = 0$.

Determine $f_S(1)$.

4. ☐ Aggregate claims have a compound Poisson distribution with

$$
\lambda = 4, \quad f_X(1) = \frac{3}{4}, \quad f_X(2) = \frac{1}{4}.
$$

Determine $E[(S - 2)_+]$.

(A) 3.05
(B) 3.07
(C) 3.09
(D) 3.11
(E) 3.13

5. ☐ For an aggregate claim distribution $S$, the amount paid by a reinsurance policy is the following random variable:

$$
I = \begin{cases}
0 &amp; \text{if } S < 100 \\
S - 100 &amp; \text{if } 100 \leq S < 200 \\
.5S &amp; \text{if } 200 \leq S < 500 \\
250 &amp; \text{if } S \geq 500
\end{cases}
$$

Which of the following correctly expresses $E[I]$ in terms of stop-loss expectations?

(A) $E[(S - 100)_+] - E[(S - 200)_+] - E[(S - 500)_+]$
(B) $E[(S - 100)_+] - .5E[(S - 200)_+] - E[(S - 500)_+]$
(C) $E[(S - 100)_+] - E[(S - 200)_+] - .5E[(S - 500)_+]$
(D) $E[(S - 100)_+] - .5E[(S - 200)_+] - .5E[(S - 500)_+]$
(E) $E[(S - 100)_+] - .25E[(S - 200)_+] - .25E[(S - 500)_+]$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 317 -->

302
Section 18 Stop Loss Insurance

6. ☑ For a certain company, losses follow a Poisson frequency distribution with mean 2 per year, and the amount of a loss is 1, 2, or 3, each with probability 1/3. Loss amounts are independent of the number of losses, and of each other. An insurance policy covers all losses in a year, subject to an annual aggregate deductible of 2. Calculate the expected claim payments for this insurance policy.

(A) 2.00
(B) 2.36
(C) 2.45
(D) 2.81
(E) 2.96

7. ☑ Prescription drug losses, S, are modeled assuming the number of claims has a geometric distribution with mean 4, and the amount of each prescription is 40. Calculate $E[(S - 100)_+]$.

(A) 60
(B) 82
(C) 92
(D) 114
(E) 146

8. ☑ WidgetsRUs owns two factories. It buys insurance to protect itself against major repair costs. Profit equals revenues, less the sum of insurance premiums, retained major repair costs, and all other expenses. WidgetsRUs will pay a dividend equal to the profit, if it is positive. You are given:

(i) Combined revenue for the two factories is 3.
(ii) Major repair costs at the factories are independent.
(iii) The distribution of major repair costs for each factory is

|  k | 0 | 1 | 2 | 3  |
| --- | --- | --- | --- | --- |
|  Prob(k) | 0.4 | 0.3 | 0.2 | 0.1  |

(iv) At each factory, the insurance policy pays the major repair costs in excess of that factory's ordinary deductible of 1. The insurance premium is 110% of the expected claims.
(v) All other expenses are 15% of revenues.

Calculate the expected dividend.

(A) 0.43
(B) 0.47
(C) 0.51
(D) 0.55
(E) 0.59

9. ☑ For a stop-loss insurance on a three person group:

(i) Loss amounts are independent.
(ii) The distribution of loss amount for each person is:

|  Loss Amount | 0 | 1 | 2 | 3  |
| --- | --- | --- | --- | --- |
|  Probability | 0.4 | 0.3 | 0.2 | 0.1  |

(iii) The stop-loss insurance has a deductible of 1 for the group.

Calculate the net stop-loss premium.

(A) 2.00
(B) 2.03
(C) 2.06
(D) 2.09
(E) 2.12

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 318 -->

Section 18 Problem Set
303

10. ☑ For a collective risk model:
(i) The number of losses has a Poisson distribution with $\lambda = 2$.
(ii) The common distribution of the individual losses is:

|  x | 1 | 2  |
| --- | --- | --- |
|  $f_X(x)$ | 0.6 | 0.4  |

An insurance covers aggregate losses subject to a deductible of 3. Calculate the expected aggregate payments of the insurance.

(A) 0.74
(B) 0.79
(C) 0.84
(D) 0.89
(E) 0.94

11. ☑ In a given week, the number of projects that require you to work overtime has a geometric distribution with $\beta = 2$. For each project, the distribution of the number of overtime hours in the week is the following:

|  x | 5 | 10 | 20  |
| --- | --- | --- | --- |
|  $f_X(x)$ | 0.2 | 0.3 | 0.5  |

The number of projects and the number of overtime hours are independent. You will get paid for overtime hours in excess of 15 hours in the week. Calculate the expected number of overtime hours for which you will get paid in the week.

(A) 18.5
(B) 18.8
(C) 22.1
(D) 26.2
(E) 28.0

12. ☑ A compound Poisson claim distribution has $\lambda = 5$ and individual claims amounts distributed as follows:

|  x | 5 | k | where $k > 5$  |
| --- | --- | --- | --- |
|  $f_X(x)$ | 0.6 | 0.4 |   |

The expected cost of an aggregate stop-loss insurance subject to a deductible of 5 is 28.03.

(A) 6
(B) 7
(C) 8
(D) 9
(E) 10

13. ☑ A compound Poisson random variable $S$, has a Poisson mean of 1 for the number of claims per period. The severity random variable $X$ is uniform on the integers 1 and 2. Actuary A constructs $S^{(A)}$, the compound random variable that results if $X$ is replaced by $X \wedge 1$ (limit of 1 applied to each $X$). Actuary B constructs $S^{(B)} = S \wedge u$, where $u$ is chosen so that $E[S^{(A)}] = E[S^{(B)}]$. Determine $Var[S^{(B)}]/Var[S^{(A)}]$.

(A) Less than .25
(B) At least .25, but less than .50
(C) At least .50, but less than .75
(D) At least .75, but less than 1.00
(E) At least 1.00

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 319 -->

304

Section 18 Stop Loss Insurance

14. ☐ A an aggregate claim amount random variable $S$ can only assume non-negative integer values.

For integer $d \geq 0$, a reinsurer offers an “all-or-nothing” reinsurance that pays

$$
J_d = \begin{cases} 0 &amp; S \leq d \\ S &amp; S > d \end{cases}
$$

Which of the following is a correct expression for $E[J_{d+1}]-E[J_d]$?

(A) $-d \times P[S = d]$

(B) $d \times P[S = d]$

(C) $-(d + 1) \times P[S = d + 1]$

(D) $(d + 1) \times P[S = d + 1]$

(E) $P[S = d]$

15. ☐ A compound Poisson claim distribution $S$ has Poisson parameter $\lambda = 2$ and severity distribution

$$
X = \begin{cases} 1 &amp; \text{prob. .4} \\ 2 &amp; \text{prob. .2} \\ 3 &amp; \text{prob. .4} \end{cases}
$$

Stop loss insurance with a deductible of 2 is applied to $S$. Find $E[(S - 2)_+]$.

(A) $2.8e^{-2}$

(B) $1 + 2.8e^{-2}$

(C) $2 + 2.8e^{-2}$

(D) $4 - 2.8e^{-2}$

(E) $5 - 2.8e^{-2}$

16. ☐ An aggregate claims random variable $S$ has a compound distribution for which the frequency has a geometric distribution, and the severity distribution is

$$
X = \begin{cases} 1 &amp; \text{prob. } q \\ 2 &amp; \text{prob. } 1 - q \end{cases}
$$

The mean of $S$ is 2.55 and the stop loss premium with a deductible of 1 is 1.95.

Find the stop loss premium with a deductible of 2.

(A) Less than 1.0

(B) At least 1.0, but less than 1.1

(C) At least 1.1, but less than 1.2

(D) At least 1.2, but less than 1.3

(E) At least 1.3

17. ☐ Under a stop-loss insurance arrangement, the insurer pays the aggregate loss in excess of 1.5. The aggregate loss has a compound distribution in which the frequency is a zero-modified Poisson random variable with $\lambda = 1$ and $p_0^{Mod} = 0.5$. The severity random variable is $X = 1 + Y$, where $Y$ has a binomial distribution with $m = 2$ and $q = 0.5$.

Determine the expected insurance payment.

(A) Less than 0.75

(B) At least 0.75, but less than 0.85

(C) At least 0.85, but less than 0.95

(D) At least 0.95, but less than 1.05

(E) At least 1.05

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 320 -->

Section 18 Problem Set Solutions
305

# Section 18 Problem Set Solutions

1.  $E[N] = 2, Var[N] = 2, E[X] = 3, Var[X] = 2.$

$$
E [ S ] = E [ N ] \times E [ X ] = 6.
$$

The stop loss insurance pays $(S - 2)_{+} = S - (S\wedge 2)$

$$
E [ S \wedge 2 ] = P [ S = 1 ] + 2 P [ S > 1 ].
$$

$$
P [ S = 0 ] = P (N = 0) = .2, P [ S = 1 ] = P [ N = 1 ] \times P [ X = 1 ] = (.2)(.2) = .04.
$$

$$
P [ S > 1 ] = 1 - .2 - .04 = .76.
$$

$$
E [ S \wedge 2 ] = .04 + 2(.76) = 1.56.
$$

$$
E [ (S - 2) _ {+} ] = 6 - 1.56 = 4.44.
$$

$$
E [ (S - 2) _ {+} ^ {2} ] = E [ S ^ {2} ] - E [ (S \wedge 2) ^ {2} ] - 2 (2) [ E (S) - E (S \wedge 2) ].
$$

$$
V a r [ S ] = E [ N ] \times V a r [ X ] + V a r [ N ] \times (E [ X ]) ^ {2} = 2 2 = E [ S ^ {2} ] - (E [ S ]) ^ {2}.
$$

$$
E [ S ^ {2} ] = 2 2 + 3 6 = 5 8.
$$

$$
E [ (S \wedge 2) ^ {2} ] = P (S = 1) + 4 P (S > 1) = .04 + 4(.76) = 3.08.
$$

$$
E [ (S - 2) _ {+} ^ {2} ] = 5 8 - 3.08 - 4 (6 - 1.56) = 37.16.
$$

$$
V a r [ (S - 2) _ {+} ] = 37.16 - (4.44) ^ {2} = 17.45.
$$

The premium for the stop loss insurance is $4.44 + \sqrt{17.45} = 8.62$.

2. If $d < 2$ then

$$
E [ (S - d) _ {+} ] = [ (2 - d) + (3 - d) + (4 - d) + (5 - d) + (6 - d) ] \times \frac {1}{6} = 1.5 \rightarrow d = 2.2,
$$

which contradicts the assumption that $d < 2$. If $2 \leq d < 3$, then

$$
E [ (S - d) _ {+} ] = [ (3 - d) + (4 - d) + (5 - d) + (6 - d) ] \times \frac {1}{6} = 1.5 \rightarrow d = 2.25.
$$

3. From (iv) it follows that $P[S \geq 4] = 0$, so that $S$ has probability only at $x = 1,2,3$, so that $f_{S}(1) + f_{S}(2) + f_{S}(3) = 1$.

From (ii) we get $E[S] = \sum_{k=1}^{3} k \times f_S(k) = f_S(1) + 2f_S(2) + 3f_S(3) = \frac{5}{3}$.

From (iii) we get $E[(S - 2)_+] = \sum_{k=3}^{3} (k - 2) \times f_S(k) = f_S(3) = \frac{1}{6}$.

From the three equations, we can solve for $f_{S}(1)$, which is $\frac{1}{2}$.

Actually, we do not need (iv). From (i) we have $S \geq 1$, so that $f_{S}(0) = 0$.

Then $E[(S - 1)_{+}] = E[S] - [1 - F_{S}(0)] = \frac{5}{3} - 1 = \frac{2}{3}$.

Then $\frac{1}{6} = E[(S - 2)_+] = E[(S - 1)_+] - [1 - F_S(1)] = \frac{2}{3} - [1 - F_S(1)] \to F_S(1) = \frac{1}{2}$.

But $\frac{1}{2} = F_S(1) = f_S(0) + f_S(1) = 0 + f_S(1)$.

4. When $S$ is integer valued, then for any integer $d \geq 0$ we have

$$
E [ (S - d - 1) _ {+} ] = E [ (S - d) _ {+} ] - [ 1 - F _ {S} (d) ].
$$

$$
(S - 0) _ {+} = S \rightarrow E [ (S - 0) _ {+} ] = E [ S ] = \lambda E [ X ] = 4 \times \frac {5}{4} = 5
$$

$$
F _ {S} (0) = f _ {S} (0) = P [ N = 0 ] = e ^ {- \lambda} = e ^ {- 4} = . 0 1 8 3
$$

$$
\rightarrow E [ (S - 1) _ {+} ] = E [ (S - 0) _ {+} ] - [ 1 - F _ {S} (0) ] = 5 - (1 - . 0 1 8 3) = 4. 0 1 8 3
$$

$$
F _ {S} (1) = F _ {S} (0) + f _ {S} (1). f _ {S} (1) = f _ {X} (1) \times P [ N = 1 ] = \frac {3}{4} \times e ^ {- 4} \times \frac {4}{1} = . 0 5 4 9
$$

$$
\rightarrow F _ {S} (1) = . 0 1 8 3 +. 0 5 4 9 = . 0 7 3 2.
$$

Then $E[(S - 2)_+] = E[(S - 1)_+] - [1 - F_S(1)] = 4.0183 - (1 - .0732) = 3.0915$.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 321 -->

Section 18 Stop Loss Insurance

5. $I$ is the same as $(S - 100)_+$ for $0 \leq S < 200$. Since $(S - 200)_+$ pays $S - 200$ for $S > 200$, we see that $.5(S - 200)_+$ pays $.5S - 100$ for $S > 200$.

Thus, $(S - 100)_+ - .5(S - 200)_+$ pays $S - 100$ for $100 \leq S \leq 200$, and pays

$S - 100 - (.5S - 100) = .5S$ for $S > 200$. To limit the reinsurance coverage to a maximum of $250 = (.5)(500)$, note that $.5(S - 500)_+$ pays $.5S - 250$ for $S > 500$.

Thus, $(S - 100)_+ - .5(S - 200)_+ - .5(S - 500)_+$ pays $.5S - (.5S - 250) = 250$ for $S > 500$.

Answer D

6. We wish to find $E[(S - 2)_+] = E[S] - E[S \wedge 2] = E[S] - [f(1) + 2(1 - F(1))]$.

Since the claim amounts are integers, $S$ is also an integer.

$P[X = 1] = P[X = 2] = P[X = 3] = \frac{1}{3}$. $E[S] = E[N] \times E[X] = (2)(2) = 4$.

$f_S(0) = P[S = 0] = P[N = 0] = e^{-2} = .1353$.

$f_S(1) = P[S = 1] = P[N = 1] \times P[X = 1] = e^{-2} \times 2 \times \frac{1}{3} = 0.0902$.

$F_S(1) = f_S(0) + f_S(1) = 0.2255$

$\rightarrow E[(S - 2)_+] = 4 - [.0902 + 2(1 - .1353 - .0902)] = 2.36$.

Answer B

7. $E[(S - 100)_+] = E[S] - E[S \wedge 100] = E[S] - 40f(40) - 80f(80) - 100[1 - F(80)]$

$$
= 160 - 40 \left(\frac{4}{25}\right) - 80 \left(\frac{16}{125}\right) - 100 \left[1 - \frac{1}{5} - \frac{4}{25} - \frac{16}{125}\right] = 92.16.
$$

Answer C

8. Expected dividend=Revenue -Insurance Payments -Expected retained costs. Revenue= 3

Expected major repair cost per factory $= (1)(.3) + (2)(.2) + (3)(.1) = 1$

Expected retained major repair cost per factory $= .3 + .2 + .1 = .6$

Expected reinsurance payment per factory $= 1 - .6 = .4$

Insurance premium per factory $= (1.1)(.4) = .44$

Insurance payments for both factories $= 2(.44) = .88$

Revenue-Insurance Payments-Other Costs $= 3 - .88 - .45 = 1.67$

Dividend=Revenue -Insurance Payments-Retained Costs (if $\geq 0$)

|  Fac. 1 Claim | Fac. 2 Claim | Retained Claim | Dividend | Prob.  |
| --- | --- | --- | --- | --- |
|  0 | 0 | 0 | 1.67 | .16  |
|  0 | ≥ 1 | 1 | .67 | .24  |
|  ≥ 1 | 0 | 1 | .67 | .24  |
|  ≥ 1 | ≥ 1 | 2 | 0 | .36  |

Expected dividend $= (1.67)(.16) + (.67)(.24 + .24) = .5888$.

Answer E

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 322 -->

Section 18 Problem Set Solutions
307

9. We use the formulation $E[(S - 1)_+] = E[S] - E[S \wedge 1]$,
where $S \wedge 1 = \begin{cases} 0 &amp; P[S = 0] \\ 1 &amp; P[S > 0] \end{cases}$,
$E[S] = E[X_1] + E[X_2] + E[X_3] = 3 \times E[X] = 3 \times [(1)(.3) + (2)(.2) + (3)(.1)] = 3$,
$P[S = 0] = P[(X_1 = 0) \cap (X_2 = 0) \cap (X_3 = 0)]$,
and by independence of the $X_i$'s this becomes
$P[X_1 = 0] \times P[X_2 = 0] \times P[X_3 = 0] = (.4)^3 = .064$. Then,
$E[(S - 1)_+] = E[S] - E[S \wedge 1] = E[S] - P[S > 0] = 3 - [1 - .064] = 2.064$.

Answer C

10. The amount paid is a stop-loss insurance with a deductible of 3 applied to aggregate losses. The aggregate loss has a compound Poisson distribution with an integer-valued severity. Therefore, $S$ is integer-valued. $E[S] = E[N] \times E[X] = 2[(1)(.6) + (2)(.4)] = 2.8$.
$E[(S - 3)_+] = E[S] - E[S \wedge 3]$,
$S$ is integer valued with probability values $P[S = 0] = P[N = 0] = e^{-2} = .1353$
$P[S = 1] = P[N = 1] \times P[X = 1] = \frac{e^{-2} \times 2^1}{1^1} \times (.6) = .1624$
$P[S = 2] = P[N = 1] \times P[X = 2] + [(N = 2) \times (P[X = 1])^2 = .2057$
and $P[S \geq 3] = 1 - P[S = 0,1,2] = .4966$.

Then, $S \wedge 3 = \begin{cases} 0 &amp; \text{prob. .1353} \\ 1 &amp; \text{prob. .1624} \\ 2 &amp; \text{prob. .2057} \\ 3 &amp; \text{prob. .4966} \end{cases}$
so that $E[S \wedge 3] = (1)(.1624) + (2)(.2057) + (3)(.4966) = 2.0636$.
$E[(S - 3)_+] = 2.8 - 2.0636 = .7364$.

11. This is a stop-loss problem where $S$ is the aggregate number of overtime hours worked in the week and the deductible is 15. $S$ has a compound distribution with frequency $N$ that is geometric with mean 2 and severity $X$ that is 5 (prob. .2), 10 (prob. .3) or 20 (prob. .5). We wish to find $E[(S - 15)_+] = E[S] - E[S \wedge 15]$. The mean of $S$ is
$E[S] = E[N] \times E[X] = 2[5(.2) + 10(.3) + 20(.5)] = 28$.

Note that $S$ must be a multiple of 5, with
$P[S = 0] = P[N = 0] = \frac{1}{1 + \beta} = .3333$ (the only way that $S = 0$ is if $N = 0$),
$P[S = 5] = P[N = 1] \times P[X = 5] = \left(\frac{2}{9}\right)(.2) = .0444$, and
$P[S = 10] = P[N = 1] \times P[X = 10] + P[N = 2] \times (P[X = 5])^2 = \left(\frac{2}{9}\right)(.3) + \left(\frac{4}{27}\right)(.2)^2 = .0726$

Then, $P(S \geq 15) = 1 - P(S = 0,5,10) = .5497$

$S \wedge 15 = \begin{cases} 0 &amp; S = 0, \text{prob. .3333} \\ 5 &amp; S = 5, \text{prob. .0444} \\ 10 &amp; S = 10, \text{prob. .0726} \\ 15 &amp; S \geq 14, \text{prob. .5497} \end{cases}$

so $E[S \wedge 15] = 5(.0444) + 10(.0726) + 15(.5497) = 9.194$

Then, $E[(S - 15)_+] = 28 - 9.2 = 18.8$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 323 -->

Section 18 Stop Loss Insurance

12. The minimum claim amount is 5 if a claim occurs. The minimum value of $S$ is 0, which occurs if there are no claims. The next possible value of $S$ is 5.

The stop-loss insurance with deductible 5 pays $(S - 5)_+ = S - (S \wedge 5)$

where $S \wedge 5 = \begin{cases} 0 &amp; S = 0 \\ 5 &amp; S \geq 5 \end{cases}$

$E[S] = E[N] \times E[X] = (5)[(5)(.6) + k(.4)] = 15 + 2k.$

$E[S \wedge 5] = 5[1 - P[S = 0]] = 5[1 - P(N = 0)] = 5[1 - e^{-5}] = 4.9663.$

We are given that $28.03 = E[(S - 5)_+] = E[S] - E[S \wedge 5] = 15 + 2k - 4.9663.$

Solving for $k$ results in $k = 9$.

Answer D

13. $E[S] = E[N] \times E[X] = 1.5$.

$$
E[X \wedge 1] = 1 \times \frac{1}{3} + 1 \times \frac{2}{3} = 1. \quad E[S^{(A)}] = E[N] \times E[X \wedge 1] = 1.
$$

$$
E[(X \wedge 1)^2] = 1^2 \times \frac{1}{3} + 1^2 \times \frac{2}{3} = 1. \quad E[S^{(A)}] = E[N] \times E[(X \wedge 1)^2] = 1.
$$

The probability function for $S$ is $P[S = 0] = P[N = 0] = e^{-1} = 0.367879$, and

$$
P(S = 1) = P(N = 1) \times P(X = 1) = e^{-1} \times \frac{1}{2} = 0.183940.
$$

If we apply a limit of 1 to $S$, then $E[S^{(B)}] = E[S \wedge 1] = P[S > 1] = 1 - P[S = 0] = 0.632121$.

Therefore, the limit applied to $S$ must be above 1 in order to have $E[S^{(A)}] = E[S^{(B)}]$.

If we apply a limit of 2 to $S$, then

$$
\begin{array}{l}
E[S \wedge 2] = 1 \times P[S = 1] + 2 \times P[S \geq 2] \\
= 0.183940 + 2 \times (1 - P[S = 0 \text{ or } 1]) = 1.080301.
\end{array}
$$

Since this is greater than $E[S^{(A)}] = 1$, the limit $u$ imposed on $S$ by Actuary B must be less than 2 and greater than 1. Then

$$
\begin{array}{l}
E[S^{(B)}] = E[S \wedge u] = 1 \times P[S = 1] + u \times P[S > 1] \\
= 0.183940 + u \times (1 - P[S = 0 \text{ or } 1]) = 0.183940 + 0.448180u.
\end{array}
$$

Setting this equal to $E[S^{(A)}] = 1$, we solve for $u$ to get $u = 1.8208$.

The variance of $S^{(B)}$ is $E[(S^{(B)})^2] - (E[S^{(B)}])^2$.

$$
E[(S^{(B)})^2] = 1^2 \times P[S^{(B)} = 1] + 1.8208^2 \times P[S^{(B)} = 1.8208] = 1.6698.
$$

$$
Var[S^{(B)}] = 1.6698 - 1 = 0.6698.
$$

Answer C

14. Under ordinary stop-loss reinsurance with deductible $d$, the reinsurer pays

$$
(S - d)_+ = \begin{cases} 0 &amp; S \leq d \\ S - d &amp; S > d \end{cases} \quad \text{Therefore, } J_d = (S - d)_+ + \begin{cases} 0 &amp; S \leq d \\ d &amp; S > d \end{cases}.
$$

Since $S$ is integer valued, we have $E[(S - d - 1)_+] = E[(S - d)_+] - [1 - F_S(d)]$.

We also have $E[J_d] = E[(S - d)_+] + d \times [1 - F_S(d)]$. Therefore,

$$
\begin{array}{l}
E[J_{d+1}] - E[J_d] = E[(S - d - 1)_+] + (d + 1) \times [1 - F_S(d + 1)] \\
- (E[(S - d)_+] + d \times [1 - F_S(d)]) \\
= E[(S - d - 1)_+] - E[(S - d)_+] + 1 - (d + 1) \times F_S(d + 1) + d \times F_S(d) \\
= - [1 - F_S(d)] + 1 - (d + 1) \times [F_S(d) + f_S(d + 1)] + d \times F_S(d) \\
= - (d + 1) f_S(d + 1).
\end{array}
$$

Answer C

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 324 -->

Section 18 Problem Set Solutions
309

15. $E[(S - 2)_+] = E[S] - [1 - F(0)] - [1 - F(1)] = 4 - (1 - f(0)) - (1 - f(0) - f(1))$

$$
f(0) = P[N = 0] = e^{-2}, \quad f(1) = P[N = 1] \times P[X = 1] = (e^{-2} \times 2)(.4) = .8e^{-2}.
$$

$$
E[(S - 2)_+] = 4 - (1 - e^{-2}) - (1 - e^{-2} - .8e^{-2}) = 2 + 2.8e^{-2}.
$$

Alternatively, we can find

$$
\begin{array}{l}
E[(S - 2)_+] = E[S] - E[S \wedge 2] = 4 - [f(1) + 2(1 - F(1))] \\
= 4 - [.8e^{-2} + 2(1 - e^{-2} - .8e^{-2})] = 2 + 2.8e^{-2}.
\end{array}
$$

Answer C

16. Let us denote the geometric distribution parameter with the usual notation $\beta$.

Then $E[N] = \beta$ and $E[X] = 1 + 2(1 - q) = 2 - q$, and $E[S] = E[N] \times E[X] = \beta \times (2 - q) = 2.55$.

$$
E[S \wedge 1] = 1 \times P[S \geq 1] = 1 - P[S = 0] = 1 - P[N = 0] = 1 - \frac{1}{1 + \beta}.
$$

We are given that $E[(S - 1)_+] = 1.95$, so that

$$
E[(S - 1)_+] = E[S] - E[S \wedge 1] = \beta \times (2 - q) - [1 - \frac{1}{1 + \beta}] = 1.95.
$$

It follows that $1.55 + \frac{1}{1 + \beta} = 1.95$ from which we get $\beta = 1.5$, and then from $\beta \times (2 - q) = 2.55$ we get $q = .3$. The stop loss premium with a deductible of 2 is

$$
E[(S - 2)_+] = E[S] - E[S \wedge 2] = 2.55 - (1 \times f_S(1) + 2 \times P[\geq 2]).
$$

$$
f_S(1) = P[S = 1] = P[N = 1] \times P[X = 1] = \frac{\beta}{(1 + \beta)^2} \times q = \frac{1.5}{(2.5)^2} \times (.3) = .072,
$$

$$
\text{and } P[X \geq 2] = 1 - f_S(0) - f_S(1) = 1 - .4 - .072 = .528.
$$

Then $E[(S - 2)_+] = 2.55 - [.072 + 2(.528)] = 1.422$.

Answer E

17. The probabilities of the zero-modified distribution are $p_k^{Mod} = p_k \times \frac{1 - p_0^{Mod}}{1 - p_0} = \frac{e^{-1}}{k!} \times \frac{0.5}{1 - e^{-1}}$.

The mean of the severity is $E[X] = 1 + E[Y] = 1 + 2 \times 0.5 = 2$.

The expected stop-loss insurance payment is $E[(S - 1.5)_+] = E[S] - E[S \wedge 1.5]$.

$$
E[S] = E[N] \times E[X] = \frac{0.5}{1 - e^{-1}} \times 2 = 1.58198
$$

and since $S$ is integer-valued,

$$
E[S \wedge 1.5] = P[S = 1] + 1.5 \times P[S \geq 2] = P[S = 1] + 1.5 \times (1 - P[S = 0,1]).
$$

$$
P[S = 1] = P[N = 1] \times P[X = 1] = p_1^{Mod} \times P[Y = 0] = \frac{5e^{-1}}{1 - e^{-1}} \times 0.25,
$$

$$
P[S = 0] = P[N = 0] = p_0^{Mod} = 0.5.
$$

Then, $E[S \wedge 1.5] = \frac{5e^{-1}}{1 - e^{-1}} \times 0.25 + 1.5 \times \left[1 - .5 - \frac{5e^{-1}}{1 - e^{-1}} \times 0.25\right] = .7136$,

and $E[(S - 1.5)_+] = 1.58198 - .7136 = .868$.

Answer C

![img-7.jpeg](_assets/Section 18 Stop Loss Insurance/p324-i0-img-7.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 325 -->

^{}[]



<!-- page 326 -->

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with
**#actexstudybreak**

Inspiration for when you need a little push and some fuel to help you keep going.

![img-8.jpeg](_assets/Section 18 Stop Loss Insurance/p326-i0-img-8.jpeg)

> “If you want to succeed you should strike out on new paths, rather than travel the worn paths of accepted success.”
>
> John D. Rockefeller

ACTEX Learning
Learn Today. Lead Tomorrow.



<!-- page 327 -->

^{}[]
