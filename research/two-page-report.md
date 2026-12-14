**Terisha Poudel** · [Date of submission] · **Eli Lilly and Company**\
**DT initiative:** The Algorithm and the Molecule: Eli Lilly's Strategic Bet on Artificial Intelligence\
**Repository:** https://github.com/Terishap25/eli-lilly-dt-case-study

### 1. Case Study Quality

The case opens on January 12, 2026, when Lilly and NVIDIA announced an AI co-innovation lab backed by up to $1 billion over five years. The protagonist is David A. Ricks, Lilly's chair and CEO. By then Lilly had appointed its first chief AI officer (Thomas Fuchs), launched TuneLab, which shares AI models trained on Lilly's proprietary data with biotech companies through federated learning, and announced what it called the industry's most powerful supercomputer. The case therefore does not ask *whether* to invest in AI but *how*: how to allocate capital, govern a partner that supplies chips, software and platform, and redesign drug discovery to capture value.

It is strategically interesting because the investment rests on financial strength that is also concentrated. Mounjaro and Zepbound, the same molecule (tirzepatide), made up 57.4% of Q3 2025 revenue (my calculation from Lilly's release). The tensions it develops are: scientific validation, where the early evidence is preliminary and the FDA's AI guidance excludes discovery; data and intellectual property, where federated learning's intended privacy is not independently tested; organizational adoption and accountability; differentiation against dependence on NVIDIA.


Three classroom alternatives (partnership acceleration, proprietary capability, a governed hybrid) are presented without a recommendation.

### 2. Quality Verification

- **Scripted checks (run by Claude, not by me).** Every quotation was traced by script to a saved source file, and the matches were re-read where text extraction failed. Every financial figure was matched to Lilly's 10-K or Q3 release, and my two calculations were recomputed. Every source carries an independence label: company, interested or independent.
- **Errors I caught.** I kept an error log of 39 AI errors (`research/ai-error-log.md`). Examples: Perplexity attributed a podcast co-host's line to Ricks (E02). Perplexity changed words inside quotation marks (E03). Perplexity labelled a paper by an AI-firm shareholder "independent" (E06, E12). Claude typed counts and citation details from memory (E01, E10, E14, E16). Claude proposed merging incomparable drug-cost estimates into one range (E13). Claude put its own words inside quotation marks (E30). Claude misdescribed Lilly's income statement (E31). The first quote-checking script reported 79 of 85 quotes unmatched because it was broken, not because the quotes were wrong (E24).
- **Evidence I could not obtain.** Lilly's own copy of the January 12 release could not be downloaded, so Ricks's statement is paraphrased.
- **Independent check.** After drafting, a separate AI session with no drafting context verified all three documents against the sources. It examined 125 quotations, 243 citations and 38 figures, and found 17 problems, 4 of them material: Two findings, in the Main Case and in Additional Sources: both said the supercomputer had not been reported as operational, but NVIDIA's same-day release, already among my sources, described the lab as following the supercomputer's "buildout" and an "existing footprint". Ricks's remark that no machine-discovered drug had reached the clinic had been stretched beyond the narrow context he spoke in. Additional Sources put three phrases from an edited transcript in quotation marks, breaking its own rule.
- **Checking the fixes.** A second independent pass found that the fixes themselves introduced 7 new problems, including a methodology note that contradicted the new disclaimer. A third pass confirmed the second round: 10 of 11 items were fixed, the remaining one (word-count method) was left to my judgment, and no new defects were found. After I trimmed Additional Sources by about 400 words to meet its limit, two further fresh AI sessions rechecked the trim and its corrections: no material findings, and the minor caveats they flagged were restored. All of this was AI verification, not human verification. [Student: add how you satisfied yourself, e.g. which claims you checked personally against the sources.]

### 3. Reflection & Learning

This project changed my understanding of AI from a productivity tool to a system that requires intentional oversight, governance and accountability. Although agentic AI accelerated research, drafting and documentation, its ability to produce confident responses did not guarantee accuracy. One of the most significant lessons was that correcting AI-generated errors could introduce new ones, reinforcing the importance of iterative validation.

This experience also connected closely to my professional work in healthcare data and analytics, where data quality, provenance and trust are essential. I recognized similarities between governing AI-generated research and managing enterprise data products.

Through studying Lilly, I learned that digital transformation extends beyond technology adoption. Its success depends on organizational alignment, leadership, proprietary capabilities, scientific validation and the ability to translate technological investments into measurable business value. Ultimately, AI can accelerate decision-making, but human judgment remains essential to determining whether those decisions are trustworthy.

### 4. AI Tool Usage & Process

- **Tools and roles.** Perplexity: initial source discovery. Its labels were not treated as verification. Claude Code (Opus 5.5) in VS Code with the Starter Kit v4.5.0: source registration, assessment, drafting, record-keeping and scripted checks. ChatGPT: a document-level review. GitHub: version control, with commits at each milestone.
- **What worked.** Writing the Main Case section by section, with my review after each section. A verification matrix and a verification-debt list that keep "sourced", "unsourced" and "interpretation" separate. Scripted quote and word counts instead of the AI's own counts. Explicit rules: no quotations from edited transcripts, no material after January 12, 2026, classroom alternatives labelled as such.
- **What did not.** Some web retrievals were blocked, so key primary documents had to be supplied manually. Tool summaries were persuasive but unreliable.
- **What I would do differently.** In future projects, I would establish verification criteria before beginning research, prioritize primary sources, and introduce independent checks earlier in the drafting process. I would also define clearer boundaries for each AI agent's responsibilities to reduce redundant work and unnecessary revision cycles. Rather than focusing primarily on the speed of AI-generated outputs, I would place greater emphasis on reliability, traceability and measurable quality.
