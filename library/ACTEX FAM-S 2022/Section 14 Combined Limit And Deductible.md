<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 14 Combined Limit And Deductible -->



<!-- page 218 -->

# Section 14

## Combined Limit And Deductible

The material in this section relates to “Loss Models”, Section 8.5

The suggested time for this section is 1-2 hours.

## 14.1 Maximum Covered Loss $u$ Combined With Policy Deductible $d < u$

It is possible that a policy has both a policy limit and a deductible applied to determine the amount paid by the insurance. We define the maximum covered loss to be the loss amount $u$ above which no additional benefits are paid. With a deductible $d$ and maximum covered loss $u$, the amount paid by the insurer is defined as follows.

$$
\text{Maximum covered loss } u \text{ in combination with policy deductible } d < u
$$
Cost per loss, $Y_L$

$$
\text{Amount paid by insurer} = \begin{cases}
0 &amp; \text{if } X < d \\
X - d &amp; \text{if } d < X \leq u \\
u - d &amp; \text{if } X > u
\end{cases} = (X \wedge u) - (X \wedge d) \tag{14.1}
$$

We see that the maximum amount payable by the insurer, which is called the policy limit, is $u - d$. In this situation, it is assumed that we first check to see if $X > u$, the maximum covered loss. If the loss is $X \leq u$, we apply the deductible to $X$ and the insurance payment is $X - d$. If the loss is $X > u$, we apply the deductible to the maximum covered loss $u$ and the insurance payment is $u - d$ (the policy limit). The language being used here regarding “policy limit” is consistent with the notion of policy limit introduced earlier in this study manual; when a policy limit $u$ is applied with no deductible ($d = 0$), the policy limit is $u - 0 = u$, and in this case maximum covered loss = policy limit = $u$.

Note that the amount paid by the insurer in this case can be formulated as the difference between two limited loss random variables, Cost per Loss = $Y_L = (X \wedge u) - (X \wedge d)$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 219 -->

204

Section 14 Combined Limit And Deductible

- Whenever there is a deductible $d$, we can consider the cost per payment $Y_P$, which is the conditional distribution of the amount paid by the insurer given that the loss is above the deductible. When there is a policy limit in combination with a deductible, expectations for $Y_L$ and $Y_P$ relate in the same way as when there was only a deductible,

$$
E[Y_P] = \frac{E[Y_L]}{P[X > d]} \quad \text{and} \quad E[Y_P^2] = \frac{E[Y_L^2]}{P[X > d]} \tag{14.2}
$$

As a simple example, consider a policy that has a deductible of 100 (so $d = 100$) and maximum covered loss of 1000 (so $u = 1000$). The amount paid by the insurer is

$$
(X \wedge 1000) - (X \wedge 100) = \begin{cases}
0 &amp; \text{if } X \leq 100 \\
X - 100 &amp; \text{if } 100 < X \leq 1000, \\
u - d = 900 &amp; \text{if } X > 1000
\end{cases}
$$

and the policy limit is 900. If a policy is described as having a deductible of 100 and a policy limit of 1000, then $d = 100$ and $u - d = 1000$, so that the maximum covered loss is $u = 1100$. The maximum covered loss of $u = 1100$ corresponds to a policy limit (maximum paid by the insurer) of $u - d = 1000$.

Do not confuse maximum covered loss $u$ with policy limit $u - d$.

Expected values related to cost per loss and cost per payment are summarized in the box below.

|  Deductible $d$, maximum covered loss $u$, policy limit $u - d$  |
| --- |
|  The expected cost per loss is:  |
|  $E[Y_L] = ECL = E[X \wedge u] - E[X \wedge d]$  |
|  $= \int_d^u (x - d) \times f_X(x) \, dx + (u - d) \times [1 - F_X(u)]$  |
|  $= \int_d^u [1 - F_X(x)] \, dx$  |
|  The expected cost per payment is:  |
|  $E[Y_P] = \frac{ECL}{1 - F_X(d)} = \frac{E[Y_L]}{1 - F_X(d)} = \frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)}$  |
|  Second moment of cost per loss is  |
|  $E[Y_L^2] = \int_d^u (x - d)^2 \times f_X(x) \, dx + (u - d)^2 \times [1 - F_X(u)]$  |
|  $= (E[(X \wedge u)^2] - E[(X \wedge d)^2]) - 2d \times (E[X \wedge u] - E[X \wedge d])$  |
|  Second moment of cost per payment is  |
|  $E[Y_P^2] = \frac{E[Y_L^2]}{1 - F_X(d)}$  |

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 220 -->

14.1 Maximum Covered Loss $u$ Combined With Policy Deductible $d < u$

Example 14.1. You are given the following:

- Losses follow a uniform distribution on the interval from 0 to 50,000.
- There is a maximum covered loss of 25,000 per loss and a deductible of 5,000 per loss.
- The insurer applies the maximum covered loss prior to applying the deductible (this is generally assumed to be the case).

Determine the expected payment per payment made.

(A) Less than 15,000
(B) At least 15,000 but less than 17,000
(C) At least 17,000 but less than 19,000
(D) At least 19,000 but less than 21,000
(E) At least 21,000

Solution.

$X \sim \text{unif} [0, 50,000]$. The “expected payment per payment made” is language from an old SOA exam question. It is alternative language used to describe the expected cost per payment. $Y_{P}$ is the cost per payment, and we are trying to find $E[Y_{P}]$. The maximum covered loss is $u = 25,000$ and the policy deductible is $d = 5,000$ (the policy limit is 20,000).

The uniform distribution is quite simple, and any of the standard formulations for $E[X \wedge a]$ can be found fairly quickly. The formulation of $E[X \wedge a]$ in terms of an integral of $1 - F(x)$ is a straightforward formulation that can be useful for other distributions, particularly the uniform, exponential and Pareto.

$$
\begin{array}{l}
E [ Y _ {P} ] = \frac {E [ Y _ {L} ]}{1 - F (d)} = \frac {E [ X \wedge 2 5 , 0 0 0 ] - E [ X \wedge 5 0 0 0 ]}{1 - F (5 0 0 0)} = \frac {\int_ {5 0 0 0} ^ {2 5 , 0 0 0} [ 1 - F (x) ] d x}{1 - F (5 0 0 0)} \\
= \frac {\int_ {5 0 0 0} ^ {2 5 0 0 0} \left[ 1 - \frac {x}{5 0 , 0 0 0} \right] d x}{1 - \frac {5 0 0 0}{5 0 , 0 0 0}} = \frac {1 4 , 0 0 0}{. 9} = 1 5, 5 5 6 \\
\end{array}
$$

If we had been asked for the variance of cost per loss or cost per payment, we would first find $E[Y_L^2]$ and then $E[Y_P^2] = \frac{E[Y_L^2]}{1 - F(d)}$. For the uniform distribution, using $f(x) = \frac{1}{50,000}$, we would get

$$
E [ Y _ {L} ^ {2} ] = \int_ {5, 0 0 0} ^ {2 5, 0 0 0} (x - 5 0 0 0) ^ {2} \times \frac {1}{5 0 , 0 0 0} d x + (2 5, 0 0 0 - 5, 0 0 0) ^ {2} \times [ 1 - F (2 5, 0 0 0) ].
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 221 -->

Section 14 Combined Limit And Deductible

Example 14.2. The distribution of the loss random variable $X$ is exponential with mean $\theta$. With deductible $d$ and maximum covered loss $u > d$, find

(a) the expected value and variance of the cost per loss, and
(b) the expected cost per payment.

Solution.

(a) Expected cost per loss is $E[Y_L] = E[X \wedge u] - E[X \wedge d]$.

From the FAM Table we know that $E[X \wedge u] = \theta(1 - e^{-u / \theta})$ for an exponential variable $X$. Therefore, $E[Y_L] = \theta(1 - e^{-u / \theta}) - \theta(1 - e^{-d / \theta}) = \theta(e^{-d / \theta} - e^{-u / \theta})$.

We can also find $E[Y_L]$ from more basic formulations.

$$
E [ Y _ {L} ] = E [ X \wedge u ] - E [ X \wedge d ] = \int_ {d} ^ {u} [ 1 - F (t) ] d t = \int_ {d} ^ {u} e ^ {- t / \theta} d t = \theta [ e ^ {- d / \theta} - e ^ {- u / \theta} ].
$$

We can also use the formulation

$$
E [ X \wedge u ] = \int_ {0} ^ {u} t \times f (t) d t + u [ 1 - F (u) ] = \int_ {0} ^ {u} t \times \frac {1}{\theta} e ^ {- t / \theta} d t + u e ^ {- t / \theta},
$$

but this will require integration by parts.

To find the variance of $Y_{L}$, we can find

$$
E \left[ Y _ {L} ^ {2} \right] = \left(E \left[ (X \wedge u) ^ {2} \right] - E \left[ (X \wedge d) ^ {2} \right]\right) - 2 d \times \left(E [ X \wedge u ] - E [ X \wedge d ]\right).
$$

FAM Table formulations for the exponential distribution shows that $E[(X \wedge u)^k]$ involves the partial Gamma function for $k > 1$. We can find the expectations from more basic principles, but integration by parts will be needed.

$$
E [ (X \wedge u) ^ {2} ] = \int_ {0} ^ {u} x ^ {2} \frac {1}{\theta} e ^ {- x / \theta} d x + u ^ {2} [ 1 - F (u) ]
$$

