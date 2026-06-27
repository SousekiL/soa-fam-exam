<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 56 Discrete Distributions -->



<!-- page 1079 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 56

## Discrete Distributions

Reading: Loss Models Fifth Edition 6.5–6.6

### 56.1 The $(a,b,0)$ class

Discrete distributions are useful for modeling frequency. Three basic distributions are Poisson, negative binomial, and binomial. Probabilities, moments, and similar information for them are in Loss Models Appendix B, which you get an excerpt of at the exam.

Let $p_n = \operatorname{Pr}(N = n)$.

A Poisson distribution with parameter $\lambda > 0$ is defined by

$$
p_n = e^{-\lambda} \frac{\lambda^n}{n!} \quad \lambda > 0
$$

The mean and variance are $\lambda$.

A sum of $n$ independent Poisson random variables $N_1, \ldots, N_n$ with parameters $\lambda_1, \ldots, \lambda_n$ has a Poisson distribution whose parameter is $\sum_{i=1}^{n} \lambda_i$.

Another useful property of the Poisson distribution is "thinning". If a count of events has a Poisson distribution, and you count the number of those events that have a special property, that count will have a Poisson distribution as well. For example if the number of claims has a Poisson distribution with mean $\lambda$, and the probability that a claim is from a person younger than 30 is $1/4$, then the number of claims from persons 30 or younger has a Poisson distribution with mean $\lambda/4$.

A negative binomial distribution with parameters $r$ and $\beta$ is defined by

$$
p_n = \binom{n - 1 + r}{n} \left(\frac{1}{1 + \beta}\right)^r \left(\frac{\beta}{1 + \beta}\right)^n \quad \beta > 0, r > 0
$$

The mean is $r\beta$ and the variance is $r\beta(1 + \beta)$. Note that the variance is always greater than the mean. The above parametrization is unusual; you may have learned a $k, p$ parametrization in your probability course. However, this parametrization is convenient when we obtain the negative binomial as a gamma mixture of Poissons in the next lesson.

Also note that $r$ must be greater than 0, but need not be an integer. The general definition of a binomial coefficient for any real numerator and a non-negative integer denominator is

$$
\binom{x}{n} = \frac{x(x - 1) \cdots (x - n + 1)}{n!}
$$

The appendix to the textbook (which you get on the exam) writes out this product rather than using a binomial coefficient, but I will occasionally use the convenient binomial coefficient notation.

A special case of the negative binomial distribution is the geometric distribution, which is a negative binomial distribution with $r = 1$. By the above formulas,

$$
p_0 = \frac{1}{1 + \beta}
$$

and

$$
p_n = \left(\frac{\beta}{1 + \beta}\right) p_{n-1}
$$



<!-- page 1080 -->

56. DISCRETE DISTRIBUTIONS

so the probabilities follow a geometric progression with ratio $\beta/(1+\beta)$. To calculate $\operatorname{Pr}(N \geq n)$, we can sum the geometric series up:

$$
\Pr(N \geq n) = \sum_{i=n}^{\infty} \left(\frac{1}{1+\beta}\right) \left(\frac{\beta}{1+\beta}\right)^i = \left(\frac{\beta}{1+\beta}\right)^n \tag{56.1}
$$

Therefore, the geometric distribution is the discrete counterpart of the exponential distribution, and has a similar memoryless property. Namely

$$
\Pr(N \geq n + k \mid N \geq n) = \Pr(N \geq k)
$$

A sum of $n$ independent negative binomial random variables $N_1, \ldots, N_n$ having the same $\beta$ and parameters $r_1, \ldots, r_n$ has a negative binomial distribution with parameters $\beta$ and $\sum_{i=1}^{n} r_i$. One way to remember that you need the same $\beta$'s is that the variance of the sum has to be the sum of the variances, and this wouldn't work with summing $\beta$'s since the variance is a quadratic in $\beta$, namely $r\beta(1 + \beta)$.

A binomial distribution with parameters $m$ and $q$ is defined by

$$
p_n = \binom{m}{n} q^n (1-q)^{m-n} \quad \text{on a positive integer, } 0 < q < 1
$$

and has mean $mq$ and variance $mq(1-q)$. Thus its variance is less than its mean. Also, it has finite support; it is zero for $n > m$.

A sum of $n$ independent binomial random variables $N_1, \ldots, N_n$ having the same $q$ and parameters $m_1, \ldots, m_n$ has a binomial distribution with parameters $q$ and $\sum_{i=1}^{n} m_i$. One way to remember that you need the same $q$'s is that the variance of the sum has to be the sum of the variances, and this wouldn't work with summing $q$'s since the variance is a quadratic in $q$, $mq(1-q)$.

Given the mean and variance of a distribution, you can back out the parameters. Moreover, you can tell which distribution to use by seeing whether the variance is greater than the mean (negative binomial), equal (Poisson), or less than the mean (binomial). So quickly, if one of these distributions has mean 10 and variance 30, which distribution is it and what are its parameters? (Answer below)

These three frequency distributions are the complete set of distributions in the $(a, b, 0)$ class. This class is defined by the following property. If we let $p_k = \operatorname{Pr}(X = k)$, then,

$$
\frac{p_k}{p_{k-1}} = a + \frac{b}{k}
$$

$a$ is positive for the negative binomial distribution (how ironic!) and equal to $\frac{\beta}{1+\beta}$; it is 0 for the Poisson; and it is negative for the binomial distribution. Thus, given that a random variable follows a distribution from the $(a,b,0)$ class, the sign of $a$ determines which distribution it follows.

For the Poisson distribution, $b = \lambda$. For the geometric distribution, which is a special case of the negative binomial distribution, $b = 0$.

The formulas for $a$ and $b$ all appear in the tables you are given on the exam, so you don't have to memorize them. For convenience, they are duplicated in Table 56.1 on page 1059.

For a distribution in the $(a, b, 0)$ class, the values of $p_k$ for three consecutive values of $k$ allow you to determine the exact distribution, since you can set up two equations in two unknowns ($a$ and $b$). Similarly, knowing $p_k$ for two pairs of consecutive values allows determination of $a$ and $b$.

**EXAMPLE 56A.** Claim frequency follows a distribution in the $(a, b, 0)$ class. You are given that

i) The probability of 4 claims is 0.066116.
ii) The probability of 5 claims is 0.068761.
iii) The probability of 6 claims is 0.068761.

Calculate the probability of no claims.

1
(\xi = j! \cdot \zeta = \lambda \cdot \text{pruwoqy aunfaw} \cdot \text{awsu})
SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1081 -->

56.1. THE
(a,b,0)
CLASS

Table 56.1: Formula summary for members of the  $(a,b,0)$  class

|   | Poisson | Binomial | Negative binomial | Geometric  |
| --- | --- | --- | --- | --- |
|  pn | e-λλn/n↑ | (mn)qn(1-q)m-n | (n+r-1)n(1/1+β)n/(β/1+β)n | βn/(1+β)n+1  |
|  Mean | λ | mq | rβ | β  |
|  Variance | λ | mq(1-q) | rβ(1+β) | β(1+β)  |
|  a | 0 | -q/1-q | β/1+β | β/1+β  |
|  b | λ | (m+1)q/1-q | (r-1)β/1+β | 0  |

SOLUTION: First we solve for  $a$  and  $b$

$$
a + \frac {b}{5} = \frac {0 . 0 6 8 7 6 1}{0 . 0 6 6 1 1 6}
$$

$$
a + \frac {b}{6} = 1
$$

$$
\frac {b}{3 0} = \frac {0 . 0 6 8 7 6 1}{0 . 0 6 6 1 1 6} - 1 = 0. 0 4 0 0
$$

$$
b = 1. 2
$$

$$
a = 1 - \frac {b}{6} = 0. 8
$$

Positive  $a$  means that this is a negative binomial distribution. We now solve for  $r$  and  $\beta$ .

$$
a = 0. 8 = \frac {\beta}{1 + \beta}
$$

$$
\beta = 4
$$

$$
b = (r - 1) \frac {\beta}{1 + \beta} = (r - 1) a
$$

$$
r = 1 + \frac {b}{a} = 2. 5
$$

$$
p _ {0} = \left(\frac {1}{1 + \beta}\right) ^ {r} = 0. 2 ^ {2. 5} = \boxed {0. 0 1 7 8 9}
$$

![img-0.jpeg](_assets/Lesson 56 - Discrete Distributions/p1081-i0-img-0.jpeg)

Quiz 56-1 For a discrete distribution in the  $(a,b,0)$  class, you are given

i) The probability of 2 is 0.258428.
ii) The probability of 3 is 0.137828.
iii) The probability of 4 is 0.055131.

Determine the probability of 0.

