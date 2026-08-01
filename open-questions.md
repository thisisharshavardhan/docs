---
title: Open Questions
status: active
last-updated: 2026-08-01
---

# Open Questions

Things we have not yet decided. When an open question closes, it gets promoted to a decision record in [`decisions/`](./decisions/).

## In flight (need user input)

### 1. Layout file format spec

**Status:** Drafted. See [`architecture/layout-file-format.md`](./architecture/layout-file-format.md) for the full spec, [`architecture/layout.schema.json`](./architecture/layout.schema.json) for the formal JSON Schema 2020-12 definition, and [`architecture/example-forza-default.json`](./architecture/example-forza-default.json) for a worked example.

**TBDs the user should weigh in on (called out at the bottom of the spec):**

- `gameId` registry — who owns it, where it lives.
- Custom curve presets — ship a `curvePresets[]` or force users to author from scratch.
- Telemetry capability naming — flat (`speed`, `rpm`) vs namespaced (`vehicle.speed`).
- Schema URI hosting — when do we register `simracing.app`?

### 2. WebSocket protocol envelope

**Status:** Drafted. See [`architecture/websocket-protocol.md`](./architecture/websocket-protocol.md) for the full spec — framing, frame catalog, hot-path encoding, control plane, reconnection, backpressure, security, worked binary examples, and Rust/Dart implementation notes.

**TBDs the user should weigh in on (called out at the bottom of the spec):**

- Session resumption window (currently 30s sketch).
- `seq` field size — 16-bit or 32-bit.
- MAC algorithm — HMAC-SHA256 or BLAKE3.
- Reserve `HapticEvent` frame type now for v2 cleanliness.
- Backpressure telemetry — surface frame-drop rate in the UI, or keep in logs.

### 3. Backend tech stack

**Status:** Drafted. See [`architecture/backend.md`](./architecture/backend.md) for the full recommendation.

**Recommended stack:** Go (Echo) + Postgres (Fly) + Upstash Redis + Clerk (auth) + Tigris (S3-compatible storage) + Fly.io (hosting) + PostHog (analytics). **Total v1 cost: ~$35–40/mo** at small scale.

**TBDs the user should weigh in on (called out at the bottom of the spec):**

- **Clerk vs Supabase Auth** — Clerk for UX (hosted sign-in page, polished Apple Sign-In), Supabase for cost and data ownership. Default: Clerk.
- **Fly region** — default `iad` (Virginia) for US, `fra` for Europe. Defer multi-region.
- **PostHog self-host vs cloud** — cloud for v1.
- **Email provider** — Resend for v1, switch to SES at 100K+ emails/mo.
- **Are you Rust-strong or Rust-light?** — affects whether to reconsider Go vs Rust for code reuse with the PC relay.

### 4. Specific Forza version target at launch

Forza Horizon 5 and Forza Motorsport (2023) are the targets. But:

- Are we launching on the *current* version, or do we commit to a specific version?
- How do we handle Forza patches that change the telemetry packet? (Forza is well-behaved; this is unlikely to be a problem, but it is a question.)
- Do we support the older "Forza Motorsport 7" too? The packet format is similar but not identical.

**Why it matters:** scope discipline. **Recommendation:** commit to Forza Horizon 5 + Forza Motorsport (2023), track the current patch as "supported," do not add FM7 in v1.

## Designed but not yet decided (closeable in one round)

### 5. Pairing QR payload schema

Current sketch: `pair://<pc-id>/<ws-url>?t=<token>&v=1`. Lock the exact format and the version-handling rules.

### 6. Latency measurement + reporting

How does the phone measure end-to-end latency (touch → game), and where is it shown in the UI? How does the PC relay surface it for debugging?

### 7. Default Forza layouts

For v1, how many pre-built Forza layouts do we ship? One (default) + a couple of variants (tournament, casual, drift)? Or a larger starter pack?

### 8. Telemetry-driven UI elements — design assets

The exact look of the RPM bar, the gear indicator, the tire-temp widget, the lap timer. These need design passes, not just implementation. **Not a code question — a design question.**

## Defer (won't decide in v1)

### 9. Mac, Linux, Steam Deck support

Out of v1. Re-evaluate after the Windows product is stable.

### 10. iPad / tablet-optimized layouts

Out of v1. The phone form factor is the v1 target. Tablets come with v2 if there's demand.

### 11. Console support (Xbox, PlayStation)

Out of v1. Subject to platform policies. The architecture does not preclude it — the PC relay is a thin layer over ViGEmBus, which is Windows-only. A console version would need a different relay.

### 12. AI-assisted layout suggestions

"Give me a safe beginner Forza layout" / "match my real car's wheel feel." Cool. Out of v1, out of v2, possibly v3.

### 13. Physical accessory (phone mount, haptic puck)

A real product, not software. Different business. Defer to a separate roadmap if the software business takes off.

## What we know we don't know

- **Real-world latency** on consumer Wi-Fi is highly variable. We'll measure and tune in beta. The <20ms target is a goal, not a guarantee.
- **App Store review** for haptics-heavy apps on iOS can be a long, slow loop. We'll budget at least one rejection cycle.
- **Driver signing on HVCI-locked systems** (e.g. some corporate PCs) may friction. Acceptable trade-off in v1; revisit if it becomes a customer-segment issue.
- **Forza's telemetry spec** is officially documented but the format has historically evolved. We'll pin to a specific version and ship a compat layer if it changes.

## Update protocol

When an open question closes:

1. The user (or a clear decision in conversation) makes the call.
2. The closed question is moved to a new entry in `decisions/000N-*.md` with the alternatives and reasoning captured.
3. This file is updated to remove the closed item.
4. Any affected doc (`architecture/`, `vision/`, etc.) is updated to reflect the decision.
