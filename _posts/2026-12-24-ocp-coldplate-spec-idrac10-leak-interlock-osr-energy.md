---
title: "2026-12-24: OCP cold-plate test spec; iDRAC10 leak interlocks; when waiting saves LLM energy"
date: 2026-12-24 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, cold-plate, ocp, out-of-band, idrac, openrmc, llm-energy]
---

## At a glance

- **Liquid-cooling standards & hardware:** OCP publishes its Single-Phase Direct-to-Chip Cold Plate Test Specification v1.0.0; Eaton integrates Boyd Thermal cold plates, manifolds, and two-phase hardware into a grid-to-chip AI portfolio.
- **Out-of-band protection & scale:** Dell iDRAC10 on PowerEdge XE9712 GB300 enforces Redfish liquid-leak power-on interlocks; OCP OpenRMC revises its charter for portable multi-rack POD management.
- **Serving energy:** Observable Slack Reservation (OSR) shows brief waiting before waking an idle GPU cuts interactive LLM serving energy 6.46–10.88% at moderate load.

## Key developments

### 1. OCP publishes Single-Phase Direct-to-Chip Cold Plate Test Specification v1.0.0 (Thermal · Industry Standard)

The Open Compute Project (OCP) published its Single-Phase Direct-to-Chip Cold Plate Test Specification v1.0.0 ([OCP Spec PDF](https://www.opencompute.org/wp-content/uploads/2026/10/OCP-Cold-Plate-Test-Specification-V1.0.0.pdf), published industry standard), establishing unified thermal, hydraulic, and material/corrosion test boundaries for high-TDP AI cold plates. Paired with OCP's Modular Technology Cooling Systems (TCS) guidance on 25-micron filtration, fluid cleanliness, head-loss budgets, and pre-commissioning, the spec gives hyperscalers and vendors a common validation yardstick instead of proprietary bench tests.

### 2. Eaton integrates Boyd Thermal for grid-to-chip AI liquid cooling (Thermal · Industry)

Following completion of its Boyd Thermal acquisition, Eaton combined Boyd's liquid cold plates, rack manifolds, <abbr title="Coolant Distribution Unit regulating secondary liquid coolant to server racks">CDUs</abbr>, and two-phase heat-transfer portfolio with Eaton's power distribution hardware ([Eaton](https://www.eaton.com/us/en-us/company/news-insights/news-releases/2026/eaton-completes-acquisition-of-leading-liquid-cooling-solutions-provider-boyd-thermal.html), completed corporate integration targeting NVIDIA GB200 NVL72-class deployments). Consolidating electrical switchgear and chip-level thermal hardware under one vendor reflects operators' push to co-engineer power and cooling blocks from the substation to the socket.

### 3. Dell iDRAC10 enforces Redfish liquid-leak power-on interlocks on GB300 racks (OOB · Industry)

On liquid-cooled PowerEdge XE9712 GB300 systems built on <abbr title="Open Compute Project Data Center Secure Control Module housing the BMC">DC-SCM</abbr>, Dell iDRAC10 automatically blocks server power-on whenever a coolant leak is detected and exposes `LeakDetectorCollection`, `EnvironmentMetrics`, and `ThermalConfig.1.LiquidCoolLeakPowerOnPolicy` over <abbr title="DMTF's RESTful JSON/HTTPS standard for out-of-band server and infrastructure management">Redfish</abbr> ([Dell iDRAC10 Manual](https://www.dell.com/support/manuals/en-ng/poweredge-xe9712i/idrac10_1.30.xx_ug/liquid-cooling-leak-detection?guid=guid-f5e64774-17fc-4513-822f-aa6a102d297b&lang=en-us), shipping firmware documentation). Moving leak interlocks and real-time JSON telemetry into the host-independent management plane prevents catastrophic fluid faults before the OS boots.

### 4. OCP OpenRMC revises charter for portable, multi-rack AI POD management (OOB · Industry Standard)

OCP's Hardware Management Project revised the <abbr title="Open Rack Management Controller, OCP's Redfish-based rack-level out-of-band management architecture">OpenRMC</abbr> charter to decouple rack management from fixed single-controller firmware ([OCP OpenRMC](https://www.opencompute.org/projects/hardware-management/openrmc/), standards charter update). OpenRMC now targets modular, portable software deployable as firmware, host apps, or containers that scales from single racks to multi-rack AI PODs over a stable Redfish northbound interface with standardized rack policies and predictive failure analysis.

### 5. Brief waiting before waking idle GPUs cuts interactive LLM serving energy 6.46–10.88% (Other · Academic)

Dispatching rejected long prompts immediately to an idle GPU spreads light traffic across the cluster and wastes energy. Ma et al. ([arXiv:2612.36686](https://arxiv.org/abs/2612.36686), Dec 22) introduce Observable Slack Reservation (OSR), which estimates per-stream delay slack from token receipt times and waits briefly before waking an idle GPU. On four A800 GPUs at 0.5 load, OSR saves 6.46% energy on Qwen and 7.36% on Llama over a concurrency cap of 16 (10.88% and 7.77% on eight A800s), though at 0.7 load Llama uses 0.45% more energy and p99 <abbr title="Time-to-First-Token, latency from prompt submission to the first generated token">TTFT</abbr> rises 72 ms versus a phase-count rule.

## Bottom line

Liquid cooling is maturing from bespoke hardware into testable standards and host-independent safety interlocks—from OCP's cold-plate test spec and OpenRMC's multi-rack software shift to iDRAC10's Redfish leak cutoffs—while cluster schedulers like OSR show that even modest idle-GPU waiting rules can save 6–11% energy at moderate load.

## Also noted

- **Eaton-Boyd Two-Phase & Conduction Portfolio** ([Eaton](https://www.eaton.com/us/en-us/company/news-insights/news-releases/2026/eaton-completes-acquisition-of-leading-liquid-cooling-solutions-provider-boyd-thermal.html)): Extends liquid and two-phase thermal assemblies across data-center, aerospace, and industrial platforms.
- **Parallel Prefetching for GPU Monte Carlo** ([arXiv:2612.36384](https://arxiv.org/abs/2612.36384), Dec 22): Accelerates particle-swap Monte Carlo equilibration on GPUs via parallel prefetching.

## Glossary

- **CDU:** Coolant Distribution Unit regulating secondary liquid-cooling loops.
- **DC-SCM:** OCP Data Center Secure Control Module standardizing BMC hardware.
- **Redfish:** DMTF's RESTful JSON/HTTPS API for out-of-band infrastructure management.
- **OpenRMC:** OCP's Redfish-based rack and POD management architecture.
- **TTFT:** Time-to-First-Token latency in interactive LLM serving.
