---
title: Backend Tech Stack
status: active
last-updated: 2026-08-01
---

# Backend Tech Stack

The recommended stack for the v1 backend: auth, layout metadata, layout blob storage, PC auto-update channel, product analytics. v2 adds Stripe and a cloud WebSocket relay.

> **Why this doc is short:** the backend is the smallest component in v1. The hot path (phone ↔ PC) is local WebSocket and never touches this service. The backend is CRUD + webhooks + a signed-update endpoint + auth. Anything boring-correct works; nothing exotic is required.

## TL;DR — the recommended stack

| Layer | Pick | Why |
| --- | --- | --- |
| **Language** | **Go** (Echo) | 4–6 week v1 for a solo dev, single static binary, best on-call story, trivial WebSocket relay in v2. |
| **DB** | **Postgres** | Relational data (users, layouts, ratings, downloads, subs) + JSONB for layout metadata. NoSQL is wrong for us. |
| **Cache / queue** | **Upstash Redis** | Serverless, free tier, scales to zero. |
| **Auth** | **Clerk** | Turnkey Google + Apple + email + passkeys + MFA + hosted sign-in page. $25/mo + per-MAU. Migrate later if cost bites. |
| **Storage** | **Tigris** (S3-compatible) | 10GB free, zero egress from Fly apps, S3 API. |
| **Hosting** | **Fly.io** | $10–20/mo, no sleep, regional, Dockerfile deploy. |
| **Analytics** | **PostHog** | Generous free tier, product analytics + session replay + feature flags. |
| **Total v1 cost** | **~$25–50/mo** at small scale | Rises to ~$100–200/mo at 10k MAU. |

## Stack diagram

```mermaid
graph TB
  Phone["Phone App<br/>(Flutter)"]
  PC["PC Relay<br/>(Rust)"]
  Backend["Backend<br/>(Go + Echo)"]
  Clerk["Clerk<br/>(managed auth)"]
  PG[("Postgres<br/>Fly managed")]
  Redis[("Upstash Redis<br/>serverless")]
  Tigris[("Tigris<br/>S3-compatible")]
  PostHog["PostHog<br/>(self-host or cloud)"]

  Phone -->|"HTTPS<br/>auth + layout fetch"| Backend
  PC -->|"HTTPS<br/>device auth + updates"| Backend
  Phone -.->|"OAuth"| Clerk
  Backend -.->|"JWT verify"| Clerk
  Backend --> PG
  Backend --> Redis
  Backend --> Tigris
  Backend --> PostHog
  PC -.->|"download update"| Tigris
  Phone -.->|"download layout"| Tigris
```

## What we build vs what we buy

| Capability | Build | Buy | Vendor | Cost |
| --- | --- | --- | --- | --- |
| Auth (email, Google, Apple, passkeys, MFA, hosted UI) | | ✅ | Clerk | $25/mo + $0.02/MAU |
| User profile + preferences | ✅ | | (in our DB) | included |
| Layout metadata CRUD | ✅ | | (in our DB) | included |
| Layout blob storage (JSON) | | ✅ | Tigris | free up to 10GB |
| PC update manifests (signed) | ✅ | | (in our DB + Tigris) | included |
| Telemetry / product analytics | | ✅ | PostHog | free up to 1M events/mo |
| Crash reporting | | ✅ | Sentry | free up to 5K events/mo |
| Email (transactional) | | ✅ | Resend | free up to 3K/mo |
| Stripe (v2) | (partial) | ✅ | Stripe | 2.9% + 30¢ per txn |
| Cloud WebSocket relay (v2) | ✅ | | (our code) | infra cost |

The rule: **buy anything that isn't our differentiator.** Auth, email, analytics, storage, crash reporting are commoditized. Our differentiator is the phone-as-gamepad logic; that lives on the phone and the PC, not here.

## Language + framework — Go (Echo)

### Why Go

- **4–6 week v1 for a solo dev.** The boring-correct choice. Single static binary, easy ops, best refactor-friendliness of the four candidates.
- **Goroutines make the v2 cloud WebSocket relay trivial.** A few thousand concurrent phone connections is a Go happy place.
- **Excellent ecosystem for the boring 80%**: `sqlc` + `pgx` for typed Postgres queries, `golang-jwt` + `coreos/go-oidc` for JWT, `gorilla/websocket` (or its maintained fork `coder/websocket`) for v2 relay.
- **2026 benchmarks put Echo and Fiber ahead of Gin by 20–40%** on raw throughput, but at v1 user counts it doesn't matter. Echo's middleware ergonomics are nicer than Gin's.

