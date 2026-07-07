# Data dictionary

Last updated: 2026-07-01

One row per column. Update this whenever a migration changes the schema — treat it as part of the migration PR, not an afterthought.

## events

| Column | Type | Nullable | Notes |
|---|---|---|---|
| id | uuid | no | Primary key |
| slug | text | no | Unique. Public URL identifier (e.g. `/e/sam-and-jamie`). Enforced at the DB level to be lowercase, hyphen-separated via `events_slug_format_check` |
| bride_name | text | yes | Display field |
| groom_name | text | yes | Display field |
| event_date | date | yes | Display field, not used for gating uploads |
| host_email | text | yes | Contact for the event owner. No `hosts` table — identity is not normalized, so no login/multi-event ownership yet |
| tagline | text | yes | Display field |
| template_key | text | no | Defaults to `'classic'`. Selects page layout/theme |
| frame_key | text | no | Defaults to `'soft-white'`. Selects photo frame style |
| filter_key | text | no | Defaults to `'natural'`. Selects photo filter applied on upload |
| status | text | no | Defaults to `'draft'`. One of `draft` \| `active` \| `archived`, enforced by `events_status_check`. Drives whether uploads/viewing are open, rather than computing state from timestamps |
| custom_page_key | text | yes | Selects a custom landing page variant, if used — confirm intended behavior before relying on this in app logic |
| settings | jsonb | no | Defaults to `{}`. See "settings shape" below |
| published_at | timestamptz | yes | Set when status moves to `active` |
| created_at | timestamptz | no | Defaults to `now()` |
| updated_at | timestamptz | no | Should be bumped on every update — enforce via trigger or app-layer write |

**settings shape** (informal — not DB-enforced, validate in app layer):
```json
{
  "moderation_enabled": false,
  "allow_downloads": true,
  "max_uploads_per_guest": null
}
```

**Constraints**
| Name | Rule |
|---|---|
| events_status_check | `status in ('draft', 'active', 'archived')` |
| events_slug_format_check | `slug ~ '^[a-z0-9]+(?:-[a-z0-9]+)*$'` |

## guests

| Column | Type | Nullable | Notes |
|---|---|---|---|
| id | uuid | no | Primary key |
| event_id | uuid | no | FK → events.id, `ON DELETE CASCADE` |
| display_name | text | yes | Optional name guest enters on first upload |
| session_token | text | no | Unique. Anonymous identity issued when a guest scans the QR code — no login required. Used to attribute uploads and enforce per-guest rate limits |
| created_at | timestamptz | no | Defaults to `now()` |

## photos

| Column | Type | Nullable | Notes |
|---|---|---|---|
| id | uuid | no | Primary key |
| event_id | uuid | no | FK → events.id, `ON DELETE CASCADE` |
| guest_id | uuid | yes | FK → guests.id, `ON DELETE SET NULL` — a photo survives even if the guest record is later removed |
| storage_key | text | no | Path/key in object storage (GCS), not the file itself |
| thumbnail_key | text | yes | Path/key for a generated thumbnail, if that pipeline exists |
| original_filename | text | yes | Original filename at upload time, useful for "download all" exports |
| file_size | bigint | yes | Bytes, useful for storage cost tracking and upload validation |
| content_type | text | yes | MIME type, useful for validating/rejecting non-image uploads |
| status | text | no | Defaults to `'approved'`. One of `pending` \| `approved` \| `rejected`, enforced by `photos_status_check`. Only meaningful when `events.settings.moderation_enabled = true`; otherwise treat as always `approved` |
| created_at | timestamptz | no | Defaults to `now()`. Gallery is sorted by this |

**Constraints**
| Name | Rule |
|---|---|
| photos_status_check | `status in ('pending', 'approved', 'rejected')` |

**Indexes**
| Index | Table | Columns | Purpose |
|---|---|---|---|
| idx_photos_event_created | photos | (event_id, created_at DESC) | Powers the paginated gallery query |
| idx_photos_guest | photos | (guest_id) | Powers per-guest photo lookups and rate-limit counts (`count(*) where guest_id = $1`) |

**Note on rate limiting:** the DB does not enforce `max_uploads_per_guest` directly — Postgres CHECK constraints can't reference other rows. The app layer counts a guest's existing photos via `idx_photos_guest` immediately before insert and rejects the upload if the limit (from `events.settings.max_uploads_per_guest`) is exceeded.

---

## Adding a new column or table

1. Write the migration first (source of truth).
2. Add the row(s) here in the same PR.
3. If it affects a query pattern, note it in `access-patterns.md` (or the relevant section of your docs).
4. If it was a non-obvious tradeoff, log it in `decision-log.md`.
