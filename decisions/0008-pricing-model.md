---
title: "0008 — Pricing Model (Deferred)"
status: deferred
last-updated: 2026-08-01
---

# 0008 — Pricing Model (Deferred)

## Status

**Deferred.** Three structures are documented and a recommendation is recorded in [`../vision/business-model.md`](../vision/business-model.md). The final pick (A vs B vs C) is intentionally not made yet — the user has chosen to defer the decision to a later date.

## Context

The product needs a monetization plan. Three viable structures have been researched, each with different tradeoffs. Pricing is parked, not closed.

## The three options

### A. Free + $39 lifetime Pro *(recommended in research)*

- v1 free forever (genuinely useful, finishes a race weekend).
- v2 Pro = $39 one-time: haptics, editor, all sims, advanced telemetry.
- $19 major-version upgrade every 18–24 months.
- Founder tier: first 500 Pro at $19.

**Pros:** matches `reWASD` Advanced head-to-head, lifetime captures both subscription-friendly and subscription-resistant buyers, no churn, clean story.

**Cons:** hard to predict revenue (lifetime is one-and-done), "lifetime" is a long promise.

### B. $4.99/mo or $39.99/yr + $79 lifetime

- Subscription primary, with a lifetime escape hatch.
- Predictable revenue, funds ongoing compat work.
- Subscription feels unjustified if new content is slow. Constant "is it worth it" pressure.

### C. $29.99 lifetime + marketplace (20–30% take)

- Cheapest ownership, ecosystem-driven revenue.
- Lowest adoption friction, best long-term ceiling.
- Marketplace needs review culture that doesn't exist yet (Skyrim 2015 paid-mods, Steam 2015 paid-mods relaunch — both warnings).

## What this decision is parked on

The system is being built flexibly — the backend can support subscriptions, lifetime, and marketplace — so we don't need to pick one to start. We will pick when we have:

- More clarity on v1's feature surface and how it lands with users.
- A sense of how much ongoing compatibility work is actually needed (subscription pricing depends on this).
- Optionally, post-launch signal about user willingness to pay for haptics / editor / community features.

## Recommended revisit window

- **Best case:** before backend build (we will need to wire up entitlements either way).
- **Acceptable:** after v1 launch and 1–2 months of real usage data.
- **Cost of delaying:** low. The flexibly-designed backend absorbs the choice.

The decision can be made within a week once we sit down to it.

## Related

- [`../vision/business-model.md`](../vision/business-model.md) — full synthesis and recommendation (the "Three structures" table).
- [`../research/pricing-and-revenue.md`](../research/pricing-and-revenue.md) — the underlying research.
