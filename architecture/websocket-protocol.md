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
- **Subprotocol:** `simracing.controller.v1`. The client sets it on the `Sec-WebSocket-Protocol` header; the server validates.

## Framing

A WebSocket message = one protocol frame. **WebSocket already provides framing, so we don't add a length prefix** — we just define the contents of each message.

### Wire layout for binary messages

| Offset | Size | Field | Notes |
| --- | --- | --- | --- |
| 0 | 1 | `type` | Frame type tag. See [frame catalog](#frame-catalog). |
| 1 | 1 | `versionMajor` | Protocol major version. |
| 2 | 1 | `versionMinor` | Protocol minor version. |
| 3+ | N | `payload` | Type-specific binary payload. |

Initial version: `versionMajor=1`, `versionMinor=0`. The PC's `PairAck` tells the phone the agreed version.

### Wire layout for text messages (control plane only)

JSON payload, UTF-8. Used for the handshake, errors, and rare control operations. **Not** used on the hot path.

```json
{
  "type": "PairAck",
  "version": "1.0",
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
| **InputEventBatch** | `0x01` | phone → PC | binary | Batched pointer / button events. |
| **InputStateSnapshot** | `0x03` | phone → PC | binary | Full state, used on reconnect. |
| **HeartbeatPing** | `0x10` | phone → PC | binary | Liveness + latency. |
| **TelemetryFrame** | `0x21` | PC → phone | binary | Full telemetry snapshot. |
| **TelemetryDelta** | `0x22` | PC → phone | binary | Changed fields only (v2). |
| **HeartbeatPong** | `0x30` | PC → phone | binary | Ping response + measured latency. |
| **HapticEvent** *(v2)* | `0x80` | PC → phone | binary | Trigger a haptic pattern on the phone. |

## Hot path: input frames

Phone sends `InputEventBatch` at touch rate (60–120Hz). Each frame is a batch of up to 16 events, all touched since the last send.

```
Type byte:  0x01
Version:    0x01 0x00
Count:      1 byte (0-16)
Events:     N × 9 bytes each (see below)
```

### Event encoding (9 bytes)

| Offset | Size | Field | Notes |
| --- | --- | --- | --- |
| 0 | 2 | `controlId` | Big-endian u16. Matches the `id` in the active layout. |
| 2 | 1 | `kind` | 0=button (digital), 1=axis-1d, 2=axis-2d, 3=wheel-rot. |
| 3 | 4 | `value` | IEEE 754 float. For button, 0.0 or 1.0. For axis-1d, -1.0 to 1.0. For axis-2d, magnitude. For wheel-rot, signed delta degrees. |
| 7 | 2 | `seq` | Monotonic per-control sequence number (wraps at 65535). For delta detection. |

Per-frame size for 4 events: `1 + 2 + 1 + (4 × 9) = 40 bytes`. At 120Hz: 4.8KB/s. Trivial.

### Wheel rotation event

Wheel rotation is sent as **signed delta degrees**, not absolute. This makes spring-back math the phone's problem (it tracks its own wheel angle) and keeps the wire format compact. The PC accumulates deltas into an absolute `LX` axis value per the active layout's `behavior.maxRotation` and `curve`.

### `InputStateSnapshot` (reconnect recovery)

```
Type byte:  0x03
Version:    0x01 0x00
Count:      1 byte
Events:     one full snapshot per active control (not deltas)
```

Used when the phone reconnects after a drop and wants the PC to resync without jumping. Each event uses the same 9-byte shape but with the absolute current value.

## Hot path: telemetry frames

PC sends `TelemetryFrame` at the game's telemetry rate (60Hz for Forza). Compact, fixed-shape, all fields present (use `0` or `0xFF` for "not reported").

```
Type byte:  0x21
Version:    0x01 0x00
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
Version:    0x01 0x00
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
  "version": "1.0",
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
  "layoutVersion": "1.0.0",
  // The full layout, in case the PC doesn't have it cached
  "layout": { ...layout file contents... }
}
```

Sending the full layout in `LayoutActivate` makes the protocol stateless from the PC's side — it doesn't need to know where the layout came from. For v1 with bundled pre-built layouts, the PC could just look up by `layoutId`. For v2 with user-downloaded layouts, the full payload is what the PC needs.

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
  Active --> Active: input + telemetry + heartbeat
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
  participant Ph as Phone
  participant PC as PC Relay
  participant Ga as Forza

  Ph->>PC: WS upgrade (Subprotocol: simracing.controller.v1)
  Ph->>PC: Pair (JSON, text)
  alt token valid
    PC-->>Ph: PairAck (JSON, text)
  else token invalid / expired
    PC-->>Ph: PairReject (JSON, text)
    PC->>Ph: WS close
  end

  loop while user drives
    Ph->>PC: InputEventBatch (binary, ~40 bytes)
    PC->>PC: apply layout mapping + curve
    PC->>Ga: XInput via ViGEmBus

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

Phone maintains a `lastSeenSeq` per active control. On WS drop:

1. Phone attempts reconnect with exponential backoff: 100ms, 250ms, 500ms, 1s, 2s, 5s, then 10s capped. Gives up after 30s.
2. On reconnect, phone re-opens WS and re-sends `Pair` (token may be expired — re-scan QR if so).
3. If `PairAck` succeeds, phone sends `InputStateSnapshot` with absolute current values for every active control. PC resets its accumulator to those values.
4. PC resumes sending `TelemetryFrame` from the next available frame (no need to backfill — telemetry is "now," not a stream).

If reconnection fails after 30s, the phone shows a "Reconnect" overlay with a "Re-scan QR" button. Local control is suspended.

## Backpressure

The protocol is **dataloss-tolerant by design** on the hot path. Specifically:

- **Input events**: phone coalesces multiple touch events per frame into a single `InputEventBatch`. If the WS is saturated, the phone drops intermediate events and keeps only the latest per control. The PC uses `seq` to detect gaps and surfaces a "frame drop" warning in the UI.
- **Telemetry**: PC always sends the latest `TelemetryFrame`. Older frames are dropped. Phone doesn't need historical telemetry for rendering.
- **Heartbeat**: drop-tolerant. If a pong is missed, the latency indicator goes red but the connection stays.

We never apply TCP-level flow control or block the sender. The hot path's design is: "send the latest truth, drop the rest."

## Security

- **Auth**: pairing token (128-bit) in the `Pair` frame, validated by PC. Token is single-use, ~5 min lifetime, scoped to the local network (see [`./pairing-and-auth.md`](./pairing-and-auth.md)).
- **Transport encryption**: optional in v1 (LAN is the v1 case). `wss://` when crossing untrusted networks.
- **Per-session key**: derived from the pairing token via HKDF, used to MAC each binary frame. 4 bytes of truncated HMAC-SHA256 at the tail of each binary frame. Dropped frames on MAC failure.
- **Replay protection**: monotonic per-control `seq` numbers in input events. PC rejects `seq` values older than the most recent one for the same control. Defends against a malicious replier.

