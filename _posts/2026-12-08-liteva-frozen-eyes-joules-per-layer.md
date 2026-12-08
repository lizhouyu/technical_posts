---
title: "2026-12-08: A 9.5M-parameter robot policy; GPU joules per layer at 20 ms"
description: "LiteVA grounds industrial manipulation in a task ID instead of language and runs a 50-action chunk in 14.2 ms on a Jetson AGX Orin; Frozen Eyes plans from a single 192-dim state roughly 200x faster than dense-patch world models; Wattribution traces GPU energy per layer at 20 ms resolution; AdaptShift picks GPU clocks per iteration for up to 40.2% energy savings; a 500 MW interconnection study prices earlier energization."
date: 2026-12-08 08:30:00 +0800
categories: [AI Infrastructure, Daily Brief]
tags: [robot-computing, energy, thermal, data-center, gpu, grid, academia]
---

## At a glance

<a href="https://arxiv.org/abs/2612.07734" title="LiteVA">LiteVA</a> reaches 78.5% on RoboTwin 2.0 with 47x fewer parameters than SmolVLA and runs a 50-action chunk in 14.2 ms on a <a href="https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/" title="NVIDIA Jetson AGX Orin: an embedded module with an integrated Ampere GPU and shared CPU-GPU memory">Jetson AGX Orin</a>. <a href="https://arxiv.org/abs/2612.06637" title="Frozen Eyes">Frozen Eyes</a> plans from one 192-dimensional state, about 200x faster than DINO-WM. <a href="https://arxiv.org/abs/2611.40821" title="Wattribution">Wattribution</a> reads GPU power every 20 ms; prefill is up to two thirds of a long-prompt run's energy. <a href="https://arxiv.org/abs/2611.41045" title="AdaptShift">AdaptShift</a> cuts GPU energy up to 40.2% by choosing clocks per iteration, and a 500 MW study prices earlier energization (<a href="https://arxiv.org/abs/2612.07601" title="Delay-aware data center investments">arXiv 2612.07601</a>).

## Key developments

### 1. A 9.5M-parameter policy beats SmolVLA in the workcell

<a href="https://arxiv.org/abs/2612.07734" title="LiteVA">LiteVA</a> (Dec 4) argues that an industrial cell already gets its task from a scheduler, so free-form language grounding is wasted capacity. It takes a canonical task ID plus a pretrained ConvNeXt V2 Atto encoder, mixture-of-transformers fusion, flow-matching action chunks and a learned proprioceptive prior, and spends 9.54M parameters rather than billions. On a frozen 500-case RoboTwin 2.0 suite it reaches 78.5% success, 48.2 points above SmolVLA's 30.3% with 47x fewer parameters; on four real manipulation tasks it wins 67 of 100 trials against 50. The deployment number is the energy story: a <a href="https://developer.nvidia.com/tensorrt" title="TensorRT: NVIDIA's inference compiler and runtime for GPUs">TensorRT</a> build on a Jetson AGX Orin emits a 50-action chunk in 14.2 ms end to end, 8x faster than SmolVLA's 113.9 ms and inside a 30 Hz controller's 33.3 ms period. (Source: <a href="https://arxiv.org/abs/2612.07734">arXiv 2612.07734</a>, Dec 4.)

### 2. Planning without dense patch rollouts

World models on frozen encoders push every visual patch through imagined trajectories, and that is where action-search compute goes. <a href="https://arxiv.org/abs/2612.06637" title="Frozen Eyes">Frozen Eyes</a> (Dec 3) compresses frozen features into one 192-dimensional state with a task adapter and an action-conditioned predictor trained on reward-free interaction data, then plans in that state. On Push-T with DINOv2 ViT-S it reaches 90.0% success, 16.5 points above DINO-WM, at 0.63 s per plan, about 200x faster; total training including feature extraction takes 1.8 hours against 9.4 for LeWM and over 30 for DINO-WM. Two-Room navigation reaches 67.7%. Precise cube manipulation still degrades: a trade, not a free lunch. (Source: <a href="https://arxiv.org/abs/2612.06637">arXiv 2612.06637</a>, Dec 3.)

### 3. Per-layer joules at 20 ms: prefill is the bill

Prefill can be two thirds of the energy of a long-prompt run, and until now nobody could see which layer spent it. <a href="https://arxiv.org/abs/2611.40821" title="Wattribution">Wattribution</a> (Nov 30, new here) characterizes the timestamped buffer behind <a href="https://developer.nvidia.com/nvidia-management-library-nvml" title="NVML: NVIDIA Management Library, the API behind nvidia-smi power readings">NVML</a> power samples on nine GPUs from Turing to Blackwell and finds readings arrive every 20 ms, not as one-second averages. It attributes energy to every layer inside a real execution: nearly 34M per-layer values from 11 models (0.6B-8B) over 1,548 runs, repeatable and summing to full-generation energy without a correction factor. An estimator trained on that data predicts energy from configuration alone with 4.8% median error on unseen configurations, 13.1% on unseen models, 16.9% on unseen families. (Source: <a href="https://arxiv.org/abs/2611.40821">arXiv 2611.40821</a>, Nov 30.)

