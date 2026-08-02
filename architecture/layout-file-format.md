---
title: Layout File Format Spec
status: active
last-updated: 2026-08-01
---

# Layout File Format Spec

The schema for the `.layout.json` files that the phone app produces, the backend stores, and the PC consumes. This is the contract between components — getting it right is what makes adding new control types, new games, and new visual styles cheap.

> **Companion files:**
> - [`layout.schema.json`](./layout.schema.json) — formal JSON Schema 2020-12 definition
> - [`example-forza-default.json`](./example-forza-default.json) — worked example: the default Forza layout

## Design goals

- **Human-editable.** v2 ships a drag/drop editor on the phone. Files will be hand-tweaked in a text editor, version-controlled, diffed, and shared.
- **Cross-language.** Parseable by Rust (`serde`) and Dart (Flutter) without code generation. JSON + `serde` / `dart:convert` is enough.
- **Versioned.** Add new control types, new Xbox inputs, new visual styles without breaking old layouts. Old apps must be able to read new files (ignoring unknown fields).
- **Validatable.** Strict at upload, lenient at runtime. Editors reject bad data; players don't.
- **Tightly scoped.** Describes a phone-side controller UI, not a full scene graph. No animation timelines, no physics, no scripting.

## Format choice — JSON + JSON Schema 2020-12

| Option | Verdict |
| --- | --- |
| **JSON** | **Chosen.** Universal, human-editable, validatable, free parsers in both languages. |
| CBOR / MessagePack | No benefit — files are download-once, not streamed. Lose human editability and the validator ecosystem. |
| Protobuf | Demands IDL + codegen in two languages. Overkill. |
| YAML (Godot, SimHub) | Human-friendly but whitespace-fragile, third-party parsers required. |
| TOML | For flat config, not nested geometry. |
| Custom binary | Worst-case for the editor workflow. |

**Conventions:** UTF-8, LF line endings, 2-space indent, trailing newline. One JSON object per file. No comments (use a `_comment` field in metadata if you must annotate).

## Top-level structure

```json
{
  "layoutVersion": { "spec": "1.0.0", "schema": "https://simracing.app/schemas/layout/v1.0.0" },
  "metadata":       { "id": "...", "name": "...", "description": "...", "tags": [] },
  "author":         { "id": "...", "name": "...", "verified": false },
  "gameBinding":    { "gameId": "...", "versionRange": "..." },
  "referenceFrame": { "width": 1000, "height": 1000, "orientation": "portrait" },
  "defaultStyle":   { "color": "#...", "opacity": 0.9 },
  "controls":       [ { "id": "wheel", "kind": "wheel", "geometry": {...}, "style": {...}, "binding": {...}, "behavior": {...} } ]
}
```

## Class diagram

```mermaid
classDiagram
  class Layout {
    +LayoutVersion layoutVersion
    +Metadata metadata
    +Author author
    +GameBinding gameBinding
    +ReferenceFrame referenceFrame
    +DefaultStyle defaultStyle
    +Control[] controls
  }

  class Control {
    +string id
    +string kind  "wheel | pedal | paddle | button"
    +Geometry geometry
    +Style style
    +Binding binding
    +Behavior behavior
  }

  class Geometry {
    +float x  "0-1, normalized"
    +float y  "0-1, normalized"
    +float width  "0-1"
    +float height  "0-1"
    +Anchor anchor
    +float rotation  "degrees"
  }

  class Binding {
    +XboxInput xboxInput  "enum"
    +BindingKind kind  "button | axis-1d | axis-2d"
    +Curve curve
    +Deadzone deadzone
    +bool invert
    +float hysteresis
  }

  class GameBinding {
    +string gameId
    +string versionRange  "semver range"
    +string[] requiredCapabilities
  }

  Layout "1" *-- "many" Control
  Control "1" *-- "1" Geometry
  Control "1" *-- "1" Binding
  Control "1" *-- "1" Style
  Control "1" *-- "1" Behavior
  Control "1" --> "1" GameBinding : targets
```

## Versioning

