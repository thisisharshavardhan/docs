---
title: System Architecture — Overview
status: draft
last-updated: 2026-08-01
---

# System Architecture — Overview

The system has three components and one shared contract. This document is the high-level map. Detailed sub-docs are linked below.

> **Status:** This is a working sketch. Some sections (protocol, layout file format) are deliberately incomplete — they need further design work before code starts. The shape of the system is firm; the contracts between pieces are not yet locked.

## The three components

```mermaid
graph LR
  Phone["<b>Phone App</b><br/>Flutter, iOS + Android<br/>Wheel UI / Pedals / Paddles<br/>Telemetry HUD / Layout picker"]
  PC["<b>PC Relay</b><br/>Rust, Windows<br/>HIDMaestro virtual Xbox 360<br/>WS server / QR / Forza UDP / Layout executor"]
  Backend["<b>Backend</b><br/>TBD stack<br/>Auth / accounts<br/>Layout metadata store (v2: marketplace, subs)"]
  Forza["<b>Forza</b><br/>Game binary<br/>XInput consumer<br/>UDP :5300 telemetry source"]

  Phone <-->|"WS (LAN) - input + telemetry"| PC
  Phone <-->|"HTTPS - auth, layouts"| Backend
  PC <-->|"HTTPS - device auth, updates"| Backend
  PC -->|"XInput submit (via HIDMaestro)"| Forza
  PC <-->|"UDP read - Forza Data Out"| Forza

  classDef phone fill:#dbeafe,stroke:#1d4ed8,color:#000
  classDef pc fill:#dcfce7,stroke:#15803d,color:#000
  classDef backend fill:#fef9c3,stroke:#a16207,color:#000
  classDef game fill:#fee2e2,stroke:#b91c1c,color:#000
  class Phone phone
  class PC pc
  class Backend backend
  class Forza game
```

- **Phone ↔ PC** talk over a **local WebSocket** opened after QR pairing. No cloud relay in the hot path.
- **Phone ↔ Backend** and **PC ↔ Backend** talk over HTTPS for account / layout-metadata sync. The hot path of the controller never goes through the backend.
- **PC ↔ Game** is a **virtual Xbox 360 controller** plus a **game-specific telemetry listener** (Forza UDP on `127.0.0.1:5300` in v1).

## The shared contract: the layout file format

The **layout file format** is the spine of the whole system. It is the document the phone app produces, the backend stores, the PC consumes.

A layout file describes:

- The phone-side controller UI: a list of controls (wheel, pedals, paddles, buttons), their geometry (position, size, rotation, snap grid), their visual style (color, icon, label), and the Xbox input each one maps to.
- The user preferences: sensitivity, deadzones, pedal curves, invert, color theme.
- The game it is for: a `game_id` and version, so the right Forza layout doesn't accidentally get used for ACC.
- The author and visibility: who made it, whether it's public, share metadata.

If we get this right, the rest of the system is implementation. The current thinking for the format is JSON, versioned, with a Rust-side schema and a Dart-side schema that share a generated definition. **This is a TBD design item — see [`open-questions.md`](../open-questions.md).**

## Sub-documents

- [`components.md`](./components.md) — what each component owns, in detail
- [`data-flow.md`](./data-flow.md) — how data moves between components, in the three main scenarios (pairing, play, telemetry)
- [`pairing-and-auth.md`](./pairing-and-auth.md) — the pairing protocol and the auth model
- [`layout-file-format.md`](./layout-file-format.md) — the `.layout.json` schema
- [`websocket-protocol.md`](./websocket-protocol.md) — the hot-path wire format
- [`backend.md`](./backend.md) — backend tech stack (Go, Postgres, Clerk, Fly, Tigris)
- [`forza-version-target.md`](./forza-version-target.md) — which Forza builds v1 supports
- [`development-workflow.md`](./development-workflow.md) — Linux-dev / Windows-deploy workflow, VM setup, cross-compile, test matrix
- [`pc-relay-build-plan.md`](./pc-relay-build-plan.md) — the build sequence for the PC relay: workspace, traits, phases, parallel work with the Flutter teammate, dependencies, time estimate
- [`pc-tech-stack.md`](./pc-tech-stack.md) — the 2026 Rust tech stack: tokio + WebSocket, HIDMaestro virtual gamepad, Windows distribution, testing, observability, CI/CD
- [`pc-tech-design.md`](./pc-tech-design.md) — the full tech design of the PC software in one place: architecture, traits, data structures, protocol, distribution, performance

## Design principles (inform the whole system)

1. **Hot path is local.** Phone ↔ PC control never leaves the LAN. Backend is for cold-path sync only.
2. **Latency budget: <20ms one-way phone-to-game.** We measure and publish this.
3. **The PC relay is invisible.** The user never configures a firewall, a port, or an IP. The QR flow is the entire UX.
4. **Game-specific logic is a driver, not a fork.** Adding a new sim is writing a `TelemetrySource` and a default layout set. Nothing else changes.
5. **The layout file is the API.** Phone, PC, and backend agree on a schema. Everything else is an implementation detail.
6. **The PC relay is small, fast, and trustworthy.** Aims: <50MB RAM, <1% CPU when idle, signed driver, auto-update, crash-safe.