The MAC adds 4 bytes per frame. Total hot-path size: 40 + 4 = 44 bytes per input batch, 50 + 4 = 54 bytes per telemetry frame. Still trivial.

## Worked examples (binary, hex + annotated)

### `InputEventBatch` — 2 events, wheel + brake

```
Offset  Bytes                Field          Value
0       01                   type           InputEventBatch
1       01                   versionMajor   1
2       00                   versionMinor   0
3       02                   count          2 events
--- event 1 (wheel rotation) ---
4-5     00 01                controlId      1 (wheel)
6       03                   kind           wheel-rot
7-10    00 00 DC 80          value          -0.1 degrees delta (IEEE 754)
11-12   00 2A                seq            42
--- event 2 (brake press) ---
13-14   00 02                controlId      2 (brake)
15      01                   kind           axis-1d
16-19   3F 4C CC CD          value          0.8 (80% brake)
20-21   00 07                seq            7
--- MAC (4 bytes, omitted in this example) ---
```

Total: 22 bytes. At 120Hz: 2.6KB/s. Tiny.

### `TelemetryFrame` — car in 4th gear at 180 km/h

```
Offset  Bytes                Field          Value
0       21                   type           TelemetryFrame
1-2     01 00                version        1.0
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
- For 120Hz input: spawn a dedicated task that batches events from the input channel and flushes every 8ms. Use `tokio::time::interval` as the tick.
- For 60Hz telemetry: the Forza UDP listener pumps into an mpsc channel; the WS task forwards.

### Dart (phone app)

- Use `web_socket_channel` package (already in the Flutter dep list).
- Binary messages read with `ByteData` for the fixed fields, then the variable tail.
- Text messages parsed with `dart:convert` `jsonDecode`.
- For 120Hz input: collect pointer events in a `StreamController`, batch every 8ms.
- Don't do per-frame allocation — reuse a single `ByteData` buffer.

## TBDs for the user

- **Session resumption window** — how long after a drop can the phone resume without a full re-pair? Current sketch: 30 seconds. Too short? Too long?
- **Per-control `seq` wrap** — 16-bit wraps at 65535. At 120Hz that's ~9 minutes per wrap, which is fine. But if we ever go to 1000Hz, it's ~1 minute. Bump to 32-bit now, or stay 16-bit?
- **MAC algorithm** — 4 bytes of truncated HMAC-SHA256 is fast and tight. SHA-256 is standard; switching to BLAKE3 would be faster on both sides. Worth it for v1?
- **`HapticEvent` design** — out of v1 scope per the user's call, but should the v1 spec reserve the frame type and a payload shape so v2 can land without a protocol bump? Reservation is cheap; redesign is not.
- **Backpressure telemetry** — when frames drop, do we surface that to the user in the UI? "5% frames dropped" indicator, or just keep it in logs?
