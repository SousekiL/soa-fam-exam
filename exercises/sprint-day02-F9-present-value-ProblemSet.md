# Day 2 — F9 Present Value Random Variables 限时题单

> **目标**：掌握寿险/年金现值计算，限时完成 15 道官方样题
> **时间**：公式 1.5h + 做题 2h + 评分 1h
> **来源**：SOA FAM-L Sample (2024-10), Chapter 4–5

---

## 核心公式（做题前默写一遍）

### 离散型寿险

| 险种 | 期望 $E[Z]$ | 方差 $Var(Z)$ |
|------|-------------|---------------|
| Whole life | $A_x = \sum_{k=0}^\infty v^{k+1} {}_kp_x q_{x+k}$ | ${}^2A_x - (A_x)^2$ |
| n-year term | $A_{x:\overline{n}|}^1 = \sum_{k=0}^{n-1} v^{k+1} {}_kp_x q_{x+k}$ | ${}^2A_{x:\overline{n}|}^1 - (A_{x:\overline{n}|}^1)^2$ |
| n-year pure endowment | ${}_nE_x = v^n {}_np_x$ | ${}^2_nE_x - ({}_nE_x)^2$ |
| n-year endowment | $A_{x:\overline{n}|} = A_{x:\overline{n}|}^1 + {}_nE_x$ | — |
| m-year deferred WL | ${}_{m|}A_x = v^m {}_mp_x A_{x+m}$ | — |

### 离散型年金

| 年金 | 期望 | 核心恒等式 |
|------|------|-----------|
| Whole life annuity-due | $\ddot{a}_x = \sum_{k=0}^\infty v^k {}_kp_x$ | **$A_x + d\ddot{a}_x = 1$** |
| n-year temporary annuity-due | $\ddot{a}_{x:\overline{n}|} = \sum_{k=0}^{n-1} v^k {}_kp_x$ | $A_{x:\overline{n}|} + d\ddot{a}_{x:\overline{n}|} = 1$ |
| Whole life annuity-immediate | $a_x = \sum_{k=1}^\infty v^k {}_kp_x$ | $a_x = \ddot{a}_x - 1$ |
| n-year temporary annuity-immediate | $a_{x:\overline{n}|} = \sum_{k=1}^n v^k {}_kp_x$ | $a_{x:\overline{n}|} = \ddot{a}_{x:\overline{n}|} - 1 + {}_nE_x$ |

### 连续型

| 险种 | 期望 | UDD 近似 |
|------|------|----------|
| Continuous WL insurance | $\bar{A}_x = \int_0^\infty v^t {}_tp_x \mu_{x+t} dt$ | $\bar{A}_x \approx \frac{i}{\delta} A_x$ |
| Continuous WL annuity | $\bar{a}_x = \int_0^\infty v^t {}_tp_x dt$ | $\bar{A}_x + \delta\bar{a}_x = 1$ |

### 方差公式

- $Var(Z_{WL}) = {}^2A_x - (A_x)^2$（${}^2A_x$ 用 $v^2$ 即 $j=(1+i)^2-1$ 计算）
- $Var(\ddot{a}_{\overline{K+1}|}) = \frac{{}^2A_x - (A_x)^2}{d^2}$
- $Var(\bar{a}_{\overline{T}|}) = \frac{{}^2\bar{A}_x - (\bar{A}_x)^2}{\delta^2}$

### 递归关系

- $A_x = vq_x + vp_x A_{x+1}$
- $\ddot{a}_x = 1 + vp_x \ddot{a}_{x+1}$

---

## 题目清单（15 题，FAM-L Sample Chapter 4–5）

**文件位置**：`actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-questions.md`

| 顺序 | 题号 | 考点 | 难度 | 限时 |
|------|------|------|------|------|
| 1 | 4.1 | Special whole life PV | Medium | 8min |
| 2 | 4.2 | 2-year term insurance | Medium | 8min |
| 3 | 4.3 | Insurance PV calc | Medium | 8min |
| 4 | 4.5 | 30-year term table lookup | Easy | 6min |
| 5 | 4.6 | 3-year term recursive | Medium | 8min |
| 6 | 4.7 | Pure endowment | Medium | 8min |
| 7 | 4.8 | Whole life variance | Medium | 10min |
| 8 | 4.9 | Insurance identity | Medium | 8min |
| 9 | 4.10 | PV random variable expression | Hard | 8min |
| 10 | 4.12 | Three products comparison | Medium | 10min |
| 11 | 4.14 | Group fund survival | Medium | 10min |
| 12 | 5.1 | Annuity-due recursive | Medium | 8min |
| 13 | 5.2 | Annuity moment | Medium | 8min |
| 14 | 5.5 | Annuity-due variance | Medium | 10min |
| 15 | 5.8 | Certain and life annuity | Medium | 10min |

**限时总计**：约 120min = **2h**

---

## 做题流程

1. 默写上方核心公式（30min）
2. 打开 FAM-L Sample，定位题目，设定 2h 计时器
3. 按顺序做，标记 ✅/🚩/❓
4. 休息 15min
5. 对照 Solutions 批改
6. 错题笔记

---

## 评分后自检

- 正确 ≥ 10/15 (67%) → 进入 Day 3
- 正确 7–9 (47–60%) → Day 2 晚上加做 4.4, 4.11, 5.3, 5.4
- 正确 < 7 (<47%) → **重读 ASM L13–24 或 ACTEX Ch 3–4**

---

## 常见陷阱

1. **Timing 关键词**：
   - "end of year of death" = 离散 $v^{K+1}$
   - "moment of death" = 连续 $v^T$
   - "beginning of year" = annuity-due
   - "end of year" = annuity-immediate

2. **$d$ vs $\delta$ vs $i$**：
   - $d = i/(1+i)$, $\delta = \ln(1+i)$
   - UDD 连续近似用 $i/\delta$

3. **Variance 中 ${}^2A$**：用 $j=(1+i)^2-1$ 计算，不是 $(A_x)^2$

4. **Select table**：$A_{[x]}$ 用 select 死亡率，$A_{[x]+r}$ 中 $r \ge$ select period 时用 ultimate

5. **Recursive 方向**：$A_x = vq_x + vp_x A_{x+1}$（从 $x$ 往后推）

---

## 参考答案位置

Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
