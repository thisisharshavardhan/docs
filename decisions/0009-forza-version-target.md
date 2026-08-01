---
title: "0009 — Forza Version Target at Launch"
status: accepted
last-updated: 2026-08-01
---

# 0009 — Forza Version Target at Launch

## Status

**Accepted.** Full analysis and policy at [`../architecture/forza-version-target.md`](../architecture/forza-version-target.md).

## Context

The PC relay needs to know which Forza games (and which builds of those games) to support at v1 launch. The user has stated the focus is sim racing, with Forza as the primary v1 driver. We need a policy for:

1. Which Forza titles ship in v1.
2. How we handle Forza patches that change the telemetry packet.
3. What we explicitly do not support and why.

## Decision

**v1 supports Forza Horizon 5 and Forza Motorsport (2023), on the current build and the previous build.** We do not support Forza Motorsport 7, Forza Horizon 4, cloud gaming, or console versions in v1.

**For each supported game, the policy is "current + n-1"**: the relay works against the current published build and the one before it. Older builds are unsupported and surface a clear UI warning.

**Every PC relay release ships a `compatibility.json`** listing tested builds. The phone app reads this at pair time and shows the user a green/yellow/red status for their installed game build.

**Three-layer telemetry defense**:
1. Format-stable parse (named-field reads, packet-size check, loud failure on any anomaly).
2. CI regression test against captured packet fixtures.
3. Quarterly manual smoke test against the live game.

**7-day best-effort SLA** for telemetry-breaking patches: when a game patch breaks us, we ship a fix within 7 days. The phone UI warns users during that window.

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Support FH5 + FM2023 only (this decision)** | **Chosen.** Matches the user's stated v1 focus. |
| Support all current Forza titles (FH5, FM2023, FM7) | Out. FM7's telemetry is different and adds 2–3 weeks of work for ~5% more users. Defer to v2. |
| Pin to a single specific build (no auto-update support) | Out. Sim racers update their games; we'd be telling paying users they have to roll back. |
| Track "current" only (no n-1) | Considered. Rejected — too aggressive; users with auto-update disabled get locked out for a day after every patch. |
| Cloud gaming (GeForce Now) support in v1 | Out. Relay can't run on the cloud VM. Different product. v2+ decision. |
| Xbox Series native port in v1 | Out. PC-only v1. v2+ decision. |

## Consequences

**Good**

- **Scope discipline.** Two games, current + n-1 builds, clear policy. The team has one matrix to maintain.
- **Predictable QA.** Every release has a defined test surface.
- **Honest user experience.** "Your game is out of date" is a real, clear message, not a silent failure.
- **Forward-compatible.** Adding FM7 or FH6 in v2 is a new `TelemetrySource` driver + a compatibility entry. Doesn't touch anything else.

**Bad / commitments**

- **7-day SLA is real on-call pain.** If a Forza patch ships on a Friday, we're committing to a fix by next Friday. Acceptable but real.
- **FM7 players in our target market will complain.** Small group, but vocal. The "request support" button on the website gives them an outlet and gives us a signal.
- **Cloud gaming users will email us asking when.** Same answer: not v1, possibly v2.
- **We are committing to maintain `compatibility.json` forever.** That's a small ongoing cost but it has to happen.

**Operational**

- CI test corpus grows by ~1 fixture per game patch (~6/year for FH5, similar for FM2023). Manageable.
- The QA checklist is a one-page doc, run quarterly. ~2 hours of human time per quarter.
- The 7-day SLA needs a runbook: who responds, how we triage, what "broken" means. We'll write that closer to launch.

## Related

- [`../architecture/forza-version-target.md`](../architecture/forza-version-target.md) — the full spec, compatibility matrix, and testing process.
- [`../decisions/0004-telemetry-abstraction.md`](../decisions/0004-telemetry-abstraction.md) — the `TelemetrySource` trait that lets us add new games.
- [`../research/telemetry-specs.md`](../research/telemetry-specs.md) — the per-game telemetry research.
- [`../architecture/layout-file-format.md`](../architecture/layout-file-format.md) — `gameBinding.gameId` matches the strings in this decision.
