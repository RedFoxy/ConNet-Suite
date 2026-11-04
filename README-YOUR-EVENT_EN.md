# "Your event" menu

Area for users holding a paid ticket for an event that has not ended yet. The reference ticket is `get_current_ticket_order(user_id)` (`app/services/order_service.py`), the nearest paid ticket order (`order_kind == 'standard'`). Since 03/10/2026 accessory purchases (`extra_badge_fee`), rooms and adjustments do not count as tickets; before that, an accessory purchase left to whoever transferred the ticket kept the menu active. The same rule feeds the `inject_current_ticket_order` context processor (`current_ticket_order` in templates) and the pages described below.

## Menu entries

The entries are defined in `app/templates/base.html`. The "Your Tickets" page (`/tickets/`, section below) repeats them in each ticket's boxes and must be kept aligned by hand. Clicking the "Your event" navbar entry goes to `/tickets/`.

Since v1.118.0 the entry is a block button like the account menu (`.wo-nav-account-btn.wo-nav-event-btn`): ticket icon, name of the `current_ticket_order` event (the nearest paid ticket) truncated with an ellipsis, and "Your event" below. The `.wo-nav-event-menu` dropdown is aligned right (`dropdown-menu-end` + rule for hover opening) and uses the mobile menu `.wo-mmenu-row` rows, with entries paired side by side (`.wo-mmenu-split`) and cancellations in red (`.wo-mmenu-row-danger`). Order: Summary, Public profile, Manage room (when `user_has_room_access`), Buy Gadget, Who's Attending / Schedule / Badge / Survey, "Ticket management:" with Upgrade tier / Print / Transfer, cancellations. Navbar dropdowns have width and height capped to the window (`max-width: calc(100vw - 24px)`, `max-height: calc(100vh - 130px)`, inner scrolling), so they do not leave the screen.

On mobile (below lg, since v1.108.1) the entry is not in the hamburger menu (`.wo-nav-tickets` hidden in `style.css`). In its place, under the same condition (`current_ticket_order`), the floating button `#woNavTicketsMobile` (`.wo-nav-tickets-mobile`, inside the sticky `#mainNavbar`) sits right below the bar, full width with 20px per side, links to `/tickets/` and shows the event name with "Your event" below. The full-screen mobile menu covers it when open; `.main-content` has a 60px top margin to make room for it. For logged-out users the same spot holds the yellow "Log in" button (`#woNavLoginMobile`, `.wo-nav-login-float`, since 16/10/2026), while the mobile menu has Log in and Sign up.

Since v1.100.0 the old guide page `tickets/event_menu_guide.html` is removed: `/it/il-tuo-evento` and `/en/your-event` (`portal_tickets.event_menu_guide`, login required) redirect to `/tickets/` for saved links.

The `hub_tile`/`hub_label` macros in `app/templates/_hub_macros.html`, styled by `.wo-hub-*` in `static/css/style.css`, are used by `user/account_menu_guide.html` (`/en/my-account`). With an active ticket the page shows the next event's header at the top like the other pages, then the header with avatar and remaining credit, the groups Staff (staff only), Profile and membership, Purchases, Settings, and the Log out button.

| Entry | Destination |
|---|---|
| Summary | `portal_tickets.event_summary` |
| Manage room | event rooms page (only if `user_has_room_access`) |
| Who's Attending / Schedule | public event pages; Schedule only if `schedule_visible_for(event)` (context processor, same rules as the event page button: visibility, `schedule_visible_from` date, ticket/membership/approval) |
| Badge / Survey | ticket pages |
| Buy Gadget | event page, options section |
| Upgrade / Print / Transfer | ticket management |

Without an active ticket the summary redirects to the events list and, since 04/10/2026 (v1.69.0), the menu is not shown in the navbar. After a recent purchase (`Order.is_recent_purchase`, 7 days) a bouncing arrow points to the menu for 3 page loads. On mobile it points at the button below the bar. The `woEventMenuHint` counter lives in localStorage and is tied to the ticket code, so a new ticket shows the arrow again.

Every menu page (summary, badges, survey, transfer, cancelling options/gadgets; rooms, participants and schedule already did) shows the event's graphic header at the top: partial `tickets/_your_event_header.html` (includes `events/_event_header.html` with `hide_event_details` and `show_back_to_event_btn`), with the variables `event`, `is_past_event`, `show_schedule_btn` passed by the view through `_event_header_ctx(event)`. The received transfer proposals page (`transfers_received`) has the header too, one per event, with proposals grouped by event.

## Return from payment

After a successful payment, `_after_payment_redirect(order)` in `portal_checkout.py` sends the user to "Your Tickets" (`/tickets/`, since v1.100.0; from v1.84.2 to v1.99 it was the `/it/il-tuo-evento` guide) if they have an active ticket (`get_current_ticket_order`), otherwise to the detail page of the order just paid, with its receipt. This covers the return from Stripe/PayPal, including when the webhook already finalized the order, orders fully covered by remaining credit, free orders thanks to a coupon, and rooms paid with credit. Verification errors, cancellations and unpaid orders stay on the order detail.

## Summary

`portal_tickets.event_summary` (`/it/il-tuo-evento/riepilogo`, `/en/your-event/summary`), template `tickets/event_summary.html`. Sections:

- Ticket: tier name in its colour (`ticket_tier_accent`, `app/utils/tiers.py`, the same as the event page cards: Super Sponsor purple, Exclusive/Platinum slate grey, Sponsor amber, otherwise green) and the gadgets included in the tier (`TicketIncludedGadget`). "Upgrade your ticket" button (event page, `#ticketListGroup`).
- Purchased options and Purchased merchandise: non-void, non-bundled lines of the ticket order and of later paid purchases (`extra_badge_fee` children of the same user, `get_owned_descendants`). "Buy more merchandise and options" button (event page, `#optionsSection` / `#gadgetsSection`).
- Extra badges (only if purchased): badges linked to the active badge fee lines (`extra_badges_for_order`), "Manage badges" button. Deleting an already purchased extra badge from the Badge page refunds it like an option (`release_extra_badge_fee`).
- Room (only if `user_has_room_access`): own room or room as guest (`get_user_room_for_event`) with type, dates, role and occupants. "Manage the room" button, or "Find a room or book one" when the user has no room.

## Cancel options and gadgets

`portal_tickets.manage_addons` (`/tickets/addons/<uid>`), template `tickets/manage_addons.html`. It shows only the options and gadgets bought with the ticket and with later paid purchases (`addon_source_orders`/`addon_items`, `extra_badge_fee` children; `addon_items_for_management`). Options appear as gadget-style cards with only a "Remove" button ("Restore" undoes the choice); gadgets have quantity 0..purchased and "Remove".

Before submitting, if any option is being cancelled or any gadget reduced, the `confirmAddonsModal` modal lists the items (quantity from X to Y, "removed entirely", "request to staff" for items queued for the staff) with "Go back" (nothing changes) and "Confirm removal". With no changes the form is sent directly (v1.111.0). Confirmation (`submit_addon_changes`) goes through `request_option_removal` / `request_gadget_quantity_reduction` (approval, credit, receipt).

Items the user cannot remove on their own (reduction disabled for the event or post-purchase window expired) become staff requests only with `?transfer=1` (from the ticket transfer); otherwise they are read-only. Transfer details in `README-TICKET-TRANSFER_EN.md`.

## "Your Tickets" page (/tickets/)

`portal_tickets.tickets_list`, template `tickets/tickets_list.html` (v1.100.0, Stitch preview "WildOut - I tuoi Biglietti"). For each active order (event not over, with a ticket line) the helper `_ticket_card(order, current_order_id)` returns: `room_cancellable`, `tier_name`/`tier_color` (`ticket_tier_accent`), `location_label` (location name and city), `days_to_start`, `is_running`, `qr_base64` (check-in QR `admin.checkin_perform`, paid orders only), `is_current`, `transfer_enabled`, `can_cancel`, `cancel_deadline` (`user_cancellation_deadline`), `receipt_available` (owner's receipt, `receipt_owner_user_id`).

- Pass: cover, status, tier, order code, days to start / "Ongoing", dates, location, QR. Clicking the QR opens the `qrZoomModal` modal with the enlarged QR on white and a darkened backdrop (0.9); tapping anywhere closes it (v1.100.1).
- Paid order: "Event summary" only when `is_current` (order from `get_current_ticket_order`, the same as the menu and `event_summary`), otherwise "Event page"; "Download ticket". Three boxes follow with the menu entries, under the same conditions:
  - *Your event*: Public profile (since v1.118.0), Manage room if `user_has_room_access`, Attendees, Schedule if `schedule_visible_for`, Badge, Survey.
  - *Ticket management*: Upgrade tier `#ticketListGroup`, Print ticket, Transfer / Hand Over if `transfer_enabled`. At the bottom, "Cancel ticket" if `can_cancel`, leading to the order detail `#cancel` (still the only cancellation flow with the refund choice), and "Cancellable until" if `cancel_deadline`.
  - *Purchases and order*: Buy gadgets `#optionsSection`, Order details, Receipt if `receipt_available`, "Cancel room" if `room_cancellable` and `user_has_room_access`, leading to the rooms page with anchor `#gestisci-camera-cancel`. `room_cancellable` comes from `owned_cancellable_room(user, event_id)` in `room_occupancy_service.py`: an active room owned by the user that can be cancelled now according to `room_cancellation_block_reason` (same checks as the `create_cancellation_route` route: feature enabled for the event, room not locked by staff, no request in progress, no payment hold).
- "Your event" menu: at the bottom of "Ticket management" it has the same two entries, "Cancel ticket" (`current_ticket_order.can_be_cancelled`) and "Cancel room" (`room_cancellable_for(event)`, context processor next to `user_has_room_access`), only while cancelling is still possible.
- `#cancel` anchor on the order detail: opens the cancellation modal right away (clicks the `id="cancel"` button) and is removed from the URL.
- Direct link to the room modal: `rooms/event_rooms.html` opens "Manage your room" when the URL has the `#gestisci-camera` anchor, on a section with `#gestisci-camera-<data-rm-panel>` (e.g. `cancel`); the anchor is removed from the URL with `history.replaceState`.
- Unpaid order: Pay and Cancel (`pending_payment`, `cancelTicketModal`), Pay membership (`pending_membership` with `linked_order`), Attendees, Rooms, Details; no QR or boxes.
- Past events: collapse with Details, Badge, Ticket, Receipt.

When changing the "Your event" menu entries in `base.html`, update this page too.

## Tests

`test/test_tickets_list_page.py`, `test/test_event_menu_visibility.py`, `test/test_payment_return_redirect.py`, `test/test_event_summary.py`, `test/test_event_account_menu_guide.py`, `test/test_transfer_addon_removal_request.py`.