Semver in `$id` (the schema URI) **plus** an explicit `layoutVersion` block in the body, mirroring Unity's two-tag approach (`fileVersion` + `m_EditorVersion`).

```json
"layoutVersion": {
  "spec": "1.0.0",
  "schema": "https://simracing.app/schemas/layout/v1.0.0"
}
```

- **Major** = breaking field/type change. Bumping requires a migration table on the backend.
- **Minor** = additive (new optional fields, new enum values). Old apps read it fine; new apps gain capability.
- **Patch** = cosmetic / comment / example fixes. Always safe.

On a layout-load mismatch:
- **Major mismatch** → reject, prompt migration.
- **Minor mismatch** → accept, apply defaults for unknown fields, log warning.
- **Patch mismatch** → accept, ignore.

The full schema URI on the body lets the PC fetch the right validator from the backend's schema registry if needed.

## Reference frame

Positions, sizes, and anchors are **normalized 0–1** floats over a declared reference frame. Rotation is **degrees clockwise from up**. The phone renderer multiplies by the actual screen dimensions at render time — no DPI baked into the file.

```json
"referenceFrame": {
  "width": 1000,           // virtual units; convention, not enforced
  "height": 1000,          // square is fine — phone is portrait, the file declares it
  "orientation": "portrait",
  "safeArea": {            // optional, 0-1 inset from each edge
    "top": 0.02,
    "right": 0.0,
    "bottom": 0.04,
    "left": 0.0
  }
}
```

**Why 0–1 and not pixels?** Sim racing buyers own phones ranging from a 5.4" iPhone Mini to a 6.9" Pro Max. Storing normalized coordinates makes a layout look right on all of them without per-device tweaking.

**Why a virtual width/height if everything is 0–1?** Convention + sanity check. Round numbers (`1000×1000`, `100×100`) help when eyeballing values in a text editor. The renderer ignores it.

**Anchor** is per-control, also 0–1 over the control's bounding box (default `{0.5, 0.5}` — center).

## Controls

Each control has `id`, `kind` (the discriminator), `geometry`, `style`, `binding`, and `behavior`. The `kind` field tells the renderer and the PC relay what shape and behavior to expect; it's a closed enum in v1.

### v1 control kinds

| `kind` | Shape | Maps to | Notes |
| --- | --- | --- | --- |
| `wheel` | Circle, rotates with touch | `LX` (or `RX`) | Spring-back, max rotation in degrees. |
| `pedal` | Rectangle, vertical or horizontal travel | `LT`, `RT`, `LY`, `RY` | Pressure-sensitive along its travel axis. |
| `paddle` | Rectangle, digital press | `A`, `B`, `X`, `Y`, `LB`, `RB` | Tap or hold; optional repeat. |
| `button` | Rectangle or circle, digital press | Any digital Xbox input | Hold-to-engage optional (handbrake). |
| `stick` | Circle, 2D thumb control | `LX`+`LY` or `RX`+`RY` | Optional deadzone shape (radial vs axial). |

v2 will add a `joystick` (analog stick with click) and probably `dpad`. New kinds are added as new `kind` values with backward-compatible `behavior` blocks.

### Geometry

Every control has the same geometry shape so the v2 editor can loop over them uniformly.

```json
"geometry": {
  "x": 0.5,        // center of the control, in normalized coords
  "y": 0.4,
  "width": 0.42,
  "height": 0.42,  // ignored for circle-shaped kinds (wheel)
  "anchor": { "x": 0.5, "y": 0.5 },  // pivot, default center
  "rotation": 0,   // degrees CW from up, for non-circular shapes
  "zOrder": 0      // render order, lower = behind
}
```

### Style

Visual presentation. Inherited from `defaultStyle` at the top level if not specified per control.

```json
"style": {
  "color": "#3a3a5a",         // fill, hex
  "borderColor": "#4a4a6a",   // optional
  "borderWidth": 2,           // px
  "opacity": 0.9,             // 0-1
  "icon": "wheel",            // key into our icon set; null = no icon
  "label": "Steering",        // optional
  "fontSize": 16,             // px (rendered after DPI multiply)
  "highlightColor": "#ffff66" // when the control is active
}
```

