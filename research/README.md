---
title: Research Index
status: active
last-updated: 2026-08-01
---

# Research

Four research streams back the technology decisions. Each is a standalone brief.

| Brief | What it covers | Why it matters |
| --- | --- | --- |
| [Competitive landscape](./competitive-landscape.md) | Phone-as-gamepad apps, sim dashboards, tuning apps, and where the gap is | Validates that the four-bundle wedge is genuinely unoccupied |
| [Virtual gamepad tech](./virtual-gamepad-tech.md) | ViGEmBus on Windows from Rust, driver signing, latency | Locks the PC-side input injection approach + flags the EV-cert cost |
| [Mobile framework](./mobile-framework.md) | React Native vs Flutter for a real-time controller UI | Picks the phone app's framework |
| [Telemetry specs](./telemetry-specs.md) | Public telemetry APIs across the major racing sims, plus the recommended abstraction | Defines the telemetry layer shape so adding sims is cheap |
| [Pricing and revenue](./pricing-and-revenue.md) | Pricing benchmarks across sim racing tools, controller remappers, and premium tools; 13 smart revenue streams; 17 anti-patterns + the 5-bullet monetization code | Backs the [`../vision/business-model.md`](../vision/business-model.md) synthesis and recommendations |

## How to read these

These briefs are **append-only** — they capture what we learned at a point in time, with sources. We do not edit conclusions in place when decisions change; instead, we record the decision in [`../decisions/`](../decisions/) and link forward.

If a brief's recommendation has been superseded, that is noted in the relevant decision record, not in the brief itself.
