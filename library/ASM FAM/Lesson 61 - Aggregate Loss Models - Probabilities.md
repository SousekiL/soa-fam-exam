<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 61 Aggregate Loss Models: Probabilities -->



<!-- page 1179 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 61

## Aggregate Loss Models: Probabilities

**Reading:** Loss Models Fifth Edition 9.3

In order to help us calculate the aggregate loss distribution, we will assume the distribution of the severities, the $X_{i}$'s, is discrete. This may sound strange, since usually we assume severities are continuous. However, a continuous distribution may be approximated by a discrete distribution.

Once we make the assumption that severities are discrete, aggregate losses are also discrete. To obtain the distribution of aggregate losses, we only need to calculate $\operatorname{Pr}(S = n)$ for every possible value $n$ of the aggregate loss distribution. Using the law of total probability,

$$
\Pr(S = n) = \sum_{k} \Pr(N = k) \Pr\left(\sum_{i=1}^{k} X_{i} = n\right) \tag{*}
$$

In principle, this expression can be calculated, although for high values of $n$ it may require an inordinate amount of computing power. There are sophisticated methods to simplify the computation. But we will not study them. We'll just discuss working out this calculation for small $n$.

We will use the following notations for the probability functions of the three distributions—frequency, severity, aggregate loss.

$$
\begin{array}{l}
p_{n} = \Pr(N = n) = f_{N}(n) \\
f_{n} = \Pr(X = n) = f_{X}(n) \\
g_{n} = \Pr(S = n) = f_{S}(n) \\
\end{array}
$$

To calculate $g_{n}$, we must sum up over all possibilities of $k$ claims summing up to $n$. In other words, we have the following version of (*):

$$
g_{n} = \sum_{k=0}^{\infty} p_{k} \sum_{i_{1} + \dots + i_{k} = n} f_{i_{1}} f_{i_{2}} \dots f_{i_{k}} \tag{**}
$$

The product of the $f_{i_i}$'s is called the $k$-fold convolution of the $f$'s, or $f^{*k}$. If the probability of a claim size of 0, or $f_0$, is zero, then the outer sum is finite, but if $f_0 \neq 0$, the outer sum is an infinite sum, since any number of zeroes can be included in the second sum.

On exams, you will only need to calculate $\operatorname{Pr}(S = n)$ for very low values of $N$. You will be able to use (*) or (**).

Here is an example of the calculation.

**EXAMPLE 61A** For an insurance coverage, the number of claims has a negative binomial distribution with mean 4 and variance 8. Claim size is distributed as follows:

|  Claim Size | Probability  |
| --- | --- |
|  1 | 0.50  |
|  2 | 0.40  |
|  3 | 0.10  |

Calculate $\operatorname{Pr}(S \leq 3)$.

**SOLUTION:** In order for the sum of claims to be less than 3, there cannot be more than 3 claims. The negative binomial



<!-- page 1180 -->

61. AGGREGATE LOSS MODELS: PROBABILITIES

has parameters  $\beta = 1$  and  $r = 4$ . We have:

$$
p _ {0} = \left(\frac {1}{2}\right) ^ {4} = \frac {1}{1 6}
$$

$$
p _ {1} = \left( \begin{array}{c} 4 \\ 1 \end{array} \right) \left(\frac {1}{2}\right) ^ {5} = \frac {1}{8}
$$

$$
p _ {2} = \left( \begin{array}{c} 5 \\ 2 \end{array} \right) \left(\frac {1}{2}\right) ^ {6} = \frac {5}{3 2}
$$

$$
p _ {3} = \left( \begin{array}{c} 6 \\ 3 \end{array} \right) \left(\frac {1}{2}\right) ^ {7} = \frac {5}{3 2}
$$

Then  $g_0 = p_0 = \frac{1}{16} = 0.0625$ . For  $S$  to equal 1, there must be one claim of size 1, so  $g_1 = p_1 f_1 = \frac{1}{8}(0.5) = \frac{1}{16} = 0.0625$ . For  $S$  to equal 2, there must be one claim of size 2 or two claims of size 1, so  $g_2 = \frac{5}{32}(0.5^2) + \frac{1}{8}(0.4) = 0.0890625$ . For  $S$  to equal 3, there must be one claim of size 3, or two claims of sizes 2 and 1 which can happen in two orders, or three claims of size 1. Then

