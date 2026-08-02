---
title: Development Workflow
status: active
last-updated: 2026-08-01
---

# Development Workflow

How the team (you, solo) develops a Windows-targeting PC relay on Linux, gets a `.exe` out the door, and tests end-to-end. This is the practical workflow — the architecture is what the user runs, this is how we get there.

> **Why this doc exists:** the PC relay is a Windows binary that depends on a Windows kernel driver. The user is on Linux (Fedora). Most people assume that means you can't develop on Linux. The opposite is true — you can write and unit-test ~95% of the relay on Linux. The final 10% (game integration, driver install, installer build) needs Windows.

## Team and ownership

The project is a collaboration. Roles are split as follows.

**You (project lead)** own:

- Product, design, and vision
- All `docs/` (this repo) — the source of truth
- Rust PC relay (`PC-SOFTWARE/`)
- Backend (when build starts)
- v1 launch and go-to-market

**Your teammate** owns:

- The Flutter phone app (iOS + Android)
- App Store / Play Store submissions and account setup
- Their own internal dev environment (IDE, simulators, devices)
- The phone app's release cadence

**Platform notes for the teammate:**

- iOS is a v1 target, but your teammate has **occasional Mac access only** (borrowed, rented, or similar). iOS work proceeds best-effort; if it slips, **v1 launches Android-only** and iOS follows in v2 via a borrowed Mac, MacStadium, or a paid CI service (Codemagic, AppCircle). This is the agreed fallback; no panic if iOS trails by a few weeks.
- Android has no such constraint — full Linux workflow with USB device passthrough or emulator.

**Docs location — single source of truth:**

- All design notes, ADRs, and contract changes live in **this `docs/` repo**. Your teammate files PRs here for their notes, their own ADRs (phone-app decisions), and any cross-cutting design.
- The teammate does **not** keep a separate docs repo. Cross-references in this repo are the only place contracts (layout file format, WebSocket protocol) live.
- The user is the default reviewer on teammate's doc PRs.

**Shared / cross-team concerns** (where you both have input):

- **The layout file format** ([`./layout-file-format.md`](./layout-file-format.md)) — the contract that defines what the phone renders. The teammate consumes this spec on the Dart side; you write the parser on the Rust side. **Lock the spec together** before either side writes code against it.
- **The WebSocket protocol** ([`./websocket-protocol.md`](./websocket-protocol.md)) — the wire format between phone and PC. Teammate implements the Dart client; you implement the Rust server. **Lock the protocol together** before either side writes code.
- **Telemetry UI design** — the RPM bar, gear indicator, tire-temp widget. Design is yours (in `vision/scope.md` and the layout spec); implementation is theirs.

**Communication expectations:**

- Whenever either side changes a contract, **update the doc first, then code**. The docs are the source of truth.
- The teammate files issues against this docs repo when something is unclear.
- The teammate is in the loop on any change to the layout file format or the WebSocket protocol — those are the two contracts that bind us.
- When in doubt, push a doc PR and tag the other person. The cost of "I wrote this against an outdated spec" is much higher than the cost of a doc review.

## The honest split

| What | Linux | Windows | Notes |
| --- | --- | --- | --- |
| Write the Rust code (protocol, telemetry, JSON, WebSocket, business logic) | ✅ | — | Same code, same IDE, same `cargo`. |
| `cargo test` — unit tests for everything | ✅ | — | Seconds, runs in CI. |
| Synthetic telemetry packet tests (against captured fixtures) | ✅ | — | No game needed. |
| Flutter phone app, Linux desktop build | ✅ | — | `flutter run -d linux`. Great for UI iteration. |
| Flutter phone app, Android emulator / real device | ✅ | — | Plug phone in via USB, `flutter run`. |
| Flutter phone app, iOS simulator / real device | ❌ | Mac required | Xcode, code signing, App Store upload. |
| Cross-compile the Windows `.exe` | ✅ | — | `cargo zigbuild` — produces a real Windows binary. |
| Run the relay against a real Forza instance | ❌ | ✅ Required | The game runs only on Windows. |
| Validate virtual gamepad input is accepted by the game | ❌ | ✅ Required | The game's input layer is the validator. |
| Build the signed Windows installer | ❌ | ✅ Required | WiX / NSIS on Windows, EV-cert signing on Windows. |
| App Store / TestFlight upload | ❌ | Mac required | Or paid CI services (Codemagic, AppCircle). |

**The rule**: write and unit-test on Linux. Cross-compile the Windows binary. Smoke-test against Forza on a Windows VM. Sign and ship from Windows.

## The abstraction that makes this work

The single most important pattern: **`VirtualGamepad` trait with platform-specific impls**. The relay calls into the trait; the trait has two implementations behind `#[cfg]` flags.

