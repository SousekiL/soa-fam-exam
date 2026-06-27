<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 1 Survival Distributions -->



<!-- page 14 -->

# Chapter 1

# Survival Distributions

## Objectives

1. To define future lifetime random variables
2. To specify survival functions for future lifetime random variables
3. To define actuarial symbols for death and survival probabilities and develop relationships between them
4. To define the force of mortality

In Exam FM, you valued cash flows that are paid at some known future times. In Exam FAM-L, by contrast, you are going to value cash flows that are paid at some unknown future times. Specifically, the timings of the cash flows are dependent on the future lifetime of the underlying individual. These cash flows are called life contingent cash flows, and the study of these cash flows is called life contingencies.

It is obvious that an important part of life contingencies is the modeling of future lifetimes. In this chapter, we are going to study how we can model future lifetimes as random variables. A few simple probability concepts you learnt in Exam P will be used.

## 1.1 Age-at-death Random Variable

Let us begin with the age-at-death random variable, which is denoted by $T_0$. The definition of $T_0$ can be easily seen from the diagram below.

![img-0.jpeg](_assets/Chapter 1 Survival Distributions/p14-i0-img-0.jpeg)

The age-at-death random variable can take any value within $[0, \infty)$. Sometimes, we assume that no individual can live beyond a certain very high age. We call that age the limiting age, and denote it by $\omega$. If a limiting age is assumed, then $T_0$ can only take a value within $[0, \omega]$.

We regard $T_0$ as a continuous random variable, because it can, in principle, take any value on the interval $[0, \infty)$ if there is no limiting age or $[0, \omega]$ if a limiting age is assumed. Of course, to model $T_0$, we need a probability distribution. The following notation is used throughout this study manual (and in the examination).

- $F_0(t) = \operatorname{Pr}(T_0 \leq t)$ is the (cumulative) distribution function of $T_0$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 15 -->

Chapter 1 Survival Distributions

- $f_0(t) = \frac{\mathrm{d}}{\mathrm{d}t} F_0(t)$ is the probability density function of $T_0$. For a small interval $\Delta t$, the product $f_0(t)\Delta t$ is the (approximate) probability that the age at death is in between $t$ and $t + \Delta t$.

In life contingencies, we often need to calculate the probability that an individual will survive to a certain age. This motivates us to define the survival function:

$$
S_0(t) = \Pr(T_0 > t) = 1 - F_0(t).
$$

Note that the subscript “0” indicates that these functions are specified for the age-at-death random variable (or equivalently, the future lifetime of a person age 0 now).

- Not all functions can be regarded as survival functions. A survival function must satisfy the following requirements:

1. $S_0(0) = 1$. This means every individual can live at least 0 years.
2. $S_0(\omega) = 0$ or $\lim_{t\to \infty}S_0(t) = 0$. This means that every individual must die eventually.
3. $S_0(t)$ is monotonically decreasing. This means that, for example, the probability of surviving to age 80 cannot be greater than that of surviving to age 70.

Summing up, $f_0(t), F_0(t)$ and $S_0(t)$ are related to one another as follows.

|  Relations between $f_0(t), F_0(t)$ and $S_0(t)$  |   |
| --- | --- |
|  (1.1) | $f_0(t) = \frac{\mathrm{d}}{\mathrm{d}t} F_0(t) = -\frac{\mathrm{d}}{\mathrm{d}t} S_0(t),$  |
|  (1.2) | $S_0(t) = \int_t^\infty f_0(u)\mathrm{d}u = 1 - \int_0^t f_0(u)\mathrm{d}u = 1 - F_0(t),$  |
|  (1.3) | $\Pr(a < T_0 \leq b) = \int_a^b f_0(u)\mathrm{d}u = F_0(b) - F_0(a) = S_0(a) - S_0(b).$  |

Note that because $T_0$ is a continuous random variable, $\operatorname{Pr}(T_0 = c) = 0$ for any constant $c$. Now, let us consider the following example.

Example 1.1. You are given that $S_0(t) = 1 - t / 100$ for $0 \leq t \leq 100$.

(a) Verify that $S_0(t)$ is a valid survival function.
(b) Find expressions for $F_0(t)$ and $f_0(t)$.
(c) Calculate the probability that $T_0$ is greater than 30 and smaller than 60.

Solution:

(a) First, we have $S_0(0) = 1 - 0/100 = 1$.

Second, we have $S_0(100) = 1 - 100/100 = 0$.

Third, the first derivative of $S_0(t)$ is $-1/100$, indicating that $S_0(t)$ is non-increasing.

Hence, $S_0(t)$ is a valid survival function.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 16 -->

1.2 Future Lifetime Random Variable

(b) We have $F_{0}(t) = 1 - S_{0}(t) = t / 100$, for $0 \leq t \leq 100$.

Also, we have $f_{0}(t) = \frac{\mathrm{d}}{\mathrm{d}t} F_{0}(t) = 1 / 100$, for $0 \leq t \leq 100$.

(c) $\operatorname*{Pr}(30 < T_0 < 60) = S_0(30) - S_0(60) = (1 - 30 / 100) - (1 - 60 / 100) = 0.3.$

□

# 1.2 Future Lifetime Random Variable

Consider an individual who is age $x$ now. Throughout this text, we use $(x)$ to represent such an individual. Instead of the entire lifetime of $(x)$, we are often more interested in the future lifetime of $(x)$. We use $T_{x}$ to denote the future lifetime random variable for $(x)$. The definition of $T_{x}$ can be easily seen from the diagram below.

![img-1.jpeg](_assets/Chapter 1 Survival Distributions/p16-i0-img-1.jpeg)

[Note: For brevity, we may only display the portion starting from age $x$ (i.e., time 0) in future illustrations.]

If there is no limiting age, $T_{x}$ can take any value within $[0,\infty)$. If a limiting age is assumed, then $T_{x}$ can only take a value within $[0,\omega - x]$. We have to subtract $x$ because the individual has attained age $x$ at time 0 already.

We let $S_{x}(t)$ be the survival function for the future lifetime random variable. The subscript "x" here indicates that the survival function is defined for a life who is age $x$ now. It is important to understand that when modeling the future lifetime of $(x)$, we always know that the individual is alive at age $x$. Thus, we may evaluate $S_{x}(t)$ as a conditional probability:

$$
\begin{array}{l}
S_{x}(t) = \Pr (T_{x} > t) = \Pr (T_{0} > x + t \mid T_{0} > x) \\
= \frac {\Pr (\{T_{0} > x + t \} \cap \{T_{0} > x \})}{\Pr (T_{0} > x)} = \frac {\Pr (T_{0} > x + t)}{\Pr (T_{0} > x)} = \frac {S_{0} (x + t)}{S_{0} (x)}.
\end{array}
$$

The third step above follows from the equation $\operatorname*{Pr}(A\mid B) = \operatorname*{Pr}(A\cap B) / \operatorname*{Pr}(B)$, which you learnt in Exam P.

$$
\text{Survival Function for the Future Lifetime Random Variable} \tag{1.4}
$$

$$
S_{x}(t) = \frac{S_{0}(x + t)}{S_{0}(x)}
$$

© ACTEX Learning

FAM-I. Study Manual 2022



<!-- page 17 -->

4
Chapter 1 Survival Distributions

With $S_{x}(t)$, we can obtain $F_{x}(t)$ and $f_{x}(t)$ by using

$$
F_{x}(t) = 1 - S_{x}(t) \quad \text{and} \quad f_{x}(t) = \frac{\mathrm{d}}{\mathrm{d}t} F_{x}(t),
$$

respectively.

### Example 1.2.

You are given that $S_0(t) = 1 - \frac{t}{100}$ for $0 \leq t \leq 100$.

(a) Find expressions for $S_{10}(t)$, $F_{10}(t)$ and $f_{10}(t)$.

(b) Calculate the probability that an individual age 10 now can survive to age 25.

(c) Calculate the probability that an individual age 10 now will die within 15 years.

### Solution:

(a) In this part, we are asked to calculate functions for an individual age 10 now (i.e., $x = 10$).

