<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 16 Insurance: Probabilities and Percentiles -->



<!-- page 349 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 16

# Insurance: Probabilities and Percentiles

Reading: Not directly discussed in Actuarial Mathematics for Life Contingent Risks

The material in this lesson is important, even if it is a little hard. Even though it is not directly discussed in Actuarial Mathematics for Life Contingent Risks, SOA learning outcome 9b for FAM says "The Candidate will be able to calculate probabilities, ..., for the random variables in Topic 9(a)" and Topic 9(a) lists insurances among other random variables. They don't mention percentiles, but sample questions 4.5 and 4.18 are percentile questions.

Whenever you work with a random variable, you may study the probability that the random variable is greater than or less than something, and you may study percentiles of the random variable.

In this course, we discuss three random variables (among others):

1. Present value of insurance benefits
2. Present value of annuity payments
3. Present value of future loss

In this lesson, we will discuss probabilities and percentiles of the present values of insurance random variable.

## 16.1 Introduction

Whenever you have a random variable $X$ and a function $g(x)$, you can create a new random variable $Y = g(X)$. You can then study the probability of $Y$ being in a range. Usually this will involve applying the inverse function $g^{-1}(y)$ to the range and studying the probability of that inverse range under the original distribution. (Let's not immediately be concerned about whether a well-defined inverse exists.)

Let's do a few examples to illustrate the point.

**EXAMPLE 16A** You invest 10,000. The compound annual effective rate of return over a five year period is uniformly distributed on $[0.01, 0.09]$.

Calculate the probability that at the end of 5 years you will have at least 13,000.

**SOLUTION**: The higher the rate of return, the more you will have. Therefore, we need to identify the minimum rate of return resulting in 13,000.

If $I$ is the interest rate, then the amount of money you have at the end of five years is $10,000(1 + I)^5$. Set this equal to 13,000 and solve for $I$.

$$
\begin{array}{l}
10,000(1 + I)^5 = 13,000 \\
(1 + I)^5 = 1.3 \\
I = \sqrt[5]{1.3} - 1 = 0.053874 \\
\end{array}
$$

So you have at least 13,000 if and only if $I \geq 0.053874$. What is the probability of that? $I$ is uniform on $[0.01, 0.09]$, so the probability of that is

$$
\Pr(I \geq 0.053874) = \frac{0.09 - 0.053874}{0.09 - 0.01} = \boxed{0.4516}
$$

In this example, the transforming function was $y = g(i) = (1 + i)^5$. That is a one-to-one monotonically increasing function. Higher values of $y$ correspond to higher values of $i$. To determine the probability that $y$ is higher than something, you determine the probability that $i$ is greater than $f$-inverse of the something.

Now consider the case of a monotonically decreasing function.

327



<!-- page 350 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

EXAMPLE 16B The price per ounce of gold at the end of one year is uniformly distributed on [1000, 3000]. You will have 5000 at the end of one year.

Calculate the probability that you will have enough money to buy at least 2 ounces of gold.

SOLUTION: While the answer is fairly obvious, let's go through the steps anyway. The higher the price, the fewer ounces of gold that you will be able to buy. Let's identify the price that will allow you to buy 2 ounces; then we calculate the probability that the actual price is lower than this price.

Since you will have 5000, the price of gold allowing you to buy 2 ounces is 2500.

The probability that the price of gold is 2500 or less, under the uniform distribution, is $\frac{2500 - 1000}{3000 - 1000} = 0.75$.

In this example, the transforming function was $y = 5000 / x$. When $x \leq 2500$, then $y \geq 2$. When the transforming function is one-to-one monotonically decreasing, then higher values of $y$ correspond to lower values of $x$.

Most of the functions we'll deal with are monotonic, which makes them simple. A somewhat more complicated case that we'll deal with is a function like the following:

EXAMPLE 16C You play a gamble. A random number uniformly distributed between 0 and 30 inclusive is picked. If the number is 10 or lower, you pay 10. If the number is greater than 10, you receive 25 minus the number; if the result is negative, it represents an amount that you pay. For example, if the number is 15, you receive 10, while if the number is 27, you pay 2.

Calculate the probability that you will receive at least 5.

SOLUTION: If the number is in the interval [0, 10], you receive nothing. Otherwise we want to know when $X - 25$ (where $X$ is the uniform random number) is less than or equal to $-5$. This happens when $X \leq 20$. So to receive at least 5, the random number must be in the interval (10, 20]. The probability of $X$ being in that interval of length 10 is $10 / 30 = 1 / 3$.

The complication in this example is that the function is monotonic on [0, 10]—in fact, it's constant—and then jumps and is monotonically decreasing afterwards. We had to take care of the [0, 10] range separately, and then find the number between 10 and 30 for which the gain is greater than 5. That number, and anything lower, but not lower than 10, is the range we need the probability of.

If you understand these three examples, you're ready for almost any probability question on this exam.

## 16.2 Probabilities for continuous insurance variables

If $Z$ is the present value random variable for an insurance payable at the moment of death, it is continuous. It is a function of $T_{x}$. Moreover, for many insurances, it is monotonically decreasing: the later one dies, the lower the present value of the insurance benefit. Thus a lower $Z$ will correspond to a higher $T_{x}$.

Let's look at graphs for common insurances showing the relationship between the present value of an insurance and survival time. See Figure 16.1. Whole life insurance is monotonically decreasing. The transforming function is $F_{Z}(z) = v^{z}$. Higher $Z$'s correspond to lower $T_{x}$'s. Suppose you wanted to know the probability that the present value of a whole life insurance $Z$ is greater than 0.6. You would draw Figure 16.1a, start at $Z = 0.6$, and move to the right until you hit the graph, which would happen at the point $(t, v^t)$ for some $t$. But since $v^t = 0.6$, it follows that $t = (\ln 0.6) / \ln v$. Since $Z$ is above 0.6 only to the left of this point, the probability of $Z > 0.6$ is the probability that $T_{x} < (\ln 0.6) / \ln v$, or $(\ln 0.6) / \ln v q_{x}$.

Term and endowment insurances are also monotonically decreasing, so the same graphic technique would work for term and endowment insurance, and in fact would give the same answer. Notice that if you wanted to know the probability that a term insurance is greater than 0.4, and you move right along the line $z = 0.4$, since you hit the graph at $t = 20$, the answer is $20q_{x}$. If you wanted to know the probability that an endowment insurance is greater than 0.4, since $Z$ is above 0.4 at all points, the probability is 1.

A deferred insurance is like Example 16C. We have to handle the deferral period separately. Suppose you wanted to know the probability that a deferred whole life insurance is greater than 0.4. As you can see from Figure 16.1d, $Z$ is above 0.4 starting at $T_{x} = 20$ up to a point slightly higher than 20. It follows that the required probability is the probability of $T_{x}$ being greater than 20 but less than $t = (\ln 0.4) / \ln v$, or $20p_{x} - t p_{x}$. Conversely, if you want to

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 351 -->

16.2. PROBABILITIES FOR CONTINUOUS INSURANCE VARIABLES

![img-0.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p351-i0-img-0.jpeg)
(a) Whole life

![img-1.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p351-i1-img-1.jpeg)
(b) 20-year term

![img-2.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p351-i2-img-2.jpeg)
(c) 20-year endowment insurance

![img-3.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p351-i3-img-3.jpeg)
(d) 20-year deferred whole life
Figure 16.1: Relation of present value random variable to survival time random variable. The graphs were drawn with  $\delta = 0.04$ .

calculate the probability that  $Z < 0.4$ , you automatically get the deferral period, and you also get the late period beyond the point at which  $v^t = 0.4$ , so  $\operatorname{Pr}(Z < 0.4) = _{20}q_x + _{1}p_x$ .

Let's summarize the two steps for calculating the probability that the present value random variable of an insurance  $Z$  is in a certain range:

1. Calculate the times of death  $T_{x}$  that correspond to the desired range of  $Z$ . This calculation involves the interest rate only; it does not involve the mortality function in any way. It involves finding  $T$  such that some function of  $v^{T}$  is in the desired range.
2. Calculate the probability of death in the range of  $T_{x}$  determined in the first step. This calculation involves the mortality function only; it does not involve the interest rate in any way.

Notice how this calculation contrasts with the calculation of expected values or other moments of  $Z$ . The calculation of moments is done in one step, and involves both the interest rate and the mortality function simultaneously.

EXAMPLE 16D For a life age 30:

i)  $Z$  is the present value random variable for a 10-year deferred whole life insurance of 1 payable at the moment of death.
ii)  $\mu_{30 + t} = 1 / (70 - t), 0 < t < 70$
iii)  $\delta = 0.06$

