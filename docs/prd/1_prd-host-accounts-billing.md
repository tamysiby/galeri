# PRD: Host Accounts & Billing

**Owns:** host authentication, host account records, per-event payment/checkout, tier assignment at purchase time, mid-event upgrades.
**Does not own:** what each tier includes (→ `prd-tiering-entitlements.md`), the event creation form itself — template/frame/filter/names/slug (→ `prd-event-creation.md`), storage enforcement behavior (→ `prd-storage-retention-enforcement.md`), the dashboard shell that "Create an event" lives inside (→ `prd-host-dashboard.md`). This PRD assumes the dashboard is the sole authenticated entry point into event creation.

---

## Problem statement

There is currently no host identity in the system — `events.host_email` is a
free-text field with no authentication behind it, and no mechanism exists to
charge a host for creating an event. Every other host-facing feature (event
creation, dashboard, upgrades) assumes a host who is logged in and has paid
for a tier. Without this PRD, nothing else in the host flow can be built on
real foundations.

## User story

As a host, I want to create an account, pick a tier, and pay for my event
upfront, so that I have a secure way to come back and manage the event I've
paid for, and the system knows what I'm entitled to.

## Goals

- [ ] Host can create an account with email + password, or with Google OAuth
- [ ] Host can log in / log out and recover a forgotten password
- [ ] Host can create an event on the Basic (free) tier with no payment
      required — event creation itself is never blocked by payment
- [ ] Clicking "Create an event" presents a tier-selection screen (Free /
      Premium / Custom) as the first step, before any other event detail
      is entered
- [ ] Choosing Premium or Custom at that screen requires completed payment
      before the rest of the creation form is reachable
- [ ] Tier-gated templates/frames/filters shown (as disabled) later in the
      Event Creation flow prompt a second, feature-specific upgrade
      paywall when clicked
- [ ] A successful payment, at either paywall, unlocks the gated features
      in place without losing the host's in-progress form data
- [ ] Host can upgrade an existing event's tier at any time — during
      creation, before go-live, or while the event is live — via the same
      payment mechanism, paying only the price difference between tiers
- [ ] Host can view their own past/current events and payment history
- [ ] Checkout routes to Doku for Indonesian customers and Stripe for
      international customers
- [ ] Host can enter a referral code at checkout to receive a discount
- [ ] A draft event with no activity for 365 days is automatically
      deleted, with a warning notification sent a few months beforehand

## Non-goals (this iteration)

- Refund/cancellation workflow (flagged as open question, not built now)
- Multi-host / team accounts (one login = one host, no shared ownership yet
  — "give dashboard access to EO or trusted person" is delegated *dashboard*
  access, owned by `prd-host-dashboard.md`, not a second full account)
- Recurring/subscription billing (explicitly one-time-per-event)
- Support for currencies/providers beyond IDR-via-Doku and one
  international currency via Stripe
- Invoicing/tax handling beyond what the payment provider gives out of the
  box
- Time-limited trials of paid tiers (Basic being free is a permanent tier,
  not a trial)
- Downgrading a paid tier back to Basic

## User flow

1. Host lands on the marketing/landing page. There is no path into event
   creation from here directly — the CTA leads to sign up / log in only.
2. Host signs up or logs in.
   - Sign up: email + password, **or** "Continue with Google."
   - If signing up with email that already exists via Google (or vice
     versa), account is linked by email match rather than creating a
     duplicate host record — [needs confirmation, see Open Questions].
3. Host lands in the Host Dashboard (owned by `prd-host-dashboard.md`),
   which is the only place "Create an event" is reachable from — event
   creation is never accessible pre-authentication.
4. Clicking "Create an event" immediately creates an `events` row in
   `draft` status with `tier = basic` and `host_id` set, and lands the host
   on a **tier-selection screen — the first step of the Event Creation
   flow, before any other field is shown.** Options: Free, Premium, Custom
   (pricing/inclusions from `prd-tiering-entitlements.md`).
   - **Choosing Free:** no payment attempted. Host proceeds straight into
     the rest of the Event Creation form on Basic tier. This is the first
     of the two paywall encounters the host may see — the one they're
     expected to bypass.
   - **Choosing Premium or Custom:** proceeds to checkout (payment
     provider hosted flow) before any further form fields are reachable.
     - Checkout routes to **Doku** if the host is Indonesian, or **Stripe**
       for international hosts — [routing signal not yet decided, see
       Open Questions].
     - Host may optionally enter a **referral code** at checkout for a
       discount before completing payment.
     - **Payment fails/declined:** host is returned to the tier-selection
       screen with an error; the event remains on Basic tier; host can
       retry or fall back to Free.
     - **Host abandons checkout:** event remains on Basic tier in draft;
       host can resume later and will land back on tier selection.
     - **Payment succeeds:** `events.tier` is updated, a `payments` row is
       recorded, and host proceeds into the rest of the form with that
       tier's features unlocked from the start.
