# PRD: Guest Gallery & Upload

**Owns:** the guest-facing gallery itself — populating the `gallery`
functional slot (from `prd-template-theming-system.md`) with real,
processed photos — and the actual photo upload mechanics: file selection,
client/server validation, the upload transport, `photos` row creation,
per-guest upload-limit enforcement, initial moderation status assignment,
and how newly uploaded photos become visible to other guests.
**Does not own:** guest identity/session creation, the minimal-login
trigger, or event-phase gating (waiting/live/closed) — this PRD assumes a
valid guest session already exists and that the event is in its live
phase by the time an upload is attempted (→
`prd-guest-identity-access.md`); the gallery page's structural layout,
positioning, and content slots other than `gallery`/`upload_cta` (→
`prd-template-theming-system.md`); the frame overlay and its
compositing/text-stamping logic (→ `prd-frame-system.md`); the filter
processing recipe and its compositing logic (→ `prd-filter-system.md`) —
this PRD calls into both to render a photo, but doesn't define how either
actually transforms an image; the moderation *workflow* — who approves or
rejects a pending photo, and where (still open per `0_prd_context.md`) —
this PRD only sets a photo's initial status; downloading or exporting
photos (→ future `prd-photo-download-export.md`); generic image
processing (EXIF orientation, HEIC conversion, thumbnail generation) —
still unassigned per `0_prd_context.md`, this PRD depends on it but
doesn't design it here.

---

## Problem statement

Every other PRD in the event-runtime path — identity, theming, frames,
filters — exists to serve one moment: a guest looking at (and adding to) a
shared photo gallery. Nothing yet defines how a guest actually gets a
photo from their camera roll into that gallery, how the gallery itself
gets populated with real (not placeholder) photos rendered through the
event's chosen template/frame/filter, how per-guest limits are enforced,
or how a new upload becomes visible to everyone else without a manual
refresh.

## User story

- As a guest, I want to upload a photo from my camera roll or camera
  without creating an account, so sharing is frictionless.
- As a guest, I want to see other guests' photos in the gallery, styled
  with the event's chosen theme, so the gallery feels alive and cohesive.
- As a guest, I want to see my own upload confirmed — even if it's
  pending approval — so I trust it actually worked.
- As a host, I want per-guest upload limits and moderation settings I
  configured at creation to actually be enforced, not just cosmetic.

## Goals

- [ ] Guest can select one or more photos (camera roll or live camera)
      and upload them without any account creation, building on the
      identity established by `prd-guest-identity-access.md`.
- [ ] Upload respects `events.settings.max_uploads_per_guest` — enforced
      server-side, not just hidden/disabled client-side.
