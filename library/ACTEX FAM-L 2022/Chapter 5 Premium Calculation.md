<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 5 Premium Calculation -->



<!-- page 226 -->

# Chapter 5

# Premium Calculation

## Objectives

1. To calculate net premium
2. To define the loss-at-issue random variable for traditional policies
3. To calculate percentile premium and variance of the loss at issue

In this chapter we study the pricing of simple insurance policies. Everything you learnt in the previous chapters will be put into use.

## 5.1 Traditional Insurance Policies

An insurance policy is a contractual agreement between two parties: the policyholder and the insurer. For simple life insurance policies, for a stipulated payment called the premium, the insurer agrees to pay to the policyholder (or his / her designated beneficiary) a defined benefit (or a series of defined benefits) upon the occurrence of a specific event.

![img-0.jpeg](_assets/Chapter 5 Premium Calculation/p226-i0-img-0.jpeg)

## Premiums

Two types of premium pattern are quite frequently seen in practice. The first type is a single premium: the policyholder pays a single lump sum when the insurance policy is issued. The second type is a regular series of premiums (say annually, or quarterly, or monthly). Monthly premiums are more common than other premium patterns as policyholders usually receive their salaries on a monthly basis. Very often, the series of payments are level. Increasing and decreasing payment patterns are possible but uncommon. Sometimes, the regular payments are made for life: the policyholder has to make payments until death. There can also be a premium paying term because no policyholder would like to pay premiums after retirement. So, a life insurance to (40) may have a premium paying term of 25 years.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 227 -->

214 Chapter 5 Premium Calculation

If the premium is only used to secure the benefits but not the various expenses incurred by the insurer, the premium is referred to as a net premium (or risk premium and mathematical premium). A premium which allows explicitly for expenses is called gross premium, office premium or contract premium.

## Benefits

Many kinds of different benefits exist. One can purchase a whole life insurance that pays a defined amount at the moment of death. One can also purchase a term life insurance that ends when the policyholder retires. Apart from these traditional insurance policies, there are other policies such as disability insurance, last survivor insurance and universal life insurance, just like there are plain vanilla calls and puts and also exotic options. Actuaries are as creative as investment bankers!

The following terminology is used to indicate the frequency of premium and benefit:

|  Plan | Premium | Death benefit  |
| --- | --- | --- |
|  Fully discrete | At the start of each year* | At the end of the year* of death  |
|  Fully continuous | Continuously | At the moment of death  |
|  Semi-continuous | At the start of each year* | At the moment of death  |

* can be replaced by month, quarter etc.

A special policy is an insurance that has either non-level benefits or non-level premiums, or both. In FAM-L, if a policy is not defined as “special”, then premiums and benefits are level unless otherwise stated.

You need to know three methods to calculate premium:

1. The equivalence principle
2. The percentile premium principle
3. Return on premium

In this chapter we are going to discuss the basic ideas of 1. and 2. 3. is discussed in Exam A-LTAM.

## 5.2 Net Premium and the Equivalence Principle

Under the equivalence principle, the premium is set such that

$$
\text{APV}, \text{ at time 0}, \text{ of future benefits} = \text{APV}, \text{ at time 0}, \text{ of premiums}.
$$

Premiums determined from this principle are called net premiums or benefit premiums. (Prior to 2014, the SOA used benefit premiums, and hence you would see questions on benefit premiums in some past paper questions.) In this section, we study the calculation of net premiums for standard policies.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 228 -->

5.2 Net Premium and the Equivalence Principle
215

# Net Premiums for Standard Fully Discrete Insurance Policies

(1) **Fully discrete $n$-year endowment insurance of 1** (very IMPORTANT!)

For this policy, the death benefit and survival benefit are 1. The premium is denoted by $P_{x:\overline{n}|}$.

Death benefit:
Survival benefit:
![img-1.jpeg](_assets/Chapter 5 Premium Calculation/p228-i0-img-1.jpeg)

Net premium:
The APV of future benefit is $A_{x:\overline{n}|}$, while the APV of future net premiums is $P_{x:\overline{n}|}\bar{a}_{x:\overline{n}|}$. By the equivalence principle, $A_{x:\overline{n}|} = P_{x:\overline{n}|}\bar{a}_{x:\overline{n}|}$ and hence the premium is

$$
P_{x:\overline{n}|} = \frac{A_{x:\overline{n}|}}{\bar{a}_{x:\overline{n}|}}.
$$

If the policy has a benefit of $S$ dollars, then the level net premium would be $SP_{x:\overline{n}|}$.

By using the formula $A_{x:\overline{n}|} = 1 - d\bar{a}_{x:\overline{n}|}$, $P_{x:\overline{n}|}$ can be expressed purely in terms of $A_{x:\overline{n}|}$ or $\bar{a}_{x:\overline{n}|}$:

## The Net Premium for a Fully Discrete $n$-year Endowment of 1

$$
P_{x:\overline{n}|} = \frac{dA_{x:\overline{n}|}}{1 - A_{x:\overline{n}|}} = \frac{1}{\bar{a}_{x:\overline{n}|}} - d
$$

This shortcut is extremely useful if you have only $A_{x:\overline{n}|}$ or $\bar{a}_{x:\overline{n}|}$ (which is frequently the case in SOA exams) or if you want to back out $A_{x:\overline{n}|}$ or $\bar{a}_{x:\overline{n}|}$ from $P_{x:\overline{n}|}$.

Sometimes the premium payment period is shorter than the term of the insurance policy:

## Example 5.1.

Consider an $m$-payment year $n$-year endowment insurance of 1 (where $m \leq n$). The standard actuarial notation for the net premium is ${}_mP_{x:\overline{n}|}$. The following is the cash flow diagram:

Death benefit:
Survival benefit:
![img-2.jpeg](_assets/Chapter 5 Premium Calculation/p228-i1-img-2.jpeg)

Net premium:
![img-3.jpeg](_assets/Chapter 5 Premium Calculation/p228-i2-img-3.jpeg)

Express ${}_mP_{x:\overline{n}|}$ in terms of insurance and annuity symbols.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 229 -->

216 Chapter 5 Premium Calculation

**Solution:** The APV of future benefit is $A_{x:\overline{n}}$; while the APV of future net premiums is ${}_mP_{x:\overline{n}}\bar{a}_{x:\overline{m}}$. So,

$$
{}_mP_{x:\overline{n}} = \frac{A_{x:\overline{n}}}{\bar{a}_{x:\overline{m}}}.
$$

Using $\bar{a}_{x:\overline{m}} = \frac{1 - A_{x:\overline{m}}}{d}$ or $A_{x:\overline{n}} = 1 - d\bar{a}_{x:\overline{n}}$, we have

$$
{}_mP_{x:\overline{n}} = \frac{dA_{x:\overline{n}}}{1 - A_{x:\overline{m}}} = \frac{1}{\bar{a}_{x:\overline{m}}} - \frac{d\bar{a}_{x:\overline{n}}}{\bar{a}_{x:\overline{m}}}
$$

☐

(2) $m$-payment year $n$-year term insurance of 1 ($m \leq n$)

For this policy, the death benefit is 1. There is no survival benefit. Net premiums of ${}_mP_{x:\overline{n}}^1$ are payable for at most $m$ years.

Death benefit:
![img-4.jpeg](_assets/Chapter 5 Premium Calculation/p229-i0-img-4.jpeg)

Net premium:
![img-5.jpeg](_assets/Chapter 5 Premium Calculation/p229-i1-img-5.jpeg)

The APV of future benefit is $A_{x:\overline{n}}^{1}$, while the APV of future net premiums is ${}_mP_{x:\overline{n}}^{1}\bar{a}_{x:\overline{m}}$. By the equivalence principle, $A_{x:\overline{n}}^{1} = {}_mP_{x:\overline{n}}^{1}\bar{a}_{x:\overline{m}}$ and hence the premium is

$$
{}_mP_{x:\overline{n}}^{1} = \frac{A_{x:\overline{n}}^{1}}{\bar{a}_{x:\overline{m}}}.
$$

There are two important variants for this policy. Firstly, if the premium payment period equals the term of the policy (that is, $m = n$), then the pre-subscript $m$ is dropped and hence

$$
P_{x:\overline{n}}^{1} = \frac{A_{x:\overline{n}}^{1}}{\bar{a}_{x:\overline{n}}}.
$$

Furthermore, by letting $n$ tend to infinity, one obtains a fully discrete whole life insurance of 1 on $(x)$:

$$
P_{x} = \frac{A_{x}}{\bar{a}_{x}}.
$$

It is easy to see that

$$
P_{x} - \frac{A_{x}}{\bar{a}_{x}} = \frac{dA_{x}}{1 - A_{x}} = \frac{1}{\bar{a}_{x}} \quad d.
$$

(3) $m$-payment year $n$-year pure endowment insurance of 1 ($m \leq n$)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 230 -->

5.2 Net Premium and the Equivalence Principle
217

For this policy, the survival benefit is 1. There is no death benefit. The premium payment period and the term of the policy can differ:

Survival benefit:
![img-6.jpeg](_assets/Chapter 5 Premium Calculation/p230-i0-img-6.jpeg)

Net premium:
$$
\boxed{\begin{array}{c c c c c} &amp; P &amp; 1 \\ m &amp; P &amp; 1 \\ x &amp; \text{at} &amp; &amp; \text{at} &amp; P \\ &amp; &amp; &amp; &amp; \text{at} \end{array}}
$$

The premium for this policy is $mP_{x:\overline{\mathfrak{n}}}] = \frac{A_{x:\overline{\mathfrak{n}}}]}{\bar{a}_{x:\overline{\mathfrak{n}}}]}$.

Again, if $m = n$, the pre-subscript can be dropped and hence $P_{x:\overline{\mathfrak{n}}}] = \frac{A_{x:\overline{\mathfrak{n}}}]}{\bar{a}_{x:\overline{\mathfrak{n}}}]}$.

Since $A_{x:\overline{\mathfrak{n}}} = A_{x:\overline{\mathfrak{n}}}^{1} + A_{x:\overline{\mathfrak{n}}}^{1}$, we get

**Relation between Premiums of Term, Pure Endowment and Endowment Insurance**

$$
mP_{x:\overline{\mathfrak{n}}} = mP_{x:\overline{\mathfrak{n}}}^{1} + mP_{x:\overline{\mathfrak{n}}}^{1}.
$$

Of course the following also holds:

$$
P_{x:\overline{\mathfrak{n}}} = P_{x:\overline{\mathfrak{n}}}^{1} + P_{x:\overline{\mathfrak{n}}}^{1}.
$$

**Example 5.2.**

(a) Suppose that $\mu_x = x$ for all $x$. Calculate $P_{x:\overline{\mathfrak{n}}}^1$.

(b) Suppose that $l_x = \omega - x$ for $0 \leq x \leq \omega$. Calculate $P_{x:\overline{\mathfrak{n}}}^1$ for $n \leq \omega - x$.

**Solution:**

(a) $\bar{a}_{x:\overline{\mathfrak{n}}} = \sum_{k=0}^{n-1} v_k^k p_x = \sum_{k=0}^{n-1} v^k e^{-\mu k} = \frac{1 - v^n e^{-\mu n}}{1 - v e^{-\mu}}$

$$
A_{x:\overline{\mathfrak{n}}}^1 = \sum_{k=0}^{n-1} v^{k+1} k! q_x = v \sum_{k=0}^{n-1} v^k e^{-\mu k} (1 - e^{-\mu}) = v (1 - e^{-\mu}) \frac{1 - v^n e^{-\mu n}}{1 - v e^{-\mu}}
$$

Thus $P_{x:\overline{\mathfrak{n}}}^1 = v(1 - e^{-\mu}) = v q_x$.

(b) $A_{x:\overline{\mathfrak{n}}}^1 = \frac{a_{\overline{\mathfrak{n}}}}{\omega - x} = \frac{1}{\omega - x} \cdot \frac{1 - v^n}{i}, \quad {}_nE_x = v^n {}_np_x = v^n \left(1 - \frac{n}{\omega - x}\right)$

$$
\bar{a}_{x:\overline{\mathfrak{n}}} = \frac{1 - A_{x:\overline{\mathfrak{n}}}}{d} = \frac{1 - \frac{1 - v^n}{i(\omega - x)} - v^n \left(1 - \frac{n}{\omega - x}\right)}{d}
$$

So, $P_{x:\overline{\mathfrak{n}}}^1 = \frac{\frac{d}{\omega - x} \cdot \frac{1 - v^n}{i}}{1 - \frac{1 - v^n}{i(\omega - x)} - v^n \left(1 - \frac{n}{\omega - x}\right)} = \frac{v(1 - v^n)}{\omega - x - (1 - v^n) / i - v^n (\omega - x - n)}$.

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 231 -->

218 Chapter 5 Premium Calculation

What does the example above tell you? It does not say that you should memorize the various formulas above (and we suggest you do not!). Actually, for fully discrete insurance,

1. For a constant force of mortality:
Both term insurance (and also pure endowment) and annuity can be found easily. Then you can calculate $P$ by using the rule “big $A$ over small $a$”. For endowment insurance, you can also get $P$ by using only big $A$ (or only small $a$) and the shortcut formula.

2. For de Moivre’s law:
While it is easy to obtain term insurance (and also endowment), it is not easy to calculate annuity directly. A better strategy is calculate $A_{x:\overline{m}}$ and then $\bar{a}_{x:\overline{m}}$ using $A_{x:\overline{m}} = 1 - d\bar{a}_{x:\overline{m}}$.

## Net Premiums for Standard Fully Continuous Insurance Policies

The calculation of net premiums for fully continuous policies is essentially the same as that for fully discrete policies. We only change all $A$ to $\bar{A}$ and $\bar{a}$ to $\bar{a}$. The standard actuarial notation for a fully continuous premium is of the form $\bar{P}(\bar{A})$ or $\bar{P}(A)$. The bar above $P$ indicates that premiums are paid continuously. The $\bar{A}$ (or $A$) indicates the type of the benefit.

The following table summarizes the net premiums for various fully continuous policies:

|  Plan | Premium Formula  |
| --- | --- |
|  Whole life | $\bar{P}(\bar{A}_x) = \frac{\bar{A}_x}{\bar{a}_x}$  |
|  $n$-year term | $\bar{P}(\bar{A}_{x:\overline{m}}^1) = \frac{\bar{A}_{x:\overline{m}}^1}{\bar{a}_{x:\overline{m}}}$  |
|  $n$-year pure endowment | $\bar{P}(A_{x:\overline{m}}) = \frac{nE_x}{\bar{a}_{x:\overline{m}}}$  |
|  $n$-year endowment | $\bar{P}(\bar{A}_{x:\overline{m}}) = \frac{\bar{A}_{x:\overline{m}}}{\bar{a}_{x:\overline{m}}}$  |
|  $m$-payment whole life | $m\bar{P}(\bar{A}_x) = \frac{\bar{A}_x}{\bar{a}_{x:\overline{m}}}$  |
|  $m$-payment $n$-year term | $m\bar{P}(\bar{A}_{x:\overline{m}}^1) = \frac{\bar{A}_{x:\overline{m}}^1}{\bar{a}_{x:\overline{m}}}$  |
|  $m$-payment $n$-year endowment | $m\bar{P}(\bar{A}_{x:\overline{m}}) = \frac{\bar{A}_{x:\overline{m}}}{\bar{a}_{x:\overline{m}}}$  |

In the notation and terminology note for life contingencies exam, it is stated that you need not know the actuarial notation for the net premiums other than those for fully discrete policies. They would be defined within the text of the question. For notational convenience, we would continue to use them for this subsection.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 232 -->

5.2 Net Premium and the Equivalence Principle
219

Again there is a simple shortcut formula for premium of an $n$-year endowment insurance:

**The Net Premium for a Fully Continuous $n$-year Endowment of 1**

$$
\bar{P}(\bar{A}_{x:\overline{n}}) = \frac{\delta \bar{A}_{x:\overline{n}}}{1 - \bar{A}_{x:\overline{n}}} = \frac{1}{\bar{a}_{x:\overline{n}}} - \delta
$$

By letting $n$ tend to infinity, one gets $\bar{P}(\bar{A}_x) = \frac{\delta\bar{A}_x}{1 - \bar{A}_x} = \frac{1}{\bar{a}_x} - \delta$.

Again, for a constant force of mortality or a de Moivre's law, you can use the same strategy as in the discrete case to compute premiums. (In particular, you can verify that $\bar{P}(\bar{A}_{x:\overline{n}}^1) = \mu$ under a constant force of mortality.)

The next example illustrates the use of the Standard Ultimate Life Table.

**Example 5.3.**

Assume that mortality follows the Standard Ultimate Life Table, deaths are uniformly distributed hold over each year of age and $i = 0.05$. Calculate $\bar{P}(\bar{A}_{60:\overline{20}}^1)$ and $\bar{P}(\bar{A}_{60:\overline{20}})$.

**Solution:** From the Standard Ultimate Life Table, we have $A_{60:\overline{20}} = 0.41040$ and $_{20}E_{60} = 0.29508$. So,

$$
A_{60:\overline{20}}^1 = 0.41040 - 0.29508 = 0.11532.
$$

Under UDD,

$$
\bar{A}_{60:\overline{20}}^1 = \frac{i}{\delta} A_{60:\overline{20}}^1 = 1.02480 \times 0.11532 = 0.11818,
$$

$$
\bar{A}_{60:\overline{20}} = 0.11818 + 0.29508 = 0.41326, \quad \bar{a}_{60:\overline{20}} = \frac{1 - 0.41326}{\ln 1.05} = 12.02579.
$$

Therefore, $\bar{P}(\bar{A}_{60:\overline{20}}^1) = \frac{0.11818}{12.02579} = 0.00983$, and $\bar{P}(\bar{A}_{60:\overline{20}}^1) = \frac{0.41326}{12.02579} = 0.03436$.

