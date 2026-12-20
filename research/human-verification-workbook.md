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
| 2 | AI investments, NVIDIA partnership, TuneLab, supercomputer | 19 of 32 confirmed by the student (R2-19 and R2-20 in Round 3); 10 pending; 3 optional audio checks not done |
| 3 | Leadership, organizational transformation, executive quotations | 21 of 23 confirmed by the student at group level (no screenshots), plus R2-19 and R2-20; R3-14 and R3-23 pending |
| 4 | Scientific evidence, drug-discovery economics, regulatory claims | AI-checked (26 source checks traced; R4-12 resolved); no per-check human result recorded |
| 5 | Source independence, bias, missing evidence, strategic interpretations | Not run as a human round; AI status in `final-verification-status.md` |
| 6 | Previously identified AI errors and their corrections | Not run as a human round; AI status in `final-verification-status.md` |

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

---

## Round 2: AI investments, the NVIDIA partnership, TuneLab and the supercomputer

**Why this round matters.** Almost everything here is a company describing its own plans. The case's discipline is to keep three things apart:
- what was **announced**: the lab, its "up to $1 billion", the supercomputer "is building";
- what is **claimed**: "over $1 billion" of data, "hundreds of thousands" of molecules, privacy without "exposing" data;
- what was **demonstrated**: nothing yet, publicly.

When you check a passage, look at the verb as well as the number. "Is building", "expected to begin" and "up to" are not "built", "began" and "spent". The biggest error the independent AI check found was here. An earlier draft said the supercomputer "had not been reported as operational", but NVIDIA's same-day release (B1) says the lab "follows the buildout" (error E32, fixed).

**How to work.** Each group below is one source. Open it once, run the searches, take the screenshots listed, then tell me your result for each check ID.
- Use the **original link** where it opens.
- If it does not open, use the repository copy and tell me you did, so I record which version you checked.
- Line numbers refer to the repository copy.
- "Search" means Ctrl/Cmd+F.
- Apostrophes in the sources are often curly (’). If a search fails, search a shorter phrase without the apostrophe.

### Group A: NVIDIA–Lilly joint release, January 12, 2026 [A5]

**Where to read it:**
- Original: https://nvidianews.nvidia.com/news/nvidia-and-lilly-announce-co-innovation-lab-to-reinvent-drug-discovery-in-the-age-of-ai
- Lilly's copy: https://investor.lilly.com/news-releases/news-release-details/nvidia-and-lilly-announce-co-innovation-ai-lab-reinvent-drug. This was blocked to automated retrieval and **never read by Claude**. If it opens for you, it is worth a screenshot (see R2-07).
- Repository copy: `sources/news/2026-01-12_NVIDIA-Lilly_co-innovation-lab-release.md`

**Screenshots to take:**
- the opening paragraph with "up to $1 billion";
- Ricks's quotation;
- the paragraph with "expected to begin in South San Francisco".

