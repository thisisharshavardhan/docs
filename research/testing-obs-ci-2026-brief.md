# Testing, Observability & CI/CD — 2026 Brief

For a 5-crate Rust workspace (relay-core, relay-virtual-gamepad, relay-telemetry, relay-config, relay-bin) targeting Windows, with Linux dev, hot path at 60–120Hz, cold path HTTP.

## 1. Unit testing

`#[test]` + `cargo test` is the baseline. Three additions:

- **`cargo-nextest`** — process-per-test, parallel by default, 2–5× faster. Drop-in replacement. Same `#[test]` attributes.
- **`pretty_assertions`** — diff-based assertion output. Free productivity win.
- **`rstest`** — fixture / parameterised tests. Useful for protocol frame round-trips.

For async: `#[tokio::test]` with `current_thread` runtime for unit tests. `multi_thread` only for true concurrency tests.

## 2. Mocking & test doubles

- **`mockall`** — the standard. Use where the trait surface is wide and you need matchers / call counts.
- **Hand-rolled traits + fakes** — when the trait has 1–3 methods, a 30-line struct is more readable than a generated mock.
- **`wiremock`** for HTTP fixtures (backend integration).
- **`tokio-test`** for tokio internals.

**For our case:**
- Fakes over mocks for the WebSocket transport (a 50-line `FakeWs`).
- `wiremock` for HTTP.
- `mockall` on the `VirtualGamepad` trait (where it lets Linux CI exercise the consumer logic without touching HIDMaestro).
- For Forza UDP: a raw tokio `UdpSocket` bound to `127.0.0.1:0` and a 50-line "fake Forza" that sends canned Sled packets.

## 3. Property-based testing

`proptest` is the 2026 default. Stateful testing via `proptest-state-machine`. Better shrinking than `quickcheck`. `arbitrary` is the lightweight alternative.

**What to property-test here:**
- **Layout file parsing** — random JSON, no panics, round-trip stable. High ROI because user-uploaded configs are untrusted input.
- **WebSocket frame encoding** — encode → decode → equal, across all `GamepadState` enum variants.
- **Forza telemetry parsing** — fuzz against packet headers; bad packets return `Err`, not panic.
- **`cargo-fuzz` + `arbitrary`** for the same surfaces.

## 4. Integration testing

- **`tests/` directories per crate** plus a top-level `tests/` for cross-crate scenarios.
- **Mock phone** — a tokio task that generates `GamepadState` frames at configurable rates, pushes them through the same pipeline.
- **Capture-replay for telemetry** — record a `.pcap` of Forza UDP traffic once, replay via a `tokio::net::UdpSocket` reading from the pcap. Standard pattern.
- **End-to-end HTTP** — `wiremock` in the same process as the relay.
- Run integration tests in CI under both `cargo nextest` and the workspace feature set. Use `tempfile::TempDir` for filesystem isolation.

## 5. Code coverage

**`cargo-llvm-cov`** is the 2026 winner. Rustc 1.87+ for install, works on Linux/Windows-msvc, supports workspaces, region+branch coverage.

