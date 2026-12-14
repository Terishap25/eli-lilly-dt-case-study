# Research Plan Coverage: Perplexity Bibliography vs. the 25 Prompts

**Prepared**: 2026-12-14
**Compares**: `research-plan.md` (25 prompts) against the Perplexity bibliography and
the source-level checks in `source-verification.md`.
**Purpose**: research only what is still missing.

Status key:
- **ADDRESSED**: answered by sources that were retrieved and checked.
- **ADDRESSED-UNCHECKED**: the bibliography answers it, but the key sources were not retrieved or checked.
- **PARTIAL**: some of the question is answered.
- **OPEN**: not answered.

**Summary** (counted from the table): ADDRESSED 12 · ADDRESSED-UNCHECKED 3 · PARTIAL 7 · OPEN 1 · REVISED (post-decision) 2 = 25 (updated 2026-12-14 after the follow-up investigation)

| Prompt | Question (short) | Status | Covered by | What remains |
|--------|------------------|--------|-----------|--------------|
| 1A-1 | Did Lilly and NVIDIA announce a co-innovation lab? Terms? | **ADDRESSED** | A5 (verified) | Lilly-vs-NVIDIA cost split undisclosed. Treat as a finding, not a search target |
| 1A-2 | JPM Jan 2026 announcements | **ADDRESSED** | A5; B1 (retrieved) | Ricks–Huang fireside (Jan 13) is post-decision by a day; see decision-log D17 |
| 1A-3 | Independent coverage of the lab, including outside analysts | **PARTIAL** | A19, A20, B14 (not retrieved) | **Student must supply A19 and A20 text**; no outside analyst voice found |
| 1B-1 | What TuneLab is; launch; who can use it | **ADDRESSED** | A1, A2, A16 (verified) | — |
| 1B-2 | How TuneLab protects data | **PARTIAL** | A1, A2, A16 | No technical documentation or security assessment. **Targeted search 1 below** |
| 1B-3 | Trade-press coverage, including criticism | **PARTIAL** | A16 (verified); A15, B4, B5 (unchecked) | STAT News (Sept 9, 2025) surfaced in a search but is not in the bibliography. No critical voice yet |
| 1C-1 | Supercomputer: date, hardware, ownership, uses | **ADDRESSED** | A3 (excerpts), A10, A11 | Cost undisclosed (a finding) |
| 1D-1 | Ricks's public AI statements | **ADDRESSED** (window revised) | A10, A11, A5; A8, A9 unchecked | Window should end 2026-01-12 (E08). Ricks's JPM presentation transcript not found |
| 2A-1 | Ricks's exact title | **ADDRESSED** | A12, A5, Q3 | — |
| 2A-2 | Ricks's career and education | **PARTIAL** | A12 (tenure, roles); A11 ("started my career at IBM") | Education and an independent profile. **Targeted search 2** |
| 2A-3 | Full interviews with Ricks on AI | **ADDRESSED** | A10 (partial machine transcript), A11 (full); A8, A9 unchecked | Audio check of any quote used |
| 2B-1 | Rau's title and background | **ADDRESSED** | A12 (verified) | — |
| 2B-2 | Rau on AI strategy | **ADDRESSED-UNCHECKED** | A7 (timed out), A3 excerpt, B2/A20 (unchecked); B6 is Lilly-sponsored | **Student to save A7** from a browser |
| 3A-1 | Revenue, R&D, capex FY2024/2025 | **REVISED** | A12 FY2024 (verified); Q3 2025 (verified) | FY2025 10-K is post-decision; use FY2024 + Q3 2025. Capex and acquired IPR&D still unverified |
| 3A-2 | Q4 2025 earnings call | **REVISED** → use Q3 2025 call | — | The Q4 call (Feb 4, 2026) is post-decision. **Targeted search 3**: the Q3 2025 call (Oct 30, 2025) |
| 3B-1 | Disclosed AI spending | **ADDRESSED** | A5, A1, A3, Q3 | Finding: only the lab "up to $1B" ceiling is disclosed |
| 4A-1 | Clinical track record of AI-discovered drugs | **ADDRESSED** | A22 (verified); A21 unchecked | — |
| 4A-2 | Independent scientific criticism | **ADDRESSED** | A24 (verified; INTERESTED); A21 unchecked; Ricks's own caveats (A10, A11) | A disinterested academic critic would strengthen this (optional) |
| 4B-1 | Risks of dependence on NVIDIA | **PARTIAL** | F01, F02 (follow-up 2026-12-14; general, not Lilly-specific) | Lilly's own terms and switching costs undisclosed |
| 4B-2 | Lilly's other AI partnerships | **ADDRESSED-UNCHECKED** | B7 Isomorphic, B10 Creyon, B13 a16z | Retrieve B7 if build-vs-buy features in the case |
| 4C-1 | Pharma data-sharing for AI, e.g. MELLODDY | **ADDRESSED** | A23 (verified) | — |
| 4C-2 | Competitors' AI strategies | **PARTIAL** | A18, B8, B9 (unchecked) | F10, F11 add Sanofi (CEO statements). Novo Nordisk, Pfizer, Roche, AstraZeneca still missing (Supplement) |
| 4D-1 | Named analysts on Lilly's AI strategy | **OPEN** | Follow-up 2026-12-14 found none before the cutoff | Kogod library (Capital IQ, Bloomberg); Q3 2025 call Q&A |
| 5-1 | Market size for AI in drug discovery | **ADDRESSED-UNCHECKED** → effectively OPEN | Not in bibliography | **Targeted search 7** (Supplement) |
| 5-2 | Glossary: foundation model, federated learning, etc. | **PARTIAL** | A13 (context of use), A23 (federated learning), B12 (AI factory) | FL privacy-attack literature now found (F03–F05); vendor-neutral FL explainer still needed |

