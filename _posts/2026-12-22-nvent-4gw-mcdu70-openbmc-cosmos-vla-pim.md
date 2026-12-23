---
title: "2026-12-22: 4 GW liquid cooling & 2.5 MW CDUs; OpenBMC AI-fabric telemetry; VLA-PIM"
date: 2026-12-22 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, cdu, out-of-band, openbmc, redfish, power-conversion, vla-pim]
---

## At a glance

- **Data-center liquid cooling:** nVent surpasses 4 GW of deployed liquid cooling and showcases its 2.3 MW CX121 modular <abbr title="Coolant Distribution Unit regulating secondary liquid coolant to server racks">CDU</abbr>; Motivair by Schneider Electric scales single-unit cooling to 2.5 MW with the MCDU-70.
- **Out-of-band management:** Insyde, ASPEED, and Astera Labs stream per-lane AI-fabric <abbr title="Serializer/Deserializer high-speed interconnect transceiver">SerDes</abbr> health out of band over OpenBMC and Redfish on AST2700 hardware.
- **Power & edge robotics:** A 3 kW rack study quantifies grid-to-GPU conversion losses under 0.1–3 Hz AI load swings, while VLA-PIM pairs a GPU with LPDDR5X processing-in-memory for 2.52x lower edge VLA energy.

## Key developments

### 1. nVent surpasses 4 GW of deployed liquid cooling and debuts 2.3 MW CX121 CDU (Thermal · Industry)

nVent announced at SC26 that its cumulative deployed data-center liquid cooling capacity has passed 4 GW, alongside its new CX121 modular CDU rated up to 2.3 MW for high-density AI silicon ([nVent](https://investors.nvent.com/press-releases/press-release-details/2026/nVent-Features-Expanded-Liquid-Cooling-and-Power-Portfolio-at-SC26/default.aspx), vendor-reported deployment milestone and product showcase). The showcase also covered <abbr title="Rear Door Heat Exchanger mounted on the rack rear to reject exhaust heat into a water loop">RDHx</abbr> integration for AMD's Helios rack platform, the OCP Project Brazos liquid-to-air CDU, and the MAVERICK 800 VDC power rack for retrofitting AC halls without full facility redesign.

### 2. Motivair MCDU-70 scales single-unit liquid cooling to 2.5 MW for AI factories (Thermal · Industry)

Motivair by Schneider Electric's MCDU-70 delivers up to 2.5 MW of liquid-to-liquid cooling per unit and scales to 10 MW and beyond under centralized EcoStruxure control ([Motivair](https://www.motivaircorp.com/news/motivair-by-schneider-electric-announces-new-cdu/), vendor product specification). Designed for 1 MW-class racks and aligned with NVIDIA's Omniverse DSX 4+2 redundancy blueprint (six units per cluster), the MCDU-70 pairs dual heat exchangers for low-pressure-drop parallel filtration with integrated <abbr title="Programmable Logic Controller automating industrial pump, valve, and thermal loops">PLC</abbr> automation and redundant variable-speed pumps.

### 3. OpenBMC on ASPEED AST2700 streams AI-fabric SerDes telemetry over Redfish (OOB · Industry)

Insyde Software's Supervyse OPF OpenBMC firmware integrates Astera Labs' COSMOS rack-scale telemetry model on ASPEED AST2700/AST2750 <abbr title="Open Compute Project Data Center Secure Control Module standardizing modular BMC hardware">OCP DC-SCM</abbr> hardware to expose per-lane eye height, bit-error rates, and link states from Aries retimers and Scorpio switches out of band via <abbr title="DMTF's RESTful JSON/HTTPS standard for out-of-band infrastructure management">Redfish</abbr> ([Insyde](https://www.insyde.com/news/press-releases/insyde-software-presents-advances-in-ai-rack-telemetry-and-security-in-openbmc-at-2026-ocp-apac-summit/), vendor demonstration at OCP APAC Summit). Anchored by AST2700's OCP Caliptra silicon Root of Trust, the stack moves high-speed AI interconnect diagnostics into the host-independent management plane.

### 4. Grid-to-GPU conversion losses quantified under 0.1–3 Hz AI load swings (Other · Academic)

Repetitive AI training and inference power swings—typically 1.0 to 0.2 per-unit at 0.1–3 Hz—propagate through cascaded facility and board conversion stages and degrade conversion efficiency. Joshi et al. ([arXiv:2612.31937](https://arxiv.org/abs/2612.31937), Dec 19) combine an energy-based cycle-average analytical model with measurements on a 3 kW laboratory AI rack under square-wave and representative AI profiles, extending the efficiency trace down to the 1 V point-of-load processor supply.

### 5. VLA-PIM cuts edge robot VLA inference energy 2.52x via LPDDR5X co-design (Other · Academic)

Running a compute-heavy vision-language backbone alongside a memory-bound action expert via dual streams on one edge GPU yields negligible speedup. Wang et al. ([arXiv:2612.34230](https://arxiv.org/abs/2612.34230), Dec 21) propose VLA-PIM, partitioning the vision-language model onto the GPU and the action expert onto LPDDR5X <abbr title="Processing-in-Memory placing compute units inside DRAM banks to cut memory-movement energy">PIM</abbr> ranks. An input-preloading microarchitecture and DQ-bus-aware dataflow increase GPU-available bus cycles by 34%, achieving 1.82x speedup and 2.52x energy reduction over a serial GPU baseline in Ramulator simulation calibrated with NVIDIA Thor measurements.

## Bottom line

Multi-megawatt CDUs (2.3–2.5 MW) are now standardizing around 4+2 AI-factory footprints while OpenBMC and Redfish absorb physical-layer SerDes health alongside thermal and power telemetry. Meanwhile, transient 0.1–3 Hz AI load swings and edge-robot memory bottlenecks show why power-conversion and memory-plane co-design still drive real energy margins.

## Also noted

- **Short-Term AI Training Load Forecasting** ([arXiv:2612.34027](https://arxiv.org/abs/2612.34027), Dec 21): Tracked site adaptation of a time-series foundation model for short-term AI data-center training load forecasting.
- **Joint CLR-ESR Dispatch in ERCOT** ([arXiv:2612.32421](https://arxiv.org/abs/2612.32421), Dec 19): Co-located data-center controllable load resource and battery energy storage dispatch in ERCOT.

## Glossary

- **CDU / RDHx:** Coolant Distribution Unit / Rear Door Heat Exchanger for rack liquid cooling.
- **SerDes:** High-speed serializer/deserializer link transceiver in AI fabrics.
- **OCP DC-SCM:** Modular Data Center Secure Control Module housing the BMC.
- **PIM:** Processing-in-Memory executing memory-bound ops inside DRAM.
