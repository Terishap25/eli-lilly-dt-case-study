# AI Error Log

Errors produced by AI tools (ChatGPT, Claude, Perplexity, or others) that were caught,
with how each was caught and what was done about it. This is primary evidence for the
**Quality Verification** and **Reflection & Learning** sections of the two-page report.
Per `AGENTS.md`, these are material worth naming, not mistakes to hide.

**Last updated**: 2026-12-14
**Entries**: 25 (E01–E25). E04 is unresolved

## Status as of 2026-12-14

The Perplexity bibliography was checked against retrieved originals for 14 sources
(`source-verification.md`). **Eight entries (E02–E09) came from that check.** The ChatGPT
review could not be checked, because no copy of it is in the repository (see
`ai-usage-log.md`). Sources that were not retrieved (A7, A19, A20, and most of Parts B
and C) were **not examined**: no entry for them means nothing was looked at, not that
they are clean.

Excluded from this log: **disagreements between the starter kit and the assignment**
(the Teaching Note requirement and the default word counts). Those are differences
between documents, not AI errors, so they are recorded in `decision-log.md` D05–D07.

---

## Error types

| Type | Description |
|------|-------------|
| FABRICATION | A quote, number, name, date, or source that does not exist |
| MISATTRIBUTION | A real statement or fact assigned to the wrong person, date, or source |
| DISTORTION | A real fact reshaped: overstated, merged, made neater than the sources support |
| OUTDATED | True once; no longer true as of the case date |
| SPLICE | Separate statements joined inside one set of quotation marks |
| UNSUPPORTED | Plausible, but no source found after a real search (it may be wrong) |
| PROCESS | The AI said it checked something it did not, or reported a check as passed when it could not run |

## How caught

SOURCE-CHECK (compared against a source file) · CROSS-AI (another tool disagreed) ·
STUDENT-KNOWLEDGE · VERIFY-SKILL (a `/verify-*` run) · INDEPENDENT-VERIFIER (a fresh session or another person)

---

## Log

