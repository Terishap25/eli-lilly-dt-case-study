# Source-Level Verification of the Perplexity Bibliography

**Performed**: 2026-12-14, by Claude Code (Opus 5.5)
**Checked**: the student's Perplexity bibliography (`perplexity-annotated-bibliography.pdf`), with the student's priority list (A1, A2, A3, A5, A7, A10, A11, A12, A13, A16, A19, A20, A22, A23, A24) and the added Q3 2025 results.
**Method**: each claim was compared against text retrieved from the original source, or the closest retrievable copy (stated per item). Perplexity's own labels ([VERIFIED], [ASSERTED], …) were **not** treated as evidence.
**Who verified**: Claude Code verified Perplexity's and ChatGPT's work. It did not author the bibliography, but it did write this record and the research plan, so the "Who Verifies" caution applies to this file.

**Result in one line**: **13 of 16 priority items** were retrieved fully or partly (plus B1, unplanned: 14 sources checked); **3 were not**: A19 Reuters and A20 Fierce Biotech (blocked) and A7 McKinsey (timed out). Retrieved sources support most of the bibliography's claims. **Eight entries** came from this check (`ai-error-log.md` E02–E09): six Perplexity defects, one search-tool link error (E07), and one Claude planning error (E08). **One possible misquote (E04) is unresolved.**

---

## 1. Retrieval outcome by priority source

| ID | Source | Retrieved? | Copy actually read | Committed to git as |
|----|--------|-----------|--------------------|---------------------|
| A1 | Lilly TuneLab launch release (Sept 9, 2025) | **Yes**, full text | Finviz syndication of the PR Newswire text (Lilly IR: 403) | Full text, `sources/news/` |
| A2 | Rhino technical blog (Sept 9, 2025) | **Yes**, full text | rhinofcp.com | Notes + excerpts (full text local only) |
| A3 | Lilly supercomputer release (Oct 28, 2025) | **Partial** | Seeking Alpha reprint via web-fetch tool, excerpts of 125 characters or fewer (Lilly IR: 403) | Notes + excerpts |
| A5 | NVIDIA–Lilly co-innovation lab release (Jan 12, 2026) | **Yes**, full text | NVIDIA newsroom copy (Lilly IR: 403) | Full text, `sources/news/` |
| A7 | McKinsey interview with Diogo Rau (Dec 17, 2024) | **No**: connection timed out (direct and via web-fetch tool) | — | Not registered as retrieved |
| A10 | Cheeky Pint, Ricks (Nov 11, 2025) | **Partial**: unofficial machine transcript, first ~4 min only | spoken.md | Notes + excerpts |
| A11 | T. Rowe Price *The Angle*, Ricks (Nov 19, 2025) | **Yes**, full publisher transcript | troweprice.com | Notes + excerpts (full text local only) |
| A12 | Lilly 10-K FY2024 (filed Feb 19, 2025) | **Partial**: about 80% of the document text plus SEC XBRL data | SEC EDGAR via web-fetch tool (direct requests blocked without a declared email) | Notes with verified figures |
| A13 | FDA draft guidance on AI (Jan 2025) | **Yes**, full PDF | fda.gov | Full PDF (US government work) |
| A16 | BioPharma Dive on TuneLab (Sept 9, 2025) | **Yes**, full text | biopharmadive.com | Notes + excerpts (full text local only) |
| A19 | Reuters on the lab (Jan 12, 2026) | **No**: HTTP 401; a second attempt via syndicated copies was **refused by Claude Code's permission system** | — | Not retrieved |
| A20 | Fierce Biotech on the lab (Jan 12, 2026) | **No**: HTTP 403; same refusal as A19 | — | Not retrieved |
| A22 | Jayatunga et al., *Drug Discovery Today* (2024) | **Yes**, full PDF | Zenodo (CC BY-NC-ND 4.0) | Full PDF |
| A23 | MELLODDY, *J. Chem. Inf. Model.* (2024) | **Yes**, full text | PubMed Central (CC BY-NC-ND 4.0) | Full text, unmodified |
| A24 | Jacobson, *npj Drug Discovery* (2025) | **Yes**, full text | nature.com (CC BY-NC-ND 4.0) | Full text, unmodified |
| Q3 | Lilly Q3 2025 results (Oct 30, 2025) | **Partial**: tables exact, text quotes of 125 characters or fewer | SEC 8-K Ex. 99.1 via web-fetch tool (gcs-web URL: 403) | Notes with figures |
| (B1) | NVIDIA BioNeMo adoption release (Jan 12, 2026) | Yes, retrieved by accident | NVIDIA newsroom PDF that a search tool mislabeled as the lab release (E07) | Full PDF |

---

## 2. Findings on the eight focus areas the student specified

