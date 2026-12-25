---
title: "2026-12-25: Two-phase 2.5 kW+ cold plates; AMI OneTree 3.0 AST2700; DDU grid co-expansion"
date: 2026-12-25 08:30:00 +0800
categories: [Daily Brief, AI Infrastructure]
tags: [thermal-management, two-phase-cooling, cold-plate, out-of-band, openbmc, ast2700, grid-planning]
---

## At a glance

- **Two-phase direct-to-chip:** ZutaCore and Munters pair waterless two-phase loops directly to rooftop dry coolers while Accelsius details warm-water B200 performance; Wiwynn publishes two-phase pool-boiling cold plates targeting over 2.5 kW per die.
- **Out-of-band firmware:** AMI MegaRAC OneTree 3.0 expands OpenBMC support for ASPEED AST2700 A1 <abbr title="Open Compute Project Data Center Secure Control Module housing the BMC">DC-SCM</abbr> platforms with dedicated liquid-cooling control packs over Redfish.
- **Grid co-expansion:** Modeling interacting decision-dependent uncertainties cuts data-center/grid co-expansion costs 40.74% on IEEE RTS-24 and 6.44% on IEEE 118-bus, saving USD 279 million when computing risk channels are active.

## Key developments

### 1. ZutaCore Z2O and Accelsius push waterless and warm-water two-phase direct-to-chip (Thermal · Industry)

ZutaCore and Munters unveiled the waterless <abbr title="Zero-H2O unified two-phase dielectric refrigerant loop connecting chip cold plates directly to rooftop dry coolers">Z2O</abbr> architecture, running a unified dielectric two-phase loop straight from chip-level cold plates to rooftop dry coolers to eliminate traditional <abbr title="Coolant Distribution Unit regulating secondary liquid coolant to server racks">CDUs</abbr>, chillers, and facility water ([ZutaCore](https://blog.zutacore.com/press-releases/zutacore-unveils-z2o-zero-h2o-near-zero-cooling-e), vendor architecture announcement). Separately, Accelsius published warm-water benchmark analysis for its NeuCool two-phase system showing cooler cold-plate temperatures and lower coolant flow rates than stock single-phase water setups on NVIDIA B200-class servers ([Accelsius Whitepaper PDF](https://accelsius.com/wp-content/uploads/Warm-Water-Ready-Accelsius-Whitepaper.pdf), vendor-sponsored benchmark).

### 2. Wiwynn targets >2.5 kW/die with two-phase pool-boiling cold plates (Thermal · Industry)

Wiwynn released technical white papers detailing two-phase pool-boiling cold plates engineered to evacuate over 2.5 kW per die alongside non-uniform straight-microchannel cold plates targeting heat fluxes above 350 W/cm² ([Wiwynn](https://www.wiwynn.com/whitepapers/innovative-two-phase-cold-plate-solutions-for-future-high-power-ai-chips), vendor engineering white paper). For facilities without full chilled-water piping, Wiwynn pairs these cold plates with Air-Assisted Liquid Cooling (AALC) loops to bridge brownfield racks toward multi-kilowatt accelerators.

### 3. AMI MegaRAC OneTree 3.0 expands OpenBMC liquid-cooling control on ASPEED AST2700 (OOB · Industry)

AMI's MegaRAC OneTree 3.0 OpenBMC release expands unified silicon support for ASPEED AST2700 A1 management processors and AST27x0 DC-SCM modules ([AMI](https://www.ami.com/resources/announcing-megarac-onetree-version-3-0/), vendor firmware release). Built around DMTF <abbr title="DMTF's RESTful JSON/HTTPS standard for out-of-band server and infrastructure management">Redfish</abbr> telemetry, sensor frameworks, and policy-based automation, OneTree bundles a dedicated Liquid Cooling (SCM) product pack so server OEMs can standardize out-of-band pump, leak, and thermal-loop control independently of the host OS.

### 4. Decision-dependent uncertainty flips the value of data-center/grid co-expansion (Other · Academic)

Expanding AI data centers changes both future workloads and synchronized grid disturbances, so planning risks interact non-additively. Yang et al. ([arXiv:2612.39336](https://arxiv.org/abs/2612.39336), Dec 23) build a multi-stage robust co-expansion framework with four <abbr title="Decision-Dependent Uncertainty where investment choices alter the magnitude or distribution of future operational risks">DDU</abbr> channels—workloads, synchronized power deviations, renewable output, and grid access—and evaluate all 16 combinations. Full-DDU planning cuts discounted costs 40.74% on IEEE RTS-24 and 6.44% on IEEE 118-bus versus frozen exposures; on the 118-bus system, jointly modeling renewable and grid-access risks raises cost by USD 1.043 billion when computing channels are frozen but saves USD 279 million when both are active.

## Bottom line

Two-phase direct-to-chip cooling is moving from lab demos toward >2.5 kW/die cold plates and waterless dry-cooler loops, while AMI OneTree 3.0 brings standardized liquid-cooling control onto AST2700 OpenBMC silicon. At the grid layer, ignoring how AI build-out reshapes synchronized power deviations can turn risk-aware planning from a USD 279 million saving into a USD 1.043 billion penalty.

## Also noted

- **Cybernetic Thresholds for Data-Center Expansion** ([arXiv:2612.40050](https://arxiv.org/abs/2612.40050), Dec 23): Proposes a cybernetic threshold framework linking AI energy demand and territorial grid governance.
- **Rethinking Energy-Efficient Compute for RAN** ([arXiv:2612.38697](https://arxiv.org/abs/2612.38697), Dec 23): Argues workload orchestration alone is insufficient for energy-efficient edge RAN compute without hardware-level power proportionality.

## Glossary

- **CDU:** Coolant Distribution Unit regulating secondary liquid-cooling loops.
- **Z2O:** ZutaCore/Munters waterless two-phase loop from cold plates to dry coolers.
- **DC-SCM:** OCP Data Center Secure Control Module standardizing BMC hardware.
- **Redfish:** DMTF's RESTful JSON/HTTPS API for out-of-band infrastructure management.
- **DDU:** Decision-Dependent Uncertainty where investments reshape future risk distributions.