From integration by parts, we get $\int x^{2}e^{cx}dx = \frac{x^{2}e^{cx}}{c} -\frac{2xe^{cx}}{c^{2}} +\frac{2e^{cx}}{c^{3}}.$

Therefore,

$$
\begin{array}{l} E \left[ (X \wedge u) ^ {2} \right] = x ^ {2} e ^ {- x / \theta} - 2 x \theta e ^ {- x / \theta} - 2 \theta^ {2} e ^ {- x / \theta} \Big | _ {x = 0} ^ {x = u} + u ^ {2} e ^ {- u / \theta} \\ = 2 \theta^ {2} - e ^ {- u / \theta} [ 2 u \theta + 2 \theta^ {2} ], \\ \end{array}
$$

and in a similar way, $E[(X \wedge d)^2] = 2\theta^2 - e^{-d / \theta} \times [2\theta d + 2\theta^2]$. Then

$$
\begin{array}{l} V a r \left[ Y _ {L} \right] = E \left[ Y _ {L} ^ {2} \right] - \left(E \left[ Y _ {L} \right]\right) ^ {2} \\ = E \left[ (X \wedge u) ^ {2} \right] - E \left[ (X \wedge d) ^ {2} \right] - 2 d E [ X \wedge u ] \\ + 2 d E [ X \wedge d ] - [ E (X \wedge u) - E (X \wedge d) ] ^ {2} \\ = 2 \theta^ {2} - e ^ {- u / \theta} [ 2 u \theta + 2 \theta^ {2} ] - \left(2 \theta^ {2} - e ^ {- d / \theta} [ 2 \theta d + 2 \theta^ {2} ]\right) \\ - 2 d \left[ \theta - \theta e ^ {- u / \theta} \right] + 2 d \left[ \theta - \theta e ^ {- d / \theta} \right] - \left(\theta \left[ e ^ {- d / \theta} - e ^ {- u / \theta} \right]\right) ^ {2} \\ = e ^ {- d / \theta} [ 2 \theta d + 2 \theta^ {2} ] - e ^ {- u / \theta} [ 2 u \theta + 2 \theta^ {2} ] \\ - 2 d \theta \left[ e ^ {- d / \theta} - e ^ {- u / \theta} \right] - \left(\theta \left[ e ^ {- d / \theta} - e ^ {- u / \theta} \right]\right) ^ {2}. \\ \end{array}
$$

(b) Expected cost per payment is

$$
E [ Y _ {P} ] = \frac {E [ Y _ {L} ]}{1 - F (d)} = \frac {E [ X \wedge u ] - E [ X \wedge d ]}{1 - F (d)} = \frac {\theta [ e ^ {- d / \theta} - e ^ {- u / \theta} ]}{e ^ {- d / \theta}} = \theta [ 1 - e ^ {- (u - d) / \theta} ].
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 222 -->

14.2 PDF and CDF of $Y_L$ and $Y_P$
207

# 14.2 PDF and CDF of $Y_L$ and $Y_P$

There has been little or no reference to the pdf's or cdf's of $Y_L$ or $Y_P$ on exam questions. They are summarized briefly below.

The pdf and cdf of the cost per loss $Y_L$ are

$$
f_{Y_L}(y) = \begin{cases}
F_X(d) &amp; \text{if } y = 0 \\
f_X(y + d) &amp; \text{if } 0 < y < u - d \\
1 - F_X(u) &amp; \text{if } y = u - d
\end{cases}, \quad
F_{Y_L}(y) = \begin{cases}
F_X(d) &amp; \text{if } y = 0 \\
F_X(y + d) &amp; \text{if } 0 < y < u - d \\
1 &amp; \text{if } y \geq u - d
\end{cases} \tag{14.7}
$$

The pdf and cdf of the cost per payment $Y_P$ are

$$
f_{Y_P}(y) = \begin{cases}
\frac{f_X(y + d)}{1 - F_X(d)} &amp; \text{if } 0 < y < u - d \\
\frac{1 - F_X(u)}{1 - F_X(d)} &amp; \text{if } y = u - d
\end{cases}, \quad
F_{Y_P}(y) = \begin{cases}
\frac{F_X(y + d) - F_X(d)}{1 - F_X(d)} &amp; \text{if } 0 < y < u - d \\
1 &amp; \text{if } y \geq u - d
\end{cases} \tag{14.8}
$$

## Example 14.3.

Refer to Example 14.1 a couple of pages earlier. Formulate the pdf of $Y_P$ and find $E[Y_P]$ using that pdf.

**Solution.**

$$
f_{Y_P}(y) = \begin{cases}
\frac{f_X(y + d)}{1 - F_X(d)} = \frac{f_X(y + 5000)}{1 - F_X(5000)} = \frac{\frac{1}{50,000}}{1 - \frac{5000}{50,000}} = \frac{1}{45,000} &amp; \text{if } 0 \leq y < 20,000 \text{ (density)} \\
\frac{1 - F_X(u)}{1 - F_X(d)} = \frac{1 - F_X(25,000)}{1 - F_X(5000)} = \frac{1 - \frac{25,000}{50,000}}{1 - \frac{5000}{50,000}} = \frac{25,000}{45,000} &amp; \text{if } y = 20,000 \text{ (a point of prob.)} \\
0 &amp; \text{if } y > 20,000
\end{cases}
$$

Then $E[Y_P] = \int_0^{20,000} y \times \frac{1}{45,000} dy + 20,000 \times \left(\frac{25,000}{45,000}\right) = 15,556$.

## Example 14.4.

$X$ has an exponential distribution with mean $\theta$. Find the pdf, cdf and expected value of (i) $Y_L$ and (ii) $Y_P$ when there is a policy deductible of $d$ and maximum covered loss $u$ (limit $u - d$).

**Solution.**

(i) The pdf, cdf and expected value of $Y_L$ are

$$
f_{Y_L}(y) = \begin{cases}
F_X(d) &amp; \text{if } y = 0 \\
f_X(y + d) &amp; \text{if } 0 < y < u - d \\
1 - F_X(u) &amp; \text{if } y = u - d
\end{cases} = \begin{cases}
1 - e^{-d/\theta} &amp; \text{if } y = 0 \\
\frac{1}{\theta} e^{-(y + d)/\theta} &amp; \text{if } 0 < y < u - d \\
e^{-u/\theta} &amp; \text{if } y = u - d
\end{cases}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 223 -->

208 Section 14 Combined Limit And Deductible

$$
F_{Y_L}(y) = \begin{cases}
F_X(d) &amp; \text{if } y = 0 \\
F_X(y + d) &amp; \text{if } 0 < y < u - d \\
1 &amp; \text{if } y > u - d
\end{cases}
=
\begin{cases}
1 - e^{-d/\theta} &amp; \text{if } y = 0 \\
1 - e^{-(y+d)/\theta} &amp; \text{if } < y < u - d \\
1 &amp; \text{if } y > u - d
\end{cases}
$$

$$
E[Y_L] = E[X \wedge u] - E[X \wedge d] = \int_d^u [1 - F_X(x)] \, dx = \theta(e^{-d/\theta} - e^{-u/\theta})
$$

(as in Example 14.1).

(ii) The pdf, cdf and expected value of $Y_P$ are

$$
f_{Y_P}(y) = \begin{cases}
\frac{f_X(y+d)}{1-F_X(d)} &amp; \text{if } 0 < y < u - d \\
\frac{1-F_X(u)}{1-F_X(d)} &amp; \text{if } y = u - d
\end{cases}
=
\begin{cases}
\frac{1}{\theta} e^{-y/\theta} &amp; \text{if } 0 < y < u - d \\
e^{-(u-d)/\theta} &amp; \text{if } y = u - d
\end{cases}
$$

$$
F_{Y_P}(y) = \begin{cases}
\frac{F_X(y+d) - F_X(d)}{1-F_X(d)} &amp; \text{if } 0 < y < u - d \\
1 &amp; \text{if } y \geq u - d
\end{cases}
=
\begin{cases}
1 - e^{-y/\theta} &amp; \text{if } 0 < y < u - d \\
1 &amp; \text{if } y \geq u - d
\end{cases}
$$

$$
E[Y_P] = \frac{E[Y_L]}{1 - F_X(d)} = \frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)} = \frac{\theta\left(e^{-d/\theta} - e^{-u/\theta}\right)}{e^{-d/\theta}} = \theta\left(1 - e^{-(u-d)/\theta}\right)
$$

(as in Example 14.3).

☐

## 14.3 A Few Comments

Exam questions on policy limits and deductibles will often require some juggling of the following main factors and relationships.

- Mean of $X$ is $E[X] = \int_0^\infty [1 - F_X(t)] \, dt = \int_0^\infty x \times f_X(x) \, dx$

- Limited expected value is $E[X \wedge c] = \int_0^c [1 - F_X(t)] \, dt$

- Expected cost per loss with deductible $d$ is $E[X] - E[X \wedge d] = \int_d^\infty [1 - F_X(t)] \, dt$

- Expected cost per loss with deductible $d$ and maximum covered loss $u$ (limit $u - d$) is $E[X \wedge u] - E[X \wedge d] = \int_d^u [1 - F_X(t)] \, dt$

