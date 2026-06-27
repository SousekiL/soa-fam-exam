# FAM Topic 2 — Severity, Frequency & Aggregate Models

**考纲权重：12.5%–17.5%**（FAM-S 短险部分最高权重之一）

**Day 4 题单目标**：15 题 / 2h，正确 ≥ 10 题（67%）可进入 Day 5。薄弱时回看 ASM L56–62。

---

## 一、考纲结构（Learning Outcomes）

| 子域 | 代码 | 要求 |
|------|------|------|
| **Severity 严重度** | f2-a | 计算矩 (moments)、分位数 (percentiles) |
| | f2-b | 连续分布中 scale/shape 参数的作用 |
| | f2-c | 识别分布族及其关系 |
| | f2-d | 按矩是否存在 (existence of moments) 刻画分布 |
| **Frequency 频率** | f2-e | $(a,b,0)$、$(a,b,1)$ 类参数含义 |
| | f2-f | 识别 $(a,b,0)$、$(a,b,1)$ 分布族 |
| | f2-g | $(a,b,0)$、$(a,b,1)$ 计算 |
| | f2-h | 为给定场景选择合适频率分布 |
| **Aggregate 聚合** | f2-i | 定义 collective/individual risk model，求均值与方差 |
| | f2-j | 用 log-normal 或 normal approximation |
| | f2-k | 用卷积 (convolution) 求概率 |
| | f2-l | Stop-loss 保险的期望赔付 |
| **Risk Measures** | f2-m | 计算 VaR、TVaR |
| | f2-n | 判断风险度量是否满足理想性质 |

---

## 二、核心公式速查

### 1. 频率分布 Frequency

| 分布 | $E[N]$ | $\mathrm{Var}(N)$ | PGF |
|------|--------|-------------------|-----|
| Poisson$(\lambda)$ | $\lambda$ | $\lambda$ | $e^{\lambda(e^t-1)}$ |
| Binomial$(m,q)$ | $mq$ | $mq(1-q)$ | $(1-q+qe^t)^m$ |
| Neg. Binomial$(r,\beta)$ | $r\beta$ | $r\beta(1+\beta)$ | $(1-\beta(e^t-1))^{-r}$ |
| Geometric$(\beta)$ | $\beta$ | $\beta(1+\beta)$ | $(1-\beta(e^t-1))^{-1}$ |

**Geometric 注意**：SOA 常用 $f(n)=p(1-p)^n,\,n=0,1,2,\ldots$，mean $= (1-p)/p$。Sample Q20 中 mean $=4$ 即 $E[N]=4$。

**$(a,b,0)$ 递推**：

$$
p_k = \left(a + \frac{b}{k}\right)p_{k-1}
$$

| 分布 | $a$ | $b$ |
|------|-----|-----|
| Poisson | 0 | $\lambda$ |
| Binomial | $-\dfrac{q}{1-q}$ | $(m+1)\dfrac{q}{1-q}$ |
| Neg. Binomial | $\dfrac{\beta}{1+\beta}$ | $(r-1)\dfrac{\beta}{1+\beta}$ |

---

### 2. 严重度分布 Severity（FAM 高频）

| 分布 | $E[X]$ | $\mathrm{Var}(X)$ |
|------|--------|-------------------|
| Exponential$(\theta)$ | $\theta$ | $\theta^2$ |
| Pareto$(\alpha,\theta)$, $\alpha>1$ | $\dfrac{\theta}{\alpha-1}$ | $\dfrac{\theta^2\alpha}{(\alpha-1)^2(\alpha-2)}$, $\alpha>2$ |
| Uniform$(a,b)$ | $\dfrac{a+b}{2}$ | $\dfrac{(b-a)^2}{12}$ |
| Burr$(\alpha,\theta,\gamma)$ | 查表 / $\dfrac{\theta\,\Gamma(\alpha-1/\gamma)\,\Gamma(1+1/\gamma)}{\Gamma(\alpha)}$ | 查表 |

**Pareto 有限期望**（$\alpha>1$）：

$$
E[X \wedge d] = \frac{\theta}{\alpha-1}\left[1-\left(\frac{\theta}{\theta+d}\right)^{\alpha-1}\right]
$$

**Exponential 免赔额**（memoryless）：

