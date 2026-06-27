<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 42 Binomial Trees—One Period -->



<!-- page 849 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 42

# Binomial Trees—One Period

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 16.1–16.5.2 (Put-call parity is covered in Example 16.3)

## 42.1 Introduction

In order to price options, we need a model and we need some assumptions. Some assumptions that we will make are:

1. All people act rationally. They prefer to limit losses and maximize gains.
2. There are no transaction costs.
3. One can buy or sell any amount of an asset. Short selling—selling an asset that one does not own—is also possible.
4. There is a risk-free asset. One can borrow or lend any amount of this asset. This asset pays a guaranteed annual interest rate of $r$ compounded continuously. It is traditional in this part of the course to use the letter $r$ rather than $\delta$ for the force of interest.
5. Arbitrage is not possible.

Arbitrage is a set of transactions that, when combined, have no net cost, and have no possibility of leading to a loss, yet have a possibility of a future positive gain. We generally make a “no arbitrage” assumption. In the real world, occasionally arbitrage is possible, but arbitrageurs quickly buy them up and the arbitrage vanishes.

A corollary of the no arbitrage rule is the Law of One Price. This law says that if there are two sets of transactions, both of which lead to exactly the same payoffs in all events, then these sets must have the same price. Using the Law of One Price, we can price a derivative security by setting up a set of transactions that results in the same payoffs and pricing the latter. Let’s see how to do this for a simple derivative.

Consider a forward on a stock. A forward on a stock is an agreement to buy a stock at some future time $T$ for a price $K$. No money changes hands when the deal is made, and there is no option; the buyer must pay $K$ to the seller at time $T$, and the seller must turn over the stock at that time. Alternatively, the seller pays the buyer $S - K$ at time $T$, whether that is positive or negative. $K$ is the price of the forward.

How would we price a forward on a nondividend paying stock? As an actuary, you may think you should use the “actuarial method”¹. You’d build a model for the stock price at time $T$. Maybe it has a lognormal distribution. (In fact, a model we discuss in a later lesson assumes lognormality for stock prices.) Then you’d multiply by $e^{-\alpha T}$, to discount to the current time, where $\alpha$ is a reasonable force of interest, and set $K$ equal to the expected value of the result.

Well, there’s a much better way to price the forward if you assume the Law of One Price. The forward gives you the stock at time $T$. Another way to have the stock at time $T$ is to buy it right now for $S$ and hold on to it. That method costs $S$. For the method of buying a forward, you would invest $Ke^{-rT}$ in a risk-free investment and have $K$ at time $T$, which you would then pay to receive $S$. So $Ke^{-rT}$ must equal $S$. The price of the forward is $Se^{rT}$.

To price a forward, we did not need a model. We will need models to price options. Two common options are calls and puts. In a call option on a stock, the seller agrees to sell the stock to the buyer at price $K$ at time $T$. Equivalently, the seller agrees to pay the buyer $\max(S_T - K, 0)$ at time $T$, where $S_T$ is the stock price at time $T$ and $K$ is called the strike price. In a put option, the seller agrees to buy the stock from the buyer at price $K$ at time $T$.

¹I don’t mean to make fun of actuaries, but actuaries usually build models and discount payoffs, and this proposed method does just that.



<!-- page 850 -->

Equivalently, the seller agrees to pay the buyer $\max(K-S,0)$ at time $T$.

The options we’ve just described are European style options. An American style options allows the buyer to exercise the call or put at any time up to time $T$, whereas the European style only allows exercise at exact time $T$. We will discuss European options, which are easier to price.

An option is said to be in the money if currently its value is greater than 0. For example, for a call option, it is in the money if the stock price is greater than the strike price, $S_{t}>K$. It is out of the money if its strike price is less than the stock price for a call, or greater than the stock price for a put. It is at the money if the stock price equals strike price.

Before we discuss option pricing, let’s derive a relationship between options, put-call parity, using the Law of One Price.

Suppose you buy a European call option on a stock with strike price $K$ and sell a European put option on the same stock with the same strike price $K$, both expiring at the same time $T$. What is the value of the portfolio? Whatever the price of the stock is at expiry, you will end up buying the stock and paying $K$. So an equivalent portfolio would consist of buying the stock now and borrowing $Ke^{-rT}$ at an interest rate equal to the risk-free rate for a period of $T$ years. With this portfolio, at time $T$, you would have the stock and you would pay $K$, the same as what would happen if you bought a call and sold a put. Therefore, the price of the option portfolio is $S-Ke^{-rT}$. That’s the put-call parity formula:

$C-P=S-Ke^{-rT}$ (42.1)

###### 4.2.2.

Quiz 42-1 You are given:

1. A stock’s price is 57.
2. The continuously compounded risk-free rate is 5%.
3. The stock does not pay dividends.

The premium for a European 3-month put option with a strike price of 55 is 4.34.

Calculate the premium of a European 3-month call option with a strike price of 55.

We will learn two ways to price options. The first way, binomial trees, is discrete and totally general, but computationally intensive. The second way is analytic, but requires several assumptions and cannot be used generally. This lesson is an introduction to binomial trees.

### 42.2 Binomial Trees

In a binomial tree for an option, we break the time to expiry of the option into periods. In each period, given the price of the underlying asset at the beginning of the period, it can only move to one of two prices at the end of the period. We can then determine the value of the option recursively by starting at the expiry date, evaluating the value of the option under each possibility for final price of the underlying asset, and then moving backwards through the tree.

We will assume the underlying asset is a nondividend paying stock. The methods we study will also work with a stock that pays dividends continuously that are reinvested, like a stock index; in that case, offset the risk-free rate with the dividend rate.

