---
date: 2026-12-08
title: "A 9.5M-parameter robot policy; GPU joules per layer at 20 ms"
url: https://lizhouyu.github.io/technical_posts/posts/liteva-frozen-eyes-joules-per-layer/
tags: [robot-computing, energy, thermal, data-center, gpu, grid, academia]
key_points:
  - "LiteVA (arXiv 2612.07734): 9.54M-parameter task-conditioned policy, 78.5% on RoboTwin 2.0 vs SmolVLA 30.3%, 50-action chunk in 14.2 ms on Jetson AGX Orin."
  - "Frozen Eyes (arXiv 2612.06637): single 192-dim state replaces dense patch rollouts; 90.0% on Push-T, 0.63 s/plan, ~200x faster than DINO-WM."
  - "Wattribution (arXiv 2611.40821): per-layer GPU energy from 20 ms NVML samples; prefill up to two thirds of long-prompt energy; 4.8% median prediction error on unseen configs."
  - "AdaptShift (arXiv 2611.41045): iteration-level DVFS in SGLang, up to 40.2% GPU energy saved, 1.67x tokens per joule vs NVIDIA default."
  - "arXiv 2612.07601: 500 MW IEEE 118-bus study prices earlier energization; higher delay value favors co-located generation."
---

## Summary

Five verified items for 2026-12-08: LiteVA's 9.54M-parameter task-conditioned policy, Frozen Eyes' 192-dim latent planning, Wattribution's per-layer GPU energy at 20 ms, AdaptShift's iteration-level DVFS, and a 500 MW interconnection-economics study.

Read the full brief: https://lizhouyu.github.io/technical_posts/posts/liteva-frozen-eyes-joules-per-layer/

## Also noted

- KANRoute (arXiv 2612.06719)
- PCP (arXiv 2612.06518)
- Amazon waterless cooling (Dec 4 company post)
- CSAC (arXiv 2612.07160)
- YOLO channel pruning (arXiv 2612.06692)
