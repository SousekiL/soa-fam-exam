# ASTAM Content Generation — Full Reference

> **When to read this file:** When you need complete rules for difficulty calibration, source policy, grading procedures, and detailed templates beyond what's in SKILL.md. This is a supplementary reference for the `astam-review-notes` skill.

**Context:** This file is part of the `astam-review-notes` skill. Start with **SKILL.md** for the complete workflow, then consult this file for detailed generation rules, MCQ/WA templates, and grading procedures.

## Reference Materials (ASTAM-specific)

For **`Type = problems`** (and summaries grounded in the syllabus), follow this priority order:

### High Priority
- **Past Exams** — Use `@past-exams/` folder for **primary calibration** of **difficulty**, **complexity**, and **multi-part exam structure** (adapt only; never reproduce verbatim)
- **[@references/2026-spring-exam-astam-syllabus.md](2026-spring-exam-astam-syllabus.md)** — **full exam scope** for the topic slice; do not omit syllabus objectives the user's request implies

### Medium Priority
- **[@references/astam-formula-sheet.md](astam-formula-sheet.md)** — CA Formula Sheet (reference)
- **[@references/astam-actex-formula-sheet.md](astam-actex-formula-sheet.md)** — ACTEX Formula Sheet (reference)

### As Needed
- Search online for relevant practice problems and examples from standard actuarial textbooks (e.g., Loss Models, ASM ASTAM Study Manual)
- Cross-reference with official SOA materials and past exam solutions

## Step 1 — Topic identification

From **Topic / Input** (screenshot description, keyword, lecture ref, summary request, wrong problems), identify the **ASTAM syllabus** area and map to **T1–T6** (see SKILL.md).

## Step 2 — Generate by type

### Type = summary

- Summarize key concepts, formulas, definitions, distinctions, common exam traps.
- **Language:** mainly **Chinese**; key terms in **Chinese + English**.
- **length:**
  - **short:** key formulas + 3–5 bullets
  - **normal:** formulas + explanations + traps
  - **detailed:** structured notes, derivations, distinctions, subtopic practice suggestions
- Suggest **subtopics to practice next** when useful.

### Type = problems

**Default format (vault user norm):** **English** **选择题** — **each subpart = exactly five options A–E** with Obsidian `- [ ]` tasks. **Only** switch to **非选择题** when the user **explicitly** asks (e.g. 非选择题、大题、written answer、`format: wa`). *Vague* **出题** / **practice** without that signal ⇒ **MCQ**.

**Default scope (MCQ):** **5–8 large questions** unless `count` is set; each large question usually **3–5 subparts** (flexible to match **Past Exam** shapes). **Filename:** `T#-…-Problems.md` (no `-MCQ` suffix). **Correct-letter spread:** permute options so **correct** **A–E** labels are **roughly balanced** across **all** subparts (avoid clustering on one letter, e.g. **C**); re-validate numerics after reordering — see **SKILL.md**.

**`非选择题` / explicit written-answer only:** **English**; **no** options — ASTAM **constructed-response** with **one major question** and **(a)(b)(c)…** subparts; nested **(i)(ii)** inside a subpart when it matches released exams.

**Shared rules — authoritative spec in SKILL.md → Content rules; summary only here:**

