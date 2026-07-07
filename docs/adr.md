# Decision log

Append-only. Never edit or delete a past entry — if a decision changes, add a new entry that supersedes it and link back.

Format: one entry per decision. Keep it short — a paragraph, not a proposal doc. The point is to capture *why*, so future-you doesn't have to reconstruct the reasoning from git blame.

---

## 2026-06-30 — Opting out of Vercel stack and deploy with container

**Decision:** Will not use Vercel for deployment

**Why:** Avoiding vendor lock in and reaching free tier limits on Vercel and Supabase
Supabase has a 7 days no activity pausing mechanism which I don't want to meddle with
Also practice real system deployment

Added complexity and time to decide best approach

**Alternatives considered:** Deploying with Docker

**Revisit if:** -

---

## 2026-06-30 — Deployment on Google Cloud Run (Google Cloud Run > Cloudflare CDN > Google Cloud Storage)

**Decision:** Deploy with container on GCP ecosystem

**Why:** 
Have to decide deployment. Two options are going with AWS or Google. 
AWS would be a better practice, since it's more of an industry standard and I've tried running things with ECS before, but I also know the complexity.
Google is simpler and free tier is much more generous.

Google Cloud Run > Cloudflare CDN > Google Cloud Storage 

Google Cloud Storage is only free in specific US regions. So if performance is an issue due to region, then that's the stop sign to move to AWS. But I think this shouldn't be an issue.

Positive -
Cost efficient. $0 during idle periods.
Unlike a VPS, Cloud Run is fully managed serverless, don't have to manage linux security patches, SSH keys, or basic network load balancing. 

Negative -
Cold start but I think it's fine with my service.
Complex to learn. New to Google Cloud.


**Alternatives considered:** 
Google/AWS - 5GB standard storage
Google - 5000 uploads/mutation, 50000 downloads
AWS - 2000 uploads/mutation, 20000 downloads
Cloud Run - permanent "Always Free" tier that resets every month. If app has no traffic, scales to zero and costs $0.
AWS - 12-Month Free, tiny standard virtual machine free for 750 hours a month for first year. Can stay free on AWS by running Docker directly inside a single micro-VM rather than using serverless container orchestration (this is doable, app is simple but I know networking and ALB gets complicated)
GCP are said to be simpler to start up compared to AWS in the communities.

VPS was also considered (ec3 and such) but I think I'll get caught up in the networking and all


**Revisit if:** The project doesn't focus on cost-efficiency as main influencer of architecture OR a major roadblock is faced.

---

---

## 2026-07-01 — Chose Neon (serverless Postgres) over Cloud SQL, Supabase, and self-hosting

**Status:** Accepted

**Context:** The app deploys on Cloud Run (scale-to-zero) with Cloud Storage for images and Cloudflare as CDN. As a passion project, traffic is bursty and event-driven — quiet most of the time, spiking during a live event. Priorities, in order: cost efficiency, low vendor lock-in / easy migration, and staying on tools that are actually used in industry (worth the added complexity if it means transferable skills).

**Decision:** Use Neon as the managed Postgres provider.

**Why:** Neon is standard Postgres with no proprietary extensions — connects via a normal connection string, works with any ORM (Drizzle, Prisma, raw SQL), and migrates out via standard `pg_dump`/`pg_restore`. It scales compute to zero when idle, which matches Cloud Run's cost model. An always-on database would undercut the whole point of running serverless compute. The free tier (100 CU-hours/month, scale-to-zero) covers this project's expected usage without a credit card; paid tiers are usage-based with no monthly floor, so cost stays proportional to actual events hosted rather than a flat fee. It's also a widely adopted tool in current industry stacks, so time spent here carries over.

**Alternatives considered:**
- **Cloud SQL for Postgres** — no scale-to-zero: smallest instance runs ~$30/month continuously regardless of traffic. Rejected for cost.
- **Supabase** — standard Postgres, bundles auth/storage/realtime which could reduce app-layer work. Do not like the 7 days pause -> manual restart mechanism. Decoupling auth and realtime will be a pain if I do move away from Supabase.
- **Self-hosted Postgres on a Compute Engine VM** — cheapest possible (fits GCP free tier), zero lock-in, but shifts patching/backups/uptime onto me. Rejected for now to avoid trading project time for infra ops; may reconsider as a learning exercise later.

**Consequences:**
- Cold starts (~300–500ms) after idle periods — acceptable for guest-facing photo uploads, not acceptable if this ever needs sub-100ms latency guarantees.
- Easy to migrate

**Revisit if:** the project needs GCP-native auth/IAM integration that outweighs the scale-to-zero savings.

---

## Template for new entries

```
## YYYY-MM-DD — [short decision title]

**Decision:** [what was decided, one sentence]

**Why:** [the reasoning — constraints, tradeoffs, what problem this solves]

**Alternatives considered:** [what else was on the table, and why it lost]

**Revisit if:** [the condition that would make you reopen this decision]
```