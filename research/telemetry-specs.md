---
title: Telemetry Specs Across Major Sim Racers
status: complete
last-updated: 2026-08-01
---

# Telemetry Specs Across Major Sim Racers

A survey of the public telemetry APIs for the racing simulators we're likely to support, plus the recommended abstraction layer for our PC relay.

## Per-game breakdown

| Game | Exposed? | Transport | Default port | Officially documented? | Rich data? | Notable parsers |
| --- | --- | --- | --- | --- | --- | --- |
| **Forza Horizon 5** | Yes | UDP unicast | `127.0.0.1:5300`, 60Hz | Official feature, format community-documented | Rich (324-byte packet: speed, RPM, gear, accel, position, inputs, wheels, tires) | [forza-horizon-5-telemetry-server](https://pypi.org/project/forza-horizon-5-telemetry-server/), [ForzaDataOut](https://github.com/doddah/ForzaDataOut) |
| **Forza Motorsport (2023)** | Yes | UDP unicast | `127.0.0.1:5300` (configurable) | **Yes, official docs** | Rich (binary telemetry + dashboard data) | [go-forza-telemetry](https://pkg.go.dev/github.com/csutorasa/go-forza-telemetry), [Forza-data-tools](https://github.com/richstokes/Forza-data-tools) |
| **Assetto Corsa (2013)** | Yes | Windows shared memory (physics/graphics/static maps) | n/a | Kunos SDK + community bindings | Excellent (speed, RPM, gear, G-forces, per-wheel slip/load/pressure/temp/wear, suspension, position, lap/sector, fuel, damage) | [assettocorsa-sharedmemory](https://github.com/mdjarv/assettocorsa-sharedmemory), [AssettoCorsaSharedMemory](https://github.com/JustArchiNET/AssettoCorsaSharedMemory) |
| **Assetto Corsa Competizione** | Yes | Shared memory (broadcasting.json) | n/a | **Yes, official ACC SDK** | Excellent (similar to AC, ~20ms update) | [acc-shared-memory-reader](https://github.com/kelter-antons/acc-shared-memory-reader), [acc-telemetry](https://github.com/adamjansen/acc-telemetry) |
| **Project CARS 1** | Yes | UDP | `5606` (default) | SMS format, community-maintained | Good (speed, RPM, gear, inputs, position, lap/sector/session) | [pCARS-UDP](https://github.com/blekenbleu/pCARS-UDP) |
| **Project CARS 2** | Yes | UDP | `5606` | SMS docs + community | Richer than PCARS1 (adds tire/slip, G-forces, fuel) | Same as PCARS1 |
| **Project CARS 3** | Yes (PCARS2-compatible) | UDP | `5606` | Community-maintained | Core vehicle + session | [gist notes](https://gist.github.com/EsoticMe/39a13a55f07491e80a8dca5cefe0c1ce) |
| **F1 22–25** | Yes | UDP unicast or broadcast | `20777` | **Yes, EA/Codemasters spec per year** | Excellent (motion, session, lap, participants, car telemetry, status: speed, RPM, gear, throttle/brake, tire temp/pressure, slip, G-forces, fuel, ERS, DRS, lap/sector/position) | [f1-telemetry](https://github.com/ffbrunner/f1-telemetry), [F1 24 docs](https://docs.pyan.lol/f1-24/) |
| **BeamNG.drive** | Partial | Lua in-game app, OutGauge-style UDP `4444` | `4444` (OutGauge) | Fragmented | Basic via OutGauge; richer via Lua (suspension, wheel nodes) | [BeamNGpy](https://github.com/BeamNG/BeamNGpy) |
| **iRacing** | Yes | Windows shared memory | n/a | **Yes, official SDK** | Outstanding (everything: per-wheel, suspension, fuel, lap/sector, flags, opponents) | [iracing-telem (Rust)](https://docs.rs/iracing-telem), [IRSDKSharper (.NET)](https://www.nuget.org/packages/IRSDKSharper) |
| **ETS2 / ATS** | Yes, via SCS plugin | Shared memory (`Local\SCSTelemetry`) | n/a | **Yes, SCS SDK** | Truck speed, RPM, gear, fuel, damage, lights, navigation, position, trailer | [ets2-sdk-plugin](https://github.com/nlhans/ets2-sdk-plugin), [scs-sdk-telemetry (Rust)](https://crates.io/crates/scs-sdk-telemetry) |
| **RaceRoom** | Yes | Shared memory (`$R3E`) | n/a | Community-maintained, version-sensitive | Speed, RPM, gear, throttle/brake/clutch, lap/sector, position, fuel, temps, yaw/pitch/roll, damage | [SimRacingTelemetry](https://github.com/SeriousOldMan/SimRacingTelemetry) |
| **WRC / EA SPORTS WRC** | Partial | Community UDP | varies | Not officially documented | Usually speed/RPM/gear/inputs/G-forces/lap; tires/suspension may be absent | [EA WRC integration](https://github.com/yFoXx/EA-Sports-WRC-Telemetry-Integration) |

## Transport summary

- **UDP sources (Tokio sockets):** Forza (both), Project Cars 1/2/3, F1 series, BeamNG (OutGauge-style).
- **Shared memory sources (polled with change detection):** AC, ACC, iRacing, ETS2/ATS, RaceRoom.
- **In-game plugin / Lua:** BeamNG (richer data).

The abstraction layer must handle **both push (UDP listener) and pull (shared memory poll)** under the same interface.

## Recommended abstraction (Rust)

A single async trait per source:

```rust
trait TelemetrySource: Send {
    fn identity(&self) -> GameId;
    async fn start(&mut self) -> Result<()>;
    async fn next(&mut self) -> Result<TelemetryFrame>;
    async fn stop(&mut self);
}
```

```mermaid
graph TB
  subgraph "Per-game drivers (impl TelemetrySource)"
    F1["ForzaSource<br/>UDP :5300, 60Hz"]
    ACC["ACCSource<br/>shared memory, ~20ms"]
    AC["AssettoCorsaSource<br/>shared memory"]
    IR["IRacingSource<br/>shared memory"]
    F1S["F1Source<br/>UDP :20777"]
    ETS["ETSSource<br/>SCS plugin shared memory"]
  end

  TS["<b>trait TelemetrySource</b><br/>async start / next / stop<br/>fn identity -> GameId"]
  Frame["<b>TelemetryFrame</b> (normalized)<br/>timestamp, session, vehicle<br/>gforces, wheels[4], fuel, timing"]
  Relay["PC Relay core"]
  Phone["Phone App<br/>(RPM, gear, speed)"]

  F1 -.->|impl| TS
  ACC -.->|impl| TS
  AC -.->|impl| TS
  IR -.->|impl| TS
  F1S -.->|impl| TS
  ETS -.->|impl| TS
  TS --> Frame
  Relay --> TS
  Frame --> Relay
  Relay --> Phone

  classDef traitBox fill:#dbeafe,stroke:#1d4ed8,color:#000
  classDef frameBox fill:#dcfce7,stroke:#15803d,color:#000
  classDef relayBox fill:#fef9c3,stroke:#a16207,color:#000
  class TS traitBox
  class Frame frameBox
  class Relay relayBox
```

- **UDP implementations** use Tokio sockets, one per game.
- **Shared-memory implementations** poll on a fixed cadence (10–20ms) and only emit on change, or emit every poll if downstream prefers regular updates.
- All sources normalize to the same `TelemetryFrame` shape so the phone/UI never sees transport-specific data.

```rust
struct TelemetryFrame {
    timestamp: Instant,
    session: SessionState,         // lap, sector, position, session type, flags
    vehicle: VehicleState,         // speed, RPM, max_rpm, gear, throttle, brake, clutch, steering
    gforces: GForceState,          // longitudinal, lateral, vertical
    wheels: [WheelState; 4],       // temp, pressure, slip_ratio, slip_angle, load, suspension_travel (per wheel)
    fuel: FuelState,               // level, capacity, per-lap usage (if available)
    timing: TimingState,           // current_lap, best_lap, last_lap, sector_times
    opponents: Option<Vec<OpponentState>>,
    extensions: HashMap<String, Value>,  // game-specific extras
}
```

### Design rules

1. **`Option<T>` + a validity bitset, not zeros.** Don't invent a value when the data isn't there. Zero is a real number (e.g. zero fuel); "missing" is a different thing.
2. **Normalize units at the boundary.** Phone UI gets km/h or mph, not mixed.
3. **Retain raw values in a sidecar for diagnostics.** Helpful when a sim ships an unexpected unit.
4. **Sequence numbers** to detect dropped UDP packets. The PC relay should track packet loss and surface it in the connection UI.
5. **Capability mask per source.** Each driver declares which fields it actually populates. The phone UI can hide elements that aren't available for the current game.

## Must-have normalized fields

- `speed`, `rpm`, `max_rpm`, `gear`
- `throttle`, `brake`, `clutch`, `steering`
- Longitudinal / lateral / vertical G-force
- Per-wheel: `temp`, `pressure`, `slip_ratio`, `slip_angle`, `load`, `suspension_travel` (where available)
- `fuel.level`, `fuel.capacity`
- `lap.current`, `lap.best`, `lap.last`, `sector_times`
- `position`, `lap_distance`, `session_state`, `flags`
- Monotonic `timestamp`, source version, validity bitset, units

## Existing projects to study

| Project | Why it's useful |
| --- | --- |
| [SimHub](https://www.simhubdash.com/) | Mature plugin model: game-specific readers feed a common property store. The canonical pattern. |
| [SimTelemetry](https://github.com/SeriousOldMan/SimRacingTelemetry) | Multi-sim adapter; useful normalization and capability patterns. |
| [DR Sim Manager telemetry outputs](https://docs.departedreality.com/dr-sim-manager/development/telemetry-outputs-overview/) | Broad multi-sim adapter reference architecture. |
| [simetry](https://github.com/adnanademovic/simetry) | **Rust-native** multi-simulator telemetry abstraction. Patterns directly applicable. Worth studying, possibly forking, possibly extending. |

## Implementation cost estimate

- **Forza (UDP, well-documented):** ~2 weeks of focused Rust work for the first driver, including the `TelemetrySource` trait and frame normalization.
- **Assetto Corsa or iRacing (shared memory, official SDK):** ~2–4 weeks each. Mostly writing the parser and the shared-memory poller.
- **F1 (UDP, year-specific spec):** ~2–3 weeks per game year. Spec changes per release, so pin to specific years.
- **ETS2/ATS (shared memory + plugin install):** ~2–3 weeks, plus a one-time user step of installing the SCS plugin.
- **BeamNG (Lua-based):** ~3–4 weeks. Most labor-intensive because the data path is in-game rather than external.

These are rough; the first driver (Forza) is the slowest because it builds the abstraction. Subsequent drivers are mostly writing parsers.

## Sources

- Forza Data Out: [support.forzamotorsport.net](https://support.forzamotorsport.net/hc/en-us/articles/21799034061203-Data-Out-in-Forza-Motorsport-and-Forza-Horizon), [support.forza.net](https://support.forza.net/hc/en-us/articles/21742934024211-Forza-Motorsport-Data-Out-Documentation)
- AC shared memory: [assettocorsa.net](https://www.assettocorsa.net/), [github.com/mdjarv/assettocorsa-sharedmemory](https://github.com/mdjarv/assettocorsa-sharedmemory)
- ACC SDK: [assettocorsa.net/forum](https://www.assettocorsa.net/forum/index.php?resources/acc-sdk-documentation.51/)
- F1 telemetry spec index: [forums.codemasters.com](https://forums.codemasters.com/topic/87226-f1-23-f1-24-telemetry/)
- iRacing SDK: [sajax.github.io/irsdkdocs](https://sajax.github.io/irsdkdocs/)
- SCS SDK: [rencloud.github.io/scs-sdk-plugin](https://rencloud.github.io/scs-sdk-plugin/)
- simetry (Rust): [github.com/adnanademovic/simetry](https://github.com/adnanademovic/simetry)
- pCARS UDP: [github.com/blekenbleu/pCARS-UDP](https://github.com/blekenbleu/pCARS-UDP)
- F1 24 docs: [docs.pyan.lol/f1-24](https://docs.pyan.lol/f1-24/)
