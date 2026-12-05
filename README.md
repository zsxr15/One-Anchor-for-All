# One Anchor for All: Unified Multilingual and Multimodal Safety Alignment for LVLMs

**AAAI 2027 · CCF-A**

Enyi Shi, Fei Shen<sup>†</sup>, Chuancheng Shi, Linxia Zhu, Shuyi Miao, Jinhui Tang<sup>✉</sup>, Tat-Seng Chua

<sup>†</sup> Project Lead &nbsp; <sup>✉</sup> Corresponding Author

[Paper](https://arxiv.org/abs/2607.27917) | [PDF](https://arxiv.org/pdf/2607.27917)

## 🔥 News

- **[2026.12.01]** 🎉 *One Anchor for All* has been accepted to the **AAAI 2027 Main Track**!<br>
  **CCF-A · Acceptance rate: 13.19%**

## Abstract

As large vision-language models (LVLMs) are deployed globally, the combination of multilingual instructions and visual information makes malicious attacks more covert and sophisticated than ever before. However, existing methods isolate language and modality defenses, which, coupled with the scarcity of safety data and high fine-tuning costs, makes it difficult for models to defend against compound attacks. To address this severe challenge, we propose a neuron-level cross-dimensional safety alignment framework driven by modality- and language-shared safety neurons (MLS-Neurons). First, we identify monolingual and unimodal safety neurons by comparing responses to harmful and benign samples, quantifying functional saliency through activation strength and downstream impact. Then, by intersecting these unimodal neurons within each language, we extract modality-shared safety neurons (MS-Neurons) responsive to both visual and textual risks, bridging the safety representation gap between modalities. Furthermore, using English as a semantic anchor, we intersect MS-Neurons across languages to identify modality- and language-shared safety neurons (MLS-Neurons), serving as key defenses against compound attacks. Finally, we update only this minimal subset of shared neurons (~0.03% of parameters), transferring English-only safety supervision to multilingual and multimodal scenarios. Extensive experiments show that our method significantly outperforms state-of-the-art approaches across diverse multilingual and multimodal safety benchmarks while preserving general utility.

## Framework Overview

<p align="center">
  <img src="framework.png" alt="Framework Overview" width="100%">
</p>

## Code Release

The code will be released later.

## Citation

If you find our work useful, please consider citing our paper:

```bibtex
@article{shi2026one,
  title={One Anchor for All: Unified Multilingual and Multimodal Safety Alignment for LVLMs},
  author={Shi, Enyi and Shen, Fei and Shi, Chuancheng and Zhu, Linxia and Miao, Shuyi and Tang, Jinhui and Chua, Tat-Seng},
  journal={arXiv preprint arXiv:2607.27917},
  year={2026}
}
```
