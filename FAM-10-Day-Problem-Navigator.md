# FAM 10 天冲刺 — 每日练习题导航

> **使用说明**：每天按表执行，做完后立即评分
> **FAM-L Solutions**: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
> **FAM-S Solutions**: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`

---

## Day 1 — 6/20（周五）：T8 生存模型突击

**目标**：生存函数、死亡力、生命表、分数年龄、选择/终极模型
**时间**：公式 1h + 做题 2h + 评分 1h

### 核心公式（做题前必须默写一遍）
- $S(x)$, $f(x)$, $\mu_x = f/S = -d/dx \ln S(x)$
- $p_x = l_{x+1}/l_x$, $q_x = 1-p_x$, ${}_tp_x = l_{x+t}/l_x$
- $e_x = \sum_{k=1}^\infty {}_kp_x$, $\mathring{e}_x = \int_0^\infty {}_tp_x dt$
- UDD: ${}_tq_x = tq_x$, $l_{x+t} = l_x - td_x$
- Constant force: ${}_tp_x = e^{-\mu t}$
- Select: $l_{[x]+r}$ vs $l_{x+r}$

### 题目清单（15 题，FAM-L Sample）

| 顺序 | 题号 | 考点 | 限时 |
|------|------|------|------|
| 1 | 2.6 | $S(x) \to \mu_x$ | 4min |
| 2 | 2.7 | 分段生存函数 | 4min |
| 3 | 2.1 | $\omega$ + $e_x$ | 6min |
| 4 | 2.3 | Gompertz, $f_x(t)$ | 5min |
| 5 | 2.8 | Constant force, mixture | 6min |
| 6 | 2.10 | $\mu \to l_{x+t}$ | 5min |
| 7 | 2.12 | $Var[T_0]$ | 6min |
| 8 | 2.11 | **UDD + CF 混合** | 8min |
| 9 | 2.5 | $e_x$ 递归 | 6min |
| 10 | 3.5 | Select + constant force | 6min |
| 11 | 3.6 | Select table + 分数年龄 | 6min |
| 12 | 3.13 | Select/ultimate 查表 | 5min |
| 13 | 2.9 | Makeham + 方差 | 7min |
| 14 | 3.8 | 生命表群体计算 | 6min |
| 15 | 3.14 | 生命表信息推导 | 6min |

**总计限时**：约 86min → **目标 2h 内完成**

### 评分后行动
- 正确 ≥ 10/15 (67%) → 进入 Day 2
- 正确 7–9 (47–60%) → 晚上加做 3.9, 3.11, 3.12
- 正确 < 7 (<47%) → **警告：需重读 ASM L8–12**

---

## Day 2 — 6/21（周六）：T9 现值随机变量（保险+年金）

**核心公式**：
- $A_x = \sum v^{k+1} {}_kp_x q_{x+k}$
- $\ddot{a}_x = \sum_{k=0}^\infty v^k {}_kp_x$
- **$A_x + d\ddot{a}_x = 1$（必考）**
- $Var(Z) = {}^2A_x - (A_x)^2$

**题目（15 题，FAM-L Ch 4–5）**：
4.1, 4.2, 4.3, 4.5, 4.6, 4.7, 4.8, 4.9, 5.1, 5.2, 5.3, 5.4, 5.5, 5.7, 5.8

---

## Day 3 — 6/22（周日）：T10 保费与准备金（上）

**核心公式**：
- $P = A/\ddot{a}$ (equivalence principle)
- ${}_0L = PV(\text{benefits}) - PV(\text{premiums})$
- Prospective: ${}_tV = APV(\text{future benefits}) - APV(\text{future premiums})$
- Recursive: $({}_tV + P)(1+i) = q_{x+t} \cdot b + p_{x+t} \cdot {}_{t+1}V$

**题目（15 题，FAM-L Ch 6–7 前半）**：
6.1, 6.2, 6.3, 6.5, 6.7, 6.8, 6.10, 6.11, 6.12, 6.13, 7.1, 7.2, 7.4, 7.5, 7.6

---

## Day 4 — 6/23（周一）：T10 准备金（下）+ L 侧 Checkpoint

**题目（15 题，FAM-L Ch 6–7 后半）**：
6.14, 6.15, 6.16, 6.17, 6.18, 7.7, 7.8, 7.9, 7.10, 7.11, 7.12, 7.13, 7.14, 7.15, 7.16

**晚上 Checkpoint**：Day 1–4 错题中抽 10 题重做

---

## Day 5 — 6/24（周二）：S 侧 — T2 聚合模型 + T5 定价/准备金

**T2 核心公式**：
- $E[S] = E[N]E[X]$, $Var(S) = E[N]Var(X) + Var(N)E[X]^2$
- Compound Poisson: $M_S(t) = \exp(\lambda(M_X(t)-1))$
- VaR, TVaR

**T2 题目（10 题，FAM-S）**：16, 20, 21, 24, 25, 31, 34, 41, 42, 58

**T5 核心公式**：
- Chain-ladder, BF, Loss cost method

**T5 题目（5 题，FAM-S）**：8, 12, 38, 56, 70

---

## Day 6 — 6/25（周三）：Mock 1（完整 34 题）

**Mock 组成建议**：
- 从 FAM-L Sample 抽 17 题（T8:4, T9:6, T10:7）
- 从 FAM-S Sample 抽 17 题（T2:8, T5:5, T1/T3/T4/T6:4 混合）
- **严格 3.5h，不暂停**

---

## Day 7 — 6/26（周四）：Mock 1 复盘 + 薄弱点消灭

- 上午：逐题复盘错因（概念/公式/计算/误读）
- 下午：Top 2 薄弱 topic 各做 10 题
- 晚上：更新个人公式表 + trigger 清单

---

## Day 8 — 6/27（周五）：Mock 2（完整 34 题）

**Mock 来源**：ASM Practice Exam 或 ACTEX Mock Test
**严格 3.5h**

---

## Day 9 — 6/28（周六）：最后 gaps + 公式肌肉记忆

- 上午：Mock 共同薄弱点 10–15 题
- 下午：**手写默写公式表**（A4 一页，不看笔记）
- 晚上：trigger 清单 + 轻量 5 题

---

## Day 10 — 6/29（周日）：轻量维持

- 上午：公式表 20min + 5 easy 题
- 下午：trigger 清单
- 晚上：22:00 前入睡

---

## 考试日 — 7/1（周二）

| 时间 | 任务 |
|------|------|
| 考前 1h | 公式表 10min + trigger 5min |
| 考试中 | 第一遍确定的（≤4min）→ 标记耗时题 → 第二遍攻克 → 第三遍检查无空白 |

---

## 舍弃内容（考到就猜 B）

T1, T3, T4, T6, T7 — 不倒扣分，不留空白

---

## 配套文件

- 10 天计划: `Exams-FAM/FAM-10-Day-Sprint-Plan-2026-06-20-to-2026-07-01.md`
- 本题单: `Exams-FAM/FAM-10-Day-Problem-Navigator.md`
- FAM-L Questions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-questions.md`
- FAM-L Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
- FAM-S Questions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-questions.md`
- FAM-S Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-s-sample-solutions.md`
