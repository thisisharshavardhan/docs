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
| [Async + WebSocket + JSON (2026)](./async-ws-json-2026-brief.md) | tokio + tokio-tungstenite + serde_json + bytemuck for the hot path | Backs the async/WS section of [`../architecture/pc-tech-stack.md`](../architecture/pc-tech-stack.md) |
| [Windows distribution (2026)](./windows-distribution-2026-brief.md) | WiX 4, Azure Artifact Signing, self_update, trayicon, sysinfo, cross-compile pipeline | Backs the distribution section of [`../architecture/pc-tech-stack.md`](../architecture/pc-tech-stack.md) |
| [Testing, observability, CI/CD (2026)](./testing-obs-ci-2026-brief.md) | cargo-nextest, proptest, mockall, wiremock, tracing, metrics, PostHog, 4 GitHub Actions workflows | Backs the testing + CI section of [`../architecture/pc-tech-stack.md`](../architecture/pc-tech-stack.md) |
| [Virtual gamepad deep-dive (2026)](./virtual-gamepad-2026-brief.md) | ViGEmBus is dead (LizardByte archived 2025). HIDMaestro (UMDF2 user-mode) is the new recommendation. Saves $700/yr + signing complexity. | Backs [`../decisions/0011-hidmaestro-virtual-gamepad.md`](../decisions/0011-hidmaestro-virtual-gamepad.md) |
| [HIDMaestro deep-dive (2026)](./hidmaestro-deep-dive-2026.md) | **Canonical reference.** 12,500+ words covering project facts, architecture, API surface, all 228 profiles, installation, performance, limitations, 15 use cases, integration patterns (C# / Rust / Python / C++), comparisons, security, community, roadmap. | Backs the implementation in [`../architecture/pc-tech-stack.md`](../architecture/pc-tech-stack.md) and the binding work in [`../architecture/pc-relay-build-plan.md`](../architecture/pc-relay-build-plan.md) |

## How to read these

These briefs are **append-only** — they capture what we learned at a point in time, with sources. We do not edit conclusions in place when decisions change; instead, we record the decision in [`../decisions/`](../decisions/) and link forward.

If a brief's recommendation has been superseded, that is noted in the relevant decision record, not in the brief itself.
