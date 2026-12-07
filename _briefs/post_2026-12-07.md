---
title: "2026-12-07: Robot policies stop paying for unused pixels; a cooling twin quotes flexibility in megawatts"
description: "CLOSURE-VLA narrows most visual positions and keeps a 1.34x speedup at near-dense LIBERO accuracy, GRACE-VLA calls the VLM a third less often for 5.52x speedup, and an electro-thermal twin lifts supportable data-center IT load by over 25% by coordinating cooling setpoints with on-site batteries."
date: 2026-12-07 08:30:00 +0800
categories: [AI Infrastructure, Daily Brief]
tags: [robot-computing, vla, inference, efficiency, digital-twin, thermal, data-center, energy, industry, academia]
---

## At a glance

- <a href="https://arxiv.org/abs/2612.05230" title="CLOSURE-VLA">CLOSURE-VLA</a> narrows 448 of 512 visual positions and holds 96.35% LIBERO success with a 1.34x full-policy speedup (arXiv 2612.05230).
- <a href="https://arxiv.org/abs/2612.06802" title="GRACE-VLA">GRACE-VLA</a> calls the vision-language model over a third less often, reaching 5.52x speedup at 98.25% success (arXiv 2612.06802).
- A coupled <abbr title="A model that solves electrical network and heat equations together in one timestep.">electro-thermal</abbr> twin co-optimizes data-center cooling and on-site batteries, lifting supportable IT load by more than 25% (arXiv 2612.06812); NVIDIA pitches the same idea as a grid dimmer (NVIDIA, Dec 3).

## Key developments

### 1. Robot policies stop paying for pixels they ignore

A robot policy "runs hundreds of visual positions at full width each time it predicts an action," the CLOSURE-VLA authors note. Their fix separates how much computation a position gets from whether attention can read it: after a shared prefix, 64 visual positions stay full width while the other 448 carry independently updated 128-dimensional states in place. The backbone stays frozen and only the narrow pathway is fit on demonstrations. On OpenVLA-OFT it reaches 96.35% average LIBERO success against 96.95% for the dense policy, with a 1.91x decoder-trunk and 1.34x full-policy speedup; on π<sub>0</sub> and π<sub>0.5</sub> the full-policy speedups are 1.30x and 1.31x at 89.90% and 96.30% success. On 400 paired π<sub>0</sub> starts it solves 362 episodes where a spatial-PCA deletion baseline solves 262. The paper reports latency and success, not joules; on a battery-powered platform latency buys back energy. (Source: <a href="https://arxiv.org/abs/2612.05230" title="arXiv 2612.05230">arXiv 2612.05230</a>, Dec 3.)

### 2. Call the vision-language model only where contact demands it

<a href="https://arxiv.org/abs/2612.06802" title="GRACE-VLA">GRACE-VLA</a> attacks the other half of the robot compute bill: the <abbr title="The prefill pass runs the vision-language backbone over the observation plus instruction before any action token is emitted.">prefill</abbr> that every <abbr title="Vision-language-action model: a policy that maps camera images and an instruction directly to robot actions.">VLA</abbr> step pays whether or not the scene changed. A single observation-only 20-step forward-kinematics anchor, learned in 3,000 frozen-VLM steps without a depth encoder or flow distillation, is injected as a zero-initialized residual; it sharpens contact precision and lets few-step flow denoising start usefully from the first Euler step. At inference a small CPU model reuses that anchor to shorten action horizons near contact and lengthen them in free space, which cuts VLM calls by more than a third. On π<sub>0.5</sub> Clean LIBERO it reports 5.52x speedup at 211.1 Hz amortized and 98.25% success (100% on LIBERO-Long) on one RTX 4090, and +13.50 points over a fixed horizon on ToolHang's 1.25 mm clearance. (Source: <a href="https://arxiv.org/abs/2612.06802" title="arXiv 2612.06802">arXiv 2612.06802</a>, Dec 4.)

