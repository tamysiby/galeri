# PRD: Guest Identity & Access

**Owns:** how a guest is identified for a given event (the "minimal login"
that creates a `guests` row and issues a session token), when that
identification is triggered vs. skipped, session persistence across
visits, and the gating/copy for the three guest-facing phases of an
event's life — waiting (before `start_at`), live (`start_at` through
`end_at` + 24 hours), and closed (after that) — including whether a guest
can view or upload in each.
**Does not own:** the photo upload mechanics themselves — file handling,
storage, `photos` row creation, per-guest upload-count enforcement (→
future `prd-guest-upload.md`, not yet drafted), gallery rendering (→
`prd-gallery.md`, not yet drafted), moderation of what guests submit (open
per `0_prd_context.md`), or the `start_at`/`end_at`/`status` values
themselves, which this PRD reads but never writes (→
`prd-event-creation.md`, which defines and validates the scheduling
window, including its 48-hour cap). This PRD is strictly about *knowing
who a guest is* and *whether they're allowed in right now* — not what they
do once identified, and not where the underlying schedule comes from.

---

## Problem statement

Guests currently have no defined way to become identifiable to the system.
The data model has a `guests` table keyed by an anonymous `session_token`,
but nothing yet specifies when that row gets created, what triggers the
"minimal login" mentioned in the product context, whether returning guests
are recognized, or how an event's schedule (`start_at`/`end_at`, per
`prd-event-creation.md`) gates access before identity is even relevant —
including what a guest sees before the event starts and after it closes.
Every guest-facing feature — upload, gallery attribution, per-guest rate
limits — depends on this being solved first.

## User story

- As a guest, I want to view the event gallery immediately after scanning
  the QR code, without creating an account, so that there's no friction to
  see what's already been shared.
- As a guest, I want a quick, name-only step before my first upload, so
  that my photos are attributed to me without the hassle of a real
  account.
- As a returning guest, I want the app to remember me on the same device
  for the same event, so that I'm not asked to identify myself again every
  time I upload.
- As a guest who scans the QR code before the event starts, I want a clear
  "not yet" message rather than an empty or broken-looking page, so that I
  know to come back later.
- As a guest who scans the QR code after the event has closed, I want a
  warm closing message rather than a dead page, so that the event feels
  intentionally wrapped up rather than gone.

## Goals

- [ ] Gallery viewing during the live phase requires no identification at
      all — fully anonymous, read-only access.
- [ ] The first time a guest attempts to upload, they're prompted for a
      display name only (no email, no password) — this is the "minimal
      login."
- [ ] Submitting that prompt creates exactly one `guests` row for that
      event and issues a persistent session token tied to it.
- [ ] A guest with a valid existing session token for an event is never
      shown the identification prompt again on that device.
- [ ] A guest visiting before `start_at` sees a "waiting for d-day" state;
      a guest visiting during `start_at` through `end_at` + 24 hours sees
      the live gallery/upload flow; a guest visiting after that sees a
      "closed" state with a thank-you message — computed from
      `events.start_at`/`end_at` at request time, not from a manually
      toggled status.

## Non-goals (this iteration)

- Linking a guest's identity across multiple devices or browsers — each
  device/browser combination is treated as a distinct guest for a given
  event. No "this is also me" merge flow.
- Enforcing uniqueness on display names — two guests can both be "Sam" at
  the same event; the name is for attribution display only, not identity.
- Cross-event guest identity (a guest is scoped to one event at a time,
  per the existing `guests` table design — one row per guest per event).
- Any actual upload handling, storage, or per-guest upload-count
  enforcement — this PRD only establishes *who* the guest is; enforcing
  `max_uploads_per_guest` against that identity belongs to the upload PRD.
- Guest-initiated account deletion / self-service data removal (flagged as
  open question).

## User flow

