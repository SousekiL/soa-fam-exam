---
name: astam-review-notes
description: >-
  SOA ASTAM exam prep using Actuary-Review/Actuary as primary reference.
  Use when the user works in Actuary-Review, asks for ASTAM/STAM prep,
  practice problems, topic summaries, mistake logs, or syllabus-based progress tracking.
  Supports: summaries (Chinese + English terms), MCQ problems (5 options A–E),
  written-answer problems, mistake logs with error tagging, and progress analytics.
---

# Actuary-Review — ASTAM Skill

## When this applies

Use this skill whenever work touches **`Actuary-Review/`** or the user asks for **ASTAM** / **STAM**-style **summary**, **problems**, **solutions**, or **mistake** content.

## Step 0 — Load context from the knowledge base

Before generating content, **consult material under** `Actuary-Review/Actuary/`. Priority order for `Type = problems`:

| Priority | Path | Use for |
|----------|------|---------|
| **Highest** | `Actuary-Review/Actuary/ASTAM/ASM ASTAM/` | Lesson alignment, drill structure, notation |
| **Highest** | `Actuary-Review/Actuary/ASTAM/Past Exams/` | **Difficulty/complexity calibration** — match released ASTAM items (adapt only; never copy verbatim) |
| High | `Actuary-Review/Actuary/ASTAM/Syllabus/` | **Exam scope:** learning objectives, weights, readings |
| Medium | `Actuary-Review/Actuary/ASTAM/Loss Models - From Data to Decisions (Wiley 2019)/` | Official syllabus text: severity, aggregate models, coverage mods, estimation |
| Medium | `Actuary-Review/Actuary/ASTAM/极值理论 — ASTAM 22-23 考纲补充/` | EVT / tail risk |
| As needed | `Actuary-Review/Actuary/Reserving/`, `Pricing/` | T6 topics |

## Syllabus topic codes (T1–T6)

| Code | Syllabus area | Approx. weight |
|------|---------------|----------------|
| **T1** | Severity Models | 8–18% |
| **T2** | Aggregate Models | 12–22% |
| **T3** | Coverage Modifications | 8–18% |
| **T4** | Construction and Selection of Parametric Models | 14–24% |
| **T5** | Credibility | 10–20% |
| **T6** | Pricing and Reserving | 18–28% |

## Where to write outputs

- **Default folder:** `Actuary-Review/`
- After adding/renaming/deleting notes, **update** `Actuary-Review/README.md`

## File naming convention

```
T{n}[-{k}]-{ShortTopicSlug}-{Kind}.md
```

- `n`: 1–6 (topic code)
- `k` (optional): review-order index for multiple sheets on same topic
- `ShortTopicSlug`: kebab-case English hint (e.g., `severity`, `aggregate-recursion`, `buhlmann`)
- `Kind`: `Summary` | `Problems` | `Solutions` | `Mistakes`

**Examples:** `T2-1-aggregate-iii-Problems.md`, `T5-2-buhlmann-Summary.md`

## User parameters

| Parameter | Values |
|-----------|--------|
| **Type** | `summary` \| `problems` \| `mistakes` |
| **length** | `short` \| `normal` \| `detailed` (summary/mistakes) |
| **difficulty** | `Easy` \| `Medium` \| `Hard` \| `Mixed` (problems only) |
| **count** | Integer (default: 5–8 large questions for problems) |
| **answers** | `no` (default) \| `yes` — `no` = stems only; `yes` = include solutions/Key |
| **format** | **MCQ** (default, 5 options A–E) \| `wa` / `非选择题` (written answer) |

### Default behavior (problems)

- **Format:** MCQ with exactly five options A–E per subpart
- **Answers:** `no` by default — Problems file contains stems only
- **Key:** Create `…-Problems-Key.md` only if user explicitly requests (e.g., "生成 Key", "答案", "详解")
- **WA/非选择题:** Only when user explicitly asks (e.g., "大题", "written answer", `format: wa`)

## Content rules

### Math formatting

