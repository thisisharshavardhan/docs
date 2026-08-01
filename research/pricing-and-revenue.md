---
title: Pricing and Revenue Model Research
status: complete
last-updated: 2026-08-01
---

# Pricing and Revenue Model Research

Three parallel research streams inform the business model decision. This doc records what we learned; the actionable synthesis lives in [`../vision/business-model.md`](../vision/business-model.md).

## Why this research

The user wants to "dominate" the sim racing controller market. To do that we need a pricing model that:

- Captures the sim racing community's proven willingness to pay (they buy $300–$1000+ wheels).
- Doesn't irritate the user.
- Funds a sustainable business.
- Is compatible with the local-first / no-login v1 promise.
- Leaves room for ecosystem revenue (marketplace, content) once the user base exists.

## Brief 1 — Pricing benchmarks

### Sim racing tool pricing

| Product | Model | Price |
| --- | --- | --- |
| **SimHub** | Free with pay-what-you-want €8–€30 for "supporter" license. Unlocks 60 FPS dashboards, auto game-switch, removes nags. Motion is a separate €34.99 lifetime add-on. | PWYW €8–€30 + €34.99 motion |
| **Simucube True Drive / Tuner** | Free with hardware. | Bundled |
| **Fanatec App / FanaLab** | Free with hardware. | Bundled |
| **AccuForce Sim Commander** | Free with hardware. | Bundled |
| **VRS (Virtual Racing School)** | Casual free. Dedicated $4.99/mo or $49.99/yr for one chosen datapack. Competitive $9.99/mo or $99.99/yr for advanced telemetry. Coaching add-ons extra. | Sub |
| **DR Sim Manager** | $120 lifetime. 15-min trial. Future updates included. Premium motion/telemetry/bass-shaker for 30+ games. | $120 lifetime |
| **SIM Dashboard** | Free app with paid per-game/Pro unlocks (regional IAPs). | Low-cost IAP |
| **iRacing** | $13/mo, $33/qtr, $110/yr, $199/2yr. ~$11.95/car, $11.95–$14.95/track. | Sub + content |
| **ACC DLC packs** | $6–$18 each. Bundle ~$69. | DLC |
| **Forza Horizon 5 Car Pass** | $29.99 for 42 cars. | DLC |

**Takeaway:** Sim racers are conditioned to pay for tools. The dominant models are (a) free with optional tip/supporter, (b) per-content DLC, (c) one-time lifetime for premium tools.

### Controller remapper / virtual gamepad pricing (our direct comp)

**reWASD** — the closest comparison for our product:

- **Basic:** from **$9.99 lifetime** — button remapping, virtual Xbox/PS/Switch, activators, three Shift layers.
- **Advanced:** **$39.99 lifetime** (currently from $33.99) — macros, ten layers, slots, mouse-to-stick, radial menus, crosshairs, Remote Play, mobile integration.
- 7-day trial. No permanent free tier.

**Free competition:** DS4Windows, BetterJoy, JoyShockMapper, AntiMicroX, Steam Input — all free/open source. Users pay reWASD for polish, reliability, and workflow, not for basic virtual-gamepad functionality.

**Takeaway:** reWASD sets a hard price ceiling at ~$40 lifetime for a serious power-user tool. Our Pro tier should be priced against it directly.

### Phone-as-gamepad / remote play pricing

| Product | Model | Price |
| --- | --- | --- |
| **Monect** | Free + ads. Per-feature unlocks. | $0.99–$4.99 IAP |
| **Moonlight** | Free, open source. | Free |
| **Steam Link** | Free. | Free |
| **Parsec** | Personal free. Warp $8.33/user/mo annually. Teams $30/user/mo. | Sub |

**Takeaway:** Free is the entry expectation in this segment. Users pay for streaming reliability (Parsec), not for the basic phone-input idea.

### Premium tool anchors (for reference — our buyers are power users)