The binomial tree will have only one period. In other words, the stock can only have one of two values at expiry of the option.

Consider the following example:

For a 1-year European call option on a nondividend paying stock:

1. The stock’s price is currently 50.
2. The stock’s price will be either 60 or 40 at the end of the year.
3. The strike price is 55.
4. The continuously compounded risk-free rate is 5%.



<!-- page 851 -->

42.3. REPLICATING PORTFOLIO

The binomial tree for the stock is

![img-0.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p851-i0-img-0.jpeg)

# 42.3 Replicating portfolio

We will price the call option by creating a replicating portfolio with the stock and a risk-free bond. Let  $B$  be the amount of bond and  $\Delta$  the number of units of stock $^2$ . The option pays 5 at the top node and 0 at the bottom node. We can update our tree by placing the option values below the stock prices:

![img-1.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p851-i1-img-1.jpeg)

We have 2 linear equations in these unknowns in order to replicate the payoffs:

$$
6 0 \Delta + e ^ {r} B = 5
$$

$$
4 0 \Delta + e ^ {r} B = 0
$$

The solution to these equations is  $\Delta = 0.25$ ,  $B = -10e^{-0.05} = -9.5123$ . The price of this replicating portfolio is  $0.25(50) - 9.5123 = \boxed{2.9877}$ . The binomial tree looks like this:

![img-2.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p851-i2-img-2.jpeg)

More generally, let  $u$  be the ratio of the stock price at the upper node to the initial price and let  $d$  be the ratio of the stock price at the lower node to the initial price. If the current price is  $S_0$ , the upper node  $uS_0$ , the lower node  $dS_0$ , and the option expires in  $T$  years and pays off at the upper node only, then

$$
S _ {0} u \Delta + e ^ {r T} B = S _ {0} u - K
$$

$$
S _ {0} d \Delta + e ^ {r T} B = 0
$$

$$
S _ {0} (u - d) \Delta = S _ {0} - K
$$

$$
\Delta = \frac {S _ {0} u - K}{S _ {0} u - S _ {0} d} \tag {42.2}
$$

$$
B = - e ^ {- r T} d \left(\frac {S _ {0} u - K}{u - d}\right) \tag {42.3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 852 -->

42. BINOMIAL TREES—ONE PERIOD

![img-3.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p852-i0-img-3.jpeg)
Figure 42.1: Payoff of replicating portfolio for the call option discussed in the text, consisting of 0.25 shares of stock and a loan of 9.51229. The heavy dots at $S_{1} = 40$ and 60 represent the payoff of the call option.

The resulting price of the call option, $C$, is

$$
C = e ^ {- r T} \left(S _ {0} - K\right) \left(\frac {e ^ {r T} - d}{u - d}\right) = e ^ {- r T} C _ {u} \left(\frac {e ^ {r T} - d}{u - d}\right) \tag {42.4}
$$

where $C_u$ is the value of the call at the upper node.

Similar formulas for the price of a put option, $P$, are

$$
\Delta = \frac {K - S _ {0} d}{S _ {0} u - S _ {0} d} \tag {42.5}
$$

$$
B = - e ^ {- r T} u \left(\frac {K - S _ {0} d}{u - d}\right) \tag {42.6}
$$

$$
P = e ^ {- r T} \left(K - S _ {0}\right) \left(\frac {u - e ^ {r T}}{u - d}\right) = e ^ {- r T} P _ {d} \left(\frac {u - e ^ {r T}}{u - d}\right) \tag {42.7}
$$

where $P_{d}$ is the value of the put at the lower node.

The formulas for $\Delta$ and $B$ that we derived for calls and puts can be summarized in a single formula applicable to both calls and puts. Notice that for a call, $S_0 - K$ is the value of the call at the upper node, $C_u$ and 0 is the value of the call at the lower node, $C_0$. For a put, $C_u = 0$ and $C_d = K - S_0d$. So the general formulas are

$$
\Delta = \frac {C _ {u} - C _ {d}}{S (u - d)} \tag {42.8}
$$

$$
B = e ^ {- r T} \left(\frac {u C _ {d} - d C _ {u}}{u - d}\right) \tag {42.9}
$$

The replicating portfolio pays an amount which is a linear function of the stock price; thus we can graph its payoff for all values of the stock price at the end of one year, as in Figure 42.1. However, there are only two possibilities for the stock price according to the binomial tree. Creating the replicating portfolio is something like drawing a line between two points.

![img-4.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p852-i1-img-4.jpeg)

Quiz 42-2 A 1-year European put option on a nondividend paying stock has a strike price of 50. You are given:

i) The current stock price is 50.
ii) At the end of a year, the stock price will be either 40 or 60.
iii) The risk-free rate is $5\%$.

The replicating portfolio consists of $\Delta$ shares of stock and of lending $B$.

Determine $\Delta, B,$ and the put premium.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 853 -->

42.4. RISK-NEUTRAL PRICING

# 42.4 Risk-neutral pricing

Obtaining option prices in the binomial model did not require knowing the probabilities of up and down movements. But the formulas we derived—(42.2) and (42.3)—look like probability-based formulas. Define the probability  $q$  by

$$
q = \frac {e ^ {r T} - d}{u - d} \tag {42.10}
$$

Then the price of a call is a discount factor, times a "probability",  $q$ , times the value of the call at the upper node.  $q$  is called the risk-neutral probability of the upper node. It is not the real probability. We let  $P$  be the true probability measure and  $Q$  the risk-neutral probability measure, the one that assigns probabilities  $q$  to an up move and  $1 - q$  to a down move. Then the price of a call is

