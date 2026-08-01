# Virtual Gamepad Stack 2026 — Deep Brief

> Re-validation of `decisions/0003-vigembus-virtual-gamepad.md`. **The LizardByte fork this decision rests on is dead.** A new viable alternative has appeared in 2026. Recommendation: switch the driver layer to **HIDMaestro (UMDF2, user-mode)** while keeping the `VirtualGamepad` trait intact and the `vigem-rust` API only as a secondary/compat backend.
>
> All facts in this brief were re-verified in August 2026 against primary sources (GitHub REST APIs, crates.io, Microsoft Learn). Where concrete numbers could not be retrieved, the gap is called out.

---

## 1. ViGEmBus in 2026 — the bad news first

The decision record we are re-validating has rotted. Two independent confirmations:

| Repo | Archived | Status |
|---|---|---|
| `nefarius/ViGEmBus` (upstream) | **2023-11-02** | Retired. Last release v1.22.0 "It's dead, Jim". End-of-life doc: https://docs.nefarius.at/projects/ViGEm/End-of-Life/ |
| `LizardByte/Virtual-Gamepad-Emulation-Bus` | **2025-08-21** | Archived. Was a branding stub with **zero driver changes, zero tagged releases**. |

End-of-life cause (May 2023): trademark conflict with **ViGEM GmbH**, a German company. Nefarius explicitly chose not to rebrand. No hand-off. ([source](https://docs.nefarius.at/projects/ViGEm/End-of-Life/))

**Implication:** We are building on frozen, unsigned-only-for-them source. Re-signing the existing source tree is fine — the driver code itself is stable, the *project* is dead. But we own all future maintenance and bug-fix responsibility.

### Rust bindings — both unowned

| Crate | Latest version | Published | Repo | Health |
|---|---|---|---|---|
| `vigem-client` (CasualX) | 0.1.4 | 2022-08-01 | [github.com/CasualX/vigem-client](https://github.com/CasualX/vigem-client) | 8 forks, 2 open PRs, ~46K downloads. Old but battle-tested. |
| `vigem-rust` | **0.1.1** | **2025-11-08** | [github.com/arounre/vigem-rust](https://github.com/arounre/vigem-rust) | Single dev, 312 downloads total. Newer, MIT/Apache-2.0, edition 2024. |
| The `ViGEmEmu` org on crates.io | — | — | 404 | Doesn't exist. The org reference in our old docs is wrong. |

**Recommendation inside a "still use ViGEmBus" world:** prefer `vigem-rust` (modern edition, recent release) but **vendor a fork** — both crates are one-person projects. Either is small enough to vendor.

---

## 2. Driver signing in 2026 — concrete numbers

| Path | Cost | Works for kernel driver? | Notes |
|---|---|---|---|
| **EV code-signing cert** (DigiCert) | **$696/yr standard, $972/yr higher** ([source](https://www.digicert.com/signing/code-signing-certificates)) | Yes | Sectigo/GlobalSign historically $300–500/yr, similar ballpark |
| **Azure "Artifact Signing"** (renamed from Trusted Signing, 2026, **public preview**) | Basic $X / Premium $X (Microsoft pricing page returns placeholders; Basic = 5K sigs/mo, Premium = 100K) | **NO.** Explicit FAQ: *"Artifact Signing doesn't issue EV certificates. There's no plan to issue EV certificates in the future."* Also: kernel signing still routes through Partner Center. ([FAQ](https://learn.microsoft.com/en-us/azure/artifact-signing/faq)) | This is *not* the cheap kernel-driver signing path that was hoped for in 2024. |
| **WHQL / Partner Center attestation** | EV cert (above) + $0 program fee (since 2024 update) + per-submission cost | Yes | New "preproduction signing" lets you test Secure-Boot-on builds without HLK ([source](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-signing-offerings)). Still gated by EV cert. |
| **Test-signing** (`bcdedit /set testsigning on`) | Free | Yes (only on opted-out machines) | Not shippable. |
| **Self-signed into Root + TrustedPublisher stores (user-mode)** | Free | n/a (user-mode only) | **This is the HIDMaestro path.** |

The Azure Trusted Signing → Artifact Signing rebrand was expected to deliver a ~$10/mo kernel-driver signing path. **It does not.** Kernel signing economics in 2026 are unchanged from 2024: budget **$500–$1,000/yr** for an EV cert.

### Win 11 24H2+ blocklist status

Still **hash-based**, not cert-revocation. Enforcement is via the vulnerable-driver blocklist (`https://aka.ms/VulnerableDriverBlockList`), updated quarterly and shipped monthly. ([Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules)). New since the 24H2 update: **App Control "Custom Kernel Signers"** — an enterprise can pin your EV cert as a kernel signer via WDAC. ([feature availability](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability)). Useful for HVCI-locked corporate fleets, opt-in per enterprise.

**No new blocklist mechanism has been observed.** The "Microsoft moves to cert-revocation" worry expressed in our 0003 record hasn't materialized.

### reWASD's actual workflow

The reWASD help center and forum ([help.rewasd.com](https://help.rewasd.com/)) do **not publish** their ViGEmBus signing workflow — no mention of EV cert, attestation, or blocklist handling. Inferred (not directly confirmed): they hold an EV cert, sign their own `vigembus.sys` build, and bundle in their installer. When Microsoft blocklists a hash, the standard industry response is to ship a re-signed driver with a fresh timestamp. **reWASD is not publicly forking ViGEmBus** — their fork is closed.

---

## 3. Alternatives to ViGEmBus

### HIDMaestro — the new front-runner (2026)

[hifihedgehog/HIDMaestro](https://github.com/hifihedgehog/HIDMaestro). MIT. v1.4.3 shipped **2026-08-01** (today). 506 commits, 50 stars, active.

| Property | ViGEmBus (our plan) | HIDMaestro |
|---|---|---|
| Architecture | KMDF kernel driver | **UMDF2 user-mode minidriver** hosted by `mshidumdf.sys` |
| Signing | EV cert (~$700/yr), kernel blocklist risk | **Self-signed into Root + TrustedPublisher** (free, no kernel blocklist, no reboot) |
| Latency (SubmitState → XInput) | ~1–4 ms (unverified for 2026) | **~35 µs median, <1 ms worst case** ([author claim](https://github.com/hifihedgehog/HIDMaestro)) |
| Game compatibility | DirectInput, XInput, anti-cheat sees "real" X360 | **DirectInput, XInput, SDL3, browser Gamepad API, WGI/GameInput — simultaneously** |
| Force feedback | Yes (XInput FFb) | HID PID 1.0 force feedback |
| Profiles / vendors | Xbox 360, DS4 | **228 profiles across 32 vendors**, byte-exact VID/PID per JSON profile |
| Crashes the box | Yes (kernel) | **No ("a bug cannot blue-screen")** |
| Rust SDK | None native (must use C bindings) | **None native** (C# `HIDMaestro.Core` SDK; Rust port feasible but doesn't exist yet) |
| Anti-cheat detection | Risk inherent (it's still a virtual PDO) | **Same risk.** Author is explicit: *"virtual devices are detectable by kernel-level anti-cheat."* |

**Limitations called out by the author:**
- Auth-chip controllers (PS4/PS5/Switch Online) cannot be replicated.
- Vendor-specific feature reports need per-device work.
- Composite USB personas (DualSense audio, etc.) bundle `usbip-win2` as a signed transport — this is the one kernel-mode exception.

**Why this matters for us:** the 2024 record's premise — that custom HID without a kernel driver is "pointless reinvention" — **is wrong in 2026.** HIDMaestro demonstrates a working UMDF2 path that produces a virtual device visible to XInput, DirectInput, SDL3, *and* WGI/GameInput from a user-mode process. And it dodges the entire EV-cert / blocklist / HVCI surface.

### Everything else, summarized

| Option | Verdict |
|---|---|
| **Nefarius HidHide** ([github.com/nefarius/HidHide](https://github.com/nefarius/HidHide)) | Active but maintainer says "no capacity for major works." KMDF filter driver, **not** a gamepad emulator. Useful to hide the physical phone-source device, complementary if we go HIDMaestro. |
| **Nefarius BthPS3** | Active. For PS3-over-Bluetooth only. Irrelevant. |
| **Nefarius HidGuardian** | Archived 2023-07-27. Dead. |
| **DS4Windows (current)** | [github.com/ds4windowsapp/DS4Windows](https://github.com/ds4windowsapp/DS4Windows) (Feb 2026 onward, 125 stars). **Still bundles ViGEmBus.** Will not help us. |
| **BetterJoy** | [github.com/davidobot/BetterJoy](https://github.com/davidobot/BetterJoy). **Still bundles ViGEmBus 1.16.116.** 4.7k stars, 585 open issues, minimally maintained. |
| **Steam Input SDK / `steamworks` crate** | **Not viable.** ISteamInput is for games to *consume* Steam Input, not to create virtual gamepads. There is no "create virtual gamepad" API. ([Steamworks docs](https://partner.steamgames.com/doc/api/isteaminput)) |
| **Custom WinUSB + HID descriptors** | Requires a kernel-side PnP node to enumerate. No precedent of emulating an Xbox 360 as pure user-mode WinUSB. HIDMaestro's UMDF2-via-mshidumdf.sys is the canonical "user-mode" pattern. |
| **UMDF2 from scratch (no HIDMaestro)** | Possible but reinvention. HIDMaestro already provides 228 profiles, FFB, and the Windows-cert dance. Build on it. |
| **GIMX** ([github.com/matlo/GIMX](https://github.com/matlo/GIMX)) | Hardware adapter (USB/BT dongle). Not relevant — we want software-only. GPLv3. |

### Anti-cheat notes

No public confirmation that EAC/Vanguard/BattlEye specifically blocklist ViGEmBus signatures. The risk surface is the same as HIDMaestro's (and equal to any virtual PDO). For our v1 games — **Forza Horizon 5, Forza Motorsport (2023), Assetto Corsa** — there is no anti-cheat that blocks virtual controllers. **iRacing** uses a strict anti-cheat and may flag virtual devices, but iRacing is not a v1 target.

---

## 4. Cross-platform `VirtualGamepad` abstraction

The current trait (from `decisions/0003` / `pc-relay-build-plan.md`):

```rust
pub trait VirtualGamepad: Send {
    fn connect(&mut self) -> Result<(), GamepadError>;
    fn submit_state(&mut self, state: GamepadState) -> Result<(), GamepadError>;
    fn disconnect(&mut self) -> Result<(), GamepadError>;
}
```

This is **the right shape.** Don't change it. The trait speaks `GamepadState` (a 1:1 with `XINPUT_GAMEPAD`), which is exactly the seam we want — platform-agnostic, stable, byte-sized.

What to add for v1:

- **`NullGamepad`** (no-op `submit_state`, always returns `Ok`). For unit tests and for the "I just want the WS server running" mode.
- **`MockGamepad`** (records all submitted states in a `Vec<GamepadState>` behind a `Mutex`). For integration tests that need to assert what the relay forwarded.
- **Keep Linux `uinput` impl** as-is. It already speaks `GamepadState` via a single `EV_SYN` write. Don't drop it — it's our dev loop on Linux.

What *not* to do:

- Don't drop the trait to a "send XInput report" layer. `GamepadState` is the right seam; the cost of translating to/from XInput or raw HID belongs inside each impl, not in the trait.
- Don't expose raw HID. Sim racing games read via XInput or DirectInput; raw HID emulation is more surface than we need and complicates cross-platform testing.

Net: **add `Null` and `Mock` impls, keep the trait.**

---

## 5. HID descriptor deep dive (for context only — we don't write this anymore)

When you "emulate an Xbox 360 controller" at the HID level, the bytes that flow on a real wired X360 (USB `045e:028e`) over EP `0x81` IN are a **20-byte report** with no Report ID. Layout (per Linux `drivers/input/joystick/xpad.c`):

- 1 byte message type (`0x00`)
- 1 byte message size (`0x14`)
- 6 bytes buttons (D-pad, start/back/L3/R3, A/B/X/Y/LB/RB/guide, both triggers as `u8`)
- 8 bytes sticks (4× int16 LE; left stick Y and right stick Y are bitwise-inverted)
- 6 bytes reserved

Source: [elixir.bootlin.com/linux/latest/source/drivers/input/joystick/xpad.c](https://elixir.bootlin.com/linux/latest/source/drivers/input/joystick/xpad.c).

**Critical ViGEmBus insight:** ViGEmBus does **not** use `HIDClass.sys`. It uses KMDF to create a virtual USB PDO that `xinputhid.sys` claims directly, bypassing the HID stack entirely. That's why anti-cheat and games see a "real" Xbox 360 PDO, and why a custom user-mode HID device would not be a drop-in equivalent — games querying via `XInputGetState` expect the `xusb21.sys` chain. **HIDMaestro's UMDF2 approach also reaches this PDO** via `mshidumdf.sys` and the UMDF HID minidriver model — the consumer-driver pickup works.

For sim racing: **Forza (Horizon 5, Motorsport 2023)** read gamepads via XInput, **Assetto Corsa** via DirectInput. Wheels via DirectInput + custom FFB. Our `GamepadState` covers both because XInput and DirectInput both expose the same `XINPUT_GAMEPAD` semantic.

---

## 6. Latency benchmarks

- **No 2024–2026 benchmark** of ViGEmBus vs physical controllers exists in the literature. Project is dead, no one is publishing. The prior 1–4 ms figure should be qualified as **"based on pre-2023 ViGEmBus v1.22 testing"** and used as a historical estimate only.
- **Physical controllers:** USB wired X360/DS4 poll at **1 ms (1000 Hz)** per USB HID spec (`bInterval=1`). Bluetooth DS4 ~4 ms (250 Hz). Xbox wireless ~4–8 ms.
- **HIDMaestro's author-claimed latency: ~35 µs median, <1 ms worst case** from `SubmitState` to XInput surfacing. Down from 9.4 ms before #34 made output event-driven.
- **Kernel IOCTL round-trip on Windows** for a basic forwarded IOCTL is ~10–100 µs — well under 1 ms.

**Practical verdict:** All of these are well under one 60 Hz frame (16.7 ms). For sim racing, none of them is the bottleneck. Phone→WS latency and OS input polling dominate the end-to-end budget, not the virtual gamepad layer.

---

## 7. Long-term risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Microsoft adds a new hash blocklist | Medium (1 in last 3 years) | High (driver install fails) | Build pipeline must produce re-signed binaries within days. **HIDMaestro removes this risk entirely** (user-mode, no kernel blocklist). |
| LizardByte fork goes nowhere | **Already happened** (archived 2025-08-21) | Already absorbed | We've vendored the source ourselves. |
| Nefarius's rebrand lands as a successor project | Low | Low | Watch `github.com/nefarius` org, but don't depend on it. |
| Anti-cheat (iRacing, etc.) starts flagging virtual devices | Low for v1 targets; medium long-term | Medium | Acceptable for v1; revisit if iRacing becomes a target. |
| UMDF2 path blocked by Windows hardening | Low (UMDF is Microsoft's own framework, used by HoloLens, Xbox accessories, etc.) | Catastrophic | Unlikely. UMDF is *the* supported path for HID minidrivers; Microsoft has no incentive to deprecate it. |
| Rust binding crate goes stale | High (both crates are 1-person) | Low | Vendor the binding crate; it's small. |
| HVCI-locked enterprise PCs can't load kernel driver | Medium | High for enterprise segment | **HIDMaestro (user-mode, UMDF2) sidesteps this entirely.** |

---

## 8. Concrete recommendation

**Recommendation: switch the Windows virtual-gamepad driver layer from ViGEmBus to HIDMaestro. Keep the `VirtualGamepad` trait unchanged. Keep the Linux `uinput` impl. Add `Null` and `Mock` impls for tests.**

Rationale, in order of weight:

1. **The ViGEmBus project is dead.** Both upstream and the LizardByte fork are archived. We already own all future bug-fix responsibility; we just don't admit it.
2. **HIDMaestro removes the entire EV-cert / kernel-blocklist / HVCI surface.** That removes the largest single recurring engineering cost in our current plan (~$700/yr + the build pipeline to re-sign `vigembus.sys`).
3. **HIDMaestro's latency claim (~35 µs) beats ViGEmBus's historical estimate (1–4 ms) by two orders of magnitude.** Even if HIDMaestro's claim is optimistic, anything under one frame is fine for sim racing.
4. **Game surface is equivalent or better:** XInput + DirectInput + SDL3 + browser Gamepad API + WGI/GameInput. Forza and Assetto Corsa are covered.
5. **Anti-cheat risk is unchanged** (and is not a concern for v1 targets).

**Migration cost:**

- Replace the `windows.rs` `vigem-rust` impl with a HIDMaestro client. HIDMaestro's transport is a per-controller **shared-memory section** (no socket, no network). The Rust SDK does not exist yet — we need to either (a) ship a small C shim and `bindgen` it, or (b) write ~200 lines of Rust against `windows` crate for the shared-memory + IOCTL handshake. (b) is feasible and avoids a build dependency on the C# SDK.
- Profile: HIDMaestro ships **228 JSON profiles** including Xbox 360 wired (`xbox-360-wired`). We don't author profiles; we pick one.
- Self-signed cert install: HIDMaestro's install flow puts a cert into Root + TrustedPublisher. We bundle the cert in our installer. No code-signing CA needed for this.
- Keep `vigem-rust` as a hidden feature flag (build-time `cfg`) for the first 90 days of beta, behind an "advanced" installer option. Allows power users to compare. Lets us A/B test on the Windows VM.

**What to delete from `decisions/0003-vigembus-virtual-gamepad.md` when we re-record:**

- "LizardByte fork ... saw updates as recently as August 2025" → false; archived.
- "Driver signing is the real engineering cost" → no longer true if we adopt HIDMaestro.
- The three-table "EV cert / WHQL / test-signing" cost analysis → keep as fallback documentation but mark deprecated.

**What to add:** a new `decisions/0011-hidmaestro-virtual-gamepad.md` (next number) capturing this re-validation.

---

## Sources

**Primary**
- [github.com/nefarius/ViGEmBus](https://github.com/nefarius/ViGEmBus) — archived 2023-11-02
- [github.com/LizardByte/Virtual-Gamepad-Emulation-Bus](https://github.com/LizardByte/Virtual-Gamepad-Emulation-Bus) — archived 2025-08-21
- [docs.nefarius.at/projects/ViGEm/End-of-Life](https://docs.nefarius.at/projects/ViGEm/End-of-Life/) — trademark EOL statement
- [github.com/nefarius/ViGEmBus/releases/tag/v1.22.0](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) — "It's dead, Jim"
- [crates.io/crates/vigem-rust](https://crates.io/crates/vigem-rust) (v0.1.1, 2025-11-08)
- [crates.io/crates/vigem-client](https://crates.io/crates/vigem-client) (v0.1.4, 2022-08-01)
- [github.com/arounre/vigem-rust](https://github.com/arounre/vigem-rust)
- [github.com/CasualX/vigem-client](https://github.com/CasualX/vigem-client)

**Alternatives**
- [github.com/hifihedgehog/HIDMaestro](https://github.com/hifihedgehog/HIDMaestro) — UMDF2, MIT, v1.4.3 (2026-08-01)
- [github.com/hifihedgehog/PadForge](https://github.com/hifihedgehog/PadForge) — built on HIDMaestro + OpenXInput + BthPS3 + HidHide
- [github.com/nefarius/HidHide](https://github.com/nefarius/HidHide) — kernel filter driver, active
- [github.com/nefarius/BthPS3](https://github.com/nefarius/BthPS3) — BT profile driver for PS3 controllers, active
- [github.com/nefarius/HidGuardian](https://github.com/nefarius/HidGuardian) — archived 2023-07-27
- [github.com/ds4windowsapp/DS4Windows](https://github.com/ds4windowsapp/DS4Windows) — still bundles ViGEmBus
- [github.com/davidobot/BetterJoy](https://github.com/davidobot/BetterJoy) — still bundles ViGEmBus 1.16.116
- [github.com/matlo/GIMX](https://github.com/matlo/GIMX) — hardware adapter, GPLv3
- [partner.steamgames.com/doc/api/isteaminput](https://partner.steamgames.com/doc/api/isteaminput) — Steamworks input API doc

**Microsoft signing & blocklist**
- [learn.microsoft.com/.../microsoft-recommended-driver-block-rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules) — blocklist docs
- [learn.microsoft.com/.../feature-availability](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability) — Custom Kernel Signers on 24H2+
- [learn.microsoft.com/en-us/azure/artifact-signing/overview](https://learn.microsoft.com/en-us/azure/artifact-signing/overview) — renamed from Trusted Signing
- [learn.microsoft.com/en-us/azure/artifact-signing/faq](https://learn.microsoft.com/en-us/azure/artifact-signing/faq) — explicitly cannot sign kernel drivers
- [learn.microsoft.com/.../code-signing-attestation](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-attestation) — still requires EV cert
- [learn.microsoft.com/.../driver-signing-offerings](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-signing-offerings) — preproduction signing (2026-04-14 update)
- [support.microsoft.com KB5022661](https://support.microsoft.com/topic/kb5022661-windows-support-for-the-azure-code-signing-program-4b505a31-fa1e-4ea6-85dd-6630229e8ef4)
- [digicert.com/signing/code-signing-certificates](https://www.digicert.com/signing/code-signing-certificates) — EV code-signing prices

**HID & Windows input**
- [elixir.bootlin.com/linux/latest/source/drivers/input/joystick/xpad.c](https://elixir.bootlin.com/linux/latest/source/drivers/input/joystick/xpad.c) — canonical 20-byte X360 input report parser
- [github.com/nefarius/ViGEmBus (sys/ViGEmBus/XusbPdo.cpp)](https://github.com/nefarius/ViGEmBus) — virtual X360 PDO implementation
- [learn.microsoft.com/.../overview-of-the-umdf](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/overview-of-the-umdf) — UMDF framework docs