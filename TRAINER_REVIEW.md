*Posted by Trainer (AI Accelerator Hub — Vishal Yagna, via automated review) on 2026-12-22 (IST).*

**Final Verdict: PASS — 97 / 100 (97%)** *(Suggested pass mark: 40%. Integrity check: CLEAR — unique submission; brief 2-question live trainer viva recommended on Q24–Q32.)*

---

# SQL Assessment Review — Srinivas Macharla (`smacherla-git`)

- **Repository:** https://github.com/smacherla-git/hello-world (branch: `master`)
- **Primary File Reviewed:** `output/AIAH_SQL_Assessment_Student_Paper_v4_1.docx` (`36,525 B`, SHA-256 `d6c85af71f9389cf97553d636b2d89f5c21066b5fc3d57883c17aca66ef6fe6f`)
- **Assessment Spec & Key:** AI Accelerator Hub – SQL Assessment **v4.1** (32 questions, 100 marks) — official trainer key (`AIAH_SQL_Assessment_Answer_Key_TRAINER_ONLY_v4_1.docx`) + official sample data (`AIAH_SQL_Sample_Data_v4_1_SQLite.sql`)
- **Engine Declared & Used:** `MySQL 8.0` (cover sheet filled: `Name: Srinivas Macharla`, `Date: 21-12-2026`, `Engine used: MySQL 8.0`; `Batch` left blank)
- **Reviewed On:** 2026-12-22 (IST) via read-only GitHub API + live execution in **SQLite 3.37.0** (`PRAGMA foreign_keys = ON`) + MySQL 8.0 inspection & SQLite custom-UDF simulation

## Score Summary

| Section | Marks Awarded | Max Marks | Notes |
| --- | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 9 | 9 | All 5 MCQs correct; Q6 DDL passes all 5 constraint checks |
| Section B — Core SQL (Q7–Q25) | 39 | 42 | Lost 1 mark each on Q12 (`withTimes` alias), Q16(b) (`Lead_ID desc`), Q17 (no `ORDER BY`) |
| Section C — Big Analytics (Q26–Q32) | 49 | 49 | All 7 complex analytics queries pass row-for-row (2 live SQLite, 5 MySQL-8.0 UDF sim) |
| **Total** | **97** | **100** | **97% — PASS** *(brief trainer viva recommended on Q24–Q32)* |

**One-Line Feedback:** Strongest verified MySQL 8.0 submission (97/100) with perfect Section A and Section C; fix the `withTimes` alias typo in Q12, `Lead_ID DESC` sort direction in Q16(b), missing `ORDER BY Customer_Name` in Q17, and prefer single quotes + `100.0 *` for cross-engine portability.

## Section-by-Section Review