$$
\begin{array}{l} C = \mathbf {E} _ {Q} \left[ e ^ {- r T} C _ {T} \right] \\ = e ^ {- r T} \left(q C _ {u} + (1 - q) C _ {d}\right) \tag {42.11} \\ \end{array}
$$

where

$C_T$  is the price of the call at time  $T$

$C_u$  is the payoff of the call at the upper node

$C_d$  is the payoff of the call at the lower node

The same formula applies to puts; for puts,  $C_u$  will usually be 0 and  $C_d$  will usually be positive. This formula applies to any derivative as well.

In our example,  $u = 60 / 50 = 1.2$  and  $d = 40 / 50 = 0.8$ . The risk-neutral probability of an up movement is

$$
q = \frac {e ^ {0 . 0 5} - 0 . 8}{1 . 2 - 0 . 8} = 0. 6 2 8 1 8
$$

The option premium is the risk-neutral expected present value of the two ending prices, or

$$
C = e ^ {- 0. 0 5} \left((0. 6 2 8 1 8) (5) + (1 - 0. 6 2 8 1 8) (0)\right) = 2. 9 8 7 7
$$

![img-5.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p853-i0-img-5.jpeg)

Quiz 42-3 A 1-year European put option on a nondividend paying stock has a strike price of 50. You are given:

i) The current stock price is 50.
ii) At the end of a year, the stock price will be either 40 or 60.
iii) The continuously compounded risk-free rate is  $5\%$ .

Determine the premium for the put.

Any option can be priced using risk-neutral probabilities discounted at the risk-free rate. Many students get so excited by this, they forget that risk-neutral probabilities are purely a mathematical concept and do not represent the probability of anything.

![img-6.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p853-i1-img-6.jpeg)

The risk-neutral probability is purely a mathematical concept and does not represent the probability of anything. If a question asks you for the probability of an event and does not qualify the word "probability" with "risk-neutral", state the true probability. Do not answer with the risk-neutral probability.

Let's now do an example with an option that is neither a standard call nor a standard put.

EXAMPLE 42A A special option pays 10 at the end of one year if the price of a nondividend paying stock goes above 75 and 0 otherwise.

The current price of the stock is 70. It is modeled using a binomial tree. The upper node is 80 and the lower node is 60. The continuously compounded risk-free rate is 0.04.

Calculate the price of the option.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 854 -->

42. BINOMIAL TREES—ONE PERIOD

Table 42.1: Formula Summary for Lesson 42

|  C-P=S-Ke-rT | (42.1)  |
| --- | --- |
|  Δ=C_u-C_d/S(u-d) | (42.8)  |
|  B=e-rT(uC_d-dC_u/u-d) | (42.9)  |
|  q=e^rT-d/u-d | (42.10)  |
|  1-q=u-e^rT/u-d |   |
|  C=S0Δ+B | (42.12)  |
|  =e-rT(qC_u+(1-q)C_d) | (42.11)  |

Solution: The risk-neutral probability of 80 is

$$
q = \frac {7 0 e ^ {0 . 0 4} - 6 0}{8 0 - 6 0} = 0. 6 4 2 8 3 8
$$

The price of the option is

$$
e ^ {- 0. 0 4} (0. 6 4 2 8 3 8) (1 0) = \boxed {6. 1 7 8 3}
$$

# Exercises

## Put-Call Parity

42.1. [CAS8-S03:18a] A four-month European call option with a strike price of 60 is selling for 5. The price of the underlying stock is 61, and the annual continuously compounded risk-free rate is 12%. The stock pays no dividends. Calculate the value of a four-month European put option with a strike price of 60.

42.2. For a nondividend paying stock, you are given:

i) Its current price is 30.
ii) A European call option on the stock with one year to expiration and strike price 25 costs 8.05.
iii) The continuously compounded risk-free interest rate is 0.05.

Determine the premium of a 1-year European put option on the stock with strike 25.

42.3. [1999 Sample 2:44] You purchased a share of XYZ Corporation at 25, and it has now increased to 45.

You are given:

i) the annual effective risk free interest rate is 5%;
ii) the price for a three month European call option with an exercise price of 35 is 13;
iii) XYZ does not pay dividends; and
iv) you want to lock in a sale price of at least 35 at the end of three months.

What is the cost of the European option that achieves this result?

(A) 1.58

(B) 2.58

(C) 3.58

(D) 4.58

(E) 5.58

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 855 -->

EXERCISES FOR LESSON 42
833

42.4. A nondividend paying stock has price 30. You are given:

i) The continuously compounded risk-free interest rate is 5%.
ii) A 6-month European call option on the stock costs 3.10.
iii) A 6-month European put option on the stock with the same strike price as the call option costs 5.00.

Determine the strike price.

42.5. [Advanced Derivatives:1] Consider a European call option and a European put option on a nondividend-paying stock. You are given:

i) The current price of the stock is 60.
ii) The call option currently sells for 0.15 more than the put option.
iii) Both the call option and put option will expire in 4 years.
iv) Both the call option and put option have a strike price of 70.

Calculate the continuously compounded risk-free interest rate.

(A) 0.039
(B) 0.049
(C) 0.059
(D) 0.069
(E) 0.79

42.6. [CAS3-S07:13] The price of a non-dividend paying stock is $85. The price of a European call with a strike price of $80 is $6.70 and the price of a European put with a strike price of $80 is $1.69. Both options expire in three months.

Calculate the annually continuously compounded risk-free rate.

(A) Less than 1%
(B) At least 1%, but less than 2%
(C) At least 2%, but less than 3%
(D) At least 3%, but less than 4%
(E) At least 4%

42.7. [CAS3-F07:16] An investor has been quoted a price on European options on the same nondividend paying stock. The stock is currently valued at 80 and the continuously compounded risk-free interest rate is 3%. The details of the options are:

|   | Option 1 | Option 2  |
| --- | --- | --- |
|  Type | Put | Call  |
|  Strike | 82 | 82  |
|  Time to expiration | 180 days | 180 days  |

Based on his analysis, the investor has decided that the prices of the two options do not present any arbitrage opportunities. He decides to buy 100 calls and sell 100 puts.

Calculate the net cost of this transaction.

(Hint: A positive net cost means the investor pays money from the transaction. A negative cost means the investor receives money.)

(A) Less than -60
(B) At least -60, but less than -20
(C) At least -20, but less than 20
(D) At least 20, but less than 60
(E) At least 60

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 856 -->

42. BINOMIAL TREES—ONE PERIOD

42.8. Consider European options on a stock expiring at time $t$. Let $P(K)$ be a put option with strike price $K$, and $C(K)$ be a call option with strike price $K$. You are given

i) $P(50) - C(55) = -2$
ii) $P(55) - C(60) = 3$
iii) $P(60) - C(50) = 14$

Determine $C(60) - P(50)$.

42.9. [FAM-S Sample Question #77] You are given the following:

i) The current price to buy one share of XYZ stock is 500.
ii) The stock does not pay dividends.
iii) The annual risk-free interest rate, compounded continuously, is $6\%$.
iv) A European call option on one share of XYZ stock with a strike price of $K$ that expires in one year costs 66.59.
v) A European put option on one share of XYZ stock with a strike price of $K$ that expires in one year costs 18.64.

Using put-call parity, calculate the strike price, $K$.

(A) 449

(B) 452

(C) 480

(D) 559

(E) 582

42.10. [FAM-S Sample Question #78] The current price of a non-dividend paying stock is 40 and the continuously compounded risk-free interest rate is $8\%$. You are given that the price of a 35-strike call option is 3.35 higher than the price of a 40-strike call option, where both options expire in 3 months.

Calculate the amount by which the price of an otherwise equivalent 40-strike put option exceeds the price of an otherwise equivalent 35-strike put option.

(A) 1.55

(B) 1.65

(C) 1.75

(D) 3.25

(E) 3.35

## Replicating portfolio

42.11. The price of a nondividend-paying stock is modeled by the following 1-period binomial tree, with each period being one year:

![img-7.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p856-i0-img-7.jpeg)

A European call option expiring in one year on the stock has strike price 30.

The continuously compounded risk-free interest rate is $4\%$.

Determine the number of shares of stock in the replicating portfolio for the call option.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 857 -->

EXERCISES FOR LESSON 42
835

42.12. [CAS3-S07:16] A nondividend paying stock, $S$, is modeled by the binomial tree shown below

![img-8.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p857-i0-img-8.jpeg)

A European call option on $S$ expires at $t = 1$ with strike price $K = 12$.

Calculate the number of shares of stock in the replicating portfolio for this option.

(A) Less than 0.3
(B) At least 0.3, but less than 0.4
(C) At least 0.4, but less than 0.5
(D) At least 0.5, but less than 0.6
(E) At least 0.6

42.13. [CAS3-F07:17] You are given the following information:

i) A particular stock is currently worth 100.
ii) The stock pays no dividends.
iii) In one year, that stock will be worth either 120 or 90.
iv) The risk-free rate is $5\%$ compounded continuously

Calculate the delta for a call option that expires in one year with a strike price of 105.

(A) Less than 0.20
(B) At least 0.20, but less than 0.40
(C) At least 0.40, but less than 0.60
(D) At least 0.60, but less than 0.80
(E) At least 0.80

42.14. The price of a nondividend-paying stock is modeled by the following 1-period binomial tree, with each period being one year:

![img-9.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p857-i1-img-9.jpeg)

A European put option expiring in one year has strike price 35.

The continuously compounded risk-free interest rate is $4\%$.

Determine the amount of money borrowed in the replicating portfolio for the put option.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 858 -->

42. BINOMIAL TREES—ONE PERIOD

42.15. For a 1-year European call option on a nondividend paying stock, a 1-period binomial tree is constructed. You are given:

i) The stock price is 45.
ii) The price of the stock is 54 at the upper node and 36 at the lower node.
iii) The continuously compounded risk-free interest rate is 4%.
iv) A replicating portfolio has 0.5 shares of stock.

Determine the strike price of the option.

42.16. Stock prices for a nondividend paying stock are modeled with the following 1-period binomial tree, with the period being 6 months:

![img-10.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p858-i0-img-10.jpeg)

The price of a European call option expiring in 6 months with strike price 60 is 1.00.

The continuously compounded risk-free interest rate is 5%.

Determine the price of the stock.

42.17. You are given the following binomial tree, with a period of 6 months, for stock prices. On the tree are prices for a European call option on the stock that expires at some time later than 6 months:

![img-11.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p858-i1-img-11.jpeg)

The continuously compounded risk-free interest rate is 5%.

Determine the number of shares in the replicating portfolio for the option at the initial node.

42.18. [Based on CAS8-S01:29b] You are given the following information:

i) The current price of a share of XYZ Company stock is 100.
ii) Over the next six-month period, the price is expected to go up by 10% or down by 10%.
iii) The risk-free rate of interest with semi-annual compounding is 6% per annum.
iv) The stock pays no dividends.

A special option pays 5.44 if the stock price goes up and 25.00 if the stock price goes down.

Determine the number of shares of stock in a portfolio which replicates this option.

42.19. [CAS8-S04:27] A nondividend paying stock's price is currently $50.00. It is known that at the end of two months, it will be either $54.00 or $46.00. The risk-free interest rate is 9.0% per annum with continuous compounding.

