---
title: PC Relay — Build Plan
status: active
last-updated: 2026-08-01
---

# PC Relay — Build Plan

The actual build sequence for the Windows PC relay: module structure, the traits, the phases, the parallel work with the Flutter teammate, the dependencies, the time estimate.

> **This is the "how", not the "what".** The *what* lives in [`./components.md`](./components.md), [`./layout-file-format.md`](./layout-file-format.md), [`./websocket-protocol.md`](./websocket-protocol.md), [`./backend.md`](./backend.md), [`./forza-version-target.md`](./forza-version-target.md), [`./development-workflow.md`](./development-workflow.md). Read those first; this doc assumes them.

> **Architecture note (decision 0010)**: the phone is the controller; the PC is a transparent bridge. The phone sends final `GamepadState` over WebSocket; the PC submits it byte-for-byte to HIDMaestro. No translation, no math, no layout logic on the PC side. See [`../decisions/0010-input-architecture.md`](../decisions/0010-input-architecture.md).

> **Owner**: you (the project lead). The teammate owns the Flutter app, including the **layout engine** (binding resolver, curve math, deadzone math, wheel accumulator, pedal pressure mapper). The WebSocket protocol is the seam between your work and theirs.

## One-screen summary

| | |
| --- | --- |
| **Tech** | Rust (stable, edition 2024), `tokio`, `tokio-tungstenite` for the WS server, **HIDMaestro** (via our Rust FFI binding) for the virtual gamepad, `serde` for protocol types, `windows` crate for installer + signing. |
| **Workspace layout** | One Cargo workspace, **5 crates** (down from 6 — `relay-layout` is gone). Each crate independently testable. |
| **Phases** | 6 phases, sequential. Most have a runnable artifact at the end. |
| **Linux-dev / Windows-deploy** | The PC is a thin bridge. Linux impl writes to `/dev/uinput` for testing. `cargo zigbuild` produces the .exe. |
| **Time estimate** | **6–8 weeks for a Rust-strong solo dev.** 8–12 weeks for a Rust-novice. About 2 months focused work. |
| **Parallel with teammate** | After Phase 1 (protocol), the teammate can build the Flutter app + layout engine in parallel. The WebSocket protocol is the sync point. |

## The cargo workspace

```
PC-SOFTWARE/                                   # workspace root
├── Cargo.toml                                 # workspace manifest
├── crates/
│   ├── relay-core/                            # protocol, WebSocket, pairing, session, capabilities
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── protocol/                      # WebSocket protocol types + codec
│   │   │   │   ├── mod.rs
│   │   │   │   ├── frames.rs                 # frame types, enums, parsers
│   │   │   │   └── codec.rs                  # binary codec, schema version
│   │   │   ├── pairing/                       # pairing flow, token, session
│   │   │   ├── session/                       # active session state
│   │   │   └── capabilities/                  # supported games, layout list (metadata only)
│   │   └── tests/
│   │
│   ├── relay-virtual-gamepad/                 # VirtualGamepad trait + impls
│   │   ├── src/
│   │   │   ├── lib.rs                         # the trait
│   │   │   ├── windows.rs                     # #[cfg(windows)] - HIDMaestro FFI binding (VigemGamepad behind `vigem-fallback` feature)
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

> **`relay-layout` is gone.** Originally planned as a Rust crate for layout parsing + binding + curve math, it has been removed because the phone now owns all of that. The PC only needs to know about layouts in the `PairAck.capabilities.layouts` field, which is a static list of pre-built layout IDs (no parsing, no execution). The phone is the source of truth for layout behavior.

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

`GamepadState` is the full XInput state at one instant (16 button bits + 2 analog triggers + 4 stick values). The Linux impl writes it as a single `EV_SYN` event to `/dev/uinput`. The Windows impl translates to HIDMaestro's gamepad state and submits.

The PC does **not** compute this state — the phone does, and sends it over WebSocket. The PC just forwards it to the OS.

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
  
  section Protocol + gamepad
  Phase 1: WS server + pairing + GamepadState submit  :p1, after p0, 2w
  
  section Telemetry
  Phase 2: Forza UDP listener + parser + CI fixtures  :p2, after p1, 2w
  
  section Streaming
  Phase 3: Telemetry stream to phone + capabilities   :p3, after p2, 1w
  
  section Windows
  Phase 4: Driver install + signing + installer + tray + auto-update  :p4, after p3, 2w
  
  section Polish
  Phase 5: End-to-end + perf + docs + beta            :p5, after p4, 2w
```

