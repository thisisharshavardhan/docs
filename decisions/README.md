---
title: Decisions Log
status: active
last-updated: 2026-08-01
---

# Decisions Log

Numbered decision records (ADR-style). Each captures one locked decision, the alternatives considered, and the reasoning. Append-only — once a decision is recorded, we don't rewrite it. If a decision is reversed, a new decision supersedes it.

| # | Decision | Status |
| --- | --- | --- |
| [0001](./0001-rust-for-pc.md) | Rust for the PC relay | **Accepted** |
| [0002](./0002-flutter-for-mobile.md) | Flutter for the phone app | **Accepted** |
| [0003](./0003-vigembus-virtual-gamepad.md) | ViGEmBus (LizardByte fork) as the virtual gamepad, via `vigem-rust` — **superseded by 0011** (HIDMaestro) | **Superseded** |
| [0004](./0004-telemetry-abstraction.md) | Trait-based `TelemetrySource` abstraction with normalized `TelemetryFrame` | **Accepted** |
| [0005](./0005-telemetry-ui-in-v1.md) | Telemetry on the wheel UI is in scope for v1 (display only, no haptics) | **Accepted** |
| [0006](./0006-layout-editor-deferred-to-v2.md) | Full layout editor is v2; v1 ships pre-built layouts + tweak UI | **Accepted** |
| [0007](./0007-auth-local-pair-only.md) | v1 ships with local-pair-only auth — login is for cloud features, not for play | **Accepted** |
| [0008](./0008-pricing-model.md) | Pricing model (A vs B vs C) — three structures documented; pick is deferred | **Deferred** |
| [0009](./0009-forza-version-target.md) | v1 supports Forza Horizon 5 + Forza Motorsport (2023) on current + n-1 builds; no FM7 / FH4 / cloud / console | **Accepted** |
| [0010](./0010-input-architecture.md) | Phone does the layout math and sends final `GamepadState`; PC just submits to the virtual gamepad | **Accepted** |
| [0011](./0011-hidmaestro-virtual-gamepad.md) | HIDMaestro (UMDF2 user-mode) replaces ViGEmBus; saves $700/yr EV cert + signing complexity | **Accepted** |

## Format

Each record follows the standard ADR shape:

- **Status** — Accepted / Superseded / Deprecated
- **Context** — the situation that forced the decision
- **Decision** — what we chose
- **Alternatives considered** — what else we looked at, and why not
- **Consequences** — the good, the bad, and the things this commits us to
- **Related** — links to research, other decisions, and the docs this decision informs

## What is **not** a decision record

Open questions, vague preferences, and "we'll figure it out when we get there" items live in [`../open-questions.md`](../open-questions.md). When an open question closes, it gets promoted to a decision record here.
