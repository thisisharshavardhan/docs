---
title: "0004 — Trait-Based TelemetrySource Abstraction"
status: accepted
last-updated: 2026-08-01
---

# 0004 — Trait-Based `TelemetrySource` Abstraction

## Status

Accepted.

## Context

Forza (Horizon 5 / Motorsport) is the v1 driver. But the user has stated the architecture must support all racing / sim games. Each game exposes telemetry differently — some over UDP, some over Windows shared memory, some require in-game plugins. The phone app and the rest of the PC relay must not be coupled to any one game's transport or schema.

## Decision

**Define a Rust `TelemetrySource` trait and a normalized `TelemetryFrame` struct. Each supported game is a new implementation of that trait. The phone app and the rest of the relay see only `TelemetryFrame`.**

```rust
trait TelemetrySource: Send {
    fn identity(&self) -> GameId;
    async fn start(&mut self) -> Result<()>;
    async fn next(&mut self) -> Result<TelemetryFrame>;
    async fn stop(&mut self);
}
```

```mermaid
classDiagram
  class TelemetrySource {
    <<trait>>
    +GameId identity()
    +Result start()
    +Result~TelemetryFrame~ next()
    +Result stop()
  }

  class TelemetryFrame {
    +Instant timestamp
    +SessionState session
    +VehicleState vehicle
    +GForceState gforces
    +WheelState wheels[4]
    +FuelState fuel
    +TimingState timing
    +Option~Vec~OpponentState~~ opponents
    +HashMap~String,Value~ extensions
  }

  class ForzaSource {
    -UdpSocket socket
    -SledParser parser
    +start()
    +next()
    +stop()
  }

  class AssettoCorsaSource {
    -MappingHandle physics
    -MappingHandle graphics
    +start()
    +next()
    +stop()
  }

  TelemetrySource <|.. ForzaSource : implements
  TelemetrySource <|.. AssettoCorsaSource : implements
  ForzaSource ..> TelemetryFrame : produces
  AssettoCorsaSource ..> TelemetryFrame : produces
```

- UDP sources (Forza, F1, Project Cars, BeamNG OutGauge) use Tokio sockets.
- Shared-memory sources (AC, ACC, iRacing, ETS2, ATS, RaceRoom) poll on a fixed cadence with change detection.
- Lua-based sources (BeamNG rich path) wrap the in-game API in a process.
- All sources normalize to the same `TelemetryFrame` and surface a `validity` bitset so missing fields stay missing.

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Hard-code Forza in the relay** | Out. The user has stated the architecture must support all sims from day one. Hard-coding Forza forces a rewrite for every new game. |
| **Copy SimHub's plugin model** | SimHub's model is plugin-based in C#. We can borrow the conceptual pattern (per-game plugin, common property store) but the implementation is Rust-native here. |
| **Adopt `simetry` directly** | Tempting — there's a Rust crate that already does multi-sim abstraction. But it doesn't cover all our target games, the abstractions don't quite match our needs, and forking an early-stage crate is its own commitment. **Use it as a reference, not a dependency.** |
| **JSON over WebSocket for telemetry** | Out. Binary, length-prefixed frames are smaller, faster to parse, and easier to version. |

## Consequences

**Good**

- Adding a new sim is writing a `TelemetrySource` impl + a default layout set. The phone app, the protocol, the backend — none of it changes.
- The validity bitset + `Option<T>` keeps "this game doesn't have tire temps" honest. The phone UI can hide elements that aren't available, instead of inventing zeros.
- Normalized units at the boundary. The phone UI gets km/h or mph, not "depends on the game's region."
- Sequence numbers on UDP frames let the relay surface packet loss in the connection UI.

**Bad / commitments**

- The trait is a commitment: every new game must fit it. If a future game exposes a value with no clean normalized slot, we either extend the trait or store it in `extensions`. Extensions are fine, but the trait shape will drift. Budget time for refactors as the catalog of games grows.
- Shared-memory polling is a small, ongoing CPU cost. On the order of <1% per source. Acceptable.
- Forza is the first driver. It will set the precedent for how clean the abstraction ends up being. The first 2 weeks of Forza work should include a deliberate review of the trait shape.

**Operational**

- Telemetry drivers are independently testable. The relay's CI should mock a `TelemetrySource` for end-to-end tests.
- The "capability" mask is per-driver. The phone app should query the mask on connect and adapt the layout (e.g. hide a "tire temp" widget if the current game doesn't report it).

## Related

- [`../research/telemetry-specs.md`](../research/telemetry-specs.md) — per-game details
- [`../architecture/components.md`](../architecture/components.md)
- [0005 — Telemetry UI in v1](./0005-telemetry-ui-in-v1.md)