Calculate the value of a two-month European call option with a strike price of $48 on this stock.

42.20. [CAS8-S04:28] A nondividend paying stock's price is 45. At the end of six months it can go either up 6.0% or down 6.0%.

You have sold 1,000 six-month European call options on this stock with a strike price of 46.

Calculate the number of shares of stock that you would need to purchase in order to create a riskless hedge.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 859 -->

EXERCISES FOR LESSON 42
837

# Risk-neutral pricing

42.21. Prices for a stock are modeled with a 1-period binomial tree with $u = 1.2$, $d = 0.7$, and a period of 3 months.

A European call option on the stock expires in 3 months.

You are given:

i) The stock's initial price is 50.
ii) The stock pays no dividends.
iii) The strike price for the call option is 55.
iv) The price of the call option is 3.10.

Determine the continuously compounded risk-free interest rate.

42.22. The future prices of a stock are modeled with a 1-period binomial tree based on forward prices, the period being one year.

i) The current stock price is 40.
ii) The continuously compounded risk-free interest rate is $5\%$.
iii) The stock pays no dividends.
iv) $u = 1.3$ and $d = 0.8$

Determine the risk-neutral probability of an increase in stock price.

42.23. Future prices of a stock are modeled with a 1-period binomial tree. You are given:

i) The stock's current price is 40.
ii) The continuously compounded risk-free interest rate is $5\%$.
iii) The stock pays no dividends.
iv) $u = 1.2$ and $d = 0.8$

For a European put option, the strike price is 40 and the price is 3.12.

Determine the time to expiry for this option.

42.24. Prices of a stock are modeled with a 1-period binomial tree having a period of 6 months.

You are given:

i) The stock's initial price is 40.
ii) The continuously compounded risk-free interest rate is $3\%$.
iii) The stock pays no dividends.
iv) The risk-neutral probability of an increase in stock price is 0.55.
v) In the binomial tree, $u$ and $d$ are selected so that their arithmetic average is 1.

A European call option on the stock expiring in 6 months has strike price 45.

Determine the option premium.

42.25. [2-F01:25] A stock currently has a price of 45.00 and pays no dividends. One year from now, there is a risk-neutral probability of $50\%$ that the price of the stock will be 30.00 and a risk-neutral probability of $50\%$ that it will be greater than 40.00.

The effective annual risk-free interest rate is $4\%$.

Calculate the price of a one-year European call option with an exercise price of 40.00.

(A) 4.81
(B) 6.35
(C) 9.81
(D) 10.00
(E) 11.35

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 860 -->

42. BINOMIAL TREES—ONE PERIOD

42.26. [2-S01:30] A stock price can go up by 20% or down by 15% over the next year. The current stock price is greater than 70. You own a one-year put on the stock. The put has an exercise price of 78.26. The effective annual risk-free interest rate is 11.25%.

The stock pays no dividends.

If the put is exercised today, the amount received will be X. The price of the put today (unexercised) is also X.

Calculate the current stock price.

(A) 74.50

(B) 75.00

(C) 76.50

(D) 78.00

(E) 78.25

42.27. [2-F01:40] A non-dividend paying company stock is currently trading at 50. Over the next year, this stock will either increase in value by 10% or decrease by x%. The effective annual risk-free interest rate is 4%. The value of a one-year European put option for this stock at an exercise price of 50 is 1.28.

Calculate x.

(A) 0

(B) 2

(C) 4

(D) 6

(E) 8

42.28. The price of a nondividend paying stock is modeled using a binomial tree. In one year, the price of the stock is equally likely to be 140 or 80. The annual effective market yield on the stock is 10%. The annual effective risk-free interest rate is 3%.

A 1-year put option on the stock has a strike price of 100.

Calculate the premium of the option.

42.29. [FAM-S Sample Question #100] A non-dividend paying stock has a current price of S. The continuously compounded risk-free interest rate is 2.75%.

The price of the stock over a six-month period follows a binomial model with u = 1.2903 and d = 0.7966. A six-month European put option on the stock with a strike price of (S - 4.50) has a price of 2.482.

Calculate S.

(A) 44.22

(B) 45.72

(C) 46.97

(D) 49.11

(E) 50.24

42.30. A call option expiring in one year is modeled with a one-period binomial tree. You are given:

i) The underlying stock pays no dividends.
ii) The continuously compounded annual risk-free interest rate is 0.08.
iii) The call option is worth 19.60 at the upper node.
iv) The number of shares of stock in the replicating portfolio for the option is 0.7779.
v) The strike price of the option is 46.50.

Determine the amount borrowed in the replicating portfolio for the call option.

(A) 29.37

(B) 30.25

(C) 31.48

(D) 31.82

(E) 32.31

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 861 -->

EXERCISES FOR LESSON 42
839

The next exercise discusses a straddle. But even if you don't know what a straddle is, you can do this exercise, because the payoff of the straddle is defined in the question.

42.31. [MFE-S07:14] For a one-year straddle on a nondividend paying stock, you are given:

i) The straddle can only be exercised at the end of one year.
ii) The payoff of the straddle is the absolute value of the difference between the strike price and the stock price at expiration date.
iii) The stock currently sells for $60.00.
iv) The continuously compounded risk-free interest rate is 8%.
v) In one year, the stock will either sell for $70.00 or $45.00.
vi) The option has a strike price of $50.00.

Calculate the current price of the straddle.

(A) $0.90
(B) $4.80
(C) $9.30
(D) $14.80
(E) $15.70

# Solutions

42.1. By put-call parity,

$$
\begin{array}{l}
P(61, 60, 1/3) = C(61, 60, 1/3) + 60 e^{-r(1/3)} - 61 e^{-\delta(1/3)} \\
= 5 + 60 e^{-0.04} - 61 = \boxed{1.647}
\end{array}
$$

