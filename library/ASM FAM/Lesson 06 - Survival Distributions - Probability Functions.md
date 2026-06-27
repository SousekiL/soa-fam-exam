<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 6 Survival Distributions: Probability Functions -->



<!-- page 113 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 6

## Survival Distributions: Probability Functions

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 2.1, 2.2, 2.4, 3.1

We will study the probability distribution of future lifetime. Once we have specified the probability distribution, we will be able to answer questions like

- What is the probability that someone age 30 will survive to age 80?
- What is the probability that someone age 40 will die between ages 75 and 85?

With regard to the second question, in this course, whenever we say "between ages $x$ and $y$", we mean between the $x^{\text{th}}$ birthday and the $y^{\text{th}}$ birthday. To say someone dies between ages 75 and 85 means that the person dies after reaching the $75^{\text{th}}$ birthday, but before reaching the $85^{\text{th}}$ birthday. If the person dies one month after his $85^{\text{th}}$ birthday, he has not died between ages 75 and 85.

For our survival models, we will use two styles of notation: probability (the type you use in probability courses, which writes arguments of functions with parentheses after the function symbol, like $f(x)$) and actuarial (which, as you will see, writes arguments as subscripts). We will use actuarial notation most of the time, but since you are probably already familiar with probability notation, we will start by discussing that, and then we'll define actuarial notation in terms of probability notation.

## 6.1 Probability notation

We first define $T_{x}$ as the random variable for time to death for someone age $x$. Thus, for someone age 50, $T_{50}$ is the amount of time until he dies, and to say $T_{50} = 32.4$ means that the person who was originally age 50 died when he was age 82.4, so that he lived exactly 32.4 years. We will use the symbol $(x)$ to mean "someone age $x$", so (50) means "someone age 50". It is very common in this course to use the letter $x$ to mean age.

In probability notation, $F_{T}(t)$ is the cumulative distribution function of $T$, or $\operatorname{Pr}(T \leq t)$. Usually, the cumulative distribution function is called the distribution function, dropping the word "cumulative". As an example of a cumulative distribution function, $F_{T_{50}}(30)$ is the probability that (50) does not survive 30 years. Rather than using a double subscript, we will abbreviate the notation for the cumulative distribution function of $T_{x}$ as $F_{x}(t)$, or $F_{50}(30)$ in our example. The complement of the distribution function is called the survival function and is denoted by $S_{T}(t)$. In other words, $S_{T}(t) = \operatorname{Pr}(T > t)$. Thus $S_{T_{50}}(30)$ is the probability that (50) lives at least 30 years. In general, $S_{T}(t) = 1 - F_{T}(t)$. Once again, we'll abbreviate the notation as $S_{x}(t)$, or $S_{50}(30)$ in our example.

If we wanted to express the probability that (40) will die between ages 75 and 85 in terms of distribution functions, we would write it as

$$
\operatorname{Pr}(35 < T_{40} \leq 45) = F_{40}(45) - F_{40}(35)
$$

and if we wanted to express it in terms of survival functions, we'd write

$$
\operatorname{Pr}(35 < T_{40} \leq 45) = S_{40}(35) - S_{40}(45)
$$

In the probability expressions, you may wonder why the inequality is strict on one side and not on the other. The inequalities are strict or non-strict to be consistent with the definitions of $F$ and $S$. However, we will always assume that $T_{x}$ is a continuous random variable, so it doesn't matter whether the inequalities are strict or not.

Since we mentioned continuity as a property of our survival functions, let's discuss required and desirable characteristics of a survival function. A survival function must have the following properties:

1. $S_{x}(0) = 1$. Negative survival times are impossible.



<!-- page 114 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

2. $S_{x}(t) \geq S_{x}(u)$ for $u > t$. The function is monotonically nonincreasing. The probability of surviving a longer amount of time is never greater than the probability of surviving a shorter amount of time.

3. $\lim_{t\to \infty}S_x(t) = 0$. Eventually everyone dies; $T_{x}$ is never infinite.

Those are the required properties of a survival function. Examples of valid survival functions (although they may not represent human mortality) are

1. $S_{x}(t) = e^{-0.01t}$
2. $S_{x}(t) = \frac{x + 1}{x + 1 + t}$
3. $S_{x}(t) = \begin{cases} 1 - 0.01t &amp; t \leq 100 \\ 0 &amp; t > 100 \end{cases}$

Examples of invalid survival functions are

1. $S_{x}(t) = \begin{cases} 50 - t &amp; t \leq 50 \\ 0 &amp; t > 50 \end{cases}$. Violates first property.
2. $S_{x}(t) = |\cos t|$. Violates second and third properties.

We will also assume the following properties for almost all of our survival functions:

1. $S_{x}(t)$ is differentiable for $t \geq 0$, with at most only a finite number of exceptions. Differentiability will allow us to define the probability density function (except at a finite number of points).
2. $\lim_{t\to \infty}tS_x(t) = 0$. This will assure that mean survival time exists.
3. $\lim_{t\to \infty}t^2 S_x(t) = 0$. This will assure that the variance of survival time exists.

In the three examples of valid survival functions given above, you may verify that the first and third ones satisfy all of these properties but the second one does not satisfy the second and third properties.

Instead of saying "a person age $x$", we will often use the shorthand "(x)".

We would now like to relate the various $T_{x}$ variables (one variable for each $x$) to each other. To do this, note that each $T_{x}$ is a conditional random variable: it is the distribution of survival time, given that someone survived to age $x$. We can relate them using conditional probability:

$$
\begin{array}{l}
\text{Probability } (x) \text{ survives } t + u \text{ years} \\
= \text{Probability } (x) \text{ survives } t \text{ years} \times \text{Probability } (x + t) \text{ survives } u \text{ years}
\end{array}
$$

