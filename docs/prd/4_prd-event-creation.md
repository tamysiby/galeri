# PRD: Event Creation

**Owns:** the event creation form itself once tier selection is done —
event name, slug, template/frame/filter picks, event settings
(`moderation_enabled`, `allow_downloads`, `max_uploads_per_guest`), the
event's scheduled live window (start date/time, end date/time, capped at
48 hours), draft-to-active publishing, and QR code generation for the
finished event.
**Does not own:** the tier-selection screen and payment/paywall mechanics
(→ `prd-host-accounts-billing.md`), what each tier entitles a host to (→
`prd-tiering-entitlements.md`), which templates exist and which tier each
requires (→ `prd-template-theming-system.md`), which frames exist (→
`prd-frame-system.md`), which filters exist (→ `prd-filter-system.md`),
the guest-facing gating and phase copy (waiting/live/closed) that
reads the start/end times this PRD defines (→
`prd-guest-identity-access.md`), storage/retention enforcement (→
`prd-storage-retention-enforcement.md`), the dashboard shell this flow is
launched from (→ `prd-host-dashboard.md`).
This PRD assumes an `events` row already exists in `draft` status with
`tier` and `host_id` set by the time a host reaches it — per
`prd-host-accounts-billing.md` step 4, that row and the tier-selection
screen happen immediately on "Create an event," before this PRD's form is
ever shown.

---

## Problem statement

Once a host has picked a tier (and paid, if required), there's no defined
path for actually configuring the event itself — giving it a name, a
public URL, a visual theme, and the settings that govern how guests
interact with it. Without this, a paid or free tier selection has nothing
to attach to, and the host has no way to get from "I chose a tier" to "I
have a working QR code to hand out."

## User story

- As a host, I want to name my event and get a shareable link/QR code, so
  that I can invite guests.
- As a host, I want to pick a template, frame, and filter for my gallery,
  so that it matches the look of my event.
- As a host, I want to enable moderation, so that I can catch and remove
  malicious or inappropriate uploads (nudity, spam, unrelated content)
  before they're visible to other guests.
- As a host, I want download access and per-guest upload limits to be
  governed by my tier, so that those controls support the product's
  monetization rather than being fully open, self-serve settings I could
  otherwise use to sidestep upgrading.
- As a host on Basic tier, I want to see what Premium/Custom templates
  look like even if I can't use them yet, so that I'm motivated to
  upgrade rather than not knowing they exist.
- As a host, I want my in-progress event to be saved automatically, so
  that I don't lose my work if I close the tab mid-setup.
- As a host, I want to set a start and end date/time for my event, so
  guests know exactly when the gallery is open, and so it closes itself
  afterward without me having to remember to shut it down manually.

## Goals

- [ ] Host can set an event name and a public slug, with the slug
      auto-suggested from the name and editable, validated for uniqueness.
- [ ] Host can select a template, frame, and filter; options requiring a
      higher tier than the event's current `tier` are shown disabled with
      an upgrade indicator, per `prd-tiering-entitlements.md`'s
      entitlement data.
- [ ] Clicking a disabled template/frame/filter triggers the mid-form
      paywall owned by `prd-host-accounts-billing.md`, without losing any
      other field the host has already filled in.
- [ ] Host can configure `moderation_enabled`, `allow_downloads`, and
      `max_uploads_per_guest` as part of the same form.
- [ ] Form state is persisted continuously against the existing `events`
      row (no separate "save draft" action needed) so the host can leave
      and resume.
- [ ] Host can publish the event, transitioning it from `draft` to
      `active`, which generates a QR code / shareable link pointing at
      the event's slug.
- [ ] Host sets a start date/time and end date/time for the event; the
      app validates that the window is no more than 48 hours long and
      that the end is after the start.
- [ ] Those saved start/end times become the source of truth
      `prd-guest-identity-access.md` reads to determine whether a guest
      sees a "not yet live" state, the live gallery/upload flow, or a
      "closed" state — this PRD only stores and validates the times, it
      doesn't render the guest-facing phases itself.

## Non-goals (this iteration)

- The tier-selection screen and any payment flow — entirely owned by
  `prd-host-accounts-billing.md`; this PRD only reacts to the tier already
  set on the event.
- Defining which templates exist or their tier requirements — owned by
  `prd-template-theming-system.md`; defining which frames or filters
  exist — owned by `prd-frame-system.md` and `prd-filter-system.md`
  respectively; this PRD only reads that data to decide enabled/disabled
  state.
- Automatic *publishing* itself (draft → `active`, QR code generation) —
  that remains a manual "Publish" click this iteration. What's now
  scheduled is guest *access* within an already-published event's start/
  end window, not the publish action itself.
