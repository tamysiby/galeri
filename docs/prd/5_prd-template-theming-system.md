# PRD: Template & Theming System

**Owns:** the catalog of gallery *templates* a host can apply to their
event — their definitions, previews, and the `min_tier` property each
carries — and the schema-driven rendering engine that powers an instant,
accurate live preview of a template without requiring new templates to be
compiled into the app.
**Does not own:** frames and filters — a distinct asset type that will get
its own PRD; this PRD covers templates only, and doesn't assume anything
about how that future PRD models them. Custom tier's prompt-based AI
generation flow — a known upcoming feature, but nothing here designs it;
it isn't in scope for this iteration at all. The tier-comparison logic
that decides whether a given `min_tier` is allowed for an event's current
tier (→ `prd-tiering-entitlements.md`, which this PRD's templates are
compared against but never queries directly). The event-creation
selection UI screen that hosts this preview and its enabled/disabled
rendering, or the mid-form paywall triggered by a locked template (→
`prd-event-creation.md`). The host-entered content that fills a
template's content slots (title/names, tagline, header/footer copy) —
this PRD defines what each slot expects, but the actual values are event
data collected via `prd-event-creation.md`'s form. Persisting the host's
selection onto the event (`events.template_key` is written by
`prd-event-creation.md`, this PRD only supplies the catalog that key
points into). Rendering the actual guest-facing gallery page (→
`prd-gallery.md`, not yet drafted) — though it's expected to reuse this
same rendering engine, so the creation-time preview should be
pixel-accurate to what guests actually see, not a separate mockup.

---

## Problem statement

Hosts need a way to visually customize their event gallery beyond a
fixed, one-size-fits-all layout — different events call for genuinely
different looks, not just a different accent color. Nothing today
defines what a template actually is, how it's cataloged, or how it
renders.

Templates are structurally distinct from one another — different header
alignment, different photo grid position, different text placement — not
just a color/CSS-variable swap. But the actual pieces that make up a
gallery page (a title, a tagline, the photo grid, an upload button) are
largely the same fixed set across every template; what changes is their
position and arrangement, not their function. A catalog that only stores
a static preview image can't power a real live preview, and a naive
approach (one hardcoded component per template, imported at build time)
would mean every new template requires an app rebuild and redeploy,
which doesn't scale as the catalog grows.

## Rendering architecture (in progress)

Two approaches were ruled out early, before settling on the current
direction:

- **Runtime script fetching** (custom templates compiled to standalone
  JS, loaded at runtime): rejected — unacceptable XSS surface for this
  product's scale, and the iframe sandboxing needed to make it safe is
  more infrastructure than it's worth here.
- **Module federation** (templates as separately hosted micro-frontends):
  rejected — build-tooling complexity aimed at platforms with a
  dedicated theming team, not this product.

What both rule out is compiling template-specific code into the app.
What's still being refined is exactly what the metadata-driven
alternative looks like:

- **Full block schema (originally proposed):** a template stores an
  ordered list of typed blocks, each carrying both identity and full
  config. More flexible than needed here, since the underlying pieces
  don't structurally vary in themselves — only their position does.
- **Named slots + fixed components (current direction):** the product
  ships one fixed component per piece — a `Title`, a `Tagline`, a
  `Gallery`, an `UploadCta`, optional `Header`/`Footer` — none of which
  change in behavior or internal structure between templates. A template
  is just a *layout map*: which slots it uses and where each one sits
  (e.g., a CSS Grid `grid-template-areas`-style map, or an
  `{x, y, w, h}`/order list per slot). The same dynamic data (the host's
  title text, tagline, live photo grid) flows into whichever slot each
  template designates. This mirrors how slot/placeholder-based
  customization works elsewhere — presentation software layouts, page
  builder sections, and native `<slot>` patterns in Web Components/Vue
  all separate "what content exists" from "where it sits" the same way.

The named-slots direction is simpler to build for this product
specifically, since the actual inventory of moving pieces is small and
fixed (see below) — there's no need for a general-purpose block-type
system when only positioning, not composition, varies template to
template. **Not yet finalized** — the exact position-map format (grid
areas vs. coordinates vs. order list) is still open.

## v1 slot inventory

**Functional slots** — same fixed component and behavior in every
template; only position/style varies:
- `gallery` — the guest photo grid itself.
- `upload_cta` — the "+" upload/camera-mode entry point guests tap to
  start the minimal-login-then-upload flow (→
  `prd-guest-identity-access.md` for what happens after the tap).

**Content slots** — host-entered text, same component, position varies:
- `title` — the event's names/title (e.g., a couple's names for a
  wedding). Stored generically rather than as wedding-specific
  `bride_name`/`groom_name` fields, since this product isn't
  wedding-only (per `0_prd_context.md`).
- `tagline` — free text the host writes (e.g., "Thank you for sharing
  your moments with us"), shown as an always-visible live-gallery
  caption. Confirmed separate from the post-event closing message
  `prd-guest-identity-access.md` displays once the gallery closes — that
  message is not sourced from this slot.
- `header` (optional).
- `footer` (optional).

A template's `layout_schema` is a slot-position map (which slots it uses,
and where/how each is arranged) rather than a full component
specification — the components themselves are fixed and shared, not
template-specific.

## User story

- As a host, I want to browse a library of templates when setting up my
  event, so that I can pick a look without needing design skills.
- As a host, I want to see a preview of a template before I select it, so
  I'm not choosing blind.
- As a host, I want to click a template and instantly see my gallery
  restructured to that layout — not just a swapped color scheme — so I
  understand exactly what I'm committing to before saving.

