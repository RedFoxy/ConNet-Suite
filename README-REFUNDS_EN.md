# Refund Tracking - Technical Documentation

*[Leggi in italiano](README-RIMBORSI.md)*

## Table of Contents

1. [What it is and why](#what-it-is-and-why)
2. [RefundRecord vs CreditLedgerEntry/RefundLock - two distinct systems](#refundrecord-vs-creditledgerentryrefundlock---two-distinct-systems)
3. [Full flow - Orders (tickets/gadgets/memberships)](#full-flow---orders-ticketsgadgetsmemberships)
4. [Full flow - Rooms (date/type change)](#full-flow---rooms-datetype-change)
5. [Deferred fee: what is actually paid out to the customer](#deferred-fee-what-is-actually-paid-out-to-the-customer)
6. [Historical report](#historical-report)
7. [What it does NOT do](#what-it-does-not-do)
8. [Database models involved](#database-models-involved)

---

## What it is and why

Before this feature, staff would cancel a paid order (or reduce a room booking with a negative balance adjustment) and the system just recorded that the order or request had been cancelled: **no field said WHETHER and HOW the money had actually made its way back to the customer** (manual bank transfer, cash, gateway chargeback). The only precedent was two fields (`refund_confirmed_at`/`refund_note`), used only for rooms.

The first version (Phase 7) used a per-event ledger, `RefundRecord`, with one row per cancelled order or room request. A **subsequent cutover (Task 5)** changed the core of the system: today there is a **single-balance credit ledger per user** (`CreditLedgerEntry`). Every event that generates or consumes residual credit - order cancellation, room reduction, consumption on a new order, cash/wire/PayPal refund - is an append-only row in this table, and a user's balance is simply the sum of their rows. Both the "Refunds to process" queue and the historical report work on this aggregated balance, no longer on individual orders.

**Fixed point, never changed**: there is no automatic integration with Stripe/PayPal to charge back a payment. Refunding actual money remains always a manual action outside the system - bank transfer to the customer's IBAN, cash in hand, a chargeback done by hand from the Stripe/PayPal panel - and this feature only **records it after it has happened**, never executes it.

---

## RefundRecord vs CreditLedgerEntry/RefundLock - two distinct systems

The data model used to have three tables that were easy to confuse:

- **`RefundRecord`** - **historical, pre-cutover** ledger, now **removed**. Each row was tied to a specific order or room request (`source_type`/`source_id`) and was written by the old refund queue. The ORM model and the `refund_records` table no longer exist, removed in the "deferred fee" deploy of 2026-08-09 (migration `eb648ecf12df_auto_update_2026_08_09_16_40.py`, `drop_table('refund_records')`). `refunds_report()` (`app/blueprints/admin/finance.py`) now reads **only** `CreditLedgerEntry.query.filter_by(entry_type='cash_refund')`, with no union with historical data: in development the pre-cutover history was only test data anyway, so no real continuity was lost. See `README-DATABASE_EN.md` for details.
- **`CreditLedgerEntry`** - the **current** system, the live one: an append-only ledger of a user's residual credit. Existing rows are never modified or deleted, every reversal is simply a new row with the opposite sign. `available_credit(user)` (`app/services/credit_service.py`) sums all of the user's rows and feeds both credit consumption on new orders and actual cash refunds (`entry_type='cash_refund'`). It is the system behind the user-facing page **`/orders/credit`** (`app/blueprints/portal/portal_orders.py`), where the user sets their own refund preference (`User.refund_method` = `'iban'`/`'paypal'`, with `refund_iban`/`refund_iban_holder`/`refund_paypal_email`) and views the history of their own movements.
- **`RefundLock`** - **not a ledger entry**, it is a separate workflow state: it says whether a user's credit is currently locked ahead of a refund, and who holds the lock. It prevents two operators from confirming the same refund in parallel, or the balance being consumed by a new order while the refund is being prepared. The ledger remains the only source of truth on how much is *owed*; the lock only answers the operational question: *who is currently handling this refund*.

This document (`README-REFUNDS_EN.md`) covers **how staff turns aggregated residual credit into actual money paid out**. For how residual credit works on the user side - consumption on new orders, IBAN/PayPal preference, movement history - see the `/orders/credit` page and the `CreditLedgerEntry`/`RefundLock` models in `app/models/finance.py`.

**Interaction with GDPR anonymization**: when a user is anonymized (`README-GDPR_EN.md`), the refund preference is cleared both on `User` (`refund_method`, `refund_iban`, `refund_iban_holder`, `refund_paypal_email`) and on the user's individual `Order`s (same field set, a non-fiscal snapshot tied to the individual order). `CreditLedgerEntry` and `RefundLock` - the core of this document - **are left untouched**: they are accounting and workflow records, not personal data.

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

### Step 1 - Cancellation (unchanged)

From `/admin/queue/cancellations`, staff clicks "Accept and Refund" as always (`process_refund(order_id)`, `accept` action, in `app/blueprints/admin/finance.py`): the order moves to `cancelled` via `cancel_order_cascade(order, force=True)`, the receipt is voided, coupons restored. If a voided receipt already existed - i.e. a real payment had been received - `cancel_order_cascade` credits the net amount (minus any credit already used to pay that order) as a new `CreditLedgerEntry` on the user's balance. This step hasn't changed: order cancellation remains a standalone action, independent of when and how the credit will later be refunded in cash.

### Step 2 - "Refunds to process" queue (per user, aggregated balance)

Page: **`/admin/queue/refunds`** (permission `finance.refund`, same card also visible on the main admin dashboard). Handler: `queue_refunds()` → `_users_with_pending_credit()` in `app/blueprints/admin/dashboard.py`.

Shows every **user** with a residual credit balance (`available_credit(user)`) greater than zero, regardless of source: order cancellation, room reduction, or any other crediting `entry_type`. It is no longer a list of orders - a user with multiple cancelled orders appears as **a single row**, with the aggregated total. For each row the page also estimates the net amount the user would receive with their preferred method (`preview_cash_out_fee(user, total, method)` in `app/services/credit_service.py`, the same calculation as `_draw_from_wallet`, including both IN and OUT fees - see "Deferred fee" below) and flags whether a `RefundLock` is already active on that user.

A user whose balance has returned to zero - because they re-consumed the credit on a new order, via `consume_credit` - **drops off** this queue: there is nothing left to pay out in cash.

### Step 3 - Locking the credit

Before confirming a refund, staff must lock the credit from `/admin/queue/refunds/<user_id>` (`refund_detail()`). `POST /admin/queue/refunds/<user_id>/lock` (`refund_lock_create()`) creates a `RefundLock` for an amount ≤ the available balance, after re-locking the `User` row and re-reading the balance with `FOR UPDATE` - never with `available_credit()`, which is a plain, non-locking `SELECT` (see the comments in `dashboard.py` for why). A user has at most one active lock at a time; only whoever created it, or an admin, can release it (`refund_lock_release()` → `release_refund_lock()`) or complete it.

### Step 4 - Confirming the refund

`POST /admin/queue/refunds/confirm-user` (`queue_refunds_confirm_user()` in `dashboard.py`). Staff fills in:

| Field | Notes |
|---|---|
| Method | Dropdown: Wire transfer / Cash / Stripe chargeback / PayPal chargeback - changing it updates via JS both the displayed net amount and the "Amount still owed" text (the net amount depends on the method because of the OUT fee, which is gateway-specific) |
| Amount (visible) | **Readonly**, shows the estimated net amount to be physically paid to the customer for the selected method (`preview_cash_out_fee`) - this is not the value sent to the backend |
| `amount` (hidden) | The GROSS amount actually withdrawn from the ledger (the entire locked balance) - this is the value that `queue_refunds_confirm_user()`/`_draw_from_wallet` receive and from which they compute the real fee |
| Transaction code | Free text (e.g. wire transfer number, gateway transaction ID) |
| Note | Free text, optional |

Confirmation requires an active `RefundLock` manageable by whoever is confirming - otherwise the operation is rejected before writing any row - and re-checks the balance with a row lock (`FOR UPDATE`) to prevent concurrent double confirmations on the same user. **Since 2026-08-09 (deferred fee) the fee is no longer only informational**: `queue_refunds_confirm_user()` passes the gross amount to `_draw_from_wallet(charge_fee=True, method=...)`, which actually subtracts both the collection fee (IN, recovered from tracked origins, see below) and, if configured, the payout fee (OUT) for the chosen method. The amount field shown to staff is already readonly and shows the net amount resulting from this calculation, not a separate estimate to be reconciled by hand afterward. A negative `CreditLedgerEntry` is created (`entry_type='cash_refund'`, with `method`/`reference`/`note`/`confirmed_by_user_id`) and the lock is completed (`complete_refund_lock`).

### Step 5 - Customer notification

The customer receives an email ("Refund processed") and an in-app notification with the same content, kept short. `send_refund_processed_email(user, order, refund_record)` in `app/email_service.py` accepts `order=None` in this flow - since the Task 5 cutover the refund is no longer tied to a specific order but to the user's credit balance - and in that case the text stays generic, with no order reference or link.

---

## Full flow - Rooms (date/type change)

Requests to change room dates or type that result in a **reduction** (fewer nights, cheaper type) generate a negative balance adjustment. **Unlike the first version, a reduction no longer blocks anything today**: the `pending_refund` status, which held the request until staff confirmed a manual refund, **has been eliminated**. The change is applied right away and the amount owed is credited immediately as the user's residual credit.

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

The functions that materially apply the change are `_apply_date_change(request_row)` and `_apply_type_change(request_row)` in `app/room_occupancy_service.py`. For the reduction branch (`change_type in ('reduce', 'decrease')` with `amount_difference != 0`) they create a `CreditLedgerEntry` directly, going through `_compute_room_reduction_net_credit()` in `app/services.py` for netting the fees - no longer a dedicated `RefundRecord`. The functions `confirm_date_change_refund`/`confirm_type_change_refund`, mentioned in earlier versions of this document, **no longer exist**: they were removed together with the old `pending_refund` gate during the cutover.

The rooms queue (`/admin/queue/room-requests`, permission `event.rooms.manage`, `queue_room_requests()` in `dashboard.py`) remains unchanged for the rest of the workflow - transfers, cancellations, staff approvals - it simply no longer contains rows awaiting refund confirmation: that step has moved to the aggregated credit queue.

---

## Deferred fee: what is actually paid out to the customer

Introduced on 2026-08-09, refined the day after. Before this spec the gateway fee was only an informational estimate noted down: the ledger paid out the gross amount regardless. Today the actual net credited or charged back is calculated and genuinely subtracted, with two distinct components:

### Collection fee (IN) - always potentially present, independent of the payout method

When an order is paid via Stripe or PayPal, the gateway withholds its own commission **before** the money reaches La Tua Associazione APS: that portion was never actually received, and must be subtracted from any refund of that credit, regardless of how it is later returned to the customer. An incoming bank transfer, on the other hand, has no such cost.

Every origin `CreditLedgerEntry` (`entry_type='order_cancelled'`/`'room_reduction'`) freezes, at creation time, `fee_pct_pending` (the percentage, taken from the linked order's gateway) and `gross_remaining` (the gross portion of that origin not yet withdrawn). `_draw_from_wallet(user, amount, charge_fee, method)` (`app/services/credit_service.py`) is the single engine that consumes these origins, from the lowest `fee_pct_pending` to the highest, for any credit withdrawal - a new purchase paid with credit, or a cash refund. It computes the variable portion (`portion * fee_pct_pending`) and, once only for the entire lifetime of the transaction, the fixed portion (`Order.gateway_fee_fixed_amount`, marked "charged" on `gateway_fee_fixed_charged_at` so it isn't subtracted twice). The portion of credit not covered by any tracked origin - credit "grandfathered" from before the deploy, or generated by an older path - is withdrawn **with no fee**.

**Case of a room paid together with another order**: if a room (`order_kind='room_stay'`) is paid in the same gateway transaction as a parent order (ticket/membership), its fixed portion (`gateway_fee_fixed_amount`) is **always deliberately 0.0** (`compute_gateway_fee_fixed_component(..., is_unified_child=True)`). The real fixed portion stays frozen only on the parent, so it isn't counted multiple times if the parent has several children paid together. If that room is later cancelled and refunded **on its own**, `_draw_from_wallet` walks up to the parent via `Order.linked_order_id` to recover the actual fixed portion anyway, marking `gateway_fee_fixed_charged_at` **on the parent** - a real bug found and fixed on 2026-08-10: previously the fixed portion silently disappeared in this case.

### Payout fee (OUT) - depends on the method chosen by staff, and on the gateway

This applies only if staff chooses a payout method with a real outgoing cost. Here the business reality is **asymmetric per gateway**, not symmetric:

| Gateway | IN cost (collection) | OUT cost (payout) |
|---|---|---|
| Stripe | Yes - the gateway withholds its commission on money received | **No** - it is the recipient who absorbs any cost when La Tua Associazione APS sends a chargeback, not a real cost for the association |
| PayPal | Yes, same logic as Stripe | **No**, same logic as Stripe |
| Wire transfer | No - receiving a wire transfer costs nothing | **Yes** - sending one has a real banking cost charged to La Tua Associazione APS |

As a result, `FEE_STRIPE_OUT_ENABLED`/`FEE_PAYPAL_OUT_ENABLED` should stay `False` under normal conditions (they exist as generic toggles, seeded to `'true'` in `init-setup.py` purely for code uniformity - **disabled is not a bug**, it is the correct configuration), while `FEE_WIRE_OUT_ENABLED` should stay `True`, with percentage and fixed amount configured to the real banking cost. `compute_outgoing_wire_fee`/`compute_outgoing_paypal_fee`/`compute_outgoing_stripe_fee` (`app/services/credit_service.py`) compute the amount from `AppSetting`; `_draw_from_wallet` applies them only if the corresponding `FEE_<GW>_OUT_ENABLED` is active.

### Where staff sees the net amount

`refund_detail.html` shows the estimated net amount (`preview_cash_out_fee`, the same calculation as `_draw_from_wallet`) in two places: in the "Amount still owed" text (both while the credit is locked and unlocked) and in the amount field, readonly, of the confirmation form, which updates when the selected payout method changes. See Steps 3-4 above.

### Operational note: dev and test share the same DB and Redis cache

`test/conftest.py` restores the entire DB at the end of the pytest session, but a test that mutates a fee `AppSetting` (e.g. `FEE_WIRE_OUT_PERCENT`) still leaves the `SettingsService` Redis cache holding the last value written during the run, unless it is explicitly invalidated after the restore - and on this environment development and the test DB **are the same database and the same Redis** (see `README_EN.md`, "Automated tests" section). If a fee calculation seems to use different values than those visible in `/admin/settings` (which always reads the DB directly, never the cache), that is suspect number one, not the logic of `_draw_from_wallet`.

---

## Historical report

Page: **`/admin/reports/refunds`** (permission `finance.refund`, `refunds_report()` in `app/blueprints/admin/finance.py`).

Reads **a single source**: `CreditLedgerEntry` with `entry_type='cash_refund'`, i.e. every confirmation made from the `/admin/queue/refunds` queue. The "reference" is no longer an order or room request but the user's profile (`source_label`/`source_url` point to `admin.user_detail_profile`). The old `RefundRecord` table, the pre-cutover historical source, was removed on 2026-08-09: there is no longer any union with historical data, and in development that history was only test data anyway.

The report shows, on rows joined and sorted by date:
- Filter by method (wire transfer/cash/Stripe chargeback/PayPal chargeback)
- Filter by period (from date / to date)
- Total refunded in the filtered period
- Total per individual method (amount + count)
- Detail table: confirmation date, reference, method, amount, transaction code, note, staff who confirmed

No charts on this page, just a table and aggregated totals: deliberately simple, expandable later if a real need emerges.

---

## What it does NOT do

- **Does not automate** any actual chargeback on Stripe/PayPal: it is always staff who carries out the refund outside the system, the system only *records it* here afterward.
- **No longer works at the individual order or room request level** - since the Task 5 cutover, the actual cash refund works on the user's aggregated credit balance, summing all sources (order cancellations, room reductions, etc.). It does still support partial withdrawal of the aggregated balance, though: it is not all-or-nothing.
- **No longer blocks room changes** - unlike the first version, a nights/type reduction is always applied immediately; the refund of the amount owed is decoupled and follows its own timeline in the credit queue.
- **Never applies a payout fee (OUT) to Stripe/PayPal by default** - only the wire transfer has one configured by default, because it is the only gateway with a real payout cost for the association (see "Deferred fee" above). Since 2026-08-09 the collection fee (IN) and, if configured, the payout fee (OUT) **are genuinely subtracted** from the amount paid out, no longer just an informational estimate in a note as in earlier versions of this document.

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

The old `RefundRecord.source_type`/`source_id` (removed, see above) used a type/id pair instead of separate direct foreign keys, to stay a single table reusable both for generic orders and for the two room requests. The same unification principle is today taken further by `CreditLedgerEntry`, which doesn't even distinguish by source at the schema level (only by `entry_type`): the source of truth is the per-user balance, not the individual event that generated it.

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

See also [`README-NOTIFICATIONS_EN.md`](README-NOTIFICATIONS_EN.md) for the general behavior of in-app notifications, and [`README-ROOMS_EN.md`](README-ROOMS_EN.md) for the full context of the rooms workflow. For residual credit on the user side - the `/orders/credit` page, IBAN/PayPal preference, consumption on new orders - see the `CreditLedgerEntry`/`RefundLock` models and `app/blueprints/portal/portal_orders.py`: there is not yet a dedicated README for the credit system, this document only covers the "cash withdrawal" side managed by staff.
