# Final verification status (consolidated, 2026-12-14)

One table covering all six verification areas. It replaces the round-by-round workflow, which the student stopped after Round 3 on 2026-12-14: Round 4 was prepared but not walked through; Rounds 5 and 6 were not prepared.

**Three kinds of status, never merged:**
- **HUMAN**: the student personally confirmed it. A screenshot is noted where one exists.
- **AI**: checked by Claude or by an independent AI session against the saved sources. This is not human verification.
- **OPEN**: unresolved. To be resolved, or disclosed in the Verification Pledge.

The case documents are frozen at commit 99b8a8f. Details and line references are in `research/human-verification-workbook.md`.

## A. What is verified, and by whom

| Area | HUMAN (student) | AI | Evidence |
|---|---|---|---|
| 1. Financial figures and calculations | **11 of 13 checks**: R1-01 to R1-06, R1-08 to R1-12 (10-K on SEC.gov; Q3 release on Lilly IR) | All figures matched to the 10-K and Q3 release; calculations recomputed (24.4%, 57.4%, growth rates); cross-document consistency, re-run 2026-12-14 | 8 screenshots (R1_*) |
| 2. AI investments, NVIDIA, TuneLab, supercomputer | **19 of 32 checks**, confirmed at source-group level (R2-01 to R2-06, R2-09 to R2-12, R2-14, R2-16 to R2-20, R2-23, R2-24, R2-27) | All 32 traced to source copies; R2-07 (Ricks lab quotation) matches NVIDIA's copy word for word | 4 screenshots (R2-A_*) of the NVIDIA–Lilly release, one showing the R2-07 quotation |
| 3. Leadership, organization, executive quotations | **21 of 23 checks**, confirmed at source-group level (R3-01 to R3-13, R3-15 to R3-22) | All traced to local copies; edited-transcript rule (A25 paraphrase only) checked by script | None (the student's statement only) |
| 4. Science, drug economics, regulation | **Not recorded per check.** The student states a completed personal source review; no per-check results were reported, so none is recorded as HUMAN | 26 source checks traced to page or line (Round 4 of the workbook); **R4-12 resolved**: the FDA's live page lists five steps, the fifth being "FDA Post-Market Safety Monitoring" (fetched 2026-12-14 by an AI web tool) | — |
| 5. Independence, bias, missing evidence, interpretations | None recorded | Every source carries an independence label (Source Registry); interpretations labelled "Author's analysis" or "interpretation" (VD25 to VD27, retained at the student's direction); missing voices stated in the case | `sources/Source_Registry.md`, `research/source-assessment.md` |
| 6. AI errors and their corrections | The student directed the key corrections (decision log) | 40 errors logged (E01 to E40; E40 is a privacy error in the project records). Independent AI passes: first verification, then re-verifications 2 to 4, each checking that fixes landed and introduced nothing new | `research/ai-error-log.md`, `research/*verification*-report-2026-12-14.md` |
| Final audit (2026-12-14, after D48) | — | Consistency re-run: title, protagonist and cutoff agree; verification statistics (125 quotations, 243 citations, 38 figures, 17 findings) match the independent report; error count 40 everywhere current; every cited ID resolves (35 bibliography entries); PDFs' text matches the Markdown; word and page limits met. The one Technical Supplement edit (D48) was checked against F08 and F09 by the session that made it, **not independently**. | This file |
| Cross-document consistency (final) | — | Re-run 2026-12-14 on the frozen documents: 39 key figures and dates checked across all four documents, with no conflicting variants; every cited ID resolves in the Additional Sources bibliography; the AI disclaimer is present in all three case documents. **Author and verifier were the same session.** | This file |

## B. Outstanding items (resolve, or disclose in the Pledge)

| # | Item | Status | Material? | Suggested handling |
|---|---|---|---|---|
| 1 | R1-07: prior guidance range $60.0–62.0B (AS only) | OPEN (human); AI-checked against Q3 lines 477–478 | No | Confirm in the Q3 release, or disclose |
| 2 | R1-13: AI spending not disclosed (full-release search) | OPEN (human); AI-checked; screenshot of the one risk-list match | No | Confirm or disclose |
| 3 | R2-07: Ricks lab quotation (AS §4.1) | OPEN (human); AI-matched word for word to NVIDIA's copy; **screenshot already taken**; Lilly's own copy never retrieved (VD02, closed by paraphrase in the Main Case) | No | A one-word confirmation closes it |
| 4 | R2-08, R2-21, R2-22: statements of absence (no split, no ownership, no cost or completion date) | OPEN (human); AI-checked | Low | Confirm or disclose |
| 5 | R2-13, R2-15, R2-25, R2-26, R2-28: TuneLab terms, Catalyze360/Skovronsky, central server, Recursion shortfall, Rhino wording | OPEN (human); AI-checked | Low | Confirm or disclose |
| 6 | R2-29 to R2-31: Cheeky Pint audio ([A10], machine transcript) | NOT VERIFIED (optional audio); AI matched to the ASR transcript only | Disclosed in the case already | Disclose; do not tick unless listened to |
| 7 | R2-32, R3-23, R4-27: reading checks of the case (no overstatement, no invention, labels) | OPEN (human); AI-checked by the verification passes | **Yes, for the Pledge** (statements 5 and 7 rest on your judgment) | Read MC §§3–5 and 7 yourself (about 15 minutes) |
| 8 | R3-14: no Fuchs words from A25 in quotation marks | OPEN (human); AI script found none | No | Search the PDFs for `tipping point` and `registry` |
| 9 | Round 4 (R4-01 to R4-26), all sources | AI only | Medium: these frame the strategic argument | Disclose as AI-checked, or confirm a sample (e.g. R4-01, R4-06, R4-18) |
| 10 | VD01: "up to" vs "will spend" vs "more than" $1 billion (Reuters, Fierce not retrieved) | OPEN; the case uses the release wording and notes the variance | No | Disclose |
| 11 | VD19, VD28, VD30: each document as a whole | AI-verified by independent sessions; human check partial (this table) | **Yes, for the Pledge** | Disclose as "AI-verified; human spot-checked as listed" |
| 12 | VD03: 10-K and Q3 full texts not saved locally | Mitigated: the student checked both originals online, with screenshots | No | Disclose or close |
| 13 | VD05 to VD18, VD20, VD23: evidence gaps the case states as unknown, or claims not used | Disclosed in the case (VD23 marked as general background) | No | Already disclosed |
| 14 | A14 (DiMasi): abstract only | Disclosed (T2) | No | Already disclosed |
| 15 | Six URLs returning 403 to automation (checklist §10) | The student opened A12 and Q3 on SEC.gov and Lilly IR; A1, A5 Lilly copy, A23, F09 not reported | No | Optional |
| 16 | R06: repository created from the course template | Strong evidence (93 files byte-identical), not confirmed on GitHub | Yes, before publishing | Check that the GitHub page shows "generated from …" |
| 17 | Commit email `[university email]` in every commit | **Resolved 2026-12-14**: history rewritten to the noreply address (D47) | Done | Keep, or rewrite with `research/git-email-rewrite-procedure.md` (needs your authorization) |

## C. Verification Pledge: what each statement asks, and what the record supports

The Pledge is your statement, not Claude's. Tick only what you can stand behind; anything you cannot affirm fully goes in its "Open items" table.

| Pledge statement | What it asks you to affirm | What the record supports |
|---|---|---|
| 0. Responsibility | You directed the tools, reviewed the output and decided what ships | Decision log D01 to D46; your approvals of all three documents |
| 1. Quotations | You checked quotations against dated sources | You checked the 10-K, Q3, NVIDIA–Lilly and Round 2–3 sources; the A10 audio and Lilly's copy of A5 were not checked. Affirm with that disclosure |
| 2. Numbers | You checked figures, and reviewed the consistency results | Round 1 (11 of 13), with screenshots, plus Section A of this file |
| 3. Debt zero or disclosed | Open AI-knowledge claims are listed | `document_debt_count: 9`; list them in the open-items table (Section B, items 10 to 13) |
| 4. Source gate | The minimum source base was met, and you judged it adequate | `research/source-assessment.md`; your own judgment |
| 5. Bias and gaps | The perspective balance was assessed, and missing voices named | AI assessment, plus the case's own statements of what is missing; your reading (item 7) |
| 6. AI disclosed | Methodology notes are present | Confirmed in all three documents |
| 7. Human judgment | You made every judgment call | Decision log; your direction on VD24 to VD27 |
| 8. Corrections re-checked | Fixes were confirmed by someone other than whoever made them | Independent AI re-verifications 2 to 4 (not human); disclose that they were AI |

Header fields: "Date of last clean `/verify-all` run" is **2026-12-14**, by an independent AI session (`research/verification-report-2026-12-14.md`, then re-verifications 2 to 4). The frozen-package and re-verified-corrections boxes are yours to tick if you accept those reports.
