<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 32 Premiums: Probabilities and Percentiles of Future Loss -->



<!-- page 667 -->

# Lesson 32

# Premiums: Probabilities and Percentiles of Future Loss

Reading: Actuarial Mathematics for Life Contingent Risks  $3^{\mathrm{rd}}$  edition 6.5

In the previous and the next lessons, we discuss how to approximate the probability of future loss for a portfolio of policies using the normal approximation, but in this lesson we'll discuss how to calculate the exact probability for a single policy.

# 32.1 Probabilities

# 32.1.1 Fully continuous insurances

First we discuss calculating the probability that the future loss at issue is less than a given number for a fully continuous insurance.

The present value of benefits for whole life insurance, term insurance, and endowment insurance decreases with time, whereas the present value of the premium annuity increases. Therefore, the probability that the future loss is less than  $c$  is the probability that the time of death is greater than  $g(c)$  for some function  $g$ . To help you picture typical patterns, see Figure 32.1 for graphs of future loss against time at death for whole life and term insurances. In these graphs, the premium is determined by the equivalence principle. For whole life insurance, future loss decreases monotonically. If the whole life insurance is limited pay, the future loss still decreases monotonically, but less rapidly after the premium payment period. For 20-year term insurance, future loss decreases monotonically to year 20. At that point the premiums and benefits stop, and for all values of  $T$  higher than 20 the future loss is negative the discounted value of the premiums paid.

Figure 32.2 has graphs of the future loss for endowment insurance and deferred whole life insurance. For 20-year

![img-0.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p667-i0-img-0.jpeg)
(a) Whole life insurance

![img-1.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p667-i1-img-1.jpeg)
(b) 20-year term insurance
Figure 32.1: Graphs of future loss as a function of time at death. Assumes fully continuous insurance,  $\delta = 0.05$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 668 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

![img-2.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p668-i0-img-2.jpeg)
(a) 20-year endowment insurance

![img-3.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p668-i1-img-3.jpeg)
(b) 20-year deferred whole life insurance
Figure 32.2: Graphs of future loss as a function of time at death. Assumes fully continuous insurance,  $\delta = 0.05$

endowment insurance, the future loss monotonically decreases to year 20. After year 20, the future loss is the discounted value of the endowment paid minus the premiums collected during the 20 year endowment period.

EXAMPLE 32A For a fully continuous whole life insurance of 1000 on  $(x)$ :

i) The annual premium is 15.
ii)  $\mu = 0.01$
iii)  $\delta = 0.05$

Calculate the probability that the loss at issue is greater than  $-14$ .

SOLUTION: The loss at issue in terms of  $T_{x}$  is

$$
\begin{array}{l} { } _ { 0 } L = 1 0 0 0 e ^ { - 0 . 0 5 T _ { x } } - 1 5 \left( \frac { 1 - e ^ { - 0 . 0 5 T _ { x } } } { 0 . 0 5 } \right) \\ = 1 3 0 0 e ^ {- 0. 0 5 T _ {x}} - 3 0 0 \\ \end{array}
$$

We want the probability that this is greater than  $-14$ , or

$$
\Pr (1 3 0 0 e ^ {- 0. 0 5 T _ {x}} - 3 0 0 > - 1 4) = \Pr (e ^ {- 0. 0 5 T _ {x}} > 2 8 6 / 1 3 0 0)
$$

and  $286 / 1300 = 0.22$

Due to exponential mortality and the fact that we're dealing with whole life (so premiums and death benefits are payable at all times), we don't have to solve for  $T_{x}$ , since  $\operatorname{Pr}(T_x < w) = 1 - e^{-0.01w} = 1 - (e^{-0.05w})^{0.2}$ , or more generally  $\operatorname{Pr}(e^{-\delta T_x} > u) = 1 - u^{\mu/\delta}$ . So  $\operatorname{Pr}(e^{-0.05T_x} > 0.22) = 1 - 0.22^{1/5} = \boxed{0.2613}$ .

EXAMPLE 32B For a fully continuous 20-year endowment insurance of 1000 on (60):

i)  $\mu_{60 + t} = 1 / (40 - t), 0 \leq t < 40$
ii)  $\delta = 0.06$
iii) The annual premium is 36.

Calculate the probability that the future loss is less than 0.

SOLUTION: If death occurs before year 20, the future loss is

$$
{ } _ { 0 } L = 1 0 0 0 e ^ { - 0 . 0 6 T _ { 6 0 } } - 3 6 \left( \frac { 1 - e ^ { - 0 . 0 6 T _ { 6 0 } } } { 0 . 0 6 } \right) = 1 6 0 0 e ^ { - 0 . 0 6 T _ { 6 0 } } - 6 0 0
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 669 -->

32.1. PROBABILITIES
647

Then the probability that the future loss is less than 0 is

$$
\begin{array}{l}
\Pr(1600e^{-0.06T_{60}} - 600 < 0) = \Pr(e^{-0.06T_{60}} < 0.375) \\
= \Pr(-0.06T_{60} < \ln 0.375) \\
= \Pr\left(T_{60} > -\left(\frac{\ln 0.375}{0.06}\right)\right)
\end{array}
$$

and $-\left(\ln 0.375\right)/0.06 = 16.3472$. Since $16.3472 \leq 20$, the probability that the future loss is less than 0 is therefore $16.3472P_{60} = 23.6528/40 = \boxed{0.59132}$.

![img-4.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p669-i0-img-4.jpeg)

**Quiz 32-1** For a fully continuous 15-year term life insurance of 1000 on (80):

i) $\mu = 0.04$
ii) $\delta = 0.02$
iii) The premium is determined so that the expected future loss is 0.

Calculate the probability that the future loss is greater than 10.

A special shortcut is available for level-premium level-benefit fully continuous whole life and endowment insurance when the premium is the net premium. In that case, the time of death $t$ for which the loss at issue is 0 is the $t$ such that $v^t$ equals the EPV of the insurance. Here is the proof for fully continuous whole life, but the same logic works for endowment insurance.

The loss at issue for death at time $t$ is

$$
v^t - P \bar{a}_{\overline{11}} = v^t - P \left(\frac{1 - v^t}{\delta}\right)
$$

If $v^t = \bar{A}_x$, then this expression is

$$
\bar{A}_x - P \left(\frac{1 - \bar{A}_x}{\delta}\right) = \bar{A}_x - \left(\frac{\bar{A}_x}{\bar{a}_x}\right) \bar{a}_x = 0
$$

This shortcut also works for gross loss at issue (which will be discussed later in this lesson) if the equivalence principle is used to calculate the gross premium.

