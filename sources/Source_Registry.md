# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

**Registered 2026-12-14** from the Perplexity bibliography plus the student's additions. Counts cover the 26 core entries (A1–A24, Q3, B1). Parts B and C are listed separately below and are not counted.

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 7 | Full text committed in `sources/`: A1, A5, A13, A22, A23, A24, B1 |
| T2 — Partial | 7 | Excerpts/notes committed; A2, A11 and A16 full text held locally in `sources/_restricted/` (not in git); A3, A10, A12 and Q3 partial: A2, A3, A10, A11, A12, A16, Q3 |
| T3 — Referenced | 12 | Not retrieved: A4, A6, A7, A8, A9, A14, A15, A17, A18, A19, A20, A21 |
| **Total** | **26** | |

**Local-only full texts** (`sources/_restricted/`, git-ignored for copyright): A2, A10 (partial), A11, A16. They stay available on this machine for `/verify-quotes`, but **someone cloning the public repo will see only the notes files**.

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
| Q3 | Lilly Q3 2025 results (8-K Ex. 99.1) | T2 | 2025-10-30 | Earnings release | COMPANY | `financial/2025-10-30_Lilly_Q3-2025-results_NOTES.md` | Revenue $17,600.8M (+54%); R&D $3,465.7M; FY25 guidance $63.0–63.5B; no AI spend disclosed |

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
| A14 | DiMasi et al., R&D cost estimates | T3 | *J. Health Econ.* 2016 | Elsevier | INDEPENDENT (peer-reviewed; funding of Tufts CSDD not checked) | — | Not retrieved |

---

## Supplementary (Part B) and Retrospective (Part C) Sources: referenced only

- **Part B (B2–B14)**: T3, not retrieved. See `research/perplexity-annotated-bibliography.pdf`. Note B6 (WIRED) is **Lilly-sponsored content**: COMPANY, never cite as journalism. Perplexity's "excluded for credibility" list (CEO Insider Q&A; aggregator claims of Lilly–OpenAI and Lilly–Insilico deals) stays excluded.
- **Part C (14 sources, published after 2026-01-12)**: **QUARANTINED: not for the case narrative.** Usable only for an epilogue or the optional teaching note, clearly labeled as hindsight. Includes the Q4 2025 results, the FY2025 10-K, the Feb 2026 "LillyPod" go-live coverage, and Rau's MedCity remarks.

## Not-a-source research products
- `research/perplexity-annotated-bibliography.pdf`: AI-generated (Perplexity). Its claims are leads; see `research/source-verification.md`.
