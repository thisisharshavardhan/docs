---
title: PC Relay — Build Plan
status: active
last-updated: 2026-08-01
---

# PC Relay — Build Plan

The actual build sequence for the Windows PC relay: module structure, the traits, the phases, the parallel work with the Flutter teammate, the dependencies, the time estimate.

> **This is the "how", not the "what".** The *what* lives in [`./components.md`](./components.md), [`./layout-file-format.md`](./layout-file-format.md), [`./websocket-protocol.md`](./websocket-protocol.md), [`./backend.md`](./backend.md), [`./forza-version-target.md`](./forza-version-target.md), [`./development-workflow.md`](./development-workflow.md). Read those first; this doc assumes them.

> **Owner**: you (the project lead). The teammate owns the Flutter app. The two contract docs — layout file format and WebSocket protocol — are the seam between your work and theirs.

## One-screen summary

| | |
| --- | --- |
| **Tech** | Rust (stable, edition 2024), `tokio`, `axum` or pure `tokio-tungstenite` for the WS server, `vigem-rust` for the virtual gamepad, `serde` + `serde_json` for layout parsing, `windows` crate for installer + signing. |
| **Workspace layout** | One Cargo workspace, six crates. Each crate independently testable. |
| **Phases** | 8 phases, sequential. Most have a runnable artifact at the end. |
| **Linux-dev / Windows-deploy** | ~95% of code is platform-agnostic. The VirtualGamepad Linux impl writes to `/dev/uinput`. The Windows impl wraps `vigem-rust`. `cargo zigbuild` produces the .exe. Test on a Windows VM. |
| **Time estimate** | **9–12 weeks for a Rust-strong solo dev.** 14–18 weeks for a Rust-novice. About 3–4 months focused work for the user. |
| **Parallel with teammate** | After Phase 1 (protocol), the teammate can build the Flutter app in parallel. Two contracts (layout format, WebSocket protocol) are the sync points. |

## The cargo workspace

```
PC-SOFTWARE/                                   # workspace root
├── Cargo.toml                                 # workspace manifest
├── crates/
│   ├── relay-core/                            # protocol, WebSocket, business logic
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── protocol/                      # WebSocket protocol types + codec
│   │   │   │   ├── mod.rs
│   │   │   │   ├── frames.rs                 # frame types, enums, parsers
│   │   │   │   └── codec.rs                  # binary codec, schema version
│   │   │   ├── pairing/                       # pairing flow, token, session
│   │   │   ├── session/                       # active session state
│   │   │   └── capabilities/                  # supported games, layouts, etc.
│   │   └── tests/
│   │
│   ├── relay-virtual-gamepad/                 # VirtualGamepad trait + impls
│   │   ├── src/
│   │   │   ├── lib.rs                         # the trait
│   │   │   ├── windows.rs                     # #[cfg(windows)] - vigem-rust
│   │   │   └── linux.rs                       # #[cfg(linux)]   - /dev/uinput
│   │   └── tests/
│   │
│   ├── relay-telemetry/                       # TelemetrySource trait + per-game drivers
│   │   ├── src/
│   │   │   ├── lib.rs                         # the trait + TelemetryFrame
│   │   │   ├── forza.rs                       # ForzaSource (UDP :5300)
│   │   │   └── forza_fixtures/                # captured packet fixtures (CI)
│   │   └── tests/
│   │
│   ├── relay-layout/                          # layout file format parsing + binding
│   │   ├── src/
│   │   │   ├── lib.rs                         # the schema types (serde)
│   │   │   ├── parse.rs                       # layout file -> typed struct
│   │   │   ├── binding.rs                     # resolve binding -> Xbox event
│   │   │   └── curve.rs                       # linear / exponential / bezier
│   │   └── tests/
│   │
│   ├── relay-config/                          # config file, settings persistence
│   │   ├── src/
│   │   │   └── lib.rs                         # ~/.config/pc-game-controller/config.toml
│   │   └── tests/
│   │
│   └── relay-bin/                             # the executable
│       ├── src/
│       │   ├── main.rs                        # tokio main, wires everything
│       │   ├── qr.rs                          # QR code rendering
│       │   ├── tray.rs                        # Windows tray icon
│       │   └── update.rs                      # auto-update channel
│       └── tests/
│
├── tests/                                     # workspace-level integration tests
│   ├── protocol_roundtrip.rs
│   ├── pairing_e2e.rs
│   └── end_to_end.rs                          # requires Windows VM
└── docs/                                      # local dev notes (not in the main docs repo)
```

Each crate has its own `Cargo.toml` and its own tests. Workspace-level integration tests live in `tests/`. The `docs/` folder here is just for local dev notes; the canonical docs are in `../docs/` (the main docs repo).