| Product | Model | Price |
| --- | --- | --- |
| **JetBrains All Products Pack** | Sub. | ~$77.90/mo or $779/yr |
| **Linear** | Per-seat sub. | $10/seat/mo (Basic), $16 (Business) |
| **Figma Professional** | Per-seat sub. | $16/seat/mo annually |
| **Sublime Text** | One-time. | $99 with 3 yrs of updates |
| **Things 3** | One-time. | $50 Mac, $10 iPhone, $20 iPad |
| **1Password** | Sub. | from $2.99/mo |

**Indie sweet spots:**

- **$5/mo** — focused utility with ongoing updates
- **$10/mo** — serious recurring workflow advantage
- **$30–$50 once** — polished local-first utility
- **$80–$120 once** — specialist professional tool

### Conversion rate benchmarks

Broad freemium self-serve benchmarks (ChartMogul, Lenny's Newsletter):

- **3–5%** = good
- **8–12%** = excellent
- Mobile consumer utilities often land at **1–3%**

No trustworthy public numbers from Linear, Figma, Notion. Our user base is high-intent (already owns PC + sim) and power-user-leaning, so we should outperform mobile-utility averages. **Model 3%, 5%, 8% conversion scenarios.**

## Brief 2 — Smart revenue streams

13 streams surveyed, with effort, UX impact, and fit.

### Marketplace / creator economy

- **How:** Pro creators sell layout packs, telemetry overlays. Platform takes a cut.
- **Realistic revenue:** $5k–$200k/yr at small scale. Unreal Marketplace moved to 88/12 in 2024. Unity Asset Store 70/30. Steam paid-mods relaunched 2024 with 50–70% to creators.
- **UX:** Neutral-positive IF curated. **Skyrim 2015 paid-mods** is the cautionary tale — refunds and quality complaints within days. Steam 2024 requires publisher approval; more sustainable.
- **For our niche:** Factorio mod portal (free, donation-supported) is a better model than paid until we have a strong review layer.
- **Fit:** Defer. Wait until we have 10k+ active users and a working curation system.

### Affiliate / referral revenue

- **How:** Genuine reviews of wheels/pedals/games with tracked links. Honest disclosure.
- **Realistic revenue:** Amazon cut "Others" category (electronics/computers) to 1.0% in April 2025. Realistic: $500–$10k/yr at niche scale. Higher with direct programs (B&H, Newegg, Fanatec direct).
- **UX:** Positive if recommendations are good. Negative if it pushes junk. Wirecutter and RTINGS survive because editorial integrity is the product.
- **Fit:** **Yes, year 1.** "Wheels we'd buy" page.

### Tip jar / "buy me a coffee"

- **How:** Patreon, GitHub Sponsors, Ko-fi.
- **Realistic revenue:** <1% of users tip. Pi-hole, OBS, Reshade get five-figure yearly totals from hundreds of thousands of users.
- **2026 consensus:** "Open source isn't a tip jar" — cannot fund a product alone.
- **UX:** Positive (invisible if user opts out).
- **Fit:** Nice-to-have, not primary.

### Premium content packs

- **How:** "Pro layouts" by famous sim racers, themed telemetry overlays.
- **Realistic revenue:** High per-unit. iRacing's model: $11.95 cars, $11.95–$14.95 tracks, plus base sub. Buying 100% of iRacing content ≈ $2,035 in 2026.
- **UX:** Neutral if creators are real and curated. Negative if it becomes a content-farm flood (Rocket League item shop backlash shows the limit).
- **Fit:** **Yes, post-v2.** Only after the editor ships, with strict curation.

### Coaching / pro integration

- **How:** Marketplace in-app to book a coaching session. Take 10–20% cut.
- **Realistic revenue:** Existing market $50–$200/hr per session, $30 entry-level. Even 50 bookings/mo at 15% take = $750–$7,500/mo.
- **UX:** Positive if value is real. Negative if we push coaches we don't vet. High-trust transaction.
- **Examples:** Coach Dave Academy, VRS. Don't build the booking engine — integrate.
- **Fit:** **Yes, year 1–2.**

### Team / league tools

- **How:** Shared layouts, telemetry review, standings. Subscription for organizers.
- **Realistic revenue:** Sim racing Discord bots price £2.99–$4.99/mo (RaceDirector) up to $19.99/mo white-label. Realistic $5–$20/seat/month for serious league operators.
- **UX:** Positive (solves a real problem — most leagues run on spreadsheets + Discord).
- **Fit:** **Yes, year 2+.** Underpriced in the space.

### Education / school licensing

- **How:** Driving schools, sim racing academies, content creators doing tutorials. Site-license pricing.
- **Realistic revenue:** $50–$500/site/yr. Modest until scale.
- **UX:** Neutral. Niche within a niche.
- **Fit:** Defer to year 3+.

### White-label / B2B

- **How:** License the relay + layout engine to other simulation / industrial-training apps.
- **Realistic revenue:** High per-deal but sales-cycle heavy. Per-seat $5–$50/mo, or royalty 3–8% of downstream revenue.
- **UX:** Positive (invisible to consumers).
- **Examples:** Unity Industry, Mapbox, Twilio.
- **Fit:** **Yes, year 2+.** One targeted conversation in year 2 to validate.

### API access

- **How:** Power users script their own controllers via REST/WebSocket. Usage-based pricing.
- **Realistic revenue:** $0.001–$0.01 per control event at scale.
- **UX:** Positive for the small power-user cohort; irrelevant to most.
- **Fit:** **Yes, year 1+ (instrument, don't promote).** Sim racing's telemetry culture is unusually technical.

### Cross-promotion / sponsorship

- **How:** Sponsorship segments in YouTubers' videos (Boosted Media, Empty Box, Chris Haye), podcast reads. Fixed fee or revenue share.
- **Realistic revenue:** Niche creator sponsorship: $500–$5,000 per integration for mid-tier creators.
- **UX:** Positive if audience is the same and disclosure is upfront (FTC required). Negative if the app starts feeling like an ad.
- **Fit:** Defer. Wait for an audience to sponsor.

### Hardware accessory

- **How:** Own-brand phone mount, haptic puck, wheel-base adapter.
- **Realistic revenue:** Mobile gaming accessories market is $14B in 2025. 40–75% margin on accessories. Realistic: $20–$40 margin per $50–$80 unit.
- **UX:** Positive if it solves a real pain (e.g. mounting during FFB rumble). Negative if it's a cheap AliExpress rebrand.
- **Fit:** **No for v1/v2.** Real revenue, but a hardware business. Defer to a separate roadmap.

### Bundle / partnership

- **How:** "Buy a Moza wheel, get a year of Pro" — bundling.
- **Realistic revenue:** Hard to model without anchor partner. Tends to be lumpy.
- **UX:** Positive (value-add, no friction).
- **Examples:** Logitech + iRacing bundles. Wheel makers compete with each other so direct cross-bundling is rare; **bundle with sims (iRacing, ACC, LMU) is more natural.**
- **Fit:** Defer to year 2+.

### Early access / launch discount

- **How:** "Founder" tier with lifetime Pro for the first 500 users. Locked-in price.
- **Realistic revenue:** Cash-flow positive at launch. Lifetime deals are a loan against future revenue.
- **UX:** Positive if framed as supporting the team; negative if later tiers feel punished.
- **Examples:** Sublime Text pre-launch, many indie games (Baldur's Gate 3, Hollow Knight).
- **Fit:** **Yes, v1 launch.** First 500 founder Pro at $19 (instead of $39) — small, fair, brings in early cash.

### Recommended revenue stack, first 1–2 years

1. **Base app + Pro tier** (the spine — see [`business-model.md`](../vision/business-model.md))
2. **Affiliate** (year 1) — "Wheels we'd buy" page
3. **Early-access / founder tier** (v1 launch) — first 500 Pro at $19
4. **Coaching integration** (year 1–2) — don't build, integrate
5. **Premium content packs** (post-v2) — strictly curated
6. **Team/league tools** (year 2+) — native alternative to Discord bots
7. **White-label / API** (year 2–3) — instrument from day one, promote later

### Deprioritize / avoid

- **Marketplace** — too early. Steam 2015 is the warning.
- **Hardware** — out of scope for v1/v2; chasing it dilutes focus.
- **Education** — niche within a niche; revisit year 3+ if a partner approaches.
- **Sponsorships** — wait for an audience to sponsor.

## Brief 3 — Anti-patterns and ethical monetization

### Part 1 — Anti-patterns that destroy trust

1. **Ads in paid products.** Microsoft Windows 11 stuffing ads into Pro licences. "Every interaction is a billboard."
2. **"Free at launch" → mandatory subscription.** GitLab 2022 free-tier cap. Reddit threads stick forever.
3. **Paywalling the v1 headline feature.** Cron-free scheduling apps, WeTransfer's daily-download limits. App Store ratings become a one-star graveyard.
4. **Aggressive upsells / nags.** Adobe CC "X generative credits left" interruptions (2024–25). r/photoshop "exodus" threads.
5. **Telemetry that phones home without consent.** Microsoft Recall (May 2024) — on by default, unencrypted SQLite snapshot, rolled back to opt-in after EFF flagged, class action Nov 2024. "Microsoft Recall = bad" is a permanent punchline.
6. **Enshittification / silently removed free features.** Twitter/X 2024 rate limits. Reddit API blackout (June 2024). "Preemptively archive" becomes the user reflex.
7. **Dark patterns.** Forced opt-in, fake countdowns, drip pricing, "are you sure you want to leave?" modals. Booking.com in EU Commission sweeps (2023–25). Amazon in FTC/EU complaints.
8. **Energy / stamina / credits in non-games.** Adobe Firefly credits cutting paid Standard to 25/month, blocking once spent (2025). "Photoshop exodus" headlines.
9. **Loot boxes / randomized paid rewards.** EA Sports FC under Belgium/Netherlands enforcement.
10. **Forced social features.** "Invite 3 friends to unlock." Houseparty / early Facebook. Users spam address book.
11. **Auto-renewal without clear notice.** FTC v. Adobe (June 2024) over hidden early-termination fees. $150M settlement March 2026.
12. **Pay-to-skip-wait in productivity tools.** Notion AI credits, Adobe Firefly no-rollover buckets. The tool punishes using it.
13. **Hardware-locking features.** Sony PS5-exclusive Spider-Man 2; Gran Turismo gating HD/VR to specific wheels. Sim racers punish this loudly on r/simracing.
14. **Selling / on-selling user data.** 23andMe Chapter 11 (March 2024) — genetic database became bankruptcy asset.
15. **"Pay to remove ads" in freemium.** YouTube 2024–25 ad-blocker crackdown.
16. **Pre-order / founder pricing that punishes late buyers.** Highticket $50k Founder's Edition (Sep 2024). The price page itself becomes the meme.
17. **Exclusive paid content fragments the community.** Discord Boost-only channels. Free users stop posting because nothing is "the good stuff."

### Part 2 — Principles for ethical monetization

1. **Free tier must be genuinely useful.** "Genuinely useful" = a sim racer can finish a race weekend on it. *Example:* GitLab CE.
2. **Pay for value, not for removal of annoyance.** *Example:* Panic (Transmit, Coda) — pay for horsepower, never to un-grey a button.
3. **Transparent pricing, no hidden fees.** One page, every fee named. *Example:* iA Presenter / iA Writer.
4. **Easy to cancel, easy to downgrade.** *Example:* Netflix one-click cancel (post-2022 FTC guidance).
5. **Local-first / privacy-first by default.** Works offline; telemetry is opt-in. *Examples:* Obsidian, Proton, Signal.
6. **Build the paid thing people would pay for; don't cripple the free thing.** *Examples:* Vercel, Netlify.
7. **The Grandmother test.** Could you explain your pricing to a non-technical friend in 60 seconds? *Example:* Basecamp — "$99/mo flat, everything, everyone, that's it."
8. **Long-term relationship over short-term extraction.** *Example:* Basecamp's $99/mo-for-life since 2014 for original customers.
9. **Reward loyalty, don't punish lateness.** Grandfather pricing on increase. *Example:* 37signals lifelong price locks.
10. **"Would a happy user tell a friend?"** *Example:* OBS Studio — non-profit, Open Collective funded, no telemetry, beloved by every streamer.
11. **Pricing that respects the user's intelligence.** No fake countdowns, no fake price uplifts, no "you're leaving" modals. *Examples:* Heptabase, Tana.
12. **Disclose sponsorships / affiliate revenue.** FTC Endorsement Guides (16 CFR Part 255) and UK ASA. *Example:* LTT's per-video disclosures.
13. **Don't make the user the product.** Fund the tool from users, not from extracting users. *Examples:* Proton, Signal, OBS.

### The Sim-Racer's 5-Bullet Monetization Code

1. **Free earns respect** — a free tier a sim racer can finish a season on is your best funnel.
2. **Price on one page, grandma-readable** — if you can't say it out loud, you can't sell it.
3. **Cancel is a button, not a quest** — one click, inside the app, no ETFs, no dark-pattern excuses.
4. **Local-first, opt-in telemetry, never sell the data** — sim racers give you brake traces; treat them like paper maps.
5. **Price the version a paying friend would still recommend in 2027.**

## Sources

- SimHub: [simhubdash.com](https://www.simhubdash.com/)
- reWASD: [rewasd.com](https://www.rewasd.com/)
- iRacing: [iracing.com/membership](https://www.iracing.com/membership/)
- VRS: [virtualracingschool.com/pricing](https://virtualracingschool.com/pricing/)
- Parsec: [parsec.app/pricing](https://parsec.app/pricing)
- Linear: [linear.app/pricing](https://linear.app/pricing)
- Figma: [figma.com/pricing](https://www.figma.com/pricing/)
- Sublime Text: [sublimetext.com](https://www.sublimetext.com/)
- ChartMogul SaaS Conversion Report: [chartmogul.com](https://chartmogul.com/reports/saas-conversion-report/)
- Lenny's Newsletter: [lennysnewsletter.com](https://www.lennysnewsletter.com/p/what-is-a-good-free-to-paid-conversion)
- Unreal Marketplace: [unrealengine.com/marketplace](https://www.unrealengine.com/marketplace)
- Steam paid-mods: [pcgamingwiki.com](https://www.pcgamingwiki.com/wiki/Steam_Workshop_Paid_Mods)
- FTC v. Adobe: [ftc.gov](https://www.ftc.gov/news-events/news/press-releases/2024/06/ftc-takes-action-against-adobe-executives-hiding-fees-preventing-consumers-easily-cancelling) and [Reuters](https://www.reuters.com/world/adobe-pay-75-million-resolve-us-lawsuit-over-fees-subscription-cancellations-2026-03-13/)
- Microsoft Recall: [eff.org](https://www.eff.org/deeplinks/2024/06/03/microsoft-recall-privacy-fiasco-or-misunderstood-feature) and [TechCrunch](https://techcrunch.com/2024/06/07/microsoft-recall-will-now-be-opt-in-by-default-as-security-and-privacy-questions-mount/)
- 23andMe bankruptcy: news coverage March 2024
- 37signals pricing: [basecamp.com](https://basecamp.com/pricing)
