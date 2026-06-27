<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 44 The Black-Scholes-Merton Formula -->



<!-- page 879 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 44

# The Black-Scholes-Merton Formula

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition

## 44.1 The formula

The **Black-Scholes-Merton formula** is a closed-form formula for evaluating the value of a European Option. We have seen in our study of binomial trees that the value of such an option depends purely on the sum of the product of the risk-neutral probability of reaching a node at the end of the tree times the value of the option at that ending node. The fact that European options cannot be exercised early simplifies matters. The Black-Scholes-Merton formula can be seen as the limit of the results of evaluation of binomial trees as the number of periods goes to infinity.

The **assumptions** needed for the formula are in Table 44.1.

The general form of the formula for the value of an option, $v(t)$ that expires at time $T \geq t$ is

$$
v(t) = \mathbf{E}_t^Q \left[ e^{-r(T-t)} h(S) \right] \tag{44.1}
$$

where

- $h(S)$ is the payoff of the option given the price of the stock
- $\mathbf{E}_t^Q$ indicates the risk-neutral expected value using information up to time $t$

For a European call option, the following formula results:

$$
C = S \Phi(d_1) - K e^{-rT} \Phi(d_2) \tag{44.2}
$$

where

$$
d_1 = \frac{\ln(S/K) + \left(r + \frac{1}{2} \sigma^2\right) T}{\sigma \sqrt{T}}
$$

$$
d_2 = d_1 - \sigma \sqrt{T}
$$

The textbook proves from first principles that this is indeed the discounted risk-neutral expectation of the call payoff. We won't prove it from first principles, but we will prove it in a sidebar using the formulas for **lognormal**

Table 44.1: Assumptions of the Black-Scholes formula

- Continuously compounded returns on the stock are normally distributed and independent over time.
- The stock pays no dividends, or dividends are immediately reinvested.
- Continuously compounded returns on the strike asset (e.g., the risk-free rate) are known and constant.
- Stock prices follow a continuous time lognormal process with parameters $\mu$ and $\sigma$.
- There are no transaction costs or taxes.
- It is possible to short-sell any amount of stock and to borrow any amount of money at the risk-free rate.



<!-- page 880 -->

44. THE BLACK-SCHOLES-MERTON FORMULA

moments from the distribution tables. In fact, you may want to try proving it yourself from those tables—this will be a great review of what you learned back in Lesson 49! But if you can't do it, and you're curious how to derive the formula, see the sidebar.

For put options, the roles of $S$ and $K$ are reversed. The Black-Scholes-Merton formula can be written as

$$
P = K e^{-rT} \Phi(-d_2) - S \Phi(-d_1) \tag{44.3}
$$

where $d_1$ and $d_2$ have the same definition as for a call option.

EXAMPLE 44A * For 3-month 52-strike European options on a nondividend paying stock, you are given:

i) The stock's price follows the Black-Scholes-Merton framework.
ii) The stock's price is 50.
iii) $\sigma = 0.4$
iv) The continuously compounded risk-free interest rate is $4\%$.

Calculate the premiums for call and put options.

SOLUTION: We have $S = 50$, $K = 52$, $r = 0.04$, $\sigma = 0.4$, $t = 0.25$. Plugging into equation (44.2), the call premium is

$$
\begin{array}{l}
d_1 = \frac{\ln(50/52) + (0.04 + \frac{1}{2}(0.4^2))(0.25)}{0.4\sqrt{0.25}} \\
= \frac{-0.039221 + 0.12(0.25)}{0.2} \\
= -0.04611 \\
\end{array}
$$

$$
\begin{array}{l}
\Phi(d_1) = \Phi(-0.04611) = 0.48161 \\
d_2 = -0.04611 - 0.4\sqrt{0.25} = -0.24611 \\
\end{array}
$$

$$
\begin{array}{l}
\Phi(d_2) = \Phi(-0.24611) = 0.40280 \\
C = 50(0.48161) - 52e^{-0.25(0.04)}(0.40280) \\
= 24.080 - 20.740 = 3.340 \\
\end{array}
$$

