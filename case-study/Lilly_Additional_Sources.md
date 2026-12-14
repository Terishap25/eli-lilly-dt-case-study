# The Algorithm and the Molecule: Eli Lilly's Strategic Bet on Artificial Intelligence

## Additional Sources and Evidence

*ITEC-617 Information and Technology, American University, Kogod School of Business, Fall 2026. Prepared by Terisha Poudel.*

> **DRAFT: AI-Assisted Case Study.** Compiled with AI assistance (Claude Code, Opus 5.5) using the Agentic AI Case Study Starter Kit v4.5.0, from sources registered in `sources/Source_Registry.md`. Quotes, data points and claims are being verified. Each quotation was matched by script to its source file, but by the same AI session that compiled the document: a draft check, not independent verification. Open items are in `verification-debt.yaml` and Section 7. Not a final version.

**Information cutoff: January 12, 2026.** Nothing published after that date is used, so readers face the decision as it stood that day.

---

## 1. How to read this document

This file is the evidence base for the Main Case and the Technical Supplement. Every source carries two labels:

- **Independence.** COMPANY (Lilly, or Lilly with a partner); INTERESTED (a commercial stake: vendor, consultancy, competitor); INDEPENDENT (no stake in how Lilly is portrayed).
- **Kind of claim.** MEASURED (happened and counted); FORECAST (a projection); CORPORATE ASSERTION (a company's untested description of itself); OPINION (a judgment).

Bracketed IDs such as [A5] refer to Section 8 and to `sources/Source_Registry.md`. **Company-specific and industry evidence are kept apart**: an industry finding is never a Lilly result.

---

## 2. Summary of the evidence base

**Sources used: 32.**
- **About Lilly (12):** Lilly's releases (including the joint release with NVIDIA), filings, earnings call and executive interviews (9); TuneLab's technology vendor (1); trade-press reports whose facts come from Lilly (2).
- **About the industry (20):** regulators (2); peer-reviewed or preprint research (12, one with a companion RAND release); analysts and data firms (3); a competitor's CEO as reported by two outlets (2); NVIDIA's same-day ecosystem release (1).

Thirteen further registered sources are not cited because they were not retrieved or could not be verified.

**The evidence can support:**
- Three Lilly announcements, documented from primary text: TuneLab (September 9, 2025); a supercomputer under construction (October 28, 2025); the NVIDIA co-innovation lab with up to $1 billion of joint investment (January 12, 2026).
- Lilly's scale and growth, from its 2024 annual report and third-quarter 2025 results.
- The views of David Ricks, Diogo Rau and Thomas Fuchs in their own words.
- The state of the field: early clinical results for AI-discovered molecules; four incompatible estimates of drug development cost; privacy weaknesses in shared models; a competition regulator's concern about dependence on NVIDIA software; no FDA guidance for discovery-stage AI.

**The evidence cannot support:**
- Any measured outcome of Lilly's AI programme. No Lilly AI-discovered drug has a reported clinical result, and no productivity or return figure has been published.
- Lilly's AI spending, which is not disclosed. The two "$1 billion" figures mean different things (Section 6).
- The security of TuneLab: no audit, threat model or test result is public.
- An independent analyst assessment of Lilly's AI strategy. None was found; no analyst asked about AI on Lilly's third-quarter call. Industry-level analyst views are available and labelled INTERESTED.

---

## 3. Chronological timeline (Exhibit 1)

| Date | Event | Type | Source |
|---|---|---|---|
| Feb 12, 2016 | DiMasi, Grabowski and Hansen estimate a mean capitalised pre-approval cost of $2,558 million per approved drug (2013 dollars) | Research | [A14] |
| Apr 2021 | Bender and Cortés-Ciriano argue that data, not algorithms, is the main limit on AI in drug discovery | Research | [F06] |
| Aug 29, 2023 | MELLODDY consortium (10 pharma companies, not Lilly) publishes cross-company federated-learning results | Research | [A23] |
| Jun 2024 | BCG authors report early clinical success rates for AI-discovered molecules | Research | [A22] |
| Jun 28, 2024 | French competition authority names the sector's dependence on NVIDIA's CUDA software as a concern | Regulator | [F01] |
| Jun 28, 2024 | Sertkaya et al. publish HHS-funded drug development cost estimates | Research | [F07] |
| Oct 9, 2024 | Thomas Fuchs reported as Lilly's first chief AI officer, to start later that month | Trade press | [A26] |
| Nov 11, 2024 | Sanofi CEO Paul Hudson warns of "AI washing" | Press | [F11] |
| Jan 2025 | FDA draft guidance on AI in regulatory decision-making; drug discovery is out of scope | Regulator | [A13] |
| Jan 2 and 7, 2025 | RAND study and release on drug development costs | Research | [F09] |
| Feb 19, 2025 | Lilly files its fiscal 2024 annual report (10-K), including an AI risk factor | Filing | [A12] |
| Mar 2025 | Deloitte, 15th annual pharma R&D returns report | Analyst | [A27] |
| Mar 26, 2025 | Krüger et al. show training molecules can be identified from published models | Research | [F04] |
| Apr 15, 2025 | IQVIA: biopharma funding $102 billion in 2024 | Analyst | [A28] |
| Jun 4, 2025 | Jacobson: AI-first molecules mostly act on established targets | Research | [A24] |
| Aug 27, 2025 | IQVIA forecasts global medicine spending of $2.4 trillion by 2029 | Analyst | [A29] |
| Sep 4, 2025 | Fuchs interview: build-versus-buy rule, AI registry, timeline caution | Executive interview | [A25] |
| Sep 9, 2025 | Lilly launches TuneLab, with a Rhino Federated Computing back end | Company | [A1], [A2], [A16] |
| Sep 12, 2025 | Semafor profile of Sanofi's CEO-led AI governance | Press | [F10] |
| Oct 28, 2025 | Lilly announces it "is building" an NVIDIA supercomputer; Ricks interview recorded around this date | Company | [A3], [A10] |
| Oct 30, 2025 | Q3 2025 results: revenue +54%; full-year guidance raised; no AI questions on the call | Filing / call | [Q3], [A30] |
| Nov 11, 2025 | Ricks podcast interview published (Cheeky Pint) | Executive interview | [A10] |
| Nov 19, 2025 | Ricks interview with T. Rowe Price: AI is at "early innings" | Executive interview | [A11] |
| **Jan 12, 2026** | **NVIDIA and Lilly announce an AI co-innovation lab, up to $1 billion over five years. Decision point** | Company / partner | [A5], [B1] |

---

## 4. Key quotations by theme (Exhibit 2)

**Quotation conventions.** Quotations from releases, filings and articles are verbatim from the source file named, with titles as printed. Three interview sources are not verbatim records and are marked where used: [A10] is an uncorrected machine transcript; [A11] a publisher transcript of undisclosed method; [A25] a transcript the publisher says was edited.

### 4.1 Strategy and the promise of AI

> "Combining our volumes of data and scientific knowledge with NVIDIA's computational power and model-building expertise could reinvent drug discovery as we know it. By bringing together world-class talent in a startup environment, we're creating the conditions for breakthroughs that neither company could achieve alone."
> — David A. Ricks, chair and CEO of Lilly, NVIDIA–Lilly joint release, January 12, 2026 [A5]

*Note:* this text is from NVIDIA's copy of the joint release. Lilly's own copy could not be retrieved, so any wording difference between the two is unchecked (verification debt VD02).

> "AI is transforming every industry, and its most profound impact will be in life sciences,"
> — Jensen Huang, founder and CEO of NVIDIA, same release [A5]

> "Lilly is shifting from using AI as a tool to embracing it as a scientific collaborator"
> — Thomas Fuchs, senior vice president and chief AI officer at Lilly, supercomputer release, October 28, 2025 [A3]

### 4.2 Scientific reliability: the leaders' own cautions

> "And here it's kind of I think we're it's early innings. We don't have big breakthroughs. But, you know, maybe someday I think we're investing in this Nvidia supercomputer to build, like, foundational models for science, which is a big training exercise. We have a lot of data that's not in the public domain."
> — David Ricks, T. Rowe Price *The Angle*, November 19, 2025 [A11]

*Note:* this is reproduced exactly from the publisher's transcript, including its disfluencies. It has not been checked against the audio.

Quotations from [A10] come from an uncorrected machine transcript; bracketed text would mark any correction, and none has been made.

> "I don't know of one that's come through the machine-driven discovery process, which is really machine plus human, that's made it to the clinic yet, but they're coming."
> — David Ricks, Cheeky Pint podcast, published November 11, 2025 [A10]

> "And today, I don't know, I would estimate we might know 10 to 15 percent of human biology."
> — David Ricks, same interview [A10]

Fuchs made two cautions in his September 2025 interview [A25]. *In indirect speech, because the publisher says the transcript was edited:*
- He said the industry was at a "tipping point", while conceding that examples of AI-designed drugs remain very few.
- He said AI generating and validating drug candidates from start to finish would not arrive in the next two or three years, and suggested ten years as a possible horizon.

### 4.3 Infrastructure and the NVIDIA partnership

> "The two companies will invest up to $1 billion in talent, infrastructure and compute over five years to support the new AI co-innovation lab."
> — NVIDIA–Lilly joint release, January 12, 2026 [A5]

> "it is building the most powerful supercomputer owned and operated by a pharmaceutical company"
> — Lilly, supercomputer release, October 28, 2025 [A3]

*Note:* "most powerful" is the company's own claim; no independent benchmark was found.

> "It is powered by more than 1,000 B300 GPUs on a unified networking fabric"
> — Lilly, same release [A3]

> "should be done by the end of the year, but building a supercomputer on-prem for us, really just to run proprietary drug discovery models."
> — David Ricks, Cheeky Pint, recorded around October 28, 2025 [A10]

*Note:* this is a machine transcript. Whether the supercomputer was finished by the January 12 cutoff is not established by any source dated before then.

> "the sector's dependence on Nvidia's CUDA chip programming software"
> — Autorité de la concurrence (French competition authority), June 28, 2024, listing a risk identified in the generative-AI sector [F01]

### 4.4 Data as the strategic asset, and data governance

> "As a 150-year-old medicine company, one of our most powerful assets is decades of data."
> — Diogo Rau, executive vice president and chief information and digital officer at Lilly, October 28, 2025 [A3]

> "Lilly has spent decades building comprehensive datasets for drug discovery. Today, we're sharing the intelligence gained from that investment to help lift the tide of biotechnology research,"
> — Daniel Skovronsky, M.D., Ph.D., "chief scientific officer, and president, Lilly Research Laboratories and Lilly Immunology," TuneLab release, September 9, 2025 [A1]

> "In return for access, selected biotech partners contribute training data, which fuels continuous improvement for the benefit of others in the ecosystem and ultimately patients."
> — Lilly, TuneLab release [A1]

> "In return, Lilly can refine its AI models and use data contributed by participating companies."
> — Gwendolyn Wu, BioPharma Dive, September 9, 2025 [A16]

> "Lilly TuneLab™ is Eli Lilly's new Federated AI program that lets biotechs securely run inference and fine-tune Lilly models on their own data - without moving data or IP."
> — Rhino Federated Computing (TuneLab's technology vendor), September 9, 2025 [A2]

*Note:* "securely" is the vendor's description. No security evidence is offered.

> "Molecules from minority classes, often the most valuable in drug discovery, are particularly vulnerable."
> — Krüger et al., *Journal of Cheminformatics*, March 26, 2025, on attacks that identify training molecules from published models [F04]

*Note:* three of the five authors are at AstraZeneca. The study tested published models, not TuneLab.

> "The algorithms and models utilized in AI systems may have limitations, including biases, errors, or inability to handle certain data types"
> — Lilly, Form 10-K for 2024, risk factors [A12]

### 4.5 Organisational transformation and culture

Fuchs described three practices in his September 2025 interview [A25]. *Indirect speech, from an edited transcript; these are his descriptions and have not been verified:*
- **Build versus buy.** Lilly's rule is to buy what speeds it up and build what sets it apart. What sets it apart is its decades of data, including data on molecules that failed.
- **An internal "AI registry".** It tracks what he called hundreds of AI projects. Depending on risk, projects are reviewed for compliance, legal and cybersecurity issues.
- **Winning over scientists.** Bringing chemists along in what he called a very traditional company takes consensus-building and plain explanation of what AI can and cannot do.

The leadership roles, in the sources' words:
- Fuchs's mandate, as reported at his appointment, covers "vision, strategic direction, and overall leadership of AI initiatives across Lilly, including drug discovery, clinical trials, manufacturing, commercial activities and internal functions." [A26]
- He works "alongside" Rau, who has been chief information and digital officer since 2021. Neither source states who reports to whom. [A26], [A12]

> "So we have really clean data that you can just train, off the shelf, open source LLM, and ask it to predict what will happen next."
> — David Ricks, on manufacturing data, T. Rowe Price, November 19, 2025 [A11]

### 4.6 Competitive positioning: how a peer governs AI

> "You don't delegate the revolution."
> — Paul Hudson, CEO of Sanofi, as reported by Semafor, September 12, 2025 [F10]

> "There is a lot of AI washing and CEOs talking about AI projects,"
> — Paul Hudson, Fortune Global Forum, as reported by Fortune, November 11, 2024 [F11]

These are a competitor's claims about his own company, not evidence about Lilly. Hudson rejects handing AI strategy to a chief digital officer; Lilly has both a chief information and digital officer (Rau) and a chief AI officer (Fuchs). The contrast is a discussion question, not evidence that either model works better.

### 4.7 Industry analyst perspectives

> "While promising technologies like robotic process automation and AI offer long-term potential for cost reduction, their upfront research and development costs are significant."
> — Deloitte Centre for Health Solutions, *Measuring the return from pharmaceutical innovation*, March 2025 [A27]

> "Because of the limited number of these molecules in clinical trials and the rapid evolution of the field, this is very much a preliminary analysis which, over time, will need to be confirmed."
> — Jayatunga et al. (BCG), *Drug Discovery Today*, June 2024 [A22]

> "the use of AI for the purposes of drug discovery is not in the scope of this guidance"
> — U.S. FDA, draft guidance, January 2025 [A13]

---

## 5. Quantitative evidence (Exhibit 3)

Figures are as reported. Units, dates and definitions differ, so figures in different rows should not be combined unless a note says they can be.

### 5.1 Lilly: company-specific figures (all COMPANY sources)

| Metric | Value | Type | Source |
|---|---|---|---|
| Revenue, 2024 | $45,042.7 million (2023: $34,124.1 million) | MEASURED | [A12] |
| R&D expense, 2024 (excluding acquired in-process R&D) | $10,990.6 million (2023: $9,313.4 million) | MEASURED | [A12] |
| Net income, 2024 | $10,590.0 million | MEASURED | [A12] |
| Revenue, Q3 2025 | $17,600.8 million, +54% year on year | MEASURED | [Q3] |
| R&D expense, Q3 2025 | $3,465.7 million, +27%; 19.7% of revenue | MEASURED | [Q3] |
| Full-year 2025 revenue guidance (October 30, 2025) | $63.0–63.5 billion, raised from $60.0–62.0 billion | FORECAST | [Q3] |
| Cost of data behind TuneLab's first models | "over $1 billion" (Lilly's estimate) | CORPORATE ASSERTION | [A1] |
| Molecules in TuneLab training data | "hundreds of thousands of unique molecules" | CORPORATE ASSERTION | [A1] |
| TuneLab models at launch | 16 (vendor figure) | CORPORATE ASSERTION | [A2] |
| TuneLab participants at launch | "about a dozen startups" (attributed to Aliza Apple, head of TuneLab) | CORPORATE ASSERTION, reported by press | [A16] |
| Supercomputer GPUs | "more than 1,000 B300 GPUs" | CORPORATE ASSERTION | [A3] |
| Supercomputer cost or completion date | Not stated | — | [A3] |
| Co-innovation lab commitment | "up to $1 billion" over five years, joint with NVIDIA, for talent, infrastructure and compute | CORPORATE ASSERTION (a planned commitment, not spending) | [A5] |
| AI spending disclosed in financial statements | None found | — | [A12], [Q3] |

### 5.2 Industry: AI in clinical development

| Metric | Value | Type | Independence | Source |
|---|---|---|---|---|
| Phase I success, AI-discovered molecules | 21 of 24 completed (80–90%), vs. historical industry averages of 40% to 55–65% | MEASURED (small sample) | INTERESTED (BCG authors) | [A22] |
| Phase II success, AI-discovered molecules | 4 of 10 (40%), about the historical average | MEASURED (small sample) | INTERESTED | [A22] |
| Failure from Phase 1 to approval, all drugs | "nearly 95%" | Cited figure | INTERESTED (author's firm) | [A24] |
| Safety and tolerability, AI-first vs. traditionally developed molecules | "90% vs. < 65%", which Jacobson says "trend towards improvement" | Cited figure | INTERESTED | [A24] |

### 5.3 Industry: the cost of developing a drug (Exhibit 4)

The four studies use different samples, base years and capital-cost rates. **They are not a range and must not be averaged.** Full comparison: `research/rd-cost-comparison.md`.

| Study | Estimate | Basis | Independence | Source |
|---|---|---|---|---|
| DiMasi, Grabowski and Hansen (2016) | Mean $2,558 million capitalised pre-approval cost per approved drug | 2013 dollars; 10.5% capital rate; confidential data from 10 firms; **abstract only read** | UNKNOWN | [A14] |
| Wouters, McKee and Luyten (2020, corrected 2022) | Median $985.3 million; mean $1,335.9 million | 2018 dollars; 10.5%; 63 drugs; public SEC data; excludes the largest firms | INDEPENDENT | [F08] |
| Sertkaya et al. (2024) | Mean $879.3 million, including failures and capital (range $378.7 million to $1,756.2 million by therapeutic class) | 2018 dollars; 11.0%; nonclinical costs imputed | INDEPENDENT (HHS-funded) | [F07] |
| Mulcahy et al., RAND (2025) | Median $708 million; mean $1.31 billion, 26% lower when two outliers are excluded | 2019 dollars; 8.1%; 38 drugs approved in 2019 | INDEPENDENT (Arnold Ventures-funded) | [F09] |
| Deloitte (2025) | Average cost per late-stage asset $2.23 billion | Top-20 company cohort; Deloitte's own method; not comparable with the above | INTERESTED | [A27] |

### 5.4 Industry: market and R&D context

| Metric | Value | Type | Independence | Source |
|---|---|---|---|---|
| Global medicine spending, 2029 | $2.4 trillion at list prices; 5–8% annual growth | FORECAST | INTERESTED (IQVIA) | [A29] |
| Global oncology spending, 2024 | $252 billion (forecast $441 billion by 2029) | MEASURED / FORECAST | INTERESTED | [A29] |
| Global obesity spending growth, 2025–2029 | +$50.7 billion (+201%) | FORECAST | INTERESTED | [A29] |
| Biopharma funding, 2024 (capital raised, not R&D spending) | $102 billion, up from $71 billion in 2023 | MEASURED | INTERESTED | [A28] |
| Novel active substances launched, 2024 | 65, down from 80 | MEASURED | INTERESTED | [A28] |
| Forecast internal rate of return, top-20 cohort, 2024 | 5.9%; 3.8% excluding GLP-1 drugs | FORECAST | INTERESTED (Deloitte) | [A27] |
| Average forecast peak sales per asset | $510 million; $370 million excluding GLP-1 drugs | FORECAST | INTERESTED | [A27] |
| Industry R&D-to-sales ratio | 11.9% (2008) to 17.7% (2019) | MEASURED | INDEPENDENT | [F07] |
| Executives reporting moderate or significant financial return from generative AI | 42% of 150 surveyed (autumn 2024) | Self-reported survey | INTERESTED | [A27] |
| Market size for AI-enabled drug discovery | **No credible estimate found** | — | — | Section 7 |

### 5.5 Industry: federated learning and data protection

| Finding | Type | Independence | Source |
|---|---|---|---|
| MELLODDY (10 pharma partners, not Lilly): federated training improved predictive performance for most partners, with "a saturating return" from added data | MEASURED | INDEPENDENT of Lilly | [A23] |
| Model updates shared in collaborative drug discovery can leak information about training data; mitigations reduce accuracy | MEASURED (preprint, public data) | INTERESTED (one author from MELLODDY's technology provider) | [F03] |
| Training molecules could be identified from published models; 23 of 859 identified at a zero false-positive rate in one setting | MEASURED | INTERESTED (AstraZeneca authors) | [F04] |
| Shared gradients can reconstruct training data (images and text) | MEASURED | INDEPENDENT | [F05] |

**Boundary:** none of these studies tested TuneLab. They show that the risk class exists, not that TuneLab is exposed to it.

---

## 6. Financial and analyst context

**Scale.** The lab's "up to $1 billion" over five years [A5] is shared with NVIDIA in undisclosed proportions. The whole amount equals about 9% of Lilly's 2024 R&D expense of $10,990.6 million [A12] (author's calculation). Revenue grew 54% in the third quarter of 2025 [Q3]. *Analytical assumption (author's):* the strategic risk may lie less in the money than in data, partners and attention.

**Two "$1 billion" figures.** TuneLab's "over $1 billion" is Lilly's estimate of what its data cost to create [A1]; the lab's "up to $1 billion" is a planned joint commitment [A5]. Neither is AI spending to date. Press reports using other wording ("will spend"; "more than") could not be retrieved and are not used [A19], [A20].

**Analysts.** Deloitte's cohort return falls from 5.9% to 3.8% without GLP-1 drugs [A27], the class driving Lilly's growth; Deloitte's text, as read, does not name the cohort's members. Deloitte calls AI's upfront costs "significant" while recommending AI-powered development platforms. IQVIA sizes the market [A28], [A29]. Both firms sell services to pharmaceutical companies.

**Investors.** On the third-quarter call, two days after the supercomputer announcement, neither management nor any of 14 analysts mentioned AI in the transcript; questions concerned GLP-1 drugs, pricing, rebates, M&A and Alzheimer's [A30]. This is an absence, not a verdict, and the transcript is partly machine-generated.

**NVIDIA.** NVIDIA announced the Lilly lab within a wider BioNeMo expansion with other partners, including Thermo Fisher [B1]. Lilly is a showcase partner, not an exclusive one. The same release's unsourced "$300 billion a year" industry R&D estimate is a vendor figure and is not used.

---

## 7. Conflicting evidence, limitations and unresolved questions (Exhibit 5)

### 7.1 Where the evidence conflicts

1. **"Early innings" versus "tipping point."**
   - Ricks, November 2025: "We don't have big breakthroughs" [A11].
   - Fuchs, September 2025: the industry is at a "tipping point" [A25, edited transcript].
   - Fuchs also says end-to-end AI discovery is years away [A25]; Ricks gives no timeline beyond "maybe someday" [A11].
2. **Early clinical success versus selection effects.**
   - BCG authors report 80–90% Phase I success for AI-discovered molecules [A22].
   - Jacobson notes that most such molecules act on established targets [A24], which could flatter early-phase results.
   - Phase II success (40%) is no better than historical rates [A22].
3. **Data as the moat versus data sharing.**
   - Lilly calls its data a core asset [A3], yet shares models trained on it through TuneLab [A1].
   - Research shows that published or shared models can leak information about their training data [F03], [F04].
   - Lilly says federated learning protects the data; no outside test of TuneLab exists.
4. **Federated gains versus saturation.**
   - MELLODDY found real but saturating gains from pooling across firms [A23]. It is unclear how far partner data will improve Lilly's models.
5. **Dependence versus portability.**
   - A competition authority flagged dependence on NVIDIA's CUDA software [F01].
   - Davis et al. find that portability across GPU vendors is improving, especially through SYCL, although performance is not guaranteed [F02]. Their tests used high-performance-computing benchmarks, not AI workloads.
   - No source measures Lilly's own switching costs.
6. **What a drug costs.** Estimates run from a median of $708 million [F09] to a mean of $2,558 million [A14] because the methods differ (Section 5.3). The baseline any AI saving is measured against is itself contested.

### 7.2 Limitations of this evidence base

- Lilly-specific evidence is almost all COMPANY-sourced; the two trade-press reports [A16], [A26] relay Lilly's information.
- Executive voice rests on transcripts that are not verbatim records ([A10] machine, [A11] publisher, [A25] edited). No Rau interview was retrieved; [A7] timed out.
- [A12] and [Q3] were read through SEC structured data and a web tool, not the full PDFs. Acquired in-process R&D for 2024 and capital expenditure are unverified.
- Only the abstract of [A14] was read; results tables of [F03] and [F04] were read in part; Bender Part 1, companion to [F06], was not checked.
- Fuchs's exact appointment dates (reported elsewhere as October 8, effective October 21, 2024) are unverified; only that the appointment was announced by October 9, 2024, is confirmed [A26].

### 7.3 Unresolved questions for the case

1. Was the supercomputer operating on January 12, 2026? Ricks expected it to be "done by the end of the year" [A10]. No pre-cutoff source confirms completion.
2. How is the up to $1 billion lab commitment split between Lilly and NVIDIA, and what would count as success?
3. Who owns models improved with partners' data in TuneLab, and how is contributed data governed?
4. Has TuneLab's federated setup been tested against the attacks described in [F03] and [F04]?
5. Does the AI registry [A25] exist in documented form, and who has authority to stop a project?
6. With no FDA framework for discovery-stage AI [A13], what validation standard does Lilly apply internally?
7. Is a market-size figure for "AI drug discovery" meaningful? Commercial estimates found in search rest on undisclosed methods and, per search summaries not checked against the reports, differ by more than three to one; none is used.
8. Who leads AI at Lilly: the CEO, the chief information and digital officer, or the chief AI officer? Peers have chosen differently [F10].

---

## 8. Annotated source list (sources used)

Dates are publication dates. "Restricted": full text held locally for verification, not committed (copyright); notes are committed instead.

### Lilly and its partners: COMPANY and INTERESTED

- **[A1]** Eli Lilly and Company, "Lilly launches TuneLab platform to give biotechnology companies access to AI-enabled drug discovery models built through over $1 billion in research investment," PR Newswire, Sept. 9, 2025. https://investor.lilly.com/news-releases/news-release-details/lilly-launches-tunelab-platform-give-biotechnology-companies (copy read: https://finviz.com/news/160936/lilly-launches-tunelab-platform-to-give-biotechnology-companies-access-to-ai-enabled-drug-discovery-models-built-through-over-1-billion-in-research-investment). TuneLab launch, the cost of the data, federated design, data-for-access terms. COMPANY.
- **[A2]** Rhino Federated Computing, "Federated Computing Provides Decentralized Intelligence for Drug Development At-Scale," Sept. 9, 2025. https://www.rhinofcp.com/blog/federated-computing-provides-decentralized-intelligence-for-drug-development-at-scale. TuneLab back end (Rhino platform with NVIDIA FLARE); 16 models. INTERESTED (vendor). Restricted.
- **[A3]** Eli Lilly and Company, "Lilly partners with NVIDIA to build the industry's most powerful AI supercomputer…," PR Newswire, Oct. 28, 2025. https://www.prnewswire.com/news-releases/lilly-partners-with-nvidia-to-build-the-industrys-most-powerful-ai-supercomputer-supercharging-medicine-discovery-and-delivery-for-patients-302597285.html (excerpts read via https://seekingalpha.com/pr/20283026-lilly-partners-with-nvidia-to-build-the-industrys-most-powerful-ai-supercomputer). Supercomputer under construction; Rau and Fuchs quotations. COMPANY. Read as excerpts only.
- **[A5]** NVIDIA and Eli Lilly and Company, "NVIDIA and Lilly Announce Co-Innovation AI Lab to Reinvent Drug Discovery in the Age of AI," Jan. 12, 2026. https://nvidianews.nvidia.com/news/nvidia-and-lilly-announce-co-innovation-lab-to-reinvent-drug-discovery-in-the-age-of-ai (Lilly copy: https://investor.lilly.com/news-releases/news-release-details/nvidia-and-lilly-announce-co-innovation-ai-lab-reinvent-drug, not retrieved). The decision-point announcement; up to $1 billion over five years; Ricks and Huang quotations. COMPANY and partner.
- **[B1]** NVIDIA, "NVIDIA BioNeMo Platform Adopted by Life Sciences Leaders to Accelerate AI-Driven Drug Discovery," Jan. 12, 2026. https://nvidianews.nvidia.com/news/nvidia-bionemo-platform-adopted-by-life-sciences-leaders-to-accelerate-ai-driven-drug-discovery. NVIDIA's other life-sciences partners announced the same day. INTERESTED.
- **[A12]** Eli Lilly and Company, Form 10-K for fiscal 2024, filed Feb. 19, 2025. https://www.sec.gov/Archives/edgar/data/59478/000005947825000067/lly-20241231.htm. 2024 financials; executive titles; AI risk factor. COMPANY. Read in part.
- **[Q3]** Eli Lilly and Company, "Lilly reports third-quarter 2025 financial results…," Oct. 30, 2025 (8-K Exhibit 99.1). https://www.sec.gov/Archives/edgar/data/59478/000005947825000251/q325lillysalesandearningsp.htm. Q3 2025 results and guidance. COMPANY.
- **[A30]** Motley Fool, "Eli Lilly (LLY) Q3 2025 Earnings Call Transcript," Oct. 30, 2025. https://www.fool.com/earnings/call-transcripts/2025/10/30/eli-lilly-lly-q3-2025-earnings-call-transcript. Analyst questions and the absence of AI from the call. COMPANY answers, INTERESTED analysts. Partly machine-generated. Restricted.
- **[A10]** *Cheeky Pint*, Ep. 18, "Dave Ricks, CEO of Eli Lilly, on GLP-1s and the business of pharma," Nov. 11, 2025. https://podcasts.apple.com/podcast/id1821055332?i=1000736247308 (machine transcript, first four minutes: https://spoken.md/episode/dave-ricks-ceo-of-eli-lilly-on-glp-1s-and-1000736247308). Ricks on the supercomputer and the limits of biological knowledge. COMPANY speaker. Restricted.
- **[A11]** T. Rowe Price, *The Angle*, "The Long View: Interview with Dave Ricks," Nov. 19, 2025. https://www.troweprice.com/financial-intermediary/lu/en/lp/the-angle-podcast/the-long-view-eli-lilly.html. Ricks on "early innings" and on data. COMPANY speaker in an investor's venue. Restricted.
- **[A25]** Intercontinental Exchange, *Inside the ICE House*, "Eli Lilly Chief AI Officer Thomas Fuchs on AI's Power to Transform Pharmaceuticals," Sept. 4, 2025. https://www.ice.com/insights/conversations/inside-the-ice-house/biotech-series/eli-lilly-chief-ai-officer-thomas-fuchs-on-ai-power-to-transform-pharmaceuticals. Fuchs on build versus buy, the AI registry and culture. COMPANY speaker. Edited transcript. Restricted.

### Trade press reporting Lilly information

- **[A16]** Gwendolyn Wu, "Lilly to give biotech startups access to AI tools," *BioPharma Dive*, Sept. 9, 2025. https://www.biopharmadive.com/news/eli-lilly-biotech-ai-tunelab-drug-discovery-startups/759630/. TuneLab participants and data terms. Independent outlet; facts from Lilly. Restricted.
- **[A26]** Phil Taylor, "Lilly names Thomas Fuchs as its first chief AI officer," *pharmaphorum*, Oct. 9, 2024. https://pharmaphorum.com/news/lilly-names-thomas-fuchs-its-first-chief-ai-officer. Fuchs's appointment and mandate. Independent outlet; facts from Lilly. Restricted.

### Competitor executive (Sanofi)

- **[F10]** Andrew Edgecliffe-Johnson, "How Paul Hudson runs Sanofi's AI 'Fight Club'," *Semafor*, Sept. 12, 2025. https://www.semafor.com/article/09/12/2025/how-paul-hudson-runs-sanofis-ai-fight-club. CEO-led AI governance at Sanofi. Restricted.
- **[F11]** Alexa Mikhail, "CEO of pharma giant Sanofi says businesses should stop 'AI washing'," *Fortune*, Nov. 11, 2024. https://fortune.com/2024/11/11/sanofi-ceo-ai-washing-biopharma-companies-tech-implementation/. Caution about overclaiming; Sanofi's AI ethics review. Restricted.

### Regulators

- **[A13]** U.S. Food and Drug Administration, *Considerations for the Use of Artificial Intelligence to Support Regulatory Decision-Making for Drug and Biological Products* (draft guidance), Jan. 2025. https://www.fda.gov/media/184830/download. Risk-based credibility framework; drug discovery out of scope. INDEPENDENT.
- **[F01]** Autorité de la concurrence, "Generative artificial intelligence: the Autorité issues its opinion on the competitive functioning of the sector," June 28, 2024. https://www.autoritedelaconcurrence.fr/en/press-release/generative-artificial-intelligence-autorite-issues-its-opinion-competitive. Dependence on CUDA. INDEPENDENT. Press release only; the full opinion was not read.

### Research

- **[A22]** M. K. P. Jayatunga et al., "How successful are AI-discovered drugs in clinical trials? A first analysis and emerging lessons," *Drug Discovery Today* 29(6), June 2024. https://doi.org/10.1016/j.drudis.2024.104009. Clinical success rates of AI-discovered molecules. INTERESTED (BCG authors).
- **[A23]** W. Heyndrickx et al., "MELLODDY: Cross-pharma Federated Learning at Unprecedented Scale Unlocks Benefits in QSAR without Compromising Proprietary Information," *Journal of Chemical Information and Modeling* 64(7), 2024 (online Aug. 29, 2023). https://pubs.acs.org/doi/10.1021/acs.jcim.3c00799. Results of federated learning across 10 pharmaceutical companies. INDEPENDENT of Lilly.
- **[A24]** R. D. Jacobson, "The AI drug revolution needs a revolution," *npj Drug Discovery* 2:10, June 4, 2025. https://doi.org/10.1038/s44386-025-00013-6. Clinical attrition; AI molecules on established targets. INTERESTED.
- **[A14]** J. A. DiMasi, H. G. Grabowski and R. W. Hansen, "Innovation in the pharmaceutical industry: New estimates of R&D costs," *Journal of Health Economics* 47, 2016. https://doi.org/10.1016/j.jhealeco.2016.01.012. Cost per approved drug. Abstract only.
- **[F02]** J. H. Davis et al., "Taking GPU Programming Models to Task for Performance Portability," arXiv 2402.08950 (v4, Sept. 4, 2025; ICS '25). https://arxiv.org/abs/2402.08950. Portability across GPU vendors. INDEPENDENT.
- **[F03]** B. Pejó et al., "Collaborative Drug Discovery: Inference-level Data Protection Perspective," arXiv 2205.06506 (v2, June 9, 2022). https://arxiv.org/abs/2205.06506. Leakage in collaborative drug discovery. Partly INTERESTED.
- **[F04]** F. Krüger et al., "Publishing neural networks in drug discovery might compromise training data privacy," *Journal of Cheminformatics* 17:38, Mar. 26, 2025. https://pmc.ncbi.nlm.nih.gov/articles/PMC11948693/. Membership-inference attacks. INTERESTED.
- **[F05]** L. Zhu, Z. Liu and S. Han, "Deep Leakage from Gradients," NeurIPS 2019 (arXiv 1906.08935). https://arxiv.org/abs/1906.08935. Reconstruction of training data from shared gradients. INDEPENDENT.
- **[F06]** A. Bender and I. Cortés-Ciriano, "Artificial intelligence in drug discovery: what is realistic, what are illusions? Part 2," *Drug Discovery Today* 26(4), April 2021. https://pmc.ncbi.nlm.nih.gov/articles/PMC8132984/. Data as the limiting factor. INTERESTED.
- **[F07]** A. Sertkaya et al., "Costs of Drug Development and Research and Development Intensity in the US, 2000-2018," *JAMA Network Open* 7(6), June 28, 2024. https://pmc.ncbi.nlm.nih.gov/articles/PMC11214120/. Development cost; R&D intensity. INDEPENDENT.
- **[F08]** O. J. Wouters, M. McKee and J. Luyten, "Estimated Research and Development Investment Needed to Bring a New Medicine to Market, 2009-2018," *JAMA* 323(9), Mar. 3, 2020 (corrected 2022). https://pmc.ncbi.nlm.nih.gov/articles/PMC7054832/. Development cost from public data. INDEPENDENT. Restricted.
- **[F09]** A. Mulcahy et al., "Use of Clinical Trial Characteristics to Estimate Costs of New Drug Development," *JAMA Network Open* 8(1), Jan. 2, 2025, with RAND release, Jan. 7, 2025. https://www.rand.org/news/press/2025/01/07.html. Development cost; outliers; large-firm efficiency. INDEPENDENT.

### Industry analysts and data firms

- **[A27]** Deloitte Centre for Health Solutions, *Measuring the return from pharmaceutical innovation*, 15th ed., Mar. 2025. https://www.deloitte.com/content/dam/assets-shared/docs/industries/life-sciences-health-care/2025/deloitte-measuring-return-from-pharmaceutical-innovation-2025.pdf. Returns on pharma R&D, cost per asset, a view on AI. INTERESTED. Restricted.
- **[A28]** IQVIA Institute, "Global Trends in R&D 2025" press release, Apr. 15, 2025. https://www.iqvia.com/newsroom/2025/04/stabilization-and-improvement-seen-in-multiple-key-biopharma. Funding, trial starts, launches. INTERESTED.
- **[A29]** IQVIA Institute, *The Global Use of Medicines 2025: Outlook to 2029*, webinar deck, Aug. 27, 2025. https://www.iqvia.com/-/media/iqvia/pdfs/events/presentation_global-meds-webinar_public.pdf. Market size forecasts. INTERESTED. Restricted.

### Registered but not used

Not retrieved: A4, A6, A7, A8, A9, A15, A17, A18, A19, A20, A21. Not verified: A31 (McKinsey value estimate), A32 (CBO R&D report). Post-cutoff sources are quarantined.

---

*AI methodology: the student gathered leads with Perplexity and ChatGPT; Claude Code (Opus 5.5) retrieved, registered and read the sources and compiled this document. Quotations and figures were checked by script against source files by the same session; no independent verification pass has yet been run.*