**Example 5.4. [Modified from Course 3 2000 May #35]**

The distribution of Jack's future lifetime is a two-point mixture:

(i) With probability 0.60, Jack's future lifetime follows the Standard Ultimate Life Table, with deaths uniformly distributed over each year of age.

(ii) With probability 0.40, Jack's future lifetime follows a constant force of mortality $\mu = 0.02$.

A fully continuous whole life insurance of 1000 is issued on Jack at age 62. Calculate the net premium for this insurance at $i = 0.05$.

**Solution:** If mortality follows the Standard Ultimate Life Table (with UDD), then

$$
1000\bar{A}_{62} = \frac{i}{\delta} \times 1000A_{62} = 1.02480 \times 1000 \times 0.31495 = 322.7608.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 233 -->

220 Chapter 5 Premium Calculation

If mortality follows a constant force of mortality, then

$$
1000 \bar{A}_{62} = 1000 \frac{\mu}{\mu + \delta} = 1000 \times \frac{0.02}{0.02 + \ln 1.05} = 290.7392.
$$

For Jack, $1000 \bar{A}_{62} = 0.6 \times 322.7608 + 0.4 \times 290.7392 = 309.9522$. The net premium is

$$
1000 \bar{P}(\bar{A}_{62}) = \frac{1000 \delta \bar{A}_{62}}{1 - \bar{A}_{62}} = \frac{\ln 1.05 \times 309.9522}{1 - 0.3099522} = 21.91532.
$$

☐

## Net Premiums for Standard Semi-Continuous Insurance Policies and $m$-thly Payment Policies

In practice, life insurances are payable soon after death, while premiums are made monthly. To be more general, consider an $h$-payment year, $n$-year endowment policy of 1 on $(x)$, with premiums payable $m$ times each policy year during the premium paying period. Let ${}_hP^{(m)}(\bar{A}_{x:\overline{m}})$ be the amount of annual premium, so that the actual amount of each fractional premium is $\frac{{}_hP^{(m)}(\bar{A}_{x:\overline{m}})}{m}$. Then

1. The APV of future benefit is $\bar{A}_{x:\overline{m}}$.
2. The APV of future premiums is ${}_hP^{(m)}(\bar{A}_{x:\overline{m}})\bar{a}_{x:\overline{m}}^{(m)}$.

By the equivalence principle, ${}_hP^{(m)}(\bar{A}_{x:\overline{m}}) = \frac{\bar{A}_{x:\overline{m}}}{\bar{a}_{x:\overline{m}}^{(m)}}$.

**Example 5.5.** Suppose that mortality follows the Standard Ultimate Life Table. Calculate the level annual net premium payable in quarterly installments for a 5-payment year, 10-year endowment insurance of 5,000 on (50). The death benefit is payable at the end of the quarter of death. Assume that $i = 0.05$ and that the uniform distribution of death assumption holds over each year of age.

**Solution:** Under UDD,

$$
\begin{aligned}
A^{(4)\frac{1}{50:\overline{10}|}} &amp;= \frac{i}{i^{(4)}} A_{50:\overline{10}|}^{1} = 1.01856(0.61643 - 0.60182) = 0.0148812 \\
A^{(4)\frac{1}{50:\overline{10}|}} &amp;= A^{(4)\frac{1}{50:\overline{10}|}} + {}_{10}E_{50} = 0.0148812 + 0.60182 = 0.6167012 \\
\bar{a}_{50:\overline{5}|}^{(4)} &amp;= \alpha(4)\bar{a}_{50:\overline{5}|} - \beta(4)(1 - {}_{5}E_{50}) \\
&amp;= 1.000186(17.0245 - 0.77772 \times 16.0599) - 0.382717(1 - 0.77772) = 4.450168
\end{aligned}
$$

The annual premium is $5000 \times 0.6167012 / 4.450168 = 692.8966$.

This means that each quarterly premium is $692.8966 / 4 = 173.224$.

☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 234 -->

5.3 Net Premiums for Special Policies
221

# 5.3 Net Premiums for Special Policies

The equivalence principle can be easily applied to special policies. To fix ideas let's look at a general $n$-year fully discrete insurance on $(x)$ in which

1. Net premiums are payable annually at the beginning of each policy year, the payment to be made at time $j$ being $\pi_j$, $j = 0, 1, \ldots, n - 1$;
2. The death benefit is payable at the end of the policy year of death, the payment to be made if death occurs during the $j$th policy year is $b_j$, $j = 1, 2, \ldots, n$;
3. The survival benefit, payable at time $j$ if the policyholder survives to time $j$ is $S_j$. (Normally, survival benefits are payable only after the policy is paid up.)

![img-7.jpeg](_assets/Chapter 5 Premium Calculation/p234-i0-img-7.jpeg)

The APV of future benefit is $\sum_{j=0}^{n-1} b_{j+1} v^{j+1}_{j|} q_x + \sum_{j=1}^{n} S_j v^j_j p_x$.

The APV of future premiums is $\sum_{j=0}^{n-1} \pi_j v_j^j p_x$.

Under the equivalence principle, the premium pattern satisfies

$$
\sum_{j=0}^{n-1} b_{j+1} v^{j+1}_{j|} q_x + \sum_{j=1}^{n} S_j v^j_j p_x = \sum_{j=0}^{n-1} \pi_j v^j_j p_x.
$$

If the policy is fully continuous, with $b_t, S_t$ and $\pi_t$ being the death benefit, survival benefit, and premium rate at time $t$, then

$$
\int_{0}^{n} b_t v^t_t p_x \mu_{x+t} dt + \int_{0}^{n} S_t v^t_t p_x dt = \int_{0}^{n} \pi_t v^t_t p_x dt,
$$

If the policy is semi-continuous, then

$$
\int_{0}^{n} b_t v^t_t p_x \mu_{x+t} dt + \int_{0}^{n} S_t v^t_t p_x dt = \sum_{j=0}^{n-1} \pi_j v^j_j p_x.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 235 -->

222 Chapter 5 Premium Calculation

## Example 5.6. ☑ [Course 3 2001 Nov #39]

For a special 3-year deferred whole life annuity-due on $(x)$:

(i) $i = 0.04$

(ii) The first annual payment is 1000.

(iii) Payments in the following years increase by $4\%$ per year.

(iv) There is no death benefit during the three year deferral period.

(v) Level premiums are payable at the beginning of each of the first three years.

(vi) $e_x = 11.05$ is the curtate expectation of life for $(x)$.

(vii) $p_x = 0.99, p_x^2 = 0.98, p_x^3 = 0.97$

Calculate the net annual premium.

(A) 2625

(B) 2825

(C) 3025

(D) 3225

(E) 3425

## Solution:

Survival benefit:

![img-8.jpeg](_assets/Chapter 5 Premium Calculation/p235-i0-img-8.jpeg)

Net premium:

Let the net annual premium be $\pi$. The APV of premium incomes is

$$
\pi \bar{a}_{x:3} = \pi \left(1 + \frac{0.99}{1.04} + \frac{0.98}{1.04^2}\right) = 2.858\pi.
$$

The survival benefits form a deferred annuity with increasing payments. Its APV is

$$
\sum_{k=3}^{\infty} 1000(1.04)^{k-3} v_k^k p_x = \frac{1000}{1.04^3} \sum_{k=3}^{\infty} (1.04)^k \left(\frac{1}{1.04}\right)^k {}_k p_x = \frac{1000}{1.04^3} \sum_{k=3}^{\infty} {}_k p_x.
$$

The problem here is that we don't know ${}_k p_x$ for $k \geq 4$. However, statement (vi) says

$$
\sum_{k=1}^{\infty} {}_k p_x = 11.05.
$$

This gives $\sum_{k=3}^{\infty} {}_k p_x = 11.05 - 0.99 - 0.98 = 9.08$, and hence APV of future benefits $= 8072.087$.

By the equivalence principle,

$$
8072.087 = 2.858\pi,
$$

giving $\pi = 2824.4$, and hence the correct answer is (B).

☐

The following example features a participating policy that gives rise to geometrically increasing benefits. Further details on precipitating policies can be found in the last chapter.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 236 -->

5.3 Net Premiums for Special Policies
223

# Example 5.7.

Consider an $n$-year endowment insurance issued to a selected life aged $x$, with a basic sum insured of $S$. The death benefit is payable at the end of the year of death. Level net premiums of $P$ are payable annually in advance for a maximum of $n$ years.

The insurer allows for a compound reversionary bonus of $100r\%$ of the basic sum insured, vesting on each policy anniversary (including the last). For example, if death happens during the first year, then there is no any bonus and the death benefit payable at time 1 is $S$. If death does not happen during the first year, then at the end of the first year then sum insured becomes $(1 + r)S$. If death happens during the second year, the death benefit payable at time 2 is $(1 + r)S$. Similarly, if death happens during the $k^{\text{th}}$ year, the death benefit payable at time $k$ is $(1 + r)^{k-1}S$.

Calculate the level annual benefit for the policy. Assume that $r < i$.

## Solution:

Death benefit:
Survival benefit:
![img-9.jpeg](_assets/Chapter 5 Premium Calculation/p236-i0-img-9.jpeg)

Net premium:
If $K_{[x]} = k < n$, then there would be $k$ vesting of bonus, and the death benefit is $b_{k+1} = S(1 + r)^k$.

If $K_{[x]} \geq n$, then there would be $n$ vesting of bonus (at time points 1, 2, 3, ..., $n$), and the survival benefit that is payable at time $n$ is $S_n = S(1 + r)^n$.

So, the APV of future benefit is

$$
\sum_{k=0}^{n-1} b_{k+1} v^{k+1} _{k|q_{[x]}} + S_{n n} E_{[x]} = S \sum_{k=0}^{n-1} (1 + r)^{k} v^{k+1} _{k|q_{[x]}} + S (1 + r)^{n} v_{n} p_{[x]}.
$$

The trick to value the varying death benefit is to combine $(1 + r)$ and $v$. So we define a new interest rate $j$ such that $\frac{1}{1 + j} = \frac{1 + r}{1 + i}$ (or equivalently, $j = \frac{i - r}{1 + r}$). Then we obtain

$$
\sum_{k=0}^{n-1} (1 + r)^{k} v^{k+1} _{k|q_{[x]}} = \frac{1}{1 + r} \sum_{k=0}^{n-1} \frac{1}{(1 + j)^{k+1} ^{k|q_{[x]}}} = \frac{1}{1 + r} A_{[x]: \overline{n}j}^{1},
$$

and hence the annual premium is

$$
\pi = \frac{\frac{S}{1 + r} A_{[x]: \overline{n}j}^{1} + S \left(\frac{1 + r}{1 + i}\right)^{n} {}_{n}p_{[x]}}{\bar{a}_{[x]: \overline{n}j i}}.
$$

The following example illustrates arithmetically increasing benefits.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 237 -->

224 Chapter 5 Premium Calculation

## Example 5.8. [Course 3 2001 Nov #40]

For a special fully discrete 10-payment whole life insurance on (30) with level annual net premium $P$:

(i) The death benefit is equal to 1000 plus the refund, without interest, of the premiums paid.

(ii) $A_{30} = 0.102$

(iii) $_{10|A_{30}} = 0.088$

(iv) $(IA)_{\overline{30:\overline{10}|}} = 0.078$

(v) $\ddot{a}_{\overline{30:\overline{10}|}} = 7.747$

Calculate $P$.

(A) 14.9

(B) 15.0

(C) 15.1

(D) 15.2

(E) 15.3

**Solution:** If the person dies in $(k, k + 1]$, where $k = 0,1,2,\ldots,9$, then since the insured has only paid $k + 1$ premiums, the refund of premium would be $(k + 1)P$, payable at time $k + 1$.

However, if $k \geq 10$, then the insured would have paid 10 premiums, and the refund of premium would be $10P$, payable at time $k + 1$.

Basic death benefit:
|  1000 | 1000 | ... | 1000 | 1000 | 1000 | 1000 | ...  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  P | 2P | ... | 9P | 10P | 10P | 10P | ...  |

Refund of premiums:
|  0 | 1 | 2 | ... | 9 | 10 | 11 | 12  |
| --- | --- | --- | --- | --- | --- | --- | --- |

Premium:
|  P | P | P | ... | P  |
| --- | --- | --- | --- | --- |

The APV of the basic death benefit is $1000A_{30}$. The APV of the refund of premiums (without interest) is $P[(IA)_{\overline{30:\overline{10}|}} + 10_{10|A_{30}}]$. By the equivalence principle, the sum of the two APVs equals $P\ddot{a}_{\overline{30:\overline{10}|}}$, and hence

$$
P = \frac{1000A_{30}}{\ddot{a}_{\overline{30:\overline{10}|}} - (IA)_{\overline{30:\overline{10}|}} - 10_{10|A_{30}}}.
$$

Putting in numbers, we get $P = 15.024$.

The next example features the benefit function $b_{k+1} = \ddot{a}_{\overline{k+1}}$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 238 -->

5.3 Net Premiums for Special Policies
225

Example 5.9. For a special fully discrete 10-year term life insurance on (55) with level annual net premium $P$:

(i) Mortality follows the Standard Ultimate life table.
(ii) $i = 0.05$
(iii) The death benefit is equal to 50,000 plus the return of $50\%$ of the annual premiums paid, accumulated at $5\%$.
(iv) The death benefit and the return of premiums are made at the end of the year of death.

Calculate $P$.

Solution: If the person dies in $(k, k + 1]$, where $k = 0, 1, 2, \ldots, 9$, then since the insured has only paid $k + 1$ premiums, the refund of return benefits, payable at time $k + 1$, is

$$
0.5P(1 + i)^{k+1} + 0.5P(1 + i)^k + \ldots + 0.5P(1 + i) = 0.5P\ \bar{a}_{\overline{k+1}}}
$$

where the first term in the sum corresponds to the accumulated value of the premium paid at time 0, the second term in the sum corresponds to the accumulated value of the premium paid at time 1, and so on and so forth. The cash flow diagram is

![img-10.jpeg](_assets/Chapter 5 Premium Calculation/p238-i0-img-10.jpeg)

The APV of the basic death benefit is

$$
50000A_{55:\overline{10}]}^1 = 50000(0.61813 - 0.59342) = 1235.5.
$$

To value the APV of the refund of premiums with interest, we use first principles:

$$
\sum_{k=0}^{9} 0.5P\ \bar{a}_{\overline{k+1}}v^{k+1}_{k|q_{55}} = 0.5P\ \sum_{k=0}^{9}\ \bar{a}_{\overline{k+1}|k|}q_{55}.
$$

To handle the sum, notice that if we add $\bar{a}_{\overline{10}|10}p_{55}$ to it, we get

$$
\sum_{k=0}^{9}\ \bar{a}_{\overline{k+1}|k|}q_{55} + \bar{a}_{\overline{10}|10}p_{55} = \bar{a}_{55:\overline{10}} = 8.0192.
$$

Thus, the APV of the refund of premiums with interest is

$$
\begin{array}{l}
0.5P(\bar{a}_{55:\overline{10}} - \bar{a}_{\overline{10}|10}p_{55}) = 0.5P\left(8.0192 - \frac{1 - 1.05^{-10}}{0.05/1.05} \times \frac{94579.7}{97846.2}\right) \\
= 0.0910250P
\end{array}
$$

By the equivalence principle, $1235.5 + 0.0910250P = 8.0192P$, and hence $P = 155.84$. ☐

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 239 -->

226 Chapter 5 Premium Calculation

# 5.4 The Loss-at-Issue Random Variable

- Let us introduce the loss-at-issue random variable (or prospective loss random variable) $_0L$, which is defined as follows:

$$
{}_0L = \text{Present value of all future benefits} - \text{Present value of all premiums.}
$$

The subscript 0 means that we discount all future cash flows back to time 0, which is the time when the policy is issued.

${}_0L$ is a random variable because it depends on $T_x$. Take for an example, a fully continuous whole life insurance of $S$ on $(x)$. Let the force of interest be $\delta$, and the level premium rate be $\pi$. Then

$$
\text{Present value of all future benefits} = S v^{T_x},
$$

$$
\text{Present value of all premiums} = \pi \bar{a}_{\overline{T_x}],}
$$

and hence

$$
{}_0L = S v^{T_x} - \pi \bar{a}_{\overline{T_x}],} \quad \text{where } v = e^{-\delta}.
$$

We shall analyze ${}_0L$ for various policies by studying its moments and the probability $\operatorname{Pr}({}_0L > 0)$. In this section we consider moments (mean and variance).

Let us continue with the fully continuous whole life insurance. With ${}_0L$ as defined above,

(1) Mean:

$$
\mathrm{E}({}_0L) = S \bar{A}_x - \pi \bar{a}_x
$$

(2) Variance:

Since $v^{T_x}$ and $\bar{a}_{\overline{T_x}]}$ are negatively correlated, it is not convenient to calculate $\operatorname{Var}({}_0L)$ using the definition of ${}_0L$ directly. To this end, we write

$$
{}_0L = S v^{T_x} - \pi \frac{1 - v^{T_x}}{\delta} = \left(S + \frac{\pi}{\delta}\right) v^{T_x} - \frac{\pi}{\delta}
$$

and then

$$
\operatorname{Var}({}_0L) = \left(S + \frac{\pi}{\delta}\right)^2 \operatorname{Var}(v^{T_x}) = \left(S + \frac{\pi}{\delta}\right)^2 \left(2 \bar{A}_x - \bar{A}_x^2\right).
$$

If you calculate the variance directly, you need to first compute the covariance term:

$$
\operatorname{Cov}\left(v^{T_x}, \bar{a}_{\overline{T_x}]} \right) = \operatorname{Cov}\left(v^{T_x}, \frac{1 - v^{T_x}}{\delta}\right) = -\frac{1}{\delta} \operatorname{Cov}(v^{T_x}, v^{T_x}) = -\frac{2 \bar{A}_x - \bar{A}_x^2}{\delta}
$$

and then

$$
\begin{aligned}
\operatorname{Var}({}_0L) &amp;= S^2 \operatorname{Var}(v^{T_x}) - 2S\pi \operatorname{Cov}\left(v^{T_x}, \bar{a}_{\overline{T_x}]} \right) + \pi^2 \operatorname{Var}(\bar{a}_{\overline{T_x}]} \\
&amp;= S^2 \left(2 \bar{A}_x - \bar{A}_x^2\right) - 2S\pi \left(-\frac{\bar{A}_x - \bar{A}_x^2}{\delta}\right) + \pi^2 \frac{\bar{A}_x - \bar{A}_x^2}{\delta^2} \\
&amp;= \left(S + \frac{\pi}{\delta}\right)^2 (\bar{A}_x - \bar{A}_x^2).
\end{aligned}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 240 -->

5.4 The Loss-at-Issue Random Variable 227

In some rare circumstances you might need to analyze a more complicated policy. In the next example, we examine a minor modification of the fully continuous whole life: an $n$-year payment whole life insurance. You may be surprised that a small change can cause a lot of difficulties in the analysis. The trick of first reforming $_{0}L$ and then computing variance would not work, and we would have to deal with the covariance of two insurance functions, one coming from the benefit of the policy, one coming from the annuity function of the premium of the policy.

## Example 5.10.

Consider a fully continuous $n$-year **payment** whole life insurance policy of $S$ on $(x)$. The level premium rate is $\pi$, and the force of interest is $\delta$.

(a) Express $_{0}L$ as a function of $T_{x}$.

(b) Find $\operatorname{E}(_{0}L)$ and $\operatorname{Var}(_{0}L)$.

### Solution:

(a) $_{0}L = \left\{ \begin{array}{ll} Sv^{T_x} - \pi \bar{a}_{\overline{T_x}} &amp; T_x \leq n \\ Sv^{T_x} - \pi \bar{a}_{\overline{n}} &amp; T_x > n \end{array} \right.$

$$
= \left\{ \begin{array}{ll} \left(S + \frac{\pi}{\delta}\right) v^{T_x} - \frac{\pi}{\delta} &amp; T_x \leq n \\ Sv^{T_x} + \frac{\pi}{\delta} v^n - \frac{\pi}{\delta} &amp; T_x > n \end{array} \right.
$$

Clearly, $_{0}L$ is a continuous and strictly decreasing function of $T_{x}$. However, $_{0}L$ is not a simple exponentially decreasing function anymore. It decreases more sharply when $T_{x} \leq n$.

(b) Mean: $\operatorname{E}(_{0}L) = S\bar{A}_{x} - \pi \bar{a}_{x:\overline{n}}$

Variance: Let $Z_{1} = e^{-\delta T_{x}}$ and $Z_{2} = \left\{ \begin{array}{ll} e^{-\delta T_{x}} &amp; T_{x} \leq n \\ e^{-\delta n} &amp; T_{x} > n \end{array} \right.$ be the present value random variable for a whole life insurance and an $n$-year endowment insurance on $(x)$. Then

$$
_{0}L = S Z_{1} - \pi \frac{1 - Z_{2}}{\delta} = S Z_{1} + \frac{\pi}{\delta} Z_{2} - \frac{\pi}{\delta},
$$

and hence

$$
\begin{aligned}
\operatorname{Var}(_{0}L) &amp;= S^{2} \operatorname{Var}(Z_{1}) + \left(\frac{\pi}{\delta}\right)^{2} \operatorname{Var}(Z_{2}) + \frac{2S\pi}{\delta} \operatorname{Cov}(Z_{1}, Z_{2}) \\
&amp;= S^{2}\left(^{2} \bar{A}_{x} - \bar{A}_{x}^{2}\right) + \left(\frac{\pi}{\delta}\right)^{2}\left(^{2} \bar{A}_{x:\overline{n}} - (\bar{A}_{x:\overline{n}})^{2}\right) + \frac{2S\pi}{\delta} \left(\operatorname{E}(Z_{1}Z_{2}) - \bar{A}_{x} \bar{A}_{x:\overline{n}}\right).
\end{aligned}
$$

Since

$$
\begin{aligned}
Z_{1}Z_{2} &amp;= \left\{ \begin{array}{cccc}
e^{-2\delta T_{x}} &amp; T_{x} \leq n \\
e^{-\delta n} e^{-\delta T_{x}} &amp; T_{x} > n
\end{array} \right. \\
&amp;= \left\{ \begin{array}{cccc}
e^{-2\delta T_{x}} &amp; + &amp; 0 &amp; T_{x} \leq n \\
0 &amp; + &amp; e^{-\delta n} e^{-\delta T_{x}} &amp; T_{x} > n
\end{array} \right.
\end{aligned}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 241 -->

228 Chapter 5 Premium Calculation

we have $\operatorname{E}(Z_1Z_2) = {}^2\bar{A}_{x:\overline{m}}^1 + e^{-\delta n}{}_n|\bar{A}_x$, and hence

$$
\begin{array}{l}
\operatorname{Var}(_0L) = S^2(\bar{A}_x - \bar{A}_x^2) + \left(\frac{\pi}{\delta}\right)^2(\bar{A}_{x:\overline{m}} - (\bar{A}_{x:\overline{m}})^2) \\
\quad + \frac{2S\pi}{\delta}\left(^2\bar{A}_{x:\overline{m}}^1 + v^n {}_n|\bar{A}_x - \bar{A}_x\bar{A}_{x:\overline{m}}\right).
\end{array}
$$

☐

What about a term insurance policy?

## Example 5.11.

Consider a fully continuous $n$-year term insurance policy of $S$ on $(x)$. The level premium rate is $\pi$, and the force of interest is $\delta$.

(a) Express ${}_0L$ as a function of $T_x$.

(b) Find $\operatorname{E}(_0L)$ and $\operatorname{Var}(_0L)$.

### Solution:

(a) ${}_0L = \left\{ \begin{array}{ll}
Sv^{T_x} - \pi \bar{a}_{\overline{T_x}} &amp; T_x \leq n \\
-\pi \bar{a}_{\overline{m}} &amp; T_x > n
\end{array} \right.$

$$
= \left\{ \begin{array}{l}
\left(S + \frac{\pi}{\delta}\right) v^{T_x} - \frac{\pi}{\delta} &amp; T_x \leq n \\
\left(0 + \frac{\pi}{\delta}\right) v^n - \frac{\pi}{\delta} &amp; T_x > n
\end{array} \right.
$$

Clearly, ${}_0L$ is a decreasing function of $T_x$.

(b) Mean: $\operatorname{E}(_0L) = S\bar{A}_{x:\overline{m}}^1 - \pi \bar{a}_{x:\overline{m}}$

Variance: Let $Z_1 = \left\{ \begin{array}{ll}
e^{-\delta T_x} &amp; T_x \leq n \\
0 &amp; T_x > n
\end{array} \right.$, and $Z_2 = \left\{ \begin{array}{ll}
e^{-\delta T_x} &amp; T_x \leq n \\
e^{-\delta n} &amp; T_x > n
\end{array} \right.$. Then

$$
{}_0L = SZ_1 - \pi \frac{1 - Z_2}{\delta} = SZ_1 + \frac{\pi}{\delta}Z_2 - \frac{\pi}{\delta},
$$

and hence

$$
\begin{array}{l}
\operatorname{Var}(_0L) = S^2\operatorname{Var}(Z_1) + \left(\frac{\pi}{\delta}\right)^2\operatorname{Var}(Z_2) + \frac{2S\pi}{\delta}\operatorname{Cov}(Z_1, Z_2) \\
\quad = S^2[\bar{A}_{x:\overline{m}}^1 - (\bar{A}_{x:\overline{m}}^1)^2] + \left(\frac{\pi}{\delta}\right)^2[\bar{A}_{x:\overline{m}} - (\bar{A}_{x:\overline{m}})^2] \\
\quad + \frac{2S\pi}{\delta}(\operatorname{E}(Z_1Z_2) - \bar{A}_{x:\overline{m}}^1\bar{A}_{x:\overline{m}}).
\end{array}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 242 -->

5.4 The Loss-at-Issue Random Variable
229

Since $Z_{1}Z_{2} = \left\{ \begin{array}{ll}e^{-2\delta T_{x}} &amp; T_{x}\leq n\\ 0 &amp; T_{x} > n \end{array} \right.$, we have $\operatorname {E}(Z_1Z_2) = {}^2\bar{A}_{x;\mathfrak{n}}^1$, and hence

$$
\begin{array}{l}
\operatorname {Var} (0 L) = S ^ {2} \left[ ^ {2} \bar {A} _ {x; \mathfrak {n}} ^ {1} - (\bar {A} _ {x; \mathfrak {n}} ^ {1}) ^ {2} \right] + \left(\frac {\pi}{\delta}\right) ^ {2} \left[ ^ {2} \bar {A} _ {x; \mathfrak {n}} - (\bar {A} _ {x; \mathfrak {n}}) ^ {2} \right] \\
+ \frac {2 S \pi}{\delta} \left(^ {2} \bar {A} _ {x; \mathfrak {n}} ^ {1} - \bar {A} _ {x; \mathfrak {n}} ^ {1} \bar {A} _ {x; \mathfrak {n}}\right).
\end{array}
$$

The case for an $n$-year pure endowment insurance can be handled similarly. We shall let you work out the details in a chapter-end exercise. In the next example we consider a fully discrete $n$-year endowment insurance.

## Example 5.12.

Consider a fully discrete $n$-year endowment insurance of $S$ on $(x)$. Premiums of $\pi$ are payable annually in advance. Let the annual discount factor be $v = (1 + i)^{-1}$, where $i$ is the interest rate per annum.

(a) Express ${}_{0}L$ as a function of $K_{x}$.
(b) Find $\operatorname{E}(0L)$ and $\operatorname{Var}(0L)$.

## Solution:

(a) $0L = \left\{ \begin{array}{ll} Sv^{K_x + 1} - \pi \bar{a}_{\overline{K_x + 1}} &amp; K_x \leq n - 1 \\ Sv^n - \pi \bar{a}_{\mathfrak{n}} &amp; K_x \geq n \end{array} \right.$

$$
= \left\{ \begin{array}{l l} \left(S + \frac {\pi}{d}\right) v ^ {K _ {x} + 1} - \frac {\pi}{d} &amp; K _ {x} \leq n - 1 \\ \left(S + \frac {\pi}{d}\right) v ^ {n} - \frac {\pi}{d} &amp; K _ {x} \geq n \end{array} \right.
$$

(b) $\operatorname{E}(0L) = \left(S + \frac{\pi}{d}\right)A_{x;\mathfrak{n}} - \frac{\pi}{d} = SA_{x;\mathfrak{n}} - \pi \bar{a}_{x;\mathfrak{n}},$

$$
\operatorname {Var} (0 L) = \left(S + \frac {\pi}{d}\right) ^ {2} \operatorname {Var} (v ^ {(K _ {x} + 1) \wedge n}) = \left(S + \frac {\pi}{d}\right) ^ {2} \left[ ^ {2} A _ {x; \mathfrak {n}} - \left(A _ {x; \mathfrak {n}}\right) ^ {2} \right].
$$

The following table summarizes the variances of the loss-at-issue random variable for whole life, $n$-year endowment, $n$-year term life, and $n$-year pure endowment insurances.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 243 -->

230 Chapter 5 Premium Calculation

|  Plan | Var(0L)  |
| --- | --- |
|  Fully continuous whole life | $$(S + \frac{\pi}{\delta})^2 (^2 \bar{A}_x - \bar{A}_x^2)$$  |
|  Fully continuous $n$-year endowment | $$(S + \frac{\pi}{\delta})^2 [^2 \bar{A}_{x:\overline{\mathbb{N}}} - (\bar{A}_{x:\overline{\mathbb{N}}})^2]$$  |
|  Fully continuous $n$-year term | $$S^2 [^2 \bar{A}_{x:\overline{\mathbb{N}}}^1 - (\bar{A}_{x:\overline{\mathbb{N}}}^1)^2] + (\frac{\pi}{\delta})^2 [^2 \bar{A}_{x:\overline{\mathbb{N}}} - (\bar{A}_{x:\overline{\mathbb{N}}})^2]$$
$$+ \frac{2S\pi}{\delta} (^2 \bar{A}_{x:\overline{\mathbb{N}}}^1 - \bar{A}_{x:\overline{\mathbb{N}}}^1 \bar{A}_{x:\overline{\mathbb{N}}})$$  |
|  Fully continuous $n$-year pure endowment | $$S^2 [^2 \bar{A}_{x:\overline{\mathbb{N}}}^1 - (\bar{A}_{x:\overline{\mathbb{N}}})^2] + (\frac{\pi}{\delta})^2 [^2 \bar{A}_{x:\overline{\mathbb{N}}} - (\bar{A}_{x:\overline{\mathbb{N}}})^2]$$
$$+ \frac{2S\pi}{\delta} (^2 \bar{A}_{x:\overline{\mathbb{N}}} - \bar{A}_{x:\overline{\mathbb{N}}} \bar{A}_{x:\overline{\mathbb{N}}})$$  |
|  Fully discrete whole life | $$(S + \frac{\pi}{d})^2 (^2 A_x - A_x^2)$$  |
|  Fully discrete $n$-year endowment | $$(S + \frac{\pi}{d})^2 [^2 A_{x:\overline{\mathbb{N}}} - (A_{x:\overline{\mathbb{N}}})^2]$$  |
|  Fully discrete $n$-year term | $$S^2 [^2 A_{x:\overline{\mathbb{N}}}^1 - (A_{x:\overline{\mathbb{N}}}^1)^2] + (\frac{\pi}{d})^2 [^2 A_{x:\overline{\mathbb{N}}} - (A_{x:\overline{\mathbb{N}}})^2]$$
$$+ \frac{2S\pi}{d} (^2 A_{x:\overline{\mathbb{N}}}^1 - A_{x:\overline{\mathbb{N}}}^1 A_{x:\overline{\mathbb{N}}})$$  |
|  Fully discrete $n$-year pure endowment | $$S^2 [^2 A_{x:\overline{\mathbb{N}}} - (A_{x:\overline{\mathbb{N}}})^2] + (\frac{\pi}{d})^2 [^2 A_{x:\overline{\mathbb{N}}} - (A_{x:\overline{\mathbb{N}}})^2]$$
$$+ \frac{2S\pi}{d} (^2 A_{x:\overline{\mathbb{N}}} - A_{x:\overline{\mathbb{N}}} A_{x:\overline{\mathbb{N}}})$$  |

Similar formulas hold for policies with both $m$thly payable death benefit and premiums.

**What should you remember?** You should only memorize the formula for $\mathrm{Var}(0L)$ for whole life and $n$-year endowment insurances. For $n$-year term life and pure endowment insurances, notice that the variances are **not** given by

$$
\left(S + \frac{\pi}{\delta}\right)^2 \left[^2 \bar{A}_{x:\overline{\mathbb{N}}}^1 - (\bar{A}_{x:\overline{\mathbb{N}}}^1)^2\right] \text{ or } \left(S + \frac{\pi}{d}\right)^2 \left[^2 A_{x:\overline{\mathbb{N}}}^1 - (A_{x:\overline{\mathbb{N}}}^1)^2\right],
$$

$$
\text{ or } \left(S + \frac{\pi}{d}\right)^2 \left[^2 A_{x:\overline{\mathbb{N}}} - (A_{x:\overline{\mathbb{N}}})^2\right].
$$

For term life and pure endowment insurances, in multiple choice exam questions you would be presented with fully discrete policies for small $n$ (2 or 3). In such cases you can calculate $\mathrm{Var}(0L)$ by listing out all possible values of $0L$.

## Example 5.13.

$0L$ is the loss random variable for a fully discrete, 2-year term insurance of 1 on $(x)$. The net level annual premium is calculated using the equivalence principle. You are given:

(i) $q_x = 0.1$ and $q_{x+1} = 0.2$
(ii) $d = 0.1$

Calculate $\mathrm{Var}(0L)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 244 -->

5.4 The Loss-at-Issue Random Variable
231

**Solution:** From statement (iii), $v = 1 - d = 0.9$. So, $\bar{a}_{x:\overline{21}} = 1 + vp_x = 1 + 0.9 \times 0.9 = 1.81$.

The APV of benefits is $A_{x:\overline{21}}^1 = vq_x + v^2 p_x q_{x+1} = 0.9 \times 0.1 + 0.9^2 \times 0.9 \times 0.2 = 0.2358$.

Thus, the net premium is $0.2358 / 1.81 = 0.130276$.

$$
{}_{0}L = \left\{ \begin{array}{c c} 0.9 - 0.130276 = 0.769724 &amp; K_x = 0 \\ 0.9^2 - 0.130276(1 + 0.9) = 0.5624756 &amp; K_x = 1 \\ -0.130276(1 + 0.9) = -0.2475244 &amp; K_x = 2,3,\ldots \end{array} \right.
$$

$\operatorname{Pr}(K_x = 0) = 0.1, \operatorname{Pr}(K_x = 1) = 0.9 \times 0.2 = 0.18, \operatorname{Pr}(K_x \geq 2) = 0.9 \times 0.8 = 0.72$.

Certainly, $\operatorname{E}(_{0}L) = 0$ because the premium is determined from the equivalence principle.

So, $\operatorname{Var}(_{0}L) = \operatorname{E}(_{0}L^2) = 0.769724^2 \times 0.1 + 0.5624756^2 \times 0.18 + 0.2475244^2 \times 0.72 = 0.16031$.

☐

The term $S + \frac{\pi}{\delta}$ (or $S + \frac{\pi}{d}$) appears in the variances of both whole life and $n$-year endowment policies. This term can be further simplified if a net premium is charged. To see this, consider a fully discrete $n$-year endowment insurance. Then

$$
\pi = S P_{x:\overline{21}} = S \left(\frac{1}{\bar{a}_{x:\overline{21}}} - d\right)
$$

and hence

$$
S + \frac{\pi}{d} = S + S \left(\frac{1}{\bar{a}_{x:\overline{21}}} - d\right) \frac{1}{d} = \frac{S}{d \bar{a}_{x:\overline{21}}}.
$$

This gives

$$
\operatorname{Var}(_{0}L) = \left(S + \frac{\pi}{d}\right)^2 \left[ 2 A_{x:\overline{21}} - (A_{x:\overline{21}})^2 \right] = \left(\frac{S}{d \bar{a}_{x:\overline{21}}}\right)^2 \left[ 2 A_{x:\overline{21}} - (A_{x:\overline{21}})^2 \right].
$$

### Example 5.14.

Let $_{0}L$ be the loss-at-issue random variable for a fully continuous whole life insurance of 2 on $(x)$. This insurance has an annual level premium rate of 0.09. You are given:

(i) $\mu_{x+t} = 0.04$ for $t \geq 0$

(ii) $\delta = 0.06$

Calculate $\operatorname{Var}(_{0}L)$.

(A) 0.02

(B) 0.09

(C) 0.32

(D) 0.56

(E) 1.06

**Solution:**

$$
\bar{A}_x = \frac{0.04}{0.04 + 0.06} = \frac{2}{5}, \quad {}^2\bar{A}_x = \frac{0.04}{0.04 + 2(0.06)} = \frac{1}{4}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 245 -->

232 Chapter 5 Premium Calculation

The variance is

$$
\left(S + \frac {\pi}{\delta}\right) ^ {2} \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) = \left(2 + \frac {0 . 0 9}{0 . 0 6}\right) ^ {2} \left(\frac {1}{4} - \frac {4}{2 5}\right) = 1. 1 0 2 5.
$$

☐

## Example 5.15.

A whole life policy of 1 on $(x)$ has a net single premium of 0.4 at $\delta = 0.06$, and $\operatorname{Var}(0L) = 0.25$ where $0L$ is the insurer’s loss associated with the net annual premium. The insurer charges an annual premium of 0.05, payable continuously, and this results in a new loss function $L'$.

Calculate $\operatorname{Var}(L')$.

**Solution:** With $S = 1$, the variance of the loss at issue is

$$
\left(1 + \frac {\pi}{\delta}\right) ^ {2} \left(^ {2} \bar {A} _ {x} - \bar {A} _ {x} ^ {2}\right) = \left(1 + \frac {\pi}{0 . 0 6}\right) ^ {2} \left(^ {2} \bar {A} _ {x} - 0. 4 ^ {2}\right).
$$

When $\pi = \bar{P} (\bar{A}_x) = \frac{\delta\bar{A}_x}{1 - \bar{A}_x} = 0.04$, the variance is 0.05. So,

$$
\left(1 + \frac {0 . 0 4}{0 . 0 6}\right) ^ {2} \left(^ {2} \bar {A} _ {x} - 0. 4 ^ {2}\right) = 0. 2 5 \quad \Rightarrow \quad ^ {2} \bar {A} _ {x} - 0. 4 ^ {2} = 0. 0 9
$$

When the annual premium rate is 0.05, the variance is $\left(1 + \frac{0.05}{0.06}\right)^2 (0.09) = 0.3025$.

☐

Why do we study the mean and variance of $0L$? Very frequently, they allow us to formulate different premium principles. For example, the equivalence principle can be paraphrased as $\operatorname{E}(0L) = 0$. If the insurance company is to be compensated for accepting risks, then we can use $\operatorname{Var}(0L)$ to measure the risk of a policy, and the risk-adjusted premium can be determined from

$$
\text{Premium charged} = \text{Net premium} + \theta \sqrt {\operatorname {Var} (0 L)}, \text{ for some } \theta > 0.
$$

In a later section we will use the variance to determine the percentile premium of a group of independent policies.

## 5.5 Percentile Premium and Profit

Under the percentile premium principle, the percentile premium $\pi$ (under a predetermined probability $\alpha$) is the lowest annual premium such that the insurance company has probability of at most $\alpha$ of a positive financial loss. That is, $\pi$ is the least premium such that $\operatorname{Pr}(0L > 0) \leq \alpha$. In the official textbook *Actuarial Mathematics for Life Contingent Risk*, there are difficult examples discussing the calculation of a probability of a “positive present value of profit” $\operatorname{Pr}(0L < 0)$. Let us investigate how probabilities of $0L$ can be calculated.

© ACTC Learning
FAM-L Study Manual 2022



<!-- page 246 -->

5.5 Percentile Premium and Profit

# Fully Continuous Whole Life Insurance

Recall that $_{0}L = Sv^{T_{x}} - \pi \bar{a}_{T_{x}!}$. For percentile premiums, it is useful to rewrite $_{0}L$ as

$$
_{0}L = v^{T_{x}}(S - \pi \bar{s}_{\overline{T_{x}!}}).
$$

Clearly, $_{0}L$ is a strictly decreasing function of $T_{x}$. In particular, the event $\{_{0}L > 0\}$ is equivalent to the event $\{\pi < S / \bar{s}_{\overline{T_x!}}\}$, or

$$
\frac{e^{\delta T_{x}} - 1}{\delta} < \frac{S}{\pi} \quad \text{or} \quad T_{x} < \frac{1}{\delta} \ln \left(1 + \frac{\delta S}{\pi}\right)
$$

so that the probability of a loss is

$$
\Pr_{(0L > 0)} = \Pr \left(T_{x} < \frac{1}{\delta} \ln \left(1 + \frac{\delta S}{\pi}\right)\right) = F_{x} \left(\frac{1}{\delta} \ln \left(1 + \frac{\delta S}{\pi}\right)\right).
$$

![img-11.jpeg](_assets/Chapter 5 Premium Calculation/p246-i0-img-11.jpeg)

It is clear that when $\pi$ increases, $t = \frac{1}{\delta} \ln \left(1 + \frac{\delta S}{\pi}\right)$ decreases and $\operatorname*{Pr}(_{0}L > 0)$ would also decrease.

The graph of $\operatorname*{Pr}(_{0}L > 0)$ as a function of $\pi$ is shown below:

![img-12.jpeg](_assets/Chapter 5 Premium Calculation/p246-i1-img-12.jpeg)

Now we can solve $\operatorname*{Pr}(_{0}L > 0) \leq \alpha$. Suppose that the equation $F_{x}(t) = \alpha$ has solution $t_{\alpha}$. That is, $t_{\alpha}$ is the $100\,\alpha^{\text{th}}$ percentile of $T_{x}$. Since $F_{x}$ is strictly increasing,

$$
\frac{1}{\delta} \ln \left(1 + \frac{S \delta}{\pi}\right) \leq t_{\alpha} \quad \Rightarrow \quad \pi \geq \frac{S \delta}{e^{\delta t_{\alpha}} - 1} = \frac{S}{\bar{s}_{t_{\alpha}!}}
$$

So, the smallest premium is $\frac{S}{\bar{s}_{t_{\alpha}!}}$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 247 -->

234 Chapter 5 Premium Calculation

# Fully Continuous $n$-year Payment Whole Life Insurance

As another illustration, we consider the fully continuous $n$-year payment whole life insurance on $(x)$ in Example 5.10. The form of ${}_{0}L$ is

$$
{}_{0}L = S v^{T_x} - \pi \frac{1 - v^{T_x \wedge n}}{\delta} = \left\{ \begin{array}{ll}
\left(S + \frac{\pi}{\delta}\right) v^{T_x} - \frac{\pi}{\delta} &amp; T_x \leq n \\
S v^{T_x} + \frac{\pi}{\delta} v^n - \frac{\pi}{\delta} &amp; T_x > n
\end{array} \right.
$$

We first find $\operatorname{Pr}({}_0L > 0)$ using the graph of ${}_0L$ as a function of $T_x$. To plot this function, we need to know the exact “position” of the point where the structural break of ${}_0L$ occurs. It can happen that the point $\left(n, Sv^n - \pi \bar{a}_{\overline{n}}\right)$ is above or below the horizontal axis.

If $S v^n - \pi \overline{a}_{\overline{n}} < 0$ (i.e. when $\pi > \frac{S}{\overline{x}_{\overline{n}}}$):

If $S v^n - \pi \overline{a}_{\overline{n}} \geq 0$ (i.e. when $\pi \leq \frac{S}{\overline{x}_{\overline{n}}}$):

![img-13.jpeg](_assets/Chapter 5 Premium Calculation/p247-i0-img-13.jpeg)

$\operatorname{Pr}({}_0L > 0) = F_x \left( \frac{1}{\delta} \ln \left(1 + \frac{S \overline{\delta}}{\pi} \right) \right)$ as before

![img-14.jpeg](_assets/Chapter 5 Premium Calculation/p247-i1-img-14.jpeg)

$\operatorname{Pr}({}_0L > 0) = F_x \left( \frac{1}{\delta} \ln \left( -\frac{S}{\pi \overline{a}_{\overline{n}}} \right) \right)$

At the critical case when $\pi = \frac{S}{\overline{s}_{\overline{n}}}$, $t_2 = n$ in the graph above. So, $\operatorname{Pr}({}_0L > 0) = {}_n q_x$.

The graph of $\operatorname{Pr}({}_0L > 0)$ as a function of $\pi$ is then

![img-15.jpeg](_assets/Chapter 5 Premium Calculation/p247-i2-img-15.jpeg)

Now we can solve for the percentile premium, which is the solution of $\operatorname{Pr}({}_0L > 0) \leq \alpha$. If $\alpha \geq {}_n q_x$, then we use

$$
\operatorname{Pr}({}_0L > 0) = F_x \left( \frac{1}{\delta} \ln \left( \frac{S}{\pi \bar{a}_{\overline{n}}} \right) \right)
$$

and hence $\frac{1}{\delta} \ln \left( \frac{S}{\pi \bar{a}_{\overline{n}}} \right) = t_\alpha$, or $\pi = \frac{S e^{-\delta t_\alpha}}{\bar{a}_{\overline{n}}}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 248 -->

5.5 Percentile Premium and Profit
235

If $\alpha <_{n}q_{x}$, then we have $\pi = \frac{S}{\delta_{\overline{t_{\alpha}}]}}$ as for the case of ordinary whole life insurance.

To summarize, we can use the following procedure to find the percentile premium $\pi$.

*Step 1:* Find the $100\alpha^{\text{th}}$ percentile of the lifetime distribution $F_{x}(t)$: $F_{x}(t_{\alpha}) = \alpha$.

*Step 2:* Check if $t_\alpha < n$. Note that $t_\alpha < n$ is the same as $\alpha = F_x(t_\alpha) < F_x(n) = {}_nq_x$.

*Step 3:* If $t_\alpha < n$, then $\pi$ is the same as in the whole life case: $\pi = \frac{S}{\delta_{\overline{t_\alpha}]}}$.

If $t_\alpha \geq n$, then $\pi = \frac{Se^{-\delta t_\alpha}}{\bar{a}_{\overline{\pi}]}}$.

## Fully Continuous $n$-year Term Life Insurance

The case for a term life insurance can be analyzed similarly. The only difference is that for this insurance $_0L$ is not a continuous function of $T_x$ because the death benefit would “disappear” if the policyholder can survive for $n$ years.

**Example 5.16.** Consider a fully continuous $n$-year term insurance policy of $S$ on $(x)$. The level premium rate is $\pi$, and the force of interest is $\delta$.

Calculate $\operatorname{Pr}(0L > 0)$ and hence find the $100\alpha^{\text{th}}$ percentile premium for the policy.

**Solution:**

$$
_0L = \left\{ \begin{array}{l l}
\left(S + \frac{\pi}{\delta}\right) v^{T_x} - \frac{\pi}{\delta} &amp; T_x \leq n \\
\left(0 + \frac{\pi}{\delta}\right) v^n - \frac{\pi}{\delta} &amp; T_x > n
\end{array} \right.
$$

Clearly, $_0L$ is a decreasing function of $T_x$ but is not continuous at $T_x = n$.

If $T_x > n$, $_0L$ is certainly negative. However, depending on the value of $\pi$, $Sv^n - \pi \bar{a}_{\overline{\pi}]}$ can be above or below the horizontal axis.

If $Sv^n - \pi \bar{a}_{\overline{\pi}]} < 0$ (i.e. when $\pi > \frac{S}{\overline{F_{\pi}]}}$):

If $Sv^n - \pi \bar{a}_{\overline{\pi}]} \geq 0$ (i.e. when $\pi \leq \frac{S}{\overline{F_{\pi}]}}$):

![img-16.jpeg](_assets/Chapter 5 Premium Calculation/p248-i0-img-16.jpeg)

$\operatorname{Pr}(0L > 0) = F_x\left(\frac{1}{\delta} \ln\left(1 + \frac{S \delta}{\pi}\right)\right)$

as in whole life insurance

![img-17.jpeg](_assets/Chapter 5 Premium Calculation/p248-i1-img-17.jpeg)

$\operatorname{Pr}(0L > 0) = {}_nq_x$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 249 -->

Chapter 5 Premium Calculation

As a result,

$$
\Pr (0 L > 0)
$$

![img-18.jpeg](_assets/Chapter 5 Premium Calculation/p249-i0-img-18.jpeg)

If  $\alpha \geq {}_nq_x$ , then the horizontal line cuts the vertical part of the graph of  $\operatorname{Pr}(0L > 0)$ . This means the percentile premium is  $\pi = 0!$ . To understand this more clearly, note that if  $T_x > n$  (with probability  $n p_x$ ), then  $0L = -\pi \bar{a}_{\overline{n}} \leq 0$ . Even if  $\pi = 0$  we have  $\operatorname{Pr}(0L > 0) = {}_nq_x \leq \alpha$ .

If  $\alpha < {}_nq_x$ , then as in the case for a whole life insurance, the horizontal line  $\operatorname{Pr}(0L > 0) = \alpha$  cuts the curve. The smallest premium is

$$
\pi = \frac {S}{\bar {s} _ {\bar {t} _ {\alpha} ]}}
$$

which is the same as that for the fully continuous whole life insurance.

To summarize, we can use the following procedure to find the percentile premium.

Step 1: Find the  $100\alpha^{\mathrm{th}}$  percentile of the lifetime distribution  $F_{x}$ .

Step 2: If  $t_{\alpha} \leq n$ , then  $\pi$  is the same as in the whole life case:  $\pi = \frac{S}{\bar{s}_{\overline{t}_{\alpha}]}}$ . Otherwise,  $\pi = 0$ .

What about the percentile premium for an n-year endowment insurance? You are guided to establish the result in an exercise. We have the following table for continuous policies:

|  Type of Plan | t_{α} > n | t_{α} ≤ n  |
| --- | --- | --- |
|  Whole life (no n) | $\frac{S}{\bar{s}_{\overline{t}_{\alpha}]}}$ | $\frac{S}{\bar{s}_{\overline{t}_{\alpha}]}}$  |
|  n-year term | 0 | $\frac{S}{\bar{s}_{\overline{t}_{\alpha}]}}$  |
|  n-year endowment | $\frac{S}{\bar{s}_{\overline{n}]}}$ | $\frac{S}{\bar{s}_{\overline{t}_{\alpha}]}}$  |

For a simple and heuristic explanation, note that for  $n$ -year endowment insurance, the greatest accumulated value of premium is  $\pi \bar{s}_{\overline{n}}$ . If  $S \leq \pi \bar{s}_{\overline{n}}$  (that is,  $\pi \geq S / \bar{s}_{\overline{n}}$ ), then it is not possible to have a positive loss after  $n$  years and this means  $\operatorname{Pr}(0L > 0) \leq {}_n q_x$ .

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 250 -->

5.5 Percentile Premium and Profit
237