Sometimes the  $(a,b,0)$  formula will be more convenient for computing successive probabilities than computing them directly. This is particularly true for the Poisson distribution, for which  $a = 0$  and  $b = \lambda$ ; for a Poisson with  $\lambda = 6$ , if you already know that  $p_3 = 0.089235$ , then compute  $p_4 = p_3(\lambda /4) = 1.5(0.089235) = 0.133853$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1082 -->

56. DISCRETE DISTRIBUTIONS

# Moments

The tables you get on the exam provide means and variances for the discrete distributions we've discussed. They also provide the following formulas for the mean of a random variable having the $(a,b,0)$ distribution:

$$
\mathbf {E} [ N ] = \frac {a + b}{1 - a} \tag {56.2}
$$

$$
\operatorname {V a r} (N) = \frac {a + b}{(1 - a) ^ {2}} \tag {56.3}
$$

These formulas are provided in the distribution tables you get at the exam at the beginning of Section B.2. Formula (56.2) is the more important one, in that it may save a little work in a question like the following.

**EXAMPLE 56B** For a random variable $N$ following a distribution in the $(a,b,0)$ class, you are given

i) $\operatorname{Pr}(N = 2) = 0.03072$
ii) $\operatorname{Pr}(N = 3) = 0.04096$
iii) $\operatorname{Pr}(N = 4) = 0.049152$

Calculate $\mathbf{E}[N]$.

**SOLUTION**: Back out $a$ and $b$.

$$
a + \frac {b}{3} = \frac {0 . 0 4 0 9 6}{0 . 0 3 0 7 2} = \frac {4}{3}
$$

$$
a + \frac {b}{4} = \frac {0 . 0 4 9 1 5 2}{0 . 0 4 0 9 6} = 1. 2
$$

$$
\frac {b}{1 2} = \left(\frac {4}{3} - 1. 2\right) = \frac {2}{1 5}
$$

$$
b = \frac {2 4}{1 5} = 1. 6
$$

$$
a = 1. 2 - \frac {1 . 6}{4} = 0. 8
$$

Then the mean is

$$
\mathbf {E} [ N ] = \frac {a + b}{1 - a} = \frac {0 . 8 + 1 . 6}{1 - 0 . 8} = \boxed {1 2}
$$

![img-1.jpeg](_assets/Lesson 56 - Discrete Distributions/p1082-i0-img-1.jpeg)

**Quiz 56-2** For a distribution from the $(a,b,0)$ class, you are given that $p_1 = 0.256$, $p_2 = 0.0768$, and $p_3 = 0.02048$.

Determine the mean of the distribution.

# 56.2 The $(a,b,1)$ class

Material on the $(a,b,1)$ class was originally in Course 3 in the 2000 syllabus, but was removed in 2002. When they moved severity, frequency, and aggregate loss material to Exam C/4 in 2007, they added material on the $(a,b,1)$ class back to the syllabus. They've expanded the formula tables you get at the exam to include information about $(a,b,1)$ distributions. There were no questions on the $(a,b,1)$ class (or the $(a,b,0)$ class for that matter) on the Spring 2007 exam, the only released exam after the syllabus change. However, students have reported at least two distinct $(a,b,1)$ questions from the question bank used in recent exams. So this topic has some probability of appearing on your exam.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1083 -->

56.2. THE
(a,b,1)
CLASS

Often, special treatment must be given to the probability of zero claims, and the three discrete distributions of the  $(a,b,0)$  class are inadequate because they do not give appropriate probability to 0 claims. The  $(a,b,1)$  class consists of distributions for which  $p_0$  is arbitrary, but the  $(a,b,0)$  relationship holds above 1; in other words

$$
\frac {p _ {k}}{p _ {k - 1}} = a + \frac {b}{k} \text { for } k = 2, 3, 4, \dots
$$

but not for  $k = 1$ .

One way to obtain a distribution in this class is to take a distribution from the  $(a,b,0)$  class and truncate it at 0, i.e., make the probability of 0 equal to zero, and then scale all the other probabilities so that they add up to 1. To avoid confusion, let  $p_n$  be the probabilities from the  $(a,b,0)$  class distribution we start with and  $p_n^T$  be the probabilities of the new distribution. We let  $p_0^T = 0$ , and multiply the probabilities  $p_n$ ,  $n \geq 1$ , by  $\frac{1}{1 - p_0}$  so that they sum up to 1; in other words,

$$
p _ {n} ^ {T} = \frac {p _ {n}}{1 - p _ {0}} \text { for } n > 0.
$$

These distributions are called zero-truncated distributions.

Now let's use the notation  $p_k^M$  for the probabilities of the new distribution. We can generalize the above by assigning  $p_0^M$  some constant  $1 - c$  and then multiplying  $p_n$ ,  $n \geq 1$ , by  $\frac{c}{1 - p_0}$  so that they add up to 1. Such a distribution is called a zero-modified distribution, with the zero-truncated distributions a special case where  $c = 1$ . Comparing truncated and modified probabilities:

$$
p _ {n} ^ {M} = (1 - p _ {0} ^ {M}) p _ {n} ^ {T} \qquad n > 0
$$

When  $p_0^M > p_0$ , a zero-modified distribution is sometimes called a zero-inflated distribution.

EXAMPLE 56C For a distribution from the  $(a,b,1)$  class,  $p_1^M = 0.4$ ,  $p_2^M = 0.2$ ,  $p_3^M = 0.1$ .

Determine  $p_0^M$ .

SOLUTION: We will use superscript  $M$  for the probabilities of this distribution, and unsuperscripted variables will denote probabilities of the related  $(a,b,0)$  distribution.

Since  $\frac{p_0^M}{p_1^M} = 0.5 = a + \frac{b}{2}$  and  $\frac{p_2^M}{p_3^M} = 0.5 = a + \frac{b}{3}$ , we conclude that  $b = 0$  and  $a = 0.5$ . This is a zero-modified geometric distribution, since  $b = 0$  implies the distribution is geometric. For a non-modified geometric distribution,  $a = \frac{\beta}{1 + \beta}$ , so  $\beta = 1$  and for the geometric  $p_0 = \frac{1}{1 + \beta} = 0.5$  and  $p_1 = \frac{\beta}{(1 + \beta)^2} = 0.25$ . Then the ratio of each modified probability to the  $(a,b,0)$  probability is  $\frac{c}{1 - p_0}$ , so  $\frac{c}{1 - p_0} = \frac{p_1^M}{p_1} = \frac{0.4}{0.25} = \frac{8}{5}$ . By the definition of  $c$  as  $1 - p_0^M$ ,

$$
\frac {1 - p _ {0} ^ {M}}{1 - p _ {0}} = \frac {8}{5}
$$

$$
\frac {1 - p _ {0} ^ {M}}{0 . 5} = \frac {8}{5}
$$

$$
p _ {0} ^ {M} = \boxed {0. 2}
$$

The zero-truncated geometric distribution has the special property that it is the same as an unmodified geometric distribution shifted by 1. This means that its mean is 1 more than the mean of an unmodified distribution, or  $1 + \beta$ , and its variance is the same as the variance of an unmodified distribution, or  $\beta(1 + \beta)$ .

#

Quiz 56-3

For a random variable
N
 with a zero-truncated geometric distribution has
p_1^T = 0.6
.

Calculate
\operatorname{Pr}(N > 10)
.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1084 -->

56. DISCRETE DISTRIBUTIONS

In addition to modifications of $(a,b,0)$ distributions, the $(a,b,1)$ class includes an extended negative binomial distribution with $-1 < r < 0$; the negative binomial distribution only allows $r > 0$. This extended distribution is called the ETNB (extended truncated negative binomial), even though it may be zero-modified rather than zero-truncated.

**EXAMPLE 56D** A random variable $N$ follows an extended truncated negative binomial distribution. You are given:

$\operatorname{Pr}(N = 0) = 0$

$\operatorname{Pr}(N = 1) = 0.6195$

$\operatorname{Pr}(N = 2) = 0.1858$

$\operatorname{Pr}(N = 3) = 0.0836$

Calculate the mean of the distribution.

**SOLUTION**: Set up the equations for $a$ and $b$.

$$
\begin{array}{l}
a + \frac{b}{2} = \frac{0.1858}{0.6195} = 0.3 \\
a + \frac{b}{3} = \frac{0.0836}{0.1858} = 0.45 \\
\frac{b}{6} = -0.15 \\
b = -0.9 \quad a = 0.75 \\
\end{array}
$$

Then solve for $r$ and $\beta$, using the formulas in the tables.

$$
\begin{array}{l}
a = 0.75 = \frac{\beta}{1 + \beta} \\
\beta = \frac{0.75}{1 - 0.75} = 3 \\
b = -0.9 = (r - 1)a \\
r = 1 + \frac{-0.9}{0.75} = -0.2 \\
\end{array}
$$

