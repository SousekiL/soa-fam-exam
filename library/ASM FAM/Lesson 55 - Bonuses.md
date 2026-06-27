<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 55 Bonuses -->



<!-- page 1069 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 55

# Bonuses

Reading: Loss Models Fifth Edition 8.2–8.5

Exams in the early 2000's used to have bonus questions. To my knowledge, they no longer appear on exams, but these questions give you some practice in manipulating limited expected losses. In fact, one of the old questions from a 2002 exam has survived as a sample question! (See exercise 55.6.) However, you may skip this lesson.

A bonus question goes like this: An agent receives a bonus if his loss ratio is below a certain amount, or a hospital receives a bonus if it doesn't submit too many claims. Usually the losses in these questions follow a two-parameter Pareto distribution with $\alpha = 2$, to make the calculations simple. As I mentioned earlier, the formulas for $\mathbf{E}[X \wedge d]$ are difficult to use for distributions other than exponential, Pareto, and lognormal.

To work out these questions, express the bonus in terms of the earned premium; it'll always be something like $\max(0, c(rP - X))$, where $r$ is the loss ratio, $P$ is earned premium, $X$ is losses, and $c$ is some constant. Then you can pull out $crP$ and write it as $crP - c\min(rP, X) = crP - c(X \wedge rP)$. You then use the tables to calculate the expected value. Since the Pareto with $\alpha = 2$ is used so often for this type of problem, let's write the formula for $\mathbf{E}[X \wedge d]$ down for this distribution:

$$
\mathbf{E}[X \wedge d] = \theta \left(\frac{d}{d + \theta}\right)
$$

EXAMPLE 55A Aggregate losses on an insurance coverage follow a Pareto distribution with parameters $\alpha = 2$, $\theta = 800$. Premiums for this coverage are 500. The loss ratio, $R$ is the proportion of aggregate losses to premiums. If the loss ratio is less than $70\%$, the insurance company pays a dividend of $80\%$ of premiums times the excess of $70\%$ over the loss ratio.

Calculate the expected dividend.

SOLUTION: If we let $X$ be aggregate losses, then $R = X / 500$ and the dividend is

$$
(0.8)(500)(0.7 - R) = 0.8(500) \left(0.7 - \frac{X}{500}\right) = 0.8(350 - X)
$$

when this is above 0. But we have

$$
\begin{array}{l}
\max(0, 0.8(350 - X)) = 0.8 \max(0, 350 - X) \\
= 0.8 \max(350 - 350, 350 - X) \\
= 0.8(350 - \min(350, X)) \\
= 280 - 0.8(X \wedge 350)
\end{array}
$$

So we calculate $\mathbf{E}[X \wedge 350]$, using the formulas from the Loss Models appendix.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 350] = \frac{\theta}{\alpha - 1} \left(1 - \left(\frac{\theta}{\theta + 350}\right)^{\alpha - 1}\right) \\
= 800 \left(1 - \frac{800}{800 + 350}\right) \\
= \frac{(800)(350)}{1150} = 243.48
\end{array}
$$

The expected dividend is then $280 - 0.8(243.48) = 85.22$.

The dividend can be graphed as a function of aggregate losses by noting that



<!-- page 1070 -->

55. BONUSES

1. If aggregate losses are 0, the loss ratio is 0 and the dividend is $(0.8)(0.7 - 0)(500) = 280$.
2. In order for the formula to develop a dividend of zero (before flooring at 0), the loss ratio must be 0.7, which means losses must be $(0.7)(500) = 350$.
3. The dividend formula is linear in aggregate losses, so the graph is a straight line between these two points.

The graph is drawn below.

![img-0.jpeg](_assets/Lesson 55 - Bonuses/p1070-i0-img-0.jpeg)

You may be able to write down the dividend formula, $280 - 0.8(X \wedge 350)$, just by drawing the graph. If not, use the algebraic approach.

# Exercises

55.1. An insurance company purchases reinsurance. Reinsurance premiums are 800,000. The reinsurance company reimburses the insurance company for aggregate reinsured losses and also pays an experience refund to the insurance company if experience is good.

Aggregate reinsured losses follow a Pareto distribution with parameters $\alpha = 2, \theta = 500,000$.

