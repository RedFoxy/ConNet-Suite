# Ticket transfer between users

*[Leggi in italiano](README-CESSIONE-BIGLIETTO.md)*

Transfer of the holder of an already-paid "pure ticket" order from user A to another user B
already registered on the portal. No money exchange goes through the platform.

Code: `app/ticket_transfer_service.py`, `app/blueprints/portal/portal_tickets.py` (7 routes,
including `transfer_ticket_search_live` for recipient autocomplete),
`app/blueprints/admin/dashboard.py` (2 routes + dashboard card, `admin/queues/ticket_transfers.html`
with direct links to the order/profiles), model `TicketOwnershipTransfer` (`app/models/order.py`,
together with `Order.was_ticket_transferred`/`Order.completed_ticket_transfer`), cron task 10
(`app/cron.py`). The interaction with order cancellation is in
`app/services/order_cancellation_service.py` (`TicketTransferredCannotCancelError`) and
`app/services/credit_service.py` (`revert_credit_consumption`/`reverse_order_cancellation_credit`).

## Sender-side prerequisites (`can_transfer_order`)

All mandatory, re-evaluated both when the request is created and when it is executed:

- transfer enabled for that event (`EventTicketSettings.ticket_transfer_enabled`, default
  `True` when the event doesn't have a settings row yet);
- the order belongs to the requester;
- `order.status == 'paid'`;
- `order.checked_in_at` is null (check-in not yet performed);
- the event exists and hasn't started yet (`datetime.utcnow() < event.start_date`);
- no non-cancelled row with `item_type` in `BLOCKING_ITEM_TYPES`
  (`room`, `membership`, `extra_badge_fee`, `donation`, `gadget`, `bundle_gadget`, `variant`,
  `bartoken`, `option`; options since 03/10/2026, v1.60.0). Rows with `is_ticket_bundle=True`
  (a gadget included in the tier, not chosen by the user) do not block;
- no active child `Order` with `order_kind` in `ROOM_BLOCKING_ORDER_KINDS`
  (`room_stay`, `room_type_change`, `room_date_change`) or in `ACCESSORY_BLOCKING_ORDER_KINDS`
  (`extra_badge_fee`), checked via `get_order_descendants(order)`. Real bug fixed on
  2026-09-18: a room is never an `OrderItem` on the ticket order, even when bought in the same
  checkout (`_create_room_stay_child_order` always creates a separate child `Order`). The
  `BLOCKING_ITEM_TYPES` check alone could not catch it, so tickets could be transferred while
  a still-active post-purchase room or gadget was linked to them;
- the sender is not in a room for the event (since 03/10/2026, v1.60.0), neither as owner
  nor as active guest (`get_user_room_for_event`): a guest must leave it first. Real bug: after
  the transfer, the previous holder stayed as a guest in someone else's room with no ticket.
  A room given away to another user no longer blocks
  (`room_order_detached_from`, v1.59.2, see README-ROOMS_EN.md);
- no other non-terminal transfer request already open on the same order.

Confirmation email of the executed transfer (`send_ticket_transfer_executed_email`, template `email/ticket_transfer_executed.html`, since 04/10/2026 v1.67.1): sent to the recipient and to the sender, with event, dates, venue, tier, gadgets included in the tier (`_ticket_transfer_details`), order number and from/to. The recipient also gets links to the summary and to the ticket download.

When the transfer is blocked, `transfer_block_actions(order, user)` (since 03/10/2026, v1.61.0) adds a button below the message for each item to cancel: room (event rooms page), options/gadgets on the ticket order (event page, `SELF_REMOVABLE_ITEM_TYPES`), later accessory purchases (`extra_badge_fee`, that order's page), staff contacts only for membership/donation on the ticket order (the badge fee has "Manage badges").

Concurrent requests (v1.144.0): `transfer_ticket_create` takes a lock on the order
(`lock_order`) before its checks, as the bot does, so two requests at once cannot open two
offers. `cancel_ticket_transfer(transfer)` returns `(ok, error)`: it re-reads the offer under a
lock and cancels it only while it is still pending. If the recipient has just accepted, the
transfer stays done and `transfer_ticket_cancel` shows the error.

Other redirects:

- once the transfer request is sent (`transfer_ticket_create`), the sender goes back to the home page;
- the "Your event" page without an active ticket redirects to the events list (`get_current_ticket_order`);
- the received proposals page (`transfers_received`) with no pending proposals redirects to the home page;
- the transfer page, like ticket download, badges and survey, on a cancelled or unpaid order redirects to the home page;
- the rooms page without a valid ticket or membership redirects home instead of returning 404.

There is a single message for an owned or occupied room (`room_block_message`), checked before options/gadgets.

Paid extra badges (since 03/10/2026, v1.66.0): dedicated message and a "Manage badges" button to the Badge page, where deleting them refunds them like options (`release_extra_badge_fee`).

Options and gadgets (since 03/10/2026, v1.62.0): the "Cancel options and gadgets" button opens `portal_tickets.manage_addons` with `?transfer=1`, which shows only the options and gadgets bought with the ticket (options to deselect, gadgets with quantity 0..purchased and "Remove"). Items the user can remove on their own (`addon_self_removable`: reduction enabled for the event and window open) follow the normal rules. The others, in transfer mode only, become queued staff requests (`for_transfer=True`: ignores the setting and the window, always needs approval); outside the transfer they are read-only. When every request is queued, the transfer page shows "waiting for the staff". The same page can also be reached from the order detail.

**No refund of what was paid before the transfer (since 03/10/2026, v1.60.1).** As with transferred rooms, cancelling or reducing anything on a transferred ticket (options, gadgets, tier downgrade, adjustments and accessories created before the transfer) generates no credit for anyone, even when staff does it. `order_reduction_headroom` on an order with `completed_ticket_transfer` only counts tier upgrades paid by the current holder after the transfer, minus reductions already obtained since (`_transferred_order_reduction_headroom`). `issue_order_reduction_credit` never releases the `credit_applied` of whoever transferred it, and `cancel_order_cascade` skips credit for children created before the transfer (`_paid_before_ticket_transfer`). Since 04/10/2026 (v1.67.1) not even the residual credit used to pay for a transferred ticket or room is returned on cancellation: `cancel_order_cascade` skips `revert_credit_consumption` for transferred orders (rule: what has been transferred is never refunded, in any form). The new holder only sees their own child orders (`get_owned_descendants`: order detail, payment reference, payment method change). Test: `test/test_transferred_ticket_no_refund.py`.

## Recipient-side prerequisites (`can_receive_transfer`)

- is not the current holder;
- doesn't already hold a `paid` order with a non-cancelled `ticket` row for the same event
  (shared helper `_has_active_ticket_for_event`);
- has a membership valid at least through `event.end_date`, not just on the date of the
  transfer (`_membership_valid_through`, the same expiry rule used by
  `SettingsService.calculate_membership_expiry`). `event.end_date` is naive-UTC: `.date()` must
  always be derived after converting it to local time with `utc_naive_to_local_naive`
  (`app/utils/timezone.py`). Otherwise an event ending at local midnight (e.g. the evening of
  12/31 in UTC = January 1st local) would use the previous day's date, and a membership that
  expires before the event's real end would pass as valid. Timezone bug fixed in v1.20.8
  (Part 4); it affected validity, not just display.

`evaluate_transfer_recipient(order, to_user)` returns, besides the message, a code (`'self'`,
`'has_ticket'`, `'membership'`, or `None` if eligible). The response route uses it to detect,
without parsing translated strings, the "insufficient membership" case, the only one that
leads to purchasing the membership fee. `can_receive_transfer` delegates to it and keeps the
`(ok, error_message)` signature.

A missing membership does not block creating the request (explicit maintainer decision,
2026-09-18). `transfer_ticket_create` calls `evaluate_transfer_recipient` directly and ignores
the `'membership'` reason (only `'self'` and `'has_ticket'` remain blocking), so A can propose
the ticket to B even without a valid membership. B is directed to purchase the membership fee
only when accepting (`transfer_respond`), never before. `can_receive_transfer`
(all-or-nothing, membership included) remains the full guard in `execute_ticket_transfer`,
run only after acceptance has already checked the membership.

The order of checks in `transfer_respond` is binding: first the request status
(`pending_target_confirmation`), then the recipient's other requirements, last the
membership. With a different order, a user with an expired proposal, or who has meanwhile
bought a ticket for that event, would pay a 10 € membership fee only to find out afterwards
that the transfer could not be accepted.

Recipient search (`find_transfer_candidate(query, exclude_user, event_id)`) returns a list
of candidates (max `MAX_TRANSFER_CANDIDATES` = 10):

| Query | Criterion |
| --- | --- |
| contains `@` | exact match on `User.email` |
| 8 digits | exact match on `UserProfile.id_member` (`is_latest=True`) |
| other | case-insensitive partial match on `User.username` or `UserProfile.public_name` |

The requester and anyone who already has an active ticket for that event are always excluded.
Search never uses `card_token`, which is a secret. The page only shows the public name and
username: the email never goes back to the browser and the choice travels as `candidate_id`.

## State machine (`TicketOwnershipTransfer.status`)

| State | Meaning |
| --- | --- |
| `pending_target_confirmation` | Created by A, awaiting B's response. Initial state. |
| `pending_staff_approval` | B accepted, `ticket_transfer_requires_approval` is enabled for the event. |
| `completed` | Executed: `order.user_id` is now B. |
| `rejected` | Rejected by B, or execution blocked by a revalidation guard. |
| `rejected_by_staff` | Rejected by staff, with a reason in `staff_decision_reason`. |
| `cancelled` | Withdrawn by A (possible in any non-terminal state, even while queued for staff). If B had already accepted (`pending_staff_approval`), B gets the `ticket_transfer_withdrawn` notice (v1.145.0). |
| `expired` | No response from B within `TICKET_TRANSFER_CONFIRMATION_DAYS` (7 days). |

Transitions:

```
pending_target_confirmation --B rejects-------------------> rejected
pending_target_confirmation --A withdraws------------------> cancelled
pending_target_confirmation --cron, 7 days------------------> expired
pending_target_confirmation --B accepts, approval ON-------> pending_staff_approval
pending_target_confirmation --B accepts, approval OFF------> completed | rejected
pending_staff_approval      --A withdraws-------------------> cancelled
pending_staff_approval      --staff rejects------------------> rejected_by_staff
pending_staff_approval      --staff approves-----------------> completed | rejected
```

Approval can end in either `completed` or `rejected` because `execute_ticket_transfer`
re-evaluates the conditions before changing the order: days can pass between creation and
execution of the request (7 days of confirmation window plus a staff queue with no deadline).
Both `can_transfer_order` (order side: event started, check-in performed, order no longer
`paid`, feature disabled) and `can_receive_transfer` (recipient side: duplicate ticket,
expired membership) are re-run. If either fails, the state moves to `rejected` with a reason
notified to A and the order stays unchanged. The request being executed is excluded from the
"a transfer is already in progress" check (`ignore_transfer_id` parameter), otherwise it would
block itself.

## Settings (per-event, `EventTicketSettings`)

Since 2026-09-17 the two settings are no longer global `AppSetting`s but columns of
`EventTicketSettings` (1:1 with `Event`), editable from Admin > Event > Tickets > "Ticket
transfer" section:

| Column | Default | Effect |
| --- | --- | --- |
| `ticket_transfer_enabled` | `True` | At `False` the menu entry disappears for that event and every route/guard rejects. |
| `ticket_transfer_requires_approval` | `True` | At `True`, B's acceptance puts the request in the staff queue instead of executing it immediately. |

When the event doesn't have an `EventTicketSettings` row yet, the column defaults apply
(`True`/`True`). Reads always go through `transfer_enabled_for_event(event)` /
`transfer_requires_staff_approval(event)`, never the raw attribute.

The count of received proposals in the user menu does not depend on the toggle: a proposal
already received stays visible even if staff meanwhile closes transfers for that event.

## Purchasing the membership fee alone

`shop.buy_membership_only` (`POST /events/<event_id>/membership/buy`, login required) creates
or reuses the user's `Cart` for that event, adds a 10.00 € `membership` row to it (never
duplicated) and redirects to `shop.checkout_summary` via `cart_checkout_url`. It is a POST with
a CSRF token because it creates a record: the entry point is a form on the received-proposals
page, never a link. It refuses (flash + redirect, no cart created) when the membership already
covers the event and when the event has already ended.

**Next-year events.** Since v1.101.0 (membership periods, README-MEMBERSHIP-PERIODS_EN.md)
`buy_membership_only` puts the fees missing for the event in the cart (`add_membership_cart_items`).
For a next-year event it is that year's fee, valid from 1 Jan, so the purchase always unblocks
the transfer. The old "renewal only possible from the new year" block
(`membership_purchase_now_covers_event`) has been removed.

**The "membership-only" cart and the rest of checkout.** It is the only cart made of a single
`membership` row, and `_is_membership_only_cart(cart)` (in `app/blueprints/shop/helpers.py`) detects it.
It has two effects in checkout:

- `_check_existing_order_for_event` does not apply to this cart (`checkout_summary`,
  `checkout_payment`): a membership renewal is not a second ticket purchase and must be
  allowed even for someone who already has an order for that event, `waiting_list` included.
  That is exactly the case of someone receiving a transfer for a sold-out event;
- `process_payment` forces `use_credit = False`: the membership fee never draws on residual
  credit and must be paid in full with a real payment. The same rule already applies to the
  ticket+membership cart, and this cart would otherwise have bypassed it.

The separate purchase exists because the normal flow sells the membership fee only together
with a ticket: whoever has to accept a transfer with an expired membership, or one expiring
before the event ends, would have no other way to bring it up to date. There is no automation
after payment: the user goes back to `/tickets/transfers/received` and clicks "Accept" again
(an explicit choice, to avoid touching the payment finalization code).

## Permission

`event.approve_ticket_transfer`: decide requests in `pending_staff_approval`
(`/admin/queue/ticket-transfers`), see the matching card on the admin dashboard and receive
queue notifications (email + Telegram). `admin.all` remains a bypass. Defined in
`init-setup.py:PERMISSIONS` and assigned in `ROLES`.

## Cron

Task 10 of `run_super_cron()` (`app/cron.py`) calls
`ticket_transfer_service.expire_pending_ticket_transfers()`: every request in
`pending_target_confirmation` older than `TICKET_TRANSFER_CONFIRMATION_DAYS` (7) moves to
`expired`, with a notification to A and dismissal of the linked in-app notifications.

## Cancelling an order that was already transferred

`Order.was_ticket_transferred` (property) is `True` if at least one `completed`
`TicketOwnershipTransfer` exists for that order. `Order.completed_ticket_transfer` returns the
last completed row (or `None`) and is also used by the always-visible banner in
`admin/order_detail.html` ("Ticket transferred - from X to Y on DATE").

- **The user can never request its cancellation on their own**: `can_be_cancelled` returns
  `False` when `was_ticket_transferred`, and `cancel_order_cascade(force=False)` raises
  `TicketTransferredCannotCancelError` as a safety net (the self-service request should not
  reach it, because the button is already hidden).
- **Staff can always cancel it** (`cancel_order_cascade(force=True)`, no exception), **but
  without generating refund credit**: the `was_genuinely_paid(o)` guard in
  `cancel_order_cascade` adds the condition `and not o.was_ticket_transferred` before writing
  the `CreditLedgerEntry` with `entry_type='order_cancelled'`. The fiscal receipt stays in the
  name of the original buyer (see the section below) and the current holder never paid
  anything, so there is no coherent beneficiary to credit the amount to. Staff get an
  explanatory flash message at the involved call sites (`admin/orders.py` `cancel_order`/
  `change_status`, `admin/finance.py` refund approval).

**Real bug fixed 2026-09-18: credit returned to the recipient instead of the payer.**
`revert_credit_consumption`/`reverse_order_cancellation_credit` (`app/services/credit_service.py`)
wrote the reversal rows with `user_id=order.user_id`. This had no effect as long as
`order.user_id` never changed after the order was created (always true before ticket
transfer existed), but after a completed transfer `order.user_id` is the current holder, not
whoever consumed the credit at the time of payment. Both functions now take the `user_id`
already recorded on the original `consumption` row (or on the `order_cancelled`/
`order_reverted` row itself, for `reverse_order_cancellation_credit`) and never recompute it
from `order.user_id`.

## Access control on the receipt (security-relevant)

`Receipt` freezes the payer's personal data at the time of payment (first name, last
name, address, city, province, postal code, tax code) and is never reissued on transfer:
whoever paid remains the fiscal issuer of the document. After a completed transfer,
`order.user_id` is however B, so a check based on `order.user_id == current_user.id` would let
B download a PDF containing A's address and tax code.

