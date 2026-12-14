# Pharmaceutical R&D cost estimates: a like-for-like comparison

**Purpose:** requirement 5 of the student's 2026-12-14 instructions. Compare the R&D cost
estimates by method, publication date, inflation adjustment and definition, and **do
not combine incomparable estimates into one range**.
**Prepared by:** Claude Code (Opus 5.5), 2026-12-14. Every figure below was read from the
source file named in its row. No independent agent has checked this table.
**None of these estimates describes Lilly's own costs.** All are industry-level.

---

## 1. The four estimates side by side

| | DiMasi et al. (A14) | Wouters et al. (F08) | Sertkaya et al. (F07) | Mulcahy et al., RAND (F09) |
|---|---|---|---|---|
| **Published** | *J Health Econ*, online 12 Feb 2016 | *JAMA*, 3 Mar 2020; **corrected 20 Sep 2022** | *JAMA Netw Open*, 28 Jun 2024 | *JAMA Netw Open*, 2 Jan 2025 |
| **Drugs and period** | 106 new drugs, randomly selected | 63 of 355 FDA approvals, 2009–2018 | Trial-level cost model, data spanning 2000–2018 | 38 FDA approvals in 2019; firm R&D 2014–2019 |
| **Cost data** | Confidential survey of **10 firms** | Public: SEC filings, Drugs@FDA, ClinicalTrials.gov | ClinicalTrials.gov, FDA internal databases, Medidata, IQVIA GrantPlan (negotiated trial contracts) | S&P Capital IQ (firm selection), SEC filings, Citeline Trialtrove; firm R&D allocated per patient-month |
| **Statistic** | Mean | **Median and mean** | **Mean only** | **Median and mean** |
| **Stages covered** | To approval ($2,558M); post-approval R&D added separately ($2,870M) | To approval | **Nonclinical through postmarketing** | All R&D activity through approval |
| **Failures included?** | Yes | Yes | In two of its three measures | Yes ("discontinued products") in the adjusted figure |
| **Real cost of capital** | 10.5% | 10.5% | **11.0%** | **8.1%** |
| **Dollar base** | **2013 $** | **2018 $** (US CPI) | **2018 $** (Medical Care CPI for the intensity series) | **2019 $** (firm R&D expenses, per methods) |
| **Headline figures** | Out-of-pocket mean **$1,395M**; capitalised **$2,558M**; with post-approval **$2,870M** | Capitalised incl. failures: median **$985.3M**; mean **$1,335.9M** | Mean cash **$172.7M**; with failures **$515.8M**; with failures and capital **$879.3M** | Direct: median **$150M**, mean **$369M**. Adjusted for capital and discontinuation: median **$708M**, mean **$1.31B** |
| **Funding / independence** | UNKNOWN: Tufts CSDD funding and disclosures not checked; data supplied by firms | INDEPENDENT (academic); McKee grants "outside the submitted work" | INDEPENDENT: HHS/ASPE contract; ERG contractor | INDEPENDENT: Arnold Ventures grant (funder "had no role" in design or analysis); Baker: Genentech grants outside the work, spouse at Takeda |
| **Main limitation** | Firm-supplied, unverifiable data; 2013 dollars; abstract only read | Excludes large firms that don't report per-drug R&D, **firms like Lilly**; smaller firms over-represented | Means only; nonclinical cost **imputed from DiMasi's 44.6% ratio**, not measured; clinical costs "may be underestimated" | One approval year, 38 drugs; costs are modelled allocations; excludes private firms and non-US-listed large firms (e.g., Roche) |
| **How much Claude read** | Abstract only (Europe PMC) | Abstract, methods excerpts, limitations, disclosures | Key points, methods, stage-share results, limitations, disclosures | Abstract, methods (data and capitalisation), limitations, disclosures |

## 2. What may and may not be put together

**Do not write a single range such as "$700 million to $2.9 billion".** That would mix:
- medians with means;
- three different capital rates (8.1%, 10.5%, 11.0%). A capitalised figure is very sensitive to this rate;
- three dollar bases (2013, 2018, 2019);
- different stage definitions: DiMasi's $2,558M stops at approval; Sertkaya's includes postmarketing;
- different samples: DiMasi (10 large firms, confidential), Wouters (mainly smaller firms), RAND (US-listed firms, large ones included).

**Comparisons that are fair, with caveats stated:**

| Pair | Why it is fair | Caveat to state |
|---|---|---|
| Wouters median $985.3M vs. RAND median $708M | Both are medians, both capitalised and include failures, both through approval | Capital rates differ (10.5% vs 8.1%); dollar bases differ (2018 vs 2019); samples differ |
| Wouters mean $1,335.9M vs. RAND mean $1.31B | Same as above, for means | Same caveats. The similarity may partly reflect the offsetting rate and sample differences |
| Any median vs. its own mean | Within one study | RAND: the mean is pulled up by a few outliers (excluding two drugs lowers it 26%, per the RAND release) |

**Sertkaya's $879.3M** is a mean that runs through postmarketing at an 11% capital rate, so
it is not directly comparable with the others. Its best use is internal: it shows how
the cost multiplies as failures and capital are added ($172.7M → $515.8M → $879.3M).

**DiMasi's $2,558M** is the most-cited figure and the only one built on confidential firm data.
It is in 2013 dollars. Wouters' restatement of the DiMasi series in 2018 dollars ("$2.8 billion in 2013") is
**Wouters' conversion**, and must be attributed to Wouters if used.

## 3. Suggested wording for the case documents (student to approve)

Name each figure with its definition rather than blending them. For example:

> Independent estimates of what it costs to bring one new drug to market vary with method. Counting failed projects and the cost of capital, Wouters, McKee and Luyten (2020, corrected 2022) put the **median** at $985 million in 2018 dollars, using public filings that over-represent smaller firms. A RAND team (2025), allocating firm-level R&D to clinical-trial activity, put the **median** at $708 million and the **mean** at $1.31 billion for drugs approved in 2019. An earlier industry-data study by DiMasi and colleagues (2016) estimated a **mean** of $2.56 billion in 2013 dollars.

## 4. What this means for an AI-in-discovery case (analysis, not a finding about Lilly)

- **Where AI acts.** Sertkaya et al. report that the nonclinical stage is **6.8%** of mean cash cost, but **27.0%** once failures are counted and **40.2%** once failures and capital are counted. That suggests early-stage improvements matter more than the cash figures imply, because they cut downstream failures and time.
  - **Caveat that must travel with the number:** Sertkaya's nonclinical cost was **imputed** by applying DiMasi's 44.6% preclinical-to-clinical ratio, so the 40.2% share is not an independent measurement.
- **Large firms may already be cheaper per unit of R&D.** RAND finds the 20 largest firms had 27.4% lower mean and 26.7% lower median cost per patient-month. AI's marginal saving at a firm of Lilly's size may therefore be smaller than estimates built on smaller firms suggest.
- **Lilly's own figures** are $10,990.6M of R&D in FY2024 (A12, C16) and $3,465.7M in Q3 2025 (Q3, C22). **Do not divide them by approvals** to derive a "Lilly cost per drug"; none of the studies above does that for a single firm, and the result would be meaningless without the pipeline structure.