The experience refund is equal to $80\%$ of the excess of reinsurance premiums over aggregate reinsured losses, minus a charge of 200,000. The charge is applied after multiplying the excess by $80\%$. However, the experience refund is never less than 0.

The net cost of the reinsurance contract to the insurance company is the excess of reinsurance premiums over reinsurance payment of losses and experience refunds.

Determine the expected net cost to the insurance company of the reinsurance contract.

55.2. An agent gets a bonus based on product performance. His earned premium is 500,000. Losses follow an exponential distribution with mean 350,000. His bonus is equal to earned premium times a proportion of the excess of $70\%$ over his loss ratio, but not less than zero. The loss ratio is defined as losses divided by earned premium. The proportion is set so that the expected bonus is 20,000.

Determine the proportion.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 1071 -->

EXERCISES FOR LESSON 55
1049

55.3. [3-S00:25] An insurance agent will receive a bonus if his loss ratio is less than 70%. You are given:

i) His loss ratio is calculated as incurred losses divided by earned premium on his block of business.
ii) The agent will receive a percentage of earned premium equal to 1/3 of the difference between 70% and his loss ratio.
iii) The agent receives no bonus if his loss ratio is greater than 70%.
iv) His earned premium is 500,000.
v) His incurred losses have the following distribution:

$$
F(x) = 1 - \left(\frac{600,000}{x + 600,000}\right)^3, \quad x > 0
$$

Calculate the expected value of his bonus.

(A) 16,700
(B) 31,500
(C) 48,300
(D) 50,000
(E) 56,600

55.4. [3-F00:27] Total hospital claims for a health plan were previously modeled by a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 500$.

The health plan begins to provide financial incentives to physicians by paying a bonus of 50% of the amount by which total hospital claims are less than 500. No bonus is paid if total claims exceed 500.

Total hospital claims for the health plan are now modeled by a new Pareto distribution with $\alpha = 2$ and $\theta = K$. The expected claims plus the expected bonus under the revised model equals expected claims under the previous model.

Calculate $K$.

(A) 250
(B) 300
(C) 350
(D) 400
(E) 450

55.5. [3-F02:37] Insurance agent Hunt N. Quotum will receive no annual bonus if the ratio of incurred losses to earned premiums for his book of business is 60% or more for the year. If the ratio is less than 60%, Hunt's bonus will be a percentage of his earned premium equal to 15% of the difference between his ratio and 60%. Hunt's annual earned premium is 800,000.

Incurred losses are distributed according to the Pareto distribution, with $\theta = 500,000$ and $\alpha = 2$.

Calculate the expected value of Hunt's bonus.

(A) 13,000
(B) 17,000
(C) 24,000
(D) 29,000
(E) 35,000

55.6. [SOA3-F03:3, FAM-S Sample Question #14] A health plan implements an incentive to physicians to control hospitalization under which the physicians will be paid a bonus $B$ equal to $c$ times the amount by which total hospital claims are under 400 ($0 \leq c \leq 1$).

The effect the incentive plan will have on underlying hospital claims is modeled by assuming that the new total hospital claims will follow a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 300$.

$$
\mathbf{E}(B) = 100.
$$

Calculate $c$.

(A) 0.44
(B) 0.48
(C) 0.52
(D) 0.56
(E) 0.60

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1072 -->

55. BONUSES

55.7. To encourage maximum performance, your company has a profit sharing program. Your bonus is based on GAAP operating earnings of the company (expressed in millions) as follows:

i) If GAAP operating earnings are 90 or less, your bonus is 0.
ii) If GAAP operating earnings are $P$ and $P > 90$, then your bonus is equal to your salary times $(P - 90)/100$.
iii) There is no maximum for the bonus.

GAAP operating earnings follow a single-parameter Pareto distribution with parameters $\theta = 80$ and $\alpha = 8$. Your salary is 50,000.

Calculate your expected bonus.

55.8. An insurance agent receives no bonus if her loss ratio is higher than $70\%$. Otherwise, she receives a bonus of $25\%$ of her earned premium times the excess of $70\%$ over her loss ratio, defined as losses divided by earned premium, but no more than $10\%$ of her earned premium.

Losses follow a two-parameter Pareto distribution with $\alpha = 2$ and $\theta = 500,000$. The agent's earned premium is 600,000.

Calculate the expected value of her bonus.

