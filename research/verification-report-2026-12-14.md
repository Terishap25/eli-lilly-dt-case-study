# Case Study Quality Report: independent verification

**Verifier: independent AI session (Claude, general-purpose subagent with no drafting context; did not author the documents). This is AI verification, not human verification.**

- Generated: 2026-12-14 (run ended about 10:01 EST)
- Case: Eli Lilly and Company. AI-enabled drug discovery, TuneLab, the AI supercomputer and the Lilly–NVIDIA co-innovation lab
- Documents checked: 3 (`documents.required` in `case-config.yaml` is additional_sources, main_case and supplement; the Teaching Note is optional and was not attempted, so it is not counted as missing)
- Workflow: `.claude/skills/verify-all.md` and its seven sub-skills, run against `case-study/` and the `sources/` corpus, including `sources/_restricted/` (read locally; no restricted text is reproduced here beyond short phrases that already appear in the case documents. Restricted evidence is cited by file and line.)
- Procedural deviations, on the caller's instructions: no `*.log` files were written and `verification-debt.yaml` was **not** updated, although the sub-skills say to do both. Every item that would have been added to the debt file is in the findings table (§9).

## 0. Frozen state

| File | `wc -w` at start | Word tokens at start | `wc -w` at end | Word tokens at end | Size (bytes) / mtime | Brief §2 |
|---|---|---|---|---|---|---|
| `case-study/Lilly_Additional_Sources.md` | 5,411 | 4,853 | 5,411 | 4,853 | 37,660 / Dec 14 09:50:52 | matches |
| `case-study/Lilly_Main_Case.md` | 2,922 | 2,909 | 2,922 | 2,909 | 19,072 / Dec 14 09:50:37 | matches |
| `case-study/Lilly_Technical_Supplement.md` | 1,513 | 1,480 | 1,513 | 1,480 | 9,983 / Dec 14 09:51:17 | matches |

"Word tokens" are whitespace-delimited tokens that contain at least one letter or digit. **The counts did not change during the run, so this report is not void.** Note: at the end of the run `git status` showed edits outside `case-study/` (`README.md` modified, `research/two-page-report.md` new). They do not affect the documents verified here.

## Executive summary

| Check | Units examined | Pass | Warn | Fail |
|---|---|---|---|---|
| Consistency | 31 data points compared across documents and against sources | 29 | 2 | 0 |
| Sources (attribution) | 243 bracketed citation instances (Main 65, Supplement 45, Additional Sources 133) resolved; about 120 sourced sentences checked against their cited source | 236 | 7 | 0 |
| Quotes | 125 quoted spans extracted and given a verdict (94 of 4 or more words); 125 = 125 | 115 | 8 | 2 |
| Financials | 14 figures and calculations recomputed; 38 figures checked against source | 52 | 1 | 0 |
| Links | 39 URLs requested (HTTP status only) | 33 | 6 | 0 |
| Bias | 21 named or institutional voices counted; 65 Main Case citation instances classified | — | MEDIUM | — |
| Cross-document | 14 alignment checks (Teaching Note checks skipped: not required) | 11 | 3 | 0 |

How to read the units:
- **Quotes.** "Fail" covers two defects: A25 (an EDITED source) wording inside quotation marks, and one span with a dropped qualifier. "Warn" covers 8 spans that trace only to excerpt notes captured by a web tool (A3 and A12), not to a saved original.
- **Links.** Six URLs returned HTTP 403, most likely blocking automated requests; that result is inconclusive, not a broken link. **Page content was compared for one URL only** (the IQVIA PDF, whose byte size matched the local copy). The content check for the other 38 is **NOT RUN**.

**Overall status: Needs Review.** There are 2 material factual or interpretive issues, 1 material quotation-integrity issue, and a set of minor citation, scoping and writing defects. All figures recompute, and every bracketed ID resolves. The author and verifier were different sessions, but the verifier is still an AI. This report is not human verification and is not the publication gate on its own. Any fixes made in response are a new change round and need their own independent pass (`verify-all.md`, "After the Author Fixes").

## 1. Verification debt summary (read, not modified)

| Status | Count |
|---|---|
| Unverified | 14 |
| Flagged | 13 |
| Resolved | 2 |
| Verified | 1 |
| **Open (unverified + flagged)** | **27** |

