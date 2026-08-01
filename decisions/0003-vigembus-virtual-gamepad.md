---
title: "0003 — ViGEmBus (LizardByte Fork) as the Virtual Gamepad"
status: superseded
last-updated: 2026-08-01
---

# 0003 — ViGEmBus (LizardByte Fork) as the Virtual Gamepad

> **Status: SUPERSEDED by [decision 0011 — HIDMaestro as the virtual gamepad](./0011-hidmaestro-virtual-gamepad.md).** Both the upstream `nefarius/ViGEmBus` (archived 2023-11-02) and the `LizardByte` fork (archived 2025-08-21) are dead. HIDMaestro emerged as a 2026 alternative that eliminates the kernel-driver signing cost and risk surface. See [the deep brief](../research/virtual-gamepad-2026-brief.md) for the evidence.

## Status

Accepted.

## Context

The PC relay must appear to games as a real Xbox 360 / Xbox One controller so Forza, Assetto Corsa, and other sims accept our input without any per-game configuration. We need this in Rust, on Windows 11 24H2+, in a small binary that can be shipped to consumers.

## Decision

**Use the LizardByte fork of ViGEmBus as the kernel driver, with the `vigem-rust` crate as the Rust client.**

- Driver: LizardByte fork, built from source, signed with our own EV code-signing certificate, bundled in the installer.
- Client: `vigem-rust` crate (active, last published Nov 2025).
- License: MIT. Commercial use is unconstrained.

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Nefarius's stock ViGEmBus** | Out. The stock `vigembus.sys` is on the Windows 11 24H2+ driver blocklist. |
| **ScpToolkit** | Dead. |
| **HidGuardian** | Different problem (kernel filter, not emulator). Deprecated. |
| **InputMapper** | Commercial, proprietary. Out. |
| **Custom HID descriptor + driver** | Would require writing a kernel driver. Pointless reinvention. |
| **XInput emulation DLLs (usermode)** | Brittle, anti-cheat unfriendly. Out. |
| **Custom kernel driver (WDK)** | Possible but expensive (WHQL + ~$3k/yr). Not justified when ViGEmBus exists. |

## Consequences

**Good**

- The `vigem-rust` API is clean, RAII, thread-safe. We get a real virtual Xbox 360 controller in <50 lines of Rust.
- Latency overhead is ~1–4ms over a physical controller, undetectable in racing.
- A community-maintained fork means we are not dependent on Nefarius's personal bandwidth.
- The MIT license keeps the legal side simple.

**Bad / commitments**

- **Driver signing is the real engineering cost.** We need an EV code-signing cert (~$300–500/yr from a non-blocklisted CA), a Windows build machine with Visual Studio + WDK, and a CI step that builds, hashes, and signs `vigembus.sys`. This is recurring work, not a one-off.
- **HVCI-locked systems** may still friction. Acceptable for a small initial user base. Revisit if locked-down enterprise PCs become a customer segment.
- The LizardByte fork is a fork. It might lag behind upstream bug fixes. We should track both repos.
- Microsoft could (and has) add new driver blocklists. We need a process for reacting to a new blocklist within days, not weeks.

**Operational**

- Build pipeline: Windows runner → checkout LizardByte ViGEmBus → build `vigembus.sys` → sign with EV cert → bundle in installer.
- Update flow: a new ViGEmBus version ships as a new PC relay release. The driver update is the riskiest part of an auto-update; consider staged rollouts.
- Telemetry: instrument the install path to detect driver install failures and surface them in the PC relay's status UI.

## Related

- [0001 — Rust for the PC relay](./0001-rust-for-pc.md)
- [`../research/virtual-gamepad-tech.md`](../research/virtual-gamepad-tech.md)
- [`../architecture/components.md`](../architecture/components.md)
