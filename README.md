# Community Library Data Pipeline

## Project Overview

This project develops an analytics engineering data pipeline using a fictional community library dataset covering the year 2025.

The project aims to transform raw library data into clean, reliable and business-ready datasets for analysis and visualisation.

## Project Architecture

The pipeline follows a three-layer architecture:

### Bronze Layer
- Ingest original source files.
- Preserve raw data.
- Record data ingestion information.

### Silver Layer
- Clean and standardise data.
- Handle missing and inconsistent values.
- Resolve classification mapping issues.
- Validate loan periods and fine calculations.
- Remove duplicates where appropriate.

### Gold Layer
- Create business-ready datasets.
- Prepare analytical tables.
- Support Tableau visualisations.

## Current Progress

- [x] Initial data inspection
- [x] Data profiling
- [x] Postcode quality checks
- [x] Loan period validation
- [x] Fine validation
- [x] Resolve classification mapping issues
- [x] Investigate fine mismatches
- [x] Implement Bronze layer
- [x] Implement Silver layer
- [x] Implement Gold layer
- [x] Develop Tableau dashboard
- [ ] Complete documentation and testing

## Tools and Technologies

- Python
- Pandas
- Google Colab
- GitHub
- Tableau

## Repository Structure

```text
library_data_generator/
│
├── library_data_generator.ipynb      # full pipeline: Bronze, Silver, Gold and tests
├── README.md
├── LICENSE
├── docs/
│   ├── test_log.md                   # manual test log
│   └── ai_log.md                     # record of AI use
├── library_data/
│   ├── bronze/                       # raw data with load information
│   ├── silver/                       # cleaned and deduplicated data
│   └── gold/                         # five business-ready tables used in Tableau
└── tableau/
    └── library_dashboard.twbx        # four dashboards, one per business question
```

When the notebook runs in Colab, it writes its output to `data/bronze`, `data/silver` and `data/gold`. The CSV files in `library_data/` are the exported copies of those folders.

## How to Run

1. Open `library_data_generator.ipynb` in Google Colab.
2. Select Runtime > Run all and enter the student ID when asked.
3. The last cell downloads a ZIP file containing the Bronze, Silver and Gold tables.

## Dashboard

| Business question | Dashboard | Gold table |
|---|---|---|
| 1. Monthly borrowing demand | Monthly Borrowing Demand | `gold_monthly_branch_performance` |
| 2. Borrowing by member group | Member Borrowing Behaviour | `gold_member_borrowing_analysis` |
| 3. Overdue returns and fines | Overdue Returns and Fines | `gold_loan_return_performance` |
| 4. Reliability of the metrics | Data Quality and Reliability | `gold_data_quality_summary` |

## Data Privacy

The project uses an individually generated fictional library dataset. Original data and personal identifiers should be handled carefully and should not be exposed publicly.

## Development Approach

Development is documented through incremental GitHub commits to demonstrate progress throughout the project.