## The two traits (already designed)

### `VirtualGamepad` — in `relay-virtual-gamepad`

The trait that abstracts "submit a gamepad state to the OS." Two impls behind `#[cfg]`:

```rust
pub trait VirtualGamepad: Send {
    fn connect(&mut self) -> Result<(), GamepadError>;
    fn submit_state(&mut self, state: GamepadState) -> Result<(), GamepadError>;
    fn disconnect(&mut self) -> Result<(), GamepadError>;
}
```

`GamepadState` is the full XInput state at one instant (12 buttons + 2 analog triggers + 2 analog sticks). The Linux impl writes it as a single `EV_SYN` event to `/dev/uinput`. The Windows impl translates to ViGEmBus `XGamepad` and submits.

### `TelemetrySource` — in `relay-telemetry`

The trait that abstracts "read telemetry from a running game." One impl per supported game.

```rust
pub trait TelemetrySource: Send {
    fn identity(&self) -> GameId;
    async fn start(&mut self) -> Result<(), TelemetryError>;
    async fn next(&mut self) -> Result<TelemetryFrame, TelemetryError>;
    async fn stop(&mut self) -> Result<(), TelemetryError>;
}
```

`ForzaSource` is the only impl in v1. The packet format and parser live in `relay-telemetry::forza`. CI tests use captured packet fixtures (`.bin` files checked into `relay-telemetry/src/forza_fixtures/`).

## The phases

Each phase ends with a runnable artifact you can test. The "Parallel with teammate" column shows what the Flutter side can build concurrently once the contract is locked.

```mermaid
gantt
  title PC relay build phases (weeks from start, solo dev)
  dateFormat X
  axisFormat W%V
  
  section Foundation
  Phase 0: Cargo workspace + traits + Linux uinput    :p0, 0, 2w
  
  section Protocol
  Phase 1: WebSocket server + pairing flow            :p1, after p0, 2w
  
  section Input
  Phase 2: Input pipeline + curves + Linux game test  :p2, after p1, 3w
  
  section Telemetry
  Phase 3: Forza UDP listener + parser + CI fixtures  :p3, after p1, 2w
  
  section Layout
  Phase 4: Layout parser + binding resolver           :p4, after p2, 2w
  
  section Integration
  Phase 5: Telemetry stream to phone + capabilities   :p5, after p3, 1w
  
  section Windows
  Phase 6: ViGEmBus + driver install + signing + VM  :p6, after p4, 2w
  
  section Polish
  Phase 7: End-to-end + perf + docs + beta            :p7, after p6, 2w
```

### Phase 0 — Foundation (1–2 weeks)

**What**: Cargo workspace, six empty crates with the right `Cargo.toml` deps, the `VirtualGamepad` trait + Linux impl + Windows stub, the `TelemetrySource` trait + stub, basic logging, basic error types.

**Deliverable**: `cargo build` produces a binary that does nothing but starts, creates a virtual gamepad on Linux, and exits. `cargo test` runs cleanly.

**Test**: `cargo test` from Linux. The Linux `uinput` impl actually registers a virtual Xbox controller; `jstest` or Steam Input test view sees it.

### Phase 1 — WebSocket server + pairing (1–2 weeks)

**What**: The `relay-core` crate's WebSocket server, the frame codec (binary + text), the pairing flow (Pair / PairAck / PairReject), session state, heartbeat.

**Deliverable**: The binary listens on a port, shows a QR code in stdout, accepts a WebSocket from a mock phone client (a separate small test program in `tests/`), completes pairing, and exchanges heartbeats.

**Test**: Integration test (`tests/pairing_e2e.rs`) runs a mock phone client against the server. Asserts the PairAck includes the agreed version, capabilities, and installed layouts.

**Parallel**: Once the protocol spec is locked (already done in [`./websocket-protocol.md`](./websocket-protocol.md)), the **teammate can start building the Flutter app**. The Dart side of the protocol can be developed against this test server.

### Phase 2 — Input pipeline (2–3 weeks)

**What**: `InputEventBatch` parsing, the binding resolver (control id + value → Xbox event), the curve / deadzone / hysteresis math, the wheel rotation delta accumulator, the pedal pressure mapping. `GamepadState` assembly.

**Deliverable**: The binary accepts a WebSocket, parses input events, applies the layout's binding, and submits the resulting `GamepadState` to the virtual gamepad. End-to-end on Linux: a finger drag on a "virtual" touch device drives a Linux game.

**Test**: `tests/input_pipeline.rs` runs synthetic input events through a mock layout, asserts the resulting `GamepadState` matches expected. Plus a real Linux-game smoke test with `jstest` or a small SDL2 game.

