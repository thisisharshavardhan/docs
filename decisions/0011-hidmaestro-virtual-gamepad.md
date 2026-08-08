---
title: "0011 — HIDMaestro as the Virtual Gamepad"
status: accepted
last-updated: 2026-08-01
---

# 0011 — HIDMaestro as the Virtual Gamepad

## Status

**Accepted.** Supersedes [decision 0003 — ViGEmBus as the virtual gamepad](./0003-vigembus-virtual-gamepad.md). The full evidence and deep analysis is in [`../research/virtual-gamepad-2026-brief.md`](../research/virtual-gamepad-2026-brief.md).

## Context

The previous decision (0003, June 2026) committed to ViGEmBus (LizardByte fork) wrapped by `vigem-rust`. In August 2026, deep research revealed that the entire ViGEmBus ecosystem is dead:

- **`nefarius/ViGEmBus` (upstream) — archived 2023-11-02** after a trademark dispute with ViGEM GmbH. End-of-life doc: "It's dead, Jim."
- **`LizardByte/Virtual-Gamepad-Emulation-Bus` — archived 2025-08-21.** Was a branding stub with zero driver changes and zero tagged releases.
- **`vigem-rust`** (the Rust binding we committed to) is a one-person project (`arounre`), v0.1.1, ~312 downloads. The org reference `ViGEmEmu` on crates.io doesn't exist.
- **`vigem-client`** (the alternative) is a one-person project (CasualX), v0.1.4, last published 2022-08-01.
- **Azure Trusted Signing** (the cheap kernel-signing path) was renamed Azure Artifact Signing in 2026 and *still cannot sign kernel drivers* per Microsoft's FAQ: "Artifact Signing doesn't issue EV certificates. There's no plan to issue EV certificates in the future."
- **An EV cert** still costs $500–$1,000/yr.

The result: we are building on frozen, unsigned-only-by-them source, owning all future bug-fix responsibility, with a $700/yr recurring cost and ongoing signing complexity.

