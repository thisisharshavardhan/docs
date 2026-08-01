---
title: PC Software Tech Design
status: active
last-updated: 2026-08-02
---

# PC Software Tech Design

The complete technical design of the Windows PC relay. This is the "what is this thing" doc — a single read that tells you everything about the PC software's architecture, components, contracts, performance, and distribution. Deep specs are linked.

> **TL;DR**: a small Rust binary (~15–30 MB total install) that runs as a tray app on Windows. It receives 14-byte `GamepadState` frames from the phone over a local WebSocket, submits them byte-for-byte to **HIDMaestro** (a user-mode virtual gamepad), and forwards Forza telemetry frames back to the phone. It does no controller logic — the phone is the controller (decision 0010). It does no kernel-mode work — HIDMaestro is a user-mode driver (decision 0011), so we don't need an EV cert, an HSM, or a driver-signing pipeline. Total v1 cost: **$120/yr** (just Azure Artifact Signing for the EXE).

> **For the deep specs**, see the docs this one links to:
> - [`./components.md`](./components.md) — what each component owns
> - [`./pc-tech-stack.md`](./pc-tech-stack.md) — every tech choice with reasoning
> - [`./pc-relay-build-plan.md`](./pc-relay-build-plan.md) — the build sequence
> - [`./websocket-protocol.md`](./websocket-protocol.md) — the wire format
> - [`./data-flow.md`](./data-flow.md) — pairing, play, layout sync
> - [`./development-workflow.md`](./development-workflow.md) — Linux dev, Windows deploy

## High-level architecture

```mermaid
graph LR
  Phone["<b>Phone App</b><br/>(Flutter, iOS + Android)<br/>the controller:<br/>layout engine, curves,<br/>deadzones, wheel accumulator"]

  PC["<b>PC Relay</b><br/>(Rust, Windows)<br/>a thin bridge:<br/>WS server + HidMaestro<br/>+ Forza telemetry"]

  Game["<b>Forza</b><br/>(game binary)<br/>sees the HIDMaestro<br/>virtual gamepad"]

  Phone -- "<b>WS (LAN)</b><br/>14-byte GamepadState<br/>(60-120 Hz)<br/>+ 50-byte TelemetryFrame<br/>return" --> PC
  PC -- "<b>XInput via HIDMaestro</b><br/>(user-mode, ~35us latency)" --> Game
  Game -.->|UDP :5300<br/>Forza Data Out| PC
```

The PC does three things:
1. **WebSocket server** — receives `GamepadState` from the phone.
2. **HIDMaestro submitter** — forwards the state byte-for-byte to the game.
3. **ForzaSource telemetry listener** — reads the game's UDP telemetry, forwards it back to the phone.

That's it. No transformation. No math. No layout knowledge. (See decision 0010.)

## Cargo workspace

The Rust codebase is one workspace with 5 crates. Each crate is independently testable.

```
PC-SOFTWARE/                                    # workspace root
├── Cargo.toml
├── crates/
│   ├── relay-core/                            # WS server, frames, pairing, session
│   ├── relay-virtual-gamepad/                 # VirtualGamepad trait + Linux/Windows impls
│   ├── relay-telemetry/                       # TelemetrySource trait + ForzaSource
│   ├── relay-config/                          # config file, settings persistence
│   └── relay-bin/                             # the executable
├── tests/                                     # workspace-level integration tests
└── docs/                                      # local dev notes
```

The crate graph (dependencies):

```mermaid
graph TB
  Bin["relay-bin<br/>(executable)"]
  Core["relay-core<br/>(protocol, WS, pairing)"]
  Vg["relay-virtual-gamepad<br/>(trait + impls)"]
  Tm["relay-telemetry<br/>(trait + Forza)"]
  Cfg["relay-config<br/>(settings)"]

  Bin --> Core
  Bin --> Vg
  Bin --> Tm
  Bin --> Cfg
  Core --> Cfg
  Tm --> Cfg
```