- Editing the start/end window once the event has entered its live phase
  (i.e., extending an event on the fly after it's already started) —
  locked once live begins, this iteration; see Open Questions.
- Co-host / delegated dashboard access to edit an event (→
  `prd-host-dashboard.md` non-goal, per `prd-host-accounts-billing.md`).
- Editing or republishing an `archived` event.
- Bulk/duplicate event creation ("clone my last event").

## User flow

1. Host arrives here immediately after `prd-host-accounts-billing.md`'s
   tier-selection step: an `events` row already exists in `draft` status
   with `tier` and `host_id` set (Basic by default, or Premium/Custom if
   payment just succeeded).
2. Host enters an event name. A slug is auto-suggested from it (e.g.,
   "Sarah's Wedding" → `sarahs-wedding`, with a random suffix appended if
   the base slug collides) and shown as editable. Host can accept or
   customize it; the app validates uniqueness on change/blur.
3. Host selects template, frame, and filter from the options surfaced by
   `prd-template-theming-system.md`, `prd-frame-system.md`, and
   `prd-filter-system.md` respectively. Each option not permitted at the
   event's current tier renders visibly but disabled, with an upgrade
   indicator — consistent with how `prd-tiering-entitlements.md` treats
   Basic-tier download options.
   - Host clicks a disabled option → the mid-form paywall
     (`prd-host-accounts-billing.md` step 5) opens, framed around that
     specific feature. Host can complete payment (event's `tier` updates,
     the option becomes enabled and can now be selected) or dismiss and
     continue with a permitted option. All other filled-in fields are
     preserved either way.
4. Host configures settings: `moderation_enabled` (on/off), 
   `allow_downloads` (on/off), `max_uploads_per_guest` (numeric, optional
   — blank means unlimited).
4a. Host sets a start date + time and an end date + time for the event.
    The app validates, inline, that the end is after the start and that
    the gap between them is no more than 48 hours — if the host picks a
    longer window, they see an error and must shorten it before
    continuing. These are the timestamps `prd-guest-identity-access.md`
    uses to decide, at request time, whether a guest sees a "waiting for
    d-day" state, the live gallery, or a "closed" state (open through
    24 hours past the end time before it closes to guests — see
    `prd-guest-identity-access.md` for the guest-facing behavior of that
    window).
5. Every field change is saved against the existing `events` row as the
   host fills it in — no explicit save step, and no risk of losing
   progress if the host navigates away and returns later (the row is
   found by `host_id` + `draft` status from the dashboard).
6. Once required fields are complete (name, slug, template — frame/filter
   may have sensible defaults), host clicks "Publish" / "Go live."
   - App does a final validation pass (slug still unique, no required
     field missing).
   - `events.status` transitions from `draft` to `active`.
   - A QR code and shareable link are generated pointing at `/e/:slug` and
     shown to the host to download/share.
7. **Edge case — slug taken at publish time:** if another event claimed
   the same slug between validation and publish (race condition), host is
   shown an inline error and asked to adjust the slug before retrying.
8. **Edge case — host abandons before publishing:** the event simply
   remains in `draft` indefinitely, subject to the 365-day draft
   expiration job owned by `prd-host-accounts-billing.md`.
9. **Edge case — host edits an already-`active` event:** settings
   (moderation, downloads, upload limit) and theming remain editable
   after go-live; name and slug become locked once published, since the
   slug may already be printed/distributed as a QR code.
10. **Edge case — host edits the start/end window before the event goes
    live:** if `now < start_at`, the host can still adjust the start/end
    times (subject to the same 48-hour-max validation). Once `now >=
    start_at` — the event has entered its live phase for guests — the
    window locks and can no longer be edited this iteration.

## Acceptance criteria

- **Given** a host with a `draft` event, **when** they type an event name,
  **then** a unique slug is auto-suggested and both are saved against the
  existing `events` row without creating a new one.
- **Given** a host enters a slug that's already in use, **when** they blur
  the field or attempt to publish, **then** they see a clear uniqueness
  error and cannot proceed until it's resolved.
- **Given** an event on Basic tier, **when** the host views template/
  frame/filter options, **then** Premium/Custom-only options are visible
  but disabled with an upgrade indicator, matching
  `prd-tiering-entitlements.md`'s entitlement data.
- **Given** a host on Basic tier clicks a disabled template, **when** the
  mid-form paywall appears, **then** all previously entered fields (name,
  slug, settings) remain intact whether or not payment completes.
- **Given** a host successfully upgrades via the mid-form paywall,
  **when** they return to the form, **then** the previously disabled
  option is now selectable and the event's `tier` reflects the upgrade.
- **Given** a host has filled in the required fields, **when** they click
  "Publish," **then** `events.status` becomes `active` and a QR
  code/shareable link is generated and displayed.
- **Given** an `active` event, **when** the host edits moderation,
  downloads, or theming settings, **then** the changes are saved
  immediately; **when** they attempt to edit the name or slug, **then**
  those fields are locked/read-only.