## Goals

- [ ] A queryable catalog of templates exists, each with a `min_tier`
      value that `prd-tiering-entitlements.md`-driven features compare
      against.
- [ ] The catalog returns enough per-template data (preview image,
      display name, key, `layout_schema`) for `prd-event-creation.md`'s
      selection UI to render without this PRD knowing anything about how
      it's displayed.
- [ ] Each template stores a `layout_schema` (a slot-position map) rather
      than only a static preview image, so a live preview can render the
      actual structure, not just a thumbnail.
- [ ] One shared, pre-built slot-rendering component consumes any
      template's `layout_schema` and renders it — no template-specific
      code is compiled into the app, so a new template is addable via a
      new catalog row alone, no rebuild or redeploy required.
- [ ] Clicking a template in the selection UI renders an instant, accurate
      live preview of that layout, powered by this rendering engine.

## Non-goals (this iteration)

- Frames and filters — a distinct asset type getting its own PRD; not
  designed or modeled here at all.
- Custom tier's AI-generated templates — a known upcoming feature, but
  entirely out of scope this iteration; no data model, flow, or API
  designed here for it.
- Runtime script fetching and module federation as rendering approaches —
  evaluated and rejected (see Rendering architecture above).
- Supporting arbitrary, developer-authored template code — the slot
  engine means every template is limited to the pre-built slot types this
  system ships with, not unlimited creative freedom.
- An admin tool or workflow for curating the catalog — assumed to be
  seeded directly for now.

## User flow

1. Host reaches the template step inside `prd-event-creation.md`'s form.
   (Frame/filter selection, if and when it exists, is a separate step
   owned by a future PRD, not this one.)
2. Event-creation calls this PRD's catalog endpoint and receives every
   available template tagged with its `min_tier` and `layout_schema`.
3. Event-creation (not this PRD) compares each template's `min_tier`
   against the event's current tier and renders accordingly — this PRD is
   unaware of that comparison happening.
4. Host clicks a template (including ones shown disabled for their tier,
   so they can still see what they'd be upgrading for). The shared
   slot-rendering component consumes that template's `layout_schema` and
   renders a live preview instantly — no page navigation, no network
   round-trip beyond the schema already fetched in step 2.
5. Event-creation's form surfaces an input field for each content slot
   the selected template uses (e.g., `title` prompts for name(s),
   `tagline` prompts for the free-text caption). As the host types, the
   live preview updates in place with the real values — this PRD supplies
   which fields to ask for based on the schema, but collecting and
   persisting the values is `prd-event-creation.md`'s job.
6. Gallery-slot preview content itself (sample placeholder photos vs. any
   photos the event may already have) is populated by whatever's
   available — see Open Questions.
7. Host selects a template; the corresponding key is handed back to
   `prd-event-creation.md` to persist as `events.template_key`.

## Acceptance criteria

- **Given** the event-creation form requests the template catalog,
  **when** it loads, **then** every returned template includes a
  `min_tier` and a `layout_schema`, and none of that data is hardcoded in
  the client.
- **Given** a host clicks any template in the catalog, **when** the click
  registers, **then** a live preview renders using that template's
  `layout_schema` — full structural rearrangement (slot positions), not
  just a color/style change.
- **Given** a new template row is added with a valid `layout_schema`,
  **when** a host next opens the catalog, **then** it renders correctly
  with no application code changes or redeploy required.

## Data touched

New table (not yet in the data dictionary — to be added):

- **`templates`** — `id`, `key` (unique, what `events.template_key`
  references), `display_name`, `preview_url`, `min_tier` (references
  `tiers.key` from `prd-tiering-entitlements.md`), `layout_schema` (jsonb
  — the slot-position map the rendering engine consumes for live
  preview), `created_at`.

Referenced (not owned) by this PRD:

- `tiers.key` (from `prd-tiering-entitlements.md`) — the FK target for
  `min_tier`.
- `events.template_key` (from `0_prd_context.md`'s data dictionary) —
  written by `prd-event-creation.md`, pointing at `templates.key`.
  `events.frame_key` / `filter_key` are out of scope for this PRD
  entirely — owned by whichever future PRD models frames/filters.

## API surface

- `GET /templates` — public catalog read, tier-tagged, consumed by
  `prd-event-creation.md`'s selection UI; rows include `layout_schema` so
  the client can render a live preview from the same payload used to
  render the catalog list, with no separate per-click network call.

## Open questions

- **Exact `layout_schema` format:** still being decided — a CSS
  Grid-area-style map, an `{x, y, w, h}` list per slot, or a simpler
  ordered/flex arrangement. This is the core unresolved piece of the
  rendering architecture discussion above.
- **Slot set flexibility across event types:** does the wedding-shaped
  `title` slot (assuming two names) need an alternative for other event
  types (a single `host_name` slot for a birthday or corporate event), or
  does one generalized `title` slot cover it well enough?
- **Content storage shape:** content-slot values (title names, tagline
  text, header/footer copy) need a home on `events` — a single flexible
  jsonb `content` field keyed by slot name, or dedicated columns? Affects
  `prd-event-creation.md`'s data model, not just this PRD's.
- **Live preview content source:** does the preview render using the
  event's real uploaded photos so far, or placeholder sample images —
  relevant since a host is typically previewing during creation, before
  any guest has uploaded anything?
- **Where frames/filters and AI generation actually land:** both are
  known upcoming work, deliberately unscoped here — flagging so they
  don't get lost: a future `prd-frames-filters.md` and a future PRD for
  Custom tier's AI generation flow will need to exist before those
  features can be built.