Similarly, the premium for a put is

$$
\begin{array}{l}
\Phi(-d_2) = 1 - \Phi(d_2) = 0.59720 \\
\Phi(-d_1) = 1 - \Phi(d_1) = 0.51839 \\
P = 52e^{-0.25(0.04)}(0.59720) - 50(0.51839) \\
= 30.745 - 25.919 = 4.826 \\
\end{array}
$$

![img-0.jpeg](_assets/Lesson 44 - The Black-Scholes-Merton Formula/p880-i0-img-0.jpeg)

Quiz 44-1 * For a European call option on a stock:

i) The stock's price follows the Black-Scholes framework.
ii) The stock's price is 60.
iii) $\sigma = 0.25$
iv) The stock pays no dividends.
v) The continuously compounded risk-free interest rate is 0.1.
vi) The option expires in 1 year.
vii) The strike price is 65.

Calculate the premium for the call option.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 881 -->

44.1. THE FORMULA

# Derivation of Black-Scholes-Merton Formula for Call Option

In the following, we will use boldface $\mu$ and $\sigma$ for the parameters of a general lognormal distribution, to distinguish them from the parameters of the specific lognormal distribution of the stock price we are considering.

Let $S_{t}$ be the price of the stock at time $t$. $S_{t}$ follows a lognormal process. That means that $S_{t} / S_{0}$ has a lognormal distribution with expected value $e^{\alpha t}$ and $\sigma = \sigma \sqrt{t}$, where $\alpha$ is the expected return on the stock. This implies that in the risk-neutral measure, $S_{t}$ still follows a lognormal process with expected return $r$ and the same $\sigma$ parameter. (We won't prove this implication.) For a lognormal distribution, the expected value is $e^{\mu + 0.5\sigma^{2} / 2}$, so in the risk-neutral measure $S_{t} / S_{0}$ is lognormal with $\mu = (r - 0.5\sigma^{2})t$ and $\sigma = \sigma \sqrt{t}$.

Recall from Section 2.1 that if a lognormal random variable is multiplied by a constant, the result is a lognormal random variable with the logarithm of the constant added to $\mu$. So here, $S_{t} = S_{0}(S_{t} / S_{0})$ is lognormal with parameters $\mu = \ln S_0 + (r - 0.5\sigma^2)t$ and $\sigma = \sigma \sqrt{t}$ in the risk-neutral measure.

The payoff of a call is $(S_{t} - K)_{+}$. We want $\mathbf{E}_Q[e^{-rt}(S_t - K)_+]$. Let's factor out $e^{-rt}$ and leave it for the end, and calculate $\mathbf{E}_Q[(S_t - K)_+]$.

$$
\mathbf {E} _ {Q} \left[ \left(S _ {t} - K\right) _ {+} \right] = \mathbf {E} _ {Q} \left[ S _ {t} \right] - \mathbf {E} _ {Q} \left[ S _ {t} \wedge K \right]
$$

We already know that $\mathbf{E}_Q[S_t] = S_0e^{rt}$. Using the tables,

$$
\begin{array}{l} \mathbf {E} _ {Q} \left[ S _ {t} \wedge K \right] = S _ {0} e ^ {r t} \Phi \left(\frac {\ln K - \mu - \sigma^ {2}}{\sigma}\right) + K \left(1 - \Phi \left(\frac {\ln K - \mu}{\sigma}\right)\right) \\ = S _ {0} e ^ {r t} \Phi \left(\frac {\ln K - (\ln S _ {0} + (r - 0 . 5 \sigma^ {2}) t) - \sigma^ {2} t}{\sigma \sqrt {t}}\right) + K \left(1 - \Phi \left(\frac {\ln K - (\ln S _ {0} + (r - 0 . 5 \sigma^ {2}) t)}{\sigma \sqrt {t}}\right)\right) \\ = S _ {0} e ^ {r t} \Phi \left(\frac {\ln K - \ln S _ {0} - (r + 0 . 5 \sigma^ {2}) t}{\sigma \sqrt {t}}\right) + K \left(1 - \Phi \left(\frac {\ln K - \ln S _ {0} - (r - 0 . 5 \sigma^ {2}) t}{\sigma \sqrt {t}}\right)\right) \\ = S _ {0} e ^ {r t} \Phi \left(- \frac {\ln (S _ {0} / K) + (r + 0 . 5 \sigma^ {2}) t}{\sigma \sqrt {t}}\right) + K \left(1 - \Phi \left(- \frac {\ln (S _ {0} / K) + (r - 0 . 5 \sigma^ {2}) t}{\sigma \sqrt {t}}\right)\right) \\ = S _ {0} e ^ {r t} \Phi (- d _ {1}) + K (1 - \Phi (- d _ {2})) \\ = S _ {0} e ^ {r t} (1 - \Phi (d _ {1})) + K \Phi (d _ {2}) \\ \end{array}
$$

$$
\begin{array}{l} \mathbf {E} _ {Q} \left[ \left(S _ {t} - K\right) _ {+} \right] = S _ {0} e ^ {r t} - \left(S _ {0} e ^ {r t} \left(1 - \Phi \left(d _ {1}\right)\right) + K \Phi \left(d _ {2}\right)\right) \\ = S _ {0} e ^ {r t} \left(1 - \left(1 - \Phi \left(d _ {1}\right)\right)\right) - K \Phi \left(d _ {2}\right) \\ = S _ {0} e ^ {r t} \Phi (d _ {1}) - K \Phi (d _ {2}) \\ \end{array}
$$

Multiplying through by $e^{-rt}$, we obtain the Black-Scholes-Merton formula.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 882 -->

44. THE BLACK-SCHOLES-MERTON FORMULA

Table 44.2: Derivation of formula (44.4)

Let's relate  $\frac{d_2^2}{2}$  and  $\frac{d_1^2}{2}$ .

$$
\begin{array}{l} d _ {2} = d _ {1} - \sigma \sqrt {T - t} \\ d _ {2} ^ {2} = d _ {1} ^ {2} + \sigma^ {2} (T - t) - 2 d _ {1} \sigma \sqrt {T - t} \\ = d _ {1} ^ {2} + \sigma^ {2} (T - t) - 2 (\ln S - \ln K + (r - \delta + \frac {1}{2} \sigma^ {2}) (T - t)) \\ = d _ {1} ^ {2} - 2 \ln S + 2 \ln K - 2 r (T - t) + 2 \delta (T - t) \\ \end{array}
$$

$$
\frac {d _ {2} ^ {2}}{2} = \frac {d _ {1} ^ {2}}{2} - \ln S + \ln K - r (T - t) + \delta (T - t)
$$

Now let's prove the formula.

$$
\begin{array}{l} \ln \left(K e ^ {- r (T - t)} \frac {e ^ {- d _ {2} ^ {2} / 2}}{\sqrt {2 \pi}}\right) = \ln K - r (T - t) - \frac {d _ {2} ^ {2}}{2} - 0. 5 \ln 2 \pi \\ = \ln K - r (T - t) - \frac {d _ {1} ^ {2}}{2} + \ln S - \ln K + r (T - t) - \delta (T - t) - 0. 5 \ln 2 \pi \\ = \ln S - \delta (T - t) - \frac {d _ {1} ^ {2}}{2} - 0. 5 \ln 2 \pi \\ = \ln \left(S e ^ {- \delta (T - t)} \frac {e ^ {- d _ {1} ^ {2} / 2}}{\sqrt {2 \pi}}\right) \\ \end{array}
$$

Exponentiating both sides results in the formula.

## 44.2 Delta hedging

The Black-Scholes-Merton formula is based on a portfolio that is continuously rebalanced. And the formula's structure gives you the replicating portfolio:

$$
C = S \Phi (d _ {1}) - K e ^ {- r (T - t)} \Phi (d _ {2})
$$

The replicating portfolio has  $\Phi (d_1)$  shares of stock and  $-Ke^{-r(T - t)}\Phi (d_2)$  in bonds.

The derivative of an option's price with respect to the underlying stock is called delta. For a call option, delta is  $\Phi(d_1)$  and for a put option, it is  $-\Phi(-d_1)$ , or  $1 - \Phi(d_1)$ .

At first glance it may appear that we have forgotten that  $d_{1}$  and  $d_{2}$  are functions of  $S$  and need to be differentiated. In fact, the formula is correct, since the extra terms from the chain rule cancel. The following formula is helpful for proving this:

$$
S e ^ {- \delta (T - t)} \phi \left(d _ {1}\right) = K e ^ {- r (T - t)} \phi \left(d _ {2}\right) \tag {44.4}
$$

where  $\phi (x) = e^{-x^2 /2} / \sqrt{2\pi}$  is the probability density function of the standard normal distribution. This formula is derived in Table 44.2. When we differentiate the call formula, we first hold  $d_{1}$  and  $d_{2}$  constant and differentiate the part not having  $d_{1}$  and  $d_{2}$ , then we differentiate  $N(d_{1})$  and  $N(d_{2})$ . The latter results in

$$
S e ^ {- \delta (T - t)} \phi (d _ {1}) \frac {\partial d _ {1}}{\partial S} - K e ^ {- r (T - t)} \phi (d _ {2}) \frac {\partial d _ {2}}{\partial S}
$$

However  $d_{2} = d_{1} - \sigma \sqrt{t}$ , so  $\partial d_1 / \partial S = \partial d_2 / \partial S$ . It factors out, and we have:

$$
\frac {\partial d _ {1}}{\partial S} \left(S e ^ {- \delta (T - t)} \phi (d _ {1}) - K e ^ {- r (T - t)} \phi (d _ {2})\right)
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 883 -->

44.2. DELTA HEDGING

The factor in parentheses is 0 by formula (44.4). So we can treat $d_{1}$ and $d_{2}$ as if they are constant! We've proved the formula for the call delta.

A delta hedging strategy rebalances the portfolio frequently in accordance with our delta formula. This strategy is not self-financing, because the rebalancing is at intervals rather than continuous. However, if very small intervals, like days, are used, the amount of cash that is invested or released at each point is very small.

The textbook works out a serious example of delta hedging of a 2-year option with monthly rebalancing. Since this manual is oriented towards exams, and exams do not feature spreadsheet questions, we'll do a short example with 1 month.

EXAMPLE 44B Consider a European call option expiring in 1 year on a nondividend paying stock. You are given:

i) The stock follows the Black-Scholes-Merton framework.
ii) $\sigma = 0.3$
iii) The current price of the stock is 80.
iv) The strike price of the option is 90.
v) The continuously compounded risk-free interest rate is 0.04.

