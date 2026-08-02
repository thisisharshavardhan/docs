---
title: WebSocket Protocol Envelope
status: active
last-updated: 2026-08-01
---

# WebSocket Protocol Envelope

The wire format that runs over the WebSocket between the phone app and the PC relay. This is the hot path — every touch event, every telemetry frame, every heartbeat during a race goes through this protocol. The latency budget is <20ms one-way; the design is shaped by that constraint.

> **Companion docs:**
> - [`./layout-file-format.md`](./layout-file-format.md) — what the controls mean
> - [`./data-flow.md`](./data-flow.md) — pairing and play scenarios
> - [`./pairing-and-auth.md`](./pairing-and-auth.md) — how the WebSocket itself is opened
>
> **Architecture decision**: the phone is the controller; the PC is a transparent bridge. The phone sends final `GamepadState`; the PC submits it byte-for-byte to HIDMaestro (see [decision 0011](../decisions/0011-hidmaestro-virtual-gamepad.md)). See [`../decisions/0010-input-architecture.md`](../decisions/0010-input-architecture.md).

## Design goals

- **Sub-20ms one-way latency** phone-to-game. Frames are tiny, parse is O(1), no JSON-on-hot-path.
- **Bounded jitter.** Steady-state is binary frames of a known size; no allocation, no GC.
- **Forward-compatible.** New frame types and optional fields without breaking old apps.
- **Reconnectable.** Mid-session drops are recoverable without a full re-pair, when possible.
- **Cross-language.** Simple enough to implement in Rust (`tokio`) and Dart (`dart:io`) without codegen.

## Transport: WebSocket

WebSocket gives us bidirectional, message-oriented, ordered, reliable streams over a single TCP connection. It supports both text and binary messages; we use both.

- **Plain `ws://`** on local network (LAN pairing is the v1 case). The pairing token in the `Pair` frame is the auth.
- **`wss://`** when crossing untrusted networks (future: cloud relay). TLS is the WebSocket library's problem, not ours.
- **Subprotocol:** `simracing.controller.v2`. The client sets it on the `Sec-WebSocket-Protocol` header; the server validates.

## Framing

A WebSocket message = one protocol frame. **WebSocket already provides framing, so we don't add a length prefix** — we just define the contents of each message.

### Wire layout for binary messages

