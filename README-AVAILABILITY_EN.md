# Availability, holds and waiting list

Occupancy rule for tickets, options, gadgets, rooms and event capacity (v1.71.0). For rooms see also [`README-ROOMS_EN.md`](README-ROOMS_EN.md). For gadgets (warehouse stock) see [`README-GADGET_EN.md`](README-GADGET_EN.md).

## Occupancy rule

An order occupies availability only if:

- it is `paid`, or
- `status IN ('pending_payment', 'pending_membership')` **and** `hold_until > now` (active hold).

No other unpaid order occupies anything: `pending_approval`, `waiting_list`, abandoned Stripe/PayPal orders, expired holds. `pending_membership` with an active hold occupies because it belongs to the membership payment tree: it matters mainly in the `unified` flow, where the event child stays `pending_membership` while the membership root is being paid and the hold is taken on the whole tree (root + `get_payable_descendants`). For rooms `pending_cancellation` stays included as before.

Implementation (`app/services/inventory_service.py`):

- `occupying_order_filter(now=None)`: single SQL predicate, used by event capacity, tickets (`get_tickets_availability_bulk`, `get_tickets_sold_count_bulk`), options, gadgets, POS catalogue, `recount_event_room_availability` and the remainder in "Sales trend".
- `order_holds_inventory(order, now=None)`: same condition in Python for a single order.
- `place_order_hold(orders, until)` (`app/services/order_hold_service.py`): sets/extends the hold on the order and its tree children (same expiry); never shortens a longer hold.

`Order` columns: `hold_until` (ex `room_locked_until`), `approved_at`, `waitlist_promoted_at`. `created_at` is no longer overwritten on promotion.

## Holds per case

| Case | Hold | Starts |
|------|------|--------|
| Bonifico | `TIMEOUT_WIRE` calendar days | On order creation (`process_payment`): right after the creation commit, with the row lock re-taken and a re-check (`_hold_new_wire_order`), before the payment-instructions email; not in the same transaction. From `choose_payment_method` it goes through `pay_order_retry` |
| Stripe / PayPal | `PAYMENT_HOLD_MINUTES` minutes | On "Pay now" (`pay_order_retry`, including the first redirect after checkout) |
| Promoted from waiting list | `WAITING_LIST_HOLD_HOURS` hours | On promotion; room children included |
| Pending POS sale | Sale expiry (31 minutes) | When the sale is created |
| Free / credit-covered order | `PAYMENT_HOLD_MINUTES` minutes | Before the creation commit, inside the transaction holding the row locks; finalization follows immediately. Internal rooms excluded: lock (counters + `hold_until`) via `try_lock_order_rooms` before finalization, also for the after-the-fact room (`buy_room_confirm`) |
| `pending_approval` | None | - |

If a promoted user then goes to "Pay now", the hold is not shortened. A promoted order choosing Bonifico keeps the promotion hold (`WAITING_LIST_HOLD_HOURS`): no extension to `created_at + TIMEOUT_WIRE`.

## Anti-overselling locks and occupancy reads (v1.135.0)

The row lock on the items (`lock_inventory_items` / `lock_inventory_keys`, `order_hold_service.py`) serializes checkouts on the same tier, option, gadget or event capacity. Occupancy, however, is an aggregate over order lines read with plain reads: under REPEATABLE READ it is up to date only if the transaction started **after** the lock (InnoDB fixes the snapshot at the first plain read, not at the `SELECT ... FOR UPDATE`). From 02/10/2026 to 23/10/2026 the snapshot was taken when `current_user` was loaded, before waiting: two different users could both get the last seat. In addition `Cart.clear()` committed inside `process_payment`, releasing the locks before the free order's hold.

