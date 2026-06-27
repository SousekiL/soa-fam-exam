# Day 1 — F8 Mortality Models 限时题单

> **目标**：从零掌握 T8 核心，限时完成 15 道官方样题。
> **时间限制**：2h 做题 + 1h 评分复盘 = **总计 3h**
> **来源**：SOA FAM-L Sample Questions (2024-10)

---

## 核心公式（做题前必须读一遍，做题时不查笔记）

### 基础生存函数
- $S_0(x) = P(T_0 > x)$, $F_0(x) = 1 - S_0(x)$
- $f_0(x) = -S_0'(x) = F_0'(x)$
- **Force of mortality**: $\mu_x = \frac{f_0(x)}{S_0(x)} = -\frac{d}{dx}\ln S_0(x)$
- $S_0(x) = \exp\left(-\int_0^x \mu_t \, dt\right)$

### 生命表符号
- $l_x = l_0 \cdot S_0(x)$
- $d_x = l_x - l_{x+1}$
- $p_x = \frac{l_{x+1}}{l_x} = 1 - q_x$
- ${}_tp_x = \frac{S_0(x+t)}{S_0(x)} = \frac{l_{x+t}}{l_x}$
- ${}_tq_x = 1 - {}_tp_x$
- ${}_{m|n}q_x = {}_mp_x \cdot {}_nq_{x+m}$ (deferred mortality)

### 期望寿命
- Curtate: $e_x = \sum_{k=1}^\infty {}_kp_x$
- Complete: $\mathring{e}_x = \int_0^\infty {}_tp_x \, dt$
- 关系：$\mathring{e}_x \approx e_x + 0.5$ (UDD 下精确)

### 分数年龄假设

**UDD (Uniform Distribution of Deaths)**：
- $l_{x+t} = l_x - t \cdot d_x$, $0 \le t \le 1$
- ${}_tq_x = t \cdot q_x$
- ${}_tq_{x+s} = \frac{t \cdot q_x}{1 - s \cdot q_x}$, $0 \le s \le 1$, $0 \le t \le 1-s$
- $\mu_{x+t} = \frac{q_x}{1 - t \cdot q_x}$

**Constant Force of Mortality**：
- ${}_tp_x = e^{-\mu t}$
- $S(x+t) = S(x) \cdot e^{-\mu t}$
- ${}_tq_{x+s} = 1 - e^{-\mu t}$ (independent of $s$!)

### Select & Ultimate
- $p_{[x]+r}$ vs $p_{x+r}$：select period 内死亡率更低
- $p_{[x]+r} = p_{x+r}$ when $r \ge$ select period

### 常见死亡率法则

| 法则 | $\mu_x$ | 备注 |
|------|---------|------|
| Constant | $\mu$ | ${}_tp_x = e^{-\mu t}$ |
| Gompertz | $B c^x$ | $rac{{}_tp_x}{{}_tp_y} = g^{c^y(c^t-1)}$ |
| Makeham | $A + B c^x$ | |
| Weibull | $k x^n$ | |

---

## 题目清单（从 SOA FAM-L Sample 抽取）

**文件位置**：`actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-questions.md`

| # | Sample 题号 | Topic | 难度 | 建议用时 |
|---|-------------|-------|------|----------|
| 1 | **2.1** | Survival function → $\omega$, $e_x$ | Medium | 8min |
| 2 | **2.2** | Mixture / two-year survival | Medium | 10min |
| 3 | **2.3** | Gompertz Law, $f_x(t)$ | Medium | 8min |
| 4 | **2.4** | $tq_0$ given, $\mathring{e}_x$ | Medium | 8min |
| 5 | **2.5** | Life table recursion, $e_x$ | Medium | 10min |
| 6 | **2.6** | Survival function → $\mu_x$ | Easy | 5min |
| 7 | **2.7** | Piecewise survival function | Medium | 8min |
| 8 | **2.8** | Constant force, population mixture | Medium | 10min |
| 9 | **2.9** | Makeham's Law, variance of survivors | Hard | 12min |
| 10 | **2.10** | Force of mortality, $l_x$ given | Medium | 8min |
| 11 | **2.11** | UDD + constant force mixed | Hard | 12min |
| 12 | **2.12** | $tq_0$ given, $Var[T_0]$ | Medium | 10min |
| 13 | **3.5** | Select table, constant force | Medium | 10min |
| 14 | **3.6** | Select table extract, probability | Medium | 10min |
| 15 | **3.7** | Select period, two-year select | Medium | 10min |

**总建议用时：约 139min ≈ 2.3h**（限时 2h，做不完的先标记 🚩 跳过）

---

## 做题流程

1. **准备**：
   - 打印或打开上述 Sample 文件
   - 准备计算器、草稿纸
   - 设定 2h 计时器

2. **第一遍（2h 限时）**：
   - 按顺序做题
   - 不确定的题目标记 🚩，选一个最可能的答案后跳过
   - **严禁**：查公式、翻笔记、看手机

3. **休息时间（15min）**

4. **评分（对照 Sample Solutions）**：
   - 打开 `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
   - 逐题核对答案
   - 记录：正确 / 错误 / 🚩猜测正确 / 🚩猜测错误

5. **错题笔记（每错一题必填）**：

```markdown
### Q [题号] — [Sample 题号]
- **错因分类**：□ concept  □ formula  □ setup  □ calc  □ misread
- **错误做法**：
- **正确做法**：
- **Trigger 词**：下次看到 ______ 时，立即想到 ______
- **相关公式**：
```

---

## 评分后自检清单

- [ ] 15 题中正确 ≥ 10 题（67%）→ 进入 Day 2
- [ ] 正确 7–9 题（47–60%）→ Day 2 前加做 5 道 T8 题
- [ ] 正确 < 7 题（<47%）→ **警告**：需要重新阅读 ASM Lesson 6–12 或 ACTEX Ch 1–2 后再做题

---

## 常见陷阱（做题时警惕）

1. **UDD vs Constant Force 混淆**：
   - UDD：$l_{x+t}$ 线性，${}_tq_x = tq_x$
   - CF：$S(x+t)$ 指数，${}_tp_x = e^{-\mu t}$
   - 题目说 "uniformly distributed" = UDD；"constant force" / "exponential" = CF

2. **$e_x$ vs $\mathring{e}_x$**：
   - $e_x$ = curtate（整数年）
   - $\mathring{e}_x$ = complete（连续）
   - UDD 下：$\mathring{e}_x = e_x + 0.5$

3. **Select table 读表**：
   - $l_{[x]+r}$ 是 select 生命在 attained age $x+r$ 时的人数
   - $l_{[x]+r} = l_{x+r}$ only after select period
   - 计算 ${}_tp_{[x]+r}$ 时，用 $l_{[x]+r+t}/l_{[x]+r}$

4. **$\mu_x$ 计算**：
   - $\mu_x = -\frac{d}{dx}\ln S(x)$，不是 $-\frac{d}{dx}S(x)$
   - 给定 $S_0(x)$ 时，先取 ln，再求导，再加负号

5. **$f_x(t)$ vs $f_0(x)$**：
   - $f_0(x)$ 是新生儿在 age $x$ 死亡的密度
   - $f_x(t) = {}_tp_x \cdot \mu_{x+t}$ 是 $(x)$ 在 age $x+t$ 死亡的密度（TFD）

---

## 参考答案位置

Solutions: `actuarial-library/FAM/Past Exams/2024-10-exam-fam-l-sample-solutions.md`
- 搜索对应题号（如 "2.1"、"2.2" 等）即可找到解答
