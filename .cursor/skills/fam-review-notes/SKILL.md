---
name: fam-review-notes
description: >-
  SOA FAM exam prep skill for generating practice problems, summaries, and mistake logs.
  Use when the user asks for FAM prep, practice problems, topic summaries,
  mistake logs, or syllabus-based progress tracking.
  Supports: summaries (Chinese + English terms), MCQ problems (5 options A–E),
  mistake logs with error tagging, and progress analytics.
  Math defaults: inline $...$ in stems/solutions/lists/tables; display $$...$$
  on own paragraph; multi-line blocks use aligned inside $$.
  Problem stems: default **no answers** in-file; Key only if requested.
  **Key isolation:** prefer sibling `…-Problems-Key.md`; if Key is appended to one note,
  **only** at **end** after spoiler divider.
  Primary refs: **Past Exams** + **Syllabus** (calibrate to official FAM-L / FAM-S samples);
  formula sheet for cross-check.
  Filename: `T#-…-Problems.md` (no `-MCQ` suffix).
---

# FAM Review Notes Skill

## When this applies

Use this skill when the user asks for **SOA Exam FAM** (Fundamentals of Actuarial Mathematics) **summary**, **problems**, **solutions**, or **mistake** content.

**Exam shape:** Official FAM is **34 multiple-choice questions** (A–E), **3.5 hours**, computer-based. Default generated practice is **MCQ** unless the user explicitly asks otherwise.

**Long vs short side:** Topics **T1–T6** align with **FAM-S** (short-term); **T7–T10** align with **FAM-L** (long-term / life contingencies). When calibrating difficulty, use the matching sample exam under `library/Past Exams/`.

## Step 0 — Load context from the knowledge base

Before generating or editing review content, consult reference materials in this repo. For **`Type = problems`**, follow this priority order:

| Priority | Path | Use for |
|----------|------|---------|
| **Highest** | `library/Past Exams/` | **Primary calibration:** stem style, numeric density, single-question MCQ layout — match released **FAM-L / FAM-S sample** items (adapt only; never copy verbatim) |
| High | `library/2026-07-fam-syllabus.md` | **Exam scope:** learning objectives T1–T10, weights, readings |
| High | `library/ASM FAM/` | Lesson examples for knowledge combination and pitfall patterns |
| Medium | `library/ACTEX FAM-S 2022/`, `library/ACTEX FAM-L 2022/` | Alternate examples and section structure |
| Medium | `library/fam formula sheet.md` | Formula sheet cross-check (Coaching Actuaries FAM-S sheet in vault) |

Supplementary detail: **[references/reference-fam-generation.md](references/reference-fam-generation.md)** and **[references/reference-knowledge-highlights.md](references/reference-knowledge-highlights.md)**.

## Syllabus topic codes (for filenames and progress)

Map every request to **one primary topic** `T1`–`T10` (SOA FAM syllabus):

| Code | Syllabus area | Approx. weight | Sample exam |
|------|----------------|----------------|-------------|
| **T1** | Short-Term Insurance and Reinsurance Coverages | 5–10% | FAM-S |
| **T2** | Severity, Frequency, and Aggregate Models | 12.5–17.5% | FAM-S |
| **T3** | Parametric Estimation | 2.5–7.5% | FAM-S |
| **T4** | Introduction to Credibility | 2.5–5% | FAM-S |
| **T5** | Pricing and Reserving (Short-Term) | 10–15% | FAM-S |
| **T6** | Option Pricing Fundamentals | 2.5–7.5% | FAM-S |
| **T7** | Long-Term Coverages and Retirement Programs | 2.5–5% | FAM-L |
| **T8** | Mortality Models | 10–15% | FAM-L |
| **T9** | Present Value Random Variables (Long-Term) | 12.5–20% | FAM-L |
| **T10** | Premium and Policy Value (Long-Term) | 15–22.5% | FAM-L |

**Branch ids** in the practice ledger use lowercase `t#-a`, `t#-b`, … matching syllabus learning outcomes (e.g. `f8-a` in HTML comments = `t8-a`).