- Keys: `inventory_lock_keys(items)` → (events with `max_participants > 0`, tiers, options, gadgets), sorted ids; computed before the renewal.
- Renewal: `lock_user_in_new_transaction(user_id, inventory_keys=...)` (`credit_service`): rollback, user lock, then the inventory locks as the first statements; every later read sees other checkouts' commits. If the cart changes between reading the keys and the lock, the cart token no longer matches and the user goes back to the summary.
- Entry points: `process_payment` (cart items), `_hold_new_wire_order` (after the wire-transfer creation commit), `pay_order_retry` (always, tree items), POS (`_lock_and_check_availability`, customer + items).
- `Cart.clear(commit=False)` in checkout and `buy_room_confirm`: order, empty cart and hold in the same transaction that holds the locks.
- Global lock order: user → event (capacity) → tier → options → gadgets → root order → children → room pool/type. Waiting-list promotion uses the same order (event, all tiers, order, rooms) after a commit; cron and staff cancellations take no inventory locks. Several room counters in the same transaction (room type change): `lock_type_change_counters` reads them with `FOR UPDATE` in a fixed order, pools by ascending id then types by ascending id, before changing any of them.
- Rooms: availability is the counter on the locked row (`EventRoomAvailability` / `EventRoomPoolAvailability` with `FOR UPDATE` and `populate_existing`), so it is already up to date regardless of the snapshot.
- PayPal webhook and return with the hold expired before capture (`relock_for_expired_hold`, `order_hold_service`): commit (releases the order lock), renewal with user and tree items, order locked again with `populate_existing` and status re-checked, then `ensure_payment_hold`. Same lock order as `pay_order_retry`.
- `pay_order_retry`, after the renewal: lock on the order to pay and re-check of `status == 'pending_payment'` (a webhook may have paid it while waiting: no gateway session); if the tree changed (different keys) it restarts with a redirect. The "ALLARME SICUREZZA EXPLOIT" alert is sent after the rollback, without locks.
- Deadlock (1213) and lock wait timeout (1205) in `pay_order_retry` and `choose_payment_method`: rollback, warning "Operazione concorrente sullo stesso ordine, riprova tra qualche secondo." and back to the order detail, no 500 (`credit_service.is_lock_conflict`, same rule as staff confirmations). Conflict after an intermediate commit of the finalizer ("CREDIT-OFFSET"): staff alert and the "payment recorded but finalization not completed" warning.
- POS: the sale rules (`_check_rules`: ticket already owned, membership, upgrade available) are evaluated again after the renewal with customer and items locked.
- Still without inventory locks: staff approval (`order_fits_availability`, which only decides `pending_payment` without hold vs `waiting_list`: the seat is taken at payment).

## Tier-change and room-type-change adjustment orders (v1.135.0)

The adjustment order of an upgrade (`order_kind='ticket_tier_change'`, `tier_change_fee` line) and of a room type change (`order_kind='room_type_change'`, `room` line) occupies the destination under the occupancy rule: only with an active hold (or paid). The source (current ticket or room) stays occupied until the adjustment is paid: during the hold both are occupied. Before, the destination was never counted: two users could both move to the last seat, and an adjustment covered by credit was applied without any check.

Ticket tier:

- `_occupied_qty_by_ticket` (same SQL statement, `UNION ALL`) counts +1 on the destination tier (`OrderModificationRequest.to_ticket_id`) for each `pending_payment` request whose adjustment order occupies (`occupying_order_filter`: active hold, or paid with the change not yet applied). Once applied (`_apply_tier_change`) the request is `executed` and the ticket itself is on the destination: counted once, source released in the same commit. Applies to availability, the "sold" column of the tickets tab and tier-change previews.
- Event capacity unchanged (the change happens within the same event).
- `inventory_lock_keys`: for `tier_change_fee` lines it locks the destination tier (and the event, if it has a capacity).
- `find_unavailable_items`: with an active hold the adjustment is already counted (`remaining < 0` = "even counting me it overflows"); without a hold its seat is subtracted.

Room type (internal rooms; availability is the counter):

