# Minghao Liu

I lead an AI research team at **Accenture**. I work on world models, language model reasoning and self-improving agents. I earned my PhD at UC Santa Cruz and worked on 3D faces and avatars at Meta Reality Labs and ByteDance.

[Website](https://mikelmh025.github.io/Minghao-web-page/) · [Interactive demos](https://mikelmh025.github.io/Minghao-web-page/projects/#demos) · [Publications](https://mikelmh025.github.io/Minghao-web-page/pub/) · [Hugging Face](https://huggingface.co/mikelmh025) · [Google Scholar](https://scholar.google.com/citations?user=Th8DIfYAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/minghao-liu-mliu40/)

## Work in progress · World models

**What changes when a barrier moves?** In P23 I hold the launch fixed, use 16 input frames and compare two seconds of predicted motion with a simulator. This replay shows one selected scene.

<a href="https://mikelmh025.github.io/Minghao-web-page/projects/#world"><img width="610" src="https://mikelmh025.github.io/Minghao-web-page/assets/research/p23-poster.png" alt="P23 replay with a fixed launch. The ball hits the original barrier and misses the shifted one."></a>

[Replay P23](https://mikelmh025.github.io/Minghao-web-page/projects/#world) · [Research notes](https://mikelmh025.github.io/Minghao-web-page/research/#worlds) · [Video](https://mikelmh025.github.io/Minghao-web-page/assets/research/p23.mp4) · [Hand-coded physics playground](https://mikelmh025.github.io/Minghao-web-page/labs/world-model-playground/) · [Playground code](https://github.com/mikelmh025/world-model-playground)

## Selected papers and projects

### Confidence Dynamic Gain · ICML 2026

How should a model choose between competing answers? Across four models and four math benchmarks, CDG averaged **74.6%** accuracy, compared with **69.2%** for majority voting.

[Paper](https://arxiv.org/abs/2605.25244) · [Table 1](https://arxiv.org/pdf/2605.25244#page=6) · [Code](https://github.com/Accenture/CDG) · [Explore reasoning traces](https://mikelmh025.github.io/Minghao-web-page/labs/reasoning-trace-explorer/)

### Human and AI classification errors · AAAI 2025 Oral

When both predictions were wrong, two models picked the same class **78.75%** of the time. A model and a human agreed **34.96%** of the time. We paired our predictions with existing [CIFAR-N annotations](https://github.com/UCSC-REAL/cifar-10-100n).

[Paper](https://doi.org/10.1609/aaai.v39i13.33568) · [Code](https://github.com/mikelmh025/human-ai-classification-errors) · [Project](https://mikelmh025.github.io/Minghao-web-page/labs/human-ai-perception/) · [Test confidence-based deferral](https://mikelmh025.github.io/Minghao-web-page/labs/human-ai-perception/#team) · [Paired votes](https://huggingface.co/datasets/mikelmh025/human-ai-classification-errors) · [65 checkpoints](https://huggingface.co/mikelmh025/human-ai-classification-errors)

### GenIR · NeurIPS 2025

A generated image makes a search system’s interpretation visible. Follow a recorded query as feedback changes the next image.

[Paper](https://arxiv.org/abs/2506.06220) · [Project](https://visual-generative-ir.github.io/) · [Code](https://github.com/mikelmh025/generative_ir) · [Replay a search](https://mikelmh025.github.io/Minghao-web-page/labs/genir-explorer/)

### Vision and data

- **Tag-based avatars · NeSy 2025** — [Paper](https://proceedings.mlr.press/v284/liu25a.html) · [Code](https://github.com/mikelmh025/Tag-based-avatar) · [Match hairstyle tags](https://mikelmh025.github.io/Minghao-web-page/labs/avatar-tags/)
- **Clothing-ADC · 2024 preprint** — [Paper](https://arxiv.org/abs/2408.11338) · [Code](https://github.com/mikelmh025/Clothing-ADC) · [Explore curation](https://mikelmh025.github.io/Minghao-web-page/labs/adc/)
- **ChainGAN · ICPR 2022** — [Paper](https://ieeexplore.ieee.org/document/9956704) · [Code](https://github.com/mikelmh025/ICPR22_ChianGAN) · [Compare low-light scenes](https://mikelmh025.github.io/Minghao-web-page/labs/chaingan/)

## Earlier code

- **2025** · [Image annotation](https://github.com/mikelmh025/Mturk_annotation_page) — Single and multiple selection templates for Mechanical Turk.
- **2023** · [Vision experiments](https://github.com/mikelmh025/vision_framework) — PyTorch training loops and samplers for image classification.
- **2021** · [Laplacian pyramid blending](https://github.com/mikelmh025/LPB) — Multiscale image blending in Python, with [original comparisons](https://github.com/mikelmh025/LPB/tree/main/vsBaseline).

## Teaching and games

[Interactive slides](https://mikelmh025.github.io/Minghao-web-page/projects/#slides) · [Meowdoku](https://github.com/mikelmh025/meowdoku-solver) · [Browser arcade](https://mikelmh025.github.io/Minghao-web-page/arcade/arcade.html)
