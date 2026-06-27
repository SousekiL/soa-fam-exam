# ASM FAM manual (by lesson) / ASM FAM 手册（分课）

## 中文

本目录由 **ASM FAM Study Manual（2024 第二版，改革后）** 大 PDF 经 **Mistral Document OCR** 处理，并按 **目录页阿拉伯页码 + 固定偏移** 切段（原 PDF 书签为逐页页码，无法像 ASTAM 一样直接用书签切课）。

**本机原 PDF：** `~/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ASM FAM 2024 第二版 改革后.pdf`。

**切段依据：** `../.ocr-work/fam-toc-preview.md`（目录 OCR）+ `../.ocr-work/fam-segments.json`（由 `../.ocr-work/build_fam_segments_json.py` 从目录生成）。正文 `# Lesson n` 起始页 = **目录所列页码 + 23**（相对本书印刷页码的偏移；用多段预览 OCR 校验过）。若你更换 PDF 版本，请重跑目录 OCR 并调整 `OFFSET` 后重建 JSON。

**工具：** 仓库 `tools/mistral-ocr/manual_pdf_split_ocr.py --segments-json … --with-images --resume`。Mistral 对**单次上传**限制 **≤1000 页**，本 PDF 需分两段（页码不断开 Lesson 51）：

```bash
cd tools/mistral-ocr
SEG="../../_Actuary/actuarial-library/FAM/.ocr-work/fam-segments.json"
PDF="$HOME/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ASM FAM 2024 第二版 改革后.pdf"
OUT="../../_Actuary/actuarial-library/FAM/ASM FAM"

.venv/bin/python manual_pdf_split_ocr.py "$PDF" -o "$OUT" --segments-json "$SEG" \
  --pdf-window-start 1 --pdf-window-end 997 --with-images --resume --delete-upload --ocr-timeout-ms 900000
.venv/bin/python manual_pdf_split_ocr.py "$PDF" -o "$OUT" --segments-json "$SEG" \
  --pdf-window-start 998 --pdf-window-end 1658 --with-images --resume --delete-upload --ocr-timeout-ms 900000
```

（若 Obsidian 库根不在 `Souseki` 旁，请把 `SEG`、`OUT` 改成指向本目录的绝对路径。）

**局限：** 数学多为 `$` / `$$` LaTeX；扫描版表格以 Mistral 内联为准；个别文件名中的公式可能被截断。插图在 `_assets/<笔记文件名 stem>/`。

**考纲：** 官方 2026 July 考纲 PDF 与 Markdown 见 [[../2026-07-fam-syllabus|../2026-07-fam-syllabus.md]]。

---

## English

**ASM FAM Study Manual (2024, 2nd edition, post-reform)** split into Markdown using **Mistral Document OCR**. The source PDF’s bookmarks are **per-page folio numbers**, not chapter bookmarks, so segments are defined in **`../.ocr-work/fam-segments.json`** (generated from the OCR’d table of contents). Lesson body starts align with **`printed_TOC_page + 23`** for this edition (validated with spot OCR checks).

**Source PDF on this Mac:** `~/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ASM FAM 2024 第二版 改革后.pdf`.

**Tooling:** `tools/mistral-ocr/manual_pdf_split_ocr.py` with **`--segments-json`**, **`--with-images`**, **`--resume`**, and **`--pdf-window-start` / `--pdf-window-end`** (Mistral accepts at most **1000 pages** per upload). Split without cutting Lesson 51:

```bash
cd tools/mistral-ocr
SEG="../../_Actuary/actuarial-library/FAM/.ocr-work/fam-segments.json"
PDF="$HOME/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ASM FAM 2024 第二版 改革后.pdf"
OUT="../../_Actuary/actuarial-library/FAM/ASM FAM"

.venv/bin/python manual_pdf_split_ocr.py "$PDF" -o "$OUT" --segments-json "$SEG" \
  --pdf-window-start 1 --pdf-window-end 997 --with-images --resume --delete-upload --ocr-timeout-ms 900000
.venv/bin/python manual_pdf_split_ocr.py "$PDF" -o "$OUT" --segments-json "$SEG" \
  --pdf-window-start 998 --pdf-window-end 1658 --with-images --resume --delete-upload --ocr-timeout-ms 900000
```

**Limits:** math is mostly `$` / `$$` LaTeX; tables are inline from OCR; a few filenames may truncate odd LaTeX in titles. Figures live under `_assets/<markdown stem>/`.

**Syllabus:** SOA **July 2026** FAM syllabus PDF and Markdown: [[../2026-07-fam-syllabus|../2026-07-fam-syllabus.md]].