Example 5.17. For a life aged 55 whose mortality follows $l_x = 100 - x$, find the $25^{\text{th}}$ percentile premium for

(a) a whole life insurance of 1000;
(b) a 20-year term life insurance of 1000;
(c) a 20-year endowment life insurance of 1000;
(d) a 10-year term life insurance of 1000;
(e) a 10-year endowment life insurance of 1000.

Assume that the force of interest is $\delta = 0.05$ and that all the policies are fully continuous.

**Solution:**

(a) We first find $t_{0.25}$. This is the solution to $F_{55}(t) = 0.25 : \frac{t}{100 - 55} = 0.25 \Rightarrow t = 11.25$.

The percentile premium is $\frac{S}{\overline{s_{11.25}}} = \frac{1000 \times 0.05}{e^{0.05(11.25)} - 1} = 66.22037$.

(b) We have $11.25 \leq 20$. So, the answer is the same as that in (a).
(c) Again the answer is the same as that in (a).
(d) We have $11.25 > 10$. So the answer is 0.
(e) The answer is $1000 / \overline{s_{10}} = 77.0747$.

☐

**Fully Discrete $n$-year Endowment Insurance**

In Example 5.12, we have demonstrated that the loss-at-issue random variable is

$$
{}_0L = \left\{ \begin{array}{l l} \left(S + \frac{\pi}{d}\right) v^{K_x + 1} - \frac{\pi}{d} &amp; K_x \leq n - 1 \\ \left(S + \frac{\pi}{d}\right) v^n - \frac{\pi}{d} &amp; K_x \geq n \end{array} \right.
$$

Another way to write ${}_0L$ for $K_x \leq n - 1$ is

$$
{}_0L = S v^{K_x + 1} - \pi v^{K_x + 1} \overline{s_{K_x + 1}} = v^{K_x + 1} (S - \pi \overline{s_{K_x + 1}}).
$$

To begin with, let us focus only on premiums of the form $\pi = \frac{S}{\overline{s_{K_x + 1}}}$ where $k = 0,1,2,\ldots,n-1$.

With such a premium, the policy would exactly "break even" if $K_x = k$ in the sense that

$$
{}_0L = 0 \text{ if } K_x = k.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 251 -->

238 Chapter 5 Premium Calculation

If $\pi = \frac{S}{\bar{x}_{k + 1}}$ for $k\leq n - 1$

![img-19.jpeg](_assets/Chapter 5 Premium Calculation/p251-i0-img-19.jpeg)

$\operatorname{Pr}(0L > 0) = \operatorname{Pr}(K_x < k) = \mu q_x$

If $\pi = \frac{S}{\bar{x}_{n1}}$ (so that $S\nu^{n} - \pi \bar{u}_{n1} = 0$)

![img-20.jpeg](_assets/Chapter 5 Premium Calculation/p251-i1-img-20.jpeg)

$\operatorname{Pr}(0L > 0) = \operatorname{Pr}(K_x \leq n - 1) = \alpha_1 q_x$

If the premium is less than $\frac{S}{\bar{x}_{n1}}$, then even when the benefit is paid at the final time point (which is $n$), the accumulated premium is still less than $S$, and hence $\operatorname{Pr}(0L > 0) = 1$. As a function of $\pi$ (indexed by $k$), $\operatorname{Pr}(0L > 0)$ looks like this:

$\operatorname{Pr}(0L > 0)$

![img-21.jpeg](_assets/Chapter 5 Premium Calculation/p251-i2-img-21.jpeg)

If the premium is slightly less than $\frac{S}{\bar{x}_{k + 1}}$, then $0L > 0$ at $K_{x} = k$, so that

$$
\Pr (0 L > 0) = \Pr (K _ {x} \leq k) = _ {k + 1} q _ {x}.
$$

So the whole graph looks like the following:

$\operatorname{Pr}(0L > 0)$

![img-22.jpeg](_assets/Chapter 5 Premium Calculation/p251-i3-img-22.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 252 -->

5.5 Percentile Premium and Profit

Now we go back to the question: What is the smallest $\pi$ such that $\operatorname{Pr}(0L > 0) \leq \alpha$? We consider the following grid:

Greatest premium $\rightarrow$ premium goes down

![img-23.jpeg](_assets/Chapter 5 Premium Calculation/p252-i0-img-23.jpeg)

Step 1: We find the value of $k$ such that $kq_{x} \leq \alpha < k + 1q_{x}$. (The adjustment for $\alpha > n - 1q_{x}$ is easy.)

Step 2: Set the premium to $\pi = \frac{S}{\delta_{k + 1}}$. This means the policy break evens exactly if $K_{x} = k$.

## Fully Discrete $n$-year Term Life Insurance

The case for fully discrete $n$-year term insurance needs only a minor adjustment for the case when $n - 1q_x \leq \alpha < nq_x$. The loss at issue random variable is

$$
_0L = \left\{ \begin{array}{cl} \left(S + \frac{\pi}{d}\right) v^{K_x + 1} - \frac{\pi}{d} &amp; K_x \leq n - 1 \\ -\pi \bar{a}_{\overline{n}_1} < 0 &amp; K_x \geq n \end{array} \right.
$$

If the policyholder survives for $n$ years, then the loss would be negative because no benefits are payable. If the premium is less than $\frac{S}{\delta_{\overline{n}_1}}$, then

$$
\Pr_{(0L > 0)} = \Pr((x) \text{ dies before time } n) = _n q_x.
$$

This means $\operatorname{Pr}(0L > 0)$ looks like the following:

![img-24.jpeg](_assets/Chapter 5 Premium Calculation/p252-i1-img-24.jpeg)

Then the percentile premium is given by the following grid:

![img-25.jpeg](_assets/Chapter 5 Premium Calculation/p252-i2-img-25.jpeg)

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 253 -->

240 Chapter 5 Premium Calculation

Let us see how the results are applied.

Example 5.18. ☑ You are given:

(i) $i = 0.05$

(ii) $l_{45} = 9,164,070$, $l_{63} = 7,833,904$, $l_{64} = 7,683,980$, $l_{65} = 7,533,963$,
$l_{77} = 4,828,285$, $l_{78} = 4,530,476$

(iii) Deaths are uniformly distributed over each year of age.

(a) Calculate the $15^{\text{th}}$ percentile and median of $T_{45}$.

(b) Find the $50^{\text{th}}$ and $15^{\text{th}}$ percentile premium for a fully continuous 25-year endowment insurance of 1000 on (45).

(c) Repeat (b) for a fully discrete 25-year endowment insurance of 1000 on (45).

Solution:

(a) We need to solve $F_{45}(t) = 0.5$. Notice that $_{32}q_{45} = 0.473129$ and $_{33}q_{45} = 0.505626$. So $t$ is in between 32 and 33. We set $_{32}p_{45\ t-32}p_{77} = S_{45}(t) = 0.5$:

$$
(1 - 0.473129) \left[ 1 - (t - 32) \left(1 - \frac{4530476}{4828285}\right) \right] = 0.5
$$

and this gives $t = 32.8268$.

Then we need to solve $F_{45}(t) = 0.15$. Notice that $_{18}q_{45} = 0.145150$ and $_{19}q_{45} = 0.161510$. So $t$ is in between 18 and 19. We set $_{18}p_{45\ t-18}p_{63} = S_{45}(t) = 0.85$:

$$
(1 - 0.145150) \left[ 1 - (t - 18) \left(1 - \frac{7683980}{7833904}\right) \right] = 0.85
$$

and this gives $t = 18.296455$.

(b) Note that $32.8268 > 25$. From (i), we get $\delta = 0.04879$. So the $50^{\text{th}}$ percentile premium is

$$
\frac{S}{\delta_{\overline{25}|}} = \frac{1000 \times 0.04879}{e^{25 \times 0.04879} - 1} = 20.4455.
$$

For the $15^{\text{th}}$ percentile premium, since $_{18}q_{45} \leq 0.15 < _{19}q_{45}$, the $15^{\text{th}}$ percentile premium is $\frac{S}{\delta_{\overline{18.296455}|}} = \frac{1000 \times 0.04879}{1.05^{18.296455} - 1} = 33.8426$.

(c) The $50^{\text{th}}$ percentile premium is $\frac{S}{\delta_{\overline{25}|}} = \frac{1000 \times 0.05 / 1.05}{1.05^{25} - 1} = 19.9547$.

The $15^{\text{th}}$ percentile premium is $\frac{S}{\delta_{\overline{19}|}} = \frac{1000 \times 0.05 / 1.05}{1.05^{19} - 1} = 31.1857$.

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 254 -->

5.6 The Portfolio Percentile Premium Principle

For both fully discrete and fully continuous insurances, the percentile premiums calculated under $nq_{x} > \alpha$ is counter-intuitive because the percentile premiums for whole life, $n$-year endowment and $n$-year term insurances are the same. Generally, the percentile premium principle does not work well when it is applied to a single insurance policy. In the next section we would further discuss how the percentile premium principle can be applied to a group of insurance portfolios.

# 5.6 The Portfolio Percentile Premium Principle

Consider a portfolio of $n$ identical policies issued to individuals with independent lifetimes. Suppose that the prospective loss random variable for the $i^{\text{th}}$ policy at time 0 is $0L_{i}$, and that for all $i$, $\operatorname{E}(0L_i) = \lambda$ and $\operatorname{Var}(0L_i) = \sigma^2$. Both $\lambda$ and $\sigma^2$ are dependent on the premium. The aggregate prospective loss random variable at time 0 can be expressed as

$$
{ } _ { 0 } L = \sum _ { i = 1 } ^ { n } { } _ { 0 } L _ { i } .
$$

As lifetimes are independent, we have

$$
\operatorname { E } ( _ { 0 } L ) = \sum _ { i = 1 } ^ { n } \operatorname { E } ( _ { 0 } L _ { i } ) = n \lambda , \text{ and } \operatorname { Var } ( _ { 0 } L ) = \sum _ { i = 1 } ^ { n } \operatorname { Var } ( _ { 0 } L _ { i } ) = n \sigma ^ { 2 } .
$$

For large $n$, $_0L$ is approximately normal with mean $n\lambda$ and variance $n\sigma^2$. As a result,

$$
\Pr ( _ {0} L > b) \approx \Pr \left(Z > \frac {b - n \lambda}{\sqrt {n} \sigma}\right) = \Phi \left(\frac {n \lambda - b}{\sqrt {n} \sigma}\right).
$$

Under the portfolio percentile principle, we need $\operatorname{Pr}(0L > 0) \leq \alpha$. As an approximation, we substitute $b = 0$ and find the premium such that

$$
\Phi \left(\frac {\sqrt {n} \lambda}{\sigma}\right) = \alpha
$$

holds. As $n$ increases, the premium decreases because of the diversification of mortality risk.

# Example 5.19.

An insurer sells fully discrete whole life insurance of 1000 to $n$ independent lives aged 55. Using normal approximation, find the premium such that the probability that the insurer to be positive is no more than $10\%$ for $n = 50, 100, 1000, 5000$ and 10000.

Assume that $i = 0.05$ and that mortality follows the Standard Ultimate Life Table.

Solution: Let $_0L_i$ and $K^i$ be the loss and curtate future lifetime of the $i^{\text{th}}$ insured. Then

$$
\begin{array}{l}
{ } _ { 0 } L _ { i } = 1 0 0 0 v ^ { K ^ { i } + 1 } - P \bar { a } _ { \overline { { K ^ { i } + 1 } } } = \left( 1 0 0 0 + \frac { P } { d } \right) v ^ { K ^ { i } + 1 } - \frac { P } { d } , \\
\lambda = \operatorname { E } ( _ { 0 } L _ { i } ) = 1 0 0 0 A _ { 5 5 } - P \bar { a } _ { 5 5 } = 2 3 5 . 2 4 - 1 6 . 0 5 9 9 P , \\
\sigma^ {2} = \left(1 0 0 0 + \frac {P}{d}\right) ^ {2} \operatorname { V a r } (v ^ {K ^ {i} + 1}) \\
= \left(1 0 0 0 + \frac {P}{d}\right) ^ {2} \left(^ {2} A _ {5 5} - A _ {5 5} ^ {2}\right) = \left(1 0 0 0 + \frac {P}{d}\right) ^ {2} (0. 0 7 4 1 3 - 0. 2 3 5 2 4 ^ {2}).
\end{array}
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 255 -->

242 Chapter 5 Premium Calculation

Since the 10% percentile of N(0,1) is $-1.282$, the equation $\Phi(\sqrt{n}\lambda/\sigma) = 0.1$ can be simplified into

$$
\begin{array}{l}
\frac{235.24 - 16.0599P}{0.1396143\left(1000 + \frac{195P}{8}\right)} = -\frac{1.282}{\sqrt{n}} \\
235.24 - 16.0599P = -\frac{178.98553}{\sqrt{n}} - \frac{3.758696}{\sqrt{n}}P \\
P = \frac{235.24 + 178.98533/\sqrt{n}}{16.0599 - 3.758696/\sqrt{n}} \\
\end{array}
$$

Then we obtain the following:

|  n | 50 | 100 | 1000 | 5000 | 10000  |
| --- | --- | --- | --- | --- | --- |
|  P | 16.779 | 16.140 | 15.112 | 14.854 | 14.794  |

☐

Notice that as $n$ increases, the portfolio percentile premium decreases. The limit is 235.24 / 16.0599, which is the net premium obtained from the equivalence principle.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 256 -->

5.7 Exercise 5
243

# 5.7 Exercise 5

## Section 5.2 Net Premium and the Equivalence Principle

1. You are given:

(i) Deaths are uniformly distributed over each year of age.
(ii) $i = 0.04$
(iii) ${}_nE_x = 0.600$
(iv) $\bar{A}_{x:\overline{n}} = 0.804$

Calculate $1000P\left(\bar{A}_{x:\overline{n}}\right)$, the premium for a semi-continuous $n$-year endowment insurance of 1000 on $(x)$, with premiums payable annually in advance.

(A) 153
(B) 155
(C) 157
(D) 159
(E) 161

2. You are given:

(i) $k!q_x = \frac{0.9^{k+1}}{9}$
(ii) $i = 0.08$
(iii) The force of mortality is constant.

Calculate $1000[\bar{P}(\bar{A}_x) - P_x]$.

(A) 11.34
(B) 11.94
(C) 12.77
(D) 13.17
(E) 13.76

3. (CAS 2008 Nov #22) For a fully continuous whole life policy with benefit 1 on a life aged 40, you are given:

(i) $l_x = 110 - x$
(ii) $i = 0.071$

Calculate the net premium.

(A) Less than 0.018
(B) At least 0.018, but less than 0.019
(C) At least 0.019, but less than 0.020
(D) At least 0.020, but less than 0.021
(E) At least 0.021

© ACTEX Learn:g
FAM-L Study Manual 2022



<!-- page 257 -->

244 Chapter 5 Premium Calculation

4. ☑ You are considering two survival models for calculating the net premium for a fully discrete whole life policy sold to a policyholder who is at age $x$:

(i) Model A assumes $k|q_x = 0.5$ for $k = 0,1$
(ii) Model $J$ assumes $k|q_x = 0.5^{k+1}$ for $k = 0,1,2,\ldots$
(iii) $i = 5\%$

Calculate the absolute difference of the premiums calculated under the two models.

## Section 5.3 Net Premiums for Special Policies

5. ☑ (CAS 2004 Nov #5) For a special decreasing 15-year life insurance on a person age 30, you are given:

(i) $l_x = 100 - x$
(ii) The net payment is 2,000 for the first 10 years and 1,000 for the last 5 years.
(iii) The death benefit is payable at the end of the year of death.
(iv) $v = 0.95$

Calculate the level annual premium for this insurance.

(A) 14.90
(B) 18.60
(C) 19.58
(D) 25.96
(E) 27.33

6. ☑ Let $P^{(m)}(A_{x:\overline{m}}^{(m)}) / m$ be the level net premium, payable $m$ times each policy year, during the premium paying period and the survival of $(x)$, for an $n$-year endowment policy payable at the end of $1/m$ year of death. (The annual level net premium is then $P^{(m)}(A_{x:\overline{m}}^{(m)})$.)

Show that

$$
P^{(m)}(A_{x:\overline{m}}^{(m)}) = \frac{1}{\bar{a}_{x:\overline{m}}^{(m)}} - d^{(m)}
$$

which is analogous to $P_{x:\overline{m}} = \frac{1}{\bar{a}_{x:\overline{m}}} - d$.

7. ☑ (2005 May #14) For a special fully discrete 2-year endowment insurance of 1000 on $(x)$, you are given:

(i) The first year net premium is 668.
(ii) The second year net premium is 258.
(iii) $d = 0.06$

Calculate the level annual premium using the equivalence principle.

(A) 469
(B) 479
(C) 489
(D) 499
(E) 509

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 258 -->

5.7 Exercise 5
245

8. ☐ (2004 Nov #39) For a special fully discrete 3-year term insurance on $(x)$:

(i) $b_{k+1} = \begin{cases} 0 &amp; \text{for } k = 0 \\ 1000(11 - k) &amp; \text{for } k = 1,2 \end{cases}$

(ii) $q_{x} = 0.2, q_{x+1} = 0.1, q_{x+2} = 0.097$

(iii) $i = 0.06$

Calculate the level annual net premium for this insurance.

(A) 518
(B) 549
(C) 638
(D) 732
(E) 799

9. ☐ (Modified from 2005 May #8) For a special 3-year term insurance on (30), you are given:

(i) Premiums are payable semiannually.

(ii) Premiums are payable only in the first year.

(iii) Benefits, payable at the end of the year of death, are $b_{1} = 1000$, $b_{2} = 500$ and $b_{3} = 250$.

(iv) $q_{30} = 0.00153$, $q_{31} = 0.00161$, $q_{32} = 0.00170$.

(v) Deaths are uniformly distributed within each year of age.

(vi) $i = 0.06$

Calculate the amount of each semiannual net premium for this insurance.

(A) 1.3
(B) 1.4
(C) 1.5
(D) 1.6
(E) 1.7

10. ☐ (Modified from 2001 May #40) For a special fully discrete 35-payment whole life insurance on (30):

(i) The death benefit is 1 for the first 20 years and is 5 thereafter.

(ii) The initial net premium paid during the each of the first 20 years is one fifth of the net premium paid during each of the 15 subsequent years.

(iii) Mortality follows the Standard Ultimate Life Table.

(iv) $i = 0.05$

Calculate the initial annual net premium.

11. ☐ (Modified from 2005 Nov #9) For a special fully discrete 30-payment whole life insurance on (45), you are given:

(i) The death benefit of 1000 is payable at the end of the year of death.

(ii) The net premium for this insurance is equal to $1000P_{45}$ for the first 15 years followed by an increased level annual premium of $\pi$ for the remaining 15 years.

(iii) Mortality follows the Standard Ultimate Life Table.

(iv) $i = 0.05$

Calculate $\pi$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 259 -->

246 Chapter 5 Premium Calculation

12. ☑ (2006 Nov #18) For a special fully discrete 20-year term insurance on (30):

(i) The death benefit is 1000 during the first ten years and 2000 during the next ten years.

(ii) The premium, determined by the equivalence principle, is $\pi$ for each of the first ten years and $2\pi$ for each of the next ten years.

(iii) $\bar{a}_{30:\overline{30} ]} = 15.0364$

(iv) The following table:

|  $x$ | $\bar{a}_{x:\overline{10} ]}$ | $1000A_{\bar{a}:\overline{10} ]}^{1}$  |
| --- | --- | --- |
|  30 | 8.7201 | 16.66  |
|  40 | 8.6602 | 32.61  |

Calculate $\pi$.

(A) 2.9
(B) 3.0
(C) 3.1
(D) 3.2
(E) 3.3

13. ☑ (2003 Nov #37) Two actuaries use the same mortality table to price a fully discrete 2-year endowment insurance of 1000 on $(x)$.

(i) Kevin calculates non-level net premium of 608 for the first year and 350 for the second year.

(ii) Kira calculates level annual net premiums of $\pi$.

(iii) $d = 0.05$

Calculate $\pi$.

(A) 482
(B) 489
(C) 497
(D) 508
(E) 517

14. ☑ For a special fully discrete whole life insurance of 1000 issued to (75), increasing premiums, $\pi_{k}$, are payable at time $k$, for $k = 0,1,2,\ldots/$ You are given:

(i) $\pi_{k} = \pi_{0}(1 + i)^{k}$

(ii) $l_{x} = 105 - x$ for $x\leq 105$

(iii) $i = 0.05$

(iv) Premiums are calculated in accordance with the equivalence principle.

Calculate $\pi_0$.

(A) 33.1
(B) 39.7
(C) 44.3
(D) 51.2
(E) 56.4

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 260 -->

5.7 Exercise 5
247

15. ☐ (2000 Nov #35) For a special 30-year deferred annual whole life annuity—due of 1 on (35):

(i) If death occurs during the deferral period, the single net premium is refunded without interest at the end of the year of death.

(ii) $\bar{a}_{65} = 9.90$

(iii) $A_{35: \overline{30}} = 0.21$

(iv) $A_{35: \overline{30}}^1 = 0.07$

Calculate the single net premium for this special deferred annuity.

(A) 1.3
(B) 1.4
(C) 1.5
(D) 1.6
(E) 1.7

16. ☐ (Modified from 2001 Nov #24) For a special 2-payment whole life insurance on (80):

(i) Premiums of $\pi$ are paid at the beginning of years 1 and 3.

(ii) The death benefit is paid at the end of the year of death.

(iii) There is a partial refund of premium feature:

If (80) dies in either year 1 or year 3, the death benefit is $1000 + 0.5\pi$. Otherwise, the death benefit is 1000.

(iv) Mortality follows the Standard Ultimate Life Table.

(v) $i = 0.06$ and $A_{80} = 0.54092$

Calculate $\pi$, using the equivalence principle.

17. ☐ (2002 Nov #18) For a special whole life insurance on (35), you are given:

(i) The annual net premium is payable at the beginning of each year.

(ii) The death benefit is equal to 1000 plus the return of all net premiums paid in the past without interest.

(iii) The death benefit is paid at the end of the year of death.

(iv) $A_{35} = 0.42898$

(v) $(IA)_{35} = 6.16761$

(vi) $i = 0.05$

Calculate the annual net premium for this insurance.

(A) 73.66
(B) 75.28
(C) 77.42
(D) 78.95
(E) 81.66

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 261 -->

248 Chapter 5 Premium Calculation

18. ☑ (Modified from 2005 May #35) For a special fully discrete 5-year deferred whole life insurance of 100,000 on (55), you are given:

(i) The death benefit during the 5-year deferral period is return of net premiums paid without interest.

(ii) Annual net premiums are payable only during the deferral period.

(iii) Mortality follows the Standard Ultimate Life Table.

(iv) $i = 0.05$

(v) $(IA)_{55:51} = 0.03303$

Calculate the annual net premiums.

19. ☑ For a special decreasing term insurance on $(x)$, you are given:

(i) $Z$ is the present value random variable: $Z = \begin{cases} v^{K_x + 1} - \dfrac{\delta}{K_x + 1} &amp; K_x < 5 \\ 0 &amp; K_x \geq 5 \end{cases}$

(ii) $i = 0.05$

(iii) $P_{x:51} = 0.19$

Calculate the net level annual premium for this insurance.

(A) 0.010

(B) 0.012

(C) 0.014

(D) 0.016

(E) 0.018

20. ☑ A special fully discrete insurance on (25) with level premiums to age 65 provides the following benefits:

- A pure endowment of 150,000 payable at age 65.

- The return of $120\%$ of the net level premium accumulated with interest to the end of the year of death if the insured dies before 65.

You are given:

(i) $i = 0.06$

(ii) $\delta_{\overline{40}i} = 164.05$

(iii) $_{40}p_{25} = 0.800$

(iv) $P_{25:40} = 0.008$

Calculate the net level premium.

(A) 584

(B) 668

(C) 727

(D) 812

(E) 955

© ACTEX Learning

F&amp;M-L Study Manual 2022



<!-- page 262 -->

5.7 Exercise 5
249

# Section 5.4 The Loss-at-Issue Random Variable

21. (2001 May #2) On January 1, 2002, Pat, age 40, purchases a 5-payment, 10-year term insurance of 100,000:

(i) Death benefits are payable at the moment of death.
(ii) Contract premiums of 4000 are payable annually at the beginning of each year for 5 years.
(iii) $i = 0.05$
(iv) $L$ is the loss random variable at time of issue.

Calculate the value of $L$ if Pat dies on June 30, 2004.

(A) 77,100
(B) 80,700
(C) 82,700
(D) 85,900
(E) 88,000

22. (2005 Nov #37) For a 10-payment, 20-year term insurance of 100,000 on Pat:

(i) Death benefits are payable at the moment of death.
(ii) Contract premiums of 1600 are payable annually at the beginning of each year for 10 years.
(iii) $i = 0.05$
(iv) $L$ is the loss random variable at the time of issue.

Calculate the minimum value of $L$ as a function of the time of death of Pat.

(A) -21,000
(B) -17,000
(C) -13,000
(D) -12,400
(E) -12,000

23. (2001 May #32) For a special fully continuous whole life insurance on $(x)$:

(i) The level premium is determined using the equivalence principle.
(ii) Death benefits are given by $b_{t} = (1 + i)^{t}$ where $i$ is the interest rate.
(iii) $L$ is the loss random variable at $t = 0$ for the insurance.
(iv) $T$ is the future lifetime random variable of $(x)$.

Which of the following expressions is equal to $L$?

(A) $\frac{v^T - \bar{A}_x}{1 - \bar{A}_x}$
(B) $(v^T - \bar{A}_x)(1 + \bar{A}_x)$
(C) $\frac{v^T - \bar{A}_x}{1 + \bar{A}_x}$
(D) $(v^T - \bar{A}_x)(1 - \bar{A}_x)$
(E) $\frac{v^T + \bar{A}_x}{1 + \bar{A}_x}$

24. Consider the setup in the previous question. Express $\operatorname{Var}(L)$ in terms of insurance functions.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 263 -->

250
Chapter 5 Premium Calculation

25. Consider a fully discrete $n$-year pure endowment insurance policy of $S$ on $(x)$. The level premium is $\pi$, and the interest rate per annum is $i$.

(a) Express ${}_{0}L$ as a function of $K_x$.

(b) Find $\operatorname{E}({}_{0}L)$ and $\operatorname{Var}({}_{0}L)$.

(c) Find the probability distribution of ${}_{0}L$ for $\pi \leq S / \bar{s}_{\mathfrak{M}}$.

26. (Modified from 2000 May #18) The pricing actuary at Company XYZ sets the premium for a fully continuous whole life insurance of 1000 on (80) using the equivalence principle and the following assumptions:

(i) The force of mortality is 0.15.

(ii) $i = 0.05$

The pricing actuary’s supervisor believes that the Standard Ultimate Life Table with deaths uniformly distributed over each year of age is a better mortality assumption.

Calculate the insurer’s expected loss at issue if the premium is not changed and the supervisor is right.

27. (2000 Nov #22) For a fully continuous whole life insurance of 1 on $(x)$:

(i) $\pi$ is the net premium.

(ii) $L$ is the loss-at-issue random variable with the premium equal to $\pi$.

(iii) $L^*$ is the loss-at-issue random variable with the premium equal to $1.25\pi$.

(iv) $\bar{a}_x = 5.0$

(v) $\delta = 0.08$

(vi) $\operatorname{Var}(L) = 0.5625$

Calculate the sum of the expected value and the standard deviation of $L^*$.

(A) 0.59
(B) 0.71
(C) 0.86
(D) 0.89
(E) 1.01

28. (2006 Nov #28) For a fully continuous whole life insurance of 1 on $(x)$:

(i) $\bar{A}_x = 1/3$

(ii) $\delta = 0.10$

(iii) $L$ is the loss at issue random variable using the premium based on the equivalence principle.

(iv) $\operatorname{Var}(L) = 1/5$

(v) $L'$ is the loss at issue random variable using the premium $\pi$.

(vi) $\operatorname{Var}(L') = 16/45$

Calculate $\pi$.

(A) 0.05
(B) 0.08
(C) 0.10
(D) 0.12
(E) 0.15

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 264 -->

5.7 Exercise 5
251

29.  $\bullet_{0}L$  is the loss random variable for a fully discrete, 2-year pure endowment of 1 on  $(x)$ . The net level annual premium is calculated using the equivalence principle. You are given:

(i)  $q_{x} = 0.1, q_{x + 1} = 0.15$
(ii)  $d = 0.05$

Calculate  $\operatorname{Var}(0L)$ .

30. Consider the special fully discrete policy in Question 8. Find the standard deviation of the loss-at-issue random variable.

31. Let  $_0L$  be the loss-at-issue random variable for a whole life insurance of 10 on (50), using the premium based on the equivalence principle. Death benefit is payable at the end of each quarter. Premium is payable at the beginning of each quarter for life. Y ou are given:

(i) Mortality follows the Standard Ultimate Life Table.
(ii) The assumption of uniform distribution of death holds over each year of age.
(iii)  $i = 0.05$

Calculate  $\operatorname{Var}(0L)$ .

## Section 5.5 Percentile Premium and Profit

32. Consider a fully continuous whole life insurance of 1000 on  $(x)$ , whose future lifetime  $T_{x}$  has the density function  $f_{x}(t) = t / 1250$  for  $0 \leq t \leq 50$ . Assume that  $\delta = 5\%$ .

(a) If the premium rate is 10 per annum, calculate  $\operatorname{Pr}(0L > 0)$  and  $\operatorname{E}(0L)$ .
(b) What annual premium should the insurer charge so that he will make a profit with  $50\%$  probability?

33. For a life aged 55 whose mortality follows  $\mu_{x} = 0.025$ , find the  $25^{\text{th}}$  percentile premium for

(a) a 20-year whole life insurance of 500;
(b) a 20-year term life insurance of 500;
(c) a 20-year endowment life insurance of 1000;
(d) a 10-year term life insurance of 100;
(e) a 10-year endowment life insurance of 100.

Assume that the force of interest is  $\delta = 0.06$  and all the policies are fully continuous.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 265 -->

252
Chapter 5 Premium Calculation

34. ☑ (Modified from 2000 Nov #16) For a fully discrete whole life insurance of 10,000 on (30):
(i) $\pi$ denotes the annual premium and $L(\pi)$ denotes the loss-at-issue random variable for this insurance.
(ii) Mortality follows the Standard Ultimate Life Table.
(iii) $i = 0.05$

Calculate the lowest premium, $\pi'$, such that the probability is less than 0.5 that the loss $L(\pi')$ is positive.

For Questions 35 – 37, use the following information:

$L(\pi)$ is the loss-at-issue random variable for a fully discrete whole life insurance of 1000 with level annual premiums $\pi$ issued to (25). You are given:
(i) $l_x = 100x$ for $x \leq 100$
(ii) $i = 0.05$

35. ☑ Calculate the premium $\pi_a$ such that $L(\pi_a)$ has mean zero.
(A) 15.71
(B) 15.96
(C) 16.21
(D) 16.46
(E) 16.71

36. ☑ Calculate the lowest premium $\pi_b$ such that the probability that the loss $L(\pi_b)$ is positive is less than 0.25.
(A) 29.80
(B) 31.20
(C) 33.20
(D) 36.10
(E) 39.10

37. ☑ Find E$[L(\pi_b)]$.
(A) $-195$
(B) $-205$
(C) $-215$
(D) $-225$
(E) $-250$

38. ☑ Consider a fully continuous $n$-year endowment insurance policy of $S$ on $(x)$. The level premium rate is $\pi$, and the force of interest is $\delta$.

Draw the graph of $\operatorname{Pr}(0L > 0)$ as a function of $\pi$. Hence, justify the formula for the percentile premium for an $n$-year endowment policy.

39. ☑ (CAS 2010 Nov #14) You are given the following information:
(i) A life insurance policy pays 50 at the end of the year of death.
(ii) Premiums are payable at the beginning of each year.
(iii) $i = 6\%$
(iv) $p_x = 0.9$ for any $x$.
(v) The life insurance company loses money when the present value of the benefit payment is greater than the present value of premiums received.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 266 -->

5.7 Exercise 5
253

Using the percentile principle, calculate the smallest annual premium such that the probability of the life insurance company losing money is less than 20%.

(A) Less than 15
(B) At least 15, but less than 20
(C) At least 20, but less than 25
(D) At least 25, but less than 30
(E) At least 30

40. ☑ You are given the following:

(i) An insurer issues a 10-year deferred whole life annuity due with annual payments of 10,000 to a life aged 50.
(ii) The policy has a single premium which is determined from the equivalence principle.
(iii) Mortality follows the Illustrative Life Table.
(iv) $i = 0.06$

(a) Calculate the net single premium.
(b) Calculate the probability that present value of future profit is positive.
(c) Repeat (b) if the premium charged is 1.1 times the single net premium.

41. ☑ An insurance company issues a special fully discrete 20-year annual premium endowment insurance with a basic sum insured of 20,000 to a life aged 25. You are given:

(i) The company allows for a compound reversionary bonus of 2% of the basic sum insured, vesting on each policy (including the last).
(ii) Level premiums of $P$ are payable annually in advance.
(iii) $i = 0.06$
(iv) Mortality follows the Illustrative Life Table.

(a) Let $P$ be the level premium. Express the future loss random variable for this policy in terms of $P$, $d = i / (1 + i)$, $Z_{1}$ and $Z_{2}$, where $Z_{1}$ and $Z_{2}$ are defined as:

$$
Z_{1} = \left\{ \begin{array}{cc} 1.02^{K_{25}} v^{K_{25} + 1} &amp; K_{25} \leq 19 \\ 1.02^{20} v^{20} &amp; K_{25} \geq 20 \end{array} \right., \quad Z_{2} = \left\{ \begin{array}{cc} v^{K_{25} + 1} &amp; K_{25} \leq 19 \\ v^{20} &amp; K_{25} \geq 20 \end{array} \right.
$$

(b) You are also given the following two single net premiums under different interest rates:

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 267 -->

254
Chapter 5 Premium Calculation

|  interest rate | $A_{25:20}^{1}$ | $20E_{25}$  |
| --- | --- | --- |
|  3.92157% | 0.026670 | 0.443903  |
|  6% | 0.021544 | 0.298734  |
|  7.99693% | 0.017834 | 0.205671  |
|  10.15686% | 0.014782 | 0.138411  |
|  12.36% | 0.012411 | 0.093147  |

Calculate $\operatorname{E}(Z_2), \operatorname{E}(Z_2^2), \operatorname{E}(Z_1), \operatorname{E}(Z_1^2)$ and $\operatorname{E}(Z_1Z_2)$.

(c) Find the variance of $_{0}L$ in terms of $P$.

(d) Using the equivalence principle, determine $P$.

(e) Find the probability that the insurer makes a profit on this policy based on the premium in (d).

[Hint: Use trial and error starting from $K_{25} = 20$ and then go backward in $K_{25}$.]

42. Consider a special fully discrete 10-year level payment 20-year endowment insurance on (40), with death benefit

$$
b_{k+1} = 1.039216^k \times 1000 \text{ for } k = 0, 1, \dots, 19.
$$

If the policyholder survives for 20 years, a survivor benefit of 2076.876 would be payable at age 60. The level annual premium, payable at the beginning of the year for at most 10 years, is $P$. You are given:

(i) Mortality follows the Illustrative Life Table and $i = 0.06$

(ii) The following single net annual premiums at different terms and interest rates:

|  $i$ | $A_{40:10}^{1}$ | $A_{40:20}^{1}$ | $_{10}E_{40}$ | $_{10}E_{40}$  |
| --- | --- | --- | --- | --- |
|  2% | 0.034537 | 0.094157 | 0.788438 | 0.591372  |
|  4.04% | 0.030764 | 0.074299 | 0.646794 | 0.398178  |
|  6% | 0.027667 | 0.060132 | 0.536674 | 0.274137  |
|  8.12% | 0.024799 | 0.048654 | 0.440260 | 0.184486  |
|  12.36% | 0.020237 | 0.033469 | 0.299676 | 0.085477  |

(a) Express the loss at issue random variable $_{0}L$ in terms of $K_{40}$ and $P$.

(b) Calculate the variance of the loss at issue random variable in terms of $P$.

(c) Determine $P$ by the equivalence principle.

(d) Calculate the exact fifth percentile premium for a single policy.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 268 -->

5.7 Exercise 5
255

# Section 5.6 The Portfolio Percentile Premium Principle

43. An insurance company issues fully discrete 20-year annual premium endowment insurances with a sum insured of 20,000 to $n$ lives aged 40. You are given:

(i) Lives are independent.
(ii) Mortality follows the Standard Ultimate Life Table.
(iii) $i = 0.05$
(iv) The premium is determined so that the aggregate loss of the $n$ policies being positive is no more than 0.05.

Calculate the annual premium for $n = 50$ and 5000.

44. An insurance company issues fully discrete whole life insurances with a sum insured of 5,000 to 100 independent lives aged 35. You are given:

(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$
(iii) The premium is 30.

Let $L$ be the sum of the 100 loss-at-issue random variables. Calculate the probability that $L$ is greater than -2500 using normal approximation.

45. For a whole life insurance sold to (95), you are given:

(i) The policy pays a death benefit of $1$ at the end of the year of death.
(ii) The death benefit is funded by net annual premiums, $P$ each, payable at the beginning of each year as long as the policyholder survives.
(iii) $i = 0.05$
(iv) The following life table:

|  x | 95 | 96 | 97 | 98  |
| --- | --- | --- | --- | --- |
|  l_{x} | 5000 | 3500 | 1000 | 0  |
|  d_{x} | 1500 | 2500 | 1000 | -  |

(v) The prospective loss random variable is denoted by $_{0}L$.

(a) Find $P$.
(b) Find $\operatorname{Var}(_{0}L)$.
(c) Suppose that an insurer holds a portfolio of 150 such contracts, which are sold to individuals with independent lifetimes. By using a normal approximation, calculate the probability that the insurer's aggregate prospective loss at time 0 is greater than 5.5418.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 269 -->

256 Chapter 5 Premium Calculation

46. ☑ You are given:

(i) The following life table:

|  x | l_{x} | d_{x}  |
| --- | --- | --- |
|  70 | 10169 | 1897  |
|  71 | 8272 | 1654  |
|  72 | 6618 | 1414  |

(ii) $i = 0.06$

(a) Calculate $A_{70:71}^1$.

(b) Compute the expectation and variance of the present value of a 2-year term insurance on (70), with sum insured of $500 payable at the end of year of death.

(c) A life insurer has sold 100 contracts described in (b). Assuming that the policyholders have mutually independent lifetimes, compute the expectation and variance of the present value of the portfolio of 100 contracts.

(d) Using normal approximation, calculate the probability that the present value of the portfolio in (c) is greater than 15,000.

47. ☑ For a certain insurance contract, the loss-at-issue random variable is as follows:

$$
L_0 = 10000 v^{T_{50}} - P \bar{a}_{\overline{T_{50}}}
$$

You are given $\delta = 0.03$ and $\mu_x = 0.02$ for all $x \geq 0$.

(a) Describe this insurance contract.

(b) Show that the annual premium is 205.13 if the expected profit on each contract is set at 50% of the annual premium.

(c) Assuming that $P = 205.13$, compute the probability that the loss-at-issue is greater than zero.

(d) An insurance company sells 1,000 contracts with benefits exactly as described in (a). All lives are exactly 50 years old at issue. Let $S$ be the total of all the loss-at-issue random variables for the 1,000 contracts. Assuming that $P = 205.13$ and that all lives are independent, compute the following:

(i) $\operatorname{E}(S)$,

(ii) the standard deviation of $S$,

(iii) $\operatorname{Pr}(S > 0)$, using a normal approximation. Do not interpolate.

(e) Comment on your answers to parts (c) and (d).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 270 -->

5.7 Exercise 5
257

48. (2001 Nov #8) Each of 100 independent lives purchase a single premium 5-year deferred whole life insurance of 10 payable at the moment of death. You are given:

(i) $\mu = 0.04$
(ii) $\delta = 0.06$
(iii) $F$ is the aggregate amount the insurer receives from the 100 lives.

Using the normal approximation, calculate $F$ such that the probability the insurer has sufficient funds to pay all claims is 0.95.

(A) 280
(B) 390
(C) 500
(D) 610
(E) 720

49. (2005 Nov #11) For a group of 250 individuals age $x$, you are given:

(i) The future lifetimes are independent.
(ii) Each individual is paid 500 at the beginning of each year, if living.
(iii) $A_{x} = 0.369131$
(iv) $^{2}A_{x} = 0.1774113$
(v) $i = 0.06$

Using the normal approximation, calculate the size of the fund needed at inception in order to be $90\%$ certain of having enough money to pay the life annuities.

(A) 1.43 million
(B) 1.53 million
(C) 1.63 million
(D) 1.73 million
(E) 1.83 million

50. (2006 Nov #1) For a pension plan portfolio, you are given:

(i) 80 individuals with mutually independent future lifetimes are each to receive a whole life annuity-due.
(ii) $i = 0.06$
(iii)

|  Age | Number of annuitants | Annual annuity payment | $\bar{a}_x$ | $A_x$ | $^{2}A_x$  |
| --- | --- | --- | --- | --- | --- |
|  65 | 50 | 2 | 9.8969 | 0.43980 | 0.23603  |
|  75 | 30 | 1 | 7.2170 | 0.59149 | 0.38681  |

Using the normal approximation, calculate the $95^{\text{th}}$ percentile of the distribution of the present value random variable of this portfolio.

(A) 1220
(B) 1239
(C) 1258
(D) 1277
(E) 1296

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 271 -->

258 Chapter 5 Premium Calculation

51. ☑ (2000 May #13) An investment fund is established to provide benefits on 400 independent lives age $x$.

(i) On January 1, 2001, each life is issued a 10-year deferred whole life insurance of 1000, payable at the moment of death.

(ii) Each life is subject to a constant force of mortality of 0.05.

(iii) The force of interest is 0.07.

Calculate the amount needed in the investment fund on January 1, 2001, so that the probability, as determined by the normal approximation, is 0.95 that the fund will be sufficient to provide these benefits.

(A) 55,300
(B) 56,400
(C) 58,500
(D) 59,300
(E) 60,100

52. ☑ (Modified from 2001 May #39) A government creates a fund to pay this year’s lottery winners. You are given:

(i) There are 100 winners each age 40.

(ii) Each winner receives payments of 10 per year for life, payable annually, beginning immediately.

(iii) Mortality follows the Standard Ultimate Life Table.

(iv) The lifetimes are independent.

(v) $i = 0.05$

(vi) The amount of the fund is determined, using the normal approximation, such that the probability that the fund is sufficient to make all payments is 95%.

Calculate the initial amount of the fund.

53. ☑ (Modified from 2004 Nov #21) For a fully discrete whole life insurance of 100,000 on each of 10,000 lives age 60, you are given:

(i) The future lifetimes are independent.

(ii) Mortality follows the Standard Ultimate Life Table.

(iii) $i = 0.05$

(iv) $\pi$ is the premium for each insurance of 100,000.

Using the normal approximation, calculate $\pi$, such that the probability of a positive total loss is 1%.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 272 -->

5.7 Exercise 5
259

54. ☐ (2003 Nov #31) For a block of fully discrete whole life insurances of 1 on independent lives age $x$, you are given:

(i) $i = 0.06$
(ii) $A_{x} = 0.24905$, $^{2}A_{x} = 0.09476$
(iii) $\pi = 0.025$, where $\pi$ is the contract premium for each policy.
(iv) Losses are based on the contract premium.

Using the normal approximation, calculate the minimum number of policies the insurer must issue so that the probability of a positive total loss on the policies issued is less than or equal to 0.05.

(A) 25
(B) 27
(C) 29
(D) 31
(E) 33

55. ☐ (SOA MLC Sample Structured Question #9) Your company issues fully discrete whole life insurances of 5000 on lives age $x$ with independent future lifetimes.

(a) Define net premiums, gross premiums and portfolio percentile premiums.

You are given:

(i) $i = 0.05$
(ii) $q_{x} = 0.030$; $q_{x+1} = 0.035$; $q_{x+2} = 0.040$
(iii) $\bar{a}_{x} = 7.963$, $_{31}2A_{x} = 0.3230$
(b) Calculate the annual net premium.

You are also given:

(iv) There are no expenses.
(v) The annual gross premium is 410.
(c) (i) Calculate the expected loss at issue for one such policy.
(ii) Show that the standard deviation of the loss at issue for one such policy is 1960 to the nearest 20.
(d) Using the normal approximation, calculate the minimum number of policies needed such that the aggregate loss at issue will be positive less than $1\%$ of the time.
(e) Your company's sales are concentrated in a narrow geographic region. Management believes the future lifetimes may not be independent. Explain, without calculation, if a correlation coefficient of 0.05 between each pair of future lifetimes would increase, decrease, or have no impact on the answer to part (d).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 273 -->

260 Chapter 5 Premium Calculation

# 5.8 Solutions to Exercise 5

1. $\bar{A}_{x:\overline{m}}^{1} = 0.804 - 0.6 = 0.204$. Under UDD, $\bar{A}_{x:\overline{m}}^{1} = \frac{\ln 1.04}{0.04} \times 0.204 = 0.2$.

$$
A_{x:\overline{m}} = 0.2 + 0.6 = 0.8, \bar{a}_{x:\overline{m}} = \frac{1 - 0.8}{0.04/1.04} = 5.2.
$$

So, $1000P(A_{x:\overline{m}}) = 1000 \times \frac{0.804}{5.2} = 154.62$, and the correct answer is (B).

2. $q_x = \frac{0}{1} q_x = \frac{0.9}{9} = 0.1$. Under constant force of mortality, as shown in Example 5.2 and 5.3,

$$
P_x = vq_x = \frac{1}{1.08} \times 0.1 = 0.09259, \bar{P}(\bar{A}_x) = \mu = -\ln p_x = -\ln 0.9 = 0.10536.
$$

So, the answer is $1000(0.10536 - 0.09259) = 12.77$, which is (C).

3. We use $\bar{P}(\bar{A}_x) = \frac{\delta\bar{A}_x}{1 - \bar{A}_x}$. First, $\delta = \ln(1.071) = 0.068593$

$$
\text{Second, } \bar{A}_{40} = \frac{\overline{a}_{\overline{70}}}{70} = \frac{1 - 1.071^{-70}}{70 \times 0.068593} = 0.2065570.
$$

So, the answer is $\frac{0.068593 \times 0.206557}{1 - 0.206557} = 0.01786$, which is (A).

4. $d = 0.05/1.05 = 0.047619$.

Under Model A, $A_x = 0.5v + 0.5v^2 = 0.929705$. This means $P_x = \frac{dA_x}{1 - A_x} = 0.629800$.

Under Model J, $A_x = \sum_{k \geq 0} v^{k+1} k! q_x = \sum_{k \geq 0} \frac{0.5^{k+1}}{1.05^{k+1}} = \frac{0.5}{1.05} \times \frac{1}{1 - 0.5/1.05} = \frac{10}{11}$.

This means $P_x = 0.476190$.

So, the absolute difference is 0.15361.

5. We have $d = 1 - v = 0.05$. Hence, $i = \frac{d}{1 - d} = \frac{0.05}{0.95} = \frac{1}{19}$. The APV of the benefit is

$$
\begin{aligned}
1000\left(A_{30:\overline{101}}^{1} + A_{30:\overline{151}}^{1}\right) &amp;= 1000\left(\frac{a_{\overline{101}}}{70} + \frac{a_{\overline{151}}}{70}\right) \\
&amp;= 1000\left(\frac{19(1 - 0.95^{10})}{70} + \frac{19(1 - 0.95^{15})}{70}\right) \\
&amp;= 254.592,
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 274 -->

5.8 Solutions to Exercise 5
261

where the first equality follows from the shortcut formula for De Moivre's law of mortality. A 15-year temporary annuity due has an APV of

$$
\begin{array}{l}
a_{30: \overline{15}} = \frac{1 - A_{30: \overline{15}}}{\overline{0.05}} = \frac{1 - \overline{a}_{\overline{15}} / 70 - \overline{15} E_{30}}{0.05} \\
= \frac{1 - 0.145678 - (55/70) \times 0.95^{15}}{0.05} = 9.80615.
\end{array}
$$

By the equivalence principle, the level annual premium is $254.592 / 9.80615 = 25.96$. So the answer is (D).

6. By the equivalence principle, $P^{(m)}(A_{x:\overline{m}}^{(m)})\bar{a}_{x:\overline{m}}^{(m)} = A_{x:\overline{m}}^{(m)}$ and hence

$$
P^{(m)}(A_{x:\overline{m}}^{(m)}) = \frac{A_{x:\overline{m}}^{(m)}}{\bar{a}_{x:\overline{m}}^{(m)}} = \frac{1 - d^{(m)} \bar{a}_{x:\overline{m}}^{(m)}}{\bar{a}_{x:\overline{m}}^{(m)}} = \frac{1}{\bar{a}_{x:\overline{m}}^{(m)}} - d^{(m)}.
$$

7. By $v = 1 - d$, we have $v = 0.94$. By the equivalence principle,

$$
\begin{array}{l}
668 + 258(0.94)p_x = 1000(0.94)q_x + 1000(0.94^2)p_x \\
298.92p_x = 272 \\
p_x = 0.9099 \\
\end{array}
$$

The APV of premiums (or the APV of benefits) is $668 + 258(0.94)(0.9099) = 888.66895$. So, the level annual premium is

$$
\frac{888.66895}{1 + 0.94p_x} = 478.99.
$$

8. We have $p_x = 0.8$, $2p_x = 0.8 \times 0.9 = 0.72$, and hence

$$
_{1|}q_x = 0.8 \times 0.1 = 0.08, \quad _{2|}q_x = 0.72 \times 0.097 = 0.06984.
$$

The APV of the death benefit is

$$
\frac{10000}{1.06^2} \times 0.08 + \frac{9000}{1.06^3} \times 0.06984 = 1239.74825.
$$

Also, $\bar{a}_{x:\overline{3|}} = 1 + \frac{0.8}{1.06} + \frac{0.72}{1.06^2} = 2.3955144$. So, the level annual premium is $1239.74825 / 2.3955144 = 517.5290$.

9. The APV of death benefit is

$$
\begin{array}{l}
\frac{1000q_{30}}{1.06} + \frac{500p_{30}q_{31}}{1.06^2} + \frac{250_2p_{30}q_{32}}{1.06^3} \\
= \frac{1.53}{1.06} + \frac{500(0.99847)(0.00161)}{1.06^2} + \frac{250(0.99847 \times 0.99839)(0.0017)}{1.06^3} \\
= 2.5144658 \\
\end{array}
$$

To find the APV of premiums, note that under UDD,

$$
_{0.5}p_{30} = 1 - _{0.5}q_{30} = 1 - 0.5(0.00153) = 0.999235.
$$

By the equivalence principle, $\pi \left(1 + \frac{0.999235}{\sqrt{1.06}}\right) = 2.5144658$, and hence $\pi = 1.276$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 275 -->

262
Chapter 5 Premium Calculation

10. The APV of death benefit is

$$
\begin{array}{l}
A_{30:\overline{30}|}^{1} + 5_{20|} A_{30} = A_{30:\overline{30}|}^{1} + 5_{20} E_{30} A_{50} \\
= A_{30:\overline{30}|} - 20 E_{30} + 5_{20} E_{30} A_{50} \\
= 0.37900 - 0.37254 + 5 \times 0.37254 \times 0.18931 \\
= 0.359088.
\end{array}
$$

Also,

$$
\ddot{a}_{30:\overline{35}|} = \ddot{a}_{30} - 35 E_{30} \ddot{a}_{65} = 19.3834 - \frac{1}{1.05^{35}} \frac{94579.7}{99727.3} \times 13.5498 = 17.05375.
$$

Let the initial premium be $\pi$. Then the APV of all premiums is

$$
5\pi \ddot{a}_{30:\overline{35}|} - 4\pi \ddot{a}_{30:\overline{30}|} = \pi (5 \times 17.05375 - 4 \times 13.041) = 33.10475\pi
$$

By the equivalence principle, $\pi = 0.359088 / 33.10475 = 0.01085$.

11. The APV of death benefit is $1000A_{45} = 151.61$. The APV of net premiums is $1000P_{45}\ddot{a}_{45:\overline{15}|} + \pi \left(\ddot{a}_{45:\overline{30}|} - \ddot{a}_{45:\overline{15}|}\right)$. We need to calculate the various actuarial functions in the expression above.

$$
1000P_{45} = \frac{1000A_{45}}{\ddot{a}_{45}} = \frac{151.61}{17.8162} = 8.509671,
$$

$$
\ddot{a}_{45:\overline{30}|} = \ddot{a}_{45} - \frac{l_{75}}{1.05^{30} l_{45}} \ddot{a}_{75} = 17.8162 - \frac{1}{1.05^{30}} \frac{85203.5}{99033.9} \times 10.3178 = 15.76229,
$$

$$
\ddot{a}_{45:\overline{15}|} = a_{45} - \frac{l_{60}}{1.05^{15} l_{45}} d_{60} = 17.8162 - \frac{1}{1.05^{15}} \frac{96634.1}{99033.9} \times 14.9042 = 10.8208.
$$

By the equivalence principle,

$$
8.509671 \times 10.8208 + 4.941493\pi = 151.61 \Rightarrow \pi = 12.047.
$$

12. The APV of death benefit is $1000A_{30:\overline{10}|}^{1} + 2000_{10}E_{30}A_{40:\overline{10}|}^{1} = 16.66 + 65.22_{10}E_{30}$.

The APV of premiums is $2\pi \ddot{a}_{30:\overline{30}|} - \pi \ddot{a}_{30:\overline{10}|} = 21.3527\pi$.

We still need to solve for $_{30}E_{10}$. To this end, we note that

$$
\ddot{a}_{30:\overline{30}|} = \ddot{a}_{30:\overline{10}|} + {}_{10}E_{30} \ddot{a}_{40:\overline{10}|}
$$

$$
15.0364 = 8.7201 + 8.6602_{10} E_{30}
$$

so that $_{30}E_{10} = 0.729348$. By the equivalence principle,

$$
16.66 + 65.22 \times 0.729348 = 21.3527\pi
$$

and hence $\pi = 3.01$. The correct answer is (B).

13. The actuarial present values of the two premium inflow are both equal to the actuarial present value of the benefits. This means that

$$
608 + 350vp_x = \pi (1 + vp_x) = 1000vq_x + 1000v^2p_x.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 276 -->

5.8 Solutions to Exercise 5
263

Noting that $v = 1 - d = 0.95$, we can solve for $p_x$ using the first and the third part of the equation above:

$$
\begin{array}{l}
608 + 332.5 p_x = 950 (1 - p_x) + 902.5 p_x \\
380 p_x = 342 \\
p_x = 0.9 \\
\end{array}
$$

Then,

$$
608 + 332.5 (0.9) = \pi (1 + 0.95 \times 0.9) \Rightarrow \pi = 489.1.
$$

14. The APV of benefits is, by the shortcut formula for De Moivre's law,

$$
1000 A_{75} = \frac{1000}{30} a_{\overline{30}} = 512.415.
$$

The APV of premiums is

$$
\begin{array}{l}
\sum_{k=0}^{\infty} \pi_0 (1 + i)^k v_k^p p_{75} = \pi_0 \sum_{k=0}^{\infty} {}_k p_{75} = \pi_0 \sum_{k=0}^{29} \left(1 - \frac{k}{30}\right) \\
= \pi_0 \left(30 - \frac{(1 + 29) \times 29}{30 \times 2}\right) = 15.5 \pi_0.
\end{array}
$$

By the equivalence principle, $\pi_0 = 512.415 / 15.5 = 33.1$.

15. Notice that there is only a single premium. The premium that would be refunded (if death occurs during the deferred period) is always $\pi$. From (iii) and (iv), $_{30}E_{35} = 0.14$, and hence the death benefit is

$$
_{30}E_{35} \ddot{a}_{65} + \pi A_{35:\overline{30}}^1 = 0.14 \times 9.9 + 0.07\pi = 1.386 + 0.07\pi.
$$

Setting the above to $\pi$, we get $\pi = 1.386 / 0.93 = 1.49$.

16. The APV of death benefit is

$$
\begin{array}{l}
1000 A_{80} + 0.5\pi (v q_{80} + v_2^3 p_{80} q_{82}) = 540.92 + 0.5\pi \left(\frac{0.032658}{1.06} + \frac{1}{1.06^3} \frac{70507.2 - 67614.6}{75657.2}\right) \\
= 540.92 + 0.031455\pi.
\end{array}
$$

The APV of premiums is $\pi \left(1 + \frac{1}{1.06^2} \frac{70507.2}{75657.2}\right) = 1.829414\pi$.

By the equivalence principle,

$$
1.829414\pi = 540.92 + 0.031455\pi
$$

On solving, we get $\pi = 300.85$.

17. The APV of death benefit is $1000A_{35} + \pi (IA)_{35} = 428.98 + 6.16761\pi$.

$$
\ddot{a}_{35} = \frac{1 - 0.42898}{0.05 / 1.05} = 11.99142
$$

By the equivalence principle, $428.98 + 6.16761\pi = 11.99142\pi$. On solving, we get $\pi = 73.66$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 277 -->

264 Chapter 5 Premium Calculation

18. The APV of death benefit is

$$
\begin{array}{l}
100000_{5|} A_{55} + \pi (IA)_{55; \overline{5}}^1 = 100000_5 E_{55} A_{60} + 0.03303\pi \\
= 100000 \times 0.77382 \times 0.29028 + 0.03303\pi \\
= 22462.45 + 0.03303\pi.
\end{array}
$$

The APV of premiums is $\pi \bar{a}_{55;\overline{5}} = \pi (16.0599 - 0.77382\times 14.9041) = 4.526809\pi$.

By the equivalence principle, $22462.45 + 0.03303\pi = 4.526809\pi$.

On solving, we get $\pi = 4498.561$.

19. Rewrite $Z$ as $Z = \left\{ \begin{array}{cl} v^{K_x + 1} - \bar{a}_{\overline{K_x + 1}} / \bar{s}_{\overline{5}} &amp; K_x < 5 \\ v^5 - \bar{a}_{\overline{5}} / \bar{s}_{\overline{5}} &amp; K_x \geq 5 \end{array} \right.$.

The APV of future benefits is $\mathbf{E}(Z) = A_{x:\overline{5}} - \frac{1}{\bar{s}_{\overline{5}}} \bar{a}_{x:\overline{5}}$.

By the equivalence principle, the net annual premium for this insurance is

$$
\frac{\mathbf{E}(Z)}{\bar{a}_{x:\overline{5}}} = \frac{A_{x:\overline{5}}}{\bar{a}_{x:\overline{5}}} - \frac{1}{\bar{s}_{\overline{5}}} = P_{x:\overline{5}} - \frac{d}{(1 + i)^5 - 1} = 0.19 - \frac{0.05/1.05}{1.05^5 - 1} = 0.0176.
$$

20. Let the annual level premium be $P$. To find the APV of the refund of premiums with interest, we use first principles:

$$
\begin{array}{l}
\sum_{k=0}^{39} 1.2 P \bar{s}_{\overline{k+1}} v^{k+1} {}_{k|} q_{25} = 1.2 P \sum_{k=0}^{39} \bar{a}_{\overline{k+1}} {}_{k|} q_{25} \\
= 1.2 P \left( \sum_{k=0}^{39} \bar{a}_{\overline{k+1}} {}_{k|} q_{25} + \bar{a}_{\overline{40}} {}_{40} p_{25} - \bar{a}_{\overline{40}} {}_{40} p_{25} \right) \\
= 1.2 P (\bar{a}_{25;\overline{40}} - \bar{s}_{\overline{40}} v^{40}{}_{40} p_{25}).
\end{array}
$$

By the equivalence principle,

$$
\begin{array}{l}
150,000 A_{25;\overline{40}} + 1.2 P (\bar{a}_{25;\overline{40}} - \bar{s}_{\overline{40}} v^{40}{}_{40} p_{25}) = P \bar{a}_{25;\overline{40}} \\
150,000 A_{25;\overline{40}} = P (1.2 \bar{s}_{\overline{40}} A_{25;\overline{40}} - 0.2 \bar{a}_{25;\overline{40}}) \\
150,000 P_{25;\overline{40}} = P (1.2 P_{25;\overline{40}} \bar{s}_{\overline{40}} - 0.2) \\
P = \frac{150,000 P_{25;\overline{40}}}{1.2 P_{25;\overline{40}} \bar{s}_{\overline{40}} - 0.2}
\end{array}
$$

We need to find $P_{25;\overline{40}}$. To this end, we use (iv):

$$
P_{25;\overline{40}} = \frac{1}{\bar{a}_{25;\overline{40}}} - d \Rightarrow \bar{a}_{25;\overline{40}} = \frac{1}{0.008 + 0.06/1.06} = 15.478972
$$

$$
P_{25;\overline{40}} = \frac{v^{40}{}_{40} p_{25}}{\bar{a}_{25;\overline{40}}} = \frac{0.8}{1.06^{40} \times 15.478972} = 0.005025
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 278 -->

5.8 Solutions to Exercise 5
265

Finally,

$$
P = \frac{150,000 P_{25:40]}^{\frac{1}{1}}}{1.2 P_{25:40]}^{\frac{1}{8} \cdot \frac{1}{40}]} - 0.2} = \frac{150000(0.005025)}{1.2(0.005025)(164.05) - 0.2} = 955.07.
$$

Thus, the answer is (E).

21. For $K_{40} \leq 9$, we have $L = 100000 v^{T_{40}} - 4000 \bar{a}_{\min(K_{40} + 1,5)}$.

If Pat dies on June 30,2004, then $T_{40} = 2.5$, and hence $K_{40} = 2$.

The value of $L$ is $\frac{100000}{1.05^{2.5}} - 4000 \frac{1 - 1.05^{-3}}{0.05 / 1.05} = 77079.4$.

22. The loss random variable is defined as follows:

$$
L = \left\{ \begin{array}{cl}
100,000 v^{T_x} - 1600 \bar{a}_{\overline{K_x} + 1]} &amp; T_x < 10 \\
100,000 v^{T_x} - 1600 \bar{a}_{\overline{10}} &amp; 10 \leq T_x < 20 \\
-1600 \bar{a}_{\overline{10}} &amp; T_x \geq 20
\end{array} \right.
$$

$L$ is a minimum when the company has no need to pay any benefits and receives all premium payments. This means $T_x \geq 20$, and

$$
L = -1600 \frac{1 - 1.05^{-10}}{0.05 / 1.05} = -12972.5.
$$

So, the answer is (C).

23. $L = b_T v^T - \pi \bar{a}_{\overline{T}]} = 1 - \pi \bar{a}_{\overline{T}]} = 1 - \frac{\pi}{\delta} (1 - v^T)$

Since $\operatorname{E}(L) = 0$, $1 - \pi \bar{a}_x = 0$, and hence $\pi = \frac{1}{\bar{a}_x}$.

This means

$$
L = 1 - \frac{1}{\delta \bar{a}_x} (1 - v^T) = 1 - \frac{1 - v^T}{1 - \bar{A}_x} = \frac{v^T - \bar{A}_x}{1 - \bar{A}_x}.
$$

So, the answer is (A).

24. The variance is $\frac{1}{(1 - \bar{A}_x)^2} \mathrm{Var}(v^T) = \frac{2 \bar{A}_x - \bar{A}_x^2}{(1 - \bar{A}_x)^2}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 279 -->

266 Chapter 5 Premium Calculation

25. (a) $ {}_0L = \left\{ \begin{array}{ll} -\pi \bar{a}_{\overline{K_x + 1}} &amp; K_x \leq n - 1 \\ Sv^n - \pi \bar{a}_{\overline{m}} &amp; K_x \geq n \end{array} \right. $.

Notice that $ {}_0L $ is not a strictly decreasing function of $ K_x $.

If $ Sv^n - \pi \bar{a}_{\overline{m}} < 0 $ (i.e. when $ \pi > \frac{S}{\bar{s}_{\overline{m}}} $):

If $ Sv^n - \pi \bar{a}_{\overline{m}} \geq 0 $ (i.e. when $ \pi \leq \frac{S}{\bar{s}_{\overline{m}}} $):

![img-26.jpeg](_assets/Chapter 5 Premium Calculation/p279-i0-img-26.jpeg)

![img-27.jpeg](_assets/Chapter 5 Premium Calculation/p279-i1-img-27.jpeg)

(b) Mean: $ \operatorname{E}({}_0L = Sv^n {}_np_x - \pi \bar{a}_{x:\overline{m}} $

Variance:

Let $ Z_1 = \left\{ \begin{array}{ll} 0 &amp; K_x \leq n - 1 \\ v^n &amp; K_x \geq n \end{array} \right. $ and $ Z_2 = \left\{ \begin{array}{ll} v^{K_x + 1} &amp; K_x \leq n - 1 \\ v^n &amp; K_x \geq n \end{array} \right. $.

Then $ {}_0L = SZ_1 - \pi \frac{1 - Z_2}{d} = SZ_1 + \frac{\pi}{d}Z_2 - \frac{\pi}{d} $, and hence

$$
\begin{aligned}
\operatorname{Var}({}_0L) &amp;= S^2 \operatorname{Var}(Z_1) + \left(\frac{\pi}{d}\right)^2 \operatorname{Var}(Z_2) + \frac{2S\pi}{d} \operatorname{Cov}(Z_1, Z_2) \\
&amp;= S^2 \left[ {}^2A_{x:\overline{m}} - (A_{x:\overline{m}})^2 \right] + \left(\frac{\pi}{d}\right)^2 \left[ {}^2A_{x:\overline{m}} - (A_{x:\overline{m}})^2 \right] \\
&amp;\quad + \frac{2S\pi}{d} \left( \operatorname{E}[Z_1Z_2] - A_{x:\overline{m}}A_{x:\overline{m}} \right)
\end{aligned}
$$

Since $ Z_1Z_2 = \left\{ \begin{array}{ll} 0 &amp; K_x \leq n - 1 \\ v^{2n} &amp; K_x \geq n \end{array} \right. $, we have $ \operatorname{E}[Z_1Z_2] = {}^2A_{x:\overline{m}} $, and hence

$$
\begin{aligned}
\operatorname{Var}({}_0L) &amp;= S^2 \left[ {}^2A_{x:\overline{m}} - (A_{x:\overline{m}})^2 \right] + \left(\frac{\pi}{d}\right)^2 \left[ {}^2A_{x:\overline{m}} - (A_{x:\overline{m}})^2 \right] \\
&amp;\quad + \frac{2S\pi}{d} \left( {}^2A_{x:\overline{m}} - A_{x:\overline{m}}A_{x:\overline{m}} \right)
\end{aligned}
$$

(c) The possible values of $ {}_0L $ are $ -\pi \bar{a}_{\overline{1}}, - \pi \bar{a}_{\overline{2}}, \ldots, - \pi \bar{a}_{\overline{m}} $ and $ Sv^n - \pi \bar{a}_{\overline{m}} $.

For $ k = 0,1,\ldots,n-1 $, $ \operatorname{Pr}({}_0L = -\pi \bar{a}_{\overline{k+1}}) = \operatorname{Pr}(K_x = k) - {}_kq_x $.

Also $ \operatorname{Pr}({}_0L = Sv^n - \pi \bar{a}_{\overline{m}}) = {}_np_x $.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 280 -->

5.8 Solutions to Exercise 5
267

26. Under constant force of mortality, $\bar{P}(\bar{A}_x) = \mu$. The premium is thus equal to

$$
1000 \times 0.15 = 150.
$$

The expected loss at issue is $\mathrm{E}(0L) = 1000\bar{A}_{80} - 150\bar{a}_{80}$.

From the Standard Ultimate Life Table, $1000A_{80} = 592.93$. This means

$$
1000\bar{A}_{80} = \frac{0.06}{\ln 1.06} \times 1000A_{80} = 1.0248 \times 592.93 = 607.6347,
$$

$$
\bar{a}_{80} = \frac{1 - 0.6076347}{\ln 1.05} = 8.041894.
$$

The expected loss at issue is $607.6347 - 150(8.041894) = -598.65$.

27. Let $L(P)$ be the loss-at-issue random variable when the premium rate is $P$. Then

$$
\mathrm{E}[L(P)] = \left(1 + \frac{P}{\delta}\right)\bar{A}_x - \frac{P}{\delta}, \quad \mathrm{Var}[L(P)] = \left(1 + \frac{P}{\delta}\right)^2 (^2\bar{A}_x - \bar{A}_x^2).
$$

The net premium is $\pi = \frac{1}{\bar{a}_x} - \delta = \frac{1}{5} - 0.08 = 0.12$.

From statement (vi),

$$
\left(1 + \frac{0.12}{0.08}\right)^2 (^2\bar{A}_x - \bar{A}_x^2) = 0.5625 \Rightarrow {}^2\bar{A}_x - \bar{A}_x^2 = 0.09.
$$

$$
\mathrm{E}[L(1.25\pi)] = \left(1 + \frac{1.25 \times 0.12}{0.08}\right)(1 - 0.08 \times 5) - \frac{1.25 \times 0.12}{0.08} = -0.15,
$$

$$
\mathrm{Var}[L(1.25\pi)] = \left(1 + \frac{1.25 \times 0.12}{0.08}\right)^2 \times 0.09 = 0.74390625.
$$

The answer is $-0.15 + 0.8625 = 0.7125$.

28. Let $L(P)$ be the loss-at-issue random variable when the premium rate is $P$. Then

$$
\mathrm{E}[L(P)] = \left(1 + \frac{P}{\delta}\right)\bar{A}_x - \frac{P}{\delta}, \quad \mathrm{Var}[L(P)] = \left(1 + \frac{P}{\delta}\right)^2 (^2\bar{A}_x - \bar{A}_x^2).
$$

The net premium rate is $\bar{P}(\bar{A}_x) = \frac{\delta\bar{A}_x}{1 - \bar{A}_x} = \frac{0.1/3}{2/3} = 0.05$.

From statement (iv),

$$
\left(1 + \frac{0.05}{0.1}\right)^2 (^2\bar{A}_x - \bar{A}_x^2) = \frac{1}{5} \Rightarrow {}^2\bar{A}_x - \bar{A}_x^2 = \frac{1}{11.25}.
$$

From statement (vi),

$$
\left(1 + \frac{\pi}{0.1}\right)^2 (^2\bar{A}_x - \bar{A}_x^2) = \frac{16}{45} \Rightarrow (1 + 10\pi)^2 = \frac{16}{45} \times 11.25 = 4
$$

and hence $\pi = 0.1$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 281 -->

268 Chapter 5 Premium Calculation

29. $v = 1 - d = 0.95$,

$$
\begin{array}{l}
\Pr(K_x = 0) = 0.1, \Pr(K_x = 1) = 0.9 \times 0.15 = 0.135, \Pr(K_x \geq 2) = 0.9 \times 0.85 = 0.765, \\
\tilde{a}_{x:\overline{2j}} = 1 + 0.95 \times 0.9 = 1.855, \,{}_2E_x = 0.95^2 \times 0.765 = 0.6904125.
\end{array}
$$

The net level annual premium is $\pi = 0.6904125 / 1.855 = 0.37219$.

$$
_0L = \left\{
\begin{array}{ll}
-0.37219 &amp; K_x = 0 \\
-0.37219(1 + 0.95) = -0.7257705 &amp; K_x = 1 \\
0.95^2 - 0.7257705 = 0.1767295 &amp; K_x \geq 2
\end{array}
\right.
$$

$\operatorname{E}(_0L) = 0$ ($\pi$ is determined from the equivalence principle),

$$
\operatorname{E}(_0L^2) = (-0.37219)^2 \times 0.1 + (-0.7257705)^2 \times 0.135 + 0.1767295^2 \times 0.765 = 0.108856
$$

$$
\operatorname{Var}(_0L) = \operatorname{E}(_0L^2) = 0.1089.
$$

30. The loss-at-issue random variable is

$$
_0L = \left\{
\begin{array}{ll}
-517.5290 &amp; K_x = 0 \\
\frac{10000}{1.06^2} - 517.5290 \left(1 + \frac{1}{1.06}\right) = 7894.2 &amp; K_x = 1 \\
\frac{9000}{1.06^3} - 517.5290 \left(1 + \frac{1}{1.06} + \frac{1}{1.06^2}\right) = 6090.21 &amp; K_x = 2 \\
-517.5290 \left(1 + \frac{1}{1.06} + \frac{1}{1.06^2}\right) = -1466.36 &amp; K_x \geq 3
\end{array}
\right.
$$

$$
\begin{array}{l}
\Pr(K_x \geq 3) = 0.8 \times 0.9 \times 0.903 = 0.65016 \\
\operatorname{E}(_0L^2) = (-517.5290)^2 \times 0.2 + 7894.2^2 \times 0.08 + 6090.21^2 \times 0.06984 + (-1466.36)^2 \times 0.65016 = 9,027,432 \\
\operatorname{E}(_0L) = 0 \text{ because the premium is determined from the equivalence principle.} \\
\end{array}
$$

The standard deviation is $\sqrt{9,027,432} = 3,004.57$.

31. Let $P$ be the total amount of premiums paid per year (i.e. each quarterly premium is $P / 4$). Then

$$
P = \frac{10A_{50}^{(4)}}{\bar{a}_{50}^{(4)}} = \frac{10d^{(4)}A_{50}^{(4)}}{1 - A_{50}^{(4)}}.
$$

From the Standard Ultimate Life Table, $A_{50} = 0.18931$. Also, from the interest function table, $d^{(4)} = 0.04849$ and $i / i^{(4)} = 1.01856$. So,

$$
A_{50}^{(4)} = 1.01856 \times 0.18931 = 0.192824,
$$

and $P = 0.115836$. The loss-at-issue random variable is

$$
_0L = 10v^{(K+1)/4} - P \bar{a}_{\overline{(K+1)/4}}^{\frac{(4)}{4}} = \left(10 + \frac{P}{d^{(4)}}\right) v^{(K+1)/4} - \frac{P}{d^{(4)}},
$$

where $K = [4T_{50}]$, ($[x]$ being the greatest integer value function) is the number of complete quarters that the insured can survive to.

© ACTEX Learning

FAM-L Stud; iManual 2022



<!-- page 282 -->

5.8 Solutions to Exercise 5
269

The variance of $_{0}L$ is $\left(10 + \frac{P}{d^{(4)}}\right)^{2}\mathrm{Var}(v^{(K + 1) / 4}) = \left(10 + \frac{P}{d^{(4)}}\right)^{2}\left[^{2}A_{50}^{(4)} - (A_{50}^{(4)})^{2}\right].$

We still need to compute $^{2}A_{50}^{(4)}$ using the Standard Ultimate Life Table and the UDD assumption. To this end, we note that UDD gives

$$
{ } ^ { 2 } A _ { 5 0 } ^ { ( 4 ) } = \frac { { } ^ { 2 } i } { 2 i ^ { ( 4 ) } } { } ^ { 2 } A _ { 5 0 } ,
$$

where $^{2}A_{50}$ is computed using a double force of interest, that is, $^{2}i = 1.05^{2} - 1 = 10.25\%$. The corresponding $i^{(4)}$ should be obtained from $\left(1 + \frac{^{2}i^{(4)}}{4}\right)^{4} = 1.1025$ and hence $^{2}i^{(4)} = 9.878\%$. Since $^{2}A_{50} = 0.05108$, we have $^{2}A_{50}^{(4)} = \frac{10.25}{9.878} \times 0.05108 = 0.053004$.

Gathering all these, the variance is

$$
\left(10 + \frac{0.115836}{0.04849}\right)^{2} (0.053004 - 0.192824^{2}) = 2.428232.
$$

32. (a) $\operatorname{E}(_{0}L) = 1000\bar{A}_{x} - 10\bar{a}_{x}$.

$$
\bar {A} _ {x} = \int_ {0} ^ {5 0} e ^ {- 0. 0 5 t} \frac {t}{1 2 5 0} d t = \frac {(\bar {I} \bar {a}) _ {\overline {{5 0}} | , \delta = 0 . 0 5}}{1 2 5 0} = \frac {\bar {a} _ {\overline {{5 0}} | , \delta = 0 . 0 5} - 5 0 e ^ {- 0 . 0 5 \times 5 0}}{1 2 5 0 \times 0 . 0 5} = 0. 2 2 8 0 6 4 8
$$

By the $Y$-$Z$ relation, $\bar{a}_x = \frac{1 - 0.2280648}{0.05} = 15.438704$.

So, $\operatorname{E}(_{0}L) = 73.678$. Also, $F_{x}(t) = \int_{0}^{t}\frac{t}{1250}\mathrm{d}s = \frac{t^{2}}{2500}$, for $0\leq t\leq 50$.

$$
\Pr (_{0} L > 0) = F _ {x} \left(\frac {1}{\delta} \ln \left(1 + \frac {S \delta}{\pi}\right)\right) = F _ {x} (3 5. 8 3 5 2) = 0. 5 1 3 7.
$$

(b) We want $\operatorname{Pr}(_{0}L \leq 0) = 0.5$, or equivalently $\operatorname{Pr}(_{0}L > 0) = 0.5$.

So we set $\frac{t_{0.5}^2}{2500} = 0.5$, and hence $t_{0.5} = 35.35534$.

The $50^{\mathrm{th}}$ percentile premium is $\frac{1000}{\bar{\pi}_{35.35534}} = \frac{1000 \times 0.05}{e^{0.05 \times 35.35534} - 1} = 10.2928$.

33. (a) $F_{x}(t) = 1 - e^{-0.025t}$. Solving $F_{x}(t_{0.25}) = 0.25$, we get $t_{0.25} = 11.5073$. Then the premium is

$$
\frac {5 0 0}{\bar {\pi} _ {\overline {{1 1 . 5 0 7 3}}}} = \frac {5 0 0 \times 0 . 0 6}{e ^ {0 . 0 6 \times 1 1 . 5 0 7 3} - 1} = 3 0. 1 6 3.
$$

(b) Since $_{20}q_x = F_x(20) = 0.39 > 0.25$, the premium is again 30.163.

(c) The premium is $2(30.163) = 60.326$.

(d) Since $11.5073 > 10$, the premium is 0.

(e) The premium is $\frac{100}{\bar{\pi}_{\overline{10}}}} = \frac{100 \times 0.06}{e^{0.06 \times 10} - 1} = 7.2982$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 283 -->

270 Chapter 5 Premium Calculation

34. We find an integer $k$ so that $_{k}q_{30} \leq \alpha < _{k+1}q_{30}$. From the life table,

$$
l_{30} = 99,727.3, \quad 0.5l_{30} = 49,863.65.
$$

We find that $l_{89} = 45995.6$, $l_{88} = 50038.6$. This means that $_{58}q_{30} = 0.498$ and also $_{59}q_{30} = 0.539$, and hence $k = 58$. The percentile premium is

$$
\frac{10000}{\bar{s}_{\overline{59}}} = \frac{10000 \times 0.05 / 1.05}{1.05^{59} - 1} = 28.36.
$$

35. $\pi_{a}$ is the net premium for the policy. So, we calculate

$$
A_{25} = \sum_{k=0}^{\infty} v^{k+1} {}_{k} q_{25} = \sum_{k=0}^{74} v^{k+1} \frac{1}{75} = \frac{1}{75} a_{\overline{75}} = \frac{1 - 1.05^{-75}}{75(0.05)} = 0.2598.
$$

$\pi_{a} = \frac{1000dA_{25}}{1 - A_{25}} = 16.7136$. So the answer is (E).

36. For de Moivre's law, $_{k}q_{25} = \frac{k}{75}$. So, $_{18}q_{25} = 0.24 \leq 0.25 < 0.2533 = _{19}q_{25}$.

The percentile premium is $\frac{1000}{\bar{s}_{\overline{19}}} = \frac{1000 \times 0.05 / 1.05}{1.05^{19} - 1} = 31.186$. So the answer is (B).

37. $\bar{a}_{25} = \frac{1 - 0.2598}{0.05 / 1.05} = 15.5442$, $\operatorname{E}[L(\pi_b)] = 1000(0.2598) - 31.186(15.5442) = -224.96$. So the answer is (D).

38. The graph of $\operatorname{Pr}(_{0}L > 0)$ is

$$
\operatorname{Pr}(_{0}L > 0)
$$

![img-28.jpeg](_assets/Chapter 5 Premium Calculation/p283-i0-img-28.jpeg)

If $t_{\alpha} < n$, or equivalently $\alpha < _{n}q_{x}$, then $\pi = \frac{S}{\bar{s}_{t_{\alpha}}}$. If $\alpha \geq _{n}q_{x}$, then $\pi = \frac{S}{\bar{s}_{\overline{n}}}$.

39. Firstly, $_{k}q_{x} = 1 - _{k}p_{x} = 1 - 0.9^{k}$. We find an integer $k$ so that $_{k}q_{x} \leq 0.2 < _{k+1}q_{x}$. Since $_{2}q_{x} = 0.19$ and $_{3}q_{x} = 0.271$, we have $k = 2$.

The percentile premium is $\frac{50}{\bar{s}_{\overline{3}}} = \frac{50}{[(1.06)^{3} - 1] / (0.06 / 1.06)} = 14.8165$.

So, the answer is (A).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 284 -->

5.8 Solutions to Exercise 5
271

40. (a) The single net premium is

$$
P = 10000_{10} \bar{a}_{50} = 10000_{10} E_{50} \bar{a}_{60} = 10000 \times 0.51081 \times 11.1454 = 56931.818.
$$

(b) $_{0}L = \left\{ \begin{array}{cc} -P &amp; K_{50} \leq 9 \\ 10000v^{10}\bar{a}_{\overline{K_{50} + 1 - 10}} - P &amp; K_{50} \geq 10 \end{array} \right.$

As a result, $\operatorname{Pr}(_{0}L < 0) = \operatorname{Pr}\left(10000v^{10}\bar{a}_{\overline{K_{50} + 1 - 10}} - P < 0\right)$.

$$
\bar{a}_{\overline{K_{50} - 9}} < \frac{P(1.06)^{10}}{10000} = 10.19562
$$

$$
1 - \frac{1}{1.06^{K_{50} - 9}} < 0.57711
$$

and hence $K_{50} - 9 \leq 14.7022$. This means $K_{50} \leq 23.77022$.

$$
\begin{array}{l}
\operatorname{Pr}(_{0}L < 0) = \operatorname{Pr}(K_{50} \leq 23.77022) = \operatorname{Pr}(T_{50} < 24) = _{24}q_{50} \\
= 1 - 5664051 / 8950901 = 0.3672.
\end{array}
$$

(c) $G = 1.1P = 62625.000$.

$$
_{0}L = \left\{ \begin{array}{cc} -G &amp; K_{50} \leq 9 \\ 10000v^{10}\bar{a}_{\overline{K_{50} + 1 - 10}} - G &amp; K_{50} \geq 10 \end{array} \right.
$$

As a result, $\operatorname{Pr}(_{0}L < 0) = \operatorname{Pr}\left(10000v^{10}\bar{a}_{\overline{K_{50} - 9}} - G < 0\right)$.

$$
\bar{a}_{\overline{K_{50} - 9}} < \frac{G(1.06)^{10}}{10000} = 11.2152
$$

$$
1 - \frac{1}{1.06^{K_{50} - 9}} < 0.63482
$$

and hence $K_{50} - 9 \leq 17.28828$. This means $K_{50} \leq 26.2883$.

$$
\operatorname{Pr}(_{0}L < 0) = \operatorname{Pr}(T_{50} < 27) = _{77}q_{50} = 1 - 4828182 / 8950901 = 0.4606.
$$

41. (a) If $K_{25} \leq 19$, then the death benefit, payable at $K_{25} + 1$, would be $20000 \times 1.02^{K_{25}}$, and hence

$$
_{0}L = 20000 \times 1.02^{K_{25}}v^{K_{25} + 1} - P\bar{a}_{\overline{K_{25} + 1}}.
$$

If $K_{25} \geq 20$, then the survival benefit, payable at time 20, would be $20000 \times 1.02^{20}$, and hence

$$
_{0}L = 20000 \times 1.02^{20}v^{20} - P\bar{a}_{\overline{20}}.
$$

Using $Z_{1}$ and $Z_{2}$, we can write

$$
_{0}L = 20000Z_{1} - P\left(\frac{1 - Z_{2}}{d}\right) = 20000Z_{1} + \frac{P}{d}Z_{2} - \frac{P}{d},
$$

where $d = 0.06 / 1.06$.

(b) $Z_{2}$ is based on $i = 0.06$. The corresponding $^2i$ is $2 \times 0.06 + 0.06^2 = 12.36\%$.

$$
\operatorname{E}(Z_{2}) = A_{25:\overline{20}} = 0.021544 + 0.298734 = 0.320278
$$

$$
\operatorname{E}(Z_{2}^{2}) = {}^{2}A_{25:\overline{20}} = 0.012411 + 0.093147 = 0.105558
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 285 -->

272
Chapter 5 Premium Calculation

For $Z_1$, we have to reform it:

$$
Z_1 = \left\{ \begin{array}{c c} \frac{1}{1.02} \frac{1.02^{K_{25}+1}}{1.06^{K_{25}+1}} = \frac{1}{1.02} \frac{1}{1.0392157^{K_{25}+1}} &amp; K_{25} \leq 19 \\ 1.02^{20} v^{20} &amp; K_{25} \geq 20 \end{array} \right.
$$

The term insurance part is based on and $i = 3.92157\%$, and the pure endowment part is based on $i = 6\%$.

So, $\operatorname{E}(Z_1) = \frac{1}{1.02} \times 0.026670 + 1.02^{20} \times 0.298734 = 0.470050$.

Since the corresponding $^2i$'s are 7.99693% and 12.36%,

$$
\operatorname{E}(Z_1 2) = \frac{1}{1.02^2} \times 0.017834 + 1.02^{40} \times 0.093147 = 0.222814.
$$

For $\operatorname{E}(Z_1 Z_2)$,

$$
\begin{array}{l}
Z_1 Z_2 = \left\{ \begin{array}{c c} \frac{1}{1.02} \frac{1}{1.0392157^{K_{25}+1}} \frac{1}{1.06^{K_{25}+1}} &amp; K_{25} \leq 19 \\
1.02^{20} v^{20} v^{20} &amp; K_{25} \geq 20
\end{array} \right. \\
= \left\{ \begin{array}{c c}
\frac{1}{1.02} \frac{1}{1.1015686^{K_{25}+1}} &amp; K_{25} \leq 19 \\
1.02^{20} (v^2)^{20} &amp; K_{25} \geq 20
\end{array} \right. \\
\operatorname{E}(Z_1 Z_2) = \frac{0.014782}{1.02} + 1.02^{20} \times 0.093147 = 0.152904.
\end{array}
$$

(c) $_{0}L = 20000Z_{1} - P\left(\frac{1 - Z_{2}}{d}\right) = 20000Z_{1} + \frac{P}{d} Z_{2} - \frac{P}{d}$ Taking variance on both sides of the expression,

$$
\begin{array}{l}
\operatorname{Var}(_{0}L) = 20000^2 \operatorname{Var}(Z_1) + \frac{40000P}{d} \operatorname{Cov}(Z_1, Z_2) + \left(\frac{P}{d}\right)^2 \operatorname{Var}(Z_2) \\
= 20000^2 (0.222814 - 0.47005^2) + \frac{40000 \times 1.06P}{0.06} (0.152904 - 0.15054667) \\
+ \left(\frac{1.06P}{0.06}\right)^2 (0.105558 - 0.320278^2) \\
= 746799 + 1665.84653P + 0.930092P^2
\end{array}
$$

(d) $\operatorname{E}(_{0}L) = 20000 \operatorname{E}(Z_1) - P \frac{1 - \operatorname{E}(Z_2)}{d} = 9401 - 12.008422P$.

Setting $\operatorname{E}(_{0}L) = 0$, we get $P = 782.867$.

(e) We want to determine the greatest $K_{25}$ such that $_{0}L < 0$. With $P = 782.867$, if $K_{25} = 20$ then

$$
_{0}L = 20000 \times 1.02^{20} \frac{1}{1.06^{20}} - 782.867 \left(\frac{1 - 1.06^{-20}}{0.06 / 1.06}\right) = -251.68.
$$

When $K_{25} = 19$, $_{0}L = -433.376$. When $K_{25} = 18$, $_{0}L = 181.639$.

So, $\operatorname{Pr}(_{0}L < 0) = \operatorname{Pr}(K_{25} \geq 19) = {}_{19}D_{25} = 9198149 / 9565017 = 0.9616$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 286 -->

5.8 Solutions to Exercise 5
273

42. (a) Let $K_{40} = K$ for convenience. Let $a \wedge b = \min(a, b)$.

$$
\begin{array}{l}
_0 L = 1.039216^{K \wedge 19} \times 1000v^{(K+1) \wedge 20} - P \bar{a}_{\overline{(K+1) \wedge 10}} \\
= \frac{1000}{1.039216} \cdot 1.039216^{(K+1) \wedge 20} \times \frac{1}{1.06^{(K+1) \wedge 20}} - P \cdot \frac{1 - \frac{1}{1.06^{(K+1) \wedge 10}}}{6 / 106} \\
= \frac{1000}{1.039216} \cdot \frac{1}{1.02^{(K+1) \wedge 20}} - \frac{53}{3} P \left(1 - \frac{1}{1.06^{(K+1) \wedge 10}}\right)
\end{array}
$$

(b) Let $Z_1 = \frac{1}{1.02^{(K+1) \wedge 20}}$ and $Z_2 = \frac{1}{1.06^{(K+1) \wedge 10}}$. Then we have

$$
_0 L = \frac{1000}{1.039216} Z_1 + \frac{53}{3} P Z_2 - \frac{53}{3} P.
$$

Hence,

$$
\begin{array}{l}
\operatorname{Var}(_0 L) = \left(\frac{1000}{1.039216}\right)^2 \operatorname{Var}(Z_1) + \left(\frac{53P}{3}\right)^2 \operatorname{Var}(Z_2) \\
+ \frac{2000P}{1.039216} \times \frac{53}{3} \operatorname{Cov}(Z_1, Z_2)
\end{array}
$$

where

$$
\operatorname{E}(Z_1) = 0.094157 + 0.591372 = 0.685529,
$$

$$
\operatorname{E}(Z_2) = 0.027667 + 0.536674 = 0.564341
$$

and using the usual rule for insurance functions,

$$
\operatorname{Var}(Z_1) = (0.074299 + 0.398178) - 0.685529^2 = 0.00252699,
$$

$$
\operatorname{Var}(Z_2) = (0.020237 + 0.299676) - 0.564341^2 = 0.001432235.
$$

The covariance term is more troublesome:

$$
\begin{array}{l}
Z_1 Z_2 = \left\{
\begin{array}{cc}
\frac{1}{1.02^{K+1}} \times \frac{1}{1.06^{K+1}} = \frac{1}{1.0812^{K+1}} &amp; K \leq 9 \\
1.06^{-10} \times \frac{1}{1.02^{K+1}} &amp; 10 \leq K \leq 19 \\
1.06^{-10} \times \frac{1}{1.02^{20}} &amp; K > 20
\end{array}
\right. \\
\operatorname{E}(Z_1 Z_2) = A_{40: \overline{10} |8.12\%}^{1} + 1.06^{-10} {}_{10|10}A_{40|2\%} + 1.06^{-10} {}_{20}E_{40|2\%} \\
= 0.024799 + 1.06^{-10} (0.094157 - 0.034537) + 1.06^{-10} \times 0.591372 \\
= 0.388309532
\end{array}
$$

$$
\operatorname{Cov}(Z_1, Z_2) = 0.388309532 - 0.685529 \times 0.564341 = 0.001437411
$$

Gathering all the results, we have

$$
\operatorname{Var}(_0 L) = 2339.871 + 48.871967P + 0.4470165P^2.
$$

(c) By the equivalence principle,

$$
P = \frac{\frac{1000}{1.039216} A_{40: \overline{20} |8.16\%}}{\bar{a}_{40: \overline{10} |6\%}} = \frac{\frac{1000}{1.039216} \times 0.685529}{\frac{106}{6} (1 - 0.564341)} = \frac{659.659782}{7.696642333} = 85.7075.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 287 -->

274 Chapter 5 Premium Calculation

(d) Recall that $ {}_0L = \frac{1000}{1.039216} Z_1 + \frac{53}{3} PZ_2 - \frac{53}{3} P $, and the two insurances present value random variables $ Z_1 $ and $ Z_2 $ are both decreasing in $ K_{40} $. The loss at issue present value random variable decreases with $ K_{40} $, and hence

$$
\Pr_{(0}L > 0) = \Pr(K_{40} \leq k).
$$

Now note that $ l_{40} = 9313166 $, $ 0.95l_{40} = 8847507.7 $, and

$$
l_{51} = 8897913 \geq 8847507.7 \geq l_{52} = 8840770
$$

$$
\Pr(K_{40} \leq 10) = {}_{11}q_{40} = 0.0446, \quad \Pr(K_{40} \leq 11) = {}_{12}q_{40} = 0.0507.
$$

So, if we set $ P $ such that $ {}_0L = 0 $ when $ K_{40} = 11 $, then $ \Pr_{(0}L > 0) = 0.0446 \leq 0.05 $, and if $ P $ is slightly smaller than that value, then $ \Pr_{(0}L > 0) = 0.0507 > 0.05 $.

$$
{}_0L = 1.039216^{11} \times 1000v^{12} - P\bar{a}_{\overline{10}} = 0
$$

$$
P = \frac{758.7412357}{(1 - 1.06^{-10})/(6/106)} = \frac{758.7412357}{7.80169227} = 97.2534.
$$

43. $ \bar{a}_{40:\overline{50}} = 12.9935 $, $ A_{40:\overline{50}} = 0.38126 $,

$$
\begin{aligned}
^2A_{40:\overline{50}} &amp;= ^2A_{40} - \frac{2}{20}E_{40}^2A_{60} + \frac{2}{20}E_{40} \\
&amp;= 0.02347 - \frac{0.36663}{1.05^{20}} \times 0.10834 + \frac{0.36663}{1.05^{20}} \\
&amp;= 0.146679
\end{aligned}
$$

Let the annual premium be $ P $. For a single policy, the loss-at-issue random variable has a mean of

$$
\lambda = 20000A_{40:\overline{50}} - P\bar{a}_{40:\overline{50}} = 7625.2 - 12.9935P.
$$

The variance is

$$
\sigma^2 = \left(20000 + \frac{P}{d}\right)^2 \left[ ^2A_{40:\overline{50}} - (A_{40:\overline{50}})^2 \right] = 0.001319492 \left(20000 + \frac{P}{d}\right)^2.
$$

The $ 95^{\text{th}} $ percentile of the aggregate loss is approximately

$$
\begin{aligned}
(7625.2 - 12.9935P)n + 1.645 \times 0.001319492^{1/2} \sqrt{n} \left(20000 + \frac{P}{d}\right) \\
= 7625.2n + 1195.08633\sqrt{n} + (-12.9935n + 1.25484065\sqrt{n})P.
\end{aligned}
$$

Setting this to 0, we get

$$
P = \frac{7625.2 + 1195.08633/\sqrt{n}}{12.9935 - 1.25484065/\sqrt{n}}.
$$

For $ n = 50 $, $ P = 608.16 $. For $ n = 5000 $, $ P = 588.952 $.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 288 -->

5.8 Solutions to Exercise 5
275

44. For a single policy, the loss-at-issue random variable has a mean of

$$
\lambda = 5000A_{35} - 30\bar{a}_{35} = 5000 \times 0.09653 - 30 \times 18.9728 = -86.534,
$$

and a variance of

$$
\sigma^{2} = \left(5000 + \frac{30}{0.05/1.05}\right)^{2} \left(^{2}A_{35} - A_{35}^{2}\right) = 5630^{2} \left(0.01601 - 0.09653^{2}\right) = 614925.8866.
$$

Therefore, $\sigma = 460.55875$.

So, $L$ has a mean of $100 \times (-86.534) = -8653.4$ and a standard deviation of $10 \times 460.55875 = 4605.5875$.

$\operatorname{Pr}(L > -2500) \approx \operatorname{Pr}(Z > (-2500 + 8653.4)/4605.5875) = \operatorname{Pr}(Z > 1.336) = 0.09076$ using Excel (or 0.0901 if you use a normal table).

45. (a) The net annual premium is given by $P = \frac{A_{95}}{\bar{a}_{95}} = \frac{dA_{95}}{1 - A_{95}}$. We have

$$
A_{95} = \frac{1}{1.05} \times \frac{1500}{5000} + \left(\frac{1}{1.05}\right)^{2} \frac{2500}{5000} + \left(\frac{1}{1.05}\right)^{3} \frac{1000}{5000} = 0.911996545.
$$

This gives $P = 0.493485247$. [Note: The limiting age here is 98, as $l_{97} > 0$ and $l_{98} = 0$.]

(b) The prospective loss random variable can be expressed as

$$
_{0}L = v^{K_{95} + 1} - P\bar{a}_{\overline{K_{95} + 1}} = \frac{1}{1.05^{K_{95} + 1}} - 0.493485247 \left(\frac{1 - 1.05^{-(K_{95} + 1)}}{0.05/1.05}\right).
$$

Using this expression, we can write down the distribution of $_{0}L$ as follows:

|  $K_{95}$ | ${}_{0}L$ | Probability  |
| --- | --- | --- |
|  0 | 0.458895706 | 1500/5000 = 0.3  |
|  1 | -0.056441718 | 2500/5000 = 0.5  |
|  2 | -0.547239264 | 1000/5000 = 0.2  |

Since the net annual premium $P$ is determined by the equivalence principle, $E(_{0}L) = 0$.

$$
\begin{array}{l}
\operatorname{Var}(_{0}L) = \operatorname{E}(_{0}L^{2}) \\
= 0.458895706^{2} \times 0.3 \\
+ (-0.056441715)^{2} \times 0.5 + (-0.547239264)^{2} \times 0.2 \\
= 0.124662577.
\end{array}
$$

(c) Let $_{0}L^{*}$ be the aggregate prospective loss random variable. We have $\operatorname{E}(_{0}L^{*}) = 150\operatorname{E}(_{0}L) = 0$ and $\operatorname{Var}(_{0}L^{*}) = 150\operatorname{Var}(_{0}L) = 18.69939$.

Using a normal approximation, $_{0}L^{*} \sim \mathrm{N}(0, 18.69939)$.

This gives $\operatorname{Pr}(_{0}L^{*} > 5.5418) = \operatorname{Pr}\left(Z > \frac{5.5418 - 0}{\sqrt{18.69939}}\right) = \operatorname{Pr}(Z > 1.28) = 0.10$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 289 -->

276 Chapter 5 Premium Calculation

46. (a) $A_{70:\overline{3}]}^{1} = vq_{70} + v^{2}p_{70}q_{71} = v\frac{d_{70}}{l_{70}} + v^{2}\frac{d_{71}}{l_{70}} = \frac{1}{1.06}\frac{1897}{10169} + \frac{1}{1.06^{2}}\frac{1654}{10169} = 0.32075.$

(b) Let $Z^{*}$ be the present value of this insurance.

$$
\mathrm{E}(Z^{*}) = 500A_{70:\overline{3}]}^{1} = 160.37353
$$

Also, $^{2}A_{70:\overline{3}]}^{1} = v^{2}q_{70} + v^{4}p_{70}q_{71} = v^{2}\frac{d_{70}}{l_{70}} + v^{4}\frac{d_{71}}{l_{70}} = \frac{1}{1.06^{2}}\frac{1897}{10169} + \frac{1}{1.06^{4}}\frac{1654}{10169} = 0.29486.$

Therefore, $\operatorname{Var}(Z^{*}) = 500^{2}(0.29486 - 0.32075^{2}) = 47,995.69696.$

(c) Let $S$ be the present value of the portfolio of 100 contracts. We have

$$
\mathrm{E}(S) = 100\mathrm{E}(Z^{*}) = 16037.35251, \quad \operatorname{Var}(S) = 100\mathrm{Var}(Z^{*}) = 47,799,569.696.
$$

(d) $\operatorname{Pr}(S > 15000) = \operatorname{Pr}\left(\frac{S - \operatorname{E}(S)}{\sqrt{\operatorname{Var}(S)}} > \frac{15000 - 16037.35251}{\sqrt{4799569.696}}\right) = \Phi(0.4735).$

From the normal table, we obtain an answer of 0.68206.

47. (a) It is a whole life insurance issued to a person age 50. It provides a benefit of $10000 at the moment of death. Premiums at a rate of $P per annum are payable continuously until the moment of death

(b) Setting $\operatorname{E}(L_0) = -0.5P$, we have $10000\tilde{A}_{50} - P\tilde{a}_{50} = -0.5P$, which gives

$$
P = \frac{10000\tilde{A}_{50}}{\tilde{a}_{50} - 0.5} = 205.12821.
$$

(c) $\operatorname{Pr}(L_0 > 0) = \operatorname{Pr}(10000v^{T_{50}} - 205.13\tilde{a}_{\overline{T_{50}}} > 0)$

$$
\begin{aligned}
&amp;= \operatorname{Pr}\left(\left(10000 + \frac{205.13}{0.03}\right)v^{T_{50}} - \frac{205.13}{0.03} > 0\right) \\
&amp;= \operatorname{Pr}(v^{T_{50}} > 0.406093) = \operatorname{Pr}(T_{50} < 30.03906) = 1 - e^{-0.02 \times 30.03906} \\
&amp;= 0.451617.
\end{aligned}
$$

(d) (i) $\operatorname{E}(S) = 1000\operatorname{E}(L_0) = -102565.$

(ii) $\operatorname{Var}(L_0) = \left(10000 + \frac{205.13}{0.03}\right)^2\left(^2\tilde{A}_{50} - \tilde{A}_{50}^2\right)$

$$
= \left(10000 + \frac{205.13}{0.03}\right)^2 \left(\frac{0.02}{0.08} - \left(\frac{0.02}{0.05}\right)^2\right) = 22,515,631.69.
$$

Hence, the standard deviation of $S$ is given by

$$
\sqrt{\operatorname{Var}(S)} = \sqrt{1000\operatorname{Var}(L_0)} = 159,736.1314.
$$

$$
\operatorname{Pr}(S > 0) = \operatorname{Pr}\left(\frac{S - \operatorname{E}(S)}{\sqrt{\operatorname{Var}(S)}} > \frac{0 - (-102565)}{159736.1314}\right) \approx \Phi(-0.6421) = 0.2611.
$$

(e) When the portfolio size becomes larger, the probability of suffering a loss is reduced, indicating a diversification effect on mortality risk.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 290 -->

5.8 Solutions to Exercise 5
277

48. Let $Z$ and $S$ be the present value random variables for one life and the 100 independent lives, respectively.

For $Z$, we have $\operatorname{E}(Z) = 10\int_{5}^{\infty}e^{-\delta t}e^{-\mu t}\mu \mathrm{d}t = 10\frac{\mu}{\delta + \mu} e^{-(\delta + \mu)5} = 2.426$.

By evaluating $\operatorname{E}(Z)$ at $10^{2}$ and $2\delta$, we have

$$
\mathrm {E} (Z ^ {2}) = 1 0 ^ {2} \left(\frac {\mu}{2 \delta + \mu}\right) e ^ {- (2 \delta + \mu) 5} = 1 1. 2 3 3.
$$

This gives $\operatorname{Var}(Z) = \operatorname{E}(Z^2) - [\operatorname{E}(Z)]^2 = 11.233 - 2.426^2 = 5.348$.

For $S$, we have $\operatorname{E}(S) = 100\operatorname{E}(Z) = 242.6$ and $\operatorname{Var}(S) = 100\operatorname{Var}(Z) = 534.8$.

$F$ is approximately $242.6 + 1.645 \times \sqrt{534.8} = 281$. So, the answer is (A).

49. Let $Y$ and $S$ be the present value random variables for one life and the 250 independent lives, respectively.

For $Y$, we have

$$
\mathrm {E} (Y) = 5 0 0 \bar {a} _ {x} = 5 0 0 \frac {1 - A _ {x}}{d} = 5 5 7 2. 6 8
$$

and,

$$
\operatorname {V a r} (Y) = 5 0 0 ^ {2} \frac {{} ^ {2} A _ {x} - A _ {x} ^ {2}}{d ^ {2}} = 3 2 1 1 1 2 4. 3 3.
$$

For $S$, we have

$$
\mathrm {E} (S) = 2 5 0 \mathrm {E} (Y) = 1 3 9 3 1 7 0, \quad \text {and} \quad \operatorname {V a r} (S) = 2 5 0 \operatorname {V a r} (Y) = 2 8 3 3 3 ^ {2}.
$$

We require $\operatorname{Pr}(S \leq F) = 0.9$. The $90^{\text{th}}$ percentile for $\mathrm{N}(0,1)$ is 1.282.

Hence, $F \approx 1393170 + 1.282 \times 28333 = 1429492.9$, and the answer is (A).

50. Let $S$ be the present value random variable for the portfolio of 80 annuity contracts. We have

$$
\mathrm {E} (S) = 5 0 \times 2 \times \bar {a} _ {6 5} + 3 0 \times 1 \times \bar {a} _ {7 5} = 5 0 \times 2 \times 9. 8 9 6 9 + 3 0 \times 1 \times 7. 2 1 7 = 1 2 0 6. 2 0,
$$

and

$$
\operatorname {V a r} (S) = 5 0 \times 2 ^ {2} \times \frac {{} ^ {2} A _ {6 5} - A _ {6 5} ^ {2}}{d ^ {2}} + 3 0 \times 1 ^ {2} \times \frac {{} ^ {2} A _ {7 5} - A _ {7 5} ^ {2}}{d ^ {2}} = 3 0 0 5. 9 4.
$$

Let $\gamma$ be the $95^{\mathrm{th}}$ percentile of the distribution of $S$. By normal approximation, we require

$$
\gamma \approx 1 2 0 6. 2 + 1. 6 4 5 \sqrt {3 0 0 5 . 9 4} = 1 2 9 6. 3 9.
$$

Hence, the answer is (E).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 291 -->

278 Chapter 5 Premium Calculation

51. Let $Z$ and $S$ be the present value random variables for one life and the 400 independent lives, respectively.

For $Z$, we have

$$
\mathrm{E}(Z) = 1000 \frac{\mu}{\mu + \delta} e^{-10(\mu + \delta)} = 1000 \left(\frac{5}{12}\right) e^{-10(0.12)} = 125.5
$$

and

$$
\mathrm{Var}(Z) = 1000^2 \left(\frac{\mu}{\mu + 2\delta} e^{-10(\mu + 2\delta)}\right) - \left[1000 \left(\frac{5}{12}\right) e^{-1.2}\right]^2 = 23610.16.
$$

For $S$, we have

$$
\mathrm{E}(S) = 400 \mathrm{E}(Z) = 50,200, \text{ and } \mathrm{Var}(S) = 400 \mathrm{Var}(Z) = 9,444,064.
$$

Let $F$ be the fund amount. $F$ is the $95^{\text{th}}$ percentile of $S$. By normal approximation, we require

$$
F \approx 50,200 + 1.645 \sqrt{9,444,064} = 55,255
$$

and hence the answer is (A).

52. Let $Y$ and $S$ be the present value random variables for one life and the 100 independent lives, respectively.

For $Y$, we have $\mathrm{E}(Y) = 10\bar{a}_{40} = 184.578$, and

$$
\mathrm{Var}(Y) = 10^2 \frac{^2 A_{40} - A_{40}^2}{d^2} = \frac{100(0.02347 - 0.12106^2)}{(0.05/1.05)^2} = 388.71841.
$$

For $S$, we have

$$
\mathrm{E}(S) = 100 \mathrm{E}(Y) = 18457.8, \text{ and } \mathrm{Var}(S) = 100 \mathrm{Var}(Y) = 38871.841.
$$

Let $F$ be the size of the fund. $F$ is the $95^{\text{th}}$ percentile of $S$. By normal approximation

$$
F \approx 18457.8 + 1.645 \sqrt{38871.841} = 18782.1.
$$

53. Let $L$ be the prospective loss random variable for a single contract. We have

$$
L = 100,000 v^{K_{60} + 1} - \pi \bar{a}_{\overline{K_{60} + 1}} = \left(100,000 + \frac{\pi}{d}\right) v^{K_{60} + 1} - \frac{\pi}{d},
$$

$$
\mathrm{E}(L_0) = \left(100,000 + \frac{\pi}{d}\right) A_{60} - \frac{\pi}{d},
$$

$$
\text{and } \mathrm{Var}(L) = \left(100,000 + \frac{\pi}{d}\right)^2 (^2 A_{60} - A_{60}^2).
$$

Let $L^{*}$ be the aggregate prospective loss random variable for 10,000 policies. We have

$$
\mathrm{E}(L^{*}) = 10,000 \mathrm{E}(L) \text{ and } \mathrm{SD}(L^{*}) = 100 \mathrm{SD}(L).
$$

We require $\operatorname{Pr}(L^{*} > 0) = 0.01$. This implies that the $99^{\text{th}}$ percentile of $L^{*}$ is 0.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 292 -->

5.8 Solutions to Exercise 5
279

The $99^{\text{th}}$ percentile of $\mathbf{N}(0,1)$ is 2.326. By normal approximation, the $99^{\text{th}}$ percentile of ${}_0L^*$ is

$$
\begin{array}{l}
10000 \mathrm{E}({}_0L) + 2.326 \times 100 \mathrm{SD}({}_0L) \\
= 10000 \left(100,000 + \frac{\pi}{d}\right) \times 0.29028 - 10000 \frac{\pi}{d} \\
+ 232.6 \left(100,000 + \frac{\pi}{d}\right) \sqrt{0.10834 - 0.29028^2} \\
= 2938.892(100000 + 21\pi) - 10000 \times 21\pi \\
= 293889238.7 - 148283\pi \\
\end{array}
$$

Setting this to 0, we get $\pi = 1981.945$.

54. Let ${}_0L$ be the prospective loss random variable for a single contract. We have

$$
{}_0L = v^{K_x + 1} - \pi \bar{a}_{\overline{K_x + 1}} = \left(1 + \frac{\pi}{d}\right) v^{K_x + 1} - \frac{\pi}{d},
$$

$$
\begin{array}{l}
\mathrm{E}({}_0L) = A_x - \pi \bar{a}_x = A_x - \pi \left(\frac{1 - A_x}{d}\right) \\
= 0.24905 - 0.025 \times \frac{1 - 0.24905}{0.06 / 1.06} = -0.082618,
\end{array}
$$

$$
\begin{array}{l}
\operatorname{Var}({}_0L) = \left(1 + \frac{\pi}{d}\right)^2 \left(^2 A_x - A_x^2\right) \\
= \left(1 + \frac{0.025}{0.06 / 1.06}\right)^2 (0.09476 - 0.24905^2) \\
= 0.068034.
\end{array}
$$

Let ${}_0L^*$ be the aggregate prospective loss random variable for $M$ policies. Then

$$
\mathrm{E}({}_0L^*) = M \mathrm{E}({}_0L) = -0.082618M \text{ and } \operatorname{Var}({}_0L^*) = M \operatorname{Var}({}_0L) = 0.068034M.
$$

The $95^{\text{th}}$ percentile of $\mathbf{N}(0,1)$ is 1.645. By normal approximation, the $95^{\text{th}}$ percentile of ${}_0L^*$ is

$$
-0.082618M + 1.645 \sqrt{0.068034M}.
$$

Setting this to 0, we get $M = \left(\frac{1.645\sqrt{0.068034}}{0.082618}\right)^2 = 26.97$. Hence, the answer is (B).

55. (a) The definition for the three terms are as follows:

Net premium is the premium for the policy computed using the equivalence principle, under the assumption of no any expenses.

Gross premium is the premium for the policy computed when expenses are incorporated into the calculation.

Portfolio percentile premium is the smallest premium determined such that the probability of the aggregate loss on a portfolio of policies (usually independent) is less than some specified probability.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 293 -->

280 Chapter 5 Premium Calculation

(b) $5000P_{x} = 5000\left(\frac{1}{\bar{a}_{x}} - d\right) = 5000\left(\frac{1}{7.963} - \frac{5}{105}\right) = 389.81$

(c) (i) $_{0}L = 5000v^{K_{x} + 1} - 410\bar{a}_{\overline{K_{x} + 1}}; A_{x} = 1 - 0.05 \times 7.963 / 1.05 = 0.62081, \mathrm{E}(_{0}L) = 5000 \times 0.62081 - 410 \times 7.963 = -160.7824.$

(ii) $_{0}L = \left(5000 + \frac{410}{d}\right)v^{K_x + 1} - \frac{410}{d} = 13610v^{K_x + 1} - 8610$

$$
\begin{array}{l}
{}^{2} A_{x} = v^{2} q_{x} + v^{4} p_{x} q_{x+1} + v^{6} p_{x} p_{x+1} q_{x+2} + \frac{2}{3} \mid A_{x} \\
= \frac{0.03}{1.05^{2}} + \frac{0.97 \times 0.035}{1.05^{4}} + \frac{0.97 \times 0.965 \times 0.04}{1.05^{6}} + 0.3230 \\
= 0.08308 + 0.3230 = 0.40608
\end{array}
$$

$$
\operatorname{Var}(_{0}L) = 13610^{2} \times (0.40608 - 0.62081^{2}) = 3829928.204
$$

$$
\operatorname{SD}(_{0}L) = 1957.02
$$

(d) Let the number of policies be $n$ and $S$ be the aggregate loss at issue.

$$
\mathrm{E}(S) = -160.7824n, \quad \mathrm{SD}(S) = 1957.02n^{1/2}
$$

$$
\Pr(S > 0) \approx \Pr\left(Z > \frac{160.7824n}{1957.02n^{1/2}}\right) \leq 0.01
$$

$$
\frac{160.7824n^{1/2}}{1957.02} \geq 2.326
$$

and hence $n \geq 801.55$. So the minimum number of policies is 802.

(e) For a fixed number of policies, a positive correlation would increase the variance of $S$ with no change in the mean of $S$. This would cause $n$ to increase.

![img-29.jpeg](_assets/Chapter 5 Premium Calculation/p293-i0-img-29.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
FAM-L Study Manual 2022
