# Assignment compliance checklist: ITEC-617 Individual Assignment (updated 12/12/2026)

**Governing document:** *Individual Assignment Instructions - Use Agentic AI to Research, Create, Review, and Share a DT Case Study* (Prof. Silver, updated 12/12/2026, 12 pages).
- Local unchanged copy in `assignment/`, SHA-256 `d68f9a52…b4575236`, identical to the Downloads original.
- **Not committed:** git-ignored, because redistribution is not authorized (D31).

**Rule (PDF p. 1):** "If anything in the starter kit conflicts with this document, this document governs."
- This checklist is the controlling list of what must be done (D30).
- Starter-kit safeguards that the PDF does not require are listed separately in §D. **They never block progress on their own.**

**When to consult it:** at the **start and end of every major milestone** (CLAUDE.md; PROJECT_CONTEXT.md). Update the status and evidence columns at each milestone end.

**Status key:**
- **DONE**: met, with evidence.
- **ONGOING**: met so far; must continue.
- **PARTIAL**: started, not met.
- **NOT STARTED**: not begun.
- **STUDENT**: only the student can do it.
- **N/A-PATH**: applies to another tool path; the Claude Code equivalent is noted.

**Approval column:** "Yes" means the student must approve or personally perform the item.

**Last updated:** 2026-12-14, compliance milestone (Claude Code). The same session that did the work also wrote this status; it has not been independently checked.

---

## A. Front matter and setup (PDF pp. 1–6)

| ID | Requirement (paraphrased; quotations exact) | PDF § / page | Type | Repository file / deliverable | Status | Evidence | Outstanding action | Approval? |
|----|------|------|------|------|------|------|------|------|
| R01 | The PDF governs where the kit conflicts | Front matter, p. 1 | Required | `research/decision-log.md` D05, D30 | DONE | D05 (2026-12-13); this checklist | — | No |
| R02 | Three required documents (Main Case, Technical Supplement, Additional Sources); Teaching Note optional | Known Differences, p. 2; §2.3, p. 7 | Required | `case-config.yaml` `documents.required` | DONE | Set to additional_sources, main_case, supplement (D06) | — | No |
| R03 | Tell the AI that the Teaching Note is optional | Known Differences, p. 2; §1.4, p. 6 | Required (unless a TN is planned) | `case-config.yaml` | DONE | D06 | — | No |
| R04 | Word counts: Main Case 1,500–3,000; Supplement 500–1,500; Additional Sources 3,000–5,000 | Known Differences, p. 2; §1.4, p. 6 | Required | `case-config.yaml` | DONE | Targets 2,500 / 1,200 / 4,000 (D07) | Check final counts at export | No |
| R05 | Repository folder not inside OneDrive, iCloud or Dropbox | p. 2; §1.1(4), p. 4; §1.2(5), p. 5 | Required | Repository location | DONE | Path `~/CaseStudy/eli-lilly-dt-case-study`, checked 2026-12-13 (`ai-usage-log.md`) | — | No |
| R06 | Create own repository from the course template with "Use this template" | §1.1(2–3), p. 4 | Required | GitHub repository | DONE: confirmed 2026-12-14 via the GitHub API after publication: generated from `RSilverAU/Agentic-AI-Case-Study-Development-Starter-Kit-Fall2026` | All 93 first-commit files byte-identical to the course template (`assignment/template-provenance.md`, D32) | **Student:** check GitHub's "generated from" line | **Yes** |
| R07 | Set the repository to Private for now; make it public before submitting | §1.1(3), p. 4 | Required | GitHub settings | DONE (private), per the student | Student instruction to keep private (D15). Claude cannot see visibility settings | Make public at submission (R50) | **Yes** |
| R08 | Get the files onto the computer (Claude Code: clone via terminal) | §1.1(4), p. 4; §1.2, pp. 4–5 | Required (GitHub Desktop steps: Cowork path) | Local clone | DONE (Claude Code path) | Clean clone with `origin` remote (log, 2026-12-13) | — | No |
| R09 | First session: ask the AI to read README.md and CLAUDE.md | §1.3, p. 5 | Required | Session practice | DONE (equivalent) | Claude Code loads CLAUDE.md and AGENTS.md automatically; setup followed them | — | No |
| R10 | Start every session with the running-log prompt; ai-usage-log.md is created on first use | §1.3, p. 5; §2.2, p. 7 | Required (wording given for Cowork) | `ai-usage-log.md` | ONGOING | Log exists with an entry per session | Each future entry must follow R22 | No |
| R11 | Company and initiative meet the four constraints: real DT initiative; differs from the group project; not pure tech; 5–6+ substantive sources | §1.4(1–4), pp. 5–6 | Required | `research/decision-log.md` D01; `research/verification-matrix.md` C14 | DONE | Eli Lilly (healthcare); group project Dominion Energy; 32 sources retrieved and checked | — | No |
| R12 | Run setup-case; give the assignment's word-count sentence | §1.4, p. 6 | Required | `case-config.yaml` | DONE | Setup 2026-12-13 | — | No |