- **Calibration:** Past Exams = integrated-scenario benchmark; ASM **examples** (not prose) = knowledge-combination + pitfall benchmark.
- **Syllabus:** Cover all objectives for the requested T# slice — no gaps.
- **Structure:** past-exam scaffolding (major question → subparts → optional nested givens); verify numerics before output.
- **Complexity calibration, difficulty levels (Easy/Medium/Hard definitions), ASM mandatory search, Conceptual MCQ distractor rules, MCQ numeric verification:** → **See SKILL.md → Content rules → `Type = problems — complexity calibration`** and the `difficulty` row in **User parameters**. **Numeric MCQ:** carry multi-step intermediates with **≥3 decimal places** (or exact fractions) so the **keyed option matches the true final**; avoid items where only a sloppy “closest” works because early rounding broke the answer.
- **Attribution:** every large question cites ASM lesson + example ID (from actual file, not memory) and/or Past Exam sitting, or states *Original (T# …)*. Never copy verbatim.
- **Difficulty:** **Floor Medium+** for ordinary items. Label **`[Hard]`** on **roughly 20–25%** of **large questions** (user norm **~1/5–1/4**); count includes MCQ and WA sets (e.g. **3 of 12**, **2 of 8**). **Spread** hard items through the set when natural—do not default to “only **Q#** last is Hard” unless the user asks. Each hard question: `## Question *n* … — **[Hard]**`.
- **Points:** ~**10** per large question unless mirroring a specific exam item; show point split.
- **Knowledge highlights (mandatory):** **[references/reference-knowledge-highlights.md](reference-knowledge-highlights.md)**. **Default `answers: no`:** spoiler-free blockquote on **`…-Problems.md`** after each large question (`Knowledge highlights (study guide — no answers)`). With **`answers: yes`** (WA or appended solutions): highlights after solutions. When grading, highlights appear in Mistakes §2.

**`answers`:**

- **`no` (default) for MCQ and WA:** **`…-Problems.md`** = stems + study-guide highlights only — **no** solutions, **no** correct letters (MCQ).
- **`yes`:** user explicitly wants worked solutions **in the Problems file** and/or a separate **`…-Problems-Key.md`** (MCQ letter key + rationale). **Spoiler isolation (see SKILL):** prefer **sibling Key**; if **one** note only, put **all** letters/rationale/highlights **after** a final `---` + `## Answer key (spoilers — after attempt only)` — **never** interleave after each question above the fold.
- **Post-attempt ("做完了 / 对答案 / 批改" or file with `- [x]`):** **Always** route to **`Type = mistakes`** → generate `…-Problems-Mistakes.md` (see SKILL grading template). *Legacy `after-attempt` mode is retired; do not repeat stems inline — use the Mistakes pipeline instead.*

### Default MCQ layout (five-option subparts)

- **Stem file:** `T#-…-Problems.md` — English; **A–E** as `- [ ] **A.**` … `- [ ] **E.**`; **no** correct letters when `answers: no`. **🚩 placement:** canonical rule in SKILL.md MCQ section (after question text, before A, never after E). **Conceptual MCQ distractors + numeric verification:** SKILL.md MCQ section.
- **Key file:** `T#-…-Problems-Key.md` — **only** if the user requests answers / Key / 详解. Answer table, short rationale, **`Knowledge highlights`** per large question as needed. **Workflow:** student may say **“生成 Key”** right after stems (open Key **after** attempt); grading **prefers** Key over re-solving.
- **Follow-up:** User pastes **`…-Problems.md`** with `- [x]` marks → **derive** correct letters (or use **Key**), score → **`…-Problems-Mistakes.md`** per SKILL; update **README** and the **Dashboard study-plan section**.

### Grading (checkbox MCQ) → mistake file

Output **`T#-…-Problems-Mistakes.md`** with **English `##` titles** and **four** sections (matches SKILL.md template):

1. **`## 1. Score and summary`** — totals, per-subpart table, quick wrong list, **🚩 收藏速查** (flagged subparts regardless of correctness).
2. **`## 2. Wrong / blank — questions, options, and solutions`** — For **each** large question with **≥1 wrong, blank, or 🚩-flagged** subpart: paste **full original large-question stem + all subpart prompts + all A–E** (✅/❌/⚠️/🚩 legend once at top of §2). **All** subparts get a solution note (wrong → **【详析】**; correct → brief 解题思路; 🚩-flagged correct → full depth). **Language:** **中英双语** — narrative Chinese + every key concept/term in **Chinese + English** (see SKILL.md Mistakes language rule). Per-question **Knowledge highlights** blockquote after all subparts. **Self-contained:** the reader should **not** need to open the Problems file. **精简 / minimal:** skip full restatement only for fully-correct + zero-🚩 questions (SKILL **§2 density**).
3. **`## 2b. Bookmarked (correct) — review notes`** — 🚩-flagged correct subparts whose parent question had **no** wrong/blank subparts (so it was not shown in §2). Include full stem + subpart prompt + 解题思路 + Knowledge highlights. If all flagged-correct subparts already appeared in §2, state so.
4. **`## 3. Key takeaways and further reading`** — summary table + reference to [@references/2026-spring-exam-astam-syllabus.md](2026-spring-exam-astam-syllabus.md). Include 🚩-flagged topics even if correct.

**Analytics:** After scoring, maintain practice data in a local JSON file (e.g., `ASTAM-Practice-Data.json`) to track progress. Update your study dashboard if you maintain one. See **SKILL.md → Practice analytics** for guidance.

### Type = mistakes

- **Input** = wrong problems, mistake notes, or errors from recent practice.
- **Per wrong problem (a–e):**
  - a. Restate problem + correct answer/solution
  - b. Topic/concept tested
  - c. Correct setup and logic
  - d. Likely mistake/confusion
  - e. Key formula/concept to remember
- If input is **concept-level** errors only, skip full restatement; go to concept review and pitfalls.
- **Language:** **中英双语 (bilingual)** — narrative in **Chinese**; **every key concept, theorem, and technical term** in **Chinese + English** (e.g. "**矩估计 (Method of Moments)**"). English should be substantive (definitions, reasoning steps) — not just a parenthetical gloss — so the student can recall the English phrasing on exam day.
- **Format:** mistake-log style for later review.

## General requirements

- Align strictly with **ASTAM syllabus** scope.
- Prefer **ASTAM/STAM** terminology and constructed-response style.
- If input is ambiguous, infer the most likely **T#** and state the assumption.
- **Math (Obsidian / MathJax):** default rules below; **SKILL.md** summarizes them for every generation.

### Math — inline vs display (default for all generated ASTAM notes)

1. **Inline (mandatory in prose):** In **question stems**, **solutions**, **bullet lists**, and **table cells**, put **all short formulas and symbols** in **`$...$`**. Do **not** use `$$...$$` mid-sentence or inside list/table text (it forces display/center behavior and hurts readability).
2. **Display blocks:** Use **`$$...$$` only** for a **standalone paragraph** (blank line before and after the `$$` lines). One major equality or derivation step per block is fine; split long chains into multiple blocks if clarity improves.
3. **Multi-line display (aligned like paper notes):** Inside a `$$` block, use **`amsmath` environments** so lines line up cleanly, e.g. **`aligned`** with a **leading `&`** on each line, or **`&=`** for equals alignment:
   ```tex
   $$
   \begin{aligned}
   &g_1 = \lambda f_1 g_0 \\
   &g_2 = \frac{\lambda}{2}\bigl[\cdots\bigr]
   \end{aligned}
   $$
   ```
   Avoid a single `$$` block full of bare `\\` line breaks without `aligned` / `gathered` — spacing is inconsistent across renderers.
4. **Whole block flush-left in Obsidian (like `fleqn` / other documents):** Markdown cannot remove MathJax’s centered **wrapper**; use the vault CSS snippet **`astam-math-display-left.css`** and enable it under **Appearance → CSS snippets**. Instructions: **`Actuary-Review/Obsidian 数学 — inline 与 display 示例.md`**. Generated markdown should always follow (1)–(3); the snippet only changes how the preview positions display math.
