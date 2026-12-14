# Verification Matrix

Every company-specific claim the case may rely on, with **what kind of claim it is** and
**whether it has been verified** recorded as separate, independent fields.

- **Classification** answers *what would it take to check this?* It does not change
  when evidence arrives.
- **Verification status** answers *has it been checked, and what did the check find?*
  It changes as research proceeds.

A claim can be well classified and completely unverified. A claim that a source
contradicts keeps its classification. Do not merge the two columns.

**Last updated**: 2026-12-14 (source-level verification; C23 added after follow-up)
**Summary** (computed): 46 claims · PARTIAL 7 · SUPPORTED 6 · VERIFIED 33

---

## Vocabularies

### Claim classification (what kind of claim)

| Class | Meaning | What settles it |
|-------|---------|-----------------|
| IDENTITY | Legal or proper name of an entity | Filing cover page, official registry |
| ROLE | A person's title or position on a date | Proxy statement, 10-K executive list, dated press release |
| BIO | A person's background or career facts | Company bio (COMPANY) plus an independent profile |
| EXISTENCE | A program, product, or partnership exists | Primary announcement plus independent coverage |
| MECHANISM | How a technology works or what it protects | Technical documentation, company plus independent technical description |
| QUANT | A number: money, units, counts, percentages | Filing or primary release; arithmetic checked |
| DATE | When an event occurred | Dated primary release or contemporaneous coverage |
| ATTRIBUTION | Who is responsible for, or said, something | Primary source naming the person |
| FRAMING | An interpretive or case-construction claim, such as a tension or decision moment | Evidence from several sources, including at least one INDEPENDENT; it remains the author's judgment |
| ELIGIBILITY | Whether the topic satisfies an assignment constraint | Count of sources actually gathered |

### Origin (where the claim came from: provenance, not evidence)

| Code | Meaning |
|------|---------|
| BRIEF | The student's approved configuration, which came out of earlier ChatGPT planning (Reported; see `ai-usage-log.md`) |
| CLAUDE-GK | Claude's general training knowledge, not checked against any source. Treat it as a lead, not a fact. |
| SOURCE | Taken directly from a registered source file |

### Verification status (what the checking found)

| Status | Meaning |
|--------|---------|
| UNVERIFIED | No source examined yet |
| SOURCE-LOCATED | A candidate source has been identified but not yet read against the claim |
| VERIFIED | The claim matches a registered source. Record the source ID, the locator (page, section, timestamp), and who checked it. |
| PARTIAL | Part of the claim is supported; the rest is unsupported or needs rewording |
| SUPPORTED | For FRAMING claims, or claims of absence ("not yet operational"): the evidence supports the claim, but it cannot be verified in the strict sense. It remains a judgment |
| CONTRADICTED | A source says otherwise. Keep the row and log the event in `ai-error-log.md` if an AI originated the claim. |
| REMOVED | Dropped from the case. Keep the row, with the reason. |

**Independence caveat.** A COMPANY source such as a Lilly or NVIDIA press release can
VERIFY that the company *announced* or *says* something. On its own it cannot VERIFY that
the thing works, or that it matters as much as the company says. For EXISTENCE and
MECHANISM claims, record which of these was verified.

---

## Matrix

