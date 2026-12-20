# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

**Registered 2026-12-14**; follow-up and compliance-milestone sources added the same day with the student's approval. Counts cover the 45 core entries (A1–A32, Q3, B1, F01–F11), computed from the tables below by script. Parts B and C are listed separately below and are not counted.

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 19 | Full text committed in `sources/`: A1, A5, A13, A22, A23, A24, A28, B1, F01, F02, F03, F04, F06, F07, F09, F12, F13, F14, Q3 |
| T2 — Partial | 16 | Excerpts or notes committed (full text of some held locally in `sources/_restricted/`): A2, A3, A10, A11, A12, A14, A16, A25, A26, A27, A29, A30, F05, F08, F10, F11 |
| T3 — Referenced | 13 | Not retrieved: A4, A6, A7, A8, A9, A15, A17, A18, A19, A20, A21, A31, A32 |
| **Total** | **48** | |

Changes on 2026-12-14:
- Follow-up: added F01–F11, A25 and A26; A14 moved T3 → T2.
- Compliance milestone: added A27–A32.
- Main Case Section 2 (2026-12-14): Q3 moved T2 → T1 after the full release text was retrieved and committed.

**Local-only full texts** (`sources/_restricted/`, git-ignored for copyright): A2, A10 (partial), A11, A16, F05, F08, F10, F11, A25, A26, A27, A29, A30. They stay available on this machine for `/verify-quotes`, but **someone cloning the public repo will see only the notes files**.

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| A10 | Cheeky Pint Ep. 18 | T2 | Pub. 2025-11-11 (recorded around 2025-10-28) | David Ricks; John Collison; Patrick (co-host) | COMPANY (CEO speaking); hosts are tech entrepreneurs | `transcripts/2025-11-11_CheekyPint_Ricks_NOTES.md` (+ restricted) | **ASR, partial (0:00–4:14), unofficial (spoken.md)**. Supercomputer "on-prem", "should be done by the end of the year"; no machine-discovered drug in clinic yet; "10 to 15 percent of human biology". ⚠ Co-host line misattributed by Perplexity (E02) |
| A11 | T. Rowe Price *The Angle*, "The Long View" | T2 (full transcript local) | 2025-11-19 | David Ricks; Eric Veiel (T. Rowe Price CIO) | COMPANY in an INTERESTED venue (asset manager) | `transcripts/2025-11-19_TRowePrice-Angle_Ricks_NOTES.md` (+ restricted) | Publisher transcript, method undisclosed, not checked against audio. "early innings… We don't have big breakthroughs"; NVIDIA supercomputer for "foundational models for science"; manufacturing "really clean data" |
| A7 | McKinsey, "The most important part of the technology puzzle: People" | T3 | 2024-12-17 (per bibliography) | Diogo Rau | INTERESTED: McKinsey sells DT services, **and Rau is a former McKinsey partner** (10-K) | — | **Not retrieved** (timeout). Bibliography says "edited"; if so, no verbatim quotes |
| A8 | NBIM *In Good Company* Ep. 124 | T3 | 2025-02-19 (per bibliography) | David Ricks; Nicolai Tangen | COMPANY in an INTERESTED venue (investor) | — | Not retrieved |
| A9 | Chief Executive, "CEO of the Year" | T3 | 2025-10-21 (per bibliography) | David Ricks | COMPANY in an award profile | — | Not retrieved |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| A12 | Lilly Form 10-K FY2024 (accn 0000059478-25-000067) | T2 | Filed 2025-02-19 | Annual report | COMPANY | `financial/2025-02-19_Lilly_10-K-FY2024_NOTES.md` | Revenue $45,042.7M; R&D $10,990.6M; net income $10,590.0M (2024). Titles of Ricks and Rau. AI risk factor. **Acquired IPR&D and capex unverified.** Needs a T1 PDF |
| Q3 | Lilly Q3 2025 results (8-K Ex. 99.1) | T1 | 2025-10-30 | Earnings release | COMPANY | `financial/2025-10-30_Lilly_Q3-2025-results_release.txt` (full release, PR Newswire text via Finviz, retrieved 2026-12-14; earlier notes file kept) | Revenue $17,600.8M (+54%); R&D $3,465.7M; FY25 guidance $63.0–63.5B; **Mounjaro $6,515.1M (+109%), Zepbound $3,588.1M (+185%)**; Ricks: "continued demand for our incretin portfolio"; no AI spend disclosed |

