# DOTattack — project page

Project page for **"Discrete Optimal Transport is a Strong Audio Adversarial Attack"**
(Selitskiy, Shahriyar, Prakasan — IJCB 2026).
[arXiv 2509.14959](https://arxiv.org/abs/2509.14959) · [DOI](https://doi.org/10.1109/IJCB69177.2026.11800406)

[Audio samples](https://anton-selitskiy.github.io/DOTattack)


## Regenerating the samples

`DOTattack_illustration_ASVspoof.ipynb` builds every sample with the same models as the paper
(WavLM-Large + prematched HiFi-GAN, AASIST, ECAPA-TDNN). 

Needs the ASVspoof 2019 LA dataset and (for the OT2 pool) LibriSpeech train-clean-100.

The metrics evaluation is the same as in [kDOT-VC](https://github.com/anton-selitskiy/dotvc)

## Citation

If you use this code or these samples, please cite:

A. Selitskiy, S. A. Shahriyar, and J. Prakasan, "Discrete Optimal Transport is a Strong Audio Adversarial Attack,"
in *2026 IEEE International Joint Conference on Biometrics (IJCB)*, 2026, pp. 1–8.
doi: [10.1109/IJCB69177.2026.11800406](https://doi.org/10.1109/IJCB69177.2026.11800406)

```bibtex
@InProceedings{DOTattack,
  author    = {Selitskiy, Anton and Shahriyar, Shaikh Akib and Prakasan, Jishnuraj},
  title     = {Discrete Optimal Transport is a Strong Audio Adversarial Attack},
  booktitle = {2026 IEEE International Joint Conference on Biometrics (IJCB)},
  year      = {2026},
  pages     = {1--8},
  doi       = {10.1109/IJCB69177.2026.11800406}
}
```