- Expected cost per payment with deductible $d$ is $\frac{E[X] - E[X \wedge d]}{1 - F_X(d)}$

- Expected cost per payment with deductible $d$ and max. covered loss $u$ is $\frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)}$

- Loss elimination ratio is $\frac{E[X \wedge d]}{E[X]}$

- Expected cost per loss with franchise deductible $d$ is

$$
E[X] - E[X \wedge d] + d[1 - F_X(d)] = \int_d^\infty [1 - F(t)] \, dt + d[1 - F_X(d)]
$$

- Expected cost per payment with franchise deductible $d$ is $\frac{E[X] - E[X \wedge d]}{1 - F_X(d)} + d$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 224 -->

14.4 Graphical Representation of $E[Y_L]$
209

# 14.4 Graphical Representation of $E[Y_L]$

The graphical representation of $E[Y_L]$ is not a part of the exam syllabus for the FAM Exam, but it provides an alternative way of looking at the expectations with various policy adjustments. It also may be helpful as an approach to stop-loss insurance which we look at a little later.

The graphical representation of $E[Y_L]$ is based on its formulation as an integral of $1 - F(x)$, and can be represented as a shaded region under the graph of $1 - F(x)$.

Policy Limit: Suppose that $F(x)$ is the cdf of the ground up loss $X$, and the insurance policy has a limit of $u$ (and no deductible). Then the expected cost per loss (the limited expected value) can be written in the form $E[X \wedge u] = \int_0^u [1 - F(x)] dx$. $E[X \wedge u]$ is the shaded region the graph below.

![img-0.jpeg](_assets/Section 14 Combined Limit And Deductible/p224-i0-img-0.jpeg)

Policy Deductible: Suppose that the policy has a deductible of $d$ (and no policy limit). Then the expected cost per loss can be written in the form

$$
E \left[ (X - d) _ {+} \right] = \int_ {d} ^ {\infty} [ 1 - F (x) ] d x = E [ X ] - E [ X \wedge d ].
$$

$E[(X - d)_{+}]$ is the shaded region in graph below.

![img-1.jpeg](_assets/Section 14 Combined Limit And Deductible/p224-i1-img-1.jpeg)

Combination Maximum Covered Loss $u$ and Deductible $d$ (Policy Limit $u - d$) In this case, the expected cost per loss is $E[X \wedge u] - E[X \wedge d] = \int_{d}^{u} [1 - F(x)] dx$.

$E[X \wedge u] - E[X \wedge d]$ is the shaded region in the graph below.

![img-2.jpeg](_assets/Section 14 Combined Limit And Deductible/p224-i2-img-2.jpeg)

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 225 -->

210 Section 14 Combined Limit And Deductible

# Section 14 Problem Set

## Combined Limit And Deductible

Problems 1 to 2 relate to a loss random variable with a uniform distribution on the interval.

1. ☑ Find the variance of the insurer cost per loss if there is a deductible of amount 100 and a maximum covered loss of amount 500 (nearest multiple of 1000).

(A) 20,000
(B) 21,000
(C) 22,000
(D) 23,000
(E) 24,000

2. ☑ With a deductible of $d$, the mean excess loss is $e(d)$. Find the deductible $d'$ that results in a mean excess loss which is one-half as big ($e(d') = \frac{1}{2} e(d)$).

(A) $1000 - d$
(B) $500 + d$
(C) $500 - \frac{d}{2}$
(D) $1000 - 2d$
(E) $500 + \frac{d}{2}$

3. ☑ The ground up loss random variable is $X$. Two insurance policies are being compared. Policy $A$ has a franchise deductible of amount $d$ but no policy limit. Policy $B$ has an ordinary deductible of amount $d$ and a maximum covered loss of amount $u > d$. $Y_A$ and $Y_B$ are the cost per payment on Policies A and B respectively.

Find $E[Y_A] - E[Y_B]$.

(A) $\frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)} + d$
(B) $\frac{E[X] - E[X \wedge u]}{1 - F_X(d)} + d$
(C) $\frac{E[X] - E[X \wedge d]}{1 - F_X(d)} + d$
(D) $\frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)}$
(E) $\frac{E[X] - E[X \wedge u]}{1 - F_X(d)}$

4. ☑ The distribution of the loss random variable $X$ is exponential with parameter $\theta$. With deductible $d$ and maximum covered loss $u > d$, find the cdf and pdf of each of the two random variables
(a) cost per loss, and (b) cost per payment.

5. ☑ The ground-up loss for a particular insured has an exponential distribution. If an insurance policy on the loss has a deductible of 1000 and a maximum covered loss of 2000, then the expected cost per loss is 477.30, and the expected cost per payment is 786.94. Find the mean ground-up loss.

(A) 500
(B) 1000
(C) 1500
(D) 2000
(E) 2500

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 226 -->

Section 14 Problem Set
211

6. ☑ The severity distribution function of claims data for automobile property damage coverage for Le Behemoth Insurance Company is given by an exponential distribution with cdf $F(x) = 1 - e^{-x/5000}$. To improve the profitability of this portfolio of policies, Le Behemoth institutes the following policy modifications:

(i) It imposes a per-claim deductible of 500.

(ii) It imposes a per-claim maximum covered loss of 25,000.

Previously, there was no deductible and no limit. Calculate the average savings per (old) claim if the new deductible and policy limit had been in place.

(A) 490
(B) 500
(C) 510
(D) 520
(E) 530

7. ☑ Losses follow a uniform distribution on the interval from 0 to 50,000. There is a maximum covered loss of 25,000 and a deductible of 5000. The insurer applies the maximum covered loss prior to applying the deductible. Determine the expected cost per payment made by the insurer.

(A) Less than 15,000
(B) At least 15,000, but less than 17,000
(C) At least 17,000, but less than 19,000
(D) At least 19,000, but less than 21,000
(E) At least 21,000

8. ☑ Michael is a professional stuntman who performs dangerous motorcycle jumps at extreme sports events around the world. The annual cost of repairs to his motorcycle is modeled by a two parameter Pareto distribution with $\theta = 5000$ and $\alpha = 2$. An insurance reimburses Michael’s motorcycle repair costs subject to the following provisions:

(i) Michael pays an annual ordinary deductible of 1000 each year.

(ii) Michael pays 20% of repair costs between 1000 and 6000 each year.

(iii) Michael pays 100% of the annual repair costs above 6000 until Michael has paid 10,000 in out-of-pocket repair costs for each year

(iv) Michael pays 10

Calculate the expected annual insurance reimbursement.

(A) 2300
(B) 2500
(C) 2700
(D) 2900
(E) 3100

9. ☑ An insurance policy on the loss $X$ has an ordinary deductible of 40. The policy also has the following adjustments. If the loss is between 40 and 60, the insurance policy pays the amount of the loss above 40. If the loss is between 60 and 80, the insurance pays 20 plus 75% of the loss above 60. If the loss is above 80, the insurance pays 35. The distribution of $X$ is uniform on the interval (0,100), find the expected cost per loss.

(a) Express the cost per loss random variable as a combination of $X$ and $X \wedge u$ factors for appropriate values of $u$.

(b) Find expressions for the distributions (density and probabilities) of $Y_L$ and $Y_P$. Use $f_{Y_P}(y)$ to find the expected cost per payment.

(It should be equal to $\frac{E[Y_L]}{1 - F_X(40)}$ where $E[Y_L]$ was found in part (a).)

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 227 -->

Section 14 Combined Limit And Deductible

10. Annual prescription drug costs are modeled by a two-parameter Pareto distribution with $\theta = 2000$ and $\alpha = 2$. A prescription drug plan pays annual drug costs for an insured member subject to the following provisions:

(i) The insured pays 100% of costs up to the ordinary annual deductible of 250.
(ii) The insured then pays 25% of the costs between 250 and 2250.
(iii) The insured pays 100% of the costs above 2250 until the insured has paid 3600 in total.
(iv) The insured then pays 5% of the remaining costs.

Determine the expected annual plan payment (nearest 10).

(A) 1120

(B) 1140

(C) 1160

(D) 1180

(E) 1200

11. A loss random variable has density function $f(x) = .0002x$ for $0 < x < 100$.

(a) Find the expected cost per loss if a policy limit of 80 is applied to the loss.
(b) Formulate the density function of the left-censored and shifted random variable for an ordinary deductible of 40, and calculate the expected cost per loss.
(c) Formulate the distribution function, $F_{Y_P}(y)$, for the excess-loss random variable for an ordinary deductible of 40. Calculate $E[Y_P] = \int_0^\infty [1 - F_{Y_P}(y)] dy$ and verify that it is the same as the mean excess loss (expected cost per payment),

$$
E[X - 40 | X > 40] = \frac{E[Y_L]}{1 - F_X(40)}.
$$

(d) Calculate the expected cost per loss if a maximum covered loss of 80 is combined with a franchise deductible of 40. Show the region representing this expected cost per loss in the following graph.

![img-3.jpeg](_assets/Section 14 Combined Limit And Deductible/p227-i0-img-3.jpeg)

12. You are given the following:

- Losses follow a lognormal distribution with parameters $\mu = 10$, $\sigma = 1$.
- For each loss less than or equal to 50,000, the insurer makes no payment.
- For each loss greater than 50,000, the insurer pays the entire amount of the loss up to the maximum covered loss of 100,000.

Determine the expected amount paid per loss.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 228 -->