For a deferred insurance calculating probabilities is trickier. As Figure 32.2b shows, the future loss is negative and declining throughout the deferral period, then jumps, then declines thereafter.

**EXAMPLE 32C** For a fully continuous 10-year deferred whole life insurance of 1000 on $(x)$:

i) $\mu_{x + t} = 0.001t$
ii) $\delta = 0.04$
iii) The annual premium is 35 and is payable for the first 10 years only.

Calculate the probability that the future loss is greater than 5.

**SOLUTION:** The future loss is negative if death occurs before time 10. So we want the probability of surviving at least 10 years, but not longer than a certain time for which the future loss is 5. That point is defined by

$$
_0 L = 1000e^{-0.04T_x} - 35 \bar{a}_{\overline{101}} = 5
$$

and $\bar{a}_{\overline{101}} = (1 - e^{-0.4}) / 0.04 = 8.24200$. So we want $T_x = t$ for which

$$
1000e^{-0.04t} - 35(8.24200) = 5
$$

$$
\begin{array}{l}
e^{-0.04t} = \frac{5 + 35(8.24200)}{1000} = 0.29347 \\
t = -\frac{\ln 0.29347}{0.04} = 30.6495
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 670 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

The probability of survival to 10 but not to 30.6495 for the Weibull mortality that we are given is

$$
{}_t p_x = \exp \left(- \int_0^t 0.001u \, du\right) = \exp \left(-0.0005t^2\right)
$$

$$
{}_{10} p_x - {}_{30.6495} p_x = e^{-0.0005(10^2)} - e^{-0.0005(30.6495^2)} = 0.951229 - 0.625192 = \boxed{0.32604}
$$

A little more work would be required in the previous question to calculate the probability that the loss is greater than a negative number, since there are two ways that can happen: survival for a short time and survival more than 10 years but less than some larger number.

**EXAMPLE 32D (Version of previous example)** For a fully continuous 10-year deferred whole life insurance of 1000 on $(x)$:

i) $\mu_{x + t} = 0.001t$
ii) $\delta = 0.04$
iii) The annual premium is 35 and is payable for the first 10 years only.

Calculate the probability that the future loss at issue is greater than $-5$.

**SOLUTION:** First let's repeat the steps in the solution to the previous example to calculate the probability of death after 10 years but before the time when the future loss equals $-5$.

$$
\begin{array}{l}
1000 e^{-0.04t} - 35(8.24200) = -5 \\
e^{-0.04t} = 0.28347 \\
t = 31.5162 \\
\\
{}_{10} p_x - {}_{31.5162} p_x = e^{-0.0005(10^2)} - e^{-0.0005(31.5162^2)} \\
= 0.951229 - 0.608574 = 0.34266 \\
\end{array}
$$

In addition, we need to calculate the probability that the premium payments in the first few years have present value less than 5. This means $35(1 - e^{-0.04T}) / 0.04 < 5$, or

$$
\begin{array}{l}
1 - e^{-0.04T} < \frac{0.04}{7} \\
e^{-0.04T} > 1 - \frac{0.04}{7} = 0.994286 \\
T < -\frac{\ln 0.994286}{0.04} = 0.14326 \\
\end{array}
$$

The probability of $T_x < 0.14326$ is $1 - e^{-0.0005(0.143267^2)} = 0.00001$, so the probability that the future loss is greater than $-5$ is $0.34266 + 0.00001 = \boxed{0.34267}$.

The future loss at issue for an increasing insurance is difficult to analyze. Considering that there are few released exam questions on this topic, I doubt anything harder than level insurance will be tested.

## 32.1.2 Discrete insurances

Let's now consider insurances with benefits payable at the end of the year of death.

**EXAMPLE 32E** For a fully discrete whole life insurance of 1000 on (20):

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.04$
iii) The annual premium is 6.

Calculate the probability that the future loss is greater than 0.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 671 -->

32.1. PROBABILITIES

![img-5.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p671-i0-img-5.jpeg)
(a) Single premium annuity starting immediately
Figure 32.3: Future loss for single premium annuities

![img-6.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p671-i1-img-6.jpeg)
(b) Single premium deferred annuity

SOLUTION: The future loss is

$$
_ 0 L = 1 0 0 0 \left(v ^ {K _ {2 0} + 1}\right) - 6 \left(\frac {1 - v ^ {K _ {2 0} + 1}}{0 . 0 4 / 1 . 0 4}\right) = 1 1 5 6 v ^ {K _ {2 0} + 1} - 1 5 6
$$

The probability that this is greater than 0 is

$$
\Pr (1 1 5 6 v ^ {K _ {2 0} + 1} > 1 5 6) = \Pr \left(1. 0 4 ^ {- (K _ {2 0} + 1)} > \frac {1 5 6}{1 1 5 6}\right) = \Pr \left(K _ {2 0} + 1 <   - \frac {\ln (1 5 6 / 1 1 5 6)}{\ln 1 . 0 4}\right) = \Pr (K _ {2 0} + 1 <   5 1. 0 7)
$$

$K_{20} < 50.07$  if the insured does not survive 51 years. The probability of not surviving 51 years is

$$
s _ {1} q _ {2 0} = 1 - \frac {l _ {7 1}}{l _ {2 0}} = 1 - \frac {9 0 , 1 3 4 . 0}{1 0 0 , 0 0 0} = \boxed {0. 0 9 8 6 6}
$$

![img-7.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p671-i2-img-7.jpeg)

Quiz 32-2 For a fully discrete whole life insurance of 1 on (50):

i)  $l_{x} = 100(100 - x)$
ii)  $i = 0.1$
iii) The gross premium is 0.03.

Calculate the probability that the loss at issue is greater than  $-0.1$ .

# 32.1.3 Annuities

Now let's discuss annuities. For annuities, the future loss usually grows as  $T_{x}$  grows. Subfigure 32.3a shows the pattern for a single-premium annuity with continuous payments beginning immediately. The loss is initially negative the premium, and gradually grows. Subfigure 32.3b shows the pattern for a single premium deferred annuity, and is similar to Figure 6.2 in Actuarial Mathematics for Life Contingent Risks. In the deferral period, the loss is the negative of the single premium; afterwards it grows. Figure 32.4 shows the pattern for a deferred annuity with continuous premiums payable during the deferral period. Future loss declines during the premium payment period and increases monotonically thereafter.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 672 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

![img-8.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p672-i0-img-8.jpeg)
Figure 32.4: Future loss for deferred annuity with continuous premiums during deferral period

EXAMPLE 32F \* For a 20-year deferred whole life annuity-due on (45) paying 1000 per year:

i) Net premiums are payable at the beginning of each year for 20 years, and are determined using the equivalence principle.
ii) Mortality is uniformly distributed with limiting age 120.
iii)  $i = 0.04$

