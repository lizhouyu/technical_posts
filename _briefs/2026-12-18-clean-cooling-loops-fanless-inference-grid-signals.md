---
date: 2026-12-18
title: "Clean cooling loops, fanless inference, and a grid signal for AI jobs"
url: https://lizhouyu.github.io/technical_posts/posts/clean-cooling-loops-fanless-inference-grid-signals/
tags: [liquid-cooling, thermal-management, out-of-band-management, edge-ai, flexibility, industry]
key_points:
  - "Schneider Electric recommends circuit-specific fluid sampling for liquid-cooling acceptance."
  - "Karman announced financing and a factory plan for a 10 MW CO₂ cooling unit; first deliveries are targeted for summer 2027."
  - "CoolFill reduced median and mean post-tool time to first token by 19.2% and 7.9% in a fanless M4 replay."
  - "OCP's draft neocloud Redfish profile distinguishes chassis and accelerator telemetry and tests whether accelerator data is reachable."
  - "Voltalis tested grid-to-job dispatch on simulated GPUs, not at a facility meter."
---

## At a glance

- For liquid-cooled racks, a clear return sample does not prove every branch is clean. A separate 10 MW cooling design is headed toward first deliveries in 2027.
- On a fanless laptop, leaving some idle time just before a tool returns can speed up the next model response.
- An OCP draft tests which power and thermal signals are available outside the host. Voltalis demonstrated grid-to-job dispatch in simulation.

## Key developments

### 1. Liquid-cooling acceptance needs samples from individual branches · Industry