Section 14 Problem Set
213

13. ☑ The ground up loss random variable $X$ for a health insurance policy in 2006 is modeled with an exponential distribution with mean 1000. An insurance policy pays the loss above an ordinary deductible of 100, with a maximum annual payment of 500. The ground up loss random variable is expected to be $5\%$ larger in 2007, but the insurance in 2007 has the same deductible and maximum payment as in 2006.

Find the percentage increase in the expected cost per payment from 2006 to 2007.

14. ☑ $X$ is a random variable for a loss.

Losses in the year 2000 have a distribution such that:

$$
E[X \wedge d] = -0.025d^2 + 1.475d - 2.25, d = 10, 11, 12 \dots, 26
$$

Losses are uniformly $10\%$ higher in 2001.

An insurance policy reimburses $100\%$ of losses subject to a deductible of 11 up to a maximum reimbursement of 11. Calculate the ratio of expected reimbursements in 2001 over expected reimbursements in the year 2000.

(A) $100.0\%$
(B) $110.5\%$
(C) $111.0\%$
(D) $111.5\%$
(E) $112.0\%$

15. ☑ For a special investment product, you are given:

(i) All deposits are credited with $75\%$ of the annual equity index return, subject to a minimum guaranteed crediting rate of $3\%$.

(ii) The annual equity index return is normally distributed with a mean of $8\%$ and a standard deviation of $16\%$.

(iii) For a random variable $X$ which has a normal distribution with mean $\mu$ and standard deviation $\sigma$, you are given the following limited expected values:

|   | $E[X \wedge 3\%]$ |   | $E[X \wedge 4\%]$  |   |
| --- | --- | --- | --- | --- |
|   | $\mu = 6\%$ | $\mu = 8\%$ | $\mu = 6\%$ | $\mu = 8\%$  |
|  $\sigma = 12\%$ | $-0.43\%$ | $0.31\%$ | $\sigma = 12\%$ | $0.15\%$  |
|  $\sigma = 16\%$ | $-1.99\%$ | $-1.19\%$ | $\sigma = 16\%$ | $-1.43\%$  |

Calculate the expected annual crediting rate.

(A) $8.9\%$
(B) $9.4\%$
(C) $10.7\%$
(D) $11.0\%$
(E) $11.6\%$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 229 -->

Section 14 Combined Limit And Deductible

16. Suppose that $0 < a < b < c$. An insurance on a loss of amount $X$ makes the following payment: $0.8 \times (X \wedge a) + 0.6 \times (X - b)_{+} - 0.4(X - c)_{+}$.

Which of the following is the piecewise definition of amount of insurance paid?

