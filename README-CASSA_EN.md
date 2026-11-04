# Touch POS cash register

## Purpose

Touch interface for sales at the till during events: the operator selects the customer (search or scan of the personal badge QR) and the event, builds a cart with buttons (membership, tickets, options, gadgets, upgrades, donations) and charges by cash, bank transfer or card (Stripe QR). It replaces the old single-line manual transaction (`/admin/finance/create_transaction` now serves the new till; the `stripe_pos_*` routes are removed).

## Access and permission

- Page: `/admin/finance/create_transaction` (template `admin/pos_transaction.html`, JS `static/js/admin/pos.js`, CSS `static/css/admin/pos.css`).
- Every route requires `@permission_required('finance.create')`. No new permission slug.

## Operator flow

1. Customer: search by name, username, email, membership no. or order code, or "Scan badge" (personal badge QR, resolved through `UserProfile.id_member`).
2. Event (or "No event" for membership, global gadgets, donations). During an event's dates (`get_event_for_date` window: from `EVENT_TRANSACTION_DAYS_BEFORE` days before to `EVENT_TRANSACTION_DAYS_AFTER` after) the selector starts on the current event; on other days it starts empty and the choice is mandatory. The list only contains active, not yet ended events (plus the preselected current event, also in the days after its end).
3. Buttons: the catalogue is generated server-side (`pos_catalog`); prices never come from the client. The only free amount is the donation (> 0, max 2 decimals, max 10000). Compact solid-colour buttons: tickets and upgrades use the tier colour (`tier_color_for_name`, same table as the portal: Super Sponsor yellow, Sponsor orange, Exclusive purple, otherwise green), membership blue, options cyan, gadgets teal, donation pink. Below `LOW_STOCK_WARNING_THRESHOLD` the button turns red with white text and a "last N" note ("last one" when one is left); a sold-out item is grey and not clickable, with no label.
4. Cart, payment method, CHARGE (below the cart, same width; on wide screens cart and CHARGE stay fixed below the navbar, on phones CHARGE is fixed at the bottom of the screen).
5. Outcome: receipts sent by email (and Telegram if linked), "Badge to be reprinted" warning when needed.

Changing customer/event with a non-empty cart empties the cart after confirmation. While the catalogue loads, the grid and CHARGE are disabled; a response arriving after a newer customer/event change is discarded. Network errors on search, catalogue and charge show "Communication error, please try again.".

## Rules

- Tickets require membership: if not active, the fee (`MEMBERSHIP_FEE`) is added automatically. If the fee paid today would not cover the event duration (`calendar` mode), renewal is only possible from the new year and the sale is rejected.
- A fee for a member whose membership is already valid (for the selected event, or today without event) is rejected ("Membership already valid: no fee needed."); the membership tile is disabled.
- At most 1 ticket per customer and event (also when an active order already exists).
- A tier outside the online sale period is sellable only after explicit operator confirmation (`confirm_out_of_window`).
- An upgrade at the till requires an already paid ticket; allowed also after the event has started and after check-in (`pos_mode=True` lifts the "event started" and "already checked-in" blocks; only "event ended" blocks). In those cases the outcome shows the "Badge to be reprinted" warning. Order type `ticket_tier_change`, no balance-adjustment email.
- Event options and gadgets require a ticket in the same cart or an already paid one. With an already paid ticket they go in an accessory order (`extra_badge_fee`, attached to the ticket via `attach_order_to_active_ticket`); with a new ticket in the ticket's own order. Gadgets bundled in a tier with variants ask for the variant.
- Donations: own order with own receipt, never linked to other orders. With an event: `order_kind='extra_badge_fee'` + `event_id` (counts in event stats, never blocks a ticket purchase). Without event: `standard`, `event_id` NULL.
- The event's `requires_approval` is ignored: orders start as `pending_payment`.
- **Residual credit is never used** (`credit_applied = 0.0`).
- Idempotency: every checkout carries a one-time token (`_new_pos_token`); a double submit returns "Operation already submitted or expired". The donation "Add" button is disabled on the first tap.
- Till orders on the user side: an order with `pos_sale_uid` cannot be paid, have its method changed or (until paid) be cancelled from the user portal (`pay_order_retry`, `choose_payment_method`, `change_payment_method`, `update_payment_method`, `cancel_order`): flash "This order was created at the cash desk…" and redirect to the order detail. Till orders already paid follow the normal cancellation rules. Coupons: `order_apply_coupon` refuses applying or removing a coupon on any order with `pos_sale_uid` (the total is the one rung up at the till and on the already issued Stripe QR), and the order page hides the "Have a discount code?" form.

## Order structure of a sale

All orders of a sale start as `pending_payment` with the same `Order.pos_sale_uid`, the same `Order.pos_operator_id` (logged-in operator, never cleared, even for orders later cancelled) and the same `payment_method`. They are created in this order, so the root is always the lowest id:

| # | Order | `order_kind` | `event_id` | Notes |
|---|-------|--------------|------------|-------|
| 1 | Membership | `standard` | NULL | root if present |
| 2 | New ticket (+ event options/gadgets) | `standard` | event | child of the membership order (`linked_order_id`/`order_path`), else root |
| 3 | Event accessories on an already paid ticket | `extra_badge_fee` | event | attached to the ticket |
| 4 | Tier upgrade | `ticket_tier_change` | event | created by `request_tier_change`, attached to the ticket |
| 5 | Gadgets without event | `standard` | NULL | standalone |
| 6 | Donation | `extra_badge_fee` (with event) / `standard` (without) | event / NULL | standalone, own receipt |