- `type_change_destination(order)` (`inventory_service`): when taken, the hold occupies the "new side" of the counter move, i.e. new type counter +1 and, if the new type is in a pool other than the old one's, pool +1. Old and new type in the same pool: no hold (the shared total does not change at payment).
- The incremented rows are recorded on the request (`RoomTypeChangeRequest.hold_counter_key`: `room:<id>`, plus `;pool:<id>` if the pool was incremented too, `none` for the same pool). `type_change_reserved_rows(order)` returns them for the hold in progress (expired too); release and payment use them and do not recompute type and pool from the current state, which may have changed meanwhile (room type, pools of the room types, `booking_mode`). Rows without a value (holds taken before the column): computed from the current state as before.
- `try_lock_order_rooms` increments and records, `unlock_order_rooms` / `release_order_rooms` / `release_type_change_reservation` decrement the recorded rows and clear `hold_until` and `hold_counter_key` (same invariant as rooms: `hold_until` set ⇔ counters incremented). Also released in `cancel_type_change_request` and `cancel_pending_room_change_requests`.
- Expired hold: the cron cancels the adjustment and its request (see below). Until then it stays counted.
- Payment: `_finalize_successful_payment` reads the held rows before clearing `hold_until`; `_apply_type_change` releases those rows and then `swap_room_type_availability` moves old → new from the current state, all in one commit. With an unchanged state: same result as before (old −1, new counted once).
- `find_unavailable_items`: with a hold taken (expired too, counters still incremented) the check uses the residual not floored at zero (`room_type_remaining_raw`); without a hold or in the same pool, residual − 1 as before. Sold out → "unavailable items" flow, as before. As a result `tree_needs_overbooking_confirm` no longer asks for "Confirm anyway" on a room-type-change wire transfer with an expired hold when the new type is full only because of its own hold.
- `recount_event_room_availability`: first releases expired holds (room-type-change adjustments cancelled as by the cron; pending `room_stay` rooms have their hold cleared, order locked and re-checked), then counts with the invariant (`hold_until` set) and realigns `hold_counter_key` of the counted holds.
- Data migration `d5f9b3c7e1a4`: adjustments already pending with `hold_until` set at deploy time are counted on the new type (the previous code did not increment). Migration `e8b2d4f6a1c3`: `hold_counter_key` column, filled for holds already taken with the same filter.

### Expired room-type-change hold

Maintainer decision (23/10/2026): a `room_type_change` adjustment whose hold was taken and has expired (`hold_until` in the past) is cancelled by the cron, Task 5, before the general pass (`cancel_expired_type_change_holds`, `order_cancellation_service`). Each order in its own transaction: row lock and re-check of status and expiry, `cancel_order_cascade` (hold released on the recorded rows, request `cancelled`, applied credit returned), then the user notice (email, in-app notification, Telegram) with a dedicated wording: room type change request cancelled because the payment was not completed within the reservation time, current room unchanged, any credit used available again (`send_order_cancelled_user_email(..., detail_text=...)`; the notices of other cancellations do not change). The user keeps the original room. Stored reason: "Annullato automaticamente: riserva del cambio tipo camera scaduta senza pagamento."

- Stripe/PayPal: the hold lasts `PAYMENT_HOLD_MINUTES` from "Pay now"; an abandoned payment no longer keeps the new type until `TIMEOUT_STRIPE/PAYPAL`. Cancellation starts only 15 minutes after the hold expiry (`TYPE_CHANGE_HOLD_GATEWAY_GRACE`, `type_change_hold_cancel_deadline`): the Stripe session expires with the hold, and the webhook of a payment completed at the last second can arrive later. Within the margin the hold stays counted and a new "Pay now" takes it again.
- Wire transfer: the hold expires at `created_at + TIMEOUT_WIRE` (`wire_hold_until`), i.e. at the method timeout: same moment as before, no margin.
- Adjustment without a hold ("Pay now" never pressed): it does not occupy, the method's `TIMEOUT_*` applies as for other orders.
- An order cancelled here is no longer `pending_payment`: the general Task 5 pass does not see it again (no double cancellation or notice). POS sales excluded (Task 5b).
- The same cancellation, with the same margin, runs from the event room recount.
- GDPR: anonymization is blocked by unfinalized orders or pending room type changes, so it never meets holds to release.

Entry points (renewal with user + tree items, then hold with re-check):

