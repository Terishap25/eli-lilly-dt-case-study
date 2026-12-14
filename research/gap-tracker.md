# Gap Tracker

Evidence the case needs but does not yet have. Each gap names the claim(s) it would
settle, the source type that would close it, and its priority. Close a gap only when a
source is **registered** in `sources/`. Knowing that a source exists does not close it.

**Last updated**: 2026-12-14 (after source-level verification)
**Gaps**: 20 · Open 7 · Partly closed 8 · Closed 5 (computed from the table)

Priority: **P1** blocks drafting · **P2** needed for the Main Case to meet the rubric ·
**P3** needed for the Supplement or for depth

---

| ID | Gap | Pri | Settles | Candidate source types (where to look) | Status | Notes |
|----|-----|-----|---------|----------------------------------------|--------|-------|
| G01 | Primary announcement of the Lilly–NVIDIA co-innovation lab: date, name, terms | P1 | C09, C10, C11, C12 | Lilly investor/news releases; NVIDIA newsroom; coverage from J.P. Morgan Healthcare Conference week, Jan 2026 | Closed | A5 retrieved (NVIDIA copy). Lilly IR copy still worth saving (E04) |
| G02 | Primary description of TuneLab: launch date, who can use it, how it works | P1 | C06, C07 | Lilly release; TuneLab site or technical documentation; trade press (STAT, Endpoints, FierceBiotech) | Partly closed | A1, A2, A16 retrieved. Mechanism corroborated; security evidence absent (moves to G11) |
| G03 | Primary description of the AI computing infrastructure: scale, hardware, date, ownership | P1 | C08 | Lilly and NVIDIA releases; independent tech or business press | Closed | A3 excerpts plus A10/A11. Save the PR Newswire PDF to make it T1 |
| G04 | Ricks' title on the decision date, plus his background | P1 | C02, C03 | 2026 proxy statement (DEF 14A); 10-K; Lilly leadership page; independent profile | Partly closed | Title verified (A12). Education and independent profile still open: targeted search 2 |
| G05 | Protagonist's own words on AI strategy, verbatim, dated near 2026-01-12 | P1 | Protagonist voice; C12 | J.P. Morgan Healthcare Conference presentation transcript; Q4 2025 earnings call transcript; interviews and podcasts | Closed (with caveats) | A11 full publisher transcript; A10 partial ASR; A5 statement. No audio check yet |
| G06 | Rau's title, plus a source linking him to the initiative | P2 | C04, C05 | Lilly leadership page; conference talks; interviews | Partly closed | Title verified (A12). A7 not retrieved; Thomas Fuchs (chief AI officer) surfaced in A3 **2026-12-14:** Fuchs added as technical stakeholder (D22): title verified (A3), appointment Oct 2024 (A26), pre-decision interview A25 (EDITED). Rau's own voice still missing (VD11; A7 timed out twice). |
| G07 | Lilly financial base: R&D spend, capex, revenue trajectory (FY2024, FY2025) | P2 | Quantitative base; capital-investment tension | 10-K (SEC EDGAR); Q4 2025 earnings release and deck | Partly closed | FY2024 and Q3 2025 figures verified; capex and acquired IPR&D open; T1 PDF needed |
| G08 | Investment figures for the AI initiatives specifically | P2 | C11; capital tension | Primary announcements; earnings call remarks; filings | Closed as a finding | Only the lab "up to $1B" ceiling is disclosed; supercomputer cost undisclosed (A3, Q3) |
| G09 | Independent or skeptical evidence on how reliable AI drug discovery is scientifically | P2 | C13 (reliability) | Peer-reviewed reviews; analyst reports; independent journalism on AI-discovered drugs in clinical trials | Closed | A22, A24 (both INTERESTED, noted), A13; Ricks's own caveats (A10, A11) |
| G10 | Evidence on dependency on NVIDIA as a technology partner | P2 | C13 (partner dependency) | Analyst commentary; reporting on GPU supply and pricing; Lilly's other compute and AI partners | Partly closed | General, independent evidence found: F01 (French competition authority on CUDA dependence, 2024), F02 (GPU portability study). Nothing measures Lilly's own switching costs or the lab's contract terms. See `research/followup-sources-2026-12-14.md` **2026-12-14:** F01/F02 registered; F02 also shows portability improving. Lilly-specific switching cost undocumented: boundary recorded in `evidence-boundaries.md` §3 (VD06). |
| G11 | Evidence on proprietary data protection and data-sharing concerns | P2 | C13 (data protection); C07 | TuneLab documentation; industry commentary on federated models in pharma | Partly closed | Attack literature found: F03 (privacy in federated drug discovery), F04 (membership inference on drug-discovery models; AstraZeneca authors), F05 (gradient leakage). No TuneLab security assessment exists in what was found; C07 security stays unverified **2026-12-14:** F03–F05 registered with full texts; general vs. TuneLab boundary recorded in `evidence-boundaries.md` §2 (VD05). |
| G12 | Competitive landscape: other pharma and techbio AI strategies | P2 | C13 (competitive advantage); Supplement §2 | Company releases from peer pharmas; industry reports; trade press | Partly closed | Thin: Sanofi only, through its CEO's statements (F10 Semafor 2025, F11 Fortune 2024). Roche, AstraZeneca and Novartis: only company or consulting material found, not added **2026-12-14:** A25 adds Lilly's own governance and culture claims (AI registry, build-vs-buy). Competitors beyond Sanofi still absent; broad discovery stopped (D25). |
| G13 | Market size and trends for AI in drug discovery | P3 | Supplement §1 | McKinsey, BCG, or Deloitte reports; industry associations; reputable market research | Open | Targeted search 7 (Supplement) |
| G14 | Technology concepts and glossary terms (foundation models, federated learning, AI factory or GPU cluster) | P3 | Supplement §3–4 | Vendor-neutral technical explainers; academic sources | Partly closed | A13 (context of use), A23 (federated learning); vendor-neutral explainers still needed |
| G15 | Analyst or industry-observer perspective on the Lilly strategy specifically | P2 | Rubric "multiple perspectives" (§2.3.1(5)) | Sell-side notes as quoted in press; industry analysts; academic commentators | Open | Follow-up search 2026-12-14 found no usable pre-cutoff analyst assessment; the one analyst quote found is post-cutoff. Route: Kogod databases (Capital IQ, Bloomberg) or Q3 2025 call Q&A **2026-12-14:** Recorded as a **research limitation** (`evidence-boundaries.md` §4; VD07). Only a student library search can close it. |
| G16 | Saved transcript of the ChatGPT planning session | P3 | Provenance of BRIEF-origin claims; AI usage log | Student's ChatGPT history (export or paste) | Open | ChatGPT review and planning transcripts not in repo |

