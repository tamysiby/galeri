# PRD: Frame System

**Owns:** the catalog of optional frames a host can apply to their event
— each a transparent overlay design carrying the app's trademark plus
defined positions for two dynamic text fields (couple/host names, event
date) — the `min_tier` property each carries, and the derived "framed"
photo variant: the frame composited on top of the already
filter-processed image, produced specifically for the share feature and
"processed" downloads — never for standard in-app gallery browsing.
**Does not own:** the template catalog/rendering engine (→
`prd-template-theming-system.md`); the filter catalog and the filtered
variant this PRD builds on top of (→ `prd-filter-system.md`); the
event-creation selection UI itself (→ `prd-event-creation.md`); the
underlying couple/host names and event date values (→
`prd-event-creation.md` / `prd-template-theming-system.md`'s `title`
slot); the standard gallery, thumbnail, and slideshow rendering surfaces
(→ `prd-gallery.md`, not yet drafted) — critically, that surface never
shows the frame at all, regardless of the event's frame setting; the
share button/mechanism itself (→ a future `prd-photo-sharing.md`, not yet
drafted) — this PRD only supplies the framed image asset that feature
consumes; the download screen and its original-vs-processed toggle (→
`prd-tiering-entitlements.md`'s existing `download_original_allowed` /
`download_frame_filter_toggle` fields, enforced by a future
`prd-photo-download-export.md`) — a "processed" download delivers this
PRD's framed variant, an "original" download bypasses it entirely;
generic image-processing concerns (EXIF orientation, HEIC conversion,
thumbnail generation), still unassigned per `0_prd_context.md`.

---

## Problem statement

A frame exists to brand a photo when it leaves the gallery — shared
externally or downloaded — with the app's trademark and the event's
names/date, not to decorate every photo a guest scrolls past inside the
app. Nothing today defines that scoping, the frame catalog itself, or how
the derived "framed" image actually gets produced without either
bloating storage for photos nobody ever shares, or slowing down every
photo view with on-the-fly compositing.

## User story

- As a host, I want photos guests share externally to carry my event's
  frame — names, date, and the app's branding — so shared photos still
  feel tied to my event and give the app some organic visibility.
- As a host on Premium or Custom tier, I want to turn framing off
  entirely, so shared or downloaded photos carry no overlay if I don't
  want one.
- As a guest, I want to browse the gallery (thumbnails, slideshow)
  without a frame cluttering every photo, so browsing feels clean.
- As a guest, when I tap "Share" on a photo, I want the shared image to
  look polished with the event's branding, so it's a nice keepsake to
  post elsewhere.

## Goals

- [ ] A frame catalog exists: each frame is a transparent overlay asset
      plus positions/styling for a couple/host-names field and an
      event-date field, tagged with a `min_tier`.
- [ ] A default frame is seeded at `min_tier = basic` and is the only
      option (non-optional) at Basic tier.
- [ ] A "no frame" catalog entry exists at `min_tier = premium`,
      modeled as a real catalog row, consistent with
      `prd-filter-system.md`'s "no filter" entry.
- [ ] Frame selection is available in `prd-event-creation.md`'s flow,
      tier-gated the same way templates and filters are.
- [ ] The frame is applied **only** when producing (a) a photo's
      share-ready image and (b) a "processed" download — **never** for
      standard gallery thumbnail/slideshow display, which shows the
      filtered-but-unframed version regardless of the event's frame
      setting.
- [ ] The framed variant is built by compositing the frame on top of the
      filter-processed image from `prd-filter-system.md` — preserving
      the established processing order (filter first, frame last).
- [ ] Turning framing off is fully optional with no forced minimum
      branding retained anywhere — once set to "none," no trademark
      appears in shares or downloads either.

## Non-goals (this iteration)

- Custom-tier AI-generated frame designs — unscoped here, consistent
  with `prd-template-theming-system.md`'s treatment of AI generation.
- The share button/mechanism itself, and the download screen/toggle UI —
  both owned elsewhere; this PRD only supplies the framed image asset
  those features consume.
- Rendering the standard gallery/thumbnail/slideshow experience — that
  surface never includes the frame at all, and its rendering mechanics
  belong to `prd-gallery.md`.
- Building out a large initial frame catalog beyond the default and
  "none" entries.
- Guest-facing frame selection — only hosts choose a frame.

## User flow

1. Host picks a frame (or "none") during event creation, tier-gated the
   same way as templates and filters.
2. Guest browses the gallery (thumbnail grid or slideshow): photos
   display with the event's filter applied (if any) but **never** with
   the frame — this surface is owned by `prd-gallery.md`, and this PRD
   guarantees the frame never enters that rendering path.