Using the formula for the mean in the tables,

$$
\mathbf{E}[N] = \frac{r\beta}{1 - (1 + \beta)^{-r}} = \frac{-0.2(3)}{1 - 4^{0.2}} = \boxed{1.8779}
$$

Taking the limit of $r \to 0$, we get the logarithmic distribution; the zero-truncated form has one parameter $\beta$ and probability function

$$
p_n^T = \frac{\left(\beta / (1 + \beta)\right)^n}{n \ln(1 + \beta)} \quad \text{for } n = 1, 2, 3, \ldots
$$

and the zero-modified form is obtained by setting $p_0^M = 1 - c$ and multiplying all other probabilities by $c$. This distribution is called logarithmic for good reason; if we let $u = \frac{\beta}{1 + \beta}$, then each probability $p_n^M = p_1^M \left( \frac{u^{n-1}}{n} \right)$. This sequence has a logarithmic pattern (think of the Taylor expansion of $-\ln(1 - u)$).

For the ETNB with $-1 < r < 0$ and taking the limit of $\beta \to \infty$, the distribution is sometimes called the Sibuya distribution. No moments exist for it. This distribution is not listed separately in the tables, so let's discuss the truncated version of it a little. To calculate $p_1^T$, the formula in the tables, factoring out $1 + \beta$ in the denominator, is

$$
p_1^T = \frac{r\beta}{(1 + \beta) \left((1 + \beta)^r - 1\right)}
$$

When $\beta \to \infty$, then $\beta / (1 + \beta) \to 1$. Since $r < 0$, it follows that $(1 + \beta)^r \to 0$. So we have $p_1^T = -r$ for a Sibuya. Also note that $a = 1$ and $b = r - 1$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1085 -->

56.2. THE
(a,b,1)
CLASS

EXAMPLE 56E A zero-truncated discrete random variable follows a Sibuya distribution with  $r = -0.5$ .

Calculate  $p_k^T$  for  $k = 1, \ldots, 5$ .

SOLUTION: We have  $p_1^T = -r = 0.5$ ,  $a = 1$ , and  $b = r - 1 = -1.5$ , so

$$
p _ {2} ^ {T} = 0. 5 \left(1 - \frac {1 . 5}{2}\right) = 0. 5 (0. 2 5) = 0. 1 2 5
$$

$$
p _ {3} ^ {T} = 0. 1 2 5 \left(1 - \frac {1 . 5}{3}\right) = 0. 1 2 5 (0. 5) = 0. 0 6 2 5
$$

$$
p _ {4} ^ {T} = 0. 0 6 2 5 \left(1 - \frac {1 . 5}{4}\right) = 0. 0 6 2 5 (0. 6 2 5) = 0. 0 3 9 0 6 2 5
$$

$$
p _ {5} ^ {T} = 0. 0 3 9 0 6 2 5 \left(1 - \frac {1 . 5}{5}\right) = 0. 0 3 9 0 6 2 5 (0. 7) = 0. 0 2 7 3 4 3 7 5
$$

You should be able to go back and forth between  $a$  and  $b$  and the parameters of the distribution, using the tables.

The means and variances of the zero-truncated distributions are given in the tables. Zero-modified distributions are a mixture of a zero-truncated distribution with weight  $c$  and a degenerate distribution at zero (one which has  $p_0 = 1$ ) with mean and variance 0 with weight  $1 - c$ . Therefore, if the mean of the zero-truncated distribution is  $m$  and the variance  $v$ , the mean of the zero-modified distribution is  $cm$ . Letting  $I$  be the condition of being in the first or second component of the mixture, the variance, by the conditional variance formula, is

$$
\operatorname {V a r} (N) = \operatorname {V a r} \left(\mathbf {E} [ N \mid I ]\right) + \mathbf {E} \left[ \operatorname {V a r} (N \mid I) \right] = \operatorname {V a r} (0, m) + \mathbf {E} [ 0, v ] = c (1 - c) m ^ {2} + c v
$$

where  $\operatorname{Var}(0, m)$  was computed by the Bernoulli shortcut (page 52).

Here is a summary of the mean and variance formulas for zero-modified distributions:

For  $N$  a zero-modified random variable,

$$
\mathbf {E} [ N ] = c m \tag {56.4}
$$

$$
\operatorname {V a r} (N) = c (1 - c) m ^ {2} + c v \tag {56.5}
$$

where

-  $c$  is  $1 - p_0^M$ .
-  $m$  is the mean of the corresponding zero-truncated distribution.
-  $v$  is the variance of the corresponding zero-truncated distribution.

Anyhow, the tables include instructions for calculating the mean and variance of zero-modified distributions.

EXAMPLE 56F For a discrete random variable  $N$ , you are given

i)  $p_k = \operatorname{Pr}(N = k)$ .
ii)  $p_0 = 0.8$
iii)  $p_k = p_{k-1} / (4k)$  for  $k > 1$

Calculate the mean and variance of the distribution.

SOLUTION:  $a = 0$  making this a zero-modified Poisson.  $b = \lambda = \frac{1}{4}$ . For the zero-truncated distribution, the mean is

$$
\frac {\lambda}{1 - e ^ {- \lambda}} = \frac {0 . 2 5}{1 - e ^ {- 0 . 2 5}} = 1. 1 3 0 2 0 3
$$

and the variance is

$$
\frac {\lambda (1 - (\lambda + 1) e ^ {- \lambda})}{(1 - e ^ {- \lambda}) ^ {2}} = \frac {0 . 2 5 (1 - 1 . 2 5 e ^ {- 0 . 2 5})}{(1 - e ^ {- 0 . 2 5}) ^ {2}} = \frac {0 . 0 0 6 6 2 4 7 6}{0 . 0 4 8 9 2 9 1} = 0. 1 3 5 3 9 5
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1086 -->

56. DISCRETE DISTRIBUTIONS

The mean of the zero-modified Poisson is $\mathbf{E}[N] = (1 - p_0)(1.130203) = 0.2(1.130203) = 0.22604$ and the variance is

$$
\operatorname {V a r} (N) = (0. 2) (0. 8) \left(1. 1 3 0 2 0 3 ^ {2}\right) + (0. 2) (0. 1 3 5 3 9 5) = \boxed {0. 2 3 1 4 6}
$$

# Exercises

$(a,b,0)$ class

56.1. [4B-S92:1] (1 point) Which of the following are true?

I. The mean of the binomial distribution is less than the variance.
II. The mean of the Poisson distribution is equal to the variance.
III. The mean of the negative binomial distribution is greater than the variance.

(A) I only

(B) II only

(C) III only

(D) I, II, and III

(E) The correct answer is not given by (A), (B), (C), or (D).

56.2. [CAS3-S06:31] $N$ is a discrete random variable from the $(a,b,0)$ class of distributions. The following information is known about the distribution:

i) $\operatorname{Pr}(N = 0) = 0.327680$
ii) $\operatorname{Pr}(N = 1) = 0.327680$
iii) $\operatorname{Pr}(N = 2) = 0.196608$
iv) $\mathbf{E}[N] = 1.25$

Based on this information, which of the followig are true statements?

I. $\operatorname{Pr}(N = 3) = 0.107965$
II. $N$ is from a binomial distribution.
III. $N$ is from a negative binomial distribution.

(A) I only

(B) II only

(C) III only

(D) I and II

(E) I and III

56.3. For a distribution in the $(a,b,0)$ class, you are given that $p_1 = 0.6p_0$ and $p_2 = 0.4p_1$. Determine $p_0$.
56.4. For a distribution from the $(a,b,0)$ class you are given $p_2 / p_1 = 0.25$ and $p_4 / p_3 = 0.225$. Determine $p_2$.
56.5. [4B-F98:2] (2 points) The random variable $X$ has a Poisson distribution with mean $n - \frac{1}{2}$, where $n$ is a positive integer greater than 1.

Determine the mode of $X$.

(A) $n - 2$

(B) $n - 1$

(C) $n$

(D) $n + 1$

(E) $n + 2$

56.6. For a distribution from the $(a,b,0)$ class, you are given that $p_1 = 0.02835$, $p_2 = 0.1323$, and $p_3 = 0.3087$. Determine $p_4$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1087 -->

EXERCISES FOR LESSON 56
1065

56.7. For an auto collision coverage, frequency of claims follows a distribution from the $(a,b,0)$ class. You are given:

i) The probability of 1 claim is 0.19245.
ii) The probability of 2 claims is 0.09623.
iii) The probability of 3 claims is 0.05346.

Determine the average number of claims.