Calculate  $\operatorname{Pr}(Z < 0.25)$ .

SOLUTION: The first step is to find the times of death  $T$  for which  $Z < 0.25$ . Use a graph like Figure 16.1d, which may not be scaled correctly for this  $v$  and deferral period but gives us the general idea. Since  $Z = 0$  for death in the

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 352 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

first ten years, that period is included. In addition, there is a period at the end in which $Z < 0.25$. Use the interest rate to determine this period:

$$
\begin{array}{l}
v^{T_{30}} < 0.25 \\
T_{30} > -\frac{\ln 0.25}{\delta} = -(\ln 0.25)/0.06 = 23.105 \\
\end{array}
$$

So $\operatorname{Pr}(Z < 0.25) = {}_{10}\eta_{30} + {}_{23.105}p_{30}$.

The second step is to calculate the probabilities of death. This step uses the mortality function only. Mortality is uniformly distributed with $\omega - 30 = 70$, so

$$
\Pr(Z < 0.25) = {}_{10}\eta_{30} + {}_{23.105}p_{30} = \frac{10}{70} + \frac{46.895}{70} = \boxed{0.8128}
$$

If the force of mortality is constant, you can combine the two steps. You can skip the logging of the bound, since you end up exponentiating it when calculating the mortality probabilities, as the next example demonstrates. However, only use this shortcut if you are comfortable with it.

**EXAMPLE 16E** For a life age 30:

i) $Z$ is the present value random variable for a 10-year deferred whole life insurance of 1 payable at the moment of death.
ii) $\mu_{30 + t} = 0.01, t > 0$
iii) $\delta = 0.06$

Calculate $\operatorname{Pr}(Z < 0.25)$.

**SOLUTION**: Once again we want the sum of $_{10}\eta_{x}$ and $\operatorname{Pr}(v^{T_{30}} < 0.25)$. The latter is

$$
\begin{array}{l}
\Pr(e^{-0.06T_{30}} < 0.25) = \Pr(T_{30} > -(\ln 0.25)/0.06) \\
= e^{(0.01\ln 0.25)/0.06} \\
= 0.25^{1/6} = 0.793701 \\
\end{array}
$$

Adding $_{10}\eta_{x} = 1 - e^{-0.1}$, the final answer is $\operatorname{Pr}(Z < 0.25) = 1 - e^{-0.1} + 0.793701 = \boxed{0.8889}$.

By similar reasoning, if $Z$ is the random variable for whole life and the force of mortality is the constant $\mu$, then $\operatorname{Pr}(Z < z) = z^{\mu/\delta}$. In particular, the probability that $Z$ is less than its mean is $(\mu / (\mu + \delta))^{\mu/\delta}$.

**Quiz 16-1** For a life age 60:

i) $Z$ is the present value random variable for a 10-year deferred 10-year term life insurance of 1 payable at the moment of death.
ii) $\mu_{60 + t} = 1 / (2(50 - t)), 0 < t < 50$
iii) $\delta = 0.04$

Calculate $\operatorname{Pr}(Z > 0.4)$.

When the benefits vary by interval, the present value random variable decreases monotonically in each interval, but may increase from one interval to the next, so it is necessary to analyze each interval separately.

**EXAMPLE 16F** A whole life insurance on (40) pays a benefit at the moment of death. The benefit is $1000 if death occurs before age 65 and $2000 if death occurs after age 65.

You are given:

i) $Z$ is the present value random variable for the insurance.
ii) $_{t}p_{40} = (80 - t)/80, t < 80$
iii) $\delta = 0.05$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 353 -->

16.2. PROBABILITIES FOR CONTINUOUS INSURANCE VARIABLES

![img-4.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p353-i0-img-4.jpeg)
Figure 16.2: Graph of insurance present value for Example 16F

Calculate  $\operatorname*{Pr}(Z > 500)$ .

SOLUTION:  $Z$  is now a decreasing function of  $T_{40}$  through duration 25, then doubles, then decreases again. See Figure 16.2 for a graph of  $Z$  as a function of  $T_{40}$ .

At duration 25,  $Z = 1000e^{-0.05(25)} = 286.50$  right before jumping and  $2000e^{-0.05(25)} = 573.01$  right after jumping. Thus, we need to compute two values of  $T_{40}$ : the value in the range [0, 25] for which  $Z = 500$  and the value in the range (25, 80] for which  $Z = 500$ .

In the first range:

$$
\begin{array}{l} 1 0 0 0 v ^ {t} = 5 0 0 \\ v ^ {t} = 0. 5 \\ t \ln v = \ln 0. 5 \\ t = - \frac {\ln 0 . 5}{0 . 0 5} = 1 3. 8 6 \text {s i n c e} \ln v = - \delta = - 0. 0 5 \\ \end{array}
$$

$Z$  is greater than 500 when  $T_{40} < 13.86$ . In the second range:

$$
\begin{array}{l} 2 0 0 0 v ^ {t} = 5 0 0 \\ v ^ {t} = 0. 2 5 \\ t \ln v = \ln 0. 2 5 \\ t = - \frac {\ln 0 . 2 5}{0 . 0 5} = 2 7. 7 3 \\ \end{array}
$$

If  $T_{40} > 25$ , then  $Z > 500$  when  $T_{40} < 27.73$ .

Therefore

$$
\Pr (Z > 5 0 0) = _ {1 3. 8 6} / _ {4 0} + _ {2 5 (2. 7 3)} / _ {4 0} = \frac {1 3 . 8 6 + 2 7 . 7 3 - 2 5}{8 0} = \boxed {0. 2 0 7 4}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 354 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

# 16.3 Distribution functions of insurance present values

The cumulative distribution function  $F(x)$  of a random variable  $X$  is defined by  $F(x) = \operatorname{Pr}(X \leq x)$ . We're going to graph distribution functions for the present value random variables of insurances paying at the moment of death.

Whole Life For a whole life insurance of  $1, Z = v^{T_x}$ , so

$$
\begin{array}{l} F _ {Z} (z) = \Pr (Z \leq z) \\ = \Pr (v ^ {T _ {x}} \leq z) \\ = \Pr (T _ {x} \ln v \leq \ln z) \\ = \Pr \left(T _ {x} \geq - (\ln z) / \delta\right) \\ = - (\ln z) / \delta p _ {x} \\ \end{array}
$$

![img-5.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p354-i0-img-5.jpeg)
Figure 16.3: Distribution function for whole life

The larger  $T_{x}$ , the lower the present value of the payment. While the parametric function used to draw the graph may allow arbitrarily long lifetimes, their probabilities are so small that

$\operatorname{Pr}(Z \leq v^t)$  for large  $t$  is very close to 0, resulting in an almost horizontal graph near  $z = 0$ . The graph then rises steeply over the period when mortality is most likely, and flattens out at the top since the present value of  $Z$  is high only for early deaths. A graph of a typical pattern for a whole life random variable is shown in the figure to the right, Figure 16.3.

Term Life For an  $n$ -year term life insurance,  $Z = v^{T_x}$  when  $T_x \leq n$ , otherwise 0. Thus when  $z \geq v^n$ , then  $F_Z(z)$  is the same as for whole life, but when  $z < v^n$ , the probability that  $Z < z$  is the same as for when  $z = v^n$ , namely  $_n p_x$ , since once you know that the present value of the insurance is less than  $v^n$ , which means that it is not paid within  $n$  years, you know that it is 0. A graph of a typical pattern for a term insurance is shown in the figure to the right, Figure 16.4.

