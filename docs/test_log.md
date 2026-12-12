# Data Quality Testing Log

## 1. Initial Data Inspection

Initial inspection was performed to understand the structure, content and quality of the generated library dataset.

## 2. Postcode Quality Validation

- Missing postcodes: 34
- Leading/trailing spaces: 0
- Lowercase characters: 128
- Incorrect spacing: 82
- Valid postcode patterns: 798
- Invalid postcode patterns: 0

**Action:** Standardisation of postcode formatting will be addressed in the Silver layer.

## 3. Loan Period Validation

- Incorrect loan periods: 0
- Expected loan periods were compared against actual loan periods.

**Result:** No incorrect loan periods were identified.

## 4. Classification Mapping Validation

- Unmapped classification values: 25

**Action:** Further investigation required to identify and resolve unmapped values.

## 5. Fine Validation

- Returned loans checked: 5,713
- Fine mismatches: 9
- Missing positive fines: 0
- Missing zero fines: 517
- Fines greater than £10: 3
- Negative fines: 6

**Action:** Investigate incorrect fine values and determine the appropriate treatment of missing zero-fine records.

## 6. Outstanding Actions

- [ ] Investigate classification mapping failures.
- [ ] Investigate negative fine values.
- [ ] Investigate unusually high fine values.
- [ ] Review missing zero-fine records.
- [ ] Repeat validation after corrections.
- [ ] Record final validation results.

## 7. Development Notes

The initial validation was performed for inspection purposes. The original source data was not modified during these checks.

Further transformations and corrections will be documented as development progresses.

### Referential integrity – loan item references

**Status: Identified – intentional data-quality issue**

**Initial findings:**
- Original items table contains 1,200 unique item IDs (`I0001`–`I1200`).
- Mapping table contains the same 1,200 item IDs.
- No duplicate item IDs were found in the mapping table.
- Original loan data contains 25 distinct item IDs that do not exist in the items table.
- These invalid references occur in 30 loan records.

**Root cause:**

Inspection of the supplied `generate_library_data_by_id.py` generator identified an intentional data-quality injection in the loan-generation section. The generator replaces 0.5% of loan item references with randomly generated IDs between `I1201` and `I1299`.

**Conclusion:**

The 30 affected loan records represent an intentional referential integrity issue in the supplied dataset, rather than an error in the mapping table or the student's data preparation.

**Planned treatment:**

Preserve the original Bronze data. Identify unmatched item references during Silver transformation and flag or quarantine affected records so they are not incorrectly included in downstream Gold reporting. Document the treatment and its impact on record counts.

# Project Progress Log

## Bronze Layer
- Created the Bronze data folder.
- Saved the raw items, loans, members and branches datasets.
- Checked that saved row counts and columns matched the original datasets.
- Preserved the original data without applying cleaning transformations.

## Silver Layer – Items
- Converted replacement costs from currency-formatted text to numeric values.
- Identified 24 missing replacement costs and retained them as missing.
- Validated replacement costs against expected ranges for each item type: 0 out-of-range values.
- Compared item classifications with the reference mapping: 0 mismatches.
- Standardised classifications into 8 consistent groups.
- Checked for duplicate item IDs: 0 duplicates.
- Confirmed the Silver dataset contains 1,200 rows and 8 columns.
- Saved and verified `data/silver/silver_items.csv`.

## Gold Layer

- Created the Gold layer by transforming the cleaned Silver datasets into analytical tables.
- Generated five Gold output tables for reporting and dashboard analysis:
  - `gold_loan_detail.csv` – 6,000 loan records, including member, item and branch information, quality flags and return status.
  - `gold_monthly_branch_performance.csv` – 722 records summarising monthly borrowing by branch, item type and category.
  - `gold_member_borrowing_analysis.csv` – 6 records summarising borrowing by member age band and membership type.
  - `gold_loan_return_performance.csv` – 287 records summarising return performance and fine information.
  - `gold_data_quality_summary.csv` – 8 records summarising data quality issues and validation results.
