# Membership fees as periods

Since v1.101.0 (spec `docs/superpowers/specs/2026-10-12-quote-associative-periodi-design.md`) every membership fee is a period with a start and an end date. An event ticket requires the user's periods to cover every day of the event.

Italian version: [README-QUOTE-ASSOCIATIVE.md](README-QUOTE-ASSOCIATIVE.md).

## Model

Table `membership_periods` (model `MembershipPeriod`, `app/models/user.py`):

| Column | Notes |
| --- | --- |
| `user_id` | the period belongs to the user, not to a profile version |
| `valid_from`, `valid_until` | local dates, both inclusive |
| `order_item_id` | order line that paid it (NULL for staff overrides) |
| `source` | `purchase`, `admin` (staff override), `legacy` (rebuilt from history) |
| `revoked_at` | staff revocation, expulsion/resignation or order cancellation |

`UserProfile.membership_paid` is a derived value, updated only by `sync_profile_membership`. It holds the start of the period covering today; otherwise the start of the latest already-started period; otherwise NULL.

Fallback for profiles without any period (non-migrated data, historical tests): `membership_paid` acts as a period with no start that ends at the computed expiry, i.e. the previous rule. The first real period (purchase, override, revocation) first turns that value into a `legacy` period (`ensure_legacy_period`). With at least one period, even a revoked one, the fallback is no longer used.

## Rules

All logic is in `app/services/membership_service.py`. Dates are local: `local_today()`, `event_range(event)`.

- `MEMBERSHIP_EXPIRY_MODE=calendar`: for each calendar year the event touches that is not covered, the fee for that year is added, valid from 1 Jan to 31 Dec. Years the event does not touch are not sold.
  - Event in July 2027, 2026 membership: 2027 fee.
  - Event 31/12/2029–2/1/2030 without membership: 2029 and 2030 fees.
- `MEMBERSHIP_EXPIRY_MODE=rolling`:
  - the chain starts on the first day, from today on, that is not covered: today if the user is not a member, otherwise the day after expiry (extension);
  - 365-day periods are added until the last one goes past the end of the event;
  - a gap between two periods is filled.
- Event already started: coverage counts from today to the end; past days are not sold.
- Labels (`period_label`): "Membership fee 2027" (calendar), "Membership fee from 12/10/2026 to 11/10/2027" (rolling). They become the order line and receipt description.

| Function | Use |
| --- | --- |
| `needed_periods(user, event)` | fees to buy for the event |
| `covers_event(user, event)` | purchases (cart, POS, transfer): coverage from today/start to the end |
| `member_for_event(user, event)` | event-related access (rooms, "members only" schedule, bot menu `valid_membership` condition on the active event): member today **or** event covered |
| `is_member_on(user, day)` | validity on a day; `UserProfile.is_membership_valid` = today |
| `coverage_bulk(user_ids)` | bulk preload for lists (users, export, dashboard, members registry, assemblies) |
| `member_on_filter(User.id)` | SQL condition "member today" for the users list and communications filters |

## Purchase and payment

- Cart (`shop.event_save_cart`, `shop.buy_membership_only`): `add_membership_cart_items` replaces the fee lines with one line per period, with `details = {label, valid_from, valid_until}`.
- Checkout: `portal_checkout.build_membership_order` creates the fee order (root, `event_id=None`) with one `OrderItem` per period; the total is the sum.
- POS (`pos_service`): the fee is still one checkbox; the sale creates the lines of `membership_periods_for_sale`. Without an event: the current year (calendar) or 365 days from today (rolling).
- Payment (`_finalize_successful_payment` → `grant_membership_for_order`): creates the periods, recomputing the dates at payment time, before issuing the receipt.
  - Rolling: the chain starts on the first uncovered day at the payment date (late bank transfers included).
  - Calendar: the chosen year is kept. If it is already covered by another period, no duplicate is created and `send_staff_alert` fires (manual refund).
  - Idempotent per `order_item_id`.