(A) $\left\{ \begin{array}{ll}0.8X &amp; \text{if } X\leq a\\ 0.8a &amp; \text{if } a < X\leq b\\ 0.8a + 0.6(X - b) &amp; \text{if } b < X\leq c\\ 0.8a + 0.4(X - b) - 0.6(X - c) &amp; \text{if } X > c \end{array} \right.$

(B) $\left\{ \begin{array}{ll}0.8X &amp; \text{if } X\leq a\\ 0.8a &amp; \text{if } < X\leq b\\ 0.8a + 0.6(X - b) &amp; \text{if } b < X\leq c\\ 0.8a + 0.6(X - b) - 0.4(X - c) &amp; \text{if } X > c \end{array} \right.$

(C) $\left\{ \begin{array}{ll}0.6X &amp; \text{if } X\leq a\\ 0.6a &amp; \text{if } a < X\leq b\\ 0.6a + 0.8(X - b) &amp; \text{if } b < X\leq c\\ 0.6a + 0.4(X - b) - 0.6(X - c) &amp; \text{if } X > c \end{array} \right.$

(D) $\left\{ \begin{array}{ll}0.8X &amp; \text{if } X\leq a\\ 0.8a &amp; \text{if } a < X\leq b\\ 0.8a + 0.8(X - b) &amp; \text{if } b < X\leq c\\ 0.8a + 0.8(X - b) - 0.4(X - c) &amp; \text{if } X > c \end{array} \right.$

(E) $\left\{ \begin{array}{ll}0.8X &amp; \text{if } X\leq a\\ 0.8a &amp; \text{if } a < X\leq b\\ 0.8a + 0.8(X - b) &amp; \text{if } b < X\leq c\\ 0.8a + 0.8(X - b) - 0.8(X - c) &amp; \text{if } X > c \end{array} \right.$

17. Losses for a line of insurance follow a Pareto distribution with $\theta = 2000$ and $\alpha = 2$.

An insurer sells policies that pay $100\%$ of each loss up to $\$5,000$. The next year the insurer changes the policy terms so that it will pay $80\%$ of each loss after applying a $\$100$ deductible. The $\$5,000$ limit continues to apply to the original loss amount. That is, the insurer will pay $80\%$ of the loss amount between $\$100$ and $\$5,000$. Inflation will be $4\%$.

Calculate the decrease in the insurer's expected payment per loss.

(A) Less than $23\%$
(B) At least $23\%$, but less than $24\%$
(C) At least $24\%$, but less than $25\%$
(D) At least $25\%$, but less than $26\%$
(E) At least $26\%$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 230 -->

Section 14 Problem Set
215

18. ☑ An insurance policy on the loss $X$ has an ordinary deductible of 40. The policy also has the following adjustments. If the loss is between 40 and 60, the insurance policy pays the amount of the loss above 40. If the loss is between 60 and 80, the insurance pays 20 plus 75% of the loss above 60. If the loss is above 80, the insurance pays 35.

If the distribution of $X$ is uniform on the interval (0,100), find the expected cost per loss.

(A) Less than 10
(B) At least 10, but less than 12
(C) At least 12, but less than 14
(D) At least 14, but less than 16
(E) At least 16

Exercises 19 and 20 are based on a continuous loss random variable $X$ is uniformly distributed on the interval (0,100).

19. ☑ If a loss is over 25 but less than 75, an insurance policy pays 60% of the loss amount that is over 25. If a loss is over 75, the insurance pays the full loss amount over 25. Find the expected cost per payment for this insurance.

(A) Less than 25
(B) At least 25, but less than 28
(C) At least 28, but less than 31
(D) At least 31, but less than 34
(E) At least 34

20. ☑ If $X < 60$, a risk manager is paid a bonus equal to 75% of the difference between $X$ and 60. Find the expected value of the bonus received by the risk manager.

(A) 10.5
(B) 11.5
(C) 12.5
(D) 13.5
(E) 14.5

21. ☑ An individual owns two cars, one a low-priced car, and the other is a high priced-car, and both are insured. If the low-priced car is damaged the amount of damage has an exponential distribution with mean 10,000, and the insurance pays the amount of damage above a deductible 1,000. If the high-priced car is damaged the amount of damage has an exponential distribution with mean 50,000, and the insurance pays the amount of damage above a deductible 2,000. The low-priced car is driven 80% of the time, so the insurer assumes that if damage occurs to a car, there is an 80% chance that it is the low-priced car. Determine the expected amount that the insurer pays given that the insurer makes a payment.

(A) Less than 18,000
(B) At least 18,000, but less than 19,000
(C) At least 19,000, but less than 20,000
(D) At least 20,000, but less than 21,000
(E) At least 21,000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 231 -->

216
Section 14 Combined Limit And Deductible

22. ☑ A company risk manager manages a risk represented by the loss random variable $X$. The company gives the risk manager an incentive to keep losses low. The incentive is a bonus payment equal to 100 plus 50% of the amount by which the loss is below 500 if the loss is below 500, and 20% of the amount by which the loss is below 1000, if the loss is between 500 and 1000. $X$ has a Pareto distribution with $\alpha = 2, \theta = 2000$. Determine the expected bonus payment received by the risk manager.

(A) Less than 40
(B) At least 40, but less than 80
(C) At least 80, but less than 120
(D) At least 120, but less than 160
(E) At least 200

23. ☑ An aggregate claims random variable $S$ has a compound distribution for which the frequency has a geometric distribution, and the severity distribution is

$$
X = \left\{ \begin{array}{l l} 1 &amp; \text{prob. } q \\ 2 &amp; \text{prob. } 1 - q \end{array} \right..
$$

The mean of $S$ is 2.55 and the expected cost per loss with a deductible of 1 is 1.95.

Find the expected cost per loss with a deductible of 2.

(A) 1.3
(B) 1.4
(C) 1.5
(D) 1.6
(E) 1.7

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 232 -->

Section 14 Problem Set Solutions
217

# Section 14 Problem Set Solutions

1. $Var[Y] = E[(X \wedge u)^2] - E[(X \wedge d)^2] - 2dE[X \wedge u] + 2dE[X \wedge d] - \left[E(X \wedge u) - E(X \wedge d)\right]^2$

$$
E [ X \wedge u ] = \int_ {0} ^ {u} \frac {x}{1 0 0 0} d x + u [ 1 - \frac {u}{1 0 0 0} ] = u - \frac {u ^ {2}}{2 0 0 0} = 3 7 5, E [ X \wedge d ] = d - \frac {d ^ {2}}{2 0 0 0} = 9 5
$$

$$
\begin{array}{l} E [ (X \wedge u) ^ {2} ] = \int_ {0} ^ {u} \frac {x ^ {2}}{1 0 0 6} d x + u ^ {2} [ 1 - \frac {u}{1 0 0 0} ] = u ^ {2} - \frac {2 u ^ {2}}{3 0 0 0} = 1 6 6, 6 6 7, E [ (X \wedge d) ^ {2} ] = d ^ {2} - \frac {2 d ^ {3}}{3 0 0 0} = 9, 3 3 3 \\ \rightarrow V a r [ Y ] = 1 6 6, 6 6 7 - 9, 3 3 3 - 2 (1 0 0) (3 7 5) + 2 (1 0 0) (9 5) - (3 7 5 - 9 5) ^ {2} = 2 2, 9 3 4 \\ \end{array}
$$

Answer D

2. The mean excess loss with deductible $d$ is

$$
e (d) = \frac {E [ X ] - E [ X \wedge d ]}{1 - F (d)} = \frac {5 0 0 - d + \frac {d ^ {2}}{2 0 0 0}}{1 - \frac {d}{1 0 0 0}} = \frac {(5 0 0 - \frac {d}{2}) (1 - \frac {d}{1 0 0 0})}{1 - \frac {d}{1 0 0 0}} = 5 0 0 - \frac {d}{2}
$$

and with deductible $d'$ it is $e(d') = 500 - \frac{d'}{2} = \frac{1}{2} (500 - \frac{d}{2}) \rightarrow d' = 500 + \frac{d}{2}$

Answer E

3. For the franchise deductible $d$ with no policy limit

$$
Y _ {A} = \left\{ \begin{array}{l l} \text {undefined} &amp; \text {if } X \leq d \\ X &amp; \text {if } X > d \end{array} \right.
$$

and

$$
Y _ {A} = \left\{ \begin{array}{l l} 0 &amp; \text {if } y \leq d \\ \frac {f _ {X} (y)}{1 - F _ {X} (d)} &amp; \text {if } y > d \end{array} \right. \to E [ Y _ {A} ] = \frac {\int_ {A} ^ {\infty} x f _ {X} (x) d x}{1 - F _ {X} (x)}
$$

and the numerator is

$$
\begin{array}{l} \int_ {d} ^ {\infty} x \times f _ {X} (x) d x = \int_ {0} ^ {\infty} x \times f _ {X} (x) d x - \int_ {0} ^ {d} x \times f _ {X} (x) d x \\ = E [ X ] - \left[ E [ X \wedge d ] - d (1 - F _ {X} (x)) \right] \\ = E [ X ] - E [ X \wedge d ] + d [ 1 - F _ {X} (d) ] \\ \end{array}
$$

so that

$$
E \left[ Y _ {A} \right] = \frac {E [ X ] - E [ X \wedge d ]}{1 - F _ {X} (d)} + d
$$

For the ordinary deductible with maximum covered loss $u$,

$$
Y _ {B} = \left\{ \begin{array}{l l} \text {undefined} &amp; \text {if } X \leq d \\ X - d &amp; \text {if } d < X < u \\ u - d &amp; \text {if } X \geq u \end{array} \right.
$$

and

$$
f _ {Y _ {B}} (y) = \left\{ \begin{array}{l l} \frac {f _ {X} (y + d)}{1 - F _ {X} (d)} &amp; \text {if } y \leq u - d \\ \frac {1 - F _ {X} (u)}{1 - F _ {X} (d)} &amp; \text {if } y = u - d \end{array} \right. \to E [ Y _ {B} ] = \frac {E [ X \wedge u ] - E [ X \wedge d ]}{1 - F _ {X} (d)}
$$

(this expectation is in the notes in a general form for a payment that has coinsurance factor $\alpha$ and inflation rate $r$). Then $E[Y_A] - E[Y_B] = \frac{E[X] - E[X \wedge u]}{1 - F_X(d)} + d$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 233 -->

218
Section 14 Combined Limit And Deductible

4. (a) $Y_{L} = 0$ if $X \leq d$ (prob. $1 - e^{-d / \theta}$), and $Y_{L} = u - d$ if $X > u$ (prob. $e^{-u / \theta}$)

$$
F_{Y_{L}}(y) = P[Y^{*} \leq y] =
\begin{cases}
1 - e^{-d / \theta} &amp; \text{if } y = 0 \ (x \leq d) \\
1 - e^{-(y + d) / \theta} &amp; \text{if } 0 < y < u - d \ (d < x < u) \\
1 &amp; \text{if } y > u - d \ (x \geq u)
\end{cases}
$$

$$
f_{Y_{L}}(y) =
\begin{cases}
1 - e^{-d / \theta} &amp; \text{if } y = 0 \ (x \leq d) \\
\frac{1}{\theta} e^{-(y + d) / \theta} &amp; \text{if } 0 < y < u - d \ (d < x < u) \\
e^{-u / \theta} &amp; \text{if } y = u - d \ (x \geq u) \\
0 &amp; \text{if } y > u - d
\end{cases}
$$

(b) $F_{Y_P}(y) =
\begin{cases}
0 &amp; \text{if } y = 0 \ (x \leq d) \\
\frac{F_X(y + d) - F_X(d)}{1 - F_X(d)} = 1 - e^{-y / \theta} &amp; \text{if } 0 < y < u - d \ (d < x < u) \\
1 &amp; \text{if } y \geq u - d \ (x \geq u)
\end{cases}
$$

$$
f_{Y_P}(y) =
\begin{cases}
\frac{f_X(y + d)}{1 - F_X(d)} = \frac{1}{\theta} e^{-y / \theta} &amp; \text{if } 0 \leq y < u - d \ \text{(density)} \\
\frac{1 - F_X(u)}{1 - F_X(d)} = e^{-(u - d) / \theta} &amp; \text{if } y = u - d \ \text{(a point of probability)} \\
0 &amp; \text{if } y > u - d
\end{cases}
$$

5. Expected insurer payment per loss is

$$
\begin{aligned}
E[X \wedge u] - E[X \wedge d] &amp;= \int_{d}^{u} [1 - F(t)] \, dt = \int_{d}^{u} e^{-t / \theta} \, dt = \theta [e^{-d / \theta} - e^{-u / \theta}] \\
&amp;\to \theta [e^{-1000 / \theta} - e^{-2000 / \theta}] = 477.30.
\end{aligned}
$$

Expected insurer cost per payment made is

$$
\begin{aligned}
\frac{E[X \wedge u] - E[X \wedge d]}{1 - F(d)} &amp;= \frac{\theta [e^{-d / \theta} - e^{-u / \theta}]}{e^{-d / \theta}} = \theta [1 - e^{-(u - d) / \theta}] = \theta e^{d / \theta} [e^{-d / \theta} - e^{-u / \theta}] \\
&amp;\to \theta e^{1000 / \theta} [e^{-1000 / \theta} - e^{-2000 / \theta}] = 786.94.
\end{aligned}
$$

Then $e^{1000 / \theta} = \frac{786.94}{477.30} = 1.6487 \to \theta = 2000 = E[X]$. Alternatively, note that since

$ECP = \frac{ECL}{1 - F(d)}$, we get $1 - F(d) = .6065 = e^{-d / \theta} = e^{-1000 / \theta}$, from which we get $\theta$ more quickly.

Answer D

6. The original loss distribution is exponential with a mean of $\theta = 5,000$.

The expected cost per claim after the deductible and limit are imposed is $E[X \wedge 25,000] - E[X \wedge 500]$. From the FAM Exam Tables we see that for the exponential distribution with parameter $\theta$, $E[X \wedge c] = \theta (1 - e^{-c / \theta})$.

Therefore, $E[X \wedge 25,000] = 5,000(1 - e^{-25,000 / 5,000}) = 4,966.31$ and

$$
E[X \wedge 500] = 5,000(1 - e^{-500 / 5,000}) = 475.81, \text{ so that}
$$

$$
E[X \wedge 25,000] - E[X \wedge 500] = 4,490.50.
$$

This is the expected cost per claim after the deductible and limit are imposed.

The average savings per claim is $5,000 - 4,490.50 = 509.50$.

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 234 -->

Section 14 Problem Set Solutions
219

7. The distribution of cost per payment can be formulated in terms of the original loss distribution $X$, after taking into account the maximum covered loss and deductible.

If $Y$ is the random variable of amount paid by the insurer on a loss of amount $X$, then

$$
Y = \begin{cases}
0, &amp; X \leq 5000 \\
X - 5000 &amp; 5000 < X < 25,000 \\
20,000 &amp; 25,000 \leq X \leq 50,000
\end{cases}
$$

where $X$ has a uniform distribution on $[0, 50,000]$.

$$
E[Y_P] = \frac{E[Y_L]}{1 - F(5000)} = \frac{\int_{5000}^{25000} (x - 5000) f_X(x) \, dx + 20,000 \times P[X \geq 25,000]}{P[X \geq 5000]}
$$

Since $X$ has a uniform distribution on the interval $[0, 50,000]$, the density function of $f$ is $f_X(x) = .00002$, and $P[X \geq 25,000] = .5$, $P[X \geq 5000] = .9$.

The expectation becomes $\frac{\int_{5000}^{25,000} (x - 5000)(.00002) \, dx + 20,000 \times (.5)}{(.9)} = \frac{4000 + 10,000}{.9} = 15,556$.

Alternatively, using $F(X) = \frac{x}{25,000}$, we get $E[Y_L] = \int_{5,000}^{25,000} [1 - \frac{x}{50,000}] \, dx = 14,000$ and then $E[Y_P] = \frac{E[Y_L]}{1 - F(5000)} = \frac{14,000}{.9} = 15,556$.

Answer B

8. $X$ is the annual repair cost. The insurance pays $0.8 \times (X - 1000)$ up to a payment of $0.8 \times (6000 - 1000) = 4000$, which occurs if repair costs are 6000, and Michael pays 2000 if repair costs are 6000. Michael pays all of the next 8000 of repair costs, so if costs are 14,000, Michael pays 10,000.

If costs are above 14,000, insurance pays $0.9 \times (X - 14,000)$.

The insurance pays

$$
\begin{aligned}
0.8 \times [(X - 1000)_+ - (X - 6000)_+] + 0.9 \times (X - 14,000)_+ \\
= 0.8 \times [(X \wedge 6000) - (X \wedge 1000)] + 0.9 \times [X - (X \wedge 14,000)].
\end{aligned}
$$

The expected insurance payment is

$$
0.8 \times [E[X \wedge 6000] - E[X \wedge 1000]] + 0.9 \times [E[X] - E[X \wedge 14,000]].
$$

For the Pareto distribution, $E[X \wedge d] = \frac{\theta}{\alpha - 1} \times [1 - (\frac{\theta}{d + \theta})^{\alpha - 1}]$ and $E[X] = \frac{\theta}{\alpha - 1}$.

The expected insurance payment is $0.8 \times [2727 - 833] + 0.9 \times [5000 - 3684] = 2700$.

Answer C

9. (a) Amount paid by insurer (cost per loss) is

$$
Y_L = \begin{cases}
0 &amp; \text{if } X \leq 40 \\
X - 40 &amp; \text{if } 40 < X \leq 60 \\
20 + 0.75 \times (X - 60) &amp; \text{if } 60 < X \leq 80 \\
35 &amp; \text{if } X > 80
\end{cases}
$$

$$
(X - 40)_+ = \begin{cases}
0 &amp; \text{if } X \leq 40 \\
X - 40 &amp; \text{if } X > 40
\end{cases}
\quad \text{is valid for } Y_L \text{ up to } X = 60.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 235 -->

Section 14 Combined Limit And Deductible

If we subtract $0.25 \times (X - 60)_{+}$, we get

$$
\begin{array}{l}
(X - 40)_{+} - .25(X - 60)_{+} \\
= \left\{
\begin{array}{ll}
0 &amp; \text{if } X \leq 40 \\
X - 40 &amp; \text{if } 40 < X \leq 60 \\
(X - 40) - .25(X - 60) = 20 + .75(X - 60) &amp; \text{if } X > 60
\end{array}
\right.
\end{array}
$$

If we then subtract $0.75 \times (X - 80)_{+}$, we get

$$
\begin{array}{l}
(X - 40)_{+} - 0.25 \times (X - 60)_{+} - 0.75 \times (X - 80)_{+} \\
= \left\{
\begin{array}{ll}
0 &amp; \text{if } X \leq 40 \\
X - 40 &amp; \text{if } 40 < X \leq 60 \\
20 + 0.75 \times (X - 60) &amp; \text{if } 60 < X \leq 80 \\
20 + 0.75 \times (X - 60) - 0.75 \times (X - 80) = 35 &amp; \text{if } X > 80
\end{array}
\right.
$$

This is the cost per payment made by the insurance.

This is $(X - 40)_{+} - 0.25 \times (X - 60)_{+} - 0.75 \times (X - 80)_{+}$

$$
\begin{array}{l}
= X - (X \wedge 40) - 0.25 \times [X - (X \wedge 60)] - 0.75 \times [X - (X \wedge 80)] \\
= 0.75 \times (X \wedge 80) + 0.25 \times (X \wedge 60) - (X \wedge 40)
\end{array}
$$

(b) Expected cost per payment $= E[Y_P] = \int_0^{35} y \times f_{Y_P}(y) \, dy$

$Y_L$'s distribution is $f_{Y_L}(0) = 0.4$, $f_{Y_L}(y) = 0.01$ for $0 < y \leq 20$,

$f_{Y_L}(y) = \frac{0.01}{0.75} = \frac{1}{75}$ for $20 < y < 35$, and $f_{Y_L}(35) = 0.20$.

$Y_P$'s distribution is the conditional distribution of $Y_L$ given that $Y_L > 0$.

We know $P[Y_L > 0] = .6$, so $f_{Y_P}(y) = \frac{0.01}{0.6}$ for $0 < y \leq 20$,

$f_{Y_P}(y) = \frac{1}{0.6 \times 75}$ for $20 < y < 35$, and $f_{Y_P}(35) = \frac{0.2}{0.6}$.

Then $E[Y_P] = \int_0^{20} y \times \frac{1}{60} \, dy + \int_{20}^{35} y \times \frac{1}{45} \, dy + 35 \times \frac{2}{6} = 3.33 + 9.17 + 11.67 = 24.17$.

Note that $E[Y_P] = \frac{E[Y_L]}{1 - F(40)} = \frac{14.5}{0.6} = 24.17$.

10. If the annual drug cost is 2250, then the insured pays $250 + (0.25)(2250 - 250) = 750$.

Since 3600 is 2850 greater than 750, the insured would reach a payment of 3600 when annual drug cost reaches $2250 + 2850 = 5100$. The plan pays $95\%$ of cost above 5350.

Suppose that $X$ is the annual drug cost. The plan pays the following amounts

$$
Y = \left\{
\begin{array}{ll}
0 &amp; \text{if } X \leq 250 \\
0.75 \times (X - 250) &amp; \text{if } 250 < X \leq 2250 \\
1500 &amp; \text{if } 2250 < X \leq 5100 \\
1500 + 0.95 \times (X - 5100) &amp; \text{if } X > 5100
\end{array}
\right.
$$

We can build up an expression for $Y$ in the following way

$$
0.75 \times \left[ (X \wedge 2250) - (X \wedge 250) \right] \text{ will pay} \left\{
\begin{array}{ll}
0 &amp; \text{if } X \leq 250 \\
0.75 \times (X - 250) &amp; \text{if } 250 < X \leq 2250 \\
1500 &amp; \text{if } X > 2250
\end{array}
\right.
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 236 -->

Section 14 Problem Set Solutions
221

Then $0.95 \times [X - (X \wedge 5100)]$ pays $0.95 \times (X - 5100)$ for $X > 5100$.

Therefore $Y = 0.75 \times [(X \wedge 2250) - (X \wedge 250)] + 0.95 \times [X - (X \wedge 5100)]$.

Then the expected annual payment is

$$
\begin{array}{l}
E[Y] = 0.75 \times [E(X \wedge 2250) - E(X \wedge 250)] + 0.95 \times [E(X) - E(X \wedge 5100)] \\
= 0.75 \times \left[ \frac{2000}{2 - 1} \times \left(1 - \left(\frac{2000}{2250 + 2000}\right) - \frac{2000}{2 - 1} \times \left(1 - \frac{2000}{250 + 2000}\right) \right. \right] \\
+ 0.95 \times \left[ \frac{2000}{2 - 1} - \frac{2000}{2 - 1} \times \left(1 - \frac{2000}{5100 + 2000}\right) \right] = 1163
\end{array}
$$

Answer C

11. (a) $E[X \wedge 80] = \int_0^{80} x \times f(x) \, dx + 80 \times [1 - F(80)]$

$$
\begin{array}{l}
= \int_0^{80} x \times 0.0002x \, dx + 80 \times \int_{80}^{100} 0.0002x \, dx \\
= \frac{512}{15} + 80 \times \frac{9}{25} = 62.93
\end{array}
$$

$$
\begin{array}{l}
\text{or } 1 - F(x) = 1 - 0.0001x^2 \\
\Rightarrow E[X \wedge 80] = \int_0^{80} [1 - F(x)] \, dx = \int_0^{80} [1 - 0.0001x^2] \, dx = 62.93
\end{array}
$$

(b) $Y_L = \begin{cases} 0 &amp; \text{if } X \leq 40 \\ X - 40 &amp; \text{if } X > 40 \end{cases}$

$$
f_{Y_L}(y) = \begin{cases} F(40) = .16 &amp; \text{if } y = 0, x \leq 40 \\ f(y + 40) = .0002(y + 40) &amp; \text{if } 0 < y < 60, 40 < x < 100 \end{cases}
$$

$$
E[Y_L] = \int_0^{60} y \times 0.0002 \times (y + 40) \, dy = 28.8
$$

$$
\text{or } E[Y_L] = \int_{40}^{100} [1 - F(x)] \, dx = \int_{40}^{100} [1 - 0.0001x^2] \, dx = 28.8
$$

(c) $F_{Y_P}(y) = P[Y_P \leq y] = P[Y_L \leq y \mid X > 40] = \frac{P[Y_L \leq y]}{1 - F(40)} = \frac{P[40 < X \leq y + 40]}{1 - F(40)}$

$$
= \frac{0.0001 \times [(y + 40)^2 - 40^2]}{.1 - 0.0001 \times 40^2} = \frac{0.0001}{.84} \times (y^2 + 80y) \text{ for } 0 < y < 60
$$

$$
E[Y_P] = \int_0^{60} \left[ 1 - \frac{0.0001}{0.84} \times (y^2 + 80y) \right] dy = 34.29
$$

From (b) $E[Y_L] = 28.8$, so $E[X - 40 \mid X > 40] = \frac{E[Y_L]}{1 - F_X(40)} = \frac{28.8}{0.84} = 34.29$.

(d) $E[Y_L] = \int_{40}^{80} x \times f(x) \, dx + 80 \times [1 - F(80)] = \int_{40}^{80} x \times 0.0002x \, dx + 80 \times \frac{9}{25} = 58.67$.

![img-4.jpeg](_assets/Section 14 Combined Limit And Deductible/p236-i0-img-4.jpeg)

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 237 -->

222
Section 14 Combined Limit And Deductible

12. In this case, $Y_L$ is 0 if the loss is less than 50,000, $Y_L = X$ if the loss is between 50,000 and 100,000, and $Y_L = 100,000$ if $X > 100,000$ (this is a franchise deductible of 50,000 with a maximum covered loss and policy limit of 100,000).

$$
\begin{aligned}
E[Y_L] &amp;= \int_{50,000}^{100,000} x \times f(x) \, dx + 100,000 \times [1 - F(100,000)] \\
&amp;= \int_{0}^{100,000} x \times f(x) \, dx - \int_{0}^{50,000} x \times f(x) \, dx + 100,000 \times [1 - F(100,000)] \\
&amp;= E[X \wedge 100,000] - (E[X \wedge 50,000] - 50,000 \times (1 - F[50,000]))
\end{aligned}
$$

(this follows from the relationship

$$
E[X \wedge c] = \int_{0}^{c} x \times f(x) \, dx + c \times [1 - F(c)]
$$

so that

$$
\int_{0}^{c} x \times f(x) \, dx = E[X \wedge c] - c \times [1 - F(c)]
$$

and therefore

$$
\int_{0}^{100,000} x \times f(x) \, dx + 100,000 \times [1 - F(100,000)] = E[X \wedge 100,000]
$$

and

$$
\int_{0}^{50,000} x \times f(x) \, dx = E[X \wedge 50,000] - 50,000 \times [1 - F(50,000)]
$$

Note that this policy has a combination of a maximum covered loss of 100,000 and a franchise deductible of 50,000

From the distribution tables, for the lognormal distribution, we have

$$
E[(X \wedge u)^k] = \exp(k\mu + \frac{k^2}{2}\sigma^2) \times \Phi\left(\frac{\log u - \mu - k\sigma^2}{\sigma}\right) + u^k \times [1 - F(u)]
$$

Therefore, with $k = 1$, $\mu = 10$ and $\sigma = 1$,

$$
E[X \wedge 100,000] = \exp(10 + \frac{1}{2}) \times \Phi\left(\frac{\log 100,000 - 10 - 1}{1}\right) + 100,000 \times [1 - F(100,000)]
$$

where

$$
F(100,000) = \Phi\left(\frac{\log 100,000 - 10}{1}\right)
$$

so that

$$
E[X \wedge 100,000] = e^{10.5} \times \Phi(.5129) + 100,000 \times [1 - \Phi(1.5129)] = 31,798.
$$

Also,

$$
\begin{aligned}
E[X \wedge 50,000] - 50,000(1 - F[50,000]) \\
= \exp(10 + \frac{1}{2}) \times \Phi\left(\frac{\log 50,000 - 10 - 1}{1}\right) = e^{10.5} \times \Phi(-.1802) = 15,544
\end{aligned}
$$

The insurer's expected annual payment is $31,798 - 15,544 = 16,254$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 238 -->

Section 14 Problem Set Solutions
223

13. In 2006 the deductible is $d = 100$ and the maximum covered loss is $u = 600$ (policy limit of $u - d = 500$). The expected cost per loss in 2006 is $E[X \wedge u] - E[X \wedge d]$, and the expected cost per payment is $\frac{E[X \wedge u] - E[X \wedge d]}{1 - F_X(d)}$.

For the exponential distribution with mean $\theta$, we have

$$
F_X(x) = 1 - e^{-x/\theta} \quad \text{and} \quad E[X \wedge x] = \theta(1 - e^{-x/\theta})
$$

The expected cost per payment in 2006 is

$$
\frac{E[X \wedge 600] - E[X \wedge 100]}{1 - F_X(100)} = \frac{1000(1 - e^{-600/1000}) - 1000(1 - e^{-100/1000})}{1 - (1 - e^{-100/1000})} = 1000(1 - e^{-500/1000})
$$

In 2007 the loss random variable is $Y = 1.05X$. The exponential distribution is a scale distribution, which means that a constant multiple is also exponential with a scaled mean.

Therefore, $Y$ has an exponential distribution with mean 1050.

The expected cost per payment in 2007 (same deductible and policy limit as 2006)

$$
\frac{E[Y \wedge 600] - E[Y \wedge 100]}{1 - F_Y(100)} = \frac{1050(1 - e^{-600/1050}) - 1050(1 - e^{-100/1050})}{1 - (1 - e^{-100/1050})} = 1050(1 - e^{-500/1050})
$$

The ratio of expected cost per payment in 2007 to that of 2006 is $\frac{1050(1 - e^{-500/1050})}{1000(1 - e^{-500/1050)}} = 1.011$, an increase of $1.1\%$ from 2006 to 2007.

An alternative way to find the expected cost per payment in 2007 is as follows.

If $Y = (1 + r)X$ and a maximum covered loss of $u$ is applied to $Y$, then it is possible to formulate the expected cost per loss for $Y$ in terms of $X$: $E[Y \wedge u] = (1 + r)E[X \wedge \frac{u}{1 + r}]$.

Also, the distribution function of $Y$ is $F_Y(y) = F_X\left(\frac{y}{1 + r}\right)$.

If there is a policy deductible of $d$ and a maximum covered loss of $u$ applied to $Y$, then the expected cost per loss is

$$
E[Y \wedge u] - E[Y \wedge d] = (1 + r)(E[X \wedge \frac{u}{1 + r}] - E[X \wedge \frac{d}{1 + r}])
$$

The expected cost per payment is $\frac{E[Y \wedge u] - E[Y \wedge d]}{1 - F_Y(d)} = \frac{(1 + r)(E[X \wedge \frac{u}{1 + r}] - E[X \wedge \frac{d}{1 + r}])}{1 - F_X\left(\frac{d}{1 + r}\right)}$.

Applying this to exponential random variable $X$ with $r = .05, \theta = 1000, d = 100$ and $u = 600$, we get an expected cost per payment in 2007 of

$$
\frac{(1.05)(E[X \wedge \frac{600}{1.05}] - E[X \wedge \frac{100}{1.05}])}{1 - F_X\left(\frac{100}{1.05}\right)} = \frac{(1.05)[1000(1 - e^{-600/1050}) - 1000(1 - e^{-100/1050})]}{1 - (1 - e^{-100/1050})}
$$

This reduces to the same expression as the first approach.

14. The policy limit is 22, with maximum reimbursement of 11 (after deductible of 11) occurring if the loss is above 22. The expected reimbursement in 2000 is

$$
E[X \wedge 22] - E[X \wedge 11] = 18.1 - 10.95 = 7.15.
$$

In 2001, the loss is $Y = 1.1X$. The deductible of 11 is reached when $Y$ is 11, or equivalently, when $X$ is $\frac{11}{1.1} = 10$, and in a similar way, the limit is reached when $Y = 22$ (or $X = 20$).

Since $Y = 1.1X$, we have expected reimbursement in 2001

$$
(1.1)(E[X \wedge 20] - E[X \wedge 10]) = 1.1(17.25 - 10.00) = 7.975.
$$

The ratio is $\frac{7.975}{7.15} = 1.115$.

Answer D

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 239 -->

224 Section 14 Combined Limit And Deductible

15. The annual crediting rate is $75\%$ of the annual index return $X$, subject to a minimum guaranteed rate of $3\%$. The annual credit rating $Y$ is

$$
Y = \begin{cases}
3 &amp; \text{if } 0.75X \leq 3 \\
0.75X &amp; \text{if } 0.75X > 3
\end{cases}
= \begin{cases}
3 &amp; \text{if } X \leq 4 \\
0.75X &amp; \text{if } X > 4
\end{cases}
= 3 + \begin{cases}
0 &amp; \text{if } X \leq 4 \\
0.75X - 3 &amp; \text{if } X > 4
\end{cases}
= 3 + (0.75X - 3)_+ = 3 + 0.75X - (0.75X \wedge 3)
$$

Since $X$ is normal with mean $8\%$ and standard deviation $16\%$, using the values in the table, we have the expected annual credit rate is

$$
3 + 0.75 \times E[X] - E[0.75X \wedge 3] = 3 + 6 - 0.75 \times E[X \wedge 4] = 9 - 0.75 \times (-0.58) = 9.435
$$

Answer B

16. $X \wedge a = \begin{cases}
X &amp; \text{if } X \leq a \\
a &amp; \text{if } X > a
\end{cases}$, this is insurance with a limit of $a$

$$
(X - b)_+ = \begin{cases}
0 &amp; \text{if } X \leq b \\
X - b &amp; \text{if } X > b
\end{cases}, \text{ this is insurance with a deductible of } b
$$

$$
(X - c)_+ = \begin{cases}
0 &amp; \text{if } X \leq c \\
X - c &amp; \text{if } X > c
\end{cases}, \text{ this is insurance with a deductible of } c
$$

$$
.8 \times (X \wedge a) = \begin{cases}
0.8X &amp; \text{if } X \leq a \\
0.8a &amp; \text{if } X > a
\end{cases}, \quad
0.6 \times (X - b)_+ = \begin{cases}
0 &amp; \text{if } X \leq b \\
0.6(X - b) &amp; \text{if } X > b
\end{cases},
$$

$$
0.4 \times (X - c)_+ = \begin{cases}
0 &amp; \text{if } X \leq c \\
0.4(X - c) &amp; \text{if } X > c
\end{cases},
$$

Combining these insurance payments results is

$$
0.8 \times (X \wedge a) + 0.6 \times (X - b)_+ - 0.4 \times (X - c)_+
$$

$$
= \begin{cases}
0.8X &amp; \text{if } X \leq a \\
0.8a &amp; \text{if } a < X \leq b \\
0.8a + 0.6(X - b) &amp; \text{if } b < X \leq c \\
0.8a + 0.6(X - b) - 0.4(X - c) = 0.8a - 0.6b + 0.4c + 0.2X &amp; \text{if } X > c
\end{cases}
$$

Answer B

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 240 -->

Section 14 Problem Set Solutions
225

17. This year the insurer's expected payment per loss is

$$
E[X \wedge 5000] = \frac{\theta}{\alpha - 1} \times \left[1 - \left(\frac{\theta}{5000 + \theta}\right)^{\alpha - 1}\right] = \frac{2000}{2 - 1} \times \left[1 - \frac{2000}{5000 + 2000}\right] = 1428.57.
$$

Next year the insurer pays 80% of $E[1.04X \wedge 5000] - E[1.04X \wedge 100]$.

$$
E[1.04X \wedge 5000] = 1.04 \times E\left[X \wedge \frac{5000}{1.04}\right] = (1.04)\left(\frac{2000}{2 - 1}\right)\left[1 - \frac{2000}{\frac{5000}{1.04} + 2000}\right] = 1468.93, \text{ and}
$$

$$
E[1.04X \wedge 100] = 1.04 \times E\left[X \wedge \frac{100}{1.04}\right] = (1.04)\left(\frac{2000}{2 - 1}\right)\left[1 - \frac{2000}{\left(\frac{100}{1.04} + 2000\right)}\right] = 95.41.
$$

The insurer's expected payment per loss next year is $0.8 \times [1468.93 - 95.41] = 1098.82$.

The decrease is $1428.57 - 1098.82 = 329.75$, which is $\frac{329.75}{1428.57} = .231$, a 23.1% decrease.

Answer B

18. $Y_{L} = \begin{cases} 0 &amp; \text{if } X \leq 40 \\ X - 40 &amp; \text{if } 40 < X \leq 60 \\ 20 + 0.75(X - 60) &amp; \text{if } 60 < X \leq 80 \\ 35 &amp; \text{if } X > 80 \end{cases}$

$$
\begin{aligned}
E[Y_{L}] &amp;= \int_{40}^{60} (x - 40) \times .01\,dx + \int_{60}^{80} [20 + 0.75(x - 60)] \times 0.01\,dx + \int_{80}^{100} 35 \times 0.01\,dx \\
&amp;= 2 + 5.5 + 7 = 14.5.
\end{aligned}
$$

Answer D

19. $\int_{25}^{75} 0.6 \times (x - 25) \times 0.01\,dx + \int_{75}^{100} (x - 25) \times 0.01\,dx = 7.5 + 15.625 = 23.125$ is expected cost per loss. Expected cost per payment is $\frac{23.125}{P[X > 25]} = \frac{23.125}{0.75} = 30.83$.

Answer C

20. Bonus = .75 × $\begin{cases} 60 - X &amp; \text{if } X < 60 \\ 0 &amp; \text{if } X > 60 \end{cases} = 0.75 \times [60 - (X \wedge 60)]$

$$
\begin{aligned}
E[Bonus] &amp;= 0.75 \times [60 - E[X \wedge 60]] &amp;= 0.75 \times \left[60 - \left[\int_{0}^{60} x \times 0.01\,dx + 60 \times P[X > 60]\right]\right] \\
&amp;= 0.75 \times [60 - (18 + 24)] &amp;= 13.5 \text{ or}
\end{aligned}
$$

$$
E[\text{Bonus}] = 0.75 \times \int_{0}^{60} (60 - x) \times 0.01\,dx = 13.5
$$

Answer D

21. The expected cost to the insurer, given that a payment is made is

Expected Insurer Payment

Probability That Insurer Makes a Payment

The expected insurer payment when damage occurs is

$$
\begin{aligned}
0.8 \times E[(X_{1} - 1000)_{+}] + 0.2 \times E[(X_{2} - 2000)_{+}] \\
= 0.8 \times 10,000e^{-1000/10,000} + 0.2 \times 50,000e^{-2000/50,000} = 16,847,
\end{aligned}
$$

where $X_{1}$ is exponential with mean 10,000 and $X_{2}$ is exponential with mean 50,000.

The probability that the insurer will have to make a payment when damage occurs is the probability that the damage is above the deductible. This is

$$
0.8 \times P[X_{1} > 1000] + 0.2 \times P[X_{2} > 2000] = 0.8e^{-.1} + 0.2e^{-.04} = 0.916.
$$

The expected cost to the insurer, given that a payment is made is $\frac{16,847}{0.916} = 18,392$.

Answer B

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 241 -->

Section 14 Combined Limit And Deductible

22. The bonus is $0.5 \times (500 - X) + 100$ if $X < 500$

and it is $0.2 \times (1000 - X)$ if $500 \leq X < 1000$ (and it is 0 if $X \geq 1000$).

We can formulate this as

$$
\left\{ \begin{array}{l l} .5(500 - X) + 100 &amp; \text{if } X < 500 \\ 0 &amp; \text{if } X \geq 500 \end{array} \right. + \left\{ \begin{array}{l l} 0 &amp; \text{if } X < 500 \\ .2(1000 - X) &amp; \text{if } 500 \leq X < 1000 \\ 0 &amp; \text{if } X \geq 1000 \end{array} \right.
$$

This can be reformulated as

$$
\left\{ \begin{array}{l l} .5(500 - X) + 100 - .2(1000 - X) &amp; \text{if } X < 500 \\ 0 &amp; \text{if } X \geq 500 \end{array} \right. + \left\{ \begin{array}{l l} .2(1000 - X) &amp; \text{if } X < 500 \\ .2(1000 - X) &amp; \text{if } 500 \leq X < 1000 \\ 0 &amp; \text{if } X \geq 1000 \end{array} \right.
$$

$$
= \left\{ \begin{array}{l l} .3(500 - X) &amp; \text{if } X < 500 \\ 0 &amp; \text{if } X \geq 500 \end{array} \right. + \left\{ \begin{array}{l l} .2(1000 - X) &amp; \text{if } X < 1000 \\ 0 &amp; \text{if } X \geq 1000 \end{array} \right.
$$

$$
= 0.3 \times [500 - (X \wedge 500)] + 0.2 \times [1000 - (X \wedge 1000)] = 350 - 0.3 \times (X \wedge 500) - 0.2 \times (X \wedge 1000).
$$

For the given Pareto distribution, the expected value is

$$
350 - 0.3 \times \left(\frac{2000}{2 - 1}\right) \times \left[1 - \left(\frac{2000}{500 + 2000}\right)^{2 - 1}\right] - 0.2 \times \left(\frac{2000}{2 - 1}\right) \times \left[1 - \left(\frac{2000}{1000 + 2000}\right)^{2 - 1}\right] = 96.7.
$$

Answer C

23. Let us denote the geometric distribution parameter with the usual notation $\beta$.

Then $E[N] = \beta$ and $E[X] = q + 2(1 - q) = 2 - q$,

and $E[S] = E[N] \times E[X] = \beta \times (2 - q) = 2.55$.

$$
E[S \wedge 1] = 1 \times P[S \geq 1] = 1 - P[S = 0] = 1 - P(N = 0) = 1 - \frac{1}{1 + \beta}.
$$

We are given that $E[(S - 1)_+] = 1.95$, so that

$$
E[(S - 1)_+] = E[S] - E[S \wedge 1] = \beta \times (2 - q) - [1 - \frac{1}{1 + \beta}] = 1.95.
$$

It follows that $1.55 + \frac{1}{1 + \beta} = 1.95$ from which we get $\beta = 1.5$, and then from $\beta \times (2 - q) = 2.55$ we get $q = 0.3$. The expected cost per loss with a deductible of 2 is

$$
E[(S - 2)_+] = E[S] - E[S \wedge 2] = 2.55 - [1 \times f_S(1) + 2 \times P[S \geq 2]].
$$

$$
f_S(1) = P[S = 1] = P[N = 1] \times P[X = 1] = \frac{\beta}{(1 + \beta)^2} \times q = \frac{1.5}{(2.5)^2} \times 0.3 = 0.072,
$$

$$
\text{and } P[X \geq 2] = 1 - f_S(0) - f_S(1) = 1 - 0.4 - 0.072 = 0.528.
$$

Then $E[(S - 2)_+] = 2.55 - [0.072 + 2 \times 0.528] = 1.422$.

Answer B

![img-5.jpeg](_assets/Section 14 Combined Limit And Deductible/p241-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022