| ID | Date found | Tool that erred | Where (file or prompt) | Error type | What the AI said | What the source says (ID + locator) | How caught | Correction made | Matrix ID |
|----|-----------|-----------------|------------------------|-----------|------------------|-------------------------------------|-----------|-----------------|-----------|
| E01 | 2026-12-13 | Claude Code (Opus 5.5) | `ai-usage-log.md`, milestone 2 entry | FABRICATION (a count stated from memory) | "22 Perplexity prompts" | `research/research-plan.md` contains 25 prompts (`grep -c '^> **Prompt '`) | SOURCE-CHECK (Claude recounted before committing) | Corrected to 25 before commit | — |
| E02 | 2026-12-14 | Perplexity | Bibliography A10 (Cheeky Pint) | MISATTRIBUTION | Attributes "AI has not been all that helpful at that step" to Ricks | The co-host (Patrick) says it, summarizing a third party's argument ("his two claims are…"), then asks Ricks whether he agrees. Ricks answers with the "more complete repository of biological knowledge" passage. Machine transcript, around 2:45–3:26 | SOURCE-CHECK | Not used. Notes file flags it; any quote must go to the correct speaker | C13 |
| E03 | 2026-12-14 | Perplexity | Bibliography A11 (T. Rowe Price) | DISTORTION (unmarked edit inside quotation marks) | "I think it's early innings…"; "investing in this NVIDIA supercomputer to build foundational models for science" | Publisher transcript: "I think we're it's early innings"; "to build, like, foundational models for science". Words removed with no ellipsis or brackets | SOURCE-CHECK | Exact transcript wording recorded in the notes file; use ellipses or brackets if tidied | C13 |
| E04 | 2026-12-14 | Perplexity (possible) | Bibliography A5, a quote marked "verified in release" | FABRICATION? **UNRESOLVED** | "Combining our volume of data and scientific knowledge…" | NVIDIA newsroom copy: "Combining our **volumes** of data…". Lilly's own copy (the URL Perplexity cited) returned 403, so the copies may differ | SOURCE-CHECK | Use "volumes" (the verified copy) until Lilly's copy is checked. **Student**: open the Lilly IR page in a browser and compare | C02 |
| E05 | 2026-12-14 | Perplexity | Bibliography A23 (MELLODDY) | DISTORTION | "a median gain of more than 4% in AUC-PR and 2% in R² for most partners" | "for the majority of those partners, they benefitted with a RIPtoP of more than 4% in AUC-PR and 2% in R2". The metric is relative improvement (RIPtoP), stated for the majority of partners, not as a median | SOURCE-CHECK | Use the paper's wording and metric name | C13 |
| E06 | 2026-12-14 | Perplexity | Bibliography A24 | MISCLASSIFICATION (independence) | "INDEPENDENT"; "the author's affiliation was not captured" | Nature page: author affiliation "Powerhouse Biology, San Carlos, CA, USA". The author recommends functional human data, which is her company's field | SOURCE-CHECK | Registered as INTERESTED | C13 |
| E07 | 2026-12-14 | Web-search tool (AI result summary) | Search for the A5 lab release | MISATTRIBUTION (link) | Listed an NVIDIA "download_pdf" link under the lab-release title | The PDF is a different release (NVIDIA BioNeMo adoption, which is B1). Caught when the PDF text did not contain the lab announcement | SOURCE-CHECK | Registered as B1; the lab release is taken from the newsroom HTML | C09 |
| E08 | 2026-12-14 | **Claude Code** | `research/research-plan.md` prompts 3A-1, 3A-2 and 1D-1 | PROCESS (hindsight risk) | Asked for the Q4 2025 earnings release and call (published Feb 2026), and for Ricks's statements "between October 2025 and February 2026", without marking them as post-decision | The decision date is 2026-01-12. Material from Feb 2026 is retrospective and cannot be used in the narrative | Claude, while mapping the bibliography to the plan | Plan coverage file marks these as retrospective; Q3 2025 used instead | C12 |
| E09 | 2026-12-14 | Perplexity | Bibliography Part E ("How many TuneLab members… Only later figures exist") | UNSUPPORTED (omission) | Says no launch-period membership figure exists | Its own source A16 reports: "about a dozen startups have joined up so far" (attributed to TuneLab head Aliza Apple, Sept 9, 2025) | SOURCE-CHECK | Figure recorded, attributed to Lilly | C06 |
| E10 | 2026-12-14 | **Claude Code** | `research/research-plan-coverage.md` summary line | FABRICATION (a count stated from memory; **second occurrence after E01**) | "ADDRESSED 10 · ADDRESSED-UNCHECKED 4 · PARTIAL 7" | Counting the table's own rows gives 12 · 3 · 6 (total 25) | SOURCE-CHECK (script count before commit) | Corrected. A third instance the same day: "14 of 16 priority sources retrieved" (actually 13 of 16) in `source-verification.md` and `ai-usage-log.md`, caught by listing the items before commit. **Pattern**: summary counts Claude writes are now computed from lists, never typed | — |
| E11 | 2026-12-14 | **Claude Code** | Follow-up candidate list (session working notes) | MISATTRIBUTION (link) | Carried PMC8132984 as Bender & Cortés-Ciriano **Part 1** (DDT 26(2)) | The fetched page is **Part 2** (DDT 26(4):1040–1052, doi:10.1016/j.drudis.2020.11.037) | SOURCE-CHECK (read the fetched page) | Recorded as Part 2 in `research/followup-sources-2026-12-14.md`; Part 1 is unchecked | — |
| E12 | 2026-12-14 | **Claude Code** | `research/followup-sources-2026-12-14.md` (F06 entry and summary table) | MISATTRIBUTION (independence label, from recollection) | Labelled F06 (Bender & Cortés-Ciriano) "INDEPENDENT (academic)", with Bender's industry roles mentioned only as unchecked | The article's author block lists Bender at **AstraZeneca R&D** as well as Cambridge, and its conflict-of-interest statement reads "AB is a shareholder of Healx Ltd. and Pharmenable Ltd." (F06, author information; CoI) | SOURCE-CHECK (affiliation check requested by the student) | Relabelled **INTERESTED** in the registry. The original report keeps the old label with a correction note | — |
| E13 | 2026-12-14 | **Claude Code** | `research/followup-sources-2026-12-14.md`, Area 5 intro; closing chat summary ("Use these as a range") | DISTORTION (proposed merging incomparable figures) | "Report them as a range, not as a single number", over estimates that mix medians and means, capital rates of 8.1–11%, and 2013/2018/2019 dollars | The studies' own methods (F07, F08, F09, A14) define different statistics, stages and bases; see `research/rd-cost-comparison.md` | STUDENT-KNOWLEDGE (requirement 5 of the student's 2026-12-14 instructions) | Replaced by a like-for-like comparison table with permitted pairings | — |
| E14 | 2026-12-14 | **Claude Code** | `sources/reports/2016_DiMasi-…_ABSTRACT-NOTES.md` (draft, before commit) | FABRICATION (detail from memory) | Wrote DiMasi et al.'s page range as "47:20-33" | Europe PMC returned volume 47 but no pages; the page range had not been read from any source | SOURCE-CHECK (Claude re-read its own draft against the retrieved metadata, before commit) | Removed; the citation now says "pages not checked" | — |
| E15 | 2026-12-14 | **Claude Code** | `research/followup-sources-2026-12-14.md` (F03, F04 affiliations) | UNSUPPORTED → partly confirmed (incomplete recollection) | Recalled F03 as CrySyS + Owkin and F04 as AstraZeneca + Helmholtz + AI Sweden | Papers' author blocks also list Cambridge and KU Leuven (F03), and TU Munich and Chalmers (F04). F03 is funded by the MELLODDY IMI2 grant (EU/EFPIA), which the recollection did not mention | SOURCE-CHECK | Registry now uses the affiliations and funding read from the papers. The labels did not change, but the funding detail strengthens F03's INTERESTED label | — |
| E16 | 2026-12-14 | **Claude Code** | `assignment/assignment-compliance.md` R48 (draft, before commit) | FABRICATION (a count stated from memory; **third pattern instance after E01, E10**) | "9 commits pushed" | `git rev-list --count HEAD` gives 7 | SOURCE-CHECK (Claude re-checked its own figure before commit) | Corrected to the computed count | — |
| E17 | 2026-12-14 | **Claude Code** | `research/market-and-analyst-evidence.md` A30 (draft, before commit) | DISTORTION (incomplete summary partly taken from a search summary) | Listed the Q3 2025 analysts' topics as "incretin products, orforglipron, pricing and competition" | Reading the opening of all 14 questions also shows Mounjaro's international ramp, payer rebate changes, M&A and Alzheimer's programmes (A30 transcript) | SOURCE-CHECK | Topic list rewritten from the transcript | — |
| E18 | Claude Code (Opus 5.5) | `case-study/Lilly_Additional_Sources.md` §8, A24 entry (draft, before commit) | FABRICATION (author initial from memory) | "L. Jacobson" | A24 author line: "Rachel DeVay Jacobson" | SOURCE-CHECK (script check of author names after drafting) | Corrected to "R. D. Jacobson" | — |
| E19 | Claude Code (Opus 5.5) | Same file, F09 entry (draft) | FABRICATION (middle initial from memory) | "A. W. Mulcahy" | F09 file header: "Mulcahy A" (no middle initial in the source) | SOURCE-CHECK (same script) | Corrected to "A. Mulcahy" | — |
| E20 | Claude Code (Opus 5.5) | Same file, §3 timeline and §8 A23 entry (draft) | DISTORTION (date) | MELLODDY "published Apr 8, 2024" (the registry file-name date) | A23 text: "2023 Aug 29;64(7):2331–2344" (online date; issue 2024) | SOURCE-CHECK | Timeline uses Aug 29, 2023; citation gives both dates | — |
| E21 | Claude Code (Opus 5.5) | Same file, title block (draft) | FABRICATION (course name assumed) | "ITEC-617, Digital Transformation" | `case-config.yaml` and the assignment PDF page header: "ITEC-617 Information and Technology" | SOURCE-CHECK (compliance pass against the PDF) | Corrected | — |
| E22 | Claude Code (Opus 5.5) | Same file, cutoff note (draft) | PROCESS (hindsight leak) | The cutoff note named a post-cutoff development (the supercomputer coming into service, Feb 2026) while saying such material was excluded | Decision-log hindsight rule: post-2026-01-12 material is quarantined | SOURCE-CHECK (self-review of the draft) | Sentence removed; the note now states only the cutoff | — |
| E23 | Claude Code (Opus 5.5) | Same file, §7.1 item 1 and §2 (draft) | DISTORTION (overstatement) | "Both men also give timelines of several years" (Ricks gives none); "regulators' concern" (one regulator) | A11: Ricks says only "maybe someday"; F01 is a single authority | SOURCE-CHECK (claim-by-claim read of the draft) | Reworded to what each source says | — |
| E24 | Claude Code (Opus 5.5) | Quote-tracing script for the draft | PROCESS (a broken check) | First run reported 79 of 85 quoted spans "unmatched" | The script joined all lines before pairing quotation marks, so it paired marks across lines and tested fragments of prose, not quotations | SOURCE-CHECK (the result was implausible and the extracted spans were inspected) | Rerun per line: 58 spans, 5 unmatched, each resolved by hand (PDF ligature loss ×2, thin space, a heading, one non-quotation in quotation marks, now removed). Had the broken check failed the other way (0 spans), it would have printed a clean result | — |
| E25 | 2026-12-14 | Claude Code (Opus 5.5) | `case-study/Lilly_Additional_Sources.md` §8 (after the first commit of the draft) | DISTORTION (titles typed from recollection) | F11 headline "Sanofi CEO says businesses should stop 'AI washing'"; A5 title without "AI" ("Co-Innovation Lab"); A23 title re-cased | Fortune page: "CEO of pharma giant Sanofi says businesses should stop 'AI washing'"; A5 file: "Co-Innovation AI Lab"; A23 text: title case | SOURCE-CHECK (final read-through before presenting the draft) | Corrected in a follow-up commit; only bibliography titles affected | — |
