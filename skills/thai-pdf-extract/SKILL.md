---
name: thai-pdf-extract
description: Extract text and tables from Thai PDFs (and ZIPs of them) on macOS without OCR, fixing broken Thai characters and garbled Thai file names. Use when reading study plans, curricula or forms in PDF, or unzipping Google Drive downloads with Thai names.
example-prompt: "ดึงรายวิชาจาก PDF แผนการเรียนในไฟล์ zip นี้"
---

# Thai PDF extraction

## 1. Unzip with correct Thai names
Google Drive ZIPs store names in cp437; `unzip` turns Thai into `????`. Use Python:
```python
import zipfile
for i in zipfile.ZipFile(path).infolist():
    name = i.filename
    if not i.flag_bits & 0x800:
        try: name = name.encode('cp437').decode('utf-8')
        except UnicodeError: pass
```
Extract into a new temp folder; never modify the original ZIP.

## 2. Read text
- First check the text layer; most college PDFs have one, so OCR is not needed.
- On this Mac `pdftotext` and `pypdf` are missing. Use PDFKit via a compiled Swift helper (`swiftc -O`) that loops over all files in one run (do not start `swift -e` per file; it is slow). Or install `pdfplumber` in a project venv when you need table positions.
- Text-only check: `PDFDocument(url:).page(at:0)?.string`.

## 3. Fix Thai text
- Sara am is split: replace `" า"` after a consonant with `"ำ"` (e.g. `ล าปาง` → `ลำปาง`). Check the result on a few lines.
- Strip zero-width and double spaces. Keep Thai digits as they are unless asked.

## 4. Tables
- Study-plan pages hold two semesters side by side (left = term 1, right = term 2). Split by x-position, not by text order.
- Section headers (e.g. `3. หมวดวิชาเลือกเสรี (6 นก.)`) and `*` markers can stick to the previous course name; strip them and keep a flag column for `*`.
- Course code pattern `#####-####`; report anything else, but do not "fix" it without checking the PDF.

## 5. Verify
- Count rows per file; zero rows = problem.
- Spot-check at least 3 random files against the PDF and write the result in the report.
- Never guess a missing value; leave it blank and list it in a missing file.
