# Document-level review: Additional Sources draft (2026-12-14)

**What this is.** The student, working with ChatGPT, reviewed the Additional Sources draft (commit 51abc6f) at document level. The student then approved it conditionally, subject to 13 revisions, which were relayed to Claude Code in the session prompt.

**What it is not.** It is not an independent verification of the original sources.
- The review read the draft, not the underlying source files.
- ChatGPT's own output is not in the repository. The items below are as the student relayed them.
- The verification that `/verify-all` and the "Who Verifies" rule require is still outstanding (VD19).

**How the items are classified.** Each item is assigned to one category, following the student's instruction not to treat editorial recommendations as factual errors:
- **FACTUAL ERROR**: the draft stated something its sources do not support. These go in `ai-error-log.md`.
- **INTERPRETIVE / EVIDENCE-SCOPE**: a framing or emphasis concern. The draft was defensible on the facts but invited a wrong reading.
- **WRITING**: length, structure or labelling.

| # | Review item (as relayed) | Classification | What was found in the draft | Revision made |
|---|---|---|---|---|
| 1 | Reduce to about 4,500–4,700 words; remove repetition, not evidence | WRITING | 4,967 words | 4,685 words. Sections 1, 2, 6 and 7.2 condensed. Two quotations duplicating other evidence removed (Huang [A5]; Skovronsky [A1]), along with one A10 quotation now paraphrased. Timeline rows for older background studies (A14, F06) removed; those studies remain in §5 and §8 |
| 2 | Limit absence claims to the evidence reviewed | **FACTUAL ERROR (overstated scope)**, logged as E26 | e.g. "No Lilly AI-discovered drug has a reported clinical result"; "no audit, threat model or test result is public" | All absences now read "not found in the sources reviewed"; a general rule was added in §1 |
| 3 | FDA: exclusion from the guidance's scope ≠ no validation obligations | **FACTUAL ERROR (overstated scope)**, logged with E26 | "no FDA guidance for discovery-stage AI"; "With no FDA framework…" | Now reads that the guidance places discovery outside *its* scope, with a note that other obligations were not examined (§2, §3, §4.7, §7.3) |
| 4 | Verify executive quotations against audio, or paraphrase or identify the transcript | INTERPRETIVE / EVIDENCE-SCOPE | Quotations were labelled by transcript type, but not in every attribution line | Audio not checked (no audio access in this session). Each A10/A11 attribution now names the transcript. One A10 quotation became a paraphrase; A25 remains paraphrase only |
| 5 | §5.1 heading: not every source is COMPANY | **FACTUAL ERROR (misclassification)**, logged as E27 | Heading "(all COMPANY sources)" over rows from A2 (vendor, INTERESTED) and A16 (independent outlet) | Heading corrected; an Independence column was added |
| 6 | Clarify Phase I benchmarks, sample sizes and limitations | INTERPRETIVE / EVIDENCE-SCOPE | Benchmarks given without saying they come from separate studies; the authors' caveats omitted | Separate benchmark row; Phase II benchmark (30–40%) added; the authors' three caveats summarised |
| 7 | Remove or contextualise the $1B ceiling vs. one year of R&D | INTERPRETIVE | "about 9% of Lilly's 2024 R&D expense" (arithmetic correct; framing could imply Lilly spending) | Removed |
| 8 | Ricks vs. Fuchs as differing emphases, not disagreement | INTERPRETIVE | "'Early innings' versus 'tipping point'" under "Where the evidence conflicts" | Re-titled "Differing emphases among Lilly executives"; it now states this is not a documented disagreement |
| 9 | Remove the unverified "more than threefold" market-estimate claim | INTERPRETIVE / EVIDENCE-SCOPE (an unverified figure, flagged but still printed) | §7.3 Q7, caveated as unchecked | Removed. VD21 closed by removal |
| 10 | Distinguish independence from Lilly from broader commercial interest (MELLODDY) | INTERPRETIVE / CLASSIFICATION PRECISION | A23 labelled "INDEPENDENT of Lilly"; the registry's note that the consortium advocates federated learning was dropped | Relabelled "Not Lilly-affiliated; INTERESTED in the method". Checked in A23's text: the 10 partner companies, plus two authors employed by Owkin, which commercialises the platform |
| 11 | Reconcile "four studies" with the Deloitte row | WRITING (internal consistency) | "four studies" introduced a five-row table | Now "four academic estimates plus one consultancy cohort measure"; the Deloitte row is marked as a different measure |
| 12 | Bibliography titles, dates, authors, URLs and classifications match the sources | Mixed. One **FACTUAL ERROR**, logged as E28; the rest WRITING | Re-checked by script against source files. Wrong: A28 gave the report's title as the press release's title. Shortened without marking: A11. Incomplete: A27 (cover title "Be brave, be bold" missing), A3 and Q3 (truncated with "…"), F06 (subtitle omitted), F08 (correction date only as a year) | All corrected to the full titles and dates in the source files. URLs unchanged; each matches the source file header |
| 13 | Separate source findings from author analysis | WRITING | Some inferences sat inside sourced sentences, e.g. "Lilly is a showcase partner" | A "***Author's analysis***" label is defined in §1 and applied in §4.6, §6 and §7.1; §7.3 is marked as author-generated questions |

**New errors introduced during the revision and caught before commit:** E29 and E30 (see `ai-error-log.md`). A correction round is a change round: these revisions have not been independently re-verified.
