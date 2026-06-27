# ACTEX FAM-L 2022（分章 Markdown）/ ACTEX FAM-L 2022 (by chapter)

## 中文

本目录为 **ACTEX Learning《Study Manual for SOA Exam FAM-L》（2022）** 的 **Mistral Document OCR** 分章结果，用于个人备考检索；**非**出版社发行文件。

### 源 PDF（本机）

`~/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ACTEX FAM-L 2022.pdf`

### 切段方式

- 原 PDF **无可用书签**；按 **目录印刷页码 → PDF 页** 映射切段。
- **映射：** `pdf_1based_page = printed_TOC_page + 14`（用目录 OCR + 正文 `# Chapter 1` 起始页校验）。
- **切段定义：** [`../.ocr-work/actex-fam-l-segments.json`](../.ocr-work/actex-fam-l-segments.json)  
- **目录预览 OCR（维护用）：** [`../.ocr-work/actex-fam-l-toc-ocr.md`](../.ocr-work/actex-fam-l-toc-ocr.md)

### 插图

各章 Markdown 引用的图片在 **`_assets/<该章文件名 stem>/`**。

### 局限与考纲

- OCR 数学与表格为 **草稿**，请以 **当前季官方考纲** + **官方样题** + **ASM** 为准核对符号与范围。
- **2022** 版可能与现行 **FAM-L** 学习要点有差异；编写新题时务必对照 `*-fam-syllabus.md`。

### 重建命令（节选）

```bash
cd tools/mistral-ocr
SEG="../../_Actuary/actuarial-library/FAM/.ocr-work/actex-fam-l-segments.json"
PDF="$HOME/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ACTEX FAM-L 2022.pdf"
OUT="../../_Actuary/actuarial-library/FAM/ACTEX FAM-L 2022"

.venv/bin/python manual_pdf_split_ocr.py "$PDF" -o "$OUT" --segments-json "$SEG" \
  --book --with-images --resume --delete-upload --ocr-timeout-ms 900000 --upload-timeout-ms 1200000
```

（若 vault 路径不同，请改为指向本目录的绝对路径。）

---

## English

**ACTEX Learning — Study Manual for SOA Exam FAM-L (2022)** split into chapter Markdown via **Mistral Document OCR** for private study search. **Not** a redistributable publisher file.

### Source PDF (this Mac)

`~/Documents/Actuary/SOA Exam/FAM/FAM Manual/Textbooks/ACTEX FAM-L 2022.pdf`

### Segmentation

- The source PDF has **no usable outline**; segments follow the **printed TOC page → PDF page** map.
- **Map:** `pdf_1based_page = printed_TOC_page + 14` (validated with TOC OCR and body `# Chapter 1` start).
- **Segment list:** [`../.ocr-work/actex-fam-l-segments.json`](../.ocr-work/actex-fam-l-segments.json)  
- **TOC OCR helper:** [`../.ocr-work/actex-fam-l-toc-ocr.md`](../.ocr-work/actex-fam-l-toc-ocr.md)

### Figures

Images referenced from each chapter live under **`_assets/<markdown stem>/`**.

### Limits & syllabus

- Treat OCR math/tables as **draft**; prefer the **current syllabus** + **official sample items** + **ASM** for notation and scope.
- The **2022** edition may diverge from today’s **FAM-L** learning outcomes; always reconcile with `*-fam-syllabus.md` when authoring new items.

### Rebuild (excerpt)

Same as the Chinese block; set `SEG`, `PDF`, and `OUT` to absolute paths if your clone layout differs.
