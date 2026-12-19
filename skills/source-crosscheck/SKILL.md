---
name: source-crosscheck
description: Verify a converted or extracted dataset (CSV) against its original source files (Excel sheets, other CSVs) before anyone uses it, and report mismatches by type without guessing. Use when data was copied, converted or extracted from Excel/PDF and must be trusted, or when checking totals and missing values.
example-prompt: "เทียบไฟล์ CSV นี้กับ Excel ต้นฉบับว่าข้อมูลตรงกันครบไหม"
---

# Source cross-check (read-only)

Learned from a check that found every real issue in one pass, with no false alarms and no guesses.

## Steps
1. **Load every source read-only.** Excel: `openpyxl.load_workbook(path, data_only=True)`; CSV: `encoding="utf-8-sig"`. Never write to a source.
2. **Normalise before comparing**: collapse whitespace and non-breaking spaces, remove spaces inside codes, convert numbers with a safe `toint` (blank → None, not 0).
3. **Read Excel by structure, not fixed rows**: find the header row by its label (e.g. "รหัสวิชา"), stop at the total row (e.g. "รวมทั้งสิ้น"), skip summary sheets, and split cells holding several values (e.g. "A, B") into one row each.
4. **Build a key** per row (e.g. code + group + owner) and compare both ways:
   - in source, not in target
   - in target, not in source
   - same key, different values (list each field)
   - duplicate keys on either side
5. **Check against reference data** (e.g. curriculum hours): not found / value differs. Say which side is the reference.
6. **List blanks** in required fields with the full row.
7. **Totals** per owner/group (e.g. periods per week per teacher and per group) to spot impossible loads.
8. **Lists** of distinct entities found (rooms, groups, …) as small CSVs.

## Report (`report.md` + CSVs in a new folder)
- One section per check, with the count first, then 2–3 examples (or all if few).
- A "Not checked" line: sheets skipped, assumptions made.
- If a value's meaning is unclear (e.g. per week or per session), stop and ask instead of choosing.

## Reply to the lead (≤15 lines)
Counts per issue type, examples, evidence path, what was not checked, and what the user must decide.
