# Human verification workbook

**Purpose.** This is the student's own check of the final package against the original sources. Claude prepared the entries and the source locations; **only the student's recorded results count as human verification.** A row is not human-verified until the student records a result in it.

**Frozen package.** Final documents at commit 99b8a8f. PDFs are in `exports/`, at 11 pt. PDF page numbers are the physical page shown in a PDF viewer.

**How to record a result.** For each row, tick one box and add a note if needed, or tell Claude the result and it will record exactly what you report.
- ☐ **Matches**: you saw the supporting passage yourself.
- ☐ **Does not match**: describe the difference.
- ☐ **Could not check**: say why.

**How to open a repository source file at a line.** In VS Code, open the file, press Ctrl+G (Cmd+G on Mac) and type the line number.

| Round | Scope | Status |
|---|---|---|
| 1 | Financial figures and calculations | 11 of 13 human-verified (R1-01 to R1-06, R1-08 to R1-12); R1-07 prior range and R1-13 pending at the student's request |
| 2 | AI investments, NVIDIA partnership, TuneLab, supercomputer | Not started |
| 3 | Leadership, organizational transformation, executive quotations | Not started |
| 4 | Scientific evidence, drug-discovery economics, regulatory claims | Not started |
| 5 | Source independence, bias, missing evidence, strategic interpretations | Not started |
| 6 | Previously identified AI errors and their corrections | Not started |

---

## Round 1: Financial figures and calculations

**Why this round matters.** The case's tension rests on two financial facts:
- Lilly could afford a large AI bet: about $11 billion a year in R&D.
- Its growth was concentrated in one molecule. Mounjaro and Zepbound are both tirzepatide, and together they made up more than half of quarterly revenue.

If either figure were wrong, the strategic question "what sustains growth beyond the current franchise?" would lose its footing.

**Sources for this round.**

| ID | Document | Where to read it | Limitation |
|---|---|---|---|
| A12 | Eli Lilly and Company, Form 10-K for fiscal 2024, filed Feb. 19, 2025 | https://www.sec.gov/Archives/edgar/data/59478/000005947825000067/lly-20241231.htm | **The full text is not in the repository.** `sources/financial/2025-02-19_Lilly_10-K-FY2024_NOTES.md` records figures read from SEC structured (XBRL) data by an AI tool. That file is an AI-prepared record, not the source. To check A12 yourself, open the SEC link in a browser and search the page (Ctrl/Cmd+F) for "CONSOLIDATED STATEMENTS OF OPERATIONS" (Item 8). If you cannot open it, mark the row "Could not check". |
| Q3 | Eli Lilly and Company, "Lilly reports third-quarter 2025 financial results, highlights R&D pipeline momentum and raises 2025 guidance," Oct. 30, 2025 (8-K Exhibit 99.1) | Full text in the repository: `sources/financial/2025-10-30_Lilly_Q3-2025-results_release.txt`, a syndicated PR Newswire copy. Original: https://investor.lilly.com/news-releases/news-release-details/lilly-reports-third-quarter-2025-financial-results-highlights-rd | Line numbers below refer to the repository file. Table layout was flattened in conversion, so each number appears on its own line. |