Endowment Insurance For an  $n$ -year endowment insurance,  $Z = v^{T_x}$  when  $T_x \leq n$ , otherwise  $v^n$ . Thus when  $z \geq v^n$ , then  $F_Z(z)$  is the same as for whole life, but when  $z < v^n$ , the probability that  $Z < z$  is 0. A graph of a typical pattern for an endowment insurance is shown in Figure 16.5a.

![img-6.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p354-i1-img-6.jpeg)
Figure 16.4: Distribution function for term life

Deferred Whole Life For an  $n$ -year deferred whole life insurance,  $Z = v^{T_x}$  when  $T_x > n$ , otherwise 0. Thus the probability of  $Z \leq z$  is the probability of  $Z < z$  for  $Z$  the EPV of a whole life, plus the probability of  $T_x \leq n$ , or  $_n q_x$ . The whole life graph is shifted upwards by  $_n q_x$ , subject to the constraint that the graph cannot go above 1. The graph reaches 1 at the value of  $Z$  corresponding to survival for  $n$  years, or  $v^n$ ; that is the maximum present value for a deferred whole life insurance. A graph of a typical pattern for a deferred whole life insurance is shown in Figure 16.5b.

# 16.4 Probabilities for discrete variables

Present value random variables for insurances payable at the end of the year of death are discrete random variables. They jump in value at every integer. Calculating probabilities for them involves logic similar to continuous calculations, but you need to determine the integer corresponding to the real number you're working with.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 355 -->

16.4. PROBABILITIES FOR DISCRETE VARIABLES

![img-7.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p355-i0-img-7.jpeg)
(a)  $n$ -year endowment insurance

![img-8.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p355-i1-img-8.jpeg)
(b)  $n$ -year deferred whole life
Figure 16.5: Cumulative distribution function for standard insurances of 1 payable at the moment of death

EXAMPLE 16G For a 30-year term life insurance on (60) paying a benefit at the end of the year of death:

i)  $Z$  is the present value random variable for the insurance.
ii) Mortality is uniformly distributed with  $\omega = 100$ .
iii)  $i = 0.05$

Calculate the probability that  $Z$  is greater than its mean.

SOLUTION: First we have to calculate  $\mathbf{E}[Z]$ . Without loss of generality, we can set the benefit equal to 1. Note that  $\omega - x = 100 - 60 = 40$ .

$$
\mathbf {E} [ Z ] = \frac {a _ {\overline {{3 0 0}}}}{4 0} = \frac {1 - (1 / 1 . 0 5) ^ {3 0}}{4 0 (0 . 0 5)} = 0. 3 8 4 3 1 1
$$

Since the function is monotonically decreasing,  $Z$  less than its mean means  $T_{60}$  is greater than something. Let's first solve the question for a continuous insurance, one that pays at the moment of death. Then we want

$$
\left(\frac {1}{1 . 0 5}\right) ^ {T _ {6 0}} > 0. 3 8 4 3 1 1
$$

$$
T _ {6 0} <   - \frac {\ln 0 . 3 8 4 3 1 1}{\ln 1 . 0 5} = 1 9. 6 0
$$

For our discrete insurance, if death occurs after the  $19^{\text{th}}$  anniversary, the present value of the payment will be  $v^{20}$ , which is less than  $v^{19.60}$ . So  $Z$  is greater than its mean only if death occurs within the first 19 years. The probability of that is  $19q_{60} = 19/40 = \boxed{0.475}$ .

Although I doubt the exam will involve itself in the subtlety of strict versus non-strict inequalities, here's an example where the strictness of the inequality matters.

EXAMPLE 16H For a whole life insurance on (40) paying 1 at the end of the year of death:

i)  $Z$  is the present value random variable for the insurance.
ii)  $\mu_{40 + t} = 0.05$
iii)  $v = 0.9$

Calculate  $\operatorname{Pr}(Z > 0.6561)$ .

SOLUTION: Notice that  $0.6561 = v^4$ , so  $Z > 0.6561$  if and only if it is discounted for less than 4 years. Thus death must occur within 3 years, and  $\operatorname{Pr}(Z > 0.6561) = 3q_{40} = 1 - e^{-0.05(3)} = \boxed{0.1393}$ . If you had been asked for  $\operatorname{Pr}(Z \geq 0.6561)$ , then a death in the  $4^{\text{th}}$ s year would also count since  $Z = 0.6561$  in that year, and the answer would be  $4q_{40} = 1 - e^{-0.05(4)} = 0.1813$ . In fact,  $\operatorname{Pr}(Z = 0.6561) = 0.1813 - 0.1393 = 0.0420$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 356 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

![img-9.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p356-i0-img-9.jpeg)

Quiz 16-2 For a 10-year deferred whole life insurance of 1 on a life currently age $x$ payable at the end of the year of death, you are given

i) $Z$ is the present value random variable for the insurance.
ii) ${}_{t}p_{x} = \sqrt{(60 - t) / 60}, t < 60$
iii) $v = 0.9$

Calculate $\operatorname{Pr}(Z < 0.1)$.

# 16.5 Percentiles

Percentiles are the inverses of probabilities. For a continuous random variable, the $100p^{\text{th}}$ percentile is the number $\pi_p$ such that the probability that the random variable is less than or equal to $\pi_p$ is $p$. We won't deal with percentiles of discrete variables, which aren't always well-defined. We will only discuss insurances payable at the moment of death.

Percentile questions are solved in two steps, just like probability questions, but the two steps are in the reverse order:

1. First calculate the time $t$ at which the value of the present value random variable is at the desired percentile. This calculation uses the mortality function only, not the interest rate.
2. Now calculate the value of the present value random variable if death occurs at the time determined in the first step. This calculation uses the interest rate only, not the mortality function. The present value is some function of $v^t$.

For an insurance random variable that is monotonically decreasing, higher percentiles correspond to lower survival times. The $100p^{\text{th}}$ percentile of the present value random variable is attained at the $100(1 - p)^{\text{th}}$ percentile of $T_x$. Set $_t q_x = 1 - p$ and solve for $t$. Equivalently, set $_t p_x = p$. Then, the desired percentile of the insurance random variable will be $v^t$. However, if the resulting $t$ is greater than the period of the insurance—for example, past the maturity of an endowment insurance or the expiry of a term insurance—then the percentile is 0 for term and $v^n$ for endowment insurance.

To repeat, for a level benefit whole life insurance, the $100p^{\text{th}}$ percentile of the present value is based on the $100(1 - p)^{\text{th}}$ percentile of the time to death random variable. So if $Z$ is the present value random variable for a whole life insurance on $(x)$ and you wanted to calculate the $30^{\text{th}}$ percentile of $Z$, you would determine $\tilde{A}_{x + t}$ for a certain $t$. What percentile of the survival distribution would $t$ be?

You can use graphs like Figure 16.1 to help you work percentile questions. In the appropriate graph, observe where $Z$ attains the bottom $p$ of its values, and select the top of that range. The height of that boundary point $(t, v^t)$ is the $100p^{\text{th}}$ percentile of $Z$.

EXAMPLE 161 For a life age 30:

i) $\mu_{30 + t} = 0.0001t^2$
ii) $\delta = 0.05$
iii) $Z$ is the present value random variable for a 35-year endowment insurance of 1 on (30).

Calculate the $40^{\text{th}}$ percentile of $Z$.

SOLUTION: The first step is to find the $t$ corresponding to the $40^{\text{th}}$ percentile of $Z$. The $40^{\text{th}}$ percentile of $Z$ corresponds to the $60^{\text{th}}$ percentile of $T_{30}$. We calculate $p_{30}$:

$$
{ } _ { t } p _ { 3 0 } = \exp \left( - \int _ { 0 } ^ { t } 0 . 0 0 0 1 u ^ { 2 } \mathrm { d } u \right) = \exp \left( - \frac { 0 . 0 0 0 1 t ^ { 3 } } { 3 } \right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 357 -->

16.5. PERCENTILES

The $t$ such that $_{1}p_{30} = 0.40$ is the $60^{\mathrm{th}}$ percentile of $T_{30}$, since there is a $40\%$ chance of surviving $t$ years, so there is a $60\%$ chance of not surviving that long. Then

$$
\begin{array}{l}
\exp \left(- \frac {0 . 0 0 0 1 t ^ {3}}{3}\right) = 0. 4 \\
\frac {0 . 0 0 0 1 t ^ {3}}{3} = - \ln 0. 4 = 0. 9 1 6 2 9 1 \\
t ^ {3} = 2 7 4 8 8. 7 2 \\
t = 3 0. 1 7 9 9 \\
\end{array}
$$

The second step is to calculate the value of $Z$ when $t = 30.1799$. If death occurs at time 30.1799, the present value of the death benefit is $e^{-0.05(30.1799)} = \boxed{0.2211}$.

If $t$ had been 35 or greater, the answer would have been $e^{-0.05(35)}$, since a payment would be made at time 35 in such a case.

As we mentioned for probabilities, it is possible to combine the two steps if the force of mortality is constant. You do not have to log $v$, since you'll end up exponentiating it when calculating $v^T$. But only use that shortcut if you're comfortable with it. We also found that for whole life, $\operatorname{Pr}(Z < z) = z^{\mu/\delta}$. By setting this equal to $p$, we can quickly calculate the percentile. This also works for $n$-year term and endowment insurance if the resulting time is in the $n$-year period, but it may be necessary to log to verify this. In the next example, we illustrate this.

**EXAMPLE 16J** For a life age 30,

i) $\mu_{30 + t} = 0.02$
ii) $\delta = 0.06$
iii) $Z$ is the present value random variable for a 20-year term insurance of 1 on (30) payable at the moment of death.

1. Determine the median of $Z$.
2. Determine the $80^{\text{th}}$ percentile of $Z$.

**SOLUTION:** 1. Using the shortcut, $z^{0.02 / 0.06} = 0.5$, so $z = 0.5^3 = 0.125$. The corresponding time is $e^{-0.06t} = 0.125$, or $t = -(\ln 0.125) / 0.06 = 34.66 > 20$, so the median is $\boxed{0}$.

2. This time, $Z = 0.8^3 = \boxed{0.512}$, and $-(\ln 0.512) / 0.06 = 11.16 < 20$, so 0.512 is really the $80^{\text{th}}$ percentile.

A trickier case is when $Z$ is not a monotonic function of $T_{x}$. For example, for a deferred insurance, the benefit is worth 0 if $T_{x}$ is less than the deferral period, but is positive if $T_{x}$ is greater. If the deferral period is $n$, to calculate the $100p^{\text{th}}$ percentile, you must consider the point $t > n$ such that the probability that $T_{x}$ is between $t$ and $n$ is $1 - p$. This is illustrated in Figure 16.1d.

**EXAMPLE 16K** For a life currently age 30,

i) $\mu_{30 + t} = 0.0001t^{2}$
ii) $\delta = 0.05$
iii) $Z$ is the present value random variable for a 20-year deferred insurance of 1 on (30).

$(\mu_{30 + t}$ and $\delta$ are the same as in Example 16I.)

Calculate the $80^{\text{th}}$ percentile of $Z$.

**SOLUTION:** We have to calculate $t > 20$ such that $\operatorname{Pr}(20 \leq T_{30} \leq t) = 0.20$. This is illustrated in Figure 16.6, where $t$ is chosen so that the interval between 20 and $t$ is the interval on which $Z$ realizes the highest $20\%$ of its possible values. The $80^{\text{th}}$ percentile of $Z$ is then $v^{t}$. To compute $t$, we need to make $\operatorname{Pr}(20 \leq T_{30} \leq t) = 0.2$, or $_{20}p_{30} - _{t}p_{30} = 0.2$.

$$
_{20}p_{30} = \exp \left(- \frac {0 . 0 0 0 1 (2 0 ^ {3})}{3}\right) = e ^ {- 0. 2 6 6 6 6 7} = 0. 7 6 5 9 2 8
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 358 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

![img-10.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p358-i0-img-10.jpeg)
Figure 16.6: Deferred insurance example, example 16K

Table 16.1: Summary of probability and percentile concepts

- To calculate  $\operatorname{Pr}(Z \leq z)$  for continuous  $Z$ , draw a graph of  $Z$  as a function of  $T_x$ . Identify the parts of the graph that are below the horizontal line  $Z = z$ , and the corresponding  $t$ 's. Then calculate the probability of  $T_x$  being in the range of those  $t$ 's.
- In the case of constant force of mortality  $\mu$  and constant force of interest  $\delta$ ,  $\operatorname{Pr}(Z \leq z) = z^{\mu / \delta}$ .
- For discrete  $Z$ , identify  $T_{x}$  and then identify  $K_{x} + 1$  corresponding to that  $T_{x}$ .
- To calculate percentiles of continuous  $Z$ , draw a graph of  $Z$  as a function of  $T_{x}$ . Identify where the lower parts of the graph are, and how they vary as a function of  $T$ . For example, for whole life, higher  $T$  lead to lower  $Z$ . For  $n$ -year deferred whole life, both  $T_{x} < n$  and higher  $T_{x}$  lead to lower  $Z$ . Write an equation for the probability  $Z$  is less than  $z$  in terms of mortality probabilities expressed in terms of  $t$ . Set it equal to the desired percentile, and solve for  $t$  or for  $e^{kt}$  for any  $k$ . Then solve for  $z$  (which often is  $v^{t}$ ).

So we want  $t$  such that  $_t p_{30} = 0.565928$ .

$$
\begin{array}{l} \exp \left(- \frac {0 . 0 0 0 1 t ^ {3}}{3}\right) = 0. 5 6 5 9 2 8 \\ \frac {0 . 0 0 0 1 t ^ {3}}{3} = - \ln 0. 5 6 5 9 2 8 = 0. 5 6 9 2 9 0 \\ t = \sqrt [ 3 ]{1 7 0 7 8 . 6 3} = 2 5. 7 5 2 4 0 0 \\ \end{array}
$$

Then  $Z = e^{-0.05(25.752400)} = 0.275927$ .

![img-11.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p358-i1-img-11.jpeg)

Quiz 16-3 A 10-year deferred 20-year term insurance on (60) pays a benefit of 1 at the moment of death. You are given:

i)  $\mu_{x} = 1 / (110 - x)$
ii)  $\delta = 0.02$
iii)  $Z$  is the present value random variable for the insurance.

Calculate the  $90^{\mathrm{th}}$  percentile of  $Z$ .

Non-monotonic present values can also occur if the benefit is not level. An extreme case is a continuously increasing insurance, one that pays  $t$  for death at time  $t$ , whose present value is  $T_{x}v^{T_{x}}$ , so it reaches a maximum and then declines thereafter. To calculate the  $100p^{\text{th}}$  percentile, one would have to find  $a$  less than the maximum and  $b$  greater, such that the probability that  $T_{x}$  is in  $[a,b]$  is  $1 - p$ . Such a question would be too difficult for the exam.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 359 -->

EXERCISES FOR LESSON 16
337

# Exercises

16.1. For a whole life insurance of 1000 on $(x)$ payable at the moment of death, you are given

i) $\mu_{x + t} = 0.04$
ii) $\delta_t = \begin{cases} 0.06 &amp; t < 10 \\ 0.03 &amp; t \geq 10 \end{cases}$
iii) $Z$ is the present value random variable for the insurance.

Calculate $\operatorname{Pr}(Z \leq 400)$.

16.2. $Z$ is the present value random variable for a 30-year term life insurance on $(x)$ payable at the moment of death. You are given