55.9. [CAS3-F05:2] An insurance agent gets a bonus based on the underlying losses $L$ from his book of business. $L$ follows a Pareto distribution with parameters $\alpha = 3$ and $\theta = 600,000$. His bonus, $B$, is calculated as $(650,000 - L)/3$ if this quantity is positive and 0 otherwise.

Calculate his expected bonus.

(A) Less than 100,000
(B) At least 100,000, but less than 120,000
(C) At least 120,000, but less than 140,000
(D) At least 140,000, but less than 160,000
(E) At least 160,000

55.10. Earned premium for an insurance coverage is 10,000. An agent gets a bonus of $20\%$ of the amount by which losses are below the level generating a loss ratio of $x$, but the bonus may not be less than 0. The loss ratio is the ratio of losses to earned premium.

Losses follow a Pareto distribution with parameters $\alpha = 2, \theta = 6000$.

The expected value of the bonus is 500.

Determine $x$.

(A) $53\%$
(B) $55\%$
(C) $58\%$
(D) $61\%$
(E) $63\%$

55.11. Earned premium for an insurance coverage is 7,500. An agent gets a bonus of $50\%$ of the amount by which losses are below the level generating a loss ratio of $60\%$ but not less than 0, where the loss ratio is the ratio of losses to earned premium.

Losses on an insurance coverage follow a Pareto distribution with parameters $\alpha = 1, \theta = 5000$.

Determine the expected value of the bonus.

(A) 382
(B) 645
(C) 764
(D) 1068
(E) 1605

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 1073 -->

EXERCISES FOR LESSON 55
1051

55.12. To encourage superior performance, your company offers a bonus based on earnings. The amount of the bonus is:

|  Earnings | Bonus  |
| --- | --- |
|  10 million | 0  |
|  11 million | 10,000  |
|  12 million | 15,000  |

with linear interpolation between each pair of values. The maximum bonus is 15,000 and the minimum is 0.

Earnings follow a single parameter Pareto distribution with parameters $\alpha = 1$ and $\theta = 9,000,000$.

Determine the expected value of the bonus.

(A) 11,300

(B) 11,500

(C) 11,800

(D) 12,000

(E) 12,500

55.13. An agent sells 10,000 of premium. He gets a bonus of $20\%$ of the premium times the excess of $80\%$ over the loss ratio, but not less than 0, where the loss ratio is the quotient of losses over premium.

Losses follow a single-parameter Pareto distribution with $\theta = 4000$, $\alpha = 3$.

Calculate the variance of the agent's bonus.

(A) 70,000

(B) 140,000

(C) 210,000

(D) 280,000

(E) 350,000

## Solutions

55.1. It may help to draw a graph showing the reinsurance company's payment as a function of aggregate losses. If aggregate losses are zero, the experience refund would be $0.8(800,000 - 0) - 200,000 = 440,000$. In order for the experience refund formula to generate $0.80\%$ of the difference between premiums (800,000) and claims would have to be equal to the 200,000 charge, or

$$
\begin{array}{l}
0.8(800,000 - x) = 200,000 \\
640,000 - 0.8x = 200,000 \\
0.8x = 440,000 \\
x = 550,000 \\
\end{array}
$$

The experience refund is a linear function, so we can draw a straight line between $x = 0$ and $x = 550,000$. Figure 55.1 plots the reinsurance company's payment, namely $x$ plus the experience refund, with the experience refund shaded.

We will now derive this algebraically. If aggregate reinsured losses is $X$, then the experience refund is the maximum of 0 and $80\%$ of the excess of 800,000 over $X$ minus 200,000, or

$$
\max(0, 0.8(800,000 - X) - 200,000)
$$

If we let $R$ be the expected value of the experience refund, then $R$ is

$$
\begin{array}{l}
R = \mathbf{E}\left[\max(0, 0.8(800,000 - X) - 200,000)\right] \\
= \mathbf{E}\left[\max(0, 640,000 - 0.8X - 200,000)\right] \\
= \mathbf{E}\left[\max(0, 440,000 - 0.8X)\right] \\
= \mathbf{E}\left[\max(440,000 - 440,000, 440,000 - 0.8X)\right] \\
= \mathbf{E}\left[440,000 - \min(440,000, 0.8X)\right] \\
= 440,000 - \mathbf{E}[0.8X \wedge 440,000] \\
= 440,000 - 0.8\mathbf{E}[X \wedge 550,000] \quad \text{by linearity of expected value} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1074 -->