### Phase 0 — Foundation (1–2 weeks)

**What**: Cargo workspace, 5 crates with the right `Cargo.toml` deps, the `VirtualGamepad` trait + Linux impl + Windows stub, the `TelemetrySource` trait + stub, basic logging, basic error types.

**Deliverable**: `cargo build` produces a binary that does nothing but starts, creates a virtual gamepad on Linux, and exits. `cargo test` runs cleanly.

**Test**: `cargo test` from Linux. The Linux `uinput` impl actually registers a virtual Xbox controller; `jstest` or Steam Input test view sees it.

### Phase 1 — WebSocket + GamepadState submission (1–2 weeks) ✅ done

**What**: The `relay-core` crate's WebSocket server, the frame codec (binary + text), the pairing flow (Pair / PairAck / PairReject), session state, heartbeat. The `GamepadState` frame parser. The submit-to-virtual-gamepad pipeline.

**Deliverable**: The binary listens on a port, shows a QR code in stdout, accepts a WebSocket from a mock phone client, completes pairing, receives `GamepadState` frames, and submits them to the virtual gamepad. **End-to-end on Linux**: the mock client can drive a Linux game through the relay.

**Status (v0.2, 2026-08-02)**: Real async WS server with multi-session support (one `tokio::spawn` per connection). `TokenWhitelist` validates Pair tokens (rejects unknown/expired with `PairReject` + fatal `Error`). `LayoutActivate` (text JSON) and `LayoutActivated` ack frame. `HeartbeatPing` → `HeartbeatPong` with measured RTT. Real QR via the `qrcode` crate. Per-session `Arc<Session>` with atomic counters. 25 tests pass; e2e verified (30/30 GamepadStates flow, 3 heartbeats, clean session close).

**Test**: Integration test (`tests/pairing_e2e.rs`) runs a mock phone client. Asserts the PairAck includes the agreed version, capabilities, and installed layouts. Plus a real Linux-game smoke test (jstest or Steam Input test view).

**Parallel**: Once the protocol spec is locked (already done in [`./websocket-protocol.md`](./websocket-protocol.md)), the **teammate can start building the Flutter app**. The Dart side of the protocol can be developed against this test server.

### Phase 2 — Forza telemetry (1–2 weeks)

**What**: `ForzaSource` — UDP socket on `127.0.0.1:5300`, 60Hz listener, sled packet parser, normalization to `TelemetryFrame`, the `gameBinding.requiredCapabilities` check.

**Deliverable**: A test binary that listens on `:5300`, prints incoming `TelemetryFrame`s to stdout, and logs any field that fails validation. Captured packet fixtures in `relay-telemetry/src/forza_fixtures/` exercised by CI.

**Test**: `cargo test` runs the parser against the fixtures. `tests/forza_source_integration.rs` runs against a real Forza instance on the Windows VM (manual, once).

**Parallel**: The teammate builds the **Flutter telemetry HUD** (RPM bar, gear, speed) in parallel, against the `TelemetryFrame` schema.

### Phase 3 — Telemetry stream to phone (1 week)

**What**: The `relay-core` server streams `TelemetryFrame` over the existing WebSocket at the game-side rate. `PairAck.capabilities` includes `telemetryDrivers`. The phone receives and renders.

