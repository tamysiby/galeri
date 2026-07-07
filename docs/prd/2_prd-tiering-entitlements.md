# PRD: Tiering & Entitlements

**Owns:** the definition of what Basic/Premium/Custom each include — pricing,
resolution/download rules, retention window, AI-generation access, and the
storage-limit *value* per tier. The pricing page content is driven by this
data.
**Does not own:** which specific templates/frames/filters belong to which
tier (→ `prd-template-theming-system.md`, which reads tier as a property of
each design asset), *enforcing* storage/retention limits (→
`prd-storage-retention-enforcement.md`), the download UI itself (→
`prd-photo-download-export.md`), tier assignment/payment on an event (→
`prd-host-accounts-billing.md`). This PRD is the single source of truth
other PRDs query — it does not itself gate or block anything.

---

## Problem statement

The product has three pricing tiers, but nothing yet defines what each one
actually entitles a host to in a way the rest of the system can check.
Features like the event-creation paywall, the download screen, the
retention job, and AI template generation all need to answer "is this
host's tier allowed to do X" — without a single authoritative,
queryable definition, each feature would end up hardcoding its own copy of
the rules, and those copies will inevitably drift out of sync with each
other and with the pricing page.

## User story

As a host, I want a clear, consistent picture of what each tier gets me —
on the pricing page, at the paywall, and inside the dashboard — so that I
can decide whether to upgrade, and other parts of the product all agree
with each other about what I'm entitled to.

## Goals

- [ ] Pricing page displays all three tiers with a feature comparison
      driven by this data
- [ ] The event-creation paywall (both the tier-selection screen and the
      mid-form locked-feature paywall, per `prd-host-accounts-billing.md`)
      renders its comparison from this same data
- [ ] Entitlement checks are available for: resolution on download,
      frame/filter toggle on download, AI-generation access, photo
      retention window, and storage limit

## Non-goals (this iteration)

- Promo codes, discounts, or per-host custom pricing
- Regional/multi-currency pricing (per `prd-host-accounts-billing.md`)
- Grandfathering logic for events purchased under a previous version of a
  tier's entitlements (flagged as open question, not designed here)
- The visual/UX design of the pricing page or paywall — this PRD supplies
  the data, not the layout
- Rate-limiting or cost controls on Custom tier's AI generation calls
  (flagged as open question — likely belongs with
  `prd-template-theming-system.md` since that's where the AI generation
  flow itself lives)

## User flow

Tiering has no flow of its own — it's a data source other flows read from.
The relevant read points:

1. **Pricing page (public, no login):** renders all three tiers side by
   side from this data — name, price, and entitlement summary.
2. **Tier-selection paywall (start of event creation):** renders the same
   three tiers with the same entitlement summary, in context of "choose
   for this event."
3. **Mid-form locked-feature paywall:** host clicks a disabled
   template/frame/filter; the system checks that asset's required tier
   (owned by the theming PRD) against the event's current tier from this
   data, and if it doesn't meet the requirement, shows the paywall framed
   around that specific feature.
4. **Download screen:** checks the event's tier against this data to
   determine whether original-resolution and frame/filter-toggle options
   are enabled or shown disabled with an upgrade indicator.
5. **Retention job:** reads `photo_retention_days` for the event's tier to
   determine deletion timing.
6. **AI template/filter generation (Custom tier):** checks
   `ai_generation_enabled` before allowing the prompt-based flow to run.
7. **Storage enforcement:** reads the tier's storage-limit value; the
   *mechanism* for what counts against it is decided and enforced
   elsewhere, but the *value* originates here.

## Acceptance criteria

- **Given** a visitor on the pricing page, **when** the page loads,
  **then** all three tiers are displayed with entitlements pulled from
  this data, not hardcoded in the page itself.
- **Given** a host on the tier-selection or mid-form paywall, **when** it
  renders, **then** the entitlement summary matches the pricing page
  exactly, because both read the same source.
- **Given** an event on Basic tier, **when** the host reaches the download
  screen, **then** original resolution and frame/filter-toggle options are
  shown but disabled, with a visual indicator that they're only available
  on Premium/Custom.
- **Given** an event on Premium or Custom tier, **when** the host reaches
  the download screen, **then** original resolution is available and
  frame/filter can be toggled on or off.
- **Given** an event on Basic or Premium tier, **when** a host tries to
  access AI template/filter generation, **then** it is blocked; **given**
  an event on Custom tier, it is available.
- **Given** any event, **when** the retention job runs, **then** it deletes
  photos older than the exact `photo_retention_days` value defined for
  that event's tier — 14 for Basic, 90 for Premium/Custom (pending
  confirmation, see Open Questions).

## Data touched

New table (not yet in the data dictionary — to be added):

- **`tiers`** — `key` (basic/premium/custom, primary key), `display_name`,
  `price_cents` (nullable/0 for Basic), `currency`,
  `photo_retention_days`, `download_original_allowed` (bool),
  `download_frame_filter_toggle` (bool), `ai_generation_enabled` (bool),
  `storage_limit` (jsonb — deliberately flexible pending the open question
  below on whether the limit is by size, photo count, or per-guest cap;
  whichever dimension(s) get decided populate keys here), `created_at`,
  `updated_at`.

Referenced (not owned) by this PRD:

- `events.tier` (from `prd-host-accounts-billing.md`) — the FK into this
  table.
- Template/frame/filter records (from `prd-template-theming-system.md`)
  will each carry a `min_tier` or similar field that this PRD's data gets
  compared against.

## API surface

- `GET /tiers` — public, returns all tier definitions; used by the pricing
  page, both paywalls, and the download screen
- `GET /tiers/:key/entitlement-check` — internal helper (or equivalent
  server-side function) other services call with a specific entitlement
  key (e.g. `ai_generation_enabled`) and an event's tier, returning
  allowed/blocked — avoids every consuming feature re-implementing the
  comparison logic

## Open questions

- **Storage limit dimension:** still undecided whether the cap is by total
  size (e.g. 1GB), photo count, or a combination of per-guest upload limit
  + guest count. This PRD stores whatever gets decided but doesn't decide
  it — that call belongs with `prd-storage-retention-enforcement.md`,
  since it's the one doing the enforcing.
- **Exact pricing:** Premium and Custom price points aren't set yet —
  placeholder values needed until a business decision is made.
- **Premium retention window:** noted as "90 days, tentative" — needs
  confirming before it's treated as final.
- **Custom tier inheritance:** Custom is described as "same as Premium"
  for resolution/retention, plus AI generation on top. Confirming that's
  correct rather than Custom having any independent differences worth
  modeling separately.
- **Tier definition changes over time:** if pricing or entitlements for a
  tier change after some events have already purchased it, do those
  events keep their original terms (grandfathered) or move to the new
  definition? Not designed here.
- **AI generation cost/abuse controls:** Custom tier's AI-generated
  templates/filters cost money to run (image/LLM generation). Is there a
  cap on generations per purchase, or is it unlimited for the tier price?