---

## News Coverage (including company releases)

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| A1 | Lilly TuneLab launch release | T1 | 2025-09-09 | PR Newswire (via Finviz copy) | Eli Lilly | COMPANY | `news/2025-09-09_Lilly-PRN_TuneLab-launch-release.md`. "over $1 billion" = **cost of the data**; federated learning; third-party hosted; data-for-access |
| A2 | Rhino FCP blog | T2 (full text local) | 2025-09-09 | rhinofcp.com | The Rhino Team | INTERESTED: TuneLab's technology vendor | `news/2025-09-09_Rhino_TuneLab-federated-backend_NOTES.md`. Rhino FCP + NVIDIA FLARE; 16 models; no security evidence |
| A3 | Lilly supercomputer release | T2 | 2025-10-28 | PR Newswire (Seeking Alpha reprint, excerpts) | Eli Lilly | COMPANY | `news/2025-10-28_Lilly-PRN_AI-supercomputer-release_NOTES.md`. "is building"; "more than 1,000 B300 GPUs"; Rau "decades of data"; no cost; no completion date |
| A5 | NVIDIA–Lilly co-innovation lab release | T1 | 2026-01-12 | NVIDIA newsroom (joint release) | NVIDIA and Lilly | COMPANY + INTERESTED partner | `news/2026-01-12_NVIDIA-Lilly_co-innovation-lab-release.md`. **"up to $1 billion" over five years**; South San Francisco "early this year"; Ricks quote ("volumes"; see E04) |
| B1 | NVIDIA BioNeMo adoption release | T1 | 2026-01-12 | NVIDIA newsroom PDF | NVIDIA | INTERESTED | `news/2026-01-12_NVIDIA_BioNeMo-adoption-release_B1.pdf`. Other partners announced the same day, so the Lilly lab is not NVIDIA's only life-sciences tie-up |
| A16 | "Lilly to give biotech startups access to AI tools" | T2 (full text local) | 2025-09-09 | BioPharma Dive | Gwendolyn Wu | INDEPENDENT outlet; **facts sourced from Lilly** | `news/2025-09-09_BioPharmaDive_TuneLab_NOTES.md`. Rhino named; "Lilly can refine its AI models and use data contributed"; "about a dozen startups" |
| A4 | NVIDIA blog on the Lilly AI factory | T3 | 2025-10-28 (per bibliography) | blogs.nvidia.com | NVIDIA | INTERESTED | Not retrieved. 1,016 GPUs (vendor) |
| A6 | Lilly Gateway Labs San Diego release | T3 | 2025-09-26 (per bibliography) | Lilly IR | Lilly | COMPANY | Not retrieved. TuneLab as a Catalyze360 pillar (also stated in A1: verified) |
| A15 | Reuters, TuneLab launch | T3 | 2025-09-09 (per bibliography) | Reuters | — | INDEPENDENT; restates the release | Not retrieved |
| A17 | Reuters, supercomputer | T3 | 2025-10-28 (per bibliography) | Reuters | — | INDEPENDENT | Not retrieved |
| A18 | R&D World, supercomputer vs. Recursion BioHive-2 | T3 | Oct 2025, day unverified | R&D World | — | INDEPENDENT | Not retrieved |
| A19 | Reuters, "Nvidia, Eli Lilly to spend $1 billion…" | T3 | 2026-01-12 (per bibliography) | Reuters | Stephen Nellis (per bibliography) | INDEPENDENT | **Not retrieved: 401, and fallback refused by permission system.** Reported "will spend $1 billion" and "location will be announced in March" are UNVERIFIED |
| A20 | Fierce Biotech, "Lilly, Nvidia tag on partnership…" | T3 | 2026-01-12 (per bibliography) | Fierce Biotech | Angus Liu (per bibliography) | INDEPENDENT | **Not retrieved: 403.** Reported "more than $1 billion" and Powell/Rau quotes are UNVERIFIED |
| A21 | Endpoints, "first AI-designed drugs fall short" | T3 | 2023-10-19 (per bibliography) | Endpoints News | Andrew Dunn (per bibliography) | INDEPENDENT | Not retrieved (paywall) |

