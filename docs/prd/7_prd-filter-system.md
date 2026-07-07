# PRD: Filter System

**Owns:** the catalog of visual photo filters a host can apply to their
event's gallery — Dazz Cam-inspired, film-emulation-style presets (color
grade/LUT plus effects like grain or vignette) — the `min_tier` property
each carries, whether filtering can be turned off entirely, and the
processing logic that applies the selected filter to every
guest-uploaded photo for gallery display.
**Does not own:** the template catalog/rendering engine (→
`prd-template-theming-system.md`); the frame catalog and its
name/date-stamping logic (→ `prd-frame-system.md`); the per-download
toggle for whether an exported photo includes the filter — already
defined by `prd-tiering-entitlements.md`'s `download_frame_filter_toggle`
and enforced by a future `prd-photo-download-export.md`; the
event-creation selection UI itself (→ `prd-event-creation.md`, this PRD
only supplies the catalog data it reads); generic image-processing
concerns like EXIF orientation, HEIC conversion, or thumbnail generation
(still unassigned per `0_prd_context.md`).

---

## Problem statement

The product wants every event's gallery to feel visually cohesive by
default — a curated, Dazz Cam-style set of film-look filters, applied
automatically at Basic tier and freely choosable (or removable) at higher
tiers — but nothing today defines what a "filter" is as a cataloged,
applyable asset, or how it's actually processed onto a guest's photo.

## User story

- As a host on Basic tier, I want a tasteful default filter applied to
  every photo automatically, so the gallery feels styled without any
  effort on my part.
- As a host on Premium or Custom tier, I want to choose from a wider set
  of filters, or turn filtering off entirely, so the gallery matches the
  specific mood I want for my event.
- As a guest, I want the photos in the gallery to look visually
  consistent, so the shared collection feels like one cohesive gallery
  rather than a pile of mismatched shots.

## Goals

- [ ] A filter catalog exists: each filter is a defined processing recipe
      (a color transform/LUT, optionally combined with grain/vignette
      parameters) plus a preview and a `min_tier`.
- [ ] A default filter is seeded at `min_tier = basic` and is the only
      option available (and non-optional) at Basic tier.
- [ ] A "no filter" catalog entry exists at `min_tier = premium`, letting
      Premium/Custom hosts disable filtering entirely — modeled as a real
      catalog row, consistent with how `prd-frame-system.md` handles "no
      frame," so selection logic stays uniform across both systems.
- [ ] Filter selection is available in `prd-event-creation.md`'s flow,
      tier-gated the same way templates and frames are.
- [ ] The selected filter is applied to every guest-uploaded photo for
      gallery display automatically — no per-photo host action required.
- [ ] Changing the filter selection, or turning it off, updates how
      already-uploaded photos display without requiring the host to
      re-upload anything.
- [ ] When both a frame and a filter are active on the same photo, the
      filter's color processing is applied first, and the frame overlay
      is composited on top last — the branding/text overlay is never
      recolored by the filter.

## Non-goals (this iteration)

- Custom-tier AI-generated or AI-tuned filters — a known upcoming
  feature, unscoped here, consistent with `prd-template-theming-system.md`
  and `prd-frame-system.md`'s treatment of AI generation.
- The per-download toggle for whether an exported photo includes the
  filter — owned by `prd-tiering-entitlements.md` /
  `prd-photo-download-export.md`.
- A live, camera-style real-time preview (as in a viewfinder app) — this
  product processes already-uploaded photos, not a live camera feed, so a
  static representative preview image per filter is sufficient for v1;
  see Open Questions on whether a "preview on my actual photos" mode is
  worth adding later.
- Building an in-house color-grading tool for authoring new filters —
  new filter recipes are expected to be authored using standard tools
  (e.g., Lightroom-exported LUTs), not built from scratch by engineers.
- Building out a large initial filter catalog — this iteration only
  requires the default filter and the "none" entry; a fuller curated set
  is future work.

