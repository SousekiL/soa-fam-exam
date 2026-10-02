# Knowledge Highlights & Pitfalls — ASTAM Problem Output

> **When to read this file:** Before generating any ASTAM practice problems (Type = problems). This is a supplementary reference for the `astam-review-notes` skill.

**This file provides:**
- **Canonical block format** for `Knowledge highlights` blockquotes (see §Mandatory block).
- **T1–T6 topic pitfall bank** — seed `Core` and `易错点` bullets from here; do not invent pitfalls from memory alone.
- **Conceptual MCQ distractor bank** — when a judgment/comparison subpart is drafted, look up the relevant T# pitfalls here and use them as the basis for wrong options.

**What is NOT in this file (see SKILL.md instead):**
- Placement rules for `Knowledge highlights` in Problems vs Key vs Mistakes files → SKILL.md § Knowledge highlights.
- 🚩 bookmark placement → SKILL.md § MCQ section.
- Language rules (bilingual) for Mistakes → SKILL.md § Mistakes template.

**Context:** This file is part of the `astam-review-notes` skill. Start with **SKILL.md** for the complete workflow, then consult this file for detailed templates and pitfall banks.

## Mandatory block (after each question’s solution)

Immediately after the worked solution for **each** question, append:

```markdown
> **Knowledge highlights**
>
> - **Core:** [1–3 bullets — formulas, definitions, or algorithm steps central to the question]
> - **易错点 / Common pitfalls:** [1–2 bullets — sign errors, wrong object, boundary cases, notation traps]
```

Rules:

- Use a **blockquote** (`>`) so highlights stay visually distinct in Obsidian.
- **Core:** tie directly to what the question tested (not generic course overview).
- **Pitfalls:** prefer **exam-style** confusions (e.g. per-loss vs per-payment, wrong independence assumption, $$f_0>0$$ and recursion).
- **Language:** bullets may mix **English** with **易错点** labels as above (matches summary/mistake notes style elsewhere in the vault).
- **🚩 Bookmark line:** canonical placement defined in **SKILL.md → MCQ section** — after subpart question text, before first option A, never after option E. No alternatives.
- For **MCQ** (default five-option format), do **not** put full highlights on the checkbox stem page. Put **one `Knowledge highlights` block per question** in the paired **`…-Problems-Key.md`** after the answer rationale.

If **`answers: no answers`**, omit the whole solution but still add a **short** blockquote after the question stem:

  ```markdown
  > **Knowledge highlights (study guide)** — [2–4 bullets: what to review before attempting]
  ```

- When grading (**`Type = mistakes`**), include highlights in the **Mistakes** file §2 solutions (same format). **🚩-flagged correct** subparts receive the **same** full Knowledge highlights as wrong subparts (see SKILL.md Mistakes template §2 / §2b).

## Optional: end-of-set quick reference

For files with **multiple** questions, optionally end with:

```markdown
## Quick reference card

| Idea | Formula / fact |
| --- | --- |
| … | … |
```

Keep the table **≤ 8 rows** unless the user asks for more.

---

## Topic pitfall bank (by ASTAM area)

Use these to seed **Core** / **pitfalls** bullets when the mapped topic matches. **Do not** dump the whole section into one question — pick **what fits**.

### T1 — Severity

- **Core:** survival $$S(x)$$, hazard, moments, class $$(a,b,0)$$, tail weight.
- **Pitfalls:** confusing **loss** vs **payment** after deductible/limit; **truncated** vs **censored** samples; MLE with **reporting threshold** (conditional density).

### T2 — Aggregate models

- **Stop-loss / aggregate deductible:** $$\mathbf{E}[(S-d)_+] = \mathbf{E}[S] - \mathbf{E}[S \wedge d]$$; discrete $$\mathbf{E}[S \wedge d]$$ with multiples of $$h$$.
- **Pitfalls:** using $$\mathbf{E}[N]\mathbf{E}[X]$$ when **dependence** invalidates it; wrong **support** for $$\mathbf{E}[S\wedge d]$$ (missing $$g_k$$ masses); **$$f_0>0$$** and infinite sums / Panjer setup.
- **Compound Poisson:** $$\mathbf{E}[S]=\lambda\mathbf{E}[X]$$, $$\operatorname{Var}(S)=\lambda\mathbf{E}[X^2]$$; recursion $$g_k = \dfrac{\lambda}{k}\sum i f_i g_{k-i}$$, $$g_0=e^{-\lambda}$$.
- **Pitfalls:** wrong recursion for **non-Poisson** primary; index errors in convolution sums.
- **Sum of independent compound Poissons:** $$\lambda=\sum\lambda_j$$; secondary = **mixture** with weights $$\lambda_j/\lambda$$.
- **Pitfalls:** mixing up **aggregate** $$S$$ vs **randomly selected loss** severity; applying mixture weights **$$\lambda_j/\lambda$$** to **counts** instead of to **severity draw**.
- **Discretizing — rounding:** $$f_{kh} = F((k+\tfrac12)h) - F((k-\tfrac12)h)$$ (continuous $$F$$; ASM/Loss Models endpoint convention).
- **Pitfalls:** wrong **midpoint** for $$f_0$$; **mean** of discretized ≠ original mean.
- **Local moment matching:** per-span probability + **first moment** equations; combine $$f_k = m_1^{k-1}+m_0^k$$.
- **Pitfalls:** using interval **wrong** $$[kh,(k+1)h)$$; forgetting to **add** masses from two adjacent spans at interior grid points.

### T3 — Coverage modifications

- **Core:** ordinary franchise/limit **per loss** vs **per payment**; inflation if stated.
- **Pitfalls:** **memoryless** only for exponential; **LER** vs **E[payment]** confusion.

### T4 — Parametric models

- **Core:** MLE/MOM, goodness-of-fit tests, **SBC/BIC**, **Q-Q** / **P-P** interpretation.
- **Pitfalls:** **truncation/censoring** in likelihood; **grouped data** endpoints; **nested** model comparison rules.

### T5 — Credibility

- **Core:** Bühlmann $$Z$$, $$\mu$$, $$a$$, $$v$$; Bayesian vs linear; **EB** non-/semi-parametric.
- **Pitfalls:** **unit** mismatch (claim vs exposure); **unbiased** sample estimators of EPV/HM; **Bühlmann-Straub** weights.

### T6 — Pricing & reserving

- **Core:** loss ratio / pure premium; **chain ladder**; **Bornhuetter–Ferguson**; discounting if syllabus requires.
- **Pitfalls:** **development** vs **calendar** year; applying **ultimate** loss formulas without checking **triangle** orientation.

---

## Example (compact)

After a stop-loss question:

```markdown
> **Knowledge highlights**
>
> - **Core:** $$\mathbf{E}[(S-d)_+] = \mathbf{E}[S] - \mathbf{E}[S \wedge d]$$; for discrete $$S$$, $$\mathbf{E}[S\wedge d]=\sum_{s<d} s\,g_s + d\,\Pr(S\geq d)$$.
> - **易错点 / Common pitfalls:** Dropping masses at $$S=d$$ when using the tail term; using $$\lambda\mathbf{E}[X]$$ for $$\mathbf{E}[S\wedge d]$$ instead of the **aggregate** distribution.
```
