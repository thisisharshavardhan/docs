---
title: Competitive Landscape
status: complete
last-updated: 2026-08-01
---

# Competitive Landscape

A scan of the existing market for phone-as-gamepad apps, sim racing dashboards, controller remappers, and adjacent tools. Honest assessment, with dead projects marked as dead.

## Direct competitors — phone-as-gamepad

| Product | Status | What it does | What it's missing | Pricing |
| --- | --- | --- | --- | --- |
| **Monect PC Remote** | Active | Phone-as-pad with layout editor and community-shared layouts. Closest to a competitor on the *editor* axis. | Zero telemetry, no sim DNA, generic UX, no rotating wheel. | Free / paid tiers |
| **Mobile Gamepad** | Active, niche | Phone-as-pad, basic layouts. | No editor, no telemetry, dated UI. | Free / ads |
| **DroidJoy** | Active | Phone-as-pad. | No sim focus, no editor, weak community. | Free / paid |
| **Peacock** | Defunct | Was a phone-gamepad project. | Project appears dead or vaporware in 2026. | — |
| **Gamepad Server** | Defunct | Legacy phone-pad server. | No longer maintained. | — |
| **VRosity** | Niche | Mobile touch gamepad. | Not racing-focused, no sim telemetry. | Free |

**Verdict:** Monect is the most direct competitor on the *input + editor* axis, but it has zero telemetry, no sim-focused presets, and no rotating wheel UI. It does not occupy our wedge.

## Adjacent tools — sim dashboards on phone

| Product | Status | What it does | What it's missing |
| --- | --- | --- | --- |
| **SimHub** | Active, dominant | Telemetry dashboards on phone/tablet; integrates with many sims and hardware. | Display-only. Does not take input. |
| **SIM Dashboard** | Active | Phone/tablet dashboard driven by sim telemetry. | Display-only. |
| **DR Sim Manager** | Active | Multi-sim telemetry and integration. | Display + automation. Not a controller. |

**Verdict:** SimHub and SIM Dashboard own the *telemetry display on phone* half of our wedge but explicitly do not take input. We complement them; we don't compete with them.

## Adjacent tools — wheel-base tuning apps

| Product | Status | What it does | What it's missing |
| --- | --- | --- | --- |
| **Fanatec App (2024–25)** | Active | Phone + Win-PC + telemetry + wireless tuning of Fanatec wheels. | **Hardware-locked to Fanatec.** Does not work without a Fanatec wheel base. |

**Verdict:** This is the closest *spiritual* competitor. Same shape: phone, PC, telemetry, wireless. Different value proposition: Fanatec exists to sell wheels. We exist for *all* sim racers on *any* setup — software-only, no hardware dependency.

## Adjacent tools — streaming / remote-play overlays

| Product | What it does | What it's missing |
| --- | --- | --- |
| **Moonlight** | Game-streaming client. Ships a "Touch Steering Wheel" virtual gamepad overlay. | No telemetry, no editor, no sim layouts. Wheel is a generic touch UI. |
| **Steam Link** | Same family as Moonlight; has touch-input overlays. | Same: no telemetry, no editor, no sim focus. |
| **Parsec** | Low-latency remote play. Ships a virtual gamepad feature. | Generic gamepad, no sim tuning, no editor. |

**Verdict:** These have a rotating-wheel-on-phone *visual* but no telemetry, no editor, no sim layouts. They are substitutes for the "I want to play on my phone" use case, not for "I want a real sim controller."

## Adjacent tools — virtual gamepad / remap (PC-side)

| Product | What it does | Relevance |
| --- | --- | --- |
| **BetterJoy** | Emulates Xbox 360 from Nintendo Joy-Cons. | Validates the ViGEmBus-from-userland pattern; not a phone input. |
| **DS4Windows** | DualShock 4 → Xbox 360 wrapper. | Same: not a phone input. |
| **reWASD** | Commercial remapper; ships an EV-signed ViGEmBus. | **Direct precedent for our driver-signing path.** |
| **JoyShockMapper** | Gyro/motion input mapper for console pads. | Precedent for sensor-driven control schemes (relevant for tilt steering). |
| **AntiMicroX** | Generic input remapper. | Out of scope. |
| **InputMapper** | Commercial, proprietary. | Out of scope. |

**Verdict:** reWASD is the precedent for "small team shipping a virtual gamepad commercially on Win 11 24H2+." Their EV-signed ViGEmBus distribution is the model to follow.

## Where the gap is

No product has **all four** of:

1. Phone-as-input
2. Sim-racing focus
3. Rotating wheel UI
4. Telemetry-on-wheel (RPM, gear, speed, tires)

Closest competitors on each axis:

- **Editor + phone-input:** Monect
- **Telemetry on phone:** SimHub, SIM Dashboard
- **Phone + Win-PC + telemetry + wireless:** Fanatec App (hardware-locked)
- **Rotating wheel visual on phone:** Moonlight, Steam Link (no telemetry, no editor)

**The bundle is unoccupied.** This is a real category, not a feature on someone else's product.

## Strategic implications

1. **Our positioning is "Fanatec App without the hardware lock"** — but we should not say that publicly. Just build it and let the comparison happen.
2. **We are complementary to SimHub, not competitive.** SimHub is for users who already have a wheel and want dashboards. We are for users who don't.
3. **Monect is the only "real" head-to-head competitor** for the phone-input + editor axis. We can win by being the obvious choice for sim racers — Monect is general-purpose and shows no sim DNA.
4. **Moonlight's "Touch Steering Wheel" is a useful reference for UX shape** but the moment a sim racer tries to actually use it, they hit the absence of telemetry. That's our pitch.

## Sources

- Monect PC Remote: [monect.com](https://www.monect.com/)
- SimHub: [simhubdash.com](https://www.simhubdash.com/)
- SIM Dashboard: [sim-dashboard.com](https://www.sim-dashboard.com/)
- Fanatec App: [fanatec.com](https://www.fanatec.com/)
- Moonlight: [moonlight-stream.org](https://moonlight-stream.org/)
- reWASD: [rewasd.com](https://www.rewasd.com/)
- BetterJoy: [github.com/davidobot/betterjoy](https://github.com/davidobot/betterjoy)
