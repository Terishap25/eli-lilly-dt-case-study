# The Algorithm and the Molecule: Eli Lilly's Strategic Bet on Artificial Intelligence

**Main Case**: ITEC-617 Information and Technology, American University, Kogod School of Business, Fall 2026. Prepared by Terisha Poudel.
Protagonist: David A. Ricks, Chair and Chief Executive Officer, Eli Lilly and Company.

> **DRAFT: AI-Assisted Case Study.** Compiled with AI assistance (Claude Code, Opus 5.5) using the Agentic AI Case Study Starter Kit v4.5.0. Quotes, data points and claims are being verified.
>
> This case was prepared from public sources dated on or before January 12, 2026. Bracketed IDs, such as [A5], refer to the companion document *Additional Sources and Evidence*. Quotations from press releases, filings and articles are reproduced from those sources. Interview quotations come from transcripts not checked against audio, and each is identified where it appears. The case describes no private meetings, internal deliberations or executives' thoughts.

---

## 1. The Billion-Dollar Bet

On January 12, 2026, NVIDIA and Eli Lilly and Company announced "a first-of-its-kind AI co-innovation lab" in the San Francisco Bay Area, backed by up to $1 billion "in talent, infrastructure and compute over five years" [A5]. It would link wet labs, where scientists test molecules on biological material, with dry labs, where computers model how molecules might behave. The release described a "continuous learning system" in which experiments, data generation and AI models would "continuously inform and improve one another," with scientists in the loop [A5]. This was an aim, not a working system.

David A. Ricks, Lilly's chair and CEO, set out the ambition: "Combining our volumes of data and scientific knowledge with NVIDIA's computational power and model-building expertise could reinvent drug discovery as we know it" [A5].

The announcement capped fifteen months in which Lilly had named its first chief AI officer [A26], opened AI models trained on its proprietary data to outside biotech companies through a platform called TuneLab [A1], and begun building what it called "the most powerful supercomputer owned and operated by a pharmaceutical company" [A3]. The release did not say how the $1 billion would be split, who would own the lab's output, or how success would be judged. In a November 2025 podcast, Ricks called AI in science still early, with no major breakthroughs yet at Lilly, according to the publisher's transcript [A11].

Lilly had committed to artificial intelligence; the question was how Ricks should shape that commitment. How much capital should it receive? Which capabilities should Lilly build and which should it obtain from partners such as NVIDIA? How far should drug discovery be reorganized around the new tools? What evidence would show real scientific and commercial value? And how could Lilly share data and models without eroding the proprietary data that might be its most durable advantage?

## 2. Lilly's Business and Financial Position

Lilly approached that question from financial strength. In 2024 it reported revenue of $45.04 billion, net income of $10.59 billion and research and development expense of $10.99 billion, excluding acquired in-process R&D [A12]. R&D was about 24.4% of revenue (author's calculation). At that level of reinvestment, how efficiently research turns into approved medicines is a central strategic variable, not a technical detail.

Growth then accelerated. In the third quarter of 2025, revenue rose 54% to $17.60 billion, R&D expense rose 27% to $3.47 billion, and Lilly raised its full-year revenue guidance to $63.0–63.5 billion [Q3]. Ricks attributed the growth to "continued demand for our incretin portfolio." Mounjaro, which Lilly describes as "a GIP/GLP-1 dual receptor agonist," rose 109% to $6.52 billion and Zepbound, the same molecule (tirzepatide) approved for chronic weight management [F12], 185% to $3.59 billion; together they made up 57.4% of the quarter's revenue (author's calculation) [Q3].

That concentration is both a strength and an exposure. At the industry level, Deloitte's study of the late-stage pipelines of the 20 biopharma companies with the largest R&D budgets forecast a 5.9% internal rate of return for 2024, falling to 3.8% when GLP-1 drugs for diabetes and weight loss were excluded [A27]. These are estimates for the group as a whole, not measures of Lilly's own returns. For Lilly, the strategic issue was what would sustain growth beyond its current franchise. AI was one potential avenue for improving discovery efficiency; whether it would deliver sustained scientific and financial returns remained uncertain.

Two "$1 billion" figures should not be confused. TuneLab's "over $1 billion" is Lilly's estimate of what it historically cost to generate the data behind the platform [A1]. The NVIDIA figure is a ceiling on joint investment over five years, its split between the companies undisclosed [A5]. Neither measures Lilly's own AI spending, which its third-quarter results do not break out of research and development [Q3]. On the October 30 earnings call, according to the transcript, analysts asked mainly about incretin medicines, pricing and the pipeline, and AI was not discussed [A30]. The transcript records what was asked, not how investors judged Lilly's AI strategy.

## 3. Leadership and Organizational Transformation

Ricks had spent 28 years at Lilly, including as president of its Lilly Bio-Medicines business, and had been chief executive since 2017 [A12]. Technology leadership sat with Diogo Rau, who joined from Apple in 2021 as executive vice president and chief information and digital officer [A12]. Research was led by Daniel Skovronsky, chief scientific officer and president of Lilly Research Laboratories [A1].

In October 2024 Lilly added a role. Thomas Fuchs, previously a dean for AI and human health at Mount Sinai and founder of the cancer-diagnostics start-up Paige.AI, became Lilly's first chief AI officer [A26]. His mandate spanned "drug discovery, clinical trials, manufacturing, commercial activities and internal functions" [A26]. He would work "alongside" Rau [A26]; public sources did not describe how the two roles divided authority or to whom Fuchs reported.

In an edited interview, paraphrased here, Fuchs described how the company was approaching AI [A25]. Lilly, he said, should buy tools that accelerate its work and build what differentiates it, chiefly decades of experimental data, including on molecules that failed. An internal registry tracked hundreds of AI projects, with riskier uses reviewed by compliance, legal and cybersecurity functions. He also said that discovery chemists, many successful with established methods, had to be brought on board through consensus building and explanation. These are management's descriptions; no independent source assessed them.

The NVIDIA lab extended the effort into how research is organized. It would "co-locate Lilly domain experts in biology, science and medicine with top AI model builders and engineers from NVIDIA," which Ricks called "a startup environment," and its AI-assisted experiments were meant "to support biologists and chemists" [A5].

*Author's analysis.* These steps show investment in technology and new leadership roles. They do not show whether the discovery organization itself had changed: how experiments are chosen, how projects are funded, how success is measured. Public sources leave management questions open. Who would be accountable for the lab's results? How would Lilly recruit and keep AI talent, and change scientists' incentives? How would work done alongside NVIDIA engineers reach Lilly's wider research organization?

## 4. Building Lilly's AI Ecosystem

Between September 2025 and January 2026, Lilly announced three initiatives, each aimed at a different part of the discovery problem.

The first, TuneLab, launched on September 9, 2025, faced outward. It gave biotech companies access to drug discovery models trained on Lilly's drug disposition, safety and preclinical data, "representing experimental data obtained with hundreds of thousands of unique molecules" [A1]. Access carried an obligation: "In return for access, selected biotech partners contribute training data" [A1]. The platform was hosted by a third party and used federated learning, which Lilly said lets biotechs use its models "without directly exposing their proprietary data or Lilly's" [A1]. As BioPharma Dive described it, drawing on Lilly, models are trained on each participant's local data and the resulting updates are shared with a central server [A16]. Rhino, TuneLab's technology vendor, said the platform launched with 16 models on a backend that deploys NVIDIA's FLARE software [A2], and Lilly's head of TuneLab said about a dozen start-ups had joined [A16]. TuneLab sat within Lilly Catalyze360, alongside the venture capital, laboratory space and development expertise Lilly already offered biotech partners [A1]. No independent test of its privacy protections was available.

The second initiative faced inward. On October 28, 2025, Lilly said it "is building" a supercomputer "powered by more than 1,000 B300 GPUs," developed in partnership with NVIDIA, to train proprietary models, some of which would be offered through TuneLab [A3, Q3]. The release gave no cost and no completion date. In a podcast recorded around the same time, Ricks said the system "should be done by the end of the year" (the quotation comes from an uncorrected machine transcript) [A10].

The third, the January 2026 lab, connected the first two. The companies said it would build "next-generation foundation and frontier models for biology and chemistry" on NVIDIA's BioNeMo platform, and that it "expands on Lilly's previously announced AI supercomputer" [A5]. TuneLab would add NVIDIA's open Clara models "as part of a future workflow offering," and the partners would "explore opportunities" in clinical development, manufacturing and commercial operations [A5]. Work was "expected to begin in South San Francisco early this year" [A5].

*Author's interpretation.* Read together, the initiatives can be seen as complementary. TuneLab could widen the data reaching Lilly's models, the supercomputer would supply the compute to train them, and the lab would add an experimental loop to generate new data. The January release linked the lab to both, but no source set out how data, models or costs would move among them. The same reading places NVIDIA at every layer: the chips in the supercomputer, the federated-learning software beneath TuneLab and the platform at the center of the lab. Whether that made NVIDIA a partner, a supplier or a source of dependence was a question the announcements left open.

## 5. Scientific, Technological and Governance Tensions

The announcements described capabilities. Whether those capabilities would produce medicines, protect data and repay the investment were separate questions, and the public evidence on each was limited.

**Scientific validation.** The most cited early evidence came from BCG authors, whose firm sells AI advisory services. They found that 21 of 24 AI-discovered molecules completing Phase I trials by December 2023 had succeeded, above historical averages, while Phase II results were comparable to historical averages on a small sample [A22]. They called their work "very much a preliminary analysis which, over time, will need to be confirmed" [A22]. Ricks himself said, according to an uncorrected machine transcript, that he knew of no drug from a machine-driven discovery process that had yet reached the clinic [A10]. The FDA's January 2025 draft guidance on AI excludes drug discovery from its scope [A13], leaving open which standard would decide when a model's prediction was trustworthy enough to act on.

**Data governance and intellectual property.** TuneLab's exchange cut both ways. Partners contributed data. "In return, Lilly can refine its AI models and use data contributed by participating companies," BioPharma Dive reported [A16]. Federated learning is intended to keep each party's raw data where it is. Research on other systems shows that the intended protection has limits: published drug-discovery models and shared model updates can leak information about the data used to train them, and defenses cost accuracy [F03, F04]. No independent test of TuneLab was available. Lilly's own annual report lists "data leakage" among the possible unintended consequences of AI [A12]. For the NVIDIA lab, the release did not say who would own models or discoveries [A5].

**Adoption and accountability.** Lilly's chief AI officer had described the need to win over discovery chemists [A25]. No public metric showed how widely the new tools were used, what the $1 billion ceiling would buy, or which milestones would count as success.

**Differentiation and partner dependence.** On the day of the Lilly announcement, NVIDIA also announced a collaboration with Thermo Fisher and named other companies building on BioNeMo, which it describes as "an open development platform" [B1]. The platform was not exclusive to Lilly. A cross-industry federated project, MELLODDY, found real but saturating gains from pooling data across ten firms [A23], which leaves open how far more data sustains an edge. France's competition authority had reported concern about "the sector's dependence on Nvidia's CUDA chip programming software" [F01], while independent researchers found that code portability across GPU vendors was improving but not guaranteed [F02]. None of this showed that Lilly was locked in. It did raise the question of how much of the platform Lilly should own, and how easily it could change course.

## 6. Three Strategic Alternatives

The choices before Ricks can be grouped into three broad approaches. They are constructed for classroom discussion: none is a documented Lilly proposal, and elements of each were already visible in what Lilly had announced.

**Alternative A: Accelerate through strategic partnerships.** Lilly would lean on partners for computing, model-building and platform technology, and concentrate its own effort on biology, data and medicines. The NVIDIA lab was framed in these terms: Lilly's data and scientific knowledge combined with NVIDIA's "computational power and model-building expertise" [A5]. Partnership could bring speed and specialist talent Lilly would struggle to assemble alone. The trade-offs lay in what Lilly would not control. The release did not say who would own the lab's models or discoveries [A5], NVIDIA's platform was open to other companies [B1], and France's competition authority had raised concern about the sector's dependence on NVIDIA's software [F01]. The question for this path is what Lilly must retain so that partners' gains remain Lilly's advantage.

**Alternative B: Prioritize proprietary internal capabilities.** Lilly would build and own more of the stack: its supercomputer [A3], its models and above all its data. Fuchs had argued for buying what accelerates and building what differentiates, and pointed to decades of Lilly data, including on molecules that failed [A25]. Ownership could protect the asset Lilly's executives repeatedly described as distinctive. The trade-offs were cost, speed and talent. Lilly would compete for AI specialists with technology companies, carry more of the investment risk itself, and could move more slowly than partners with deeper technical bases. MELLODDY's finding of saturating returns from pooled data [A23] also raises the question of how far any single company's data extends its lead.

**Alternative C: Pursue a governed hybrid transformation.** Lilly would partner where speed matters and own what differentiates, under explicit rules: which data may be shared and on what terms, who owns jointly developed models, what validation a prediction needs before it shapes an experiment, and who answers for results. Lilly's AI project registry and risk reviews, as Fuchs described them [A25], suggest a starting point, though their scope was not public. The appeal is balance. The risk is that governance becomes the bottleneck, or that a compromise captures the full benefit of neither path. This path also turns on the accountability questions Section 3 left open: who would arbitrate between partner speed and proprietary control, and with what authority?

The alternatives differ less in whether Lilly uses AI than in where it places control, cost and risk.

## 7. The Decision

On January 12, 2026, the lab's work had not begun, the supercomputer had not been reported as operational and, by Ricks's own account, machine-driven discovery had yet to put a drug into the clinic [A10]. Lilly's incretin growth gave him room to invest. At Sanofi, chief executive Paul Hudson had argued that chief executives should not delegate AI strategy: "You don't delegate the revolution" [F10]. Ricks had to decide how much of Lilly's future to tie to partners, how much to keep in-house, and how he would know whether the bet was working.

## 8. Discussion Questions

1. Which of the three alternatives best fits Lilly's position on January 12, 2026, and what evidence would change your answer?
2. Through TuneLab, Lilly shares models trained on proprietary data that cost it over $1 billion to generate. Under what conditions does sharing strengthen, rather than erode, a data advantage?
3. With no measured AI outcome yet, what milestones should Ricks use to judge the NVIDIA lab, and who should own them?
4. Who should lead AI at Lilly: the CEO, the chief information and digital officer or the chief AI officer? What does Sanofi's approach suggest, and where does the comparison break down?
5. The FDA's draft guidance leaves discovery-stage AI outside its scope. What validation standard should a company set for itself, and how would outsiders know it is being met?