- Retained all 6,000 loan records in the Gold detail table, including records requiring investigation.
- Excluded loans marked `Requires investigation` from the main performance KPIs while retaining them for data quality reporting.
- Calculated overdue performance using eligible returned loans with valid loan, due and return dates.
- Included valid fine records in fine-related analysis without treating missing or invalid fine values as zero.
- Reconciled Gold summary tables against the eligible records in the Gold loan detail table.
- Exported the five Gold tables as CSV files for further analysis and visualisation in Tableau.

## Pipeline Testing and Validation

The following tests were carried out in the Colab notebook after the Bronze, Silver and Gold pipeline was implemented.

### Test Results

| Test | Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| Test 1 | Clean pipeline execution | All pipeline layers run and Gold files are generated. | Pipeline completed without errors and all five Gold CSV files were generated. | Pass |
| Test 2 | Pipeline rerun | Re-running the pipeline should not increase the output row counts. | The pipeline ran again successfully with the same Gold row counts. Full content-hash comparison was not included in this test. | Pass |
| Test 3 | Gold table uniqueness | Primary keys and expected table grains should be unique. | Gold loan detail contained 6,000 unique loan IDs. Duplicate groups in the monthly, member and return summary tables were all zero. | Pass |
| Test 4 | Layer and data quality checks | Bronze, Silver and Gold counts and quality summaries should be consistent. | Bronze contained 6,060 loan records, while Silver and Gold each contained 6,000. Loan quality counts and unmatched-reference record counts were checked and reconciled. | Partial |
| Test 5 | KPI eligibility and overdue calculation | Main KPIs should exclude loans marked Requires investigation. | 5,889 eligible loans, 5,646 eligible returned loans and 916 overdue loans were identified. The overdue rate was 16.22%. There were 5,132 valid fine records among eligible loans. | Pass |
| Test 6 | Return performance reconciliation | Return summary totals should match the eligible records in Gold loan detail. | Returned loans: 5,646; overdue loans: 916; valid fine records: 5,132. All matched. | Pass |
| Test 7 | Monthly branch performance reconciliation | Monthly summary loan totals should match eligible Gold loan detail records. | Both totals were 5,889. | Pass |
| Test 8 | Member borrowing reconciliation | Member summary loan totals should match eligible Gold loan detail records. | Both totals were 5,889. | Pass |
| Test 9 | Data quality summary reconciliation | Quality summary counts should match the quality flags and reference checks in Gold loan detail. | Loan quality, fine quality and unmatched member/item reference counts were checked and reconciled. | Pass |
| Test 10 | Content-based idempotency check | Hashes of all five Gold tables should remain identical after a fresh pipeline rerun. | Baseline hashes were captured, but the post-rerun hash comparison has not yet been confirmed. | Pending |

### Key Validation Results

- Bronze loans: 6,060 records.
- Silver loans: 6,000 records.
- Gold loan detail: 6,000 records with 6,000 unique loan IDs.
- Loan quality: 5,889 Valid and 111 Requires investigation.
- Fine quality: 5,226 Valid, 765 Missing, 6 Negative amount and 3 Above expected limit.
- Unmatched member references: 60 affected loan records.
- Unmatched item references: 30 affected loan records.
- Gold output tables were reconciled against the eligible loan records in the detail table.

### Notes and Limitations

- Test 2 confirmed consistent row counts on a repeated run, but did not prove that every output value remained identical.
- Test 4 is marked Partial because the checks covered the main layer counts and quality results, rather than every possible validation condition.
- Test 10 remains Pending until the post-rerun SHA256 hashes are compared with the captured baseline hashes.
- Loans marked Requires investigation are retained in Gold detail but excluded from the main performance KPIs.
- Missing return dates represent loans with an unknown return outcome and are not automatically treated as overdue.

### Updated Next