### 3. One twin that solves the feeder and the chiller together

<a href="https://arxiv.org/abs/2612.06812" title="arXiv 2612.06812">Zitcovich, Pileggi and Agarwal</a> couple a dynamic thermal model of data-center cooling and workload with a quasi-steady-state three-phase distribution-grid model, solving feeder voltages, rack-inlet temperatures, facility power draw and battery charging at each time step. On a 393-node feeder serving 12 data centers, optimized cooling setpoints plus coordinated battery scheduling clear voltage violations across the whole day; on a second feeder serving a 3.83 MW data center they take 141 violating five-minute intervals to zero. An inverse capacity-expansion study puts the value in capacity terms: the same coordination raises the maximum supportable IT load by more than 25% on both feeders while holding voltage and thermal limits. (Source: <a href="https://arxiv.org/abs/2612.06812" title="arXiv 2612.06812">arXiv 2612.06812</a>, Dec 4.)

### 4. NVIDIA sells the dimmer, not the switch

At GTC Washington on Dec 3, NVIDIA's Warren Barkley and Vladimir Troy argued that a data center should behave like a dimmer rather than a light switch. Their arithmetic: if data centers curtailed power 0.5% of the time, about 44 hours a year, roughly 100 GW of U.S. grid capacity would open up, which they equate to about 100 nuclear plants. The proof point is NVIDIA's own Eos hall in Santa Clara, which cut demand on request and won a 25% capacity increase from Silicon Valley Power, about 9 MW to 11 MW, under its FLIP program; 1,000 GPUs had been idle for lack of power. DSX MaxLPS shifts power between racks to smooth spikes; NVIDIA says a 100 MW site leaves only about 60 MW for computing after overhead. Cooling gets the same treatment: partner agents act through DSX Exchange before temperatures swing, and a 45 °C coolant loop allows dry coolers with no evaporation, which Switch is deploying. Vendor claims; no independent measurement. (Source: <a href="https://blogs.nvidia.com/blog/grid-data-centers/" title="NVIDIA blog, Dec 3 2026">NVIDIA, Dec 3</a>.)

## Bottom line

Two robot papers now treat visual and language computation as a budget to allocate rather than a fixed cost per step, and both hold accuracy within about a point. On the facility side, the value of a power-and-thermal twin is finally quoted in megawatts of supportable load, not in modeled bills. NVIDIA's pitch is the industrial version of that claim, with the numbers its own.

## Also noted

**Microlattice heat sinks (<a href="https://arxiv.org/abs/2612.06815" title="arXiv 2612.06815">arXiv 2612.06815</a>):** maps where a unit-cell topology helps or hurts <abbr title="Power usage effectiveness: total facility power divided by IT power.">PUE</abbr> as background cooling cost changes, giving three regimes for heat-sink design.

**Learned test-time scaling budget (<a href="https://arxiv.org/abs/2612.02941" title="arXiv 2612.02941">arXiv 2612.02941</a>):** a linear estimator on frozen VLA features predicts which action steps gain from extra candidate sampling.

**Robot pipeline redundancy survey (<a href="https://arxiv.org/abs/2612.04953" title="arXiv 2612.04953">arXiv 2612.04953</a>):** classifies schedule, reuse and execution tricks, and warns that saving compute can leave the controller acting on stale scenes.

**Deferral contracts for AI load (<a href="https://arxiv.org/abs/2612.02729" title="arXiv 2612.02729">arXiv 2612.02729</a>):** tiers service discounts by user delay sensitivity and lifts hourly profit 4.49–28.63% over a flat discount on CAISO-shaped profiles.

## Glossary

- **Visual position width:** the feature dimension and attention access a policy grants each image patch; narrowing it cuts compute per step.
- **Test-time scaling:** sampling several candidate actions per step and picking the best, which raises success but multiplies compute.
- **Behind-the-meter battery:** storage on the customer side of the utility meter, charged and discharged to reshape site demand.
