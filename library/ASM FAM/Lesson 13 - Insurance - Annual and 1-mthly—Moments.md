<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 13 Insurance: Annual and 1/mthly—Moments -->



<!-- page 267 -->

# Lesson 13

## Insurance: Annual and 1/mthly—Moments

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 4.1–4.3, 4.4.2, 4.4.3, 4.4.5–4.4.8

### 13.1 Review of Financial Mathematics

Since we are going to deal with present values, let's review the notation and formulas from Financial Mathematics that we will need. Let $i$ be the interest rate. Then

- $d = i / (1 + i)$ is the rate of discount.
- $v = 1 / (1 + i) = 1 - d$ is the discounting rate. A formula relating $i, d$, and $v$ is $d = iv$.
- $\delta = \ln (1 + i)$ is the continuously compounded interest rate corresponding to $i$. We have $e^{\delta} = 1 + i$, $e^{-\delta} = v$, and $v^{t} = e^{-\delta t}$.
- $a_{\mathfrak{m}}$ is the present value of an $n$-year certain annuity-immediate,¹ one that pays 1 per year at the end of each year for $n$ years. The formula for it is

$$
a_{\mathfrak{m}} = \frac{1 - v^n}{i}
$$

- $\bar{a}_{\mathfrak{m}}$ is the present value of an $n$-year certain annuity-due, one that pays 1 per year at the beginning of each year for $n$ years. The formula for it is

$$
\bar{a}_{\mathfrak{m}} = \frac{1 - v^n}{d}
$$

- $\bar{a}_{\mathfrak{m}}$ is the present value of an $n$-year continuous certain annuity, one that pays at a rate of 1 per year continuously. The formula for it is

$$
\bar{a}_{\mathfrak{m}} = \frac{1 - v^n}{\delta}
$$

- $s_{\mathfrak{m}}$ is the cumulative value of an annuity, the value at the end of $n$ years. The symbol may be decorated with double-dot or bar to represent "due" or "continuous", but the value is taken at the end of $n$ years regardless. Thus it is $(1 + i)^n$ times the corresponding "$a$" value; $s_{\mathfrak{m}} = (1 + i)^n a_{\mathfrak{m}}$, for example.
- The superscript $(m)$ indicates payments on an $1/m$thly basis. For example, $\bar{a}_{\mathfrak{m}}^{(4)}$ is an annuity-due paying once every three months at a rate of 1 per year, so it pays 0.25 every three months, starting immediately.

¹In this course, "annuity" means life annuity when not specified otherwise. Life annuities will be discussed later in the course. The annuity you learned about in your Financial Mathematics course will be called a certain annuity or an annuity-certain to distinguish it from the annuities of this course.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 268 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

# 13.2 Moments of annual insurances

A life insurance pays a benefit to the insured policyholder upon death. The benefit may be payable whenever the insured dies, or may be payable only if the insured dies within a fixed number of years, or may be payable only if the insured dies after a fixed number of years. The benefit may vary depending on when death occurs.

We are interested in calculating the expected value of the present value of the benefit. This is the amount we would put aside today to fund the benefit. For a large group of independent policyholders, if we set aside the expected present value of the benefit for each policyholder, the law of large numbers tells us that we will have approximately enough money to pay all the benefits when they become due. We would also like to calculate the variance of the present value of the benefit. Then we can use the normal approximation to determine the size of the fund that has a specific probability of being adequate to pay all the benefits.

The expected present value of the benefit is such an important concept that there are a lot of names for it. It is sometimes called the actuarial present value of the insurance. Another name for the expected present value is the net single premium or single net premium, since this is the lump sum that a life insurance company would charge for providing such an insurance if no provision for expenses and profit was made. In the pre-2012 textbook for this exam, it is called the "single benefit premium", and you will find this terminology on old exams. In this manual, we will usually use the term "expected present value". On exams, any of these terms may be used, so we'll use "actuarial present value" on rare occasions to remind you that it has the same meaning as "expected present value".

Real life insurance pays the benefit soon after the death of the policyholder. However, in this lesson, we will discuss insurances that pay at the end of the year of death, rather than at the moment of death. This makes the random variable for the present value of the benefit discrete, and allows us to use life tables to calculate the expected value. We will sometimes call this insurance "discrete". In the exercises, some questions refer to "fully discrete" insurances. For the meantime, ignore the word "fully"; we will define it when we discuss premiums. In Lesson 18, we will discuss how to adjust the expected value of a discrete insurance to take into account payment at the moment of death.

The expected value of a discrete random variable is the sum of the probabilities of each possible outcome times the value of the random variable in each outcome. Here's a simple example of the calculation of the expected present value of an insurance:

An insurance contract on a person age 40 will pay $1000 at the end of a year to that person's estate if that person dies during the year.

Let the random variable $Z$ be the present value of the payment made to the estate. It is equal to $1000v$ if death occurs within a year, 0 otherwise. The expected present value of the insurance is $1000v$ times the probability of death within a year; in other words, $\mathbf{E}[Z] = 1000vq_{40}$.

This logic can be generalized. For an insurance on $(x)$, let $b_{k}$ be the benefit paid at the end of year $k$ for death during year $k$. Let $Z$ be the present value random variable for the insurance. Then

$$
\mathbf{E}[Z] = \sum_{k=0}^{\infty} b_{k+1} v^{k+1} {}_{kl} q_{x} = \sum_{k=0}^{\infty} b_{k+1} v^{k+1} {}_{kp_x} q_{x+k} \tag{13.1}
$$

$$
\mathbf{E}[Z^2] = \sum_{k=0}^{\infty} b_{k+1}^2 v^{2(k+1)} {}_{kl} q_{x} = \sum_{k=0}^{\infty} b_{k+1}^2 v^{2(k+1)} {}_{kp_x} q_{x+k} \tag{13.2}
$$

EXAMPLE 13A An insurance on [70] pays 1000 at the end of the year of death if [70] dies after 1 year but not after 3 years.

You are given:

i) Mortality is based on the following 2-year select-and-ultimate table:

|  x | q_{[x]} | q_{[x]+1} | q_{[x+2]} | x+2  |
| --- | --- | --- | --- | --- |
|  70 | 0.05 | 0.07 | 0.10 | 72  |
|  71 | 0.06 | 0.08 | 0.12 | 73  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 269 -->

13.3. STANDARD INSURANCES AND NOTATION

ii) $i = 0.04$
iii) $Z$ is the present value random variable for the insurance.

Calculate $\mathbf{E}[Z]$.

SOLUTION: The answer, by formula (13.1), is

$$
\mathbf{E}[Z] = 1000 \left( \frac{1 \sqrt[3]{g[70]}}{1.04^2} + \frac{2 \sqrt[3]{g[70]}}{1.04^3} \right)
$$

We have

$$
\begin{array}{l}
1 \sqrt[3]{g[70]} = p_{[70]} q_{[70]+1} = (0.95)(0.07) = 0.0665 \\
2 \sqrt[3]{g[70]} = p_{[70]} p_{[70]+1} q_{72} = (0.95)(0.93)(0.10) = 0.08835 \\
\end{array}
$$

So the answer is

$$
\mathbf{E}[Z] = 1000 \left( \frac{0.0665}{1.04^2} + \frac{0.08835}{1.04^3} \right) = 1000(0.061483 + 0.078543) = \boxed{140.03}.
$$

To calculate the variance of the present value of an insurance, we use the formula

$$
\operatorname{Var}(Z) = \mathbf{E}[Z^2] - \mathbf{E}[Z]^2
$$

EXAMPLE 13B Assume the same mortality and interest as the previous example. An insurance on [70] pays a benefit of 1000 at the end of the year if death occurs in the first year and 2000 at the end of the year if death occurs in the second year. Let $Z$ be the payment random variable for this insurance.

Calculate $\operatorname{Var}(Z)$.

SOLUTION: The first moment is

$$
\mathbf{E}[Z] = 1000 \left( \frac{0.05}{1.04} \right) + 2000 \left( \frac{0.0665}{1.04^2} \right) = 48.07692 + 122.96598 = 171.04290
$$

When calculating the second moment, the benefit as well as the interest factor must be squared.

$$
\begin{array}{l}
\mathbf{E}[Z^2] = 1000^2 \left( \frac{0.05}{1.04^2} \right) + 2000^2 \left( \frac{0.0665}{1.04^4} \right) = 46,227.81 + 227,377.91 = 273,605.72 \\
\operatorname{Var}(Z) = 273,605.72 - 171.04290^2 = \boxed{244,350.05} \quad \square \\
\end{array}
$$

# 13.3 Standard insurances and notation

We will discuss several standard types of insurance. For each one, if the benefit is 1, there is a standard symbol in International Actuarial Notation (IAN) for the expected present value. Here is a list of standard types of insurance coverage having standard notation to describe their expected present value:

Whole life insurance A whole life insurance of 1 on $(x)$ pays 1 whenever death occurs. The standard symbol for the expected present value of whole life insurance payable at the end of the year of death is $A_x$. The random variable $Z$ for a whole life insurance is $v^{K_x + 1}$.

Term life insurance A term life insurance of 1 on $(x)$ for $n$ years pays 1 if death occurs within $n$ years, 0 otherwise. The standard symbol for the expected present value of term life insurance payable at the end of the year of death is $A_{\text{erm}}^1$. The 1 over the $x$ indicates that the payment is made only if $(x)$ expires before the $n$-year certain period. The random variable $Z$ for a term life insurance is $v^{K_x + 1}$ if $K_x < n$, 0 otherwise.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 270 -->

13. INSURANCE: ANNUAL AND 1/mTHLY-MOMENTS

Deferred whole life insurance An  $n$ -year deferred life insurance on  $(x)$  pays 0 if death occurs within  $n$  years, 1 otherwise. The standard symbol for the expected present value of deferred insurance payable at the end of the year of death is  $n|A_x$ . The random variable  $Z$  for a deferred life insurance is  $v^{K_x + 1}$  if  $K_x \geq n$ , 0 otherwise. The sum of a term life insurance for  $n$  years and an  $n$ -year deferred life insurance is a whole life insurance.
Deferred term insurance It is possible to combine deferral and term. The expected present value of an insurance payable at the end of the year of death only if death occurs between times  $n$  and  $n + m$  would be denoted by  $n|A_{\pm :\mathfrak{m}}^1$ . The random variable  $Z$  is  $v^{K_x + 1}$  if  $n \leq K_x < n + m$ , 0 otherwise.
Pure endowment An  $n$ -year pure endowment of 1 on  $(x)$  pays 1 at the end of  $n$  years if  $(x)$  survives to that point, 0 otherwise. There are two standard symbols for its expected present value. The insurance style symbol is  $A_{x:\mathfrak{m}}$ . The 1 over the  $n$  indicates that the payment is made only if the  $n$ -year certain period expires before  $(x)$ . The other, annuity style, symbol is  $nE_x$ . Get used to both symbols! The random variable  $Z$  for the expected present value of a pure endowment is  $v^n$  if  $K_x \geq n$ , 0 otherwise. The expected present value of an  $n$ -year pure endowment of 1 on  $(x)$  is  $nP_x v^n$ .
Endowment insurance An  $n$ -year endowment insurance of 1 on  $(x)$  pays 1 at the earlier of the death of  $(x)$  or  $n$  years. It is the sum of a term insurance for  $n$  years and an  $n$ -year pure endowment. The standard symbol for the expected present value of it is  $A_{x:\mathfrak{m}}$ . The random variable  $Z$  for endowment insurance is  $v^{K_x + 1}$  if  $K_x < n$ ,  $v^n$  otherwise.

The above descriptions are summarized in Table 13.1.

Table 13.1: Actuarial notation for standard types of insurance

