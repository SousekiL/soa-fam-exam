<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 43 Multiperiod Binomial Trees -->



<!-- page 869 -->

# Lesson 43

# Multiperiod Binomial Trees

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 16.5.3

There are no sample questions on multiperiod binomial trees, so perhaps exams won't have questions on them. If you're short of time, you may skip this lesson.

Usually binomial trees have lots of periods. An option is priced by starting at the end of the tree and recursively moving backwards. Usually, we set $u$ and $d$ to be the same at all nodes of the tree.

## EXAMPLE 43A

For a 6-month European put option on a stock, you are given:

i) The stock price is 150.
ii) The strike price is 160.
iii) $u = 1.3$ and $d = 0.7$.
iv) The continuously compounded risk-free rate is $6\%$.
v) There are no dividends.

The option is modeled with a 2-period binomial tree.

Determine the option premium.

## SOLUTION:

We draw the tree starting at the left and multiplying each number by $u$ and $d$ to get the next 2 nodes at the right. At the right of the tree, we list stock prices with option values below them in italics.

![img-0.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p869-i0-img-0.jpeg)

Each period of the tree is 3 months. The risk neutral probability of an increase is

$$
q = \frac{e^{0.06(0.25)} - 0.7}{1.3 - 0.7} = 0.525188
$$

We will pull back from the $uu$ (2 ups) and $ud$ (up and down) nodes on the right to the $u$ node. Let $P_{uu} = 0$ be the put value at the $uu$ node and $P_{ud} = 23.5$ be the put value at the $ud$ node. $P_u$, the value at the $u$ node, is

$$
P_u = e^{-rh} \left( q P_{uu} + (1 - q) P_{ud} \right) = e^{-0.015} \left( 0.525188(0) + 0.474812(23.5) \right) = 10.99195
$$

Similarly, we pull back from $du = ud$ and $dd$ to $d$.

$$
P_d = e^{-0.015} \left( 0.525188(23.5) + 0.474812(86.5) \right) = 52.61791
$$

Then we pull back from nodes $u$ and $d$ to the initial node.

$$
P = e^{-0.015} \left( 0.525188(10.99195) + 0.474812(52.61791) \right) = 30.2985
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 870 -->

43. MULTIPERIOD BINOMIAL TREES

For a European option, for which no early exercise is possible, it is possible to compute the option premium without computing the intermediate nodes. The payoffs are the values of the option at the ending nodes. The distribution of probabilities of the ending nodes is a binomial distribution with parameters  $m = n$ , the number of periods, and  $q = q$ , the risk-neutral probability of an up movement. Thus we calculate the expected value of the ending nodes using this distribution and then discount it for the full period.

In the above example, the probabilities of the 3 nodes are

|  uu | (2/2)(0.5251882) = 0.275823  |
| --- | --- |
|  ud | (2/1)(0.525188)(1 - 0.525188) = 0.498731  |
|  dd | (2/0)(1 - 0.525188)2 = 0.225446  |

The expected value of the ending put value is

$$
(0. 2 7 5 8 2 3) (0) + (0. 4 9 8 7 3 1) (2 3. 5) + (0. 2 2 5 4 4 6) (8 6. 5) = 3 1. 2 2 1 2 6
$$

The put premium is  $e^{-0.03}(31.22126) = 30.2985$ , as above.

It is also possible to compute  $\Delta$  and  $B$  at each node (the initial node,  $d$ , and  $u$ ). These calculations are done using the option values at the nodes. For example, at the initial node,

$$
\Delta = \frac {P _ {u} - P _ {d}}{S _ {u} - S _ {d}} = \frac {1 0 . 9 9 1 9 5 - 5 2 . 6 1 7 9 1}{1 9 5 - 1 0 5} = - 0. 4 6 2 5 1
$$

$$
B = e ^ {- 0. 2 5 r} \left(\frac {u P _ {d} - d P _ {u}}{u - d}\right) = e ^ {- 0. 0 1 5} \left(\frac {1 . 3 (5 2 . 6 1 7 9 1) - 0 . 7 (1 0 . 9 9 1 9 5)}{1 . 3 - 0 . 7}\right) = 9 9. 6 7 5 1 3
$$

and  $P_0 = \Delta S_0 + B = -0.46251(150) + 99.67513 = 30.2985$ . At the  $u$  node,

$$
\Delta = \frac {0 - 2 3 . 5}{2 5 3 . 5 - 1 3 6 . 5} = - 0. 2 0 0 8 5
$$