5. If the host chose Free at step 4 — the expected common path — while
   filling in the rest of the Event Creation form, tier-gated
   templates/frames/filters remain visible but disabled. Clicking one opens
   the **second paywall encounter**: same upgrade mechanism as step 4, but
   framed around the specific feature (e.g. "Upgrade to use this
   template") rather than a general tier comparison.
   - Host can dismiss and continue on Basic; in-progress form data is
     preserved.
   - Payment success/failure behavior is identical to step 4.
6. Host can log in later and see a list of their events (draft, active,
   past) and a receipt/history of any payments made against each.
7. **Later upgrade (post-creation, including mid-event):** from the host
   dashboard, host selects "Upgrade," picks a higher tier, completes
   payment for the **price difference** between their current tier and
   the new tier (not the new tier's full price). Referral codes may apply
   here too — [needs confirmation, see Open Questions]. Mechanically
   identical to step 5's paywall — same endpoint, just triggered from a
   different screen.
   - Storage cap recalculation and any resulting state change on the event
     page is handled by `prd-storage-retention-enforcement.md` — this PRD
     only guarantees `events.tier` is updated and the payment is recorded.
8. **Downgrade:** out of scope this iteration — tier changes are
   upgrade-only, and there's no path back to Basic once paid for.
9. **Draft event expiration:** a scheduled job checks for events with no
   activity for 365 days. At some point "a few months" before deletion —
   [exact lead time not yet set, see Open Questions] — a warning
   notification is sent to the host (delivery mechanism owned by
   `prd-notification-system.md`; this PRD owns the trigger/timing logic
   only). If the host doesn't return before the 365-day mark, the event
   and its data are deleted.

## Acceptance criteria

- **Given** a new visitor, **when** they sign up with email + password,
  **then** a `hosts` row is created with a securely hashed password and no
  event exists yet.
- **Given** a visitor signs up with Google, **when** the OAuth flow
  completes, **then** a `hosts` row is created with no password set, linked
  to the Google account id.
- **Given** a logged-in host, **when** they click "Create an event,"
  **then** an `events` row is created immediately with `tier = basic`, and
  they land on a tier-selection screen — no other creation-form field is
  visible yet.
- **Given** a host on the tier-selection screen, **when** they choose Free,
  **then** no payment is attempted and they proceed directly into the rest
  of the Event Creation form.
- **Given** a host on the tier-selection screen, **when** they choose
  Premium or Custom, **then** they cannot reach the rest of the creation
  form until payment succeeds or they fall back to Free.
- **Given** a host on Basic later clicks a tier-gated feature inside the
  creation form, **when** the second paywall is shown, **then** their
  in-progress form data is preserved regardless of whether they complete
  payment.
- **Given** a host completes payment at either paywall, **when** the
  payment provider confirms success, **then** `events.tier` is updated on
  the existing event row (no new `events` row is created) and exactly one
  `payments` row is created with status `succeeded`.
- **Given** a host's payment fails or is abandoned at either paywall,
  **when** they return to the form, **then** the event continues to exist
  unchanged on its previous tier — nothing about event creation is
  affected by a failed payment.
- **Given** a host with an active event, **when** they complete an upgrade
  payment from the dashboard, **then** `events.tier` reflects the new tier,
  the amount charged equals the price difference between the old and new
  tier (not the new tier's full price), and the payment is visible in
  their history alongside any prior payments for that event.
- **Given** a host at checkout, **when** their billing country is
  Indonesia, **then** payment is processed via Doku; **given** any other
  country, **then** payment is processed via Stripe.
- **Given** a host enters a valid referral code at checkout, **when** they
  complete payment, **then** the discount is applied and recorded against
  that payment.
- **Given** a draft event has had no activity for 365 days, **when** the
  expiration job runs, **then** the event and its associated data are
  deleted, and a warning notification was sent to the host in advance of
  that deletion.

## Data touched

New tables (not yet in the data dictionary — to be added):

- **`hosts`** — `id`, `email` (unique), `password_hash` (nullable),
  `google_id` (nullable), `created_at`. Replaces free-text
  `events.host_email` as the source of truth for identity.
- **`payments`** — `id`, `event_id` (FK, always references an existing
  event — there is no "initial" payment type, since events are created
  free and every payment is a tier change against an existing row),
  `host_id` (FK), `previous_tier`, `tier` (the tier being purchased —
  together with `previous_tier` these support price-difference
  calculation and auditing), `amount`, `currency`, `provider`
  (doku/stripe), `provider_transaction_id`, `referral_code_id` (nullable
  FK), `discount_amount` (nullable), `status`
  (pending/succeeded/failed), `created_at`.
- **`referral_codes`** — `id`, `code` (unique), `discount_type`
  (percentage/fixed — [not yet decided]), `discount_value`, `max_uses`
  (nullable for unlimited), `uses_count`, `expires_at` (nullable),
  `active`, `created_at`.

Changes to existing table:

- **`events`** — add `host_id` (FK to `hosts`, replacing reliance on
  `host_email` for ownership) and `tier` as a first-class column, defaulting
  to `basic` on creation (not buried in `settings` jsonb, since billing and
  entitlement logic read it directly). Expiration job needs a way to
  measure "no activity" — likely an existing/added `updated_at` timestamp
  — [needs confirmation, see Open Questions].

Full column types/constraints to be finalized in the data dictionary once
this PRD is approved — flagging here rather than restating.

## API surface

- `POST /auth/signup` — email/password
- `POST /auth/login`
- `POST /auth/google/callback`
- `POST /auth/password-reset/request`
- `POST /auth/password-reset/confirm`
- `POST /host/events` — creates a new event immediately on the Basic tier,
  no payment involved
- `POST /host/events/:id/upgrade-checkout` — starts a payment-provider
  checkout session (routed to Doku or Stripe) to move an existing event to
  a higher tier, charging the price difference; used both by the inline
  creation-flow paywall and the dashboard "Upgrade" action
- `POST /checkout/validate-referral` — validates a referral code and
  returns the discount to apply before payment is submitted
- `POST /checkout/webhook` — provider webhook (Doku and Stripe each need
  their own handler/signature verification); on success updates
  `events.tier` and writes the `payments` row for that `event_id`
- `GET /host/events` — list the logged-in host's events
- `GET /host/payments` — list the logged-in host's payment history

## Open questions

- **Provider routing signal:** how is "Indonesian customer" determined —
  an explicit country/billing-address selector at checkout, IP-based
  detection, or the host's account locale? Needs a real decision, not an
  assumption, since it determines which provider and currency a host is
  charged in.
- **International currency:** Stripe side needs a specific currency (USD
  assumed) — not yet confirmed.
- **Account linking:** if a host signs up with email/password and later
  attempts Google sign-in with the same email (or vice versa), do we
  auto-link by verified email, or block and ask them to use the original
  method? Security-relevant, needs a real decision, not an assumption.
- **Refunds/cancellations:** no workflow defined, and now spans two
  payment providers with potentially different refund mechanics. Does a
  host get a refund window before the event goes live? What happens to
  the event/photos if refunded?
- **Session/token expiry:** how long does a login session last; is
  "remember me" needed given hosts may only touch the app once every few
  months per event?
- **Account deletion / data retention for hosts:** not addressed — separate
  from the existing "photo retention" open question but related.
- **Referral code mechanics:** discount type (percentage vs. fixed
  amount), single-use vs. multi-use per code, expiration, whether they're
  redeemable on upgrades as well as initial paid-tier purchase, and how
  codes are generated/distributed for sale (sold to affiliates who resell
  them? given out with a tracked commission?) — none of this is decided
  yet.
- **Draft expiration lead time:** "a few months" prior notification isn't
  a specific number — needs an exact day count (e.g. 60 or 90 days before
  the 365-day deletion) to be implementable. Also unclear whether "no
  activity" is measured from creation date or last-edited date.
- **Free-tier abuse prevention:** since creating an event now costs nothing
  and requires no payment method, is there a risk of spam/abuse (e.g. one
  host mass-creating events)? Does email verification need to happen
  before the first free event can be created, or is that unnecessary
  friction for a passion project's expected scale?