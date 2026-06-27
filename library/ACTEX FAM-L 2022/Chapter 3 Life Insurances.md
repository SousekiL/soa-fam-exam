<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 3 Life Insurances -->



<!-- page 94 -->

# Chapter 3

# Life Insurances

## Objectives

1. To understand the specifications of some simple life insurance contracts
2. To calculate actuarial present values and variances of present value random variables
3. To apply recursion formulas for discrete life insurances
4. To relate continuous, discrete and $m$thly life insurances

In Exam FM, you learnt how to value the present value of a payment that is made at a fixed future time. For example, if one guarantees to make a payment of $10,000 in 10 years, then the present value of that payment today at an annual effective interest rate of $i$ is

$$
\frac{10,000}{(1 + i)^{10}}.
$$

By contrast, insurance payments are contingent upon one or more future event. For example, if an insurance policy sold to $(x)$ promises to pay an amount of $10,000 at the moment of the policyholder's death, then the present value of that life-contingent payment today at an effective interest rate of $i$ is

$$
\frac{10,000}{(1 + i)^{Tx}}.
$$

Note that the present value is random, because it depends on a random quantity $T_x$. We call it the **present value random variable** for the insurance policy. In this chapter, we will study in great depth the present value random variables for several important life insurance policies.

## 3.1 Continuous Life Insurances

A few important life insurance policies are covered in this section. First, let us talk about the simplest policy, level benefit whole life insurance.

### Level Benefit Whole Life Insurance

A whole life insurance pays a benefit at the moment of death of the policyholder, whenever it occurs. Throughout this section, we use $b_{T_x}$ to denote the **benefit function**, that is, the amount of benefit as a function of $T_x$.

For now we focus on **level benefit** policies. A level benefit policy pays the same amount of benefit, regardless of the time at which the benefit is paid. Furthermore, to simplify calculations, we assume for now that the benefit is $1. The diagram below illustrates the mechanism of a unit-benefit continuous whole life insurance:

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 95 -->

82

Chapter 3 Life Insurances

![img-0.jpeg](_assets/Chapter 3 Life Insurances/p95-i0-img-0.jpeg)

Now, let us describe this insurance contract mathematically. It is obvious that the benefit function is

$$
b_{T_x} = 1, \text{ for all } T_x \geq 0.
$$

Multiplying the benefit function with the discount factor for a period of $T_x$ years, we obtain the present value random variable

$$
Z = v^{T_x}, \text{ for all } T_x \geq 0.
$$

Throughout this study manual, we use $Z$ to denote the present value random variable for a unit-benefit insurance policy.

We are particularly interested in knowing the expected value and the variance of $Z$. To calculate the expected value, we simply integrate out the product of $Z$ and the density function of the underlying random variable $T_x$, that is,

$$
\begin{aligned}
\operatorname{E}(Z) &amp;= \operatorname{E}(v^{T_x}) \\
&amp;= \int_0^\infty v^t f_x(t) \, dt \\
&amp;= \int_0^\infty v^t {}_t p_x \mu_{x+t} \, dt \\
&amp;= \int_0^\infty e^{-\delta t} {}_t p_x \mu_{x+t} \, dt.
\end{aligned}
$$

Of course, if there is a limiting age, we replace $\infty$ with $\omega - x$.

We call $\operatorname{E}(Z)$ the expected present value or more commonly the *actuarial present value* (APV). We also say that $\operatorname{E}(Z)$ is the net single premium for the policy. By net we mean that the premium is not loaded with any expenses, and by single we mean that the premium is paid as a single lump sum at the inception of the contract.

- We denote $\operatorname{E}(Z)$ for a continuous unit-benefit whole life insurance by $\bar{A}_x$. In the symbol, the $A$ stands for the APV of a life insurance, the $x$ indicates the age of the policyholder at the beginning of the contract, and the bar above $A$ indicates that it is a continuous insurance (one with a benefit payable at the moment of death).

To calculate the variance of $Z$, we can make use of the identity

$$
\operatorname{Var}(Z) = \operatorname{E}(Z^2) - [\operatorname{E}(Z)]^2.
$$

We have calculated $\operatorname{E}(Z)$ already, so all then that remains is to calculate $\operatorname{E}(Z^2)$. We have

$$
\begin{aligned}
\operatorname{E}(Z^2) &amp;= \int_0^\infty (v^t)^2 {}_t p_x \mu_{x+t} \, dt \\
&amp;= \int_0^\infty e^{-2\delta t} p_x \mu_{x+t} \, dt.
\end{aligned}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 96 -->

3.1 Continuous Life Insurances
83

We observe that the formula for $\operatorname{E}(Z^2)$ is the same as that for $\operatorname{E}(Z)$, except that $\delta$ is replaced with $2\delta$. This important fact means that we do not have to calculate $\operatorname{E}(Z^2)$ from scratch. To obtain $\operatorname{E}(Z^2)$, we simply evaluate $\operatorname{E}(Z)$ at two times the original force of interest. We denote $\operatorname{E}(Z^2)$ for a continuous unit-benefit whole life insurance by ${}^2\bar{A}_x$. The superscript 2, as you can guess, indicates that the quantity is $\operatorname{E}(Z)$ calculated at $2\delta$.

The result that $\operatorname{E}(Z^2)$ is $\operatorname{E}(Z)$ evaluated at $2\delta$ is applicable to not only a unit-benefit whole life insurance, but also any insurance policy with $b_{T_x} = 0$ or 1 for all $T_x$. We will apply this important property again in subsequent discussions.

## Example 3.1.

You are given that $\mu_{x} = \mu$ for all $x\geq 0$.

Let $Z$ be the present value random variable for a whole life insurance with a level benefit of $1 payable at the moment of death.

(a) Derive expressions for $\bar{A}_x$ and $\operatorname{Var}(Z)$ in terms of $\mu$ and $\delta$.

(b) Assume that $\mu = 0.01$ and $\delta = 0.02$. Find the probability that the net single premium is insufficient to cover the benefit.

## Solution:

(a) Recall that if $\mu_{x} = \mu$ for all $x\geq 0$, then $_{t}p_{x} = e^{-\mu t}$. Hence,

$$
\begin{array}{l}
\bar{A}_x = \int_0^\infty e^{-\delta t} e^{-\mu t} \mu \, dt = \mu \int_0^\infty e^{-(\delta + \mu)t} \, dt \\
= \left. \frac{-\mu}{\mu + \delta} e^{-(\delta + \mu)t} \right|_0^\infty = \frac{\mu}{\mu + \delta}.
\end{array}
$$

Also, ${}^2\bar{A}_x = \frac{\mu}{\mu + 2\delta} \cdot [\operatorname{E}(Z) \text{ evaluated at } 2\delta]$

Therefore, $\operatorname{Var}(Z) = {}^2\bar{A}_x - \bar{A}_x{}^2 = \frac{\mu}{\mu + 2\delta} - \left(\frac{\mu}{\mu + \delta}\right)^2$.

(b) First, at the given values of $\mu$ and $\delta$, $\bar{A}_x = \frac{1}{3}$. The required probability can be calculated as follows:

$$
\begin{array}{l}
\Pr(Z > \bar{A}_x) = \Pr\left(v^{T_x} > \frac{1}{3}\right) = \Pr\left(e^{-0.02T_x} > \frac{1}{3}\right) \\
= \Pr\left(T_x < \frac{\ln(1/3)}{-0.02}\right) = 1 - \exp\left(-0.01\left(\frac{\ln 3}{0.02}\right)\right) \\
= 1 - \left(\frac{1}{3}\right)^{1/2} = 0.4226
\end{array}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 97 -->

84 Chapter 3 Life Insurances

# Example 3.2.

You are given that $S_0(x) = \exp(-\mu x)$, for $x > 0$.

(a) Write down $Z$, the present value random variable for a whole life insurance on $(x)$, with a death benefit of $1 payable at the moment of death.

(b) Sketch the relationship between $Z$ and $T_x$.

(c) Let $\mu = 0.01$ and $\delta = 0.02$. Compute the $90^{\text{th}}$ percentile of $Z$.

## Solution:

(a) For this insurance policy, $b_{T_x} = 1$ for all $T_x \geq 0$. Hence, the present value random variable is simply $Z = v^{T_x}$ for all $T_x \geq 0$.

(b)

![img-1.jpeg](_assets/Chapter 3 Life Insurances/p97-i0-img-1.jpeg)

## Note:

- The vertical intercept is 1, because when $T_x = 0$ (i.e., the policyholder dies immediately after the policy starts), the death benefit of $1 is payable immediately, given a present value of exactly $1$.

- As $T_x$ tends to infinity, $Z$ tends to 0. This is because if the policyholder is immortal, a death benefit will never be paid, which means the present value is zero.

- It is entirely possible that you will be asked to sketch a graph in the real exam if you later on write Exam ALTAM. The SOA has the following message to candidates concerning graph sketching:

> “Some problems may require candidates to sketch a graph. In these problems, candidates should clearly label and mark both axes, show the general form of the function being graphed, and indicate any limiting values, extrema, asymptotes, and discontinuities. The exact shape of the function is not required for full credit.”

(c) Let $\gamma$ be the $90^{\text{th}}$ percentile of $Z$. By definition, we have $\operatorname{Pr}(Z \leq \gamma) = 0.9$, from which we can solve for $\gamma$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 98 -->

3.1 Continuous Life Insurances
85

![img-2.jpeg](_assets/Chapter 3 Life Insurances/p98-i0-img-2.jpeg)

The use of unit benefits allows us to define standardized actuarial notation, such as $\bar{A}_x$ and $^2\bar{A}_x$. In practice, insurance companies sell policies for other amounts. Consider a whole life insurance with a benefit of $k$ dollars payable at the moment of death. The present value random variable for this policy is $kZ$. The actuarial present value of this policy is given by

$$
\operatorname{E}(kZ) = k\operatorname{E}(Z) = k\bar{A}_x.
$$

The variance of the present value random variable for this policy is

$$
\operatorname{Var}(kZ) = k^2\operatorname{Var}(Z) = k^2(^2\bar{A}_x - \bar{A}_x^2).
$$

This technique is applicable to other policies as well.

## Level Benefit Term Life Insurance

An $n$-year term life insurance pays a benefit at the moment of death only if death occurs in the following $n$ years. Because it does not cover the entire lifetime, it is cheaper than a whole life insurance with the same amount of benefit.

For now, we focus on level benefit $n$-year term life insurances. Further, to standardize notation, we assume that the benefit amount is $1$. The payout from a unit-benefit $n$-year term life insurance is illustrated in the following diagram.

![img-3.jpeg](_assets/Chapter 3 Life Insurances/p98-i1-img-3.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 99 -->

86 Chapter 3 Life Insurances

Mathematically, the benefit function is given by

$$
b_{T_x} = \begin{cases} 1, &amp; T_x \leq n \\ 0, &amp; T_x > n \end{cases}
$$

Multiplying the benefit function with the discount factor, we obtain the present value random variable:

$$
Z = \begin{cases} v^{T_x}, &amp; T_x \leq n \\ 0, &amp; T_x > n \end{cases}
$$

The actuarial present value, i.e., $\operatorname{E}(Z)$, can be calculated as

$$
\operatorname{E}(Z) = \int_0^n v^t \, t^{p_x \mu_{x+t}} \, \mathrm{d}t.
$$

We denote $\operatorname{E}(Z)$ for a unit-benefit $n$-year term life insurance by $\tilde{A}_{x:\overline{\mathfrak{m}}}^1$. In this symbol, the 1 above $x$ indicates that the policy is an $n$-year term life insurance. (You may assume in Exam FAM-L that it does not carry any numerical meaning.) The subscript $\overline{\mathfrak{m}}$ indicates that coverage is provided for at most $n$ years.

This policy satisfies the criterion that $b_{T_x} = 0$ or 1 for all $T_x$. Hence, we have $\operatorname{E}(Z^2) = {}^2\tilde{A}_{x:\overline{\mathfrak{m}}}^1$ (i.e. $\tilde{A}_{x:\overline{\mathfrak{m}}}^1$ evaluated at $2\delta$), and $\operatorname{Var}(Z) = {}^2\tilde{A}_{x:\overline{\mathfrak{m}}}^1 - (\tilde{A}_{x:\overline{\mathfrak{m}}}^1)^2$.

## Pure Endowment

An $n$-year pure endowment provides a payment at the end of $n$ years if the policyholder survives, but makes no payment if the policyholder dies within $n$ years. As before, we assume the benefit amount is $1. The payout from a unit benefit $n$-year pure endowment is illustrated in the diagram below.

![img-4.jpeg](_assets/Chapter 3 Life Insurances/p99-i0-img-4.jpeg)

Mathematically, the benefit function is given by

$$
b_{T_x} = \begin{cases} 0, &amp; T_x \leq n \\ 1, &amp; T_x > n \end{cases}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 100 -->

3.1 Continuous Life Insurances
87

Unlike the previous two policies, the benefit from an $n$-year pure endowment is paid at time $n$ (instead of time $T_x$). Hence, the appropriate discount factor is $v^n$, and the present value random variable is given by

$$
Z = \left\{ \begin{array}{l l} 0, &amp; T _ {x} \leq n \\ v ^ {n}, &amp; T _ {x} > n \end{array} \right..
$$

It is easy to see that $\operatorname{E}(Z) = v^n \operatorname{Pr}(T_x > n) = v^n_n p_x$. We denote $\operatorname{E}(Z)$ for a unit-benefit pure endowment by $A_{x:\overline{n}]}$. The 1 above $\overline{n}]$ indicates that the policy is a pure endowment. (You may assume that it does not carry any numerical meaning for Exam FAM-L.) We do not write a bar above $A$, because the payment is made at time $n$ instead of time $T_x$.

It is also easy to see that $\operatorname{E}(Z^2) = {}^2 A_{x:\overline{n}]} = v^{2n}_n p_x$. As a result,

$$
\operatorname {V a r} (Z) = \operatorname {E} (Z ^ {2}) - [ \operatorname {E} (Z) ] ^ {2} = v ^ {2 n} _ {n} p _ {x} - (v ^ {n} _ {n} p _ {x}) ^ {2} = v ^ {2 n} _ {n} p _ {x n} q _ {x}.
$$

## Level Benefit Endowment Insurance

An $n$-year endowment insurance provides an amount to be paid at the moment of death if death occurs in the next $n$ years or at the end of year $n$ if the policyholder survives to that time. As before, to standardize notation, we assume that the benefit amount is $1. The payout from a unit-benefit $n$-year endowment insurance is illustrated in the diagram below.

![img-5.jpeg](_assets/Chapter 3 Life Insurances/p100-i0-img-5.jpeg)

Mathematically, the benefit function is $b_{T_x} = 1$ for all $T_x$. Multiplying it with appropriate discount factors, we obtain the present value random variable:

$$
Z = \left\{ \begin{array}{l l} v ^ {T _ {x}}, &amp; T _ {x} \leq n \\ v ^ {n}, &amp; T _ {x} > n \end{array} \right..
$$

By comparing the previous three diagrams, you can see that an $n$-year endowment insurance is simply a combination of an $n$-year term insurance and an $n$-year pure endowment. It follows that $\operatorname{E}(Z)$ for an $n$-year endowment insurance can be expressed as

$$
\operatorname {E} (Z) = \tilde {A} _ {x: \overline {{n}} ]} ^ {1} + A _ {x: \overline {{n}} ].}
$$

We denote $\operatorname{E}(Z)$ by $\tilde{A}_{x:\overline{n}]}$. Note that there is no 1 above either $x$ or $\overline{n}]$.

Furthermore, this policy satisfies the criterion that $b_{T_x} = 0$ or 1 for all $T_x$. It follows that $\operatorname{E}(Z^2) = {}^2 \tilde{A}_{x:\overline{n}]}$ and that $\operatorname{Var}(Z) = {}^2 \tilde{A}_{x:\overline{n}]} - {}^2 \tilde{A}_{x:\overline{n}]}^2$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 101 -->

88 Chapter 3 Life Insurances

# Example 3.3.

You are given that $\mu_{x} = \mu$ for all $x\geq 0$.

(a) Derive an expression for $\bar{A}_{x:\overline{n}}$ in terms of $\mu$ and $\delta$.

(b) Assume that $\mu = 0.01$ and $\delta = 0.02$. Calculate $\bar{A}_{30:\overline{5}}$.

## Solution:

(a) We split $\bar{A}_{x:\overline{n}}$ into two components: $\bar{A}_{x:\overline{n}} = \bar{A}_{x:\overline{n}}^{1} + A_{x:\overline{n}}^{1}$.

First, we have

$$
\begin{aligned}
\bar{A}_{x:\overline{n}}^{1} &amp;= \int_{0}^{n} e^{-\delta t} e^{-\mu t} \mu \, dt \\
&amp;= \mu \int_{0}^{n} e^{-(\mu + \delta)t} \, dt \\
&amp;= \left. \frac{-\mu e^{-(\mu + \delta)t}}{\mu + \delta} \right|_{0}^{n} \\
&amp;= \frac{\mu}{\mu + \delta} \left(1 - e^{-(\mu + \delta)n}\right).
\end{aligned}
$$

Second, we have $A_{x:\overline{n}} = v^{n}{}_{n}p_{x} = e^{-\delta n}e^{-\mu n} = e^{-(\delta + \mu)n}$. As a result,

$$
\bar{A}_{x:\overline{n}} = \frac{\mu}{\mu + \delta} \left(1 - e^{-(\mu + \delta)n}\right) + e^{-(\mu + \delta)n}.
$$

(b) Substituting $\mu = 0.01$, $\delta = 0.02$ and $n = 5$ into the formula derived in part (a), we obtain

$$
\bar{A}_{30:\overline{5}} = \frac{0.01}{0.01 + 0.02} \left(1 - e^{-(0.01 + 0.02) \times 5}\right) + e^{-(0.01 + 0.02) \times 5} = 0.9072.
$$

☐

# Level Benefit Deferred Whole Life Insurance

An $n$-year deferred whole life insurance pays a benefit at the moment of death if the policyholder has lived at least $n$ years. As before, for notational convenience, we assume that the benefit amount is $1. The payout from a unit-benefit $n$-year deferred whole life insurance is illustrated in the diagram below.