Here, $\omega = 100$ and therefore these functions are defined for $0 \leq t \leq 90$ only.

First, we have $S_{10}(t) = \frac{S_0(10 + t)}{S_0(10)} = \frac{1 - (10 + t)/100}{1 - 10/100} = 1 - \frac{t}{90}$, for $0 \leq t \leq 90$.

Second, we have $F_{10}(t) = 1 - S_{10}(t) = t / 90$, for $0 \leq t \leq 90$.

Finally, we have $f_{10}(t) = \frac{\mathrm{d}}{\mathrm{d}t} F_{10}(t) = \frac{1}{90}$.

(b) The probability that an individual age 10 now can survive to age 25 is given by

$$
\Pr(T_{10} > 15) = S_{10}(15) = 1 - \frac{15}{90} = \frac{5}{6}.
$$

(c) The probability that an individual age 10 now will die within 15 years is given by

$$
\Pr(T_{10} \leq 15) = F_{10}(15) = 1 - S_{10}(15) = \frac{1}{6}.
$$

☐

## 1.3 Actuarial Notation

For convenience, we have designated actuarial notation for various types of death and survival probabilities.

### Notation 1: $t p_x$

We use $t p_x$ to denote the probability that a life age $x$ now survives to $t$ years from now. By definition, we have

$$
t p_x = \Pr(T_x > t) = S_x(t).
$$

When $t = 1$, we can omit the subscript on the left-hand-side; that is, we write $1 p_x$ as $p_x$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 18 -->

1.3 Actuarial Notation
5

## Notation 2: $tq_x$

We use $tq_x$ to denote the probability that a life age $x$ now dies before attaining age $x + t$. By definition, we have

$$
tq_x = \Pr(T_x \leq t) = F_x(t).
$$

When $t = 1$, we can omit the subscript on the left-hand-side; that is, we write $1q_x$ as $q_x$.

## Notation 3: $t|uq_x$

We use $t|uq_x$ to denote the probability that a life age $x$ now dies between ages $x + t$ and $x + t + u$. By definition, we have

$$
t|uq_x = \Pr(t < T_x \leq t + u) = F_x(t + u) - F_x(t) = S_x(t) - S_x(t + u).
$$

When $u = 1$, we can omit the subscript $u$; that is, we write $t|1q_x$ as $t|q_x$.

Note that when we describe survival distributions, “$p$” always means a survival probability, while “$q$” always means a death probability. The “$|$” between $t$ and $u$ means that the death probability is deferred by $t$ years. We read “$t \mid u$” as “$t$ deferred $u$”. It is important to remember the meanings of these three actuarial symbols. Let us study the following example.

### Example 1.3.

Express the probabilities associated with the following events in actuarial notation.

(a) A new born infant dies no later than age 45.
(b) A person age 20 now survives to age 38.
(c) A person age 57 now survives to age 60 but dies before attaining age 65.

Assuming that $S_0(t) = e^{-0.0125t}$ for $t \geq 0$, evaluate the probabilities.

### Solution:

(a) The probability that a new born infant dies no later than age 45 can be expressed as $_{45}q_0$. [Here we have “$q$” for a death probability, $x = 0$ and $t = 45$.]

Further, $_{45}q_0 = F_0(45) = 1 - S_0(45) = 0.4302$.

(b) The probability that a person age 20 now survives to age 38 can be expressed as $_{18}p_{20}$. [Here we have “$p$” for a survival probability, $x = 20$ and $t = 38 - 20 = 18$.]

Further, we have $_{18}p_{20} = S_{20}(18) = \frac{S_0(38)}{S_0(20)} = 0.7985$.

(c) The probability that a person age 57 now survives to age 60 but dies before attaining age 65 can be expressed as $_{3|5}q_{57}$. [Here, we have “$q$” for a (deferred) death probability, $x = 57$, $t = 60 - 57 = 3$, and $u = 65 - 60 = 5$.]

Further, we have $_{3|5}q_{57} = S_{57}(3) - S_{57}(8) = \frac{S_0(60)}{S_0(57)} - \frac{S_0(65)}{S_0(57)} = 0.058357$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 19 -->

6 Chapter 1 Survival Distributions

Other than their meanings, you also need to know how these symbols are related to one another. Here are four equations that you will find very useful.

- **Equation 1:** $t p_x + t q_x = 1$

This equation arises from the fact that there are only two possible outcomes: dying within $t$ years or surviving to $t$ years from now.

- **Equation 2:** $t + u p_x = t p_x \times u p_{x + t}$

The meaning of this equation can be seen from the following diagram.

![img-2.jpeg](_assets/Chapter 1 Survival Distributions/p19-i0-img-2.jpeg)

Mathematically, we can prove this equation as follows:

$$
t + u p_x = S_x(t + u) = \frac{S_0(x + t + u)}{S_0(x)} = \frac{S_0(x + t)}{S_0(x)} \frac{S_0(x + t + u)}{S_0(x + t)} = S_x(t) S_{x + t}(u) = t p_x \times u p_{x + t}.
$$

- **Equation 3:** $t|u q_x = t + u q_x - t q_x = t p_x - t + u p_x$

This equation arises naturally from the definition of $t|u q_x$.

We have $t|u q_x = \operatorname{Pr}(t < T_x \leq t + u) = F_x(t + u) - F_x(t) = t + u q_x - t q_x$.

Also, $t|u q_x = \operatorname{Pr}(t < T_x \leq t + u) = S_x(t) - S_x(t + u) = t p_x - t + u p_x$.

- **Equation 4:** $t|u q_x = t p_x \times u q_{x + t}$

The reasoning behind this equation can be understood from the following diagram:

![img-3.jpeg](_assets/Chapter 1 Survival Distributions/p19-i1-img-3.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 20 -->

1.3 Actuarial Notation                                                                 7

Mathematically, we can prove this equation as follows:

$$
\begin{aligned}
t|u q_x &amp;= t p_x - t + u p_x &amp; \quad \text{(from Equation 3)} \\
&amp;= t p_x - t p_x \times u p_{x + t} &amp; \quad \text{(from Equation 2)} \\
&amp;= t p_x (1 - u p_{x + t}) \\
&amp;= t p_x \times u q_{x + t} &amp; \quad \text{(from Equation 1)}
\end{aligned}
$$

Here is a summary of the equations that we just introduced.

|  Relations between $t p_x, p q_x$ and $t|u q_x$  |   |
| --- | --- | --- |
|  (1.5) | $t p_x + t q_x = 1$,  |
|  (1.6) | $t + u p_x = t p_x \times u p_{x + t}$,  |
|  (1.7) | $t|u q_x = t + u q_x - t q_x = t p_x - t + u p_x = t p_x \times u q_{x + t}$.  |

Let us go through the following example to see how these equations are applied.

|  Example 1.4.  |
| --- |
|  You are given:  |
|  (i) $p_x = 0.99$  |
|  (ii) $p_{x+1} = 0.985$  |
|  (iii) $3 p_{x+1} = 0.95$  |
|  (iv) $q_{x+3} = 0.02$  |
|  Calculate the following:  |
|  (a) $p_{x+3}$  |
|  (b) $2 p_x$  |
|  (c) $2 p_{x+1}$  |
|  (d) $3 p_x$  |
|  (e) $1|2 q_x$  |

Solution:

(a) $p_{x+3} = 1 - q_{x+3} = 1 - 0.02 = 0.98$

(b) $2 p_x = p_x \times p_{x+1} = 0.99 \times 0.985 = 0.97515$

(c) Consider $3 p_{x+1} = 2 p_{x+1} \times p_{x+3}$

$$
\Rightarrow 0.95 = 2 p_{x+1} \times 0.98 \quad \Rightarrow 2 p_{x+1} = 0.9694
$$

(d) $3 p_x = p_x \times 2 p_{x+1} = 0.99 \times 0.9694 = 0.9597$

(e) $1|2 q_x = p_x \times 2 q_{x+1} = p_x (1 - 2 p_{x+1}) = 0.99 (1 - 0.9694) = 0.0303$

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 21 -->

8 Chapter 1 Survival Distributions

## 1.4 Curtate Future Lifetime Random Variable

In practice, actuaries use Excel extensively, so a discrete version of the future lifetime random variable would be easier to work with. We define

$$
K_x = \lfloor T_x \rfloor,
$$

where $\lfloor y \rfloor$ means the integral part of $y$. For example, $\lfloor 1 \rfloor = 1$, $\lfloor 4.3 \rfloor = 4$ and $\lfloor 10.99 \rfloor = 10$. We call $K_x$ the curtate future lifetime random variable.

It is obvious that $K_x$ is a discrete random variable, since it can only take non-negative integral values (i.e., 0, 1, 2, …). The probability mass function for $K_x$ can be derived as follows:

$$
\Pr(K_x = 0) = \Pr(0 \leq T_x < 1) = q_x,
$$

$$
\Pr(K_x = 1) = \Pr(1 \leq T_x < 2) = \text{1} \mid 1 q_x,
$$

$$
\Pr(K_x = 2) = \Pr(2 \leq T_x < 3) = \text{2} \mid 1 q_x, \ldots
$$

Inductively, we have

$$
\text{(1.8)} \quad \Pr(K_x = k) = \text{k} \mid 1 q_x \quad k = 0, 1, 2, \ldots
$$

**Probability Mass Function for $K_x$**

The cumulative distribution function can be derived as follows:

$$
\Pr(K_x \leq k) = \Pr(T_x < k + 1) = \text{k} + 1 q_x, \quad \text{for } k = 0, 1, 2, \ldots.
$$

It is just that simple! Now, let us study the following example; which is taken from a previous SOA Exam.

---

**Example 1.5. [Course 3 Fall 2003 #28]**

For $(x)$:

(i) $K$ is the curtate future lifetime random variable.

(ii) $q_{x+k} = 0.1(k + 1)$, $k = 0, 1, 2, \ldots, 9$

Calculate $\operatorname{Var}(K \wedge 3)$.

(A) 1.1
(B) 1.2
(C) 1.3
(D) 1.4
(E) 1.5

**Solution:** The notation $\wedge$ means “minimum”. So here $K \wedge 3$ means $\min(K, 3)$. For convenience, we let $W = \min(K, 3)$. Our job is to calculate $\operatorname{Var}(W)$. Note that the only possible values that $W$ can take are 0, 1, 2, and 3.

To accomplish our goal, we need the probability function of $W$, which is related to that of $K$. The probability function of $W$ is derived as follows:

$$
\Pr(W = 0) = \Pr(K = 0) = q_x = 0.1
$$

$$
\begin{aligned}
\Pr(W = 1) &amp;= \Pr(K = 1) = \text{1} \mid q_x \\
&amp;= p_x \times q_{x+1} = (1 - q_x) q_{x+1} \\
&amp;= (1 - 0.1) \times 0.2 = 0.18
\end{aligned}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 22 -->

1.5 Force of Mortality
9

$$
\begin{array}{l}
\operatorname{Pr}(W = 2) = \operatorname{Pr}(K = 2) = {}_{2|} q_x \\
= {}_{2}p_x \times q_{x+2} = p_x \times p_{x+1} \times q_{x+2} \\
= (1 - q_x)(1 - q_{x+1})q_{x+2} \\
= 0.9 \times 0.8 \times 0.3 = 0.216
\end{array}
$$

$$
\operatorname{Pr}(W = 3) = \operatorname{Pr}(K \geq 3) = 1 - \operatorname{Pr}(K = 0) - \operatorname{Pr}(K = 1) - \operatorname{Pr}(K = 2) = 0.504.
$$

From the probability function for $W$, we obtain $\operatorname{E}(W)$ and $\operatorname{E}(W^2)$ as follows:

$$
\begin{array}{l}
\operatorname{E}(W) = 0 \times 0.1 + 1 \times 0.18 + 2 \times 0.216 + 3 \times 0.504 = 2.124, \\
\operatorname{E}(W^2) = 0^2 \times 0.1 + 1^2 \times 0.18 + 2^2 \times 0.216 + 3^2 \times 0.504 = 5.58.
\end{array}
$$

This gives $\operatorname{Var}(W) = \operatorname{E}(W^2) - [\operatorname{E}(W)]^2 = 5.58 - 2.124^2 = 1.07$. Hence, the answer is (A).

☐

## 1.5 Force of Mortality

In Exam FM, you learnt a concept called the force of interest, which measures the amount of interest credited in a very small time interval. By using this concept, you valued, for example, annuities that make payouts continuously. In this exam, you will encounter continuous life contingent cash flows. To value such cash flows, you need a function that measures the probability of death over a very small time interval. This function is called the force of mortality.

Consider an individual age $x$ now. The force of mortality for this individual $t$ years from now is denoted by $\mu_{x+t}$ or $\mu_x(t)$. At time $t$, the (approximate) probability that this individual dies within a very small period of time $\Delta t$ is $\mu_{x+t}\Delta t$. The definition of $\mu_{x+t}$ can be seen from the following diagram.

![img-4.jpeg](_assets/Chapter 1 Survival Distributions/p22-i0-img-4.jpeg)

Death between time $t$ and $t + \Delta t$:
Prob. (measured at time 0) $\approx f_x(t)\Delta t$

From the diagram, we can also tell that $f_x(t)\Delta t = S_x(t)\mu_{x+t}\Delta t$. It follows that

$$
f_x(t) = S_x(t)\mu_{x+t} = {}_tp_x\mu_{x+t}.
$$

This is an extremely important relation, which will be used throughout this study manual.

Recall that $f_x(t) = F_x'(t) = -S_x'(t)$. This yields the following equation:

$$
\mu_{x+t} = -\frac{S_x'(t)}{S_x(t)},
$$

which allows us to find the force of mortality when the survival function is known.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 23 -->

10

# Chapter 1 Survival Distributions

Recall that $\frac{\mathrm{d}}{\mathrm{d}x}\ln x = \frac{1}{x}$, and that by chain rule, $\frac{\mathrm{d}}{\mathrm{d}x}\ln g(x) = \frac{g'(x)}{g(x)}$ for a real-valued function $g$. We can rewrite the previous equation as follows:

$$
\begin{array}{l}
\mu_{x+t} = -\frac{S_x'(t)}{S_x(t)} = -\frac{\mathrm{d}[\ln S_x(t)]}{\mathrm{d}t} \\
-\mu_{x+t}\mathrm{d}t = \mathrm{d}[\ln S_x(t)].
\end{array}
$$

Replacing $t$ by $u$,

$$
\begin{array}{l}
-\mu_{x+u}\mathrm{d}u = \mathrm{d}[\ln S_x(u)] \\
-\int_0^t \mu_{x+u}\mathrm{d}u = \int_0^t \mathrm{d}[\ln S_x(u)] \\
-\int_0^t \mu_{x+u}\mathrm{d}u = \ln S_x(t) - \ln S_x(0) \\
S_x(t) = \exp\left(-\int_0^t \mu_{x+u}\mathrm{d}u\right).
\end{array}
$$

This allows us to find the survival function when the force of mortality is known.

|  Relations between $\mu_{x+t}, f_x(t)$ and $S_x(t)$  |   |
| --- | --- |
|  (1.9) | $f_x(t) = S_x(t)\mu_{x+t} = {}_t p_x\mu_{x+t},$  |
|  (1.10) | $\mu_{x+t} = -\frac{S_x'(t)}{S_x(t)},$  |
|  (1.11) | $S_x(t) = \exp\left(-\int_0^t \mu_{x+u}\mathrm{d}u\right).$  |

Not all functions can be used for the force of mortality. We require the force of mortality to satisfy the following two criteria:

(i) $\mu_{x+t} \geq 0$ for all $x \geq 0$ and $t \geq 0$.

(ii) $\int_0^\infty \mu_{x+u}\mathrm{d}u = \infty$.

Criterion (i) follows from the fact that $\mu_{x+t}\Delta t$ is a measure of probability, while Criterion (ii) follows from the fact that $\lim_{t\to\infty} S_x(t) = 0$.

Note that the subscript $x + t$ indicates the age at which death occurs. So you may use $\mu_x$ to denote the force of mortality at age $x$. For example, $\mu_{20}$ refers to the force of mortality at age 20. The two criteria above can then be written alternatively as follows:

(i) $\mu_x \geq 0$ for all $x \geq 0$.

(ii) $\int_0^\infty \mu_x\mathrm{d}x = \infty$.

The following two specifications of the force of mortality are often used in practice.

## Gompertz’s law

$$
\mu_x = B c^x
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 24 -->

1.5 Force of Mortality
11

# Makeham's law

$$
\mu_{x} = A + B c^{c}
$$

In the above, $A$, $B$ and $c$ are constants such that $A \geq -B$, $B > 0$ and $c > 1$.

Let us study a few examples now.

Example 1.6. For a life age $x$ now, you are given that

$$
S_{x}(t) = \frac{(10 - t)^{2}}{100} \text{ for } 0 \leq t < 10.
$$

(a) Find $\mu_{x + t}$.
(b) Find $f_{x}(t)$.

Solution:

(a) $\mu_{x + t} = -\frac{S_x'(t)}{S_x(t)} = -\frac{\frac{2(10 - t)}{100}}{\frac{(10 - t)^2}{100}} = \frac{2}{10 - t}.$
(b) You may work directly from $S_{x}(t)$, but since we have found $\mu_{x + t}$ already, it would be quicker to find $f_{x}(t)$ as follows:

$$
f_{x}(t) = S_{x}(t) \mu_{x + t} = \frac{(10 - t)^{2}}{100} \times \frac{2}{10 - t} = \frac{10 - t}{50}.
$$

Example 1.7. For a life age $x$ now, you are given

$$
\mu_{x + t} = 0.002t, \quad t \geq 0.
$$

(a) Show that $\mu_{x + t}$ a valid function for the force of mortality of $(x)$.
(b) Find $S_{x}(t)$.
(c) Find $f_{x}(t)$.

Solution:

(a) First, it is obvious that $\mu_{x + t} \geq 0$ for all $x$ and $t$.

$$
\text{Second, } \int_{0}^{\infty} \mu_{x + u} \, du = \int_{0}^{\infty} 0.002u \, du = 0.001u^{2} \Bigg|_{0}^{\infty} = \infty.
$$

Hence, it is a valid function for the force of mortality of $(x)$.

(b) $S_{x}(t) = \exp \left(-\int_{0}^{t}\mu_{x + u}du\right) = \exp \left(-\int_{0}^{t}0.002udu\right) = \exp \left(-0.001t^{2}\right).$
(c) $f_{x}(t) = S_{x}(t)\mu_{x + t} = 0.002t\exp \left(-0.001t^{2}\right).$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 25 -->

12
Chapter 1 Survival Distributions

## Example 1.8. ☑ [Course 3 Fall 2002 #35]

You are given:

(i) $R = 1 - \exp \left(-\int_0^1 \mu_{x + t} \, \mathrm{d}t\right)$

(ii) $S = 1 - \exp \left(-\int_0^1 (\mu_{x + t} + k) \, \mathrm{d}t\right)$

(iii) $k$ is a constant such that $S = 0.75R$.

Determine an expression for $k$.

(A) $\ln \left(\frac{(1 - q_x)}{(1 - 0.75q_x)}\right)$

(B) $\ln \left(\frac{(1 - 0.75q_x)}{(1 - p_x)}\right)$

(C) $\ln \left(\frac{(1 - 0.75p_x)}{(1 - p_x)}\right)$

(D) $\ln \left(\frac{(1 - p_x)}{(1 - 0.75q_x)}\right)$

(E) $\ln \left(\frac{(1 - 0.75q_x)}{(1 - q_x)}\right)$

**Solution:** First, $R = 1 - S_x(1) = 1 - p_x = q_x$.

Second,

$$
S = 1 - \exp \left(- \int_0^1 (\mu_{x + t} + k) \, \mathrm{d}t\right) = 1 - e^{-k} \exp \left(- \int_0^1 \mu_{x + t} \, \mathrm{d}t\right) = 1 - e^{-k} S_x(1) = 1 - e^{-k} p_x.
$$

Since $S = 0.75R$, we have

$$
1 - e^{-k} p_x = 0.75q_x
$$

$$
e^k = \frac{p_x}{1 - 0.75q_x}.
$$

Hence, $k = \ln \left(\frac{p_x}{1 - 0.75q_x}\right) = \ln \left(\frac{1 - q_x}{1 - 0.75q_x}\right)$ and the answer is (A).

☐

## Example 1.9. ☑

(a) Show that when $\mu_x = Bc^x$, we have

$$
_1 p_x = g^{c^x (c^t - 1)},
$$

where $g$ is a constant that you should identify.

(b) For a mortality table constructed using the above force of mortality, you are given that $_{10}p_{50} = 0.861716$ and $_{20}p_{50} = 0.718743$. Calculate the values of $B$ and $c$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 26 -->

1.5 Force of Mortality
13

# Solution:

(a) To prove the equation, we should make use of the relationship between the force of mortality and $_{t}p_{x}$.

$$
_{t}p_{x} = \exp \left(- \int_{0}^{t} \mu_{x + s} \, \mathrm{d}s\right) = \exp \left(- \int_{0}^{t} B c^{x + s} \, \mathrm{d}s\right) = \exp \left(\frac{-B}{\ln c} c^{x} (c^{t} - 1)\right).
$$

This gives $g = \exp(-B / \ln c)$.

(b) From (a), we have $0.861786 = g^{c^{50}(c^{10} - 1)}$ and $0.718743 = g^{c^{50}(c^{20} - 1)}$. This gives

$$
\frac{c^{20} - 1}{c^{10} - 1} = \frac{\ln(0.718743)}{\ln(0.861716)}.
$$

Noting that $\frac{c^{20} - 1}{c^{10} - 1} = c^{10} + 1$, we have $c^{10} = 1.218991$, and hence $c = 1.02000$. Substituting back, we obtain $g = 0.776856$ and $B = 0.00500$.

☐

Now, let us study a question that integrates different concepts in this chapter.

# Example 1.10.

The function

$$
\frac{18000 - 110x - x^{2}}{18000}
$$

has been proposed for the survival function for a mortality model.

(a) State the implied limiting age $\omega$.

(b) Verify that the function satisfies the conditions for the survival function $S_{0}(x)$.

(c) Calculate $_{20}p_{0}$.

(d) Calculate the survival function for a life age 20.

(e) Calculate the probability that a life aged 20 will die between ages 30 and 40.

(f) Calculate the force of mortality at age 50.

# Solution:

(a) Since

$$
S_{0}(\omega) = \frac{18000 - 110\omega - \omega^{2}}{18000} = 0,
$$

We have $\omega^{2} + 110\omega - 18000 = 0 \Rightarrow (\omega - 90)(\omega + 200) = 0 \Rightarrow \omega = 90$ or $\omega = -200$ (rejected). Hence, the implied limiting age is 90.

(b) We need to check the following three conditions:

(i) $S_{0}(0) = \frac{18000 - 110 \times 0 - 0^{2}}{18000} = 1$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 27 -->

14
Chapter 1 Survival Distributions

(ii) $S_0(\omega) = \frac{18000 - 110\omega - \omega^2}{18000} = 0$
(iii) $\frac{\mathrm{d}}{\mathrm{d}x} S_0(x) = -\frac{2x + 110}{18000} < 0$

Therefore, the function satisfies the conditions for the survival function $S_0(x)$.

(c) $20p_0 = S_0(20) = \frac{18000 - 110 \times 20 - 20^2}{18000} = 0.85556$
(d) $S_{20}(x) = \frac{S_0(20 + x)}{S_0(20)} = \frac{\frac{(90 - 20 - x)(20 + x + 200)}{18000}}{\frac{(90 - 20)(20 + 200)}{18000}} = \frac{(70 - x)(x + 220)}{15400} = \frac{15400 - 150x - x^2}{15400}.$

(e) The required probability is

$$
\begin{array}{l}
10 \mid 10q_{20} = 10p_{20} - 20p_{20} \\
= \frac{(70 - 10)(10 + 220)}{15400} - \frac{(70 - 20)(20 + 220)}{15400} = 0.89610 - 0.77922 = 0.11688
\end{array}
$$

(f) First, we find an expression for $\mu_x$.

$$
\mu_x = -\frac{S_0'(x)}{S_0(x)} = -\frac{\frac{-110 - 2x}{18000}}{\frac{(90 - x)(x + 200)}{18000}} = \frac{2x + 110}{(90 - x)(x + 200)}.
$$

Hence, $\mu_{50} = \frac{2 \times 50 + 110}{(90 - 50)(50 + 200)} = 0.021$.

☐

**Example 1.11.** Prove the following equations:

(a) $\frac{\mathrm{d}}{\mathrm{d}t} t p_x = -t p_x \mu_{x + t}$
(b) $t q_x = \int_0^t s p_x \mu_{x + s} \, \mathrm{d}s$
(c) $\int_0^{\omega - x} t p_x \mu_{x + t} \, \mathrm{d}t = 1$

**Solution:**

(a) $\mathrm{LHS} = \frac{\mathrm{d}}{\mathrm{d}t} (1 - t q_x) = -\frac{\mathrm{d}}{\mathrm{d}t} F_x(t) = -f_x(t) = \mathrm{RHS}$
(b) $\mathrm{LHS} = F_x(t) = \int_0^t f_x(s) \, \mathrm{d}s = \int_0^t s p_x \mu_{x + s} \, \mathrm{d}s = \mathrm{RHS}$
(c) From (b), $\mathrm{LHS} = \omega - x q_x = 1 = \mathrm{RHS}$

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 28 -->

1.6 Exercise 1
15

# 1.6 Exercise 1

1. ☐ You are given:

$$
S_0(t) = \frac{1}{1 + t}, \quad t \geq 0.
$$

(a) Find $F_0(t)$.
(b) Find $f_0(t)$.
(c) Find $S_x(t)$.
(d) Calculate $p_{20}$.
(e) Calculate $10|5q_{30}$.

2. ☐ You are given:

$$
f_0(t) = \frac{(30 - t)^2}{9000}, \quad \text{for } 0 \leq t < 30
$$

Find an expression for $t p_5$.

3. ☐ You are given:

$$
f_0(t) = \frac{20 - t}{200}, \quad 0 \leq t < 20.
$$

Find $\mu_{10}$.

4. ☐ You are given:

$$
\mu_x = \frac{1}{100 - x}, \quad 0 \leq x < 100.
$$

(a) Find $S_{20}(t)$ for $0 \leq t < 80$.
(b) Compute $40p_{20}$.
(c) Find $f_{20}(t)$ for $0 \leq t < 80$.

5. ☐ You are given:

$$
\mu_x = \frac{2}{100 - x}, \quad 0 \leq x < 100.
$$

Find the probability that the age at death is in between 20 and 50.

6. ☐ You are given:

(i) $S_0(t) = \left(1 - \frac{t}{\omega}\right)^\alpha$  $0 \leq t < \omega$,  $\alpha > 0$.
(ii) $\mu_{40} = 2\mu_{20}$.

Find $\omega$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 29 -->

16
Chapter 1 Survival Distributions

7. ☑ Express the probabilities associated with the following events in actuarial notation.

(a) A newborn infant dies no later than age 35.
(b) A person age 10 now survives to age 25.
(c) A person age 40 now survives to age 50 but dies before attaining age 55.

Assuming that $S_0(t) = e^{-0.005t}$ for $t \geq 0$, evaluate the probabilities.

8. ☑ You are given:

$$
S_0(t) = \left(1 - \frac{t}{100}\right)^2, \quad 0 \leq t < 100.
$$

Find the probability that a person aged 20 will die between the ages of 50 and 60.

9. ☑ You are given:

(i) $_{2p_x} = 0.98$
(ii) $p_{x+2} = 0.985$
(iii) $_{5q_x} = 0.0775$

Calculate the following:

(a) $_{3p_x}$
(b) $_{2p_{x+3}}$
(c) $_{2|3q_x}$

10. ☑ You are given:

$$
q_{x+k} = 0.1(k + 1), \quad k = 0, 1, 2, \dots, 9.
$$

Calculate the following:

(a) $\operatorname{Pr}(K_x = 1)$
(b) $\operatorname{Pr}(K_x \leq 2)$

11. ☑ You are given $\mu_x = \mu$ for all $x \geq 0$.

(a) Find an expression for $\operatorname{Pr}(K_x = k)$, for $k = 0, 1, 2, \ldots$, in terms of $\mu$ and $k$.
(b) Find an expression for $\operatorname{Pr}(K_x \leq k)$, for $k = 0, 1, 2, \ldots$, in terms of $\mu$ and $k$.

Suppose that $\mu = 0.01$.

(c) Find $\operatorname{Pr}(K_x = 10)$.
(d) Find $\operatorname{Pr}(K_x \leq 10)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 30 -->

1.6 Exercise 1
17

12. ☐ Which of the following is equivalent to $\int_0^t u p_x \mu_{x + u} \, \mathrm{d}u$?

(A) $_{t}p_{x}$

(B) $_{t}q_{x}$

(C) $f_{x}(t)$

(D) $-f_{x}(t)$

(E) $f_{x}(t)\mu_{x + t}$

13. ☐ Which of the following is equivalent to $\frac{\mathrm{d}}{\mathrm{d}t} \, {}_t p_x$?

(A) $-_{t}p_{x}\mu_{x + t}$

(B) $\mu_{x + t}$

(C) $f_{x}(t)$

(D) $-\mu_{x + t}$

(E) $f_{x}(t)\mu_{x + t}$

14. ☐ (2000 Nov #36) Given:

(i) $\mu_{x} = F + e^{2x}, x \geq 0$

(ii) $_{0.4}p_{0} = 0.50$

Calculate $F$.

(A) $-0.20$

(B) $-0.09$

(C) $0.00$

(D) $0.09$

(E) $0.20$

15. ☐ (CAS 2004 Fall #7) Which of the following formulas could serve as a force of mortality?

(I) $\mu_{x} = Bc^{x}, B > 0, C > 1.$

(II) $\mu_{x} = a(b + x)^{-1}, a > 0, b > 0.$

(III) $\mu_{x} = (1 + x)^{-3}, x \geq 0.$

(A) (I) only

(B) (II) only

(C) (III) only

(D) (I) and (II) only

(E) (I) and (III) only

16. ☐ (2002 Nov #1) You are given the survival function $S_0(t)$, where

(i) $S_0(t) = 1, \quad 0 \leq t \leq 1$

(ii) $S_0(t) = 1 - \frac{e^t}{100}, \quad 1 \leq t \leq 4.5$

(iii) $S_0(t) = 0, \quad 4.5 \leq t$

Calculate $\mu_4$.

(A) $0.45$

(B) $0.55$

(C) $0.80$

(D) $1.00$

(E) $1.20$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 31 -->

18
Chapter 1 Survival Distributions

17. ☑ (CAS 2004 Fall #8) Given $S_0(t) = \left(1 - \frac{t}{100}\right)^{1/2}$, for $0 \leq t \leq 100$, calculate the probability that a life age 36 will die between ages 51 and 64.

(A) Less than 0.15
(B) At least 0.15, but less than 0.20
(C) At least 0.20, but less than 0.25
(D) At least 0.25, but less than 0.30
(E) At least 0.30

18. ☑ (2007 May #1) You are given:

(i) $_{3}p_{70} = 0.95$
(ii) $_{2}p_{71} = 0.96$
(iii) $\int_{71}^{75} \mu_x \, \mathrm{d}x = 0.107$

Calculate $_{5}p_{70}$.

(A) 0.85
(B) 0.86
(C) 0.87
(D) 0.88
(E) 0.89

19. ☑ (2005 May #33) You are given:

$$
\mu_x = \begin{cases}
0.05 &amp; 50 \leq x < 60 \\
0.04 &amp; 60 \leq x < 70
\end{cases}
$$

Calculate $_{4|14}q_{50}$.

(A) 0.38
(B) 0.39
(C) 0.41
(D) 0.43
(E) 0.44

20. ☑ (2004 Nov #4) For a population which contains equal numbers of males and females at birth:

(i) For males, $\mu_x^m = 0.10, x \geq 0$
(ii) For females, $\mu_x^f = 0.08, x \geq 0$

Calculate $q_{60}$ for this population.

(A) 0.076
(B) 0.081
(C) 0.086
(D) 0.091
(E) 0.096

21. ☑ (2001 May #28) For a population of individuals, you are given:

(i) Each individual has a constant force of mortality.
(ii) The forces of mortality are uniformly distributed over the interval $(0, 2)$.

Calculate the probability that an individual drawn at random from this population dies within one year.

(A) 0.37
(B) 0.43
(C) 0.50
(D) 0.57
(E) 0.63

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 32 -->

1.6 Exercise 1
19

22. *The mortality of a certain population follows the De Moivre's Law; that is*

$$
\mu_{x} = \frac{1}{\omega - x}, \quad x < \omega.
$$

(a) Show that the survival function for the age-at-death random variable $T_0$ is*

$$
S_{0}(x) = 1 - \frac{x}{\omega}, \quad 0 \leq x < \omega.
$$

(b) Verify that the function in (a) is a valid survival function.

(c) Show that

$$
t p_{x} = 1 - \frac{1}{\omega - x}, \quad 0 \leq t < \omega - x, \quad x < \omega.
$$

23. *The probability density function for the future lifetime of a life age 0 is given by*

$$
f_{0}(x) = \frac{\alpha \lambda^{\alpha}}{(\lambda + x)^{\alpha + 1}}, \quad \alpha, \lambda > 0.
$$

(a) Show that the survival function for a life age 0, $S_0(x)$, is $S_0(x) = \left(\frac{\lambda}{\lambda + x}\right)^{\alpha}$.

(b) Derive an expression for $\mu_{x}$.

(c) Derive an expression for $S_{x}(t)$.

(d) Using (b) and (c), or otherwise, find an expression for $f_{x}(t)$.

24. *For each of the following equations, determine if it is correct or not. If it is correct, prove it.*

(a) $t \mid u q_{x} = t p_{x} + u q_{x + t}$

(b) $t + u q_{x} = t q_{x} \times u q_{x + t}$

(c) $\frac{\mathrm{d}}{\mathrm{d}x} t p_{x} = t p_{x} (\mu_{x} - \mu_{x + t})$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 33 -->

20
Chapter 1 Survival Distributions

# 1.7 Solutions to Exercise 1

1. (a) $F_0(t) = 1 - \frac{1}{1 + t} = \frac{t}{1 + t}$

(b) $f_0(t) = \frac{\mathrm{d}}{\mathrm{d}t} F_0(t) = \frac{1 + t - t}{(1 + t)^2} = \frac{1}{(1 + t)^2}$

(c) $S_x(t) = \frac{S_0(x + t)}{S_0(x)} = \frac{\frac{1}{1 + x + t}}{\frac{1}{1 + x}} = \frac{1 + x}{1 + x + t}$

(d) $p_{20} = S_{20}(1) = 21/22$

(e) ${}_{10|5}q_{30} = {}_{10}p_{30} - {}_{15}p_{30}$

$$
\begin{aligned}
&amp;= S_{30}(10) - S_{30}(15) \\
&amp;= \frac{1 + 30}{1 + 30 + 10} - \frac{1 + 30}{1 + 30 + 15} \\
&amp;= \frac{31}{41} - \frac{31}{46} = 0.0822
\end{aligned}
$$

2. $S_0(t) = \int_t^{30} f_0(u) \, \mathrm{d}u = \frac{\int_t^{30} (30 - u)^2 \, \mathrm{d}u}{9000} = -\frac{\left[(30 - u)^3\right]_t^{30}}{27000} = \frac{(30 - t)^3}{27000}.$

It follows that ${}_tp_5 = S_5(t) = \frac{S_0(5 + t)}{S_0(5)} = \frac{(30 - 5 - t)^3}{(30 - 5)^3} = \left(1 - \frac{t}{25}\right)^3.$

3. $S_0(t) = \int_t^{20} f_0(u) \, \mathrm{d}u = \frac{\int_t^{20} (20 - u) \, \mathrm{d}u}{200} = -\frac{\left[(20 - u)^2\right]_t^{20}}{400} = \frac{(20 - t)^2}{400}$

$$
\mu_t = \frac{f_0(t)}{S_0(t)} = \frac{\frac{20 - t}{200}}{\frac{(20 - t)^2}{400}} = \frac{2}{20 - t}
$$

Hence, $\mu_{10} = 2/(20 - 10) = 0.2.$

4. (a) First, note that $\mu_{20 + t} = \frac{1}{100 - 20 - t} = \frac{1}{80 - t}$. We have

$$
\begin{aligned}
S_{20}(t) &amp;= \exp \left(- \int_0^t \mu_{20 + u} \, \mathrm{d}u\right) = \exp \left(- \int_0^t \frac{1}{80 - u} \, \mathrm{d}u\right) \\
&amp;= \exp \left(\left\lfloor \ln (80 - u) \right\rfloor_0^t\right) = \exp \left(\ln \frac{80 - t}{80}\right) = 1 - \frac{t}{80}.
\end{aligned}
$$

(b) ${}_{40}p_{20} = S_{20}(40) = 1 - 40/80 = 1/2$

(c) $f_{20}(t) = S_{20}(t) \mu_{20 + t} = \left(1 - \frac{t}{80}\right) \left(\frac{1}{80 - t}\right) = \frac{1}{80}$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 34 -->

1.7 Solutions to Exercise 1
21

5. Our goal is to find $\operatorname{Pr}(20 < T_0 < 50) = S_0(20) - S_0(50)$.

Given the force of mortality, we can find the survival function as follows:

$$
\begin{array}{l}
S_0(t) = \exp \left(- \int_0^t \mu_u \, du\right) = \exp \left(- \int_0^t \frac{2}{100 - u} \, du\right) \\
= \exp \left(2 \left[ \ln (100 - u) \right]_0^t \right) = \exp \left(2 \ln \frac{100 - t}{100}\right) = \left(1 - \frac{t}{100}\right)^2
\end{array}
$$

So, the required probability is $(1 - 20/100)^2 - (1 - 50/100)^2 = 0.8^2 - 0.5^2 = 0.39$.

6. $\mu_x = -\frac{S_0'(x)}{S_0(x)} = -\frac{-\alpha\left(-\frac{1}{\omega}\right)\left(1 - \frac{x}{\omega}\right)^{\alpha - 1}}{\left(1 - \frac{x}{\omega}\right)^\alpha} = \frac{\alpha}{\omega - x}$

We are given that $\mu_{40} = 2\mu_{20}$. This implies $\frac{\alpha}{\omega - 40} = \frac{2\alpha}{\omega - 20}$, which gives $\omega = 60$.

7. (a) The probability that a newborn infant dies no later than age 35 can be expressed as $_{35}q_0$. [Here we have “$q$” for a death probability, $x = 0$ and $t = 35$.]

Further, $_{35}q_0 = F_0(35) = 1 - S_0(35) = 0.1605$.

(b) The probability that a person age 10 now survives to age 25 can be expressed as $_{15}p_{10}$. [Here we have “$p$” for a survival probability, $x = 10$ and $t = 25 - 10 = 15$.]

Further, we have $_{15}p_{10} = S_{10}(15) = \frac{S_{10}(25)}{S_{10}(15)} = 0.9277$.

(c) The probability that a person age 40 now survives to age 50 but dies before attaining age 55 can be expressed as $_{10|5}q_{40}$. [Here, we have “$q$” for a (deferred) death probability, $x = 40$, $t = 50 - 40 = 10$, and $u = 55 - 50 = 5$.]

Further, we have $_{10|5}q_{40} = S_{40}(10) - S_{40}(15) = \frac{S_0(50)}{S_0(40)} -\frac{S_0(55)}{S_0(40)} = 0.0235$.

8. The probability that a person aged 20 will die between the ages of 50 and 60 is given by

$$
_{30|10}q_{20} = _{30}p_{20} - _{40}p_{20} = S_{20}(30) - S_{20}(40).
$$

$$
S_{20}(t) = \frac{S_0(20 + t)}{S_0(20)} = \frac{\left(1 - \frac{20 + t}{100}\right)^2}{\left(1 - \frac{20}{100}\right)^2} = \left(1 - \frac{t}{80}\right)^2.
$$

So, $S_{20}(30) = \left(1 - \frac{30}{80}\right)^2 = \frac{25}{64}$, $S_{20}(40) = \left(1 - \frac{40}{80}\right)^2 = \frac{16}{64}$.

As a result, $_{30|10}q_{20} = 9/64$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 35 -->

22

Chapter 1 Survival Distributions

9. (a) $_{3}p_{x} = _{2}p_{x}\times p_{x + 2} = 0.98\times 0.985 = 0.9653$

(b)
$$
\begin{aligned}
&amp; _{3}p_{x} \times _{2}p_{x + 3} = _{5}p_{x} = 1 - _{5}q_{x} \\
\Rightarrow _{2}p_{x + 3} = \frac{1 - _{5}q_{x}}{_{3}p_{x}} = \frac{1 - 0.0775}{0.9653} = 0.95566
\end{aligned}
$$

(c)
$$
_{2|3}q_{x} = _{2}p_{x} - _{5}p_{x} = 0.98 - (1 - 0.0775) = 0.0575
$$

10. (a) $\operatorname{Pr}(K_x = 1) = _{1|}q_x = p_x \times q_{x + 1} = (1 - q_x)q_{x + 1} = (1 - 0.1) \times 0.2 = 0.18$

(b) $\operatorname{Pr}(K_x = 0) = q_x = 0.1$

$$
\begin{aligned}
\operatorname{Pr}(K_{x} = 2) &amp;= _{2|}q_{x} = _{2}p_{x} \times q_{x + 2} = p_{x} \times p_{x + 1} \times q_{x + 2} = (1 - q_{x})(1 - q_{x + 1})q_{x + 2} \\
&amp;= 0.9 \times 0.8 \times 0.3 = 0.216.
\end{aligned}
$$

Hence, $\operatorname{Pr}(K_x \leq 2) = 0.1 + 0.18 + 0.216 = 0.496$.

11. (a) Given that $\mu_{x} = \mu$ for all $x\geq 0$, we have $_{t}p_{x} = e^{-\mu t}, p_{x} = e^{-\mu}$ and $q_{x} = 1 - e^{-\mu}$.

$$
\operatorname{Pr}(K_{x} = k) = _{k|}q_{x} = _{k}p_{x}q_{x + k} = e^{-k\mu}(1 - e^{-\mu}).
$$

(b) $\operatorname{Pr}(K_x \leq k) = _{k + 1}q_x = 1 - _{k + 1}p_x = 1 - e^{-(K + 1)\mu}$.

(c) When $\mu = 0.01$, $\operatorname{Pr}(K_x = 10) = e^{-10 \times 0.01}(1 - e^{-0.01}) = 0.0090$.

(d) When $\mu = 0.01$, $\operatorname{Pr}(K_x \leq 10) = 1 - e^{-(10 + 1) \times 0.01} = 0.1042$.

12. First of all, note that $_{u}p_{x}\mu_{x + u}$ in the integral is simply $f_{x}(u)$.

$$
\int_{0}^{t} _{u}p_{x}\mu_{x + u}\mathrm{d}u = \int_{0}^{t} f_{x}(u)\mathrm{d}u = \operatorname{Pr}(T_{x} \leq t) = F_{x}(t) = _{t}q_{x}.
$$

Hence, the answer is (B).

13. Method I: We use $_{t}p_{x} = 1 - _{t}q_{x}$. Differentiating both sides with respect to $t$,

$$
\frac{\mathrm{d}}{\mathrm{d}t} _{t}p_{x} = - \frac{\mathrm{d}}{\mathrm{d}t} _{t}q_{x} = - \frac{\mathrm{d}}{\mathrm{d}t} F_{x}(t) = - f_{x}(t).
$$

Noting that $f_{x}(t) = _{t}p_{x}\mu_{x + t}$, the answer is (A).

Method II: We differentiate $_{t}p_{x}$ with respect to $t$ as follows:

$$
\begin{aligned}
\frac{\mathrm{d}}{\mathrm{d}t} _{t}p_{x} &amp;= \frac{\mathrm{d}}{\mathrm{d}t} S_{x}(t) = \frac{\mathrm{d}}{\mathrm{d}t} \exp\left(-\int_{0}^{t} \mu_{x + u}\mathrm{d}u\right) \\
&amp;= \exp\left(-\int_{0}^{t} \mu_{x + u}\mathrm{d}u\right) \frac{\mathrm{d}}{\mathrm{d}t} \left(-\int_{0}^{t} \mu_{x + u}\mathrm{d}u\right).
\end{aligned}
$$

Recall the fundamental theorem of calculus, which says that $\frac{\mathrm{d}}{\mathrm{d}t}\int_{c}^{t}g(u)\mathrm{d}u = g(t)$. Thus

$$
\frac{\mathrm{d}}{\mathrm{d}t} _{t}p_{x} = \exp\left(-\int_{0}^{t} \mu_{x + u}\mathrm{d}u\right)(-\mu_{x + t}) = - _{t}p_{x}\mu_{x + t}.
$$

Hence, the answer is (A).

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 36 -->

1.7 Solutions to Exercise 1
23

14. First, note that

$$
{ } _ { 0 . 4 } p _ { 0 } = 0 . 5 = \exp \left( - \int _ { 0 } ^ { 0 . 4 } \mu _ { u } \mathrm { d } u \right) = \exp \left( - \int _ { 0 } ^ { 0 . 4 } ( F + e ^ { 2 u } ) \mathrm { d } u \right) .
$$

The exponent in the above is

$$
\begin{array}{l}
- \int_ {0} ^ {0. 4} (F + e ^ {2 u}) \mathrm {d} u = - \left(F u + \frac {1}{2} e ^ {2 u}\right) \Bigg | _ {0} ^ {0. 4} \\
= - 0. 4 F - 1. 1 1 2 7 7 + 0. 5 \\
= - 0. 4 F - 0. 6 1 2 7 7 \\
\end{array}
$$

As a result, $0.5 = e^{-0.4F - 0.61277}$, which gives $F = 0.2$. Hence, the answer is (E).

15. Recall that we require the force of mortality to satisfy the following two criteria: (i) $\mu_{x} \geq 0$ for all $x \geq 0$, (ii) $\int_{0}^{\infty} \mu_{x} \mathrm{d}x = \infty$. All three specifications of $\mu_{x}$ satisfy Criterion (i). We need to check Criterion (ii). We have

$$
\int_ {0} ^ {\infty} B c ^ {x} \mathrm {d} x = \left. \frac {B c ^ {x}}{\ln c} \right| _ {0} ^ {\infty} = \infty ,
$$

$$
\int_ {0} ^ {\infty} \frac {a}{b + x} \mathrm {d} x = a \ln (b + x) \Big | _ {0} ^ {\infty} = \infty ,
$$

and

$$
\int_ {0} ^ {\infty} \frac {1}{(1 + x) ^ {3}} \mathrm {d} x = \frac {- 1}{2 (1 + x) ^ {2}} \Bigg | _ {0} ^ {\infty} = \frac {1}{2}.
$$

Only the first two specifications can satisfy Criterion (ii). Hence, the answer is (D).

[Note: $\mu_{x} = Bc^{x}$ is actually the Gompertz' law. If you knew that you could have identified that $\mu_{x} = Bc^{x}$ can serve as a force of mortality without doing the integration.]

16. Recall that $\mu_{x + t} = -\frac{S_x'(t)}{S_x(t)}$.

Since we need $\mu_4$, we use the definition of $S_0(t)$ for $1 \leq t \leq 4.5$:

$$
S _ {0} (t) = 1 - \frac {e ^ {t}}{100}, \quad - S _ {0} ^ {\prime} (t) = \frac {e ^ {t}}{100}.
$$

As a result, $\mu_4 = \frac{\frac{e^4}{100}}{1 - \frac{e^4}{100}} = \frac{e^4}{100 - e^4} = 1.203$. Hence, the answer is (E).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 37 -->

24
Chapter 1 Survival Distributions

17. The probability that a life age 36 will die between ages 51 and 64 is given by

$$
S_{36}(15) - S_{36}(28).
$$

We have $S_{36}(t) = \frac{S_0(36 + t)}{S_0(36)} = \frac{\left(1 - \frac{36 + t}{100}\right)^{1/2}}{\left(1 - \frac{36}{100}\right)^{1/2}} = \left(\frac{64 - t}{64}\right)^{1/2} = \frac{\sqrt{64 - t}}{8}$.

This gives $S_{36}(15) = \frac{7}{8}$ and $S_{36}(28) = \frac{6}{8}$. As a result, the required probability is

$$
S_{36}(15) - S_{36}(28) = \frac{1}{8} = 0.125.
$$

Hence, the answer is (A).

18. The computation of $_{5}p_{70}$ involves three steps.

First, $p_{70} = \frac{_{3}p_{70}}{_{2}p_{71}} = \frac{0.95}{0.96} = 0.9896$.

Second, $_{4}p_{71} = e^{-\int_{71}^{75}\mu_a\mathrm{d}x} = e^{-0.107} = 0.8985$.

Finally, $_{5}p_{70} = 0.9896 \times 0.8985 = 0.889$. Hence, the answer is (E).

19. $_{4}p_{50} = e^{-0.05 \times 4} = 0.8187$

$$
_{10}p_{50} = e^{-0.05 \times 10} = 0.6065
$$

$$
_{8}p_{60} = e^{-0.04 \times 8} = 0.7261
$$

$$
_{18}p_{50} = _{10}p_{50} \times _{8}p_{60} = 0.6065 \times 0.7261 = 0.4404
$$

Finally, $_{4|14}q_{50} = _{4}p_{50} - _{18}p_{50} = 0.8187 - 0.4404 = 0.3783$. Hence, the answer is (A).

20. For males, we have

$$
S_{0}^{m}(t) = e^{-\int_{0}^{t}\mu_{u}^{m}\mathrm{d}u} = e^{-\int_{0}^{t}0.10\mathrm{d}u} = e^{-0.10t}.
$$

For females, we have

$$
S_{0}^{f}(t) = e^{-\int_{0}^{t}\mu_{u}^{f}\mathrm{d}u} = e^{-\int_{0}^{t}0.08\mathrm{d}u} = e^{-0.08t}.
$$

For the overall population,

$$
S_{0}(60) = \frac{e^{-0.1 \times 60} + e^{-0.08 \times 60}}{2} = 0.005354,
$$

and

$$
S_{0}(61) = \frac{e^{-0.1 \times 61} + e^{-0.08 \times 61}}{2} = 0.00492.
$$

Finally, $q_{60} = 1 - p_{60} = 1 - \frac{S_0(61)}{S_0(60)} = 0.081$. Hence, the answer is (B).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 38 -->

1.7 Solutions to Exercise 1
25

21. Let $M$ be the force of mortality of an individual drawn at random, and $T$ be the future lifetime of the individual. We are given that $M$ is uniformly distributed over $(0, 2)$. So the density function for $M$ is $f_{M}(\mu) = 1/2$ for $0 < \mu < 2$ and 0 otherwise.

This gives

$$
\begin{array}{l}
\Pr (T \leq 1) = \operatorname{E}[\Pr (T \leq 1 \mid M)] \\
= \int_{0}^{\infty} \Pr (T \leq 1 \mid M = \mu) f_{M}(\mu) \, \mathrm{d}\mu \\
= \int_{0}^{2} (1 - e^{-\mu}) \frac{1}{2} \, \mathrm{d}\mu \\
= \frac{1}{2} (2 + e^{-2} - 1) \\
= 0.56767.
\end{array}
$$

Hence, the answer is (D).

22. (a) We have, for $0 \leq x < \omega$,

$$
\begin{array}{l}
S_{0}(x) = \exp \left(- \int_{0}^{x} \mu_{s} \, \mathrm{d}s\right) = \exp \left(- \int_{0}^{x} \frac{1}{\omega - s} \, \mathrm{d}s\right) \\
= \exp \left( \left[ \ln (\omega - s) \right]_{0}^{x} \right) = \exp \left( \ln \left(1 - \frac{x}{\omega}\right) \right) = 1 - \frac{x}{\omega}.
\end{array}
$$

(b) We need to check the following three conditions:

(i) $S_0(0) = 1 - 0 / \omega = 1$
(ii) $S_0(\omega) = 1 - \omega / \omega = 0$
(iii) $S_0'(\omega) = -1 / \omega < 0$ for all $0 \leq x < \omega$, which implies $S_0(x)$ is non-increasing.

Hence, the function in (a) is a valid survival function.

(c) $t p_{x} = \frac{S_{0}(x + t)}{S_{0}(x)} = \frac{1 - \frac{x + t}{\omega}}{1 - \frac{x}{\omega}} = \frac{\omega - x - t}{\omega - x} = 1 - \frac{t}{\omega - x}$, for $0 \leq t < \omega - x$, $x < \omega$.

23. (a) $S_0(x) = 1 - F_0(x) = 1 - \int_{0}^{x} f_0(s) \, \mathrm{d}s = 1 - \int_{0}^{x} \frac{\alpha \lambda^{\alpha}}{(\lambda + s)^{\alpha + 1}} \, \mathrm{d}s = \frac{\lambda^{\alpha}}{(\lambda + x)^{\alpha}}$
(b) $\mu_{x} = \frac{f_{0}(x)}{S_{0}(x)} = \frac{\alpha}{\lambda + x}$
(c) $S_{x}(t) = \frac{S_{0}(x + t)}{S_{0}(x)} = \frac{\left(\frac{\lambda}{\lambda + x + t}\right)^{\alpha}}{\left(\frac{\lambda}{\lambda + x}\right)^{\alpha}} = \left(\frac{\lambda + x}{\lambda + x + t}\right)^{\alpha}$
(d) $f_{x}(t) = S_{x}(t) \mu_{x + t} = \left(\frac{\lambda + x}{\lambda + x + t}\right)^{\alpha} \frac{\alpha}{\lambda + x + t}$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 39 -->

26 Chapter 1 Survival Distributions

24. (a) No, the equation is not correct. The correct equation should be $t|uq_x = {}_tpx \times {}_uqx+t$.

(b) No, the equation is not correct. The correct equation should be $t+up_x = {}_tpx \times {}_upx+t$.

(c) Yes, the equation is correct. The proof is as follows:

$$
\begin{aligned}
\frac{\mathrm{d}}{\mathrm{d}x} {}_t p_x &amp;= \frac{\mathrm{d}}{\mathrm{d}x} \frac{S_0(x + t)}{S_0(x)} \\
&amp;= \frac{S_0(x) S_0'(x + t) - S_0(x + t) S_0'(x)}{[S_0(x)]^2} \\
&amp;= \frac{S_0(x) (-f_0(x + t)) - S_0(x + t) (-f_0(x))}{[S_0(x)]^2} \\
&amp;= \frac{-f_0(x + t)}{S_0(x)} + \frac{S_0(x + t)}{S_0(x)} \frac{f_0(x)}{S_0(x)} \\
&amp;= \frac{-f_0(x + t)}{S_0(x + t)} \frac{S_0(x + t)}{S_0(x)} + \frac{S_0(x + t)}{S_0(x)} \frac{f_0(x)}{S_0(x)} \\
&amp;= -\mu_{x+t} {}_t p_x + {}_t p_x \mu_x \\
&amp;= {}_t p_x (\mu_x - \mu_{x+t})
\end{aligned}
$$

![img-5.jpeg](_assets/Chapter 1 Survival Distributions/p39-i0-img-5.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
FAM-L Study Manual 2022