---

## Targeted Perplexity searches still needed (7)

> **Update 2026-12-14:** Claude ran its own searches for 1 (FL privacy), 4 (NVIDIA dependency), 5 (competitors) and 6 (analysts). Results: `research/followup-sources-2026-12-14.md`. Search 1 has candidate sources; 4 has general but not Lilly-specific evidence; 5 is thin (Sanofi only); 6 found nothing before the cutoff. Searches 2, 3 and 7 were not attempted.

Worded as open questions, as in the original plan. **Do not repeat searches already covered above.**

1. **FL privacy (G11)**: "What peer-reviewed research or security analyses describe privacy risks of federated learning in drug discovery, such as membership inference, gradient inversion, or model extraction through repeated queries? Has any independent security assessment of Lilly's TuneLab or Rhino Federated Computing been published before January 12, 2026? If none, say so."
2. **Ricks's background (G04)**: "What is David A. Ricks's education and career before Eli Lilly (including any role at IBM), according to Lilly's official biography and at least one independent profile published before January 2026? Give URLs and dates."
3. **Q3 2025 call (G07)**: "Find a transcript of Eli Lilly's Q3 2025 earnings call (October 30, 2025). Did any executive discuss AI, TuneLab, NVIDIA, or the supercomputer? Quote the passages with speaker names. If AI was not discussed, say so."
4. **NVIDIA dependency (G10)**: "Before January 12, 2026, what did analysts, journalists, or academics say about the risks of pharmaceutical companies depending on NVIDIA's hardware and software stack (DGX, BioNeMo, Clara, FLARE)? Named sources and dates only."
5. **Competitors (G12)**: "As of December 2025, what AI drug-discovery strategies had Novo Nordisk, Pfizer, Roche/Genentech and AstraZeneca announced (owned compute, partnerships, platforms)? A primary source for each, with dates."
6. **Analysts (G15)**: "Between September 2025 and January 12, 2026, what did named equity or industry analysts say about Eli Lilly's AI strategy, TuneLab, or the NVIDIA supercomputer? Person, firm, date, publication, URL."
7. **Market size (G13)**: "Give at least three estimates of the AI-in-drug-discovery market size from different named research firms published in 2024–2025, with methodology notes, and explain why they differ."

## Manual retrievals the student needs to do (blocked for Claude)
| Item | Why manual | How |
|------|-----------|-----|
| A19 Reuters (Jan 12, 2026) | 401 paywall; Claude's fallback attempt was refused by its permission system | Open in a browser (AU library if needed); paste the text or save it as PDF into `sources/_restricted/` |
| A20 Fierce Biotech (Jan 12, 2026) | 403 | Same |
| A7 McKinsey Rau interview | Connection timed out | Save the page as PDF into `sources/_restricted/`; note any "edited" disclaimer |
| A12 10-K full PDF; Q3 2025 PDF | SEC requires a declared contact email for automated requests | Download in a browser to `sources/financial/` (both are public filings, fine to commit) |
| Lilly IR copies of A1, A3, A5 | investor.lilly.com blocks automated requests | Save each as PDF to `sources/news/`; this also resolves E04 |
