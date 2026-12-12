# Library Data Quality and Pipeline Testing Log

## 1. Initial Data Quality Inspection

Initial inspection was performed to understand the structure, content and quality of the generated library dataset. The original source data was inspected before applying cleaning transformations.

### 1.1 Postcode Quality Validation

- Missing postcodes: 34
- Leading/trailing spaces: 0
- Lowercase characters: 128
- Incorrect spacing: 82
- Valid postcode patterns: 798
- Invalid postcode patterns: 0

**Action:** Postcode formatting was identified as a standardisation requirement for the Silver layer.

### 1.2 Loan Period Validation

- Incorrect loan periods: 0
- Expected loan periods were compared against actual loan periods.

**Result:** No incorrect loan periods were identified.

### 1.3 Classification Mapping Validation

- Unmapped classification values: 25

**Action:** Classification values were reviewed during Silver-layer transformation and standardised into consistent groups.

### 1.4 Fine Validation

Initial inspection results:

- Returned loans checked: 5,713
- Fine mismatches: 9
- Missing positive fines: 0
- Missing zero fines: 517
- Fines greater than £10: 3
- Negative fines: 6

**Action:** Fine values were reviewed during data cleaning. Missing and invalid fine values were retained with appropriate quality classifications rather than automatically treated as zero.

---

## 2. Data Quality Issues and Treatment

### 2.1 Referential Integrity – Loan Item References

**Status: Identified and handled**

**Initial findings:**

- Original items table contains 1,200 unique item IDs (`I0001`–`I1200`).
- Mapping table contains the same 1,200 item IDs.
- No duplicate item IDs were found in the mapping table.
- Original loan data contains 25 distinct item IDs that do not exist in the items table.
- These invalid references occur in 30 loan records.

**Root cause:**

Inspection of the supplied `generate_library_data_by_id.py` generator identified an intentional data-quality injection in the loan-generation section. The generator replaces 0.5% of loan item references with randomly generated IDs between `I1201` and `I1299`.

**Conclusion:**

The affected loan records represent an intentional referential integrity issue in the supplied dataset, rather than an error in the mapping table or the data preparation process.

**Final treatment:**

- Preserved the original source data in the Bronze layer.
- Identified unmatched item references during data transformation.
- Retained affected loan records in Gold detail with reference quality flags.
- Excluded loans requiring investigation from the main performance KPIs.
- Included affected record counts in the Gold data quality summary.

### 2.2 Fine Data Quality

Fine values were classified during Silver and Gold processing.

Final Gold fine quality results:

- Valid: 5,226
- Missing: 765
- Negative amount: 6
- Above expected limit: 3

Missing and invalid fine values were not automatically converted to zero. Only valid fine records associated with eligible loans were included in the main fine-related analysis.

### 2.3 Loan Quality and Reference Checks

- Total loan records retained in Gold detail: 6,000.
- Valid loan records: 5,889.
- Records requiring investigation: 111.
- Unmatched member reference records: 60.
- Unmatched item reference records: 30.

Records requiring investigation were retained for data quality reporting but excluded from the main performance KPIs.

---

## 3. Pipeline Development Progress

### 3.1 Bronze Layer

- Created the Bronze data folder.
- Saved the raw items, loans, members and branches datasets.
- Checked that saved row counts and columns matched the original datasets.
- Preserved the original data without applying cleaning transformations.
- Used source and batch information to maintain data lineage.

### 3.2 Silver Layer

#### Items

- Converted replacement costs from currency-formatted text to numeric values.
- Identified 24 missing replacement costs and retained them as missing.
- Validated replacement costs against expected ranges for each item type: 0 out-of-range values.
- Compared item classifications with the reference mapping: 0 mismatches.
- Standardised classifications into 8 consistent groups.
- Checked for duplicate item IDs: 0 duplicates.
- Confirmed the Silver items dataset contains 1,200 rows and 8 columns.
- Saved and verified `data/silver/silver_items.csv`.

#### Loans and Other Reference Data

- Standardised relevant date and text fields.
- Applied data quality checks to loan records.
- Identified unmatched member, item and branch references.
- Removed duplicate loan records where applicable.
- Retained quality flags for records requiring further investigation.
- Prepared cleaned Silver datasets for Gold-layer processing.