![img-6.jpeg](_assets/Chapter 3 Life Insurances/p101-i0-img-6.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 102 -->

3.1 Continuous Life Insurances
89

Mathematically, the benefit function is given by

$$
b_{T_x} = \left\{ \begin{array}{ll}
0, &amp; T_x \leq n \\
1, &amp; T_x > n
\end{array} \right.
$$

Multiplying the benefit function with an appropriate discount factor, we obtain the present value random variable

$$
Z = \left\{ \begin{array}{ll}
0, &amp; T_x \leq n \\
v^{T_x}, &amp; T_x > n
\end{array} \right.
$$

We have

$$
\operatorname{E}(Z) = \int_{0}^{\infty} v^t \, t \, p_x \mu_{x+t} \, dt.
$$

We denote $\operatorname{E}(Z)$ for a unit-benefit $n$-year deferred whole life insurance as $n|\tilde{A}_x$. The subscript $n$ on the left-hand side of the symbol indicates that the coverage is deferred by $n$ years.

Also, this policy satisfies the criterion that $b_{T_x} = 0$ or 1 for all $T_x$. It follows that $\operatorname{E}(Z^2) = \frac{2}{n} \tilde{A}_x$ and that $\operatorname{Var}(Z) = \frac{2}{n} \tilde{A}_x - \frac{1}{n} \tilde{A}_x^2$.

The following table summarizes the formulas for level-benefit insurances.

|  Policy | Notation for E(Z) | Formula for E(Z) | E(Z^{2})  |
| --- | --- | --- | --- |
|  Whole life | $\tilde{A}_x$ | $\int_{0}^{\infty} v^t \, t \, p_x \mu_{x+t} \, dt$ | $\frac{2}{\tilde{A}_x}$  |
|  $n$-year term life | $\tilde{A}_{x:\overline{m}}^1$ | $\int_{0}^{n} v^t \, t \, p_x \mu_{x+t} \, dt$ | $\frac{2}{\tilde{A}_{x:\overline{m}}^1}$  |
|  $n$-year pure endowment | $A_{x:\overline{m}}$ | $v^n \, n \, p_x$ | $\frac{2}{A_{x:\overline{m}}^1}$  |
|  $n$-year endowment | $\tilde{A}_{x:\overline{m}}$ | $\tilde{A}_{x:\overline{m}}^1 + A_{x:\overline{m}}$ | $\frac{2}{\tilde{A}_{x:\overline{m}}}$  |
|  $n$-year deferred whole life | $n|\tilde{A}_x$ | $\int_{0}^{\infty} v^t \, t \, p_x \mu_{x+t} \, dt$ | $\frac{2}{n|\tilde{A}_x}$  |

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 103 -->

90

Chapter 3 Life Insurances

Now, let us consider insurance policies which have non-level benefits.

## Continuously Increasing Whole Life Insurance

First, we consider a whole life insurance with a benefit that increases continuously with time.

![img-7.jpeg](_assets/Chapter 3 Life Insurances/p103-i0-img-7.jpeg)

The benefit function is $b_{T_x} = T_x$, and the present value random variable is $T_x v^{T_x}$. Hence the actuarial present value can be calculated as

$$
(\bar{I} \bar{A})_x = \int_0^\infty tv^t_t p_x \mu_{x+t} \, dt.
$$

The $I$ in the symbol indicates that the policy has an increasing benefit, and the bar above $I$ indicates that the increase in benefit is continuous.

## Annually increasing whole life insurance

Alternatively, the benefit may increase annually instead of continuously.

![img-8.jpeg](_assets/Chapter 3 Life Insurances/p103-i1-img-8.jpeg)

The benefit function is $b_{T_x} = \lfloor T_x + 1 \rfloor$, and the present value random variable is $\lfloor T_x + 1 \rfloor v^{T_x}$. The actuarial present value can be calculated as follows:

$$
(I \bar{A})_x = \int_0^\infty \lfloor t + 1 \rfloor v^t_t p_x \mu_{x+t} \, dt.
$$

There is no bar above the $I$ in the symbol, because the benefit is not increasing continuously.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 104 -->

3.1 Continuous Life Insurances
91

Note that for non-level benefit insurances, the criterion that $b_{T_x} = 0$ or 1 for all $T_x$ is not met. Hence, $\operatorname{E}(Z^2)$ is not $\operatorname{E}(Z)$ evaluated at $2\delta$. To calculate $\operatorname{E}(Z^2)$ for a non-level benefit insurance, the only way is to perform an integration:

$$
\int_{0}^{\infty} (b_{t} v^{t})^{2}_{t} p_{x} \mu_{x + t} \, \mathrm{d}t
$$

## Example 3.4. [Course 3 Fall 2002 #32]

For a continuously increasing whole life insurance on $(x)$, you are given:

(i) The force of mortality is constant.
(ii) $\delta = 0.06$
(iii) $^2\bar{A}_x = 0.25$

Calculate $(\bar{I}\bar{A})_x$.

(A) 2.889
(B) 3.125
(C) 4.000
(D) 4.667
(E) 5.500

**Solution:** In Example 3.1, we have demonstrated that when $\mu_x = \mu$ for all $\mu \geq 0$, then

$$
\bar{A}_x = \frac{\mu}{\mu + \delta} \quad \text{and} \quad {}^2\bar{A}_x = \frac{\mu}{\mu + 2\delta}.
$$

Hence, we have

$$
0.25 = \frac{\mu}{\mu + 2\delta} = \frac{\mu}{\mu + 2 \times 0.06},
$$

which gives $\mu = 0.04$.

Then, we calculate $(\bar{I}\bar{A})_x$ as follows:

$$
\begin{aligned}
(\bar{I}\bar{A})_x &amp;= \int_{0}^{\infty} t v^{t}_{t} p_{x} \mu_{x + t} \, \mathrm{d}t = \int_{0}^{\infty} t e^{-0.06t} e^{-0.04t} \, 0.04 \, \mathrm{d}t \\
&amp;= 0.04 \int_{0}^{\infty} t e^{-0.1t} \, \mathrm{d}t = -0.4 \left( \left[ t e^{-0.1t} \right]_{0}^{\infty} - \int_{0}^{\infty} e^{-0.1t} \, \mathrm{d}t \right) \\
&amp;= -0.4 \int_{0}^{\infty} e^{-0.1t} \, \mathrm{d}t = \frac{0.4}{0.1} = 4
\end{aligned}
$$

**Note:** You can avoid integration by parts if you still recall the present value formula for an arithmetically increasing annuity in Exam FM. Actually,

$$
\int_{0}^{\infty} t e^{-0.1t} \, \mathrm{d}t = (\bar{I}\bar{a})_{\overline{\mathrm{seg}}}
$$

under $\delta = 0.1$. Since

$$
(\bar{I}\bar{a})_{\overline{\mathrm{seg}}} = \frac{\bar{a}_{\overline{\mathrm{seg}}}}{\delta} = 1/\delta^{2},
$$

we have

$$
\int_{0}^{\infty} t e^{-0.1t} \, \mathrm{d}t = 1/0.01^{2} = 100.
$$

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 105 -->

92

Chapter 3 Life Insurances

Similarly, we can define other non-level benefit insurance policies, for example, a continuously (or annually) increasing $n$-year term life insurance and a continuously (or annually) increasing $n$-year endowment insurance. We can also prescribe a decreasing benefit function to create policies such as a continuously decreasing $n$-year term life insurance. The following table summarizes the formulas for various non-level-benefit insurances.

**Non-Level-Benefit Insurances (Continuous)**

|  Policy | Actuarial present value  |   |
| --- | --- | --- |
|   |  Notation | Formula  |
|  Continuously increasing whole life | $$(\bar{I}\bar{A})_x$$ | $$\int_0^\infty tv^t t p_x \mu_{x+t} \, dt$$  |
|  Annually increasing whole life | $$(I\bar{A})_x$$ | $$\int_0^\infty [t+1] v^t t p_x \mu_{x+t} \, dt$$  |
|  Continuously increasing $n$-year term | $$(\bar{I}\bar{A})_x:\overline{m}$$ | $$\int_0^n tv^t t p_x \mu_{x+t} \, dt$$  |
|  Annually increasing $n$-year term | $$(I\bar{A})_x:\overline{m}$$ | $$\int_0^n [t+1] v^t t p_x \mu_{x+t} \, dt$$  |
|  Continuously increasing $n$-year endowment | $$(\bar{I}\bar{A})_x:\overline{m}$$ | $$(\bar{I}\bar{A})_x:\overline{m}^2 + nA_x:\overline{m}^2$$  |
|  Annually increasing $n$-year endowment | $$(I\bar{A})_x:\overline{m}$$ | $$(I\bar{A})_x^1:\overline{m}^2 + nA_x:\overline{m}^2$$  |
|  Continuously decreasing $n$-year term | $$(\bar{D}\bar{A})_x:\overline{m}$$ | $$\int_0^n (n-t) v^t t p_x \mu_{x+t} \, dt$$  |
|  Annually decreasing $n$-year term | $$(D\bar{A})_x:\overline{m}$$ | $$\int_0^n (n-[t]) v^t t p_x \mu_{x+t} \, dt$$  |

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 106 -->

3.1 Continuous Life Insurances
93

Example 3.5. *You are given:*

(i) The remaining lifetime for $(x)$ is uniformly distributed over $[0, 2]$.
(ii) $\delta = 0.05$

Calculate the following:

(a) $(\bar{I}\bar{A})_x$
(b) $(I\bar{A})_x$
(c) $(D\bar{A})_{x:\overline{2}]}^{1}$

Solution: Statement (i) means $f_{x}(t) = \frac{1}{2}$ for $0 < t < 2$.

(a) The underlying policy pays a benefit of $\$t$ for death at time $t$. We have

$$
\begin{aligned}
(\bar{I}\bar{A})_x &amp;= \int_0^2 t e^{-0.05t} \frac{1}{2} \, dt \\
&amp;= \frac{1}{2} \left[ -\frac{t e^{-0.05t}}{0.05} - \frac{e^{-0.05t}}{0.05^2} \right]_0^2 = 0.9358.
\end{aligned}
$$

[The second step involves integration by parts.]

(b) The underlying policy pays a benefit of $\$1$ if death occurs within the first year, and $\$2$ if death occurs within the second year. We have

$$
\begin{aligned}
(I\bar{A})_x &amp;= \int_0^1 e^{-0.05t} \frac{1}{2} \, dt + \int_1^2 2e^{-0.05t} \frac{1}{2} \, dt \\
&amp;= \left[ -\frac{e^{-0.05t}}{0.1} \right]_0^1 + \left[ -\frac{e^{-0.05t}}{0.05} \right]_1^2 \\
&amp;= 0.48771 + 0.92784 = 1.4156.
\end{aligned}
$$

(c) The underlying policy pays a benefit of $\$2$ if death occurs within the first year, and $\$1$ if death occurs within the second year. We have

$$
\begin{aligned}
(D\bar{A})_{x:\overline{2}]}^{1} &amp;= \int_0^1 2e^{-0.05t} \frac{1}{2} \, dt + \int_1^2 1e^{-0.05t} \frac{1}{2} \, dt \\
&amp;= 2(0.48771) + 0.5(0.92784) = 1.4393.
\end{aligned}
$$

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 107 -->

94 Chapter 3 Life Insurances

## 3.2 Discrete Life Insurances

The only difference between discrete life insurances and continuous life insurances is that the death benefit (if any) is payable at the end of the year of death (rather than precisely at the moment of death). The timing of the death benefit is illustrated by the following diagram.

![img-9.jpeg](_assets/Chapter 3 Life Insurances/p107-i0-img-9.jpeg)

Since the death benefit is payable at time $K_x + 1$, we should use a discount factor $v^{K_x + 1}$ to discount it.

## Level Benefit Whole Life Insurance

As before, to standardize notation, we assume that the benefit is $1. The present value random variable is simply $Z = v^{K_x + 1}$, for $K_x = 0,1,2,\ldots$. Here, $Z$ depends on a discrete random variable $(K_x)$. This means that $\operatorname{E}(Z)$ should be calculated as a summation instead of an integral, and it should be based on the probability function of $K_x$. We have

$$
\operatorname{E}(Z) = \sum_{k=0}^{\infty} \underbrace{v^{k+1}}_{k} \underbrace{k p_x q_{x+k}}_{\text{Present value random variable: } Z = v^{K_x + 1}.
$$

Probability function:
$\Pr(K_x = k) = {}_kq_x = {}_k p_x q_{x+k},$
for $k = 0,1,2,\ldots$

- We denote $\operatorname{E}(Z)$ by $A_x$. As usual, the subscript $x$ indicates the age at inception. We do not place a bar above $A$, because here the benefit is not paid precisely at the moment of death.

If there is a limiting age, we replace $\infty$ in the formula above with $\omega - x - 1$. This is because if no one can live to age $\omega - x$ (where $\omega$ is an integer), then $T_x$ must be strictly smaller than $\omega - x$, which means that the largest possible value of $K_x$ (the integral part of $T_x$) would be $\omega - x - 1$.

For discrete life insurances, we also have the useful property that $\operatorname{E}(Z^2)$ is the same as $\operatorname{E}(Z)$ calculated at $2\delta$, provided that the benefit is either 0 or 1. Hence, for a discrete unit-benefit whole life insurance, we have $\operatorname{E}(Z^2) = {}^2A_x$ and $\operatorname{Var}(Z) = {}^2A_x - A_x^2$.

## Level Benefit Term Life Insurance

An $n$-year term life insurance covers only the first $n$ years from now. We should expect $\operatorname{E}(Z)$ for a term life insurance to be the same as that for a whole life insurance, except that the upper limit of the summation is no longer $\infty$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 108 -->

3.2 Discrete Life Insurances
95

![img-10.jpeg](_assets/Chapter 3 Life Insurances/p108-i0-img-10.jpeg)

From the diagram above, you can see that the summation should run from $k = 0$ to $k = n - 1$. Hence, $\operatorname{E}(Z)$ for a unit-benefit term life insurance is given by

$$
\mathrm{E}(Z) = \sum_{k=0}^{n-1} v^{k+1} {}_{k}p_{x}q_{x+k}.
$$

We denote $\operatorname{E}(Z)$ by $A_{x:\overline{n}]}^{1}$. As before, $\overline{n}$ indicates that this policy will last for at most $n$ years, and the 1 above $x$ indicates that the policy is a term life insurance. There is no bar above $A$, because the policy is discrete rather than continuous. Also, as the criterion that the benefit is either 0 or 1 is satisfied, $\operatorname{E}(Z^2)$ is the same as $\operatorname{E}(Z)$ evaluated at $2\delta$, and $\operatorname{Var}(Z) = {}^2 A_{x:\overline{n}]}^{1} - A_{x:\overline{n}]}^{1}$.

## Level Benefit Endowment Insurance

Recall that an $n$-year endowment insurance is just a combination of an $n$-year term life insurance and an $n$-year pure endowment. Hence, we have

$$
\mathrm{E}(Z) = A_{x:\overline{n}]}^{1} + A_{x:\overline{n}]}.
$$

We denote $\operatorname{E}(Z)$ by $A_{x:\overline{n}]}$. The criterion that the benefit is either 0 or 1 is satisfied, so $\operatorname{E}(Z^2)$ is the same as $\operatorname{E}(Z)$ evaluated at $2\delta$, and $\operatorname{Var}(Z) = {}^2 A_{x:\overline{n}]} - A_{x:\overline{n}]}^2$.

## Level Benefit Deferred Whole Life Insurance

An $n$-year deferred whole life insurance does not cover the first $n$ years from now, but will provide coverage for life thereafter. It is not difficult to see that $\operatorname{E}(Z)$ for a unit-benefit $n$-year deferred whole life insurance is given by

$$
\mathrm{E}(Z) = \sum_{k=n}^{\infty} v^{k+1} {}_{k}p_{x}q_{x+k}.
$$

We denote $\operatorname{E}(Z)$ by ${}_{n}|A_{x}$. As before, the subscript $n$ $|$ indicates the coverage is deferred by $n$ years. As with the previous two policies, the criterion that the benefit is either 0 or 1 is satisfied, so $\operatorname{E}(Z^2)$ is the same as $\operatorname{E}(Z)$ evaluated at $2\delta$, and $\operatorname{Var}(Z) = {}^2_{n}|A_x - {}_{n}|A_x^2$.

## Non-Level-Benefit Insurances

We can also construct discrete non-level-benefit insurances. For example, we can construct a whole life insurance policy with a benefit that is initially $1 and increases by an amount of $1 annually. Assume that the benefit is payable at the end of the year of death, the actuarial present value of the benefit is given by

$$
(IA)_{x} = \sum_{k=0}^{\infty} (k+1) v^{k+1} {}_{k}p_{x}q_{x+k}.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 109 -->

96 Chapter 3 Life Insurances

In the symbol, there is no bar above $I$, because the benefit is increasing annually rather than continuously; there is no bar above $A$, because the policy is discrete, i.e., the benefit is not payable precisely at the moment of death.

The following table summarizes the formulas for various discrete life insurances.

|  Policy | Actuarial present value  |   |
| --- | --- | --- |
|   |  Notation | Formula  |
|  Whole life | $A_x$ | $\sum_{k=0}^{\infty} v^{k+1} k p_x q_{x+k}$  |
|  $n$-year term life | $A_{x:\overline{n}|}^1$ | $\sum_{k=0}^{n-1} v^{k+1} k p_x q_{x+k}$  |
|  $n$-year endowment | $A_{x:\overline{n}|}$ | $A_{x:\overline{n}|}^1 + A_{x:\overline{n}|}^{1}$  |
|  $n$-year deferred whole life | $n|A_x$ | $\sum_{k=n}^{\infty} v^{k+1} k p_x q_{x+k}$  |
|  Annually increasing whole life | $(IA)_x$ | $\sum_{k=0}^{\infty} (k+1) v^{k+1} k p_x q_{x+k}$  |
|  Annually increasing $n$-year term life | $(IA)_{x:\overline{n}|}^1$ | $\sum_{k=0}^{n-1} (k+1) v^{k+1} k p_x q_{x+k}$  |
|  Annually increasing $n$-year endowment | $(IA)_{x:\overline{n}|}$ | $(IA)_{x:\overline{n}|}^1 + n A_{x:\overline{n}|}^{1}$  |
|  Annually decreasing $n$-year term life | $(DA)_{x:\overline{n}|}^1$ | $\sum_{k=0}^{n-1} (n-k) v^{k+1} k p_x q_{x+k}$  |

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 110 -->

3.2 Discrete Life Insurances
97

# Example 3.6.

You are given the following life table:

|  x | 90 | 91 | 92 | 93  |
| --- | --- | --- | --- | --- |
|  l_{x} | 100 | 72 | 39 | 0  |
|  d_{x} | 28 | 33 | 39 | –  |

Calculate the following under $i = 0.06$:

(a) $A_{90}$
(b) $A_{90:\overline{1}]}^{\underline{1}}$
(c) $A_{90:\overline{1}]}$
(d) $\frac{1}{1!} A_{90}$
(e) $(IA)_{90}$

## Solution:

(a) First of all, note that $\omega = 93$, since $l_{92} > 0$ and $l_{93} = 0$. We have

$$
\begin{aligned}
A_{90} &amp;= \sum_{k=0}^{93-90-1} v^{k+1} {}_{k}p_{90}q_{90+k} \\
&amp;= \sum_{k=0}^{2} v^{k+1} \frac{d_{90+k}}{l_{90}} \\
&amp;= \frac{1}{1.06} \frac{28}{100} + \frac{1}{1.06^2} \frac{33}{100} + \frac{1}{1.06^3} \frac{39}{100} \\
&amp;= 0.885301.
\end{aligned}
$$

(b) There is only one term in the expression for $A_{90:\overline{1}]}^{\underline{1}}: A_{90:\overline{1}]}^{\underline{1}} = \frac{1}{1.06} \frac{28}{100} = 0.264151$.

(c) We use the equation $A_{90:\overline{1}]} = A_{90:\overline{1}]}^{\underline{1}} + A_{90:\overline{1}]}$. From (b), we have $A_{90:\overline{1}]}^{\underline{1}}$.

Also, we have $A_{90:\overline{1}]}^{\underline{1}} = vp_{90} = \frac{1}{1.06} \frac{72}{100} = 0.679245$.

As a result, $A_{90:\overline{1}]} = 0.943396$. (Actually, $A_{90:\overline{1}]} = v$.)

(d) $\frac{1}{1!} A_{90} = \sum_{k=1}^{93-90-1} v^{k+1} {}_{k}p_{90}q_{90+k} = \sum_{k=1}^{2} v^{k+1} \frac{d_{90+k}}{l_{90}} = \frac{1}{1.06^2} \frac{33}{100} + \frac{1}{1.06^3} \frac{39}{100} = 0.621150$.

(e) $(IA)_{90} = \sum_{k=0}^{2} (k+1)v^{k+1} \frac{d_{90+k}}{l_{90}} = \frac{1}{1.06} \frac{28}{100} + 2 \frac{1}{1.06^2} \frac{33}{100} + 3 \frac{1}{1.06^3} \frac{39}{100} = 1.83390$.

□

Sometimes, you may be asked to work on a “special” policy, of which the death benefit has an irregular pattern. The following two examples demonstrate how problems involving “special” policies can be solved.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 111 -->

98 Chapter 3 Life Insurances

## Example 3.7. [Course 3 Spring 2001 #17]

For a special 3-year term life insurance on $(x)$, you are given:

(i) $Z$ is the present value random variable for the death benefits.

(ii) $q_{x+k} = 0.02(k+1),\quad k = 0,1,2$

(iii) The following death benefits, payable at the end of the year of death:

|  $k$ | $b_{k+1}$  |
| --- | --- |
|  0 | 300,000  |
|  1 | 350,000  |
|  2 | 400,000  |

(iv) $i = 0.06$

Calculate $\operatorname{E}(Z)$.

(A) 36,800
(B) 39,100
(C) 41,400
(D) 43,700
(E) 46,000

**Solution:** This is not a standard policy, but we can still solve this problem by using the basic concepts. This is a 3-year term life insurance, which means that there is no payout if death occurs after three years from now. Hence, we need to consider three cases only.

If death occurs during the first year, the death benefit is 300,000, and the associated probability is $q_x = 0.02$.

If death occurs during the second year, the death benefit is 350,000, and the associated probability is $p_x q_{x+1} = (1 - 0.02)(0.04) = 0.0392$.

If death occurs during the third year, the death benefit is 400,000, and the associated probability is $p_x q_{x+2} = (1 - 0.02)(1 - 0.04)0.06 = 0.056448$.

As a result, the actuarial present value is given by

$$
\operatorname{E}(Z) = \frac{300,000}{1.06} \times 0.02 + \frac{350,000}{1.06^2} \times 0.0392 + \frac{400,000}{1.06^3} \times 0.056448 = 36,829.
$$

☐

## Example 3.8.

Assume $i = 0.06$. You are given the following extract from a life table:

|  $x$ | $l_x$ | $d_x$  |
| --- | --- | --- |
|  70 | 10169 | 1897  |
|  71 | 8272 | 1654  |
|  72 | 6618 | 1414  |
|  73 | 5204 | 1185  |
|  74 | 4019 | 972  |
|  75 | 3047 | 780  |

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 112 -->

3.2 Discrete Life Insurances
99

(a) Calculate $A_{70:\overline{4}}$.

(b) Calculate $(IA)_{70:\overline{4}}$.

(c) Find the standard deviation of the present value of a 4-year term life insurance, issued to (70), with sum insured $10000 payable at the end of the year of death.

(d) Find the probability that the present value of the term insurance in (c) is greater than 0.85.

## Solution:

(a) $A_{70:\overline{4}} = A_{70:\overline{4}}^{\frac{1}{2}} + A_{70:\overline{4}}^{\frac{1}{2}} = \sum_{k=0}^{3} v^{k+1} {}_{k|} q_{70} + v^{4} {}_{4} p_{70}$

$$
= \sum_{k=0}^{3} v^{k+1} \frac{d_{70+k}}{l_{70}} + v^{4} \frac{l_{74}}{l_{70}} = 0.52980 + 0.31305 = 0.84285.
$$

(b) First, we compute the increasing term life insurance component:

$$
(IA)_{\overline{70:\overline{4}}}^{\frac{1}{2}} = \sum_{k=0}^{3} (k+1) v^{k+1} {}_{k|} q_{70} = \sum_{k=0}^{3} (k+1) v^{k+1} \frac{d_{70+k}}{l_{70}} = 1.18497
$$

