<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 38 Policy Values: Recursive Formulas -->



<!-- page 767 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 38

## Policy Values: Recursive Formulas

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 7.2.3, 7.3.1

## 38.1 Net premium policy value

Let's discuss recursions for fully discrete net premium policy values. Let $\pi_{k-1}$ be the net premium for year $k$, paid at time $k-1$, $k = 1, 2, 3, \ldots$ and let $b_k$ be the benefit paid at time $k$ if death occurs in the $k^{\text{th}}$ year of the policy, $k = 1, 2, 3, \ldots$.

Let's logically develop a recursion. Suppose we start with the net premium policy value at time $k - 1$ and add the net premium $\pi_{k-1}$. Accumulate this sum with interest. The result must fund the following:

- The benefit for those who die, or $q_{x+k-1}b_k$.
- The net premium policy value at time $k$ for those who survive, or $p_{x + k - 1} \cdot kV$

Therefore, we have the following recursive formula:

$$
\left(k - 1 V + \pi_{k-1}\right) (1 + i) = q_{x + k - 1} b_k + p_{x + k - 1} \cdot kV
$$

Solving for $kV$, we get

$$
\frac{(k - 1V + \pi_{k-1})(1 + i) - b_k q_{x + k - 1}}{p_{x + k - 1}} = kV \tag{38.1}
$$

Another way to state the derivation is that the net premium policy value at time $k - 1^+$ right after the premium is paid, or $k - 1V + \pi_{k-1}$, accumulated with interest must fund:

- For everyone alive at the beginning of the year, the net premium policy value at time $k$.
- For those who die during the year, the excess of the benefit over the net premium policy value, which is called the net amount at risk (NAR).

Therefore:

$$
\left(k - 1 V + \pi_{k-1}\right) (1 + i) = q_{x + k - 1} \left(b_k - kV\right) + kV \tag{38.2}
$$

You only need to be able to write one of these recursive equations, since they can easily be derived from each other.

To start the recursion off, you can start at time 0, since $0V = 0$. You can also start at the end, at which point the net premium policy value is 0. The following rules help:

1. For paid up insurance, the net premium policy value is the net single premium.
2. For term insurance, the net premium policy value at expiry is 0.
3. For endowment insurance, the net premium policy value right before maturity is the endowment benefit.
4. Deferred annuities and insurances have no benefits during the deferral period, so omit the $b_k q_{x+k-1}$ term in equation (38.1) for recursions during the deferral period.



<!-- page 768 -->

38. POLICY VALUES: RECURSIVE FORMULAS

EXAMPLE 38A * For a fully discrete 20-pay whole life insurance for 1000 on (50), the net premium is 35. You are given:

i) $i = 0.05$
ii) $q_{69} = 0.02$
iii) $q_{70} = 0.03$
iv) $A_{70} = 0.6$

Calculate the net premium policy value at time 19.

SOLUTION: $q_{70}$ was provided to confuse you.

Since the policy is paid-up at age 70, the net premium policy value at time 20 is $1000A_{70} = 600$. Then by the recursive formula, we have

$$
\begin{array}{l}
\frac{(19V + 35)(1.05) - 1000(0.02)}{1 - 0.02} = 600 \\
19V = \frac{600(0.98) + 20}{1.05} - 35 = \boxed{544.0476} \\
\end{array}
$$

EXAMPLE 38B * For a fully discrete 10-year term insurance policy for 1000 on (60), you are given:

i) $q_{68} = 0.02$
ii) $q_{69} = 0.025$
iii) The net premium is 16.
iv) $8V = 9$

Determine the interest rate used for calculating the net premium policy value.

SOLUTION: The net premium policy value at time 10 for a 10-year term insurance is 0. We carry out two recursions. The first recursion is

$$
\begin{array}{l}
\frac{(9 + 16)(1 + i) - 1000(0.02)}{1 - 0.02} = 9V \\
\frac{25(1 + i) - 20}{0.98} = 9V \\
\end{array}
$$

The second recursion is

$$
\frac{(9V + 16)(1 + i) - 1000(0.025)}{1 - 0.025} = 0
$$

Substituting for $9V$ from $(^{*})$,

$$
\left(\frac{25(1 + i) - 20}{0.98} + 16\right)(1 + i) - 25 = 0
$$

Let $x = 1 + i$ and solve the quadratic in $x$.

$$
\begin{array}{l}
\frac{25}{0.98}x^2 + \left(16 - \frac{20}{0.98}\right)x - 25 = 0 \\
25.5102x^2 - 4.4082x - 25 = 0 \\
x = \frac{4.4082 + \sqrt{2570.45}}{2(25.5102)} = 1.0801 \\
\end{array}
$$

$\boxed{8.01\%}$ interest was used.

This question can also be worked out using the prospective formula.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 769 -->

38.1. NET PREMIUM POLICY VALUE

![img-0.jpeg](_assets/Lesson 38 - Policy Values - Recursive Formulas/p769-i0-img-0.jpeg)

Quiz 38-1 For a fully discrete whole life policy of 1000 on $(x)$, $7V = 250$ and $8V = 300$. You are given:

i) $q_{x + 7} = 0.02$
ii) $q_{x + 8} = 0.03$
iii) $i = 0.05$

Determine the net premium.

Equation 38.2 is useful if you wish to solve for $q_{x + k - 1}$. The quantity $q_{x + k - 1}(b_k - {}_kV)$ is called the "tabular cost based on the net amount at risk", since it is the cost of mortality based on a table—the table the $q$'s came from.

EXAMPLE 38C For a fully discrete whole life insurance of 1000 on (35), you are given:

i) The net premium is 21
ii) $9V = 115$
iii) $10V = 135$
iv) $i = 0.04$

Calculate $q_{44}$

SOLUTION: Using equation (38.2),

$$
\begin{array}{l}
(115 + 21)(1.04) - 135 = q_{44}(1000 - 135) \\
q_{44} = \frac{136(1.04) - 135}{865} = \boxed{0.007445} \\
\end{array}
$$

Recursions are helpful for working out questions in which a parameter changes for one duration.

EXAMPLE 38D For a fully discrete whole life insurance of 1000 on $(x)$, the net premium policy value at time 15 is 221. The calculation of this net premium policy value assumed $i = 4\%$ and $q_{x + 14} = 0.005$. It then turned out that due to an additional hazard only at duration 15, $q_{x + 14}$ is 0.01. Assume that the premium is not changed. By how much does the expected value of the future loss at time 14 increase?

SOLUTION: Let $\pi$ be the net premium. Consider the recursion of the policy value from time 14 to time 15.

$$
(14V + \pi)(1 + i) - 1000q_{x + 14} = (1 - q_{x + 14})_{15}V
$$

or

$$
(14V + \pi)(1 + i) - (1000 - 15V)q_{x + 14} = 15V
$$

We see that if $q_{x + 14}$ is increased by 0.005 and everything else except for $14V$ is fixed, $14V$ is increased by

$$
\frac{(1000 - 15V)(0.005)}{1 + i} = \frac{0.005(1000 - 221)}{1.04} = \boxed{3.7452}
$$

If the premium is not increased at any duration, then $14V$ is no longer the policy value since the EPV of the benefits at issue is higher than the EPV of the premiums at issue.

On rare occasions, you may move forwards or backwards more than one duration. You can reason out a recursive formula to go forward two durations. Start with the policy value at time $k - 2$, and accumulate it with 2 years of interest. Add two premiums, one accumulated with two years of interest and one conditional on one year survival and accumulated with one year of interest. Subtract two years of death benefits, the first one accumulated with one year of interest. This fund is for the survivors, so divide by $2p_{x + k - 2}$. The resulting formula is

$$
\frac{k - 2V(1 + i)^2 + \pi_{k - 2}(1 + i)^2 + \pi_{k - 1}p_{x + k - 2}(1 + i) - b_{k - 1}q_{x + k - 2}(1 + i) - b_{k - 1}|q_{x + k - 2}}{2p_{x + k - 2}} = {}_kV
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 770 -->

38. POLICY VALUES: RECURSIVE FORMULAS

EXAMPLE 38E For a fully discrete 10-year term insurance of 1000 on (30):

i) The net premium is 4.40.
ii) $q_{36} = 0.005$
iii) $q_{37} = 0.006$
iv) $i = 0.06$
v) $8V = 2.50$

Calculate $_{6}V$.

SOLUTION: Going backwards, we multiply $_{8}V$ by $_{2}p_{36} = (0.995)(0.994) = 0.98903$ and add the benefits paid for two years accumulated with interest:

$$
2.50(0.98903) + 0.005(1000)(1.06) + (0.995)(0.006)(1000) = 13.7426
$$

Then we subtract the premiums accumulated with interest

$$
13.7426 - 4.40(1.06(0.995) + 1.06^2) = 4.15808
$$

Dividing by interest leads to the final result.

$$
\frac{4.15808}{1.06^2} = \boxed{3.70}
$$

□

# 1/mthly premiums

The recursive formula may be used for policies with $1/m$thly premiums and death benefits. The recursions would then go from $_{k/m}V$ to $_{(k+1)/m}V$. If the period for benefit payment is shorter than the premium period (for example, quarterly premiums but benefits paid at end of month of death), one may use the death benefit period for the recursion and not add a premium if not appropriate. For example, for a monthly insurance with quarterly premiums, one may perform monthly recursions, but the quarterly premium would only be added for the recursions going from the policy value at the beginning of the $0^{\text{th}}$, $3^{\text{rd}}$, $6^{\text{th}}$, and $9^{\text{th}}$ months of the year to the following month.

# 38.2 Insurances and annuities with payment of policy value upon death

The material in this subsection is covered in Actuarial Mathematics for Life Contingent Risks only in exercise 7.18 (second edition) and exercise 7.17 (third edition). However, there was one question apiece on the Fall 2012, Spring 2013, and Fall 2016 exams on this topic, so don't skip it.

Consider a fully discrete policy that pays the net premium policy value at the end of the year of death. The policy may pay the net premium policy value in addition to a specified amount, or may pay only the net premium policy value. We would like to calculate the net premium and net premium policy values for this policy.

To do this, let's write the recursive formula in the following form:

$$
(j_{-1}V + \pi_{j-1})(1 + i) = q_{x+j-1}b_j + p_{x+j-1j}V
$$

Here, $\pi_{j-1}$ is the net premium payable at time $j-1$; in other words, the $j^{\text{th}}$ net premium. $b_j$ is the total benefit (including the net premium policy value if that is payable on death) payable at the end of the year for death in year $j$. As we said at the beginning of the lesson, this formula says that if you accumulate the starting policy value plus premium with interest, you will have enough to pay the death benefit to those who die and the net premium policy value to those who survive. Now assume that $b_j$ is a specified face amount, which we'll call FA, plus the net premium policy value. Then the formula becomes

$$
(j_{-1}V + \pi_{j-1})(1 + i) = q_{x+j-1}(\mathrm{FA} + jV) + p_{x+j-1j}V = \mathrm{FA}q_{x+j-1} + jV
$$

or

$$
jV = (j_{-1}V + \pi_{j-1})(1 + i) - q_{x+j-1}\mathrm{FA} \tag{38.3}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 771 -->

38.2. INSURANCES AND ANNUITIES WITH PAYMENT OF POLICY VALUE UPON DEATH
749

Compare this to equation (38.1). The difference is that in this formula, we do not divide by $p_{x+j-1}$ when going from $j-1V$ to $jV$. As a result, the policy value at time $k$ for a policy with payment of policy value at death is the accumulation of premiums through time $k$ minus the accumulation of face amount times mortality probability, with the two accumulations done with interest only, not mortality. Keep in mind that premiums are paid at the beginning of the year and benefits are paid at the end of the year. Assuming a level premium $\pi$ and a level face amount FA,

$$
{}_{k}V = \pi \bar{s}_{\widehat{\Sigma}} - \mathrm{FA} \sum_{j=1}^{k} \eta_{x+j-1} (1 + i)^{k-j} \tag{38.4}
$$

To use this formula, we select a $k$ for which we know ${}_{k}V$; for example, $k = n$ for an $n$-year endowment insurance, an $n$-year term insurance, or an $n$-year deferred annuity. We solve the equation for $\pi$ using $k = n$. Then we can calculate the policy value for any time $k$, either using this formula or using recursion.

Now let's discuss cases for which the policy value can be calculated without too much work, since those are the only cases that could be exam questions.

## Deferred annuities and insurances

The first case, and the one appearing most frequently on exams, is $\mathrm{FA} = 0$. In other words, an $n$-year deferred insurance or annuity which pays the net premium policy value during the deferral period. The formula is intuitive in this case. Consider a person wishing to fund an $n$-year deferred life annuity—due by paying a premium at the beginning of the year for $n$ years. Compare the following two alternatives:

|  Open up a bank account. Deposit $\pi$ at the beginning of each year for $n$ years. If the depositor dies, the estate will close the account and receive the proceeds, the deposits accumulated with interest. | Buy an $n$-year deferred life annuity—due from an insurance company. Pay a premium of $\pi$ at the beginning of each year for $n$ years. If the policyholder dies, the company refunds the premiums with interest.  |
| --- | --- |

Is there any difference between these two alternatives? No. What is $\pi$ for the first method? You want to accumulate $\bar{a}_{x+n}$ at the end of $n$ years, and your funds will accumulate to $\pi \bar{s}_{\widehat{\Sigma}}$, so $\pi = \bar{a}_{x+n} / \bar{s}_{\widehat{\Sigma}}$. So that is the net premium. And what is the bank's liability to the policyholder? Just the value of the bank account, which is $\pi \bar{s}_{\widehat{\Sigma}}$ at time $k$. So that is the net premium policy value. In symbols

$$
{}_{k}V = \pi \bar{s}_{\widehat{\Sigma}} \tag{38.5}
$$

The same logic works for a deferred insurance. In both cases, the net premium policy value is the accumulation of net premiums with interest. That sentence is also true if read backwards: the accumulation of net premiums with interest is the net premium policy value.

**EXAMPLE 38F** Karen, age 35, purchases a 30-year deferred whole life annuity—due with annual payments of 10,000 beginning at age 65. Premiums are payable for 30 years. Level net premiums are payable each year. If Karen dies during the deferral period, premiums are refunded with $5\%$ interest.

You are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.05$

Calculate the net premium policy value at the end of year 20.

**SOLUTION**: On a deferred annuity, if the premiums are refunded with interest on death, that means that the net premium policy value is refunded on death. So equation (38.4) with $\mathrm{FA} = 0$ is applicable.