|  Name | Present value random variable |   | Symbol for expected present value  |
| --- | --- | --- | --- |
|  Whole life insurance | vKx+1 |   | Ax  |
|  Term life insurance | vKx+1 | Kx<n | A1±m  |
|   |  0 | Kx≥n  |   |
|  Deferred life insurance | 0 | Kx<n | n|Ax  |
|   |  vKx+1 | Kx≥n  |   |
|  Deferred term insurancea | 0 | Kx<n | n|A1±m  |
|   |  vKx+1 | n≤Kx<n+m  |   |
|   |  0 | Kx≥n+m  |   |
|  Pure endowment | 0 | Kx<n | Ax1m or nEx  |
|   |  vn | Kx≥n  |   |
|  Endowment insurance | vKx+1 | Kx<n | Ax:m  |
|   |  vn | Kx≥n  |   |

Another symbol that can be used is  $n \mid m A_x$ .

![img-0.jpeg](_assets/Lesson 13 - Insurance - Annual and 1-mthly—Moments/p270-i0-img-0.jpeg)

# Quiz 13-1 Which symbol would be used for the item we calculated in Example 13A?

Professor Geoffrey Crofts introduced the following notation: the present value random variable for an insurance by  $Z$  has the same decorations as the corresponding expected value. For example,  $Z_{\overline{30}:\overline{101}}$  is the present value random variable for a 10-year endowment insurance on (30). While this notation can be useful, it is not standard actuarial notation, and is not used by Actuarial Mathematics for Life Contingent Risks, so it will not appear on the exam.

A useful formula for calculating higher moments of standard insurances is that the  $k^{\mathrm{th}}$  moment of a standard insurance equals the first moment calculated at  $k$  times the force of interest. This works whenever the death benefit

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 271 -->

13.4. STANDARD ULTIMATE LIFE TABLE

in all years is either 0 or 1. This method is called *the rule of moments*. The concept of the first moment calculated at $k$ times the force of interest is so useful, we will introduce a symbol for it. Whenever the presuperscript of an actuarial symbol is $k$, that means that the item is calculated at $k$ times the force of interest.$^2$ For example, $^2A_x$ is the expected present value of a whole life insurance of 1 on $(x)$ calculated at twice the force of interest. Then if $Z$ is the present value random variable for an $n$-year endowment insurance of 1,

$$
\operatorname{Var}(Z) = {}^2A_{x:\overline{m}} - (A_{x:\overline{m}})^2 \tag{13.3}
$$

> ! A presuperscript of 2 *does not* represent the second moment; it merely represents doubling $\delta$, the force of interest. $^2A_x$ happens to be the second moment of the random variable for which $A_x$ is the first moment, but we will see later that a corresponding statement is not true for annuity symbols.

> ! Doubling the force of interest is not the same as doubling the rate of interest. It actually “squares” the rate of interest. For example, if $\delta$ is $\ln 1.06$ (corresponding to $i = 0.06$), then $2\delta$ is $2\ln 1.06 = \ln 1.06^2 = \ln 1.1236$, which corresponds to $i = 0.1236$. In general, if $\delta$, $i$, $d$, and $v$ correspond to each other, and we use a presuperscript of 2 on $i$, $d$, and $v$ to indicate doubling the force of interest, then

$$
\begin{aligned}
&amp; {}^2i = 2i + i^2 \\
&amp; {}^2d = 2d - d^2 \tag{13.4} \\
&amp; {}^2v = v^2
\end{aligned}
$$

# 13.4 Standard Ultimate Life Table

On the exam, you may be asked to calculate insurance moments using the Standard Ultimate Life Table and $i = 0.05$.

The Standard Ultimate Life Table has the basic functions $l_x$ and $q_x$, which can be used to calculate moments of a term insurance of short duration regardless of the interest rate assumption. In addition, it has single life actuarial functions $A_x$, $^2A_x$, and $_kE_x$ for $k = 5, 10, 20$, all at $5\%$ interest, which lets you calculate long-term insurances without having to add up a lot of numbers. It also has $A_{x:\overline{m}}$ and $A_{x:\overline{m}}$, which allow you to compute 10- and 20- year endowment insurances. The $A_x$ column is used for first moments, and the $^2A_x$ column is used for second moments. The $^2A_x$ column can also be used for first moments at $1.05^2 - 1 = 0.1025$ interest, but it's rare you'd use it for that purpose.

To calculate expected present values for term life insurances of 10 or 20 years, calculate them as the difference between an endowment insurance and a pure endowment for the same period. For other term insurances, deferred life insurances, and endowment insurances other than 10 and 20 years, use the pure endowment columns in conjunction with the insurance columns. You must relate these types of insurance to whole life insurance. An $n$-year deferred life insurance on $(x)$ is an $n$-year pure endowment providing a whole life insurance on $(x + n)$. An $n$-year term life insurance on $(x)$ is a whole life insurance on $(x)$ minus an $n$-year deferred life insurance on $(x)$. An $n$-year endowment insurance on $(x)$ is an $n$-year term insurance on $(x)$ plus an $n$-year pure endowment on $(x)$. In symbols:

$$
\begin{aligned}
&amp; A_{x:\overline{m}}^1 = A_{x:\overline{m}} - {}_nE_x \tag{13.5} \\
&amp; {}_n|A_x = {}_nE_xA_{x+n} \tag{13.6} \\
&amp; A_{x:\overline{m}}^1 = A_x - {}_n|A_x = A_x - {}_nE_xA_{x+n} \tag{13.7} \\
&amp; A_{x:\overline{m}} = A_{x:\overline{m}}^1 + {}_nE_x = A_x - {}_nE_xA_{x+n} + {}_nE_x \tag{13.8}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 272 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

Exam questions will almost always set $n$ equal to a multiple of 5. For $n = 5, 10, 20$, you are given $nE_x$. For $n = 15$, use $5E_x_{10}E_{x+5}$ or $10E_x_{5}E_{x+10}$. You can similarly obtain $25E_x$, $30E_x$, and $40E_x$ by multiplying two of the pure endowments in the table together. In the rare case of an exam question requiring an $n$ not a multiple of 5, you will have to calculate $nP_x$ as a quotient $l_{x*n} / l_x$ and then multiply by $v^n$.

These four formulas apply equally well to second moments as long as you square the benefits and double the force of interest. The variance can then be calculated from the first and second moments. To calculate the expected present value of a pure endowment at twice the force of interest, multiply the first moment by $v^n$, where $n$ is the period of the pure endowment. For example, if we are using the Standard Ultimate Life Table with $i = 0.05$, a 10-year pure endowment on (40) at twice the force of interest at $i = 0.05$ is $_{10}E_{40} / 1.05^{10}$, where $_{10}E_{40}$ from the Standard Ultimate Life Table is 0.60920. The result is 0.37400.

EXAMPLE 13C For a 15-year endowment insurance on a life currently age 60 with face amount of 1000 and benefit payable at the end of the year of death:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate the expected present value of the insurance.

SOLUTION:

$$
\begin{array}{l}
1000A_{60;\overline{15}} = 1000A_{60} - 1000_{15}E_{60}A_{75} + 1000_{15}E_{60} \\
\quad_{15}E_{60} = _{5}E_{60}10E_{65} = (0.76687)(0.55305) = 0.42412 \\
\end{array}
$$

$$
1000A_{60;\overline{15}} = 290.28 - 0.42412(508.68) + 424.12 = \boxed{498.66}
$$

On exams, a special insurance is one whose benefits are not level.

EXAMPLE 13D A special insurance on (65) pays 1000 at the end of the year of death if death occurs between ages 70 and 80, and 600 at the end of the year of death if death occurs after age 80. Mortality follows the Standard Ultimate Life Table and $i = 0.05$.

Calculate the single net premium for this insurance.

SOLUTION: There are several ways to view this insurance. One way is to view it as a 5-year deferred whole life insurance for 1000 minus a 15-year deferred whole life insurance for 400, and we will do it this way. Alternatively, it is a sum of a 5-year deferred 10-year term insurance of 1000 plus a 15-year deferred whole life insurance of 600. That alternative expresses it as a sum of two mutually exclusive insurances and is better for calculating variance (which is not required for this example).

The expected present value of a 5-year deferred whole life insurance of 1000 is a whole life insurance of 1000 on 70 discounted 5 years with mortality and interest, or $1000_{5}E_{65}A_{70}$. The Standard Ultimate Life Table provides $kE_x$ for $k = 5, 10$, and 20. The 5-year deferred insurance's expected present value is

$$
1000_{5} A_{65} = 1000_{5}E_{65}A_{70} = 1000(0.75455)(0.42818) = 323.08
$$

The expected present value of a 15-year deferred whole life insurance of 400 is $400_{15}E_{65}A_{80}$. To use the Standard Ultimate Life Table's values of $kE_x$, we express $_{15}E_{65} = _{5}E_{65}10E_{70}$. (You can also express it as $_{10}E_{65}5E_{75}$.) Whenever $k$ is a multiple of 5 (as it will probably be on the exam), decompose $kE_x$ into components found in the Standard Ultimate Life Table! It is faster to use the values for $kE_x$ in the SULT than to compute $kE_x$ using $l_x$'s and discounting at $5\%$. The 15-year deferred insurance's expected present value is

$$
400_{15} A_{65} = 400_{5}E_{65}10E_{70}A_{80} = 400(0.75455)(0.50994)(0.59293) = 91.26
$$

The single net premium for the insurance is $323.08 - 91.26 = \boxed{231.82}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 273 -->

13.5. NORMAL APPROXIMATION

![img-1.jpeg](_assets/Lesson 13 - Insurance - Annual and 1-mthly—Moments/p273-i0-img-1.jpeg)

Quiz 13-2 For a 5-year term life insurance on (45), you are given:

i) A benefit of 1000 is paid at the end of the year of death.
ii) Mortality follows the Standard Ultimate Life Table.
iii)  $i = 0.05$

Calculate the second moment of the present value of the benefit payment.

# 13.5 Normal approximation

For a large group of insureds, the distribution of the present value of benefit payments can be approximated as a normal distribution with mean and variance as calculated by the methods of this lesson. When working out such problems, remember that the variance of a coverage of  $x$  on one insured is  $x^2$  times the variance of a coverage of 1, but the variance of a coverage of 1 on  $n$  independent insureds is only  $n$  times the variance of a coverage of 1 on one insured.

EXAMPLE 13E A group of 400 independent individuals age (40) each purchases a whole life insurance of 1000. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii)  $i = 0.05$

Using the normal approximation, calculate the size of the fund needed so that there is a  $95\%$  probability that the fund will be adequate to pay all benefits.

Solution: Let  $Z$  be the present value random variable for one insurance of 1.

$$
\mathbf {E} [ Z ] = A _ {4 0} = 0. 1 2 1 0 6
$$

$$
\mathbf {E} [ Z ^ {2} ] = ^ {2} A _ {4 0} = 0. 0 2 3 4 7
$$

$$
\operatorname {V a r} (Z) = 0. 0 2 3 4 7 - 0. 1 2 1 0 6 ^ {2} = 0. 0 0 8 8 1 4
$$

Let  $Z^p$  be the present value random variable for the entire portfolio of 400 insurances of 1000. For 400 individuals and 1000 of insurance, the expected value is multiplied by (400)(1000) and the variance is multiplied by (400)(10 $^6$ ). Then

$$
\mathbf {E} [ Z ^ {p} ] = 0. 1 2 1 0 6 (4 0 0, 0 0 0) = 4 8, 4 2 4
$$

$$
\sqrt {\operatorname {V a r} \left(Z ^ {p}\right)} = \sqrt {0 . 0 0 8 8 1 4 (4 0 0) \left(1 0 ^ {6}\right)} = 1, 8 7 8
$$

The  $95^{\text{th}}$  percentile of the standard normal distribution is 1.645. By the normal approximation, the fund needed is  $48,424 + 1.645(1,878) = \boxed{51,513}$ .

# 13.6 1/mthly insurance