- Staff-forced checkout (`admin.user_cart_checkout`): same assignment, before the receipt. A fee child order paid together with its parent (unified flow or POS) gets its periods in the children loop of `_finalize_successful_payment`.
- Recompute at payment (`process_payment`): if the cart has fee lines, they are recomputed before creating the orders; if the dates change (fee paid elsewhere) the user goes back to the summary, and a cart left empty returns to the event page.
- Lines treated as fees: `item_type='membership'`, or the "Quota Associativa"/"Membership" description only for historical lines without `item_type`. Event-less orders that are not fees (staff-checkout donations) do not create periods.
- Receipt label: the checkout label is kept, in the buyer's language, when the dates do not change.
- Cancellation (`cancel_order_cascade`): `revoke_membership_for_order` revokes periods only for orders cancelled for good; a request awaiting staff (`pending_cancellation`) leaves the membership untouched.
- Cascade after cancelling a fee: other fees are never cancelled (`is_membership_order`). Other active orders are cancelled only if the remaining fees (`coverage_without_orders`) no longer cover them: an order for an event not yet over if the event is left uncovered, an event-less order if the user is no longer a member today. Pure donations always stay. Before, cancelling any fee cancelled all the other orders, other fees included.

### Purchases after the ticket (since v1.149.0)

Anything paid for an event needs the membership covering the event period, even for users who already have the ticket. The membership works like a yearly subscription: only the periods missing between the event dates are asked for (`needed_periods`). Tickets have no days of their own, so the event period always applies.

- Single check: `renewal_needed_message(user, event)` in `membership_service`, None when `covers_event`, otherwise the message listing the missing fees.
- Entry points (user, not staff or POS):
  - `shop.event_save_cart`: new accessories (`_has_real_accessory_selection`), before any change. Removing or reducing options and gadgets stays allowed, since it gives credit.
  - `request_tier_change`: upgrades with a positive settlement only.
  - `process_payment`, accessory cart branch: last line of defence for carts built earlier.
  - `user_rooms.buy_room_start` and `buy_room_confirm`: room bought after the ticket. The second keeps the cart, so the user can pick up after renewing.
  - `api_add_paid_fursuit_badge`: JSON 403 with `membership_needed: true`, before the badge is created.
  - `create_date_change_request` (extensions with a settlement only) and `create_type_change_request` (increases only): they apply to the site and the bot.
- Event page: a paid ticket holder who is not covered sees a notice with the "Rinnova la quota associativa" button (`shop.buy_membership_only` with `return_to=event`, which returns to the event page instead of transfers when the event is over or the membership is already valid).

## Staff

- Force (`admin.user_force_membership`): `grant_admin_period(user, year)`, an `admin` period from 1 Jan; for seniority it counts as paid on 1 Jan of that year (or today, if the year is in the future).
- Revoke, expulsion and resignation: `revoke_current_and_future(user)`, revoking the periods that end today or later.
- Membership tab: today's status, current period dates and the list of all periods (source, order, revocation).

## Assemblies and members registry

- Seniority (`continuous_membership_since`, statute art. 7, 3 months): starts on the **payment day** (period `created_at`), or on the fee start if the fee is for a future period. A calendar fee is valid from 1 Jan for tickets and rooms, but someone who pays in November is a member since November; a 2027 fee paid in October 2026 counts from 2027. An exit (expulsion/resignation) cuts on the period creation date; the 30-day tolerance between periods still applies.
- Electorate: a period must cover the first-call date.
- Members registry: status `attivo` when a period covers today.

## Data migration

`upgrade-db.py` calls `backfill_membership_periods()` after the upgrade. It is idempotent: users who already have a period are skipped.

- Paid fee orders: a `legacy` period with `order_item_id` and `created_at` equal to the payment.
- Uncovered `membership_paid`: an `admin` period.
- Revoked memberships (`membership_paid` NULL with orders): current/future periods revoked.

The summary is written to the log (`🪪 Quote a periodi: {...}`).

Compare the number of members valid today before and after the deploy: in calendar mode, with no orders for the following year, the two numbers match.