3. Guest opens a single photo and taps "Share" (a future
   `prd-photo-sharing.md`'s entry point). This retrieves or triggers
   generation of the framed variant: the filter-processed image with the
   event's frame composited on top, names/date rendered into their
   defined positions — unless the event's frame is set to "none," in
   which case the shared image is just the filtered version.
4. Host or guest reaches the download screen and chooses:
   - **Original** (only if the tier allows, per
     `prd-tiering-entitlements.md`'s `download_original_allowed`) — the
     raw uploaded file, no filter, no frame, full resolution.
   - **Processed** — the same framed variant used for sharing.
5. **Edge case — event's frame is "none":** steps 3 and 4's "processed"
   output has no frame overlay; the filter (if active) still applies.
6. **Edge case — host changes frame selection after photos have already
   been shared/downloaded:** whether previously generated framed
   variants get regenerated retroactively, or only future shares/
   downloads reflect the change, depends on the architecture decision
   below.

## Architecture question: pre-generate vs. on-demand

Two ways to produce the framed variant, not yet decided:

- **Pre-generate at upload time** (or whenever the frame/filter
  selection changes) and store it alongside the filtered variant:
  predictable and fast at share/download time, but spends storage and
  compute on photos that may never actually get shared.
- **Generate on first share/download request, then cache the result:**
  saves resources for the likely-majority of photos that are only ever
  browsed, but adds latency on that first request and needs a caching
  layer to avoid reprocessing on every click.

Since sharing or downloading an individual photo is presumably far less
frequent than browsing the thumbnail grid, on-demand generation may be
the more cost-efficient default for this specific variant — but this
should be decided jointly with the equivalent question in
`prd-filter-system.md`, since the *filtered* variant (needed for constant
thumbnail/slideshow display) almost certainly needs pre-generation
regardless of what's decided here.

## Acceptance criteria

- **Given** a guest views gallery thumbnails or the slideshow, **when**
  photos display, **then** no frame appears regardless of the event's
  frame setting (the filter still applies if active).
- **Given** a guest taps "Share" on a photo in an event with an active
  frame, **when** the share image is produced, **then** it includes the
  frame's overlay and the event's names/date.
- **Given** a host's tier allows original downloads and they choose that
  option, **when** the file is delivered, **then** it has no filter and
  no frame, at full resolution.
- **Given** a host chooses a "processed" download, **when** the file is
  delivered, **then** it matches the same framed variant used for
  sharing.
- **Given** an event's frame is set to "none," **when** any share or
  processed-download image is produced, **then** no frame overlay or
  trademark appears on it.

## Data touched

New table (not yet in the data dictionary — to be added):

- **`frames`** — `id`, `key` (unique, what `events.frame_key`
  references), `display_name`, `preview_url`, `min_tier` (references
  `tiers.key` from `prd-tiering-entitlements.md`), `overlay_asset_url`
  (the transparent PNG design), `text_slots` (jsonb — position/styling
  for the `names` and `event_date` text fields), `created_at`.

Addition to existing table:

- **`photos`** — add a derived-asset reference for the framed variant
  (e.g., `framed_variant_key`, nullable until generated). Built from
  `prd-filter-system.md`'s filtered variant, not from the raw original
  directly. Whether it's populated eagerly or lazily depends on the
  architecture question above.

Referenced (not owned) by this PRD:

- `events.frame_key` (per `0_prd_context.md`'s data dictionary) —
  written by `prd-event-creation.md`.
- `tiers.key` (from `prd-tiering-entitlements.md`) — the FK target for
  `min_tier`.
- The couple/host names and event date values — sourced from
  `prd-template-theming-system.md`'s `title` slot and
  `prd-event-creation.md`'s `start_at`.

## API surface

- `GET /frames` — public catalog read, tier-tagged, consumed by
  `prd-event-creation.md`'s selection UI.
- An internal function (exact ownership TBD — likely called by whichever
  PRD owns share/download) that requests the framed variant for a given
  photo, generating it if not already cached.

## Open questions

- **Pre-generate vs. on-demand** (above) — the main open architecture
  question; to be decided jointly with the equivalent question in
  `prd-filter-system.md`.
- **Regeneration on frame change:** if a host changes their frame
  selection after photos have already been shared/downloaded, are
  previously generated framed variants regenerated, or does the change
  only apply going forward? Tied to the decision above.
- **Share scope:** does the share feature operate on one photo at a
  time, or can a guest share multiple photos / the whole gallery at
  once? Affects how framed-variant generation needs to scale.
- **Text styling consistency:** does the names/date text need to
  visually match the host's chosen gallery template, or is a single
  fixed text style used across all frames regardless of template?
- **Catalog size and tier split beyond the default:** how many
  additional frame designs are planned for v1, and are any
  Custom-exclusive?
- **Underlying image-processing pipeline ownership:** this PRD's
  compositing depends on wherever EXIF orientation, HEIC conversion, and
  thumbnail generation end up being handled — still unresolved per
  `0_prd_context.md`.