or

$$
\begin{array}{l}
\Pr (T_{x} > t + u) = \Pr (T_{x} > t) \Pr (T_{x + t} > u) \\
S_{x}(t + u) = S_{x}(t) S_{x + t}(u) \\
S_{x + t}(u) = \frac{S_{x}(t + u)}{S_{x}(t)} \tag{6.1}
\end{array}
$$

In English: If you're given the survival function for $(x)$, and you want to know the probability that someone $t$ years older than $x$ lives at least another $u$ years, calculate the probability of $(x)$ living at least $t + u$ years, and divide by the probability that $(x)$ lives at least $t$ years.

A special case is $x = 0$, for which (changing variables: the new $x$ is the old $t$, the new $t$ is the old $u$)

$$
S_{x}(t) = \frac{S_{0}(x + t)}{S_{0}(x)} \tag{6.2}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 115 -->

6.1. PROBABILITY NOTATION

The corresponding relationship for distribution functions is

$$
\Pr(T_x \leq t) = \frac{\Pr(T_0 \leq x + t) - \Pr(T_0 \leq x)}{\Pr(T_0 > x)}
$$

$$
F_x(t) = \frac{F_0(x + t) - F_0(x)}{1 - F_0(x)} \tag{6.3}
$$

EXAMPLE 6A The survival function for newborns is

$$
S_0(t) = \begin{cases}
\sqrt{\frac{100 - t}{100}} &amp; t \leq 100 \\
0 &amp; t > 100
\end{cases}
$$

Calculate

1. The probability that a newborn survives to age 75 but does not survive to age 84.
2. The probability that (20) survives to age 75 but not to age 84.
3. $F_{60}(20)$.

SOLUTION: Write each of the items we want to calculate in terms of survival functions.

1. We want $S_0(75) - S_0(84)$.

$$
S_0(75) = \sqrt{\frac{25}{100}} = 0.5
$$

$$
S_0(84) = \sqrt{\frac{16}{100}} = 0.4
$$

$$
\Pr(75 < T_0 \leq 84) = 0.5 - 0.4 = \boxed{0.1}
$$

2. We want $S_{20}(55) - S_{20}(64)$. We'll use equation (6.1) to calculate the needed survival functions.

$$
S_{20}(55) = \frac{S_0(75)}{S_0(20)} = \frac{0.5}{\sqrt{80/100}} = 0.559017
$$

$$
S_{20}(64) = \frac{S_0(84)}{S_0(20)} = \frac{0.4}{\sqrt{80/100}} = 0.447214
$$

$$
\Pr(55 < T_{20} \leq 64) = 0.559017 - 0.447214 = \boxed{0.111803}
$$

3. $F_{60}(20) = 1 - S_{60}(20)$, and

$$
S_{60}(20) = \frac{S_0(80)}{S_0(60)} = \frac{\sqrt{0.2}}{\sqrt{0.4}} = \sqrt{0.5}
$$

$$
F_{60}(20) = 1 - \sqrt{0.5} = \boxed{0.292893}
$$

![img-0.jpeg](_assets/Lesson 06 - Survival Distributions - Probability Functions/p115-i0-img-0.jpeg)

Quiz 6-1 $\star$ (40) is subject to the survival function

$$
S_{40}(t) = \begin{cases}
1 - 0.005t &amp; t < 20 \\
1.3 - 0.02t &amp; 20 \leq t \leq 65
\end{cases}
$$

Calculate the probability that (50) survives at least 30 years.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 116 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

## 6.2 Actuarial notation

Actuarial notation puts arguments of functions in subscripts and sometimes superscripts before and after the base function symbol instead of using parenthesized arguments. We are going to learn two actuarial functions: $p$ and $q$ right now. Later on in this lesson, we'll also learn two other functions, $d$ and $l$.

The first function we work with is $S_{x}(t) = \operatorname{Pr}(T_{x} > t)$. The actuarial symbol for this is $_{t}p_{x}$. The letter $p$ denotes the concept of probability of survival. The $x$ subscript is the age; the $t$ presubscript is the duration.

The complement of the survival function is $F_{x}(t) = \operatorname{Pr}(T_{x} \leq t)$. The actuarial symbol for this is $_{t}q_{x}$. The letter $q$ denotes the concept of probability of death. A further refinement to this symbol is the probability of delayed death: the probability that $T_{x}$ is between $u$ and $u + t$, which is denoted by $_{u|t}q_{x}$. For all three symbols, the $t$ (but not the $u$) is usually omitted if it is 1.

To summarize the notation:

$$
{ } _ { t } p _ { x } = S _ { x } ( t )
$$

$$
{ } _ { t } q _ { x } = F _ { x } ( t )
$$

$$
{ } _ { u | t } q _ { x } = F _ { x } ( t + u ) - F _ { x } ( u ) = S _ { x } ( u ) - S _ { x } ( t + u )
$$

The following relationships are clear. For each one, an English translation is provided on the right. In these English translations, and indeed throughout this manual, the phrase "survives $n$ years" means that the person does not die within $n$ years. It does not mean that the person dies immediately at the end of $n$ years.

$$
p _ {x} = 1 - q _ {x}
$$

The probability that a person age $x$ survives one year is 1 minus the probability that the same person dies within one year.

$$
{ } _ { t } p _ { x } = 1 - { } _ { t } q _ { x }
$$

The probability that a person age $x$ survives $t$ years is 1 minus the probability that the same person dies within $t$ years.

$$
{ } _ { t } p _ { x u } p _ { x + t } = { } _ { t + u } p _ { x }
$$

The probability that a person age $x$ survives $t$ years and then survives for another $u$ years is the probability that the same person survives $t + u$ years.

