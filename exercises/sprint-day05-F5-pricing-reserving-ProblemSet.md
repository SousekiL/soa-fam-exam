# Day 5 — F5 Pricing & Reserving (Short-Term) + L 侧混合 限时题单

> **目标**：掌握短期险定价/准备金方法 + L 侧混合巩固
> **时间**：T5 公式 1h + T5 做题 1.5h + L 混合 1h + 评分 1h = 4.5h
> **来源**：SOA FAM-S Sample (2024-10) + FAM-L Sample

---

## T5 核心公式（快速回顾）

### Chain-Ladder Method

Development factors:
$$\hat{f}_j = \frac{\sum_{i=0}^{n-j-1} C_{i,j+1}}{\sum_{i=0}^{n-j-1} C_{i,j}}$$

Projected ultimate:
$$\hat{C}_{i,n} = C_{i,n-i} \cdot \hat{f}_{n-i} \cdot \hat{f}_{n-i+1} \cdots \hat{f}_{n-1}$$

IBNR = $\hat{C}_{i,n} - C_{i,n-i}$

### Bornhuetter-Ferguson (BF)

$$\hat{C}_{i,n} = C_{i,n-i} + (1-\beta_{n-i}) \cdot \hat{UL}_i$$

$\beta_j$ = cumulative development factor to year $j$

### Expected Loss Ratio (ELR)

$$\hat{C}_{i,n} = \hat{LR} \cdot EP_i$$

### Premium Calculation

**Loss cost method**:
$$\text{Rate} = \frac{\text{Loss Cost} + \text{Fixed Expense}}{1 - VE\% - Q}$$

**Loss ratio method**:
$$\text{Indicated Change} = \frac{\text{Experienced LR}}{\text{Target LR}} - 1$$

### Trend & On-Level

- Premium trend: adjust historical premium to future level
- Loss trend: adjust historical losses to future level
- On-level factor: adjust historical premium to current rate level

---

## T5 题目清单（10 题，FAM-S Sample）

**文件位置**：`actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-questions.md`

| 顺序 | 题号 | 考点 | 限时 |
|------|------|------|------|
| 1 | 8 | Ratemaking, ELR | 10min |
| 2 | 12 | Experience rating | 10min |
| 3 | 18 | Towing, ratemaking | 10min |
| 4 | 38 | Reserving method | 10min |
| 5 | 48 | Loss ratio | 8min |
| 6 | 54 | Trend | 8min |
| 7 | 56 | Rate change | 8min |
| 8 | 68 | Earned premium | 8min |
| 9 | 70 | Loss ratio method | 8min |
| 10 | 71 | Rate indication | 8min |

**T5 限时**：约 88min → **目标 1.5h 内完成**

---

## L 侧混合题目（10 题，FAM-L Sample）

**目的**：巩固 Day 1–4 所学，防止遗忘

| 顺序 | 题号 | 考点 | 限时 |
|------|------|------|------|
| 1 | 2.13 | Makeham, select | 8min |
| 2 | 3.8 | Life table, population | 8min |
| 3 | 4.4 | Increasing whole life | 8min |
| 4 | 4.11 | Increasing insurance | 8min |
| 5 | 4.15 | Special whole life | 8min |
| 6 | 4.16 | Select table, annuity | 8min |
| 7 | 5.4 | Lottery, annuity | 8min |
| 8 | 5.6 | Group annuity | 8min |
| 9 | 6.4 | Whole life annuity reserve | 8min |
| 10 | 6.9 | Term insurance, select | 8min |

**L 混合限时**：80min → **目标 1h 内完成**

---

## 做题流程

1. 快速回顾 T5 公式（30min）
2. **上午/下午**：T5 10 题，设定 1.5h 计时器
3. **休息 15min**
4. **下午/晚上**：L 混合 10 题，设定 1h 计时器
5. 对照 Solutions 批改
6. 错题笔记

---

## 评分后自检

- T5 正确 ≥ 7/10 (70%) → OK
- L 混合正确 ≥ 6/10 (60%) → OK
- 任一低于 → 对应 topic 加做 5 题

---

## T5 常见陷阱

1. **Chain-ladder $C_{i,j}$**：cumulative claims，不是 incremental
2. **BF $(1-\beta)$**：$\beta$ = % reported，$(1-\beta)$ = % NOT reported
3. **Ratemaking 分母**：$1 - VE\% - Q$，不要漏掉 profit loading $Q$
4. **Trend 方向**：Loss trend > 1 表示 future losses 更高
5. **Earned vs Written Premium**：ratemaking 用 Earned Premium

---

## 参考答案位置

- FAM-S Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`
- FAM-L Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