42.2. We want $P(25,1)$. By put-call parity:

$$
\begin{array}{l}
C(25, 1) - P(25, 1) = S - K e^{-r} \\
8.05 - P(25, 1) = 30 - 25 e^{-0.05} = 6.2193 \\
P(25, 1) = 8.05 - 6.2193 = \boxed{1.8307}
\end{array}
$$

42.3. You want a put with strike price 35. By put-call parity

$$
P - 13 = \frac{35}{1.05^{0.25}} - 45
$$

$$
P = \frac{35}{1.05^{0.25}} - 32 = \boxed{2.58} \quad \text{(B)}
$$

42.4. We need $K$, the strike price. By put-call parity:

$$
\begin{array}{l}
C(K, 0.5) - P(K, 0.5) = S - K e^{-0.5r} \\
3.10 - 5.00 = 30 - K e^{-0.5(0.05)} \\
-31.90 = -K e^{-0.025} \\
K = 31.90 e^{0.025} = \boxed{32.7076}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 862 -->

42. BINOMIAL TREES—ONE PERIOD

42.5. From (ii), $P - C = -0.15$. From put-call parity,

$$
-0.15 = 70e^{-4r} - 60
$$

$$
70e^{-4r} = 59.85
$$

$$
e^{-4r} = 0.855
$$

$$
r = -\frac{\ln 0.855}{4} = \boxed{0.0392} \quad \text{(A)}
$$

42.6. $6.70 - 1.60 = 85 - 80e^{-r/4}$

$$
e^{-r/4} = \frac{79.9}{80} = 0.99875
$$

$$
r = -4 \ln 0.99875 = \boxed{0.0050} \quad \text{(A)}
$$

42.7. We want $100(C - P)$.

$$
\begin{array}{l}
100(C - P) = 100(S - Ke^{-rT}) \\
= 100(80 - 82e^{-0.015}) = \boxed{-77.92} \quad \text{(A)}
\end{array}
$$

42.8. By put-call parity, adding up the three given statements

$$
P(50) - C(50) + P(55) - C(55) + P(60) - C(60) = (50 + 55 + 60)e^{-rt} - 3Se^{-bt} = -2 + 3 + 14 = 15
$$

Then $P(60) - C(60) + P(50) - C(50) = 110e^{-rt} - 2Se^{-bt} = (2/3)(15) = 10$. Since $P(60) - C(50) = 14$, it follows that $P(50) - C(60) = 10 - 14 = -4$, and $C(60) - P(50) = \boxed{4}$.

42.9. $P - C = Ke^{-rt} - Se^{-bt}$

$$
18.64 - 66.59 = Ke^{-0.06} - 500
$$

$$
K = (500 + 18.64 - 66.59)e^{0.06} = \boxed{480.00}
$$

42.10. Let $P(K)$ be a put option with strike price $K$ and let $C(K)$ be a call option with strike price $K$, both on the same stock and period of 3 months. By put-call parity,

$$
P(35) = C(35) + 35e^{-0.08(0.25)} - S
$$

$$
P(40) = C(40) + 40e^{-0.08(0.25)} - S
$$

Subtracting the first equation from the second equation,

$$
P(40) - P(35) = C(40) - C(35) + 5e^{-0.02} = -3.35 + 5e^{-0.02} = \boxed{1.55} \quad \text{(A)}
$$

42.11. The call is worth $C_u = 10$ at the upper node, $C_d = 0$ at the lower node. By formula (42.8),

$$
\Delta = \frac{10 - 0}{40 - 25} = \boxed{\frac{2}{3}}
$$

42.12.

$$
\Delta = \frac{C_u - C_d}{S_u - S_d} = \frac{6 - 0}{18 - 4} = \boxed{0.4286} \quad \text{(C)}
$$

42.13.

$$
\Delta = \frac{C_u - C_d}{S_u - S_d} = \frac{15 - 0}{120 - 90} = \boxed{0.5} \quad \text{(C)}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 863 -->

EXERCISE SOLUTIONS FOR LESSON 42
841

42.14. The put is worth $C_u = 0$ at the upper node and $C_d = 10$ at the lower node. By formula (42.9),

$$
B = \left(\frac{40(10) - 25(0)}{40 - 25}\right) e^{-0.04} = \frac{80 e^{-0.04}}{3} = 25.6211
$$

This is the bonds purchased, so the replicating portfolio borrows -25.6211, or lends 25.6211.

42.15. The risk-free rate is irrelevant. By formula (42.8),

$$
0.5 = \frac{C_u - C_d}{45(1.2 - 0.8)}
$$

If $C_d \neq 0$, then $C_i = S_i - K$ for $i = u, d$, so the right-hand side of the formula is 1. Therefore $C_d = 0$ and

$$
C_u = (0.5)(45)(0.4) = 9
$$

so the strike price must result in a payoff of 9 if the stock goes up, or $45(1.2) - 9 = 45$.

42.16. The call premium is

$$
\begin{array}{l}
C = e^{-0.5(0.05)} \left(q(100 - 60) + (1 - q)(0)\right) \\
1 = 40 e^{-0.025} q \\
q = \frac{e^{0.025}}{40} = 0.025633 \\
\end{array}
$$

But $q$ is:

$$
\begin{array}{l}
q = \frac{S e^{(r - \delta)h} - 50}{100 - 50} \\
0.025633 = \frac{S e^{0.025} - 50}{50} \\
S = [50 + 50(0.025633)] e^{-0.025} = 50.01550 \\
\end{array}
$$

