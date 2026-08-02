---
title: System Architecture — Data Flow
status: draft
last-updated: 2026-08-01
---

# Data Flow

Three scenarios cover ~all the data motion in the system: **pairing**, **play**, and **layout sync**. Cold paths (auth, layout download, updates) are sketched briefly at the end.

> **Status:** Sequence shapes are firm. The exact WebSocket message envelope is now documented in [`./websocket-protocol.md`](./websocket-protocol.md) (v2.0 — phone does the math, PC just executes).

## Scenario 1 — Pairing (first-time)

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant Ph as Phone
  participant PC as PC Relay
  participant Be as Backend

  U->>PC: launch app
  PC->>PC: gen short-lived token T (~5 min)
  PC->>PC: start WS server on local port
  PC-->>U: show QR (URL + T)
  U->>Ph: scan QR
  Ph->>Ph: parse URL + T
  Ph->>PC: WS connect + auth frame (T)
  PC->>PC: validate T (whitelist, not expired, LAN scope)
  alt phone is logged in
    Ph->>Be: POST /pair (T + user auth)
    Be-->>Ph: account-bound session key
    Note over Ph,PC: uses account-bound key
  else anonymous
    Note over Ph,PC: local + anonymous session
  end
  PC-->>Ph: ack + session key
  Note over Ph,PC: paired - input + telemetry streams open
```

**Key properties:**

- Token is **short-lived** (~5 minutes), scoped to the local network, single-use.
- PC keeps a whitelist of recently-issued tokens; everything else is rejected.
- If the user is logged in on the phone, the phone can pre-emptively exchange the token with the backend to get an account-bound session.
- If the user is **not** logged in, the pairing still works. The user can play without an account. Cloud features (community layouts, sync) are gated on login.

## Scenario 2 — Play (the hot path)

This is the steady-state loop while the user is driving. Everything here is local — no backend in the loop. The phone is the controller; the PC is a transparent bridge (per [decision 0010](../decisions/0010-input-architecture.md)).

```mermaid
sequenceDiagram
  autonumber
  participant Ph as Phone
  participant PC as PC Relay
  participant Ga as Forza

  loop 60-120 Hz (touch rate)
    Ph->>Ph: touch + sensor events
    Ph->>Ph: layout engine — binding, curves, deadzones, wheel accumulator
    Ph->>Ph: compute final GamepadState
    Ph->>PC: GamepadState (binary frame, 14 bytes)
    PC->>PC: submit to HIDMaestro (no transformation)
    PC->>Ga: XInput submit (via HIDMaestro driver)
  end

  loop 60 Hz (game-side telemetry rate)
    Ga-->>PC: UDP telemetry packet (Forza Data Out)
    PC->>PC: parse sled + normalize to TelemetryFrame
    PC->>Ph: telemetry frame (binary)
    Ph->>Ph: render RPM bar, gear, speed, tires
  end

  loop 5 Hz
    Ph->>PC: heartbeat / keep-alive
    PC-->>Ph: pong + measured latency
  end
```

**Key properties:**

- **The phone is the controller.** All layout binding, curve math, deadzone handling, wheel accumulation, and pedal pressure mapping happens on the phone. The phone emits the final `GamepadState`.
- **The PC is a transparent bridge.** It receives `GamepadState` and submits it byte-for-byte to HIDMaestro. No translation. No math. No layout knowledge.
- **Two unidirectional streams** over a single WebSocket: phone→PC for `GamepadState`, PC→phone for `TelemetryFrame`. Bidirectional WS is fine; the streams are just logically separate.
- **`GamepadState` frames** are emitted at touch rate — up to 120Hz on modern phones, usually throttled to 60–120Hz before send. Each frame is 14 bytes; at 120Hz that's 1.7KB/s.
- **`TelemetryFrame` frames** arrive at the game-side rate (60Hz for Forza). Each frame is 50 bytes; at 60Hz that's 3KB/s.
- **Heartbeat** is a separate, low-rate stream for connection liveness and latency measurement.
- **Latency budget:** phone-to-game <20ms median. We will publish this number.

## Scenario 3 — Layout sync (cold path)

```mermaid
sequenceDiagram
  autonumber
  participant Ph as Phone (editor, v2)
  participant Be as Backend
  participant PC as PC Relay

  Note over Ph: user creates / edits layout (v2)
  Ph->>Be: POST /layouts
  Be-->>Ph: 201 + layout_id

  Note over PC: at next pair, or on demand
  PC->>Be: GET /layouts?active=1
  Be-->>PC: active layouts (blob + metadata)
  PC->>PC: cache locally for hot path

  Note over PC,Be: no further traffic until layout changes
```

**Key properties:**

- Layouts are authored on the phone, stored on the backend, **downloaded by the PC** at pair-time.
- In v1, layouts are pre-built and shipped in the phone app. Sync is for v2's community features.
- The PC keeps a local cache of active layouts so a backend outage does not break the controller.

## Cold paths (sketch only)

| Path | Frequency | Latency tolerance |
| --- | --- | --- |
| Phone login / token refresh | Per session | <500ms |
| PC first-run device registration | Once | <1s |
| PC auto-update check | Daily | <2s |
| Crash report upload | On crash | Best effort |
| Telemetry / analytics | Batched, every N minutes | Best effort |

None of these are on the hot path. They can be slow, queued, and retried.

## Failure modes the system must handle

- **Phone loses Wi-Fi mid-race** → graceful overlay, last-known state held, reconnect when network returns.
- **PC relay crashes** → virtual gamepad releases cleanly, phone shows a "controller disconnected" overlay, user can quit the game without phantom input.
- **Forza not running** → telemetry stream is empty; phone UI shows a "no game detected" state. Input still works (the user can alt-tab and play, or test the layout).
- **Backend down** → hot path is unaffected. Cold paths queue and retry.
- **User opens the phone app before installing the PC relay** → app explains, deep-links to PC relay download.

## What's TBD in this doc

- Whether the QR URL is a custom scheme, a Universal Link, or plain HTTPS. (The WebSocket message envelope and reconnection strategy have been moved to [`./websocket-protocol.md`](./websocket-protocol.md) — they're no longer TBD here.)
