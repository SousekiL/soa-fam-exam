# ACTEX FAM-S 2022（分章 Markdown）/ ACTEX FAM-S 2022 (by chapter)

## 中文

本目录为 **ACTEX Learning《ACTEX FAM-S Study Manual》（2022）** 的 **Mistral Document OCR** 分章结果，用于个人备考检索；**非**出版社发行文件。

### 源 PDF（本机）

`~/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ACTEX FAM-S 2022.pdf`

### 切段方式

- 原 PDF **无可用书签**；按 **目录印刷页码 → PDF 页** 映射切段。
- **映射：** `pdf_1based_page = printed_TOC_page + 16`（用目录 OCR + 正文 `# Section 1` 起始页校验）。
- **切段定义：** [`../.ocr-work/actex-fam-s-segments.json`](../.ocr-work/actex-fam-s-segments.json)  
- **目录预览 OCR（维护用）：** [`../.ocr-work/actex-fam-s-toc-ocr.md`](../.ocr-work/actex-fam-s-toc-ocr.md)

正文按 **Section 1–32** 分文件；**四套 Practice Exam** 与各自 **Solutions** 合并为四个 Markdown；**Index** 单独一章。

### 插图

各节 Markdown 引用的图片在 **`_assets/<该节文件名 stem>/`**。

### 局限与考纲

- OCR 数学与表格为 **草稿**；请以 **当前季官方考纲** + **官方样题** + **ASM** 为准。
- **2022** 版与现行 **FAM-S** 范围可能不一致；命题或精读前请对照 `*-fam-syllabus.md`。

### 重建命令（节选）

```bash
cd tools/mistral-ocr
SEG="../../_Actuary/actuarial-library/FAM/.ocr-work/actex-fam-s-segments.json"
PDF="$HOME/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ACTEX FAM-S 2022.pdf"
OUT="../../_Actuary/actuarial-library/FAM/ACTEX FAM-S 2022"

.venv/bin/python manual_pdf_split_ocr.py "$PDF" -o "$OUT" --segments-json "$SEG" \
  --book --with-images --resume --delete-upload --ocr-timeout-ms 900000 --upload-timeout-ms 1200000
```

---

## English

**ACTEX Learning — ACTEX FAM-S Study Manual (2022)** split into Markdown by **Section 1–32** via **Mistral Document OCR** for private study. **Not** a redistributable publisher file.

### Source PDF (this Mac)

`~/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ACTEX FAM-S 2022.pdf`

### Segmentation

- No usable PDF outline; segments use **printed TOC page → PDF page**.
- **Map:** `pdf_1based_page = printed_TOC_page + 16` (validated with TOC OCR and body `# Section 1` start).
- **Segment list:** [`../.ocr-work/actex-fam-s-segments.json`](../.ocr-work/actex-fam-s-segments.json)  
- **TOC OCR helper:** [`../.ocr-work/actex-fam-s-toc-ocr.md`](../.ocr-work/actex-fam-s-toc-ocr.md)

**Practice exams:** each **Practice Exam** file bundles that exam **and** its **solutions** (printed page ranges from the TOC). **Index** is a separate file.

### Figures

Images live under **`_assets/<markdown stem>/`**.

### Limits & syllabus

- OCR output is **draft** quality; defer to **current syllabus** + **official samples** + **ASM**.
- **2022** material may not match the latest **FAM-S** scope; reconcile with `*-fam-syllabus.md`.

### Rebuild (excerpt)

Same command block as Chinese; adjust paths if your workspace layout differs.
