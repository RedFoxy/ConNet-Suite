# Refund tracking: technical documentation

*[Leggi in italiano](README-RIMBORSI.md)*

## Table of Contents

1. [What it is and why](#what-it-is-and-why)
2. [RefundRecord vs CreditLedgerEntry/RefundLock - two distinct systems](#refundrecord-vs-creditledgerentryrefundlock---two-distinct-systems)
3. [Full flow - Orders (tickets/gadgets/memberships)](#full-flow---orders-ticketsgadgetsmemberships)
4. [Full flow - Rooms (date/type change)](#full-flow---rooms-datetype-change)
5. [Deferred fee: what is actually paid out to the customer](#deferred-fee-what-is-actually-paid-out-to-the-customer)
6. [Historical report](#historical-report)
7. [Refunds tab in the user detail](#refunds-tab-in-the-user-detail-v11273)
8. [What it does NOT do](#what-it-does-not-do)
9. [Database models involved](#database-models-involved)

---

## What it is and why

Before this feature, staff would cancel a paid order (or reduce a room booking with a negative balance adjustment) and the system only recorded that the order or request had been cancelled. No field said whether and how the money had gone back to the customer (manual bank transfer, cash, gateway chargeback). The only precedent was two fields (`refund_confirmed_at`/`refund_note`), used only for rooms.

The first version (Phase 7) used a per-event ledger, `RefundRecord`, with one row per cancelled order or room request. A later cutover (Task 5) replaced it with a single-balance credit ledger per user (`CreditLedgerEntry`). Every event that generates or consumes residual credit (order cancellation, room reduction, consumption on a new order, cash/wire/PayPal refund) is an append-only row in this table, and a user's balance is the sum of their rows. The "Refunds to process" queue and the historical report work on this aggregated balance and no longer on individual orders.

There is no automatic integration with Stripe/PayPal to charge back a payment, and there never was. The actual refund is always a manual action outside the system (bank transfer to the customer's IBAN, cash, a chargeback done by hand from the Stripe/PayPal panel): this feature records it after it has happened and does not execute it.

---

## RefundRecord vs CreditLedgerEntry/RefundLock - two distinct systems

The data model used to have three tables that were easy to confuse:

- **`RefundRecord`**: historical pre-cutover ledger, now removed. Each row was tied to a specific order or room request (`source_type`/`source_id`) and was written by the old refund queue. The ORM model and the `refund_records` table no longer exist, removed in the "deferred fee" deploy of 2026-08-09 (migration `eb648ecf12df_auto_update_2026_08_09_16_40.py`, `drop_table('refund_records')`). `refunds_report()` (`app/blueprints/admin/finance.py`) reads only `CreditLedgerEntry.query.filter_by(entry_type='cash_refund')`, with no union with historical data: in development the pre-cutover history held only test data, so no real continuity was lost. See `README-DATABASE_EN.md` for details.
- **`CreditLedgerEntry`**: the current system, an append-only ledger of a user's residual credit. Existing rows are never modified or deleted; every reversal is a new row with the opposite sign. `available_credit(user)` (`app/services/credit_service.py`) sums all of the user's rows and feeds both credit consumption on new orders and actual cash refunds (`entry_type='cash_refund'`). It is the system behind the user-facing page `/orders/credit` (`app/blueprints/portal/portal_orders.py`), where the user sets their own refund preference (`User.refund_method` = `'iban'`/`'paypal'`, with `refund_iban`/`refund_iban_holder`/`refund_paypal_email`) and views the history of their own movements.
- **`RefundLock`**: not a ledger entry but a separate workflow state. It shows whether a user's credit is locked ahead of a refund and who holds the lock. It prevents two operators from confirming the same refund in parallel, or a new order from consuming the balance while the refund is being prepared. The ledger remains the only source of truth on how much is owed; the lock only shows who is handling the refund at that moment.

This document (`README-REFUNDS_EN.md`) covers how staff turn aggregated residual credit into money paid out. For residual credit on the user side (consumption on new orders, IBAN/PayPal preference, movement history) see the `/orders/credit` page and the `CreditLedgerEntry`/`RefundLock` models in `app/models/finance.py`.

GDPR anonymization: when a user is anonymized (`README-GDPR_EN.md`), the refund preference is cleared both on `User` (`refund_method`, `refund_iban`, `refund_iban_holder`, `refund_paypal_email`) and on the user's individual `Order`s (same field set, a non-fiscal snapshot tied to the individual order). `CreditLedgerEntry` and `RefundLock` are left untouched: they are accounting and workflow records, not personal data.

---

## Full flow - Orders (tickets/gadgets/memberships)

```
Customer requests refund → Staff accepts (unchanged, as before)
                        → Order cancelled immediately, receipt voided
                        → The amount paid (net of any credit already used)
                          becomes a positive CreditLedgerEntry on the
                          user's balance
                        → If the user does not re-consume it on a new
                          order, the residual balance appears in the
                          "Refunds to process" queue (per user,
                          no longer per individual order)
                        → Staff locks the credit (RefundLock) and carries
                          out the bank transfer/refund outside the system
                        → Staff confirms in the queue (method, amount,
                          transaction code)
                          → Negative CreditLedgerEntry + lock completed
                        → Customer receives email + in-app notification
                          "Refund processed"
```

### Step 0: when the user can request cancellation (v1.73.0)

`Order.can_be_cancelled` (`app/models/order.py`) decides whether the user sees the cancel button; besides the state guards (order already cancelled, ticket or room handed over, disputed payment, active tier-change top-up, check-in, donations, membership fee) it applies the time rules of `_user_cancellation_time_window()`:

| Case | Rule |
|---|---|
| Event started (`now >= Event.start_date`) | No order linked to the event is cancellable, with or without ticket lines (gadget/option-only orders included) |
| Unpaid order (`pending_payment`, `pending_approval`) | Cancellable until the event starts; the `cancellation_deadline_days` deadline does not apply |
| Paid order | Cancellable only if both hold: within `EventTicketSettings.cancellation_window_days` days from payment (receipt date, `.days <=`) and before `start_date - cancellation_deadline_days` days (if set) |
| Order without event, or event without `EventTicketSettings` | Fixed window `DEFAULT_CANCELLATION_WINDOW_DAYS` (15 days), no deadline |

Both fields are set in the event Tickets tab ("Ticket change" card, "Order cancellation" section). Empty window = 15 days; empty deadline = until the event starts. `Order.user_cancellation_deadline` returns the limit instant (the minimum of the applicable limits), shown in the order detail as "Cancellable until ...", or `None` if the order is not cancellable or has no time limit. Past the limits only staff can cancel, from the admin paths, which do not use `can_be_cancelled`.

### Step 1: cancellation (unchanged)

From `/admin/queue/cancellations`, staff click "Accept and Refund" (`process_refund(order_id)`, `accept` action, in `app/blueprints/admin/finance.py`): the order moves to `cancelled` via `cancel_order_cascade(order, force=True)`, the receipt is voided and coupons are restored. If a voided receipt already existed, meaning a real payment had been received, `cancel_order_cascade` credits the net amount (minus any credit already used to pay that order) as a new `CreditLedgerEntry` on the user's balance. This step is unchanged: order cancellation remains a separate action, independent of when and how the credit is later refunded in cash.

### Step 2: "Refunds to process" queue (per user, aggregated balance)

Page: `/admin/queue/refunds` (permission `finance.refund`; the same card is visible on the main admin dashboard). Handler: `queue_refunds()` → `_users_with_pending_credit()` in `app/blueprints/admin/dashboard.py`.

Shows every user with a residual credit balance (`available_credit(user)`) greater than zero, whatever the source: order cancellation, room reduction or any other crediting `entry_type`. The queue is per user, not per order: a user with several cancelled orders appears as a single row with the aggregated total. For each row the page estimates the net amount the user would receive with their preferred method (`preview_cash_out_fee(user, total, method)` in `app/services/credit_service.py`, the same calculation as `_draw_from_wallet`, with IN and OUT fees; see "Deferred fee" below) and flags whether a `RefundLock` is already active on that user.

A user whose balance has returned to zero, because they re-consumed the credit on a new order via `consume_credit`, drops off the queue: there is nothing left to pay out in cash.

### Step 3: locking the credit

Before confirming a refund, staff must lock the credit from `/admin/queue/refunds/<user_id>` (`refund_detail()`). `POST /admin/queue/refunds/<user_id>/lock` (`refund_lock_create()`) creates a `RefundLock` for an amount ≤ the available balance, after re-locking the `User` row and re-reading the balance with `FOR UPDATE`, never with `available_credit()`, which is a plain non-locking `SELECT` (the reason is in the comments in `dashboard.py`). A user has at most one active lock at a time; only whoever created it, or an admin, can release it (`refund_lock_release()` → `release_refund_lock()`) or complete it.

### Step 4: confirming the refund

`POST /admin/queue/refunds/confirm-user` (`queue_refunds_confirm_user()` in `dashboard.py`). Staff fills in:

| Field | Notes |
|---|---|
| Method | Dropdown: Wire transfer / Cash / Stripe chargeback / PayPal chargeback - changing it updates via JS both the displayed net amount and the "Amount still owed" text (the net amount depends on the method because of the OUT fee, which is gateway-specific) |
| Amount (visible) | **Readonly**, shows the estimated net amount to be physically paid to the customer for the selected method (`preview_cash_out_fee`) - this is not the value sent to the backend |
| `amount` (hidden) | The GROSS amount actually withdrawn from the ledger (the entire locked balance) - this is the value that `queue_refunds_confirm_user()`/`_draw_from_wallet` receive and from which they compute the real fee |
| Transaction code | Free text (e.g. wire transfer number, gateway transaction ID) |
| Note | Free text, optional |

Confirmation requires an active `RefundLock` manageable by whoever is confirming (otherwise it is rejected before any row is written) and re-checks the balance with a row lock (`FOR UPDATE`) to prevent concurrent double confirmations on the same user. **Since 2026-08-09 (deferred fee) the fee is actually subtracted**: `queue_refunds_confirm_user()` passes the gross amount to `_draw_from_wallet(charge_fee=True, method=...)`, which subtracts the collection fee (IN, recovered from tracked origins, see below) and, if configured, the payout fee (OUT) for the chosen method. The amount field shown to staff is readonly and shows the net amount from this calculation, so there is no estimate to reconcile by hand later. A negative `CreditLedgerEntry` is created (`entry_type='cash_refund'`, with `method`/`reference`/`note`/`confirmed_by_user_id`) and the lock is completed (`complete_refund_lock`).

### Step 5: customer notification

The customer receives an email ("Refund processed") and a short in-app notification with the same content. In this flow `send_refund_processed_email(user, order, refund_record)` in `app/email_service.py` accepts `order=None`, because since the Task 5 cutover the refund is tied to the user's credit balance and not to a specific order; in that case the text is generic, with no order reference or link.

Since v1.127.4 `queue_refunds_confirm_user()` passes `send_refund_processed_email` an object carrying the confirmation data, shown in the email (HTML and plain text) only when set:

| Field | Content |
|---|---|
| `amount` | Net amount paid out (negative), as before |
| `method` | Method chosen by the operator, label translated into the recipient's language |
| `iban_holder`, `iban_masked` | Only with method `bonifico`: holder and IBAN from `User.refund_iban*`, masked by `mask_iban()` (`app/utils/formatting.py`): country prefix + last 4 digits, fixed shape that does not reveal the length (`IT•• •••• •••• 1234`). The full IBAN never appears |
| `paypal_email` | Only with method `paypal`: `User.refund_paypal_email` |
| `reference` | Transaction code entered by the operator |
| `note` | Only the note typed by the operator. The auto-generated fee detail stays in the `CreditLedgerEntry` `note` but is not included in the email |
| `fees_withheld` | IN + OUT fees withheld; "Fees withheld" row shown only when > 0 |
| `executed_at` | `created_at` of the `cash_refund` row (naive UTC), formatted by `format_datetime_for_user()` (`app/utils/timezone.py`) with the recipient profile's timezone and date format, otherwise `APP_TIMEZONE`/`APP_DATETIME_FORMAT`. The `datetime_format` filter must not be used here: it reads the profile of `current_user`, i.e. the operator |

Note and transaction code are free text: autoescape escapes them, and line breaks in the note are rendered with `nl2br`. The in-app notification (and the Telegram message composed by `notify_user`, HTML-escaped) adds the transaction code, date and time, and the note truncated to 200 characters (`REFUND_NOTE_NOTIFICATION_MAX`). The attributes are optional: a caller passing only `amount` gets the previous email. Tests in `test/test_refund_processed_email_details.py`.

---

## Full flow - Rooms (date/type change)

Requests to change room dates or type that result in a reduction (fewer nights, cheaper type) generate a negative balance adjustment. In the first version the `pending_refund` status held the request until staff confirmed a manual refund; that status has been removed. The change is now applied right away and the amount owed is credited immediately as the user's residual credit.

```
Nights/type reduction request → Negative balance adjustment calculated
                               → The room changes IMMEDIATELY (dates/type
                                 applied, request set to 'executed')
                               → The GROSS amount of the adjustment becomes
                                 a positive CreditLedgerEntry
                                 (entry_type='room_reduction') on the
                                 user's balance, with fee_pct_pending/
                                 gross_remaining frozen for the deferred
                                 netting at the time of the actual
                                 withdrawal (see Deferred fee)
                               → Staff is notified via the Telegram staff
                                 queue that a cash refund is still to be
                                 confirmed
                               → The actual cash refund follows the SAME
                                 aggregated path as the orders queue:
                                 /admin/queue/refunds (per user, not
                                 per individual room request)
```

The functions that materially apply the change are `_apply_date_change(request_row)` and `_apply_type_change(request_row)` in `app/room_occupancy_service.py`. For the reduction branch (`change_type in ('reduce', 'decrease')` with `amount_difference != 0`) they create a `CreditLedgerEntry` directly, going through `_compute_room_reduction_net_credit()` in `app/services.py` for netting the fees, with no dedicated `RefundRecord` any more. The functions `confirm_date_change_refund`/`confirm_type_change_refund`, mentioned in earlier versions of this document, no longer exist: they were removed together with the old `pending_refund` gate during the cutover.

**Credit cap (since 01/10/2026):** `_cap_room_reduction_to_paid()` caps the credit of each reduction to what was actually paid for the room: `total_amount` of the room order (if `paid`) + `total_amount` of paid extension/upgrade adjustment orders - reductions already executed (`_room_reduction_gross_already_reduced`). `amount_difference` is computed on the current price list: without a cap, a price increase after purchase, or an adjustment paid below list price (coupon), returned more than was collected. When the cap applies, `request_row.amount_difference` is aligned to the credited value (needed for netting a later room cancellation); with a zero cap no credit row is written.

**Transferred room (since 02/10/2026):** as with transferred tickets, what was paid before an ownership transfer is no longer refundable to anyone, neither through a reduction nor through cancellation. The cap becomes `room_refundable_headroom(room)`: only the extension/upgrade adjustments paid by the current owner after the latest transfer, minus the reductions they already obtained (`EventRoom.payment_is_refundable`). With a zero cap the change is applied with no credit row and no refund-queue notice. The fee withheld on the credit is the one of the latest adjustment paid by the current owner (`_room_reduction_fee_pct`). Details in `README-ROOMS_EN.md`, "Ownership transfer".

The rooms queue (`/admin/queue/room-requests`, permission `event.rooms.manage`, `queue_room_requests()` in `dashboard.py`) remains unchanged for the rest of the workflow (transfers, cancellations, staff approvals), but no longer contains rows awaiting refund confirmation: that step is in the aggregated credit queue.

---

## Deferred fee: what is actually paid out to the customer

Introduced on 2026-08-09, refined the day after. Before that, the gateway fee was only an estimate written in a note and the ledger paid out the gross amount. Now the net amount credited or charged back is calculated and the fee is subtracted, in two components:

### Collection fee (IN): can always apply, independent of the payout method

When an order is paid via Stripe or PayPal, the gateway withholds its own commission before the money reaches the association. That portion was never received and must be subtracted from any refund of that credit, however it is returned to the customer. An incoming bank transfer has no such cost.

Every origin `CreditLedgerEntry` (`entry_type='order_cancelled'`/`'room_reduction'`) freezes, at creation time, `fee_pct_pending` (the percentage, taken from the linked order's gateway) and `gross_remaining` (the gross portion of that origin not yet withdrawn). `_draw_from_wallet(user, amount, charge_fee, method)` (`app/services/credit_service.py`) is the single engine that consumes these origins, from the lowest `fee_pct_pending` to the highest, for any credit withdrawal: a new purchase paid with credit or a cash refund. It computes the variable portion (`portion * fee_pct_pending`) and, once only for the entire lifetime of the transaction, the fixed portion (`Order.gateway_fee_fixed_amount`, marked "charged" on `gateway_fee_fixed_charged_at` so it isn't subtracted twice). The portion of credit not covered by any tracked origin (credit "grandfathered" from before the deploy, or generated by an older path) is withdrawn with no fee.

Room paid together with another order: if a room (`order_kind='room_stay'`) is paid in the same gateway transaction as a parent order (ticket/membership), its fixed portion (`gateway_fee_fixed_amount`) is always 0.0, on purpose (`compute_gateway_fee_fixed_component(..., is_unified_child=True)`). The real fixed portion stays frozen only on the parent, so it isn't counted more than once if the parent has several children paid together. If that room is later cancelled and refunded on its own, `_draw_from_wallet` walks up to the parent via `Order.linked_order_id` to recover the real fixed portion and marks `gateway_fee_fixed_charged_at` **on the parent**. Bug fixed on 2026-08-10: before that, the fixed portion silently disappeared in this case.

### Payout fee (OUT): depends on the method chosen by staff and on the gateway

This applies only if staff choose a payout method with a real outgoing cost. Costs are asymmetric per gateway:

| Gateway | IN cost (collection) | OUT cost (payout) |
|---|---|---|
| Stripe | Yes - the gateway withholds its commission on money received | **No** - it is the recipient who absorbs any cost when the association sends a chargeback, not a real cost for the association |
| PayPal | Yes, same logic as Stripe | **No**, same logic as Stripe |
| Wire transfer | No - receiving a wire transfer costs nothing | **Yes** - sending one has a real banking cost charged to the association |

As a result, `FEE_STRIPE_OUT_ENABLED`/`FEE_PAYPAL_OUT_ENABLED` should stay `False` under normal conditions (they exist as generic toggles, seeded to `'true'` in `init-setup.py` only for code uniformity; **disabled is the correct configuration, not a bug**), while `FEE_WIRE_OUT_ENABLED` should stay `True`, with percentage and fixed amount configured to the real banking cost. `compute_outgoing_wire_fee`/`compute_outgoing_paypal_fee`/`compute_outgoing_stripe_fee` (`app/services/credit_service.py`) compute the amount from `AppSetting`; `_draw_from_wallet` applies them only if the corresponding `FEE_<GW>_OUT_ENABLED` is active.

### Where staff sees the net amount

`refund_detail.html` shows the estimated net amount (`preview_cash_out_fee`, the same calculation as `_draw_from_wallet`) in two places: in the "Amount still owed" text (with the credit locked or unlocked) and in the readonly amount field of the confirmation form, which updates when the payout method changes. See Steps 3-4 above.

### Operational note: tests and the fee cache

Tests run on `connet_svil_test`, a database separate from `connet_svil` (the guard in `test/conftest.py` refuses any other name), and on dedicated Redis DBs (13 cache, 14 rate limiter, 15 RQ queue). `test/conftest.py` restores the whole DB at the end of the session and then deletes the `setting:<key>` cache entries of the `AppSetting`s, so a test that changes a fee (e.g. `FEE_WIRE_OUT_PERCENT`) leaves no stale values in the cache (see `README_EN.md`, "Automated tests" section). If a fee calculation seems to use values different from those shown in `/admin/settings` (which always reads the DB, never the cache), check the `setting:<key>` cache first and only then the logic of `_draw_from_wallet`.

---

## Historical report

Page: `/admin/reports/refunds` (permission `finance.refund`, `refunds_report()` in `app/blueprints/admin/finance.py`).

Reads a single source: `CreditLedgerEntry` with `entry_type='cash_refund'`, i.e. every confirmation made from the `/admin/queue/refunds` queue. The "reference" is the user's profile (`source_label`/`source_url` point to `admin.user_detail_profile`), no longer an order or room request. The old `RefundRecord` table, the pre-cutover historical source, was removed on 2026-08-09: there is no union with historical data any more, and in development that history held only test data.

The report shows, on rows joined and sorted by date:
- Filter by method (wire transfer/cash/Stripe chargeback/PayPal chargeback)
- Filter by period (from date / to date)
- Total refunded in the filtered period
- Total per individual method (amount + count)
- Detail table: confirmation date, reference, method, amount, transaction code, note, staff who confirmed

The page has no charts, only a table and aggregated totals. This is intentional and can be extended if a real need comes up.

---

## Refunds tab in the user detail (v1.127.3)

Page: `/admin/users/<id>/refunds` (`user_detail_refunds()` in `app/blueprints/admin/users.py`, template `admin/user_detail/refunds.html`), "Refunds" entry in the "Operations & registrations" group of the user sidebar.

- Permission: `finance.refund`, the same as the queue. Without it the entry is hidden and the route redirects to the dashboard.
- Read-only: locking, confirming and releasing a refund stay in the queue `/admin/queue/refunds/<id>`, reachable from the "Manage refund in the queue" button.
- Content:
  - tiles with remaining credit (`available_credit()`), preferred method and locked amount;
  - refund preference: bank transfer with holder and IBAN in groups of 4 characters, or PayPal email. Without a preference the page shows "The user has not yet specified how to receive refunds". The model does not record when the preference was last changed, so the page does not show it;
  - the user's `CreditLedgerEntry` movements, newest first, 50 per page: date and time, type (labels from `credit_entry_type_choices()`), signed amount, link to `admin.order_detail`, description (`describe_credit_entry()`), reference and operator (`confirmed_by`). `cash_refund` rows carry a highlighted label with the method (bank transfer, PayPal, Stripe, cash).
- Activity log: every visit writes `user.refund_data.access` (`target_type='user'`, details `{'tipo': 'visualizzazione', 'scheda': 'rimborsi'}`). The tab is not in `_DATA_ACCESS_ENDPOINTS`: that mechanism is based on `user.manage`/`user.data.view` and does not cover staff holding only `finance.refund`.

---

## What it does NOT do

- It does not execute actual chargebacks on Stripe/PayPal: staff always carry out the refund outside the system, which only records it here.
- Refunds made directly on the gateway dashboard (since v1.53.0): a full refund issued on Stripe/PayPal against the original payment cancels the order **without** generating credit, because the money has already gone back to the payer; a partial refund only raises an alert. Details in [README-GATEWAY-EVENTS_EN.md](README-GATEWAY-EVENTS_EN.md).
- It no longer works per order or per room request: since the Task 5 cutover the cash refund works on the user's aggregated credit balance, which sums all sources (order cancellations, room reductions, etc.). Partial withdrawal of the aggregated balance is supported.
- It no longer blocks room changes: unlike the first version, a nights/type reduction is always applied immediately, and the refund of the amount owed follows its own timeline in the credit queue.
- By default it does not apply a payout fee (OUT) to Stripe/PayPal: only the wire transfer has one configured by default, because it is the only gateway with a real payout cost for the association (see "Deferred fee" above). Since 2026-08-09 the collection fee (IN) and, if configured, the payout fee (OUT) are subtracted from the amount paid out; in earlier versions of this document they were only an estimate in a note.

---

## Database models involved

```
RefundRecord   - REMOVED (table dropped on 2026-08-09, migration
                 eb648ecf12df_auto_update_2026_08_09_16_40.py). Schema
                 reported here only as a historical note to understand
                 any residual references in code comments:
                 source_type ('order'|'room_date_change'|'room_type_change'),
                 source_id, method, amount, reference, note,
                 confirmed_by_user_id, confirmed_at, created_at.

CreditLedgerEntry   (CURRENT - append-only ledger of residual credit, single, per user)
├── user_id → User
├── amount                   - positive = credit, negative = debit
├── entry_type               - 'order_cancelled' | 'order_reverted' | 'order_cancelled_reverted' |
│                               'order_reverted_reconsumed' | 'room_reduction' | 'consumption' |
│                               'revalidation_adjustment' | 'cash_refund' | 'migration_opening_balance'
├── related_order_id → Order (nullable)
├── related_request_type / related_request_id   - for room reductions (nullable)
├── gross_remaining          - only on "origin" entries: gross portion not yet withdrawn by _draw_from_wallet
├── fee_pct_pending          - only on "origin" entries: gateway IN fee %, frozen at creation
├── origin_entry_id → CreditLedgerEntry (nullable, self-join)   - only on withdrawal rows (consumption/cash_refund)
├── note
├── method / reference / confirmed_by_user_id    - populated only for entry_type='cash_refund'
└── created_at

RefundLock   (workflow state, NOT a ledger entry)
├── user_id → User
├── locked_amount
├── locked_by_user_id → User
├── locked_at
├── status                   - 'active' | 'released' | 'completed'
├── released_by_user_id → User (nullable)
└── released_at (nullable)

Order
├── status                   - 'cancelled' when cancelled (unchanged)
└── receipt → Receipt (is_void=True when the order is cancelled after being paid)

RoomDateChangeRequest / RoomTypeChangeRequest
├── status                   - 'executed' as soon as the reduction is applied (NO LONGER blocked
│                               on 'pending_refund': that status/gate was removed with the cutover)
├── amount_difference        - negative for reductions, amount of the balance adjustment
└── refund_confirmed_at / refund_confirmed_by_user_id / refund_note
    - historical fields, kept ONLY for compatibility with confirmations made
      before the introduction of refund tracking; no longer written
      by any current flow
```

The old `RefundRecord.source_type`/`source_id` (removed, see above) used a type/id pair instead of separate direct foreign keys, so a single table served both generic orders and the two room requests. `CreditLedgerEntry` goes further: at the schema level it does not even distinguish the source (only `entry_type`), and the source of truth is the per-user balance, not the individual event that generated it.

### Key functions

| Function | File | What it does |
|---|---|---|
| `available_credit(user)` / `locked_credit_amount(user)` | `app/services/credit_service.py` | Available credit balance / portion currently locked by an active `RefundLock` |
| `create_refund_lock(user, locked_by, amount)` / `release_refund_lock(lock, released_by)` / `complete_refund_lock(lock, completed_by)` / `can_manage_refund_lock(lock, acting_user)` | `app/services/credit_service.py` | Life cycle of the credit lock in preparation for a refund |
| `_draw_from_wallet(user, amount, charge_fee, method, lock)` | `app/services/credit_service.py` | Single withdrawal engine for the ledger: draws from tracked origins (`fee_pct_pending` ascending), computes IN fee (always) and OUT fee (if `method` passed and enabled), walks up to the parent via `linked_order_id` for the fixed portion of a unified-child order. Used both by `consume_credit` (`charge_fee=False`) and `queue_refunds_confirm_user` (`charge_fee=True`) |
| `preview_cash_out_fee(user, amount, method)` | `app/services/credit_service.py` | Read-only preview of `_draw_from_wallet` (savepoint always rolled back) - used by the refunds queue and by `refund_detail` to show the net amount without writing anything |
| `compute_outgoing_wire_fee(amount)` / `compute_outgoing_paypal_fee(amount)` / `compute_outgoing_stripe_fee(amount)` | `app/services/credit_service.py` | Payout (OUT) commission per method, from `AppSetting` - applied by `_draw_from_wallet` only if the respective `FEE_<GW>_OUT_ENABLED` is active (normally only Wire transfer, see "Deferred fee") |
| `compute_gateway_fee(order)` / `compute_gateway_fee_fixed_component(order, is_unified_child)` | `app/services/credit_service.py` | Total collection (IN) commission / fixed portion only, frozen on `Order` at payment time - `is_unified_child=True` zeroes the fixed portion for a child paid in the same gateway transaction as the parent |
| `_compute_room_reduction_net_credit(order, gross_amount)` | `app/services.py` | Nets the commissions (fixed + variable) on a room reduction, used by `_apply_date_change`/`_apply_type_change` |
| `_users_with_pending_credit()` / `queue_refunds()` / `refund_detail(user_id)` | `app/blueprints/admin/dashboard.py` | Per-user queue of balances to refund + detail/movements page |
| `refund_lock_create(user_id)` / `refund_lock_release(user_id)` / `queue_refunds_confirm_user()` | `app/blueprints/admin/dashboard.py` | Locking, releasing, and actually confirming the refund (writes the negative `CreditLedgerEntry`) |
| `_apply_date_change(request_row)` / `_apply_type_change(request_row)` | `app/room_occupancy_service.py` | Apply the room change immediately; for reductions, create the crediting `CreditLedgerEntry` directly |
| `refunds_report()` | `app/blueprints/admin/finance.py` | Historical report: reads `CreditLedgerEntry` with `entry_type='cash_refund'` (single source, since the 2026-08-09 cutover), with filters and totals |
| `send_refund_processed_email(user, order, refund_record)` | `app/email_service.py` | Email + in-app notification to the customer after confirmation; `order` is optional (None in the current aggregated-credit flow) |

See also [`README-NOTIFICATIONS_EN.md`](README-NOTIFICATIONS_EN.md) for in-app notifications and [`README-ROOMS_EN.md`](README-ROOMS_EN.md) for the rooms workflow. For residual credit on the user side (the `/orders/credit` page, IBAN/PayPal preference, consumption on new orders) see the `CreditLedgerEntry`/`RefundLock` models and `app/blueprints/portal/portal_orders.py`. There is no dedicated README for the credit system yet: this document only covers the cash withdrawal handled by staff.

## Spendable credit: locking and revalidation (v1.135.0)

A user's residual credit is read and consumed under a row lock on the user, so that two parallel requests (two orders created together, two staff confirmations) cannot spend the same balance.

- Entry points: the user lock is taken with `lock_user_in_new_transaction(user_id)` (`credit_service`): rollback of the current transaction, then `SELECT ... FOR UPDATE` on the `users` row as the first statement of the new one. Under REPEATABLE READ InnoDB fixes the snapshot at the first plain (non-locking) read of the transaction, not at the `SELECT ... FOR UPDATE`: without the renewal the snapshot was taken when `current_user` was loaded, before waiting for the lock, and later reads did not see the commit of the request the lock had made us wait for. With the renewal every plain read after the lock (balance, refund lock, order from the cart token, cart, coupon) sees committed data. `user_id` must be read before the call: after the rollback the session objects are expired. The function raises `RuntimeError` if the transaction has uncommitted changes (objects in the session, flushes, direct UPDATE/DELETE), so the rollback never discards writes; flashes and Flask session data are untouched.
- Callers: `process_payment` (at the start and, after the commit, before revalidating an order covered by credit), `choose_payment_method` (every POST, with the tree items, and legacy reserved credit), `pay_order_retry` (always, with the tree items), `payment_confirm_unavailable_removal`, `buy_room_confirm` (POST and revalidation after the commit), `revert_cancel_order`, `process_refund`, `_admin_confirm_payment` (wire confirmation from the dashboard, confirmation and Force Status from the order detail), the generic status change in the order detail (`change_status` to a status other than `paid`, `cancelled`, `rejected`).
- `consume_credit` takes the user lock again (`_lock_user_credit`, reentrant, held until the caller commits) and reads balance and refund lock with plain reads. The cap is the spendable credit, i.e. the ledger balance minus active `RefundLock`: the same value callers read beforehand with `spendable_credit`.
- No `FOR UPDATE` on the ledger or on `refund_locks` to read the balance (`available_credit`, `locked_credit_amount`, `spendable_credit`, `revalidate_order_credit` have no `lock` parameter): `WHERE user_id = ? FOR UPDATE` on the `user_id` index takes gap locks that block ledger INSERTs for users with nearby ids and, in `pay_order_retry`, could deadlock with the cancellation of another user's order (room pool lock, then credit INSERT). Row locks by id on origin entries (`_draw_from_wallet`, revalidation) and the existing `FOR UPDATE` reads in `refund_lock_create` and `queue_refunds_confirm_user` remain. `_draw_from_wallet` finds the origin entries with a plain read (up to date, after the renewal) and then locks them by primary key (`WHERE id IN (...) FOR UPDATE`, in id order, `populate_existing`, `gross_remaining > 0` re-checked): no more gap locks on the `user_id` index making another user's ledger INSERT wait (minor m5 of the final review).
- `revalidate_order_credit(order)` rechecks that the credit reserved on an order is still available and, if not, reduces `credit_applied`, writes the `revalidation_adjustment` row and restores the amount due. All callers open the transaction with `lock_user_in_new_transaction` before calling it. A cancelled or rejected order moved back to paid is not revalidated (its credit was already returned at cancellation).
- If revalidation reduces the credit, the order is not finalized: staff returns to the detail page with the warning "The user's credit has changed in the meantime..." and confirms again.
- Restoring a cancelled or rejected order (decision of 24/10/2026): `reverse_order_cancellation_credit(order)` takes back from the user the credit the cancellation gave them (cash share `order_cancelled` plus used credit `order_reverted`). Before writing, it works out the amount for each user, takes the user lock again and compares it with `spendable_credit` (balance minus active `RefundLock`). If that is not enough it raises `CancellationCreditNotCoveredError` without writing anything: the caller rolls back and staff see "Cannot restore the order: the user's remaining credit (X €) does not cover the Y € the cancellation gave back to them." Order, ledger, receipts, rooms and emails stay as they were; no audit row is written. A restore can no longer push the balance below zero. Paths: Force Status to `paid` and payment confirmation (`_admin_confirm_payment`), generic status change to an active status (`change_status`, now with `lock_user_in_new_transaction` and the order re-read under lock; a 1213/1205 deadlock or lock timeout rolls back and shows the "try again in a few seconds" warning instead of a 500 error). Orders with no credit from the cancellation, and users with enough credit: behaviour unchanged. Dashboard confirmation (`finance.approve_payment`) does not call the restore. Tests in `test/test_admin_restore_credit_guard.py`.
- Lock order: user, root order, children by ascending id, availability/pool. `process_refund` takes the user before the order. Webhooks, browser returns and cron still lock the order first: if a staff confirmation, `pay_order_retry` or `choose_payment_method` hits a deadlock (1213) or lock timeout (1205) against them, it rolls back and shows "Concurrent operation on the same order, retry in a few seconds." (`credit_service.is_lock_conflict`).
- Staff refund rejection and user revocation: `restore_pending_cancellation_group` (`order_cancellation_service`) restores to `paid` only the order's own group (`refund_group_for`), with locks on the user and members.

## Residual credit page (since 04/10/2026, v1.67.0)

At the top, a balance summary (`credit_balance_summary` in `credit_service`): credit received (`NEW_CREDIT_ENTRY_TYPES`), cash refunds (`cash_refund`), credit in use on non-cancelled orders (`CREDIT_USAGE_ENTRY_TYPES`), other corrections; the sum matches `available_credit`. Each movement is described by `describe_credit_entry` in the short form "what happened: what it refers to" (`_credit_order_subject`: Ticket «tier», Ticket upgrade, Room, Room change, or the categories Options/Gadgets/Extra badges/Membership/Donation) and, for reductions, the removed item and quantity; since v1.84.6 without the order code (own column) or the event name.

Since v1.84.3 (layout proposed with Stitch, `orders/credit_history.html`, `.wo-credit-*`/`.wo-pay-option`/`.wo-amount-pill` styles in `static/css/style.css`): with an active ticket the event header sits at the top like the "Your event" menu pages, with the event buttons including Rooms if the user has room access (`_current_event_header_ctx` in `portal_orders.py`); then the large balance with the summary beside it, the refund preference as selectable tiles (`refund_method` radios unchanged, visually hidden) and the movements with a green/red amount pill. Tests in `test/test_credit_public.py`.

**Grouped movements (since v1.84.5).** `_draw_from_wallet` writes one row per origin credit it draws from (`origin_entry_id`, fees per origin), and the reversal on cancellation does the same: one operation can therefore produce several rows. The user page groups them by same second, `entry_type` and `related_order_id` (`credit_history` in `portal_orders.py`, aggregated query summing the amounts); the ledger stays row by row and the admin pages show the detail.

**Selectable refund methods (since v1.84.4).** In Settings > Payments, in the "User refunds and outgoing fees" card of Bank transfer and of PayPal, the switches `REFUND_WIRE_ENABLED` and `REFUND_PAYPAL_ENABLED` (enabled by default, seeded by `init-setup.py:seed_settings` also through `upgrade-db.py`) decide which methods the user can pick on the residual credit page and in the order cancellation modal. Saving the settings rejects having both off; `enabled_refund_methods()` (`credit_service`) still falls back to bank transfer if the DB were edited by hand. When a method is disabled, in the same save every user who had chosen it is moved to the remaining method and the data of the disabled method is deleted (IBAN and holder, or PayPal email) by `migrate_refund_preferences_off`; the remaining method's data, if already there, is kept. The number of moved users is shown in the confirmation message and in the Activity Log (`setting.refund_method_migration`). A preference is valid only with an enabled method and its data filled in (`has_valid_refund_preference`); otherwise it counts as missing: the credit page warns and preselects an enabled method, the cancellation modal and the rooms check ask again for the method, and `parse_refund_preference_from_form` rejects a disabled method. Staff still see the saved method in the refund queue and can refund by any means. Tests in `test/test_refund_methods_enabled.py`.