---

## Industry, Regulatory & Research Sources

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| A13 | FDA draft guidance, AI to support regulatory decision-making | T1 | January 2025 | U.S. FDA | INDEPENDENT (regulator) | `reports/2025-01_FDA_Draft-Guidance_AI-Regulatory-Decision-Making.pdf` | Risk-based credibility framework; "context of use". **Explicitly excludes AI "in drug discovery"** |
| A22 | Jayatunga et al., "How successful are AI-discovered drugs in clinical trials?" | T1 | *Drug Discov. Today* 29(6), June 2024 | Elsevier; Zenodo copy (CC BY-NC-ND 4.0) | **INTERESTED**: all authors at BCG, which sells AI advisory services; peer-reviewed | `reports/2024-06_Jayatunga-BCG_…pdf` | Phase I 21/24 (80–90%); Phase II 4/10 (40%); "preliminary analysis" |
| A23 | MELLODDY, cross-pharma federated learning | T1 | *J. Chem. Inf. Model.* 2024 | ACS; PMC (CC BY-NC-ND 4.0) | INDEPENDENT of Lilly (Lilly not among the 10 partners); consortium advocates FL | `reports/2024-04-08_MELLODDY_JCIM_full-text.txt` | 2.6+ billion data points; 21+ million molecules; 40+ thousand assays; audited platform; RIPtoP >4% AUC-PR / 2% R² for most partners; saturating returns |
| A24 | Jacobson, "The AI drug revolution needs a revolution" | T1 | *npj Drug Discovery* 2:10, 2025-06-04 (correction 2025-06-28) | Nature (CC BY-NC-ND 4.0) | **INTERESTED**: author at Powerhouse Biology, aligned with her recommendation | `reports/2025-06-04_Jacobson_…full-text.txt` | ~95% Phase 1→BLA failure; most AI-first molecules on established targets; 40–50% savings (secondary, narrow) |
| A14 | DiMasi, Grabowski & Hansen, "Innovation in the pharmaceutical industry: New estimates of R&D costs" | T2 | *J. Health Econ.* 47, online 2016-02-12 | Elsevier (abstract via Europe PMC) | **UNKNOWN**: cost data from a confidential survey of 10 firms; Tufts CSDD funding and disclosures not checked | `reports/2016_DiMasi-Grabowski-Hansen_JHealthEcon_ABSTRACT-NOTES.md` | **Abstract only.** Mean capitalised pre-approval cost $2,558M (2013 $, 10.5%); out-of-pocket $1,395M; with post-approval $2,870M. See `research/rd-cost-comparison.md` |

---

## Follow-up sources (registered 2026-12-14, student approval)

Found in the targeted follow-up (`research/followup-sources-2026-12-14.md`) plus two found while resolving the executive-interview requirement (A25, A26). **None of F01–F11 is evidence about Lilly**; they are industry, technical or regulatory context. Reading depth for each is in `research/evidence-boundaries.md` §1.

**Verification status** is a separate field from tier and independence:
- **CHECKED-FULL**: bibliographic details, affiliations and disclosures read from the source itself; full text held.
- **CHECKED-PARTIAL**: as above, but only parts were read or held (named in the row).
- **ABSTRACT-ONLY**: only the abstract was read.