$$
E[(X-d)_+] = \theta e^{-d/\theta}, \quad F(d)=1-e^{-d/\theta}
$$

---

### 3. Collective Risk Model（聚合模型核心）

$$
S = \sum_{i=1}^{N} X_i
$$

**一般公式**（$N$ 与 $X_i$ 独立）：

$$
E[S] = E[N]\cdot E[X]
$$

$$
\mathrm{Var}(S) = E[N]\,\mathrm{Var}(X) + \mathrm{Var}(N)\,[E[X]]^2
$$

$$
M_S(t) = M_N\!\left(\ln M_X(t)\right)
$$

**Compound Poisson**（$N\sim\text{Poisson}(\lambda)$）：

$$
E[S] = \lambda E[X], \quad \mathrm{Var}(S) = \lambda E[X^2]
$$

$$
M_S(t) = \exp\!\bigl(\lambda(M_X(t)-1)\bigr)
$$

**Individual Risk Model**（已知 $n$ 个独立风险）：

$$
E[S]=\sum E[X_i], \quad \mathrm{Var}(S)=\sum \mathrm{Var}(X_i)
$$

**多类型独立聚合**（如 Q34）：

$$
E[S]=\sum_i E[N_i]E[X_i], \quad \mathrm{Var}(S)=\sum_i \Bigl(E[N_i]\mathrm{Var}(X_i)+[E[X_i]]^2\mathrm{Var}(N_i)\Bigr)
$$

---

### 4. Coverage Modifications（与 F1 交叉，F2 常考）

| 修改 | 公式 |
|------|------|
| Ordinary deductible $d$ | $E[(X-d)_+] = E[X] - E[X\wedge d]$ |
| $E[X\wedge d]$（连续） | $\displaystyle\int_0^d [1-F(x)]\,dx$ |
| Franchise deductible | $E[(X-d)_+] + d\cdot S(d)$ |
| Policy limit $u$ | $E[X\wedge u]$ |
| Coinsurance $\alpha$ | $\alpha\cdot E[Y]$ |

**Per-loss vs Per-payment**：

- **Per-loss** $Y^L$：每次损失上的赔付（含 0）
- **Per-payment** $Y^P$：只对有赔付的损失；$f_{Y^P}(y)=\dfrac{f_X(y+d)}{S_X(d)}$

**免赔额后的频率**（Poisson）：

$$
\lambda^* = \lambda\cdot S_X(d) = \lambda\cdot[1-F(d)]
$$

---

### 5. Stop-Loss & Aggregate Deductible

**Per-loss stop-loss**（免赔额 $d$）：

$$
E[(S-d)_+] = E[S] - E[S\wedge d]
$$

**Aggregate deductible $d$**（离散情形，如 Q25）：

$$
E[(S-d)_+] = E[S] - \sum_{k=0}^{d-1} k\,f_S(k) - d\cdot[1-F_S(d)]
$$

等价于对 $E[S\wedge d]$ 做分段求和。

---

### 6. Normal Approximation

$$
P(S\le s) \approx \Phi\!\left(\frac{s-E[S]}{\sqrt{\mathrm{Var}(S)}}\right)
$$

**连续校正**：离散 $S$ 求 $P(S>s)$ 时，常用 $s-0.5$。

**反向求 $t$**（如 Q28）：设 $P(S>K)=0.95$，则

$$
\frac{K-E[S]}{\sqrt{\mathrm{Var}(S)}} = -z_{0.95} = -1.645
$$

---

### 7. Mean Excess Loss & VaR/TVaR

**Mean excess loss**（deductible $d$）：

$$
e(d) = E[X-d \mid X>d] = \frac{E[X]-E[X\wedge d]}{1-F(d)}
$$

**VaR**：$\mathrm{VaR}_p(X) = F^{-1}(p)$

**TVaR**（连续）：

$$
\mathrm{TVaR}_p = \frac{1}{1-p}\int_{\mathrm{VaR}_p}^{\infty} x\,f(x)\,dx
$$

Pareto 有闭式；一般先求 VaR 再算条件期望。

---

## 三、常见陷阱

