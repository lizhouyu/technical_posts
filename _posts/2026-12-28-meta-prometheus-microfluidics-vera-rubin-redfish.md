---
title: "2026-12-28: Meta Prometheus liquid cooling; silicon microfluidics; Vera-Rubin Redfish TGP"
date: 2026-12-28 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, microfluidics, out-of-band, redfish, vera-rubin, embodied-ai]
---

## At a glance

- **Hyperscale & chip-level cooling:** Meta details fleet-wide cold-plate and manifold quality gates for its gigawatt-scale Prometheus supercluster in Ohio; Microsoft tests etched silicon microfluidics delivering up to 2–3x heat removal versus conventional cold plates.
- **Out-of-band power & thermal control:** NVIDIA's Vera-Rubin NVL72 guide documents fanless 45 °C liquid-cooled trays paired with host-independent <abbr title="DMTF's RESTful JSON/HTTPS API for out-of-band server and infrastructure management">Redfish</abbr> `WorkloadPowerProfile` and <abbr title="Total GPU Power, the programmable ceiling power limit enforced on an NVIDIA GPU">TGP</abbr> controls.
- **Embodied AI efficiency:** EmbodiedPerf standardizes task-level robot energy and latency benchmarking; its Policy Backbone runtime cuts control P99 response time up to 5.8x on Jetson Thor.

## Key developments

### 1. Meta enforces fleet-wide cold-plate and manifold gates for gigawatt-scale Prometheus (Thermal · Industry)

Building toward an ~1-million-GPU supercluster in New Albany, Ohio, Meta deploys closed-loop liquid cooling with strict quality gates on cold-plate and manifold assembly to hold junction temperatures inside specification and prevent leaks across the fleet ([Engineering at Meta](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/), deployed/in-build hyperscale engineering post). Converting a conventional web-traffic campus into a gigawatt-scale AI cluster shifts operational risk from chip cooling demos to repeatable assembly, proactive leak prevention, and rapid field repair at fleet scale.

### 2. Microsoft etches microfluidic channels directly onto silicon for 2–3x heat removal (Thermal · Industry)

As AI accelerators pass 1 kW per package, Microsoft's hardware team tests <abbr title="Etching micro-scale liquid coolant channels directly into the backside of the silicon die to bypass thermal interface layers">microfluidic cooling</abbr> etched directly into the backside of silicon dies, removing intermediate thermal-interface layers to cut junction temperatures and handle up to 2–3x the heat flux of traditional cold plates ([Microsoft Source](https://news.microsoft.com/source/features/innovation/microfluidics-liquid-cooling-ai-chips/), vendor lab/prototype testing). Commercial deployment timelines and coolant filtration requirements at multi-rack scale remain unannounced, making microfluidics a longer-horizon successor to single-phase cold plates rather than an immediate drop-in.

### 3. NVIDIA Vera-Rubin NVL72 exposes persistent TGP and workload profiles over Redfish (OOB · Industry)

NVIDIA's official Vera-Rubin NVL72 power and thermals guide specifies fanless, fully liquid-cooled compute and switch trays rated for up to 45 °C inlet coolant, while reminding operators that warm-water capability does not replace flow, leak, and throttling checks ([NVIDIA Docs](https://docs.nvidia.com/dccpu/vera-mn-perf-tuning-guide/power-thermals.html), official vendor engineering guide). For host-independent power control, programmable TGP ceilings and `WorkloadPowerProfile` masks are managed out of band via Redfish at `/redfish/v1/Systems/HGX_Baseboard_0/Processors/{GPU_Id}/Oem/Nvidia/WorkloadPowerProfile` with `EnableProfiles` and `DisableProfiles` actions, supporting both persistent and non-persistent limits alongside in-band `NVFlash` and `nvidia-smi`.

### 4. EmbodiedPerf standardizes task-level robot energy and co-execution benchmarks (Other · Academic)

Because inference-only metrics hide control delays during GPU co-execution, Zhang et al. ([arXiv:2612.40954](https://arxiv.org/abs/2612.40954), Dec 24) introduce EmbodiedPerf, unifying manipulation, whole-body control, and task-level latency/energy contracts across server and edge platforms. Their analytical model predicts task latency and energy within 11.2% and 3.1% error. Its companion runtime, Policy Backbone, coordinates co-executing policies on a shared GPU to cut control P99 response time up to 5.8x on Jetson Thor, 3.0x on H100, and 2.8x on Jetson Orin, raising simulated humanoid landing success from 28 to 47 of 50 trials.

## Bottom line

Hyperscale liquid cooling now splits between immediate fleet discipline—Meta's cold-plate/manifold quality gates and NVIDIA's Redfish-scriptable 45 °C Vera-Rubin trays—and next-generation silicon-etched microfluidics from Microsoft. At the robot edge, EmbodiedPerf shows why shared-GPU task-level energy and tail latency must be measured together.

## Also noted

- **Dell'Oro Liquid Cooling Forecast** ([Dell'Oro Group](https://www.delloro.com/newsroom/data-center-liquid-cooling-market-forecast-2030/), Dec 2026): Projects global data-center liquid-cooling revenue surpassing USD 12 billion in 2026 and nearing USD 30 billion by 2030 amid CDU vendor consolidation.
- **Closed-Loop DFL for HESS MPC** ([arXiv:2612.40849](https://arxiv.org/abs/2612.40849), Dec 24): Decision-focused learning with a convex QP relaxation lowers hybrid energy storage dispatch cost on held-out MIT Supercloud GPU power traces.
- **Bursty AI Training Dynamic Grid Model** ([arXiv:2612.40329](https://arxiv.org/abs/2612.40329), Dec 24): Mechanistic dynamic model linking AI training parallelism to IT power trajectories for grid EMT simulations.

## Glossary

- **Redfish:** DMTF's RESTful JSON/HTTPS API for out-of-band server and infrastructure management.
- **TGP:** Total GPU Power, the programmable ceiling power limit enforced on an NVIDIA GPU.
- **Microfluidics:** Coolant micro-channels etched directly into the silicon die backside.
- **CDU:** Coolant Distribution Unit regulating secondary liquid-cooling loops.
- **EMT:** Electromagnetic Transient simulation for short-timescale power-grid dynamics.
