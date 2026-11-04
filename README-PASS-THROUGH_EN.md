# Pass-through ("partita di giro"): options, gadgets and rooms

Money collected by the association on behalf of third parties (hotels, venues, suppliers) and to be forwarded to them: it is not association revenue. Since v1.112.0 the rule also covers options and gadgets set to "Escluso (partita di giro)" (Excluded, pass-through), not only rooms.

Italian version: [`README-PARTITA-DI-GIRO.md`](README-PARTITA-DI-GIRO.md). Spec: `docs/superpowers/specs/2026-10-17-partita-di-giro-opzioni-gadget-design.md`.

## Single rule

Module `app/services/pass_through.py`, imported by RUNTS, receipts and income-stats. An order row (`OrderItem`) is pass-through if any of:

1. the order has `order_kind` in `Order.NON_REVENUE_ORDER_KINDS` (room stays and room settlements);
2. it has a `RuntsIncomeOverride` with no line ("Escludi (partita di giro)" in the report). With an override to an income line the row is never pass-through, whatever the catalogue says. Since v1.148.0 the override applies to RUNTS, receipts and income-stats; without an override, points 3 and 4 apply;
3. it has `option_id` and the linked `EventOption` has `runts_line_id` NULL;
4. it has `gadget_id` and the linked `Gadget` has `runts_line_id` NULL (variants and ticket-bundled gadgets inherit from the gadget).

Detection only through the `option_id`/`gadget_id` link, never from the description text: historical description-only rows (Back2Fun, event 1) remain association revenue.

| Function | Returns |
| --- | --- |
| `is_pass_through_item(item)` | True if the row is pass-through (does not check `is_void`) |
| `pass_through_items(order)` | Live (`is_void` False) pass-through rows |
| `pass_through_total(order)` | Sum of pass-through rows; the whole `total_amount` for room orders |
| `is_pass_through_only(order)` | True for room orders, or when there is at least one live non-bundle row and every live non-bundle row is pass-through (a bundle-only order is not) |
| `receipt_amount(order)` | `total_amount` minus `pass_through_total`, never negative; 0 for room orders |

Setting: "Classificazione RUNTS" menu of options (`admin/event_detail/shop.html`) and gadgets (`admin/gadgets/list.html`), empty entry "Escluso (partita di giro)". A new option starts preselected on the general-rule line (`RuntsCategoryMapping` for `item_type='option'`, `_default_option_runts_line_id` in `admin/events.py`); "Excluded" must be chosen explicitly. Existing options are not changed.

## RUNTS (Model D)

`get_effective_line` (`app/runts_report_service.py`): an option or gadget linked with `runts_line_id` NULL → `None` (excluded), with no fallback to the general rule per `item_type`. The fallback remains only for rows not linked to the catalog. `RuntsIncomeOverride` (single-row exception) keeps priority. Closed fiscal years unchanged (`frozen_income_snapshot`).

Per-row override (since v1.148.0): `runts_override`, `runts_override_bulk` and `runts_override_remove` (`admin/runts.py`) record which rows are pass-through before the change and, after the commit, reissue with `reissue_receipt_snapshot` the live receipt of every `paid` order where a row moved into or out of pass-through (same payment date). If the order is left pass-through only, the receipt is voided with no replacement. Orders of events that have already ended (`end_date` in the past) are not reissued: the receipt already handed over stays, and the override changes RUNTS only (a notice gives the count). Not reissued, and listed to staff as "to check": GDPR-anonymised users and receipts without `payment_date`, as in the reissue script. Closed fiscal years stay locked as before. The owning year is read from the live receipt, or from the latest one if the order no longer has one.

## Receipts

- `Receipt.set_items_snapshot` skips pass-through rows; `Receipt.total_amount = receipt_amount(order)`.
- Coupon on an order with pass-through rows: the discount applies first to the association's part and never beyond it (coupon row capped at the total of the receipt rows, receipt never negative).
- `generate_receipt_for_order` returns `None` for `is_pass_through_only` orders (no receipt, like rooms).
- `receipt_payment_label`: residual credit is considered spent first on the association's part ("Credito Residuo" when `credit_applied >= receipt_amount`).
- Method/total correction from the admin order detail: `order.receipt.total_amount = receipt_amount(order)`.

### Proof of payment without a receipt

`was_genuinely_paid` (`credit_service.py`): for non-room orders (and not tier-change settlements) the proof is the receipt (voided ones included) or `order.transaction_code`, written by `_finalize_successful_payment` on every finalized order. `transaction_code` counts for any order, not only `is_pass_through_only` ones: that rule is recomputed from the current `runts_line_id`, and a later reclassification of the option would otherwise drop the proof of payment of a receipt-less dinner-only order. Cancellations, credit and refunds therefore treat a dinner-only order as paid. Refund/credit amounts are still computed on `order.total_amount` (what the user paid, pass-through included).

Receipt download (order detail, tickets, admin user detail, order email attachment): only with a live receipt (`order.live_receipt`). A dinner-only order whose receipt was voided by the script stays paid but shows no "Scarica Ricevuta" button.

Voiding a row (`void_order_item_and_reissue_receipt`): for a pass-through row of an order with a receipt only `order.total_amount` is lowered, without voiding and reissuing the receipt (which does not contain the row), provided the receipt total equals `receipt_amount(order)`; otherwise (historical receipt that included the row) it is reissued as for any other row.

