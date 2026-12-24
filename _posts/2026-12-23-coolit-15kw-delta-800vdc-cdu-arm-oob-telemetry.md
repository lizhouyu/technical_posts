---
title: "2026-12-23: 15 kW cold plates & 800 VDC CDUs; Arm OpenBMC telemetry; Jetson Thor looped LLMs"
date: 2026-12-23 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, cold-plate, cdu, out-of-band, openbmc, scmi, edge-gpu]
---

## At a glance

- **High-flux liquid cooling:** CoolIT demonstrates a 15 kW Split-Flow cold plate alongside its 3 MW CHx 3000 <abbr title="Coolant Distribution Unit regulating secondary liquid coolant to server racks">CDU</abbr>; Delta debuts an 800 VDC-powered 2.5 MW in-row CDU and 3,000 W power-shelf cold plates.
- **Out-of-band telemetry:** Arm details a host-independent Neoverse telemetry pipeline combining <abbr title="System Control and Management Interface, Arm's standardized protocol for SoC power, thermal, and telemetry control">SCMI</abbr> with OpenBMC Redfish `TelemetryService` and OpenTelemetry collectors.
- **Power & edge efficiency:** Measurement-driven GPU waveform templates stress-test data-center <abbr title="Uninterruptible Power Supply conditioning and backing up facility power">UPS</abbr> dynamics, while shared-KV looped-transformer decoding cuts Jetson AGX Thor energy 2.0–3.5x at 32K context.

## Key developments

### 1. CoolIT demonstrates 15 kW single-phase cold plate and 3 MW CHx 3000 CDU (Thermal · Industry)

CoolIT Systems demonstrated a 15 kW single-phase direct-liquid-cooling cold plate using its Split-Flow microchannel architecture to extend water-glycol cooling toward future ultra-dense AI packages, paired with its 3 MW row-based CHx 3000 CDU ([CoolIT 15 kW release](https://www.coolitsystems.com/resources/news/15kw_press_release/); [CoolIT CDUs](https://www.coolitsystems.com/products-services/data-center-products/cooling-distribution-units/), vendor demonstrations). CoolIT also integrates Ecolab's 3D TRASAR coolant monitoring for continuous fluid-quality telemetry, though third-party thermal-resistance and pressure-drop curves for the 15 kW prototype remain undisclosed.

### 2. Delta debuts 800 VDC-powered 2.5 MW in-row CDU and 3,000 W power-shelf cold plates (Thermal · Industry)

At SC26, Delta Electronics showcased an 800 VDC-powered 2.5 MW in-row liquid-to-liquid CDU alongside ultra-thin multi-channel cold plates embedded in power shelves for components up to 3,000 W ([Delta Americas](https://www.delta-americas.com/en-us/news/40296), vendor product showcase). Pairing direct 800 VDC pump power with liquid-cooled power shelves targets 100%-liquid AI halls by eliminating AC-DC conversion stages on the cooling plant and removing air-cooled hot spots inside power racks.

### 3. Arm Neoverse standardizes bulk OOB telemetry via SCMI and OpenBMC Redfish (OOB · Industry)

Arm's reference <abbr title="Out-of-band management operating independently of the host OS via a dedicated BMC">OOB</abbr> telemetry architecture for Neoverse servers streams power, thermal, and performance counters from the SoC over SCMI into OpenBMC and exposes bulk payloads northbound via DMTF <abbr title="DMTF's RESTful JSON/HTTPS standard for out-of-band server and infrastructure management">Redfish</abbr> `TelemetryService` ([Arm Community Blog](https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/out-of-band-telemetry-on-arm-neoverse-servers), vendor reference architecture). Using structured binary capture formats (TDCF/SHMTI) fed into OpenTelemetry collectors, VictoriaMetrics, and Grafana avoids legacy polling bottlenecks across large fleets without consuming host CPU cycles.

### 4. Measurement-driven GPU load templates stress-test data-center UPS dynamics (Other · Academic)

Idealized square waves miss real GPU power variability, while raw traces cannot be rescaled to test new cluster sizes. Kong et al. ([arXiv:2612.34974](https://arxiv.org/abs/2612.34974), Dec 21) segment measured GPU power cycles into low/high plateaus and rising/falling transitions, extract normalized waveform templates, and apply independent variability gains before time-shifting and aggregating across rack groups with fixed non-GPU loads and conversion losses. Applied to a grid-interfaced UPS electrical model, the configurable profiles expose dynamic supply responses across operating regimes.

### 5. Shared-KV looped transformers cut Jetson AGX Thor decoding energy 2.0–3.5x (Other · Academic)

Pipelined self-speculative decoding on looped transformers saves weight fetches but duplicates <abbr title="Key-Value cache storing past attention states during autoregressive LLM decoding">KV cache</abbr> storage across loop iterations, overwhelming edge DRAM. Cuyckens et al. ([arXiv:2612.34918](https://arxiv.org/abs/2612.34918), Dec 21) fine-tune four looped transformers to share one KV cache across iterations, combine lower early-iteration precision with early exit, fetch one unified KV subset, and gate draft tokens with an energy-aware controller. On a Jetson AGX Thor at 32K context, the stack cuts energy per accepted token 2.0–3.5x and DRAM capacity 2.4–3.1x over LoopCache with 0.1–1.3% mean accuracy loss.

## Bottom line

Single-phase cold plates are stretching past 15 kW while 800 VDC-powered CDUs and liquid-cooled power shelves close the remaining air-cooled gaps in AI halls. On the control side, SCMI-to-Redfish bulk telemetry, rescalable GPU power templates, and energy-gated edge decoding all replace static averages with fine-grained, hardware-aware control.

## Also noted

- **Robust c-BAs Production** ([arXiv:2612.34695](https://arxiv.org/abs/2612.34695), Dec 21): Advances reproducible synthesis of ultra-high-thermal-conductivity cubic boron arsenide (c-BAs) for future semiconductor heat spreading.
- **Hierarchical Adaptive Token Offloading** ([arXiv:2612.34111](https://arxiv.org/abs/2612.34111), Dec 21): Device-edge collaborative LLM inference combining adaptive token offloading with speculative decoding.

## Glossary

- **CDU:** Coolant Distribution Unit regulating secondary liquid-cooling loops.
- **SCMI:** Arm System Control and Management Interface for SoC power/thermal telemetry.
- **OOB / Redfish:** Host-independent out-of-band management and DMTF's REST API standard.
- **UPS:** Uninterruptible Power Supply conditioning and backing up data-center power.
- **KV cache:** Stored attention key/value tensors reused during LLM token generation.
