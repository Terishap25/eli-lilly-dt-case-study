# Re-verification of the correction round (F01–F17)

**Verifier: independent AI session (did not author or correct the documents). AI verification, not human verification.**

- Date: 2026-12-14
- Scope: the correction round in commit `602b919` (parent `7343535`), checked against the findings in `research/verification-report-2026-12-14.md` and against the source files in `sources/` (including `sources/_restricted/`). PDFs were re-extracted to the session scratchpad; B1 was also checked against the existing extraction.
- Nothing was edited except this report.
- Out of scope: changes outside `case-study/` (`README.md`, `research/two-page-report.md`, and the uncommitted working-tree edits to `verification-debt.yaml`, `research/ai-error-log.md` and `research/verification-matrix.md` that appeared during the run). None of them touches the documents checked here.

## 0. Frozen state

| File | `wc -w` start | Word tokens start | `wc -w` end | Word tokens end | MD5 start = end |
|---|---|---|---|---|---|
| `case-study/Lilly_Additional_Sources.md` | 5,483 | 4,925 | 5,483 | 4,925 | yes (`2d50f71e…`) |
| `case-study/Lilly_Main_Case.md` | 2,955 | 2,944 | 2,955 | 2,944 | yes (`fcde98dd…`) |
| `case-study/Lilly_Technical_Supplement.md` | 1,493 | 1,464 | 1,493 | 1,464 | yes (`4af3d8c8…`) |

"Word tokens" means whitespace-delimited tokens that contain a letter or digit. The documents did not change during the run, so **this report is not void**.

## 1. What was examined

- **Hunks.** `git diff 7343535 602b919 -- case-study/` produced 21 hunks at the default 3-line context (28 at 1-line context): Additional Sources 16, Main Case 5, Supplement 7 at 1-line context. Every changed line was read.
- **Quotation spans.**
  - A script extracted all 125 quoted spans in the current documents. That is the same total as the first report.
  - 23 of them sit on lines the round changed. Four of those are new spans: "the buildout" (Main L80; Additional Sources L294), "existing footprint" (Additional Sources L294) and "AI washing," (Supplement L45, moved).
  - All 23 were searched in the normalised source corpus: 22 matched automatically. The 23rd, the BCG span (Main L58), is unchanged; it is present in the A22 PDF (extraction L101–103), and the automatic match failed only because the extraction dropped the "fi" ligatures.
  - Each changed span was also read in context, for speaker and scope.
- **New or changed citations.** Every new or changed citation was checked against its source: B1, A16 (restricted L51 and L53), A10 (restricted L43–44), A22, Q3 (L416), A3 notes, A1, F14, A28 and the Source_Registry entries for A7, A19 and A20.
- **Hindsight.** No new citation is dated after January 12, 2026. B1 and A5 are dated January 12, 2026; everything else predates them.

## 2. Status of findings F01–F17

