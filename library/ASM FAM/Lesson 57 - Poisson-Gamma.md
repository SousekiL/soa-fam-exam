<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 57 Poisson/Gamma -->



<!-- page 1103 -->

SOS FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 57

# Poisson/Gamma

Reading: Loss Models Fifth Edition 6.3

The negative binomial can be derived as a gamma mixture of Poissons. Now, continuous mixtures are not on the syllabus for Exam FAM-S, so presumably the exam won't concentrate on this property of the negative binomial. So you may skip this lesson if you wish. But since this fact is mentioned in the part of the textbook that is on the syllabus, we will discuss it.

Assume that in a portfolio of insureds, loss frequency follows a Poisson distribution with parameter $\lambda$, but $\lambda$ is not fixed but varies by insured. Suppose $\lambda$ varies according to a gamma distribution over the portfolio of insureds. The conditional loss frequency of an insured, if you are given who the insured is, is Poisson with parameter $\lambda$. The unconditional loss frequency for an insured picked at random is a negative binomial. The parameters of the negative binomial $(r,\beta)$ are the same as the parameters of the gamma distribution $(\alpha, 9)$; that is, $r = \alpha$ and $\beta = \theta$. Loss Models uses an unusual parametrization of the negative binomial in order to make this work.

The special case of $\alpha = 1$, the exponential distribution, corresponds to the special case of $r = 1$, the geometric distribution.

Since the sum of $n$ negative binomials with parameters $r_i$ and $\beta$ ($\beta$ the same for all of them) is a negative binomial whose parameters are $r = \sum_{i=1}^{n} r_i$ and $\beta$, if the portfolio of insureds has $n$ exposures, the distribution of total number of claims for the entire portfolio will be negative binomial with parameters $r$ and $\beta$.

To make things a little harder, you probably won't be given the parameters, but instead will be given the mean and variance. The Loss Models appendix has the means and variances of the distributions (actually, the second moment of the gamma, from which you can derive the variance), but you may want to memorize them anyway to save yourself lookup time. For a gamma distribution with parameters $\alpha$ and $\theta$, the mean is $\alpha\theta$ and the variance is $\alpha\theta^2$. For a negative binomial distribution, the mean is $r\beta$ and the variance is $r\beta(1 + \beta)$.

EXAMPLE 57A The number of claims for a glass insurance policy follows a negative binomial distribution with mean 0.5 and variance 1.5. For each insured, the number of claims has a Poisson distribution with mean $\lambda$. The parameter $\lambda$ varies by insured according to a gamma distribution.

Determine the variance of this gamma distribution.

SOLUTION: Since $r\beta = 0.5$ and $r\beta(1 + \beta) = 1.5$, it follows that $1 + \beta = 3$, $\beta = 2$, and $r = 0.25$. Then the gamma distribution has parameters $\alpha = 0.25$ and $\theta = 2$. The variance of the gamma is $\alpha\theta^2 = 0.25(2^2) = 1$.

However, a faster way to work this out is to use the conditional variance formula. If we let $X$ be the unconditional number of claims, then

$$
\operatorname{Var}(X) = \mathbf{E}[\operatorname{Var}(X \mid \lambda)] + \operatorname{Var}(\mathbf{E}[X \mid \lambda])
$$

$X \mid \lambda$ is Poisson, with mean and variance $\lambda$, so

$$
\operatorname{Var}(X) = \mathbf{E}[\lambda] + \operatorname{Var}(\lambda)
$$

where the moments are over the gamma distribution. But

$$
\mathbf{E}[X] = \mathbf{E}[\mathbf{E}[X \mid \lambda]] = \mathbf{E}[\lambda]
$$

so

$$
\operatorname{Var}(X) = \mathbf{E}[X] + \operatorname{Var}(\lambda)
$$

or

$$
\operatorname{Var}(\lambda) = \operatorname{Var}(X) - \mathbf{E}[X] \tag{57.1}
$$

In our case, $\operatorname{Var}(\lambda) = 1.5 - 0.5 = 1$.



<!-- page 1104 -->

