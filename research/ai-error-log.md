# AI Error Log

Errors produced by AI tools (ChatGPT, Claude, Perplexity, or others) that were caught,
with how each was caught and what was done about it. This is primary evidence for the
**Quality Verification** and **Reflection & Learning** sections of the two-page report.
Per `AGENTS.md`, these are material worth naming, not mistakes to hide.

**Last updated**: 2026-12-13
**Entries**: 1

## Status as of 2026-12-13

**No company-specific AI claim has been checked yet**, so there are no entries about the
case content. One process error, E01, was caught in Claude's own logging. An empty
section of this log means nothing has been examined there, not that the AI output is
clean. The ChatGPT planning output (see `ai-usage-log.md`) has not been compared against any
source. Its claims sit in `verification-matrix.md` as UNVERIFIED.

Excluded from this log: **disagreements between the starter kit and the assignment**
(the Teaching Note requirement and the default word counts). Those are differences
between documents, not AI errors, so they are recorded in `decision-log.md` D05–D07.

---

## Error types

| Type | Description |
|------|-------------|
| FABRICATION | A quote, number, name, date, or source that does not exist |
| MISATTRIBUTION | A real statement or fact assigned to the wrong person, date, or source |
| DISTORTION | A real fact reshaped: overstated, merged, made neater than the sources support |
| OUTDATED | True once; no longer true as of the case date |
| SPLICE | Separate statements joined inside one set of quotation marks |
| UNSUPPORTED | Plausible, but no source found after a real search (it may be wrong) |
| PROCESS | The AI said it checked something it did not, or reported a check as passed when it could not run |

## How caught

SOURCE-CHECK (compared against a source file) · CROSS-AI (another tool disagreed) ·
STUDENT-KNOWLEDGE · VERIFY-SKILL (a `/verify-*` run) · INDEPENDENT-VERIFIER (a fresh session or another person)

---

## Log

| ID | Date found | Tool that erred | Where (file or prompt) | Error type | What the AI said | What the source says (ID + locator) | How caught | Correction made | Matrix ID |
|----|-----------|-----------------|------------------------|-----------|------------------|-------------------------------------|-----------|-----------------|-----------|
| E01 | 2026-12-13 | Claude Code (Opus 5.5) | `ai-usage-log.md`, milestone 2 entry | FABRICATION (a count stated from memory) | "22 Perplexity prompts" | `research/research-plan.md` contains 25 prompts (`grep -c '^> **Prompt '`) | SOURCE-CHECK (Claude recounted before committing) | Corrected to 25 before commit | — |
