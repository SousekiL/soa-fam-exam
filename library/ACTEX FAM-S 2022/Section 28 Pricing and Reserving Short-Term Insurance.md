<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 28 Pricing and Reserving Short-Term Insurance -->



<!-- page 474 -->

# Section 28

## Pricing and Reserving Short-Term Insurance

Property and Casualty Coverages

The material in this section relates to Chapters 1 and 2 of the Ratemaking Text. Chapter 1 covers some very basic notions of insurance risk and how it is measured. Some of these have been covered in more detail earlier in this manual. The other main topic of Chapter 1 is utility theory and how it relates to insurance pricing and insurability of a risk. Chapter 2 is a review of some basic definitions and terminology that arise in short term (property and casualty) insurance. This section of the manual will provide a summary of utility theory from Chapter 1 and the topics in Chapter 2 including policy adjustments such as deductibles and limits that were reviewed earlier in the manual. For more detail, the text book should be read.

## Utility Theory

The utility function is a measure of the “utility” of a level of wealth. $u(w)$ denotes the utility of a wealth level of $w$. Utility is usually specific to a certain individual, so that different individuals may have different utility functions. It seems intuitive that $u(w)$ is an increasing function of $w$ (more wealth has more “value” or utility), which corresponds to $u'(w) > 0$, and we will assume this to be the case.

A measure of an individual’s tolerance to risk relates to the individual’s utility function through the concept of marginal utility. Marginal utility at a wealth level of $w$ is the change in utility with respect to wealth level. A discrete measure of marginal utility at wealth level $w$ is the amount of increase in utility when wealth is increased by one unit, in other words $u(w + 1) - u(w)$, and a continuous measure is $u'(w)$. In many circumstances, individuals have a decreasing marginal utility. This means that marginal utility gets smaller as wealth level increase; utility is increasing as wealth level increases, but the rate at which it is increasing is decreasing. In other words, the utility gained when wealth increases from $w$ to $w + 1$ is less than the utility gained when wealth increased from $w - 1$ to $w$, so that $u(w + 1) - u(w) < u(w) - u(w - 1)$. For a differentiable utility function this is equivalent to $u''(w) < 0$ which corresponds to a concave utility curve. This can be seen in the graph below of a utility function with decreasing marginal utility.

A widely accepted approach to determining how an individual assesses risk is to apply the expected utility principle. A basic description of how the expected utility principle is applied is as follows. Suppose that an individual has current wealth level $w$ and utility of wealth function $u(w)$ and suppose that the individual is presented with a risky outcome represented by a change in wealth represented by the random variable $X$, so that wealth level will change from $w$ to $w + X$ as a result of the random outcome. $X$ might represent the outcome of a gamble that

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 475 -->

Section 28 Pricing and Reserving Short-Term Insurance

the individual can choose to accept, or $X$ might represent the change in wealth level due to a potential loss ($X < 0$) that can occur due to possible damage to some property owned by the individual. In either case, the individual can apply the expected utility principle to determine the amount they would be willing to pay, say $P$ to accept the gamble or to insure against the loss.

In the case of a gamble, the individual can choose to not accept that gamble, in which case wealth level will remain at $w$, or the individual can choose to accept the gamble at a cost of $P$, in which case the individual's wealth level after the gamble is $w + X - P$. According to the expected utility principle, the individual would be indifferent to not accepting or accepting the gamble if the expected utility that results from those two options is the same. According to the expected utility principle, the price $P$ at which the individual would be indifferent is found from the solution of the equation $u(w) = E[u(w - P + X)]$. The individual would accept the gamble for any price that is less than or equal to $P$, but not at any price greater.

In the case in which the individual is subject to a random change in wealth level of $X$, possibly due to some accidental loss resulting in a wealth level of $w + X$ (we will assume $X < 0$), the individual would be willing to pay a premium $P$ to insure against the risk of loss. The expected utility principle in this case equates the individual's expected utility with no insurance to the individual's utility if insurance is purchased. The individual's wealth level with insurance is $w - P$ (current wealth level $w$ minus insurance premium $P$), so the equation to be solved for $P$ is $u(w - P) = E[w + X]$. The individual would be willing to pay a premium that is less than or equal to $P$ found from solving the equation.

