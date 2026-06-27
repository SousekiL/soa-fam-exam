<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 4 Life Annuities -->



<!-- page 160 -->

# Chapter 4

# Life Annuities

## Objectives

1. To understand the specifications of some simple life annuities
2. To calculate APVs for different life annuities
3. To draw relations between life annuities and life insurances
4. To apply recursion formulas for discrete life annuities
5. To relate continuous, discrete and mthly life annuities

The annuities you studied in Exam FM were annuities certain, in which all annuity payments were guaranteed to be made. In this chapter, we will generalize annuities certain to life annuities. Pensions, for example, are life annuities. A pensioner gets monthly payments, but the payments will stop at the pensioner's death. Similar to annuities certain, life annuities could be continuous, discrete or $m$thly. First, let us focus on continuous life annuities.

## 4.1 Continuous Life Insurances

### Whole Life Annuities

Let us begin with a review of continuous annuities certain, which you learnt in Exam FM. The diagram below illustrates a continuous annuity certain with a payment rate of $1 and a term of $n$ years.

![img-0.jpeg](_assets/Chapter 4 Life Annuities/p160-i0-img-0.jpeg)

The present value (at time 0) of this annuity is given by

$$
\bar{a}_{\overline{7}0} = \int_{0}^{n} v^{t} \, \mathrm{d}t = \frac{1 - v^{n}}{\delta}.
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 161 -->

148 Chapter 4 Life Annuities

The bar above $a$ indicates that the payments are made continuously, while the subscript $\overline{n}$ indicates that the annuity has a duration of $n$ years.

For a *continuous whole life annuity* on $(x)$, the length of time over which the payments are made is $T_x$, the random future lifetime of $(x)$. The payments from such an annuity (with an assumed payment rate of $1 per annum) are illustrated in the following diagram.

![img-1.jpeg](_assets/Chapter 4 Life Annuities/p161-i0-img-1.jpeg)

As you see, we just replaced $n$ with $T_x$. The present value of the payments is therefore

$$
Y = \bar{a}_{\overline{T_x}} = \frac{1 - v^{T_x}}{\delta}, \quad T_x \geq 0.
$$

The present value is random, because it depends on the future lifetime random variable $T_x$. From now on, we use $Y$ to denote the present value random variable for a life annuity with a payment rate of $1 per annum.

We are, of course, interested in values of $E(Y)$ and $\operatorname{Var}(Y)$. First, let us focus on $E(Y)$, the actuarial present value. We can calculate $E(Y)$ by integrating out the product of the random variable $Y$ and the probability density function of $T_x$. That is,

$$
E(Y) = \int_{0}^{\infty} \bar{a}_{\overline{n}} f_x(t) \, dt = \int_{0}^{\infty} \bar{a}_{\overline{n}t} p_x \mu_{x+t} \, dt.
$$

This formula, however, is not the best way to calculate $E(Y)$. By integration by parts, we can show that $E(Y)$ can be expressed alternatively:

$$
E(Y) = \int_{0}^{\infty} v^{t}t p_x \, dt.
$$

This alternative formula is much easier to memorize and to work with. It can be interpreted easily as follows.

- The payment over a very small time interval $t$ to $t + dt$ is $dt$.
- The appropriate discount factor for this payment is $v^t$.
- To get this payment, the individual has to survive to time $t$, with a probability $t p_x$.
- The APV of this payment is therefore $v^t t p_x \, dt$.
- The APV of the entire annuity is the sum of the APVs of all payments. So we need to integrate from 0 to $\infty$.

Of course, if there is a limiting age, then you should replace $\infty$ with $\omega - x$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 162 -->

4.1 Continuous Life Insurances
149

We denote $\operatorname{E}(Y)$ for a whole life annuity on $(x)$ with a payment rate of $1 per annum by $\bar{a}_x$. The subscript $x$ indicates the age when the annuity begins, while the bar above $a$ indicates that the payments are made continuously. It is important not to confuse symbols for life annuities with symbols for annuities certain. As an example, $\bar{a}_{30}$ and $\bar{a}_{\overline{30}\overline{0}}$ are two totally different things:

A continuous whole life annuity on a person age 30
![img-2.jpeg](_assets/Chapter 4 Life Annuities/p162-i0-img-2.jpeg)
The subscript 30 indicates the age at issue is 30

A continuous annuity certain with a term of 30 years
![img-3.jpeg](_assets/Chapter 4 Life Annuities/p162-i1-img-3.jpeg)
vs.
The subscript 30 indicates the length of the payment stream is 30

Mathematically, $\bar{a}_{30} = \operatorname{E}(\bar{a}_{\overline{T_{30}}}) = \int_0^\infty v^t t p_{30} \, \mathrm{d}t$, while $\bar{a}_{\overline{30}} = \frac{1 - v^{30}}{\delta}$. Remember their difference!

We then proceed to the calculation of $\operatorname{Var}(Y)$. Sadly, we do not have $\operatorname{E}(Y^2)$ evaluated at $\delta$ being equal to $\operatorname{E}(Y)$ evaluated at $2\delta$. That is,

$$
\operatorname{Var}(Y) \neq {}^2 \bar{a}_x - (\bar{a}_x)^2.
$$

To calculate $\operatorname{Var}(Y)$, we should consider the relationship between $Y$ and $Z$, which we now explain. Since $Y = \frac{1 - v^{T_x}}{\delta}$ for $T_x \geq 0$, we have the following relationship:

$$
Y = \frac{1 - Z}{\delta},
$$

where $Z = v^{T_x}$ for $T_x \geq 0$ is the present value random variable for a continuous whole life insurance of $1 on (x)$. We call this the "Y-Z relation".

The $Y-Z$ relation is extremely useful. First, by taking expectation on both sides, we obtain

$$
\bar{a}_x = \frac{1 - \bar{A}_x}{\delta}.
$$

This formula allows you to calculate the APV of a whole life annuity when you know the APV of a whole life insurance, and vice versa. Second, by taking variance on both sides, we obtain

$$
\operatorname{Var}(Y) = \operatorname{Var}\left(\frac{1 - Z}{\delta}\right) = \frac{\operatorname{Var}(Z)}{\delta^2} = \frac{2 \bar{A}_x - \bar{A}_x^2}{\delta^2}.
$$

There is an alternative formula that expresses the variance in terms of life annuities, though. Let ${}^2\bar{a}_x$ be the APV of the whole life annuity calculated based on a double force of interest. Then it follows that $\bar{A}_x = 1 - \delta \bar{a}_x$ and ${}^2\bar{A}_x = 1 - 2\delta^2\bar{a}_x$, and some simple algebra would give

$$
\operatorname{Var}(Y) = \frac{2}{\delta} \left(\bar{a}_x - {}^2 \bar{a}_x\right) - (\bar{a}_x)^2,
$$

which is very different from ${}^2\bar{a}_x - (\bar{a}_x)^2$.

The formula above, however, is generally not as useful as $\operatorname{Var}(Y) = \frac{2\bar{A}_x - \bar{A}_x^2}{\delta^2}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 163 -->

150 Chapter 4 Life Annuities

# Example 4.1.

You are given:

(i) $\mu_{x} = \mu$ for all $x\geq 0$.

(ii) The force of interest is $\delta$.

Express the following in terms of $\mu$ and $\delta$.

(a) $\bar{a}_x$

(b) $\operatorname{Var}(Y)$, where $Y$ is the present value random variable for a continuous whole life annuity on $(x)$ with a payment rate of $1 per annum.

## Solution:

(a) We may approach this problem in two different ways. The first method is to calculate the quantity by integration:

$$
\begin{aligned}
\bar{a}_x &amp;= \int_0^\infty v_t^t p_x \, dt \\
&amp;= \int_0^\infty e^{-\delta t} e^{-\mu t} \, dt \\
&amp;= \int_0^\infty e^{-(\delta + \mu)t} \, dt \\
&amp;= \left. \frac{-1}{\mu + \delta} e^{-(\delta + \mu)t} \right|_0^\infty \\
&amp;= \frac{1}{\mu + \delta}.
\end{aligned}
$$

The second method is to use the “$Y$-$Z$” relation and the fact that $\bar{A}_x = \frac{\mu}{\mu + \delta}$ when the force of mortality is constant. This gives

$$
\bar{a}_x = \frac{1 - \bar{A}_x}{\delta} = \frac{1 - \frac{\mu}{\mu + \delta}}{\delta} = \frac{1}{\mu + \delta}.
$$

(b) We make use of the $Y - Z$ relation, which gives

$$
\begin{aligned}
\operatorname{Var}(Y) &amp;= \frac{^2 \bar{A}_x - \bar{A}_x^2}{\delta^2} \\
&amp;= \frac{1}{\delta^2} \left( \frac{\mu}{\mu + 2\delta} - \left( \frac{\mu}{\mu + \delta} \right)^2 \right).
\end{aligned}
$$

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 164 -->

4.1 Continuous Life Insurances
151

## Example 4.2. ☑ [Course 3 Fall 2001 #3]

For a continuous whole life annuity of 1 on $(x)$, you are given:

(i) $T_x$ is the future lifetime random variable for $(x)$.

(ii) The force of interest and force of mortality are equal and constant.

(iii) $\bar{a}_x = 12.50$

Calculate the standard deviation of $\bar{a}_{\overline{T_x}}$. (A) 1.67 (B) 2.50 (C) 2.89 (D) 6.25 (E) 7.22

**Solution:** Note that $Y = \bar{a}_{\overline{T_x}}$ is the present value random variable for a whole life annuity of 1 on $(x)$. We are given that $\mu = \delta$. Hence,

$$
\bar{a}_x = \frac{1}{\mu + \delta} = \frac{1}{2\mu} = 12.5,
$$

which means $\mu = \delta = 0.04$.

[In the above, we made use of the result from part (a) of Example 4.1.]

Also,

$$
\bar{A}_x = \frac{\mu}{\mu + \delta} = \frac{\mu}{2\mu} = \frac{1}{2} \quad \text{and} \quad {}^2\bar{A}_x = \frac{\mu}{\mu + 2\delta} = \frac{\mu}{3\mu} = \frac{1}{3}.
$$

As a result,

$$
\operatorname{Var}(Y) = \frac{ {}^2\bar{A}_x - \bar{A}_x^2}{\delta^2} = \frac{1}{0.04^2} \left( \frac{1}{3} - \frac{1}{2^2} \right) = 52.0833.
$$

The standard deviation is $\sqrt{52.0833} = 7.217$.

Alternatively, ${}^2\bar{a}_x = \frac{1}{\mu + 2\delta} = \frac{1}{3\mu} = \frac{1}{0.12} = 8.3333$. Then

$$
\operatorname{Var}(Y) = \frac{2}{\delta} \left( \bar{a}_x - {}^2\bar{a}_x \right) - (\bar{a}_x)^2 = \frac{2}{0.04} (12.5 - 8.3333) - 12.5^2 = 52.0833.
$$

☐

## Example 4.3. ☑

You are given:

(i) $Y$ is the present value random variable of a continuous whole life annuity with a payment rate of $1 per annum issued $(x)$.

(ii) $\mu_x = 0.02$ for all $x \geq 0$.

(iii) $\delta = 0.01$

(a) Sketch the relationship between $Y$ and $T_x$, where $T_x$ is the future life time random variable for $(x)$.

(b) Calculate the $90^{\text{th}}$ percentile of $Y$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 165 -->

152 Chapter 4 Life Annuities

## Solution:

(a) Recall that $T_x$ must be non-negative. When $T_x$ is 0, no annuity payment will be made so obviously $Y$ must also be 0. Since $\mu_x$ is a constant for all ages, the distribution of $T_x$ is exponential and thus there is no limiting age. When $T_x$ tends to infinity, the life annuity becomes a perpetuity, which has a present value of $1/\delta$. As a result, we have the following sketch:

![img-4.jpeg](_assets/Chapter 4 Life Annuities/p165-i0-img-4.jpeg)

Don’t forget to label the axes!

(b) Let $\gamma$ be the $90^{\text{th}}$ percentile of $Y$. By definition, we have $\operatorname{P}(Y \leq \gamma) = 0.9$, from which we can solve for $\gamma$.

$$
\Pr (Y \leq \gamma) = 0.9
$$

$$
\Pr \left(\frac{1 - v^{T_x}}{\delta} \leq \gamma\right) = 0.9
$$

$$
\Pr \left(1 - \delta\gamma \leq v^{T_x}\right) = 0.9
$$

$$
\Pr \left(T_x \leq \frac{\ln(1 - \delta\gamma)}{-\delta}\right) = 0.9 \leftarrow
$$

Flip the inequality
sign here as
$\ln v = -\delta$ is
negative!

$$
\begin{array}{l}
\boxed{T_x \text{ follows an exponential}} \\
\text{distribution when the force} \\
\text{of mortality is constant for} \\
\text{all ages.}
\end{array}
$$

$$
\longrightarrow 1 - e^{2 \ln(1 - 0.01\gamma)} = 0.9
$$

$$
(1 - 0.01\gamma)^2 = 0.1
$$

$$
\gamma = \frac{1 \pm \sqrt{0.1}}{0.01}
$$

Note that $\gamma$ must be smaller than $1/\delta = 1/0.01 = 100$ (see the sketch in part (a)). Hence, we reject that root that is greater than 100, and conclude that the $90^{\text{th}}$ percentile of $Y$ is

$$
\frac{1 - \sqrt{0.1}}{0.01} = 68.3772.
$$

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 166 -->

4.1 Continuous Life Insurances
153

# Example 4.4. *MLC Structural Question Sample #3*

For Joe, who is age 60, you are given that $ {}_tp_{60} = \exp \left[0.5\left(1 - 1.05^t\right)\right] $.

(a) (i) Calculate $ q_{80} $.
(ii) Calculate $ \mu_{80} $.

You are also given:

(i) $ \delta = 0.05 $
(ii) $ Y_{1} $ is the present value of benefits random variable for a continuous whole life annuity on Joe, paying at a rate of 1 per year.
(iii) $ Y_{2} $ is the present value of benefits random variable for a continuous 20-year temporary life annuity on Joe, paying at a rate of 1 per year.
(iv) A graph of the cumulative distribution function for $ Y_{1} $:

![img-5.jpeg](_assets/Chapter 4 Life Annuities/p166-i0-img-5.jpeg)

(b) Calculate $ \operatorname{Pr}\left(\frac{Y_1}{Y_2} > 1\right) $.
(c) Sketch the cumulative distribution function for $ Y_{2} $.

# Solution:

(a) (i) $ q_{80} = 1 - p_{80} = 1 - \frac{21p_{60}}{20p_{60}} = 1 - \frac{e^{0.5(1 - 1.05^{21})}}{e^{0.5(1 - 1.05^{20})}} = 0.06418 $
(ii) Recall that $ {}_tp_{60} = S_{60}(t) $. Let us first derive an expression for $ \mu_{60 + t} $:

$$
\begin{array}{l}
\mu_{60 + t} = \frac{-S_{60}'(t)}{S_{60}(t)} = -\frac{1}{{}_tp_{60}} \frac{\mathrm{d}}{\mathrm{d}t} {}_tp_{60} \\
= \frac{-e^{0.5(1 - 1.05^t)} \cdot 0.5(-1.05^t) \ln(1.05)}{e^{0.5(1 - 1.05^t)}} \\
= 0.5 \times \ln(1.05) \times 1.05^t
\end{array}
$$

Substituting $ t = 20 $, we obtain $ \mu_{80} = 0.0647 $.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 167 -->

154 Chapter 4 Life Annuities

(b) Before we proceed, let us think about the similarities and differences between $Y_1$ and $Y_2$.

First, if Joe dies within 20 years, then the payouts from the two life annuities (and hence their present values) are precisely the same.

Second, if Joe survives to age 80, then $Y_1$ will be an increasing function of Joe’s future life time, but $Y_2$ remains constant at the level of $\bar{a}_{\overline{20}} = \frac{1 - v^{20}}{\delta} = 12.64$ no matter how much longer Joe lives.

The required probability $\operatorname{Pr}\left(\frac{Y_1}{Y_2} > 1\right)$ can be rewritten as $\operatorname{Pr}(Y_1 > Y_2)$, which, according to the analyses above, is the same as the probability that Joe survives to age 80. Hence, we have

$$
\operatorname{Pr}\left(\frac{Y_1}{Y_2} > 1\right) = _{20}p_{60} = 0.4375.
$$

(c) On the basis of the analyses in part (b), we can immediately come up with the following sketch:

![img-6.jpeg](_assets/Chapter 4 Life Annuities/p167-i0-img-6.jpeg)

Again, don’t forget the labels!

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 168 -->

4.1 Continuous Life Insurances
155

# Temporary Life Annuities

An $n$-year temporary life annuity makes payments as long as the policyholder is alive, but the period over which the payments are made is limited to $n$ years. The diagram below illustrates the payments from an $n$-year temporary life annuity of $1 on $(x)$:

**Case I**: Death occurs before time $n$ (i.e., $T_x \leq n$)

![img-7.jpeg](_assets/Chapter 4 Life Annuities/p168-i0-img-7.jpeg)

**Case II**: Death occurs after time $n$ (i.e., $T_x > n$)

![img-8.jpeg](_assets/Chapter 4 Life Annuities/p168-i1-img-8.jpeg)

Hence, the present value random variable can be specified as follows:

$$
Y = \left\{ \begin{array}{l l} \bar{a}_{\overline{T_x}} = \frac{1 - v^{T_x}}{\delta} &amp; T_x \leq n \\ \bar{a}_{\overline{n}} = \frac{1 - v^n}{\delta} &amp; T_x > n \end{array} \right..
$$

We can calculate $\operatorname{E}(Y)$ by integrating out the product of the random variable $Y$ and the probability density function of $T_x$. That is,

$$
\operatorname{E}(Y) = \int_{0}^{n} \bar{a}_{\overline{\mathrm{dt}}} p_x \mu_{x + t} \, \mathrm{d}t + \int_{n}^{\infty} \bar{a}_{\overline{\mathrm{dt}}} p_x \mu_{x + t} \, \mathrm{d}t.
$$

This lengthy formula is usually difficult to work with. Using integration by parts, we can show that $\operatorname{E}(Y)$ can be expressed alternatively as

![img-9.jpeg](_assets/Chapter 4 Life Annuities/p168-i2-img-9.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 169 -->

156 Chapter 4 Life Annuities

This alternative formula is much easier to work with! We denote $\operatorname{E}(Y)$ for an $n$-year temporary life annuity of 1 on $(x)$ by $\bar{a}_{x:\overline{n}}$. The subscript $x$, as before, indicates the age at issue, while the subscript $\overline{n}$ indicates that the payments will last for at most $n$ years.

We also have a “$Y$-$Z$ relation” for an $n$-year temporary life annuity of $1 on $(x)$. Specifically, we have $Y = \frac{1 - Z}{\delta}$, where $Z = \left\{ \begin{array}{ll} v^{T_x}, &amp; T_x \leq n \\ v^n, &amp; T_x > n \end{array} \right.$ is the present value random variable for an $n$-year endowment insurance of $1 on $(x)$. The $Y$-$Z$ relation implies that

$$
\bar{a}_{x:\overline{n}} = \frac{1 - \bar{A}_{x:\overline{n}}}{\delta},
$$

which allows us to calculate $\bar{a}_{x:\overline{n}}$ from $\bar{A}_{x:\overline{n}}$, and vice versa.

The $Y$-$Z$ relation also implies that

$$
\operatorname{Var}(Y) = \frac{^2 \bar{A}_{x:\overline{n}} - (\bar{A}_{x:\overline{n}})^2}{\delta^2}.
$$

which allows us to calculate $\operatorname{Var}(Y)$ for an $n$-year temporary life annuity straightforwardly. An alternative formula is

$$
\operatorname{Var}(Y) = \frac{2}{\delta} \left( \bar{a}_{x:\overline{n}} - {}^2 \bar{a}_{x:\overline{n}} \right) - \left( \bar{a}_{x:\overline{n}} \right)^2.
$$

Again, this formula is not as useful as $\operatorname{Var}(Y) = \frac{^2 \bar{A}_{x:\overline{n}} - (\bar{A}_{x:\overline{n}})^2}{\delta^2}$.

## Deferred Life Annuities

An $n$-year deferred life annuity is a life annuity in which payments start in $n$ years if the policyholder is still alive at time $n$. In other words, if death occurs before time $n$ (i.e., $T_x \leq n$), then no payment will be made. If death occurs after time $n$ (i.e., $T_x > n$), then payments will be made as follows:

![img-10.jpeg](_assets/Chapter 4 Life Annuities/p169-i0-img-10.jpeg)

Hence, the present value random variable can be specified as

$$
Y = \left\{ \begin{array}{c c} 0, &amp; T_x \leq n \\ \bar{a}_{\overline{T_x}} - \bar{a}_{\overline{n}}, &amp; T_x > n \end{array} \right.
$$

It can be shown that $\operatorname{E}(Y)$, the actuarial present value, can be calculated with the following formula:

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 170 -->

4.1 Continuous Life Insurances
157

![img-11.jpeg](_assets/Chapter 4 Life Annuities/p170-i0-img-11.jpeg)

We denote  $\operatorname{E}(Y)$  for an  $n$ -year deferred life annuity of  $\$1$  on  $(x)$  by  $n \mid \bar{a}_x$ . The subscript  $n \mid$  indicates the period of deferral.

Unfortunately, we do not have a simple  $Y-Z$  relation for an  $n$ -year deferred life annuity. So, we do not have a simple linear relation between  $n| \bar{a}_x$  and  $n| \bar{A}_x$ . To calculate  $\operatorname{Var}(Y)$ , we may use the first principles. That is, we first calculate

$$
\operatorname {E} (Y ^ {2}) = \int_ {n} ^ {\infty} \left(\bar {a} _ {\bar {n}} - \bar {a} _ {\bar {m}}\right) ^ {2} _ {t} p _ {x} \mu_ {x + t} d t,
$$

and then calculate  $\operatorname{Var}(Y)$  by using  $\operatorname{Var}(Y) = \operatorname{E}(Y^2) - [\operatorname{E}(Y)]^2$ . The final result is

$$
\operatorname {V a r} (Y) = \frac {2}{\delta} \left(v _ {n |} ^ {n} \bar {a} _ {x} - \frac {2}{n |} \bar {a} _ {x}\right) - \left(n | \bar {a} _ {x}\right) ^ {2}.
$$

(Notice that when you let  $n = 0$ , you would get back the variance of the present value random variable for a fully continuous whole life annuity.) Another method is to use conditioning, and a guided proof is given in a chapter-end exercise. Because the calculation of  $\operatorname{Var}(Y)$  for an  $n$ -year deferred life annuity is tedious, it is unlikely to appear in the exam.

We can similarly define an  $m$ -year deferred  $n$ -year temporary life annuity. The APV of such an annuity is denoted by  $m \mid \bar{a}_{x:\overline{m}}$ . The subscript  $m \mid$  indicates that the payments are deferred by  $m$  years, while the subscript  $\overline{m}$  indicates that payments will be made for at most  $n$  years. The APV can be computed from

$$
\operatorname {E} (Y) = \int_ {m} ^ {m + n} v _ {t} ^ {t} p _ {x} d t.
$$

## Certain-and-Life Annuities

An  $n$ -year certain and life annuity (also called guaranteed annuity) makes guaranteed payments for  $n$  years, and if the policyholder survives more than  $n$  years, makes contingent payments until his/her death. The payments from an  $n$ -year guaranteed annuity of $1 on ( $x$ ) are illustrated below:

Case I: Death occurs before time  $n$  (i.e.,  $T_{x} \leq n$ )

![img-12.jpeg](_assets/Chapter 4 Life Annuities/p170-i1-img-12.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 171 -->

158 Chapter 4 Life Annuities

Case II: Death occurs after time $n$ (i.e., $T_x > n$)

![img-13.jpeg](_assets/Chapter 4 Life Annuities/p171-i0-img-13.jpeg)

Hence, the present value random variable can be expressed as

$$
Y = \left\{ \begin{array}{l l} \bar{a}_{\overline{n}|} &amp; T_x \leq n \\ \bar{a}_{\overline{T_x}|} &amp; T_x > n \end{array} \right. = \left\{ \begin{array}{l l} \boxed{\bar{a}_{\overline{n}|}} + \boxed{0} &amp; T_x \leq n \\ \boxed{\bar{a}_{\overline{n}|}} + \boxed{(\bar{a}_{\overline{T_x}}| - \bar{a}_{\overline{n}|})} &amp; T_x > n \end{array} \right.
$$

Present value for an annuity certain with a term of $n$-years

Present value random variable for an $n$-year deferred life annuity

From the above, we see that an $n$-year guaranteed annuity is just a combination of an annuity certain with a term of $n$ years and an $n$-year deferred life annuity. As a result, we have the following formula for calculating $\operatorname{E}(Y)$:

$$
\operatorname{E}(Y) = \bar{a}_{\overline{n}|} + {}_{n}| \bar{a}_x.
$$

We denote $\operatorname{E}(Y)$ for an $n$-year guaranteed annuity of $1 on $(x)$ by $\bar{a}_{\overline{x:\overline{n}|}}$. The long bar over the entire subscript is intended to indicate that the annuity continues to the maximum of $n$ and the remaining lifetime $T_x$.

Since $Y = \bar{a}_{\overline{n}|} + Y_1$, where $Y_1$ is the present value random variable for an $n$-year deferred fully continuous whole life annuity,

$$
\operatorname{Var}(Y) = \operatorname{Var}(Y_1) = \frac{2}{\delta} \left( v^{n}_{n|} \bar{a}_x - {}_{n|}^{2} \bar{a}_x \right) - \left( {}_{n|} \bar{a}_x \right)^2.
$$

Example 4.5. For Joe, who is age 60, you are given that $t p_{60} = \exp \left[ 0.5 \left(1 - 1.05^t\right) \right]$.
(i) $\mu_x = 0.05$ for $x \geq 30$
(ii) $\delta = 0.10$

Let $Y$ be the present value random variable for a 10-year deferred fully continuous whole life annuity. Calculate $\operatorname{E}(Y) = \bar{a}_{\overline{30:10|}}$ and $\operatorname{Var}(Y)$.

Solution: First, we calculate ${}_{10|}\bar{a}_{30}$ under a constant force of mortality $\mu$:

$$
{}_{n|} \bar{a}_{30} = \int_{n}^{\infty} e^{-\delta t} t p_{30} \, \mathrm{d}t = \int_{n}^{\infty} e^{-(\delta + \mu)t} \, \mathrm{d}t = \frac{e^{-(\mu + \delta)n}}{\mu + \delta}.
$$

Putting $n = 10, \mu = 0.05$, and $\delta = 0.1$, we get ${}_{10|}\bar{a}_{30} = \frac{e^{-1.5}}{0.15} = 1.4875$.

We also need $\bar{a}_{\overline{10|}}$, which is calculated as $\bar{a}_{\overline{10|}} = \frac{1 - e^{-0.1 \times 10}}{0.1} = 6.3212$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 172 -->

4.1 Continuous Life Insurances
159

Finally, $\bar{a}_{\overline{30:10}} = \bar{a}_{\overline{10}} + {}_{10}\bar{a}_{30} = 6.3212 + 1.4875 = 7.8087$.

At a double force of interest, ${}_{10}^{2}\bar{a}_{30} = \frac{e^{-2.5}}{0.25} = 0.32834$.

So, $\operatorname{Var}(Y) = \frac{2}{0.1}(e^{-1} \times 1.48750 - 0.32834) - 1.4875^2 = 2.1650$.

☐

## Increasing Annuities

For a continuously increasing annuity, the payment rate increases continuously and linearly with time. That is, over a very small time interval from $t$ to $t + \mathrm{d}t$, the annuity payment is $\$t \times \mathrm{d}t$. The probability of this payment is $t p_x$ and the applicable discount factor is $v^t$. Hence, the APV of a continuously increasing whole life annuity on $(x)$ is given by

$$
(\bar{I} \bar{a})_x = \int_0^\infty tv^t t p_x \, \mathrm{d}t
$$

In the notation, $\bar{I}$ means continuously increasing. Similarly, the APV for a continuously increasing $n$-year temporary annuity on $(x)$ is given by

$$
(\bar{I} \bar{a})_{x:\overline{n}} = \int_0^n tv^t t p_x \, \mathrm{d}t
$$

The following table summarizes the formulas for continuous life annuities.

|  Policy | Notation for E(Y) | Formula(s) for E(Y) | Var(Y)  |
| --- | --- | --- | --- |
|  Whole life | $\bar{a}_x$ | $\int_0^\infty v^t t p_x \, \mathrm{d}t$ or $\frac{1 - \bar{A}_x}{\delta}$ | $\frac{2\bar{A}_x - \bar{A}_x^2}{\delta^2}$  |
|  $n$-year temporary | $\bar{a}_{x:\overline{n}}$ | $\int_0^\infty v^t t p_x \, \mathrm{d}t$ or $\frac{1 - \bar{A}_{x:\overline{n}}}{\delta}$ | $\frac{2\bar{A}_{x:\overline{n}} - (\bar{A}_{x:\overline{n}})^2}{\delta^2}$  |
|  $n$-year deferred | $n|\bar{a}_x$ | $\int_n^\infty v^t t p_x \, \mathrm{d}t$ | Use first principles  |
|  $n$-year certain and life | $\bar{a}_{\overline{x:\overline{n}}}$ | $\bar{a}_{\overline{n}} + n|\bar{a}_x$ | Use first principles  |
|  Continuously increasing whole life | $(\bar{I}\bar{a})_x$ | $\int_n^\infty tv^t t p_x \, \mathrm{d}t$ | Use first principles  |
|  Continuously increasing $n$-year temporary | $(\bar{I}\bar{a})_{x:\overline{n}}$ | $\int_n^\infty tv^t t p_x \, \mathrm{d}t$ | Use first principles  |

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 173 -->

160 Chapter 4 Life Annuities

## 4.2 Discrete Life Annuities (Due)

There are two kinds of discrete annuities: due and immediate. An annuity due makes payments at the beginning of each time period, whereas an annuity immediate makes payments at the end of each time period. In this section, we focus on life annuities due. The theory and formulas here will parallel what has already been developed for the continuous case. If you have mastered the continuous case, the discrete (due) case will be easy because it is similar.

### Whole Life Annuities

Let us begin with a review of annuities due with a fixed term. The diagram below shows the payments from an annuity due of $1 with a fixed term of $n$ years.

![img-14.jpeg](_assets/Chapter 4 Life Annuities/p173-i0-img-14.jpeg)

The present value of the payments is given by

$$
\bar{a}_{\overline{n}} = \sum_{k=0}^{n-1} v^k = \frac{1 - v^n}{d},
$$

where $d = \frac{i}{1 + i}$ is the effective rate of discount. The two dots above $a$ indicate that the annuity is an annuity due (i.e., one with payments made at the beginning of each time period).

For a whole life annuity due, payments will be made at the beginning of each year as long as the policyholder is alive. The diagram below illustrates the payments from a whole life annuity due of $1 on $(x)$.

![img-15.jpeg](_assets/Chapter 4 Life Annuities/p173-i1-img-15.jpeg)

From the diagram above, you can see that the present value random variable can be specified as

$$
Y = \bar{a}_{\overline{K_x + 1}} = \frac{1 - v^{K_x + 1}}{d}, \quad K_x = 0, 1, 2, \dots
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 174 -->

4.2 Discrete Life Annuities (Due) 161

The calculation of $\operatorname{E}(Y)$ can be accomplished by considering the APV of each possible payment:

![img-16.jpeg](_assets/Chapter 4 Life Annuities/p174-i0-img-16.jpeg)

If there is a limiting age, we replace $\infty$ in the formula above with $\omega - x - 1$. This is because if no one can live to age $\omega - x$ (where $\omega$ is an integer), then $T_x$ must be strictly smaller than $\omega - x$, which means that the largest possible value of $K_x$ (the integral part of $T_x$) would be $\omega - x - 1$.

We denote $\operatorname{E}(Y)$ for a whole life annuity due of $1 on (x) by \bar{a}_x$. The two dots above $a$ indicate that the annuity is an annuity due, while the subscript $x$ denotes the age of the policyholder when the annuity begins. You should notice that the $\operatorname{E}(Y)$ formula here is highly parallel to that for the continuous case, i.e., $\bar{a}_x = \int_0^\infty v^t t p_x \, dt$.

We can build a “$Y$-$Z$ relation” for a discrete whole life annuity. Specifically, we have

$$
Y = \frac{1 - Z}{d},
$$

where $Z = v^{K_x + 1}$ is the present value random variable for a discrete whole life insurance of $1 on (x)$. The $Y$-$Z$ relation implies that

$$
\bar{a}_x = \frac{1 - A_x}{d},
$$

which allows us to calculate $\bar{a}_x$ when $A_x$ is given, and vice versa. Also, we have

$$
\operatorname{Var}(Y) = \frac{^2 A_x - A_x^2}{d^2}
$$

which allows us to compute $\operatorname{Var}(Y)$ easily.

## Temporary Annuities

The payments from an $n$-year temporary annuity due of $1 on (x) are illustrated in the following diagram:

**Case I**: Death occurs before time $n$ (i.e., $K_x < n$)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 175 -->

162 Chapter 4 Life Annuities

![img-17.jpeg](_assets/Chapter 4 Life Annuities/p175-i0-img-17.jpeg)

Case II: Death occurs after time $n$ (i.e., $K_x \geq n$)

![img-18.jpeg](_assets/Chapter 4 Life Annuities/p175-i1-img-18.jpeg)

Hence, the present value random variable can be specified as

$$
Y = \left\{ \begin{array}{c l} \bar{a}_{\overline{K_x + 1}} = \frac{1 - v^{K_x + 1}}{d}, &amp; K_x < n \\ \bar{a}_{\overline{n}} = \frac{1 - v^n}{d}, &amp; K_x \geq n \end{array} \right.
$$

To calculate $E(Y)$, we can again consider the APV of each possible payment:

![img-19.jpeg](_assets/Chapter 4 Life Annuities/p175-i2-img-19.jpeg)

© ACTeX Learning
FAM-L Study Manual 2022



<!-- page 176 -->

4.2 Discrete Life Annuities (Due) 163

We denote $\operatorname{E}(Y)$ for an $n$-year temporary annuity of $1 on $(x)$ by $\bar{a}_{x:\overline{n}}$. The subscript $\overline{n}$ again indicates that the annuity payments are made for at most $n$ years.

It is easy to see that $Y = \frac{1 - Z}{d}$, where

$$
Z = \left\{ \begin{array}{c c} v^{K_x + 1}, &amp; K_x < n \\ v^n, &amp; K_x \geq n \end{array} \right.
$$

is the present value random variable for a discrete $n$-year endowment insurance of $1 on $(x)$. This $Y-Z$ relation implies

$$
\bar{a}_{x:\overline{n}} = \frac{1 - A_{x:\overline{n}}}{d} \text{ and } \operatorname{Var}(Y) = \frac{^2A_{x:\overline{n}} - (A_{x:\overline{n}})^2}{d^2}.
$$

## Deferred Life Annuities

By considering the APV of each possible payment, it is easy to show that the APV of an $n$-year deferred life annuity due is

$$
n|\bar{a}_x = \sum_{k=n}^{\infty} v^k_k p_x.
$$

The subscript $n$ is to indicate that the payments are deferred by a period of $n$ years. If there is a limiting age, we replace $\infty$ in the formula above with $\omega - x - 1$. Note that there is no simple “$Y-Z$ relation” for deferred life annuities.

## Certain-and-Life Annuities

Recall that an $n$-year certain-and-life annuity is just the combination of an $n$-year annuity certain and an $n$-year deferred life annuity. Hence, we have $\bar{a}_{\overline{x:\overline{n}}} = \bar{a}_{\overline{n}} + n|\bar{a}_x$.

## Increasing Annuities

We can construct an annually increasing whole life annuity due on $(x)$ with payments $1, $2, $3 and so on. That is, the payment in year $k + 1$ is $(k + 1)$, where $k = 0, 1, \ldots$. The discount factor for the payment is $v^k$, and the probability for the payment is $p_x$. Hence, the APV of such an annuity is given by

$$
(I\bar{a})_x = \sum_{k=0}^{\infty} (k + 1) v^k_k p_x.
$$

In the notation, $I$ (without a bar above) indicates that the annuity payments are increasing annually. Similarly, the APV of an annually increasing $n$-year temporary life annuity due on $(x)$ is

$$
(I\bar{a})_{x:\overline{n}} = \sum_{k=0}^{n-1} (k + 1) v^k_k p_x.
$$

The following table summarizes the formulas for various discrete life annuities (due).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 177 -->

164 Chapter 4 Life Annuities

## Discrete Life Annuities (Due)

|  Policy | Notation for E(Y) | Formula(s) for E(Y) | Var(Y)  |
| --- | --- | --- | --- |
|  Whole life | $\bar{a}_x$ | $\sum_{k=0}^{\infty} v^k_k p_x$ or $\frac{1 - A_x}{d}$ | $\frac{^2A_x - \bar{A}_x^2}{d^2}$  |
|  $n$-year temporary | $\bar{a}_{x:\overline{n}}$ | $\sum_{k=0}^{n-1} v^k_k p_x$ or $\frac{1 - A_{x:\overline{n}}}{d}$ | $\frac{^2A_{x:\overline{n}} - (A_{x:\overline{n}})^2}{d^2}$  |
|  $n$-year deferred | $n|\bar{a}_x$ | $\sum_{k=n}^{\infty} v^k_k p_x$ | Use first principles  |
|  $n$-year certain and life | $\bar{a}_{\overline{x:\overline{n}}}$ | $\bar{a}_{\overline{n}} + n|\bar{a}_x$ | Use first principles  |
|  Annually increasing whole life | $(I\bar{a})_x$ | $\sum_{k=0}^{\infty} (k+1) v^k_k p_x$ | Use first principles  |
|  Annually increasing $n$-year temporary | $(I\bar{a})_{x:\overline{n}}$ | $\sum_{k=0}^{n-1} (k+1) v^k_k p_x$ | Use first principles  |

### Example 4.6. ☑ You are given:

(i) The following life table:

|  $x$ | 90 | 91 | 92 | 93 | 94  |
| --- | --- | --- | --- | --- | --- |
|  $l_x$ | 100 | 75 | 50 | 25 | 0  |

(ii) $i = 0.06$

Calculate the following:

(a) $\bar{a}_{90}$
(b) $\bar{a}_{90:\overline{2}}$

### Solution:

(a) First of all, note that $\omega = 94$, since $l_{93} > 0$ and $l_{94} = 0$. We have

$$
\bar{a}_{90} = \sum_{k=0}^{94-90-1} v^k_k p_{90} = 1 + \frac{1}{1.06} \times \frac{75}{100} + \frac{1}{1.06^2} \times \frac{50}{100} + \frac{1}{1.06^3} \times \frac{25}{100} = 2.3625.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 178 -->

4.2 Discrete Life Annuities (Due) 165

(b) We have

$$
\tilde{a}_{90: \overline{2}]} = \sum_{k=0}^{2-1} v^k_k p_{90} = 1 + \frac{1}{1.06} \times \frac{75}{100} = 1.7075.
$$

□

Now, let us take a look at a more difficult example.

## Example 4.7. [MLC Spring 2012 #15]

For a 20-year temporary life annuity—due of 100 per year on (65), you are given:

(i) $\mu_x = 0.001x, \quad x \geq 65$
(ii) $i = 0.05$
(iii) $Y$ is the present-value random variable for this annuity.

Calculate the probability that $Y$ is less than 1000.

(A) 0.54
(B) 0.57
(C) 0.61
(D) 0.64
(E) 0.67

**Solution:** The first step is, of course, writing down the present value random variable $Y$. For this life annuity, we have

$$
Y = \left\{
\begin{array}{ll}
100\tilde{a}_{\overline{K_{65}+1}} &amp; K_{65} = 0,1,\ldots,19 \\
100\tilde{a}_{\overline{20}} &amp; K_{65} = 20,21,\ldots
\end{array}
\right.
$$

for $i = 0.05$.

The event that $Y$ is less than 1000 is equivalent to $100\tilde{a}_{\overline{K_{65}+1}} = 100 \times \frac{1 - 1.05^{-(K_{65}+1)}}{0.05/1.05} < 1000$.

Rearranging this inequality, we have

$$
\begin{array}{l}
1.05^{-(K_{65}+1)} > 0.5238095 \\
- (K_{65} + 1) \ln 1.05 > \ln 0.5238095 \\
K_{65} < 12.253
\end{array}
$$

This means $K_{65} = 0,1,2,\ldots,12$, or $T_{65} < 13$. As a result, the probability required is

$$
\begin{array}{l}
\Pr (T_{65} < 13) = 1 - \exp \left(- \int_0^{13} \mu_{65+t} \, dt\right) = 1 - \exp \left(-0.001 \int_0^{13} (65 + t) \, dt\right) \\
= 1 - \exp \left[ -0.0005(78^2 - 65^2) \right] \\
= 0.6052.
\end{array}
$$

The answer is (C). $\square$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 179 -->

166 Chapter 4 Life Annuities

## 4.3 Discrete Life Annuities (Immediate)

An annuity immediate makes payments at the end of each time period. The good news here is that we do not need to calculate annuities immediate from scratch. We can calculate the value of a life annuity immediate simply by adjusting the value of the corresponding life annuity due.

## Whole Life Annuities

The diagram below compares the payments from a whole life annuity due and a whole life annuity immediate of $1 on (x).

**Due:**

![img-20.jpeg](_assets/Chapter 4 Life Annuities/p179-i0-img-20.jpeg)
(Age x)

**Immediate:**

![img-21.jpeg](_assets/Chapter 4 Life Annuities/p179-i1-img-21.jpeg)
(Age x)

We observe that the only difference between these two annuities is the payment at time 0. Hence, we have the following relation:

$$
a_x = \bar{a}_x - 1.
$$

We use the notation $a_x$ to denote the APV of a life annuity immediate of $1 on (x). As with annuity certain terminology, the symbol $a$ without two dots denotes an annuity immediate.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 180 -->

4.3 Discrete Life Annuities (Immediate) 167

## Temporary Life Annuities

The diagram below compares the payments from an $n$-year temporary life annuity due and an $n$ year temporary life annuity immediate of $1 on $(x)$.

**Due:**

![img-22.jpeg](_assets/Chapter 4 Life Annuities/p180-i0-img-22.jpeg)

**Immediate:**

![img-23.jpeg](_assets/Chapter 4 Life Annuities/p180-i1-img-23.jpeg)

We observe that there are two differences: the first payment in the annuity due and the last payment in the annuity immediate. Hence, we have the following relation:

$$
a_{x:\overline{n}} = \bar{a}_{x:\overline{n}} - 1 + {}_nE_x.
$$

In the formula, ${}_nE_x$ is the APV of the last payment in the annuity immediate.

## Deferred Life Annuities

By a similar reasoning, we can show that the only difference between an $n$-year deferred life annuity due and an $n$-year deferred life annuity immediate of $1 on $(x)$ is the payment that is made at time $n$. Hence, we have the relation ${}_n|a_x = {}_n|\bar{a}_x - {}_nE_x$.

The following table summarizes all formulas regarding life annuities immediate.

|  Policy | Formula  |
| --- | --- |
|  Whole life | $a_x = \bar{a}_x - 1$  |
|  $n$-year temporary | $a_{x:\overline{n}} = \bar{a}_{x:\overline{n}} - 1 + {}_nE_x$.  |
|  $n$-year deferred | ${}_n|a_x = {}_n|\bar{a}_x - {}_nE_x$  |

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 181 -->

168 Chapter 4 Life Annuities

# Example 4.8. [Course 3 Fall 2001 #26]

You are given:

(i) $A_{x} = 0.28$
(ii) $A_{x + 20} = 0.40$
(iii) $A_{x:\overline{20}|} = 0.25$
(iv) $i = 0.05$

Calculate $a_{x:\overline{20}|}$.

(A) 11.0
(B) 11.2
(C) 11.7
(D) 12.0
(E) 12.3

**Solution:** We always calculate the value of a life annuity immediate by adjusting the value of the corresponding life annuity due. So, we need $\check{a}_{x:\overline{20}|}$. Since we are given values of various insurances, it is natural to consider the relation

$$
\check{a}_{x:\overline{20}|} = \frac{1 - A_{x:\overline{20}|}}{d}.
$$

We have $d = \frac{i}{1 + i} = \frac{0.05}{1.05}$, but the value of $A_{x:\overline{20}|}$ is not given in the question. To calculate $A_{x:\overline{20}|}$, we consider

$$
A_{x:\overline{20}|} = A_{x:\overline{20}|}^{1} + A_{x:\overline{20}|}^{1}.
$$

We are given that $A_{x:\overline{20}|} = 0.25$, so all then that remains is to calculate $A_{x:\overline{20}|}^{1}$. We calculate $A_{x:\overline{20}|}^{1}$ as follows:

$$
\begin{array}{r}
A_{x} = A_{x:\overline{20}|}^{1} + {}_{20}|A_{x} \\
= A_{x:\overline{20}|}^{1} + v^{20}_{20}p_{x}A_{x+20} \\
= A_{x:\overline{20}|}^{1} + A_{x:\overline{20}|}^{1}A_{x+20}
\end{array}
$$

This implies $A_{x:\overline{20}|}^{1} = 0.28 - 0.25 \times 0.4 = 0.18$. Substituting, we obtain $A_{x:\overline{20}|} = 0.18 + 0.25 = 0.43$ and $\check{a}_{x:\overline{20}|} = \frac{1 - 0.43}{0.05 / 1.05} = 11.97$.

Finally,

$$
\begin{array}{r}
\boxed{a_{x:\overline{20}|}} = \check{a}_{x:\overline{20}|} - 1 + {}_{20}E_{x} \\
= \check{a}_{x:\overline{20}|} - 1 + A_{x:\overline{20}|} \\
= 11.97 - 1 + 0.25 \\
= 11.22.
\end{array}
$$

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 182 -->

4.4 mthly Life Annuities
169

# 4.4 mthly Life Annuities

Sometimes, a life annuity makes payments more frequently, say monthly or even weekly. For this reason, we need to define mthly life annuities.

Before we get into mthly life annuities, let us have a quick review of mthly annuities certain, which you learnt in Exam FM. As an example, we consider an mthly annuity certain due with a fixed term of $n$ years. This annuity makes payments at the beginning of each $1/m$ of a year. Each payment is $1/m$, and therefore the total payment over a period of one year is $1. The diagram below illustrates the payments from such an annuity.

![img-24.jpeg](_assets/Chapter 4 Life Annuities/p182-i0-img-24.jpeg)

We can generalize this to mthly life annuities due. For example, the APV of an mthly whole life annuity due of $1 on (x) is denoted by $\bar{a}_x^{(m)}$. By considering the APV of each possible payment, we can calculate $\bar{a}_x^{(m)}$ as follows:

$$
\bar {a} _ {x} ^ {(m)} = \frac {1}{m} + \frac {1}{m} v ^ {\frac {1}{m}} \frac {1}{m} p _ {x} + \frac {1}{m} v ^ {\frac {2}{m}} \frac {1}{m} p _ {x} + \dots = \frac {1}{m} \sum_ {k = 0} ^ {\infty} v ^ {\frac {k}{m}} \frac {1}{m} p _ {x}
$$

We can define $\bar{a}_{x:\overline{n}]}^{(m)}$ and $\frac{1}{n[\bar{a}_x^{(m)}]}$ in a similar manner. Notice that the formula above contains survival probabilities involving fractional ages, making it difficult to evaluate. It is unlikely that you need to calculate the APV of an mthly life annuity by summation. What is more important is the approximation of mthly life annuities, which will be discussed in Section 4.7.

The variance of the present value random variable of the $n$-year mthly life annuity is

$$
\operatorname {V a r} (Y) = \operatorname {V a r} \left(\bar {a} _ {\frac {(m)}{(K _ {x} ^ {(m)} + 1 / m) \wedge n [}} ^ {(m)}\right) = \operatorname {V a r} \left(\frac {1 - v ^ {\left(K _ {x} ^ {(m)} + 1 / m\right) \wedge n}}{d ^ {(m)}}\right) = \frac {{} ^ {2} A _ {x : \overline {{n}} ]} ^ {(m)} - (A _ {x : \overline {{n}} ]} ^ {(m)}) ^ {2}}{[ d ^ {(m)} ] ^ {2}}.
$$

Because each payment of an mthly life annuity is $1/m, we have the following adjustment formulas for calculating mthly life annuities immediate:

$$
a _ {x} ^ {(m)} = \bar {a} _ {x} ^ {(m)} - \frac {1}{m}, \quad a _ {x: \overline {{n}} ]} ^ {(m)} = \bar {a} _ {x: \overline {{n}} ]} ^ {(m)} - \frac {1}{m} + \frac {n E _ {x}}{m}, \quad n [ a _ {x} ^ {(m)} = \frac {1}{n [} \bar {a} _ {x} ^ {(m)} - \frac {n E _ {x}}{m} ]
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 183 -->

170 Chapter 4 Life Annuities

# 4.5 Relating Different Policies

It is important to know how various life annuities are related to one another. You need to remember two equations.

## Equation 1

It is not difficult to see that a whole life annuity is just a combination of an $n$-year temporary life annuity (which makes payments up to time $n$) and an $n$-year deferred life annuity (which will make payments starting at time $n$). Hence, we have the following relation:

$$
\ddot{a}_x = \ddot{a}_{x:\overline{n}|} + {}_{n|}\ddot{a}_x
$$

## Equation 2

Suppose that you are now $x$ years old and that you would like to start receiving life annuity payments $n$ years from now. You have two options:

- The first option is to purchase at time 0 an $n$-year deferred life annuity for ${}_{n|}\ddot{a}_x$ amount of money.
- The second option is to do nothing now, and then purchase a whole life annuity at time $n$ (if you survive to time $n$). The amount that you need to pay at time $n$ will be $\ddot{a}_{x+n}$, because at that time your age will be $x+n$. Therefore, at time 0, the expected present value of the cost associated with this option is $v^n {}_{n}p_x\ddot{a}_{x+n}$.

Since the two options give you exactly the same payments, we have the following equation:

$$
{}_{n|}\ddot{a}_x = v^n {}_{n}p_x\ddot{a}_{x+n}
$$

The logics behind the two equations are valid no matter if the life annuities are continuous, discrete or $m$thly. Therefore, we have parallel equations for discrete and $m$thly life annuities. The equations are summarized in the following table.

|   | Equation 1 | Equation 2  |
| --- | --- | --- |
|  Continuous | $\ddot{a}_x = \ddot{a}_{x:\overline{n}|} + {}_{n|}\ddot{a}_x$ | ${}_{n|}\ddot{a}_x = v^n {}_{n}p_x\ddot{a}_{x+n}$  |
|  Discrete (due) | $\ddot{a}_x = \ddot{a}_{x:\overline{n}|} + {}_{n|}\ddot{a}_x$ | ${}_{n|}\ddot{a}_x = v^n {}_{n}p_x\ddot{a}_{x+n}$  |
|  Discrete (immediate) | $a_x = a_{x:\overline{n}|} + {}_{n|}a_x$ | ${}_{n|}a_x = v^n {}_{n}p_xa_{x+n}$  |
|  $m$thly (due) | $\dot{a}_x^{(m)} = \dot{a}_{x:\overline{n}|}^{(m)} + {}_{n|}\dot{a}_x^{(m)}$ | ${}_{n|}\dot{a}_x^{(m)} = v^n {}_{n}p_x\ddot{a}_{x:\overline{n}|}^{(m)}}$  |
|  $m$thly (immediate) | $\dot{a}_x^{(m)} = a_{x:\overline{n}|}^{(m)} + {}_{n|}a_x^{(m)}$ | ${}_{n|}a_x^{(m)} = v^n {}_{n}p_xa_{x+n}^{(m)}}$  |

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 184 -->

4.5 Relating Different Policies
171

## Example 4.9.

You are given:

(i) $\bar{A}_{30} = 0.6$
(ii) $\bar{A}_{30:\overline{10}|}^{1} = 0.1$
(iii) $A_{30:\overline{10}|} = 0.7$
(iv) $\delta = 0.02$

Calculate the following:

(a) $\bar{a}_{30}$
(b) $\bar{a}_{30:\overline{10}|}$
(c) $_{10}|\bar{a}_{30}$
(d) $\bar{a}_{40}$

## Solution:

(a) Using the $Y-Z$ relation:

$$
\bar{a}_{30} = \frac{1 - \bar{A}_{30}}{\delta} = \frac{1 - 0.6}{0.02} = 20.
$$

(b) Using the $Y-Z$ relation again:

$$
\bar{a}_{30:\overline{10}|} = \frac{1 - \bar{A}_{30:\overline{10}|}}{\delta} = \frac{1 - (\bar{A}_{30:\overline{10}|}^{1} + A_{30:\overline{10}|}^{1})}{\delta} = \frac{1 - (0.1 + 0.7)}{0.02} = 10.
$$

(c) Using Equation 1 developed in this section, we have

$$
_{10}|\bar{a}_{30} = \bar{a}_{30} - \bar{a}_{30:\overline{10}|} = 20 - 10 = 10.
$$

(d) Using Equation 2 developed in this section, we have

![img-25.jpeg](_assets/Chapter 4 Life Annuities/p184-i0-img-25.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 185 -->

172 Chapter 4 Life Annuities

### Example 4.10. [Course 3 Fall 2000 #3]

A person age 40 wins 10,000 in the actuarial lottery. Rather than receiving the money at once, the winner is offered the actuarially equivalent option of receiving an annual payment of $K$ (at the beginning of each year) guaranteed for 10 years and continuing thereafter for life.

You are given:

(i) $i = 0.04$
(ii) $A_{40} = 0.30$
(iii) $A_{50} = 0.35$
(iv) $A_{40: \overline{10}i}^{1} = 0.09$

Calculate $K$.

(A) 538    (B) 541    (C) 545    (D) 548    (E) 551

**Solution:** Our primary objective is to solve the following equation for $K$:

$$
K \ddot{a}_{\overline{40: \overline{10}i}} = 10000
$$

We calculate $\ddot{a}_{\overline{40: \overline{10}i}}$ by decomposing it as follows:

$$
\ddot{a}_{\overline{40: \overline{10}i}} = \ddot{a}_{\overline{10}i} + {}_{10} \ddot{a}_{40}
$$

We have

$$
\ddot{a}_{\overline{10}i} = \frac{1 - v^{10}}{d} = 8.4353.
$$

By using Equation 2 developed in this section, we have

$$
{}_{10} \ddot{a}_{40} = v^{10} {}_{10} p_{40} \ddot{a}_{50}.
$$

We can calculate $\ddot{a}_{50}$ as follows:

$$
\ddot{a}_{50} = \frac{1 - A_{50}}{d} = \frac{1 - 0.35}{0.04 / 1.04} = 16.9
$$

All then that remains is the actuarial discount factor $v^{10}_{10}p_{40}$, which can be calculated as follows:

$$
A_{40} = A_{40: \overline{10}i}^{1} + {}_{10} A_{40}
$$

$$
A_{40} = A_{40: \overline{10}i}^{1} + v^{10} {}_{10} p_{40} A_{50}
$$

$$
0.3 = 0.09 + 0.35 v^{10} {}_{10} p_{40}
$$

$$
v^{10} {}_{10} p_{40} = 0.6
$$

Substituting, we obtain $\ddot{a}_{\overline{40: \overline{10}i}} = 8.4353 + 0.6 \times 16.9 = 18.5753$. Hence,

$$
K = \frac{10000}{18.5753} = 538.35.
$$

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 186 -->

4.6 Recursions
173

# 4.6 Recursions

We also have recursions for life annuities. The recursion for a whole life annuity due with annual payments is given by

$$
\tilde{a}_x = 1 + v p_x \tilde{a}_{x+1}.
$$

The meaning behind this formula can be seen from the following diagram:

![img-26.jpeg](_assets/Chapter 4 Life Annuities/p186-i0-img-26.jpeg)
Pay $1 at time 0

- The first payment of $1 at time 0 is certain.
- The policyholder could die during the first year (the interval from age $x$ to age $x + 1$) with probability $q_x$. In this case, no more payment will be made. The APV at time 0 in this case is zero.
- The policyholder could survive the first year with probability $p_x$. At time 1 (i.e., age $x + 1$), he/she would still have a whole life annuity with a value of $\tilde{a}_{x+1}$. The APV at time 0 in this case is $v p_x \tilde{a}_{x+1}$.

Using a similar reasoning, we can obtain the recursion for an $n$-year temporary annuity due:

$$
\tilde{a}_{x:\overline{n}} = 1 + v p_x \tilde{a}_{x+1:\overline{n-1}}.
$$

For $m$thly life annuities, each time step is $1/m$ of a year and each payment is $1/m$. We can modify the above two recursions accordingly to obtain recursions for $m$thly life annuities. For example, we have

$$
\tilde{a}_x^{(m)} = \frac{1}{m} + v^{\frac{1}{m}} \cdot \frac{1}{m} p_x \tilde{a}_{x+\frac{1}{m}}^{(m)}.
$$

|  Policy | Formula  |
| --- | --- |
|  Whole life | $\tilde{a}_x = 1 + v p_x \tilde{a}_{x+1}$  |
|  $n$-year temporary | $\tilde{a}_{x:\overline{n}} = 1 + v p_x \tilde{a}_{x+1:\overline{n-1}}$  |

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 187 -->

174 Chapter 4 Life Annuities

# Example 4.11.

(a) Show that $\bar{a}_x = 1 + vp_x\bar{a}_{x+1}$.

(b) Give a verbal interpretation of the recursive equation in part (a).

(c) You are given:

(1) $i = 0.06$

(2) For a certain mortality table with $q_{30} = 0.05$, the value of $\bar{a}_{30}$ is 12.60.

(3) For a mortality table identical except that $q_{30} = 0.2$, the value of $\bar{a}_{30}$ is $y$.

Compute the following:

(i) $y$

(ii) $a_{30}$, on the basis of the life table with $q_{30} = 0.2$.

# Solution:

(a) $\bar{a}_x = \sum_{k=0}^{\infty} v_k^k p_x = 1 + \sum_{k=1}^{\infty} v_k^k p_x$

$$
\begin{array}{l}
= 1 + \sum_{k=1}^{\infty} v^k p_x \times_{k-1} p_{x+1} = 1 + p_x \sum_{j=0}^{\infty} v^{j+1} {}_j p_{x+1} \\
= 1 + v p_x \sum_{j=0}^{\infty} v^j {}_j p_{x+1} = 1 + v p_x \bar{a}_x \\
\end{array}
$$

(b) Under a whole life annuity due, the annuitant is entitled to receive a certain payment of $1 at time 0 (age $x$) in any circumstances. Moreover, if the annuitant survives at time 1 (age $x + 1$), the he or she (at age $x + 1$) is entitled to receive a whole life annuity, which has an actuarial present value of $\bar{a}_{x+1}$ at that time and hence an actuarial present value of $v p_x \bar{a}_{x+1}$ at time 0.

(c) (i) Under the original life table, we have

$$
12.6 = \bar{a}_{30} = 1 + \frac{1}{1.06} \times (1 - 0.05) \bar{a}_{31},
$$

which gives $\bar{a}_{31} = 12.94316$. Note that $\bar{a}_{31}$ does not depend on $q_{30}$.

Under the modified life table (with $q_{30} = 0.2$), we have

$$
\begin{array}{l}
y = \bar{a}_{30} = 1 + \frac{1}{1.06} \times (1 - 0.2) \bar{a}_{31} \\
= 1 + \frac{1}{1.06} \times (1 - 0.2) \times 12.94316 \\
= 10.76842. \\
\end{array}
$$

(ii) $a_{30} = \bar{a}_{30} - 1 = 10.76842 - 1 = 9.76842$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 188 -->

4.7 Relating Continuous, Discrete and mthly Life Annuities
175

# 4.7 Relating Continuous, Discrete and mthly Life Annuities

You are required to know three methods for approximating continuous and mthly life annuities.

## Method 1: Using the $Y$-$Z$ relation and the UDD assumption

Using the $Y$-$Z$ relation, we have $\bar{a}_x = \frac{1 - \bar{A}_x}{\delta}$. Analogously, we also have

$$
\bar{a}_x^{(m)} = \frac{1 - A_x^{(m)}}{d^{(m)}},
$$

where $d^{(m)} = m[1 - (1 - d)^{1/m}]$.

Under UDD, we have $\bar{A}_x = \frac{i}{\delta} A_x$ and $A_x^{(m)} = \frac{i}{i^{(m)}} A_x$. Hence, we can approximate $\bar{a}_x$ and $\bar{a}_x^{(m)}$ as

$$
\bar{a}_x = \frac{1 - \frac{i}{\delta} A_x}{\delta} \quad \text{and} \quad \bar{a}_x^{(m)} = \frac{1 - \frac{i}{i^{(m)}} A_x}{d^{(m)}},
$$

respectively. This method is useful when we are given the value of $A_x$.

## Method 2: Using the UDD assumption directly

Rearranging the previous equation (which is based on the UDD assumption), we obtain

$$
\bar{a}_x^{(m)} = \alpha(m) \bar{a}_x - \beta(m),
$$

where $\alpha(m) = \frac{id}{i^{(m)}d^{(m)}}$ and $\beta(m) = \frac{i - i^{(m)}}{i^{(m)}d^{(m)}}$. This formula is particularly useful when you know the value of $\bar{a}_x$. Note that you do not need to remember the formulas for $\alpha(m)$ and $\beta(m)$, as they will be given in the exam. In particular, their values for $i = 0.05$ (Standard Ultimate Life Table) and various values of $m$ will be given in the exam. See the last page of the Standard Ultimate Life Table.

When $m \to \infty$, we have $\bar{a}_x = \alpha(\infty) a_x - \beta(\infty)$, where $\alpha(\infty) = \frac{id}{\delta^2}$ and $\alpha(\infty) = \frac{i - \delta}{\delta^2}$. The values of $\alpha(\infty)$ and $\beta(\infty)$ will also be given in the exam. For $n$-year deferred life annuities, we have the following formula:

$$
{}_n \bar{a}_x^{(m)} = \alpha(m) {}_n \bar{a}_x - \beta(m) {}_n E_x
$$

Proof. ${}_n\bar{a}_x^{(m)} = {}_nE_x\bar{a}_{x + n}^{(m)} = {}_nE_x(\alpha (m)\bar{a}_{x + n} - \beta (m)) = \alpha (m){}_n\bar{a}_x - \beta (m){}_nE_x$.

By using the fact that $\bar{a}_{x:\overline{n}}^{(m)} = \bar{a}_x^{(m)} - {}_n\bar{a}_x^{(m)}$, we obtain the following formula for $n$-year temporary life annuities

$$
\bar{a}_{x:\overline{n}}^{(m)} = \alpha(m) \bar{a}_{x:\overline{n}} - \beta(m) (1 - {}_nE_x).
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 189 -->

176 Chapter 4 Life Annuities

## Approximating mthly Life Annuities Using the UDD Assumption

|  Policy | Formula  |
| --- | --- |
|  Whole life | $\bar{a}_{x}^{(m)} = \alpha(m)\bar{a}_{x} - \beta(m)$  |
|  $n$-year temporary | $\bar{a}_{x:\overline{n}|}^{(m)} = \alpha(m)\bar{a}_{x:\overline{n}|} - \beta(m)(1 - {}_{n}E_{x})$  |
|  $n$-year deferred | $\bar{a}_{x}^{(m)} = \alpha(m)_{n|\bar{a}_{x}} - \beta(m)_{n}E_{x}$  |

## Example 4.12. [Course 3 Fall 2000 #9]

For an annuity payable semiannually, you are given:

(i) Deaths are uniformly distributed over each year of age.
(ii) $q_{69} = 0.03$
(iii) $i = 0.06$
(iv) $1000\bar{A}_{70} = 530$

Calculate $\bar{a}_{69}^{(2)}$.

(A) 8.35
(B) 8.47
(C) 8.59
(D) 8.72
(E) 8.85

**Solution:** Under UDD, we have $\bar{a}_{69}^{(2)} = \alpha(2)\bar{a}_{69} - \beta(2)$.

$$
i^{(2)} = 2(1.06^{0.5} - 1) = 0.05912603, \quad d^{(2)} = 2\left(1 - \left(1 - \frac{0.06}{1.06}\right)^{0.5}\right) = 0.05742828.
$$

From the formula list of Exam FAM-L, we obtain, for $i = 0.06$,

$$
\alpha(2) = \frac{id}{i^{(2)}d^{(2)}} = \frac{0.06^2/1.06}{0.05912603 \times 0.05742828} = 1.00021, \quad \beta(2) = \frac{i - i^{(2)}}{i^{(2)}d^{(2)}} = 0.25739.
$$

We need to find $\bar{a}_{69}$ from the information given.

Let us proceed from $\bar{A}_{70}$. Under UDD, $\bar{A}_{70} = \frac{i}{4} A_{70}$, which gives

$$
A_{70} = \frac{0.53\delta}{i} = \frac{0.53\ln(1.06)}{0.06} = 0.5147.
$$

Using the $Y-Z$ relation, we obtain $\bar{a}_{70} = \frac{1 - A_{70}}{d} = \frac{1 - 0.5147}{0.06/1.06} = 8.5736$.

What we need, however, is $\bar{a}_{69}$ instead. We can relate $\bar{a}_{69}$ and $\bar{a}_{70}$ by using a recursion:

$$
\bar{a}_{69} = 1 + v p_{69} \bar{a}_{70} = 1 + \frac{1}{1.06}(1 - 0.03)(8.5736) = 8.8455.
$$

Substituting the value of $\bar{a}_{69}$ back into the first equation, we have

$$
\bar{a}_{69}^{(2)} = 1.00021 \times 8.8455 - 0.25739 = 8.5900.
$$

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 190 -->

4.7 Relating Continuous, Discrete and mthly Life Annuities
177

Now, let us consider a more difficult exam problem.

## Example 4.13. [MLC Spring 2012 #30]

For a special 20-year temporary life-annuity payable monthly on (50), you are given:

(i) Mortality follows the Illustrative Life Table.
(ii) Deaths are uniformly distributed over each year of age.
(iii) 100 is payable at the beginning of each month from age 50 for 10 years.
(iv) 400 is payable at the beginning of each month from age 60 for 10 years.
(v) $i = 0.06$

Calculate the expected present value of these annuity payments.

(A) 24,000
(B) 26,000
(C) 28,000
(D) 30,000
(E) 32,000

**Solution:** This special life annuity makes monthly payments. It follows that we have $m = 12$.

There are two reasons that we say this exam problem is more difficult. First, this special annuity makes non-unit payments. Second, the payments vary over the life of the annuity contract.

To solve this problem, we should decompose the life annuity into the following two cash flow streams:

(1) 400 is payable at the beginning of each month from age 50 for 20 years;
(2) 300 is payable at the beginning of each month from age 50 for 10 years.

The APV for (1) is

$$
\begin{aligned}
400 \times 12 \bar{a}_{50:20}^{(12)} &amp;= 4800[\alpha(12) \bar{a}_{50:20} - \beta(12)(1 - _{20}E_{50})] \\
&amp;= 4800[\alpha(12)(\bar{a}_{50} - _{20}E_{50} \bar{a}_{70}) - \beta(12)(1 - _{20}E_{50})] \\
&amp;= 4800[1.00028(13.2668 - 0.23047 \times 8.5693) - 0.46812(1 - 0.23047)] \\
&amp;= 52486.8612.
\end{aligned}
$$

Note that the coefficient of $\bar{a}_{50:20}^{(12)}$ is $400 \times 12$, the *total payment in one year*.

The APV for (2) is

$$
\begin{aligned}
300 \times 12 \bar{a}_{50:10}^{(12)} &amp;= 3600[\alpha(12) \bar{a}_{50:10} - \beta(12)(1 - _{10}E_{50})] \\
&amp;= 3600[\alpha(12)(\bar{a}_{50} - _{10}E_{50} \bar{a}_{60}) - \beta(12)(1 - _{10}E_{50})] \\
&amp;= 3600[1.00028(13.2668 - 0.51081 \times 11.1454 - 0.46812(1 - 0.51081)] \\
&amp;= 26448.2612.
\end{aligned}
$$

The answer is (1) - (2) = 26038.6, which corresponds to option (B).

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 191 -->

178 Chapter 4 Life Annuities

## Method 3: Using Woolhouse’s formula

You can approximate $m$thly life annuities by using Woolhouse’s formula, which does not need the assumption of UDD.

Woolhouse’s formula (with three terms) for whole life annuities is given by

$$
\bar{a}_x^{(m)} \approx \bar{a}_x - \frac{m - 1}{2m} - \frac{m^2 - 1}{12m^2} (\delta + \mu_x).
$$

Note:

- Rather than the full formula, you may be asked in the exam to use Woolhouse’s formula with two terms only, that is,

$$
\bar{a}_x^{(m)} \approx \bar{a}_x - \frac{m - 1}{2m}.
$$

This shorter formula, of course, will give a less accurate approximation.

- Letting $m$ go to infinity, we have

$$
\bar{a}_x \approx \bar{a}_x - \frac{1}{2} - \frac{1}{12} (\delta + \mu_x).
$$

- If $\mu_x$ is not given, you should estimate it by using the following formula:

$$
\mu_x \approx -\frac{\ln p_{x-1} + \ln p_x}{2}
$$

Woolhouse’s formula is also available for $n$-year temporary and $n$-year deferred life annuities.

The formulas are summarized in the following table.

|  Policy | Approximation formula  |
| --- | --- |
|  Whole life | $\bar{a}_x^{(m)} = \bar{a}_x - \frac{m - 1}{2m} - \frac{m^2 - 1}{12m^2} (\delta + \mu_x)$  |
|  $n$-year temporary | $\bar{a}_{x:\overline{m}}^{(m)} = \bar{a}_{x:\overline{m}} - \frac{m - 1}{2m} (1 - {}_nE_x) - \frac{m^2 - 1}{12m^2} (\delta + \mu_x - {}_nE_x(\delta + \mu_{x+n}))$  |
|  $n$-year deferred | ${{}_{n}|\bar{a}_x^{(m)}={}_{n}|\bar{a}_x-\frac{m-1}{2m}{}_{n}{E_x}-\frac{m^2-1}{12{m^2}}{}_{n}{E_x}(\delta+\mu_{x+n})}$  |

These formulas are not easy to memorize. In the exam formula sheet, the formula for whole life is provided. With this formula, the other two formulas can be derived easily by using the relations in Section 4.5.

© ACTEX Learning
AAM-L Study Manual 2022



<!-- page 192 -->

4.8 Useful Shortcuts
179

## Example 4.14. [MLC Sample #284]

John approximates values of $\bar{a}_{80}^{(m)}$ using Woolhouse's formula with three terms. His results are: $\bar{a}_{80}^{(2)} = 8.29340$ and $\bar{a}_{80}^{(4)} = 8.16715$.

Calculate $\bar{a}_{80}^{(12)}$ using Woolhouse's formula with three terms and using the same mortality and interest rate assumptions as John.

(A) 8.12525
(B) 8.10415
(C) 8.08345
(D) 8.06275
(E) 8.04135

**Solution:** Woolhouse's formula with three terms is given by

$$
\bar{a}_{80}^{(m)} = \bar{a}_{80} - \frac{m - 1}{2m} - \frac{m^2 - 1}{12m^2} (\delta + \mu_{80}).
$$

Setting $m = 2$, we have

$$
\bar{a}_{80}^{(2)} = 8.29340 = \bar{a}_{80} - \frac{1}{4} - \frac{3}{48} (\delta + \mu_{80}).
$$

Setting $m = 4$, we have

$$
\bar{a}_{80}^{(4)} = 8.16715 = \bar{a}_{80} - \frac{3}{8} - \frac{15}{192} (\delta + \mu_{80}).
$$

Subtracting $\bar{a}_{80}^{(4)}$ from $\bar{a}_{80}^{(2)}$, we have

$$
8.29340 - 8.16715 = -\frac{1}{4} + \frac{3}{8} - \left(\frac{3}{48} - \frac{15}{192}\right) (\delta + \mu_{80}),
$$

which gives $\delta + \mu_{80} = 0.08$.

Substituting $m = 2$, $\bar{a}_{80}^{(2)} = 8.29340$ and $\delta + \mu_{80} = 0.08$ into the formula, we obtain

$$
\bar{a}_{80} = \bar{a}_{80}^{(2)} + \frac{1}{4} + \frac{3}{48} (0.08) = 8.5484.
$$

Finally, substituting $m = 12$, $\delta + \mu_{80} = 0.08$, and $\bar{a}_{80} = 8.5484$ into the formula, we obtain

$$
\bar{a}_{80}^{(12)} = \bar{a}_{80} - \frac{11}{24} - \frac{143}{1728} (\delta + \mu_{80}) = 8.54840 - \frac{11}{24} - \frac{143}{1728} (0.08) = 8.08345.
$$

Hence, the answer is (C).

☐

## 4.8 Useful Shortcuts

### Constant Force of Mortality

If the force of mortality is constant beyond age $x$, then $\bar{a}_x = \frac{1}{\mu + \delta}$.

We suggest that you remember the formula for $\bar{a}_x$ only. Formulas for other APVs can be derived straightforwardly without using integration. For example,

$$
n! \bar{a}_x = v^n n p_x \bar{a}_{x+n} = e^{-\delta n} e^{-\mu n} \frac{1}{\mu + \delta} = \frac{e^{-(\delta + \mu)n}}{\mu + \delta},
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 193 -->

180

Chapter 4 Life Annuities

$$
\bar{a}_{x:\overline{n}} = \bar{a}_{x} - {}_{n!}\bar{a}_{x} = \frac{1}{\mu + \delta} \left(1 - e^{-(\delta + \mu)n}\right).
$$

## De Moivre’s Law

While it is not hard to show that $\bar{a}_x = \frac{(\bar{D}\bar{a})_{\overline{\omega - x}}}{\omega - x}$, it is not easy to compute $(\bar{D}\bar{a})_{\overline{\omega - x}}$ and it is easier to calculate annuities using insurances.

## The Exam Life Table

The Standard Ultimate Life Table gives values of $\bar{a}_x, \bar{a}_{x:\overline{101}}$ and $\bar{a}_{x:\overline{201}}$. Below is a portion of the Standard Ultimate Life Table. Note that the table assumes an interest rate of $5\%$.

|  $x$ | $l_x$ | $q_x$ | $\bar{a}_x$ | $A_x$ | $^2A_x$ | $\bar{a}_{x:\overline{101}}$ | $\bar{a}_{x:\overline{201}}$  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  65 | 94,579.7 | 0.005915 | 13.5498 | 0.35477 | 0.15420 | 7.8435 | 11.8920  |
|  66 | 94,020.3 | 0.006619 | 13.2557 | 0.36878 | 0.16507 | 7.8126 | 11.7622  |
|  67 | 93,398.1 | 0.007409 | 12.9542 | 0.38313 | 0.17654 | 7.7781 | 11.6199  |
|  68 | 92,706.1 | 0.008297 | 12.6456 | 0.39783 | 0.18862 | 7.7396 | 11.4643  |
|  69 | 91,936.9 | 0.009294 | 12.3302 | 0.41285 | 0.20133 | 7.6968 | 11.2949  |
|  70 | 91,082.4 | 0.010413 | 12.0083 | 0.42818 | 0.21467 | 7.6491 | 11.1109  |

Note that the APVs for temporary life annuities for other values of $n$ and APV for deferred annuities are not given. We can compute them quickly by using the relations introduced in Section 4.5. For example,

$$
\begin{aligned}
&amp;{}_4! \bar{a}_{65} = v^4 {}_{4}p_{65} \bar{a}_{69} \\
&amp;= \frac{1}{1.05^4} \frac{l_{69}}{l_{65}} \bar{a}_{69} \\
&amp;= \frac{1}{1.05^4} \times \frac{91936.9}{94579.7} \times 12.3302 \\
&amp;= 9.8606.
\end{aligned}
$$

(If you are asked to compute ${}_{5!}\bar{a}_{65}$, you can use the value of ${}_{5}E_{65}$ in the table directly.) Also,

$$
\begin{aligned}
\bar{a}_{65:\overline{41}} &amp;= \bar{a}_{65} - {}_{4!}\bar{a}_{65} \\
&amp;= 13.5498 - 9.8606 \\
&amp;= 3.6892.
\end{aligned}
$$

Since the Standard Ultimate Life Table only gives $^2A_x$ but not $^2\bar{a}_x$, we use

$$
\operatorname{Var}(Y) = \frac{^2A_{x:\overline{n}} - (A_{x:\overline{n}})^2}{d^2}
$$

to compute variance of the present value random variable for a life annuity due.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 194 -->

4.8 Useful Shortcuts
181

Example 4.15. *You are given:*

(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$

Let $Y$ be the present value random variable for a 5-year fully discrete life annuity due on (65).

Calculate $\operatorname{Var}(Y)$.

Solution: We use $\operatorname{Var}(Y) = \frac{^2A_{65:\overline{5}|} - (A_{65:\overline{5}|})^2}{d^2}$.

$$
A_{65:\overline{5}|}^1 = A_{65} - {}_5E_{65}A_{70} = 0.35477 - 0.75455 \times 0.42818 = 0.031687
$$

$$
A_{65:\overline{5}|} = A_{65:\overline{5}|}^1 + {}_5E_{65} = 0.031687 + 0.75455 = 0.78624
$$

At a double force of interest,

$$
{}^2A_{65:\overline{5}|}^1 = {}^2A_{65} - {}_5^2E_{65}^2A_{70} = 0.15420 - {}_15^2E_{65} \times 0.21467.
$$

Now the question is: how to compute ${}_5^2E_{65}$? The easiest method is to use the fact that at a double force of interest, the discount factor ${}^2v$ is

$$
{}^2v = e^{-2\delta} = v^2,
$$

and hence ${}_n^2E_x = v^{2n}{}_np_x = v^n {}_nE_x$. So,

$$
{}^2A_{65:\overline{5}|}^1 = 0.15420 - \frac{0.75455}{1.05^5} \times 0.21467 = 0.027285,
$$

$$
{}^2A_{65:\overline{5}|} = {}_n^2A_{65:\overline{5}|}^1 + {}_5^2E_{65} = 0.027285 + \frac{0.75455}{1.05^5} = 0.61849,
$$

and the variance is

$$
\frac{0.61849 - 0.78624^2}{(0.05/1.05)^2} = 0.13965.
$$

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 195 -->

182 Chapter 4 Life Annuities

# 4.9 Exercise 4

1. ☑ You are given:
(i) $\bar{A}_{40} = 0.16132$
(ii) $^2\bar{A}_{40} = 0.04863$
(iii) $i = 0.06$

Find $\operatorname{Var}(\bar{a}_{\overline{T_{40}}})$.

2. ☑ You are given:
(i) $\bar{a}_{20:\overline{50}|} = 12.13$
(ii) $i = 0.05$

Find $A_{20:\overline{50}|}$.

3. ☑ You are given:
(i) $l_x = 95 - x$ for $0 \leq x < 95$.
(ii) $\delta = 0.05$

Find $\bar{a}_{25}$.

4. ☑ You are given:
(i) $A_x = 0.24$
(ii) $A_{x+20} = 0.40$
(iii) $_{20}E_x = 0.30$
(iv) $d = 0.08$

Find $\bar{a}_{x:\overline{50}|}$.

5. ☑ You are given:
(i) $A_{60} = 2A_{40}$
(ii) $\bar{a}_{40} = 3\bar{a}_{60}$

Find $A_{40}$.

6. ☑ For a special whole life annuity on (30), you are given:
(i) The annuity pays 1,000 a year for the first 20 years and 2,000 a year thereafter.
(ii) All payments are made at the beginning of the year.
(iii) Mortality follows the Standard Ultimate Life Table.
(iv) $i = 0.05$

Find the actuarial present value of this annuity.

© ACTEX Learn'.g
FAM-L Study Manual 2022



<!-- page 196 -->

4.9 Exercise 4
183

7. ☑ For a special 3-year temporary life annuity due on $(x)$, you are given:
(i) The annuity has payments of 10, 20 and 30.
(ii) $p_x = p_{x+1} = 0.9$
(iii) $i = 0.05$
(iv) $Y$ is the present value random variable for this annuity.
Find $\operatorname{Var}(Y)$.

8. ☑ You are given:
(i) $\mu_{x + t} = \left\{ \begin{array}{ll} 0.04, &amp; 0 \leq t < 10 \\ 0.06, &amp; t \geq 10 \end{array} \right.$
(ii) $\delta = \left\{ \begin{array}{ll} 0.05, &amp; 0 \leq t < 10 \\ 0.08, &amp; t \geq 10 \end{array} \right.$
Calculate $\bar{a}_x$.

9. ☑ You are given:
(i) For 72,000, $(x)$ can buy a life annuity due that pays 4,000 a year.
(ii) For 80,000, $(x)$ can buy a life annuity due that pays 3,000 a year for the first 20 years and 6,000 a year thereafter.
Calculate the actuarial present value of a 20-year temporary life annuity due that pays 5,000 a year.

10. ☑ A person aged 25 purchases a life annuity due that pays $2 at $t = 0$, $4 at $t = 1$, $6 at $t = 2$, $8 at $t = 3$, and $10 each year thereafter. You are given:
(i) $(I\bar{a})_{25;\overline{5}]} = 9.54$
(ii) $\bar{a}_{30} = 15.8$
(iii) $i = 0.05$
(iv) $_{5}p_{25} = 0.9^{5}$
Find the actuarial present value of this annuity.

11. ☑ You are given:
(i) $\bar{a}_x = 13.65$
(ii) $i = 0.05$
(iii) Deaths are uniformly distributed over each year of age.
Find $\bar{a}_x$.

12. ☑ Using the Standard Ultimate Life Table with $i = 0.05$, find $\bar{a}_{25;\overline{25}}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 197 -->

184 Chapter 4 Life Annuities

13. You are given:
(i) Mortality follows the Standard Ultimate Life Table.
(ii) Deaths are uniformly distributed over each year of age.
(iii) $i = 0.05$
Find $_{20|}\bar{a}_{25}^{(2)}$.

14. You are given:
(i) Mortality follows the Standard Ultimate Life Table.
(ii) Deaths are uniformly distributed over each year of age.
(iii) $i = 0.05$
Find $a_{25:\overline{20}|}^{(4)}$.

15. You are given:
(i) $\bar{a}_{25:\overline{20}|} = 17$
(ii) $\delta = 0.05$
(iii) $_{20}p_{25} = 0.8$
(iv) $\mu_{25} = 0.02$
(v) $\mu_{45} = 0.03$
Find $\bar{a}_{25:\overline{20}|}^{(2)}$ by using Woolhouse's formula with three terms.

16. You are given:
(i) $\bar{a}_{25} = 26$
(ii) $\delta = 0.02$
(iii) $p_{24} = p_{25} = 0.9$
Find $\bar{a}_{25}^{(4)}$ by using Woolhouse's formula with three terms.

17. You are given:
(i) $\mu_x = 0.02$ for all $x \geq 0$.
(ii) $\delta = 0.03$
Calculate the following:
(a) $(\bar{I}\bar{a})_{x:\overline{2}|}$
(b) $(I\bar{a})_{x:\overline{2}|}$
(c) $(I\bar{a})_{x:\overline{2}|}$
(d) $(Ia)_{x:\overline{2}|}$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 198 -->

4.9 Exercise 4
185

18. ☐ (Nov 2002 #4) You are given:
(i) $\mu_{x + t} = 0.01$, $0 \leq t < 5$
(ii) $\mu_{x + t} = 0.02$, $t \geq 5$
(iii) $\delta = 0.06$

Calculate $\bar{a}_x$.

(A) 12.5
(B) 13.0
(C) 13.4
(D) 13.9
(E) 14.3

19. ☐ (Nov 2001 #17) For a group of individuals all age $x$, you are given:
(i) 30% are smokers and 70% are non-smokers.
(ii) The constant force of mortality for smokers is 0.06.
(iii) The constant force of mortality for non-smokers is 0.03.
(iv) $\delta = 0.08$

Calculate $\mathrm{Var}(\bar{a}_{\overline{T_x}})$ for an individual chosen at random from this group.

(A) 13.0
(B) 13.3
(C) 13.8
(D) 14.1
(E) 14.6

20. ☐ (May 2000 # 39) For a continuous whole life annuity of 1 on $(x)$, you are given:
(i) $T_x$, the future lifetime of $(x)$, follows a constant force of mortality 0.06.
(ii) The force of interest is 0.04.

Calculate $\Pr(\bar{a}_{\overline{T_x}} > \bar{a}_x)$.

(A) 0.40
(B) 0.44
(C) 0.46
(D) 0.48
(E) 0.50

21. ☐ (Nov 2002 #31) For 20-year deferred whole life annuity—due of 1 per year on (45), you are given:
(i) Mortality follows De Moivre’s law with $\omega = 105$. That is, $l_x = 105 - x$ for $x \leq 105$.
(ii) $i = 0$

Calculate the probability that the sum of the annuity payments actually made will exceed the actuarial present value at issue of the annuity.

(A) 0.425
(B) 0.450
(C) 0.475
(D) 0.500
(E) 0.525

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 199 -->

186 Chapter 4 Life Annuities

22. ☐ (May 2000 #29) For a whole life annuity—due of 1 on $(x)$, payable annually:

(i) $q_{x} = 0.01$
(ii) $q_{x + 1} = 0.05$
(iii) $i = 0.05$
(iv) $\check{a}_{x + 1} = 6.951$

Calculate the change in the actuarial present value of this annuity—due if $p_{x+1}$ is increased by 0.03.

(A) 0.16
(B) 0.17
(C) 0.18
(D) 0.19
(E) 0.20

23. ☐ (Nov 2003 # 32) Your company currently offers a whole life annuity product that pays the annuitant 12,000 at the beginning of each year. A member of your product development team suggests enhancing the product by adding a death benefit that will be paid at the end of the year of death.

Using a discount rate, $d$, of $8\%$, calculate the death benefit that minimizes the variance of the present value random variable of the new product.

(A) 0
(B) 50,000
(C) 100,000
(D) 150,000
(E) 200,000

24. ☐ (Nov 2000 # 20) $Y$ is the present value random variable for a special 3-year temporary life annuity—due on $(x)$. You are given:

(i) $t p_{x} = 0.9^{t},\quad t\geq 0$
(ii) $K$ is the curtate future lifetime random variable for $(x)$.
(iii) $Y = \left\{ \begin{array}{ll} 1.00, &amp; K = 0 \\ 1.87, &amp; K = 1 \\ 2.72, &amp; K = 2,3,\ldots \end{array} \right.$

Calculate $\operatorname{Var}(Y)$.

(A) 0.19
(B) 0.30
(C) 0.37
(D) 0.46
(E) 0.55

25. ☐ (Nov 2004 #40) For a special 3-year temporary life annuity—due on $(x)$, you are given:

(i)
|  t | Annuity Payment | $p_{x+t}$  |
| --- | --- | --- |
|  0 | 15 | 0.95  |
|  1 | 20 | 0.90  |
|  2 | 25 | 0.85  |

(ii) $i = 0.06$

Calculate the variance of the present value random variable for this annuity.

(A) 91
(B) 102
(C) 114
(D) 127
(E) 139

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 200 -->

4.9 Exercise 4
187

26. (CAS Nov 2003 #9) $Ia$ and $I\bar{a}$ represent standard increasing annuities. A person aged 20 buys a special five-year temporary life annuity—due, with payments of 1, 3, 5, 7 and 9. Given:

(i) $\bar{a}_{20:\overline{4}]} = 3.41$
(ii) $a_{20:\overline{4}]} = 3.04$
(iii) $(I\bar{a})_{20:\overline{4}]} = 8.05$
(iv) $(Ia)_{20:\overline{4}]} = 7.17$

Calculate the net single premium.

(A) Less than 18.0
(B) At least 18.0, but less than 18.5
(C) At least 18.5, but less than 19.0
(D) At least 19.0, but less than 19.5
(E) At least 19.5

27. (CAS Nov 2004 # 1) A special 30-year annuity—due on a person age 30 pays 10 for the first 10 years, 20 for the next 10 years and 30 for the last 10 years. Given:

(i) $_{20}E_{30} = m$
(ii) $\bar{a}_{30:\overline{10}} = u$
(iii) $\bar{a}_{30:\overline{30}} = v$
(iv) $\bar{a}_{50:\overline{10}} = w$

Which of the following represents the actuarial present value of this annuity?

(A) $20v + 10w(1 - m)$
(B) $10u + 20v + 10w$
(C) $10u + 20v + 10mw$
(D) $-10u + 20v + 10mw$
(E) $-20u + 20v + 10w$

28. (May 2005 # 26) You are given:

(i) $\mu_{x + t} = 0.03$, $t \geq 0$
(ii) $\delta = 0.05$
(iii) $g$ is the standard deviation of $\bar{a}_{\overline{T_x}}$.
(iv) $T_{x}$ is the future lifetime random variable.

Calculate $\operatorname{Pr}(\bar{a}_{\overline{T_x}} > \bar{a}_x - g)$

(A) 0.53
(B) 0.56
(C) 0.63
(D) 0.68
(E) 0.79

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 201 -->

188 Chapter 4 Life Annuities

29. ☐ (Nov 2005 #20) For a group of lives age $x$, you are given:

(i) Each member of the group has a constant force of mortality that is drawn from the uniform distribution on $[0.01, 0.02]$.
(ii) $\delta = 0.01$

For a member selected at random from this group, calculate the actuarial present value of a continuous lifetime annuity of 1 per year.

(A) 40.0
(B) 40.5
(C) 41.1
(D) 41.7
(E) 42.3

30. ☐ (Nov 2005 #24) For a special increasing whole life annuity—due on (40), you are given:

(i) $Y$ is the present value random variable.
(ii) Payments are made once every 30 years, beginning immediately.
(iii) The payment in year 1 is 10, and payments increase by 10 every 30 years.
(iv) Mortality follows De Moivre’s law, with $\omega = 110$.
(v) $i = 0.04$

Calculate $\operatorname{Var}(Y)$.

(A) 10.5
(B) 11.0
(C) 11.5
(D) 12.0
(E) 12.5

31. ☐ (MLC Sample Question #285) You are given:

(i) The force of mortality follows Makeham’s law where $A = 0.00020$, $B = 0.000003$ and $c = 1.10000$.
(ii) The annual effective rate of interest is $5\%$.

Calculate $\frac{1}{11}a_{70: \overline{21}}$.

(A) 1.73
(B) 1.76
(C) 1.79
(D) 1.82
(E) 1.85

32. ☐ You are given:

(i) $i = 1/24$
(ii) $\bar{a}_x = 10$
(iii) ${}^2\bar{a}_x = 6$

Let $Y$ be the present value random variable of a life annuity due of 1 issued to $(x)$.

Calculate $\operatorname{Var}(Y)$.

(A) 10
(B) 36
(C) 100
(D) 106
(E) 392

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 202 -->

4.9 Exercise 4
189

33. You are given:
(i) $\bar{a}_x = 10$
(ii) $^2\bar{a}_x = 7.375$
(iii) $\operatorname{Var}(\bar{a}_{\overline{T_x}}) = 50$

Find $\bar{A}_x$.

(A) 0.085
(B) 0.125
(C) 0.600
(D) 0.650
(E) 0.825

34. You are given:
(i) $\bar{a}_{\overline{501}}^{(4)} = 17.287$
(ii) $A_x = 0.1025$
(iii) Deaths are uniformly distributed over each year of age.

Find $\bar{a}_x^{(4)}$.

(A) 15.48
(B) 15.51
(C) 15.75
(D) 15.82
(E) 15.86

35. In this question we give a guided proof of the variance of the present value random variable for a fully continuous $n$-year deferred life annuity. The proof relies on

$$
\operatorname{Var}(A) = \operatorname{E}[\operatorname{Var}(A \mid B)] + \operatorname{Var}[\operatorname{E}(A \mid B)].
$$

See Section 1.5 of Appendix 1 if you are not familiar with this formula.

Let

$$
Y = \left\{ \begin{array}{c c} 0 &amp; T_x \leq n \\ \bar{a}_{\overline{T_x}} - \bar{a}_{\overline{n_1}} = v^n \bar{a}_{\overline{T_x} - n_1} &amp; T_x > n \end{array} \right.,
$$

and

$$
I_S = \left\{ \begin{array}{l l} 0 &amp; \text{if } T_x \leq n \\ 1 &amp; \text{if } T_x > n \end{array} \right..
$$

(a) Find $\operatorname{E}(Y \mid I_S = 0)$ and $\operatorname{Var}(Y \mid I_S = 0)$.
(b) Find $\operatorname{E}(Y \mid I_S = 1)$ and $\operatorname{Var}(Y \mid I_S = 1)$.
(c) Hence, show that $\operatorname{Var}(Y) = {}_n p_x v^{2n} \left[ \frac{2}{\delta} \left( \bar{a}_{x+n} - {}^2 \bar{a}_{x+n} \right) - \left( \bar{a}_{x+n} \right)^2 \right] + {}_n p_{xn} q_x \left( v^n \bar{a}_{x+n} \right)^2$.
(d) Simplify the above to $\operatorname{Var}(Y) = \frac{2}{\delta} \left( v^n {}_{n|} \bar{a}_x - {}_{n|}^2 \bar{a}_x \right) - \left( {}_{n|} \bar{a}_x \right)^2$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 203 -->

190 Chapter 4 Life Annuities

For Questions 36 to 38, you are given:

(i) $i = 0.05$
(ii) ${}_{10|A_{40}} = 0.178809, A_{40} = 0.20799, {}_{10}E_{40} = 0.590041$
(iii) ${}^{2}A_{40} = 0.06741, {}^{2}A_{50} = 0.12446$
(iv) $\check{a}_{50} = 14.63606$

Let $Y$ be the present value random variable for a 10-year deferred life annuity—due to (40) of 1 per year.

Let $Z_{1}$ be the present value random variable for a whole life insurance of 1 on (40) with benefits at the end of the year of death.

Let $Z_{2}$ be the present value random variable for a 10-year endowment insurance of 1 on (40) with benefits at the end of the year of death.

36. ☑ Express $Y$ as a linear function of $Z_{1}$ and $Z_{2}$.

(A) $Z_{1} + 2Z_{2}$
(B) $Z_{1} - Z_{2}$
(C) $Z_{2} - Z_{1}$
(D) $21(Z_{1} - Z_{2})$
(E) $21(Z_{2} - Z_{1})$

37. ☑ Calculate $\operatorname{E}(Z_1Z_2)$.

(A) 0.13
(B) 0.14
(C) 0.15
(D) 0.16
(E) 0.17

38. ☑ The variance of $Y$ is closest to

(A) 7
(B) 8
(C) 9
(D) 10
(E) 11

39. ☑ For a 5-year deferred whole life annuity—due of 1 on $(x)$, you are given:

(i) $\mu_{x + t} = 0.01$ for $t \geq 0$
(ii) $i = 0.04$
(iii) $\check{a}_{x:\overline{51}} = 4.542$
(iv) $S$ denotes the sum of the annuity payments.

Calculate $\operatorname{Pr}(S > _{51}\check{a}_x)$.

(A) 0.81
(B) 0.82
(C) 0.83
(D) 0.84
(E) 0.85

40. ☑ You are given:

(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$
(iii) Deaths are uniformly distributed over each year of age.

Let $Y$ be the present value random variable for a 10-year discrete life annuity due that pays $1 at the beginning of each quarter as long as a life aged 40 at issue is still alive.

Find $\operatorname{Var}(Y)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 204 -->

4.9 Exercise 4
191

41. You are given $\delta = 0.05$, and that $l_{x} = 120 - x$ for $0 \leq x \leq 120$. Find the lower quartile, median and upper quartile for the following:

(a) the present value random variable for a fully continuous whole life annuity of 1 per year issued to a life age 40;
(b) the present value random variable for a fully continuous 50-year life annuity of 1 per year issued to a life age 40;
(c) the present value random variable for a fully continuous 25-year deferred whole life annuity of 1 per year issued to a life age 40.

42. (a) Prove that

$$
\ddot{a}_{x:\overline{n}_i} = \ddot{a}_{x} - v^n_n p_x \ddot{a}_{x+n}.
$$

(b) Using the result form part (a) and the relation $n_i \ddot{a}_x = \ddot{a}_x - \ddot{a}_{x:\overline{n}_i}$, show that

$$
n_i \ddot{a}_x = v^n_n p_x \ddot{a}_{x+n}.
$$

43. You are given:

(i) $Y$ is the present value random variable for a continuous whole life annuity of 1 per year on (40).
(ii) $\mu_{x} = \frac{1}{120 - x}$ for $x < 120$
(iii) $\delta = 0.05$
(a) Sketch the relationship between $Y$ and $T_{40}$.
(b) Compute $\operatorname{Var}(Y)$.
(c) Calculate the $75^{\text{th}}$ percentile of the distribution of $Y$.

44. (a) Describe the annuity with the following present value random variable:

$$
Y = \left\{ \begin{array}{cc}
v^{T_x} \overline{a}_{n-T_x!} &amp; T_x \leq n \\
0 &amp; T_x > n
\end{array} \right..
$$

(b) Show that $\operatorname{E}(Y) = \ddot{a}_{\overline{n}_i} - \ddot{a}_{x:\overline{n}_i}$.
(c) Explain the answer in (b) by general reasoning.

45. For a cohort, you are given $d_x = 1$ for $x = 0,1,\ldots,99$, and $\omega = 100$.

(a) Show that $k_i q_0 = 0.01$ for $k = 0,1,\ldots,99$. What does this result imply?
(b) Find $A_{50:\overline{25}]}$ at $i = 0.05$.
(c) Hence, or otherwise, find $\ddot{a}_{50:\overline{25}]}$ at $i = 0.05$.
(d) Hence, find $a_{50:\overline{25}]}$ at $i = 0.05$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 205 -->

192 Chapter 4 Life Annuities

46. You are given:
(i) $A_{x} = 0.125$
(ii) $i = 0.05$
(iii) $p_x = 0.95$

Calculate the following:
(a) $\bar{a}_x$
(b) $a_{x}$
(c) $A_{x + 1}$
(d) $\bar{A}_x$ assuming deaths are uniformly distributed between integer ages.
(e) $\bar{a}_x$ assuming deaths are uniformly distributed between integer ages.

47. (a) Prove that
$$
\bar{a}_{x:\overline{m}} = 1 + v p_x \bar{a}_{x+1:\overline{n-1}}.
$$
(b) Verbally interpret the recursive relation in part (a).

48. Let $x$ and $m$ be positive integers.
(a) Write down in summation form the formula for $A_{x}^{(m)}$.
(b) Explain the following equation verbally:
$$
\bar{a}_{x}^{(m)} = \frac{1}{m} + \frac{i}{m} E_{x} \times \bar{a}_{x+\frac{i}{m}}^{(m)}.
$$
(c) Show that if deaths between integer ages are uniformly distributed, then
$$
\bar{a}_{x}^{(m)} = \alpha(m) \bar{a}_{x} - \beta(m),
$$
where $\alpha(m) = \frac{id}{i^{(m)}d^{(m)}}$ and $\beta(m) = \frac{i - i^{(m)}}{i^{(m)}d^{(m)}}$. You may use the fact that $A_{x}^{(m)} = \frac{i}{i^{(m)}} A_{x}$ under the mentioned assumption.
(d) You are given $i = 0.05$, and mortality follows the Standard Ultimate Life Table.
Assuming deaths between integer ages are uniformly distributed, calculate the following:
(i) $\bar{a}_{60}^{(2)}$
(ii) $a_{60}^{(2)}$
(iii) $\bar{a}_{60}$
(iv) $\bar{a}_{60.5}^{(2)}$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 206 -->

4.10 Solutions to Exercise 4
193

# 4.10 Solutions to Exercise 4

1. $\operatorname{Var}(\bar{a}_{\overline{T_{40}}}) = \frac{^2\bar{A}_{40} - \bar{A}_{40}^2}{\delta^2} = \frac{0.04863 - 0.16132^2}{(\ln 1.06)^2} = 6.6581$

2. Using the $Y-Z$ relation, we have $\bar{a}_{20:\overline{30}|} = \frac{1 - A_{20:\overline{30}|}}{d}$.

We have $d = \frac{i}{1 + i} = \frac{0.05}{1.05} = \frac{1}{21}$. Hence, $A_{20:\overline{30}|} = 1 - 12.13 / 21 = 0.4224$.

3. Statement (i) implies that mortality follows De Moivre's law with $\omega = 95$. Recall that under De Moivre's law, $\bar{A}_x = \frac{\bar{a}_{\overline{\omega - x}|}}{\omega - x}$.

Hence, $\bar{A}_{25} = \frac{\bar{a}_{\overline{70}|}}{70} = \frac{1 - e^{-70\delta}}{70\delta} = 0.277086$.

Finally, $\bar{a}_{25} = \frac{1 - \bar{A}_{25}}{\delta} = \frac{1 - 0.277086}{0.05} = 14.4583$.

4. First, note that $A_{x:\overline{20}|}^{1} = A_{x} - {}_{20}|A_{x} = A_{x} - {}_{20}E_{x}A_{x + 20} = 0.24 - 0.30 \times 0.40 = 0.12$.

Second, $A_{x:\overline{20}|} = {}_{20}E_x = 0.30$.

This means $A_{x:\overline{20}|} = A_{x:\overline{20}|}^{1} + A_{x:\overline{20}|} = 0.12 + 0.30 = 0.42$.

Finally, $\bar{a}_{x:\overline{20}|} = \frac{1 - A_{x:\overline{20}|}}{d} = \frac{1 - 0.42}{0.08} = 7.25$.

5. From Statement (ii),

$$
\bar{a}_{40} = 3\bar{a}_{60}
$$

$$
\frac{1 - A_{40}}{d} = 3 \left(\frac{1 - A_{60}}{d}\right)
$$

$$
1 - A_{40} = 3 - 3A_{60}
$$

From Statement (i), $A_{60} = 2A_{40}$. Hence, $1 - A_{40} = 3 - 6A_{40}$, which gives $A_{40} = 0.4$.

6. The APV of the annuity is given by

$$
1000 (\bar{a}_{30} + {}_{20}E_{30}\bar{a}_{50}) = 1000 \times (19.3834 + 0.37254 \times 17.0245) = 25726.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 207 -->

194 Chapter 4 Life Annuities

7. First, you need to derive the distribution of $Y$.

If $(x)$ dies in the first year, he/she receives only the first payment and the present value of that is 10. The probability of this is 0.1.

If $(x)$ dies in the second year, he/she receives two payments and the present value of these is $10 + 20/1.05 = 29.0476$. The probability of this is $0.9 \times 0.1 = 0.09$.

If $(x)$ survives two years, he/she gets all three payments and the present value of these is $10 + 20/1.05 + 30/1.05^2 = 56.2585$. The probability of this is $0.9 \times 0.9 = 0.81$.

The distribution of $Y$ is summarized in the following table:

|  y | Pr(Y = y)  |
| --- | --- |
|  10 | 0.1  |
|  29.0476 | 0.09  |
|  56.2585 | 0.81  |

Thus,

$$
\begin{array}{l}
\mathrm{E}(Y) = 10 \times 0.1 + 29.0476 \times 0.09 + 56.2585 \times 0.81 = 49.1837, \\
\mathrm{E}(Y^2) = 10^2 \times 0.1 + 29.0476^2 \times 0.09 + 56.2585^2 \times 0.81 = 2649.6039, \\
\mathrm{Var}(Y) = 2649.6039 - 49.1837^2 = 230.57.
\end{array}
$$

8. When $0 \leq t < 10$, we have $v^t_t p_x = e^{-0.05t} e^{-0.04t} = e^{-0.09t}$.

When $t \geq 10$, we have $v^t_t p_x = e^{-0.5} e^{-0.08(t-10)} e^{-0.4} e^{-0.06(t-10)} = e^{-0.9} e^{-0.14(t-10)}$.

Hence,

$$
\begin{array}{l}
\bar{a}_x = \int_0^\infty v^t_t p_x \, dt \\
= \int_0^{10} v^t_t p_x \, dt + \int_{10}^\infty v^t_t p_x \, dt \\
= \int_0^{10} e^{-0.09t} \, dt + e^{-0.9} \int_{10}^\infty e^{-0.14(t-10)} \, dt \\
= \left. \frac{e^{-0.09t}}{-0.09} \right|_0^1 + e^{-0.9} \left. \frac{e^{-0.14(t-10)}}{-0.14} \right|_1^0 \\
= 6.594 + 2.904 = 9.498.
\end{array}
$$

9. Our objective is to find $5000\bar{a}_{x:\overline{50}}$.

From Statement (i), we have $4000\bar{a}_x = 72000$, which gives $\bar{a}_x = 18$.

The annuity described in Statement (ii) may be treated as an annuity that pays 6000 a year for life minus an annuity that pays 3000 a year. Then,

$$
\begin{array}{l}
6000\bar{a}_x - 3000\bar{a}_{x:\overline{50}} = 80000 \\
3000\bar{a}_{x:\overline{50}} = 28000 \\
\bar{a}_{x:\overline{50}} = 9.3333 \\
\end{array}
$$

Hence, the answer is $5000 \times 9.3333 = 46667$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 208 -->

4.10 Solutions to Exercise 4
195

10. This annuity can be viewed as a combination of the following:

(I) An annually increasing 5-year temporary annuity due that pays $2, $4, $6, $8 and $10;
(II) A 5-year deferred life annuity due that pays $10 each year.

Hence, the APV is given by

$$
\begin{array}{l}
2(I \ddot{a})_{25; \text{¶}} + 10_{51} \ddot{a}_{25} = 2(I \ddot{a})_{25; \text{¶}} + 10v^{5}_{5}p_{25} \ddot{a}_{30} \\
= 2 \times 9.54 + \frac{10}{1.05^{5}} \times 0.9^{5} \times 15.8 = 92.18.
\end{array}
$$

11. $\ddot{a}_x = \alpha(\infty) \ddot{a}_x - \beta(\infty) = 1.00020 \ddot{a}_x - 0.50823 = 13.1445.$

Alternatively, since $\ddot{a}_x = \frac{1 - A_x}{d}$, we have $A_x = 1 - d \ddot{a}_x = 1 - \frac{0.05}{1.05} \times 13.65 = 0.35$.

Under UDD, $\tilde{A}_x = \frac{i}{\delta} A_x = 1.02480 \times 0.35 = 0.35868.$

Finally, $\ddot{a}_x = \frac{1 - \tilde{A}_x}{\delta} = \frac{1 - 0.35868}{\ln 1.05} = 13.1445.$

Note that the values of $\frac{i}{\delta}, \alpha(\infty)$ and $\beta(\infty)$ can be found in the interest functions table.

12. The most efficient way is to make use of the relation

$$
\ddot{a}_{25; \text{¶}} = \ddot{a}_{25} - {}_{251} \ddot{a}_{25} = \ddot{a}_{25} - {}_{25} E_{25} \ddot{a}_{50}.
$$

Since ${}_{25} E_{25} = {}_{20} E_{25}$ ${}_{5} E_{45} = 0.37373 \times 0.77991 = 0.291476,$

$$
\ddot{a}_{25; \text{¶}} = 19.7090 - 0.291476 \times 17.0245 = 14.7468.
$$

13. First, we find ${}_{201} \ddot{a}_{25}$ as follows:

$$
{}_{201} \ddot{a}_{25} = {}_{20} E_{25} \ddot{a}_{45} = 0.37373 \times 17.8162 = 6.6584
$$

Then, we adjust ${}_{201} \ddot{a}_{25}$ to obtain ${}_{201} \ddot{a}_{25}^{(2)}$:

$$
\begin{array}{l}
{}_{201} \ddot{a}_{25}^{(2)} = \alpha(2) {}_{201} \ddot{a}_{25} - \beta(2) {}_{20} E_{25} \\
= 1.00015 \times 6.6584 - 0.25617 \times 0.37373 = 6.5637
\end{array}
$$

Alternatively, we adjust $\ddot{a}_{45}$ to $\dot{a}_{45}^{(2)}$:

$$
\begin{array}{l}
{}_{201} \ddot{a}_{25}^{(2)} = {}_{20} E_{25} \ddot{a}_{45}^{(2)} \\
= 0.37373 \left( \alpha(2) \ddot{a}_{45} - \beta(2) \right) \\
= 0.37373 (1.00015 \times 17.8162 - 0.25617) = 6.5637
\end{array}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 209 -->

196 Chapter 4 Life Annuities

14. From the Standard Ultimate Life Table, we obtained $\bar{a}_{25:\overline{201}} = 13.0506$.

Under UDD, we have

$$
\begin{array}{l}
\bar{a}_{25:\overline{201}}^{(4)} = \alpha(4)\bar{a}_{25:\overline{201}} - \beta(4)(1 - _{20}E_{25}) \\
= 1.00019 \times 13.0506 - 0.38272(1 - 0.37373) = 12.8134.
\end{array}
$$

Finally,

$$
a_{25:\overline{201}}^{(4)} = \bar{a}_{25:\overline{201}}^{(4)} - \frac{1}{4} + \frac{_{20}E_{25}}{4} = 12.8134 - \frac{1}{4} + \frac{0.37373}{4} = 12.6568.
$$

15. Using Woolhouse’s formula with three terms, we have

$$
\begin{array}{l}
\bar{a}_{25}^{(2)} \approx \bar{a}_{25} - \frac{2 - 1}{2 \times 2} - \frac{2^2 - 1}{12 \times 2^2} (\mu_{25} + \delta) = \bar{a}_{25} - \frac{1}{4} - \frac{3}{48} (\mu_{25} + \delta) = \bar{a}_{25} - \frac{1}{4} - \frac{3 \times 0.07}{48}, \\
\bar{a}_{45}^{(2)} \approx \bar{a}_{45} - \frac{1}{4} - \frac{3}{48} (\mu_{45} + \delta) = \bar{a}_{45} - \frac{1}{4} - \frac{3 \times 0.08}{48}.
\end{array}
$$

Hence,

$$
\begin{array}{l}
\bar{a}_{25:\overline{201}}^{(2)} = \bar{a}_{25}^{(2)} - _{20}E_{25}\bar{a}_{45}^{(2)} \\
\approx \bar{a}_{25} - \frac{1}{4} - \frac{3 \times 0.07}{48} - _{20}E_{25}\left(\bar{a}_{45} - \frac{1}{4} - \frac{3 \times 0.08}{48}\right) \\
= (\bar{a}_{25} - _{20}E_{25}\bar{a}_{45}) + _{20}E_{25}\left(\frac{1}{4} + \frac{3 \times 0.08}{48}\right) - \frac{1}{4} - \frac{3 \times 0.07}{48} \\
= \bar{a}_{25:\overline{201}} + 0.8 \times e^{-0.05 \times 20} \times \left(\frac{1}{4} + \frac{3 \times 0.08}{48}\right) - \frac{1}{4} - \frac{3 \times 0.07}{48} \\
= 16.8207.
\end{array}
$$

16. Because $\mu_{25}$ is not given, we need to estimate it as follows:

$$
\mu_{25} \approx -\frac{\ln p_{24} + \ln p_{25}}{2} = -\ln 0.9 = 0.105361
$$

Using Woolhouse’s formula with three terms, we have

$$
\begin{array}{l}
\bar{a}_{25}^{(4)} \approx \bar{a}_{25} - \frac{4 - 1}{2 \times 4} - \frac{4^2 - 1}{12 \times 4^2} (\delta + \mu_{25}) \\
= 26 - \frac{3}{8} - \frac{15}{192}(0.02 + 0.105361) = 25.6152.
\end{array}
$$

17. (a) The notation stands for the APV of a *continuously* increasing 2-year temporary life annuity on $(x)$ with continuous payments. We have

$$
\begin{array}{l}
(\bar{I}\bar{a})_{x:\overline{21}} = \int_{0}^{2} tv^{t}t p_{x} \, dt = \int_{0}^{2} te^{-0.03t} e^{-0.02t} \, dt \\
= \int_{0}^{2} te^{-0.05t} \, dt = (\bar{I}\bar{a})_{\overline{21}\delta=0.05} \\
= \frac{\bar{a}_{\overline{21}\delta=0.05} - 2e^{-0.05 \times 2}}{0.05} \\
= \frac{1.903252 - 2e^{-0.1}}{0.05} = 1.8715.
\end{array}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 210 -->

4.10 Solutions to Exercise 4
197

(b) The notation stands for the APV of an annually increasing 2-year temporary life annuity on $(x)$ with continuous payments. We have

$$
\begin{aligned}
(I \bar{a})_{x: \overline{2}]} &amp;= \int_{0}^{1} v^{t}_{t} p_{x} \, dt + 2 \int_{1}^{2} v^{t}_{t} p_{x} \, dt \\
&amp;= \int_{0}^{1} e^{-0.03t} e^{-0.02t} \, dt + 2 \int_{1}^{2} e^{-0.03t} e^{-0.02t} \, dt \\
&amp;= \left. \frac{1}{-0.05} e^{-0.05t} \right|_{0}^{1} + \left. \frac{2}{-0.05} e^{-0.05t} \right|_{1}^{2} \\
&amp;= 0.9754 + 1.8557 = 2.8311.
\end{aligned}
$$

(c) The notation stands for the APV of an annually increasing 2-year temporary life annuity due on $(x)$. We have

$$
(I \bar{a})_{x: \overline{2}]} = 1 + 2 v p_{x} = 1 + 2 e^{-0.03} e^{-0.02} = 2.9025.
$$

(d) The notation stands for the APV of an annually increasing 2-year temporary life annuity immediate on $(x)$. We have

$$
(I a)_{x: \overline{2}]} = v p_{x} + 2 v^{2} _2 p_{x} = e^{-0.03} e^{-0.02} + 2 e^{-0.06} e^{-0.04} = 2.7609.
$$

18. For $0 \leq t < 5$, $t p_{x} = e^{-0.01t}$. For $t \geq 5$, $t p_{x} = e^{-0.05} e^{-0.02(t-5)} = e^{-0.02t+0.05}$. This gives

$$
\begin{aligned}
\bar{a}_{x} &amp;= \int_{0}^{\infty} v^{t}_{t} p_{x} \, dt = \int_{0}^{5} v^{t}_{t} p_{x} \, dt + \int_{5}^{\infty} v^{t}_{t} p_{x} \, dt \\
&amp;= \int_{0}^{5} e^{-0.06t} e^{-0.01t} \, dt + \int_{5}^{\infty} e^{-0.06t} e^{-0.02t+0.05} \, dt \\
&amp;= \int_{0}^{5} e^{-0.07t} \, dt + \int_{5}^{\infty} e^{-0.08t+0.05} \, dt \\
&amp;= \left. \frac{e^{-0.07t}}{-0.07} \right|_{0}^{5} + \left. \frac{e^{-0.08t+0.05}}{-0.08} \right|_{5}^{\infty} = 4.2187 + 8.8086 = 13.0273.
\end{aligned}
$$

Hence, the answer is (B).

19. This question involves a mixture of distributions.

For smokers, $\bar{A}_{x}^{s} = \frac{0.06}{0.06 + 0.08} = \frac{3}{7}$ and $^2\bar{A}_x^s = \frac{0.06}{0.06 + 0.16} = \frac{3}{11}$.

For non-smokers, $\bar{A}_{x}^{n} = \frac{0.03}{0.03 + 0.08} = \frac{3}{11}$ and $^2\bar{A}_x^n = \frac{0.03}{0.03 + 0.16} = \frac{3}{19}$.

The group is a $30\% - 70\%$ mixture of smokers and non-smokers. For a randomly selected person from that mixture, the first and second moments are

$$
\bar{A}_{x} = 0.3 \times \frac{3}{7} + 0.7 \times \frac{3}{11} = 0.3195 \text{ and } ^2\bar{A}_{x} = 0.3 \times \frac{3}{11} + 0.7 \times \frac{3}{19} = 0.1923,
$$

respectively.

This gives $\mathrm{Var}(\bar{a}_{\overline{T_s}}) = \frac{^2\bar{A}_x - \bar{A}_x^2}{\delta^2} = \frac{0.1923 - 0.3195^2}{0.08^2} = 14.10$.

Hence, the answer is (D).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 211 -->

198 Chapter 4 Life Annuities

Note:

- This solution uses the result that the moments of a mixture distribution is the weighted average of the moments of the component distributions.
- The variance of a mixture distribution, however, is not the weighted average of the variances of the component distributions. If you would like to answer this question by considering $\operatorname{Var}(\bar{a}_{\overline{T_{*}}})$ for each group, you should use the conditional variance formula $\operatorname{Var}(A) = \operatorname{E}[\operatorname{Var}(A \mid B)] + \operatorname{Var}[\operatorname{E}(A \mid B)]$. See Section 1.5 of Appendix 1 if you are not familiar with this formula. The calculations involved in this approach are more tedious.

20. First of all, $\bar{a}_x = \frac{1}{\mu + \delta} = \frac{1}{0.06 + 0.04} = 10$. Then

$$
\begin{aligned}
\operatorname{Pr}(\bar{a}_{\overline{T_{*}}}) &amp;= \operatorname{Pr}\left(\frac{1 - v^{T_x}}{\delta} > 10\right) \\
&amp;= \operatorname{Pr}\left(\frac{1 - e^{-0.04T_x}}{0.04} > 10\right) \\
&amp;= \operatorname{Pr}(e^{-0.04T_x} < 0.6) \\
&amp;= \operatorname{Pr}(T_x > \frac{\ln(0.6)}{-0.04}) \\
&amp;= e^{-0.06\left(\frac{\ln(0.6)}{-0.04}\right)} \\
\text{Constant force of mortality implies } T_x &amp;= e^{-0.06\left(\frac{\ln(0.6)}{-0.04}\right)} \\
\text{follows an exponential distribution:} &amp;= 0.6^{\frac{3}{2}} = 0.4648. \\
&amp;= e^{-{\mu t}}.
\end{aligned}
$$

Hence, the answer is (C).

21. This deferred annuity due pays 1 at the beginning of each year of life from age 65 to 104 (because $\omega = 105$).

Because mortality follows De Moivre's law with $\omega = 105$, the future lifetime of (45) is uniformly distributed over the interval [0,60).

At a zero rate of interest, we have

$$
{}_{201}\bar{a}_{45} = \sum_{k=20}^{105-45-1} {}_{k}p_{45} = \sum_{k=20}^{59} \frac{60 - k}{60} = \frac{40 + 39 + \ldots + 1}{60} = \frac{1}{60} \frac{40 \times 41}{2} = 13.667.
$$

[Note: $1 + 2 + \ldots + n = n(n + 1)/2$.]

For payments to exceed 13.667, the person must obtain at least 14 payments. This means that the person must live at least $20 + 13 = 33$ more years. The probability of that is

$$
{}_{33}p_{45} = \frac{60 - 33}{60} = 0.45.
$$

Hence, the answer is (B).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 212 -->

4.10 Solutions to Exercise 4
199

22. First, we use a recursion to find the original value of $\bar{a}_x$:

$$
\bar{a}_x = 1 + v p_x \bar{a}_{x+1} = 1 + \frac{1}{1.05} \times 0.99 \times 6.951 = 7.554
$$

To see the effect of changing $p_{x+1}$, we will need to look at $\bar{a}_{x+1}$ and $\bar{a}_{x+2}$:

$$
\bar{a}_{x+1} = 1 + v p_{x+1} \bar{a}_{x+2}
$$

$$
6.951 = 1 + \frac{1}{1.05} \times 0.95 \times \bar{a}_{x+2}
$$

$$
\bar{a}_{x+2} = 6.577
$$

With $p_{x+1} = 0.95 + 0.03 = 0.98$, the new value of $\bar{a}_{x+1}$ is given by

$$
\bar{a}_{x+1} = 1 + 0.98 \times \frac{1}{1.05} \times 6.577 = 7.139.
$$

[Note: The change in $p_{x+1}$ does not affect $\bar{a}_{x+2}$.]

The new value of $\bar{a}_x$ is given by $\bar{a}_x = 1 + 0.99 \times \frac{1}{1.05} \times 7.139 = 7.731$.

The change is $7.731 - 7.554 = 0.177$. Hence, the answer is (C).

23. Let $B$ be the death benefit. The present value random variable for this policy is

$$
Y = 12000 \left(\frac{1 - v^{K_x + 1}}{d}\right) + B v^{K_x + 1} = \left(B - \frac{12000}{d}\right) v^{K_x + 1} + \frac{12000}{d}.
$$

The variance of the policy is

$$
\operatorname{Var}(Y) = \left(B - \frac{12000}{d}\right)^2 \operatorname{Var}(v^{K_x + 1}).
$$

The minimum variance is attained when

$$
\left(B - \frac{12000}{d}\right)^2 = 0 \Rightarrow B = \frac{12000}{d} = \frac{12000}{0.08} = 150000.
$$

Hence, the answer is (D).

24. First, let us calculate the probabilities involved. Note that Statement (i) implies that the force of mortality is constant for all ages beyond $x$. Hence, $p_x = p_{x+1} = \ldots = 0.9$ and $q_x = q_{x+1} = \ldots = 0.1$.

$$
\Pr(K = 0) = q_x = 1 - 0.9 = 0.1, \quad \Pr(K = 1) = p_x q_{x+1} = 0.9 \times 0.1 = 0.09
$$

$$
\Pr(K \geq 2) = 1 - 0.1 - 0.09 = 0.81. \text{ Then,}
$$

$$
\operatorname{E}(Y) = 1 \times 0.1 + 1.87 \times 0.09 + 2.72 \times 0.81 = 2.4715,
$$

and

$$
\operatorname{E}(Y^2) = 1^2 \times 0.1 + 1.87^2 \times 0.09 + 2.72^2 \times 0.81 = 6.4074.
$$

Finally, $\operatorname{Var}(Y) = 6.4074 - 2.4715^2 = 0.299$. Hence, the answer is (B).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 213 -->

200
Chapter 4 Life Annuities

25. Let $Y$ be the present value random variable for the annuity. First, you need to derive the distribution of $Y$.

If $(x)$ dies in the first year, he/she receives only the first payment and the present value of that is 15. The probability of this is $q_x = 0.05$.

If $(x)$ dies in the second year, he/she receives two payments and the present value of these is $15 + 20/1.06 = 33.868$. The probability of this is $0.95 \times 0.1 = 0.095$.

If $(x)$ survives two years, he/she gets all three payments and the present value of these is $15 + 20/1.06 + 25/1.06^2 = 56.118$. The probability of this is $0.95 \times 0.90 = 0.855$.

The distribution of $Y$ is summarized in the following table:

|  y | Pr(Y = y)  |
| --- | --- |
|  15 | 0.05  |
|  33.868 | 0.095  |
|  56.118 | 0.855  |

Thus,

$$
\begin{array}{l}
\mathrm{E}(Y) = 15 \times 0.05 + 33.868 \times 0.095 + 56.118 \times 0.855 = 51.948, \\
\mathrm{E}(Y^2) = 15^2 \times 0.05 + 33.868^2 \times 0.095 + 56.118^2 \times 0.855 = 2812.81, \\
\mathrm{Var}(Y) = 2812.81 - 51.948^2 = 114.2.
\end{array}
$$

Hence, the answer is (C).

26. This can be viewed as an annuity paying 1 at the beginning of each of five years plus an annuity paying 2,4,6 and 8 at the end of years 1,2,3 and 4, respectively. Hence, the APV of this special annuity can be expressed as

$$
\ddot{a}_{20: \overline{5}1} + 2(Ia)_{20: \overline{4}1} = 1 + a_{20: \overline{4}1} + 2(Ia)_{20: \overline{4}1} = 1 + 3.04 + 2 \times 7.17 = 18.38.
$$

Hence, the answer is (B).

27. Let us build the special annuity step by step.

The annuity with present value $20\ddot{a}_{30: \overline{30}1}$ pays 20 at the beginning of each year for 30 years.

The annuity with present value $20\ddot{a}_{30: \overline{30}1} - 10\ddot{a}_{30: \overline{10}1}$ pays 10 each year for the first 10 years and 20 each year for the next 20 years.

The annuity with present value $20\ddot{a}_{30: \overline{30}1} - 10\ddot{a}_{30: \overline{10}1} + 10_{20}E_{30}\ddot{a}_{50: \overline{10}1}$ pays 10 each year for the first 10 years, 20 each year for the next 10 years, and 30 each year for the last 10 years.

The APV of this special annuity is therefore $20v - 10u + 10mw$. Hence, the answer is (D).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 214 -->

4.10 Solutions to Exercise 4
201

28. First, let us find $\bar{a}_x$ and $g$. Since the force of mortality is constant, we have

$$
\bar{a}_x = \frac{1}{\mu + \delta} = \frac{1}{0.03 + 0.05} = 12.5,
$$

$$
\bar{A}_x = \frac{\mu}{\mu + \delta} = \frac{0.03}{0.03 + 0.05} = 0.375,^2 \bar{A}_x = \frac{\mu}{\mu + 2\delta} = \frac{0.03}{0.03 + 2 \times 0.05} = 0.23077,
$$

$$
\operatorname{Var}(\bar{a}_{\overline{T_x}}) = \frac{^2 \bar{A}_x - \bar{A}_x^2}{\delta^2} = \frac{0.23077 - 0.375^2}{0.05^2} = 36.06,
$$

and $g = \sqrt{36.06} = 6.005$.

Then,

$$
\Pr(\bar{a}_{\overline{T_x}} > \bar{a}_x - g) = \Pr(\bar{a}_{\overline{T_x}} > 6.495) \\
= \Pr\left(\frac{1 - e^{-0.05T_x}}{0.05} > 6.495\right) \\
= \Pr(e^{-0.05T_x} < 0.67525) \\
= \Pr\left(T_x > \frac{\ln(0.67525)}{-0.05}\right) \longleftarrow \text{We divided both sides} \\
\text{by a negative number,} \\
\text{so the inequality sign} \\
\text{must be flipped.}
$$

$$
\Pr(T_x > t) = e^{-\mu t}.
$$

$$
\Rightarrow e^{-0.03 \times 7.85345} = 0.79.
$$

Hence, the answer is (E).

29. This question involves a mixture of individuals, each of which has a different force of mortality.

For an individual with a constant force of mortality $\mu$, the density function of his/her future lifetime random variable is $f_x(t \mid \mu) = \mu e^{-\mu t}$. For this individual, the APV of the annuity is given by

$$
\operatorname{E}(\bar{a}_{\overline{T_x}} \mid \mu) = \frac{1}{\mu + \delta} = \frac{1}{\mu + 0.01}.
$$

In this question, $\mu$ itself is a random variable, following a uniform distribution on $[0.01, 0.02]$. The APV of the annuity for an individual randomly chosen from the group can be calculated by using the double expectation formula (see Section 1.5 of Appendix 1 if you are not familiar with this formula):

$$
\begin{aligned}
\operatorname{E}(\bar{a}_{\overline{T_x}}) &amp;= \operatorname{E}\left[\operatorname{E}(\bar{a}_{\overline{T_x}} \mid \mu)\right] = \operatorname{E}\left[\frac{1}{\mu + 0.01}\right] \\
&amp;= \int_{0.01}^{0.02} \frac{1}{\mu + 0.01} \times \frac{1}{0.02 - 0.01} \, \mathrm{d}\mu \\
&amp;= 100[\ln(\mu + 0.01)]_{0.01}^{0.02} \\
&amp;= 100[\ln(0.03 - \ln(0.02)] = 40.5465
\end{aligned}
$$

Hence, the answer is (B).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 215 -->

202 Chapter 4 Life Annuities

30. There are only three possibilities:

- The individual dies during the time interval [0,30). A payment of 10 will be made at time 0, and the present value in this case is 10.
- The individual dies during the time interval [30,60). A payment of 10 will be made at time 0, and a payment of 20 will be made at time 30. The present value in this case is $10 + 20v^{30} = 16.166$.
- The individual survives to time 60. A payment of 10 will be made at time 0, a payment of 20 will be made at time 30, and a payment of 30 will be made at time 60. The present value in this case is $10 + 20v^{30} + 30v^{60} = 19.018$.

Because mortality follows De Moivre’s law with $\omega = 110$, the remaining lifetime of the individual, who is age 40, is uniformly distributed over [0,70].

The distribution of $Y$ is summarized in the following table:

|  Time of death | Probability | Present value of payments  |
| --- | --- | --- |
|  0 ≤ t < 30 | 3/7 | 10  |
|  30 ≤ t < 60 | 3/7 | 16.166  |
|  60 ≤ t < 70 | 1/7 | 19.018  |

From the distribution of $Y$, we obtain

$$
\begin{array}{l}
\mathrm{E}(Y) = 10 \times \frac{3}{7} + 16.166 \times \frac{3}{7} + 19.018 \times \frac{1}{7} = 13.931, \\
\mathrm{E}(Y^2) = 10^2 \times \frac{3}{7} + 16.166^2 \times \frac{3}{7} + 19.018^2 \times \frac{1}{7} = 206.53, \\
\mathrm{Var}(Y) = \mathrm{E}(Y^2) - [\mathrm{E}(Y)]^2 = 206.53 - 13.931^2 = 12.457.
\end{array}
$$

Hence, the answer is (E).

31. The cash flows associated with this one-year deferred two-year annuity immediate is as follows:

![img-27.jpeg](_assets/Chapter 4 Life Annuities/p215-i0-img-27.jpeg)

The APV is $\frac{1}{11} a_{70:2} = v^2_2 p_{70} + v^3_3 p_{70}$.

The formula for $t p_x$ under Makeham’s law can be found in the formula list of the Exam table. Putting $x = 70$ and $t = 2$, we get

$$
_2 p_{70} = \exp \left(-0.0004 - \frac{3 \times 10^{-6} \times 1.1^{70}}{\ln 1.1} (1.1^2 - 1)\right) = e^{-0.00562}.
$$

Putting $x = 70$ and $t = 3$, we get

$$
_3 p_{70} = \exp \left(-0.0006 - \frac{3 \times 10^{-6} \times 1.1^{70}}{\ln 1.1} (1.1^3 - 1)\right) = e^{-0.008828}.
$$

This gives $\frac{e^{-0.00562}}{1.05^2} + \frac{e^{-0.008828}}{1.05^3} = 1.75819$. Hence, the answer is (B).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 216 -->

4.10 Solutions to Exercise 4
203

32. From statement (i), $d = \frac{i}{1 + i} = \frac{1/24}{1 + 1/24} = 0.04$ and $\delta = \ln(1 + i) = 0.040822$.

As a result, $A_{x} = 1 - d\bar{a}_{x} = 1 - 0.04 \times 10 = 0.6$.

Under a double force of interest, $^2\delta = 0.081644$, and $^2d = 1 - ^2v = 1 - e^{-0.081644} = 0.0784$.

As a result, $^2A_x = 1 - ^2d^2\bar{a}_x = 1 - 0.0784 \times 6 = 0.5296$.

Finally, $\operatorname{Var}(Y) = \frac{^2A_x - A_x^2}{d^2} = \frac{0.5296 - 0.36}{0.04^2} = 106$.

33. Method 1: Firstly, from $\operatorname{Var}(\bar{a}_{\overline{T_x}}) = \frac{2}{\delta} (\bar{a}_x - {}^2\bar{a}_x) - (\bar{a}_x)^2$, we get

$$
50 = \frac{2}{\delta} (10 - 7.375) - 10^2
$$

and hence $\delta = 0.035$. Then $\bar{A}_x = 1 - \delta \bar{a}_x = 1 - 0.035 \times 10 = 0.65$.

Method 2: We use $\operatorname{Var}(\bar{a}_{\overline{T_x}}) = \frac{^2\bar{A}_x - \bar{A}_x^2}{\delta^2}$. Using $Y$-$Z$ relation,

$$
\operatorname{Var}(\bar{a}_{\overline{T_x}}) = \frac{(1 - 2\delta^2\bar{a}_x) - (1 - \delta\bar{a}_x)^2}{\delta^2}
$$

$$
50\delta^2 = 1 - 2\delta \times 7.375 - (1 - 10\delta)^2
$$

$$
50\delta^2 = 1 - 14.75\delta - 1 + 20\delta - 100\delta^2
$$

$$
150\delta = 5.25
$$

and hence $\delta = 0.035$. Then $\bar{A}_x = 1 - \delta \bar{a}_x = 1 - 0.035 \times 10 = 0.65$.

34. Recall that $\bar{a}_{50}^{(4)} = \frac{1}{d^{(4)}}$. As a result, $d^{(4)} = 0.057847$, and this is equivalent to

$$
v = (1 - 0.057847/4)^4 = 0.943395859,
$$

or $i = 0.06$. Now, $i^{(4)} = 4(1.06^{1/4} - 1) = 0.058695$.

So, $A_{x}^{(4)} = \frac{0.06}{0.058695} \times 0.1025 = 0.104778$, and finally

$$
\bar{a}_{x}^{(4)} = \frac{1 - A_{x}^{(4)}}{d^{(4)}} = \frac{1 - 0.104778}{0.057847} = 15.47568,
$$

which is (A).

35. (a) If $I_S = 0$, then $T_x \leq n$ and $Y = 0$. This means

$$
\operatorname{E}(Y \mid I_S = 0) = 0 \text{ and } \operatorname{Var}(Y \mid I_S = 0) = 0.
$$

(b) If $I_S = 1$, then $T_x > n$ and $T_x - n$ would have the same distribution as $T_{x+n}$. This means

$$
Y \mid \{I_S = 1\} = v^n \bar{a}_{\overline{T_{x+n}}}.
$$

$$
\operatorname{E}(Y \mid I_S = 1) = v^n \operatorname{E}(\bar{a}_{\overline{T_{x+n}}}) = v^n \bar{a}_{x+n},
$$

$$
\operatorname{Var}(Y \mid I_S = 1) = v^{2n} \operatorname{Var}(\bar{a}_{\overline{T_{x+n}}}) = v^{2n} \left[ \frac{2}{\delta} (\bar{a}_{x+n} - {}^2\bar{a}_{x+n}) - (\bar{a}_{x+n})^2 \right].
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 217 -->

204 Chapter 4 Life Annuities

(c) Gathering (a) and (b), we have

$$
\operatorname {E} \left(Y \mid I _ {S}\right) = v ^ {n} \bar {a} _ {x + n} I _ {S}, \quad \operatorname {V a r} \left(Y \mid I _ {S}\right) = v ^ {2 n} \left[ \frac {2}{\delta} \left(\bar {a} _ {x + n} - ^ {2} \bar {a} _ {x + n}\right) - \left(\bar {a} _ {x + n}\right) ^ {2} \right] I _ {S}.
$$

This means

$$
\begin{array}{l} \operatorname {E} (Y) = \operatorname {E} \left[ \operatorname {V a r} (Y \mid I _ {S}) \right] + \operatorname {V a r} \left[ \operatorname {E} (Y \mid I _ {S}) \right] \\ = v ^ {2 n} \left[ \frac {2}{\delta} \left(\bar {a} _ {x + n} - ^ {2} \bar {a} _ {x + n}\right) - (\bar {a} _ {x + n}) ^ {2} \right] \operatorname {E} \left(I _ {S}\right) + \left(v ^ {n} \bar {a} _ {x + n}\right) ^ {2} \operatorname {V a r} \left(I _ {S}\right) \\ = v ^ {2 n} \left[ \frac {2}{\delta} \left(\bar {a} _ {x + n} - ^ {2} \bar {a} _ {x + n}\right) - (\bar {a} _ {x + n}) ^ {2} \right] _ {n} p _ {x} + \left(v ^ {n} \bar {a} _ {x + n}\right) ^ {2} _ {n} p _ {x n} q _ {x} \\ \end{array}
$$

where the last step follows from  $I_S \sim \operatorname{Bin}(1, np_x)$ .

(d) We continue to simplify the expression:

$$
\begin{array}{l} v ^ {2 n} \left[ \frac {2}{\delta} \left(\bar {a} _ {x + n} - ^ {2} \bar {a} _ {x + n}\right) - (\bar {a} _ {x + n}) ^ {2} \right] _ {n} p _ {x} + \left(v ^ {n} \bar {a} _ {x + n}\right) ^ {2} _ {n} p _ {x n} q _ {x} \\ = \frac {2}{\delta} \left(v ^ {n} \times v ^ {n} _ {n} p _ {x} \bar {a} _ {x + n} - v ^ {2 n} _ {n} p _ {x} ^ {2} \bar {a} _ {x + n}\right) + \left(v ^ {n} \bar {a} _ {x + n}\right) ^ {2} _ {n} p _ {x} (- 1 + _ {n} q _ {x}) \\ = \frac {2}{\delta} \left(v _ {n |} ^ {n} \bar {a} _ {x} - \frac {2}{n |} \bar {a} _ {x}\right) - \left(v _ {n} ^ {n} p _ {x} \bar {a} _ {x + n}\right) ^ {2} \\ = \frac {2}{\delta} \left(v _ {n |} ^ {n} \bar {a} _ {x} - \frac {2}{n |} \bar {a} _ {x}\right) - \left( \begin{array}{c} n \\ n \end{array} \right) ^ {2} \\ \end{array}
$$

36. Let  $K = K_{40}$ .  $Z_{1} = v^{K + 1}, Z_{2} = \left\{ \begin{array}{cc} v^{K + 1} &amp; K \leq 9 \\ v^{10} &amp; K > 9 \end{array} \right.$ ,  $Y = \left\{ \begin{array}{cc} 0 &amp; K \leq 9 \\ \bar{a}_{\overline{K + 1}} - \bar{a}_{\overline{10}} &amp; K > 9 \end{array} \right.$ .

Using  $\bar{a}_{\overline{10}} = \frac{1 - v^n}{d}$

$$
\begin{array}{l} Y = \left\{ \begin{array}{c c} \frac {v ^ {K + 1} - v ^ {K + 1}}{d} &amp; K \leq 9 \\ \bar {a} _ {\overline {{K + 1}}} - \bar {a} _ {\overline {{1 0}}} = \frac {v ^ {1 0} - v ^ {K + 1}}{d} &amp; K > 9 \end{array} \right. \\ = \frac {Z _ {2} - Z _ {1}}{d} \\ \end{array}
$$

Since  $d = 0.05 / 1.05 = 1 / 21$ , the correct answer is (E).

37. Using the definitions of the random variables in the previous question,

$$
\begin{array}{l} Z _ {1} Z _ {2} = \left\{ \begin{array}{l l} v ^ {2 (K + 1)} &amp; K \leq 9 \\ v ^ {1 0} v ^ {K + 1} &amp; K > 9 \end{array} \right. \\ = \left\{ \begin{array}{l l} v ^ {2 (K + 1)} &amp; + v ^ {1 0} (0) \quad K \leq 9 \\ 0 &amp; + v ^ {1 0} v ^ {K + 1} \quad K > 9 \end{array} \right. \\ = Z _ {3} ^ {2} + v ^ {1 0} Z _ {4} \\ \end{array}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 218 -->

4.10 Solutions to Exercise 4
205

where $ Z_3 = \left\{ \begin{array}{cc} v^{K+1} &amp; K \leq 9 \\ 0 &amp; K > 9 \end{array} \right. $, and $ Z_4 = \left\{ \begin{array}{cc} 0 &amp; K \leq 9 \\ v^{K+1} &amp; K > 9 \end{array} \right. $. This means we have

$$
\operatorname{E}(Z_1 Z_2) = \operatorname{E}(Z_3^2) + v^{10} \operatorname{E}(Z_4).
$$

Obviously,

$$
\operatorname{E}(Z_4) = {}_{10} A_{40} = 0.178809, \operatorname{E}(Z_3) = A_{40:\overline{10}}^1 = 0.20799 - 0.178809 = 0.029181.
$$

Similarly,

$$
\begin{aligned}
\operatorname{E}(Z_3^2) &amp;= {}^2 A_{40:\overline{10}}^1 - {}_1^2 E_{40} A_{50} \\
&amp;= 0.06741 - v^{20} {}_{10} p_{40} \times 0.12446 \\
&amp;= 0.06741 - v^{10} {}_{10} E_{40} \times 0.12446 \\
&amp;= 0.06741 - \frac{0.590041}{1.05^{10}} \times 0.12446 \\
&amp;= 0.022326.
\end{aligned}
$$

Finally, $ \operatorname{E}(Z_1 Z_2) = \operatorname{E}(Z_3^2) + v^{10} \operatorname{E}(Z_4) = 0.022326 + \frac{0.178809}{1.05^{10}} = 0.1321 $.

38. $ \operatorname{E}(Z_2) = A_{40:\overline{10}} = A_{40} - {}_{10} A_{40} + {}_{10} E_{40} = 0.619222, \operatorname{E}(Z_1) = A_{40} = 0.20799, $

$ \operatorname{E}(Y) = 21(0.619222 - 0.20799) = 8.635872 $.

Squaring both sides $ Y = 21(Z_2 - Z_1) $ and taking expectation,

$$
\begin{aligned}
\operatorname{E}(Y^2) &amp;= 441 \left[ \operatorname{E}(Z_1^2) - 2 \operatorname{E}(Z_1 Z_2) + \operatorname{E}(Z_2^2) \right] \\
&amp;= 441 \left( {}^2 A_{40} - 2 \operatorname{E}(Z_1 Z_2) + {}^2 A_{40:\overline{10}} \right) \\
&amp;= 441 \left( 0.06741 - 2 \times 0.1321 + 0.022326 + \frac{0.590041}{1.05^{10}} \right) \\
&amp;= 82.8066.
\end{aligned}
$$

and hence the variance is $ 82.8066 - 8.635872^2 = 8.228 $, which is closest to (B).

39. The recursion relation for discrete life annuities says $ \bar{a}_x = 1 + v p_x \bar{a}_{x+1} $. Under a constant force of mortality, $ \bar{a}_x = \bar{a}_{x+1} $. This gives

$$
\bar{a}_x = \frac{1}{1 - v p_x} = \frac{1}{1 - e^{-0.01} / 1.04} = 20.82075.
$$

Then the deferred life annuity is worth $ _{5} \bar{a}_x = \bar{a}_x - \bar{a}_{x: \overline{5}} = 20.82075 - 4.542 = 16.2788 $.

We need to compute

$$
\Pr(S > 16.2788) = \Pr(S \geq 17) = \Pr(\text{at least 17 payments of 1}).
$$

Since the first payment is payable at time 5, and the $ j $th payment is payable at time $ 4 + j $, we need to have payments at time $ 5,6,\ldots,21 $.

$$
\Pr(S > 16.2788) = \Pr(T_x > 21) = e^{-0.01 \times 21} = 0.81.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 219 -->

206
Chapter 4 Life Annuities

40. $Y = \left\{ \begin{array}{ll} 4\tilde{a}_{\frac{(4)}{K_{40}^{(4)} + 1/4}}^{\frac{(4)}{K_{40}^{(4)} + 1/4}} &amp; T_{40} \leq 10 \\ 4\tilde{a}_{\frac{(4)}{10}}^{\frac{(4)}{10}} &amp; T_{40} > 10 \end{array} \right.$. The variance is $\operatorname{Var}(Y) = 16\frac{^2A_{40:\overline{10}}^{(4)} - (A_{40:\overline{10}}^{(4)})^2}{[d^{(4)}]^2}$. From the Interest Functions Table, $d^{(4)} = 0.04849$ and $\frac{i}{i^{(4)}} = 1.01856$. From the Standard Ultimate Life Table, we obtain

$$
A_{40:\overline{10}} = 0.61494,_{10} E_{40} = 0.60920,^2 A_{40} = 0.02347,^2 A_{50} = 0.05108.
$$

Then

$$
A_{40:\overline{10}}^{(4)} = \frac{i}{i^{(4)}} A_{40:\overline{10}}^{1} + {}_{10} E_{40} = 1.01856(0.61494 - 0.60920) + 0.60920 = 0.6150465.
$$

We also have $^2i = 1.05^2 - 1 = 10.25\%$, which gives $^2i^{(4)} = 4 \times (1.1025^{1/4} - 1) = 0.098780306$.

Moreover, ${}_{10}^{2}E_{40} = \frac{_{10} E_{40}}{1.05^{10}} = 0.373995954$. Then

$$
\begin{aligned}
^2A_{40:\overline{10}}^{(4)} &amp;= \frac{^2i}{^2i^{(4)}}^2 A_{40:\overline{10}}^{1} + {}_{10}^{2} E_{40} \\
&amp;= \frac{0.1025}{0.098780306}(0.02347 - 0.373995954 \times 0.05108) + 0.373995954 \\
&amp;= 0.37852666.
\end{aligned}
$$

Finally,

$$
\operatorname{Var}(Y) = 16 \frac{^2A_{40:\overline{10}}^{(4)} - \left(A_{40:\overline{10}}^{1}\right)^2}{[d^{(4)}]^2} = 16 \frac{0.37852666 - 0.6150465^2}{0.04849^2} = 1.66322.
$$

41. (a) Let $T = T_{40}$. We know that $T \sim \mathrm{U}(0,80)$.

$Y = (1 - e^{-0.05T}) / 0.05 = 20(1 - e^{-0.05T})$. Obviously $Y$ increases as $T$ decreases.

The lower quartile, median and upper quartile of $T$ are 20, 40 and 60.

The lower quartile of $Y$ is $20(1 - e^{-0.05 \times 20}) = 12.642$.

The median of $Y$ is $20(1 - e^{-0.05 \times 40}) = 17.293$.

The upper quartile of $Y$ is $20(1 - e^{-0.05 \times 60}) = 19.004$.

(b) The relation between $Y$ and $T$ is $Y = \left\{ \begin{array}{ll} 20(1 - e^{-0.05T}) &amp; T < 50 \\ 20(1 - e^{-2.5}) &amp; T \geq 50 \end{array} \right.$.

$Y$ would stay constant after $T$ reaches 50.

We know that $\operatorname{Pr}(50 < T < 80) = 30 / 80 = 0.375$. This affects the value of the upper quartile because $1 - 0.375 = 0.625 < 0.75$.

The lower quartile of $Y$ is 12.642.

The median of $Y$ is 17.293.

The upper quartile of $Y$ is $20(1 - e^{-0.05 \times 50}) = 18.36$.

(c) The relation between $Y$ and $T$ is

$$
Y = \left\{ \begin{array}{cl} 0 &amp; T < 25 \\ v^{25} \tilde{a}_{\overline{T - 25}} = 20 e^{-0.05 \times 25} (1 - e^{-0.05(T - 25)}) &amp; T \geq 25 \end{array} \right..
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 220 -->

4.10 Solutions to Exercise 4
207

We know that $\operatorname{Pr}(0 < T < 25) = 25/80 = 0.3125 > 25\%$. After $T$ reaches $25, Y$ would be strictly increasing with $T$.

The lower quartile of $Y$ is 0.

The median of $Y$ is $20e^{-0.05 \times 25}(1 - e^{-0.05 \times (40 - 25)}) = 3.0234$.

The upper quartile of $Y$ is $20e^{-0.05 \times 25}(1 - e^{-0.05 \times (60 - 25)}) = 4.7344$.

42. (a) Breaking up the summation from 0 to $\infty$ into two parts, we have

$$
\begin{array}{l}
\bar{a}_x = \sum_{k=0}^{n-1} v_k^k p_x + \sum_{k=n}^{\infty} v_k^k p_x \\
= \bar{a}_{x:\overline{n}} + \sum_{k=n}^{\infty} v^{(k-n)+n} {}_n p_x \times_{k-n} p_{x+n} \\
= \bar{a}_{x:\overline{n}} + v^n {}_n p_x \sum_{k=n}^{\infty} v^{k-n} {}_{k-n} p_{x+n} \\
= \bar{a}_{x:\overline{n}} + v^n {}_n p_x \sum_{j=0}^{\infty} v^j {}_j p_{x+n} = \bar{a}_{x:\overline{n}} + v^n {}_n p_x \bar{a}_{x+n}
\end{array}
$$

which is the same as the result asserted.

(b) Using (a) and the given relation, we have

$$
{}_n \bar{a}_x = \bar{a}_x - \bar{a}_{x:\overline{n}} = \left( \bar{a}_{x:\overline{n}} + v^n {}_n p_x \bar{a}_{x:\overline{n}} \right) - \bar{a}_{x:\overline{n}} = v^n {}_n p_x \bar{a}_{x+n}.
$$

43. (a) First, if $T_{40} = 0$, there will be no annuity payout and therefore $Y$ must be 0.

Second, the longer the individual survives, the more annuity payouts will be made. Hence, $Y$ must be an increasing function of $T_{40}$.

Finally, note that mortality follows De Moivre's law, with a limiting age of 120. Hence, the maximum future lifetime (i.e., the maximum value of $T_{40}$) is $120 - 40 = 80$, and the maximum value of $Y$ is

$$
\bar{a}_{\overline{80}} = \frac{1 - v^{80}}{\delta} = 19.6337.
$$

Overall, we have the following sketch:

![img-28.jpeg](_assets/Chapter 4 Life Annuities/p220-i0-img-28.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 221 -->

208 Chapter 4 Life Annuities

(b) Since, $\bar{A}_x = \int_0^{\omega - x} e^{-\delta t} t p_x \mu_{x + t} \, \mathrm{d}t = \int_0^{\omega - x} e^{-\delta t} \frac{1}{\omega - x} \, \mathrm{d}t = \frac{1 - e^{-\delta(\omega - x)}}{\delta(\omega - x)}$, we have

$$
\bar{A}_x = \frac{1 - e^{-0.05 \times 80}}{0.05 \times 80} = 0.24542109, \quad \bar{A}_x = \frac{1 - e^{-0.1 \times 80}}{0.1 \times 80} = 0.124958067.
$$

This gives $\operatorname{Var}(Y) = \frac{2\bar{A}_x - \bar{A}_x^2}{\delta^2} = 25.89062$.

(c) Let $\gamma$ be the $75^{\text{th}}$ percentile of $Y$. By definition, we have $\operatorname{Pr}(Y \leq \gamma) = 0.75$, from which we can solve for $\gamma$.

$$
\begin{array}{l}
\operatorname{Pr}(Y \leq \gamma) = 0.75 \\
\operatorname{Pr}\left(\frac{1 - v^{T_{40}}}{\delta} \leq \gamma\right) = 0.75 \\
\operatorname{Pr}\left(1 - \delta \gamma \leq v^{T_{40}}\right) = 0.75 \\
\operatorname{Pr}\left(T_{40} \leq \frac{\ln(1 - \delta \gamma)}{-\delta}\right) = 0.75 \\
\frac{\ln(1 - \delta \gamma)}{-\delta(\omega - 40)} = 0.75 \\
1 - 0.05\gamma = e^{-3} \\
\gamma = 19.00426 \\
\end{array}
$$

44. (a) If death occurs before age $x + n$, it provides continuous payments at a rate of $1 per annum up to age $x + n$. Otherwise, no payment will be provided.

(b) Using basic financial mathematics, we can immediately rewrite $v^t \bar{a}_{\overline{n - \bar{n}}}$ as $\bar{a}_{\overline{n}} - \bar{a}_{\overline{n}}$. Hence, we have

$$
\begin{array}{l}
\mathrm{E}(Y) = \int_0^n (\bar{a}_{\overline{n}} - \bar{a}_{\overline{n}}) t p_x \mu_{x + t} \, \mathrm{d}t + 0 \\
= \bar{a}_{\overline{n}} \int_0^n t p_x \mu_{x + t} \, \mathrm{d}t - \int_0^n \bar{a}_{\overline{n}} t p_x \mu_{x + t} \, \mathrm{d}t \\
= \bar{a}_{\overline{n}n} q_x - \int_0^n \bar{a}_{\overline{n}} t p_x \mu_{x + t} \, \mathrm{d}t \\
= \bar{a}_{\overline{n}} - \left(\int_0^n \bar{a}_{\overline{n}} t p_x \mu_{x + t} \, \mathrm{d}t + \bar{a}_{\overline{n}n} p_x\right) \\
= \bar{a}_{\overline{n}} - \bar{a}_{x:\overline{n}}.
\end{array}
$$

(c) $\bar{a}_{x:\overline{n}}$ is the actuarial present value of an $n$-year temporary life annuity that provides continuous payments at a rate of $1 per annum up to age $x + n$ or the moment of death, whichever is the earlier. Adding this $n$-year temporary life annuity to the benefit in part (a) would give us an $n$-year annuity certain, $\bar{a}_{\overline{n}}$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 222 -->

4.10 Solutions to Exercise 4
209

45. (a) By the definition of $\omega, l_{100} = 0$. We can then calculate $l_x$ recursively:
$$
l_{99} = l_{100} + d_{99} = 0 + 1 = 1, \quad l_{98} = l_{99} + d_{98} = 1 + 1 = 2, \quad l_{97} = l_{98} + d_{97} = 2 + 1 = 3, \dots
$$
Thus we have $l_0 = 100$. In fact, $l_x = 100 - x$. It follows that $k \mid q_0 = d_k / l_0 = 1 / 100 = 0.01$ for any $k = 0, 1, \ldots, 99$.

This result implies that a new born following this mortality law is equally likely to die in each year of age; i.e., $K_0$ is a discrete uniform [0,99] random variable.

(b) Following the reasoning in (a), $k \mid q_{50} = d_{50 + k} / l_{50} = 1 / 50 = 0.02$ for any $k = 0, 1, \ldots, 49$. As a result,
$$
A_{50: \overline{25}}^1 = \sum_{k=0}^{24} v^{k+1} k \mid q_{50} = \sum_{k=0}^{24} v^{k+1} (0.02) = 0.02 \sum_{j=1}^{25} v^j = 0.02 a_{\overline{25}} = 0.281879.
$$
Thus, $A_{50: \overline{25}} = 0.281879 + v^{25} 25p_{25} = 0.281879 + \frac{1}{1.05^{25}} \frac{l_{75}}{l_{50}} = 0.429530$.

(c) $\bar{a}_{50: \overline{25}} = \frac{1 - A_{50: \overline{25}}}{d} = \frac{1 - 0.429530}{0.05 / 1.05} = 11.97986$.

(d) $a_{50: \overline{25}} = \bar{a}_{50: \overline{25}} + v^{25} 25p_{50} - 1 = 11.97986 + 0.5 / 1.05^{25} - 1 = 11.12751$.

46. (a) $\bar{a}_x = \frac{1 - A_x}{d} = \frac{1 - A_x}{i / (1 + i)} = 18.375$

(b) $a_x = \bar{a}_x - 1 = 17.375$

(c) Using the equation $A_x = v q_x + v p_x A_{x+1}$, we have
$$
0.125 = \frac{1}{1.05} (1 - 0.95) + \frac{1}{1.05} (0.95) A_{x+1} \Rightarrow A_{x+1} = 0.085526.
$$

(d) $\bar{A}_x = \frac{i}{\delta} A_x = \frac{0.05}{\ln 1.05} \times 0.125 = 0.128100$

(e) $\bar{a}_x = \frac{1 - \bar{A}_x}{\delta} = 17.8704$

47. (a) $\bar{a}_{x:\overline{n}} = \sum_{k=0}^{n-1} v^k_k p_x = 1 + \sum_{k=1}^{n-1} v^k_k p_x$
$$
\begin{aligned}
&amp;= 1 + v p_x \sum_{k=1}^{n-1} v^{k-1} k - 1 p_{x+1} \\
&amp;= 1 + v p_x \sum_{j=1}^{n-2} v^j_j p_{x+1} = 1 + v p_x \bar{a}_{x+1: \overline{n-1}}
\end{aligned}
$$

(b) Under an $n$-year temporary life annuity, the annuitant is entitled to receive a certain payment of $1 at time 0 (age $x$). If the annuitant survives at time 1 (age $x + 1$), he or she is entitled to receive an $(n - 1)$-year temporary life annuity, which has an actuarial present value of $\bar{a}_{x + 1: \overline{n - 1}}$ at time 1, and hence an actuarial present value of $v p_x \bar{a}_{x + 1: \overline{n - 1}}$ at time 0. Summing up, we have $\bar{a}_{x:\overline{n}} = 1 + v p_x \bar{a}_{x + 1: \overline{n - 1}}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 223 -->

210 Chapter 4 Life Annuities

48. (a) $A_{x}^{(m)} = \sum_{k=0}^{\infty} v^{\frac{k+1}{m}} \frac{k}{m} \left| \frac{1}{m} q_{x} \right.$

(b) We can decompose the contingent cash flows as follows:

- The annuitant is entitled to receive a certain payment of $1/m$ at time 0 (age $x$) in any circumstances.
- If the annuitant survives to time $1/m$ (age $x + 1/m$), then he/she (at age $x + 1/m$) is entitled to receive a whole life annuity, which has an actuarial present value of $\bar{a}_{x + \frac{1}{m}}^{(m)}$ at that time, and hence an actuarial present value of $\frac{1}{m} E_x \times \bar{a}_{x + \frac{1}{m}}^{(m)}$ at time 0.

(c) $\bar{a}_{x}^{(m)} = \frac{1 - A_{x}^{(m)}}{d^{(m)}} = \frac{1}{d^{(m)}}\left(1 - \frac{i}{i^{(m)}} A_{x}\right)$

$$
\begin{array}{l}
= \frac{1}{d^{(m)}} \left[ 1 - \frac{i}{i^{(m)}} (1 - d \bar{a}_{x}) \right] \\
= \frac{id}{i^{(m)} d^{(m)}} \bar{a}_{x} - \frac{i - i^{(m)}}{i^{(m)} d^{(m)}} \\
= \alpha(m) \bar{a}_{x} - \beta(m)
\end{array}
$$

(d) (i) From the Interest Functions Table, $\alpha(2) = 1.00015$ and $\beta(2) = 0.25617$. Then, $\bar{a}_{60}^{(2)} = \alpha(2) \bar{a}_{60} - \beta(2) = 1.00015 \times 14.9041 - 0.25617 = 14.6502$.

(ii) $a_{60}^{(2)} = \bar{a}_{60}^{(2)} - \frac{1}{2} = 14.1502$

(iii) From the Interest Functions Table, we have $\alpha(\infty) = 1.00020$ and $\beta(\infty) = 0.50823$. Then

$$
\bar{a}_{60} = \alpha(\infty) \bar{a}_{60} - \beta(\infty) = 1.00020 \times 14.9041 - 0.50923 = 14.3979.
$$

(iv) We use $\bar{a}_{60}^{(2)} = 0.5 + {}_{0.5}E_{60} \times \bar{a}_{60.5}^{(2)}$. We have

$$
{}_{0.5}E_{60} = \frac{soP_{60}}{1.05^{0.5}} = \frac{1 - 0.5q_{60}}{1.05^{0.5}} = \frac{1 - 0.5 \times 0.003398}{1.05^{0.5}} = 0.9742420.
$$

Hence $\bar{a}_{60.5}^{(2)} = \frac{14.6502 - 0.5}{0.974242} = 14.5243$.

![img-29.jpeg](_assets/Chapter 4 Life Annuities/p223-i0-img-29.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 224 -->

#

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #actexstudybreak

Self-reflection is a means to observe and analyze oneself in order to grow as a person and actuary!

Normal is nothing more than a cycle on a washing machine.

![img-30.jpeg](_assets/Chapter 4 Life Annuities/p224-i0-img-30.jpeg)

#

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 225 -->

^{}[]
