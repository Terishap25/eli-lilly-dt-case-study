# Final submission checklist (ITEC-617, Eli Lilly case)

Order matters: steps 7–9 cannot be undone easily, and step 8 must come last before upload. "Student" items are actions only the student can take; Claude will not perform or attest to them. Requirement IDs refer to `assignment/assignment-compliance.md`.

| # | Step | Who | Requirement | Status |
|---|---|---|---|---|
| 1 | Read `READING_A_CASE.md`, then read the three case PDFs in `exports/` yourself, checking a sample of quotations and figures against `sources/` | Student | R42–R44 (your own judgment) | ☐ |
| 2 | Write report §3 (Reflection & Learning: AI lessons, strategic insights about Lilly, ITEC-617 themes) and the "What I would do differently" bullet in §4; replace the bracketed [Student] notes in §2 with what you checked personally; add the submission date | Student | R50–R54, R78–R81 | ☐ |
| 3 | Fit the report to **two pages** and export it as a PDF | Student (Claude can export once the text is final) | R50, R81 | Exported 2026-12-14 (2 pages, 11.0 pt), pending approval of the §2 statement |
| 4 | Complete and sign `VERIFICATION_PLEDGE.md`. Fill in only what you can affirm yourself. Statements 1, 2 and 8 describe checks *you* made; so far the source-level checks were done by AI sessions, so either do your own spot checks (step 1) or annotate those statements. Use the open-items table for VD01, VD19, VD28, VD30 and any others you choose to disclose | Student | R46, R75 | ☐ |
| 5 | Give Claude the **Canvas file names** so the PDFs in `exports/` can be renamed (provisional names: `Poudel_ITEC617_Lilly_1_Main_Case.pdf`, `…_2_Technical_Supplement.pdf`, `…_3_Additional_Sources.pdf`) | Student (names); Claude (renaming) | R49 | ☐ |
| 6 | Decide on the commit email: run `research/git-email-rewrite-procedure.md` (with Claude, after a backup) **or** leave the university address in history. Must be decided **before** step 8 | Student | R61 | ☐ |
| 7 | Final commit and push, including the signed Pledge and the final report (if you keep a copy in the repository) | Claude, on your instruction | R55 | ☐ |
| 8 | Check on GitHub that the repository page shows "generated from" the course template (D32); then make the repository **public** (Settings → Danger Zone → Change visibility) | Student | R56, D32 | ☐ |
| 9 | Open the repository link in a private/incognito window: check README, the three documents, `ai-usage-log.md` and the Pledge all load | Student | R57 | ☐ |
| 10 | Open the six URLs that returned 403 to automated checks in a normal browser and confirm each shows the cited document (list below) | Student (optional; quality practice, not a PDF requirement) | §D practice | ☐ |
| 11 | Upload to Canvas: two-page report PDF, case PDF(s), repository link, as the Canvas page instructs | Student | R59 | ☐ |

## Six URLs for manual browser checks

These returned HTTP 403 to the automated link check, which is inconclusive rather than broken. Open each in a normal browser and confirm it shows the cited document.

| ID | URL | Expected content |
|---|---|---|
| A1 | https://investor.lilly.com/news-releases/news-release-details/lilly-launches-tunelab-platform-give-biotechnology-companies | Lilly TuneLab release, Sept. 9, 2025 |
| A5 (Lilly copy) | https://investor.lilly.com/news-releases/news-release-details/nvidia-and-lilly-announce-co-innovation-ai-lab-reinvent-drug | Lilly's copy of the Jan. 12, 2026 lab release. Already labelled "not retrieved". If it opens, you may compare Ricks's wording (VD02) |
| A23 | https://pubs.acs.org/doi/10.1021/acs.jcim.3c00799 | MELLODDY paper, *J. Chem. Inf. Model.* |
| F09 | https://www.rand.org/news/press/2025/01/07.html | RAND release on drug-development costs, Jan. 7, 2025 |
| A12 | https://www.sec.gov/Archives/edgar/data/59478/000005947825000067/lly-20241231.htm | Lilly 10-K for fiscal 2024 |
| Q3 | https://www.sec.gov/Archives/edgar/data/59478/000005947825000251/q325lillysalesandearningsp.htm | Lilly Q3 2025 results (8-K Ex. 99.1) |

## Verification position to preserve (do not overstate)

- Source-level verification: **AI verification** (one same-session check, independent AI passes, targeted rechecks), plus **human verification recorded on 2026-12-14**: Round 1 (11 of 13, with screenshots), Round 2 (19 of 32) and Round 3 (21 of 23), confirmed by source group. Consolidated in `research/final-verification-status.md`.
- VD19, VD28 and VD30 stay open as human-verification limitations. VD01 (A19/A20 wording) remains unverified.
- Nothing has been published or submitted. The repository is private.