$$
{ } _ { t | u } q _ { x } = { } _ { t } p _ { x u } q _ { x + t }
$$

The probability that a person age $x$ dies at least $t$ years from now but sooner than $t + u$ years from now is the probability that the same person survives $t$ years and then dies within the next $u$ years.

There are two additional useful formulas for $_{t|u}q_x$. The probability that $(x)$ dies in the period from $t$ to $t + u$ is the probability that $(x)$ survives $t$ years and does not survive $t + u$ years, or

$$
_ {t | u} q _ {x} = _ {t} p _ {x} - _ {t + u} p _ {x} \tag {6.4}
$$

The probability that $(x)$ dies in the period from $t$ to $t + u$ is the probability that $(x)$ dies within $t + u$ years minus the probability that $(x)$ dies within $t$ years, or

$$
_ {t | u} q _ {x} = _ {t + u} q _ {x} - _ {t} q _ {x} \tag {6.5}
$$

EXAMPLE 6B You are given the following mortality table:

|  x | q_{x}  |
| --- | --- |
|  60 | 0.001  |
|  61 | 0.002  |
|  62 | 0.003  |
|  63 | 0.004  |
|  64 | 0.005  |

Calculate the probability that a person age 60 will die sometime between 2 and 5 years from now.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 117 -->

6.3. LIFE TABLES

SOLUTION: The actuarial notation for what we are calculating is  $2|3q_{60}$ . One way to calculate this is as the probability of living 2 years minus the probability of living 5 years, or  $2p_{60} - 5p_{60}$ . We calculate:

$$
\begin{array}{l} 2 p _ {6 0} = p _ {6 0} p _ {6 1} \\ = (1 - q _ {6 0}) (1 - q _ {6 1}) = (1 - 0. 0 0 1) (1 - 0. 0 0 2) = 0. 9 9 7 0 0 2 \\ \end{array}
$$

$$
\begin{array}{l} 5 p _ {6 0} = 2 p _ {6 0} p _ {6 2} p _ {6 3} p _ {6 4} \\ = 0. 9 9 7 0 0 2 (1 - q _ {6 2}) (1 - q _ {6 3}) (1 - q _ {6 4}) \\ = 0. 9 9 7 0 0 2 (1 - 0. 0 0 3) (1 - 0. 0 0 4) (1 - 0. 0 0 5) = 0. 9 8 5 0 8 5 \\ \end{array}
$$

$$
2 | 3 q _ {6 0} = 0. 9 9 7 0 0 2 - 0. 9 8 5 0 8 5 = \boxed {0. 0 1 1 9 1 7}
$$

In the following example, we'll relate actuarial and probability notation.

EXAMPLE 6C You are given that

$$
S _ {0} (t) = \left(\frac {1 0 0}{1 0 0 + t}\right) ^ {2}
$$

Calculate  $5|q_{40}$

SOLUTION: First express the desired probability in terms of survival functions, using equation (6.4).

$$
S _ {0} q _ {4 0} = S p _ {4 0} - 6 p _ {4 0} = S _ {4 0} (5) - S _ {4 0} (6)
$$

Then express these in terms of  $S_0$ , using equation (6.2).

$$
S _ {4 0} (5) = \frac {S _ {0} (4 5)}{S _ {0} (4 0)} = \frac {(1 0 0 / 1 4 5) ^ {2}}{(1 0 0 / 1 4 0) ^ {2}} = 0. 9 3 2 2 2 4
$$

$$
S _ {4 0} (6) = \frac {S _ {0} (4 6)}{S _ {0} (4 0)} = \frac {(1 0 0 / 1 4 6) ^ {2}}{(1 0 0 / 1 4 0) ^ {2}} = 0. 9 1 9 4 9 7
$$

The answer $^3$  is  $S_0q_{40} = 0.932224 - 0.919497 = \boxed{0.012727}$

# 6.3 Life tables

A life table is a concrete way to look at the survivorship random variable. A life table specifies a certain number of lives at a starting integer age  $x_0$ . Usually  $x_0 = 0$ . This number of lives at age  $x_0$  is called the radix. Then for each integer  $x > x_0$ , the expected number of survivors is listed. The notation for the number of lives listed in the table for age  $x$  is  $l_x$ .

Assuming for simplicity that  $x_0 = 0$ , the random variable for the number of lives at each age,  $\mathcal{L}(x)$ , is a binomial random variable with parameters  $l_0$  and  $xp_0$ , so the expected number of lives is  $l_x = l_0xp_0$ . Similarly,  $l_{x + t} = l_{x}tp_x$ . More importantly,  $tp_x$  can be calculated from the table using  $tp_x = l_{x + t} / l_x$ .

A life table also lists the expected number of deaths at each age;  $d_x$  is the notation for this concept. Thus  $d_x = l_x - l_{x+1} = l_x q_x$ . Therefore,  $q_x = d_x / l_x$ . The life table also makes it easy to compute  $u|t q_x = (l_{x+u} - l_{x+t+u}) / l_x$ .

Here's an example of a life table:

|  x | lx | dx  |
| --- | --- | --- |
|  70 | 100 | 10  |
|  71 | 90 | 15  |
|  72 | 75 | 15  |
|  73 | 60 | 20  |
|  74 | 40 | 18  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 118 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

Notice that on each line,  $d_x = l_x - l_{x+1}$ . We can deduce that  $l_{75} = l_{74} - d_{74} = 40 - 18 = 22$ .

EXAMPLE 6D Using the life table above, calculate  $3p_{71}$ .

SOLUTION:

$$
_ 3 p _ {7 1} = \frac {l _ {7 4}}{l _ {7 1}} = \frac {4 0}{9 0} = \boxed {\frac {4}{9}}
$$

