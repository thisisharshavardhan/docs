---
title: Mobile Framework — React Native vs Flutter
status: complete
last-updated: 2026-08-01
---

# Mobile Framework — React Native vs Flutter

A comparison of the two viable cross-platform options for the phone app, scored on the specific demands of a real-time game controller.

## The demands of *this* app

1. **WebSocket to local PC, target sub-20ms one-way phone-to-PC.** Plus p99 jitter matters more than mean.
2. **Live controller UI at 60+ fps.** Rotating wheel under finger, smooth pedal fills, RPM bar animation, telemetry HUD updating at 60Hz.
3. **Haptics (v2).** Core Haptics on iOS, VibratorManager on Android. Custom waveforms on iOS.
4. **Sensors at high frequency** (v2 tilt steering, but rate limits matter even in v1 for future-proofing).
5. **Layout editor (v2).** Drag, drop, resize, rotate, snap to grid on a canvas.
6. **Camera for QR scanning.**
7. **Small binary, fast cold start.** It's a controller — it should feel instant.
8. **Single codebase, iOS + Android.**

## Comparison

| Dimension | React Native (New Arch) | Flutter (Impeller) | Edge |
| --- | --- | --- | --- |
| **WebSocket** | Built-in `WebSocket` over JSI in the New Arch. Low overhead. | `web_socket_channel` (Dart `dart:io` `WebSocket`). Similar low overhead. | **Even** |
| **Canvas / live UI at 60fps** | `@shopify/react-native-skia` + Reanimated 3 worklets. Powerful, but glue-heavy. | Skia/Impeller (Metal on iOS, Vulkan on Android). Default renderer. Predictable, very smooth. | **Flutter** |
| **Haptics (v2)** | `react-native-haptic-feedback` — CHHapticPattern on iOS, `VibrationEffect` on Android. Fabric/TM compatible. | `haptic_feedback` — full AHAP on iOS, VibratorManager on Android. Slightly richer AHAP support. | **Even, slight Flutter** |
| **Sensors (accel/gyro)** | `react-native-sensors` / Expo Sensors — OS limit, ~200Hz ceiling. | `sensors_plus` — same OS ceiling. | **Even** |
| **Layout editor (v2)** | `react-native-gesture-handler` + Reanimated. Excellent drag/snap, but rotation/snap-to-grid composition is manual glue. | `GestureDetector` + `InteractiveViewer` + `Transform` + `RenderObject` hit-testing. More ergonomic for drag/resize/rotate handles out of the box. | **Flutter** |
| **QR scanning** | `react-native-vision-camera` + `vision-camera-code-scanner`. Solid. | `mobile_scanner` v6 (ML Kit). ~15–20% faster detection per community benchmarks. | **Flutter (narrow)** |
| **Build size (release)** | 20–40 MB. JS bundle + Hermes + native runtime. | 5–10 MB. AOT-compiled. | **Flutter** |
| **Cold start** | 600–1200 ms. New Arch improves this. | <300 ms. | **Flutter** |
| **Dev velocity** | Hot reload is good. State management mature. | Hot reload is excellent. State management simple and consistent. | **Flutter, slight** |
| **Known 2026 gotchas** | Bridgeless still trips up older libraries; Hermes memory pressure on long WS sessions; some libraries still migrating to New Arch. | Impeller Vulkan quirks on older Android; tree-shaking misses; iOS framework size grows with plugins. | Roughly tied; Flutter's gotchas are easier to work around. |

## Recommendation: **Flutter**

Three reasons, in order of weight:

1. **The live controller UI is the soul of this product.** Impeller (Metal/Vulkan, default in 3.27+) gives us a predictable 60fps under finger without heroic composition gymnastics. RN + react-native-skia + Reanimated can match it, but it costs more dev time and has more failure modes.
2. **The layout editor (v2) maps onto Flutter's gesture system naturally.** Drag/snap/rotate/resize handles are stock patterns there. RN's gesture-handler/Reanimated stack is more flexible but requires manual composition.
3. **Cold start matters for a "feels instant" controller.** Sub-300ms is the right ballpark. RN is closer to 1 second even on the New Arch.

RN remains competitive, and is the right pick if the team is JS-heavy. But for *this* app — real-time, graphics-heavy, instant-feel — Flutter is the better fit.

## Caveats and risks

1. **Flutter iOS framework size** grows quickly with plugins. mobile_scanner + haptic_feedback + sensors_plus + the live UI will inflate the IPA. Plan a size-audit pass before launch. Realistic target: sub-30MB IPA, sub-20MB is a stretch.
2. **Impeller Vulkan regressions on some older Android** devices (Flutter issue #164754 and follow-ups). Most are fixed; keep an eye on the GitHub issue tracker. A safe-mode Skia fallback is still possible in 3.32+.
3. **Haptic parity on Android is weaker than iOS.** When v2 ships haptics, Android will feel cruder. Don't cheap out — `haptic_feedback` on iOS gives us Core Haptics, which is what sim racers will feel.
4. **RN's New Arch is now stable** (Oct 2024), so the historical "RN is risky" argument has weakened. If anything pushes us back to RN, it would be team familiarity, not framework capability.

## Sources

- React Native New Architecture stable: [reactnative.dev/blog/2024/10/23](https://reactnative.dev/blog/2024/10/23/the-new-architecture-is-stable)
- Impeller default on Android: [medium.com/flutter](https://medium.com/flutter/impeller-default-android)
- Flutter 3.32 release notes: [medium.com/flutter](https://medium.com/flutter/announcing-flutter-3-32)
- `haptic_feedback` (Pub): [pub.dev/packages/haptic_feedback](https://pub.dev/packages/haptic_feedback)
- `react-native-haptic-feedback` (GitHub): [github.com/mkuczera/react-native-haptic-feedback](https://github.com/mkuczera/react-native-haptic-feedback)
- Expo Sensors: [docs.expo.dev](https://docs.expo.dev/versions/latest/sdk/sensors/)
- `mobile_scanner` (Pub): [pub.dev/packages/mobile_scanner](https://pub.dev/packages/mobile_scanner)
- Flutter vs RN vs native perf benchmark: [synergyboat.com](https://www.synergyboat.com/blog/flutter-vs-react-native-vs-native-performance-benchmark-2025)
- 2026 comparison: [shorebird.dev](https://shorebird.dev/blog/flutter-vs-react-native), [bolderapps.com](https://www.bolderapps.com/blog-posts/react-native-vs-flutter-2026)
