---
title: "0006 — Full Layout Editor is v2"
status: accepted
last-updated: 2026-08-01
---

# 0006 — Full Layout Editor is v2

## Status

Accepted.

## Context

The user has stated the product must let users "use existing layouts or create their own with all his own customized settings and everything mapping with the corresponding xbox controls to the mobile controls." The question is whether the *full* drag/drop/resize/rotate/snap editor is in v1, or whether v1 ships the use-existing path with a tweak UI and the create-your-own path follows in v2.

## Decision

**v1 ships: pre-built per-game layouts + a Tweak UI (sensitivity, deadzone, pedal curve, invert, color theme). v2 adds: the full drag/drop/resize/rotate/snap layout editor, on the phone, with per-control Xbox mapping.**

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **A — Pre-built + Tweak UI in v1; full editor in v2** | **Chosen.** Ships the product. Editor is a v2 investment. |
| **B — Full editor from day one** | Out. The editor is months of design + implementation work. Shipping it in v1 doubles the time-to-launch and delays the moment we get real users in real cars. |
| **C — Editor in v1, but on a desktop web app** | Interesting middle ground. The phone gets pre-built + tweak. The editor lives in a web app, easier to build than a mobile editor. But it adds a third shipping surface to v1 and a mental-model split. Defer. |
| **D — Skip Tweak UI in v1 too** | Out. Without the Tweak UI, users who want anything beyond the default are stuck. That is a poor first impression. |

## Consequences

**Good**

- Time-to-launch is bounded. We are not building a mini-Figma in v1.
- The pre-built Forza layouts can be hand-tuned by us, which is itself a competitive advantage (curation, not configuration).
- Tweak UI is small and well-understood — sliders, toggles, color pickers. No novel design work.
- v2's full editor will benefit from real user feedback on what people want to change. We will not be guessing.

**Bad / commitments**

- "Make your own" is a promised feature, deferred. The marketing has to be honest about this. We can say "v1 ships curated layouts + tweak. v2 adds the full editor." That's a fine story.
- A handful of users will want to move a single button 5px to the left and will be frustrated. Acceptable. That frustration is also v2's pre-launch marketing.
- v2's editor is a non-trivial commitment. We are signing up for: drag/drop, resize, rotate, snap, undo/redo, per-control Xbox mapping, visual customization, save / share, and the layout file format that powers it. See [`../open-questions.md`](../open-questions.md) for the format work.

**Operational**

- Tweak UI is a few screens of standard Flutter widgets. Days of work, not weeks.
- The pre-built Forza layouts are an art project. We need to design them well. This is real design work but it's bounded — a handful of layouts, not an open canvas.

## Related

- [`../vision/scope.md`](../vision/scope.md) — v1 / v2 split
- [`../architecture/README.md`](../architecture/README.md) — the layout file format is the spine
- [`../open-questions.md`](../open-questions.md) — layout format design is still open