**Deliverable**: Phone renders live RPM/gear/speed/tire temps from real Forza telemetry. End-to-end test on the Windows VM.

**Test**: Manual on the Windows VM. Optional CI test that the phone-side WebSocket client receives frames at the expected rate (with a mock `TelemetrySource`).

**Parallel**: The teammate finishes the Flutter HUD and the layout selector. Together, you do the first real **end-to-end smoke test** on the Windows VM.

### Phase 4 — Windows integration (1–2 weeks)

**What**: The Windows `VirtualGamepad` impl using our **HIDMaestro FFI binding** for real. The driver install (HIDMaestro is user-mode, self-signed during install — no EV cert). The Windows installer (WiX 4). Auto-update channel via `self_update`. Windows tray icon (status, latency, current game). Windows-specific config dir.

**Deliverable**: The `pc-game-controller-setup.exe` installs the driver, drops the binary in `Program Files`, creates a tray icon, and pairs. A user with no Windows dev knowledge goes from download to working in under 5 minutes.

**Test**: Manual on a clean Windows VM. Reinstall, uninstall, EV-cert validation. Beta tester feedback.

**Parallel**: The teammate is doing the iOS / Android release process (signing, store submission) in parallel.

### Phase 5 — Polish + beta (1–2 weeks)

**What**: End-to-end performance tuning (latency budget verification), error handling, edge cases, log levels, telemetry, "the polish pass" — every screen, every error message, every doc.

**Deliverable**: v1.0 release to the beta tester pool. Compatibility matrix live. Pricing model decision (still deferred at 0008) is locked. Marketing site is up.

**Test**: Beta tester feedback loop. Bug-bash week. Final regression.

## What blocks what

```mermaid
graph TB
  P0[Phase 0: Foundation<br/>workspace + traits] --> P1
  P0 --> P2
  
  P1[Phase 1: WS + GamepadState] --> P3
  
  P2[Phase 2: Forza telemetry] --> P3
  
  P3[Phase 3: Telemetry stream] --> P4
  P3 --> Win
  Win[Windows VM smoke test<br/>against real Forza]
  
  P4[Phase 4: Windows integration] --> P5
  
  P5[Phase 5: Polish + beta] --> Done[v1.0 launch]
```

- **Phase 0 blocks everything.** Can't start any other phase without the workspace and traits.
- **Phase 1 blocks Phase 3.** Phase 2 can run in parallel with Phase 1, since the telemetry source is independent of the WS server.
- **Phase 3 is the integration point.** It's where the WS server (Phase 1) and the telemetry source (Phase 2) meet.
- **Phase 4 needs the Windows VM** and is the first phase that doesn't fully work on Linux. Smoke tests against real Forza.
- **Phase 5 is where everything gets polished.**

## Parallel work with the Flutter teammate

The teammate owns the Flutter app, including the **layout engine** (file format parser, binding resolver, curve math, deadzone math, wheel accumulator, pedal pressure mapper). Once the WebSocket protocol is locked — which it is, in [`./websocket-protocol.md`](./websocket-protocol.md) — they can build in parallel with the relay phases.

| When | You (relay) | Teammate (Flutter) |
| --- | --- | --- |
| Before Phase 1 | Lock protocol spec, scaffold the workspace | Read specs, set up Flutter project, hello-world app that talks to a mock WS server |
| Phase 1 | WebSocket server + pairing + GamepadState → HIDMaestro | Wire Flutter `web_socket_channel`, build Pair / PairAck / session UI |
| Phase 2 | Forza telemetry source + parser | Build the layout engine in Dart (file format parser, binding resolver, curve math, deadzone math, wheel accumulator, pedal pressure) + the rotating wheel widget + pedal widget + paddle widget |
| Phase 3 | Telemetry stream over WS | Wire the telemetry HUD. Build the layout selector. |
| Phase 4 | Windows install + signing | App Store / Play Store submission. iOS best-effort. |
| Phase 5 | Polish + perf | Polish + accessibility. Beta tester recruitment. |

