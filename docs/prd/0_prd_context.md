Project context — Event Photo Uploader

Paste this at the top of a new chat when brainstorming a specific feature, so Claude has the established decisions without re-deriving them.

What the app does

A simple event photo uploader. A host configures a "room" for an event. While the event is live, guests scan a QR code, land on the event page where the gallery where photos other guests have uploaded is displayed with no login required, and guest can upload photos after a minimal login (just to track who uploads what).

Data model (decided)

Three tables, Postgres:


events — one row per event. Key fields: slug (public URL id), status (draft/active/archived), settings jsonb (moderation_enabled, allow_downloads, max_uploads_per_guest), theming fields (template_key, frame_key, filter_key), host_email. No separate hosts table yet — no host login/auth built.
guests — one row per guest per event, identified by an anonymous session_token (no account creation). Used to attribute uploads and enforce per-guest rate limits.
photos — one row per upload. storage_key/thumbnail_key point to Cloud Storage (file bytes never live in the DB). status (pending/approved/rejected) supports optional moderation. FK to guests is ON DELETE SET NULL (photo survives even if guest record is purged).


Full data dictionary and ERD exist as separate docs — reference them if a feature needs exact column names/types.

Infra (decided)


Compute: Google Cloud Run (Docker, scales to zero)
File storage: Google Cloud Storage (raw images/thumbnails)
CDN: Cloudflare (caches photo delivery)
Database: Neon (serverless Postgres, scales to zero — chosen to match Cloud Run's cost model, avoid vendor lock-in, stay on standard Postgres)


Priorities driving these choices: cost efficiency (passion project), low vendor lock-in / easy migration, and staying on tools with real industry relevance even if it adds some complexity.

Docs already produced


data-dictionary.md — column-by-column reference for all three tables, plus constraints/indexes
ERD (Mermaid) — visual of the three-table relationship
decision-log.md — ADR-style log of the SQL-vs-NoSQL call, JSONB settings call, and Neon-vs-alternatives call
prd-template.md — the format below, with a worked example for the guest upload flow


PRD format to use per feature

Each feature gets its own doc with these sections:


Problem statement — what's missing/broken without this
User story — as a [host/guest], I want [x], so that [y]
Goals — specific, testable checklist
Non-goals — explicitly out of scope for this iteration
User flow — numbered steps, including edge cases (what if event is archived? upload fails? etc.)
Acceptance criteria — given/when/then, checkable
Data touched — which tables/columns (reference the data dictionary, don't restate it)
API surface — endpoints at a high level
Open questions — anything undecided, fine to leave unresolved


Open design questions not yet answered (relevant to most features)


Auth/permissions: how does a host prove ownership of an event to edit it? No mechanism decided yet — host_email alone isn't auth.
Moderation workflow: photos.status exists, but who approves/rejects, where (host dashboard?), and what a guest sees for their own pending photo — undecided.
Image processing: EXIF orientation correction, HEIC→JPEG conversion, thumbnail generation — needed but not designed. Sync on upload (Cloud Run) vs async (queue/Cloud Function) — undecided.
Abuse prevention: nothing stops inappropriate uploads beyond optional moderation — comfort level not yet decided.
Data retention/deletion: how long photos live post-event, whether guests can self-delete — undecided.
Notifications: does host get notified of new uploads? Does guest get upload confirmation beyond in-page UI? — undecided.
Offline/poor network handling: retry/queue behavior on failed upload — undecided.
Environments: staging vs prod deploy strategy — undecided.
Cost guardrails: budget alerts for usage-based billing (Cloud Run, Neon, GCS) — not yet set up.


If a feature brainstorm touches one of these, it's fair game to resolve it in that chat — just bring the answer back to this summary afterward so it stays current.