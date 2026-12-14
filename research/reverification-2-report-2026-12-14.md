# Second re-verification: the correction round in commit 01b0719

**Verifier: independent AI session (did not author or correct the documents). AI verification, not human verification.**

- Date: 2026-12-14
- Scope: `git diff 602b919 01b0719 -- case-study/` (3 files, 8 insertions, 9 deletions; 7 hunks at 1-line context: Additional Sources 2, Main Case 2, Supplement 3). Each hunk was read in full and checked against the findings in `research/reverification-report-2026-12-14.md` and against the source files.
- Sources consulted: A1 (`sources/news/2025-09-09_Lilly-PRN_TuneLab-launch-release.md` L15), A16 (`sources/_restricted/2025-09-09_BioPharmaDive_TuneLab.txt` L46–53), A22 (scratchpad extraction `jay.txt` L21, L99–103), A13 (scratchpad extraction `fda.txt` L187–191), F14 (`sources/regulatory/2018-01-04_FDA_Drug-Development-Process_steps1-4.txt` L107, L219–221), F01 (`sources/reports/2024-06-28_Autorite-concurrence_GenAI-opinion_press-release.txt` L56, L82), and the A3 and A12 notes headers.
- Nothing was edited except this report. The working tree's `case-study/` matched `01b0719` throughout.

## 0. Frozen state

| File | `wc -w` start | Word tokens start | `wc -w` end | Word tokens end | MD5 (end) |
|---|---|---|---|---|---|
| `case-study/Lilly_Additional_Sources.md` | 5,510 | 4,952 | 5,510 | 4,952 | `a63b12f7…` |
| `case-study/Lilly_Main_Case.md` | 2,965 | 2,954 | 2,965 | 2,954 | `418ffa67…` |
| `case-study/Lilly_Technical_Supplement.md` | 1,490 | 1,462 | 1,490 | 1,462 | `e7fb3e2f…` |

"Word tokens" means whitespace-delimited tokens that contain a letter or digit. The counts did not change during the run, so **this report is not void**.

## 1. Status of findings

| Finding | Status | Evidence |
|---|---|---|
| F08 (BLA cited to F14) | FIXED | Supplement L54 now reads "approved through an NDA, like any other drug [F14]; biologics use a BLA *(general background)*". F14 supports the preclinical, IND, clinical and NDA steps (L107, L219–221). The BLA is marked as background, and F14 no longer covers it. |
| F10 (absence statements) | FIXED | The Main Case header (L6) now reads "Statements that something was not disclosed, not available or not assessed refer to the sources reviewed." That wording covers "no independent source assessed them" (L36) and "No independent test … was available" (L46, L60). |
| F12 (A3 and A12 quotations rest on excerpt notes) | FIXED | Additional Sources L61 adds "quotations from [A3] and [A12] come from research-tool excerpts of those documents, whose full texts were not saved." This matches both notes headers. A3 was read through a web tool limited to 125-character excerpts. A12 was read partly, under the same limit. |
| F17 (word limits on raw `wc -w`) | PARTLY FIXED / author's call | This round added 27 raw words to Additional Sources. It is now 5,510 on `wc -w` (510 over the 5,000 limit) and 4,952 on word tokens (within the limit). The Main Case and the Supplement are within their limits on both counts. See §3. |
| N01 (footer contradicts header) | FIXED | The footer (Additional Sources L369) now says independent AI sessions, not human review, checked the documents and re-checked the corrections. It no longer contradicts the header (L7) and does not claim human verification. See N08 for a related record issue. |
| N02 ("him" without antecedent) | FIXED | Main L80 now reads "gave Ricks room to invest". |
| N03 ("remained preliminary" [A22]) | FIXED | Main L80 now reads "the clinical record of AI-discovered drugs was still short and mixed [A22, A16]". "Short" is supported by A22's limited samples: 24 molecules in Phase I and 10 in Phase II, with "limited sample size" at L21 and "limited number" at L99. "Mixed" is supported by A22, which reports high Phase I success but Phase II success comparable to historical averages, and by A16 L52–53 ("modest and scattershot"; one early readout "fell short of expectations"). A16 is dated September 2025, so it brings the claim close to January 12, 2026 without breaking the cutoff. |
| N04 (lead-in markers) | FIXED | The "*(General background.)*" lead-ins in Supplement L39 and L54 are gone. The markers now sit at the end of the specific uncited sentences: "…or own a system *(general background)*" and "…then running them *(general background)*". The two markers in L39 now cover two different sentences, so the double marking is gone. |
| N05 (BLA residual) | FIXED | Same edit as F08. |
| N06 ("offered commercially") | FIXED | Supplement L27 now reads "already available to outside companies, for example through TuneLab in exchange for their data [A1]". A1 L15 says: "In return for access, selected biotech partners contribute training data". |
| N07 ("context of use" bolded but undefined) | FIXED | The term is no longer bolded and is defined inline: "(the specific role a model plays in a decision)", in a sentence cited to [A13]. A13 (L191) says "The COU defines the specific role and scope of the AI model used to address a question of interest." The paraphrase drops "scope" and replaces "question of interest" with "decision", which narrows it slightly but does not misstate it. |

