<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 17 Insurance: Recursive Formulas, Varying Insurance -->



<!-- page 371 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 17

# Insurance: Recursive Formulas, Varying Insurance

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 4.4.4, 4.6

## 17.1 Recursive formulas

Expected present values of insurance on $(x)$ can be related to expected present values of insurance on $(x + 1)$ in a straightforward manner. This enables building insurance function tables recursively by starting at the end of the table and working backwards. You should not memorize these formulas by rote. You should understand them and be able to reconstruct them.

We will write formulas only for insurance payable at the end of the year of death. The reason we use such insurances is they can be calculated for integral $x$ using life tables, and recursive formulas allow you to build insurance tables from life tables by starting with the end of the table, and working backwards. Similar formulas can be written for $1/m$thly insurances $A^{(m)}$. Also, by barring the $A$'s in the formulas and replacing the summand $vq_{x}$ with $\tilde{A}_{\pm:11}^{1}$, these formulas can be converted into formulas for insurance payable at the moment of death. However, it is rare if ever that exam questions deal with recursions of insurances payable at the moment of death.

**Whole life insurance** Whole life on $(x)$ can be split into 1-year term insurance on $(x)$ plus 1-year deferred whole life on $(x)$. In other words

$$
A _ {x} = v q _ {x} + v p _ {x} A _ {x + 1} \tag {17.1}
$$

The recursion at the end of the table for $x + 1 = \omega$ will have $q_{\omega - 1} = 1$, $p_{\omega - 1} = 0$, so formula (17.1) becomes

$$
A _ {\omega - 1} = (v) (1) + (v) (0) A _ {\omega} = v
$$

**Endowment insurance** An $n$-year endowment insurance on $(x)$ can be split into 1-year term insurance on $(x)$ plus 1-year deferred $n - 1$-year endowment insurance on $(x)$. In other words

$$
A _ {x: m} = v q _ {x} + v p _ {x} A _ {x + 1: n - 1} \tag {17.2}
$$

At age $x + n - 1$, the recursion will be

$$
A _ {x + n - 1: \overline {{1 1}}} = v q _ {x + n - 1} + v p _ {x + n - 1} = v
$$

since a payment will definitely be made at the end of the year.

**Term life insurance** An $n$-year term insurance on $(x)$ can be split into 1-year term insurance on $(x)$ plus 1-year deferred $n - 1$-year term insurance on $(x)$. In other words

$$
A _ {\pm : \overline {{m}}} ^ {1} = v q _ {x} + v p _ {x} A _ {x + 1: \overline {{n - 1}}} ^ {1} \tag {17.3}
$$

The recursion at age $x + n - 1$ will have $A_{x + n - 1: \overline{1}1}^{1} = vq_{x + n - 1}$, because $A_{x + n: \overline{0}1} = 0$.



<!-- page 372 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

Deferred whole life insurance An $n$-year deferred whole life insurance on $(x)$ can be expressed as a 1-year deferred $n - 1$-year deferred whole life insurance, or

$$
{}_n|A_x = v p_x {}_{n-1|} A_{x+1} \tag{17.4}
$$

At the end of the deferral period, ${}_{\text{@}}A_{x+n} = A_{x+n}$.

Note Although the recursive formulas are for expected values, they may be generalized. The recursive formulas are derived using the double expectation law. For example, for a whole life insurance, we can condition the benefit upon whether death occurs within one year or not. Let $Z$ be the whole life insurance random variable. Let $I$ be the condition of whether death occurs in one year, or $T_x \leq 1$. Then

$$
\begin{array}{l}
\mathbf{E}[Z] = \mathbf{E}[\mathbf{E}[Z \mid I]] \\
= \Pr(T_x \leq 1) \mathbf{E}[Z \mid T_x \leq 1] + \Pr(T_x > 1) \mathbf{E}[Z \mid T_x > 1] \\
= q_x(v) + p_x(v A_{x+1})
\end{array}
$$

This can be generalized to higher moments of $Z_x$, and the conditional variance formula may be used to derive relationships between variances. The generalization to higher moments may not be that interesting for insurances, where usually higher moments are first moments at multiples of the force of interest, but may be more interesting for annuities, which we'll learn about later.

EXAMPLE 17A You are given:

i) $Z_1$ is the present value random variable for a 10-year term insurance of 1 on (80) payable at the end of the year of death.
ii) $Z_2$ is the present value random variable for a 9-year term insurance of 1 on (81) payable at the end of the year of death.
iii) $q_{80} = 0.1$
iv) $i = 0.04$
v) $\mathbf{E}[Z_1] = 0.5$
vi) $\operatorname{Var}(Z_1) = 0.2$

Calculate $\operatorname{Var}(Z_2)$.

SOLUTION: All the recursion formulas apply equally well when the force of interest is doubled, so we can use them to get second moments as well as first moments, and then to get variances. So let's first get ${}^2A_{80:\overline{101}}^1$.

$$
{}^2A_{80:\overline{101}}^1 = \operatorname{Var}(Z_1) + \mathbf{E}[Z_1]^2 = 0.2 + 0.5^2 = 0.45
$$

Now let's use recursion to get first and second moments of $Z_2$.

$$
\begin{array}{l}
A_{80:\overline{101}}^1 = v q_{80} + v p_{80} A_{81:\overline{91}}^1 \\
0.5 = \frac{0.1}{1.04} + \frac{0.9 A_{81:\overline{91}}^1}{1.04} \\
A_{81:\overline{91}}^1 = \frac{0.42}{0.9} = 0.46667 \\
{}^2A_{80:\overline{101}}^1 = v^2 q_{80} + v^2 p_{80} {}^2A_{81:\overline{91}}^1 \\
0.45 = \frac{0.1}{1.04^2} + \frac{0.9 (^2A_{81:\overline{91}}^1)}{1.04^2} \\
{}^2A_{81:\overline{91}}^1 = \frac{(0.45)(1.04^2) - 0.1}{0.9} = \frac{0.38672}{0.9} = 0.42969 \\
\operatorname{Var}(Z_2) = 0.42969 - 0.46667^2 = \boxed{0.21191}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 373 -->

17.1. RECURSIVE FORMULAS

The recursive equations can be applied multiple times. Applying the whole life recursive equation twice yields

$$
A _ {x} = v q _ {x} + v ^ {2} p _ {x} q _ {x + 1} + v ^ {2} _ {2} p _ {x} A _ {x + 2}
$$

As with recursive formulas for life expectancy, the recursive formulas for insurance allow you to modify an insurance for a short-term change in interest rate or mortality assumption.

EXAMPLE 17B For a whole life insurance on Jane (age 35), you are given:

i) A benefit of 10,000 is payable at the end of the year of death.
ii) Jane's mortality follows the Standard Ultimate Life Table, except that her mortality rate is one-half of the Model's rate at ages 35 and 36.
iii) An interest rate of $5\%$ is used to value the policy.

Calculate the net single premium for the insurance.

SOLUTION: The recursive formula, applied twice, is

$$
A _ {3 5} = v q _ {3 5} + v ^ {2} p _ {3 5} q _ {3 6} + v ^ {2} _ {2} p _ {3 5} A _ {3 7}
$$

Substitute the values from the Standard Ultimate Life Table, with halved mortality at 35 and 36.

$$
\begin{array}{l}
q _ {3 5} = 0.5(0.00039) = 0.000195 \\
q _ {3 6} = 0.5(0.00041) = 0.000205 \\
{ } _ { 2 } p _ { 3 5 } = ( 1 - 0.000195 ) ( 1 - 0.000205 ) = 0.999600 \\
A _ {3 5} = \frac {0.000195}{1.05} + \frac {(1 - 0.000195) (0.000205)}{1.05 ^ {2}} + \frac {(0.999600) (0.10569)}{1.05 ^ {2}} \\
= 0.096197 \\
\end{array}
$$

The net single premium is 961.97.

![img-0.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p373-i0-img-0.jpeg)

Quiz 17-1 A life table has the following values:

$$
A _ {5 0} = 0.12970
$$

$$
A _ {5 1} = 0.13032
$$

$$
q _ {5 0} = 0.006
$$

Determine the effective annual interest rate used to build this table.

Recursion can be used for lengths of time greater than 1. A whole life insurance is equal to an $n$-year term insurance plus an $n$-year deferred insurance, no matter what $n$ is.

EXAMPLE 17C You are given

i) $A_{85} - A_{65} = 0.15$
ii) $A_{65 - \overline{50}} = 0.7$
iii) $A_{65 - 200} = 0.5$

Determine $A_{65}$

SOLUTION: Split $A_{65}$ into 20-year term and deferred insurances.

$$
\begin{array}{l}
A _ {6 5} = A _ {6 5 - \overline{50}} ^ {\frac {1}{2}} + _ {2 0} E _ {6 5} A _ {8 5} \\
= A _ {6 5 - \overline{50}} - _ {2 0} E _ {6 5} + _ {2 0} E _ {6 5} (A _ {6 5} + 0.15) \\
= 0.7 + _ {2 0} E _ {6 5} (- 0.85 + A _ {6 5}) \\
= 0.7 + 0.5 (- 0.85 + A _ {6 5}) \\
\end{array}
$$

