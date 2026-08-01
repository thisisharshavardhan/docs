---
title: "0005 — Telemetry on the Wheel UI is In Scope for v1"
status: accepted
last-updated: 2026-08-01
---

# 0005 — Telemetry on the Wheel UI is In Scope for v1

## Status

Accepted.

## Context

The "wow" moments in sim racing are the moments where the UI *reacts* to the game — RPM bar climbing toward redline, gear number flipping, speed reading updating in real time. The user has stated haptics (vibration output) are explicitly **out of v1 scope**. The question is whether the *display* side of telemetry is also v2, or whether it ships in v1.

## Decision

**v1 ships telemetry on the phone's controller UI as a read-only display. No vibration, no audio cues — just the live data shown on the wheel and the HUD.**

Specifically in v1:

- **Live RPM bar** on the wheel (gradient, redline pulse).
- **Gear indicator** (current gear, large and obvious).
- **Speed readout.**
- **Lap timer** (current lap, last lap, best lap if the game reports it).
- **Tire temperatures** as a small 4-corner widget (only if the game reports them).

These render at the game-side telemetry rate (60Hz for Forza) using the normalized `TelemetryFrame` from [0004](./0004-telemetry-abstraction.md).

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Defer all telemetry UI to v2** | Out. The telemetry overlay is one of our four differentiators. Shipping without it is shipping a wheel-only product into a market where the wedge *is* the bundle. |
| **Ship telemetry + haptics in v1** | Out per the user's call. Haptics is a separate subsystem and deserves its own v2 design pass. |
| **Ship telemetry but lock it behind a paid tier in v1** | Out. We have not yet decided the business model. Don't pre-commit to paywalls we haven't designed. |

## Consequences

**Good**

- The v1 phone UI is meaningfully different from Monect, Mobile Gamepad, and the streaming overlays. We have a story to tell on day one.
- Telemetry display is read-only. It exercises the same plumbing as haptics will in v2 (the `TelemetryFrame` stream), so the v2 work is incremental.
- The capability mask from [0004](./0004-telemetry-abstraction.md) lets us gracefully hide widgets a game doesn't support. The phone UI is honest about what's available.

**Bad / commitments**

- The phone UI now has to be designed to *show* data, not just capture input. That's more design work and more rendering performance budget.
- We are committing to keeping the `TelemetryFrame` shape stable from v1. Changing field semantics post-launch is a breaking change for any third-party layouts.
- Telemetry adds bytes to the WebSocket traffic. At 60Hz, the binary frame is small (sub-200 bytes) but it is in addition to the input stream. Total bandwidth is still well under what a single WebSocket on home Wi-Fi can handle. No concern.

**Operational**

- Need design assets for the RPM bar gradient, the gear indicator, the tire-temp widget. None of these are custom-engineered UI; they are stock patterns. But they need to look good.
- Need to decide the default position / size of these widgets on the default Forza layout. This is part of the layout design, not the system design.

## Related

- [0004 — Telemetry abstraction](./0004-telemetry-abstraction.md)
- [`../research/telemetry-specs.md`](../research/telemetry-specs.md)
- [`../vision/scope.md`](../vision/scope.md)