An alternative method to solve the problem is to compute the replicating portfolio. While we do not know $u$ or $d$, we do know that $Su = 100$ and $Sd = 50$, so we can compute $B$ by multiplying formula (42.9)'s numerator and denominator by $S$.

$$
\begin{array}{l}
\Delta = \left(\frac{C_u - C_d}{S(u - d)}\right) e^{-\delta h} = \left(\frac{40 - 0}{100 - 50}\right) = 0.8 \\
B = e^{-rh} \left(\frac{S u C_d - S d C_u}{S u - S d}\right) = e^{-0.025} \left(\frac{-50(40)}{100 - 50}\right) = -39.01240 \\
\end{array}
$$

We are given that the premium is 1.00, so

$$
\begin{array}{l}
1.00 = S(0.8) - 39.01240 \\
S = \frac{1.00 + 39.01240}{0.8} = 50.01550 \\
\end{array}
$$

42.17. These option values would not arise normally in a 1-period tree, but could arise in a multi-period tree, as we will see in the next lesson.

$$
\Delta = \left(\frac{18 - 11}{55 - 45}\right) = 0.7
$$

42.18. The formula for $\Delta$ is

$$
\Delta = e^{-\delta t} \frac{C_u - C_d}{S_u - S_d} = \frac{5.44 - 25.00}{110 - 90} = -0.978
$$

0.978 shares of stock are sold.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 864 -->

42. BINOMIAL TREES—ONE PERIOD

42.19.  $u = 54 / 50 = 1.08, d = 46 / 50 = 0.92$. The option pays 6 at  $u, 0$  at  $d$

$$
q = \frac {e ^ {0 . 0 9 / 6} - 0 . 9 2}{1 . 0 8 - 0 . 9 2} = 0. 5 9 4 4 5 7
$$

$$
C = e ^ {- 0. 0 9 / 6} (0. 5 9 4 4 5 7) (6) = \boxed {3. 5 1 3 6}
$$

42.20. The stock's price will be either  $45(1.06) = 47.70$  or  $45(0.94) = 42.30$ . The payoff of the option is 1.70 at the upper node, 0 at the lower node. Therefore, for 1000 shares,  $\Delta$  is  $\frac{1700}{47.70 - 42.30} = \boxed{314.81}$ .

42.21. The stock can rise to  $1.2(50) = 60$  or fall to  $0.7(50) = 35$ . The call pays 5 if it rises. The call premium's equation using risk-neutral probabilities is

$$
3. 1 0 = 5 q e ^ {- 0. 2 5 r} = 5 \left(\frac {e ^ {0 . 2 5 r} - 0 . 7}{1 . 2 - 0 . 7}\right) e ^ {- 0. 2 5 r}
$$

$$
= 1 0 \left(1 - 0. 7 e ^ {- 0. 2 5 r}\right)
$$

$$
0. 3 1 - 1 = - 0. 7 e ^ {- 0. 2 5 r}
$$

$$
\frac {0 . 6 9}{0 . 7} = e ^ {- 0. 2 5 r}
$$

$$
r = - 4 \ln \frac {6 9}{7 0} = \boxed {0. 0 5 7 5 5 5}
$$

42.22. We determine the upper and lower nodes:

$$
u = 4 0 (1. 3) = 5 2
$$

$$
d = 4 0 (0. 8) = 3 2
$$

Then

$$
q = \frac {e ^ {r} - d}{u - d} = \frac {e ^ {0 . 0 5} - 0 . 8}{1 . 3 - 0 . 8} = \boxed {0. 5 0 2 5 4 2}
$$

42.23. The stock can go up to 48 (no payoff) or down to 32 (payoff of 8). The risk-neutral probability of a drop is

$$
1 - q = \frac {1 . 2 - e ^ {r h}}{1 . 2 - 0 . 8} = \frac {1 . 2 - e ^ {0 . 0 5 h}}{0 . 4}
$$

The put premium is

$$
8 (1 - q) e ^ {- r h} = 8 \left(\frac {1 . 2 e ^ {- 0 . 0 5 h} - 1}{0 . 4}\right) = 2 0 \left(1. 2 e ^ {- 0. 0 5 h} - 1\right)
$$

Setting it equal to 3.12:

$$
2 0 \left(1. 2 e ^ {- 0. 0 5 h} - 1\right) = 3. 1 2
$$

$$
1. 2 e ^ {- 0. 0 5 h} = \frac {3 . 1 2}{2 0} + 1 = 1. 1 5 6
$$

$$
e ^ {- 0. 0 5 h} = \frac {1 . 1 5 6}{1 . 2} = 0. 9 6 3 3 3 3
$$

$$
0. 0 5 h = - \ln 0. 9 6 3 3 3 3 = 0. 0 3 7 3 5 6
$$

$$
h = 2 0 (0. 0 3 7 3 5 6) = \boxed {0. 7 5}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 865 -->

EXERCISE SOLUTIONS FOR LESSON 42
843

42.24. We will need $u$. We are given that $\frac{u + d}{2} = 1$, so $d = 2 - u$.

$$
q = \frac{e^{rT} - d}{u - d} = \frac{e^{(0.03)(0.5)} - (2 - u)}{2u - 2}
$$

$$
0.55 = \frac{u + e^{0.015} - 2}{2u - 2}
$$

$$
1.1u - 1.1 + 2 = u + e^{0.015}
$$

$$
u = \frac{e^{0.015} - 0.9}{0.1} = 1.151131
$$

The option premium is

$$
(uS - K)q e^{-0.015} = \left((1.151131)(40) - 45\right)(0.55) \left(e^{-0.015}\right) = \boxed{0.566315}
$$

42.25. We know that the forward price of the stock must equal the risk-neutral expected price, so the price $45u$ at the upper node must satisfy