| Offset | Size | Field | Notes |
| --- | --- | --- | --- |
| 0 | 1 | `type` | Frame type tag. See [frame catalog](#frame-catalog). |
| 1 | 1 | `versionMajor` | Protocol major version. |
| 2 | 1 | `versionMinor` | Protocol minor version. |
| 3+ | N | `payload` | Type-specific binary payload. |

Initial version: `versionMajor=2`, `versionMinor=0`. The PC's `PairAck` tells the phone the agreed version. v2 is the "phone does the math" redesign — v1 was the "PC does the math" design that we reversed before any implementation shipped.

### Wire layout for text messages (control plane only)

JSON payload, UTF-8. Used for the handshake, errors, and rare control operations. **Not** used on the hot path.

```json
{
  "type": "PairAck",
  "version": "2.0",
  "sessionId": "01HXY...",
  "capabilities": { ... },
  "layouts": [ ... ]
}
```

`type` matches the binary frame type tags where the messages have a binary counterpart; types that are text-only are in the 0x80–0xFF range.

## Frame catalog

| Type | Hex | Direction | Encoding | Purpose |
| --- | --- | --- | --- | --- |
| **Pair** | `0x40` | phone → PC | text | Initial handshake, carries the pairing token. |
| **PairAck** | `0x41` | PC → phone | text | Agreed version, session ID, capabilities, installed layouts. |
| **PairReject** | `0x42` | PC → phone | text | Token invalid, version mismatch, etc. |
| **SessionClose** | `0x43` | both | text | Polite close. |
| **CapabilityQuery** | `0x50` | phone → PC | text | Ask what games / layouts are available. |
| **CapabilityResponse** | `0x51` | PC → phone | text | The answer. |
| **LayoutActivate** | `0x62` | phone → PC | text | Activate a layout by ID. |
| **LayoutActivated** | `0x63` | PC → phone | text | Ack. |
| **LayoutDeactivate** | `0x64` | phone → PC | text | Revert to no-layout (idle). |
| **Error** | `0x70` | both | text | Code + human message. |
| **Warning** | `0x71` | both | text | Non-fatal issue. |
| **GamepadState** | `0x01` | phone → PC | binary | Final gamepad state (buttons, triggers, sticks). Phone has already applied layout, curves, deadzones. |
| **HeartbeatPing** | `0x10` | phone → PC | binary | Liveness + latency. |
| **TelemetryFrame** | `0x21` | PC → phone | binary | Full telemetry snapshot. |
| **TelemetryDelta** | `0x22` | PC → phone | binary | Changed fields only (v2). |
| **HeartbeatPong** | `0x30` | PC → phone | binary | Ping response + measured latency. |
| **HapticEvent** *(v2)* | `0x80` | PC → phone | binary | Trigger a haptic pattern on the phone. |

> **Removed in v2**: `InputEventBatch` (0x01) and `InputStateSnapshot` (0x03). The phone no longer sends raw input events; it sends the final `GamepadState` every frame. There's no "snapshot" type because every frame is already a complete snapshot.

## Hot path: input frames

The phone applies the layout, curves, deadzones, and all controller logic on its side. The result is a final `GamepadState` — the exact state the game should see. The phone sends this state to the PC, which submits it to HIDMaestro without modification. (See [decision 0010](../decisions/0010-input-architecture.md) for the rationale.)

```
Type byte:    0x01
Version:      0x02 0x00
Buttons:      2 bytes (u16, XInput button bitmask)
LT:           1 byte (u8, 0-255)
RT:           1 byte (u8, 0-255)
LX:           2 bytes (i16, -32768 to 32767, normalized to ±1.0)
LY:           2 bytes (i16)
RX:           2 bytes (i16)
RY:           2 bytes (i16)
Seq:          2 bytes (u16, monotonic, for drop detection)
```

Per-frame size: 14 bytes (3 header + 11 data). At 120Hz: 1.7KB/s. Trivial.

### Button bitmask (XInput standard)

```
0x0001  DPAD_UP
0x0002  DPAD_DOWN
0x0004  DPAD_LEFT
0x0008  DPAD_RIGHT
0x0010  START
0x0020  BACK
0x0040  LEFT_THUMB
0x0080  RIGHT_THUMB
0x0100  LB
0x0200  RB
0x1000  A
0x2000  B
0x4000  X
0x8000  Y
```

Matches the XInput `GAMEPAD` struct exactly. The PC can submit this state to HIDMaestro without any translation.

### Why the phone does the math (decision 0010)

The original design had the PC doing layout binding, curve math, and wheel accumulation. We reversed that: the phone is the controller, the PC is a transparent bridge. Reasons:

- **Single source of truth** for controller logic. Updates to layouts / curves / control kinds only need a phone release.
- **PC is smaller, simpler, more stable.** Roughly 40% of the Rust code goes away.
- **Layout editor is WYSIWYG.** The v2 editor on the phone sees exactly what the phone sends.
- **Latency is slightly lower** in some paths — no round-trip math.
- **PC could be open-sourced or replaced** without losing functionality.

See [decision 0010](../decisions/0010-input-architecture.md) for the full analysis.

## Hot path: telemetry frames

PC sends `TelemetryFrame` at the game's telemetry rate (60Hz for Forza). Compact, fixed-shape, all fields present (use `0` or `0xFF` for "not reported").

```
Type byte:  0x21
Version:    0x02 0x00
Timestamp:  8 bytes (u64, nanoseconds since PC monotonic clock origin)
Speed:      2 bytes (i16, km/h × 100, -32768 for reverse)
Rpm:        2 bytes (u16, RPM)
MaxRpm:     2 bytes (u16)
Gear:       1 byte  (i8, -1=reverse, 0=neutral, 1-9=forward)
Throttle:   1 byte  (u8, 0-255)
Brake:      1 byte  (u8, 0-255)
Clutch:     1 byte  (u8, 0-255, 255 if not reported)
Steering:   2 bytes (i16, -32768 to 32767, normalized to ±1.0)
GLong:      2 bytes (i16, g × 1000)
GLat:       2 bytes (i16, g × 1000)
GVert:      2 bytes (i16, g × 1000)
TireTemp:   4 bytes (4 × u8, front-left, front-right, rear-left, rear-right; 0-255 mapped from real °C)
TireSlip:   4 bytes (4 × u8, 0-255, 255=full lock)
FuelLevel:  1 byte  (u8, 0-255)
Lap:        1 byte  (u8, current lap number, 0 if not in a race)
Position:   1 byte  (u8, 0 if unknown)
Flags:      1 byte  (bitfield: bit0=green, bit1=yellow, bit2=red, bit3=checkered, bit4=blue, bit5=SC)
LapTimeMs:  4 bytes (u32, current lap time in ms)
BestLapMs:  4 bytes (u32, best lap time in ms, 0 if not set)
```

Per-frame size: 50 bytes. At 60Hz: 3KB/s. Trivial.

Fields the layout's `gameBinding.requiredCapabilities` declares but the game doesn't expose are reported as `0` or `0xFF` per their type. The renderer hides the widget gracefully.

### `TelemetryDelta` (v2)

Only changed fields. Saves bandwidth on games with rich telemetry where most fields are stable. v2 uses this for the editor's live preview when running on cellular.

## Hot path: heartbeat

5Hz. Used to measure latency and detect dead connections.

```
Type byte:  0x10 (ping) or 0x30 (pong)
Version:    0x02 0x00
Timestamp:  8 bytes (u64, ns)
Echo:       8 bytes (u64, the timestamp from the original ping)
```

Round-trip time = `now - Echo`. Rolling average over the last 8 pings is shown in the phone UI's connection indicator.

## Cold path: control plane (text JSON)

Text messages use a `type` field matching the binary frame type tags. Examples follow.

### `Pair` (phone → PC)

```json
{
  "type": "Pair",
  "token": "abc123...128-bit-base64url",
  "clientInfo": {
    "app": "ios" | "android",
    "appVersion": "1.0.0",
    "device": "iPhone15,3"
  }
}
```

### `PairAck` (PC → phone)

```json
{
  "type": "PairAck",
  "version": "2.0",
  "sessionId": "01HXY...",
  "serverInfo": {
    "appVersion": "1.0.0",
    "gitSha": "deadbeef"
  },
  "capabilities": {
    "supportedGames": ["forza-horizon-5", "forza-motorsport-2023"],
    "supportedInputs": ["xinput"],
    "telemetryDrivers": ["forza-udp"],
    "maxTouchRateHz": 120,
    "maxTelemetryRateHz": 60
  },
  "layouts": [
    { "id": "forza-default", "version": "1.0.0", "name": "Forza Default" }
  ]
}
```

### `LayoutActivate` (phone → PC)

```json
{
  "type": "LayoutActivate",
  "layoutId": "forza-default",
  "layoutVersion": "1.0.0"
}
```

Note: v2's `LayoutActivate` no longer sends the full layout in the message body. The PC only needs to know which layout is active for `PairAck.capabilities.layouts` listing — the layout execution happens entirely on the phone. The PC tracks the active ID for logging and compatibility-matrix purposes.

### `Error` (both directions)

```json
{
  "type": "Error",
  "code": "PAIR_REJECTED" | "VERSION_MISMATCH" | "PROTOCOL_ERROR" | "LAYOUT_INVALID" | "INTERNAL",
  "message": "human-readable detail",
  "fatal": true
}
```

`fatal: true` means the connection will close after sending.

## Connection state machine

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

`Pairing` is the brief window between WebSocket upgrade and `PairAck`. The PC closes the socket if `Pair` doesn't arrive within 5 seconds (prevents open-relay abuse).

## Sequence: pair, then play

```mermaid
sequenceDiagram
  autonumber
  participant Ph as Phone
  participant PC as PC Relay
  participant Ga as Forza

  Ph->>PC: WS upgrade (Subprotocol: simracing.controller.v2)
  Ph->>PC: Pair (JSON, text)
  alt token valid
    PC-->>Ph: PairAck (JSON, text)
  else token invalid / expired
    PC-->>Ph: PairReject (JSON, text)
    PC->>Ph: WS close
  end

  loop while user drives
    Ph->>Ph: touch + sensor → layout engine → curves → final state
    Ph->>PC: GamepadState (binary, 14 bytes)
    PC->>PC: submit to HIDMaestro (no transformation)
    PC->>Ga: XInput via HIDMaestro

    Ga-->>PC: UDP telemetry
    PC->>PC: parse + normalize
    PC->>Ph: TelemetryFrame (binary, 50 bytes)
    Ph->>Ph: render RPM / gear / speed
  end

  loop 5Hz
    Ph->>PC: HeartbeatPing
    PC-->>Ph: HeartbeatPong
  end

  Ph->>PC: SessionClose
  PC->>Ph: WS close
```

## Reconnection

The phone tracks its own state. On WS drop:

1. Phone attempts reconnect with exponential backoff: 100ms, 250ms, 500ms, 1s, 2s, 5s, then 10s capped. Gives up after 30s.
2. On reconnect, phone re-opens WS and re-sends `Pair` (token may be expired — re-scan QR if so).
3. If `PairAck` succeeds, phone resumes sending `GamepadState` from the next tick. No special "snapshot" frame needed — every `GamepadState` is a complete state.
4. PC submits a neutral `GamepadState` (all buttons 0, all sticks 0) on the first frame after re-pair, then immediately takes whatever the phone sends.

If reconnection fails after 30s, the phone shows a "Reconnect" overlay with a "Re-scan QR" button. Local control is suspended.

## Backpressure

The protocol is **dataloss-tolerant by design** on the hot path. Specifically:

- **Input events**: the phone coalesces multiple touch events per frame into a single `GamepadState`. If the WS is saturated, the phone sends only the latest state. The PC uses `seq` to detect gaps and surfaces a "frame drop" warning in the UI.
- **Telemetry**: PC always sends the latest `TelemetryFrame`. Older frames are dropped. Phone doesn't need historical telemetry for rendering.
- **Heartbeat**: drop-tolerant. If a pong is missed, the latency indicator goes red but the connection stays.

We never apply TCP-level flow control or block the sender. The hot path's design is: "send the latest truth, drop the rest."

## Security

- **Auth**: pairing token (128-bit) in the `Pair` frame, validated by PC. Token is single-use, ~5 min lifetime, scoped to the local network (see [`./pairing-and-auth.md`](./pairing-and-auth.md)).
- **Transport encryption**: optional in v1 (LAN is the v1 case). `wss://` when crossing untrusted networks.
- **Per-session key**: derived from the pairing token via HKDF, used to MAC each binary frame. 4 bytes of truncated HMAC-SHA256 at the tail of each binary frame. Dropped frames on MAC failure.
- **Replay protection**: monotonic per-frame `seq` numbers. PC rejects `seq` values older than the most recent one. Defends against a malicious replier.

The MAC adds 4 bytes per frame. Total hot-path size: 14 + 4 = 18 bytes per `GamepadState`, 50 + 4 = 54 bytes per `TelemetryFrame`. Still trivial.

## Worked examples (binary, hex + annotated)

### `GamepadState` — driving forward, full throttle

This is what the phone sends *after* the layout engine, curves, and deadzones have all been applied. The PC receives this and submits it byte-for-byte to HIDMaestro.

```
Offset  Bytes                Field          Value
0       01                   type           GamepadState
1       02                   versionMajor   2
2       00                   versionMinor   0
3-4     00 00                buttons        0 (no buttons pressed)
5       00                   lt             0 (no brake)
6       FF                   rt             255 (full throttle)
7-8     00 00                lx             0 (steering centered)
9-10    00 00                ly             0
11-12   00 00                rx             0
13-14   00 00                ry             0
15-16   00 2A                seq            42
--- MAC (4 bytes, omitted) ---
```

Total: 17 bytes (3 header + 14 data). At 120Hz: 2.0KB/s. Tiny.

Note: this is a *post-layout, post-curve* state. The phone has already applied the layout binding, the exponential curve on the throttle pedal, and the wheel rotation math. The PC receives this state and submits it byte-for-byte to HIDMaestro.

### `TelemetryFrame` — car in 4th gear at 180 km/h

```
Offset  Bytes                Field          Value
0       21                   type           TelemetryFrame
1-2     02 00                version        2.0
3-10    00 00 00 00 02 A5    timestamp      ~44.4M ns (44.4ms, end of one 60Hz frame)
        8B 40                               (continued, little-endian u64)
11-12   70 80                speed          0x7080 = 28800 → 288.00 km/h
13-14   1F A0                rpm            0x1FA0 = 8100
15-16   1F 40                maxRpm         0x1F40 = 8000
17      04                   gear           4
18      FF                   throttle       255 (100%)
19      00                   brake          0
20      FF                   clutch         255 (n/a, saturated)
21-22   00 00                steering       0.0 (straight)
23-24   00 0A                gLong          10 → 0.010g
25-26   FF F6                gLat           -10 → -0.010g
27-28   00 32                gVert          50 → 0.050g
29      80                   tireTempFL     128 (~80°C in our mapping)
30      85                   tireTempFR     133
31      92                   tireTempRL     146
32      88                   tireTempRR     136
33      7F                   tireSlipFL     127/255 (~50%)
34      80                   tireSlipFR     128
35      00                   tireSlipRL     0
36      00                   tireSlipRR     0
37      C0                   fuelLevel      192/255 (~75%)
38      03                   lap            3
39      02                   position       2nd
40      01                   flags          bit0 (green flag)
41-44   00 02 49 60          lapTimeMs      150000 (2:30.000)
45-48   00 02 45 60          bestLapMs      148320 (2:28.320)
--- MAC (4 bytes, omitted) ---
```

Total: 53 bytes. At 60Hz: 3.2KB/s.

## Implementation notes

### Rust (PC relay)

- Use `tokio-tungstenite` for the WebSocket.
- Use `tokio_util::codec::Framed` for the binary stream with a custom `Decoder` that splits each WebSocket binary message into `(type, version, payload)`.
- Text messages get parsed as JSON via `serde_json`.
- For 60-120Hz `GamepadState` receive: just call `HidMaestroGamepad::submit_state(&gamepad_state)` on each frame. No batching, no math.
- For 60Hz telemetry: the Forza UDP listener pumps into an mpsc channel; the WS task forwards.

### Dart (phone app)

- Use `web_socket_channel` package (already in the Flutter dep list).
- Binary messages read with `ByteData` for the fixed fields, then the variable tail.
- Text messages parsed with `dart:convert` `jsonDecode`.
- For 60-120Hz `GamepadState` send: collect touch events in a `StreamController`, batch every 8ms, compute the final gamepad state via the layout engine, send.
- The layout engine is pure Dart: file format parser, binding resolver, curve math, deadzone math, wheel accumulator, pedal pressure mapper.

## TBDs for the user

- **Session resumption window** — how long after a drop can the phone resume without a full re-pair? Current sketch: 30 seconds. Too short? Too long?
- **`seq` wrap** — 16-bit wraps at 65535. At 120Hz that's ~9 minutes per wrap, which is fine. Bump to 32-bit now, or stay 16-bit? Note: the seq is now per-frame (not per-control), since the phone sends the full gamepad state every frame.
- **MAC algorithm** — 4 bytes of truncated HMAC-SHA256 is fast and tight. SHA-256 is standard; switching to BLAKE3 would be faster on both sides. Worth it for v1?
- **`HapticEvent` design** — out of v1 scope per the user's call, but should the v1 spec reserve the frame type and a payload shape so v2 can land without a protocol bump? Reservation is cheap; redesign is not.
- **Backpressure telemetry** — when frames drop, do we surface that to the user in the UI? "5% frames dropped" indicator, or just keep it in logs?
- **Delta updates** — v1 sends the full `GamepadState` every frame (14 bytes). v2 could send deltas (only changed fields) to reduce bandwidth. Not a v1 priority, but worth designing the codec to be extensible.
- **Phone → PC "release" frame** — when the phone disconnects, should it send a final frame with neutral state (all buttons 0, all sticks 0) so the game returns to idle? The PC could also detect WS close and synthesize a neutral state itself. Tradeoff.
