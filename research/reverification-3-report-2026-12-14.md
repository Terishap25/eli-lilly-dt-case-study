# Re-verification 3: targeted check of the Additional Sources trim (commit 5eb9c9e)

Verifier: fresh AI subagent (Claude); did not author or edit the document. This is AI verification, not human verification.

Date: 2026-12-14. Scope: `case-study/Lilly_Additional_Sources.md` only, diff 19d91b8 → 5eb9c9e. Instruction under test: "remove redundant commentary, not substantive evidence; do not alter quotations."

## Frozen fingerprints

| | Start | End |
|---|---|---|
| `git rev-parse HEAD` | 5eb9c9e1e6573500684bad78d41ae81a232826f5 | 5eb9c9e1e6573500684bad78d41ae81a232826f5 |
| `wc -w case-study/Lilly_Additional_Sources.md` | 5069 | 5069 |

Unchanged; the report stands. Note: other files in the working tree (`PROJECT_CONTEXT.md`, `assignment/assignment-compliance.md`, `research/decision-log.md`, `research/two-page-report.md`, `verification-debt.yaml`, two untracked research files) were already modified/uncommitted at the time of checking. They were outside scope and not read; the target file had no uncommitted changes.

## Method

1. Read `git diff --word-diff 19d91b8 5eb9c9e` for the file in full (11 hunks) and the full new text.
2. For each removal or rewrite, searched the new document (and, where relevant, the Main Case and Technical Supplement) for surviving statements of the same information.
3. Quotation comparison by script: extracted every double-quoted span from old and new versions; checked each new span is identical to, or a substring of, an old span; listed any old spans that disappeared.
4. Spot-checked quotations in changed areas against source files (text normalized for whitespace, curly quotes and dashes; PDFs extracted with macOS PDFKit).
5. Citation check by script: every `[ID]` in §§1–7 against the `**[ID]**` entries in §8; IDs used in the Main Case and Technical Supplement against §8.
6. Recounted §2 categories against §8; checked every markdown table has a constant column count.
7. Word counts by script; PDF text extracted with PDFKit.

## Findings

1. **§7.3 item 1, NVIDIA's "buildout" / "existing footprint" [B1]: meaning thinned. Severity: minor.** Old: NVIDIA "described the lab as following 'the buildout' of Lilly's supercomputer and building beyond this 'existing footprint'." New: NVIDIA "referred to 'the buildout' and an 'existing footprint'." Both quoted words are in B1 (`sources/news/2026-01-12_NVIDIA_BioNeMo-adoption-release_B1.pdf`: "Standing up this co-innovation lab follows the buildout of Lilly's NVIDIA DGX SuperPOD™ and AI factory ... The new initiative expands beyond this existing footprint"), so the citation still supports the claim and the "interested party" label is kept. But the rewrite drops what was built out and what the footprint is, which is the point of the evidence for the question "was it operating?". The Main Case (line 80) still has the fuller form, so there is no contradiction. A reader of this document alone gets a less informative statement.
2. **§6, Reuters / Fierce Biotech "not retrieved" statement removed: substantive loss. Severity: minor.** The removed sentence said that press reports using other wording (Reuters and Fierce Biotech, Jan. 12, 2026) were not retrieved, and that neither $1 billion figure states Lilly's share or any amount spent. The "share" and "not spending" points survive (§5.1 "split not stated", "a ceiling ... not spending"; §7.3 item 2). The press-report caveat survives only as bare IDs (A19, A20) in the §8 "Not retrieved" list, which does not say these reports exist with different wording ("will spend", "more than $1 billion" per `sources/Source_Registry.md`). Neither the Main Case nor the Supplement mentions them. This "not retrieved" statement is now only implicit.
3. **§4.6, Hudson / chief-digital-officer analysis removed: substantive loss. Severity: minor.** The deleted sentence "Hudson rejects delegating AI strategy to a chief digital officer" was the link that gave "The contrast" (still in the next sentence) something to refer to. The quotation "You don't delegate the revolution." [F10] and §7.3 item 7 remain, and the Technical Supplement (line 45) still says Hudson considers peers who delegate AI strategy to a digital officer mistaken [F10]. In this document, "The contrast" now has no explicit referent.
4. **Closing AI-methodology note: self-check disclosure weakened. Severity: minor.** Old: quotations and figures "were checked by script against source files by the same session"; the student/ChatGPT review "relied on the draft, not on re-reading of the original sources." New: Claude Code "compiled this document and checked quotations and figures by script"; the student and ChatGPT "reviewed a draft without re-reading the sources." It still says the compiler did the script check, but the phrases "against source files" and "by the same session" are gone. AGENTS.md treats the same-session disclosure as material. The names of the verification report files were also replaced by "(reports in `research/`)". The reports do exist there.
5. **§2, "nine Lilly documents": slight overstatement of provenance. Severity: minor.** Old: "nine are Lilly material (releases, filings, an earnings-call transcript, executive interviews)." Four of the nine are third-party productions of Lilly speakers: [A30] Motley Fool transcript, [A10] Cheeky Pint, [A11] T. Rowe Price, [A25] ICE. "Documents" reads as Lilly-authored. The §8 entries label them correctly ("COMPANY speaker", "Motley Fool Transcribing"), so this affects wording, not data.
6. **§4.4, F04 note removed ("three of the five authors are at AstraZeneca. The study did not test TuneLab."): mostly redundant. Severity: minor.** It survives as "INTERESTED (AstraZeneca authors)" in §5.5 and "None tested TuneLab" (§5.5) / "No test of TuneLab was found" (§7.1 item 3). Only the "3 of 5" proportion is lost; the Source Registry still has it.
7. **§8 annotations trimmed: minor detail loss. Severity: minor/none.** [A1] lost "its federated design" (federation still covered by [A2] and §7.1 item 3). [A3] lost "under construction" ("is building" is still quoted in §3 and §4.3). [A11] lost "in an investor's venue" (the venue is named T. Rowe Price, and the COMPANY speaker label is kept). [F13] lost "A contrasting model of compute access" (author framing). No independence label or "Restricted"/"Excerpts only"/"Abstract only" caveat was removed.
8. **§5.2, "The benchmarks come from studies with different periods and methods" removed. Severity: minor.** The row "taken from separate earlier studies the authors cite" survives, but "different periods and methods" does not appear elsewhere. The Jacobson "established targets" sentence removed with it is redundant (§3 Jun 4, 2025 row; §7.1 item 2).
9. **The following removals were redundant: the information survives elsewhere. Severity: none.**
   - Header: "the student and ChatGPT reviewed an earlier draft" → closing note.
   - §2 parentheticals → §8 groupings.
   - Timeline rows for RAND [F09], Deloitte [A27], and IQVIA [A28] and [A29] → §5.3, §5.4 and §8 with dates.
   - Oct 28 row "A Ricks interview is recorded around this date [A10]" → §4.3 attribution.
   - Oct 30 row "No AI topic appears in the call transcript [A30]" → §6.
   - "Type" column → §8 labels.
   - §4 "with titles as printed".
   - §4.1 note: "could not be" became "was not retrieved". This matches §8 [A5].
   - §4.7 Deloitte title → §8 [A27].
   - §4.7 FDA note: "regulatory, scientific or internal" became "other validation requirements", and the "not examined" caveat is kept.
   - §5.3 "differ in sample, base year and capital-cost rate" → the table's Basis column.
   - §6 "GLP-1s lift industry returns [A27]" → §5.4 IRR rows.
   - §6 NVIDIA partners rewrite. B1 supports it: the Lilly lab is announced inside the BioNeMo adoption release alongside Thermo Fisher. It is consistent with Main Case line 64 and Technical Supplement line 48.
   - §7.1 item 1 "Different settings, two months apart": the dates are in the §4 attributions.
   - §7.1 item 6 "they are not a range" → bold statement in §5.3.
   - §7.2 "Lilly-specific evidence is mostly COMPANY-sourced; [A16] and [A26] relay Lilly's information" → §2 and §8.
   - §7.2 "Executive quotations come from transcripts, not audio; [A10] covers four minutes" → §4 "Quotation sources" paragraph.
   - §7.3 item 6 rewording: same question.
10. **Quotations: no change. Severity: none.** Old and new versions each contain 79 double-quoted spans. Every new span is identical to an old span, and no old span was removed. There were no substring truncations either: "the buildout" and "existing footprint" were already quoted separately in the old text.
11. **Citations: no defect introduced. Severity: none.** §§1–7 use 32 source IDs. All are defined in §8 ("B300" matched the pattern but is a GPU name, not a citation). F12, F13 and F14 are defined in §8 but not cited in §§1–7. That was already the case before the trim, and the Main Case and Supplement do cite them. Every ID used in the Main Case and Technical Supplement is defined in §8. No claim was moved onto a citation that does not support it. Checked: §7.3 item 1 [B1], §6 NVIDIA partners [B1], §6 "$300 billion a year" [B1], and §4.6 "Author's analysis" label, which now also covers "these are a competitor's claims". That is a characterization, not a source finding, so the label is appropriate.
12. **§2 counts and tables: consistent. Severity: none.** §8 lists 35 sources. Lilly-related: 9 Lilly (A1, A3, A5, A12, Q3, A30, A10, A11, A25), 1 vendor (A2) and 2 trade press (A16, A26), for 12. Industry: regulators 4 (A13, F01, F12, F14), research 12 (A22, A23, A24, A14, F02–F09), analysts 3 (A27–A29), peers 3 (F10, F11, F13) and NVIDIA 1 (B1), for 23. The 13 not cited are 11 not retrieved plus A31 and A32. All six markdown tables have a constant column count; the timeline is 3 columns with a 3-column separator and 17 data rows.

## Word count

| Measure | Old (19d91b8) | New (5eb9c9e) |
|---|---|---|
| Markdown tokens containing a letter or digit | 4,952 | **4,571** |
| Raw `wc -w` (counts table pipes, `---`, `>` etc.) | 5,510 | **5,069** |

The trim removed 381 alphanumeric tokens, which matches the commit message. Against the 5,000-word limit, the alphanumeric count is under it. **The raw `wc -w` count (5,069) is over it**, because of markdown table syntax. Which count the course applies is the author's call.

**PDF** (`exports/Poudel_ITEC617_Lilly_3_Additional_Sources.pdf`, last changed in commit 5eb9c9e): text extracted with macOS PDFKit. It comes to **4,940** by `wc -w` and **4,856** alphanumeric tokens. The PDF count is higher than the markdown alphanumeric count because URLs and hyphenated words break across lines, and page and table artifacts add tokens. The extracted text reflects the trimmed version: "verified and are not cited" and "an interested party, referred to" are present; "RAND study and release", "Hudson rejects" and "three of the five" are absent.

## What was examined (counts)

- Diff hunks reviewed: 11 of 11; every removal or rewrite was classified.
- Quoted spans compared old vs. new: 79 / 79.
- Quotations spot-checked against source files: **19**, all matched. One match has a caveat: in [A22] "preliminary analysis", the PDF extractor dropped the "fi" ligature ("eld", "con rmed"). That is an extraction artifact; the rest matches. The 19 checks:
  - [A5] Ricks
  - [A3] Fuchs and "is building" (against the NOTES excerpt file, since the full text was not saved)
  - [A22] "preliminary" and "likely to change substantially"
  - [F11]
  - [A11] "early innings"
  - [A2]
  - [F04]
  - [A26] mandate and "alongside"
  - [A27]
  - [A13]
  - [A10] "done by the end of the year"
  - [B1] "the buildout", "existing footprint" and "$300 billion a year"
  - [F10]
  - [A12] (against the NOTES file)
- Citation IDs: 32 used in §§1–7 and 35 defined in §8. All IDs used in the Main Case and Technical Supplement were checked against §8.
- Tables checked for structure: 6.

## What was NOT examined

- Unchanged parts of the document were not re-verified beyond the ID and table checks. That includes the §5 figures, which this trim did not touch apart from §5.2 and §5.3 commentary.
- [A3] and [A12] quotations were checked only against the committed NOTES/excerpt files, not against the original releases or the filing.
- No audio was checked.
- The visual layout of the PDF, and whether its page and table rendering is correct, was not checked. Only extracted text was.
- Web URLs were not checked: no link verification.
- The other modified working-tree files were not checked.
- The whole Main Case and Technical Supplement were not re-checked. Only the statements touched by this trim were compared.