**Totals: FIXED 10 (F08, F10, F12, N01–N07). PARTLY FIXED 1 (F17, which is the author's call on counting method). NOT FIXED 0.**

## 2. Checks for defects introduced by this round

- **Quotations.** The round added no new quoted span. The only quoted spans on changed lines are "expected to begin in South San Francisco early this year", "the buildout", "AI Fight Club," and "You don't delegate the revolution" on Main L80, and "previously established targets" and "does not address the use of AI models (1) in drug discovery" in the Supplement. None of them was altered; the only words that changed sit outside the quotation marks. All were confirmed in the previous pass. The A13 span was re-checked against `fda.txt` and is exact.
- **Unrequested edit (Supplement L37, F01).** The sentence now reads "called NVIDIA's GPUs and **CUDA** programming software essential for training generative AI, alongside other firms' accelerators, and reported concern about dependence on CUDA [F01]". The source says: "The GPUs developed by Nvidia (combined with its CUDA software) or the AI accelerators developed by major digital companies … are essential for the training" (L56), and "the sector's dependence on Nvidia's CUDA chip programming software" (L82). The paraphrase is faithful.
- **Deleted glossary entry ("Agentic AI").** The term appears in the case documents only inside the kit's name ("Agentic AI Case Study Starter Kit"). No undefined term is left behind.
- **Citations.** The only new citation is [A16] on Main L80. It is registered and dated September 9, 2025. No citation is dated after January 12, 2026.
- **Overclaiming verification.** None of the changed text claims human verification, a passed publication gate or final status.

### New finding

| ID | Document / location | Category | Severity | Exact text | Issue | Suggested fix |
|---|---|---|---|---|---|---|
| N08 | Additional Sources L369 (footer) | RECORD / CITATION | minor | "(`research/verification-report-2026-12-14.md`, `research/reverification-report-2026-12-14.md`)" | At commit `01b0719`, the second file is untracked: it is not in the repository and not git-ignored. A reader of the committed or published repository cannot open a record the footer cites. | Commit `research/reverification-report-2026-12-14.md`. Consider also citing this report once it is committed. |

## 3. Word limits

| Document | Limit | Word tokens | `wc -w` | Within limit? |
|---|---|---|---|---|
| Main Case | 1,500–3,000 | 2,954 | 2,965 | Yes, on both counts (35 raw words of headroom) |
| Technical Supplement | 500–1,500 | 1,462 | 1,490 | Yes, on both counts |
| Additional Sources | 3,000–5,000 | 4,952 | 5,510 | Yes on tokens; **510 over** on raw `wc -w`. The counting method is the author's call. |

## 4. Not checked

- Changes outside `case-study/`, including the uncommitted edits to `verification-debt.yaml`, `research/ai-error-log.md` and `research/verification-matrix.md`.
- Lines this round did not change, beyond what the previous report covered.
- URLs, which were not re-requested.
- Audio for any interview.

This report is itself an AI check of an AI-assisted correction round. It is not human verification, and the Verification Pledge remains the student's to sign.
