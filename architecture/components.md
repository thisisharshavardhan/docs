---
title: System Architecture — Components
status: draft
last-updated: 2026-08-01
---

# Components

What each of the three components owns, and what it does **not** own. Boundary discipline is what makes the system extensible.

## PC Relay (Rust, Windows)

### Owns

- **Virtual Xbox 360 controller** via **HIDMaestro** (UMDF2 user-mode). Owns the driver's lifecycle (install on first run, update, uninstall on app removal). See [decision 0011](../decisions/0011-hidmaestro-virtual-gamepad.md).
- **Local WebSocket server** that the phone connects to over the LAN. Owns the port, the protocol, the handshake.
- **QR code generator** that encodes a one-time pairing token + the local address.
- **Pairing token validation** — short-lived, scoped to the local network, optionally exchanged with the backend for account-bound pairing.
- **Gamepad state submitter** — receives `GamepadState` frames from the phone and submits them byte-for-byte to HIDMaestro. **No translation, no math — just forwards** (per [decision 0010](../decisions/0010-input-architecture.md) and [decision 0011](../decisions/0011-hidmaestro-virtual-gamepad.md)).
- **Forza telemetry listener** (v1) — UDP socket on `127.0.0.1:5300`, parses the Forza "sled" packet, normalizes to `TelemetryFrame`, forwards to the connected phone.
- **Process detection** — knows whether Forza is running, which game is the active layout's target, and surfaces that to the phone so the UI can show the right state.
- **Auto-update** — a small, signed updater. The driver update is a separate, more careful flow.
- **Crash safety** — if it dies mid-game, the virtual gamepad must release cleanly so the user is not stuck with a phantom controller. Sends a neutral gamepad state on disconnect.
- **Tray UI** — minimal. Show status, current game, latency. Almost no settings.

### Does **not** own

- Account storage (backend's job).
- Layout file format interpretation, binding resolution, curve math, deadzone handling, wheel accumulator, pedal pressure mapper (all phone's job — see [decision 0010](../decisions/0010-input-architecture.md)).
- Layout content storage (backend's job for the metadata index; phone's job for the active layout).
- Rendering or visualization of anything (phone's job).
- Game logic (the game's job).

### Constraints

- **Memory (RSS):** <30MB at idle, <60MB during a session.
- **CPU:** <0.5% at idle, <3% during a session (60–120 Hz GamepadState, 60 Hz telemetry) on a modern dual-core.
- **Install size:** <25MB total (binary + HIDMaestro user-mode artifacts + driver install).
- **Cold start:** <2 seconds to "ready to pair" state.
- **Single binary.** No external runtime. No Electron. No Node. No kernel driver. (HIDMaestro is user-mode; we don't ship a `.sys` file.)

These numbers are realistic for the new stack (tokio + tokio-tungstenite + HIDMaestro + bytemuck zero-copy on the hot path) — see [`./pc-tech-stack.md`](./pc-tech-stack.md#performance-budget) for the derivation and the benchmarking plan that will verify them.

## Phone App (Flutter, iOS + Android)

### Owns

- **The controller UI** — the wheel, pedals, paddles, buttons, HUD. The thing the user actually touches.
- **Touch and sensor input** — captures pointer events on the wheel/pedals.
- **The entire layout engine** — file format parser, binding resolver (control id → Xbox input), curve math (linear / exponential / bezier), deadzone handling, wheel rotation accumulator (signed-delta → absolute), pedal pressure mapper. **The phone is the controller** (per [decision 0010](../decisions/0010-input-architecture.md)). The phone emits the final `GamepadState` over WebSocket.
- **WebSocket client** to the PC relay. Owns the connection lifecycle, heartbeat, reconnection, latency measurement.
- **Layout library UI** — list, search, download, activate layouts.
- **Tweak UI** (v1) — sensitivity, deadzone, pedal curve, invert, color theme. Per-layout overrides.
- **Layout editor** (v2) — drag, drop, resize, rotate, snap, per-control mapping.
- **QR scanner** for pairing.
- **Account / subscription UI** (calls into backend).
- **Telemetry rendering** — RPM bar, gear indicator, speed, tire temps. All derived from the `TelemetryFrame` stream the PC forwards.
- **Settings storage** — calibration, layout preferences, last-used layout, all on-device first, sync to backend if logged in.

### Does **not** own

- Any direct knowledge of how to read Forza's telemetry. The PC does that.
- Account data. The backend is the source of truth; the phone caches.
- Driver / kernel-level anything.

### Constraints

- **Cold start:** <300ms from app tap to live controller.
- **Input latency:** <20ms one-way phone-to-PC on typical home Wi-Fi.
- **Frame rate:** 60fps sustained for the live controller UI during gameplay.
- **Binary size:** <30MB iOS IPA, <20MB Android APK, as a v1 target.
- **Memory:** <150MB during a session.
- **No background CPU drain** when not in a session.

## Backend (stack TBD)

### Owns (v1)

- **Identity** — email + Google + Apple sign-in. JWT or session token issued to clients.
- **User profile** — display name, avatar, account ID.
- **Layout metadata store** — `layout_id`, author, game, version, visibility (private / public), description, download count, rating. **Not** the binary layout blob in v1; the phone stores layouts locally and the backend indexes them.
- **Telemetry / product analytics** — install counts, session starts, game activations, crash reports.
- **Auto-update channel** for the PC relay. The PC polls for the latest signed build.

### Owns (v2+)

- **Layout marketplace** — upload, browse, search, rate, comment.
- **Subscriptions / payments** (when business model is decided) — likely Stripe.
- **Cloud sync** of layouts, calibration, settings across the user's devices.

### Does **not** own

- Any real-time control. The hot path is phone ↔ PC, full stop.
- Game-specific logic. Layouts reference games by ID; the backend doesn't know what a Forza is.
- Driver distribution (signed with our cert, shipped in the installer).

### Constraints

- **Latency budget for the hot path:** none — it is not on the hot path.
- **Latency budget for cold-path calls:** <500ms p95 for layout metadata, <1s p95 for auth.
- **Uptime target:** 99.5% (it's a cloud-soft service; one-hour outages are not catastrophic).
- **Region:** single region at launch, multi-region only if the user base demands it.

## The contract between them

| Contract | Producer | Consumer | Format (current thinking) |
| --- | --- | --- | --- |
| **Phone ↔ PC WebSocket protocol** | Phone (`GamepadState`), PC (telemetry) | Phone (telemetry), PC (`GamepadState` submit) | Binary, schema-versioned. **v2.0** — phone does the math, PC just executes. See [`./websocket-protocol.md`](./websocket-protocol.md). |
| **Layout file format** | Phone (editor + runtime parser) | Phone (renderer + layout engine) | JSON, versioned, schema-validated. Interpreted entirely by the phone. See [`./layout-file-format.md`](./layout-file-format.md). |
| **Phone ↔ Backend API** | Both | Both | REST or gRPC. **TBD stack.** |
| **PC ↔ Backend API** | Both | Both | Same API as phone. Auth via device token issued at first run. |
| **Forza UDP packet** | Forza | PC | 324 bytes, fixed format. Documented; see [`../research/telemetry-specs.md`](../research/telemetry-specs.md). |
| **HIDMaestro IOCTL** | PC | HIDMaestro driver | C struct. Handled by our Rust FFI binding in `relay-virtual-gamepad::HidMaestroGamepad`. |

The phone-to-PC protocol and the layout file format are the two contracts that most need careful design. Everything else is routine.