$$
\begin{array}{l}
0.5 A _ {6 5} = 0.275 \\
A _ {6 5} = \boxed{0.55} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 374 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

# 17.2 Varying insurance

An insurance may pay a benefit that increases geometrically.

**EXAMPLE 17D** For a 20-year term insurance on a life currently age 40:

i) $q_{40+k} = 0.01, k \geq 0$
ii) For $0 \leq k < 20$ an integer, if death occurs in the interval $(k, k + 1]$, the benefit is $1.03^k$.
iii) The benefit is paid at the end of the year of death.
iv) $i = 0.06$

Calculate the expected present value of the insurance.

**SOLUTION**: The EPV of the insurance, which we'll call $A$, is

$$
A = \sum_{k=0}^{19} b_k v^{k+1} \cdot {}_k|q_{40}
$$

In this expression, ${}_k|q_{40} = {}_k p_{40} q_{40+k} = 0.99^k(0.01)$. The benefit $b_k$ is 1 in the first year, 1.03 in the second year, and so on. Thus

$$
\begin{aligned}
A &amp;= \sum_{k=0}^{19} \frac{1.03^k}{1.06^{k+1}} (0.99^k)(0.01) \\
&amp;= \frac{0.01}{1.06} \sum_{k=0}^{19} \left( \frac{(0.99)(1.03)}{1.06} \right)^k \\
&amp;= \frac{0.01}{1.06} \sum_{k=0}^{19} 0.961981^k \\
&amp;= \left( \frac{0.01}{1.06} \right) \left( \frac{1 - 0.961981^{20}}{1 - 0.961981} \right) = \boxed{0.133844}
\end{aligned}
$$

Another possibility is that the insurance benefit increases in a linear pattern: 1 if death occurs in the first year, 2 if death occurs in the second year, and so on. The expected present value of an insurance which pays $n$ at the moment of death if death occurs during the $n^{\text{th}}$ year is denoted by $(I\bar{A})_x$, with the usual additional decorations for term insurance, deferred insurance, and endowment insurances. The pure endowment in the endowment insurance $(I\bar{A})_{x:\text{ff}1}$ pays $n$. The deferred insurance is for 1 in the first year after the deferral period, and increases annually thereafter. To write the actuarial present value of an increasing insurance paying at the end of the year of death, remove the bar from the $A$ in the corresponding moment-of-death symbol.

A real-life application of increasing insurance is an insurance which refunds annual premiums without interest.

An $n$-year decreasing insurance (which must be term, since it eventually is zero) pays $n$ in the first year, $n - 1$ in the second year, and so on, and its expected present value is denoted by $(D\bar{A})_{\pm 1\mathrm{ff}1}^1$ if payable at the moment of death. For the discrete case, a decreasing endowment insurance is also possible but would be weird, since it would pay 1 if the life survived $n$ years. Actuarial Mathematics for Life Contingent Risks, does not define the $(DA)$ symbol with its subscripts.

If the benefit increases or decreases continuously, so that it pays $t$ (if increasing) or $n - t$ (if decreasing) if death occurs at time $t$, the symbol for its expected present value has a bar over the $I$ or $D$. Note that $(\bar{I}\bar{A})_x < (I\bar{A})_x$, since the benefit under the latter is the benefit under the former rounded up to the next integer. A real-life application of continuously decreasing insurance is a warranty which pays a pro-rata proportion of the value of the item you bought, rather than the full value.

It is also possible to have an insurance increasing $1/m$ each period, which would be denoted by $I^{(m)}$ followed by the appropriate insurance symbol.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 375 -->

17.2. VARYING INSURANCE

EXAMPLE 17E An insurance coverage pays a benefit of $t$ at the moment of death if death occurs at time $t$. You are given

i) $\mu = 0.02$
ii) $\delta = 0.05$
iii) $Z$ is the present value random variable for the insurance.

Calculate $\mathbf{E}[Z]$ and $\operatorname{Var}(Z)$.

SOLUTION: The moments are

$$
\mathbf{E}[Z] = \int_{0}^{\infty} t e^{-0.07t} (0.02) \, dt
$$

$$
\mathbf{E}[Z^2] = \int_{0}^{\infty} t^2 e^{-0.12t} (0.02) \, dt
$$

These formulas may be derived by integration by parts:

$$
\int_{0}^{\infty} t e^{-ct} \, dt = \frac{1}{c^2} \tag{17.5}
$$

$$
\int_{0}^{\infty} t^2 e^{-ct} \, dt = \frac{2}{c^3} \tag{17.6}
$$

Using these formula, the first integral is $0.02 / 0.07^2$.

$$
\mathbf{E}[Z] = \frac{0.02}{0.07^2} = \boxed{\frac{200}{49}}.
$$

Similarly, the second integral is $0.02(2) / 0.12^3$.

$$
\mathbf{E}[Z^2] = \frac{2(0.02)}{0.12^3} = \frac{40000}{1728}
$$

The variance is

$$
\frac{40000}{1728} - \left(\frac{200}{49}\right)^2 = \boxed{6,488423}
$$

Based on this example, the general formula for the expected present value of a continuously increasing whole life insurance under constant force of mortality is

$$
(\bar{I}\bar{A})_x = \frac{\mu}{(\mu + \delta)^2} \tag{17.7}
$$

and if $Z$ is the present value random variable, then

$$
\mathbf{E}[Z^2] = \frac{2\mu}{(\mu + 2\delta)^3} \tag{17.8}
$$

Notice that combining an increasing and a decreasing insurance results in a level insurance. Here are some relationships:

$$
(\bar{I}\bar{A})_{\pm;\pi} + (\bar{D}\bar{A})_{\pm;\pi} = n\bar{A}_{\pm;\pi} \tag{17.9}
$$

$$
(I\bar{A})_{\pm;\pi} + (D\bar{A})_{\pm;\pi}^{\prime} = (n + 1)\bar{A}_{\pm;\pi}^{\prime} \tag{17.10}
$$

$$
(IA)_{\pm;\pi}^{\ddagger} + (DA)_{\pm;\pi}^{\ddagger} = (n + 1)A_{\pm;\pi}^{\ddagger} \tag{17.11}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 376 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

![img-1.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p376-i0-img-1.jpeg)
(a)  $(\bar{I}\bar{A})_{k = 5}^{1} + (\bar{D}\bar{A})_{k = 5}^{1} = 5\bar{A}_{k = 5}^{1}$

![img-2.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p376-i1-img-2.jpeg)
(b)  $(IA)_{k = 5}^{1} + (DA)_{k = 5}^{1} = 6A_{k = 5}^{1}$

![img-3.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p376-i2-img-3.jpeg)
Figure 17.1: Relationships between increasing and decreasing insurances
(a) Increasing insurance as sum of deferred 1-year term insurances
Figure 17.2: Decomposition of increasing insurance into term insurances

![img-4.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p376-i3-img-4.jpeg)
(b) Increasing insurance as sum of deferred term insurances of 1

To help you understand these equations, see Figure 17.1a for a graphic representation of equation (17.9), and Figure 17.1b for a graphic representation of equation (17.11). In each of these graphs, the horizontal axis is time and the vertical axis is the amount of insurance. While Figure 17.1b deals with unbarred  $A$ 's, it works equally well for barred  $A$ 's, as in equation (17.10).

Thus, you may be able to calculate the expected present value of a decreasing insurance if you already know the expected present value of an increasing insurance.

There are other relationships as well. We can split an increasing term insurance vertically into a series of deferred one-year term insurances of varying amounts, or horizontally into a series of deferred term insurances of 1, as shown in Figure 17.2. From Figure 17.2a, we see the formula

$$
(I A) _ {k = 1 1} ^ {1} = \sum_ {k = 1} ^ {n} k _ {k - 1 |} A _ {k = 1 1} ^ {1}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 377 -->

17.2. VARYING INSURANCE

From Figure 17.2b, we see the formula

$$
(I A) _ {k: \pi 1} ^ {1} = \sum_ {k = 1} ^ {n} k - 1 | A _ {\frac {1}{k : n - k + 1}} ^ {1}
$$

Figure 17.2a doesn't directly provide a recursive formula in terms of insurances and increasing insurances, but Figure 17.2b does. The upper area is an increasing insurance starting one year later, and the lower area is a level insurance. This works even when the increasing insurance is whole life rather than term. The recursive formula is

$$
(I A) _ {k: \pi 1} ^ {1} = A _ {k: \pi 1} ^ {1} + v p _ {x} (I A) _ {x + 1: \overline {{n - 1}}} ^ {1} \tag {17.12}
$$

$A_{k:\pi 1}^{1}$ can be further broken down in terms of $A_{x + 1:\overline{n - 1}}^{1}$ using the recursive formula for term insurance.