If the user's input fits **multiple** topics, pick the **dominant** one for the filename; mention secondary tags in the note body or in the `fam-set` header comment.

## Practice analytics — dashboard + JSON ledger

Maintain a **simple numeric ledger** and an **English** rollup note:

| File | Role |
|------|------|
| `FAM-Practice-Data.json` | **Source of truth:** `syllabusBranches`, `topicTotals`, `subBranchTotals`, `problemSets[]`, `gradedSessions[]`. |
| `FAM-Practice-Dashboard.md` | **English dashboard:** **By syllabus topic** in **T1 → T10** order; rollup + sub-branch rows. **Rewrite** tables so numbers match the JSON. **Accuracy display:** wrap accuracy **strictly below 60%** in `<span style="color:#c0392b;">…</span>`. |

**When to update (agent — required):**

1. **`Type = problems`:** **Append** `problemSets` (`id`, `recordedAt`, `topic`, `title`, `format`, `vaultNote`, `pointsPossible`, optional `subBranchIds`). Bump `lastUpdated`; refresh dashboard.
2. **`Type = mistakes` / grading:** **Append** `gradedSessions` with `mistakeSubparts`, optional `subBranchBreakdown`, `questionBranchMap`. **Recompute** `topicTotals` and `subBranchTotals`. Refresh dashboard in the **same edit batch**.

**Atomic update checklist:** Edit JSON → immediately update dashboard → do not end the turn with stale dashboard numbers.

### Syllabus subpart mapping (authoring → Mistakes → ledger)

**Rules when `Type = problems`:**

1. **Do not** put syllabus codes in the **visible** stem.
2. **Do** record mapping in HTML comments:
   - **Set header:** `<!-- fam-set: {"topics":["T8"],"outcomes":["f8-a","f8-b"],"answers":"no"} -->`
   - **Per question:** `<!-- fam: f8-a -->` immediately after the question block (or after subpart prompt if multi-part).
3. When grading, copy `branchId` into `gradedSessions.mistakeSubparts` and recompute totals.

## File naming (syllabus-friendly, sortable)

```text
T{n}[-{k}]-{ShortTopicSlug}-{Kind}.md
```

- **`n`:** `1`–`10` per table above.
- **`k` (optional):** review-order index when multiple sheets cover the same `T#`.
- **`ShortTopicSlug`:** English kebab-case (e.g. `mortality-models`, `aggregate-models`, `premiums-reserves`).
- **`Kind`:** `Summary`, `Problems`, `Solutions`, `Mistakes`, `ProblemSet` (sprint-style sets under `exercises/` may use descriptive names).

**Problems naming:** Use `…-Problems.md` for MCQ. **Do not** add `-MCQ` suffix. Optional Key: `…-Problems-Key.md`; mistake log: `…-Problems-Mistakes.md`.

**Sprint / timed sets** (existing convention in `exercises/`): e.g. `sprint-day01-F8-FULL-Questions.md` — keep when user asks for sprint-style packs; still include `fam-set` / `fam:` comments.

Each note should include **near the top**:

- `FAM topic: T# — [English syllabus name]`
- Reference to ASM lesson / Past Exam sample when applicable.

## Answer key (`…-Problems-Key.md`)

**Preferred — separate file:** `T#-…-Problems-Key.md` beside `T#-…-Problems.md`. Problems file links it only in header/footer.

**Single-note option:** All spoilers **only** at file end after `---` and `## Answer key (spoilers — after attempt only)`.

After **`Type = problems`**, user may say **「生成 Key」** in a follow-up message.

## User parameters (mini protocol)

When the user omits parameters, **infer** defaults and state them in a one-line preamble.

**Default when user says 出题 / practice (`Type=problems`):**

- Emit **only** stems: `T#-{slug}-Problems.md`, **`answers: no`**, no Key unless requested.
- **Format:** each question = **single-best-answer MCQ** with **exactly five** options **A–E** and Obsidian `- [ ]` checkboxes.