- **Inline:** Use `$...$` in stems, solutions, lists, tables
- **Display:** Use `$$...$$` only as standalone paragraphs
- **Multi-line:** Wrap in `$$\begin{aligned}...\end{aligned}$$` with `&` alignment

### Language

- **Type = summary:** Mainly **Chinese**; key terms in **Chinese + English**
- **Type = problems:** **English** (MCQ/WA stems)
- **Type = mistakes:** **中英双语** — narrative Chinese + key concepts in **Chinese + English**

### MCQ specific

- Each subpart = one MCQ with **exactly five options A–E** (`- [ ] **A.**` … `- [ ] **E.**`)
- **🚩 Bookmark:** Place `- [ ] 🚩` on its own line **after** subpart question text and **before** first option A
- **Hard items:** Label ~20–25% of large questions as `[Hard]`
- **Correct letter spread:** Balance correct A–E labels across subparts (avoid clustering on one letter)
- **Spoiler isolation:** Keep answers in separate `…-Problems-Key.md` file or terminal section only

### Complexity calibration (Medium+ default)

- **Scenario unity:** One coherent scenario per large question with cross-subpart dependency
- **Reasoning depth:** ≥2 non-formulaic subparts per large question
- **Comparison/judgment:** ~1/3 of all subparts should ask "Which / Determine / State with reasons"

## Knowledge highlights

After every question, append a blockquote:

```markdown
> **Knowledge highlights**
>
> - **Core:** [formulas/steps central to the question]
> - **易错点 / Common pitfalls:** [exam-style confusions]
```

**For detailed templates and T1–T6 pitfall bank, see:** [references/reference-knowledge-highlights.md](references/reference-knowledge-highlights.md)

**For official ASTAM syllabus (Spring 2026), see:** [references/2026-spring-exam-astam-syllabus.md](references/2026-spring-exam-astam-syllabus.md)

## Detailed generation rules

**For complete rules including:**
- MCQ/WA mistake log templates
- Grading procedures
- Error type taxonomy (`concept`, `formula`, `setup`, `calc`, `misread`)
- Numeric verification guidelines
- ASM example alignment requirements

**See:** [references/reference-astam-generation.md](references/reference-astam-generation.md)

## Practice analytics (JSON ledger + Dashboard)

Maintain in `Actuary-Review/`:

| File | Role |
|------|------|
| `ASTAM-Practice-Data.json` | Source of truth: syllabusBranches, topicTotals, problemSets[], gradedSessions[] |
| `ASTAM-Practice-Dashboard.md` | English rollup by topic; update whenever JSON changes |

**Atomic update checklist:**
1. Edit `ASTAM-Practice-Data.json`
2. **Immediately** update `ASTAM-Practice-Dashboard.md`
3. Never leave dashboard stale

## End-of-task checklist

- [ ] Primary `T#` chosen and in filename
- [ ] Content grounded in ASM + Past Exams + Syllabus
- [ ] Each problem has Knowledge highlights
- [ ] Default `answers: no`; Key only if requested
- [ ] ~20–25% of large questions labeled `[Hard]`
- [ ] 🚩 bookmark placed correctly (after question, before A)
- [ ] MCQ: correct A–E labels balanced; numeric verification done
- [ ] New problems/Mistakes: JSON + Dashboard updated
- [ ] Hidden `<!-- astam: t#-x -->` comments for syllabus mapping
- [ ] `Actuary-Review/README.md` updated if files changed
- [ ] Math: inline `$...$`, display `$$...$$` standalone only

---

**Reference files:**
- [references/reference-knowledge-highlights.md](references/reference-knowledge-highlights.md) — Templates, pitfall bank by T1–T6
- [references/reference-astam-generation.md](references/reference-astam-generation.md) — Full generation rules, grading procedures
- [references/2026-spring-exam-astam-syllabus.md](references/2026-spring-exam-astam-syllabus.md) — Official SOA ASTAM Spring 2026 syllabus
- [references/astam-formula-sheet.md](references/astam-formula-sheet.md) — CA Formula Sheet (reference)
- [references/astam-actex-formula-sheet.md](references/astam-actex-formula-sheet.md) — ACTEX Formula Sheet (reference)