Colors are hex strings (not `{r,g,b,a}` objects) — universal, copy-pasteable, and our renderer clamps/validates them. If we ever need HSL or color profiles, we can add a sibling `colorSpace` field without breaking hex.

### Input binding

This is where the layout meets the game. The `binding` block says "this control's value, after deadzone and curve, drives *this* Xbox input."

```json
"binding": {
  "xboxInput": "LX",          // see XboxInput enum below
  "kind": "axis-1d",          // button | axis-1d | axis-2d
  "curve": {
    "type": "exponential",    // linear | exponential | custom-bezier
    "exponent": 1.5
  },
  "deadzone": {
    "min": 0.05,              // output below this is 0
    "max": 0.95,              // output above this is 1
    "type": "axial"           // axial (per-axis) | radial (2D)
  },
  "invert": false,            // flip the value (e.g. for left-hand throttle)
  "hysteresis": 0.01          // 0-1, anti-jitter near edges
}
```

#### `xboxInput` enum (closed in v1)

| Value | Use |
| --- | --- |
| `A`, `B`, `X`, `Y` | Face buttons. |
| `LB`, `RB` | Bumpers. |
| `LT`, `RT` | Triggers (analog). |
| `LX`, `LY` | Left stick (LX = axis-1d or axis-2d component; LY same). |
| `RX`, `RY` | Right stick. |
| `DPAD_UP`, `DPAD_DOWN`, `DPAD_LEFT`, `DPAD_RIGHT` | D-pad. |
| `START`, `BACK`, `GUIDE` | System. |

`xboxInput` is a single source of truth — no platform suffix. The PC relay submits this directly to HIDMaestro, which surfaces to XInput on Windows. iOS / Android control names don't leak into the format.

#### `curve` types

| `type` | Fields | Notes |
| --- | --- | --- |
| `linear` | — | Identity, `y = x`. |
| `exponential` | `exponent` | `y = x^exponent` for `x in [0,1]`. `exponent=1.0` is linear; `2.0` is "soft near zero, hard near max" (typical for pedals). |
| `custom-bezier` | `controlPoints: [[x,y], ...]` | Cubic Bezier for designer-grade shaping. v1 minimum 2 points, max 4. |

Don't reinvent beyond these three. They cover 95% of game-feel work.

### Behavior

Optional, per-control-kind. The v2 editor surfaces these. The phone renderer and the PC relay both honor them.

```json
"behavior": {
  "maxRotation": 450,         // wheel: max degrees either direction
  "springBack": true,         // wheel: return to center on release
  "springBackStiffness": 0.8, // 0-1
  "axis": "vertical",         // pedal: vertical | horizontal
  "pressure": true,           // pedal: true = full axis, false = digital
  "holdToEngage": true,       // button/paddle: true = continuous while held
  "repeatOnHold": false,      // paddle: re-fire while held
  "repeatIntervalMs": 100     // paddle: rate limit
}
```

## Game binding

Declares which game(s) the layout is for, and what telemetry the layout expects to render.

```json
"gameBinding": {
  "gameId": "forza-horizon-5",
  "versionRange": ">=1.0.0 <2.0.0",
  "requiredCapabilities": [
    "speed", "rpm", "gear", "tire-temp"
  ]
}
```

- `gameId` matches the PC relay's game registry (`forza-horizon-5`, `forza-motorsport-2023`, `assetto-corsa-competizione`, etc.).
- `versionRange` is a semver range. `">=1.0.0"` is the default; tighter ranges are for layouts tied to specific game builds.
- `requiredCapabilities` is the subset of `TelemetryFrame` fields the layout renders. The PC relay warns if a capability is missing.

`requiredCapabilities` is the cross-reference between the layout and the [telemetry abstraction](../decisions/0004-telemetry-abstraction.md). A layout that needs `tire-temp` won't render it on a game that doesn't expose tire temps — the renderer hides the widget gracefully.

## Author and visibility