Calculate the probability that the future net loss will be less than  $-500$ .

SOLUTION: First let's calculate the net premium. A whole life annuity at age 65 has expected present value

$$
\begin{array}{l} A _ {6 5} = \frac {1 - (1 / 1 . 0 4 ^ {5 5})}{5 5 (0 . 0 4)} = 0. 4 0 1 9 7 5 \\ \bar {a} _ {6 5} = \frac {1 - 0 . 4 0 1 9 7 5}{0 . 0 4 / 1 . 0 4} = 1 5. 5 4 8 6 6 \\ \end{array}
$$

Discounting for 20 years,

$$
\begin{array}{l} { } _ { 2 0 } E _ { 4 5 } = \frac { 5 5 } { 7 5 } \left( \frac { 1 } { 1 . 0 4 ^ { 2 0 } } \right) = 0 . 3 3 4 6 8 4 \\ { } _ { 2 0 | } \bar { a } _ { 4 5 } = ( 0 . 3 3 4 6 8 4 ) ( 1 5 . 5 4 8 6 6 ) = 5 . 2 0 3 8 8 3 \\ \end{array}
$$

A premium annuity-due of 1 per year has expected present value

$$
\begin{array}{l} A _ {4 5: \underline {{2 0}} |} = \frac {1 - (1 / 1 . 0 4 ^ {2 0})}{7 5 (0 . 0 4)} + 0. 3 3 4 6 8 4 = 0. 5 1 5 8 8 8 \\ \bar {a} _ {4 5: \underline {{2 0}} |} = \frac {1 - 0 . 5 1 5 8 8 8}{0 . 0 4 / 1 . 0 4} = 1 2. 5 8 6 9 1 \\ \end{array}
$$

The premium is therefore

$$
P = \frac {1 0 0 0 (5 . 2 0 3 8 8 3)}{1 2 . 5 8 6 9 1} = 4 1 3. 4 4
$$

The future losses are graphed in Figure 32.5. After collecting two premiums, the loss will be less than  $-500$ . After that, the future loss won't be higher than  $-500$  until the present value of the annuity payments is equal to the present value of all 20 premiums minus 500. Let's calculate the present value of 20 premiums, and then solve for  $K_{45}$  such that the present value of annuity payments is high enough.

$$
\mathrm {P V} \text {o f} 2 0 \text {p r e m i u m s} = 4 1 3. 4 4 \bar {a} _ {\overline {{2 0}} |} = 4 1 3. 4 4 \left(\frac {1 - 1 / 1 . 0 4 ^ {2 0}}{0 . 0 4 / 1 . 0 4}\right) = 4 1 3. 4 4 (1 4. 1 3 3 9) = 5 8 4 3. 4 8
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 673 -->

32.1. PROBABILITIES

![img-9.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p673-i0-img-9.jpeg)
Figure 32.5: Pattern of future losses in Example 32F

and for the loss to be less than $-500$, we need

$$
1000_{20} \bar{a}_{\overline{K_{45}-19\underline{\mathbf{n}}}} - 5843.48 < -500
$$

$$
1000 \frac{v^{20} - v^{K_{45}+1}}{0.04 / 1.04} < 5343.48
$$

Let's solve this.

$$
v^{20} - v^{K_{45}+1} < (5.34348) \left(\frac{0.04}{1.04}\right) = 0.205518
$$

$$
v^{K_{45}+1} > \frac{1}{1.04^{20}} - 0.205518 = 0.250868
$$

$$
K_{45} + 1 < \frac{\ln 0.250868}{-\ln 1.04} = 35.26
$$

Thus the loss will be greater than $-500$ if the annuitant survives 35 years. The probability of the annuitant surviving at least 1 year but not 35 years, under a uniform distribution, is $(35 - 1)/75 = \boxed{0.45333}$.

## 32.1.4 Gross future loss

Taking expenses into account doesn't make the calculation harder if the expenses occur at the same time as the premiums, since then the pattern of profits doesn't change.

EXAMPLE 32G For a fully discrete 20-year endowment insurance of 1000 on (60):

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) Gross premiums are determined by the equivalence principle.
iv) Expenses are $55\%$ of first year premium, $5\%$ of renewal premium, plus initial expenses of 100 and renewal expenses of 2 paid at the beginning of each year except the first.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 674 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

Calculate the probability that the gross future loss at issue will be negative.

SOLUTION: The premium is

$$
\begin{array}{l}
G \bar{a}_{60: \overline{\mathrm{SM}}} = 1000 A_{60: \overline{\mathrm{SM}}} + 0.05 G \bar{a}_{60: \overline{\mathrm{SM}}} + 0.5 G + 2 \bar{a}_{60: \overline{\mathrm{SM}}} + 98 \\
G = \frac{1000 A_{60: \overline{\mathrm{SM}}} + 2 \bar{a}_{60: \overline{\mathrm{SM}}} + 98}{0.95 \bar{a}_{60: \overline{\mathrm{SM}}} - 0.5} \\
= \frac{410.40 + 2(12.3816) + 98}{0.95(12.3816) - 0.5} = 47.3396
\end{array}
$$

The loss will be negative if death occurs late. Let's calculate the time $x$ at which the loss is 0.

$$
\begin{array}{l}
1000 v^x + 98 + 2 \bar{a}_{\overline{\mathrm{31}}} + 0.5(47.3396) - 0.95(47.3396) \bar{a}_{\overline{\mathrm{31}}} = 0 \\
1000 v^x + 121.6698 - (0.95(47.3396) - 2) \left( \frac{1 - v^x}{0.05 / 1.05} \right) = 0 \\
1000 v^x + 121.6698 - 42.9726 \left( \frac{1.05}{0.05} \right) (1 - v^x) = 0 \\
1000 v^x + 121.6698 - 902.425 + 902.425 v^x = 0 \\
1902.425 v^x - 780.755 = 0 \\
v^x = 0.41040 \\
x = \frac{\ln 0.41040}{-\ln 1.05} = 18.25
\end{array}
$$

The loss is negative if death occurs after 18 years, or after age 78. The probability of survival to 78 is $l_{78} / l_{60} = 80,006.2 / 96,634.1 = \boxed{0.8279}$.

## 32.2 Percentiles

Since future loss for whole life, term, and endowment insurances is a monotonically decreasing function, the $100p^{\text{th}}$ percentile of the future loss corresponds to the $1 - 100p^{\text{th}}$ percentile of the survival distribution.

EXAMPLE 32H For a fully continuous insurance of 1 on Kevin:

i) $\delta = 0.06$