| Point | Behaviour |
|-------|-----------|
| `pay_order_retry` (Stripe/PayPal/wire) | Keys include the destination; `place_order_hold` holds it |
| `choose_payment_method`, branch covered by credit (legacy pre-booked credit too) | Renewal always on POST; `place_order_hold` before consuming credit; sold out → "unavailable items", no credit consumed |
| `process_payment`, accessories attached to a pending adjustment, covered | Cart keys + adjustment destination; hold with `place_order_hold`; sold out → "unavailable items" (orders created, cart emptied) |
| Wire transfer (`_hold_new_wire_order`) | Keys include the destination |
| PayPal webhook / return with expired hold | `relock_for_expired_hold` |
| POS, upgrade | Destination tier locked in the renewal, rules re-evaluated after; request, adjustment and sale hold (`POS_STALE_MINUTES`) in the single commit of the sale (`request_tier_change` / `_advance_tier_change_request` without internal commits in `pos_mode`): the renewal locks stay until that commit |
| Staff confirmation of a wire transfer with expired hold | `tree_needs_overbooking_confirm` also considers the `tier_change_fee` and `room` lines of adjustments: with the destination sold out "Confirm anyway" is required |

Creating the request and staff approval of the upgrade do not occupy (the adjustment starts `pending_payment` without a hold, like an order before "Pay now"); the `get_available_tier_targets` / `_room_type_qty_available` check does see other users' holds.

### Tier downgrade and room type reduction

They are applied without an adjustment order, when staff accept them (if the event requires it) or at request time (if applied immediately). The destination is locked at that moment:

- Tier: `request_tier_change` (downgrade without staff queue, staff direct action too) and `staff_decide_order_modification_request` (acceptance of a downgrade) open a new transaction with the ticket holder and the destination tier locked (`lock_user_in_new_transaction(owner_id, inventory_keys=...)`) before validation; request and change are saved in the `_apply_tier_change` commit, with the locks still held. A concurrent checkout on the tier's last seat waits and finds the tier sold out. Tier sold out: existing messages ("Il tier selezionato non è disponibile." to the user, "Il tier richiesto non è più selezionabile…" to staff), request unchanged.
- Room type: reduction or zero difference, requested by the user or accepted by staff (`_advance_type_change_request(..., check_destination=True)`): after the changes (flush) the old and new type counters are read with `FOR UPDATE` (`type_change_destination_available`) and, with the new type full, everything is rolled back with the existing message "Il tipo di camera richiesto non ha più posti disponibili." (user: no request created; staff: warning on the decision page, request still pending). Changes, reduction credit and counter move in one commit.
- The admin's direct room type change (`admin_execute_type_change`) remains a deliberate overbooking: no re-check.

## "Unavailable items" confirmation with zero due (v1.135.0)

`payment_confirm_unavailable_removal`: once the sold-out lines are removed, if the remaining tree owes nothing (credit/discount), before the "FREE-ORDER" finalization (`_close_covered_tree`): renewal with user and remaining tree items, order locked again and re-checked, credit revalidated, then `place_order_hold` (items and rooms). Items sold out in the meantime → "unavailable items" again; room sold out → cancellation as before. Before, only rooms were re-locked: a ticket taken by someone else while the user was reading the page was sold twice.

Upgrade tier sold out with accessories attached: the emptied adjustment is cancelled and the accessories go back under the ticket. If they owe nothing (covered by credit) they are closed at once through the same path and the user lands on the paid order detail, with the notice "…the chosen accessories were already covered by your remaining credit and have been confirmed." Before, the redirect to their "Pay now" fell into the "ALLARME SICUREZZA EXPLOIT" branch (false staff alert, error for the user, accessories cancelled by the cron). With an amount still due: the accessories' "Pay now" as before.

## "Pay now" and re-check

`pay_order_retry` is the only entry point to the gateway:

1. `place_order_hold(tree, expiry)` on root + payable children: takes the row lock on the items, locks internal rooms (`try_lock_order_rooms(..., commit=False)`, no intermediate commits), writes the hold (expiry: `now + PAYMENT_HOLD_MINUTES`; non-promoted Bonifico: `created_at + TIMEOUT_WIRE`);
2. availability re-check **counting the hold just placed** (`find_unavailable_items`: `remaining < 0` = "even counting me, it overflows"); if something is missing the hold is restored and the `payment_unavailable_items` flow follows; sold-out room: cancellation;
3. Stripe session / PayPal order creation; if the gateway does not start, `release_order_hold` restores the previous holds.

### Stripe

