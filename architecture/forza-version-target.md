---
title: Forza Version Target at Launch
status: active
last-updated: 2026-08-01
---

# Forza Version Target at Launch

Which Forza games the v1 PC relay supports, and how we handle the inevitable game patches that come after launch.

> **Companion decision record:** [`../decisions/0009-forza-version-target.md`](../decisions/0009-forza-version-target.md) (Accepted).

## The decision (TL;DR)

| Game | v1 support | Game ID | Notes |
| --- | --- | --- | --- |
| **Forza Horizon 5** | ✅ Yes | `forza-horizon-5` | PC (Steam + Microsoft Store). Primary v1 target. |
| **Forza Motorsport (2023)** | ✅ Yes | `forza-motorsport-2023` | PC (Steam + Microsoft Store). Same telemetry format as FH5. |
| Forza Motorsport 7 (2017) | ❌ No | `forza-motorsport-7` | Different telemetry format. ~5% more addressable users. Not in v1. |
| Forza Horizon 4 | ❌ No | `forza-horizon-4` | No public telemetry. Effectively zero PC players in 2026. |

## Version policy — "current + n-1"

For each supported game, the PC relay works with:

1. **The current published build** (what players have after auto-updating).
2. **The previous build** (in case the user disabled auto-update or hasn't restarted).

That's it. We do **not** support anything older. A user three builds behind has to update the game to use our product. Acceptable trade — sim racers who are three builds behind are rare, and supporting older builds creates an explosion of test matrix.

### What "supported" means

- **Tested**: the relay has been verified end-to-end against this build. Telemetry parses correctly, input mapping works, all features function.
- **Compatible but not yet tested**: a new build shipped, our regression test ran clean, but we haven't done a real-world drive test. Acceptable for ~7 days after a game patch.
- **Broken**: a new build changed something we depend on. We have an open issue and a fix in flight.
- **Unsupported**: a build older than `current - 1` is no longer in our test matrix.

## Compatibility matrix

Each PC relay release ships with a `compatibility.json` that the phone app reads at pair time:

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-08-01T00:00:00Z",
  "games": {
    "forza-horizon-5": {
      "tested": ["2.0.5.456", "2.0.4.412"],
      "current": "2.0.5.456",
      "knownIssues": []
    },
    "forza-motorsport-2023": {
      "tested": ["1.654.321.0", "1.653.290.0"],
      "current": "1.654.321.0",
      "knownIssues": []
    }
  }
}
```

The phone surfaces this in the connection UI:

- **Green check** next to the current build.
- **Yellow warning** for builds older than `current - 1` ("Update the game for best results").
- **Red X** for builds we've flagged as broken ("This game version has known issues. Update the game or downgrade.").

The `gameId` strings match the layout file format's `gameBinding.gameId` ([see layout spec](./layout-file-format.md#game-binding)).

## Telemetry testing process

Every game patch could change the UDP "sled" packet. We have a three-layer defense:

### Layer 1: Format-stable parse

The `ForzaSource` parser in the Rust relay uses **named-field reads, not positional**. If a field's offset changes, the parser fails loudly with a clear error instead of silently producing garbage. The sled packet is 324 bytes; we check the size first. Anything not 324 bytes is rejected with `TelemetrySourceError::UnexpectedPacketSize`.

### Layer 2: CI regression test

A CI job runs the parser against a **captured sample packet from each game build we support**. The sample is stored as a checked-in binary fixture (`tests/fixtures/forza-horizon-5-2.0.5.456.bin`). When a new game patch ships, the test runner downloads the new build (in a test harness — we don't run the full game in CI, just the captured packet), captures a new fixture, and re-runs the parser.

If the parse succeeds, the new fixture is added to the test corpus. If it fails, CI goes red and a human investigates.

### Layer 3: Manual smoke test

Once a quarter, or before a major PC relay release, the QA checklist is:

- Launch the game, drive a few laps, verify RPM/gear/speed in the phone UI.
- Try every control in the default Forza layout.
- Check tire temps and G-forces display.
- Confirm no phantom inputs (test with hands off the phone).

## What we explicitly do NOT support

- **Forza Motorsport 7 (2017).** Different telemetry format (smaller packet, different field layout). Adding it is a separate `ForzaMotorsport7Source` driver — ~2–3 weeks of work. Defer to v2 unless user demand is overwhelming.
- **Forza Horizon 4.** No public telemetry. Effectively no PC players in 2026. Not worth the work.
- **Cloud gaming (Xbox Cloud Gaming, GeForce Now, Boosteroid).** Our PC relay has to run on the same Windows machine that runs the game. Cloud gaming streams the game from a remote Windows server; we can't install our relay there. v1 is local-play only.
- **Console versions (Xbox Series X|S, PS5).** PC relay is Windows-only. The architecture does not preclude a console version, but the v1 PC relay does not work on consoles. Out of v1 scope.
- **Pre-release / beta builds of Forza.** We don't chase the beta. Wait for the public release, then test.

## Edge cases the policy covers

- **User has auto-update disabled and is on a 2-year-old build.** Unsupported. The phone UI shows a red X with a "Update the game" link.
- **Forza ships a telemetry-breaking change in a patch.** We have 7 days to ship a fix (best-effort SLA). During those 7 days, the broken version is flagged in `compatibility.json` and the phone UI shows a clear warning. The user can choose to downgrade the game or wait for our fix.
- **Forza releases a new title (e.g. Forza Horizon 6).** Out of v1 scope. v2 candidate, with a new `ForzaHorizon6Source` driver.
- **A third-party mod changes telemetry behavior.** Out of scope. The relay only supports unmodified game builds.

## What this decision commits us to

- A `compatibility.json` endpoint (or file) on every PC relay release.
- A CI test corpus of captured telemetry packets.
- A 7-day best-effort SLA for telemetry-breaking patches.
- A clear UI on the phone for "your game is out of date / has known issues."
- A quarterly QA pass to catch silent regressions.

## What this decision does NOT commit us to

- Supporting every Forza ever released. v1 is FH5 + FM2023 only.
- Cloud gaming. v1 is local-play.
- Console support. v1 is PC.
- Pre-release / beta builds. v1 is public releases only.

## TBDs for the user

- **7-day SLA for telemetry-breaking patches** — is this aggressive enough? Looser SLA = less stress on the team, more user pain. Tighter = more on-call pain, better UX. Most sim racing players update promptly, so a 7-day window probably hits 95% of users.
- **Should we add a "request support for FM7 / older Forza" button on the website?** Useful signal for prioritization. Cheap to add.
- **Cloud gaming (GeForce Now support) — ever, or never?** The architecture could support it (a thin client on the cloud VM, the phone talks to a relay in the data center). But it's a v2+ product decision with non-trivial infra cost.
- **Xbox / PS5 native port — ever, or never?** Same answer: v2+ product decision. v1 commits to PC.
