# The Algorithm and the Molecule: Technical Supplement

**Technical Supplement** to the Main Case: ITEC-617 Information and Technology, American University, Kogod School of Business, Fall 2026. Prepared by Terisha Poudel.

> **DRAFT: AI-Assisted Case Study.** Compiled with AI assistance (Claude Code, Opus 5.5) using the Agentic AI Case Study Starter Kit v4.5.0. Quotes, data points and claims are being verified.
>
> This supplement explains the industry economics and technologies behind the Main Case for readers without a pharmaceutical or computer science background. Sources are dated on or before January 12, 2026. Bracketed IDs refer to *Additional Sources and Evidence*. Where a passage explains a general concept without a cited source, it is marked *(general background)*.

---

## 1. The Economics of Pharmaceutical R&D

Developing a new medicine is expensive, slow and mostly unsuccessful. Estimates of the cost per approved drug depend heavily on method, so they should be compared only with their definitions attached. Counting failed projects and the cost of capital, Wouters, McKee and Luyten put the median at $985 million in 2018 dollars, using public filings that over-represent smaller firms [F08]. A RAND team, allocating company R&D spending to clinical-trial activity, put the median at $708 million and the mean at $1.31 billion in 2019 dollars [F09]. An older and widely cited estimate of $2.56 billion, in 2013 dollars, came from confidential data supplied by ten companies [A14]. These figures are not a range; each answers a slightly different question.

Most of the cost comes from failure. One author, whose firm advocates a particular approach to AI drug development, cites a "nearly 95% failure rate between Phase 1 and BLA" (the application for approval) [A24].

The market that funds this spending is large. IQVIA, a data and services company, forecasts global medicine spending of "$2.4Tn by 2029" at list prices [A29], and reported that biopharma funding "reached a 10-year high of $102 billion in 2024" [A28]. This supplement gives no market size for AI-enabled drug discovery itself: no estimate found was independently sourced, and published figures depend on how *AI drug discovery* is defined.

## 2. The Drug Development Lifecycle

*(General background.)* A drug passes through broad stages. In **discovery**, scientists choose a biological **target** linked to a disease, then search for molecules that act on it and refine the most promising into a **lead candidate**. **Preclinical** work tests safety and behavior in the laboratory and in animals. Clinical trials follow in humans: **Phase I** (safety, small groups), **Phase II** (early evidence of effect) and **Phase III** (large confirmatory trials). The company then files for regulatory approval, and monitoring continues after launch.

Attrition is steep. Historical industry success rates cited in one review were about 40% to 65% in Phase I and 30% to 40% in Phase II, from separate studies [A22]. A better molecule early can therefore be worth a great deal later, which is the economic logic behind AI in discovery.

## 3. AI-Enabled Discovery and Foundation Models

*(General background.)* Most AI in discovery is **machine learning**: models learn patterns from past experiments and predict properties of untested molecules, such as how a drug is absorbed or whether it is toxic. **Generative** models go further and propose new molecular structures. A **foundation model** is trained on very large, broad datasets and then adapted (**fine-tuned**) to specific tasks; NVIDIA and Lilly said they would build such models "for biology and chemistry" [A5].

What is established and what is anticipated should be kept apart. Property prediction from historical data is in routine use; Lilly's TuneLab offers models of this kind [A1]. Faster timelines and higher clinical success are anticipated benefits. Early evidence is promising but limited: most AI-first molecules in the clinic act on "previously established targets" [A24], and the main analysis of their clinical success describes itself as preliminary [A22].

## 4. Federated Learning and Data Privacy

Drug companies guard their experimental data, yet models improve with more data. **Federated learning** addresses this by moving the model rather than the data: each participant trains a copy on its own data, and only the resulting updates are combined on a central server [A16]. The MELLODDY project, in which ten pharmaceutical companies (Lilly not among them) trained models this way on an audited platform, reported gains for most partners, with returns that flattened as data was added [A23].