### 2.1 Joint investment ceiling of "up to $1 billion over five years". **VERIFIED as a ceiling** (A5)
- Subtitle: "Companies to Jointly Invest up to $1 Billion Over Five Years in Infrastructure and Research".
- Body: "The two companies will invest up to $1 billion in talent, infrastructure and compute over five years to support the new AI co-innovation lab."
- **Not disclosed anywhere in A5**: the split between Lilly and NVIDIA, cash versus in-kind, or any committed minimum.
- **Not checked**: the bibliography's claims that Reuters wrote "will spend $1 billion" (A19), and that Fierce wrote "more than $1 billion" and quoted Powell (A20). **The conflict Perplexity reports is plausible but unconfirmed**, because neither article was retrieved.

### 2.2 TuneLab's "over $1 billion" is a historical data cost, not new spending. **VERIFIED** (A1)
- Body: "Lilly estimates that this first release of AI models includes proprietary data obtained at a cost of over $1 billion".
- The headline ("built through over $1 billion in research investment") invites the misreading that the platform itself cost $1 billion. **The case must not add this figure to the lab ceiling**; they are different kinds of number.
- It is Lilly's own estimate. No independent source checks it, and A15 and A16 repeat it.

### 2.3 Announced versus operational technology. **The status on the decision date is: announced and under construction; not shown to be operational**
| Item | What pre-decision sources say | Status on 2026-01-12 |
|------|--------------------------------|----------------------|
| Supercomputer | A3: Lilly "is building"; no completion date. A10 (Ricks, recorded around Oct 28): "should be done by the end of the year" (machine transcript) | **Announced; under construction.** No pre-decision source confirms it was running. Go-live reports (Feb 2026) are retrospective and cannot be used in the narrative |
| Co-innovation lab | A5: "expected to begin in South San Francisco early this year" | **Announced that day; not yet operating** |
| TuneLab | A1: launched Sept 9, 2025; A2: "Now live"; A16: "about a dozen startups have joined" | **Operating since Sept 2025**, at small scale (Lilly-sourced count) |
| NVIDIA Clara models on TuneLab | A3 and A5: "will include … as part of a future workflow offering" | **Planned** |

### 2.4 Federated learning architecture versus demonstrated security. **The architecture is CORROBORATED; security is UNVERIFIED**
- Architecture is asserted by Lilly (A1: "hosted by a third-party and employs federated learning"), described by the vendor (A2: Rhino FCP deploying NVIDIA FLARE), and recorded by an independent outlet from company information (A16: models go to "nodes", updates to "a central server").
- **No source examined contains a security audit, threat model, penetration test, or benchmark** of TuneLab. A2's "securely" is the vendor's word.
- A16 states the trade-off plainly: "Lilly can refine its AI models and use data contributed by participating companies." Member terms are not public.
- A23 (MELLODDY) shows cross-pharma federated learning worked on "a platform audited for privacy and security", with modest gains. That is evidence of **feasibility in a different system**, not of TuneLab's security.
- Still missing (gap G11): literature on what model updates can leak (membership inference, gradient inversion), and on extracting information from a model by repeated querying.

### 2.5 Clinical trial success rates, sample sizes and limitations. **VERIFIED** (A22), with the caveats made explicit
- Phase I: "As of 2023 December, 24 AI-discovered molecules had completed Phase I trials, of which 21 were successful", which the paper describes as "a success rate of 80–90%".
- Phase II: "ten AI-discovered molecules have completed trials of which four were successful", or 40%, "in line with historical industry averages of 30–40%".
- Limitations stated by the authors: "this is very much a preliminary analysis"; "albeit on a limited sample size".
- **Independence**: the authors are all at Boston Consulting Group (affiliations on the paper), a firm that sells AI advisory services. The paper is peer-reviewed, but it should be labeled **INTERESTED**, not INDEPENDENT.
- Supporting evidence: A24 cites "the nearly 95% failure rate between Phase 1 and BLA" and notes that most AI-first molecules act on "previously established targets". A24's 40–50% cost and timeline reduction is a **secondary citation**, limited to "programs built around established chemical families and well-understood targets".