```rust
pub trait VirtualGamepad: Send {
    fn connect(&mut self) -> Result<(), GamepadError>;
    fn submit_state(&mut self, state: GamepadState) -> Result<(), GamepadError>;
    fn disconnect(&mut self) -> Result<(), GamepadError>;
}

#[cfg(target_os = "windows")]
pub struct WindowsGamepad {
    client: hidmaestro::Client,           // our Rust FFI binding
    target: hidmaestro::Xbox360Target,
}

#[cfg(target_os = "linux")]
pub struct LinuxGamepad {
    uinput_file: std::fs::File,
}

impl VirtualGamepad for WindowsGamepad { /* wraps our HIDMaestro FFI binding */ }
impl VirtualGamepad for LinuxGamepad  { /* writes to /dev/uinput */ }
```

`/dev/uinput` is Linux's virtual input device subsystem. Your Linux impl registers a virtual Xbox 360–compatible gamepad, and Linux games (and Steam Input's "test controller" view) will accept input from it. You won't be testing *Forza* on Linux — but you can test the entire input pipeline (deadzones, curves, layout mapping, the WebSocket protocol, the pairing flow) by pointing it at any Linux game that takes gamepad input.

```mermaid
graph LR
  Code["Rust relay code<br/>(Linux + Windows)"] --> Trait["VirtualGamepad trait<br/>(in relay-core)"]
  Trait --> Windows["WindowsGamepad<br/>HIDMaestro FFI (user-mode DLL)"]
  Trait --> Linux["LinuxGamepad<br/>/dev/uinput"]
  Windows --> WinGame["Forza on Windows"]
  Linux --> LinuxGame["Any Linux game<br/>or Steam Input test"]
```

This is the standard pattern for cross-platform Rust hardware code. Trait in the relay, both impls behind `#[cfg]`, day-to-day `cargo test` runs the Linux impl.

## Day-to-day workflow

```mermaid
graph TB
  A[Edit on Linux] --> B[cargo test<br/>unit + integration]
  B --> C{Tests pass?}
  C -->|No| A
  C -->|Yes| D[flutter run -d linux<br/>phone app smoke test]
  D --> E{UI looks right?}
  E -->|No| A
  E -->|Yes| F{Touching the<br/>Windows path?}
  F -->|No| G[Commit + push]
  F -->|Yes| H[cargo zigbuild<br/>cross-compile .exe]
  H --> I[Copy to Windows VM<br/>+ run against Forza]
  I --> J{End-to-end works?}
  J -->|No| A
  J -->|Yes| G
  G --> K[Optional: weekly QA<br/>on real Windows install]
```

### 80% of the time — Linux only

1. Edit Rust on Linux (your normal IDE / editor).
2. `cargo test` — runs in seconds, covers protocol parsing, telemetry frame normalization, JSON Schema validation, curve math, deadzone math, layout binding resolution, WebSocket message framing, reconnect state machine.
3. `flutter run -d linux` — phone app running on your Linux desktop, talking to a `cargo run` instance of the relay. Full end-to-end test of the pairing flow, the input pipeline, the layout rendering, the telemetry UI. **No Windows required for this loop.**
4. Commit + push.

### 15% of the time — Windows VM

When you touch the Windows-bound code (anything in `WindowsGamepad`, the installer, the tray UI, the EV-cert signing, the auto-update logic):

1. `cargo zigbuild --target x86_64-pc-windows-gnu --release` — produces a real Windows binary on Linux.
2. Copy the `.exe` to a Windows VM (GNOME Boxes, see below).
3. Run it against a real Forza instance. Drive a few laps. Confirm input works, telemetry renders, no crashes.
4. If anything is wrong, fix on Linux, repeat.
5. If everything's right, commit + push.

### 5% of the time — real hardware

Quarterly manual QA on a clean Windows install, plus beta testers running the actual end-user experience. This is where you find the "works on my machine" issues — different DPI, different game build, different anti-cheat, different wheel driver conflict.

## Cross-compile from Linux to Windows

Three options, in order of how easy they are:

| Tool | What it does | Verdict |
| --- | --- | --- |
| **`cargo-zigbuild`** (uses Zig as the linker) | Cross-compile Rust to Windows from Linux without Wine or a Windows install. Robust for crates with C/C++ deps (which our HIDMaestro FFI will pull in). | **Recommended.** Easiest, most reliable in 2026. |
| `cross` (Docker-based) | Runs the Windows toolchain in a Docker container. Slower (container overhead), but very robust. | Good fallback if `cargo-zigbuild` hits a snag. |
| Raw `cargo build --target x86_64-pc-windows-gnu` | Manual setup, requires the Windows GCC toolchain + linker. | Pain. Avoid. |

### Install `cargo-zigbuild` on Fedora

```bash
sudo dnf install zig
cargo install cargo-zigbuild
```

### Cross-compile the relay

```bash
cd PC-SOFTWARE
cargo zigbuild --target x86_64-pc-windows-gnu --release
```

The output is at `target/x86_64-pc-windows-gnu/release/pc-relay.exe` (or whatever you name the binary). Copy it to the Windows VM.

## Windows VM on Fedora