### R1-01 · 2024 revenue
- **Document wording**: "In 2024 it reported revenue of $45.04 billion" (Main Case §2, PDF p. 1). Also "Revenue, 2024 | $45,042.7 million (2023: $34,124.1 million)" (Additional Sources §5.1, PDF p. 4).
- **Source**: A12 10-K, Consolidated Statements of Operations, "Revenue" row.
- **Expected source figure**: 45,042.7 for 2024 and 34,124.1 for 2023, in $ millions.
- **Calculation**: $45,042.7 million rounds to $45.04 billion.
- **Qualification**: these are audited company figures; the source is labelled COMPANY.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches. The student opened the original 10-K on SEC.gov, Item 8, Consolidated Statements of Operations, and confirmed revenue of 45,042.7 (2024) and 34,124.1 (2023). Evidence: `research/human-verification-evidence/R1_10-K-FY2024_Item8-consolidated-statements-of-operations.png` (student's screenshot of the SEC.gov filing).

### R1-02 · 2024 net income
- **Document wording**: "net income of $10.59 billion" (Main Case §2, p. 1). Also "$10,590.0 million" (Additional Sources §5.1, p. 4).
- **Source**: A12 10-K, Consolidated Statements of Operations, "Net income".
- **Expected source figure**: 10,590.0.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches. 2024 net income of 10,590.0 confirmed in Item 8. Evidence: `research/human-verification-evidence/R1_10-K-FY2024_Item8-consolidated-statements-of-operations.png` (student's screenshot of the SEC.gov filing).

### R1-03 · 2024 R&D expense
- **Document wording**: "research and development expense of $10.99 billion, excluding acquired in-process R&D" (Main Case §2, p. 1). Also "$10,990.6 million (2023: $9,313.4 million)" (Additional Sources §5.1, p. 4).
- **Source**: A12 10-K, Consolidated Statements of Operations. "Research and development" is a separate line from "Acquired in-process research and development".
- **Expected source figure**: 10,990.6 for 2024 and 9,313.4 for 2023.
- **Qualification**: the separate acquired-IPR&D line is why the case says "excluding". An earlier AI draft wrongly said R&D was a single line; that is error E31. The acquired-IPR&D amount itself was **not verified** and is not used in the case.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches. R&D of 10,990.6 (2024) and 9,313.4 (2023) confirmed, and "Acquired in-process research and development" confirmed as a separate line. The student's screenshots show acquired IPR&D of 3,280.4 (2024); the case does not use that figure. Evidence: `research/human-verification-evidence/R1_10-K-FY2024_Item8-consolidated-statements-of-operations.png` (student's screenshot of the SEC.gov filing); also `R1_10-K-FY2024_MDA-gross-margin-costs-expenses.png` (MD&A table).

### R1-04 · Calculation: R&D as a share of revenue, 2024
- **Document wording**: "R&D was about 24.4% of revenue (author's calculation)" (Main Case §2, p. 1).
- **Calculation**: 10,990.6 ÷ 45,042.7 = 0.2440, or **24.4%**. Recomputed by script, and correct if R1-01 and R1-03 match.
- **Qualification**: this excludes acquired IPR&D. Including it would give a higher share.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Recomputed independently: 24.4% after rounding.

### R1-05 · Q3 2025 revenue and growth
- **Document wording**: "In the third quarter of 2025, revenue rose 54% to $17.60 billion" (Main Case §2, p. 1). Also "$17,600.8 million, +54% year on year" (Additional Sources §5.1, p. 4).
- **Source**: Q3 release, line 7: "Revenue in Q3 2025 increased 54% to $17.60 billion driven by volume growth from Mounjaro and Zepbound." The table at lines 30–41 shows Revenue $17,600.8 (2025), $11,439.1 (2024), 54%.
- **Calculation**: 17,600.8 ÷ 11,439.1 − 1 = 53.9%, which Lilly reports as 54%.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches. Quarterly revenue of $17.60 billion, up 54%, confirmed in Lilly's original release on investor.lilly.com (the student's check, not the repository copy). Evidence: `research/human-verification-evidence/R1_Q3-2025_selected-revenue-highlights-table.png` (Total Revenue 17,600.8 vs 11,439.1, 54%).

### R1-06 · Q3 2025 R&D expense
- **Document wording**: "R&D expense rose 27% to $3.47 billion" (Main Case §2, p. 1). Also "$3,465.7 million, +27%; 19.7% of revenue" (Additional Sources §5.1, p. 4).
- **Source**: Q3 release, line 124: "In Q3 2025, research and development expenses increased 27% to $3.47 billion, or 19.7% of revenue". The table at lines 748–751 shows Research and development 3,465.7 vs 2,734.1, 27%.
- **Calculation**: 3,465.7 ÷ 17,600.8 = 19.69%, or 19.7%. 3,465.7 ÷ 2,734.1 − 1 = 26.8%, which Lilly reports as 27%.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches. R&D of $3.47 billion, up 27%, 19.7% of revenue, confirmed in Lilly's original release on investor.lilly.com (the student's check, not the repository copy). Evidence: `research/human-verification-evidence/R1_Q3-2025_RD-expense-19.7pct.png`.

### R1-07 · Full-year 2025 revenue guidance
- **Document wording**: "Lilly raised its full-year revenue guidance to $63.0–63.5 billion" (Main Case §2, p. 1). Also "$63.0–63.5 billion, raised from $60.0–62.0 billion" (Additional Sources §5.1, p. 5).
- **Source**: Q3 release, line 9: "Increased our 2025 full-year revenue guidance to be in the range of $63.0 billion to $63.5 billion". Line 477 gives the prior guidance, "$60.0 to $62.0 billion", and line 478 the new range.
- **Qualification**: guidance is a FORECAST, not a result. The Additional Sources table labels it that way.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14, partial)**: ☑ The increased guidance of $63.0 billion to $63.5 billion is confirmed. Evidence: `research/human-verification-evidence/R1_Q3-2025_full-year-guidance.png` and `research/human-verification-evidence/R1_Q3-2025_highlights-guidance-and-Ricks-quote.png`. The student's message was cut off at this item. **PENDING at the student's request: the prior range of $60.0–62.0 billion, which appears only in Additional Sources §5.1.**