The Checkout session is created with `expires_at = hold_until` (minimum 30 minutes, Stripe constraint). A completed payment therefore always happened under an active hold. A late webhook or redirect for a session paid before expiry finalizes normally: no re-check at finalization. Cancelling from the Stripe form (`payment_stripe_cancel`) does **not** release the hold: it expires with the session.

### PayPal

Before capture, if `order_holds_inventory(order)` is False, availability is re-checked under lock. If something is missing the capture does not run, the user is sent to `payment_unavailable_items` and is not charged (sold-out room: cancellation as in `pay_order_retry`). If available the hold is renewed and the capture proceeds. The re-check runs both in the browser return (`payment_paypal_return`) and in the `CHECKOUT.ORDER.APPROVED` webhook.

Cancelling from the PayPal form (`payment_paypal_cancel`), a return with a failed payment and the `PAYMENT.CAPTURE.DENIED` webhook do **not** release the hold (as for Stripe): unlocking the rooms broke trees promoted from the waiting list (room child without hold, cancelled alone by the cron) and Bonifico holds. The hold expires on its own; a later capture after expiry re-checks availability.

`_finalize_successful_payment` clears `hold_until` (a `paid` order occupies by status).

## Staff approval and waiting list

- Events with `requires_approval`: the order always goes to `pending_approval`, even when the event is full. Events without approval keep "full → `waiting_list`" (`SOLD_OUT_BEHAVIOR = 2`).
- Approval (`approve_membership` and the other points moving `pending_approval` → `pending_payment`): `approved_at = now`; `pending_approval` children follow the parent. With room available: `pending_payment` without hold + `membership_approved` notification. On a full event: `waiting_list` + `membership_approved_waitlist` notification (in-app only). With room available but orders already in `waiting_list` for the event: the approved order goes to `waiting_list` (queued by `approved_at`) and `promote_waiting_list` is called; promoted orders receive `notify_waiting_list_promoted`, the approved order receives `membership_approved` if promoted, otherwise `membership_approved_waitlist`.
- Queue: `ORDER BY COALESCE(approved_at, created_at), id` (approval date for events with approval, arrival order otherwise).
- `promote_waiting_list(event_id)` (`order_hold_service.py`): promotes in queue order while seats remain, checking only the ticket lines (tier + event capacity); each order in its own transaction with row locks on `Event` and `EventTicket`, availability recomputed under lock. The promoted order gets: `pending_payment`, `waitlist_promoted_at = now`, a `WAITING_LIST_HOLD_HOURS` hold on the order and room children (via `place_order_hold`), admin note, `notify_waiting_list_promoted`. The hold counts immediately, so the next promotion sees it. Event with `max_participants` and no remaining seats: immediate exit, before scanning the queue (also on every iteration).
- Called by `cancel_order_cascade`, by the cron (Task 5c) and by approval with a non-empty queue. `cancel_order_cascade` calls it only for orders with a ticket (`Order.has_event_ticket`, v1.83.0): cancelling a historical donation (`standard` with an event, no ticket line), a tier adjustment or an accessories-only order promotes nobody.

### Cron (`run_super_cron`)

- Task 5: cancels expired orders. First the room-type-change adjustments with an expired hold (`cancel_expired_type_change_holds`, v1.135.0). For orders with `waitlist_promoted_at` the deadline is `hold_until` (reason "Waiting-list hold expired"); Bonifico `created_at + TIMEOUT_WIRE`; Stripe/PayPal `created_at + TIMEOUT_STRIPE/PAYPAL` (cleanup only, they no longer block anything).
- Task 5c: for each future event with `waiting_list` orders, `promote_waiting_list`. Covers seats freed by expired holds that do not go through `cancel_order_cascade`.
- Reminders: for promoted orders they start from `waitlist_promoted_at`; a single reminder within 6 hours of the hold end, with dedicated wording (hold expiry instead of days).

## Staff: confirm payment

Overbooking guard `tree_needs_overbooking_confirm(order)` (`order_hold_service.py`) on the tree that `_finalize_successful_payment` marks paid (root + `get_payable_descendants`): true if at least one node has no active hold and, counting it, a ticket line exceeds tier or capacity, or the destination of a tier/room-type change adjustment is sold out (v1.135.0). Checking the root alone is not enough: in the `unified` flow the root is the membership order, without tickets.

