---
title: Virtual Gamepad Tech on Windows from Rust
status: superseded
last-updated: 2026-08-01
---

# Virtual Gamepad Tech on Windows from Rust

> **Status: SUPERSEDED.** This brief was the original (June 2026) research. It recommended ViGEmBus (LizardByte fork) + `vigem-rust`. **Both repos have since been archived** (LizardByte in 2025-08, upstream Nefarius in 2023-11). See the **deep-dive 2026 brief at [`./virtual-gamepad-2026-brief.md`](./virtual-gamepad-2026-brief.md)** for the current state. The current decision is [HIDMaestro](../decisions/0011-hidmaestro-virtual-gamepad.md), not ViGEmBus.

## Historical content (kept for the record)

The original analysis from June 2026. Out of date. Do not use for new decisions.

## The library choice: ViGEmBus

ViGEmBus is the de facto standard for virtual gamepads on Windows. It is a kernel driver (signed by Nefarius Software, MIT-licensed) plus a user-mode client API. Games see a real Xbox 360 controller, the system handles the rest.

### Repository status (2026)

- **Nefarius's main repo is quiet.** Nefarius has shifted focus to HidHide and BthPS3.
- **LizardByte fork** (`github.com/LizardByte/Virtual-Gamepad-Emulation-Bus`) saw updates as recently as August 2025. **This is the active branch to use.**
- A community "vigem-foundation" fork was discussed in 2025 but no canonical successor exists.

### Rust bindings — two real options

| Crate | Status | Notes |
| --- | --- | --- |
| `vigem-client` (by `casualx`) | Stable, low activity | Pure-Rust, MIT. Safe to use, not improving. |
| `vigem-rust` | **Last published Nov 2025. Active.** | Feature-gated for Xbox 360 / DS4. RAII. Thread-safe. **The production pick.** |

**Recommendation:** use `vigem-rust` against a LizardByte-forked `vigembus.sys`.

### License

ViGEmBus driver is MIT. Both Rust crates are MIT / Apache-2.0. **Commercial use is unconstrained. No GPL contamination.**

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **ScpToolkit** | Dead since ~2019. Do not use. |
| **HidGuardian** (Nefarius) | Deprecated. Replaced by HidHide, which is a *kernel filter*, not a gamepad emulator. |
| **InputMapper** (Nefarius) | Commercial and proprietary. Closed-source. Out. |
| **hidapi / raw HID descriptors** | Writing a custom HID gadget pretending to be Xbox 360 requires a custom driver anyway. No clean HID-class path. |
| **XInput emulation DLLs (usermode)** | Work for *some* games via DLL injection. Brittle, anti-cheat unfriendly. Out. |
| **Custom kernel driver (WDK)** | Possible but pointless reinvention. Microsoft's WHQL / attestation path is the only legal route and is expensive. |
| **Cloud / SaaS** | None viable. Controller emulation must hit the local Windows input stack. |

No serious 2024–2026 project has displaced ViGEmBus. We are not going to be the ones to do it.

## ⚠️ The driver signing problem on Windows 11 24H2+

Windows 11 24H2 added the **stock `vigembus.sys` binary hash to the driver blocklist**. The signing cert itself was not revoked — it is a *hash-based* block, not a cert revocation. This means:

- Stock, unmodified `vigembus.sys` will not install on a clean Win 11 24H2+ machine.
- A freshly built `vigembus.sys` (even from the same source) signed with a new EV cert is *not on the list* and installs fine.

### The three realistic paths

| Path | Cost | Used by |
| --- | --- | --- |
| **EV code-signing cert + rebuilt `vigembus.sys`** | ~$300–500/yr | **reWASD** (the commercial precedent) |
| **Microsoft Hardware Dev Center / WHQL attestation** | ~$3k/yr + WHCK submission | Parsec |
| **Test-signing + user opt-out of driver enforcement** | Free | BetterJoy (dev tool, unacceptable for shipping) |

### Recommended path

**EV cert from a non-blocklisted CA, rebuild `vigembus.sys` from the LizardByte fork, sign, bundle in our installer.** This is the path reWASD takes. It works, it costs ~$300–500/yr, and it is the smallest engineering effort.

HVCI-locked systems may still friction. Acceptable trade-off for a small user base; revisit if enterprise / locked-down PCs become a real customer segment.

## Latency

No rigorous public benchmarks exist. Anecdotal evidence (DS4Windows, BetterJoy issue trackers) puts ViGEmBus overhead at **~1–4 ms** over a physical controller. That is well under one 60Hz frame and undetectable in racing.

The kernel-mode design means the path is `usermode client → IOCTL → driver → HID stack → XInput` — short and poll-based, not interrupt-driven like USB. Fine for sim racing; not recommended for fighting-game frame-perfect input.

## Summary

| Question | Answer |
| --- | --- |
| Library | `vigem-rust` (active, MIT) |
| Driver source | LizardByte fork of ViGEmBus |
| License | MIT — commercial OK |
| Latency overhead | 1–4ms vs physical |
| Main cost | EV code-signing cert (~$300–500/yr) |
| Main risk | Driver signing / HVCI on locked-down systems |

## Sources

- LizardByte ViGEmBus: [github.com/LizardByte/Virtual-Gamepad-Emulation-Bus](https://github.com/LizardByte/Virtual-Gamepad-Emulation-Bus)
- `vigem-rust` crate: [crates.io/crates/vigeb-rust](https://crates.io/crates/vigem-rust)
- `casualx/vigem-client`: [github.com/casualx/vigem-client](https://github.com/casualx/vigem-client)
- Win 11 24H2 driver blocklist: [ghacks.net](https://www.ghacks.net/2024/07/04/windows-11-version-24h2-blocks-these-drivers/)
- Parsec controller docs: [support.parsec.app](https://support.parsec.app/hc/en-us/articles/32381705301908-Setup-Gamepad)
- BetterJoy: [github.com/davidobot/betterjoy](https://github.com/davidobot/betterjoy)
- Microsoft driver signing: [learn.microsoft.com](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-signing)
