---
title: "0007 — v1 Auth is Local-Pair-Only"
status: accepted
last-updated: 2026-08-01
---

# 0007 — v1 Auth is Local-Pair-Only

## Status

Accepted.

## Context

The user has stated that the v1 user flow should let a user install the PC app, scan a QR, and start playing — no login. The original notebook sketch explicitly says "can download software in PC without login — just download and install" and "this software will just show a QR first." Login is required for cloud features (community layouts, sync) but not for the core action of driving.

## Decision

**v1 ships with local-pair-only auth. A user can install the PC relay, scan a QR, and play Forza without ever creating an account. Login is required only for cloud features.**

What this looks like in v1:

| Feature | Anonymous (no login) | Logged in |
| --- | --- | --- |
| Install the PC relay | ✅ | ✅ |
| Pair via QR | ✅ | ✅ |
| Play Forza with a pre-built layout | ✅ | ✅ |
| Tweak pre-built layouts | ✅ | ✅ |
| Save personal layout tweaks | Local only | Synced across devices |
| Browse / download community layouts | ❌ | ✅ (v2) |
| Upload / share layouts | ❌ | ✅ (v2) |
| Subscribe / pay | ❌ | ✅ (v2) |
| Telemetry / crash reports | Anonymous, opt-out | Account-bound, opt-in |

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Login required to play** | Out. Adds 30–60 seconds of friction at install. The competition doesn't require it. We don't either. |
| **Local-pair-only (no cloud at all in v1)** | Considered. We are keeping a minimal backend (account, layout metadata, update channel) because the PC auto-update channel and the v2 community features need it. But v1 cloud features are bare-bones. |
| **Local-pair-only with optional login** | **Chosen.** Matches the original sketch and the user's stated flow. |
| **Account-bound pairing from day one** | Out. Forces login, which is friction. We can add it as a v2 upgrade for users who want "trusted devices" and per-device permissions. |

## Consequences

**Good**

- The "install, scan, drive" promise is real. v1 is the lowest-friction sim controller on the market.
- The backend can be very small in v1 — basically auth + layout metadata store + update channel. Low ops cost.
- Anonymous users are still useful to us as product analytics signal (with explicit opt-out).
- Cloud features become a natural upgrade path, not a wall.

**Bad / commitments**

- We have no way to reach anonymous users with updates or messages. Their data lives on their device. If they uninstall the phone app, their tweaks are gone.
- "Cloud sync" is a v2 thing. Anyone who buys a new phone in v1 has to re-pair and re-tune. Acceptable.
- Anonymous crash reports and analytics are useful but limited. We will get less per-user signal than a logged-in product. We accept that.

**Operational**

- The PC relay must work fully without an account. That means device-local layout storage, no cloud-required setup, no "log in to update" flows.
- The pairing token is short-lived and scoped to the local network. See [`../architecture/pairing-and-auth.md`](../architecture/pairing-and-auth.md) for the protocol.
- The opt-out for analytics must be visible in the v1 product — not buried in a settings menu.

## Related

- [`../architecture/pairing-and-auth.md`](../architecture/pairing-and-auth.md)
- [`../architecture/data-flow.md`](../architecture/data-flow.md) — pairing + cold paths
- [`../open-questions.md`](../open-questions.md) — business model is still undecided
