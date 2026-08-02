---
title: Game Controller Project — Documentation
status: active
last-updated: 2026-08-01
---

# Game Controller Project

A premium phone-as-gamepad app for PC sim racing. The phone becomes a real, rotating steering wheel with telemetry-driven UI; the PC runs a lightweight relay that emulates a virtual Xbox controller and forwards phone inputs to the game.

This folder is the **single source of truth** for the product vision, technical decisions, research, and architecture. No code is being written until the plan is locked.

## How to navigate

| Folder | What lives here |
| --- | --- |
| [`vision/`](./vision/) | What we're building, why it wins, the v1/v2/future scope, and how it makes money. Start here. |
| [`research/`](./research/) | Competitive landscape, technology evaluations, and the telemetry spec survey that backs every major decision. |
| [`architecture/`](./architecture/) | The three-component system (PC relay, backend, phone app) and the contracts between them. |
| [`decisions/`](./decisions/) | Numbered decision records (ADR-style). Each captures one locked decision, the alternatives, and the reasoning. |
| [`open-questions.md`](./open-questions.md) | Things we have not yet decided. Updated as we close items. |
| [`assets/`](./assets/) | The original three notebook images from the brainstorm sessions. Renamed and re-homed so they stop being WhatsApp timestamps. |

## Diagrams

This doc set uses [Mermaid](https://mermaid.js.org/) for system diagrams, sequence diagrams, and class diagrams. Mermaid renders natively in GitHub, GitLab, VS Code, Obsidian, and most modern markdown viewers. If a viewer doesn't support Mermaid, the surrounding text still tells the story.

Diagrams live in `architecture/`, `research/`, and `decisions/`. They cover:

- The system map (3 components + 1 contract)
- The three data-flow scenarios (pairing, play, layout sync)
- The pairing protocol with the optional auth upgrade
- The per-game telemetry driver abstraction
- The `TelemetrySource` trait and its concrete impls
- The v1 / v2 / future release roadmap

## Project status

**Pre-build, planning phase.** Research is complete. Core technology decisions are locked. The product thesis and rough scope are in place. Detailed architecture (protocols, layout file format, backend stack) is sketched but needs more design work before code starts.

We are deliberately not building until the plan is refined. Per the user's instruction: *"plan things properly"*.

## Codebase context (existing)

Two folders already exist with prior scaffolding, both pre-dating the current research-backed plan:

- `../Controller-website/` — a Vite + React 18 + TypeScript web app scaffolded for the phone side. **This predates our decision to use Flutter.** A new Flutter project will be created when build starts. The existing scaffold is kept for reference and for any throwaway UI prototypes.
- `../PC-SOFTWARE/` — an empty Rust crate. Will host the PC relay when we start building.

These are mentioned so future-you doesn't wonder why there are two old code folders.

## Three-line project summary

1. **Phone app** (iOS + Android, Flutter) — rotating steering wheel, pedals, paddles, telemetry HUD, layout picker.
2. **PC relay** (Rust, Windows) — virtual Xbox 360 controller via HIDMaestro, reads Forza telemetry over UDP, ships touch events to the game.
3. **Backend** — auth, layout store, payments, accounts. v1 is minimal; v2 adds marketplace.

## How this doc set evolves

- A decision moves from `open-questions.md` into `decisions/000N-*.md` once it's locked, with the alternatives and reasoning captured.
- The architecture docs grow as the design firms up. They are deliberately incomplete right now — that is honest, not lazy.
- Research docs are append-only: we record what we learned; we don't revise conclusions in place.
