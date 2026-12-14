# Re-verification 4: check of the correction round to the Additional Sources (commit 4273104)

Verifier: fresh AI subagent (Claude); did not author or edit the document or the corrections. This is AI verification, not human verification.

Date: 2026-12-14 (finished about 10:24 EST). Scope: `case-study/Lilly_Additional_Sources.md` only, diff 5eb9c9e → 4273104, tested against the eight findings in `research/reverification-3-report-2026-12-14.md`. The claim under test: findings 1, 2, 3, 4, 5 and 8 are restored, findings 6 and 7 are accepted, and the offsetting cuts remove only information that is duplicated elsewhere.

## Frozen fingerprints

| | Start | End |
|---|---|---|
| `git rev-parse HEAD` | 42731046ea3bfb0b0a4c9df0be1f85279ee47bdd | 42731046ea3bfb0b0a4c9df0be1f85279ee47bdd |
| `wc -w case-study/Lilly_Additional_Sources.md` | 5045 | 5045 |
| SHA-256 of the file | e9a00dc8…3815043 | e9a00dc8…3815043 |

Nothing changed, so the report stands. The working-tree copy of the file is byte-identical to `4273104` (checked with `cmp`). Other files in the working tree were already modified or untracked when this check started (`PROJECT_CONTEXT.md`, `assignment/assignment-compliance.md`, `research/decision-log.md`, `research/two-page-report.md`, `verification-debt.yaml` and two untracked research files). They were out of scope and were not read.

## Method

1. Read the full diff with `git diff --word-diff 5eb9c9e 4273104` (10 hunks) and the line diff, and classified every insertion and removal.
2. Found the B1 file through `sources/Source_Registry.md` (`sources/news/2026-01-12_NVIDIA_BioNeMo-adoption-release_B1.pdf`), extracted its text with macOS PDFKit through a Swift script, and compared it with the restored wording.
3. For each cut, searched the new document, and where needed the Main Case and Technical Supplement, for the same information.
4. Ran a script that extracted every double-quoted span from 19d91b8, 5eb9c9e and 4273104 (curly quotes and whitespace normalized), checked that each span in 4273104 matches a span in 19d91b8, and listed spans that were lost or added.
5. Ran a script over every bracketed ID in §§1–7 and checked it against the `**[ID]**` entries in §8, looking for undefined and duplicate IDs. The same script counted the column separators in every markdown table.
6. Counted §8 entries by group and compared them with the §2 totals.
7. Counted words with scripts. Extracted the exported PDF's text with PDFKit (Swift). Python with pyobjc was not available, because neither `python3` nor `/usr/bin/python3` can import `Quartz`.

## Findings

### A. Restorations of the re-verification 3 findings

1. **Finding 1, §7.3 item 1 [B1]: landed and supported. Severity: none.** The new text says NVIDIA "described the lab as following 'the buildout' of Lilly's supercomputer and building beyond this 'existing footprint'". The B1 PDF says: "Standing up this co-innovation lab follows the buildout of Lilly's NVIDIA DGX SuperPOD™ and AI factory, the most powerful in biopharma. The new initiative expands beyond this existing footprint …". Both quoted words are verbatim. The text outside the quotation marks is a fair paraphrase:
   - "Lilly's supercomputer" stands for "DGX SuperPOD and AI factory".
   - "building beyond" stands for "expands beyond".

   The label "an interested party" is kept. The wording is identical to the 19d91b8 version.