- [ ] A photo's initial status is set from `events.settings
      .moderation_enabled` — `pending` if moderation is on, `approved`
      otherwise.
- [ ] The gallery renders real photos into the `gallery` slot of the
      event's chosen template, each photo composited through the event's
      current frame and filter selections.
- [ ] A guest sees their own `pending` upload immediately, clearly marked
      as awaiting approval; other guests do not see it until approved.
- [ ] New approved uploads become visible to other guests currently
      viewing the gallery without requiring a manual page reload.
- [ ] A failed or interrupted upload never silently loses the guest's
      photo, and never creates a duplicate `photos` row on retry.

## Non-goals (this iteration)

- The moderation approve/reject workflow itself — who reviews pending
  photos and where — remains open per `0_prd_context.md`; this PRD only
  sets the initial status.
- Client-side photo editing, cropping, or filter preview before upload —
  the event's filter is applied server-side after upload, not chosen
  per-photo by the guest.
- Guest self-deletion of their own uploads after submission.
- Duplicate-image detection (a guest accidentally uploading the same
  photo twice is not deduplicated).
- Push-based real-time delivery (WebSockets/SSE) — see Open Questions on
  whether polling is sufficient instead.
- Downloading or exporting photos in any form.

## User flow

1. Guest is already identified per `prd-guest-identity-access.md` (either
   freshly, via the minimal-login prompt, or via an existing session
   token) and the event is confirmed to be in its live phase.
2. Guest taps the `upload_cta` slot, selects one or more photos from
   their camera roll, or takes a new photo.
3. Client validates file type/size and the guest's current upload count
   against `max_uploads_per_guest` before submitting; if over limit, a
   clear message blocks submission client-side (server also enforces
   this independently — never trust the client alone).
4. Client requests an upload target from the API; the file is uploaded
   directly to Cloud Storage (assumed: a signed URL, not proxied through
   Cloud Run — see Open Questions) rather than passed through the
   application server.
5. On successful storage upload, the client calls the API to create the
   `photos` row referencing the stored file. The server independently
   re-checks the guest's upload count against `max_uploads_per_guest` and
   rejects if over limit, even if the client's own check passed.
6. Server sets the photo's initial `status`: `pending` if
   `events.settings.moderation_enabled` is on, `approved` otherwise.
7. Guest sees their own photo appear immediately in their view of the
   gallery — labeled "pending approval" if applicable — as an optimistic,
   local update, without waiting on the next poll cycle.
8. Other guests currently viewing the gallery see the new photo (once
   `approved`) appear without a manual refresh — see Open Questions on
   the exact mechanism (assumed: polling).
9. **Edge case — upload fails mid-transfer:** guest sees a retry option;
   retrying does not create a duplicate `photos` row for the same file.
10. **Edge case — guest at their upload limit:** blocked before any
    network call is made, with a clear message.
11. **Edge case — event transitions out of its live phase mid-upload**
    (per `prd-guest-identity-access.md`'s phase gating): the upload is
    rejected server-side with the same closing message that PRD defines,
    even if the client-side UI hadn't yet caught the transition.
12. **Edge case — a `pending` photo is later rejected by moderation:** the
    uploading guest's own view should reflect the rejection rather than
    silently showing an approved-looking photo indefinitely — exact UX
    for this depends on the still-undesigned moderation workflow.

## Acceptance criteria

- **Given** an event with moderation off, **when** a guest successfully
  uploads a photo, **then** a `photos` row is created with
  `status = 'approved'` and it appears in the gallery, rendered through
  the event's template/frame/filter.
- **Given** an event with moderation on, **when** a guest uploads a
  photo, **then** the row is created with `status = 'pending'`; the
  uploading guest sees it marked as pending, and other guests do not see
  it at all until it's approved.
- **Given** a guest at their `max_uploads_per_guest` limit, **when** they
  attempt another upload, **then** it's blocked client-side, and
  independently rejected server-side if somehow attempted anyway.
- **Given** an upload that fails mid-transfer, **when** the guest
  retries, **then** no duplicate `photos` row is created for the same
  file.
- **Given** the event is not in its live phase, **when** an upload is
  attempted, **then** it's rejected server-side regardless of what the
  client UI shows.
- **Given** one guest uploads an approved photo, **when** another guest
  is actively viewing the gallery, **then** the new photo appears in
  their view without a manual reload.

## Data touched

- **`photos`** (write) — one row per successful upload:
  `storage_key`/`thumbnail_key` (per the existing data dictionary),
  `status` (`pending`/`approved`/`rejected`), FK to `guests` (per
  `prd-guest-identity-access.md`), FK to `events`, `created_at`.
- **`events.settings.max_uploads_per_guest`**,
  **`events.settings.moderation_enabled`** (read) — drive the limit
  enforcement and initial status logic.
- **`guests`** (read) — identity established by
  `prd-guest-identity-access.md`; this PRD counts a guest's existing
  `photos` rows against their limit rather than storing a separate
  counter.

Referenced (not owned) by this PRD:

- `events.template_key` / `frame_key` / `filter_key` and the rendering
  logic each points to (→ `prd-template-theming-system.md`,
  `prd-frame-system.md`, `prd-filter-system.md`) — this PRD supplies the
  photo data those systems render, but doesn't perform the compositing
  itself.

## API surface

- `GET /events/:slug/photos` — returns approved photos for gallery
  display, plus the requesting guest's own `pending` photos if any;
  supports the polling mechanism assumed in Open Questions.
- `POST /events/:slug/photos/upload-url` — returns a signed upload target
  for direct-to-storage upload (assumed transport — see Open Questions).
- `POST /events/:slug/photos` — creates the `photos` row after the file
  is confirmed uploaded to storage; enforces `max_uploads_per_guest`
  server-side and sets initial `status` from `moderation_enabled`.

## Open questions

- **Upload transport:** this PRD assumes a signed-URL, direct-to-Cloud-
  Storage upload rather than proxying file bytes through Cloud Run —
  cheaper and avoids Cloud Run request-size/timeout exposure, consistent
  with the stack's cost-efficiency priority. Not yet confirmed.
- **Real-time update mechanism:** this PRD assumes polling for other
  guests to see new uploads, since the locked infra stack
  (`0_prd_context.md`) has no push/real-time layer already in place.
  Confirm polling is an acceptable UX bar, or whether WebSockets/SSE
  infrastructure is worth adding.
- **HEIC/EXIF/thumbnail processing:** still unresolved per
  `0_prd_context.md` — sync on upload (within the Cloud Run request) or
  async (queue/Cloud Function) — this PRD's "photo appears in gallery"
  goal depends on that pipeline existing somewhere.
- **File size/resolution limits:** no numeric caps defined yet for a
  single upload.
- **Rejected-photo guest experience:** what does the uploading guest see
  if their `pending` photo is later rejected — does it silently disappear
  from their own view, or show an explicit "not approved" state? Depends
  on the undesigned moderation workflow.
- **Polling interval / cost trade-off:** if polling is confirmed, what
  interval balances gallery freshness against request volume/cost across
  potentially many simultaneous guests at one event?