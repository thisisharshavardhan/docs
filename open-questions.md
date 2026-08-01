---
title: Open Questions
status: active
last-updated: 2026-08-01
---

# Open Questions

Things we have not yet decided. When an open question closes, it gets promoted to a decision record in [`decisions/`](./decisions/).

## Researched — awaiting user call

These items have been researched; the decision is waiting on the user.

### A. Business model (researched 2026-08-01)

The pricing and revenue model has been researched across three briefs:

- **Pricing benchmarks** — sim racing tools, controller remappers (reWASD is the key comp), premium tool anchors, conversion expectations
- **Smart revenue streams** — 13 streams surveyed, 4 recommended for first 1–2 years
- **Anti-patterns and ethical monetization** — 17 anti-patterns to avoid, 5-bullet monetization code

See [`vision/business-model.md`](./vision/business-model.md) for the synthesis and the recommended structure, and [`research/pricing-and-revenue.md`](./research/pricing-and-revenue.md) for the full research record.

**Decision needed:** pick the pricing structure (A: free + $39 lifetime Pro, B: $4.99/mo + $79 lifetime, C: $29.99 lifetime + marketplace). **Recommendation: A.** Once decided, this becomes `decisions/0008-pricing-model.md`.

## In flight (need user input)

### 1. Layout file format spec

The exact JSON schema for layouts. Fields:

- Geometry (position, size, rotation, snap grid, anchor).
- Visual style (color, icon, label, transparency).
- Input mapping (which Xbox input — A, B, X, Y, LB, RB, LT, RT, LStick X/Y, RStick X/Y, DPad, Start, Back, Guide).
- Behavior (sensitivity, deadzone, curve, invert, hysteresis).
- Game binding (game_id, version range, required capability bitset).
- Author / visibility / share metadata.

**Why it matters:** the layout file is the API between phone, PC, and backend. Get it right and the rest is implementation. **TBD — design needed before any layout code is written.**

### 2. WebSocket protocol envelope

- Binary vs JSON.
- Length prefix, schema versioning, error framing.
- Per-frame type tags (input vs telemetry vs heartbeat vs control).
- Reconnection strategy (exponential backoff bounds, max session resumption window).

**Why it matters:** the hot-path protocol. **TBD — design needed before the relay can speak to the phone.**

### 3. Backend tech stack

- Language: Rust (axum / actix) vs Go vs Node (Fastify/Nest) vs Python (FastAPI).
- Database: Postgres + Redis (sessions) is a safe default. Anything else?
- Auth: roll-our-own with JWT vs Auth0 vs Clerk vs Supabase Auth.
- File storage for layouts (S3-compatible).
- Hosting: single-VM vs containers vs serverless.

**Why it matters:** the backend is the smallest component in v1 but the most chosen. **TBD — needs research + decision before backend build.**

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
