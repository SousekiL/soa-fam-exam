<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 7 Insurance Models Including Expenses -->



<!-- page 340 -->

# Chapter 7

# Insurance Models Including Expenses

## Objectives

1. To calculate gross premium, gross premium reserve and expense reserve
2. To calculate FPT and other modified reserves

In this chapter we discuss how expenses are incorporated into the calculation of premiums and reserves.

## 7.1 Gross Premium

### 7.1.1 Different Types of Expenses

Recall that net premiums are calculated under a basis that does not allow for expenses. The net premium is used to pay for the cost of insurance. However, when a policy is sold, various expenses are incurred by the insurer. It is important to understand the characteristics of these expenses because they have a significant effect on premiums and reserves.

#### Initial / acquisition expenses

Initial expenses are expenses incurred when the policy is issued. Some of these costs are fixed, while some of them vary with the amount of insurance or size of the premium. The two most significant initial expenses are agents' commissions and underwriting expenses. Underwriting expense increases when a more stringent underwriting is needed. Other initial expenses include clerical expenses (setting up records on computer systems) and advertising expenses.

#### Renewal / maintenance expenses

After the policy is issued, there are continuing administrative expenses and commission. For example, there is money spent on collecting premium payments and keeping track of all the accounting records. Such expenses are normally incurred each time a premium is payable. Under the US commission system, usually the rate of commission is higher in the first year, and thus the maintenance expenses are typically smaller than initial expenses.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 341 -->

328 Chapter 7 Insurance Models Including Expenses

## Termination / settlement / claim expenses

Upon the termination of the policy (e.g. death of a policyholder, maturity of an endowment), there are some paperwork and costs to finalize and disburse benefit payments. Occasionally, a claim investigation is required and incurs a cost, and legal defense is needed when there is a dispute. Usually, termination expenses are insignificant when compared to acquisition and renewal expenses and hence it is not unusual that termination expenses are not considered when we calculate premiums and reserves.

## Other miscellaneous expenses

There are some other expenses that may or may not be directly related to the policies but are loaded to the policies for pricing. One such example is investment expense, which is reflected in pricing by a reduction in the assumed interest rate. Another example includes general expenses spent on research, legal services, taxes, licenses and other fees.

Typically, we can summarize and aggregate all expenses in the following form:

|  Year | Per policy | Per 1000 insurance | Percentage of premium  |
| --- | --- | --- | --- |
|  1^{st} year | 40 | 5 | 50%  |
|  2^{nd} year | 6 | 0.5 | 15%  |
|  ⋮ | ⋮ | ⋮ | ⋮[-1ex]  |

The expenses above are payable at the beginning of each policy year
Settlement expense: 20 per policy plus 0.4 per 1000 insurance

For example, for a policy with a death benefit of 5000, and an annual level premium of 800:
1<sup>st</sup> year expense (payable at issuance) is $40 + 5 \times 5 + 0.5 \times 800 = 465$
2<sup>nd</sup> year expense (payable 1 year after issuance) is $6 + 0.5 \times 5 + 0.15 \times 800 = 128.5$
Upon death, the settlement expense is $20 + 0.4 \times 5 = 22$.

In what follows, we need to compute the APV of expenses. The APV of settlement expenses is obviously in the form of a term or endowment insurance. The APV of initial and renewal expense are in the form of a life annuity. For example, for an $n$-year level annual premium policy, with premium $G$, if we have the following expenses:

|  Year | Per policy | Percentage of premium  |
| --- | --- | --- |
|  1^{st} year | c_{0} | c_{0}  |
|  Renewal years | e_{1} | c_{1}  |

![img-0.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p341-i0-img-0.jpeg)

then the APV of the all renewal expenses is $(e_1 + c_1G)a_{x:n-1}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 342 -->

7.1 Gross Premium
329

The APV of initial and renewal expenses is

$$
\begin{array}{l}
(e_0 + c_0 G) + (e_1 + c_1 G) a_{x:\overline{n-1}} = (e_0 + c_0 G) + (e_1 + c_1 G) (\bar{a}_{x:\overline{n}} - 1) \\
= (e_0 - e_1) + (c_0 - c_1) G + (e_1 + c_1 G) \bar{a}_{x:\overline{n}}.
\end{array}
$$

## 7.1.2 Expense Augmented Model

We can formulate the gross future loss random variable at issue that incorporates expense payments by defining

$$
_0 L^g = \text{PV of benefit outgo} + \text{PV of expenses} - \text{PV of gross premium income}.
$$

The superscript $g$ denotes "gross." Under the equivalence principle, the gross premium (or expense-loaded premium) is the premium such that the mean of $_0 L^g$ is 0 under a specific set of mortality, interest and expenses assumptions that form a premium basis. (We shall elaborate on basis in a later section.) That is,

$$
\text{APV of benefits} + \text{APV of expenses} = \text{APV of gross premium income}.
$$

Other premium principles (e.g. percentile premium, premium calculated based on a profit margin) can also be used. In what follows we usually use a level gross premium, though in the discussion on the general theory we permit other premium payment patterns. The gross premium at time $t$ is $G_t$, while the net premium at time $t$ is $\pi_t$.

As in the previous chapters, there is usually no need to formulate $_0 L^g$ when applying the equivalence principle. However, the form of $_0 L^g$ would be needed if one computes the percentile or the variance of $_0 L^g$, or invoke any other premium principles. The good news is that such questions typically would not appear in a multiple choice setting.

**Example 7.1.** Consider a 4-year annual level premium special endowment insurance on (40). The death benefit is 1000, payable at the end of the year of death if death occurs within 4 years. If the life survives 4 years, 1200 is payable 4 years after the issuance of the policy.

(a) Calculate the net level annual premium and level gross premium under the following basis:

(i) Mortality: $q_{40} = 0.08$, $q_{41} = 0.09$, $q_{42} = 0.10$, $q_{43} = 0.11$.

(ii) Expenses: Initial expenses and renewal expenses (payable at the beginning of each policy year)

|  Year | Per policy | Percentage of premium  |
| --- | --- | --- |
|  1st year | 10 | 25%  |
|  Renewal years | 2 | 5%  |

Settlement expense is 5, payable at the end of the year for the first 3 years. There is no settlement expense in the fourth year.

(iii) Interest: $i = 0.06$

(b) Write down an expression for the gross loss-at-iss random variable $_0 L^g$ in terms of the gross premium, $K_{40}$ and interest rate functions.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 343 -->

330 Chapter 7 Insurance Models Including Expenses

Solution:

(a) We first calculate the required insurance and annuity functions:

$$
\begin{array}{l}
\bar{a}_{40:\overline{4}} = 1 + \frac{0.92}{1.06} + \frac{0.92 \times 0.91}{1.06^2} + \frac{0.92 \times 0.91 \times 0.90}{1.06^3} = 3.2456659, \\
{}_{4}E_{40} = \frac{0.92 \times 0.91 \times 0.90 \times 0.89}{1.06^4} = 0.53117579, \\
A_{40:\overline{4}}^1 = A_{40:\overline{4}} - {}_{4}E_{40} = 1 - \frac{0.06}{1.06} \times 3.2456659 - 0.53117579 = 0.28510727, \\
A_{40:\overline{3}}^1 = \frac{0.08}{1.06} + \frac{0.92 \times 0.09}{1.06^2} + \frac{0.92 \times 0.91 \times 0.1}{1.06^3} = 0.21945633.
\end{array}
$$

Calculation of net level premium:

Let $\pi$ be the net level premium.

$$
\begin{array}{l}
\pi \bar{a}_{40:\overline{4}} = 1000 A_{40:\overline{4}}^1 + 1200_4 E_{30} \\
\pi = \frac{1000 A_{40:\overline{4}}^1 + 1200_4 E_{40}}{\bar{a}_{40:\overline{4}}} = 284.2308
\end{array}
$$

Calculation of gross premium:

Let $G$ be the level gross premium. The initial and renewal expenses add up to

$$
10 + 0.25G + (2 + 0.05G)a_{40:\overline{3}} = 8 + 0.2G + (2 + 0.05G)\bar{a}_{40:\overline{4}}.
$$

The APV of the settlement expense is $5A_{40:\overline{3}}^1$.

$$
\begin{array}{l}
G \bar{a}_{40:\overline{4}} = 1000 A_{40:\overline{4}}^1 + 1200_4 E_{40} + 5 A_{40:\overline{3}}^1 + 8 + 0.2G + (2 + 0.05G)\bar{a}_{40:\overline{4}} \\
G = \frac{1000 A_{40:\overline{4}}^1 + 1200_4 E_{40} + 5 A_{40:\overline{3}}^1 + 8 + 2 \bar{a}_{40:\overline{4}}}{0.95 \bar{a}_{40:\overline{4}} - 0.2} = 325.3494
\end{array}
$$

(b) The net loss-at-issue random variable is

$$
{}_{0}L = 1000Z_1 + 1200Z_2 - \pi \bar{a}_{\overline{(K_{40}+1)\wedge 4}},
$$