55. BONUSES

![img-1.jpeg](_assets/Lesson 55 - Bonuses/p1074-i0-img-1.jpeg)
Reinsurance payment in thousands
Figure 55.1: Reinsurance payment in exercise 55.1

and this looks like our graph. Using the Pareto formulas from the Loss Models appendix, we have

$$
\begin{array}{l} \mathbf {E} [ X ] = \frac {\theta}{\alpha - 1} = \frac {500,000}{1} = 500,000 \\ \mathbf {E} [ X \wedge 550,000 ] = \frac {\theta}{\alpha - 1} \left(1 - \left(\frac {\theta}{\theta + x}\right) ^ {\alpha - 1}\right) \\ = \frac {500,000}{1} \left(1 - \frac {500,000}{500,000 + 550,000}\right) \\ = 500,000 \left(\frac {550,000}{1,050,000}\right) = 261,905 \\ R = 440,000 - 0.8(261,905) = 230,476 \\ \end{array}
$$

The reinsurance company receives 800,000 and pays  $X$  plus the experience refund, so the expected net cost is

$$
800,000 - \mathbf {E} [ X ] - R = 800,000 - 500,000 - 230,476 = \boxed{69,524}
$$

55.2. Let the loss variable be  $X$ . The base on which the agent is paid is  $\max(350,000 - X, 0) = 350,000 - X \wedge 350,000$ .

$$
350,000 - \mathbf {E} [ X \wedge 350,000 ] = 350,000 - 350,000 + 350,000 e ^ {- 1} = 128,757.80.
$$

The proportion is then

$$
\frac {20,000}{128,757.80} = \boxed{0.1553}
$$

55.3. The distribution is Pareto with  $\alpha = 3$ ,  $\theta = 600,000$ . The bonus is

$$
\frac {1}{3} \max (0, 350,000 - X) = \frac {1}{3} (350,000 - X \wedge 350,000)
$$

We calculate  $\mathbf{E}[X\wedge 350,000]$

$$
\mathbf {E} [ X \wedge 350,000 ] = \frac {600,000}{2} \left(1 - \left(\frac {600,000}{950,000}\right) ^ {2}\right) = 180,332.41
$$

$$
\mathbf {E} [ \text {bonus} ] = \frac {1}{3} (350,000 - 180,332.41) = \boxed{56,555.86} \tag {E}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1075 -->

EXERCISE SOLUTIONS FOR LESSON 55
1053

55.4. The bonus is $\frac{1}{2}\max(0, 500 - X) = 250 - \frac{1}{2}X \wedge 500$. Current expected claims are 500. We have

$$
500 = K + 250 - \frac{1}{2} \mathbf{E}[X \wedge 500] = K + 250 - \frac{1}{2} \left(\frac{500K}{500 + K}\right)
$$

$$
250 = K - \frac{250K}{500 + K}
$$

$$
(500 + K)(K - 250) = 250K
$$

$$
K^2 + 250K - 250(500) = 250K
$$

$$
K^2 = 250(500) = 125,000
$$

$$
K = \boxed{353.55} \quad (\mathbf{C})
$$

55.5. The bonus is $0.15\max(0, 480,000 - X) = 0.15(480,000 - X \wedge 480,000)$.

$$
\mathbf{E}[X \wedge 480,000] = 500,000 \left(\frac{480,000}{980,000}\right) = 244,898
$$

$$
0.15(480,000 - 244,898) = \boxed{35,265} \quad (\mathbf{E})
$$

55.6. The bonus is $400 - X \wedge 400$. We have

$$
100 = \mathbf{E}(B) = c \left(400 - \mathbf{E}[X \wedge 400]\right)
$$

$$
100 = c \left(400 - 300 \left(\frac{400}{700}\right)\right) = \frac{1600c}{7}
$$

$$
c = \frac{7}{16} = \boxed{0.4375} \quad (\mathbf{A})
$$

55.7. Let your bonus be $X$.