## Tech stack (one screen)

| Concern | Pick | Why |
| --- | --- | --- |
| **Language** | Rust 2024 | Lightweight, fast, safe FFI. |
| **Async runtime** | `tokio` multi-thread | Only serious 2026 option for Windows production Rust. |
| **WebSocket** | `tokio-tungstenite` ≥ 0.26 | Mature, axum-friendly, cross-compile clean. |
| **HTTP** | `axum` 0.8 | For `/compatibility.json`, `/healthz`, `/metrics`. |
| **JSON (cold path)** | `serde_json` | Workload doesn't justify SIMD. |
| **Zero-copy (hot path)** | `bytemuck` | Cast buffers to `#[repr(C, packed)]` structs. |
| **Virtual gamepad** | **HIDMaestro** (UMDF2 user-mode) | MIT, self-signed, ~35µs, no EV cert needed (decision 0011). |
| **Installer** | WiX 4 | Mature, cross-platform build, .msi with custom UI. |
| **Signing (user-mode)** | Azure Artifact Signing | $9.99/mo, no HSM. |
| **Auto-update** | `self_update` + `zipsign` | GitHub Releases, signed manifest, atomic swap. |
| **Tray UI** | `trayicon` | Pure Rust, Win32 Shell_NotifyIcon. |
| **Process detection** | `sysinfo` | Cross-platform, lightweight polling. |
| **Config dirs** | `directories` + `confy` | %APPDATA% for user, %LOCALAPPDATA% for state. |
| **Cross-compile** | `cargo zigbuild` | Linux → Windows, no MSVC toolchain needed. |
| **Test runner** | `cargo-nextest` | 2–5× faster than `cargo test`. |
| **Property tests** | `proptest` | Richer shrinking than `quickcheck`. |
| **Mocking** | `mockall`, `wiremock` | Trait mocking + HTTP fixtures. |
| **Coverage** | `cargo-llvm-cov` (Linux only) | Windows-gnu target not supported. |
| **Logging** | `tracing` + `tracing-subscriber` | Standard. |
| **Metrics** | `metrics` + Prometheus exporter | `/metrics` endpoint, localhost only. |
| **Analytics** | `posthog-rust` | Per the backend decision. |
| **Errors (lib)** | `thiserror` v2 | `#[backtrace]` support. |
| **Errors (bin)** | `anyhow` | Standard. |
| **CI/CD** | GitHub Actions, 4 workflows | Linux fast feedback + Windows + cross-compile + signed release. |

See [`./pc-tech-stack.md`](./pc-tech-stack.md) for the full reasoning behind each pick.

## The two traits

Two traits define the abstraction boundaries. Everything else is concrete code.

### `VirtualGamepad` — in `relay-virtual-gamepad`

```rust
pub trait VirtualGamepad: Send {
    fn connect(&mut self) -> Result<(), GamepadError>;
    fn submit_state(&mut self, state: GamepadState) -> Result<(), GamepadError>;
    fn disconnect(&mut self) -> Result<(), GamepadError>;
}
```

Three impls behind `#[cfg]` and feature flags:

- **`HidMaestroGamepad`** (Windows, default) — the production impl. Binds to HIDMaestro's per-controller shared-memory section + IOCTL handshake. ~200 lines of FFI.
- **`UInputGamepad`** (Linux, dev) — writes to `/dev/uinput` for local testing. ~100 lines.
- **`NullGamepad`** + **`MockGamepad`** (tests) — no-op and recording. Let Linux CI exercise the consumer logic without touching real FFI.

For the first 90 days of beta, `VigemGamepad` is also available behind a `--features vigem-fallback` flag as a backup. After that, the `vigem-rust` dependency is dropped.

### `TelemetrySource` — in `relay-telemetry`

