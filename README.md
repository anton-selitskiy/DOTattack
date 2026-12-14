# DOTattack — project page

Project page and audio samples for **"Discrete Optimal Transport is a Strong Audio Adversarial Attack"**
(Selitskiy, Shahriyar, Prakasan — IJCB 2026).
[arXiv 2509.14959](https://arxiv.org/abs/2509.14959) · [DOI](https://doi.org/10.1109/IJCB69177.2026.11800406)

## GitHub Pages

The site is static. In the repo settings enable **Pages → Deploy from branch → main / root**; it serves at
`https://<user>.github.io/DOTattack/`. `index.html` loads `samples/index.json` over http, so it must be viewed
through Pages (or a local `python3 -m http.server`), not opened as a `file://`.

```
index.html              the page
assets/pipeline.png     Fig. 1 (pipeline)
assets/tsne_*.png       Fig. 2–3 (embedding t-SNE)
samples/index.json      sample manifest (scores); the notebook overwrites this
samples/<tag>/*.wav     per-sample audio
CITATION.cff            citation
```

`samples/index.json` ships with **illustrative placeholder scores** and no audio; a banner flags this. Replace it
by running the notebook.

## Regenerating the samples

`DOTattack_illustration_ASVspoof.ipynb` builds every sample with the same models as the paper
(WavLM-Large + prematched HiFi-GAN, AASIST, ECAPA-TDNN). Set `PAGE_DIR` to a clone of this repo and run
**Section 7**; it writes `samples/<tag>/*.wav` and a real `samples/index.json`, and **Section 8** regenerates the
t-SNE figure. Commit the `samples/` folder and push.

Needs the ASVspoof 2019 LA dataset and (for the OT2 pool) LibriSpeech train-clean-100.