$$
45(1.04) = \frac{30 + 45u}{2}
$$

$$
Su = 63.6
$$

Then the price of the call option is

$$
C = \frac{0.5(63.6 - 40)}{1.04} = \boxed{11.34615} \quad \text{(E)}
$$

42.26. Let $S$ be the stock price. The exercise value is $78.26 - S$. The option will not pay if the stock price rises, since $1.2S > 1.2(70) = 84 > 78.26$. The risk-neutral probability of rising is

$$
q = \frac{1.1125 - 0.85}{1.2 - 0.85} = 0.75
$$

Thus the pulled back value is $0.25(78.26 - 0.85S)/1.1125$. Equating the two values,

$$
78.26 - S = \frac{0.25(78.26 - 0.85S)}{1.1125} = 17.58652 - 0.191011S
$$

$$
0.808989S = 60.67348
$$

$$
S = \boxed{75.00} \quad \text{(B)}
$$

42.27. It is easier to work with a call than with a put, since we know the payoff of the call. By put-call parity,

$$
1.28 - C = \frac{50}{1.04} - 50
$$

$$
C = 1.28 + 50 - \frac{50}{1.04} = 3.20308
$$

Let $y$ be the stock price if it decreases. Then the risk-neutral probability of an increase is

$$
q = \frac{50(1.04) - y}{50(1.1) - y} = \frac{52 - y}{55 - y}
$$

The price of the call is then determined from

$$
C = \frac{q(55 - 50)}{1.04}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 866 -->

42. BINOMIAL TREES—ONE PERIOD

$$
3.203098 = \frac{52 - y}{55 - y} \left(\frac{5}{1.04}\right)
$$

$$
0.66624 = \frac{52 - y}{55 - y}
$$

$$
36.6432 - 0.66624y = 52 - y
$$

$$
0.33376y = 15.3568
$$

$$
y = 46.0115
$$

Then $x = 1 - 46.0115 / 50 = 0.0798$  (E)

42.28. This question is to verify that you understand the difference between a real probability and a risk-neutral probability. The real probabilities of 140 and 80 are 0.5. And the real return is 0.1. So the current price of the stock is

$$
S_0 = \frac{0.5(80) + 0.5(140)}{1.1} = 100
$$

Now we switch gears and use risk-neutral pricing and risk-free rates to calculate the option price. We must do this; we cannot use real probabilities and market yields, because investors expect a different yield on an option than on a stock; the risk characteristics are different. The risk-neutral probability of a down, using effective annual interest rates instead of continuously compounded interest rates, is

$$
1 - q = \frac{S_u - S_0(1 + r)}{S_u - S_d} = \frac{140 - 100(1.03)}{140 - 80} = 0.616667
$$

The price of the put is

$$
\frac{0.616667(100 - 80)}{1.03} = 11.9741
$$

42.29. The option can only pay when the stock price goes down, so we only look at the $d$ branch. The probability of going down is

$$
\frac{u - e^{rT}}{u - d} = \frac{1.2903 - e^{0.5(0.0275)}}{1.2903 - 0.7966} = 0.56
$$

The price of the option is

$$
0.56e^{-0.5(0.0275)}\left(S - 4.50 - S(0.7966)\right) = 0.552353(0.2034S - 4.50)
$$

Setting this equal to 2.482,

$$
0.112349S - 2.4856 = 2.482
$$

$$
S = 44.25 \quad (\mathbf{A})
$$

The difference from the answer choice is apparently due to rounding.

42.30. There are several ways to do this. Probably the simplest way is to observe that the stock price at the upper node is $46.50 + 19.60 = 66.10$, so the replicating portfolio is worth $66.10(0.7779) + Be^{0.08}$ at the upper node, but it must also be worth 19.60, the value of the option. Solving for $B$:

$$
66.10(0.7779) + Be^{0.08} = 19.60
$$

$$
B = (19.60 - 51.4192)e^{-0.08} = -29.37
$$

$B$ is the amount lent, so the amount borrowed is $-B = 29.37$. (A)

42.31. Payoff is 20 at upper node and 5 at lower node. We'll use risk-neutral pricing. The risk-neutral probability of an up movement is

$$
q = \frac{e^{0.08} - 45/60}{70/60 - 45/60} = 0.8
$$

The option price is $e^{-0.08}(0.8(20) + 0.2(5)) = 15.69$. (E)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 867 -->

QUIZ SOLUTIONS FOR LESSON 42
845

# Quiz Solutions

42-1. Using equation (42.1)

$$
C - P = S - K e ^ {- r T}
$$

$$
C - 4.34 = 57 - 55 e ^ {- 0.05(1/4)}
$$

$$
C = 4.34 + 57 - 54.32 = \boxed{7.02}
$$

42-2. Now the range of ending stock prices is still 20 but the difference between the corresponding put payoffs, 0 and 10, is $-10$.

$$
\Delta = \frac{-10}{20} = \boxed{-0.5}
$$

$$
B = e^{-0.05}(1.2) \frac{50 - 50(0.8)}{1.2 - 0.8} = \boxed{28.5369}
$$

The put premium is then $-0.5(50) + 28.5369 = \boxed{3.5369}$.

42-3. Now the payoff is 10 if the price goes down to 40, 0 if the price goes up to 60. We therefore multiply the discounted value of 10 times the risk-neutral probability of 40, or

$$
P = e^{-0.05} \left((0.62818)(0) + (1 - 0.62818)(10)\right) = \boxed{3.5369}
$$

The answer is the same as in Quiz 42-2.

![img-12.jpeg](_assets/Lesson 42 - Binomial Trees—One Period/p867-i0-img-12.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 868 -->

^{}[]