**Parallel**: The teammate builds the **Flutter wheel UI** in parallel. They consume the layout file format; you consume it on Rust. The two are tested together at the end of Phase 5.

### Phase 3 — Forza telemetry (1–2 weeks)

**What**: `ForzaSource` — UDP socket on `127.0.0.1:5300`, 60Hz listener, sled packet parser, normalization to `TelemetryFrame`, the `gameBinding.requiredCapabilities` check.

**Deliverable**: A test binary that listens on `:5300`, prints incoming `TelemetryFrame`s to stdout, and logs any field that fails validation. Captured packet fixtures in `relay-telemetry/src/forza_fixtures/` exercised by CI.

**Test**: `cargo test` runs the parser against the fixtures. `tests/forza_source_integration.rs` runs against a real Forza instance on the Windows VM (manual, once).

**Parallel**: The teammate builds the **Flutter telemetry HUD** (RPM bar, gear, speed) in parallel, against the `TelemetryFrame` schema.

### Phase 4 — Layout executor (1–2 weeks)

**What**: The `relay-layout` crate. `Layout` struct (serde-generated from the JSON schema in [`./layout-file-format.md`](./layout-file-format.md)). The parser validates the file. The binding resolver applies the active layout to input events. The runtime loads layouts from a known directory (`%APPDATA%/pc-game-controller/layouts/` on Windows, `~/.config/pc-game-controller/layouts/` on Linux).

**Deliverable**: The binary reads a layout from disk, applies it to input events, and the resulting `GamepadState` matches the layout's intent (verified by integration test with the pre-built Forza layout from `architecture/example-forza-default.json`).

**Test**: `tests/layout_executor.rs` parses the example layout, runs synthetic input through it, asserts the resulting Xbox state. `tests/layout_schema.rs` validates the JSON Schema in `architecture/layout.schema.json` against the Rust types (round-trip).

**Parallel**: The teammate builds the **Flutter layout selector** (list, search, activate) in parallel.

### Phase 5 — Telemetry stream to phone (1 week)

**What**: The `relay-core` server streams `TelemetryFrame` over the existing WebSocket at the game-side rate. `PairAck.capabilities` includes `telemetryDrivers`. The phone receives and renders.

**Deliverable**: Phone renders live RPM/gear/speed/tire temps from real Forza telemetry. End-to-end test on the Windows VM.

**Test**: Manual on the Windows VM. Optional CI test that the phone-side WebSocket client receives frames at the expected rate (with a mock `TelemetrySource`).

**Parallel**: The teammate finishes the Flutter HUD and the layout selector. Together, you do the first real **end-to-end smoke test** on the Windows VM.

### Phase 6 — Windows integration (1–2 weeks)

**What**: The Windows `VirtualGamepad` impl using `vigem-rust` for real. The driver install / update flow (signed with our EV cert). The Windows installer (WiX or NSIS). Auto-update channel. Windows tray icon (status, latency, current game). Windows-specific config dir.

**Deliverable**: The `pc-game-controller-setup.exe` installs the driver, drops the binary in `Program Files`, creates a tray icon, and pairs. A user with no Windows dev knowledge goes from download to working in under 5 minutes.

**Test**: Manual on a clean Windows VM. Reinstall, uninstall, EV-cert validation. Beta tester feedback.

**Parallel**: The teammate is doing the iOS / Android release process (signing, store submission) in parallel.

### Phase 7 — Polish + beta (1–2 weeks)

**What**: End-to-end performance tuning (latency budget verification), error handling, edge cases, log levels, telemetry, "the polish pass" — every screen, every error message, every doc.

**Deliverable**: v1.0 release to the beta tester pool. Compatibility matrix live. Pricing model decision (still deferred at 0008) is locked. Marketing site is up.

**Test**: Beta tester feedback loop. Bug-bash week. Final regression.

## What blocks what

```mermaid
graph TB
  P0[Phase 0: Foundation<br/>workspace + traits] --> P1
  P0 --> P3
  P0 --> P4
  
  P1[Phase 1: Protocol + pairing] --> P2
  P1 --> P3
  P1 --> P5
  
  P2[Phase 2: Input pipeline] --> P4
  P2 --> P5
  
  P3[Phase 3: Forza telemetry] --> P5
  P3 --> P6
  
  P4[Phase 4: Layout executor] --> P5
  P4 --> P6
  
  P5[Phase 5: Telemetry stream] --> P6
  P5 --> P7
  
  P6[Phase 6: Windows integration] --> P7
  P6[Phase 6: Windows integration] --> Win
  Win[Windows VM smoke test<br/>against real Forza]
  
  P7[Phase 7: Polish + beta] --> Done[v1.0 launch]
```

