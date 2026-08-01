---
title: Pairing and Auth
status: draft
last-updated: 2026-08-01
---

# Pairing and Auth

How the phone and the PC find each other, trust each other, and stay paired. The auth model for v1 is deliberately minimal — login is for cloud features, not for playing.

> **Status:** High-level design is firm. The exact token format, the QR payload schema, and the account-bound session exchange are TBD. See [`open-questions.md`](../open-questions.md).

## Goals

1. **Pairing takes one QR scan, no typing.** The user never enters an IP, a port, a PIN, or a code.
2. **Pairing works without a login.** A user can download the PC app, install it, scan a QR, and be driving. Login only unlocks cloud features.
3. **Pairing is local-first.** No cloud relay in the hot path. The PC issues tokens; the phone consumes them.
4. **Pairing is safe on hostile networks.** A short-lived, single-use, network-scoped token keeps the attack surface small.

## The pairing flow (v1)

```mermaid
sequenceDiagram
  autonumber
  participant Ph as Phone
  participant PC as PC Relay
  participant Be as Backend

  rect rgb(220, 252, 231)
    Note over PC: PC side (steps 1-4)
    PC->>PC: gen token T (~5 min, 128-bit, single-use)
    PC->>PC: start WS server on local port
    PC-->>Ph: show QR (URL + T)
  end

  rect rgb(219, 234, 254)
    Note over Ph: Phone side (steps 5-7)
    Ph->>Ph: scan QR, parse URL + T
    Ph->>PC: WS connect (RFC 6455) + auth frame with T
  end

  rect rgb(254, 249, 198)
    Note over PC: Validation (steps 8-10)
    PC->>PC: validate T (whitelist, not expired, LAN scope)
    PC-->>Ph: ack + local session key
  end

  opt phone is logged in (optional account upgrade)
    rect rgb(254, 226, 226)
      Ph->>Be: POST /pair (T + user auth)
      Be-->>Ph: account-bound session key
      Note over Ph: swap local key for account-bound key
    end
  end

  Note over Ph,PC: paired - input + telemetry streams open
```

Steps 1–10 are the minimum to play. Steps 11–13 only run if the phone is logged in, and they upgrade the local session to be account-bound (so layout sync, future marketplace purchases, etc. can be tied to the user).

## Token format (sketch)

The token is the secret the QR encodes. Properties:

- **Length:** 128 bits of entropy minimum.
- **Lifetime:** ~5 minutes from issue, single-use, single-connection.
- **Scope:** bound to the PC's local network identifier (interface MAC, hostname, or a random per-launch identifier) so a token cannot be replayed on a different machine.
- **Encoding:** base64url in the QR payload.
- **Rotation:** the PC rotates the token on every fresh "show QR" gesture, so screenshots and stale QRs are harmless.

The full token schema is TBD — see [`open-questions.md`](../open-questions.md). The current sketch:

```
pair://<pc-id>/<ws-url>?t=<token>&v=1
```

Where:

- `<pc-id>` is a stable, human-readable name (e.g. `johns-pc`).
- `<ws-url>` is the WebSocket endpoint (`ws://192.168.1.42:9876/control`).
- `t` is the base64url-encoded token.
- `v` is the protocol version.

The phone parses this, opens the WebSocket, and presents the token during the handshake.

## The WebSocket handshake

The WebSocket itself is plain RFC 6455. The first message after the upgrade is an auth frame containing the token. The PC validates:

1. Token is on the local whitelist and not expired.
2. Source IP is on the local network (the PC checks at handshake time).
3. (Optional) The phone has upgraded to an account-bound session via the backend.

After validation, the connection is open for input and telemetry frames.

## Auth model summary (v1)

| Feature | Anonymous (no login) | Logged in |
| --- | --- | --- |
| Play with a pre-built Forza layout | ✅ | ✅ |
| Tweak pre-built layouts | ✅ | ✅ |
| Save personal layout tweaks | Local only | Synced across devices |
| Download community layouts | ❌ | ✅ |
| Upload / share layouts | ❌ | ✅ (v2) |
| Subscribe / pay | ❌ | ✅ (v2) |
| Telemetry / crash reports | Anonymous, opt-out | Account-bound, opt-in |

This is the **play-first, sign-in-for-cloud** model. It matches the original sketch in `assets/notebook-01-business-and-tech.jpeg` and gives the lowest possible friction at install.

## What we are **not** doing in v1

- **No "log in to use the controller."** Login is for cloud features, not for play.
- **No account-bound device pairing.** Anyone with the QR can pair. The token expires in 5 minutes.
- **No cloud relay for control traffic.** Hot path is local LAN.
- **No "remember this PC" on the phone by default.** v2 may add a "trusted devices" list on the backend.
- **No PIN or password on the QR itself.** A 128-bit single-use token over a local network is sufficient. Adding a PIN would slow the user down for no real security gain.

## What's TBD in this doc

- Exact QR payload schema and version handling.
- Token validation timing — how the PC handles expired tokens that arrive 1ms late.
- The account-bound session upgrade handshake details.
- Whether the phone app should warn the user when pairing over a non-private network (e.g. a coffee shop Wi-Fi).

These live in [`open-questions.md`](../open-questions.md).