$$
B = e ^ {- 0. 0 1 5} \left(\frac {1 . 3 (2 3 . 5) - 0 . 7 (0)}{0 . 6}\right) = 5 0. 1 5 8 6 2
$$

and  $P_{u} = -0.20085(195) + 50.15862 = 10.99195$ . The values at the lower node are computed similarly.

The final tree, including information about the replicating portfolio, is shown in Figure 43.1.  $\Delta$  decreases to  $-1$  as the put gets further into the money. Similarly for a call,  $\Delta$  increases to 1 as the call gets further into the money.

In this example, the replicating portfolio was self-financing. What that means is that once you've made the initial payment at time 0, there is never any additional payment to rebalance the portfolio. For example, if the stock price goes up in the first period, you'd have to buy 0.26166 shares of stock and borrow 39.516351 to update the portfolio, but the net cost of the update is 0. Replicating portfolios of binomial trees for European options are always self-financing.

# Exercises

43.1. [2-F00:32] A nondividend paying stock has a current value of 100. In each of the next six-month periods, the stock price could rise by  $25\%$  or fall by  $25\%$ . The effective risk-free interest rate is  $6\%$  per year.

What is the price of a one-year European call on this stock with an exercise price of 90?

(A) 18.5

(B) 19.0

(C) 19.6

(D) 21.3

(E) 22.5

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 871 -->

EXERCISES FOR LESSON 43
849

![img-1.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p871-i0-img-1.jpeg)
Figure 43.1: Final binomial tree for example 43A

43.2. For a 1-year European put option on a stock whose prices are modeled with a binomial tree:

i) The tree has 2 periods.
ii) The stock price is 42.
iii) The strike price is 42.
iv) The continuously compounded risk-free interest rate is 0.04.
v) The stock pays no dividends.
vi)  $u = e^{0.34}$
vii)  $d = e^{-0.26}$

Determine the option's premium.

43.3. Future prices of a stock are modeled with a 2-period binomial tree. The risk-neutral probabilities of up movements at all nodes of the tree are equal.

A European option on the stock has the following prices:

![img-2.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p871-i1-img-2.jpeg)

Determine  $C_0$ , the price of the option at the initial node.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 872 -->

43. MULTIPERIOD BINOMIAL TREES

43.4. Future prices of a stock are modeled with the following 3-period binomial tree, with each period being 4 months:

![img-3.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p872-i0-img-3.jpeg)

Consider a European call option on the stock expiring in one year. The numbers on the ending nodes are the prices of the option at those nodes.

You are also given:

i) The risk neutral probability of an up move is 0.45.
ii) The continuously compounded risk-free interest rate is 5%.

Calculate the price of the call.

43.5. [CAS8-S00:28] An investor, wishing to insure herself against a decrease in the value of her stock without incurring the total cost of buying a European put option, makes use of a collar strategy, whereby she sells a European call option and purchases a put option.

Assume the following:

i) Stock prices change quarterly.
ii) The options mature in six months.
iii) The current stock price is 50.
iv) The call option strike price is 60.
v) The put option strike price is 45.
vi) Each quarter, the stock price will either increase or decrease by 20%.
vii) The risk-free interest rate is 5% per annum, compounded continuously.
viii) The stock pays no dividends.

Determine the initial cost of the collar.

43.6. [CAS8-S03:39] The current price of a nondividend paying stock is 50.

The stock value either increases by 6% or decreases by 5% every six months.

The annual continuously compounded risk-free rate is 3%.

Determine the value of a one-year European call option with a strike price of 52.

43.7. [CAS8-S04:30] You have the following information:

i) A stock will go up in value by 12% or down in value by 8% in a given year.
ii) The continuously compounded risk-free rate of interest is 5% per annum and the price of the stock is now 60.
iii) There exist options with an exercise price of 70 and maturity of two years.
iv) There are no dividends.

Assuming two years until expiration, determine the value of a European call on the stock.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 873 -->

EXERCISES FOR LESSON 43
851

43.8. [CAS3-S07:14] Consider the following information about a European call option on stock ABC:

i) The strike price is $95.
ii) The current stock price is $100.
iii) The time to expiration is 2 years.
iv) The continuously compounded risk-free rate is 5% annually.
v) The stock pays no dividends.
vi) The price is calculated using a 2-step Binomial Model where each step is one year in length.

The stock price tree is shown below:

![img-4.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p873-i0-img-4.jpeg)