- **Phase 0 blocks everything.** Can't start any other phase without the workspace and traits.
- **Phase 1 blocks Phase 2, 3, and 5.** Phases 2, 3, and 4 can run in parallel after Phase 1, since they all consume the protocol/types.
- **Phase 5 is the integration point.** It's where the input pipeline (Phase 2) and the telemetry source (Phase 3) and the layout executor (Phase 4) meet.
- **Phase 6 needs the Windows VM** and is the first phase that doesn't fully work on Linux. Smoke tests against real Forza.
- **Phase 7 is where everything gets polished.** A lot of "small" work that's actually a lot of work.

## Parallel work with the teammate

The teammate owns the Flutter app. Once the contracts (layout file format, WebSocket protocol) are locked — which they are, in [`./layout-file-format.md`](./layout-file-format.md) and [`./websocket-protocol.md`](./websocket-protocol.md) — they can build the Flutter app in parallel with the relay phases.

| When | You (relay) | Teammate (Flutter) |
| --- | --- | --- |
| Before Phase 1 | Lock protocol spec, scaffold the workspace | Read specs, set up Flutter project, hello-world app that talks to a mock WS server |
| Phase 1 | WebSocket server + pairing | Wire Flutter `web_socket_channel`, build Pair / PairAck / session UI |
| Phase 2 | Input pipeline + curves | Build the rotating wheel widget + pedal widget + paddle widget |
| Phase 3 | Forza telemetry source + parser | Build the telemetry HUD (RPM bar, gear, speed, tire temps) |
| Phase 4 | Layout executor + parser | Build the layout selector (list, search, activate) |
| Phase 5 | Telemetry stream over WS | Wire telemetry HUD to the stream. First end-to-end test together. |
| Phase 6 | Windows install + signing | App Store / Play Store submission. iOS best-effort. |
| Phase 7 | Polish + perf | Polish + accessibility. Beta tester recruitment. |

The two sync at:
- **End of Phase 1**: protocol is locked, both sides can iterate.
- **End of Phase 5**: first end-to-end real-game test on the Windows VM. This is the milestone where "it actually works" becomes true.
- **End of Phase 6**: install + signing + store submission done on both sides. Ready for beta.

## Time estimate

| Profile | Estimate |
| --- | --- |
| Solo dev, **Rust-strong** (writes Rust daily) | **9–12 weeks** |
| Solo dev, **Rust-light** (comfortable but not idiomatic) | **12–16 weeks** |
| Solo dev, **Rust-novice** (learning as they go) | **16–24 weeks** |
| **Realistic for this project** (you, presumably Rust-comfortable given the existing PC-SOFTWARE scaffold) | **~12 weeks focused** |

Add 2–3 weeks of buffer for life happening. **A late-Q3 / early-Q4 v1 is realistic.**

## What to ship as v0.1 first

Before doing the full 12-week build, ship a **v0.1 spike** in 1–2 weeks that proves the riskiest parts of the architecture:

1. A minimal Rust binary that:
   - Listens on a port
   - Accepts a WebSocket
   - Submits a fixed `GamepadState` to a virtual gamepad every 100ms
2. A minimal Flutter app that:
   - Connects to that WebSocket
   - Sends a "press A" message
   - Sees the relay log it

If this spike works, the architecture is real. If it doesn't, better to find out in week 2 than week 10.

## TBDs for the user

- **Phase 0 vs spike order** — do you want to do the spike first (1–2 weeks, validates the architecture, then do the proper Phase 0) or go straight to Phase 0 (1–2 weeks of foundational work, then the spike as part of Phase 1)? My recommendation: spike first.
- **GitHub Actions CI** — set up Windows + macOS + Linux runners from the start, or defer to Phase 6? Recommendation: Linux + macOS CI from Phase 0 (free for public repos, catches issues early); Windows runner from Phase 6 (we need it for the EV-cert signing anyway).
- **Real Windows machine vs VM-only for v1** — do you have access to a physical Windows machine for QA, or is the GNOME Boxes VM the only option? Recommendation: VM is enough for v1; physical machine is a v2+ quality-of-life upgrade.
- **Beta tester pool** — when do you want to start recruiting? Phase 6 (when the install is real) or earlier? Recommendation: Phase 6, with a clear "this is rough, expect bugs" framing.
- **Fork or remove the existing `Controller-website/` scaffold** — it has a Vite + React scaffold that's no longer the plan. The teammate will probably take that folder over for Flutter. Should we rename it to `phone-app/` for clarity, or keep the name and let the teammate replace the contents? Recommendation: rename to `phone-app/` to avoid confusion.