The option is delta-hedged.

After one month (1/12 of a year) the stock price is 90. The delta-hedging portfolio is rebalanced.

Calculate the net cash flow from the rebalancing.

SOLUTION: Initially,

$$
\begin{array}{l}
d_{1} = \frac{\ln(80/90) + 0.04 + 0.3^{2}/2}{0.3\sqrt{1}} = -0.10928 \\
d_{2} = -0.10928 - 0.3 = -0.40928 \\
\Phi(d_{1}) = 0.45649 \\
\Phi(d_{2}) = 0.34117 \\
\Delta = 0.45649 \\
B = -90e^{-0.04}\Phi(d_{2}) = -29.50118 \\
C = 80(0.45649) - 29.50118 = 7.01814 \\
\end{array}
$$

The replicating portfolio is worth the following at time 1/12:

$$
0.45649(90) - 29.50118e^{0.04/12} = 11.48455
$$

At time 1/12, the replicating portfolio is

$$
\begin{array}{l}
d_{1} = \frac{\ln(90/90) + (0.04 + 0.3^{2}/2)(11/12)}{0.3\sqrt{11/12}} = 0.27127 \\
d_{2} = 0.27127 - 0.3\sqrt{11/12} = -0.01596 \\
\Phi(d_{1}) = 0.60691 \\
\Phi(d_{2}) = 0.49363 \\
\Delta = 0.60691 \\
B = -90e^{-0.04(11/12)}\Phi(d_{2}) = -46.82760 \\
C = 90(0.60691) - 42.82760 = 11.79419 \\
\end{array}
$$