In addition to the concept of an insurance payable at the end of the year of death, there is the concept of an insurance payable at the end of a fraction of the year of death. An example would be an insurance payable at the end of the month of death. In Actuarial Mathematics for Life Contingent Risks, they use the precise name  $1/m$ thly insurance for this concept, where, for example,  $m = 12$  if the insurance is payable at the end of the month of death, but most other textbooks and actuaries would call it an "mthly insurance". This should not confuse you, because exam questions will say "quarterly", "monthly", or "4 times a year", or something similar. The concept of  $1/m$ thly insurance is neither realistic (since commercially sold insurances pay soon after the moment of death) nor helpful for calculations (since mortality tables are by year, not by month). However, the concept will be useful when dealing with  $1/m$ thly annuities, which are a realistic product.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 274 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

Let $K_{x}^{(m)}$ be the future lifetime of $(x)$ rounded down to the next lowest $1/m$. Thus if (40) dies after 30.4 years, then $K_{40}^{(2)} = 30$, $K_{40}^{(4)} = 30.25$, and $K_{40}^{(12)} = 30\frac{1}{3}$. $A^{(m)}$ (with suitable subscripts) is the expected present value of an insurance that pays at the end of a period of $1/m$ years in which the death occurs. For example, $A_{x}^{(12)}$ is a whole life insurance that pays at the end of the month of death. Then $A_{x}^{(m)} = \mathbf{E}[v^{K_{x}^{(m)} + 1/m}]$. Calculating this requires summing up probabilities of death within each $1/m$ year times an appropriate discount factor:

$$
A _ {x} ^ {(m)} = \sum_ {k = 0} ^ {\infty} v ^ {(k + 1) / m} \underset {m \mid \frac {1}{m}} {\overset {k} {\underset {m} {\rightleftharpoons}}} q _ {x}
$$

Higher moments can be calculated by using a multiple of the force of interest.

EXAMPLE 13F You are given that $q_{45} = 0.01$ and $q_{46} = 0.02$. Mortality is uniformly distributed between integral ages and $i = 0.05$.

Calculate $A_{\frac{1}{45:2}}^{(2)}$

SOLUTION: The formula for the answer sums up the probabilities of the payments at the end of 0.5 years, 1 year, 1.5 years, and 2 years times the present values of those payments.

$$
A _ {\frac {1}{4 5: 2}} ^ {(2)} = v ^ {0. 5} _ {0. 5 q _ {4 5} + v _ {0. 5 | 0. 5 q _ {4 5} + v ^ {1. 5} _ {1 | 0. 5 q _ {4 5} + v ^ {2} _ {1. 5 | 0. 5 q _ {4 5}}}}
$$

Let's compute the $q_{5}$.

$$
\begin{array}{l} { } _ { 0 . 5 q _ { 4 5 } } = { } _ { 0 . 5 | 0 . 5 q _ { 4 5 } } = { } _ { 0 . 5 q _ { 4 5 } } = { } _ { 0 . 5 ( 0 . 0 1 ) } = { } _ { 0 . 0 0 5 } \\ { } _ { 1 | 0 . 5 q _ { 4 5 } } = { } _ { 1 . 5 | 0 . 5 q _ { 4 5 } } = { } _ { 0 . 5 p _ { 4 5 } q _ { 4 6 } } = { } _ { 0 . 5 ( 0 . 9 9 ) ( 0 . 0 2 ) } = { } _ { 0 . 0 0 9 9 } \\ A _ {\frac {1}{4 5: 2}} ^ {(2)} = 0. 0 0 5 \left(1. 0 5 ^ {- 0. 5} + 1. 0 5 ^ {- 1}\right) + 0. 0 0 9 9 \left(1. 0 5 ^ {- 1. 5} + 1. 0 5 ^ {- 2}\right) = \boxed {0. 0 2 7 8 2 2} \\ \end{array}
$$

# Note

The concepts discussed in these lessons can be applied to non-life insurance situations. They can be applied to any situation in which a payment is made contingent on some event, with the present value of the payment depending on when the event occurs. A warranty that replaces a product if it fails within 5 years would be an example.

# Exercises

# Expected value

13.1. You are given that $i = 0$.

Which of the following expressions equals $A_{x:50}$?

(A) $30p_x$

(B) $30q_{x}$

(C) $30q_{x}$

(D) $p_{x + 30}$

(E) 1

13.2. You are given that $i = 0$.

Which of the following expressions equals $A_{1:50}$?

(A) $30p_x$

(B) $30q_{x}$

(C) $30q_{x}$

(D) $p_{x + 30}$

(E) 1

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 275 -->

EXERCISES FOR LESSON 13
253

13.3. You are given that $i = 0$.

Which of the following expressions equals ${}_{10} A_x$?

(A) 0

(B) ${}_{10} p_x$

(C) ${}_{10} q_x$

(D) ${}_{10} q_x$

(E) 1

13.4. [1999 C3 Sample:8] You are given:

- Jim buys a new car for 20,000. He intends to keep the car for 3 years.
- A device called Car-Tracker can be attached to Jim's car. Car-Tracker will help police locate the car if stolen.
- The probability that the car will be stolen without Car-Tracker is 0.2 in each year. ($q_k = 0.2, k = 0, 1, 2$)
- The probability that the car will be stolen with Car-Tracker is 0.1 in each year. ($q_k^{\mathrm{CT}} = 0.1, k = 0, 1, 2$)
- Theft is the only decrement.
- Insurance against theft is purchased with a net single premium.
- If the car is stolen in year $j$, the insurance company will pay $25,000 - 5000j$ at the end of the year, for $j = 1, 2, 3$. After the third year, no benefit is paid.
- $i = 0.06$

Calculate the expected present value of the insurance benefit against theft assuming Jim does not purchase Car-Tracker.

(A) 3800

(B) 4800

(C) 7000

(D) 8000

(E) 9000

13.5. A special term insurance policy pays 1000 at the end of the year of death if death occurs during the first 10 years and 500 at the end of the year of death if death occurs in years 11 through 20. You are given:

i) Mortality follows the Standard Ultimate Life Table.

ii) $i = 0.05$

Calculate the expected present value of a policy on (30).

13.6. [3-S00:8] For a two-year term insurance on a randomly chosen member of a population:

i) 1/3 of the population are smokers and 2/3 are nonsmokers.

ii) The future lifetimes follow a Weibull distribution with:

- $F_x(t) = 1 - e^{-(t/1.5)^2}$ for smokers
- $F_x(t) = 1 - e^{-(t/2)^2}$ for nonsmokers

iii) The death benefit is 100,000 payable at the end of the year of death.

iv) $i = 0.05$

Calculate the expected present value of this insurance.

(A) 64,100

(B) 64,300

(C) 64,600

(D) 64,900

(E) 65,100

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 276 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

13.7. [3-S01:17] For a special 3-year term insurance on $(x)$, you are given:

i) $Z$ is the present-value random variable for the death benefits.
ii) $q_{x + k} = 0.02(k + 1)\qquad k = 0,1,2$
iii) The following death benefits, payable at the end of the year of death:

|  k | b_{k+1}  |
| --- | --- |
|  0 | 300,000  |
|  1 | 350,000  |
|  2 | 400,000  |

iv) $i = 0.06$

Calculate E[Z].

(A) 36,800

(B) 39,100

(C) 41,400

(D) 43,700

(E) 46,000

13.8. [CAS4A-S96:9] (2 points) Henry, age 30, is subject to a constant force of mortality, $\mu_{x} = 0.12$. Henry wants to buy a 3-year endowment insurance, with a $1,000 benefit payable at the end of the year of death. $\delta = 0.09$.

Determine the net single premium for this insurance.

(A) Less than $788
(B) At least $788, but less than $790
(C) At least $790, but less than $792
(D) At least $792, but less than $794
(E) At least $794

13.9. [CAS3-S04:1] A car leasing company leases cars to customers for a three-year period.

- Each year $15\%$ of the vehicles get into accidents.
- Different accident years are independent.
- At the end of the lease, $25\%$ of the customers decide to keep their cars. This decision is made independently of their accident history.
- The company pays a $1,000 bonus for each car returned that has not been in an accident.
- $i = 10\%$

What is the expected present value of the bonus payment at the time that the car is leased?

(A) Less than $250
(B) At least $250, but less than $275
(C) At least $275, but less than $300
(D) At least $300, but less than $325
(E) At least $325

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 277 -->

EXERCISES FOR LESSON 13
255

13.10. [CAS4-F92:18] (3 points) A group of 100 men age 40 set up a fund to pay 1000 at the end of the year of death of each member to his designated survivor. Their mutual agreement is to pay into the fund an amount equal to the whole life insurance net single premium calculated on the basis of a life table at 6% interest. From the life table that they used you are given the following:

$$
1000A_{40} = 161.3242
$$

$$
1000q_{40} = 2.7812
$$

$$
1000A_{42} = 176.3572
$$

$$
1000q_{41} = 2.9818
$$

$$
l_{40} = 93,131.64
$$

$$
1000q_{42} = 3.2017
$$

$$
l_{42} = 92,595.69
$$

The actual experience of the fund during the first two years is as follows:

|  Year | Number of Deaths | Interest Rate  |
| --- | --- | --- |
|  1 | 1 | 6%  |
|  2 | 0 | 7%  |

Determine the difference, at the end of the first two years, between the expected size of the fund as determined at the inception of the plan and the actual fund.

(A) Less than 175
(B) At least 175, but less than 350
(C) At least 350, but less than 525
(D) At least 525, but less than 700
(E) At least 700

13.11. [CAS4A-S96:20] (2 points) A man, age 46, purchases a 3-year endowment insurance with benefits payable at the end of the year of death. The benefit is given by the formula:

$$
b_{46+t} = 1,000 \times (1.06)^t \text{ for } t = 1,2,3
$$

Mortality is described in the following table:

|  Age | l_{x}  |
| --- | --- |
|  45 | 60,000  |
|  46 | 59,000  |
|  47 | 57,500  |
|  48 | 55,000  |
|  49 | 52,500  |
|  50 | 50,000  |
|  51 | 47,000  |
|  52 | 44,000  |
|  53 | 42,000  |

$$
i = 0.035
$$

Calculate the net single premium for this insurance.

(A) Less than 1,021
(B) At least 1,021, but less than 1,051
(C) At least 1,051, but less than 1,081
(D) At least 1,081, but less than 1,121
(E) At least 1,121

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 278 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

13.12. [CAS4A-S98:15] (2 points) You are given the following excerpt from a select and ultimate mortality table:

|  [x] | l_{[x]} | l_{[x]+1} | l_{[x+2]}  |
| --- | --- | --- | --- |
|  30 | 10,000 | 9,000 | 8,000  |
|  31 | 9,500 | 8,500 | 7,500  |
|  32 | 9,200 | 8,100 | 7,000  |
|  33 | 8,700 | 7,500 | 6,300  |
|  34 | 8,000 | 6,600 | 5,200  |

You are also given that a 4-year pure endowment for $10,000 issued at age 30 to a life selected at age 30 has a net single premium of $5,051.

Assume a constant rate of interest.

Determine the net single premium for a 3-year pure endowment for $10,000 issued at age 31 to a life selected at age 31.

(A) Less than $5,500
(B) At least $5,500, but less than $5,700
(C) At least $5,700, but less than $5,900
(D) At least $5,900, but less than $6,100
(E) At least $6,100

13.13. [CAS4A-S98:16] (2 points) You are given the following mortality information:

|  x | l_{x}  |
| --- | --- |
|  40 | 11,000  |
|  41 | 10,000  |
|  42 | 8,500  |
|  43 | 6,500  |
|  44 | 4,000  |

Assume the effective annual rate of interest is set as follows:

|  Year | Interest Rate  |
| --- | --- |
|  1 | 6%  |
|  2 | 7%  |
|  3 | 8%  |
|  4+ | 9%  |

Calculate the net single premium for a 3-year term life insurance with a benefit of 1 issued to a person age 41, with benefits payable at the end of the year of death.

(A) Less than 0.515
(B) At least 0.515, but less than 0.520
(C) At least 0.520, but less than 0.525
(D) At least 0.525, but less than 0.530
(E) At least 0.530

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 279 -->