| Parameter | Values |
|-----------|--------|
| **Type** | `summary` \| `problems` \| `mistakes` |
| **length** | `short` \| `normal` \| `detailed` (summary/mistakes) |
| **difficulty** | `Easy` \| `Medium` \| `Hard` \| `Mixed` (problems only) |
| **count** | integer; default **10–15 questions** for a timed set, **5–8** for a topic drill unless user specifies |
| **answers** | **Default `no`**. **`yes`** only when user asks for Key / 详解 / 答案. Post-attempt → **`Type = mistakes`**. |
| **side** | `S` (T1–T6), `L` (T7–T10), `Mixed` — infer from topic if omitted |

## Content rules

- **Math (Obsidian-friendly):**
  - **Inline:** `$...$` in stems, solutions, lists, tables.
  - **Display:** `$$...$$` only as standalone paragraphs.
  - **Multi-line:** `$$\begin{aligned}...\end{aligned}$$`.
- **Type = summary:** mainly **Chinese**; key terms **中文 + English**.
- **Type = problems — references:** Ground in **Past Exams** + **ASM FAM** + syllabus. **Attribution:** *Adapted from:* **ASM Lesson *n*** and/or **FAM-*L/S* Sample Q*k***; if synthetic, *Original practice item (syllabus: T# …)*.
- **Type = problems (MCQ):** **English** stems; **A–E** options; **🚩** bookmark line **after** question text, **before** first `- [ ] **A.**`:

  ```
  Calculate $1000\mu_{35}$.

  - [ ] 🚩
  - [ ] **A.** 5.6
  …
  <!-- fam: f8-a -->
  ```

- **Correct-option letter spread:** permute options so correct **A–E** labels are **roughly balanced** across the set (avoid long runs on one letter).
- **MCQ numeric verification:** carry **≥3 decimal places** on multi-step intermediates; derive true answer first, then write options so **exactly one** letter is correct at stated precision.
- **Type = mistakes — language:** **中英双语**; key concepts in **Chinese + English**.

### MCQ mistake log template (`…-Problems-Mistakes.md`)

Four sections:

1. **`## 1. Score and summary`** — totals, per-question table, 错题速查 (Subpart | 你的作答 | 正确答案 | 错因 tag | branchId), 🚩 收藏速查.
2. **`## 2. Wrong / blank — questions, options, and solutions`** — full stem + options + bilingual 详析 for wrong/blank; brief notes for correct subparts in displayed questions.
3. **`## 2b. Bookmarked — review notes`** — every 🚩-flagged item with full depth.
4. **`## 3. Key takeaways and further reading`** — concept table + links to ASM lessons / syllabus.

**错因标签:** `concept` | `formula` | `setup` | `calc` | `misread` — one per wrong subpart.

**Self-contained:** reader should not need to open the Problems file.

After Mistakes with scores: update **`FAM-Practice-Data.json`** + **`FAM-Practice-Dashboard.md`**.

### Knowledge highlights (required for `Type = problems`)

After each question on **`…-Problems.md`** (when `answers: no`):

```markdown
> **Knowledge highlights (study guide — no answers)**
> - **Core:** …
> - **易错点 / Common pitfalls:** …
```

Templates and T1–T10 pitfall seeds: **[references/reference-knowledge-highlights.md](references/reference-knowledge-highlights.md)**.

## End-of-task checklist

- [ ] Primary `T#` chosen; filename reflects it (for new files).
- [ ] Content grounded in **syllabus + Past Exams + ASM** where relevant.
- [ ] **`fam-set`** header and **`<!-- fam: t#-x -->`** comments on new problem sets.
- [ ] **`Knowledge highlights`** per question (spoiler-free on stem file).
- [ ] **🚩** placement correct; **A–E** letter spread checked; numerics verified.
- [ ] New problems or graded Mistakes: **JSON + dashboard** updated together.
- [ ] User told where the file was saved and how it maps to the syllabus.