![img-0.jpeg](_assets/Section 28 Pricing and Reserving Short-Term Insurance/p475-i0-img-0.jpeg)
Figure 28.1: Concave Utility Function - Decreasing Marginal Utility

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 476 -->

Section 28 Pricing and Reserving Short-Term Insurance
461

An individual with a decreasing marginal utility for wealth, as in the graph above, will be risk averse according to the expected utility principle. This means that the individual would not be willing to accept a gamble (random outcome) if the expected utility of wealth that results from accepting the gamble is less than the utility of wealth that the individual has without accepting the gamble.

Another way of looking at this is that a risk averse individual would not pay the “fair cost”, or expected cost, to enter into a situation with an uncertain outcome. That can be seen if we consider an individual with wealth level $w$ who is presented with a gamble with a $50\%$ chance of winning one unit of wealth and a $50\%$ chance of losing one unit. The expected change to the individual’s wealth level from accepting this gamble is 0, so using expected level of wealth as a measure of “fairness”, the fair price to accept this gamble is 0. From this individual’s point of view, however, in terms of utility there is more to lose if wealth drops from $w$ to $w - 1$ then there is to gain if wealth rises from $w$ to $w + 1$. It follows that the expected change in utility will be $< 0$ if the gamble is accepted. Therefore the expected utility resulting from accepting the gamble is less than the utility of not accepting the gamble. Since the price is 0 to not accept the gamble and the fair price is 0 to accept the gamble, and the utility level resulting from not accepting is greater than the expected utility of accepting, the individual would choose not to accept at the fair price of 0. This is illustrated in the following simplistic example.

Example 28.1. ☑ An individual has the following utility function:

$$
u(w) = \sqrt{w}
$$

The individual has a wealth level of 2 and is offered a gamble in which the individual will either win 0 or 2, with both outcomes being equally likely.

(a) Determine the expected wealth level and the expected utility of wealth if the gamble is accepted, and whether or not the individual would accept the gamble at the fair (expected) cost.

(b) Determine the price that the individual would be willing to pay to accept this gamble based on the expected utility principle.

Solution.

(a) If the gamble is accepted, the two equally likely wealth levels after the gamble are 2 and 4, with expected wealth level $2 \times 0.5 + 4 \times 0.5 = 3$. The fair cost for such a gamble would be 1, since the expected change in wealth level is an increase of 1, from the current level of 2 to expected level 3.

If the individual does not accept the gamble there will be no cost and they will have a utility of $u(2) = \sqrt{2} = 1.414$. If the individual does accept the gamble at a fair cost of 1, the possible wealth levels after the gamble will be $2 - 1 = 1$ and $4 - 1 = 3$, both being equally likely. The utility of those wealth levels are $u(1) = 1$ and $u(3) = 1.732$, with an expected utility of $1 \times 0.5 + 1.732 \times 0.5 = 1.366$.

The individual would choose to not accept the gamble at the fair price of 1 since the utility of 1.414 in that case is greater than the expected utility of 1.366 that results from accepting the gamble at that fair price of 1.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 477 -->

Section 28 Pricing and Reserving Short-Term Insurance

(b) We denote by $P$ the price that the individual would be willing to pay to accept the gamble based on the expected utility principle. As in part (a), if the individual chooses not to accept the gamble then the resulting utility will continue to be $u(2) = 1.414$.

If the individual accepts the gamble for a price of $P$, the resulting outcomes of the gamble are $2 - P$ and $4 - P$, with utilities $u(2 - P) = \sqrt{2 - P}$ and $u(4 - p) = \sqrt{4 - P}$.

According to the expected utility principle, the maximum amount that the individual is willing to pay to accept the gamble should satisfy the relationship

utility resulting from not accepting the gamble

