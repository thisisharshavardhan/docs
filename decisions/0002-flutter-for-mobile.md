---
title: "0002 — Flutter for the Phone App"
status: accepted
last-updated: 2026-08-01
---

# 0002 — Flutter for the Phone App

## Status

Accepted.

## Context

The phone app must render a 60fps live controller UI, stream touch events over WebSocket with sub-20ms latency, and (in v2) do haptics, high-rate sensors, and a drag/drop layout editor. It must ship to iOS and Android from a single codebase. The existing `Controller-website/` directory contains a Vite + React + TypeScript scaffold, but the user has stated the goal is **the best possible app in the market** — not the fastest prototype.

## Decision

**Build the phone app in Flutter, targeting iOS and Android.**

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **React Native (with the New Architecture)** | Viable. Best ecosystem if the team is JS-heavy. Loses on canvas / live UI smoothness, build size, and cold start. |
| **Flutter** | **Chosen.** Wins on canvas / live UI (Impeller), build size (~5–10MB), cold start (<300ms), and the layout editor ergonomics. |
| **Native iOS (Swift) + Native Android (Kotlin)** | Best per-platform polish, but two codebases, two feature parity cliffs, much higher dev cost. Out for v1. |
| **Kotlin Multiplatform** | Interesting but less mature for graphics-heavy UI. Out for v1. |
| **PWA / web app** | Out. Haptics on iOS is gutted in the browser. "Best in market" rules out the PWA path. |

## Consequences

**Good**

- Single Dart codebase, two store-front apps.
- Impeller (Metal on iOS, Vulkan on Android) gives us a predictable 60fps under finger for the live controller UI.
- `mobile_scanner` (ML Kit) is fast and reliable for QR.
- `haptic_feedback` and `sensors_plus` are mature packages that expose Core Haptics on iOS and VibratorManager on Android when we get to v2.
- Flutter's `GestureDetector` + `InteractiveViewer` + `Transform` composition is the cleanest way to build the v2 drag/drop/rotate/resize layout editor.
- Sub-300ms cold start matches the "feels instant" promise for a controller.

**Bad / commitments**

- iOS IPA size grows quickly with plugins. Budget a size-audit pass before launch. Target sub-30MB.
- Impeller has had Vulkan regressions on some older Android devices. Most are fixed; keep an eye on the GitHub issue tracker.
- Android haptics will feel cruder than iOS, even at parity code. The user will notice. Not a v1 issue (haptics are v2), but worth flagging.
- The `Controller-website/` Vite scaffold becomes throwaway. Existing code there can be mined for ideas (e.g. the phased PLAN) but is otherwise archived.

**Operational**

- Need a Mac for iOS builds. No way around that.
- Flutter version pinning matters — Impeller behavior shifts between minor versions. Pin and upgrade deliberately.
- App Store review: haptics and sensor usage will require careful Info.plist / manifest entries. Plan for one rejection cycle.

## Related

- [`../research/mobile-framework.md`](../research/mobile-framework.md)
- [`../architecture/components.md`](../architecture/components.md) — what the phone app owns