57. POISSON/GAMMA

![img-0.jpeg](_assets/Lesson 57 - Poisson-Gamma/p1104-i0-img-0.jpeg)

Quiz 57-1 The number of insurance applications arriving per hour follows a Poisson distribution with mean $\lambda$. The distribution of $\lambda$ over all hours is a gamma distribution with $\alpha = 0.2$ and $\theta = 20$. Within any hour, $\lambda$ is constant.

Calculate the probability of receiving exactly 2 applications in one hour.

# Exercises

57.1. [3-F01:27] On his walk to work, Lucky Tom finds coins on the ground at a Poisson rate. The Poisson rate, expressed in coins per minute, is constant during any one day, but varies from day to day according to a gamma distribution with mean 2 and variance 4.

Calculate the probability that Lucky Tom finds exactly one coin during the sixth minute of today's walk.

(A) 0.22

(B) 0.24

(C) 0.26

(D) 0.28

(E) 0.30

Use the following information for questions 57.2 and 57.3:

Customers arrive at a bank at a Poisson rate of $\lambda$ per minute. The parameter $\lambda$ varies by day. The distribution of $\lambda$ over all days is exponential with mean 2.

57.2. Calculate the probability of at least 2 customers arriving in a minute on a random day.

57.3. Calculate the probability of at least 4 customers arriving in 2 minutes on a random day.

57.4. Customers arrive at a bank at a Poisson rate of $\lambda$ per minute. The parameter $\lambda$ varies by minute. The distribution of $\lambda$ over all minutes is exponential with mean 2.

Calculate the probability of at least 4 customers arriving in 2 minutes.

57.5. [4B-S91:31] (2 points) The number of claims a particular policyholder makes in a year has a Poisson distribution with mean $\lambda$. $\lambda$ follows a gamma distribution with variance equal to 0.2. The resulting distribution of policyholders by number of claims is a negative binomial with parameters $r$ and $\beta$ such that the variance is equal to 0.5.

What is the value of $r(1 + \beta)$?

(A) Less than 0.6
(B) At least 0.6, but less than 0.8
(C) At least 0.8, but less than 1.0
(D) At least 1.0, but less than 1.2
(E) At least 1.2

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1105 -->

EXERCISES FOR LESSON 57
1083

57.6. [4B-S95:24] (2 points) You are given the following:

- The random variable representing the number of claims for a single policyholder follows a Poisson distribution.
- For each class of policyholders, the Poisson parameters follow a gamma distribution representing the heterogeneity of risks within that class.
- For four distinct classes of risks, the random variable representing the number of claims of a policyholder, chosen at random, follows a negative binomial distribution with parameters $r$ and $\beta$, as follows:

|   | Class 1 | Class 2 | Class 3 | Class 4  |
| --- | --- | --- | --- | --- |
|  r | 5.88 | 1.26 | 10.89 | 2.47  |
|  β | 1/49 | 1/9 | 1/99 | 1/19  |

- The lower the standard deviation of the gamma distribution, the more homogeneous the class.

Which of the four classes is most homogeneous?

(A) Class 1
(B) Class 2
(C) Class 3
(D) Class 4
(E) Cannot be determined from the given information

57.7. [3-S01:15] An actuary for an automobile insurance company determines that the distribution of the annual number of claims for an insured chosen at random is modeled by the negative binomial distribution with mean 0.2 and variance 0.4.

The number of claims for each individual insured has a Poisson distribution and the means of these Poisson distributions are gamma distributed over the population of insureds.

Calculate the variance of this gamma distribution.

(A) 0.20
(B) 0.25
(C) 0.30
(D) 0.35
(E) 0.40

57.8. [4B-F96:15] (2 points) You are given the following:

i) The number of claims for a single policyholder follows a Poisson distribution with mean $\lambda$.
ii) $\lambda$ follows a gamma distribution.
iii) The number of claims for a policyholder chosen at random follows a distribution with mean 0.10 and variance 0.15.

Determine the variance of the gamma distribution.

(A) 0.05
(B) 0.10
(C) 0.15
(D) 0.25
(E) 0.30