`finalize_pos_sale(root, txn)` finalizes the root (which pays its descendants) and then every other still-pending order of the sale, each with its own receipt through `_finalize_successful_payment(..., notify_telegram=False, fixed_fee_already_charged=True)`; it sends a single summary Telegram message, only if the call actually paid at least one order. Receipts are still issued only by `_finalize_successful_payment`.

Gateway fee: one gateway movement for the whole sale, so the fixed component (e.g. `FEE_STRIPE_IN_FIXED`) is recorded on the root only; the other orders record only the percentage part (`fixed_fee_already_charged=True` → `compute_gateway_fee*(…, is_unified_child=True)`).

Closing interrupted halfway (root `paid`, other orders still `pending_payment`): `complete_pos_sale_leftovers(root)` completes them with the transaction of the root's receipt (or `POS-<pos_sale_uid>`), never cancelling them. Called by Stripe polling, the Stripe webhook and the cron (Task 5b). If a cash/bank-transfer close raises an error, the route rolls back, sends a staff alert with the sale uid and answers JSON 500 `{error, new_token, pos_sale_uid}`.

Row locks: every re-read under lock (`_pos_locked_root`, cash/bank-transfer close, the `finalize_pos_sale` loop, `expire_stale_pos_sales`) uses `with_for_update().populate_existing()`; otherwise SQLAlchemy's identity map would return the state read before the lock.

Transaction codes: root `POS-CONTANTI-<uid>` / `POS-BONIFICO-<uid>` / Stripe `payment_intent`; every other order `<txn>-<order_uid>`.

Each sale and cancellation is written to the staff action log (`pos.sale` / `pos.cancel`).

## Payments

- Cash / Bank transfer: finalized right after creation (`finalize_pos_sale`).
- Card (Stripe QR): `create_pos_stripe_checkout(root)` creates a Checkout Session with `client_reference_id` = root `order_uid` and amount = sum of the sale's orders (server-side), expiring after 31 minutes (Stripe rejects < 30). The QR encodes the session URL.
  - Polling: the till polls `GET /admin/finance/pos/stripe_status/<uid>` (`check_pos_stripe_payment`); transient errors do not raise staff alerts. Session `paid` → finalization; `expired` → cancellation.
  - Webhook: `portal_webhooks.py` recognizes `order.pos_sale_uid`, recomputes the expected amount with `pos_sale_total` and closes with `finalize_pos_sale` (`with_for_update()` on the root and re-check of `pending_payment`).
  - Reconciliation: polling, webhook and cron converge on the same finalizer; a sale already paid on Stripe is finalized, never cancelled.
- `cancel_pos_sale` never cancels a card sale whose Stripe state cannot be verified (`PosGatewayError`): the till shows an error, the sale stays pending and the cron retries.
- `cancel_pos_sale` on a root no longer `pending_payment` touches nothing, for every method: returns `paid` if paid, `cancelled` otherwise.
- "Resume QR" reopens the QR of a pending sale with the correct url and amount.

## Pending sales and expiry

- "Pending sales" list for the operator (`pending_pos_sales`).
- Manual cancellation: `POST /admin/finance/pos/cancel/<uid>`.
- Cron Task 5b (`expire_stale_pos_sales`): cancels pending sales older than `POS_STALE_MINUTES = 40`, after checking the Stripe state; if the root is already paid it completes the orders still pending. The cron runs hourly: practical bound <= 100 minutes.
- The time shown in the "Pending sales" list is in the `APP_TIMEZONE` time zone (`utc_naive_to_local_naive`).
- Till sales are excluded from payment reminders (Task 4) and from the automatic order timeout (Task 5).

## `MEMBERSHIP_FEE` setting

`AppSetting` (default `10.00`), seeded by `init-setup.py`/`upgrade-db.py`. Used by the shop, the till and the event page membership card (`event_detail.html`, variable `membership_fee`) for the membership fee (previously a fixed 10 euros).

## Migration

`c4f1a9d2e7b3`: `orders.pos_sale_uid` and `orders.pos_operator_id`. Apply with `python upgrade-db.py`; restart both `connet_web` and `connet_worker`; recompile the `.mo` files.

## Routes and files

| Route (`/admin/finance/pos/...`) | Method | Function |
|---|---|---|
| `users` | GET | customer search |
| `user/<id_member>` | GET | customer from badge QR |
| `catalog` | GET | button catalogue for customer+event |
| `checkout` | POST | creates and (cash/transfer) closes the sale, or creates the card QR |
| `stripe_status/<uid>` | GET | Stripe polling |
| `cancel/<uid>` | POST | cancels a pending sale |

- Service: `app/services/pos_service.py` (catalogue, validation, sale creation, finalization, Stripe, cancellation, expiry).
- Routes: `app/blueprints/admin/finance.py`.
- Tier change in till mode: `request_tier_change(..., pos_mode=True)` (during the event, out-of-window tiers, no balance-adjustment email).
- Cron: `app/cron.py` Task 5b.

## Tests

`test/test_pos_catalog.py`, `test_pos_sale.py`, `test_pos_upgrade.py`, `test_pos_finalizer.py`, `test_pos_stripe.py`, `test_pos_routes.py`, `test_pos_cron.py`, `test_pos_order_columns.py`, `test_tier_change_pos_mode.py`, `test_membership_fee_setting.py`.
