---
title: Scope (v1 / v2 / Future)
status: active
last-updated: 2026-08-01
---

# Scope

The product is staged in three releases. The scope below is the **current** thinking, subject to revision as the plan is refined.

```mermaid
graph LR
  V1["<b>v1 - Ship the wedge</b><br/>Forza Horizon 5 + Motorsport<br/>Pre-built layouts + tweak UI<br/>Telemetry HUD (display only)<br/>Local-pair-only auth<br/>No haptics, no editor"]
  V2["<b>v2 - The whole bundle</b><br/>Haptics (Core Haptics + VibratorManager)<br/>Full layout editor<br/>More sims (ACC, AC, iRacing, F1, ETS2)<br/>Community layout sharing<br/>Subscription tier"]
  F["<b>Future</b><br/>Layout marketplace (paid)<br/>Tablet-optimized layouts<br/>AI-assisted layout suggestions<br/>Console support<br/>Physical accessory (mount + haptic puck)"]

  V1 ==>|"after v1 ships<br/>+ gets traction"| V2
  V2 ==>|"based on demand<br/>+ traction"| F

  classDef v1Box fill:#dcfce7,stroke:#15803d,color:#000
  classDef v2Box fill:#dbeafe,stroke:#1d4ed8,color:#000
  classDef futureBox fill:#fef9c3,stroke:#a16207,color:#000
  class V1 v1Box
  class V2 v2Box
  class F futureBox
```

## v1 — Ship the wedge

The version that proves the bundle works and gives us our first paying users.

### In scope

- **Phone app (Flutter) for iOS + Android**
  - On-screen rotating steering wheel with touch input, spring-back
  - Brake and gas pedals with pressure curves
  - Gear paddles (up / down)
  - Handbrake, pause, view/helmet buttons
  - Live HUD: speed, RPM (bar), gear, time
  - Layout selector — pick from pre-built Forza layouts
  - **Tweak UI** — sensitivity, deadzone, pedal curve, invert — for the pre-built layouts
  - QR-pairing with the PC
  - **Platform note**: iOS is best-effort — the Flutter developer has occasional Mac access only. If iOS slips, v1 launches Android-only and iOS follows in v2. See [`../architecture/development-workflow.md`](../architecture/development-workflow.md) for the team-and-platform story.
- **PC relay (Rust, Windows)**
  - HIDMaestro virtual Xbox 360 controller (user-mode; no kernel driver, no EV cert needed)
  - Local WebSocket server for the phone
  - Pairing via QR with short-lived token
  - Reads Forza UDP Data Out (port 5300) at 60Hz, forwards to phone
  - Forwards phone input events to the virtual gamepad
- **Backend (minimal)**
  - Account creation / login (email + Google + Apple)
  - Layout metadata store (so "my layouts" follows the user across devices)
  - Telemetry for product analytics
- **Driver signing** — not needed. HIDMaestro is user-mode and self-signed into Root + TrustedPublisher during install. The EXE is signed with Azure Artifact Signing ($9.99/mo).
- **Forza Horizon 5 + Forza Motorsport** as the only supported games at launch

### Explicitly out of scope (v1)

- Haptics / vibration output
- Full layout editor (drag/drop/resize/rotate/snap)
- Sim games other than Forza
- Layout marketplace / community upload
- Paid layouts / subscriptions (the business model)
- Tablet / desktop companion
- Mac, Linux, Steam Deck native

### What "done" means for v1

- A sim racer can install the PC relay, scan a QR, and be driving Forza with a real-feeling wheel + live RPM/gear on their phone, in under 5 minutes from download.
- Latency: phone-to-game input under 20ms median on a typical home Wi-Fi.
- Telemetry HUD updates at 60Hz without dropped frames.
- Zero firewall/network-config friction for the user.
- The PC relay uses under 50MB RAM at idle and under 1% CPU when not in a session.

## v2 — The whole bundle

Build out the parts of the wedge we deferred.

### In scope

- **Haptics** — Core Haptics on iOS, VibratorManager on Android. RPM redline, gear shift, collision, rumble strips. Custom waveforms on iOS.
- **Full layout editor** on mobile. Drag, drop, resize, rotate, snap to grid, per-control Xbox mapping, custom visuals.
- **More sim games** — Assetto Corsa, Assetto Corsa Competizione, iRacing, F1 series, Project Cars, ETS2/ATS. Each is a new `TelemetrySource` driver; the phone/PC side doesn't change.
- **Community layout sharing** — upload, browse, search, rate. (Still free; paid tier comes later.)
- **Subscription tier** — likely "Pro" gating the editor + community features.
- **Cloud sync** of layouts, calibration, and per-game settings across devices.

## Future — Beyond v2

- **Layout marketplace** with paid layouts from creators. Revenue share.
- **Streaming-friendly mode** — overlay-style layouts that work when the phone is mounted to a wheel base.
- **Tablet-optimized layouts** (iPad / Android tablets as dashboards).
- **Console support** — Xbox Series / PS5 (much harder; subject to platform policies).
- **Physical accessory** — a phone mount that snaps onto a wheel base, plus an optional add-on haptic puck. Hardware product; very different business.
- **AI-assisted layout suggestions** — "give me a safe beginner Forza layout" / "match my real MX-5's wheel feel."

## Why this staging

- v1 is the *minimum* that proves the four-bundle wedge is real and lets us get to a paying user.
- v2 closes the loop on the things users will ask for within weeks of v1 (haptics, editor, more games).
- Future items are bets that depend on v1/v2 traction before they make sense as investments.