56.8. [3-S01:25, FAM-S Sample Question #30] For a discrete probability distribution, you are given the recursion relation

$$
p(k) = \frac{2}{k} \times p(k-1), \qquad k = 1, 2, \ldots
$$

Determine $p(4)$.

(A) 0.07
(B) 0.08
(C) 0.09
(D) 0.10
(E) 0.11

56.9. [3-F02:28, FAM-S Sample Question #22] $X$ is a discrete random variable with a probability function which is a member of the $(a,b,0)$ class of distributions.

You are given:

i) $P(X = 0) = P(X = 1) = 0.25$
ii) $P(X = 2) = 0.1875$

Calculate $P(X = 3)$.

(A) 0.120
(B) 0.125
(C) 0.130
(D) 0.135
(E) 0.140

56.10. [CAS3-F03:14] The Independent Insurance Company insures 25 risks, each with a $4\%$ probability of loss. The probabilities of loss are independent.

On average, how often would 4 or more risks have losses in the same year?

(A) Once in 13 years
(B) Once in 17 years
(C) Once in 39 years
(D) Once in 60 years
(E) Once in 72 years

56.11. [CAS3-F04:22] An insurer covers 60 independent risks. Each risk has a $4\%$ probability of loss in a year.

Calculate how often 5 or more risks would be expected to have losses in the same year.

(A) Once in 3 years
(B) Once in 7 years
(C) Once in 11 years
(D) Once in 14 years
(E) Once in 17 years

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1088 -->

56. DISCRETE DISTRIBUTIONS

56.12. [CAS3-F03:12] A driver is selected at random. If the driver is a "good" driver, he is from a Poisson population with a mean of 1 claim per year. If the driver is a "bad" driver, he is from a Poisson population with a mean of 5 claims per year. There is equal probability that the driver is either a "good" driver or a "bad" driver.

If the driver had 3 claims last year, calculate the probability that the driver is a "good" driver.

(A) Less than 0.325
(B) At least 0.325, but less than 0.375
(C) At least 0.375, but less than 0.425
(D) At least 0.425, but less than 0.475
(E) At least 0.475

56.13. [CAS3-F03:18] A new actuarial student analyzed the claim frequencies of a group of drivers and concluded that they were distributed according to a negative binomial distribution and that the two parameters, $r$ and $\beta$, were equal.

An experienced actuary reviewed the analysis and pointed out the following:

"Yes, it is a negative binomial distribution. The $r$ parameter is fine, but the value of $\beta$ is wrong. Your parameters indicate that $\frac{1}{9}$ of the drivers should be claim-free, but in fact, $\frac{4}{9}$ of them are claim-free."

Based on this information, calculate the variance of the corrected negative binomial distribution.

(A) 0.50
(B) 1.00
(C) 1.50
(D) 2.00
(E) 2.50

56.14. [CAS3-S04:32] Which of the following statements are true about the sums of discrete, independent random variables?

1. The sum of two Poisson random variables is always a Poisson random variable.
2. The sum of two negative binomial random variables with parameters $(r, \beta)$ and $(r', \beta')$ is a negative binomial random variable if $r = r'$.
3. The sum of two binomial random variables with parameters $(m, q)$ and $(m', q')$ is a binomial random variable if $q = q'$.

(A) None of 1, 2, or 3 is true.
(B) 1 and 2 only
(C) 1 and 3 only
(D) 2 and 3 only
(E) 1, 2, and 3

56.15. [CAS3-F04:23] Dental Insurance Company sells a policy that covers two types of dental procedures: root canals and fillings. There is a limit of 1 root canal per year and a separate limit of 2 fillings per year.

The number of root canals a person needs in a year follows a Poisson distribution with $\lambda = 1$, and the number of fillings a person needs in a year is Poisson with $\lambda = 2$. The company is considering replacing the single limits with a combined limit of 3 claims per year, regardless of the type of claim.

Determine the change in the expected number of claims per year if the combined limit is adopted.

(A) No change
(B) More than 0.00, but less than 0.20 claims
(C) At least 0.20, but less than 0.25 claims
(D) At least 0.25, but less than 0.30 claims
(E) At least 0.30 claims

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1089 -->

EXERCISES FOR LESSON 56
1067

56.16. [CAS3-S05:28] You are given a negative binomial distribution with $r = 2.5$ and $\beta = 5$.

Determine the value of $k$ for which $p_k$ take on its largest value.

(A) Less than 7
(B) At least 7, but less than 8
(C) At least 8, but less than 9
(D) At least 9, but less than 10
(E) At least 10

56.17. [4-F01:36] For an insurance policy, you are given:

i) The policy limit is 1,000,000 per loss, with no deductible.
ii) Expected aggregate losses are 2,000,000 annually.
iii) The number of losses exceeding 500,000 follows a Poisson distribution.
iv) The claim severity distribution has

$\operatorname{Pr}(\mathrm{Loss} > 500,000) = 0.0106$

$\mathbf{E}\left[\min (\mathrm{Loss};500,000)\right] = 20,133$

$\mathbf{E}\left[\min (\mathrm{Loss};1,000,000)\right] = 23,759$

Determine the probability that no losses will exceed 500,000 during 5 years.

(A) 0.01
(B) 0.02
(C) 0.03
(D) 0.04
(E) 0.05

56.18. For a discrete probability distribution, you are given that

$$
p_k = p_{k-1} \left( \frac{1}{k} - \frac{1}{10} \right) \quad k > 0
$$

Calculate the mean of the distribution.

56.19. [M-S05:19, FAM-S Sample Question #43] A discrete probability distribution has the following properties:

i) $p_k = c\left(1 + \frac{1}{k}\right)p_{k - 1}$ for $k = 1,2,\ldots$
ii) $p_0 = 0.5$

Calculate $c$.

(A) 0.06
(B) 0.13
(C) 0.29
(D) 0.35
(E) 0.40

56.20. For a frequency distribution in the $(a,b,0)$ class, you are given

i) $p_k = 0.0768$
ii) $p_{k+1} = p_{k+2} = 0.08192$
iii) $p_{k+3} = 0.0786432$

Determine the mean of this distribution.

56.21. [3-F00:13] A claim count distribution can be expressed as a mixed Poisson distribution. The mean of the Poisson distribution is uniformly distributed over the interval $[0, 5]$.

Calculate the probability that there are 2 or more claims.

(A) 0.61
(B) 0.66
(C) 0.71
(D) 0.76
(E) 0.81

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1090 -->

56. DISCRETE DISTRIBUTIONS

56.22. The number of insurance applications arriving per hour varies according to a negative binomial distribution with parameters $r = 6$ and $\beta$. The parameter $\beta$ varies by hour according to a Poisson distribution with mean 4. Within any hour, $\beta$ is constant.

Using the normal approximation, estimate the probability of more than 600 applications arriving in 24 hours.

$(a,b,1)$ class

56.23. The random variable $N$ follows a zero-modified Poisson distribution. You are given:

i) $\operatorname{Pr}(N = 1) = 0.25$
ii) $\operatorname{Pr}(N = 2) = 0.10$

Calculate the probability of 0.

56.24. [FAM-S Sample Question #83] The distribution of the number of claims, $N$, is a member of the $(a,b,0)$ class. You are given:

i) $P(N = k) = p_k$
ii) $\frac{p_6}{p_4} = 0.5$ and $\frac{p_5}{p_4} = 0.8$

A zero-modified distribution, $N^M$, associated with $N$ has $P(N^M = 0) = 0.1$.

Calculate $\mathbf{E}[N^M]$.

(A) 3.64

(B) 3.73

(C) 3.85

(D) 4.00

(E) 4.05

56.25. A zero-truncated geometric distribution has a mean of 3.

Calculate the probability of 5.

56.26. A claim count distribution can be expressed as an equally weighted mixture of two logarithmic distributions, one with $\beta = 0.2$ and one with $\beta = 0.4$.

Determine the variance of claim counts.

56.27. Claim counts follow a zero-truncated binomial distribution with $m = 4, q = 0.2$.

Determine the probability of 2 or more claims.

Use the following information for questions 56.28 and 56.29:

For a zero-modified ETNB distribution, you are given

i) $p_1^M = 0.72$
ii) $p_2^M = 0.06$
iii) $p_3^M = 0.01$

56.28. Determine the probability of 0.
56.29. Determine the variance of the distribution.
56.30. For a zero-modified geometric random variable $N$,

i) $\mathbf{E}[N] = 3$
ii) $\mathbf{E}[N^2] = 63$

Calculate $\operatorname{Pr}(N = 0)$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 1091 -->

EXERCISES FOR LESSON 56
1069

56.31. A random variable follows a zero-truncated Poisson distribution with $\lambda = 0.8$.
Calculate the third raw moment of the distribution.