### The "Rust for code reuse with the PC relay" question — honest pushback

This is the strongest argument for not picking Go. Let me address it head-on.

The shared types you'd actually reuse between the PC relay (Rust) and the backend are:

- **Layout binary blob schema** — defined in the [layout file format spec](./layout-file-format.md). It's a JSON spec with versioning. Define it once, generate code in any language via `quicktype` or similar. Rust gives no real advantage over Go here.
- **Telemetry payload structs** — the [telemetry abstraction](../decisions/0004-telemetry-abstraction.md) has a `TelemetryFrame` struct. The hot-path parsing lives on the relay and never crosses the wire to the backend. If you do ship ML on telemetry later, Python wins anyway.
- **Update manifests** — small JSON, signed with `ed25519`. Trivial in any language.

The real cost of choosing Rust for the backend is **4–8 extra weeks** of building Apple Sign-In JWT validation, Google OAuth, hosted sign-in UI, and admin tools yourself — work that ships in days with Go's ecosystem. The "shared types" savings at v1 scale is measured in hours per quarter.

**Counter-argument**: if you're deeply experienced in Rust and barely know Go, the calculus flips — your Rust velocity may match your Go velocity, and the codebase unification is real value. The argument is only about *cost to ship v1*, not about the long-term shape of the system.

### Alternatives (and when to pick them instead)

- **Node (NestJS + Prisma + Clerk)** — fastest iteration. Pick this if you specifically value shipping a v1 in 2–4 weeks over performance. Accept ~1.5x runtime cost, save ~2 weeks. Reasonable trade for a non-Go-comfortable solo founder.
- **Rust (axum + Clerk)** — pick this if you're deeply experienced in Rust, you plan to ship the v2 cloud WebSocket relay quickly, and the codebase unification matters to you. Budget 4 extra weeks for v1.
- **Python (FastAPI)** — pick this only if you have an immediate, specific ML feature in v1 (e.g. layout recommendations from telemetry clustering). Otherwise the GIL and cold-start are tax you don't need.

## Database — Postgres (managed on Fly)

Standard choice. Reasons:

- **Relational data**: users, layouts, ratings, downloads, subscriptions. NoSQL fights us at every join.
- **JSONB for layout metadata**: when a layout has free-form `tags`, `style` overrides, and `gameBinding`, JSONB gives us schemaless flexibility without a separate document store.
- **Mature operations**: every cloud provider has managed Postgres. Migration tools (`sqitch`, `goose`, `flyway`) are well-trodden.
- **Free real-time** via `LISTEN`/`NOTIFY` if we want server-push to the phone in v2.

**v1 pick**: Fly Postgres. ~$5/mo for the smallest instance. Migrate to Supabase or Neon later if it makes sense.

**v2 consideration**: if we add the cloud WebSocket relay, the relay's session state might want a separate Redis or a Postgres `sessions` table. Easy to add when needed.

## Auth — Clerk

**Why Clerk, not roll-our-own, not Auth0, not Supabase Auth:**

- **Apple Sign-In is the killer feature.** Apple's JWT validation is notoriously fiddly (you generate a client secret from a private key, validate `aud`, `iss`, etc.). Clerk handles it correctly out of the box. Auth0 handles it but the DX is worse. Supabase Auth handles it.
- **Hosted sign-in page** saves us from designing, building, and maintaining one. Worth its weight in v1.
- **Passkeys, MFA, social providers** all turnkey.
- **Pricing**: $25/mo for Pro, $0.02/MAU after 10K MAU. At our expected v1 scale (hundreds to low thousands of sim racers), this is ~$25–30/mo. At 50K MAU it's ~$1,000/mo — at that scale, migrate to self-hosted.
- **Data is portable**: Clerk has an export to your own Postgres. If you outgrow them, the users table is yours.

**Why not Auth0**: more expensive, less polished, slower to set up Apple Sign-In.

**Why not Supabase Auth**: great if you're already on Supabase for the DB. We're not. If we end up there for other reasons, migrate.

**Why not roll-our-own**: 6–10 dev days for email + Google + Apple, plus ongoing security maintenance. Not worth it at v1.

## Storage — Tigris (S3-compatible, Fly-integrated)

For layout blobs and PC update artifacts.