## User flow

1. Host reaches the "Choose filter" step of `prd-event-creation.md`'s
   form (alongside the template and frame steps).
2. Event-creation calls this PRD's catalog endpoint and receives every
   filter tagged with its `min_tier`.
3. At Basic tier, the default filter is pre-selected and every other
   option (including "none") is shown disabled with an upgrade
   indicator.
4. At Premium/Custom tier, the host can select "none" or any unlocked
   filter.
5. The chosen `filter_key` is handed to `prd-event-creation.md` to
   persist on the event.
6. When a guest uploads a photo, the event's current filter (if not set
   to "none") is applied to it for gallery display. **Assumed approach:**
   mirroring `prd-frame-system.md`, this is generated and cached at
   render time (keyed by photo + `filter_key`), not baked destructively
   into the original file — so changing the filter later doesn't require
   reprocessing every existing photo. If a frame is also active, the
   filter is applied first, the frame composited on top last (see Goals).
7. **Edge case — host changes filter (or turns it off) after guests have
   already uploaded photos:** previously uploaded photos should reflect
   the new filter (or no filter) the next time the gallery is viewed.

## Acceptance criteria

- **Given** an event on Basic tier, **when** the host reaches the filter
  step, **then** the default filter is selected and every other option,
  including "none," is shown disabled with an upgrade indicator.
- **Given** an event on Premium or Custom tier, **when** the host selects
  "none," **then** guest photos subsequently display unfiltered.
- **Given** a guest uploads a photo to an event with filtering enabled,
  **when** the photo displays in the gallery, **then** it reflects the
  event's current filter with no per-photo host action required.
- **Given** an event has both a frame and a filter active, **when** a
  photo is displayed, **then** the filter's color processing appears
  underneath the frame overlay, not blended into or recolored by it.
- **Given** a host on Premium/Custom changes their filter selection after
  guests have already uploaded photos, **when** the gallery is next
  viewed, **then** previously uploaded photos reflect the new selection.

## Data touched

New table (not yet in the data dictionary — to be added):

- **`filters`** — `id`, `key` (unique, what `events.filter_key`
  references), `display_name`, `preview_url`, `min_tier` (references
  `tiers.key` from `prd-tiering-entitlements.md`), `processing_recipe`
  (jsonb — e.g., a LUT file reference plus grain/vignette parameters, or
  a set of simpler color-adjustment values), `created_at`.

Referenced (not owned) by this PRD:

- `events.filter_key` (already in `0_prd_context.md`'s data dictionary) —
  written by `prd-event-creation.md`, pointing at `filters.key`.
- `tiers.key` (from `prd-tiering-entitlements.md`) — the FK target for
  `min_tier`.

## API surface

- `GET /filters` — public catalog read, tier-tagged, consumed by
  `prd-event-creation.md`'s selection UI.

## Open questions

- **Processing timing:** is the filter applied and cached at render/view
  time (this PRD's working assumption), or baked destructively into the
  stored photo at upload? Should be decided together with the identical
  question in `prd-frame-system.md`, ideally as one shared photo-
  processing pass rather than two independent ones.
- **`processing_recipe` format:** LUT file reference vs. a parametrized
  set of adjustments (brightness/contrast/saturation/grain/vignette) —
  affects what the processing pipeline actually needs to implement.
- **Live preview fidelity:** is a fixed sample image enough for filter
  selection, or should the preview render the host's own already-uploaded
  photos (if any exist) through each filter, similar to the live-preview
  experience `prd-template-theming-system.md` designed for templates?
- **Catalog size and tier split beyond the default:** how many filters
  are planned for v1, and are any Custom-exclusive rather than available
  to any Premium+ host?
- **Underlying image-processing pipeline ownership:** this PRD's
  processing logic depends on wherever EXIF orientation, HEIC conversion,
  and thumbnail generation end up being handled — still unresolved per
  `0_prd_context.md`.