$$
\begin{array}{l}
X = 500 \left(\max(P - 90, 0)\right) \\
= 500 (P - \min(P, 90)) \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}[X] = 500 \left(\mathbf{E}[P] - \mathbf{E}[P \wedge 90]\right) \\
= 500 \left(\frac{8(80)}{7} - \frac{8(80)}{7} + \frac{80^8}{7(90^7)}\right) = \boxed{2505.50}
\end{array}
$$

55.8. The bonus is 60,000 if losses are below 180,000, and $0.25(420,000 - X)$ if losses, $X$, are between 180,000 and 420,000. The bonus is graphed in Figure 55.2. The best way to get an expression for the value of the bonus is to observe that the bonus is 60,000 minus one-quarter of the amount of the loss between 180,000 and 420,000. The expected value of the amount of the loss between 180,000 and 420,000 (this is the amount that an insurance policy with a deductible of 180,000 and a maximum covered loss of 420,000 would pay) is

$$
\mathbf{E}[X \wedge 420,000] - \mathbf{E}[X \wedge 180,000]
$$

so the value of the bonus is

$$
60,000 - 0.25 \mathbf{E}[X \wedge 420,000] + 0.25 \mathbf{E}[X \wedge 180,000]
$$

If you did not observe this, you could derive it algebraically. The expected value of the bonus is

$$
60,000 F(180,000) + 0.25 \int_{180,000}^{420,000} (420,000 - x) f(x) \, dx
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1076 -->

55. BONUSES

![img-2.jpeg](_assets/Lesson 55 - Bonuses/p1076-i0-img-2.jpeg)
Figure 55.2: Bonus in exercise 55.8

In working this out, an important observation is that

$$
\mathbf {E} [ X \wedge d ] = \int_ {0} ^ {d} x f (x) \mathrm {d} x + d (1 - F (d))
$$

and therefore

$$
\begin{array}{l} \int_ {0} ^ {d} x f (x) \mathrm {d} x = \mathbf {E} [ X \wedge d ] - d (1 - F (d)) \\ \int_ {a} ^ {b} x f (x) \mathrm {d} x = \mathbf {E} [ X \wedge b ] - \mathbf {E} [ X \wedge a ] - b (1 - F (b)) + a (1 - F (a)) \\ \end{array}
$$

$$
\begin{array}{l} \text {Answer} = 60,000 F (180,000) + 0.25 (420,000) \left(F (420,000) - F (180,000)\right) \\ - 0.25 \left(\mathbf {E} [ X \wedge 420,000 ] - 420,000 (1 - F (420,000))\right) \\ + 0.25 \left(\mathbf {E} (X \wedge 180,000) - 180,000 (1 - F (180,000))\right) \\ = 60,000 - 0.25 \mathbf {E} [ X \wedge 420,000 ] + 0.25 \mathbf {E} [ X \wedge 180,000 ] \\ \end{array}
$$

Now we evaluate this expression.

$$
\begin{array}{l} \text {Answer} = 60,000 - 0.25 (500,000) \left(\frac {420,000}{920,000}\right) + 0.25 (500,000) \left(\frac {180,000}{680,000}\right) \\ = 60,000 - 0.25 (228,261) + 0.25 (132,353) = \boxed {36,023} \\ \end{array}
$$

55.9. We want

$$
\mathbf {E} \left[ \frac {1}{3} \max  (0, 650,000 - L) \right] = \frac {1}{3} \left[ 650,000 - \mathbf {E} [ L \wedge 650,000 ] \right]
$$

For a Pareto,

$$
\begin{array}{l} \mathbf {E} [ L \wedge 650,000 ] = \frac {\theta}{\alpha - 1} \left(1 - \left(\frac {\theta}{\theta + 650,000}\right) ^ {\alpha - 1}\right) \\ = \frac {600,000}{2} \left(1 - \left(\frac {600,000}{1,250,000}\right) ^ {2}\right) = 230,880 \\ \end{array}
$$