The notation  $_{n}d_{x}$  is the number of deaths occurring within  $n$  years after age  $x$ ;  $d_{x} = _{1}d_{x}$ , and  $_{n}d_{x} = \sum_{j=0}^{n-1} d_{x+j}$ .

On exams, questions are based on the Standard Ultimate Life Table. In this table, the column for  $d_x$  is omitted, and must be deduced from  $l_x$  if needed. However, a column of mortality rates,  $1000q_x$ , is given, even though mortality rates could also be computed from the  $l_x$ 's. On pre-2018 exams, the Illustrative Life Table was used. I have translated all such old questions to the Standard Ultimate Life Table.

Since life tables are so convenient, it is sometimes easier to build a life table to solve a probability question than to work the question out directly.

Continuation of Example 6B. Redo Example 6B using life tables.

SOLUTION: We will arbitrarily use a radix of 1,000,000 at age 60. Then we recursively calculate  $l_{x}$ ,  $x = 61, \ldots, 65$  using  $l_{x+1} = l_{x}(1 - q_{x})$ .

|  x | qx | lx  |
| --- | --- | --- |
|  60 | 0.001 | 1,000,000  |
|  61 | 0.002 | 999,000  |
|  62 | 0.003 | 997,002  |
|  63 | 0.004 | 994,011  |
|  64 | 0.005 | 990,035  |
|  65 |  | 985,085  |

The answer is  $(997,002 - 985,085) / 1,000,000 = \boxed{0.011917}$ .

An exam question may ask you to fill in the blanks in a life table using probabilities. However, this type of question is probably too simple for SOA exams.

EXAMPLE 6E You are given the following life table:

|  x | lx | dx | px  |
| --- | --- | --- | --- |
|  0 |  | 50 |   |
|  1 |  |  | 0.98  |
|  2 | 890 |  |   |

Calculate  $2p_{0}$

SOLUTION: We back out  $l_0$ :

$$
l _ {1} = \frac {8 9 0}{0 . 9 8} = 9 0 8. 1 6
$$

$$
l _ {0} = 9 0 8. 1 6 + 5 0 = 9 5 8. 1 6
$$

Hence  $2p_{0} = 890 / 958.2 = \boxed{0.9288}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 119 -->

6.4. NUMBER OF SURVIVORS

![img-1.jpeg](_assets/Lesson 06 - Survival Distributions - Probability Functions/p119-i0-img-1.jpeg)

# Quiz 6-2 You are given:

i)  $d_{48} = 80$
ii)  $l_{50} = 450$
iii)  $3|2q_{45} = 1 / 6$
iv)  $3p_{45} = 2 / 3$

Determine  $d_{49}$

# 6.4 Number of survivors

Suppose you are given a group of  $n$  individuals age  $x$ . If the probability of survival to age  $y$  for each individual is  $p$ , then the number of survivors  $N$  is binomial, so

$\mathbf{E}[N] = np$

$\operatorname{Var}(N) = np(1 - p)$

For a large group, you can estimate probabilities and percentiles of the number of survivors using the normal approximation.

EXAMPLE 6F You have a group of 100 men age 80. Their mortality follows the Standard Ultimate Life Table.

Calculate the mean and variance of the number who survive to age 90. Then use the normal approximation to calculate the  $95^{\text{th}}$  percentile of the number of survivors to age 90.

SOLUTION: Based on the Standard Ultimate Life Table,

$$
1 0 p _ {8 0} = \frac {l _ {9 0}}{l _ {8 0}} = \frac {4 1 , 8 4 1 . 1}{7 5 , 6 5 7 . 2} = 0. 5 5 3 0 3 5
$$

Let  $N$  be the number of survivors to age 90. Then

$\mathbf{E}[N] = 100(0.553035) = \boxed{55.3035}$

$\operatorname{Var}(N) = 100(0.553035)(1 - 0.553035) = \boxed{24.7187}$

Using the normal approximation, the  $95^{\text{th}}$  percentile of the number of survivors to age 90 is  $55.3035 + 1.645\sqrt{24.7187} = 63.4821$ .

EXAMPLE 6G For each member of a group of 100 age 70, there is a  $90\%$  probability of standard health and a  $10\%$  probability of substandard health. For standard lives,  $q_{70} = 0.01$  and for substandard lives  $q_{70} = 0.02$ . All lives in the group are mutually independent.

Calculate the variance of the number of survivors to age 71.

SOLUTION: We use the conditional variance formula (4.1), conditioning on whether a life is standard.

Let  $N$  be the number of survivors for each individual (so  $N$  is between 0 and 1). In the following,  $I$  is the indicator variable indicating whether a person is standard or substandard. The expressions  $\mathbf{E}[0.0099, 0.0196]$  and  $\mathrm{Var}(0.99, 0.98)$  mean the expected value and variance of a random variable that assumes only the two given values, with probabilities of each value deduced from the context.

$\mathbf{E}[N\mid \mathrm{standard}] = 0.99$

$\operatorname{Var}(N \mid \text{standard}) = 0.99(0.01) = 0.0099$

$\mathbf{E}[N\mid \mathrm{substandard}] = 0.98$

$\operatorname{Var}(N \mid \text{substandard}) = 0.98(0.02) = 0.0196$

$\operatorname{Var}(N) = \mathbf{E}[\operatorname{Var}(N \mid I)] + \operatorname{Var}(\mathbf{E}[N \mid I])$

$= \mathbf{E}[0.0099, 0.0196] + \operatorname{Var}(0.99, 0.98)$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 120 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

On the following line, we calculate  $\operatorname{Var}(0.99, 0.98)$  using the Bernoulli shortcut (Section 3.3): product of the probabilities of standard and substandard, times the square of the difference between the values.