According to the Standard Ultimate Life Table, $\bar{a}_{65} = 13.5498$. The net premium is then $\frac{10,000(13.5498)}{\bar{s}_{\widehat{\Sigma}}}$. The net premium policy value at time 20 is the accumulation of these premiums with interest only, so

$$
{}_{20}V = \frac{135,498 \bar{s}_{\widehat{\Sigma}}}{\bar{s}_{\widehat{\Sigma}}} = \frac{135,498(1.05^{20} - 1)}{1.05^{30} - 1} = \frac{135,498(1.653298)}{3.321942} = \boxed{67,436}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 772 -->

38. POLICY VALUES: RECURSIVE FORMULAS

As you can see from this example the formula for the net premium for an $n$-year whole life annuity-due on $(x)$ with refund of premiums with interest during the deferral period is

$$
\pi = \frac {\bar {a} _ {x + n}}{\bar {s} _ {\Pi}}
$$

and the formula for the $k^{\mathrm{th}}$ net premium policy value, $k \leq n$, is

$$
{ } _ { k } V = \frac { \bar { a } _ { x + n } \bar { s } _ { \overline { { \Pi } } } } { \bar { s } _ { \Pi } }
$$

## Develop formulas

An exam question could ask you to develop a formula, and give you five answer choices with formulas.

**EXAMPLE 38G** A 10-year fully discrete endowment insurance on (50) pays a benefit of 1 plus the net premium policy value upon death. The endowment benefit is 1.

1. Develop a formula for the annual premium.
2. Develop a formula for $kV$, $k < 10$.

**SOLUTION:** 1. Let $\pi$ be the premium. Apply equation (38.4) at $k = 10$:

$$
\begin{array}{l}
1 = \pi \bar {s} _ {\overline {1 0}} - v \sum_ {j = 1} ^ {1 0} q _ {5 0 + j - 1} (1 + i) ^ {1 1 - j} \\
\pi = \boxed {\frac {1 + \sum_ {j = 1} ^ {1 0} q _ {5 0 + j - 1} (1 + i) ^ {1 0 - j}}{\bar {s} _ {\overline {1 0}}}}
\end{array}
$$

2. Apply equation (38.4) at $k < 10$:

$$
\begin{array}{l}
{ } _ { k } V = \pi \bar { s } _ { \overline { { \Pi } } } - v \sum _ { j = 1 } ^ { k } q _ { 5 0 + j - 1 } ( 1 + i ) ^ { k - j + 1 } \\
= \boxed { \pi \bar { s } _ { \overline { { \Pi } } } - \sum _ { j = 1 } ^ { k } q _ { 5 0 + j - 1 } (1 + i ) ^ { k - j } } \\
\end{array}
$$

You should be able to translate this formula as needed. For example,

$$
\frac {1 + \sum_ {j = 1} ^ {1 0} q _ {5 0 + j - 1} (1 + i) ^ {1 0 - j}}{\bar {s} _ {\overline {1 0}}} = \frac {v ^ {1 0} + \sum_ {j = 1} ^ {1 0} q _ {5 0 + j - 1} v ^ {j}}{\bar {a} _ {\overline {1 0}}}
$$

## Constant mortality

You can easily evaluate equation (38.4) if mortality is constant, so that $q$ factors out. Then you get

$$
{ } _ { k } V = ( \pi - b v q ) \bar { s } _ { \overline { { \Pi } } }
$$

which means that the excess of the premium over the one-year mortality cost accumulates at interest only.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 773 -->

38.3. GROSS PREMIUM POLICY VALUE

EXAMPLE 38H A special fully discrete 10-year endowment insurance contract on $(x)$ pays a benefit of 1000 plus the net premium policy value at the end of the year of death. The contract pays 1000 if the insured survives 10 years. You are given:

i) $i = 0.2$
ii) $q_{x + k} = 0.03$ for $k = 0,1,\ldots 9$
iii) Premiums are determined from the equivalence principle.

Calculate the net premium policy value at the end of the third year.

SOLUTION: Let's calculate $\pi$ by setting $k = 10$ in equation (38.4), at which point the net premium policy value is 1000.

$$
1000 = (\pi - 1000 \pi q) \bar{s}_{\overline{101}}
$$

$$
\bar{s}_{\overline{101}} = \frac{1.2^{10} - 1}{0.2 / 1.2} = 31.1504
$$

$$
\pi - \frac{1000(0.03)}{1.2} = \frac{1000}{31.1504} = 32.1023
$$

Then the net premium policy value at the end of three years, $_3V$, is $(\pi - 30/1.2)\bar{s}_{\overline{31}} = 32.1023(4.368)$, and

$$
\bar{s}_{\overline{31}} = \frac{1.2^3 - 1}{0.2 / 1.2} = 4.368
$$

$$
_3V = 32.1023(4.368) = \boxed{140.22}
$$

## Other possibilities

Here are some other possibilities for exam questions:

1. You can evaluate equation (38.4) if $k$ is small, so that there aren't a lot of terms in the sum. An exam question could use a 3-year endowment insurance, or an early policy value on a contract for which they give you $\pi$.
2. You can evaluate equation (38.3) if the benefit before the payment of policy value is cleverly arranged to cancel out the $q$'s. For example, the benefit could be $1 + 1/q_{x+j-1}$ plus payment of policy value in year $j$.
3. The question may tell you what $\sum_{j=1}^{k} q_{x+j-1}(1+i)^{k-j}$ is.

## 38.3 Gross premium policy value

Now let's discuss recursions for gross premium policy values. At the beginning of the year, premiums minus expenses are added. We'll use $G_{k-1}$ for premiums and $c_{k-1}$ for expenses (per policy or per premium), each paid at time $k-1$, the beginning of year $k$. At the time of death, the death benefit plus settlement expenses must be taken into account. We'll use $E_k$ for settlement expenses for death in year $k$. The recursion becomes

$$
\frac{(_{k-1}V + G_{k-1} - c_{k-1})(1 + i) - q_{x+k-1}(b_k + E_k)}{1 - q_{x+k-1}} = {}_kV \tag{38.6}
$$

If the equivalence principle is used for calculating the gross premium and the reserve basis is the same as the premium basis, then $0V = 0$. Otherwise, if you want to develop a table of all policy values using recursion, the recursion has to start at the end (expiry or maturity) and work backwards.

EXAMPLE 38I For a fully discrete 20-year term insurance of 100,000 on (35), you are given:

i) Annual gross premiums are 200.
ii) $q_{53} = 0.006$ and $q_{54} = 0.007$.
iii) $i = 0.05$
iv) Annual expenses are $5\%$ of premium plus 25, paid at the beginning of the year.
v) Settlement expenses are 100.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 774 -->

38. POLICY VALUES: RECURSIVE FORMULAS

Calculate the gross premium policy value at the end of year 18.

SOLUTION: It wouldn't be hard to do this prospectively, but we'll use two recursions.

Annual expenses are $0.05(200) + 25 = 35$, so $G - e = 200 - 35 = 165$. The total payment on death including settlement expenses is $100,000 + 100 = 100,100$.

$$
\begin{array}{l}
\frac{(_{19}V + G - e)(1 + i) - 100,100q_{54}}{1 - q_{54}} = _{20}V = 0 \\
(_{19}V + 165)(1.05) - 700.7 = 0 \\
_{19}V = \frac{700.7}{1.05} - 165 = 502.3333 \\
\frac{(_{18}V + G - e)(1 + i) - 100,100q_{53}}{1 - q_{53}} = _{19}V \\
(_{18}V + 165)(1.05) - 600.6 = 502.3333(0.994) = 499.3193 \\
_{18}V = \frac{499.3193 + 600.6}{1.05} - 165 = \boxed{882.5422}
\end{array}
$$

EXAMPLE 38J For a fully discrete 10-pay whole life insurance of 10,000 on (45), you are given:

i) $A_{45} = 0.25$
ii) $A_{50} = 0.28$
iii) $\tilde{a}_{45:\overline{101}} = 7$
iv) $\tilde{a}_{50:51} = 4$
v) $d = 0.05$
vi) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 50% | 200  |
|  2+ | 10% | 20  |

vii) Expenses are paid at the beginning of the year.
viii) The gross premium is calculated using the equivalence principle.
ix) The reserve basis is the same as the premium basis.

Calculate the gross premium policy value at the end of year 5.

SOLUTION: The data are the same as in Example 29C, page 592, where we calculated $G = 505.08$. At the fifth duration, the EPV of future expenses is $0.1G\tilde{a}_{50:51} + 20\tilde{a}_{50}$, and $\tilde{a}_{50} = (1 - 0.28) / 0.05 = 14.4$, so the EPV of future expenses is $0.1(505.08)(4) + 20(14.4) = 490.032$. The gross premium policy value is therefore

$$
10,000A_{50} + 490.032 - 505.08\tilde{a}_{50:51} = 2800 + 490.032 - 505.08(4) = \boxed{1269.712}
$$

EXAMPLE 38K For a fully discrete 10-pay whole life insurance of 10,000 on (45), you are given:

i) $A_{55} = 0.32$
ii) $q_{54} = 0.01$
iii) The gross premium is 505.08.
iv) $d = 0.05$
v) Expenses on the policy are as follows:

|  Year | Percent of Premium | Per Policy  |
| --- | --- | --- |
|  1 | 50% | 200  |
|  2+ | 10% | 20  |

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 775 -->

EXERCISES FOR LESSON 38
753

vi) Expenses are paid at the beginning of the year.

Calculate the gross premium policy value at the end of the ninth year.

SOLUTION: We'll use recursion from the tenth year. There are no future premiums at the end of year 10, so the gross premium reserve at time 10 is the expected present value of benefits $(10,000A_{55})$ and expenses $(20\tilde{a}_{55})$, and

$$
\tilde{a}_{55} = \frac{1 - A_{55}}{d} = \frac{1 - 0.32}{0.05} = 13.6
$$

so $10V^g = 3200 + 20(13.6) = 3472$. The gross premium policy value at time 9 is

$$
\begin{array}{l}
(9V^g + 0.9G - 20)(1 + i) - 10,000q_{54} = (1 - q_{54})_{10}V^g \\
\frac{9V^g + 0.9(505.08) - 20}{0.95} - 100 = 0.99(3472) = 3437.28 \\
9V^g = 0.95(3437.28 + 100) + 20 - 0.9(505.08) = \boxed{2925.844} \\
\end{array}
$$

![img-1.jpeg](_assets/Lesson 38 - Policy Values - Recursive Formulas/p775-i0-img-1.jpeg)

Quiz 38-2 * For a fully discrete 20-year term insurance of 100,000 on $(x)$, you are given:

i) The annual gross premium is 1138.71.
ii) The gross premium is calculated using the equivalence principle.
iii) $A_{x:\mathfrak{M}} = 0.2$
iv) $A_{1:\mathfrak{M}}^1 = 0.07$
v) $i = 0.1$
vi) Expenses per 1000 face amount are 5.00 in the first year, 1.50 in other years, and are paid at the beginning of the year.
vii) Commissions and taxes are $40\%$ of the gross premium in the first year, $10\%$ in other years, and are paid at the beginning of the year.
viii) Settlement expenses are $0.1\%$ of the face amount and are paid at the time the benefit is paid.
ix) $q_{x} = 0.02$

Calculate the gross premium policy value at the end of year 1.

# Exercises

## Net premium policy value

38.1. [150-81-94:3] A fully discrete 3-year endowment insurance with face amount 1000 is issued on $(x)$.

You are given:

i) $i = 0.06$
ii) The following extract from the mortality table:

|  y | l_{y}  |
| --- | --- |
|  x | 1000  |
|  x + 1 | 900  |
|  x + 2 | 810  |

iii) $1000P_{x:\mathfrak{M}} = 332.51$

Calculate the increase in the net premium policy value in the second year, $2V - 1V$.

(A) 330.38
(B) 332.86
(C) 334.51
(D) 337.22
(E) 340.74

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 776 -->

38. POLICY VALUES: RECURSIVE FORMULAS

Table 38.1: Summary of policy value recursion formulas

|  General recursion formulas:  |   |
| --- | --- |
|  kV = (k-1V + πk-1)(1 + i) - bk qx+k-1 | (38.1)  |
|  pk+k-1 |   |
|  (k-1V + πk-1)(1 + i) = qx+k-1(bk - kV) + 1V | (38.2)  |
|  If a specified amount FA plus the net premium policy value is paid at the end of the year of death:  |   |
|  jV = (j-1V + πj-1)(1 + i) - qx+j-1FA | (38.3)  |
|  kV = πs̅k̅l - FA ∑j=1k qx+j-1(1 + i)k-j | (38.4)  |
|  Recursion for gross premium policy value:  |   |
|  (k-1V + Gk-1 - ek-1)(1 + i) - qx+k-1(bk + Ek)/1 - qx+k-1 = kV | (38.6)  |

38.2. [3-S00:26] For a fully discrete 3-year endowment insurance of 1000 on  $(x)$ :

i)  $q_{x} = q_{x + 1} = 0.20$
ii)  $i = 0.06$
iii)  $1000P_{x:\overline{3l}} = 373.63$

Calculate the increase in the net premium policy value in the second year,  $2V - 1V$ .

(A) 320

(B) 325

(C) 330

(D) 335

(E) 340

38.3. For a fully discrete whole life insurance of 1000 on  $(x)$ :

i) The net premium policy value at time 18 is 482.
ii) The net premium is 18.
iii)  $i = 0.06$
iv) The net premium policy value at time 19 is 520.

Determine  $q_{x + 18}$

38.4. For a fully discrete 10-year deferred annual life annuity-due on (50), premiums are based on the equivalence principle.

You are given:

i)  $\ddot{a}_{50:\overline{10}l} = 6.9$
ii)  $\ddot{a}_{50} = 11.3$
iii)  $10E_{50} = 0.44$
iv)  $q_{59} = 0.012$
v)  $i = 0.06$

Calculate  $9V$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 777 -->

EXERCISES FOR LESSON 38
755

38.5. For a special fully discrete whole life insurance on (35), you are given:

i) The death benefit for death in year 11 is 1000.
ii) $_{10}V = 105$.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$
v) $_{11}V = 115$.

Determine the net premium payable at the beginning of the eleventh year.

38.6. For a fully discrete 10-pay whole life insurance of 1 on (40),

i) $A_{50} = 0.19$
ii) $A_{51} = 0.20$
iii) $q_{49} = q_{50}$.
iv) $i = 0.08$
v) The net premium is 0.02.

Calculate $_{9}V$.

38.7. For a fully discrete whole life insurance on (20) with death benefit 1000, you are given:

i) $\mu = 0.001x$ for all $x \geq 0$.
ii) $i = 0.05$

The death benefit is reduced to 500 for deaths occurring in year 2 and increased for deaths occurring year 20 in such a way that the net premium does not change.

Determine the resulting increase in the net premium policy value at time $15$, $_{15}V$.

38.8. For a fully discrete whole life insurance of 1000 on $(x)$:

i) $q_{x} = q_{x + 1} = q_{x + 2}$
ii) $_{1}V = 1.499$
iii) $_{2}V = 3.086$

Calculate $_{3}V$.

38.9. [150-F89:17] For a fully discrete whole life insurance with level annual premiums on the life of $(x)$, you are given:

i) $i = 0.05$
ii) $q_{x + h - 1} = 0.004$
iii) The net premium policy value at time $h - 1$ after the premium is paid is 200.
iv) The net amount at risk for policy year $h$ is 1,295.
v) $\tilde{a}_{x} = 16.2$

Calculate the net premium policy value at time $h - 1$ before the premium is paid.

(A) 179
(B) 188
(C) 192
(D) 200
(E) 205

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 778 -->

38. POLICY VALUES: RECURSIVE FORMULAS

Use the following information for questions 38.10 through 38.13:

For a special fully discrete 20-year endowment insurance on (68), you are given:

i) Mortality follows the Standard Ultimate Life Table.
ii) $i = 0.04$
iii) $\pi_{k}$ is the net premium payable at time $k$. For example, $\pi_0$ is the net premium for the first year.
iv) Net premiums, for $k \neq 5$, are given by $\pi_k = 1000P_{68}$, $k = 0,1,2,3,4,6,7,\ldots,19$.
v) $\pi_5 > 0$
vi) $b_{k+1}$ is the death benefit payable for death during year $k + 1$. For example, $b_1$ is the death benefit payable for death during the first year.
vii) Death benefits, for $k + 1 \neq 16$, are given by $b_{k+1} = 1000$, $k + 1 = 1,2,\ldots,14,15,17,18,19,20$
viii) $b_{16} > 0$
ix) The endowment benefit is 1000.
x) The following values, based on the Standard Ultimate Life Table at $4\%$ interest:

$$
1000P_{68} = 34.12
$$

$$
\bar{a}_{68:201} = 12.294465
$$

$$
1000A_{68:201} = 527.14
$$

$$
\bar{a}_{85:31} = 2.721092
$$

38.10. [150-83-96:30] Calculate $17V$.
38.11. [150-83-96:31] Calculate $2V$.
38.12. [150-83-96:32] For this question only, you are also given:

i) $5V = 140.53$
ii) $6V = 190.00$

Calculate $\pi_5$.

38.13. [150-83-96:33] For this question only, you are also given $\pi_5 = 270$.

Calculate $b_{16}$.

38.14. [150-81-94:15] Consider two fully discrete whole life insurances:

I. An insurance on (20) with level death benefit 1.
II. An insurance on (40) with varying death benefits.

Superscripts I and II will be used for these insurances.

You are given the following information about net premiums, net premium policy values, and mortality:

i) $P^{II} = P^I$
ii) $_kV^{II} = _kV^I, k = 0,1,\ldots,19$
iii) $11V^{II} = 11V^I = 0.08154$
iv) $q_{40+k} = q_{20+k} + 0.01, k = 0,1,\ldots,19$
v) $q_{30} = 0.008427$

Calculate $b_{11}$, the death benefit on the second insurance, in year 11.

(A) 0.457
(B) 0.468
(C) 0.480
(D) 0.491
(E) 0.502

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 779 -->

EXERCISES FOR LESSON 38
757

38.15. [3-S00:24] For a fully discrete whole life insurance with non-level benefits on (70):

i) The level net premium for this insurance is equal to $P_{50}$.
ii) $q_{70+k} = q_{50+k} + 0.01, k = 0, 1, \ldots, 19$
iii) $q_{60} = 0.01368$
iv) The net premium policy value at time $k$ equals the time-$k$ net premium policy value for a fully discrete whole life insurance of 1 on (50).
v) The net premium policy value at time 11 for a fully discrete whole life insurance of 1 on (50) is 0.16637.

Calculate $b_{11}$, the death benefit in year 11.

(A) 0.482
(B) 0.624
(C) 0.636
(D) 0.648
(E) 0.834

38.16. [150-S98:11] You are given:

i) $u(x) = vq_{64+x} + vp_{64+x}u(x+1) - P_{65}, x = 0, 1, 2, \ldots, 45$
ii) $u(46) = u(\omega - 64) = 1$
iii) Mortality follows the Standard Ultimate Life Table, except that $\omega = 110$.
iv) $i = 0.05$

Calculate $u(1)$.

(A) $-0.028$
(B) 0.000
(C) 0.027
(D) 0.044
(E) 0.047

38.17. [150-82-94:12] For a fully discrete, 10 payment whole life insurance of 1000 on $(x)$, you are given:

i) $i = 0.06$
ii) $q_{x+9} = 0.00824$
iii) The net level annual premium is 28.39.
iv) The net premium policy value at the end of year 9 is 264.88.

Calculate the net premium for a whole life insurance of 1000 on $(x + 10)$.

(A) 24.26
(B) 24.56
(C) 24.86
(D) 25.16
(E) 25.46

38.18. [150-F96:12] For a fully discrete 10-payment whole life insurance of 1000 on $(x)$, you are given:

i) $i = 0.06$
ii) $q_{x+9} = 0.01262$
iii) The annual net premium is 32.88.
iv) The net premium policy value at the end of year 9 is 322.87.

Calculate the net premium for a whole life insurance of 1000 on $(x + 10)$.

(A) 31.52
(B) 31.92
(C) 32.32
(D) 32.72
(E) 33.12

38.19. [3-S01:5] For a fully discrete 20-payment whole life insurance of 1000 on $(x)$, you are given:

i) $i = 0.06$
ii) $q_{x+19} = 0.01254$
iii) The level annual net premium is 13.72.
iv) The net premium policy value at the end of year 19 is 342.03.

Calculate $1000P_{x+20}$, the level annual net premium for a fully discrete whole life insurance of 1000 on $(x + 20)$.

(A) 27
(B) 29
(C) 31
(D) 33
(E) 35

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 780 -->

الخارجية. وقدْ كان من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من الممكن أن يكون من



<!-- page 781 -->

13



<!-- page 782 -->

760
38. POLICY VALUES: RECURSIVE FORMULAS

38.28. [M-S05:13] For a fully discrete whole life insurance of $b$ on $(x)$, you are given:

i) $q_{x + 9} = 0.02904$
ii) $i = 0.03$
iii) The net premium policy value at the start of year 10, after the premium is paid, is 343.
iv) The net amount at risk for year 10 is 872.
v) $\bar{a}_x = 14.65976$

Calculate the net premium policy value at the end of year 9.

(A) 280
(B) 288
(C) 296
(D) 304
(E) 312

38.29. [M-S05:22] For a fully discrete 5-payment 10-year decreasing term insurance on (60), you are given:

i) The death benefit during year $k + 1$ is $b_{k + 1} = 1000(10 - k), k = 0, 1, 2, \ldots, 9$
ii) Level net premiums are payable for five years and equal 218.15 each.
iii) $q_{60 + k} = 0.02 + 0.001k, k = 0, 1, 2, \ldots, 9$
iv) $i = 0.06$

Calculate $2V$, the net premium policy value at the end of year 2.

(A) 70
(B) 72
(C) 74
(D) 76
(E) 78

38.30. [M-F05:30] For a fully discrete whole life insurance of 1000 on (45), you are given:

i) $kV$ denotes the net premium policy value at the end of year $k, k = 1, 2, 3, \ldots$
ii)

|  t | $tV$ | $q_{45+t}$  |
| --- | --- | --- |
|  22 | 235 | 0.015  |
|  23 | 255 | 0.020  |
|  24 | 272 | 0.025  |

Calculate $25V$.

(A) 279
(B) 282
(C) 284
(D) 286
(E) 288

38.31. [CAS4-F82:23] A $100,000 annual whole life insurance policy with 10 annual payments is issued to an individual age 55.

The net amount at risk on this policy for the $11^{\text{th}}$ policy year is $30,000. The mortality rate times the net amount at risk is $1,000.

The effective annual rate of interest is $3\%$.

What is the net premium policy value at the end of the $10^{\text{th}}$ policy year?

(A) Less than $66,000
(B) At least $66,000, but less than $68,000
(C) At least $68,000, but less than $70,000
(D) At least $70,000, but less than $72,000
(E) At least $72,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 783 -->

EXERCISES FOR LESSON 38
761

38.32. [CAS4-S83:19] An annual premium 10 payment whole life insurance policy with $10,000 face amount is issued to a life age 65. The net premium policy value at time 10 is $7,200; the net premium policy value at time 11 is $7,500.

The effective annual rate of interest is 6%.

Calculate the probability that a life age 75 will die within one year.

(A) Less than 0.035
(B) At least 0.035, but less than 0.040
(C) At least 0.040, but less than 0.045
(D) At least 0.045, but less than 0.050
(E) At least 0.050

38.33. [CAS4-S83:27] For a fully discrete $100,000 whole life policy issued at age 30:

i) The annual net premium is $2,738.
ii) The net premium policy value at the end of 9 years is $8,931.
iii) The net premium policy value at the end of 10 years is $10,059.

iv) $l_{x} = \begin{cases} 112 - 1.4x &amp; \text{for } 20 < x < 80 \\ 0 &amp; \text{for } x \geq 80 \end{cases}$

Calculate $i$.

(A) 4.75%
(B) 5.00%
(C) 5.25%
(D) 5.50%
(E) 5.75%

38.34. For a fully discrete whole life insurance on (35), you are given:

i) $A_{40:11}^{1} = 0.01$
ii) The net premium policy value at time 5 is 80.
iii) The net premium policy value at time 6 times $A_{40:11}^{1}$ is 81.
iv) The death benefit is 500.

Calculate the net premium for the 6th year.

38.35. [150-S89:A3](6 points) $kL$ is the prospective-loss-at-time-$k$ random variable for a fully discrete 3-year endowment insurance of 15 issued to $(x)$. You are given:

i) $i = 0.20$
ii) The policy value at the end of the first year is 3.30.
iii) The policy value at the end of the second year is 7.80.

(a) Calculate the annual net premium.
(b) Calculate $q_{x+1}$.
(c) Write an expression for ${}_{1}L$ and calculate each possible outcome.
(d) Calculate $\operatorname{Var}({}_{1}L)$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 784 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.36. [CAS4-S84:26] A person is issued a fully discrete whole life insurance policy of 1 at age $x$. At age $x + t$, the probability of that person dying within one year equals $Q$.

You are given:

$$
\begin{array}{l}
t V = 0.210 \quad t+1 V = 0.229 \\
i = 0.05 \quad a_{x+t} = 11.0 \\
\end{array}
$$

Calculate $Q$.

(A) Less than 0.009
(B) At least 0.009, but less than 0.011
(C) At least 0.011, but less than 0.013
(D) At least 0.013, but less than 0.015
(E) At least 0.015

38.37. [CAS4A-F92:6] (2 points) An insurer issued a policy to a life age 0 which pays 1 at the end of the year of death. You are given the following:

i) The annual premium for this policy is 0.47 to be paid at the beginning of each year, provided the life survives.
ii) The curtate-future-lifetime, $K_0$, for (0) is governed by the probability function $k_1 q_0 = \frac{1}{3}, k = 0, 1, 2$.
iii) The annual effective interest rate is $i = 0.05$.

Determine the net premium policy value one year after policy issue, immediately before the second premium is paid.

(A) Less than 0.20
(B) At least 0.20, but less than 0.30
(C) At least 0.30, but less than 0.40
(D) At least 0.40, but less than 0.50
(E) At least 0.50

38.38. [CAS4A-S99:21] (2 points) A life insurance policy has been issued to (40). The benefit is $100,000, payable at the end of the year of death, and the annual net premium is $1,200, payable at the beginning of the year.

For this policy, you are given:

- The net premium policy value after 30 years, if the insured survives, will be $42,000.
- $p_{70} = 0.97$
- $i = 0.06$

Calculate the net premium policy value after 31 years, assuming the insured survives.

(A) Less than $43,000
(B) At least $43,000, but less than $44,000
(C) At least $44,000, but less than $45,000
(D) At least $45,000, but less than $46,000
(E) At least $46,000

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 785 -->

EXERCISES FOR LESSON 38
763

38.39. [CAS4A-S96:17] (2 points) A whole life insurance policy payable at the end of the year of death is issued to a select life, age 41. The death benefit is $100,000, and the annual net premium is $900. The table below is a section from the 2-year select-and-ultimate table used.

|  x | l_{[x]} | l_{[x]}+1 | l_{[x+2]}  |
| --- | --- | --- | --- |
|  40 | 93,738 | 93,477 | 93,193  |
|  41 | 93,383 | 93,100 | 92,794  |
|  42 | 93,007 | 92,701 | 92,371  |
|  43 | 92,608 | 92,279 | 91,923  |
|  44 | 92,186 | 91,831 | 91,448  |

The interest rate is $i = 0.08$.

Determine the net premium policy value 3 years after issue, just before payment of the annual premium.

(A) Less than $1,800
(B) At least $1,800, but less than $2,000
(C) At least $2,000, but less than $2,200
(D) At least $2,200, but less than $2,400
(E) At least $2,400

38.40. [CAS4A-S93:19] (2 points) John purchases a special 4-year term insurance policy from the Las Vegas Life Insurance Company. The benefit under this insurance, payable at the end of the year of death, varies with the year of death. You are given the following information on the net payment and the probability function for $T_{x}$, John's time until death random variable:

|  Year of Death | Benefit Payment | Probability of Death  |
| --- | --- | --- |
|  1 | 400 | 0.1  |
|  2 | 300 | 0.2  |
|  3 | 200 | 0.3  |
|  4 | 100 | 0.4  |

John makes 4 level premium payments of 61.68 at the beginning of each year he is alive. The first payment is at policy issue. The effective interest rate is $6\%$ per year.

Assuming John is alive at the end of year 2, calculate the net premium policy value on this policy at that time, just before John makes his third premium payment.

(A) Less than 36.3
(B) At least 36.3, but less than 36.5
(C) At least 36.5, but less than 36.7
(D) At least 36.7, but less than 36.9
(E) At least 36.9

38.41. [CAS3-F03:3] For a special fully discrete life insurance on (45), you are given:

i) $i = 5\%$
ii) Mortality follows the Standard Ultimate Life Table.
iii) The death benefit is 1,000 until age 65, and 500 thereafter.
iv) Net premiums of 6.78 are payable at the beginning of each year for 20 years.

Calculate the net premium policy value at time $t = 19$, the instant before the premium payment is made.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 786 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.42. [CAS3-S04:3] For a fully discrete 10-year deferred whole life insurance of 1,000 on (40), you are given:

$$
\begin{array}{l} v = 0.95 \\ p_{48} = 0.98077 \\ p_{49} = 0.98039 \\ A_{50} = 0.35076 \\ \end{array}
$$

The annual net premium of 23.40 is payable during the deferral period.

Calculate $_{8}V$, the net premium policy value of this insurance at time $t = 8$, immediately before the premium payment.

(A) Less than 250
(B) At least 250, but less than 260
(C) At least 260, but less than 270
(D) At least 270, but less than 280
(E) At least 280

38.43. For a special life insurance issued on January 1, 2009 to (40):

i) The insurance benefit of 1000 is paid at the end of the year of death only if death occurs in an even calendar year: 2010, 2012, 2014, ...
ii) The net premium is paid at the beginning of odd calendar years only: 2009, 2011, 2013, ...
iii) $i = 0.04$
iv) The net premium is 17.50.
v) The net premium policy value on December 31, 2021 is 245.00.
vi) $q_{51} = 0.01$
vii) $q_{51+k} = q_{50+k} + 0.001$ for $k = 1,2,\ldots,19$

Calculate the net premium policy value on December 31, 2023.

Use the following information for questions 38.44 through 38.46:

The random variable $kL$ is the prospective loss at time $k$ for a fully discrete 3-year endowment insurance of 3 on $(x)$.

You are given:

i) $i = 0.10$
ii) $q_{x} = 0.009$
iii) The premium is $3P_{x:\overline{3}} = 0.834$
iv) The net premium policy values are:

|  k | kV  |
| --- | --- |
|  1 | 0.898  |
|  2 | 1.893  |
|  3 | 3.000  |

38.44. [150-81-94:31] Calculate $q_{x+1}$.

(A) 0.007
(B) 0.011
(C) 0.015
(D) 0.019
(E) 0.023

38.45. [150-81-94:32] Calculate $_{0}L$ given that $(x)$ dies in the first year.

(A) 0.08
(B) 0.23
(C) 0.63
(D) 1.25
(E) 1.89

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page...



<!-- page 787 -->

EXERCISES FOR LESSON 38
765

38.44–46. (Repeated for convenience) Use the following information for questions 38.44 through 38.46:

The random variable $kL$ is the prospective loss at time $k$ for a fully discrete 3-year endowment insurance of 3 on $(x)$.

You are given:
i) $i = 0.10$
ii) $q_{x} = 0.009$
iii) The premium is $3P_{x:\overline{3}l} = 0.834$
iv) The net premium policy values are:

|  k | kV  |
| --- | --- |
|  1 | 0.898  |
|  2 | 1.893  |
|  3 | 3.000  |

38.46. [150-81-94:33] Calculate $\operatorname{Var}(1L)$.

(A) 0.011
(B) 0.016
(C) 0.021
(D) 0.026
(E) 0.031

38.47. [MLC-S07:13] For a fully discrete 3-year term insurance of 1000 on $(x)$, you are given:
i) $i = 0.10$
ii) The mortality rates and net premium policy values are given by:

|  h | qx+h | h+1V  |
| --- | --- | --- |
|  0 | 0.3 | 95.833  |
|  1 | 0.4 | 120.833  |
|  2 | 0.5 | 0  |

iii) ${}_{1}L$ is the net future loss random variable at time 1, based on the net premium.
iv) $K_{x}$ is the full number of years lived by $(x)$ prior to death; i.e. the curtate future lifetime random variable for $(x)$.

Calculate $\operatorname{Var}(1L \mid K_x \geq 1)$.

(A) 238,000
(B) 247,000
(C) 256,000
(D) 265,000
(E) 274,000

## Refund of reserve

38.48. [SOA3-F04:22] For a special fully discrete 3-year endowment insurance on (75), you are given:
i) The maturity value is 1000.
ii) The death benefit is 1000 plus the net premium reserve at the end of the year of death. For year 3, this net premium reserve is the net premium reserve just before the maturity benefit is paid.
iii) Mortality follows the Standard Ultimate Life Table.
iv) $i = 0.05$

Calculate the level net premium for this insurance.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 788 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.49. [SOA3-F04:30] For a deferred whole life annuity-due on (25) with annual payment of 1 commencing at age 60, you are given:

i) Level net premiums are payable at the beginning of each year during the deferral period.
ii) During the deferral period, a death benefit equal to the net premium reserve is payable at the end of the year of death.

Which of the following is a correct expression for the net premium reserve at the end of the 20th year?

(A) $\left(\bar{a}_{60} / \bar{s}_{\overline{55}}\right) \bar{s}_{\overline{55}}$
(B) $\left(\bar{a}_{60} / \bar{s}_{\overline{55}}\right)\bar{s}_{\overline{55}}$
(C) $\left(\bar{s}_{55} / \bar{a}_{60}\right)\bar{s}_{55}$
(D) $\left(\bar{s}_{55} / \bar{a}_{60}\right)\bar{s}_{55}$
(E) $\left(\bar{a}_{60} / \bar{s}_{\overline{55}}\right)$

38.50. [M-F05:10] For a special fully discrete 2-year endowment insurance on (x):

i) The pure endowment is 2000.
ii) The death benefit for year $k$ is $1000k$ plus the net premium reserve at the end of year $k$, $k = 1,2$. For $k = 2$, this net premium reserve is the net premium reserve just before the maturity benefit is paid.
iii) $P$ is the level annual net premium.
iv) $i = 0.08$
v) $p_{x + k - 1} = 0.9, k = 1,2.$

Calculate $P$.

(A) 1027
(B) 1047
(C) 1067
(D) 1087
(E) 1107

38.51. [150-S88:13] A deferred life annuity is issued to (40) for an annual income of 1 commencing at age 60. Annual net premiums are paid during the deferral period. During the deferral period, a death benefit equal to the net premium reserve is payable at the end of the year of death.

Determine an expression for the net premium reserve at the end of the tenth year.

(A) $v^{10}\bar{a}_{60}$
(B) $\bar{a}_{60} / \bar{s}_{\overline{10}}$
(C) $\bar{a}_{60} / \bar{s}_{\overline{50}}$
(D) $\bar{a}_{60}(1 + i)^{10} / \bar{s}_{\overline{50}}$
(E) $\bar{a}_{60}\bar{s}_{\overline{10}} / \bar{s}_{\overline{50}}$

38.52. [150-S90:25] A 10-year deferred, life annuity-due on $(x)$ includes a refund feature during the deferral period providing for return of the net single premium with interest at the end of the year of death. Interest is credited at rate $i$.

You are given:

i) $i = 0.05$
ii) The net premium reserve at the end of 9 years equals 15.238.

Calculate the net single premium for this annuity.

(A) 9.355
(B) 9.823
(C) 14.512
(D) 15.238
(E) 16.000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 789 -->

EXERCISES FOR LESSON 38
767

38.53. [150-S98:21] For a special fully discrete 10-year endowment insurance on (30), you are given:

i) Level net premiums are payable for ten years.
ii) The death benefit is 1 plus the net premium reserve.
iii) The maturity value is 1.
iv)  $k p_{30} = 0.98^{k}, k = 1,2,\ldots,10$
v)  $i = 0.06$

Calculate the net premium reserve at the end of year 3.

(A) 0.20
(B) 0.24
(C) 0.28
(D) 0.32
(E) 0.36

38.54. [3-F00:12] For a special single premium 20-year term insurance on (70):

i) The death benefit, payable at the end of the year of death, is equal to 1000 plus the net premium reserve.
ii)  $q_{70 + t} = 0.03, t \geq 0$
iii)  $i = 0.07$

Calculate the net single premium for this insurance.

(A) 216
(B) 267
(C) 318
(D) 369
(E) 420

38.55. For a special fully discrete whole life contract of 1000 on (40):

i) The death benefit, payable at the end of the year of death, is equal to 1000 plus the net premium reserve.
ii) Mortality follows  $l_{x} = 120 - x, 0 \leq x \leq 120$ .
iii) If death occurs in the  $80^{\text{th}}$  year of the contract, 2000 is paid.
iv)  $i = 0.03$
v)  $\sum_{j=1}^{80} 1.03^j / j = 10.01346$

Calculate the annual net premium.

38.56. A special fully discrete 5-year endowment insurance on (35) has a death benefit of 1 plus the net premium reserve. You are given

i) Mortality follows the Standard Ultimate Life Table.
ii)  $i = 0$

Calculate  ${}_{2}V$  for this endowment.

38.57. [150-S89:5] A special fully discrete 2-year endowment insurance with a maturity value of 1000 is issued to  $(x)$ . The death benefit each year is 1000 plus the net premium reserve at the end of that year. For the purpose of calculating the benefit, the net premium reserve at the end of the second year is 1000.

You are given:

i)  $i = 0.10$
ii)  $q_{x + k} = (0.1)(1.1)^k, k = 0,1$

Calculate the annual net premium.

(A) 508
(B) 528
(C) 548
(D) 568
(E) 588

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 790 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.58. [4-S86:29] An insurance issued to $(x)$ provides a death benefit at the end of the year of death. During the first $n$ years the death benefit is the net premium reserve for the policy plus $K_{t}$, where $K_{t} = 1 / q_{x + t - 1}$ for $t = 1,2,\ldots ,n$. The net level premium is $\pi$.

Determine the $n^{\text{th}}$ year net level terminal reserve.

(A) $\pi \bar{a}_{\mathfrak{m}} - \bar{a}_{\mathfrak{m}}$
(B) $\pi \bar{a}_{\mathfrak{m}} - a_{\mathfrak{m}}$
(C) $\pi \bar{a}_{\mathfrak{m}} - \bar{s}_{\mathfrak{m}}$
(D) $\pi \bar{s}_{\mathfrak{m}} - \bar{s}_{\mathfrak{m}}$
(E) $\pi \bar{s}_{\mathfrak{m}} - s_{\mathfrak{m}}$

38.59. For a special fully discrete 10-payment whole life insurance on (40), you are given:

i) The death benefit in the first 10 years is the refund of all net premiums paid with interest at $5\%$.
ii) The death benefit after 10 years is 1000.
iii) Level net premiums are payable for 10 years.
iv) Mortality follows the Standard Ultimate Life Table.
v) $i = 0.05$

Calculate the net premium.

38.60. [150-F87:A5] (5 points) For a special fully-discrete 20-payment whole life insurance issued to $(x)$, you are given:

i) The benefit in year $t$ is $b_{t} = 1 + {}_{t}V - {}_{t}V_{x}$, where ${}_{t}V$ is the net premium reserve for this policy and ${}_{t}V_{x}$ is the net premium reserve for a fully-discrete whole life insurance of 1,
ii) The maturity value is 1 at $t = \omega - x$, where $\omega - x > 20$.

(a) Using a recursive formula for ${}_{h}V_{x}$, write an expression for $v^{h} \cdot {}_{h}V_{x} - v^{h-1} \cdot {}_{h-1}V_{x}$ in terms of $v$, $q_{x + h - l}, {}_{h}V_{x}$, and $P_{x}$.
(b) Write a corresponding expression for $v^{h} \cdot {}_{h}V - v^{h-1} \cdot {}_{h-1}V$ in terms of $v$, $q_{x + h - 1}, {}_{h}V$, and $\pi_{h - 1}$, where $\pi_{h - 1}$ is the net level annual premium paid at the beginning of year $h$ for this policy.
(c) Demonstrate that

$$
\pi_{h - 1} = \left\{ \begin{array}{l l} P_{x} \frac{\bar{a}_{\omega - x}}{\bar{a}_{\overline{20}})} &amp; \text{for } h = 1, 2, \ldots, 20 \\ 0 &amp; \text{for } h = 21, 22, 23, \ldots, \omega - x \end{array} \right.
$$

Gross premium reserves

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 791 -->

EXERCISES FOR LESSON 38
769

Use the following information for questions 38.61 and 38.62:

You Bet Your Life Insurance Company is planning a fully discrete, level premium, 5-year term insurance on (40). You are given:

i) Mortality follows the Standard Ultimate Life Table. Death is the only decrement.
ii) $i = 0.05$
iii) The face amount is 100,000.
iv) Expenses, paid at the beginning of the policy year, are:

|   | Per Policy | Per 1000 Insurance | Fraction of Premium  |
| --- | --- | --- | --- |
|  First Year | 120 | 1.00 | 0.70  |
|  Renewal | 25 | 0.20 | 0.10  |

38.61. [150-S91:A6(a)] Calculate the gross level annual premium per 1000 for a 100,000 policy using the equivalence principle.

38.62. [150-S91:A6(b)] Calculate the gross premium reserve at time 1 per 1000 for a 100,000 policy.

38.63. For a fully discrete whole life insurance for 1000 on (35):

i) $\bar{a}_{35} = 15.3926$
ii) $q_{54} = 0.00824$
iii) $i = 0.06$
iv) The gross premium is calculated using the equivalence principle.
v) The expense loading is 14.
vi) The gross premium reserve at the end of the $19^{\text{th}}$ year is 175.
vii) The gross premium reserve at the end of the $20^{\text{th}}$ year is 195.
viii) Expenses are paid at the beginning of the year.

Calculate total expense in the $20^{\text{th}}$ year.

38.64. For a fully discrete 3-year term life insurance for 1000 on $(x)$:

i) Mortality rates are:

|  t | q_{x+t-1}  |
| --- | --- |
|  1 | 0.10  |
|  2 | 0.11  |
|  3 | 0.12  |

ii) Expense rates are:

|   | Per Policy | % of Premium  |
| --- | --- | --- |
|  First Year | 2 | 20%  |
|  Renewal | 1 | 6%  |

iii) $i = 0.05$
iv) The gross premium is calculated using the equivalence principle.

Calculate the gross premium reserve at the end of the first year.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 792 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.65. For a fully discrete whole life insurance of 1000:

i) The gross premium reserve at the end of the 10th year is 220.
ii) The gross premium reserve at the end of the 11th year is 230.
iii) Expenses in the 11th year are 10.
iv) The gross premium, calculated using the equivalence principle, is 35.
v) The net premium is 20.
vi) $i = 0.045$

Determine $q_{x+10}$.

Use the following information for questions 38.66 through 38.68:

For a fully discrete 2-payment, 3-year term insurance of 10,000 on $(x)$, you are given:

i) $i = 0.05$
ii) $q_{x} = 0.10$
$q_{x+1} = 0.15$
$q_{x+2} = 0.20$
iii) Death is the only decrement
iv) Expenses, paid at the beginning of the year, are:

|  Policy Year | Per policy | Per 1000 of insurance | Fraction of premium  |
| --- | --- | --- | --- |
|  1 | 25 | 4.50 | 0.20  |
|  2 | 10 | 1.50 | 0.10  |
|  3 | 10 | 1.50 | —  |

v) Settlement expenses, paid at the end of the year of death, are 20 per policy plus 1 per 1000 of insurance.
vi) $G$ is the gross annual premium for this insurance.
vii) The single net premium for this insurance is 3499.

38.66. [150-S98:41] Determine the expected present value at issue of all expenses in terms of $G$.

(A) $101.9 + 0.286G$
(B) $108.8 + 0.286G$
(C) $119.3 + 0.286G$
(D) $182.2 + 0.286G$
(E) $546.8 + 0.286G$

38.67. [150-S98:42] Calculate $G$, using the equivalence principle.

(A) 1597
(B) 2296
(C) 2303
(D) 2343
(E) 2575

38.68. [150-S98:43] Calculate the gross premium reserve for this insurance at the end of year 1.

(A) 670
(B) 710
(C) 860
(D) 920
(E) 950

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 793 -->

EXERCISES FOR LESSON 38
771

38.69. For a fully discrete 20-pay whole life insurance for 1000 on (45):

i) Expenses are
- 30% of premium plus 20 in year 1.
- 10% of premium plus 2 in renewal years.

ii) $i = 0.05$
iii) The gross premium calculated using the equivalence principle is 45.
iv) $\tilde{a}_{65} = 10$
v) $19V^{e} = 18$
vi) $q_{64} = 0.01$

Calculate the expense premium, $P^{e}$.

38.70. For a fully discrete 10-year endowment insurance of 1000 on (35), you are given:

i) Expenses are paid at the beginning of each year.
ii) Annual per policy renewal expenses are 5.
iii) Percent of premium renewal expenses are 10% of the gross premium.
iv) There are expenses during year 1.
v) $1000P_{35:10} = 76.87$
vi) Gross premiums were calculated using the equivalence principle.
vii) At the end of year 9, the excess of the net premium reserve over the gross premium reserve is 1.67.

Calculate the gross premium for this insurance.

(A) 80.20
(B) 83.54
(C) 86.27
(D) 89.11
(E) 92.82

Additional old SOA Exam LTAM questions: S20:3,14, S21-1:14, F21-A:14, F21-B:B2(b)

Multiple choice sample questions: 7.2, 7.8, 7.11, 7.12, 7.21, 7.26, 7.36, 7.39

# Solutions

38.1. We use the recursive formula to go forward from the initial policy value of 0 to the policy value at time 1, and to go backwards from the policy value 1000 at time $3^{-}$ to the policy value at time 2. This seems easiest, but is not the only way to do the exercise.

$$
\begin{array}{l}
1V = \frac{332.51(1.06) - 100}{0.9} = 280.51 \\
2V = \frac{1000}{1.06} - 332.51 = 610.89 \\
610.89 - 280.51 = \boxed{330.38} \tag{A}
\end{array}
$$

38.2. We calculate the policy value at time 1 recursively from issue.

$$
1V = \frac{373.63(1.06) - 0.20(1000)}{1 - 0.20} = 245.06
$$

We calculate the policy value at time 2 prospectively. Future benefits are 1 at time 3, and there is one future premium payable immediately at time 2.

$$
\begin{array}{l}
2V = \text{EPV(future benefits)} - \text{EPV(future premiums)} = v - P = \frac{1000}{1.06} - 373.63 = 569.77 \\
2V - 1V = 569.77 - 245.06 = \boxed{324.71} \tag{B}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 794 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.3. Use equation (38.2).

$$
\begin{array}{l}
(_{18}V + \pi)(1 + i) - _{19}V = q_{x+18}(1000 - _{19}V) \\
(482 + 18)(1.06) - 520 = 480q_{x+18} \\
q_{x+18} = \frac{530 - 520}{480} = \boxed{\frac{1}{48}}
\end{array}
$$

38.4. The plan is to calculate the policy value at time 10 and then to use recursion to derive the policy value at time 9.

The net premium policy value at the end of 10 years is the net single premium for an annuity-due on (60). Therefore, we will calculate $\bar{a}_{60}$.

$$
\bar{a}_{50} = \bar{a}_{50:\overline{10}|} + _{10}E_x \bar{a}_{60}
$$

$$
11.3 = 6.9 + 0.44\bar{a}_{60}
$$

$$
\bar{a}_{60} = \frac{11.3 - 6.9}{0.44} = 10
$$

We need the net premium.

$$
_{10|}\bar{a}_{50} = \bar{a}_{50} - \bar{a}_{50:\overline{10}|} = 11.3 - 6.9 = 4.4
$$

$$
P(_{10|}\bar{a}_{50}) = \frac{4.4}{6.9} = 0.63768
$$

Now we can develop the policy value at time 9. Keep in mind that there are no benefits in the tenth year, so the recursion formula omits $b_{10}q_{x+9}$.

$$
\begin{array}{l}
(qV + P(_{10|}\bar{a}_{50}))(1 + i) = p_{59\ 10}V \\
(qV + P(_{10|}\bar{a}_{50}))(1.06) = (1 - 0.012)(10) \\
_9V + P(_{10|}\bar{a}_{50}) = \frac{(0.988)(10)}{(1.06)} = 9.320755 \\
_9V = 9.320755 - 0.63768 = \boxed{8.683074}
\end{array}
$$

38.5. According to the Standard Ultimate Life Table, $1000q_{45} = 0.771$. Then

$$
\begin{array}{l}
(_{10}V + P)(1 + i) - 1000q_{45} = _{11}V(1 - q_{45}) \\
(105 + P)(1.05) - 0.771 = 115(1 - 0.000771) \\
105 + P = \frac{115(0.996) + 4.00}{1.05} = 110.17 \\
P = 110.17 - 105 = \boxed{5.17}
\end{array}
$$

38.6. For a 10-pay insurance past the premium payment period, the net premium policy value equals the net single premium. We back out $q_{50}$ using insurance recursion from $A_{50}$ to $A_{51}$. Then $q_{49} = q_{50}$.

$$
A_{50} = v(q_{50} + p_{50}A_{51}) = \frac{q_{50}(1 - A_{51}) + A_{51}}{1 + i}
$$

$$
0.19 = \frac{q_{50}(1 - 0.20) + 0.20}{1.08}
$$

$$
q_{50} = \frac{(0.19)(1.08) - 0.20}{1 - 0.20} = 0.0065
$$

$$
\begin{array}{l}
(qV + 0.02)(1.08) - 0.0065 = 0.19(1 - 0.0065) \\
_9V = \frac{0.19(1 - 0.0065) + 0.0065}{1.08} - 0.02 = \boxed{0.16080}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 795 -->

EXERCISE SOLUTIONS FOR LESSON 38
773

38.7. The expected present value at issue doesn't change, so the premium doesn't change. We don't have to calculate the change in death benefit at year 20, but instead we accumulate the change at year 2. If the death benefit were 1000, we would have

$$
\left(\frac {(1 V + P) (1.05) - 1000 q_{21}}{p_{21}}\right) = {}_2V
$$

but with a death benefit of 500, the new policy value, $2V'$, is

$$
{}_2V' = \left(\frac {(1 V + P) (1.05) - 500 q_{21}}{p_{21}}\right) = {}_2V + 500 \left(\frac {q_{21}}{p_{21}}\right)
$$

In going from each policy value to the next one, the starting policy value is multiplied by $1 + i$ and divided by $p_x$, so the change in the starting policy value at year 3 is multiplied by $(1 + i)^{13}$ and divided by $13p_{22}$ at the end of year 15. Therefore, the increase in the policy value at time 15 is

$$
\frac {500 q_{21}}{p_{21}} \frac {1.05^{13}}{13p_{22}} = \frac {500 q_{21} (1.05^{13})}{14p_{21}}
$$

We calculate the $p$'s that we need.

$$
\begin{array}{l}
{}_1p_x = \exp \left(- \int_{x}^{x+t} 0.001u \, du\right) \\
= \exp \left(-0.0005 \left((x + t)^2 - x^2\right)\right) \\
{}_{14}p_{21} = \exp \left(-0.0005 (35^2 - 21^2)\right) = 0.675704 \\
q_{21} = 1 - \exp \left(-0.0005 (22^2 - 21^2)\right) = 0.021271 \\
\frac {500 q_{21} (1.05^{13})}{14p_{21}} = \frac {500 (0.021271) (1.885649)}{0.675704} = \boxed{29.67988}
\end{array}
$$

38.8. For the net premium policy value at time 1, we have the recursion

$$
1.499 = {}_1V = \frac {P (1 + i) - 1000 q}{1 - q}
$$

For the second policy value, we have

$$
\begin{array}{l}
3.086 = \frac {{}_1V (1 + i)}{1 - q} + \frac {P (1 + i) - 1000 q}{1 - q} \\
= \frac {1.499 (1 + i)}{1 - q} + 1.499 \\
\frac {1 + i}{1 - q} = \frac {3.086 - 1.499}{1.499} = 1.058706
\end{array}
$$

Therefore

$$
{}_3V = 3.086 \left(\frac {1 + i}{1 - q}\right) + 1.499 = 3.086 (1.058706) + 1.499 = \boxed{4.76617}
$$

38.9. The net premium policy value at time $(h - 1)_+$ is $h - 1V + P$, and we want $h - 1V$, so we only need to calculate $P$. We know the premium per unit is

$$
P = \frac {1}{\bar{a}_x} - d = \frac {1}{16.2} - \frac {0.05}{1.05} = 0.014109
$$

To calculate $P$, we need the face amount. Using equation (38.2) for duration $h$,

$$
{}_hV = \left( {}_{h-1}V + P \right) (1 + i) - q_{x+h-1} \left( b_h - {}_hV \right)
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 796 -->

38. POLICY VALUES: RECURSIVE FORMULAS

$$
{ } _ { h } V = 200(1.05) - 0.004(1295) = 204.82
$$

from which we conclude that the face amount $b_{h}$, which is the sum of the policy value $_{h}V$ and the net amount at risk $b_{h} - _{h}V$, is $b_{h} = 1295 + 204.82 = 1499.82$. So the premium is $1499.82(0.014109) = 21.16$ and $_{h-1}V = 200 - 21.16 = 178.84$. (A)

38.10. Calculate this prospectively.

$$
\begin{array}{l}
{ } _ { 1 7 } V = 1000 \left( A _ { 8 5 : 5 } - P _ { 6 8 } \bar { u } _ { 8 5 : 5 } \right) \\
A _ {8 5: 5} = 1 - d \bar {u} _ {8 5: 5} = 1 - \left( \frac {0 . 0 4}{1 . 0 4} \right) (2. 7 2 1 0 9 2) = 0. 8 9 5 3 4 3 \\
{ } _ { 1 7 } V = 1000 ( 0 . 8 9 5 3 4 3 ) - 3 4 . 1 2 ( 2 . 7 2 1 0 9 2 ) ) = \boxed { 8 0 2 . 5 0 }
\end{array}
$$

38.11. Calculate this recursively. Even though we are using a $4\%$ interest rate, we still refer to the Standard Ultimate Life Table to obtain mortality rates. From the Standard Ultimate Life Table, we use $q_{68} = 0.008297$ for the first recursion and $q_{69} = 0.009294$ for the second recursion.

$$
\begin{array}{l}
{ } _ { 1 } V = \frac { ( 3 4 . 1 2 ) ( 1 . 0 4 ) - 8 . 2 9 7 } { 1 - 0 . 0 0 8 2 9 7 } = 2 7 . 4 1 5 3 \\
{ } _ { 2 } V = \frac { ( 2 7 . 4 1 5 3 + 3 4 . 1 2 ) ( 1 . 0 4 ) - 9 . 2 9 4 } { 1 - 0 . 0 0 9 2 9 4 } = \boxed { 5 5 . 2 2 }
\end{array}
$$

38.12. From the Standard Ultimate Life Table, we use $q_{73} = 0.014664$ to go from $5V$ to $6V$.

$$
\begin{array}{l}
\frac { (1 4 0 . 5 3 + \pi_ {5} ) (1 . 0 4 ) - 0 . 0 1 4 6 6 4 (1 0 0 0 ) } { 1 - 0 . 0 1 4 6 6 4 } = 1 9 0 \\
\pi_ {5} = \frac { 1 9 0 (1 - 0 . 0 1 4 6 6 4 ) + 1 4 . 6 6 4 } { 1 . 0 4 } - 1 4 0 . 5 3 = \boxed { 5 3 . 5 8 }
\end{array}
$$

38.13. The expected present value of the premiums is 34.12(12.294465) plus the expected present value of the extra $270 - 34.12$, or $5E_{68}(270 - 34.12)$, which we compute using the Standard Ultimate Life Table. We compute $5E_{68}$ by taking the value from our tables (0.74305) and multiplying it by $(1.05 / 1.04)^{5}$ to convert it from $5\%$ to $4\%$:

$$
\begin{array}{l}
{ } _ { 5 } E _ { 6 8 } = 0 . 7 4 3 0 5 \left( \frac { 1 . 0 5 } { 1 . 0 4 } \right) ^ { 5 } = 0 . 7 7 9 4 7 \\
\mathrm { P V P r e m s } = ( 3 4 . 1 2 ) ( 1 2 . 2 9 4 4 6 5 ) + 0 . 7 7 9 4 7 ( 2 7 0 - 3 4 . 1 2 ) = 6 0 3 . 3 4 7 5
\end{array}
$$

The EPV of the benefits must match this. The EPV of the standard benefits of 1000 is $1000A_{68:55} = 527.14$. The excess of the present value of premiums over this, $603.3475 - 527.14 = 76.2075$, must be the EPV of the extra death benefit, which is $(_{15} q_{68} / 1.04^{16})(b_{16} - 1000)$. From the Standard Ultimate Life Table,

$$
{ } _ { 1 5 } q _ { 6 8 } = \frac { l _ { 8 3 } - l _ { 8 4 } } { l _ { 6 8 } } = \frac { 6 7 , 6 1 4 . 6 - 6 4 , 5 0 6 . 5 } { 9 2 , 7 0 6 . 1 } = 0 . 0 3 3 5 2 6
$$

Then