So the expected value of the bonus is  $\frac{650,000 - 230,880}{3} = \boxed{139,707}$ . (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 1077 -->

EXERCISE SOLUTIONS FOR LESSON 55
1055

55.10. If $X$ is the loss random variable, the bonus is $0.2\max(0, 10,000x - X)$ and its expected value is

$$
0.2 \mathbf{E}[\max(0, 10,000x - X)] = 0.2(10,000x - \mathbf{E}[X \wedge 10,000x]) = 500
$$

We divide by 0.2 and by 1000 (to make the numbers easier to handle).

$$
\begin{array}{l}
10x - 0.001\left(\frac{\theta}{\alpha - 1}\right)\left(1 - \left(\frac{\theta}{10,000x + \theta}\right)^{\alpha - 1}\right) = 2.5 \\
10x - 6\left(1 - \frac{6,000}{10,000x + 6,000}\right) = 2.5 \\
10x - 6\left(\frac{10x}{10x + 6}\right) = 2.5 \\
100x^2 + 60x - 60x = 25x + 15 \\
100x^2 - 25x - 15 = 0 \\
x = \frac{25 + \sqrt{625 + 6000}}{200} = \boxed{0.5320} \quad (\mathbf{A})
\end{array}
$$

55.11. The bonus is

$$
0.5\max\left(0, 0.6(7500) - X\right) = 0.5\left(4500 - \min(X, 4500)\right) = 2250 - 0.5(X \wedge 4500)
$$

and its expected value is

$$
\begin{array}{l}
2250 - 0.5\mathbf{E}[X \wedge 4500] = 2250 + 0.5\theta \ln\left(\frac{\theta}{4500 + \theta}\right) \\
= 2250 + 2500 \ln\left(\frac{5000}{9500}\right) = 2250 - 1604.63 = \boxed{645.37} \quad (\mathbf{B})
\end{array}
$$

55.12. The bonus in millions for $X$ expressed in millions is $0.01(X \wedge 11 - X \wedge 10) + 0.005(X \wedge 12 - X \wedge 11)$. The tables for the single parameter Pareto don't work for $\mathbf{E}[X \wedge k]$ for $\alpha = 1$, so we'll calculate it by integrating the survival function from 0 to $k$, assuming $k \geq \theta$.

$$
\begin{array}{l}
\mathbf{E}[X \wedge k] = \int_0^k S(x) \, dx \\
= \int_0^\theta S(x) \, dx + \int_\theta^k S(x) \, dx \\
= \int_0^\theta 1 \, dx + \int_\theta^k \frac{\theta \, dx}{x} \\
= \theta + \theta(\ln k - \ln \theta) = \theta\left(1 + \ln\left(\frac{k}{\theta}\right)\right)
\end{array}
$$

We substitute $\theta = 9$ (in millions).

$$
\begin{array}{l}
\mathbf{E}[\text{bonus}] = 0.01(9)\left((1 + \ln 11/9) - (1 + \ln 10/9)\right) + 0.005(9)\left((1 + \ln 12/9) - (1 + \ln 11/9)\right) \\
= 0.09(0.09531) + 0.045(0.08701) = 0.012493
\end{array}
$$

Multiplying by a million, the answer is $\boxed{12,493}$. (E)

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 1078 -->

55. BONUSES

55.13. If $X$ is losses, then the bonus is

$$
\max \left(0, 0.2(10,000) \left(0.8 - \frac{X}{10,000}\right)\right) = 0.2 \max(0, 8000 - X) = 0.2(8000 - X \wedge 8000)
$$

The variance of the parenthesized expression, since 8000 has no variance, is the variance of $X \wedge 8000$. Using the tables, we calculate the moments.

$$
\begin{array}{l}
\mathbf{E}[X \wedge 8000] = \frac{\alpha \theta}{\alpha - 1} - \frac{\theta^3}{2(8000^2)} \\
= \frac{3(4000)}{2} - \frac{4000^3}{2(8000^2)} = 5500 \\
\end{array}
$$

$$
\begin{array}{l}
\mathbf{E}\left[(X \wedge 8000)^2\right] = \frac{\alpha \theta^2}{\alpha - 2} - \frac{2\theta^3}{8000} \\
= \frac{3(4000^2)}{1} - \frac{2(4000^3)}{8000} = 32,000,000 \\
\end{array}
$$

$$
\operatorname{Var}(X \wedge 8000) = 32,000,000 - 5500^2 = 1,750,000
$$

The variance of $0.2(X \wedge 8000)$ is $0.2^2(1,750,000) = \boxed{70,000}$. (A)

![img-3.jpeg](_assets/Lesson 55 - Bonuses/p1078-i0-img-3.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
