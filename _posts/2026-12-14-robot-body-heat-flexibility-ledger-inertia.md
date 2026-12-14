---
title: "2026-12-14: Robots budget their own heat; an audited ledger for flexibility; the inertia floor under cooling"
description: "BodyFutures makes robot policies forecast their own motor heat and energy loss before acting; SCOUT fails benchmark-accurate detectors on a 5 Hz on-robot gate; workload-inventory modelling cuts firm data-centre capacity from 14.69 MW at 1 h to 4.53 MW at 24 h; a coupled grid-cooling simulation puts first thermal failures at 55-60% renewable penetration; EMS-aware predictive cooling trims a 5.11 MWh BESS by 25%."
date: 2026-12-14 08:30:00 +0800
categories: [AI Infrastructure, Daily Brief]
tags: [robot-computing, thermal, energy, digital-twin, data-center, cooling, flexibility, grid, bess, academia]
---

## At a glance

- **Robot compute (A):** <a href="https://arxiv.org/abs/2612.17733">BodyFutures</a> makes robot policies forecast how their own motor heat and energy drain shrink future capability, lifting reward 11.5%; <a href="https://arxiv.org/abs/2612.18078">SCOUT</a> fails benchmark-accurate detectors on a 5 Hz on-robot gate.
- **Infrastructure twins (B):** <a href="https://arxiv.org/abs/2612.15567">Li et al.</a> price flexibility as an inventory whose firm upward capacity falls from 14.69 MW at 1 h to 4.53 MW at 24 h; <a href="https://arxiv.org/abs/2612.10376">Arega et al.</a> place first cooling failures at 55-60% renewable penetration.
- **Power and thermal (C):** <a href="https://arxiv.org/abs/2612.15558">Li et al.</a> cut cooling energy by up to 25% on a 5.11 MWh liquid-cooled battery.

## Key developments

### 1. A policy that forecasts what its own heat will cost

Sustained effort heats motors, drains batteries and reduces the torque a command delivers, yet most learned dynamics models treat the robot body as fixed. Malladi, Gupta and Rahman (Dec 14) define **predictive interoception** — action-conditioned prediction of future internal state and capability, scored by <abbr title="FAC: Future Action Capacity, a normalized scalar proxy for remaining physical capability.">FAC</abbr> — and add its predicted cost to the policy objective. On FeverAnt (5 seeds, 50 episodes each), PPO with predictive preservation gains 11.5% reward, 9.8% final FAC and 5.1% integrated FAC while cutting effort-plus-contact cost 20.5%. FAC tracks delivered-torque authority at ρ = 0.847 across 68,921 body states, and a thermal law fitted to 69 measured <abbr title="PMSM: permanent-magnet synchronous motor.">PMSM</abbr> sessions (184.8 h) reaches median R² 0.931 on eight held-out sessions. (Source: <a href="https://arxiv.org/abs/2612.17733">arXiv 2612.17733</a>, Dec 14.)

### 2. Benchmark accuracy is not a deployment gate for on-robot perception

Open-vocabulary detectors are sold on recall, but a mobile robot needs the perception-navigation loop to close on embedded silicon. Basit et al. (Dec 14) build **SCOUT**, gating deployment on benchmark accuracy, embedded runtime and closed-loop behaviour: detector rate, latency tails and the <abbr title="Perception gap: distance travelled between semantic perception updates.">perception gap</abbr>. On an AgileX LIMO stack with Jetson Orin Nano profiling and 40 real-robot trials, OWLv2/OWL-style FP32 and 10-layer FP16 variants run at 0.32-0.39 Hz, producing 0.52-0.63 m gaps at 0.2 m/s; YOLO-World-S FP16 reaches 6.67 Hz with 136.9 ms <abbr title="p95 latency: the latency exceeded by 5% of inferences.">p95 latency</abbr> and a 3.0 cm gap, the only configuration clearing the paper's 5 Hz/200 ms gate. Residual failures are collisions, immobilizations and timeouts, not false goals. (Source: <a href="https://arxiv.org/abs/2612.18078">arXiv 2612.18078</a>, Dec 14.)

### 3. Data-centre flexibility as an inventory with an expiry date

