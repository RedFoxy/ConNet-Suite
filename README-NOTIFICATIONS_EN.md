# In-app notifications: technical documentation

*[Leggi in italiano](README-NOTIFICHE.md)*

## Index

1. [What it is and how it's used (UI)](#what-it-is-and-how-its-used-ui)
2. [Client-side mechanics (bell, popup, polling)](#client-side-mechanics-bell-popup-polling)
3. [Server-side architecture](#server-side-architecture)
4. [Full list of events by area](#full-list-of-events-by-area)
5. [How to add a new event](#how-to-add-a-new-event)
6. [Database models involved](#database-models-involved)

---

## What it is and how it's used (UI)

Every page of the portal, user side and admin side, shows a bell icon in the navigation bar, on desktop and mobile. Both views use the same markup (`app/templates/_notifications_bell.html`, included by `base.html` and `base_admin.html`). Clicking the bell opens a dropdown menu with the logged-in user's most recent notifications.

What the user sees:
- A red dot above the bell shows how many notifications are not yet dismissed; it disappears once the count reaches 0.
- The dropdown menu lists the last 10 active notifications with title, short message and elapsed time (e.g. "3 minutes ago").
- Automatic grouping: with 2 or more active notifications of the same order status (`order_created`/`order_paid`/`order_cancelled`), the dropdown shows them as a single row with a counter (e.g. "3 paid orders") and a link to the order list filtered by that status. Notifications of other types, or unique in their type, stay individual. Dismissing a group row dismisses all notifications of that type.
- Clicking an individual notification opens the relevant page (an order's detail, the user's own membership profile) and marks the notification as read.
- Each row has an X to dismiss it without opening it; the "Dismiss all" link at the top of the menu dismisses everything.
- Opening the bell marks everything as read. Many users opened the panel, read it and never dismissed the notifications, which stayed active forever. Opening the menu (Bootstrap's `shown.bs.dropdown` event) now calls the same `POST /notifications/dismiss-all` as the "Dismiss all" link. The list already on screen stays visible for reading and disappears on the next open or poll.
- Auto-dismiss: some notifications disappear on their own once a later event makes them obsolete. The "order awaiting payment" notification disappears when "payment confirmed" arrives for the same order; a room transfer/cancellation/change request, both the requester's and the staff's, disappears when the outcome arrives. Details in [Server-side architecture](#server-side-architecture).
- If a new notification arrives while browsing (detected by a periodic check, see below), a small yellow alert ("There are new notifications to read") shows up near the bell for 5 seconds and the red dot updates without a page reload.

No configuration is needed: every user sees what concerns them. A customer sees their own orders, membership and rooms; staff see events related to their role (e.g. refund requests reach whoever holds the finance permission). There is no history page: the menu shows only notifications not yet dismissed. A notification that is dismissed, opened or superseded by a later event (auto-dismiss) disappears from the bell for good, but stays in the database for logging and debugging.

---

## Client-side mechanics (bell, popup, polling)

The bell markup is in `app/templates/_notifications_bell.html` (included by `base.html` and `base_admin.html`). All the JS logic is in `app/static/js/base/notifications.js` (since lotto 6 Task 12), which `base.html` loads for logged-in users only. URLs and strings come from the `wo-base-data` JSON of `base.html` (`notifications`).

| Behavior | How it works |
|---|---|
| Count badge | Rendered on page load by a context processor (`inject_notifications`, `app/__init__.py`), then updated via polling |
| Grouping | Both the context processor and the polling route call `build_grouped_notifications()` (`app/notification_service.py`), which collapses order status notifications (2+ of the same type) into a synthetic row with `is_group=True`, a synthetic `id` (`group-<type>`) and a link to the order list filtered by status |
| "New notifications" popup | On page load, compares the numeric id of the latest notification (`latest_numeric_id`, always the actual MAX id even when the most recent in the list is a group) with the one saved in `localStorage` (key `connet_last_notification_toasted_id`) - if it's newer, shows the yellow popup for 5 seconds. This way the popup appears only once per notification, even when navigating across multiple pages |
| Polling | Every **60 seconds** (`POLL_INTERVAL_MS`, previously 20), if the browser tab is visible (`document.visibilityState === 'visible'`), plus an immediate check when the tab becomes visible again (`visibilitychange`), queries `GET /notifications/poll?since=<last known watermark>` and updates the badge + list + any popup without reloading the page. The server always computes `active_count`/`latest_numeric_id` (badge always up to date) but skips grouping and serializing the list if the watermark hasn't advanced past `since` - this keeps a short interval cheap |
| Opening the bell | `shown.bs.dropdown` event on the toggle → automatic `POST /notifications/dismiss-all` (see above), without removing the already-visible rows from the DOM |
| Single dismiss | Click on a single row's X → `POST /notifications/<id>/dismiss` via `fetch`, removes the row from the DOM and updates the badge |
| Dismissing a group | Click on a group row's X → `POST /notifications/dismiss-type/<notif_type>`, dismisses all active notifications of that type for the user and removes the row from the DOM |
| Dismiss all | Click on "Dismiss all" → `POST /notifications/dismiss-all`, clears the list |
| Opening | Click on the title/message (individual notification) → navigates to `GET /notifications/<id>/open`, which marks the notification as read and redirects to `notification.url` (or the home page if not set) |

All the routes above are in `app/blueprints/notifications.py`, behind `@login_required`, with an explicit check that the caller owns the notification (`notification.user_id != current_user.id` → 404). The `poll` route is also rate-limited (`@limiter.limit("20 per minute")`).

---

## Server-side architecture

### Entry-point functions

Every new notification in the project goes through one of these two functions, never directly through `create_notification()`:

```python
notify_user(user, notif_type, title_fn, message_fn, *, email_fn=None, telegram_text_fn=None,
            telegram=True, force=False, force_email=False, force_telegram=False, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/notification_service.py`. This is the entry point for any notification to a single user: 54 call sites across `email_service.py`, `cron.py` and the user/admin blueprints. It handles the 3 channels together (the web notification is always created; email and Telegram are optional and enabled by passing `email_fn`/`telegram_text_fn`) and honours the user preferences `UserProfile.preferences_email_notifications`/`preferences_telegram_notifications`, unless `force=True` is passed. `title_fn`/`message_fn` are argument-less functions (typically `lambda: _("...")`) evaluated **inside** `recipient_locale(_user_locale(user))`, translated model names included (see README_EN.md "Interface language: profile vs URL"): the text is in the recipient's preferred language, never in the language of whoever triggered the event. `url` is always a relative path with a language prefix (e.g. `/it/ordini/dettagli/abc123`), never `url_for(...)`, so it stays valid outside an HTTP request, as in the cron. It is always written in the `/it/...` form: `_notify_web` converts it to the recipient's language with `app.utils.routing.localize_path` (table `_IT_TO_EN_PATHS`; a new page linkable from notifications or emails must be added there). The same applies to absolute links in emails (`{{ localize_path(base_url ~ '/it/...', active_locale) }}`): an `/it/...` link opened by a user with an English preference sets `session['language']='it'` and shows the interface in Italian for the whole session. `related_order_id`/`related_request_type`/`related_request_id` are optional and drive auto-dismiss (see below).

**Admin broadcasts and preference flags** (`app/blueprints/admin/communications.py::_filter_by_preferences`). The three pages `/admin/communications/{notify,email,telegram}` exclude recipients who turned off the relevant flags in `/it/utenti/preferenze`, unless forced per flag (checkboxes `force_marketing`/`force_email`/`force_telegram`, valid for that send only):

| Page | Flags checked | Overrides |
|---|---|---|
| `notify` | `receive_marketing` (excludes the user), `preferences_email_notifications`, `preferences_telegram_notifications` (per channel, via `notify_user`'s `force_email`/`force_telegram`; the web notification is always created) | all 3 |
| `email` | `receive_marketing`, `preferences_email_notifications` | marketing, email |
| `telegram` | `preferences_telegram_notifications` | telegram |

All 3 flags start active for every new profile (`receive_marketing` has `default=True` since 2026-10-01; migration `b7e41c0d92aa` activated them on all existing profiles, except GDPR-anonymized ones). The filter still treats marketing as opt-in (anyone without an explicit `True` is excluded, NULL included); email/Telegram are opt-out (only an explicit `False` excludes). The confirmation message reports how many users were excluded. New recipient filter `not_approved` (all three pages): registered users whose current profile is not `approved` (draft, pending, rejected, no profile).

```python
_notify_web(user, notif_type, title_fn, message_fn, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Low-level internal helper: creates only the web notification for a single user. It is reserved for `notify_user()` and `_notify_staff()` and application code does not call it: there is no direct call to `_notify_web` anywhere in the project.

```python
_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None,
              related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Creates a notification for every staff member who holds the given permission (anyone with `admin.all` is always included). It iterates all users, filters with `has_permission(permission_slug)` and calls `_notify_web` for each one, so each recipient gets the text in their own language. It is for events that concern staff as a whole (new payment, queued requests, security alerts) rather than a single customer. Application code calls it directly for a staff broadcast.

### Auto-dismiss: notifications superseded by a later event

Two independent mechanisms, both in `app/notification_service.py`, clear out-of-date notifications from the bell with no action from the user:

- Order status (`create_notification`): if `related_order_id` is set and `type` is one of the three order statuses (`ORDER_STATUS_NOTIF_TYPES = ('order_created', 'order_paid', 'order_cancelled')`), before creating the new row, all still-active notifications of the same user, same order, with `type` in that group of 3, get dismissed. A single rule covers both "payment supersedes the pending state" and "cancellation supersedes any prior state".
- Generic requests (`dismiss_notifications_for_request(request_type, request_id)`): applies to any request subject to a decision (room date/type change, transfer, cancellation, room invitation, refund, and so on). Application code calls it right before creating the outcome notification, at the point where the request's status changes. It dismisses all active notifications linked to that `related_request_type`/`related_request_id`, for any recipient, customer or staff.

### Grouping: `build_grouped_notifications(user, limit=10)`

Also in `app/notification_service.py`. It retrieves all of the user's active notifications and separates the `order_created`/`order_paid`/`order_cancelled` types (`GROUP_STATUS_LABELS`) from the rest: if there are 2+ rows for one of these types it collapses them into a synthetic dict (`is_group=True`, counter, link to the order list filtered by status), while the rest pass through individually. Both the `inject_notifications` context processor and the `poll` route use it, so there are no two implementations that could drift apart.

### The data model

`Notification` (`app/models/system.py`) has `user_id`, `type`, `title`, `message`, `url`, `created_at`, `dismissed_at`, plus two optional links used only for auto-dismiss. These aren't true domain relationships: the notification stays generic and displayable without needing to resolve them.
- `related_order_id` (FK to `orders.id`, nullable), populated only for `order_created`/`order_paid`/`order_cancelled`.
- `related_request_type`/`related_request_id` (string + integer, nullable): a polymorphic non-FK link, the same pattern used elsewhere in the schema (e.g. `credit_ledger_entries.related_request_type`/`related_request_id`), because the referenced table changes depending on the type (room date/type change, transfer, cancellation, room invitation, refund, membership...).

For UI and routing, events are told apart by the `type` field (e.g. `order_paid`, `staff_order_cancelled`), which is never shown to the user.

---

## Full list of events by area

The system covers 8 areas: Orders/Payments, Memberships, Rooms, Order Modifications (ticket tier change/gadget-option reduction), Ticket Transfer, Communications and Export, Admin/staff, Cron. The Rooms area, with the auto-dismiss mechanism, adds in-app notifications to every room flow that sends email/Telegram. In general every point in the project that sends email/Telegram also has the in-app notification, which is added to the existing channels without replacing them.

**Payment confirmation over Telegram.** In `email_service.py`, `notify_user('order_paid', ...)` passes `telegram=False`, because the equivalent Telegram message is sent in `portal_checkout.py` (`_finalize_successful_payment`) via `notify_user_telegram()`, which honours `UserProfile.preferences_telegram_notifications` (fixed on 21/09/2026). Admin-side finalizations (`admin/finance.py`, `admin/orders.py`) send no direct Telegram message to the user.

**Grouped purchase emails (v1.120.0).** Purchase emails went from one per receipt/ticket/room to two, both on the `high` queue, in `app/email_service.py`.

| Scenario | Before | Now |
|---|---|---|
| Creation, approval required | "pending approval" email | unchanged, immediate (`send_receipt_email_job`) |
| Creation, bank transfer | one summary per order | a single summary with IBAN for the whole order tree, immediate (`send_order_summary_email_job`) |
| Creation, Stripe/PayPal | immediate summary | summary via `enqueue_in` after `ORDER_SUMMARY_DELAY_MINUTES` = 30 minutes, sent only if the root is still `pending_payment` |
| Creation, free or fully covered by credit | summary | no summary |
| Credit changed during checkout | - | notification + delayed summary for card/PayPal; nothing for bank transfer |
| Payment | receipts, tickets and room in separate emails | one email `send_payment_confirmation_email_job(order_ids, room_order_ids)` with all receipt PDFs, ticket PDFs, room details and `.ics`, total paid (credit excluded, rooms included) and payment method |
| Standalone room payment | room summary | unchanged |
| POS | one email per receipt | one email per `finalize_pos_sale` call |
- The single email ends with a link to "Your Tickets" (`/tickets/`, only when the payment concerns an event: managing ticket, room and every aspect of the event) and to the Purchase History (receipts of all purchases, always downloadable) (v1.122.0).

- The `order_created` in-app notification is always immediate, regardless of the email delay. One per root order: the room of a standard checkout is in the summary without its own notification; the membership branch keeps two notifications (membership and event).
- If a piece is missing at confirmation time (receipt, ticket, room): `send_staff_alert` and a note in "Purchase history". Room not assigned because the user already has an active one: no note (nothing to download) and a single alert, the one from `finalize_room_stay_order`.
- Deduplication: Redis key `mail:payment:<ids>` written after the email has been queued to `send_email_job`, which handles SMTP retries (3 attempts + staff alert); the summary has its own per-tree key.
- Retries: `send_payment_confirmation_email_job` and `send_order_summary_email_job` have 3 retries (10/30/60 s) and, on final failure, the `_alert_purchase_email_job_failure` staff alert with the order UIDs. The `order_paid` notifications after sending each have their own try. A failed enqueue (checkout, tier change, POS) sends `send_staff_alert`.
- `send_receipt_email` (via `send_receipt_email_job`) is only the "request pending approval" notice.
- Unchanged: ticket tier change executed email, cron reminders and cancellations.

**One communication per event (audit 04/10/2026, v1.69.1-1.69.2).**

- "Request pending approval" notice (since v1.120.0 payment confirmation and summary have their own markers, see above): one per order and status (`_first_automatic_send`, Redis key `mail:receipt:{order}:{status}`).
- Room actions (invite, join request, decision, leaving, removal, transfer proposal and rejection): a single Telegram message, the one sent by `notify_user` in the `send_room_*_email` functions. The reply command (`/accetta_invito_<id>`, `/accetta_<member no.>`, `/accetta_trasferimento_<id>`) is in that message; `room_occupancy_service` no longer sends a second DM with `notify_user_telegram`.
- Waiting-list promotion: a single notice (in-app + email with "Pay now" + Telegram) from `notify_waiting_list_promoted`, called by `cancel_order_cascade`; cron Task 5 no longer sends its own email.
- Payment reminders (cron Task 4): a child order whose parent is still pending payment gets no reminder of its own, it is already listed in the parent's one.
- "Payment verification failed" staff alerts from the Stripe/PayPal return page: one per session/token (`_first_return_alert`, Redis, 7 days); webhooks already deduplicate with `record_gateway_event`.
- Credit confirmation in `choose_payment_method`: row lock on the order until finalization, a double click no longer produces two receipts/emails.

**Deliberate exception: GDPR anonymization.** Account anonymization (`app/services_gdpr.py`, see `README-GDPR_EN.md`) creates no in-app `notif_type`: it only sends a Telegram DM to `admin.all` users (`notify_admins_telegram_alert`, not the generic Staff channel) and deletes all existing `Notification` rows for the anonymized user, so no trace is left in their panel after the data deletion. Among the flows with email/Telegram it is the only one that intentionally has no in-app counterpart.

### Orders and payments (recipient: the customer)

| `notif_type` | Event |
|---|---|
| `order_created` | Order created (awaiting approval or payment) |
| `order_paid` | Payment confirmed |
| `order_cancelled` | Order cancelled (either on request, or by automatic timeout) |
| `membership_approved` | Event registration approved by staff |
| `payment_reminder` | Reminder for a pending payment |
| `membership_approved_waitlist` | Registration approved on a full event: the order goes to the waiting list (in-app only) |
| `waiting_list_promoted` | A slot has opened up, promoted from the waiting list |
| `refund_rejected` | Refund request rejected |
| `refund_processed` | Refund successfully processed (linked with `related_request_type='order_refund'` when the order is known); since v1.127.4 the text includes transaction code, date and time and the operator note truncated to 200 characters |

### Memberships and members (recipient: the member)

| `notif_type` | Event |
|---|---|
| `membership_application_received` | Membership application (or data-change request) received |
| `membership_profile_approved` | Membership application approved |
| `membership_profile_rejected` | Membership application rejected |
| `membership_profile_unlocked` | Profile unlocked for resubmission |
| `membership_onboarding_reminder` | Reminder: membership profile not yet completed |
| `membership_profile_expelled` | Member status updated (expulsion or resignation) |

### Rooms (recipient: the customer/guest)

| `notif_type` | Event |
|---|---|
| `room_order_created_by_staff` | Staff assigned a room, awaiting payment |
| `room_invitation` | Invitation to join a room, or a join request received by the owner |
| `room_invitation_decided` | Outcome of a room invitation/join request (accepted or rejected) |
| `room_occupant_left` | A guest has left the room (to the owner) |
| `room_occupant_removed` | Removed from the room by staff/owner |
| `room_occupant_moved` | Moved to a different room |
| `room_transfer_request` | Room transfer proposal received |
| `room_transfer_decided` | Room transfer not accepted by the recipient |
| `room_transfer_executed` | Room transfer completed (sent to both the former and the new owner) |
| `room_cancellation_decided` | Room cancelled by staff |
| `room_cancellation_rejected` | Room cancellation request rejected by staff |
| `room_date_change_awaiting_staff` | Date change request awaiting staff approval |
| `room_date_change_pending` | Room date change accepted |
| `room_date_change_rejected` | Room date change request rejected by staff |
| `room_date_change_executed` | Room dates successfully changed |
| `room_type_change_awaiting_staff` | Room type change request awaiting staff approval |
| `room_type_change_pending` | Room type change accepted |
| `room_type_change_rejected` | Room type change request rejected by staff |
| `room_type_change_executed` | Room type successfully changed |
| `room_paid_to_hotel_requests_closed` | Room paid to the venue: the room's open requests have been closed (to the owner, v1.146.0) |
| `room_paid_to_hotel_transfer_closed` | Room paid to the venue: the proposed ownership transfer has been closed (to the recipient, v1.146.0) |

Requests subject to a decision (invitation, transfer, cancellation, date/type change) use `related_request_type`/`related_request_id` for auto-dismiss: the "pending" notification, both the requester's and its staff counterpart in the table below, disappears on its own as soon as the outcome arrives.

### Order modifications: ticket tier change / gadget-option reduction (recipient: the customer)

Handled by `app/ticket_modification_service.py`, with the queue at `/admin/queue/order-modification-requests`.

| `notif_type` | Event |
|---|---|
| `ticket_tier_change_awaiting_staff` | Ticket tier change request awaiting staff approval |
| `ticket_tier_change_pending` | Tier change accepted, awaiting payment of the balance due (upgrade) |
| `ticket_tier_change_rejected` | Tier change rejected by staff |
| `ticket_tier_change_executed` | Tier change applied - the email attaches the updated ticket PDF (new tier, included gadgets, date/location) with a note that the old ticket is no longer valid |
| `addon_reduction_awaiting_staff` | Gadget/option reduction awaiting staff approval |
| `addon_reduction_rejected` | Gadget/option reduction rejected |
| `addon_reduction_executed` | Gadget/option reduction applied |

### Order modifications (recipient: staff)

| `notif_type` | Permission | Event |
|---|---|---|
| `staff_ticket_tier_change_request` | `event.manage` | Ticket tier change request queued |
| `staff_addon_reduction_request` | `event.manage` | Gadget/option reduction request queued |

### Ticket transfer (recipient: sender/recipient of the transfer)

Handled by `app/ticket_transfer_service.py`, with the queue at `/admin/queue/ticket-transfers`. Full state machine, prerequisites and receipt handling in `README-TICKET-TRANSFER_EN.md`.

| `notif_type` | Event |
|---|---|
| `ticket_transfer_offer` | Transfer proposal received (by recipient B) |
| `ticket_transfer_rejected` | Proposal not accepted - rejected by B, rejected by staff, or expired after `TICKET_TRANSFER_CONFIRMATION_DAYS` days with no answer (to requester A) |
| `ticket_transfer_withdrawn` | A withdraws a transfer that B had already accepted, queued for staff (to B) |
| `ticket_transfer_completed` | Transfer executed: sent to both the former and the new order owner |

### Ticket transfer (recipient: staff)

| `notif_type` | Permission | Event |
|---|---|---|
| `staff_ticket_transfer_request` | `event.approve_ticket_transfer` | Transfer request queued for staff approval (`ticket_transfer_requires_approval` enabled for the event) |

### Communications and export (recipient: a single user)

| `notif_type` | Event |
|---|---|
| `admin_broadcast` | Custom broadcast message sent by staff to a single user (Admin > Communications) |
| `bulk_export_ready` | A bulk export requested by staff (e.g. badge ZIP, RUNTS export, RQ queue) is ready for download - only to whoever requested it (`requested_by_user_id`) |

### Admin/staff (recipient: broadcast to whoever holds the given permission, via `_notify_staff`)

| `notif_type` | Event | Permission |
|---|---|---|
| `staff_order_cancelled` | Order cancelled | `finance.refund` |
| `staff_refund_requested` | Refund request received | `finance.refund` |
| `staff_refund_request_revoked` | Refund request withdrawn by the customer | `finance.refund` |
| `staff_membership_application` | New membership application / data change | `user.manage` |
| `staff_room_transfer_request` | Room transfer request queued | `event.rooms.manage` |
| `staff_room_cancellation_request` | Room cancellation request queued | `event.rooms.manage` |
| `staff_room_date_change_request` | Room date change request queued | `event.rooms.manage` |
| `staff_room_type_change_request` | Room type change request queued | `event.rooms.manage` |
| `staff_login_bruteforce` | Block due to suspicious login attempts | `system.audit` |
| `staff_privilege_escalation_attempt` | Attempted self-assignment of the Admin role | `admin.all` |
| `staff_payment_amount_anomaly` | Anomalous amount on a PayPal webhook | `finance.refund` |

### Cron (periodic automations)

| `notif_type` | Event | Recipient |
|---|---|---|
| `telegram_invite_reminder` | Invitation to link the Telegram bot | Customer |
| `abandoned_cart_reminder` | Cart abandoned for 24h | Customer |
| `payment_reminder` | Reminder for a pending payment (time bands/days for Stripe/PayPal/Bonifico) | Customer |
| `waiting_list_promoted` | Promotion from the waiting list when another order is cancelled (timeout or cancellation), sent by `cancel_order_cascade` | Customer |
| `room_reminder_missing` | Reminder: you haven't booked a room for the event yet | Customer |
| `room_reminder_free_slots` | Reminder: your room still has free slots to fill | Room owner |
| `badge_empty_reminder` | Reminder: the personal badge for the event is still blank and will be printed that way (24 hours after payment and 30 days before the event, Task 14) | Customer |
| `staff_rooms_sent_to_location` | Room structure successfully sent to the venue | Staff (`event.rooms.manage`) |
| `low_stock_warning` | One or more items in a `pending_payment` cart/order are about to sell out (Task 3b, real-time availability protection) | Customer |
| `sold_out_warning` | One or more items in a cart/order sold out while the payment was pending (Task 3b) | Customer |

Out of scope in all areas: technical and crash alerts stay on Telegram and in the log files only, as do the global 500 errorhandler and the summaries of completed email/Telegram broadcasts.

---

## How to add a new event

1. Find the point in the code where an email or Telegram message is already sent for the event you want to cover.
2. Right after that call, without replacing it, add one of these two:
   - `notify_user(user, 'nome_evento', lambda: _("Titolo breve"), lambda: _("Messaggio breve per il dropdown."), email_fn=..., telegram_text_fn=..., url="/it/path/relativo")` for a single recipient. Don't call `_notify_web` directly: it's only the internal helper used by `notify_user`/`_notify_staff`.
   - `_notify_staff('permesso.slug', 'nome_evento', ...)` for a staff broadcast.

   If the event concerns an order and should automatically supersede a prior status of the same order, pass `related_order_id=order.id` and use one of the three `notif_type` already present in `ORDER_STATUS_NOTIF_TYPES` (`order_created`/`order_paid`/`order_cancelled`); don't extend that tuple for new types without a real need. If instead the event is the outcome of a request subject to a decision (a new request type handled with approval/rejection), pass `related_request_type='tuo_tipo'` and `related_request_id=richiesta.id` on both the "pending" notification and the outcome one, and call `dismiss_notifications_for_request('tuo_tipo', richiesta.id)` right before creating the outcome notification.
3. The text is one short line meant for the dropdown, shorter and less formal than the email text, and always goes through `_()` for translation.
4. Run the project's standard translation cycle: `pybabel extract` → `update` → translate to EN → remove `fuzzy` → `compile`.
5. A new `type` needs no schema migration: the `Notification` model is already generic. A migration is only needed if you introduce a new linking mechanism beyond `related_order_id`/`related_request_type`/`related_request_id`.

---

## Database models involved

```
Notification
├── user_id → User                - recipient (always a single user, never an FK to a group)
├── type                          - free string, e.g. 'order_paid', 'staff_order_cancelled' (never shown to the user)
├── title                         - short title, already translated into the recipient's language
├── message                       - short message, already translated
├── url                           - relative path to take the user to on click (nullable)
├── related_order_id → Order      - nullable, populated only for order_created/order_paid/order_cancelled; enables order-status auto-dismiss
├── related_request_type          - free string, nullable; polymorphic (non-FK) link to any request subject to a decision
├── related_request_id            - integer, nullable; id of the request in the table indicated by related_request_type
├── created_at
└── dismissed_at                  - NULL until dismissed/opened/auto-superseded; once set, it disappears from the bell
```

Indexes: `(user_id, dismissed_at)` keeps the "current user's active notifications" query cheap, run on every page load (context processor) and every poll; `(related_request_type, related_request_id)` does the same for `dismiss_notifications_for_request`.

### Key functions

| Function | File | What it does |
|---|---|---|
| `create_notification(user, type, title, message, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/notification_service.py` | Creates the `Notification` row and commits. If `related_order_id` + `type` is an order status, first dismisses the previous status notifications of the same order. Lowest level, does not handle localization - do not call directly |
| `dismiss_notifications_for_request(request_type, request_id)` | `app/notification_service.py` | Dismisses all active notifications (for any recipient) linked to a request - must be called right before creating the outcome notification |
| `build_grouped_notifications(user, limit=10)` | `app/notification_service.py` | Groups order-status notifications into a synthetic row when there are 2+ of the same type; used both by the context processor and by polling |
| `_notify_web(user, notif_type, title_fn, message_fn, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Evaluates `title_fn`/`message_fn` inside the recipient's `recipient_locale`, then calls `create_notification` |
| `_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Iterates staff filtering by permission, calls `_notify_web` for each one |
| `inject_notifications()` | `app/__init__.py` | Context processor: makes `active_notifications_count`/`recent_notifications` (already grouped) available in every template |


## Useful links in emails

Since v1.123.0, emails to users end with one or more links to the relevant portal pages, each with a one-sentence caption explaining what the page is for.

- Macro `useful_link(url, label, caption, primary=False)` in `app/templates/email/_useful_links.html` (`{% from 'email/_useful_links.html' import useful_link %}`): centred block, caption above and button below. `primary=True`: green `#198754` button in a light grey box; otherwise grey `#6c757d` button. Several links = several blocks, the main one first.
- URLs: helpers in `app/utils/email_links.py`, registered as Jinja globals in `create_app`:
  - `email_url(endpoint, lang=None, **values)`: `BASE_URL` + `url_for` path. Language: the one passed, otherwise `flask_babel.get_locale()` (inside `recipient_locale` it is the recipient's language), otherwise `it`. Bilingual pages use the `<endpoint>_<lc>` endpoint (`register_localized_route` convention); non-localized endpoints (e.g. `portal_tickets.tickets_list`, `/tickets/`) stay unchanged. Also works without an active request (dummy context used only for `url_for`).
  - `email_order_url(order)`: order details (`portal_orders.order_detail`, lowercase code).
  - `email_event_url(event, endpoint)`: event pages with the slug in the recipient's language (e.g. `user_rooms.event_rooms_page`).
- Payment to complete in `room_occupant_change.html` and `order_modification_change.html`: `pay_path` variable (`/orders/pay/...` or `/orders/choose-method/...` path), always the first link; replaces the old `link_path`. `room_occupant_change.html` takes the event from `room.event` or, with `room=None` (room assigned by staff), from `event`.

| Email (template) | Links (the first is the main one) |
|---|---|
| `payment_confirmation` | Your tickets (if the payment concerns an event), Purchase history |
| `refund_processed` | Remaining credit, Order details (if there is an order) |
| `refund_rejected` | Order details, Your tickets (event order) |
| `order_cancelled_user` | Order details, Remaining credit (if `credit_involved`), Purchase history |
| `room_invitation_notification`, `room_invitation_decided`, `room_transfer_request`, `room_reminder_free_slots`, `room_stay_summary` | Manage your room, Your tickets |
| `room_reminder_missing` | Book your room, Your tickets |
| `badge_empty_reminder` | Fill in your badge (Badge page of the order), Your tickets |
| `room_occupant_change` | Complete the payment (if `pay_path`), Manage your room, Remaining credit (if `credit_involved`), Your tickets |
| `room_booking_engine` | external booking unchanged, Your tickets |
| `ticket_transfer_request` | Respond to the proposal (`/tickets/transfers/received`), Your tickets |
| `ticket_transfer_decided` | Your tickets, Order details |
| `ticket_transfer_executed` | recipient: Your tickets; sender: Purchase history |
| `order_modification_change` | Complete the payment (if `pay_path`), Your tickets, Remaining credit (if `credit_involved`), Purchase history |
| `order_summary` | Complete the payment (if `pay_url`), Order details, Purchase history |
| `order_pending_approval` | Order details, Purchase history |
| `payment_reminder` | Bank details (bank transfer) or Complete the order, Purchase history |
| `membership_approved` | Pay now (if the fee is pending), Membership profile, Preferences |
| `membership_received`, `membership_rejected`, `membership_unlocked`, `membership_profile_status_changed` | Membership profile |
| `two_factor_security_notice` | Security |

No links added, by design: access/security emails (`reset_password`, `reset_2fa`, `verify_email`, `totp_code`, `admin_user_created`, `bot_user_created`, `reactivate`: a single action, nothing to distract from it); `onboarding_reminder`, `telegram_invite`, `abandoned_cart` (they already carry the relevant link; a cart has no order yet); volunteer/dealer/panel application confirmations (no user page for one's own application, which can be sent without an account); emails to staff and to the accommodation (`admin_*`, `*_notification`, `order_cancelled_admin`, `order_cancellation_revoked`, `room_staff_queue_alert`, `room_location_rectification`, `room_stay_location_summary`, `room_booking_request`, `admin_broadcast`).

Tests: `test/test_email_useful_links.py`.

## Email footer and consents

The footer of `app/templates/email/email_template.html` (base of every email) includes a link to the user's preferences page (`/it/utenti/preferenze` or `/en/user/preferences` depending on `active_locale`, prefixed with `base_url`), stating that email communication consents can be managed and unsubscribed from there.

## Broadcast unsubscribe (List-Unsubscribe)

Admin broadcasts (`/admin/communications/email` and the email part of `/notify`) are sent with `List-Unsubscribe: <https://…/unsubscribe/<token>>` and `List-Unsubscribe-Post: List-Unsubscribe=One-Click` headers (RFC 2369 / 8058, required by Gmail and Yahoo for bulk senders; they enable the mail client's "Unsubscribe" button). Transactional emails (receipts, password reset, etc.) do not carry them.

- `app/services/unsubscribe_service.py`: signed token (`URLSafeSerializer`, `SECRET_KEY`, dedicated salt) holding only the user id, **no expiry** (it must work on old emails).
- `app/blueprints/unsubscribe.py`, `/unsubscribe/<token>` (public, `csrf.exempt`, 120/min limit): `GET` shows a confirmation page **without changing anything** (links in emails are opened by anti-spam scanners); `POST` sets `UserProfile.receive_marketing = False` (both the page button and the client's one-click). The page uses the recipient's profile language. Invalid token: 404.
- Effect: the same "Receive updates on new events" flag that excludes the user from `email` and `notify`; it can be turned back on at `/en/user/preferences`.
- The footer of broadcast emails links straight to the unsubscribe page (`unsubscribe_url` in `email_template.html`); other emails keep the link to preferences.
- Transport: `send_email(..., headers={...})` → `send_email_job` → `msg.extra_headers` (SMTP) / MIME headers (Gmail API).
