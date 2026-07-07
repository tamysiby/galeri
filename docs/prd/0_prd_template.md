# PRD template

Copy this file per feature area (e.g. `prd-host-setup.md`, `prd-guest-upload.md`, `prd-gallery.md`). Keep each one short — if it's growing past a page or two, it's probably two features.

---

## [Feature name]

**Status:** Draft | In progress | Shipped
**Owner:** [you]
**Last updated:** YYYY-MM-DD

### Problem statement
What's broken or missing without this? One or two sentences. Write it as the problem, not the solution — "guests have no easy way to share photos with each other during an event," not "we need an upload button."

### User story
As a [host / guest], I want to [action], so that [outcome].

You'll likely have more than one story per feature — list them all:
- As a guest, I want to upload a photo from my phone without creating an account, so that sharing is frictionless.
- As a guest, I want to see other guests' photos in real time, so that the gallery feels alive during the event.

### Goals
What this feature must do. Be specific and testable, not aspirational.
- [ ]
- [ ]

### Non-goals
Explicitly out of scope for this iteration — this is the section people skip and later regret. Write down what you're deliberately *not* building, so future-you (or scope creep) doesn't sneak it back in mid-build.
-
-

### User flow
Step-by-step path through the feature. Numbered list is fine; a diagram is better for anything with branches.
1.
2.
3.

Call out edge cases explicitly: what happens if the event is archived? If the upload fails? If two guests have the same display name?

### Acceptance criteria
The concrete, checkable definition of "done." Write these as statements you could literally test.
- [ ] Given [condition], when [action], then [result].
- [ ]

### Data touched
Which tables/columns does this feature read or write? (Cross-reference your data dictionary — don't restate it, just point to what's relevant.)
-

### API surface
Endpoints this feature needs, at a high level (full contract goes in your OpenAPI spec, not here).
- `POST /events/:slug/photos` —
- `GET /events/:slug/photos` —

### Open questions
Anything you haven't decided yet. It's fine to ship a PRD with unresolved items — better to see them written down than discover them mid-build.
-
-

---

## Worked example: Guest upload flow

**Status:** Draft
**Owner:** you
**Last updated:** 2026-07-02

### Problem statement
Guests at an event have no easy way to contribute photos to a shared gallery without installing an app or creating an account.

### User story
- As a guest, I want to scan a QR code and immediately be able to upload a photo, so that there's zero friction between "I took a nice photo" and "everyone can see it."
- As a guest, I want to see my own upload confirmed, so that I trust it actually worked.

### Goals
- [ ] Guest can scan a QR code and land directly on the event's upload page, no login.
- [ ] Guest can upload one or more photos from their camera roll or camera.
- [ ] Guest receives visible confirmation the upload succeeded.
- [ ] Upload respects `events.settings.max_uploads_per_guest` if set.
- [ ] Upload is rejected with a clear message if `events.status != 'active'`.

### Non-goals
- Guest accounts / persistent login across events (session token is enough for now).
- Editing or deleting uploads after submission (v2).
- In-app photo filters or cropping before upload (v2).

### User flow
1. Guest scans QR code → lands on `/e/:slug`.
2. App checks `events.status`. If not `active`, show a "not live yet / event ended" message and stop.
3. App checks for an existing `session_token` (cookie/localStorage). If none, create a `guests` row and issue one.
4. Guest selects photo(s) from camera roll or takes a new photo.
5. App checks guest's current upload count against `max_uploads_per_guest` before submitting. If over limit, show a message and stop.
6. Client uploads file directly to Cloud Storage (or via signed URL), then calls API to create the `photos` row with `storage_key`.
7. On success, show confirmation and add the photo to the guest's local view of the gallery immediately (optimistic update).
8. On failure (network drop, storage error), show a retry option — do not silently lose the photo.

### Acceptance criteria
- [ ] Given an `active` event, when a guest submits a valid image under the size limit, then a `photos` row is created with `status = 'approved'` (or `'pending'` if moderation is enabled).
- [ ] Given a `draft` or `archived` event, when a guest visits the link, then they see a clear non-upload state, not an error page.
- [ ] Given a guest at their upload limit, when they attempt another upload, then it's blocked client-side with a clear message (server also enforces it — never trust the client alone).
- [ ] Given an upload that fails mid-transfer, when the guest retries, then no duplicate `photos` row is created for the same file.

### Data touched
- `events.status`, `events.settings.max_uploads_per_guest` (read)
- `guests` (read/write — create on first visit)
- `photos` (write — one row per successful upload)

### API surface
- `GET /events/:slug` — returns event status + settings, used to gate the upload UI
- `POST /events/:slug/guests` — creates a guest session if none exists
- `POST /events/:slug/photos` — creates a photo record after file is uploaded to storage

### Open questions
- Direct-to-storage upload with a signed URL, or proxy the file through Cloud Run? (Affects file size limits and Cloud Run request timeout exposure.)
- Where does HEIC→JPEG conversion happen — client, or server-side on receipt?
- Does the guest see their own `pending` (unmoderated) photo, or does it appear to vanish until approved?