| G17 | Reuters (A19) and Fierce Biotech (A20) text on the lab | P1 | C11 ("up to" vs. "more than" $1B; location and timing conflicts) | Student retrieves in a browser (Claude's attempt was refused by its permission system) | Open | Needed before the Main Case uses the conflict |
| G18 | T1 financial PDF (10-K FY2024 and/or Q3 2025) | P1 | Kit minimum-viable gate | Browser download from SEC or Lilly IR | Open | Figures already verified; this is about the file **2026-12-14:** Second automated route checked: annualreports.com 404; Lilly IR 403; SEC requires a contact email. Student action only (VD03). |
| G19 | Lilly IR copies of A1, A3, A5 | P2 | E04 ("volume" vs. "volumes"); A3 to T1 | Save as PDF from investor.lilly.com | Open | |
| G20 | Voice of a TuneLab member biotech, or another outside view on TuneLab | P2 | Customer perspective; C07 | A16 names insitro, Circle, Firefly, Superluminal; look for their statements | Open | |

---

## Recommended research order

1. **G01, G02, G03**: confirm the three initiative components exist as described,
   with dated primary announcements. If one fails, the case scope changes.
2. **G04, G05**: confirm the protagonist and get his voice. If his voice is thin, the
   protagonist choice should be revisited before anything else is built on it.
3. **G07, G09**: the quantitative base, and the independent counterweight.
4. Everything else, as drafting reveals need.