```rust
pub trait TelemetrySource: Send {
    fn identity(&self) -> GameId;
    async fn start(&mut self) -> Result<(), TelemetryError>;
    async fn next(&mut self) -> Result<TelemetryFrame, TelemetryError>;
    async fn stop(&mut self) -> Result<(), TelemetryError>;
}
```

One impl in v1: `ForzaSource`. Reads UDP on `127.0.0.1:5300`, parses the 324-byte sled packet, normalizes to `TelemetryFrame`. CI runs against captured packet fixtures.

v2+ adds: `AssettoCorsaSource`, `IRacingSource`, `ACCompetizioneSource`, `F1Source`, `ETSSource` (per the telemetry abstraction, decision 0004).

## Data structures

### `GamepadState` (the hot path, 14 bytes)

The exact state the game sees. The phone sends this; the PC submits it byte-for-byte.

```rust
#[repr(C, packed)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
pub struct GamepadStateWire {
    pub buttons: u16,  // XInput button bitmask
    pub lt:      u8,   // 0-255
    pub rt:      u8,
    pub lx:      i16,  // -32768 to 32767
    pub ly:      i16,
    pub rx:      i16,
    pub ry:      i16,
    pub seq:     u16,  // monotonic, for drop detection
}
```

### `TelemetryFrame` (the cold path, 50 bytes)

The normalized game telemetry. `ForzaSource` produces this; the PC streams it to the phone.

```rust
pub struct TelemetryFrame {
    pub timestamp:    Instant,
    pub session:      SessionState,    // lap, sector, position, flags
    pub vehicle:      VehicleState,    // speed, RPM, gear, throttle, brake, clutch, steering
    pub gforces:      GForceState,     // longitudinal, lateral, vertical
    pub wheels:       [WheelState; 4], // temp, pressure, slip, load, suspension
    pub fuel:         FuelState,        // level, capacity
    pub timing:       TimingState,      // current lap, best lap, sector times
    pub opponents:    Option<Vec<OpponentState>>,
    pub extensions:   HashMap<String, Value>,
}
```

The wire format is a fixed binary layout (50 bytes, see [`./websocket-protocol.md`](./websocket-protocol.md) §Hot path: telemetry frames).

## The WebSocket protocol (v2.0)

The phone ↔ PC contract. Single WebSocket connection, binary on the hot path, text JSON for the cold path.

| Frame | Type | Direction | Encoding | Purpose |
| --- | --- | --- | --- | --- |
| **GamepadState** | `0x01` | phone → PC | binary, 14B | The final gamepad state. |
| **TelemetryFrame** | `0x21` | PC → phone | binary, 50B | The game's telemetry. |
| **HeartbeatPing** | `0x10` | phone → PC | binary, 11B | Liveness + latency. |
| **HeartbeatPong** | `0x30` | PC → phone | binary, 11B | Ping response. |
| **Pair** | `0x40` | phone → PC | text JSON | Handshake with the pairing token. |
| **PairAck** | `0x41` | PC → phone | text JSON | Agreed version, session ID, capabilities. |
| **LayoutActivate** | `0x62` | phone → PC | text JSON | Activate a layout by ID. |
| **Error** | `0x70` | both | text JSON | Code + human message. |

Subprotocol header: `simracing.controller.v2`. See [`./websocket-protocol.md`](./websocket-protocol.md) for the full spec, including the XInput button bitmask, framing rules, reconnection strategy, and security.

## State machine

```mermaid
stateDiagram-v2
  [*] --> Disconnected
  Disconnected --> Connecting: WS open
  Connecting --> Pairing: WS upgraded
  Pairing --> Active: PairAck
  Pairing --> Closed: PairReject
  Active --> Active: GamepadState + TelemetryFrame + heartbeat
  Active --> Reconnecting: WS drop
  Reconnecting --> Connecting: retry
  Reconnecting --> Closed: max retries
  Active --> Closed: SessionClose / Error(fatal)
  Closed --> [*]
```