Federated learning reduces exposure; it does not by itself guarantee privacy. Research has shown that shared updates can reveal information about the underlying training data [F05], that this risk applies to collaborative drug discovery [F03], and that published drug-discovery models can reveal whether a given molecule was in their training set [F04]. Defenses exist, but they typically cost some accuracy [F03]. A platform's privacy therefore depends on its specific design and controls, which outsiders can judge only through independent testing.

## 5. Accelerated Computing

Training large models requires processors that perform many calculations at once. **Graphics processing units (GPUs)**, originally designed for graphics, do this far faster than general-purpose chips for AI workloads [F13]. France's competition authority described NVIDIA's GPUs, combined with its **CUDA** software (which programmers use to run code on those chips), as essential for training generative AI models, alongside accelerators from major digital companies, and reported concern about the sector's dependence on CUDA [F01]. Code can increasingly be moved across GPU vendors through portable programming models, though performance is not guaranteed and the cited tests used scientific-computing benchmarks rather than AI workloads [F02].

Companies can obtain computing power in different ways: by renting cloud capacity, by sharing national or consortium facilities, or by owning a system. Lilly chose ownership [A3]. Denmark's Gefion supercomputer, by contrast, is owned and operated by a company funded by the Novo Nordisk Foundation and Denmark's state investment fund, and offered to outside customers; it runs on 1,528 NVIDIA H100 GPUs [F13]. GPU counts across generations are not directly comparable.

## 6. Competitive Landscape

Lilly's peers are pursuing AI along different paths, and public evidence on their results is as limited as for Lilly.

- **Sanofi** is the most visible example of CEO-led AI. Chief executive Paul Hudson criticized "AI washing" [F11], requires projects to pass an AI ethical review board [F11], and has said peers who delegate AI strategy to a digital officer are mistaken [F10]. These are company statements reported by the press.
- **Collaborative models**: the MELLODDY companies, including AstraZeneca, GSK, Novartis and Bayer, pooled learning without pooling data [A23].
- **AI-native biotech companies** build their pipelines around AI from the start; their clinical results are the basis of the early success-rate evidence [A22]. Some, such as Insitro, joined TuneLab [A16].
- **Technology suppliers**: on January 12, 2026, NVIDIA announced BioNeMo collaborations with other companies, including Thermo Fisher [B1].

No source in this case compares AI spending across pharmaceutical companies.

## 7. Scientific and Regulatory Validation

A model's prediction is a hypothesis, not a result. It gains credibility through **prospective testing**: predicting the outcome of experiments not yet run, then running them. The FDA's January 2025 draft guidance sets out a risk-based framework for establishing an AI model's credibility for a defined **context of use**, but it applies to AI that produces information supporting regulatory decisions and states that it "does not address the use of AI models (1) in drug discovery" [A13]. *(General background.)* That exclusion does not leave discovery unregulated in effect: any candidate a model helps find must still pass the same preclinical and clinical requirements as any other drug before approval.

## 8. Glossary

- **Agentic AI**: AI systems that plan and carry out multistep tasks with limited human direction.
- **BLA / NDA**: Biologics License Application / New Drug Application, the filings that request FDA approval.
- **Capitalized cost**: R&D cost including the return investors forgo while money is tied up.
- **Context of use**: the specific role a model plays in a decision, which determines how much evidence its credibility needs [A13].
- **Dry lab / wet lab**: computational research / physical laboratory experiments.
- **Federated learning**: training a shared model across parties without moving their raw data.
- **Fine-tuning**: adapting a pretrained model to a narrower task with additional data.
- **Foundation model**: a large model trained on broad data, adaptable to many tasks.
- **GPU**: a processor built for massively parallel calculation.
- **Incretin**: a gut hormone (such as GLP-1 or GIP) that regulates blood sugar and appetite; *(general background)*; Lilly calls Mounjaro and Zepbound its "incretin portfolio" [Q3].
- **Membership inference**: an attack that determines whether a specific record was used to train a model [F04].
- **Target**: the biological molecule, usually a protein, that a drug is designed to act on.