$$
\operatorname {V a r} (N) = 0. 9 (0. 0 0 9 9) + 0. 1 (0. 0 1 9 6) + (0. 1) (0. 9) (0. 9 9 - 0. 9 8) ^ {2} = 0. 0 1 0 8 7 9
$$

The variance for the group of 100 independent lives is 100 times the variance for one life, or 1.0879

# Note

Although we've spoken about human mortality throughout this lesson, everything applies equally well to any situation in which you want to study the time of failure random variable. Failure doesn't even have to be a bad thing. Thus, we can study random variables such as time until becoming an FSA, time until first marriage, etc. Define a random variable measuring time until the event of interest, and then you can define the actuarial functions and build a life table.

Table 6.1: Summary for this lesson

|  Probability notation  |
| --- |
|  Fx(t) = Pr(Tx ≤ t)  |
|  Sx(t) = 1 - Fx(t) = Pr(Tx > t)  |
|  Sx+u(t) = Sx(t + u)/Sx(u) (6.1)  |
|  Sx(t) = S0(x + t)/S0(x) (6.2)  |
|  Fx(t) = F0(x + t) - F0(x)/1 - F0(x) (6.3)  |
|  Actuarial notation  |
|  tpx = Sx(t) = probability that (x) survives t years  |
|  tqx = Fx(t) = probability that (x) dies within t years  |
|  t|u qx = probability that (x) survives t years and then dies in the next u years.  |
|  t+upx = tpx u p x + t  |
|  t|u qx = tpx u q x + t  |
|  = tpx - t+upx (6.4)  |
|  = t+upx - tqx (6.5)  |
|  Life table functions  |
|  lx is the number of lives at exact age x.  |
|  dx is the number of deaths at age x; in other words, the number of deaths between exact age x and exact age x + 1.  |
|  n dx is the number of deaths between exact age x and exact age x + n.  |
|  tpx = lx + t/lx  |
|  tqx = tdx/lx = lx - lx + t/lx  |
|  t|u qx = udx + t/lx = lx + t - lx + t + u/lx  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 121 -->

EXERCISES FOR LESSON 6
99

# Exercises

## Probability Notation

6.1. [CAS4-S87:16] (1 point) You are given the following survival function:

$$
S_0(x) = \begin{cases}
(10000 - x^2)/10000 &amp; 0 \leq x \leq 100 \\
0 &amp; x > 100
\end{cases}
$$

Calculate $q_{32}$.

(A) Less than 0.005
(B) At least 0.005, but less than 0.006
(C) At least 0.006, but less than 0.007
(D) At least 0.007, but less than 0.008
(E) At least 0.008

6.2. You are given

i) $S_{10}(25) = 0.9$
ii) $F_{20}(15) = 0.05$

Determine $S_{10}(10)$.

6.3. You are given the survival function

$$
S_0(t) = \frac{t^2 - 190t + 9000}{9000} \quad t \leq 90
$$

Determine the probability that a life currently age 36 dies between ages 72 and 81.

## Actuarial Notation

6.4. [CAS4-S88:16] (1 point) Which of the following are equivalent to $t p_x$?

(A) $t \mid u q_x - t + u p_x$
(B) $t + u q_x - t q_x + t + u p_x$
(C) $t q_x - t + u q_x + t p_{x+u}$
(D) $t q_x - t + u q_x - t p_{x+u}$
(E) The correct answer is not given by (A), (B), (C), or (D).

6.5. You are given:

i) The probability that a person age 50 is alive at age 55 is 0.9.
ii) The probability that a person age 55 is not alive at age 60 is 0.15.
iii) The probability that a person age 50 is alive at age 65 is 0.54.

Calculate the probability that a person age 55 dies between ages 60 and 65.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 122 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

6.6. [4-S86:13] You are given that  $t_i q_x = 0.10$  for  $t = 0, 1, \ldots, 9$ .

Calculate  $2p_{x + 5}$

(A) 0.40

(B) 0.60

(C) 0.72

(D) 0.80

(E) 0.81

6.7. [150-82-94:10] You are given the following:

i) The probability that a person age 20 will survive 30 years is 0.7.
ii) The probability that a person age 45 will die within 5 years and that another person age 40 will survive 5 years is 0.0475.
iii) The probability that a person age 20 will survive 20 years and that another person age 40 will die within 5 years is 0.04.

Calculate the probability that a person age 20 will survive 25 years.

(A) 0.74

(B) 0.75

(C) 0.76

(D) 0.77

(E) 0.78

6.8. [CAS4A-S98:13] (2 points) You are given the following information:

1. The probability that two 70-year-olds are both alive in 20 years is  $16\%$ .
2. The probability that two 80-year-olds are both alive in 20 years is  $1\%$ .
3. There is an  $8\%$  chance of a 70-year-old living 30 years.
4. All lives are independent and have the same expected mortality.

Determine the probability of an 80-year-old living 10 years.

(A) Less than 0.35
(B) At least 0.35, but less than 0.45
(C) At least 0.45, but less than 0.55
(D) At least 0.55, but less than 0.65
(E) At least 0.65

# Life Tables

6.9. You are given the following mortality table:

|  x | lx | dx | x-60;q60  |
| --- | --- | --- | --- |
|  60 | 1000 |  |   |
|  61 |  | 100 |   |
|  62 |  |  | 0.07  |
|  63 | 780 |  |   |

Calculate  $q_{60}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 123 -->

EXERCISES FOR LESSON 6
101

6.10. [CAS4A-S93:2] (1 point) You are given the following information:

$$
l _ {1} = 9 7 0 0
$$

$$
q _ {1} = q _ {2} = 0. 0 2 0
$$

$$
q _ {4} = 0. 0 2 6
$$

$$
d _ {3} = 2 3 2
$$

Determine the expected number of survivors to age 5.