56.32. For a zero-modified logarithmic distribution, $p_2^M = 0.2$ and $p_3^M = 0.1$.
Determine $p_0^M$.

56.33. A discrete random variable follows a zero-modified Sibuya distribution. You are given that $p_1^M = 0.15$ and $p_2^M = 0.06$.
Determine $p_0^M$.

56.34. [3-S00:37] Given:
i) $p_k$ denotes the probability that the number of claims equals $k$ for $k = 0,1,2,\ldots$
ii) $\frac{p_n}{p_m} = \frac{m!}{n!}, m \geq 0, n \geq 0$

Using the corresponding zero-modified claim count distribution with $p_0^M = 0.1$, calculate $p_1^M$.

(A) 0.1
(B) 0.3
(C) 0.5
(D) 0.7
(E) 0.9

56.35. [FAM-S Sample Question #84] You are given the following properties of the distribution of the annual number of claims, $N$:

i) $P(N = k) = p_k, \quad k = 0,1,2,\ldots$
ii) $p_0 = 0.45$
iii) $\frac{p_n}{p_n} = \frac{m!}{n!}$ for $m \geq 1$ and $n \geq 1$

Calculate the probability that at least two claims occur during a year.

(A) 0.16
(B) 0.18
(C) 0.21
(D) 0.23
(E) 0.26

# Solutions

56.1. For a binomial, $\mathbf{E}[N] = mq > \mathrm{Var}(N) = mq(1 - q)$ since $q < 1$. For a Poisson, mean and variance are both $\lambda$. For a negative binomial, $\mathbf{E}[N] = r\beta < \mathrm{Var}(N) = r\beta (1 + \beta)$, since $\beta > 0$. (B)

56.2. We have

$$
a + b = \frac{p_1}{p_0} = \frac{0.327680}{0.327680} = 1
$$

$$
a + \frac{b}{2} = \frac{p_2}{p_1} = \frac{0.196608}{0.327680} = 0.6
$$

$$
b = 0.8 \quad a = 0.2
$$

Since $a$ is positive, it's a negative binomial, and

$$
p_3 = \left(a + \frac{b}{3}\right)(0.196608) = \left(\frac{7}{15}\right)(0.196608) = 0.0917504
$$

rendering I false. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1092 -->

56. DISCRETE DISTRIBUTIONS

56.3. Plug into the $(a,b,0)$ class defining formula:

$$
\begin{array}{l}
a + b = 0.6 \\
a + \frac{b}{2} = 0.4 \\
a = 0.2 \\
b = 0.4 \\
\end{array}
$$

$a$ is positive so the distribution is negative binomial. $\frac{\beta}{1 + \beta} = 0.2$, so $\beta = 0.25$. Then plugging into the formula for $b$, $r = 3$. $p_0 = (1.25)^{-3} = \boxed{0.512}$.

56.4. We solve for $a$ and $b$.

$$
\begin{array}{l}
0.25 = a + \frac{b}{2} \\
0.225 = a + \frac{b}{4} \\
b = 0.1 \quad a = 0.2 \\
\end{array}
$$

Positive $a$ means the distribution is negative binomial.

$$
\begin{array}{l}
r - 1 = \frac{b}{a} = 0.5 \\
r = 1.5 \\
\end{array}
$$

$$
\begin{array}{l}
\frac{\beta}{1 + \beta} = 0.2 \\
p_2 = \left(\frac{2.5}{2}\right)(0.8)^{1.5}(0.2)^2 = \boxed{0.05367} \\
\end{array}
$$

56.5. For a Poisson distribution, $a = 0$ and $b = \lambda$, so $p_n = (\lambda / n)p_{n-1}$. We want to know when $\lambda / n < 1$, since then $p_n < p_{n-1}$ and $n-1$ is the mode. But $\lambda / n < 1$ means $n > \lambda$. So the mode will occur at the greatest integer less than $\lambda$. Here, $\lambda = n - \frac{1}{2}$, and the greatest integer less than $n - \frac{1}{2}$ is $n - 1$. (B)

56.6. We solve for $a$ and $b$.

$$
\begin{array}{l}
\frac{p_2}{p_1} = \frac{14}{3} = a + \frac{b}{2} \\
\frac{p_3}{p_2} = \frac{7}{3} = a + \frac{b}{3} \\
b = 14 \quad a = -\frac{7}{3} \\
\end{array}
$$

Negative $a$ means the distribution is binomial

$$
\begin{array}{l}
\frac{7}{3} = \frac{q}{1 - q} \Rightarrow q = 0.7 \\
b = -(m + 1)a \Rightarrow m = \frac{14}{7/3} - 1 = 5 \\
p_4 = 5(0.7^4)(0.3) = \boxed{0.36015} \\
\end{array}
$$

Actually, we do not have to back out $m$ and $q$. We can use the $(a, b, 0)$ relationship to get $p_4$:

$$
p_4 = \left(a + \frac{b}{4}\right) p_3 = \left(-\frac{7}{3} + \frac{14}{4}\right)(0.3087) = \boxed{0.36015}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1093 -->

EXERCISE SOLUTIONS FOR LESSON 56

56.7. We solve for $a$ and $b$.

$$
a + \frac {b}{2} = \frac {p _ {2}}{p _ {1}} = \frac {0 . 0 9 6 2 3}{0 . 1 9 2 4 5} = \frac {1}{2}
$$

$$
a + \frac {b}{3} = \frac {p _ {3}}{p _ {2}} = \frac {0 . 0 5 3 4 6}{0 . 0 9 6 2 3} = \frac {5}{9}
$$

$$
\frac {b}{6} = \frac {1}{2} - \frac {5}{9} = - \frac {1}{1 8}
$$

$$
b = - \frac {6}{1 8} = - \frac {1}{3}
$$

$$
a = \frac {1}{2} - \frac {b}{2} = \frac {2}{3}
$$

By formula (56.2),

$$
\mathbf {E} [ N ] = \frac {2 / 3 - 1 / 3}{1 - 2 / 3} = \boxed {1}
$$

56.8. Since $a = 0$, this is a Poisson distribution, and $b = \lambda = 2$. Then

$$
p (4) = e ^ {- 2 \frac {2 ^ {4}}{4 !}} = \boxed {0. 0 9 0 2} \quad (\mathbf {C})
$$

56.9. We have

$$
a + b = \frac {0 . 2 5}{0 . 2 5} = 1
$$

$$
a + \frac {b}{2} = \frac {0 . 1 8 7 5}{0 . 2 5} = 0. 7 5
$$

$$
b = \frac {1}{2} \quad a = \frac {1}{2}
$$

It is negative binomial, but we don't even have to calculate $r$ and $\beta$. We can proceed with the $(a, b, 0)$ class relationship.

$$
p _ {3} = \left(a + \frac {b}{3}\right) p _ {2} = \frac {2}{3} p _ {2} = \boxed {0. 1 2 5} \quad (\mathbf {B})
$$

56.10. This is a binomial distribution with $m = 25$, $q = 0.04$, so $p_0 = 0.96^{25} = 0.360397$. You could calculate the other $p_k$'s directly, or use the $(a,b,0)$ class formula:

$$
a = - \frac {q}{1 - q} = - 0. 0 4 1 6 6 7
$$

$$
b = - (m + 1) a = 1. 0 8 3 3 3 3
$$

$$
p _ {1} = (a + b) p _ {0} = 0. 3 7 5 4 1 3
$$

$$
p _ {2} = \left(a + \frac {b}{2}\right) p _ {1} = 0. 1 8 7 7 0 7
$$

$$
p _ {3} = \left(a + \frac {b}{3}\right) p _ {2} = 0. 0 5 9 9 6 2
$$

$$
1 - p _ {0} - p _ {1} - p _ {2} - p _ {3} = 0. 0 1 6 5 2 2
$$

So 4 or more risks would have losses in the same year once in $\frac{1}{0.016522} = \boxed{60.53}$ years. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1094 -->

56. DISCRETE DISTRIBUTIONS

56.11. This is binomial with $m = 60$, $q = 0.04$, $p_0 = 0.96^{60} = 0.086352$. As in the previous problem, we can use the $(a,b,0)$ class rather than calculating the probabilities directly.

$$
a = - \frac {q}{1 - q} = - 0. 0 4 1 6 6 7
$$

$$
b = - (m + 1) a = 2. 5 4 1 6 6 7
$$

$$
p _ {1} = (a + b) (0. 0 8 6 3 5 2) = 0. 2 1 5 8 8 1
$$

$$
p _ {2} = \left(a + \frac {b}{2}\right) (0. 2 1 5 8 8 1) = 0. 2 6 5 3 5 3
$$