57.9. For a fire insurance coverage, you are given

i) Claim frequency per insured on the coverage over the entire portfolio of insureds follows a negative binomial distribution with mean 0.2 and variance 0.5.
ii) For each insured, claim frequency follows a Poisson distribution with mean $\lambda$.
iii) $\lambda$ varies by insured according to a gamma distribution.

Calculate the variance of $\lambda$ over the portfolio of insureds.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1106 -->

57. POISSON/GAMMA

57.10. For an insurance coverage, the number of claims per insured follows a negative binomial. You are given the following information on probabilities of claims:

|  Number of claims | Probability  |
| --- | --- |
|  0 | 0.8  |
|  1 | 0.144  |
|  2 | 0.03888  |

Claims for each insured follow a Poisson distribution with mean $\lambda$. The distribution of $\lambda$ over the insureds is a gamma distribution.

Determine the variance of the gamma distribution.

57.11. The number of claims on an insurance coverage follows a Poisson distribution with mean $\lambda$ for each insured. The means $\lambda$ vary by insured and overall follow a gamma distribution. You are given:

i) The probability of 0 claims for a randomly selected insured is 0.04.
ii) The probability of 1 claim for a randomly selected insured is 0.064.
iii) The probability of 2 claims for a randomly selected insured is 0.0768.

Determine the variance of the gamma distribution.

57.12. [4B-F96:26] (2 points) You are given the following:

- The probability that a single insured will produce 0 claims during the next exposure period is $e^{-\theta}$.
- $\theta$ varies by insured and follows a distribution with density function

$$
f(\theta) = 36\theta e^{-6\theta} \quad 0 < \theta < \infty.
$$

Determine the probability that a randomly selected insured will produce 0 claims during the next exposure period.

(A) Less than 0.72
(B) At least 0.72, but less than 0.77
(C) At least 0.77, but less than 0.82
(D) At least 0.82, but less than 0.87
(E) At least 0.87

57.13. You are given:

i) The number of claims on an auto comprehensive policy follows a geometric distribution with mean 0.6.
ii) The number of claims for each insured follows a Poisson distribution with parameter $\lambda$.
iii) $\lambda$ varies by insured according to a gamma distribution.

Calculate the proportion of insureds for which the expected number of claims per year is less than 1.

57.14. [1999 C3 Sample:12] The annual number of accidents for an individual driver has a Poisson distribution with mean $\lambda$. The Poisson means, $\lambda$, of a heterogeneous population of drivers have a gamma distribution with mean 0.1 and variance 0.01.

Calculate the probability that a driver selected at random from the population will have 2 or more accidents in one year.

(A) 1/121
(B) 1/110
(C) 1/100
(D) 1/90
(E) 1/81

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1107 -->

EXERCISES FOR LESSON 57
1085

57.15. [3-S00:4] You are given:

i) The claim count $N$ has a Poisson distribution with mean $\Lambda$.
ii) $\Lambda$ has a gamma distribution with mean 1 and variance 2.

Calculate the probability that $N = 1$.

(A) 0.19
(B) 0.24
(C) 0.31
(D) 0.34
(E) 0.37

57.16. [3-S01:3] (The SOA deleted this question from the sample questions since it refers to simulation, but you can work this question out without knowing anything about simulation.) Glen is practicing his simulation skills. He generates 1000 values of the random variable $X$ as follows:

i) He generates the observed value $\lambda$ from the gamma distribution with $\alpha = 2$ and $\theta = 1$ (hence with mean 2 and variance 2).
ii) He then generates $x$ from the Poisson distribution with mean $\lambda$.
iii) He repeats the process 999 more times: first generating a value $\lambda$, then generating $x$ from the Poisson distribution with mean $\lambda$.
iv) The repetitions are mutually independent.

Calculate the expected number of times that his simulated value of $X$ is 3.

(A) 75
(B) 100
(C) 125
(D) 150
(E) 175

57.17. [CAS3-F03:15] Two actuaries are simulating the number of automobile claims for a book of business. For the population they are studying:

i) The claim frequency for each individual driver has a Poisson distribution.
ii) The means of the Poisson distributions are distributed as a random variable, $\Lambda$.
iii) $\Lambda$ has a gamma distribution.

In the first actuary's simulation, a driver is selected and one year's experience is generated. This process of selecting a driver and simulating one year is repeated $N$ times.

In the second actuary's simulation, a driver is selected and $N$ years of experience are generated for that driver.

Which of the following is/are true?

I. The ratio of the number of claims the first actuary simulates to the number of claims the second actuary simulates should tend towards 1 as $N$ tends to infinity.
II. The ratio of the number of claims the first actuary simulates to the number of claims the second actuary simulates will equal 1, provided that the same uniform random numbers are used.
III. When the variances of the two sequences of claim counts are compared the first actuary's sequence will have a smaller variance because more random numbers are used in computing it.

(A) I only
(B) I and II only
(C) I and III only
(D) II and III only
(E) None of I, II, or III is true

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1108 -->

57. POISSON/GAMMA

57.18. [3-F02:5.] Actuaries have modeled auto windshield claim frequencies. They have concluded that the number of windshield claims filed per year per driver follows the Poisson distribution with parameter $\lambda$, where $\lambda$ follows the gamma distribution with mean 3 and variance 3.

Calculate the probability that a driver selected at random will file no more than 1 windshield claim next year.

(A) 0.15

(B) 0.19

(C) 0.20

(D) 0.24

(E) 0.31

57.19. The number of customers arriving in a store in an hour follows a Poisson distribution with mean $\lambda$. The parameter $\lambda$ varies by day, and has a Weibull distribution with parameters $\tau = 1$, $\theta = 8.5$.

Determine the probability of 8 or more customers arriving in an hour.

57.20. [M-F05:17] The length of time, in years, that a person will remember an actuarial statistic is modeled by an exponential distribution with mean $1/Y$. In a certain population, $Y$ has a gamma distribution with $\alpha = \theta = 2$.

Calculate the probability that a person drawn at random from this population will remember an actuarial statistic less than $1/2$ year.

(A) 0.125

(B) 0.250

(C) 0.500

(D) 0.750

(E) 0.875

57.21. [CAS3-S05:10] Low Risk Insurance Company provides liability coverage to a population of 1,000 private passenger automobile drivers. The number of claims during a given year from this population is Poisson distributed.

If a driver is selected at random from this population, his expected number of claims per year is a random variable with a gamma distribution such that $\alpha = 2$ and $\theta = 1$.

Calculate the probability that a driver selected at random will not have a claim during the year.

(A) $11.1\%$

(B) $13.5\%$

(C) $25.0\%$

(D) $33.3\%$

(E) $50.0\%$

# Solutions

57.1. Since $\alpha\theta = 2$ and $\alpha\theta^2 = 4$, $\beta = \theta = 2$ and $r = \alpha = 1$. Then the probability of finding a coin in one minute (nothing special about the sixth minute) is

$$
p_1 = \frac{r\beta}{1!(1+\beta)^{r+1}} = \frac{\beta}{(1+\beta)^2} = \frac{2}{9} = \boxed{0.2222} \tag{A}
$$

57.2. An exponential distribution is a gamma distribution with $\alpha = 1$. It follows that the corresponding negative binomial distribution is a geometric distribution ($r = 1$) with $\beta = \theta = 2$. Using formula (56.1),

$$
\Pr(N \geq 2) = \left(\frac{\beta}{1+\beta}\right)^2 = \left(\frac{2}{3}\right)^2 = \boxed{\frac{4}{9}}
$$

57.3. Since $\lambda$ only varies by day, it will not vary over the 2 minute period. Thus conditional on $\lambda$, the customer count over 2 minutes is Poisson with mean $\mu = 2\lambda$. Since $\lambda$ is exponential with mean 2 and exponentials are scale families, $\mu$ is exponential with mean 4, and the exponential mixture has a geometric distribution with parameter $\beta = 4$. Using formula (56.1),

