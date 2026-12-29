<div align="center">

# World Models Need a Physical Registry

### Learning Internal Predictive States for Physically Plausible World Models

**Shinseong Kim**<sup>1,2&#9733;</sup> &nbsp; Jaeseok Jeong<sup>1</sup> &nbsp; Jianlong Fu<sup>2</sup> &nbsp; Youngjung Uh<sup>1&#9993;</sup>

<sup>1</sup>Yonsei University &nbsp;&nbsp; <sup>2</sup>Microsoft Research Asia
<br><sub>&#9733; First author &nbsp;&middot;&nbsp; &#9993; Corresponding author</sub>

<a href="https://arxiv.org/abs/2610.16365"><img src="https://img.shields.io/badge/arXiv-2610.16365-b31b1b?logo=arxiv&logoColor=white" alt="arXiv"></a>
<a href="https://grainsack.github.io/physical-registry/"><img src="https://img.shields.io/badge/Project-Page-34d399?logo=googlechrome&logoColor=white" alt="Project page"></a>
<a href="https://grainsack.github.io/physical-registry/#teaser"><img src="https://img.shields.io/badge/Teaser-Video-f5923c?logo=youtube&logoColor=white" alt="Teaser video"></a>
<a href="https://huggingface.co/GrainSack"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-weights%20coming%20soon-ffd21e" alt="Hugging Face"></a>

<a href="https://grainsack.github.io/physical-registry/#teaser"><img src="assets/gifs/teaser_title.gif" width="88%" alt="Teaser preview"></a>
<br><sub>&#9654; <a href="https://grainsack.github.io/physical-registry/#teaser">Watch the 2-minute teaser</a></sub>

</div>

> **TL;DR.** Physical Registry adds dedicated, forecast-initialized registry slots inside a video DiT. The slots co-evolve with video tokens, receive future-representation supervision, and stay readable, so predicted dynamics become an explicit state of the generator. The **Physical Registry Selector (PRS)** reads these slots to pick a candidate future *before* full denoising.

## News

