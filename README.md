# PerfPruner

**Beyond Attention and Similarity: Performance-Grounded Visual Token Pruning**

ICLR 2027 · [OpenReview](https://openreview.net/forum?id=ZKdBab2WX6) · [Paper (PDF)](https://openreview.net/pdf?id=ZKdBab2WX6)

Shishen Gu, Ruobei Zhang, Boen Wang, Jiequan Cui, Qingshan Xu, Beier Zhu, and Richang Hong

**[Open the PerfPruner project →](https://github.com/Eurek001/Efficient-and-Robust-Visual-Token-Compression-for-MLLMs/tree/main/PerfPruner)**

PerfPruner now lives alongside OOD-VTP in [Efficient and Robust Visual Token Compression for MLLMs](https://github.com/Eurek001/Efficient-and-Robust-Visual-Token-Compression-for-MLLMs). The PerfPruner directory has its own experiment notes and release status. The implementation is pending release.

## How PerfPruner works

PerfPruner estimates how much each visual token contributes to the likelihood of a correct response. We measure this contribution by masking different subsets of tokens on a small training set, then train a lightweight predictor to estimate token importance on new inputs.

At inference time, the predictor scores tokens without access to a reference answer. A score-constrained determinantal point process (SDPP) selects a diverse subset of high-scoring tokens, reducing redundancy while keeping the underlying multimodal model frozen.

## Citation

```bibtex
@inproceedings{gu2027perfpruner,
  title     = {Beyond Attention and Similarity: Performance-Grounded Visual Token Pruning},
  author    = {Gu, Shishen and Zhang, Ruobei and Wang, Boen and Cui, Jiequan and Xu, Qingshan and Zhu, Beier and Hong, Richang},
  booktitle = {International Conference on Learning Representations},
  year      = {2027},
  url       = {https://openreview.net/forum?id=ZKdBab2WX6}
}
```
