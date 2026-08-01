---
title: "0010 — Input Architecture: Phone Does the Math, PC Just Executes"
status: accepted
last-updated: 2026-08-01
---

# 0010 — Input Architecture: Phone Does the Math, PC Just Executes

## Status

**Accepted.** Reverses the original design assumption (PC does layout binding, curve math, wheel accumulation) in favor of a thin-PC / fat-phone architecture.

## Context

The original architecture (designed in [`../architecture/websocket-protocol.md`](../architecture/websocket-protocol.md) and [`../architecture/pc-relay-build-plan.md`](../architecture/pc-relay-build-plan.md)) had the PC relay doing all the "controller logic":

- Layout binding resolution (which Xbox input does this on-screen control map to?)
- Curve math (linear / exponential / bezier)
- Deadzone handling
- Wheel rotation accumulation (signed-delta → absolute)
- Pedal pressure mapping (touch position → analog value)

The phone was just a "dumb" input surface: it sent raw touch + sensor events. The PC received them, applied the layout, and submitted the result to ViGEmBus.

The user has clarified that this is wrong. **All controller logic should live on the phone. The PC should just receive the final gamepad state and submit it to ViGEmBus.**

## Decision

**The phone is the controller. The PC is a transparent bridge.**

- The phone owns the layout file, the layout engine, the binding resolver, the curve math, the deadzone handling, the wheel rotation accumulator, the pedal pressure mapper, and every other piece of controller logic.
- The phone sends **final gamepad state** to the PC over WebSocket: button bitmask, trigger values, stick values. This is the exact state that ViGEmBus submits to the game.
- The PC receives that state and submits it to ViGEmBus. No translation. No math. No layout knowledge.
- The PC does not need to know which layout is active, what curves are applied, or what the user is doing on the phone. It just receives a gamepad state and forwards it to the game.

### What this concretely means

| | Before (old design) | After (this decision) |
| --- | --- | --- |
| Phone sends | Raw input events: `wheel.value=0.7, kind=axis-1d, controlId=1` | Final state: `lx=20000, lt=0, rt=180, buttons=0x0210, seq=42` |
| PC receives | Raw input events | Final state |
| PC applies | Layout binding, curves, deadzones, wheel accumulator | **Nothing.** Just submits. |
| PC submits to ViGEmBus | Computed Xbox state | Same state, byte-for-byte |
| Layout engine location | `relay-layout` Rust crate on the PC | Dart code on the phone |
| Where curves are computed | Rust | Dart |
| Where wheel rotation is accumulated | Rust (PC tracks absolute angle) | Dart (phone tracks absolute angle) |
| Where pedal pressure is computed | Rust | Dart |

### New WebSocket input frame

The `InputEventBatch` (0x01) frame is replaced by a `GamepadState` (0x01) frame. The phone sends the full gamepad state, not raw events. The PC submits this exact state to ViGEmBus without modification.

```mermaid
graph LR
  Touch["Touch + sensor events"] --> Layout["Layout engine<br/>(Dart)"]
  Curves["Curves, deadzones,<br/>wheel accumulator"] --> Layout
  Layout --> State["GamepadState<br/>(buttons, triggers, sticks)"]
  State -->|"WS binary frame<br/>14 bytes"| PC["PC relay<br/>(Rust)"]
  PC -->|"XInput submit<br/>(via ViGEmBus)"| Game["Forza"]
```

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Phone does the math, PC just executes (this decision)** | **Chosen.** Cleaner. Single source of truth. Simpler PC. |
| Phone sends raw events, PC does the math (original design) | Rejected. Two places to maintain controller logic. Updates require PC release. |
| Layout engine lives in a shared Rust crate compiled to WASM for the phone | Rejected. WASM-on-Flutter is doable but adds complexity. The Dart layout engine is simpler and the phone's native territory anyway. |
| Layout engine is a remote service the phone calls | Rejected. Latency. Hot path can't go through a server. |

## Consequences

**Good**

- **PC relay is much smaller.** Roughly 40% of the Rust code (binding resolver, curve math, wheel accumulator, layout parser) is gone. Smaller binary, fewer bugs, faster to build, easier to maintain.
- **Faster iteration on controller logic.** Adding a new control kind, a new curve type, or a new layout is a phone release only. The PC doesn't change.
- **Layout editor is the source of truth.** The v2 editor on the phone sees exactly what the phone sends. WYSIWYG.
- **PC relay could be open-sourced or replaced.** It's a thin bridge; a different team could write a compatible one. Decouples the phone-side innovation from the bridge.
- **Latency is slightly lower** in some paths — the phone knows the math and doesn't need to wait for round-trips to the PC.
- **Bandwidth is small.** 14 bytes per frame at 120Hz is 1.7KB/s. Negligible.

**Bad / commitments**

- **Phone does more work.** Slightly higher CPU on the phone. Modern phones handle this easily; not a real concern.
- **Layout file format interpretation lives only on the phone.** If we ever want a non-phone client (e.g., a desktop controller app, a web app), it has to re-implement the layout engine. Acceptable trade for v1.
- **The PC relay's `relay-layout` crate is removed.** The cargo workspace shrinks.
- **The WebSocket protocol breaks for any pre-launch implementation.** (No users yet, so no migration needed.)
- **The phone becomes a single point of failure for controller logic.** If the phone crashes, the PC has no state to fall back to. Mitigation: the phone sends a "release" frame on disconnect, the PC submits a neutral state.

**Operational**

- **Smaller Rust codebase = smaller attack surface.** ViGEmBus is the only Windows-specific dependency.
- **Faster PC release cycle.** The PC only changes when ViGEmBus or the protocol changes.
- **The phone becomes a more complex Dart codebase.** Slightly higher test burden on the phone side. Acceptable.

## What this commits us to

- The `GamepadState` frame format in the WebSocket protocol.
- The PC has no layout knowledge. It just receives gamepad states and submits them.
- The phone owns the entire layout pipeline: file format parsing, validation, binding resolution, curve math, deadzone handling, wheel accumulator, pedal pressure mapper, layout editor.
- Updates to the layout engine, the curve types, or the control kinds only need a phone release.

## What this does NOT commit us to

- The phone's specific implementation of the layout engine (Dart class structure, state management, etc.) — that's the teammate's call.
- The exact button bitmask mapping (we use the XInput standard, but a different mapping would also work as long as both sides agree).
- The phone sending the full state every frame. The protocol could evolve to send deltas (v2) or partial updates (v2). v1 is full state every frame.

## Related

- [`../architecture/websocket-protocol.md`](../architecture/websocket-protocol.md) — the new `GamepadState` frame definition.
- [`../architecture/pc-relay-build-plan.md`](../architecture/pc-relay-build-plan.md) — the simplified phase plan.
- [`../architecture/components.md`](../architecture/components.md) — what the PC owns vs what the phone owns.
- [`../architecture/data-flow.md`](../architecture/data-flow.md) — the play-scenario data flow.
- [`../architecture/layout-file-format.md`](../architecture/layout-file-format.md) — the layout spec, interpreted by the phone only.
