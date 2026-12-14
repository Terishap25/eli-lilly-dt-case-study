# Independent verification brief (for a fresh session)

**Prepared**: 2026-12-14, by the drafting session (Claude Code, Opus 5.5), at the student's request.
**Purpose**: closes VD19, VD28 and VD30 only if run by a verifier that did **not** draft the documents (`AGENTS.md`, "Who Verifies"). The drafting session must not run it.
**Governing rule**: the professor's assignment PDF (updated 12/12/2026) governs; see `assignment/assignment-compliance.md`.

## 1. How to start

1. Close this session. Open a **new** Claude Code session in this repository, or give the repository to another person or agent.
2. Paste the prompt in §5.
3. Do not edit `case-study/` while it runs.

## 2. Frozen state (fingerprint to compare at start and end)

Word counts at the final-edit commit. `wc -w` is the raw count; "word tokens" counts tokens containing a letter or digit, which is the measure used against the assignment limits.

| File | `wc -w` | Word tokens |
|---|---|---|
| `case-study/Lilly_Additional_Sources.md` | 5,411 | 4,853 |
| `case-study/Lilly_Main_Case.md` | 2,922 | 2,909 |
| `case-study/Lilly_Technical_Supplement.md` | 1,513 | 1,480 |

If these numbers differ when the verifier starts, the documents changed after this brief: record the new numbers and verify what is on disk.

## 3. Scope

- **Documents**: Main Case (limit 1,500–3,000), Technical Supplement (500–1,500), Additional Sources (3,000–5,000). There is no Teaching Note (optional; not attempted).
- **Workflow**: run `/verify-all` (`.claude/skills/verify-all.md`) in full. Every sub-check must state how many units it examined; a check that could not run is reported **NOT RUN**.
- **Sources**: `sources/` (registry: `sources/Source_Registry.md`). Copyrighted full texts are in `sources/_restricted/`, which is **git-ignored and present only on this machine**. Read them there; do not copy them into tracked files.
- **Decision boundary**: nothing published after **January 12, 2026** may be used as evidence in the narrative.
- **Supporting records** (read, do not trust): `research/verification-matrix.md`, `verification-debt.yaml`, `research/ai-error-log.md`, `research/decision-log.md`.

## 4. Points that need particular attention

These come from the drafting session. They are weaknesses it knows about, not conclusions for the verifier to accept.

1. **Quotations**: every span in quotation marks must match its source. Special cases:
   - A10 is an uncorrected machine transcript (ASR); exact wording is required.
   - A25 is an EDITED transcript, so it must be paraphrased only; check that no A25 wording sits inside quotation marks.
   - The A22 (BCG) quotation fails automated matching only because the PDF text loses the "fi" ligature; check it by reading.
   - VD02: the Main Case now paraphrases Ricks's A5 statement. Additional Sources keeps NVIDIA's verbatim copy, with a note.
2. **Figures**:
   - 24.4% and 57.4% are author calculations; recompute them.
   - Check that the Q3 product figures match the release table.
   - Check that the cost-per-drug estimates are never merged into a range.
3. **Attribution and independence**: COMPANY or INTERESTED sources (Lilly, NVIDIA, Rhino, BCG authors, IQVIA, Jacobson, the Novo Nordisk Foundation) must not be presented as independent proof.
4. **Labelled interpretation**: Main Case §3 "Author's analysis", §4 "Author's interpretation" and the §6 classroom alternatives must not read as fact or as a recommendation. Check that Alternative C does not read as the intended answer.
5. **Statements of absence** (VD27), such as "no independent test" or "no public metric": scoped to public evidence?
6. **Supplement background** (VD29): the remaining uncited items are marked *(general background)*. Check that nothing else is uncited.
7. **Hindsight**: check for any claim that depends on post-boundary knowledge.
8. **Word limits**: confirm all three documents. The margins are small: the Supplement is about 20 words under its 1,500 limit.

## 5. Prompt for the fresh session

> You are an independent verifier. You did not write the documents in `case-study/`. Read `AGENTS.md`, `CLAUDE.md` and `research/independent-verification-brief.md`. Record the word counts of every file in `case-study/` and compare them with §2 of the brief. Then run `/verify-all` as specified in `.claude/skills/verify-all.md`, against the three documents and the `sources/` corpus, including `sources/_restricted/`. Do not edit any document. For every check, state how many units you examined; report any check that could not run as NOT RUN. Save the report as `research/verification-report-<date>.md`, with "Verifier: independent session (did not author the documents)" in the header. Re-check the word counts at the end, and declare the report void if they changed. Finally, list each finding as FACTUAL ERROR, ATTRIBUTION or QUOTE DEFECT, INTERPRETIVE CONCERN, or WRITING, so the author can triage them.

## 6. After the report

Fixes are a change round: a further pass by someone who did not make them must confirm each fix and check that nothing new was introduced. Only then may VD19, VD28 and VD30 be closed.
