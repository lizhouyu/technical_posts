---
title: "2026-12-10: Async robot inference saves 144 J a try; a twin for training jobs and board power"
description: "A preregistered real-robot study finds asynchronous VLA execution saves a median 144 J per attempt on Jetson Thor but timeouts eat half the energy; vla-hip runs eleven open policies on an AMD APU at 3-13x lower energy per inference; MGraph builds a dependency-graph twin of a 100K-GPU training job; WattDelta shows a faster kernel can buy zero speedup under a board power limit."
date: 2026-12-10 08:30:00 +0800
categories: [AI Infrastructure, Daily Brief]
tags: [robot-computing, vla, inference, energy, digital-twin, data-center, gpu, flexibility, industry, academia]
---

## At a glance

- Asynchronous <abbr title="VLA: vision-language-action model, a policy mapping camera frames and instructions directly to robot actions.">VLA</abbr> execution saves a median 144 J per attempt on Jetson Thor, but timeouts — 17% of attempts — carry half the energy (arXiv 2612.12567).
- <a href="https://arxiv.org/abs/2612.13120">vla-hip</a> runs eleven open robot policies on an AMD APU at 3–13x lower energy per inference.
- <a href="https://arxiv.org/abs/2612.11421">MGraph</a> builds a dependency-graph twin of a 100K-GPU training job, isolating a live slowdown to one machine's clock throttling.
- <a href="https://arxiv.org/abs/2612.14635">WattDelta</a> treats the GPU board power limit as a shared budget: a faster kernel can buy zero speedup.
- <a href="https://www.latitudemedia.com/news/mercury-computing-is-bringing-data-center-flexibility-straight-to-utilities/">Mercury Computing</a> sells utility-grade flexibility, with a measured 88% load cut at a Charlotte AI data center.

## Key developments

### 1. Async robot inference: the joules hide in the timeouts

Asynchronous execution lets a policy compute its next <abbr title="Action chunk: a short block of future actions produced by one policy inference.">action chunk</abbr> while the arm keeps moving. Whether that saves compute energy, counting failed attempts, was untested. <a href="https://arxiv.org/abs/2612.12567">Zhang et al.</a> (Dec 8) run a fine-tuned π<sub>0.5</sub> policy on a <a href="https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/">Jetson Thor</a> driving an SO101 arm at a 50 ms period, comparing blocking with fixed-grid async in 246 preregistered paired blocks. The paired difference is −144 J per attempt (95% interval −174 to −112), and mean energy is 20% lower where both attempts completed first pass. Timeouts are 17% of attempts either way but take about half the total energy, pulling the total-energy ratio to 0.92. Async breaks even if it times out 3.9 points more often. (Source: arXiv 2612.12567, Dec 8.)

### 2. An AMD APU runs eleven VLA policies at a fraction of the energy

Robot inference is tuned for NVIDIA GPUs or CPUs; on AMD hardware only generic compilation existed. <a href="https://arxiv.org/abs/2612.13120">He and Luo</a> (Dec 8) ship one HIP engine running eleven open policies — SmolVLA, π<sub>0.5</sub>, GR00T N1.7, X-VLA and others — on the Radeon 8060S of a Ryzen AI Max+ 395. Each model is gated against a CPU reference (action cosine at least 0.9999) and run in a simulated closed loop matching the reference's success. It is 7.9–22.7x faster than CPU references, 1.7–3.7x faster than the best PyTorch setup on the chip, and uses 3–13x less energy per inference than the existing ROCm engine. On a simulated Unitree G1, GR00T N1.7 answers in about 65 ms against 123 ms at 5 Hz and holds that for thirty minutes; the gain comes from kernels shaped for few-row matrices, not launch overhead. (Source: arXiv 2612.13120, Dec 8.)

### 3. A twin of the training job, not of the machine

Kernel traces are too heavy for production and stage-level models miss overlap. <a href="https://arxiv.org/abs/2612.11421">Ao et al.</a> (Dec 7) compile job configuration and framework semantics into an all-rank dependency graph, align workload, operation, kernel and hardware telemetry onto it with a shared clock, then run one <abbr title="Critical path: the longest chain of dependent work that sets a step's minimum duration.">critical-path</abbr> timing model separating execution time, host launch delay and wait. A 100K-GPU graph compiles in 41.8 s and 7.4 MB; sampling every 20 steps adds under 0.1% overhead. Guided fixes raised per-GPU effective TFLOPs by more than 15% cumulatively, pre-deployment simulation called all five evaluated changes correctly, and two live production slowdowns were each isolated to one machine, distinguishing GPU clock throttling from host interrupt stalls. (Source: arXiv 2612.11421, Dec 7.)

### 4. The board power limit is a shared budget, and it breaks kernel benchmarking

On datacenter GPUs running against a binding <abbr title="Board power limit: the cap a GPU's firmware enforces on total board power, usually by trimming core clock.">board power limit</abbr>, firmware trims core frequency from recent board power, so neighbouring operators are coupled through one budget. <a href="https://arxiv.org/abs/2612.14635">Huang et al.</a> (Dec 9) show three assumptions of isolated benchmarking fail: a slower locked-clock kernel can finish faster end to end; a faster kernel can yield zero speedup when a layer locks onto the controller's sampling period; and execution order alone changes runtime and board energy for identical work. Replacing scalar timings with locked-clock runtime and board-power curves, WattDelta ranks Transformer kernel designs with 92.2–99.3% direction accuracy across two GPU generations, predicts unseen short-window compositions within 0.5% median error, and 1,392 held-out schedules within 0.4%. (Source: arXiv 2612.14635, Dec 9.)

### 5. Flexibility sold as utility capacity, with a measured 88% cut

Interconnection queues stretch for years, so developers buy flexibility. <a href="https://www.latitudemedia.com/news/mercury-computing-is-bringing-data-center-flexibility-straight-to-utilities/">Mercury Computing</a> (Boulder; USD 4.5 million seed led by Banyan Ventures, with a strategic minority investment from NRG Energy) runs a program end to end for vertically integrated utilities: capacity beyond a data center's <abbr title="Firm service commitment: the capacity a utility contracts to deliver without interruption.">firm service commitment</abbr> in exchange for flexing demand, from on-site storage to workload orchestration. At a Charlotte, North Carolina AI data center the system averaged an 88% load reduction across grid events, and the regional utility validated the results. Programs run with investor-owned utilities in the Carolinas and Northern Virginia, with Phoenix in the works; partners' territories cover roughly a quarter of the US data center pipeline. These are company figures validated by a utility, not an independent measurement. (Source: Latitude Media, Dec 8.)

## Bottom line

Energy accounting now has to include the attempt that failed: on the robot, a fifth of attempts carry half the joules. In the data center, a static power number no longer predicts what a change buys — a job-level twin and a board-level power curve each do.

## Also noted

- **Midwest flexibility value** (<a href="https://arxiv.org/abs/2612.12400">arXiv 2612.12400</a>, Dec 8): 50% hourly data-center flexibility adds 18.7 GW of solar and removes 16.8 GW of gas by 2046, saving USD 5.97 billion discounted.
- **MIT AI Systems Dataset** (<a href="https://arxiv.org/abs/2612.12118">arXiv 2612.12118</a>, Dec 7): synchronized facility cooling and power series plus hardware telemetry from a multi-month supercomputing campaign.

## Glossary

- **Action chunk:** a short block of future actions emitted by one inference and executed open loop.
- **Board power limit:** the cap a GPU's firmware enforces on total board power, normally by trimming core clock.