i) $\mu_{x + t} = \begin{cases} 0.01 &amp; t < 10 \\ 0.02 &amp; t \geq 10 \end{cases}$
ii) $\delta = 0.04$

Calculate $\operatorname{Pr}(Z > 0.25)$.

16.3. A special whole life insurance on (50) has a benefit of 1 plus a refund of the net single premium without interest, payable at the moment of death. You are given:

i) $Z$ is the present value random variable for the insurance.
ii) $\mu_{x} = 1 / (80 - x), x < 80$
iii) $\delta = 0.06$

Calculate $\operatorname{Pr}(Z > 0.5)$.

16.4. For a 10-year deferred whole life insurance on $(x)$ payable at the moment of death:

i) $Z$ is the present value random variable.
ii) $\mu_{x + t} = \begin{cases} 0.01 &amp; t \leq 10 \\ 0.02 &amp; t > 10 \end{cases}$
iii) $\delta = 0.05$

Calculate $\operatorname{Pr}(Z > 0.5)$.

16.5. [SOA4-S86:21] You are given the following for (40):

i) Mortality is uniformly distributed with $\omega = 100$.
ii) $Z =$ the present value random variable for a 5-year deferred life insurance of 1.
iii) $M =$ Mode of $Z$.

Which of the following are true?

I. $F_Z(0) > 0$
II. $M = v^{5}$
III. $\operatorname{Pr}(Z < v^{30}) = 0.5$

(A) I and II only
(B) I and III only
(C) II and III only
(D) I, II and III
(E) The correct answer is not given by (A), (B), (C), or (D).

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 360 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

16.6. For a special whole life insurance payable at the moment of death on (35):

i) $Z$ is the present value random variable.
ii) $b_{t} = \begin{cases} 1000 &amp; t \leq 10 \\ 2000 &amp; t > 10 \end{cases}$
iii) Mortality follows the Standard Ultimate Life Table, with uniform distribution of deaths between integral ages.
iv) $i = 0.05$

Calculate $\operatorname{Pr}(Z > 700)$.

16.7. Z is the present value random variable for a whole life insurance on (20) paying a benefit of 1000 at the end of the year of death. You are given:

i) $\mu_{x} = 1 / (100 - x), x < 100$
ii) $i = 0.06$

Calculate $\operatorname{Pr}(Z > 500)$.

16.8. For a 20-year endowment insurance on (45) paying a benefit of 1000 at the end of the year of death or at the end of the 20th year if earlier, you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.06$
iii) Z is the present value random variable for the endowment insurance.

Calculate $\operatorname{Pr}(Z \leq 600)$.

16.9. For a unit face amount 10-year deferred whole life on a life age $x$ payable at the moment of death:

i) $\mu_{x + t} = 0.01$ for $t > 0$
ii) $\delta = 0.06$

Calculate the $90^{\text{th}}$ percentile of the present value random variable for the insurance.

16.10. You are given:

i) $(x)$ is subject to a constant force of mortality, $\mu_{x + t} = 0.05$.
ii) Z is the present value random variable of a 20-year deferred whole life insurance of 1000 on (x) with benefit payable at the moment of death.
iii) $\delta = 0.06$

Calculate the $60^{\text{th}}$ percentile of Z.

16.11. [1999 C3 Sample:44] For a 10-year deferred whole life insurance of 1 payable at the moment of death on a life age 35, you are given:

- The force of interest is $\delta = 0.10$.
- The force of mortality is $\mu = 0.06$.
- Z is the present value random variable for this insurance.

Determine the $90^{\text{th}}$ percentile of Z.

(A) 0.1335
(B) 0.1847
(C) 0.2631
(D) 0.4512
(E) 0.4488

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 361 -->

EXERCISES FOR LESSON 16
339

16.12. [3-S00:21] A risky investment with a constant rate of default will pay:
i) principal and accumulated interest at 16% compounded annually at the end of 20 years if it does not default.
ii) zero if it defaults.

A risk-free investment will pay principal and accumulated interest at 10% compounded annually at the end of 20 years.

The principal amounts of the two investments are equal.

The expected present values of the two investments are equal at time zero.

Calculate the median time until default or maturity of the risky investment.

(A) 9
(B) 10
(C) 11
(D) 12
(E) 13

16.13. [CAS4A-F96:6] (2 points) A whole life insurance has a present value benefit function $Z = v^T$. The force of interest is twice the force of mortality, and both are constant.

Determine the ratio of the mean of $Z$ to the median of $Z$.

(A) Less than 0.80
(B) At least 0.80, but less than 0.95
(C) At least 0.95, but less than 1.10
(D) At least 1.10, but less than 1.25
(E) At least 1.25

16.14. A 20-year endowment insurance on (40) is payable at the moment of death.

You are given:
i) Mortality is uniformly distributed with $\omega = 100$.
ii) $\delta = 0.04$.

Calculate the median of the present value random variable for the insurance.

16.15. $Z$ is the present value random variable for a whole life insurance on $(x)$ payable at the moment of death. You are given:
i) $\mu_{x + t} = 0.01t$
ii) $\delta = 0.04$

Calculate the $80^{\text{th}}$ percentile of $Z$.

16.16. $Z$ is the present value random variable for a whole life insurance on $(x)$ payable at the moment of death. You are given:
i) $\mu_{x + t} = 0.3 / (40 - t), t < 40$
ii) $\delta = 0.04$

Calculate the $30^{\text{th}}$ percentile of $Z$.

16.17. $Z$ is the present value random variable of a 10-year deferred whole life insurance on $(x)$ payable at the moment of death. You are given:
i) $\mu_{x + t} = 0.01t$
ii) $\delta = 0.04$

Calculate the $70^{\text{th}}$ percentile of $Z$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 362 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

16.18. You are given:

i) $\mu_{x} = 0.001(1.05^{x})$
ii) $\delta = 0.04$

Calculate the third quartile of the present value of a whole life insurance of 1 on (25) payable at the moment of death.

Use the following information for questions 16.19 and 16.20:

A special whole life insurance on a life age $x$ has a benefit of 100 for years 0–10 and 200 thereafter, payable at the moment of death.

You are given:

i) $\mu_{x + t} = 0.02$ for all $t$
ii) $\delta = 0.04$
iii) $Z$ is the present value variable for the insurance.

16.19. Calculate the median of $Z$.
16.20. Calculate $\operatorname{Pr}(Z < 80)$.
16.21. $Z$ is the present value random variable for a whole life insurance on $(x)$ payable at the moment of death. You are given

i) $\mu_{x + t} = 0.01(1.07^{t})$
ii) $i = 0.05$

Calculate the $40^{\text{th}}$ percentile of $Z$.

16.22. For a special 20-year term insurance on a life age $x$ payable at the moment of death:

i) $Z$ is the present value random variable.
ii) The benefit is $b_{t} = e^{0.04t^{2}}, t \leq 20$
iii) $\mu = 0.02$
iv) $\delta = 0.06$

Calculate the $80^{\text{th}}$ percentile of $Z$.

16.23. [MLC-S07:22] For a special whole life insurance on (40), you are given:

i) The death benefit is 1000 for the first 10 years and 2500 thereafter.
ii) Death benefits are payable at the moment of death.
iii) $Z$ is the present-value random variable.
iv) Mortality is uniform with $\omega = 100$.
v) $\delta = 0.10$

Calculate $\operatorname{Pr}(Z > 700)$.

(A) 0.059
(B) 0.079
(C) 0.105
(D) 0.169
(E) 0.212

Additional old SOA Exam LTAM questions: S19:8, F21-A:6, F21-B:6

Multiple choice sample questions: 4.2, 4.18

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 363 -->

EXERCISE SOLUTIONS FOR LESSON 16
341

# Solutions

16.1. Lower $Z$ corresponds to higher $T_{x}$, since $Z = 1000v_{t}$. Let's determine the $t$ for which $v^{t} = 400 / 1000 = 0.4$. For $t = 10$, $v^{10} = e^{-0.06(10)} = 0.548812$. For $t > 10$, $v^{t} = e^{-0.6 - [0.03(t - 10)]} = 0.548812e^{-0.03(t - 10)}$, so

