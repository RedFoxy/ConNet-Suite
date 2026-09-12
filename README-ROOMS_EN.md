# Room Management - Technical Documentation

*[Leggi in italiano](README-STANZE.md)*

Documents both cart-based room booking (sections 1-8) and self-service post-purchase management (sections 9-18: multiple occupants, invitations, transfer, cancellation, date/type changes, staff locks).

## Index

1. [Available management modes](#available-management-modes)
2. [Internal Management (cart)](#1-internal-management-cart)
3. [External Management - Email to the location](#2-external-management---email-to-the-location)
4. [External Management - Booking engine link](#3-external-management---booking-engine-link)
5. [Disabled](#4-disabled)
6. [Waiting list](#waiting-list)
7. [Admin configuration](#admin-configuration)
8. [Database models involved](#database-models-involved)
9. [Self-service room management (post-purchase)](#self-service-room-management-post-purchase)
10. [Multiple occupants and invitations](#multiple-occupants-and-invitations)
11. [Ownership transfer](#ownership-transfer)
12. [Room cancellation](#room-cancellation)
13. [Date changes and type changes](#date-changes-and-type-changes)
14. [Locks and switches (self_service_locked, *_enabled_for_users)](#locks-and-switches-self_service_locked-_enabled_for_users)
15. [Sending to the location and internal settlement (RoomPayment)](#sending-to-the-location-and-internal-settlement-roompayment)
16. [Admin room management interface](#admin-room-management-interface)
17. [Database models - self-service](#database-models---self-service)
18. [Key functions in `room_occupancy_service.py`](#key-functions-in-room_occupancy_servicepy)

---

## Available management modes

The mode is configured per event in the `Event.booking_mode` field and can take the following values:

| DB value | UI name | Managed inventory | Automatic email | Room lock |
|---|---|---|---|---|
| `internal` | Internal management (cart) | Yes, from the portal | No | Yes, 15 min during payment |
| `external_email` | Email to the location | Yes, statistical count | Yes, to the location on payment | No |
| `external_link` | Booking engine link | Yes, statistical count | Yes, link to the user on payment | No |
| `disabled` / not set | Disabled | No | No | No |

Room booking is active for an event only if `Event.room_booking = True` (a separate checkbox) and `booking_mode` is different from `disabled`.

---

## 1. Internal Management (cart)

### What it is
The room inventory is managed entirely by the portal: the user picks a room during checkout, the system checks availability in real time and locks it temporarily during payment.

### Full flow

```
User → Checkout → Room selection → Cart summary
       → Start payment → LOCK room (15 min) → Gateway (Stripe/PayPal/Bank transfer)
       → Payment OK → Booking confirmed, lock removed
       → Payment KO / cancelled → UNLOCK room, availability restored
```

### Step-by-step

**1. Room display** (`GET /checkout/room/<cart_id>`)
- Shows all `EventRoomAvailability` for the event
- Availability calculated as: `quantity_total − quantity_booked`
- Rooms with `available ≤ 0` show as **Sold Out** (radio button disabled)
- If ≤ 5 spots remain, shows the "Last N spots!" badge
- Allowed check-in/out dates: ±2 days relative to the event start/end

**2. Saving to the cart** (`POST /checkout/room/save`)
- Data is saved as a `CartItem` with `item_type='room'`
- Price calculated: `price_per_night × number_of_nights`
- Availability is **not yet decremented** - no lock at this point
- The user can skip the booking (the "Don't book" option)

**3. Order confirmation** (`process_payment`)
- The `CartItem` is converted into `OrderRoom` + `OrderItem`
- The order is created with status `pending_payment`
- The cart is emptied

**4. Payment start** (`GET /pay/<order_uid>`) ← this is where the lock kicks in
- `try_lock_order_rooms(order)` is called:
  - Query with `SELECT ... FOR UPDATE` (atomic DB lock, anti race-condition)
  - If `available > 0`: increments `quantity_booked`, sets `order.room_locked_until = now + ROOM_LOCK_TIMEOUT`
  - If sold out in the meantime: flash error "Sold Out", payment not started
- Default timeout: **15 minutes** (configurable with `ROOM_LOCK_TIMEOUT` in `.env`)

**5a. Payment succeeded**
- `_finalize_successful_payment()` clears `room_locked_until`
- `quantity_booked` stays incremented → the room is confirmed as booked

**5b. Payment cancelled / failed**
- `unlock_order_rooms(order)` decrements `quantity_booked` and clears the lock
- The room becomes available again for other users

**5c. Payment timeout (cron)**
- The cron job (`task 5`) calls `release_order_rooms(order)`, which decrements `quantity_booked`
- If a waiting-list order exists for the same event, it is promoted (see the Waiting List section)

### Anti race-condition
The `with_for_update()` query in `try_lock_order_rooms` prevents double booking: if two users start payment at the same instant for the last available room, the second finds `available = 0` because the first has already incremented `quantity_booked`.

---

## 2. External Management - Email to the location

### What it is
Here the portal only keeps a statistical count of booked rooms; the actual booking stays in the hands of the hotel/venue. Once payment is confirmed, an email goes out automatically to the location with the user's and booking's details.

### Full flow

```
User → Checkout → Room selection (informational, no lock)
       → Payment OK → Automatic email to the location (+ user in CC)
                      → quantity_booked incremented (statistical only)
       → Order cancellation → quantity_booked decremented
```

### Email sent on payment

- **Function**: `send_location_booking_request(order, user)` in `app/email_service.py`
- **Recipient**: `location.booking_email`, or `location.email` if not configured
- **CC**: the user's email address
- **Reply-To**: the user's email address (the location replies directly to the user)
- **Subject**: `[ConNet] Prenotazione stanza {Nome} {Cognome} - {order_uid}`
- **Content**: order data, user/profile data, room details (check-in, check-out, nights, guests)
- **Template**: `email/room_booking_request.html`

### When it is sent
- Stripe/PayPal payment: success callback in `portal_checkout.py`
- Bank transfer payment: when the admin approves the payment in `admin/finance.py`
- Manual admin confirmation: from `admin/orders.py`

### Difference from "internal"
Unlike internal mode, there is no lock during payment, and `quantity_booked` is incremented only after payment (not already at checkout): instead of locking the room, an email goes to the location, which handles the booking.

---

## 3. External Management - Booking engine link

### What it is
Here the portal steps out of the process entirely: it neither touches the actual inventory nor talks to the location. After payment the user simply gets an email with a link to the external booking engine (e.g. Booking.com, the location's website) and an optional coupon code.

### Full flow

```
User → Checkout → Room selection (declarative only)
       → Payment OK → Email to the user with link + coupon
                      → quantity_booked incremented (statistical only)
```

### Email sent on payment

- **Function**: `send_booking_engine_info(order, user)` in `app/email_service.py`
- **Recipient**: the user
- **Template**: `email/room_booking_engine.html`
- **URL**: built from `Event.booking_engine_url` with variable substitution:
  - `{EVENT_COUPON}` → replaced with `Event.booking_coupon`
  - `{ORDER_ID}` → replaced with `order.order_uid`
  - Fallback: `event.location.website` or `"#"`
- **Coupon**: `Event.booking_coupon` (if configured)

### Event configuration
- `Event.booking_engine_url`: booking engine URL (e.g. `https://hotel.example.com/book?coupon={EVENT_COUPON}&ref={ORDER_ID}`)
- `Event.booking_coupon`: discount code to pass to the engine

---

## 4. Disabled

When `Event.room_booking = False` or `booking_mode = 'disabled'`, room selection is skipped entirely during checkout, no `OrderRoom` rows are created, and the flow goes straight to the summary.

---

## Waiting List

### How it works (Internal mode only)

The waiting list only kicks in if `AppSetting.SOLD_OUT_BEHAVIOR = '2'`: when the event is sold out and a user completes checkout, their order is created with `status = 'waiting_list'` instead of `pending_payment`.

### Promotion from the waiting list

A user on the waiting list is promoted to `pending_payment` (and can then pay) in two cases:

#### A - Automatic timeout (cron)
The cron job (`task 5` in `app/cron.py`) runs periodically and:
1. Finds expired `pending_payment` orders (Stripe/PayPal: 3 days, Bank transfer: 7 days)
2. For each one:
   - Calls `release_order_rooms(order)` → decrements `quantity_booked`
   - Cancels the order (`status = 'cancelled'`)
   - Looks for the **first** `waiting_list` order for the same event (ordered by ascending `created_at`)
   - If found: promotes it to `pending_payment` and sends a notification email to the user
3. Sends a cancellation email to the user who had the spot

#### B - Manual cancellation by the user
If a user with a `paid` order cancels their own order from `/orders`:
1. `release_order_rooms(order)` → decrements `quantity_booked`
2. The first `waiting_list` order for the same event is promoted to `pending_payment`
3. Notification email sent to the promoted user

#### C - Admin cancellation
When an admin cancels a `paid` order from `/admin/orders`:
1. `release_order_rooms(order)` → decrements `quantity_booked`
2. Same waiting-list promotion logic

### Promotion order
**FIFO**: the first to join the list (the oldest `created_at`) is promoted first.

### Important note
Watch out: the waiting list is tied to the **event's** availability (total spots), not to individual room availability. A user on the list may already have a room selected, but the lock on that room only kicks in once they actually start payment after being promoted - if it has run out in the meantime, they get a "Sold Out" error and have to pick another one.

---

## Admin Configuration

### Enabling rooms for an event

From `/admin/events/<id>/edit` → "Rooms" section:

| Field | Type | Description |
|---|---|---|
| Room booking | Checkbox | Enable/disable the room module |
| Pre-selected | Checkbox | In checkout, the room is pre-selected (default: yes) |
| Mode | Select | `internal` / `external_email` / `external_link` / `disabled` |
| Booking engine URL | Text | Only for `external_link` - URL with placeholders `{EVENT_COUPON}`, `{ORDER_ID}` |
| Coupon | Text | Only for `external_link` - code to inject into the URL |

### Managing room inventory

From `/admin/events/<id>/rooms`:

1. **Initialize rooms** - creates `EventRoomAvailability` records for all the event location's rooms (default: 10 spots per room)
2. **Edit availability** - changes `quantity_total` for each room

`quantity_booked` is not manually editable by the admin (it is managed automatically by the payment/cancellation flows).

### Location configuration

Each `Location` has:
- `booking_email`: email address to which booking requests are sent (for `external_email`)
- `email`: the location's generic email (fallback if `booking_email` is empty)
- `website`: the location's website (fallback for `external_link` if `booking_engine_url` is empty)

---

## Database models involved

```
Event
├── room_booking (bool)         - enables the room module
├── room_booking_default_yes    - pre-selects in checkout
├── booking_mode                - 'internal' | 'external_email' | 'external_link' | 'disabled'
├── booking_engine_url          - booking engine URL
├── booking_coupon              - coupon code
└── room_availabilities → EventRoomAvailability[]

EventRoomAvailability
├── event_id → Event
├── room_id → LocationRoom
├── quantity_total              - total spots configured by the admin
├── quantity_booked             - occupied spots (locked + paid for internal; paid for external)
└── available (property)        - max(0, total - booked)

LocationRoom
├── location_id → Location
├── price_per_night
├── max_guests
└── translations → LocationRoomTranslation[]

Order
├── status                      - 'waiting_list' | 'pending_payment' | 'paid' | 'cancelled' | ...
├── room_locked_until           - DateTime: expiry of the temporary lock (internal only)
└── room_booking → OrderRoom (uselist=False)

OrderRoom
├── order_id → Order
├── room_id → LocationRoom
├── room_name_snapshot          - room name snapshot at the time of booking
├── check_in, check_out (Date)
├── nights, guests
└── total_price
```

### Key functions in `app/services/inventory_service.py`

| Function | When called | What it does |
|---|---|---|
| `try_lock_order_rooms(order)` | Payment start | Locks the room with FOR UPDATE, increments `quantity_booked`, sets the lock timeout |
| `unlock_order_rooms(order)` | Payment cancellation / failure | Decrements `quantity_booked`, clears the lock |
| `release_order_rooms(order)` | Order cancellation (cron/admin/user) | Decrements `quantity_booked` for the order and linked children |
| `increment_external_room_stats(order)` | Payment confirmed (`external_email` only) | Increments the statistical count |
| `decrement_external_room_stats(order)` | Order cancellation (`external_email` only) | Decrements the statistical count |

---

## Self-service room management (post-purchase)

### What it is

For events in `booking_mode = 'internal'`, once the order (`order_kind = 'room_stay'`) is paid an **`EventRoom`** row is created: an entity that outlives the single `Order` that generated it and becomes the source of truth for this mode, in place of `OrderRoom` (which remains the only source for `external_email`/`external_link`, where `EventRoom` doesn't exist).

Unlike the plain booking described in the previous sections, an `EventRoom`:
- can have **multiple occupants** (owner + guests), not just the buyer;
- can be **transferred** to another user;
- can undergo **post-purchase changes** (date change, room type change, full cancellation) with a possible economic adjustment;
- can be **locked** by staff (`self_service_locked`), or have entire categories of operations disabled for users at the event level (`EventRoomSettings.*_enabled_for_users`).

`finalize_room_stay_order(order)` (`app/services/inventory_service.py`) creates the `EventRoom`: called by the central payment finalizer when the `room_stay` order flips to `paid`, it generates `EventRoom` + `EventRoomOccupant` (role `owner`) + `RoomPayment` (kind `purchase`, status `da_girare`) in one go, sends the summary email with a `.ics` file (no fiscal receipt is ever generated for this `order_kind`), and, if `EventRoomSettings.location_send_mode == 'immediate'`, forwards the summary to the location right away.

If, at the moment of payment, the user already has an active `EventRoom` for the same event - an edge case: a previous cancellation still in progress or rejected right while this second order was being paid - the new room is **not** assigned, and a Telegram alert goes to staff for manual intervention.

### Who can do what

Every self-service action (transfer, cancellation, date change, type change) is available:
- on the user side, via `/user/rooms/*` (`portal_rooms.py`) and via the Telegram bot (commands `/trasferimento`/`/transfer`, `/cancellazione`/`/cancel_room`, `/date_disponibili`/`/show_dates`, `/elenco_camere`/`/show_rooms_type`, etc. - see [`README-TELEGRAM_EN.md` § 6bis](README-TELEGRAM_EN.md#6bis-room-self-service-commands) for the full list of bot commands, not duplicated here);
- on the staff side, via `/admin/events/<id>/rooms/manage` (`admin/events.py`), without the constraints that apply to self-service (time cutoff, `*_enabled_for_users` flag, `self_service_locked` lock).

The functions `admin_execute_transfer`, `admin_execute_cancellation`, `admin_execute_type_change`, `admin_execute_date_change`, `admin_move_occupant`, `admin_set_room_lock`, `admin_create_room_order` (all in `room_occupancy_service.py`) are the staff counterparts of the same self-service functions: same domain logic, but without the approval/confirmation step that in the user flow is up to someone else (the transfer recipient, or staff itself).

---

## Multiple occupants and invitations

### Model

Every active or historical occupant of an `EventRoom` is a **`EventRoomOccupant`** row (`role`: `owner` / `guest`; `status`: `active` / `pending_confirmation` / `removed`), with a unique constraint on `(event_room_id, user_id)`: a user removed and later re-invited to the same room **reactivates** the existing row instead of spawning a second one. That's why `respond_to_invitation`/`execute_ownership_transfer` always look for an existing occupant first before creating a new one.

### How to get into a room

Two paths, both modeled with **`RoomInvitation`** (the `kind` field distinguishes the direction):
- **`invite`** - the owner invites a specific user (searched among "users without a room for the event" via `search_invitable_users`/`get_users_without_room`); approved by the **candidate**.
- **`request`** - a user asks to join a public room (`EventRoom.join_mode = 'public'`, visible via `get_rooms_with_free_slots`); approved by the **owner**.

`respond_to_invitation(invitation, accept)` handles both cases: if accepted, it checks that the candidate doesn't already have another room for the event (`get_user_room_for_event`) and that there is space (`capacity` vs active occupants), then creates/reactivates the `EventRoomOccupant` as `guest`. Accepting automatically **cancels** every other pending invitation/request from the same user for other rooms of the same event (having two rooms for the same event wouldn't make sense).

A guest can leave voluntarily with `leave_room` (the owner can't: they must first transfer ownership); the owner can remove a guest with `remove_occupant`. Both actions bring the occupant to `status = 'removed'`, never deleted: it stays for history.

### Room visibility and settings

The owner controls, via `update_room_settings`: `custom_name` (custom name, otherwise the displayed name is "Room of {public nickname}" - see `EventRoom.display_name`), `join_mode` (`private`/`public`), `hide_from_list` (hides the room from the public list of rooms with free spots), `hide_dates` (hides the dates from other users).

---

## Ownership transfer

Modeled with **`RoomOwnershipTransfer`**, life cycle: `pending_target_confirmation` → (`pending_staff_approval` if needed) → `approved` / `rejected` / `rejected_by_staff` / `cancelled`.

```
Owner proposes a transfer (create_ownership_transfer)
    → Notification to the recipient (email + Telegram)
    → Recipient accepts/rejects (respond_to_ownership_transfer)
        → Rejects: status = 'rejected'
        → Accepts, within threshold_days OR transfer_requires_staff=True:
              status = 'pending_staff_approval' → queue /admin/queue/room-requests
              → Staff decides (staff_decide_ownership_transfer)
        → Accepts, otherwise: immediate execution (execute_ownership_transfer)
```

**GDPR note**: `check_gdpr_guard_rails()` (`app/services_gdpr.py`) uses the non-terminal states of `RoomOwnershipTransfer` (and likewise `RoomInvitation` in `pending` status, unfinished `RoomCancellationRequest`/`RoomDateChangeRequest`/`RoomTypeChangeRequest`, or an `EventRoom` where the user is owner with other active occupants) as **guard rails**: they block GDPR anonymization for as long as room situations remain open - see `README-GDPR_EN.md`.

`_needs_staff_for_transfer(room)` decides whether staff approval is needed: explicit `EventRoomSettings.transfer_requires_staff`, or if within `modification_threshold_days` of the event (the same threshold used by cron Task 6 for mandatory sending - see "See code for details" below).

`execute_ownership_transfer` applies the change: checks the recipient doesn't already have another room for the event (otherwise the transfer fails and moves to `rejected`), moves `owner_user_id`, leaves the previous owner as a `guest` if there is capacity or removes them otherwise, and if the room had already been sent to the location (`location_send_status == 'sent'`) automatically sends a **rectification** email.

---

## Room cancellation

Modeled with **`RoomCancellationRequest`**, life cycle: `pending_staff_approval` → `approved` / `rejected` / `cancelled` (withdrawn by the requester).

```
Owner requests cancellation (create_cancellation_request)
    → If staff is not needed (_needs_staff_for_cancellation=False): executed immediately
    → If staff is needed: queue /admin/queue/room-requests → staff_decide_cancellation_request
```

`execute_cancellation` closes all active occupants (`status = 'removed'`), marks the room `status = 'cancelled'`, and cascades cancellation, via `cancel_pending_room_change_requests`, to every date/type change request still in progress on that room: this exists to stop an adjustment paid after cancellation from landing on a room that no longer exists (it generates credit/a refund queue entry instead). If the purchase order was `paid`/`pending_cancellation` it gets finalized with `cancel_order_cascade(force=True)`, and if the room had already been sent to the location, a rectification email goes out automatically.

`cancel_pending_room_change_requests` must be called from **every** point that closes a room, not just from `execute_cancellation`: `cancel_order_cascade` also calls it when closing descendant `EventRoom`s (via `order_path`) of a cancelled ticket/membership - a different path from the self-service `RoomCancellationRequest`, but the same problem to solve.

While a cancellation request is `pending_staff_approval`, the user cannot buy a second room for the same event (`has_pending_room_cancellation`): otherwise, if the request were rejected, they'd end up with two rooms.

---

## Date changes and type changes

Two parallel and almost identical models - **`RoomDateChangeRequest`** (check-in/check-out) and **`RoomTypeChangeRequest`** (room type/bed count) - with the same life cycle: `pending_staff_approval` → (`pending_payment` only for an increase) → `executed` / `rejected` / `cancelled`.

```
Owner requests a change (create_date_change_request / create_type_change_request)
    → Validations: cutoff, competing requests on the same room, date/capacity limits
    → Adjustment calculation (compute_date_change_amount / compute_type_change_amount)
    → If staff is needed: queue /admin/queue/room-requests → staff_decide_*_request
    → Otherwise: _advance_*_request executes immediately
        → Increase (extend/increase): creates a child Order (order_kind='room_date_change'/'room_type_change'),
          applies leftover credit if available, if it covers everything it FINALIZES IMMEDIATELY (CREDIT-OFFSET);
          otherwise it stays 'pending_payment' pending the normal order payment flow
        → Decrease (reduce/decrease): applied IMMEDIATELY (the dates/type change right away),
          generates net credit via a CreditLedgerEntry (entry_type='room_reduction') - see
          README-REFUNDS_EN.md for the fee-netting and refund-queue details
```

Points to note (See code for exact formulas):
- The adjustment always includes the per-person/per-night tourist tax of the location, multiplied by the room's capacity.
- For a **decrease**, the refund no longer blocks anything, unlike the old pre-Phase-7 behavior (tracked in `README-REFUNDS_EN.md`): once executed, the change is already effective and the resulting net credit goes into the refund queue like any other credit.
- For an **increase**, if the remaining amount after credit is zero, the order is finalized directly with a `"CREDIT-OFFSET"` transaction (the same pattern used elsewhere in the system for an order fully paid with leftover credit).
- The cutoff (`modification_threshold_days`) for date/type changes is a **total block** on the request (`_date_change_blocked_by_cutoff`/`_type_change_blocked_by_cutoff`) - different from the "staff-approval-only" gate used for transfer/cancellation with the same threshold. There is a **second, independent cutoff**, `EventRoomSettings.post_purchase_modification_window_days` (default 15, the same pattern as `EventTicketSettings.post_purchase_modification_window_days` on the ticket side): it counts days from the purchase (not from the event) and, if expired, specifically blocks executing a date/type **decrease** with the error "Too many days have passed since the purchase: the reduction is no longer available" - independently of `modification_threshold_days`.
- Withdrawing a still-pending request (`cancel_date_change_request`/`cancel_type_change_request`) also cancels any linked `pending_payment` adjustment order and, if the user had already confirmed the use of leftover credit at `choose_payment_method`, restores it (`revert_credit_consumption`) - credit is no longer automatically consumed just by creating the request, only on the user's explicit confirmation.
- A room type change also updates the room availability counters (`swap_room_type_availability`, only for `booking_mode='internal'`).

`finalize_date_change_payment(order)` / `finalize_type_change_payment(order)` are the points called by the central payment finalizer (`_finalize_successful_payment` in `app/blueprints/portal/portal_checkout.py` - see the Payments section in `CLAUDE.md`) when the adjustment order (`order_kind='room_date_change'`/`'room_type_change'`) is marked `paid`: they materially apply the already-validated change.

---

## Locks and switches (self_service_locked, *_enabled_for_users)

Two independent lock levels:

| Level | Field | Effect |
|---|---|---|
| Single room | `EventRoom.self_service_locked` | Staff locks/unlocks (`admin_set_room_lock`) all self-service actions on THAT specific room |
| Entire event, per action type | `EventRoomSettings.transfer_enabled_for_users` / `cancellation_enabled_for_users` / `date_change_enabled_for_users` / `type_change_enabled_for_users` | If `False`, that action is disabled for users on THE WHOLE event; staff can still perform it via admin tools (`feature_enabled_for_users` only evaluates the flag, the staff bypass is up to the caller) |

Not to be confused with `*_requires_staff` (`transfer_requires_staff`, `cancellation_requires_staff`, `date_change_requires_staff`, `type_change_requires_staff`): these don't disable the action, they just put it in the staff-approval queue instead of running it immediately.

---

## Sending to the location and internal settlement (RoomPayment)

Every `EventRoom` has `location_send_status` (`pending`/`sent`) and `location_sent_at`. The actual sending happens via `send_rooms_to_location(event_rooms)` (`app/services/inventory_service.py`): email + summary spreadsheet to the location, then it marks the rooms `sent` and updates `EventRoomSettings.last_batch_sent_at` (any send, even a manual one, resets the `interval_days` timer). If the send fails, the exception propagates and no room stays marked `sent` - they remain `pending` for a later attempt.

`EventRoomSettings.location_send_mode` governs when the automatic send kicks in: `None` (manual only), `immediate` (on every new purchase), `batch_count` (every N accumulated rooms), `interval_days` (every N days from `location_send_interval_start_date`). Regardless of this setting there's a safety net tied to `modification_threshold_days`: with N days left before the event, everything still `pending` gets sent anyway (cron logic - see code for the exact task details).

Any change **after** sending (transfer, cancellation, date/type change) on a room already `sent` automatically generates a **rectification** email to the location (`send_room_transfer_rectification_email`, `send_room_cancellation_rectification_email`, `send_room_date_change_rectification_email`, `send_room_type_change_rectification_email`); if sending the rectification fails, the operation isn't blocked, but a Telegram alert goes to staff.

Money collected for each room (purchase + any adjustments) is tracked row by row in **`RoomPayment`** (`kind`, `amount`, `status`: `da_girare`/`girato`): this is the internal settlement ledger toward the location, the basis for "settled to the location" and for the RUNTS report (see `README-DATABASE_EN.md`/the RUNTS plans for the rest). `mark_room_payments_as_girato(payment_ids, reference, admin_user)` marks payments as settled in batch.

---

## Admin room management interface

Besides the configuration/inventory pages already described in "Admin Configuration", staff with the `event.rooms.manage` permission find, under `/admin/events/<id>/rooms/*`:

| Route | What it does |
|---|---|
| `/rooms/manage` | List of active rooms for the event, with search by owner/name/type |
| `/rooms/calendar` | Calendar view (`compute_room_calendar_grid`): one row per room, highlights pending requests |
| `/rooms/stats` | Event statistics (`compute_room_event_stats`): occupancy by type, sales/cancellation trends, revenue, staff response times |
| `/stats/rooms/compare` | Multi-event comparison (`compute_room_events_comparison`) |
| `/rooms/<room_id>/manage-modal` | Detail/management modal for a single room |
| `/rooms/<room_id>/move-occupant` | Move an occupant to another room (`admin_move_occupant`) |
| `/rooms/<room_id>/remove-occupant` | Removes an occupant |
| `/rooms/<room_id>/settings` | Updates the room's settings |
| `/rooms/<room_id>/transfer` | Direct transfer without recipient confirmation (`admin_execute_transfer`) |
| `/rooms/<room_id>/cancel` | Direct cancellation (`admin_execute_cancellation`) |
| `/rooms/<room_id>/type-change` | Direct type change (`admin_execute_type_change`) |
| `/rooms/<room_id>/date-change` | Direct date change (`admin_execute_date_change`) |
| `/rooms/add` | Assigns a new room to a user (`admin_create_room_order` - creates only the order, the `EventRoom` is created on payment) |
| `/rooms/settings` | `EventRoomSettings` settings page for the event |
| `/room-bookings`, `/room-bookings/settings`, `/room-bookings/send` | Configuration and manual/batch sending to the location |

The cross-event queue of requests awaiting a staff decision (transfers, cancellations, date/type changes) is **`/admin/queue/room-requests`** (same `event.rooms.manage` permission), with the corresponding decision routes `/queue/room-requests/<type>/<id>/decide`.

---

## Database models - self-service

```
EventRoomSettings
├── event_id → Event (unique)                        - one row per event
├── location_send_mode                                - None | 'immediate' | 'batch_count' | 'interval_days'
├── location_send_batch_count / location_send_interval_days / location_send_interval_start_date
├── last_batch_sent_at
├── modification_threshold_days (default 15)          - days-to-event threshold: total block (date/type) or staff gate (transfer/cancel)
├── post_purchase_modification_window_days (default 15) - days-since-purchase threshold: specifically blocks executing a date/type reduction (independent of the threshold above, same pattern as EventTicketSettings)
├── room_reminder_days_1/2/3 (default 7/2/1)           - See code for reminder details
├── transfer_requires_staff / cancellation_requires_staff / date_change_requires_staff / type_change_requires_staff (default True)
└── transfer_enabled_for_users / cancellation_enabled_for_users / date_change_enabled_for_users / type_change_enabled_for_users (default True)

EventRoom
├── event_id → Event
├── location_room_id → LocationRoom
├── room_type_name_snapshot                            - ALWAYS this for content sent to the location, never display_name
├── custom_name                                        - custom name set by the owner
├── owner_user_id → User
├── check_in, check_out (Date), capacity
├── join_mode                                          - 'private' | 'public'
├── location_send_status ('pending'/'sent'), location_sent_at
├── hide_from_list, hide_dates                         - visibility set by the owner
├── self_service_locked                                - staff lock on this single room
├── status                                              - 'active' | 'cancelled'
├── purchase_order_id → Order (unique, nullable)        - the room_stay order that originated it
├── occupants → EventRoomOccupant[]
├── invitations → RoomInvitation[]
├── ownership_transfers → RoomOwnershipTransfer[]
├── cancellation_requests → RoomCancellationRequest[]
├── date_change_requests → RoomDateChangeRequest[]
├── type_change_requests → RoomTypeChangeRequest[]
├── payments → RoomPayment[]
├── display_name (property)                             - custom_name, otherwise "Room of {public nickname}"
└── active_occupants_sorted (property)                  - owner first, then alphabetical

EventRoomOccupant  (unique: event_room_id + user_id)
├── event_room_id → EventRoom
├── user_id → User
├── role                                                 - 'owner' | 'guest'
└── status                                               - 'active' | 'pending_confirmation' | 'removed'

RoomInvitation
├── event_room_id → EventRoom
├── kind                                                 - 'invite' (owner→user) | 'request' (user→owner)
├── candidate_user_id → User
└── status                                               - 'pending' | 'accepted' | 'rejected' | 'cancelled'

RoomOwnershipTransfer
├── event_room_id → EventRoom
├── from_user_id / to_user_id → User
├── status          - 'pending_target_confirmation' | 'pending_staff_approval' | 'approved' | 'rejected' | 'rejected_by_staff' | 'cancelled'
├── target_confirmed_at
└── staff_decision_by_user_id / staff_decision_at / staff_decision_reason

RoomCancellationRequest
├── event_room_id → EventRoom
├── requester_user_id → User
├── status          - 'pending_staff_approval' | 'approved' | 'rejected' | 'cancelled'
└── staff_decision_by_user_id / staff_decision_at / staff_decision_reason

RoomDateChangeRequest / RoomTypeChangeRequest
├── event_room_id → EventRoom
├── requester_user_id → User
├── change_type                - date: 'extend'/'reduce' - type: 'increase'/'decrease'
├── (date) requested_check_in, requested_check_out  |  (type) new_location_room_id, new_room_name_snapshot, new_capacity
├── amount_difference           - positive = owed, negative = to be refunded
├── requested_payment_method    - 'Stripe' | 'PayPal' | 'Bonifico', only if a payment is due
├── status                      - 'pending_staff_approval' | 'pending_payment' | 'executed' | 'rejected' | 'cancelled'
├── related_order_id → Order    - the adjustment order, increase only
├── staff_decision_by_user_id / staff_decision_at / staff_decision_reason
└── refund_confirmed_at / refund_confirmed_by_user_id / refund_note
    - historical fields pre-RefundRecord, no longer written by new reductions
      (see `README-REFUNDS_EN.md`)

RoomPayment
├── event_room_id → EventRoom
├── order_id → Order
├── location_id → EventLocation
├── amount
├── kind                         - See code for exact values (e.g. 'purchase')
├── status                       - 'da_girare' | 'girato'
└── girato_at / girato_reference / girato_by_user_id
```

---

## Key functions in `room_occupancy_service.py`

| Function | What it does |
|---|---|
| `get_user_room_for_event(user, event_id)` | The user's active `EventRoom` (as owner or occupant) for the event, or None |
| `get_visible_rooms_for_event` / `get_rooms_with_free_slots` / `get_available_room_types` | Lists for the room search/join/type-change UIs |
| `search_invitable_users` / `get_users_without_room` / `find_user_by_id_member` | Search for invitable users (excludes those who already have a room for the event) |
| `feature_enabled_for_users(room, feature)` | Reads the `EventRoomSettings.*_enabled_for_users` flag for a feature |
| `create_invitation` / `cancel_invitation` / `respond_to_invitation` | Life cycle of an invitation/join request |
| `leave_room` / `remove_occupant` | Voluntary exit / removal of a guest |
| `update_room_settings` | Updates the room's name, join mode, visibility |
| `create_ownership_transfer` / `respond_to_ownership_transfer` / `execute_ownership_transfer` / `staff_decide_ownership_transfer` / `cancel_ownership_transfer` | Full life cycle of ownership transfer |
| `create_cancellation_request` / `execute_cancellation` / `staff_decide_cancellation_request` / `cancel_cancellation_request` | Full life cycle of room cancellation |
| `cancel_pending_room_change_requests(room)` | Cancels/closes into the refund queue the pending/executed change requests when a room is closed - must be called from every point that closes a room |
| `create_date_change_request` / `_advance_date_change_request` / `_apply_date_change` / `staff_decide_date_change_request` / `cancel_date_change_request` / `finalize_date_change_payment` | Full life cycle of a date change |
| `create_type_change_request` / `_advance_type_change_request` / `_apply_type_change` / `staff_decide_type_change_request` / `cancel_type_change_request` / `finalize_type_change_payment` | Full life cycle of a type change |
| `compute_date_change_amount` / `compute_type_change_amount` | Preview of the adjustment amount without creating any request (also used by the Telegram bot) |
| `admin_move_occupant` / `admin_set_room_lock` / `admin_execute_transfer` / `admin_execute_cancellation` / `admin_execute_type_change` / `admin_execute_date_change` / `admin_create_room_order` | Staff counterparts of the self-service actions, without the user-side constraints |
| `compute_room_calendar_grid` / `compute_room_event_stats` / `compute_room_events_comparison` | Data for the admin Calendar/Statistics/Comparison views |
| `get_current_active_rooms_for_user` | The user's current room bookings across all booking modes, used by the Telegram bot and dashboard |

### Key functions in `app/services/inventory_service.py` (self-service)

| Function | When called | What it does |
|---|---|---|
| `finalize_room_stay_order(order)` | `room_stay` order marked `paid` | Creates `EventRoom` + `EventRoomOccupant` (owner) + `RoomPayment`, sends summary email with `.ics`, immediate send to the location if configured |
| `send_rooms_to_location(event_rooms)` | Batch/immediate/manual | Sends email+Excel to the location, marks rooms `sent`, updates `last_batch_sent_at` |
| `mark_room_payments_as_girato(payment_ids, reference, admin_user)` | Admin action (internal settlement) | Marks `RoomPayment`s as `girato` in batch, with bank transfer reference |
