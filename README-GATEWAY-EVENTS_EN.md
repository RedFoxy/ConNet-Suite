# Payment gateway events (Stripe and PayPal)

*[Leggi in italiano](README-EVENTI-GATEWAY.md)*

Automatic handling of what happens on Stripe and PayPal **after** a payment: refunds, reversals, disputes, fraud warnings, failed refunds. Since v1.53.0.

Code: `app/services/gateway_events_service.py` (logic), `app/blueprints/portal/portal_webhooks.py` (`process_stripe_event`, `process_paypal_event`), `app/cron.py` (Task 11).

## Contents

1. [Rules](#rules)
2. [Handled events](#handled-events)
3. [Order suspension](#order-suspension)
4. [Automatic cancellation](#automatic-cancellation)
5. [Idempotency](#idempotency)
6. [Daily check](#daily-check)
7. [PayPal access token and signature verification (v1.135.0)](#paypal-access-token-and-signature-verification-v11350)
8. [Webhook configuration](#webhook-configuration)
9. [Database models](#database-models)

## Rules

| Situation | Money | Action |
|---|---|---|
| Dispute opened, fraud warning | Held or at risk | Order and linked orders **suspended**, urgent staff alert, user notified |
| Dispute closed in the association's favour | Kept | Suspension removed, staff alert, user notified |
| Full refund, reversal, dispute lost | Returned | Order and linked orders **cancelled**, no credit for the part refunded by the gateway |
| Partial refund | Partly returned | Alert and note only: staff decide |
| Failed refund (Stripe) | Not returned | Alert: the payer must be refunded another way |
| Payment denied (PayPal, order still unpaid) | Never taken | Rooms released, user told to retry |
| Payment taken for an inactive order (e.g. cancelled by the cron on timeout while the user was paying) | Taken | Alert: reactivate the order or refund |
| Payment taken for an order **already paid** with another transaction (two tabs, pending PayPal capture closed after a card payment) | Taken twice | Note on the order + staff alert: refund the second payment from the gateway (since 02/10/2026, `alert_possible_double_charge`) |

Every event appends a timestamped line to `Order.admin_notes` and sends `send_staff_alert` (email and Telegram) plus the `staff_gateway_payment_event` in-app notification to holders of `finance.refund`.

## Handled events

| Stripe | PayPal | Effect |
|---|---|---|
| `checkout.session.completed` | `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED` | Payment confirmation (see README-SECURITY_EN.md) |
| `charge.refunded` (`refunded: true`) | `PAYMENT.CAPTURE.REFUNDED` (capture `REFUNDED`) | Cancellation |
| `charge.refunded` (`refunded: false`) | `PAYMENT.CAPTURE.REFUNDED` (capture `PARTIALLY_REFUNDED`) | Alert |
| — | `PAYMENT.CAPTURE.REVERSED` | Cancellation |
| — | `PAYMENT.CAPTURE.DENIED` | Alert; if `pending_payment`, rooms released and `payment_denied` notification |
| `charge.dispute.created` | `CUSTOMER.DISPUTE.CREATED` | Suspension (`dispute`) |
| — | `CUSTOMER.DISPUTE.UPDATED` | Alert with the new status |
| `charge.dispute.closed` `won`/`warning_closed` | `CUSTOMER.DISPUTE.RESOLVED` (other outcomes) | Suspension removed |
| `charge.dispute.closed` `lost` | `CUSTOMER.DISPUTE.RESOLVED` `RESOLVED_BUYER_FAVOUR`/`ACCEPTED` | Cancellation |
| `radar.early_fraud_warning.created` | — | Suspension (`fraud_warning`) |
| `charge.refund.updated` / `refund.updated` / `refund.failed` with `status: failed` | — | Alert |

Resolving the portal order:
- Stripe: `payment_intent` → `Receipt.transaction_code`, or `Order.transaction_code` for pass-through-only orders without a receipt (since v1.112.0, see README-PASS-THROUGH_EN.md); for rooms, the Checkout Session with that `payment_intent` → `client_reference_id`. For a fraud warning without `payment_intent`, via the `charge`.
- PayPal: capture (`get_capture`) → `supplementary_data.related_ids.order_id` → PayPal order (`get_order`) → `purchase_units[0].reference_id`. Disputes: `disputed_transactions[0].seller_transaction_id` is the capture.

Gateway API error during processing: HTTP 500, the gateway retries.

## Order suspension

Fields `Order.payment_hold_reason` (`dispute`, `fraud_warning`, `refund_unresolved`), `payment_hold_ref`, `payment_hold_at`, set on the order and on every non-cancelled descendant.

`Order.payment_hold_user_id` is **the payer** (`get_receipt_owner_user_id`): after a ticket transfer it is not the current holder. `User.has_payment_hold` is true when the user is the payer of a suspended `paid`/`pending_cancellation` order. Effects for the payer:
- purchases and payments: `process_payment`, `choose_payment_method` and `pay_order_retry` redirect to the order list; the `no_payment_hold` decorator covers the routes that can complete with credit alone (`buy_room_confirm`, `buy_membership_only`, post-sale badges `api_add_post_sale_badge`/`api_add_paid_fursuit_badge`, room cancellation `create_cancellation_route`);
- changes: `request_tier_change`, `request_option_removal`, `request_gadget_quantity_reduction` (non-staff), `create_date_change_request` and `create_type_change_request` refuse the request (Telegram bot included); room cancellation from Telegram is refused;
- ticket transfer: `can_transfer_order` refuses it (also when a transfer requested earlier is executed);
- cancellation with credit or refund: `Order.can_be_cancelled` is false on suspended orders; staff cannot accept the refund request (`process_refund`) or cancel from the order detail (`cancel_order`, `change_status` to cancelled, `resolve_tier_and_cancel`) while the suspension is active: the credit would add up to the refund of a lost dispute.

Check-in: `checkin_perform` refuses check-in if the order itself is suspended (even when transferred: the ticket is no longer valid) or if the holder has a disputed payment; the check-in screen shows "DISPUTED PAYMENT". A banner also appears in the user's and the admin order detail.

The new holder of a transferred ticket is not blocked from purchases; the suspension notification goes to the payer. The user can still log in and see their orders.

Removal: automatic when the dispute is closed in the association's favour; manual with the "Remove suspension" button in the admin order detail (permission `finance.refund`, action `release_payment_hold`, audit `order.payment_hold_released`). The release always starts from the root of the tree (`order_path`), even when triggered from a child order. A Stripe fraud warning has no closing event: it is removed by hand, or by the outcome of the dispute that follows (a later fraud warning does not replace the reference of an open dispute; closing a dispute also removes fraud-warning suspensions).

Webhooks can arrive out of order: when a dispute is opened the current status is re-read (`stripe.Dispute.retrieve`, `GET /v1/customer/disputes/{id}`): if it is already closed, no suspension is applied (alert only).

Dispute on an **already cancelled** order: if the order had really been paid (`was_genuinely_paid`: credit was issued with the cancellation), the hold is written on the cancelled order anyway and `User.has_payment_hold` (which since 02/10/2026 ignores the order status) blocks purchases, credit and refunds until the dispute is closed; the user gets the "Credit suspended" notification. If the dispute is won the hold is lifted automatically; if it is lost (money returned to the payer) it stays until staff records the refund of the credit and lifts it by hand from the order detail. A cancelled order that was **never paid** only produces an alert.

## Automatic cancellation

`cancel_for_returned_funds` calls `cancel_order_cascade(order, force=True, externally_refunded_order_ids=...)`:
- it cancels the order and every descendant (rooms, unified children, gadgets, badges...), releasing rooms/coupons, voiding receipts, recalculating membership and promoting the waiting list, like an admin cancellation;
- it **does not generate credit** for orders paid with the refunded transaction (`orders_paid_by_transaction`): the order itself, children with a `<txn>-CHILD` receipt, and rooms paid together (included while the sum stays within the captured amount);
- it generates normal credit for descendants paid separately with another transaction;
- it always returns any residual credit used to pay (the gateway refunds only its own part).

If automatic cancellation is not possible (`TicketTierChangeAlreadyExecutedError`), the order is suspended with reason `refund_unresolved` and staff cancel it by hand; the event stays recorded (`_restore_pending_gateway_events`), so the daily check does not replay it.

Credit issued earlier for reductions on the refunded orders (tier change, options, gadgets, room nights) is not reversed automatically; the staff alert shows the amount to check and reverse by hand if not yet spent or refunded.

PayPal `CUSTOMER.DISPUTE.RESOLVED` in the payer's favour cancels only if the capture is `REFUNDED`/`REVERSED`; with a partial or not-yet-recorded refund it only raises an alert and the suspension stays. Transferred ticket: it is cancelled anyway (the payment no longer exists) and the alert says so. Already cancelled order: alert only (if the gateway refund matches credit already issued, record it as a paid-out refund, see README-REFUNDS_EN.md); if the order carries a hold (dispute opened after the cancellation) it is kept and the alert asks to reverse the credit before lifting it.

The user receives the `order_cancelled_gateway_refund` notification (not the standard cancellation email, which would mention credit).

## Idempotency

Table `payment_gateway_events` (`PaymentGatewayEvent`), unique constraint on `(gateway, event_ref)`. `record_gateway_event` stores the event in the same transaction as the action: a repeated webhook, or the same event found again by the daily check, is not applied twice; if the action fails the event stays pending. References used: charge/dispute/refund/capture id with a per-type suffix (e.g. `dp_123:created`, `dp_123:closed`, `ch_1:refunded:5000`).

## Daily check

Cron Task 11, once a day (`cache.add('cron:reconcile_gateways', …, 23h)`), `reconcile_gateways(days=3)`:
- Stripe: `stripe.Event.list` for the last 3 days and the handled types (events exist on Stripe regardless of the webhook, for 30 days), processed in chronological order through `process_stripe_event`. It also recovers card payments that only the missing webhook (`checkout.session.completed`) would have confirmed.
- PayPal: `GET /v1/notifications/webhooks-events` for the last 3 days, processed through `process_paypal_event` (a `CHECKOUT.ORDER.APPROVED` found again is captured only if the order still has `payment_method == 'PayPal'`); in addition, for active PayPal orders with a receipt from the last 60 days and, since v1.112.0, for pass-through-only orders without a receipt (from the order's `transaction_code`, `_paypal_scan_targets`; never `-CHILD` children nor rooms), the capture is read: `REFUNDED`/`REVERSED` → cancellation (safety net independent of webhooks). Cap `PAYPAL_SCAN_MAX` (300) for each of the two sources, most recent first (receipts by `created_at`, receipt-less orders by `updated_at`); for receipt-less orders the cap applies after the "pass-through only" filter (v1.116.2).
- Errors: reported among the cron's non-blocking warnings.

Events read from the APIs skip signature verification: they come from an authenticated call made by the portal to the gateway.

## PayPal access token and signature verification (v1.135.0)

`PayPalService` (`app/payments.py`) keeps the access token on the instance: `get_access_token` (alias `_access_token`) requests it once and reuses it until `expires_in - 60 s`; if it has expired, or a call answers 401, it requests a new one and repeats the call once (`_authed`). No cross-process or module-level cache. Token not obtained: `None` and a staff alert. The token request has an 8 s timeout.

Webhook signature verification is `PayPalService.verify_webhook_signature(headers, body, webhook_id)` (`/v1/notifications/verify-webhook-signature` call): an invalid signature answers 400, a verification error or token not obtainable answers 500, in both cases with no processing. `process_paypal_event(..., service=None)` receives the webhook's instance; `_reconcile_paypal` uses a single one for the whole cycle.

## Webhook configuration

**Stripe** (Developers → Webhooks, separate for test and live mode), endpoint `https://<domain>/_stripe/webhook/`, `whsec_…` secret in `STRIPE_WEBHOOK_SECRET`:
- `checkout.session.completed`
- `charge.refunded`
- `charge.dispute.created`, `charge.dispute.closed`
- `radar.early_fraud_warning.created`
- `charge.refund.updated`

**PayPal** (REST app, separate for sandbox and live), endpoint `https://<domain>/_paypal/webhook/`, Webhook ID in `PAYPAL_WEBHOOK_ID`:
- `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED`
- `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.CAPTURE.REVERSED`, `PAYMENT.CAPTURE.DENIED`
- `CUSTOMER.DISPUTE.CREATED`, `CUSTOMER.DISPUTE.UPDATED`, `CUSTOMER.DISPUTE.RESOLVED`

Other subscribed events are ignored (200 response).

## Database models

- `orders.payment_hold_reason` / `payment_hold_ref` / `payment_hold_at` / `payment_hold_user_id` (FK `users`) (migration `e1a3c707b054`).
- `payment_gateway_events`: `gateway`, `event_ref`, `kind`, `order_id` (FK `ON DELETE SET NULL`), `created_at`.