$$
\begin{array}{l}
0.548812 e^{-0.03(t - 10)} = 0.4 \\
0.548812 e^{0.3} e^{-0.03t} = 0.4 \\
e^{-0.03t} = 0.539943 \\
\end{array}
$$

Now, $\operatorname{Pr}(Z \leq 400) = e^{-0.04t}$, so the answer is $\operatorname{Pr}(Z \leq 400) = 0.539943^{4/3} = \boxed{0.4397}$.

16.2. $Z = e^{-0.04t}$, so

$$
\begin{array}{l}
Z > 0.25 \Rightarrow e^{-0.04T_{x}} > 0.25 \\
\Rightarrow T_{x} < \frac{-\ln 0.25}{0.04} = 34.66 \\
\end{array}
$$

However, since it is a 30-year term insurance, $Z = 0$ unless $T_{x} \leq 30$, so the probability of $Z > 0.25$ is $30q_{x}$. We calculate it:

$$
30q_{x} = 1 - e^{-0.01(10) - 0.02(20)} = 1 - e^{-0.5} = \boxed{0.3935}
$$

16.3. Let $P$ be the net single premium. $\omega - x = 30$, so we have

$$
\begin{array}{l}
\tilde{A}_{50} = \frac{1}{30} \int_{0}^{30} e^{-0.06t} \, dt \\
= \frac{1 - e^{-0.06(30)}}{30(0.06)} = 0.463723 \\
\end{array}
$$

$$
\begin{array}{l}
P = (1 + P) \tilde{A}_{50} \\
P = \frac{\tilde{A}_{50}}{1 - \tilde{A}_{50}} = \frac{0.463723}{1 - 0.463723} = 0.864707 \\
\end{array}
$$

The benefit of this insurance is 1.864707. For whole life, higher $Z$'s correspond to lower $T_{50}$'s.

$$
\begin{array}{l}
\Pr \left(1.864707 e^{-0.06T_{50}} > 0.5\right) = \Pr \left(e^{-0.06T_{50}} > 0.5 / 1.864707\right) \\
= \Pr \left(e^{-0.06T_{50}} > 0.268139\right) \\
= \Pr \left(T_{50} < -\left(\ln 0.268139\right) / 0.06\right) \\
= \Pr \left(T_{50} < 21.9375\right) \\
= 21.9375 q_{50} \\
= \frac{21.9375}{30} = \boxed{0.7313} \\
\end{array}
$$

16.4. Refer to Figure 16.1d. For 10-year deferred insurance, $Z > 0.5$ only if $T > 10$ and $T \leq t$ where $v^t = 0.5$, so $t = -\left(\ln 0.5\right) / 0.05 = 13.8629$. The survival probabilities are

$$
\begin{array}{l}
10p_{x} = e^{-0.01(10)} = 0.904837 \\
13.8629 p_{x} = e^{-0.01(10) - 0.02(3.8629)} = 0.837564 \\
\end{array}
$$

$$
\Pr(Z > 0.5) = 0.904837 - 0.837564 = \boxed{0.0673}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 364 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

16.5.

I Let $T_{40}$ be time to death for (40). Since $Z$ can never be less than zero, $F_Z(0) = \operatorname{Pr}(Z = 0)$. A 5-year deferred life insurance pays nothing if death occurs within 5 years, so $\operatorname{Pr}(Z = 0) = \operatorname{Pr}(T_{40} \leq 5) > 0$. ✓

II Tricky. $v^5$ is the maximum of $Z$, but the mode is the point of maximum probability or maximum density of $Z$. For a mixed distribution, the mode is the highest point mass. The most likely value of $Z$ is 0, since $Z = 0$ whenever $T_{40} < 5$, and that has probability of $5/60 = 1/12$. ✗

III $Z < v^{30}$ if and only if death occurs within 5 years (so that $Z = 0$) or $T_{40} > 30$ (so that $Z < v^{30}$ due to discounting 30 years). The probability of death within 5 years is $1/12$ and the probability of death after 30 years is $\frac{30}{60} = 0.5$. Therefore, $\operatorname{Pr}(Z < v^{30}) = 0.5 + 1/12 \neq 0.5$. ✗ (E)

16.6. There are two ways $Z$ could be greater than 700:

1. $T_{35} \leq 10$ and $1.05^{-T_{35}} > 0.7$.
2. $T_{35} > 10$ and $1.05^{-T_{35}} > 0.35$.

We'll calculate the probability of both.

$$
1.05^{-t} = 0.7 \Rightarrow t = -\frac{\ln 0.7}{\ln 1.05} = 7.3104
$$

$$
1.05^{-t} = 0.35 \Rightarrow t = -\frac{\ln 0.35}{\ln 1.05} = 21.5171
$$

The probability of $T_{35} < 7.3104$ is derived by calculating $l_{42.3104}$ by linear interpolation in the Standard Ultimate Life Table:

$$
l_{42.3104} = 0.3104(99,169.4) + 0.6896(99,229.8) = 99,211.05
$$

The probability of $T_{35} < 21.5171$ is derived similarly.

$$
l_{56.5171} = 0.5171(97,435.2) + 0.4829(97,651.2) = 92,539.5
$$

The probability of $Z > 700$ is $1 - _{7.3104}p_{35} + _{10}p_{35} - _{21.5171}p_{35}$. Using $l_{35} = 99,556.7$ and $l_{45} = 99,033.9$,

$$
\operatorname{Pr}(Z > 700) = \frac{99,556.7 - 99,211.05 + 99,033.9 - 92,539.5}{99,556.7} = \boxed{0.01848}
$$

16.7. If $v^{T_{20}} = 0.5$, then $T_{20} = (\ln 0.5) / (\ln v) = -(\ln 0.5) / (\ln 1.06) = 11.8957$. Thus $Z > 500$ if and only if $K_{20} + 1 \leq 11$, which means death occurs within the first 11 years. Since mortality is uniform, the probability of this is $_{11} q_{20} = 11 / 80 = \boxed{0.1375}$.

16.8. If $v^{T_{45}} = 0.6$, then $T_{45} = (\ln 0.6) / (\ln v) = -(\ln 0.6) / (\ln 1.06) = 8.7667$. Thus $Z \leq 600$ if and only if $K_{45} + 1 \geq 9$, which means survival for 8 years. Using the Standard Ultimate Life Table, $_{8} p_{45} = l_{53} / l_{45} = 998,181.8 / 99,033.9 = \boxed{0.99140}$. Notice that the answer would have been the same for a whole life policy or a 20-year term policy.

16.9. See Figure 16.7. $Z$ is highest for $T_x > 10$. To get the highest $10\%$ of values for $Z$, we need $t$ for which $_{10}p_x - {}_tp_x = 0.1$.

$$
\begin{array}{l}
_{10}p_x = e^{-0.1} = 0.904837 \\
{}_tp_x = 0.904837 - 0.1 = 0.804837 \\
\end{array}
$$

$$
e^{-0.01t} = 0.804837
$$

Then $z = v^t = e^{-0.06t} = 0.804837^6 = \boxed{0.2718}$.

16.10. This is similar to the previous exercise. $Z$ is highest for $T_x > 20$. We need $t$ for which $_{20}p_x - {}_tp_x = 0.4$.

$$
_{20}p_x = e^{-0.05(20)} = 0.367879
$$

Thus the probability of $Z = 0$ is $1 - _{20}p_x = 0.632121 > 0.6$. The $60^{\text{th}}$ percentile of $Z$ is therefore $\boxed{0}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 365 -->

EXERCISE SOLUTIONS FOR LESSON 16
343

![img-12.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p365-i0-img-12.jpeg)
Figure 16.7: Graph of $Z$ on $T_{x}$: solution to exercise 16.9

