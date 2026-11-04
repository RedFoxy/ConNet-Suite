# Room management: technical documentation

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

The mode is set per event in the `Event.booking_mode` field. Allowed values:

| DB value | UI name | Managed inventory | Automatic email | Room lock |
|---|---|---|---|---|
| `internal` | Internal management (cart) | Yes, from the portal | No | Yes, hold during payment (`PAYMENT_HOLD_MINUTES`, default 30 min) |
| `external_email` | Email to the location | Yes, statistical count | Yes, to the location on payment | No |
| `external_link` | Booking engine link | Yes, statistical count | Yes, link to the user on payment | No |
| `disabled` / not set | Disabled | No | No | No |

In `external_link` the email with the link (`{EVENT_COUPON}` and `{ORDER_ID}` replaced) is sent by `_finalize_successful_payment`, one per order. If neither `booking_engine_url` nor the location website is set, no email is sent: a warning is logged and a `send_staff_alert` with the order is raised.

Room booking is active for an event only if `Event.room_booking = True` (a separate checkbox) and `booking_mode` is different from `disabled`.

---

## 1. Internal Management (cart)

### What it is
The room inventory is managed entirely by the portal: the user picks a room during checkout, the system checks availability in real time and locks it temporarily during payment.

### Full flow

```
User → Checkout → Room selection → Cart summary
       → Start payment → LOCK room (PAYMENT_HOLD_MINUTES, default 30 min) → Gateway (Stripe/PayPal/Bank transfer)
       → Payment OK → Booking confirmed, lock removed
       → Payment KO / cancelled → UNLOCK room, availability restored
```

### Step-by-step

**1. Room display** (`GET /checkout/room/<cart_id>`)
- Shows all `EventRoomAvailability` for the event
- Availability calculated as: `quantity_total − quantity_booked`
- Rooms with `available ≤ 0` show as "Sold Out" (radio button disabled)
- If ≤ 5 spots remain, shows the "Last N spots!" badge
- Allowed check-in/out dates: ±2 days relative to the event start/end

**2. Saving to the cart** (`POST /checkout/room/save`)
- Data is saved as a `CartItem` with `item_type='room'`
- Price calculated: `price_per_night × number_of_nights`
- Availability is not yet decremented: no lock at this point
- The user can skip the booking (the "Don't book" option)

**3. Order confirmation** (`process_payment`)
- The `CartItem` is converted into `OrderRoom` + `OrderItem`
- The order is created with status `pending_payment`
- The cart is emptied

**4. Hold and payment start** (`GET /pay/<order_uid>` → `pay_order_retry`; Bonifico: already in `process_payment`/`choose_payment_method`) ← the lock happens here
- `place_order_hold(tree, until)` (`app/services/order_hold_service.py`) is called; it takes the row lock on the items, then calls `try_lock_order_rooms(order, until, commit=False)` (no intermediate commit) and re-checks availability:
  - `until` = `now + PAYMENT_HOLD_MINUTES` (Stripe/PayPal, default 30 minutes) or `TIMEOUT_WIRE` days (Bonifico); POS: sale expiry
  - `try_lock_order_rooms` uses `SELECT ... FOR UPDATE` (atomic DB lock, anti race-condition); if `available > 0` it increments `quantity_booked` and sets `order.hold_until`; with an already active hold it extends it without touching the counters
  - If the room or an item sold out in the meantime: hold restored, payment not started ("items unavailable" / "Sold Out" flow)
- `ROOM_LOCK_TIMEOUT` no longer exists. Details: [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md).

**5a. Payment succeeded**
- `_finalize_successful_payment()` clears `hold_until`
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
The portal only keeps a statistical count of booked rooms; the hotel/venue handles the booking. Once payment is confirmed, an automatic email goes to the location with the user's and booking's details.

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
Unlike internal mode, there is no lock during payment and `quantity_booked` is incremented only after payment, not at checkout. Instead of locking the room, an email goes to the location, which handles the booking.

---

## 3. External Management - Booking engine link