= expected utility resulting from accepting the gamble

This results in an expected utility relationship of $\sqrt{2} = 0.5 \times \sqrt{2 - P} + 0.5 \times \sqrt{4 - P}$. With a bit of algebra (square both sides, simplify and square again) we solve for $P$, $P = 0.875$. This is the maximum amount the individual is willing to pay to accept the gamble based on the expected utility principle. We see that $0.875 < 1$ where 1 is the fair amount that should be paid based on actual outcomes, not utility-based outcomes. This illustrates the individual's risk aversion, an unwillingness to pay the fair amount to engage in a risky outcome.

We can express the conclusion in Example 28.1 in the following way. The individual will not accept the gamble because

expected utility that results from accepting the gamble

< utility resulting from not accepting the gamble.

Example 28.1 gives an illustration of a risk averse individual, i.e., one who will not willingly take on a gamble at its fair value. It was mentioned above that in individual with a concave utility function will be risk averse, also illustrated in the concave utility function in the graph above. Example 28.1 is a numerical illustration of that. The utility function in Example 28.1 is concave since $u''(w) = \frac{-1}{w^{3/2}} < 0$.

The relationship linking a concave utility function to risk aversion can be seen via the application of a result in statistics called Jensen's inequality, which states that if $X$ is a random variable and $u$ is a concave function (second derivative negative), then $E[u(X)] < u(E[X])$.

We can apply this relationship to Example 28.1 in the following way. We saw in Example 28.1(a) that the fair cost of the gamble is 1. We denote by $X$ the random variable representing the outcome of the gamble after paying the fair price of 1:

$$
X = \left\{ \begin{array}{l l} 2 - 1 = 1 &amp; \text{prob. } 0.5 \\ 4 - 1 = 3 &amp; \text{prob. } 0.5 \end{array} \right.,
$$

and $E[X] = 2$ leaving wealth level unchanged, as it should be if the gamble has a fair price. Considering utilities of outcomes, the random variable representing utility of outcomes is

$u(X) = \left\{ \begin{array}{ll} u(1) &amp; \text{prob. } 0.5 \\ u(3) &amp; \text{prob. } 0.5 \end{array} \right.$. Since $u'' < 0$ for the utility function in Example 28.1, when we apply Jensen's inequality we get $E[u(X)] < u(E[X]) = u(2)$. This shows that if the individual

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 478 -->

Section 28 Pricing and Reserving Short-Term Insurance 463

accepts the gamble at the fair price, the expected utility that results from the possible outcomes $(E[u(X)])$ is less than $u(E[X]) = u(2)$, the utility that would result from not accepting the gamble. Thus, this individual would not accept the gamble at the fair price and would only be willing to pay an amount less than the fair price (0.875 in 28.1(b)) to accept.

We will see shortly how risk aversion relates to allowing for a feasible insurance contract. First we note the opposite of a risk-averse individual is a risk-preferring individual, or a risk taker. Such an individual would willingly accept a gamble at the fair price and would, in fact, be willing to pay more than the fair amount to accept the gamble, the reverse of the risk-averse individual. The utility function of a risk-preferring individual is characterized by it being convex, meaning $u'' > 0$. For instance, if in Example 28.1 the utility function had been $u(w) = w^2$, a result opposite to that of the original example would have occurred. A risk-neutral individual is one whose utility function is linear, or equivalently, $u'' = 0$. A risk-neutral individual would be willing to pay the fair price exactly (or less) to accept a gamble.

We now consider the concept of insurability and the conditions that allow for a feasible insurance contract to be feasible. We will use a variation on Example 28.1 to provide a simple illustration.

Example 28.2. ☑ An individual has the following utility function:

$$
u(w) = \sqrt{w}
$$

The individual has a wealth level of 2 and is exposed to a risk of loss in which the individual will either lose their entire wealth and be reduced to a wealth level of 0 or will not lose any wealth, with both outcomes being equally likely.

(a) Determine the expected wealth level and the expected utility of wealth that will result from the risk. Determine the expected loss and whether or not the individual would pay the amount of the expected loss as a fair cost insurance premium to purchase insurance that covers the whole loss.

(b) Apply the expected utility principle to determine the insurance premium that the individual would be willing to pay to insure the whole loss.

Solution.

(a) The wealth level that results from the exposure to the risk is either 0 or 2, with each being equally likely, so the expected wealth level as a result of being exposed to the risk is 1, which corresponds to an expected loss is 1, and that could be regarded as the fair amount to pay as an insurance premium to cover the whole loss. If the amount of 1 is paid as an insurance premium to cover the entire loss then the individual’s wealth level that results from the insured risk is 1, with a utility of $u(1) = 1$, whether or not a loss occurs.

The utility of wealth that results from the uninsured risk is either $u(0) = \sqrt{0} = 0$ (if a loss occurs) or $u(2) = \sqrt{2} = 1.414$ (if no loss occurs). The expected utility of wealth as a result of the risk is $0.5 \times \sqrt{0} + 0.5 \times \sqrt{2} = \frac{1}{\sqrt{2}} = 0.707$. Since this expected utility from the uninsured risk is less than the utility from the insured risk with a premium of 1, the individual would prefer to insure at the fair price premium of 1 to get a higher utility.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 479 -->

464
Section 28 Pricing and Reserving Short-Term Insurance

(b) We denote by $P$ the price that the individual would be willing to pay for full insurance on the risk. After paying the premium the individual's wealth level is $2 - P$ and as a result of having full insurance, the individual's wealth level will stay at $2 - P$ whether the loss is 0 or 2.

As in (a), the expected utility of wealth that results from the uninsured risk is $\frac{1}{\sqrt{2}}$. According to the expected utility principle, the premium that the individual would be willing to pay for insurance should satisfy the relationship

expected utility resulting from purchasing insurance
= expected utility resulting from not purchasing insurance

This results in the equation $u(2 - P) = \sqrt{2 - P} = \frac{1}{\sqrt{2}}$. The solution is $P = 1.5$. The expected loss is 1, so we see that the risk-averse individual is will to pay more than the expected cost to eliminate the risk by purchasing full insurance. ☐

Example 28.1 showed that a risk-averse individual would not accept a gamble at the fair cost (or more). Example 28.2 shows that a risk-averse individual is willing to pay more than the fair cost as an insurance premium to fully insure a loss to which they are exposed.

This illustrates how a risk can be insurable and how insurance can be feasible. An insurer that has the capability of covering a large collection of independent losses will experience a loss per policy that, with a high probability, will be close to the expected loss per policy. That probability will be grow larger as the number of independent policies grows larger. The insurer can expect to have to pay out an amount in losses that is near the expected loss per policy, but the insurer will collect a premium which will be larger than the expected loss per policy, assuming that the policyholders are risk averse. This allows the insurer to expect to make a profit on a large portfolio of independent policies.

There are other characteristics are related to the insurability of a risk. The simple risk in Example 28.2 captures several of these characteristics.

- the risk must allow for insurance to be feasible, meaning that a potential policyholder must be willing to pay a premium that is sufficiently large to cover the cost of the risk and the related business expenses.
- there must be a way to calculate the value of the insurance, the actual potential losses that can occur
- the loss must be definite and not allow for surprise claims from the insured
- the loss must be a result of a random occurrence, not determined by the policyholder
- there should be homogeneity in risk classes, such as age homogeneity in life insurance and accident history in auto insurance
- separate insurable risks should be independent of one another in terms of the occurrence of claims and amounts

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 480 -->

Section 28 Pricing and Reserving Short-Term Insurance 465

## Types of Insurance Coverage

Insurance is regulated by state (US) and province (Canada) and there can be significant variations between jurisdictions.

### Automobile Insurance

- liability and medical benefit coverage are often mandatory with regulated minimum coverage. Other
- coverages are collision, uninsured motorist, other than collision.
- usually family and invited drivers are covered
- commercial auto insurance has a different price structure
- some states have at fault insurance in which the injured party must prove that the insured was at fault
- under no fault insurance the injured party is compensated by their own insurer
- no fault increases personal injury premium and decreases liability premium

### Liability

- covers damage to another vehicle, and injury to another person, with various minimum coverage limitations to coverage

### Medical Benefits

- also provides income replacement to policyholder

### Uninsured and Underinsured Motorist Coverage

- provides protection to policyholder if injured by an uninsured or underinsured motorist

### Collision and Other Than Collision

Other-than-Collision Coverage

- optional covering damage to insured’s vehicle, usually with a deductible (possibly recoverable)
- insurers can sue in at fault jurisdictions (subrogation)
- insurer can claim salvage value of vehicle when insured is paid full value
- premiums can vary by geographical area, age, gender and marital status of insured
- comprehensive coverage covers all perils except those specifically excluded
- specified perils cover only those listed
- all risks coverage combines collisions and OTC

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 481 -->

466 Section 28 Pricing and Reserving Short-Term Insurance

## Homeowners Insurance

### Section I-A

- Part A of a policy covers damage to house, named perils vs all-risks, with limit

- doctrine of proximate cause; peril must initiate unbroken sequence of events leading to a covered consequence

- deductible may be in effect for small loss

- disappearing deductible; deductible may disappear linearly for a larger loss: for example for a deductible of $D$ for losses below $A$ with linearly disappearing deductible for losses between $A$ and $B$ ($A < B$), for a loss $L$ between $A$ and $B$ the deductible is $\frac{B - L}{B - A} \times D$, and for a loss above $B$ the deductible is 0

|  Example 28.3. • A home insurance policy has a deductible of 1,000 for a loss below 5,000 and the deductible disappears linearly if the loss is between 5,000 and 10,000, with no deductible for losses over 10,000. Find the insurance payment resulting from a loss of amount 8,000.  |
| --- |

**Solution.**

Since the loss is between 5,000 and 10,000, the deductible will be $\frac{10,000 - 8,000}{10,000 - 5,000} \times 1000 = 400$.

The insurance payment will be $8,000 - 400 = 7,600$.

## Coinsurance

- a policy may have a coinsurance clause that is activated if a loss and the insured value is less than some specified percentage of the full value of the property at the time of the loss; in case of a loss, the insurer will not pay more than the insured value, and will pay a fraction of the loss based on the fraction that insured value is of the coinsured value

- coinsurance adjusts for loss distribution skewed to smaller claims and reduces anti-selection (anti-selection occurs when underwriting deficiencies allow a high risk group to purchase insurance at the same price as a lower-risk group)

|  Example 28.4. • A house has a value of 400,000 at the time of a loss. It is insured for $250,000 with an insurer that requires 75% of full coverage before full reimbursement. If coverage is below 75% of full coverage, the reimbursement is pro-rate based on 75% of what would have been paid if the 75% requirement had been met. Determine the amount paid by the insurer for each of the following losses.  |
| --- |

(i) 50,000
(ii) 200,000
(iii) 350,000

**Solution.**

In this case the insured value is 250,000, the co-insured value is $.75 \times 400,000 = 300,000$ and the loss amount will be represented by $X$ and the insurance payment by $I(X)$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 482 -->

Section 28 Pricing and Reserving Short-Term Insurance 467

We use the relationship $I(X) = \min\{250,000, \frac{250,000}{.75 \times 400,000} \times X\} = \min\{250,000, .8333X\}$.
(a) $X = 50,000$, $I(50,000) = \min\{250,000, 41,667\} = 41,667$
(b) $X = 200,000$, $I(200,000) = \min\{250,000, 166,667\} = 166,667$
(c) $X = 350,000$, $I(350,000) = \min\{250,000, 291,667\} = 250,000$

## Section 1-B,C,D

- Part B describes coverage of other structures such as a garage are part B
- Part C is coverage of contents and personal property are in, with limits, usually percentage of the property value; also *inside limits* on specific items and values per a *schedule*; also covers loss during travel
- Part D covers living expense

## Section II

- liability coverage, injury or property damage to a third party

## Tenants Package

- for renters, personal property, reduced liability

## Workers Compensation

- government plan for covered occupations so workers do not sue employer, no-fault
- benefits include medical care, disability income, death benefit, rehab

## Fire Insurance

- standard fire policy must have coverage for one or more of
(1) personal coverage for buildings
(2) commercial coverage
(3) vandalism
(4) living expenses

## Marine Insurance

- for losses due to commercial transportation, trucking, by water

## Liability Insurance

- personal injury to third party, product liability, errors and omissions, medical malpractice, professional liability, directors liability, employment practices, cyberliability
- low claim frequency but high value, high litigation cost

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 483 -->

468
Section 28 Pricing and Reserving Short-Term Insurance

## Limits to Coverage

- - deductible: fixed dollar, fixed percentage, linear disappearing deductible, franchise deductible,
- - policy limit

Example 27.1 in the previous section illustrates some limits to insurance coverage, including a basic deductible. Insurance involving deductibles was reviewed in Section 11 of this manual).

## Insurance With a Deductible

An insurance policy with a deductible specifies a deductible amount, say $d$. If a loss of amount $X$ occurs, the insurer pays nothing if the loss is less than the deductible amount $d$, and the insurer pays the policyholder the amount of the loss in excess of $d$ if the loss is greater than $d$. The amount paid by the insurer can be described as:

$$
\left\{ \begin{array}{l l} 0 &amp; \text{if } X \leq d \\ X - d &amp; \text{if } X > d \end{array} \right. = \max \{X - d, 0\}
$$

This type of insurance policy that we have been considering is also referred to as having an ordinary deductible of amount $d$. Two variations on deductible insurance are the franchise deductible, and the disappearing deductible.

- Franchise deductible: A franchise deductible of amount $d$ refers to the situation in which the insurer pays 0 if the loss is below $d$ (as in the case of the ordinary deductible), but pays the full amount of loss if the loss is above $d$. The amount paid by the insurer in this case can be described as:

$$
\left\{ \begin{array}{l l} 0 &amp; \text{if } X \leq d \\ X &amp; \text{if } X > d \end{array} \right.
$$

## Insurance Policy Limit

A policy limit of amount $u$ indicates that the insurer will pay a maximum amount of $u$ when a loss occurs. Therefore, the amount paid by the insurer can be described as:

$$
\left\{ \begin{array}{l l} X &amp; \text{if } X \leq u \\ u &amp; \text{if } X > u \end{array} \right.
$$

Example 28.5. A loss random variable is uniformly distributed between 0 and 2000. A deductible of 200 is applied before any insurance payment. Find the expected insurance payment in each of the following cases.

(i) The deductible is an ordinary deductible.
(ii) The deductible is a franchise deductible.

## Solution:

(i) The expected insurance payment is $\int_{200}^{2000} (x - 200) \times \frac{1}{2000} dx = 810$.
(ii) The expected insurance payment is $\int_{200}^{2000} x \times \frac{1}{2000} dx = 990$.

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 484 -->

Section 28 Pricing and Reserving Short-Term Insurance
469

Example 28.6. A loss random variable is uniformly distributed between 0 and 2000. An insurance policy pays the loss up to a maximum of 200. Find the expected amount paid by the insurer when a loss occurs.

Solution:

The expected amount paid by the insurer is

$$
\int_{0}^{200} x \times \frac{1}{2000} dx + 200 \times [1 - F_{X}(200)] = 10 + (200)(1 - 0.1) = 190.
$$

Example 28.7. A loss random variable is uniformly distributed on $(0, 1000)$. Find the mean and variance of the insurance payment in each of the following cases.

(a) The policy has an ordinary deductible of 250.
(b) The policy has a limit of 500.
(c) The policy has a combination of an ordinary deductible of 250 and maximum insurance payment of 250.

Solution:

Suppose the insurance payment is $Y$.

(a) $E[Y] = \int_{250}^{1000}(x - 250)\times \frac{1}{1000} dx = \frac{(x - 250)^2}{2(1000)} \big|_{x = 250}^{x = 1000} = 281.25$

$$
E[Y^{2}] = \int_{250}^{1000}(x - 250)^{2} \times \frac{1}{1000} dx = \frac{(x - 250)^{3}}{3(1000)} \big|_{x = 250}^{x = 1000} = 140,625
$$

$$
Var[Y] = E[Y^{2}] - (E[Y])^{2} = 140,625 - (281.25)^{2} = 61,523
$$

(b) $E[Y] = \int_{0}^{500} x \times \frac{1}{1000} dx + 500[1 - F(500)] = 125 + 500 \times \left(1 - \frac{1}{2}\right) = 375$

$$
E[Y^{2}] = \int_{0}^{500} x^{2} \times \frac{1}{1000} dx + (500)^{2} \times [1 - F(500)] = 41,667 + 125,000 = 166,667
$$

$$
Var[Y] = E[Y^{2}] - (E[Y])^{2} = 26,042
$$

(c) The maximum policy payment is 250. Since there is a deductible of 250, the maximum policy payment will occur if the loss is 500 or more. Then:

$$
E[Y] = \int_{250}^{500}(x - 250) \times \frac{1}{1000} dx + 250 \times [1 - F(500)] = 31.25 + 250 \times \frac{1}{2} = 156.25
$$

$$
E[Y^{2}] = \int_{250}^{500}(x - 250)^{2} \times \frac{1}{1000} dx + 250^{2} \times [1 - F(500)] = 5208 + 31,250 = 36,458
$$

$$
Var[Y] = E[Y^{2}] - (E[Y])^{2} = 12,044
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 485 -->

470
Section 28 Property and Casualty Coverages

# Section 28 Problem Set

## Property and Casualty Coverages

1. ☑ An individual has wealth level 100.

(a) The individual is considering accepting a gamble which will either pay 0 or pay 10, with each outcome being equally likely. Apply the expected utility principle to determine the maximum amount the individual would pay to accept the gamble for each of the following utility functions for the individual:

(i) $u(w) = \sqrt{w}$
(ii) $u(w) = w^2$

(b) Suppose that the individual is exposed to a risk of loss for which the loss is either 0 or 10, with each loss being equally likely. Determine the maximum amount the individual would pay to fully insure the risk for each of the utility functions given in part (a).

2. ☑ An individual has a wealth level of 100. The individual is exposed to a random loss which is has a distribution that is uniform on the interval from 0 to 10. Determine the amount the individual would be willing to pay for full insurance on the loss for each of the following two utility functions:

(i) $u(w) = \sqrt{w}$
(ii) $u(w) = w^2$

3. ☑ An insurance policy is written to cover a loss, $X$, where $X$ has a uniform distribution on [0, 1000]. At what level must a deductible be set in order for the expected payment to be 25% of what it would be with no deductible?

(A) 250
(B) 375
(C) 500
(D) 625
(E) 750

4. ☑ An insurance policy reimburses a loss up to a benefit limit of 10. The policyholder’s loss, $Y$, follows a distribution with density function:

$$
f(y) = \begin{cases}
\frac{2}{y^3} &amp; \text{for } y > 1 \\
0 &amp; \text{otherwise.}
\end{cases}
$$

What is the expected value of the benefit paid under the insurance policy?

(A) 1.0
(B) 1.3
(C) 1.8
(D) 1.9
(E) 2.0

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 486 -->

Section 28 Problem Set Solutions
471

# Section 28 Problem Set Solutions

1. (a) Denote by $P$ the amount paid to accept the gamble. The utility that results from not accepting the gamble is $u(100)$. If the individual accepts the gamble at a cost of $P$, the wealth level that results will be either $100 - P$ or $110 - P$. The expected utility is $u(100 - P) \times 0.5 + u(110 - P) \times 0.5$. The equation representing the expected utility principle is $u(100) = u(100 - P) \times 0.5 + u(110 - P) \times 0.5$. Utility function (i) is for a risk-averse utility function and (i) is a risk-preferring utility function. For the two utility functions considered we have the following.

(i) $\sqrt{100} = \sqrt{100 - P} \times 0.5 + \sqrt{110 - P} \times 0.5$, from which we get $P = 4.9375$, which is less than the expected gain of 5 from the gamble, consistent with risk aversion.

(ii) $100^{2} = (100 - P)^{2} \times 0.5 + (110 - P)^{2} \times 0.5$, from which we get tow possible values for $P$, 5.125 and 204.875. We ignore the large root since that is more than the largest payoff of 10. 5.125 is greater than the expected return from the gamble, and this is consistent with risk-preferring.

(b) Denote by $Q$ the amount the amount paid for insurance. The utility that results from purchasing insurance is $u(100 - Q)$. If the individual does not purchase insurance then the wealth level after the loss is either 100 (if the loss is 0) or 90 (if the loss is 10). The equation representing the expected utility principle is $u(100 - Q) = u(100) \times 0.5 + u(90) \times 0.5$. For the two utility functions considered we have the following.

(i) $\sqrt{100 - Q} = \sqrt{100} \times 0.5 + \sqrt{90} \times 0.5$, from which we get $Q = 5.066$, which is more than the expected loss of 5, consistent with risk aversion.

(ii) $(100 - Q)^{2} = 100^{2} \times 0.5 + 90^{2} \times 0.5$, from which we get $Q = 4.87$, less than the expected loss of 5. This is consistent with being risk-preferring as such an individual would prefer to be subject to the risk rather than pay the fair amount of 5 for insurance.

2. With an insurance premium of $Q$ the expected utility principle equation is $u(100 - Q) = E[u(100 - X)]$, where $X$ denotes the loss random variable.

(i) $\sqrt{100 - Q} = E[\sqrt{100 - X}]$.

This equation becomes $\sqrt{100 - Q} = \int_{0}^{10}(100 - x)^{0.5}\times 0.1dx = 9.75$.

Solving for $Q$ results in $Q = 5.022$.

(ii) $(100 - Q)^{2} = E[(100 - X)^{2}] = \int_{0}^{10}(100 - x)^{2}\times 0.1dx = 9,033.33$.

Solving for $Q$ results in $Q = 4.96$.

3. Expected payment with no deductible is 500 (mean of a uniform distribution on interval from 0 to 1000). With deductible $d$, the amount paid on a loss of amount $x$ is

$$
\left\{ \begin{array}{l l} 0 &amp; x \leq d \\ x - d &amp; x > d \end{array} , \text{ and the expected payment is } \int_{d}^{1000} (x - d) \times 0.001 \, dx = 0.0005 \times (1000 - d)^{2}. \right.
$$

In order for this to be $25\%$ of the expected payment with no deductible, we must have

$$
0.0005 \times (1000 - d)^{2} = 0.25 \times 500 \rightarrow d = 500.
$$

Answer C

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 487 -->

472
Section 28 Distribution Tail Behavior

4. Amount paid= $\left\{ \begin{array}{ll} y &amp; 1 < y \leq 10 \\ 10 &amp; y > 10 \end{array} \right.$

Expected amount paid = $\int_{1}^{10} y \times f(y) \, dy + (10)P[Y > 10]$

$$
P[Y > 10] = \int_{10}^{\infty} f(y) \, dy = \int_{10}^{\infty} \frac{2}{y^3} \, dy = \frac{1}{100}
$$

Expected amount paid = $\int_{1}^{10} y \times \frac{2}{y^3} \, dy + 10 \times 0.01 = 1.8 + 0.1 = 1.9.$

Answer D

![img-1.jpeg](_assets/Section 28 Pricing and Reserving Short-Term Insurance/p487-i0-img-1.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022