### 2.6 Executive titles and quotations
| Item | Result | Source |
|------|--------|--------|
| Ricks's title | **VERIFIED**: "Chair, President, and Chief Executive Officer (CEO) (since 2017)" (10-K); "chair and CEO of Lilly" (A5); "Lilly chair and CEO" (Q3) | A12, A5, Q3 |
| Rau's title | **VERIFIED**: "Executive Vice President and Chief Information and Digital Officer (since 2021)"; Apple 2011–2021; formerly a McKinsey partner | A12, A3 |
| Ricks quote in A5 | Text **matches except one word**. The NVIDIA copy reads "Combining our **volumes** of data…"; Perplexity wrote "volume". **Unresolved** (E04): Lilly's own copy was unreadable and may differ | A5 |
| Rau "decades of data" | **VERIFIED** (excerpt) | A3 |
| Ricks, A10 passages | Present in the partial machine transcript. **One misattribution**: "AI has not been all that helpful at that step" was said by the co-host, not Ricks (E02) | A10 |
| Ricks, A11 passages | **VERIFIED** in substance against the publisher transcript; Perplexity silently tidied the wording (E03) | A11 |
| Rau quotes in A7 (McKinsey) | **NOT CHECKED**: source not retrieved | A7 |
| Rau quote in A20 | **NOT CHECKED**: source not retrieved | A20 |

**New background fact**: Ricks says "I started my career at IBM" (A11). This is relevant to the protagonist's credentials (C03); confirm it against an independent profile.

### 2.7 Publication dates and hindsight bias
- Pre-decision dates **confirmed** from page text or metadata: A1 and A2 (Sept 9, 2025), A16 (Sept 9, 2025, Gwendolyn Wu), A3 (Oct 28, 2025), Q3 (Oct 30, 2025), A11 (Nov 19, 2025), A10 (published Nov 11, 2025; **recorded around Oct 28**), A5 (Jan 12, 2026), A13 (January 2025), A22 (June 2024 issue), A23 (2024), A24 (June 4, 2025; correction June 28, 2025), A12 (filed Feb 19, 2025).
- **Hindsight risks found**:
  1. The bibliography cross-checks the FY2024 figures against the **FY2025 10-K (Feb 2026)**. The figures were re-checked here against the FY2024 filing itself.
  2. Part C (14 sources, including the Feb 2026 "LillyPod" go-live and Rau's "overhyping is a potential killer" remark) **must stay out of the narrative**. It is quarantined in the registry.
  3. **Claude's own research plan** asked for Q4 2025 earnings materials (published Feb 2026) as though they were pre-decision sources (E08).
  4. The NVIDIA newsroom page carried a "December 1, 2026" sidebar of later news. Only the release body was saved.

### 2.8 Is the "independent" journalism independent evidence?
- **Mostly not, for facts about Lilly.** A16 is editorially independent, but its facts come from Lilly (the head of TuneLab, company materials). It *corroborates what Lilly said*, not *whether it is true*. The bibliography itself notes that A15 (Reuters) "largely restates the release".
- What the independent outlets add is **selection and framing**: A16 surfaces Lilly's gain from contributed data, and per the bibliography A19 and A20 report figures that conflict with the release.
- **The genuinely independent evidence in the retrieved set is about the field, not about Lilly**: the FDA guidance (A13), MELLODDY (A23), and, with interests noted, A22 and A24. **No independent analyst assessment of Lilly's AI strategy has been retrieved** (gap G15).

---

## 3. Other material findings

- **The FDA guidance explicitly excludes drug discovery**, which the bibliography only suggested. A13: "This guidance does not address the use of AI models (1) in drug discovery or (2) when used for operational efficiencies…". As of the decision date, Lilly's discovery AI therefore sat **outside** FDA's draft credibility framework. Lilly must set its own validation bar, and that bears directly on the case dilemma. *[Corrected 2026-12-14 (E26): the guidance excludes discovery from its own scope only. That does not establish the absence of other regulatory, scientific or internal validation obligations; those were not examined.]*
- **A13's "800 comments / 300 submissions" figures** are attributed in the bibliography to the Federal Register notice, which was not retrieved. They do not appear in the guidance PDF. **UNVERIFIED.**
- **A24 author's affiliation** is Powerhouse Biology (San Carlos, CA), a company whose work is the functional human data the author recommends. The bibliography said the affiliation "was not captured" and labeled the piece INDEPENDENT. It is **INTERESTED** (E06).
- **TuneLab model count at launch**: 16 (A2, vendor). The bibliography's 18 (B5) was not retrieved. The conflict stands.
- **ChatGPT's FY2024 10-K identification is correct**: accession 0000059478-25-000067 corresponds to the FY2024 10-K filed 2025-02-19.

---

## 4. What this verification did NOT cover
- Part A sources outside the priority list: A4, A6, A8, A9, A14, A15, A17, A18, A21. **Not retrieved; their bibliography claims are unverified.**
- Part B (B2–B14) and Part C: **not retrieved** (B1 by accident only).
- No audio was checked. Every podcast quotation remains a transcript reading.
- The 10-K's financial statements were not read as text, so acquired IPR&D and capex are unverified.
- Copies: A1, A3 and A5 were read from syndicated or partner copies, not Lilly's own pages.