### R1-08 · Ricks quotation on growth
- **Document wording**: Ricks attributed the growth to "continued demand for our incretin portfolio." (Main Case §2, p. 1).
- **Source**: Q3 release, line 14: "Lilly delivered another strong quarter, with 54% revenue growth year-over-year driven by continued demand for our incretin portfolio," said David A. Ricks, Lilly chair and CEO.
- **Qualification**: this is a quotation from a company press release, so it is the company's own framing.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches exactly in Lilly's original Q3 release. Evidence: `research/human-verification-evidence/R1_Q3-2025_highlights-guidance-and-Ricks-quote.png`.

### R1-09 · Mounjaro description
- **Document wording**: "Mounjaro, which Lilly describes as "a GIP/GLP-1 dual receptor agonist,"" (Main Case §2, p. 1).
- **Source**: Q3 release, line 407: "Lilly's Mounjaro (tirzepatide), a GIP/GLP-1 dual receptor agonist, …"
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches exactly. Evidence: `research/human-verification-evidence/R1_Q3-2025_Mounjaro-GIP-GLP-1-description.png`.

### R1-10 · Mounjaro Q3 revenue
- **Document wording**: Mounjaro "rose 109% to $6.52 billion" (Main Case §2, p. 1).
- **Source**: Q3 release, line 391: "worldwide Mounjaro revenue increased 109% to $6.52 billion". The table at line 275 shows Mounjaro $6,515.1 vs $3,112.7, 109%.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches: worldwide Mounjaro revenue of $6,515.1 million, up 109%. Evidence: `research/human-verification-evidence/R1_Q3-2025_selected-revenue-highlights-table.png`.

### R1-11 · Zepbound Q3 revenue
- **Document wording**: Zepbound rose "185% to $3.59 billion" (Main Case §2, p. 1).
- **Source**: the Q3 release's Selected Products table, Zepbound row (around line 292): 3,588.1 vs 1,257.8, 185%. This is **worldwide** revenue.
- **Watch for this**: the narrative at line 392 gives **U.S.-only** Zepbound revenue, "increased 184% to $3.57 billion". The case uses the worldwide table figure, which is consistent with the worldwide Mounjaro figure and total revenue. Confirm you are comparing like with like.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ Matches: **worldwide** Zepbound revenue of $3,588.1 million, up 185%. Evidence: `research/human-verification-evidence/R1_Q3-2025_selected-revenue-highlights-table.png`.

### R1-12 · Calculation: tirzepatide share of Q3 revenue
- **Document wording**: "together they made up 57.4% of the quarter's revenue (author's calculation)" (Main Case §2, p. 1, continuing to p. 2).
- **Calculation**: (6,515.1 + 3,588.1) ÷ 17,600.8 = 10,103.2 ÷ 17,600.8 = **57.4%**.
- **Qualification**: this is the author's arithmetic, not a Lilly-reported figure. The same number appears in the two-page report §1.
- **Result (HUMAN-VERIFIED by the student, 2026-12-14)**: ☑ The student recalculated the combined share and confirmed 57.4%.

### R1-13 · AI spending not disclosed
- **Document wording**: "Neither measures Lilly's own AI spending, which its third-quarter results do not break out of research and development [Q3]" (Main Case §2, p. 2). Also "AI spending | Not found in the filings reviewed" (Additional Sources §5.1, p. 5).
- **How to check**: search the Q3 release file for "AI" and "artificial intelligence". The only matches are:
  - two announcement titles, at lines 416 and 422;
  - the forward-looking-statements risk list, at line 602.
- **What to look for**: no AI cost line in the income statement table (lines 616 onward).
- **Qualification**: this is an absence claim. It means "not found in the sources reviewed", not that no such spending exists. The 10-K was read only in part, so absence there is not established.
- **Result**: ⏳ PENDING at the student's request: the full-release search for AI mentions is not yet done. A screenshot shows one "artificial intelligence" match, in the forward-looking risk list (`research/human-verification-evidence/R1_Q3-2025_forward-looking-AI-risk-mention.png`). The student has not yet reported a full count.

**Round 1 summary.** To be completed after the student records results.
