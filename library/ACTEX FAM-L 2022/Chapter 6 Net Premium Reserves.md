<!-- source: ACTEX FAM-L 2022.pdf | mistral ocr -->

<!-- section: Chapter 6 Net Premium Reserves -->



<!-- page 294 -->

# Chapter 6

# Net Premium Reserves

## Objectives

1. To define and calculate net premium reserve from a prospective manner
2. To calculate net premium reserve using recursion
3. To understand initial reserve, net amount at risk and interim reserve

In the previous chapter we discussed the equivalence principle, which states that the mean of the loss-at-issue random variable $_{0}L$ is zero, or

$$
\text{APV}, \text{ at time 0, of future benefit} = \text{APV}, \text{ at time 0, of all future net premiums}.
$$

After a period of time, however, there will no longer be equivalence. Consider, for example, a 20-payment year whole life insurance of 1,000 on (40). At the time of issuance, the APV of the future benefit is $1,000A_{40}$, while the APV of the 20 yearly payments is $\pi \bar{a}_{40:\overline{20}}$. The value of $\pi$ is set to $\frac{1,000A_{40}}{\bar{a}_{40:\overline{20}}}$ such that the two APVs are equal. However, after 20 years, if the policyholder still survives, then the APV of future benefit is $1,000A_{60}$, while the APV of future premiums is 0. So

$$
\text{APV}, \text{ at time 20, of future benefit} > \text{APV}, \text{ at time 20, of all future net premiums}.
$$

Clearly, the insurer has a financial obligation while the policyholder does not have any in this example. The reserve for a policy is a measure of the value of such financial obligation of the insurer.

There are many ways to calculate reserves. In this chapter we discuss net premium reserve (or benefit reserve in older exams, and net premium policy value in the UK). The net premium reserve at time $h$ is the conditional mean of the difference between the present value of future benefits and the present value of future net premiums, the conditioning event being the survivorship of the policyholder to time $h$.

## 6.1 The Prospective Approach

### Net Premium Reserves for a General Insurance Policy

Let us introduce the prospective loss random variable $_{h}L$, which is defined as follows:

$$
hL = \text{Present value}, \text{ at time } h, \text{ of all future benefits} \\
- \text{Present value}, \text{ at time } h, \text{ of all net premiums}.
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 295 -->

282 Chapter 6 Net Premium Reserves

$nL$ is defined conditionally on the policy to be in force at time $h$, that is, $T_x > h$ (or $K_x \geq h$ for discrete policies). The net premium reserve, at time $h$, for a policy on $(x)$, is defined as

$$
nV = \operatorname{E}(nL).
$$

To fix ideas let's look at a general $n$-year fully discrete insurance on $(x)$ in which

1. Net premiums are payable annually at the beginning of each policy year, the payment to be made at time $j$ being $\pi_j$, $j = 0,1,\ldots,n-1$;
2. The death benefit is payable at the end of the policy year of death, the payment to be made if death occurs during the $j$-th policy year is $b_j$, $j = 1,2,\ldots,n$;
3. The survival benefit, payable at time $n$ if the policyholder survives to time $n$, is $S$.

If the policyholder survives to time $h$, then the future benefits and premiums are those on the right hand side of the 'cut':

![img-0.jpeg](_assets/Chapter 6 Net Premium Reserves/p295-i0-img-0.jpeg)

The prospective loss random variable $nL$ (for $h = 0,1,2,\ldots,n$) is

$$
nL = \begin{cases}
b_{h+K_{x+h}+1}v^{K_{x+h}+1} - \sum_{j=0}^{K_{x+h}} \pi_{h+j}v^j &amp; K_{x+h} < n - h \\
Sv^{n-h} - \sum_{j=0}^{n-h-1} \pi_{h+j}v^j &amp; K_{x+h} \geq n - h.
\end{cases}
$$

The probability distribution of $K_{x+h}$ is

$$
\Pr(K_{x+h} = j) = _{j|} q_{x+h}, \quad \Pr(K_{x+h} \geq j) = _{j} p_{x+h}.
$$

As a result, the net premium reserve at the end of year $h$ is

$$
nV = \operatorname{E}(nL) = \sum_{j=0}^{n-h-1} b_{h+j+1}v^{j+1} \quad _{j|} q_{x+h} + S \quad _{n-h} E_{x+h} - \sum_{j=0}^{n-h-1} \pi_{h+j}v^j \quad _{j} p_{x+h}.
$$

You need not formulate $nL$ in order to calculate $nV$. Instead, calculate

1. The APV, at time $h$, of benefit payable after time $h$ ($b_h$ is excluded because we condition the survivorship to time $h$);
2. the APV, at time $h$, of all net premiums payable on or after time $h$.

The net premium reserve is then $nV = (1) - (2)$. The method of calculating net premium reserves by looking into the future is called the prospective approach.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 296 -->

6.1 The Prospective Approach

Example 6.1. Consider a 4-year fully discrete level premium special endowment insurance on (40). The death benefit during the first two years is 800. The death benefit during the remainder of the term is 1000. The survival benefit is 1200.

You are given:

(i)  $q_{40} = q_{41} = 0.08, q_{42} = q_{43} = 0.10$
(ii)  $i = 6\%$

Calculate

(a) the net premium, and
(b) the net premium reserve at the end of year 2.

Solution: We construct the following table for the distribution of  $K_{40}$ :

|  k | kP40 | k-1|q40  |
| --- | --- | --- | --- |
|  1 | 0.92 | 0.08  |
|  2 | 0.92 × 0.92 = 0.8464 | 0.92 × 0.08 = 0.0736  |
|  3 | 0.8464 × 0.9 = 0.76176 | 0.8464 × 0.1 = 0.08464  |
|  4 | 0.76176 × 0.9 = 0.685584 | 0.76176 × 0.1 = 0.076176  |

(a) We first compute the APV of future benefit:

$$
\begin{array}{l} \frac {800}{1.06} \times 0.08 + \frac {800}{1.06^{2}} \times 0.0736 + \frac {1000}{1.06^{3}} \times 0.08464 \\ + \frac {1000}{1.06^{4}} \times 0.076176 + \frac {1200}{1.06^{4}} \times 0.685584 \\ = 244.184252 + 651.656090 \\ = 895.84034 \\ \end{array}
$$

$$
\text{Also, } \bar{a}_{40:\overline{31}} = 1 + \frac{0.92}{1.06} + \frac{0.8464}{1.06^{2}} + \frac{0.76176}{1.06^{3}} = 3.2608059.
$$

The net level annual premium is  $\pi = 895.84034 / 3.2608059 = 274.7297$ .

(b)

![img-1.jpeg](_assets/Chapter 6 Net Premium Reserves/p296-i0-img-1.jpeg)

The APV, at time 2, of future benefit is

$$
\frac {1000}{1.06} \times 0.1 + \frac {1000}{1.06^{2}} \times 0.9 \times 0.1 + \frac {1200}{1.06^{2}} \times 0.9 \times 0.9 = 1039.51584.
$$

$$
\text{Also, } \bar{a}_{42:\overline{21}} = 1 + \frac{1}{1.06} \times 0.9 = 1.84905660.
$$

$$
\text{So, } _{2}V = 1039.51584 - 274.7297 \times 1.84905660 = 531.5251.
$$

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 297 -->

284 Chapter 6 Net Premium Reserves

The only two cases when you may need $hL$ are when a question asks you to compute the probability distribution or the variance of $hL$, condition on the survivorship to time $h$.

**Example 6.2.** Consider the policy in Example 6.1. Calculate $\operatorname{Var}(2L)$.

**Solution:** If $K_{42} = 0$ (with conditional probability $q_{42} = 0.1$), then

$$
{}_2L = \frac{1000}{1.06} - \pi = 668.6668.
$$

If $K_{42} = 1$ (with conditional probability ${}_{1!}q_{42} = 0.9 \times 0.1 = 0.09$), then

$$
{}_2L = \frac{1000}{1.06^2} - \pi \left(1 + \frac{1}{1.06}\right) = 356.0878.
$$

If $K_{42} \geq 2$ (with conditional probability ${}_{2P42} = 0.9 \times 0.9 = 0.81$), then

$$
{}_2L = \frac{1200}{1.06^2} - \pi \left(1 + \frac{1}{1.06}\right) = 534.0871.
$$

We get $\operatorname{E}(2L) = 531.5251$ (the slight difference is due to rounding). Also,

$$
\operatorname{E}(2L^2) = 668.6668^2 \times 0.1 + 356.0878^2 \times 0.09 + 534.0871^2 \times 0.81 = 287175.1105.
$$

So,

$$
\operatorname{Var}(2L) = 287175.1105 - 531.5251^2 = 4656.18.
$$

☐

Apart from giving you some death probabilities and asking you to compute reserves for a short-term policy, some exam questions would specify a mortality law (e.g. constant force or the Standard Ultimate Life Table), and ask you to compute reserves for a long term policy. Study the following two examples.

**Example 6.3.** A special fully discrete 20-year payment whole life insurance on (35) pays a death benefit of 1000 if death happens within 20 years. The death benefit doubles if death happens after 20 years. The net premium for the first 10 years is 20, followed by a decreased level annual net premium for the next 10 years. Mortality follows the Standard Ultimate Life Table and $i = 0.05$.

(a) Calculate the net annual premium payable at ages 45 through 54.

(b) Calculate the net premium reserve at the end of 10 years.

**Solution:**

(a) The APV, at time 0, of future benefit is

$$
\begin{aligned}
1000A_{35:20}^1 + 200_{20|}A_{35} &amp;= 1000(A_{35:20} - 20E_{35}) + 2000_{20}E_{35}A_{55} \\
&amp;= 1000(0.37981 - 0.37041) + 2000 \times 0.37041 \times 0.23524 \\
&amp;= 183.6705
\end{aligned}
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 298 -->

6.1 The Prospective Approach

For the APV, at time 0, of future premiums, we use $\ddot{a}_{35:\overline{10}|} = 8.0926$, $_{10}E_{35} = 0.61069$, and $\ddot{a}_{45:\overline{10}|} = 8.0751$.

Let $\pi$ be the premium payable at ages 45 through 54. By the equivalence principle,

$$
\begin{array}{l}
183.6705 = 20(8.0926) + 0.61069\pi(8.0751) \\
\pi = 4.42442.
\end{array}
$$

(b) To calculate the reserve at the end of 10 years, we calculate

(i) the APV, at time 10, of future benefit:

$$
\begin{array}{l}
1000A_{45:\overline{10}|}^{1} + 200_{10|}A_{45} = 1000(0.61547 - 0.60655) + 2000 \times 0.60655 \times 0.23524 \\
= 294.2896.
\end{array}
$$

(ii) the APV, at time 10, of all future premiums: $\pi \ddot{a}_{45:\overline{10}|} = 35.72747$.

So, $_{10}V = 294.2896 - 35.72747 = 258.562$.

☐

There are two observations from Example 6.3.

(1) The numbers in the question (benefit amount and duration) are set carefully so that you can make use of the $_{n}E_{x}$ columns (for different values of $n$) and $A_{x}$ column in the life table to calculate $A_{x:\overline{n}|}^{1}$ and $\ddot{a}_{x:\overline{n}|}$.

(2) Think of what would happen if you are asked to compute $_{8}V$ or $_{11}V$. It would seem that you would need to compute $_{n}E_{x}$ using $v^{n}\frac{l_{x+n}}{l_{x}}$. However, the recursive approach, to be discussed in the next section, would allow you to relate $_{8}V$ and $_{11}V$ with $_{10}V$.

The next example illustrates the calculation of reserve for a fully continuous insurance with a varying benefit function. It also shows the possibility of a negative reserve.

Example 6.4. For a decreasing 20-year term insurance issued to (40), you are given that

(i) The death benefit at time $t$ is $b_{t} = 1000\ddot{a}_{\overline{20-t}|}$ for $0 \leq t \leq 20$.

(ii) Premiums are payable continuously at a constant rate.

(iii) Mortality follows the Standard Ultimate Life Table.

(iv) Deaths are uniformly distributed over each year of age.

(v) $i = 0.05$

(a) Calculate the level premium rate.

(b) Calculate the net premium reserve at the end of 15 years for this insurance. Does the answer appear surprising?

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 299 -->

286 Chapter 6 Net Premium Reserves

Solution: Suppose that $0 \leq h \leq 20$. The APV, at time $h$, of future benefit is

$$
\begin{aligned}
\int_{0}^{20-h} b_{h+t} v^{t} \, t p_{40+h} \mu_{40+h+t} \, dt &amp;= 1000 \int_{0}^{20-h} \bar{a}_{\overline{20-h-t}} v^{t} \, t p_{40+h} \mu_{40+h+t} \, dt \\
&amp;= 1000 \int_{0}^{20-h} \frac{1 - v^{20-h-t}}{\delta} v^{t} \, t p_{40+h} \mu_{40+h+t} \, dt \\
&amp;= \frac{1000}{\ln 1.05} \int_{0}^{20-h} (v^{t} - v^{20-h}) \, t p_{40+h} \mu_{40+h+t} \, dt \\
&amp;= \frac{1000}{\ln 1.05} \left( \bar{A}_{40+h:20-h}^{1} - v^{20-h} \, _{20-h} q_{40+h} \right)
\end{aligned}
$$

(a) To compute the APV when $h = 0$, we need

$$
\bar{A}_{40:\overline{20}}^1 = \frac{i}{\delta} A_{40:\overline{20}}^1 = \frac{i}{\delta} (A_{40:\overline{20}} - _{20}E_{40}) = 1.0248(0.38126 - 0.36663) = 0.014993,
$$

$$
_{20}q_{40} = 1 - l_{60}/l_{40} = 1 - 96634.1/99338.3 = 0.027222.
$$

The APV of future benefits is $\frac{1000}{\ln 1.05} \left( 0.014993 - \frac{1}{1.05^{20}} \times 0.027222 \right) = 97.00812$.

Also, $\bar{A}_{40:\overline{20}} = 0.014993 + 0.36663 = 0.381623$ and hence

$$
\bar{a}_{40:\overline{20}} = \frac{1 - 0.381623}{\ln 1.05} = 12.67422.
$$

The level premium rate is $\pi = 97.00812/12.67422 = 7.653972$.

(b) Putting $h = 15$,