$$
p _ {3} = \left(a + \frac {b}{3}\right) (0. 2 6 5 3 5 3) = 0. 2 1 3 7 5 7
$$

$$
p _ {4} = \left(a + \frac {b}{4}\right) (0. 2 1 5 8 8 1) = 0. 1 2 6 9 1 8
$$

$$
\Pr (N \geq 5) = 1 - 0. 0 8 6 3 5 2 - 0. 2 1 5 8 8 1 - 0. 2 6 5 3 5 3 - 0. 2 1 3 7 5 7 - 0. 1 2 6 9 1 8 = 0. 0 9 1 7 3 8
$$

The answer is once every $\frac{1}{0.091738} = 10.9006$ years. (C)

56.12. By Bayes' Theorem, since $\operatorname{Pr}(\mathrm{good}) = \operatorname{Pr}(\mathrm{bad}) = 0.5$,

$$
\Pr (\text {g o o d} \mid 3 \text {c l a i m s}) = \frac {\Pr (\text {g o o d}) \Pr (3 \text {c l a i m s} \mid \text {g o o d})}{\Pr (\text {g o o d}) \Pr (3 \text {c l a i m s} \mid \text {g o o d}) + \Pr (\text {b a d}) \Pr (3 \text {c l a i m s} \mid \text {b a d})}
$$

$$
\Pr (3 \text {c l a i m s} \mid \text {g o o d}) = e ^ {- 1} \left(\frac {1 ^ {3}}{3 !}\right) = 0. 0 6 1 3 1
$$

$$
\Pr (3 \text {c l a i m s} \mid \text {b a d}) = e ^ {- 5} \left(\frac {5 ^ {3}}{3 !}\right) = 0. 1 4 0 3 7
$$

$$
\Pr (\text {g o o d} \mid 3 \text {c l a i m s}) = \frac {0 . 0 6 1 3 1}{0 . 0 6 1 3 1 + 0 . 1 4 0 3 7} = \boxed {0. 3 0 4 0} \tag {A}
$$

56.13. $p_0 = \left(\frac{1}{1 + \beta}\right)^r = \frac{1}{9}$. "By inspection", since $r = \beta$, they both equal 2—that's what the official solution says. You could try different values of $r$ to find $r = 2$ by trial and error.

Then, since $r$ doesn't change, we need

$$
\left(\frac {1}{1 + \beta}\right) ^ {2} = \frac {4}{9}
$$

$$
\frac {1}{1 + \beta} = \frac {2}{3}
$$

$$
\beta = \frac {1}{2}
$$

$$
\operatorname {V a r} (N) = r \beta (1 + \beta) = \boxed {1. 5} \quad (\mathrm {C})
$$

56.14. If you didn't remember which ones are true, you could look at the probability generating functions.

For a Poisson, $P(z) = e^{\lambda (z - 1)}$. When you multiply two of these together, you get $P(z) = e^{(\lambda_1 + \lambda_2)(z - 1)}$, which has the same form.

For a negative binomial, $P(z) = [1 - \beta (z - 1)]^{-r}$. If the $\beta$'s are the same, then multiplying two of these together means summing up $r$'s, but you get the same form. On the other hand, if the $\beta$'s are different, multiplying 2 of these together does not get you a function of the same form, so 2 is false.

For a binomial, $P(z) = [1 + q(z - 1)]^m$, so multiplying two with the same $q$ results in adding the $m$'s and you get something of the same form.