Even though Figure 17.2a doesn't provide a recursive formula with standard IAN symbols, we can state a formula which is useful for questions in which you need to modify something in the first year. Namely, consider an insurance paying 2 in year 2, 3 in year 3, etc.; in other words, skipping the first year. While there is no symbol for its expected present value, it can be written as $(IA)_{x+1:\overline{n-1}}^{1} + A_{x+1:\overline{n-1}}^{1}$. Then an increasing insurance equals a one-year term insurance plus the deferred value of the insurance we just talked about:

$$
(I A) _ {k: \pi 1} ^ {1} = A _ {k: \pi 1} ^ {1} + v p _ {x} \left((I A) _ {x + 1: \overline {{n - 1}}} ^ {1} + A _ {x + 1: \overline {{n - 1}}} ^ {1}\right)
$$

While this is the same as equation (17.12), the idea is to treat the last two summands as a piece and not to split them up. Although there is no standard symbol for the sum, I will call it (IAA):

$$
(I A A) _ {k: \pi 1} ^ {1} = (I A) _ {k: \pi 1} ^ {1} + A _ {k: \pi 1} ^ {1}
$$

and the recursive formula is

$$
(I A) _ {k: \pi 1} ^ {1} = A _ {k: \pi 1} ^ {1} + v p _ {x} (I A A) _ {x + 1: \overline {{n - 1}}} ^ {1} \tag {17.13}
$$

Example 17F You are given that at $4\%$ effective annual interest, $(IA)_{60} = 14$. You are also given that $q_{60} = 0.01$.

Calculate the revised value of $(IA)_{60}$ if $q_{60}$ is changed to 0.05.

Solution: Before revision, a one-year term insurance has expected present value $vq_{x} = 0.01 / 1.04$. So we have

$$
\begin{array}{l}
14 = \frac{0.01 + 0.99(IAA)_{61}}{1.04} \\
(IAA)_{61} = \frac{1.04(14) - 0.01}{0.99} \\
= \frac{14.55}{0.99} \\
\end{array}
$$

The point is that $(IAA)_{61}$ does not change as a result of the change to $q_{60}$.

We'll use primes for the function with the modified mortality rate. Then

$$
\begin{array}{l}
(I A) _ {60} ^ {\prime} = \frac{0.05 + 0.95(IAA)_{61}}{1.04} \\
= \frac{0.05 + (95/99)(14.55)}{1.04} = \boxed{13.473} \\
\end{array}
$$

Similar recursive formulas can be derived for decreasing insurances. Figure 17.3a shows the split vertically into a series of varying one-year term insurances. Here we get a recursive equation by removing the dotted lines. The area to the right is a decreasing insurance for one year less, and the area to the left is a one-year term insurance, so

$$
(DA) _ {k: \pi 1} ^ {1} = n A _ {k: \pi 1} ^ {1} + v p _ {x} (DA) _ {x + 1: \overline {n - 1}} ^ {1} \tag {17.14}
$$

In Figure 17.3b, the decreasing insurance is expressed as a sum of term insurances of varying durations. Removing the dotted lines gets a useful formula, although not quite a recursion moving ahead by ages. The area on the bottom is an $n$-year term life insurance, and the area on the top is an immediate decreasing term insurance for $n - 1$ years:

$$
(DA) _ {k: \pi 1} ^ {1} = A _ {k: \pi 1} ^ {1} + (DA) _ {k: \overline {n - 1}} ^ {1} \tag {17.15}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 378 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

![img-5.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p378-i0-img-5.jpeg)
(a) Decreasing insurance as sum of deferred 1-year term insurances

![img-6.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p378-i1-img-6.jpeg)
(b) Decreasing insurance as sum of term insurances of 1

![img-7.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p378-i2-img-7.jpeg)
Figure 17.3: Decomposition of decreasing insurance into term insurances
Figure 17.4: Decomposition of  $(IA)_{40}$  in example 17G

EXAMPLE 17G You are given:

i)  $(IA)_{40} = 6.4$
ii)  $(IA)_{50} = 4.5$
iii)  $A_{40:\overline{101}} = 0.6$
iv)  $(IA)_{40:\overline{101}}^2 = 2.5$

Calculate  $A_{50}$

SOLUTION: This is a slightly different twist of the above formulas. As we see in Figure 17.4, we can decompose the increasing insurance at (40) into an increasing 10 year term insurance, an increasing insurance at (50), and 10 units of whole life insurance at (50). With discounting:

$$
\begin{array}{l} (I A) _ {4 0} = (I A) _ {4 0: \overline {{1 0 1}}} ^ {1} + A _ {4 0: \overline {{1 0 1}}} ^ {1} ((I A) _ {5 0} + 1 0 A _ {5 0}) \\ 6. 4 = 2. 5 + 0. 6 (4. 5 + 1 0 A _ {5 0}) \\ 6. 4 - 2. 5 - 2. 7 = 6 A _ {5 0} \\ A _ {5 0} = \boxed {0. 2} \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 379 -->

17.2. VARYING INSURANCE

Table 17.1: Summary of Formulas in this Lesson

|  Recursive Formulas  |   |   |
| --- | --- | --- |
|   | Ax= vqx+ vpx Ax+1 | (17.1)  |
|   | Ax= vqx+ v2px qx+1 + v22px Ax+2 |   |
|   | Ax:m= vqx+ vpx Ax+1:n-1 | (17.2)  |
|   | A1:m= vqx+ vpx A1:n-1 | (17.3)  |
|   | n|Ax= vpxn-1|Ax+1 | (17.4)  |
|   | Ax:1m= vpx Ax+1:n-1 |   |
|  Increasing and Decreasing Insurance  |   |   |
|   | (I A)x= μ/(μ+δ)2 | (17.7)  |
|   | E[Z2]= 2μ/(μ+2δ)3 | (17.8)  |
|   | (I A)1:m+(D A)1:m=n A1:m | (17.9)  |
|   | (I A)1:m+(D A)1:m=(n+1)A1:m | (17.10)  |
|   | (IA)1:m+(DA)1:m=(n+1)A1:m | (17.11)  |
|  Recursive Formulas for Increasing and Decreasing Insurance  |   |   |
|   | (IA)1:m=A1:m+ vpx(IA)1:n-1 | (17.12)  |
|   | (IA)1:m=A1:Π+ vpx(IA)1:n-1 | (17.13)  |
|   | (DA)1:m=n A1:Π+ vpx(DA)1:n-1 | (17.14)  |
|   | (DA)1:m=A1:m+(DA)1:n-1 | (17.15)  |

![img-8.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p379-i0-img-8.jpeg)

Quiz 17-2 Using the standard mortality table, you are given:

i)  $q_{40} = 0.005$
ii)  $A_{40:50}^{1} = 0.1$
iii)  $(DA)_{40:50}^{1} = 1.12$
iv)  $v = 0.95$

Compute  $(IA)_{40:50}^{1}$  for a mortality table with mortality rates equal to the standard mortality table at all ages except that  $q_{40} = 0.1$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 380 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

# Exercises

## Recursive formulas

17.1. You are given:

i)  $A_{40} = 0.3$
ii)  $A_{40:2\overline{0}1} = 0.45$
iii)  $20p_{40} = 0.9$
iv)  $i = 0.04$

Calculate  $A_{60}$

17.2. [4-S86:15] You are given:

i)  $i = 0.02$
ii)  $p_{50} = 0.98$
iii)  $A_{51} - A_{50} = 0.004$
iv)  $^2 A_{51} - ^2 A_{50} = 0.005$

Let  $Z$  be the random variable representing the present value of a whole life insurance of 1 with death benefit payable at the end of the year of death.

Calculate  $\operatorname{Var}(Z)$  for  $x = 51$ .

(A) 0.055

(B) 0.060

(C) 0.065

(D) 0.260

(E) 0.265

17.3. [3-S01:34] Lee, age 63, considers the purchase of a single premium whole life insurance of 10,000 with death benefit payable at the end of the year of death.

The company calculates net single premium using:

i) mortality based on the Standard Ultimate Life Table,
ii)  $i = 0.04$

The company calculates gross premiums at  $112\%$  of net single premiums.

The single gross premium at age 63 is 4386.

Lee decides to delay the purchase for two years and invests the 4386.

Calculate the minimum annual rate of return that the investment must earn to accumulate to an amount equal to the single gross premium at age 65.

17.4. You are given:

i) For a standard life,  $A_{45:1\overline{0}1}^{1} = 0.15$
ii) A standard life has mortality rate  $q_{45} = 0.01$ .
iii)  $v = 0.95$

Due to an extra hazard at age 45, a certain life has  $q_{45} = 0.02$ , but has standard mortality at all other ages.

Calculate  $A_{45:1\overline{0}1}^{1}$  for this life.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 381 -->

EXERCISES FOR LESSON 17
359

17.5. You are developing a table of net single premiums for whole life insurance with unit face amount and benefits payable at the end of the year of death. The assumed interest rate is $i = 0.04$. You have calculated that $A_{68} = 0.3285$, and are given the following life table:

$$
l_{65} = 9852
$$

$$
l_{66} = 9742
$$

$$
l_{67} = 9625
$$

$$
l_{68} = 9500
$$

Calculate $A_{65}$.

17.6. [4-F86:32] You are given:

i) $A_{x:\pi 1} = u$
ii) $A_{x:\pi 1}^{1} = y$
iii) $A_{x + n} = z$

Determine the value of $A_{x}$.

(A) $(1 - z)y + uz$
(B) $(1 - z)u + yz$
(C) $(1 + z)y - uz$
(D) $(1 + z)u - yz$
(E) $(1 + z)u - y$

17.7. [150-S87:27] For a select and ultimate mortality table with a one-year select period, $q_{[x]} = 0.5q_x$.

Determine $A_{x} - A_{[x]}$.

(A) $2A_{[x]:1}^{1}(1 - A_{[x]})$
(B) $A_{[x]:1}^{1}(1 - A_{x + 1})$
(C) $A_{[x]:1}^{1}(1 - A_{[x + 1]})$
(D) $0.5A_{[x]:1}^{1}(1 - A_{x + 1})$
(E) $0.5A_{[x]:1}^{1}(1 - A_{x})$

17.8. [150-F88:1] A whole life insurance issued to (25) provides the following benefits:

(1) the death benefit, payable at the end of the year of death, is equal to 20,000 up to age 65 and 10,000 thereafter; and
(2) the net single premium is refunded at age 65 if the insured is still alive.

You are given:

i) $A_{25} = 0.1$
ii) $A_{65} = 0.2$
iii) $40p_{25} = 0.8$
iv) $v^{40} = 0.2$

Calculate the net single premium for this insurance.

(A) 2,000
(B) 2,400
(C) 3,000
(D) 4,000
(E) 4,800

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 382 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

17.9. [150-S88:16] You are given:
i) $A_{60} = 0.58896$
ii) $A_{60:11} = 0.9506$
iii) $A_{61} = 0.60122$

Calculate $q_{60}$.

(A) 0.017
(B) 0.018
(C) 0.021
(D) 0.032
(E) 0.033

17.10. [150-S89:27] You are given:
i) $A_{x+1} - A_x = 0.015$
ii) $i = 0.06$
iii) $q_x = 0.05$

Calculate $A_{x} + A_{x+1}$.

(A) 0.60
(B) 0.86
(C) 1.18
(D) 1.30
(E) 1.56

17.11. [CAS4-F92:14] (2 points) You are given the following:
i) $A_x = 0.25$
ii) $A_{x+15} = 0.40$
iii) $A_{x:15} = 0.50$

Determine $A_{x:151}$.

(A) Less than 0.050
(B) At least 0.050, but less than 0.060
(C) At least 0.060, but less than 0.070
(D) At least 0.070, but less than 0.080
(E) At least 0.080

17.12. [CAS4-S86:21] (2 points) You are given:
i) $A_x = 0.632$
ii) $A_{x+1} = 0.644$
iii) $i = 3\%$

Calculate $q_x$.

(A) Less than 0.013
(B) At least 0.013, but less than 0.015
(C) At least 0.015, but less than 0.017
(D) At least 0.017, but less than 0.019
(E) At least 0.019

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 383 -->

EXERCISES FOR LESSON 17
361

17.13. [CAS4A-F96:12] (2 points) You are given that:

i)  $A_{20} = 0.30$
ii)  $q_{20} = 0.005$
iii)  $i = 0.07$

Determine  $A_{21}$

(A) Less than 0.30
(B) At least 0.30, but less than 0.31
(C) At least 0.31, but less than 0.32
(D) At least 0.32, but less than 0.33
(E) At least 0.33

17.14. [SOA3-F03:22] For a whole life insurance of 1 on (41) with death benefit payable at the end of the year of death, you are given:

i)  $i = 0.05$
ii)  $p_{40} = 0.9972$
iii)  $A_{41} - A_{40} = 0.00822$
iv)  $^2 A_{41} - ^2 A_{40} = 0.00433$

Calculate  $\operatorname{Var}(Z)$

(A) 0.023
(B) 0.024
(C) 0.025
(D) 0.026
(E) 0.027

17.15. [150-S88:A6] (5 points) A discrete whole life insurance of 1 is issued to (50). If the probability of death at age 60 is doubled and the probabilities of death at all other ages remain unchanged, the increase in the net single premium for this insurance is  $l$ .

(a) Demonstrate that

$$
I = v ^ {1 1} _ {1 0 | q _ {5 0} (1 - A _ {6 1})}
$$

where  $_{10|q_{50}}$  and  $A_{61}$  are calculated using the original probabilities of death.

(b) Assume the original probabilities of death are based on uniform mortality with  $\omega$  an integer greater than 61. Demonstrate that the net single premium after the change is

$$
\frac {1}{\omega - 5 0} \left(a _ {\overline {{\omega - 5 0}}}) + v ^ {1 1} - \frac {v ^ {1 1} a _ {\overline {{\omega - 6 1}}}}{\omega - 6 1}\right)
$$

17.16. For a whole life insurance with unit face amount on a life age 40 with benefits payable at the end of the half-year of death:

i)  $A_{41}^{(2)} = 0.2011$
ii)  $0.5q_{40} = 0.005$
iii)  $0.5q_{40.5} = 0.007$
iv)  $i = 0.06$

Calculate  $A_{40}^{(2)}$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 384 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

# Varying insurances

17.17. Z is the present value random variable for a 40-year continuously decreasing insurance on (40) payable at the moment of death. You are given:

i) $k q_{40} = 1 / 60$ for $0 \leq k \leq 59$
ii) $\delta = 0.05$

Calculate the $60^{\text{th}}$ percentile of $Z$.

17.18. [CAS4A-S96:21] (2 points) The benefit, discount, and present value random variable functions for a life insurance are defined as follows:

$$
\begin{array}{l}
b_t = t \text{ for } t \geq 0 \\
v_t = v^t \text{ for } t \geq 0 \\
Z = T v^T \text{ for } T \geq 0 \\
\end{array}
$$

You are given:

i) Benefits are payable at the moment of death.
ii) $\mu = 0.04$
iii) $d = 0.0582355$

Calculate the mean of $Z$.

(A) Less than 1.00
(B) At least 1.00, but less than 2.25
(C) At least 2.25, but less than 3.50
(D) At least 3.50, but less than 4.75
(E) At least 4.75

17.19. [3-F02:32] For a continuously increasing whole life insurance on $(x)$, you are given:

i) The force of mortality is constant.
ii) $\delta = 0.06$
iii) $\frac{2}{3} \lambda_x = 0.25$

Calculate $(\tilde{I}\tilde{A})_x$.

(A) 2.889
(B) 3.125
(C) 4.000
(D) 4.667
(E) 5.500

17.20. An insurance on $(x)$ pays a benefit of $t^2$ at the moment of death if $(x)$ dies at time $t$. You are given that the force of mortality is $\mu$.

Which of the following is the expected present value of this insurance?

(A) $1 / (\mu + \delta)^3$
(B) $\mu / (\mu + \delta)^3$
(C) $2\mu / (\mu + \delta)^3$
(D) $\mu^2 / (\mu + \delta)^3$
(E) $2\mu^2 / (\mu + \delta)^3$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 385 -->

EXERCISES FOR LESSON 17
363

17.21. [4-F86:13] Simplify $\frac{(IA)_x - A_{\pm:11}^1}{(IA)_{x+1} + A_{x+1}}$.

(A) $A_{x}$

(B) $A_{x+1}$

(C) $A_{x:11}$

(D) $A_{\pm:11}^{1}$

(E) $A_{x:11}$

17.22. [CAS4A-F99:14] (2 points) ABC Inc., a manufacturer of batteries, has asked you to insure it against failure of its products. You are told the following:

- The force of failure is constant, $\mu = 0.04$.
- The value of a battery is $100$.
- A battery's value depreciates uniformly over 5 years.
- The insurance will pay the depreciated value of the battery.
- No insurance payments will be made after 5 years.
- ABC will self-insure failures during the first year after manufacture of a battery (i.e., you will not have to pay for failures in the first year after manufacture).

Assuming a constant force of interest, $\delta = 0.06$, calculate the expected present value of the insurance for one battery.

(A) Less than $3.50
(B) At least $3.50, but less than $4.50
(C) At least $4.50, but less than $5.50
(D) At least $5.50, but less than $6.50
(E) At least $6.50

17.23. An insurance on $(x)$ pays a death benefit of $1000(k + 1)$ at the end of the year of death if $K_{x} = k$. However, no more than 10,000 will be paid.

You are given:

i) $(IA)_x = 4.8$
ii) $(IA)_{x+10} = 3.2$
iii) $A_{x} = 0.25$
iv) $A_{x+10} = 0.3$
v) $A_{\pm:108}^{1} = 0.04$

Calculate the expected present value of this insurance.

