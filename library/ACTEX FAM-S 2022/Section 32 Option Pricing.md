<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 32 Option Pricing -->



<!-- page 530 -->

# Section 32

# Option Pricing

The material in this section relates to Chapter 16 of “Actuarial Mathematics for Life Contingent Risks”. The suggested time for this section is 3 hours.

## 32.1 Arbitrage

Arbitrage is a concept that is central to many aspects of finance. A simplistic definition of an arbitrage transaction is that it guarantees “something for nothing” at no risk. A fundamental principle of most financial models is that arbitrage transaction cannot exist.

Consider the following situation. The stock of a publicly traded company is traded on the Toronto Stock Exchange (TSX) in Canadian dollars (CD$) and also trades on the New York Stock Exchange (NYSE) in US$. Near the close of trading on a particular day, the stock price on the TSX was $68.30 CD and the price on the NYSE was $53.17 US. The exchange rate between CDN and US dollars at that time was 1$ US was equal to $1.2857 CD. A In theory, an astute investor could borrow $68.30 CD and purchase a share of stock on the TSX and immediately sell the share on the NYSE for $53.17 US and then immediately convert the US funds into Canadian funds and receive $53.17 × 1.2857 = $68.36 CD. The investor could then immediately repay the Canadian dollar loan of $68.30 and have an immediate profit of $0.06 CD. This is the essence of an arbitrage transaction. At no risk to the investor and with no net investment required by the investor, there will be a guaranteed gain or profit.

There are a number of reasons why the transactions described in the previous paragraph could not be implemented in practice. For one thing, there would likely be some transaction costs. Also, there would most likely be some time delay between the successive components of the transaction during which valuations could change.

The financial principle of the “Law of One Price” is closely related to the assumption that arbitrage transactions cannot exist. This principal states that if two portfolios of financial instruments have identical payments in the future then the two portfolios must have the same value or price now. In the example given above, one of the portfolios would be one share of stock priced on the TSX and the other would be one share of the stock priced on the NYSE. Since the two shares represent exactly the same amount of ownership in the underlying company and therefore would result in the same share of the company’s value at any point in time, they must have the same price when currency exchange is taken into account.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 531 -->

516
Section 32 Option Pricing

The “risk-free” rate of interest is related to the notion of arbitrage. The rate or interest available on government securities such as Treasury Bills is generally regarded as a risk-free (guaranteed) rate of return. An equivalent version of the no-arbitrage principle is that it is not possible to arrange a transaction that has a return that is guaranteed to be greater than the risk-free rate or return. In what follows it will be assumed that investments and loans are always available at the risk-free rate.

## 32.2 Introduction to Options

- A financial derivative is a financial instrument that derives its value from the value of some underlying asset such as a stock or bond. There are many complicated financial derivatives that exist in the financial markets. The financial derivative that we consider here is an option on an underlying asset. Option contracts exist based on many types of underlying assets, including exchange-traded stocks, bonds and commodities. The two basic types of options are European call options and European put options.

- A European option on a particular asset is a contract that specifies an expiration date (also called the maturity date or the exercise date) and a strike price. The European call option gives the holder of the option the right (but not the obligation) to purchase the asset on the expiration date for the strike price. The European put gives the holder the right (again, not the obligation) to sell the asset on the expiration date for the strike price. In practice, most options are American options. An American option is one that can be exercised any time up to and including the time of expiry. The discussion in this manual will focus on European options.

We will use the following notation when describing options:

$S_{t}$ is the price of the asset as time $t$,

$K$ is the strike price,

$T$ is the time of expiry,

$C_{t}$ is the price of the call option at time $t$

$P_{t}$ is the price of the put option at time $t$.

The asset price at time 0 is $S_{0}$ and at expiry it is $S_{T}$, etc.

Suppose at the time of expiry the asset price is greater than the strike price, i.e., $S_{T} > K$. The holder of a call option would exercise the option at that time. This means that they would use the option contract to buy the asset at time $T$ for a price of $K$. Since the actual asset price at that time is $S_{T} > K$, the holder of the option has a payoff at time $T$ of $S_{T} - K$. The holder of the put option would opt not to exercise since a rational investor would not sell for $K$ an asset whose price is $S_{T} > K$, so the payoff at time $T$ for the holder of the put would be 0. If, at the time of expiry we have $S_{T} < K$ then the reverse of the previous statements would be true; the holder of the call would not exercise and would receive a payoff of 0 and the holder of the put would exercise and receive a payoff of $K - S_{T}$.

We have the following formulations for option payoffs at expiry:

- call option $\max\{S_T - K, 0\} = (S_T - K)_+$
- put option $\max\{K - S_T, 0\} = (K - S_T)_+$

The graphs of the call and put payoffs at expiry as a function of the asset price at expiry $S_{T}$ is below.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 532 -->

32.2 Introduction to Options
517

![img-0.jpeg](_assets/Section 32 Option Pricing/p532-i0-img-0.jpeg)

In the textbook “Actuarial Mathematics for Life Contingent Risks”, the payoff just described is called profit. It should be noted that other authors take into account the cost of entering into a transaction when determining profit. If the option had been purchased say, at time 0, the accumulated cost of the option as of time $T$ at the risk-free rate of interest would be subtracted from the payoff to determine the profit. In this manual, however, we will follow the use of “profit” as it is used in Chapter 16 of the SOA reference textbook.

Some terminology associated with options is the following. For a call option with strike price $K$ and expiry date $T$ and for a time point $t \leq T$, the call option is said to be in the money at time $t$ if $S_t > K$, it is at the money if $S_t = K$, and it is out of the money if $S_t < K$. Similar terminology applies to a put option., with it being in the money at time $t$ if $S_T < K$, etc. Some terminology involving general assets is the following. An investor who holds an asset is said to have a long position in the asset. An investor who borrows an asset and sells it at its current market price with the understanding that the asset will be returned to the lender at some later time is said to have a short position in the asset. A long position in an asset has value $S_t$ at time $t$ and a short position has value $-S_t$.

## Put and Call Options as “Insurance”

A purchased put option provides insurance if the purchaser owns the asset on which the option is written. For a put option with strike price $K$ expiring at time $T$, for someone who owns the asset and the owns put option, the payoff at time $T$ is