### What it is
The portal does not touch the actual inventory and does not contact the location. After payment the user gets an email with a link to the external booking engine (e.g. Booking.com, the location's website) and an optional coupon code.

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
  - Fallback: `event.location.website` if `booking_engine_url` is empty. No `#` fallback: without a usable URL (empty `booking_engine_url`, missing location or location without website) the email is not sent, a warning is logged and `send_staff_alert` notifies staff with the order
- **Return value**: `bool` (`True` if the email was sent, `False` otherwise)
- **Coupon**: `Event.booking_coupon` (if configured)

### Event configuration
- `Event.booking_engine_url`: booking engine URL (e.g. `https://hotel.example.com/book?coupon={EVENT_COUPON}&ref={ORDER_ID}`)
- `Event.booking_coupon`: discount code to pass to the engine

---

## 4. Disabled

When `Event.room_booking = False` or `booking_mode = 'disabled'`, room selection is skipped entirely during checkout, no `OrderRoom` rows are created, and the flow goes straight to the summary.

---

## Waiting List

Full rules in [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md). Summary (Internal mode only):

### Entering the list
- Events **with staff approval**: the order always goes through `pending_approval`, even when the event is full; on approval, if the event is full, it becomes `waiting_list` (in-app notification `membership_approved_waitlist`).
- Events **without approval**: with `AppSetting.SOLD_OUT_BEHAVIOR = '2'` and a sold-out event, the order is created as `waiting_list` instead of `pending_payment`.

### Promotion
`promote_waiting_list(event_id)` (`order_hold_service.py`) promotes in queue order only when real room exists (ticket lines: tier + event capacity, checked under row lock on `Event`/`EventTicket`, one transaction per order). It is called by:
- `cancel_order_cascade` (user, admin or timeout cancellation of an order that occupied seats);
- cron Task 5c, for every future event with `waiting_list` orders (covers seats freed by expired holds).

Cron Task 5 no longer promotes directly: it cancels expired orders (for promoted orders at the end of the hold, `release_order_rooms` included) and promotion goes through the functions above.

The promoted order becomes `pending_payment` with `waitlist_promoted_at = now` and a `WAITING_LIST_HOLD_HOURS` hold (default 24) on the order and its room children, applied together via `place_order_hold`; it receives `notify_waiting_list_promoted` (in-app + email + Telegram). If it is not paid within the hold, the order is cancelled and the seat moves to the next in line.

### Promotion order
`ORDER BY COALESCE(approved_at, created_at), id`: approval date for events with approval, arrival order (`created_at`) otherwise. `created_at` is not modified by promotion.

### Note
Promotion depends on tickets only (the event's seats), not on the individual room: the promoted user's room is locked together with the hold if available; if it sold out meanwhile, the user finds out at payment ("Sold Out"/items unavailable flow) and must pick another one.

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

1. **Initialize rooms**: creates `EventRoomAvailability` records for all the event location's rooms (default: 10 spots per room)
2. **Edit availability**: changes `quantity_total` for each room
3. **Force Recount**: recalculates `quantity_booked` (per type and pool cap) from real data (`Order`+`OrderRoom`), instead of trusting the incremental counter

`quantity_booked` is not manually editable by the admin: it is incremented/decremented automatically by the payment/cancellation flows (`try_lock_order_rooms`/`unlock_order_rooms`/`release_order_rooms`, see below). Being a counter maintained by running totals rather than recomputed from the actual order state, it can drift over time. **Real bug reported 2026-09-18**: a room showed as "booked" with no active order linked at all (every `room_stay` `Order` for that room/event was already `cancelled`), exact root cause not identifiable after the fact on historical data (no per-lock/release application log). The "Force Recount" button (`admin.event_rooms_recount`, `recount_event_room_availability` in `app/services/inventory_service.py`) recalculates every `EventRoomAvailability.quantity_booked` and any linked `EventRoomPoolAvailability.quantity_booked` by counting the `room_stay` `Order`s genuinely active for that room/event, with the same definition of "occupied" used by `try_lock_order_rooms`/`_release_single_room`: `status` in (`paid`, `pending_cancellation`), or `pending_payment`/`pending_membership` with `hold_until` still in the future (single predicate `occupying_order_filter`, see [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md)). Shows a flash with the detail of every corrected value (or confirms "no discrepancy" if already aligned). Use it when a count looks suspicious, not as routine maintenance.

Each per-type "Booked" number is also a direct link to `/admin/users?bought_event_id=<event_id>&bought_room_id=<room_id>`, reusing the existing users-page filter (`bought_room_id`, join on `OrderRoom.room_id`, same pattern as the `bought_ticket_id` filter for tickets) to list who actually holds that room type. The aggregated pool total stays without a link, since it is not a single room type.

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
├── hold_until                  - DateTime: expiry of the availability hold (ex room_locked_until)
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
| `unlock_order_rooms(order)` | Order cancellation, expired hold being re-taken, gateway session not created (`release_order_hold`); not on Stripe/PayPal cancel/denial (the hold expires on its own) | Decrements `quantity_booked`, clears the lock |
| `release_order_rooms(order)` | Order cancellation (cron/admin/user) | Decrements `quantity_booked` for the order and linked children |
| `increment_external_room_stats(order)` | Payment confirmed (`external_email` only) | Increments the statistical count |
| `decrement_external_room_stats(order)` | Order cancellation (`external_email` only) | Decrements the statistical count |
| `recount_event_room_availability(event)` | "Force Recount" button (admin) | Recomputes `quantity_booked` (per type + pool) from the actual `Order`/`OrderRoom` data, fixing the drift of the incremental counter |

---

## Self-service room management (post-purchase)

### What it is

For events in `booking_mode = 'internal'`, once the order (`order_kind = 'room_stay'`) is paid an `EventRoom` row is created: an entity that outlives the single `Order` that generated it and becomes the source of truth for this mode, in place of `OrderRoom` (which remains the only source for `external_email`/`external_link`, where `EventRoom` doesn't exist).

Unlike the plain booking described in the previous sections, an `EventRoom`:
- can have multiple occupants (owner + guests), not just the buyer;
- can be transferred to another user;
- can undergo post-purchase changes (date change, room type change, full cancellation) with a possible economic adjustment;
- can be locked by staff (`self_service_locked`), or have entire categories of operations disabled for users at the event level (`EventRoomSettings.*_enabled_for_users`).

`finalize_room_stay_order(order)` (`app/services/inventory_service.py`) creates the `EventRoom`: called by the central payment finalizer when the `room_stay` order flips to `paid`, it generates `EventRoom` + `EventRoomOccupant` (role `owner`) + `RoomPayment` (kind `purchase`, status `da_girare`) in one go, sends the summary email with a `.ics` file (no fiscal receipt is ever generated for this `order_kind`), and, if `EventRoomSettings.location_send_mode == 'immediate'`, forwards the summary to the location right away.

If, at the moment of payment, the user already has an active `EventRoom` for the same event (edge case: a previous cancellation still in progress or rejected right while this second order was being paid), the new room is not assigned and a Telegram alert goes to staff for manual intervention.

### Who can do what

Every self-service action (transfer, cancellation, date change, type change) is available:
- on the user side, via `/user/rooms/*` (`portal_rooms.py`) and via the Telegram bot (commands `/trasferimento`/`/transfer`, `/cancellazione`/`/cancel_room`, `/date_disponibili`/`/show_dates`, `/elenco_camere`/`/show_rooms_type`, etc.; full list of bot commands in [`README-TELEGRAM_EN.md` § 6bis](README-TELEGRAM_EN.md#6bis-room-self-service-commands));
- on the staff side, via `/admin/events/<id>/rooms/manage` (`admin/events.py`), without the constraints that apply to self-service (time cutoff, `*_enabled_for_users` flag, `self_service_locked` lock).

The functions `admin_execute_transfer`, `admin_execute_cancellation`, `admin_execute_type_change`, `admin_execute_date_change`, `admin_move_occupant`, `admin_set_room_lock`, `admin_create_room_order` (all in `app/services/room_admin_service.py`) are the staff counterparts of the same self-service functions: same domain logic, but without the approval/confirmation step that in the user flow is up to someone else (the transfer recipient, or staff itself).

---

## Multiple occupants and invitations

### Model

Every active or historical occupant of an `EventRoom` is an `EventRoomOccupant` row (`role`: `owner` / `guest`; `status`: `active` / `pending_confirmation` / `removed`), with a unique constraint on `(event_room_id, user_id)`: a user removed and later re-invited to the same room reactivates the existing row instead of spawning a second one. That's why `respond_to_invitation`/`execute_ownership_transfer` always look for an existing occupant before creating a new one.

### How to get into a room

Two paths, both modeled with `RoomInvitation` (the `kind` field distinguishes the direction):
- `invite`: the owner invites a specific user (searched among "users without a room for the event" via `search_invitable_users`/`get_users_without_room`); approved by the candidate.
- `request`: a user asks to join a public room (`EventRoom.join_mode = 'public'`, visible via `get_rooms_with_free_slots`); approved by the owner.

`respond_to_invitation(invitation, accept)` handles both cases: if accepted, it checks that the candidate doesn't already have another room for the event (`get_user_room_for_event`) and that there is space (`capacity` vs active occupants), then creates/reactivates the `EventRoomOccupant` as `guest`. Accepting automatically cancels every other pending invitation/request from the same user for other rooms of the same event (having two rooms for the same event wouldn't make sense).

A guest can leave voluntarily with `leave_room` (the owner can't: they must first transfer ownership); the owner can remove a guest with `remove_occupant`. Both actions bring the occupant to `status = 'removed'`, never deleted: it stays for history.

### Room visibility and settings

The owner controls, via `update_room_settings`: `custom_name` (custom name, otherwise the displayed name is "Room of {public nickname}", see `EventRoom.display_name`), `join_mode` (`private`/`public`), `hide_from_list` (hides the room from the public list of rooms with free spots), `hide_dates` (hides the dates from other users).

**Private profile.** A room is listed (`room_listed`) only when `hide_from_list` is off and the owner's profile is public (`owner_profile_public`: approved profile, `show_in_public_list` and a public name). `hide_if_owner_private` turns `hide_from_list` on when the room is created and when the owner changes; `hide_rooms_if_profile_private` does it on active rooms when the owner makes the profile private (public profile page or admin tab). Migration `d7f3b9e2a5c4` applied it to existing rooms. While the profile is private the owner can't clear the box: `update_room_settings` sets it again, the website shows the box disabled with a notice, and the bot command replies with a public-profile button. When the profile becomes public again the room stays hidden until the owner clears the box. Staff pass `by_staff=True` from the admin panel and can show it anyway.

In public lists (other rooms' cards, the info modal for people outside the room) someone with a private profile appears as "Private profile", with no name, avatar or link (`person_visible_to`, `person_visible` in templates). Roommates, people with a pending invitation to that room and staff still see the name.

### Rooms page: per-room modals and menu-based management (v1.83.0)

**Clickable cards.** Every room card (`rooms/_room_card.html`) and the "Your room" card (`rooms/event_rooms.html`) have the `wo-room-clickable` class, `role="button"`, `tabindex="0"` and open on click, Enter or Space; inner links, buttons and forms keep their own action (the delegated handler ignores clicks on `a, button, input, select, textarea, label, form`). What opens:

| Who clicks | What they see |
|---|---|
| Not in the room | `#roomInfoModal` with `rooms/_room_info_public.html`: name, type, dates (only if `hide_dates` is false), taken/free places, participants (avatar, public name, owner highlighted, link to the profile), join status with one sentence (Accept requests / Invite only / Full), "Ask to join" (same `request_join_route` endpoint) if the room can be joined |
| Active guest | `#roomInfoModal` with `rooms/_room_info_member.html`: owner's note at the top (if any), type and beds, check-in/out and nights, venue with address (`EventLocation`), roommates, "Leave room" with inline confirmation |
| Owner | `#manageRoomModal` ("Manage your room") |

The content of `#roomInfoModal` comes from `user_rooms.room_info_partial` (`/rooms/event/<event_id>/room/<room_id>/info-partial`), which decides server-side: active occupant or owner → summary; otherwise a valid ticket and membership are required (403) and the room must be listed (`room_listed`, otherwise 404, except for users with a pending invitation to that room). Like the page, it returns 404 when the event has no internal room booking (`room_booking` and `booking_mode == 'internal'`). The private note never reaches the HTML of someone who is not in the room. A single guest's share/payment is not part of the model (`RoomPayment` is per room), so the summary does not show it.

**Manage your room.** `rooms/_manage_modal_body.html` is a menu (`data-rm-nav`) with one panel per item (`data-rm-panel`): `config`, `stay`, `type`, `guests`, `requests`, `transfer`, `cancel`, `note`. Each panel starts with an explanatory text (`.wo-rm-intro`) built from the room's actual rules, `room_self_service_rules(room)` (`room_occupancy_service.py`), which reuses the same functions as the actions (`_needs_staff_for_*`, `_date_change_blocked_by_cutoff`, `_type_change_blocked_by_cutoff`, `modification_threshold_days`, `post_purchase_modification_window_days`). Unavailable items stay in the menu with their state under the label (Request in progress, Another request in progress, Disabled, Closed, too close to the event). `modal-xl` modal; below `md` the menu is a horizontally scrollable bar.

Rooms page JS (`static/js/pages/event-rooms.js`, loaded by `event_rooms.html`): `woRmShowSection(key)` shows one item and stores it in `woRmActiveSection`; `refreshManageModal()` restores it after the AJAX content swap, and reopening the modal (confirmations, "Your requests") goes back to the same item. A button opening the modal with `data-rm-section="<item>"` opens it on that item (read on `show.bs.modal` through `relatedTarget`): the "+" of the "Your room" card (`.wo-room-add-guest-cell`) uses `data-rm-section="guests"`. Other openings (gear icon, card click) go back to the last used item or the first one. The management modal script is loaded only for the owner. Guest removal: the `data-confirm` text is shown in `#roomGenericConfirmModal` through `confirmViaModal` (no browser `confirm()`).

### Room private note (`owner_note`, v1.83.0)

`EventRoom.owner_note` (`Text`, nullable, migration `c3e7a1d9f5b2`): the owner's message for people in the room (phone number, where to send the share, codes, arrival times). Written from the "Private notes" item of the management modal (`POST /rooms/event/<event_id>/owner-note`, `update_owner_note_route`, owner only; `update_room_owner_note`: at most `OWNER_NOTE_MAX_LEN` = 2000 characters, line breaks normalized, empty = `NULL`, rejected while the room is locked by staff, like the settings).

Visible only to the owner and active occupants:
- the "Your room" card of the Rooms page (this is how someone who just joined sees it, after an invitation or request is accepted: when the page is opened);
- the guest summary (`_room_info_member.html`), at the top;
- the room screen of the Telegram bot (`stanza/myroom` action, `html.escape`).

Always escaped (Jinja autoescape), line breaks kept via CSS (`white-space: pre-wrap`). For the owner the note box in "Your room" is always present (`data-room-owner-note`, hidden when empty): after the AJAX save `woUpdateOwnerNoteBox` updates its text (`textContent`) without reloading the page. Cleared by `execute_ownership_transfer` (after the ownership change the previous owner's note no longer applies), by `admin_move_occupant` when moving the owner hands the room to the earliest remaining guest, and by `gdpr_anonymize_user` for the rooms the user owns (see `README-GDPR_EN.md`).

Tests: `test/test_rooms_public_modals.py`.

---

## Ownership transfer

Modeled with `RoomOwnershipTransfer`, life cycle: `pending_target_confirmation` → (`pending_staff_approval` if needed) → `approved` / `rejected` / `rejected_by_staff` / `cancelled`.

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

**GDPR note**: `check_gdpr_guard_rails()` (`app/services_gdpr.py`) uses the non-terminal states of `RoomOwnershipTransfer` (and likewise `RoomInvitation` in `pending` status, unfinished `RoomCancellationRequest`/`RoomDateChangeRequest`/`RoomTypeChangeRequest`, or an `EventRoom` where the user is owner with other active occupants) as guard rails: they block GDPR anonymization for as long as room situations remain open (see `README-GDPR_EN.md`).

`self_service_locked` (per-room staff lock) since 02/10/2026 also stops guest removal and room settings (`remove_occupant`, `update_room_settings`, which now returns `(ok, error)`), besides invitations, transfer, cancellation and date/type changes; a guest leaving voluntarily is still allowed.

`transfer_block_reason(room, candidate)` (since 02/10/2026) is the single point of the proposal guards, shared by `portal_rooms.create_transfer_route` and the two bot commands: room locked by staff, requests (transfer, cancellation, dates, type) already in progress, missing recipient or same as the owner, recipient without a paid ticket or valid membership, recipient with another room. Previously the bot only checked owner and staff flag.

"Paid ticket" in the room requirements means a `standard` order with a ticket line (`Order.ticket_item_exists` / `Order.has_event_ticket`, v1.83.0). A historical donation (`standard` with an event, no ticket line) does not count for: the Rooms button (`user_has_room_access`), `user_meets_room_requirements` (invitations, transfer), `get_users_without_room` and `search_invitable_users` (bot invite too), the bot's default event (`get_default_room_event_for_user`), the cron missing-room reminder (Task 7). Cancelling a donation does not remove the user from rooms and does not touch their room; with the ticket cancelled, a still-active donation does not keep them in a room (`release_rooms_after_ticket_cancelled`).

`_needs_staff_for_transfer(room)` decides whether staff approval is needed: explicit `EventRoomSettings.transfer_requires_staff`, or if within `modification_threshold_days` of the event (the same threshold used by cron Task 6 for the mandatory send to the location, see [Sending to the location and internal settlement](#sending-to-the-location-and-internal-settlement-roompayment)).

`execute_ownership_transfer` applies the change: checks the recipient doesn't already have another room for the event (otherwise the transfer fails and moves to `rejected`), moves `owner_user_id`, leaves the previous owner as a `guest` if there is capacity or removes them otherwise, and if the room had already been sent to the location (`location_send_status == 'sent'`) automatically sends a rectification email.

**No refund of what was paid before the transfer (since 02/10/2026, v1.54.0).** Same rule as transferred tickets: the room reaches the new owner configured and paid as it was (room order + adjustments by whoever had it before), and any money arrangement between the two stays outside the portal. `EventRoom.was_transferred` (a `RoomOwnershipTransfer` in `approved` exists) and `EventRoom.payment_is_refundable(request_row)` are the single point of the rule: after a transfer only an extension/upgrade adjustment paid by the current owner and created after the latest transfer is refundable. Effects: a reduction (nights or type) is capped by `room_refundable_headroom(room)` = own paid adjustments - own reductions already credited (zero if the new owner paid nothing: the change is applied, no credit row); cancellation generates no credit for the room order (`_room_order_transferred` in `cancel_order_cascade`) nor for adjustments predating the transfer (`cancel_pending_room_change_requests`), only for the current owner's ones. The recipient is warned in the proposal (Rooms page and email) and, in the management modal, reducing nights or switching to a cheaper type opens a confirmation modal ("Room received through a transfer": the operation is allowed, no refund; it states the `room_refundable_headroom` cap if the current owner paid for additions after the transfer). No permanent notice in the modal (since 03/10/2026, v1.60.0). Chain A → B → C: the latest transfer always applies, so the adjustments B paid before handing over to C become non-refundable too; only the current owner can request cancellation (whoever handed the room over has no rights left on it). Test: `test_room_transfer_chain_a_b_c`.

**Room order of whoever handed the room over (since 03/10/2026, v1.59.2).** After a transfer the `room_stay` order (and any earlier adjustments) stays in the payer's name and as a child of their ticket order, but the room belongs to the new owner. `room_order_detached_from(order, user_id)` (`order_cancellation_service`) recognises these orders (room whose `owner_user_id` differs from `user_id`) and is the single point of the rule:
- ticket transfer (`can_transfer_order`): a room given away no longer blocks with "cancel or transfer the room"; only a room still owned by whoever transfers the ticket blocks;
- self-service cancellation (`cancel_order_cascade` with `force=False`): whoever handed the room over cannot cancel its order (`RoomTransferredCannotCancelError`, subclass of `TicketTransferredCannotCancelError`; `Order.can_be_cancelled` is `False`, no button in the purchase history);
- cascade from the ticket: cancelling the ticket of whoever handed the room over (by staff too, or after a ticket transfer) does not drag the given-away room order into the cascade. Room cancellation always goes through the room flow (current owner or staff), which starts from the room order itself and is not filtered.

Test: `test/test_room_transfer_detached_order.py`.

**Ticket cancelled for a guest (since 04/10/2026, v1.67.5).** When a user's ticket is actually cancelled (not just requested) and they have no other active ticket for the event, `release_rooms_after_ticket_cancelled` (called by `cancel_order_cascade`) removes them from other users' rooms where they are a guest (`leave_room`, the owner is notified) and closes their pending invitations for the event. A room they own follows the existing cancellation flow.

**Modal confirmations (since 03/10/2026, v1.60.0).** In the "Manage your room" modal final operations no longer use the browser `confirm()` but Bootstrap modals (`_manage_modal.html`, logic in `event_rooms.html`, `confirmViaModal`):
- room transfer (`#roomTransferConfirmModal`): same warning as the ticket transfer ("Warning: this cannot be undone", recipient name, final once accepted, staff contacts);
- room cancellation (`#roomCancelConfirmModal`): always "final, cannot be undone"; if the room was received through a transfer it adds that the room amount is not returned, only additions paid by the current owner after the transfer (`room_refundable_headroom`, with the amount, or "no refund" when zero);
- fewer nights / cheaper type on a room received through a transfer (`#roomTransferNoRefundModal`): allowed, no refund. The `#woRoomTransferInfo` marker (with `data-headroom`) in the modal content follows the AJAX refreshes. With nothing refundable the refund-preference gate (`#roomRefundGateModal`) is not shown. Since 04/10/2026 (v1.67.4) cancelling a paid, non-transferred room says the amount will be credited back as residual credit (`#roomCancelRefundBox`, from `data-room-refund-risk`); for a transferred room the modals say "The cost of a room transferred to you by another user will not be refunded". Every successful operation in the modal shows a confirmation notice (`woShowRoomToast`, message from the JSON response `message` field); transfer, date change and type change close the modal.

---

## Room cancellation

Modeled with `RoomCancellationRequest`, life cycle: `pending_staff_approval` → `approved` / `rejected` / `cancelled` (withdrawn by the requester).

`_needs_staff_for_cancellation(room)` is True with `cancellation_requires_staff`, within the `modification_threshold_days` threshold before the event, or (since v1.100.0, aligned with tickets, options and gadgets) once the post-purchase window `post_purchase_modification_window_days` (default 15) has expired, measured from the payment of the room's purchase order (`_room_cancellation_window_expired`; rooms without a purchase order: no window). It applies to both site and bot. The request guards live in `room_cancellation_block_reason(room, user)` (web route); `owned_cancellable_room(user, event_id)` adds payment hold and expired window and drives the "Cancel room" entries of "Your Tickets" and of the "Your event" menu (see `README-YOUR-EVENT_EN.md`): after the window the entry disappears and the room modal still offers the request to staff.

```
Owner requests cancellation (create_cancellation_request)
    → If staff is not needed (_needs_staff_for_cancellation=False): executed immediately
    → If staff is needed: queue /admin/queue/room-requests → staff_decide_cancellation_request
```

`execute_cancellation` closes all active occupants (`status = 'removed'`), marks the room `status = 'cancelled'`, and cascades cancellation, via `cancel_pending_room_change_requests`, to every date/type change request still in progress on that room: this exists to stop an adjustment paid after cancellation from landing on a room that no longer exists (it generates credit/a refund queue entry instead). If the purchase order was `paid`/`pending_cancellation` it gets finalized with `cancel_order_cascade(force=True)`, and if the room had already been sent to the location, a rectification email goes out automatically.

`cancel_pending_room_change_requests` must be called from every point that closes a room, not just from `execute_cancellation`: `cancel_order_cascade` also calls it when closing descendant `EventRoom`s (via `order_path`) of a cancelled ticket/membership. That path is different from the self-service `RoomCancellationRequest`, with the same problem.

While a cancellation request is `pending_staff_approval`, the user cannot buy a second room for the same event (`has_pending_room_cancellation`): otherwise, if the request were rejected, they'd end up with two rooms.

---

## Date changes and type changes

Two parallel models, almost identical in shape, `RoomDateChangeRequest` (check-in/check-out) and `RoomTypeChangeRequest` (room type/bed count), with the same life cycle: `pending_staff_approval` → (`pending_payment` only for an increase) → `executed` / `rejected` / `cancelled`.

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
- For a decrease, the refund no longer blocks anything, unlike the old pre-Phase-7 behavior (tracked in `README-REFUNDS_EN.md`): once executed, the change is already effective and the resulting net credit goes into the refund queue like any other credit.
- For an increase, if the remaining amount after credit is zero, the order is finalized directly with a `"CREDIT-OFFSET"` transaction (the same pattern used elsewhere in the system for an order fully paid with leftover credit).
- The cutoff (`modification_threshold_days`) for date/type changes is a total block on the request (`_date_change_blocked_by_cutoff`/`_type_change_blocked_by_cutoff`), different from the "staff-approval-only" gate used for transfer/cancellation with the same threshold. There is a second, independent cutoff, `EventRoomSettings.post_purchase_modification_window_days` (default 15, the same pattern as `EventTicketSettings.post_purchase_modification_window_days` on the ticket side): it counts days from the purchase (not from the event) and, if expired, specifically blocks executing a date/type decrease with the error "Too many days have passed since the purchase: the reduction is no longer available", independently of `modification_threshold_days`.
- Withdrawing a still-pending request (`cancel_date_change_request`/`cancel_type_change_request`) also cancels any linked `pending_payment` adjustment order and, if the user had already confirmed the use of leftover credit at `choose_payment_method`, restores it (`revert_credit_consumption`). Credit is no longer automatically consumed just by creating the request, only on the user's explicit confirmation.
- A room type change also updates the room availability counters (`swap_room_type_availability`, only for `booking_mode='internal'`): the old and new type counters are read with `FOR UPDATE` in a fixed order (pools by id, then types by id: `lock_type_change_counters`) and the move does not check capacity; where needed the caller checks under the same lock (reductions, see below). Room change, reduction credit and counters in one commit (v1.135.0).
- **Reduction or zero difference applied without an adjustment order (v1.135.0, minor m7)**: at request time (no staff queue) or on staff acceptance, `_advance_type_change_request(..., check_destination=True)` re-checks the new type on the counter read with `FOR UPDATE` (`type_change_destination_available`, same pool-aware rule as `_room_type_qty_available`). Full: rollback, "The requested room type has no more spots available.", no request created (user) or request still pending (staff, warning on the decision page, bot included). `admin_execute_type_change` stays without a re-check (deliberate overbooking).
- **Hold of the increase adjustment (v1.135.0)**: the payment hold of the adjustment (`room_type_change`, "Pay now", wire transfer, branch covered by credit) occupies the new type: new type counter +1 and, if the new type is in a different pool, pool +1 (`type_change_destination` / `try_lock_order_rooms`); sold out → "unavailable items". The incremented rows are recorded on the request (`RoomTypeChangeRequest.hold_counter_key`): releasing it (cancellation, request withdrawn, room cancelled, gateway not started) decrements those rows, and payment releases them before moving old → new from the current state, even if a room type's pool or the room's type changed meanwhile. Old and new type in the same pool: no hold (`none`). Expired hold: the cron cancels the adjustment and the request (Stripe/PayPal 15 minutes after the expiry, wire transfer at the expiry), the user keeps the original room and gets a dedicated notice. The recount first cancels adjustments with an expired hold and clears expired holds of pending rooms, then counts. Details in [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md#tier-change-and-room-type-change-adjustment-orders-v11350).
- **Capacity gate on the target type, self-service (real bug fixed 2026-09-18)**: neither `create_type_change_request` nor `_apply_type_change`/`swap_room_type_availability` ever checked whether the new type still had free spots before applying the change: an upgrade or downgrade to an already sold-out type was accepted, pushing `quantity_booked` above `quantity_total` (real overbooking observed in production, "Doppia 11/10"). `create_type_change_request` now rejects the request (`_room_type_qty_available(event_id, new_room) <= 0`, pool-aware, same logic as `get_available_room_types`) with "The requested room type has no more spots available."; the self-service selector (`rooms/_manage_modal_body.html`) no longer shows sold-out types as an option at all (previously they were visible but `disabled`). **Staff (`admin_execute_type_change`) remain without a server-side block**, by the maintainer's explicit choice: deliberate overbooking (e.g. a direct arrangement with the venue for an extra spot) stays possible, but the admin selector (`_admin_manage_modal_body.html`) shows sold-out types with an "(esaurita)" label and, on selection, dynamically sets `data-confirm` on the form (`manage.html`, `initAdminModalDynamicHandlers`) so the generic submit handler shows an explicit overbooking warning before proceeding (it reuses the existing `data-confirm`/`confirm()` mechanism for dangerous actions).
- **Same gate again at the moment the adjustment order is paid (real bug fixed 2026-09-18)**: the check above only applies at request time. For an upgrade, the change is not applied right away: it stays a `pending_payment` order (`order_kind='room_type_change'`) until paid, and in the meantime the target type can sell out. `pay_order_retry` (`app/blueprints/portal/portal_checkout.py`, the same point that already re-validates tickets/gadgets/options before contacting the gateway) now re-validates this case too via `_room_type_qty_available` and, if the type has no more spots, routes the user to the same existing "unavailable items" page (which removes the adjustment line and cancels the whole adjustment order via `cancel_order_cascade`, leaving the room at its current type) instead of completing the payment. Downgrade doesn't have this problem: it's always applied right away at request time (`_apply_type_change`), no waiting window.

`finalize_date_change_payment(order)` / `finalize_type_change_payment(order)` are the points called by the central payment finalizer (`_finalize_successful_payment` in `app/blueprints/portal/portal_checkout.py`, see the Payments section in `CLAUDE.md`) when the adjustment order (`order_kind='room_date_change'`/`'room_type_change'`) is marked `paid`: they materially apply the already-validated change.

---

## Concurrent actions on the same room

A double click, web and Telegram bot at the same time, or two staff members can act on the same room at the same instant. Self-service actions and staff decisions in `room_occupancy_service.py` take a row lock on the room (`_lock_room`) and then on the request (`_lock_row`), always in that order, and re-check the status under the lock:

- `create_invitation`, `create_ownership_transfer`: if an equivalent invite/transfer is already in progress they return it without creating another one or notifying again.
- `create_cancellation_request`: if the room is already cancelled or a request is already queued for staff it returns that one; the cancellation (and the credit it generates) is never executed twice.
- `create_date_change_request`, `create_type_change_request`: the checks on concurrent requests run under the lock.
- `respond_to_invitation`, `respond_to_ownership_transfer`, `staff_decide_*`, `leave_room`, `remove_occupant`: the status is re-read under the lock, the second request finds the action already done.

`_lock_room` commits before the `SELECT ... FOR UPDATE`: with MySQL in REPEATABLE READ, later reads then see what the concurrent request saved, instead of a snapshot taken before the lock.

## Locks and switches (self_service_locked, *_enabled_for_users)

Two independent lock levels:

| Level | Field | Effect |
|---|---|---|
| Single room | `EventRoom.self_service_locked` | Staff locks/unlocks (`admin_set_room_lock`) all self-service actions on THAT specific room |
| Entire event, per action type | `EventRoomSettings.transfer_enabled_for_users` / `cancellation_enabled_for_users` / `date_change_enabled_for_users` / `type_change_enabled_for_users` | If `False`, that action is disabled for users on THE WHOLE event; staff can still perform it via admin tools (`feature_enabled_for_users` only evaluates the flag, the staff bypass is up to the caller) |

Not to be confused with `*_requires_staff` (`transfer_requires_staff`, `cancellation_requires_staff`, `date_change_requires_staff`, `type_change_requires_staff`): these don't disable the action, they just put it in the staff-approval queue instead of running it immediately.

**Same checks on web and bot (since 01/10/2026).** The Telegram bot applies `self_service_locked` and the `*_enabled_for_users` flags also to date changes (`/data_in_`, `/data_out_`) and type changes (`/tipo_`), besides transfer, cancellation and removal. Invitations and join requests go through two shared helpers in `room_occupancy_service.py`:

| Helper | Checks |
|---|---|
| `invite_block_reason(room, candidate)` | room not locked, invitee different from the owner, paid ticket + valid membership (`user_meets_room_requirements`), no other room for the event, no pending invitation/request |
| `join_request_block_reason(room, user)` | room active and not locked, `join_mode == 'public'`, free beds, ticket + membership, no other room, no pending request |

`respond_to_invitation` rechecks room lock, ticket and membership on acceptance (they may have lapsed after the invitation). If the room is no longer active (cancelled after the invitation) it refuses and closes the invitation, leaving the user's other invitations untouched (since 12/10/2026, v1.101.0: before, accepting put the guest into the cancelled room and cancelled the valid invitation to another room).

**Privacy.** `get_users_without_room(..., public_only=True)` is used for the lists shown to other participants (rooms page, bot `/trasferimento`): users with a private profile are not listed, but stay invitable with their exact membership number. `search_invitable_users` matches the email only exactly, escapes LIKE wildcards and finds private profiles only by exact username (label = username, no avatar). The membership number cannot be searched, whole or in part, and is not returned in the results (v1.141.1): trying one digit at a time revealed other users' numbers. The room name (`custom_name`) goes through `safe_display_text`: `<`, `>`, `&` become ‹ › ＆, because the name ends up in HTML Telegram messages.

---

## Sending to the location and internal settlement (RoomPayment)

Every `EventRoom` has `location_send_status` (`pending`/`sent`) and `location_sent_at`. The actual sending happens via `send_rooms_to_location(event_rooms)` (`app/services/inventory_service.py`): email + summary spreadsheet to the location, then it marks the rooms `sent` and updates `EventRoomSettings.last_batch_sent_at` (any send, even a manual one, resets the `interval_days` timer). If the send fails, the exception propagates and no room stays marked `sent`: they remain `pending` for a later attempt.

`EventRoomSettings.location_send_mode` governs when the automatic send kicks in: `None` (manual only), `immediate` (on every new purchase), `batch_count` (every N accumulated rooms), `interval_days` (every N days from `location_send_interval_start_date`). Regardless of this setting there's a safety net tied to `modification_threshold_days`: when N days or fewer are left before the event, active rooms still `pending` are sent anyway, before `batch_count`/`interval_days` are checked (Task 6 of `run_super_cron` in `app/cron.py`).

Any change after sending (transfer, cancellation, date/type change) on a room already `sent` automatically generates a rectification email to the location (`send_room_transfer_rectification_email`, `send_room_cancellation_rectification_email`, `send_room_date_change_rectification_email`, `send_room_type_change_rectification_email`); if sending the rectification fails, the operation isn't blocked, but a Telegram alert goes to staff.

### Venue payment ledger (v1.146.0)

The money for each room is tracked row by row in `RoomPayment` (`app/services/hotel_payment_service.py`). It is the pass-through ledger towards the venue: the signed sum of a room's rows (`room_balance(room)`) is what the association owes the hotel for that room.

| `kind` | Sign | When |
|---|---|---|
| `purchase` | + | Purchase (`finalize_room_stay_order`), amount `order.total_amount` (room + tourist tax) |
| `date_change` | + / − | Adjustment paid for extra nights; reduction applied for fewer nights |
| `type_change` | + / − | Adjustment paid for a more expensive room; reduction applied for a cheaper one |
| `cancellation` | − | Room cancelled (`execute_cancellation` or the `cancel_order_cascade` cascade): brings the room balance to zero |

- `record_room_payment(room, order, amount, kind)` adds a `da_girare` row without committing. Amounts that round to zero create no row. The venue is the event's one or, if the event has none, the room type's.
- Negative rows record the gross price difference (capped by `_cap_room_reduction_to_paid`), not the net credit returned to the user: the fees withheld stay with the association and do not concern the hotel.
- An increase applied by staff without a paid adjustment order creates no row.
- The "Revenue" total in the room statistics (`compute_room_event_stats`) is the signed sum of the rows, so cancelled rooms no longer inflate it.
- Migration `e8a4c1f6b2d7` rebuilds the history: rows for date and type changes already executed, and a `cancellation` row for cancelled rooms with an open balance.

### Bank transfers to the venue (`room_hotel_transfers`)

Each bank transfer to the hotel is a `RoomHotelTransfer` row (event, venue, date, CRO reference, amount, author). The `RoomPayment` rows it covers point to it through `hotel_transfer_id` and move to `status='girato'` with `girato_at`, `girato_reference` and `girato_by_user_id`. A room counts as paid to the venue when it has rows linked to a transfer that has not been cancelled (`room_hotel_transfer(room)`, `is_room_paid_to_hotel(room)`).

- `mark_rooms_as_transferred(event, room_ids, transferred_on, reference, staff_user)` records the transfer. All or nothing. It first locks the users of the orders it may restore to `paid`, then the rooms in ascending id order, the same order as the refund queue (user → orders → room). Raises `HotelTransferError` for an empty selection, a missing date or reference, rooms from another event, inactive rooms, rooms already paid, rooms with a zero or negative balance, or rooms from different venues (one transfer per venue). Amount: sum of the balances. Logs `hotel_transfer_create` in `SystemLog`.
- In the same transaction `_close_open_requests` closes the room's open requests: date and type changes with their unpaid adjustment orders, cancellation requests, pending ownership transfers, and cancellations of the room order or ticket awaiting a refund (these go back to `paid`). After the commit it hides the notifications of the closed requests and notifies the owner (`room_paid_to_hotel_requests_closed`) and the recipient of a closed ownership transfer (`room_paid_to_hotel_transfer_closed`). `close_requests_for_paid_room(room, staff_user)` does the same closing on a room that has already been paid.
- `cancel_hotel_transfer(transfer, admin_user, room_id=None)` is "Cancel venue payment", for the whole transfer or a single room. It moves the rows back to `da_girare` and recalculates the amount; a transfer left with no paid rows gets `cancelled_at` and stays in the history. Logs `hotel_transfer_cancel` in `SystemLog`. Only for holders of `admin.all` (checked in the route: `has_permission()` is not enough, it returns True for every slug).

### "Payments to the venue" page

Route `/admin/events/<id>/rooms/hotel-payments` (`app/blueprints/admin/hotel_payments.py`), permission `event.rooms.hotel_payments` (Admin and Direttivo), independent of `event.rooms.manage`. The entry appears in the event editor's Rooms menu only for events with internally managed rooms.

- Summary (`event_hotel_summary(event)`): paid by users, already paid to the venue, still to pay, current cost, shortfall to cover.
- Current cost (`updated_room_cost(room)`): current price per night of the room type × nights + room places (`capacity`, not the occupants) × nights × the venue's current tourist tax. The shortfall (current cost − paid) is for information only: the association covers it and users are not asked for anything.
- List of active rooms: holder, type, dates, nights, collected, current cost, shortfall, status ("To pay" or "Paid to the venue on … ref. …"). Checkboxes and "Mark as paid to the venue" (transfer date and reference required) → `POST .../hotel-payments/mark` → `mark_rooms_as_transferred`.
- Transfer history with the amount sent (`original_amount`), the rooms covered, author and status. After "Cancel venue payment" on a single room, the cancelled part and the part still paid appear under the amount. The room count is the one of the recorded transfer (`hotel_transfer_create` log), even after a cancellation. "Cancel venue payment" on a transfer or a single room (`POST /admin/hotel-transfers/<id>/cancel`, optional `room_id`), with confirmation, shown only to admins.

User admin page: `hotel_paid_rooms_for_user(user)` (one query) returns the paid rooms the user owns or whose purchase order is theirs, including after an ownership transfer. Notice "Room paid to the venue on … (ref. …)" in the page header and in the Rooms tab.

### Locks after the venue payment

A room paid to the venue cannot be cancelled and its dates and type cannot change, for anyone. The lock lives in the services and applies to the website, the bot, the admin panel and cron.

| Action | User (website, bot) | Staff |
|---|---|---|
| Room cancellation | blocked | blocked |
| Cancelling the owner's ticket (cascades to the room) | blocked | blocked |
| Date change, type change | blocked | blocked |
| Ownership transfer | blocked | allowed (`admin_execute_transfer`) |
| Invitations, removing guests, a guest leaving, room settings | allowed | allowed |
| Cancelling a guest's ticket | allowed | allowed |

- Texts: `hotel_paid_block_reason(room)` for the user (points them to the venue, with phone and email from `hotel_contacts(room)` when available) and `hotel_paid_block_reason(room, staff=True)` for staff (transfer date and reference). The room modals, user and admin, show the text instead of the forms. In the bot: strings `room_paid_to_hotel` and `room_paid_to_hotel_contacts`.
- `create_cancellation_request`, `create_ownership_transfer`, `create_date_change_request` and `create_type_change_request` check the venue payment under `_lock_room`. `execute_cancellation`, `_apply_date_change` and `_apply_type_change` raise `RoomPaidToHotelCannotCancelError`. `admin_execute_cancellation`, `admin_execute_type_change`, `admin_execute_date_change`, staff approval of requests opened before the payment, and `admin_move_occupant` on the last occupant refuse as well.
- Venue payment recorded after a request is committed but before it runs (staff approval, direct staff action, cancellation or reduction applied straight away on the user's request): `_reject_request_paid_to_hotel` closes the request the way the venue payment would (cancellation rejected, date or type change cancelled, reason `PAID_TO_HOTEL_REASON`, `room_paid_to_hotel_requests_closed` notice to the owner), and whoever acted gets the venue-payment message instead of a 500 error. `execute_cancellation` checks the venue payment under `_lock_room`.
- `cancel_order_cascade`, with any `force`: a paid room order and the owner's ticket are blocked before anything changes, with `RoomPaidToHotelCannotCancelError`. The check also follows the nested cascades of a membership cancellation (`_membership_dependent_orders`): cancelling the owner's only membership changes nothing.
- Cron Task 5: an expired order of the owner that would cancel the room stays pending. Staff get one alert (key `cron:paid_to_hotel_skip:<order_id>` cached for 30 days), then only a log line; if the cache does not respond the alert is sent anyway.
- Gateway refunds and disputes (`cancel_for_returned_funds`): orders put on hold with `payment_hold_reason='refund_unresolved'`, nothing cancelled, staff alerted.
- Adjustment paid after the venue payment (order cancelled when the request was closed): the change is not applied, the hold is released, the order is marked paid, the request is closed and staff get an alert.

To cancel or change a room that has been paid to the venue, an admin first has to cancel its venue payment.

---

## "Beds" text

- `beds_label(n)` (`app/utils/formatting.py`, Jinja global): `ngettext('un posto letto', '%(num)s posti letto', n)`, EN "one bed" / "N beds". Singular spelled out, plural with the number.
- `beds_label_for(n, lang)`: same rule for fixed-language texts (email to the venue, it/en staff notifications, Telegram bot).
- Sentences with the bed count: `%(beds)s` placeholder filled with `beds_label`. Rooms page JS (`static/js/pages/event-rooms.js`): `woBedOne`/`woBedsMany`, values from the `wo-page-data` JSON of `event_rooms.html`.
- `test/test_beds_label.py` flags any hand-written bed count.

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
| `/rooms/hotel-payments`, `/rooms/hotel-payments/mark` | Payments to the venue and recording of bank transfers (permission `event.rooms.hotel_payments`, see [Venue payment ledger](#venue-payment-ledger-v11460)) |

The cross-event queue of requests awaiting a staff decision (transfers, cancellations, date/type changes) is `/admin/queue/room-requests` (same `event.rooms.manage` permission), with the corresponding decision routes `/queue/room-requests/<type>/<id>/decide`.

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
├── early_arrival_days / late_departure_days (default 2/2) - early and late arrival: days before the start when guests can arrive and after the end when they can leave (get_room_date_bounds; since v1.150.0, previously fixed at 2)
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
├── kind                         - 'purchase' | 'date_change' | 'type_change' | 'cancellation'
├── status                       - 'da_girare' | 'girato'
├── girato_at / girato_reference / girato_by_user_id
└── hotel_transfer_id → RoomHotelTransfer   - transfer that paid it (null while 'da_girare')

RoomHotelTransfer (room_hotel_transfers)
├── event_id → Event, location_id → EventLocation
├── transferred_on / reference / amount
├── original_amount                      - transfer amount, unchanged by "Cancel venue payment"
├── created_by_user_id → User, created_at
├── cancelled_at / cancelled_by_user_id   - "Cancel venue payment" of the whole transfer
└── payments → RoomPayment[]
```

---

## Key functions in `room_occupancy_service.py`

| Function | What it does |
|---|---|
| `get_user_room_for_event(user, event_id)` | The user's active `EventRoom` (as owner or occupant) for the event, or None |
| `get_visible_rooms_for_event` / `get_rooms_with_free_slots` / `get_available_room_types` | Lists for the room search/join/type-change UIs |
| `_room_type_qty_available(event_id, location_room)` | Remaining spots for a single type (pool-aware) - capacity gate in `create_type_change_request` |
| `search_invitable_users` / `get_users_without_room` / `find_user_by_id_member` | Search for invitable users (excludes those who already have a room for the event) |
| `feature_enabled_for_users(room, feature)` | Reads the `EventRoomSettings.*_enabled_for_users` flag for a feature |
| `create_invitation` / `cancel_invitation` / `respond_to_invitation` | Life cycle of an invitation/join request |
| `leave_room` / `remove_occupant` | Voluntary exit / removal of a guest |
| `update_room_settings` | Updates the room's name, join mode, visibility |
| `create_ownership_transfer` / `respond_to_ownership_transfer` / `execute_ownership_transfer` / `staff_decide_ownership_transfer` / `cancel_ownership_transfer` | Full life cycle of ownership transfer |
| `create_cancellation_request` / `execute_cancellation` / `staff_decide_cancellation_request` / `cancel_cancellation_request` | Full life cycle of room cancellation |
| `cancel_pending_room_change_requests(room)` | Cancels/closes into the refund queue the pending/executed change requests when a room is closed, and closes pending invitations/join requests with their notifications (`close_pending_invitations`, v1.101.0) - must be called from every point that closes a room |
| `create_date_change_request` / `_advance_date_change_request` / `_apply_date_change` / `staff_decide_date_change_request` / `cancel_date_change_request` / `finalize_date_change_payment` | Full life cycle of a date change |
| `create_type_change_request` / `_advance_type_change_request` / `_apply_type_change` / `staff_decide_type_change_request` / `cancel_type_change_request` / `finalize_type_change_payment` | Full life cycle of a type change |
| `compute_date_change_amount` / `compute_type_change_amount` | Preview of the adjustment amount without creating any request (also used by the Telegram bot) |
| `admin_move_occupant` / `admin_set_room_lock` / `admin_execute_transfer` / `admin_execute_cancellation` / `admin_execute_type_change` / `admin_execute_date_change` / `admin_create_room_order` | Staff counterparts of the self-service actions, without the user-side constraints (in `app/services/room_admin_service.py`) |
| `compute_room_calendar_grid` / `compute_room_event_stats` / `compute_room_events_comparison` | Data for the admin Calendar/Statistics/Comparison views (in `app/services/room_stats_service.py`) |
| `get_current_active_rooms_for_user` | The user's current room bookings across all booking modes, used by the Telegram bot and dashboard |

### Key functions in `app/services/inventory_service.py` (self-service)

| Function | When called | What it does |
|---|---|---|
| `finalize_room_stay_order(order)` | `room_stay` order marked `paid` | Creates `EventRoom` + `EventRoomOccupant` (owner) + `RoomPayment`, sends summary email with `.ics`, immediate send to the location if configured |
| `send_rooms_to_location(event_rooms)` | Batch/immediate/manual | Sends email+Excel to the location, marks rooms `sent`, updates `last_batch_sent_at` |