$$
g _ {3} = \frac {1}{8} (0. 1) + \frac {5}{3 2} (0. 4) (0. 5) (2) + \frac {5}{3 2} (0. 5 ^ {3}) = 0. 0 9 4 5 3 1 2 5.
$$

Finally,  $\operatorname{Pr}(S \leq 3) = g_0 + g_1 + g_2 + g_3 = 0.0625 + 0.0625 + 0.0890625 + 0.09453125 = \boxed{0.30859375}$ .

![img-0.jpeg](_assets/Lesson 61 - Aggregate Loss Models - Probabilities/p1180-i0-img-0.jpeg)

Quiz 61-1 Claim counts and sizes on an insurance coverage are independent and have the following distribution:

|  Claim Counts  |   |
| --- | --- |
|  Number of claims | Probability  |
|  0 | 0.4  |
|  1 | 0.2  |
|  2 | 0.4  |
|  Claim Sizes  |   |
| --- | --- |
|  Claim size | Probability  |
|  100 | 0.3  |
|  200 | 0.5  |
|  400 | 0.1  |
|  1000 | 0.1  |

Let  $S$  be aggregate claims.

Calculate  $\operatorname{Pr}(S \leq 300)$ .

# Exercises

61.1. [1999 C3 Sample:14] You are given:

- An aggregate loss distribution has a compound Poisson distribution with expected number of claims equal to 1.25.
- Individual claim amounts can take only the values 1, 2, or 3, with equal probability.

Determine the probability that aggregate losses exceed 3.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1181 -->

EXERCISES FOR LESSON 61
1159

61.2. [M-F06:40] A compound Poisson distribution has $\lambda = 5$ and claim amount distribution as follows:

|  x | p(x)  |
| --- | --- |
|  100 | 0.80  |
|  500 | 0.16  |
|  1000 | 0.04  |

Calculate the probability that aggregate claims will be exactly 600.

(A) 0.022
(B) 0.038
(C) 0.049
(D) 0.060
(E) 0.070

61.3. [C-S07:8] Annual aggregate losses for a dental policy follow the compound Poisson distribution with $\lambda = 3$. The distribution of individual losses is:

|  Loss | Probability  |
| --- | --- |
|  1 | 0.4  |
|  2 | 0.3  |
|  3 | 0.2  |
|  4 | 0.1  |

Calculate the probability that aggregate losses in one year do not exceed 3.

(A) Less than 0.20
(B) At least 0.20, but less than 0.40
(C) At least 0.40, but less than 0.60
(D) At least 0.60, but less than 0.80
(E) At least 0.80

61.4. [3-F02:36] The number of claims in a period has a geometric distribution with mean 4. The amount of each claim $X$ follows $\operatorname{Pr}(X = x) = 0.25$, $x = 1, 2, 3, 4$. The number of claims and the claim amounts are independent. $S$ is the aggregate claim amount in the period.

Calculate $F_{S}(3)$.

(A) 0.27
(B) 0.29
(C) 0.31
(D) 0.33
(E) 0.35

61.5. The number of taxis arriving at an airport in a minute has a Poisson distribution with mean 4. Each taxi picks up 1 to 4 passengers, with the following probabilities:

|  Number of passengers | Probability  |
| --- | --- |
|  1 | 0.70  |
|  2 | 0.20  |
|  3 | 0.05  |
|  4 | 0.05  |

Calculate the probability that in one minute 4 or more passengers leave the airport by taxi.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1182 -->

61. AGGREGATE LOSS MODELS: PROBABILITIES

61.6. [151-82-93:12] (2 points) You are given:

i) Aggregate claims has a compound Poisson distribution with $\lambda = 0.8$.
ii) Individual claim amount distribution is

|  x | Pr(X = x)  |
| --- | --- |
|  1 | 0.5  |
|  2 | 0.3  |
|  3 | 0.2  |

iii) The probabilities for certain values of the aggregate claims, $S$, are:

|  x | Pr(S = x)  |
| --- | --- |
|  2 | 0.1438  |
|  3 | 0.1198  |
|  5 | 0.0294  |