A system can look clean at its common return while an individual branch still traps debris. [Schneider Electric's field guide](https://www.se.com/eg/en/download/document/SPD_WP224_EN/) (November 30; [December 11 engineering write-up](https://blog.se.com/datacenter/2026/12/11/liquid-cooling-reliability-starts-with-contamination-prevention/)) distinguishes the <abbr title="Technology cooling system: the coolant circuit between the distribution unit and the IT hardware.">TCS</abbr> from the facility water loop. The same construction debris that passes through a large pipe can lodge in the narrow channels of a chip cold plate, raising flow resistance and impairing heat transfer.

The guide calls for specifying acceptance criteria and sampling locations before construction, sealing factory-cleaned pipe sections for transport, and checking representative samples and filters by flushing circuit. After the final fill, document pressure, flow, and coolant chemistry as the baseline for operations. This is field-derived commissioning guidance, not a controlled comparison of server failure rates. The practical handoff is a record tied to each circuit, not a single sign-off that the return water looked clear.

### 2. Karman puts a 10 MW CO₂ cooling unit on a manufacturing schedule · Industry

[Karman Industries' December 11 announcement](https://www.globenewswire.com/news-release/2026/12/11/3419919/0/en/karman-industries-raises-320-million-to-build-modern-thermal-and-power-infrastructure-with-over-3gw-of-data-center-orders.html) pairs a USD 320 million financing round with a factory designed to produce 2 GW of rated cooling capacity per year. The company's factory-built unit uses <abbr title="Carbon dioxide above its critical temperature and pressure, used here as the cooling system's working fluid.">supercritical CO₂</abbr> and is rated to remove 10 MW of heat. The factory figure is planned output, not deployed capacity.

The vendor says its unit uses at least 10% less electricity and occupies 80% less mechanical footprint than conventional chillers, without consuming water at the unit. The dated release targets summer 2027 for first customer deliveries, later than the 2026 schedule still shown on the [product page](https://karmanindustries.com/technology-data-center). Treat those claims as design comparisons until there are site measurements across outdoor temperatures and load levels. Also keep the boundaries straight: water use at one cooling unit is not the site's total water use, and 10 MW of heat removal is not 10 MW of electrical draw.

### 3. A fanless laptop needs cooling time just before the tool returns · Research

[Tan et al., CoolFill (December 17 preprint, sections II–IV)](https://arxiv.org/html/2612.28004v1) replayed coding-agent workloads on a fanless M4 MacBook Air running a 4-bit Qwen2.5-7B model. Filling every tool wait with background inference increased mean <abbr title="Time to first token after an external tool returns: how long the user waits before generation resumes.">post-tool TTFT</abbr> by 41.5% in one trace. About 72% of the penalty came after the GPU had already returned to foreground work; clock measurements show why simply handing off the GPU did not erase accumulated heat.

CoolFill runs background requests early in a wait and idles the GPU near the predicted return. In a separate held-out replay it lowered median and mean post-tool TTFT by 19.2% and 7.9% against continuous backfill, retaining 91.5% of that baseline's background-latency improvement. This is evidence for one fanless device and replay setup, not a universal idle interval or an energy-savings result.

### 4. A GPU fleet needs to know when its telemetry disappears · Industry

The Open Compute Project (OCP) neocloud group discussed its [management profile and validator on December 14](https://www.youtube.com/watch?v=6cw24oStlqI). The [draft <abbr title="Redfish: a standard interface for remotely reading and managing hardware.">Redfish</abbr> profile](https://github.com/opencomputeproject/neocloud-redfish) is a testable proposal for reading hardware health without access to a tenant's operating system. It separates the server's <abbr title="Baseboard management controller: a service processor that monitors and manages hardware independently of the host operating system.">BMC</abbr> from the accelerator management controller, because a working server interface does not guarantee that the GPU tray is visible.

The [supporting September study](https://github.com/opencomputeproject/neocloud-redfish/blob/draft/v0.6.0/docs/gap-analysis.md) draws on 153 BMCs across two production sites. It reports that the fleet could see chassis and GPU-tray power separately, alongside chassis temperature and fans, but the sampled platforms differed in what they exposed for accelerator health. On one tested system, temperature and power readings were available without detailed accelerator reliability metrics. The report also describes two accelerator trays that became detached from the management view; one went undetected for nine days.

The procurement implication is concrete: ask vendors to demonstrate which sensor and power scopes their exact firmware exposes, and check whether missing accelerator telemetry creates an alarm rather than a falsely healthy dashboard. The work is still a draft. It profiles read-only hardware health; it does not establish that an operator can set power caps or change cooling controls across vendors.

### 5. Voltalis gets a grid signal as far as simulated GPU jobs · Industry

[Voltalis' release, dated December 15 and posted December 16](https://group.voltalis.com/fr/type-de-contenu/communiques-de-presse/premiere-europeenne-grace-a-la-nvidia-dsx-ai-factory-platform-voltalis-connecte-les-ai-factories-pour-en-faire-des-actifs-flexibles-et-soulager-le-reseau-electrique-11548), reports a test linking its <abbr title="Virtual power plant: software that coordinates flexible loads or distributed energy resources so they can respond together.">virtual power plant</abbr> to NVIDIA's DSX control platform. The aggregator translated market and grid signals into commands that slowed or paused deferrable jobs across thousands of simulated GPUs. This tested the control path from a dispatch request to the job scheduler, not the power change at a real facility's meter.

The next measurement should pair metered power reduction and rebound with the job completion cost. Until then, the test does not establish how many megawatts can be sold as dependable flexibility, or whether a site can connect earlier.

## Bottom line

Cooling and power claims are useful only at the level at which they were verified. Ask for per-circuit records at commissioning, sustained performance on the device, and meter data before treating simulated workload control as a grid resource.

## Also noted

- [Galaxy, December 17](https://www.galaxy.com/newsroom/ercot-confirms-1-63-gw-of-base-load-power-capacity-at-galaxys-helios-data-center-campus) — says Texas grid operator ERCOT confirmed 1.63 GW of gross capacity in its Base Load category for Helios I and II; classification is not energization.

## Glossary

- [Redfish](https://www.dmtf.org/standards/redfish): a standard interface for remotely reading and managing hardware. A profile specifies the capabilities a particular class of device should expose.