The new cash needed to invest in the new replicating portfolio is $11.79419 - 11.48455 = \boxed{0.3096}$. You can see that only a small amount is needed.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 884 -->

44. THE BLACK-SCHOLES-MERTON FORMULA

# Exercises

44.1. [CAS3-F07:2] Which one of the following is an assumption of the Black-Scholes-Merton option pricing model?

(A) Stock prices are normally distributed.
(B) Stock price volatility is a constant.
(C) Changes in stock price are lognormally distributed.
(D) All transaction costs are included in stock returns.
(E) The risk-free interest rate is a random variable.

44.2. [FAM-S Sample Question #101] You are given:

i) The Black-Scholes-Merton framework applies.
ii) The prices of some 6-month European options on non-dividend paying Stock Y are:

|  Strike Price | Price of Call Option | Price of Put Option  |
| --- | --- | --- |
|  525 | 55.92 | x  |
|  550 | 45.46 | 64.57  |

The continuously compounded risk-free rate is 3.25%.

Calculate x.

(A) 50.03

(B) 50.43

(C) 50.83

(D) 51.03

(E) 51.23

44.3. For a 4-month European call option on a stock, you are given:

i) The stock's price is 52.
ii) The strike price is 60.
iii) The stock pays no dividends.
iv)  $\sigma = 0.25$
v) The continuously compounded risk-free interest rate is  $5\%$ .