The receipt's owner is derived with
`ticket_transfer_service.get_receipt_owner_user_id(order)`: if a `completed`
`TicketOwnershipTransfer` exists for that order it returns its `from_user_id`, otherwise
`order.user_id`. The authoritative check is in the route
`portal_tickets.download_order_receipt`; the `Order.receipt_owner_user_id` property exposes
the same logic to templates to hide the "Download Receipt" button from B
(`orders/orders_detail.html`, `tickets/tickets_list.html`). Any new place that exposes a
receipt must use the helper, not `order.user_id`.

## Telegram bot (v1.144.0)

Code in `app/bot/ticket_transfer.py`. The bot calls the `ticket_transfer_service` functions and
has no rules of its own. Bot technical details in README-TELEGRAM_EN.md, "Review batch 5".

Sender:

- "🔁 Transfer your ticket" entry (`/cedi`), shown with a transferable ticket or with an open
  classic offer; "🔁 Transfer your ticket" button under the QR photo of `/biglietto`;
- "📨 Choose a chat": sends a message with an Accept button to a private chat, tied to a token
  (7 days, never past the start of the event). The token is used up when Accept creates the
  transfer; a refused attempt (e.g. the person who taps already has a ticket) leaves it valid;
- "🔎 Search by email or username": `find_transfer_candidate`, at least 3 characters or a full
  email address (membership numbers are not searched), one button per person showing only the name, confirmation, then
  `create_ticket_transfer` as in `transfer_ticket_create` (same checks; `'membership'` does not
  block, `'self'` and `'has_ticket'` do). Email addresses and membership numbers never appear;
