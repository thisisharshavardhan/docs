---
title: Business Model
status: active
last-updated: 2026-08-01
---

# Business Model

The actionable plan for how the product makes money. The underlying research is in [`../research/pricing-and-revenue.md`](../research/pricing-and-revenue.md). This doc captures the **synthesis and recommendation**; the research doc is the record of what we learned.

> **Status:** Recommendations are firm, but the final pick (Structure A vs B vs C) is awaiting the user's call. See the open question at the bottom.

## TL;DR

- **Pricing:** free v1 + $39 lifetime Pro when v2 ships. Matches `reWASD` Advanced head-to-head. Sim racers buy $300+ wheels; $39 lifetime is comfortably inside their willingness to pay. Captures both subscription-friendly and subscription-resistant buyers.
- **Revenue stack (first 1–2 years):** base app + Pro tier → affiliate → coaching integration → premium content packs → team/league tools → white-label / API.
- **Hard constraints** — never paywall latency, basic steering reliability, local operation, telemetry UI, or pre-built Forza layouts. Those are the v1 promise; breaking them is the fastest way to torch trust.

## The pricing structure

```mermaid
graph LR
  V1["v1 (free, no monetization)<br/>rotating wheel, pre-built layouts, telemetry HUD<br/>local-pair-only, no haptics, no editor"]
  V2["v2 launches Pro<br/>$39 lifetime (or $19 founder)<br/>haptics, editor, all sims, advanced telemetry<br/>+ affiliate page"]
  Y2["Year 2<br/>coaching integration, premium content packs<br/>team/league tools"]
  Y23["Year 2-3<br/>white-label / B2B SDK, API access"]

  V1 ==> V2
  V2 ==> Y2
  Y2 ==> Y23

  classDef v1Box fill:#dcfce7,stroke:#15803d,color:#000
  classDef v2Box fill:#dbeafe,stroke:#1d4ed8,color:#000
  classDef y2Box fill:#e9d5ff,stroke:#7c3aed,color:#000
  classDef y23Box fill:#fef9c3,stroke:#a16207,color:#000
  class V1 v1Box
  class V2 v2Box
  class Y2 y2Box
  class Y23 y23Box
```

### Three structures, one clear recommendation

| Structure | What it looks like | Pros | Cons |
| --- | --- | --- | --- |
| **A. Free + $39 lifetime Pro** *(recommended)* | v1 free forever. v2 Pro = $39 one-time: haptics, editor, all sims, advanced telemetry. $19 major-version upgrade every 18–24 months. Founder tier: first 500 Pro at $19. | Matches `reWASD` Advanced. Lifetime captures everyone. No churn. Clean story. | Hard to predict revenue. "Lifetime" is a long promise. |
| **B. $4.99/mo or $39.99/yr + $79 lifetime** | Subscription primary, with lifetime escape hatch. | Predictable revenue, funds ongoing compat. Lifetime captures subscription-resistant. | Subscription feels unjustified if new content is slow. Constant "is it worth it" pressure. |
| **C. $29.99 lifetime + marketplace (20–30% take)** | Cheap ownership, ecosystem-driven revenue. | Lowest adoption friction. Best long-term ceiling. | Marketplace needs review culture that doesn't exist yet. Steam 2015 is the warning. |

**My pick: A**, with B's lifetime as a backup if cash-flow becomes a problem. C is something to migrate to *after* we have an active user community policing layout quality.

### What "genuinely useful free v1" means concretely

- Rotating wheel, pedals, paddles, handbrake.
- Telemetry HUD: RPM bar, gear, speed, tire temps.
- Pre-built Forza layouts + tweak UI (sensitivity, deadzone, curve, invert).
- Local-pair-only — no login to play.
- A sim racer can complete a full race weekend on free.

### What we must NOT paywall (any structure)

- **Latency.** Sub-20ms is the product's reason to exist.
- **Basic steering reliability.** Wheel, pedals, paddles, handbrake.
- **Local operation.** It must work without the cloud, even if our backend is down.
- **Telemetry UI display.** Read-only RPM/gear/speed is the v1 "wow" moment.
- **Pre-built Forza layouts.** The curated baseline that proves the bundle works.

We paywall **expressive power** (editor), **continuous compatibility** (more sims, post-launch), and **actuator output** (haptics). We never paywall **baseline playability**.

## The revenue stack

### v1 (launch)