```json
"author": {
  "id": "system",
  "name": "Built-in",
  "verified": true
}
```

Visibility is stored on the backend (private / unlisted / public), not in the file itself. The file is the data; the backend is the policy.

## Validation strategy

**Strict on write, lenient on read.**

- **Editor upload / backend write** — validate with JSON Schema 2020-12, strict: `additionalProperties: false` on top-level, `required` enforced, custom format checks. Bad layouts are rejected with a useful error.
- **Phone / PC load** — `serde(default)` (Rust) and Dart null-coalescing absorb unknown / missing fields. The app logs warnings and renders what it can.

This split is what OpenAPI 3.1 inherits from JSON Schema 2020-12: authors get safety, users get resilience.

The PC has a CI test that loads every public layout through every supported spec version. If a new spec breaks an old layout, we know before launch.

## Schema composition

**v1:** single file ([`layout.schema.json`](./layout.schema.json)), one `$defs` table, ~20 definitions. Easy to ship, easy to read.

**v2 (when the editor ships):** split into `control.schema.json`, `binding.schema.json`, `style.schema.json`, `metadata.schema.json` referenced via relative `$ref`, bundled at build time with `json-schema-bundler`. Each file gets its own `$id` and a stable URI. The split mirrors the editor's UI tabs.

## Evolution path

How we add things without breaking old files:

- **New control kind** — add to the `kind` enum and a new `Control` subschema. Old apps don't know it; renderer skips unknown `kind` with a console warning. v2 onwards: add the kind to the editor.
- **New Xbox input** — add to `xboxInput` enum. Old apps don't know it; PC relay falls back to "unbound" and surfaces a warning.
- **New curve type** — add to `curve.type` enum. Same fallback.
- **New telemetry capability** — add to the `TelemetryFrame` Rust struct and to the layout's `requiredCapabilities` enum. Old apps ignore the field; new apps render it.
- **Breaking change** (e.g. `curve` becoming a richer object) — bump major version, write a migration in the backend's `migrations/v1-to-v2/`, run on layout fetch.

## Worked example

The default Forza layout is in [`example-forza-default.json`](./example-forza-default.json). It contains:

- 1 `wheel` (rotates 450° each way, exponential curve, spring-back, bound to `LX`)
- 2 `pedal` (brake on `LT`, gas on `RT`, exponential pressure curves)
- 2 `paddle` (gear up on `A`, gear down on `X`)
- 1 handbrake-style `button` on `RB`, hold-to-engage
- 1 utility `button` on `START` for pause

Walk through the file in order: `layoutVersion` → `metadata` → `author` → `gameBinding` → `referenceFrame` → `defaultStyle` → `controls[]`. Each control is independently meaningful and can be moved/resized/recolored without breaking anything.

## What this spec deliberately does NOT cover

- **Animation** — no timelines, no keyframes. Telemetry drives the only "motion" (RPM bar filling, gear number changing). If v3 needs more, add a `animations` block as a separate concern.
- **Multi-page layouts** — one `controls[]` array per file. If we want tabs, that's a v3 thing.
- **Conditional visibility** — "show this control only when in manual gears" is not in v1. Editor doesn't need it day one.
- **Per-game overrides** — same layout looks the same across all Forza versions. Per-version variants are a separate file.

## TBDs for the user

- **`gameId` registry.** Who owns it? The PC relay? The backend? A shared registry endpoint? Affects how `gameBinding` is validated.
- **Custom curve presets.** Do we ship a `curvePresets[]` (e.g. "Forza default pedal", "touring car linear") or force users to author curves from scratch in the editor?
- **Telemetry capability naming.** The 13 fields in [`TelemetryFrame`](../decisions/0004-telemetry-abstraction.md) get a flat name. Should we namespace them (`vehicle.speed`, `tires.frontLeft.tempC`) to leave room for growth? The flat list is fine for v1; the question is whether to commit to it for v2.
- **Schema URI hosting.** The `https://simracing.app/schemas/layout/...` URI implies a real domain we control. For v1 we can just have a versioned `schema` field with a string and worry about the URL when we have the domain.