EXERCISES FOR LESSON 13
257

13.14. A service contract repairs machines that break down during the next 3 months, regardless of how many times they break down, at the end of the month in which they break down. A company has 10 newly installed machines. The probability that a machine installed or fixed at the beginning of month $m$ breaks down during month $m + t - 1$ is

|  Months (t) | Probability of breakdown in month t  |
| --- | --- |
|  1 | 0.1  |
|  2 | 0.2  |
|  3 | 0.3  |
|  Greater than 3 | 0.4  |

Each repair is worth 100.

Calculate the expected present value of the contract at $i = 6\%$.

13.15. [3-F02:40] A maintenance contract on a hotel promises to replace burned out light bulbs at the end of each year for three years. The hotel has 10,000 light bulbs. The light bulbs are all new. If a replacement bulb burns out, it too will be replaced with a new bulb.

You are given:

i) For new light bulbs, $q_{0} = 0.10$, $q_{1} = 0.30$, $q_{2} = 0.50$.
ii) Each light bulb costs 1.
iii) $i = 0.05$

Calculate the expected present value of this contract.

(A) 6700
(B) 7000
(C) 7300
(D) 7600
(E) 8000

13.16. A 10-year term life insurance contract on (20) pays 1000 at the end of the year of death. You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = \begin{cases} 0.1025 &amp; 0 < t \leq 5 \\ 0.05 &amp; t > 5 \end{cases}$

Calculate the expected present value of this insurance contract.

13.17. [3-F02:3] You are given:

i) The following select-and-ultimate mortality table with 3-year select period:

|  x | q[x] | q[x]+1 | q[x]+2 | qx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  60 | 0.09 | 0.11 | 0.13 | 0.15 | 63  |
|  61 | 0.10 | 0.12 | 0.14 | 0.16 | 64  |
|  62 | 0.11 | 0.13 | 0.15 | 0.17 | 65  |
|  63 | 0.12 | 0.14 | 0.16 | 0.18 | 66  |
|  64 | 0.13 | 0.15 | 0.17 | 0.19 | 67  |

ii) $i = 0.03$

Calculate $2/2A_{[60]}$, the expected present value of a 2-year deferred 2-year term insurance on [60].

(A) 0.156
(B) 0.160
(C) 0.186
(D) 0.190
(E) 0.195

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 280 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

13.18. [CAS3-F03:2] For a special fully discrete life insurance on (45), you are given:

i) $i = 5\%$
ii) Mortality follows the Standard Ultimate Life Table.
iii) The death benefit is 1,000 until age 65, and 500 thereafter.

Calculate the expected present value of the benefit payment.

13.19. [CAS3-S04:4] For a single premium discrete 15-year term insurance of $100,000 on a person aged 45, you are given:

- $i = 5.0\%$
- Mortality is uniformly distributed with $\omega = 100$.

After 5 years, it is discovered that the insurance should have been calculated using $\omega = 120$. At this time, a one-time premium adjustment is made only for the remaining 10 years of this insurance.

Calculate the one-time adjustment.

(A) Refund of $7,091
(B) Refund of $4,412
(C) Refund of $2,679
(D) Additional premium of $4,412
(E) Additional premium of $7,091

13.20. [150-S91:24] A special $n$-year endowment insurance on $(x)$ pays a pure endowment of 1000 at the end of $n$ years and pays only the net single premium at the end of the year of death if death occurs during the $n$-year period. The net single premium for this insurance is 600.

The net single premium for an $n$-year endowment insurance of 1000 with death benefits payable at the end of the year of death of $(x)$ is 800.

Calculate the net single premium for an $n$-year pure endowment of 1000 on $(x)$.

(A) 100
(B) 200
(C) 300
(D) 400
(E) 500

13.21. [150-83-96:6] For a modified ten-year pure endowment of 1000 on (35), you are given:

i) $A_{35:100} = 0.57$
ii) This modified pure endowment includes a death benefit payable at the end of the year of death.
iii) $Z_{1}$ is the present value random variable if the death benefit is $1000_{10}E_{35}$.
iv) $Z_{2}$ is the present value random variable if the death benefit is $750_{10}E_{35}$.
v) $Z_{3}$ is the present value random variable if the death benefit is $500_{10}E_{35}$.
vi) $\mathbf{E}[Z_1] / \mathbf{E}[Z_2] = 1.005$

Calculate $\mathbf{E}[Z_3]$.

(A) 550
(B) 555
(C) 560
(D) 565
(E) 570

13.22. You are given the following values:

$$
A_{5:11}^{1} = 0.0209
$$

$$
A_{5:21}^{1} = 0.0479
$$

$$
A_{x:21} = 0.9035
$$

You are also given that $q_{x+2} = 0.0345$.

Calculate $A_{5:21}^{1}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 281 -->

EXERCISES FOR LESSON 13
259

13.23. [SOA3-F04:2] For a group of individuals all age $x$, you are given:

i) $25\%$ are smokers $(s); 75\%$ are non-smokers $(ns)$.

ii)
|  k | $q_{x+k}^{s}$ | $q_{x+k}^{ns}$  |
| --- | --- | --- |
|  0 | 0.10 | 0.05  |
|  1 | 0.20 | 0.10  |
|  2 | 0.30 | 0.15  |

iii) $i = 0.02$

Calculate $10,000A \downarrow \boxed{1}$ for an individual chosen at random from this group.

(A) 1690
(B) 1710
(C) 1730
(D) 1750
(E) 1770

13.24. [CAS3-S04:9] A company offers two special discrete life policies to a life age (30):

The first policy has a death benefit that starts at 5 and increases 5 per year until age (50). It then decreases 5 per year until age (70). From age (70) onward it is level at 10.

The second policy has a death benefit that starts at 10 and increases 5 per year until age (50). It then decreases 5 per year until age (70). From age (70) onward it is level at 20.

- Mortality follows the Standard Ultimate Life Table.
- $i = 5\%$

Compute the difference in the expected present value of these two death benefits at issue.

13.25. For a 20-year term insurance of 1000 on a life currently age 40 with benefit payable at the end of the year of death, you are given:

i) $\mu_{x} = 0.001(1.05^{x})$
ii) $i = 0.05$
iii) The expected present value of the insurance is 124.60.

Calculate the expected present value of a 21-year term insurance on the same life with benefit payable at the end of the year of death.

## Variance

13.26. [150-F97:3] For a 20-year pure endowment of 1 on $(x)$, you are given:

i) $Z$ is the present value random variable at issue of the benefit payment.
ii) $\operatorname{Var}(Z) = 0.05 \operatorname{E}[Z]$
iii) $20p_{x} = 0.65$

Calculate $i$.

(A) 0.102
(B) 0.106
(C) 0.110
(D) 0.114
(E) 0.118

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 282 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

13.27. [SOA3-F04:37] $Z$ is the present value random variable for a 15-year pure endowment of 1 on $(x)$.

i) The force of mortality is constant over the 15-year period.
ii) $v = 0.9$
iii) $\operatorname{Var}(Z) = 0.065 \operatorname{E}[Z]$

Calculate $q_{x}$.

(A) 0.020
(B) 0.025
(C) 0.030
(D) 0.035
(E) 0.040

13.28. $Z$ is the present value random variable for a 2-year endowment insurance of 1000 on (50) payable at the end of the year of death. You are given:

i) $p_{50} = 0.98$
ii) $p_{51} = 0.96$
iii) $i = 0.06$

Calculate $\operatorname{Var}(Z)$.

13.29. $Z$ is the present value random variable for a 2-year term insurance of 1000 on (50) payable at the end of the year of death. You are given:

i) $p_{50} = 0.98$
ii) $p_{51} = 0.96$
iii) $i = 0.06$

Calculate $\operatorname{Var}(Z)$.

13.30. [150-S90:26] You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate $2A_{55:101}$.

13.31. [150-S88:6] $Z$ is the present value random variable for a discrete one-year term insurance of 1000 issued to $(x)$. You are given:

i) $\operatorname{E}[Z] = 19$
ii) $\operatorname{Var}(Z) = 17,689$

Calculate $i$.

(A) 0.0500
(B) 0.0526
(C) 0.0550
(D) 0.0582
(E) 0.0600

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 283 -->

EXERCISES FOR LESSON 13
261

13.32. [CAS4A-F98:16] (2 points) A 2-year term life insurance benefit is being considered for a twenty-five-year-old. The benefit is paid at the end of the year of death according to the following schedule:

|  Time of death | Benefit  |
| --- | --- |
|  K = 0 | 0 ≤ b_{1} ≤ 100  |
|  K = 1 | 100 - b_{1}  |

Given that $q_{25} = 0.10$, $q_{26} = 0.20$, and $i = 0$, determine the value of $b_{1}$ that minimizes $\operatorname{Var}(Z)$, the variance of the present value of the benefit payment.

(A) Less than 35
(B) At least 35, but less than 45
(C) At least 45, but less than 55
(D) At least 55, but less than 65
(E) At least 65

13.33. [150-S90:A1] $Z$ is the present-value random variable for a special 3-year endowment insurance on $(x)$. Death benefits are payable at the end of the year of death. The death benefit for policy year $k$ is $b_{k}$. The maturity value is $b_{3}$.

You are given:

i) $i = 0$
ii) $q_{x} = 0.1$
iii) $q_{x + 1} = 0.15$
iv) $0 \leq b_{1} \leq 10$
v) $b_{2} = 10 - b_{1}$
vi) $b_{3} = 20 - b_{1}$

Calculate $b_{1}$ such that $\operatorname{Var}(Z)$ is a minimum.

13.34. [CAS4-S90:17] (2 points) $Z$ is the present-value random variable for a 2 year term insurance on $(x)$ which pays a benefit of 1 at the end of the year of death. You are given:

i) $q_{x} = 0.50$
ii) $i = 0$
iii) $\operatorname{Var}(Z) = 0.16$

Calculate $q_{x + 1}$.

(A) 0.55
(B) 0.60
(C) 0.65
(D) 0.70
(E) 0.75

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 284 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

13.35. [CAS4A-F93:10] (2 points) You are given the following information about a 2-year term insurance policy issued to $(x)$ which pays a benefit of 1 at the end of the year of death:

$$
q_x = 0.50
$$

$$
i = 0\%
$$

Var(Z) = 0.09 where Z is the random variable representing the present value of future benefits

Determine $q_{x+1}$.

(A) Less than 0.55
(B) At least 0.55, but less than 0.65
(C) At least 0.65, but less than 0.75
(D) At least 0.75, but less than 0.85
(E) At least 0.85

13.36. [150-S98:30] For a 2-year term insurance of 10 on (60), you are given:

i) Benefits are payable at the end of the year of death.
ii) Z is the present-value random variable for this insurance.
iii) $i = 0.05$
iv) The following extract from a select-and-ultimate mortality table:

|  x | l_{[x]} | l_{[x]+1} | l_{[x+2]} | x + 2  |
| --- | --- | --- | --- | --- |
|  60 | 78,900 | 77,200 | 75,100 | 62  |
|  61 | 76,400 | 74,700 | 72,500 | 63  |
|  62 | 73,800 | 72,000 | 69,800 | 64  |

Calculate Var(Z).

(A) 0.39
(B) 0.52
(C) 3.58
(D) 3.94
(E) 5.22

13.37. [3-S00:36] A new insurance salesperson has 10 friends, each of whom is considering buying a policy.

i) Each policy is a whole life insurance of 1000, payable at the end of the year of death.
ii) The friends are all age 22 and make their purchase decisions independently.
iii) Each friend has a probability of 0.10 of buying a policy.
iv) The 10 future lifetimes are independent.
v) S is the random variable for the present value at issue of the total payments to those who purchase the insurance.
vi) Mortality follows the Standard Ultimate Life Table.
vii) $i = 0.05$

Calculate the variance of S.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 285 -->

EXERCISES FOR LESSON 13
263

13.38. [3-F01:5] For a fully discrete 2-year term insurance of 1 on $(x)$:

i) $0.95$ is the lowest premium such that there is a $0\%$ chance of loss in year 1.
ii) $p_x = 0.75$
iii) $p_{x+1} = 0.80$
iv) $Z$ is the random variable for the present value at issue of future benefits.

Calculate $\operatorname{Var}(Z)$.

(A) 0.15
(B) 0.17
(C) 0.19
(D) 0.21
(E) 0.23

13.39. [M-F05:25] For a special 3-year term insurance on $(x)$, you are given:

i) $Z$ is the present-value random variable for this insurance.
ii) $q_{x+k} = 0.02(k+1), k = 0, 1, 2$
iii) The following benefits are payable at the end of the year of death:

|  k | $b_{k+1}$  |
| --- | --- |
|  0 | 300  |
|  1 | 350  |
|  2 | 400  |

iv) $i = 0.06$

Calculate $\operatorname{Var}(Z)$.

(A) 9,600
(B) 10,000
(C) 10,400
(D) 10,800
(E) 11,200

## Normal approximation

13.40. You are given the following mortality rates:

|   | Non-smoker | Smoker  |
| --- | --- | --- |
|  $q_{49}$ | 0.01 | 0.02  |
|  $q_{50}$ | 0.02 | 0.03  |

$i = 0.06$

Two-year term insurance paying 1000 at the end of the year of death is sold to a group of 100 lives age 49. The group is drawn from a population in which $80\%$ are non-smokers and $20\%$ are smokers.

Using the normal approximation, calculate the size of the initial fund needed to have enough money to pay out all claims with $95\%$ probability.

13.41. [CAS3-S04:7] A fund is set up to pay a death benefit of 10 to each of 1,000 lives age (65). The fund is required to have an $80\%$ chance that it will be able to pay all of its claims.

- Mortality is from the Standard Ultimate Life Table
- $i = 5\%$
- Death benefits are payable at the end of the year of death.

Using the normal approximation, calculate the initial amount of the fund.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 286 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

# 1/mthly insurance

13.42. You are given that

i) $i = 0.06$
ii) $\mu_{x + t} = \ln 1.02$ for $t > 0$

Calculate $A_{x}^{(4)}$.

13.43. You are given:

i) $q_{65} = 0.02$
ii) Deaths are uniformly distributed between integral ages.
iii) $v = 0.95$

Calculate $A_{65:1}^{1}$.

13.44. For a 1-year term insurance on (66), you are given:

i) The insurance pays 10,000 at the end of the half-year of death.
ii) The force of mortality is $\mu_{x} = 0.0001(1.07^{x})$.
iii) $i = 0.06$

Calculate the expected present value of the insurance.

13.45. For a 1-year term insurance on (66.2), you are given:

i) The insurance pays 10,000 at the end of the half-year of death.
ii) $q_{66} = 0.06$ and $q_{67} = 0.08$.
iii) Mortality is uniformly distributed between integral ages.
iv) $i = 0.07$

Calculate the expected present value of the insurance.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 287 -->

EXERCISES FOR LESSON 13
265

# Miscellaneous

13.46. [M-S05:38] A group of 1000 lives each age 30 sets up a fund to pay 1000 at the end of the first year for each member who dies in the first year, and 500 at the end of the second year for each member who dies in the second year. Each member pays into the fund an amount equal to the single net premium for a special 2-year term insurance, with:

i) Benefits:
|  k | b_{k+1}  |
| --- | --- |
|  0 | 1000  |
|  1 | 500  |

ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$

The actual experience of the fund is as follows:
|  k | Interest Rate Earned | Number of Deaths  |
| --- | --- | --- |
|  0 | 0.070 | 1  |
|  1 | 0.069 | 1  |

Calculate the difference, at the end of the second year, between the expected size of the fund as projected at time 0 and the actual fund.

13.47. [M-F06:26] Oil wells produce until they run dry. The survival function for a well is given by:
|  t (years) | S₀(t)  |
| --- | --- |
|  0 | 1.00  |
|  1 | 0.90  |
|  2 | 0.80  |
|  3 | 0.60  |
|  4 | 0.30  |
|  5 | 0.10  |
|  6 | 0.05  |
|  7 | 0.00  |

An oil company owns 10 wells age 3. It insures them for 1 million each against failure for two years where the loss is payable at the end of the year of failure.

You are given:

i) $R$ is the present-value random variable for the insurer's aggregate losses on the 10 wells.
ii) The insurer actually experiences 3 failures in the first year and 5 in the second year.
iii) $i = 0.10$

Calculate the ratio of the actual value of $R$ to the expected value of $R$.

(A) 0.94
(B) 0.96
(C) 0.98
(D) 1.00
(E) 1.02

13.48. You are given:

i) The force of mortality follows Gompertz's law with $B = 0.000005$ and $c = 1.2$.
ii) The annual effective rate of interest is $3\%$.

Calculate $A_{50:21}^{1}$.

(A) 0.1024
(B) 0.1018
(C) 0.1009
(D) 0.1000
(E) 0.0994

Additional old SOA Exam LTAM questions: F18:B5(a)-(b), S19:2, F20:11,B3(b), F21-A:7

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 288 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

Multiple choice sample questions: 4.1, 4.3, 4.6, 4.7, 4.10, 4.13, 4.16, 4.17, 4.20

# Solutions

13.1. Payment of 1 is definite. (E)
13.2. Payment of 1 occurs if and only if $(x)$ dies within 30 years. (B)
13.3. Payment of 1 occurs if and only if $(x)$ lives 10 years. (B)
13.4. This was the first of a pair of questions, hence the irrelevant information about Car-Tracker.

The expected present value is, by formula (13.1),

$$
(0.2) \frac{20,000}{1.06} + (0.8)(0.2) \frac{15,000}{1.06^2} + (0.8^2)(0.2) \frac{10,000}{1.06^3} = \boxed{6984.29} \quad \text{(C)}
$$

13.5. The expected present value of the insurance is

$$
\begin{aligned}
500 A_{30:\overline{201}}^1 + 500 A_{30:\overline{101}}^1 \\
= 500 (A_{30:\overline{201}} - 20 E_{30}) + 500 (A_{30:\overline{101}} - 10 E_{30}) \\
= 500 (0.61447 - 0.61152) + 500 (0.37900 - 0.37254) = \boxed{4.705}
\end{aligned}
$$

13.6. For smokers, the probability of death in the first year is $F(1) = 1 - e^{-(1/1.5)^2} = 0.358820$ and the probability of death in the second year is $F_x(2) - F_x(1) = e^{-(1/1.5)^2} - e^{-(2/1.5)^2} = 0.472167$. For non-smokers, the probability of death in the first year is $F(1) = 1 - e^{-(1/2)^2} = 0.221199$ and the probability of death in the second year is $F(2) - F(1) = e^{-(1/2)^2} - e^{-(2/2)^2} = 0.410921$. The expected present value is the weighted average of the value for smokers and nonsmokers, or

$$
\begin{aligned}
100,000 \left( \frac{1}{3} \left( \frac{0.358820}{1.05} + \frac{0.472167}{1.05^2} \right) + \frac{2}{3} \left( \frac{0.221199}{1.05} + \frac{0.410921}{1.05^2} \right) \right) \\
= 100,000 \left( \frac{0.77000}{3} + \frac{2(0.58338)}{3} \right) = \boxed{64,559} \quad \text{(C)}
\end{aligned}
$$

13.7. The probabilities of death in each year are

$$
\begin{aligned}
q_x &amp;= 0.02 \\
_{1|} q_x &amp;= (0.98)(0.04) = 0.0392 \\
_{2|} q_x &amp;= (0.98)(0.96)(0.06) = 0.056448
\end{aligned}
$$

Then

$$
\mathbf{E}[Z] = (0.02) \left( \frac{300,000}{1.06} \right) + (0.0392) \left( \frac{350,000}{1.06^2} \right) + (0.056448) \left( \frac{400,000}{1.06^3} \right) = \boxed{36,829.06} \quad \text{(A)}
$$

13.8. The net single premium is

$$
\begin{aligned}
A_{30:\overline{31}} &amp;= v q_{30} + v^2 p_{30} q_{31} + v^3_2 p_{30} \\
&amp;= e^{-0.09} (1 - e^{-0.12}) + e^{-0.18} (e^{-0.12}) (1 - e^{-0.12}) + e^{-0.27} e^{-0.24} \\
&amp;= 0.103347 + 0.083771 + 0.600496 = 0.787614
\end{aligned}
$$

