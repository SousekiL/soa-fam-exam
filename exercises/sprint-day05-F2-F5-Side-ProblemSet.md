# Day 5 — S 侧急救：T2 聚合模型 + T5 定价/准备金

> **目标**：找回 S 侧记忆，掌握聚合损失和定价核心
> **时间**：T2 公式 1h + T2 做题 1.5h + T5 公式 0.5h + T5 做题 1h + 评分 1h
> **来源**：SOA FAM-S Sample Questions (2024-10)

---

## 一、T2 核心公式

### 聚合模型（Collective Risk）
- $E[S] = E[N]E[X]$
- $Var(S) = E[N]Var(X) + Var(N)E[X]^2$
- Compound Poisson: $E[S] = \lambda E[X]$, $Var(S) = \lambda E[X^2]$
- $M_S(t) = M_N(\ln M_X(t))$

### 个体风险模型
- $E[S] = \sum E[X_i]$, $Var(S) = \sum Var(X_i)$（独立）

### 正态近似
$P(S \le s) \approx \Phi\left(\frac{s-E[S]}{\sqrt{Var(S)}}\right)$

### 免赔额
- $E[X \wedge d] = \int_0^d S(x)dx$
- Expected cost per loss = $E[(X-d)_+]$ = $E[X] - E[X \wedge d]$

### VaR / TVaR
- VaR$_p(X) = F_X^{-1}(p)$
- TVaR$_p(X) = E[X | X > \text{VaR}_p]$

---

## 二、T2 题目（10 题，FAM-S Sample）

| 顺序 | 题号 | 考点 | 限时 |
|------|------|------|------|
| 1 | 16 | Aggregate losses | 10min |
| 2 | 20 | Compound geometric | 10min |
| 3 | 21 | Collective risk, game | 8min |
| 4 | 24 | Compound Poisson | 10min |
| 5 | 25 | Aggregate discrete severity | 10min |
| 6 | 31 | Compound Poisson, exponential | 10min |
| 7 | 34 | Two types, aggregate variance | 10min |
| 8 | 41 | Collective risk, normal approx | 10min |
| 9 | 42 | Aggregate model | 10min |
| 10 | 58 | Aggregate calculation | 10min |

**限时**：1.5h

---

## 三、T5 核心公式

### Chain-Ladder
- $\hat{f}_j = \frac{\sum C_{i,j+1}}{\sum C_{i,j}}$
- $\hat{C}_{i,n} = C_{i,n-i} \cdot \hat{f}_{n-i} \cdots \hat{f}_{n-1}$

### Bornhuetter-Ferguson
- $\hat{C}_{i,n} = C_{i,n-i} + (1-\beta_{n-i})\hat{UL}_i$

### Loss Cost Method
- $\text{Rate} = \frac{\text{Loss Cost} + \text{Fixed Expense}}{1 - VE\% - Q}$

---

## 四、T5 题目（5 题，FAM-S Sample）

| 顺序 | 题号 | 考点 | 限时 |
|------|------|------|------|
| 1 | 8 | Ratemaking, ELR | 10min |
| 2 | 12 | Experience rating | 10min |
| 3 | 38 | Reserving | 10min |
| 4 | 56 | Rate change | 8min |
| 5 | 70 | Loss ratio method | 8min |

**限时**：1h

---

## 五、评分后行动

- T2 正确 ≥ 7/10 → T2 合格
- T5 正确 ≥ 3/5 → T5 合格
- 任一不达标 → 对应 topic 加练 5 题（用 ASM/ACTEX）

---

## 参考答案

FAM-S Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`
