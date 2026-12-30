---
title: "2026-12-30: Frore LiquidJet & AirJet; Lenovo 6th-gen Neptune; cooling cyberattack detection"
date: 2026-12-30 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, cold-plate, edge-cooling, cooling-security, power-flexibility]
---

## At a glance

- **Chip-to-edge cooling:** Frore Systems targets 1,400 W to >4,000 W GPUs with 3D LiquidJet coldplates (claiming 6–12 °C cooler dies) and edge robotics with solid-state AirJet PAK modules for Jetson Orin.
- **Rack-scale warm water:** Lenovo's 6th-gen Neptune ThinkSystem N1380 delivers 98–100% heat removal at up to 45 °C inlet water in a standard 19-inch rack, targeting up to 40% lower energy use.
- **Cooling security & flexibility:** A physics-plus-graph detector catches 51 of 54 cooling sensor/command attacks (`arXiv:2612.45191`), while hardware tests expose recovery-rebound cliffs in LLM agent power capping (`arXiv:2612.42181`).

## Key developments

### 1. Frore Systems spans data-center LiquidJet coldplates and AirJet edge cooling (Thermal · Industry)

Frore Systems introduced LiquidJet, a 3D multi-stage direct-to-chip coldplate built to replace skived 2D microchannels on high-power GPUs from NVIDIA Blackwell Ultra (1,400 W) toward future Rubin and Feynman (>4,000 W) packages ([Frore LiquidJet](https://www.froresystems.com/products/liquidjet-dlc-coldplate), vendor product specification). Frore reports roughly 75% higher heat-transfer efficiency, 6–12 °C lower GPU temperatures, and 10–25% more tokens per watt, though independent third-party validation at rack scale has not yet been published. On the client and robotics side, its solid-state AirJet PAK modules cool NVIDIA Jetson Orin Nano Super and Orin NX platforms silently without mechanical fans or dust ingress ([Frore Edge Blog](https://www.froresystems.com/blog/frore-systems-is-keeping-pace-with-nvidia-in-enabling-ai-performance), vendor announcement).

### 2. Lenovo 6th-gen Neptune reaches 100% liquid heat removal in a 19-inch rack (Thermal · Industry)

Lenovo's 6th-generation Neptune direct water-cooling architecture and ThinkSystem N1380 chassis push standard 19-inch racks past 100 kW while capturing 98–100% of system heat via stainless-steel, EPDM, and copper loops with dripless <abbr title="Mechanical and fluid coupling allowing server trays to slide into a rack and seal automatically without manual hoses">blind-mate</abbr> connectors ([Lenovo Newsroom](https://news.lenovo.com/pressroom/press-releases/next-era-of-lenovo-neptune-water-cooling-efficiently-powers-nvidia-blackwell-and-ai-at-every-scale/), vendor release). Operating at up to 45 °C warm supply water eliminates dedicated data-hall air conditioning, supports facility heat reuse, and targets up to 40% energy savings relative to air-cooled equivalents.

### 3. Physics-and-graph detector catches 51 of 54 cooling-loop cyberattacks (OOB · Academic)

Because false temperature readings or tampered commands can swing chiller power in either direction, Chen et al. ([arXiv:2612.45191](https://arxiv.org/abs/2612.45191), Dec 28) pair a physics multiview detector with a graph-constrained <abbr title="Vector Autoregressive model with Exogenous inputs constrained by physical control-loop topology">VARX</abbr> predictor to monitor data-center cooling plants in real time. Evaluated on 14 sensor and command attack scenarios across a seven-day AlphaDataCenterCooling trace, the combined detector flags 51 of 54 observable attack events and ranks the attacked variable in the top three in 49 of 54 cases.

### 4. Hardware cliffs expose hidden rebounds in LLM agent power capping (Other · Academic)

Peak-power cuts do not guarantee deliverable grid flexibility in stateful LLM serving. Huang et al. ([arXiv:2612.42181](https://arxiv.org/abs/2612.42181), Dec 25) measure multi-turn agents under <abbr title="Grid-interconnection contract limiting instantaneous demand and post-event recovery rebound">connect-and-manage</abbr> power envelopes: capping <abbr title="Key-Value cache holding past attention tensors during LLM generation">KV cache</abbr> capacity raises energy per completed agent 2.40–2.87x on RTX 6000 Ada and 2.15x on H800 NVL despite zero preemptions, staggering replicas cuts 500 ms P95 power by 60.8 W yet lifts 15 s above-cap energy in 3 of 10 pairs, and throttling triggers a 536.7 J recovery rebound against a 250 J budget.

## Bottom line

Vendor roadmaps now span both ends of the thermal spectrum—from fanless AirJet modules on Jetson Orin robots to 100%-liquid 19-inch racks (Lenovo Neptune) and 3D coldplates (Frore LiquidJet). Simultaneously, closed-loop cooling attack detection and recovery-aware LLM power audits highlight that telemetry integrity and rebound budgets matter as much as steady-state efficiency.

## Also noted

- **Coordinated Computing & Cooling Demand Response** ([arXiv:2612.43939](https://arxiv.org/abs/2612.43939), Dec 27): Convex dispatch on IEEE 39-bus with a 700 MW data center adjusts up to 20% demand and cuts operating cost 5%.
- **GIGABYTE DLC Architecture Deep Dive** ([GIGABYTE](https://www.gigabyte.com/article/gigabyte-deep-dive-how-we-built-our-industry-leading-liquid-cooling-solution)): Covers rack/row CDUs capturing up to 90% of system heat with leak-sensor boards.

## Glossary

- **Blind-mate connector:** Self-sealing fluid coupling enabling tool-free hot-swap rack trays.
- **VARX:** Vector Autoregressive model with Exogenous inputs for coupled time-series prediction.
- **KV cache:** Stored attention tensors reused across LLM decode steps.
- **Connect-and-manage:** Grid-connection regime enforcing power caps and post-event recovery budgets.