(A) Less than 8,845
(B) At least 8,845, but less than 8,850
(C) At least 8,850, but less than 8,855
(D) At least 8,855, but less than 8,860
(E) At least 8,860

6.11. [CAS4A-F93:1] (1 point) You are given the following mortality table:

|  x | q_{x} | l_{x} | d_{x}  |
| --- | --- | --- | --- |
|  20 |  | 30,000 | 1,200  |
|  21 |  |  |   |
|  22 |  | 27,350 |   |
|  23 | 0.0700 |  |   |
|  24 | 0.0790 | 23,900 |   |

Determine the probability that a life age 21 will die within two years.

(A) Less than 0.0960
(B) At least 0.0960, but less than 0.1010
(C) At least 0.1010, but less than 0.1060
(D) At least 0.1060, but less than 0.1110
(E) At least 0.1110

6.12. Jack enters a mortality study at age 25. He dies between ages 65 and 67.

Which of the following does not express the likelihood of this event?

(A)  $40p_{25} \cdot 2q_{65}$
(B)  $\frac{S_0(65) - S_0(67)}{S_0(25)}$
(C)  $40p_{25} - 42p_{25}$
(D)  $\frac{d_{66} + d_{67}}{l_{25}}$
(E)  $40|2q_{25}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 124 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

6.13. [CAS4A-S92:4] (2 points) You are given the following mortality table:

|  x | lx | qx | dx  |
| --- | --- | --- | --- |
|  50 | 1,000 | 0.020 |   |
|  51 |  |  | 32  |
|  52 |  |  | 30  |
|  53 |  |  | 28  |
|  54 |  | 0.028 |   |

In a group of 800 people age 50, determine the expected number who will die while age 54.

(A) Less than 21
(B) At least 21, but less than 24
(C) At least 24, but less than 27
(D) At least 27, but less than 30
(E) At least 30

6.14. [CAS4A-S99:12] (2 points) Given the following portion of a life table:

|  x | lx | dx | px | qx  |
| --- | --- | --- | --- | --- |
|  0 | 1,000 | — | 0.875 | —  |
|  1 | — | — | — | —  |
|  2 | 750 | — | — | 0.25  |
|  3 | — | — | — | —  |
|  4 | — | — | — | —  |
|  5 | 200 | 120 | — | —  |
|  6 | — | — | — | —  |
|  7 | — | 20 | — | 1.00  |

Determine the value of  $p_1 \cdot p_2 \cdot p_3 \cdot p_4 \cdot p_5 \cdot q_6$ .

(A) Less than 0.055
(B) At least 0.055, but less than 0.065
(C) At least 0.065, but less than 0.075
(D) At least 0.075
(E) The answer cannot be determined from the given information.

6.15. [3-S00:28] For a mortality study on college students:

i) Students entered the study on their birthdays in 1963.
ii) You have no information about mortality before birthdays in 1963.
iii) Dick, who turned 20 in 1963, died between his  $32^{\mathrm{nd}}$  and  $33^{\mathrm{rd}}$  birthdays.
iv) Jane, who turned 21 in 1963, was alive on her birthday in 1998, at which time she left the study.
v) All lifetimes are independent.
vi) Likelihoods are based upon the Standard Ultimate Life Table.

Calculate the likelihood for these two students.

6.16. Mortality follows the Standard Ultimate Life Table. Jack and Jill are two independent lives of ages 25 and 30 respectively.

Calculate the probability of Jack and Jill both living to at least age 65 but not to age 90.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 125 -->

EXERCISES FOR LESSON 6
103

6.17. [CAS4A-F98:15] (2 points) Light bulbs burn out according to the following life table:

|  l_{0} | 1,000,000  |
| --- | --- |
|  l_{1} | 800,000  |
|  l_{2} | 600,000  |
|  l_{3} | 300,000  |
|  l_{4} | 0  |

A new plant has 2,500 light bulbs. Burned out light bulbs are replaced with new light bulbs at the end of each year.

What is the expected number of new light bulbs that will be needed at the end of year 3?

(A) Less than 800
(B) At least 800, but less than 860
(C) At least 860, but less than 920
(D) At least 920, but less than 980
(E) At least 980

6.18. You are given the following life table:

|  x | l_{x} | d_{x}  |
| --- | --- | --- |
|  80 | 5000 | 59  |
|  81 | 4941 | 77  |
|  82 | 4864 | 74  |
|  83 | 4790 | 80  |

Let $X$ be the number of survivors to age 83 from a cohort of 5000 lives at age 80.

Calculate $\operatorname{Var}(X)$.

6.19. [M-F05:31] The graph of a piecewise linear survival function, $S_0(t)$, consists of 3 line segments with endpoints (0,1), (25,0.50), (75,0.40), (100,0).

Calculate $\frac{20(55)^215}{55^235}$.

(A) 0.69
(B) 0.71
(C) 0.73
(D) 0.75
(E) 0.77

Additional old SOA Exam LTAM questions: F19:1

Multiple choice sample questions: 2.2, 2.7, 2.12, 3.4, 3.8, 3.9

## Solutions

6.1. Translate $q_{32}$ into survival functions and use using equation (6.2).

$$
q_{32} = F_{32}(1) = 1 - S_{32}(1)
$$

$$
\begin{array}{l}
S_{32}(1) = \frac{S_0(33)}{S_0(32)} \\
= \frac{10000 - 33^2}{10000 - 32^2} = 0.992758 \\
\end{array}
$$

$$
F_{32}(1) = 1 - 0.992758 = \boxed{0.007242} \quad (\mathbf{D})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 126 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

6.2. The probability of (10) surviving 25 years is the probability of (10) surviving 10 years and then another 15 years.

$$
\begin{array}{l}
S_{10}(25) = S_{10}(10)S_{20}(15) \\
0.9 = S_{10}(10)(1 - 0.05) \\
\end{array}
$$