1. Guest scans the QR code → lands on `/e/:slug`.
2. App checks `events.status` and, if `active`, the current time against
   `events.start_at`/`end_at` (both defined and validated by
   `prd-event-creation.md`, capped at a 48-hour window):
   - `status = draft` → the event hasn't been published at all; guest
     sees a generic "not live yet" state, no gallery, no identification
     prompt. (This is distinct from the "waiting" phase below, which only
     applies to a *published* event ahead of its start time.)
   - `status = active` and `now < start_at` → **waiting phase.** Guest
     sees a "waiting for d-day" message (default copy — see Open
     Questions on whether it's host-customizable). No gallery, no
     identification prompt.
   - `status = active` and `start_at <= now <= end_at + 24h` → **live
     phase.** Normal flow continues below (anonymous gallery viewing,
     minimal login on upload intent).
   - `status = active` and `now > end_at + 24h`, or `status = archived` →
     **closed phase.** Gallery remains viewable read-only, but any
     upload-intent action is disabled, replaced by a closing message
     ("Thank you for sharing your moments at our day" — default copy, see
     Open Questions) instead of the upload entry point.
3. Guest browses the gallery with no session token, no `guests` row, and
   no prompt of any kind — viewing is fully anonymous.
4. Guest taps "Upload" (or equivalent entry point into the future upload
   flow). Before that flow can proceed, the app checks for an existing,
   valid session token (cookie) scoped to this event slug.
   - **Token present and valid:** skip straight to step 6 — guest is
     already identified, no prompt shown.
   - **Token absent or invalid:** show the minimal-login prompt — a single
     display-name field, no email/password.
5. Guest submits a display name. App creates one `guests` row
   (`event_id`, generated `session_token`, `display_name`, `created_at`)
   and sets the session token as a persistent cookie scoped to this event.
6. Guest is now identified for this event and proceeds into the upload
   flow itself (owned by the future upload PRD).
7. Guest returns later on the same device before the session expires:
   token is still valid, step 4 short-circuits to step 6 — no repeat
   prompt, even if the guest closed the tab or came back days later.
8. Guest returns on a different device, or after clearing cookies: no
   valid token found → treated as a brand-new guest, prompted again per
   step 4-5. This produces a second, unlinked `guests` row for the same
   person — accepted per Non-goals.
9. Guest is mid identification or mid-upload-intent exactly as the event
   crosses from live into the closed phase (i.e., `now` passes
   `end_at` + 24h during their session): the in-flight identification
   prompt is allowed to complete (so the display name isn't lost), but the
   subsequent upload action itself is blocked with the closing message —
   consistent with step 2's closed-phase gating. The same applies to the
   `draft`/`archived` → any status change made directly by the host mid-
   session.

## Acceptance criteria

- **Given** a published event where `start_at <= now <= end_at + 24h`,
  **when** any visitor loads `/e/:slug`, **then** the gallery is visible
  with no login, no prompt, and no `guests` row created.
- **Given** a `draft` event, **when** a visitor loads `/e/:slug`, **then**
  they see a non-upload, non-gallery "not live yet" state.
- **Given** a published event where `now < start_at`, **when** a visitor
  loads `/e/:slug`, **then** they see the "waiting for d-day" state — no
  gallery, no upload entry point.
- **Given** a published event where `now > end_at + 24h` (or the event's
  `status` is `archived`), **when** a visitor loads `/e/:slug`, **then**
  the gallery is viewable read-only, the upload entry point is replaced by
  the closing message, and no identification prompt is shown.
- **Given** a guest with no existing session token for an event, **when**
  they attempt to upload, **then** they're prompted for a display name
  before proceeding, and a `guests` row is created only on submission —
  not merely from viewing the gallery or tapping "Upload" and abandoning.
- **Given** a guest with a valid session token for an event, **when** they
  return to `/e/:slug` and attempt to upload, **then** no identification
  prompt is shown and the existing `guests` row is reused.
- **Given** a guest on a new device or with cleared cookies, **when** they
  attempt to upload on an event they've already contributed to from
  another device, **then** they are treated as a new guest with a new
  `guests` row — no cross-device dedup is attempted.
- **Given** two guests at the same event, **when** both enter the same
  display name, **then** both are accepted — display name is not a unique
  key.

## Data touched

Addition to existing table (per `0_prd_context.md`'s data dictionary,
which currently defines `guests` with `session_token` but not
`display_name`):

- **`guests`** — add `display_name` (string, required at creation, not
  unique). Existing fields (`session_token`, `event_id` FK, `created_at`)
  are unchanged. Whether a `last_seen_at` field is worth adding for
  session-freshness/expiry logic is an open question below.

Read-only:

- `events.status`, `events.slug`, `events.start_at`, `events.end_at` —
  used purely for the phase-gating logic in steps 2 and 9;
  `start_at`/`end_at` are defined, validated, and owned by
  `prd-event-creation.md`. This PRD does not modify `events`.

## API surface

- `GET /events/:slug` — returns event status, `start_at`/`end_at`, and
  minimal public info; the guest-facing phase (waiting/live/closed) is
  computed from these at request time rather than stored, driving the
  gating logic in step 2. Likely shared with the gallery and future
  upload PRDs rather than owned exclusively here.
- `POST /events/:slug/guests` — the minimal-login endpoint; creates a
  `guests` row and returns a session token, called only on step 5's
  submission.
- `GET /events/:slug/guests/me` — validates an existing session-token
  cookie against this event and returns the guest's identity if valid,
  or a clear "not identified" response if not — used by step 4 to decide
  whether to show the prompt.

## Open questions

- **Session token lifetime:** how long does the cookie/session persist —
  tied to the event's own lifecycle (e.g., dies when the event is
  archived or deleted), or a fixed independent TTL (e.g., one year)
  regardless of event state? Affects whether a guest returning to a
  long-archived event is silently re-identified or prompted fresh.
- **Guest data retention:** when an event's photos are deleted per
  retention rules, does the guest's identity row (`display_name`,
  `session_token`) get deleted too, or does it persist as an orphaned
  record? Related to but distinct from the photo-retention open question
  in `0_prd_context.md`.
- **View-only analytics:** should a pure gallery view (no upload intent)
  ever create a lightweight guest record for analytics/moderation
  purposes, or should unidentified viewing genuinely leave zero trace, as
  currently designed? Currently decided as "zero trace" — flagged for
  confirmation since it forecloses any future "X people viewed this
  gallery" feature without a redesign.
- **Display name editing:** once submitted, can a guest change their
  display name later in the same session, or is it fixed for the life of
  that `guests` row?
- **Mid-close upload cutoff:** step 9 assumes an in-flight identification
  prompt is allowed to complete even as the event crosses into its closed
  phase underneath it — confirm this is the desired behavior versus
  hard-cutting the guest off mid-action.
- **Tagline copy source:** are the "waiting for d-day" and "Thank you for
  sharing your moments at our day" messages fixed default copy for every
  event, or host-customizable text entered during event creation (in
  which case `prd-event-creation.md` would need a field for it)? This PRD
  currently assumes fixed defaults.
- **Status vs. phase reconciliation:** `prd-event-creation.md` flags an
  open question on whether `events.status` auto-transitions to `archived`
  once the closed phase is reached, or stays `active` indefinitely with
  only the computed phase changing. This PRD's gating logic works either
  way (it checks both), but the two PRDs should land on the same answer
  before implementation.