1. **Compound Poisson 方差**用 $\lambda E[X^2]$，不是 $\lambda(E[X])^2$
2. **Coinsurance 不改变频率**，只改变 severity；**Deductible 同时改变频率和 severity**
3. **Inflation 顺序**：先通胀，再应用免赔额
4. **Aggregate deductible** 要对 $f_S(k)$ 卷积/枚举，不能直接用 per-loss 公式
5. **Exponential + deductible**：memoryless → 超额部分仍 Exponential$(\theta)$
6. **Grouped data 免赔额**：用区间中值估算被消除的损失

---

## 四、Sample 题精讲（15 题全覆盖思路）

> 来源：SOA FAM-S Sample (2024-10)，Day 4 题单

| 题号 | 考点 | 答案 |
|------|------|------|
| Q16 | Deductible + Coinsurance → Modified Frequency | D |
| Q20 | Geometric Frequency + Stop-Loss | C (92) |
| Q21 | Collective Risk + Normal Approximation | E (0.12) |
| Q24 | Collective Risk + Normal Approximation | A (0.16) |
| Q25 | Aggregate Deductible + Discrete Severity | B (2.36) |
| Q27 | Mean Excess Loss | B (300) |
| Q28 | Normal Approximation (Reverse for $t$) | B (23) |
| Q31 | Compound Poisson + Deductible + Frequency Change | B (1940) |
| Q34 | Two Types + Normal Approximation | A (0.37) |
| Q35 | Pareto + Per-Loss Deductible | C (18) |
| Q41 | Variance of Aggregate with Deductible | B (67,500) |
| Q42 | Aggregate Deductible (Discrete Severity) | A (0.74) |
| Q45 | Per-Payment Variable Variance | B (1875) |
| Q58 | Compound Poisson Variance (Burr) | A (12) |
| Q64 | Grouped Data + Deductible Impact | B (27%) |

---

### Q16 — Deductible + Coinsurance → Modified Frequency

**考点**：f2-a（coverage modification 对频率的影响）

> **16.** Aggregate losses for a portfolio of policies are modeled as follows:
>
> (i) The number of losses before any coverage modifications follows a Poisson distribution with mean $\lambda$.
>
> (ii) The severity of each loss before any coverage modifications is uniformly distributed between 0 and $b$.
>
> The insurer would like to model the effect of imposing an ordinary deductible, $d$ $(0 < d < b)$, on each loss and reimbursing only a percentage, $c$ $(0 < c \leq 1)$, of each loss in excess of the deductible.
>
> It is assumed that the coverage modifications will not affect the loss distribution.
>
> The insurer models its claims with modified frequency and severity distributions. The modified claim amount is uniformly distributed on the interval $[0, c(b - d)]$.
>
> Determine the mean of the modified frequency distribution.

**思路**：

- Coinsurance $c$ 只缩放赔付金额，**不影响**有多少次赔付 → 排除 B、E
- Uniform$(0,b)$ 下，$P(X>d)=\dfrac{b-d}{b}$
- Poisson 下，有赔付的损失数仍 Poisson，参数变为 $\lambda\cdot\dfrac{b-d}{b}$

**答案：D.** $\displaystyle\lambda\frac{b-d}{b}$

---

### Q20 — Geometric Frequency + Stop-Loss

**考点**：f2-l（$E[(S-d)_+]$）

> **20.** Prescription drug losses, $S$, are modeled assuming the number of claims has a geometric distribution with mean 4, and the amount of each prescription is 40.
>
> Calculate $E[(S - 100)_+]$.

**思路**：

- $E[S] = E[N]\cdot E[X] = 4\times 40 = 160$
- Geometric mean $=4$ → $p=0.2$，列 $f_N(0),f_N(1),f_N(2),f_N(3)$
- $E[S\wedge 100]$：$n=0\to 0$；$n=1\to 40$；$n=2\to 80$；$n\ge 3\to 100$
- $E[(S-100)_+] = 160 - 67.84 = 92.16$

**答案：C. 92**

---

### Q21 — Collective Risk + Normal Approximation

**考点**：f2-i, f2-j

> **21.** At the beginning of each round of a game of chance the player pays 12.5. The player then rolls one die with outcome $N$. The player then rolls $N$ dice and wins an amount equal to the total of the numbers showing on the $N$ dice. All dice have 6 sides and are fair.
>
> Calculate the probability that a player starting with 15,000 will have at least 15,000 after 1000 rounds using the normal approximation.

**思路**（单轮）：