ii) $\mu = \begin{cases} 0.01 &amp; t \leq 20 \\ 0.02 &amp; t > 20 \end{cases}$

Calculate the annual premium so that the probability of a positive future loss is $25\%$.

SOLUTION: We want the future loss to be less than 0 for $75\%$ of the time, which means that the $75^{\text{th}}$ percentile of the future loss should be 0. The $75^{\text{th}}$ percentile of the future loss is the loss that occurs if Kevin survives up to the $25^{\text{th}}$ percentile of his future lifetime. Let's calculate that. Using $(x)$ for Kevin, the $25^{\text{th}}$ percentile of future lifetime is the $t$ for which $t q_x = 0.25$ or $t p_x = 0.75$. Survival probability for 20 years is

$$
20 p_x = e^{-0.01(20)} = 0.8187
$$

which is higher than 0.75, so $t$ must be greater than 20. For $t > 20$,

$$
\begin{array}{l}
t p_x = 20 p_{x t - 20} p_{x + 20} \\
= e^{-0.2} e^{-0.02(t - 20)} = 0.75 \\
\end{array}
$$

$$
\begin{array}{l}
e^{-0.02t} = 0.75 e^{-0.2} \\
0.02t = 0.2 - \ln 0.75 \\
t = 10 - 50 \ln 0.75 = 24.3841
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 675 -->

EXERCISES FOR LESSON 32
653

Table 32.1: Summary of concepts in this lesson

- For level benefit or decreasing benefit insurance, the loss at issue decreases with time for whole life, endowment, and term insurances. To calculate the probability that the loss at issue is less than something, calculate the probability that survival time is greater than something.
- For level benefit or decreasing benefit deferred insurance, the loss at issue decreases during the deferral period, then jumps at the end of the deferral period and declines thereafter.

- To calculate the probability that the loss at issue is greater than a positive number, calculate the probability that survival time is less than something minus the probability that survival time is less than the deferral period.
- To calculate the probability that the loss at issue is greater than a negative number, calculate the probability that survival time is less than something that is less than the deferral period, and add that to the probability that survival time is less than something that is greater than the deferral period minus the probability that survival time is less than the deferral period.

- For a deferred annuity with a single premium, the loss at issue is a negative constant during the deferral period, then increases. If regular premiums are payable during the deferral period, the loss at issue decreases until the end of the deferral period and increases thereafter.

Let $P$ be the annual premium we are trying to calculate. The loss for $T = 24.3841$ is the present value of the benefit paid if death occurs at that time minus present value of the premiums collected. Note that $\mu$ is not used in this calculation.

$$
\begin{array}{l}
0L = v^{24.3841} - P\bar{a}_{24.3841} \\
= e^{-0.06(24.3841)} - P\left(\frac{1 - e^{-0.06(24.3841)}}{0.06}\right) \\
= 0.231530 - P(12.807835)
\end{array}
$$

Setting this expression equal to 0, we get $P = 0.231530 / 12.807835 = \boxed{0.018077}$.

---

# Exercises

32.1. For a fully continuous whole life insurance of 1000 on (40), you are given

i) $l_{x} = 1 - x / 100, 0 \leq x \leq 100$
ii) $\delta = 0.03$
iii) Premiums are payable for 20 years.
iv) The annual premium is 25.

Calculate the probability that the future loss is greater than 0.

32.2. For a fully continuous 20-year deferred 40-year term life insurance policy of 1000 on (35), you are given

i) $\mu_{35 + t} = 0.02$
ii) $\delta = 0.05$
iii) The premium is payable for 60 years and is determined by the equivalence principle.

Calculate the probability that the future loss is greater than $-10$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 676 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

32.3. The Economical Life Insurance Company has designed a whole life insurance product with the following features:

i) Death benefits for each unit purchased are 2000 if death occurs during the first 20 years, 1000 if death occurs thereafter.
ii) Death benefits are payable at the moment of death.
iii) Premiums are level and payable at the beginning of each year.
iv) The premium has been set so that the expected value of the future loss is $-10$.
v) It is assumed that $\mu = 0.01$ in all years.
vi) $\delta = 0.04$

Calculate the probability that the future loss will be no more than $-10$.

32.4. For a fully discrete 20-year endowment insurance of 1 on (65), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) Premiums are calculated using the equivalence principle.
iii) $i = 0.05$

Calculate the $75^{\text{th}}$ percentile of $0L$.

32.5. For a fully discrete 20-year term insurance of 1 on (65), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) Premiums are calculated according to the equivalence principle.
iii) $i = 0.05$.
iv) $0L$ is the present value of the loss at issue.

Calculate the $75^{\text{th}}$ percentile of $0L$.

32.6. For a fully continuous whole life insurance of 1, you are given:

i) $\mu_{x} = 0.01$ for all $x$.
ii) $\delta = \begin{cases} 0.05 &amp; 0 \leq t \leq 20 \\ 0.04 &amp; t > 20 \end{cases}$

Calculate the lowest annual premium required so that the probability of the future loss being above zero is no more than $25\%$.

32.7. For a fully discrete whole life insurance of 1000 on (65),

i) Mortality follows a uniform distribution with $\omega = 100$.
ii) $i = 0.03$
iii) Expenses are $80\%$ of premium plus 50 in the first year, $5\%$ of premium plus 5 in renewal years.
iv) The gross premium is calculated using the equivalence principle.

Calculate the probability that the gross future loss is greater than 0.

32.8. For a 10-year deferred annuity-due of 1000 per year on (55):

i) $l_{x} = 1000(120 - x), x < 100$.
ii) Premiums of 1200 are payable at the beginning of each year for ten years.
iii) $d = 0.04$

Calculate the probability that the future loss on the annuity will be greater than 0.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 677 -->

EXERCISES FOR LESSON 32
655

32.9. For a single premium 20-year deferred whole life annuity-due on (40):
i) Mortality is uniformly distributed with $\omega = 120$.
ii) The annuity pays 1 per year starting at age 60.
iii) The net single premium is determined using the equivalence principle.
iv) $i = 0.06$.

Calculate the probability that the loss at issue is greater than 0.

32.10. For a 10-year deferred continuous annuity of 100 per year on (55):
i) Continuous premiums of 200 per year are paid during the first 10 years.
ii) $\mu_{x + t} = 0.01, t > 0$
iii) $\delta = 0.04$

Calculate the probability that the net future loss is greater than 0.

32.11. For a fully discrete whole life insurance of 10,000 on (30):
i) Mortality is uniformly distributed, with a limiting age of 110.
ii) $i = 0.04$.
iii) Expenses are as follows:

|   | Percent of Premium | Per 1000 Insurance | Per Policy  |
| --- | --- | --- | --- |
|  First year | 50% | 4.50 | 30.00  |
|  Renewal | 5% | 0.50 | 4.00  |

iv) The gross premium is 320.

Calculate the probability of a positive loss.

Use the following information for questions 32.12 through 32.14:

$L(\pi)$ is the future loss random variable for a fully discrete whole life insurance of 1000 with level annual premium $\pi$ issued to (25).

You are given:
i) Mortality is uniformly distributed with $\omega = 100$.
ii) $i = 0.05$

32.12. [150-S89:A2(a)] Calculate the premium, $\pi_{a}$, such that the distribution of $L(\pi_{a})$ has mean zero.

32.13. [150-S89:A2(b)] Calculate the lowest premium, $\pi_{b}$, such that the probability is less than 0.25 that the loss, $L(\pi_{b})$, is positive.

32.14. [150-S89:A2(c)] Calculate $\mathbf{E}[L(\pi_b)]$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 678 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

32.15. [CAS4A-F98:20] (2 points) Consider a 100,000 whole life insurance policy issued to (30). The benefit is payable at the time of death. The premium is $\pi_{b}$, payable continuously.

The force of mortality is constant, $\mu = 0.015$, and the force of interest is constant, $\delta = 0.05$.

For this individual policy, determine the premium such that the probability is 0.5 that the loss, $L(\pi_b)$, is positive.

(A) Less than 500
(B) At least 500, but less than 833
(C) At least 833, but less than 1,167
(D) At least 1,167, but less than 1,500
(E) At least 1,500

32.16. [3-F00:16, 150-83-96:4] For a fully discrete whole life insurance of 10,000 on (30):

i) $\pi$ denotes the annual premium and $L(\pi)$ denotes the loss-at-issue random variable for this insurance.
ii) Mortality follows the Standard Ultimate Life Table.
iii) $i = 0.05$

Calculate the lowest premium, $\pi'$, such that the probability is less than 0.5 that the loss $L(\pi')$ is positive.

32.17. [150-S98:2] For a fully continuous 30-year term insurance of 1 on (50), you are given:

i) $\delta = 0.05$
ii) $\mu_{50 + t} = 1 / (70 - t), 0 \leq t < 70.$
iii) $P$ is the least annual premium such that the insurer's probability of a positive financial loss is at most 0.20.

Calculate $P$.

(A) 0.046
(B) 0.047
(C) 0.048
(D) 0.049
(E) 0.050

Use the following information for questions 32.18 and 32.19:

$\pi$ is the annual net premium payable for a semicontinuous whole life insurance of 1 with death benefits payable at the moment of death of (45).

$L(\pi)$ is the future loss random variable for one such policy.

You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$
iii) Deaths are uniformly distributed over each year of age.

32.18. [150-S91:A4(a)] Calculate the premium $\pi_{a}$ in accordance with the equivalence principle.
32.19. [150-S91:A4(b)] Calculate the premium $\pi_{b}$ such that the median of the distribution of $L(\pi_{b})$ is $-0.1$.

Additional old SOA Exam LTAM questions: S19:14

Multiple choice sample questions: 6.3, 6.42, 6.45

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 679 -->

EXERCISE SOLUTIONS FOR LESSON 32
657

# Solutions

32.1. The future loss is

$$
{ } _ { 0 } L = 1 0 0 0 e ^ { - 0 . 0 3 T _ { 4 0 } } - 2 5 \left( \frac { 1 - e ^ { - 0 . 0 3 \min ( T _ { 4 0 } , 2 0 ) } } { 0 . 0 3 } \right)
$$

Note that  $\tilde{a}_{\overline{201}} = (1 - e^{-0.6}) / 0.03 = 15.0396$ . If  $T_{40} = 20$ , the future loss is  $1000e^{-0.6} - 25(15.0396) = 172.82 > 0$ , so the  $T_{40}$  that makes the future loss equal to 0 is greater than 20. Therefore, we want  $T_{40}$  to satisfy the following equation:

$$
\begin{array}{l} 1 0 0 0 e ^ {- 0. 0 3 T _ {4 0}} - 2 5 (1 5. 0 3 9 6) = 0 \\ 1 0 0 0 e ^ {- 0. 0 3 T _ {4 0}} = 3 7 5. 9 9 \\ T = - \frac {\ln 0 . 3 7 5 9 9}{0 . 0 3} = 3 2. 6 0 6 4 \\ \end{array}
$$

The probability that  $T_{40}$  is less than 32.6064 is

$$
\Pr \left(T _ {4 0} <   3 2. 6 0 6 4\right) = _ {3 2. 6 0 6 4} / f _ {4 0} = \frac {3 2 . 6 0 6 4}{6 0} = \boxed {0. 5 4 3 4}
$$

32.2. Based on the equivalence principle, the expected present value of a 20-year deferred term life insurance policy is

$$
{ } _ { 2 0 | 4 0 } \tilde { A } _ { 3 5 } = \frac { 0 . 0 2 } { 0 . 0 2 + 0 . 0 5 } \left( e ^ { - 2 0 ( 0 . 0 7 ) } - e ^ { - 6 0 ( 0 . 0 7 ) } \right) = 0 . 0 6 6 1 7 2
$$

and the expected present value of a premium annuity of 1 per year is

$$
\tilde {a} _ {3 5; \overline {{6 0 1}}} = \frac {1 - e ^ {- 6 0 (0 . 0 7)}}{0 . 0 2 + 0 . 0 5} = 1 4. 0 7 1 4 9
$$

so the net premium is  $1000(0.066172) / 14.07149 = 4.70255$ . The future loss starts off at 0 and decreases until  $T_{35} = 20$ , then jumps above 0 and decreases thereafter. We need to calculate the time  $t_1 < 20$  such that the premium annuity is less than 10.

$$
\begin{array}{l} 4. 7 0 2 5 5 \tilde {a} _ {\overline {{t _ {1 1}}}} = 1 0 \\ 4. 7 0 2 5 5 \left(\frac {1 - e ^ {- 0 . 0 5 t _ {1}}}{0 . 0 5}\right) = 1 0 \\ e ^ {- 0. 0 5 t _ {1}} = 1 - \frac {0 . 0 5 (1 0)}{4 . 7 0 2 5 5} = 0. 8 9 3 6 7 5 \\ \Pr \left(T _ {3 5} <   t _ {1}\right) = 1 - e ^ {- 0. 0 2 t _ {1}} \\ = 1 - 0. 8 9 3 6 7 5 ^ {0. 0 2 / 0. 0 5} = 0. 0 4 3 9 7 \\ \end{array}
$$