The two sync at:
- **End of Phase 1**: protocol is locked, both sides can iterate.
- **End of Phase 3**: first end-to-end real-game test on the Windows VM. This is the milestone where "it actually works" becomes true.
- **End of Phase 4**: install + signing + store submission done on both sides. Ready for beta.

## Time estimate

| Profile | Estimate |
| --- | --- |
| Solo dev, **Rust-strong** (writes Rust daily) | **6–8 weeks** |
| Solo dev, **Rust-light** (comfortable but not idiomatic) | **8–12 weeks** |
| Solo dev, **Rust-novice** (learning as they go) | **12–16 weeks** |
| **Realistic for this project** (you, presumably Rust-comfortable given the existing PC-SOFTWARE scaffold) | **~8 weeks focused** |

Add 2–3 weeks of buffer for life happening. **A late-Q3 / early-Q4 v1 is realistic.**

This is about 2–3 weeks faster than the original 9–12 week estimate, because roughly 40% of the Rust code (layout parsing, binding, curves, deadzones, wheel accumulator) has moved to the phone.

## What to ship as v0.1 first (HIDMaestro-aware)

Before doing the full 8-week build, ship a **v0.1 spike** in 1–2 weeks that proves ~80% of the architecture. The spike runs on **Linux** — HIDMaestro is Windows-only, so the v0.1 spike uses a `MockGamepad` (logs the received state) instead of a real virtual gamepad. The real HIDMaestro binding is verified in Phase 4 on a Windows VM.

1. A minimal Rust binary that:
   - Listens on `127.0.0.1:9876` (LAN)
   - Accepts a WebSocket
   - Completes the `Pair` / `PairAck` handshake
   - Receives `GamepadState` frames and feeds them to a `MockGamepad` (logs each call)
2. A minimal Rust mock client that:
   - Connects to the relay's WebSocket
   - Sends a hard-coded `GamepadState` ("press A" then "release A") at 10Hz for 5 seconds
   - Logs what the relay received
3. Unit + integration tests (`cargo-nextest`) — frame round-trip, mock gamepad, protocol parser.
4. Cross-compile to Windows: `cargo zigbuild --target x86_64-pc-windows-gnu -p relay-bin` produces a `.exe`.
5. CI workflow: Linux `ci.yml` running fmt + clippy + nextest + (optionally) cargo-llvm-cov.

**What the spike proves**: cargo workspace structure, both traits well-shaped, the WebSocket protocol framing, the bytemuck zero-copy cast, the cross-compile pipeline, the test setup, the CI gates.

**What the spike does NOT prove**: HIDMaestro submission (Windows-only), Forza telemetry parsing (needs the real game), the Windows installer / signing (Phase 4).

**What the spike does NOT need**: a Flutter app (the teammate hasn't started yet — the mock client is a Rust binary). A virtual gamepad submission (MockGamepad is enough on Linux).

If the spike works, the architecture is real. If it doesn't, better to find out in week 2 than week 10.

## TBDs for the user

- **Phase 0 vs spike order** — same as before: spike first.
- **CI runner setup timing** — same as before: Linux + macOS from Phase 0; Windows from Phase 4.
- **Real Windows machine vs VM-only for v1** — same as before: VM is enough; physical is a v2+ quality-of-life upgrade.
- **Beta tester pool** — same as before: recruit at Phase 4.
- **Rename `Controller-website/` to `phone-app/`?** — same as before: yes, to avoid confusion.
- **Layout file format spec status** — the spec itself is unchanged (it's still a layout, with the same fields and semantics). Only the *interpreter* moved to the phone. The spec is in [`./layout-file-format.md`](./layout-file-format.md); interpret it as "the Dart code on the phone parses this, applies it, and produces `GamepadState` frames."
