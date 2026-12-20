# Source Assessment

Quality assessment of the source corpus, with the go/no-go gate that decides whether
drafting may begin. Produced with the `/assess-sources` procedure. **The verdict is a
recommendation; whether drafting begins is the student's decision (decision-log D14).**

**Last updated**: 2026-12-14 (follow-up registration)
**Assessor**: Claude Code (Opus 5.5). It did not write the bibliography, but it did
retrieve, register, and score the sources below. Treat this as one reader's assessment.

---

## Source Assessment Report

Generated: 2026-12-14
Case: Eli Lilly and Company — AI-enabled drug discovery, TuneLab, AI computing infrastructure, and the Lilly–NVIDIA co-innovation lab

## Recommendation: **YELLOW: proceed with caution, after three specific fixes**

The base is strong on **the decision document, the protagonist's own reasoning, and
independent evidence about the field**. It is weak on **independent evidence about
Lilly itself**. Three gaps should close before drafting the Main Case, and the student
can close all three in about an hour in a browser:

1. **A19 (Reuters) and A20 (Fierce Biotech)**. These are needed to establish the
   "up to" versus "more than" $1 billion conflict, which the case is likely to teach.
   It currently rests on Perplexity's account alone.
2. **A T1 financial PDF**: the FY2024 10-K and/or Q3 2025 results, saved in a browser.
   The figures are already verified; this meets the kit's minimum-viable rule.
3. **A7 (McKinsey, Rau)** or another pre-decision Rau interview. The supporting
   executive's voice currently comes only from short press-release quotes.

What may proceed **now**, if the student approves: the Additional Sources document.
It is an evidence file, and the gaps can be marked inside it.

---

## Update 2026-12-14 (follow-up sources registered): **YELLOW retained (provisional, student decision)**

The student registered F01–F11 and approved retaining YELLOW until the remaining evidence
is reviewed. Claude also added A25 (Fuchs interview) and A26 (Fuchs appointment) while
resolving the executive-interview requirement, and A14 moved to T2 (abstract).

**Independence, recomputed by script** (labels as recorded in the registry):

```
Retrieved and checked (T1+T2): 28   INDEPENDENT 12 → independent_share = 0.43 → no cap
Lilly-specific subset:          11   INDEPENDENT  2 → independent_share = 0.18 → would cap at RED
  (A16 BioPharma Dive and A26 pharmaphorum: both independent outlets relaying Lilly's own facts)
```

**Why YELLOW still fits, although the overall share now clears the cap:**
- Every new independent source is about the **field** (regulation, GPU portability, privacy attacks, R&D cost, a competitor). None evaluates Lilly.
- For claims **about Lilly**, the effective independent share is 0.18, and even those two relay Lilly's statements.
- The kit applies the cap to the corpus, so it does not bind formally. But the substance of the rule holds: **outcome, effectiveness, security and market-position claims about Lilly remain blocked.** The reasoning narrative (what Lilly said, announced and weighed) may proceed.
- Lilly and its partners now supply 10 of 28 checked sources (36%), down from 64%. The bias flag is eased for the field-level evidence, not for Lilly-level evidence.

**Dimension scores after the update:**

| Dimension | Before | Now | Change |
|---|---|---|---|
| Depth | 3 | 3 | + Fuchs pre-decision interview (A25, EDITED). Rau still press-release quotes only (A7 unretrieved) |
| Breadth | 3 | 3 | + regulator, academic, a competitor. Still missing: analysts (documented limitation), TuneLab customers, a critic of Lilly |
| Reliability | 3 | 3 | Affiliations now read from sources (one correction, E12). A19/A20 conflict and E04 still open |
| Completeness | 3 | 3 | Supplement 2 → 3: cost comparison, privacy and NVIDIA evidence. Main Case unchanged |
| **Overall** | **3 YELLOW** | **3 YELLOW** | Retained by the student as provisional |

**Minimum viable source gate, re-checked:**

| Requirement | Met? | Change |
|---|---|---|
| T1 protagonist-voice source | NO in git; YES locally | Unchanged (A11 local) |
| **T1 financial source** | **NO** | Unchanged. investor.lilly.com refuses automated fetches (403) and SEC requires a declared contact email, which Claude will not send. ~~Blocking under the kit rule~~ **Not blocking (D29, compliance milestone):** the assignment requires credible financial data, which C16 and C22 meet, traceable to the original filings. The safeguard is kept: only filing-traced figures may be used |
| 2+ news/industry sources | YES | Strengthened |