16.11. This is similar to the previous exercise. Once again, we want $t$ for which $_{10}p_z - {}_tp_x = 0.1$.

$$
\begin{array}{l}
_{10}p_{35} = e^{-0.6} = 0.548812 \\
{}_{t}p_{35} = 0.548812 - 0.1 = 0.448812 \\
e^{-0.06t} = 0.448812 \\
\end{array}
$$

Then $Z = e^{-0.1t} = 0.448812^{0.1/0.06} = \boxed{0.2631}$. (C)

This question is unusual in that the solutions are not in increasing order, but it was not a real exam question. Answer (E) would result if by mistake you discounted at $\delta = 0.06$ instead of at $\delta = 0.1$.

16.12. First we calculate the default rate.

Notice that the question does not indicate the valuation interest rate, i.e., the interest rate used to compute present values. Just because the bonds pay $10\%$ or $16\%$ does not imply that we should use one of those as a valuation rate. The valuation rate doesn't matter! Since the two investments have equal present value, they also have equal accumulated values (multiply both sides of the equality by $(1 + i)^{20}$, regardless of what $i$ is), and the accumulated values at the end of 20 years are independent of the valuation rate. So we equate the accumulated values.

$$
\begin{array}{l}
1.1^{20} = e^{-20\mu} 1.16^{20} \\
e^{-\mu} = \frac{1.1}{1.16} \\
\end{array}
$$

We want $t$ such that $e^{-\mu t} = \frac{1}{2}$, so

$$
\begin{array}{l}
\left(\frac{1.1}{1.16}\right)^{t} = 0.5 \\
t = \frac{\ln 0.5}{\ln(1.1/1.16)} = \boxed{13.0512} \quad \text{(E)}
\end{array}
$$

16.13.

$$
\mathbf{E}[Z] = \frac{\mu}{\mu + \delta} = \frac{1}{3}
$$

The median occurs at the point $m$ such that $e^{-m\mu} = 0.5$, so $m = (\ln 2)/\mu$ and the median of $Z$ is

$$
e^{-m\delta} = e^{-\delta \ln 2/\mu} = e^{-2 \ln 2} = \left(\frac{1}{2}\right)^{2} = 0.25
$$

Then the ratio of mean to median is $(1/3)/0.25 = \boxed{4/3}$ (E)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 366 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

16.14. The present value is a monotonically decreasing function of time, so the median is assumed at the median time of death $t = 30$, in which case the endowment is paid after 20 years. The answer is therefore $e^{-20(0.04)} = 0.449329$.

16.15. $Z = v^{T_x}$ is highest when $T_x$, time to death, is lowest. We want $t$ such $\operatorname{Pr}\left(e^{-0.04T} < e^{-0.04t}\right) = 0.8$, or $\operatorname{Pr}(T > t) = 0.8$, so we want to solve ${}_t p_x = 0.8$ for $t$. Survival follows a Weibull with

$$
{}_t p_x = e^{-\int_0^t 0.01t \, dt} = e^{-0.005t^2}
$$

so

$$
\ln {}_t p_x = -0.005t^2 = \ln 0.8
$$

$$
t^2 = -\frac{\ln 0.8}{0.005} = 44.6287
$$

$$
t = 6.68047
$$

Then $Z = e^{-0.04(6.68047)} = 0.7655$.

16.16. $Z$ is highest when $T_x$ is lowest. We want $t$ such that the probability of living beyond $t$ is $30\%$, or ${}_t p_x = 0.3$. For this beta distribution of mortality, ${}_t p_x = \left(\frac{40 - t}{40}\right)^{0.3}$.

$$
\left(\frac{40 - t}{40}\right)^{0.3} = 0.3
$$

$$
1 - \frac{t}{40} = 0.3^{1/0.3} = 0.018075
$$

$$
t = 40(1 - 0.018075) = 39.2770
$$

Then $Z = e^{-0.04(39.2770)} = 0.2078$.

16.17. $Z = 0$ for $T_x \leq 10$, and is then a decreasing positive function. We want $t$ such that the probability of $Z$ being greater than $v^t$ is 0.3, so we need $t$ such that $\operatorname{Pr}\left(10 < T_x \leq t\right) = 0.3$.

$$
\begin{aligned}
&amp;_{10} p_x - {}_t p_x = 0.3 \\
&amp;_{t} p_x = \exp \left(-\int_0^t 0.01t \, dt\right) = e^{-0.005t^2} \\
&amp;_{10} p_x = e^{-0.005(10^2)} = 0.606531 \\
&amp;_{t} p_x = 0.606531 - 0.3 = 0.306531 \\
&amp;e^{-0.005t^2} = 0.306531 \\
&amp;0.005t^2 = -\ln 0.306531 = 1.18244 \\
&amp;t = \sqrt{\frac{1.18244}{0.005}} = 15.3782
\end{aligned}
$$

So $Z = e^{-0.04(15.3782)} = 0.54057$.

16.18. The third quartile is the $75^{\text{th}}$ percentile.

The survival function is calculated as follows:

$$
\begin{aligned}
\int_0^t \mu_{25+u} \, du &amp;= 0.001\left(\frac{1.05^{25+u}}{\ln 1.05}\right)\bigg|_0^t \\
&amp;= \frac{0.001(1.05^{25})}{\ln 1.05}(1.05^t - 1) \\
&amp;= 0.069407(1.05^t - 1)
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 367 -->

EXERCISE SOLUTIONS FOR LESSON 16
345

Now,

$$
{}_t p_x = \exp \left(- \int_0^t \mu_{25+u} \, \mathrm{d}u\right) = \exp \left(-0.069407(1.05^t - 1)\right)
$$

We want to solve for $t$. Note that the present value is a monotonically decreasing function of survival time, so the $25^{\text{th}}$ percentile of survival time (the $t$ for which the probability of living less than that amount of time is $25\%$, or for which $_t p_{25} = 0.75$) correspond to the $75^{\text{th}}$ percentile of the present value of the insurance.

$$
\begin{array}{l}
e^{-0.069407(1.05^t - 1)} = 0.75 \\
-0.069407(1.05^t - 1) = \ln 0.75 = -0.28768 \\
1.05^t - 1 = \frac{0.287682}{0.069407} = 4.144886 \\
t = \frac{\ln 5.144886}{\ln 1.05} = \frac{1.638003}{0.048791} = 33.57241 \\
\end{array}
$$

Then $e^{-0.04(33.57241)} = 0.261088$.

16.19. This exercise is difficult because the present value jumps at time 10. Figure 16.8 shows the present value of the

![img-13.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p367-i0-img-13.jpeg)
Figure 16.8: Present value of varying benefit insurance, for exercise 16.19

insurance benefit, $Z$, as a function of $T_x$, time at death. In the shaded areas, however, there is a unique time at which the present value is equal to the $Z$ coordinate. This provides two easy possibilities, which we study first:

1. The median occurs at $t \geq 10$ but $t$ is at a point where the present value is greater than 100.
2. The median occurs at $t \geq 10$ and $t$ is at a point where the present value is less than its value right before $t = 10$.

Let's explore the first possibility. If the $Z$ is greater than 100, then $200e^{-0.04t} > 100$, or $e^{-0.04t} > 0.5$. Then the survival probability is $_t p_x = e^{-0.02t} > 0.5^{0.5} > 0.5$, so $t$ cannot be the median and this possibility is out.

Let's explore the second possibility. The present value at $t = 10$ is $100e^{-0.4}$. The present value is lower than $100e^{-0.4}$ when $T > t$ for the $t$ such that $200e^{-0.04t} = 100e^{-0.4}$, or $e^{-0.04t} = 0.5e^{-0.4}$. For this $t$, the survival probability is $_t p_x = e^{-0.02t} = \sqrt{0.5e^{-0.4}} = 0.57893 > 0.5$, so the second possibility is satisfied. So we just need the median of $T_x$, which is the $t$ for which $e^{-0.02t} = 0.5$. Then the median of $Z$ is $z = 200e^{-0.04t} = 200(0.5^2) = 50$.