- **Tigris** — 10GB free, zero egress from Fly apps, S3-compatible API. Built for Fly. Best v1 fit.
- **Cloudflare R2** — zero egress, but separate from Fly (slight latency penalty on Fly apps reading from R2).
- **AWS S3** — gold standard, but more expensive and more ops. Don't need it at v1.

Layouts are 5–10KB each. At 10,000 users with 5 layouts each, that's 500MB. We're nowhere near the 10GB free tier in v1.

## Hosting — Fly.io

- **$10–20/mo** for a small Rust/Go service in one region.
- **No sleep** on the smallest "shared-cpu-1x" instance. Critical — serverless cold-starts on the auto-update check would burn user patience.
- **Dockerfile deploy** — `flyctl deploy` from CI, blue/green with health checks.
- **Regional**: launch in `iad` (Virginia, Forza's most-populated server region), expand later.
- **Fly Postgres** ($5/mo) is bundled — one bill, one dashboard.

**Why not Hetzner**: cheaper, but you do the ops. Hetzner is right for a v2+ optimization, not v1.

**Why not Vercel / Netlify**: those are frontend-first. They can do backend functions but the cold-start story is bad for an auto-update endpoint that gets pinged every few hours.

**Why not AWS / GCP**: overkill at v1. The bills and the IAM configuration are a tax we don't need.

## Analytics — PostHog

- **Generous free tier** (1M events/mo, 1M session replays/mo).
- **Product analytics + session replay + feature flags** in one product. The feature flags are particularly nice for staged rollouts of new layouts.
- **Self-host or cloud** — we can move to self-hosted if cost becomes a concern (it's OSS, AGPL).

Crash reporting: Sentry (5K events/mo free, plenty for v1).

## Total v1 cost

| Item | Cost |
| --- | --- |
| Fly.io app (smallest shared-cpu-1x) | ~$5–10/mo |
| Fly Postgres (smallest) | ~$5/mo |
| Upstash Redis (serverless free tier) | $0 |
| Tigris (10GB free) | $0 |
| Clerk (Pro) | $25/mo + per-MAU |
| PostHog (free tier) | $0 |
| Sentry (free tier) | $0 |
| Resend email (free tier) | $0 |
| **Total at v1 scale** | **~$35–40/mo** |

At 10K MAU: ~$200/mo (mostly Clerk MAU pricing).
At 50K MAU: ~$1,000/mo (Clerk gets expensive; reassess).

## The "v2 cloud WebSocket relay" question

If/when we add a cloud relay (for users who want to play over the internet, not just LAN):

- **Go is the right call.** Goroutines + `coder/websocket` handle thousands of concurrent connections cleanly. A Go service can fan out telemetry from a PC to a phone across the cloud without breaking a sweat.
- **If we'd picked Rust**, this would also be fine (tokio + axum), but we'd have eaten the 4-week v1 cost.
- **If we'd picked Python**, this would be painful (GIL, asyncio churn).

The Go pick is forward-compatible with v2.

## TBDs for the user

- **Clerk vs Supabase Auth** — if you want maximum data ownership and minimum vendor cost, Supabase Auth is free up to 50K MAU. The UX is a bit rougher (no hosted sign-in page; you build it). Pick Clerk if UX matters more, Supabase if cost and ownership matter more.
- **Fly region** — default to `iad` (Virginia) for the US, `fra` for Europe. The PC relay and the phone should be in the same region for minimum relay latency. Defer multi-region until v2.
- **PostHog self-host vs cloud** — cloud is easier at v1 scale. Self-host is cheaper at scale. Same product either way.
- **Email provider** — Resend (recommended), Postmark, or AWS SES. Resend has the best DX. SES is the cheapest at scale. Pick Resend for v1, switch to SES at 100K+ emails/mo.
- **Are you Rust-strong or Rust-light?** — if you're deeply fluent in Rust, the "4-week v1 cost" of picking Rust shrinks to maybe 1 week, and the codebase unification argument becomes stronger. Be honest about your own velocity.

## Migration paths (if any of the picks go wrong)

- **Clerk → Supabase Auth**: Clerk exports users. Migration is a script and a weekend.
- **Fly.io → AWS / Hetzner**: Dockerfile is portable. Postgres dump + restore. ~2 days of work.
- **Tigris → S3 / R2**: S3-compatible API. Change the endpoint URL. 1 hour.
- **PostHog → self-host / Amplitude / Mixpanel**: PostHog has standard event export. ~1 day of work.

All picks have open-source escape hatches or standard-export paths. No lock-in.