## B. Research, writing and verification (PDF pp. 6–9)

| ID | Requirement | PDF § / page | Type | Repository file / deliverable | Status | Evidence | Outstanding action | Approval? |
|----|------|------|------|------|------|------|------|------|
| R13 | **Read READING_A_CASE.md before drafting** (required reading, about 10 minutes) | §2.1, p. 6; §3.2.1, p. 10 | Required | Student | DONE | Student confirmed in session, 2026-12-14 01:00 EST: "I confirm that I have personally read READING_A_CASE.md" | — | **Yes** |
| R14 | Research includes executive interviews | §2.2(1), p. 6 | Required | `sources/transcripts/` | DONE | A10, A11 (Ricks); A25 (Fuchs) | Rau's own interview optional (VD11) | No |
| R15 | Research includes financial data (earnings reports, SEC filings, investor presentations) | §2.2(2), p. 6 | Required | `sources/financial/` | DONE | A12 (10-K FY2024 figures via SEC XBRL); Q3 (8-K Ex. 99.1). Full PDFs not saved: retrieval limitation, **not a blocker** (D29) | Optional: save PDFs (VD03) | No |
| R16 | Research includes news coverage from credible business publications | §2.2(3), p. 6 | Required | `sources/news/` | DONE | A16 BioPharma Dive; F10 Semafor; F11 Fortune; A26 pharmaphorum. Reuters/Fierce (A19, A20) unretrieved | Optional: A19, A20 (VD01) | No |
| R17 | Research includes industry reports (McKinsey, BCG, Gartner, industry associations) | §2.2(4), p. 6 | Required | `sources/reports/` | DONE | A22 (BCG authors); A27 Deloitte; A28, A29 IQVIA. McKinsey unretrievable (A31) | — | No |
| R18 | Add sources to `sources/`, ask the AI to register and assess them; GREEN/YELLOW/RED signal | §2.2, p. 6 | Required | `sources/Source_Registry.md`; `research/source-assessment.md` | DONE | 45 registered; **YELLOW** retained (D24) | — | No |
| R19 | Maintain ai-usage-log.md: tools, key prompts, where AI helped and where you intervened | §2.2, p. 7 | Required | `ai-usage-log.md` | ONGOING | Every session logged, with an errors table | — | No |
| R20 | Use Perplexity for research queries and source discovery | Prerequisites, p. 3; §2.2, p. 6 | Required on all paths | `ai-usage-log.md`; `research/perplexity-annotated-bibliography.pdf` | DONE | Perplexity bibliography (2026-12-14). Now at its usage limit (D25) | — | No |
| R21 | Session log content (Cowork prompt): current date **and time**; a one-sentence summary of where the last session left off; plan; major actions, prompts, helpful output, corrections; closing entry | §2.2, p. 7 | Required for Cowork; adopted here as the standard | `ai-usage-log.md` | PARTIAL → corrected | Times added from transcript timestamps for every Claude Code session (2026-12-14). The pre-repository ChatGPT work is marked "Exact session time not recorded". **Past entries lack a one-line "where we left off" summary**: not reconstructed | All future entries follow R22 | No |
| R22 | Future session entries: date, time, timezone, objectives, tools, prompts, major actions, useful outputs, corrections, verification activities, next steps | Student instruction implementing §2.2, p. 7 | Required (student standard) | `ai-usage-log.md` | ONGOING | First applied in the 2026-12-14 00:49 EST entry | — | No |
| R23 | Write in order: Additional Sources → Main Case → Technical Supplement | §2.3, p. 7 | Required | `case-study/` | DONE (Additional Sources → Main Case → Supplement) | Additional Sources approved conditionally (D35) and revised; Main Case opening options presented, not drafted | Student approves the revised document and a Main Case opening | **Yes** (R13) |
| R24 | If a gap appears while writing, pause, find the source, add it to `sources/`, continue | §2.3, p. 7 | Required | Workflow | ONGOING | Gaps found while drafting were recorded, not searched (Perplexity at its limit; D25): VD19–VD21 | — | No |
| R25 | **Main Case:** offer 2–3 opening-scene options first; write section by section, pausing for feedback | §2.3 prompt, p. 7 | Required (prompt given) | `case-study/` | DONE | Section 1 approved with revisions; Section 2 drafted; paused for review | Continue section by section | **Yes** |
| R26 | Main Case: named protagonist with background | §2.3.1(1), p. 7 | Required | Main Case | DONE (verified, AI) | Ricks named in §1; background in §3 (28 years at Lilly, Lilly Bio-Medicines, CEO since 2017; A12). Title verified (C02); background partly verified (C03) | Education unverified: use only verified background | No |
| R27 | Main Case: compelling opening at a decision or tension | §2.3.1(2), p. 7 | Required | Main Case | DONE | Opens on the 2026-01-12 announcement and the unanswered questions | — | **Yes** (R25) |
| R28 | Main Case: concrete numbers, dates, investment figures, measurable outcomes | §2.3.1(3), p. 7 | Required | Main Case | DONE (verified, AI) | FY2024 and Q3 2025 figures, product revenue, guidance; all traced to A12/Q3; calculations labelled | Outcomes of Lilly's AI programme are not independently measured: present as unresolved | No |
| R29 | Main Case: genuine strategic tensions | §2.3.1(4), p. 7 | Required | Main Case | DONE | C13; `research/evidence-boundaries.md` | — | No |
| R30 | Main Case: multiple perspectives: protagonist, leadership rationale, **industry analyst** | §2.3.1(5), p. 7 | Required | Main Case | DONE | Protagonist voice (§1); industry analyst (Deloitte, §2, labelled industry-level); leadership rationale (§3: Rau, Fuchs, Skovronsky; Fuchs paraphrased from an edited transcript). §4: partners and vendors (NVIDIA, Rhino) as named, interested parties | — | No |
| R31 | Main Case: open ending | §2.3.1(6), p. 7 | Required | Main Case | DONE | — | — | No |
| R32 | Main Case: 4–6 discussion questions that generate debate | §2.3.1(7), p. 7 | Required | Main Case | DONE | — | — | No |
| R33 | Supplement: industry economics, **market size**, key trends | §2.3.2(1), p. 8 | Required | Technical Supplement | DONE | `research/market-and-analyst-evidence.md`; `research/rd-cost-comparison.md`. No credible AI-discovery market-size estimate exists: state this | — | No |
| R34 | Supplement: competitive landscape | §2.3.2(2), p. 8 | Required | Technical Supplement | DONE (scope accepted by student) | F10, F11 (Sanofi); B1 (NVIDIA's other partners). Other competitors absent | Use competitors' company releases as labelled COMPANY claims if needed | No |
| R35 | Supplement: technology concepts or frameworks | §2.3.2(3), p. 8 | Required | Technical Supplement | DONE | F02–F05, A13, A23 | — | No |
| R36 | Supplement: glossary | §2.3.2(4), p. 8 | Required | Technical Supplement | DONE | — | — | No |
| R37 | Additional Sources: all sources used, with URLs, dates and brief descriptions | §2.3.3(1), p. 8 | Required | `case-study/Lilly_Additional_Sources.md` | DONE (revision; student to confirm) | §8: 32 sources; titles, dates, authors and URLs re-checked against the source files (E28 fixed) | — | No |
| R38 | Additional Sources: key quotes by theme, with speaker attribution | §2.3.3(2), p. 8 | Required | `case-study/Lilly_Additional_Sources.md` | DONE (revision; student to confirm) | §4: themes; 48 quoted spans traced by script; interview quotations name their transcript; A25 paraphrased | Audio not checked (VD19) | No |
| R39 | Additional Sources: data-points table with source references | §2.3.3(3), p. 8 | Required | `case-study/Lilly_Additional_Sources.md` | DONE (revision; student to confirm) | §5: five tables, each row with source ID, claim type and independence | — | No |
| R40 | Additional Sources: timeline of significant events | §2.3.3(4), p. 8 | Required | `case-study/Lilly_Additional_Sources.md` | DONE (revision; student to confirm) | §3: 16 dated events, 2023 to 2026-01-12 (five rows duplicating §5 and §4 removed in the D46 trim; those dates remain in §4, §5 and §8) | — | No |
| R41 | Teaching Note | §2.3.4, p. 8 | **Optional, ungraded** | — | NOT STARTED (not planned) | — | Only if the student approves | **Yes** |
| R42 | Verify: check every factual claim against sources; trace or remove | §2.4(1), p. 8 | Required | `/verify-all` report | DONE (independent AI verification, 3 passes; not human) | Pre-drafting matrix (23 claims) | After drafting | No |
| R43 | Verify: look for fabricated details | §2.4(2), p. 8 | Required | Verification report | DONE (AI) | Error log E01–E30. Student + ChatGPT document-level review recorded (`research/document-review-2026-12-14.md`); not source-level verification | Independent `/verify-all` after drafting | No |
| R44 | Verify: narrative matches reality (no reshaping into a neater story) | §2.4(3), p. 8 | Required | Verification report | DONE (AI) | — | After drafting | No |
| R45 | Verify: document errors found, corrections and how key claims were verified | §2.4(4), p. 8 | Required | `research/ai-error-log.md`; `ai-usage-log.md` | DONE (error log E01–E37; verification reports) | 30 errors logged; review items classified as factual, interpretive or writing | — | No |
| R46 | Complete VERIFICATION_PLEDGE.md (required self-assessment) | §2.4(5), p. 8; §3, p. 10; §3.1(3) | Required | `VERIFICATION_PLEDGE.md` | DONE: signed by the student (commit bca81be), date added at the student's authorization (3dba08b) | Not started | Claude prepares the evidence; **the student completes and signs it. Claude never signs** | **Yes** |
| R47 | Claude Code users: run `/verify-all` | §2.4, p. 9 | Required | Verification report | DONE (/verify-all workflow by independent AI session) | — | After drafting. Disclose same-session verification | No |
| R48 | Commit and push after each major stage; multiple commits showing iterative progress | §2.5, p. 9; §3.2.6 | Required | Git history | ONGOING | 10 commits pushed before this milestone (`git rev-list --count HEAD`); this milestone adds one | Continue | No |
| R49 | Export PDFs with the AI methodology disclaimer; save in `exports/`; **name files as shown on the Canvas page** | §2.6, p. 9 | Required | `exports/` | DONE: renamed to the Canvas names 2026-12-14 | — | **Student supplies the Canvas file names** | **Yes** (names) |
| R50 | Two-page report (max) with header: name, date, company, DT initiative title, public repository link | §2.7, p. 9; §3.2.5 | Required | Two-page report PDF (Canvas) | DONE: `exports/Poudel_Terisha_CaseStudy_SummaryReport.pdf`, 2 pages, measured 11.0 pt; repository link resolves publicly | — | Drafted from the logs; **the student's personal learning is the student's to write or confirm** | **Yes** |
| R51 | Report §1 Case Study Quality: protagonist, initiative, tensions | §2.7(1), p. 9 | Required | Two-page report | DONE (final report) | — | — | **Yes** |
| R52 | Report §2 Quality Verification: what was checked, AI errors caught, how accuracy was established | §2.7(2), p. 9 | Required | Two-page report | DONE: student verification statement (76 words) approved by the student 2026-12-14 | `research/ai-error-log.md` | — | **Yes** |
| R53 | Report §3 Reflection & Learning: specific lessons on AI and on the DT initiative | §2.7(3), p. 9 | Required | Two-page report | WRITTEN by student (revised 2026-12-14), inserted verbatim into `research/two-page-report.md` §3 | — | **Student's own reflection** | **Yes** |
| R54 | Report §4 AI Tool Usage & Process: tools, prompts that worked, what to do differently | §2.7(4), p. 9 | Required | Two-page report | DONE (final report); student's "what I would do differently" included | `ai-usage-log.md` | — | **Yes** |

## C. Submission and self-assessment (PDF pp. 10–11)

| ID | Requirement | PDF § / page | Type | Repository file / deliverable | Status | Evidence | Outstanding action | Approval? |
|----|------|------|------|------|------|------|------|------|
| R55 | Commit and push final work, including the completed Verification Pledge | §3, p. 10 | Required | Git | DONE: final work and signed Pledge pushed (latest 3dba08b before this records update) | — | At the end | No |
| R56 | Make the repository public (Settings → Danger Zone → Change visibility) | §3, p. 10 | Required | GitHub | DONE: repository public (GitHub API `visibility: public`, 2026-12-14) | — | Only after the pre-publication audit (R61) and the student's authorization | **Yes** |
| R57 | Check the link in a private or incognito window | §3, p. 10 | Required | Browser | PARTLY DONE: Claude opened the repository page and key files without signing in (all loaded); the student's own incognito check is the remaining step | — | After R56 | **Yes** |
| R58 | Count documents: three required case documents | §3, p. 10 | Required | `case-study/`, `exports/` | DONE (three documents) | — | — | No |
| R59 | Submit deliverables per Canvas instructions: (1) two-page report PDF; (2) case PDF(s); (3) Pledge in the repo; (4) public repo with Main Case, Supplement, Additional Sources, AI usage log, README.md | §3, §3.1, p. 10 | Required | Canvas; GitHub | **STUDENT**: Canvas upload pending (four PDFs in `exports/` and the repository link) | — | **Student confirms Canvas file names and steps** | **Yes** |
| R60 | README.md present in the public repository | §3.1(4), p. 10 | Required | `README.md` | DONE (case overview added) | The kit README is present; no case overview yet | Update with overview, document links, method and navigation before publication | No |
| R61 | (Student instruction, supporting R56) Audit tracked files and git history for credentials, personal information and copyrighted full texts before publication | Student instruction (Phase 7) | Required by the student | Git history | DONE: commit email replaced with the GitHub noreply address throughout history (D47), at the student's authorization | `.gitignore` excludes `sources/_restricted/` and `assignment/*.pdf` | Run before R56 | No |
| R62 | §3.2.1: read READING_A_CASE.md before drafting | p. 10 | Checklist | — | DONE | See R13 | — | **Yes** |
| R63 | §3.2.2: named protagonist with real background and credentials | p. 11 | Checklist | Main Case | DONE | See R26 | — | No |
| R64 | §3.2.2: compelling opening | p. 11 | Checklist | Main Case | DONE | See R27 | — | No |
| R65 | §3.2.2: **at least 6 substantive, credible sources cited** | p. 11 | Checklist | All documents | DONE (Additional Sources) | 32 sources cited in the Additional Sources draft | Cite at least 6 in the Main Case too | No |
| R66 | §3.2.2: specific numbers, dates and investment figures, **all verified** | p. 11 | Checklist | Main Case | DONE (AI-verified) | Matrix VERIFIED rows | Use only verified figures | No |
| R67 | §3.2.2: genuine strategic tensions | p. 11 | Checklist | Main Case | DONE | — | — | No |
| R68 | §3.2.2: discussion questions that invite debate | p. 11 | Checklist | Main Case | DONE | — | — | No |
| R69 | §3.2.2: the Supplement provides useful context | p. 11 | Checklist | Supplement | DONE | — | — | No |
| R70 | §3.2.2: (optional) Teaching Note elements | p. 11 | Optional | — | Not planned | — | — | **Yes** |
| R71 | §3.2.3: every key factual claim traced to a named source | p. 11 | Checklist | Verification | DONE (AI) | — | `/verify-all` | No |
| R72 | §3.2.3: checked for fabricated quotes, names or statistics | p. 11 | Checklist | Verification | DONE (AI) | — | `/verify-quotes` within `/verify-all` | No |
| R73 | §3.2.3: AI narrative compared against what sources actually say | p. 11 | Checklist | Verification | DONE (AI) | — | — | No |
| R74 | §3.2.3: corrections documented in the AI usage log | p. 11 | Checklist | `ai-usage-log.md` | ONGOING | Errors tables per session | — | No |
| R75 | §3.2.3: VERIFICATION_PLEDGE.md completed and committed | p. 11 | Checklist | Pledge | DONE: Pledge completed, signed and committed | — | See R46 | **Yes** |
| R76 | §3.2.4: specific examples of AI strengths and limitations | p. 11 | Checklist | Two-page report | DONE (report §2–§4; `research/ai-error-log.md`) | `research/ai-error-log.md` | — | **Yes** |
| R77 | §3.2.4: concrete errors found and corrected | p. 11 | Checklist | Two-page report | DONE (report §2; error log E01–E40) | E01–E17 | — | **Yes** |
| R78 | §3.2.4: strategic insights about the DT initiative | p. 11 | Checklist | Two-page report | WRITTEN by student (report §3, third paragraph) | — | — | **Yes** |
| R79 | §3.2.4: connections to ITEC-617 themes | p. 11 | Checklist | Two-page report | WRITTEN by student (report §3, third paragraph: digital transformation, organizational change, technology-enabled competitive advantage, business value creation) | — | **Student names the course themes** (Claude does not have the syllabus) | **Yes** |
| R80 | §3.2.4: honest assessment of what you would do differently | p. 11 | Checklist | Two-page report | WRITTEN by student (revised; report §4, "What I would do differently") | — | — | **Yes** |
| R81 | §3.2.5: report header complete; all rubric sections with examples; fits two pages | p. 11 | Checklist | Two-page report | DONE: header complete (December 14, 2026); all four sections with examples; 2 pages at 11.0 pt | — | — | **Yes** |
| R82 | §3.2.6: AI usage log maintained throughout | p. 11 | Checklist | `ai-usage-log.md` | ONGOING | — | — | No |
| R83 | §3.2.6: multiple commits showing iterative progress | p. 11 | Checklist | Git | ONGOING | See R48 | — | No |
| R84 | §3.2.6: all required case documents complete | p. 11 | Checklist | `case-study/` | DONE (three documents) | — | — | No |

**Recommended, not graded (PDF §4, p. 12):**
- Start each session with the log prompt (adopted, R22).
- Read READING_A_CASE.md first (R13).
- Start early.
- Perplexity for discovery, Claude for analysis (followed until Perplexity's limit).
- Treat verification as the learning.
- Insight over length: "A 1,800-word case with genuine strategic tensions is far more valuable than a 3,000-word summary".
- Commit early and often.

---

## D. Starter-kit safeguards that the PDF does **not** require (kept as quality practice, **not blockers**)

| Kit practice | Source in kit | How it is applied here |
|---|---|---|
| T1 financial PDF as a "minimum viable" drafting gate | `assess-sources` skill | **Not a blocker** (D29). Figures must trace to filings |
| Independence-ratio cap on the GREEN/YELLOW/RED verdict | `assess-sources` skill | Informs the YELLOW verdict and which claims may be made; does not stop drafting |
| Verification-debt tracker | AGENTS.md | Kept: lists what may not be asserted (VD01–VD18) |
| Independent verifier preferred over self-review | AGENTS.md "Who Verifies" | Kept as disclosure: same-session checks are labelled as such. Not a blocker |
| Quoting rules (ASR brackets, EDITED sources, no splicing) | AGENTS.md | Kept: the PDF requires accurate quotations (§2.4) and this is how they are achieved |
| Hindsight quarantine after the decision date | Kit and D19 | Kept: the case is set on 2026-01-12 |
| Teaching Note in four-document flow | Kit WORKFLOW Phase 4 | **Overridden by the PDF**: optional |

## E. Genuine blockers (supported by the PDF)

| Blocks | Item | Why it is a real blocker |
|---|---|---|
| ~~Drafting any document~~ | ~~**R13**~~: **cleared 2026-12-14** (student confirmed) | PDF §2.1: "required reading before you begin drafting" |
| Main Case drafting order | R23: Additional Sources approved conditionally and revised (D35); **student confirms the revision** before the Main Case | PDF §2.3 writing order; student instruction |
| Main Case opening | R25: three options presented 2026-12-14; **student picks one** | PDF §2.3 Main Case prompt |
| Submission | R46/R75 Pledge (student); R49 Canvas file names (student); R56–R57 publication (student); R59 Canvas steps (student) | Student-only actions named in the PDF |

Everything else open is work still to do, not a blocker.