Calculate the price of the call on stock ABC.

(A) Less than 13.50
(B) At least 13.50, but less than 14.00
(C) At least 14.00, but less than 14.50
(D) At least 14.50, but less than 15.00
(E) At least 15.00

43.9. [CAS3-S07:17] For a two-year European put option, you are given the following information:

i) The stock price is $35.
ii) The stock pays no dividends.
iii) The strike price is $32.
iv) The continuously compounded risk-free rate is 5%.
v) $u = e^{0.4}$ and $d = e^{-0.3}$.

Using a binomial tree with annual valuations, calculate the price of this option.

(A) Less than $3.00
(B) At least $3.00, but less than $3.40
(C) At least $3.40, but less than $3.80
(D) At least $3.80, but less than $4.20
(E) At least $4.20

43.10. [Advanced Derivatives:4] For a two-period binomial model, you are given:

i) Each period is one year.
ii) The current price for a nondividend-paying stock is 20.
iii) $u = 1.2840$, where $u$ is one plus the rate of capital gain on the stock per period if the stock price goes up.
iv) $d = 0.8607$, where $d$ is one plus the rate of capital loss on the stock per period if the stock price goes down.
v) The continuously compounded risk-free interest rate is 5

Calculate the price of a European call option on the stock with a strike price of 22.

(A) 0
(B) 1
(C) 2
(D) 3
(E) 4

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 874 -->

43. MULTIPERIOD BINOMIAL TREES

43.11. For a one-year European call option, you are given:

i) The stock price is 40.
ii) In each 3 month period, the stock price may increase 25% or decrease 20%.
iii) The option has strike price 20.
iv) The continuously compounded risk-free interest rate is 0.05.

Calculate the price of this option.

43.12. The price of a nondividend paying stock is 60. Over each 4-month period it may increase 20% or decrease 20%.

A special option pays 10 at the end of one year if the price of the stock is then between 50 and 70.

The continuously compounded risk-free interest rate is 3%.

Calculate the price of this option.

43.13. A European put option on a stock expires in one year. It is modeled using a 4-period binomial tree.

You are given:

i) The time-t price of the stock is $S(t)$.
ii) $S(0) = 100$
iii) The stock pays no dividends.
iv) The strike price of the put option is 150.
v) The continuously compounded risk-free interest rate is 0.02.
vi) The option's payoff is greater than 0 at all terminal nodes of the tree.

Determine the price of the option based on the binomial tree.

(A) 46

(B) 47

(C) 48

(D) 49

(E) 50

## Solutions

43.1. If the price rises twice, the call pays $100(1.25^2) - 90 = 66.25$. If it rises once, the call pays $100(1.25)(0.75) - 90 = 3.75$. The risk-neutral probability of rising in each period is

$$
q = \frac{1.06^{0.5} - 0.75}{1.25 - 0.75} = 0.559126
$$

So the price of the call is the risk-neutral probability weighted payoff discounted at the risk free rate:

$$
C = \frac{0.559126^2(66.25) + 2(0.559126)(1 - 0.559126)(3.75)}{1.06} = \boxed{21,28} \tag{D}
$$

43.2. The risk neutral probability of an up move is

$$
q = \frac{e^{0.02} - e^{-0.26}}{e^{0.34} - e^{-0.26}} = 0.393045
$$

Note that $42ud > 42$, so the option only pays off at the $dd$ node. Then

$$
\begin{array}{l}
S_{dd} = 42e^{-0.26(2)} = 24.96986 \\
P_0 = e^{-0.04}(1 - q)^2(42 - S_{dd}) = e^{-0.04}(1 - 0.393045)^2(42 - 24.96986) = \boxed{6,028}
\end{array}
$$

The full binomial tree, although not needed for the solution, is shown in Figure 43.2.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 875 -->

EXERCISE SOLUTIONS FOR LESSON 43
853

![img-5.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p875-i0-img-5.jpeg)
Figure 43.2: Binomial tree for solution to exercise 43.2

43.3. Let $h$ be the length of one period and let $x = e^{-rh}$ be the discount factor for one period. Let $C_{uu}$ be the price of the option at the upper node of the second period, $C_{ud}$ the price at the middle node, and $C_{dd}$ the price at the lower node. Let $C_u$ be the price of the option at the upper node of the first period and $C_d$ the price at the lower node. Then

