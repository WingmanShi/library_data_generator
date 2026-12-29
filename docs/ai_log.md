# AI Use Log

Parts marked **[TO FILL IN]** must be completed by me.

## Summary

| Item | Detail |
|---|---|
| Which AI | Claude (Claude Opus 5.6) |
| Dates covered here | 28-29 December 2026 |
| What it was used for | Reviewing the Tableau workbook, checking dashboard figures against the Gold tables, step-by-step Tableau guidance, drafting documentation |
| Why | I was new to Tableau and wanted step-by-step help, and a second check of my dashboard figures. |
| Other AI use (Bronze, Silver, Gold code, tests, earlier dashboard review) | Chatgpt |

## Entries

| No. | What I asked | What the AI suggested | What I did | How I checked it |
|---|---|---|---|---|
| 1 | Review the Q1 and Q2 dashboards, and advise how to finish Q3 and build Q4 | Overdue rate by branch was wrong because it used `SUM(overdue_rate)` | Replaced it with `SUM(overdue_loans) / SUM(returned_loans)` | Recalculated the rates in Python: Castlemere 178 / 940 = 18.9%, which matches the chart. |
| 2 | Same review | The fines chart counted fine records instead of showing amounts | Replaced `valid_fine_records` with `total_recorded_fines` | Python total was £1,559.20, which matches the dashboard. |
| 3 | Same review | 12 loans with invalid dates were missing from the quality summary, and the "Unknown" description was wrong | Replaced the `unmatched_summary` code in section 5.11 with code written by the AI, and changed two test values from 8 to 9 | Counted 12 loans in gold_loan_detail; 60 + 30 + 12 + 9 = 111.|
| 4 | Detailed steps for each chart and dashboard | Chart types, titles, layout and short summary text for all four dashboards | Built the charts myself in Tableau, using the suggested titles and summary text | Compared the figures in the dashboard text with the Gold tables. |
| 5 | Check my updated workbook (several rounds) | Move the fines note, add labels, fix cut-off text, label the reference line | Made these changes in Tableau | Looked at each dashboard after the changes to confirm labels and text were complete. |
| 6 | How to update GitHub, the test log and this log | Drafts of `README.md`, `test_log.md` and this file, and the Test 10 comparison code | Reviewed and edited the drafts | Ran Test 10 in Colab and it passed; read both files against the notebook output. |

## AI Suggestions That Were Wrong or Corrected

| What the AI said | What was wrong | Outcome |
|---|---|---|
| Use Dashboard > Export Image to save the dashboards | The option does not exist in my version of Tableau Public | I found it was missing and used screenshots |
| A stray "Æ" character was in a chart title | It is only how Tableau stores a line break in the file | The AI corrected this later; no change was needed |
| First version of the corrected quality summary text | It still did not say that the 9 fine anomalies are excluded from the main KPIs | Corrected in a second change to section 5.11 |

## What I Could Not Verify

- I could not find out why 765 fine amounts are missing, so the fine totals may be too low.
- I could not check whether the 12 loans had a wrong loan date or a wrong return date.

## Full Prompt Log

Earlier AI use (25 November to 14 December 2026)

I used several AI tools during this period: [ChatGPT, Claude, ...]. The original chats are no longer available, so I cannot provide the exact prompts. This is a summary written from memory, using my notebook and GitHub commits as a guide.

Period	Work	What I used AI for
25-26 Nov	Data inspection	Help with code to check postcodes, dates, duplicates and fines
25-26 Nov	Bronze layer	Help with code to save the raw data with source and batch information
26 Nov - 9 Dec	Silver layer	Help with code to standardise classifications, dates and costs, and to remove duplicates
12 Dec	Gold layer	Help with code to build the five Gold tables
12 Dec	Tests	Help with test code and the wording of the test log
14 Dec	Q3 dashboard	Review of the overdue and fines dashboard (Claude)

I checked the results by running the notebook and comparing the row counts and totals between layers. [Keep only if true.]

Limitation: because these chats were not saved, this part of the log is incomplete. From 28 December 2026 I kept a full record of my prompts.
