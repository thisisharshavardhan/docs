---
title: "0001 — Rust for the PC Relay"
status: accepted
last-updated: 2026-08-01
---

# 0001 — Rust for the PC Relay

## Status

Accepted.

## Context

The PC relay is a small Windows binary that runs in the background, opens a local WebSocket server, reads game telemetry, drives a virtual gamepad, and ships touch events from the phone to the game. The user has stated the binary must be **lightweight and fast**. The existing `PC-SOFTWARE/` directory already contains a Rust Cargo project skeleton, indicating the direction.

## Decision

**Write the PC relay in Rust, targeting Windows.**

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **C# / .NET** | Good Win32 / ViGEmBus bindings, but heavier runtime, slower cold start, and not as fun for the kind of low-level async work the relay needs. |
| **C++** | Fast, but verbose, slow iteration, and the safety guarantees matter for a driver-adjacent program. |
| **Go** | Reasonable choice, but ViGEmBus bindings are weak, and the build artifacts are larger than Rust for an equivalent binary. |
| **Node.js / Electron** | Out. The user explicitly does not want a heavy runtime. |
| **Tauri (Rust + webview)** | Interesting hybrid; would let us reuse a web-based settings UI. Worth revisiting for the tray UI, but the **core** relay is plain Rust. |

## Consequences

**Good**

- Single static binary. No runtime to install. ~5–15MB.
- `tokio` gives us battle-tested async I/O for WebSocket + UDP + shared memory polling on one runtime.
- `vigem-rust` provides a clean RAII wrapper around ViGEmBus.
- Strong type system catches whole classes of bugs in protocol / telemetry parsing code — exactly the code where mistakes hurt.
- Cold start measured in low hundreds of milliseconds, not seconds.

**Bad / commitments**

- ViGEmBus is the only viable virtual gamepad path. We are committing to the LizardByte fork's API. See [0003](./0003-vigembus-virtual-gamepad.md).
- The team needs to be comfortable with Rust's borrow checker. This is a real, ongoing cost in dev velocity for anyone new to the language.
- Windows-specific FFI (for game detection, installer, etc.) is Rust's least ergonomic area. We will end up with some `unsafe` blocks or `windows` crate bindings that need careful review.

**Operational**

- Cross-compilation to Windows from Linux/macOS is possible but not for the driver code. Driver build will happen on a Windows machine with a recent Visual Studio + WDK setup.
- Crash-reporting integration (e.g. `sentry-rust`) is solid. Use it.

## Related

- [0003 — ViGEmBus virtual gamepad](./0003-vigembus-virtual-gamepad.md)
- [`../research/virtual-gamepad-tech.md`](../research/virtual-gamepad-tech.md)
- [`../architecture/components.md`](../architecture/components.md) — what the relay owns