$$
\begin{array}{l}
C_d = x q C_{ud} \\
x q = \frac{6.4}{16.6} = 0.385542 \\
C_u = x q C_{uu} + x (1 - q) C_{ud} = x q (C_{uu} - C_{ud}) + x C_{ud} \\
33.8 = 0.385542(62.8 - 16.6) + 16.6x \\
x = \frac{33.8 - 0.385542(46.2)}{16.6} = \frac{15.98795}{16.6} = 0.963130 \\
q = \frac{0.385542}{0.963130} = 0.400301 \\
\end{array}
$$

Therefore, the price of the option is

$$
C_0 = x (q C_u + (1 - q) C_d) = 0.963130(0.400301(33.8) + 0.599699(6.4)) = \boxed{16.73}
$$

43.4. The probabilities are a binomial distribution with $m = 3$, $q = 0.45$. The probabilities of the three upper nodes are:

$$
\begin{array}{l}
uuu \quad 0.45^3 = 0.091125 \\
uud \quad \binom{3}{2} (0.45^2)(0.55) = 0.334125 \\
udd \quad \binom{3}{1} (0.45)(0.55^2) = 0.408375 \\
\end{array}
$$

The weighted average of the call values is

$$
(0.091125)(45) + (0.334125)(25) + (0.408375)(5) = 14.49563
$$

Discounting for 1 year at $5\%$ results in $e^{-0.05}(14.49563) = \boxed{13.78867}$.

43.5. Figure 43.3 shows the development of the stock price and the payoffs after 6 months. The investor must pay 12 on the call she sold if the stock price goes up to 72, and gets 13 on the put she bought if the stock price goes down to 32. The risk-neutral probability of an up is

$$
q = \frac{e^{rh} - d}{u - d} = \frac{e^{0.0125} - 0.8}{1.2 - 0.8} = 0.531446
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 876 -->

43. MULTIPERIOD BINOMIAL TREES

![img-6.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p876-i0-img-6.jpeg)
Figure 43.3: Binomial tree for collar strategy of exercise 43.5. The investor buys a put with strike price 45 and sells a call with strike price 60.

![img-7.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p876-i1-img-7.jpeg)
Figure 43.4: Solution to exercise 43.7. Two-year European call with strike price 70 on stock with initial price 60.

and the expected payoff after 6 months is

$$
(0.531446^2)(-12) + 2(0.531446)(1 - 0.531446)(0) + (1 - 0.531446)^2(13) = -0.53516
$$

Discounting 6 months, the cost of the collar is $-0.53516e^{-0.025} = -0.522$.

43.6. The value of the stock after two ups is $50(1.06^2) = 56.18$. After one up an one down it is $50(1.06)(0.95) = 50.35 < 52$ and it is even lower after two downs, so the call only pays at the $uu$ node. The risk-neutral probability of an up (since each period of the tree is 6 months) is

$$
q = \frac{e^{0.03(0.5)} - 0.95}{1.06 - 0.95} = 0.591937
$$

so the value of the call option is $e^{-0.03}(0.591937^2)(56.18 - 52) = 1.4213$.

43.7. The risk-neutral probability of an up move is

$$
q = \frac{e^{0.05} - 0.92}{1.12 - 0.92} = 0.656355
$$

Figure 43.4 shows the development of the stock price and the call price. The call option only pays at the $uu$ node, where it pays $75.264 - 70 = 5.264$. Then $C_d = 0$ and

$$
C_u = e^{-0.05}(0.656355)(5.264) = 3.2866
$$

$$
C = e^{-0.05}(0.656355)(3.2866) = 2.0519
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 877 -->

EXERCISE SOLUTIONS FOR LESSON 43
855

A faster way to do the exercise is to directly calculate the probabilities of the ending nodes:

$$
C = e^{-0.10}(0.656355^2)(75.264 - 70) = 2.0519
$$

immediately. However, the official solution did it the first way.

43.8. First calculate the risk-neutral probability. Looking at the tree, we see that $u = 110/100 = 1.1$ and $d = 90/100 = 0.9$ and these are constant throughout the tree.

$$
q = \frac{e^r - d}{u - d} = \frac{e^{0.05} - 0.9}{1.1 - 0.9} = 0.756355
$$

The call pays off at the top 2 nodes. The probability of the top note is $q^2 = 0.756355^2 = 0.572074$ and the probability of the middle node is $2q(1 - q) = 2(0.756355)(0.243645) = 0.368564$. The expected value of the payoff is

$$
(121 - 95)(0.572074) + (99 - 95)(0.368564) = 16.3482
$$