$$
S_{10}(10) = \frac{0.9}{0.95} = \boxed{0.9474}
$$

6.3. We will need $S_0(36)$, $S_0(72)$, and $S_0(81)$.

$$
\begin{array}{l}
S_0(36) = \frac{36^2 - 190(36) + 9000}{9000} = 0.384 \\
S_0(72) = \frac{72^2 - 190(72) + 9000}{9000} = 0.056 \\
S_0(81) = \frac{81^2 - 190(81) + 9000}{9000} = 0.019 \\
\end{array}
$$

$$
\begin{array}{l}
36(9q36) = 36p_{36} - 45p_{36} \\
= \frac{S_0(72)}{S_0(36)} - \frac{S_0(81)}{S_0(36)} \\
= \frac{0.056}{0.384} - \frac{0.019}{0.384} = \boxed{0.096354} \\
\end{array}
$$

6.4. Using $t|u q_x = {}_t p_x - {}_t + u p_x$, (A) becomes ${}_t p_x - 2_{t + u} p_x$, so it doesn't work.

In (B), we note that $_{t + u}q_x + _{t + u}p_x = 1$, so it becomes $1 - {}_t q_x = {}_t p_x$, the correct answer.

(C) and (D) each have ${}_t p_{x + u}$ which is a function of survival to age $x + u$, and no other term to cancel it, so those expressions cannot possibly equal ${}_t p_x$ which only depends on survival to age $x$.

(B)

6.5. We need $5|5q_{55} = 5p_{55} - 10p_{55}$.

$$
\begin{array}{l}
5p_{55} = 1 - 5q_{55} = 1 - 0.15 = 0.85 \\
15p_{50} = 0.54 \\
\end{array}
$$

$$
\begin{array}{l}
5p_{50} \ 10p_{55} = 0.54 \\
0.9 \ 10p_{55} = 0.54 \\
10p_{55} = 0.6 \\
\end{array}
$$

The answer is $0.85 - 0.6 = \boxed{0.25}$.

6.6. It's probably easiest to go from $t|q_x$ to $2p_{x+5}$, which is what we need, by using a life table. If we start with a radix of $l_x = 10$, then since $1/10$ of the population dies each year, $l_{x+t} = 10 - t$. Then

$$
2p_{x+5} = \frac{l_{x+7}}{l_{x+5}} = \frac{10 - 7}{10 - 5} = \boxed{0.6} \tag{B}
$$

6.7. Perhaps the best way to do this exercise is to construct a life table. Let $l_{20} = 1$. By (i), $l_{50} = 0.7$. In (iii), we are given that the following is equal to 0.04:

$$
20p_{20} \ 5q_{40} = \left(\frac{l_{40}}{l_{20}}\right) \left(\frac{l_{40} - l_{45}}{l_{40}}\right) = \frac{l_{40} - l_{45}}{l_{20}}
$$

and since we set $l_{20} = 1$, we have $l_{40} - l_{45} = 0.04$. Let $x = l_{45}$, which incidentally is the final answer we're looking for, since we're looking for $25p_{20} = l_{45} / l_{20}$ and we've set $l_{20} = 1$. The expression that is equal to 0.0475 by (ii) is

$$
5q_{45} \ 5p_{40} = \left(\frac{l_{45} - l_{50}}{l_{45}}\right) \left(\frac{l_{45}}{l_{40}}\right) = \frac{l_{45} - l_{50}}{l_{40}} = \frac{x - 0.7}{x + 0.04}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 127 -->

EXERCISE SOLUTIONS FOR LESSON 6
105

Let's solve for $x$.

$$
\begin{array}{l}
x - 0.7 = 0.0475(x + 0.04) \\
0.9525x = 0.7 + 0.04(0.0475) = 0.7019 \\
x = \boxed{0.736903} \quad \text{(A)}
\end{array}
$$

6.8. There are three variables: $x = _{10}p_{70}$, $y = _{10}p_{80}$, and $z = _{10}p_{90}$. We are given

1. $(xy)^2 = 0.16 \Rightarrow xy = 0.4$
2. $(yz)^2 = 0.01 \Rightarrow yz = 0.1$
3. $xyz = 0.08$

and we want $y$. From the first and third statement, $z = 0.08 / 0.4 = 0.2$. Then from the second statement, $y = 0.1 / 0.2 = \boxed{0.5}$. (C)

6.9. Did you notice that you are given $x - 60 / q_{60}$ rather than $q_x$?

Since $2 / q_{60} = 0.07$, then $d_{62} = 0.07l_{60} = 70$ and $l_{62} = l_{63} + d_{62} = 780 + 70 = 850$. Then $l_{61} = 850 + d_{61} = 950$ and $d_{60} = l_{60} - l_{61} = 1000 - 950 = 50$, so $q_{60} = d_{60} / l_{60} = 50 / 1000 = \boxed{0.05}$.

6.10. We recursively compute $l_{x}$ through $x = 5$.

$$
\begin{array}{l}
l_{2} = l_{1}(1 - q_{1}) = 9700(1 - 0.020) = 9506 \\
l_{3} = l_{2}(1 - q_{2}) = 9506(1 - 0.020) = 9315.88 \\
l_{4} = l_{3} - d_{3} = 9315.88 - 232 = 9083.88 \\
l_{5} = l_{4}(1 - q_{4}) = 9083.88(1 - 0.026) = \boxed{8847.70} \quad \text{(B)}
\end{array}
$$

6.11. We need $l_{21}$ and $l_{23}$.

$$
\begin{array}{l}
l_{21} = 30,000 - 1,200 = 28,800 \\
l_{23} = 23,900 / (1 - 0.0700) = 25,698.92 \\
{}_{2}q_{21} = \frac{28,800 - 25,698.92}{28,800} = \boxed{0.1077} \quad \text{(D)}
\end{array}
$$