The answer is therefore $1000(0.787614) = \boxed{787.61}$. (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 289 -->

EXERCISE SOLUTIONS FOR LESSON 13
267

13.9. The bonus is a pure endowment.

The probability of no accident each year is 0.85, or $0.85^3$ for 3 years. The probability of returning the car is 0.75. The present value of the bonus is therefore $1000(0.85^3)(0.75)/1.1^3 = 346.05$. (E)

13.10. The fund starts out at $100,000A_{40} = 16,132$.

If all goes as expected for two years, the fund will have $1000A_{42}$ for each survivor at the end of two years. That is

$$
1000A_{42}(100)\frac{l_{42}}{l_{40}} = 17,635.72\left(\frac{92,595.69}{93,131.64}\right) = 17,534
$$

Actual experience is: after one year, the fund accumulates at $6\%$ interest and pays 1000:

$$
16,132(1.06) - 1000 = 16,100.
$$

After the second year, the fund accumulates at $7\%$ interest:

$$
16,100(1.07) = 17,227.
$$

The difference is $17,534 - 17,227 = 307$. (B)

13.11. The net single premium is

$$
\left(\frac{1000}{59,000}\right)\left(\left(\frac{1.06}{1.035}\right)(59,000 - 57,500) + \left(\frac{1.06}{1.035}\right)^2(57,500 - 55,000) + \left(\frac{1.06}{1.035}\right)^3(55,000)\right) = \left(\frac{1}{59}\right)(1536.23 + 2622.23 + 59,082.55) = 1071.88 \tag{C}
$$

13.12. First back out the discount factor.

$$
0.5051 = \frac{7000}{10,000}v^4
$$

$$
v = \left(\frac{0.5051}{0.7}\right)^{0.25} = 0.921658
$$

Now compute the net single premium for the 3-year pure endowment.

$$
10,000A_{[31]\cdot[3]} = 10,000\left(\frac{7000}{9500}\right)(0.921658^3) = 5768.78 \tag{C}
$$

13.13. Let $A$ be the net single premium.

$$
\begin{array}{l}
A = \left(\frac{1}{10,000}\right)\left(\frac{10,000 - 8,500}{1.06} + \frac{8,500 - 6,500}{(1.06)(1.07)} + \frac{6,500 - 4,000}{(1.06)(1.07)(1.08)}\right) = \frac{1}{10,000}(1415.09 + 1763.36 + 2040.92) = \boxed{0.52194} \tag{C}
\end{array}
$$

13.14.

! In this question, the table gives the probability of machines breaking down during month $m + t - 1$ given that they were installed or fixed in month $m$. This is $t - 1|q_0$, not $q_{t-1}$. The probability that a machine installed at time 0 breaks down in the second month is 0.2, not (0.2)(0.9). For 10 machines installed, 2 machines, not (0.2)(9) machines, break down. Notice how the four probabilities add up to 1.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 290 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

The expected numbers of machines initially installed breaking down in months 1, 2, and 3 are 1, 2, and 3 respectively. The expected numbers of machines breaking down in month 1 that break down in months 2 and 3 are 0.1 and 0.2. The expected number of machines breaking down in month 2 that break down in month 3 is 0.21. The following table summarizes this:

|  Month of installation/ repair | Number installed/ repaired | Month of breakdown  |   |   |
| --- | --- | --- | --- | --- |
|   |   |  1 | 2 | 3  |
|  0 | 10.0 | 1 | 2 | 3  |
|  1 | 1.0 | — | 0.1 | 0.2  |
|  2 | 2.1 | — | — | 0.21  |
|  Total |  | 1 | 2.1 | 3.41  |

The expected present value is

$$
100 \left(\left(\frac{1}{1.06}\right)^{1/12}(1) + \left(\frac{1}{1.06}\right)^{2/12}(2.1) + \left(\frac{1}{1.06}\right)^{3/12}(3.41)\right) = \boxed{643.5546}
$$

13.15. This exercise is complicated by the replacement bulbs, which burn out based on time from installation rather than time from beginning. Let's make a table, by year of light installation, of the burn outs, using the given $q$'s.

|   |  | Number of bulbs burned out  |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|  Year of installation | Number installed | Year 1 |   | Year 2 |   | Year 3  |
|   |   |  Burned out | Remaining | Burned out | Remaining | Burned out  |
|  0 | 10,000 | 1000 | 9000 | 2700 | 6300 | 3150  |
|  1 | 1,000 |  | 1000 | 100 | 900 | 270  |
|  2 | 2,800 |  |  |  | 2800 | 280  |

Thus we see that 1000 bulbs burn out in year 1, 2800 in year 2, and 3700 in year 3. The expected present value is

$$
\frac{1000}{1.05} + \frac{2800}{1.05^2} + \frac{3700}{1.05^3} = \boxed{6688.26} \quad (\mathbf{A})
$$

13.16. Split the 10-year term into a 5-year term plus a deferred 5-year term. For $i = 0.1025$, the force of interest is doubled, so we use the $1000(^{2}A_{x})$ column of the Standard Ultimate Life Table for a 5-year term. The 5-year pure endowment factor can be derived from the SULT's factor by multiplying it by $v^{5} = 1 / 1.05^{5}$.

$$
\begin{array}{l}
{}^{2}A_{20:51}^{1} = {}^{2}A_{20} - {}^{2}E_{20} {}^{2}A_{25} \\
= 0.0058 - \left(\frac{0.78252}{1.05^5}\right)(0.00788) = 0.0009686
\end{array}
$$

The expected present value of the 5-year deferred term insurance is $A_{25:51}^{1}$ at $5\%$ discounted 5 years at $10.25\%$.

$$
A_{25:51}^{1} = 0.06147 - (0.78240)(0.07698) = 0.001241
$$

$$
S_{5}^{1} A_{20} = \left(\frac{0.78252}{1.05^5}\right)(0.001241) = 0.0007608
$$

The 10-year term insurance has expected present value $1000(0.0009686 + 0.0007608) = \boxed{1.729}$.

13.17. We need $_{2|q_{[60]}}$ and $_{3|q_{[60]}}$.

$$
\begin{array}{l}
{}_{2|q_{[60]}} = {}_{2}p_{[60]} q_{[60]+2} = (1 - 0.09)(1 - 0.11)(0.13) = 0.105287 \\
{}_{3|q_{[60]}} = {}_{3}p_{[60]} q_{63} = (1 - 0.09)(1 - 0.11)(1 - 0.13)(0.15) = 0.105692 \\
{}_{2|2A_{[60]}} = \frac{0.105287}{1.03^3} + \frac{0.105692}{1.03^4} = \boxed{0.190258} \quad (\mathbf{D})
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 291 -->

EXERCISE SOLUTIONS FOR LESSON 13
269

13.18. We decompose this into a whole life insurance of 1000 on (45) minus a 20-year deferred whole life insurance of 500 on (65). Then

$$
\begin{array}{l}
1000A_{45} = 151.61 \\
500_{20|A_{45}} = 500_{20}E_{45}A_{65} \\
= 500(0.35994)(0.35477) = 63.85 \\
\end{array}
$$

Answer = 151.61 - 63.85 = 87.76

13.19. At age $x$, the density of $T_x$ is $1 / (\omega - x)$. Thus the single premium for term to 60 is

$$
\sum_{t=1}^{60-x} \frac{1}{\omega - x} \frac{1}{1.05^t} = \frac{1}{\omega - x} d_{60-x!}
$$

Plugging in $x = 50$, the point at which the error is found, this becomes

$$
\frac{1}{\omega - 50} \left(\frac{1 - (1/1.05^{10})}{0.05}\right) = \frac{1}{\omega - 50} (7.72173)
$$

Originally $\omega$ is 100 so that the expected present value of the 10 year insurance of 100,000 is

$$
\frac{1}{100 - 50} (7.72173)(100,000)
$$

When $\omega$ is changed to 120, the expected present value is

$$
\frac{1}{120 - 50} (7.72173)(100,000)
$$

The difference in premiums is:

$$
\left(\frac{1}{120 - 50} - \frac{1}{100 - 50}\right) (7.72173)(100,000) = -4412.42
$$

It is negative, so a refund of 4,412 is due. (B)

13.20. We are given two equations in two unknowns:

$$
600A_{x:\pi}^{1} + 1000A_{x:\pi}^{1} = 600
$$

$$
1000A_{x:\pi}^{1} + 1000A_{x:\pi}^{1} = 800
$$

Subtracting one from the other yields

$$
400A_{x:\pi}^{1} = 200
$$

$$
A_{x:\pi}^{1} = 0.5
$$

$$
1000A_{x:\pi}^{1} = 800 - 1000A_{x:\pi}^{1} = 300 \quad (\mathbf{C})
$$

13.21. Notice that the death benefits are not 1000, 750, and 500; they are $1000_{10}E_{35}$, $750_{10}E_{35}$, and $500_{10}E_{35}$. From (vi) we have

$$
\frac{1000_{10}E_{35} A_{35:\pi}^{1} + 1000_{10}E_{35}}{750_{10}E_{35} A_{35:\pi}^{1} + 1000_{10}E_{35}} = 1.005
$$

The $_{10}E_{35}$s cancel out.

$$
\frac{1000A_{35:\pi}^{1} + 1000}{750A_{35:\pi}^{1} + 1000} = 1.005
$$

$$
(1.005)(750)A_{35:\pi}^{1} + (1.005)(1000) = 1000A_{35:\pi}^{1} + 1000
$$

$$
(1000 - (1.005)(750))A_{35:\pi}^{1} = 5
$$

$$
A_{35:\pi}^{1} = \frac{5}{1000 - 1.005(750)} = 0.020305
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 292 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

and from (i),

$$
{ } _ { 1 0 } E _ { 3 5 } = 0 . 5 7 - 0 . 0 2 0 3 0 5 = 0 . 5 4 9 6 9 5
$$

So the answer is  $500(0.020305)(0.549695) + 1000(0.549695) = \boxed{555.28}$ . (B)

13.22. We have three unknowns,  $q_x$ ,  $_{1|}q_x$ , and  $v$ . We set up equations with the three given values to solve for these.

$$
A _ {x; 2 ]} = v q _ {x} + v ^ {2} p _ {x} = 0. 9 0 3 5
$$

$$
A _ {1; 1 ]} ^ {1} = v q _ {x} = 0. 0 2 0 9
$$

$$
A _ {1; 2 ]} ^ {1} = v q _ {x} + v ^ {2} p _ {x} q _ {x + 1} = 0. 0 4 7 9
$$

$$
v ^ {2} p _ {x} = 0. 9 0 3 5 - 0. 0 2 0 9 = 0. 8 8 2 6
$$

$$
v ^ {2} p _ {x} q _ {x + 1} = 0. 0 4 7 9 - 0. 0 2 0 9 = 0. 0 2 7 0
$$

$$
q _ {x + 1} = \frac {0 . 0 2 7 0}{0 . 8 8 2 6} = 0. 0 3 0 6
$$

$$
q _ {x} = \frac {0 . 0 2 0 9}{v}
$$

$$
v ^ {2} - v ^ {2} q _ {x} = 0. 8 8 2 6
$$

$$
v ^ {2} - 0. 0 2 0 9 v - 0. 8 8 2 6 = 0
$$

$$
v = \frac {0 . 0 2 0 9 + \sqrt {0 . 0 2 0 9 ^ {2} + 4 (0 . 8 8 2 6)}}{2} = 0. 9 5
$$

$$
q _ {x} = \frac {0 . 0 2 0 9}{0 . 9 5} = 0. 0 2 2 0
$$

The EPV of a 3-year term insurance is the EPV of a 2-year term insurance plus the EPV of the third-year benefit, or

$$
A _ {1; 3 ]} ^ {1} = 0. 0 4 7 9 + 0. 9 5 ^ {3} (1 - 0. 0 2 2 0) (1 - 0. 0 3 0 6) (0. 0 3 4 5) = \boxed {0. 0 7 5 9 5}
$$

13.23. We have  $_{1|}q_x^s = (0.90)(0.20) = 0.18$  and  $_{1|}q_x^{ns} = (0.95)(0.10) = 0.095$ . Thus the probability of death in the first year from a randomly chosen individual is  $(0.25)(0.10) + (0.75)(0.05) = 0.0625$  and the probability of death in the second year from a randomly chosen individual is  $(0.25)(0.18) + (0.75)(0.095) = 0.11625$ . Discounting at  $2\%$ :

$$
\frac {0 . 0 6 2 5}{1 . 0 2} + \frac {0 . 1 1 6 2 5}{1 . 0 2 ^ {2}} = 0. 1 7 3 0 1 0
$$

Multiplying by the 10,000 death benefit, the answer is 1730.10. (C)

13.24. The second policy pays 5 more than the first policy starting at age 30 and ending at age 70, and 10 more starting at age 70. The question is ambiguous about whether the increase in benefit is continuous or not, but it doesn't matter for the difference. The difference is a whole life policy on age 30 plus a 40-year deferred whole life policy. So we need to calculate  $5A_{30} + 5_{40} A_{30}$ .

$$
5 A _ {3 0} = 5 (0. 0 7 6 9 8) = 0. 3 8 4 9 0
$$

$$
5 _ {4 0} A _ {3 0} = 5 _ {4 0} E _ {3 0} A _ {7 0}
$$

To calculate  $_{40}E_{30}$ , we break it down into  $_{20}E_{3020}E_{50}$  so that we can look it up in the Standard Ultimate Life Table.

$$
{ } _ { 4 0 } E _ { 3 0 } = { } _ { 2 0 } E _ { 3 0 } { } _ { 2 0 } E _ { 5 0 } = ( 0 . 3 7 2 5 4 ) ( 0 . 3 4 8 2 4 ) = 0 . 1 2 9 7 3
$$

$$
5 _ {4 0} A _ {3 0} = 5 (0. 1 2 9 7 3) (0. 4 2 8 1 8) = 0. 2 7 7 7 4
$$

$$
\text {Answer} = 0. 3 8 4 9 0 + 0. 2 7 7 7 4 = \boxed {0. 6 6 2 6 4}
$$

The following table shows the amounts each policy pays for deaths at each age, assuming that the increases and decreases are annual rather than continuous, in case you are interested:

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 293 -->

EXERCISE SOLUTIONS FOR LESSON 13

|  Age | First policy | Second policy | Age | First policy | Second policy | Age | First policy | Second policy  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  30 | 5 | 10 | 44 | 75 | 80 | 58 | 65 | 70  |
|  31 | 10 | 15 | 45 | 80 | 85 | 59 | 60 | 65  |
|  32 | 15 | 20 | 46 | 85 | 90 | 60 | 55 | 60  |
|  33 | 20 | 25 | 47 | 90 | 95 | 61 | 50 | 55  |
|  34 | 25 | 30 | 48 | 95 | 100 | 62 | 45 | 50  |
|  35 | 30 | 35 | 49 | 100 | 105 | 63 | 40 | 45  |
|  36 | 35 | 40 | 50 | 105 | 110 | 64 | 35 | 40  |
|  37 | 40 | 45 | 51 | 100 | 105 | 65 | 30 | 35  |
|  38 | 45 | 50 | 52 | 95 | 100 | 66 | 25 | 30  |
|  39 | 50 | 55 | 53 | 90 | 95 | 67 | 20 | 25  |
|  40 | 55 | 60 | 54 | 85 | 90 | 68 | 15 | 20  |
|  41 | 60 | 65 | 55 | 80 | 85 | 69 | 10 | 15  |
|  42 | 65 | 70 | 56 | 75 | 80 | 70+ | 10 | 20  |
|  43 | 70 | 75 | 57 | 70 | 75 |  |  |   |

