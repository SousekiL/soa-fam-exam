# Day 4 — F2 Severity, Frequency & Aggregate Models 限时题单

> **目标**：找回 S 侧记忆，掌握聚合模型、VaR、TVaR
> **时间**：公式 1h + 做题 2h + 评分 1h
> **来源**：SOA FAM-S Sample (2024-10)

---

## 核心公式（快速回顾）

### 频率分布

| 分布 | $E[N]$ | $Var(N)$ | PGF/MGF |
|------|--------|----------|---------|
| Poisson | $\lambda$ | $\lambda$ | $e^{\lambda(e^t-1)}$ |
| Binomial | $mq$ | $mq(1-q)$ | $(1-q+qe^t)^m$ |
| Negative Binomial | $r\beta$ | $r\beta(1+\beta)$ | $(1-\beta(e^t-1))^{-r}$ |
| Geometric | $\beta$ | $\beta(1+\beta)$ | $(1-\beta(e^t-1))^{-1}$ |

### Severity 分布

| 分布 | $E[X]$ | $Var(X)$ |
|------|--------|----------|
| Exponential | $\theta$ | $\theta^2$ |
| Pareto $(\alpha,\theta)$ | $\frac{\theta}{\alpha-1}$ ($\alpha>1$) | $\frac{\theta^2\alpha}{(\alpha-1)^2(\alpha-2)}$ |
| Uniform $(a,b)$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ |

### Collective Risk Model

$S = \sum_{i=1}^N X_i$

- $E[S] = E[N] \cdot E[X]$
- $Var(S) = E[N] \cdot Var(X) + Var(N) \cdot E[X]^2$
- $M_S(t) = M_N(\ln M_X(t))$

**Compound Poisson** ($N \sim Poisson(\lambda)$)：
- $E[S] = \lambda E[X]$
- $Var(S) = \lambda E[X^2]$
- $M_S(t) = \exp(\lambda(M_X(t)-1))$

**Individual Risk Model**：
- $E[S] = \sum E[X_i]$
- $Var(S) = \sum Var(X_i)$ (independent)

### Normal Approximation

$P(S \le s) \approx \Phi\left(\frac{s-E[S)}{\sqrt{Var(S)}}\right)$

### Deductible & Limit

| 修改 | Expected cost |
|------|--------------|
| Ordinary deductible $d$ | $E[(X-d)_+] = E[X] - E[X \wedge d]$ |
| $E[X \wedge d]$ | $\int_0^d S(x)dx$ |
| Franchise deductible | $E[(X-d)_+] + d \cdot S(d)$ |
| Policy limit $u$ | $E[X \wedge u]$ |
| Coinsurance $\alpha$ | $\alpha \cdot E[Y]$ |

### VaR & TVaR

- **VaR**$_p(X) = F_X^{-1}(p) = \inf\{x: F(x) \ge p\}$
- **TVaR**$_p(X) = E[X | X > VaR_p] = \frac{1}{1-p}\int_p^1 VaR_u du$
- Continuous: $TVaR_p = \frac{1}{1-p}\int_{VaR_p}^\infty x f(x)dx$

### $(a,b,0)$ Class

$p_k = (a + b/k)p_{k-1}$

| 分布 | $a$ | $b$ |
|------|-----|-----|
| Poisson | 0 | $\lambda$ |
| Binomial | $-\frac{q}{1-q}$ | $(m+1)\frac{q}{1-q}$ |
| Neg Binomial | $\frac{\beta}{1+\beta}$ | $(r-1)\frac{\beta}{1+\beta}$ |

---

## 题目清单（15 题，FAM-S Sample）

**文件位置**：`actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-questions.md`

| 顺序 | 题号 | 考点 | 难度 | 限时 |
|------|------|------|------|------|
| 1 | 16 | Aggregate losses | Medium | 10min |
| 2 | 20 | Compound distribution | Medium | 10min |
| 3 | 21 | Collective risk model | Medium | 8min |
| 4 | 24 | Compound Poisson | Medium | 10min |
| 5 | 25 | Aggregate discrete severity | Medium | 10min |
| 6 | 31 | Compound Poisson, exponential | Medium | 10min |
| 7 | 34 | Two types aggregate | Medium | 10min |
| 8 | 35 | Deductible + aggregate | Hard | 12min |
| 9 | 41 | Collective risk, Poisson | Medium | 10min |
| 10 | 42 | Aggregate model | Medium | 10min |
| 11 | 27 | VaR/TVaR | Medium | 8min |
| 12 | 28 | Stop-loss | Medium | 8min |
| 13 | 45 | Deductible, expected cost | Medium | 8min |
| 14 | 58 | Aggregate calculation | Medium | 10min |
| 15 | 64 | Loss distribution | Medium | 8min |

**限时总计**：约 132min → **目标 2h 内完成**

---

## 做题流程

1. 快速回顾公式（30min）
2. 打开 FAM-S Sample，设定 2h 计时器
3. 按顺序做，标记 ✅/🚩/❓
4. 休息 15min，对照 Solutions 批改
5. 错题笔记

---

## 评分后自检

- 正确 ≥ 10/15 (67%) → 进入 Day 5
- 正确 7–9 → 晚上加做 26, 29, 46, 50
- 正确 < 7 → **快速回顾 ASM L56–62**

---

## 常见陷阱

1. **$E[X^2]$ vs $(E[X])^2$**：Compound Poisson $Var(S)=\lambda E[X^2]$，不是 $\lambda(E[X])^2$
2. **Per-loss vs Per-payment**：Per-loss 含所有损失；Per-payment 只含超过免赔额的部分
3. **Inflation 顺序**：先通胀再应用免赔额
4. **TVaR 计算**：先算 VaR，再算条件期望；Pareto TVaR 有闭式公式
5. **Deductible + Limit 组合**：先 limit $(X \wedge u)$，再 deductible $((X \wedge u)-d)_+$

---

## 参考答案位置

Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`
