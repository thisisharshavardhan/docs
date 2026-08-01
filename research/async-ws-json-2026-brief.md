# Async Runtime + WebSocket + JSON — 2026 Brief

For a Windows PC relay receiving ~14-byte `GamepadState` frames at 60–120Hz on the hot path, sending 50-byte `TelemetryFrame` back, with a <20ms latency budget.

## 1. Async runtime

**`tokio` (multi-thread) is the only serious 2026 option** for a Windows-bound production Rust app. `async-std` is in maintenance mode. `smol` doesn't fit multi-source I/O. `monoio` and `glommio` are Linux-only (io_uring). Tokio's ecosystem — `tokio-tungstenite`, `axum`, `hyper`, `reqwest`, `tokio-stream` — is unmatched.

```rust
#[tokio::main(flavor = "multi_thread", worker_threads = 4)]
async fn main() { /* ... */ }
```

Cross-compile from Linux to `x86_64-pc-windows-gnu` works cleanly. Windows IOCP is supported.

## 2. WebSocket library

**`tokio-tungstenite` ≥ 0.26.2** is the 2026 pick. Mature, axum-friendly, cross-compile clean. The benchmark gap to `fastwebsockets` is now negligible for our use case (one or two phone connections). Skip `wtx` (fastest but no ecosystem), skip `fastwebsockets` (loses axum integration).

For our protocol (binary frames on the hot path, JSON on the cold path), `tokio-tungstenite` is exactly the right level of abstraction. The codec layer that splits each WebSocket binary message into `(type, version, payload)` is ~50 lines of hand-rolled code.

## 3. HTTP server

`axum` 0.8 if we add HTTP endpoints beyond WebSocket (e.g., `/compatibility.json` GET, `/healthz` for the tray app). If minimal, raw `hyper` 1.x saves ~150KB binary.

We probably want `axum` for the few HTTP endpoints we do need — middleware, routing, error handling, all built in.

## 4. JSON

`serde_json` for cold path. Our cold-path JSON is small (a few hundred bytes per message — PairAck, errors, capability queries). `sonic-rs` is faster but adds compile time and binary size for marginal benefit at our scale. Skip.

## 5. Zero-copy hot path

**`bytemuck`** for casting between byte buffers and `#[repr(C, packed)]` structs:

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

// In the WS handler:
let state: GamepadStateWire = *bytemuck::from_bytes(&buf[3..]);
```

Avoids allocation, no parser, no validation cost on the hot path. Same pattern for `TelemetryFrame`.

## 6. Channel patterns

`tokio::sync::mpsc::channel(64)` (bounded) for both inbound and outbound. `try_send` for backpressure — drop, never block. `tokio::task::spawn_blocking` around every FFI call (HIDMaestro's IOCTL is sync) so we don't block the runtime.

Hot-path task structure:

```rust
let (out_tx, mut out_rx) = mpsc::channel(64);
let (in_tx, mut in_rx) = mpsc::channel(64);

// Forwarder: phone → HIDMaestro
spawn(async move {
    while let Some(state) = in_rx.recv().await {
        let _ = tokio::task::spawn_blocking(move || {
            hidmaestro.submit_state(state.into())
        }).await;
    }
});

// Forwarder: HIDMaestro → phone (telemetry)
spawn(async move {
    while let Some(frame) = telemetry.next().await {
        if out_tx.try_send(frame).is_err() {
            metrics::counter!("frames_dropped_total", "direction" => "telemetry").increment(1);
        }
    }
});
```

## 7. Latency budget

- WS round-trip on home Wi-Fi: ~2–5 ms.
- HIDMaestro IOCTL: ~10–50 µs (claimed, see [virtual-gamepad-2026-brief.md](./virtual-gamepad-2026-brief.md)).
- tokio task scheduling: <1 ms typically.
- **Total phone-to-game**: comfortably under 20 ms one-way.

## 8. Common pitfalls

- **FFI blocking calls** in async context. Always wrap in `spawn_blocking`.
- **Unbounded channels** — never. Always bounded, with `try_send` and drop semantics.
- **Allocation on the hot path** — `String`, `Vec`, `HashMap` allocations add up at 120Hz. Use stack-allocated byte buffers and `bytemuck`.
- **Logging on the hot path** — `tracing::info!` per frame is 120 log lines/sec. Use `metrics::counter!` instead, or sample heavily.
- **tokio runtime configuration** — `worker_threads` should match CPU cores. Default is 1 per core; that's fine. `enable_io()` / `enable_time()` are auto-enabled by `#[tokio::main]`.

## 9. Concrete recommendation

`tokio` + `tokio-tungstenite` + `serde_json` (cold path only) + `bytemuck` (hot path) + `axum` (if HTTP). Bounded `mpsc::channel(64)` for both directions, `try_send` for backpressure, `spawn_blocking` for FFI.

## Sources

- [tokio-rs/tokio](https://github.com/tokio-rs/tokio) — async runtime
- [snapview/tokio-tungstenite](https://github.com/snapview/tokio-tungstenite) — WebSocket
- [axum](https://github.com/tokio-rs/axum) — HTTP framework
- [bytemuck](https://github.com/Lokathor/bytemuck) — zero-copy