$$
\bar{A}_{55:\overline{5}}^1 = \frac{i}{\delta} (A_{55} - _{5}E_{55} A_{60}) = 1.0248(0.23524 - 0.77382 \times 0.29028) = 0.010879,
$$

$$
_{5}q_{55} = 1 - l_{60}/l_{55} = 1 - 96634.1/97846.2 = 0.012388,
$$

$$
\bar{a}_{55:\overline{5}} = \frac{1 - 0.010879 - 0.77382}{\ln 1.05} = 4.4128.
$$

Finally,

$$
\begin{aligned}
_{15}V &amp;= \frac{1000}{\ln 1.05} \left( 0.010879 - \frac{1}{1.05^5} \times 0.012388 \right) - 4.4128\pi \\
&amp;= 24.0333 - 33.77545 = -9.7422.
\end{aligned}
$$

The reserve after 15 years is negative. This means the financial obligation of the policyholder is larger than that of the insurance company. While reserve is typically positive, the unusual decreasing benefit pattern in this example results in little benefit in the final years. With a level premium, it is not surprising that the reserve is negative. A consequence is that the policyholder may refuse to pay premiums after the reserve decreases to 0.

Actually, the policy is a mortgage insurance. The decreasing death benefit is supposed to match with the outstanding balance of a mortgage. Such a policy is mandatory for people who take out a mortgage from a bank to buy a house in some countries. Failing to pay premiums can result in a loss of ownership.

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 300 -->

6.1 The Prospective Approach
287

# Net Premium Reserves for Standard Insurance Policies

In the four examples above we looked at policies with non-standard benefit and premium patterns. In what follows in this section, we consider some standard insurance policies. In all formulas, $h$ is a non-negative integer.

## (1) Fully discrete $n$-year endowment insurance of 1

From a prospective point of view,

$$
{}_{h}V = A_{x+h:\overline{n-h}} - P_{x:\overline{n}}\ddot{a}_{x+h:\overline{n-h}}.
$$

We can express the reserve purely in terms of annuities:

![img-2.jpeg](_assets/Chapter 6 Net Premium Reserves/p300-i0-img-2.jpeg)

The formula can extend to the case when **both** premiums and death benefits are payable $m$thly.

**Proof.** We simply change the insurance and premium functions into annuity functions, as follows:

$$
{}_{h}V = 1 - d\ddot{a}_{x+h:\overline{n-h}} - \left(\frac{1}{\ddot{a}_{x:\overline{n}}} - d\right)\ddot{a}_{x+h:\overline{n-h}} = 1 - \frac{\ddot{a}_{x+h:\overline{n-h}}}{\ddot{a}_{x:\overline{n}}}.
$$

There is an important variant of the policy above. For a fully discrete whole life insurance of 1 on $(x)$,

$$
{}_{h}V = 1 - \frac{\ddot{a}_{x+h}}{\ddot{a}_{x}}.
$$