This report bears directly on the following items:
- **VD04** (supercomputer not operational): see finding F01/F02. A pre-cutoff source in the corpus (B1) speaks to it.
- **VD19, VD28, VD30** (whole-document checks): this report is the independent pass they require. The fixes still need their own verification.
- **VD27** (statements of absence): F10.
- **VD29** (Supplement background): F09.
- **VD12** (A10/A11 quotations): A11 spans match the publisher transcript, and A10 spans match the ASR text exactly (see §3).

## 2. Critical issues (must fix or consciously accept)

1. **F01/F02 (material).** NVIDIA's same-day release (B1) says the lab "follows the buildout of Lilly's NVIDIA DGX SuperPOD™ and AI factory" and "expands beyond this existing footprint". The joint release (A5) calls the AI factory "the most powerful in the pharmaceutical industry" in the present tense. Against this, the Main Case §7 says the supercomputer "had not been reported as operational", and Additional Sources §7.3 says "No pre-cutoff source reviewed confirms completion". Neither release uses the word "operational", but B1 is a pre-cutoff source in the corpus that describes the build-out as done. The records (VD04, the matrix and the error log) never mention it. The current wording also matches post-cutoff knowledge (the quarantined Feb 2026 go-live coverage), which is a hindsight risk.
2. **F03 (material).** The Main Case §5 and §7 generalise Ricks's ASR remark ("I don't know of one that's come through the machine-driven discovery process…") into the statement that machine-driven discovery "had yet to put a drug into the clinic". In context (A10 ASR, lines 43–44), the remark follows a discussion of small molecules that mimic GLP-1 at G-protein-coupled receptors. Its referent is plausibly that class, not AI drugs in general. BioPharma Dive (A16, restricted, line 53) states that several AI-discovered drugs had entered clinical testing. The Main Case already concedes that the categories differ, but §7 states the general version as the decision-point fact.
3. **F04 (material, quotation integrity).** Additional Sources §4 says "[A25], an edited transcript, is paraphrased only". Yet A25 wording appears inside quotation marks three times: "tipping point" (L83, L261) and "AI registry" (L132). L83 and L261 label the source as edited, which AGENTS.md allows, but the document's own integrity statement is then false.

## 3. Quote verification (`verify-quotes.md`)

- **Spans extracted: 125** (Main 33, Supplement 12, Additional Sources 80, of which 31 are titles in the §8 source list). Spans of 4 or more words: 94. **Spans verdicted: 125.**
- **Method:** a script extracted every span in straight or curly double quotation marks and normalised quotes, dashes, ligatures and case. It then searched every `.txt`/`.md` file in `sources/` (including `_restricted/`) and the text extracted from all 9 source PDFs. 122 of 125 spans matched automatically. All 3 non-matches were then checked by reading:
  - the A22 quotation (Main L60 and Additional Sources L160) is present at A22 PDF p. 1, with "ﬁ"/"ﬂ" ligatures dropped in extraction. **VERIFIED.**
  - "90% vs. < 65%" (Additional Sources L201) is present in A24 with a mis-encoded thin space. **VERIFIED.**
- **Speaker and context.** Every speaker-attributed span was then read in context to check speaker, splicing and framing.