where $Z_1 = \left\{ \begin{array}{ll} v^{K_{40}+1} &amp; K_{40} \leq 3 \\ 0 &amp; K_{40} > 3 \end{array} \right., \quad Z_2 = \left\{ \begin{array}{ll} 0 &amp; K_{40} \leq 3 \\ v^4 &amp; K_{40} > 3 \end{array} \right.$

Now we adjust the above to the gross loss-at-issue random variable:

$$
\begin{array}{l}
{}_{0}L^g = 1000Z_1 + 1200Z_2 + 5Z_3 + (8 + 0.2G) + (2 + 0.05G)\bar{a}_{\overline{(K_{40}+1)\wedge 4}} - G \bar{a}_{\overline{(K_{40}+1)\wedge 4}} \\
= 1000Z_1 + 1200Z_2 + 5Z_3 + (8 + 0.2G) - (0.95G - 2)\bar{a}_{\overline{(K_{40}+1)\wedge 4}}.
\end{array}
$$

where $Z_3 = \left\{ \begin{array}{ll} v^{K_{40+1}} &amp; K_{40} \leq 2 \\ 0 &amp; K_{40} > 2 \end{array} \right.$

☐

The insurance company may charge a premium that is greater than the gross premium because the insurer can only break-even but not make a profit if the insured is charged a gross premium.

© ACTEX Learning

FAM-L Study 'manual 2022



<!-- page 344 -->

7.2 Gross Premium Reserve
331

# 7.2 Gross Premium Reserve

Consider an $n$-year term insurance policy which is still in force $t$ years after issue. Define the present value of gross future loss random variable by

$$
{}_t L^g = \text{Present value, at time } t, \text{ of future benefits and expenses}
$$

$$
- \text{Present value, at time } t, \text{ of future gross premiums.}
$$

![img-1.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p344-i0-img-1.jpeg)

The present value, at time $t$, of expenses includes the renewal expense at time $t$ because they are associated with the premium then due at time $t$. The settlement expense at time $t$ is not included in the calculation of ${}_t L^g$ because ${}_t L^g$ is defined condition on $T_x > t$.

The gross premium reserve (or expense-augmented reserve) at time $t$ is the conditional mean

$$
{}_t V^g = \mathbb{E}({}_t L^g),
$$

where the expectation is calculated under a specific basis. As a result, gross premium reserve can be calculated prospectively by

$$
{}_t V^g = \text{APV at time } t \text{ of future benefits and expenses}
$$

$$
- \text{APV at time } t \text{ of future gross premiums.}
$$

This definition holds no matter if the policy is discrete, continuous or semi-continuous. The gross premium above is the actual premium charged for the policy. The gross premium may be, or may not be determined from the equivalence principle. If it is determined from the equivalence principle, then ${}_0 V^g = 0$. (Note, however, that when one compute the net premium reserve, net premium is always used, so that ${}_0 V$ must be 0.)

Example 7.2. Consider the set up in Example 7.1. Calculate ${}_t V^g$ for $t = 2$ and 3.

Solution:

![img-2.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p344-i1-img-2.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 345 -->

332 Chapter 7 Insurance Models Including Expenses

For $_2V^g$,

$$
\begin{aligned}
&amp; _2V^g = 1000 \times \frac{0.1}{1.06} + 1000 \times \frac{0.9 \times 0.11}{1.06^2} + 1200 \times \frac{0.9 \times 0.89}{1.06^2} \\
&amp; \quad + 5 \times \frac{0.1}{1.06} + (2 + 0.05G) \left(1 + \frac{0.9}{1.06}\right) - G \left(1 + \frac{0.9}{1.06}\right) \\
&amp; = 1005 \times \frac{0.1}{1.06} + 1000 \times \frac{0.9 \times 0.11}{1.06^2} + 1200 \times \frac{0.9 \times 0.89}{1.06^2} - (0.95G - 2) \left(1 + \frac{0.9}{1.06}\right) \\
&amp; = 470.57366
\end{aligned}
$$

For $_3V^g$,

$$
\begin{aligned}
&amp; _3V^g = \left[1000 \times \frac{0.11}{1.06} + 1200 \times \frac{0.89}{1.06}\right] + 2 + 0.05G - G \\
&amp; = 1000 \times \frac{0.11}{1.06} + 1200 \times \frac{0.89}{1.06} - (0.95G - 2) \\
&amp; = 804.23881
\end{aligned}
$$

☐

In the discrete case, net premium reserves satisfy the recursion relation

$$
(hV + \pi_h)(1 + i) = q_{x+h}b_{h+1} + p_{x+h\ h+1}V
$$

with $_0V = 0$ and $_nV =$ maturity benefit. Let $R_h = c_hG_h + e_h$ be the initial / renewal expenses payable at time $h$. Then the gross premium net of these expenses is $G_hR_h = G_h(1 - c_h) = e_h$. A generalization of the net premium reserve recursion to the gross premium reserve recursion is

$$
(7.1) \quad [hV^g + G_h(1 - c_h) - e_h](1 + i) = q_{x+h}(b_{h+1} + E_{h+1}) + p_{x+h\ h+1}V^g,
$$

with $_nV^g =$ maturity benefit + final settlement expense. (However, $_0V^g$ may not be 0 if the equivalence principle is not used to determine the gross premium.) Equation (7.1) is just the mathematical equivalent of the following figure:

Premium income net of initial and renewal expenses:
$$
G_h(1 - c_h) - e_h
$$
Interest income:
$$
[hV^g + G_h(1 - c_h) - e_h]i
$$
![img-3.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p345-i0-img-3.jpeg)

Example 7.3. Consider the set up in Example 7.1 and 7.2. Calculate $_tV^g$ for $t = 1, 2, 3$ using recursion.

Solution: With $E_4 = 0$, we start with $_4V^g = 1200$. By Equation (7.1),

$$
(3V^g + 0.95G - 2)(1.06) = 0.11(1000) + 0.89(1200).
$$

On solving, we get $_3V^g = 804.23881$. Then

$$
(2V^g + 0.95G - 2)(1.06) = 0.1(1000 + 5) + 0.93V^g
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 346 -->

7.3 Expense Reserve and Modified Reserve
333

On solving, we get $_{2}V^{g} = 470.57366$. Then

$$
(_{1}V^{g} + 0.95G - 2)(1.06) = 0.09(1000 + 5) + 0.91_{2}V^{g}
$$

On solving, we get $_{1}V^{g} = 182.23129$. As a sanity check, we calculate $_{0}V^{g}$ using $_{1}V^{g}$:

$$
(_{0}V^{g} + 0.75G - 10)(1.06) = 0.08(1000 + 5) + 0.92_{1}V^{g}
$$

On solving, we get $_{0}V^{g} = 0$. ☐

## 7.3 Expense Reserve and Modified Reserve

In Example 7.1, the equivalence principle was used to determine $G$, and $G - \pi = 41.1186$. This part of the premium, $P^{e}$, does not account for the cost of insurance but is used to support the various expenses. Thus it is called *expense premium* or *expense loading*. To be more general, let us look at all the benefits and expenses for an $n$-year term insurance policy (if there is survival benefit, just add one more line below death benefit):

![img-4.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p346-i0-img-4.jpeg)

If $_{0}V^{g} = 0$, the equivalence principle says that

$$
\sum_{k=0}^{n-1} v^{k+1} b_{k+1} \ k|q_{x} = \sum_{k=0}^{n-1} \pi_{k} v^{k} \ k p_{x},
$$

$$
\sum_{k=0}^{n-1} v^{k+1} E_{k+1} \ k|q_{x} + \sum_{k=0}^{n-1} R_{k} v^{k} \ k p_{x} = \sum_{k=0}^{n-1} P_{k}^{e} v^{k} \ k p_{x}.
$$

In Example 7.1, we have chosen *level* net premium and *level* expense premium. We can easily check that the APV of all expense loading is

$$
P^{e} \bar{a}_{40:\overline{4}} = 41.11861 \times 3.245666 = 133.4573,
$$

while the APV of all expenses is

$$
\begin{aligned}
8 + 0.2G + (2 + 0.05G) \bar{a}_{40:\overline{4}} + 5A_{40:\overline{3}} \\
= 8 + 0.2(325.3494) + 18.26747(3.245666) + 5(0.219456) \\
= 133.4573
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 347 -->

334 Chapter 7 Insurance Models Including Expenses

## 7.3.1 Expense Reserve

In the previous chapter, we have used the APV of death benefits and net premium to compute net premium reserve. Analogously, we can use the expenses and expense premium to compute the expense reserve for a policy:

![img-5.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p347-i0-img-5.jpeg)

The net premium reserve at the end of year $t$ is

$$
{}_tV = \sum_{k=0}^{n-t-1} b_{k+t+1} v^{k+1}_{k|} q_{x+t} - \sum_{k=0}^{n-t-1} \pi_{k+t} v^k_{k} p_{x+t}.
$$

- The expense reserve at time $t$, which is defined as the APV of all future expenses — APV of future expense premiums, equals

$$
{}_tV^e = \sum_{k=0}^{n-t-1} E_{k+t+1} v^{k+1}_{k|} q_{x+t} + \sum_{k=0}^{n-t-1} R_{k+t} v^k_{k} p_{x+t} - \sum_{k=0}^{n-t-1} P_{k+t}^e v^k_{k} p_{x+t}.
$$

Just like gross reserve and gross premium, expense reserve satisfies a recursion relation:

**Recursion Relation for Expense Reserves**

$$
({}_hV^e + P_h^e - R_h)(1+i) = q_{x+h} E_{h+1} + p_{x+h} {}_{h+1}V^e
$$

**Example 7.4.** Calculate the expense reserve at the end of year 1, 2 and 3 for the policy in Example 7.1.

**Solution:** We start with ${}_4V^e = 0$. The renewal expense is $2 + 0.05G = 18.26747$. By the recursion relation,

$$
({}_3V^e + 41.11861 - 18.26747)(1.06) = 0,
$$

giving ${}_3V^e = -22.85114$. Then

$$
({}_2V^e + 41.11861 - 18.26747)(1.06) = 0.1 \times 5 + 0.9{}_3V^e,
$$

giving ${}_2V^e = -41.78135$. Similarly,

$$
({}_1V^e + 41.11861 - 18.26747)(1.06) = 0.09 \times 5 + 0.91{}_2V^e,
$$

giving ${}_1V^e = -58.29551$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 348 -->

7.3 Expense Reserve and Modified Reserve
335

It may seem surprising that the expense reserves are all negative. After all, reserve is a liability of the insurer, and it appears counter-intuitive that the liability becomes an asset. The fact is, there is nothing wrong for expense reserve to be negative. Now let us look more closely why it is so.

Recall from our discussion on the various types of expenses that typically speaking,

Initial expense > Renewal expense > Termination expense (negligible).

In Example 7.1, we have the following

|  Termination expense: | 5 | 5 | 5  |
| --- | --- | --- | --- |
|  Renewal expenses: | 18.26747 | 18.26747 | 18.26747  |
|  Initial expense: | 91.33735 |  |   |

Expense premium: 41.11861 41.11861 41.11861 41.11861

While we are using a level expense premium so that the expenses are amortized more or less uniformly over the term of the policy, the expenses are not “evenly distributed.” Actually, they are heavily skewed to time 0 because the initial expense is greater than the sum of all other expenses! The negative expense reserve is referred to as the deferred acquisition cost (DAC). Insurance companies pay large upfront costs, such as commissions, underwriting and other acquisition expenses. The costs are incurred at the beginning, but the premiums that compensate for them (a large part of the expense premiums) are deferred. In life and health insurance accounting, the negative reserve is treated as an asset on the balance sheet and amortized over the life of the policy. If the gross premium is determined from the equivalence principle, with a negative expense reserve,

$$
\begin{array}{l}
\text{Net premium reserve} = \text{gross premium reserve} - \text{expense reserve} \\
> \text{gross premium reserve}.
\end{array}
$$

Historically in the US, because of its ease of computation, net premium reserves, but not gross premium reserves, were used as one of the capital requirements. However, net reserves are in many cases more (and perhaps overly) conservative than gross premium reserve for regulatory purposes.

One way to lower the capital requirement is to define other kinds of reserves for regulatory purposes, with the aim that the reserves are still easy to compute. This gives rise to modified reserve methods.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 349 -->

336 Chapter 7 Insurance Models Including Expenses

## 7.3.2 FPT Reserve

The full preliminary term (FPT) reserve is actually a net premium reserve (i.e. no allowance for expenses). It assumes that the benefits are supported by a non-level stream of premiums. Consider an $n$-year $h$-pay term policy. Under FPT, the first premium is equal to the cost of insurance for the first year benefit: $b_{1}vq_{x}$. The remaining premiums are level:

![img-6.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p349-i0-img-6.jpeg)

To find $P^{FPT}$, we note that since the first-year premium is exactly enough to cover the death benefit at time 1, by recursive relation of net premium reserve, the net premium reserve at time 1 must be 0:

$$
(0 + b_{1}vq_{x})(1 + i) = b_{1}q_{x} + p_{x 1}V^{FPT} \Longrightarrow {}_1V^{FPT} = 0.
$$

From a prospective point of view, for a term policy

$$
{}_1V^{FPT} = \sum_{k=0}^{n-2} b_{k+2}v^{k+1} {}_{k|}q_{x+1} - P^{FPT} \tilde{a}_{x+1:\overline{h-1}} = 0
$$

and hence

$$
P^{FPT} = \frac{1}{\tilde{a}_{x+1:\overline{h-1}}} \sum_{k=0}^{n-2} b_{k+2}v^{k+1} {}_{k|}q_{x+1}.
$$

It is obvious that $P^{FPT}$ is the net premium for a similar insurance policy issued at an age 1 year older, with premiums paid for 1 less year (if the premium term is limited), and maturing with the same date as the original policy. The use of FPT amounts to slicing the original policy into a 1-year term policy, and a separate contract issued to the same life 1 year later, if the life survives.

As a result, when we calculate ${}_kV^{FPT}$ where $k > 1$, we may either use a recursion with ${}_1V^{FPT} = 0$ as the initial value or calculate the $(k-1)$-th year reserve for the separate contract issued to the same life 1 year later.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 350 -->

7.3 Expense Reserve and Modified Reserve
337

Example 7.5. *(Example 7.3 continued)* Calculate the net premium reserve and FPT reserve at the end of year 1, 2 and 3 for the policy in Example 7.1.

**Solution:** The net premium reserve is easily found by using
$$
\text{net premium reserve} = \text{gross premium reserve} - \text{expense reserve}.
$$
To compute the FPT reserve, we note that $ P^{FPT} = \frac{1000A_{41:\overline{3}\overline{1}}^1 + 1200_3E_{41}}{\bar{a}_{41:\overline{3}\overline{1}}}, $ where
$$
$$
\bar{a}_{41:\overline{3}\overline{1}} = 1 + \frac{0.91}{1.06} + \frac{0.91 \times 0.90}{1.06^2} = 2.5873977,
$$
$$
{}_3E_{41} = \frac{0.91 \times 0.9 \times 0.89}{1.06^3} = 0.61200689,
$$
$$
A_{41:\overline{3}\overline{1}}^1 = A_{41:\overline{3}\overline{1}} - {}_3E_{41} = 1 - \frac{0.06}{1.06}\bar{a}_{41:\overline{3}\overline{1}} - {}_3E_{41} = 0.24153664,
$$
and hence $ P^{FPT} = 377.191696 $. Now we use a recursion to calculate the FPT reserve:
$$
\begin{aligned}
{}_2V^{FPT} &amp;= \frac{({}_1V^{FPT} + P^{FPT})(1 + i) - 1000q_{41}}{p_{41}} \\
&amp;= \frac{1.06P^{FPT} - 1000(0.09)}{0.91} = 340.4651 \\
{}_3V^{FPT} &amp;= \frac{({}_2V^{FPT} + P^{FPT})(1 + i) - 1000q_{42}}{p_{42}} \\
&amp;= \frac{1.06(340.4651 + P^{FPT}) - 1000(0.1)}{0.9} = 734.1291
\end{aligned}
$$
As a sanity check, we compute {}_4V^{FPT}:
$$
\begin{aligned}
{}_4V^{FPT} &amp;= \frac{({}_3V^{FPT} + P^{FPT})(1 + i) - 1000q_{43}}{p_{43}} \\
&amp;= \frac{1.06(734.1291 + P^{FPT}) - 1000(0.11)}{0.89} = 1200
\end{aligned}
$$
which is just equal to the endowment. So we have the following table:
|  t | tV^{g} | tV | tV^{FPT}  |
| --- | --- | --- | --- |
|  0 | 0 | 0 | 0  |
|  1 | 182.2313 | 240.5268 | 0  |
|  2 | 470.5737 | 512.3550 | 340.4651  |
|  3 | 804.2388 | 827.09 | 734.1291  |
|  4 | 1200 | 1200 | 1200  |
Notice that the FPT reserves are less than the corresponding net premium reserves for $ t = 1 $ to 3.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 351 -->

338 Chapter 7 Insurance Models Including Expenses

Example 7.6. [Exam 150 86 May #11] You are given:

|  a_{x}:ℓ_{ℓ} | t = 19 | 20 | 29 | 30  |
| --- | --- | --- | --- | --- |
|  x = 70 | – | – | 9.328 | 9.339  |
|  71 | – | – | 9.020 | 9.028  |
|  ⋮ |  |  |  |   |
|  79 | 6.433 | 6.464 | – | –  |
|  80 | 6.158 | 6.184 | – | –  |
|  81 | 5.885 | 5.903 | – | –  |

Calculate the time-10 FPT reserve for a 30-year endowment of 1000 on (70).

(A) 213 (B) 283 (C) 285 (D) 314 (E) 327

Solution: Recall that $_{10}V^{FPT}$ is just the reserve in the 9th year for a separate contract issued to (71). Hence,

$$
_{10}V^{FPT} = _{9}V = 1000\left(1 - \frac{\bar{a}_{80:70}}{\bar{a}_{71:79}}\right) = 1000\left(1 - \frac{1 + a_{80:79}}{\bar{a}_{71:79}}\right) = 1000\left(1 - \frac{7.158}{\bar{a}_{71:79}}\right).
$$

To find $\bar{a}_{71:79}$, we use the relation $a_{x:\overline{n}_i} = {}_1E_x\bar{a}_{x+1:\overline{n}_i}$. We do not use $\bar{a}_{71:79} = 1 + a_{71:79}$ because we do not have the values for life annuity immediate for $t = 28$. To this end,

$$
\bar{a}_{71:79} = \frac{a_{70:79}}{{}_1E_{70}} = \frac{9.328}{{}_1E_{70}} \quad \text{and} \quad \bar{a}_{71:70} = \frac{a_{70:70}}{{}_1E_{70}} = \frac{9.339}{{}_1E_{70}}.
$$

However, $\bar{a}_{71:70} = 1 + 9.020 = 10.02$. So,

$$
\bar{a}_{71:79} = \frac{9.328}{9.339/\bar{a}_{71:79}} = \frac{9328(10.02)}{9339} = 10.0082.
$$

Finally, $_{10}V^{FPT} = 1000\left(1 - \frac{7.158}{10.0082}\right) = 284.79$. So, the answer is closest to (C). ☐

## 7.3.3 Modified Reserves

After discussing FPT reserves, we discuss modified reserves. Page 4 of the “Notation and Terminology used on Exam LTAM” has the following definition:

A modified reserve is a reserve computed without expenses but adjusting the valuation premiums to allow implicitly for initial expenses. A full preliminary term reserve is an example of a modified reserve. All modified reserves have the expected present value at issue of the benefits equal to the expected present value at issue of the valuation premiums; valuation premiums are typically lower in the first year or first few years than in later years.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 352 -->

7.3 Expense Reserve and Modified Reserve
339

In principle, you can be given any pattern for the valuation premium (which is nearly always non-level) and asked to compute the reserve (which would be denoted by $tV^{\mathrm{mod}}$ in what follows). Practically speaking, a sequence of step premiums is usually defined and very often no more than three different levels are involved. FPT is simply one example that makes the first year valuation premium to completely offset first year death benefit and the remaining valuation premiums level.

Let us consider a three-level system for an $h$-year payment $n$-year policy on $(x)$. Define $\alpha =$ first-year valuation premium

$\beta =$ the valuation premiums for the next $j - 1$ years (here $j \leq h$)

$\gamma =$ the level valuation premium payable beyond the first $j$ policy years.

$P =$ the level net annual premium for the policy

The reserve can then be computed as follows:

$$
{ } _ { t } V ^ { \mathrm { m o d } } = \left\{ \begin{array} { l l } 0 &amp; t = 0 \\ \mathrm { A P V } _ { t } ( \text { b e n e f i t s } ) - \beta \bar { a } _ { x + t : \overline { { j - t } } } - \gamma ( \bar { a } _ { x + t : \overline { { h - t } } } - \bar { a } _ { x + t : \overline { { j - t } } } ) &amp; 1 \leqslant t \leqslant j - 1 \\ \mathrm { A P V } _ { t } ( \text { b e n e f i t s } ) - \gamma \bar { a } _ { x + t : \overline { { h - t } } } &amp; j \leqslant t \leqslant h - 1 \\ \mathrm { A P V } _ { t } ( \text { b e n e f i t s } ) &amp; h \leqslant t \leqslant n \end{array} \right. .
$$

Since the APV at issue of the benefits is $P\bar{a}_{x:\overline{h}}$, we must have the following restriction:

$$
\alpha + \beta (\bar {a} _ {x: \overline {{j}} ]} - 1) + \gamma (\bar {a} _ {x: \overline {{h}} ]} - \bar {a} _ {x: \overline {{j}} ]}) = P \bar {a} _ {x: \overline {{h}} ]}.
$$

With only one restriction, there are infinitely many possible triplets of $(\alpha, \beta, \gamma)$. We certainly require $\alpha$, $\beta$, and $\gamma$ to be non-negative, and $tV^{\mathrm{mod}}$ to be non-negative (because a reserve is a liability).

An important example is when $\gamma = P$. Then

$$
\alpha + \beta (\bar {a} _ {x: \overline {{j}} ]} - 1) = P \bar {a} _ {x: \overline {{j}} ]
$$

$$
\beta = \frac {P \bar {a} _ {x : \overline {{j}} ]} - \alpha}{\bar {a} _ {x : \overline {{j}} ]} - 1} = P + \frac {P - \alpha}{\bar {a} _ {x : \overline {{j}} ]} - 1}.
$$

