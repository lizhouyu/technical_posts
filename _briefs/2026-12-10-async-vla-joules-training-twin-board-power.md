---
date: 2026-12-10
title: "Async robot inference saves 144 J a try; a twin for training jobs and board power"
url: https://lizhouyu.github.io/technical_posts/posts/async-vla-joules-training-twin-board-power/
tags: [robot-computing, vla, inference, energy, digital-twin, data-center, gpu, flexibility, academia, industry]
key_points:
  - "Async VLA execution on Jetson Thor (arXiv 2612.12567): fixed-grid asynchronous pi0.5 on an SO101 arm saves a median 144 J per attempt (95% CI -174 to -112) over 246 preregistered paired blocks; timeouts are 17% of attempts but take about half the energy, so the total-energy ratio is only 0.92."
  - "vla-hip (arXiv 2612.13120): one HIP engine runs eleven open VLA policies on the Radeon 8060S of a Ryzen AI Max+ 395, 1.7-3.7x faster than the best PyTorch setup and 3-13x lower energy per inference than the existing ROCm engine."
  - "MGraph (arXiv 2612.11421): compiles a 100K-GPU training job into an all-rank dependency graph twin (41.8 s, 7.4 MB), adds <0.1% overhead, raises per-GPU effective TFLOPs by >15%, and traces two live slowdowns to one machine each."
  - "WattDelta (arXiv 2612.14635): models the GPU board power limit as a shared budget; ranks kernel designs with 92.2-99.3% direction accuracy and predicts 1,392 held-out schedules within 0.4% median error, while showing a faster kernel can deliver zero speedup."
  - "Mercury Computing (Latitude Media, Dec 8): USD 4.5M seed, end-to-end flexibility programs for vertically integrated utilities; average 88% load cut at a Charlotte AI data center during grid events, validated by the regional utility."
---

Five verified items for 2026-12-10: asynchronous VLA execution energy on a real robot, vla-hip on an AMD APU, MGraph's training-job dependency twin, WattDelta's board-power-aware schedule prediction, and Mercury Computing's utility-grade flexibility program.

Read the full brief: https://lizhouyu.github.io/technical_posts/posts/async-vla-joules-training-twin-board-power/

## Also noted

- Midwest data-center flexibility (arXiv 2612.12400)
- MIT AI Systems Dataset (arXiv 2612.12118)