17.24. [150-F97:10] An auto repair shop plans to sell a new brand of car battery with a 4-year warranty. You are given:

i) The warranty promises the return of cash equal to the pro-rata share of the price if the battery fails within 4 years.
ii) The pro-rata share is proportional to the remaining time of the warranty period. For example, if the battery fails 2.50 years following purchase, $37.5\%$ of the price will be returned.
iii) The price of the battery is equal to the sum of the manufacturing cost, loading for profit, and the actuarial present value of the warranty.
iv) The manufacturing cost of the battery is 50.
v) Profit is equal to $10\%$ of the manufacturing cost.
vi) The failure rate of the battery is $\mu_t = \frac{1}{10 - t}, 0 \leq t \leq 10$.
vii) $\delta = 0.05$

Calculate the price of the battery.

(A) 66.69

(B) 67.68

(C) 68.75

(D) 84.49

(E) 86.28

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 386 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

17.25. An increasing whole life insurance pays $k$ at the moment of death if death occurs during the $k^{\text{th}}$ year of the policy, i.e., if $K_{x} = k - 1$. You are given:

i) $\mu = 0.02$
ii) $\delta = 0.08$

Calculate the expected present value of this insurance.

17.26. $Z$ is the present value random variable of a 60-year continuously increasing insurance payable at the moment of death. You are given:

i) $\mu_{x + t} = 0.02$
ii) $\delta = 0.05$

Calculate the maximum value of $Z$.

17.27. [150-F89:9] An increasing whole life insurance pays $k + 1$ at the end of year $k + 1$ if (80) dies in year $k + 1$, $k = 0, 1, 2, \ldots$.

You are given:

i) $v = 0.925$.
ii) The net single premium for this insurance is 4 if $q_{80} = 0.1$.

$P$ is the net single premium for this insurance if $q_{80} = 0.2$ and $q_{x}$ is unchanged for all other ages.

Calculate $P$.

(A) 3.40
(B) 3.66
(C) 3.75
(D) 3.87
(E) 3.94

17.28. [3-F00:28] A decreasing term insurance on (80) pays $(20 - k)$ at the end of the year of death if (80) dies in year $k + 1$, for $k = 0, 1, 2, \ldots, 19$.

You are given:

i) $i = 0.06$
ii) For a certain mortality table with $q_{80} = 0.2$, the single net premium for this insurance is 13.
iii) For this same mortality table, except that $q_{80} = 0.1$, the single net premium for this insurance is $P$.

Calculate $P$.

(A) 11.1
(B) 11.4
(C) 11.7
(D) 12.0
(E) 12.3

17.29. [150-F96:18] You are given:

i) $A_{35:11} = 0.9434$
ii) $A_{35} = 0.1300$
iii) $p_{35} = 0.9964$
iv) $(IA)_{35} = 3.7100$

Calculate $(IA)_{36}$.

(A) 3.81
(B) 3.88
(C) 3.94
(D) 4.01
(E) 4.08

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 387 -->

EXERCISES FOR LESSON 17
365

17.30. [150-F88:11] You are given:
i)  $1000(IA)_{50} = 4,996.75$
ii)  $1000A_{50:11}^{1} = 5.58$
iii)  $1000A_{51} = 249.05$
iv)  $i = 0.06$

Calculate  $1000(IA)_{51}$ .

(A) 5,042
(B) 5,073
(C) 5,270
(D) 5,540
(E) 5,571

17.31. [M-S05:15] For an increasing 10-year term insurance, you are given:
i) The benefit for death during year  $k + 1$  is  $b_{k + 1} = 100,000(k + 1), k = 0,1,\ldots ,9$
ii) Benefits are payable at the end of the year of death.
iii) Mortality follows the Standard Ultimate Life Table.
iv)  $i = 0.05$
v) The net single premium for this insurance on (41) is 3,608.

Calculate the net single premium for this insurance on (40).

17.32. [M-F06:35] For a whole life insurance of 1000 on (80), with death benefits payable at the end of the year of death, you are given:
i) Mortality follows a select and ultimate mortality table with a one-year select period.
ii)  $q_{[80]} = 0.5q_{80}$
iii)  $i = 0.06$
iv)  $1000A_{80} = 679.80$
v)  $1000A_{81} = 689.52$

Calculate  $1000A_{[80]}$ .

(A) 655
(B) 660
(C) 665
(D) 670
(E) 675

17.33. [MLC-S07:10] For whole life insurances of 1000 on (65) and (66):
i) Death benefits are payable at the end of the year of death.
ii) The interest rate is 0.10 for 2008 and 0.06 for 2009 and thereafter.
iii)  $q_{65} = 0.010$  and  $q_{66} = 0.012$
iv) The expected present value on December  $31^{\mathrm{st}}$  2007 of the insurance on (66) is 300.

Calculate the expected present value on December  $31^{\mathrm{st}}$  2007 of the insurance on (65).

(A) 279
(B) 284
(C) 289
(D) 293
(E) 298

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 388 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

17.34. For a 4-year road hazard warranty on Elizabeth's new tire, you are given:

i) The warranty pays $80(1 - 0.25t)$ at the moment of damage if the tire must be replaced. The factor of $0.25t$ reflects the decrease in value due to normal usage. The warranty only pays for one incident.
ii) The force of damage requiring replacement is $\mu_{t} = 0.05 + 0.02t, t \geq 0$.
iii) $\delta = 0.05$

You write the integral for the actuarial present value of the warranty in the form $\int_0^4 f(t)\mathrm{d}t$ for an appropriate function $f(t)$.

Calculate $f(1)$.

(A) 3.76

(B) 3.78

(C) 3.80

(D) 3.82

(E) 3.84

Additional old SOA Exam LTAM questions: S19:11, S20:15, S21-1:B3(b), F21-B:B1(a)

Multiple choice sample questions: 4.8, 4.9, 4.19, 4.22

# Solutions

17.1. We split the whole life into a 20-year term insurance and a 20-year deferred insurance,

$$
\begin{array}{l}
A_{40} = A_{40:201}^{1} + _{20}E_{40}A_{60} \\
= A_{40:201} - _{20}E_{40} + _{20}E_{40}A_{60}
\end{array}
$$

The 20-year pure endowment's value is computed with the given information (iii) and (iv).

$$
\begin{array}{l}
_{20}E_{40} = \frac{0.9}{1.04^{20}} = 0.410748 \\
0.3 = 0.45 - 0.410748 + 0.410748A_{60} \\
A_{60} = \frac{0.3 - 0.45 + 0.410748}{0.410748} = \frac{0.260748}{0.410748} = \boxed{0.634813}
\end{array}
$$

17.2. By recursive equation (17.1),

$$
A_{50} = v q_{50} + v p_{50} A_{51}
$$

so

$$
\begin{array}{l}
A_{51} - 0.004 = \frac{0.02}{1.02} + \frac{0.98}{1.02} A_{51} \\
A_{51} \left(1 - \frac{0.98}{1.02}\right) = \frac{0.02}{1.02} + 0.004 \\
A_{51} = 0.602
\end{array}
$$

We repeat this with twice the force of interest to derive $^{2}A_{51}$. When the force of interest is doubled, $v$ is squared.

$$
\begin{array}{l}
{}^{2}A_{51} - 0.005 = \frac{0.02}{1.02^{2}} + \frac{0.98}{1.02^{2}} {}^{2}A_{51} \\
{}^{2}A_{51} \left(1 - \frac{0.98}{1.02^{2}}\right) = \frac{0.02}{1.02^{2}} + 0.005 \\
{}^{2}A_{51} = 0.417252 \\
\operatorname{Var}(Z) = 0.417252 - 0.602^{2} = \boxed{0.054848} \tag{A}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 389 -->

EXERCISE SOLUTIONS FOR LESSON 17
367

17.3. The net single premium is

$$
10,000A_{63} = \frac{4386}{1.12} = 3916.07
$$

so $A_{63} = 0.391607$. We use two iterations of the recursive equation

$$
A_{63} = v q_{63} + v^2 p_{63} q_{64} + v^2 {}_2 p_{63} A_{65}
$$

and the values of $q_{63} = 0.004730$, $q_{64} = 0.005288$, $l_{63} = 95,534.40$, $l_{65} = 94,579.70$ to obtain:

$$
{}_2 p_{63} = \frac{l_{65}}{l_{63}} = \frac{94,579.70}{95,834.40} = 0.990007
$$

$$
0.391607 = \frac{0.004730}{1.04} + \frac{(1 - 0.004730)(0.005288)}{1.04^2} + \frac{0.990007}{1.04^2} A_{65}
$$

$$
0.391607 = 0.004581 + 0.004866 + 0.915317 A_{65}
$$

$$
A_{65} = \frac{0.391607 - 0.004581 - 0.004866}{0.915317} = 0.417553
$$

The gross premium at 65 is $1.12(10,000)(0.417553) = 4677$. The earnings rate needed is $(4677 / 4386)^{1/2} - 1 = 0.0325$.