- **Given** a host closes the tab mid-form and returns later from the
  dashboard, **when** they reopen the same draft event, **then** all
  previously entered fields are exactly as they left them.
- **Given** a host sets an end date/time more than 48 hours after the
  start date/time, **when** they attempt to save that change, **then** a
  validation error blocks it until the window is 48 hours or less.
- **Given** a host sets an end date/time at or before the start date/
  time, **when** they attempt to save that change, **then** a validation
  error blocks it.
- **Given** a published event where `now < start_at`, **when** the host
  edits the start or end time, **then** the change is accepted (subject
  to the 48-hour cap); **given** `now >= start_at`, **when** the host
  attempts the same edit, **then** the fields are locked/read-only.

## Data touched

Changes to existing table:

- **`events`** — add `name` (string, required — not yet in the data
  dictionary, which currently only lists `slug` as the public identifier;
  a separate human-readable display name is needed for the host UI, QR
  code labeling, and eventually the gallery header). `slug`, `status`,
  `template_key`, `frame_key`, `filter_key`, and `settings` jsonb
  (`moderation_enabled`, `allow_downloads`, `max_uploads_per_guest`) are
  all read/written here per the existing data dictionary. `tier` and
  `host_id` (from `prd-host-accounts-billing.md`) are read-only in this
  PRD's scope — this form never changes them directly; only the paywall
  flow does. Also add `start_at` and `end_at` (both timestamptz — the UI
  collects date and time as separate inputs per boundary, but they're
  stored as two combined timestamps rather than four separate columns).
  Both are validated server-side (not just client-side) against the
  48-hour-max, end-after-start rule, since this window drives guest
  access and can't rely on client validation alone.

Referenced (not owned) by this PRD:

- Template catalog and `min_tier` values (→ `prd-template-theming-system.md`).
- Frame catalog and `min_tier` values (→ `prd-frame-system.md`).
- Filter catalog and `min_tier` values (→ `prd-filter-system.md`).
- Tier entitlement data used to compute enabled/disabled state (→
  `prd-tiering-entitlements.md`).

## API surface

- `GET /host/events/:id` — fetches the current draft (or active) event's
  full field set, used both on first entry and on resume.
- `PATCH /host/events/:id` — updates any subset of name, slug, theming
  fields, or settings; called on field change/blur rather than a single
  bulk submit, to support the no-explicit-save-step design.
- `GET /host/events/:id/slug-available?slug=...` — uniqueness check used
  for inline validation as the host types/edits the slug.
- `POST /host/events/:id/publish` — validates required fields and slug
  uniqueness, transitions `draft` → `active`.
- `GET /host/events/:id/qrcode` — returns the generated QR code
  image/link for the published event.

## Open questions

- **Required vs. optional theming fields:** does publishing require an
  explicit frame/filter choice, or do template/frame/filter fall back to
  sensible defaults (e.g., "no frame," "no filter") if the host skips
  them? Affects what "required fields" means in the publish validation.
- **Default settings values:** what are the actual defaults for
  `moderation_enabled`, `allow_downloads`, and `max_uploads_per_guest`
  when the form first loads — off/on/unlimited, or something more
  conservative? Not yet decided.
- **Slug lock timing:** this PRD assumes the slug locks at first publish
  (to protect already-distributed QR codes) — confirm that's correct
  rather than locking immediately on creation or allowing edits with a
  QR-regeneration warning instead.
- **Timezone handling:** are start/end times captured in the host's local
  timezone, the event's (potentially different) location timezone, or
  entered/stored in UTC and displayed converted? Matters for both the
  host's input UX and how `prd-guest-identity-access.md` compares "now"
  against `start_at`/`end_at` for guests who may be in yet another
  timezone.
- **24-hour grace period — fixed or configurable:** this iteration treats
  the post-end grace window as a fixed 24 hours for every event. Is that
  a hard product constant, or should hosts eventually be able to tune it?
- **Immediate/"live now" starts:** can a host set `start_at` to right now
  (or even a few minutes in the past) so the event goes live immediately
  on publish, or must `start_at` always be in the future at save time?
- **Relationship between `events.status` and the live window:** with
  guest access now driven by `start_at`/`end_at` rather than the
  `status` field alone, does `status` still transition to `archived`
  automatically once the closed phase is reached, or does `status` stay
  `active` indefinitely post-publish while only the *guest-facing* phase
  changes? This affects how the dashboard lists past events and needs
  reconciling with `prd-guest-identity-access.md`.
- **Un-publishing:** if a host publishes by mistake, is there a way to
  revert `active` back to `draft`, or is publish a one-way action this
  iteration (mirroring the "no downgrade" one-way stance in
  `prd-host-accounts-billing.md`)?