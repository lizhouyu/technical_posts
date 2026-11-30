---
title: "Spiking robot plans; flash-banked experience; real-time electrical models for AI data centers; Rubin's tokens per watt"
date: 2026-11-30 08:30:00 +0800
categories: [Daily Brief, Robot Computing, Digital Twins, Power]
tags: [robot-computing, energy, spiking, edge, nand-flash, digital-twin, emt, forecasting, mlperf, rubin, industry, academia]
description: "The first spiking world-action model runs robot imagination at far lower energy, and a compute-in-flash experience bank adds up to 2.34x energy efficiency on the edge. A full AI data-center electrical model runs in real time on hardware-in-the-loop, a thermal-guided forecaster pins 1-second GPU load near 1% error, and NVIDIA's first MLPerf Endpoints result posts a 10x throughput-per-watt claim for Rubin."
---

## At a glance

- **Robot "imagination" gets an energy budget.** The first [spiking neural network](https://en.wikipedia.org/wiki/Spiking_neural_network "Spiking neural network (SNN): neurons exchange sparse binary spikes, computing with additions instead of multiplications, which saves power.") world-action model keeps task success at far lower energy; a [compute-in-flash](https://arxiv.org/abs/2611.25580 "FlashX: experience search executed inside NAND flash.") experience bank cuts retrieval energy up to 2.34×.
- **Facility electrical behavior goes real-time.** A full AI data-center [electromagnetic-transient](https://en.wikipedia.org/wiki/Electromagnetic_transient_program "EMT simulation: microsecond-scale, circuit-level modeling of voltage and current dynamics — high fidelity, high compute cost.") model with co-located generation runs on [hardware-in-the-loop](https://en.wikipedia.org/wiki/Hardware_in_the_loop "Hardware-in-the-loop (HIL): real controllers tested against a simulator running in lockstep with wall-clock time."); a thermal-guided forecaster pins 1-second GPU load to about 1% error.
- **Vera Rubin's MLPerf debut is a power argument.** Provisional agentic result: more than 10× the throughput per watt of GB300 NVL72 at equal response speed.

## Key developments

### 1. The first spiking world-action model runs robot imagination on a skeleton · submitted 23 Nov 2026 · academia / robot compute

World-action models (WAMs) predict how the scene responds to a candidate action, but dense-video versions run the full network many times per plan, which keeps them off the robot. Liu et al.'s [SpikingWAM](https://arxiv.org/abs/2611.30041 "Liu et al., Spiking World-Action Models for Robotic Manipulation, arXiv 2611.30041, submitted 23 November 2026. A preprint, not peer reviewed.") replaces dense video with a task skeleton — arm and object keypoints from a spiking front end, millimeter-precision spike coding, and a persistent single-step readout that runs the network once per plan. On LIBERO, LIBERO-Plus and RoboTwin 2.0 it holds competitive success rates at far less energy than dense-ANN counterparts and tops every compared method on LIBERO-Plus; real-robot trials confirm it.

Implication: Embodied imagination is moving onto the robot on an energy argument, not a speed one.

**Source:** [arXiv 2611.30041](https://arxiv.org/abs/2611.30041 "Abstract: task skeleton, once-per-plan readout, benchmark results.").

### 2. Experience reuse moves into flash silicon · submitted 19 Nov 2026 · academia / robot hardware

Warming a [vision-language-action](https://arxiv.org/abs/2611.25580 "Vision-language-action (VLA): a policy that maps camera images and an instruction directly to robot actions.") policy's denoising with a retrieved successful experience improves out-of-distribution success while cutting compute — until the experience bank outgrows edge storage and power. Choi et al.'s [FlashX](https://arxiv.org/abs/2611.25580 "Choi et al., FlashX, arXiv 2611.25580, submitted 19 November 2026.") puts the bank inside NAND flash on a CMOS-bonded-array (CBA) process: parallel pSLC key search, plus proprioception-aware clustering that cuts search 9.7×. Versus SSD-based retrieval: 1.29–3.95× end-to-end speedup, 1.12–2.34× better energy efficiency, up to +12.24 points of success, and 2.57× search throughput over the strongest prior NAND search architecture.

Implication: The robot's memory hierarchy is becoming part of the energy design space.

**Source:** [arXiv 2611.25580](https://arxiv.org/abs/2611.25580 "Abstract: CBA NAND architecture, search and energy results.").

### 3. AI data centers move to real-time electrical models · submitted 25 Nov 2026 · academia / real-time facility model

The [electromagnetic transients](https://en.wikipedia.org/wiki/Electromagnetic_transient_program "EMT simulation: microsecond-scale, circuit-level modeling of voltage and current dynamics — high fidelity, high compute cost.") (EMTs) of an AI data center have mostly been modeled offline, too slowly to close the loop with live controls. Choudhuri, Siddique and Ray Chaudhuri run a full AI data-center EMT model — with co-located generation, power plants sited behind the facility's own meter — in real time on the Typhoon HIL platform, fitting it onto real-time hardware through solver core-partitioning and CPU core mapping. Component models are benchmarked against the industry-standard PSCAD/EMTDC and show key differences; on top of the model, the team adds control coordination to keep downtime minimal and a reconnection logic that trims transients, and simulations cover behavior under different disturbances while validating the coordination.

Implication: Facility-scale electrical fidelity is getting fast enough to test control logic against — a step from offline twins toward closed-loop operations.

**Source:** [arXiv 2611.35145](https://arxiv.org/abs/2611.35145 "Choudhuri, Siddique and Ray Chaudhuri, Real-time EMT Modeling and Control Coordination of AI Data Centers with Co-Located Generation, arXiv 2611.35145, submitted 25 November 2026.").

### 4. Thermal guidance pays in 1-second load forecasting · submitted 19 Nov 2026 · academia / power forecasting

Zhang et al. forecast AI data-center load probabilistically at 1-second resolution: a [soft actor-critic](https://en.wikipedia.org/wiki/Soft_actor-critic "Soft actor-critic (SAC): an off-policy reinforcement-learning algorithm.") ensemble controller re-weights LSTM, TCN and Transformer predictors every step by realized errors; a thermal-guided correction estimates the ensemble residual; and a sensitivity regularizer enforces that power never falls when GPU utilization or temperature rises. On 1-second MIT Supercloud telemetry the ensemble reaches about 1% normalized mean absolute error across computing regimes, versus 4–11% for deep-learning and ensemble benchmarks, with faster convergence and narrower intervals.

Implication: Second-scale capping and grid programs need forecasts that hold; the thermal feature is what buys the accuracy.

**Source:** [arXiv 2611.26527](https://arxiv.org/abs/2611.26527 "Zhang et al., Thermal-Guided Ensemble Reinforcement Learning for Regime-Adaptive Short-Term GPU Power Forecasting in AI Data Centers, arXiv 2611.26527, submitted 19 November 2026.").

### 5. Rubin's first MLPerf numbers are a tokens-per-watt story · 23 Nov 2026 · industry / power efficiency

NVIDIA's [MLPerf post](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/ "NVIDIA Technical Blog, 23 November 2026.") reports Vera Rubin's debut across MLPerf Training and [MLPerf Endpoints](https://mlcommons.org/benchmarks/ "MLPerf: MLCommons' benchmark suites; Endpoints targets end-to-end agentic AI work."). In its first Endpoints submission it claims more than 10× generational gain in [throughput per watt](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/ "Tokens per second per watt; the blog compares throughput per kilowatt at 50 tokens/s per user interactivity.") for agentic AI, and a provisional [Kimi K3](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/ "Kimi K3: a large open model built for agentic workflows, per the blog.") result puts [Vera Rubin NVL72](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/ "Vera Rubin NVL72: NVIDIA's 72-GPU rack-scale system, the generation after GB300 NVL72.") at more than 10× the throughput per watt of GB300 NVL72 at the same response speed (50 tokens/s per user).

Implication: The headline metric is shifting from latency to work per watt; these are NVIDIA's own provisional numbers.

**Source:** [NVIDIA Technical Blog, 23 Nov](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/ "Primary vendor post with the claims above.").

## Bottom line

Robots gain an explicit energy stack — spiking plans, flash-resident memory — while facilities move EMT modeling onto real-time hardware with control coordination and add second-scale forecasts with thermal physics inside. The industry's power story now carries a benchmark number. The arXiv items are preprints; the MLPerf figures are vendor-reported.

## Also noted

- Nath and Chou, "[μMPC](https://arxiv.org/abs/2611.34597 "Submitted 25 November 2026. Koopman-linearized precompilation for microsecond MPC.")" (25 Nov): 23 μs solves on a desktop CPU, 24 ms on a 168 MHz Crazyflie microcontroller, 4096-dimensional quadruped control in under 5 ms — up to 108× faster constrained control.
- Lee et al., "[RePace](https://arxiv.org/abs/2611.34864 "Submitted 25 November 2026. Offline demonstration retiming for faster VLA policies.")" (25 Nov): an offline language-model pass retimes demonstrations; faster VLA policies with no deployment-time speed module, matched or better success on LIBERO and RoboCasa-Kitchen.
- Zhou and Cavraro, [multi-site day-ahead scheduling](https://arxiv.org/abs/2611.26572 "Submitted 19 November 2026. GPU power caps, deferrable jobs and placement as a linear program on day-ahead prices.") (19 Nov): a 6.3% fleet energy-cost cut at equal work on 2025 CAISO prices across three markets.

## Glossary

- [**CBA NAND**](https://arxiv.org/abs/2611.25580 "CMOS Directly Bonded to Array: flash with compute logic bonded into the memory stack."): flash with compute logic in the stack.
- [**EMT**](https://en.wikipedia.org/wiki/Electromagnetic_transient_program): electromagnetic transient, microsecond-scale electrical dynamics.
- [**HIL**](https://en.wikipedia.org/wiki/Hardware_in_the_loop): hardware-in-the-loop, real controllers tested against a simulator running in real time.
- [**MLPerf**](https://mlcommons.org/benchmarks/): MLCommons' benchmark suites.
- [**NVL72**](https://www.nvidia.com/en-us/data-center/gb300-nvl72/ "NVIDIA GB300 NVL72: liquid-cooled 72-GPU rack-scale system."): a 72-GPU rack-scale system.
- [**SAC**](https://en.wikipedia.org/wiki/Soft_actor-critic): soft actor-critic, an RL algorithm.
- [**SNN**](https://en.wikipedia.org/wiki/Spiking_neural_network): spiking neural network.
- **WAM**: world-action model.
- **VLA**: vision-language-action policy.

---

_Rate this brief in chat: overall 1-5, optional per-item 1-5._