2. **Finding 2, §6 Reuters/Fierce Biotech "not retrieved": landed. Severity: none.** The restored sentence, "Press reports using other wording (Reuters and Fierce Biotech) were not retrieved.", is shorter than the original. It drops the date, Jan. 12, 2026. It also drops the clause saying that neither $1 billion figure states Lilly's share or spending, but that clause survives in §5.1, §7.3 item 2 and the §6 "Author's analysis" line. This explicit "not retrieved" statement is now back in the document.
3. **Finding 3, §4.6 Hudson / chief digital officer: landed. Severity: none.** "Hudson rejects delegating AI strategy to a chief digital officer" is back, so "The contrast" has a referent again. It is consistent with the Technical Supplement's statement citing [F10]. The [F10] source text was not re-read in this pass.
4. **Finding 4, closing methodology note: landed in substance. Severity: none.** "and, in the same session, checked quotations and figures by script" restores the disclosure that the compiler checked itself. The phrase "against source files" was not restored to the note. The header still says "Quotations and figures were traced to source files", so this is not a loss. The note still points to `research/` rather than naming the report files, which is acceptable.
5. **Finding 5, §2 "nine Lilly documents": landed, with a small residual ambiguity. Severity: none to minor.** The text now reads "nine Lilly releases, filings, transcripts and interviews". That describes the types correctly. Four of the nine ([A30], [A10], [A11], [A25]) are third-party productions of Lilly speakers, and "Lilly transcripts and interviews" could still be read as Lilly-produced. The §8 entries label them correctly ("COMPANY speaker"; Motley Fool Transcribing), and the meaning is now close to the 19d91b8 wording ("Lilly material").
6. **Finding 8, §5.2 "different periods and methods": landed. Severity: none.** "The benchmarks come from studies with different periods and methods." is back, word for word as in 19d91b8.
7. **Findings 6 and 7: not restored, as the author stated.** Both were minor in re-verification 3, and the author's decision to accept them is consistent with that.

### B. Offsetting cuts

8. **Cutoff sentence, "so readers face the decision as it stood that day": none.** This is framing. The cutoff date and the rule "Nothing published after that date is used" remain.
9. **§1 opening sentence, "This file is the evidence base for the Main Case and the Technical Supplement": none to minor.** This is orientation, not evidence. No other sentence in this document now says which documents it supports. The title block and §8 still make its role clear.
10. **Timeline row, "Nov 11, 2025 | Ricks podcast interview published (Cheeky Pint) | [A10]": minor (navigation loss, not evidence loss).** The date survives in the §4.3 attribution line ("published November 11, 2025 [A10]") and in the §8 [A10] entry. However, after this cut and the earlier 5eb9c9e cut of the Oct 28 row, [A10] no longer appears anywhere in the §3 timeline. That evidence is one of only two items on whether the supercomputer was finished, and it matters for §7.3 item 1. A reader who uses only the timeline will not see it.
11. **§5.3 pointer to `research/rd-cost-comparison.md`: none.** This is an internal working file, not evidence. The §5.3 table and the bold "not a range and must not be averaged" warning remain.
12. **§6 change to the footnote rule: no change.** That hunk only restored text (finding 2).
13. **§7.1 item 3, "No test of TuneLab was found.": none.** It survives in §2 "Not found" ("a published audit or test of TuneLab's security"), §5.5 ("None tested TuneLab …"), and §7.3 item 4, which asks the same question. It also survives in the following sentence of item 3, through the word "other systems". The "not found" statement is still explicit in §2 and §5.5.
14. **§7.2, bullets converted to prose: none.** The text is identical apart from the removed list markers. All four limitations are present: no Rau interview; A12/Q3 read through structured data, with IPR&D and capex unverified; A14 abstract only, F03/F04 tables in part, and Bender Part 1 not checked; and Fuchs's dates unconfirmed. The heading and the blank line before the paragraph are intact.
15. **§7.3 item 7, "A peer has chosen CEO leadership [F10].": none.** It survives in the §3 timeline row (Sep 12, 2025, "Semafor profile of Sanofi's CEO-led AI governance [F10]"), the §8 [F10] annotation ("CEO-led AI governance at Sanofi"), and the restored §4.6 sentence.
16. **[F13] annotation, ownership detail removed ("owned and operated by a company funded by the Foundation and Denmark's state investment fund"): minor.** The INTERESTED label, the date, the 1,528 H100 count and "offered to outside customers" are kept. The ownership detail now appears nowhere in this document, and it was the only stated reason for the INTERESTED label. It survives in the Technical Supplement (line 39) and in `sources/Source_Registry.md` (F13 row, which names DCAI, the Foundation and EIFO). [F13] is not cited in §§1–7 of this document, so no claim here depends on it. This is a loss of context for a label, not a loss of evidence.