- **[2026-12]** Teaser video released on the [project page](https://grainsack.github.io/physical-registry/#teaser).
- **[2026-10]** Paper released on [arXiv](https://arxiv.org/abs/2610.16365).

## Release plan

The code and model weights are not public yet. This repository will host the official implementation.

- [x] Paper on [arXiv](https://arxiv.org/abs/2610.16365)
- [x] Project page and teaser video
- [ ] Inference code, including the Physical Registry Selector (PRS)
- [ ] Model weights on Hugging Face

Watch or star the repository to be notified when the code is released.

## Contents

- [Overview](#overview)
- [Method](#method)
- [Physical Registry Selector (PRS)](#physical-registry-selector-prs)
- [Results](#results)
- [Gallery](#gallery)
- [Citation](#citation)
- [Acknowledgements](#acknowledgements)

## Overview

**Problem.** Existing video generation models jointly encode appearance and dynamics in video tokens, limiting independent control of dynamics.

**Question.** Where inside the generator should predictions of scene evolution live?

**Our answer: a Physical Registry**, a set of registry slots that are

1. **Dedicated**: separate slots inside the video DiT, alongside the video latent rather than within it;
2. **Forecast-initialized**: initialized from an observation-conditioned forecast of a JEPA encoder and predictor;
3. **Future-supervised**: a registry reader is aligned to future-representation features;
4. **Readable**: the slots co-evolve with video tokens, and their readouts can be used at inference.

## Method

<p align="center"><img src="assets/figures/method.jpg" width="100%" alt="Method overview"></p>

- **Dedicated and co-evolving.** Temporally grounded registry slots inside the video DiT co-evolve with video tokens through the shared DiT blocks.
- **Forecast-initialized.** Registry slots are initialized from an observation-conditioned forecast of a JEPA encoder and predictor G<sub>&phi;</sub>.
- **Future-supervised and readable.** A registry reader is supervised with future-representation features (&#8466;<sub>align</sub>), making predicted dynamics an explicit, readable state. The video stream keeps the flow-matching loss: &#8466; = &#8466;<sub>FM</sub> + &lambda; &#8466;<sub>align</sub>.
- **Read out at inference.** The same registry provides the readouts used for the PRS score.

**Where should prediction live?** A controlled comparison on Physics-IQ Verified with Cosmos v2.5 2B (center-view training, held-out left/right view evaluation) shows that a dedicated predictive state gives the largest gain.

| Variant | Mechanism | Registry | Alignment | Readout | I2V | V2V |
|:--|:--|:-:|:-:|:-:|:-:|:-:|
| Vanilla fine-tuning | &ndash; | &#10007; | &#10007; | &#10007; | 41.3 | 46.4 |
| REPA | Feature alignment | &#10007; | &#10003; | &#10007; | 41.8 <sub>(+0.5)</sub> | 46.9 <sub>(+0.5)</sub> |
| Cross-attention | External context | &#10007; | &#10007; | &#10007; | 43.1 <sub>(+1.8)</sub> | 49.2 <sub>(+2.8)</sub> |
| AdaLN | Feature modulation | &#10007; | &#10007; | &#10007; | 45.1 <sub>(+3.8)</sub> | 48.3 <sub>(+1.9)</sub> |
| Joint generation | Joint denoising | &#10007; | &#10003; | &#10007; | 45.1 <sub>(+3.8)</sub> | 48.0 <sub>(+1.6)</sub> |
| Registry only | Dedicated predictive state | &#10003; | &#10007; | &#10003; | 45.0 <sub>(+3.7)</sub> | 50.3 <sub>(+3.9)</sub> |
| **Physical Registry (ours)** | **Dedicated predictive state** | **&#10003;** | **&#10003;** | **&#10003;** | **51.2 (+9.9)** | **55.1 (+8.7)** |

Gains in brackets are over vanilla fine-tuning. **The full Physical Registry gains +9.9 (I2V) and +8.7 (V2V), more than twice the next-best variant**: a dedicated registry helps on its own, and future supervision on the registry gives the largest gain.

## Physical Registry Selector (PRS)

<p align="center"><img src="assets/figures/prs.jpg" width="100%" alt="Physical Registry Selector"></p>

PRS selects a future from registry states before full denoising. Candidates share the same forecast initialization and are ranked from registry readouts over a K-step prefix by

r = 1 &minus; mean cos(readout, forecast), &nbsp; pick = argmax r,

and only the selected trajectory continues for the remaining D&minus;K steps. Post-hoc best-of-N selection (WMReward) instead finishes every candidate and ranks the completed videos with an external evaluator.

<p align="center"><img src="assets/figures/prs_speed.jpg" width="100%" alt="PRS speedup and early selection"></p>

- **2.84&ndash;4.06&times;** end-to-end speedup over post-hoc best-of-N selection (WMReward).
- At default PRS settings: **+5.6&ndash;15.9%** I2V over each backbone's own Plain baseline (4 backbones).

## Results

### Physics-IQ Verified

The Physical Registry lifts Physics-IQ Verified (physical plausibility) on all 4 backbones.

<p align="center"><img src="assets/figures/piq.jpg" width="100%" alt="Physics-IQ Verified results"></p>

Each row is one backbone. The first score column is the backbone alone; the two **Ours** columns add the Physical Registry (PR), then the Physical Registry Selector (PRS) on top of it. Gains over the backbone are shown in brackets.

**Image-to-video (I2V)**

| Backbone | Backbone alone | **Ours**: + PR | **Ours**: + PR + PRS |
|:--|:-:|:-:|:-:|
| Cosmos 3 Nano 16B | 30.18 | 36.01 <sub>(+5.83)</sub> | **40.27** <sub>(+10.09)</sub> |
| Cosmos 3 Nano 16B&dagger; | 37.3* | 43.56 <sub>(+6.26)</sub> | **45.81** <sub>(+8.51)</sub> |
| Cosmos v2.5 2B | 30.65 | 33.71 <sub>(+3.06)</sub> | **39.08** <sub>(+8.43)</sub> |
| WAN 2.2 I2V-A14B | 32.2* | 38.44 <sub>(+6.24)</sub> | **40.58** <sub>(+8.38)</sub> |
| WAN 2.2 TI2V-5B | 27.7* | 29.24 <sub>(+1.54)</sub> | **32.03** <sub>(+4.33)</sub> |
| *Reference, no registry:* Cosmos 3 Super 64B&dagger; | 42.7* | | |

**Video-to-video (V2V)**

| Backbone | Backbone alone | **Ours**: + PR | **Ours**: + PR + PRS |
|:--|:-:|:-:|:-:|
| Cosmos 3 Nano 16B | 38.78 | 45.12 <sub>(+6.34)</sub> | **46.78** <sub>(+8.00)</sub> |
| Cosmos 3 Nano 16B&dagger; | 46.45 | 49.54 <sub>(+3.09)</sub> | **52.06** <sub>(+5.61)</sub> |
| Cosmos v2.5 2B | 37.40 | 42.33 <sub>(+4.93)</sub> | **47.67** <sub>(+10.27)</sub> |
| *Reference, no registry:* Cosmos 3 Super 64B&dagger; | 48.02 | | |

With the Physical Registry and PRS, Cosmos 3 Nano 16B&dagger; (45.81 I2V, 52.06 V2V) scores above the 4&times; larger Cosmos 3 Super 64B&dagger; (42.7, 48.02).

<sub>&dagger; LLM-expanded prompt. Backbone alone = mean over 10 candidates, or the published number (*). PR = Physical Registry, PRS = Physical Registry Selector.</sub>

### WorldModelBench

Instruction following, physics and common sense ([WorldModelBench](https://arxiv.org/abs/2502.20694), NeurIPS 2025). Backbone &rarr; + Physical Registry.

| Backbone | Physical adherence (0&ndash;5) | Total (0&ndash;10) |
|:--|:-:|:-:|
| Cosmos 3 Nano 16B | 4.50 &rarr; **4.82** (+0.32) | 8.13 &rarr; **8.83** (+0.69) |
| Cosmos v2.5 2B | 4.43 &rarr; **4.54** (+0.11) | 8.12 &rarr; **8.19** (+0.07) |
| WAN 2.2 I2V-A14B | 4.45 &rarr; **4.53** (+0.07) | 8.28 &rarr; **8.43** (+0.15) |
| WAN 2.2 TI2V-5B | 4.35 &rarr; **4.50** (+0.14) | 8.24 &rarr; **8.41** (+0.17) |

### EWMBench

Robot episodes, Cosmos 3 Nano 16B. Backbone &rarr; + Physical Registry (0&ndash;1, higher is better).

| Scene consistency | HSD (motion) | NDTW (motion) | DYN (motion) |
|:-:|:-:|:-:|:-:|
| 0.855 &rarr; **0.895** | 0.328 &rarr; **0.351** | 0.305 &rarr; **0.378** | 0.383 &rarr; **0.459** |

## Gallery

More examples, at full resolution with prompts, are on the [project page](https://grainsack.github.io/physical-registry/).

### Physics-IQ: backbone vs. Physical Registry

Each pair starts from the same conditioning input: the pretrained Cosmos 3 Nano 16B backbone on the left, the same backbone with the Physical Registry on the right. These are the generations behind Figure 3 in the paper.

<table>
<tr>
<td align="center" width="50%"><b>Solid mechanics: balls collide</b><br><img src="assets/gifs/piq_pair1.gif" width="100%"><br><sub>Backbone: after the collision, the balls attract each other and the yellow ball splits.<br>Ours: after the collision, the balls separate.</sub></td>
<td align="center" width="50%"><b>Fluid dynamics: liquid in an inverted jar</b><br><img src="assets/gifs/piq_pair2.gif" width="100%"><br><sub>Backbone: the inverted jar disappears.<br>Ours: liquid climbs up the inverted jar.</sub></td>
</tr>
<tr>
<td align="center"><b>Optics: a rolling ball and its reflection</b><br><img src="assets/gifs/piq_pair3.gif" width="100%"><br><sub>Backbone: the ball in the mirror is not symmetrical to the real one.<br>Ours: the ball in the mirror moves symmetrically to the real one.</sub></td>
<td align="center"><b>Thermodynamics: paper under rising smoke</b><br><img src="assets/gifs/piq_pair4.gif" width="100%"><br><sub>Backbone: the paper does not follow the rising smoke.<br>Ours: the paper follows the rising smoke.</sub></td>
</tr>
<tr>
<td align="center"><b>Magnetism: a wrench rotates toward a magnet</b><br><img src="assets/gifs/piq_pair5.gif" width="100%"><br><sub>Backbone: the wrench flies to the magnet and jumps out.<br>Ours: the wrench is attracted to the magnet and stays.</sub></td>
<td></td>
</tr>
</table>

### Registry-mediated motion transfer

We replace the forecast in the Physical Registry with JEPA encoder features of a motion source, keeping the initial frame, prompt and noise fixed. The prompt describes no motion: *"A small smooth white sphere and a plain tabletop in a fixed-camera side view. Neutral background, consistent lighting, one continuous shot."*

<p align="center"><img src="assets/gifs/transfer1.gif" width="100%" alt="Bounce suppression from a heavy motion source"></p>
<p align="center"><sub><b>Bounce suppression from a heavy motion source (bowling ball).</b> With the native forecast (A), the sphere bounces three times with diminishing height. With the motion-source features in the registry (B), it shows no visible rebound.</sub></p>

<p align="center"><img src="assets/gifs/transfer2.gif" width="100%" alt="Descent transfer from a slowly descending motion source"></p>
<p align="center"><sub><b>Descent transfer from a slowly descending motion source (balloon).</b> With the native forecast (A), the sphere first touches the table at 0.375 s. With the motion-source features (B), it descends more slowly through the same height band (478 ms vs. 371 ms, 1.29&times;) and first touches the table at 0.500 s.</sub></p>

### Beyond Physics-IQ: robotics, driving and natural scenes

Cosmos 3 Nano 16B with the Physical Registry on WorldModelBench prompts (the examples in the paper's appendix). Each clip starts from the benchmark's first frame and text instruction.

<p align="center"><img src="assets/gifs/wmb_robotics.gif" width="100%" alt="Robotics examples"></p>
<p align="center"><sub>The robotic arm slides a towel across the table &middot; places a pot on the yellow cloth &middot; opens the cardboard box &middot; picks up the purple tool from the toolbox.</sub></p>

<p align="center"><img src="assets/gifs/wmb_driving_nature.gif" width="100%" alt="Driving, industrial and natural scenes"></p>
<p align="center"><sub>The autonomous vehicle accelerates around the curve &middot; stops on the roadside &middot; the excavator places a large rock into a pit &middot; a powerful waterfall flows over a snow-covered cliff into a river.</sub></p>

## Citation

If you find this work useful, please cite:

```bibtex
@article{kim2026physicalregistry,
  title   = {World Models Need a Physical Registry: Learning Internal
             Predictive States for Physically Plausible World Models},
  author  = {Kim, Shinseong and Jeong, Jaeseok and Fu, Jianlong and Uh, Youngjung},
  journal = {arXiv preprint arXiv:2610.16365},
  year    = {2026}
}
```

## Acknowledgements

We build on the [NVIDIA Cosmos](https://github.com/nvidia-cosmos) and [Wan 2.2](https://github.com/Wan-Video/Wan2.2) video models, and evaluate on [Physics-IQ](https://github.com/google-deepmind/physics-IQ-benchmark), [WorldModelBench](https://github.com/WorldModelBench-Team/WorldModelBench) and [EWMBench](https://github.com/AgibotTech/EWMBench). Physics-IQ benchmark scenes are from Motamed et al., *Do generative video models understand physical principles?*, with videos released under CC BY 4.0. All clips shown here are model outputs re-encoded for the web; the only overlay is the red ball-tracking dot on the motion-transfer clips.