From this equation, we can see that if $\alpha$ is selected so that $\alpha < P$, then $\beta > P$, and vice versa.

Just like in the case of FPT reserves, it is sometimes possible to relate $tV^{\mathrm{mod}}$ to the net premium reserve $tV$. Let us consider an $h$-paid $n$-year endowment insurance of 1 issued to a life age $x$. Obviously

$$
{ } _ { t } V = \left\{ \begin{array} { l l } A _ { x + t : \overline { { n - t } } } - { } _ { h } P _ { x : \overline { { n } } } \bar { a } _ { x + t : \overline { { h - t } } } &amp; t \leq h - 1 \\ A _ { x + t : \overline { { n - t } } } &amp; h \leq t \leq n \end{array} \right. .
$$

Suppose that a three-level system is used, with $\gamma$ set equal to $hP_{x:\overline{n}}$, the level net annual premium for the policy. Then

$$
{ } _ { t } V ^ { \mathrm { m o d } } = \left\{ \begin{array} { l l } 0 &amp; t = 0 \\ A _ { x + t : \overline { { n - t } } } - \beta \bar { a } _ { x + t : \overline { { j - t } } } - { } _ { h } P _ { x : \overline { { n } } } ( \bar { a } _ { x + t : \overline { { h - t } } } - \bar { a } _ { x + t : \overline { { j - t } } } ) &amp; 1 \leqslant t \leqslant j - 1 \\ A _ { x + t : \overline { { n - t } } } - { } _ { h } P _ { x : \overline { { n } } } \bar { a } _ { x + t : \overline { { h - t } } } &amp; j \leqslant t \leqslant h - 1 \\ A _ { x + t : \overline { { n - t } } } &amp; h \leqslant t \leqslant n . \end{array} \right.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 353 -->

340 Chapter 7 Insurance Models Including Expenses

Now observe that

$$
{}_t V^{\mathrm{mod}} = \left\{ \begin{array}{ll}
0 = {}_0V &amp; t = 0 \\
{}_tV - (\beta - {}_hP_{x:\overline{n}})\tilde{a}_{x+t:\overline{j-1}} &amp; 1 \leqslant t \leqslant j - 1 \\
{}_tV &amp; j \leqslant t \leqslant n
\end{array} \right.
$$

Therefore, if $\beta > {}_hP_{x:\overline{n}}$, then ${}_tV^{\mathrm{mod}} > {}_tV$, and vice versa.

**Example 7.7.** Consider a fully discrete 10-payment 20-year term insurance of 1000 on (35). You are given:

(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$
(iii) Modified reserves are calculated using these rules:
- The first year valuation premium is the first year valuation premium under Full Preliminary Term.
- The valuation premium in years 6 to 10 is 90% of level annual net premium.
- Valuation premiums in years 2 to 5 are level.

(a) Calculate ${}_9V$ and ${}_9V^{\mathrm{mod}}$, the net premium reserve and the modified reserve at the end of year 9 for this insurance.
(b) Calculate ${}_4V^{\mathrm{mod}}$.

**Solution:**

(a) We first calculate the net premium reserve. The net premium is

$$
\frac{1000A_{35:\overline{10}}^1}{\tilde{a}_{35:\overline{10}}} = \frac{1000(0.37981 - 0.37041)}{8.0926} = \frac{9.4}{8.0926} = 1.161555.
$$

The time-10 net premium reserve is

$$
{}_{10}V = 1000A_{45:\overline{10}}^1 = 1000(0.61547 - 0.60655) = 8.92.
$$

By the recursive relation for net premium reserve,

$$
({}_9V + 1.161555) \times 1.05 = {}_{10}V + (1000 - {}_{10}V)q_{44}
$$

where $q_{44} = 0.000710$. The RHS of the above is 9.623667. On solving, we get

$$
{}_9V = 8.003842.
$$

Then we calculate the modified reserve. Since ${}_{10}V^{\mathrm{mod}} = {}_{10}V$, we have

$$
({}_9V^{\mathrm{mod}} + 0.9 \times 1.161555) \times 1.05 = {}_{10}V + (1000 - {}_{10}V)q_{44}.
$$

This gives ${}_9V^{\mathrm{mod}} = 8.119997$.

(b) We need to compute $\beta$. To this end, the first year valuation premium is

$$
1000vq_{35} = 1000 \times 0.000391/1.05.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 354 -->

7.4 Premium and Reserve Basis
341

By the equivalence principle,

$$
0.391/1.05 + \beta(\bar{a}_{35;\overline{5}i} - 1) + 1.161555 \times 0.9(\bar{a}_{35;\overline{10}i} - \bar{a}_{35;\overline{5}i}) = 9.4.
$$

Since $\bar{a}_{35;\overline{5}i} = 18.9728 - 0.78181 \times 18.4578 = 4.542307$, on solving, we get $\beta = 1.500758$.

Then since $_{1}V^{\mathrm{mod}} = 0$,

$$
_{2}V^{\mathrm{mod}} = \frac{1.05\beta - 1000q_{36}}{p_{36}} = \frac{1.05\beta - 0.412}{1 - 0.000412} = 1.164275,
$$

$$
_{3}V^{\mathrm{mod}} = \frac{1.05(\beta + 1.164275) - 1000q_{37}}{p_{37}} = \frac{1.05(\beta + 1.164275) - 0.436}{1 - 0.000436} = 2.363315,
$$

$$
_{4}V^{\mathrm{mod}} = \frac{1.05(\beta + 2.363315) - 1000q_{38}}{p_{38}} = \frac{1.05(\beta + 2.363315) - 0.463}{1 - 0.000463} = 3.595941.
$$

Alternatively, you can use a prospective calculation

$$
_{4}V^{\mathrm{mod}} = 1000A_{39;\overline{16}i}^{1} - \beta - 0.9 \times 1.161555(\bar{a}_{39;\overline{6}i} - 1).
$$

It is not hard to check that $1000A_{39;\overline{16}i}^{1} = 9.6103$ and $\bar{a}_{39;\overline{6}i} = 5.322678$, and hence

$$
_{4}V^{\mathrm{mod}} = 3.59062,
$$

which is the same answer obtained from recursion (the slight difference is due to the small number of significant figures in the $q_{x}$ column).

☐

## 7.4 Premium and Reserve Basis

### 7.4.1 Premium Basis and Reserve Basis

By now you should be familiar with the calculation of premium and reserve, and we are in a position to discuss premium and reserve basis. In an insurance company, pricing (the determination of premium) and valuation (the calculation of various reserves) are usually carried out by different departments for different purposes.

(1) Pricing refers to the process of determining the premium of a policy that would give rise to a profit on average. Too low a premium means that the insurer will on average make a loss in the future, and vice versa. To calculate a premium, a pricing actuary may use the best estimates of future experience (e.g. future mortality, interest and expenses) available and then load for profit explicitly (this is to be discussed in Exam ALTAM). The pricing actuary can also use the equivalence principle. But since the equivalence principle does not allow explicitly for loading a profit explicitly (average profit / loss = 0!), actuaries often load for profit implicitly by margins in the valuation or mortality assumptions. For example, if one expects to earn an interest rate of 6% per year on assets, then he might use $i = 5\%$ in the premium basis. The extra income from the invested premiums would then contribute to profit on average. For a term insurance, one may use a slightly higher overall mortality rate. For annuity, one may use a slightly lower mortality rate. The set of assumptions used in pricing is referred to as the premium basis.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 355 -->

342 Chapter 7 Insurance Models Including Expenses

(2) Valuation refers to the process of determining the reserve of a policy. The purpose of a valuation exercise is for regulators to access the insurer's liabilities according to valuation regulations. In many countries, insurers are required to produce a valuation report annually. A valuation actuary uses the assumptions specified by the regulator (the reserve basis, aka valuation basis), which are typically based on a mix of past long-term data and some experience and judgment at the time of the valuation exercise, to compute the value of the liabilities of all policies in force. The reserve basis is usually conservative: the estimates may not be the best at the date when the valuation is conducted, and the assumptions are very often different from those in the premium basis.

## 7.4.2 An Illustrative Example

Take for an example, a fully discrete $n$-year endowment of $S$ issued to lives aged 35. The insurer used a more aggressive premium basis to calculate the level premium:

- An interest rate of $5\%$, which was the best estimate at time 0, was used.
- The mortality rates of the insured were assumed to be better than the general population. So the mortality rates for a selected life aged 34 from the general population were used.
- Expense was best estimate of future projections of expenses.

The premium calculated based on the assumptions above was $G$. To further load for profit, the actual premium (which would be called **contract premium** or **office premium** in this manual) charged was determined to be $G + 20$.

The regulator uses the net premium reserve as the value of the liability of the insurer. To compute the time-$t$ reserve, the following reserve basis (which is specified by a regulator) is used:

- Interest rate and investment rate of return are $4\%$.
- The mortality rates (from the general population) for a life aged $35 + t$ at the time of valuation are used.
- No allowance for expenses.

Since the interest rate and survival probabilities are lower and a **net premium** reserve (but not a gross premium reserve) is being used, the reserve basis is more conservative than the premium basis.

To compute the net premium reserve, the valuation actuary computes the net premium for the policy at time 0. The net premium for a benefit of 1 dollar is $P_{35}$ under $i = 4\%$, which is different from $G + 20$. Then the net premium reserve, computed from the prospective formula, is

$$
{}_tV = NS(A_{35+t} - P_{35}\bar{a}_{35+t}),
$$

where $N$ is the number of policies in force at time $t$. All insurance and annuity functions, including $P_{35}$, are calculated under the reserve basis (or else ${}_0V$ would not be 0!).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 356 -->

7.4 Premium and Reserve Basis
343

The insurer may hold more capital (over-reserving) or less capital (under-reserving) than $_tV$. As a result, the value of $_tV$ is sometimes called the policy **value**, to differentiate that with the actual amount of capital held by the company (the actual reserve of the company) in respect of the policy in order to ensure that it can meet its future liabilities. The total reserve of the company must be at least equal to the total of policy values. In Exam FAM-L, you can treat “reserve” as “policy value”, and “reserving” as “valuation”.

To summarize, when one uses the prospective approach to calculate $_tV$ (which can be a net premium reserve or a gross premium reserve)

$_tV = \mathrm{APV}$ at time $t$ of future benefits and expenses – APV at time $t$ of future premiums

the assumptions on mortality, expense and interest come from the reserve basis. When one uses a net premium reserve, the premium is also calculated under the reserve basis unless otherwise stated (that is, **you should not use the premium calculated under the premium basis**). When one uses a gross premium reserve basis, one uses the actual premium charged. In practice, different regulations may specify a different premium (e.g. the actual premium charged) and different assumptions on mortality, expense and interest for different accounting and reporting purposes.

A very important consequence of the above discussion is that the short-cut formula for reserves developed in the previous chapter

$$
{}_kV = 1 - \frac{\bar{a}_{x+k}}{\bar{a}_x},
$$

etc depend on the crucial assumption that the premium used in the calculation is determined from the reserve basis. To see this, observe that in the derivation of the formula we first used the prospective approach to get

$$
{}_kV = A_{x+k} - P\bar{a}_{x+k} = (1 - d\bar{a}_{x+k}) - P\bar{a}_{x+k} = 1 - (P + d)\bar{a}_{x+k}
$$

where $P = \frac{1}{\bar{a}_x'} - d'$. Here the unprimed functions are calculated under the reserve basis and the primed functions are calculated under a different basis (e.g. the premium basis). Putting $P$ into the formula for $_kV$ would result in

$$
{}_kV = 1 - \left(\frac{1}{\bar{a}_x'} - d' + d\right)\bar{a}_{x+k},
$$

which cannot be simplified further unless $d = d'$ and $\bar{a}_x = \bar{a}_x'$! In particular,

$$
{}_0V = 1 - \left(\frac{1}{\bar{a}_x'} - d' + d\right)\bar{a}_x \neq 0!
$$

When the two bases differ, we may not have ${}_0V = 0$ and ${}_0V^g = 0$. As a result, when one calculates reserves recursively using a premium that is not computed under the same reserve basis (or when there is a profit explicitly loaded in it), one can only start from the terminal condition (e.g. $_nV = 0$ for an $n$-year term insurance and $_nV =$ survival benefit for an $n$-year endowment insurance) and calculate $_hV$ backwards.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 357 -->

344 Chapter 7 Insurance Models Including Expenses

Example 7.8. Consider a 3-year fully discrete term insurance of 1000 on (40). You are given:

(i) Premium basis:
Mortality: $q_{40} = 0.08$, $q_{41} = 0.09$, $q_{42} = 0.10$
Expenses:
Initial expenses and renewal expenses (payable at the beginning of each policy year)

|  Year | Per policy | Percentage of premium  |
| --- | --- | --- |
|  1^{st} year | 10 | 25%  |
|  Renewal years | 2 | 5%  |

Claim expense is 5
Interest: 6% annual effective

(ii) Net Premium Reserve basis:
Mortality: $q_{40} = 0.10$, $q_{41} = 0.10$, $q_{42} = 0.11$
Interest: 5.5% annual effective

(a) Calculate the premium for this policy.
(b) Calculate the reserve at the end of year $k$, $k = 0, 1, 2, 3$, for this policy.

Solution:

(a) We first calculate the premium for this policy. Under the premium basis,

$$
\bar{a}_{40:\overline{3}|} = 1 + \frac{0.92}{1.06} + \frac{0.92 \times 0.91}{1.06^2} = 2.61302955,
$$

$$
A_{40:\overline{3}|}^1 = \frac{0.08}{1.06} + \frac{0.92 \times 0.09}{1.06^2} + \frac{0.92 \times 0.91 \times 0.1}{1.06^3} = 0.21945633.
$$

Let $G$ be the level gross premium. The initial and renewal expenses add up to

$$
10 + 0.25G + (2 + 0.05G)a_{40:\overline{3}|} = 8 + 0.2G + (2 + 0.05G)\bar{a}_{40:\overline{3}|}.
$$

The APV of the settlement expense is $5A_{40:\overline{3}|}^1$.

$$
G\bar{a}_{40:\overline{3}|} = 1005A_{40:\overline{3}|}^1 + 8 + 0.2G + (2 + 0.05G)\bar{a}_{40:\overline{3}|}
$$

$$
G = \frac{1005A_{40:\overline{3}|}^1 + 8 + 2\bar{a}_{40:\overline{3}|}}{0.95\bar{a}_{40:\overline{3}|} - 0.2} = 102.42811
$$

(b) We then calculate the reserve. To this end, we first compute the annuity, insurance functions and net premium again:

$$
\bar{a}_{40:\overline{3}|} = 1 + \frac{0.9}{1.055} + \frac{0.9 \times 0.9}{1.055^2} = 2.58082703,
$$

$$
A_{40:\overline{3}|}^1 = \frac{0.1}{1.055} + \frac{0.9 \times 0.1}{1.055^2} + \frac{0.9^2 \times 0.11}{1.055^3} = 0.251526224,
$$

$$
1000P_{x:\overline{3}|}^1 = \frac{251.526224}{2.58082703} = 97.4595439.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 358 -->

7.4 Premium and Reserve Basis
345

Then we calculate the net premium reserve recursively, starting with $_{0}V = 0$:

$$
{}_{1}V = \frac{97.4595439 \times 1.055 - 1000 \times 0.1}{0.9} = 3.133132,
$$

$$
{}_{2}V = \frac{(3.133132 + 97.4595439) \times 1.055 - 1000 \times 0.1}{0.9} = 6.8058589.
$$

Of course $_{3}V = 0$.

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 359 -->

346 Chapter 7 Insurance Models Including Expenses

# 7.5 Exercise 7

## Section 7.1 Gross Premium

1. ☑ (2005 May #30) For a fully discrete whole life insurance of 1000 on (50), you are given:

(i) The annual per policy expense is 1.

(ii) There is an additional first year expense of 15.

(iii) The claim settlement expense of 50 is payable when the claim is paid.

(iv) All expenses, except the claim settlement expense, are paid at the beginning of the year.

(v) Mortality follows $l_x = 100 - x$.

(vi) $i = 0.05$

Calculate the level expense-loaded premium using the equivalence principle.

(A) 27
(B) 28
(C) 29
(D) 30
(E) 31

2. ☑ (2005 May #4) For a fully discrete whole life insurance of 100,000 on (35) you are given:

(i) Percent of premium expenses are 10% per year.

(ii) Per policy expenses are 25 per year.

(iii) Per thousand expenses are 2.50 per year.

(iv) All expenses are paid at the beginning of the year.

(v) $1000P_{35} = 8.36$

Calculate the level annual expense-loaded premium using the equivalence principle.

(A) 930
(B) 1041
(C) 1142
(D) 1234
(E) 1352

3. ☑ (Modified from 2007 May #11) For a 10-payment, fully discrete, 20-year term insurance of 1000 on (40), you are given:

(i) $i = 0.05$

(ii) Mortality follows the Standard Ultimate Life Table.

(iii) The following expenses, which are incurred at the beginning of each policy year:

|   | Year 1 |   | Year 2+  |   |
| --- | --- | --- | --- | --- |
|   | % of premium | Constant | % of premium | Constant  |
|  Taxes | 4% | 0 | 4% | 0  |
|  Sales Commission | 25% | 0 | 5% | 0  |
|  Policy Maintenance | 0% | 10 | 0% | 5  |

Calculate the expense-loaded premium using the equivalence principle.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 360 -->

7.5 Exercise 7
347

4. (1983 Exam 150 Nov #26) For a special single premium 2-year endowment insurance on $(x)$, you are given:

(i) Death benefits, payable at the end of the year of death are: $b_{1} = 3000$, $b_{2} = 2000$.

(ii) The maturity benefit is 1000.

(iii) Expenses, payable at the beginning of the year:

(a) Taxes are $2\%$ of the expense-loaded premium.

(b) Commissions are $3\%$ of the expense-loaded premium.

(c) Other expenses are 15 in the first year and 2 in the second year.

(iv) $i = 0.04$

(v) $p_x = 0.9$, $p_{x+1} = 0.8$

Calculate the expense-loaded premium using the equivalence principle.

(A) 670

(B) 940

(C) 1000

(D) 1300

(E) 1370

5. (2005 Nov #15) For a fully discrete 15-payment whole life insurance of 100,000 on $(x)$, you are given:

(i) The expense-loaded level annual premium using the equivalence principle is 4669.95.

(ii) $100,000A_{x} = 51,481.97$

(iii) $\bar{a}_{x:\overline{15}i} = 11.35$

(iv) $d = 0.02913$

(v) Expenses are incurred at the beginning of the year.

(vi) Percent of premium expenses are $10\%$ in the first year and $2\%$ thereafter.

(vii) Per policy expenses are $K$ in the first year and 5 in each year thereafter until death.

Calculate $K$.

(A) 10.0

(B) 16.5

(C) 23.0

(D) 29.5

(E) 36.5

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 361 -->

348 Chapter 7 Insurance Models Including Expenses

6. ☑ (1987 Exam 150 May #26) A whole life insurance has annual premiums payable at the beginning of the year and death benefits payable at the moment of death. The following expenses are allocated to this policy at the beginning of each year:

|   | % of premium | per 1000 of insurance | per policy  |
| --- | --- | --- | --- |
|  First year | 30% | 3.00 | 150  |
|  Renewal | 10% | 0.00 | 50  |

You are given:

(i) $\bar{A}_x = 0.247$
(ii) $\bar{a}_x = 13$

A level policy fee is used to recognize per policy expenses in the expense-loaded premium formula. Calculate the minimum face amount such that the policy fee does not exceed 50% of the expense-loaded premium.

(A) 2,650
(B) 3,000
(C) 3,450
(D) 5,300
(E) 6,000

7. ☑ (1987 Exam 150 May #16) For a fully continuous whole life insurance of 1 issued to $(x)$, the expense-augmented loss variable is given as $L_e = L + X$ where

$$
L = v^T - P \bar{a}_{\overline{T}} \quad \text{and} \quad X = I + (g - e) \bar{a}_{\overline{T}},
$$

$I =$ initial expense, $g =$ annual rate of continuous maintenance expense, $e =$ annual expense loading in the premium, and $P = \bar{A}_x / \bar{a}_x$ is the net premium. You are given:

(i) $\delta = 0.05$
(ii) $\bar{a}_x = 12$
(iii) $\operatorname{Var}(v^T) = 0.1$
(iv) $g = 0.001$
(v) $e = 0.0033$

Net and expense-loaded premiums are calculated according to the equivalence principle. Calculate $\operatorname{Var}(L_e)$.

(A) 0.252
(B) 0.263
(C) 0.278
(D) 0.293
(E) 0.300

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 362 -->

7.5 Exercise 7
349

8. ☐ (2005 Nov #29) For a fully discrete whole life insurance of 1000 on (60), you are given:

(i) The expenses, payable at the beginning of the year, are:

|  Expense Type | First Year | Renewal Years  |
| --- | --- | --- |
|  % of Premium | 20% | 6%  |
|  Per Policy | 8 | 2  |

(ii) The level expense-loaded premium is 41.20.

(iii) $i = 0.05$

Calculate the value of the expense augmented loss variable, $0L_e$, if the insured dies in the third policy year.

(A) 770
(B) 790
(C) 810
(D) 830
(E) 850

## Section 7.2 Gross Premium Reserve

9. ☐ Refer to Question 4. Calculate the gross premium reserve at the end of year 1.

10. ☐ Refer to Question 3. Calculate the net premium reserve and the gross premium reserve at the end of year 9.

11. ☐ (MLC Sample Structural Question #10) Your company issues special single premium 3-year endowment insurances. You are given:

(i) The death benefit is 50,000, payable at the end of the year of death.

(ii) The maturity benefit is 10,000.

(iii) The following mortality table, with deaths uniformly distributed over each year of age:

$$
q_{60} = 0.11, q_{61} = 0.12, q_{62} = 0.20, q_{63} = 0.28
$$

(iv) $i = 0.06$

(v) The commission is 30% of the premium. There are no other expenses.

(vi) Single gross premiums are determined using the equivalence principle.

(a) Calculate the single gross premium using the equivalence principle for (60).

You company issues one such insurance on (60.25).

(b) Show that the single gross premium is 32,500 to the nearest 10, using the equivalence principle.

(c) Calculate the probability that the company pays a benefit of more than 20,000.

(d) Calculate the gross premium reserve at the end of year 2.

$$
[2 + 2 + 1 + 1 = 6 \text{ points}]
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 363 -->

350 Chapter 7 Insurance Models Including Expenses

## Section 7.3 Expense Reserve and Modified Reserve

12. *(1989 Exam 150 May #9) A fully discrete three-year endowment insurance of 1000 issued to (x) has a level expense-loaded premium, G, equal to the net level premium plus an expense loading e. You are given:*

(i) Expenses incurred at the beginning of the years are:

|   | First year | Renewal years  |
| --- | --- | --- |
|  Percent of G | 18% | 7%  |
|  Per policy | 13 | 5  |

(ii) The expense reserve two years after issued equals −16.10.

(iii) $G = 342.86$

Calculate the net annual premium.

(A) 252.05 (B) 275.90 (C) 297.76 (D) 305.14 (E) 329.96

13. *(1987 Exam 150 Nov #15) The expense-loaded premium, G, for a fully-discrete, 3-year endowment insurance of 1000 issued to (x) is calculated using the equivalence principle. Expenses are paid at the beginning of each year. You are given:*

(i) $1000P_{x:\overline{3}]} = 323.12$
(ii) $G = 402.32$
(iii) $q_{x} = 1/8$
(iv) $q_{x+1} = 1/8$
(v) $i = 0.10$

(vi)

|  Expenses | % of premium | Per policy  |
| --- | --- | --- |
|  First year | 30% | 8  |
|  Renewal | 10% | 4  |

Calculate the expense reserve at the end of the first year.

(A) −40 (B) −54 (C) −62 (D) −65 (E) −71

14. *(MLC Sample Structural Question #17) An insurer issues a fully continuous whole life policy with face amount S on a life aged x. Gross premiums are calculated according to the equivalence principle. Premiums and reserves are calculated using the same assumptions.*

(a) Assume that expenses of 100e% of the premium are payable continuously throughout the term of the contract. There are no other expenses. Show that the expense reserve is zero throughout the term of the contract.

(b) Now assume that there are additional acquisition expenses of 100f% of the premium incurred at issue. Explain in words why, in this case, the expense reserve is negative for $t > 0$.

$$
[3 + 2 = 5 \text{ points}]
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 364 -->

7.5 Exercise 7
351

15. *(1987 Exam 150 Nov #25) You are given:*

(i) $i = 0.06$
(ii) $1000q_{46} = 4.24$
(iii) $A_{47: \overline{18}} = 0.382$
(iv) $\bar{a}_{47: \overline{18}} = 10.918$

Calculate the time-2 full preliminary term reserve for a fully discrete 20-year endowment of 1 on (45).

(A) 0.026
(B) 0.027
(C) 0.028
(D) 0.029
(E) 0.030

16. *(1988 Exam 150 May #21) You are given:*

(a) $i = 0.06$
(b) $\bar{a}_{52} = 12.88785$
(c) $A_{51: \overline{1}}^1 = 0.00606$

Calculate the time-2 FPT reserve for a fully discrete whole life insurance of 1000 on (50).

(A) 14.50
(B) 14.60
(C) 14.70
(D) 14.80
(E) 14.90

17. *(1989 Exam 150 May #25) You are given:*

(i) $A_{55} = 0.305$
(ii) $A_{65} = 0.440$
(iii) $1000q_{55} = 6.5$
(iv) $i = 0.05$

Calculate the difference between the time-10 net premium reserve and FPT reserve for a fully discrete whole life insurance of 1000 on (55).

(A) 9
(B) 10
(C) 11
(D) 12
(E) 13

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 365 -->

352 Chapter 7 Insurance Models Including Expenses

18. ☑ (MLC Sample Structural Question #11) An insurer plans to issue fully discrete whole life insurances of 100,000 to 100 independent lives age 40. You are given:

(i) Mortality is given by the Illustrative Life Table.
(ii) $i = 0.06$
(iii) Expenses are 50% of the initial gross premium, and 10% of subsequent gross premiums.
(a) Show that the annual gross premium per policy calculated under the equivalence principle is 1250 to the nearest 10.

Now suppose that the annual gross premium per policy is determined using a normal approximation so that the probability of a loss on the group of policies is 5%.

(b) Show that the annual gross premium per policy to the nearest 10 is 1480.
(c) Calculate the gross premium reserve per policy at duration 10.
(d) Calculate the full preliminary term (FPT) reserve per policy at duration 10.

A marketing officer at the insurance company states that increasing the number of policies sold will allow the insurer to charge a lower premium. In particular, he claims that if the insurer sells a sufficient number of policies, the annual gross premium can be lowered to 1200 per policy while maintaining a 5% probability of loss on the group of policies.

(e) Explain in words why the marketing officer’s claim is incorrect.

$$
[2 + 5 + 2 + 2 + 2 = 13 \text{ points}]
$$

19. ☑ Under a modified reserve method for a fully discrete $n$-year endowment insurance issued to a life age $x$, the annual net premium is $P$ are replaced by annual premiums of $\alpha$ for the first $h$ ($\leq n$) years, and $\beta$ thereafter. Show that

$$
\frac{\beta - P}{P - \alpha} = \frac{\bar{a}_{x:n}}{h E_x \bar{a}_{x+h:n-h}} - 1.
$$

20. ☑ For a fully discrete whole life insurance of 1000 on (50), you are given:

(i) The net premium reserve at time 10 is 124.6.
(ii) The net premium is 11.12.
(iii) Modified reserves are calculated using the following rules:
- The first year valuation premium is 1.711.
- The valuation premiums in years 2 and onwards are level.
(iv) Both net premium reserves and modified reserves are calculated using the same mortality and interest.
(v) $\bar{a}_{50} = 17.0245$

Calculate $_{10}V^{\mathrm{mod}}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 366 -->

7.5 Exercise 7
353

21. A modified reserve method for a fully continuous $n$-year endowment insurance of $S$ on $(x)$ is defined by

$$
\alpha(t) = \frac{t}{h} \beta, \quad 0 \leq t \leq h,
$$

where $\beta$ is the level premium for $h < t \leq n$.

(a) Show that $\beta = \frac{Sh \bar{A}_{x:\overline{h}}}{(I \bar{a})_{x:\overline{h}} + h_h E_x \bar{a}_{x+h:\overline{n-h}}}$.

(b) Write a formula for the time-$t$ modified reserve for $t < h$.

22. (Modified from MLC Sample #314) For a fully discrete whole life insurance of 1000 on (40), you are given:

(i) Mortality follows the Standard Ultimate Life Table.

(ii) $i = 0.05$

(iii) Modified reserves are calculated using these rules:

- The first year valuation premium is the first year valuation premium under Full Preliminary Term.
- The valuation premium in years 21 and later is the level annual net premium.
- Valuation premiums in years 2 to 20 are level.

Calculate $_{15}V^{\mathrm{mod}}$, the modified reserve at the end of year 15 for this insurance.

## Section 7.4 Premium and Reserve Basis

23. Consider a fully continuous whole life insurance of 1000 on (35). The policyholder pays level premiums continuously throughout the term.

The following premium basis is used:

Mortality: $\mu_x = (110 - x)^{-1}$ for $x < 110$

Interest: $5\%$ per year effective

Expenses: An initial expense of $20\%$ of annual premium at issuance

The following reserve basis is used:

Mortality: $\mu_x = (100 - x)^{-1}$ for $x < 100$

Interest: $6\%$ per year effective

Expenses: An initial expense of $20\%$ of the annual premium at issuance, a claims expense of 30, payable at the moment of death

(a) Calculate the premium for the policy.

(b) Calculate the gross premium reserve at the end of year 20.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 367 -->

354 Chapter 7 Insurance Models Including Expenses

24. ☑ (2000 May #18) The pricing actuary at Company XYZ sets the premium for a fully continuous whole life insurance of 1000 on (80) using the equivalence principle and the following assumptions:

(i) The force of mortality is 0.15.
(ii) $i = 0.06$

The pricing actuary’s supervisor believes that the Illustrative Life Table with deaths uniformly distributed over each year of age is a better mortality assumption. Calculate the insurer’s expected loss at issue if the premium is not changed and the supervisor is right.

(A) $-124$
(B) $-26$
(C) $0$
(D) $37$
(E) $220$

25. ☑ (2002 Nov #11) For a fully discrete whole life insurance of 1000 on (60), the annual benefit premium was calculated using the following:

(i) $i = 0.06$
(ii) $q_{60} = 0.01376$
(iii) $1000A_{60} = 369.33$
(iv) $1000A_{61} = 383.00$

A particular insured is expected to experience a first-year mortality rate ten times the rate used to calculate the annual net premium. The expected mortality rates for all other years are the ones originally used.

Calculate the expected loss at issue for this insured, based on the original net premium.

(A) 72
(B) 86
(C) 100
(D) 114
(E) 128

26. ☑ (2005 May #37) Company ABC sets the contract premium for a continuous life annuity of 1 per year on $(x)$ equal to the single net premium calculated using:

(i) $\delta = 0.03$
(ii) $\mu_{x + t} = 0.02, t \geq 0$

However, a revised mortality assumption reflects future mortality improvement and is given by $\mu_{x + t} = \begin{cases} 0.02, &amp; t < 10 \\ 0.01, &amp; t \geq 10 \end{cases}$.

Calculate the expected loss at issue for ABC (using the revised mortality assumption) as a percentage of the contract premium.

(A) $2\%$
(B) $8\%$
(C) $15\%$
(D) $20\%$
(E) $23\%$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 368 -->

7.5 Exercise 7
355

27. *(2003 Nov #14) For a fully discrete whole life insurance of 1000 on (40), the contract premium is the level annual net premium based on the mortality assumption at issue. At time 10, the actuary decides to increase the mortality rates for ages 50 and higher.

You are given:

(i) $d = 0.05$

(ii) Mortality assumptions:

At issue: $k \mid q_{40} = 0.02$, $k = 0,1,\ldots,49$

Revised prospectively at time 10: $k \mid q_{50} = 0.04$, $k = 0,1,\ldots,24$

(iii) $_{10}L$ is the prospective loss random variable at time 10 using the contract premium.

Calculate $E(_{10}L)$ using the revised mortality assumption.

(A) Less than 225
(B) At least 225, but less than 250
(C) At least 250, but less than 275
(D) At least 275, but less than 300
(E) At least 300

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 369 -->

356 Chapter 7 Insurance Models Including Expenses

# 7.6 Solutions to Exercise 7

1. It is easy to see that $k|q_{50} = \frac{1}{50}$ for all $k = 0,1,2,\ldots,49$ because $l_{x}$ is linear decreasing.

$$
A_{50} = \sum_{k=0}^{49} v^{k+1} \frac{1}{50} = \frac{1 - 1.05^{-50}}{50(0.05)} = \frac{2(1 - 1.05^{-50})}{5} = 0.365119,
$$

$$
\tilde{a}_{50} = \frac{1 - A_{50}}{d} = 21(1 - A_{50}) = 13.33251.
$$

Let $G$ be the gross premium. Then $(G - 1)\tilde{a}_{50} = 15 + 1050A_{50}$. On solving, we get $G = 30.88$, which is closest to (E).

2. Let $G$ be the gross premium. The APV of expenses is $(0.1G + 25 + 2.5 \times 100)\tilde{a}_{35}$.

The equivalence principle gives

$$
(0.1G + 25 + 2.5 \times 100)\tilde{a}_{35} + 100000A_{35} = G\tilde{a}_{35}.
$$

Dividing both sides of the equation above by $\tilde{a}_{35}$, we get

$$
\begin{array}{l}
(0.1G + 25 + 2.5 \times 100) + 100000P_{35} = G \\
0.9G = 100 \times 8.36 + (25 + 250)
\end{array}
$$

So $G = 1234.44$ and the correct answer is (D).

3. Let $G$ be the gross premium. The APV of expenses is

$$
0.29G + 10 + (0.09G)a_{40:\overline{9}} + 5a_{40:\overline{10}} = 0.2G + 5 + 0.09G\tilde{a}_{40:\overline{10}} + 5\tilde{a}_{40:\overline{20}}.
$$

In the above, note that premiums are payable for a maximum of 10 years, while policy maintenance expenses are payable for a maximum of 20 years.

The equivalence principle says

$$
\begin{array}{l}
G\tilde{a}_{40:\overline{10}} = 0.2G + 5 + 0.09G\tilde{a}_{40:\overline{10}} + 5\tilde{a}_{40:\overline{20}} + 1000A_{40:\overline{20}}^{1} \\
G = \frac{1000A_{40:\overline{20}}^{1} + 5 + 5\tilde{a}_{40:\overline{20}}}{0.91\tilde{a}_{40:\overline{10}} - 0.2}
\end{array}
$$

It remains to calculate all insurance and annuity functions. To this end,

$$
1000A_{40:\overline{20}}^{1} = 1000(0.38126 - 0.36663) = 14.63, \tilde{a}_{40:\overline{10}} = 8.0863, \tilde{a}_{40:\overline{20}} = 12.9935.
$$

This gives $G = 11.8177$.

4. The APV of death benefit is $\frac{3000}{1.04} \times 0.1 + \frac{2000}{1.04^2} \times 0.9 \times 0.2 = 621.3018$.

The APV of the survival benefit is $\frac{1000}{1.04^2} \times 0.72 = 665.6805$.

Noting that there is only a single premium $G$ payable at time 0, the APV of all expenses is

$$
0.05G + 15 + \frac{2 \times 0.9}{1.04} = 0.05G + 16.73077.
$$

By the equivalence principle,

$$
G = 0.05G + 16.73077 + 1286.9823.
$$

On solving, $G = 1372.33$, which is closest to (E).

© ACTEY. Learning

FAM-L Study Manual 2022



<!-- page 370 -->

7.6 Solutions to Exercise 7
357

5. The gross premium is $G = 4669.95$. The APV of all expenses is

$$
\begin{array}{l}
0.1G + K + 0.02Ga_{x:\overline{14|}} + 5a_x = 0.08G + (K - 5) + 11.35(0.02G) + 5\bar{a}_x \\
= 0.307G + K - 5 + 5 \times \frac{1 - 0.5148197}{0.02913} \\
= 1511.953 + K.
\end{array}
$$

By the equivalence principle, $11.35G = 51481.97 + 1511.953 + K$. On solving, we get $K = 10.01$, which is closest to (A).

6. Suppose the face amount of the death benefit is $B$ and the gross premium is $G$. Then the APV of death benefits is $0.247B$. Since $a_x = 12$, the APV of all expenses is

$$
0.3G + 0.003B + 150 + (0.1G + 50)a_x = 1.5G + 750 + 0.003B.
$$

By the equivalence principle,

$$
\begin{array}{l}
13G = 0.247B + 1.5G + 750 + 0.003B \\
11.5G = 0.25B + 750 \\
\end{array}
$$

or $G = \frac{B + 3000}{46}$. Thus, the policy fee is the fixed part $\frac{3000}{46}$.

For the policy fee not to exceed $50\%$ of the gross premium,

$$
\frac{3000}{46} \leqslant 0.5G \quad \Longrightarrow \quad 2\left(\frac{3000}{46}\right) \leqslant \frac{B + 3000}{46} \quad \Longrightarrow \quad B \leqslant 3000
$$

So the answer is (B).

7. We express the variance of $L_e$ in terms of the constants.

$$
\begin{array}{l}
L_e = v^T - P\bar{a}_{\overline{7|}} + I + (g - e)\bar{a}_{\overline{7|}} = I + v^T + (g - e - P)\bar{a}_{\overline{7|}} \\
= I + \frac{g - e - P}{\delta} + \left(1 - \frac{g - e - P}{\delta}\right) v^T \\
= I + \frac{g - e - P}{\delta} + \left(\frac{1}{\delta\bar{a}_x} - \frac{g - e}{\delta}\right) v^T \text{ since } P = \frac{1}{\bar{a}_x} - \delta \\
\end{array}
$$

$$
\text{So, } \operatorname{Var}(L_e) = \left(\frac{1}{\delta\bar{a}_x} - \frac{g - e}{\delta}\right)^2 \operatorname{Var}(v^T) = 0.1\left(\frac{1}{0.05 \times 12} - \frac{0.001 - 0.0033}{0.05}\right)^2 = 0.2933.
$$

8. Let $K = K_{00}$. Then $L_e = 1000v^{K+1} + 0.2G + 8 + (0.06G + 2)a_{\overline{K|}} - G\bar{a}_{\overline{K+1|}}$.

Putting $G = 41.20$ and $K = 2$, we get

$$
L_e = \frac{1000}{1.05^3} + 16.24 + 4.472\left(\frac{1 - 1.05^{-2}}{0.05}\right) - 41.2\left(\frac{1 - 1.05^{-3}}{0.05/1.05}\right) = 770.585,
$$

which is closest to (A).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 371 -->

358 Chapter 7 Insurance Models Including Expenses

9. Obviously, $_{0}V^{g} = 0$. By the recursion relation for gross premium reserve,

$$
(_{1}V^{g} - 2)(1 + 0.04) = 2000(0.2) + 1000(0.8),
$$

On solving, we get $_{1}V^{g} = 1155.85$.

Alternatively, one can use

$$
(_{0}V^{g} + G - 0.05G - 15)(1 + 0.04) = 0.9(_{1}V^{g}) + 0.1(3000),
$$

where $G = 1372.33$ and $_{0}V^{g} = 0$. On solving, we get $_{1}V^{g} = 1155.85$.

10. **Net premium reserve**: First we need to compute the net premium for the policy.

$$
P = \frac{1000A_{40:\overline{101}}^{1}}{\bar{a}_{40:\overline{101}}} = \frac{1000 \times 0.01463}{8.0863} = 1.809233.
$$

The net premium reserve at time 10 is $1000A_{50:\overline{101}}^{1} = 616.43 - 601.82 = 14.61$.

By the recursion relation for net premium reserve,

$$
(_{9}V + 1.809233)(1.05) = 1000q_{49} + {}_{10}Vp_{49},
$$

where $1000q_{49} = 1.1$ (and hence $p_{49} = 0.9989$). On solving, we get $_{9}V = 13.1374$.

Alternatively, one can directly use

$$
_{9}V = 1000A_{49:\overline{111}}^{1} - 1.809223 = 1000A_{49} - {}_{11}E_{49}(1000A_{60}) - 1.809223.
$$

However, the value of $_{11}E_{49}$ cannot be obtained from the Standard Ultimate Life Table directly. If you proceed like this,

$$
{}_{11}E_{49} = \frac{1}{1.05^{11}} \frac{96634.1}{98684.9} = 0.572529 \quad \text{or} \quad {}_{11}E_{49} = vp_{49} {}_{10}E_{50} = \frac{0.9989}{1.05} \times 0.60182 = 0.572531.
$$

Also, $1000A_{49} = 181.14$ and $1000A_{60} = 290.28$, and hence

$$
_{9}V = 181.14 - 0.572529(290.28) - 1.809223 = 14.94631 - 1.809223 = 13.13708.
$$

**Gross premium reserve**:

$$
{}_{10}V^{g} = 1000A_{50:\overline{101}}^{1} + 5\bar{a}_{50:\overline{101}} = 14.61 + 5(8.0550) = 54.885.
$$

Then by the recursion relation for gross premium reserve,

$$
(_{9}V^{g} + 0.91G - 5)(1.05) = 1000q_{49} + {}_{10}V^{g}p_{49},
$$

where $G = 11.8177$. This gives $_{9}V^{g} = 47.50743$.

Alternatively,

$$
\begin{aligned}
_{9}V^{g} &amp;= 1000A_{49:\overline{111}}^{1} + 5\bar{a}_{49:\overline{111}} - 0.91G \\
&amp;= 14.94631 + 5(17.1960 - 0.572529 \times 14.9041) - 0.91 \times 11.8177 = 47.50743.
\end{aligned}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 372 -->

7.6 Solutions to Exercise 7
359

11. (a)
$$
\begin{aligned}
A_{60:\overline{3}\overline{1}}^{1} &amp;= \frac{0.11}{1.06} + \frac{0.89 \times 0.12}{1.06^{2}} + \frac{0.89 \times 0.88 \times 0.2}{1.06^{3}} = 0.3303432, \\
{}_{3}E_{60} &amp;= \frac{0.89 \times 0.88 \times 0.8}{1.06^{3}} = 0.5260719, \\
G &amp;= \frac{10000{}_{3}E_{60} + 50000A_{60:\overline{3}\overline{1}}^{1}}{0.7} = 31111.255.
\end{aligned}
$$

(b) Using a linear interpolation with $l_{60} = 1000$,

|  x | l_{x} | x | l_{x} | x | l_{x}  |
| --- | --- | --- | --- | --- | --- |
|  60 | 1000 | 62 | 783.2 | 64 | 451.1232  |
|  60.25 | 972.5 | 62.25 | 744.04 |  |   |
|  61 | 890 | 63 | 626.56 |  |   |
|  61.25 | 863.3 | 63.25 | 582.7008 |  |   |

$$
\begin{aligned}
d_{60.25} &amp;= 972.5 - 863.3 = 109.2, \\
d_{61.25} &amp;= 863.3 - 744.04 = 119.26, \\
d_{62.25} &amp;= 744.04 - 582.7008 = 161.3392, \\
A_{60.25:\overline{3}\overline{1}}^{1} &amp;= \frac{1}{972.5} \left( \frac{109.2}{1.06} + \frac{119.26}{1.06^{2}} + \frac{161.3392}{1.06^{3}} \right) = 0.3543685, \\
{}_{3}E_{60.25} &amp;= \frac{1}{1.06^{3}} \frac{582.7008}{972.5} = 0.50308157, \\
G &amp;= \frac{10000{}_{3}E_{60.25} + 50000A_{60.25:\overline{3}\overline{1}}^{1}}{0.7} = 32498.91.
\end{aligned}
$$

(c) $\operatorname{Pr}(\text{benefit} > 20000) = \operatorname{Pr}(\text{death benefit is paid out}) = {}_3q_{60.25} = 1 - 582.7008 / 972.5 = 0.4008$

(d) $q_{62.25} = 1 - 582.7008 / 744.04 = 1 - 0.783158 = 0.216842$

$$
{}_2V^g = 10000vp_{62.25} + 50000vq_{62.25} = 10000v + 40000vq_{62.25} = 17616.68
$$

12. Let the expense premium be $P^e = G - P$, where $P$ is the net annual premium. The expense reserve at time 3 is 0. By using the recursion relation for expense reserve,

$$
(-16.10 + P^e - 0.07G - 5)(1 + i) = 0,
$$

giving $P^e = 45.1002$. As a result, $P = G - P^e = 342.86 - 45.1 = 297.76$, which is (C).

13. The level expense premium is $P^e = 402.32 - 323.12 = 79.2$. The expense reserve at time 0 is 0. By using the recursion relation for expense reserve,

$$
(P^e - 0.3G - 8)(1 + i) = q_x \times 0 + p_x \times {}_1V^e.
$$

This gives ${}_1V^e = 1.1(79.2 - 128.696) / 0.875 = -62.224$, which is closest to (C).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 373 -->

360 Chapter 7 Insurance Models Including Expenses

14. (a) Let $G$ be the gross premium. By the equivalence principle,

$$
G \bar {a} _ {x} = S \bar {A} _ {x} + c G \bar {a} _ {x},
$$

and we have $G = \frac{S\bar{A}_x}{(1 - e)\bar{a}_x}$. The net premium is $P = \frac{S\bar{A}_x}{\bar{a}_x}$.

The means the expense premium is $G - P = \frac{e}{1 - e} \frac{S \bar{A}_x}{\bar{a}_x}$.

The time-$t$ expense reserve is

$$
{ } _ { t } V ^ { e } = e G \bar { a } _ { x + t } - \frac { e } { 1 - e } \frac { S \bar { A } _ { x } } { \bar { a } _ { x } } \bar { a } _ { x + t } = \frac { e S \bar { A } _ { x } } { ( 1 - e ) \bar { a } _ { x } } \bar { a } _ { x + t } - \frac { e } { 1 - e } \frac { S \bar { A } _ { x } } { \bar { a } _ { x } } \bar { a } _ { x + t } = 0 .
$$

(b) The expense reserve is the expected present value of future expenses minus the expected present value of future expense premium $P^{e} = G - \pi$. As there are initial expenses as well as renewal expenses allowed in the gross premium, the expense premium would be greater than the value computed in (a) (i.e. $P^{e}$ in (b) $> P^{e}$ in (a)).

Since the policy in (b) and the policy in (a) has the same expected present value of future expenses, and the expense reserve in (a) is zero, the expense reserve in (b) must be less than zero.

Note: Actually it is not hard to mathematically show the result. Here is the proof: By the equivalence principle,

$$
G \bar {a} _ {x} = S \bar {A} _ {x} + e G \bar {a} _ {x} + f G.
$$

The gross premium becomes $\frac{S \bar{A}_x}{(1 - e) \bar{a}_x - f}$, and the expense premium becomes

$$
\frac {S \bar {A} _ {x}}{(1 - e) \bar {a} _ {x} - f} - \frac {S \bar {A} _ {x}}{\bar {a} _ {x}} = \frac {S \bar {A} _ {x}}{\bar {a} _ {x}} \frac {e \bar {a} _ {x} + f}{(1 - e) \bar {a} _ {x} - f}.
$$

The time-$t$ expense reserve is

$$
\begin{aligned}
e G \bar {a} _ {x + t} - \frac {S \bar {A} _ {x}}{\bar {a} _ {x}} \frac {e \bar {a} _ {x} + f}{(1 - e) \bar {a} _ {x} - f} \bar {a} _ {x + t} &amp;= e \frac {S \bar {A} _ {x}}{(1 - e) \bar {a} _ {x} - f} \bar {a} _ {x + t} - \frac {S \bar {A} _ {x}}{\bar {a} _ {x}} \frac {e \bar {a} _ {x} + f}{(1 - e) \bar {a} _ {x} - f} \bar {a} _ {x + t} \\
&amp;= \frac {S \bar {A} _ {x}}{(1 - e) \bar {a} _ {x} - f} \bar {a} _ {x + t} \left[ e - \frac {e \bar {a} _ {x} + f}{\bar {a} _ {x}} \right] \\
&amp;= - \frac {f}{\bar {a} _ {x}} \frac {S \bar {A} _ {x}}{(1 - e) \bar {a} _ {x} - f} \bar {a} _ {x + t}
\end{aligned}
$$

which is less than zero when $f$ is non-zero.

15. The time-2 FPT reserve is simply the time-1 reserve of a fully discrete insurance, with the age shifted to 46 and the term shortened to 19 years: $_{2}V^{FPT} = 1 - \frac{\bar{a}_{47}:\overline{18}}{\bar{a}_{46}:\overline{19}}$.

By the recursion relation for life annuity, $\bar{a}_{46:\overline{19}} = 1 + \frac{1 - 0.00424}{1.06} \times 10.918 = 11.256328$.

Hence, $_{2}V^{FPT} = 1 - \frac{10.918}{11.256328} = 0.03006$, which is closest to (E).

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 374 -->

7.6 Solutions to Exercise 7
361

16. The time-2 FPT reserve is simply the time-1 reserve of a fully discrete insurance, with the age shifted to 51. Since the payment period is infinite, there is no need to shorten it:

$$
{}_2V^{FPT} = 1 - \frac{\bar{a}_{52}}{\bar{a}_{51}}.
$$

By statement (iii), $A_{51:\overline{1}]}^{1} = vq_{51} = 0.00606$, and hence $q_{51} = 0.00606 \times 1.06 = 0.0064236$.

By the recursion relation for life annuity,

$$
\bar{a}_{51} = 1 + \frac{0.9935764}{1.06} \times 12.88785 = 13.080249.
$$

Finally, ${}_2V^{FPT} = 1 - \frac{12.88785}{13.080249} = 0.01471$. So the answer is closest to (C).

17. We find $\bar{a}_{55} = (1 - 0.305)/0.05 \times 1.05 = 14.595$ and similarly, $\bar{a}_{65} = 11.76$. Then by the recursion relation for life annuity,

$$
\bar{a}_{56} = \frac{\bar{a}_{55} - 1}{vp_{55}} = \frac{1.05 \times 13.595}{1 - 0.0065} = 14.3681.
$$

Then

$$
\begin{aligned}
{}_{10}V - {}_{10}V^{FPT} &amp;= 1000 \left(1 - \frac{\bar{a}_{65}}{\bar{a}_{55}}\right) - 1000 \left(1 - \frac{\bar{a}_{65}}{\bar{a}_{56}}\right) \\
&amp;= 1000 \times 11.76 \left(\frac{1}{14.3681} - \frac{1}{14.595}\right) = 12.722.
\end{aligned}
$$

18. (a) By the equivalence principle,

$$
G\bar{a}_{40} = 100000A_{40} + 0.4G + 0.1G\bar{a}_{40} \quad \Longrightarrow \quad G = \frac{100000A_{40}}{0.9\bar{a}_{40} - 0.4}.
$$

From the Illustrative Life Table, $1000A_{40} = 161.32$, $\bar{a}_{40} = 14.8166$, giving $G = 1247.165$.

(b) The loss at issue random variable for a single policy is

$$
\begin{aligned}
{}_0L &amp;= 100000v^{K_{40}+1} + 0.4G + 0.1G\bar{a}_{\overline{K_{40}+1}} - G\bar{a}_{\overline{K_{40}+1}} \\
&amp;= 100000v^{K_{40}+1} + 0.4G - 0.9G\bar{a}_{\overline{K_{40}+1}} \\
&amp;= \left(100000 + \frac{0.9G}{0.06/1.06}\right)v^{K_{40}+1} + 0.4G - \frac{0.9G}{0.06/1.06}
\end{aligned}
$$

$$
\mathrm{E}({}_0L) = 16132 + 0.4G - 0.9 \times 14.8166G = 16132 - 12.93494G
$$

$$
\mathrm{SD}({}_0L) = \left(100000 + \frac{0.9G}{0.06/1.06}\right) \sqrt{0.04863 - 0.16132^2} = 0.1503524(100000 + 15.9G)
$$

Let $L$ be the aggregate loss for 100 such policies. Assuming independence,

$$
\begin{aligned}
\mathrm{E}(L) &amp;= 100(16132 - 12.93494G) \\
\mathrm{SD}(L) &amp;= 10 \times 0.1503524(100000 + 15.9G) = 1.503524(100000 + 15.9G)
\end{aligned}
$$

The $95^{\text{th}}$ percentile of $L$ is $\mathrm{E}(L) + 1.645\mathrm{SD}(L)$. We want

$$
\begin{aligned}
\mathrm{E}(L) + 1.645\mathrm{SD}(L) &amp;\approx 0 \\
16132 - 12.93494G + 1.645 \times 1.503524(1000 + 0.159G) &amp;\approx 0 \\
G &amp;\approx 18605.29698 / 12.5416858 = 1483.477
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 375 -->

362 Chapter 7 Insurance Models Including Expenses

(c) $_{10}V^{g} = 100000A_{50} - 0.9\times 1483.477\bar{a}_{50} = 100(249.05) - 0.9\times 1483.477\times 13.2668 = 7192.11$

(d) $_{10}V^{FPT} = _{9}V$ for a policy on (41)

$$
= 100000 \left(1 - \frac{\bar{a}_{50}}{\bar{a}_{41}}\right) = 100000 \left(1 - \frac{13.2668}{14.6864}\right) = 9666.086
$$

(e) The annual gross premium is determined from the equivalence principle, and this principle, unlike the portfolio percentile premium, is not affected by the number of policies sold. By selling more policies, the portfolio percentile premium would decrease, but there is a limit of diversification. The minimum premium that can be obtained by diversification in the portfolio percentile premium principle is the same as the gross premium, which is 1247. Hence, it is impossible to obtain a premium of 1200.

19. By the equivalence principle, $\alpha \bar{a}_{x:\overline{h}} + \beta (\bar{a}_{x:\overline{n}} - \bar{a}_{x:\overline{h}}) = P\bar{a}_{x:\overline{n}}$. Subtracting both sides of the equation by $P\bar{a}_{x:\overline{h}}$, we get

$$
(\alpha - P) \bar{a}_{x:\overline{h}} + \beta (\bar{a}_{x:\overline{n}} - \bar{a}_{x:\overline{h}}) = P (\bar{a}_{x:\overline{n}} - \bar{a}_{x:\overline{h}})
$$

$$
(P - \alpha) \bar{a}_{x:\overline{h}} = (\beta - P) (\bar{a}_{x:\overline{n}} - \bar{a}_{x:\overline{h}})
$$

$$
\frac{\beta - P}{P - \alpha} = \frac{\bar{a}_{x:\overline{h}}}{\bar{a}_{x:\overline{n}} - \bar{a}_{x:\overline{h}}} = \frac{\bar{a}_{x:\overline{n}}}{\bar{a}_{x:\overline{n}} - \bar{a}_{x:\overline{h}}} - 1 = \frac{\bar{a}_{x:\overline{n}}}{h E_{x} \bar{a}_{x+h:\overline{n-h}}} - 1
$$

20. The net premium reserve is given by $_{10}V = 1000\left(1 - \frac{\bar{a}_{60}}{\bar{a}_{50}}\right)$. On solving, we get $\bar{a}_{60} = 14.90325$. By the equivalence principle,

$$
1.711 + \beta \times 16.0245 = 11.12 \times 17.0245
$$

and hence $\beta = 11.70716$. The modified reserve is

$$
_{10}V^{\mathrm{mod}} = _{10}V - (\beta - 1000P_{50}) \bar{a}_{60} = 124.6 - 0.58716 \times 14.90325 = 115.85.
$$

21. (a) By the equivalence principle,

$$
\int_{0}^{h} v^{t} \alpha(t)_{t} p_{x} \, dt + \beta_{h} E_{x} \bar{a}_{x+h:\overline{n-h}} = S \bar{A}_{x:\overline{n}}
$$

$$
\frac{\beta}{h} (\bar{I} \bar{a})_{x:\overline{h}} + \beta_{h} E_{x} \bar{a}_{x+h:\overline{n-h}} = S \bar{A}_{x:\overline{n}}
$$

$$
\beta = \frac{S h \bar{A}_{x:\overline{n}}}{(\bar{I} \bar{a})_{x:\overline{h}} + h_{h} E_{x} \bar{a}_{x+h:\overline{n-h}}}
$$

(b) $_{t}V^{\mathrm{mod}} = S \bar{A}_{x+t:\overline{n-t}} - \frac{\beta}{h} [t \bar{a}_{x+t:\overline{h-t}} + (\bar{I} \bar{a})_{x+t:\overline{h-t}}] - \beta_{h-t} E_{x+t} \bar{a}_{x+h:\overline{n-h}}.$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 376 -->

7.6 Solutions to Exercise 7
363

22. The first year valuation premium is $\alpha = 1000vq_{40} = 1000 \times 0.000527 / 1.05 = 0.527 / 1.05$.

The net level premium is $1000P_{40} = \frac{1000A_{40}}{\bar{a}_{40}} = \frac{1000 \times 0.12106}{18.4578} = 6.558745$.

Also, $\bar{a}_{40:\overline{50}} = 12.9935$.

By $\alpha + \beta (\bar{a}_{40:\overline{50}} - 1) = P\bar{a}_{40:\overline{50}}$, we get $\beta = 7.063755$.

$$
\bar{a}_{55:\overline{5}} = 16.0599 - 0.77382 \times 14.9041 = 4.526809
$$

$$
_{5|\bar{a}_{55}} = 16.0599 - 4.526809 = 11.53309
$$

Finally,

$$
\begin{aligned}
_{15}V^{\mathrm{mod}} &amp;= 1000A_{55} - \beta\bar{a}_{55:\overline{5}} - 1000P_{40} \quad _{5|\bar{a}_{55}} \\
&amp;= 235.24 - 7.063755 \times 4.526809 - 6.558745 \times 11.53309 = 127.6211.
\end{aligned}
$$

23. (a) It is easy to verify that $_{1}p_{x} = 1 - \frac{t}{110 - x}$.

Then $\bar{A}_x = \int_0^{110 - x} e^{-\delta t} \frac{1}{110 - x} \, \mathrm{d}t = \frac{1 - e^{-\delta(110 - x)}}{\delta(110 - x)}$ so that

$$
\bar{A}_{35} = \frac{1 - 1.05^{-75}}{(\ln 1.05) \times 75} = 0.266242,
$$

$$
\bar{a}_{35} = \frac{1 - \bar{A}_{35}}{\ln 1.05} = 15.039060.
$$

By the equivalence principle, $G\bar{a}_{35} = 1000\bar{A}_{35} + 0.2G$, and hence

$$
G = \frac{266.242}{15.039060 - 0.2} = 17.94196.
$$

(b) We calculate the values of the insurance and annuity functions at age 55, under the reserve basis:

$$
\bar{A}_{55} = \frac{1 - 1.06^{-(100 - 55)}}{(\ln 1.06) \times (100 - 55)} = 0.3536668,
$$

$$
\bar{a}_{55} = \frac{1 - \bar{A}_{55}}{\ln 1.06} = 11.092249.
$$

The reserve at time 20 is $_{20}V^g = 1030\bar{A}_{55} - G\bar{a}_{55} = 165.26012$.

24. The premium basis is $\mu_x = 0.15$ and $i = 0.06$. So, the premium is rate is $1000\mu = 150$.

Under the reserve basis, mortality follows the Illustrative Life Table and the interest rate is the same. This means $A_{80} = 0.66575$,

$$
\bar{A}_{80} = \frac{i}{\delta} A_{80} = \frac{0.06}{\ln 1.06} \times 0.66575 = 0.6855285,
$$

$$
\bar{a}_{80} = \frac{1 - \bar{A}_{80}}{\delta} = 5.39690.
$$

So, $_{0}V = 685.5285 - 150(5.39690) = -124.006$. The correct answer is (A).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 377 -->

364 Chapter 7 Insurance Models Including Expenses

25. The annual premium, under the premium basis, is

$$
1000P_{60} = \frac{1000dA_{60}}{1 - A_{60}} = \frac{369.33}{1 - 0.36933} \times \frac{0.06}{1.06} = 33.14804.
$$

The expected mortality rate for the particular insured is 0.1376. By the recursion relation for life insurance, under the correct basis for this insured,

$$
A_{60} = vq_{60} + vp_{60}A_{61} = \frac{1}{1.06}(0.1376 + 0.8624 \times 0.383) = 0.4414143.
$$

Then $\bar{a}_{60} = \frac{1 - A_{60}}{d} = \frac{1 - 0.4414143}{0.06} \times 1.06 = 9.868347$. So, under the basis for this insured,

$$
{ }_{0}V = 441.4143 - 33.14804 \times 9.868347 = 114.288,
$$

which is closest to (D).

26. Assume that the annuity rate is 1 per annum. Under the premium basis, the net single premium is $\bar{a}_x = \frac{1}{\mu + \delta} = 20$. Under the revised mortality assumption,

$$
\bar{a}_x = \bar{a}_{x:\overline{10|}} + {}_{10}E_x\bar{a}_{x+10} = \frac{1}{0.05}(1 - e^{-0.5}) + e^{-0.5}\frac{1}{0.04} = 23.03265.
$$

So, the expected loss is $\frac{23.03265 - 20}{20} = 15.16\%$, which is closest to (C).

27. Under the premium basis, $_{k|q_{40}} = 0.02$, $k = 0,1,\ldots,49$. Notice that $\sum_{k=0}^{49} {}_{k|q_{40}} = 1$, and this means that the life must be dead after 50 years. With a constant deferred probability of death, it is easier to compute discrete insurance functions. So we start with

$$
A_{40} = \sum_{k=0}^{49} v^{k+1}_{k|q_{40}} = 0.02a_{\overline{50|}} = 0.02 \times \frac{1 - 0.95^{50}}{0.05/0.95} = 0.350761,
$$

and then $1000P_{40} = \frac{1000dA_{40}}{1 - A_{40}} = 27.0132$. Under the reserve basis at time 10, $_{k|q_{50}} = 0.04$, $k = 0,1,\ldots,24$. The life must be dead after 25 years. To this end,

$$
A_{50} = 0.04\bar{a}_{\overline{25|}} = 0.04 \times \frac{1 - 0.95^{25}}{0.05/0.95} = 0.549184,
$$

$$
\bar{a}_{50} = \frac{1 - 0.549184}{0.05} = 9.01632.
$$

Finally, $_{10}V = 549.184 - 27.0132(9.01632) = 305.62$. So, the correct answer is (E).

![img-7.jpeg](_assets/Chapter 7 Insurance Models Including Expenses/p377-i0-img-7.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
FAM-L Study Manual 2022