| Finding | Status | Evidence |
|---|---|---|
| F01 (Main §7, "not reported as operational") | FIXED | Main L80 now reads: NVIDIA "described the lab as following 'the buildout' of Lilly's supercomputer, without saying when it entered service [B1]". B1 L44 says "follows the buildout of Lilly's NVIDIA DGX SuperPOD™ and AI factory". Calling it the "supercomputer" is supported by A5, which calls it "Lilly's previously announced AI supercomputer". The quotation is exact. |
| F02 (Additional Sources §7.3, "No pre-cutoff source … confirms completion") | FIXED | L294 now quotes B1's "the buildout" and "existing footprint" (B1 L44–45, exact) and labels the release as an interested party's description. "No source gives a date it entered service" holds for A3 notes (L25), A5 and B1. A10 gives only an expected date ("end of the year"). |
| F03 (Ricks's ASR remark generalised) | FIXED | Main L58 now scopes the remark to "small molecules designed to act on hard-to-drug receptors such as the one GLP-1 engages", which matches A10 L43–44. It also adds A16's report that several AI-discovered drugs had entered clinical testing and one fell short (A16 L53, accurate). The unqualified version is removed from Main §7, and Additional Sources L82 is scoped the same way. |
| F04 (A25 wording in quotation marks) | FIXED | The quotation marks around "tipping point" (L83, L261) and "AI registry" (L132) are removed. L261 is labelled "edited transcript, paraphrased". No A25 span remains in quotation marks anywhere, so the L61 statement "[A25] … is paraphrased only" is now true. |
| F05 (IQVIA qualifier dropped) | FIXED | Supplement L15 adds "excluding the pandemic peaks of 2020 and 2021". The source (A28 L27) says "Excluding the 2020 and 2021 heights seen during the pandemic". The paraphrase is faithful and sits outside the quotation marks. |
| F06 (Q3 cited for A3 substance) | FIXED | Main L48: "developed in partnership with NVIDIA [Q3]" is supported by the Q3 release title at L416 ("Lilly partners with NVIDIA to build…"). "Offered through TuneLab [A3]" matches A3 notes L16. |
| F07 (narrowness explanation) | FIXED | Folded into the F03 fix: "The BCG count and Ricks's remark address different questions." |
| F08 (BLA cited to F14) | PARTLY FIXED | The glossary (Supplement L59) now marks the BLA definition *(general background)*: fixed. In Supplement L54, however, "(or, for biologics, a BLA)" still sits immediately before [F14], which never mentions BLAs. Small residual; see N05. |
| F09 (uncited background in the Supplement) | FIXED | All five items are now either marked or cited. "Generative…" (L25) is marked. L39 and L54 carry a "*(General background.)*" lead-in. "GPU counts…" (L39) is marked. Federated learning (L62) now cites [A16], whose L51 describes models trained on local nodes with updates sent to a central server, which supports the definition. See N04 on the scope of the lead-in markers. |
| F10 (absence statements) | PARTLY FIXED | The Main header (L6) adds: "Statements that something was not disclosed refer to the sources reviewed." The individual statements are unchanged: "no independent source assessed them" (L36), "No independent test of its privacy protections was available" (L46), "No independent test of TuneLab was available" (L60). The convention covers them only loosely, because it speaks of "not disclosed" while these speak of "no test" or "no source". Acceptable if the author judges the convention sufficient. |
| F11 ("28 years") | FIXED | Main L32 now reads "By early 2025 Ricks had spent 28 years at Lilly". |
| F12 (A3/A12 quotations rest on excerpt notes) | PARTLY FIXED | The Main header now says that quotations from "the supercomputer release and the 10-K" come "from research-tool excerpts": fixed for the Main Case. Additional Sources L61 still says "Release, filing and article quotations are verbatim from the source text", with no excerpt caveat, although five A3/A12 spans in that document rest on excerpt notes. L286 mentions only that A12 and Q3 were read through a web tool. |
| F13 (A7, A19, A20 unidentifiable) | FIXED | The brackets are removed and the sources are named in text: "Reuters and Fierce Biotech, January 12, 2026" (L247) and "a December 2024 McKinsey interview" (L285). Both match Source_Registry L67, L97 and L98. |
| F14 (source count 32 vs 35) | FIXED | L25 now says 35 = 12 Lilly + 23 industry (regulators 4, research 12, analysts 3, peers 3, NVIDIA 1). Recounted against §8: Lilly section 9 + A2 + A16/A26 = 12; regulators A13/F01/F12/F14 = 4; research 12; analysts A27–A29 = 3; peers F10/F11/F13 = 3; B1 = 1. Total 35. The §8 headings were reorganised to match. "Thirteen registered sources are not cited" = 11 not retrieved + 2 not verified. |
| F15 (cost estimates framed as a range) | FIXED | L279 now reads "The headline academic estimates include a $708 million median [F09] and a $2,558 million mean [A14], on different bases …; they are not a range." |
| F16 (mixed British and American spelling) | FIXED | A grep for organis-, capitalis-, commercialis-, centre, programme, favour and similar returns only proper names ("Deloitte Centre for Health Solutions") and ordinary words ("organisms", "realistic", "emphasis"). The changed words ("Organizational", "capitalized", "commercializes", "centered", "program", "favor") are now American. |
| F17 (word limits on raw `wc -w`) | PARTLY FIXED / author's call | The Supplement is now within its limit on both counts (1,493 `wc -w`; 1,464 tokens). Additional Sources grew to 5,483 `wc -w` (from 5,411) and 4,925 tokens. It is within the 5,000 limit on tokens but 483 over on raw `wc -w`. The counting method is the author's decision. |

**Totals: FIXED 13 (F01–F07, F09, F11, F13–F16), PARTLY FIXED 4 (F08, F10, F12, F17), NOT FIXED 0, DECLINED 0.** F17's remainder (the raw count for Additional Sources) is the author's call.

## 3. New findings introduced or exposed by the correction round

| ID | Document / location | Category | Severity | Exact text | Source | Suggested fix |
|---|---|---|---|---|---|---|
| N01 | Additional Sources, closing methodology note (last line) | DISCLAIMER INCONSISTENCY | material | "Quotations and figures were checked by script against source files by the same session. … No independent verification pass of the sources has yet been run." | It contradicts the new header (L7): "checked by independent AI verification sessions", and the record (`research/verification-report-2026-12-14.md`). The round updated the header but not the footer | Update the footer to match: an independent AI verification and an independent AI re-verification were run; no human verification. |
| N02 | Main Case §7 (L80) | WRITING | minor | "Lilly's incretin growth gave him room to invest." | The round removed "by Ricks's own account" from the preceding sentence, so Ricks is no longer named anywhere in the paragraph before "him" | Write "gave Ricks room to invest". |
| N03 | Main Case §7 (L80) | INTERPRETIVE CONCERN | minor | "clinical evidence for AI-discovered drugs remained preliminary [A22]" | A22 (June 2024) calls its own analysis preliminary, as of data to December 2023. That clinical evidence "remained" preliminary on January 12, 2026 is an inference beyond what A22 states. A16 (Sept 2025, L52–53) gives some support ("modest and scattershot"; an early readout fell short) | Cite [A22, A16], or write "the main analysis of their clinical success described itself as preliminary [A22]". |
| N04 | Supplement L39 and L54 | WRITING | minor | "*(General background.)* Companies can rent …"; "*(General background.)* A model's prediction is a hypothesis …" | Both paragraphs also contain cited material ([A3], [F13], [A13], [F14]). A lead-in marker can read as covering the whole paragraph. L39 also marks the final sentence a second time | Move the marker to the end of the specific uncited sentences, as done in L25. |
| N05 | Supplement L54 | CITATION DEFECT (residual F08) | minor | "approved through an NDA, like any other drug (or, for biologics, a BLA) [F14]" | F14 (`sources/regulatory/2018-01-04_FDA_Drug-Development-Process_steps1-4.txt`) never mentions a BLA | Place [F14] after "any other drug", and mark the BLA parenthetical *(general background)*. |
| N06 | Supplement L27 | UNSUPPORTED CLAIM | minor | "Property prediction from historical data is already offered commercially, for example through TuneLab [A1]." | A1 (L15) describes access "in return for" partners' training data. It states no fee or commercial sale | Use "already offered to outside companies, for example through TuneLab [A1]". |
| N07 | Supplement §7 / Glossary | WRITING | minor | The "Context of use" glossary entry was deleted, but "**context of use**" remains bolded in L54 without a definition | — | Restore the glossary line (it was cited to [A13]) or unbold the term. |

The following were checked and found sound:
- All four new quotation spans.
- All A10, A16 and B1 paraphrases.
- The Q3 and A3 split in F06.
- The recount in F14.
- The A7, A19 and A20 descriptions.
- No new uncited non-background claim other than N06.
- No post-cutoff evidence.

**Disclaimers.** All three new headers say that verification was done by independent AI sessions and not by human review. None of them claims human verification or a passed publication gate, so they do not overclaim (the footer in N01 aside). With this report, the record holds two independent AI passes: the first verification and this re-verification.

**For the author's decision (not counted as findings).**
- The round removed "DRAFT" and "Not a final version" from all three headers. Whether the package is final is the author's call, and the Verification Pledge has not been signed.
- N01 through N07 are themselves corrections. If the author makes them, they need their own independent check.

## 4. Word limits

| Document | Limit | Word tokens | `wc -w` | Within limit? |
|---|---|---|---|---|
| Main Case | 1,500–3,000 | 2,944 | 2,955 | Yes, on both counts |
| Technical Supplement | 500–1,500 | 1,464 | 1,493 | Yes, on both counts |
| Additional Sources | 3,000–5,000 | 4,925 | 5,483 | Yes on tokens; **483 over** on raw `wc -w` (author's call; see F17) |

## 5. Not checked

- Changes outside `case-study/`.
- URLs, which were not re-requested.
- Audio for any interview.
- Spans on unchanged lines, which were not re-verified beyond the automatic corpus search; that search matched all of them except the known ligature case.