(C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1095 -->

EXERCISE SOLUTIONS FOR LESSON 56
1073

56.15. Before the change, the probability of 0 root canals is $e^{-1}$, so the expected number of root canals paid for is $1 - e^{-1} = 0.6321$. The probability of 0 fillings is $e^{-2}$ and the probability of 1 filling is $2e^{-2}$, so the expected number of fillings paid for is

$$
p_1 + 2 \Pr(N > 1) = 2e^{-2} + 2(1 - e^{-2} - 2e^{-2}) = 2 - 4e^{-2} = 1.4587
$$

After the change, the combined annual number of fillings and root canals follows a Poisson distribution with mean 3. The expected number of paid claims is the probability of one event, plus twice the probability of two events, plus three times the probability of more than two events, where an event can be either a root canal or a filling and occurs at the rate of 3 per year:

$$
p_1 + 2p_2 + 3 \Pr(N > 2) = 3e^{-3} + 2(4.5e^{-3}) + 3(1 - e^{-3} - 3e^{-3} - 4.5e^{-3}) = 3 - 13.5e^{-3} = 2.3279
$$

The change in the expected number of claims per year is $2.3279 - 0.6321 - 1.4587 = \boxed{0.2371}$. (C)

56.16. We want $a + \frac{b}{k} < 1$, and $a = \frac{\beta}{1 + \beta} = \frac{5}{6}$, $b = (r - 1)a = \frac{5}{4}$, so

$$
\begin{array}{l}
\frac{5}{6} + \frac{5/4}{k} < 1 \\
\frac{5/4}{k} < \frac{1}{6} \\
k > \frac{5/4}{1/6} = 7.5 \\
\end{array}
$$

and the answer is (B) since for $k = 8$, $a + b/8 < 1$.

56.17. Since aggregate losses are 2,000,000 and the average loss size is 23,759 (20,133 is irrelevant), the average number of losses per year is $\frac{2,000,000}{23,759} = 84.1786$. Since the probability of a loss above 500,000 is 0.0106, the average number of such losses is $84.1786(0.0106) = 0.8923$. In 5 years, the average number of such losses is $5(0.8923) = 4.4615$. They have a Poisson distribution, so the probability of none is $e^{-4.4615} = \boxed{0.0115}$. (A)

56.18. $\frac{p_k}{p_{k-1}} = a + \frac{b}{k}$, so $a = -\frac{1}{10}$ making this a binomial, and $b = 1$. By formula (56.2),

$$
\mathbf{E}[N] = \frac{-0.1 + 1}{1 + 0.1} = \boxed{\frac{9}{11}}
$$

56.19. The distribution is in the $(a, b, 0)$ class, with $a = b = c$. Since $b$ must be positive, $a$ is positive and it is a negative binomial. For a negative binomial, $a = \frac{\beta}{1 + \beta}$ and $b = (r - 1)a$, so $r = 2$. Then $p_0 = (1 + \beta)^{-2}$, so $1 + \beta = \sqrt{2}$. It follows that $c = \frac{\beta}{1 + \beta} = \frac{\sqrt{2} - 1}{\sqrt{2}} = \boxed{0.293}$. (C)

56.20. Dividing subsequent $p_k$'s, we have

$$
\begin{array}{l}
\frac{16}{15} = a + \frac{b}{k + 1} \\
1 = a + \frac{b}{k + 2} \\
\frac{24}{25} = a + \frac{b}{k + 3} \\
\end{array}
$$

Subtracting the second equation from the first and the third equation from the second

$$
\begin{array}{l}
b = \frac{1}{15}(k + 1)(k + 2) = \frac{1}{25}(k + 2)(k + 3) \\
\frac{k + 1}{15} = \frac{k + 3}{25} \\
25k + 25 = 15k + 45 \\
k = 2 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1096 -->

56. DISCRETE DISTRIBUTIONS

$$
b = \frac {1}{1 5} (3) (4) = 0. 8
$$

$$
a = 1 - \frac {b}{k + 2} = 1 - \frac {0 . 8}{2 + 2} = 0. 8
$$

By formula (56.2),

$$
\mathbf {E} [ N ] = \frac {0 . 8 + 0 . 8}{1 - 0 . 8} = \boxed {\mathbf {8}}
$$

56.21. We'll calculate the probability of 0 claims or 1 claim. For a Poisson distribution with mean  $\lambda$ , this is  $e^{-\lambda}(1 + \lambda)$ . Now we integrate this over the uniform distribution:

$$
\Pr (N <   2) = 0. 2 \left(\int_ {0} ^ {5} e ^ {- \lambda} d \lambda + \int_ {0} ^ {5} \lambda e ^ {- \lambda} d \lambda\right)
$$

$$
\int_ {0} ^ {5} e ^ {- \lambda} d \lambda = 1 - e ^ {- 5}
$$

$$
\begin{array}{l} \int_ {0} ^ {5} \lambda e ^ {- \lambda} d \lambda = - \lambda e ^ {- \lambda} \big | _ {0} ^ {5} + \int_ {0} ^ {5} e ^ {- \lambda} d \lambda \\ = - 5 e ^ {- 5} + 1 - e ^ {- 5} = 1 - 6 e ^ {- 5} \\ \end{array}
$$

$$
\Pr (N <   2) = 0. 2 \left((1 - e ^ {- 5}) + (1 - 6 e ^ {- 5})\right) = 0. 2 \left(2 - 7 e ^ {- 5}\right) = 0. 3 9 0 6
$$

$$
\Pr (N \geq 2) = 1 - 0. 3 9 0 6 = \boxed {0. 6 0 9 4} \quad (\mathbf {A})
$$

56.22. Let  $S$  be the number of applications in 24 hours. The expected value of  $S$  is

$$
\mathbf {E} [ S ] = 2 4 (6 (4)) = 5 7 6
$$

To calculate the variance of  $S$ , we use the conditional variance formula, equation 4.1 on page 62, for one hour's applications, by conditioning on  $\beta$ . Let  $S_{1}$  be the number of applications in one hour.

$$
\operatorname {V a r} \left(S _ {1}\right) = \operatorname {V a r} \left(\mathbf {E} \left[ S _ {1} \mid \beta \right]\right) + \mathbf {E} \left[ \operatorname {V a r} \left(S _ {1} \mid \beta\right) \right]
$$

Given  $\beta$ , the number of applications in one hour is negative binomial with mean  $r\beta = 6\beta$  and variance  $r\beta (1 + \beta) = 6\beta (1 + \beta)$ .

$$
\begin{array}{l} \operatorname {V a r} \left(S _ {1}\right) = \operatorname {V a r} (6 \beta) + \mathbf {E} \left[ 6 \beta (1 + \beta) \right] \\ = 6 ^ {2} \operatorname {V a r} (\beta) + 6 \left(\mathbf {E} [ \beta ] + \mathbf {E} [ \beta^ {2} ]\right) \\ \end{array}
$$

The parameter  $\beta$  is Poisson with mean 4 and variance 4

$$
\mathbf {E} [ \beta ] = \operatorname {V a r} (\beta) = 4
$$

$$
\mathbf {E} [ \beta^ {2} ] = \operatorname {V a r} (\beta) + \mathbf {E} [ \beta ] ^ {2} = 4 + 4 ^ {2} = 2 0
$$

$$
\operatorname {V a r} \left(S _ {1}\right) = 3 6 (4) + 6 (4 + 2 0) = 2 8 8
$$

The variance of  $S$  is 24 times the variance of  $S_{1}$ .

$$
\operatorname {V a r} (S) = 2 4 \left(6 ^ {2}\right) (4) + 2 4 (6) (4 + 2 0) = 2 4 (2 8 8)
$$

Using the normal approximation with continuity correction:

$$
\Pr (S > 6 0 0) = 1 - \Phi \left(\frac {6 0 0 . 5 - 5 7 6}{\sqrt {(2 8 8) (2 4)}}\right) = 1 - \Phi (0. 2 9) = 1 - 0. 6 1 4 1 = \boxed {0. 3 8 5 9}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1097 -->

EXERCISE SOLUTIONS FOR LESSON 56
1075

56.23. Since $p_k^M = \left(p_{k-1}^M\right)\left(\frac{\lambda}{k}\right)$ for a zero-modified Poisson, we have

$$
0.1 = (0.25)\left(\frac{\lambda}{2}\right)
$$

$$
\lambda = 0.8
$$

For the corresponding zero-truncated distribution,

$$
p_1^T = \frac{\lambda}{e^{\lambda} - 1} = \frac{0.8}{e^{0.8} - 1} = 0.652773
$$

so

$$
p_1^M = (1 - p_0^M)p_1^T
$$

$$
0.25 = (1 - p_0^M)(0.652773)
$$

$$
1 - p_0^M = \frac{0.25}{0.652773} = 0.382982
$$

$$
p_0^M = \boxed{0.617018}
$$

56.24. The steps are:

1. We use statement (ii) to back out $a$ and $b$.
2. We calculate the parameters of the distribution.
3. We look up $\mathbf{E}[N^T]$.
4. We multiply $\mathbf{E}[N^T]$ by 0.9, since $N^M = 0$ with probability $10\%$.

Step 1

$$
\frac{p_6}{p_5} = \frac{0.5}{0.8} = 0.625
$$

$$
a + \frac{b}{6} = 0.625
$$

$$
a + \frac{b}{5} = 0.8
$$

$$
\frac{b}{30} = 0.175
$$

$$
b = 5.25
$$

$$
a = -0.25
$$

Step 2 Since $a$ is negative, the distribution is binomial.

$$
a = -\frac{q}{1 - q}
$$

$$
0.25 = \frac{q}{1 - q}
$$

$$
q = \frac{0.25}{1.25} = 0.2
$$

$$
b = (m + 1)(0.25)
$$

$$
m = 20
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1098 -->

Step 3

$E[N^{T}]=\frac{mq}{1-(1-q)^{m}}=\frac{20(0.2)}{1-0.8^{20}}=4.0467$

Step 4

$0.9(4.0467)=\boxed{3.6420}$ (A)

56.25. A zero-truncated geometric is a geometric shifted over by 1, or starting at 1 instead of at 0. Some authors consider this to be the true geometric distribution. (This is not true for the other truncated distributions. A zero-truncated negative binomial is not, in general, the same as a negative binomial distribution shifted by 1.)

Therefore, the mean is 1 more than the mean of a geometric with the same parameter. The parameter of a geometric is its mean, so the parameter of the unshifted distribution here is $3-1=2$. Then

$p_{5}^{T}=p_{4}=\frac{\beta^{4}}{(1+\beta)^{5}}=\frac{16}{243}=\boxed{0.06584}$

56.26. The means and variances of the two components of the mixture ($N_{1}$ being the component with $\beta=0.2$ and $N_{2}$ being the component with $\beta=0.4$) are

$\mathbf{E}[N_{1}]$ $=\frac{0.2}{\ln 1.2}=1.096963$ $\text{Var}(N_{1})$ $=\frac{0.2\big{(}1.2-0.2/\ln(1.2)\big{)}}{\ln 1.2}=0.113028$
$\mathbf{E}[N_{2}]$ $=\frac{0.4}{\ln 1.4}=1.188805$ $\text{Var}(N_{2})$ $=\frac{0.4\big{(}1.4-0.4/\ln(1.4)\big{)}}{\ln 1.4}=0.251069$

So the second moments are $\mathbf{E}\left[N_{1}^{2}\right]=0.113028+1.096963^{2}=1.316356$ and $\mathbf{E}\left[N_{2}^{2}\right]=0.251069+1.188805^{2}=1.664328$. The mean of the mixture is

$0.5(1.096963+1.188805)=1.142884$

and the second moment is

$0.5(1.316356+1.664328)=1.490342.$

The variance is $1.490342-1.142884^{2}=\boxed{0.184157}$.

56.27. The probability of 1 claim is $\frac{4(0.2)(0.8^{5})}{1-0.8^{4}}=0.693767$. This is easy enough to figure out if you know the binomial even without the tables, since the numerator is the non-truncated binomial and the denominator is the complement of the non-truncated binomial’s probability of 0. Therefore the probability of 2 or more claims is $1-0.693767=\boxed{0.306233}$.

56.28. We back out $a$ and $b$.

$0.06$ $=\left(a+\frac{b}{2}\right)0.72$
$0.01$ $=\left(a+\frac{b}{3}\right)0.06$
$a+\frac{b}{2}$ $=\frac{0.06}{0.72}=\frac{1}{12}$
$a+\frac{b}{3}$ $=\frac{0.01}{0.06}=\frac{1}{6}$
$\frac{b}{6}$ $=-\frac{1}{12}$
$b$ $=-\frac{1}{2}$
$a$ $=\frac{1}{12}+\frac{1/2}{2}=\frac{1}{3}$

##



<!-- page 1099 -->

EXERCISE SOLUTIONS FOR LESSON 56
1077

Then $r - 1 = \frac{b}{2} = -\frac{3}{2}$ so $r = -\frac{1}{2}$. $a = \frac{\beta}{1 + \beta} = \frac{1}{3}$, so $\beta = \frac{1}{2}$. This implies that

$$
p _ {1} ^ {T} = \frac {r \beta}{(1 + \beta) ^ {r + 1} - (1 + \beta)} = \frac {- 1 / 4}{\sqrt {3 / 2} - 3 / 2} = \frac {- 0.25}{- 0.275255} = 0.908249
$$

Since $p_1^M = 0.72$, we have $c = \frac{0.72}{0.908249} = 0.79274$, so $p_0^M = 1 - 0.79274 = \boxed{0.20726}$.

56.29. The distribution is a mixture of a degenerate distribution at 0, weight 0.20726 (as determined in the previous problem), which has mean 0 and variance 0, and a zero-truncated distribution with weight 0.79274. Using conditional variance, the variance will be 0.79274 times the variance of the zero-truncated distribution plus the variance of the means of the two components, which is (Bernoulli shortcut) (0.79274)(0.20726) times the mean of the zero-truncated distribution squared.

The mean and variance of the zero-truncated distribution $N$ are

$$
\begin{array}{l}
\mathbf {E} [ N ] = \frac {r \beta}{1 - (1 + \beta) ^ {- r}} = \frac {(- 0.5)(0.5)}{1 - \sqrt {1.5}} = \frac {- 0.25}{- 0.224745} = 1.11237 \\
\operatorname {Var} (N) = \frac {r \beta \left((1 + \beta) - (1 + \beta + r \beta) (1 + \beta) ^ {- r}\right)}{\left(1 - (1 + \beta) ^ {- r}\right) ^ {2}} \\
= \frac {- 0.5(0.5) \left(1.5 - 1.25 \sqrt {1.5}\right)}{(1 - \sqrt {1.5}) ^ {2}} \\
= \frac {0.0077328}{0.050510} = 0.15309 \\
\end{array}
$$

The answer is (0.79273)(0.15309) + (0.79274)(0.20726)(1.11237²) = \boxed{0.32467}.

56.30. Using the given information about the first two moments, $\operatorname{Var}(N) = 63 - 3^2 = 54$.

The zero-truncated geometric distribution corresponding to our zero-modified distribution is equivalent to an unmodified geometric distribution shifted 1, and the mean of an unshifted geometric distribution is $\beta$, so the mean of a zero-truncated geometric distribution is $1 + \beta$, and its variance is the same as the variance of an unshifted geometric distribution, or $\beta(1 + \beta)$.

For a zero-modified distribution with $p_0^M = 1 - c$, the mean is $cm$ and the variance is $c(1 - c)m^2 + cv$, using $m$ and $v$ of the zero-truncated distribution. Here, $m = 1 + \beta$ and $v = \beta(1 + \beta)$, so the two equations for mean and variance are:

$$
c (1 + \beta) = 3
$$

$$
c (1 - c) (1 + \beta) ^ {2} + c \beta (1 + \beta) = 54
$$

and we now solve for $c$ in terms of $\beta$ from the first equation and substitute into the second equation.

$$
\begin{array}{l}
3 \left(1 - \frac {3}{1 + \beta}\right) (1 + \beta) + 3 \beta = 54 \\
\left(1 - \frac {3}{1 + \beta}\right) (1 + \beta) + \beta = 18 \\
1 + \beta - 3 + \beta = 18 \\
2 \beta = 20 \\
\beta = 10 \\
c = \frac {3}{11} \\
\end{array}
$$

The answer is $p_0^M = 1 - c = \boxed{8 / 11}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1100 -->

56. DISCRETE DISTRIBUTIONS

56.31. The probability generating function of a zero-truncated Poisson, from the tables, is

$$
P(z) = \frac{e^{\lambda z} - 1}{e^{\lambda} - 1}
$$

Setting $\lambda = 0.8$ and differentiating three times,

$$
P'(z) = \frac{0.8e^{0.8z}}{e^{0.8} - 1}
$$

$$
P'(1) = 1.452773
$$

$$
P''(1) = 0.8P'(1) = 1.162218
$$

$$
P'''(1) = 0.8P''(1) = 0.929775
$$

These are the first three factorial moments. If $N$ is the zero-truncated Poisson variable, then it follows that $\mathbf{E}[N] = 1.452773$ and $\mathbf{E}[N(N - 1)] = 1.162218$, so $\mathbf{E}[N^2] = 1.452773 + 1.162218 = 2.614991$. Then

$$
\mathbf{E}[N(N - 1)(N - 2)] = 0.929775
$$

$$
\mathbf{E}[N^3] - 3\mathbf{E}[N^2] + 2\mathbf{E}[N] = 0.929775
$$

$$
\mathbf{E}[N^3] = 0.929775 + 3(2.614991) - 2(1.452773) = \boxed{5.8692}
$$

56.32. For a zero-modified logarithmic distribution, $p_k^M = \frac{u^{k-1}}{k} p_1^M$ for some $u = \beta/(1 + \beta)$, as you can verify by looking at the distribution tables. Then

$$
p_2^M = \frac{u}{2} p_1^M
$$

$$
p_3^M = \frac{u^2}{3} p_1^M
$$

from which it follows that

$$
p_3^M = \frac{2}{3} u p_2^M
$$

$$
0.1 = \frac{2}{3}(u)(0.2)
$$

$$
u = \frac{3}{4}
$$

$$
\frac{\beta}{1 + \beta} = \frac{3}{4}
$$

$$
\beta = 3
$$

We then have

$$
p_2^T = \frac{\beta^2}{2(1 + \beta)^2 \ln(1 + \beta)} = \frac{9}{2(16) \ln 4} = 0.202879
$$

implying that $c = \frac{p_2^M}{p_2^T} = \frac{0.2}{0.202879} = 0.985809$ and $p_0^M = 1 - c = \boxed{0.014191}$.

56.33. Since $a = 1$ in a Sibuya, the $(a,b,1)$ equation is

$$
\frac{0.06}{0.15} = 1 + \frac{b}{2}
$$

so $b = -1.2$. Then since $b = r - 1$ in a Sibuya, it follows that $r = -0.2$. In a Sibuya $p_1^T = -r$, so $p_1^T = 0.2$. We are given that $p_1^M = 0.15$, so $c = 0.75$ and $p_0^M = 1 - c = \boxed{0.25}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1101 -->

QUIZ SOLUTIONS FOR LESSON 56
1079

56.34. You may recognize this as zero-modified Poisson with $\lambda = 1$ because the pattern $\frac{1}{1!}, \frac{1}{2!}, \frac{1}{3!}$ satisfies condition (ii). If not, just take $m = n - 1$ and you have $\frac{p_n}{p_{n-1}} = \frac{(n-1)!}{n!} = \frac{1}{n}$, so $a = 0$ and $\lambda = b = 1$. Since $p_0^M = 0.1$, $c = 1 - p_0^M = 0.9$. Then (letting $p_1$ be the probability of 1 for a non-modified Poisson)

$$
p_1^T = \frac{p_1}{1 - e^{-1}} = \frac{e^{-1}}{1 - e^{-1}} = \frac{0.3679}{0.6321} = 0.5820
$$

and $p_1^M = c p_1^T = 0.9(0.5820) = \boxed{0.5238}$ (C)

56.35. From (iii),

$$
\frac{p_n}{p_{n-1}} = \frac{(n-1)!}{n!} = \frac{1}{n}
$$

so $a = 0$ and $b = 1$, making this distribution a zero-modified Poisson with $\lambda = 1$. Using the formulas in the tables for $p_1^T$ and multiplying by 0.55 since $p_0^M = 0.45$,

$$
\Pr(N \geq 2) = 1 - 0.45 - 0.55\left(\frac{1}{e - 1}\right) = \boxed{0.2299} \quad \text{(D)}
$$

## Quiz Solutions

56-1. The ratios are

$$
a + \frac{b}{3} = \frac{p_3}{p_2} = \frac{0.137828}{0.258428} = 0.533333
$$

$$
a + \frac{b}{4} = \frac{p_4}{p_3} = \frac{0.055131}{0.137828} = 0.4
$$

$$
\frac{b}{12} = 0.533333 - 0.4 = 0.133333
$$

$$
b = 12(0.133333) = 1.6
$$

$$
a = 0.4 - \frac{1.6}{4} = 0
$$

Therefore the distribution is Poisson with $\lambda = b = 1.6$, and $p_0 = e^{-1.6} = \boxed{0.201897}$.

56-2. $a + \frac{b}{2} = \frac{0.0768}{0.256} = 0.3$

$$
a + \frac{b}{3} = \frac{0.02048}{0.0768} = \frac{8}{30}
$$

$$
\frac{b}{6} = \frac{1}{30}
$$

$$
b = 0.2
$$

$$
a = 0.2
$$

The mean is

$$
\mathbf{E}[N] = \frac{a + b}{1 - a} = \frac{0.2 + 0.2}{1 - 0.2} = \boxed{0.5}
$$

56-3. Setting $M = N - 1$, this is equivalent to calculating $\operatorname{Pr}(M > 9)$ given that $p_0 = 0.6$ for $M$. However, $M$ is an unmodified geometric distribution, so $p_0 = 1/(1 + \beta) = 0.6$. It follows that $\beta/(1 + \beta) = 0.4$. By formula (56.1),

$$
\Pr(M > 9) = \Pr(M \geq 10) = \left(\frac{\beta}{1 + \beta}\right)^{10} = 0.4^{10} = \boxed{0.000104858}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1102 -->

56. DISCRETE DISTRIBUTIONS

![img-2.jpeg](_assets/Lesson 56 - Discrete Distributions/p1102-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