13.25.

$$
A _ {4 0: \overline {{2 1 1}}} ^ {1} = A _ {4 0: \overline {{2 0 1}}} ^ {1} + v ^ {2 1} _ {2 0} p _ {4 0} q _ {6 0}
$$

We need to calculate the mortality probabilities.

$$
\begin{array}{l} { } _ { 2 0 } p _ { 4 0 } = \exp \left( - \frac { 0 . 0 0 1 ( 1 . 0 5 ^ { 6 0 } - 1 . 0 5 ^ { 4 0 } ) } { \ln 1 . 0 5 } \right) = e ^ { - 0 . 2 3 8 5 5 6 } = 0 . 7 8 7 7 6 4 \\ q _ {6 0} = 1 - \exp \left(- \frac {0 . 0 0 1 (1 . 0 5 ^ {6 1} - 1 . 0 5 ^ {6 0})}{\ln 1 . 0 5}\right) = 1 - e ^ {- 0. 0 1 9 1 4 2} = 0. 0 1 8 9 6 0 \\ 1 0 0 0 A _ {4 0: \overline {{2 1 1}}} ^ {1} = 1 2 4. 6 0 + \frac {1 0 0 0}{1 . 0 5 ^ {2 1}} (0. 7 8 7 7 6 4) (0. 0 1 8 9 6 0) = \boxed {1 2 9. 9 6} \\ \end{array}
$$

13.26. A pure endowment either pays or doesn't, so  $Z$  is a Bernoulli-type random variable, with payments of  $v^{20}$  (probability  $_{20}p_x$ ) and 0 (probability  $1 - _{20}p_x$ ). We use the Bernoulli shortcut (Subsection 3.3) for variance. We have

$$
\begin{array}{l} \mathbf {E} [ Z ] = _ {2 0} p _ {x} v ^ {2 0} \\ \operatorname {V a r} (Z) = _ {2 0} p _ {x} \left(1 - _ {2 0} p _ {x}\right) v ^ {4 0} \\ 0. 0 5 = \frac {\operatorname {V a r} (Z)}{\mathbf {E} [ Z ]} = v ^ {2 0} \left(1 - _ {2 0} p _ {x}\right) = v ^ {2 0} (0. 3 5) \\ v ^ {2 0} = \frac {1}{7} \\ v = \sqrt [ 2 0 ]{\frac {1}{7}} = 0. 9 0 7 2 8 8 \\ i = \frac {1}{v} - 1 = \boxed {0. 1 0 2 1 8 6} \quad (\mathbf {A}) \\ \end{array}
$$

13.27. From (i),  $_{15}p_x = p_x^{15}$ . Using (iii):

$$
\begin{array}{l} \operatorname {V a r} (Z) = _ {1 5} p _ {x} \left(1 - _ {1 5} p _ {x}\right) v ^ {3 0} = 0. 0 6 5 \mathbf {E} [ Z ] = 0. 0 6 5 _ {1 5} p _ {x} v ^ {1 5} \\ 1 - p _ {x} ^ {1 5} = \frac {0 . 0 6 5}{0 . 9 ^ {1 5}} = 0. 3 1 5 7 0 1 \\ p _ {x} ^ {1 5} = 0. 6 8 4 2 9 9 \\ p _ {x} = 0. 9 7 5 0 2 7 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 294 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

$$
q_x = 1 - p_x = \boxed{0.024973} \quad \text{(B)}
$$

13.28. If death occurs at the end of year 1, the present value of a benefit of 1 is $1/1.06 = 0.943396$, otherwise it is $1/1.06^2 = 0.889996$. The variance is calculated using the Bernoulli shortcut:

$$
\operatorname{Var}(Z) = 1000^2(0.98)(0.02)(0.943396 - 0.889996)^2 = \boxed{55.89}
$$

13.29. If death occurs at the end of year 1, the present value of a benefit of 1 is $1/1.06 = 0.943396$. If death occurs in year 2, it is $1/1.06^2 = 0.889996$. Otherwise it is 0.

$$
\mathbf{E}[Z] = 0.02(0.943396) + (0.98)(0.04)(0.889996) = 0.053756
$$

$$
\mathbf{E}[Z^2] = 0.02(0.943396^2) + (0.98)(0.04)(0.889996^2) = 0.048850
$$

$$
\operatorname{Var}(Z) = 1000^2(0.048850 - 0.053756^2) = \boxed{45,960}
$$

13.30. The presuperscript of 2 means everything is done at twice the force of interest:

$$
^2A_{55:\overline{101}} = ^2A_{55} - {}_10^2E_{55} \, ^2A_{65} + {}_10^2E_{55}
$$

We need ${}_10^2E_{55}$, which we can derive from the value of ${}_10E_{55}$ given in the ILT.

$$
\begin{aligned}
{}_10^2E_{55} &amp;= v^{10} \, {}_10E_{55} \\
&amp;= \frac{0.59342}{1.05^{10}} = 0.36431
\end{aligned}
$$

Now,

$$
\begin{aligned}
^2A_{55:\overline{101}} &amp;= ^2A_{55} - {}_10^2E_{55} \, ^2A_{65} + {}_10^2E_{55} \\
&amp;= 0.07483 - (0.36431)(0.15420) + 0.36431 \\
&amp;= \boxed{0.38296}
\end{aligned}
$$

13.31. From (i), $vq_x = 0.019$. From (ii) using the Bernoulli shortcut (there are only two possible values for the present value of benefits, 0 and $v$) $v^2q_x(1 - q_x) = 0.017689$. Dividing the second expression by the first,

$$
v(1 - q_x) = \frac{0.017689}{0.019} = 0.931
$$

Adding this to the expression from (i),

$$
v = 0.019 + 0.931 = 0.950
$$

So $i = 1/v - 1 = 1/0.950 - 1 = \boxed{0.052632}$. (B)

13.32. Let $Z$ be the present value.

$$
\begin{aligned}
\mathbf{E}[Z] &amp;= 18 - 0.08b_1 \\
\mathbf{E}[Z^2] &amp;= 0.10b_1^2 + (0.90)(0.20)(100 - b_1)^2 \\
&amp;= 1800 - 36b_1 + 0.28b_2^2 \\
\operatorname{Var}(Z) &amp;= 1800 - 36b_1 + 0.28b_1^2 - (18 - 0.08b_1)^2 \\
&amp;= 0.2736b_1^2 - 33.12b_1 + 1476
\end{aligned}
$$

A quadratic $ax^2 + bx + c$ is minimized at $-b/2a$. Our equation is minimized at $33.12 / (2(0.2736)) = \boxed{60.5263}$. (D)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 295 -->

EXERCISE SOLUTIONS FOR LESSON 13
273

13.33. The probability of death in the first year is 0.1; the unconditional probability of death in the second year is $p_x q_{x+1} = (0.9)(0.15) = 0.135$.

The three possible benefits, and their probabilities, are:

|  Year | Probability | Benefit  |
| --- | --- | --- |
|  1 | 0.1 | b_{1}  |
|  2 | 0.135 | 10 - b_{1}  |
|  3 | 0.765 | 20 - b_{1}  |

We calculate $\mathbf{E}[Z]$ and $\mathbf{E}[Z^2]$.

$$
\begin{array}{l}
\mathbf{E}[Z] = 0.1b_1 + 0.135(10 - b_1) + 0.765(20 - b_1) = 16.65 - 0.8b_1 \\
\mathbf{E}[Z^2] = 0.1b_1^2 + 0.135(10 - b_1)^2 + 0.765(20 - b_1)^2 \\
= 319.5 - 33.3b_1 + b_1^2 \\
\operatorname{Var}(Z) = 319.5 - 33.3b_1 + b_1^2 - (16.65 - 0.8b_1)^2 \\
= 42.2775 - 6.66b_1 + 0.36b^2 \\
\end{array}
$$

This is minimized at $6.66 / (2(0.36)) = 9\frac{1}{4}$.

13.34. Due to 0 interest, $Z$ is a Bernoulli random variable whose probability is $2q_x$. Since $2q_x(1 - 2q_x) = 0.16$, $2q_x = 0.8$. We reject $2q_x = 0.2$ since $q_x = 0.5$. Then

$$
q_x + p_x q_{x+1} = 0.8
$$

$$
q_{x+1} = \frac{0.8 - 0.5}{0.5} = \boxed{0.6} \quad (\mathbf{B})
$$

An unusual CAS question in that they provided answer choices rather than ranges.

13.35. A repeat of the last exercise, but now $2q_x(1 - 2q_x) = 0.09$ so $2q_x = 0.9$. Since $2q_x = 0.9$ and $q_x = 0.5$,

$$
p_x q_{x+1} = 0.9 - 0.5 = 0.4
$$

$$
q_{x+1} = \frac{0.4}{0.5} = \boxed{0.8} \quad (\mathbf{D})
$$

13.36. There are three possibilities: death in the first year, death in the second year, and death thereafter. The payment for death thereafter is 0, so we can ignore it when calculating first and second moments. The probability of death in the first year is

$$
q_{[60]} = 1 - \frac{77,200}{78,900} = 0.021546,
$$

and the probability of death in the second year is

$$
1 / q_{[60]} = \frac{77,200 - 75,100}{78,900} = 0.026616.
$$

The present value of the payment for death in the first year is $10 / 1.05 = 9.52381$ and the present value of the payment for death in the second year is $10 / 1.05^2 = 9.07030$. Therefore the moments are:

$$
\mathbf{E}[Z] = 0.021546(9.52381) + 0.026616(9.07030) = 0.44662
$$

$$
\mathbf{E}[Z^2] = 0.021546(9.52381^2) + 0.026616(9.07030^2) = 4.1440
$$

$$
\operatorname{Var}(Z) = 4.1440 - 0.44662^2 = \boxed{3.9445} \quad (\mathbf{D})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 296 -->

13. INSURANCE: ANNUAL AND 1/mTHLY-MOMENTS

13.37. Use the conditional variance formula, equation (4.1) on page 62. Let  $N$  be the random variable for the number of friends buying a policy.  $N$  is binomial with parameters 10 and 0.1, so  $\mathbf{E}[N] = 1$  and  $\operatorname{Var}(N) = 10(0.1)(0.9) = 0.9$ . Then

$$
\operatorname {V a r} (S) = \mathbf {E} [ \operatorname {V a r} (S \mid N) ] + \operatorname {V a r} (\mathbf {E} [ S \mid N])
$$

$$
\mathbf {E} [ S \mid N ] = 1 0 0 0 N A _ {2 2} = 5 3. 7 8 N
$$

$$
\operatorname {V a r} (\mathbf {E} [ S \mid N ]) = 5 3. 7 8 ^ {2} (0. 9) = 2, 6 0 3. 0 6
$$

The variance of  $S$  given  $N$  is  $N$  times the variance of one policy, since the future lifetimes are independent: the variance of the sum of  $N$  independent identical random variables is  $N$  times the variance of one of them.

$$
\operatorname {V a r} (S \mid N) = N \left(1 0 0 0 ^ {2} \left(^ {2} A _ {2 2}\right) - \left(1 0 0 0 A _ {2 2}\right) ^ {2}\right) = (6, 5 2 0 - 5 3. 7 8 ^ {2}) N = 3, 6 2 7. 7 1 N
$$

$$
\mathbf {E} [ \operatorname {V a r} (S \mid N) ] = 3, 6 2 7. 7 1 \mathbf {E} [ N ] = 3, 6 7 2. 7 1 (1) = 3, 6 7 2. 7 1
$$

Therefore, the variance of  $S$  is

$$
\operatorname {V a r} (S) = 2, 6 0 3. 0 6 + 3, 6 7 2. 7 1 = \boxed {6, 2 3 0. 7 7}
$$