A new option appeared: **HIDMaestro** ([github.com/hifihedgehog/HIDMaestro](https://github.com/hifihedgehog/HIDMaestro)).

## Decision

**Switch the Windows driver layer to HIDMaestro.**

- **HIDMaestro** is a UMDF2 user-mode driver. No kernel-mode code, no kernel signing required, no Windows driver blocklist risk, no HVCI friction on locked-down corporate PCs.
- Self-signs into `Root` + `TrustedPublisher` certificate stores during install. No EV cert, no HSM, no USB token.
- MIT licensed, active development (v1.4.3 shipped 2026-08-01).
- Author-claimed **~35 µs median latency** vs ViGEmBus's historical 1–4 ms.
- Surfaces to **XInput + DirectInput + SDL3 + browser Gamepad API + WGI/GameInput** simultaneously.
- 228 profiles, 32 vendors, including Xbox 360 wired.

## What we keep

- The `VirtualGamepad` trait abstraction (unchanged).
- The Linux `/dev/uinput` impl (unchanged).
- All tests that exercise the `VirtualGamepad` trait.

## What we add

- A new `HidMaestroGamepad` Windows impl, ~200 lines of Rust against the `windows` crate, binding to the per-controller shared-memory section + IOCTL handshake. (No Rust SDK exists; we write our own.)
- `NullGamepad` and `MockGamepad` impls for tests. (Especially useful since Linux CI no longer has a Windows FFI to mock around.)
- A 90-day grace period where `VigemGamepad` stays as a `#[cfg]`-gated fallback impl. Beta testers on problematic hardware get ViGEmBus as a backup. After 90 days of stable HIDMaestro, the `vigem-rust` dependency is dropped.

## What we remove

- The $700/yr EV cert line item.
- The driver-signing pipeline (HSM, USB token, signing workflow).
- The HVCI-on-locked-PCs risk surface.
- The Windows 11 driver blocklist risk (we don't install a driver that could be blocklisted).

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **HIDMaestro (this decision)** | **Chosen.** UMDF2, self-signed, no EV cert, no HVCI friction, better latency, active development. |
| Stay on ViGEmBus (despite the project being dead) | Rejected. Frozen source, one-person Rust bindings, $700/yr signing, ongoing risk surface. |
| Custom HID descriptor + UMDF driver ourselves | Rejected. Weeks of work, no advantage over HIDMaestro which already exists and is MIT. |
| WinUsb + custom HID device | Rejected. Same as above — we'd be reinventing HIDMaestro. |
| Steamworks virtual gamepad SDK | N/A. Steamworks has no "create virtual gamepad" API. |
| GIMX-style hardware adapter | Out of scope. Different product. |

## Consequences

**Good**

- **$700/yr saved** (no EV cert). Plus the HSM ($650+ for YubiHSM 2) and the USB token.
- **No driver-signing pipeline complexity.** No "why won't this install on a Secure Boot PC?" support tickets.
- **No HVCI friction.** Works on locked-down corporate PCs out of the box.
- **No blocklist risk.** We're not installing a kernel driver that Microsoft could blocklist.
- **Better latency** (35µs vs 1–4ms). Small but real.
- **MIT licensed, active development.** The project is alive and shipping.
- **Simpler release pipeline.** No per-release driver signing dance.
- **More compatible surface area.** Surfaces to XInput + DirectInput + SDL3 + browser Gamepad API + WGI/GameInput. More games just work.

**Bad / commitments**

- **We write our own Rust binding to HIDMaestro** (~200 lines). Maintenance burden on us, not on a third-party SDK maintainer. The HIDMaestro project ships C/C++ headers; we wrap them with `windows` crate FFI.
- **No official Rust SDK.** If HIDMaestro adds a Rust SDK in the future, we should adopt it. For now, our hand-rolled binding is the only option.
- **90-day grace period** for ViGEmBus fallback. We carry `vigem-rust` as a build-time optional for the first 90 days. After that, dependency removed.
- **Tested against HIDMaestro v1.4.x.** If the project does a breaking change to its shared-memory layout, we need to update our binding. Acceptable — the project has a stable, simple IPC.
- **No first-class Linux path for the binding itself.** The binding is Windows-only (UMDF2 is a Windows thing). Linux continues to use `/dev/uinput`. CI tests the trait, not the binding.

**Operational**

- **Update build plan.** Phase 0/1 still trait-only. Phase 4 (Windows integration) now writes the HIDMaestro binding instead of just wiring `vigem-rust`. Time estimate unchanged (~1-2 weeks for the binding work).
- **Update docs that referenced ViGEmBus.** Mostly cosmetic — replace "ViGEmBus" with "HIDMaestro" in build plan, components, etc. The `VirtualGamepad` trait name stays the same.
- **Bundle the driver payload in the relay binary.** `HIDMaestro.Core.dll` is embedded via `include_bytes!` and extracted to `%ProgramData%\PCGameController\HIDMaestro\` on first run (elevated). The relay calls `HMContext.InstallDriver()` via the Win32 CLR Hosting API. **The user never installs a driver separately** — `relay.exe` is the only thing on disk. See `crates/relay-virtual-gamepad/src/hidmaestro/installer.rs`.

## What this commits us to

- The `WindowsGamepad` Windows impl (the Rust binding).
- Self-contained driver install: `relay.exe` embeds `HIDMaestro.Core.dll` and installs the driver on first run. No separate MSI step, no user-facing installer dance.
- A 90-day grace period where `VigemGamepad` is still available as a `#[cfg]`-gated fallback.
- v1 ships with HIDMaestro as the only Windows impl enabled by default; the ViGEmBus fallback is build-time opt-in (`--features vigem-fallback`).
- The relay requires **Administrator elevation on first run** (only) so the install can write to `HKLM` and the DriverStore. Subsequent runs work without elevation.

## What this does NOT commit us to

- The exact API of the Rust binding. We can refactor it freely.
- A specific HIDMaestro version. We pin in `Cargo.lock` but track upstream.
- The 90-day grace period being exactly 90 days. Could be longer or shorter based on beta feedback.

## Related

- [`../research/virtual-gamepad-2026-brief.md`](../research/virtual-gamepad-2026-brief.md) — the deep brief that surfaced this finding.
- [Decision 0003 — ViGEmBus (LizardByte Fork)](./0003-vigembus-virtual-gamepad.md) — the superseded decision.
- [`../architecture/pc-tech-stack.md`](../architecture/pc-tech-stack.md) — the full tech stack including the new HIDMaestro pick.
- [`../architecture/pc-relay-build-plan.md`](../architecture/pc-relay-build-plan.md) — the build sequence (Phase 4 now writes the HIDMaestro binding).