| ID | Claim (as currently held) | Class | Origin | Status | Source found (ID + locator) | Checked by / date | Notes |
|----|---------------------------|-------|--------|--------|-----------------------------|-------------------|-------|
| C01 | The company's legal name is "Eli Lilly and Company" | IDENTITY | BRIEF | VERIFIED | A12 cover; A1 "Eli Lilly and Company (NYSE: LLY)" | Claude Code 2026-12-14 | — |
| C02 | David A. Ricks was Lilly's Chair and CEO on 2026-01-12 | ROLE | BRIEF | VERIFIED | A12: "Chair, President, and Chief Executive Officer (CEO) (since 2017)"; A5 (2026-01-12): "chair and CEO of Lilly" | Claude Code 2026-12-14 | The 10-K adds "President". Use the 10-K form for formal titles |
| C03 | Ricks's background and credentials | BIO | SOURCE | PARTIAL | A12: 28 years at Lilly; former SVP & president, Lilly Bio-Medicines; CEO since 2017. A11: "I started my career at IBM" | Claude Code 2026-12-14 | Education and an independent profile still missing (G04) |
| C04 | Diogo Rau is EVP and Chief Information and Digital Officer | ROLE | BRIEF; CLAUDE-GK | VERIFIED | A12: "Executive Vice President and Chief Information and Digital Officer (since 2021)"; A3 (Oct 2025) same title | Claude Code 2026-12-14 | Background: Apple 2011–2021; former McKinsey partner (A12). Note this relationship for A7 |
| C05 | Rau has operational responsibility for the AI initiative | ATTRIBUTION | BRIEF | PARTIAL | A3: Rau quoted as spokesman on the supercomputer ("decades of data") | Claude Code 2026-12-14 | A3 also quotes **Thomas Fuchs, SVP & chief AI officer**. Responsibility may sit with Fuchs as much as Rau; consider him for the case |
| C06 | TuneLab is a Lilly AI/ML platform giving biotechs access to Lilly-trained models; launched 2025-09-09 | EXISTENCE | BRIEF; CLAUDE-GK | VERIFIED (that it was announced and is operating) | A1 (2025-09-09); A2 "Now live"; A16 "about a dozen startups have joined" | Claude Code 2026-12-14 | Usefulness is not verified (no benchmarks). Membership figure is Lilly-sourced |
| C07 | TuneLab protects participants' proprietary data by federated learning | MECHANISM | CLAUDE-GK | PARTIAL: architecture CORROBORATED; security UNVERIFIED | A1 "hosted by a third-party and employs federated learning"; A2 Rhino FCP + NVIDIA FLARE; A16 nodes and central server | Claude Code 2026-12-14 | **No audit, threat model, or test found.** The case may say Lilly *describes* it as privacy-preserving, not that it *is* secure |
| C08 | Lilly is building large-scale AI compute on NVIDIA hardware | EXISTENCE | BRIEF; CLAUDE-GK | VERIFIED (that it was announced) | A3 (2025-10-28): "is building"; "more than 1,000 B300 GPUs"; owned and operated by Lilly | Claude Code 2026-12-14 | **Not shown to be operational on 2026-01-12** (C17). No cost disclosed |
| C09 | A Lilly–NVIDIA co-innovation lab exists | EXISTENCE | BRIEF | VERIFIED (that it was announced) | A5: "first-of-its-kind AI co-innovation lab" | Claude Code 2026-12-14 | Announced the same day. Not operating on the decision date |
| C10 | The co-innovation lab was announced on 2026-01-12 | DATE | BRIEF; CLAUDE-GK | VERIFIED | A5 dated "January 12, 2026", "J.P. Morgan Healthcare Conference" | Claude Code 2026-12-14 | — |
| C11 | Lab terms: amount, duration, location, staffing | QUANT | SOURCE | PARTIAL | A5: "up to $1 billion in talent, infrastructure and compute over five years"; "San Francisco Bay Area"; "expected to begin in South San Francisco early this year" | Claude Code 2026-12-14 | The split between Lilly and NVIDIA, cash vs. in-kind, and staffing are **not disclosed**. Reported conflicts (A19, A20) **unverified**: sources not retrieved |
| C12 | 2026-01-12 is a defensible decision moment | FRAMING | BRIEF | SUPPORTED (author's judgment) | C10 verified; reframed per D16: implementation, governance and scaling, not whether to announce | Student decision | Do not invent an undocumented go/no-go decision |
| C13 | Each of the five tensions has source support | FRAMING | BRIEF | PARTIAL | Reliability: A22, A24, A10, A11. Capital: A5, A12, Q3. Data protection: A1, A2, A16, A23. Competitive advantage: A18 (unchecked), B1. Partner dependency: A2, A3, A5 (NVIDIA at several layers) | Claude Code 2026-12-14 | Partner dependency rests on stack facts, not on any outside analysis (G10). Competitive advantage is thin (G12) |
| C14 | Enough public information (6+ substantive sources) | ELIGIBILITY | BRIEF | VERIFIED | 14 sources retrieved and checked across all four assignment categories | Claude Code 2026-12-14 | Quantity is met; independence is weaker (source-assessment.md) |
| C15 | TuneLab's "over $1 billion" is the estimated historical cost of the data, not spending on the platform | QUANT | SOURCE | VERIFIED | A1: "proprietary data obtained at a cost of over $1 billion" | Claude Code 2026-12-14 | Lilly's own estimate, not independently checked. **Never add it to the lab's $1B ceiling** |
| C16 | Lilly FY2024: revenue $45,042.7M; R&D $10,990.6M; net income $10,590.0M | QUANT | SOURCE | VERIFIED | A12 via SEC XBRL (accn 0000059478-25-000067) + MD&A text for revenue | Claude Code 2026-12-14 | Acquired IPR&D ($3,280M per bibliography) and capex **UNVERIFIED** |
| C17 | On 2026-01-12 the supercomputer was not yet confirmed operational | DATE | SOURCE | PARTIAL (revised 2026-12-14) | A3 "is building"; A10 (ASR) "should be done by the end of the year" | Claude Code 2026-12-14 | The Feb 2026 go-live is hindsight. The case should say "under construction / expected" **2026-12-14 independent verification (F01/F02): B1 (Jan 12) says the lab "follows the buildout" of Lilly's supercomputer, an "existing footprint". Documents now cite B1 and say only that no source gives an in-service date.** |
| C18 | AI-discovered molecules: Phase I 21/24 successful; Phase II 4/10 (as of Dec 2023) | QUANT | SOURCE | VERIFIED | A22 text | Claude Code 2026-12-14 | Authors call it "preliminary"; BCG authors (INTERESTED). Benchmarks per A22: Phase I 40% to 55–65%, Phase II 30–40%, from separate cited studies. The authors list three caveats (small sample; AI-native biotechs only; overlapping categories) |
| C19 | FDA's Jan 2025 draft AI guidance does not cover AI used in drug discovery | EXISTENCE | SOURCE | VERIFIED | A13: "This guidance does not address the use of AI models (1) in drug discovery…" | Claude Code 2026-12-14 | Lilly sets its own validation bar for discovery AI. Scope only: this does not establish the absence of other validation obligations (E26) |
| C20 | Federated learning across 10 pharma partners produced modest gains on an audited platform (MELLODDY) | MECHANISM | SOURCE | VERIFIED | A23 | Claude Code 2026-12-14 | Evidence of feasibility elsewhere. Says nothing about TuneLab's security. Independence: not Lilly-affiliated, but INTERESTED in the method (partner-company authors; two Owkin employees) |
| C21 | Ricks publicly said AI science is at an early stage ("early innings… We don't have big breakthroughs") | ATTRIBUTION | SOURCE | VERIFIED (publisher transcript) | A11 | Claude Code 2026-12-14 | Not checked against audio. Quote exactly, disfluencies included, or paraphrase |
| C22 | Q3 2025: revenue $17,600.8M (+54%); R&D $3,465.7M; FY25 guidance $63.0–63.5B | QUANT | SOURCE | VERIFIED | Q3 8-K Ex. 99.1 tables | Claude Code 2026-12-14 | — |
| C23 | Thomas Fuchs is Lilly's SVP and chief AI officer, appointed in October 2024, and spoke publicly about Lilly's AI programme before 2026-01-12 | ROLE | SOURCE (student, D22) | PARTIAL | A3 (Lilly, 2025-10-28): "senior vice president and chief AI officer at Lilly"; A26 (pharmaphorum, 2024-10-09): first chief AI officer, role starting "later this month"; A25 (ICE, 2025-09-04) interview | Claude Code 2026-12-14 | Title and month VERIFIED. Exact announcement and effective dates unverified (VD08). Middle initial unverified. A25 is EDITED: indirect speech only |
| C24 | The lab commitment is "up to $1 billion" over five years, joint with NVIDIA, for "talent, infrastructure and compute" | QUANT | SOURCE (A5) | VERIFIED (NVIDIA copy) | A5 body text | Claude Code 2026-12-14 | Split between the companies undisclosed. Lilly IR copy unread (VD02). Not an AI budget |
| C25 | No independent benchmark supports "most powerful supercomputer owned and operated by a pharmaceutical company" | ABSENCE | SOURCE (A3) | SUPPORTED (none found) | A3 is the only source; A4, A18 not retrieved | Claude Code 2026-12-14 | Present as a corporate assertion |
| C26 | TuneLab launched with 16 models (vendor) and "about a dozen startups" (Lilly's head of TuneLab, via press) | QUANT | SOURCE | VERIFIED (as attributed) | A2; A16 | Claude Code 2026-12-14 | Corporate assertions, not independent counts |
| C27 | Published drug-discovery models can leak training-set membership: 23 of 859 molecules identified at zero false-positive rate in one model | MECHANISM | SOURCE | VERIFIED | F04 Results, example model (Fig. 5 text) | Claude Code 2026-12-14 | Published models, not TuneLab. AstraZeneca authors |
| C28 | Industry cost-per-drug estimates: DiMasi $2,558M mean; Wouters $985.3M median / $1,335.9M mean; Sertkaya $879.3M mean; RAND $708M median / $1.31B mean | QUANT | SOURCE | VERIFIED (A14 abstract only) | A14, F07, F08, F09; `rd-cost-comparison.md` | Claude Code 2026-12-14 | Different bases: never average or present as a range |
| C29 | Deloitte top-20 cohort forecast IRR 5.9% (3.8% excluding GLP-1s); cost per asset $2.23B | QUANT | SOURCE | VERIFIED | A27 (restricted PDF text) | Claude Code 2026-12-14 | Cohort membership unverified (VD18) |
| C30 | No AI-related term appears in the transcribed Q3 2025 earnings call | ABSENCE | SOURCE | VERIFIED (transcript) | A30, script search | Claude Code 2026-12-14 | Transcript partly LLM-generated; not checked against the webcast |
| C31 | The French competition authority named the sector's dependence on NVIDIA's CUDA software as a concern (June 28, 2024) | ATTRIBUTION | SOURCE | VERIFIED | F01 press release | Claude Code 2026-12-14 | Full opinion not read. Says nothing about Lilly's own switching costs (VD06) |
| C32 | Q3 2025: Mounjaro revenue $6,515.1M (+109%); Zepbound $3,588.1M (+185%); Ricks attributes growth to "continued demand for our incretin portfolio" | QUANT | SOURCE | VERIFIED | Q3 full release text, Selected Revenue Highlights table and Ricks quote | Claude Code 2026-12-14 | Located via web search; figures read from the release, not from the search summary. Motley Fool "Takeaways" (LLM-generated) not used |
| C33 | R&D was about 24.4% of 2024 revenue; Mounjaro plus Zepbound were 57.4% of Q3 2025 revenue | QUANT (author calculation) | CLAUDE (calculation) | VERIFIED (arithmetic) | 10,990.6 / 45,042.7 = 24.4%; (6,515.1 + 3,588.1) / 17,600.8 = 57.4% | Claude Code 2026-12-14 | Labelled "author's calculation" in the case |
| C34 | Fuchs became Lilly's first chief AI officer (Oct 2024) with an enterprise-wide mandate; previously Mount Sinai dean for AI and Human Health, founder of Paige.AI; works "alongside" Rau | ROLE; BIO | SOURCE | VERIFIED (as reported) | A26: "first-ever chief artificial intelligence officer"; mandate list; "founded three companies, including ... Paige.AI"; "work alongside Lilly's chief information and digital officer, Diogo Rau" | Claude Code 2026-12-14 | Facts from Lilly via an INDEPENDENT outlet. **Reporting line not stated** in any source in hand; the case says so |
| C35 | Fuchs described Lilly's AI approach: buy what accelerates, build what differentiates (data incl. failed molecules); an AI registry of hundreds of projects with risk review (compliance, legal, cyber security); chemists brought on board by consensus building | ATTRIBUTION | SOURCE | VERIFIED (as attributed) | A25 transcript (EDITED) | Claude Code 2026-12-14 | Paraphrased only (EDITED source). CORPORATE ASSERTIONS: no independent check of the registry or adoption |
| C36 | Daniel Skovronsky is Lilly's chief scientific officer and president, Lilly Research Laboratories | ROLE | SOURCE | VERIFIED | A1 (2025-09-09) | Claude Code 2026-12-14 | A1 adds "and Lilly Immunology" |
| C37 | Lilly's Q3 2025 results do not report AI spending separately from R&D | ABSENCE | SOURCE | VERIFIED (full release text) | Q3 full release: no AI spending line; AI appears only in the risk statement and an announcement headline | Claude Code 2026-12-14 | Applies to the Q3 release; the 10-K is held as notes only (T2) |
| C38 | Zepbound contains tirzepatide, a GIP receptor and GLP-1 receptor agonist (the same molecule as Mounjaro) | MECHANISM | SOURCE (student-supplied URL) | VERIFIED | F12 FDA prescribing information, §1 and §11 | Claude Code 2026-12-14 | Closes VD22 |
| C39 | TuneLab terms and architecture: data from "hundreds of thousands of unique molecules"; partners contribute training data in return for access; third-party hosting; federated learning; 16 launch models on Rhino FCP with NVIDIA FLARE; about a dozen start-ups | EXISTENCE; MECHANISM; QUANT | SOURCE | VERIFIED (as announced and attributed) | A1; A16; A2 | Claude Code 2026-12-14 | COMPANY and vendor claims; privacy protection untested (C07) |
| C40 | The lab would use BioNeMo, "expands on" the supercomputer, adds NVIDIA Clara models to TuneLab, and would explore clinical, manufacturing and commercial uses; NVIDIA present in all three initiatives | EXISTENCE; FRAMING | SOURCE | SUPPORTED (facts verified in A5, A2, A3, Q3; the "every layer" reading is the author's) | A5; A2; A3; Q3 headline | Claude Code 2026-12-14 | Labelled "Author's interpretation" (VD26) |
| C41 | Section 5 tensions: BCG early clinical figures and "preliminary" caveat; FDA guidance scope; TuneLab data terms; leakage research on other systems; 10-K "data leakage"; NVIDIA's same-day BioNeMo announcements ("an open development platform"); MELLODDY saturating gains; CUDA concern; portability | FRAMING (built on verified QUANT, ATTRIBUTION, MECHANISM) | SOURCE | SUPPORTED | A22 (C18); A13 (C19); A16; F03, F04 (C27); A12; B1; A23 (C20); F01 (C31); F02 | Claude Code 2026-12-14 | Absence statements tracked as VD27 |
| C42 | Sections 6–7: three classroom alternatives (not Lilly proposals); status on 2026-01-12 (lab not begun; supercomputer not reported operational; no machine-discovered drug in the clinic, per Ricks); Hudson's "You don't delegate the revolution" | FRAMING | SOURCE | SUPPORTED | A5, B1, F01, A3, A25, A23 (alternatives); A5 "expected to begin… early this year", C17, A10 (status); F10 | Claude Code 2026-12-14 | Alternatives labelled as constructs (D36) |
| C43 | Gefion: NVIDIA DGX SuperPOD with 1,528 H100 GPUs, owned and operated by DCAI (funded by the Novo Nordisk Foundation and EIFO), offered to customers | EXISTENCE; QUANT | SOURCE | VERIFIED (as announced) | F13 | Claude Code 2026-12-14 | Not evidence that Novo Nordisk (the company) uses it |
| C44 | Technical Supplement synthesis: cost-per-drug estimates kept separate; ~95% Phase 1→BLA failure (interested author); IQVIA $2.4Tn forecast; no credible AI-discovery market size; leakage research; portability; FDA scope | FRAMING (built on verified sources) | SOURCE | SUPPORTED | F08, F09, A14, A24, A29, A28, F03–F05, F01, F02, A13, A22, A23 | Claude Code 2026-12-14 | General-background passages tracked as VD29 |
| C45 | FDA drug development stages: Phase 1 20–100 volunteers (safety and dosage); Phase 2 up to several hundred (efficacy and side effects); Phase 3 300–3,000, 1–4 years (efficacy, adverse reactions); IND before clinical research; NDA contents | QUANT; EXISTENCE | SOURCE | VERIFIED | F14 (FDA, content current as of 2018-01-04) | Claude Code 2026-12-14 | Used in Supplement §2, §7 and Main Case §5 |
| C46 | Sanofi's Hudson relies on what he calls his "AI Fight Club" (one person from each major function) and calls peers who hand AI execution to a CDO "Idiots" | ATTRIBUTION | SOURCE | VERIFIED (as reported) | F10 article text (restricted) | Claude Code 2026-12-14 | Company claims reported by press; no measured results |

---

## Assignment constraints checked by inspection (not company facts)

These are rule checks against the assignment text (§1.4), not factual claims about Lilly,
so they are kept out of the matrix count.

| Constraint | Result | Basis |
|-----------|--------|-------|
| (1) Real company, real initiative | Pending C06–C10 | Depends on verification |
| (2) Different from group project | Met | Eli Lilly and Company ≠ Dominion Energy |
| (3) Not a pure tech or born-digital firm | Met (student's call, which Claude agrees with) | Pharmaceuticals is healthcare, a listed traditional industry |
| (4) Sufficient public information | Pending C14 | Depends on gathered sources |

---

## Change log

| Date | Change | By |
|------|--------|----|
| 2026-12-13 | Matrix created; C01–C14 entered as UNVERIFIED | Claude Code (setup session) |
| 2026-12-14 | C01–C14 updated from retrieved sources; C15–C22 added. Statuses SUPPORTED (framing or absence-of-contrary) added | Claude Code |
| 2026-12-14 | C24–C31 added from the Additional Sources draft (claims used there and not already in the matrix) | Claude Code (same session as the draft) |
| 2026-12-14 | C18–C20 notes updated after the document-level review (benchmarks, FDA scope, MELLODDY interest) | Claude Code |
| 2026-12-14 | C32–C33 added for Main Case Section 2 | Claude Code |
| 2026-12-14 | C34–C37 added for Main Case Section 3 and the §2 revision; C33 wording set to 57.4% | Claude Code (same session as the draft) |
| 2026-12-14 | C38–C40 added (Zepbound label; Main Case Section 4) | Claude Code (same session as the draft) |
| 2026-12-14 | C41 added (Main Case Section 5) | Claude Code (same session as the draft) |
| 2026-12-14 | C42 added (Main Case Sections 6–7) | Claude Code (same session as the draft) |
| 2026-12-14 | C43–C44 added (Technical Supplement) | Claude Code (same session as the draft) |
| 2026-12-14 | C45–C46 added (final editing pass) | Claude Code (same session as the draft) |