| Option | Setup effort | Performance | Verdict |
| --- | --- | --- | --- |
| **GNOME Boxes** (default on Fedora) | Trivial | Decent for protocol testing, slow for real Forza gameplay | **Recommended for v1.** Easiest path. |
| KVM/QEMU + virt-manager + GPU passthrough (VFIO) | High | Near-native if you have a spare GPU | Best for serious QA, overkill for solo dev. |
| VirtualBox | Medium | Slowest of the three | Works but KVM is better. |
| A separate physical Windows machine | High | Native | If you have one. Otherwise not worth buying. |
| Windows in the cloud (Hetzner, etc.) + RDP | Medium | Good for protocol, laggy for fast games | Viable for "confirm the .exe runs" testing. |

### Recommended VM setup (GNOME Boxes)

- **Distro**: Windows 11 (the Forza telemetry spec is unchanged across Windows 10 / 11, but 11 is the present default).
- **Disk**: 80GB (Forza + Windows + tools).
- **RAM**: 8GB minimum, 16GB comfortable.
- **CPU**: 4 vCPUs.
- **Network**: NAT (default). The relay is designed for LAN, but the VM can bridge if you need phone-from-real-device testing.
- **Storage**: VirtIO (much faster than IDE).
- **Display**: Spice (default), any resolution — you only need it for visual confirmation.

### GPU passthrough — when to bother

GPU passthrough (VFIO) gives the VM direct access to a real GPU, so Forza runs at native framerate. Setup takes 2–4 hours and needs:

- Two GPUs (integrated + discrete) OR one GPU with enough VRAM for the VM
- An IOMMU-capable motherboard (most modern ones are)
- The right kernel command line (`intel_iommu=on` or `amd_iommu=on`)
- VFIO driver binding for the discrete GPU
- UEFI setup (CSM/Legacy off, IOMMU enabled)

**Worth it for daily QA on multiple game builds. Not worth it for v1.** Start with GNOME Boxes and only escalate when you find yourself wanting to actually play Forza through the VM for an extended session.

## Phone app testing on Linux

| Target | Linux | Notes |
| --- | --- | --- |
| Flutter app on Linux desktop | ✅ | `flutter run -d linux` — first-class Flutter target. Great for UI iteration. |
| Flutter app on Android (emulator) | ✅ | Android Studio's emulator on Linux works fine. |
| Flutter app on Android (real device) | ✅ | USB passthrough. Enable developer mode + USB debugging on the phone. |
| Flutter app on iOS simulator | ❌ | macOS + Xcode only. |
| Flutter app on real iPhone | ❌ | macOS for code signing and deployment. |
| App Store / TestFlight upload | ❌ | macOS + Xcode, or paid CI (Codemagic, AppCircle). |

**Practical strategy**:

- **Android**: develop and test fully on Linux. Plug a phone in via USB, `flutter run` sees it. App Bundle + Play Store upload can be done from Linux with the right signing config.
- **iOS**: develop on Linux. For "does it actually work on an iPhone" testing, you need a Mac — borrowed, rented (MacStadium, etc.), or a paid CI service that builds and signs for you. **For v1, defer iOS if you don't have Mac access.** Ship Android-first, add iOS when you can.

## Realistic time split (solo dev, v1)

| Activity | Time |
| --- | --- |
| Linux — Rust code, unit tests, Flutter dev loop | ~80% |
| Windows VM — `.exe` smoke test against Forza, installer build, signing | ~15% |
| Real hardware — quarterly QA, beta tester feedback | ~5% |

This is the same workflow most cross-platform game tool developers use. The Linux-first development model is well-trodden for Rust projects that ship to Windows.

## What this doc deliberately does not cover

- **CI/CD setup.** GitHub Actions has Windows runners that build + test the `.exe` automatically. We'll add CI as a separate concern when we're closer to launch.
- **Code signing on Linux.** Possible (signtool.exe via Wine, or via cross-compiled tooling) but the EV-cert dance is cleanest on Windows. Defer.
- **Distribution.** Steam, Microsoft Store, direct download — three different paths, each with its own complexity. Defer to a v1-launch doc.
- **Telemetry of the dev process.** If we want to know how long `cargo test` takes, what the cross-compile bottleneck is, etc. — separate observability work.

## TBDs for the user

- **GPU passthrough** — set up in v1, or wait until "I need to play Forza through the VM for hours at a time"? My recommendation: wait.
- **iOS access** — borrow a Mac occasionally, rent one, or use a paid CI service? My recommendation: ship Android-first, defer iOS if you don't have a Mac in your life.
- **CI provider for Windows builds** — GitHub Actions, GitLab CI, or just local? My recommendation: GitHub Actions (since the docs repo is already on GitHub), set up when there's a release cadence.
- **Beta tester pool** — how to recruit? Sim racing subreddits (r/simracing), Forza forums, Discord servers. Maybe 10–20 testers for v1. We don't need a closed beta infrastructure — just a shared Discord channel and a sign-up link.
- **Distro preference on the VM** — Windows 11 Home or Pro? Pro gives BitLocker and Hyper-V, but Home is cheaper and works fine for the relay. Probably Home.