---

## Source Tier Breakdown (26 core entries; Parts B and C excluded)

| Tier | Count | Sources |
|------|-------|---------|
| T1 — full text in repo | 7 | A1, A5, A13, A22, A23, A24, B1 |
| T2 — partial / excerpts in repo | 7 | A2, A3, A10, A11, A12, A16, Q3 |
| T3 — referenced only | 12 | A4, A6, A7, A8, A9, A14, A15, A17, A18, A19, A20, A21 |
| **Total** | **26** | **14 retrieved and checked** |

## Source Type Distribution

| Type | Count | T1 | T2 | T3 |
|------|-------|----|----|----|
| Interviews / transcripts | 5 | 0 | 2 (A10, A11) | 3 (A7, A8, A9) |
| Financial / filings | 2 | 0 | 2 (A12, Q3) | 0 |
| Company and partner releases or blogs | 7 | 3 (A1, A5, B1) | 2 (A2, A3) | 2 (A4, A6) |
| Independent journalism | 7 | 0 | 1 (A16) | 6 (A15, A17–A21) |
| Regulatory / peer-reviewed research | 5 | 4 (A13, A22, A23, A24) | 0 | 1 (A14) |

## Source Integrity Check

| Source | Tier | Independence | Specific interest | Processing |
|--------|------|--------------|-------------------|------------|
| A1 TuneLab release | T1 | COMPANY | Lilly promoting its own platform | VERBATIM (syndicated copy) |
| A5 Lab release | T1 | COMPANY + INTERESTED | Joint Lilly/NVIDIA; NVIDIA is the seller | VERBATIM (NVIDIA copy; Lilly copy unread, see E04) |
| B1 BioNeMo release | T1 | INTERESTED | NVIDIA marketing its platform | VERBATIM |
| A13 FDA guidance | T1 | INDEPENDENT | Regulator | VERBATIM (PDF) |
| A22 Jayatunga | T1 | INTERESTED | BCG authors; BCG sells AI advisory | EXTRACTED (PDF) |
| A23 MELLODDY | T1 | INDEPENDENT of Lilly | Consortium advocates federated learning, but Lilly is not a member | VERBATIM |
| A24 Jacobson | T1 | INTERESTED | Author at Powerhouse Biology, aligned with her recommendation | VERBATIM |
| A2 Rhino blog | T2 | INTERESTED | TuneLab's paid vendor | VERBATIM |
| A3 Supercomputer release | T2 | COMPANY | Lilly | VERBATIM excerpts only |
| A10 Cheeky Pint | T2 | COMPANY | CEO speaking | ⚠ **ASR**, unofficial, partial |
| A11 T. Rowe Price | T2 | COMPANY (INTERESTED venue) | CEO speaking to an asset manager | ⚠ Publisher transcript, method undisclosed; not checked against audio |
| A12 10-K FY2024 | T2 | COMPANY | Audited; legally required | VERBATIM excerpts + XBRL |
| A16 BioPharma Dive | T2 | INDEPENDENT outlet | **Facts sourced from Lilly** | VERBATIM |
| Q3 2025 results | T2 | COMPANY | Lilly | VERBATIM excerpts + exact tables |

⚠ **A10 is an uncorrected ASR transcript** and **A11's transcription method is undisclosed**. Both are the protagonist's main voice. Quotations from them must not be presented as verbatim until checked against the audio. Use indirect speech, or the bracket convention with a stated note.

## Independence ratio and cap

```
All registered (26):          INDEPENDENT 10  → independent_share = 0.38  → no cap
Retrieved and checked (14):   INDEPENDENT  3  → independent_share = 0.21  → cap: YELLOW
  (A13 FDA; A16 BioPharma Dive, Lilly-sourced; A23 MELLODDY)
```

**The stricter figure is applied.** Seven of the ten "independent" sources are
unretrieved T3 entries, and a source that has not been read cannot count as a check. The
cap is therefore **YELLOW**: the *reasoning narrative* (what Lilly and Ricks said,
announced, and weighed) may proceed; claims about **outcomes, effectiveness, security,
or market position** remain blocked until supported by independent sources.