| # | Source | Tier | Date | Authors / publisher (affiliations as read from the source) | Independence | Verification status | Processing | Local file | Use and limits |
|---|--------|------|------|------------------------------------------------------------|--------------|---------------------|------------|------------|----------------|
| F01 | Autorité de la concurrence, generative-AI sector opinion, press release | T1 (release) | 2024-06-28 | French competition authority | INDEPENDENT (regulator) | CHECKED-PARTIAL: release read in full; **Opinion 24-A-05 not read** | VERBATIM | `reports/2024-06-28_Autorite-concurrence_GenAI-opinion_press-release.txt` | Regulator names sector dependence on CUDA as a concern; *potential* risks only. Not about Lilly |
| F02 | Davis et al., "Taking GPU Programming Models to Task for Performance Portability" | T1 | arXiv 2024-02-14; v4 2025-09-04; **peer-reviewed, ICS '25 (June 2025)** per the v4 PDF | U. Maryland (5); Lawrence Livermore National Laboratory (3). NSF and DOE funding | INDEPENDENT | CHECKED-PARTIAL: abstract, conclusion, acknowledgments | EXTRACTED (PDF) | `reports/2025-09-04_Davis-et-al_GPU-performance-portability_arXiv2402.08950v4_CC-BY-NC-SA.pdf` | No guaranteed performance across GPU vendors, **but portability improving (esp. SYCL)**. HPC proxy apps, not AI workloads |
| F03 | Pejó, Remeli, Arany, Galtier, Ács, "Collaborative Drug Discovery: Inference-level Data Protection Perspective" | T1 | arXiv 2022-05-13; v2 2022-06-09 | CrySyS Lab, BME (Pejó, Ács); Cambridge (Remeli, work done at CrySyS); KU Leuven (Arany); **Owkin** (Galtier). Funded by **IMI2 MELLODDY grant (EU/EFPIA)** and Hungarian ministry | **INTERESTED** (partly): one author from the consortium's FL technology provider; consortium-funded | CHECKED-PARTIAL: abstract, conclusions, acknowledgments; results tables not read. **Peer-reviewed version not found** | EXTRACTED (PDF) | `reports/2022-06-09_Pejo-et-al_collaborative-drug-discovery-privacy_arXiv2205.06506v2_CC-BY-NC-ND.pdf` | Leakage via model updates; mitigations and their accuracy cost. MELLODDY setting, public data. Not TuneLab |
| F04 | Krüger, Östman, Mervin, Tetko, Engkvist, "Publishing neural networks in drug discovery might compromise training data privacy" | T1 | *J. Cheminform.* 17:38, **2025-03-26** (preprint arXiv 2024-10-22) | **AstraZeneca R&D** (Krüger, Mervin, Engkvist); TU Munich and Helmholtz Munich (Krüger); Helmholtz Munich (Tetko); AI Sweden (Östman); Chalmers (Engkvist). EU MSCA and Vinnova funding; "no competing interests" declared | **INTERESTED**: 3 of 5 authors at AstraZeneca, a Lilly competitor (finding runs against their own model-sharing interest) | CHECKED-PARTIAL: abstract, discussion (part), funding, CoI; results tables not read | EXTRACTED (journal text) | `reports/2025-03-26_Kruger-et-al_JCheminf_membership-inference_full-text.txt` | Membership inference on **published** models; minority-class molecules most exposed. Not TuneLab |
| F05 | Zhu, Liu, Han, "Deep Leakage from Gradients" | T2 | arXiv 2019-06-21; v2 2019-12-19; NeurIPS 2019 | MIT (all). Supported by MIT-IBM Watson AI Lab, Intel, Facebook, AWS | INDEPENDENT of Lilly and NVIDIA | CHECKED-PARTIAL: abstract, intro, conclusion, acknowledgments | EXTRACTED (PDF, local) | `reports/2019_Zhu-Liu-Han_Deep-Leakage-from-Gradients_NOTES.md` (+ restricted) | Concept source: shared gradients can leak training data. Images and text only |
| F06 | Bender & Cortés-Ciriano, "AI in drug discovery: what is realistic, what are illusions? Part 2" | T1 | *Drug Discov. Today* 26(4):1040–1052, April 2021 | Bender: **U. Cambridge and AstraZeneca R&D**; **shareholder of Healx Ltd. and PharmEnable Ltd.** (AI drug-discovery firms). Cortés-Ciriano: EMBL-EBI | **INTERESTED** (corrected from INDEPENDENT; see E12) | CHECKED-PARTIAL: abstract, highlights, affiliations, CoI; body not read in full | EXTRACTED (journal text) | `reports/2021-04_Bender-CortesCiriano_DrugDiscovToday_Part2_full-text.txt` | Data, not algorithms, limits AI in discovery. Pre-foundation-model. **Part 1 not checked** |
| F07 | Sertkaya, Beleche, Jessup, Sommers, "Costs of Drug Development and R&D Intensity in the US, 2000-2018" | T1 | *JAMA Netw. Open* 7(6):e2415445, 2024-06-28 | Eastern Research Group (contractor); HHS/ASPE. HHS-funded | INDEPENDENT | CHECKED-FULL for the parts used (see evidence-boundaries §1) | EXTRACTED (journal text) | `reports/2024-06-28_Sertkaya-et-al_JAMANetwOpen_drug-development-costs_full-text.txt` | Mean $879.3M with failures and capital (2018 $, 11%). Nonclinical cost **imputed** from DiMasi ratio |
| F08 | Wouters, McKee, Luyten, "Estimated R&D Investment Needed to Bring a New Medicine to Market, 2009-2018" | T2 | *JAMA* 323(9):844–853, 2020-03-03; **corrected 2022-09-20** | LSE; LSHTM; KU Leuven. McKee: grants outside the work | INDEPENDENT | CHECKED-PARTIAL: abstract, methods excerpts, limitations, disclosures | VERBATIM (local) | `reports/2020-03-03_Wouters-McKee-Luyten_JAMA_RD-investment_NOTES.md` (+ restricted) | Corrected median $985.3M, mean $1,335.9M (2018 $, 10.5%). Excludes large firms like Lilly |
| F09 | Mulcahy, Rennane, Schwam, Dickerson, Baker, Shetty, "Use of Clinical Trial Characteristics to Estimate Costs of New Drug Development" + RAND release | T1 | *JAMA Netw. Open* 8(1):e2453275, 2025-01-02; release 2025-01-07 | RAND (all). Funded by Arnold Ventures (no role in design or analysis); Baker: Genentech grants outside the work, spouse at Takeda | INDEPENDENT (funder has a drug-pricing policy stance) | CHECKED-PARTIAL: abstract, methods, limitations, disclosures; full release | EXTRACTED (journal XML) + VERBATIM (release) | `reports/2025-01-02_Mulcahy-et-al-RAND_JAMANetwOpen_RD-costs_full-text.txt`; `reports/2025-01-07_RAND_drug-cost-outliers_press-release.txt` | Median $708M, mean $1.31B (2019 $, 8.1%); large firms 27.4% lower mean cost per patient-month |
| F10 | Semafor, "How Paul Hudson runs Sanofi's AI 'Fight Club'" | T2 | 2025-09-12 | Andrew Edgecliffe-Johnson (Semafor) | INDEPENDENT outlet; **COMPANY claims of a competitor** | CHECKED-FULL (article) | VERBATIM article; quotes may be edited | `news/2025-09-12_Semafor_Sanofi-Hudson-AI-Fight-Club_NOTES.md` (+ restricted) | Contrast: CEO-led AI governance. Sanofi only |
| F11 | Fortune, Sanofi CEO on "AI washing" | T2 | 2024-11-11 | Alexa Mikhail (Fortune) | INDEPENDENT outlet; **COMPANY claims of a competitor** | CHECKED-FULL (article) | VERBATIM | `news/2024-11-11_Fortune_Sanofi-Hudson-AI-washing_NOTES.md` (+ restricted) | Ethics review board; caution on overclaiming. Sanofi only |
| F12 | FDA-approved prescribing information, ZEPBOUND (tirzepatide), NDA 217806, revised 03/2024 | T1 | 2024-03 | U.S. FDA (Drugs@FDA); labeling text written by Lilly and approved by FDA | COMPANY text, **regulator-approved** |  |  | `regulatory/2024_FDA_Zepbound-prescribing-information_217806s003.pdf` | "ZEPBOUND (tirzepatide) ... contains tirzepatide, a GIP receptor and GLP-1 receptor agonist" (§11). Resolves VD22. https://www.accessdata.fda.gov/drugsatfda_docs/label/2024/217806s003lbl.pdf |
| F13 | Novo Nordisk Foundation, "Denmark's first AI supercomputer is now operational" (Gefion) | T1 | 2024-10-23 | Novo Nordisk Foundation (press release) | INTERESTED (funder; NVIDIA CEO quoted) |  |  | `news/2024-10-23_NovoNordiskFoundation_Gefion-operational_release.txt` | NVIDIA DGX SuperPOD, 1,528 H100 GPUs; owned and operated by DCAI, funded by the Foundation (~DKK 600M) and EIFO (DKK 100M); offered to customers; GPUs faster than CPUs for AI. Does not say Novo Nordisk (the company) uses it. https://novonordiskfonden.dk/en/news/denmarks-first-ai-supercomputer-is-now-operational/ |
| F14 | U.S. FDA, "The Drug Development Process", Steps 1–4 (discovery and development; preclinical research; clinical research; FDA drug review) | T1 | Content current as of 2018-01-04 | U.S. FDA (patient information pages) | INDEPENDENT (regulator) |  |  | `regulatory/2018-01-04_FDA_Drug-Development-Process_steps1-4.txt` | Phase 1 "20 to 100", "Safety and dosage"; Phase 2 "Efficacy and side effects"; Phase 3 "300 to 3,000", "1 to 4 years"; IND "must go through before clinical research begins"; NDA contents. Resolves most of VD29. https://www.fda.gov/patients/drug-development-process/step-3-clinical-research (and steps 1, 2, 4) |
| A25 | *Inside the ICE House*: Thomas Fuchs interview | T2 (full transcript local) | **2025-09-04** | Thomas Fuchs (Lilly SVP & chief AI officer); host Lance Glinn (ICE) | **COMPANY** speaker, **INTERESTED** venue (ICE/NYSE, Lilly's listing exchange) | CHECKED-FULL (transcript); not checked against audio | ⚠ **EDITED** (stated) with visible transcription errors | `transcripts/2025-09-04_ICE-House_Fuchs_NOTES.md` (+ restricted) | Pre-decision Fuchs voice: build-vs-buy rule, "AI registry" with risk review, chemist buy-in, timeline caution. **Outcome claims unverified** |
| A26 | pharmaphorum, "Lilly names Thomas Fuchs as its first chief AI officer" | T2 | 2024-10-09 | Phil Taylor (pharmaphorum) | INDEPENDENT outlet; facts from Lilly | CHECKED-FULL (article) | VERBATIM | `news/2024-10-09_pharmaphorum_Lilly-names-Fuchs-CAIO_NOTES.md` (+ restricted) | Appointment, mandate, prior roles. Exact announcement/effective dates (Oct 8 / Oct 21) unverified |

### Added 2026-12-14 (compliance milestone): market size and industry-analyst perspectives

See `research/market-and-analyst-evidence.md`. Same columns as above.

| # | Source | Tier | Date | Authors / publisher | Independence | Verification status | Processing | Local file | Use and limits |
|---|---|---|---|---|---|---|---|---|---|
| A27 | Deloitte, *Measuring the return from pharmaceutical innovation*, 15th ed. | T2 | March 2025 | Deloitte Centre for Health Solutions | **INTERESTED** (consultancy selling to biopharma) | CHECKED-PARTIAL: method, IRR, cost, AI passages | EXTRACTED (PDF, local) | `reports/2025-03_Deloitte_Measuring-return-pharma-innovation-15th_NOTES.md` (+ restricted) | **Industry-analyst perspective.** Top-20 cohort IRR 5.9% (3.8% excl. GLP-1s); cost per asset $2.23B; AI's "upfront … costs are significant" |
| A28 | IQVIA Institute, *Global Trends in R&D 2025*, press release | T1 (release) | 2025-04-15 | IQVIA | **INTERESTED** (sells R&D, data and AI services) | CHECKED-FULL (release); report not retrieved | VERBATIM | `reports/2025-04-15_IQVIA_Global-Trends-in-RD-2025_press-release.txt` | Biopharma funding $102B in 2024 (funding, not R&D spend); 65 launches; trial starts |
| A29 | IQVIA Institute, *Global Use of Medicines 2025: Outlook to 2029*, webinar deck | T2 | 2025-08-27 | IQVIA | **INTERESTED** | CHECKED-PARTIAL: deck pages 1–13 | EXTRACTED (PDF, local) | `reports/2025-08-27_IQVIA_Global-Use-of-Medicines-2025-webinar_NOTES.md` (+ restricted) | **Market size.** FORECAST $2.4Tn by 2029 (list prices); MEASURED oncology $252Bn in 2024; obesity +$50.7Bn forecast |
| A30 | Lilly Q3 2025 earnings call (Motley Fool transcript) | T2 | 2025-10-30 | Lilly management; 14 sell-side analysts | COMPANY answers; analysts INTERESTED | CHECKED-FULL (transcript); not checked against webcast | ⚠ Not verbatim: publisher warns of errors and partial LLM generation | `transcripts/2025-10-30_Lilly-Q3-2025-earnings-call_NOTES.md` (+ restricted) | Investor lens: no AI-related term in the transcribed call, two days after the supercomputer release. **Absence, not an analyst conclusion** |
| A31 | McKinsey Global Institute generative-AI value estimate for pharma and medical products ("$60–110 billion a year", per search snippets) | T3 | 2023–24 (unverified) | McKinsey | INTERESTED | **NOT VERIFIED**: four fetch attempts failed | — | — | Do not cite until read from the source |
| A32 | CBO, *Research and Development in the Pharmaceutical Industry* | T3 | 2021-04 (per search) | U.S. Congressional Budget Office | INDEPENDENT | **NOT VERIFIED**: cbo.gov returned 403 | — | — | Snippets give $83B industry R&D in 2019. Do not cite until saved (US government work: committable in full) |

---

## Supplementary (Part B) and Retrospective (Part C) Sources: referenced only

- **Part B (B2–B14)**: T3, not retrieved. See `research/perplexity-annotated-bibliography.pdf`. Note B6 (WIRED) is **Lilly-sponsored content**: COMPANY, never cite as journalism. Perplexity's "excluded for credibility" list (CEO Insider Q&A; aggregator claims of Lilly–OpenAI and Lilly–Insilico deals) stays excluded.
- **Part C (14 sources, published after 2026-01-12)**: **QUARANTINED: not for the case narrative.** Usable only for an epilogue or the optional teaching note, clearly labeled as hindsight. Includes the Q4 2025 results, the FY2025 10-K, the Feb 2026 "LillyPod" go-live coverage, and Rau's MedCity remarks.

## Not-a-source research products
- `research/perplexity-annotated-bibliography.pdf`: AI-generated (Perplexity). Its claims are leads; see `research/source-verification.md`.
