# Research Plan: Source Collection Phase

**Prepared**: 2026-12-13, by Claude Code, for the student's approval and use
**Scope**: source discovery and collection only. **No drafting** until `/assess-sources`
has run and the student has approved proceeding (decision-log D14).
**Closes gaps in**: `research/gap-tracker.md` (G01–G16)
**Verifies claims in**: `research/verification-matrix.md` (C01–C14)

---

## Ground rules for using Perplexity

1. **A Perplexity answer is a lead, never a source.** Open every link it cites, save
   the original (the press release, filing, transcript, or article) into `sources/`, and
   register the original. Never register Perplexity's summary, and never quote from it.
2. **Check that the citation says what Perplexity claims it says.** Search engines with
   AI summaries routinely attach a real link to a statement the page does not contain.
   Each time that happens, log it in `research/ai-error-log.md` (type MISATTRIBUTION or
   FABRICATION, caught by SOURCE-CHECK). These entries are valuable evidence for the
   two-page report.
3. **Prompts are worded as open questions.** None of them assumes that TuneLab, the
   co-innovation lab, or the January 12 date are real or correct, because a leading
   prompt invites the tool to agree with you. If a search contradicts the brief, the
   brief changes.
4. **Note the date of every source relative to January 12, 2026.** Material from after
   that date can describe outcomes the protagonist could not have known. Keep it, but
   tag it, because it belongs in an epilogue or the Supplement, not in the decision
   narrative.
5. **Record how independent each source is.** Lilly material is COMPANY. NVIDIA material
   is INTERESTED (vendor and partner), not independent confirmation of Lilly's claims.

### Saving sources

| Source type | Save to | Preferred format | Processing status |
|-------------|---------|------------------|-------------------|
| Press releases, company pages | `sources/news/` | Save the page as PDF, or copy the text into `.md` with the URL and date at the top | VERBATIM |
| SEC filings, earnings releases or decks | `sources/financial/` | PDF from SEC EDGAR or Lilly IR | VERBATIM / EXTRACTED |
| Earnings call or conference transcripts | `sources/transcripts/` | Official or published transcript text | VERBATIM if official |
| YouTube or podcast transcripts (NotebookLM or Whisper) | `sources/transcripts/` | `.md` with the URL, date, speakers, and tool used | **ASR**: quotations need the bracket convention; never claim verbatim |
| Analyst or industry reports | `sources/reports/` | PDF | EXTRACTED |
| Paywalled articles (WSJ, FT, Bloomberg via AU library) | `sources/news/` | Full text through AU library access if possible; otherwise excerpts (T2) | VERBATIM (T1) or partial (T2) |

**Filename convention**: `YYYY-MM-DD_Publisher_Short-Title.ext`, for example
`2026-01-12_Lilly-IR_NVIDIA-co-innovation-lab.pdf`.

---

## Phase 1: Confirm the case exists as framed (P1, blocks everything)

**Goal**: dated primary sources for each initiative component and for the decision
moment. If any of these fails, stop and revisit scope (decision-log D03, D04) before
collecting anything else.

### 1A. Lilly–NVIDIA co-innovation lab (G01 → C09, C10, C11, C12)

> **Prompt 1A-1.** Did Eli Lilly and NVIDIA announce a joint AI research lab or
> "co-innovation lab"? If so, give the exact date of the announcement, its official name,
> the investment amount, the duration, the location, and its stated purpose. Link to the
> original press release from Lilly's investor relations site or NVIDIA's newsroom, not
> only news coverage. If no such announcement exists, say so plainly.

> **Prompt 1A-2.** What was announced or discussed about Eli Lilly and NVIDIA during
> the J.P. Morgan Healthcare Conference in January 2026? List each announcement with its
> date and a link to the primary source.

> **Prompt 1A-3.** Find independent news coverage (Reuters, Bloomberg, WSJ, Financial
> Times, STAT News, Endpoints News, FierceBiotech) of a Lilly–NVIDIA AI lab or
> partnership announced in late 2025 or early 2026. For each article give the
> publication, author, date, and URL, and quote any outside analyst or scientist who
> commented.

### 1B. TuneLab (G02 → C06, C07)

