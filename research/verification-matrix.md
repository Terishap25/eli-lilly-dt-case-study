# Verification Matrix

Every company-specific claim the case may rely on, with **what kind of claim it is** and
**whether it has been verified** recorded as separate, independent fields.

- **Classification** answers *what would it take to check this?* It does not change
  when evidence arrives.
- **Verification status** answers *has it been checked, and what did the check find?*
  It changes as research proceeds.

A claim can be well classified and completely unverified. A claim that a source
contradicts keeps its classification. Do not merge the two columns.

**Last updated**: 2026-12-13 (setup; no research performed yet)
**Summary**: 14 claims · 0 VERIFIED · 0 PARTIAL · 0 CONTRADICTED · 14 UNVERIFIED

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
| CONTRADICTED | A source says otherwise. Keep the row and log the event in `ai-error-log.md` if an AI originated the claim. |
| REMOVED | Dropped from the case. Keep the row, with the reason. |

**Independence caveat.** A COMPANY source such as a Lilly or NVIDIA press release can
VERIFY that the company *announced* or *says* something. On its own it cannot VERIFY that
the thing works, or that it matters as much as the company says. For EXISTENCE and
MECHANISM claims, record which of these was verified.

---

## Matrix

| ID | Claim (as currently held) | Class | Origin | Status | Source needed | Source found (ID + locator) | Checked by / date | Notes |
|----|---------------------------|-------|--------|--------|---------------|-----------------------------|-------------------|-------|
| C01 | The company's legal name is "Eli Lilly and Company" | IDENTITY | BRIEF | UNVERIFIED | 10-K cover page (SEC EDGAR) | — | — | Low risk, but confirm it anyway; the cover page is quick to check |
| C02 | David A. Ricks was Lilly's Chair and Chief Executive Officer on 2026-01-12 | ROLE | BRIEF | UNVERIFIED | 2025 or 2026 proxy statement or 10-K executive officers list; dated press release | — | — | Confirm the exact title wording **as of the decision date**, not today |
| C03 | Ricks' background and credentials (career path, tenure as CEO) | BIO | — (not yet stated) | UNVERIFIED | Lilly leadership bio plus an independent profile | — | — | Required by assignment §2.3.1(1). No content held yet; do not draft from memory |
| C04 | Diogo Rau's title is (Executive Vice President and) Chief Information and Digital Officer | ROLE | BRIEF; CLAUDE-GK concurs | UNVERIFIED | Lilly leadership page; proxy; dated release naming him | — | — | Claude's agreement is not evidence. Confirm the exact title and the date he held it |
| C05 | Rau has operational responsibility for the AI initiative (TuneLab and/or computing infrastructure) | ATTRIBUTION | BRIEF | UNVERIFIED | A primary source naming Rau in connection with TuneLab or the infrastructure, ideally quoting him | — | — | If no source ties him to the initiative, rethink the supporting role |
| C06 | "TuneLab" is a Lilly AI/ML drug-discovery platform that offers Lilly-trained models to outside (biotech) companies | EXISTENCE | BRIEF; CLAUDE-GK (launch around Sept 2025) | UNVERIFIED | Lilly announcement of TuneLab plus independent trade-press coverage | — | — | The launch date and the description of who may use it are both unverified |
| C07 | TuneLab protects participants' proprietary data (CLAUDE-GK: by a federated-learning design) | MECHANISM | CLAUDE-GK | UNVERIFIED | TuneLab technical description; independent technical coverage | — | — | Central to the "proprietary data protection" tension. **High fabrication risk.** Do not describe the mechanism until it is sourced |
| C08 | Lilly has built large-scale AI computing infrastructure on NVIDIA hardware (CLAUDE-GK: a supercomputer or "AI factory" announced around Oct 2025) | EXISTENCE | BRIEF; CLAUDE-GK | UNVERIFIED | Lilly and/or NVIDIA announcement; independent coverage | — | — | Hardware type, scale, ownership, and date are all unverified. No figures recorded on purpose |
| C09 | A Lilly–NVIDIA "co-innovation laboratory" exists | EXISTENCE | BRIEF | UNVERIFIED | Joint announcement (Lilly IR or NVIDIA newsroom); independent coverage | — | — | Confirm the official name of the lab |
| C10 | The co-innovation lab was announced on or around 2026-01-12 | DATE | BRIEF; CLAUDE-GK (around J.P. Morgan Healthcare Conference week) | UNVERIFIED | Dated primary announcement | — | — | C12 depends on this |
| C11 | Co-innovation lab terms: investment amount, duration, location, staffing | QUANT | — (none recorded) | UNVERIFIED | Primary announcement; filings if material | — | — | **No figure is recorded on purpose.** Do not draft any number until it is sourced |
| C12 | 2026-01-12 is a defensible decision moment for the case | FRAMING | BRIEF | UNVERIFIED | C10 verified, plus evidence of an open choice facing Ricks at that point | — | — | Author's judgment, once evidence is in. Could move if the sources point to a different moment |
| C13 | The five tensions in the central question (scientific reliability, capital investment, data protection, competitive advantage, partner dependency) are each supported by sources | FRAMING | BRIEF | UNVERIFIED | At least one source per tension; at least one INDEPENDENT or skeptical voice on AI drug-discovery reliability | — | — | Risk: a tension that only the brief asserts. Track each in `gap-tracker.md` G09–G12 |
| C14 | Enough public information exists (assignment §1.4(4): at least 5–6 substantive sources; §3.2.2: at least 6 cited) | ELIGIBILITY | BRIEF | UNVERIFIED | Six or more registered, substantive sources across the four assignment categories | — | — | Settled by `/assess-sources`, not by expectation |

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