### C. New defects from the correction round

17. **Quotations: no change. Severity: none.** 19d91b8, 5eb9c9e and 4273104 each contain 79 double-quoted spans. Every span in 4273104 is identical to a span in 19d91b8. No span was lost or added compared with either earlier version.
18. **Citations: no defect. Severity: none.** §§1–7 use 32 distinct IDs, and all of them are defined in §8, which has 35 entries and no duplicates. F12, F13 and F14 are defined in §8 but not cited in §§1–7; that was already the case before (see re-verification 3, finding 11). The only claims the round put on a new citation were the restored B1 wording (finding 1 above) and the restored [F10] context; both are supported or consistent.
19. **Tables: well formed. Severity: none.** There are six tables, and each has a constant column count. The timeline has 3 columns and now 16 data rows (17 before, minus the Nov 11 row).
20. **§2 counts versus §8: consistent. Severity: none.** §8 lists 35 entries:

    | §8 group | Entries |
    |---|---|
    | Lilly and its partners (A1, A2, A3, A5, B1, A12, Q3, A30, A10, A11, A25) | 11 |
    | Trade press | 2 |
    | Peers | 3 |
    | Regulators | 4 |
    | Research | 12 |
    | Analysts | 3 |

    §2 regroups these as follows:
    - Lilly-related, 12: 9 Lilly, 1 vendor (A2) and 2 trade press.
    - Industry, 23: 4 regulators, 12 research, 3 analysts, 3 peers and NVIDIA (B1).

    The total is 35, and the "Not retrieved" list still has 11 IDs. One pre-existing observation, not new: §8 files B1 under "Lilly and its partners", while §2 counts it under industry. The counts reconcile either way.

## Word count (limit 5,000)

| Measure | 19d91b8 | 5eb9c9e | 4273104 (current) |
|---|---|---|---|
| Markdown tokens containing a letter or digit | 4,952 | 4,571 | **4,555** |
| Raw `wc -w` | 5,510 | 5,069 | **5,045** |

**PDF** (`exports/Poudel_ITEC617_Lilly_3_Additional_Sources.pdf`, last changed in commit 4273104): text extracted with PDFKit through Swift. It comes to **4,883** by whitespace count and **4,803** alphanumeric tokens. The extracted text reflects the correction round: these phrases are present:
- "Hudson rejects"
- "periods and methods"
- "Fierce Biotech"
- "in the same session"
- "Lilly's supercomputer"
- "transcripts and interviews"

These are absent:
- "A peer has chosen"
- "No test of TuneLab"
- "evidence base for the Main"
- "rd-cost"
- "state investment"

The markdown alphanumeric count and both PDF counts are under 5,000. **The raw `wc -w` count of the markdown file (5,045) is still over 5,000**, because it counts table pipes, `---` and `>`. Which measure the course applies is the author's decision. The correction round reduced the alphanumeric count by a net 16 words.

## Counts examined

- Diff hunks: 10 of 10 classified. That is 6 restorations and 9 cuts or format changes, including the §7.2 conversion.
- Quoted spans: 79 in each of 3 versions, all compared by script.
- Restored wording checked against a source file: 1 (B1). The other restorations were compared against their 19d91b8 text, not against sources.
- Bracketed IDs: 32 used and 35 defined.
- Tables: 6.
- §8 entries counted by group: 35.

## What was NOT examined

- Quotations were not re-traced to source files, apart from B1. The check here is that no quoted span changed since 19d91b8. The 19d91b8 quotations were spot-checked in earlier passes.
- [F10] was not re-read to confirm the restored "Hudson rejects delegating AI strategy to a chief digital officer". It was checked only for consistency with the Technical Supplement and with the 19d91b8 text.
- Parts of the document the correction round did not touch were not re-verified, including the §5 figures.
- The PDF's visual layout and rendering were not checked, only its extracted text.
- No links were checked.
- The Main Case and Technical Supplement were not reviewed, apart from the targeted searches above.
- The other modified working-tree files were not read.