> **Prompt 1B-1.** What is Eli Lilly's "TuneLab"? When was it launched, who can use it
> (internal teams, outside biotech companies, academics), and on what terms? Link to
> Lilly's original announcement and any official TuneLab website or documentation.

> **Prompt 1B-2.** How does Lilly's TuneLab handle data privacy and proprietary data
> from participating companies? Does it use federated learning or another technique?
> Cite only sources that describe the mechanism directly, such as technical
> documentation, the press release, or an interview with a Lilly executive. If no source
> describes the mechanism, say that.

> **Prompt 1B-3.** Find trade-press or independent coverage of Lilly's TuneLab (STAT
> News, Endpoints News, FierceBiotech, Nature Biotechnology, C&EN, BioPharma Dive),
> including any criticism or skepticism from biotech founders or researchers. Give the
> publication, date, author, and URL for each.

### 1C. AI computing infrastructure (G03 → C08)

> **Prompt 1C-1.** Has Eli Lilly announced building its own AI supercomputer or "AI
> factory"? Give the date, the hardware (vendor, GPU type, count), the stated scale,
> whether Lilly owns it or rents it, and the intended uses. Link to the original Lilly
> and/or NVIDIA announcement and to at least one independent news report.

### 1D. Decision moment (G01, G05 → C12)

> **Prompt 1D-1.** What did Eli Lilly CEO David Ricks say publicly about artificial
> intelligence, drug discovery, or NVIDIA between October 2025 and February 2026? List
> each appearance (conference, earnings call, interview, op-ed) with date, venue, and a
> link to a transcript or video.

**Phase 1 exit test**: each of C06, C08, C09, and C10 has at least one primary source
and at least one independent source saved in `sources/`, or the student has decided to
narrow the scope.

---

## Phase 2: Protagonist and supporting executive (P1–P2)

### 2A. David A. Ricks (G04, G05 → C02, C03)

> **Prompt 2A-1.** What is David A. Ricks's exact title at Eli Lilly and Company as of
> January 2026, and since when has he held it? Link to Lilly's leadership page and to
> the most recent proxy statement (DEF 14A) on SEC EDGAR.

> **Prompt 2A-2.** Summarize David Ricks's career path and education before becoming
> Lilly's CEO, with sources. Prefer an independent profile (Fortune, Forbes, WSJ, NYT,
> Bloomberg) as well as Lilly's official biography.

> **Prompt 2A-3.** Find full-length video or audio interviews with David Ricks (2025–2026)
> in which he discusses AI in drug discovery, technology investment, or partnerships with
> technology companies. Prioritize sources with an official transcript. For each, give
> the date, the host or venue, the length, and the URL.

### 2B. Diogo Rau (G06 → C04, C05)

> **Prompt 2B-1.** What is Diogo Rau's exact title at Eli Lilly, when did he join, and
> what did he do before Lilly? Link to Lilly's leadership page or another primary source.

> **Prompt 2B-2.** Find interviews, conference talks, or articles in which Diogo Rau
> discusses Lilly's AI strategy, TuneLab, AI infrastructure, or the partnership with
> NVIDIA (2024–2026). Give the date, venue, and URL for each, and say whether a
> transcript exists.

**Decision trigger**: if Phase 2 turns up little that Ricks said about AI in his own
words, bring it to the student before Phase 3. The protagonist choice (D04) may need to
change.

---

## Phase 3: Quantitative base (P2)

### 3A. Lilly financials (G07)

> **Prompt 3A-1.** From Eli Lilly's most recent 10-K and its Q4 2025 earnings release,
> give total revenue, R&D expense, and capital expenditures for fiscal years 2024 and
> 2025. Link directly to the filings on SEC EDGAR and the earnings release on Lilly's
> investor relations site.

> **Prompt 3A-2.** Find the transcript of Eli Lilly's Q4 2025 earnings call (early
> 2026). Did management discuss AI, TuneLab, NVIDIA, or computing investment? Quote the
> relevant passages and name the speaker for each.

### 3B. AI-specific investment (G08 → C11)

> **Prompt 3B-1.** Has Eli Lilly disclosed how much it is spending on artificial
> intelligence, its AI supercomputer, or its NVIDIA partnership? Cite only figures Lilly
> or NVIDIA stated directly, or that a named publication attributes to a named source.
> Separate disclosed figures from analyst estimates. If no figure has been disclosed,
> say so.