17.4. We'll use primes for the life with extra hazard.

$$
\begin{array}{l}
A_{45;\overline{1}\overline{1}\overline{1}}^{1} = v q_{45} + v p_{45} A_{46;\overline{9}\overline{1}}^{1} \\
0.15 = (0.01)(0.95) + (0.99)(0.95) A_{46;\overline{9}\overline{1}}^{1} \\
A_{46;\overline{9}\overline{1}}^{1} = 0.149389 \\
(A_{45;\overline{1}\overline{1}\overline{1}}^{1})' = (0.02)(0.95) + (0.98)(0.95)(0.149389) \\
= \boxed{0.158081}
\end{array}
$$

17.5. $A_{65;\overline{3}\overline{1}}^{1} = \frac{\frac{9852 - 9742}{1.04} + \frac{9742 - 9625}{1.04^2} + \frac{9625 - 9500}{1.04^2}}{9852}$

$$
= 0.032995
$$

$$
A_{65} = 0.032995 + \frac{9500}{(1.04^3)(9852)} (0.3285) = \boxed{0.3146}
$$

17.6. As usual, split the whole life into a term insurance and a deferred insurance.

$$
\begin{array}{l}
A_x = A_{x;\overline{n}\overline{1}}^{1} + {}_n E_x A_{x+n} \\
{}_n E_x = A_{x;\overline{n}\overline{1}} - A_{x;\overline{n}\overline{1}}^{1} = u - y \\
A_x = y + (u - y)z \\
= y(1 - z) + uz \tag{A}
\end{array}
$$

17.7. By the recursive relationship between $A_x$ and $A_{x+1}$, equation (17.1),

$$
\begin{array}{l}
A_{[x]} = v q_{[x]} + v p_{[x]} A_{x+1} \\
= A_{[x];\overline{1}\overline{1}}^{1} + v(1 - q_{[x]}) A_{x+1} \\
= A_{[x];\overline{1}\overline{1}}^{1} + v A_{x+1} - A_{[x];\overline{1}\overline{1}}^{1} A_{x+1} \\
A_x = v q_x + v p_x A_{x+1} \\
= 2 A_{[x];\overline{1}\overline{1}}^{1} + v(1 - q_x) A_{x+1} \\
= 2 A_{[x];\overline{1}\overline{1}}^{1} + v A_{x+1} - 2 A_{[x];\overline{1}\overline{1}}^{1} A_{x+1}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 390 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

So the difference is

$$
\begin{array}{l}
A_{x} - A_{[x]} = A_{[x]: \overline{1}1}^{1} - A_{[x]: \overline{1}1}^{1} A_{x+1} \\
= \boxed{A_{[x]: \overline{1}1}^{1} (1 - A_{x+1})} \tag{B}
\end{array}
$$

17.8. If we let $A$ be the net single premium, then we express it in terms of the three benefits: 20,000 for life, pure endowment for net single premium at 65, and -10,000 deferred insurance.

$$
\begin{array}{l}
A = 20,000 A_{25} + _{40}p_{25} v^{40} A - 10,000 _{40}p_{25} v^{40} A_{65} \\
= 2000 + 0.16 A - 1600(0.2)
\end{array}
$$

$$
A = \frac{1680}{0.84} = \boxed{2000} \tag{A}
$$

17.9. We use the recursive formula and the fact that $A_{60:\overline{1}1} = vp_{60}$.

$$
A_{60} = v q_{60} + A_{60:\overline{1}1} A_{61}
$$

$$
0.58896 = v q_{60} + (0.9506)(0.60122)
$$

$$
v q_{60} = 0.58896 - (0.9506)(0.60122) = 0.01744
$$

$$
v p_{60} = A_{60:\overline{1}1} = 0.9506
$$

$$
v = v p_{60} + v q_{60} = 0.9506 + 0.01744 = 0.96804
$$

$$
q_{60} = \frac{v q_{60}}{v} = \frac{0.01744}{0.96804} = \boxed{0.018016} \tag{B}
$$

17.10. We set up a relationship between $A_{x}$ and $A_{x+1}$ using the recursive equation (17.1), and then we can solve for $A_{x+1}$.

$$
A_{x} = \frac{0.05}{1.06} + \frac{0.95}{1.06} A_{x+1}
$$

$$
A_{x+1} - 0.015 = \frac{0.05}{1.06} + \frac{0.95}{1.06} A_{x+1}
$$

$$
(1.06 - 0.95) A_{x+1} = 1.06(0.015) + 0.05
$$

$$
A_{x+1} = \frac{0.0659}{0.11} = 0.59909
$$

$$
A_{x} + A_{x+1} = 2 A_{x+1} - 0.015 = \boxed{1.18318} \tag{C}
$$

17.11. Split the whole life into 15-year term and deferred insurances.

$$
\begin{array}{l}
0.25 = A_{1: \overline{15}1}^{1} + A_{x: \overline{15}1}^{1} (0.40) \\
= 0.5 - A_{x: \overline{15}1}^{1} + A_{x: \overline{15}1}^{1} (0.40)
\end{array}
$$

$$
A_{x: \overline{15}1} = \frac{0.25}{0.6}
$$

$$
A_{1: \overline{15}1}^{1} = 0.50 - \frac{0.25}{0.6} = \frac{1}{12} = \boxed{0.08333} \tag{E}
$$

17.12. Direct application of the recursive equation.

$$
A_{x} = v q_{x} + v p_{x} A_{x+1}
$$

$$
0.632 = \frac{q_{x}}{1.03} + \frac{1 - q_{x}}{1.03} (0.644)
$$

$$
(1.03)(0.632) = 0.644 + q_{x} (1 - 0.644)
$$

$$
q_{x} = \frac{0.00696}{1 - 0.644} = \boxed{0.01955} \tag{E}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 391 -->

EXERCISE SOLUTIONS FOR LESSON 17
369

17.13. Use the recursive equation (17.1).

$$
A_{20} = v q_{20} + v p_{20} A_{21}
$$

$$
0.30 = \frac{0.005}{1.07} + \frac{0.995}{1.07} A_{21}
$$

$$
0.30(1.07) = 0.005 + 0.995 A_{21}
$$

$$
A_{21} = \frac{0.30(1.07) - 0.005}{0.995} = \boxed{0.31759} \quad \text{(C)}
$$

17.14. We will show how to calculate $A_{41}$, and the exact same formulas can be used with double the force of interest for $^2 A_{41}$. We know from recursion that $A_{40} = v q_{40} + v p_{40} A_{41}$, so

$$
A_{40} = A_{41} - 0.00822 = v q_{40} + v p_{40} A_{41}
$$

$$
A_{41}(1 - v p_{40}) = v q_{40} + 0.00822
$$

$$
A_{41} = \frac{v q_{40} + 0.00822}{1 - v p_{40}} = \frac{0.010887}{0.050286} = 0.216496
$$

$$
^2 A_{41} = \frac{v^2 q_{40} + 0.00433}{1 - v^2 p_{40}} = \frac{0.006870}{0.095510} = 0.071926
$$

$$
\operatorname{Var}(Z) = 0.071926 - 0.216496^2 = \boxed{0.025056} \quad \text{(C)}
$$

17.15.

(a) Using recursion,

$$
A_{50} = A_{50:101}^{1} + {}_{10}E_{50}(v q_{60} + v p_{60} A_{61})
$$

When $q_{60}$ is doubled, the revised value of $A_{50}$ is

$$
A_{50}' = A_{50:101}^{1} + {}_{10}E_{50}(2v q_{60} + v(1 - 2 q_{60}) A_{61})
$$

The excess of $A_{50}'$ over $A_{50}$ is

$$
\begin{array}{l}
A_{50}' - A_{50} = {}_{10}E_{50}(v q_{60} - v q_{60} A_{61}) \\
= v^{11} {}_{10} q_{50}(1 - A_{61})
\end{array}
$$

(b) For uniform mortality, $A_x = a_{\overline{\omega - x_1}} / (\omega - x)$. So

$$
\begin{array}{l}
A_{50}' = A_{50} + I \\
= \frac{a_{\overline{\omega - 501}}}{\omega - 50} + I \\
= \frac{a_{\overline{\omega - 501}}}{\omega - 50} + v^{11} \frac{1}{\omega - 50} (1 - A_{61}) \\
= \frac{1}{\omega - 50} \left(a_{\overline{\omega - 501}} + v^{11} \left(1 - \frac{a_{\overline{\omega - 611}}}{\omega - 61}\right)\right) \\
= \frac{1}{\omega - 50} \left(a_{\overline{\omega - 501}} + v^{11} - \frac{v^{11} a_{\overline{\omega - 611}}}{\omega - 61}\right)
\end{array}
$$

17.16.

$$
\begin{array}{l}
A_{40:11}^{(2)} = \frac{0.005}{1.06^{0.5}} + (0.995) \left(\frac{0.007}{1.06}\right) = 0.011427 \\
A_{40}^{(2)} = 0.011427 + \frac{(0.995)(0.993)}{1.06} (0.2011) = \boxed{0.1989}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 392 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