- $E[X]=E[N]=3.5$（单骰 / 首骰）
- $\mathrm{Var}(X)=\mathrm{Var}(N)=35/12$
- $E[S]=12.25$，$\mathrm{Var}(S)=3.5\cdot(35/12)+2.9167\cdot 3.5^2=45.938$

1000 轮后净资产 $=15000-12500+S_{1000}=2500+S_{1000}$

$$
P(2500+S_{1000}\ge 15000) \approx P\!\left(Z>\frac{12499.5-12250}{214.33}\right)=P(Z>1.17)\approx 0.12
$$

**答案：E. 0.12**

---

### Q24 — Collective Risk + Normal Approximation

**考点**：f2-i, f2-j

> **24.** You own a light bulb factory. Your workforce is a bit clumsy – they keep dropping boxes of light bulbs. The boxes have varying numbers of light bulbs in them, and when dropped, the entire box is destroyed.
>
> You are given:
> - Expected number of boxes dropped per month: 50
> - Variance of the number of boxes dropped per month: 100
> - Expected value per box: 200
> - Variance of the value per box: 400
>
> You pay your employees a bonus if the value of light bulbs destroyed in a month is less than 8000.
>
> Assuming independence and using the normal approximation, calculate the probability that you will pay your employees a bonus next month.

**思路**：

$$
E[S]=50\times 200=10000
$$

$$
\mathrm{Var}(S)=50(400)+200^2(100)=4{,}020{,}000
$$

$$
P(S<8000)\approx \Phi\!\left(\frac{8000-10000}{\sqrt{4020000}}\right)=\Phi(-0.998)\approx 0.16
$$

**答案：A. 0.16**

---

### Q25 — Aggregate Deductible + Discrete Severity

**考点**：f2-k, f2-l

> **25.** For a certain company, losses follow a Poisson frequency distribution with mean 2 per year, and the amount of a loss is 1, 2, or 3, each with probability $1/3$. Loss amounts are independent of the number of losses, and of each other.
>
> An insurance policy covers all losses in a year, subject to an annual aggregate deductible of 2.
>
> Calculate the expected claim payments for this insurance policy.

**思路**：

- $E[S]=2\times 2=4$
- 枚举 $f_S(0)=e^{-2}$，$f_S(1)=e^{-2}\cdot 2\cdot\frac{1}{3}$
- $E[S\wedge 2]=0\cdot f_S(0)+1\cdot f_S(1)+2\cdot[1-f_S(0)-f_S(1)]=1.6392$
- 期望赔付 $=E[(S-2)_+]=4-1.6392=2.36$

**答案：B. 2.36**

---

### Q27 — Mean Excess Loss

**考点**：f2-a, f2-m

> **27.** The random variable for a loss, $X$, has the following characteristics:
>
> | $x$ | $F(x)$ | $E(X \wedge x)$ |
> |-------|---------|----------------|
> | 0 | 0.0 | 0 |
> | 100 | 0.2 | 91 |
> | 200 | 0.6 | 153 |
> | 1000 | 1.0 | 331 |
>
> Calculate the mean excess loss for a deductible of 100.

**思路**：

$$
e(100)=\frac{E[X]-E[X\wedge 100]}{1-F(100)}=\frac{331-91}{0.8}=300
$$

（$E[X]=E[X\wedge 1000]=331$）

**答案：B. 300**

---

### Q28 — Normal Approximation (Reverse for $t$)

**考点**：f2-j

> **28.** A dam is proposed for a river that is currently used for salmon breeding. You have modeled:
>
> (i) For each hour the dam is opened the number of salmon that will pass through and reach the breeding grounds has a distribution with mean 100 and variance 900.
>
> (ii) The number of eggs released by each salmon has a distribution with mean 5 and variance 5.
>
> (iii) The number of salmon going through the dam each hour it is open and the numbers of eggs released by the salmon are independent.
>
> Calculate the least number of whole hours the dam should be left open so the probability that 10,000 eggs will be released is greater than 95% using the normal approximation for the aggregate number of eggs released.

**思路**（$t$ 小时）：

$$
E[S]=500t, \quad \mathrm{Var}(S)=100t\cdot 5+25\cdot 900t=23000t
$$

$$
P(S>10000)=0.95 \Rightarrow \frac{10000-500t}{\sqrt{23000t}}=-1.645
$$

解得 $t=22.26$，向上取整 **23**

