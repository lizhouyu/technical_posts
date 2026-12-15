---
date: 2026-12-15
title: "2026-12-15: Async VLA energy math; GPU power twins; changepoint HESS ramps"
url: "https://lizhouyu.github.io/technical_posts/posts/async-vla-energy-gpu-power-twins-hess-ramps/"
tags: [robotics, vla, energy, dvfs, digital-twin, gpu-power, hess, power-ramps]
key_points:
  - "Async VLA on Jetson Thor cuts first-pass compute energy 20% (-144 J), but 17% timeouts consume ~half of total energy (arXiv:2612.12567)."
  - "Open HIP engine vla-hip runs 11 VLAs on AMD Ryzen AI Max+ 395 iGPU at 1.7-3.7x PyTorch ROCm speed and 3-13x less energy than vla.cpp (arXiv:2612.13120)."
  - "Dédale-Sim models per-GPC spatiotemporal DVFS across Ampere, Hopper, and Blackwell (1.6-3.5% concurrent MAE), saving 9.8-17.6% energy (arXiv:2612.19598)."
  - "WattDelta models firmware power-cap coupling across GPU kernels, predicting 1,392 held-out schedules within 0.4% median error (arXiv:2612.14635)."
  - "Adaptive changepoint HESS control cuts row-level GPU training ramp rates by 91.5% mean / 91.6% P95 in real time (arXiv:2612.19548)."
---
