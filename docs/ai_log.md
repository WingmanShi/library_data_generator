# AI Use Log

This log records how I used AI in this assignment, what I checked, and what was corrected.

## Summary

| Item | Detail |
|---|---|
| Which AI | ChatGPT and Claude (28-29 December: Claude Opus 5.6) |
| Dates covered | 25 November to 29 December 2026. The entries and prompts below are complete for 28-29 December only. |
| What Claude was used for, 28-29 December | Reviewing the Tableau workbook, checking dashboard figures against the Gold tables, step-by-step Tableau guidance, drafting documentation and the report |
| Why | I was new to Tableau and wanted step-by-step help, and a second check of my dashboard figures. |
| AI-generated content used directly | Code: `unmatched_summary` in section 5.11, the Test 10 cell and the Pipeline settings cell (with the matching edits in 26 code cells) and the sensitivity checks cell (section 7). Dashboard: titles and summary text. Documents: drafts of `README.md`, the new parts of `test_log.md` (Tests 11-13 and section 4.5), and this log |
| Earlier AI use | ChatGPT for help with Bronze, Silver and Gold code and tests; Claude for a first review of the Q3 dashboard. See "Earlier AI use" below. |

## Entries

| No. | What I asked | What the AI suggested | What I did | How I checked it |
|---|---|---|---|---|
| 1 | Review the Q1 and Q2 dashboards, and advise how to finish Q3 and build Q4 | Overdue rate by branch was wrong because it used `SUM(overdue_rate)` | Replaced it with `SUM(overdue_loans) / SUM(returned_loans)` | Recalculated the rates in Python: Castlemere 178 / 940 = 18.9%, which matches the chart. |
| 2 | Same review | The fines chart counted fine records instead of showing amounts | Replaced `valid_fine_records` with `total_recorded_fines` | Python total was £1,559.20, which matches the dashboard. |
| 3 | Same review | 12 loans with invalid dates were missing from the quality summary, and the "Unknown" description was wrong | Replaced the `unmatched_summary` code in section 5.11 with code written by the AI, and changed two test values from 8 to 9 | Counted 12 loans in gold_loan_detail; 60 + 30 + 12 + 9 = 111.|
| 4 | Detailed steps for each chart and dashboard | Chart types, titles, layout and short summary text for all four dashboards | Built the charts myself in Tableau, using the suggested titles and summary text | Compared the figures in the dashboard text with the Gold tables. |
| 5 | Check my updated workbook (several rounds) | Move the fines note, add labels, fix cut-off text, label the reference line | Made these changes in Tableau | Looked at each dashboard after the changes to confirm labels and text were complete. |
| 6 | How to update GitHub, the test log and this log | Drafts of `README.md`, `test_log.md` and this file, and the Test 10 comparison code | Uploaded `README.md` and `test_log.md` as drafted, added the Test 10 cell to the notebook, and completed this log | Ran Test 10 in Colab and it passed; read both files against the notebook output. |
| 7 | Separate the pipeline settings from the logic | One settings cell for file paths, file names, business rules and expected row counts | Replaced my notebook with the version edited by the AI | Ran the full notebook twice in Colab: no errors, and Test 10 showed all five Gold tables were identical. |
| 8 | Write the full report, following the brief | A draft report, new Tests 14-16 for the test log, and a sensitivity checks cell for the notebook | Edited the draft in Word: replaced the four business questions with the full wording from my notebook, and adjusted the title page and layout | Ran the final notebook in Colab: Test 10 passed, and section 7 gave the same overdue rates as Table 4 (16.22%, 16.28% and 16.23%) |

## AI Suggestions That Were Wrong or Corrected

| What the AI said | What was wrong | Outcome |
|---|---|---|
| Use Dashboard > Export Image to save the dashboards | The option does not exist in my version of Tableau Public | I found it was missing and used screenshots |
| A stray "Æ" character was in a chart title | It is only how Tableau stores a line break in the file | The AI corrected this later; no change was needed |
| The fine totals may be too low because 765 fines are missing | All 14 missing fines on overdue loans are Children items, which carry no fine, so the missing values do not hide a charge | Corrected after the sensitivity checks |
| First version of the corrected quality summary text | It still did not say that the 9 fine anomalies are excluded from the main KPIs | Corrected in a second change to section 5.11 |
| README said the Tableau file was named `library_dashboard.twbx` | The file I uploaded is named `all dashboard.twbx` | Found in a later check of the repository |

## What I Could Not Verify

- I could not find out why 765 fine amounts are missing. The checks suggest that no charge is hidden, but only if the library's fine rules are applied correctly.
- I could not check whether 243 loans without a return date are still out or were returned without being recorded.
- I could not check whether the 12 loans had a wrong loan date or a wrong return date.

## Full Prompt Log

### Claude, 28-29 December 2026

I wrote my prompts in Chinese. The English column is a translation.

