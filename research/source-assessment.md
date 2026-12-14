# Source Assessment

Quality assessment of the source corpus, with the go/no-go gate that decides whether
drafting may begin. The formal assessment is produced by `/assess-sources`; this file
records each assessment's outcome and the author's decision on it.

**Last updated**: 2026-12-13

## Current status: NOT RUN

**Sources examined: 0.** `sources/` holds only the empty `Source_Registry.md`,
`Source_Links.md`, and `.gitkeep` placeholders. With nothing to assess, there is no
GREEN, YELLOW, or RED verdict. Drafting is **blocked** until an assessment runs.

---

## What the assignment requires (§2.2, §3.2.2)

| Category (assignment §2.2) | Minimum aim | Registered | Notes |
|----------------------------|-------------|-----------|-------|
| Executive interviews (talks, podcasts, keynotes) | 2+ | 0 | Must include the protagonist's own voice; a Rau source as well if he stays in the case |
| Financial data (earnings, SEC filings, investor materials) | 2+ | 0 | The 10-K, plus the earnings call nearest 2026-01-12 |
| News coverage (WSJ, FT, Bloomberg, Reuters, trade press) | 2+ | 0 | At least one INDEPENDENT source on each initiative component |
| Industry/analyst reports (McKinsey, BCG, Gartner, associations) | 1+ | 0 | AI-in-drug-discovery market context for the Supplement |
| **Total substantive, cited** | **≥ 6** (§3.2.2) | **0** | |

## Assessment criteria to apply (when sources exist)

For each source, record in `sources/Source_Registry.md`:
1. **Tier**: T1 full text in repo / T2 partial / T3 referenced only
2. **Independence**: INDEPENDENT / INTERESTED / COMPANY / UNKNOWN, naming the specific
   interest. NVIDIA material about Lilly counts as **INTERESTED** (vendor and partner),
   not independent.
3. **Processing**: VERBATIM / EDITED / ASR / EXTRACTED. This governs whether the source
   can support direct quotation (see the AGENTS.md quoting rules).
4. **Date**, and whether it comes before or after the 2026-01-12 decision point. A
   source from after the decision point may describe outcomes the protagonist could not
   have known.

Balance check: the case must not rest only on Lilly and NVIDIA announcements. The
"scientific reliability" and "partner dependency" tensions need at least one source
without a stake in the initiative succeeding.

---

## Assessment history

| Date | Run by | Sources examined | Verdict | Author decision | Notes |
|------|--------|------------------|---------|-----------------|-------|
| 2026-12-13 | Claude Code (setup) | 0 | NOT RUN | — | No sources yet |
