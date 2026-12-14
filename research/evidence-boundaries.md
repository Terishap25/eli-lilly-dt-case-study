# Evidence boundaries: what the sources can and cannot show

**Purpose:** requirements 3, 4, 6 and 7 of the student's 2026-12-14 instructions. This file
records how deeply each new source was read, and where general evidence must not be
turned into a claim about Lilly.
**Prepared by:** Claude Code (Opus 5.5), 2026-12-14, the same session that found the
sources. Not independently checked.

---

## 1. Reading depth: full text vs. abstract only (requirement 3)

"Full text held" means the complete source is on this machine. "Read" lists what Claude
actually read; a source can be held in full and still have been read only in part. Do not cite
any finding from a part that was not read without reading it first.

| ID | Source | Full text held? | Where | What Claude read |
|----|--------|-----------------|-------|------------------|
| F01 | Autorité de la concurrence, press release (2024) | Yes (release). **The 24-A-05 opinion itself: no** | Committed | The release. **Opinion not read**: cite findings as the release's |
| F02 | Davis et al., GPU portability (ICS '25; arXiv v4) | Yes | Committed (CC BY-NC-SA PDF) | Abstract, author block, conclusion, acknowledgments, Figure 5 summary values |
| F03 | Pejó et al., collaborative drug discovery privacy (arXiv 2022) | Yes | Committed (CC BY-NC-ND PDF) | Abstract, author block, conclusions, acknowledgments. **Attack results tables not read** |
| F04 | Krüger et al., *J Cheminform* 2025 (preprint 2024) | Yes | Committed (CC BY text) | Abstract, discussion (first part), funding, competing interests, affiliations. **Results tables not read** |
| F05 | Zhu, Liu & Han, NeurIPS 2019 | Yes | `_restricted/` only | Abstract, introduction, conclusion, acknowledgments |
| F06 | Bender & Cortés-Ciriano, Part 2 (2021) | Yes | Committed (CC BY text) | Abstract, highlights, affiliations, conflict of interest, acknowledgments. **Body not read in full** |
| F07 | Sertkaya et al. (2024) | Yes | Committed (CC BY text) | Key points, methods (data, capital rate, nonclinical imputation), stage-share results, limitations, disclosures |
| F08 | Wouters et al. (2020, corrected 2022) | Yes | `_restricted/` only | Abstract, intro (DiMasi restatement), capitalisation method, limitations, disclosures, affiliations |
| F09 | Mulcahy et al., RAND (2025) + RAND release | Yes | Committed (CC BY text; release) | Abstract, methods (data sources, dollar base, capital rate), limitations, disclosures; full release |
| F10 | Semafor on Sanofi (2025) | Yes | `_restricted/` only | Whole article |
| F11 | Fortune on Sanofi (2024) | Yes | `_restricted/` only | Whole article |
| A14 | DiMasi et al. (2016) | **No: abstract only** | Notes | Abstract and affiliations |
| A25 | Fuchs, *Inside the ICE House* (2025) | Yes (edited publisher transcript) | `_restricted/` only | Whole transcript |
| A26 | pharmaphorum on Fuchs (2024) | Yes | `_restricted/` only | Whole article |

**Change from the earlier follow-up report:** F02, F03, F04 and F09 were "abstract or release only" there; full texts were obtained today.

## 2. Federated-learning privacy: general vulnerability ≠ TuneLab vulnerability (requirement 4)

**What is established about TuneLab** (C07):
- It uses federated learning, hosted by a third party (A1). The vendor names Rhino FCP and NVIDIA FLARE (A2, vendor claim).
- Lilly can refine its models with contributed data (A16).
- **No security assessment of TuneLab was found.**

**What the literature shows, in general:**

| Source | What it demonstrates | Setting | Why it does not transfer automatically to TuneLab |
|---|---|---|---|
| F05 | Training data can be reconstructed from shared gradients | Images and text, 2019 | No molecular data; predates common defences |
| F03 | Information leaks through **model updates** in a MELLODDY-like setting; leakage through the shared model's **output** is limited because the attacker needs labelled training data; secure aggregation works "as long as the composition of clients is fixed"; differential privacy cost "intolerable" accuracy | Public data standing in for pharma data | The authors stress results "may exhibit different performances on actual private pharma data". MELLODDY, not TuneLab |
| F04 | Black-box membership inference identifies some training molecules (e.g., 23 of 859 in one model at zero false-positive rate); minority-class molecules are most exposed; graph models leak less | **Published** models, classification only | Requires an attacker with similar data; does not reconstruct molecules; TuneLab's exposure depends on what it publishes and to whom, which is undisclosed |

**Rule for drafting:**
- Write: "Research on federated and shared models shows that X can occur, under conditions Y."
- Then ask whether Lilly has assessed TuneLab against such attacks: **a question, not an answer.**
- **Never** write that TuneLab "is vulnerable", "leaks" or "is secure".

## 3. NVIDIA: ecosystem dependency ≠ Lilly-specific switching costs (requirement 6)

**What is established about Lilly's reliance on NVIDIA** (all COMPANY or vendor sources):
- Supercomputer: "more than 1,000 B300 GPUs" (A3).
- Co-innovation lab with NVIDIA, "up to $1 billion" over five years (A5).
- TuneLab: built on NVIDIA FLARE, per the vendor (A2).
- BioNeMo: NVIDIA announced other life-sciences partners the same day (B1).

This shows **concentration** of Lilly's AI stack on one supplier, at several layers.

**What the independent evidence shows, in general:**
- **F01:** a competition regulator flagged the sector's "dependence on Nvidia's CUDA chip programming software" and possible risks from chip suppliers. These are *potential* risks in an opinion, not findings of abuse. The same release notes alternatives "are also beginning to emerge".
- **F02:** portable programming models give no guarantee of equal performance across NVIDIA and AMD GPUs. **But** the same paper finds "improved performance portability across models, particularly for SYCL" compared with earlier studies. It reports out-of-the-box results on scientific proxy applications, **not AI training or drug-discovery workloads**.

**What is not established:**
- Lilly's contract terms, prices, exclusivity or exit provisions (undisclosed; C11).
- Any estimate of what moving off NVIDIA would cost Lilly.
- Whether Lilly's software is CUDA-specific.

**Rule for drafting:**
- "Lilly's AI infrastructure is concentrated on NVIDIA at several layers (A2, A3, A5)" is supportable.
- "Industry dependence on CUDA has drawn regulatory attention (F01), and moving code between GPU vendors carries performance risk (F02)" is supportable.
- "Lilly faces high switching costs" or "Lilly is locked in" is **not** supportable. Frame it as a question for Ricks.

## 4. No pre-decision analyst commentary (requirement 7)

**Recorded as a research limitation.**

- **Searches run** (Claude Code, 2026-12-14): sell-side and independent analyst views of Lilly's AI strategy and capital allocation, published by 2026-01-12.
- **Result:** no usable pre-cutoff analyst assessment.
  - Candidates were secondary blogs or promotional sites, which were rejected.
  - The one named analyst comment found ("Citi analysts") appeared in coverage published **after** 2026-01-12 and is excluded under the hindsight rule (D19).
- **Why this is likely:** sell-side research is paywalled; free coverage of the Sept 2025 – Jan 2026 announcements reports Lilly's statements rather than analyst views.
- **Effect on the case:**
  - The case cannot say how investors or analysts judged the AI programme before the decision date.
  - Statements such as "analysts welcomed…" or "the market saw…" are **prohibited** unless a dated, named source is found.
  - The capital-allocation tension must rest on Lilly's own disclosures (A5, A12, Q3) and the independent cost literature (`rd-cost-comparison.md`).
- **How it could be closed (student):** Kogod library databases (Capital IQ, Bloomberg, Refinitiv) for notes dated Sept 2025 – 12 Jan 2026; or analyst questions in the Q3 2025 earnings-call transcript (30 Oct 2025), where questions and answers are on record.
- **Status:** G15 stays open; tracked as VD07 in `verification-debt.yaml`.