| ID | Case wording (document, section, PDF page) | Search the release for | Expected (line) | Result |
|---|---|---|---|---|
| R2-01 | "a first-of-its-kind AI co-innovation lab" … backed by up to $1 billion "in talent, infrastructure and compute over five years" (Main Case §1, p. 1); AS §4.3 quotation and §5.1 row (pp. 3, 5) | `first-of-its-kind`; `infrastructure and compute` | Lines 20–21: "The two companies will invest up to $1 billion in talent, infrastructure and compute over five years" | ☑ **Student confirmed** (2026-12-14): investment ceiling and five-year timeline. Screenshot evidence: `R2-A_NVIDIA-Lilly-release_headline-up-to-1B.png` (headline: "up to $1 Billion Over Five Years") |
| R2-02 | "continuous learning system" … "continuously inform and improve one another" (MC §1, p. 1) | `continuous learning` | Line 25 | ☑ **Student confirmed** (2026-12-14): proposed operating model. Screenshot evidence: `R2-A_NVIDIA-Lilly-release_continuous-learning-frontier-models-supercomputer.png` |
| R2-03 | "co-locate Lilly domain experts in biology, science and medicine with top AI model builders and engineers from NVIDIA" … "to support biologists and chemists" (MC §3, p. 2) | `co-locate`; `biologists and chemists` | Lines 22, 25 | ☑ **Student confirmed** (2026-12-14): proposed operating model. Screenshot evidence: `R2-A_NVIDIA-Lilly-release_co-locate-and-Ricks-quote.png` ("co-locate…"; "support biologists and chemists") |
| R2-04 | "next-generation foundation and frontier models for biology and chemistry" on BioNeMo; it "expands on Lilly's previously announced AI supercomputer" (MC §4, p. 3); "for biology and chemistry" (Supplement §3, p. 2) | `frontier models`; `previously announced` | Lines 26–27 | ☑ **Student confirmed** (2026-12-14): part of the partnership announcement. Screenshot evidence: `R2-A_NVIDIA-Lilly-release_continuous-learning-frontier-models-supercomputer.png` ("frontier models for biology and chemistry"; "expands on Lilly's previously announced AI supercomputer") |
| R2-05 | TuneLab would add NVIDIA's Clara models "as part of a future workflow offering"; partners would "explore opportunities" (MC §4, p. 3) | `future workflow`; `explore opportunities` | Lines 29, 32 | ☑ **Student confirmed** (2026-12-14): part of the partnership announcement. Screenshot evidence: `R2-A_NVIDIA-Lilly-release_Clara-and-South-San-Francisco.png` ("as part of a future workflow offering"). "explore opportunities" is partly visible in the `continuous-learning…` screenshot |
| R2-06 | Work "expected to begin in South San Francisco early this year" (MC §4 p. 3; §7 p. 5) | `South San Francisco` | Line 34. **This is a plan, not a start** | ☑ **Student confirmed** (2026-12-14): timeline. Screenshot evidence: `R2-A_NVIDIA-Lilly-release_Clara-and-South-San-Francisco.png` ("The lab's work is expected to begin in South San Francisco early this year.") |
| R2-07 | Ricks quotation, AS §4.1 (p. 2): "Combining our volumes of data and scientific knowledge … neither company could achieve alone." The Main Case §1 **paraphrases** it | `volumes of data` | Line 24 (NVIDIA's copy). **If Lilly's copy opens**, check whether it says "volumes" or "volume". ChatGPT reported "volume" (VD02, never checked). Record what each copy says | ⏳ **Pending**: the screenshot `R2-A_NVIDIA-Lilly-release_co-locate-and-Ricks-quote.png` shows NVIDIA's copy reading "Combining our volumes of data…", which matches AS §4.1. The student has **not separately confirmed** this quotation. **Lilly's own copy was not checked; the volumes/volume discrepancy (VD02) remains unresolved** |
| R2-08 | Absence: the release does not say how the $1 billion is split, who owns models or discoveries, or how success is judged (MC §1 p. 1; §5; §6) | `split`, `own`, `ownership`, `intellectual property`, `milestone` | No statement of split, ownership or success measures expected | ⏳ **Pending**: the absence check (no split, ownership or success measures) has not been reported |

### Group B: NVIDIA BioNeMo release, January 12, 2026 [B1]

**Where to read it:**
- Original: https://nvidianews.nvidia.com/news/nvidia-bionemo-platform-adopted-by-life-sciences-leaders-to-accelerate-ai-driven-drug-discovery
- Repository PDF: `sources/news/2026-01-12_NVIDIA_BioNeMo-adoption-release_B1.pdf`

**Screenshots to take:**
- the "follows the buildout … existing footprint" paragraph;
- the opening, with "an open development platform" and Thermo Fisher.

| ID | Case wording | Search for | Expected | Result |
|---|---|---|---|---|
| R2-09 | NVIDIA described the lab as following "the buildout" of Lilly's supercomputer, **without saying when it entered service** (MC §7, p. 5); "existing footprint" (AS §7.3, p. 7) | `buildout`; `existing footprint` | "Standing up this co-innovation lab follows the buildout of Lilly's NVIDIA DGX SuperPOD™ and AI factory, the most powerful in biopharma. The new initiative expands beyond this existing footprint …" Also confirm that **no date** is given for when it began operating | ☑ **Student confirmed** (2026-12-14): supercomputer buildout, distinguishing construction from a confirmed operational date. No screenshot |
| R2-10 | NVIDIA "also announced a collaboration with Thermo Fisher" and describes BioNeMo as "an open development platform" (MC §5, p. 4; Supplement §6) | `Thermo Fisher`; `open development platform` | Both near the top of the release | ☑ **Student confirmed** (2026-12-14): BioNeMo announcement. No screenshot |

**Why it matters:** B1 is an **interested** source, because NVIDIA sells the hardware. It is the only pre-cutoff source suggesting the supercomputer was built, and it gives no date. The case therefore says neither "operational" nor "not operational".

### Group C: Lilly TuneLab launch release, September 9, 2025 [A1]

**Where to read it:**
- Original: https://investor.lilly.com/news-releases/news-release-details/lilly-launches-tunelab-platform-give-biotechnology-companies. This is one of the six URLs that refused automated checks.
- Repository copy: `sources/news/2025-09-09_Lilly-PRN_TuneLab-launch-release.md`, a syndicated PR Newswire text.

**Screenshots to take:**
- the headline with "over $1 billion";
- the paragraph with "hundreds of thousands of unique molecules" and "In return for access".

| ID | Case wording | Search for | Expected (line) | Result |
|---|---|---|---|---|
| R2-11 | TuneLab's "over $1 billion" is Lilly's estimate of what it historically cost to generate the data (MC §2 p. 2; AS §5.1 p. 5, §6) | `over $1 billion` | Headline and line 13. Check that it describes **research investment behind the data**, not new AI spending | ☑ **Student confirmed** (2026-12-14): TuneLab's historical research investment. No screenshot |
| R2-12 | Models trained on Lilly's drug disposition, safety and preclinical data, "representing experimental data obtained with hundreds of thousands of unique molecules" (MC §4, p. 3; AS §5.1) | `hundreds of thousands` | Line 15 | ☑ **Student confirmed** (2026-12-14): proprietary data. No screenshot |
| R2-13 | "In return for access, selected biotech partners contribute training data" (MC §4; AS §4.4) | `In return for access` | Line 15 | ⏳ **Pending**: the data-for-access terms ("In return for access…") were not named in the student's confirmation |
| R2-14 | Hosted by a third party; federated learning; biotechs use models "without directly exposing their proprietary data or Lilly's" (MC §4, p. 3) | `hosted`; `federated`; `without directly exposing` | Line 15. **This is Lilly's description, not a tested result.** No security test was found (AS §2) | ☑ **Student confirmed** (2026-12-14): federated learning approach. No screenshot. This is still Lilly's description, not a tested result |
| R2-15 | TuneLab sits within Lilly Catalyze360 (MC §4); research led by Daniel Skovronsky, chief scientific officer and president of Lilly Research Laboratories (MC §3) | `Catalyze360`; `Skovronsky` | Lines 14, 16–17 | ⏳ **Pending**: Catalyze360 and Skovronsky not named in the student's confirmation |

### Group D: Lilly supercomputer release, October 28, 2025 [A3]

**Where to read it:**
- Original: https://www.prnewswire.com/news-releases/lilly-partners-with-nvidia-to-build-the-industrys-most-powerful-ai-supercomputer-supercharging-medicine-discovery-and-delivery-for-patients-302597285.html
- Lilly's own copy is listed in the Q3 release as an "announcement" link.
- **Limitation**: the repository holds **excerpts only** (`sources/news/2025-10-28_Lilly-PRN_AI-supercomputer-release_NOTES.md`), read through a tool that capped quotations at 125 characters. The case discloses this. **Your check against the full original release is the first complete reading of A3 in this project**, which makes these screenshots valuable.

**Screenshots to take:**
- the headline and opening paragraph;
- the Rau and Fuchs quotations.

| ID | Case wording | Search for | Expected (excerpt line) | Result |
|---|---|---|---|---|
| R2-16 | Lilly said it "is building" a supercomputer "powered by more than 1,000 B300 GPUs" (MC §4, p. 3; AS §4.3, §5.1) | `is building`; `B300` | Lines 12, 14. Check the tense: **building**, not built | ☑ **Student confirmed** (2026-12-14): supercomputer announcement ("is building"; B300 GPUs). No screenshot |
| R2-17 | "the most powerful supercomputer owned and operated by a pharmaceutical company" (MC §1, p. 1; AS §4.3) | `owned and operated` | Line 12. This is the company's claim; no independent benchmark was found | ☑ **Student confirmed** (2026-12-14): ownership ("owned and operated"). No screenshot |
| R2-18 | Some proprietary models would be offered through TuneLab (MC §4, p. 3) | `TuneLab` | Line 16 | ☑ **Student confirmed** (2026-12-14): intended capabilities (models offered through TuneLab). No screenshot |
| R2-19 | Fuchs: "Lilly is shifting from using AI as a tool to embracing it as a scientific collaborator" (AS §4.1) | `scientific collaborator` | Line 22 | ☑ **Student confirmed** (2026-12-14) in Round 3, Group J: group-level statement covering Sources H–O. The requested screenshot was not supplied |
| R2-20 | Rau: "As a 150-year-old medicine company, one of our most powerful assets is decades of data." (AS §4.4) | `decades of data` | Line 18 | ☑ **Student confirmed** (2026-12-14) in Round 3, Group J: group-level statement covering Sources H–O. The requested screenshot was not supplied |
| R2-21 | Absence: no cost and no completion date stated (AS §5.1, p. 5) | `cost`, `$`, `complete`, `operational`, `2026` | None expected | ⏳ **Pending**: the absence of a cost or completion date has not been reported |
| R2-22 | "developed in partnership with NVIDIA [Q3]" (MC §4, p. 3) | In the **Q3 release** you already checked, search `supercomputer` | Q3 release line 416, announcement title: "Lilly partners with NVIDIA to build the industry's most powerful AI supercomputer …" | ⏳ **Pending**: the cross-check of the Q3 announcement title has not been reported |

### Group E: BioPharma Dive, "Lilly to give biotech startups access to AI tools," September 9, 2025 [A16]

**Where to read it:**
- Original: https://www.biopharmadive.com/news/eli-lilly-biotech-ai-tunelab-drug-discovery-startups/759630/
- The full text is held locally but not committed, for copyright reasons: `sources/_restricted/2025-09-09_BioPharmaDive_TuneLab.txt`.

**Screenshot to take:** the paragraph with "about a dozen" and Aliza Apple.

| ID | Case wording | Search for | Expected (line) | Result |
|---|---|---|---|---|
| R2-23 | Lilly's head of TuneLab said about a dozen start-ups had joined (MC §4; AS §5.1, attributed to Aliza Apple); some, such as Insitro, joined (Supplement §6) | `dozen`; `Insitro` | Line 47 | ☑ **Student confirmed** (2026-12-14): TuneLab participation. No screenshot |
| R2-24 | "In return, Lilly can refine its AI models and use data contributed by participating companies," (MC §5; AS §4.4) | `refine its AI models` | Line 46. These are the reporter's words, so the case attributes them to BioPharma Dive | ☑ **Student confirmed** (2026-12-14): data-sharing arrangements. No screenshot |
| R2-25 | Models trained on each participant's local data; updates shared with a central server (MC §4; Supplement §4) | `central server` | Line 51 | ⏳ **Pending**: the central-server description was not named explicitly; confirm whether "data-sharing arrangements" covered it |
| R2-26 | Several AI-discovered drugs had entered clinical testing; one of the first to report results had fallen short of expectations (MC §5, p. 3; AS §4.2, p. 2) | `fell short` | Line 53, which names Recursion | ⏳ **Pending**: the reporting on AI-discovered drugs in clinical testing (Recursion) was not named in the student's confirmation |

### Group F: Rhino Federated Computing blog, September 9, 2025 [A2]

**Where to read it:**
- Original: https://www.rhinofcp.com/blog/federated-computing-provides-decentralized-intelligence-for-drug-development-at-scale
- Restricted local copy: `sources/_restricted/2025-09-09_Rhino_TuneLab-blog.txt`

**Screenshot to take:** the paragraph with 16 models and FLARE.

| ID | Case wording | Search for | Expected (line) | Result |
|---|---|---|---|---|
| R2-27 | The platform launched with 16 models on a backend that deploys NVIDIA's FLARE software (MC §4; AS §5.1) | `16`; `FLARE` | Lines 11, 15. The source is an **interested vendor** | ☑ **Student confirmed** (2026-12-14): platform implementation and Rhino's commercial interest. No screenshot |
| R2-28 | "Lilly TuneLab™ is Eli Lilly's new Federated AI program that lets biotechs securely run inference and fine-tune Lilly models on their own data - without moving data or IP." (AS §4.4) | `Federated AI program` | Line 11. "Securely" is the vendor's word | ⏳ **Pending**: the Rhino quotation ("…securely run inference…") was not named in the student's confirmation |

### Group G: Ricks on *Cheeky Pint*, published November 11, 2025 [A10]: optional, but the strongest check available

**Where to listen and read:**
- Audio: https://podcasts.apple.com/podcast/id1821055332?i=1000736247308
- Machine transcript: https://spoken.md/episode/dave-ricks-ceo-of-eli-lilly-on-glp-1s-and-1000736247308

**Why it is worth the time.** Every document says executive transcripts were **not checked against audio**. Listening to these three timestamps would be the first audio check in the project. If you do it, the case documents stay as they are, and the report can say you did.

| ID | Case wording | Listen at | Expected | Result |
|---|---|---|---|---|
| R2-29 | Ricks said the system "should be done by the end of the year" (MC §4 p. 3; AS §4.3, §7.3) | about 0:41 | "…well underway actually, should be done by the end of the year, but building a supercomputer on-prem for us…" | ⏳ **Not verified** (optional audio check; the student has not confirmed listening) |
| R2-30 | He knew of none from "the machine-driven discovery process, which is really machine plus human" that had yet reached the clinic (MC §5, p. 3; AS §4.2, p. 2) | about 1:37–2:45 | Also listen to the **context**: GLP-1 and hard-to-drug receptors. The case limits the remark to that context (error E33, fixed) | ⏳ **Not verified** (optional audio check; the student has not confirmed listening) |
| R2-31 | "And today, I don't know, I would estimate we might know 10 to 15 percent of human biology." (AS §4.2) | about 3:26 | Word-for-word match, including "I don't know" | ⏳ **Not verified** (optional audio check; the student has not confirmed listening) |

### Round 2: the announced-versus-demonstrated test

R2-32 is a reading check of the case, not of a source. In Main Case §§4 and 7, confirm that:
- the lab is described as planned;
- the supercomputer is described as "is building", plus NVIDIA's "buildout" with no date;
- TuneLab's data and privacy features are described as Lilly's claims.

Also confirm that no sentence says any of these had produced a scientific or financial result.

☐ Confirmed ☐ Found an overstatement (quote it).

**Result**: ⏳ Pending. The student stated a general understanding of the distinction between announced capabilities, company claims and demonstrated outcomes. That is recorded here, but it is not the same as a completed reading check of Main Case §§4 and 7.

**Round 2 summary (2026-12-14).**
- **Confirmed by the student, at source-group level, in the student's words:** R2-01 to R2-06, R2-09 to R2-12, R2-14, R2-16 to R2-18, R2-23, R2-24, R2-27. That is 17 checks.
- **Screenshot evidence:** 4 screenshots of NVIDIA's copy of the joint release (Group A). There are no screenshots for Groups B to F.
- **Excluded from the evidence:** one image the student supplied, a diagram titled "Understand what Lilly is trying to build". It is not part of any cited source.
- **Pending:** R2-07 (the student has not confirmed the quotation; Lilly's own copy never retrieved. VD02 was closed by paraphrasing in the Main Case; the AS quotation matches NVIDIA's copy word for word and appears in the student's screenshot), R2-08, R2-13, R2-15, R2-21, R2-22, R2-25, R2-26, R2-28, R2-32.
- **Update from Round 3:** R2-19 and R2-20 were confirmed by the student in Group J, without screenshots.
- **Optional audio checks, not verified:** R2-29 to R2-31.

---

## Round 3: Leadership, organizational transformation and executive quotations

**Why this round matters.** The case is about a decision Ricks faces, but the public record says little about how Lilly runs AI internally. The case must not invent what it cannot see: no private meetings, no reporting lines, no executive thoughts. Check three things:
1. **Quotation marks hold exact words.** This matters most for interviews. A machine transcript (A10) is quoted with its errors as they stand. An **edited** transcript (A25) is never quoted, only paraphrased. That rule was broken once and fixed (error E34).
2. **Paraphrases say no more than the speaker said.** An over-widened Ricks remark was found and fixed (E33).
3. **Gaps are stated as gaps.** For example, "public sources did not describe … to whom Fuchs reported."

**How to work:** as in Round 2. Open each source once and report results by check ID. Searches use Ctrl/Cmd+F; if one fails, try a shorter phrase without apostrophes.

### Group H: Lilly 10-K for fiscal 2024 [A12], the SEC page you used in Round 1
https://www.sec.gov/Archives/edgar/data/59478/000005947825000067/lly-20241231.htm

**Screenshots to take:**
- the executive-officers entries for Ricks and Rau;
- the AI risk factor.

| ID | Case wording (document, section, PDF page) | Search for | Expected | Result |
|---|---|---|---|---|
| R3-01 | "By early 2025 Ricks had spent 28 years at Lilly, including as president of its Lilly Bio-Medicines business, and had been chief executive since 2017" (MC §3, p. 2) | `Ricks` in the executive officers section (Part I) | Ricks: "Chair, President, and Chief Executive Officer (CEO) (since 2017)"; earlier "senior vice president and president, Lilly Bio-Medicines"; 28 years with Lilly as of the filing | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-02 | Rau "joined from Apple in 2021 as executive vice president and chief information and digital officer" (MC §3, p. 2; AS §4.5, "since 2021") | `Rau`; `Apple` | "Executive Vice President and Chief Information and Digital Officer (since 2021)"; earlier at Apple, 2011 to 2021 | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-03 | Lilly's annual report "lists "data leakage" among the possible unintended consequences of AI" (MC §5, p. 4) | `data leakage` | Risk factor: "…use of AI technologies could lead to unintended consequences, such as data leakage, …" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-04 | "The algorithms and models utilized in AI systems may have limitations, including biases, errors, or inability to handle certain data types" (AS §4.4, p. 3) | `biases, errors` | The same words, in the risk factor headed "Our use of artificial intelligence (AI) or other emerging technologies could adversely impact our business and financial results." **This is the first full-text check of this quotation**: Claude read it only as an excerpt | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |

### Group I: pharmaphorum, "Lilly names Thomas Fuchs as its first chief AI officer," Oct 9, 2024 [A26]
https://pharmaphorum.com/news/lilly-names-thomas-fuchs-its-first-chief-ai-officer

The full text is held locally but not committed: `sources/_restricted/2024-10-09_pharmaphorum_Fuchs.txt`. **Screenshot to take:** the mandate paragraph.

| ID | Case wording | Search for | Expected (local line) | Result |
|---|---|---|---|---|
| R3-05 | Fuchs became Lilly's first chief AI officer (MC §1, p. 1; §3, p. 2). The AS timeline says he was "reported … to start later that month", and AS §7.2 says his exact dates are unconfirmed | `first chief AI officer` | Line 98 | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-06 | "previously a dean for AI and human health at Mount Sinai and founder of the cancer-diagnostics start-up Paige.AI" (MC §3, p. 2) | `Mount Sinai`; `Paige` | Lines 105, 109 | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-07 | Mandate: "vision, strategic direction, and overall leadership of AI initiatives across Lilly, including drug discovery, clinical trials, manufacturing, commercial activities and internal functions." (AS §4.5, p. 4). The MC §3 quotes the last part | `strategic direction` | Line 104. Check the words exactly | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-08 | He would work "alongside" Rau; public sources did not say who reports to whom (MC §3, p. 2; AS §4.5) | `alongside` | Line 111. Also confirm the article **does not** give a reporting line | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |

### Group J: the Fuchs and Rau quotations in the supercomputer release [A3]
These are **R2-19 and R2-20**, still pending from Round 2. Use the same PR Newswire link:
https://www.prnewswire.com/news-releases/lilly-partners-with-nvidia-to-build-the-industrys-most-powerful-ai-supercomputer-supercharging-medicine-discovery-and-delivery-for-patients-302597285.html

Search `scientific collaborator` and `decades of data`, and **take a screenshot of each**. The repository holds only excerpts of this release.

### Group K: Fuchs on *Inside the ICE House*, Sept 4, 2025 [A25]: an EDITED transcript, so paraphrase only
https://www.ice.com/insights/conversations/inside-the-ice-house/biotech-series/eli-lilly-chief-ai-officer-thomas-fuchs-on-ai-power-to-transform-pharmaceuticals

The full text is held locally but not committed: `sources/_restricted/2025-09-04_ICE-House_Fuchs_transcript.txt`.

**What to check here:** the paraphrase is **fair**, and **no Fuchs words from this source appear in quotation marks** anywhere in the case.

**Screenshots to take:**
- the "buy what accelerates us" passage;
- the AI registry passage.

| ID | Case paraphrase | Search for | Source says (local line) | Result |
|---|---|---|---|---|
| R3-09 | Lilly should "buy tools that accelerate its work and build what differentiates it, chiefly decades of experimental data, including on molecules that failed" (MC §3, p. 2; §6, p. 4; AS §4.5, p. 3) | `differentiates` | Line 102: "we should buy what accelerates us and build what differentiates us … decades of data … All the molecules that didn't work are enormously valuable" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-10 | An internal registry tracked hundreds of AI projects; riskier uses were reviewed by compliance, legal and cybersecurity (MC §3; §6, p. 4; AS §4.5) | `registry` | Line 96: "an AI registry which actually tracks all our AI projects, so the hundreds and hundreds and hundreds of projects … depending on the risk … compliance, legal, cyber security" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-11 | Discovery chemists had to be brought on board through consensus building and explanation (MC §3; §5, p. 4; AS §4.5) | `chemists` | Line 56: "you really need, for example, discovery, the chemists on board … consensus building, a lot of explaining what AI can do and what it cannot do" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-12 | He described the industry as at a tipping point while acknowledging that examples of AI-designed drugs remain few (AS §4.2, p. 3; §7.1) | `tipping point` | Line 62: "We are at the tipping point … there are very few examples out there" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-13 | End-to-end AI drug generation "would not arrive in the next two or three years," with ten years mentioned as a possible horizon (AS §4.2, p. 3). This is paraphrased, so there should be no quotation marks in the case | `two, three years` | Line 109: "We are not there yet, and it will not be in the next two, three years. In 10 years, yes, maybe sooner, maybe later." | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-14 | Reading check: search the three case PDFs for `tipping point` and `registry`. Neither should appear inside quotation marks attributed to Fuchs | — | — | ⏳ **Pending**: this is a search of the case PDFs, not of a source; the student's statement covered Sources H–O only |

### Group L: Ricks on T. Rowe Price's *The Angle*, Nov 19, 2025 [A11]: the publisher's transcript
https://www.troweprice.com/financial-intermediary/lu/en/lp/the-angle-podcast/the-long-view-eli-lilly.html

The full text is held locally but not committed: `sources/_restricted/2025-11-19_TRowePrice-Angle_Ricks_transcript.txt`. **Screenshot to take:** the "early innings" passage.

| ID | Case wording | Search for | Expected (local line) | Result |
|---|---|---|---|---|
| R3-15 | "And here it's kind of I think we're it's early innings. We don't have big breakthroughs. But, you know, maybe someday I think we're investing in this Nvidia supercomputer to build, like, foundational models for science, which is a big training exercise. We have a lot of data that's not in the public domain." (AS §4.2, p. 2) | `early innings` | Line 380. The disfluencies are **in the published transcript** and are kept on purpose; check word for word | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-16 | Paraphrase: "Ricks called AI in science still early, with no major breakthroughs yet at Lilly, according to the publisher's transcript" (MC §1, p. 1) | (same passage) | The context is "how can we speed up science?" Is the paraphrase fair? | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-17 | "So we have really clean data that you can just train, off the shelf, open source LLM, and ask it to predict what will happen next." (AS §4.5, p. 4) | `really clean data` | Line 376. The topic is **manufacturing** data, as the case's attribution says | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |

**Optional:** the page may have audio. Listening to the "early innings" passage would also be an audio check.

### Group M: Lilly Q3 2025 earnings call transcript, Motley Fool, Oct 30, 2025 [A30]
https://www.fool.com/earnings/call-transcripts/2025/10/30/eli-lilly-lly-q3-2025-earnings-call-transcript/

The full text is held locally but not committed: `sources/_restricted/2025-10-30_MotleyFool_Lilly-Q3-2025-call-transcript.txt`.

| ID | Case wording | How to check | Expected | Result |
|---|---|---|---|---|
| R3-18 | "On the October 30 earnings call, according to the transcript, analysts asked mainly about incretin medicines, pricing and the pipeline, and AI was not discussed" (MC §2, p. 2; AS §6) | Search `AI`, `artificial intelligence`, `NVIDIA`, `supercomputer`, `TuneLab`. Skim the analysts' questions | **Watch for the trap:** "AI" matches the website's menu ("Best AI Stocks"), a "Summarize with AI" button, a sidebar headline about an "AI Bubble" and the footer. None of these is part of the call. There should be no AI discussion between the operator's opening and closing | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |

### Group N: Semafor, "How Paul Hudson runs Sanofi's AI 'Fight Club'," Sept 12, 2025 [F10]
https://www.semafor.com/article/09/12/2025/how-paul-hudson-runs-sanofis-ai-fight-club

The full text is held locally but not committed: `sources/_restricted/2025-09-12_Semafor_Sanofi-Hudson.txt`. **Screenshot to take:** the "delegate the revolution" paragraph.

| ID | Case wording | Search for | Expected (local line) | Result |
|---|---|---|---|---|
| R3-19 | Hudson argued that chief executives should not delegate AI strategy: "You don't delegate the revolution" (MC §7, p. 5; AS §4.6, p. 4). In the Supplement, peers who delegate to a digital officer are mistaken (§6) | `delegate the revolution`; `chief digital officer` | Lines 86–88. Hudson calls peers who hand AI strategy to their CDO "Idiots" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-20 | "what he called his "AI Fight Club," drawing one person from each major function" (MC §7, p. 5) | `Fight Club`; `each major function` | Lines 91, 94: "We just picked one person who didn't know anything about AI from each major function…" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |

### Group O: Fortune, "CEO of pharma giant Sanofi says businesses should stop 'AI washing'," Nov 11, 2024 [F11]
https://fortune.com/2024/11/11/sanofi-ceo-ai-washing-biopharma-companies-tech-implementation/

This may be paywalled. The full text is held locally but not committed: `sources/_restricted/2024-11-11_Fortune_Sanofi-Hudson.txt`.

| ID | Case wording | Search for | Expected (local line) | Result |
|---|---|---|---|---|
| R3-21 | "There is a lot of AI washing and CEOs talking about AI projects," (AS §4.6, p. 4; Supplement §6, p. 2) | `AI washing` | Line 44 | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |
| R3-22 | Sanofi "requires projects to pass an AI ethical review board" (Supplement §6, p. 2) | `ethical review` | Line 45: "Sanofi's AI ethical review board, which projects are required to go through" | ☑ **Student confirmed** (2026-12-14): group-level statement, "I have personally reviewed Sources H through O". No individual discrepancy reported. No screenshot |

### Round 3: the no-invention test
R3-23 is a reading check of Main Case §§3 and 7. Confirm that the case:
- describes no private meetings or conversations;
- describes no executive's thoughts or feelings;
- states no internal decisions or reporting lines that the sources do not support.

Lilly's leadership structure is described only from the 10-K and pharmaphorum, and the unknowns are stated as unknown. ☐ Confirmed ☐ Found an invention (quote it).

**Result**: ⏳ Pending. This is a reading check of the Main Case, not of a source, so the student's statement on Sources H–O does not cover it.

**Round 3 summary (2026-12-14).**
- **Student's statement, verbatim:** "I have personally reviewed Sources H through O for Round 3." The student asked for confirmations to be recorded "where supported by my review".
- **Confirmed by the student, at source-group level:** R3-01 to R3-13 and R3-15 to R3-22 (21 checks), plus R2-19 and R2-20 from Group J. No per-check results were reported, and no discrepancy was reported.
- **Screenshot evidence:** none supplied for Round 3. The screenshots requested for Groups H, I, J, K, L and N were not provided. These confirmations therefore rest on the student's statement alone.
- **Access:** the student did not report any source as inaccessible, including the possibly paywalled Fortune article (Group O).
- **Pending:** R3-14 (search of the case PDFs) and R3-23 (no-invention reading check). Both check the case itself, not Sources H–O.

---

## Round 4: Scientific evidence, drug-discovery economics, regulatory claims

**Why this round matters.** These claims frame whether Lilly's AI bet is reasonable. Three risks:
1. A **forecast or interested source** being presented as a measured fact. BCG, Deloitte, IQVIA and Jacobson's firm all have a commercial interest.
2. **Cost-per-drug estimates** being compared without their definitions.
3. A **regulatory scope** being overstated. The FDA draft guidance excludes drug discovery.

**How to work:** as in Round 3. Open each source once, search, and report results by check ID. Page numbers ("p.") for sources are PDF pages. "Line" means the local text file.

### Group P: Jayatunga et al. (BCG), *Drug Discovery Today*, June 2024 [A22]
https://doi.org/10.1016/j.drudis.2024.104009 (open access). Local copy: `sources/reports/2024-06_Jayatunga-BCG_DrugDiscoveryToday_AI-clinical-success.pdf`. **Screenshot to take:** the Phase I "21 were successful" passage.

| ID | Case wording (document, section, PDF page) | Search for | Expected (source page) | Result |
|---|---|---|---|---|
| R4-01 | "21 of 24 AI-discovered molecules completing Phase I trials by December 2023 had succeeded, above historical averages" (MC §5, p. 3; AS p. 5) | `24 AI-discovered` | p. 2: "As of 2023 December, 24 AI-discovered molecules had completed Phase I trials, of which 21 were successful … 80–90%, which is substantially higher than historical industry averages" | ☐ |
| R4-02 | "Phase II results were comparable to historical averages on a small sample" (MC §5, p. 3) | `limited sample`; `30–40%` | pp. 1–2: Phase II "40%, albeit on a limited sample size, comparable to historic industry averages"; "in line with historical industry averages of 30–40%" | ☐ |
| R4-03 | "very much a preliminary analysis which, over time, will need to be confirmed" (MC §5, p. 3) | `preliminary analysis` | p. 2. Check word for word | ☐ |
| R4-04 | Described as "BCG authors, whose firm sells AI advisory services" (MC §5, p. 3; AS p. 1) | `Boston Consulting Group` | p. 1: author affiliations are all BCG. The "sells AI advisory services" part is the case's characterization; judge whether it is fair | ☐ |
| R4-05 | "Historical industry success rates cited in one review were about 40% to 65% in Phase I and 30% to 40% in Phase II, from separate studies" (Supplement §2, p. 1) | `65%`; `30–40%` | p. 2: Phase I historical averages "from 40% … to 55–65%"; Phase II "30–40%" | ☐ |

### Group Q: FDA draft guidance, *Considerations for the Use of AI to Support Regulatory Decision-Making for Drug and Biological Products*, January 2025 [A13]
https://www.fda.gov/media/184830/download. Local copy: `sources/reports/2025-01_FDA_Draft-Guidance_AI-Regulatory-Decision-Making.pdf`. **Screenshot to take:** the scope sentence excluding drug discovery.

| ID | Case wording | Search for | Expected (source page) | Result |
|---|---|---|---|---|
| R4-06 | "does not address the use of AI models (1) in drug discovery" (Supplement §5, p. 3); "excludes drug discovery from its scope" (MC §5, p. 3) | `in drug discovery` | p. 6: "This guidance does not address the use of AI models (1) in drug discovery or (2) when used for …". Check that the case does not drop the second exclusion in a way that changes the meaning | ☐ |
| R4-07 | Machine learning: "a set of techniques that can be used to train AI algorithms to improve performance at a task based on data" (Supplement §3, p. 1) | `set of techniques` | p. 5 | ☐ |
| R4-08 | A "risk-based framework for establishing an AI model's credibility for a defined context of use" (Supplement §5, p. 3) | `risk-based credibility`; `context of use` | pp. 5–8: "risk-based credibility assessment framework" | ☐ |
| R4-09 | The document is a **draft** guidance, not a final rule (Supplement §5; AS bibliography) | `Draft` on the cover page | p. 1 | ☐ |

### Group R: FDA, *The Drug Development Process*, Steps 1–4 [F14] and Zepbound label [F12]
Steps: https://www.fda.gov/patients/learn-about-drug-and-device-approvals/drug-development-process (the page moved; the earlier address, `https://www.fda.gov/patients/drug-development-process`, returned 404 when checked on 2026-12-19) (Step 3 is https://www.fda.gov/patients/drug-development-process/step-3-clinical-research). Local copy: `sources/regulatory/2018-01-04_FDA_Drug-Development-Process_steps1-4.txt`.
Label: https://www.accessdata.fda.gov/drugsatfda_docs/label/2024/217806s003lbl.pdf

| ID | Case wording | Search for | Expected | Result |
|---|---|---|---|---|
| R4-10 | Phase 1 "20 to 100 volunteers"; Phase 2 "up to several hundred patients"; Phase 3 "300 to 3,000 patients over one to four years" (Supplement §4, p. 1) | `20 to 100`; `several hundred`; `300 to 3,000` | Lines 130, 139, 147 (Step 3 page). Also check "1 to 4 years" for Phase 3 | ☐ |
| R4-11 | NDA must "demonstrate that a drug is safe and effective for its intended use" (Supplement glossary, p. 3) | `safe and effective` | Line 220 (Step 4 page): "…for its intended use in the population studied" | ☐ |
| R4-12 | "The FDA describes five steps" (Supplement §4, p. 1). The repository copy holds Steps 1–4 only | the Drug Development Process landing page | **Check that the FDA page lists five steps.** If it does not, report it: this would be a factual discrepancy | **Resolved (AI check, 2026-12-14):** the FDA's live page (https://www.fda.gov/patients/learn-about-drug-and-device-approvals/drug-development-process) lists five steps: Discovery and Development; Preclinical Research; Clinical Research; FDA Review; FDA Post-Market Safety Monitoring. The Supplement is correct. The repository copy holds Steps 1–4 only. Not a human check |
| R4-13 | Zepbound is tirzepatide "approved for chronic weight management" (MC §2, p. 2) | `chronic weight management` in the label's Indications | Label p. 1 | ☐ |

### Group S: Cost per approved drug: Wouters [F08], RAND [F09], DiMasi [A14]
- Wouters, *JAMA* 2020: https://pmc.ncbi.nlm.nih.gov/articles/PMC7054832/
- RAND: https://www.rand.org/news/press/2025/01/07.html. It returned 403 to automation, but should open in your browser. The full study is in *JAMA Network Open* 8(1):e2453275.
- DiMasi, *J. Health Econ.* 2016: https://doi.org/10.1016/j.jhealeco.2016.01.012. **Only the abstract was read** (T2); the full paper is paywalled.

| ID | Case wording | Search for | Expected | Result |
|---|---|---|---|---|
| R4-14 | Wouters: median "$985 million in 2018 dollars", counting failures and the cost of capital, from public filings that over-represent smaller firms (Supplement §2, p. 1) | `985` | Key Points / Abstract: "median capitalized research and development cost per product was $985 million, counting expenditures on failed trials". Check "2018 US dollars", and the limitation on smaller firms | ☐ |
| R4-15 | RAND: median "$708 million" and mean "$1.31 billion in 2019 dollars" (Supplement §2, p. 1; AS p. 5) | `708`; `1.31` | Key Points of the JAMA Netw Open paper: "Median and mean costs per 2019 new approved drug were $708 million and $1.31 billion". Methods: SEC filings "(in 2019 $ US)". Also in the RAND release | ☐ |
| R4-16 | DiMasi: "$2.56 billion, in 2013 dollars", from "confidential data supplied by ten companies" (Supplement §2, p. 1) | `2,558`; `10 firms` (abstract) | Abstract: $2,558 million (rounded to $2.56 billion); survey of 10 firms. Check "2013 dollars" | ☐ |
| R4-17 | "Each answers a slightly different question; they are not a range" (Supplement §2, p. 1) | (reading check) | Do the three definitions in R4-14 to R4-16 actually differ? | ☐ |

### Group T: Deloitte, *Measuring the return from pharmaceutical innovation*, 15th ed., March 2025 [A27]
https://www.deloitte.com/content/dam/assets-shared/docs/industries/life-sciences-health-care/2025/deloitte-measuring-return-from-pharmaceutical-innovation-2025.pdf

| ID | Case wording | Search for | Expected (source page) | Result |
|---|---|---|---|---|
| R4-18 | Top-20 cohort forecast IRR "5.9% … for 2024, falling to 3.8% when GLP-1 drugs … were excluded"; "estimates for the group as a whole, not measures of Lilly's own returns" (MC §2, p. 2; AS p. 6) | `5.9 per cent`; `3.8` | p. 3: "forecast internal rate of return (IRR) has increased to 5.9 per cent"; p. 8: excluding GLP-1s "reduces the IRR to 3.8 per cent for 2024". "Top 20" is on p. 3. Note the label: **forecast** | ☐ |

### Group U: Jacobson, *npj Drug Discovery*, June 4, 2025 [A24]
https://doi.org/10.1038/s44386-025-00013-6 (open access)

| ID | Case wording | Search for | Expected (local line) | Result |
|---|---|---|---|---|
| R4-19 | "nearly 95% failure rate between Phase 1 and BLA"; the author's "firm advocates a particular AI approach" (Supplement §2, p. 1; AS p. 5) | `95%` | Line 29. Check the author's affiliation and competing-interests statement | ☐ |
| R4-20 | Most AI-first molecules in the clinic act on "previously established targets" (Supplement §3, p. 2) | `previously established` | Line 35 | ☐ |

### Group V: IQVIA [A28, A29]
- Press release, April 15, 2025: https://www.iqvia.com/newsroom/2025/04/stabilization-and-improvement-seen-in-multiple-key-biopharma
- Webinar deck: https://www.iqvia.com/-/media/iqvia/pdfs/events/presentation_global-meds-webinar_public.pdf

| ID | Case wording | Search for | Expected | Result |
|---|---|---|---|---|
| R4-21 | Excluding the 2020–21 pandemic peaks, biopharma funding "reached a 10-year high of $102 billion in 2024" (Supplement §2, p. 1; AS p. 6) | `102 billion` | Release line 27. Check the "excluding pandemic" qualification | ☐ |
| R4-22 | Global medicine spending of "$2.4Tn by 2029" at list prices (Supplement §2, p. 1) | `2.4Tn` | Deck p. 4: "reaching $2.4Tn by …". Check "list prices" (or invoice-level), and the label: **forecast** | ☐ |

### Group W: MELLODDY, *J. Chem. Inf. Model.* 2024 [A23]
https://pubs.acs.org/doi/10.1021/acs.jcim.3c00799. It returned 403 to automation; if it blocks you too, search PubMed Central for "MELLODDY" (open-access copy).

| ID | Case wording | Search for | Expected (local line) | Result |
|---|---|---|---|---|
| R4-23 | Ten pharmaceutical companies, "Lilly not among them"; gains for most partners, "with returns that flattened as data was added"; "real but saturating gains" (Supplement §3, p. 2; MC §5, p. 4; AS p. 6) | `10 pharma partners`; `saturating` | Line 43: the ten partners listed (no Lilly); line 31: "continued to boost predictive performance, albeit with a saturating return" | ☐ |

### Group X: Privacy limits of federated learning [F03, F04, F05]
- Pejó et al. 2022: https://arxiv.org/abs/2205.06506
- Krüger et al. 2025: https://pmc.ncbi.nlm.nih.gov/articles/PMC11948693/
- Zhu, Liu, Han 2019: https://arxiv.org/abs/1906.08935

| ID | Case wording | Search for | Expected | Result |
|---|---|---|---|---|
| R4-24 | Shared updates "can reveal information about the underlying training data" [F05]; the risk "applies to collaborative drug discovery" [F03]; published models "can reveal whether a given molecule was in their training set" [F04]; defenses "typically cost some accuracy" [F03] (Supplement §3, p. 2; MC §5, p. 4) | F05 abstract: `private training data`; F04 abstract: `membership inference`; F03: `accuracy` | F05: "it is possible to obtain the private training data from the publicly shared gradients"; F04 abstract; F03 pp. 2–4 ("accuracy drop", "accuracy degradation") | ☐ |

### Group Y: Competition and portability [F01, F02]
- Autorité de la concurrence press release, June 28, 2024: https://www.autoritedelaconcurrence.fr/en/press-release/generative-artificial-intelligence-autorite-issues-its-opinion-competitive
- Davis et al.: https://arxiv.org/abs/2402.08950

| ID | Case wording | Search for | Expected | Result |
|---|---|---|---|---|
| R4-25 | "the sector's dependence on Nvidia's CUDA chip programming software" (MC §5, p. 4; AS p. 3); foundation model and fine-tuning definitions (Supplement glossary, p. 3) | `dependence on Nvidia`; `foundation model` | Release line 82 (word for word); line 41: "training: the initial learning process of a model (often called "foundation model" …), during which its parameters, known as "weights", are determined" | ☐ |
| R4-26 | Portability "improving but not guaranteed"; tests "used scientific-computing benchmarks rather than AI workloads" (MC §5, p. 4; Supplement §4, p. 2) | Abstract; `mini-app` or `benchmark` | Abstract: performance portability across GPU programming models. Judge whether "not guaranteed" and "scientific-computing benchmarks" are fair summaries | ☐ |

### Round 4: the label test
R4-27 is a reading check of Main Case §5 and Supplement §§2–5. Confirm that:
- every **forecast** (Deloitte IRR, IQVIA spending) is presented as a forecast or estimate;
- every **interested** source (BCG, Deloitte, IQVIA, Jacobson) has its interest stated or is otherwise not presented as neutral;
- the FDA guidance is never described as regulating drug discovery.

☐ Confirmed ☐ Found a mislabel (quote it).

**Round 4 summary (2026-12-14).** The student stopped the round-by-round workflow after Round 3 and reported a completed personal source review without per-check results. No Round 4 check is therefore recorded as human-verified. All 26 source checks were traced by Claude, and R4-12 was resolved by an AI fetch of the live FDA page. Rounds 5 and 6 were not prepared; their status is consolidated in `research/final-verification-status.md`.