$$
\Pr(N \geq 4) = \left(\frac{\beta}{1+\beta}\right)^4 = \left(\frac{4}{5}\right)^4 = \boxed{0.4096}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1109 -->

EXERCISE SOLUTIONS FOR LESSON 57
1087

57.4. The number of customers arriving in one minute has a geometric distribution with $\beta = 2$, as derived two exercises ago. Each minute is independent, and the sum of two of these geometric random variables is a negative binomial with parameters $r = 2$, $\beta = 2$. (In general, the sum of negative binomial random variables having the same $\beta$ is obtained by summing the $r$'s.) The probability of at least 4 is

$$
\begin{array}{l}
\Pr (N \geq 4) = 1 - p _ {0} - p _ {1} - p _ {2} - p _ {3} \\
= 1 - \left(\frac {1}{3}\right) ^ {2} - \binom {2} {1} \left(\frac {1}{3}\right) ^ {2} \binom {2} {3} - \binom {3} {2} \left(\frac {1}{3}\right) ^ {2} \binom {2} {3} ^ {2} - \binom {4} {3} \left(\frac {1}{3}\right) ^ {2} \binom {2} {3} ^ {3} \\
= 1 - \frac {1}{9} - \frac {4}{27} - \frac {4}{27} - \frac {32}{243} = \boxed{0.4609}
\end{array}
$$

57.5. From the variance of the gamma, we have $\alpha \theta^2 = 0.2$, so

$$
r \beta^ {2} = 0.2 \tag {*}
$$

We want the variance of the negative binomial to equal 0.5, or

$$
r \beta (1 + \beta) = 0.5 = r \beta^ {2} + r \beta \tag {**}
$$

Combining these two equations, $r\beta = 0.3$. Plugging this into $(^{*})$, we get $\beta = 2/3$. Then from $(^{**})$, $r(1 + \beta) = 0.5/(2/3) = \boxed{0.75}$. (B)

57.6. We don't have to take the square root of the variance; we can just compare the variances. The variance of the gamma distribution is $\alpha \theta^2 = r\beta^2$. The variances are:

|  Class 1 | Class 2 | Class 3 | Class 4  |
| --- | --- | --- | --- |
|  0.002449 | 0.015556 | 0.001111 | 0.006842  |

Class 3 is lowest. (C)

57.7. As discussed in Example 57A, the variance of the gamma is the overall variance minus the overall mean (equation (57.1)), or $0.4 - 0.2 = \boxed{0.2}$. (A)

57.8. As discussed in Example 57A, the variance of the gamma is the overall variance minus the overall mean (equation (57.1)), or $0.15 - 0.10 = \boxed{0.05}$. (A)

57.9. By formula (57.1), the answer is $0.5 - 0.2 = \boxed{0.3}$.

57.10. Dividing 0.144 by 0.8 and 0.03888 by 0.144, we have

$$
\begin{array}{l}
0.18 = a + b \\
0.27 = a + \frac{b}{2} \\
b = -0.18 \\
a = 0.36 = \frac{\beta}{1 + \beta} \\
0.36 = 0.64\beta \\
\beta = 0.5625 = \theta \\
r = 0.5 = \alpha \\
\end{array}
$$

The variance is $0.5(0.5625^2) = \boxed{0.158203125}$.

As an alternative, once you've calculated $a$ and $b$, you may use equations (56.2) and (56.3) to calculate the mean and variance of the negative binomial distribution:

$$
\begin{array}{l}
\mathbf{E}[N] = \frac{0.36 - 0.18}{1 - 0.36} = 0.28125 \\
\operatorname{Var}(N) = \frac{0.28125}{1 - 0.36} = 0.439453125 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1110 -->

57. POISSON/GAMMA

and then the variance of $\lambda$ is $0.439453125 - 0.28125 = 0.158203125$.

57.11. First we calculate $a$ and $b$.

$$
\frac{0.0768}{0.064} = 1.2 = a + \frac{b}{2}
$$

$$
\frac{0.064}{0.04} = 1.6 = a + b
$$

So $a = 0.8$, $b = 0.8$. We now calculate $r$ and $\beta$ of the negative binomial distribution.

$$
a = \frac{\beta}{1 + \beta} = 0.8 \quad \Rightarrow \beta = 4
$$

$$
b = (r - 1) \left(\frac{\beta}{1 + \beta}\right) = 0.8 \Rightarrow r = 2
$$

The parameter $\alpha$ of the gamma distribution is $r$ of the negative binomial distribution and the parameter $\theta$ of the gamma distribution is $\beta$ of the negative binomial distribution. So $\alpha = 2$, $\theta = 4$, and the variance of the gamma is $\alpha \theta^2 = 2(4^2) = 32$.

57.12. Although we are not given that the model is Poisson, it could be Poisson with parameter $\theta$, so we might as well cheat and assume it. The mixing density $f(\theta)$ is a gamma with $\alpha = 2$ and $\theta = 1/6$, so $r = 2$ and $\beta = 1/6$ for the negative binomial, and

$$
p_0 = \left(\frac{1}{1 + \beta}\right)^r = \left(\frac{6}{7}\right)^2 = \frac{36}{49} = 0.7347 \quad \text{(B)}
$$

If we didn't want to cheat, we would have to calculate the probability directly:

$$
\begin{array}{l}
\Pr(X = 0) = \int_0^{\infty} e^{-\theta} 36 \theta e^{-6\theta} \, \mathrm{d}\theta \\
= 36 \int_0^{\infty} \theta e^{-7\theta} \, \mathrm{d}\theta \\
\end{array}
$$

We recognize the integral as a gamma with parameters $\alpha = 2$ and $\beta = 1/7$. The constant to make it integrate to 1 is $7^2 / \Gamma(2) = 49$. So we have

$$
\Pr(X = 0) = \frac{36}{49} \int_0^{\infty} \frac{1}{\Gamma(2) \left(\frac{1}{7}\right)^2} \theta e^{-7\theta} \, \mathrm{d}\theta = \frac{36}{49} = 0.7347
$$

57.13. $r = 1 = \alpha$ and $\beta = 0.6 = \theta$. The parameter $\lambda$ therefore has an exponential distribution with mean 0.6. The probability that $\lambda$ is below 1 is $F(1) = 1 - e^{-1/0.6} = 0.8111$.

57.14. Since for the gamma distribution $\alpha \theta = 0.1$ and $\alpha \theta^2 = 0.01$, it follows that $\theta = 0.1$ and $\alpha = 1$. Then for the corresponding negative binomial $r = 1$ and $\beta = 0.1$. It's a geometric distribution. By formula (56.1), the probability of at least 2 accidents is

$$
\Pr(N \geq 2) = \left(\frac{\beta}{1 + \beta}\right)^2 = \left(\frac{0.1}{1.1}\right)^2 = \frac{1}{121} \quad \text{(A)}
$$

57.15. Since for the gamma distribution $\alpha \theta = 1$ and $\alpha \theta^2 = 2$, it follows that $\beta = 0 = 2$ and $r = \alpha = 1/2$ for the negative binomial distribution. Then

$$
\Pr(N = 1) = \binom{0.5}{1} \left(\frac{1}{1 + \beta}\right)^{0.5} \left(\frac{\beta}{1 + \beta}\right) = 0.5 \left(\frac{1}{3}\right)^{0.5} \left(\frac{2}{3}\right) = 0.1925 \quad \text{(A)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1111 -->

EXERCISE SOLUTIONS FOR LESSON 57
1089

57.16. The resulting distribution of the simulated values is negative binomial with $r = 2$, $\beta = 1$. Then

$$
\Pr(X = 3) = \binom{4}{3} \binom{1}{2}^2 \binom{1}{2}^3 = \frac{1}{8}
$$

Hence the expected number of 3's in 1000 times is $1000/8 = \boxed{125}$. (C)

57.17. The first actuary is simulating a negative binomial distribution with a mean of $\mathbf{E}[\Lambda]$. The second actuary is simulating a Poisson distribution with a random mean, namely whatever the mean of the selected driver is. That mean is not necessarily the same as $\mathbf{E}[\Lambda]$ (after all, it is selected randomly), so I is false. Statement II is also false; in fact, it's hard to say what "the same uniform random numbers are used" means, since the first actuary uses almost twice as many numbers to generate the same number of years. The variances of the random sequences are random numbers, so there's no way to make a statement like III in general. However, to the extent a statement can be made, one would expect the variance of the first model to be larger, because the negative binomial variance includes both the variance of the driver and the variance of the parameter $\Lambda$; as the conditional variance theorem states, the variance of the first model is $\mathbf{E}[\Lambda] + \mathrm{Var}(\Lambda)$, whereas the variance of the second model is just $\mathrm{Var}(\Lambda)$. (E)

57.18. Since $\alpha\theta = 3$ and $\alpha\theta^2 = 3$, it follows that $\beta = \theta = 1$ and $r = \alpha = 3$. Then

$$
p_0 = \left(\frac{1}{1 + 1}\right)^3 = \frac{1}{8}
$$

$$
p_1 = 3 \left(\frac{1}{2}\right)^3 \left(\frac{1}{2}\right) = \frac{3}{16}
$$

$$
p_0 + p_1 = \boxed{\frac{5}{16}} \quad \text{(E)}
$$

57.19. A Weibull with $\tau = 1$ is an exponential, but an exponential is also a gamma distribution with $\alpha = 1$. Accordingly, the exponential mixture of Poissons is negative binomial with $r = 1$, and in this case $\beta = 8.5$, or in other words a geometric distribution with $\beta = 8.5$. The probability of 8 or more is then, by formula (56.1),

$$
\Pr(N \geq 8) = \left(\frac{\beta}{1 + \beta}\right)^8 = \left(\frac{8.5}{9.5}\right)^8 = \boxed{0.4107}
$$

57.20. Exponential intercept is equivalent to Poisson number of events, so the number of forgettings in $1/2$ a year is $Y/2$ which has a gamma distribution with parameters $\alpha = 2$ and $\theta = 1$ (since $\theta$, the scale parameter, gets halved). The gamma mixture of Poissons is a negative binomial with $r = 2$ and $\beta = 1$. The probability that this negative binomial random variable is $0$ is $\left(\frac{1}{1 + \beta}\right)^r = \left(\frac{1}{2}\right)^2 = 0.25$, so the probability of at least one forgetting in $1/2$ a year is $1 - 0.25 = \boxed{0.75}$. (D)

You can also do the question directly. The probability of not forgetting for half a year is $e^{-y/2}$. Mixing this with the given gamma, we get

$$
\int_0^\infty e^{-y/2} \left(\frac{y e^{-y/2}}{\Gamma(2) 2^2}\right) \mathrm{d}y = \int_0^\infty \frac{y e^{-y} \mathrm{d}y}{4}
$$

The integrand's numerator is the density of a gamma with $\alpha = 2$, $\beta = 1$ and therefore integrates to 1, so the integral is $1/4$, so the probability of forgetting is $1 - 1/4 = \boxed{0.75}$.

57.21. For a gamma mixture of Poissons, the resulting distribution is negative binomial with $r = \alpha = 2$ and $\beta = \theta = 1$. $p_0 = \left(\frac{1}{1 + \beta}\right)^r = \left(\frac{1}{2}\right)^2 = \boxed{0.25}$. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1112 -->

57. POISSON/GAMMA

# Quiz Solutions

57-1. The negative binomial parameters are $r = 0.2$ and $\beta = 20$, so the probability of 2 applications is¹

$$
p_2 = \binom{1.2}{2} \left(\frac{1}{1 + 20}\right)^{0.2} \left(\frac{20}{1 + 20}\right)^2 = 0.12(0.543946)(0.907029) = \boxed{0.0592}
$$

![img-1.jpeg](_assets/Lesson 57 - Poisson-Gamma/p1112-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

¹See page 1057 for a discussion on how to evaluate a binomial coefficient in which the numerator is not an integer.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
