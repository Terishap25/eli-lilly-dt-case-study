# Decision Log

Decisions that shape the case, **who made each one**, and why. The author is accountable
for the case. Decisions marked *Student* are theirs; decisions marked *Claude* are
procedural choices made by the AI that the student can overrule. Any decision may be
revisited. Do not rewrite an old entry; add a new one that supersedes it.

**Last updated**: 2026-12-13

---

| ID | Date | Decision | Made by | Rationale / basis | Status |
|----|------|----------|---------|-------------------|--------|
| D01 | Before 2026-12-13 | Case company: Eli Lilly and Company | Student (planned with ChatGPT) | Meets assignment §1.4: healthcare is a traditional industry; differs from the group project (Dominion Energy). Constraint (4), sufficient sources, is unconfirmed (matrix C14) | Active |
| D02 | Before 2026-12-13 | Title: *The Algorithm and the Molecule: Eli Lilly's Strategic Bet on Artificial Intelligence* | Student | — | Active |
| D03 | Before 2026-12-13 | Initiative scope: AI-enabled drug discovery, TuneLab, AI computing infrastructure, Lilly–NVIDIA co-innovation lab | Student (planned with ChatGPT) | Each component is unverified (matrix C06–C10) | **Provisional** |
| D04 | Before 2026-12-13 | Protagonist David A. Ricks; supporting executive Diogo Rau; decision point 2026-01-12 | Student (planned with ChatGPT) | To be confirmed against sources (C02–C05, C10, C12). Revisit after G05: a CEO with little on record about AI may be a weaker protagonist than an executive who owns the initiative | **Provisional** |
| D05 | 2026-12-13 | The assignment instructions (updated 2026-12-12) govern wherever the starter kit differs | Assignment (stated on its p. 1) | "If anything in the starter kit conflicts with this document, this document governs." | Active |
| D06 | 2026-12-13 | `documents.required` = additional_sources, main_case, supplement. Teaching Note optional, with a 1,300-word target kept in case it is attempted | Student, following assignment p. 2 | The kit treats the Teaching Note as required; the assignment makes it optional and ungraded | Active |
| D07 | 2026-12-13 | Word targets: Main Case 2,500 · Supplement 1,200 · Additional Sources 4,000 · Teaching Note 1,300 (optional) | Student | All within the assignment ranges (1,500–3,000; 500–1,500; 3,000–5,000; 1,000–1,500). The ranges are recorded in `case-config.yaml`. These replace the kit's fixed tiers | Active |
| D08 | 2026-12-13 | Tool path: Claude Code, not Cowork. Verification is via `/verify-all` | Student | Permitted alternative path (assignment p. 3) | Active |
| D09 | Before 2026-12-13 | Repository moved out of iCloud to `~/CaseStudy/eli-lilly-dt-case-study` | Student | Assignment §1.1(4) and §1.2(5): synced folders interfere with AI file access. End state confirmed 2026-12-13 (see `ai-usage-log.md`) | Done |
| D10 | 2026-12-13 | Claim classification and verification status are tracked as separate fields in `verification-matrix.md`. Every pre-research company-specific claim starts UNVERIFIED, including any that match Claude's own general knowledge | Student (instruction); Claude (implementation) | Prevents a claim that is well characterized, or that an AI recognizes, from passing as checked | Active |
| D11 | 2026-12-13 | **Open:** Template lineage. This repository is kit v4.5.0 and its metadata points to the upstream `leifulstrup/...` kit, while the assignment names `RSilverAU/...-Fall2026`. Claude could not check the GitHub template record (`gh` CLI not installed) | **Student to decide** | Practical impact appears small, because D05 means the assignment governs and setup followed it. Check on GitHub: the repository page shows "generated from …" under its name | **Open** |
| D12 | 2026-12-13 | Pre-drafting claims go in `verification-matrix.md`. `verification-debt.yaml` holds document-level debt only, created once drafting begins, and cross-references matrix IDs | Claude (procedural) | Avoids tracking the same item in two places with two statuses | Active |
| D13 | 2026-12-13 | The independent-verifier rule (AGENTS.md, "Who Verifies") will be applied: final verification by a fresh session or another person, not the drafting session. If that cannot be done, the report says so | Claude (recommendation); **Student to confirm** | A self-review that is not disclosed reads like an independent one | Proposed |
| D14 | 2026-12-13 | Drafting does not begin until `/assess-sources` has run and the student has explicitly approved proceeding | Student | Instruction at the start of the source-collection phase | Active |
| D15 | 2026-12-13 | Commit **and push** after each completed major milestone. The repository stays **private** until final submission, then is made public (assignment §3) | Student | Assignment §2.5 asks for multiple commits showing iterative progress | Active |