**Note**: if no figure has been disclosed, that is a finding, not a gap to fill with an
estimate. The case can make the lack of disclosure part of the capital-investment tension.

---

## Phase 4: Tensions and outside perspectives (P2)

### 4A. Scientific reliability: the independent counterweight (G09 → C13)

> **Prompt 4A-1.** What is the track record of AI-discovered drug candidates in clinical
> trials as of 2025–2026? Cite peer-reviewed analyses or reviews (Nature Reviews Drug
> Discovery, Drug Discovery Today, BCG or McKinsey analyses) with success rates by trial
> phase, and give publication dates.

> **Prompt 4A-2.** What are the main scientific criticisms or limitations of using
> large AI models for drug discovery, according to independent scientists or
> journalists? Give named sources, dates, and URLs, not a general summary.

### 4B. Partner dependency (G10 → C13)

> **Prompt 4B-1.** What risks have analysts or journalists identified in pharmaceutical
> companies depending on NVIDIA or other single technology vendors for AI computing?
> Include anything specific to Eli Lilly. Give named sources and dates.

> **Prompt 4B-2.** Besides NVIDIA, what other technology or AI partnerships has Eli Lilly
> announced in 2023–2026 (for example with AI drug-discovery startups or cloud
> providers)? Give the date and a primary source link for each.

### 4C. Proprietary data and competitive advantage (G11, G12 → C13)

> **Prompt 4C-1.** How are large pharmaceutical companies approaching the sharing of
> proprietary drug-discovery data for AI training, for example through federated-learning
> consortia such as MELLODDY or AI-model access programs? Name the companies, the
> initiatives, the dates, and the sources.

> **Prompt 4C-2.** Compare the AI drug-discovery strategies of Eli Lilly's main
> competitors (for example Novo Nordisk, Pfizer, Roche/Genentech, AstraZeneca, Sanofi)
> as of 2025–2026: partnerships, in-house computing, and stated investment. Give a primary
> source for each company's claims.

### 4D. Analyst perspective on Lilly specifically (G15)

> **Prompt 4D-1.** What have named equity analysts, industry analysts, or academic
> commentators said about Eli Lilly's AI strategy or its NVIDIA partnership? Give the
> person, their organization, the date, the publication, and the URL for each quote.

---

## Phase 5: Supplement context (P3)

> **Prompt 5-1.** What is the estimated market size and growth rate for AI in drug
> discovery? Give at least three estimates from different named research firms, with
> publication dates and methodology notes if available, and explain why the estimates
> differ.

> **Prompt 5-2.** Explain the following terms for an MBA audience and cite a
> vendor-neutral source for each: foundation model (in biology or chemistry), federated
> learning, AI factory or GPU supercomputer, in silico screening, and model fine-tuning.

**Caution**: market-size figures for "AI in drug discovery" vary by an order of
magnitude across firms. Use the range and name the firms; do not use a single number.

---

## Also to do (student)

- **G16**: export or paste the ChatGPT planning conversation into
  `research/chatgpt-planning-transcript.md`.
- Use AU library access to get full text of any WSJ, FT, or Bloomberg articles that
  Perplexity surfaces. Paywalled excerpts alone register as T2.
- Read `READING_A_CASE.md` before drafting begins (assignment §2.1).

---

## Stopping rule: when to call `/assess-sources`

Run the assessment once **all** of the following hold:

- [ ] Phase 1 exit test met
- [ ] At least 1 substantive source in the protagonist's own words (Phase 2)
- [ ] 10-K or earnings materials saved (Phase 3)
- [ ] At least 1 independent source on scientific reliability (4A)
- [ ] At least 6 substantive sources registered in total, covering all four assignment
      categories (executive interviews, financial, news, industry reports)

Then `/add-sources` → `/assess-sources` → the student reviews the GREEN / YELLOW / RED
verdict and **decides** whether drafting begins. Drafting does not start until that
approval.

---

## Commit points in this phase

Following assignment §2.5 and the student's standing instruction, commit and push after:
1. this plan (done with this commit),
2. Phase 1 sources registered,
3. the remaining sources registered,
4. `/assess-sources` completed and the student's decision recorded.