**答案：B. 23**

---

### Q31 — Compound Poisson + Deductible + Frequency Change

**考点**：f2-f, f2-i

> **31.** A company insures a fleet of vehicles. Aggregate losses have a compound Poisson distribution. The expected number of losses is 20. Loss amounts, regardless of vehicle type, have exponential distribution with $\theta = 200$.
>
> To reduce the cost of the insurance, two modifications are to be made:
>
> (i) A certain type of vehicle will not be insured. It is estimated that this will reduce loss frequency by 20%.
> (ii) A deductible of 100 per loss will be imposed.
>
> Calculate the expected aggregate amount paid by the insurer after the modifications.

**思路**：

- 新 $\lambda=20\times 0.8=16$
- Exponential memoryless：$P(\text{no payment})=F(100)=1-e^{-0.5}=0.393$
- 每次损失期望赔付 $=0.393\times 0+0.607\times 200=121.4$
- 聚合期望 $=16\times 121.4=1942$

**答案：B. 1940**（四舍五入）

---

### Q34 — Two Types + Normal Approximation

**考点**：f2-i, f2-j

> **34.** Two types of insurance claims are made to an insurance company. For each type, the number of claims follows a Poisson distribution and the amount of each claim is uniformly distributed as follows:
>
> | Type | $\lambda$ | Claim Range |
> |------|-------------|-------------|
> | I | 12 | (0, 1) |
> | II | 4 | (0, 5) |
>
> The numbers of claims of the two types are independent and the claim amounts and claim numbers are independent.
>
> Calculate the normal approximation to the probability that the total of claim amounts in one year exceeds 18.

**思路**：

- Type I: $E[X_I]=0.5$，$\mathrm{Var}(X_I)=1/12$
- Type II: $E[X_{II}]=2.5$，$\mathrm{Var}(X_{II})=25/12$
- $E[S]=12(0.5)+4(2.5)=16$
- $\mathrm{Var}(S)=12(1/12)+(0.5)^2(12)+4(25/12)+(2.5)^2(4)=37.33$
- $P(S>18)\approx 1-\Phi\!\left(\frac{18-16}{\sqrt{37.33}}\right)=1-\Phi(0.327)=0.37$

**答案：A. 0.37**

---

### Q35 — Pareto + Per-Loss Deductible

**考点**：f2-a, f2-i

> **35.** The number of annual losses has a Poisson distribution with a mean of 5. The size of each loss has a Pareto distribution with $\theta = 10$ and $\alpha = 2.5$. An insurance policy for the losses has an ordinary deductible of 5 per loss.
>
> Calculate the expected value of the aggregate annual payments for this policy.

**思路**：

- $E[X]=\dfrac{10}{2.5-1}=6.667$
- $E[X\wedge 5]=\dfrac{10}{1.5}\left[1-\left(\dfrac{10}{15}\right)^{1.5}\right]=3.038$
- $E[(X-5)_+]=6.667-3.038=3.629$
- 聚合 $=5\times 3.629=18.15$

**答案：C. 18**

---

### Q41 — Variance of Aggregate with Deductible

**考点**：f2-i（进阶）

> **41.** For a collective risk model the number of losses, $N$, has a Poisson distribution with $\lambda = 20$.
>
> The common distribution of the individual losses has the following characteristics:
>
> (i) $E[X] = 70$
> (ii) $E[X \wedge 30] = 25$
> (iii) $\Pr(X > 30) = 0.75$
> (iv) $E[X^2 \mid X > 30] = 9000$
>
> An insurance covers aggregate losses subject to an ordinary deductible of 30 per loss.
>
> Calculate the variance of the aggregate payments of the insurance.

**思路**：

- 有赔付频率 $\lambda^*=0.75\times 20=15$
- 对 per-payment 变量，$E[(X-30)^2\mid X>30]=9000-60\cdot\dfrac{70-25}{0.75}-900=4500$
- Poisson 下 $\mathrm{Var}(S)=\lambda^*\cdot E[(X-30)^2\mid X>30]=15\times 4500=67500$

**答案：B. 67,500**

---

### Q42 — Aggregate Deductible (Discrete Severity)

**考点**：f2-k, f2-l

