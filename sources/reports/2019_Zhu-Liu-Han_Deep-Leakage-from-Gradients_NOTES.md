# F05 — Zhu, Liu & Han, "Deep Leakage from Gradients" (NeurIPS 2019)

| Field | Value |
|---|---|
| Citation | Ligeng Zhu, Zhijian Liu, Song Han. arXiv:1906.08935 (v1 21 Jun 2019; v2 19 Dec 2019); NeurIPS 2019 |
| URL | https://arxiv.org/abs/1906.08935 |
| Affiliation (read from the paper) | Massachusetts Institute of Technology (all three) |
| Support (read from the paper) | Acknowledges MIT-IBM Watson AI Lab, Intel, Facebook and AWS "for supporting this work". No pharma or NVIDIA support stated |
| Tier | T2 — full PDF local in `_restricted/` (arXiv non-exclusive licence: not redistributable) |
| Independence | INDEPENDENT of Lilly and NVIDIA (academic; tech-industry support noted) |
| Read | Abstract, introduction, conclusion, acknowledgments. Experiments not reviewed |

## Findings
- "we show that it is possible to obtain the private training data from the publicly shared gradients."
- Recovery is "pixel-wise accurate for images and token-wise matching for texts".
- Conclusion: leakage "can be only prevented when defense strategies starts to degrade the accuracy". Gradient pruning was the most effective defence tested.

## Limits for this case
- Images and text, not molecular data; 2019 attack, before later defences (secure aggregation, differential privacy) were widely adopted. **Not evidence about TuneLab.** Use it to explain that "federated" does not by itself mean "private".