Then we include the endowment component. Note that by the time when the endowment benefit is paid, the benefit amount will have increased to 4.

$$
\begin{aligned}
(IA)_{70:\overline{4}} &amp;= (IA)_{\overline{70:\overline{4}}}^{\frac{1}{2}} + 4 A_{70:\overline{4}}^{\frac{1}{2}} \\
&amp;= 1.18497 + 4 \times 0.31305 \\
&amp;= 2.43717.
\end{aligned}
$$

(c) Let $Z$ be the present value random variable for a 4-year term life insurance of $\S 1$ issued to (70). We have

$$
\operatorname{Var}(Z) = {}^{2} A_{70:\overline{4}}^{\frac{1}{2}} + (A_{70:\overline{4}}^{\frac{1}{2}})^{2} = \sum_{k=0}^{3} v^{2(k+1)} {}_{k|} q_{70} - 0.52980^{2} = 0.18531.
$$

[Note that at two times the original force of interest, the one period discount factor is squared.]

Hence, the standard deviation of the present value of a 4-year term life insurance, issued to (70), with sum insured $10000 payable at the end of the year of death is given by

$$
10000 \sqrt{0.18531} = 4304.8.
$$

(d) $\operatorname{Pr}(10000 v^{K_{70}+1} > 8500) = \operatorname{Pr}\left((K_{70} + 1) \ln v > \ln 0.85\right)$

$$
\begin{aligned}
&amp;= \operatorname{Pr}\left(K_{70} < 1.7891\right) \\
&amp;= \operatorname{Pr}\left(K_{70} = 0\right) + \operatorname{Pr}\left(K_{70} = 1\right) \longleftrightarrow \\
&amp;= \frac{d_{70} + d_{71}}{l_{70}} = 0.34920.
\end{aligned}
$$

There are only two possible values of $K_{70}$ that are smaller than 1.7891.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 113 -->

100 Chapter 3 Life Insurances

### 3.3 mthly Life Insurances

Instead of assuming that the death benefit is payable at the end of the year of death, we may assume that it is payable at the end of the month of death or even the week of death. To achieve this goal, we require the following random variable:

$$
K _ {x} ^ {(m)} = \frac {1}{m} \left\lfloor m T _ {x} \right\rfloor .
$$

This special random variable means that we divide one year into $m$ equal fractions, and round the future lifetime random variable down to the nearest $1/m$ of a year. Consider the following example:

![img-11.jpeg](_assets/Chapter 3 Life Insurances/p113-i0-img-11.jpeg)

In this example, $K_{x} = 21, K_{x}^{(2)} = 21\frac{1}{2}$ and $K_{x}^{(4)} = 21\frac{3}{4}$. Of course, $K_{x}^{(m)}$ is a discrete random variable. The probability function for $K_{x}^{(m)}$ is given by

$$
\Pr (K _ {x} ^ {(m)} = k) = \Pr \left(k \leq T _ {x} <   k + \frac {1}{m}\right) = \underset {k \mid \frac {1}{m}} {\operatorname {a}} q _ {x}, \quad \text {for} \ k = 0, \frac {1}{m}, \frac {2}{m}, \dots
$$

Let us consider an $m$thly whole life insurance of $1 on $(x)$. The payout from the policy is illustrated diagrammatically as follows.

![img-12.jpeg](_assets/Chapter 3 Life Insurances/p113-i1-img-12.jpeg)

The benefit is payable at time $K_{x}^{(m)} + \frac{1}{m}$. So, the present value random variable is $Z = v^{K_{x}^{(m)} + \frac{1}{m}}$.

The actuarial present value $\operatorname{E}(Z)$ is denoted by $A_{x}^{(m)}$, and can be calculated as follows:

$$
\begin{array}{l} A _ {x} ^ {(m)} = v ^ {\frac {1}{m}} \cdot \frac {1}{m} q _ {x} + v ^ {\frac {2}{m}} \cdot \frac {1}{m} \cdot \frac {1}{m} q _ {x} + v ^ {\frac {3}{m}} \cdot \frac {2}{m} \cdot \frac {1}{m} q _ {x} + \dots \\ = \sum_ {k = 0} ^ {\infty} v ^ {\frac {k + 1}{m}} \cdot \frac {k \cdot 1}{m} \cdot \frac {1}{m} q _ {x}. \\ \end{array}
$$

Similarly, the APV of a unit-benefit $m$thly $n$-year term life insurance can be expressed as

$$
A _ {x: \overline {{n}} |} ^ {1 (m)} = \sum_ {k = 0} ^ {m n - 1} v ^ {\frac {k + 1}{m}} \cdot \frac {k \cdot 1}{m} \cdot \frac {1}{m} q _ {x}.
$$

Note that the upper limit of the summation is $mn - 1$, where $mn$ is the total number of time intervals (each has a length of $1/m$) encompassed by the duration of the policy.

© ACiEX Learning

FAM-L Study Manual 2022



<!-- page 114 -->

3.3 mthly Life Insurances
101

Likewise, the APV of a unit-benefit $m$thly $n$-year endowment insurance can be calculated using the following formula:

$$
A_{x:\overline{n}|}^{(m)} = A_{x:\overline{n}|}^{1(m)} + A_{x:\overline{n}|} = \sum_{k=0}^{mn-1} v^{\frac{k+1}{m}} \frac{k}{m} \left| \frac{1}{m} q_x + v^n n p_x \right.
$$

Let us study the following example.

## Example 3.9. [MLC Fall 2012 #29]

For a special 2-year term insurance policy on $(x)$, you are given:

(i) Death benefits are payable at the end of the half-year of death.

(ii) The amount of death benefit is 300,000 for the first half-year and increases by 30,000 per half-year thereafter.

(iii) $q_x = 0.16$ and $q_{x+1} = 0.23$.

(iv) $i^{(2)} = 0.18$

(v) Deaths are assumed to follow a constant force of mortality between integral ages.

(vi) $Z$ is the present value random variable for this insurance.

Calculate $\operatorname{Pr}(Z > 277,000)$.

(A) 0.08

(B) 0.11

(C) 0.14

(D) 0.18

(E) 0.21

**Solution:** Using the terminologies defined earlier, this is a special $m$thly 2-year term life insurance, with $m = 2$.

Obviously, the value of $Z$ depends on the underlying random variable, $K_x^{(2)}$. When $K_x^{(2)} = 0$, 0.5, 1 or 1.5, a death benefit will be paid and $Z$ will take a non-zero value; otherwise, $Z = 0$.

The required probabilities are computed as follows:

$$
\begin{array}{l}
\operatorname{Pr}(K_x^{(2)} = 0) = 0.5q_x = 1 - 0.5p_x = 1 - 0.84^{1/2} = 0.083485, \\
\operatorname{Pr}(K_x^{(2)} = 0.5) = 0.5 \mid 0.5q_x = q_x - 0.5q_x = 0.16 - 0.083485 = 0.076515, \\
\operatorname{Pr}(K_x^{(2)} = 1) = 1 \mid 0.5q_x = p_x \cdot 0.5q_{x+1} = 0.84 \times (1 - 0.77^{1/2}) = 0.102903, \\
\operatorname{Pr}(K_x^{(2)} = 1.5) = 1.5 \mid 0.5q_x = 1.5q_x - 2q_x = 0.84 \times 0.77^{1/2} - 0.84 \times 0.77 = 0.090297, \\
\operatorname{Pr}(K_x^{(2)} \geq 2) = 2p_x = 0.84 \times 0.77 = 0.6468.
\end{array}
$$

The value of $Z$ and the corresponding probabilities are shown in the following table:

|  $K_x^{(2)}$ | $Z$ | Probability  |
| --- | --- | --- |
|  0 | 300000/1.09 = 275229.4 | 0.083485  |
|  0.5 | 330000/1.09² = 277754.4 | 0.076515  |
|  1 | 360000/1.09³ = 277986.1 | 0.102903  |
|  1.5 | 390000/1.09⁴ = 276285.8 | 0.090297  |
|  ≥ 2 | 0 | 0.6468  |

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 115 -->

102 Chapter 3 Life Insurances

From the table, it is clear that

$$
\Pr(Z > 277000) = 0.076515 + 0.102903 = 0.179418.
$$

The answer is (D).

Just like discrete life insurances, we have the useful property that $\operatorname{E}(Z^2)$ is the same as $\operatorname{E}(Z)$ calculated at $2\delta$, provided that the benefit is either 0 or 1. Hence, for an $m$thly payable unit-benefit whole life insurance, we have $\operatorname{E}(Z^2) = {}^2A_x^{(m)}$ and $\operatorname{Var}(Z) = {}^2A_x^{(m)} - (A_x^{(m)})^2$.

## 3.4 Relating Different Policies

It is important to know how various level-benefit policies are related to one another. There are three equations that you need to remember.

### Equation 1

By definition, an $n$-year endowment insurance is a combination of an $n$-year term life insurance (which provides a death benefit) and an $n$-year pure endowment (which provides a survival benefit). Hence, we have the following equation:

$$
\tilde{A}_{x:\overline{m}} = \tilde{A}_{x:\overline{m}}^1 + A_{x:\overline{m}}^1.
$$

[You have seen this equation in previous sections.]

### Equation 2

Let us consider two policies.

(i) An $n$-year term life insurance:

![img-13.jpeg](_assets/Chapter 3 Life Insurances/p115-i0-img-13.jpeg)

(ii) An $n$-year deferred whole life insurance:

![img-14.jpeg](_assets/Chapter 3 Life Insurances/p115-i1-img-14.jpeg)

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 116 -->

3.4 Relating Different Policies
103

The combination of these two policies gives us the following coverage:

![img-15.jpeg](_assets/Chapter 3 Life Insurances/p116-i0-img-15.jpeg)

The above is precisely the coverage provided by a whole life insurance. As a result, we have the following equation:

$$
\tilde{A}_x = \tilde{A}_{x:\overline{n}}^1 + {}_{n|}\tilde{A}_x.
$$

## Equation 3

Suppose that you are now $x$ years old and that you want your life insurance coverage to begin $n$ years from now. You have two options.

- The first option is to purchase at time 0 an $n$-year deferred whole life insurance for ${}_{n|}\tilde{A}_x$ amount of money.
- The second option is to do nothing now, and then purchase a whole life insurance at time $n$ (if you survive to time $n$). The amount that you need to pay at time $n$ will be $\tilde{A}_{x+n}$, because at that time your age will be $x + n$. Therefore, at time 0, the expected present value of the cost associated with this option is $v^n_n p_x \tilde{A}_{x+n}$.

Since the two options give you exactly the same coverage, we have the following equation:

$$
{}_{n|}\tilde{A}_x = v^n_n p_x \tilde{A}_{x+n}.
$$

The logics behind the three equations are valid no matter if the underlying policies are continuous, discrete or $m$thly. So, we have parallel equations for discrete insurances and $m$thly insurances. The equations are summarized in the following table.

|   | Continuous | Discrete | mthly  |
| --- | --- | --- | --- |
|  Equation 1 | $\tilde{A}_{x:\overline{n}} = \tilde{A}_{x:\overline{n}}^1 + A_{x:\overline{n}}$ | $A_{x:\overline{n}} = A_{x:\overline{n}}^1 + A_{x:\overline{n}}$ | $A_{x:\overline{n}}^{(m)} = A_{x:\overline{n}}^{1(m)} + A_{x:\overline{n}}$  |
|  Equation 2 | $\tilde{A}_x = \tilde{A}_{x:\overline{n}}^1 + {}_{n|}\tilde{A}_x$ | $A_x = A_{x:\overline{n}}^1 + {}_{n|}A_x$ | $A_{x}^{(m)} = A_{x:\overline{n}}^{1(m)} + {}_{n|}A_{x}^{(m)}$  |
|  Equation 3 | ${}_{n|}\tilde{A}_x = v^n_n p_x \tilde{A}_{x+n}}$ | ${}_{n|}A_x = v^n_n p_x A_{x+n}$ | ${}_{n|}A_{x}^{(m)} = v^n_n p_x A_{x+n}^{(m)}$  |

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 117 -->

104

Chapter 3 Life Insurances

We call $v^{n}_{n}p_{x}$ the *actuarial discount factor*, and denote it by $_{n}E_{x}$. It discounts a cash flow over a period of $n$ years, incorporating both survivorship and the time value of money. In Section 3.1, we demonstrated that $A_{x:n}$ the APV of a pure endowment, is also $v^{n}_{n}p_{x}$. Hence, we have the following triangular relationship:

![img-16.jpeg](_assets/Chapter 3 Life Insurances/p117-i0-img-16.jpeg)

You will find this triangular relationship extremely useful. To help you better understand how this triangular relation can be applied, we are going to mark all calculations involving this relation with the marker ☑.

### Example 3.10.

Consider the following two present value random variables:

$$
Z_{1} = \left\{ \begin{array}{l l} 10000v^{T_{x}}, &amp; T_{x} \leq 15 \\ 20000v^{15}, &amp; T_{x} > 15, \end{array} \right. \quad
Z_{2} = \left\{ \begin{array}{l l} 0, &amp; T_{x} \leq 5 \\ 10000v^{T_{x}}, &amp; 5 < T_{x} \leq 15 \\ 10000v^{15}, &amp; T_{x} > 15 \end{array} \right.
$$

(a) Describe the insurance policies represented by $Z_{1}$ and $Z_{2}$.

(b) Express $\operatorname{E}(Z_1)$ and $\operatorname{E}(Z_2)$ using actuarial symbols.

(c) You are given that, at an effective rate of interest of $6\%$ per year, $\bar{A}_{x} = 0.166117$, $\bar{A}_{x+5} = 0.20718$, $\bar{A}_{x+15} = 0.314208$.

You are also given that $l_{x} = 93132$, $l_{x+5} = 91641$ and $l_{x+15} = 86409$.

Calculate $\operatorname{E}(Z_1)$ and $\operatorname{E}(Z_2)$.

### Solution:

(a) $Z_{1}$: The insurance policy pays a death benefit of 10,000 at the moment of death if death occurs within the first 15 years, and a survival benefit of 20,000 at the end of year 15 if the policyholder survives to that time.

$Z_{2}$: The insurance policy pays nothing if death occurs within the first 5 years, a death benefit of 10,000 at the moment of death if death occurs between ages $x + 5$ and $x + 15$, and a survival benefit of 10,000 at age $x + 15$ if the policyholder survives to age $x + 15$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 118 -->

3.4 Relating Different Policies
105

(b) For $Z_1$, the term life insurance component has an APV of $10000\tilde{A}_{x:\overline{15}}^1$, while the pure endowment component has an APV of $20000A_{x:\overline{15}}^1$. Therefore,

$$
\mathrm{E} \left(Z _ {1}\right) = 1 0 0 0 0 \tilde {A} _ {x: \overline {{1 5}}} ^ {1} + 2 0 0 0 0 A _ {x: \overline {{1 5}}} ^ {- \frac {1}{1 5}}.
$$

For $Z_{2}$, the (deferred) term life insurance component has an APV of $10000(\tilde{A}_{x:\overline{15}}^{1} - \tilde{A}_{x:\overline{5}}^{1})$. You need to subtract $\tilde{A}_{x:\overline{5}}^{1}$ because there is no coverage for the first five years. The pure endowment component, on the other hand, has an APV of $10000A_{x:\overline{15}}^{1}$. As a result,

$$
\mathrm{E} \left(Z _ {2}\right) = 1 0 0 0 0 \left(\tilde {A} _ {x: \overline {{1 5}}} ^ {1} - \tilde {A} _ {x: \overline {{5}}} ^ {1} + A _ {x: \overline {{1 5}}} ^ {- \frac {1}{1 5}}\right).
$$

[Note: You may denote the deferred term life insurance component by a single notation as $_5|\tilde{A}_{x:\overline{10}}^1$].

(c) First, we have

$$
A _ {x: \overline {{1 5}}} ^ {\frac {1}{1}} = v ^ {1 5} _ {1 5} p _ {x} = \overbrace {v ^ {1 5} \frac {l _ {x + 1 5}}{l _ {x}}} ^ {l _ {x + 1 5}} = \frac {1}{1 . 0 6 ^ {1 5}} \frac {8 6 4 0 9}{9 8 1 3 2} = 0. 3 8 7 1 4 4.
$$

Second, we have

$$
\tilde {A} _ {x: \overline {{1 5}}} ^ {1} = \tilde {A} _ {x} - _ {1 5} \tilde {A} _ {x} = \tilde {A} _ {x} - v ^ {1 5} _ {1 5} p _ {x} \tilde {A} _ {x + 1 5} = 0. 1 6 6 1 1 7 - 0. 3 8 7 1 4 4 \times 0. 3 1 4 2 0 8 = 0. 0 4 4 4 7 3.
$$

Third, we have

$$
\tilde {A} _ {x: \overline {{5}}} ^ {1} = \tilde {A} _ {x} - _ {5} \tilde {A} _ {x} = \tilde {A} _ {x} - v ^ {5} _ {5} p _ {x} \tilde {A} _ {x + 5} = 0. 1 6 6 1 1 7 - \frac {1}{1 . 0 6 ^ {5}} \frac {9 1 6 4 1}{9 3 1 3 2} \times 0. 2 0 7 1 8 = 0. 0 1 3 7 8.
$$

This gives $\operatorname{E}(Z_1) = 8187.61$ and $\operatorname{E}(Z_2) = 4178.38$.

☐

## Example 3.11.

You are given:

(i) $\tilde{A}_{20} = 0.35$
(ii) $\tilde{A}_{40} = 0.55$
(iii) $\tilde{A}_{20:\overline{20}} = 0.485$

Find $A_{20:\overline{20}}^1$ and $\tilde{A}_{20:\overline{20}}^1$.

**Solution:** First, we have

$$
\tilde {A} _ {2 0} = \tilde {A} _ {2 0: \overline {{2 0}}} ^ {1} + _ {2 0} \tilde {A} _ {2 0} = \tilde {A} _ {2 0: \overline {{2 0}}} ^ {1} + v ^ {2 0} _ {2 0} p _ {2 0} \tilde {A} _ {4 0}.
$$

Since $\tilde{A}_{20} = 0.35$, $\tilde{A}_{40} = 0.55$ and $A_{20:\overline{20}}^1 = v^{20}{}_{20}p_{20}$, we have

$$
0. 3 5 = \tilde {A} _ {2 0: \overline {{2 0}}} ^ {1} + 0. 5 5 A _ {2 0: \overline {{2 0}}} ^ {- \frac {1}{1 5}}.
$$

Second, we have $\tilde{A}_{20:\overline{20}} = 0.485 = \tilde{A}_{20:\overline{20}}^1 + A_{20:\overline{20}}^1$.

Solving the two equations simultaneously, we obtain $A_{20:\overline{20}}^1 = 0.3$ and $\tilde{A}_{20:\overline{20}}^1 = 0.185$. ☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 119 -->

106 Chapter 3 Life Insurances

# Example 3.12. [MLC Fall 2012 #14]

For a special whole life insurance policy issued on (40), you are given:

(i) Death benefits are payable at the end of the year of death.

(ii) The amount of death benefit is 2 if death occurs within the first 20 years and is 1 thereafter.

(iii) $Z$ is the present value random variable for the payments under this insurance.

(iv) $i = 0.03$

(v)

|  $x$ | $A_x$ | $20E_x$  |
| --- | --- | --- |
|  40 | 0.36987 | 0.51276  |
|  60 | 0.62567 | 0.17878  |

(vi) $\operatorname{E}[Z^2] = 0.24954$

Calculate the standard deviation of $Z$.

(A) 0.27
(B) 0.32
(C) 0.37
(D) 0.42
(E) 0.47

**Solution:** The standard deviation of $Z$ is the square root of $\operatorname{Var}(Z)$. We can always calculate $\operatorname{Var}(Z)$ by using the formula $\operatorname{Var}(Z) = \operatorname{E}(Z^2) - [\operatorname{E}(Z)]^2$. Statement (vi) gives us the value of $\operatorname{E}(Z^2)$, so all then that remains is to compute $\operatorname{E}(Z)$.

According to statement (ii), for this special whole life insurance, the amount of death benefit is 2 if death occurs within the first 20 years and is 1 thereafter. We can therefore decompose this special policy as a level-benefit whole life insurance with a benefit of 2 *less* a level-benefit 20-year deferred whole life insurance with a benefit of 1. It follows that

$$
\operatorname{E}(Z) = 2A_{40} - 20|A_{40} = 2 \times 0.36987 - 0.51276 \times 0.62567 = 0.41892.
$$

This gives

$$
\operatorname{Var}(Z) = 0.24954 - 0.41892^2 = 0.074046.
$$

Finally, the standard deviation of $Z$ is given by $\sqrt{0.074046} = 0.27211$, which corresponds to option (A).

Although the question does not require you to write down the specification of $Z$, we would like to point out that the correct specification of $Z$ is given by

$$
Z = \begin{cases}
2v^{K_{40}+1} &amp; K_{40} = 0, 1, \dots, 19 \\
v^{K_{40}+1} &amp; K_{40} = 20, 21, \dots
\end{cases}
$$

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 120 -->

3.4 Relating Different Policies
107

## Example 3.13. ☑ [SOA Written Answer Question Sample #17]

For a special deferred term insurance on (40) with death benefits payable at the end of the year of death, you are given:

(i) The death benefit is 0 in years 1-10; 1000 in years 11-20; 2000 in years 21-30; 0 otherwise.

(ii) Mortality follows the Illustrative Life Table.

(iii) $i = 0.06$

(iv) The random variable $Z$ is the present value, at age 40, of the death benefits.

(a) Write an expression for $Z$ in terms of $K_{40}$, the curtate-time-until-death random variable.

(b) Calculate $\operatorname{Pr}(Z = 0)$.

(c) Calculate $\operatorname{Pr}(Z > 400)$.

You are also given that $\operatorname{E}(Z) = 107$.

(d) Show that $\operatorname{Var}(Z) = 36,000$ to the nearest 1,000.

(e) (i) Using the normal approximation without continuity correction, calculate $\operatorname{Pr}(Z > 400)$.

(ii) Explain why your answer to (c) is quite different from your answer to (e)(i).

## Solution:

(a) If the life dies in the first 10 years (i.e., $K_{40} < 10$), then the benefit is 0.

If the life dies in year 11 to 20 (i.e., $10 \leq K_{40} < 20$), then the benefit is 1,000.

If the life dies in year 21 to 30 (i.e., $20 \leq K_{40} < 30$), then the benefit is 2,000.

If the life dies after year 30 (i.e., $K_{40} \geq 30$), then the benefit is 0.

Hence, we can write down $Z$ as follows:

$$
Z = \left\{ \begin{array}{c c} 0 &amp; K_{40} < 10 \\ 1000 / 1.06^{K_{40} + 1} &amp; 10 \leq K_{40} < 20 \\ 2000 / 1.06^{K_{40} + 1} &amp; 20 \leq K_{40} < 30 \\ 0 &amp; K_{40} \geq 30 \end{array} \right.
$$

(b) From (a), we know that $Z = 0$ when $K_{40} < 10$ or $K_{40} \geq 30$. Therefore,

$$
\begin{array}{l}
\operatorname{Pr}(Z = 0) = \operatorname{Pr}(K_{40} < 10) + \operatorname{Pr}(K_{40} \geq 30) \\
= \frac{l_{40} - l_{50}}{l_{40}} + \frac{l_{70}}{l_{40}} \\
= \frac{9,313,166 - 8,950,901}{9,313,166} + \frac{6,616,155}{9,313,166} \approx 0.75 \\
\end{array}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 121 -->

108 Chapter 3 Life Insurances

(c) This is a difficult part. First, note that it is impossible to have $Z > 400$ when $K_{40} < 10$ or $K_{40} \geq 30$. Hence, let us focus on the remaining two cases.

Case I: $10 \leq K_{40} < 20$

$$
Z > 400 \Leftrightarrow 1000 / 1.06^{K_{40} + 1} > 400 \Leftrightarrow K_{40} < 14.73 \Leftrightarrow K_{40} \leq 14
$$

This means that in this case, $Z > 400$ when $10 \leq K_{40} \leq 14$.

Case II: $20 \leq K_{40} < 30$

$$
Z > 400 \Leftrightarrow 2000 / 1.06^{K_{40} + 1} > 400 \Leftrightarrow K_{40} < 26.62 \Leftrightarrow K_{40} \leq 26
$$

This means that in this case, $Z > 400$ when $20 \leq K_{40} \leq 26$.

Overall, we have

$$
\begin{array}{l}
\Pr(Z > 400) = \Pr(10 \leq K_{40} \leq 14) + \Pr(20 \leq K_{40} \leq 26) \\
= \frac{l_{50} - l_{55}}{l_{40}} + \frac{l_{60} - l_{67}}{l_{40}} \\
= \frac{8,950,901 - 8,640,861}{9,313,166} + \frac{8,188,074 - 7,021,365}{9,313,166} \approx 0.1392 \\
\end{array}
$$

(d) This is a special policy. To calculate variance, we need to use first principles. Since we are given $\operatorname{E}(Z) = 107$, what we need is to calculate $\operatorname{E}(Z^2)$. It follows from part (a) that $Z^2$ is given by

$$
Z^2 = \left\{
\begin{array}{cl}
0 &amp; K_{40} < 10 \\
1000^2 / 1.06^{2(K_{40} + 1)} &amp; 10 \leq K_{40} < 20 \\
2000^2 / 1.06^{2(K_{40} + 1)} &amp; 20 \leq K_{40} < 30 \\
0 &amp; K_{40} \geq 30
\end{array}
\right.
$$

We can regard $Z^2$ as the present value random variable for the combination of a 10-year deferred 10-year term life insurance with a benefit of $1000^2$ and a 20-year deferred 10-year term life insurance with a benefit of $2000^2$. Both policies are evaluated at two times the original force of interest.

For the 10-year deferred 10-year term life insurance with a benefit of $1000^2$:

$$
\begin{array}{l}
\mathrm{APV} = 1000^2 \left(_{10}^2 A_{40} - _{20}^2 A_{40}\right) \\
= 1000^2 \left(_{10} E_{40} v^{10 \cdot 2} A_{50} - _{20} E_{40} v^{20 \cdot 2} A_{60}\right) \\
= 1000^2 \left(0.53667 \times 1.06^{-10} \times 0.09476 - 0.27414 \times 1.06^{-20} \times 0.17741\right) \\
= 13232.40 \\
\end{array}
$$

A 10-year deferred 10-year term life insurance can be decomposed into the difference between a 10-year deferred whole life insurance and a 20-year whole life insurance. Draw a diagram yourself to verify!

When doubling the force of interest, $v^{10}$ becomes $v^{20}$ and $_{10} E_{40}$ becomes $_{10} E_{40} v^{10}$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 122 -->

3.5 Recursions
109

For the 20-year deferred 10-year term life insurance with a benefit of $2000²:

$$
\begin{array}{l}
\mathrm{APV} = 2000^{2} \left(_{20}^{2} A_{40} - _{30}^{2} A_{40}\right) \\
= 2000^{2} \left(_{20} E_{40} v^{20 \ 2} A_{60} - _{30} E_{40} v^{30 \ 2} A_{70}\right) \\
= 2000^{2} \left(_{20} E_{40} v^{20 \ 2} A_{60} - _{20} E_{40} \times _{10} E_{60} v^{30 \ 2} A_{70}\right) \\
= 2000^{2} \left(0.27414 \times 1.06^{-20} \times 0.17741 - 0.27414 \times 0.45120 \times 1.06^{-30} \times 0.30642\right) \\
= 34262.44
\end{array}
\quad
\begin{array}{l}
\text{Because } _{30} E_{40} \text{ is not} \\
\text{given in the Illustrative} \\
\text{Life Table, we break it} \\
\text{down into } _{20} E_{4010} E_{60}.
\end{array}
$$

Therefore, $\operatorname{E}(Z^2) = 13232.4 + 34262.44 = 47494.84$, and finally

$$
\operatorname{Var}(Z) = \operatorname{E}(Z^2) - \left[\operatorname{E}(Z)\right]^2 = 47494.84 - 107^2 = 36045.84 \approx 36000.
$$

(e) (i) Using a normal approximation, $\frac{Z - \operatorname{E}(Z)}{\sqrt{\operatorname{Var}(Z)}} = \frac{Z - 107}{\sqrt{36045.84}}$ follows a standard normal distribution. Now, $Z > 400$ means $\frac{Z - 107}{\sqrt{36045.84}} > \frac{400 - 107}{\sqrt{36045.84}} = 1.543$. Hence, the required probability is $1 - \Phi(1.54) = 1 - 0.9382 = 0.0618$.

(ii) The normal approximation is almost never a good approximation for a single observation, unless the underlying distribution is close to normal. Here, the underlying distribution, with 75% probability of 0, is far from normal.

☐

# 3.5 Recursions

Recursions are examined extensively in past life contingencies exams. First of all, let us consider recursions for level-benefit insurances. The recursion for a discrete whole life insurance is given by

$$
A_x = v q_x + v p_x A_{x+1}.
$$

The meaning behind this formula can be seen from the following diagram:

![img-17.jpeg](_assets/Chapter 3 Life Insurances/p122-i0-img-17.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 123 -->

110 Chapter 3 Life Insurances

- The insured could die during the first year (the interval from age $x$ to age $x + 1$) with probability $q_x$. A death benefit $1 would be made at year end. The APV at time 0 in this case is $vq_x$.
- The insured could survive the first year with probability $p_x$. At time 1 (i.e., age $x + 1$), the insured would still have a whole life policy with a value of $A_{x+1}$. The APV at time 0 in this case is $vp_xA_{x+1}$.

Using a similar reasoning, we can obtain recursions for an $n$-year term life insurance,

$$
A_{x:\overline{n}|}^1 = vq_x + vp_xA_{x+1:\overline{n-1}|}^{1},
$$

and for an $n$-year endowment insurance,

$$
A_{x:\overline{n}|} = vq_x + vp_xA_{x+1:\overline{n-1}|}.
$$

Recall that if the benefit is either 0 or 1, then $\operatorname{E}(Z^2)$ is just $\operatorname{E}(Z)$ evaluated at $2\delta$. Further, at $2\delta$, the one-period discount factor becomes $e^{-2\delta} = v^2$. Hence, we have the following recursions:

$$
\begin{aligned}
^2A_x &amp;= v^2q_x + v^2p_x(^2A_{x+1}) \\
^2A_{x:\overline{n}|}^1 &amp;= v^2q_x + v^2p_x\left(^2A_{x+1:\overline{n-1}|}^{1}\right) \\
^2A_{x:\overline{n}|} &amp;= v^2q_x + v^2p_x\left(^2A_{x+1:\overline{n-1}|}\right)
\end{aligned}
$$

For $m$thly insurances, each time step is $1/m$ of a year. We can modify the above recursions accordingly to obtain recursions for $m$thly insurances. For example, we have

$$
A_{x}^{(m)} = v^{\frac{1}{m}}\frac{1}{m}q_x + v^{\frac{1}{m}}\frac{1}{m}p_xA_{x+\frac{1}{m}}^{(m)}.
$$

---

**Example 3.14.**

For a whole life insurance of $1 on (41) with death benefit payable at the end of year of death, you are given:

(i) $i = 0.05$

(ii) $p_{40} = 0.9972$

(iii) $A_{41} - A_{40} = 0.00822$

(iv) $^2A_{41} - ^2A_{40} = 0.00433$

(v) $Z$ is the present value random variable for this insurance.

Calculate $\operatorname{Var}(Z)$.

**Solution:** First, we have

$$
\begin{aligned}
A_{40} &amp;= vq_{40} + vp_{40}A_{41} \\
\Rightarrow 0.00822 &amp;= A_{41} - \left(\frac{0.0028}{1.05} + \frac{0.9972}{1.05} \times A_{41}\right) \\
&amp;\Rightarrow A_{41} = 0.21650.
\end{aligned}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 124 -->

3.5 Recursions
111

Second, we have

$$
\begin{array}{l}
{}^2 A_{40} = v^2 q_{40} + v^2 p_{40} {}^2 A_{41} \\
\Rightarrow 0.00433 = {}^2 A_{41} - \left( \frac{0.0028}{1.05^2} + \frac{0.9972}{1.05^2} \times {}^2 A_{41} \right) \\
\Rightarrow {}^2 A_{41} = 0.07193.
\end{array}
$$

As a result,

$$
\operatorname{Var}(Z) = {}^2 A_{41} - (A_{41})^2 = 0.07193 - 0.21650^2 = 0.02505.
$$

Next, we focus on recursions for non-level benefit insurances. The recursion for an annually decreasing $n$-year term life insurance is given by

$$
(DA)_{\bar{x}:\overline{n}]}^1 = vnq_x + vp_x(DA)_{x+1:\overline{n-1}]}^1.
$$

To illustrate, let us consider an annually decreasing 5-year term life insurance. The benefit function for this insurance is as follows:

![img-18.jpeg](_assets/Chapter 3 Life Insurances/p124-i0-img-18.jpeg)

- The insured could die during the first year with probability $q_x$. A death benefit of $5 would be made at year end. The APV at time 0 in this case is $5vq_x$.
- The insured could survive the first year with probability $p_x$. At time 1 (i.e., age $x + 1$), the insured would still have an annually decreasing 4-year term life insurance with a value of $(DA)_{x+1:\overline{4}]}^1$. The APV at time 0 in this case is $vp_x(DA)_{x+1:\overline{4}]}^1$.
- Overall, we have the relation $(DA)_{\bar{x}:\overline{5}]}^1 = 5vq_x + vp_x(DA)_{x+1:\overline{4}]}^1$.

The recursion for an annually increasing $n$-year term life insurance is given by

$$
(IA)_{\bar{x}:\overline{n}]}^1 = vq_x + vp_x[(IA)_{x+1:\overline{n-1}]}^1 - A_{x+1:\overline{n-1}]}^1].
$$

To illustrate, let us consider an annually increasing 5-year term life insurance. The benefit function of this insurance is as follows:

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 125 -->

112 Chapter 3 Life Insurances

![img-19.jpeg](_assets/Chapter 3 Life Insurances/p125-i0-img-19.jpeg)

- The insured could die during the first year with probability $q_x$. A death benefit of $1 would be made at year end. The APV at time 0 in this case is $vq_x$.
- The insured could survive the first year with probability $p_x$. At time 1 (i.e., age $x + 1$), the insured would have an annually increasing 4-year term life insurance with a value of $(IA)_{x+1:\overline{4}]}^{1}$ plus a unit-benefit 4-year term life insurance with a value of $A_{x+1:\overline{4}]}^{1}$. The APV at time 0 in this case is $vp_x(A_{x+1:\overline{4}]}^{1} + (IA)_{x+1:\overline{4}]}^{1}$.
- Overall, we have the relation $(IA)_{x:\overline{5}]}^{1} = vq_x + vp_x[(IA)_{x+1:\overline{4}]}^{1} + A_{x+1:\overline{4}]}^{1}]$, which can be further simplified as

$$
(IA)_{x:\overline{5}]}^{1} = vp_x(IA)_{x+1:\overline{4}]}^{1} + A_{x:\overline{5}]}^{1}.
$$

By using a similar reasoning, we can obtain the following recursion for an annually increasing whole life insurance:

$$
(IA)_x = vq_x + vp_x[(IA)_{x+1} + A_{x+1}] = vp_x(IA)_{x+1} + A_x.
$$

The following table summarizes the recursions for various insurance policies:

|  Policy | Recursion  |
| --- | --- |
|  Level-benefit whole life | $A_x = vq_x + vp_x A_{x+1}$  |
|  Level-benefit $n$-year term life | $A_{x:n}^1 = vq_x + vp_x A_{x+1:n-1}^1$  |
|  Level-benefit $n$-year endowment | $A_{x:n} = vq_x + vp_x A_{x+1:n-1}$  |
|  Annually increasing whole life | $(IA)_x = vq_x + vp_x[(IA)_{x+1} + A_{x+1}]$  |
|  Annually increasing $n$-year term life | $(IA)_{x:n}^1 = vq_x + vp_x[(IA)_{x+1:n-1}^1 + A_{x+1:n-1}]$  |
|  Annually decreasing $n$-year term life | $(DA)_{x:n}^1 = vnq_x + vp_x(DA)_{x+1:n-1}$  |

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 126 -->

3.5 Recursions
113