13.38. They give you the interest rate in a weird manner, by telling you the lowest premium such that there is no chance of a loss. Since the present value of the death benefit for death in the first year is  $v$ , it follows that  $v = 0.95$ . The moments of  $Z$  are:

$$
\begin{array}{l} \mathbf {E} [ Z ] = q _ {x} (0. 9 5) + p _ {x} q _ {x + 1} \left(0. 9 5 ^ {2}\right) + _ {2} p _ {x} (0) \\ = 0. 2 5 (0. 9 5) + 0. 1 5 (0. 9 0 2 5) = 0. 3 7 2 8 7 5 \\ \end{array}
$$

$$
\mathbf {E} [ Z ^ {2} ] = 0. 2 5 (0. 9 5 ^ {2}) + 0. 1 5 (0. 9 0 2 5 ^ {2}) = 0. 3 4 7 8 0 1
$$

$$
\operatorname {V a r} (Z) = 0. 3 4 7 8 0 1 - 0. 3 7 2 8 7 5 ^ {2} = \boxed {0. 2 0 8 8} \quad (\mathbf {D})
$$

13.39. The following table calculates all possible benefits and probabilities. Note that  $q_{x} = 0.02$ ,  $_{1|}q_{x} = (0.98)(0.04) = 0.0392$ , and  $_{2|}q_{x} = (0.98)(0.96)(0.06) = 0.056648$ .

|  k | Probability | bk+1vk+1 | (bk+1vk+1)2  |
| --- | --- | --- | --- |
|  0 | 0.02 | 283.0189 | 80,099.68  |
|  1 | 0.0392 | 311.4988 | 97,031.47  |
|  2 | 0.056448 | 335.8477 | 112,793.69  |

$$
\mathbf {E} [ Z ] = 0. 0 2 (2 8 3. 0 1 8 9) + 0. 0 3 9 2 (3 1 1. 4 9 8 8) + 0. 0 5 6 4 4 8 (3 3 5. 8 4 7 7) = 3 6. 8 2 9
$$

$$
\mathbf {E} [ Z ^ {2} ] = 0. 0 2 (8 0, 0 9 9. 6 8) + 0. 0 3 9 2 (9 7, 0 3 1. 4 7) + 0. 0 5 6 4 4 8 (1 1 2, 7 9 3. 6 9) = 1 1, 7 7 2. 6 1
$$

$$
\operatorname {V a r} (Z) = 1 1, 7 7 2. 6 1 - 3 6. 8 2 9 ^ {2} = \boxed {1 0, 4 1 6. 2 3} \quad (\mathbf {C})
$$

13.40. Let  $Z$  be the present value random variable for insurance of 1 for the combined group,  $Z^{\mathrm{SM}}$  the present value random variable for insurance of 1 for smokers,  $Z^{\mathrm{NS}}$  the present value random variable for insurance of 1 for non-smokers. Since we don't know exactly how many smokers and non-smokers there are in this group, mortality has a mixture distribution. Moments for a mixture (each individual has a  $20\%$  probability of being a smoker and  $80\%$  of being a non-smoker) are calculated using the proportions of the mixture, even though the variance of a mixture is not the weighted sum of the individual variances.

$$
\begin{array}{l} \mathbf {E} [ Z ^ {\mathrm {N S}} ] = \frac {0 . 0 1}{1 . 0 6} + \frac {(0 . 9 9) (0 . 0 2)}{1 . 0 6 ^ {2}} = 0. 0 2 7 0 5 5 9 \\ \mathbf {E} \left[ \left(Z ^ {\mathrm {N S}}\right) ^ {2} \right] = \frac {0 . 0 1}{1 . 0 6 ^ {2}} + \frac {(0 . 9 9) (0 . 0 2)}{1 . 0 6 ^ {4}} = 0. 0 2 4 5 8 3 4 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 297 -->

EXERCISE SOLUTIONS FOR LESSON 13
275

$$
\mathbf{E}[Z^{\mathrm{SM}}] = \frac{0.02}{1.06} + \frac{(0.98)(0.03)}{1.06^2} = 0.0450338
$$

$$
\mathbf{E}[(Z^{\mathrm{SM}})^2] = \frac{0.02}{1.06^2} + \frac{(0.98)(0.03)}{1.06^4} = 0.0410875
$$

$$
\mathbf{E}[Z] = 0.8(0.0270559) + 0.2(0.0450338) = 0.0306515
$$

$$
\mathbf{E}[Z^2] = 0.8(0.0245834) + 0.2(0.0410875) = 0.0278842
$$

$$
\operatorname{Var}(Z) = 0.0278842 - 0.0306515^2 = 0.02694472
$$

For 1000 of insurance on 100 lives, the mean is $(100)(1000)(0.0306515) = 3065.15$ and the variance is

$$
(100)(1000^2)(0.02694472) = 2,694,472.
$$

The fund needed is

$$
3065.148 + 1.645\sqrt{2,694,472} = \boxed{5765.39}.
$$

13.41. According to the Standard Ultimate Life Table, $A_{65} = 0.35477$ and $^2A_{65} = 0.15420$. Therefore, the variance of an insurance of 1 is

$$
0.15420 - 0.35477^2 = 0.028338
$$

For 1000 lives and insurance of 10, the mean is $(1000)(10)(0.35477) = 3547.7$ and the variance is

$$
(1000)(10^2)(0.028338) = 2833.8.
$$

The $80^{\mathrm{th}}$ percentile of a standard normal distribution is 0.842. Therefore, the required fund is

$$
3547.7 + 0.842\sqrt{2833.8} = \boxed{3593}
$$

13.42. The unconditional mortality probabilities are:

$$
t|_{0.25}q_x = t p_x 0.25q_{x+t} = 1.02^{-t}(1 - 1.02^{-0.25}) = (1.02^{-t})u
$$

where $u = 0.004938$. From basic principles,

$$
\begin{array}{l}
A_x^{(4)} = \sum_{k=0}^{\infty} 0.25k|0.25q_x v^{0.25(k+1)} \\
= 1.06^{-0.25}u \sum_{k=0}^{\infty}(1.02^{-0.25k})(1.06^{-0.25k})
\end{array}
$$

which is a geometric series. Let $r = \left((1.02)(1.06)\right)^{-0.25} = 0.980671$.

$$
A_x^{(4)} = \frac{u(1.06^{-0.25})}{1-r} = \boxed{0.2518}
$$

We could have also calculated this by adapting the $q/(q+i)$ formula to use quarterly interest $i^{(4)}/4 = 1.06^{0.25} - 1 = 0.014674$ instead of $i$ and quarterly mortality $1 - 1.02^{-0.25} = 0.004938$ instead of $q$.

13.43. Since the probability of death in each quarter year is 0.005, we can factor out 0.005:

$$
A_{65:\Pi}^{(4)} = 0.005(0.95^{0.25} + 0.95^{0.5} + 0.95^{0.75} + 0.95) = \boxed{0.01937}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 298 -->

13. INSURANCE: ANNUAL AND 1/mTHLY—MOMENTS

13.44. We'll need to calculate mortality rates at the end of $1/2$ year and 1 year. We'll use formula (8.2).

$$
{}_{0.5}p_{66} = \exp \left(- \frac{0.0001(1.07^{66})(1.07^{0.5} - 1)}{\ln c}\right) = 0.995587
$$

$$
p_{66} = \exp \left(- \frac{0.0001(1.07^{66})(1.07 - 1)}{\ln c}\right) = 0.991043
$$

The expected present value of the insurance is

$$
10,000 \left( \frac{1 - 0.995587}{1.06^{0.5}} + \frac{0.995587 - 0.991043}{1.06} \right) = \boxed{85.7286}
$$

13.45. The expected present value of the insurance is

$$
v^{1/2}_{1/2}q_{66.2} + v_{1/2|1/2}q_{66.2}
$$

Using formula (11.3),

$$
{}_{1/2}q_{66.2} = \frac{0.5q_{66}}{1 - 0.2q_{66}} = \frac{0.03}{0.988} = 0.03036
$$

$$
{}_{0.8}p_{66.2} = 1 - \frac{0.048}{0.988} = 0.95142
$$

$$
p_{66.2} = {}_{0.8}p_{66.2} \cdot {}_{0.2}p_{67} = (0.95142)(1 - 0.2(0.08)) = 0.93619
$$

$$
{}_{1/2|1/2}q_{66.2} = {}_{0.5}p_{66.2} - p_{66.2} = (1 - 0.03036) - 0.93619 = 0.03344
$$

The expected present value of the insurance is

$$
10,000 A_{(2)}_{66.2: \overline{1}1}^{(2)} = 10,000 \left( \frac{0.03036}{1.07^{0.5}} + \frac{0.03344}{1.07} \right) = \boxed{606.08}
$$

13.46. The single net premium for one policy is

$$
1000 v q_{30} + 500 v^{2} p_{30} q_{31} = \frac{1000(0.000315)}{1.05} + \frac{500(0.000327)(1 - 0.000315)}{1.05^{2}} = 0.448253
$$

The expected size of the fund at the end of two years with this premium is zero, by the definition of the single net premium; the single net premium is the expected present value of the benefits. The actual size of the fund is obtained by recursion. Let $F_{t}$ be the fund at time $t$.

$$
F_{1} = 448.253(1.07) - 1000 = -520.370
$$

$$
F_{2} = -520.370(1.069) - 500 = -1056.275
$$

The excess of expected over actual is $\boxed{1056.275}$.

13.47. Actual present value of losses in millions are $\frac{3}{1.1} + \frac{5}{1.1^2} = 6.8595$. The conditional-on-survival-to-3 probability of failure in one year is $q_{3} = 0.30 / 0.60 = 0.5$ and the conditional-on-survival-to-3 probability of failure in two years is $\frac{1}{1} q_{3} = (0.30 - 0.10) / 0.60 = 1/3$, so expected present value of losses in millions are $10\left(\frac{0.5}{1.1} + \frac{1/3}{1.1^2}\right) = 7.3003$. The ratio is $6.8595 / 7.3003 = \boxed{0.9396}$. (A)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 299 -->

QUIZ SOLUTIONS FOR LESSON 13
277

13.48. We'll need $q_{50}$ and ${}_{1|}q_{50}$.

$$
\begin{array}{l}
p_{50} = \exp \left(- B c^{50} \left(\frac{c - 1}{\ln c}\right)\right) = \exp \left(- 0.000005 (1.2^{50}) \left(\frac{0.2}{\ln 1.2}\right)\right) = 0.9513110 \\
{}_{2}p_{50} = \exp \left(- 0.000005 (1.2^{50}) \left(\frac{1.2^2 - 1}{\ln 1.2}\right)\right) = 0.8960032 \\
q_{50} = 1 - 0.9513110 = 0.048689 \\
{}_{1|}q_{50} = 0.9513110 - 0.8960032 = 0.055308 \\
A_{50,21}^{1} = v q_{50} + v^{2} {}_{1|} q_{50} = \frac{0.048689}{1.03} + \frac{0.055308}{1.03^2} = \boxed{0.099404} \quad \text{(E)}
\end{array}
$$

## Quiz Solutions

13-1. ${}_{1|}A_{[70],21}^{1}$.

13-2. The formula is

$$
{}^2A_{45,51}^{1} = {}^2A_{45} - {}^2E_{45}^{2} A_{50}
$$

While ${}^2E_{45}$ is not provided in the Standard Ultimate Mortality Table, it can be calculated as $v^{5} {}_{5}E_{45}$.

$$
\begin{array}{l}
{}^2E_{45} = \frac{0.77991}{1.05^5} = 0.61108 \\
{}^2A_{45,51}^{1} = 0.03463 - (0.61108)(0.05108) = 0.003416
\end{array}
$$

For a benefit amount of 1000, we multiply by $1000^2$, so the answer is $\boxed{3,416}$.

![img-2.jpeg](_assets/Lesson 13 - Insurance - Annual and 1-mthly—Moments/p299-i0-img-2.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 300 -->

^{}[]