Determine the Black-Scholes-Merton premium for the option.

44.4. [CAS3-S07:21] For a nondividend paying stock and a European put option on the stock, you are given the following information:

i) The current stock price is $9.67.
ii) The strike price of the option is $8.75.
iii) The volatility of the stock is  $\sigma = 40\%$ .
iv) The continuously compounded risk-free rate is  $8\%$ .
v) The time to expiration is 3 months.

Calculate the Black-Scholes-Merton price of the option.

(A) Less than $0.50
(B) At least $0.50, but less than $0.75
(C) At least $0.75, but less than $1.00
(D) At least $1.00, but less than $1.25
(E) At least $1.25

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 885 -->

EXERCISES FOR LESSON 44
863

44.5. For a 6-month European put option on a stock, you are given:

i) The stock's price is 45.
ii) The strike price is 44.
iii) The stock pays no dividends.
iv)  $\sigma = 0.1$
v) The continuously compounded risk-free interest rate is  $1\%$ .

Determine the Black-Scholes-Merton premium for the option.

44.6. [2-S03:40] You are interested in purchasing a call option on a nondividend paying common stock that is currently trading at a price of 122 per share. You are given the following information:

i) The standard deviation of the continuously compounded annual rate of return on the stock is 0.2.
ii) The time to maturity of the call is 1 year.
iii)

$$
\ln \left(\frac {\text {Current Share Price}}{\text {Present Value of the Exercise Price}}\right) = 0.2
$$

where present value of exercise price is computed at the continuously compounded risk-free interest rate.

Calculate the price of a call option using Black-Scholes.

(A) 13

(B) 15

(C) 19

(D) 21

(E) 24

44.7. [2-S01:40] You are interested in purchasing a call option on a nondividend paying common stock that is currently trading at a price of 100 per share. You are given the following information:

i) The standard deviation of the continuously compounded annual rate of return on the stock is 0.4.
ii) The time to maturity of the call is 3 months (0.25 years).
iii)

$$
\ln \left(\frac {\text {Current Share Price}}{\text {Present Value of the Exercise Price}}\right) = - 0.08
$$

where present value of exercise price is computed at the continuously compounded risk-free interest rate.

Calculate the price of a call option using Black-Scholes-Merton.

(A) 0.8

(B) 1.8

(C) 2.8

(D) 3.8

(E) 4.8

44.8. [2-F00:19] The variance of a company's continuously compounded stock price is  $25\%$  per year. The stock pays no dividends.

The nominal risk-free rate payable quarterly is currently  $8\%$ .

