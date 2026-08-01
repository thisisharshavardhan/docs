---
title: PC Relay Tech Stack (2026)
status: active
last-updated: 2026-08-01
---

# PC Relay Tech Stack (2026)

The concrete Rust tech stack for the PC relay: async runtime, WebSocket, virtual gamepad, Windows distribution, testing, observability, CI/CD. Synthesizes 4 deep-research briefs. This is the "what to put in `Cargo.toml` and the CI pipeline" doc.

> **Research briefs that back this doc:**
> - [`../research/async-ws-json-2026-brief.md`](../research/async-ws-json-2026-brief.md) — async runtime + WebSocket + JSON
> - [`../research/windows-distribution-2026-brief.md`](../research/windows-distribution-2026-brief.md) — installer + signing + auto-update
> - [`../research/testing-obs-ci-2026-brief.md`](../research/testing-obs-ci-2026-brief.md) — testing + observability + CI/CD
> - [`../research/virtual-gamepad-2026-brief.md`](../research/virtual-gamepad-2026-brief.md) — virtual gamepad deep dive (the HIDMaestro finding)
>
> **Headline finding**: the previous decision to use ViGEmBus is dead — the LizardByte fork was archived in 2025, upstream in 2023. **HIDMaestro** (UMDF2 user-mode) is the new recommendation. See [decision 0011](../decisions/0011-hidmaestro-virtual-gamepad.md) and [the deep brief](../research/virtual-gamepad-2026-brief.md). This saves $700/yr in driver-signing costs and eliminates the entire kernel-driver risk surface.

## One-screen summary

| Concern | Pick | Why |
| --- | --- | --- |
| **Async runtime** | `tokio` (multi-thread) | Only serious 2026 option for Windows-bound production Rust. |
| **WebSocket** | `tokio-tungstenite` ≥ 0.26 | Mature, axum-friendly, cross-compile clean. |
| **HTTP server** | `axum` 0.8 (if needed) | If minimal, raw `hyper` 1.x. |
| **JSON** | `serde_json` | Cold-path workload doesn't justify SIMD. |
| **Zero-copy hot path** | `bytemuck` | Zero-copy over `#[repr(C, packed)]` structs for `GamepadState` and `TelemetryFrame`. |
| **Virtual gamepad** | **HIDMaestro** (NEW) | UMDF2 user-mode, MIT, self-signed, no EV cert needed, ~35µs latency. |
| **Installer** | **WiX 4** | Mature, cross-platform build, `.msi` with custom UI and driver install hooks. |
| **Code signing (user-mode)** | **Azure Artifact Signing** | $9.99/mo Basic. No HSM, no token. |
| **Code signing (kernel driver)** | ~~EV cert $700/yr~~ | **No longer needed** — HIDMaestro is user-mode. |
| **Auto-update** | `self_update` + `zipsign` | GitHub Releases backend, signed manifest, atomic swap. |
| **Tray UI** | `trayicon` | Pure Rust, Win32 Shell_NotifyIcon under the hood. |
| **Process detection** | `sysinfo` | Cross-platform, lightweight polling. |
| **Config dirs** | `directories` + `confy` | `%APPDATA%` for user, `%LOCALAPPDATA%` for runtime state. |
| **Cross-compile** | `cargo zigbuild` | Linux → Windows. No MSVC toolchain needed. |
| **Test runner** | `cargo-nextest` | 2–5× faster than `cargo test`. |
| **Mocking** | `mockall`, `wiremock`, hand-rolled fakes | Match tool to scope. |
| **Property tests** | `proptest` | Richer than `quickcheck`. |
| **Coverage** | `cargo-llvm-cov` (Linux only) | The `-windows-gnu` target isn't supported; track Linux coverage. |
| **Linting** | `clippy`, `cargo-deny`, `cargo-machete`, `cargo-geiger` | Standard 2026 lint stack. |
| **Logging** | `tracing` + `tracing-subscriber` | Standard. |
| **Metrics** | `metrics` + `metrics-exporter-prometheus` | `/metrics` endpoint. |
| **Product analytics** | `posthog-rust` | Per the backend decision (0008) and business model. |
| **Errors (lib)** | `thiserror` v2 | `#[backtrace]` support. |
| **Errors (bin)** | `anyhow` | Standard. |
| **CI/CD** | GitHub Actions, 4 workflows | `Swatinem/rust-cache@v2` everywhere. |
| **Release** | `cargo-release` | Tag-driven, multi-crate semver. |