$$
\begin{array}{l}
\frac {1 5 q _ {6 8}}{1 . 0 4 ^ {1 6}} (b _ {1 6} - 1 0 0 0) = 7 6. 2 0 7 5 \\
b _ {1 6} - 1 0 0 0 = \frac {7 6 . 2 0 7 5 (1 . 0 4 ^ {1 6})}{0 . 0 3 3 5 2 6} = 4 2 5 7. 4 2 \\
b _ {1 6} = \boxed {5 2 5 7. 4 2}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 797 -->

EXERCISE SOLUTIONS FOR LESSON 38
775

38.14. For insurance I we have (Superscripts are omitted for $P$ and $V$ since they are the same for both insurances.)

$$
\begin{array}{l}
(_{10}V + P)(1 + i) - 0.008427 = 0.08154(1 - 0.008427) \\
(_{10}V + P)(1 + i) = 0.089280
\end{array}
$$

So for insurance II we have

$$
\begin{array}{l}
(_{10}V + P)(1 + i) - 0.018427b_{11} = 0.08154(1 - 0.018427) \\
0.089280 - 0.018427b_{11} = 0.080037 \\
b_{11} = \boxed{0.5016} \quad \text{(E)}
\end{array}
$$

38.15. For the insurance on (50) we have

$$
\begin{array}{l}
(_{10}V + P)(1 + i) - 0.01368 = 0.16637(1 - 0.01368) \\
(_{10}V + P)(1 + i) = 0.177774
\end{array}
$$

So for the insurance on (70) we have

$$
\begin{array}{l}
(_{10}V + P)(1 + i) - 0.02368b_{11} = 0.16637(1 - 0.02368) \\
0.177774 - 0.02368b_{11} = 0.162430 \\
b_{11} = \boxed{0.6480} \quad \text{(D)}
\end{array}
$$

38.16. We try $x = 45$ and 44, and try to find a pattern.

At 45, $p_{64+45} = p_{\omega-1} = 0$, so $u(45) = vq_{109} - P$.

At 44, $u(44) = vq_{108} + vp_{108}u(45) - P$. Rearranging,

$$
(u(44) + P)(1 + i) - q_{108} = p_{108}u_{45}
$$

This looks like a recursion formula for net premium policy values. Indeed, if $u(x) = _{x-1}V_{65}$, the formula works. But then $u(1) = _{0}V_{65}$, and the net premium policy value at time 0 is $\boxed{0}$. (B)

38.17. The policy value at time 10 is $1000A_{x+10}$, from which we'll be able to calculate the requested premium. First we use the recursive formula for policy values.

$$
\begin{array}{l}
\frac{(264.88 + 28.39)(1.06) - 1000(0.00824)}{1 - 0.00824} = 1000_{10}^{10}V_x = 1000A_{x+10} \\
1000A_{x+10} = 305.14056
\end{array}
$$

Now we use the insurance formula for premiums.

$$
P = \frac{dA_{x+10}}{1 - A_{x+10}} = \left(\frac{0.06}{1.06}\right)\left(\frac{0.30514056}{1 - 0.30514056}\right) = 0.024857
$$

So $P = \boxed{24.857}$. (C)

38.18. We will use International Actuarial Notation for the policy value on 10-payment life, which uses a presuperscript of 10 for that concept.

By the recursive formula,

$$
1000_{10}^{10}V_x = \frac{(322.87 + 32.88)(1.06) - 12.62}{1 - 0.01262} = 369.1335
$$

But $\frac{10}{10}V_x = A_{x+10}$. We use the insurance formula for premiums to calculate the premium.