17.17. $Z$ decreases in value as time increases, so we need $t$ for which the probability of surviving past $t$ is 0.6.

$$
\begin{array}{l}
{}_t p_{40} = \frac{60 - t}{60} = 0.6 \\
1 - \frac{t}{60} = 0.6 \\
t = 60(0.4) = 24 \\
\end{array}
$$

The value of $Z$ is $(40 - 24)e^{-24(0.05)} = \boxed{4.8191}$.

17.18. Notice from the form of $Z$ that it is the present value random variable for a continuously increasing insurance paying $t$ for death at time $t$.

We use formula (17.7). First calculate $\delta$: $\delta = -\ln(1 - d) = 0.06$. The force of mortality is constant.

$$
\frac{\mu}{(\mu + \delta)^2} = \frac{0.04}{0.1^2} = \boxed{4} \quad \text{(D)}
$$

17.19. First we back out $\mu$. From Table 15.1, $\tilde{A}_x = \mu / (\mu + \delta)$, so $\tilde{A}_x^2 = \mu / (\mu + 2\delta)$ since $\tilde{A}_x$ is $\tilde{A}_x$ at double the force of interest. Therefore,

$$
\begin{array}{l}
\frac{\mu}{\mu + 2\delta} = \frac{\mu}{\mu + 0.12} = 0.25 \\
\mu = 0.25\mu + 0.03 \\
\mu = 0.04 \\
\end{array}
$$

From formula (17.7), or from the previous exercise which had exactly the same $\mu$ and $\delta$,

$$
\frac{\mu}{(\mu + \delta)^2} = \frac{0.04}{0.1^2} = \boxed{4} \quad \text{(C)}
$$

17.20. Let $Z$ be the expected present value of the insurance. Then

$$
\mathbf{E}[Z] = \int_0^{\infty} t^2 v^t e^{-\mu t} \mu \, dt = \mu \int_0^{\infty} t^2 e^{-(\mu + \delta)t} \, dt
$$

From formula (17.6) we know that the integral is $2! / (\mu + \delta)^3$. Therefore, $\mathbf{E}[Z] = \boxed{2\mu / (\mu + \delta)^3}$. (C)

17.21. The numerator represents the expected value of an increasing insurance with the first year removed; this is $A_{x:\overline{1}} \left( (IA)_{x+1} + A_{x+1} \right)$. The denominator is the term in parentheses. (E)

17.22. Presumably the benefit is payable at the time of failure. The insurance is a 1-year deferred 4-year continuously decreasing insurance. Since the battery's initial value is $100, it is $100/5 = 20$ units. We need to evaluate $4\tilde{A}_{1:41}^{1} - (\tilde{I}\tilde{A})_{1:41}^{1}$

$$
\begin{array}{l}
\tilde{A}_{1:41}^{1} = \frac{0.04}{0.10} \left(1 - e^{-0.10(4)}\right) = 0.131872 \\
(\tilde{I}\tilde{A})_{1:41}^{1} = 0.04 \left( \frac{\tilde{a}_{410.10} - 4e^{-4(0.10)}}{0.10} \right) \\
\tilde{a}_{410.10} = \frac{1 - e^{-0.4}}{0.1} = 3.296800 \\
(\tilde{I}\tilde{A})_{1:41}^{1} = 0.04 \left( \frac{3.296800 - 2.681280}{0.1} \right) = 0.04(6.1552) = 0.246208 \\
4\tilde{A}_{1:41}^{1} - (\tilde{I}\tilde{A})_{1:41}^{1} = 4(0.131872) - 0.246208 = 0.281280 \\
\end{array}
$$

Deferring this one year and multiplying by 20 units, the answer is

$$
20e^{-(\mu + \delta)}(0.281280) = 20e^{-0.1}(0.281280) = \boxed{5.0903} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 393 -->

EXERCISE SOLUTIONS FOR LESSON 17
371

17.23. The insurance, after dividing by 1000, can be described as an increasing insurance starting immediately minus an increasing insurance starting 10 years later which cancels out the increases past that point. The EPV of the insurance can be expressed as $(IA)_x - _{10}E_x(IA)_{x + 10}$. We will back out $_{10}E_x$ from (iii)-(v).

$$
A _ {x} = A _ {\frac {1}{2}; \overline {{1 0 1}}} + _ {1 0} E _ {x} A _ {x + 1 0}
$$

$$
0. 2 5 = 0. 0 4 + \left(1 0 E _ {x}\right) (0. 3)
$$

$$
{ } _ { 1 0 } E _ { x } = 0 . 7
$$

Then $(IA)_x - _{10}E_x(IA)_{x + 10} = 4.8 - 0.7(3.2) = 2.56$, and the answer is **2560**.

17.24. It is reasonable to assume that the warranty pays at the moment of failure. Since it refunds pro-rata, it constitutes a continuously decreasing insurance. If we let $P$ be the price of the battery, then

$$
P = 5 0 (1. 1) + P \left(0. 2 5 (\bar {D} \bar {A}) _ {0. 4 1} ^ {1}\right)
$$

$$
P = \frac {5 5}{1 - 0 . 2 5 (\bar {D} \bar {A}) _ {0 . 4 1} ^ {1}}
$$

So the key is calculating $0.25(\bar{D}\bar{A})_{0.41}^{1}$. As usual, we'll use

$$
(\bar {D} \bar {A}) _ {0. 4 1} ^ {1} = 4 \bar {A} _ {0. 4 1} ^ {1} - (\bar {I} \bar {A}) _ {0. 4 1} ^ {1}
$$

The failure rate is uniform with $\omega = 10$.

$$
(\bar {A}) _ {0. 4 1} ^ {1} = \frac {\bar {a} _ {\overline {{4 1}}}}{1 0} = \frac {1 - e ^ {- 0 . 2}}{1 0 (0 . 0 5)} = 0. 3 6 2 5 3 8
$$

$$
(\bar {I} \bar {A}) _ {0. 4 1} ^ {1} = 0. 1 \int_ {0} ^ {4} t e ^ {- 0. 0 5 t} d t
$$

Integrating by parts ...

$$
= \frac {0 . 1}{0 . 0 5 ^ {2}} (1 - (1 + 0. 2) e ^ {- 0. 2})
$$

$$
= 0. 7 0 0 9 2 4
$$

$$
(\bar {D} \bar {A}) _ {0. 4 1} ^ {1} = 4 (0. 3 6 2 5 3 8) - 0. 7 0 0 9 2 4 = 0. 7 4 9 2 3 0
$$

$$
0. 2 5 (\bar {D} \bar {A}) _ {0. 4 1} ^ {1} = 0. 1 8 7 3 1
$$

So the battery price is $55 / (1 - 0.18731) = \boxed{67.676}$. (B)

17.25. The increasing insurance can be expressed as a sum of deferred whole life insurances: a 0-year deferred insurance, a 1-year deferred insurance, etc.

$$
(I \bar {A}) _ {x} = \sum_ {k = 0} ^ {\infty} _ {k |} \bar {A} _ {x}
$$

The expected present value of a $k$-year deferred insurance is $\left(\mu / (\mu + \delta)\right)e^{-(\mu + \delta)k}$. Therefore, the sum is a geometric series:

$$
(I \bar {A}) _ {x} = \frac {0 . 0 2}{0 . 1} \sum_ {k = 0} ^ {\infty} e ^ {- 0. 1 k} = \frac {0 . 2}{1 - e ^ {- 0 . 1}} = \boxed{2.1017}
$$

17.26. $Z = Te^{-0.05T}$. We'll maximize for $T$ by differentiating. It's easier to differentiate if we log first, and logging doesn't affect the maximum.

$$
\ln z = \ln t - 0. 0 5 t
$$

$$
\frac {\mathrm {d} \ln z}{\mathrm {d} t} = \frac {1}{t} - 0. 0 5 = 0
$$

$$
t = \frac {1}{0 . 0 5} = 2 0
$$

The maximum is assumed at 20, and is $20e^{-0.05(20)} = \boxed{7.3576}$. $\mu$ played no role in the solution.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 394 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

17.27. Let $A = A_{81} + (IA)_{81}$, the EPV of insurance paying a benefit of $k + 1$ at the end of the year $k + 1$ starting at $k = 1$, or 2 at $k = 2, 3$ at $k = 3$, etc. Then the increasing insurance can be split into a one-year term insurance and the insurance with EPV of $A$.

$$
\begin{array}{l}
4 = (0.1)(0.925) + (0.9)(0.925)A \\
P = (0.2)(0.925) + (0.8)(0.925)A \\
= 0.185 + (0.8)\left(\frac{4 - 0.0925}{0.9}\right) \\
= \boxed{3.65833} \quad \text{(B)}
\end{array}
$$

17.28. Start with 13, remove the 20 units of benefit for the first year and accumulate using $q_{80} = 0.2$, then add back the 20 units of benefit and discount using $q_{80} = 0.1$.