If the company's stock is currently 100, determine the value of a three-month European put with a strike price of 108.

(A) 7.56

(B) 9.03

(C) 10.50

(D) 11.98

(E) 13.45

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 886 -->

44. THE BLACK-SCHOLES-MERTON FORMULA

44.9. [2-S00:52] You are given the following information:

i) Price of call option with strike price of 45 = 7.62;
ii) Price of put option with strike price of 45 = 1.95;
iii) Annualized continuously compounded risk-free rate of return = 6.0
iv) $\Phi(d1) = 0.742, \Phi(d2) = 0.665.$

Using the Black-Scholes-Merton formula and put-call parity, calculate the time to maturity on the options.

(A) 3 months
(B) 6 months
(C) 1 year
(D) 1.5 years
(E) 2.5 years

44.10. [CAS8-S01:31] You are considering the purchase of a three-month European call option on a nondividend paying stock.

You are given the following information:

i) The strike price is 50.
ii) The current stock price is 52.
iii) The annual risk-free interest rate is 12% compounded continuously.
iv) The annual volatility of the stock is 30%.
v) The stock follows the Black-Scholes-Merton framework.

Calculate the price of the option.

44.11. [MFE-S07:8] Let $S(t)$ denote the price at time $t$ of a stock that pays no dividends. The Black-Scholes-Merton framework holds. Consider a European call option with exercise date $T$, $T > 0$, and exercise price $S(0)e^{rT}$, where $r$ is the continuously compounded risk-free interest rate. You are given:

i) $S(0) = \$100$
ii) $T = 10$
iii) $\sigma = \sqrt{0.4}$

Determine the price of the call option.

(A) $7.96
(B) $24.82
(C) $68.27
(D) $95.44

(E) There is not enough information to solve the problem.

44.12. [CAS8-S05:31a] An investor is very bullish about the stock market but does not want to take too much risk.

He decides to buy four European call options on one particular stock. Each option is for 100 shares with exercise price at 65 per share and maturity of 8 months.

He is told that the expected return from the stock is 20% per annum and the volatility of the stock is about 30% per annum. The current stock price is 61. The risk-free interest rate is 6% compounded continuously. The stock is not expected to pay dividends before maturity of the option.

Calculate the price of one call option.

44.13. A European call option on a nondividend paying stock has 5 months to expiry. You are given:

i) The stock is in the Black-Scholes-Merton framework.
ii) The stock price is 44.
iii) The strike price is 44.
iv) $\sigma = 0.3$
v) The continuously compounded risk-free rate is 0.03.

Calculate the number of shares of the stock in the replicating portfolio.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 887 -->

EXERCISES FOR LESSON 44
865

44.14. For a 1-year European put option on a nondividend paying stock:

i) The stock is in the Black-Scholes-Merton framework.
ii) The stock price is 55.
iii) The strike price is 50.
iv) $\sigma = 0.3$
v) The continuously compounded risk-free rate is 0.04.

Calculate the number of shares of stock in the replicating portfolio.

# Solutions

44.1. (B) is correct. With regard to (A) and (C), stock prices are lognormally distributed and the changes in prices, as ratios, are normally distributed, but the changes in prices are not lognormally distributed.
44.2. Although this question states it is in a BSM framework, it really only requires put-call parity. We back out the stock price from the 550-strike-price option, then use put-call parity on the 525-strike-price option.

$$
\begin{array}{l}
64.57 - 45.46 = 550 e^{-0.0325(0.5)} - S \\
19.11 = 541.1347 - S \\
S7 = 522.02 \\
x - 55.92 = 525 e^{-0.0325(0.5)} - 522.02 \\
x = 50.43 \quad (\mathbf{B})
\end{array}
$$

44.3. We have

$$
d_1 = \frac{\ln(52/60) + (0.05 + 0.5(0.25^2))(1/3)}{0.25\sqrt{1/3}} = -0.80379
$$

$$
\Phi(d_1) = \Phi(-0.80379) = 0.21076
$$

$$
d_2 = d_1 - 0.25\sqrt{1/3} = -0.94813
$$