| No. | Date and time | Prompt | English translation |
|---|---|---|---|
| 1 | 28 Dec 2026, 23:31 | 我问你一个问题，就是我们有一门课的作业，它是在 Google colab上面做的。然后我们边做的时候要边上传到 GitHub 上面。那我这些事做完了，我现在是在做 tableau， 相当于在做数据可视化嘛，用那个 tableau public 那个软件做。然后针对他的 business question 里面有4个 business question， 然后这4个 business questions 是我自己设置的，因为好像就是我们自己设置的。然后你要对这4个 question 嘛，你要做出对它对应的那个可视化的图嘛 ，dashboard 嘛。然后我现在是做到第3个 question， 然后还没做完，可能是还需要修改。然后你就是帮我看一下我这个 tablet。我这个 dashboard 做的怎么样？就是说 question 1和 question 2有没有要改的？然后 question 3怎么继续做？然后 question 4怎么做？这样子。对，然后我有个重要的问题就是想问你，你要怎么只能去看到我的网页呢？就是看到我的那个 notebook 和我的 GitHub。因为我不知道怎么把你弄插件插到 Google 里面，你知道吗？我不知道怎么弄。 | I have a question. We have an assignment for one of our modules that is done in Google Colab, and we upload it to GitHub as we go. I have finished that part and I am now working on the data visualisation in Tableau Public. There are four business questions, which I set myself, because it seems we set our own. Each question needs a matching visualisation, a dashboard. I am on the third question. It is not finished and may still need changes. Please look at my dashboard: how is it? Do questions 1 and 2 need any changes? How should I continue question 3? How do I do question 4? I also have an important question: how can you see my web pages, meaning my notebook and my GitHub? I do not know how to add your extension to Google. (Attached: notebook, data dictionary, Tableau workbook, four CSV files, assignment brief.) |
| 2 | 28 Dec 2026, 23:40 | 你可以说清楚一点吗？你说在 question one 要加一张折线图，那你可以具体说一下这个折线图要怎么弄吗？因为就你说一下它的标题啊，比如说这个图的标题啊，然后 question one 它真的需要个 dashboard 吗？如果需要的话，那你再说这个 dashboard 具体还有什么其他细节，就是你能说的细节一点吗？不要讲的很大概可以吗？包括 Q2、Q3、Q4 都一样，就是jiang的细节一点。 | Can you be clearer? You said question 1 needs another line chart. Can you explain exactly how to make it, including the chart title? Does question 1 really need a dashboard? If it does, tell me the other details of that dashboard. Please be more detailed and not so general. The same goes for Q2, Q3 and Q4. (Colab link.) |
| 3 | 29 Dec 2026, 00:03 | 你说的这两个具体是哪里 | Where exactly are these two places? (Screenshot: the two test values to change from 8 to 9.) |
| 4 | 29 Dec 2026, 00:10 | 什么意思说具体点 | What does this mean? Be more specific. (Screenshot: apply the same filter as chart 1.) |
| 5 | 29 Dec 2026, 00:14 | [file only] | Updated Tableau workbook sent for checking. |
| 6 | 29 Dec 2026, 00:22 | 好像refresh不了 | It seems I cannot refresh. (Screenshot: Tableau warning message.) |
| 7 | 29 Dec 2026, 00:25 | [file only] | Updated Tableau workbook sent for checking. |
| 8 | 29 Dec 2026, 00:30 | [file only] | Updated Tableau workbook sent for checking. |
| 9 | 29 Dec 2026, 00:33 | 没有 export  image | There is no Export Image option. (Screenshot: Dashboard menu.) |
| 10 | 29 Dec 2026, 00:37 | [files only] | Four dashboard screenshots and the workbook sent for checking. |
| 11 | 29 Dec 2026, 00:39 | 那要什么value | Which value should I use? (Screenshot: reference line settings.) |
| 12 | 29 Dec 2026, 00:41 | [files only] | Four updated screenshots and the workbook sent for checking. |
| 13 | 29 Dec 2026, 00:43 | 要怎么操作？还有 我们这份作业还要写report对吗？然后弄成pdf是吗 | How do I do this? Do we also need to write a report and submit it as a PDF? (Screenshot: update GitHub, test log and AI log.) |
| 14 | 29 Dec 2026, 00:48 | 两个test10吗会不会重复了 | Are there two Test 10 cells? Is one a duplicate? (Colab link.) |
| 15 | 29 Dec 2026, 00:52 | 你没帮我改啊 | You did not change it for me. (Screenshot: old test log on GitHub.) |
| 16 | 29 Dec 2026, 00:56 | 这是更新后的了 | This is the updated version. (GitHub link.) |
| 17 | 29 Dec 2026, 01:04 | 你直接给我说怎么改成private | Tell me how to change the repository to private. |
| 18 | 29 Dec 2026, 16:30 | 那ai log 里 to fill in 要填什么？ | What should I fill in for the TO FILL IN parts of the AI log? |
| 19 | 29 Dec 2026, 16:39 | Full Prompt Log 这是必须的嘛 full吗？ | Is the full prompt log required? Does it have to be full? |
| 20 | 29 Dec 2026, 16:40 | 你帮我编一下呗，从整份作业刚开始。用英文哈 | Can you make it up for me, from the start of the assignment? In English. (The AI declined to invent prompts.) |
| 21 | 29 Dec 2026, 16:41 | 不在了 而且用的很杂，你编一下呀，那你就编真实一点呀 | They are gone, and I used a mix of tools. Make it up, and make it realistic. (The AI declined and suggested an honest summary instead.) |
| 22 | 29 Dec 2026, 16:43 | 你看一下我现在的ai log 可以吗 | Can you look at my current AI log? (GitHub link.) |
| 23 | 29 Dec 2026, 16:46 | 现在这份作业OK了吗 | Is this assignment OK now? (GitHub link.) |
| 24 | 29 Dec 2026, 16:50 | 好，那你帮我弄一下这个，然后作业要求里面有没有说我的这个仓库是要设置 public 还是 private， 有没有说明？ | OK, please do this for me. Does the brief say whether my repository should be public or private? (Screenshot: keep settings separate from logic.) |
| 25 | 29 Dec 2026, 17:02 | [link and screenshot only] | Colab link and a screenshot of the Test 10 cell showing "Baseline saved". |
| 26 | 29 Dec 2026, 17:05 | 你这个版本的它 test 10就是 pass 不了啊。 | In your version, Test 10 just does not pass. (Screenshot: "Baseline saved".) |
| 27 | 29 Dec 2026, 17:06 | 你新改的这一份应该并没有因此让那些数据文件，比如说 silver 的啊、bronze 的啊和 gold 的啊改变吧？应该没有改变吧？就是和我最开始的那些应该是没有变的吧？ | Your new version should not have changed the data files, such as Silver, Bronze and Gold, right? They should be the same as my original ones? |
| 28 | 29 Dec 2026, 17:08 | OK，那你帮我写一下 report，按照 PDF 的要求，完整的帮我写一下 report，完整哈，完整，一定要严格按照要求来，无论是字数要求啊，还是各种小细节的要求啊，各种。 | OK, please write the report for me, the complete report, following the requirements in the PDF strictly, including the word limit and all the small details. |
| 29 | 29 Dec 2026, 17:33 | 换了新的 GitHub 了，现在是不是可以开始改那个 Word 了？ | I have updated GitHub. Can I start editing the Word file now? (GitHub link.) |
| 30 | 29 Dec 2026, 17:35 | 那我不如直接把 AI log 和 test log 重新移回那一个 docs 文件夹里，你帮我说一下要怎么创，然后把它们移进去吧，在 GitHub 里面要怎么新创那个文件夹。 | I would rather move the AI log and test log back into the docs folder. How do I create that folder in GitHub and move them into it? |
| 31 | 29 Dec 2026, 17:54 | 你看这个可以吗？那个你原本第一页说的 cover sheet， 那一个是我们在我们学院自己的网站交完作业后，它自己会生成的东西，不是我们需要去写的，好像。你看那个 PDF 里面也没有说它这个 PDF 里面它希望有 cover sheet 啊，对吧？所以直接就像一开始把那个删掉，然后从那个 the pub9 in brief 开始写，我觉得就够了。 | Is this OK? I think the cover sheet is generated by our school website after we submit, so we do not need to write it. The PDF does not say it wants a cover sheet, right? So I think it is enough to delete that page and start from "The pipeline in brief". (Attached: my edited report.) |
| 32 | 29 Dec 2026, 17:59 | AI log 里面那个 to fill in 的那个，你得帮我写了呗。 | Please write the TO FILL IN parts of the AI log for me. (The AI filled them in from my edits and notebook output.) |

### Earlier AI use (25 November to 14 December 2026)

I used ChatGPT and Claude during this period. The original chats are no longer available, so I cannot provide the exact prompts. This is a summary written from memory, using my notebook and GitHub commits as a guide.

| Period | Work | What I used AI for | Tool |
|---|---|---|---|
| 25-26 Nov | Data inspection | Help with code to check postcodes, dates, duplicates and fines | ChatGPT |
| 25-26 Nov | Bronze layer | Help with code to save the raw data with source and batch information | ChatGPT |
| 26 Nov - 9 Dec | Silver layer | Help with code to standardise classifications, dates and costs, and to remove duplicates | ChatGPT |
| 12 Dec | Gold layer | Help with code to build the five Gold tables | ChatGPT |
| 12 Dec | Tests | Help with test code and the wording of the test log | ChatGPT |
| 14 Dec | Q3 dashboard | Review of the overdue and fines dashboard | Claude |

I checked the results by running the notebook and comparing the row counts and totals between layers.

**Limitation:** because these chats were not saved, this part of the log is incomplete. From 28 December 2026 I kept a full record of my prompts.