(The reserves can also be expressed purely in terms of insurance functions or even net premium functions. See #10 which is an important exercise.)

One consequence of the formula above is that if we have a constant force of mortality, then ${}_{h}V = 0$ for any $h$ for the whole life policy because $\ddot{a}_{x+h} = \ddot{a}_{x}$. The verbal explanation is that since lifetime is memoryless, ${}_{0}V = {}_{h}V$, and since ${}_{0}V = 0$, we must have ${}_{h}V = 0$.

**Example 6.5.** Let ${}_{h}V_{x}$ be the time-$h$ reserve for a fully discrete whole life insurance of 1 on $(x)$. If

$$
1 - A_{60} = A_{60} - A_{50} = A_{50} - A_{40},
$$

find the values of ${}_{10}V_{40}$, ${}_{20}V_{40}$ and ${}_{10}V_{50}$.

**Solution:** By using $A_{u} = 1 - d\ddot{a}_{u}$, we can rewrite the given equation as

$$
\ddot{a}_{60} = \ddot{a}_{50} - \ddot{a}_{60} = \ddot{a}_{40} - \ddot{a}_{50}.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 301 -->

288 Chapter 6 Net Premium Reserves

(The reason to do so is to get rid of the “1” in the first equation.) Now the first equation $\ddot{a}_{60} = \ddot{a}_{50} - \ddot{a}_{60}$ gives $\ddot{a}_{60} = \frac{1}{2}\ddot{a}_{50}$.

This means $_{10}V_{50} = 1 - \frac{\ddot{a}_{60}}{\dot{a}_{50}} = 1 - \frac{1}{2} = \frac{1}{2}$.

Then from the second equation $\ddot{a}_{50} - \ddot{a}_{60} = \ddot{a}_{40} - a_{50}$, we get $\ddot{a}_{40} = 2\ddot{a}_{50} - \ddot{a}_{60} = \frac{3}{2}\ddot{a}_{50}$.

As a result, $_{10}V_{40} = 1 - \frac{\ddot{a}_{50}}{\dot{a}_{40}} = 1 - \frac{2}{3} = \frac{1}{3}$.

Finally, $_{20}V_{40} = 1 - \frac{\ddot{a}_{60}}{\dot{a}_{40}} = 1 - \frac{\ddot{a}_{60}}{\dot{a}_{50}}\frac{\ddot{a}_{50}}{\dot{a}_{40}} = 1 - \frac{1}{2} \times \frac{2}{3} = \frac{2}{3}$.

☐

The prospective loss random variable of an $n$-year endowment has a particularly simple structure and we can even express $\operatorname{Var}({}_hL)$ in terms of insurance and annuity functions.

**Example 6.6.** \*Consider a fully discrete $n$-year endowment insurance of 1 on $(x)$.

(a) Express ${}_hL$ in terms of $K_{x+h}$.

(b) Hence, find $\operatorname{Var}({}_hL)$.

**Solution:**

(a) ${}_hL = \left\{ \begin{array}{cl} v^{K_{x+h}+1} - P_{x:\overline{n}}\ddot{a}_{\overline{K_{x+h}+1}} &amp; K_{x+h} = 0,1,\ldots,n-h-1 \\ v^{n-h} - P_{x:\overline{n}}\ddot{a}_{\overline{n-h}} &amp; K_{x+h} \geq n-h. \end{array} \right.$

We can rewrite ${}_hL$ as

$$
{}_hL = v^{(K_{x+h}+1)\wedge(n-h)} - P_{x:\overline{n}}\ddot{a}_{\overline{(K_{x+h}+1)\wedge(n-h)}} = \left(1 + \frac{P_{x:\overline{n}}}{d}\right) v^{(K_{x+h}+1)\wedge(n-h)} - \frac{P_{x:\overline{n}}}{d}.
$$

(b) $\operatorname{Var}\left[\left(1 + \frac{P_{x:\overline{n}}}{d}\right)v^{(K_{x+h}+1)\wedge(n-h)}\right] = \left(1 + \frac{P_{x:\overline{n}}}{d}\right)^{2}\operatorname{Var}(v^{(K_{x+h}+1)\wedge(n-h)})$

$$
= \frac{{}^{2}A_{x+h:n-h} - (A_{x+h:n-h})^{2}}{(d\ddot{a}_{x:\overline{n}})^{2}}
$$

Does this formula look familiar? Actually you have seen it before! When $h = 0$,

$$
\operatorname{Var}\left[\left(1 + \frac{P_{x:\overline{n}}}{d}\right)v^{(K_{x}+1)\wedge n}\right] = \frac{{}^{2}A_{n:\overline{n}} - (A_{x:\overline{n}})^{2}}{(d\ddot{a}_{x:\overline{n}})^{2}}
$$

is just the variance of the loss-at-issue random variable.

☐

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 302 -->

6.1 The Prospective Approach
289

(2) Fully discrete $m$-payment year $n$-year endowment insurance of 1 (where $m < n$)

Denote the premium for this policy by $mP_{x:\overline{n}}$.

$$
h V = \left\{ \begin{array}{l l} A _ {x + h: \overline {{n - h}}} - m P _ {x: \overline {{n}}} \bar {a} _ {x + h: \overline {{m - h}}} &amp; h < m < n \\ A _ {x + h: \overline {{n - h}}} &amp; m \leq h < n \\ 1 &amp; h = n. \end{array} \right.
$$

However, the formula above cannot be simplified further.

(3) $m$-payment year $n$-year term insurance of 1

Denote the premium for this policy by $mP_{x:\overline{n}}^{1}$. For $m < n$,

$$
h V = \left\{ \begin{array}{l l} A _ {x + h: \overline {{n - h}}} ^ {1} - m P _ {x: \overline {{n}}} ^ {1} - \bar {a} _ {x + h: \overline {{m - h}}}} &amp; h < m < n \\ A _ {x + h: \overline {{n - h}}} ^ {1} &amp; m \leq h < n \\ 0 &amp; h = n. \end{array} \right.
$$

However, the formula above cannot be simplified further. If $m = n$, such that the payment term is the same as the term of the policy, then get the reserve for an $n$-year term insurance:

$$
h V = \left\{ \begin{array}{l l} A _ {x + h: \overline {{n - h}}} ^ {1} - P _ {x: \overline {{n}}} ^ {1} \bar {a} _ {x + h: \overline {{n - h}}}} &amp; h < n \\ 0 &amp; h = n. \end{array} \right.
$$

**Important Warning:** The variance of $hL$ for an $n$-year term insurance of 1 issued to $(x)$ does not admit a simple structure. Similar to Section 5.3,

$$
\operatorname {Var} (h L) \neq \frac {^ 2 A _ {x + h : \overline {{n - h}}} ^ {1} - (A _ {x + h : \overline {{n - h}}} ^ {1}) ^ {2}}{(d \bar {a} _ {x : \overline {{n}}}) ^ {2}}.
$$

One way to find the variance is to proceed as in Example 6.2.

(4) Net premium reserves for fully continuous policies

All formulas we discussed have obvious fully continuous analogy. For example, for a fully continuous $n$-year endowment insurance of 1 on $(x)$, the net premium reserve at time $h$ is

$$
h V = \bar {A} _ {x + h: \overline {{n - h}}} - \bar {P} (\bar {A} _ {x: \overline {{n}}}) \bar {a} _ {x + h: \overline {{n - h}}} = 1 - \frac {\bar {a} _ {x + h : \overline {{n - h}}}}{\bar {a} _ {x : \overline {{n}}}}, \text{ for } \bar {P} (\bar {A} _ {x: \overline {{n}}}) = \bar {A} _ {x: \overline {{n}}} / \bar {a} _ {x: \overline {{n}}}.
$$

(5) Net premium reserves based on $m$-thly net premiums

Consider an $n$-year endowment of 1 on $(x)$, with a death benefit payable at the end of the year of death. Premiums are payable in $m$-thly installments at the beginning of each $m$-thly period. From the discussion of the previous chapter, each fractional premium is

$$
\frac {1}{m} P _ {x: \overline {{n}}} ^ {(m)} = \frac {1}{m} \frac {A _ {x : \overline {{n}}}}{\bar {a} _ {x : \overline {{n}} ^ {\prime}}}.
$$

The net premium reserve at the end of $h$ years is $hV = A_{x + h: \overline{n - h}} - P_{x: \overline{n}}^{(m)} \bar{a}_{x + h: \overline{n - h}}^{(m)}$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 303 -->

290 Chapter 6 Net Premium Reserves

**Example 6.7.** Consider a 20-year endowment insurance of 1000 on (41). The death benefit is payable at the end of the year of death, and premiums are payable quarterly. Calculate $_{10}V$ based on the following:

(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$
(iii) Deaths are uniformly distributed over each year of age.

**Solution:** First we compute the premium of the policy: $A_{41:\overline{20}} = 0.38167$, $\bar{a}_{41:\overline{20}} = 12.9850$,

$$
\begin{aligned}
\bar{a}_{41:\overline{20}}^{(4)} &amp;= \alpha(4)\bar{a}_{41:\overline{20}} - \beta(4)(1 - _{20}E_{41}) \\
&amp;= 1.00019(12.9850) - 0.38272(1 - 0.36558) = 12.74466.
\end{aligned}
$$

Therefore, $1000P_{41:\overline{20}}^{(4)} = \frac{381.67}{12.74466} = 29.94744$.

Then we find the insurance and annuity functions at age 51: $A_{51:\overline{10}} = 0.61670$, $\bar{a}_{51:\overline{10}} = 8.0494$,

$$
\bar{a}_{51:\overline{10}}^{(4)} = 1.00019(8.0494) - 0.38272(1 - 0.60050) = 7.898033.
$$

Finally, $_{10}V = 616.7 - 29.94744 \times 7.898033 = 380.1741$. ☐

## (6) Other standard policies

As you may guess, there are many other standard policies that we have not considered. We shall ask you to write down the prospective formulas of the net premium reserves for the semi-continuous policy as exercise.

## 6.2 The Recursive Approach

In this section we study the progress of net premium reserves. Our goal is to write down a recursion relation for $_{h}V$ and $_{h+1}V$ for fully discrete insurance policies. The fully continuous case will be discussed in Exam ALTAM.

### 6.2.1 The Basic Form of Recursion Relation for Net Premium Reserves

To build a relation between $_{h}V$ and $_{h+1}V$, we start with the definition

$_{h}V = \mathrm{APV}$, at time $h$, of future benefit—APV, at time $h$, of all future net premiums and

$_{h+1}V = \mathrm{APV}$, at time $h + 1$, of future benefit—APV, at time $h + 1$, of all future net premiums.

As can be seen from the following figure, it follows from the same logic of

$$
A_{x+h:\overline{n-h}} = vq_{x+h} + vp_{x+h}A_{x+h+1:\overline{n-h-1}} \quad \text{and} \quad \bar{a}_{x+h:\overline{n-h}} = 1 + vp_{x+h}\bar{a}_{x+h+1:\overline{n-h-1}}
$$

that we have

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 304 -->

6.2 The Recursive Approach

APV, at time $h$, of future benefit

$$
= b_{h+1} v q_{x+h} + v p_{x+h} \times (\text{APV, at time } h+1, \text{ of future benefit})
$$

and

APV, at time $h$, of all future net premiums

$$
= \pi_h + v p_{x+h} \times (\text{APV, at time } h+1, \text{ of all future net premium}).
$$

![img-3.jpeg](_assets/Chapter 6 Net Premium Reserves/p304-i0-img-3.jpeg)
APV, at time $h$, of all future net premiums

As a result, by the definition of $hV$,

$$
\begin{aligned}
hV &amp;= b_{h+1} v q_{x+h} + v p_{x+h} \times (\text{APV, at time } h+1, \text{ of future benefit}) \\
&amp;\quad - \pi_h - v p_{x+h} \times (\text{APV, at time } h+1, \text{ of all future net premiums}) \\
&amp;= b_{h+1} v q_{x+h} - \pi_h + v p_{x+h} \times h+1 V.
\end{aligned}
$$

## Recursion Relation for Net Premium Reserves

$$
(hV + \pi_h)(1 + i) = b_{h+1} q_{x+h} + p_{x+h} h+1 V
$$

We arrange the formula in this particular form because of the following interpretation:

Consider the $(h+1)$-th policy year. The policyholder is still alive at time $h$.

1. At time $h$, just before the premium is due, the insurer has a reserve of $hV$ for the policy. After receiving the premium, the insurer has a total of $hV + \pi_h$ for the policy. The sum $hV + \pi_h$ is called the *initial reserve* for the $(h+1)$-th year, and $h+1V$ is the *terminal reserve* for the $(h+1)$-th year.

2. The initial reserve earns interest at rate $i$ and hence the insurer has $(hV + \pi_h)(1 + i)$ at time $h+1$, prior to paying benefits, if there is any.

3. At time $h+1$, the policyholder may have died. In this case the insurer needs to pay $b_{h+1}$. If the policyholder survives, then the insurer needs to hold a reserve of $h+1V$. On average, the insurer needs $b_{h+1} q_{x+h} + p_{x+h} h+1 V$.

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 305 -->

292
Chapter 6 Net Premium Reserves

Inflow
Premium income: $(bV + \pi b)i$
![img-4.jpeg](_assets/Chapter 6 Net Premium Reserves/p305-i0-img-4.jpeg)
Outflow
Survives (with prob $p_{s+b}$): $b+1V$
Dies (with prob $q_{s+b}$): $b_{b+1}$

So, the recursion relation of net premium reserves simply says that on average, inflow and outflow balance each other!

Example 6.8. Consider the set up in Example 6.3. From the Standard Ultimate Life Table,

$$
q_{43} = 0.000656, \quad q_{44} = 0.000710, \quad q_{45} = 0.000771.
$$

Calculate the net premium reserves at the end of the $8^{\text{th}}$ year and the $11^{\text{th}}$ year.

Solution: From part (b) of Example 6.3, we have obtained ${}_{10}V = 258.562$. By the recursion relation,

$$
\begin{array}{l}
(qV + 20)(1.05) = 1000q_{44} + p_{44} \ 10V \\
(qV + 20)(1.05) = 0.71 + 0.99929 \times 285.562 \\
\end{array}
$$

On solving, we get ${}_{9}V = 226.7509$. Similarly,

$$
\begin{array}{l}
(8V + 20)(1.05) = 1000q_{43} + p_{43} \ 9V \\
(8V + 20)(1.05) = 0.656 + 0.999344 \times 226.7509 \\
\end{array}
$$

On solving, we get ${}_{8}V = 196.436$. Finally,

$$
\begin{array}{l}
(10V + \pi)(1.05) = 1000q_{45} + p_{45} \ 11V \\
(258.562 + 4.4244)(1.05) = 0.771 + 0.999229 \times 11V \\
\end{array}
$$

On solving, we get ${}_{11}V = 275.577$.

## 6.2.2 Forward Recursion: Fackler’s Accumulation Formula

In Example 6.8 we illustrated both the backward and forward recursion. In the backward recursion we travel from ${}_{10}V$ to ${}_{9}V$, and then from ${}_{9}V$ to ${}_{8}V$. To calculate reserves for a policy with a finite term, one can start from the time to maturity $n$ with a suitable terminal condition. Depending on whether the policy is an endowment or a term insurance,

$$
{}_nV = \begin{cases}
S &amp; \text{(for endowment)} \\
0 &amp; \text{(for term life)}
\end{cases}
$$

Then one travels backward using the recursion, until one finally reach ${}_{0}V$ (which must be 0).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 306 -->

6.2 The Recursive Approach

However, whole life policies have no time to maturity. In this case, one can arrange the recursion relation in the following form:

![img-5.jpeg](_assets/Chapter 6 Net Premium Reserves/p306-i0-img-5.jpeg)

One then starts the recursion from  $_0V = 0$ , and then travels to  $_1V$ ,  $_2V$  and so on.

Sometimes it is more convenient to rewrite the recursion in a form without  $p_{x + h}$ :

![img-6.jpeg](_assets/Chapter 6 Net Premium Reserves/p306-i1-img-6.jpeg)

Before we discuss what "net amount at risk" means, let us look at an example of how the two variant forms of the recursion relation can be used.

# Example 6.9. [Course 3 2005 Nov #30]

For a fully discrete whole life insurance of 1000 on (45), you are given:

|  h | hV | q45+h  |
| --- | --- | --- |
|  22 | 235 | 0.015  |
|  23 | 255 | 0.020  |
|  24 | 272 | 0.025  |

Calculate  $_{25}V$ .

(A) 279

(B) 282

(C) 284

(D) 286

(E) 288

Solution: Denote the net level premium by  $\pi$ . Letting  $h = 22$

$$
(235 + \pi) (1 + i) = 255 + (1000 - 255) \times 0.015 = 266.175.
$$

Letting  $h = 23$

$$
(255 + \pi) (1 + i) = 272 + (1000 - 272) \times 0.02 = 286.56.
$$

Upon subtraction,

$$
20(1 + i) = 20.385,
$$

giving  $i = 1.925\%$ . Putting this back into the second equation, we get  $\pi = 26.1479$ . Finally, we use Fackler's accumulation formula to get

$$
{ } _ { 2 5 } V = \frac { ( 2 7 2 + 2 6 . 1 4 7 9 ) ( 1 . 0 1 9 2 5 ) - 0 . 0 2 5 \times 1 0 0 0 } { 0 . 9 7 5 } = 2 8 6 . 0 3 8 2 ,
$$

which is closest to (D).

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 307 -->

294 Chapter 6 Net Premium Reserves

## 6.2.3 The Net Amount at Risk

For the $(h + 1)$-th policy year, which spans the time interval $[h, h + 1)$, we have defined

- $h + 1V$: the terminal net premium reserve of the policy year
- $(hV + \pi_h)$: the initial net premium reserve of the policy year
- $(b_{h + 1} - _{h + 1}V)$: the net amount at risk (or death strain at risk) of the policy year

The reason behind the name of the final item is as follows. For convenience, assume $b_{h+1} > _{h+1}V$.

Consider a policy in force at time $h$. The insurer does two things to hedge mortality risk.

1. The insurer first sets aside an amount of $v_{h+1}V$. After 1 year, the company would have $v_{h+1}V$ no matter if the policyholder is alive or dead after one year.
2. The insurer also purchases, on behalf of the policyholder, a 1-year term insurance (from another insurer) of $(b_{h+1} - _{h+1}V)$. The cost of this term insurance is $(b_{h+1} - _{h+1}V)vq_{x+h}$.

If the policyholder survives to $h + 1$, then the insurer has exactly $_{h+1}V$ because the term policy expires worthless. If the policyholder dies, then the insurance company has

$$
\begin{array}{r c l}
{}_{h+1}V &amp; + &amp; (b_{h+1} - _{h+1}V) \\
&amp; &amp; \text{(from 1-year term policy)}
\end{array}
= b_{h+1}
$$

which is the amount of the death benefit. As a result, the insurer can pay the beneficiary in full. So, the recursive equation rearranged as

$$
{}_hV + \pi_h = v_{h+1}V + (b_{h+1} - _{h+1}V)vq_{x+h}
$$

simply says that the initial reserve is exactly enough to pay for the cash account $v_{h+1}V$ and the 1-year term policy. Noticing that we have split the initial reserve into a deterministic account and a term policy with benefit $(b_{h+1} - _{h+1}V)$, we see that $(b_{h+1} - _{h+1}V)$ is the actual amount that is at risk (because it may be paid or may be not).

## 6.3 Interim Reserve

In all the examples we have gone through, $h$ was not in between two premium dates. What if you are asked to compute the reserve at time 2.4 for the 4-year fully discrete policy in Example 6.1?

![img-7.jpeg](_assets/Chapter 6 Net Premium Reserves/p307-i0-img-7.jpeg)

The APV, at time 2.4, of future benefit is

$$
1000v^{0.6}_{0.6}q_{42.4} + 1000v^{1.6}_{0.6}p_{42.4} q_{43} + 1200v^{1.6}_{1.6}p_{42.4}.
$$

The APV, at time 2.4, of future net premiums is $\pi v^{0.6}_{0.6}p_{42.4}$. By the definition of reserve, the reserve at time 2.4 is the difference of the two APVs above.

© ACTFY. Learning

FAM-L Study Manual 2022



<!-- page 308 -->

6.3 Interim Reserve
295

# Example 6.10.

(a) Calculate $_{2.4}V$, using the UDD assumption.
(b) Repeat, using the constant force assumption.

## Solution:

(a) The APV of future benefits is

$$
1000v^{0.6}_{0.6}q_{42.4} + 1000v^{1.6}_{0.6}p_{42.4} q_{43} + 1200v^{1.6}_{0.6}p_{42.4} p_{43}.
$$

Under UDD,

$$
_{0.6}p_{42.4} = \frac{p_{43}}{_{0.4}p_{42}} = \frac{p_{43}}{1 - 0.4q_{42}} = \frac{0.9}{1 - 0.4(0.1)} = 0.9375.
$$

So, the APV of future benefit is

$$
1000\left(\frac{0.0625}{1.06^{0.6}} + \frac{0.9375 \times 0.1}{1.06^{1.6}}\right) + 1200\frac{0.9375 \times 0.9}{1.06^{1.6}} = 1068.128411.
$$

The APV of net premiums is $274.7297 \times \frac{0.9375}{1.06^{0.6}} = 248.71007$.

So, $_{2.4}V = 1068.128411 - 248.71007 = 819.4183$.

(b) Under constant force, $_{0.6}p_{42.4} = (p_{42})^{0.6} = 0.9^{0.6} = 0.9387404$. The APV of future benefit is

$$
1000\left(\frac{0.0612596}{1.06^{0.6}} + \frac{0.9387404 \times 0.1}{1.06^{1.6}}\right) + 1200\frac{0.9387404 \times 0.9}{1.06^{1.6}} = 1068.264008.
$$

The APV of net premiums is $274.7297 \times \frac{0.9387404}{1.06^{0.6}} = 249.03914$.

So, $_{2.4}V = 1068.264008 - 249.03914 = 819.2249$, which is not much different from the value calculated under UDD.

You may wonder why we would be interested in calculating interim reserves. Practically speaking, an insurance company would usually have to calculate reserves for all its in force policies on fixed calendar dates. Only by coincidence would this be an integer policy duration!

It is possible to express $_{h+s}V$ (where $0 < s < 1$) in terms of $_{h}V$ and / or $_{h+1}V$ for fully discrete insurance policies by using the recursive approach. Firstly, we consider a policy that is in force at time $h$. At time $h+s$, the initial reserve has grown to $({}_{h}V + \pi_{h})(1 + i)^{s}$. If the policyholder survives to $h+s$, then the insurance company would need a reserve of $_{h+s}V$. On the other hand, if the policyholder dies in $(h,h+s)$, then a death benefit of $b_{h+1}$ would be paid at time $h+1$ (Not $h+s$! Note the effect of discounting!). See the following figure:

![img-8.jpeg](_assets/Chapter 6 Net Premium Reserves/p308-i0-img-8.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 309 -->

296 Chapter 6 Net Premium Reserves

This means we have
$$
(hV + \pi_h)(1 + i)^s = v^{1 - s} b_{h+1} \, s q_{x+h} + s p_{x+h} \, h+s V.
$$

For example, in Example 6.10(a), $_2V = 531.5250$, $_{0.4}q_{42} = 0.4q_{42} = 0.04$,
$$
_{2.4}V = \frac{(531.5250 + 274.7297)(1.06)^{0.4} - 1000(0.04)/1.06^{0.6}}{1 - 0.04} = 819.4183.
$$

Similarly, if we consider a policy that is in force at time $h + s$,

Premium income: 0
Interest income: $_{h+s}V[(1 + i)^{1-s} - 1]$

Survives to time $h + 1$
(with prob $_{1-s}p_{x+h+s}$): $_{h+1}V$

Dies in $(h + s, h + 1]$
(with prob $_{1-s}q_{x+h+s}$): $b_{h+1}$

By using the same reasoning, we have
$$
_{h+s}V(1 + i)^{1-s} = b_{h+1} \, 1-s q_{x+h+s} + 1-s p_{x+h+s} \, h+1 V.
$$

Notice that the above does not hold for $s = 0$: there is a jump at 0 from $_{h}V$ to $_{h}V + \pi_h$.

**Interim Reserve**

For $h$ and $h + 1$ being premium payment dates and $0 < s \leq 1$,
$$
(hV + \pi_h)(1 + i)^s = v^{1-s} b_{h+1} \, s q_{x+h} + s p_{x+h} \, h+s V
$$
$$
_{h+s}V(1 + i)^{1-s} = b_{h+1} \, 1-s q_{x+h+s} + 1-s p_{x+h+s} \, h+1 V

![img-9.jpeg](_assets/Chapter 6 Net Premium Reserves/p309-i0-img-9.jpeg)

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 310 -->

6.3 Interim Reserve
297

The graph of $_{2+s}V$ under the UDD and the constant force assumption is shown for convenience. It suggests that $_{h+s}V$ is approximately (though not exactly) linear in $0 \leq s \leq 2$, with the two end points being:

$$
\text{Initial reserve} = {}_hV + \pi_h, \quad \text{Terminal reserve} = {}_{h+1}V.
$$

A common practice is thus to use the linear interpolation between the initial and terminal reserves to approximate the interim reserve:

$$
{}_{h+s}V \approx (1 - s)({}_hV + \pi_h) + s_{h+1}V = (1 - s){}_hV + s_{h+1}V + (1 - s)\pi_h.
$$

The term $(1 - s)\pi_h$ is called the **unearned net premium** because of the following interpretation. At time $s$, only $s\pi_h$ should have been earned by the insurance company for the coverage in $(h, h + s)$. The remaining $(1 - s)\pi_h$, while already received, should be treated as the asset of the policyholder and be placed in the reserve. Of course this argument is only an approximation because it ignores interest effect and more importantly the possibility of death. It is not hard to show that

$$
{}_{h+s}V = \frac{1}{{}_sE_{x+h}} \left[ ({}_hV + \pi_h) \frac{s|1 - sq_{x+h}}{q_{x+h}} + {}_{h+1}Vvp_{x+h} \left(1 - \frac{s|1 - sq_{x+h}}{q_{x+h}}\right) \right].
$$

Under UDD, it is immediate that $_{s|1 - s}q_{x + h} = (1 - s)q_{x + h}$ and hence

$$
\begin{aligned}
{}_{h+s}V &amp;= \frac{({}_hV + \pi_h)(1 - s) + {}_{h+1}Vvp_{x + hs}}{{}_sE_{x + h}} \\
&amp;= ({}_hV + \pi_h)\frac{(1 + i)^s}{{}_sp_{x + h}} (1 - s) + {}_{h+1}Vv^{1 - s}{}_{1 - sp_{x + h + s}}s
\end{aligned}
$$

which is typically very close to $(1 - s)({}_hV + \pi_h) + s_{h+1}V$. (This would be exactly the case if $i = {}_sq_{x + h} = 0$.) For example, the linear approximation

$$
{}_{2.4}V \approx 0.6 \times (531.5250 + 274.7297) + 0.4 \times 838.47815 = 819.1441
$$

is very close to the exact value calculated under UDD in Example 6.10(a).

> **Warning**: The formula above for UDD is just to give you some intuition about why the linear approximation works well and you should not remember the formula. Use the recursion or prospective approach to calculate the exact value if needed!

The case of $m$-thly premiums can be handled similarly.

> **Example 6.11.** Consider a 10-year term insurance of 1000 on (55). The death benefit is payable at the end of every half year. Level net premiums are payable quarterly. You are given:
>
> (i) $i = 0.05$
> (ii) $1000A^{(2)}{}_{55:\overline{10}} = 97.207485$ and $\ddot{a}_{55:\overline{10}}^{(4)} = 7.5665475$
> (iii) $1000A^{(2)}{}_{60:\overline{5}} = 69.524917$ and $\ddot{a}_{60:\overline{5}}^{(4)} = 4.3122752$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 311 -->

298 Chapter 6 Net Premium Reserves

(iv) $q_{59} = 0.01261812$ and $q_{60} = 0.01376044$

Approximate, using the assumption of uniform distribution of deaths over each year of age, the reserve at time $t$ for

(a) $t = 5\frac{1}{6}$; (b) $t = 4\frac{3}{4}$; (c) $t = 4\frac{5}{6}$.

**Solution:** The quarterly premium is $\frac{97.207485}{4 \times 7.5665475} = 3.2117516$. The reserve after 5 years is

$$
{}_5V = 69.524917 - 3.2117516 \times 4(4.3122752) = 14.12508991.
$$

(a) Assuming UDD, $_{1/6}q_{60} = \frac{1}{6}q_{60} = \frac{1}{6} \times 0.01376044 = 0.002293406$. By the recursion relation for interim reserve,

$$
\begin{aligned}
&amp;({}_5V + 3.2117516)(1.05)^{1/6} = \frac{1000}{1.05^{1/2 - 1/6}} \times 0.002293406 + 0.997706593 \quad {}_{5\frac{1}{6}}V \\
&amp;_{5\frac{1}{6}}V = 15.2569755.
\end{aligned}
$$

(b) Assuming UDD, $_{1/4}p_{59.75} = \frac{p_{59}}{3/4p_{59}} = \frac{1 - 0.01261812}{1 - 0.75(0.01261812)} = 0.99681533$. By the recursion relation for reserves, and noting that a premium is due on $t = 4.75$,

$$
\begin{aligned}
&amp;(_{4.75}V + 3.2117516)(1.05)^{1/4} = 1000 \times 0.00318467 + 0.99681533 \quad {}_{5}V \\
&amp;_{4.75}V = 13.843716.
\end{aligned}
$$

(c) Assuming UDD, $_{1/6}p_{59\frac{5}{6}} = \frac{p_{59}}{5/6p_{59}} = \frac{1 - 0.01261812}{1 - 5(0.01261812)/6} = 0.997874631$. By the recursion relation for interim reserve,

$$
{}_{4\frac{5}{6}}V(1.05)^{1/6} = 1000 \times 0.002125369 + 0.997874631 \quad {}_{5}V \quad \Rightarrow \quad {}_{4\frac{5}{6}}V = 16.08907.
$$

Other kinds of approximation method exist. For example, if you are given $1000A^{(2)}\frac{1}{61:\overline{4}} = 59.898169$ and $\bar{a}_{61:\overline{4}}^{(4)} = 3.5508764$, then you can calculate

$$
{}_6V = 59.898169 - 3.2117516 \times 4(3.5508764) = 14.2800372.
$$

Afterwards, you can apply linear interpolation to get

$$
{}_{5\frac{1}{6}}V \approx \frac{5}{6} {}_5V + \frac{1}{6} {}_6V + \left(1 - \frac{4}{6}\right)(3.2117516) = 15.221498.
$$

The reason to multiply the quarterly premium by $1 - \frac{4}{6}$ is because each quarterly year corresponds to a time length of $\frac{1}{4}$, and hence only $\frac{1/6}{1/4} = \frac{4}{6}$ of the quarterly premium is earned. The remaining portion of $1 - \frac{4}{6} = \frac{1}{3}$ of the premium should be kept in the reserve.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 312 -->

6.4 Exercise 6
299

# 6.4 Exercise 6

## Section 6.1 The Prospective Approach

1. *(2001 Nov #25) For a special fully continuous whole life insurance on (65):*

(i) The death benefit at time $t$ is $b_t = 1,000e^{0.04t}$, $t \geq 0$
(ii) Level net premiums are payable for life.
(iii) $\mu_{65 + t} = 0.02$, $t \geq 0$
(iv) $\delta = 0.04$

Calculate the net premium reserve at the end of year 2.

(A) 0
(B) 29
(C) 37
(D) 61
(E) 83

2. *(2006 Nov #34) For a special fully discrete 20-year endowment insurance on (40):*

(i) The death benefit is 1000 for the first 10 years and 2000 thereafter. The pure endowment benefit is 2000.
(ii) The net annual premium, determined using the equivalence principle, is 40 for each of the first 10 years and 100 for each year thereafter.
(iii) $q_{40 + k} = 0.001k + 0.001$, $k = 8, 9, \ldots, 13$
(iv) $i = 0.05$
(v) $\check{a}_{51:8} = 7.1$

Calculate the $10_{\mathrm{th}}$ year terminal reserve using the net premiums.

(A) 490
(B) 500
(C) 530
(D) 550
(E) 560

3. Consider a fully discrete 25-year endowment insurance of 1000 issued to (52). You are given:

(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$

Calculate

(a) the net premium reserve at time 5;
(b) the variance of the prospective loss random variable at time 5.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 313 -->

300 Chapter 6 Net Premium Reserves

4. ☑ (2005 Nov #2) For a whole life insurance of 1 on $(x)$, you are given:

(i) Benefits are payable at the moment of death.

(ii) Level premiums are payable at the beginning of each year.

(iii) Deaths are uniformly distributed over each year of age.

(iv) $i = 0.10$

(v) $\bar{a}_x = 8$ and $\bar{a}_{x+10} = 6$

Calculate the $10^{\text{th}}$ year terminal net premium reserve for this insurance.

(A) 0.18
(B) 0.25
(C) 0.26
(D) 0.27
(E) 0.30

5. ☑ (2002 Nov #38) A large machine in the ABC Paper Mill is 25 years old when ABC purchases a 5-year term insurance paying a benefit in the event the machine breaks down. Given:

(i) Annual net premiums of 6643 are payable at the beginning of the year.

(ii) A benefit of 500,000 is payable at the moment of breakdown.

(iii) Once a benefit is paid, the insurance contract is terminated.

(iv) Machine breakdowns according to $l_x = 100 - x$.

(v) $i = 0.06$

Calculate the reserve for this insurance at the end of the third year.

(A) -91
(B) 0
(C) 163
(D) 287
(E) 422

6. ☑ (Modified from 2001 May #38) Lottery Life issues a special fully discrete whole life insurance on (25):

(i) At the end of the year of death there is a random drawing. With probability 0.2, the death benefit is 1000. With probability 0.8, the death benefit is 0.

(ii) At the start of each year, including the first, while (25) is alive, there is a random drawing. With probability 0.8, the level premium $\pi$ is paid. With probability 0.2, no premium is paid.

(iii) The random drawings are independent.

(iv) Mortality follows the Standard Ultimate Life Table.

(v) $i = 0.05$

(vi) $\pi$ is determined using the equivalence principle.

Calculate the reserve at the end of year 10.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 314 -->

6.4 Exercise 6
301

7. ☑ (Modified from 2007 May #3) For a fully discrete whole life insurance of 1,000 on the select life [60]:

(i) Ultimate mortality follows the Standard Ultimate Life Table.
(ii) The select period is 3 years.
(iii) $i = 0.005$
(iv) $A_{[60]} = 0.3086$

Calculate the net premium reserve at the end of year 5 for this insurance.

8. ☑ (2006 Nov #3) For a fully discrete whole life insurance of 1000 on (50), you are given:

(i) $1000P_{50} = 25$
(ii) $1000A_{61} = 440$
(iii) $1000q_{60} = 20$
(iv) $i = 0.06$

Calculate the net premium reserve for this policy at time 10.

(A) 170
(B) 172
(C) 174
(D) 176
(E) 178

9. ☑ (2005 Nov #36) For a fully continuous whole life insurance of 1 on (30), you are given:

(i) The force of mortality is 0.05 in the first 10 years and 0.08 thereafter.
(ii) $\delta = 0.08$

Calculate the net premium reserve at time 10 for this insurance.

(A) 0.144
(B) 0.155
(C) 0.166
(D) 0.177
(E) 0.188

10. ☑ Show that for a fully discrete $n$-year endowment of 1,

$$
{}_{h}V = \frac{A_{x+h:n-h} - A_{x:n}}{1 - A_{x:n}} = \frac{P_{x+h:n-h} - P_{x:n}}{P_{x+h:n-h}} + d.
$$

This formula shows that for an $n$-year endowment, the reserve can be expressed purely in terms of insurances and also purely in terms of premiums.

11. ☑ For a fully discrete four-year term life insurance of 1000 on (56), you are given:

(i) $i = 0.05$
(ii) $q_{56+k} = 0.08 + 0.005k$

Let ${}_{2}L$ be the prospective loss random variable at time 2, conditionally defined on $T_{56} \geq 2$.

(a) Calculate the net premium for the policy.
(b) Calculate the net premium reserve at the end of year 2
(c) Calculate $\operatorname{Var}({}_{2}L)$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 315 -->

302
Chapter 6 Net Premium Reserves

12. ☑ For a special 1.5-year term insurance policy on (65), you are given:

(i) Death benefits are payable at the end of the half-year of death.

(ii) The amount of the death benefit is 1000 for the first half-year and increases by 1000 per half-year thereafter.

(iii) $q_{65} = 0.0213$ and $q_{66} = 0.0233$

(iv) Deaths are assumed to follow a uniform distribution between integral ages.

(v) $i^{(2)} = 0.06$

(vi) $P$ is the level premium payable at the beginning of each half-year.

(a) Calculate $P$ by the equivalence principle.

(b) Calculate the net premium reserve at time 1 and time 0.5.

(c) Let $hL$ be the time-$h$ prospective loss random variable. Calculate $\operatorname{Var}(1L)$ and $\operatorname{Var}(0.5L)$.

(d) Calculate $\Pr(0.5L > 2000)$.

13. ☑ (2007 May #19) For a whole life insurance of 1 on (40), you are given:

(i) $i = 0.06$

(ii) $p_{50} = p_{51} = p_{52}$

(iii) The net premium reserves for this policy at time 10 and 13 are equal.

(iv) $\bar{a}_{50} = 10.0$

Calculate $p_{50}$.

(A) 0.942
(B) 0.946
(C) 0.950
(D) 0.954
(E) 0.958

14. ☑ You are given:

(i) $i = 0.05$

(ii) $a_{65} = 8.9$

(iii) $a_{70} = 7.8$

(iv) Deaths are uniformly distributed over each year of age.

A whole life policy on (65) pays 1 at the end of the year of death. Net level premium is payable at the beginning of each month. Calculate the net premium reserve after 5 years.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 316 -->

6.4 Exercise 6
303

15. ☐ For a 20-year endowment insurance of 1 on (30),
(i) Mortality follows the Standard Ultimate Life Table.
(ii) $i = 0.05$
(iii) Level monthly premiums are payable throughout the term of the contract.
(iv) The sum insured is payable at the end of the month of death.
Let $_{10}V$ be the net premium reserve for the policy at time 10.
(a) Show that $_{10}V = 1 - \frac{\overline{a}_{40:10}^{(12)}}{\overline{a}_{30:20}^{(12)}}.$
(b) Calculate $_{10}V$, assuming deaths are uniformly distributed over each year of age.
(c) Calculate $_{10}V$, by using Woolhouse’s formula with 2 terms to calculate values of monthly-payable life annuities.

## Section 6.2 The Recursive Approach

16. ☐ Consider the setup in #3. Calculate the net premium reserve at time 6.
17. ☐ Calculate $_{h}V$ for $h = 1,2,3$ for the set up in #11.
18. ☐ (2000 May #26) For a fully discrete 3-year endowment insurance of 1000 on $(x)$:
(i) $q_{x} = q_{x + 1} = 0.20$
(ii) $i = 0.06$
(iii) $1000P_{x:3} = 373.63$
(iv) $_{h}V$ is the net premium reserve of the policy at the end of year $h$.
Calculate $_{2}V - _{1}V$.
(A) 320
(B) 325
(C) 330
(D) 335
(E) 340

19. ☐ (2001 May #31) For a special fully discrete 3-year term insurance on $(x)$:
(i) Level net premiums are paid at the beginning of each year.
(ii)
|  k | $b_{k+1}$ | $q_{x+k}$  |
| --- | --- | --- |
|  0 | 200,000 | 0.03  |
|  1 | 150,000 | 0.06  |
|  2 | 100,000 | 0.09  |
(iii) $i = 0.06$
Calculate the initial net premium reserve for year 2.
(A) 6,500
(B) 7,500
(C) 8,100
(D) 9,400
(E) 10,300

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 317 -->

304
Chapter 6 Net Premium Reserves

20. ☑ (2001 May #18) For a special fully discrete 20-year endowment insurance on (55):

(i) Death benefits in year $k$ are given by $b_k = 21 - k$, $k = 1, 2, \ldots, 20$.

(ii) The maturity benefit is 1.

(iii) Annual net premiums are level.

(iv) $_kV$ denotes the net premium reserve at the end of year $k$, $k = 1, 2, \ldots, 20$.

(v) $_{10}V = 5.0$

(vi) $_{19}V = 0.6$

(vii) $q_{65} = 0.10$

(viii) $i = 0.08$

Calculate $_{11}V$.

(A) 4.5

(B) 4.6

(C) 4.8

(D) 5.1

(E) 5.3

21. ☑ (2005 May #29) For a fully discrete 3-year endowment insurance of 1000 on $(x)$:

(i) $i = 0.05$

(ii) $p_x = p_{x+1} = 0.7$

Calculate the second year terminal net premium reserve.

(A) 526

(B) 632

(C) 739

(D) 845

(E) 952

22. ☑ (2001 May #5) For a fully discrete 20-payment whole life insurance of 1000 on $(x)$, given:

(i) $i = 0.06$

(ii) $q_{x+19} = 0.01254$

(iii) The level annual net premium is 13.72.

(iv) The net premium reserve at the end of year 19 is 342.03.

Calculate $1000P_{x+20}$, the level annual net premium for a fully discrete whole life insurance of 1000 on $(x + 20)$.

(A) 27

(B) 29

(C) 31

(D) 33

(E) 35

23. ☑ (2003 Nov #38) For a fully discrete 10-payment whole life insurance of 100,000 on $(x)$, you are given:

(i) $i = 0.05$

(ii) $q_{x+9} = 0.011$, $q_{x+10} = 0.012$, $q_{x+11} = 0.014$

(iii) The level annual net premium is 2078.

(iv) The net premium reserve at the end of year 9 is 32,535.

Calculate $100,000A_{x+11}$.

(A) 34,100

(B) 34,300

(C) 35,500

(D) 36,500

(E) 36,700

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 318 -->

6.4 Exercise 6
305

24. ☐ (2005 May #22) For a fully discrete 5-payment 10-year decreasing term insurance on (60), you are given:

(i) $b_{k+1} = 1000(10 - k), k = 0, 1, 2, \ldots, 9$
(ii) Level net premiums are payable for five years and equal 218.15 each.
(iii) $q_{60+k} = 0.02 + 0.001k, k = 0, 1, 2, \ldots, 9$
(iv) $i = 0.06$

Calculate the net premium reserve at the end of year 2.

(A) 70
(B) 72
(C) 74
(D) 76
(E) 78

25. ☐ (2004 Nov #38) You are given:

(i) $_kV^A$ is the net premium reserve at the end of year $k$ for type A insurance, which is a fully discrete 10-payment whole life insurance of 1000 on $(x)$.
(ii) $_kV^B$ is the net premium reserve at the end of year $k$ for type B insurance, which is a fully discrete whole life insurance of 1000 on $(x)$.
(iii) $q_{x+10} = 0.004$
(iv) The net annual premium for type B insurance is 8.36.
(v) $_{10}V^A - _{10}V^B = 101.35$
(vi) $i = 0.06$

Calculate $_{11}V^A - _{11}V^B$.

(A) 91
(B) 93
(C) 95
(D) 97
(E) 99

26. ☐ (2003 Nov #30) Michel, age 45, is expected to experience higher than standard mortality only at age 64. For a special fully discrete whole life insurance of 1 on Michel, you are given:

(i) The net premiums are not level.
(ii) The net premium for year 20, $\pi_{19}$, exceeds $P_{45}$ for a standard risk by 0.010.
(iii) Net premium reserves on his insurance are the same as net premium reserves for a fully discrete whole life insurance of 1 on (45) with standard mortality and level net premiums.
(iv) $i = 0.03$
(v) Let $_hV_x$ be the time-$h$ net premium reserve for a fully discrete whole life insurance of 1 on $(x)$. Then $_{20}V_{45} = 0.427$.

Calculate the excess of $q_{64}$ for Michel over the standard $q_{64}$.

(A) 0.012
(B) 0.014
(C) 0.016
(D) 0.018
(E) 0.020

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 319 -->

306 Chapter 6 Net Premium Reserves

27. ☑ (2005 May #13) For a fully discrete whole life insurance of $b$ on $(x)$, you are given:

(i) $q_{x+9} = 0.02904$
(ii) $i = 0.03$
(iii) The initial net premium reserve for policy year 10 is 343.
(iv) The net amount at risk for policy year 10 is 872.
(v) $\bar{a}_x = 14.65976$

(A) 280
(B) 288
(C) 296
(D) 304
(E) 312

28. ☑ (Modified from 2004 Nov #10) For a special fully discrete whole life insurance of 1000 on (42):

(i) The contract premium for the first 4 years is equal to the net level premium for a fully discrete whole life insurance of 1000 on (40).
(ii) The contract premium after the fourth year is equal to the net level premium for a fully discrete whole life insurance of 1000 on (42).
(iii) Mortality follows the Standard Ultimate Life Table.
(iv) $i = 0.05$
(v) $_3L$ is the prospective loss random variable at time 3, based on the contract premium.
Calculate $E(_3L)$.

29. ☑ For a 2-year endowment insurance of 1000 on (55.5), you are given:

(i) $1000q_{55} = 9.00$, $1000q_{56} = 9.75$ and $1000q_{57} = 10.6$
(ii) Mortality follows the constant force assumption over each year of age.
(iii) Death benefits are paid at the end of each year of death.
(iv) Premiums are payable semi-annually.
(v) $i^{(2)} = 0.08$
(vi) $\bar{a}_{55.5:\overline{21}}^{(2)} = 1.874724$
Calculate $_{0.5}V, _{1}V$ and $_{1.5}V$ recursively.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 320 -->

6.4 Exercise 6
307

30. ☑ For a 2-year term insurance of 1000 on (56), you are given:
(i) $1000q_{56} = 9.75$ and $1000q_{57} = 10.6$
(ii) Mortality follows the uniform distribution of death over each year of age.
(iii) Death benefits are paid at the end of each half year of death.
(iv) Premiums are payable annually.
(v) $i^{(2)} = 0.06$
(vi) $1000A_{56:2}^1 = 18.51645$

Calculate $0.5V$, $1V$ and $1.5V$ recursively.

31. ☑ (Modified from 2000 Nov #18) For a fully discrete whole life insurance of 1000 on (40), you are given:
(i) The premium is determined from the equivalence principle.
(ii) Mortality follows the Standard Ultimate Life Table.
(iii) $i = 0.05$

Calculate the net amount at risk for policy year 11.

32. ☑ (2006 Nov #27) For a fully discrete 2-year term insurance of 1 on $(x)$:
(i) $q_{x} = 0.1$ and $q_{x+1} = 0.2$
(ii) $v = 0.9$
(iii) ${}_{1}L$ is the prospective loss random variable at time 1 using the premium determined by the equivalence principle.

Calculate $\operatorname{Var}({}_{1}L)$.
(A) 0.05
(B) 0.07
(C) 0.09
(D) 0.11
(E) 0.13

33. ☑ (2000 Nov #33) For a fully discrete three-year endowment insurance of 10,000 on (50), you are given:
(i) $i = 0.03$
(ii) $1000q_{50} = 8.32$
(iii) $1000q_{51} = 9.11$
(iv) The net premium reserve after year 1 is 3209
(v) The net premium reserve after year 2 is 6539
(vi) ${}_{0}L$ is the prospective loss random variable at issue, based on the net premium.

Calculate the variance of ${}_{0}L$.
(A) 277,000
(B) 303,000
(C) 357,000
(D) 403,000
(E) 454,000

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 321 -->

308 Chapter 6 Net Premium Reserves

34. ☑ (2005 Nov #10) For a special fully discrete 2-year endowment insurance on $(x)$:

(i) The pure endowment is 2000.

(ii) The death benefit for year $k$ is $(1000k)$ plus the net premium reserve at the end of year $k$, $k = 1,2$.

(iii) $\pi$ is the level annual net premium.

(iv) $i = 0.08$

(v) $p_{x+k-1} = 0.9$, $k = 1,2$

Calculate $\pi$.

(A) 1027
(B) 1047
(C) 1067
(D) 1087
(E) 1107

35. ☑ (Modified from 2004 Nov.#22) For a special fully discrete 3-year endowment insurance on (75):

(i) The maturity value is 1000.

(ii) The death benefit is 1000 plus the net premium reserve at the end of the year of death.

(iii) $1000q_{75} = 51.69$, $1000q_{76} = 56.47$, $1000q_{77} = 61.68$.

(iv) $i = 0.05$

Calculate the net level premium for this insurance.

(A) 321
(B) 339
(C) 356
(D) 364
(E) 373

## Section 6.3 Interim Reserve

36. ☑ (1986 May #16) Consider a fully discrete whole life policy of 1000 issued to $(x)$. You are given:

(i) $i = 1.03^2 - 1$

(ii) $q_{x+10} = 0.08$

(iii) The net premium for the policy is 60.00.

(iv) $_{10}V = 311.00$ and $_{11}V = 340.86$

(v) Deaths are uniformly distributed over each year of age.

(vi) $_{10.5}V$ is approximated by the linear interpolation $0.5(_{10}V + _{11}V) + 30$.

Calculate the amount by which the approximation understates the exact reserve.

(A) 1.00
(B) 1.33
(C) 1.67
(D) 2.00
(E) 2.33

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 322 -->

6.4 Exercise 6
309

37. ☑ For a special fully discrete 20-year endowment insurance of 1000 on (40), you are given:

(i) $i = 0.05$
(ii) Mortality follows the Standard Ultimate Life Table.
(iii) Premiums are payable half yearly.
(iv) Benefits are payable at the end of the year.
(v) $_tq_x = tq_x$ for integer-value $x$ and $0 \leq t \leq 1$.

Calculate $_{10.5}V$.

38. ☑ For a fully discrete 10-year endowment insurance of 1000 on (50), you are given:

(i) $i = 0.05$
(ii) Mortality follows the Standard Ultimate Life Table.
(iii) $_tq_x = t^{1.5}q_x$ for integer-value $x$ and $0 \leq t \leq 1$.

Calculate $_{5.6}V$.

39. ☑ (1984 May #2) A 10-year endowment policy is issued to $(x)$ on May 1, 1984. The true quarterly premium is 240. The net level premium reserves at the end of the first two policy years are 996 and 2025, respectively. Deaths are uniformly distributed over each year of age. Which of the following most closely approximates the reserve at December 31, 1985?

(A) 1682
(B) 1702
(C) 1722
(D) 1742
(E) 1762

40. ☑ Let $_hV_x^{(4)}$ be the net premium reserve at time $h$ for a whole life insurance of 1 on $(x)$. The death benefit is payable at the end of the year of death and net level premium is payable at the beginning of each quarter.

You are given that

$$
{}_5V_x^{(4)} = 0.2, \quad {}_6V_x^{(4)} = 0.3, \quad \text{and} \quad {}_{5\frac{5}{8}}V_x^{(4)} = 0.285.
$$

By using linear interpolation, find the approximate value of the quarterly premium.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 323 -->

310 Chapter 6 Net Premium Reserves

# 6.5 Solutions to Exercise 6

1. This policy has a varying benefit. As a result, we do not have a nice formula that can express the reserve purely in terms of insurance or annuity functions. Also, we do not know the level net premium.

The APV, at time $h$, of future benefit is

$$
\begin{aligned}
\int_{0}^{\infty} b_{t+h} v^{t} \, t p_{65+h} \mu_{65+h+t} \, dt &amp;= 1000 \int_{0}^{\infty} e^{0.04(h+t)} e^{-0.04t} \, t p_{65+h} \mu_{65+h+t} \, dt \\
&amp;= 1000 e^{0.04h} \int_{0}^{\infty} t p_{65+h} \mu_{65+h+t} \, dt \\
&amp;= 1000 e^{0.04h} \\
\bar{a}_{65+h} &amp;= \frac{1}{\mu + \delta} = \frac{1}{0.02 + 0.04} = \frac{1}{0.06}
\end{aligned}
$$

Thus ${}_{h}V = 1000e^{0.04h} - \frac{\pi}{0.06}$, where $\pi$ is the level net premium. By ${}_{0}V = 0$, we get $\pi = 1000 \times 0.06 = 60$. So, ${}_{2}V = 1000e^{0.08t} - 60/0.06 = 83.287$.

2. By the prospective approach,

$$
{}_{10}V = 2000 A_{50:\overline{10}} - 100 \bar{a}_{50:\overline{10}} = 2000 \left(1 - \frac{0.05}{1.05} \bar{a}_{50:\overline{10}}\right) - 100 \bar{a}_{50:\overline{10}} = 2000 - 195.238 \bar{a}_{50:\overline{10}}.
$$

Since $q_{50} = 0.001(10) + 0.001 = 0.011$, by the recursion relation for life annuities,

$$
\bar{a}_{50:\overline{10}} = 1 + v p_{50} \bar{a}_{51:\overline{5}} = 1 + \frac{1}{1.05} (1 - 0.011) \times 7.1 = 7.687524.
$$

As a result, ${}_{10}V = 499.1$, which is closest to (B).

3. (a) $\bar{a}_{52:\overline{25}} = \bar{a}_{52} - {}_{25}E_{52} \bar{a}_{77} = \bar{a}_{52} - {}_{20}E_{52} {}_{5}E_{72} \bar{a}_{77}$

$$
= 16.6606 - 0.34146 \times 0.72039 \times 9.6145 = 14.29558,
$$

$$
{}_{5}V = 1000 \left(1 - \frac{\bar{a}_{57:\overline{20}}}{\bar{a}_{52:\overline{25}}}\right) = 1000 \left(1 - \frac{12.5752}{14.29558}\right) = 120.3437.
$$

(b) It follows from SULT that $A_{57:\overline{20}} = 0.40118$, $^{2}A_{57} = 0.08692$, $^{2}A_{77} = 0.32544$,

$$
{}_{20}^{2}E_{57} = v^{40} {}_{20}p_{57} = v^{20} {}_{20}E_{57} = \frac{0.31681}{1.05^{20}} = 0.119402,
$$

$$
{}^{2}A_{57:\overline{20}} = {}^{2}A_{57:\overline{20}}^1 + 0.119402 = {}^{2}A_{57} - 0.119402 {}^{2}A_{77} + 0.119402 = 0.167464,
$$

$$
\operatorname{Var}({}_{5}L) = 1000^2 \frac{{}^{2}A_{57:\overline{20}} - (A_{57:\overline{20}})^2}{(d \bar{a}_{52:\overline{25}})^2} = 14066.73.
$$

© ACTEX Learning

FA.'s-L Study Manual 2022



<!-- page 324 -->

6.5 Solutions to Exercise 6
311

4. Since the policy is semi-continuous, we do not have a nice formula that can express the reserve purely in terms of annuity functions. We first calculate the premium. The APV of benefit is

$$
\bar{A}_x = \frac{i}{\delta} A_x = \frac{i}{\delta} (1 - d\bar{a}_x) = \frac{0.1}{\ln 1.1} \left(1 - \frac{0.1}{1.1}\bar{a}_x\right) = 0.286147.
$$

The premium is $0.286147/8 = 0.0357684$.

At the end of 10 years, the APV of future benefit is

$$
\bar{A}_{x+10} = \frac{0.1}{\ln 1.1} \left(1 - \frac{0.1}{1.1}\bar{a}_{x+10}\right) = 0.476912.
$$

The reserve is $\frac{1}{10}V = 0.476912 - 0.0357684(6) = 0.26230$.

5. This is a semi-continuous term insurance policy and we do not have a nice formula that can express the reserve purely in terms of annuity functions. To this end, with $l_x = 100 - x$, we have $tq_x = 1 - \frac{100 - x - t}{100 - x} = \frac{t}{100 - x}$ and hence $f_x(t) - \frac{1}{100 - x}$ for $t < 100 - x$. We calculate the APV of the benefits and premiums separately.

$$
\bar{A}_{28:2]}^{1} = \int_{0}^{2} e^{-\delta t} \frac{1}{100 - 28} dt = \frac{1 - 1.06^{-2}}{72(\ln 1.06)} = 0.0262203,
$$

$$
\bar{a}_{28:2]} = 1 + \frac{1}{1.06} \frac{71}{72} = 1.930294.
$$

The reserve is $\frac{1}{3}V = 500,000(0.0262203) - 6643(1.930294) = 287.2$.

6. We first calculate the level annual premium $\pi$.

The probability of death during policy year $k$ is $\frac{k!}{k!} q_{25}$. If death does occur in $(k, k + 1]$, then there would be a random drawing. With probability 0.2, 1000 is paid. So, the probability to get 1000 at time $k + 1$ is $\frac{k!}{k!} q_{25} \times 0.2$. The APV of death benefit is

$$
\sum_{k=0}^{\infty} 1000 v^{k+1} _{k!} q_{25} \times 0.2 = 200 \sum_{k=0}^{\infty} v^{k+1} _{k!} q_{25} = 200 A_{25},
$$

where the insurance function is calculated based on the Standard Ultimate Life Table using $i = 0.05$. Similarly, the APV of the premiums is $0.8\pi \bar{a}_{25}$.

By the equivalence principle, $\pi = \frac{200A_{25}}{0.8\bar{a}_{25}} = 250P_{25} = 250 \times \frac{0.06147}{19.709} = 0.77972$.

Then $\frac{1}{10}V = 200A_{35} - \pi(0.8\bar{a}_{35}) = 200 \times 0.09653 - 0.8 \times 0.77972(18.9728) = 7.4712$.

7. From the Standard Ultimate Life Table, $A_{65} = 0.35477$. Hence, $\bar{a}_{65} = \frac{1 - 0.35477}{0.05 / 1.05} = 13.54983$. Similarly, $\bar{a}_{[60]} = \frac{1 - 0.3086}{0.05 / 1.05} = 14.5194$. The reserve is

$$
{}_{5}V = 1000 \left(1 - \frac{\bar{a}_{[60] + 5}}{\bar{a}_{[60]}}\right) = 1000 \left(1 - \frac{\bar{a}_{65}}{\bar{a}_{[60]}}\right) = 66.78.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 325 -->

312
Chapter 6 Net Premium Reserves

8. Statement (ii) is very different from what we are asked to compute because the ages under consideration for $_{10}V$ are 50 and 60. So we combine (ii), (iii) and (iv) with the recursion relation for life insurance $A_x = vq_x + vp_xA_{x+1}$ to get

$$
1000A_{60} = \frac{20}{1.06} + 0.98 \times \frac{440}{1.06} = 425.66038.
$$

Then $\bar{a}_{60} = \frac{1 - 0.42566038}{0.06 / 1.06} = 10.146667$.

Finally, $_{10}V = 425.66038 - 25 \times 10.146667 = 171.99$. So the answer is (B).

9. Since $\mu_{40 + t} = 0.08$ for all $t \geq 0$, $\bar{a}_{40} = \frac{1}{0.08 + 0.08} = 6.25$.

The APV of the whole life annuity $\bar{a}_{30}$ can be calculated by dissecting the time line into the first 10 years and the years after that. By doing so, we have constant force of mortality in the two regions. As such,

$$
\bar{a}_{30: \overline{10}} = \bar{a}_{30}(1 - {}_{10}E_{30}) = \frac{1}{0.05 + 0.08}(1 - e^{-0.13 \times 10}) = 5.59591, \quad {}_{10}E_{30} = e^{-1.3}.
$$

In the calculation above, we have assumed that the life aged 30 has a constant force of mortality of 0.05 for the whole life. This works because the mortality after 10 years has nothing to do with a 10-year life annuity. Finally, we arrive at

$$
\bar{a}_{30} = 5.59591 + e^{-1.3} \times 6.25 = 7.2992.
$$

The reserve after 10 years is $_{10}V = 1 - \frac{\bar{a}_{40}}{\bar{a}_{30}} = 1 - \frac{6.25}{7.2992} = 0.1437$.

10. Insurance functions: We start with the shortcut formula

$$
{}_{h}V = 1 - \frac{\bar{a}_{x + h:\overline{n - h}}}{\bar{a}_{x:\overline{n}}} = 1 - \frac{(1 - A_{x + h:\overline{n - h}})/d}{(1 - A_{x:\overline{n}})/d}.
$$

Cancelling $d$ and arranging the terms, we get

$$
{}_{h}V = \frac{1 - A_{x:\overline{n}} - 1 + A_{x + h:\overline{n - h}}}{1 - A_{x:\overline{n}}} = \frac{A_{x + h:\overline{n - h}} - A_{x:\overline{n}}}{1 - A_{x:\overline{n}}}.
$$

Premium functions: We start with the shortcut formula

$$
{}_{h}V = 1 - \frac{\bar{a}_{x + h:\overline{n - h}}}{\bar{a}_{x:\overline{n}}} = 1 - \frac{1}{\bar{a}_{x:\overline{n}}} \times \left(\frac{1}{\bar{a}_{x + h:\overline{n - h}}}\right)^{-1} = 1 - (P_{x:\overline{n}} + d) \times (P_{x + h:\overline{n - h}} + d)^{-1}.
$$

Arranging the terms, we get

$$
{}_{h}V = \frac{P_{x + h:\overline{n - h}} + d}{P_{x + h:\overline{n - h}} + d} - \frac{P_{x:\overline{n}} + d}{P_{x + h:\overline{n - h}} + d} = \frac{P_{x + h:\overline{n - h}} - P_{x:\overline{n}}}{P_{x + h:\overline{n - h}} + d}.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 326 -->

6.5 Solutions to Exercise 6
313

11. (a) We have $q_{56} = 0.08$, $q_{57} = 0.085$, $q_{58} = 0.09$, $q_{59} = 0.095$. As a result,

|  k | kP56  |
| --- | --- |
|  1 | 0.92  |
|  2 | 0.92 × 0.915 = 0.8418  |
|  3 | 0.8418 × 0.91 = 0.766038  |
|  4 | 0.766038 × 0.905 = 0.69326439  |

$$
\begin{array}{l}
\bar{a}_{56:\overline{4}|} = 1 + \frac{0.92}{1.05} + \frac{0.8418}{1.05^2} + \frac{0.766038}{1.05^3} = 3.301460317, \\
{}_{4}E_{60} = \frac{0.69326439}{1.05^4} = 0.570350329; \\
A_{56:\overline{4}|}^{1} = 1 - \frac{0.05}{1.05} \times 3.30146032 - 0.570350329 = 0.272437275.
\end{array}
$$

The level annual premium is $\pi = 272.437275 / 3.30146032 = 82.520233$.

(b) The definition of ${}_{2}L$, conditional on $K_{56} \geq 2$, is as follows:

$$
{}_{2}L = \left\{
\begin{array}{ll}
\frac{1000}{1.05} - \pi = 869.8607 &amp; K_{58} = 0 \\
\frac{1000}{1.05^2} - \pi \left(1 + \frac{1}{1.05}\right) = 745.9185 &amp; K_{58} = 1 \\
- \pi \left(1 + \frac{1}{1.05}\right) = -161.1109 &amp; K_{58} \geqslant 2
\end{array}
\right.
$$

$$
\begin{array}{l}
\Pr(K_{58} = 0) = q_{58} = 0.09, \Pr(K_{58} = 1) = {}_{1|}q_{58} = 0.91 \times 0.095 = 0.08645, \\
\Pr(K_{58} \geq 2) = {}_{2}p_{58} = 1 - 0.09 - 0.08645 = 0.82355.
\end{array}
$$

The reserve is

$$
{}_{2}V = 869.8607 \times 0.09 + 745.9185 \times 0.08645 - 161.1109 \times 0.82355 = 10.0892.
$$

(c) The second moment is

$$
869.8607^2 \times 0.09 + 745.91852 \times 0.08645 - 161.11092 \times 0.82355 = 137,576.1425.
$$

So the variance is 137,474.35.

12. (a) We first compute the death probabilities:

$$
\begin{array}{l}
_{0.5}q_{65} = 0.5 \times 0.0213 = 0.01065, \\
_{0.5|0.5}q_{65} = 0.01065, \\
_{1|0.5}q_{65} = 0.9787 \times 0.5 \times 0.0233 = 0.011401855.
\end{array}
$$

As a result, the APV of future death benefit is

$$
\frac{1000}{1.03} \times 0.01065 + \frac{2000}{1.03^2} \times 0.01065 + \frac{3000}{1.03^3} \times 0.011401855 = 61.720036.
$$

The APV of future premiums is $P\left(1 + \frac{0.98935}{1.03} + \frac{0.9787}{1.03^2}\right) = 2.8830526P$.

So, $P = 61.720036 / 2.8830526 = 21.407877$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 327 -->

314
Chapter 6 Net Premium Reserves

(b) $$ _{1}V = \frac{3000}{1.03} \times 0.5 \times 0.0233 - P = 12.52416. $$

$$ _{0.5}q_{65.5} = 1 - _{0.5}p_{65.5} = 1 - \frac{0.9787}{0.98935} = 1 - 0.98923536 = 0.01076464, $$

$$ _{0.5|0.5}q_{65.5} = 0.98923536 \times 0.5 \times 0.0233 = 0.01152459. $$

$$ _{0.5}V = \frac{2000}{1.03} \times _{0.5}q_{65.5} + \frac{3000}{1.03^2} \times _{0.5|0.5}q_{65.5} - P\left(1 + \frac{0.98923536}{1.03}\right) = 11.52283. $$

(c) Condition on $T_{65} > 0.5$,

$$ _{0.5}L = \left\{ \begin{array}{cl} \frac{2000}{1.03} - P = 1920.340 &amp; \text{prob} = 0.01076464 \\ \frac{3000}{1.03^2} - P(1 + \frac{1}{1.03}) = 2785.596 &amp; \text{prob} = 0.01152459 \\ -P(1 + \frac{1}{1.03}) = -42.192 &amp; \text{prob} = 0.97771076 \end{array} \right. $$

So, $\operatorname{E}(_{0.5}L^2) = 130,862.89$, and hence $\operatorname{Var}(_{0.5}L) = 130730.11$.

Condition on $T_{65} > 1$,

$$ _{1}L = \left\{ \begin{array}{cl} \frac{3000}{1.03} - P = 2891.213 &amp; \text{prob} = 0.01165 \\ -P = -21.408 &amp; \text{prob} = 0.98835 \end{array} \right. $$

So, $\operatorname{E}(_{1}L^{2}) = 97,836.65$, and hence $\operatorname{Var}(_{1}L) = 97,679.80$.

(d) From the probability distribution of $_{0.5}L$ in (c),

$$ \Pr(_{0.5}L > 2000) = \Pr(_{0.5}L = 2785.596) = 0.01152. $$

13. Firstly, $_{10}V = 1 - \frac{\bar{a}_{50}}{\bar{a}_{40}}$ and $_{13}V = 1 - \frac{\bar{a}_{53}}{\bar{a}_{40}}$. By (iii), they are equal, and hence $\bar{a}_{50} = \bar{a}_{53} = 10$.

Let $p_{50} = p_{51} = p_{52} = p$. Since $\bar{a}_x = \bar{a}_{x:\overline{n} ]} + {}_nE_x\bar{a}_{x + n}$,

$$ \bar{a}_{50} = 1 + vp + v^2p^2 + v^3p^3\bar{a}_{53} $$

$$ 10 = 1 + \frac{p}{1.06} + \frac{p^2}{1.06^2} + \frac{10p^3}{1.06^3} $$

The above is a cubic equation that may seem unsolvable analytically. You may proceed by trial and error (putting the five choices given into the equation). However, by carefully arranging terms and recalling that $a^3 - b^3 = (a - b)(a^2 + ab + b^2)$,

$$ 10\left(1 - \frac{p^3}{1.06^3}\right) = 1 + \frac{p}{1.06} + \frac{p^2}{1.06^2} $$

$$ 10\left(1 - \frac{p}{1.06}\right)\left(1 + \frac{p}{1.06} + \frac{p^2}{1.06^2}\right) = 1 + \frac{p}{1.06} + \frac{p^2}{1.06^2} $$

$$ 10\left(1 - \frac{p}{1.06}\right) = 1 $$

and hence $p = 1.06 \times 0.9 = 0.954$. The correct answer is (D).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 328 -->

6.5 Solutions to Exercise 6
315

14. We have $\ddot{a}_{65} = 9.9$, $\ddot{a}_{70} = 8.8$. From the interest function table, $\alpha(12) = 1.00020$ and $\beta(12) = 0.46651$ when $i = 0.05$. Hence the premium is

$$
P_{65}^{(12)} = \frac{A_{65}}{\bar{a}_{65}^{(12)}} = \frac{1 - 0.05 \times 9.9 / 1.05}{1.00020 \times 9.9 - 0.46651} = 0.05602.
$$

Also,

$$
A_{70} = 1 - \frac{0.05}{1.05} \times 8.8 = 0.580952, \quad \bar{a}_{70}^{(12)} = 1.00020 \times 8.8 - 0.46651 = 8.33525.
$$

So, the reserve is $0.580952 - 0.05602 \times 8.33525 = 0.114015$.

15. (a) We show that the time-$t$ reserve for an $m$-thly payable endowment policy of $S$ is

$$
tV = S \left(1 - \frac{\bar{a}_{x+t:\bar{n}-t]}^{(m)}}{\bar{a}_{x:\bar{n}]}^{(m)}}\right),
$$

where $t$ is a multiple of $1/m$. The prospective formula for reserves gives

$$
\begin{aligned}
tV &amp;= S \left(A_{x+t:\bar{n}-t]}^{(m)} - P^{(m)}(A_{x:\bar{n}]}^{(m)})\bar{a}_{x+t:\bar{n}-t]}^{(m)}\right) \\
&amp;= S \left(1 - d^{(m)}\bar{a}_{x+t:\bar{n}-t]}^{(m)} - P^{(m)}(A_{x:\bar{n}]}^{(m)})\bar{a}_{x+t:\bar{n}-t]}^{(m)}\right) \\
&amp;= S \left[1 - \left(P^{(m)}(A_{x:\bar{n}]}^{(m)}) + d^{(m)}\right)\bar{a}_{x+t:\bar{n}-t]}^{(m)}\right] \\
&amp;= S \left(1 - \frac{\bar{a}_{x+t:\bar{n}-t]}^{(m)}}{\bar{a}_{x:\bar{n}]}^{(m)}}\right)
\end{aligned}
$$

because $P^{(m)}(A_{x:\bar{n}]}^{(m)}) = \frac{1}{\bar{a}_{x:\bar{n}]}^{(m)}} - d^{(m)}$. (See Question 5 of the previous chapter.) By letting $S = 1$, $t = 10$, $n = 20$, $m = 12$ and $x = 30$, we get the result asserted.

(b) To find the two annuities, we use $\alpha(12) = 1.00020$, $\beta(12) = 0.46651$, and

$$
\begin{aligned}
\bar{a}_{30:\overline{30}]}^{(12)} &amp;= \alpha(12)\bar{a}_{30:\overline{30}]} - \beta(12)(1 - _{20}E_{30}) \\
&amp;= 1.00020(13.0410) - 0.46651(1 - 0.37254) = 12.75089
\end{aligned}
$$

$$
\begin{aligned}
\bar{a}_{40:\overline{10}]}^{(12)} &amp;= \alpha(12)\bar{a}_{40:\overline{10}]} - \beta(12)(1 - _{10}E_{40}) \\
&amp;= 1.00020(8.0863) - 0.46651(1 - 0.60920) = 7.905605
\end{aligned}
$$

So, the time-10 reserve is $1 - 7.905605 / 12.75089 = 0.379996$.

(c) Woolhouse's formula says $\bar{a}_{x:\bar{n}]}^{(m)} = \bar{a}_{x:\bar{n}]} - \frac{m - 1}{2m}(1 - {}_{n}E_{x})$. This gives

$$
\bar{a}_{30:\overline{30}]}^{(12)} = 13.0410 - \frac{11}{24} \times (1 - 0.37254) = 12.75341,
$$

$$
\bar{a}_{40:\overline{10}]}^{(12)} = 8.0863 - \frac{11}{24} \times (1 - 0.60920) = 7.907183,
$$

and ${}_{10}V = 0.379995$, which is nearly the same as (b).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 329 -->

316 Chapter 6 Net Premium Reserves

16. We have, from SULT, $q_{57} = 0.002459$.

The net premium for the policy is $P = 1000\left(\frac{1}{\bar{a}_{52:\mathbb{S}\mathbb{S}}} - d\right) = 22.33263$.

By Fackler’s accumulation formula, $_6V = \frac{1.05(5V + P) - 1000 \times 0.002459}{1 - 0.002459} = 147.7144$.

17. By Fackler’s accumulation formula, starting from $_0V = 0$,

$$
\begin{array}{l}
{}_1V = \frac{82.520233 \times 1.05 - 1000 \times 0.08}{0.92} = 7.22417897 \\
{}_2V = \frac{(7.22417897 + 82.520233) \times 1.05 - 1000 \times 0.085}{0.915} = 10.0892159 \\
{}_3V = \frac{(10.0892159 + 82.520233) \times 1.05 - 1000 \times 0.09}{0.91} = 7.9559575 \\
\end{array}
$$

As a sanity check, $_4V = \frac{(7.955975 + 82.520233) \times 1.05 - 1000 \times 0.095}{0.905} = 0$.

18. Obviously, $_3V = 1000$. By the recursion relation for reserves,

$$
(2V + 373.63)(1.06) = 1000.
$$

On solving, we get $_2V = 569.766$. Similarly,

$$
(373.62)(1.06) = 1000q_x + p_{x \quad 1}V = 200 + 0.8 \quad _1V,
$$

giving $_1V = 245.0465$. So the answer is 324.72, which is closest to (B).

19. This is not a standard policy because $b_k$ varies with $k$. We first find the level premium. The APV of the death benefit (in units of 1,000) is

$$
200 \times \frac{0.03}{1.06} + 150 \times \frac{0.0582}{1.06^2} + 100 \times \frac{0.082062}{1.06^3} = 20.32013.
$$

Also, $\bar{a}_{x:\mathbb{S}} = 1 + \frac{0.97}{1.06} = \frac{0.9118}{1.06^2} = 2.726593$.

Thus, the level premium is $20,320.13/2.726593 = 7,452.6$.

By the recursion relation for reserves,

$$
(0V + 7,452.6)(1.06) = 0.03 \times 200,000 + 0.97 \times _1V,
$$

where $_0V = 0$. On solving, we get $_1V = 1,958.5$. Thus the initial reserve for year 2 is

$$
_1V + 7,452.6 = 9,411.1.
$$

20. We use Fackler’s accumulation formula to relate $_{10}V$ with $_{11}V$ and the recursion relation for reserves to relate $_{19}V$ with $_{20}V$:

$$
_{11}V = \frac{(_{10}V + \pi)(1 + i) - b_{11}q_{65}}{p_{65}}, \quad (_{19}V + \pi)(1 + i) = _{20}V = 1.
$$

Putting in numbers,

$$
_{11}V = \frac{(5 + \pi)(1.08) - 10(0.1)}{0.9} = \frac{4.4 + 1.08\pi}{0.9}, \quad (0.6 + \pi)1.08 = 1.
$$

From the second equation, we get $\pi = 0.325926$, and hence $_{11}V = 5.28$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 330 -->

6.5 Solutions to Exercise 6
317

21. We first calculate the premium for a 3-year endowment policy:

$$
\bar{a}_{x:\overline{3}} = 1 + \frac{0.7}{1.05} + \frac{0.49}{1.05^2} = \frac{19}{9}.
$$

By $P_{x:\overline{n}} = \frac{1}{\bar{a}_{x:\overline{n}}}$ - $d$, we have $P_{x:\overline{3}} = \frac{9}{19} - \frac{5}{105} = \frac{170}{399}$.

Obviously, $_{3}V = 1000$. By the recursion relation for reserves,

$$
\left(_{2}V + \frac{170}{399} \times 1000\right)(1.05) = 1000.
$$

On solving, we get $_{2}V = 526.32$.

22. We are asked to compute $1000P_{x+20} = \frac{1000dA_{x+20}}{1 - A_{x+20}}$. (See #10 for this shortcut formula.) For the fully discrete 20-payment whole life insurance of 1000, the reserve at the end of 20 years is $_{20}V = 1000A_{x+20}$.

Since we have $_{19}V = 342.03$, we can use Fackler's accumulation formula to get $_{20}V$:

$$
_{20}V = \frac{(_{19}V + \pi)(1 + i) - 1000q_{x+19}}{p_{x+19}} = \frac{(342.03 + 13.72)(1.06) - 12.54}{0.98746} = 369.1846.
$$

So, $A_{x+20} = 0.3691846$, and hence

$$
1000P_{x+20} = \frac{1000dA_{x+20}}{1 - A_{x+20}} = \frac{369.1846}{1 - 0.3691846} \times \frac{0.06}{1.06} = 33.1273.
$$

23. Let $_{h}V$ be the net premium reserve for the 10-payment policy at the end of $h$ years. Thinking prospectively, we have $100,000A_{x+11} = _{11}V$ because there is no further premium after 10 years. By Fackler's accumulation formula,

$$
_{10}V = \frac{(_{9}V + \pi)(1 + i) - 100000q_{x+9}}{p_{x+9}} = \frac{(32535 + 2078)(1.05) - 1100}{0.989} = 35,635.642,
$$

$$
_{11}V = \frac{(35635.642 + 0)(1.05) - 1200}{0.988} = 36,657.312.
$$

24. We have $q_{60} = 0.02$ and $q_{61} = 0.021$, and $b_{1} = 10000$, $b_{2} = 9000$. By Fackler's accumulation formula,

$$
_{1}V = \frac{(_{0}V + \pi)(1 + i) - 10000q_{60}}{p_{60}} = \frac{(0 + 218.15)(1.06) - 10000(0.02)}{0.98} = 31.87653,
$$

$$
_{2}V = \frac{(_{1}V + \pi)(1 + i) - 9000q_{61}}{p_{61}} = \frac{(31.87653 + 218.15)(1.06) - 9000(0.021)}{0.979} = 77.66,
$$

which is closest to (E).

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 331 -->

318 Chapter 6 Net Premium Reserves

25. By Fackler’s accumulation formula,

$$
{ } _ { 1 1 } V ^ { A } = \frac { ( _ { 1 0 } V ^ { A } + 0 ) ( 1 . 0 6 ) - 1 0 0 0 q _ { x + 1 0 } } { p _ { x + 1 0 } } = \frac { 1 . 0 6 _ { 1 0 } V ^ { A } - 1 0 0 0 q _ { x + 1 0 } } { 0 . 9 9 6 } ,
$$

$$
{ } _ { 1 1 } V ^ { B } = \frac { ( _ { 1 0 } V ^ { B } + 8 . 3 6 ) ( 1 . 0 6 ) - 1 0 0 0 q _ { x + 1 0 } } { p _ { x + 1 0 } } = \frac { 1 . 0 6 _ { 1 0 } V ^ { B } + 8 . 8 6 1 6 - 1 0 0 0 q _ { x + 1 0 } } { 0 . 9 9 6 } .
$$

So, the difference is  $_{11}V^{A} - _{11}V^{B} = \frac{1.06(101.35) - 8.8616}{0.996} = 98.965$ .

26. Let  $_hV$  be the net premium reserve at the end of year  $h$  for Michel’s life policy. The premium for this policy is not level. Statement (iii) says that  $_hV = _hV_{45}$ .

Let  $q_{64}^{M}$  be the 1-year death rate for Michel at age 64. By the recursion relation for reserves,

$$
(_{19} V + \pi_{19})(1.03) = _{20} V + q_{64}^{M}(1 - _{20} V).
$$

By  $_{19}V = _{19}V_{45}$ ,  $_{20}V = _{20}V_{45}$  and  $\pi_{19} = P_{45} + 0.01$ , we get

$$
(_{19} V_{45} + P_{19} + 0.01)(1.03) = _{20} V_{45} + q_{64}^{M}(1 - _{20} V_{45}).
$$

On the other hand, for an ordinary fully discrete whole life insurance of 1,

$$
(_{19} V_{45} + P_{19})(1.03) = _{20} V_{45} + q_{64}(1 - _{20} V_{45}).
$$

Upon subtraction,

$$
0.01 \times 1.03 = (q_{64}^{M} - q_{64})(1 - _{20} V_{45}),
$$

and hence  $q_{64}^{M} - q_{64} = \frac{0.0103}{1 - 0.427} = 0.01798$ .

27. Let  $_hV$  be the reserve at the end of  $h$  years and  $\pi$  be the level annual premium of the policy. Then statement (iii) and statement (iv) mean

$$
{ } _ { 9 } V + \pi = 343 \quad \text{and} \quad b - { } _ { 1 0 } V = 872.
$$

By the recursion relation for reserves,

$$
\begin{array}{l}
(_{9} V + \pi)(1 + i) = _{10} V + q_{x+10}(b - _{10} V) \\
343 \times 1.03 = _{10} V + 0.02904 \times 872 \\
\end{array}
$$

and hence  $_{10}V = 327.96712$ . By (iv) again,  $b = 1199.96712$ . This means

$$
\pi = b \left( \frac{1}{ \bar{a}_x } - d \right) = 1199.96712 \left( \frac{1}{ 14.65976 } - \frac{3}{ 103 } \right) = 46.904.
$$

Finally,  $_9V = 343 - \pi = 296.1$ .

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 332 -->

6.5 Solutions to Exercise 6
319

28. We first calculate the reserve at the end of time 4. The premium after the 4th year is

$$
\frac{1000A_{42}}{\bar{a}_{42}} = \frac{132.49}{18.2176} = 7.272637.
$$

As a result,

$$
{}_4V = 1000A_{46} - 7.272637\bar{a}_{46} = 158.54 - 7.272637(17.6706) = 30.02814.
$$

The premium during the first 4 years is $\frac{1000A_{40}}{\bar{a}_{40}} = \frac{121.06}{18.4578} = 6.558745$. Also $q_{45} = 0.000771$, $p_{45} = 0.999229$. By the recursion relation for reserves,

$$
({}_3V + 6.558745)(1.05) = 1000q_{45} + p_{45} {}_4V.
$$

On solving, ${}_3V = 22.7517$.

Note that since the prospective loss random variables are based on the contract premium but not the net premium, $\operatorname{E}({}_0L) \neq 0$. So, we cannot start the recursion from ${}_0V = 0$.

29. Let $\mu_x$ be the constant force of mortality over age $(x, x + 1)$. Then

$$
\mu_{55} = -\ln(1 - 0.009) = -\ln 0.991 \quad \Longrightarrow \quad {}_{0.5}p_{55.5} = \exp(0.5\ln 0.991) = 0.9954898
$$

$$
\mu_{56} = -\ln(1 - 0.00975) = -\ln 0.99025 \quad \Longrightarrow \quad {}_{0.5}p_{56} = {}_{0.5}p_{56.5} = \exp(0.5\ln 0.99025) = 0.9951131
$$

$$
\mu_{57} = -\ln(1 - 0.0106) = -\ln 0.9894 \quad \Longrightarrow \quad {}_{0.5}p_{57} = \exp(0.5\ln 0.9894) = 0.9946859
$$

We gather the 4 survival probabilities to construct the following life table with $l_{55.5} = 1,000$:

|  $x$ | 55.5 | 56 | 56.5 | 57 | 57.5  |
| --- | --- | --- | --- | --- | --- |
|  $l_x$ | 1,000 | 995.4898 | 990.6249 | 985.7838 | 980.5452  |

The sum of the APV of death and survivor benefit is

$$
\frac{1000}{1.04^2} \times (1 - 0.9906249) + \frac{1000}{1.04^4} \times \frac{990.6249 - 980.5452}{1000} + \frac{1000}{1.04^4} \times 0.9805452 = 855.4581.
$$

So, each semi-annual premium is worth $855.4581/(2 \times 1.874724) = 228.1557$.

Starting with ${}_2V = 1000$, we use backward recursion to get all the reserves:

$$
({}_{1.5}V + 228.1557) \times 1.04 = 1000 \Rightarrow {}_{1.5}V = 733.3828,
$$

$$
({}_1V + 228.1557) \times 1.04 = 0.9951131_{1.5}V + 0.0048869 \times \frac{1000}{1.04} \Rightarrow {}_1V = 478.0921.
$$

Notice that in the equation above, if death occurs (which happens with probability 0.0048869), then 1000 would be payable after 6 months!

$$
({}_{0.5}V + 228.1557) \times 1.04 = 0.9951131{}_1V + 0.0048869 \times 1000 \Rightarrow {}_{0.5}V = 234.0007.
$$

As a sanity check,

$$
({}_0V + 228.1557) \times 1.04 = 0.9954898_{0.5}V + 0.0045102 \times \frac{1000}{1.04} \Rightarrow {}_0V = 0.0001.
$$

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 333 -->

320 Chapter 6 Net Premium Reserves

30. $(1 + i^{(2)} / 2)^{2} = 1.0609 \Rightarrow i = 6.09\%$, so $\bar{a}_{56:\overline{2}\overline{1}} = 1 + \frac{0.99025}{1.0609} = 1.9334056$.

The APV of death benefit is $1000A_{\frac{1}{56}:\overline{2}\overline{1}}^{(2)} = \frac{0.0609}{0.06} \times 18.51645 = 18.794197$.

So, the net annual premium is $18.794197 / 1.9334056 = 9.7207729$.

We gather the 4 survival probabilities to construct the following life table with $l_{56} = 1000$:

|  x | 56 | 56.5 | 57 | 57.5 | 58  |
| --- | --- | --- | --- | --- | --- |
|  lx | 1000 | 995.125 | 990.25 | 985.001675 | 979.75335  |
|  0.5px | 0.995125 | 0.995101118 | 0.9947 | 0.99467176 | —  |

Starting with $_{0}V = 0$,

$$
(_{0}V + 9.7207729) \times 1.03 = 0.995125_{0.5}V + 0.004875 \times 1000 \Rightarrow_{0.5}V = 5.1625636.
$$

Since no premium is payable at time 0.5,

$$
_{0.5}V \times 1.03 = 0.995101118_{1}V + 0.004898882 \times 1000 \Rightarrow_{1}V = 0.4206191.
$$

Then by the usual logic,

$$
(_{1}V + 9.7207729) \times 1.03 = 0.9947_{1.5}V + 0.0053 \times 1000 \Rightarrow_{1.5}V = 5.1730509.
$$

Finally, as a sanity check,

$$
_{1.5}V \times 1.03 = 0.99467176_{2}V + 0.00532824 \times 1000 \Rightarrow_{2}V = 0.
$$

31. The net amount at risk is $1000 - _{11}V$, where $_{11}V$ is the reserve for the fully discrete policy at the end of 11 years. We compute $_{11}V$:

$$
_{11}V = 1000 \left(1 - \frac{\bar{a}_{51}}{\bar{a}_{40}}\right) = 1000 \left(1 - \frac{16.8461}{18.4578}\right) = 87.3181.
$$

Hence, the net amount at risk is $1000 - 87.3181 = 912.6819$.

32. Recall an elementary fact from probability: If $Y = a$ with probability $p$ and $b$ with probability $q$ (where $p + q = 1$), then $\operatorname{Var}(Y) = (b - a)^2 pq$.

If $K_x = 1$ (with conditional probability 0.2), then $_{1}L = v - \pi$.

If $K_x = 2,3,\ldots$ (with conditional probability 0.8), then $_{1}L = -\pi$.

Thus we have $\operatorname{Var}(_{1}L) = (v - \pi + \pi)^2 \times 0.2 \times 0.8 = v^2 \times 0.16 = 0.1296$.

Remark: You can also calculate the premium. In this case,

$$
A_{x:\overline{2}\overline{1}}^1 = 0.9 \times 0.1 + 0.9^2 \times 0.9 \times 0.2 = 0.2358, \quad \bar{a}_{x:\overline{2}\overline{1}} = 1 + 0.9 \times 0.9 = 1.81.
$$

So the level annual premium is $\pi = 0.2358 / 1.81 = 0.130276$.

If $K_x = 1$ (with conditional probability 0.2), then $_{1}L = v - \pi = 0.769724$.

If $K_x = 2,3,\ldots$ (with conditional probability 0.8), then $_{1}L = -\pi = -0.130276$.

Thus we have $\operatorname{Var}(_{1}L) = (0.769724 + 0.130276)^2 \times 0.2 \times 0.8 = 0.1296$.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 334 -->

6.5 Solutions to Exercise 6
321

33. We first back out $\pi$ using the recursion relation for reserves.

$$
\begin{array}{l}
(0V + \pi)(1.1) = {}_1V + q_{50} \times (b_1 - {}_1V) \\
(0 + \pi)(1.03) = 3209 + 0.00832(10000 - 3209) \\
\pi = 3170.389
\end{array}
$$

Then we calculate the values of some insurance functions:

$$
\begin{array}{l}
{}_1|q_{50} = 0.99168 \times 0.00911 = 0.009034205 \\
{}_2p_{50} = 1 - 0.00832 - 0.009034205 = 0.982645795 \\
A_{50:\overline{31}} = \frac{0.00832}{1.03} + \frac{0.009034205}{1.03^2} + \frac{0.982645795}{1.03^3} = 0.915853377 \\
{}^2A_{50:\overline{31}} = \frac{0.00832}{1.03^2} + \frac{0.009034205}{1.03^4} + \frac{0.982645795}{1.03^6} = 0.838819554
\end{array}
$$

Finally, $\operatorname{Var}({}_0L) = \left(10000 + \frac{3170.389}{0.03/1.03}\right)^2 (0.838819554 - 0.915853377^2) = 454070.5$.

34. From statement (i), ${}_2V = 2000$.

From statement (ii), $b_1 = 1000 + {}_1V$ and $b_2 = 2000 + {}_2V$. By the recursion relation for reserves,

$$
\begin{array}{l}
1.08({}_1V + \pi) = {}_2V + q_{x+1}(b_2 - {}_2V) = {}_2V + 0.1(2000) = 2200, \\
1.08\pi = {}_1V + q_x(b_1 - {}_1V) = {}_1V + 0.1(1000) = {}_1V + 100.
\end{array}
$$

Subtracting the first equation by the second equation,

$$
1.08{}_1V = 2200 - {}_1V - 100.
$$

and hence ${}_1V = 2100/2.08 = 1009.615$. Then by back substitution,

$$
\pi = ({}_1V + 100)/1.08 = 1027.422.
$$

35. Let $\pi$ be the net level premium and ${}_hV$ be the net premium reserve at the end of $h$ years.

From statement (i), ${}_3V = 1000$. By the recursion relation for reserves,

$$
\begin{array}{l}
1.05({}_2V + \pi) = {}_3V + q_{77}(b_3 - {}_3V) = {}_3V + 1000q_{77} = 1061.68, \\
1.05({}_1V + \pi) = {}_2V + q_{76}(b_2 - {}_2V) = {}_2V + 1000q_{76} = {}_2V + 56.47, \\
1.05P = {}_1V + q_{75}(b_1 - {}_1V) = {}_1V + 1000q_{75} = {}_1V + 51.69.
\end{array}
$$

To solve this system of equations, we multiply the second equation by 1.05 and the third equation by $1.05^2$:

$$
\begin{array}{l}
1.05({}_2V + \pi) = 1061.68, \\
1.05^2({}_1V + \pi) = 1.05{}_2V + 59.2935, \\
1.05^3\pi = 1.05^2 { }_1V + 56.988225.
\end{array}
$$

Summing the three equations,

$$
\pi(1.05 + 1.05^2 + 1.05^3) = 1177.961725,
$$

and hence $\pi = 355.866$.

© ACTEX Learning
FAM-L Studv Manual 2022



<!-- page 335 -->

322 Chapter 6 Net Premium Reserves

36. A linear approximation as suggested by (vii) results in

$$
_{10.5}V \approx 0.5(311 + 340.86) + 30 = 355.93.
$$

For an exact calculation, note that $_{0.5}q_{x+10} = 0.5q_{x+10} = 0.04$.

$$
\begin{array}{l}
(1 + i)^{0.5}(_{10}V + \pi) = _{0.5}q_{x+10}1000v^{0.5} + _{0.5}p_{x+10} \ 10.5V \\
1.03(311 + 60) = 0.04(1000/1.03) + 0.96_{10.5}V \\
\end{array}
$$

On solving, we get $_{10.5}V = 357.60$. So, the answer is (C).

37. $\begin{array}{l}
\bar{a}_{50:\overline{10}|}^{(2)} = 1.000186 \times 8.0550 - 0.256174(1 - 0.60182) = 7.954495 \\
\bar{a}_{40:\overline{20}|}^{(2)} = 1.000186 \times 12.9935 - 0.256174(1 - 0.36663) = 12.833664 \\
\end{array}$

$$
\begin{array}{l}
\text{Premium} = 1000 \times 0.38126/12.833664 = 29.707806 \\
_{10}V = 1000 \times 0.61643 - 29.707806 \times 7.954495 = 380.1194074 \\
_{0.5}p_{50} = 1 - 0.5 \times 0.001209 = 0.9994 \\
\end{array}
$$

$$
\begin{array}{l}
(_{10}V + 29.707806/2) \times 1.05^{0.5} = (1 - 0.9994) \times 1000/1.05^{0.5} + 0.9994 \times _{10.5}V \\
_{10.5}V = 404.382 \\
\end{array}
$$

38. $\bar{a}_{55:\overline{5}|} = \bar{a}_{55} - {}_{5}E_{55}\bar{a}_{60} = 16.0599 - 0.77382 \times 14.9041 = 4.526809,$

$$
\bar{a}_{50:\overline{10}|} = 8.055,
$$

The net premium for the policy is $1000\left(\frac{1}{8.055} - \frac{0.05}{1.05}\right) = 76.52745$.

$$
\begin{array}{l}
{}_5V = 1000 \times \left(1 - \frac{4.526809}{8.055}\right) = 438.0125 \\
{}_6V = \frac{(438.0125 + 76.52745) \times 1.05 - 1000 \times 0.001993}{1 - 0.001993} = 539.3489 \\
{}_{0.6}q_{55} = 0.6^{1.5} \times 0.001993 = 0.000926 \\
{}_{0.4}p_{55.6} = (1 - 0.001993)/(1 - 0.000926) = 0.998932 \\
{}_{5.6}V \times 1.05^{9.4} = 0.998932 \times 539.3489 + (1 - 0.998932) \times 1000 \\
\Rightarrow {}_{5.6}V = 529.4073 \\
\end{array}
$$

39. Treat May 1, 1984 as the time origin ($t = 0$). Then December 31, 1985 would be $t = 1$ yr and 8 months $= 1.6667$. The closest premium date is 1 year 6 months. So, only 2 months (or a fraction of $2/3$) of the premium received on November 1, 1985 is earned. The remaining one-third of the quarterly premium should be placed in the reserve. By linear interpolation,

$$
_{1.667}V \approx \frac{1}{3} {}_1V + \frac{2}{3} {}_2V + \frac{1}{3} \times 240 = \frac{996 + 2 \times 2025}{3} + 80 = 1762.
$$

So the answer is (E).

© ACTEX Learning

FAM-L Study Manual 2022



<!-- page 336 -->

6.5 Solutions to Exercise 6
323

40. We first look at the unearned premium. $0.5 < \frac{5}{9} < 0.75$, and hence only $\frac{5/9 - 0.5}{0.25} = \frac{2}{9}$ of the quarterly premium $\pi$ is earned. As a result, the linear approximation says

$$
{ } _ { 5 \frac { 5 } { 9 } } V _ { x } ^ { ( 4 ) } \approx \frac { 4 } { 9 ^ { 5 } } V _ { x } ^ { ( 4 ) } + \frac { 5 } { 9 ^ { 6 } } V _ { x } ^ { ( 4 ) } + \frac { 7 } { 9 } \pi
$$

$$
0.285 \approx \frac {4(0.2) + 5(0.3) + 7\pi}{9} \Rightarrow \pi \approx 0.0379
$$

![img-10.jpeg](_assets/Chapter 6 Net Premium Reserves/p336-i0-img-10.jpeg)

## Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
FAM-L Study Manual 2022



<!-- page 337 -->

^{}[]



<!-- page 338 -->

f in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #actexstudybreak

Inspiration for when you need a little push and some fuel to help you keep going.

![img-11.jpeg](_assets/Chapter 6 Net Premium Reserves/p338-i0-img-11.jpeg)

“If you want to succeed you should strike out on new paths, rather than travel the worn paths of accepted success.”

John D. Rockefeller

ACTEX Learning

Learn Today. Lead Tomorrow.



<!-- page 339 -->

^{}[]