We need to calculate the time  $t_2 > 20$  such that the future loss is equal to -10.

$$
\begin{array}{l} 1 0 0 0 e ^ {- 0. 0 5 t _ {2}} - 4. 7 0 2 5 5 \left(\frac {1 - e ^ {- 0 . 0 5 t _ {2}}}{0 . 0 5}\right) = - 1 0 \\ 1 0 9 4. 0 5 e ^ {- 0. 0 5 t _ {2}} - 9 4. 0 5 = - 1 0 \\ e ^ {- 0. 0 5 t _ {2}} = \frac {8 4 . 0 5}{1 0 9 4 . 0 5} = 0. 0 7 6 8 2 5 \\ \Pr (2 0 <   T _ {3 5} <   t _ {2}) = e ^ {- 2 0 (0. 0 2)} - 0. 0 7 6 8 2 5 ^ {0. 0 2 / 0. 0 5} = 0. 3 1 2 0 8 \\ \end{array}
$$

The answer is  $0.04397 + 0.31208 = \boxed{0.35603}$ .

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 680 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

32.3. The insurance can be treated as a sum of a whole life insurance of 1000 and a 20-year term insurance of 1000. The EPV of one unit of insurance is

$$
A = 1000 \left( \frac{0.01}{0.01 + 0.04} + \frac{0.01}{0.01 + 0.04} \left(1 - e^{-20(0.01 + 0.04)}\right) \right) = 326.42
$$

The expected present value of a life annuity-due under constant force of mortality is

$$
\frac{1 + i}{q + i} = \frac{e^{0.04}}{1 - e^{-0.01} + e^{0.04} - 1} = 20.5042
$$

The premium $P$ satisfies

$$
326.42 - 20.5042P = -10
$$

$$
P = \frac{336.42}{20.5042} = 16.4074
$$

The future loss decreases monotonically, so the future loss will be no more than $-10$ if $T_x$ is high enough. Let's calculate the future loss if $T_x = 20$ and the benefit is 2000 so that we'll know which benefit to use. Note that $d = (e^{0.04} - 1) / e^{0.04} = 0.039211$.

$$
2000 v^{20} - 16.4074 \left( \frac{1 - v^{20}}{d} \right) = 2000 e^{-0.8} - \frac{16.4074}{0.039211} (1 - e^{-0.8}) = 668.24
$$

Therefore to get a future loss of $-10$ we must have $T_x > 20$, and in fact, if $T_x$ is an integer, it must satisfy

$$
1000 v^{T_x} - P \bar{a}_{T_x} = -10
$$

$$
1000 e^{-0.04 T_x} - 16.4074 \left( \frac{1 - e^{-0.04 T_x}}{0.039211} \right) = -10
$$

$$
1000 e^{-0.04 T_x} - 418.44 \left(1 - e^{-0.04 T_x}\right) = -10
$$

$$
e^{-0.04 T_x} = \frac{408.44}{1418.44} = 0.287950
$$

$$
T_x = - \frac{\ln 0.287950}{0.04} = 31.12
$$

We assumed $T_x$ was an integer, but we got a non-integral $T_x$. However, this calculation does show that the loss at issue is greater than $-10$ for $T_x = 30$, since $v^{30}$ is greater than $v^{31.12}$ and $\bar{a}_{[1]}$ is less than $(1 - e^{-0.04^{31.12}}) / d$. Thus we only need to verify that for $T_x = 31$, the loss at issue is less than $-10$. At $T_x = 31$, 32 premiums are collected, so

$$
1000 e^{-0.04(31)} - 16.4074 \left( \frac{1 - e^{-0.04(32)}}{0.039211} \right) = -12.7163
$$

Thus the loss at issue is less than $-10$ as soon as the $32^{\mathrm{nd}}$ premium is collected, or whenever $T_x \geq 31$. The probability $\operatorname*{Pr}(T_x \geq 31) = e^{-0.01(31)} = \boxed{0.7334}$.

32.4. The later the endowment is paid, the lower the loss. So we must find $T_{65}$ such that there is a $75\%$ chance that survival will be past $T$. We must find $x$ such that $l_x = 0.75 l_{65} = 0.75(94,579.7) = 70,934.8$. Death occurs between age 81 and age 82. The loss is then the present value of 1 paid 17 years from now, minus a 17-year certain annuity-due of premiums. We calculate the premium and then the loss:

$$
P = \frac{A_{65:201}}{\bar{a}_{65:201}} = \frac{0.43371}{11.8920} = 0.036471
$$

$$
\bar{a}_{[7]} = \frac{1 - (1/1.05^{17})}{0.05/1.05} = 11.8378
$$

$$
\begin{aligned}
&amp;_0 L = \frac{1}{1.05^{17}} - P \bar{a}_{[7]} \\
&amp;= 0.43630 - (0.036471)(11.8378) = \boxed{0.00456}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 681 -->

EXERCISE SOLUTIONS FOR LESSON 32
659

32.5. As in the previous exercise, the loss decreases as survival time increases, so the 75th percentile will occur for deaths at age 81 (i.e., between 81 and 82). However, the premium is different.

$$
\begin{array}{l}
A_{65:201}^{1} = A_{65:201} - 20E_{65} = 0.43371 - 0.24381 = 0.18990 \\
P = \frac{A_{65:201}^{1}}{\bar{a}_{65:201}} = \frac{0.18990}{11.8920} = 0.015969 \\
_{0}L = v^{17} - P\bar{a}_{\overline{171}} \\
= 0.43630 - 0.015969(11.8378) = \boxed{0.24726}
\end{array}
$$

32.6. The future loss monotonically decreases as a function of $T_x$, time at death. Thus if we set the annual premium such that at the 25th percentile of $T_x$ we break even, then the probability of a future loss will be 25%. The future loss is greater than 0 only when survival time is less than the 25th percentile of $T_x$.

The 25th percentile of $T_x$ is solved for:

$$
\begin{array}{l}
e^{-0.01T_x} = 0.75 \\
0.01T_x = -\ln(0.75) \\
T_x = 28.7682
\end{array}
$$

For this $T_x$, the present value of the benefit is

$$
e^{-20(0.05) - 8.7682(0.04)} = 0.259052
$$

The present value of the annuity can be computed using annuity-certain formulas or by integration. By integration:

$$
\int_{0}^{20} e^{-0.05t} dt + e^{-1} \int_{0}^{8.7682} e^{-0.04t} dt = 20(1 - e^{-1}) + 25e^{-1} \left(1 - e^{-0.04(8.7682)}\right) = 15.36311
$$

Alternatively, by annuity-certain formulas, we must split the annuity into a 20-year annuity and a 20-year deferred 8.7682-year annuity. The first annuity has interest rate 0.05:

$$
\bar{a}_{\overline{20}|0.05} = \frac{1 - e^{-0.05(20)}}{0.05} = 12.64241
$$

The second annuity has interest rate 0.04:

$$
\bar{a}_{\overline{8.7682}|0.04} = \frac{1 - e^{-0.04(8.7682)}}{0.04} = 7.39562
$$

The second annuity is deferred for 20 years at a 5% interest rate, so the total value of the 28.7682-year annuity is $12.64241 + e^{-20(0.05)}(7.39562) = 15.36311$. If you mistakenly thought that a 4% interest rate should be used for discounting, review the material around Examples 14C through 14E.

The premium to make the loss zero when $T_x = 28.7682$ is $0.259052 / 15.36311 = \boxed{0.016862}$.

32.7. First calculate the gross premium.

$$
\begin{array}{l}
A_{65} = \frac{1 - (1/1.03^{35})}{0.03(35)} = 0.613921 \\
\bar{a}_{65} = \frac{1 - 0.613921}{0.03/1.03} = 13.2554 \\
P = \frac{1000A_{65} + 5\bar{a}_{65} + 45}{0.95\bar{a}_{65} - 0.75} \\
= \frac{613.921 + 5(13.2554) + 45}{0.95(13.2554) - 0.75} = 61.2362
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 682 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

Now calculate the time $x$ for which the gross future loss is 0.

$$
\begin{array}{l}
1000v^x + 61.2362(0.75) + (5 - 61.2362(0.95)) \left(\frac{1 - v^x}{0.03 / 1.03}\right) + 45 = 0 \\
1000v^x + 45.9272 - 1825.654(1 - v^x) + 45 = 0 \\
2825.645v^x - 1734.73 = 0 \\
v^x = \frac{1734.73}{2825.645} = 0.613921 \\
x = \frac{\ln 0.613921}{-\ln 1.03} = 16.51 \\
\end{array}
$$

Future loss is greater than 0 if death occurs in the first 16 years. The probability of that is $16 / (100 - 65) = \boxed{0.457}$.

Notice that $v^x = A_{65}$. This is in accordance with the shortcut mentioned on page 647. So we didn't have to calculate the premium. We could've just calculated $A_{65}$, set $v^x = A_{65}$, and solve for $x$, saving a lot of work.

32.8. The future loss is negative during the first 10 years and is positive only after enough payments are made. First let's calculate how many payments are needed to make the future loss positive.

$$
\begin{array}{l}
1000(\bar{a}_{\overline{\Pi}} - \bar{a}_{\overline{\Pi 0}}) - 1200\bar{a}_{\overline{\Pi 0}} = 0 \quad t > 10 \\
2200\left(\frac{1 - 0.96^{10}}{0.04}\right) - 1000\left(\frac{1 - 0.96^t}{0.04}\right) = 0 \\
\end{array}
$$

Multiplying through by 0.04,

$$
\begin{array}{l}
737.3682 - 1000 + 1000(0.96^t) = 0 \\
t = (\ln 0.26263) / (\ln 0.96) = 32.75 \\
\end{array}
$$

So the future loss is 0 at time 32.75. This means that if the annuitant receives the payment associated with the $33^{\mathrm{rd}}$ year, the one paid at the beginning of the $33^{\mathrm{rd}}$ year, the future loss will be positive. The probability of that is the probability of surviving 32 years, or $1 - 32 / (120 - 55) = \boxed{0.5077}$.

32.9. Calculate the net single premium.

$$
\begin{array}{l}
A_{60} = \frac{1 - 1 / 1.06^{60}}{60(0.06)} = 0.269357 \\
\bar{a}_{60} = \frac{1 - 0.269357}{0.06 / 1.06} = 12.90802 \\
{}_{20}E_{40} = {}_{20}p_{40} v^{20} = \frac{0.75}{1.06^{20}} = 0.233854 \\
{}_{20}\bar{a}_{40} = (0.233854)(12.90802) = 3.018587 \\
\end{array}
$$

We need survival time $t$ such that the payments on the annuity have present value 3.018587.

$$
\begin{array}{l}
\frac{v^{20} - v^t}{0.06 / 1.06} = 3.018587 \\
0.311805 - v^t = 3.018587 \left(\frac{0.06}{1.06}\right) = 0.170863 \\
v^t = 0.311805 - 0.170863 = 0.140942 \\
t = -\frac{\ln 0.140942}{\ln 1.06} = 33.63 \\
\end{array}
$$

The loss at issue is greater than 0 if the annuitant survives 33 years. The probability of that is $1 - 33 / 80 = \boxed{0.5875}$.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 683 -->

EXERCISE SOLUTIONS FOR LESSON 32
661

32.10. The present value of the premiums (not the expected present value; rather, the present value given that the annuitant survives 10 years) is

$$
200 \bar{a}_{\overline{101}} = 60 \left(\frac{1 - e^{-0.4}}{0.04}\right) = 1648.40
$$

We need to calculate survival time $t$ for which the annuity payments have this present value.

$$
100 \left(\frac{v^{10} - v^t}{0.04}\right) = 1648.40
$$

$$
e^{-0.4} - e^{-0.04t} = 0.659360
$$

$$
e^{-0.04t} = 0.010960
$$

$$
t = -\frac{\ln 0.010960}{0.04} = 112.83733
$$

The probability of surviving 112.8373 years is $e^{-0.01(112.8373)} = \boxed{0.3236}$.

32.11. The loss for death in year $k$ is

$$
\begin{array}{l}
_0 L = 10,000 v^k + (10(0.50) + 4) \bar{a}_{\overline{k1}} + (10(4) + 26) - 0.95(320) \bar{a}_{\overline{k1}} + 0.45(320) \\
= 10,000 v^k - 295 \left(\frac{1 - v^k}{0.04/1.04}\right) + 210 \\
= 17,670 v^k - 7,460 \\
\end{array}
$$

Setting this equal to 0,

$$
\begin{array}{l}
v^k = \frac{7460}{17,670} = 0.42218 \\
k = -\frac{\ln 0.42218}{\ln 1.04} = 21.9862 \\
\end{array}
$$

The loss will be positive if death occurs in year 21 or earlier. The probability of that is $_{21} q_{30} = 21/80 = \boxed{0.2625}$.

32.12. The requested premium $\pi_a$ is the premium calculated according to the equivalence principle. As usual for the uniform distribution:

$$
\begin{array}{l}
A_{25} = \frac{a_{751}}{75} \\
= \frac{1}{75} \left(\frac{1 - \left(\frac{1}{1.05}\right)^{75}}{0.05}\right) = 0.259800 \\
\end{array}
$$