- "↩️ Withdraw the transfer": takes a lock on the order, voids the messages already sent and
  calls `cancel_ticket_transfer` on the open offer, also in `pending_staff_approval`, like
  `transfer_ticket_cancel`. If the recipient has just accepted, it replies that it is too late.

Recipient:

- Accept in the chat message: `create_ticket_transfer(order, user, notify=False)` followed at
  once by `respond_to_ticket_transfer(transfer, True)`, with a lock on the order. Without a
  membership the offer stays in `pending_target_confirmation` and the button leads to
  `/tickets/transfers/received`; tapping Accept again (the message keeps it when the acceptance
  came from the deep link) points there again. If the sender-side check fails, the recipient reads a neutral
  message. An exception after creation moves the offer, still pending and never notified, to
  `cancelled`;
- classic offer (from the website or from the bot search): the Telegram notice of
  `send_ticket_transfer_request_email` has Accept, Reject (with confirmation) and "🌐 Open on the
  website" buttons. `/accetta_cessione_<id>` and `/rifiuta_cessione_<id>` follow the order of
  checks in `transfer_respond`. `/biglietto` lists pending offers with the same buttons.

Notices: the bot sends no message of its own to a user who already gets the service's Telegram
notice for the same outcome. The staff decision stays on the website
(`/admin/queue/ticket-transfers`).

## Out of scope

- No payment on the platform: any economic arrangement between A and B happens outside the
  portal. No orders, credits or refunds are generated.
- No receipt reissue (see above): it stays in A's name, with data frozen at the time of
  payment.
- No automatic badge transfer: `EventBadge` has logical key `(user_id, event_id)` and
  holds the holder's personal data and photo. When the transfer is executed B gets an empty
  personal badge if they have none (`_sync_badges_after_transfer`, since 04/10/2026; before,
  B's badge page stayed empty) and sets it up from the event badge page, which in any case
  creates the empty personal badge whenever it is missing (event not ended). A's badge for
  that event is not touched.
- No transfer of rooms, memberships, gadgets or donations: orders containing these rows
  are excluded upstream by `BLOCKING_ITEM_TYPES`.
- No staff decision from the Telegram bot: the queue notification reaches staff via DM and
  the decision is made from the admin queue. Transfer, search and replies from the bot: see the
  "Telegram bot" section.
