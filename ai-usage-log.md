# AI Usage Log

**Case**: *The Algorithm and the Molecule: Eli Lilly's Strategic Bet on Artificial Intelligence*
**Course**: ITEC-617, American University, Kogod School of Business, Fall 2026
**Repository**: https://github.com/Terishap25/eli-lilly-dt-case-study

This log records which AI tools were used, the key prompts, what each tool produced,
where the output helped, and where a human had to correct or verify it. It is an
assignment deliverable and feeds the two-page report.

**Session times.** Times come from the Claude Code transcript (the timestamp of the student's prompt, and of the last record before the next prompt), converted from UTC to EST. Git commit times are **not** used as session times. Where no transcript or tool record exists, the entry says "Exact session time not recorded". Corrected 2026-12-14: before then, only the first session's entry carried a time.

**How to read the entries.** Each entry says how the information reached this log:
- **Observed**: the tool writing the entry saw it happen in its own session.
- **Reported**: the student described it; the tool writing the entry did not see it and
  has no transcript. Reported entries keep the student's account and add no detail.

---

## Before this repository's first logged session (Reported)

**Exact session time not recorded.** No transcript or tool record of these steps is available.

These steps happened before Claude Code had access to the repository. They are recorded
from the student's account at the start of the 2026-12-13 session. No transcript of the
ChatGPT conversation is in the repository, so the details below are limited to what the
student stated.

### 1. Assignment planning with ChatGPT (Reported)

- **Tool**: ChatGPT
- **What it did**: Helped plan the assignment, including (per the student's later
  configuration) the company choice, working title, initiative scope, provisional
  protagonist and supporting executive, provisional decision point, central strategic
  question, and word-count targets.
- **Status of its output**: Every company-specific claim from this planning (names,
  titles, dates, initiative components, partnership details) is treated as
  **provisional and unverified**. Each is entered in `research/verification-matrix.md`
  with its origin recorded. Nothing from this step has yet been checked against an
  original source.
- **To add (student)**: the key prompts used and anything ChatGPT got wrong that you
  noticed. If you can export or paste the conversation, saving it as
  `research/chatgpt-planning-transcript.md` would make this entry evidence instead of
  recollection.

### 2. Template verification (Reported)

- **What happened**: The student verified the starter-kit template the repository was
  created from.
- **Observed on 2026-12-13 (Claude Code)**: The repository is at kit version 4.5.0 and
  its `case-config.yaml` points to the upstream kit
  (`leifulstrup/Agentic-AI-Case-Study-Development-Starter-Kit`). The assignment names
  the course fork `RSilverAU/Agentic-AI-Case-Study-Development-Starter-Kit-Fall2026`.
  No file in this repository mentions that fork. This does **not** prove the wrong
  template was used, because a course fork can carry the upstream metadata unchanged.
  It is an open question for the student (`research/decision-log.md` D11). It matters
  less than it might, because the assignment says its own instructions govern where
  the kit differs, and setup followed the assignment.

### 3. iCloud synchronization risk identified (Reported)

- **What happened**: The original clone was in a location synced by iCloud. The
  assignment (§1.1–1.2 and the "Already cloned your repository?" note) warns that
  OneDrive, iCloud, and Dropbox folders, which often include Desktop and Documents,
  interfere with how the AI tools access files.
- **To add (student)**: who spotted the risk first (you, ChatGPT, or the assignment
  text) and the original folder path.

### 4. Manual relocation of the repository (Reported; end state Observed)

- **What happened (Reported)**: The student moved the repository by hand to
  `~/CaseStudy/eli-lilly-dt-case-study`, confirmed a clean working tree with `main`
  synchronized to `origin/main`, and confirmed the GitHub remote was preserved.
- **Observed on 2026-12-13 (Claude Code)**:
  - Physical path resolves to `~/CaseStudy/eli-lilly-dt-case-study`
    (`pwd -P`), which is not a symlink into iCloud Drive.
  - `git status`: clean, `main...origin/main`, no divergence.
  - Remote `origin` = `https://github.com/Terishap25/eli-lilly-dt-case-study.git`.
  - No copy of the project was found in `~/Desktop`, `~/Documents`, or the iCloud
    Drive root. Only those three locations were checked.
  - History is a single commit, `b1093f2 Initial commit` (2026-12-13 23:31 -0500).

---

## Session 2026-12-13, 23:46–23:50 EST, Claude Code (Opus 5.5) (Observed)

*Time source: Claude Code transcript timestamps (prompt and last record), converted from UTC.*

**Where we left off**: The repository had been relocated out of iCloud and was clean,
with no case configuration.
**Plan for today**: Read the starter kit and the 2026-12-12 assignment PDF, run setup,
initialize this log and the research records, commit, and stop before any substantive
research or drafting.

### Key prompt

> Continue our Eli Lilly digital transformation case study setup. […] Please read the
> starter kit instructions and follow the professor's December 12, 2026 assignment PDF.
> […] Separate claim classification from verification status. Treat all preliminary
> company-specific claims as provisional until verified against original sources. […]
> Stop before substantive research or drafting.

### Actions taken

1. Read `AGENTS.md`, `CLAUDE.md`, `PROJECT_CONTEXT.md`, `.claude/skills/setup-case.md`,
   `case-config.yaml`, `learning-context.yaml`, `verification-debt.yaml`, and
   `sources/Source_Registry.md`.
2. Found the assignment PDF in `~/Downloads/` (*Individual Assignment Instructions - Use
   Agentic AI to Research, Create, Review, and Share a DT Case Study20261212.pdf*) and
   read all 12 pages. The PDF is not copied into the repository.
3. Checked the setup against the assignment. Where they conflict, the assignment governs:
   - **Teaching Note**: the kit treats it as required; the assignment makes it optional
     and ungraded. `documents.required` is now the three required documents only.
   - **Word counts**: the kit's setup question offers fixed tiers (2,500 / 1,500 / 1,500
     / 2,000). The student's targets (2,500 / 1,200 / 4,000, with 1,300 for the optional
     Teaching Note) were used instead. Each falls inside the assignment range, and the
     ranges are also recorded in the config.
   - **Setup format**: the skill asks questions one at a time. The student supplied
     every answer up front, so no questions were asked.
4. Ran the setup workflow: wrote `case-config.yaml`, `PROJECT_CONTEXT.md`, and
   `verification-debt.yaml`. Left `sources/Source_Registry.md` as it was, since it
   already existed and was empty.
5. Created this log and six research records under `research/`.
6. Logged 14 provisional claims in `research/verification-matrix.md`. Classification
   and verification status are separate columns. **0 of 14 are verified.**

### Where AI output was helpful

- Locating the assignment PDF on disk and finding the three kit-versus-assignment
  conflicts before they shaped any files.

### Where verification or correction was needed

- **Claude's own general knowledge was kept out of the record as fact.** Claude has
  training-data impressions about TuneLab, Lilly's NVIDIA-based computing
  infrastructure, and the co-innovation lab. Those impressions are logged in the
  verification matrix with origin "Claude general knowledge" and status UNVERIFIED.
  No investment figures or dates from memory were written down.
- The template-lineage question (step 2 above) was raised for the student to decide.

### Closing summary

- **Completed**: setup, research scaffolding, this log, and a local Git commit.
- **Not done (by design)**: no source research, no source files, no drafting, no push.
- **Next session**: the student reads `READING_A_CASE.md`; gather the primary sources
  listed in `research/gap-tracker.md`; run `/add-sources` and `/assess-sources`;
  verify matrix claims C01–C08 before drafting begins.

---

## Session 2026-12-13, 23:52–23:54 EST, Claude Code (Opus 5.5) (Observed)

*Time source: Claude Code transcript timestamps, converted from UTC.*

**Where we left off**: Setup was committed locally as `a0ee237` and was waiting for the
student's approval to push.
**Plan**: Push the setup milestone, confirm the local and remote branches match, and
prepare the source-collection research plan. No drafting.

### Key prompt

> Yes, please push commit a0ee237 to origin/main. Keep the repository private until
> final submission. Confirm that the push succeeded and that the local and remote
> branches are synchronized. Going forward, commit and push after each completed major
> milestone […] After pushing, prepare a prioritized research plan and specific
> Perplexity search prompts for our source collection phase. Do not begin drafting the
> case documents until we have assessed the source quality and I have approved
> proceeding.

### Milestone 1: setup pushed

- `git push origin main` succeeded: `b1093f2..a0ee237  main -> main`.
- **Sync checked against the server, not just the local tracking ref.**
  `git ls-remote origin refs/heads/main` returned `a0ee2375efd8…`, matching local
  `main`. `git status` showed `main...origin/main` with no divergence.
- **Visibility**: an anonymous request to GitHub's API for the repository returned
  HTTP 404, which is what GitHub returns for a private repository. This is indirect
  evidence. Claude cannot change or directly read visibility settings, and visibility
  was not changed.

### Milestone 2: source-collection plan prepared

- Created `research/research-plan.md`: five phases mapped to gaps G01–G16 and claims
  C01–C14, with 25 Perplexity prompts, rules for saving sources, a stopping rule for
  calling `/assess-sources`, and commit points.
- **Design choice, a process lesson**: the prompts are worded as open questions
  ("Did Lilly and NVIDIA announce…? If not, say so") rather than ones that assume the
  brief's claims ("When did Lilly launch TuneLab?"). A prompt that assumes the claim
  invites the search tool to confirm whatever the brief already believes.
- The plan treats every Perplexity answer as a lead only. The original document is what
  gets saved and registered, and any citation that does not say what Perplexity claimed
  is to be logged in `research/ai-error-log.md`.
