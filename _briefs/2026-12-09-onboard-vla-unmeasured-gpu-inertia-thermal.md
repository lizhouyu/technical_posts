---
date: 2026-12-09
title: "On-board VLA quantization backfires; unmeasured GPU energy; low-inertia thermal cliffs"
url: https://lizhouyu.github.io/technical_posts/posts/onboard-vla-unmeasured-gpu-inertia-thermal/
tags: [robot-computing, energy, thermal, digital-twin, data-center, gpu, grid, academia]
key_points:
  - "GemNav (arXiv 2612.12066): single-forward TensorRT readout runs fully on-board Jetson Thor in 261 ms (Orin 398 ms vs 962 ms autoregressive); 4-bit quantization adds 42-138% latency and breaks image-goal."
  - "GlanceDrive (arXiv 2612.12009): delta-token Glance + Gaze Policy + One-Pass Decide cuts driving VLA compute up to 10.1x and closed-loop AlpaSim step latency 4.5x."
  - "WattGPU+ (arXiv 2612.11374): predicts unseen-GPU LLM power (15.4% median error) and weekly Azure-trace service energy (11.0% median error, ~3x better than baselines)."
  - "Coupled grid-thermal twin (arXiv 2612.10376): MATLAB/Simulink inertia-to-cooling model finds zero ASHRAE 40 C failures <=50% renewables, jumping to 30% at 55%, 58% at 60%, and saturating >70%."
  - "Electro-thermal feeder scheduling (arXiv 2612.06812): joint DC cooling setpoint and behind-the-meter battery optimization eliminates voltage violations and lifts supportable IT load >25%."
---

## Summary

Five verified items for 2026-12-09: GemNav on-board Jetson Thor/Orin deployment and quantization pitfalls, GlanceDrive's 10.1x driving VLA speedup, WattGPU+ energy estimation for unmeasured GPUs, a coupled low-inertia grid-thermal reliability cliff, and electro-thermal DC cooling-plus-battery feeder scheduling.

Read the full brief: https://lizhouyu.github.io/technical_posts/posts/onboard-vla-unmeasured-gpu-inertia-thermal/

## Also noted

- PaYN (arXiv 2612.12358)
- TWINE (arXiv 2612.11456)
- VOLT (arXiv 2612.10678)