$$
\begin{array}{l}
\pi_a = \frac{1000 d A_x}{1 - A_x} \\
= \frac{\frac{1000}{21} (0.259800)}{1 - 0.259800} = \boxed{16.7136} \\
\end{array}
$$

32.13. We must pick $k$ such that $\operatorname{Pr}(K_{25} \leq k) < 0.25$, or $\frac{k}{75} < 0.25$, or $k < 18.75$. But $k$ is an integer. If we set the premium to break even when $k = 19$, then a loss will only occur when $k \leq 18$. When $k = 19$, the present value of the insurance benefit is $1000 / 1.05^{19} = 395.734$ and the present value of the annuity is $\frac{(1 - (1/1.05)^{19})(1.05)}{0.05} = 12.6896$. The premium is therefore $\pi_b = 395.734 / 12.6896 = \boxed{31.1857}$.

32.14. We calculated $A_{25} = 0.259800$ in exercise 32.12 and $\pi_b = 31.1857$.

$$
\mathbf{E}[L(\pi_b)] = 1000 A_{25} - \pi_b \bar{a}_{25} = 1000(0.259800) - 31.1857 \left(\frac{(1 - 0.259800)(1.05)}{0.05}\right) = \boxed{-224.96}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 684 -->

32. PREMIUMS: PROBABILITIES AND PERCENTILES OF FUTURE LOSS

32.15. The $50^{\text{th}}$ percentile of survival time is the $t$ for which

$$
\begin{array}{l}
e^{-0.015t} = 0.5 \\
t = -\frac{\ln 0.5}{0.015} = 46.2098 \\
\end{array}
$$

The loss at this time $t$ is

$$
100,000e^{-0.05(46.2098)} - P\left(\frac{1 - e^{-0.05(46.2098)}}{0.05}\right) = 9921.26 - 18.015749P
$$

So the answer is $9921.26 / 18.015749 = \boxed{550.70}$. (B)

32.16. In the Standard Ultimate Life Table, $l_{50} = 99,722.30$. The median age to which $(x)$ survives is the age $x$ at which $l_x = 0.5(99,722.30) = 49,863.65$. This happens at between ages 88 and 89. The probability of a death before age 89 is greater than a half, but the probability of a death before age 88 is less than a half. To make the probability less than 0.5, we must set the premium so that the loss is zero if death occurs between ages 88 and 89. The present value of the death benefit is then $10,000 / 1.05^{59} = 562.13$. The present value of a unit premium annuity-due is then $\frac{1 - (1 / 1.05)^{59}}{0.05 / 1.05} = 19.8195$. The premium is $562.13 / 19.8195 = \boxed{28.36}$.

32.17. The earlier the death, the greater the loss. Therefore, we set the premium to break even at the $20^{\text{th}}$ percentile of survival time $T_{50}$. Since mortality is uniformly distributed, this occurs $20\%$ of the way from age 50 to 120, or after 14 years, at age 64. To break even if death occurs at age 64:

$$
\begin{array}{l}
v^{14} = P \bar{a}_{\overline{14}} \\
e^{-0.05(14)} = P\left(\frac{1 - e^{-0.05(14)}}{0.05}\right) \\
P = \frac{0.05e^{-0.7}}{1 - e^{-0.7}} \\
= \frac{0.05(0.496585)}{1 - 0.496585} = \boxed{0.04932} \quad \text{(D)} \\
\end{array}
$$

32.18. $\tilde{A}_{45} = 0.15161\left(\frac{0.05}{\ln 1.05}\right) = 0.15537$

$$
\begin{array}{l}
\tilde{a}_{45} = 17.8162 \\
\pi_{a} = \frac{0.15537}{17.8162} = \boxed{0.008721} \\
\end{array}
$$

32.19. Median lifetime at 45 is to the age $x$ such that $l_x = 0.5l_{45} = 0.5(99,033.90) = 49,516.95$. By interpolating (using uniform distribution of deaths), this occurs at age

$$
88 + \frac{50,038.60 - 49,516.95}{50,038.60 - 45,995.60} = 88.1290
$$

or 43.1290 years from issue. The present value of the death benefit is $1.05^{-43.1290} = 0.121935$. The present value of a unit annuity-due certain for 44 years (since it is a discrete annuity) is $(1 - 1.05^{-33}) / (0.05 / 1.05) = 18.54591$. Therefore, the premium is

$$
\begin{array}{l}
0.121935 - 18.54591\pi_{b} = -0.1 \\
\pi_{b} = \frac{0.1 + 0.121935}{18.54591} = \boxed{0.011967} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 685 -->

QUIZ SOLUTIONS FOR LESSON 32
663

# Quiz Solutions

32-1. Since the equivalence principle is used and mortality is exponential, the premium is $1000\mu = 40$. (See the fifth line of Table 28.1). If death occurs by year 15, the future loss is

$$
{}_0L = 1000e^{-0.02T_{80}} - 40\left(\frac{1 - e^{-0.02T_{80}}}{0.02}\right) = 3000e^{-0.02T_{80}} - 2000
$$

The probability that the future loss is greater than 10 is

$$
\Pr(3000e^{-0.02T_{80}} > 2010) = \Pr(e^{-0.02T_{80}} > 0.67) = \Pr\left(T_{80} < -\left(\frac{\ln 0.67}{0.02}\right)\right) = \Pr(T_{80} < 20.02)
$$

However, $20.02 > 15$, is beyond the term period. So the future loss is greater than 10 if and only if death occurs at time 15 or earlier. The probability of that is $1 - e^{-0.04(15)} = \boxed{0.4512}$.

32-2. The future loss is

$$
{}_0L = v^{K_x + 1} - 0.03\left(\frac{1 - v^{K_x + 1}}{0.1/1.1}\right) = 1.33v^{K_x + 1} - 0.33
$$

The probability that this expression is greater than $-0.1$ is

$$
\begin{aligned}
\Pr(1.33v^{K_x + 1} - 0.33 > -0.1) &amp;= \Pr\left(1.1^{-(K_x + 1)} > \frac{0.23}{1.33}\right) \\
&amp;= \Pr\left(K_x + 1 < -\frac{\ln(0.23/1.33)}{\ln 1.1}\right) \\
&amp;= \Pr(K_x + 1 < 18.4120)
\end{aligned}
$$

For $K_x < 17.4120$, death must occur before time 18. Under uniform mortality, $_{18050} = 18/50 = \boxed{0.36}$.

![img-10.jpeg](_assets/Lesson 32 - Premiums - Probabilities and Percentiles of Future Loss/p685-i0-img-10.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 686 -->

^{}[]