whose present value is $16.3482e^{-0.05(2)} = 14.79$. (D)

43.9.

$$
\begin{array}{l}
u = e^{0.4} = 1.491824 \\
d = e^{-0.3} = 0.740818 \\
q = \frac{e^{0.05} - 0.740818}{1.491824 - 0.740818} = 0.413382 \\
\end{array}
$$

Then $35d^2 = 35(0.740818^2) = 19.2084$. The $ud$ node multiplies the price 35 by $e^{0.1}$ making it higher than 35, and certainly higher than 32, so there is no payoff there, and not at the $uu$ node. The option only pays off at the $dd$ node, where it pays $32 - 19.2084 = 12.7916$. The present value of the expected payoff is

$$
P = (12.7916)(1 - q)^2 e^{-0.05(2)} = (12.7916)(1 - 0.413382)^2(0.904837) = 3.98 \quad \text{(D)}
$$

43.10. The possible ending prices of the stock, from highest to lowest, are

$$
\begin{array}{l}
20(1.2840^2) = 32.97 \\
20(1.2840)(0.8607) = 22.10 \\
20(1.2840)(0.8607) = 14.82 \\
\end{array}
$$

Payoff occurs at the upper two nodes.

$$
\begin{array}{l}
q = \frac{e^{0.05} - 0.8607}{1.2840 - 0.8607} = 0.4502 \\
C = e^{-0.1}(0.4502^2(12.97) + 2(0.4502)(0.5498)(0.10)) = 2.0585 \quad \text{(C)} \\
\end{array}
$$

43.11. The ending prices of the stock, from lowest to highest, are

$$
\begin{array}{l}
40(0.8^4) = 16.384 \\
40(0.8^3)(1.25) = 25.6 \\
40(0.8^2)(1.25^2) = 40 \\
40(0.8)(1.25^3) = 62.5 \\
40(1.25^4) = 97.65625 \\
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 878 -->

43. MULTIPERIOD BINOMIAL TREES

Thus there is a payoff at 4 of the 5 nodes, and you'd have to sum up four payoffs and their probabilities. It may be easier to use put-call parity, since the put with strike 20 has only one payoff.

$$
1 - q = \frac {1 . 2 5 - e ^ {0 . 0 5 / 4}}{1 . 2 5 - 0 . 8} = 0. 5 2 7 6 0 3
$$

$$
P = 0. 5 2 7 6 0 3 ^ {4} e ^ {- 0. 0 5} (2 0 - 1 6. 3 8 4) = 0. 2 6 6 5 2 9
$$

$$
C - P = S - K e ^ {- r}
$$

$$
C = 0. 2 6 6 5 2 9 + 4 0 - 2 0 e ^ {- 0. 0 5} = \boxed {2 1. 2 4 1 9 4}
$$

If you do it the direct way, you'll end up with the following calculation of probabilities times payoffs, from low to high:

$$
C = e ^ {- 0. 0 5} \left((0. 0 7 7 4 8 7) (0) + (0. 2 7 7 5 1 7) (5. 6) + (0. 3 7 2 7 1 8) (2 0) + (0. 2 2 2 4 7 8) (4 2. 5) + 0. 0 4 9 8 0 0 (7 7. 6 5 6 2 5)\right) = \boxed {2 1. 2 4 1 9 4}
$$

43.12. The possible prices of the stock are, from top down,  $60(1.2^{3}) = 103.68$ ,  $60(1.2^{2})(0.8) = 69.12$ ,  $60(1.2)(0.8^{2}) = 46.08$ , and  $60(0.8^{3}) = 30.72$ . Only the price with 2 ups and 1 down is in the [50, 70] range.

In the following,  $C$  is the price of the option.

$$
q = \frac {e ^ {0 . 0 3 / 3} - 0 . 8}{1 . 2 - 0 . 8} = 0. 5 2 5 1 2 5
$$

$$
C = 1 0 e ^ {- 0. 0 3} (3) \left(0. 5 2 5 1 2 5 ^ {2}\right) \left(1 - 0. 5 2 5 1 2 5\right) = \boxed {5. 8 1 2 4}
$$

43.13. A European call with the same strike price and expiry date would be worthless based on this tree. Therefore by put-call parity the price of the put option is  $Ke^{-rt} - S = 150e^{-0.02} - 100 = \boxed{47.03}$ . (B)

![img-8.jpeg](_assets/Lesson 43 - Multiperiod Binomial Trees/p878-i0-img-8.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
