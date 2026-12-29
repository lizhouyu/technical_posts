---
title: "2026-12-29: AMD Helios 89% liquid capture; 14 MW CDUs; OAM Redfish RAS & forecast-free microgrids"
date: 2026-12-29 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, cdu, amd-helios, out-of-band, redfish, openbmc, microgrid]
---

## At a glance

- **Rack-scale liquid cooling:** AMD's open Helios rack architecture captures ~89% of rack heat via direct liquid cooling with location-aware leak detection, building on MI355X's 1,400 W liquid-cooled GPU envelope.
- **High-capacity CDUs:** Trane Technologies' LiquidStack scales its commercially available GigaModular <abbr title="Coolant Distribution Unit regulating secondary liquid coolant to server racks">CDU</abbr> platform to 14 MW and introduces the architecture-agnostic CDU 2.X line.
- **OOB & microgrid control:** AMD's <abbr title="Open Compute Project Accelerator Module baseboard connecting multiple GPUs inside a server">OAM</abbr> Satellite Management Controller exposes decoded memory-error and firmware telemetry over <abbr title="DMTF's RESTful JSON/HTTPS standard for out-of-band server and infrastructure management">Redfish</abbr>; forecast-free online convex learning matches MIQP dispatch on AI inference microgrids.

## Key developments

### 1. AMD Helios captures ~89% of rack heat via liquid cooling; MI355X reaches 1,400 W (Thermal · Industry)

AMD's open-standard Helios rack-scale reference architecture—built on the <abbr title="Open Compute Project Open Rack Wide specification for high-density AI racks">OCP ORW</abbr> framework for MI455X GPUs and EPYC "Venice" CPUs—uses direct liquid cooling to capture roughly 89% of rack heat at the source before it enters room air, paired with rack-location-aware leak detection ([AMD ROCm Blog](https://rocm.blogs.amd.com/ecosystems-and-partners/cdna5-helios/README.html), vendor reference architecture). Earlier in the line, moving from air-cooled MI350X (1,000 W) to direct-liquid-cooled MI355X lifts per-GPU thermal design power to 1,400 W while leaving bare dies open for qualified OEM cold plates ([AMD CDNA 4 Whitepaper PDF](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-4-architecture-whitepaper.pdf), vendor specification).

### 2. Trane and LiquidStack scale commercial CDUs to 14 MW and launch CDU 2.X (Thermal · Industry)

Following Trane Technologies' completed acquisition of LiquidStack (March 2026), LiquidStack announced commercial availability of its GigaModular CDU platform with expanded 14 MW capacity aimed at high-density AI builds including NVIDIA Vera Rubin-class specifications ([LiquidStack](https://liquidstack.com/news/liquidstack-gigamodular-cdu-platform-is-now-commercially-available-with-expanded-14-mw-capacity), vendor product release). Trane subsequently debuted the architecture-agnostic LiquidStack CDU 2.X platform at Yotta 2026 for high-flow, multi-vendor rack deployments ([Trane Technologies](https://www.trane.com/commercial/north-america/us/en/about-us/newsroom/press-releases/liquidstack-cdu-2x.html), vendor announcement). Field uptime and fouling-resistance data from multi-megawatt customer sites have not yet been published.

### 3. AMD OAM OpenBMC exposes decoded HBM error and firmware telemetry over Redfish (OOB · Industry)

AMD's management stack runs OpenBMC on the <abbr title="Satellite Management Controller handling out-of-band telemetry and control on an accelerator baseboard">SMC</abbr> of Instinct OAM baseboards to surface host-independent health and firmware telemetry over standard Redfish URIs ([AMD Docs](https://docs.amd.com/api/khub/documents/3EnUXGEgyiGXXGBa_1lPcA/content), official documentation). Recent updates expose decoded Advanced Correctable Error (ACA) structures, rolling-window HBM correctable-error thresholds, and active BKC/IFWI firmware inventories out of band—giving fleet operators predictive fault hooks without host OS agents.

### 4. Forecast-free online convex learning matches MIQP on AI data-center microgrids (Other · Academic)

Predict-and-optimize microgrid controllers require load forecasts and repeated mixed-integer solves. Beylunioglu et al. ([arXiv:2612.40346](https://arxiv.org/abs/2612.40346), Dec 24) benchmark lightweight, forecast-free Online Convex Learning (<abbr title="Online Convex Learning, a lightweight feedback-based optimization method that updates control decisions without load forecasts">OCL</abbr>) against forecaster-based and perfect-information MIQP controllers across campus PV/demand traces and synthetic AI inference/training loads derived from GPU measurements. Once base generation reaches median net demand, OCL matches or outperforms forecaster-based MIQP across most tested AI inference ranges and performs on par on training loads, with faster feedback improving response to sub-hourly swings.

## Bottom line

Open rack-scale cooling (AMD Helios at ~89% liquid capture) and 14 MW modular CDUs (Trane/LiquidStack) reinforce that multi-megawatt thermal capacity is now a standard facility block, while AMD's OpenBMC/Redfish SMC stack extends out-of-band observability deep into HBM error windows. On the energy-control side, forecast-free feedback controllers show you do not always need heavy MILP stacks to handle bursty AI loads.

## Also noted

- **Closed-Loop DFL for HESS MPC** ([arXiv:2612.40849](https://arxiv.org/abs/2612.40849), Dec 24): Decision-focused learning with convex QP relaxation reduces hybrid energy storage dispatch cost on held-out MIT Supercloud GPU traces.
- **NDGuard on Edge NPUs** ([arXiv:2612.40881](https://arxiv.org/abs/2612.40881), Dec 24): Detects and fixes LLM inference nondeterminism on edge NPUs.

## Glossary

- **CDU:** Coolant Distribution Unit regulating secondary liquid-cooling loops.
- **OAM / SMC:** OCP Accelerator Module baseboard and its out-of-band Satellite Management Controller.
- **Redfish:** DMTF's RESTful JSON/HTTPS API for out-of-band infrastructure management.
- **OCP ORW:** Open Compute Project Open Rack Wide standard for high-density AI racks.
- **OCL:** Online Convex Learning, forecast-free feedback control for microgrid dispatch.
