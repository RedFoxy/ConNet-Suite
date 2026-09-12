# In-App Notifications - Technical Documentation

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

Every page of the portal, user side and admin side, shows a bell icon 🔔 at the top of the navigation bar, in both desktop and mobile. It's the same element in both views - the markup lives in `app/templates/_notifications_bell.html`, included by both `base.html` and `base_admin.html` - and clicking it opens a dropdown menu with the logged-in user's most recent notifications.

**What the user sees:**
- A **red dot** above the bell shows how many notifications are still not dismissed; it disappears once the count reaches 0.
- Clicking the bell opens a **dropdown menu** with the last 10 active notifications: title, short message, and "how long ago" (e.g. "3 minutes ago").
- **Automatic grouping**: from 2 active notifications of the same order status (`order_created`/`order_paid`/`order_cancelled`) upward, the dropdown collapses them into a single row with a counter (e.g. "3 paid orders") and a link to the order list filtered by that status, instead of listing them one by one. Notifications of other types, or unique in their type, stay individual, and dismissing a group row dismisses **all** notifications of that type at once.
- Clicking a notification (non-group) lands the user directly on the relevant page - an order's detail, the user's own membership profile - and marks the notification as read automatically.
- Each row has an **X** to dismiss it individually without opening it, plus a "Dismiss all" link at the top of the menu for closing everything at once.
- **Auto-dismiss**: some notifications disappear on their own once a later event makes them obsolete, with no need for the user to dismiss them by hand. The "order awaiting payment" notification disappears as soon as "payment confirmed" arrives for the same order; a room transfer/cancellation/change request, both the requester's and the staff's, disappears as soon as the outcome arrives. Details in [Server-side architecture](#server-side-architecture).
- If a new notification arrives while browsing the portal (detected via a periodic check, see below), a **small yellow alert** ("There are new notifications to read") shows up near the bell for 5 seconds and the red dot updates on its own, no page reload needed.

**No configuration required**: every user automatically sees what belongs to them - a customer sees their own orders/membership/rooms, staff sees events concerning their role (e.g. refund requests reach whoever holds the finance permission). There is no full history page: only the not-yet-dismissed notifications show up in the menu, and once one is dismissed - or opened, or superseded by a later event via auto-dismiss - it disappears from the bell for good. It stays in the database for logging/debugging purposes, it's simply no longer shown.

---

## Client-side mechanics (bell, popup, polling)

The bell markup lives in `app/templates/_notifications_bell.html` (included by `base.html` and `base_admin.html`); the JS logic itself all sits in `app/templates/base.html` (lines ~376-571).

| Behavior | How it works |
|---|---|
| Count badge | Rendered on page load by a context processor (`inject_notifications`, `app/__init__.py`), then updated via polling |
| Grouping | Both the context processor and the polling route call `build_grouped_notifications()` (`app/notification_service.py`), which collapses order status notifications (2+ of the same type) into a synthetic row with `is_group=True`, a synthetic `id` (`group-<type>`) and a link to the order list filtered by status |
| "New notifications" popup | On page load, compares the numeric id of the latest notification (`latest_numeric_id`, always the actual MAX id even when the most recent in the list is a group) with the one saved in `localStorage` (key `connet_last_notification_toasted_id`) - if it's newer, shows the yellow popup for 5 seconds. This way the popup appears only once per notification, even when navigating across multiple pages |
| Polling | Every **45 seconds** (`POLL_INTERVAL_MS`), if the browser tab is visible (`document.visibilityState === 'visible'`), queries `GET /notifications/poll` and updates the badge + list + any popup without reloading the page |
| Single dismiss | Click on a single row's X → `POST /notifications/<id>/dismiss` via `fetch`, removes the row from the DOM and updates the badge |
| Dismissing a group | Click on a group row's X → `POST /notifications/dismiss-type/<notif_type>`, dismisses all active notifications of that type for the user and removes the row from the DOM |
| Dismiss all | Click on "Dismiss all" → `POST /notifications/dismiss-all`, clears the list |
| Opening | Click on the title/message (individual notification) → navigates to `GET /notifications/<id>/open`, which marks the notification as read and redirects to `notification.url` (or the home page if not set) |

All the routes above live in `app/blueprints/notifications.py`, behind `@login_required` and with an explicit check that whoever calls it actually owns the notification (`notification.user_id != current_user.id` → 404). The `poll` route is also rate-limited (`@limiter.limit("20 per minute")`).

---

## Server-side architecture

### The functions everything always starts from

Every new notification in the project goes through one of these two functions, no exceptions, and never through `create_notification()` directly:

```python
notify_user(user, notif_type, title_fn, message_fn, *, email_fn=None, telegram_text_fn=None,
            telegram=True, force=False, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/notification_service.py`. This is the **real entry point for any notification to a single user**: 49 call sites across the project, in `email_service.py`, `cron.py`, and the user/admin blueprints. It handles all 3 channels at once (web always created, email/Telegram optional by passing `email_fn`/`telegram_text_fn`) and applies gating on user preferences `UserProfile.preferences_email_notifications`/`preferences_telegram_notifications`, unless `force=True` is passed. `title_fn`/`message_fn` are argument-less functions (typically `lambda: _("...")`) evaluated **inside** `force_locale(_user_locale(user))`: always in the recipient's preferred language, never in the language of whoever triggered the event. `url` is always a relative path with a language prefix (e.g. `/it/ordini/dettagli/abc123`), never `url_for(...)`, so it stays valid even outside an HTTP request context, such as in the cron. `related_order_id`/`related_request_type`/`related_request_id` are optional and feed the auto-dismiss mechanism (see below).

```python
_notify_web(user, notif_type, title_fn, message_fn, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Low-level internal helper: creates **only** the web notification for a single user. It should not be called from application code, it's meant for internal use by `notify_user()` and `_notify_staff()`, and indeed there is no direct application call site to `_notify_web` anywhere in the project.

```python
_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None,
              related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Creates a notification for **every** staff member who holds the given permission, bypassed by anyone with `admin.all`. It iterates all users, filters by `has_permission(permission_slug)`, and calls `_notify_web` for each one, so each recipient still gets the text in their own language. It's for events concerning staff as a whole - new payment, queued requests, security alerts - not a single customer, and it's the function to call directly from application code for a staff broadcast.

### Auto-dismiss: notifications superseded by a later event

Two independent mechanisms, both in `app/notification_service.py`, clear out-of-date notifications from the bell without the user having to do anything:

- **Order status** (`create_notification`): if `related_order_id` is set and `type` is one of the three order statuses (`ORDER_STATUS_NOTIF_TYPES = ('order_created', 'order_paid', 'order_cancelled')`), before creating the new row, all still-active notifications of the same user, same order, with `type` in that group of 3, get dismissed. One single rule covers both "payment supersedes the pending state" and "cancellation supersedes any prior state".
- **Generic requests** (`dismiss_notifications_for_request(request_type, request_id)`): covers any request subject to a decision - room date/type change, transfer, cancellation, room invitation, refund, and so on. Application code calls it **right before** creating the outcome notification, exactly at the point where the request's status changes, and in one shot it dismisses all active notifications linked to that `related_request_type`/`related_request_id`, for any recipient, customer or staff.

### Grouping: `build_grouped_notifications(user, limit=10)`

Also in `app/notification_service.py`. It retrieves all of the user's active notifications and separates the `order_created`/`order_paid`/`order_cancelled` types (`GROUP_STATUS_LABELS`) from the rest: if there are 2+ rows for one of these types it collapses them into a synthetic dict (`is_group=True`, counter, link to the order list filtered by status), while the rest pass through individually. It's used both by the `inject_notifications` context processor and by the `poll` route, precisely to avoid two implementations that could drift apart.

### The data model

`Notification` (`app/models/system.py`) has `user_id`, `type`, `title`, `message`, `url`, `created_at`, `dismissed_at`, plus two optional links used only for auto-dismiss. These aren't true domain relationships: the notification stays generic and displayable without needing to resolve them.
- `related_order_id` (FK to `orders.id`, nullable), populated only for `order_created`/`order_paid`/`order_cancelled`.
- `related_request_type`/`related_request_id` (string + integer, nullable): a **polymorphic** non-FK link, the same pattern used elsewhere in the schema (e.g. `credit_ledger_entries.related_request_type`/`related_request_id`), because the referenced table changes depending on the type - room date/type change, transfer, cancellation, room invitation, refund, membership...

What still distinguishes one event from another for UI/routing purposes is the `type` field (e.g. `order_paid`, `staff_new_payment`), never shown to the user.

---

## Full list of events by area

The system covers **6 areas**: Orders/Payments, Memberships, Rooms, Order Modifications (ticket tier change/gadget-option reduction), Admin/staff, Cron. The Rooms area, together with the auto-dismiss mechanism, wires up in-app notifications for every room flow that already sends email/Telegram. Overall, every point in the project that already sends email/Telegram is covered: the in-app notification is always **added alongside**, never in place of the existing channels.

**Deliberate exception: GDPR anonymization.** Account anonymization (`app/services_gdpr.py`, see `README-GDPR_EN.md`) creates no in-app `notif_type` at all: it notifies only via Telegram DM to `admin.all` (`notify_admins_telegram_alert`, not the generic Staff channel), and in fact **deletes** all existing `Notification` rows for the anonymized user, so no trace is left in their panel after the data deletion. It's the only flow in the project, among those with email/Telegram, that intentionally has no in-app counterpart.

### Orders and Payments (recipient: the customer)

| `notif_type` | Event |
|---|---|
| `order_created` | Order created (awaiting approval or payment) |
| `order_paid` | Payment confirmed |
| `order_cancelled` | Order cancelled (either on request, or by automatic timeout) |
| `membership_approved` | Event registration approved by staff |
| `payment_reminder` | Reminder for a pending payment |
| `waiting_list_promoted` | A slot has opened up, promoted from the waiting list |
| `refund_rejected` | Refund request rejected |
| `refund_processed` | Refund successfully processed (linked with `related_request_type='order_refund'` when the order is known) |

### Memberships / Members (recipient: the member)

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

Requests subject to a decision (invitation, transfer, cancellation, date/type change) use `related_request_type`/`related_request_id` for auto-dismiss: the "pending" notification, both the requester's and its staff counterpart in the table below, disappears on its own as soon as the outcome arrives.

### Order Modifications - ticket tier change / gadget-option reduction (recipient: the customer)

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

### Order Modifications (recipient: staff)

| `notif_type` | Permission | Event |
|---|---|---|
| `staff_ticket_tier_change_request` | `event.manage` | Ticket tier change request queued |
| `staff_addon_reduction_request` | `event.manage` | Gadget/option reduction request queued |

### Admin/Staff (recipient: broadcast to whoever holds the given permission, via `_notify_staff`)

| `notif_type` | Event | Permission |
|---|---|---|
| `staff_new_payment` | New payment received | `finance.view` |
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
| `waiting_list_promoted` | Automatic promotion from the waiting list due to another order's timeout | Customer |
| `room_reminder_missing` | Reminder: you haven't booked a room for the event yet | Customer |
| `room_reminder_free_slots` | Reminder: your room still has free slots to fill | Room owner |
| `staff_rooms_sent_to_location` | Room structure successfully sent to the venue | Staff (`event.rooms.manage`) |

**Out of scope, across all areas**: technical/crash alerts stay only on Telegram/log file, same as the global 500 errorhandler and summaries of completed email/Telegram broadcasts.

---

## How to add a new event

1. Find the point in the code where an email or Telegram message is already sent for the event you want to cover.
2. Right after that call, never in place of it, add one of these two:
   - `notify_user(user, 'nome_evento', lambda: _("Titolo breve"), lambda: _("Messaggio breve per il dropdown."), email_fn=..., telegram_text_fn=..., url="/it/path/relativo")` for a single recipient. Don't call `_notify_web` directly: it's only the internal helper used by `notify_user`/`_notify_staff`.
   - `_notify_staff('permesso.slug', 'nome_evento', ...)` for a staff broadcast.

   If the event concerns an order and should automatically supersede a prior status of the same order, pass `related_order_id=order.id` and use one of the three `notif_type` already present in `ORDER_STATUS_NOTIF_TYPES` (`order_created`/`order_paid`/`order_cancelled`); don't extend that tuple for new types without a real need. If instead the event is the outcome of a request subject to a decision (a new request type handled with approval/rejection), pass `related_request_type='tuo_tipo'` and `related_request_id=richiesta.id` on both the "pending" notification and the outcome one, and call `dismiss_notifications_for_request('tuo_tipo', richiesta.id)` right before creating the outcome notification.
3. The text must be short and designed for the dropdown, one line, not the longer, more formal text of the email - and always passed through `_()` for translation.
4. Run the project's standard translation cycle: `pybabel extract` → `update` → translate to EN → remove `fuzzy` → `compile`.
5. No schema migration is needed for a new `type` - the `Notification` model is already generic and reusable. A migration is only needed if you introduce a new linking mechanism beyond `related_order_id`/`related_request_type`/`related_request_id`.

---

## Database models involved

```
Notification
├── user_id → User                - recipient (always a single user, never an FK to a group)
├── type                          - free string, e.g. 'order_paid', 'staff_new_payment' (never shown to the user)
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
| `_notify_web(user, notif_type, title_fn, message_fn, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Evaluates `title_fn`/`message_fn` inside the recipient's `force_locale`, then calls `create_notification` |
| `_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Iterates staff filtering by permission, calls `_notify_web` for each one |
| `inject_notifications()` | `app/__init__.py` | Context processor: makes `active_notifications_count`/`recent_notifications` (already grouped) available in every template |
