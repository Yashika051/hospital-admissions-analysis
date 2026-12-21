# Data Cleaning Log: Healthcare Dataset

**Dataset:** Synthetic Healthcare Dataset (Kaggle, Prasad Patil)
**Tool:** Microsoft Excel
**Rows:** 55,500 → 54,966 | **Columns:** 15 (plus 2 added)

## Columns
Name, Age, Gender, Blood Type, Medical Condition, Date of Admission, Doctor, Hospital, Insurance Provider, Billing Amount, Room Number, Admission Type, Discharge Date, Medication, Test Results

**Added during cleaning:** `Length of Stay`, `Billing Flag`

## Summary of Changes

| # | Column | Issue Found | Rows Affected | Action | Reason |
|---|--------|-------------|---------------|--------|--------|
| 1 | Date of Admission, Discharge Date | Checked data types | 0 | None | Already stored as valid dates |
| 2 | Name | Random uppercase letters mid-word (e.g. "bObBy JacKson") | Multiple | Fixed with `=PROPER(TRIM(A2))`, pasted as values | Consistent formatting; prevents the same patient counting as different people |
| 3 | Length of Stay (new) | Created column: Discharge Date minus Date of Admission | All | `=M2-F2` | Needed for analysis; also used to catch date errors |
| 4 | Length of Stay | Validated range | 0 negatives | None | Min = 1, Max = 30 days, all values valid |
| 5 | Billing Amount | Negative values | 108 | Kept and flagged (`Billing Flag` column) | Cause unknown, so not deleted (see note below) |
| 6 | Billing Amount | Excess decimal places | All | `=ROUND(J2,2)`, pasted as values | Currency should have 2 decimals |
| 7 | Age | Checked for invalid values | 0 | None | Min = 13, Max = 89, realistic range |
| 8 | Full-row duplicates | Identical rows | 534 | Removed (Data → Remove Duplicates) | Duplicates inflate counts and totals |
| 9 | All columns | Blank cells | 0 | None | Checked with Ctrl+G → Special → Blanks, none found |

## Details and Decisions

**Name casing:** Names had random capital letters in the middle of words. Fixed with `PROPER` and `TRIM`, which also removes extra spaces. This was done *before* removing duplicates on purpose: inconsistent casing can hide duplicates, so some of the 534 may only have been detectable after the fix. Order of steps matters.

**Length of Stay:** Calculated as `Discharge Date - Date of Admission`. Range is 1 to 30 days with zero negative values (`COUNTIF` check), so no date errors.

**Negative billing amounts:** 108 rows (about 0.2%) have negative bills, with a minimum of -2,008.49 and a maximum of 52,764.28 across the column. In real healthcare data, negatives usually mean refunds, insurance adjustments, or billing corrections. This dataset is synthetic, so it may simply be a generator quirk. Since the cause can't be confirmed, the rows were **not deleted**. A `Billing Flag` column (`=IF(J2<0,"Negative","OK")`) marks them so they can be excluded from billing analysis. The count of 108 was double-checked.

**Duplicates:** 534 fully identical rows were removed (all columns matched), leaving 54,966 unique rows.

## Final Result
- **Starting rows:** 55,500
- **Ending rows:** 54,966
- **Fixed:** name formatting, billing decimals
- **Removed:** 534 duplicate rows
- **Flagged:** 108 negative billing amounts
- **Checked, no issues:** date types, length of stay, age range, blank cells

## Files
- `data/raw/healthcare_dataset.csv`: original, untouched
- `data/clean/healthcare_clean.csv`: cleaned data
- `data/clean/healthcare_clean.xlsx`: Excel version
