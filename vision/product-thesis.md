---
title: Product Thesis
status: active
last-updated: 2026-08-01
---

# Product Thesis

## One-liner

> **It should feel like Forza shipped its own phone controller — but better than the in-game phone app, with a rotating wheel, real telemetry, and layouts you can tune.**

## Who it's for

PC sim racers — primarily Forza Horizon 5 and Forza Motorsport — who:

- Don't have a physical wheel (most players; wheels are $300–$1000+).
- Want something better than a controller or keyboard.
- Already keep their phone in their hand, on the desk, or in a phone mount.
- Care about feel: a real rotating wheel UI, not a virtual stick.
- Care about feedback: knowing their RPM, gear, speed, and tire state at a glance.

Secondary audience: any PC player who wants a polished phone-as-gamepad for any racing or driving game.

## Why it wins

The market has three buckets, none of which does the whole job:

| Bucket | Examples | What they do | What they don't |
| --- | --- | --- | --- |
| Phone-as-gamepad | Monect, Mobile Gamepad | Layout editor, generic layouts | No telemetry, weak UI, no sim DNA |
| Sim dashboards | SimHub, SIM Dashboard | Telemetry, dashboards, hardware integration | Display-only, no input |
| Tuning apps | Fanatec App | Phone + Win-PC + telemetry + tuning | Hardware-locked to Fanatec wheels |

Our wedge: **all four of phone-input, sim-focus, rotating wheel UI, and telemetry-on-wheel** in one product. None of the above has the bundle. Fanatec is the closest spiritually — but they exist to sell wheels, so they're locked to a hardware brand. We work for *all* sim racers on *any* setup.

## The four differentiators

1. **On-screen rotating steering wheel.** Touch-rotates, like mobile racing games. Spring-back to centre. Not a virtual stick. This is the "looks legit" moment.
2. **Telemetry on the wheel UI.** Live RPM bar, gear indicator, speed, tire temperatures. Read from the game (Forza UDP Data Out), forwarded to the phone. The phone UI *reacts* to what's happening in the race. This is the "feels real" moment.
3. **Pre-built per-game layouts.** Curated, hand-tuned layouts for Forza, dropped in with one tap. Tweak the knobs (sensitivity, deadzone, pedal curves). No community hunting required to get a good baseline.
4. **A layout editor powerful enough to make your own** (v2). Drag, drop, resize, rotate, snap. Map any phone control to any Xbox input. This is the "I made this for *my* car" moment.

## What "best" means here

Concretely, in priority order:

1. **It just works.** Install, scan QR, drive. No login. No tutorial. No "configure your firewall."
2. **It feels instant.** Sub-20ms phone-to-game latency, buttery 60fps UI.
3. **It feels like a controller.** Rotating wheel, not a stick. Real pressure curves, not linear.
4. **It looks like a sim tool.** RPM bar, gear, speed. Tire temps. A driver cockpit on the phone.
5. **It's tunable.** Every knob exposed, sane defaults, no lock-in.

## What it is not

- Not a remote-play client (Moonlight/Steam Link/Parsec).
- Not a wheel base manufacturer (Fanatec/Logitech/Thrustmaster).
- Not a screen-mirroring app (Vysor).
- Not a controller remapper for keyboards (AntiMicroX/reWASD).
- Not a generic phone-as-pad for *all* games. We are sim-racing first.

## Visual reference

The original three notebook images (now in `assets/`) capture the earliest sketch of this idea. They are kept for historical reference and are **explicitly superseded** by the docs in this folder — the old plan has been refined significantly.

- [`assets/notebook-01-business-and-tech.jpeg`](../assets/notebook-01-business-and-tech.jpeg) — business idea + technical sketch
- [`assets/notebook-02-system-design.jpeg`](../assets/notebook-02-system-design.jpeg) — system architecture diagram
- [`assets/notebook-03-pc-software.jpeg`](../assets/notebook-03-pc-software.jpeg) — PC software responsibility list