$$
\Phi(d_2) = \Phi(-0.94813) = 0.17153
$$

$$
C = 52\Phi(d_1) - 60 e^{-0.05/3} \Phi(d_2)
$$

$$
= 52(0.21076) - 59.00829(0.17153) = 0.8378
$$

44.4.

$$
d_1 = \frac{\ln(9.67/8.75) + (0.08 + 0.4^2/2)(0.25)}{0.4\sqrt{0.25}} = 0.69987
$$

$$
d_2 = 0.69987 - 0.4\sqrt{0.25} = 0.49987
$$

$$
\Phi(-d_1) = 0.24200
$$

$$
\Phi(-d_2) = 0.30858
$$

$$
P = 8.75 e^{-0.02}(0.30858) - 9.67(0.24200) = 0.15532 \quad (\mathbf{A})
$$

44.5.

$$
d_1 = \frac{\ln(45/44) + (0.01 + 0.5(0.1^2))(0.5)}{0.1\sqrt{0.5}} = 0.42388
$$

$$
d_2 = d_1 - 0.1\sqrt{0.5} = 0.35317
$$

$$
\Phi(-d_1) = \Phi(-0.42388) = 0.33583
$$

$$
\Phi(-d_2) = \Phi(-0.35317) = 0.36198
$$

$$
P = 44 e^{-0.005} \Phi(-d_2) - 45 \Phi(-d_1)
$$

$$
= 43.7805(0.36198) - 45(0.33583) = 0.7353
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 888 -->

44. THE BLACK-SCHOLES-MERTON FORMULA

44.6.
$$
\mathrm{PV}(K) = \frac{122}{e^{0.2}} = 99.88522
$$
$$
d_1 = \frac{0.2 + 0.5(0.2^2)}{0.2} = 1.1
$$
$$
d_2 = 1.1 - 0.2 = 0.9
$$
$$
\Phi(d_1) = 0.86433 \quad \Phi(d_2) = 0.81594
$$
$$
C = 122(0.86433) - 99.88522(0.81594) = \boxed{23.948} \quad \text{(E)}
$$

44.7.
$$
\mathrm{PV}(K) = \frac{100}{e^{-0.08}} = 108.3287
$$
$$
d_1 = \frac{-0.08 + 0.5(0.4^2)(0.25)}{0.4\sqrt{0.25}} = -0.3
$$
$$
d_2 = -0.3 - 0.4\sqrt{0.25} = -0.5
$$
$$
\Phi(d_1) = 0.38209 \quad \Phi(d_2) = 0.30854
$$
$$
C = 100(0.38209) - 108.3287(0.30854) = \boxed{4.7854} \quad \text{(E)}
$$

44.8. Notice that $\sigma = \sqrt{0.25} = 0.5$ and $t = 0.25$.

$$
d_1 = \frac{\ln(100/(108/1.02)) + 0.5(0.25)(0.25)}{0.5\sqrt{0.25}} = -0.10363
$$
$$
d_2 = -0.10363 - 0.5\sqrt{0.25} = -0.35363
$$
$$
\Phi(-d_1) = 0.54127 \quad \Phi(-d_2) = 0.63819
$$
$$
P = \left(\frac{108}{1.02}\right)(0.63819) - 100(0.54127) = \boxed{13.446} \quad \text{(E)}
$$

44.9. Based on the published solution, they assumed the underlying asset paid no dividends, but the solution does not change even if the underlying asset pays dividends. By put-call parity

$$
Se^{-\delta t} - 45e^{-0.06t} = 7.62 - 1.95 = 5.67
$$

and by Black-Scholes-Merton

$$
0.742Se^{-\delta t} - 45(0.665)e^{-0.06t} = 7.62
$$

Multiply the put-call equation by 0.742 and subtract it from the Black-Scholes equation.

$$
3.465e^{-0.06t} = 3.41286
$$
$$
e^{-0.06t} = 0.984952
$$
$$
0.06t = 0.015162
$$
$$
t = \boxed{0.2527} \quad \text{(A)}
$$