$$
\begin{array}{l}
\text{time } T \text{ asset price } + \text{ time } T \text{ payoff on put option } = S_T + \left\{
\begin{array}{ll}
K - S_T &amp; \text{if } S_T \leq K \\
0 &amp; \text{if } S_T > K
\end{array}
\right. \\
= \left\{
\begin{array}{ll}
K &amp; \text{if } S_T \leq K \\
S_T &amp; \text{if } S_T > K
\end{array}
\right. = \max \{K, S_T\}.
\end{array}
$$

This shows that for an investor who owns the asset, purchasing the put option guarantees a minimum payoff of $K$ at expiry.

In a similar way we can show that a purchased call option provides insurance if the purchaser has a short position in the asset on which the option is written. For a call option with strike price $K$ expiring at time $T$, for someone who is short the asset and owns the purchased call option, the payoff at time $T$ is

$$
\begin{array}{l}
- \text{ time } T \text{ asset price } + \text{ time } T \text{ payoff on call option } = -S_T + \left\{
\begin{array}{ll}
0 &amp; \text{if } S_T \leq K \\
S_T - K &amp; \text{if } S_T > K
\end{array}
\right. \\
= \left\{
\begin{array}{ll}
-S_T &amp; \text{if } S_T \leq K \\
-K &amp; \text{if } S_T > K
\end{array}
\right. = \max \{-K, -S_T\}.
\end{array}
$$

A minimum payoff of $-K$ at time $T$ is guaranteed by this position no matter what the price of the asset is at time $T$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 533 -->

518
Section 32 Option Pricing

## 32.3 The Binomial Option Pricing Model For One Period

The value of an option is dependent upon the value of the underlying asset. In order to develop a model for option valuation it is necessary to have a model for value of the underlying asset. The binomial option pricing model is very simplistic but it requires making a few simplifying assumptions about the financial market context in which the underlying asset exists. We make the following assumptions.

(i) There is no arbitrage in the financial market.

(ii) Investing and borrowing can be done at any amount at the risk-free rate of interest. We will denote by $r$ the continuously compounded (force of interest) risk-free rate for a specified time period. The one-period accumulation factor at the risk free rate for the period is $e^r$. It may also be the case that the risk-free rate is described as an effective rate of interest.

(iii) The financial market has one risky asset that pays no dividends and it can be bought long or sold short in any amount.

(iv) There are no transaction costs in purchasing or creating a long position or selling or creating a short position in any assets.

### Single Period Binomial Asset Price Model

According to the binomial model, the price of the risky asset changes at consecutive discrete time points, separated by specific time intervals such as a one year, month, day, etc. Also, two multiplicative factors, $u$ ("up") and $d$ ("down"), with $d < u$ are chosen to model the relative change in asset price from one time point to the next. We denote the asset price at time $t$ by $S_t$, so that the asset has price $S_0$ at time 0 and $S_1$ at time 1, where $S_1$ is either $S_0 \times u$ or $S_0 \times d$.

![img-1.jpeg](_assets/Section 32 Option Pricing/p533-i0-img-1.jpeg)

It follows from the assumptions made about the financial market that $d < e^r < u$. To see this, suppose that $e^r < d < u$. Then we can borrow $S_0$ at time 0 and purchase a share of the risky asset. At time 1, the risky asset has a price of at least $S_0 \times d$, so it can be sold for that amount at that time. The loan amount to be repaid at time 1 is $S_0 \times e^r$. Since this is less than $S_0 \times d$, and since the amount on hand after selling the risky security is at least $S_0 \times d$, the amount available to repay the loan after the sale of the risky asset at time 1 is greater than the amount needed, so that there will be a riskless arbitrage gain of $S_0 \times (d - e^r) > 0$. It was assumed that no arbitrage can exist in the market, so the situation just described cannot occur, and therefore $d < e^r$. Similar reasoning shows that $e^r < u$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 534 -->

32.3 The Binomial Option Pricing Model For One Period
519

# Pricing a call option in the binomial model

Because of the very simple nature of the financial market created for the binomial model, it is possible to use the principle of no arbitrage to find the price at time 0 of an option on the risky asset. This is done by finding a combination consisting of some units of the risk-free asset and/or some units of the risky asset that form a replicating portfolio for the option. What is meant by a replicating portfolio (also called a hedge portfolio) is a portfolio (or combination of financial instruments) that has payoffs at time 1 that are identical to the payoffs for the option at time 1.

Suppose that at time 0 a portfolio consists of $\Delta$ units of the risky asset and $B$ units of the risk-free asset. $\Delta$ can be positive, in which case the portfolio has a long position in the risky asset of $\Delta$ units, or $\Delta$ can be negative, in which case the portfolio has a short position in the risky asset. $B$ can be positive, which means that the portfolio has cash of amount $B$ at time 0, or $B$ can be negative, which means that the portfolio has a loan of amount $B$ at time 0. This portfolio value at time 0 is $\Delta \times S_0 + B$. The portfolio value at time 1 is $\Delta \times S_1 + Be^r$, as a result of $\Delta$ units of the risky asset at time 1 combined with risk-free accumulation of $B$ units of the risk-free asset to time 1. The portfolio value at time 1 can be formulated as

$$
\left\{ \begin{array}{l l} \Delta \times u \times S _ {0} + B \times e ^ {r} &amp; \text {if} \quad S _ {1} = S _ {0} \times u \\ \Delta \times d \times S _ {0} + B \times e ^ {r} &amp; \text {if} \quad S _ {1} = S _ {0} \times d \end{array} \right.
$$

Suppose a risky asset has price $S_0 = 100$ at time 0 and suppose that at the end of one period that asset price is either $25\%$ higher, so that $u = 1.25$, or it is $25\%$ lower, so that $d = 0.75$. Then the asset price at the end of the period is either $uS_0 = 125$ or $dS_0 = 75$. Suppose further that the risk-free rate is $r = \ln 1.2$, so that $e^r = 1.2$ We consider a European call on the risky asset, with the option expiring at the end of one period and with a strike price of $K = 90$. The payoff on the option at time 1 will be $\max \{S_1 - 90, 0\}$. This payoff will be 35 if $S_1 = 125$ and it will be 0 if $S_1 = 75$.

We can apply basic algebra to construct a replicating portfolio for the option just described, with the replicating portfolio being made up of a combination of $\Delta$ units of the risky asset and $B$ units of the risk-free asset. In the case that the risky asset price at time 1 is $dS_0 = 75$, the option price is 0 and the portfolio value is $\Delta \times d \times S_0 + B \times e^r = 75\Delta + 1.2B$. In the case that the asset price at time 1 is $uS_0 = 125$, the option price is 25 and the portfolio value is $\Delta \times u \times S_0 + B \times e^r = 125\Delta + 1.2B$. We can solve for the values of $\Delta$ and $B$ that result in the solution of the simultaneous equations $75\Delta + 1.2B = 0$ and $125\Delta + 1.2B = 35$. The solution is $\Delta = 0.7$ and $B = -43.75$. A portfolio constructed at time 0 consisting of a long position of 0.7 units of the risky security and a short (cash) position (a loan) of amount 43.75 at the risk free force of interest of $r = \ln 1.2$ will have a value at time 1 that replicates the value of the call option. This must be the case as a result of the solution of the two equations. This portfolio is a replicating portfolio for the option. Applying the no arbitrage assumption, since the option value is equal to the portfolio value at time 1 no matter what the price of the risky security is, it must be the case that the option value is equal to the portfolio value at time 0 as well. The portfolio consists of $\Delta = 0.7$ units of the risky asset and a loan of amount 43.75 at time 0, so the portfolio value at time 0 is $0.7 \times 100 - 43.75 = 26.25$. This is the value or price of the option at time 0.

We make a couple of observations about the determination of the option price presented in the previous paragraph.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 535 -->

Section 32 Option Pricing

(i) It was noted above that in order for there to be no arbitrage in the binomial model it must be true that $d < e^{r} < u$. This is the case in the example just given, $.75 < 1.2 < 1.25$.

(ii) The strike price $K = 100$ was between $dS_0 = 75$ and $uS_0 = 125$. This must be the case in order for the option to be "feasible", for if $K \leq dS_0$, the option would always be exercised and the replicating portfolio would simply be one share of the asset and 0 units of the risk-free asset. If $K > uS_0$ the option would never be exercised and the replicating portfolio would consist of 0 units of the risky asset and 0 units of the risk-free asset.

(iii) The binomial model did not assign any probabilities to the two possible values of the asset that can occur at time 1. In the binomial model the value of the option is not dependent on any "perception" of the likelihood of occurrence of the two possible values that the risky asset can assume at time 1.

## Pricing general financial derivatives in the binomial model

The payoff value of the call option at time 1 in the example above depended on the value of the risky asset at time 1; option price is 35 if asset price is $125 = uS_{0}$ and option price is 0 if asset price is $75 = dS_{0}$. The call option price at time 1 can be represented as a function of the price of the risky asset at time 1, which is either down, $(d)$, or up, $(u)$. We can represent the option price as $35 = f(u)$ and $0 = f(d)$. To determine the replicating portfolio we solved the two equations $\Delta dS_{0} + Be^{r} = 0 = f(d)$ and $\Delta uS_{0} + Be^{r} = 20 = f(u)$.

We can now see how to find a replicating portfolio in the binomial model for any financial derivative whose value is based on the risky asset value at time 1. The following example provides a couple of illustrations based on the risky asset defined above.

Example 32.1. The binomial model for a risky asset has asset price at time 0 equal to $S_{0} = 100$ and time 1 price either $S_{1} = 75$ or $S_{1} = 125$. The risk-free force of interest is $r$, where $e^{r} = 1.2$.

(i) Consider a put option with strike price 90 and expiry time 1. Find the replicating portfolio for this option and the no arbitrage price of the option at time 0.

(ii) Consider a call option whose price at time 1 is 1 if $S_{1} > 100$ and whose price is 0 if $S_{1} < 100$. This may be referred to as a digital option. Find the replicating portfolio for this option and the no arbitrage price of the option at time 0.

## Solution.

(i) The put option has payoff at time 1 of $\max\{100 - S_1, 0\}$, which is 0 if $S_1 = 125$ and 15 if $S_1 = 75$. Suppose that the replicating portfolio consists of $\Delta$ units of the risky asset and $B$ units of the risk-free asset at time 0. The value of the replicating portfolio at time 1 is $\Delta S_1 + Be^r$, which must be 0 if $S_1 = 125$ and 15 if $S_1 = 75$. This gives us the following two equations: $125\Delta + 1.2B = 0$ and $75\Delta + 1.2B = 15$. Solving for $\Delta$ and $B$ results in $\Delta = -0.3$ and $B = 31.25$. As a result of solving the two equations for $\Delta$ and $B$ this must be a replicating portfolio. The value of the portfolio at time 0 is $\Delta S_0 + B = -0.3 \times 100 + 31.25 = 1.25$.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 536 -->

32.3 The Binomial Option Pricing Model For One Period
521

(ii) Again, we suppose that the replicating portfolio consists of $\Delta$ units of the risky asset and $B$ units of the risk-free asset at time 0. If the risky asset has price 200 at time 1 the option has price 1 and if the risky asset has price 50 at time the option has price 0. The two equations that must be solved in this case are $125\Delta + 1.2B = 1$ and $75\Delta + 1.2B = 0$. Solving results in $\Delta = \frac{1}{50} = 0.02$ and $B = -1.25$. The value of this replicating portfolio time 0 is $100 \times 0.02 - 1.25 = 0.75$.

Suppose now we consider a general financial derivative based on a risky asset that follows a binomial model. The general financial derivative will have the following value at time 1:

$$
\left\{ \begin{array}{l l} f (u) &amp; \text{if } S _ {1} = u S _ {0} \\ f (d) &amp; \text{if } S _ {1} = d S _ {0} \end{array} \right.
$$

A portfolio consisting of $\Delta$ units of the risky asset and $B$ units of the risk-free asset will have a value at time 1 of

$$
\left\{ \begin{array}{l l} \Delta \times u \times S _ {0} + B \times e ^ {r} &amp; \text{if } S _ {1} = u S _ {0} \\ \Delta \times d \times S _ {0} + B \times e ^ {r} &amp; \text{if } S _ {1} = d S _ {0} \end{array} \right.
$$

In order for the portfolio to be a replicating portfolio for the financial derivative, the following two equations must be satisfied: $d\Delta S_0 + Be^r = f(d)$ and $u\Delta S_0 + Be^r = f(u)$. This is how we determined the replicating portfolios in the previous examples. Assuming the values of $S_0$, $d$, $u$, $r$, $f(d)$ and $f(u)$ are known, we can solve for $\Delta$ and $B$. Solving these equations results in $\Delta = \frac{f(u) - f(d)}{(u - d)S_0}$ and $B = e^{-r}\left[\frac{uf(d) - df(u)}{u - d}\right]$. The value of this portfolio at time 0 is $\Delta S_0 + B = \frac{f(u) - f(d)}{(u - d)} + e^{-r}\left[\frac{uf(d) - df(u)}{u - d}\right]$. This is the no-arbitrage value at time 0 of the derivative.

## The Risk Neutral Measure

The binomial model has two possible values for the risky asset at time 1. It is natural to consider what the probabilities are for the $d$ and $u$ outcomes. The model itself is artificial and so it seems artificial to speculate on what probabilities would be assigned by an individual to the $d$ and $u$ outcomes, but probabilities considered from this point of view would be called real world probabilities, also called the physical probabilities, the real world measure or the physical measure. From the method by which the no-arbitrage value of a financial derivative was found, we can see that the real world measure is irrelevant in finding that value.

In the life contingencies part of the Exam FAM material, a basic concept introduced is the actuarial present value or expected present value of a contingent payment. This is the expected present value in which actual real world probabilities related to mortality and survival are used. This is not the same as a no-arbitrage approach to value a contingent payment. We were able to apply the no-arbitrage approach in the case of a financial derivative because there was an underlying security upon which the derivative value was based. There is no such underlying security in the case of a life contingent payment. As we will see, however, there is an algebraic relationship that can be applied to the no-arbitrage valuation of a financial derivative that makes the valuation similar algebraically to an expected present value. We will use the valuation of the call option presented earlier in this section to illustrate this relationship.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 537 -->

Section 32 Option Pricing

The call option price at time 0 is 26.25 and the call option price at time 1 is either 35 (in the case that $S_{1} = 125$) or 0 (in the case that $S_{1} = 75$). We put this into the context of the option price at time 0 being the expected present value of the option value at time 1 by introducing the factor $q$ as the "probability" that the option price at time 1 is 0 (the risky asset moves $d$), and $1 - q$ that the option price at time 1 is 35 (the risky asset moves $u$). Applying the present value factor $e^{-r} = \frac{1}{1.2}$, the expected present value at time 0 is $\frac{1}{1.2} \times [q \times 0 + (1 - q) \times 35]$. If we set this equal 26.25, the resulting value of $q$ is $q = 0.10$.

An important observation can now be made. Suppose we consider the expected present value at time 0 of the risky asset using this value of $q$. Since $q$ is associated with $d$, or 75 at time 1 for the price of the risky asset (and therefore $1 - q$ is associated with $u$), the expected present value formulation for the risky asset is $\frac{1}{1.2} \times [0.1 \times 75 + 0.9 \times 125] = 100$. It is not a coincidence that this expected present value is the same as the risky asset price of 100 at time 0. This expected present value relationship will hold for any financial derivative created in this model. We can see that with the two derivatives considered in Example 32.1.

In Example 1.1(i) the put option price at time 1 is 15 in the $d$ case and 0 in the $u$ case, so the expected present value at time 0 is $\frac{1}{1.2} \times [0.1 \times 15 + 0.9 \times 0] = 1.25$, as seen in the solution of Example 1.1(i). In Example 1.1(ii) the expected present value at time 0 is $\frac{1}{1.2} \times [0.1 \times 0 + 0.9 \times 1] = 0.75$, as seen in the solution of Example 1.1(ii).

The "probabilities" $q = 0.1$ and $1 - q = 0.9$ that satisfy the expected present value relationships just presented are called the risk neutral probabilities or risk neutral measure or $Q$-measure for the model. The "real world" probabilities, also called the physical measure may be referred to as the $P$-measure.

The expected present value relationships just presented can be generalized for the binomial model. We consider a binomial model in which the risky asset has price $S_0$ at time 0 and either $S_1 = dS_0$ or $S_1 = uS_0$ at time 1, and the risk-free force of interest is $r$. The equation that makes the risky asset price at time 0 equal to the expected present value at time 0 of the risky asset price at time 1 is $S_0 = e^{-r} \times [qdS_0 + (1 - q)uS_0]$. Solving for $q$ results in $q = \frac{u - e^r}{u - d}$ as the risk-neutral probability that the risky asset price is $dS_0$ at time 1. Suppose now that a financial derivative based on the risky asset has values $f(d)$ and $f(u)$ at time 1. The expected present value of the derivative security at time 0 will be

(a) $e^{-r}[qf(d) + (1 - q)f(u)] = e^{-r}\left[\frac{u - e^r}{u - d} f(d) + \frac{e^r - d}{u - d} f(u)\right].$

Earlier in this section we found the replicating portfolio for this general financial derivative.

The replicating portfolio consisted of $\Delta = \frac{f(u) - f(d)}{(u - d)S_0}$ units of the risky asset and $B = e^{-r}\left[\frac{uf(d) - df(u)}{u - d}\right]$ units of the risk free asset. The value at time 0 of this portfolio is

(b) $\Delta S_0 + B = \frac{f(u) - f(d)}{(u - d)} + e^{-r}\left[\frac{uf(d) - df(u)}{u - d}\right].$

With a bit of algebra, we see that (a) and (b) are equal.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 538 -->

32.4 The Binomial Option Pricing Model For Two Periods
523

The expected value using the risk neutral probabilities (the $Q$-measure) is denoted $E^{Q}[..]$. We have just seen that the stock price at time 0 is the expected present value (using the $Q$-measure) of the stock price at time 1, so $S_{0} = E^{Q}[e^{-r} \times S_{:}]$. In a similar way it can be shown that that a derivative security price at time 0 is the expected present value of the derivative value at time 1.

From the previous comments we see that if we find the risk-neutral probabilities for a particular binomial model then any financial derivative's value at time 0 can be found as the expected present value of the derivative's value at time 1 using the risk-neutral probabilities and the risk-free force of interest.

## Put-Call Parity

There is an important relationship between call and put options on the same security that have the same expiry date and strike price in a market with the same risk-free rate. This relationship holds in a financial market that is more general than the simple market created for the binomial model. Suppose that the risk-free force of interest is $r$. We consider the following two portfolios related to the same risky security:

(i) A call option with expiry at time $T$ and strike price $K$ combined with a cash amount of $Ke^{-rT}$ (the present value of the strike price at time $T$, and
(ii) A put option with expiry at time $T$ and strike price $K$ combined with a unit of the risky security.

The value of portfolio (i) at time $T$ is $\max \{S_T - K, 0\} + K = \max \{S_T, K\}$. The value of portfolio (ii) at time $T$ is $\max \{K - S_T, 0\} + S_T = \max \{K, S_T\}$. The two are the same. It follows from the no-arbitrage assumption that the two portfolios will have the same value at time 0. If we denote the price of the call at time 0 as $C_0(K,T)$ and the price of the put at time 0 as $P_0(K,T)$, then we have $C_0(K,T) + Ke^{-rT} = P_0(K,T) + S_0$. This is the put-call parity relationship. It applies in the case of the binomial model but it is valid more generally.

The call option considered before Example 32.1 and the put option in Example 32.1 both have expiry at time 1 and a strike price of 90. They can be seen to satisfy the put-call parity relationship. The call option price at time 0 is 26.25 and the put option price is 1.25. If we combine the call option at time 0 with the present value of the strike price we get a total value of $26.25 + \frac{90}{1.2} = 101.25$. If we combine the put option at time 0 with a unit of the risky asset we get a total value of $1.25 + 100 = 101.25$.

## 32.4 The Binomial Option Pricing Model For Two Periods

The risky asset price at time 1 is $S_{1}$. The extension of the binomial to two periods assumes that the asset price at time 2 will be either $dS_{1}$ (a "down" movement in price from time 1 to time 2) or $uS_{1}$. In the approach considered here, we will apply the model with the same $d$ and $u$ factors as in the one period model, but it is possible to have a more general model in which they are not the same as for the first period. The model assumes independence in the movement in asset value from time 1 to time 2 from the movement in value from time 0 to time 1. From time 0 to time 2 there are four possible combinations of successive movements in the asset value. These are $d$ followed by $d$, $d$ followed by $u$, $u$ followed by $d$ and $u$ followed by $u$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 539 -->

Section 32 Option Pricing

The risky asset considered earlier had $S_0 = 100$, $d = .75$ and $u = 1.25$. The asset price will be $S_0 \times d \times d = 100 \times 0.75 \times 0.75 = 56.25$ at time 2 if the sequence of movements is $d, d$. The following graph shows the outcomes for the four possible two-period movements. Note that the combination of $d, u$ results in the same asset price at time 2 as the $u, d$ movement.

![img-2.jpeg](_assets/Section 32 Option Pricing/p539-i0-img-2.jpeg)

We now extend the one-period call option example from earlier in this section to two periods. The expiry time will now be $T = 2$ but the strike price on the call option will continue to be 90. We denote the call option price at time 0 by $C(90,0)$ a time 0, and at time 1 we denote the option price by $C_d(90,1)$ if the asset movement is $d$ from time 0 to time 1, and $C_u(90,1)$ if the movement is $u$. The option price at expiry is $\max \{S_2 - 90, 0\}$, which is 66.25 if the time 2 risky asset price is 156.25, it is 3.75 if the time 2 risky asset price is 93.75 and it is 0 if the time 2 risky asset price is 75.. This is illustrated in the following graph.

![img-3.jpeg](_assets/Section 32 Option Pricing/p539-i1-img-3.jpeg)

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 540 -->

32.4 The Binomial Option Pricing Model For Two Periods
525

We repeat the approach that was taken in the one-period case in order to determine the value of $C_d(90,1)$ and $C_u(90,1)$. To find the value of $C_d(90,1)$ we find a portfolio at the $d$ node of time 1 that replicates the two outcomes at time 2 from that node. The two outcomes in this case are 0 at d,d and 3.75 at d,u. We denote by $\Delta_{d,1}$ the number of units of the risky asset needed at that node and $B_{d,1}$ the number of units of the risk free asset needed for the replicating portfolio. We formulate two equations based on the two possible values of the portfolio at time 2.

The price of the risky asset at time 2 at the upper and lower nodes for the initial $d$ movement are 56.25 if the second movement is $d$ and 93.75 if the second movement is $u$. The two equations are:

$$
\Delta_{d,1} \times 56.25 + B_{d,1} \times 1.2 = 0 \quad \text{and} \quad \Delta_{d,1} \times 93.75 + B_{d,1} \times 1.2 = 3.75.
$$

The replicating portfolio is $\Delta_{d,1} = 0.1$ and $B_{d,1} = -4.6875$ and the option price at time 1 at the lower node is

$$
C_d(90,1) = \Delta_{d,1} \times S_1 + B_{d,1} = 0.1 \times 75 - 4.6875 = 2.8125.
$$

We repeat this process again for the upper node at time 1 (first movement $u$). The option price at time 2 is 3.75 if the second movement is $d$ and it is 66.25 if the second movement is $u$. Using similar notation to that of the first two equations we have:

$$
\Delta_{u,1} \times 93.75 + B_{u,1} \times 1.2 = 3.75 \quad \text{and} \quad \Delta_{u,1} \times 156.25 + B_{u,1} \times 1.2 = 66.25.
$$

The solution is $\Delta_{u,1} = 1.0$ units of risky asset and $B_{u,1} = -75.0$ units of the risk free asset (a loan of 75.0). The price the option at the upper node at time 1 is $C_u(90,1) = 1.0 \times 125 - 75 = 50$, since the risky asset has price 125 at the upper node at time 1. The following graph summarizes this.

![img-4.jpeg](_assets/Section 32 Option Pricing/p540-i0-img-4.jpeg)

The next step is to repeat this "back-valuation" approach from time 1 to time 0. The option price at time 1 is 2.8125 after a $d$ movement and we have just seen that it is 50 after a $u$ movement. We now find a replicating portfolio at time 0 for those two outcomes at time 1. We denote by $\Delta_0$ the number of units of risky asset and $B_0$ the number of units of the risk-free asset needed. The two equations we get are

$$
\Delta_0 \times 75 + B_0 \times 1.2 = 2.8125 \quad \text{and} \quad \Delta_0 \times 125 + B_0 \times 1.2 = 50.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 541 -->

Section 32 Option Pricing

The solution is $\Delta_0 = 0.94375$ and $B_0 = -56.640625$. This is the replicating portfolio at time and its price is $0.94375 \times 100 - 56.640625 = 37.734375$. This is the option price at time 0.

- The process we have developed for the two-period model may be referred to as dynamic hedging. As the price of the risky asset changes from one time point to the next, an appropriate hedge or replicating portfolio is created at each successive point. The makeup of the replicating portfolio changes as the asset price moves from one time to the next. Another important feature of the method developed is that the replicating portfolio that we get at time 0 is self-financing. We explain this after the following graph which summarizes the replicating portfolio at time 0, and the replicating portfolios at the two nodes at time 1.

![img-5.jpeg](_assets/Section 32 Option Pricing/p541-i0-img-5.jpeg)

Suppose that the replicating portfolio at time 0 is created consisting of 0.94375 units of the risky asset and -56.640625 units of the risk-free asset, at a cost of 37.734375. Suppose that the risky asset experiences a $d$ move to time 1. The portfolio still consists of 0.94375 units of the risky asset, but the risk-free asset has price $-56.640625 \times 1.2 = -67.96875$ as a result of accumulation at the risk free rate. The risky asset has a price of 75 per unit at this node, and suppose that 0.84375 of the 0.94375 units of the risk asset are sold for $0.84375 \times 75 = 63.28125$, leaving 0.1 units of the risky asset in the portfolio. Furthermore, suppose that this amount of 63.28125 is applied to the risk-free loan of amount 67.96875 to reduce the risk free loan to an amount of $67.96875 - 63.28125 = -4.6875$. Keep in mind that in the financial market both the risk asset and the risk-free asset can be bought and sold in any amounts. There is no net cost to enact these transactions since the amount received from the sale of the risky asset units is applied to the risk-free loan. After the transactions the resulting portfolio is 0.1 units of the risky asset and a loan of 4.6875 of the risk-free asset. This is exactly the replicating portfolio for which we solved at the time 1 $d$ node. This is what is meant by self-financing. Once the replicating portfolio was created at time 0, if there is a $d$ movement in the risky asset the resulting portfolio can be transformed into the replicating portfolio at the time 1 $d$ no with no cost.

A similar argument can be constructed if the risky asset experiences a $u$ move to time 1 from time 0. As above, the time 1 portfolio still consists of 0.94375 units of the risky asset, and the risk-free asset again has price $-56.640625 \times 1.2 = -67.96875$ as a result of accumulation at the risk free rate. If we borrow an additional 7.03125 at the risk-free rate at this point the risk free

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 542 -->

32.4 The Binomial Option Pricing Model For Two Periods
527

loan becomes $67.96875 + 7.03125 = 75$. The risky asset price is 125 at the time 1 $u$ node, so we can use the additional loan amount of 7.03125 to purchase $\frac{7.03125}{125} = 0.05625$ units of the risky asset. Combining this with the existing 0.94375 units results in $0.94375 + 0.05625 = 1.0$ units of the risk asset. This is the replicating portfolio at time 1 node $u$.

We see that the portfolio that was created at time 0 can be transformed, at no cost, to equal the replicating portfolios at the time 1 $d$ and $u$ nodes. Then whatever subsequent path is taken from time 1 to time 2 the portfolio replicates the value of the option.

In the one-period example we saw that we could find the risk neutral probability $q$ of a $d$ move from time 0 to time 1, and we saw that the option value at time 0 in the one-period case was equal to the expected present value of the two option values at time 1 using the risk-free force of interest and the risk neutral probabilities. The same will be true in the two-period case. In the one-period case we had $q = \frac{u - e^r}{u - d}$. The values of $d = .75, u = 1.25$ and $r = \ln 1.2$ are the same from time 1 to time 2, so the value of $q = 0.1$ will be the same as well. The two possible option values at time 2 after a $d$ move from time 0 to time 1 are 0 for a subsequent $d$ move and 3.75 for a subsequent $u$ move. We see that the option price at the $d$ node at time 1 is 2.8125 and it is equal to $\frac{1}{1.2} \times [0.1 \times 0 + 0.9 \times 3.75]$. In a similar way, for the $u$ move from time 1 to time 2 we see that $50 = \frac{1}{1.2} \times [0.1 \times 3.75 + 0.9 \times 66.25]$. Furthermore, the option value at time 0 is the expected present value of option value at time 1:

$$
37.734375 = \frac{1}{1.2} \times [0.1 \times 2.8125 + 0.9 \times 50]
$$

We again see the consistency in pricing the option using expected present value and pricing the option using replicating portfolios. These two approaches to determining the option price are equivalent and either approach can be taken.

Example 32.2. This example uses the same model as in Example 32.1, the binomial model for a risky asset which has asset price at time 0 equal to $S_0 = 100$ and time 1 price either $S_1 = 75$ or $S_1 = 125$. The risk-free force of interest is $r$, where $e^r = 1.2$. We consider a two period model with the same $d$, $u$ and $r$ values from time 1 to time 2. Consider a put option with strike price 90 and expiry time 2. Find the replicating portfolio for this option and the no arbitrage price of the option at time 0. Verify that the put-call parity relationship is satisfied for this option with the two-period call considered before this example.

Solution.

The value of $q$ continues to be $q = 0.1$. The payoffs at time 2 for the put option will be $90 - 56.25 = 33.75$ if there are two consecutive $d$ moves from time 0 to time 2, and the put option value will be 0 if there are consecutive $(d,u)$, $(u,d)$ or $(u,u)$ moves. The option value at the time 1, $d$ node is the expected present value

$$
\frac{1}{1.2} \times [0.1 \times 33.75 + 0.9 \times 0] = 2.8125.
$$

The option price at the time 1, $u$ node is 0 since both possible outcomes after that node are 0. The option price at time 0 is the expected present value

$$
\frac{1}{1.2} \times [0.1 \times 2.8125 + 0.9 \times 0] = 0.234375.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 543 -->

Section 32 Option Pricing

Since this is a two period option we have $T = 2$. The put-call parity relationship is $C_0 + Ke^{rT} = P_0 + S_0$. This becomes

$$
37.734375 + \frac{90}{1.2^2} = 0.234375 + 100.
$$

We see that put-call parity is satisfied.

In the comments before Example 1.2 we saw that the call option value at time 0 could be expressed as the expected present value

$$
37.734375 = \frac{1}{1.2} \times [0.1 \times 2.8125 + 0.9 \times 50],
$$

where 2.8125 was the call option value at time 1 at the $d$ node and 50 at the $u$ node. We also saw that the value 2.8125 could be expressed as the expected present value $\frac{1}{1.2} \times [0.1 \times 0 + 0.9 \times 3.75]$ and 50 could be expressed as $50 = \frac{1}{1.2} \times [0.1 \times 3.75 + 0.9 \times 66.25]$. If we combine these relationships, we see that the option price at time 0 can be expressed as

$$
37.734375 = \frac{1}{1.2^2} \times [(.1)^2(0) + 2(.1)(.9)(3.75) + (.9)^2(66.25)].
$$

This is another way of seeing that the option price at time 0 is the expected present value of the option payoff at time 2.

In general for a two-period binomial model, if the payoff of a derivative is $f(d,d)$ after a two-step $d,d$ move, or $f(d,u) = f(u,d)$ after a two-step $d,u$ or $u,d$ move, or $f(u,u)$ after a two-step $u,u$ move, then the price of the derivative at time 0 is the expected present value over two periods:

$$
e^{-2r} \times [q^2 f(d,d) + 2q(1-q) f(d,u) + (1-q)^2 f(u,u)]
$$

We can see this in the previous paragraph with $f(d,d) = 0$, $f(d,u) = f(u,d) = 3.75$, $f(u,u) = 66.75$, $q = 0.1$, and $e^r = 1.2$. This is also illustrated in the following figure.

![img-6.jpeg](_assets/Section 32 Option Pricing/p543-i0-img-6.jpeg)

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 544 -->

32.5 The Black-Scholes-Merton Option Pricing Model
529

# 32.5 The Black-Scholes-Merton Option Pricing Model

The binomial has the risky asset changing in price at successive discrete points in time. Under the Black-Scholes-Merton (BSM) model the risk asset price changes continuously. The BSM model shares some of the assumptions that were made for the binomial model along with some additional assumptions. As in the binomial model, the assumptions do not reflect reality but they allow for a mathematical representation of asset and option prices that works well in practice. The following assumptions from the binomial model apply to the BSM model:

(i) There is no arbitrage in the financial market.

(ii) Investing and borrowing can be done at any amount at the risk-free rate of interest. We will denote by $r$ the continuously compounded (force of interest) risk-free rate for a specified time period (usually one year). The one-period accumulation factor at the risk free rate for the period is $e^r$. Risk-free investment may also be described as zero-coupon bonds. The risk-free rate is the same for all terms to maturity (the yield curve is flat).

(iii) The financial market has one risky asset that pays no dividends and it can be bought long or sold short in any amount.

(iv) Both the risky asset and risk-free asset can be bought or sold at any time in any amounts without transaction fees. In the AMLCR textbook the risky asset is referred to as a stock and the risk-free asset is referred to as a bond or zero-coupon bond.

Before we mention the last assumption for the BSM model, we review some basic concepts regarding the lognormal distribution. A random variable $X$ has a lognormal distribution with parameters $\mu$ and $\sigma$ if the distribution of $Y = \ln X$ is normal with mean $\mu$ and standard deviation $\sigma$. The distribution function of $X$ is

$$
F(x) = P[X \leq x] = \Phi\left(\frac{\ln x - \mu}{\sigma}\right).
$$

Another concept to review is that of a stochastic process. A stochastic process is a collection of random variables. A continuous time stochastic process is the collection $\{Y_u : u > 0\}$, where each $Y_u$ is a random variable for any real number $u > 0$. One of the most well-known and widely used continuous time stochastic processes is Brownian Motion. The definition of a Brownian motion process requires two parameters, $\mu$ and $\sigma$. For any $u > 0$, the random variable $Y_u$ has a normal distribution with mean $\mu \times u$ and standard deviation $\sigma \times \sqrt{u}$ (or equivalently, a variance of $\sigma^2 u$), so $Y_u \sim N(\mu u, \sigma^2 u)$.

An important assumption for the BSM model is the model for the stock price. We denote the stock price at time $t$ by $S_t$. The stock price follows a lognormal stochastic process. This means that for any time point $t$ and time interval $u$ after time $t$, the proportional growth in the stock price from time $t$ to time $t + u$, which is $\frac{S_{t + u}}{S_t}$, has a lognormal distribution with parameters $\mu \times u$ and $\sigma \times \sqrt{u}$, which also means that the distribution of $\ln \left(\frac{S_{t + u}}{S_t}\right)$ has a normal distribution with mean $\mu \times u$ and standard deviation $\sigma \times \sqrt{u}$. If we have a given value of $t$ and consider the collection of random variables $\{\ln \left(\frac{S_{t + u}}{S_t}\right) : u > 0\}$, then this collection is a Brownian motion process with parameters $\mu$ and $\sigma$. $\mu$ may be referred to as the drift or mean log-return, and $\sigma$ is referred to as the volatility. The standard deviation of a random variable is a measure of its variability and in this context it is referred to as volatility.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 545 -->

530
Section 32 Option Pricing

A final assumption that is made is that of “independent increments” for the proportional growth in the stock price process. This means that if $ t < u < v < w $, then the random variables $ \frac{S_u}{S_t} $ and $ \frac{S_w}{S_v} $ are independent. In other words, if the time intervals from $ t $ to $ u $ and from $ v $ to $ w $ do not overlap then the random stock price proportional growths over the two time intervals are independent of one another. The various technical assumptions that have been listed are crucial in the mathematical derivation of the BSM model but the derivation requires higher level probability theory that will not be covered here.

Note that in the AMLCR textbook, for parameters $ \mu $ and $ \sigma $, a lognormal random variable $ Y $ is described as $ LN(\mu, \sigma) $, which means that $ \ln Y $ has a normal distribution with mean $ \mu $ and standard deviation $ \sigma $, while a normal random variable $ X $ is described as $ N(\mu, \sigma^2) $, which means that the mean of $ X $ is $ \mu $ and the variance of $ X $ is $ \sigma^2 $ (and the standard deviation of $ X $ is $ \sigma $). The standard deviation is used in the lognormal distribution notation and the variance is used in the normal distribution notation.

In the binomial case, the “real world” probability measure $ P $ was mentioned along with a risk neutral probability measure $ Q $. We saw that the price at time 0 of any financial derivative whose value was a function (say $ v(S_1)$) of the value of the risky security was equal to the expected present value of the derivative value at time 1 using the $ Q $-measure (the $ P $-measure was irrelevant). This applied to the risky security itself, so that $ S_0 = E^Q[e^{-r} \times S_1] $, and for any derivative security whose value at time 1 is $ v(S_1) $, the value at time 0 is $ v_0 = E^Q[e^{-r} \times v(S_1)] $.

There are similar relationships in the continuous time situation. The technical background leading to the relationships will not be discussed here. There is a $ P $-measure and a $ Q $-measure for the distribution of $ \ln \left( \frac{S_{t + u}}{S_t} \right) $. We are mainly concerned with the $ Q $-measure since that is the one under which we can find the price of a derivative security. As in the binomial case there is a risk free force of interest $ r $.

Under the real-world or $ P $-measure the distribution of $ \frac{S_{t + u}}{S_t} $ is lognormal with parameters $ \mu $ and $ \sigma $. The value of $ \mu $ turns out to be irrelevant in the BSM model for the option price (just as the real-world measure was irrelevant in the binomial model case). We mention it here because there might be reference to it on the FAM exam. The important measure for the purpose of the BSM model is the $ Q $-measure. The BSM model for stock price behaviour requires parameters $ \sigma $ (volatility of the stock) and $ r $. The value of $ \sigma $ is the same for the $ P $ and $ Q $-measures.

Under the BSM model, for $ u > 0 $, $ \frac{S_{t + u}}{S_t} $ follows a lognormal stochastic process with parameters $ r - \frac{\sigma^2}{2} $ and $ \sigma $ under the $ Q $-measure. This means that for a given value of $ u > 0 $, $ \frac{S_{t + u}}{S_t} $ has a lognormal distribution with parameters $ (r - \frac{\sigma^2}{2}) \times u $ and $ \sigma \times \sqrt{u} $, or equivalently, $ \ln \left( \frac{S_{t + u}}{S_t} \right) $ has a normal distribution with mean $ (r - \frac{\sigma^2}{2}) \times u $ and variance $ \sigma^2 \times u $. Time is generally measure in units of years for the BSM model, so $ \sigma $ is the standard deviation of the random variable $ \ln \left( \frac{S_{t + 1}}{S_t} \right) $ ($ u = 1 $ year).

As in the binomial case, for a financial derivative whose value is a function of the stock price, the value of the derivative now is the expected present value (using the $ Q $-measure) of the derivative value at a later point in time. If “now” refers to the current time $ t $ and the derivative value at time $ t + u $ is $ v(S_{i + u}) $ then the value of the derivative now is $ v_t = E^Q[e^{-ru} \times v(S_{t + u})] $. This applies to the stock itself, so that $ S_t = E^Q[e^{-ru} \times S_{t + u}] $. A rearrangement of the terms in that

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 546 -->

32.5 The Black-Scholes-Merton Option Pricing Model
531

relationship results in $E^{Q}[S_{t + u}] = e^{ru} \times S_{t}$. In other words, the expected growth of the stock price is the same as growth under the risk free rate. This relationship is consistent with the behaviour of the lognormal distribution that is summarized in the FAM table of distributions. Problem xx in the problem set at the end of this section illustrates this.

## The BSM Option Price Formula for a Call Option

We will now present the BSM option price formula and leave some of the details relating to its derivation to the problem set. At the end of this section. We first consider a European call option on a stock that does not pay dividends. We use similar notation to that used for the binomial model, the stock price at time $t$ is $S_{t}$, the risk free force of interest is $r$, the strike price is $K$ and we will denote the expiry time of the option as $T$. At the time of expiry, the value of the option is $(S_{T} - K)_{+} = \max \{S_{T} - K, 0\}$. The value of the option now, time $t$, is $E^{Q}[e^{-r(T - t)} \times (S_{T} - K)_{+}]$, which is the expected present value now of the option value at time $T$. Under the assumptions described above, this can be shown to be equal to

$$
S _ {t} \times \Phi \left(\frac {\ln (S _ {t} / K) + (r + \frac {\sigma^ {2}}{2}) (T - t)}{\sigma \sqrt {T - t}}\right) - e ^ {- r (T - t)} \times K \times \Phi \left(\frac {\ln (S _ {t} / K) + (r - \frac {\sigma^ {2}}{2}) (T - t)}{\sigma \sqrt {T - t}}\right)
$$

where, as usual, $\Phi$ denotes the distribution function of the standard normal distribution. This call option price formula is more commonly formulated as

$$
S _ {t} \Phi (d _ {1} (t)) - K e ^ {- r (T - t)} \Phi (d _ {2} (t)),
$$

where

$$
d _ {1} (t) = \frac {\ln (S _ {t} / K) + (r + \frac {\sigma^ {2}}{2}) (T - t)}{\sigma \sqrt {T - t}} \quad \text{and} \quad d _ {2} (t) = d _ {1} (t) - \sigma \sqrt {T - t}.
$$

The following example is a basic illustration of the BSM formula.

Example 32.3. A non-dividend paying stock has a current price of 100. The risk free rate (force of interest) is 0.05. The stock price follows a lognormal process with volatility $\sigma = 0.20$. Apply the BSM option price formula to calculate the price of a European call option with strike price 110 that matures in (a) one year, and (b) 6 months.

**Solution.**

$t = 0$. $r = 0.05$, $\sigma = 0.20$, $S_0 = 100$ and $K = 110$.

(a) $T = 1$ so $d_{1}(0) = \frac{\ln(100 / 110) + (.05 + \frac{\sigma^{2}}{2})(1 - 0)}{\sigma\sqrt{1 - 0}} = -0.127$,

and $d_{2}(0) = -0.127 - .2 \times \sqrt{1 - 0} = -.327$.

The option price is $100 \times \Phi(-.127) - e^{-.05(1 - 0)} \times 110 \times \Phi(-.327)$.

From the standard normal distribution table we have $\Phi(-.127) = 0.449$ and $\Phi(-.327) = 0.372$ so that the option price is 5.98.

(b) $T = 0.5$ so $d_{1}(0) = -0.426$ and $d_{2}(0) = -.0568$ and the option price is 2.92.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 547 -->

532
Section 32 Option Pricing

## Replicating Portfolio and Delta Hedge in the BSM Model

- When applying the binomial model to an option we saw that a replicating portfolio could be created at time 0 that had the same outcomes as the option. The replicating portfolio in that case consisted of a position (long or short) on the stock and a position (long or short) in the risk free asset (investment of loan at the risk free rate). In the two period binomial model it was seen that the time 0 replicating portfolio for the option carried forward to either of the $d$ or $u$ time 1 nodes could be rearranged at that point into the time 1 replicating portfolio without any cost (this was referred to as self-financing meaning we can sell stock and buy risk free asset with the proceeds or vice-versa).

Something similar occurs under the BSM model. There is a replicating portfolio at time $t$ for the call option expiring at time $T$. This replicating portfolio consists of $\Phi(d_1(t))$ units of stock and a loan or short position of $Ke^{r(T - t)}\Phi(d_2(t))$ units of the risk free asset (this accounts for the - sign in the option price formula). Note that $Ke^{r(T - t)}\Phi(d_2(t))$ is the present value at time $t$ (using the risk free rate) of $K\Phi(d_2(t))$ due at time $T$. The stock price is changing continuously so that the replicating portfolio is changing continuously. The same principle of self-financing holds in this continuous case in the sense that the stock holding and risk free holding can be continuously updated without and net cost. This is a theoretical relationship but could be illustrated with increasingly small time increments in a way that is similar to what occurred in the binomial model.

- An important relationship between a financial derivative and its underlying stock is the delta hedge. Suppose the value of a derivative at time $t$ is $v(t)$ and the underlying stock value at time $t$ is $S_t$. The delta of the derivative at time $t$ is $\frac{d}{dS_t} v(t)$. This is the rate of change of the derivative's value for a unit change in the value of the underlying stock. In the case of a call option whose value at time $t$ is $C_t(K, T)$, the delta can be shown to be $\frac{d}{dS_t} C_t(K, T) = \Phi(d_1(t))$ (this is actually an exercise in the AMLCR book). An interpretation of this is the following. Suppose that at time $t$ an investor holds a short position of $\Phi(d_1(t))$ units of the stock and a long position of one unit of the call option. The rate of change of the value of the short position in the stock per unit of increase of the stock price is $-\Phi(d_1(t))$ and the rate of change of the value of the long position in the call option for each unit of increase in the stock price is $\Phi(d_1(t))$. Therefore, the total value of the portfolio of an investor with the combination of those two positions is hedged in that any change in value of the stock will result in a net change of 0 in the value of the combined short stock and long call position. This is a delta hedge.

## Put-Call Parity and the BSM Option Price Formula for a Put Option

We saw earlier that a portfolio consisting of a call option combined with a cash amount of the present value of the strike price at the risk free rate had the same payoffs at expiry as a portfolio consisting of a put option (with the same strike price and expiry date as the call option) combined with a unit of the stock. This is the put-call parity relationship. The payoffs at time $T$ are $\max\{S_T - K, 0\} + K = \max\{S_T, K\}$ and $\max\{K - S_T, 0\} + S_T = \max\{K, S_T\}$, respectively, which we see are equal. This relationship is valid for European options in any model for asset prices, and therefore it is valid in the BSM model.

- It follows from the put-call relationship that $C_t(K, T) + Ke^{-r(T - t)} = P_t(K, T) + S_t$, which can be written as

$$
P_t(K, T) = C_t(K, T) + Ke^{-r(T - t)} - S_t.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 548 -->

32.5 The Black-Scholes-Merton Option Pricing Model
533

Under the BSM model, using the formula for the price of the call option, we can show that

$$
P _ {1} (K, T) = E ^ {Q} \left[ e ^ {- r (T - t)} \left(K - S _ {T}\right) _ {+} \right] = K e ^ {- r (T - t)} \times \Phi (- d _ {2} (t)) - S _ {t} \times \Phi (- d _ {1} (t))
$$

where $d_{1}(t)$ and $d_{2}(t)$ are defined as before. The proof of this relationship is one of the exercises at the end of this section. Note that the time-$t$ replicating portfolio for the put option consists of a long position of amount $Ke^{-r(T - t)} \times \Phi (-d_2(t))$ at the risk free rate combined with a short position in $\Phi (-d_{1}(t))$ units of the stock. The delta of the put option is

$$
\frac {d}{d S _ {t}} P _ {1} (K, T) = - \Phi (- d _ {1} (t)).
$$

Options can be used to provide hedges for minimum guarantees in investment contracts, The following example is an illustration.

Example 32.4. A particular stock market index is currently (time 0) valued at $X_0 = 1$. An investment company offers the following investment to an investor. For an investment of 100,000 now, the investor is guaranteed to receive in one year the greater of (i) $100,000 or (ii) $95,000 × X_1$, where $X_1$ is the value of the index in one year. The stock index follows a lognormal process with $\sigma = 0.25$. The risk free force of interest is 0.06.

(a) Suppose that the investment company invests the entire 100,000 in the stock index. Determine the cost to the investment company of providing the guarantee based on the BSM model.

(b) Suppose that the investment company keeps 7,000 to cover expenses and invests the remaining 93,000 in the stock index. Determine the cost to the investment company of providing the guarantee based on the BSM model.

(c) Suppose that real world measure has $\mu = 0.10$ and the same value of $\sigma = 0.25$ for the lognormal distribution of the index. Determine the real world probability that in part (a) the investment company will have a gain after the paying for the put option.

Solution.

(a) If the stock index is less than $\frac{100}{95} = 1.0526$ then the minimum guarantee applies. However, if the index is between 1 and 1.0526, the value of the index is sufficient to pay the minimum guarantee of 100,000. Only in the case that the index is below 1 will there be a cost to the investment company. In order to hedge that risk the investment company will need a put option on the index with a strike price of 1, scaled to 100,000, so a payoff at time 1 of $100,000(1 - X_1)_+$.

We formulate the option in terms of the index as the asset and then scale to the amount invested, We have a strike price of $K = 1$, initial asset value $X_0 = 1$ and asset value at time 1 is $X_1$. Applying the BSM formula for the price of the put option at time 0, we get:

$$
P _ {0} (1, 1) = 1 \times e ^ {- 0. 0 6} \Phi (- d _ {2} (0)) - 1 \times \Phi (- d _ {1} (0))
$$

$$
d _ {1} (0) = \frac {\ln (1 / 1) + (. 0 6 + \frac {. 2 5 ^ {3}}{3})}{. 2 5 \sqrt {1}} = 0. 3 6 5 \text { and } d _ {2} (0) = 0. 3 6 5 - 0. 2 5 = 0. 1 1 5
$$

$$
P _ {0} (1, 1) = e ^ {- 0. 0 6} \Phi (-. 1 1 5) - \Phi (-. 3 6 5) = 0. 0 6 9 6
$$

The cost of the guarantee is the cost of the put option, which is $95,000 \times 0.0696 = 6,960$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 549 -->

534
Section 32 Option Pricing

(b) The amount invested in the index is 93,000 at time 0 so the value of the investment at time 1 is $93,000X_{1}$. The investment company needs a put option expiring at time 1 that pays

$$
(100,000 - 93,000X_{1})_{+} = 93,000(1.0753 - X_{1})_{+}.
$$

For this option, $K = 1.0753$, $X_0 = 1$ and this time we scale by 93,000.

$$
\begin{array}{l}
d_{1}(0) = \frac{\ln(1/1.0753) + (.06 + \frac{.25^3}{2})}{.25\sqrt{1}} = 0.0746 \text{ and} \\
d_{2}(0) = 0.0746 - 0.25 = -0.1754 \\
P_{0}(1,1) = 1.0753 \times e^{-0.06}\Phi(.1754) - \Phi(-.0746) = 0.1072 \\
\end{array}
$$

The cost of the guarantee is $93,000 \times 0.1072 = 9,972$, but the investment company has 7,000 to help cover the cost of the guarantee.

(c) In case (a) if the index at time 1, $X_{1}$, is between 1 and 1.0526 the investment company has a gain of $100,000(X_{1} - 1) - 6,960$, and if $X_{1} > 1.0526$ the investment company has a gain of $5,000X_{1} - 6,960$, assuming that the put option is purchased. In order for both to be positive we must have $100,000(X_{1} - 1) - 6,960 > 0$ for $1 < X_{1} < 1.0526$ and $5,000X_{1} - 6,960 > 0$ for $X_{1} > 1.0526$. This is equivalent to $X_{1} > 1.392$. The log of $X_{1}$ has a normal distribution with mean 0.10 and standard deviation 0.25 in the real world measure. The real world probability of is

$$
\begin{array}{l}
P[X_{1} > 1.392] = 1 - \Phi\left(\frac{\ln 1.392 - \ln 1 - .1}{.25}\right) \\
= 1 - \Phi(.923) = 0.491. \\
\end{array}
$$

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 550 -->

Section 32 Problem Set
535

# Section 32 Problem Set

## Option Pricing

1. ☐ For a one-period binomial model for the price of a stock with price $S_0 > 0$ at time 0, you are given:

(i) The stock pays no dividends.

(ii) The stock price is either $1.5S_0$ or $0.7S_0$ at the end of the year.

(iii) The risk free force of interest is 8%.

(a) Calculate the price at time 0 of a one-year call option with strike price $S_0$. What is the replicating portfolio for this option? Verify that the portfolio replicates the payoffs at time 1 of the option.

(b) Calculate the price at time 0 of a one-year put option with strike price $S_0$. What is the replicating portfolio for this option?

(c) Verify the put-call relationship for the options in (a) and (b)

(d) Calculate the risk neutral probability measure for this model. Formulate the prices of the options in (a) and (b) as expected present values.

(e) Assuming that (i), (ii) and (iii) continue to hold, find the price at time 0 of the derivative whose value at time 1 is $\begin{cases} 0 &amp; \text{if } S_1 = 1.5S_0 \\ 1 &amp; \text{if } S_1 = 0.7S_0 \end{cases}$

2. ☐ For a two-period binomial model for the price of a stock with price 100 at time 0, you are given:

(i) The stock pays no dividends.

(ii) Each period the stock price either rises by 20% or falls by 20%.

(iii) The risk free annual effective interest rate is 10%.

(a) Find the replicating portfolio and price at time 0 of a call option expiring at time 2 with a strike price of 95.

(b) Verify the self-financing behaviour of the replicating portfolio at the various nodes at time 1 and time 2.

3. ☐ A non-dividend paying stock has a current price of 100. The risk free rate (force of interest) is 0.10. The stock price follows a lognormal process with volatility $\sigma = 0.30$.

(a) Apply the BSM option price formula to calculate the price of a European call option with strike price 120 that matures in one year. Identify the components of the replicating portfolio for the option at time 0. Calculate the probability under the risk neutral measure that, as of time 0, the option will be in the money at time 1.

(b) Suppose that one-half year later the stock price is 110 but the other parameters $(r$ and $\sigma)$ remain unchanged. Find the option price at that time.

4. ☐ Using the BSM formula for a call option, derive the BSM formula for a put option by applying put-call parity.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 551 -->

536
Section 32 Option Pricing

# Section 32 Problem Set Solutions

1. Under the binomial model, the general formulation for the price at time 0 of a financial derivative whose values at time 1 are $f(d)$ and $f(u)$ is

$$
\frac{f(u) - f(d)}{(u - d)} + e^{-r} \left[ \frac{u f(d) - d f(u)}{u - d} \right]
$$

and the replicating portfolio at time 0 consists of $\Delta = \frac{f(u) - f(d)}{(u - d)S_0}$ shares of stock and $B = e^{-r}\left[\frac{uf(d) - df(u)}{u - d}\right]$ invested at the risk free rate.

(a) The call option payoff at time 1 is $(S_1 - S_0, 0)_+$. If $S_1 = uS_0 = 1.5S_0$ the payoff is $f(u) = 0.5S_0$ and if $S_1 = dS_0 = 0.7S_0$ the payoff is $f(d) = 0$.

The replicating portfolio for the call option consists of $\Delta = \frac{.5S_0 - 0}{(1.5 - .7)S_0} = 0.625$ shares of stock, and an investment in the risk free asset of $e^{-.08}\left[\frac{1.5\times 0 - .7\times.5S_0}{1.5 - .7}\right] = -0.4039S_0$.

The price at time 0 of the option is the value of the replicating portfolio, which is

$$
0.625 S_0 - .4039 S_0 = 0.2211 S_0.
$$

If the stock price is $1.5S_0$ at time 1, the payoff is $0.5S_0$ and the value of the replicating portfolio is $\Delta S_1 + e^r B = .625 \times 1.5S_0 - e^{.08} \times (-.4039S_0) = 0.5S_0$. If the stock price is $0.7S_0$ at time 1, the payoff is 0 and the value of the replicating portfolio is

$$
.625 \times 0.7 S_0 - e^{.08} \times (-.4039 S_0) = 0.5 S_0 = 0.
$$

(b) The put option payoff at time 1 is $(S_0 - S_1, 0)_+$. If $S_1 = uS_0 = 1.5S_0$ the payoff is $f(u) = 0$ and if $S_1 = dS_0 = 0.7S_0$ the payoff is $f(d) = 0.3S_0$.

The replicating portfolio for the call option consists of $\Delta = \frac{0 - .3S_0}{(1.5 - .7)S_0} = -0.375$ shares of stock, and an investment in the risk free asset of $e^{-.08}\left[\frac{1.5\times.3S_0 - 0}{1.5 - .7}\right] = 0.5193S_0$.

The price at time 0 of the option is the value of the replicating portfolio, which is

$$
-0.375 S_0 + .5193 S_0 = 0.1443 S_0.
$$

(c) The put-call relationship is $C_0(K, T) + K e^{-rT} = P_0(K, T) + S_0$. In this case the left side is $.2211 S_0 + S_0 e - .08 = 1.1442 S_0$ and the left side is $.1443 S_0 + S_0 = 1.1443 S_0$. The difference is due to round-off error.

(d) The risk neutral probability that the stock price at time 1 is $dS_0$ is

$$
q = \frac{u - e^r}{u - d} = \frac{1.5 - e^{.08}}{1.5 - .7} = 0.521.
$$

(e) Since the same assumptions hold, the risk-neutral measure remains the same and the price of the derivative is the expected present value at time 0 of the derivative values at time 1. This is

$$
e^{-.08} \times [0.479 \times 0 + 0.521 \times 1] = 0.481.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 552 -->

Section 32 Problem Set Solutions
537

2. (a) The stock price at time 1 is either $S_u = 120$ or $S_d = 80$ and the stock price at time 2 is either, $S_{u,u} = 144$, $S_u,d + S_{d,u} = 95$, or $S_{d,d} = 64$ and the corresponding options prices are $C_{u,u}(95,144) = 49$, $C_{u,d}(95,96) = C_{d,u}(95,96) = 1$, and $C_{d,d}(95,64) = 0$. We apply "backward induction" to find the option price at time 1 nodes $u$ and $d$, and then at time 0.

The replicating portfolio at time 1 node $u$ consists of $\Delta_{u,1}$ shares of stock and an investment of amount $B_{u,1}$ at the risk free rate. These values must satisfy the two equations

$$
\Delta_{u,1} \times 144 + B_{u,1} \times 1.1 = 49 \quad \text{and} \quad \Delta_{u,1} \times 96 + B_{u,1} \times 1.1 = 1.
$$

The solution is $\Delta_{u,1} = 1$ and $B_{u,1} = -86.36$, with an option price of $1 \times 120 - 86.36 = 33.64$ at time 1 node $u$.

The replicating portfolio at time 1 node $d$ consists of $\Delta_{d,1}$ shares of stock and an investment of amount $B_{d,1}$ at the risk free rate. These values must satisfy the two equations

$$
\Delta_{d,1} \times 96 + B_{d,1} \times 1.1 = 1 \quad \text{and} \quad \Delta_{d,1} \times 64 + B_{d,1} \times 1.1 = 0.
$$

The solution is $\Delta_{d,1} = 0.03$ and $B_{u,1} = -1.82$, with an option price of 0.58 at time 1 node $d$.

Extending the backward induction to time 0, the replicating portfolio at time 0 consists of $\Delta_0$ shares of stock and an investment of $B_0$ at the risk free rate. We solve the equations

$\Delta_0 \times 120 + B_0 \times 1.1 = 33.64$ and $\Delta_0 \times 64 + B_0 \times 1.1 = 0.58$, resulting in a replicating portfolio consisting of $\Delta_0 = 0.59$ shares of stock and an investment of $B_0 = -33.78$ in the risk free investment. The price of the option at time 0 is $0.59 \times 100 - 33.78 = 25.22$.

(b) If the stock price moves $u$ to 120 at time 1, the portfolio still consists of 0.59 shares of stock and the risk free asset has value $-33.78 \times 1.1 = -37.16$. Borrowing an addition 49.2 at the risk free rate at that point and using the amount to purchase $\frac{49.2}{120} = 0.41$ shares of stock results in a revised portfolio consisting of 1 share of stock and an investment of $-86.36$ at the risk free rate. This is the replicating portfolio that was found in (a) at the time 1 $u$ node. No additional investment was needed to reposition the portfolio. This is verifies that the portfolio is self-financing at the time 1 $u$ node. The verification of self-financing at the time 1 $d$ node is similar.

3. (a) $r = 0.10$, $\sigma = 0.30$, $S_0 = 100$, $K = 120$ and $T = 1$.

$$
d_1(0) = \frac{\ln(100/120) + (.10 + \frac{\sigma^2}{2})(1 - 0)}{.3\sqrt{1 - 0}} = -0.124,
$$

and $d_2(0) = -0.124 - .3 \times \sqrt{1 - 0} = -.424$.

The option price is $100\Phi(-.124) - e^{-.1} \times 120\Phi(-.424) = 8.62$.

The replicating portfolio consists of $\Phi(-.124) = 0.451$ shares of stock and an investment of $-e^{-.1} \times 120\Phi(-.424) = -36.48$ at the risk free rate.

Under the risk neutral measure, as of time 0, $\frac{S_1}{S_0}$ has a lognormal distribution with parameters $r - \frac{\sigma^2}{2} = 0.145$ and $\sigma = 0.3$. The option will be in the money at time 1 if $S_1 \geq 120$, or equivalently, if $\frac{S_1}{S_0} \geq 1.20$. The probability of this is

$$
P\left(\frac{S_1}{S_0} \geq 1.20\right) = P\left(\ln \frac{S_1}{S_0} \geq \ln 1.20\right) = P\left(\frac{\ln \frac{S_1}{S_0} - .145}{.3} \geq \frac{\ln 1.20 - .145}{.3}\right) = 1 - \Phi(.124) = 0.451.
$$

(b) At time 0.5 we have $d_1(.5) = \frac{\ln(110/120) + (.10 + \frac{\sigma^2}{2})(.5 - 0)}{.3\sqrt{.5 - 0}} = -0.068$,

and $d_2(.5) = -0.068 - .3 \times \sqrt{.5 - 0} = -.280$. The option price is

$$
110\Phi(-.068) - e^{-.05} \times 120\Phi(-.280) = 7.51.
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 553 -->

538
Section 32 Option Pricing

4. The BSM call option formula is $C_t(K,T) = S_t\Phi(d_1(t)) - Ke^{-r(T-t)}\Phi(d_2(t))$ and the put-call parity relationship is $P_t(K,T) = C_t(K,T) + Ke^{-r(T-t)} - S_t$. This becomes

$$
S_t\Phi(d_1(t)) - Ke^{-r(T-t)}\Phi(d_2(t)) + Ke^{-r(T-t)} - S_t.
$$

Combining the terms involving $S_t$ and the terms involving $K$ we have

$$
Ke^{-r(T-t)}[1 - \Phi(d_2(t))] \text{ and } -S_t[1 - \Phi(d_1(t))].
$$

Using the normal distribution relationship $\Phi(-z) = 1 - \Phi(z)$ the formulation for $P_t(K,T)$ becomes

$$
Ke^{-r(T-t)}\Phi(-d_2(t)) - S_t\Phi(-d_1(t)).
$$

![img-7.jpeg](_assets/Section 32 Option Pricing/p553-i0-img-7.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
