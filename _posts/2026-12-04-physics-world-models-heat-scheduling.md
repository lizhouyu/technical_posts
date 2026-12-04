---
title: "2026-12-04: World models learn real physics; heat-aware robot scheduling"
description: "C-PHAST composes Port-Hamiltonian world models so robots and microgrids can be reconfigured without retraining, a predictive-reactive twin turns inter-pass cooling in wire-arc additive manufacturing into productive time, and Next-WAM beats Fast-WAM by 21 points on LIBERO-Plus."
date: 2026-12-04 08:30:00 +0800
categories: [AI Infrastructure, Daily Brief]
tags: [robot-computing, world-models, digital-twin, thermal, manufacturing, academia]
---

## At a glance

<a href="https://arxiv.org/abs/2612.03677" title="C-PHAST">C-PHAST</a> composes energy-aware
<a href="https://en.wikipedia.org/wiki/Port-Hamiltonian_system" title="Port-Hamiltonian">Port-Hamiltonian</a> world
models from reusable parts, so a robot leg or a microgrid can be reconfigured
without retraining and a compact model matches far larger baselines on Boston
Dynamics Spot (arXiv 2612.03677). A predictive-reactive <a href="https://en.wikipedia.org/wiki/Digital_twin" title="digital twin">digital twin</a> turns inter-pass cooling in
multi-part <a href="https://en.wikipedia.org/wiki/Wire_arc_additive_manufacturing" title="wire-arc additive manufacturing">wire-arc additive manufacturing</a>
into productive time, with an optimal plan predicted at 881 min against 897 min
measured (arXiv 2612.04040). <a href="https://arxiv.org/abs/2612.05971" title="Next-WAM">Next-WAM</a> gains
21 points over Fast-WAM on LIBERO-Plus while skipping future-image generation
at action time (arXiv 2612.05971). The facility-scale twin and grid lanes were
quiet on primary sources today.

## Key developments

### 1. World models that learn physics instead of correlations

<a href="https://arxiv.org/abs/2612.03677" title="C-PHAST">C-PHAST</a> (Dec 2) splits a world model into
how components *store and dissipate energy* and how they *interact*, using the
Port-Hamiltonian formalism. Repeated components share a single learned local
law; power-preserving interconnections then assemble them into new
configurations without retraining. That is the difference between a model that
fits gait correlations and one that keeps working when torque, coasting or
payload changes. On real Boston Dynamics Spot recordings, a compact composed
model matches much larger unconstrained world models at battery-cost movement
selection; probing the trained models without refitting shows the black-box
baselines break under direct torque changes while C-PHAST stays passive and
physically editable. The same model transfers to microgrid reconfiguration and
partial-sensing forecasting — a rare bridge between robot energy models and
power-system twins. (Source: <a href="https://arxiv.org/abs/2612.03677" title="arXiv 2612.03677">arXiv 2612.03677</a>, Dec 2.)

### 2. A heat-aware scheduling twin turns cooling waits into throughput

In multi-part wire-arc additive manufacturing, deposition quality forces
inter-pass cooling, leaving the machine idle for long stretches. <a href="https://arxiv.org/abs/2612.04040" title="This study">This study</a> (Dec 2) interleaves parts so those
intervals become productive. Offline, a multi-part finite-element thermal model
with lumped build-platform coupling, reduced by balanced truncation, predicts
job durations including robot travel and nozzle cleaning; the durations feed a
set-partitioning optimisation for batching. Online, a queue-based scheduler
reacts to in-situ thermal measurements and picks the next eligible track across
parts. On a 12-part, three-geometry order the optimal plan predicted 881 min
against 897 min measured, 55% shorter than individual fabrication; model
reduction cut simulation time 65% with duration errors within 10%. The
architecture — physics-based planning plus real-time thermal feedback — is the
same shape a rack or hall-scale thermal twin needs. (Source: <a href="https://arxiv.org/abs/2612.04040" title="arXiv 2612.04040">arXiv 2612.04040</a>, Dec 2.)

### 3. Robot compute: the world model stops generating images at action time

<a href="https://arxiv.org/abs/2612.05971" title="Next-WAM">Next-WAM</a> (Dec 3) builds an any-to-any model
on a Mixture-of-Transformers with separate understanding, generation and action
experts. By masking future-image latents from the action attention stream, it
uses visual prediction to supervise control representations without generating
future frames at inference. Trained without extra embodied pretraining it hits
98.4% on LIBERO and 72.5% on LIBERO-Plus, beating Fast-WAM by 0.8 and 21.0
points. That gap on the harder benchmark is the compute story: imagination
stays as a training signal, not an inference cost. (Source: <a href="https://arxiv.org/abs/2612.05971" title="arXiv 2612.05971">arXiv 2612.05971</a>, Dec 3.)

## Bottom line

Today's best ideas all say the same thing: a model that knows energy flow is
cheaper to run and easier to reconfigure. C-PHAST proves it for robot and grid
dynamics, the additive-manufacturing twin proves it for heat scheduling, and
Next-WAM proves it for inference cost.

## Also noted

**Selective edge for embodied agents (<a href="https://arxiv.org/abs/2612.00574" title="arXiv 2612.00574">arXiv 2612.00574</a>):** task-risk-aware radio energy
minimisation under delivery deadlines for locally autonomous robots; simple
selection stays near the exact benchmark.

**Keyword-spotted spiking attention on FPGA (<a href="https://arxiv.org/abs/2612.02074" title="arXiv 2612.02074">arXiv 2612.02074</a>):** spoken direction words steer
spiking visual attention on an FPGA at 62 microseconds end-to-end and under 0.5
W estimated power.

**Object-aware dexterous hand priors (<a href="https://arxiv.org/abs/2612.06306" title="arXiv 2612.06306">arXiv 2612.06306</a>):** DexNDF is an energy-based
distance field that zero-shots to an unseen robot hand with a lightweight
adapter and no target-hand data.

## Glossary

- **Port-Hamiltonian model:** a way of writing a physical system's dynamics as energy storage, dissipation and power-preserving interconnection, so parts can be swapped without relearning the whole.
- **Wire-arc additive manufacturing:** building metal parts by depositing weld wire layer on layer; usable layers need the part to cool between passes.
- **World-action model (WAM):** a model that predicts how a scene will evolve and uses that prediction to choose actions.
- **LIBERO-Plus:** a harder held-out variant of the LIBERO manipulation benchmark.