44.10.
$$
d_1 = \frac{\ln(52/50) + (0.12 + 0.5(0.3^2))(0.25)}{0.3\sqrt{0.25}} = 0.53647
$$
$$
d_2 = 0.53647 - 0.3\sqrt{0.25} = 0.38647
$$
$$
\Phi(d_1) = \Phi(0.53647) = 0.70418
$$
$$
\Phi(d_2) = \Phi(0.38647) = 0.65043
$$
$$
C(52, 50, 0.3, 0.12, 0.25, 0) = 52(0.70418) - 50e^{-0.12(0.25)}(0.65043) = \boxed{5.057}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 889 -->

QUIZ SOLUTIONS FOR LESSON 44
867

44.11. Notice that $r$ cancels out in the calculation of $d_{1}$:

$$
d_{1} = \frac{\ln S(0)/S(0)e^{10r} + 10r + 10\sigma^{2}/2}{\sigma\sqrt{10}} = \sqrt{0.4}\sqrt{10}/2 = 1
$$

$$
d_{2} = 1 - \sigma\sqrt{10}/2 = -1 = -d_{1}
$$

$$
\Phi(d_{1}) = 0.84134
$$

$$
\Phi(d_{2}) = 1 - 0.84134
$$

$$
C = 100(0.84134) - 100(1 - 0.84134) = 2(84.134) - 100 = \boxed{\$68.27} \quad (\mathbf{C})
$$

44.12. The return on the stock is extraneous.

$$
d_{1} = \frac{\ln(61/65) + (0.06 + 0.5(0.3^{2}))(2/3)}{0.3\sqrt{2/3}} = 0.02648 \quad \Phi(d_{1}) = \Phi(0.02648) = 0.51056
$$

$$
d_{2} = 0.02648 - 0.3\sqrt{2/3} = -0.21847 \quad \Phi(d_{2}) = \Phi(-0.22) = 0.41353
$$

$$
C(61,65,0.3,0.06,2/3,0) = 61(0.51056) - 65e^{-0.04}(0.41353) = 5.319
$$

For 100 shares, the price is $\boxed{531.9}$.

44.13. $\Delta = N(d_{1})$

$$
d_{1} = \frac{(0.03 + 0.5(0.3^{2}))(5/12)}{0.3\sqrt{5/12}} = 0.16137
$$

$$
\Phi(d_{1}) = \boxed{0.56410}
$$

44.14. For a put option, the derivative of the price with respect to $S$ is $-N(-d_{1})$.

$$
\Delta = -\Phi(-d_{1})
$$

$$
d_{1} = \frac{\ln(55/50) + 0.04 + 0.3^{2}/2}{0.3} = 0.60103
$$

$$
-\Phi(-0.60103) = \boxed{-0.27391}
$$

## Quiz Solutions

44-1. Apply formula (44.2).

$$
d_{1} = \frac{\ln(60/65) + 0.1 + 0.5(0.25^{2})}{0.25} = 0.20483 \quad \Phi(d_{1}) = \Phi(0.20483) = 0.58115
$$

$$
d_{2} = 0.20483 - 0.25 = -0.04517 \quad \Phi(d_{2}) = \Phi(-0.04517) = 0.48199
$$

$$
C = 60(0.58115) - 65e^{-0.1}(0.48199) = \boxed{6.521}
$$

![img-1.jpeg](_assets/Lesson 44 - The Black-Scholes-Merton Formula/p889-i0-img-1.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 890 -->

^{}[]



<!-- page 891 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Exercise is a proven way to boost your verbal memory, thinking, and learning. [1]

![img-2.jpeg](_assets/Lesson 44 - The Black-Scholes-Merton Formula/p891-i0-img-2.jpeg)

# Downward Facing Dog (var 1)

Yoga - for your Back

*Hold each pose for three long breaths, breathing in through your nose and out through your mouth.

Note that we are mathematicians, not yogi: attempt poses at your own risk!

a/s/m

Actuarial Study Materials



<!-- page 892 -->

^{}[]



<!-- page 893 -->

# Part IX

## Background Material for Short Term Coverages



<!-- page 894 -->

^{}[]