| Verdict | Count | Notes |
|---|---|---|
| VERIFIED (exact, correct speaker, committed or restricted VERBATIM source) | 105 | Includes the 31 titles, the A11 spans (match T. Rowe Price's transcript, restricted L376 and L380) and the Semafor/Fortune spans |
| VERIFIED against a T2 excerpt file only (original not held) | 8 | A3 (Main L18, L50; Additional Sources L70, L90, L95, L106, L188) and A12 (Additional Sources L125). Each matches `sources/news/2025-10-28_…NOTES.md` or `sources/financial/2025-02-19_…NOTES.md`, which hold excerpts returned by a quote-capped web tool. Probably correct; see F12 |
| ASR, exact match, disclosed (cannot be VERIFIED by rule) | 6 | A10 spans (Main L50, L60; Additional Sources L78, L98, L294 and the paraphrase at L82). Words reproduced exactly; the convention is stated where each appears. No silent corrections found |
| EDITED-source wording in quotation marks | 4 instances / 2 phrases | A25 "tipping point" (L83, L261) and "AI registry" (L132): F04 |
| Accurate span, qualifier dropped | 1 | Supplement L17, "reached a 10-year high of $102 billion in 2024": F05 |
| Spliced / assent-as-assertion / smoothed | 0 | Checked on every interview span. The A10 co-host line that Perplexity misattributed to Ricks (E02) is not used |
| APOCRYPHAL / DISPUTED | 0 | |

Further checks:
- **Ricks's A5 quotation.** The Main Case paraphrases it (L16). Additional Sources keeps NVIDIA's copy verbatim, with the VD02 note. Satisfactory.
- **Main Case integrity statement (L8).** It says quotations from releases and filings are "reproduced from those sources". That holds for all Main Case spans except A3's two, which rest on excerpt notes (F12).

## 4. Source attribution and citation resolution (`verify-sources.md`)

- **243 bracketed citation instances** across the three documents, 35 distinct IDs. All 35 IDs used in the Main Case and Supplement resolve to an entry in Additional Sources §8.
- **Three IDs in Additional Sources** (A7 at L285; A19 and A20 at L247) resolve only to the bare list "Registered but not used". They have no bibliographic detail in the document, so a reader cannot identify them (F13).
- **Support check.** Each sentence carrying a citation in the Main Case (65 instances) and Supplement (45) was read against the cited source. In Additional Sources, the timeline, the quotation exhibit and every row of tables 5.1–5.5 were checked against their sources.
  - **Support defects:** F01/F02, F03, F05 and F08 (BLA cited to F14, which does not mention BLAs).
  - **Uncited statements:**
    - Main Case: one dated fact, Ricks's "28 years" (F11). The author-labelled passages (§3 "Author's analysis", §4 "Author's interpretation", §6 alternatives) are clearly labelled.
    - Supplement: five background statements are neither cited nor marked *(general background)* (F09).
- **Bibliography cross-check.**
  - Every source in §8 is cited somewhere in the documents. F06 is cited only in the limitations list (L287), never for a claim; that is acceptable, but it is counted as "used".
  - Additional Sources §2 says "Sources used: 32", but §8 lists 35 (F12, F13 and F14 were added later): F14.

## 5. Financial validation (`validate-financials.md`)

**Recomputed:**

| Calculation | Inputs (source) | Result | Document says | Status |
|---|---|---|---|---|
| R&D / revenue, 2024 | 10,990.6 / 45,042.7 (A12 notes, XBRL) | 24.40% | 24.4% (Main L24) | OK |
| Mounjaro + Zepbound share, Q3 2025 | (6,515.1 + 3,588.1) / 17,600.8 (Q3 release table) | 57.40% | 57.4% (Main L26) | OK |
| Q3 R&D / revenue | 3,465.7 / 17,600.8 | 19.69% | 19.7% (Additional Sources L182; also stated in the release) | OK |
| Q3 revenue growth | 17,600.8 / 11,439.1 | +53.9% | +54% | OK |
| Mounjaro growth | 6,515.1 / 3,112.7 | +109.3% | +109% | OK |
| Zepbound growth (worldwide, table) | 3,588.1 / 1,257.8 | +185.3% | +185% | OK |
| BCG Phase I / II | 21/24; 4/10 | 87.5%; 40% | "80–90%"; 40% | OK |
| Krüger identification | 23/859 at FPR 0 | 2.7% | "23 of 859" | OK |
| IQVIA funding | 102 vs 71 | +44% | "up from $71 billion" | OK |
| RAND "26% lower" | $1.3B to $950M | 27% on the rounded figures | 26% | Source's own figure, faithfully reported |

**Product figures:**
- The Q3 product figures match the release's **worldwide table** ($6,515.1M, +109%; $3,588.1M, +185%).
- The release narrative gives *U.S.* Zepbound as $3.57B, +184%. The case correctly uses the worldwide table.

**Checked against source:** 2024 revenue, net income and R&D; Q3 revenue, R&D and guidance ($63.0–63.5B, raised from $60.0–62.0B); TuneLab "over $1 billion", 16 models, "about a dozen"; >1,000 B300; up to $1B over five years; Deloitte 5.9%/3.8%, $2.23B, $510M/$370M, 42% of 150; IQVIA $2.4Tn, 5–8%, $252B/$441B, +$50.7B (+201%), $102B/$71B, 65/80 launches; Sertkaya $879.3M, $378.7–1,756.2M, 11.9%→17.7%; Wouters $985.3M/$1,335.9M; RAND $708M/$1.31B, 8.1%, 38 drugs, 2019 $; DiMasi $2,558M (abstract notes); Gefion 1,528 H100; MELLODDY ten companies. **All match.**

**Cost-per-drug estimates:**
- Never averaged, and the Supplement says "they are not a range".
- One sentence in Additional Sources (L279, "run from a $708 million median … to a $2,558 million mean") frames them as a span: F15.

**Arithmetic errors: 0. Unsourced financial figures: 0.**

## 6. Link validation (`verify-links.md`)

39 unique URLs extracted (all in Additional Sources) and each requested with curl, following redirects.
- **200:** 33. This includes the IQVIA PDF on a 40-second retry; its 4,948,923 bytes match the local restricted copy, so it is the one content-confirmed link.
- **403:** 6. These are `investor.lilly.com` ×2 (already noted in the document as not retrieved), `pubs.acs.org`, `rand.org`, and `sec.gov` ×2. `sec.gov` refuses automated requests without a declared contact address; the others are probably bot-blocking. **Inconclusive, not broken.** A browser check by the student would settle them.
- **Content match** (does the page contain what the citation claims?): **NOT RUN** for 38 of 39. Only status codes were requested.

## 7. Bias assessment (`assess-bias.md`)

**Source composition (35 sources used):**
- COMPANY: 10 (A1, A3, A5, A10, A11, A12, A25, A30, Q3, F12 label text)
- Interested vendor/partner: 2 (A2, B1)
- Outlets relaying Lilly: 2 (A16, A26)
- Competitor claims: 2 (F10, F11)
- Interested research or analysts: 11 (A22, A23, A24, A27, A28, A29, F03, F04, F06, F13, A14 UNKNOWN)
- Independent research or regulators: 8 (A13, F01, F02, F05, F07, F08, F09, F14)

**By voice, in the Main Case:**
- **Citations.** 49 of 65 instances (75%) cite Lilly material, Lilly's vendor or outlets relaying Lilly. Fully independent sources (A13, F01, F02, F14) carry 5 instances (8%).
- **Quoted spans.** 27 of 33 (82%) are Lilly or joint Lilly–NVIDIA wording.
- **Most-used single voice.** The joint A5 release (13 citations).

**Risk: MEDIUM.** The skill's rule puts any case with more than 50% company-affiliated claims at MEDIUM or above. The documents mitigate this well: company claims are consistently labelled as assertions, interested sources are named as such (BCG, Rhino, Jacobson, Deloitte, IQVIA, the Novo Nordisk Foundation), and no interested source is presented as independent proof. The brief's attention point 3 is satisfied.

| Bias type | Risk | Evidence |
|---|---|---|
| Selection | MEDIUM | No named voice for scientists or employees, TuneLab partners (an Insitro statement exists in A16 but is unused), investors or analysts (A30 is an absence), or critics |
| Survivorship | LOW–MED | Uncertainty is foregrounded. A16's note that an early AI-discovered drug (Recursion) fell short, and its "more modest and scattershot" remark, are unused |
| Framing | LOW | The tensions are presented as open; Alternative C carries the longest list of costs and does not read as the intended answer |
| Authority | LOW–MED | Executive claims are labelled; see F03 on a single ASR remark carrying weight |
| Recency | LOW | Historical cost and attrition context is present |

**Missing perspectives:** discovery scientists, partner biotechs, investors or analysts, independent critics.

## 8. Cross-document alignment (`verify-cross-document.md`, `verify-consistency.md`)

**Consistency.** 31 data points were compared across the documents: $1B lab, $1B data, 16 models, about a dozen startups, >1,000 B300, 2024 and Q3 financials, BCG rates, Deloitte IRR, MELLODDY's ten firms, cost estimates, IQVIA figures, Gefion, dates of all releases and interviews, titles of Ricks, Rau, Fuchs and Skovronsky. **No numerical inconsistency** was found. Two terminology warnings:
- British and American spelling are mixed across the package (Additional Sources "organisational", "capitalised", "centred", "programme"; Main and Supplement "organized", "capitalized"): F16.
- The Main Case's "co-innovation lab" and "the lab" are used consistently.

**Supplement ↔ Main Case:**
- Federated learning, foundation model, GPU, CUDA, wet/dry lab, incretin, Phase I/II, FDA scope and MELLODDY are all defined. Competitors match (Sanofi, Thermo Fisher, the MELLODDY firms, NVIDIA).
- **Warn:** "internal rate of return" (Main L28) and BioNeMo/FLARE/Clara are not defined. "Agentic AI" is defined in the glossary but not used in the Main Case (orphan).

**Additional Sources ↔ all documents:**
- The bibliography is complete for all IDs (see §4).
- Main Case quotations all have an excerpt or row in Additional Sources, except the Q3 Ricks phrase (in the registry, not the exhibit) and the B1 "open development platform" phrase. Minor.
- All Main Case financial figures appear in Exhibit 3, except the Q3 product figures and the two author calculations. **Warn.**

**Teaching Note checks:** skipped, because the document is not in `documents.required`. Skipped is not passed.

**Word limits.**

| Document | Limit | Word tokens | `wc -w` |
|---|---|---|---|
| Main Case | 1,500–3,000 | 2,909 | 2,922 |
| Supplement | 500–1,500 | 1,480 | **1,513** |
| Additional Sources | 3,000–5,000 | 4,853 | **5,411** |

- All three pass on word tokens.
- On raw `wc -w`, the Supplement is 13 words over and Additional Sources 411 over. The excess is markdown punctuation (table pipes, bullets, `>`, `—`), which disappears when rendered, so the token measure is probably closer to what a reader sees.
- The assignment PDF does not state a counting method; that is the author's call. See F17.

**Hindsight.** Every source cited is dated on or before January 12, 2026. No quarantined (Part C) source is cited. One claim tracks post-cutoff knowledge more closely than the pre-cutoff evidence supports (F01/F02).

## 9. Findings

Restricted sources are cited by path and line, not quoted.

| ID | Document | Location | Category | Severity | Exact text | What the source says (file, locator) | Suggested correction |
|---|---|---|---|---|---|---|---|
| F01 | Main Case | §7, para 1 (L82) | INTERPRETIVE CONCERN | material | "the supercomputer had not been reported as operational" | B1, `sources/news/2026-01-12_NVIDIA_BioNeMo-adoption-release_B1.pdf` (extracted text L44–45): "Standing up this co-innovation lab follows the buildout of Lilly's NVIDIA DGX SuperPOD™ and AI factory … The new initiative expands beyond this existing footprint". A5 (`sources/news/2026-01-12_NVIDIA-Lilly_co-innovation-lab-release.md` L28): "The AI factory Lilly announced last fall, which is the most powerful in the pharmaceutical industry, will train…" | e.g. "NVIDIA's same-day release described the lab as following 'the buildout' of Lilly's AI factory, though neither release said when it entered service [B1, A5]." Update VD04 and the matrix |
| F02 | Additional Sources | §7.3 item 1 (L294) | FACTUAL ERROR | material | "No pre-cutoff source reviewed confirms completion." | Same as F01: B1 (Jan 12, 2026, pre-cutoff, in the corpus) refers to the completed "buildout" and an "existing footprint" | Revise to cite B1's wording and state that no release gives an operational date; note that B1 is NVIDIA's (INTERESTED) description |
| F03 | Main Case | §5 "Scientific validation" (L60) and §7 (L82); echoed in Additional Sources L82 | INTERPRETIVE CONCERN | material | L82: "by Ricks's own account, machine-driven discovery had yet to put a drug into the clinic"; L60: "he knew of no drug from a machine-driven discovery process that had yet reached the clinic" | A10 ASR, `sources/_restricted/2025-11-11_CheekyPint_Ricks_spokenmd-ASR-partial.txt` L43–44 (1:37): the remark comes immediately after Ricks discusses small molecules that mimic GLP-1 at G-protein-coupled receptors, so "one" plausibly refers to that class. A16 (`sources/_restricted/2025-09-09_BioPharmaDive_TuneLab.txt` L53) reports that several AI-discovered drugs had entered clinical testing | Scope it: "Ricks said he knew of none from that process, discussing hard-to-drug targets such as the GLP-1 receptor, that had reached the clinic". Or keep L60's caveat and drop the unqualified version in §7 |
| F04 | Additional Sources | §4 L61 (claim) vs L83, L132, L261 | QUOTE OR ATTRIBUTION DEFECT | material | L61: "[A25], an edited transcript, is paraphrased only"; L83/L261: "tipping point"; L132: "AI registry" | A25 is EDITED (`sources/_restricted/2025-09-04_ICE-House_Fuchs_transcript.txt` L126: may have been edited for length or clarity). Phrases at L62 and L96 | Either remove the quotation marks (plain paraphrase), or change L61 to say that two short A25 phrases are quoted from an edited transcript and labelled where used |
| F05 | Supplement | §1 para 3 (L17) | QUOTE OR ATTRIBUTION DEFECT | minor | IQVIA "reported that biopharma funding 'reached a 10-year high of $102 billion in 2024'" | `sources/reports/2025-04-15_IQVIA_Global-Trends-in-RD-2025_press-release.txt` L27: "Excluding the 2020 and 2021 heights seen during the pandemic, funding reached a 10-year high of $102 billion in 2024" | Add "excluding the pandemic peaks of 2020 and 2021" |
| F06 | Main Case | §4 para 2 (L50) | CITATION DEFECT | minor | "…some of which would be offered through TuneLab [A3, Q3]" | Q3 (`sources/financial/2025-10-30_Lilly_Q3-2025-results_release.txt` L416) lists only the release title; the substance is in A3 notes | Cite [A3] alone, or keep Q3 only for "developed in partnership with NVIDIA". Optional |
| F07 | Main Case | §5 para 1 (L60) | WRITING | minor | "The two statements measure different things: … Ricks referred to a narrower category" | See F03; the narrowness may come from the target class, not only "machine plus human" | Fold into the F03 fix |
| F08 | Supplement | §7 (L56) and Glossary "BLA / NDA" (L61) | CITATION DEFECT | minor | "be approved through an NDA or BLA, like any other drug [F14]"; "BLA / NDA: Biologics License Application / New Drug Application … [F14]" | `sources/regulatory/2018-01-04_FDA_Drug-Development-Process_steps1-4.txt`: covers the IND and the NDA; no mention of a BLA (0 occurrences) | Mark the BLA expansion *(general background)* or add a source for BLAs |
| F09 | Supplement | §3 L27; §5 L41 (two sentences); §7 L56 (first two sentences); Glossary "Federated learning" L65 | UNSUPPORTED CLAIM | minor | "Generative models go further and produce new content, here candidate molecular structures."; "Companies can rent cloud capacity, share national facilities or own a system."; "GPU counts across generations are not directly comparable."; "A model's prediction is a hypothesis, not a result. It gains credibility through prospective testing…"; "Federated learning: training a shared model across parties without moving their raw data." | None cited. F01 defines generative AI as producing new content and mentions public supercomputers, so it could support two of these. Federated learning is sourced in §4 [A16] | Mark *(general background)* or attach [F01]/[A16]. This is what remains of VD29 |
| F10 | Main Case | §3 L38; §4 L48; §5 L62, L64 | INTERPRETIVE CONCERN | minor | "no independent source assessed them"; "No independent test of its privacy protections was available"; "No independent test of TuneLab was available"; "No public metric showed…" | Absence is established only for the sources reviewed (Additional Sources L19 defines "Not found" this way; the Main Case does not) | Add "in the sources reviewed" or "none was found" once per statement, or define the convention in the Main Case header (VD27) |
| F11 | Main Case | §3 para 1 (L34) | FACTUAL ERROR | minor | "Ricks had spent 28 years at Lilly" | A12 notes (`sources/financial/2025-02-19_Lilly_10-K-FY2024_NOTES.md`): 28 years **at the February 2025 filing** | "had spent 28 years at Lilly by early 2025" |
| F12 | Main Case L18, L50; Additional Sources L70, L90, L95, L106, L125 | quotations from A3 and A12 | QUOTE OR ATTRIBUTION DEFECT | minor | e.g. "the most powerful supercomputer owned and operated by a pharmaceutical company"; "The algorithms and models utilized in AI systems may have limitations…" | Match the excerpt notes (`sources/news/2025-10-28_Lilly-PRN_AI-supercomputer-release_NOTES.md`; `sources/financial/2025-02-19_Lilly_10-K-FY2024_NOTES.md`), which record text returned by a web tool that caps quotations at 125 characters. The originals are not saved. The A3 title is corroborated by Q3 L416 | No wording change needed if correct. To make them verifiable, save the PR Newswire release and the 10-K (VD03), or qualify the "verbatim" claims at Additional Sources L61 and Main L8 |
| F13 | Additional Sources | §6 L247; §7.2 L285 | CITATION DEFECT | minor | "[A19], [A20]"; "[A7]" | §8 lists these IDs only under "Not retrieved", with no title, outlet or date | Give one-line bibliographic entries for A7, A19 and A20, or drop the brackets and name them in text |
| F14 | Additional Sources | §2 L25 | WRITING | minor | "Sources used: 32. Twelve concern Lilly … Twenty concern the industry: regulators (2) …" | §8 lists 35 sources (F12, F13 and F14 were added later; F14 makes regulators 3) | Recount: 35, with F12 under Lilly and F13/F14 under industry |
| F15 | Additional Sources | §7.1 item 6 (L279) | WRITING | minor | "Academic estimates run from a $708 million median [F09] to a $2,558 million mean [A14]" | The document's own rule (L207): "They are not a range and must not be averaged." Sertkaya's class-level figures go below $708M | "The headline academic estimates include a $708 million median [F09] and a $2,558 million mean [A14], on different bases" |
| F16 | All | throughout | WRITING | minor | "organisational", "capitalised", "centred", "programme" (Additional Sources) vs "organized", "capitalized" (Main, Supplement) | — | Use one spelling convention |
| F17 | Supplement; Additional Sources | whole documents | WRITING | minor | — | Supplement: 1,480 word tokens / 1,513 `wc -w` (limit 1,500). Additional Sources: 4,853 / 5,411 (limit 5,000). The assignment PDF states no counting method | Author's call. If a raw count might be used, trim the Supplement by about 20 words. Check the count on the exported PDF |

**Totals: 17 findings.**

| Category | Material | Minor | Total |
|---|---|---|---|
| FACTUAL ERROR | 1 (F02) | 1 (F11) | 2 |
| QUOTE OR ATTRIBUTION DEFECT | 1 (F04) | 2 (F05, F12) | 3 |
| CITATION DEFECT | 0 | 3 (F06, F08, F13) | 3 |
| UNSUPPORTED CLAIM | 0 | 1 (F09) | 1 |
| INTERPRETIVE CONCERN | 2 (F01, F03) | 1 (F10) | 3 |
| WRITING | 0 | 5 (F07, F14, F15, F16, F17) | 5 |
| **Total** | **4** | **13** | **17** |

**What was checked and found sound** (not findings):
- Both author calculations.
- All product figures (worldwide table) and Deloitte, IQVIA, BCG, MELLODDY, Krüger and cost-study figures.
- All A10 and A11 spans.
- The Hudson quotations and Sanofi characterisation.
- The FDA scope quotations and F14 phase figures.
- The F01 paraphrases.
- Fuchs's A26 mandate and prior roles.
- The A25 paraphrases in Main §3 and §6 (build/buy, failed molecules, registry and risk review, chemists' buy-in).
- The labelling of COMPANY and INTERESTED sources.
- The labelling of §3, §4 and §6 as author analysis or classroom constructs (Alternative C does not read as the intended answer).
- The cost estimates kept unmerged in the Supplement.
- No source after the cutoff cited.

**Not checked:**
- Page content for 38 URLs (NOT RUN).
- The A12 and Q3 originals beyond the committed files.
- Lilly's IR copy of A5.
- Audio for any interview.
- The full text of A14 (abstract only in the corpus).
- The analysts' questions in A30 were sampled by keyword counts (no AI terms found in the call body), not read question by question.