$$
\begin{array}{l}
\frac{13 - 20(0.2)/1.06}{0.8/1.06} = 12.225 \\
P = \left(\frac{0.9}{1.06}\right)(12.225) + \left(\frac{0.1}{1.06}\right)(20) = \boxed{12.2665} \quad \text{(E)}
\end{array}
$$

17.29. Use recursive equation (17.12). $(IA)_{35}$ consists of a whole life insurance plus an increasing insurance starting at age 36, discounted back one year. The interest discount factor is $v = A_{35:\overline{11}} = 0.9434$. So

$$
\begin{array}{l}
(IA)_{35} = A_{35} + v p_{35}(IA)_{36} \\
3.7100 = 0.1300 + (0.9434)(0.9964)(IA)_{36} \\
(IA)_{36} = \frac{3.7100 - 0.1300}{(0.9434)(0.9964)} = \boxed{3.8085} \quad \text{(A)}
\end{array}
$$

17.30. Since $1000A_{50:\overline{11}}^1 = 1000vq_{50} = 5.58$ and $v = 1/1.06$, it follows that $q_{50} = 0.0059148$ and $vp_{50} = 0.937816$. So

$$
\begin{array}{l}
(IA)_{50} = v q_{50} + v p_{50} \left((IA)_{51} + A_{51}\right) \\
4.99675 = 0.00558 + 0.937816 \left((IA)_{51} + 0.24905\right) \\
(IA)_{51} = \frac{4.99675 - 0.00558}{0.937816} - 0.24905 = 5.07307 \\
1000(IA)_{51} = \boxed{5073.07} \quad \text{(B)}
\end{array}
$$

17.31. The net single premium of the insurance we are given is

$$
100,000vq_{41} + 200,000v^{2}_{1|}q_{41} + \dots + 1,000,000v^{10}_{9|}q_{41}
$$

and we want

$$
\begin{array}{l}
100,000vq_{40} + 200,000v^{2}_{1|}q_{40} + \dots + 1,000,000v^{10}_{9|}q_{40} \\
= 100,000vq_{40} + 200,000v^{2}p_{40}q_{41} + 300,000v^{3}p_{401|}q_{41} + \dots + 1,000,000v^{10}p_{409|}q_{41}
\end{array}
$$

A picture of what we need to do is shown in Figure 17.5. We want to

1. Change the valuation age from 41 to 40.
2. Remove a 10-year deferred 1-year term insurance of 1,000,000.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 395 -->

EXERCISE SOLUTIONS FOR LESSON 17
373

![img-9.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p395-i0-img-9.jpeg)
Figure 17.5: Increasing insurances in exercise 17.31

3. Add a 10-year term insurance of 100,000.

First we change the valuation date.

$$
3,608 \, vp_{40} = 3,608 \left(\frac{1 - 0.000527}{1.05}\right) = 3,434
$$

Then we remove a 10-year deferred 1-year term insurance of 1,000,000.

$$
\begin{array}{l}
{}_{10} E_{40} A_{50: \overline{11}}^{1} = (0.60920) v q_{50} \\
= (0.60920) \left(\frac{0.001209}{1.05}\right) = 0.000701 \\
\end{array}
$$

$$
3,434 - (0.000701)(1,000,000) = 2,733
$$

Finally we add a 10-year term insurance of 100,000.

$$
\begin{array}{l}
A_{40: \overline{101}}^{1} = A_{40: \overline{101}} - {}_{10} E_{40} \\
= 0.61494 - 0.60920 = 0.00574 \\
\end{array}
$$

$$
2,733 + 0.00574(100,000) = \boxed{3,307}
$$

17.32. We use equation 17.1 to back out $q_{80}$ from $A_{80}$ and $A_{81}$.

$$
1000 A_{80} = 1000 v \left(q_{80} + p_{80} A_{81}\right)
$$

$$
679.80(1.06) = (1000 - 689.52) q_{80} + 689.52
$$

$$
720.588 - 689.52 = 310.48 q_{80}
$$

$$
q_{80} = \frac{31.068}{310.48} = 0.1
$$

Then we use equation 17.1 to derive $A_{[80]}$ from $A_{81}$.

$$
A_{[80]} = \frac{1}{1.06} \left(0.05(1000) + 0.95(689.52)\right) = \boxed{665.14} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 396 -->

17. INSURANCE: RECURSIVE FORMULAS, VARYING INSURANCE

17.33.

Insurance values are the same all dates 12/31/08 and later since the interest doesn't change afterwards, so we use the insurance recursion formula, equation 17.1, to go from $A_{66}$ at 12/31/07 to $A_{67}$ at 12/31/08, then set that equal to $A_{67}$ at 12/31/09, then go two recursions backwards to $A_{65}$ at 12/31/07. We'll use primes for the insurance on (65). See the schematic diagram at the right.

![img-10.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p396-i0-img-10.jpeg)

$$
\begin{array}{l}
1000A_{66} = 1000v(p_{66} A_{67} + q_{66}) \\
1000A_{67} = \frac{1000A_{66}(1 + i) - 1000q_{66}}{p_{66}} = \frac{300(1.1) - 12}{0.988} \\
1000A_{67}' = 1000A_{67} \\
1000A_{66}' = \left(\frac{1}{1.06}\right) \left((0.988) \left(\frac{300(1.1) - 12}{0.988}\right) + 12\right) = \frac{300(1.1)}{1.06} = \frac{330}{1.06} \\
1000A_{65}' = \left(\frac{1}{1.1}\right) \left((0.99) \left(\frac{330}{1.06}\right) + 10\right) = \boxed{289.28} \quad (\mathbf{C})
\end{array}
$$

An alternative solution that doesn't require knowing $q_{66}$ relates the EPV of an insurance using $i = 0.06(A_{66})$ to the EPV of an insurance using $i = 0.1$ in the first year, 0.06 in other years ($A_{66}'$), as follows:

$$
\begin{array}{l}
A_{66}' = \frac{1}{1.1} \sum_{k=0}^{\infty} \frac{kjq_{66}}{1.06^k} \\
= \left(\frac{1.06}{1.1}\right) \frac{1}{1.06} \sum_{k=0}^{\infty} \frac{kjq_{66}}{1.06^k} \\
= \left(\frac{1.06}{1.1}\right) A_{66}
\end{array}
$$

It follows that $A_{66} = (1.1 / 1.06)A_{66}'$, and we are given that $A_{66}' = 0.3$. Now let $A_{65}'$ be the EPV of a unit of the insurance we are interested in, with $i = 0.1$ in the first year and $i = 0.06$ thereafter. Then by recursion,

$$
\begin{array}{l}
A_{65}' = \frac{1}{1.1} \left(q_{65} + p_{65} A_{66}\right) \\
= \frac{1}{1.1} \left(0.010 + 0.990 \left(\frac{1.1}{1.06}\right)(0.3)\right) = 0.28928
\end{array}
$$

The answer is $1000A_{65}' = \boxed{289.28}$.

17.34. The integrand is $b_{i} v^{t} p_{0} \mu_{t}$. We need $p_{0}$.

$$
p_{0} = \exp \left(- \int_{0}^{t} (0.05 + 0.02s) ds\right) = \exp \left(- (0.05t + 0.01t^{2})\right)
$$

Evaluating the integrand at 1,

$$
f(1) = (80(1 - 0.25)) e^{-0.05} \exp \left(- (0.05 + 0.01)\right) (0.05 + 0.02) = 60 e^{-0.11} (0.07) = \boxed{3.7625} \quad (\mathbf{A})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 397 -->

QUIZ SOLUTIONS FOR LESSON 17
375

# Quiz Solutions

17-1. By the recursive formula,

$$
\begin{array}{l}
0.12970 = 0.006v + (0.994v)(0.13032) \\
= 0.13554v \\
1 + i = \frac{0.13554}{0.12970} = 1.045 \\
i = \boxed{0.045}
\end{array}
$$

17-2. First we'll calculate $(IA)_{40:\overline{SM}}^{1}$ using equation 17.11.

$$
\begin{array}{l}
(I A)_{40:\overline{SM}}^{1} = 21A_{40:\overline{SM}}^{1} - (D A)_{40:\overline{SM}}^{1} \\
= 21(0.1) - 1.12 = 0.98
\end{array}
$$

The simplest way to proceed is to use formula (17.13). $(I A A)_{41:\overline{191}}^{1}$ is the same for both mortality tables. We'll use primes for the modified mortality table. We have

$$
(I A A)_{41:\overline{191}}^{1} = \frac{0.98 - 0.005(0.95)}{0.995v} = \frac{0.980151}{v}
$$

and

$$
(I A)_{40:\overline{SM}}^{n} = 0.9v\left(\frac{0.980151}{v}\right) + 0.1(0.95) = \boxed{0.9771}
$$

![img-11.jpeg](_assets/Lesson 17 - Insurance - Recursive Formulas, Varying Insurance/p397-i0-img-11.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 398 -->

^{}[]