- **Base app, free, no login required.** Local pair, pre-built Forza layouts, telemetry UI display-only.
- **No monetization beyond the app itself.** Earn the right to ask for money by shipping a great free product first.
- (Optional: open a waitlist for "founder" Pro at $19 lifetime for the first 500. Cash-flow positive at launch, no UX cost.)

### v2 (haptics + editor + more sims)

- **$39 lifetime Pro** launches. Includes haptics, full layout editor, all sims, advanced telemetry, future major-version upgrades for the first 18–24 months.
- **Affiliate page** — "Wheels we'd buy" / "Pedals we'd buy" with disclosed tracked links to Fanatec, Moza, Simucube direct stores (and Amazon as a fallback). Editorial integrity is the product.
- **No marketplace yet.** Wait for review culture.

### Year 1–2

- **Coaching integration.** Don't build a booking engine — integrate. Show a "Book a coach" link per user, take 10–20% on bookings routed through us. Vet coaches before listing.
- **Premium content packs** *(only after v2's editor ships)*. Famous sim racers' "Pro Layouts" packs. Strict curation. Per-pack pricing, 70/30 split favoring creators.
- **API access** — instrument from day one, don't promote. Sim racing's telemetry culture is unusually technical; a small cohort will script their own controllers.

### Year 2+

- **Team/league tools.** Native team-branded layouts, telemetry review, league standings. $5–$20/seat/mo. Underpriced in the space — Discord bots and spreadsheets dominate today.
- **White-label / B2B SDK.** License the relay + layout engine to industrial sim (heavy-equipment training, drone ground stations, medical sim). High per-deal revenue, sales-cycle heavy. One targeted conversation in year 2 to validate.
- **Bundle with sim studios.** "Buy ACC, get 6 months of Pro." Wheel makers compete with each other, so direct wheel bundling is rare. Sim studios are the natural partners.

### Deprioritize / avoid

- **Marketplace / paid user layouts** — too early. Wait until 10k+ active users and a working curation system. Steam 2015 paid-mods disaster is the warning.
- **Hardware accessories** — out of scope for v1/v2. Real revenue (40–75% margin, $14B market) but a hardware business. Defer to a separate roadmap.
- **Education licensing** — niche within a niche. Revisit year 3+ if a driving-school partner approaches.
- **Sponsorships** — wait for an audience to sponsor.
- **Tip jar** — not a business model on its own. Nice-to-have supplement.

## What destroys trust (don't do any of this)

1. **Paywalling v1's promised features.** Once "free" ships, it stays free forever.
2. **Ads in paid software.** "Every interaction is a billboard" — kills the premium feel.
3. **Hardware-locking features.** Sim racers punish this loudly. We work on any setup.
4. **Telemetry that phones home without consent.** Microsoft Recall is the punchline. "Never sell the data" is a real commitment.
5. **Removing previously-free features after launch.** Enshittification. If we ship something free, we own it forever.

Also avoid: energy/credits systems in a non-game, loot boxes, dark patterns at cancel, "pay to remove ads," founder pricing that punishes later buyers, exclusive paid content that fragments the community.

## The monetization code (north star)

1. **Free earns respect.** A free tier a sim racer can finish a season on is the best funnel we have.
2. **Price on one page, grandma-readable.** If you can't say it out loud, you can't sell it.
3. **Cancel is a button, not a quest.** One click, inside the app. No retention dark patterns. Ever.
4. **Local-first, opt-in telemetry, never sell the data.** Sim racers give us brake traces. Treat them like paper maps.
5. **Price the version a paying friend would still recommend in 2027.** Long-term relationship over short-term extraction.

## Conversion assumptions

For modeling revenue:

| Scenario | Free → Pro conversion | Notes |
| --- | --- | --- |
| Pessimistic | 3% | Mobile-utility baseline. |
| Base | 5% | Power-user tools average. |
| Optimistic | 8% | Premium niche with strong differentiators. |

A base-case model: **10,000 active sim-racer users in year 1, 5% conversion = 500 Pro users × $39 lifetime = $19,500.** Affiliate and coaching stack on top in years 1–2. Year 2–3 layer (team tools, white-label) is where the meaningful revenue ceiling sits.

## Decision status

**Deferred.** The three structures (A, B, C) are documented above. The final pick is intentionally parked — see [`decisions/0008-pricing-model.md`](../decisions/0008-pricing-model.md) for the full deferred-decision record and the recommended revisit window.

The system is being built flexibly to support all three, so we don't need to pick one to start.
