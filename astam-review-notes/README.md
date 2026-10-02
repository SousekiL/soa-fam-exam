# ASTAM Review Notes Skill

This is a Claude Code skill for generating SOA ASTAM (Advanced Short-Term Actuarial Mathematics) exam preparation materials.

## What is this?

A specialized skill that helps create:
- **Practice problems** (MCQ and written-answer)
- **Topic summaries** with key formulas and concepts
- **Mistake logs** with error analysis
- **Progress tracking** tools

## Installation

1. Clone this repository:
```bash
git clone https://github.com/SousekiL/astam-review-notes.git
```

2. Copy the `SKILL.md` to your Claude Code skills directory:
```bash
# On macOS/Linux
cp SKILL.md ~/.claude/skills/astam-review-notes/

# Or use the Claude Code skill installation command
claude skill install astam-review-notes
```

## How to use

Activate this skill in Claude Code by mentioning ASTAM-related tasks:

### Generate practice problems
```
"帮我出5道T2 Aggregate Models的MCQ练习题"
"Generate 5 MCQ problems on T2 Aggregate Models"
"出一套T3 Coverage Modifications的练习题，难度中等"
```

### Create summaries
```
"总结一下T1 Severity Models的重点"
"给我写一个T4 Credibility的summary"
"帮我整理T6 Pricing and Reserving的公式"
```

### Log mistakes
```
"批改这套题，标记错题" (paste your attempt file)
"帮我分析这次练习的错误"
"生成一套错题复习笔记"
```

## Parameters

When requesting problems, you can specify:

| Parameter | Options | Default |
|-----------|---------|---------|
| **Type** | `summary`, `problems`, `mistakes` | (required) |
| **Format** | MCQ, WA (written answer) / 非选择题 | MCQ |
| **Difficulty** | Easy, Medium, Hard, Mixed | Medium |
| **Count** | Number of questions | 5–8 |
| **Answers** | `no`, `yes` | `no` |

## Output formats

### Problems file (MCQ)
```markdown
## Question 1 — Compound annual aggregate for one risk

For a one-year policy...

**(a)** *(2.5 pts)* Calculate $\Pr(S \le 35)$...

- [ ] 🚩
- [ ] **A.** 0.750
- [ ] **B.** 0.838
- [ ] **C.** 0.900
- [ ] **D.** 0.863
- [ ] **E.** 0.950

> **Knowledge highlights (study guide — no answers)**
> - **Core:** Discrete compound support by convolution...
> - **易错点:** ...
```

### Mistakes file
Four sections:
1. **Score and summary** — totals, wrong subparts, flagged items
2. **Wrong/blank questions** — full stems with solutions
3. **Bookmarked items** — flagged correct items for review
4. **Key takeaways** — concept summary and further reading

## File structure

```
astam-review-notes/
├── SKILL.md                          # Main skill definition
├── README.md                         # This file
└── references/
    ├── 2026-spring-exam-astam-syllabus.md    # Official SOA syllabus
    ├── reference-astam-generation.md         # Detailed rules & templates
    ├── reference-knowledge-highlights.md     # T1–T6 pitfall bank
    ├── astam-formula-sheet.md                # CA Formula Sheet
    └── astam-actex-formula-sheet.md          # ACTEX Formula Sheet
```

## Syllabus topics

| Code | Topic | Weight |
|------|-------|--------|
| T1 | Severity Models | 8–18% |
| T2 | Aggregate Models | 12–22% |
| T3 | Coverage Modifications | 8–18% |
| T4 | Construction and Selection of Parametric Models | 14–24% |
| T5 | Credibility | 10–20% |
| T6 | Pricing and Reserving | 18–28% |

## Best practices

1. **Practice with answers off** — Don't look at the Key until after attempting
2. **Flag uncertain items** — Use 🚩 to mark items for later review
3. **Review Knowledge highlights** — Even for correct answers
4. **Maintain a mistake log** — Review patterns in your errors
5. **Track progress** — Use JSON ledger for topic-level accuracy

## External Resources

- **SOA ASTAM Official Page:** https://www.soa.org/education/exam-req/edu-exam-astam/ — Past Exams, Syllabus, and official updates
- **Formula sheets:** Included in `references/`
- **Syllabus:** Spring 2026 in `references/2026-spring-exam-astam-syllabus.md`

## License

This skill is for personal study use. The practice problems generated are original/adapted and should not be considered official SOA materials.

---

**Tip:** For comprehensive study, obtain ASM ASTAM Study Manual, official Past Exams from the SOA website, and the Loss Models textbook separately.