Unfinished compute is a service obligation, not stored charge, so queues are not batteries. Li et al. (Dec 11) model migratable load as a networked inventory under admission-completion constraints, with dynamic <abbr title="PUE: power usage effectiveness, total facility power divided by IT power; dynamic means it varies with load and weather.">PUE</abbr>, migration friction and co-optimized dispatch. Joint spatiotemporal scheduling cuts grid operating cost 7.00% (95% interval 6.94-7.05%), emissions 6.09% and <abbr title="Curtailment: renewable output spilled when supply exceeds demand or network limits.">curtailment</abbr> 53.0% across 100 controlled realizations. Accreditation matters more: ex-ante upward capacity falls from 14.69 MW at 1 h to 4.53 MW at 24 h and firm downward capacity is zero, while selecting events after observing the response inflates apparent 1-h capacity by 32.56 MW upward and 203.77 MW downward. A scalar-queue commitment overstates 12-h capacity by 6.65 MW with 13.6% undeliverable energy; state-of-charge abstraction drifts 6.53%. An Alibaba plus RTS-GMLC replay over 52 windows improves cost only 0.85% and curtailment 19.0%. (Source: <a href="https://arxiv.org/abs/2612.15567">arXiv 2612.15567</a>, Dec 11.)

### 4. The inertia floor under data-centre cooling

Mission-critical cooling depends on uninterrupted supply, so falling inertia is a thermal risk, not only an electrical one. Arega, Thornburg and Ogbogu (Dec 7, IEEE IAS 2026) couple inertia-dependent grid dynamics to facility backup logic and first-order cooling thermal dynamics in one Simulink framework. With capacity fixed while renewables displace synchronous plant, and 50 Monte Carlo draws at each of nine penetration levels, thermal failure at the paper's 40°C Class A2 limit never occurs at or below 50%, reaches 30% probability at 55% and 58% at 60%, and is near certain beyond 70%. A 10 MW/100 kWh battery bridge plus a 20 MW generator survives single events but cannot dissipate heat across repeated low-inertia events. (Source: <a href="https://arxiv.org/abs/2612.10376">arXiv 2612.10376</a>, Dec 7.)

### 5. Predictive cooling for a 5.11 MWh liquid-cooled battery

Cooling is a large, controllable share of a battery system's own consumption. Li, Wang and Wang (Dec 11) fit a data-driven liquid-cooling-unit model across states, ambient conditions and set-points, then let a supervisor use the EMS dispatch plan to anticipate heat and pick modes and set-points under state of health. On a 5.11 MWh liquid-cooled system: up to 25% cooling-energy reduction and 3°C lower battery temperature than threshold control. (Source: <a href="https://arxiv.org/abs/2612.15558">arXiv 2612.15558</a>, Dec 11.)

## Bottom line

This week's strongest results price a physical budget rather than assume one: robot policies that forecast their own thermal and energy degradation, perception judged by on-robot rate, flexibility credited by direction and duration, cooling sized for the inertia it will see.

## Also noted

- **Lento 1.0** (<a href="https://arxiv.org/abs/2612.18627">arXiv 2612.18627</a>, Dec 14): open-weight 27B robot-use agent with 0.89 s network-excluded latency.
- **Man in the Middle of the Robot** (<a href="https://arxiv.org/abs/2612.17963">arXiv 2612.17963</a>, Dec 14): action-in-transit attacks on chunked remote VLA inference.
- **EV-edge LLM fine-tuning** (<a href="https://arxiv.org/abs/2612.17394">arXiv 2612.17394</a>, Dec 11): energy management splitting fine-tuning between vehicles and edge servers.
- **Carbon-aware load shifting** (<a href="https://arxiv.org/abs/2612.15746">arXiv 2612.15746</a>, Dec 11): validity-constrained shifting across multiple buses.

## Glossary

- **FAC:** Future Action Capacity, a normalized scalar proxy for remaining physical capability.
- **Perception gap:** distance a robot travels between semantic perception updates.
- **PUE:** power usage effectiveness; dynamic PUE varies with IT load and weather.
- **Curtailment:** renewable generation spilled when supply exceeds demand or network limits.
