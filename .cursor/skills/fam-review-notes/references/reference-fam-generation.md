# FAM Content Generation — Full Reference

> **When to read this file:** Complete rules for difficulty calibration, source policy, grading procedures, and templates beyond SKILL.md.

**Context:** Part of the `fam-review-notes` skill in this repo. Start with **SKILL.md**, then use this file for generation and grading detail.

## Reference materials (FAM-specific)

For **`Type = problems`**, follow this priority order:

### High priority

- **`library/Past Exams/`** — **Primary calibration** for official **FAM-L** and **FAM-S** sample questions and solutions (adapt only; never reproduce verbatim)
- **`library/2026-07-fam-syllabus.md`** — full exam scope for the topic slice

### Medium priority

- **`library/ASM FAM/`** — lesson examples (search by topic / lesson number before finalizing stems)
- **`library/ACTEX FAM-S 2022/`**, **`library/ACTEX FAM-L 2022/`** — section examples and practice exams
- **`library/fam formula sheet.md`** — formula notation cross-check

### As needed

- Loss Models, AMCR (Actuarial Mathematics for Life Contingent Risks), Brown & Lennox ratemaking text — per syllabus readings
- SOA FAM home page for syllabus updates when a new season publishes

## Step 1 — Topic identification

Map input to **T1–T10** (see SKILL.md table). For sprint-style mixed sets, list all topics in `fam-set` header.

**FAM-L vs FAM-S:** When user says "L side" / "长险" / "life contingencies", prefer T7–T10 and FAM-L samples. "S side" / "短险" / "loss models" → T1–T6 and FAM-S samples.

## Step 2 — Generate by type

### Type = summary

- Key concepts, formulas, definitions, exam traps.
- **Language:** mainly **Chinese**; terms **中文 + English**.
- **length:** `short` = formulas + bullets; `normal` = + explanations; `detailed` = + derivations and practice suggestions.

### Type = problems

**Default:** **English MCQ** — one question per `## Question n` block, **five options A–E**, Obsidian `- [ ]` tasks.

**Default scope:** **10–15 questions** for a timed set (mirroring sprint files in `exercises/`), or **5–8** for a focused topic drill unless `count` is set.

**Shared rules:**

- **Calibration:** Past Exam samples = style and numeric density benchmark; ASM **examples** = pitfall and formula-combination benchmark.
- **Syllabus:** cover all learning outcomes for the requested T# slice.
- **Attribution:** cite ASM lesson + example ID and/or sample exam question id (e.g. Sample 2.6); never copy verbatim.
- **Difficulty:** default **Medium**; label **`[Hard]`** on ~**20–25%** of questions when user asks for mixed/hard sets.
- **Knowledge highlights:** mandatory per **[reference-knowledge-highlights.md](reference-knowledge-highlights.md)**.

**`answers`:**

- **`no` (default):** stems + study-guide highlights only.
- **`yes`:** separate **`…-Problems-Key.md`** preferred.
- Post-attempt (做完了 / 对答案 / 批改 / `- [x]` marks) → **`Type = mistakes`** → `…-Problems-Mistakes.md`.

### Default MCQ layout

- Stem file: `T#-…-Problems.md` or sprint name under `exercises/`.
- **🚩** after question, before **A**.
- **`<!-- fam: t#-x -->`** after each question.
- **Set header:** `<!-- fam-set: {"topics":["T8"],"outcomes":["f8-a",…],"answers":"no"} -->`.

### Grading (checkbox MCQ) → mistake file

Output **`…-Problems-Mistakes.md`** with four sections (see SKILL.md):

1. Score and summary (with 错因 tags)
2. Wrong / blank — full stems + solutions (中英双语)
3. Bookmarked (🚩) review notes
4. Key takeaways + ASM / syllabus links

Update **`FAM-Practice-Data.json`** and **`FAM-Practice-Dashboard.md`** after scoring.

### Type = mistakes (free-form input)

When user describes errors without a Problems file:

- Restate problem + solution
- Topic / branchId
- Correct setup
- Likely confusion + 错因 tag
- Key formula to remember

**Language:** 中英双语 for concepts and terms.

## General requirements

- Align with **July 2026 FAM syllabus** (update path when SOA publishes a new season file).
- Use standard **FAM / SOA** notation ($\mu_x$, $A_x$, ${}_tp_x$, etc.).
- **Math:** inline `$...$`; display `$$...$$` on own paragraph; multi-line use `aligned`.