### 3.3 Gold Layer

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
- Reconciled Gold summary tables against eligible records in the Gold loan detail table.
- Exported the five Gold tables as CSV files for further analysis and visualisation in Tableau.

---

## 4. Pipeline Testing and Validation

The following tests were carried out in the Colab notebook after the Bronze, Silver and Gold pipeline was implemented.

### 4.1 Test Results

| Test | Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| Test 1 | Clean pipeline execution | All pipeline layers run and Gold files are generated. | Pipeline completed without errors and all five Gold CSV files were generated. | Pass |
| Test 2 | Pipeline rerun | Re-running the pipeline should not increase the output row counts. | The pipeline ran again successfully with the same Gold row counts. Full content-hash comparison was not included in this test. | Pass |
| Test 3 | Gold table uniqueness | Primary keys and expected table grains should be unique. | Gold loan detail contained 6,000 unique loan IDs. Duplicate groups in the monthly, member and return summary tables were all zero. | Pass |
| Test 4 | Layer and data quality checks | Bronze, Silver and Gold counts and quality summaries should be consistent. | Bronze contained 6,060 loan records, while Silver and Gold each contained 6,000. Loan quality counts and unmatched-reference record counts were checked and reconciled. | Partial |
| Test 5 | KPI eligibility and overdue calculation | Main KPIs should exclude loans marked Requires investigation. | 5,889 eligible loans, 5,646 eligible returned loans and 916 overdue loans were identified. The overdue rate was 16.22%. There were 5,132 valid fine records among eligible loans. | Pass |
| Test 6 | Return performance reconciliation | Return summary totals should match eligible records in Gold loan detail. | Returned loans: 5,646; overdue loans: 916; valid fine records: 5,132. All matched. | Pass |
| Test 7 | Monthly branch performance reconciliation | Monthly summary loan totals should match eligible Gold loan detail records. | Both totals were 5,889. | Pass |
| Test 8 | Member borrowing reconciliation | Member summary loan totals should match eligible Gold loan detail records. | Both totals were 5,889. | Pass |
| Test 9 | Data quality summary reconciliation | Quality summary counts should match quality flags and reference checks in Gold loan detail. | Loan quality, fine quality and unmatched member/item reference counts were checked and reconciled. | Pass |
| Test 10 | Content-based idempotency check | Hashes of all five Gold tables should remain identical after a fresh pipeline rerun. | A baseline was captured, but the post-rerun SHA256 hash comparison has not been confirmed. | Pending |

### 4.2 Overall Validation Summary

| Validation Item | Result |
|---|---:|
| Bronze loan records | 6,060 |
| Silver loan records | 6,000 |
| Gold loan detail records | 6,000 |
| Unique Gold loan IDs | 6,000 |
| Valid loan records | 5,889 |
| Records requiring investigation | 111 |
| Valid fine records | 5,226 |
| Missing fine records | 765 |
| Negative fine records | 6 |
| Above expected fine limit | 3 |
| Unmatched member reference records | 60 |
| Unmatched item reference records | 30 |

### 4.3 KPI Validation Results

The main performance KPIs were calculated using eligible loan records only.

- Eligible loans: 5,889.
- Eligible returned loans: 5,646.
- Overdue loans: 916.
- Overdue rate: 16.22%.
- Valid fine records among eligible loans: 5,132.

The return, monthly branch and member borrowing summary tables were reconciled against the eligible records in the Gold loan detail table.

### 4.4 Testing Notes and Limitations

- Test 2 confirmed consistent row counts on a repeated run, but did not prove that every output value remained identical.
- Test 4 is marked Partial because the checks covered the main layer counts and quality results, rather than every possible validation condition.
- Test 10 remains Pending until the post-rerun SHA256 hashes are compared with the captured baseline hashes.
- Loans marked `Requires investigation` are retained in Gold detail but excluded from the main performance KPIs.
- Missing return dates represent loans with an unknown return outcome and are not automatically treated as overdue.
- Missing fine values are not automatically treated as zero.

---

## 5. Outstanding Actions

- [ ] Complete the post-rerun SHA256 comparison for all five Gold tables (Test 10).
- [ ] Update this test log with the final Test 10 result.
- [ ] Complete the final documentation review before Tableau dashboard development.
