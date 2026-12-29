# AI Use Log

Parts marked **[TO FILL IN]** must be completed by me.

## Summary

| Item | Detail |
|---|---|
| Which AI | Claude (Claude Opus 5.6) |
| Dates covered here | 28-29 December 2026 |
| What it was used for | Reviewing the Tableau workbook, checking dashboard figures against the Gold tables, step-by-step Tableau guidance, drafting documentation |
| Why | **[TO FILL IN]** |
| Other AI use (Bronze, Silver, Gold code, tests, earlier dashboard review) | **[TO FILL IN: tool, date, what it was used for]** |

## Entries

| No. | What I asked | What the AI suggested | What I did | How I checked it |
|---|---|---|---|---|
| 1 | Review the Q1 and Q2 dashboards, and advise how to finish Q3 and build Q4 | Overdue rate by branch was wrong because it used `SUM(overdue_rate)` | Replaced it with `SUM(overdue_loans) / SUM(returned_loans)` | **[TO FILL IN]** |
| 2 | Same review | The fines chart counted fine records instead of showing amounts | Replaced `valid_fine_records` with `total_recorded_fines` | **[TO FILL IN]** |
| 3 | Same review | 12 loans with invalid dates were missing from the quality summary, and the "Unknown" description was wrong | Replaced the `unmatched_summary` code in section 5.11 with code written by the AI, and changed two test values from 8 to 9 | **[TO FILL IN]** |
| 4 | Detailed steps for each chart and dashboard | Chart types, titles, layout and short summary text for all four dashboards | Built the charts myself in Tableau, using the suggested titles and summary text | **[TO FILL IN]** |
| 5 | Check my updated workbook (several rounds) | Move the fines note, add labels, fix cut-off text, label the reference line | Made these changes in Tableau | **[TO FILL IN]** |
| 6 | How to update GitHub, the test log and this log | Drafts of `README.md`, `test_log.md` and this file, and the Test 10 comparison code | Reviewed and edited the drafts | **[TO FILL IN]** |

## AI Suggestions That Were Wrong or Corrected

| What the AI said | What was wrong | Outcome |
|---|---|---|
| Use Dashboard > Export Image to save the dashboards | The option does not exist in my version of Tableau Public | I found it was missing and used screenshots |
| A stray "Æ" character was in a chart title | It is only how Tableau stores a line break in the file | The AI corrected this later; no change was needed |
| First version of the corrected quality summary text | It still did not say that the 9 fine anomalies are excluded from the main KPIs | Corrected in a second change to section 5.11 |
| **[TO FILL IN: any suggestion I rejected]** | | |

## What I Could Not Verify

- **[TO FILL IN]**

## Full Prompt Log

**[TO FILL IN: paste my prompts here in order, with dates. The full log also goes in the appendix of the report.]**