### 4. Clocks chosen per iteration, not per workload

The most efficient GPU frequency moves with serving load, and a downshift can land after the load has moved again. <a href="https://arxiv.org/abs/2611.41045" title="AdaptShift">AdaptShift</a> (Nov 30) runs an iteration-level controller in SGLang: a latency predictor composes kernel models across frequencies, a selector picks the lowest-energy point inside the latency <a href="https://en.wikipedia.org/wiki/Service-level_objective" title="SLO: service-level objective, the latency budget a request must meet">SLO</a>, and a gate weighs expected load duration against the measured delay of <a href="https://en.wikipedia.org/wiki/Dynamic_frequency_scaling" title="DVFS: dynamic voltage and frequency scaling">DVFS</a> downshifts. Across three GPU types, two production traces, dense and MoE models, colocated serving and <a href="https://arxiv.org/abs/2401.09670" title="Prefill-decode disaggregation: prompt processing and token generation run on separate GPU pools">prefill-decode disaggregation</a>, it saves up to 40.2% GPU energy and reaches 1.67x tokens per joule against NVIDIA's default frequency management. (Source: <a href="https://arxiv.org/abs/2611.41045">arXiv 2611.41045</a>, Nov 30.)

### 5. What earlier energization is worth

Data-center construction outruns transmission upgrades, so the developer chooses between paying for speed and waiting for the grid. <a href="https://arxiv.org/abs/2612.07601" title="Delay-aware data center investments">arXiv 2612.07601</a> (Dec 4) makes that a two-stage problem: investments in <a href="https://en.wikipedia.org/wiki/Distributed_generation" title="Co-located generation: power plants sited on the same campus as the load they serve">co-located generation</a>, backup and conditional-firm grid access, against multi-period security-constrained optimal power flow recourse under normal, peak and contingency conditions. The key ingredient is an explicit opportunity cost for delayed energization, fed by empirical lead-time quantiles. On a 500 MW IEEE 118-bus case, a higher value of earlier service pushes the developer toward its own generation, while optimistic delivery assumptions expose it to large overruns. (Source: <a href="https://arxiv.org/abs/2612.07601">arXiv 2612.07601</a>, Dec 4.)

## Bottom line

This week's efficiency gains came from deleting parameters and pixels on the robot side, and from measuring joules at 20 ms and choosing clocks per iteration on the server side. Neither is a thermal-twin breakthrough; both are the instrumentation a twin would need. The interconnection paper is the reminder that time to power is a financial variable with a price per month of delay.

## Also noted

- <a href="https://arxiv.org/abs/2612.06719">KANRoute</a> adds a small correction layer to a frozen MoE router and saves 12.0% and 11.3% energy per token on a Jetson AGX Orin at batch 1 (23.1% and 13.4% at batch 8), up to 32.0% on an A100 (arXiv 2612.06719).
- <a href="https://arxiv.org/abs/2612.06518">PCP</a> prunes robot policy tokens by physical consistency, nearly lossless at 70% pruning (arXiv 2612.06518).
- <a href="https://www.aboutamazon.com/news/sustainability/how-amazon-cools-data-centers-less-water">Amazon</a> says outside air cools most of its data centers about 90% of the year with no water, seven times the industry's water efficiency (company figures, Dec 4).
- <a href="https://arxiv.org/abs/2612.07160">CSAC</a>: the same 0.5 MW battery recovers 3.800 to 2.660 MWh depending on feeder location (arXiv 2612.07160).
- <a href="https://arxiv.org/abs/2612.06692">YOLO channel pruning</a> cuts up to 15% energy per image on a Jetson TX2 but only 1.5-7% latency on an Orin Nano (arXiv 2612.06692).

## Glossary

- **VLA (vision-language-action policy):** a model that maps camera images and an instruction to robot actions.
- **TensorRT:** NVIDIA's compiler and runtime that fuses and quantizes a network for a specific GPU.
- **Prefill / decode:** the two phases of LLM serving, prompt processing (compute-bound) and token generation (memory-bound).
- **NVML:** the NVIDIA Management Library, the interface behind `nvidia-smi` power and clock readings.
- **DVFS:** dynamic voltage and frequency scaling, the knob that trades clock for power.
- **Co-located generation / conditional firm:** on-site plants behind the meter, and grid service that is firm except in defined system emergencies.
- **SC-OPF:** security-constrained optimal power flow, the dispatch model that keeps lines and generators inside limits under contingencies.