Second-order caution: even the independent journalism repeats Lilly's own figures
(A15, A16). For facts about Lilly the real independent share is lower than 0.21. The
genuinely independent evidence is about the **field** (FDA, MELLODDY), not about Lilly.

## Dimension Scores

| Dimension | Score | Gate | Why |
|-----------|-------|------|-----|
| **Depth** | 3 | YELLOW | Ricks in his own words in two long-form interviews and the decision-date release, and his caveats are rich. But both transcripts carry processing caveats, there is no first-person account of an internal decision, and Rau's voice is limited to press-release quotes |
| **Breadth** | 3 | YELLOW | Six source types, including a regulator and peer-reviewed research. Missing: analyst perspective, competitor strategies, the voice of a TuneLab member biotech, and an independent critic of Lilly specifically |
| **Reliability** | 3 | YELLOW | Key facts verified against originals. Seven defects found in the AI bibliography. The central financial conflict is unverified (A19, A20). Two quotation sources are transcript-quality only. Downgraded one point under the kit rule for EDITED/ASR quote sources |
| **Completeness** | 3 | YELLOW | Additional Sources: 4 (enough for an evidence file with marked gaps). Main Case: 3 (decision, protagonist and tensions present; analyst perspective missing). Supplement: 2 (no market size; competitor landscape thin) |
| **Overall** | **3** | **YELLOW** | Capped at YELLOW by independence in any case |

## Minimum Viable Source Gate

| Requirement | Met? | Detail |
|-------------|------|--------|
| 1+ T1 source with the protagonist's voice (interview/podcast/keynote) | **NO in git; YES locally** | A11's full transcript is held locally (copyright) and committed as excerpts. A5 has a T1 Ricks quote, but it is a prepared statement, not an interview |
| 1+ T1 financial source | **NO** | 10-K and Q3 figures verified (T2). **Fix: save the PDFs in a browser** |
| 2+ news/industry sources from different publications | YES | A16 BioPharma Dive; A13 FDA; A22, A23, A24 journals |

The financial gap is **blocking under the kit's rule** until the PDFs are saved. It is
fast to fix, and the figures are already verified.

## Early bias detection

- Of the 14 retrieved sources, **9 come from Lilly or its vendors and partners (64%)**: COMPANY (A1, A3, A10, A11, A12, Q3), A5 (joint with NVIDIA), A2 (Rhino), and B1 (NVIDIA). That is above 50%: **bias risk flagged**.
- Missing perspectives: **TuneLab member biotechs (customers)**; **equity analysts**; **competitors**; **a critic of Lilly's own strategy**; employees. The regulator is present (A13).

## Gaps and recommended fixes

| Dimension below 4 | What would raise it | Search / action |
|-------------------|---------------------|-----------------|
| Reliability | A19 and A20 text; Lilly IR copies of A1, A3, A5; audio check of any Ricks quote used | Manual browser retrieval (see `research-plan-coverage.md`) |
| Depth | A7 (Rau, McKinsey); Ricks's JPM 2026 remarks if any pre-decision transcript exists | Manual A7; targeted search 2 |
| Breadth | Analyst view (G15); TuneLab member view (insitro/Circle statements in A16 are a start); competitor strategies (G12) | Targeted searches 5 and 6; Kogod library databases |
| Completeness (Supplement) | Market-size range (G13); FL privacy literature (G11) | Targeted searches 1 and 7 |

---

## Assessment history

| Date | Run by | Sources examined | Verdict | Author decision | Notes |
|------|--------|------------------|---------|-----------------|-------|
| 2026-12-13 | Claude Code (setup) | 0 | NOT RUN | — | No sources yet |
| 2026-12-14 | Claude Code | 14 retrieved and checked (26 registered) | **YELLOW** (independence cap 0.21; dimensions 3/3/3/3) | Retained as provisional (student, 2026-12-14) | Three fixes recommended before the Main Case |
| 2026-12-14 (compliance) | Claude Code | 32 retrieved and checked (45 registered) | **YELLOW** unchanged | Student: financial gate is not a blocker (D29); analyst and market-size evidence added (D33) | Assessed against the assignment PDF, not kit defaults |
| 2026-12-14 (follow-up) | Claude Code | 28 retrieved and checked (39 registered) | **YELLOW** (overall share 0.43, no cap; Lilly-specific share 0.18; dimensions 3/3/3/3) | **Student: retain YELLOW provisionally; Additional Sources approved** | T1 financial source and A19/A20 still open |
