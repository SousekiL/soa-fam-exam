# Day 3 — F10 Premiums & Policy Values 限时题单

> **目标**：掌握保费计算和准备金评估，限时完成 15 道官方样题
> **时间**：公式 1.5h + 做题 2h + 评分 1h
> **来源**：SOA FAM-L Sample (2024-10), Chapter 6–7

---

## 核心公式（做题前默写一遍）

### 净保费（Equivalence Principle）

| 险种 | 净保费公式 |
|------|-----------|
| Whole life | $P_x = A_x / \ddot{a}_x$ |
| n-year term | $P_{x:\overline{n}|}^1 = A_{x:\overline{n}|}^1 / \ddot{a}_{x:\overline{n}|}$ |
| n-year endowment | $P_{x:\overline{n}|} = A_{x:\overline{n}|} / \ddot{a}_{x:\overline{n}|}$ |
| m-payment WL | ${}_mP_x = A_x / \ddot{a}_{x:\overline{m}|}$ |

### 未来损失随机变量

- ${}_0L = PV(\text{Benefits}) - PV(\text{Net Premiums})$
- $E[{}_0L] = 0$（equivalence principle）

### 准备金（Policy Value）

**Prospective（最通用）**：
$${}_tV = APV(\text{Future Benefits}) - APV(\text{Future Premiums})$$

**Recursive（考试最爱考）**：
$$({}_tV + P)(1+i) = q_{x+t} \cdot b_{t+1} + p_{x+t} \cdot {}_{t+1}V$$

变形：
- ${}_{t+1}V = \frac{({}_tV + P)(1+i) - q_{x+t} \cdot b}{p_{x+t}}$
- ${}_tV = \frac{q_{x+t} \cdot b + p_{x+t} \cdot {}_{t+1}V}{1+i} - P$

**Special Formulas（Whole Life）**：

| 方法 | 公式 | 适用范围 |
|------|------|----------|
| Annuity ratio | ${}_tV_x = 1 - \frac{\ddot{a}_{x+t}}{\ddot{a}_x}$ | Whole life only |
| Premium difference | ${}_tV_x = (P_{x+t} - P_x) \ddot{a}_{x+t}$ | Whole life only |
| Paid-up insurance | ${}_tV_x = A_{x+t} - P_x \ddot{a}_{x+t}$ | Whole life only |

**Endowment / Term**：
- ${}_tV_{x:\overline{n}|} = A_{x+t:\overline{n-t}|} - P_{x:\overline{n}|} \ddot{a}_{x+t:\overline{n-t}|}$
- Term: $t \ge n$ 时 ${}_tV = 0$

### Gross Premium & Expense

- $G \cdot \ddot{a} = APV(\text{Benefits}) + APV(\text{Expenses})$
- Expense reserve = $APV(\text{Future Expenses}) - APV(\text{Future Expense Loadings})$

---

## 题目清单（15 题，FAM-L Sample Chapter 6–7）

**文件位置**：`actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-questions.md`

| 顺序 | 题号 | 考点 | 难度 | 限时 |
|------|------|------|------|------|
| 1 | 6.1 | 2-payment term, prospective | Medium | 10min |
| 2 | 6.2 | 10-year term, net premium | Medium | 10min |
| 3 | 6.5 | WL, annuity ratio reserve | Medium | 8min |
| 4 | 6.7 | Endowment, premium | Medium | 10min |
| 5 | 6.10 | 3-year term, recursive | Hard | 12min |
| 6 | 6.11 | WL, net premium reserve | Medium | 10min |
| 7 | 6.12 | Reserve recursion | Medium | 10min |
| 8 | 6.13 | Prospective reserve | Medium | 10min |
| 9 | 6.14 | Special reserve | Medium | 10min |
| 10 | 6.16 | Endowment reserve | Medium | 10min |
| 11 | 7.1 | Policy value calc | Medium | 10min |
| 12 | 7.2 | Endowment policy value | Medium | 10min |
| 13 | 7.4 | Policy value identity | Medium | 10min |
| 14 | 7.5 | Reserve relation | Medium | 10min |
| 15 | 7.6 | Premium difference | Medium | 10min |

**限时总计**：约 150min → **目标 2h 内完成**（做不完的标记🚩）

---

## 做题流程

1. 默写核心公式（30min）
2. 打开 FAM-L Sample，设定 2h 计时器
3. 按顺序做，标记 ✅/🚩/❓
4. 休息 15min，对照 Solutions 批改
5. 错题笔记

---

## 评分后自检

- 正确 ≥ 10/15 (67%) → 进入 Day 4
- 正确 7–9 → 晚上加做 6.3, 6.8, 6.9, 7.3
- 正确 < 7 → **重读 ASM L25–41 或 ACTEX Ch 5–7**

---

## 常见陷阱

1. **Recursive 公式中 $b$**：benefit amount，可能是 1 或 1000，注意保额
2. **Prospective 时间点**：${}_tV$ 是时刻 $t$，刚缴完第 $t+1$ 次保费（due）
3. **Annuity ratio 仅限 WL**：Endowment/Term 不能用 $1 - \ddot{a}_{x+t}/\ddot{a}_x$
4. **Modified reserve FPT**：${}_1V^{FPT} = 0$（第一年保费 = 死亡成本）
5. **$P_{x:\overline{n}|}^1$ vs $P_{x:\overline{n}|}$**：上标 1 = term only，无上标 = endowment
6. **Gross premium 费用**：百分比费用 + 固定费用，注意发生时点

---

## 参考答案位置

Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