Admin order detail (`update_payment_method`): the transaction ID can be entered or changed only on `paid` or `pending_cancellation` orders. On an unpaid order it would count as proof of payment and generate credit on cancellation.

Staff cart checkout (`user_cart_checkout`, `admin/users.py`): order rows copy `option_id`, `gadget_id`, `variant_id` and `is_ticket_bundle` like the user checkout, so the rule also applies to staff-created orders.

### Gateway events

- Stripe/PayPal order lookup: `Order.transaction_code` also for orders without a receipt, receipt as fallback for historical orders.
- Daily PayPal check (`_paypal_scan_targets`): besides active PayPal orders with a receipt from the last 60 days (filtered on `Receipt.created_at`), also active PayPal orders without a receipt that are `is_pass_through_only` (from the order's `transaction_code`). For these the window is measured on `Order.updated_at`, updated by payment finalization (with `created_at` as fallback): an old order paid recently is still checked. Never `-CHILD` children nor rooms. See [`README-GATEWAY-EVENTS_EN.md`](README-GATEWAY-EVENTS_EN.md).
- `orders_paid_by_transaction`: a unified child without a receipt is selected through its `transaction_code`.

## Income statistics (`/admin/finance/income-stats`)

- Gross, net (minus fees), "paid with credit" and per-gateway flows include all money that went through, room orders included (previously excluded). Fees are the ones frozen on `Order.gateway_fee_amount`; unified children (`-CHILD`, read from `Order.transaction_code` with receipt fallback) do not count as a transaction.
- Summary on two flex rows (`.ee-fin-tiles-row`, tiles fill the row): 1) Gross income, Net, Residual credit spent (users' credit used to pay, already included in gross), Membership fees; 2) Net excluding pass-through (net − pass-through), "Partita di giro" (share of gross to be forwarded to venues and suppliers, `stats['pass_through_total']`), Total fees (gross − net, listing the payment methods with fees).
- Cash flows in flex (`.ee-fin-gateways`): payment-method boxes fill the row. Each method's gross is only what went through that method (total − `credit_applied`); the part paid with residual credit goes to the "Credito" box (no fees). Fees remain those recorded on the order.
- "Credito da restituire" (second row, before Total fees): sum of positive `CreditLedgerEntry` balances per user, global (not filtered by event/period).
- Every summary tile has an explanatory tooltip (`stat_tile(..., tooltip=...)`, `title` attribute).
- Transaction search (`admin.search_transactions`): summary always shown over all filter results (`summary`: transactions found, total amount, paid with count and amount).
- Extra badges: a row in the "Merchandising & Gadget" table (transaction search on "Supplemento Badge"), no longer a separate tile.
- "Partita di giro" box in the details: Rooms (stays and settlements, row without a link to the transaction search), Options (per option), Other (gadgets), with quantity, amount and total. The same rows do not appear under "Opzioni Extra" / "Merchandising & Gadget". Voided rows excluded.
- The expense/income report (`_compute_event_net_income`) still excludes room orders: unchanged.

## Reissuing already-issued receipts

One-off script `connet-suite/reissue_pass_through_receipts.py`.

| Command | Effect |
| --- | --- |
| `docker exec connet_web python reissue_pass_through_receipts.py` | Dry run: list only, no changes |
| `docker exec connet_web python reissue_pass_through_receipts.py --apply` | Voids and reissues |

- Criterion: live receipt whose order has at least one live row linked to an option/gadget with `runts_line_id` NULL still present in `items_snapshot` (description + row total match, counting ordinary rows with the same key). After reissue the row is no longer in the snapshot: a second run finds nothing (idempotent).
- Reissue through `reissue_receipt_snapshot`: old receipt `is_void` (reason "Ricevuta riemessa senza le voci di partita di giro"), new receipt with the current year's progressive number and the same `payment_date`.
- Pass-through-only order: receipt voided, no new receipt ("annullata, nessuna nuova ricevuta (solo partita di giro)").
- Skipped and listed: orders not `paid`, GDPR-anonymized users (`User.is_gdpr_anonymized`: the original receipt stays the legal record), receipts without `payment_date`, receipts whose payment date falls in a closed RUNTS year.
- Listed as `VERIFICARE`, never reissued: live receipts of paid orders with pass-through rows not recognized in the snapshot but with `total_amount` different from `receipt_amount(order)`.
- The new receipt takes the recipient from the user's current profile (same as `reissue_receipt_snapshot` on a tier change).
- Output per row: receipt number, order, user, old → new amount. No email to the user: the new receipt is downloadable from their orders.
- Description-only rows (no `option_id`/`gadget_id`) never considered.

Deploy: DB backup → deploy → `pybabel compile` and restart of web, worker and worker_high (`docker compose up -d --force-recreate web worker worker_high`) → dry run → check the list → `--apply`.

Tests: `test/test_pass_through_rule.py`, `test/test_runts_pass_through_options.py`, `test/test_receipt_pass_through.py`, `test/test_option_default_runts_line.py`, `test/test_income_stats_pass_through.py`, `test/test_reissue_pass_through_receipts.py`, `test/test_pass_through_final_review_fixes.py`.