6.12. All of these expressions are fine except for (D), which should have $d_{65} + d_{66}$ in the numerator.

6.13. $l_{54} = 1000(1 - 0.020) - 32 - 30 - 28 = 890$. Then $4 / q_{50} = (890 / 1000)(0.028) = 0.02492$. For 800 people, $800(0.02492) = \boxed{19.936}$. (A)

6.14. They gave you superfluous information for year 2. It's the usual CAS type of humor—it's not that the answer cannot be determined from the given information (almost never the right answer choice), rather there is too much information provided.

We back out $l_7 = 20$, since everyone dies that year. We calculate $l_6 = l_5 - d_5 = 80$. $l_1 = 1000(0.875) = 875$. Then what the question is asking for is

$$
{}_{5/}q_{1} = \frac{l_{6} - l_{7}}{l_{1}} = \frac{80 - 20}{875} = \boxed{0.06857} \quad \text{(C)}
$$

6.15. For independent lifetimes, we multiply the likelihood for each life together to get the likelihood of the joint event.

For Dick, the condition is age 20, and death occurs at age 32, so we need $\frac{d_{32}}{l_{20}} = \frac{l_{32} - l_{33}}{l_{20}}$.

For Jane, the condition is age 21 and she survived to age 56, so we need $\frac{l_{56}}{l_{21}}$.

Looking up the Standard Ultimate Life Table, we find

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 128 -->

6. SURVIVAL DISTRIBUTIONS: PROBABILITY FUNCTIONS

|  x | lx  |
| --- | --- |
|  20 | 100,000.00  |
|  21 | 99,975.00  |
|  32 | 99,663.20  |
|  33 | 99,629.30  |
|  56 | 97,651.20  |

The answer is

$$
\left(\frac {99,663.20 - 99,629.30}{100,000.00}\right) \left(\frac {97,651.20}{99,975.00}\right) = \boxed{0.00033112}
$$

6.16. For Jack, we need  $(l_{65} - l_{90}) / l_{25}$ , and for Jill we need  $(l_{65} - l_{90}) / l_{30}$ . From the Standard Ultimate Life Table, we have

|  x | lx  |
| --- | --- |
|  25 | 99,871.1  |
|  30 | 99,727.3  |
|  65 | 94,579.7  |
|  90 | 41,841.1  |

$$
\left(\frac {94,579.7 - 41,841.1}{99,871.1}\right) \left(\frac {94,579.7 - 41,841.1}{99,727.3}\right) = \boxed{0.27926}
$$

6.17. We have to keep track of three cohorts of light bulbs: the ones installed at the ends of years 1, 2, and 3. From the life table, the unconditional probabilities of failure are  $q_{0} = 0.2$  in year 0,  $_{1|}q_{0} = 0.2$  in year 1, and  $_{2|}q_{0} = 0.3$  in year 3. Of the 2500 original bulbs, 500 apiece fail in years 1 and 2 and 750 in year 3. 500 new ones are installed at the end of year 1, and from those  $20\%$  fail each subsequent year; 100 apiece fail in years 2 and 3. Finally  $500 + 100 = 600$  are installed in year 2, of which 120 fail in year 3. The answer, the total number of bulbs failing in year 3, is  $750 + 100 + 120 = 970$ . (D). Here's a table with these results:

|   | Number installed | Failures year 1 | Failures year 2 | Failures year 3  |
| --- | --- | --- | --- | --- |
|  Installed initially | 2500 | 500 | 500 | 750  |
|  Installed at end of year 1 | 500 |  | 100 | 100  |
|  Installed at end of year 2 | 600 |  |  | 120  |
|  Total failures |  | 500 | 600 | 970  |

6.18.  $X$  is binomial with parameters 5000 and  $p_{80} = 4790 / 5000$ , so its variance is

$$
5000 \left(\frac {4790}{5000}\right) \left(1 - \frac {4790}{5000}\right) = \boxed{201.18}
$$

The variance is  $l_{80} \cdot p_{80} \cdot q_{80}$ . Notice that the variance of the number who die in the three years is the same.

6.19. The given fraction is

$$
\frac {20|55q|15}{55q|35} = \frac {20p_{15} 55q|35}{55q|35} = 20p_{15} = \frac {S_{0}(35)}{S_{0}(15)}
$$

By linear interpolation,  $S_0(15) = 0.7$  and  $S_0(35) = 0.48$ . So the quotient is  $0.48 / 0.7 = \boxed{0.685714}$ . (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 129 -->

QUIZ SOLUTIONS FOR LESSON 6
107

# Quiz Solutions

6-1. Use equation (6.1) to relate $S_{50}$ to $S_{40}$.

$$
S_{50}(30) = \frac{S_{40}(40)}{S_{40}(10)}
$$

$$
S_{40}(40) = 1.3 - 0.02(40) = 0.5
$$

$$
S_{40}(10) = 1 - 0.005(10) = 0.95
$$

$$
S_{50}(30) = \frac{0.5}{0.95} = \boxed{0.5263}
$$

6-2. Since $3/2q_{45} = 3p_{452}q_{48}$, we deduce $2q_{48} = (1/6)/(2/3) = 1/4$, and therefore $l_{50}/l_{48} = 1 - 2q_{48} = 3/4$ and $l_{48} = 450(4/3) = 600$. Then $l_{50} = l_{48} - d_{48} - d_{49}$, or $450 = 600 - 80 - d_{49}$, implying $d_{49} = \boxed{70}$.

![img-2.jpeg](_assets/Lesson 06 - Survival Distributions - Probability Functions/p129-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 130 -->

^{}[]