16.20. From Figure 16.8, we see that $Z$ is less than 80 in two intervals:

1. When $T_x$ is less than 10 but greater than the $t$ such that $100e^{-0.04t} = 80$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 368 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

2. When $T_{x}$ is greater than the $t$ such that $200e^{-0.04t} = 80$.

For the first interval, the smallest $T_{x}$ is

$$
\begin{array}{l}
100e^{-0.04t} = 80 \\
e^{-0.04t} = 0.8 \\
t = -\frac{\ln 0.8}{0.04}
\end{array}
$$

and the probability of $-( \ln 0.8) / 0.04 < T_x < 10 $ is

$$
\begin{array}{l}
e^{0.02(\ln 0.8)/0.04} - e^{-10(0.02)} = e^{0.5\ln 0.8} - e^{-0.2} \\
= \sqrt{0.8} - e^{-0.2} \\
= 0.894427 - 0.818731 = 0.07570
\end{array}
$$

For the second interval, the smallest $T_{x}$ is

$$
\begin{array}{l}
200e^{-0.04t} = 80 \\
e^{-0.04t} = 0.4 \\
t = -\frac{\ln 0.4}{0.04}
\end{array}
$$

and the probability of $T_{x} > -(\ln 0.4) / 0.04$ is

$$
e^{0.02(\ln 0.4)/0.04} = \sqrt{0.4} = 0.63246
$$

So the total probability of $Z < 80$ is $0.07570 + 0.63246 = \boxed{0.70816}$.

16.21. $Z$ decreases in value as $T_{x}$ increases, so we want $t$ such that ${}_tp_x = \operatorname{Pr}(T_x > t) = 0.4$.

$$
\begin{array}{l}
\int_{0}^{t} 0.01(1.07^{u}) \, du = 0.01\left(\frac{1.07^{u}}{\ln 1.07}\right)\bigg|_{0}^{t} = 0.01\left(\frac{1.07^{t} - 1}{\ln 1.07}\right) \\
{}_{t}p_{x} = \exp\left(-0.01\left(\frac{1.07^{t} - 1}{\ln 1.07}\right)\right) = 0.4 \\
\end{array}
$$

$$
\begin{array}{l}
0.01(1.07^{t} - 1) = (-\ln 0.4)(\ln 1.07) = 0.06200 \\
1.07^{t} = 1 + 100(0.06200) = 7.2 \\
t = \frac{\ln 7.2}{\ln 1.07} = 29.176
\end{array}
$$

Then $Z = 1.05^{-29.176} = \boxed{0.24087}$.

16.22. The present value of the benefit is $Z = e^{0.04t^2 - 0.06t}$ for $t \leq 20$, otherwise 0. The quadratic in the exponent is 0 at $t = 0$, attains a minimum at $t = -b/2a = 0.06/2(0.04) = 0.75$, increases back to 0 at $t = 1.5$, and keeps increasing afterwards. Figure 16.9 plots $\ln Z$ for low values of $T$, so that you can see the pattern. Unlike the usual whole life percentile situation, $Z$ grows with $T_x$, except for $T_x < 0.75$, and except for $T_x > 20$ when it is 0. (We will use $x$ for the age of the insured.) We would like the $t$ for which $t \geq 1.5$ and ${}_tp_x - {}_{20}p_x = 0.2$, since the corresponding values for $Z$ in the range $[t, 20]$ will be the highest $20\%$ of the possible values of $Z$. If no such $t$ exists because the $t$ satisfying that equality is less than 1.5, the question will be harder to solve. Let's solve for $t$.

$$
\begin{array}{l}
{}_{20}p_{x} = e^{-0.02(20)} = 0.670320 \\
{}_{t}p_{x} = 0.870320 \\
e^{-0.02t} = 0.870320
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 369 -->

EXERCISE SOLUTIONS FOR LESSON 16
347

![img-14.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p369-i0-img-14.jpeg)
Figure 16.9: Plot of $\ln Z$ as function of $T_{x}$ in exercise 16.22

$$
0.02t = -\ln 0.870320 = 0.138894
$$

$$
t = \frac{0.138894}{0.02} = 6.9447
$$

Thus $Z = e^{0.04(6.9447^2) - 0.06(6.9447)} = e^{1.5125} = 4.538$.

If $t$ had been less than 1.5, the situation would be more complicated. You would then have to find $t$ such that $\operatorname{Pr}(T_x < t) + \operatorname{Pr}(1.5 - t < T_x < 20) = 1 - \pi$ for the $100\pi$ percentile.

16.23. There are two ways for $Z$ to be greater than 700:

1. Death occurs early enough so that $1000e^{-\delta t} > 700$,

$$
\begin{array}{l}
1000e^{-0.1t} > 700 \\
-0.1t > \ln 0.7 \\
t < -10 \ln 0.7 = 3.56674 \\
\end{array}
$$

The probability of this is 3.56674/60.

2. Death occurs after duration 10 but early enough so that $2500e^{-\delta t} > 700$,

$$
\begin{array}{l}
2500e^{-0.1t} > 700 \\
-0.1t > \ln 0.28 \\
t < -10 \ln 0.28 = 12.72966 \\
\end{array}
$$

The probability of death occurring in (10, 12.72966] is 2.72966/60.

The total probability is $(3.56674 + 2.72966)/60 = 0.10494$. (C)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 370 -->

16. INSURANCE: PROBABILITIES AND PERCENTILES

# Quiz Solutions

16-1. The graph of  $Z$  on  $T_{60}$  looks like this:

![img-15.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p370-i0-img-15.jpeg)

Let's check that  $v^{20} > 0.4$  by evaluating it:  $v^{20} = e^{-0.04(20)} = 0.4493$ . So  $Z > 0.4$  whenever  $10 < T_{60} \leq 20$  and at no other time. Therefore

$$
\Pr (Z > 0. 4) = _ {1 0} p _ {6 0} - _ {2 0} p _ {6 0} = \left(\frac {4 0}{5 0}\right) ^ {0. 5} - \left(\frac {3 0}{5 0}\right) ^ {0. 5} = \boxed {0. 1 1 9 8}
$$

16-2. We know that  $Z$  and  $T_{x}$  are related as in Figure 16.1d. First let's check whether  $Z$  is ever higher than 0.1.  $Z$  is at its maximum when  $K_{x} = 10$ , and is then equal to  $v^{11}$ , or

$$
0. 9 ^ {1 1} = 0. 3 1 3 8 1 1 > 0. 1
$$

So  $\operatorname{Pr}(Z < 0.1)$  is  $10q_{x}$  plus the probability that  $K_{x}$  is high enough to make  $v^{K_x + 1} < 0.1$ . Solving that for  $K_{x}$ ,

$$
0. 9 ^ {K _ {x} + 1} <   0. 1
$$

$$
K _ {x} + 1 > (\ln 0. 1) / (\ln 0. 9) = 2 1. 8 5
$$

So  $K_{x} > 20$ , which means at least 21 years of survival.  $Z$  is less than 0.1 if survival is less than 10 years or at least 21 years. So the answer is

$$
\Pr (Z <   0. 1) = _ {1 0} q _ {x} + _ {2 1} p _ {x} = \left(1 - \sqrt {5 / 6}\right) + \sqrt {3 9 / 6 0} = \boxed {0. 8 9 3 4}
$$

16-3. The graph of  $Z$  on  $T_{60}$  looks like this:

![img-16.jpeg](_assets/Lesson 16 - Insurance - Probabilities and Percentiles/p370-i1-img-16.jpeg)

We need to find  $t$  such that  $_{10}p_{60} - _{t}p_{60} = 0.1$ . Mortality is uniform with  $\omega = 110$ , so  $_{10}p_{60} = 0.8$ , so we need  $_{t}p_{60} = 0.7$ , or  $1 - t / 50 = 0.7$ , or  $t = 15$ . Then  $v^{15} = e^{-0.02(15)} = \boxed{0.7408}$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