**Critical caveat**: `cargo-llvm-cov` does **not** support `x86_64-pc-windows-gnu` (the cross-compile target we use). Strategy:
- Track coverage on Linux CI for the 95% platform-agnostic code.
- For the Windows-only 5% (`relay-virtual-gamepad`'s HIDMaestro FFI), rely on Windows CI runners + manual smoke tests.

Codecov.io (free for 5 users). `--fail-under-lines 70` as a soft floor.

## 6. Linting

- **`clippy`** with `#![warn(clippy::pedantic)]` on lib crates. `[lints]` table workspace-wide.
- **`rustfmt`** with `rustfmt.toml` (max_width=100, edition=2024, group_imports=StdExternalCrate).
- **`cargo-deny`** for license + advisory + ban + source checks.
- **`cargo-machete`** for unused dependencies.
- **`cargo-geiger`** for `unsafe` count. Gate on this number in CI.

## 7. Logging

`tracing` 0.1 + `tracing-subscriber` 0.3.

- `tracing-subscriber` (fmt layer with JSON for prod, pretty for dev).
- `tracing-appender` for file rotation (rolling daily, keep 7).
- **Hot path**: don't create a span per frame. Use `metrics::counter!` increments.
- **Cold path**: full spans, JSON, INFO level.

## 8. Metrics & observability

- **`metrics` crate + `metrics-exporter-prometheus`** — minimal, well-known.
- **`posthog-rust`** for product analytics events. First-class Rust support since 2024.
- Skip OpenTelemetry SDK for now (Traces still Beta in 2026).

**Minimum viable setup:**
- `metrics` with the Prometheus exporter on `/metrics` (localhost only).
- Counters: `frames_sent_total`, `frames_dropped_total`, `ws_reconnect_total`, `hidmaestro_errors_total`.
- Histograms: `frame_encode_duration_seconds`, `http_request_duration_seconds`.
- PostHog events for product funnel.

## 9. Error handling

`thiserror` v2 for libraries, `anyhow` for binaries. `thiserror` v2 added `#[backtrace]`, requires Rust 1.73+.

Rule: every crate's public API uses `thiserror`. `relay-bin` and cold-path orchestration use `anyhow`. Don't mix within a layer.

## 10. CI/CD on GitHub Actions

Four workflows. All use `Swatinem/rust-cache@v2`.

### `ci.yml` — Linux fast feedback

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

### `windows.yml` — Windows CI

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

## 11. Release & versioning

`cargo-release` (0.25+) for tag-driven releases. `Cargo.toml` workspace version is the single source of truth. `cargo-semver-checks` in CI catches accidental breaking changes in public APIs.

## 12. Documentation

- `rustdoc` + `#![warn(missing_docs)]` on library crates.
- `docs.rs` automatic builds.
- `mdbook` for `docs/` content (already in place). Add `mdbook build && mdbook test` in CI to verify code blocks.

## 13. Concrete recommendation

**Crates:**

| Concern | Crate | Version |
| --- | --- | --- |
| Test runner | `cargo-nextest` | 0.9 |
| Assertions | `pretty_assertions` | 1 |
| Property tests | `proptest` | 1 |
| HTTP mocking | `wiremock` | 0.6 |
| Trait mocking | `mockall` | 0.15 |
| Fuzz | `cargo-fuzz` | 0.13 |
| Coverage | `cargo-llvm-cov` | 0.6 |
| Lint | `clippy`, `rustfmt` | stable |
| Deps | `cargo-deny` | 0.19 |
| Unsafe | `cargo-geiger` | 1 |
| Unused | `cargo-machete` | 0.7 |
| Logging | `tracing`, `tracing-subscriber` | 0.1 / 0.3 |
| File rotation | `tracing-appender` | 0.2 |
| Metrics | `metrics`, `metrics-exporter-prometheus` | 0.24 / 0.16 |
| Analytics | `posthog-rust` | latest |
| Errors (lib) | `thiserror` | 2 |
| Errors (bin) | `anyhow` | 1 |
| Release | `cargo-release` | 0.25 |
| Semver | `cargo-semver-checks` | latest |
| Docs | `mdbook` | 0.4 |

**Quality gates (all PRs):**
1. `cargo fmt --check`
2. `cargo clippy --workspace --all-targets -- -D warnings`
3. `cargo nextest run --workspace --all-features`
4. `cargo deny check`
5. `cargo machete`
6. `cargo semver-checks`
7. `cargo llvm-cov` uploaded to Codecov

## Sources

- [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) — coverage
- [mockall](https://github.com/asomers/mockall) — trait mocking
- [thiserror](https://github.com/dtolnay/thiserror) — library errors
- [tracing](https://github.com/tokio-rs/tracing) — structured logging
- [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) — dependency linting
- [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache) — v2 caching
- [proptest](https://github.com/proptest-rs/proptest) — property-based testing
- [cargo-nextest](https://github.com/nextest-rs/nextest) — test runner
- [wiremock-rs](https://github.com/LukeMathWalker/wiremock-rs) — HTTP mocking
- [mdBook](https://github.com/rust-lang/mdBook) — documentation
- [cargo-release](https://github.com/crate-ci/cargo-release) — versioning workflow