- **Section A — Foundations (9/9):** Perfect score. All 5 concept MCQs (Q1–Q5) are correct, and Q6 creates `Branches` before `Staff` with valid `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `DEFAULT "Hyderabad"`, and `FOREIGN KEY` constraints (all verified live with `PRAGMA foreign_keys = ON`). Tip: use single quotes `'Hyderabad'` for standard SQL portability.
- **Section B — Core SQL (39/42):** Strong command of filtering, aggregates, joins, subqueries, `EXISTS`, correlated subqueries, `UNION`, `CASE`, window functions (including named `WINDOW w`), and MySQL string/date functions. Lost 3 marks to small precision slips: Q12 aliased `COUNT(*)` as `withTimes` instead of `Times`; Q16(b) sorted by `Lead_ID DESC` instead of ascending `Lead_ID`; Q17 omitted `ORDER BY Customer_Name`.
- **Section C — Big Analytics (49/49):** All 7 multi-step business analytics queries (Q26–Q32) match the official v4.1 output row-for-row and column-for-column, properly handling `LAG`, `ROW_NUMBER` tie-breakers, `LEFT JOIN` filter placement, `NOT EXISTS` anti-joins, per-customer cohort deduplication, and multi-window share/rank/running-total calculations. Tip: write `100.0 * ...` (Setup Note 7) so percentage division stays portable outside MySQL.

## Integrity & Provenance Check

- **Status:** **CLEAR — Unique submission** (no duplicate file detected across the cohort; SHA-256 `d6c85af71f9389cf...` is unique).
- **Document Provenance:** `.docx` metadata shows direct editing in the official v4.1 student paper template using `LibreOffice/26.8.3.1` on Windows (`revision: 39`, `TotalTime: 898 min`, last modified `2026-12-21 11:51 IST`), student Name/Date/Engine filled, `0` non-breaking spaces, `0` curly quotes.
- **Trainer Viva Advisory:** Queries Q6–Q23 use compact hand-typed lowercase SQL with double-quoted strings, whereas Q24–Q32 switch abruptly to column-aligned UPPERCASE SQL with single-quoted strings and zero errors. Consistent with batch policy, this submission is graded **PASS (97/100)** with a quick 2-question live trainer walkthrough recommended on Q24–Q32 to confirm independent mastery.

## Ranked Technical Findings (Most Severe First)

1. **[Medium] Q16(b) — Reversed tie-break sort order `Lead_ID DESC` instead of ascending (`output/AIAH_SQL_Assessment_Student_Paper_v4_1.docx`, Q16)**
   - **What goes wrong:** Prompt specifies `Sort by Customer_Name, then Lead_ID.` Query writes `order by Customer_Name, Lead_ID desc;`.
   - **Concrete failure scenario:** Verified via MySQL 8.0 inspection + SQLite UDF simulation -> all 15 rows are present, but the 5 unmatched leads (`Customer_Name IS NULL`) are returned in reverse order `8, 7, 6, 4, 2` instead of `2, 4, 6, 7, 8`.
2. **[Medium] Q17 — Missing `ORDER BY Customer_Name` (`output/AIAH_SQL_Assessment_Student_Paper_v4_1.docx`, Q17)**
   - **What goes wrong:** Prompt requires `Show Customer_Name once each, alphabetical.` Query omits `ORDER BY`.
   - **Concrete failure scenario:** Sample rows appear alphabetical only by coincidence of `Customer_ID` order. Live SQLite test inserting `Customer_ID = 11` (`'Ananya Rao'`, balance `500000`) returned `'Ananya Rao'` last instead of first.
3. **[Medium] Q12 — Wrong output column alias `withTimes` instead of `Times` (`output/AIAH_SQL_Assessment_Student_Paper_v4_1.docx`, Q12)**
   - **What goes wrong:** Prompt asks for `with Times (how many times)` and Instructions require exact column names. Query wrote `count(*) as withTimes`.
   - **Concrete failure scenario:** Live SQLite execution returned column headers `['Lead_Name', 'City', 'withTimes']` instead of `['Lead_Name', 'City', 'Times']`.
4. **[Low / Advisory — No marks deducted] Cross-engine SQL portability tips**
   - **Q6–Q8, Q13–Q14, Q18, Q20(a):** Used double quotes for string literals (`"Hyderabad"`, `"Business"`, `"Success"`, `"UPI"`, `"Failed"`). Valid in default MySQL 8.0, but fails under `ANSI_QUOTES` or in PostgreSQL; prefer single quotes (`'...'`).
   - **Q22:** Lowercase aliases `row_no`, `rnk`, `dense_rnk` (prompt specifies `Row_No`, `Rnk`, `Dense_Rnk`; no mark deducted per cohort rubric).
   - **Q26, Q31, Q32:** Used `... / ... * 100` instead of `100.0 * ...` (Setup Note 7). Valid in MySQL 8.0 (decimal division), but truncates to integer `0` in SQLite/PostgreSQL.

## Question-by-Question Verification (All 32 Questions)

| Q# | Marks | Status | Verification Method | One-Line Feedback |
| --- | ---: | --- | --- | --- |
| Q1 | 1 / 1 | ✅ Met | Reasoned vs v4.1 key | Correct (`C. Predictive: what may happen`). |
| Q2 | 1 / 1 | ✅ Met | Reasoned vs v4.1 key | Correct (`A. Clean`). |
| Q3 | 1 / 1 | ✅ Met | Reasoned vs v4.1 key | Correct (`C. JSON`). |
| Q4 | 1 / 1 | ✅ Met | Reasoned vs v4.1 key | Correct (`B` — INSERT rejected with foreign-key error). |
| Q5 | 1 / 1 | ✅ Met | Reasoned vs v4.1 key | Correct (`D` — junction table `Enrolments`). |
| Q6 | 4 / 4 | ✅ Met | SQLite 3.37.0 DDL (`FK=ON`) | Parent-before-child order, PKs, `NOT NULL`, `UNIQUE`, `DEFAULT "Hyderabad"`, and FK all passed live DDL tests (tip: use single quotes `'Hyderabad'`). |
| Q7 | 1 / 1 | ✅ Met | SQLite 3.37.0 live | Exact 2 rows (`Hyderabad`, `Mumbai`) and column `City`. |
| Q8 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact 3 rows (`Chitra Nair`, `Esha Verma`, `Farhan Ali`) sorted by `Customer_Name`. |
| Q9 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact 3 rows (`15`, `31`, `18`), exact columns and descending order. |
| Q10 | 1 / 1 | ✅ Met | SQLite 3.37.0 live | Exact 3 rows (`3`, `6`, `8`) using `IS NULL`. |
| Q11 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact values `(10, 7, 4)` and exact column names (`All_Rows`, `With_Email`, `Cities`). |
| Q12 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 live | Exact duplicate row `('Kiran Patel', 'Pune', 2)`, but column alias is `withTimes` instead of `Times`. |
| Q13 | 3 / 3 | ✅ Met | SQLite 3.37.0 live | Exact 3 rows (`NetBanking`, `UPI`, `Card`), `HAVING COUNT(*) >= 5`, `ORDER BY Total DESC`. |
| Q14 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Clean 3-table join; exact 10 rows sorted by `Transaction_ID`. |
| Q15 | 3 / 3 | ✅ Met | SQLite 3.37.0 live | Exact 10 rows including `Jai Mehta (0, 0)` with `LEFT JOIN`, `COALESCE`, and `GROUP BY c.Customer_ID, c.Customer_Name`. |
| Q16 | 2 / 3 | ⚠️ Partial | (a) SQLite live; (b) MySQL 8.0 inspection + UDF sim | Part (a) exact 8 rows (1/1); Part (b) exact 15 rows via `LEFT JOIN UNION RIGHT JOIN`, but `ORDER BY Customer_Name, Lead_ID desc` reverses unmatched leads (1/2). |
| Q17 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 live + edge test | Subquery logic and uniqueness right (4 rows), but omits `ORDER BY Customer_Name` (fails alphabetical order on a new higher-ID customer). |
| Q18 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact 2 rows (`Bharat Kumar`, `Esha Verma`) using `EXISTS`. |
| Q19 | 3 / 3 | ✅ Met | SQLite 3.37.0 live | Exact 2 accounts (`101`, `103`) using correlated subquery. |
| Q20 | 2 / 2 | ✅ Met | SQLite 3.37.0 live + key | Part (a) exact 7 rows via `UNION` (1/1); Part (b) `9 rows` exact (1/1). |
| Q21 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact 12 rows with proper `>= 300000` and `>= 100000` boundaries. |
| Q22 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact 12 rows with `Account_ID` tie-breaker in `ROW_NUMBER()` (minor lowercase aliases `row_no`, `rnk`, `dense_rnk`). |
| Q23 | 2 / 2 | ✅ Met | SQLite 3.37.0 live | Exact 7 rows using named `WINDOW w AS (...)`, `LAG`, `LEAD`, and `Amount_Change`. |
| Q24 | 3 / 3 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid MySQL 8.0 (`LOWER`, `TRIM`, `SUBSTRING_INDEX`, `CHAR_LENGTH`, `CONCAT`, `REPLACE`); exact 4 rows and 6 columns in UDF sim. |
| Q25 | 3 / 3 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`, `YEAR`, `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_ADD`); matches official MySQL key; exact 3 rows in UDF sim. |
| Q26 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid 2-CTE `DATE_FORMAT` + `LAG` pipeline; MySQL decimal `/` yields exact 6 rows and `Change_Pct` (tip: use `100.0 *` for portability). |
| Q27 | 7 / 7 | ✅ Met | SQLite 3.37.0 live | Exact 5 rows using `ROW_NUMBER` partitioned by `City` with alphabetical tie-breaker. |
| Q28 | 8 / 8 | ✅ Met | SQLite 3.37.0 live | Exact 10 rows including `Inactive` customers via `LEFT JOIN`, `AVG(Total_Success) OVER ()`, and `RANK()`. |
| Q29 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid MySQL 8.0 (`DATEDIFF`) with `Transaction_ID DESC` same-day tie-breaker; exact 10 rows in UDF sim. |
| Q30 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid MySQL 8.0 (`DATE_FORMAT(MAX(...))` + `NOT EXISTS`); exact 3 quiet customers (`Farhan Ali`, `Chitra Nair`, `Esha Verma`). |
| Q31 | 6 / 6 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid per-customer CTE with MySQL `YEAR()` and `SUM(Txn_Count > 0)` boolean sum; exact 4 cohort rows without double-counting. |
| Q32 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL 8.0 inspection + SQLite UDF sim | Valid MySQL 8.0 `DATE_FORMAT` + window `Month_Share_Pct`, `RANK()`, and `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` running total; exact 20 rows. |

## Verification Scope

- **Checked live:** Q6 DDL + 19 SQLite-compatible queries (`Q7–Q16a, Q17–Q23, Q27, Q28`) executed in **SQLite 3.37.0** with `PRAGMA foreign_keys = ON` against official `AIAH_SQL_Sample_Data_v4_1_SQLite.sql`, plus an edge-case insert test on Q17.
- **Verified by MySQL 8.0 inspection + SQLite UDF simulation (not run on live MySQL 8.0):** Q16(b), Q24, Q25, Q26, Q29, Q30, Q31, Q32 (MySQL 8.0 is not installed on the review machine).

## Verdict

**PASS — 97 / 100** (unique submission, integrity clear; recommend a brief 2-question live trainer viva on Q24–Q32).
