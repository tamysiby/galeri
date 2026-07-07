# PRD Index — Event Photo Uploader

Reference doc for which PRD owns which piece of functionality. Purpose: avoid
re-specifying the same rule (storage limits, guest identity, tiers, etc.) in
multiple PRDs. If a feature brainstorm needs a rule that's owned by another
PRD, **link to it, don't redefine it.**

Each PRD follows the format in `prd-template.md`. This index is a map, not a
substitute for the PRDs themselves.

---

## Foundational — build/decide first

| PRD | Owns | Status |
|---|---|---|
| `prd-host-accounts-billing.md` | Host signup, auth, payment, tier assignment, upgrade/downgrade (incl. mid-event upgrade) | Not started |
| `prd-tiering-entitlements.md` | The Basic/Premium/Custom tier definitions as config: filters/frames/templates available, resolution, download options, storage cap, retention days, AI-gen access. Pricing page copy. | Not started |
| `prd-guest-identity-access.md` | Guest login (name+email, OTP or not), public-link vs. whitelist event access, blocked-guest mechanism | Not started |

## Event setup

| PRD | Owns | Status |
|---|---|---|
| `prd-event-creation.md` | Host creation form (names/slug/text), template/frame/filter picker UI, slug + QR generation, scheduled go-live | Not started |
| `prd-template-theming-system.md` | How templates/frames/filters are authored, stored, and dynamically rendered; custom/manually-DB-inserted templates; AI-generated custom-tier templates | Not started |

## Event runtime

| PRD | Owns | Status |
|---|---|---|
| `prd-guest-gallery-upload.md` | Guest-facing page: gallery view, "+" upload (camera/library), storage-full view-only state | Not started |
| `prd-photo-processing.md` | Compression, filter application, original/compressed/thumbnail generation pipeline | Not started |
| `prd-storage-retention-enforcement.md` | Tracks usage against tier caps, flips event into storage-full state, runs retention-window auto-delete job | Not started |
| `prd-host-dashboard.md` | Dashboard shell/navigation, delegated access for EO/trusted person | Not started |
| `prd-moderation-system.md` | Pause event/gallery, block guest, hide/delete photos, guest self-flag → host queue, guest self-delete-own-photo, slideshow curation | Not started |
| `prd-slideshow-mode.md` | Live display during event, pulls from moderation-approved set | Not started |
| `prd-photo-download-export.md` | End-of-event bulk download, tier-gated options (frame/filter on/off, original vs. compressed) | Not started |

## Cross-cutting / internal

| PRD | Owns | Status |
|---|---|---|
| `prd-notification-system.md` | Email service integration; host+guest notifications (confirmations, limit reached, retention warnings, final file delivery) | Not started |
| `prd-admin-dashboard.md` | Internal-only: cross-event overview, payments, user management | Not started |

---

## Dependency / build order

```
1. Host Accounts & Billing
2. Tiering & Entitlements
3. Guest Identity & Access
        │
        ▼
4. Event Creation ──┬── 5. Template & Theming System
        │            │
        ▼            ▼
6. Guest Gallery & Upload ── 7. Photo Processing ── 8. Storage & Retention Enforcement
        │
        ▼
9. Host Dashboard ── 10. Moderation System
        │
        ▼
11. Slideshow Mode ── 12. Photo Download & Export
        │
        ▼
13. Notification System
        │
        ▼
14. Admin Dashboard
```

Items on the same row can be worked in parallel once their upstream
dependency is done.

---

## Ownership rules (how overlap is avoided)

- **Storage caps & retention windows** are *defined* once (Tiering &
  Entitlements), *enforced* once (Storage & Retention Enforcement), and
  *surfaced* by whichever UI needs to react to them (Guest Gallery, Host
  Dashboard). Those PRDs reference the enforcement PRD rather than
  re-specifying the rule.
- **Guest identity** (name/email, OTP, blocked status) is defined once
  (Guest Identity & Access) and referenced by Moderation, Event Creation's
  access-control step, and Guest Gallery & Upload.
- **Tier-gated behavior** (which filters, download options, resolution) is
  defined once (Tiering & Entitlements) and referenced by Event Creation,
  Template & Theming, and Photo Download & Export — none of those PRDs
  should list tier prices or caps directly.

---

## Open questions carried over from project context

These still apply and should be resolved inside whichever PRD above claims
them, then reflected back here:

- Image processing sync-vs-async → `prd-photo-processing.md`
- Notifications scope/triggers → `prd-notification-system.md`
- Offline/poor network upload handling → `prd-guest-gallery-upload.md`
- Environments (staging vs prod) → not yet assigned to a PRD
- Cost guardrails / billing alerts → `prd-host-accounts-billing.md` or a
  short ops doc, not yet decided

---

*Update the Status column as PRDs move from Not started → Draft → Final.
If a feature surfaces that doesn't fit an existing row, add it here first
before writing the PRD, so the ownership stays non-overlapping.*