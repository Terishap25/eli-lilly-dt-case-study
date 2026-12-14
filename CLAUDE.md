@AGENTS.md

## Claude Code Specifics

The canonical behavioral guidance above comes from `AGENTS.md` (shared across all AI tools). This section covers what's specific to Claude Code.

### Slash Commands

Every workflow action in AGENTS.md is available as a `/slash-command` — the skill definitions live in `.claude/skills/`. Prefer running the skill over improvising the procedure:

`/scout-case` · `/setup-case` · `/add-sources` · `/assess-sources` · `/coach-case` · `/write-document` · `/check-status` · `/verify-all` · `/verify-consistency` · `/verify-quotes` · `/verify-sources` · `/verify-links` · `/validate-financials` · `/assess-bias` · `/verify-cross-document` · `/add-disclaimers` · `/export-pdf` · `/git-update`

Maintainer-only (template development): `/release-kit` · `/run-eval`

### Between-Document Gates

After completing each document, automatically run a quick consistency check across existing documents, report the current verification-debt count, and flag critical issues before proceeding to the next document.

### Repository Purpose

This is the **template repository**. Individual case study projects are created from it via GitHub's "Use this template" feature. When working in the template itself (rather than a case project), you are doing template development — check `PROJECT_CONTEXT.md` for status.

## ITEC-617 Assignment Compliance (this case project)

This repository is a student case project for ITEC-617 (American University, Kogod), not template development. **The professor's assignment PDF (updated 12/12/2026) governs wherever it conflicts with the starter kit.** The PDF is kept unchanged in `assignment/` and is git-ignored, because redistribution is not authorized.

- **At the start and at the end of every major milestone, consult `assignment/assignment-compliance.md`.** At the start: confirm the step is required and in the PDF's order. At the end: update the status and evidence of every affected requirement before committing.
- Kit safeguards the PDF does not require (checklist §D) are quality practice, **not blockers**. Do not create blockers the PDF does not support.
- The student performs or approves the items marked "Approval: Yes": reading READING_A_CASE.md, choosing the Main Case opening, the Verification Pledge, Canvas file names, making the repository public, and their own reflection. **Never sign or complete a personal attestation on the student's behalf.**
- Every `ai-usage-log.md` session entry records: date, time and timezone; objectives; tools; key prompts; major actions; useful outputs; corrections; verification activities; next steps. Take times from the session itself, never from git commit times.