- `confirm_payment` (order detail): with the guard active, explicit confirmation "Confirm anyway" (`confirm_overbooking=1`: conscious overbooking) is required; the checkbox is shown only in that case.
- `finance.approve_payment` ("Confirm wire transfer" in the wire queue and dashboard): with the guard active it does not finalize, shows the warning and redirects to the order detail, where the checkbox is (row lock released with a commit).

The panel shows a "hold expired" warning. The order detail shows `approved_at`, `waitlist_promoted_at`, `hold_until`.

## Settings

| Key | Default | Constraints | Meaning |
|-----|---------|-------------|---------|
| `PAYMENT_HOLD_MINUTES` | 30 | 30..1440 | Hold minutes on "Pay now" (Stripe/PayPal); 1440 = Stripe limit |
| `WAITING_LIST_HOLD_HOURS` | 24 | >= 1 | Hold hours for the promoted order |
| `TIMEOUT_WIRE` | 7 | - | Days of hold and timeout for Bonifico |
| `TIMEOUT_STRIPE` / `TIMEOUT_PAYPAL` | 3 | - | Reminders and abandoned-order cleanup only |

Seeded in `init-setup.py:seed_settings` (reused by `upgrade-db.py`); validated in `admin/settings.py`. `ROOM_LOCK_TIMEOUT` is removed from `config.py` and `.env.example` (harmless if left in `.env`).

## Concurrency

| Case | Behaviour |
|------|-----------|
| Two "Pay now" on the last seat (also by different users) | The row lock, taken in the transaction renewal, serializes: one gets the hold, the other "items unavailable" (v1.135.0; before, both) |
| Two checkouts by different users on the last seat | The second waits for the lock and sees the first one's order: sold-out message (or waiting list with `SOLD_OUT_BEHAVIOR = 2`) |
| Stripe hold expires while the user is on the form | The session expires with it: Stripe rejects; the user returns to "Pay now" and availability is re-checked |
| Stripe webhook late after `hold_until` | Finalizes (payment happened within the session) |
| PayPal approved after hold expiry | Re-check before capture; no charge if sold out |
| Task 5c and a cancellation promote together | Row lock on `Event`/`EventTicket` and recomputation under lock |
| Bonifico confirmed by staff after expiry | "Hold expired" warning; if sold out, explicit confirmation required (order detail; "Confirm wire transfer" redirects there) |

## Migration `f1b4c8e2a6d0`

1. Adds `hold_until`, `approved_at`, `waitlist_promoted_at`.
2. Copies `room_locked_until` into `hold_until`.
3. Bonifico `pending_payment` orders already in progress: `hold_until = created_at + TIMEOUT_WIRE` days (read from `app_settings`, default 7), except orders with an internal room that was never locked (counters not incremented).
4. Descendants of the Bonifico orders held in step 3 (`status IN ('pending_payment', 'pending_membership')`: `unified` event child with NULL `payment_method`, `room_stay` rooms, adjustments): same `hold_until` as the root, with the same exclusion of never-locked internal rooms. Descendants are found by `order_path` prefix, so at any depth (root → children → grandchildren) with a single multi-table `UPDATE` (self-join, MySQL/MariaDB compatible).
5. Drops `room_locked_until`.

Stripe/PayPal orders already pending at deploy stop occupying (intended).

## Deploy

`python upgrade-db.py` (migration + seed of the two settings), then recreate `connet_web` **and** `connet_worker` (the cron runs in the worker).

v1.135.0: data migration `d5f9b3c7e1a4` (room-type-change holds already taken) and migration `e8b2d4f6a1c3` (`room_type_change_requests.hold_counter_key` column, filled for the same holds), applied by `upgrade-db.py` before restarting the containers. Before deploying, read-only: `SELECT COUNT(*) FROM orders WHERE order_kind='room_type_change' AND status IN ('pending_payment','pending_membership') AND hold_until IS NOT NULL` to know how many adjustments they align. On the first cron run after the deploy, room-type-change adjustments whose hold has already expired are cancelled (with a user notice).