- Added decisions D14 (drafting waits for `/assess-sources` plus the student's approval)
  and D15 (commit and push at each milestone; repository private until submission) to
  `research/decision-log.md`. Updated `PROJECT_CONTEXT.md` and
  `research/rubric-self-assessment.md`.

### Where AI output was helpful

- Mapping each search prompt to the specific claim and gap it is meant to settle, so
  every result has a place in the verification matrix.

### Where verification or correction was needed

- None in this segment. No research was run, so there was no AI output to check.

### Closing summary

- **Completed**: setup pushed and confirmed in sync; research plan written; this entry;
  milestone commit and push (see below).
- **Next**: the student runs Phase 1 prompts (1A–1D) in Perplexity and saves the original
  sources into `sources/`, then Claude runs `/add-sources`. The student reads
  `READING_A_CASE.md`.

---

## Session 2026-12-14, 00:03–00:21 EST, Claude Code (Opus 5.5): research milestone

*Time source: Claude Code transcript timestamps, converted from UTC.*

**Where we left off**: Setup and the research plan were pushed (`8aa26e0`); source collection was next.
**Plan**: Document the student's Perplexity and ChatGPT research, map it to the plan, retrieve and verify priority sources, register and assess them, reframe the dilemma, commit and push, then stop for approval. **No drafting.**

### Reported by the student (not observed by Claude)

- **Perplexity research**: the student ran comprehensive research in Perplexity, which produced an annotated bibliography: **24 core pre-decision sources (A1–A24), 14 supplementary (B1–B14), and a separate retrospective section** (Part C, 14 entries counted by Claude), plus verification notes (Part D), conflicts and gaps (Part E), and a retrieval priority list (Part F). The bibliography's header says it was prepared December 13, 2026. The prompts used are not in the repository.
- **ChatGPT independent review**: ChatGPT reviewed the bibliography and ran preliminary source checks; it located the FY2024 10-K IR page. **No copy of ChatGPT's review is in the repository**, so its findings could not be compared with Claude's.
- The student said the bibliography was saved as `research/perplexity-annotated-bibliography.md`.

### Observed / verified by Claude

- **The markdown file did not exist.** The bibliography was found as a PDF in `~/Downloads/` (saved 2026-12-14 00:02) and copied unchanged to `research/perplexity-annotated-bibliography.pdf`; a pointer note now sits at the `.md` path.
- **ChatGPT's 10-K identification is correct**: accession 0000059478-25-000067 is the FY2024 10-K, filed 2025-02-19.
- **Retrieval**: **13 of the 16 priority items** (15 listed sources plus Q3) were retrieved fully or partly, plus one unplanned release (B1), giving 14 sources checked. **Not retrieved (3)**: A7 (McKinsey; timed out), A19 (Reuters; 401), A20 (Fierce; 403).
  - investor.lilly.com and lilly.gcs-web.com blocked every automated request (403), so A1, A3 and A5 came from syndicated or partner copies.
  - SEC.gov blocks automated requests without a contact email. **None was sent** (privacy), so the 10-K and Q3 release were read through a web-fetch tool and SEC's XBRL API, and only partially.
  - **A second attempt at A19/A20 via syndicated copies was refused by Claude Code's permission system as unauthorized access.** It was not attempted again by any other route.
- **Verification**: see `research/source-verification.md`. Headline findings:
  - Verified: the lab's "**up to** $1 billion" over five years is a ceiling; TuneLab's "over $1 billion" is the **cost of the data**, not new spending; Ricks's and Rau's titles; A22's 21/24 Phase I and 4/10 Phase II; MELLODDY figures; FY2024 and Q3 2025 financials.
  - **New**: the FDA draft guidance explicitly excludes AI used "in drug discovery".
  - **On 2026-01-12** the supercomputer was announced and under construction, not confirmed operational. The lab had just been announced. TuneLab had been operating since Sept 2025 with "about a dozen" startups (Lilly-sourced).
  - The federated **architecture** is corroborated; **security** is not demonstrated by any source found.
  - Independent journalism mostly relays Lilly's own facts. The genuinely independent evidence is about the field, not about Lilly.

### Where AI output was wrong (logged in `research/ai-error-log.md`)

| Entry | Tool | What |
|------|------|------|
| E02 | Perplexity | Attributed a **co-host's** line ("AI has not been all that helpful at that step") to Ricks |
| E03 | Perplexity | Silently tidied Ricks quotations (A11) |
| E04 | Perplexity? | "volume" vs. "volumes" in the A5 Ricks quote. **Unresolved**: the Lilly copy was unreadable |
| E05 | Perplexity | Misdescribed MELLODDY's metric as a "median gain" |
| E06 | Perplexity | Labeled an interested author (A24, Powerhouse Biology) as independent |
| E07 | Web-search tool | Gave a wrong PDF link for the A5 release (it was B1) |
| E08 | **Claude** | The research plan asked for post-decision (Feb 2026) materials without flagging hindsight |
| E09 | Perplexity | Said no launch-period TuneLab membership figure exists; its own source A16 gives one |
| E10 | **Claude** | Typed a wrong summary count again (after E01). Counts are now computed from tables |

**Lesson for the report**: Perplexity's "[VERIFIED]" label on the A5 quote, and its confident attributions on A10, did not survive contact with the source text. The most serious error (E02) is one the kit's quoting rules name explicitly: attributing a venue's words to the subject.

### Process notes
- `/add-sources` normally asks the author about each file. Here metadata was taken from the sources themselves, because the student asked for an end-to-end run. **Student: spot-check the registry.**
- Copyright: journalism, vendor and podcast material is committed only as notes with short excerpts; full copies are in git-ignored `sources/_restricted/` (D18).
- Dilemma reframed per the student's instruction (D16); a draft central question is in `case-config.yaml` for the student to edit (D17).

### Closing summary
- **Completed**: retrieval, verification, registry (26 core entries: T1 7 / T2 7 / T3 12), assessment (**YELLOW**), all research records updated, milestone commit and push.
- **Not done**: no drafting (awaiting approval, D20); 7 targeted Perplexity searches and 5 manual retrievals listed in `research/research-plan-coverage.md`.
- **Next**: student reviews the assessment and decides; student saves A19, A20, A7 and the financial PDFs.

## Session 2026-12-14, 00:23–00:31 EST, Claude Code (Opus 5.5): follow-up source investigation

*Time source: Claude Code transcript timestamps, converted from UTC. The conversation was compacted at 00:30 EST.*

**Key prompt (student, summarized)**: Find 8 to 12 more credible sources, published no later than 2026-01-12, on seven areas: analyst views of Lilly's AI capital allocation; NVIDIA dependency and lock-in; federated-learning privacy attacks; limits of AI drug discovery; R&D cost estimates after 2016; competitor AI strategies; organizational and cultural barriers. For each, give title, author, date, URL, findings, affiliations, limits and relevance, and separate general-industry from Lilly-specific evidence. No invented sources; report gaps honestly.

### Observed / verified by Claude
- Web searches, then direct fetches of each candidate page. **11 sources** were checked against fetched text (title, authors, date, findings): F01–F11 in `research/followup-sources-2026-12-14.md`.
- **All 11 are general industry, technical or regulatory evidence. None is evidence about Lilly.**
- Area coverage:
  - Areas 2, 3 and 5 are well covered.
  - Area 4 adds one academic review.
  - Areas 6 and 7 rest on two journalist accounts of Sanofi's CEO.
  - **Area 1 (independent analyst views of Lilly) found nothing usable before the cutoff.**
- **Not added**: a *Clinical Therapeutics* 2019 interview study (journal page returned 403, so title and authors unverified); competitor material from company or consulting sources; aggregator blogs.
- **Affiliations**: several were not on the fetched pages and come from Claude's recollection. They are marked as such in the report and need checking before use.
- These are **candidates**, not registered sources; registry and assessment unchanged pending the student's decision.

### Where AI output was wrong
| Entry | Tool | What |
|------|------|------|
| E11 | **Claude** | Carried a PMC link as Bender & Cortés-Ciriano "Part 1"; the page is Part 2 |
| (not logged as an error) | Web-search results | Gave Wouters et al.'s **pre-correction** median; the 2022 correction was found and the corrected figure ($985.3M) used |

### Closing summary
- **Completed**: follow-up report; gap tracker (G10, G11, G12 now partly closed; G15 still open; counts recomputed: Open 7 · Partly closed 8 · Closed 5); research-plan coverage updated; E11 logged; milestone commit and push.
- **Not done**: no drafting (still awaiting approval, D20); the sources are not registered; Part 1 of Bender & Cortés-Ciriano and the RAND underlying paper were not read.

## Session 2026-12-14, 00:31–00:45 EST, Claude Code (Opus 5.5): registration and targeted verification

*Time source: Claude Code transcript timestamps, converted from UTC.*

**Key prompt (student, summarized)**: Approved moving forward with the Additional Sources document. Perplexity has reached its usage limit, so research continues with Claude Code and ChatGPT. Approved decisions:
- register the 11 sources;
- retain YELLOW provisionally;
- keep 2026-01-12 as the decision date;
- exclude the Jan 13 fireside chat from the Main Case;
- Ricks as protagonist, Rau as supporting executive, Fuchs as technical stakeholder (subject to verification);
- stop broad discovery;
- a new central question (D21).

Ten research requirements:
- verify affiliations from the sources;
- separate abstract-only from full-text evidence;
- do not present general federated-learning attacks as TuneLab vulnerabilities;
- compare R&D cost estimates by method without merging them;
- separate NVIDIA ecosystem dependency from Lilly-specific switching costs;
- document the missing analyst commentary;
- keep unresolved claims in the debt tracker;
- preserve AI errors;
- resolve the financial-filing and executive-interview requirements before recommending (the last sentence of the instructions arrived truncated).

### Observed / verified by Claude
- **Affiliations and disclosures read from the sources** for F02–F09 (arXiv PDFs, PMC pages, Europe PMC metadata).
  - **F06 had been mislabelled INDEPENDENT.** Bender lists AstraZeneca R&D and declares shares in two AI drug-discovery firms (E12).
  - Other recollections were incomplete but not wrong (E15).
- **New full texts:**
  - F02 (and found it is peer-reviewed, ICS '25).
  - F03.
  - F04 (peer-reviewed version, *J. Cheminform.* 2025-03-26, CC BY).
  - F09 (the RAND paper itself: 2019 dollars, 8.1% cost of capital).
  - A14 (DiMasi 2016) now has a checked abstract.
- **Copyright (D18):**
  - CC-licensed papers and press releases were committed in full: F01, F02, F03, F04, F06, F07, F09.
  - F05, F08, the journalism and the Fuchs transcript are notes, with full copies in `_restricted/`.
  - 37 planned excerpts were matched against the full texts by script before the notes were written.
- **Executive interviews:**
  - Found **A25**, a 24-minute interview with Thomas Fuchs dated 2025-09-04 (EDITED publisher transcript). It covers governance (an "AI registry" with risk review), build-vs-buy and chemist buy-in. All company claims.
  - Found **A26** (pharmaphorum, appointment, 2024-10-09).
  - Fuchs's title was already verified in A3.
  - **Rau's own voice was not found**: McKinsey (A7) timed out on two URLs. A Brazilian interview returned 403.
- **Financial filing:** still no T1 PDF. annualreports.com returned 404; Lilly IR 403; SEC needs a contact email that Claude will not send.
- **New records:**
  - `research/rd-cost-comparison.md`
  - `research/evidence-boundaries.md`
  - Registry section F01–F11, A25, A26: 39 core entries, T1 14 / T2 14 / T3 11, computed by script.
  - Assessment update: overall independent share 0.43, Lilly-specific 0.18; YELLOW retained.
  - `verification-debt.yaml` VD01–VD14.
  - Matrix C23 (23 claims, computed).
  - Decisions D21–D28.

### Where AI output was wrong
| Entry | Tool | What |
|------|------|------|
| E12 | **Claude** | Labelled F06 INDEPENDENT from recollection; its author has AstraZeneca and AI-startup interests |
| E13 | **Claude** | Advised reporting incomparable R&D cost estimates "as a range"; the student's requirement 5 caught it |
| E14 | **Claude** | Typed a page range for DiMasi from memory; caught on re-reading before commit |
| E15 | **Claude** | Incomplete affiliation recollections for F03 and F04 |
| (not logged) | Claude | Took Fuchs's middle initial "J." from search-result titles into `case-config.yaml`; removed before commit because no fetched source shows it |

**Lesson for the report**: every affiliation that came from memory was either incomplete or, in one case, wrong in a way that changed the independence label. Reading the author block and the conflict-of-interest statement took minutes and changed a classification. Recollected metadata is a lead, not a record.

### Closing summary
- **Completed**: requirements 1–9; the executive-interview part of requirement 10 for Fuchs.
- **Not resolved (requirement 10)**:
  - The T1 financial filing (VD03, blocking under the kit's gate).
  - Rau's own interview (VD11).
  - Both need the student's browser.
- **Not done**: Additional Sources drafting has not started; this session stopped after the research records so the student can review them first.
- **Verifier**: author and verifier were the same session for everything above.

## Session 2026-12-14, 00:46–00:47 EST, Claude Code (Opus 5.5): assignment compliance question

*Time source: Claude Code transcript timestamps, converted from UTC.*

- **Prompt (student)**: "i want to ask you have you been following this pdf"
- **Action**: Claude re-read the whole 12-page assignment PDF (text extracted locally) instead of answering from memory.
- **Finding**: Setup and process followed the PDF. Three gaps against it were found:
  - analyst perspectives for the Main Case;
  - market size for the Supplement;
  - session times missing from the log.

  Claude also had been applying a starter-kit gate (a saved financial PDF) that the PDF does not require.
- **Lesson**: the controlling document should be re-read at milestones, not recalled. This led to the compliance checklist (next session).

## Session 2026-12-14, 00:49 EST (start), Claude Code (Opus 5.5): compliance milestone

*Time source: Claude Code transcript timestamp of the student's prompt, converted from UTC. End time: see the commit for this milestone. The commit time records when the work was saved, not when the session started.*

- **Where we left off**: follow-up sources registered; YELLOW retained; the student asked whether Claude had been following the PDF.
- **Objectives (student)**:
  - make the repository comply with the PDF;
  - correct the log;
  - targeted research on analyst perspectives and market size;
  - reassess gaps against the PDF rather than the kit;
  - commit and push;
  - ask about READING_A_CASE.md before drafting.
- **Tools**: Claude Code (Bash, file tools, web search, direct HTTP fetch); one web-fetch subagent (McKinsey; failed); GitHub REST API (public template trees, unauthenticated).
- **Major actions**:
  - **PDF copy and checklist**:
    - Copied the PDF unchanged to `assignment/`; SHA-256 matches the Downloads original; git-ignored (D31).
    - Wrote `assignment/assignment-compliance.md`: 84 requirements from §§1–3 and the §3.2 checklist, each with page, type, file, status, evidence, action and approval flag. Added §D (kit safeguards that are not blockers) and §E (genuine blockers).
    - Added the milestone rule to `CLAUDE.md` and `PROJECT_CONTEXT.md` (D30).
  - **Log times**: added from transcript timestamps for every Claude Code session. Pre-repository ChatGPT work: "Exact session time not recorded". Git commit times not used.
  - **Template provenance**: compared the first commit's 93 files by content hash. All 93 are byte-identical to the course template; 46 differ from or are missing in the upstream kit. Recorded in `assignment/template-provenance.md`. **Not confirmed** until the student checks GitHub (D32).
  - **Analyst perspectives**:
    - Deloitte, March 2025 (A27, INTERESTED): R&D returns of 5.9%, but 3.8% without GLP-1s. Its 2026 edition was excluded as probably post-cutoff.
    - Lilly's Q3 2025 call (A30): no AI-related term appears in the transcribed call, and none of the 14 analysts' questions was about AI. Reported as an absence, not as an analyst conclusion.
  - **Market size**: IQVIA deck, August 2025 (A29). A forecast of $2.4Tn by 2029 at list prices, kept separate from measured items. IQVIA R&D release (A28): $102Bn is *funding*, not R&D spend. **No credible estimate of the AI-drug-discovery market** (vendor estimates diverge, methods paywalled). McKinsey (A31, four failed fetches) and CBO (A32, 403) are unverified and must not be cited.
  - **Financial gate**: relaxed (D29). Filing-traced figures may be drafted; the missing PDF is a recorded retrieval limitation.
  - **Config, registry and tracker**: Fuchs added as second supporting executive; tool path added. Registry now 45 entries (T1 15 / T2 17 / T3 13), computed by script. Debt tracker VD15–VD18 added; VD03 and VD07 reclassified. Decisions D29–D34.
- **Verification activities**: 32 quoted phrases in the new evidence file matched against source texts by script (0 missing). Analyst question topics re-read from the transcript. Commit and entry counts computed by script.
- **Corrections**: E16 (a commit count typed from memory: 9, actually 7); E17 (incomplete topic list for the analysts' questions). Both caught before commit.
- **Not done**: no drafting. READING_A_CASE.md confirmation pending (R13).
- **Next steps**:
  - student confirms reading READING_A_CASE.md, then Additional Sources;
  - student checks the template "generated from" line;
  - student supplies the Canvas file names before export.
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 01:00 EST (start), Claude Code (Opus 5.5): Additional Sources draft

*Time source: Claude Code transcript timestamp of the student's prompt (06:00:59 UTC), converted to EST. The session continued after an automatic context compaction. End time: see the commit for this milestone. The commit time records when the work was saved, not when the session started.*

- **Where we left off**: compliance milestone committed (f806e45); the student was asked to confirm having read READING_A_CASE.md.
- **Objectives (student)**:
  - confirm reading READING_A_CASE.md (the student confirmed it in the prompt);
  - draft the Additional Sources document, target 4,000–4,500 words, with:
    - all sources used, with URLs, dates and descriptions;
    - quotations by theme;
    - a quantitative table and a timeline;
    - conflicting evidence, limitations and unresolved questions;
    - the AI disclaimer.
  - check the draft against the compliance checklist and run a claim-by-claim self-check;
  - update the records; commit and push; stop before the Main Case.
- **Tools**: Claude Code (Bash, file tools); the local Swift PDF extractor; Python scripts for tracing and counting. No web access was used in this session.
- **Key prompt** (student): "I approve proceeding with the Additional Sources document … Prioritize quality and relevance rather than forcing all 45 registered sources into the document … Stop after Additional Sources and provide the complete document for my review." The prompt ended with a truncated word ("The").
- **Major actions**:
  - **Draft**: wrote `case-study/Lilly_Additional_Sources.md` with 32 of the 45 registered sources, chosen for relevance.
    - Company-specific and industry evidence are separated.
    - Every row and quotation carries an independence or claim-type label.
    - [A25] (Fuchs) is in indirect speech; the [A10] machine-transcript convention is stated.
  - **Word count**: the first draft ran to 5,456 words, above the PDF maximum of 5,000.
    - Overlapping sections were condensed (§§1, 2, 6, 7.2, the front matter and the bibliography's unused list). No evidence item was removed.
    - Final count: 4,963 words, counted by script, excluding URLs and markdown symbols.
- **Verification activities**: all same-session (self-check).
  - **Quotations**: 58 quoted spans in §§1–7 traced by script to the source files, including restricted copies. Five did not match at first, and all five were resolved by hand:
    - two PDF ligature losses ("eld" for "field");
    - one thin-space encoding difference;
    - one capitalised heading;
    - one phrase that was not a quotation, so its quotation marks were removed.
  - **Figures**: 144 numeric tokens checked for presence in the source and research files; none missing. This shows each figure appears in a source, not that it is used in the right context.
  - **Author names and titles**: author names, titles and the Huang title checked against the source texts. The 23-of-859 figure was checked in F04.
  - **Claims**: claim-by-claim read of §§2, 6 and 7 against the sources. Three overstatements found and fixed (E23).
  - **Compliance**: checked against PDF §2.3 and §2.3.3, and checklist rows R13, R23, R24, R37–R40 and R65.
- **Corrections** (E18–E24, all caught before commit):
  - author initials typed from memory (Jacobson, Mulcahy);
  - MELLODDY date;
  - the course name, assumed as "Digital Transformation";
  - a hindsight leak in the cutoff note itself;
  - overstated claims;
  - a quote-tracing script that paired quotation marks across lines and reported 79 false mismatches.
- **Useful outputs**:
  - the draft document;
  - matrix rows C24–C31;
  - debt items VD19–VD21;
  - updated compliance statuses (R13 DONE; R37–R40 DRAFTED).
- **Follow-up fix** (second commit): a final read-through found three bibliography titles typed from recollection (E25) and lower-case description openings; both corrected.
- **Not done**: no Main Case work. No independent verification.
- **Next steps**: three decisions for the student:
  - review and approve the Additional Sources document, or ask for changes;
  - decide whether 4,963 words is acceptable against the 4,000–4,500 target (it is within the PDF's 3,000–5,000);
  - then the Main Case opening options (R25).
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 01:12 EST (start), Claude Code (Opus 5.5): Additional Sources revision and Main Case plan

*Time source: Claude Code transcript timestamp of the student's prompt (06:12:52 UTC), converted to EST. End time: see the commit for this milestone. Commit times are not session times.*

- **Where we left off**: Additional Sources draft committed (98f3c78, 51abc6f) and presented for review.
- **Objectives (student)**:
  - Make 13 revisions after a document-level review that the student carried out with ChatGPT.
  - Record that review accurately, separating factual errors from interpretive and writing items.
  - Update the records; commit and push.
  - Present three Main Case openings, an outline and word counts, built around three classroom alternatives. No drafting; no Supplement or Teaching Note.
- **Tools**:
  - Student: ChatGPT for the document-level review. Its output is not in the repository; the items were relayed by the student.
  - Claude Code: Bash, file tools and Python scripts. No web access this session.
- **Key prompt** (student): "I approve it conditionally, subject to the following revisions … Do not log every editorial recommendation as a factual AI error."
- **Major actions**:
  - Revised `case-study/Lilly_Additional_Sources.md`:
    - absence claims scoped to the sources reviewed;
    - FDA scope corrected;
    - every interview quotation attributed to its named transcript, with one A10 quotation turned into a paraphrase;
    - §5.1 independence column added;
    - Phase I/II benchmarks and the authors' caveats added;
    - 9% comparison removed;
    - "differing emphases" framing for the executives' remarks;
    - threefold market claim removed;
    - MELLODDY relabelled, checked in A23: partner-company authors plus two Owkin employees;
    - cost table reconciled;
    - bibliography re-checked;
    - "Author's analysis" labels added.
  - Length went from 4,967 to 4,685 words, by script.
  - Wrote `research/document-review-2026-12-14.md`, which classifies all 13 items:
    - factual errors: items 2, 3, 5 and part of 12, logged as E26–E28;
    - interpretive or evidence-scope: items 4, 6–10;
    - writing: items 1, 11, 13 and the rest of 12.
  - Wrote `research/main-case-plan.md`: three opening options, outline, word counts, draft discussion questions and neutrality checks.
- **Verification activities** (same session):
  - 48 quoted spans in §§1–7 traced by script; 1 unmatched at first, a thin-space encoding difference.
  - 135 numeric tokens checked; 1 not found at first, "1,756.2", which the source prints without a comma.
  - All 32 bibliography entries matched to in-text citations.
  - Bibliography titles checked against the source files.
  - Quoted phrases in the Main Case plan traced: all found; the one flagged differs only in capitalisation.
- **Corrections**: E26–E28 from the review. E29 (citation markers silently dropped inside a quotation) and E30 (my own phrase put in quotation marks) were introduced by the revision and caught before commit.
- **Records updated**:
  - matrix notes C18–C20;
  - VD20 still open; VD21 resolved by removal;
  - decisions D35 and D36;
  - checklist rows R23, R25, R37–R40, R43, R45 and R48;
  - annotations in `source-verification.md` and `market-and-analyst-evidence.md`.
- **Not done**:
  - Audio checks; no audio access this session.
  - Independent verification.
  - Main Case drafting.
- **Next steps**:
  - The student confirms the revised Additional Sources document.
  - The student chooses an opening and approves the outline.
  - Then Main Case drafting, section by section.
- **Verifier**: author and verifier were the same session. The document-level review by the student and ChatGPT read the draft, not the sources.

## Session 2026-12-14, 01:22 EST (start), Claude Code (Opus 5.5): Main Case, Section 1

*Time source: Claude Code transcript timestamp of the student's prompt (06:22:39 UTC), converted to EST.*

- **Where we left off**: Additional Sources revised (485751e); three opening options presented.
- **Student decisions** (D37):
  - Additional Sources approved for progression to the Main Case, subject to final verification.
  - **Opening A** chosen: the January 12, 2026 announcement. Openings B and C are to be used later in the narrative: the October results for business position, and Ricks's November remarks for scientific uncertainty.
  - Approved structure: eight sections, about 2,550 words.
  - No invented scene, setting, conversation or thoughts.
  - The link between TuneLab, the supercomputer and the lab is to be labelled as analytical interpretation.
  - The student's message was pasted and ended mid-sentence ("Clearly label this relationship as analytical interpretation"); any later text was not received.
- **Tools**: Claude Code (Bash, file tools, Python). No web access.
- **Major actions**: wrote `case-study/Lilly_Main_Case.md` with a header, a precise integrity note and **Section 1 only** (265 words; target 250). The PDF's Main Case prompt requires section-by-section drafting with a pause after each section, so drafting stopped there.
- **Verification** (same session):
  - Six quoted spans traced to the A5, A3 and A11 source files.
  - The release was searched for any statement on cost split, IP ownership or success measures: none found, which supports "left … unanswered".
  - Interval counts checked: October 9, 2024 to January 12, 2026 is fifteen months; November 19 to January 12 is about eight weeks.
- **Corrections before commit** (not logged as AI errors; caught in drafting):
  - "physicians" was a loose paraphrase of the source's "medicine"; changed to the source's wording.
  - An ellipsis was placed where nothing was omitted; the exact wording was restored.
- **Next step**: student feedback on Section 1, then Section 2.
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 01:25 EST (start), Claude Code (Opus 5.5): Main Case, Section 1 revision and Section 2

*Time source: Claude Code transcript timestamp of the student's prompt (06:25:26 UTC), converted to EST.*

- **Student decisions**:
  - Section 1 approved with minor revisions:
    - drop "under the dateline of";
    - prose instead of lists;
    - explain wet and dry labs in plain language;
    - paraphrase Ricks's November remarks;
    - keep facts separate from the decision framing.
  - Section 2 specified: six required elements; no implied allocation of GLP-1 revenue to AI; no comparison of annual R&D with the five-year ceiling; the earnings-call absence must not be read as investor indifference.
- **Tools**: Claude Code (Bash, file tools, Python); one web search; one direct HTTP fetch (Finviz copy of the Q3 release).
- **Major actions**:
  - **Section 1 revised**: 300 words, prose. The November remarks are now paraphrased, with the transcript named. The case question is presented as the case's framing.
  - **Section 2 drafted**: 344 words. Covers FY2024 figures; R&D at 24.4% of revenue (author's calculation); Q3 growth and guidance; Mounjaro and Zepbound (57% of the quarter's revenue, author's calculation); Deloitte's 5.9% vs 3.8%; the two "$1 billion" figures; the earnings-call absence, without interpretation.
  - **GLP-1 evidence gap closed**:
    - The repository held no verified product revenue. The only figures came from the Motley Fool's LLM-generated "Takeaways", which misspell Zepbound ("Zepan") and were **not used**.
    - A web search found syndicated copies of the Q3 release. The search summary's figures were **not used**.
    - The full release was fetched from Finviz, saved as `sources/financial/2025-10-30_Lilly_Q3-2025-results_release.txt` (press release, D18), and Q3 was moved from T2 to T1. The figures were read from its revenue table.
- **Verification** (same session):
  - Nine quoted spans traced to source files.
  - Nine Q3 figures matched to the release text.
  - Both calculations re-run by script.
  - Section word counts computed by script.
  - Registry tier counts recomputed: T1 16, T2 16.
- **Records**:
  - matrix C32–C33 (33 claims);
  - VD22 (GLP-1 class link; partly resolved by the release's description of Mounjaro as "a GIP/GLP-1 dual receptor agonist"; Zepbound unsourced);
  - VD23 (wet- and dry-lab definitions from general knowledge).
- **Process note**: after one write, the draft file on disk had been changed by something other than these edits: prose had become bullet lists. The cause was not identified. The sections were rewritten as prose, and a later check found no bullet lists left. A partial edit had also duplicated a phrase; it was fixed in the rewrite. Neither is a factual AI error, so neither is in the error log.
- **Next step**: student review of Sections 1–2, then Section 3 (leadership and organizational transformation).
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 01:30 EST (start), Claude Code (Opus 5.5): Main Case, Sections 1–2 revision and Section 3

*Time source: Claude Code transcript timestamp of the student's prompt (06:30:33 UTC), converted to EST.*

- **Objectives**: apply the student's revisions to Sections 1–2; attempt verification of the Ricks quotation (VD02) and Zepbound's mechanism (VD22) against primary sources; draft Section 3.
- **Student decisions**: Sections 1–2 approved conditionally, with a revision list (D38). Section 3 specified: leadership, the CAIO role, structure, talent, cross-functional work, the discovery operating model and accountability; no assumed reporting lines, resistance, governance mechanisms, culture or outcomes.
- **Tools**: Claude Code (Bash, file tools, Python); two web searches; one attempted HTTP fetch (refused).
- **Key prompts**: the student's revision list and Section 3 specification (pasted message).
- **Major actions**:
  - **Section 1**:
    - "Every experiment would train the models" removed. The release's continuous learning system is now described as an aim, not a working system.
    - The closing paragraph now poses the dilemma as questions on capital, build versus partner, reorganization, evidence of value and proprietary data.
    - 301 words.
  - **Section 2**:
    - 57.4% used throughout.
    - Deloitte's figures labelled as industry-level estimates, not Lilly's returns.
    - The phrase "the problem AI promises to address" replaced with balanced wording.
    - Research-process phrases removed ("in the text reviewed", "the sources reviewed", "the filings reviewed").
    - The earnings-call sentence now states only what the transcript records.
    - 337 words.
  - **Section 3 drafted**: 335 words. Executive roles from A12, A1 and A26. Fuchs's account from A25 is paraphrased, because that source is EDITED, and is labelled as management's description. Gaps are framed as management questions in a labelled author's analysis.
  - **Verification attempts**:
    - Web searches located candidate pages: Lilly's own copy of the Jan 12 release, the FDA's 2023 Zepbound approval release, and Lilly's Zepbound approval release.
    - A curl fetch of those pages was **refused by the Claude Code permission system**. It was not retried by any other route. The search-result summaries were not used as evidence.
    - VD02 and VD22 stay open.
- **Useful outputs**: revised §§1–2; new §3; matrix C34–C37; VD24–VD25.
- **Corrections**:
  - A draft sentence said Lilly's financial statements report R&D "as a single expense line". That is inaccurate: acquired IPR&D is a separate line. Caught before commit and reworded to rest on the Q3 release only (C37). Not logged as an AI error because it never left the working draft. The student may choose to log it.
  - A recheck of "AI did not come up" in the Q3 call transcript found four "AI" strings. All four were page navigation, an advertisement or the publisher's disclaimer, not the call. The absence finding stands (C30).
- **Verification activities** (same session):
  - 15 quoted spans in §§1–3 traced to source files: all matched.
  - 57.4% recomputed.
  - Word counts by script.
  - Zero bullet lists in the document.
  - YAML parsed: 25 items.
  - Matrix status counts recomputed: 37 claims.
- **Next steps**:
  - Student review of §§1–3.
  - To close VD02 and VD22, the student saves Lilly's Jan 12 release and an FDA or Lilly Zepbound page into `sources/`, or allows the fetch.
  - Then Section 4.
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 09:22 EST (start), Claude Code (Opus 5.5): Main Case, Section 4

*Time source: Claude Code transcript timestamp of the student's prompt (14:22:30 UTC), converted to EST.*

- **Objectives**:
  - cut Section 1 to 300 words;
  - verify the Ricks quotation against Lilly's PDF;
  - resolve VD22 from the FDA label;
  - record the caught R&D error;
  - draft Section 4.
- **Tools**: Claude Code (Bash, file tools, Python); curl fetches of the two URLs the student supplied.
- **Key prompts**: the student's pasted instruction list ("Resume from commit 4d51ddb…").
- **Major actions**:
  - **FDA label**: downloaded (39 pages) and saved as F12, a US government-hosted document. It confirms Zepbound contains tirzepatide, "a GIP receptor and GLP-1 receptor agonist". VD22 resolved. §2 now says Zepbound is the same molecule as Mounjaro (346 words). F12 is added to the registry and to the Additional Sources source list.
  - **Lilly PDF**: the server returned an "Access Denied" page. A retry via Lilly's HTML page and mirror was refused by the Claude Code permission system and not attempted otherwise. VD02 stays open.
  - **Section 1**: cut to 300 words.
  - **Section 4 drafted** (451 words):
    - TuneLab: terms, federated design, vendor and count claims, with attribution;
    - the supercomputer: no cost or date given; Ricks's machine-transcript remark flagged as such;
    - the lab: links to the supercomputer and TuneLab;
    - a labelled author's interpretation of complementarity and of NVIDIA's presence at every layer (VD26).
  - **Records**:
    - E31 recorded (R&D classification).
    - VD24 and VD25 retained as directed.
    - VD19 open.
    - Matrix C38–C40.
    - D39.
- **Verification activities** (same session):
  - 11 quoted spans in §4 traced to source files.
  - Word counts by script.
  - YAML parsed: 26 items.
- **Next steps**: student review of §4; student saves Lilly's 2026-01-12 PDF to close VD02; then Section 5.
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 09:26 EST (start), Claude Code (Opus 5.5): Main Case, Section 5

*Time source: Claude Code transcript timestamp of the student's prompt (14:26:00 UTC), converted to EST.*

- **Objectives**: draft Section 5 (scientific, technological and governance tensions) after Section 4's conditional approval.
- **Tools**: Claude Code (Bash, file tools, Python). No web access.
- **Key prompts**: the student's pasted instructions ("Section 4 is conditionally approved…").
- **Major actions**:
  - Section 5 drafted (431 words) from sources already registered:
    - A22, A10, A13 (validation);
    - A16, F03, F04, A12, A5 (data and IP);
    - A25 (adoption);
    - B1, A23, F01, F02 (differentiation and dependence).
  - Undocumented risks are framed as questions. Lock-in is not asserted.
  - VD02 annotated with the student's report of ChatGPT's reading of Lilly's copy ("our volume of data"). Not verified here.
- **Useful outputs**: Section 5; matrix C41; VD27; decision D40.
- **Corrections** (during drafting, before commit):
  - A quotation's capital letter had been changed to lower case; restored.
  - NVIDIA's collaborators were described as "AI drug-discovery companies"; reworded to what B1 states.
  - An inference about Lilly setting its own validation standard was reworded as an open question.
- **Verification activities** (same session):
  - Four quoted spans in §5 traced. The BCG quotation was checked by reading the passage, because the PDF text extraction drops the "fi" ligature.
  - Word counts by script.
- **Word-count reconciliation**: the earlier "1,590" was the whole-document count, including title, header and disclaimer. The sections then summed to 1,432. Now: sections 1,863; document 2,027.
- **Next steps**: student review of Section 5, then Section 6.
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 09:39 EST (start), Claude Code (Opus 5.5): Main Case, Sections 6–8 and completion audit

*Time source: Claude Code transcript timestamp of the student's prompt (14:39:54 UTC), converted to EST.*

- **Objectives**:
  - write Section 6 (three alternatives);
  - complete the Main Case (Section 7, the decision; Section 8, five discussion questions);
  - audit the whole document.
- **Tools**: Claude Code (Bash, file tools, Python). No web access.
- **Key prompts**: the student's pasted instructions ("Section 5 is approved subject to the previously identified qualifications…").
- **Major actions**:
  - Section 6: 406 words. Three alternatives given parallel treatment, labelled as classroom constructs.
  - Section 7: 91 words. Returns to Ricks; adds Hudson's "You don't delegate the revolution" [F10] so that discussion question 4 has a basis in the case.
  - Section 8: five questions, revised from the plan drafts.
  - Approved Sections 1–5 were not rewritten.
- **Corrections** (before commit):
  - "regulators had raised concern" → France's competition authority (one regulator, F01).
  - "the supercomputer was still being built" → "had not been reported as operational" (C17).
  - "no AI-discovered Lilly medicine had reached patients" → attributed to Ricks's own account [A10].
  - "but not unlimited time" removed, as an unsupported interpretation.
  - Hudson paraphrase narrowed to delegation of AI strategy.
  - Discussion question 2 relied on a Rau phrase not quoted in the case; reworded to TuneLab's data cost [A1].
- **Verification activities** (same session; self-check):
  - 33 quoted spans: 32 matched by script; the BCG quote matched by reading (PDF ligature).
  - 23 citation IDs, all present in the Additional Sources list.
  - Word counts by script: sections 2,494; document 2,668.
  - No bullets; no "reportedly" or "analysts say".
- **Useful outputs**: complete Main Case draft; matrix C42; VD28; decision D41; compliance R26–R32 and R63–R68 set to DRAFTED.
- **Next steps**: student review of the complete Main Case; then the Technical Supplement (after the student's go-ahead).
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 09:44 EST (start), Claude Code (Opus 5.5): Technical Supplement

*Time source: Claude Code transcript timestamp of the student's prompt (14:44:00 UTC), converted to EST.*

- **Objectives**:
  - Record the student's Main Case final-edit list.
  - Draft the Technical Supplement (~1,200 words) for MBA readers.
- **Tools**: Claude Code (Bash, file tools, Python). One web search (Gefion). One curl fetch of the Novo Nordisk Foundation release.
- **Key prompts**: the student's pasted instructions ("The complete Main Case is conditionally approved…").
- **Major actions**:
  - The Main Case revisions were recorded, not applied, as D42; they will be applied at the final editing pass.
  - Technical Supplement drafted: 1,227 words in sections, 1,375 in the document. It has eight sections:
    - R&D economics and market;
    - the drug development lifecycle;
    - AI and foundation models;
    - federated learning and privacy;
    - accelerated computing;
    - the competitive landscape;
    - validation;
    - glossary.
  - New source F13 (Gefion), a press release committed in full (D18); added to the registry and to the Additional Sources list.
- **Corrections** (before commit):
  - "NVIDIA dominates this market" was unsourced; reworded to what F01 states.
  - The incretin glossary entry wrongly cited F12; now marked as general background, with the Q3 "incretin portfolio" phrase.
  - A term was shown in quotation marks as if quoted; it is now italics.
- **Verification activities** (same session):
  - 9 quoted spans traced. The IQVIA "$2.4Tn by 2029" was confirmed on page 4 of the restricted deck.
  - All citation IDs are present in the Additional Sources list.
  - Word counts by script.
- **Records**: matrix C43–C44; VD29 (general-background passages); VD30 (Supplement independent verification); D42–D43; compliance R33–R36 and R69 set to DRAFTED.
- **Next steps**:
  - Student review of the Supplement.
  - Final editing pass (D42).
  - Independent verification (VD19, VD28, VD30).
- **Verifier**: author and verifier were the same session.

## Session 2026-12-14, 09:48 EST (start), Claude Code (Opus 5.5): final editing pass

*Time source: Claude Code transcript timestamp of the student's prompt (14:48:58 UTC), converted to EST.*

- **Objectives**:
  - Apply the D42 Main Case revisions.
  - Resolve VD29 with authoritative sources.
  - Qualify the market-size statement.
  - Check consistency across the three documents and their word limits.
  - Prepare an independent-verification brief.
- **Tools**: Claude Code (Bash, file tools, Python). curl fetch of four FDA "Drug Development Process" pages (US government work).
- **Key prompts**: the student's pasted instructions ("The Technical Supplement is conditionally approved…").
- **Major actions**:
  - **Main Case, all eight D42 items applied**:
    - Alternative C now carries coordination, accountability and implementation costs.
    - Sanofi given context (Hudson's "AI Fight Club", from F10), with the limit of the comparison stated.
    - BCG's AI-native pipeline count distinguished from Ricks's "machine-driven discovery" standard.
    - The FDA exclusion clarified: discovery candidates still pass preclinical testing and trials (F14).
    - The lab start now uses the release's wording ("expected to begin … early this year").
    - The Ricks A5 statement paraphrased (VD02 resolved).
  - **Supplement**:
    - Lifecycle, phases, IND, NDA and the regulatory point now cite FDA (F14).
    - ML definition from A13; foundation model and fine-tuning from F01.
    - Market-size statement qualified.
    - Trimmed to fit the 1,500 limit, counted including citation IDs.
  - **New source F14** (FDA pages, content dated 2018-01-04) added to the registry and to the Additional Sources list.
  - **Brief written**: `research/independent-verification-brief.md`.
- **Corrections** (before commit):
  - First Sanofi wording ("made AI a personal priority … group he called a 'Fight Club'") was checked against the article and reworded to its text ("what he calls his 'AI Fight Club'").
  - "Sanofi had not published measured results" was an unverified absence claim; narrowed to "the press account describes … not measured results".
  - F01 glossary wording ("reused") went beyond the source; corrected.
  - Phase 3 size made exact (300 to 3,000).
- **Verification activities** (same session; self-check):
  - Quotes traced: Main Case 33 (BCG by reading; ligature); Supplement 12.
  - Citation IDs in all three documents checked against the source list. A7, A19 and A20 in Additional Sources are named as not retrieved, as before.
  - Key figures compared across documents; no conflicts found.
  - No post-boundary dates.
  - Word counts (tokens incl. IDs and URLs): Main Case 2,909; Supplement 1,480; Additional Sources 4,853.
- **Next steps**:
  - Student approval.
  - Independent verification in a fresh session per the brief.
  - Disclaimers, exports and report afterwards.
- **Verifier**: author and verifier were the same session. This pass is not independent verification.

## Session 2026-12-14, 09:53 EST (start), Claude Code (Opus 5.5): independent verification and submission preparation

*Time source: Claude Code transcript timestamp of the student's prompt (14:53:20 UTC), converted to EST.*

- **Objectives**:
  - Phase 2: independent verification, with corrections.
  - Phase 3: report draft, README, disclaimers, PDF exports, pre-publication audit, assignment review.
  - Phase 1 had already been completed in commit 7343535.
- **Tools**:
  - Claude Code (Bash, file tools, Python, Swift).
  - Three independent general-purpose AI subagents with no drafting context, run as verifiers.
- **Key prompts**:
  - The student's pasted instructions ("All three substantive deliverables are approved for finalization…").
  - The verifier prompt in `research/independent-verification-brief.md` §5.
- **Major actions**:
  - **Verification pass 1** (`research/verification-report-2026-12-14.md`):
    - Examined 125 quotes, 243 citations, 38 figures and 39 URLs (6 returned 403).
    - Found 17 problems, 4 of them material.
    - Each material finding was checked by Claude against the sources before fixing.
    - Corrections committed as 602b919.
  - **Pass 2** (`research/reverification-report-2026-12-14.md`):
    - 13 fixed, 4 partly fixed.
    - 7 new findings introduced by the fixes, 1 of them material: a methodology note contradicting the new disclaimer.
    - Fixed in 01b0719.
  - **Pass 3** (`research/reverification-2-report-2026-12-14.md`):
    - 10 of 11 fixed; F17 (word-count method) left to the author.
    - 1 minor new item: reports not yet committed. Closed by committing them.
  - **Errors logged**: E32–E37, from pass 1.
  - **Records updated**:
    - VD04 removed (claim withdrawn).
    - VD19, VD27–VD30 annotated.
    - C17 revised.
  - **Disclaimers**: the "DRAFT" headers were replaced with classroom disclaimers stating AI verification, not human review.
  - **README**: case overview and navigation added above the kit README.
  - **Two-page report**: drafted in `research/two-page-report.md`, with sections 3 and 4 (part) left for the student.
  - **PDF exports**: rendered with a scratchpad converter (Python markdown-to-HTML, Swift HTML-to-PDF) into `exports/`, under provisional names.
  - **Pre-publication audit**:
    - No secrets, `_restricted` files or the assignment PDF in tracked files or anywhere in history.
    - Tracked full texts are press releases, US government works or openly licensed papers.
    - The only email addresses in sources are published author and press contacts.
    - Commit metadata carries the student's university email: a student decision.
- **Corrections**:
  - A report-draft list put a pass-2 finding among the pass-1 material findings; corrected.
  - A converter edit accidentally deleted the paragraph handler; restored and tested.
- **Verification activities**:
  - Three independent AI passes, as above.
  - Same-session quote trace after each round.
  - Word counts three ways (markdown tokens, raw `wc -w`, PDF text).
- **Word-count finding**:
  - Additional Sources is 4,952 tokens in markdown (URLs counted as one word each), but about 5,200–5,400 words in PDF text extraction. The extra comes from wrapped URLs and table cells breaking words, and it varies with the layout.
  - Main Case (PDF 2,959) and Supplement (1,463) are within their limits on every count.
- **Next steps (student)**:
  - Decide whether to trim Additional Sources.
  - Supply the Canvas file names.
  - Write report sections, add the date, and export the report PDF.
  - Complete VERIFICATION_PLEDGE.md.
  - Decide on the commit email.
  - Authorize publication and test the link in an incognito window.
- **Verifier**: three independent AI sessions (not human). Author and corrector: this session.

## Session 2026-12-14, 10:13 EST (start), Claude Code (Opus 5.5): final submission preparation

- **Objectives**:
  - Trim Additional Sources by about 350–400 words of redundant commentary and confirm the PDF is under 5,000 words.
  - Run a targeted independent recheck of the trimmed document.
  - Accept the remaining general background definitions.
  - Prepare, but do not run, a Git-history email rewrite.
  - Show the report draft, the Pledge and a submission checklist.
  - List the six URLs that need a browser check.
- **Tools**:
  - Claude Code (Opus 5.5) in VS Code.
  - Two fresh Claude subagents, used for verification.
  - Python and Swift scratchpad tools, used for export and counting.
- **Key prompt**: "The three substantive deliverables are approved. Resume from commit 19d91b8. Proceed with final submission preparation…"
- **Major actions**:
  - **Additional Sources trim** (commit 5eb9c9e):
    - 381 words removed.
    - Cuts: summary detail, duplicate notes, the timeline "Type" column and four timeline rows duplicating §5, repeated limitations, and shortened §8 annotations.
    - Quotations unchanged.
  - **Recheck 1** (`research/reverification-3-report-2026-12-14.md`, fresh AI subagent):
    - No material findings; 8 minor, mostly small caveats the trim had removed.
    - Findings 1–5 and 8 restored.
    - Offsetting duplicate cuts made, and §7.2 turned into prose (commit 4273104).
  - **Recheck 2** (`research/reverification-4-report-2026-12-14.md`, another fresh AI subagent):
    - All six restorations landed; no new defects.
    - Two minor losses left to the student: [A10] is no longer in the timeline, and the F13 ownership detail now appears only in the Supplement and the Registry.
  - **Background definitions**: VD29 resolved, with the remaining items accepted as general background (D46).
  - **Email rewrite**: procedure prepared in `research/git-email-rewrite-procedure.md`. Not executed.
  - **Checklist**: `research/final-submission-checklist.md` written, with the six 403 URLs.
  - **Two-page report**: "What I checked" relabelled as Claude's scripted checks, so it does not read as human verification. The supercomputer wording aligned with the case. The rechecks added.
- **Useful outputs**:
  - **Final net trim**: 397 words.
  - **Additional Sources counts**:

    | Measure | Words |
    |---|---|
    | Markdown, word tokens | 4,555 |
    | Markdown, raw `wc -w` (inflated by table syntax) | 5,045 |
    | PDF text, whitespace words | 4,883 |
    | PDF text, word tokens | 4,803 |

- **Corrections**:
  - The first trim cut some caveats along with the repetition; the recheck caught this, and they were restored.
  - The report draft attributed Claude's scripted checks to the student in the first person; corrected.
- **Verification activities**:
  - Scripted quote-span comparison after each round: 79/79 unchanged.
  - ID resolution against §8.
  - PDF re-export and text count.
  - Two independent AI rechecks.
  - All of this is AI verification, not human verification.
- **Next steps (student)**: see `research/final-submission-checklist.md`.

### Continuation, same session (2026-12-14): student reflection and export fix

- **Student input**: the student supplied the report's §3 Reflection & Learning and the §4 "What I would do differently" text. Both were inserted verbatim, unedited.
- **Report layout**:
  - Nested lists folded into sentences, with no wording changed.
  - Header line breaks fixed.
  - Error count updated from 37 to 39.
  - A test render fits two pages at 11 pt. Still to come from the student: the date and the student's own note in §2.
- **Export defect found (E39)**:
  - The converter's point sizes were scaled by 4/3, so PDFs recorded as 11 pt were actually 14.7 pt.
  - Narrow table columns split IDs and labels, which inflated the PDF word counts.
  - Fixed the size and set column widths from content; the rendered font is confirmed at 11.0 pt.
  - All three PDFs re-exported; the text is unchanged.
- **Results**:

  | Document | Pages | PDF words (whitespace) | PDF words (word tokens) |
  |---|---|---|---|
  | Main Case | 5 | 2,955 | 2,955 |
  | Technical Supplement | 3 | 1,479 | 1,462 |
  | Additional Sources | 11 | 4,949 | 4,870 |

- **Trim omission logged (E38)**: some caveats the trim had cut were caught by the AI recheck and restored.
- **Flag for the student**: the reflection does not name ITEC-617 course themes explicitly (R79). Whether to add them is the student's decision.

### Continuation, same session (2026-12-14): revised reflection

- **Student input**: revised §3 Reflection & Learning, now naming ITEC-617 themes, and a revised "What I would do differently". Both inserted verbatim. The second section's two paragraphs were joined into the one bullet, with no word changes.
- **Date**: set to December 14, 2026, as the student instructed for submission today. It must be changed if submission is later.
- **Fit**: a test render fits two pages at a measured 11.0 pt, with about a fifth of page 2 left for the student's personal-verification note in §2. That note is left open until the student supplies the checks they actually performed.
- **Student instructions recorded**:
  - The three case documents are final and approved; they are not reopened.
  - No new verification cycle and no Git-history change without authorization.
  - The repository stays private.

### Continuation, same session (2026-12-14): rubric alignment of the report, human-verification workbook

- **Student input**:
  - The Canvas rubric descriptors for the four criteria.
  - Instructions: replace one general reflection sentence with the concrete "seven new problems" example, and add one real prompt from this log to §4.
- **Report changes**:
  - §3: the student's general sentence about correcting errors became the concrete example. Verification pass 1 found 17 problems; the corrections introduced 7 new ones, including the methodology note that contradicted the disclaimer.
  - §4 cites a verbatim prompt from the setup session (this log, lines 99–100).
  - §4 points the reader to this log.
  - §2: the description of the fix-checking passes was condensed, since §3 now carries the detail.
  - §2: E30 is now named as a fabricated quotation that was removed.
- **Fit**: tested with an 80-word stand-in for the student's verification statement. Two pages at a measured 11.0 pt.
- **Human verification**:
  - `research/human-verification-workbook.md` Round 1 has 13 checks of financial figures, with source line references.
  - The 10-K full text is not in the repository; the student must check it on SEC.gov.
  - No result has been recorded yet.
- **Case documents**: unchanged.

### Continuation, same session (2026-12-14): human verification, Rounds 1 and 2 recorded, Round 3 prepared

- **Objectives**: record only the checks the student personally reports; keep student confirmations separate from screenshot evidence; prepare Round 3 grouped by source.
- **Tools**: Claude Code (Opus 5.5); the student used SEC.gov, Lilly IR, the NVIDIA newsroom and other original source pages in their own browser.
- **Key prompts (student)**: "Wait for my personal confirmation before recording anything as human-verified"; "Record my personal confirmations separately from screenshot-supported evidence. Do not mark the optional podcast audio checks as verified unless I explicitly confirm listening to them. Retain any unresolved quotation discrepancies…"
- **Round 1 (financial), as reported by the student**:
  - R1-01 to R1-06 confirmed against the 10-K (Item 8, on SEC.gov) and the Q3 2025 release (Lilly IR). Eight screenshots saved under `research/human-verification-evidence/`.
  - R1-08 to R1-12 confirmed (Ricks quote, GIP/GLP-1 description, Mounjaro and Zepbound figures, the 57.4% recalculation).
  - R1-07: raised range confirmed; prior range kept PENDING at the student's request. R1-13 (full-release AI search) PENDING.
- **Round 2 (AI investments), as reported by the student**:
  - 17 checks recorded as confirmed by the student at source-group level (R2-01 to R2-06, R2-09 to R2-12, R2-14, R2-16 to R2-18, R2-23, R2-24, R2-27).
  - Four NVIDIA–Lilly release screenshots saved. A fifth image the student supplied ("Understand what Lilly is trying to build") was excluded: it is an explanatory diagram, not a page of any source.
  - PENDING: R2-07 (the NVIDIA copy shows "volumes", but the student has not confirmed it and Lilly's copy is unchecked, so VD02 stays open), R2-08, R2-13, R2-15, R2-19, R2-20 (carried into Round 3), R2-21, R2-22, R2-25, R2-26, R2-28, R2-32.
  - Audio checks R2-29 to R2-31: NOT VERIFIED; the student has not confirmed listening.
- **Round 3 (leadership, organization, executive quotations) prepared**: 23 checks (R3-01 to R3-23) in source groups H–O, plus R2-19 and R2-20 carried over. Expected passages were rechecked against the repository copies before hand-off (pharmaphorum lines 98–111 match).
- **Verification activities by Claude**: line references and recalculations only. None of this is human verification, and none is recorded as such.
- **Case documents**: unchanged.
- **Next steps**: the student works through Round 3; record only confirmed results; then Rounds 4–6, the 80-word statement and the Pledge explanation.

### Continuation, same session (2026-12-14): Round 3 recorded, Round 4 prepared

- **Student input (verbatim)**: "I have personally reviewed Sources H through O for Round 3. Record my confirmations against R3-01 through R3-23 where supported by my review. Distinguish personal confirmation from screenshot evidence, and retain any inaccessible sources or unresolved discrepancies." The student also asked for one consolidated checklist of every outstanding item after Round 6.
- **Recorded**:
  - R3-01 to R3-13 and R3-15 to R3-22 (21 checks), plus R2-19 and R2-20, recorded as confirmed by the student at source-group level.
  - No screenshots were supplied for Round 3, so these confirmations rest on the student's statement alone; the workbook says so.
  - No discrepancy and no inaccessible source were reported.
- **Kept pending, with the reason**: R3-14 (a search of the case PDFs) and R3-23 (the no-invention reading of the Main Case). Both check the case itself, so the statement about Sources H–O does not cover them.
- **Round 4 prepared**: 27 checks in groups P–Y (BCG/Jayatunga, FDA draft guidance, FDA drug-development steps and Zepbound label, cost-per-drug estimates, Deloitte, Jacobson, IQVIA, MELLODDY, privacy research, competition and portability), plus a label test (R4-27).
  - Claude traced each expected passage to the local source copy or extracted PDF text, with page or line, and checked case PDF page numbers.
  - The dollar years were confirmed in the sources: 2018 (Wouters), "2019 $ US" (RAND), 2013 (DiMasi abstract).
- **Flagged for the student**:
  - R4-12: the Supplement says the FDA "describes five steps", but the repository copy holds Steps 1–4 only; the student is asked to check the live FDA page.
  - DiMasi [A14] was read only as an abstract.
- **Case documents**: unchanged.

### Continuation, same session (2026-12-14): finalization

- **Student instruction (summary)**: stop the round-by-round workflow, as the personal source review is complete. Consolidate all outstanding items in one table, keeping human, AI and unresolved status separate. Investigate R4-12 on the FDA website. Complete the consistency checks. Finalize the report and prepare the Pledge. Generate the four PDFs. Run the compliance check and the sensitive-information audit. Do not invent human evidence; keep the repository private.
- **R4-12**: an AI web fetch of the FDA's live page (the old URL returns 404; current page under /learn-about-drug-and-device-approvals/) found five steps, Step 5 being "FDA Post-Market Safety Monitoring". The Supplement is correct; no change was made.
- **Consistency checks** (author and verifier were the same session):
  - 39 key figures and dates compared across the three documents and the report; no conflicting variants.
  - Every cited ID resolves in the Additional Sources bibliography.
  - The AI disclaimer is present in all three documents.
  - Checksums of the documents were taken before and after the checks: unchanged.
- **Record correction**: the workbook said "VD02 is unresolved", but `verification-debt.yaml` records VD02 as resolved by paraphrase. The workbook now says what is actually open: R2-07 awaits the student's confirmation, the quotation matches NVIDIA's copy, and the student's screenshot shows it.
- **Round 4**: no check is recorded as human-verified, because no per-check results were reported. Rounds 5 and 6 were not run as human rounds.
- **New file**: `research/final-verification-status.md`, with the consolidated status, 17 outstanding items, and a statement-by-statement Pledge guide.
- **Report**: a 76-word §2 statement was drafted from recorded checks only, **pending the student's approval**. Exported to `exports/Poudel_ITEC617_Lilly_0_Two-Page_Report.pdf`: 2 pages, measured 11.0 pt.
- **Pledge**: header and open-items table pre-filled from the records. It is **not signed**, and the checkboxes are left to the student.
- **Sensitive-information audit**:
  - No keys, tokens or passwords in tracked files.
  - The personal email and the assignment PDF are not tracked; restricted texts were never committed.
  - The 12 screenshots show source content only: 3 viewed, all 12 scanned for metadata.
  - Still public on publication: the commit author email `[university email]` in history, and one local path in this log (line 75).
- **Case documents**: unchanged.

### Continuation, same session (2026-12-14): submission files

- **Student decisions**:
  - Approved the §2 personal verification statement as drafted.
  - Directed that all disclosed verification limitations be retained.
  - Supplied the Canvas file names.
  - Chose to protect the university email before publication: noreply guidance requested, no rewrite until explicitly authorized.
  - Repository stays private.
- **Actions**:
  - The four PDFs were renamed with `git mv`; their content is unchanged.
  - The Pledge's two placeholder rows were completed as factual disclosures. Signature and checkboxes are left to the student.
  - Compliance R49 and R52 marked done; checklist step 5 done.
  - The rewrite procedure's commit count was updated.
- **Checks**:
  - The report header URL matches the `origin` remote.
  - The "generated from" template label **cannot be confirmed by Claude**: the repository is private and Claude has no authenticated GitHub access. File-by-file evidence (93 of 93 identical to the course template) is in `assignment/template-provenance.md`. The student must check this on GitHub.
- **Not done**: no history rewrite and no publication.

### Continuation, same session (2026-12-14): commit-email history rewrite

- **Student authorization (verbatim)**: "I authorize rewriting the commit history solely to replace my university email with this noreply address."
- **Student decisions during the rewrite**:
  - Homebrew was not installed, so the authorized installation could not run; the student chose Git's built-in `filter-branch` instead.
  - The address was also found in the text of two record files, where Claude had written it in commit 7440606 (error E40); the student chose to replace it there as well.
- **Actions**:
  - Backups created outside the repository (`~/CaseStudy/backups/`): a mirror clone, a verified bundle, a folder copy, old hashes, the old tree hash and PDF checksums.
  - Future-commit email set to the noreply address.
  - Rewrite run; force-pushed with an explicit lease against the old head (38245fd); local `refs/original` backup refs deleted.
- **Verification before pushing**:
  - 38 commits.
  - Author and committer names, dates and messages identical.
  - Per-commit file listings compared: only `ai-usage-log.md` and `research/final-verification-status.md` changed, in 2 commits, one line each.
  - All four PDFs byte-identical.
  - The address absent from all metadata, messages and file contents.
- **After the push**: GitHub and local both at 36e10c7. The student's `git status` and `git pull` (run by Claude, after the push) showed clean and up to date. The repository is still private.
- **Records**: D47 (with the old → new hash table), E40, checklist step 6, compliance R61.

### Continuation, same session (2026-12-14, 16:15 EST onward, from the transcript timestamp): final pre-submission audit

- **Objectives**: a final audit, acting on ChatGPT's review of the four PDFs. Reconcile the error count; qualify the cost-of-failure claim; check the personal statements; improve page numbering and breaks where safe; README for the professor; consistency and compliance; privacy; export validation. Keep the repository private; no history rewrite.
- **Tools**: Claude Code (Opus 5.5); scratchpad export tools (new variants add page numbers, PDF titles and the report link); PDFKit checks for links and metadata.
- **Changes**: see D48.
  - Technical Supplement: one sentence qualified (sources F08 and F09 checked).
  - Report §2: error count 40, with E40 identified as a privacy error. To keep two pages, Claude tightened two sentences it had drafted.
  - All four PDFs regenerated.
  - README rewritten at the top.
  - One home path removed from this log.
- **Corrections during the session**:
  - The longer error-count sentence pushed the report to three pages, the third blank.
  - Claude's first shortening described E24 as "79 of 85 correct quotes". The error log shows the spans were mostly prose fragments, so this was changed to "spans" before committing.
- **Verification**:
  - The exported PDFs' text was diffed against the previous exports: the only differences are page numbers and the intended edits.
  - Page counts are unchanged (5, 3, 11, 2). The report measures 11.0 pt, with no blank pages.
  - All README links resolve.
  - Privacy scan: no university or personal email in files, history or PDF metadata; no secrets.
  - Author and verifier were the same session.
- **Not done**: the Pledge was not modified (signature date flagged to the student); no visibility change; nothing submitted.

### Continuation, same session (2026-12-14, 16:21 EST, from the transcript timestamp): final corrections

- **Student instruction**: approved the final audit and asked for three corrections only:
  - report §2 heading changed to "Errors identified during verification";
  - the error-log sentence changed to "I directed Claude to maintain an error log documenting 40 AI errors identified through student review, scripted checks and independent AI verification";
  - "December 14, 2026" added beside the existing Pledge signature ("I explicitly authorize this date addition only").
- **Actions**: the three corrections were applied exactly as worded; the rest of each sentence is unchanged, and the signature and attestations are untouched.
- **Layout adjustment, no text change**: the new sentence pushed the report's last line onto a third page. Because no other text could change, the report's top and bottom margins were reduced from 0.75 in to about 0.69 in (54 pt to 50 pt).
- **Result**: 2 pages, no blank page, body text measured at 11.0 pt, repository link clickable.
- **Not modified**: the reflection, the verification statement and attestations, the Main Case, the Technical Supplement and Additional Sources.

### Continuation (2026-12-15, 09:56 EST, from the transcript timestamp): professor's tips email checked

- **Objectives**: check the project against the professor's email of tips (use the 12/12 PDF; use current starter-kit documents; §3.2 checklist; §4 tips; rubric).
- **Tools**: Claude Code (Opus 5.5); git; a fresh clone of the course template.
- **Verification**:
  - Every starter-kit file the project did not edit is byte-identical to the current course template (last updated 2026-12-12). The 8 edited files match the template's current versions as they were at repository creation.
  - At 10:19 EST, the instructions PDF downloaded from Canvas was found byte-identical to the one used throughout.
- **Result**: no changes. Reading the announcement and the Canvas page itself are the student's to confirm.

### Continuation (2026-12-19, 20:36 EST, from the transcript timestamp): GitHub Actions failures fixed; screenshot evidence page

- **Student instruction**: fix the repeatedly failing Lint Markdown and Validate Links workflows without changing academic content, findings, statistics, citations, PDFs or the Pledge; keep history; do not disable the workflows; show changes before committing. At 20:45 EST: approved, and asked to post the human-verified screenshots.
- **Tools**: Claude Code (Opus 5.5); portable copies of markdownlint-cli 0.48.0 and lychee 0.24.2 in the session scratchpad; curl; the GitHub public API (full CI logs need sign-in, so both failures were reproduced locally).
- **Root causes**:
  - Lint: 235 violations. Among them, a real display defect: 22 rows of workbook Rounds 2–3 had a stray empty cell, so GitHub hid the "Student confirmed" results. Error-log rows E18–E24 and registry rows F12–F14 were missing cells.
  - Links: 32 failures. Only one was a dead link: the old FDA drug-development address (404). One was a URL truncated inside a verbatim press release; 30 were sites blocking automated requests (SEC, Lilly IR, ACS, RAND, Perplexity, Claude).
- **Changes**:
  - Table cells realigned. Empty cells were inserted where values were missing, not invented.
  - Extra blank lines and duplicate top-level headings fixed. The Main Case change is one trailing blank line only.
  - The workbook's FDA link was updated, with the old address noted.
  - Two lint rules (bare URLs, adjacent quotations) were turned off, because fixing them would rewrite citations.
  - `.markdownlintignore` keeps the Pledge and two verbatim releases unchanged.
  - `.lycheeignore` lists the bot-blocking sites with reasons.
  - The link-check action was updated to v2.9.0 (lychee 0.24.2); checkout and setup-node were updated; markdownlint was pinned.
  - New `research/human-verification-evidence/README.md` displays the 12 existing screenshots, each with the workbook checks that cite it.
- **Corrections during the session**: Claude's first draft of the screenshot page called R2-07 student-confirmed. The workbook records it as pending (VD02), and this was corrected before committing.
- **Verification**:
  - Local lint and link checks both exit 0.
  - Without the ignore file, only the three protected files fail. A planted error and a known dead URL still fail the checks.
  - Ignoring pipes, `#` and whitespace, the text of every edited file is unchanged apart from the FDA link line.
  - The Pledge, `exports/`, Additional Sources and Technical Supplement are untouched.
  - Author and verifier were the same session.
- **Open**: the Lilly IR links could not be confirmed live by script; they need a browser check. CI results on GitHub's servers may differ from local results.
- **Follow-up (2026-12-19, from the transcript)**: the first CI run after the push passed Lint Markdown and failed Validate Links. The student pasted the job summary, which Claude could not read without signing in. All 11 failures came from bot-blocking of GitHub's cloud servers:
  - FDA.gov redirected the runner to an "abuse-detection-apology" page, which returned 404;
  - BioPharma Dive and claude.ai/code returned 403.
  Every FDA and BioPharma Dive URL returned 200 from a normal connection. `.lycheeignore` now also skips www.fda.gov and biopharmadive.com, and the claude.ai rule was widened. FDA label files on accessdata.fda.gov are still checked.
