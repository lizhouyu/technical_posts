---
title: "2026-12-14: Robots budget their own heat; an audited ledger for flexibility; the inertia floor under cooling"
description: "BodyFutures makes robot policies forecast motor heat and energy loss before acting; SCOUT fails benchmark-accurate detectors on a 5 Hz on-robot gate; workload-inventory modelling cuts firm data-centre capacity from 14.69 MW at 1 h to 4.53 MW at 24 h; a coupled grid-cooling simulation puts first thermal failures at 55-60% renewable penetration; EMS-aware predictive cooling trims a 5.11 MWh BESS by 25%."
date: 2026-12-14 08:30:00 +0800
categories: [AI Infrastructure, Daily Brief]
tags: [robot-computing, thermal, energy, digital-twin, data-center, cooling, flexibility, grid, bess, academia]
---

## At a glance

- **Robot compute (A):** <a href="https://arxiv.org/abs/2612.17733">BodyFutures</a> makes robot policies forecast how their own motor heat and energy drain shrink future capability, lifting reward 11.5%; <a href="https://arxiv.org/abs/2612.18078">SCOUT</a> fails benchmark-accurate open-vocabulary detectors on a 5 Hz on-robot gate.
- **Infrastructure twins (B):** <a href="https://arxiv.org/abs/2612.15567">Li et al.</a> price data-centre flexibility as an inventory, with firm upward capacity falling from 14.69 MW at 1 h to 4.53 MW at 24 h; <a href="https://arxiv.org/abs/2612.10376">Arega et al.</a> place the first cooling failures at 55-60% renewable penetration.
- **Power and thermal (C):** <a href="https://arxiv.org/abs/2612.15558">Li et al.</a> cut cooling energy by up to 25% on a 5.11 MWh liquid-cooled battery using EMS-aware predictive control.

## Key developments

### 1. A policy that forecasts what its own heat will cost

Sustained effort heats motors, drains the battery, and quietly reduces the torque a command actually delivers, yet most learned dynamics models treat the robot's own body as a fixed interface. Malladi, Gupta and Rahman (Dec 14) define **predictive interoception**: action-conditioned prediction of future internal state and embodied capability, scored by <abbr title="FAC: Future Action Capacity, a normalized scalar proxy for remaining physical capability.">FAC</abbr>. Their **BodyFutures-Bench** adds usage-dependent body dynamics to four simulated morphologies; a frozen Interoceptive World Model supplies a predicted future-capacity cost that is combined with current-body and reserve terms in the policy objective. On FeverAnt (5 seeds, 50 episodes each), PPO with predictive preservation gains 11.5% task reward, 9.8% final FAC and 5.1% integrated FAC while cutting effort-plus-contact cost 20.5% against task-only PPO. FAC tracks independently computed delivered-torque authority at ρ = 0.847 across 68,921 body states, and a thermal law identified from 69 measured <abbr title="PMSM: permanent-magnet synchronous motor; the thermal law is fitted to 69 measured motor sessions.">PMSM</abbr> sessions (184.8 h) rolls out with median R² = 0.931 on eight held-out sessions. (Source: <a href="https://arxiv.org/abs/2612.17733">arXiv 2612.17733</a>, Dec 14.)

### 2. Benchmark accuracy is not a deployment gate for on-robot perception

Open-vocabulary detectors are sold on recall, but the question for a mobile robot is whether the perception-navigation loop closes on embedded silicon. Basit et al. (Dec 14) build **SCOUT**, a three-gate deploy-or-reject protocol: benchmark accuracy, embedded runtime and resource feasibility, and closed-loop behaviour measured by detector rate, latency tails, and the <abbr title="Perception gap: distance the robot travels between semantic perception updates.">perception gap</abbr>. On an AgileX LIMO stack with Jetson Orin Nano profiling and 40 real-robot trials, OWLv2/OWL-style FP32 and 10-layer FP16 variants run at 0.32-0.39 Hz, producing 0.52-0.63 m gaps at 0.2 m/s. YOLO-World-S FP16 reaches 6.67 Hz with 136.9 ms <abbr title="p95 latency: the latency exceeded by 5% of inferences.">p95 latency</abbr> and a 3.0 cm gap, the only configuration clearing the paper's 5 Hz/200 ms robot-derived gate. Clearing it does not mean clean navigation: residual failures are collisions, immobilizations and timeouts, not semantic false goals. (Source: <a href="https://arxiv.org/abs/2612.18078">arXiv 2612.18078</a>, Dec 14.)

### 3. Data-centre flexibility as an inventory with an expiry date