$$
P = \frac{dA_{x+10}}{1 - A_{x+10}} = \frac{0.06(369.1335)}{1.06(1 - 0.3691335)} = \boxed{33.12} \quad \text{(E)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 798 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.19. The twentieth policy value is

$$
1000A_{x+20} = \frac{20}{20}V_x = \frac{(342.03 + 13.72)(1.06) - 1000(0.01254)}{1 - 0.01254} = 369.1846
$$

By the insurance formula for premiums:

$$
P = 1000\left(\frac{dA_{x+20}}{1 - A_{x+20}}\right) = 1000\left(\frac{0.06}{1.06}\right)\left(\frac{0.3691846}{1 - 0.3691846}\right) = \boxed{33.1273} \quad \text{(D)}
$$

38.20. First we calculate $q_x$ and $q_{x+1}$ from the recursive formula for policy values.

$$
74.33(1.1) - (400 - 16.58)q_x = 16.58
$$

$$
q_x = 0.17
$$

$$
(74.33 + 16.58)(1.1) - 400q_{x+1} = 0
$$

$$
q_{x+1} = 0.25
$$

The variance of future loss at issue, since expected future loss is zero, is the second moment of future loss. We calculate the future loss if death occurs in year 1, year 2, or neither, and add up the squared losses times their probabilities. The probability of death in year 2 is $q1|_x = (1 - 0.17)(0.25) = 0.2075$. The future loss if death occurs in the first year is $400/1.1 - 74.33 = 289.30636$, and the loss if death occurs in the second year is $400/1.1^2 - 74.33(1 + 1/1.1) = 188.67597$. Otherwise the loss is $-74.33(1 + 1/1.1) = -141.90273$. Therefore:

|  k | Pr(K = k) | Loss if K = k | Pr(K = k) × Loss²  |
| --- | --- | --- | --- |
|  0 | 0.1700 | 289.30636 | 14,228.69  |
|  1 | 0.2075 | 188.67579 | 7,386.70  |
|  > 1 | 0.6225 | -141.90273 | 12,534.90  |
|  Total |  |  | 34,150.29  |

(E)

38.21. Calculate the premium using either net premium policy value, then calculate the three possible losses explicitly. Since expected future loss at issue is 0, the second moment of the loss is the variance.

We will use the net policy value at time 2 to back out the premium.

$$
(6539 + P)(1.03) = 10,000
$$

$$
P = 3169.7379
$$

$$
{}_0L \mid K_{50} = 0 = \frac{10,000}{1.03} - 3169.7379 = 6539.00
$$

$$
{}_0L \mid K_{50} = 1 = \frac{10,000}{1.03^2} - 3169.7379\left(1 + \frac{1}{1.03}\right) = 3178.81
$$

$$
{}_0L \mid K_{50} > 1 = \frac{10,000}{1.03^3} - 3169.7379\left(1 + \frac{1}{1.03} + \frac{1}{1.03^2}\right) = -83.52
$$

$$
\Pr(K_{50} = 0) = 0.00832
$$

$$
\Pr(K_{50} = 1) = 0.00911(1 - 0.00832) = 0.0090342
$$

$$
\Pr(K_{50} > 1) = 1 - 0.00832 - 0.0090342 = 0.9826458
$$

$$
\begin{array}{l}
\operatorname{Var}({}_0L) = 0.00832(6539.00)^2 + 0.0090342(3178.81)^2 + 0.9826458(-83.52)^2 \\
= \boxed{453,894} \quad \text{(E)}
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 799 -->

EXERCISE SOLUTIONS FOR LESSON 38
777

38.22. We back out the premium from $_{19}V$.

$$
(_{19}V + P)(1.08) = 1
$$

$$
P = \frac{1}{1.08} - 0.6 = 0.325926
$$

In year 11, the death benefit is 10, since the death benefit plus the year equals 21. So

$$
_{11}V = \frac{(5 + 0.325926)(1.08) - 10(0.1)}{1 - 0.1} = \boxed{5.28} \quad \text{(E)}
$$

38.23. Going from the net premium policy value at time 20 to the net premium policy value at time 21.

$$
(490 + 10)(1 + i) - 1000(0.022) = 0.978(545) = 533.01
$$

$$
1 + i = \frac{533.01 + 22}{500} = 1.11002
$$

Going from the net premium policy value at time 21 to the net premium policy value at time 22 with formula (38.2),

$$
(545 + 10)(1.11002) - 605 = (1000 - 605)q_{41}
$$

$$
q_{41} = \frac{(555)(1.11002) - 605}{1000 - 605} = \boxed{0.02800} \quad \text{(E)}
$$

38.24. We calculate the policy value at time 20, then use recursion to go to time 21. The policy value at time 20 is calculated using a concept not on the syllabus:

The net premium policy value at time 20 on this special policy is the same as for a level 1000 death benefit whole life insurance on (40), since retrospectively both the benefits and the premiums are identical. In other words, since the benefit is 1000 for the first 20 years and the net premium is the whole life insurance net premium for 1000 for the first 20 years, the policy values for the first 20 years are the same as the policy values for a whole life of 1000. (This principle works as long as the equivalence principle was used. It should not be used for gross premium policy values if the equivalence principle was not used.)

The easiest way to calculate the whole life policy value at time 20 is the annuity-ratio formula.

$$
_{20}V = 1000\left(1 - \frac{\bar{a}_{60}}{\bar{a}_{40}}\right) = 1000\left(1 - \frac{14.9041}{18.4578}\right) = 192.53
$$

We use the recursive formula to develop the policy value at time 21.

$$
\begin{array}{l}
1000P_{40} = \frac{1000A_{40}}{\bar{a}_{40}} = \frac{121.06}{18.4578} = 6.5587 \\
_{21}V = \frac{(192.53 + 5(6.5587))(1.05) - 5000q_{60}}{p_{60}} \\
= \frac{236.5897 - 5000(0.003398)}{1 - 0.003398} = \boxed{220.35}
\end{array}
$$

38.25. We will use primes for Michel's mortality. By the recursive formula, we have

$$
(_{19}V + P_{45})(1.03) - 0.427 = q_{64}(1 - 0.427)
$$

$$
(_{19}V_{45} + \pi_{19})(1.03) - 0.427 = q_{64}'(1 - 0.427)
$$

Taking the difference

$$
0.01(1.03) = (q_{64}' - q_{64})(0.573)
$$

$$
q_{64}' - q_{64} = \frac{0.0103}{0.573} = \boxed{0.01798} \quad \text{(D)}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 800 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.26. We use the recursive formula twice. Since there are no premiums after the $10^{\text{th}}$ duration, the net premium policy value after the $10^{\text{th}}$ duration is the net single premium $A_{x+11}$.

$$
A_{x+10} = \frac{(32,535 + 2078)(1.05) - 100,000(0.011)}{1 - 0.011} = 35,635.64
$$

$$
A_{x+11} = \frac{(35,635.64)(1.05) - 100,000(0.012)}{1 - 0.012} = \boxed{36,657.31} \quad \text{(E)}
$$

38.27. It's best to reason this out. Add the difference in premiums (0 for A minus 8.36 for B) and accumulate the total with interest and survivorship:

$$
_{11}V^A - _{11}V^B = \frac{(101.35 - 8.36)(1.06)}{0.996} = \boxed{98.9653} \quad \text{(E)}
$$

If you prefer a more mechanical approach, use the recursive formula for both policy values.

$$
_{11}V^A - _{11}V^B = \frac{_{10}V^A(1.06) - 4}{0.996} - \frac{({}_{10}V^B + 8.36)(1.06) - 4}{0.996}
$$

$$
= \frac{({}_{10}V^A - {}_{10}V^B - 8.36)(1.06)}{0.996} = \boxed{98.9653} \quad \text{(E)}
$$

38.28. The net premium policy value at the end of year 9 equals the net premium policy value at the start of year 10 minus the net premium. To calculate the net premium, we'll need to know the benefit amount. The best recursive formula for this question is the one with the net amount of risk, formula (38.2). From this formula

$$
\begin{array}{l}
(_{9}V + P)(1 + i) - q_{x+9}(b - {}_{10}V) = {}_{10}V \\
343(1.03) - 0.02904(872) = {}_{10}V \\
{}_{10}V = 328 \\
\end{array}
$$

Then the benefit amount is the sum of the net amount at risk and the net premium policy value, or $872 + 328 = 1200$. The premium factor $P$ can be calculated with formula (26.1).

$$
P = 1200 \left(\frac{1}{\bar{a}_x} - d\right) = 1200 \left(\frac{1}{14.65976} - \frac{0.03}{1.03}\right) = 46.9056
$$

The answer is $343 - 46.9056 = \boxed{296.0944}$. (C)

38.29. Do two recursions.

$$
\begin{array}{l}
{}_1V = \frac{218.15(1.06) - 0.02(10,000)}{0.98} = \frac{31.239}{0.98} = 31.877 \\
{}_2V = \frac{(31.877 + 218.15)(1.06) - 0.021(9,000)}{0.979} = \frac{76.028}{0.979} = \boxed{77.659} \quad \text{(E)} \\
\end{array}
$$

The calculation can also be done retrospectively.

38.30. Perform two recursions to back out $1 + i$ and $P(1 + i)$.

$$
(235 + P)(1 + i) - 15 = 0.985(255) \quad (235 + P)(1 + i) = 0.985(255) + 15 = 266.175
$$

$$
(255 + P)(1 + i) - 20 = 0.98(272) \quad (255 + P)(1 + i) = 0.98(272) + 20 = 286.56
$$

Subtracting the first equation from the second,

$$
20(1 + i) = 286.56 - 266.175 = 20.385
$$

$$
1 + i = \frac{20.385}{20} = 1.01925
$$

$$
P(1 + i) = 266.175 - 235(1.01925) = 26.65125
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 801 -->

EXERCISE SOLUTIONS FOR LESSON 38
779

Perform a recursion from the net premium policy value at time 24 to the net premium policy value at time 25.

$$
(272 + P)(1 + i) - 25 = 272(1.01925) + 26.65125 - 25 = 278.88725
$$

$$
25V = \frac{278.88725}{1 - 0.025} = \boxed{286.04} \quad \text{(D)}
$$

38.31. The mortality rate times the net amount of risk is $q_{65}(1 - _{11}V_{55})$, and there is no premium in year 11. The net premium policy value at time 11 is the face minus the net amount at risk, or $100,000 - $30,000 = $70,000. so we have

$$
\begin{array}{l}
10V(1.03) - 1000 = 70,000 \\
10V = \frac{71,000}{1.03} = \boxed{68,932.04} \quad \text{(C)}
\end{array}
$$

38.32. We have

$$
7200(1.06) - (10000 - 7500)q_{75} = 7500
$$

$$
q_{75} = \boxed{0.0528} \quad \text{(E)}
$$

38.33. We have $l_{39} = 57.4$, $l_{40} = 56$, so $q_{39} = 0.024390$. Then

$$
\begin{array}{l}
(8931 + 2738)(1 + i) - (100,000 - 10,059)(0.024390) = 10,059 \\
1 + i = \frac{10,059 + (100,000 - 10,059)(0.024390)}{8931 + 2738} = 1.0500 \\
i = \boxed{0.05} \quad \text{(B)}
\end{array}
$$

38.34. At the beginning of the $6^{\text{th}}$ year, the net premium policy value at time 5 plus the net premium equals the present value (discounted for mortality and interest) of

- the death benefit paid during the year; and
- the following year's net premium policy value

In other words:

$$
\begin{array}{l}
(5V + P) = b_6 A_{40: \overline{11}}^{1} + A_{40: \overline{11}}^{1} 6V \\
(80 + P) = 500(0.01) + 81 \\
P = \boxed{6}
\end{array}
$$

38.35.

(a) From policy value recursion from year 2 to year 3:

$$
(7.80 + P)(1 + i) = 15
$$

$$
7.80 + P = \frac{15}{1.2} = 12.5
$$

$$
P = \boxed{4.70}
$$

(b) From policy value recursion from year 1 to year 2:

$$
(3.30 + P)(1 + i) - bq_{x+1} = 7.80p_{x+1}
$$

$$
(3.30 + 4.70)(1.2) - 15q_{x+1} = 7.80 - 7.80q_{x+1}
$$

$$
9.6 - 7.80 = 7.2q_{x+1}
$$

$$
q_{x+1} = \boxed{0.25}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 802 -->

38. POLICY VALUES: RECURSIVE FORMULAS

$$
{ } _ { 1 } L = \left\{ \begin{array} { l l } 1 5 v - P \bar { a } _ { \overline { 1 } } = 1 5 / 1 . 2 - 4 . 7 = 7 . 8 &amp; T _ { x + 1 } \leq 1 \\ 1 5 v ^ { 2 } - P \bar { a } _ { \overline { 2 } } = 1 5 / 1 . 2 ^ { 2 } - 4 . 7 ( 1 + 1 / 1 . 2 ) = 1 . 8 &amp; T _ { x + 1 } > 1 \end{array} \right. \tag {c}
$$

(d) By Bernoulli shortcut,  $\mathrm{Var}(1L) = (0.25)(0.75)(7.8 - 1.8)^2 = \boxed{6.75}$ . You could also calculate second moment and subtract first moment squared; second moment is  $(0.25)(7.8^2) + (0.75)(1.8^2) = 17.64$ , first moment of  $1L$  is  $1V = 3.3$ ,  $17.64 - 3.3^2 = 6.75$ .

38.36. To calculate the premium  $P$ , we first calculate  $\bar{a}_x$ .

$$
0. 2 1 0 = _ {t} V = 1 - \frac {\bar {a} _ {x + t}}{\bar {a} _ {x}}
$$

$$
\bar {a} _ {x + t} = a _ {x + t} + 1 = 1 2. 0
$$

$$
\bar {a} _ {x} = \frac {1 2}{0 . 7 9 0}
$$

$$
P = \frac {1}{\bar {a} _ {x}} - d = \frac {0 . 7 9}{1 2} - \frac {0 . 0 5}{1 . 0 5} = 0. 0 1 8 2 1 4
$$

Now we use the recursive formula for policy values to back out  $Q$ .

$$
(0. 2 1 0 + 0. 0 1 8 2 1 4) (1. 0 5) - (1 - 0. 2 2 9) Q = 0. 2 2 9
$$

$$
Q = \frac {0 . 2 2 9 - 0 . 2 3 9 6 2 5}{- 0 . 7 7 1} = \boxed {0. 0 1 3 7 8 1} \quad (\mathbf {D})
$$

An alternative would be to back out  $\bar{a}_{x + t + 1}$ :

$$
1 - 0. 2 2 9 = 1 - _ {t + 1} V = \frac {\bar {a} _ {x + t + 1}}{\bar {a} _ {x}}
$$

$$
0. 7 7 1 = \frac {\bar {a} _ {x + t + 1}}{1 2 / 0 . 7 9 0}
$$

$$
\bar {a} _ {x + t + 1} = 1 1. 7 1 1 4
$$

and then to use annuity recursion, formula (23.1) on page 491:

$$
\bar {a} _ {x + t} = 1 + v p _ {x + t} \bar {a} _ {x + t + 1}
$$

$$
1 2 = 1 + \left(\frac {p _ {x + t}}{1 . 0 5}\right) (1 1. 7 1 1 4)
$$

$$
p _ {x + t} = 0. 9 8 6 2 1 9
$$

$$
q _ {x + t} = \boxed {0. 0 1 3 7 8 1}
$$

38.37. Using policy value recursion,

$$
\frac {(0 V + P) (1 + i) - b _ {1} q _ {0}}{1 - q _ {0}} = \frac {(0 . 4 7) (1 . 0 5) - \frac {1}{3}}{1 - \frac {1}{3}} = \boxed {0. 2 4 0 2 5} \quad (\mathbf {B})
$$

38.38.

$$
\frac {(4 2 , 0 0 0 + 1 2 0 0) (1 . 0 6) - 1 0 0 , 0 0 0 (0 . 0 3)}{0 . 9 7} = \boxed {4 4, 1 1 5. 4 6} \quad (\mathbf {C})
$$

38.39. This question can be worked using policy value recursion or with the retrospective formula. We will do the latter. The accumulated premiums are

$$
\frac {9 0 0}{9 2 , 3 7 1} \left((1. 0 8 ^ {3}) (9 3, 3 8 3) + (1. 0 8 ^ {2}) (9 3, 1 0 0) + 1. 0 8 (9 2, 7 9 4)\right) = 3 1 8 0. 6 6
$$

The accumulated cost of insurance is

$$
\frac {1 0 0 , 0 0 0}{9 2 , 3 7 1} \left(1. 0 8 ^ {2} (9 3, 3 8 3 - 9 3, 1 0 0) + 1. 0 8 (9 3, 1 0 0 - 9 2, 7 9 4) + (9 2, 7 9 4 - 9 2, 3 7 1)\right) = 1 1 7 3. 0 6
$$

The net premium policy value is  $3180.66 - 1173.06 = \boxed{2007.60}$ . (C)

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 803 -->

EXERCISE SOLUTIONS FOR LESSON 38
781

38.40. It's not clear from the question whether 61.68 is the net premium, but let's assume it is, since otherwise the information is useless. (For extra credit, verify that it is the net premium.) Then we do two recursions. We have to be careful since unconditional probabilities of death $(k|q_x)$ are provided, as we can deduce from the fact that they add up to 1. (Although the question is vague about this, that's what it meant. Remember, this is a CAS question! Don't expect precise wording.) But we need $q_{x+k}$. Thus, $q_{x+1} = 0.2 / 0.9$, not 0.2.

$$
\begin{array}{l}
{}_{1}V = \frac{61.68(1.06) - 400(0.1)}{1 - 0.1} = 28.2009 \\
{}_{2}V = \frac{(61.68 + 28.2009)(1.06) - 300(2/9)}{1 - 2/9} = \boxed{36.7805} \quad \text{(D)}
\end{array}
$$

There are many other ways to work out this question. One alternative is the prospective formula. Let $A$ be the prospective value of the insurance at time 2.

$$
\begin{array}{l}
A = \frac{\binom{2}{2}(200)}{1.06} + \frac{\binom{4}{2}(100)}{1.06^2} = 131.72 \\
\tilde{a}_{x+2:21} = 1 + \frac{\frac{4}{2}}{1.06} = 1.5391 \\
{}_{2}V = 131.72 - 1.5392(61.68) = \boxed{36.7888}
\end{array}
$$

38.41. At age 65, the net premium policy value is $500A_{65} = (0.5)(354.77) = 177.385$, since the policy is paid up insurance for 500. To go back a year, note that $q_{45+19} = q_{64} = 0.005288$ in the Standard Ultimate Life Table.

$$
\begin{array}{l}
(_{19}V + P)(1 + i) - 1000q_{64} = p_{64} \cdot 20V \\
(_{19}V + 6.78)(1.05) - 5.288 = (1 - 0.005288)(177.385) = 176.4470 \\
{}_{19}V = \frac{176.4470 + 5.288}{1.05} - 6.78 = \boxed{166.30}
\end{array}
$$

38.42. The annual net premium is payable only during the deferral period, so the insurance is paid up at the end of 10 years. We work backwards from $_{10}V = A_{50}$. Since the insurance is deferred, there are no benefits, and no subtraction of $q$, in years 9 and 10.

$$
\begin{array}{l}
\left(\frac{9V + 23.40}{0.95}\right) = 0.98039(350.76) = 343.8816 \quad \quad 9V = 343.8816(0.95) - 23.40 = 303.2875 \\
\left(\frac{8V + 23.40}{0.95}\right) = 0.98077(303.2875) = 297.4553 \quad \quad 8V = 297.4553(0.95) - 23.40 = \boxed{259.18} \quad \text{(B)}
\end{array}
$$

38.43. We'll perform two recursions.

On January 1, 2022, the insured is age 53, and $q_{53} = 0.012$. No premium is paid that year. Then

$$
\begin{array}{l}
{}_{14}V = \frac{(\binom{1}{3}V)(1 + i) - 1000q_{53}}{1 - q_{53}} \\
= \frac{245(1.04) - 12}{0.988} = 245.749
\end{array}
$$

On January 1, 2023, the insured is age 54, and $q_{54} = 0.013$. No death benefit is paid that year.

$$
\begin{array}{l}
{}_{15}V = \frac{(\binom{1}{4}V + \pi)(1 + i)}{1 - q_{53}} \\
= \frac{(245.749 + 17.50)(1.04)}{0.987} = \boxed{277.385}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 804 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.44. We back out $q_{x+1}$ using policy value recursion from duration 1 to duration 2.

$$
\begin{array}{l}
(k - 1 V + P) (1 + i) - b_k q_{x + k} = (1 - q_{x + k})_k V \\
(0.898 + 0.834)(1.1) - 3q_{x + 1} = (1 - q_{x + 1})(1.893) \\
0.0122 = (3 - 1.893)q_{x + 1} \\
q_{x + 1} = \boxed{0.011021} \quad \text{(B)}
\end{array}
$$

38.45. The company paid 3 at the end of one year and collect 0.834 in premium at issue, so the loss is $3v - 0.834 = 3/1.1 - 0.834 = \boxed{1.89327}$. (E)

38.46. There are two possibilities: dying in year 2 or surviving one year. If death occurs in year 2, the prospective loss at time 1 is $3/1.1 - 0.834 = 1.89327$. If the insured survives one year, the prospective loss is $3/1.1^2 - 0.834(1 + 1/1.1) = 0.88716$. By the Bernoulli shortcut (see Section 3.3), the variance is the product of the probabilities of the two possibilities times the difference between the losses squared. We calculated $q_{x+1}$ in question 38.44; it is 0.011021. So the variance of the loss is

$$
\operatorname{Var}(1 L) = (0.011021)(1 - 0.011021)(1.89327 - 0.88716)^2 = \boxed{0.011033}
$$

38.47. We can either calculate the premium $P$ directly or back out the premium $P$ using policy value recursion. Then we can calculate the variance of the three possible results. Using policy value recursion on the policy value at time 1,

$$
\begin{array}{l}
P(1 + i) - 1000q_x = 0.7_1 V \\
1.1P - 300 = 0.7(95.833) \\
P = \frac{(0.7)(95.833) + 300}{1.1} = 333.71
\end{array}
$$

The three possibilities for $_{1}L$ are:

- Death in year 2: $_{1}L = 1000/1.1 - 333.71 = 575.38$
- Death in year 3: $_{1}L = 1000/1.1^2 - 333.71(1 + 1/1.1) = 189.36$
- No death: $_{1}L = -333.71(1 + 1/1.1) = -637.09$

and these have probabilities of $q_{x+1} = 0.4$, $p_{x+1}q_{x+2} = 0.3$, and $_{2}p_{x+1} = 0.3$ respectively. By definition, $_{1}V$ is the expected value of $_{1}L$, and the second moment is $0.4(575.38)^2 + 0.3(189.36)^2 + 0.3(-637.09)^2 = 264,945$, so the variance is $264,945 - 95.833^2 = \boxed{255,761}$. (C)

38.48. Let $\pi$ be the premium. Do three recursions.

$$
\begin{array}{l}
_{1}V(1 - q_{75}) = 1.05\pi - q_{75}(1000 + _{1}V) \\
_{1}V = 1.05\pi - 1000q_{75}
\end{array}
$$

Similarly

$$
_{2}V = 1.05(_{1}V + \pi) - 1000q_{76}
$$

or

$$
_{2}V - 1.05_1 V = 1.05\pi - 1000q_{76}
$$

and

$$
_{3}V - 1.05_2 V = 1.05\pi - 1000q_{77}
$$

However, $_{3}V = 1000$. Multiply the equation for $_{1}V$ by $1.05^2$ and the equation for $_{2}V$ by 1.05. Then add up the three equations for $_{1}V, _{2}V$, and $_{3}V = 1000$.

$$
1000 = \pi(1.05 + 1.05^2 + 1.05^3) - 1000(1.05^2q_{75} + 1.05q_{76} + q_{77})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 805 -->

EXERCISE SOLUTIONS FOR LESSON 38
783

and

$$
\begin{array}{l}
1000(q_{75}(1.05^2) + q_{76}(1.05) + q_{77}) = 18.433(1.05^2) + 20.668(1.05) + 23.175 = 65.20 \\
1.05^3 + 1.05^2 + 1.05 = 3.310125
\end{array}
$$

so the premium is

$$
\pi = \frac{1000 + 65.20}{3.310125} = \boxed{321.800}
$$

38.49. As discussed after Example 38F, the net premium reserve is $\tilde{a}_{60}\tilde{s}_{\overline{30}} / \tilde{s}_{\overline{30}}$. (A)

38.50. Do two reserve recursions; the final reserve before payment of the endowment benefit to survivors is 2000. The first recursion is

$$
\begin{array}{l}
1.08P - 0.1(1000 + {}_1V) = 0.9{}_1V \\
1.08P - 100 = {}_1V
\end{array}
$$

The second recursion is

$$
\begin{array}{l}
\left((1.08P - 100) + P\right)(1.08) - 0.1(4000) = 0.9(2000) \\
2.08(1.08)P - 108 - 400 = 1800 \\
P = \frac{2308}{(2.08)(1.08)} = \boxed{1027.42} \tag{A}
\end{array}
$$

38.51. As discussed after Example 38F, the $10^{\text{th}}$ reserve is $\tilde{a}_{60}\tilde{s}_{\overline{10}} / \tilde{s}_{\overline{30}}$. (E).

38.52. When there is a death benefit on a refund of reserve, the reserve accumulates at interest only. Since there is only a single premium, the reserve is the net single premium accumulated at interest. So the net single premium must be $15.238(1.05^{-9}) = \boxed{9.82255}$. (B)

38.53. $q_{30+k} = 0.02$ for $k = 0,1,\ldots,9$. If $\pi$ is the premium, then

$$
\begin{array}{l}
{}_10V = (\pi - vq)\tilde{s}_{\overline{10}} \\
1 = \left(\pi - \frac{0.02}{1.06}\right) \left(\frac{1.06^{10} - 1}{0.06/1.06}\right) = 13.97164 \left(\pi - \frac{0.02}{1.06}\right) \\
\pi = \frac{1}{13.97164} + \frac{0.02}{1.06} = 0.090441
\end{array}
$$

The net premium reserve at the end of year 3 is

$$
{}_3V = \left(0.090441 - \frac{0.02}{1.06}\right) \tilde{s}_{\overline{3}} = (0.071574)(3.374616) = \boxed{0.24153} \tag{B}
$$

38.54. Let $\pi$ be the net single premium. At the end of 20 years, the reserve is 0. Therefore by equation (38.4) for constant $q$ and adapted for a single premium,

$$
\begin{array}{l}
0 = {}_20V = \pi(1 + i)^{20} - 1000vq\tilde{s}_{\overline{20}} \\
\pi = \frac{30v\tilde{s}_{\overline{20}}}{(1 + i)^{20}} \\
= 0.03a_{\overline{20}} = \frac{30(1 - (1/1.07^{20}))}{0.07} = \boxed{317.82} \tag{C}
\end{array}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 806 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.55. Let the premium be $\pi$. At $\omega$ the reserve is 1000, since 2000 is paid. See formula (38.4). In our case, $q_{40+j-1} = 1/(81-j)$, and the sum in that equation is

$$
\sum_{j=1}^{80} q_{40+j-1}(1+i)^{81-j} = \sum_{j=1}^{80} \frac{1.03^{81-j}}{81-j}
$$

and by changing the variable $j' = 81 - j$, this is the same as the sum in (v). So

$$
1000 = \pi \bar{s}_{801} - 1000v(10.01346)
$$

$$
\bar{s}_{801} = \frac{1.03^{80} - 1}{0.03/1.03} = 331.0039
$$

$$
\pi = \frac{1000 + 10,013.46/1.03}{331.0039} = \boxed{32.392}
$$

38.56. First let's calculate the net premium $\pi$. By equation (38.4).

$$
\begin{aligned}
sV &amp;= \pi \bar{s}_{51} - v \sum_{j=1}^{5} q_{35+j-1}(1+i)^{5-j+1} \\
1 &amp;= 5\pi - \sum_{j=1}^{5} q_{35+j-1} \\
\pi &amp;= \frac{1 + \sum_{j=1}^{5} q_{35+j-1}}{5} \\
&amp;= \frac{1 + 0.000391 + 0.000412 + 0.000436 + 0.000463 + 0.000493}{5} = 0.200439
\end{aligned}
$$

For the reserve at time 2, use $n = 2$ in formula (38.4).

$$
{}_{2}V = 0.200439(2) - 0.000391 - 0.000412 = \boxed{0.400075}
$$

38.57. Let $\pi$ be the premium. Since the period is only 2 years, we'll write out the two recursive equations.

$$
\begin{aligned}
\pi(1.1) - 100 &amp;= {}_{1}V \\
(_{1}V + \pi)(1.1) - 110 &amp;= 1000
\end{aligned}
$$

Solving back, we get ${}_{1}V + \pi = 1110/1.1 = 1009.09$, and then plugging into the first equation, $\pi(2.1) - 100 = 1009.09$, so $\pi = \boxed{528.14}$. (B)

38.58. Using equation (38.3),

$$
\begin{aligned}
{}_{n}V &amp;= \pi \bar{s}_{\pi1} - v \sum_{j=1}^{n} \frac{q_{x+j-1}}{q_{x+j-1}}(1+i)^{n-j+1} \\
&amp;= \pi \bar{s}_{\pi1} - v \bar{s}_{\pi1} \\
&amp;= \pi \bar{s}_{\pi1} - s_{\pi1} \quad \text{(E)}
\end{aligned}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 807 -->

EXERCISE SOLUTIONS FOR LESSON 38
785

38.59. See the SOA solutions for three different approaches for solving this. The one I like most is the one that equates the reserve at time 10 to the accumulated premiums. Since the policy is paid up at time 10, the reserve is $1000A_{50} = 189.31$. The premiums accumulate at interest only, since those who die get a refund of premiums, so the accumulated value of the premiums is $P\tilde{s}_{\overline{101}}$. Therefore

$$
\tilde{s}_{\overline{101}} = \frac{1.05^{10} - 1}{0.05 / 1.05} = 13.2068
$$

$$
13.2068P = 189.31
$$

$$
P = \frac{189.31}{13.2068} = \boxed{14.3343}
$$

38.60.

(a) By the recursive formula, the accumulation with interest of previous end-of-year reserve plus premium pays the death benefit to those who die and the end-of-year reserve to those who survive, so

$$
(h - 1)V_x + P_x)(1 + i) = q_{x + h - 1} + (1 - q_{x + h - 1})_h V_x
$$

Multiply both sides by $v^h$.

$$
v^{h - 1} \mathbf{\Lambda}_{h - 1} V_x + v^{h - 1} P_x = v^h q_{x + h - 1} + (1 - q_{x + h - 1}) v^h \mathbf{\Lambda}_h V_x
$$

$$
v^h \mathbf{\Lambda}_h V_x - v^{h - 1} \mathbf{\Lambda}_{h - 1} V_x = v^{h - 1} P_x - v^h q_{x + h - 1} (1 - \mathbf{\Lambda}_h V_x)
$$

(b) Using the same logic as in (a),

$$
(h - 1)V + \pi_{h - 1})(1 + i) = q_{x + h - 1} (1 + h V - h V_x) + (1 - q_{x + h - 1})_h V
$$

$$
= q_{x + h - 1} + h V - q_{x + h - 1} \mathbf{\Lambda}_h V_x
$$

$$
v^{h - 1} \mathbf{\Lambda}_{h - 1} V + v^{h - 1} \pi_{h - 1} = v^h q_{x + h - 1} (1 - h V) + v^h \mathbf{\Lambda}_h V_x
$$

$$
v^h \mathbf{\Lambda}_h V - v^{h - 1} \mathbf{\Lambda}_{h - 1} V = v^{h - 1} \pi_{h - 1} - v^h q_{x + h - 1} (1 - h V_x)
$$

(c) The policy is 20-payment level premium, so $\pi_h = 0$ for $h \geq 20$, and $\pi_h = \pi$, a constant, for $h < 20$. If we sum up the formula in (b) for $h = 1$ through $\omega - x$, at which point $\omega - xV = 1$, we get

$$
v^{\omega - x} = \pi \tilde{a}_{\overline{201}} - \sum_{h = 1}^{\omega - x} v^h q_{x + h - 1} (1 - h V_x)
$$

whereas if we do the same sum for the formula of (a),

$$
v^{\omega - x} = P_x \tilde{a}_{\overline{\omega - x1}} - \sum_{h = 1}^{\omega - x} v^h q_{x + h - 1} (1 - h V_x)
$$

Since both left sides are equal, then both right sides are equal, and since the second terms on the right sides are equal, the first terms on the right sides are equal. But that means $\pi \tilde{a}_{\overline{\omega - x1}} = P_x \tilde{a}_{\overline{201}}$, from which the formula for $\pi_{h-1}$ for $h \leq 20$ immediately follows.

38.61. Let's calculate $A_{40.51}^1$ and $\tilde{a}_{40.51}$.

$$
A_{40.51}^1 = A_{40} - 5E_{40} A_{45} = 0.12106 - 0.78113(0.15161) = 0.002633
$$

$$
\tilde{a}_{40.51} = \tilde{a}_{40} - 5E_{40} \tilde{a}_{45} = 18.4578 - 0.78113(117, .8162) = 4.5410
$$

Since the face amount is 100,000, per-policy expenses are divided by 100. By the equivalence principle, the gross premium is

$$
G \tilde{a}_{40.51} = 1000A_{40.51}^1 + G(0.1 \tilde{a}_{40.51} + 0.6) + (0.25 + 0.2) \tilde{a}_{40.51} + (0.95 + 0.8)
$$

$$
4.5410G = 2.633 + 1.0541G + 3.79346
$$

$$
G = \frac{6.4263}{3.4869} = \boxed{1.8430}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 808 -->

38. POLICY VALUES: RECURSIVE FORMULAS

38.62. Since the equivalence principle is used, $_0V^g = 0$. Calculating recursively from time 0, with $q_{40} = 0.000527$,

$$
{}_1V^g = \frac{(1.8430(0.3) - 1.2 - 1)(1.05) - 0.527}{1 - 0.000527} = \boxed{-2.2576}
$$

38.63. The gross premium is

$$
G = P + 14 = 1000 \left(\frac{1}{\bar{a}_{35}} - d\right) + 14 = 1000 \left(\frac{1}{15.3926} - \frac{0.06}{1.06}\right) + 14 = 22.3625
$$

We use the reserve recursion, with $e$ being total expense.

$$
\begin{array}{l}
\left(_{19}V^g + G - e\right)(1 + i) - 1000q_{54} = p_{5420}V^g \\
(175 + 22.3625 - e)(1.06) - 8.24 = 0.99176(195) \\
209.2042 - 1.06e - 8.24 = 193.3932 \\
e = \frac{209.2042 - 193.3932 - 8.24}{1.06} = \boxed{7.142}
\end{array}
$$

38.64. The insurance has expected present value

$$
1000A_{2.51}^1 = 1000 \left(\frac{0.1}{1.05} + \frac{(0.9)(0.11)}{1.05^2} + \frac{(0.9)(0.89)(0.12)}{1.05^3}\right) = 268.066
$$

An annuity-due of 1 per year for 3 years has expected present value

$$
\bar{a}_{x.51} = 1 + \frac{0.9}{1.05} + \frac{(0.9)(0.89)}{1.05^2} = 2.583673
$$

The annual net premium is $268.066 / 2.583673 = 103.75$. The gross premium is

$$
\begin{array}{l}
G(2.583673) = 268.066 + (2 + 0.2G) + (1 + 0.06G)(1.583673) \\
G(2.583673 - 0.295020) = 271.6497 \\
G = 118.69
\end{array}
$$

We calculate the gross premium reserve recursively. First year expenses are $0.2(118.69) + 2 = 25.74$. The reserve is

$$
{}_1V^g = \frac{(118.69 - 25.74)(1.05) - 100}{0.9} = \boxed{-2.67}
$$

38.65. The recursive relation for gross premium reserve gives:

$$
\begin{array}{l}
(220 + 35 - 10)(1 + 0.045) - 1000q_{x+10} = 230(1 - q_{x+10}) \\
256.025 - 230 = 770q_{x+10} \\
q_{x+10} = \boxed{0.03380}
\end{array}
$$

38.66. All choices have $0.286G$, but if you want to verify this, note that fraction of premium expenses have actuarial present value $(0.20 + (0.10)(0.90) / 1.05)G$. The face is 10,000, so multiply all per-1000 expenses by 10. Fixed expenses are then $25 + 10(4.50) = 70$ in year 1 and $10 + 10(1.50) = 25$ in years 2 and 3. The expected present value is

$$
70 + \frac{25(0.90)}{1.05} + \frac{25(0.90)(0.85)}{1.05^2} = 108.7755.
$$

In addition, settlement expenses of 30 per death $(20 + 10(1))$ have expected present value

$$
30 \left(\frac{0.10}{1.05} + \frac{(0.90)(0.15)}{1.05^2} + \frac{(0.90)(0.85)(0.20)}{1.05^3}\right) = 10.4956
$$

The total is $108.7755 + 10.4956 = 119.2711$, making (C) the correct answer.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 809 -->

QUIZ SOLUTIONS FOR LESSON 38
787

38.67. Using the previous solution, we have

$$
G \left(1 + \frac{0.9}{1.05}\right) = 3499 + 119.3 + 0.286G
$$

$$
G = \frac{3618.3}{1.857 - 0.286} = \boxed{2303} \quad \text{(C)}
$$

38.68. Expenses in the first year are 0.20 of premium, 70, and 30 if there is a death, at the end of the year. Working retrospectively, the reserve is (using $G$ from the last exercise)

$$
\frac{(0.8(2303) - 70)(1.05) - 0.1(10,000 + 30)}{1 - 0.1} = \frac{858}{0.9} = \boxed{953} \quad \text{(E)}
$$

38.69. At duration 20, future expenses are 2 per year, and future expense premiums are 0, so the expense reserve is $20V^e = 2\tilde{a}_{65} = 20$. Expenses during the $19^{\text{th}}$ year are $0.1(45) + 2 = 6.5$. Then

$$
\begin{array}{l}
(19V^e + P^e - 6.5)(1.05) = (1 - 0.01)(20) \\
(11.5 + P^e)(1.05) = 19.8 \\
P^e = \frac{19.8}{1.05} - 11.5 = \boxed{7.3571}
\end{array}
$$

38.70. The excess of the net premium reserve over the gross premium reserve is negative the expense reserve. The expense reserve is 0 at time 10. We can perform a recursion from time 9 to time 10 to back out the expense premium. The expense premium is the gross premium minus the net premiums, or $G - 76.87$

$$
(-1.67 + (G - 76.87) - 5 - 0.1G)(1 + i) = 0
$$

Solving for $G$,

$$
0.9G - 1.67 - 76.87 - 5 = 0
$$

$$
G = \frac{83.54}{0.9} = \boxed{92.82} \quad \text{(E)}
$$

# Quiz Solutions

38-1. $q_{x+8}$ is extraneous. Using the recursive formula,

$$
\begin{array}{l}
(250 + P)(1.05) - 0.02(1000) = 0.98(300) \\
262.5 - 20 + 1.05P_x = 294 \\
1.05P_x = 51.5 \\
P = \frac{51.5}{1.05} = \boxed{49.0476}
\end{array}
$$

38-2. $(1 - q_x)_1V^g = ((1138.71)(0.6) - 500)(1.1) - 100,100q_x$

$$
0.98_1V^g = (183.23)(1.1) - 2002 = -1800.45
$$

$$
1V^g = \boxed{-1837.19}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 810 -->

38. POLICY VALUES: RECURSIVE FORMULAS

![img-2.jpeg](_assets/Lesson 38 - Policy Values - Recursive Formulas/p810-i0-img-2.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM
