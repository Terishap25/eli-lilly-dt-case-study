# The Algorithm and the Molecule: Technical Supplement

**Technical Supplement** to the Main Case: ITEC-617 Information and Technology, American University, Kogod School of Business, Fall 2026. Prepared by Terisha Poudel.

> **AI-Assisted Case Study** for classroom discussion, prepared with Claude Code (Opus 5.5) and the Agentic AI Case Study Starter Kit v4.5.0. It explains the economics and technologies behind the Main Case for non-specialists. Sources are dated on or before January 12, 2026; bracketed IDs refer to *Additional Sources and Evidence*; uncited explanations are marked *(general background)*. Verification by independent AI sessions, not human review, is recorded in the repository.

---

## 1. The Economics of Pharmaceutical R&D

Developing a new medicine is expensive, slow and mostly unsuccessful. Estimates of the cost per approved drug depend heavily on method, so they should be compared only with their definitions attached. Counting failed projects and the cost of capital, Wouters, McKee and Luyten put the median at $985 million in 2018 dollars, using public filings that over-represent smaller firms [F08]. A RAND team, allocating company R&D spending to clinical-trial activity, put the median at $708 million and the mean at $1.31 billion in 2019 dollars [F09]. An older and widely cited estimate of $2.56 billion, in 2013 dollars, came from confidential data supplied by ten companies [A14]. Each answers a slightly different question; they are not a range.

Failure is common, and the estimates above include spending on failed projects [F08, F09]. One author, whose firm advocates a particular AI approach, cites a "nearly 95% failure rate between Phase 1 and BLA" (the application for approval) [A24].

The market is large. IQVIA, a data and services company, forecasts global medicine spending of "$2.4Tn by 2029" at list prices [A29], and reported that, excluding the pandemic peaks of 2020 and 2021, biopharma funding "reached a 10-year high of $102 billion in 2024" [A28]. No sufficiently reliable market-size estimate for AI-enabled drug discovery was identified in the sources reviewed; published figures depend on how *AI drug discovery* is defined.

## 2. The Drug Development Lifecycle

The FDA describes five steps [F14]. In **discovery and development**, thousands of compounds may be candidates, but only a small number look promising after early testing. **Preclinical research**, in the laboratory (in vitro) and in living organisms (in vivo), asks whether a drug could cause serious harm. Before testing in people, a developer must go through the **Investigational New Drug (IND)** process. **Clinical research** then proceeds in phases: **Phase 1** (20 to 100 volunteers; safety and dosage), **Phase 2** (up to several hundred patients; efficacy and side effects) and **Phase 3** (300 to 3,000 patients over one to four years; efficacy and monitoring of adverse reactions). The developer then files a **New Drug Application (NDA)** containing everything from preclinical to Phase 3 data, and safety monitoring continues after approval [F14].

Attrition is steep. Historical industry success rates cited in one review were about 40% to 65% in Phase I and 30% to 40% in Phase II, from separate studies [A22]. A better early molecule can be worth a great deal later: the economic logic behind AI in discovery.

## 3. AI-Enabled Discovery and Foundation Models

The FDA defines **machine learning** as "a set of techniques that can be used to train AI algorithms to improve performance at a task based on data" [A13]. In discovery, such models learn from past experiments to predict properties of untested molecules, as TuneLab's do [A1]. **Generative** models go further and produce new content, here candidate molecular structures *(general background)*. A **foundation model** is the product of an initial, compute-intensive training phase on large datasets, which can then be adapted to narrower tasks through fine-tuning [F01]; NVIDIA and Lilly said they would build such models "for biology and chemistry" [A5].

Property prediction from historical data is already available to outside companies, for example through TuneLab in exchange for their data [A1]. Faster timelines and higher clinical success are anticipated benefits. Early evidence is promising but limited: most AI-first molecules in the clinic act on "previously established targets" [A24], and the main analysis of their clinical success describes itself as preliminary [A22].

## 4. Federated Learning and Data Privacy

Drug companies guard their experimental data, yet models improve with more data. **Federated learning** addresses this by moving the model rather than the data: each participant trains a copy on its own data, and only the resulting updates are combined on a central server [A16]. The MELLODDY project, in which ten pharmaceutical companies (Lilly not among them) trained models this way on an audited platform, reported gains for most partners, with returns that flattened as data was added [A23].

Federated learning reduces exposure; it does not by itself guarantee privacy. Research has shown that shared updates can reveal information about the underlying training data [F05], that this risk applies to collaborative drug discovery [F03], and that published drug-discovery models can reveal whether a given molecule was in their training set [F04]. Defenses exist, but they typically cost some accuracy [F03]. A platform's privacy depends on its design and controls, which outsiders can judge only through independent testing.

## 5. Accelerated Computing

Training large models requires processors that perform many calculations at once. **Graphics processing units (GPUs)**, originally designed for graphics, do this far faster than general-purpose chips for AI workloads [F13]. France's competition authority called NVIDIA's GPUs and **CUDA** programming software essential for training generative AI, alongside other firms' accelerators, and reported concern about dependence on CUDA [F01]. Code can increasingly be moved across GPU vendors through portable programming models, though performance is not guaranteed and the cited tests used scientific-computing benchmarks rather than AI workloads [F02].

Companies can rent cloud capacity, share national facilities or own a system *(general background)*. Lilly chose ownership [A3]. Denmark's Gefion supercomputer, by contrast, is owned and operated by a company funded by the Novo Nordisk Foundation and Denmark's state investment fund, and offered to outside customers; it runs on 1,528 NVIDIA H100 GPUs [F13]. GPU counts across generations are not directly comparable *(general background)*.

## 6. Competitive Landscape

Peers are pursuing AI along different paths, with little public evidence on results.

- **Sanofi** is the most visible example of CEO-led AI. Chief executive Paul Hudson has criticized "AI washing," requires projects to pass an AI ethical review board [F11], and says peers who delegate AI strategy to a digital officer are mistaken [F10]; these are company statements reported by the press.
- **Collaborative models**: the MELLODDY companies, including AstraZeneca, GSK, Novartis and Bayer, pooled learning without pooling data [A23].
- **AI-native biotech companies** build their pipelines around AI from the start; their clinical results are the basis of the early success-rate evidence [A22]. Some, such as Insitro, joined TuneLab [A16].
- **Technology suppliers**: on January 12, 2026, NVIDIA announced BioNeMo collaborations with other companies, including Thermo Fisher [B1].

No source in this case compares AI spending across pharmaceutical companies.

## 7. Scientific and Regulatory Validation

A model's prediction is a hypothesis, not a result; it gains credibility through **prospective testing**, predicting the outcome of experiments not yet run and then running them *(general background)*. The FDA's January 2025 draft guidance sets out a risk-based framework for establishing an AI model's credibility for a defined context of use (the specific role a model plays in a decision), but it applies to AI that produces information supporting regulatory decisions and states that it "does not address the use of AI models (1) in drug discovery" [A13]. That exclusion does not leave discovery unregulated in effect: any candidate a model helps find must still complete preclinical research, the IND process and clinical trials, and be approved through an NDA, like any other drug [F14]; biologics use a BLA *(general background)*.

## 8. Glossary

- **NDA / BLA**: New Drug Application, which must "demonstrate that a drug is safe and effective for its intended use" [F14]; a Biologics License Application is the counterpart for biologics *(general background)*.
- **Capitalized cost**: R&D cost including the cost of capital (the return forgone while money is tied up) [F08, F09].
- **Dry lab / wet lab** *(general background)*: computational research / physical laboratory experiments.
- **Federated learning**: training a shared model across parties without moving their raw data [A16].
- **Fine-tuning**: adapting a trained model to a narrower task with additional data, a distinct stage after training [F01].
- **Foundation model**: a model produced by an initial, large-scale training process during which its parameters, known as "weights," are determined [F01].
- **GPU**: a processor with "massively parallel processing capabilities," on which AI models run faster than on general-purpose CPUs [F13].
- **Incretin**: a gut hormone (such as GLP-1 or GIP) that regulates blood sugar and appetite; *(general background)*; Lilly calls Mounjaro and Zepbound its "incretin portfolio" [Q3].
- **Membership inference**: an attack that determines whether a specific record was used to train a model [F04].
- **Target** *(general background)*: the biological molecule, usually a protein, that a drug is designed to act on.
