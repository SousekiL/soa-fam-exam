# Knowledge Highlights & Pitfalls — FAM Problem Output

> **When to read this file:** Before generating FAM practice problems (`Type = problems`).

**Provides:** canonical block format; **T1–T10** pitfall bank for seeding `Core` and `易错点` bullets.

**See SKILL.md for:** placement rules, 🚩 placement, Mistakes language, ledger updates.

## Mandatory block (after each question)

When `answers: no`:

```markdown
> **Knowledge highlights (study guide — no answers)**
>
> - **Core:** [1–3 bullets tied to this question]
> - **易错点 / Common pitfalls:** [1–2 exam-style confusions]
```

When Key or Mistakes include solutions, use `> **Knowledge highlights**` (answers visible).

## Topic pitfall bank (by FAM area)

Pick bullets that **fit the question** — do not dump whole sections.

### T1 — Short-Term Coverages & Reinsurance

- **Core:** deductibles (ordinary, franchise, disappearing), limits, LER, proportional vs XOL reinsurance.
- **Pitfalls:** **per loss** vs **per payment**; inflation adjustment direction; reinsurance **allocation** order on layered losses.

### T2 — Severity, Frequency, Aggregate

- **Core:** $(a,b,0)$ / $(a,b,1)$ classes; compound Poisson mean/variance; Panjer recursion; stop-loss $\mathbf{E}[(S-d)_+]$.
- **Pitfalls:** $\mathbf{E}[N]\mathbf{E}[X]$ when independence fails; wrong support in $\mathbf{E}[S \wedge d]$; $f_0 > 0$ in recursion; **TVaR vs VaR** definition.

### T3 — Parametric Estimation

- **Core:** MLE for complete / grouped / truncated / censored data.
- **Pitfalls:** wrong likelihood for **truncation** vs **censoring**; grouped data endpoint conventions.

### T4 — Credibility

- **Core:** classical limited fluctuation $Z$, full vs partial credibility.
- **Pitfalls:** wrong **standard for full credibility** formula; mixing claim counts vs exposure units.

### T5 — Pricing & Reserving (Short-Term)

- **Core:** chain ladder, Bornhuetter–Ferguson, ELR, on-level premium, rate indication steps.
- **Pitfalls:** **development** vs **calendar** year orientation; applying BF without prior / complement distinction.

### T6 — Option Pricing

- **Core:** binomial tree (one- and multi-period), Black–Scholes call/put, put–call parity, delta hedge.
- **Pitfalls:** **risk-neutral** vs real-world $p$; $u/d$ vs $\Delta t$ scaling; European vs American (FAM scope: European-style).

### T7 — Long-Term Coverages & Pensions

- **Core:** insurable interest; life / health / annuity / DB vs DC plan features (conceptual MCQ).
- **Pitfalls:** confusing **annuity certain** vs **life annuity** guarantees.

### T8 — Mortality Models

- **Core:** $S_x$, $\mu_x$, $q_x$, $e_x$, select vs ultimate, parametric laws (e.g. de Moivre, Gompertz), UDD / constant force fractional age.
- **Pitfalls:** **complete** vs **curtate** future lifetime; wrong **select** period notation ${}_tp_{[x]+m}$; mixing **parametric** $S_0(x)$ with **life table** lookups.

### T9 — Present Value (Long-Term)

- **Core:** $A_x$, $\bar{A}_x$, $a_x$, $\ddot{a}_x$, temporary vs whole life, $m$-thly vs continuous, variance of PV r.v.
- **Pitfalls:** **net single premium** vs **EPV of benefit** setup; $A_x = 1 - d\,\ddot{a}_x$ usage; wrong **commutation** substitution when table given.

### T10 — Premium & Policy Value

- **Core:** equivalence principle, gross vs net premium, policy value (prospective), modified reserves, extra risk (age rating, $c\mu$, $k q$).
- **Pitfalls:** **level** vs **1/m-thly** premium notation; recursive $V_x$ vs prospective formula; **modified** reserve timing (year 1 adjustment).

## Example (compact)

After a mortality question:

```markdown
> **Knowledge highlights (study guide — no answers)**
>
> - **Core:** $\mu_x = -S'(x)/S(x)$; under UDD, ${}_tp_x q_{x+t} \approx t q_x$ for small $t$.
> - **易错点 / Common pitfalls:** Using $1 - S(x)/S(a)$ when the question asks for ${}_tp_a$ with select notation; forgetting **select** period before age $x+n$.
```