> **42.** For a collective risk model:
>
> (i) The number of losses has a Poisson distribution with $\lambda = 2$
> (ii) The common distribution of the individual losses is:
>
> | $x$ | $f_X(x)$ |
> |-------|-----------|
> | 1 | 0.6 |
> | 2 | 0.4 |
>
> An insurance covers aggregate losses subject to a deductible of 3.
>
> Calculate the expected aggregate payments of the insurance.

**思路**：

- $E[S]=2[0.6+2(0.4)]=2.8$
- 卷积得 $f_S(0)=e^{-2}$，$f_S(1)=1.2e^{-2}$，$f_S(2)=1.52e^{-2}$
- $E[(S-3)_+]=E[S]-3+3f_S(0)+2f_S(1)+1\cdot f_S(2)=0.7365$

**答案：A. 0.74**

---

### Q45 — Per-Payment Variable Variance

**考点**：f2-a（per-payment）

> **45.** For an insurance policy:
>
> (i) Losses can be 100, 200 or 300 with respective probabilities 0.2, 0.2, and 0.6.
> (ii) The policy has an ordinary deductible of 150 per loss.
> (iii) $Y^{P}$ is the claim payment per payment random variable.
>
> Calculate $\mathrm{Var}(X^P)$.

**思路**：

- $S_X(150)=0.8$；只有 200、300 产生赔付
- $Y^P=50$（prob 0.25），$Y^P=150$（prob 0.75）
- $E[Y^P]=125$，$E[(Y^P)^2]=17500$，$\mathrm{Var}=17500-125^2=1875$

**答案：B. 1875**

---

### Q58 — Compound Poisson Variance (Burr)

**考点**：f2-i, f2-c

> **58.** Aggregate losses are modeled as follows:
>
> (i) The number of losses has a Poisson distribution with $\lambda = 3$.
> (ii) The amount of each loss has a Burr distribution with $\alpha = 3, \theta = 2, \gamma = 1$.
> (iii) The number of losses and the amounts of the losses are mutually independent.
>
> Calculate the variance of aggregate losses.

**思路**：

- Compound Poisson：$\mathrm{Var}(S)=\lambda E[X^2]$
- Burr 查表：$E[X^2]=4$
- $\mathrm{Var}(S)=3\times 4=12$

**答案：A. 12**

---

### Q64 — Grouped Data + Deductible Impact

**考点**：f2-a（数据题）

> **64.** You are given the following loss data:
>
> | Size of Loss | Number of Claims | Ground-Up Total Losses |
> |-------------|------------------|------------------------|
> | 0 – 99 | 1100 | 58,500 |
> | 100 – 249 | 400 | 70,000 |
> | 250 – 499 | 300 | 120,000 |
> | 500 – 999 | 200 | 150,000 |
> | > 999 | 100 | 200,000 |
> | Total | 2100 | 598,500 |
>
> Calculate the percentage reduction in loss costs by moving from a 100 deductible to a 250 deductible.

**思路**：

- 无免赔：598,500
- 100 免赔：$598500-58500-1100\times 100=440{,}000$
- 250 免赔：$598500-58500-70000-600\times 250=320{,}000$
- 降幅：$(440000-320000)/440000=27\%$

**答案：B. 27%**

---

## 五、复习优先级建议

| 优先级 | 内容 | 对应 Sample |
|--------|------|-------------|
| ★★★ | Collective risk $E[S]$, $\mathrm{Var}(S)$ | Q21, 24, 34, 58 |
| ★★★ | Normal approximation | Q21, 24, 28, 34 |
| ★★★ | Deductible / $E[(X-d)_+]$ | Q16, 27, 31, 35, 45 |
| ★★☆ | Stop-loss / Aggregate deductible | Q20, 25, 42 |
| ★★☆ | Per-payment vs per-loss | Q16, 45 |
| ★☆☆ | $(a,b,0)$ 识别 | 题单未直接出现，但 Q22/30/43 在 full sample 中 |

---

## 相关链接

- Day 4 题单：[[../exercises/sprint-day04-F2-aggregate-models-ProblemSet|sprint-day04-F2-aggregate-models-ProblemSet.md]]
- Day 4 完整题目：[[../exercises/sprint-day04-F2-FULL-Questions|sprint-day04-F2-FULL-Questions.md]]
- 练习账本：[[../FAM-Practice-Dashboard|FAM-Practice-Dashboard.md]]