Example 3.15. [Course 3 Fall 2000 #28]

A decreasing term life insurance on (80) pays $(20 - k)$ at the end of the year of death if (80) dies in year $k + 1$ for $k = 0,1,2,\ldots ,19$. You are given:

(i) $i = 0.06$

(ii) For a certain mortality table with $q_{80} = 0.2$, the single benefit premium for this insurance is 13.

(iii) For this same mortality table except that $q_{80} = 0.1$, the single benefit premium is $P$. Calculate $P$.

(A) 11.1
(B) 11.4
(C) 11.7
(D) 12.0
(E) 12.3

Solution: Note that the single benefit premium is the same thing as the actuarial present value.

From Statement (ii), we know that $(DA)_{80:201}^{1} = 13$ for the original table. What we need to do is to find out how this APV is changed if we change $q_{80}$ from 0.2 to 0.1 (other things equal). There is no information given for a direct calculation, so we use the only other thing we know about decreasing insurances: the recursion relation $(DA)_{80:201}^{1} = 20vq_{80} + vp_{80}(DA)_{81:191}^{1}$.

Note that the term $(DA)_{81:191}^{1}$ is not affected by the change in $q_{80}$. We will use the recursion for both the original and changed tables.

For the original table, we have

$$
\begin{array}{l}
(D A) _ {8 0: 2 0 1} ^ {1} = 2 0 v q _ {8 0} + v p _ {8 0} (D A) _ {8 1: 1 9 1} ^ {1} \\
1 3 = 2 0 \times \frac {0 . 2}{1 . 0 6} + \frac {0 . 8}{1 . 0 6} (D A) _ {8 1: 1 9 1} ^ {1}.
\end{array}
$$

This gives $(DA)_{81:191}^{1} = 12.225$.

For the changed table, the value of $(DA)_{81:191}^{1}$ is unchanged. What did change was $q_{80}$. Now we re-state the recursion, but make the change $q_{80} = 0.1$. This gives

$$
(D A) _ {8 0: 2 0 1} ^ {1} = 2 0 v q _ {8 0} + v p _ {8 0} (D A) _ {8 1: 1 9 1} ^ {1} = 2 0 \times \frac {0 . 1}{1 . 0 6} + \frac {0 . 9}{1 . 0 6} \times 1 2. 2 2 5 = 1 2. 2 6 7.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 127 -->

114 Chapter 3 Life Insurances

# 3.6 Relating Continuous, Discrete and *m*thly Insurances

We can relate continuous, discrete and *m*thly insurances by using a simple adjustment factor. To apply the adjustment factor, the following criteria must be satisfied:

1. There is no endowment component (i.e., survival benefit) in the policy.
2. The benefit within each year is non-varying.

There are two methods of adjustment.

- Using the uniform distribution of death (UDD) assumption, the APV of an *m*thly insurance can be obtained by multiplying the corresponding discrete (annual) insurance with the adjustment factor $i / i^{(m)}$. [Recall that $i^{(m)} = m[(1 + i)^{1/m} - 1]$.]

- Using the accelerated claims approach, the APV of an *m*thly insurance can be obtained by multiplying the corresponding discrete (annual) insurance with the adjustment factor $(1 + i)^{\frac{m - 1}{2m}}$.

This leads to the following collection of equations.

|  Relating *m*thly and discrete (annual) insurances  |   |   |
| --- | --- | --- |
|  Policy | UDD | Accelerated Claims  |
|  Level-benefit whole life | $A_{x}^{(m)} = \frac{i}{i^{(m)}} A_{x}$ | $A_{x}^{(m)} = (1 + i)^{\frac{m - 1}{2m}} A_{x}$  |
|  Level-benefit $n$-year term life | $A_{x:\overline{m}}^{1(m)} = \frac{i}{i^{(m)}} A_{x:\overline{m}}^{1}$ | $A_{x:\overline{m}}^{1(m)} = (1 + i)^{\frac{m - 1}{2m}} A_{x:\overline{m}}^{1}$  |
|  Annually increasing whole life | $(IA^{(m)})_{x} = \frac{i}{i^{(m)}}(IA)_{x}$ | $(IA^{(m)})_{x} = (1 + i)^{\frac{m - 1}{2m}}(IA)_{x}$  |
|  Annually decreasing $n$-year term | $(IA^{(m)})_{x:\overline{m}}^{1} = \frac{i}{i^{(m)}}(IA)_{x:\overline{m}}^{1}$ | $(IA^{(m)})_{x:\overline{m}}^{1} = (1 + i)^{\frac{m - 1}{2m}}(IA)_{x:\overline{m}}^{1}$  |

When $m \to \infty, i / i^{(m)} \to i / \delta, (1 + i)^{\frac{m - 1}{2m}} \to (1 + i)^{1/2}$, and an *m*thly insurance becomes a continuous insurance. Hence, we have the following for continuous insurances:

- Using the UDD assumption, the APV of a continuous insurance can be obtained by multiplying the corresponding discrete (annual) insurance with the adjustment factor $i / \delta$.

- Using the accelerated claims approach, the APV of a continuous insurance can be obtained by multiplying the corresponding discrete (annual) insurance with the adjustment factor $(1 + i)^{1/2}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 128 -->

3.6 Relating Continuous, Discrete and mthly Insurances
115

This leads to the following collection of equations.

**Relating continuous and discrete (annual) insurances**

|  Policy | UDD | Accelerated Claims  |
| --- | --- | --- |
|  Level-benefit whole life | $$\bar{A}_x = \frac{i}{\delta} A_x$$ | $$\bar{A}_x = (1 + i)^{1/2} A_x$$  |
|  Level-benefit $n$-year term life | $$\bar{A}_{x:n}^1 = \frac{i}{\delta} A_{x:n}^1$$ | $$\bar{A}_{x:n}^1 = (1 + i)^{1/2} A_{x:n}^1$$  |
|  Annually increasing whole life | $$(I\bar{A})_x = \frac{i}{\delta} (IA)_x$$ | $$(I\bar{A})_x = (1 + i)^{1/2} (IA)_x$$  |
|  Annually decreasing $n$-year term | $$(I\bar{A})_{\frac{1}{x}:n}^1 = \frac{i}{\delta} (IA)_{\frac{1}{x}:n}^1$$ | $$(I\bar{A})_{\frac{1}{x}:n}^1 = (1 + i)^{1/2} (IA)_{\frac{1}{x}:n}^1$$  |

It is important to know that the adjustment factors are *not* applicable to any insurance with an endowment component. For example, $$\bar{A}_{x:n} \neq \frac{i}{\delta} A_{x:n}$$ under UDD. We can find $$\bar{A}_{x:n}$$ in two steps as follows:

$$
\begin{aligned}
\bar{A}_{x:n} &amp;= \bar{A}_{x:n}^1 + A_{x:n} \\
&amp;= \frac{i}{\delta} A_{x:n}^1 + A_{x:n} \quad \text{(under UDD)}.
\end{aligned}
$$

Similarly, we find $$(I\bar{A})_{\frac{1}{x}:n}^1$$ as follows:

$$
\begin{aligned}
(I\bar{A})_{\frac{1}{x}:n}^1 &amp;= (I\bar{A})_{\frac{1}{x}:n}^1 + n A_{x:n} \\
&amp;= \frac{i}{\delta} (IA)_{\frac{1}{x}:n}^1 + n A_{x:n} \quad \text{(under UDD)}.
\end{aligned}
$$

**Example 3.16.** You are given:

(i) $$i = 0.01$$
(ii) $$q_x = 0.05$$
(iii) $$q_{x+1} = 0.08$$

Calculate $$\bar{A}_{x:n}$$, assuming uniform distribution of deaths for fractional ages.

**Solution:** This is an endowment insurance, so we need to split it into two components (term life and pure endowment) before we can apply the adjustment factor. We have

$$
\begin{aligned}
\bar{A}_{x:n} &amp;= \bar{A}_{x:n}^1 + A_{x:n} \\
&amp;= \frac{i}{\delta} A_{x:n}^1 + A_{x:n} \quad \text{(under UDD)}.
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 129 -->

116 Chapter 3 Life Insurances

First,

$$
\begin{array}{l}
A_{x:\overline{2|}}^{1} = v q_{x} + v^{2} p_{x} q_{x+1} \\
= \frac{1}{1.01} \times 0.05 + \frac{1}{1.01^{2}} \times 0.95 \times 0.08 \\
= 0.12400745.
\end{array}
$$

Second,

$$
\begin{array}{l}
A_{x:\overline{2|}}^{1} = v^{2} p_{x} \\
= \frac{1}{1.01^{2}} \times 0.95 \times 0.92 \\
= 0.856778747.
\end{array}
$$

Third, $\delta = \ln(1 + i) = 0.009950331$.

Substituting, we obtain $\bar{A}_{x:\overline{2|}} = 0.981405$.

□

## 3.7 Useful Shortcuts

### Constant Force of Mortality

If the force of mortality is constant beyond age $x$, then $\bar{A}_x = \frac{\mu}{\mu + \delta}$ and ${}_{n}E_{x} = e^{-(\mu + \delta)n}$.

We suggest that you remember the formula for $\bar{A}_x$ only. Formulas for other APVs can be derived straightforwardly without using integration. For example,

$$
{}_{n|\bar{A}_{x}} = v^{n} {}_{n}p_{x}\bar{A}_{x+n} = e^{-\delta n}e^{-\mu n}\frac{\mu}{\mu + \delta} = \frac{\mu e^{-(\delta + \mu)n}}{\mu + \delta}
$$

and

$$
\bar{A}_{x:\overline{n}|}^{1} = \bar{A}_{x} - {}_{n|\bar{A}_{x}} = \frac{\mu}{\mu + \delta}\left(1 - e^{-(\delta + \mu)n}\right).
$$

### De Moivre’s Law

If $l_x = \omega - x$ or equivalently $\mu_x = \frac{1}{\omega - x}$ for $0 \leq x < \omega$, then $\bar{A}_x = \frac{1}{\omega - x} \bar{a}_{\overline{\omega - x}|}$ and ${}_{n}E_{x} = \left(1 - \frac{n}{\omega - x}\right) v^{n}$.

Similarly, $A_{x} = \frac{1}{\omega - x} a_{\overline{\omega - x}|}$. Also, for $n \leq \omega - x$, $\bar{A}_{x:\overline{n}|}^{1} = \frac{1}{\omega - x} \bar{a}_{\overline{n}|}$, and if $n$ is an integer, $A_{x:\overline{n}|}^{1} = \frac{1}{\omega - x} a_{\overline{n}|}$.

© ACTEX Learning

©AM-L Study Manual 2022



<!-- page 130 -->

3.7 Useful Shortcuts
117

# The Exam Life Table

Questions in Exam FAM-L (and LTAM) are often based on the Standard Ultimate Life Table. It is therefore important to know how to use the table efficiently. Below we have reproduced a portion of the Standard Ultimate Life Table. The actual table has more columns and gives more information, but this portion is all we need for now. The table assumes an interest rate of 5%.

|  x | l_{x} | q_{x} | A_{x} | ^{2}A_{x} | A_{x}:$\overline{10}$ | A_{x}:$\overline{30}$ | 10E_{x}  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  65 | 94,579.7 | 0.005915 | 0.35477 | 0.15420 | 0.62650 | 0.43371 | 0.55305  |
|  66 | 94,020.3 | 0.006619 | 0.36878 | 0.16507 | 0.62797 | 0.43990 | 0.54609  |
|  67 | 93,398.1 | 0.007409 | 0.38313 | 0.17654 | 0.62961 | 0.44667 | 0.53836  |
|  68 | 92,706.1 | 0.008297 | 0.39783 | 0.18862 | 0.63145 | 0.45408 | 0.52981  |
|  69 | 91,936.9 | 0.009294 | 0.41285 | 0.20133 | 0.63349 | 0.46215 | 0.52036  |
|  70 | 91,082.4 | 0.010413 | 0.42818 | 0.21467 | 0.63576 | 0.47091 | 0.50994  |

The APVs for whole life insurances, endowment insurances for $n = 10$ and 20, and pure endowment insurances for $n = 5$, 10 and 20 are provided in the table. However, the APVs for term life, endowment and pure endowment insurances for other $n$ are not given. We now illustrate how they can be calculated. As an example, we consider $A_{65:\overline{3}}^1$.

In principle, we can calculate $A_{65:\overline{3}}^1$ by using a summation-type formula:

$$
\begin{array}{l}
A_{65:\overline{3}}^1 = \sum_{k=0}^{2} v^{k+1} {}_{k}p_{65}q_{65+k} \\
= v q_{65} + v^2 p_{65} q_{66} + v^3 {}_{2}p_{65} q_{67}.
\end{array}
$$

We are given the values of $q_x$ that we need. The necessary values of ${}_k p_x$ are $p_{65} = 1 - q_{65} = 1 - 0.005915 = 0.994085$, and ${}_2 p_{65} = p_{65} p_{66} = 0.994085(1 - 0.006619) = 0.987505$. This gives

$$
A_{65:\overline{3}}^1 = \frac{0.005915}{1.05} + \frac{0.994085 \times 0.006619}{1.05^2} + \frac{0.987505 \times 0.007409}{1.05^3} = 0.017922.
$$

The use of a summation-type formula is usually slow. To obtain the answer more quickly, we can make use of the relationship

$$
A_{65:\overline{3}}^1 = A_{65} - {}_{3} A_{65} = A_{65} - v^3 {}_{3}p_{65} A_{68}.
$$

From the table, we have ${}_3 p_{65} = \frac{l_{68}}{l_{65}} = \frac{92706.1}{94579.7} = 0.98019025$. Hence,

$$
A_{65:\overline{3}}^1 = 0.35477 - \frac{0.98019025}{1.05^3} \times 0.39783 = 0.017917.
$$

The short term for this insurance allows us to compute the APV in two ways. If the term had been 10 or 20, we can make use of the APVs of endowment and pure endowment. For example,

$$
A_{65:\overline{10}}^1 = A_{65:\overline{10}} - {}_{10}E_{65} = 0.62650 - 0.55305 = 0.07345.
$$

Alternatively,

$$
A_{65:\overline{10}}^1 = A_{65} - {}_{10}E_{65} A_{75} = 0.35477 - 0.55305 \times 0.50868 = 0.07344.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 131 -->

118 Chapter 3 Life Insurances

To calculate the APV of an endowment insurance with the Standard Ultimate Life Table, we calculate separately the APV of the term life insurance component and the APV for the pure endowment component. For example,

$$ A_{65:\overline{3}} = A_{65:\overline{3}}^1 + A_{65:\overline{3}}^1 = A_{65:\overline{3}}^3 + v^3_3p_{65} = 0.017917 + \frac{0.98019025}{1.05^3} = 0.86464. $$

The $^2A_x$ column can be used to compute variances. Let $Z$ be the present value random variable for a 10-year term insurance issued to a life aged 65. Then

$$ \operatorname{Var}(Z) = {}^2A_{65:\overline{10}}^1 - \left(A_{65:\overline{10}}^1\right)^2 = {}^2A_{65:\overline{10}}^3 - 0.07345^2. $$

To find $^2A_{65:\overline{10}}^1$, we use

$$ {}^2A_{65:\overline{10}}^1 = {}^2A_{65} - \frac{2}{10}E_{65}^2A_{75} $$
$$ = {}^2A_{65} - v^{10}_{10}E_{65}^2A_{75} $$
$$ = 0.15420 - \frac{0.55305}{1.05^{10}} \times 0.29079 $$
$$ = 0.05547. $$

Finally, we obtain $\operatorname{Var}(Z) = 0.05008$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 132 -->

3.8 Exercise 3
119

# 3.8 Exercise 3

1. ☑ You are given:
(i) $l_{x} = 95 - x$ for $0 \leq x < 95$
(ii) $\delta = 0.05$
Find $\bar{A}_{30}$.

2. ☑ You are given:
(i) $\mu_{x} = 0.06$ for all $x \geq 0$
(ii) $\delta = 0.08$
(iii) $Z^{*}$ is the present value random variable for a whole life insurance of $1,000 on (25)$.
Find $\operatorname{Var}(Z^{*})$.

3. ☑ You are given:
(i) $\mu_{x} = \frac{1}{100 - x}$ for $0 \leq x < 100$
(ii) $\delta = 0.06$
Find $\tilde{A}_{20:30}^{1}$.

4. ☑ You are given:
(i) $\mu_{x} = \frac{1}{110 - x}$ for $0 \leq x < 110$
(ii) $\delta = 0.05$
Find $_{10}\tilde{A}_{20}$.

5. ☑ Using the Standard Ultimate Life Table with $i = 0.05$, find $A_{50:13}$.

6. ☑ Assume that deaths are uniformly distributed over each year of age.
Using the Standard Ultimate Life Table with $i = 0.05$, find $A_{40:30}^{(4)}$.

7. ☑ You are given:
(i) $p_{x} = 0.95$ for $x = 50,51,52$
(ii) $i = 0.05$
Find $A_{50:31}^{1}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 133 -->

120 Chapter 3 Life Insurances

8. You are given:
(i) $A_{60} = 0.630$
(ii) $p_{60} = p_{61} = 0.9$
(iii) $i = 0.05$

Find $A_{62}$.

9. For a special whole life insurance policy on (20), you are given:
(i) The death benefit is payable at the moment of death.
(ii) The death benefit is $1000e^{0.02t}$ if death occurs at time $t$ from now.
(iii) $\mu_{x} = 0.06$ for all $x \geq 0$.
(iv) $\delta = 0.06$

Find the variance of the present value random variable for this insurance.

10. You are given:
(i) $(DA)_{40:10}^{1} = 5.8$
(ii) $p_{40} = 0.9$
(iii) $i = 0.05$

Find $(DA)_{41:8}^{1}$.

11. You are given:
(i) $\delta_t = \left\{ \begin{array}{ll} 0.03, &amp; 0 \leq t \leq 10 \\ 0.06, &amp; t > 10 \end{array} \right.$
(ii) $\mu_{x + t} = \left\{ \begin{array}{ll} 0.05, &amp; 0 \leq t \leq 10 \\ 0.07, &amp; t > 10 \end{array} \right.$

Find $1000A_{x}$.

12. You are given:
(i) $A_{60} = 0.585$
(ii) $A_{61} = 0.605$
(iii) $q_{60} = q_{61}$
(iv) $i = 0.05$

Find $A_{62}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 134 -->

3.8 Exercise 3
121

13. You are given:
(i) $\mu_{x} = \mu$ for all $x\geq 0$
(ii) The force of interest is constant.
(iii) $\dot{e}_x = 25$
(iv) $\bar{A}_x = 0.4$

Find $\bar{A}_{x:\overline{101}}$

14. (2002 Nov #39) For a whole life insurance of 1 on $(x)$, you are given:
(i) The force of mortality is $\mu_{x + t}$.
(ii) The benefits are payable at the moment of death.
(iii) $\delta = 0.06$
(iv) $\bar{A}_x = 0.60$

Calculate the revised actuarial present value of this insurance assuming $\mu_{x + t}$ is increased by 0.03 for all $t$ and $\delta$ is decreased by 0.03.

(A) 0.5
(B) 0.6
(C) 0.7
(D) 0.8
(E) 0.9

15. (2004 Nov #1) For a special whole life insurance on $(x)$ payable at the moment of death, you are given:
(i) $\mu_{x + t} = 0.05$
(ii) $\delta = 0.08$
(iii) The death benefit at time $t$ is $b_{t} = e^{0.06t}, t > 0$.
(iv) $Z$ is the present value random variable for this insurance at issue.

Calculate $\operatorname{Var}(Z)$.

(A) 0.038
(B) 0.041
(C) 0.043
(D) 0.045
(E) 0.048

16. (CAS Fall 2003 #7) You are given:
(i) $i = 5\%$
(ii) The force of mortality is constant.
(iii) $\dot{e}_x = 16$

Calculate $20\frac{i}{2}\bar{A}_x$.

(A) Less than 0.050
(B) At least 0.050, but less than 0.075
(C) At least 0.075, but less than 0.100
(D) At least 0.100, but less than 0.125
(E) At least 0.125

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 135 -->

122 Chapter 3 Life Insurances

17. ☑ (2003 Nov #2) For a whole life insurance of 1000 on $(x)$ with benefits payable at the moment of death:

(i) $\delta_t = \left\{ \begin{array}{ll} 0.04, &amp; 0 < t \leq 10 \\ 0.05, &amp; t > 10 \end{array} \right.$

(ii) $\mu_{x + t} = \left\{ \begin{array}{ll} 0.06, &amp; 0 < t \leq 10 \\ 0.07, &amp; t > 10 \end{array} \right.$

Calculate the actuarial present value of this insurance.

(A) 379
(B) 411
(C) 444
(D) 519
(E) 594

18. ☑ (2004 Nov #2) For a group of individuals all age $x$, you are given:

(i) $25\%$ are smokers $(s); 75\%$ are nonsmokers $(ns)$.

(ii) $\begin{array}{c|c|c} k &amp; q_{x+k}^{s} &amp; q_{x+k}^{ns} \\ \hline 0 &amp; 0.10 &amp; 0.05 \\ 1 &amp; 0.20 &amp; 0.10 \\ 2 &amp; 0.30 &amp; 0.15 \end{array}$

(iii) $i = 0.02$

Calculate $10,000A_{x,\overline{2}}^1$ for an individual chosen at random from this group.

(A) 1690
(B) 1710
(C) 1730
(D) 1750
(E) 1770

19. ☑ (2004 Nov #37) $Z$ is the present value random variable for a 15-year pure endowment of 1 on $(x)$:

(i) The force of mortality is constant over the 15-year period.

(ii) $v = 0.9$

(iii) $\operatorname{Var}(Z) = 0.065\mathrm{E}(Z)$

Calculate $q_x$.

(A) 0.020
(B) 0.025
(C) 0.030
(D) 0.035
(E) 0.040

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 136 -->

3.8 Exercise 3
123

20. (2001 May #34) Lee, age 63, considers the purchase of a single premium whole life insurance of 10,000 with death benefit payable at the end of the year of death. The company calculates benefit premiums using:

(i) Mortality based on the Illustrative Life Table,
(ii) $i = 0.05$

The company calculates contract premiums as 112% of benefit premiums.

The single contract premium at age 63 is 5233. Lee decides to delay the purchase for two years and invests the 5233.

Calculate the minimum annual rate of return that the investment must earn to accumulate to an amount equal to the single contract premium at age 65.

(A) 0.030
(B) 0.035
(C) 0.040
(D) 0.045
(E) 0.050

21. (2002 Nov #40) A maintenance contract on a hotel promises to replace burned out lightbulbs at the end of each year for three years. The hotel has 10,000 light bulbs. The lightbulbs are all new. If a replacement bulb burns out, it too will be replaced with a new bulb.

You are given:

(i) For new light bulbs, $q_0 = 0.10, q_1 = 0.30$ and $q_2 = 0.50$.
(ii) Each light bulb costs 1.
(iii) $i = 0.05$

Calculate the actuarial present value of the contract.

(A) 6700
(B) 7000
(C) 7300
(D) 7600
(E) 8000

22. (Modified from CAS Nov 2003 #2) For a special fully discrete life insurance on (45), you are given:

(i) $i = 0.05$
(ii) Mortality follows the Standard Ultimate Life Table.
(iii) The death benefit is 1000 until age 65, and 500 thereafter.
(iv) Net premiums of 12.51 are payable at the beginning of each year for 20 years.

Calculate the actuarial present value of the benefit payment.

(A) Less than 100
(B) At least 100, but less than 150
(C) At least 150, but less than 200
(D) At least 200, but less than 250
(E) At least 250

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 137 -->

124 Chapter 3 Life Insurances

23. ☑ (2003 Nov #10) For a sequence, $u(k)$ is defined by the following recursion formula

$$
u(k) = \alpha(k) + \beta(k) \times u(k-1) \text{ for } k = 1, 2, 3, \dots
$$

(i) $\alpha(k) = -\frac{q_{k-1}}{p_{k-1}}$
(ii) $\beta(k) = \frac{1 + i}{p_{k-1}}$
(iii) $u(70) = 1.0$

Which of the following is equal to $u(40)$?

(A) $A_{30}$
(B) $A_{40}$
(C) $A_{40:\overline{30}]}$
(D) $A_{40:\overline{30}]}$
(E) $A_{40:\overline{30}]}$

24. ☑ (2000 May #36) A new insurance salesperson has 10 friends, each of whom is considering buying a policy.

(i) Each policy is a whole life insurance of 1000, payable at the end of the year of death.
(ii) The friends are all age 22 and make their purchase decisions independently.
(iii) Each friend has a probability of 0.10 of buying a policy.
(iv) The 10 future lifetimes are independent.
(v) $S$ is the random variable for the present value at issue of the total payments to those who purchase the insurance.
(vi) Mortality follows the Illustrative Life Table.
(vii) $i = 0.06$

Calculate the variance of $S$.

(A) 9,200
(B) 10,800
(C) 12,300
(D) 13,800
(E) 15,400

25. ☑ (2005 May #7) $Z$ is the present-value random variable for a whole life insurance of $b$ payable at the moment of death of $(x)$. You are given:

(i) $\delta = 0.04$
(ii) $\mu_{x + t} = 0.02, t \geq 0$
(iii) The single benefit premium for this insurance is equal to $\operatorname{Var}(Z)$.

Calculate $b$.

(A) 2.75
(B) 3.00
(C) 3.25
(D) 3.50
(E) 3.75

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 138 -->

3.8 Exercise 3
125

26. ☑ (2005 May #15) For an increasing 10-year term insurance, you are given:

(i) $b_{k+1} = 100,000(1 + k), k = 0,1,\ldots,9$
(ii) Benefits are payable at the end of the year of death.
(iii) Mortality follows the Illustrative Life Table.
(iv) $i = 0.06$
(v) The single benefit premium for this insurance on (41) is 16,736.

Calculate the single benefit premium for this insurance on (40).

(A) 12,700
(B) 13,600
(C) 14,500
(D) 15,500
(E) 16,300

27. ☑ (2005 May #38) A group of 1000 lives each age 30 sets up a fund to pay 1000 at the end of the first year for each member who dies in the first year, and 500 at the end of the second year for each member who dies in the second year. Each member pays into the fund an amount equal to the single benefit premium for a special 2-year term insurance, with:

(i) Benefits:

|  k | b_{k+1}  |
| --- | --- |
|  0 | 1,000  |
|  1 | 500  |

(ii) Mortality follows the Illustrative Life Table.
(iii) $i = 0.06$

The actual experience of the fund is as follows:

|  k | Interest Rate Earned | Number of Deaths  |
| --- | --- | --- |
|  0 | 0.070 | 1  |
|  1 | 0.069 | 1  |

Calculate the difference, at the end of the second year, between the expected size of the fund as projected at time 0 and the actual fund.

(A) 840
(B) 870
(C) 900
(D) 930
(E) 960

28. ☑ For a special 10-year term insurance on $(x)$, you are given:

(i) $Z$ is the present value random variable for this insurance.
(ii) Death benefits are paid at the moment of death.
(iii) $\mu_{x + t} = 0.02, t \geq 0$
(iv) $\delta = 0.08$
(v) $b_{t} = e^{0.03t}$

Calculate $\operatorname{Var}(Z)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 139 -->

126 Chapter 3 Life Insurances

29. ☑ (2005 Nov #25) For a special 3-year term insurance on $(x)$, you are given:

(i) $Z$ is the present value random variable for this insurance.

(ii) $q_{x+k} = 0.02(k+1), k = 0,1,2$

(iii) The following benefits are payable at the end of the year of death:

|  $k$ | $b_{k+1}$  |
| --- | --- |
|  0 | 300  |
|  1 | 350  |
|  2 | 400  |

(iv) $i = 0.06$

Calculate $\operatorname{Var}(Z)$.

(A) 9,600
(B) 10,000
(C) 10,400
(D) 10,800
(E) 11,200

30. ☑ (MLC Sample #286) You are given:

(i) The force of mortality follows Gompertz’s law with $B = 0.000005$ and $c = 1.2$.

(ii) The annual effective rate of interest is $3\%$.

Calculate $A_{50: \mathbb{I}}^{1}$.

(A) 0.1024
(B) 0.1018
(C) 0.1009
(D) 0.1000
(E) 0.0994

31. ☑ You are given:

(i) $X$ is the present value random variable for a fully continuous 35-year term insurance of 7 on (35).

(ii) $Y$ is the present value random variable for a 25-year deferred, 10-year fully continuous term insurance of 4 on the same life.

(iii) $\operatorname{E}(X) = 2.80$ and $\operatorname{E}(Y) = 0.12$

(iv) $\operatorname{Var}(X) = 5.76$ and $\operatorname{Var}(Y) = 0.1$

Calculate $\operatorname{Var}(X + Y)$.

32. ☑ You are given:

(i) $i = 0.10$

(ii) $q_x = 0.04$ and $q_{x+1} = 0.08$

(iii) Deaths are uniformly distributed over each year of age.

Calculate $A_{x:\mathbb{I}}^{1(12)}$.

(A) 0.104
(B) 0.108
(C) 0.1112
(D) 0.115
(E) 0.119

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 140 -->

3.8 Exercise 3
127

33. You are given:

(i) Deaths are uniformly distributed over each year of age.
(ii) $i = 0.12$
(iii) $q_{x} = 0.1$ and $q_{x + 1} = 0.2$
(a) Calculate $\tilde{A}_{x:\overline{3}}$.
(b) Calculate $A_{x:\overline{3}}^{(3)}$.
(c) Let $Z = \begin{cases} v^{K_x^{(3)} + 1/3} &amp; T_x < 2 \\ v^2 &amp; T_x \geq 2 \end{cases}$. Calculate the standard deviation of $Z$.

34. An engineering firm installs a tunnel-surrounded steam pipe system on the campus of ACTEX University and guarantees it for 10 years against a major failure. In the event of failure during this period the contract calls for a 2 million dollar payment to the university. Let $T$ denote the time after installation until a major failure occurs in the system. You are given.

(i) $\delta = 0.05$
(ii) The conditional probability of failure in $(t, t + \Delta t)$ given the survival at time $t$ (for small $\Delta t$) is proportional to $\frac{\Delta t}{60 - t}$, for $0 < t < 60$.
(iii) $\operatorname{E}(T) = 20$

Let $Z$ denote the random present value of the possible guarantee payment.

(a) Derive the survival function of $T$.
(b) Calculate the probability that $Z$ is zero.
(c) Calculate the expected present value of the guarantee.
(d) Calculate the $81^{\mathrm{st}}$ percentile of $Z$.

35. The following table gives the survival probabilities of a certain population:

|  t | 0 | 1 | 2 | 3 | 4 | 5 | 6  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  p_{x+t} | 0.8 | 0.9 | 0.95 | 0.96 | 0.95 | 0.95 | 0.9  |

Assume $i = 4\%$.

(a) Calculate the actuarial present value of a term life insurance of $1 issued to (x), payable at the end of the first policy year if death occurs in the first policy year.
(b) Calculate the actuarial present value of a term life insurance of $3 issued to (x + 1), payable at the end of the third policy year if death occurs in the third policy year.
(c) Calculate the actuarial present value of an endowment insurance issued to $(x + 2)$, which pays $1 at the end of the year of death if deaths occur in the first two years, and $2 at the end of the second policy year if the life survives.
(d) Explain why your answer to part (c) is greater than your answer to part (b).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 141 -->

128 Chapter 3 Life Insurances

36. You are given:
$$
l_x = \sqrt{144 - x}
$$
for $0 \leq x \leq 144$.

(A) Derive an expression for $kp_x$ in terms of $x$ and $k$ for $k \leq 144 - x$.

(B) $A_{50: \mathbb{R}}^1$ at $i = 6\%$.

(C) $A_{50: \mathbb{R}}^1$ at $i = 6\%$.

37. Prove the following recursion formulas:

(a) $A_{x:\overline{n}}^1 = vq_x + vp_xA_{x+1:\overline{n-1}}^1$

(b) $A_{x:\overline{n}} = vq_x + vp_xA_{x+1:\overline{n-1}}^1$

(c) $(DA)_{x:\overline{n}}^1 = vq_x + vp_x(DA)_{x+1:\overline{n-1}}^1$

38. You are given the following select-and-ultimate life table:

|  x | l_{[x]} | l_{[x]+1} | l_{[x]+2} | l_{[x]+3} | l_{[x]+4} | x+4  |
| --- | --- | --- | --- | --- | --- | --- |
|  40 | 100,000 | 99,899 | 99,724 | 99,520 | 99,288 | 44  |
|  41 | 99,802 | 99,689 | 99,502 | 99,283 | 99,033 | 45  |
|  42 | 99,597 | 99,471 | 99,628 | 99,030 | 98,752 | 46  |
|  43 | 99,365 | 99,225 | 99,007 | 98,747 | 98,435 | 47  |
|  44 | 99,120 | 98,964 | 98,726 | 98,429 | 98,067 | 48  |

(a) State the select period.

(b) Calculate $_{4}p_{44}$.

(c) Calculate $_{3|2}q_{[40]+3}$.

(d) Assuming $i = 8\%$, calculate $(IA)_{[40]: \mathbb{R}}^1$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 142 -->

3.8 Exercise 3
129

39. You are given that $\mu_{x} = \mu$ for all $x\geq 0$.

(a) By considering the fact that $\bar{A}_x = \frac{\mu}{\mu + \delta}$ under the assumption above, prove the following:

(i) $n\bar{A}_x = \frac{\mu e^{-(\mu + \delta)n}}{\mu + \delta}$
(ii) $\bar{A}_{x:\overline{n} ]}^{1} = \frac{\mu\left(1 - e^{-(\mu + \delta)n}\right)}{\mu + \delta}$

(b) (i) Determine the value of $\bar{A}_x$ when $\delta = 0$. Verbally explain your answer.
(ii) Determine the value of $\bar{A}_{x:\overline{n} ]}^{1}$ when $\delta = 0$. Verbally explain your answer.
(iii) Determine the value of $\bar{A}_{x:\overline{n} ]}^{1}$ when $\mu = 0$. Verbally explain your answer.

(c) Using the results in part (a), or otherwise, find an expression for $\operatorname{Var}(Z)$, where $Z$ is the present value random variable for an $n$-year term life insurance on $(x)$ with a benefit of $1 payable at the moment of death, in terms of $\mu$, $\delta$ and $n$.

(You are not required to simplify the expression.)

40. You are given $i = 0.03$ and the following select-and ultimate table:

|  x | q_{[x]} | q_{[x]+1} | q_{[x+2]} | x+2  |
| --- | --- | --- | --- | --- |
|  65 | 0.01 | 0.04 | 0.07 | 67  |
|  66 | 0.03 | 0.06 | 0.09 | 68  |
|  67 | 0.05 | 0.08 | 0.12 | 69  |

(a) Calculate $I(66,1)$.
(b) Calculate $A_{[65]+1:\overline{3}]}^{1}$
(c) Explain verbally why $A_{[66]:\overline{3}]}^{1} < A_{[65]+1:\overline{3}]}^{1}$.

41. You are given $\delta = 0.05$, and that $l_{x} = 120 - x$ for $0 \leq x \leq 120$. Find the lower quartile, median and upper quartile of the following:

(a) the present value random variable for a fully continuous whole life insurance of 1 issued to a life age 40;
(b) the present value random variable for a fully continuous 50-year endowment insurance of 1 issued to a life age 40;
(c) the present value random variable for a fully continuous 50-year term insurance of 1 issued to a life age 40;
(d) the present value random variable for a fully continuous 50-year pure endowment of 1 issued to a life age 40.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 143 -->

130
Chapter 3 Life Insurances

# 3.9 Solutions to Exercise 3

1. From Statement (i), we know that mortality follows De Moivre’s law with $\omega = 95$. By the shortcut formula discussed in Section 3.7,

$$
\bar{A}_{30} = \frac{\bar{a}_{65}}{65} = \frac{1 - e^{-0.05 \times 65}}{65 \times 0.05} = 0.2958.
$$

Alternatively, $T_{30}$ is uniformly distributed over $[0,65)$. Hence, $f_{30}(t) = {}_t p_{30} \mu_{30 + t} = 1/65$, and

$$
\bar{A}_{30} = \int_{0}^{65} e^{-0.05t} \frac{1}{65} \, dt = -\frac{20}{65} \left[ e^{-0.05t} \right]_{0}^{65} = \frac{20(1 - e^{-3.25})}{65} = 0.2958.
$$

2. Let $Z$ be the present value random variable for a whole life insurance of $1 on (25)$.

$$
\operatorname{E}(Z) = \frac{\mu}{\mu + \delta} = \frac{0.06}{0.06 + 0.08} = \frac{3}{7}
$$

$$
\operatorname{E}(Z^2) = \frac{\mu}{\mu + 2\delta} = \frac{0.06}{0.06 + 0.16} = \frac{3}{11}
$$

$$
\operatorname{Var}(Z) = \frac{3}{11} - \left(\frac{3}{7}\right)^2 = 0.089054.
$$

Since $Z^* = 1000Z$, $\operatorname{Var}(Z^*) = 1000^2$, $\operatorname{Var}(Z) = 89054$.

3. Statement (i) implies mortality follows De Moivre’s law with $\omega = 100$. By the shortcut formula discussed in Section 3.7,

$$
\bar{A}_{20:\overline{30}}^1 = \frac{\bar{a}_{\overline{30}}}{100 - 20} = \frac{1 - e^{-0.06 \times 30}}{80 \times 0.06} = 0.1739.
$$

Alternatively, $T_{20}$ is uniformly distributed over $[0,80)$. Hence $f_{20}(t) = {}_t p_{20} \mu_{20 + t} = 1/80$ and

$$
\bar{A}_{20:\overline{30}}^1 = \int_{0}^{30} e^{-0.06t} \frac{1}{80} \, dt = -\frac{\left[ e^{-0.06t} \right]_{0}^{30}}{80 \times 0.06} = \frac{1}{4.8}(1 - e^{-1.8}) = 0.1739.
$$

4. Statement (i) implies mortality follows De Moivre’s law with $\omega = 110$. This means that $T_{20}$ is uniformly distributed over $[0,90)$. By the shortcut formula discussed in Section 3.7,

$$
{}_{10} \bar{A}_{20} = {}_1 0 E_{20} \bar{A}_{30} = \frac{8}{9} e^{-0.05 \times 10} \times \frac{\bar{a}_{\overline{30}}}{80} = \frac{8}{9} e^{-0.5} \times 0.24542 = 0.1323.
$$

Alternatively, $f_{20}(t) = {}_t p_{20} \mu_{20 + t} = 1/90$, and

$$
{}_{10} \bar{A}_{20} = \int_{10}^{90} e^{-0.05t} \frac{1}{90} \, dt = -\left. \frac{20}{90} e^{-0.05t} \right|_{10}^{90} = -\frac{20}{90}(e^{-4.5} - e^{-0.5}) = 0.1323.
$$

5. Note that $A_{50:\overline{12}}^1 = A_{50} - {}_{12} A_{50} = A_{50} - {}_{12} E_{50} A_{62}$.

From the Standard Ultimate Life Table, $A_{50} = 0.18931$, $A_{62} = 0.31495$,

$$
{}_{12} p_{50} = l_{62} / l_{50} = 95,940.6 / 98,576.4 = 0.9732614, {}_{12} E_{50} = \frac{0.9732614}{1.05^{12}} = 0.541948
$$

Hence, $A_{50:\overline{12}}^1 = 0.18931 - 0.541948 \times 0.31495 = 0.01862$.

Finally, $A_{50:\overline{12}} = 0.01862 + 0.541948 = 0.56057$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 144 -->

3.9 Solutions to Exercise 3
131

6. Note that

$$
A _ {4 0: \overline {{2 0}} ]} ^ {(4)} = A _ {4 0: \overline {{2 0}} ]} ^ {1 (4)} + A _ {4 0: \overline {{2 0}} ]} = A _ {4 0: \overline {{2 0}} ]} ^ {1 (4)} + _ {2 0} E _ {4 0} = \frac {i}{i ^ {(4)}} A _ {4 0: \overline {{2 0}} ]} ^ {1} + _ {2 0} E _ {4 0}.
$$

From the last column of the Standard Ultimate Life Table, we obtain

$$
{ } _ { 2 0 } E _ { 4 0 } = 0 . 3 6 6 6 3 ,
$$

and

$$
A _ {4 0: \overline {{2 0}} ]} ^ {1} = A _ {4 0: \overline {{2 0}} ]} - _ {2 0} E _ {4 0} = 0. 3 8 1 2 6 - 0. 3 6 6 6 3 = 0. 0 1 4 6 3.
$$

From the Interest Functions Table, we get  $\frac{i}{i^{(4)}} = 1.01856$ .

Hence,  $A_{40: \overline{20} ]}^{(4)} = 1.01856 \times 0.01463 + 0.36663 = 0.38153.$

7. Using a summation-type formula, we have

$$
\begin{array}{l} A _ {5 0: \overline {{3}} ]} ^ {1} = v q _ {5 0} + v ^ {2} p _ {5 0} q _ {5 1} + v ^ {3} p _ {5 0} p _ {5 1} q _ {5 2} \\ = \frac {0 . 0 5}{1 . 0 5} + \frac {0 . 9 5 \times 0 . 0 5}{1 . 0 5 ^ {2}} + \frac {0 . 9 5 \times 0 . 9 5 \times 0 . 0 5}{1 . 0 5 ^ {3}} \\ = 0. 1 2 9 7. \\ \end{array}
$$

8. Note that  $A_{60} = A_{60: \overline{2} ]}^{1} + _{2} A_{60} = A_{60: \overline{2} ]}^{1} + v^{2}_{2} p_{60} A_{62}$ . Therefore,

$$
0. 6 3 0 = \frac {0 . 1}{1 . 0 5} + \frac {0 . 9 \times 0 . 1}{1 . 0 5 ^ {2}} + \frac {0 . 9 ^ {2}}{1 . 0 5 ^ {2}} A _ {6 2},
$$

which gives  $A_{62} = 0.617$

9. The present value random variable is given by

$$
Z = 1 0 0 0 e ^ {0. 0 2 T _ {x}} e ^ {- 0. 0 6 T _ {x}} = 1 0 0 0 e ^ {- 0. 0 4 T _ {x}}.
$$

This is just the same as the present value random variable for standard whole life insurance with a level benefit of 1000 and a force of interest  $\delta = 0.04$ . Hence,  $\operatorname{Var}(Z)$  is given by

$$
\begin{array}{l} \operatorname {V a r} (Z) = 1 0 0 0 ^ {2} \left(^ {2} A _ {2 0} - A _ {2 0} ^ {2}\right) \\ = 1 0 0 0 ^ {2} \left(\frac {\mu}{\mu + 2 \delta} - \left(\frac {\mu}{\mu + \delta}\right) ^ {2}\right) \\ = 1 0 0 0 ^ {2} \left(\frac {0 . 0 6}{0 . 0 6 + 0 . 0 8} - \left(\frac {0 . 0 6}{0 . 0 6 + 0 . 0 4}\right) ^ {2}\right) \\ = 6 8 5 7 1. \\ \end{array}
$$

Alternatively, you may obtain the answer by calculating  $\operatorname{E}(Z)$  and  $\operatorname{E}(Z^2)$  with integration. But the alternative approach is much less efficient than using the shortcuts!

10. Using the recursion for an annually decreasing  $n$ -year term life insurance, we have

$$
\begin{array}{l} (D A) _ {4 0: \overline {{1 0}} ]} ^ {1} = 1 0 v q _ {4 0} + v p _ {4 0} (D A) _ {4 1: \overline {{9}} ]} ^ {1} \\ 5. 8 = 1 0 \times \frac {1}{1 . 0 5} \times 0. 1 + \frac {1}{1 . 0 5} \times 0. 9 \times (D A) _ {4 1: \overline {{9}} ]} ^ {1} \\ (D A) _ {4 1: \overline {{9}} ]} ^ {1} = 5. 6 5 5 6. \\ \end{array}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 145 -->

132
Chapter 3 Life Insurances

11. The force of mortality is a constant for $0 \leq t \leq 10$ and another constant for $t > 10$. We use

$$
\bar{A}_x = \bar{A}_{x:\overline{10|}}^1 + {}_{10|}\bar{A}_x = \bar{A}_{x:\overline{10|}}^1 + v^{10}_{10}p_x\bar{A}_{x+10}.
$$

For $t > 10$, $\mu_{x+t} = 0.07$ and $\delta_t = 0.06$. Hence,

$$
\bar{A}_{x+10} = \frac{0.07}{0.06 + 0.07} = \frac{7}{13}.
$$

For $0 \leq t \leq 10$, $\mu_t = 0.05$ and $\delta_t = 0.03$. Hence, $v^{10}_{10}p_x = e^{-0.03 \times 10}e^{-0.05 \times 10} = e^{-0.8} = 0.4493$, and

$$
\begin{array}{l}
\bar{A}_{x:\overline{10|}}^1 = \int_0^{10} e^{-0.03t}e^{-0.05t} 0.05 \, dt \\
= \frac{0.05}{0.08} \left(1 - e^{-0.08 \times 10}\right) = 0.3442.
\end{array}
$$

Finally,

$$
1000\bar{A}_x = 1000 \times \left(0.3442 + 0.4493 \times \frac{7}{13}\right) = 586.13.
$$

12. First, we need to find $q_{60}$. Using the recursion for whole life insurances, we have

$$
\begin{array}{l}
A_{60} = vq_{60} + vp_{60}A_{61} \\
0.585 = \frac{q_{60}}{1.05} + \frac{1 - q_{60}}{1.05} \times 0.605 \\
q_{60} = \frac{0.00925}{0.395} = 0.0234.
\end{array}
$$

Also, $q_{61} = q_{60} = 0.0234$. Using the recursion for whole life insurances again, we have

$$
\begin{array}{l}
A_{61} = vq_{61} + vp_{61}A_{62} \\
0.605 = \frac{0.0234}{1.05} + \frac{1 - 0.0234}{1.05} A_{62} \\
A_{62} = 0.627.
\end{array}
$$

13. Since $\mu_x = \mu$ for all $x \geq 0$, we have $\dot{e}_x = \frac{1}{\mu} = 25$. This gives $\mu = 0.04$. Also, we have

$$
A_x = \frac{\mu}{\mu + \delta} = \frac{0.04}{0.04 + \delta} = 0.4,
$$

which gives $\delta = 0.06$.

We then use $\bar{A}_{x:\overline{10|}} = \bar{A}_{x:\overline{10|}}^1 + A_{x:\overline{10|}}^1$.

First,

$$
A_{x:\overline{10|}}^1 = v^{10}_{10}p_x = e^{-\delta \times 10}e^{-\mu \times 10} = e^{-0.4}e^{-0.6} = 0.36788.
$$

Second,

$$
\bar{A}_{x:\overline{10|}}^1 = \bar{A}_x - {}_{10|}\bar{A}_x = \bar{A}_x - v^{10}_{10}p_x\bar{A}_{x+10}.
$$

When $\mu_x = \mu$ for all $x \geq 0$,

$$
\bar{A}_x = \bar{A}_{x+10} = \frac{\mu}{\mu + \delta}.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 146 -->

3.9 Solutions to Exercise 3
133

Hence,

$$
\bar{A}_{x:\overline{10|}}^1 = 0.4 - 0.36788 \times 0.4 = 0.25285.
$$

Finally, $\bar{A}_{x:\overline{10|}} = 0.25285 + 0.36788 = 0.62073$.

14. To solve this problem, you can look at the special case where the force of mortality is a constant $\mu$ for all ages. This is because if the result holds in general, it must hold for constant force. Under the *old* assumptions,

$$
\bar{A}_x = \frac{\mu}{\mu + \delta} = \frac{\mu}{\mu + 0.06} = 0.6,
$$

which gives $\mu = 0.09$. Under the *new* assumptions, $\mu = 0.09 + 0.03 = 0.12$ and $\delta = 0.06 - 0.03 = 0.03$. Hence, the revised APV is given by

$$
\bar{A}_x = \frac{0.12}{0.12 + 0.03} = 0.8.
$$

Hence, the answer is (D).

Now here comes the solution to the general case, which you should read after studying Chapter 4. Under the old assumptions,

$$
{}_t p_x = \exp\left(-\int_0^t \mu_{x+u} \, \mathrm{d}u\right)
$$

and

$$
\bar{a}_x = \int_0^\infty e^{-\delta t} {}_t p_x \, \mathrm{d}t = \frac{1 - \bar{A}_x}{\delta} = \frac{1 - 0.6}{0.06} = \frac{20}{3}.
$$

We use $*$ to denote functions evaluated under the new assumptions. Then

$$
{}_t p_x^* = \exp\left(-\int_0^t (\mu_{x+u} + 0.03) \, \mathrm{d}u\right) = e^{-0.03t} \exp\left(-\int_0^t \mu_{x+u} \, \mathrm{d}u\right) = e^{-0.03t} {}_t p_x,
$$

and

$$
\bar{a}_x^* = \int_0^\infty e^{-(\delta - 0.03)t} \left( {}_t p_x^* \right) \, \mathrm{d}t = \int_0^\infty e^{-\delta t + 0.03t} e^{-0.03t} {}_t p_x \, \mathrm{d}t = \int_0^\infty e^{-\delta t} {}_t p_x \, \mathrm{d}t = \bar{a}_x.
$$

Hence, $\bar{A}_x^* = 1 - (\delta^*)(\bar{a}_x^*) = 1 - 0.03 \times \frac{20}{3} = 0.8$.

15. The present value random variable for this special insurance is given by

$$
Z = b_{T_x} v^{T_x} = e^{0.06T_x} e^{-0.08T_x} = e^{-0.02T_x},
$$

which is the same as that for a standard whole life insurance with a level benefit of 1 and a force of interest $\delta = 0.02$. Using the shortcuts for constant force of mortality at all ages, we have

$$
\begin{aligned}
\operatorname{Var}(Z) &amp;= \frac{\mu}{\mu + 2\delta} - \left(\frac{\mu}{\mu + \delta}\right)^2 \\
&amp;= \frac{0.05}{0.05 + 2 \times 0.02} - \left(\frac{0.05}{0.05 + 0.02}\right)^2 \\
&amp;= \frac{5}{9} - \left(\frac{5}{7}\right)^2 = 0.045.
\end{aligned}
$$

Hence, the answer is (D).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 147 -->

134 Chapter 3 Life Insurances

16. We use the identity

$$
{ } _ { 2 0 | } \tilde { A } _ { x } = v ^ { 2 0 } { } _ { 2 0 } p _ { x } \tilde { A } _ { x + 2 0 } .
$$

First, we must find $\mu$. Since the force of mortality is constant, we have

$$
\dot {e} _ {x} = \frac {1}{\mu} = 16,
$$

which gives $\mu = 0.0625$. Second, $\delta = \ln (1.05) = 0.04879$. Finally,

$$
\begin{array}{l}
{ } _ { 2 0 | } \tilde { A } _ { x } = v ^ { 2 0 } { } _ { 2 0 } p _ { x } \tilde { A } _ { x + 2 0 } \\
= e ^ { - 2 0 \delta } e ^ { - 2 0 \mu } \frac { \mu } { \mu + \delta } \\
= e ^ { - 2 0 (0. 0 4 8 7 9 + 0. 0 6 2 5 ) } \frac { 0 . 0 6 2 5 } { 0 . 0 6 2 5 + 0 . 0 4 8 7 9 } \\
= 0. 0 6 0 6.
\end{array}
$$

Hence, the answer is (B).

17. The single benefit premium is $1000\tilde{A}_x$. If we write $\tilde{A}_x = \tilde{A}_{x:10}^1 + 10|\tilde{A}_x = \tilde{A}_{x:10}^1 + v^{10}{}_{10}p_x\tilde{A}_{x+10}$, then $\tilde{A}_{x:10}^1$ and $v^{10}{}_{10}p_x$ can be found using $\delta = 0.04$ and $\mu = 0.06$, while $\tilde{A}_{x+10}$ can be found using $\delta = 0.05$ and $\mu = 0.07$. We have

$$
\begin{array}{l}
\tilde {A} _ {x: 1 0} ^ {1} = \int_ {0} ^ {1 0} e ^ {- 0. 0 4 t} e ^ {- 0. 0 6 t} 0. 0 6 d t = \left. \frac {- 0 . 0 6}{0 . 1} e ^ {- 0. 1 t} \right| _ {0} ^ {1 0} = 0. 6 (1 - e ^ {- 1}) = 0. 3 7 9 2 7, \\
v ^ {1 0} _ {1 0} p _ {x} = e ^ {- 0. 0 4 \times 1 0} e ^ {- 0. 0 6 \times 1 0} = e ^ {- 1},
\end{array}
$$

and

$$
\tilde {A} _ {x + 1 0} = \frac {0 . 0 7}{0 . 0 7 + 0 . 0 5} = \frac {7}{1 2} \text{ (using } \delta = 0. 0 5 \text{ and } \mu = 0. 0 7\text{).}
$$

Finally, the single benefit premium is given by

$$
1 0 0 0 \tilde {A} _ {x} = 1 0 0 0 \left(0. 3 7 9 2 7 + e ^ {- 1} \frac {7}{1 2}\right) = 5 9 3. 8 7.
$$

Hence, the answer is (E).

18. We call this a mixture problem: $25\%$ are smokers $(s)$, while $75\%$ are nonsmokers $(ns)$. Let $Z$ be the present value random variable for a unit-benefit 2-year term insurance.

$$
\begin{array}{l}
\operatorname {E} (Z \mid s) = v q _ {x} ^ {s} + v ^ {2} p _ {x} ^ {s} q _ {x + 1} ^ {s} = \frac {0 . 1}{1 . 0 2} + \frac {0 . 9 \times 0 . 2}{1 . 0 2 ^ {2}} = 0. 2 7 1 0. \\
\operatorname {E} (Z \mid n s) = v q _ {x} ^ {n s} + v ^ {2} p _ {x} ^ {n s} q _ {x + 1} ^ {n s} = \frac {0 . 0 5}{1 . 0 2} + \frac {0 . 9 5 \times 0 . 1}{1 . 0 2 ^ {2}} = 0. 1 4 0 3. \\
A _ {x: 2} ^ {1} = \operatorname {E} (Z) \\
= 0. 2 5 \operatorname {E} (Z \mid s) + 0. 7 5 \operatorname {E} (Z \mid n s) \\
= 0. 2 5 \times 0. 2 7 1 1 + 0. 7 5 \times 0. 1 4 0 3 \\
= 0. 1 7 3 0.
\end{array}
$$

As a result, $10,000A_{x:2}^{1} = 1730$. Hence the answer is (C).

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 148 -->

3.9 Solutions to Exercise 3
135

19. The idea here is to find expressions for $\operatorname{E}(Z)$ and $\operatorname{Var}(Z)$, and then use the equation given in Statement (iii) to solve for $q_x$.

Since, the force of mortality is constant, $p_x = e^{-\mu}$, and $n p_x = e^{-n\mu} = (e^{-\mu})^n = (p_x)^n$ for any value of $n$. For a 15-year pure endowment of 1, we have

$$
\operatorname{E}(Z) = v^{15}_{15} p_x = 0.9^{15} (p_x)^{15},
$$

$$
\operatorname{E}(Z^2) = (v^{15})^2_{15} p_x = 0.9^{30} (p_x)^{15},
$$

$$
\operatorname{Var}(Z) = \operatorname{E}(Z^2) - [\operatorname{E}(Z)]^2 = 0.9^{30} (p_x)^{15} - 0.9^{30} (p_x)^{30} = 0.9^{30} (p_x)^{15} \left(1 - (p_x)^{15}\right).
$$

Using the equation in Statement (iii), we have

$$
0.9^{30} (p_x)^{15} \left(1 - (p_x)^{15}\right) = 0.065 \times 0.9^{15} (p_x)^{15}.
$$

Dividing both sides by $0.9^{15} (p_x)^{15}$, we obtain

$$
\begin{array}{l}
0.065 = 0.9^{15} \left(1 - (p_x)^{15}\right) \\
\Rightarrow (p_x)^{15} = 0.6843 \\
\Rightarrow p_x = 0.975 \Rightarrow q_x = 0.025 \\
\end{array}
$$

Hence, the answer is (B).

20. First, note that $i = 0.05$ (not 0.06), which means that we cannot get $A_{63}$ from the Illustrative Life Table. However, we can still use the $q_x$ values from the table, as they do not depend on the interest rate.

The contract premium is $(1.12)(10000)A_{63} = 5233$, which gives $A_{63} = 0.4672$. Lee will invest the amount of 5233 at an annual rate of return $r$ for two years, and he wants to use the accumulated amount $5233(1 + r)^2$ to buy a whole life policy that is going to cost him $(1.12)(10000)A_{65}$ at the end of year 2 (i.e., at age 65). Our goal is to find $r$. Using the recursion for whole life insurances, we have

$$
\begin{array}{l}
A_{63} = v q_{63} + v p_{63} A_{64} \\
A_{64} = \frac{(1 + i) A_{63} - q_{63}}{1 - q_{63}} \\
= \frac{1.05 \times 0.4672 - 0.01788}{1 - 0.01788} \\
= 0.4813, \\
\end{array}
$$

and

$$
\begin{array}{l}
A_{64} = v q_{64} + v p_{64} A_{65} \\
A_{65} = \frac{(1 + i) A_{64} - q_{64}}{1 - q_{64}} \\
= \frac{1.05 \times 0.4813 - 0.01952}{1 - 0.01952} \\
= 0.4955. \\
\end{array}
$$

At age 65, the insurance premium will be $1.12 \times 10000 \times 0.4955 = 5550$. The required investment return, $r$, is calculated as follows:

$$
5233(1 + r)^2 = 5550 \Rightarrow 1 + r = 1.03 \Rightarrow r = 0.03.
$$

Hence, the answer is (A).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 149 -->

136
Chapter 3 Life Insurances

21. Let $F(n)$ be the percentage of light bulbs that fail in year $n$. It is obvious that $F(1) = 0.10$. At the end of year 1, there are $90\%$ original (1-year-old) and $10\%$ new bulbs. Thus,

$$
F(2) = 0.30 \times 0.90 + 0.10 \times 0.10 = 0.28.
$$

At the end of year 2, there are $0.70 \times 0.90 = 63\%$ original (2-year-old) bulbs, $0.10 \times 0.90 = 9\%$ 1-year-old bulbs, and $28\%$ new bulbs. Thus,

$$
F(3) = 0.63 \times 0.50 + 0.09 \times 0.30 + 0.28 \times 0.10 = 0.37.
$$

The APV of replacement is given by

$$
10000 \left( \frac{0.10}{1.05} + \frac{0.28}{1.05^2} + \frac{0.37}{1.05^3} \right) = 6688.26.
$$

Hence, the answer is (A).

22. The APV of benefits can be written as

$$
1000A_{45} - 500_{20|}A_{45} = 1000A_{45} - 500_{20}E_{45}A_{65}.
$$

From the Standard Ultimate Life Table, we obtain $A_{45} = 0.15161$, $A_{65} = 0.35477$, and $_{20}E_{45} = 0.35994$.

The APV is given by $151.61 - 0.35994 \times 0.5 \times 354.77 = 87.76$.

Hence, the answer is (A).

23. It is not obvious at first glance what the recursion does, but from the choices you can see that it is associated with some insurance benefit. We can rewrite the recursion formula as

$$
u(k-1) = (-\alpha(k) + u(k)) \frac{1}{\beta(k)} = \left( \frac{q_{k-1}}{p_{k-1}} + u(k) \right) \frac{p_{k-1}}{(1+i)} = v q_{k-1} + v p_{k-1} u(k).
$$

Starting at age 40, we get the first two steps:

$$
\begin{aligned}
u(40) &amp;= v q_{40} + v p_{40} u(41) \\
&amp;= v q_{40} + v p_{40} \left( v q_{41} + v p_{41} u(42) \right) \\
&amp;= v q_{40} + v^2 p_{40} q_{41} + v^2 {}_2 p_{40} u(42).
\end{aligned}
$$

Continuing this pattern, we get

$$
u(40) = v q_{40} + v^2 p_{40} q_{41} + v^3 {}_2 p_{40} q_{43} + \ldots + v^{30} {}_2 p_{40} q_{69} + v^{30} {}_{30} p_{40} \times 1.
$$

[The final 1 in the equation above is due to the fact that $u(70) = 1$.]

Therefore, $u(40) = A_{40: \overline{30}}$ (an endowment insurance), and the answer is (C).

24. The salesman will sell $N$ policies, where $N$ follows a binomial distribution with $\operatorname{E}(N) = 10 \times 0.1 = 1$ and $\operatorname{Var}(N) = 10 \times 0.1 \times 0.9 = 0.9$. We let $X_i$ be the present value random variable for the $i$th policy, $i = 1, \ldots, N$. Then,

$$
S = \sum_{i=1}^{N} X_i.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 150 -->

3.9 Solutions to Exercise 3
137

Since the policies are identical, we let $\operatorname{E}(X) = \operatorname{E}(X_i)$ and $\operatorname{Var}(X) = \operatorname{Var}(X_i)$. From the Illustrative Life Table, we obtain

$$
\operatorname{E}(X) = 1000A_{22} = 71.35,
$$

$$
\operatorname{E}(X^2) = 1000^2 \times {}^2A_{22} = 15870,
$$

$$
\operatorname{Var}(X) = 15870 - 71.35^2 = 10779.
$$

To solve this problem, you need the conditional variance formula:

$$
\begin{aligned}
\operatorname{Var}(S) &amp;= \operatorname{Var}(\operatorname{E}(S \mid N)) + \operatorname{E}(\operatorname{Var}(S \mid N)) \\
&amp;= \operatorname{Var}(N\operatorname{E}(X)) + \operatorname{E}(N\operatorname{Var}(X)) \\
&amp;= [\operatorname{E}(X)]^2\operatorname{Var}(N) + \operatorname{E}(N)\operatorname{Var}(X) \\
&amp;= 71.35^2 \times 0.9 + 1 \times 10779 \\
&amp;= 15361.
\end{aligned}
$$

Hence, the answer is (E).

25. Here, $Z$ is the present value random variable for a whole life insurance with a benefit $b$ (instead of 1). We can calculate the first two moments of $Z$ as follows:

$$
\operatorname{E}(Z) = bA_x = b\frac{\mu}{\mu + \delta} = b\left(\frac{0.02}{0.02 + 0.04}\right) = \frac{b}{3},
$$

$$
\operatorname{E}(Z^2) = b^2\left(^2A_x\right) = b^2\frac{\mu}{\mu + 2\delta} = b^2\frac{0.02}{0.02 + 0.08} = 0.2b^2.
$$

So, $\operatorname{Var}(Z)$ is given by

$$
\operatorname{Var}(Z) = \operatorname{E}(Z^2) - [\operatorname{E}(Z)]^2 = 0.2b^2 - \left(\frac{b}{3}\right)^2 = b^2\left(0.2 - \frac{1}{9}\right).
$$

According to Statement (iii), the single benefit premium (i.e. $\operatorname{E}(Z)$) is equal to $\operatorname{Var}(Z)$. It follows that

$$
b^2\left(0.2 - \frac{1}{9}\right) = \frac{b}{3},
$$

which gives $b = 3.75$. Hence, the answer is (E).

26. The single benefit premium for the annually increasing 10-year term life insurance on (40) is $100000(IA)_{40:\overline{10}|}^1$.

Statement (v) says that $100000(IA)_{41:\overline{10}|}^1 = 16736$. We need to relate $(IA)_{40:\overline{10}|}^1$ and $(IA)_{41:\overline{10}|}^1$. Using the identity for annually increasing $n$-year term insurances, we have

$$
(IA)_{40:\overline{10}|}^1 = vq_{40} + vp_{40}\left[A_{41:\overline{9}|}^1 + (IA)_{41:\overline{9}|}^1\right].
$$

If we could find $(IA)_{41:\overline{9}|}^1$, we could finish the problem using the Illustrative Life Table. We do this by noting that the expressions for $(IA)_{41:\overline{10}|}^1$ and $(IA)_{41:\overline{9}|}^1$ differ by only one final term:

$$
\begin{aligned}
(IA)_{41:\overline{10}|}^1 &amp;= vq_{41} + 2v^2p_{41}q_{42} + \ldots + 9v^9_8p_{41}q_{49} + 10v^{10}_9p_{41}q_{50}; \\
(IA)_{41:\overline{9}|}^1 &amp;= vq_{41} + 2v^2p_{41}q_{42} + \ldots + 9v^9_8p_{41}q_{49}.
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 151 -->

138 Chapter 3 Life Insurances

Thus,

$$
(IA)_{41: \overline{10}}^1 - (IA)_{41: \overline{9}}^1 = 10v^{10}9p_{41}q_{50} = \frac{10}{1.06^{10}} \times \frac{8950901}{9287264} \times 0.00592 = 0.03186,
$$

which gives $(IA)_{41: \overline{9}}^1 = 0.16736 - 0.03186 = 0.13550$.

Now we can use the Illustrative Life Table to get the rest of what we need.

$$
\begin{aligned}
A_{41: \overline{9}}^1 &amp;= A_{41} - _{9|} A_{41} \\
&amp;= A_{41} - v^9_9p_{41}A_{50} \\
&amp;= 0.16869 - \frac{1}{1.06^9} \times \frac{8950901}{9287264} \times 0.24905 \\
&amp;= 0.02662
\end{aligned}
$$

$q_{40} = 0.00278$, and $p_{40} = 0.99722$.

$$
\begin{aligned}
(IA)_{40: \overline{10}}^1 &amp;= vq_{40} + vp_{40} \left[ A_{41: \overline{9}}^1 + (IA)_{41: \overline{9}}^1 \right] \\
&amp;= \frac{0.00278}{1.06} + \frac{0.99722}{1.06} (0.02662 + 0.13550) \\
&amp;= 0.15514.
\end{aligned}
$$

Hence, the answer is (D).

27. The initial fund $F$ is $1000P$, where $P$ is the single benefit premium (i.e., the APV) of the benefit for one person.

$$
\begin{aligned}
P &amp;= 1000vq_{30} + 500v^2p_{30}q_{31} \\
&amp;= \frac{1000 \times 0.00153}{1.06} + \frac{500 \times 0.99847 \times 0.00161}{1.06^2} \\
&amp;= 2.15875.
\end{aligned}
$$

This gives $F = 1000P = 2158.75$.

We charge a single benefit premium per person. The total premium of $F = 1000P$ is expected to be just enough to cover the benefit payments over the period of two years. Hence, the expected size of the fund (as projected at time 0) is 0.

The actual fund at the end of the second year is not necessarily 0, because realized mortality and interest rates may not be the same as the expected values. Given the actual experience, the fund values at different times are calculated as follows.

Beginning fund: 2158.75
Fund value at the end of year 1: $2158.75 \times 1.07 - 1000 = 1309.86$
Fund value at the end of year 2: $1309.86 \times 1.069 - 500 = 900.24$

Hence, the answer is (C).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 152 -->

3.9 Solutions to Exercise 3
139

28. For this special 10-year term life insurance, the present value random variable is

$$
Z = b_{T_x} v^{T_x} = e^{0.03T_x} e^{-0.08T_x} = e^{-0.05T_x}, \quad T_x \leq 10
$$

and is zero otherwise.

This is just the present value random variable for a standard 10-year term life insurance with a level benefit of 1 and a force of interest $\delta = 0.05$.

Using the shortcuts for constant force of mortality, we have

$$
\begin{array}{l}
\mathrm{E}(Z) = \tilde{A}_{x:\overline{n}|}^1 = \frac{\mu}{\mu + \delta} \left(1 - e^{-(\delta + \mu)n}\right) = \frac{0.02}{0.07} \left(1 - e^{-0.07 \times 10}\right) = 0.14383, \\
\mathrm{E}(Z^2) = {}^2 \tilde{A}_{x:\overline{n}|}^1 = \frac{\mu}{\mu + 2\delta} \left(1 - e^{-(2\delta + \mu)n}\right) = \frac{0.02}{0.12} \left(1 - e^{-0.12 \times 10}\right) = 0.116468
\end{array}
$$

Hence, $\operatorname{Var}(Z) = 0.116468 - 0.14383^2 = 0.09578$.

29. From Statement (iii), we obtain $q_x = 0.02, q_{x+1} = 0.04$ and $q_{x+2} = 0.06$.

This gives $\operatorname{Pr}(K_x = 0) = 0.02$, $\operatorname{Pr}(K_x = 1) = 0.98 \times 0.04 = 0.0392$, $\operatorname{Pr}(K_x = 2) = 0.98 \times 0.96 \times 0.06 = 0.056448$.

$$
\begin{array}{l}
\mathrm{E}(Z) = b_1 v \operatorname{Pr}(K_x = 0) + b_2 v^2 \operatorname{Pr}(K_x = 1) + b_3 v^3 \operatorname{Pr}(K_x = 2) \\
= 300 \times 1.06^{-1} \times 0.02 + 350 \times 1.06^{-2} \times 0.0392 + 400 \times 1.06^{-3} \times 0.056448 \\
= 36.829.
\end{array}
$$

$$
\begin{array}{l}
\mathrm{E}(Z^2) = (b_1 v)^2 \operatorname{Pr}(K_x = 0) + (b_2 v^2)^2 \operatorname{Pr}(K_x = 1) + (b_3 v^3)^2 \operatorname{Pr}(K_x = 2) \\
= 300^2 \times 1.06^{-2} \times 0.02 + 350^2 \times 1.06^{-4} \times 0.0392 + 400^2 \times 1.06^{-6} \times 0.056448 \\
= 11772.6.
\end{array}
$$

$$
\operatorname{Var}(Z) = 11772.6 - 36.829^2 = 10416.
$$

Hence, the answer is (C).

30. Since mortality is Gompertz, $t p_x = \exp \left(-\frac{\beta c^x}{\ln c} (c^t - 1)\right)$.

Putting $x = 50$ and $t = 1$,

$$
p_{50} = \exp \left(- \frac{5 \times 10^{-6} \times 1.2^{50}}{\ln 1.2} (1.2 - 1)\right) = e^{-0.049914}.
$$

Putting $x = 51$ and $t = 1$,

$$
p_{51} = \exp \left(- \frac{5 \times 10^{-6} \times 1.2^{51}}{\ln 1.2} (1.2 - 1)\right) = e^{-0.059897}.
$$

So, $A_{50:\overline{2}|}^1 = vq_{50} + v^2 p_{50} q_{51} = \frac{0.048689}{1.03} + \frac{0.951311 \times 0.0581385}{1.03^2} = 0.0994$.

The answer is (E).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 153 -->

140
Chapter 3 Life Insurances

31. We have $X = \left\{ \begin{array}{ll} 7v^{T_{35}} &amp; T_{35} < 35 \\ 0 &amp; T_{35} \geq 35 \end{array} \right.$, $Y = \left\{ \begin{array}{ll} 0 &amp; T_{35} < 25 \\ 4v^{T_{35}} &amp; 25 \leq T_{35} < 35 \\ 0 &amp; T_{35} \geq 35 \end{array} \right.$. We need to compute $E(XY)$.

By the definition of $X$ and $Y$, $XY = \left\{ \begin{array}{ll} 0 &amp; T_{35} < 25 \\ 28v^{2T_{35}} &amp; 25 \leq T_{35} < 35 \\ 0 &amp; T_{35} \geq 35 \end{array} \right.$, which equals

$$
1.75Y^2 = \left\{ \begin{array}{cc} 0 &amp; T_{35} < 25 \\ 1.75(4v^{T_{35}})^2 &amp; 25 \leq T_{35} < 35 \\ 0 &amp; T_{35} \geq 35 \end{array} \right..
$$

As a result,

$$
\mathrm{E}(XY) = 1.75\mathrm{E}(Y^2) = 1.75[\mathrm{Var}(Y) + \mathrm{E}^2(Y)] = 1.75[0.1 + 0.12^2] = 0.2002,
$$

and $\operatorname{Cov}(X, Y) = 0.2002 - 2.8 \times 0.12 = -0.1358$. Finally,

$$
\mathrm{Var}(X + Y) = \mathrm{Var}(X) + 2\operatorname{Cov}(X, Y) + \mathrm{Var}(Y) = 5.76 - 2(0.1358) + 0.1 = 5.5884.
$$

32. We use the relation $A_{x:\overline{2}]}^{1(12)} = \frac{i}{i^{(12)}} A_{x:\overline{2}]}^{1}$ under UDD. For $i = 0.1$, we have

$$
A_{x:\overline{2}]}^{1} = vq_x + v^2p_xq_{x+1} = \frac{0.04}{1.1} + \frac{0.96 \times 0.08}{1.1^2} = 0.0998347.
$$

Also, $i^{(12)} = 12(1.1^{1/12} - 1) = 0.09568969$.

So, the answer is $A_{x:\overline{2}]}^{1(12)} = \frac{i}{i^{(12)}} A_{x:\overline{2}]}^{1} = \frac{0.1}{0.09568969} \times 0.0998347 = 0.10433$, which is (A).

33. (a) $A_{x:\overline{2}]}^{1} = vq_x + v^2p_xq_{x+1} = \frac{0.1}{1.12} + \frac{0.9 \times 0.2}{1.12^2} = 0.2327806$

$$
\bar{A}_{x:\overline{2}]}^{1} = \frac{i}{\delta} A_{x:\overline{2}]}^{1} = \frac{0.12}{\ln 1.12} \times 0.2327806 = 0.246484
$$

$$
{}_2E_x = v^2{}_2p_x = \frac{0.9 \times 0.8}{1.12^2} = 0.573980
$$

$$
\text{So, } \bar{A}_{x:\overline{2}]}^{1} = 0.246484 + 0.573980 = 0.82046.
$$

(b) We have $i^{(3)} = 3 \times [(1 + i)^{1/3} - 1] = 0.1154965$.

$$
A_{x:\overline{2}]}^{1(3)} = \frac{i}{i^{(3)}} A_{x:\overline{2}]}^{1} = \frac{0.12}{0.1154965} \times 0.2327806 = 0.241857
$$

$$
\text{So, } A_{x:\overline{2}]}^{(3)} = 0.241857 + 0.573980 = 0.81584.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 154 -->

3.9 Solutions to Exercise 3
141

(c) $\operatorname{Var}(Z) = \operatorname{E}(Z^2) - [\operatorname{E}(Z)]^2 = {}^2 A_{x:2|3}^{(3)} - (A_{x:2|}^{(3)})^2$. When $i = 0.12$, we have

$$
\delta = \ln 1.12 = 0.113328685,
$$

and hence a double force of interest means $^2\delta = 0.22665737$, and

$$
{}^2i = e^{0.22665737} - 1 = 0.2544.
$$

The corresponding $^2i^{(3)}$ is

$$
{}^2i^{(3)} = 3 \times \left[(1 + {}^2i)^{1/3} - 1\right] = 0.2354394.
$$

So,

$$
\begin{aligned}
{}^2A_{x:2|3}^{(3)} - (A_{x:2|}^{(3)})^2 &amp;= {}^2A_{x:2|3}^{1(3)} + {}^2E_x - 0.81584^2 \\
&amp;= \frac{0.2544}{0.2354394} \left( \frac{0.1}{1.2544} + \frac{0.9 \times 0.2}{1.2544^2} \right) + \frac{0.9 \times 0.8}{1.2544^2} - 0.81584^2 \\
&amp;= 0.20974508 + 0.45747302 - 0.81584^2 \\
&amp;= 0.0017232
\end{aligned}
$$

The standard deviation of $Z$ is $0.0017232^{1/2} = 0.04151$.

34. (a) We are given that the force of mortality of $T$ is $\mu_t = \frac{c}{60 - t}$, where $c$ is the constant of proportionality. This gives

$$
S(t) = \exp \left(- \int_0^t \frac{c}{60 - s} \, ds\right) = \left(1 - \frac{t}{60}\right)^c.
$$

The expected lifetime is $\operatorname{E}(T) = \int_0^{60} \iota p_0 \, dt = \int_0^{60} S(t) \, dt = \frac{60}{c + 1} \left[ \left(1 - \frac{t}{60}\right)^{c + 1} \right]_0^0 = \frac{60}{c + 1}$.

Setting the above to 20, we get $c = 2$. So, $S(t) = \left(1 - \frac{t}{60}\right)^2$.

(b) $\operatorname{Pr}(Z = 0) = \operatorname{Pr}(T > 10) = \left(1 - \frac{10}{60}\right)^2 = \frac{25}{36}$

(c) The density of $T$ is $\iota p_0 \mu_t = \left(1 - \frac{t}{60}\right)^2 \cdot \frac{2}{60 - t} = \frac{60 - t}{1800}$ for $0 < t < 60$. The EPV of the guarantee is

$$
\operatorname{E}(Z) = 2000000 \tilde{A}_{2:10|10} = 2000000 \int_0^{10} e^{-0.05t} \frac{60 - t}{1800} \, dt.
$$

We note that $\int_0^{10} e^{-0.05t} \, dt = 20(1 - e^{-0.5})$ and

$$
\begin{aligned}
\int_0^{10} t e^{-0.05t} \, dt &amp;= \left[ -20 t e^{-0.05t} \right]_0^{10} + 20 \int_0^{10} e^{-0.05t} \, dt \\
&amp;= -200 e^{-0.5} + 400 (1 - e^{-0.5}) \\
&amp;= 400 - 600 e^{-0.5}
\end{aligned}
$$

So, $\operatorname{E}(Z) = \frac{10000}{9} \left[ 60 \times 20(1 - e^{-0.5}) - 400 + 600 e^{-0.5} \right]$

$$
\begin{aligned}
&amp;= \frac{8000000 - 6000000 e^{-0.5}}{9} \\
&amp;= 484,535.12
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 155 -->

142 Chapter 3 Life Insurances

(d) The definition of $Z$ is $Z = \left\{ \begin{array}{cc} 2000000e^{-0.05T} &amp; T < 10 \\ 0 &amp; T \geq 10 \end{array} \right.$.

For $0 < z \leq 2000000$, the distribution function of $Z$ is

$$
\begin{aligned}
\operatorname{Pr}(Z \leq z) &amp;= \operatorname{Pr}(\{Z = 0 \text{ and } T \geq 10\} \text{ or } \{Z = 2000000e^{-0.05T} \leq z \text{ and } T < 10\}) \\
&amp;= \operatorname{Pr}(T \geq 10 \text{ or } 10 > T > -20 \ln \frac{z}{2000000}) \\
&amp;= S\left(-20 \ln \frac{z}{2000000}\right) \\
&amp;= \left(1 + \frac{\ln(z/2000000)}{3}\right)^2.
\end{aligned}
$$

Setting the above to 0.81:

$$
\begin{aligned}
\left(1 + \frac{\ln(z/2000000)}{3}\right)^2 &amp;= 0.81 \\
\ln(z/2000000) &amp;= -0.3 \\
z &amp;= 1481636.4
\end{aligned}
$$

35. (a) $\mathrm{APV} = vq_x = 1.04^{-1} \times 0.2 = 0.19231$.

(b) $\mathrm{APV} = 3v_2^1 p_{x+1} = 3v_2^3 p_{x+1}q_{x+3} = 3(1.04)^{-3}(0.9)(0.95)(0.04) = 0.09121$.

(c) $\mathrm{APV} = vq_{x+2} + v^2 p_{x+2}q_{x+3} + 2v_2^2 p_{x+2}$

$$
\begin{aligned}
&amp;= (1.04)^{-1}(0.05) + (1.04)^{-2}(0.95)(0.04) + 2(1.04)^{-2}(0.95)(0.96) \\
&amp;= 1.76960.
\end{aligned}
$$

(d) Although the benefit amount in part (b) is higher, the probability of getting the benefit of $3 (i.e., dying within the third policy year) is very low. On the other hand, for the insurance in part (c), it is very likely (with a probability of 0.912) that the policyholder will get the survival benefit.

36. (a) $p_x = \frac{l_{x+k}}{l_x} = \sqrt{\frac{144 - x - k}{144 - x}}$

(b) We shall use the following values:

$$
p_{50} = \sqrt{\frac{93}{94}}, \quad p_{50} = \sqrt{\frac{92}{94}}, \quad p_{51} = \sqrt{\frac{92}{93}} \text{ and } p_{52} = \sqrt{\frac{91}{92}}.
$$

This gives $A_{50:\overline{3}]}^{1} = vq_{50} + v^{2}p_{50}q_{51} + v_{2}^{3}p_{50}q_{52}$

$$
\begin{aligned}
&amp;= \frac{1}{1.06} \left(1 - \sqrt{\frac{93}{94}}\right) + \frac{1}{1.06^2} \sqrt{\frac{93}{94}} \left(1 - \sqrt{\frac{92}{93}}\right) + \frac{1}{1.06^3} \sqrt{\frac{92}{94}} \left(1 - \sqrt{\frac{91}{92}}\right) \\
&amp;= 0.014330.
\end{aligned}
$$

(c) $A_{50:\overline{3}]}^{1} = v_3^3 p_{50} = \frac{1}{1.06^3} \sqrt{\frac{91}{94}} = 0.826112$.

Hence, $A_{50:\overline{3}]}^{1} = 0.014330 + 0.826112 = 0.84044$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 156 -->

3.9 Solutions to Exercise 3
143

37. (a) $A_{x:\overline{n}}^1 = \sum_{k=0}^{n-1} v^{k+1} {}_k p_x q_{x+k}$

$$
\begin{aligned}
&amp;= v q_x + \sum_{k=1}^{n-1} v^{k+1} p_x \times_{k-1} p_{x+1} \times q_{x+k} \\
&amp;= v q_x + \sum_{j=0}^{n-2} v^{j+2} p_x \times {}_j p_{x+1} \times q_{x+1+j} \\
&amp;= v q_x + v p_x \sum_{j=0}^{n-2} v^{j+1} {}_j p_{x+1} q_{x+1+j} \\
&amp;= v q_x + v p_x A_{x+1:n-1}^{1}
\end{aligned}
$$

(b) $A_{x:\overline{n}}^1 = A_{x:\overline{n}}^1 + v^n {}_n p_x$

$$
\begin{aligned}
&amp;= v q_x + v p_x A_{x+1:n-1}^{1} + v^n {}_n p_x \\
&amp;= v q_x + v p_x \left(A_{x+1:n-1}^{1} + v^{n-1} {}_{n-1} p_{x+1}\right) \\
&amp;= v q_x + v p_x A_{x+1:n-1}
\end{aligned}
$$

(c) $(DA)_{x:\overline{n}}^1 = \sum_{k=0}^{n-1} (n-k) v^{k+1} {}_k p_x q_{x+k}$

$$
\begin{aligned}
&amp;= n v q_x + \sum_{k=1}^{n-1} (n-k) v^{k+1} p_x \times_{k-1} p_{x+1} \times q_{x+k} \\
&amp;= n v q_x + \sum_{j=0}^{n-2} (n-1-j) v^{j+2} p_x \times {}_j p_{x+1} \times q_{x+1+j} \\
&amp;= n v q_x + v p_x \sum_{j=0}^{n-2} (n-1-j) v^{j+1} {}_j p_{x+1} \times q_{x+1+j} \\
&amp;= n v q_x + v p_x (DA)_{x+1:n-1}^{1}
\end{aligned}
$$

38. (a) 4 years.

(b) $ {}_4 p_{44} = \frac{l_{48}}{l_{44}} = \frac{98067}{99288} = 0.987702$.

(c) $ {}_{3|2} q_{[40]+3} = \frac{l_{[40]+3+3} - l_{[40]+3+3+2}}{l_{[40]+3}} = \frac{l_{46} - l_{48}}{l_{[40]+3}} = \frac{98752 - 98067}{99520} = 0.006883$.

(d) $(IA)_{[40]:3}^1 = \sum_{k=0}^{2} (k+1) v^{k+1} {}_k p_{[40]} q_{[40]+k}$

$$
\begin{aligned}
&amp;= \sum_{k=0}^{2} (k+1) v^{k+1} \frac{l_{[40]+k} - l_{[40]+k+1}}{l_{[40]}} \\
&amp;= \frac{v \left(l_{[40]} - l_{[40]+1}\right) + 2 v^2 \left(l_{[40]+1} - l_{[40]+2}\right) + 3 v^3 \left(l_{[40]+2} - l_{[40]+3}\right)}{l_{[40]}} \\
&amp;= 0.008794124.
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 157 -->

144 Chapter 3 Life Insurances

39. (a) (i) $n_i \bar{A}_x = v^n n p_x \bar{A}_{x+n} = e^{-\delta n} e^{-\mu n} \frac{\mu}{\mu + \delta} = \frac{\mu e^{-(\mu + \delta)n}}{\mu + \delta}$

(ii) $\bar{A}_{x:\overline{n}}^1 = \bar{A}_x - n_i\bar{A}_x = \frac{\mu}{\mu + \delta} -\frac{\mu e^{-(\mu + \delta)n}}{\mu + \delta} = \frac{\mu(1 - e^{-(\mu + \delta)n})}{\mu + \delta}$

(b) (i) When $\delta = 0$, $\bar{A}_x = 1$. No matter how long $(x)$ lives, a benefit of $1 will be paid at a certain future time point (assuming that $\mu$ is non-zero). The present value of $1 is always $1 when $d = 0$. Therefore, the expected present value must be $1$.

(ii) When $\delta = 0$, $\bar{A}_{x:\overline{n}}^1 = 1 - e^{-\mu n}$. Since $\delta = 0$, the present value of the death benefit of $1 must always be $1. For an $n$-year term life policy, the probability that the death benefit will be paid is $\operatorname*{Pr}(T_x < n)$. When $\mu_x = \mu$ for all ages, $T_x$ follows an exponential distribution and therefore $\operatorname*{Pr}(T_x < n) = 1 - e^{-\mu n}$. So the expected value is simply $1 - e^{-\mu n}$.

(iii) When $\mu = 0$, $\bar{A}_{x:\overline{n}}^1 = 0$. When $\mu = 0$, the life becomes immortal, so the death benefit will never be paid. Hence, the time-0 value of the benefit must be zero.

(c) $\operatorname{Var}(Z) = {}^2\bar{A}_{x:\overline{n}}^1 - (\bar{A}_{x:\overline{n}}^1)^2 = \frac{\mu(1 - e^{-(\mu + 2\delta)n})}{\mu + 2\delta} - \left(\frac{\mu(1 - e^{-(\mu + \delta)n})}{\mu + \delta}\right)^2.$

40. (a) $I(66,1) = 1 - q_{[66] + 1} / q_{67} = 1 - 0.06 / 0.07 = 0.142857$.

(b) $A_{[65] + 1:\overline{3} ]}^{1} = vq_{[65] + 1} + v^{2}p_{[65] + 1}q_{67} + v^{3}_{2}p_{[65] + 1}q_{68}$

$$
\begin{array}{l}
= v q _ {[ 6 5 ] + 1} + v ^ {2} (1 - q _ {[ 6 5 ] + 1}) q _ {6 7} + v ^ {3} (1 - q _ {[ 6 5 ] + 1}) (1 - q _ {7 7}) q _ {6 8} \\
= \frac {0 . 0 4}{1 . 0 3} + \frac {(1 - 0 . 0 4) \times 0 . 0 7}{1 . 0 3 ^ {2}} + \frac {(1 - 0 . 0 4) \times (1 - 0 . 0 7) \times 0 . 0 9}{1 . 0 3 ^ {3}} \\
= 0. 1 7 5 7 1 1.
\end{array}
$$

(c) Both $A_{[66]:\overline{3}]}^{1}$ and $A_{[65] + 1:\overline{3}]}^{1}$ represents APV of a three-year term life insurance of $1 sold to a person age 66. However, the former was sold to a person who has just been selected (has just passed a medical examination), whereas the latter was sold to a person who was selected one year ago (passed a medical examination one year ago). Because selection effect tapers off with time, the person who has just been selected should have a lighter mortality than the person who was selected one year ago. Consequently, we have $A_{[66]:\overline{3}]}^{1} < A_{[65] + 1:\overline{3}]}^{1}$.

41. (a) Let $T = T_{40}$. We know that $T \sim \mathrm{U}(0,80)$.

$Z = e^{-0.05T}$, and obviously $Z$ increases as $T$ decreases.

$$
\Pr \left(e ^ {- 0. 0 5 T} \leq z\right) = \Pr \left(T \geq - \frac {\ln z}{0 . 0 5}\right) = 1 - \Pr (T \leq - 2 0 \ln z).
$$

So, the $100p$-th percentile of $Z$ is the solution of $1 - \operatorname*{Pr}(T \leq -20\ln z) = p$, or the solution of $\operatorname*{Pr}(T \leq -20\ln z) = 1 - p$.

The lower quartile, median and upper quartile of $T$ are 20, 40 and 60.

The lower quartile of $Z$ is $e^{-0.05 \times 60} = 0.0498$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 158 -->

3.9 Solutions to Exercise 3
145

The median of $Z$ is $e^{-0.05 \times 40} = 0.135$.

The upper quartile of $Z$ is $e^{-0.05 \times 20} = 0.368$.

(b) The relation between $Z$ and $T$ is $Z = \left\{ \begin{array}{ll} e^{-0.05T} &amp; T < 50 \\ e^{-2.5} &amp; T \geq 50 \end{array} \right.$. $Z$ does not decrease once $T$ is greater than 50. We know that $\Pr(50 < T < 80) = 30/80 = 0.375$. This affects the value of the lower quartile because $37.5\% > 25\%$.

The median of $Z$ is $e^{-0.05 \times 40} = 0.135$ (same as (a)).

The upper quartile of $Z$ is $e^{-0.05 \times 20} = 0.368$ (same as (a)).

The lower quartile of $Z$ is $e^{-2.5} = 0.082$.

(c) The relation between $Z$ and $T$ is $Z = \left\{ \begin{array}{ll} e^{-0.05T} &amp; T < 50 \\ 0 &amp; T \geq 50 \end{array} \right.$. $Z$ becomes 0 once $T$ is greater than 50. We know that $\Pr(50 < T < 80) = 30/80 = 0.375$. This affects the value of the lower quartile because $37.5\% > 25\%$.

The median of $Z$ is $e^{-0.05 \times 40} = 0.135$ (same as (a)).

The upper quartile of $Z$ is $e^{-0.05 \times 20} = 0.368$ (same as (a)).

The lower quartile of $Z$ is 0.

(d) The relation between $Z$ and $T$ is $Z = \left\{ \begin{array}{ll} 0 &amp; T < 50 \\ e^{-0.05 \times 50} &amp; T \geq 50 \end{array} \right.$. $Z$ takes only 2 values: 0 with probability $1 - 0.375 = 0.625$, and 0.082 with probability 0.375.

The lower quartile and median of $Z$ are 0.

The upper quartile of $Z$ is 0.082.

![img-20.jpeg](_assets/Chapter 3 Life Insurances/p158-i0-img-20.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 159 -->

^{}[]
