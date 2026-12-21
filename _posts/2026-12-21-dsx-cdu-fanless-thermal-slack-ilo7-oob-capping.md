---
title: "2026-12-21: DSX-ready 2.3 MW CDUs; fanless LLM thermal slack; iLO 7 Blackwell OOB capping"
date: 2026-12-21 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, liquid-cooling, cdu, rdhx, out-of-band, redfish, ilo, fanless-llm]
---

## At a glance

- **Data-center liquid cooling:** Vertiv qualifies its 2.3 MW CoolChip <abbr title="Coolant Distribution Unit circulating and regulating secondary liquid coolant to server racks">CDU</abbr> as NVIDIA DSX Ready, while Supermicro expands its modular lineup with 250 kW 4U in-rack CDUs and 10–120 kW rear-door heat exchangers.
- **Client thermal control:** On a fanless laptop, continuous background LLM backfilling during agent tool waits inflates post-tool latency by 41.5% due to thermal throttling; CoolFill reclaims 19.2% median latency via tail cooling holds.
- **Out-of-band management:** HPE iLO 7 v1.21.00 adds <abbr title="Out-of-band management operating independently of the host OS via a dedicated controller such as a BMC">OOB</abbr> Blackwell GPU power capping and liquid-cooling telemetry; DMTF Redfish 2026.2 adds policy automation schemas.

## Key developments

### 1. Vertiv qualifies 2.3 MW CoolChip CDU as NVIDIA DSX Ready (Thermal · Industry)

Vertiv's 2.3 MW CoolChip liquid-to-liquid CDU became the first CDU specifically qualified under NVIDIA's DSX Ready program for AI factories ([Vertiv](https://www.vertiv.com/en-us/about/news-and-events/corporate-news/2026/vertiv-coolant-distribution-unit-qualified-as-nvidia-dsx-ready-for-ai-factory-infrastructure/), vendor-announced qualification). Designed for end-of-row or perimeter installation, the unit supports both direct-to-chip cold plates and <abbr title="Rear Door Heat Exchanger mounted on the back of a server rack to remove exhaust heat into a water loop">RDHx</abbr> loops in high-density AI deployments. Qualification against NVIDIA DSX criteria gives operators a pre-vetted multi-megawatt thermal building block, though field thermal-resistance and uptime data remain operator-specific.

### 2. Supermicro expands DCBBS cooling with 250 kW 4U in-rack CDUs and 10–120 kW RDHx (Thermal · Industry)

Supermicro expanded its Data Center Building Block Solutions (DCBBS) liquid-cooling portfolio with ten RDHx models rated from 10 kW to 120 kW per door (up to 240 kW rack-level) across EIA, <abbr title="Open Rack Version 3, Open Compute Project's 48V rack and blind-mate liquid-cooling standard">ORv3</abbr>, and MGX racks, paired with a 4U in-rack CDU rated to 250 kW ([Supermicro IR](https://ir.supermicro.com/news/news-details/2026/Supermicro-Expands-End-to-End-DCBBS-Liquid-Cooling-Portfolio-with-Rear-Door-Heat-Exchangers-for-High-Density-AI-and-HPC-Infrastructure/default.aspx); [4U CDU datasheet](https://www.supermicro.com/datasheet/datasheet_In_Rack_CDU.pdf), vendor specifications). The 4U CDU accepts warm supply water up to 45 °C—reducing chiller reliance—and includes redundant pumps and power supplies for retrofit and greenfield racks.

### 3. CoolFill preserves perishable thermal slack for fanless LLM agents (Thermal · Academic)

On a fanless laptop co-serving interactive tool-calling agents and background LLM jobs, continuous backfilling during tool waits inflates foreground post-tool <abbr title="Time-to-First-Token, latency from prompt submission to the first generated token">TTFT</abbr> by 41.5%, with 72% of the slowdown occurring after GPU handoff due to thermal clock throttling. Tan et al. ([arXiv:2612.28004](https://arxiv.org/abs/2612.28004), Dec 17) show that brief idling restores prefill speed but resumed backfilling quickly reheats the die. Their unprivileged user-space scheduler, CoolFill, harvests early wait windows and inserts online tail cooling holds, cutting median and mean post-tool TTFT by 19.2% and 7.9% over full backfill while keeping 91.5% of background latency gains.

### 4. HPE iLO 7 v1.21.00 adds OOB Blackwell GPU power capping and DLC telemetry (OOB · Industry)

HPE iLO 7 firmware v1.21.00 extends host-independent power and thermal control to high-density accelerators and liquid loops ([HPE Support](https://support.hpe.com/hpesc/public/docDisplay?docId=sd00007695en_us&page=GUID-8FA4FA06-750C-4C66-8BF6-3E5FCCBF3B45.html&docLocale=en_US), shipping firmware release). The release adds OOB GPU power capping for NVIDIA RTX PRO 6000 Blackwell DC and H200 NVL, exposes per-GPU temperature, GUID, power-cap, and energy counters plus global watt-hour telemetry over <abbr title="DMTF's RESTful JSON/HTTPS standard for out-of-band server and infrastructure management">Redfish</abbr>, and adds <abbr title="Intelligent Platform Management Interface Sensor Data Records used by BMCs to report hardware sensor readings">IPMI SDR</abbr> detection for Direct Liquid Cooling (DLC) device speed and redundancy.

### 5. DMTF Redfish 2026.2 adds policy automation for liquid-cooled fleets (OOB · Industry Standard)

DMTF's Redfish Release 2026.2 (Specification v1.25.0) introduces 48 schema updates aimed at automated out-of-band operations across hybrid and liquid-cooled infrastructure ([DMTF Redfish](https://www.dmtf.org/standards/redfish), published standard). Key additions include `Policy` and `PolicyService` schemas for autonomous condition-triggered actions, standalone `Device` and `EventService` registries, and resource aliases, building on DMTF's modular `ThermalSubsystem` and `PowerSubsystem` models for CDUs, cold plates, pumps, and valves.

## Bottom line

Thermal hardware and out-of-band management are converging: multi-megawatt CDUs and 45 °C warm-water racks are standardizing physical heat rejection, while iLO 7 and Redfish 2026.2 move GPU power capping and liquid-loop telemetry into the host-independent control plane—and even fanless laptops now require explicit thermal-slack scheduling.

## Also noted

- **IMD-DC** ([arXiv:2612.28933](https://arxiv.org/abs/2612.28933), Dec 17): Systematic review and supervisory framework coupling hyperscale AI data-center cooling, grid interaction, water/carbon, and cyber-physical security.
- **Contention-Aware On-Device LLM Inference** ([arXiv:2612.27983](https://arxiv.org/abs/2612.27983), Dec 17): Quality-predicted KV-cache compression for resource-contended local LLM serving.

## Glossary

- **CDU:** Coolant Distribution Unit regulating secondary liquid-cooling loops.
- **RDHx:** Rear Door Heat Exchanger removing rack exhaust heat via water.
- **OOB / Redfish:** Out-of-band host-independent management and DMTF's REST API standard.
- **TTFT:** Time-to-First-Token latency in LLM inference.
- **ORv3:** Open Compute Project Open Rack Version 3 standard.