Determine $\operatorname{Pr}(S = 4)$.

(A) 0.051
(B) 0.064
(C) 0.076
(D) 0.089
(E) 0.102

# Solutions

61.1. The probability of 0 is $e^{-1.25} = 0.2865048$. We'll factor this out of the other probabilities.

To get 1, there must be exactly 1 claim of size 1, so the probability is

$$
e^{-1.25} \frac{1.25}{3} = 0.416667 e^{-1.25}.
$$

To get 2, there must be 2 claims of size 1 or 1 claim of size 2, so the probability is

$$
e^{-1.25} \left( \left( \frac{1.25^2}{2} \right) \left( \frac{1}{9} \right) + \frac{1.25}{3} \right) = 0.503472 e^{-1.25}
$$

To get 3, there must be 3 claims of size 1 or 2 claims of sizes 1 and 2 (in either order) or 1 claim of size 3, so the probability is

$$
e^{-1.25} \left( \frac{1.25^3}{6} \left( \frac{1}{27} \right) + 2 \left( \frac{1.25^2}{2} \right) \left( \frac{1}{9} \right) + \left( \frac{1.25}{3} \right) \right) = 0.602334 e^{-1.25}
$$

Also, $e^{-1.25} = 0.2865048$. So the probability of more than 3 claims is

$$
1 - 0.2865048(1 + 0.41667 + 0.503472 + 0.602334) = 1 - 0.2865048(2.52247) = \boxed{0.2773}
$$

61.2. 600 is achieved in only two ways:

1. With 2 claims of 100 and 500, probability:

$$
e^{-5} \left( \frac{5^2}{2} \right) (0.80)(0.16)(2) = 3.2 e^{-5}
$$

where 2 is multiplied at the end because the claims can be in 2 orders.

2. With six 100's:

$$
e^{-5} \left( \frac{5^6}{6!} \right) (0.80^6) = 5.688889 e^{-5}
$$

The total probability is $8.888889 e^{-5} = \boxed{0.05989}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1183 -->

EXERCISE SOLUTIONS FOR LESSON 61
1161

61.3. We will do this directly rather than using the recursive formula. $e^{-3}$ appears in every aggregate probability of $k$, $g_{k}$, so we will ignore it until the end. If $p_k$ is the Poisson probability of $k$, let $q_{k} = p_{k}e^{3}$ and let $h_k = g_k e^3$.

$$
\begin{array}{l}
q _ {0} = 1 \quad q _ {1} = 3 \quad q _ {2} = \frac {3 ^ {2}}{2 !} = 4. 5 \quad q _ {3} = \frac {3 ^ {3}}{3 !} = 4. 5 \\
h _ {0} = 1 \\
h _ {1} = 3 (0. 4) = 1. 2 \\
h _ {2} = 3 (0. 3) + 4. 5 (0. 4 ^ {2}) = 1. 6 2 \\
h _ {3} = 3 (0. 2) + 4. 5 (2) (0. 4) (0. 3) + 4. 5 (0. 4 ^ {3}) = 1. 9 6 8 \\
\end{array}
$$

On the last line, we computed the probabilities of 1 claim of 3, 2 claims of 1 and 2, and 3 claims of 1. The total of the probabilities is

$$
e ^ {- 3} (1 + 1. 2 + 1. 6 2 + 1. 9 6 8) = 5. 7 8 8 e ^ {- 3} = \boxed {0. 2 8 8 2} \quad (\mathbf {B})
$$

61.4. You could use the recursive formula. An alternative is to work out all ways to get 3 or less.

For the geometric distribution, $p_0 = \frac{1}{1 + \beta} = 0.2$ and each successive $p$ is obtained by multiplying the previous one by 0.8: $p_1 = 0.16$, $p_2 = 0.128$, $p_3 = 0.1024$. With one claim, there are three ways to get 3 or less (probability 0.75). With two claims, there are three ways to get a sum 3 or less $(1 + 2, 2 + 1, \text{or } 1 + 1)$, and with three claims, there's one way to get a sum of 3 or less $(1 + 1 + 1)$. Adding these all up:

$$
F _ {S} (3) = 0. 2 + 0. 1 6 (3) (0. 2 5) + 0. 1 2 8 (3) (0. 2 5 ^ {2}) + 0. 1 0 2 4 (1) (0. 2 5 ^ {3}) = \boxed {0. 3 4 5 6} \quad (\mathbf {E})
$$

61.5. Using the recursive formula:

$$
\begin{array}{l}
g _ {0} = e ^ {- 4} \\
g _ {1} = 4 (0. 7) e ^ {- 4} = 2. 8 e ^ {- 4} \\
g _ {2} = 2 \left((0. 7) (2. 8) + 2 (0. 2)\right) e ^ {- 4} = 4. 7 2 e ^ {- 4} \\
g _ {3} = \frac {4}{3} \left((0. 7) (4. 7 2) + 2 (0. 2) (2. 8) + 3 (0. 0 5)\right) e ^ {- 4} = 6. 0 9 8 6 6 7 e ^ {- 4} \\
\end{array}
$$

Using convolutions:

$$
\begin{array}{l}
g _ {1} = (4 e ^ {- 4}) (0. 7) = 2. 8 e ^ {- 4} \\
g _ {2} = (8 e ^ {- 4}) (0. 7 ^ {2}) + (4 e ^ {- 4}) (0. 2) = 4. 7 2 e ^ {- 4} \\
g _ {3} = \left(\frac {3 2}{3} e ^ {- 4}\right) (0. 7 ^ {3}) + (8 e ^ {- 4}) (2) (0. 7) (0. 2) + 4 e ^ {- 4} (0. 0 5) = 6. 0 9 8 6 6 7 e ^ {- 4} \\
\end{array}
$$

Either way, $\operatorname*{Pr}(N\geq 4) = 1 - (1 + 2.8 + 4.72 + 6.098667)e^{-4} = 1 - 14.61867e^{-4} = \boxed{0.73225}$.

61.6. Consider all ways $S$ could equal 4. Either four 1's, one 2 and two 1's (three orders), two 2's, or one 3 and one 1 (two orders).

$$
\begin{array}{l}
\Pr (1, 1, 1, 1) = e ^ {- 0. 8} \left(\frac {0 . 8 ^ {4}}{4 !}\right) (0. 5 ^ {4}) = 0. 0 0 1 0 6 7 e ^ {- 0. 8} \\
\Pr (2, 1, 1) = 3 e ^ {- 0. 8} \left(\frac {0 . 8 ^ {3}}{3 !}\right) (0. 3) (0. 5 ^ {2}) = 0. 0 1 9 2 e ^ {- 0. 8} \\
\Pr (2, 2) = e ^ {- 0. 8} \left(\frac {0 . 8 ^ {2}}{2 !}\right) (0. 3 ^ {2}) = 0. 0 2 8 8 e ^ {- 0. 8} \\
\Pr (3, 1) = 2 e ^ {- 0. 8} \left(\frac {0 . 8 ^ {2}}{2 !}\right) (0. 2) (0. 5) = 0. 0 6 4 e ^ {- 0. 8} \\
\Pr (S = 4) = (0. 0 0 1 0 6 7 + 0. 0 1 9 2 + 0. 0 2 8 8 + 0. 0 6 4) e ^ {- 0. 8} = 0. 1 1 3 0 6 7 e ^ {- 0. 8} = \boxed {0. 0 5 0 8 0 4} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1184 -->

61. AGGREGATE LOSS MODELS: PROBABILITIES

# Quiz Solutions

61-1. The probability of aggregate claims of 0 is 0.4. The probability of aggregate claims of 100 is $(0.2)(0.3) = 0.06$.

The probability of aggregate claims of 200 is the sum of the probabilities of two claims of 100 and one claim of 200, or

$$
f_{S}(200) = 0.2(0.5) + 0.4(0.3^{2}) = 0.136
$$

The probability of aggregate claims of 300 is the probability of two claims of 100 and 200, or

$$
f_{S}(300) = 2(0.4)(0.3)(0.5) = 0.12
$$

The sum of these probabilities is $\operatorname{Pr}(S \leq 300) = 0.4 + 0.06 + 0.136 + 0.12 = \boxed{0.716}$.

![img-1.jpeg](_assets/Lesson 61 - Aggregate Loss Models - Probabilities/p1184-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
