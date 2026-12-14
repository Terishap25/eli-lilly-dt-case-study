# Follow-up source investigation (2026-12-14)

**Request:** Find 8 to 12 more credible sources, published on or before 2026-01-12, covering seven areas the existing bibliography does not.
**Performed by:** Claude Code (Opus 5.5), in the same session that assembled the existing research records. No independent agent has checked this list.
> **Superseded in part (2026-12-14, later the same day).** The student approved registering these sources. They are now in `sources/Source_Registry.md`, with affiliations, funding and disclosures **read from the sources themselves**. Corrections to this report:
> - **F06 is INTERESTED, not INDEPENDENT** (Bender: AstraZeneca R&D affiliation; shareholder in Healx and PharmEnable). See E12.
> - **Area 5:** do **not** report the cost estimates "as a range". They are not comparable as published. See `research/rd-cost-comparison.md` and E13.
> - **F02** is peer-reviewed (ICS '25), and its conclusion also reports *improved* portability, especially for SYCL. **F04** has a peer-reviewed version (*J. Cheminform.* 17:38, 2025-03-26). **F09**'s underlying paper has now been read.
> - Full texts were obtained for F02, F03, F04 and F09. See `research/evidence-boundaries.md` §1 for exactly what was read.

**Status of these sources (as first written):** candidates only. They are **not yet in `sources/Source_Registry.md`**. Registering them is the student's decision.

## How each item was checked

- **"Checked" means** Claude fetched the page itself and read the title, authors, date and findings from the fetched text. The fetched copies sit in the session scratchpad and are not committed.
- **"Not checked" marks** anything Claude did not read from a fetched page, such as an affiliation remembered from general knowledge. These are labelled where they appear.
- **Cutoff:** every source below was published on or before 2026-01-12. Two (F02, F04) have later arXiv revisions; their revision dates are also given, and both are before the cutoff.
- **Quotations:** quoted words come from the fetched text and are kept short. Copyright policy D18 applies: these are notes, not reproductions.

## Summary: 11 sources

| ID | Area | Source | Independence | Lilly-specific? |
|----|------|--------|--------------|-----------------|
| F01 | 2 NVIDIA dependency | Autorité de la concurrence, generative-AI opinion (2024) | INDEPENDENT (regulator) | No |
| F02 | 2 Portability | Davis et al., GPU performance portability (arXiv 2024/2025) | INDEPENDENT (academic/national lab) | No |
| F03 | 3 FL privacy | Pejo et al., collaborative drug discovery privacy (arXiv 2022) | Mixed; see affiliations | No |
| F04 | 3 FL privacy | Krüger et al., membership inference on drug-discovery models (arXiv 2024) | INTERESTED (AstraZeneca authors, a competitor) | No |
| F05 | 3 Gradient leakage | Zhu, Liu & Han, "Deep Leakage from Gradients" (NeurIPS 2019) | INDEPENDENT (academic) | No |
| F06 | 4 AI limits | Bender & Cortés-Ciriano, Part 2 (Drug Discovery Today 2021) | ~~INDEPENDENT (academic)~~ **INTERESTED** (corrected, E12) | No |
| F07 | 5 R&D cost | Sertkaya et al., JAMA Netw Open (2024) | INDEPENDENT (HHS-funded) | No |
| F08 | 5 R&D cost | Wouters, McKee & Luyten, JAMA (2020; corrected 2022) | INDEPENDENT (academic) | No |
| F09 | 5 R&D cost | RAND release on Mulcahy et al. (2025) | INDEPENDENT (RAND; funder has a policy stance) | No |
| F10 | 6, 7 Competitor/culture | Semafor interview with Sanofi CEO (2025) | Journalism relaying COMPANY claims | No (Sanofi) |
| F11 | 6, 7 Competitor/culture | Fortune, Sanofi CEO on "AI washing" (2024) | Journalism relaying COMPANY claims | No (Sanofi) |

**None of the 11 is evidence about Lilly.** Each one is general industry, technical or regulatory evidence. It sets the context for Lilly's choices but cannot show what Lilly has done or achieved. Where the notes below say "relevance to Lilly", that is an analytic link for the case author to judge, not a finding about Lilly.

**Coverage by area:**

| Area | Sources found | Coverage |
|---|---|---|
| 1. Analyst assessments of Lilly | 0 | Not found (see "Evidence not found") |
| 2. NVIDIA dependency | 2 (F01, F02) | Adequate for context |
| 3. Federated-learning privacy | 3 (F03, F04, F05) | Good |
| 4. Limits of AI drug discovery | 1 (F06) | Adds to existing A22 and A24 |
| 5. R&D cost after 2016 | 3 (F07, F08, F09) | Good |
| 6. Competitor strategies | 2 (F10, F11) | Thin: one competitor only, from the CEO's own words |
| 7. Organizational and cultural challenges | 2 (F10, F11) | Thin: CEO accounts, not research |

---

## Area 2: NVIDIA dependency, portability and lock-in

### F01. Autorité de la concurrence: generative AI opinion
- **Title:** "Generative artificial intelligence: the Autorité issues its opinion on the competitive functioning of the sector" (press release). The full text is Opinion 24-A-05.
- **Author:** Autorité de la concurrence, France's competition authority.
- **Date:** published June 28, 2024. Checked.
- **URLs:**
  - Press release (checked): https://www.autoritedelaconcurrence.fr/en/press-release/generative-artificial-intelligence-autorite-issues-its-opinion-competitive
  - Full English opinion (not fetched): https://www.autoritedelaconcurrence.fr/sites/default/files/2025-04/24a05_eng_1.pdf
- **Findings (from the press release):**
  - The regulator lists potential risks from chip suppliers: "price fixing, production restrictions, unfair contractual conditions and discriminatory behaviour".
  - It notes concern about "the sector's dependence on Nvidia's CUDA chip programming software", which it calls "the only one that is 100% compatible with the GPUs that have become essential for accelerated computing".
  - It also observes that "Alternatives to Nvidia's CUDA software are also beginning to emerge".
  - It notes that large digital firms reduce their dependence by building in-house accelerators (Google TPUs, AWS Trainium).
- **Commercial affiliations:** none. It is a public regulator.
- **Methodological limits:**
  - It is an opinion and market inquiry, not an enforcement decision; the risks are "potential".
  - Its focus is generative-AI foundation models, not pharma.
  - The French/EU vantage point.
  - Claude read only the press release, not the full opinion.
- **Relevance to Lilly:**
  - Independent, pre-cutoff grounding for the partner-dependency tension. Lilly's supercomputer, the co-innovation lab and TuneLab are all built on NVIDIA's stack (A2, A3, A5).
  - The release lets the case raise lock-in as a concern a regulator has flagged, not only as the case writer's own speculation.
  - It does not say anything about Lilly, and it does not show that Lilly faces higher prices or worse terms.

### F02. Davis et al.: GPU programming models and performance portability
- **Title:** "Taking GPU Programming Models to Task for Performance Portability."
- **Authors:** Joshua H. Davis, Pranav Sivaraman, Joy Kitson, Konstantinos Parasyris, Harshitha Menon, Isaac Minn, Giorgis Georgakoudis, Abhinav Bhatele.
- **Dates:** arXiv:2402.08950, submitted February 14, 2024; v4 revised September 4, 2025. Both checked.
- **URL:** https://arxiv.org/abs/2402.08950
- **Findings (from the abstract):**
  - The authors test CUDA, HIP, Kokkos, RAJA, OpenMP, OpenACC and SYCL on NVIDIA and AMD GPUs, using five scientific proxy applications.
  - They state that portable programming models "don't make any guarantees about performance portability".
  - They also find that some models underperform in particular scenarios.
- **Commercial affiliations:**
  - Claude's recollection, not read from the fetched page: University of Maryland and Lawrence Livermore National Laboratory.
  - No vendor authors are evident on the abstract page.
- **Methodological limits:**
  - The workloads are HPC proxy applications, not AI/ML model training or drug-discovery pipelines.
  - It is an arXiv preprint. Claude did not check whether it has been peer-reviewed or where.
  - Claude read only the abstract.
- **Relevance to Lilly:**
  - Technical evidence on switching costs. Code that runs on another vendor's hardware does not necessarily run as well there, so moving off NVIDIA carries engineering cost.
  - It is indirect, and the case should say so: it does not measure AI frameworks or BioNeMo.

## Area 3: Federated-learning privacy vulnerabilities

Context from the existing corpus: A2 and A16 describe TuneLab as federated, and claim C07 records the federated architecture as corroborated while its security is unverified. The sources below show the **classes of attack** that federated and shared models face in general. **None of them tested TuneLab**, and none shows that TuneLab is vulnerable or secure.

### F03. Pejo et al.: privacy in collaborative drug discovery
- **Title:** "Collaborative Drug Discovery: Inference-level Data Protection Perspective."
- **Authors:** Balázs Pejó, Mina Remeli, Adam Arany, Mathieu Galtier, Gergely Ács.
- **Dates:** arXiv:2205.06506, submitted May 13, 2022; v2 June 9, 2022. Both checked.
- **URL:** https://arxiv.org/abs/2205.06506
- **Findings (from the abstract):**
  - The paper describes "a privacy risk assessment for collaborative modeling in the preclinical phase of drug discovery".
  - It notes "non-negligible risks stemming from the unintended leakage of participants' training data".
  - It adapts several inference attacks to this setting and tests mitigation techniques.
- **Commercial affiliations (Claude's recollection, not read from the fetched page):**
  - The paper comes out of the MELLODDY consortium context.
  - Pejó and Ács are at the CrySyS Lab, Budapest University of Technology and Economics.
  - Galtier is at Owkin, MELLODDY's federated-learning technology provider.
  - If correct, this is a partly interested source, since the platform provider's own staff are assessing risk.
- **Methodological limits:**
  - An arXiv preprint; peer-reviewed publication not checked.
  - The setting is modeled on MELLODDY, not on TuneLab.
  - Claude read only the abstract, not the attack success rates.
- **Relevance to Lilly:** this is the closest available analogue to TuneLab. It shows that the federated drug-discovery community itself treats training-data leakage as a real risk that needs mitigation. That supports a governance question for Ricks about what assurance partners and Lilly have.

### F04. Krüger et al.: membership inference on drug-discovery models
- **Title:** "Publishing Neural Networks in Drug Discovery Might Compromise Training Data Privacy."
- **Authors:** Fabian P. Krüger, Johan Östman, Lewis Mervin, Igor V. Tetko, Ola Engkvist.
- **Date:** arXiv:2410.16975, submitted October 22, 2024. Checked.
- **URL:** https://arxiv.org/abs/2410.16975
- **Findings (from the abstract):**
  - Using black-box membership inference attacks on molecular property-prediction networks, the authors report "significant privacy risks across all evaluated datasets and neural network architectures".
  - "Combining multiple attacks increases these risks."
  - "Molecules from minority classes, often the most valuable in drug discovery, are particularly vulnerable."
  - Graph representations with message-passing networks "may mitigate these risks".
- **Commercial affiliations (Claude's recollection, not read from the fetched page):**
  - Mervin and Engkvist are AstraZeneca; Krüger is affiliated with AstraZeneca and Helmholtz Munich.
  - Tetko is at Helmholtz Munich; Östman is at AI Sweden.
  - **AstraZeneca is a Lilly competitor.** This counts as INTERESTED, although the finding (that its own kind of model leaks data) runs against the authors' commercial interest rather than for it.
- **Methodological limits:**
  - The setting is **publishing trained models**, not federated training. It is relevant to TuneLab only to the extent that TuneLab distributes trained models to members (A2/A16 describe this; not independently verified).
  - An arXiv preprint; a later journal version was not checked.
  - Only the abstract was read.
- **Relevance to Lilly:** the most directly relevant of the three privacy papers.
  - TuneLab's value proposition is models trained on Lilly's proprietary data and made available to outside biotechs.
  - This paper reports that such models can reveal whether specific molecules were in the training set, and that the most valuable molecules are the most exposed.
  - Lilly-specific exposure is **undemonstrated**.

### F05. Zhu, Liu & Han: "Deep Leakage from Gradients"
- **Title:** "Deep Leakage from Gradients."
- **Authors:** Ligeng Zhu, Zhijian Liu, Song Han.
- **Dates:** arXiv:1906.08935, June 21, 2019 (v2 December 19, 2019); published at NeurIPS 2019. Dates checked from the arXiv page.
- **URL:** https://arxiv.org/abs/1906.08935
- **Findings (from the abstract):**
  - "It is possible to obtain the private training data from the publicly shared gradients."
  - Recovery was "pixel-wise accurate for images and token-wise matching for texts".
  - The authors name gradient pruning as the most effective defense they tested.
- **Commercial affiliations:** academic (MIT, per Claude's recollection; not read from the page).
- **Methodological limits:**
  - Demonstrated on images and text, not molecular data.
  - Later literature on secure aggregation and differential privacy changes the picture; not reviewed here.
  - 2019 is the foundational paper, not the current state of the art.
- **Relevance to Lilly:**
  - The canonical citation for the claim that "federated" does not automatically mean "private": shared gradients can leak training data.
  - Use it to explain the concept in the Supplement, not to claim that TuneLab leaks.

## Area 4: Independent research on the limits of AI drug discovery

### F06. Bender & Cortés-Ciriano: "what is realistic, what are illusions?" Part 2
- **Title:** "Artificial intelligence in drug discovery: what is realistic, what are illusions? Part 2: a discussion of chemical and biological data."
- **Authors:** Andreas Bender, Isidro Cortés-Ciriano.
- **Date and citation:** *Drug Discovery Today* 2021 Apr; 26(4):1040–1052; doi:10.1016/j.drudis.2020.11.037. Checked.
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC8132984/
- **Note on Part 1:** Claude's candidate list carried this URL as Part 1. The page is actually **Part 2**.
  - Part 1 (*Drug Discovery Today* 26(2):511–524, February 2021) exists but was not fetched or checked.
- **Findings:**
  - The abstract states that in drug discovery, AI advances of the image-and-speech kind "remains scarce, and one of the reasons is intrinsic to the data used".
  - Progress needs better understanding of biological systems and "the subsequent generation of practically relevant data in sufficient quantities".
  - Its highlights include: "Data should not be detached from a hypothesis, its representation, and the method in a data-scarce area."
- **Commercial affiliations:**
  - Academic (Cambridge; EMBL-EBI for Cortés-Ciriano, per Claude's recollection).
  - Bender has had industry roles and advisory positions. The article's competing-interest statement was not checked.
- **Methodological limits:**
  - A narrative review and opinion, not an empirical test.
  - Written in 2020, before the foundation-model era. Its argument about data scarcity predates the models now on offer, so a 2026 reader may judge it partly overtaken; that is a reason to pair it with A22.
- **Relevance to Lilly:**
  - It supports the reading that Lilly's advantage, if any, lies in its **data**, the "over $1 billion" of data underlying TuneLab (C15), more than in compute.
  - It gives an independent basis for the scientific-reliability tension, adding to A22 (BCG-authored) and A24 (INTERESTED).

## Area 5: Pharma R&D cost estimates after 2016

Three independent estimates published from 2020 onward. They differ by method and sample. ~~Report them as a range, not as a single number.~~ **Corrected (E13): do not combine them; see `research/rd-cost-comparison.md`.** None of them includes Lilly-specific cost data.

### F07. Sertkaya et al.: drug development costs, 2000–2018 (HHS/ASPE)
- **Title:** "Costs of Drug Development and Research and Development Intensity in the US, 2000-2018."
- **Authors:** Aylin Sertkaya, Trinidad Beleche, Amber Jessup, Benjamin D. Sommers.
- **Date and citation:** *JAMA Network Open*, June 28, 2024; 7(6):e2415445; doi:10.1001/jamanetworkopen.2024.15445. Checked.
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11214120/
- **Findings (Key Points, 2018 dollars):**
  - Mean cost was **$172.7 million**.
  - It rose to **$515.8 million** including failures.
  - It rose to **$879.3 million** including failures and capital costs.
  - The ratio of R&D spending to total sales rose from 11.9% to 17.7% from 2008 to 2019.
- **Affiliations and funding (checked):**
  - Eastern Research Group, Inc. (Sertkaya), a contractor, and the US Department of Health and Human Services, Office of the Assistant Secretary for Planning and Evaluation.
  - Funded by HHS/ASPE under contract.
  - Sommers reported grants and fees "outside the submitted work". No industry funding was disclosed.
- **Methodological limits (the authors' own):**
  - Clinical-phase costs "may be underestimated due to reporting lags and lack of early-phase or non-US trial data".
  - Nonclinical-phase cost data "are sparse".
  - The figures are means, not medians.
- **Relevance to Lilly:**
  - Gives the baseline AI claims to compress: failures and capital roughly quintuple the out-of-pocket cost.
  - The preclinical stage, where TuneLab and the lab operate, is the stage where the authors say the data are sparsest. That limits any claim about how much AI could save there.

### F08. Wouters, McKee & Luyten: R&D investment per new medicine, 2009–2018
- **Title:** "Estimated Research and Development Investment Needed to Bring a New Medicine to Market, 2009-2018."
- **Authors:** Olivier J. Wouters, Martin McKee, Jeroen Luyten.
- **Date and citation:** *JAMA*, March 3, 2020; 323(9):844–853; doi:10.1001/jama.2020.1166.
- **Correction (checked):** **corrected September 20, 2022** (JAMA 328(11):1111). The data changes came from errors in a source study of clinical-trial success rates.
- **URLs:**
  - Corrected article: https://pmc.ncbi.nlm.nih.gov/articles/PMC7054832/
  - Correction notice: https://pmc.ncbi.nlm.nih.gov/articles/PMC9490507/
- **Findings (corrected text, 2018 dollars):**
  - Median capitalized R&D per new drug, including failed trials: **$985.3 million** (95% CI $683.6M–$1,228.9M).
  - Mean: **$1,335.9 million** (95% CI $1,042.5M–$1,637.5M).
  - By therapeutic area, medians ranged from $765.9M (nervous system) to $2,771.6M (antineoplastic and immunomodulating).
  - Only 63 of 355 approved products (18%) had usable data.
  - **Use only the corrected figures.** The pre-correction median circulates widely.
- **Commercial affiliations:** academic (LSE, LSHTM, KU Leuven). The funding and disclosure section was not extracted.
- **Methodological limits (the authors' own):**
  - The sample over-represents smaller firms, orphan drugs and first-in-class products.
  - It has no data from large firms that do not report R&D for individual drugs. **That gap includes companies like Lilly**, which limits how far the results generalize.
- **Relevance to Lilly:**
  - An independent counterweight to industry-funded estimates.
  - It shows how much the cost depends on therapeutic area. That matters for any claim of the form "AI will save X% of R&D".

### F09. RAND: typical drug-development cost skewed by outliers
- **Title (press release):** "Typical Cost of Developing a New Drug Is Skewed by Few High-Cost Outliers."
- **Underlying paper:** "Use of Clinical Trial Characteristics to Estimate Costs of New Drug Development," *JAMA Network Open*.
  - Title taken from the RAND page's related-content link.
  - The paper itself and its exact citation were **not fetched or checked**.
- **Authors:** Andrew W. Mulcahy (lead), Stephanie Rennane, Daniel Schwam, Reid Dickerson, Lawrence Baker, Kanaka Shetty (RAND).
- **Date:** press release January 7, 2025. Checked.
- **URL:** https://www.rand.org/news/press/2025/01/07.html
- **Findings (from the release):**
  - Covers 38 drugs approved by the FDA in 2019.
  - Median direct R&D cost was **$150M**, against a mean of **$369M**.
  - After adjusting for capital costs and failures, the median was **$708M** and the mean **$1.3B**.
  - Excluding two drugs lowered the mean 26%, to $950M.
  - "20 large companies accounted for 81 percent of all patient-months and had 27 percent lower mean and median costs per patient-month."
- **Commercial affiliations:**
  - RAND is a nonprofit.
  - The study was funded by **Arnold Ventures**, a philanthropy that funds drug-pricing reform work. It is not commercially interested, but its funding comes with a policy stance, and readers should be told.
- **Methodological limits:**
  - A single approval year and only 38 drugs.
  - Costs are allocated to drugs using company-wide SEC data per patient-month, which is a modeled estimate.
  - Claude read the press release only.
- **Relevance to Lilly:**
  - Large firms like Lilly may already have lower costs per patient-month. That raises the bar for AI's marginal contribution.
  - The large gap between median and mean warns against using one headline "cost per drug" in the case.

## Areas 6 and 7: Competitor AI strategy, and organization and culture

**Coverage is thin, and both items rest on what Sanofi's CEO says about Sanofi.** These are journalists' accounts of a competitor CEO's own claims (COMPANY claims carried by INDEPENDENT outlets). They show how a peer CEO **frames** AI leadership. They **do not** show that Sanofi's approach works.

### F10. Semafor: "How Paul Hudson runs Sanofi's AI 'Fight Club'"
- **Author:** Andrew Edgecliffe-Johnson, CEO Editor, Semafor. Checked.
- **Date:** September 12, 2025. Checked.
- **URL:** https://www.semafor.com/article/09/12/2025/how-paul-hudson-runs-sanofis-ai-fight-club
- **Findings (Hudson's statements as reported):**
  - Hudson calls peers who delegate AI strategy to their chief digital officer "Idiots", and says "You don't delegate the revolution".
  - He created a cross-functional "AI Fight Club" of one non-AI person from each major function, meeting once or twice a year.
  - He has raised Sanofi's R&D budget from €5 billion to €8.5 billion a year.
  - He opens drug development committee meetings with an AI agent's assessment of whether a drug should advance, "because the agent doesn't have a career at stake".
  - He frames AI's value as "ROAI" (return on AI).
- **Commercial affiliations:**
  - Semafor is editorially independent.
  - The subject is a Lilly competitor's CEO, promoting his own company's approach.
- **Methodological limits:**
  - A single-source interview published in a newsletter ("first appeared in The CEO Signal").
  - Quotations may be edited; no transcript.
  - The claims about results ("wins we never thought were possible") are not evidenced.
- **Relevance to Lilly:**
  - A sharp contrast for the governance question: who should lead AI at Lilly, Ricks or a delegated executive (Rau as CIDO; Fuchs as chief AI officer)?
  - A different organizational model from Lilly's capital-heavy one: distributed, low-cost, culture-led, against owned compute and a co-innovation lab.

### F11. Fortune: Sanofi CEO says businesses should stop "AI washing"
- **Author:** Alexa Mikhail, Fortune. Checked.
- **Date:** November 11, 2024. Checked.
- **URL:** https://fortune.com/2024/11/11/sanofi-ceo-ai-washing-biopharma-companies-tech-implementation/
- **Findings:**
  - At Fortune's Global Forum, Hudson said "There is a lot of AI washing and CEOs talking about AI projects".
  - He described Sanofi's AI ethical review board, which projects "are required to go through".
  - He distinguished "expert AI" (drug discovery) from "snackable AI" (everyday tools).
  - He said "We need to be a bit more sophisticated in how we calibrate the AI."
- **Commercial affiliations:**
  - Fortune is editorially independent; this is conference coverage.
  - The subject is a competitor CEO.
- **Methodological limits:**
  - A short conference write-up of a CEO's own statements.
  - The "18,000" daily-user figure is Hudson's estimate and unverified.
- **Relevance to Lilly:**
  - A peer CEO's warning against overstating AI, useful next to Ricks's own "early innings" caution (C21).
  - An example of a governance mechanism (an ethics review board) that the case could ask whether Lilly has. Claude has **not** checked whether Lilly has one.

---

## Evidence not found (reported, not filled)

1. **Independent analyst assessments of Lilly's AI strategy and capital allocation (area 1).**
   - **No usable pre-cutoff source was found.** Search results were secondary blogs or promotional sites, which Claude rejected.
   - The one named analyst comment found ("Citi analysts") came from coverage published **after** 2026-01-12, and its wording is unverified. Excluded.
   - Sell-side notes are paywalled.
   - **Suggested route:** Kogod library access (Capital IQ, Bloomberg, Refinitiv) for analyst notes dated September 2025 to January 12, 2026. Or earnings-call Q&A, where analysts' questions are on record. A16-type trade press may quote analysts. G15 stays open.
2. **Independent evidence that Lilly's NVIDIA dependency is costly or risky in practice.**
   - F01 and F02 show the general concern. Nothing found measures Lilly's own switching costs or terms. The lab's contract terms are undisclosed (C11).
3. **Any security assessment of TuneLab.**
   - No independent audit, penetration test or academic analysis of TuneLab was found. C07 stays "security unverified".
4. **Independent sources on competitors other than Sanofi.**
   - For Roche/Genentech, AstraZeneca and Novartis, the pre-cutoff material found was company releases or pages (COMPANY), consulting interviews (INTERESTED), or low-quality aggregator blogs (rejected).
   - None was added.
   - If the Supplement needs a competitor table, company releases are acceptable for "what each firm announced", labeled as COMPANY claims. They cannot show outcomes.
5. **Peer-reviewed research on organizational and cultural barriers inside pharma R&D (area 7).**
   - A 2019 *Clinical Therapeutics* interview study (11 semistructured interviews with AI companies working in pharma/biotech) appeared in search results. The journal page refused the fetch (HTTP 403), so its **title, authors and findings are unverified** and it is not listed above.
   - No peer-reviewed study of AI adoption among pharma R&D scientists themselves was found. The student may retrieve the *Clinical Therapeutics* paper through the AU library.

## Searches and fetches that did not succeed

| Item | Result |
|------|--------|
| Autorité summary PDF (24a05_summary.pdf) | Fetch failed; press release used instead |
| *Clinical Therapeutics* 2019 article | HTTP 403 |
| PubMed record for Wouters (F08 first attempt) | Returned no usable text; the PMC copy was used |
| RAND underlying paper | Not fetched; release only |

## AI-process notes for the record

- **Mislabelled URL:** Claude's candidate list attached the Bender & Cortés-Ciriano PMC link to **Part 1**; the page is **Part 2**. Caught on reading the fetched page. A minor instance of the E07 pattern (a mislabelled link).
- **Pre-correction figure in circulation:** the search results gave Wouters' **pre-correction** median. The corrected figure differs. The correction notice was located and the corrected text read.
- **Affiliations from memory:** affiliations not read from fetched pages are marked as Claude's recollection. They should be checked before any of them appears in a case document.
