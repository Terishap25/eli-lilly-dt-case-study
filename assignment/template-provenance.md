# Template provenance: file-by-file comparison

**Question (decision-log D11):** was this repository created from the course template named in the assignment (`RSilverAU/Agentic-AI-Case-Study-Development-Starter-Kit-Fall2026`), or from the upstream kit (`leifulstrup/Agentic-AI-Case-Study-Development-Starter-Kit`)?

**Status: CONFIRMED (2026-12-14).** After the student made the repository public, the GitHub API reported `template_repository: RSilverAU/Agentic-AI-Case-Study-Development-Starter-Kit-Fall2026`. GitHub's own record therefore shows the repository was generated from the course template, which agrees with the file-by-file comparison below. *(The earlier status, "strong evidence, not confirmed", applied while the repository was private.)*

## Earlier records

- **2026-12-13, reported:** the student said they verified the template (`ai-usage-log.md`, "Template verification"). No record of how, and no file-by-file comparison, was saved in the repository or in Claude Code's transcript of these sessions.
- **2026-12-13, observed by Claude:** the kit metadata (`case-config.yaml`, version 4.5.0) names the upstream kit. Claude noted that this does not prove the wrong template, because a course fork can carry upstream metadata unchanged.

## File-by-file comparison (Claude Code, 2026-12-14)

**Method:**
- Compared the file tree of this repository's **first commit** (`b1093f2`, 2026-12-13 23:31 -0500, before any case work) with the current default-branch trees of both public templates.
- The template trees came from the GitHub REST API (`/git/trees/HEAD?recursive=1`), unauthenticated, with no personal data sent.
- Files are compared by **git blob hash**, which is a hash of the file's content, so a match means byte-identical content.
- **Timing caveat:** the course template was last pushed **2026-12-12 19:41 UTC**, before `b1093f2`. Its current state is therefore the state a copy made on 2026-12-13 would have received, unless history was rewritten (not checked).

| Compared with | Files in ours | Files in template | Byte-identical | Same path, different content | Only in ours | Only in template |
|---|---|---|---|---|---|---|
| Course template (RSilverAU …-Fall2026) | 93 | 93 | **93** | 0 | 0 | 0 |
| Upstream kit (leifulstrup …) | 93 | 87 | **47** | 22 | 24 | 18 |

**Upstream differences, for the record:**

- Same path, different content: `.claude/skills/export-pdf.md`, `.claude/skills/release-kit.md`, `.claude/skills/run-eval.md`, `.claude/skills/setup-case.md`, `.claude/skills/verify-links.md`, `.claude/skills/write-document.md`, `.github/ISSUE_TEMPLATE/template-improvement.md`, `.github/workflows/release.yml`, `.github/workflows/validate-template.yml`, `.gitignore`, `AGENTS.md`, `CHANGELOG.md`, `CITATION.cff`, `PROJECT_CONTEXT.md`, `READING_A_CASE.md`, `README.md`, `STARTER_PROMPT.md`, `TEMPLATE_VERSION`, `VERIFICATION_PLEDGE.md`, `WORKFLOW.md`, `case-config.yaml`, `lessons_learned.md`.
- Only in ours: `.gitignore-private`, `QUICKSTART-CLAUDE-CODE.md`, `QUICKSTART-CLAUDE-COWORK.md`, `QUICKSTART-COPILOT.md`, `RELEASING.md`, `docs/images/use-this-template.png`, `evals/EVALS.md`, `evals/fixtures/jpm-llm-suite/CORPUS_MANIFEST.md`, `evals/fixtures/jpm-llm-suite/README.md`, `evals/fixtures/jpm-llm-suite/case-config.yaml`, `evals/fixtures/jpm-llm-suite/defect-set.yaml`, `evals/fixtures/jpm-llm-suite/probe-set.yaml`, `evals/fixtures/jpm-llm-suite/scripts/grounding_check.py`, `evals/fixtures/jpm-llm-suite/setup-answers.md`, `evals/test-log.md`, `log.md`, `scripts/bump-version.sh`, `scripts/lint.sh`, `scripts/release-notes.sh`, `scripts/release-preflight.sh`, `templates/FOLDER_TEMPLATE.md`, `templates/PROMPTS.md`, `templates/QA_WORKFLOW.md`, `templates/RETROSPECTIVE.md`.
- Only in upstream: `maintainer/.gitignore-private`, `maintainer/README.md`, `maintainer/RELEASING.md`, `maintainer/evals/EVALS.md`, `maintainer/evals/fixtures/jpm-llm-suite/CORPUS_MANIFEST.md`, `maintainer/evals/fixtures/jpm-llm-suite/README.md`, `maintainer/evals/fixtures/jpm-llm-suite/case-config.yaml`, `maintainer/evals/fixtures/jpm-llm-suite/defect-set.yaml`, `maintainer/evals/fixtures/jpm-llm-suite/probe-set.yaml`, `maintainer/evals/fixtures/jpm-llm-suite/scripts/grounding_check.py`, `maintainer/evals/fixtures/jpm-llm-suite/setup-answers.md`, `maintainer/evals/test-log.md`, `maintainer/lessons_learned.md`, `maintainer/log.md`, `maintainer/scripts/bump-version.sh`, `maintainer/scripts/lint.sh`, `maintainer/scripts/release-notes.sh`, `maintainer/scripts/release-preflight.sh`.

## Conclusion

**What the comparison shows:**
- All 93 files of the first commit are byte-identical to the course template, with no extra and no missing files.
- 46 of the 93 files differ from, or are absent in, the upstream kit. Among them are the three `QUICKSTART-*.md` files that the assignment PDF refers to.
- The content therefore matches the course template exactly.

**What it does not show:** how the repository was created. A clone or copy of the course template would produce the same files as "Use this template".

## Student action (manual, about 1 minute): no longer needed; confirmed above

1. Open https://github.com/Terishap25/eli-lilly-dt-case-study while signed in.
2. Under the repository name, look for **"generated from RSilverAU/Agentic-AI-Case-Study-Development-Starter-Kit-Fall2026"**.
3. Tell Claude what it says. Claude will then record the result in decision-log D11.

**Do not** recreate the repository or rewrite its history on the strength of this file. Neither is planned, and either would need the student's approval.
