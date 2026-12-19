---
name: deep-data-review
description: Judgment review of a generated data file or workbook (Excel/CSV) against its original sources, catching silent errors that row counts and format checks miss. Use when reviewing extracted or generated master data before it is used, especially after PDF/Excel extraction.
example-prompt: "รีวิวไฟล์ Excel หลักนี้ว่าค่าที่ดึงมาถูกจริงไหม ก่อนนำไปใช้"
---

# Deep data review (read-only)

Goal: find errors that pass every format check but are wrong (shifted columns, blanks shown as 0, lost markers), and prove each one.

## 1. Pin what you review
- Record file name, modified time and `sha256` at the start. Re-hash at the end; if it changed, say so, diff against the backup, and list what changed and what you did not re-check.
- Never edit the file; work on a copy.

## 2. Trace values back to the source
- Pick rows from several sources and types (normal, special variants, markers like `*`). Compare with the **original document**: render the PDF page or open the source sheet and read it yourself; do not trust only the extracted text.
- When a value is wrong, find the **pattern** (e.g. trailing digits in a name read as the first number → values shift right), then count how many rows share it.
- Separate: wrong and silent (most dangerous) / wrong and flagged / blank for a false reason.

## 3. Evaluate formulas for real
- Recalculate formulas on a copy (e.g. open in Excel or LibreOffice headless) and check edge cases: blank inputs (blank must stay blank, never become 0), markers, overrides.
- Check that the priority rule in the formula matches the plan.

## 4. Check references and usability
- Every reference value exists in its source sheet; list the cells that point to missing ids.
- Dropdown ranges grow with new rows (fixed ranges break later); new rows get formulas.
- Required fields are highlighted when empty; validation exists for numbers, ranges and duplicate ids; ids stored as text.
- Help text matches real sheet names and has no duplicates.

## 5. Report (`review-<name>.md`)
- First line: pass / not pass and whether it can be used.
- Sections: **Critical** (wrong data, broken references), **Should fix**, **Passed**, **Not checked** (with the reason and the share of rows not covered).
- Every finding: sheet + cell/row numbers, one example with the true value from the source, and a concrete fix.
- Message the lead with a short summary; mention if the file changed during review.