Unfinished compute is a service obligation, not stored charge, so treating queues as virtual batteries overstates what a data centre can sell. Li et al. (Dec 11) recast migratable load as a networked inventory under cumulative admission-completion constraints, with dynamic <abbr title="PUE: power usage effectiveness, total facility power divided by IT power; dynamic means it varies with load and weather.">PUE</abbr>, migration friction, and co-optimized regional dispatch. Across 100 controlled realizations, joint spatiotemporal scheduling cuts grid operating cost 7.00% (bootstrap 95% interval 6.94-7.05%), emissions 6.09%, and <abbr title="Curtailment: renewable output deliberately spilled when supply exceeds demand or network limits.">curtailment</abbr> 53.0%. The accreditation results matter more than the headline: at 90% empirical coverage, ex-ante upward capacity falls from 14.69 MW at 1 h to 4.53 MW at 24 h, and firm downward capacity is zero. Selecting events after observing the response inflates apparent 1-h capacity by 32.56 MW upward and 203.77 MW downward; a scalar-queue commitment overstates controlled 12-h capacity by 6.65 MW with 13.6% undeliverable energy; a state-of-charge abstraction drifts 6.53% in mean absolute energy. A trace-informed replay using Alibaba workloads and <abbr title="RTS-GMLC: a standard test grid with time-series load and renewable profiles.">RTS-GMLC</abbr> profiles over 52 windows improves the operating objective only 0.85% and curtailment 19.0%, with the facility-energy interval crossing zero. (Source: <a href="https://arxiv.org/abs/2612.15567">arXiv 2612.15567</a>, Dec 11.)

### 4. The inertia floor under data-centre cooling

Mission-critical cooling depends on uninterrupted supply, so falling system inertia is a thermal risk, not only an electrical one. Arega, Thornburg and Ogbogu (Dec 7, IEEE IAS 2026) couple an inertia-dependent grid model to an actively managed facility in one MATLAB/Simulink framework: grid frequency dynamics drive facility backup logic and first-order cooling thermal dynamics. With installed capacity held fixed while renewables displace synchronous plant, and 50 Monte Carlo realizations at each of nine penetration levels over 300 s, thermal failure — breaching the ASHRAE Class A2 40°C limit used in the paper — never occurs at or below 50%, reaches 30% probability at 55% and 58% at 60%, and saturates near certainty beyond 70%. A three-stage backup (10 MW/100 kWh battery bridge, 20 MW standby generator, grid) survives individual disturbances but cannot dissipate accumulated heat between repeated low-inertia events. (Source: <a href="https://arxiv.org/abs/2612.10376">arXiv 2612.10376</a>, Dec 7.)

### 5. Predictive cooling for a 5.11 MWh liquid-cooled battery

Cooling is a large, controllable share of a battery system's own consumption, and threshold control reacts late. Li, Wang and Wang (Dec 11) fit a data-driven model of the liquid cooling unit's capacity and power across operating states, ambient conditions and set-points, then let a supervisory controller use the EMS dispatch plan to anticipate heat generation and choose cooling modes and temperature set-points while accounting for state of health. On a 5.11 MWh liquid-cooled system the framework delivers up to 25% cooling-energy reduction and a 3°C lower battery temperature than threshold-based control. (Source: <a href="https://arxiv.org/abs/2612.15558">arXiv 2612.15558</a>, Dec 11.)

## Bottom line

This week's strongest results all price a physical budget instead of assuming one: robot policies that forecast their own thermal and energy degradation, perception stacks judged by on-robot rate rather than benchmark recall, flexibility credited by direction, duration and recovery, and cooling sized against the inertia it will actually see.

## Also noted

- **Lento 1.0** (<a href="https://arxiv.org/abs/2612.18627">arXiv 2612.18627</a>, Dec 14): open-weight 27B robot-use agent with a minimal-complete interface; 0.89 s network-excluded end-to-end latency, over 10x faster than a proprietary baseline.
- **Man in the Middle of the Robot** (<a href="https://arxiv.org/abs/2612.17963">arXiv 2612.17963</a>, Dec 14): action-in-transit attacks against chunked remote VLA inference.
- **EV-edge LLM fine-tuning** (<a href="https://arxiv.org/abs/2612.17394">arXiv 2612.17394</a>, Dec 11): energy management that splits fine-tuning between vehicles and edge servers.
- **Carbon-aware load shifting** (<a href="https://arxiv.org/abs/2612.15746">arXiv 2612.15746</a>, Dec 11): validity-constrained shifting across multiple buses.

## Glossary

- **FAC:** Future Action Capacity, a normalized scalar proxy for a robot's remaining physical capability.
- **Perception gap:** the distance a robot travels between semantic perception updates.
- **PUE:** power usage effectiveness; dynamic PUE varies with IT load and weather.
- **RTS-GMLC:** a standard test grid with time-series load and renewable profiles.
- **Curtailment:** renewable generation spilled when supply exceeds demand or network limits.
- **LCU / SOH:** liquid cooling unit; state of health of the battery.