## The headline change — HIDMaestro

This is the most important update from the 2026 research. The previous decision ([0003](../decisions/0003-vigembus-virtual-gamepad.md)) committed to ViGEmBus. That premise is dead:

- `nefarius/ViGEmBus` was archived 2023-11-02 after a trademark dispute. No hand-off.
- `LizardByte/Virtual-Gamepad-Emulation-Bus` was archived 2025-08-21. It was a branding stub with zero changes and zero tagged releases.
- The Rust bindings (`vigem-rust`, `vigem-client`) are both one-person projects.
- Driver signing still requires an EV cert at **$500–$1,000/yr** — Azure Trusted Signing was renamed Azure Artifact Signing in 2026 and *still cannot sign kernel drivers* (Microsoft FAQ).
- Windows 11 24H2+ still hash-blocklists the stock `vigembus.sys`. Re-signing works; the project is just unmaintained.

**HIDMaestro** ([github.com/hifihedgehog/HIDMaestro](https://github.com/hifihedgehog/HIDMaestro)) is a new option that solves all of this:

- **UMDF2 user-mode driver** — no kernel-mode code, no kernel signing required, no HVCI friction, no Windows driver blocklist risk.
- **Self-signed into Root + TrustedPublisher stores** during install. No EV cert.
- **MIT licensed** with active development (v1.4.3 shipped 2026-08-01).
- **Author-claimed ~35 µs median latency** vs ViGEmBus's 1–4 ms.
- **Surfaces to XInput + DirectInput + SDL3 + browser Gamepad API + WGI/GameInput simultaneously.**
- 228 profiles, 32 vendors, including Xbox 360 wired.

**Cost trade-off**: we need ~200 lines of Rust to bind to HIDMaestro's shared-memory section + IOCTL handshake (no Rust SDK exists). That's a one-time cost vs the $700/yr EV cert + ongoing signing pipeline.

See [decision 0011](../decisions/0011-hidmaestro-virtual-gamepad.md) for the full rationale and the [deep brief](../research/virtual-gamepad-2026-brief.md) for the evidence.

## 1. Async runtime + WebSocket

### `tokio` (multi-thread runtime)

The only serious 2026 choice for a Windows-bound production Rust app. `async-std` is in maintenance mode, `smol` doesn't fit multi-source I/O, `monoio`/`glommio` are Linux-only (io_uring).

```rust
#[tokio::main(flavor = "multi_thread", worker_threads = 4)]
async fn main() { /* ... */ }
```

### `tokio-tungstenite` ≥ 0.26.2

Mature, axum-friendly, cross-compiles cleanly from Linux to Windows. Benchmarked within noise of `fastwebsockets`, and `fastwebsockets` loses the axum integration. Skip `wtx` (fastest, no ecosystem).

### `axum` 0.8 (HTTP, if needed)

Only if we have HTTP endpoints beyond the WebSocket (e.g., a `/compatibility.json` GET, a `/healthz` for the tray app). If minimal, raw `hyper` 1.x saves ~150KB binary.

### `serde_json` (cold path)

We don't need SIMD JSON. Our cold-path JSON is small (a few hundred bytes per message — PairAck, errors, capability queries). `sonic-rs` is faster but adds compile time and binary size.

### `bytemuck` (hot path)

Zero-copy over `#[repr(C, packed)]` structs. Use for `GamepadState` and `TelemetryFrame`:

```rust
#[repr(C, packed)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
pub struct GamepadStateWire {
    pub buttons: u16,
    pub lt: u8,
    pub rt: u8,
    pub lx: i16,
    pub ly: i16,
    pub rx: i16,
    pub ry: i16,
    pub seq: u16,
}
```

### Channel patterns (hot path)

`tokio::sync::mpsc::channel(64)` (bounded) for both inbound and outbound. `try_send` for backpressure — drop, never block. `tokio::task::spawn_blocking` around every FFI call (HIDMaestro's IOCTL is sync) so we don't block the runtime.

## 2. Virtual gamepad — the new architecture

The `VirtualGamepad` trait is unchanged. What changes is the Windows impl.

```rust
pub trait VirtualGamepad: Send {
    fn connect(&mut self) -> Result<(), GamepadError>;
    fn submit_state(&mut self, state: GamepadState) -> Result<(), GamepadError>;
    fn disconnect(&mut self) -> Result<(), GamepadError>;
}

#[cfg(target_os = "windows")]
pub struct HidMaestroGamepad { /* binds to the named shared-memory section + IOCTL */ }

#[cfg(target_os = "windows")]
pub struct VigemGamepad { /* fallback for the first 90 days of beta */ }

#[cfg(target_os = "linux")]
pub struct UInputGamepad { /* writes to /dev/uinput */ }

// For tests:
pub struct NullGamepad { /* no-op */ }
pub struct MockGamepad { /* records calls for assertion */ }
```

The `VigemGamepad` impl stays as a build-time `#[cfg]`-gated fallback for the first 90 days of beta. After that, the `vigem-rust` dependency is dropped and the only Windows impl is `HidMaestroGamepad`.

## 3. Windows distribution

### Installer — WiX 4

- **WiX 4** is the mature 2026 cross-platform choice. Ships as a .NET CLI, runs on Linux, produces real `.msi`.
- `cargo-wix` is unmaintained for v4. Use the `wix` CLI directly.
- Hand-write `Product.wxs`. Bundle support for prerequisites (VC++ redist, HIDMaestro's signed artifacts).
- Build in CI on the `windows-latest` GitHub Actions runner.

### User-mode signing — Azure Artifact Signing

- **$9.99/mo Basic** (5,000 signatures, 1 profile). No HSM. Keys live in Azure.
- Available to individual developers (US/Canada) via passport + driver's license validation.
- Integrates with `signtool.exe azure-trusted-signing` and GitHub Actions via the official action.
- **No kernel-driver signing capability** — that's why HIDMaestro is so valuable.

### ~~Kernel-driver signing — EV cert~~ → not needed

We don't need an EV cert anymore. HIDMaestro is user-mode, self-signed into Root + TrustedPublisher during install. Saves $500–$1,000/yr.

### Auto-update — `self_update` + `zipsign`

- `jaemk/self_update` for the download / verify / apply.
- `zipsign` for the Ed25519 signature on the release ZIP.
- GitHub Releases backend.
- Atomic swap: keep `app.exe.bak`, restore on launch failure.
- Staged rollout: minimum-version gate in the manifest.

### Tray UI — `trayicon`

Pure Rust, cross-platform, uses Win32 `Shell_NotifyIcon` on Windows. Active maintenance, good API. The 2026 pick.

### Process detection — `sysinfo`

Cross-platform, lightweight. `System::new()` → `refresh_processes()` → iterate `processes().values()` → match `name()`. Poll at 1Hz. For "is Forza running?" — that's all we need.

### Config dirs — `directories` + `confy`

- Per-user settings → `%APPDATA%\GamepadRelay\config.toml` (via `directories`).
- Runtime state (latency log, last-known-game) → `%LOCALAPPDATA%\GamepadRelay\`.
- `confy` adds TOML load/save on top. ~10 lines of config code.

### Cross-compile pipeline

`cargo zigbuild --release --target x86_64-pc-windows-gnu` on Linux produces the EXE. Build the MSI on a `windows-latest` runner (because WiX's driver-install hooks are easiest from Windows). Sign with Azure Artifact Signing in CI. Upload to GitHub Releases. **All from CI — no manual Windows dance.**

## 4. Testing

### Test runner — `cargo-nextest`

2–5× faster than `cargo test` for hot paths. Process-per-test, parallel by default, better output. Drop-in replacement.

### Mocking

- `mockall` for the `VirtualGamepad` trait and similar Windows-only FFI.
- `wiremock` for HTTP fixtures (backend integration).
- Hand-rolled fakes for the WebSocket transport (a 50-line `FakeWs` that pushes frames into an `mpsc`).
- A raw tokio `UdpSocket` bound to `127.0.0.1:0` and a 50-line "fake Forza" that sends canned Sled packets.

### Property tests — `proptest`

Property-test:
- Layout file parsing — random JSON, no panics, round-trip stable.
- WebSocket frame encoding — round-trip across all variants.
- Forza telemetry parsing — fuzz against packet headers; bad packets return `Err`, not panic.
- `cargo-fuzz` + `arbitrary` for the same surfaces (libFuzzer).

### Coverage — `cargo-llvm-cov` (Linux only)

- Works on Linux, supports workspaces, region+branch coverage.
- **Does not support `x86_64-pc-windows-gnu`** (the cross-compile target). Track coverage on Linux for the 95% platform-agnostic code. For the Windows-only 5%, rely on Windows CI runners + manual smoke tests.
- Codecov.io integration. `--fail-under-lines 70` as a soft floor.

### Linting

- `clippy` with `#![warn(clippy::pedantic)]` on lib crates, `#![warn(clippy::all)]` on bin. `[lints]` table workspace-wide.
- `rustfmt` with `rustfmt.toml` (max_width=100, edition=2024, group_imports=StdExternalCrate).
- `cargo-deny` for license + advisory + ban + source checks.
- `cargo-machete` for unused dependencies.
- `cargo-geiger` for `unsafe` count (gated; the FFI boundary is the only expected `unsafe`).

## 5. Observability

### Logging — `tracing` + `tracing-subscriber`

```rust
tracing_subscriber::fmt()
    .with_env_filter(EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info,relay_core=debug,relay_telemetry=info")))
    .json()
    .init();
```

- `tracing` + `tracing-subscriber` (JSON for prod, pretty for dev).
- `tracing-appender` for file rotation (rolling daily, keep 7).
- **Hot path**: don't create a span per frame. Use `metrics::counter!` increments. Logs at debug are off in release.
- **Cold path**: full spans, JSON, INFO level. This is where tracing earns its keep.

### Metrics — `metrics` + `metrics-exporter-prometheus`

- Counters: `frames_sent_total`, `frames_dropped_total`, `ws_reconnect_total`, `hidmaestro_errors_total`.
- Histograms: `frame_encode_duration_seconds`, `http_request_duration_seconds` (labelled by endpoint).
- `/metrics` endpoint, localhost only.

### Product analytics — `posthog-rust`

- `posthog-rust` for product events: `gamepad_connected`, `layout_loaded`, `session_started`, etc.
- Direct capture (not via OpenTelemetry).

### Error handling

- `thiserror` v2 for library errors (with `#[backtrace]`).
- `anyhow` for binary errors.
- Don't mix within a single layer.

## 6. CI/CD — 4 workflows

### `ci.yml` — Linux fast feedback (PR + main)

```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: dtolnay/rust-toolchain@stable
        with: { components: rustfmt, clippy }
      - uses: Swatinem/rust-cache@v2
      - run: cargo fmt --all -- --check
      - run: cargo clippy --workspace --all-targets -- -D warnings
      - run: cargo nextest run --workspace --all-features
      - uses: taiki-e/install-action@cargo-llvm-cov
      - run: cargo llvm-cov --workspace --lcov --output-path lcov.info
      - uses: codecov/codecov-action@v5
        with: { files: lcov.info, fail_ci_if_error: false }
```

### `windows.yml` — Windows CI (real tests)

```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v6
      - uses: dtolbay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: cargo nextest run --workspace --all-features
      - run: cargo build --release --target x86_64-pc-windows-msvc
      - uses: azure/login@v2
        with: { creds: ${{ secrets.AZURE_SIGNING_CREDS }} }
      - run: signtool sign /tr http://timestamp.digicert.com /fd sha256 /td sha256 /a release/relay.exe
```

### `cross.yml` — Cross-compile artifact

```yaml
on: [push, pull_request]
jobs:
  cross:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: dtolbay/rust-toolchain@stable
        with: { targets: x86_64-pc-windows-gnu }
      - uses: Swatinem/rust-cache@v2
      - uses: rust-cross/rust-zigbuild@v2
      - run: cargo zigbuild --release --target x86_64-pc-windows-gnu -p relay-bin
      - uses: actions/upload-artifact@v6
        with: { name: relay-windows-x64, path: target/x86_64-pc-windows-gnu/release/relay.exe }
```

### `release.yml` — Tag-driven signed MSI

```yaml
on: { push: { tags: ['v*'] } }
jobs:
  release:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v6
      - uses: dtolbay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: cargo build --release --target x86_64-pc-windows-msvc
      - uses: azure/login@v2
        with: { creds: ${{ secrets.AZURE_SIGNING_CREDS }} }
      - run: signtool sign /tr http://timestamp.digicert.com /fd sha256 /td sha256 /a release/relay.exe
      - run: wix build Product.wxs -o relay.msi
      - uses: softprops/action-gh-release@v2
        with: { files: 'relay.exe,relay.msi,relay.exe.sig,relay.zip', generate_release_notes: true }
```

## 7. Quality gates (every PR)

1. `cargo fmt --all -- --check`
2. `cargo clippy --workspace --all-targets -- -D warnings`
3. `cargo nextest run --workspace --all-features`
4. `cargo deny check`
5. `cargo machete`
6. `cargo semver-checks` (catches accidental breaking changes in public APIs)
7. `cargo llvm-cov` uploaded to Codecov (no hard threshold; tracked)

## 8. Recommended `Cargo.toml` dependency block

For `[workspace.dependencies]`:

```toml
# Async
tokio = { version = "1", features = ["full"] }
tokio-tungstenite = "0.26"
axum = "0.8"                              # only if we add HTTP endpoints

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"
bytemuck = { version = "1", features = ["derive"] }

# Virtual gamepad — see decision 0011
# (HIDMaestro: no Rust SDK yet; we write ~200 lines of FFI binding ourselves)

# Windows distribution
trayicon = "0.1"
sysinfo = "0.32"
directories = "5"
confy = "0.6"

# Auto-update
self_update = "0.42"     # for the auto-update client
zipsign = "0.2"          # for the signing key (in CI)

# Logging / observability
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
tracing-appender = "0.2"
metrics = "0.24"
metrics-exporter-prometheus = "0.16"
posthog = "0.4"

# Errors
thiserror = "2"
anyhow = "1"

# Testing
cargo-nextest = "0.9"   # test runner binary
pretty_assertions = "1"
proptest = "1"
mockall = "0.15"
wiremock = "0.6"
tempfile = "3"
```

## 9. v1 annual cost summary

| Item | Cost |
| --- | --- |
| Azure Artifact Signing (user-mode) | $120/yr ($9.99/mo) |
| ~~EV cert for kernel driver~~ | ~~$700/yr~~ → **$0 (not needed with HIDMaestro)** |
| GitHub Actions (free for public repos) | $0 |
| Codecov.io (free tier, 5 users) | $0 |
| PostHog (free tier, 1M events/mo) | $0 |
| **Total v1 annual cost** | **$120/yr** |

Compare to the original estimate (with ViGEmBus + EV cert) of **~$400/yr**. **HIDMaestro saves ~$280/yr** and eliminates the entire driver-signing pipeline.

## 10. Performance budget

Realistic numbers for the new stack. These are the targets we hit and verify with the benchmarking plan below.

| Scenario | CPU | RAM (RSS) |
| --- | --- | --- |
| **Idle** (paired, no game running) | 0.1–0.3% | 15–30 MB |
| **Session** (60–120 Hz GamepadState, 60 Hz telemetry, 5 Hz heartbeat) | 1–3% | 30–60 MB |
| Worst case (2 phones paired, double the rate) | 4–6% | 50–80 MB |

**Disk footprint**: ~15–30 MB total install (5–15 MB Rust binary, 5–10 MB HIDMaestro user-mode artifacts, plus a few KB of config and a few MB of logs).

**Why the new architecture is materially lighter than the old one:**

- The old design had Rust layout parsing, binding resolution, curve math, wheel accumulator, and deadzone math all on the PC. All of that is now on the phone.
- The hot path is **just submit 14 bytes to HIDMaestro** — no decode, no math, no allocation. `bytemuck` makes the read a zero-copy cast.
- HIDMaestro is user-mode; no kernel memory, no testsigning mode.
- tokio is event-loop based; no busy-waiting, no GC pauses.

**Comparison to competitors:**

| Product | RAM (session) | CPU (session) |
| --- | --- | --- |
| **Our relay (target)** | 30–60 MB | 1–3% |
| SimHub | 100–300 MB | 2–5% |
| reWASD | ~50 MB | <1% |
| Parsec | 100–200 MB | 2–5% |

We should land 3–5× lighter than SimHub, the closest "lives in your tray while you race" competitor.

**Hardware floor:** effectively zero. Any Windows 10 1809+ / Windows 11 PC with a dual-core CPU and 50 MB free RAM can run the relay. The constraint is the game (Forza) and the GPU, not the relay.

### Benchmarking plan

These numbers are targets, not measurements. The benchmarking happens in three phases:

**Phase 0 (foundation):**
- Build with `release` profile, `strip = true`, `lto = true`, `panic = "abort"`. Measure binary size with `cargo bloat`.
- Run the empty binary, measure RSS via `/proc/<pid>/status` (Linux) and `Get-Process` (Windows).

**Phase 1 (WS server + GamepadState):**
- v0.1 spike: synthetic GamepadState at 120Hz, measure RSS + CPU%.
- Use `cargo-nextest` integration test that runs for 5 minutes and reports `metrics::histogram!` percentiles.

**Phase 4 (Windows integration):**
- Real Windows VM with Forza running. Measure RSS, CPU%, frame drops over a 30-minute session.
- Add the numbers to a `BENCHMARKS.md` so users can see real-world performance.

**CI integration:**
- `cargo bloat --release` on every PR, fail if binary size grows by >10%.
- A nightly job that runs the spike and reports RSS, fail if it exceeds 60 MB.

## 11. What this commits us to

- The `VirtualGamepad` trait abstraction (unchanged).
- The `HidMaestroGamepad` Windows impl (~200 lines of FFI binding).
- WiX 4 + Azure Artifact Signing + self_update for distribution.
- The 4-workflow CI setup.
- `cargo-nextest` + `proptest` + `mockall` for testing.
- `tracing` + `metrics` + `posthog` for observability.
- The performance budget above (15–30 MB RSS idle, 30–60 MB during session, <3% CPU).

## 12. TBDs for the user

- **HIDMaestro vs waiting for a Rust SDK** — HIDMaestro doesn't have an official Rust SDK. We write our own ~200-line FFI binding. Acceptable trade, or do you want to wait for community SDK activity? (None in progress as of 2026-08.) My recommendation: write the binding ourselves. It's a one-time cost.
- **`cargo-dist`** — a newer tool that generates installers + uploads to GitHub Releases. Could replace our hand-rolled WiX 4 + release workflow. Worth evaluating but not blocking.
- **OpenTelemetry SDK** — Traces API is still Beta in 2026. Skip until stable. Use `tracing` + `metrics` + PostHog for v1.
- **iOS / macOS CI** — skip for v1. The relay is Windows-only.
- **Custom Kernel Signers via WDAC** — for enterprise customers who want to pin our EV cert as a kernel signer. Niche; defer to v2+.
- **Performance regression threshold** — how strict should the CI gate be? Recommend: `>10% binary size growth` or `>60 MB RSS` fails the build. Looser?

## Related

- [Decision 0011 — HIDMaestro as the virtual gamepad](../decisions/0011-hidmaestro-virtual-gamepad.md) — the new accepted decision (HIDMaestro, not ViGEmBus).
- [Decision 0003 — ViGEmBus as the virtual gamepad](../decisions/0003-vigembus-virtual-gamepad.md) — **superseded** by 0011.
- [`../research/async-ws-json-2026-brief.md`](../research/async-ws-json-2026-brief.md)
- [`../research/windows-distribution-2026-brief.md`](../research/windows-distribution-2026-brief.md)
- [`../research/testing-obs-ci-2026-brief.md`](../research/testing-obs-ci-2026-brief.md)
- [`../research/virtual-gamepad-2026-brief.md`](../research/virtual-gamepad-2026-brief.md) — the deep dive that surfaced the HIDMaestro finding.