`Pairing` is a brief window between WebSocket upgrade and `PairAck`. The PC closes if `Pair` doesn't arrive within 5 seconds (prevents open-relay abuse).

## Hot path (play loop)

```mermaid
sequenceDiagram
  participant Ph as Phone
  participant PC as PC Relay
  participant Ga as Forza

  loop 60-120 Hz
    Ph->>Ph: touch + sensor
    Ph->>Ph: layout engine (binding, curves, deadzones, wheel)
    Ph->>Ph: compute final GamepadState
    Ph->>PC: GamepadState (14 bytes, binary)
    PC->>PC: bytemuck cast (zero-copy)
    PC->>Ga: HIDMaestro submit (~35us)
  end

  loop 60 Hz
    Ga-->>PC: UDP telemetry (Forza Data Out)
    PC->>PC: parse sled + normalize to TelemetryFrame
    PC->>Ph: TelemetryFrame (50 bytes, binary)
    Ph->>Ph: render RPM / gear / speed
  end

  loop 5 Hz
    Ph->>PC: HeartbeatPing
    PC-->>Ph: HeartbeatPong + measured latency
  end
```

**The phone is the controller. The PC is a transparent bridge.** No math happens on the PC. No layout knowledge on the PC. (Decision 0010.)

The hot-path design is:
- Bounded `mpsc::channel(64)` for both directions.
- `try_send` for backpressure (drop, never block).
- `bytemuck::from_bytes` for zero-copy cast from WebSocket buffer to `GamepadStateWire`.
- `tokio::task::spawn_blocking` around the HIDMaestro IOCTL call (it's sync, not async).
- Hot path emits `metrics::counter!` increments, not log lines.

## Cold path

The cold path is everything that's not the hot path: pairing, capability exchange, layout activation, error handling, telemetry export, product analytics.

| Path | Latency tolerance | Implementation |
| --- | --- | --- |
| Phone login / token refresh | <500ms | HTTPS to backend (Go) |
| PC first-run device registration | <1s | HTTPS to backend |
| PC auto-update check | <2s | GitHub Releases, `self_update` |
| Layout activation | <100ms | In-process (no I/O) |
| Telemetry / analytics | Best effort | PostHog SDK, batched |
| Crash report | Best effort | Sentry SDK |

## Distribution

The user downloads a `.msi` from our GitHub Releases. It installs:

1. The Rust binary (`relay.exe`) in `Program Files\GamepadRelay\`.
2. The HIDMaestro user-mode artifacts (self-signed during install — no EV cert needed).
3. A Start Menu shortcut and a tray icon.
4. A scheduled task for auto-update.

Signed with Azure Artifact Signing ($9.99/mo) in the GitHub Actions `windows-latest` runner. Auto-update via `self_update` checks GitHub Releases every launch. Manifests signed with Ed25519 (`zipsign`).

**Total install size**: ~15–30 MB.

**5-minute install target**: tested on a clean Windows 11 VM. User double-clicks the `.msi`, accepts the UAC, sees the tray icon, pairs the phone via QR, drives. Done.

## Performance budget

| Scenario | CPU | RAM (RSS) |
| --- | --- | --- |
| **Idle** (paired, no game) | 0.1–0.3% | 15–30 MB |
| **Session** (60–120 Hz GamepadState, 60 Hz telemetry, 5 Hz heartbeat) | 1–3% | 30–60 MB |
| Worst case (2 phones paired) | 4–6% | 50–80 MB |

**3–5× lighter than SimHub.** Doesn't fight Forza for resources.

CI gates: `cargo bloat` fails on >10% binary growth; nightly RSS measurement fails on >60 MB.

See [`./pc-tech-stack.md`](./pc-tech-stack.md#performance-budget) for the full derivation and benchmarking plan.

## Build plan reference

6 phases, sequential, **6–8 weeks focused for a Rust-comfortable solo dev**:

| Phase | What | Time |
| --- | --- | --- |
| 0 | Cargo workspace + traits + Linux uinput | 1–2 w |
| 1 | WS server + pairing + GamepadState submit (incl. HIDMaestro binding skeleton) | 1–2 w |
| 2 | Forza telemetry source + parser + CI fixtures | 1–2 w |
| 3 | Telemetry stream to phone | 1 w |
| 4 | Windows install + signing + tray + auto-update | 1–2 w |
| 5 | Polish + beta | 1–2 w |

**Before Phase 0**, ship a **v0.1 spike** (1–2 weeks) that proves the WebSocket → HIDMaestro path works end-to-end on Linux.

See [`./pc-relay-build-plan.md`](./pc-relay-build-plan.md) for the full plan with parallel work, dependency graph, and TBDs.

## What this design commits us to

- The `VirtualGamepad` trait abstraction.
- The `TelemetrySource` trait + `ForzaSource` impl.
- The HIDMaestro Rust binding (~200 lines of FFI).
- The 14-byte `GamepadState` wire format.
- The 50-byte `TelemetryFrame` wire format.
- The WebSocket v2.0 protocol.
- WiX 4 + Azure Artifact Signing + `self_update` for distribution.
- The performance budget: 15–30 MB idle, 30–60 MB session, <3% CPU.
- The 6-phase build sequence.
- The 4-workflow CI/CD setup.
- The 7-step quality gate (fmt, clippy, test, deny, machete, semver-checks, llvm-cov).

## What this design does NOT commit us to

- A specific Rust SDK for HIDMaestro (we write our own binding).
- A specific WiX 4 product name or version.
- Specific Prometheus metric names (the contract is "metrics on /metrics, localhost only").
- The exact 90-day HIDMaestro grace period (could be longer or shorter).
- The exact release cadence (v0.1 spike → Phase 0–5 → beta → v1.0 launch, with flexibility).

## TBDs (full list in the linked docs)

- HIDMaestro Rust SDK (we write the binding; revisit if community SDK appears).
- Performance regression threshold in CI (recommend >10% binary growth or >60 MB RSS).
- WebSocket protocol sub-details: `seq` size (16 vs 32 bit), MAC algorithm (HMAC-SHA256 vs BLAKE3), HapticEvent reservation.
- OpenTelemetry SDK (skip until Traces API is stable).
- iOS/macOS CI (skip for v1; relay is Windows-only).
- WDAC custom kernel signers (defer; only relevant if we add a kernel driver later).

## Related

- [`./components.md`](./components.md) — what each component owns, detailed.
- [`./pc-tech-stack.md`](./pc-tech-stack.md) — every tech choice with reasoning.
- [`./pc-relay-build-plan.md`](./pc-relay-build-plan.md) — the build sequence.
- [`./websocket-protocol.md`](./websocket-protocol.md) — the wire format spec.
- [`./data-flow.md`](./data-flow.md) — pairing, play, layout sync.
- [`./development-workflow.md`](./development-workflow.md) — Linux dev, Windows deploy.
- [`./layout-file-format.md`](./layout-file-format.md) — the `.layout.json` schema (interpreted entirely by the phone).
- [`../decisions/0001-rust-for-pc.md`](../decisions/0001-rust-for-pc.md) — Rust on the PC.
- [`../decisions/0003-vigembus-virtual-gamepad.md`](../decisions/0003-vigembus-virtual-gamepad.md) — superseded; the old choice.
- [`../decisions/0004-telemetry-abstraction.md`](../decisions/0004-telemetry-abstraction.md) — the TelemetrySource trait.
- [`../decisions/0010-input-architecture.md`](../decisions/0010-input-architecture.md) — phone does the math, PC just executes.
- [`../decisions/0011-hidmaestro-virtual-gamepad.md`](../decisions/0011-hidmaestro-virtual-gamepad.md) — HIDMaestro, not ViGEmBus.
