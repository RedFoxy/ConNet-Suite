# Event pages built from blocks

Since v1.104.0 (spec `docs/superpowers/specs/2026-10-13-layout-pagina-evento-design.md`) event pages are sortable sequences of blocks and content rows, with a global layout that can be customised per event and per page.

Italian version: [README-PAGINE-EVENTO.md](README-PAGINE-EVENTO.md).

## Pages and blocks

| Page (`page`) | Template | Allowed blocks |
| --- | --- | --- |
| `detail` (event details) | `events/event_detail.html` | `location`, `description`, `about_you` (Survey), `tickets`, `options`, `gadgets` |
| `schedule` | `events/event_schedule.html` | `page_content`, `location`, `description` |
| `rooms` | `rooms/event_rooms.html` | same |
| `participants` | `events/event_participants.html` | same |
| `badges` | `tickets/badges.html` | same |
| `survey` | `tickets/survey.html` | same |

`event_global` rows and that event's `event` rows can be inserted on every page.

- Default (migration `b7d2f4a8c615`): the detail page has the six blocks in the historical order; the other pages only have `page_content`. Every page stays identical until staff change something.
- Hidden blocks: Tickets cannot be hidden (it carries purchase and the ended/sold-out notices). Hidden Options: the `reuse_options_form` marker is absent too, so saving the cart does not treat options as removed. Hidden Survey: roles and "first time" already chosen stay in the form as hidden fields.
- Placeholders in links: with `url_attr` the whole link goes through `safe_link_url` (empty if invalid, and the box hides); in the body, after a substitution, the text is sanitized again with `sanitize_content_with_embeds`.
- Rows on event pages: `.row g-4 mb-4 justify-content-center` wrapper, so the boxes shown stay centered when others are hidden (empty placeholder, requirements).
- Clickable box: button link without button text → the whole box links to the URL (`stretched-link`, `wo-card--link` class with a hover effect), no button; `aria-label` from the box title or text. If the link uses an empty placeholder the box is not shown. Example: "Bottoni evento" row with `{location_url}`, `{tickets_url}`, `{schedule_url}`, `{participants_url}`.
- Icons in boxes: `<i class="bi …"></i>` in the body. The row editor uses `tinymce_savebar_hooks(..., keep_icons=true)`, which adds `i` to the TinyMCE schema's non-empty elements (otherwise empty `<i>` elements are removed).
- Header: event title, dates and buttons stay outside the blocks. On the detail page the header is included with `hide_location`/`hide_description`, and location and description become the blocks `events/_block_location.html` and `_block_description.html` (same markup).
- Detail page (`events/_event_layout.html`, variable `mode`):
  - `cart`: logged-in user, purchase open. The whole sequence is inside the `event_save_cart` form, so purchase blocks stay in the form even when reordered.
  - `public`: not logged in, or logged in while registrations are not yet open for the user (no paid ticket, no early access/staff; countdown above the blocks), only the public Tickets block (`_block_tickets_public.html`): same card as `_block_tickets.html` (tier colour, check marks, no gadget images), no selection, "Accedi per acquistare" button to the login (when logged in only the availability notices, no login prompt).
  - `closed`: past or sold-out event; the notice (`_block_closed_notice.html`) takes the Tickets block's place; Survey, Options and Gadgets do not appear.
  - Blocks live in the partials `_block_tickets.html`, `_block_options.html`, `_block_gadgets.html`, `_block_survey.html`; the `low_tickets_label` macro is in `events/_event_macros.html` (imported `with context`).
  - Preselected ticket (v1.140.1): for people without a ticket yet, the one chosen in Tickets › Settings › "Preselected ticket" (`EventTicketSettings.default_ticket_id`, migration `c9e5a3b7d1f2`); if it is not set, sold out or not on sale, the first in the list if not sold out. If the user comes back to the page with a choice already made (`selected_data.ticket_id`), that one stays. People who already have a ticket see their own tier as before.
  - "Best choice" ribbon (v1.140.1): with the switch in the same box (`EventTicketSettings.best_choice_ribbon`, migration `d2f6b4c8e3a1`), the preselected ticket card gets a diagonal band across its top right corner, in the tier colour, both in the buyer version and in the public one. It is absolutely positioned inside the card, which already has `overflow: hidden`, so nothing else in the card moves. It does not appear if the ticket is sold out. Macro `best_choice_ribbon` in `events/_event_macros.html`, style `.wo-ticket-ribbon` in `events/event_detail.html`.
- Other pages: the content below the header is the template's `page_content()` macro, rendered by the `page_content` block (it cannot be hidden). Pages that are not accessible (unpublished schedule, rooms without requirements, badges and survey without a ticket) use their usual templates or redirects, without layout.
- Single Survey block: `events/_block_survey.html` (variables `survey_mode` `cart`/`standalone`, `selected_first_con`, `selected_roles`, `survey_locked`, `id_prefix`) is the same on the detail page (inside the purchase form) and on the Survey page (AJAX save `updateRolesForm`, `id_prefix='modal_'`). Field names are unchanged. Styles in `events/_survey_styles.html`.

## Model

- `event_page_sections` (`EventPageSection`): `page`, `event_id` (NULL = the page's global layout), `kind`, `ref_id` (row), `display_order`, `is_visible`.
- Custom layout: exists for (event, page) when there are sections with that `event_id` and `page`.
- `home_content_rows`:
  - `scope`: `home`, `location`, `event_global`, `event`;
  - `event_id`: for `scope='event'`;
  - `name`: internal name, admin only.

Service `app/services/event_page_layout_service.py`:
- `layout_sections(event, page)`;
- `page_layout_context(event, page)`: `layout` + `placeholder_ctx` for views;
- `enable_custom_layout`: copy of the global layout, global rows shared;
- `reset_to_global_layout`: deletes `event` rows no longer used on other pages;
- `add_row`, `add_existing`: allowed blocks or existing rows;
- `remove_section`: fixed blocks cannot be removed;
- `reorder`, `toggle_visible`;
- `delete_row_everywhere`: a deleted global row disappears from every layout;
- `row_label`.

A global row added after customisation does not appear in already customised layouts: add it with "Add existing".

## Placeholders

`app/utils/content_placeholders.py`. They work in the box title, text (links included), button text and button link (`partials/_content_row.html`, variable `placeholder_ctx`).

| Placeholder | Value |
| --- | --- |
| `{location_url}` | location public page (empty if `page_active` is false) |
| `{location_name}`, `{location_city}` | location name and city |
| `{location_maps_url}` | Google Maps (`map_query` or address) |
| `{location_website}` | location website (validated with `safe_link_url`) |
| `{event_name}`, `{event_url}` | event name and page |
| `{schedule_url}` | schedule (empty if not visible to the viewer) |
| `{participants_url}` | Who's coming |
| `{rooms_url}` | rooms (empty if not accessible to the viewer) |
| `{tickets_url}`, `{options_url}`, `{gadgets_url}` | anchors `#ticketListGroup`, `#optionsSection`, `#gadgetsSection` on the event page |
| `{booking_url}` | `#prenota` anchor on the event page: start of the booking area ("Prenota il tuo posto" block when logged in, ticket list for everyone else, ended-event notice) |

Security rules:
- values are escaped, and the title and button text are escaped around the values too;
- URLs go through `safe_link_url`, so a `javascript:` becomes empty;
- unknown braces are left untouched;
- a box whose button link uses an empty placeholder is not shown (`button_link_is_broken`);
- outside the event page (home, location) placeholders are empty;
- on save, a link made of placeholders (e.g. `{location_url}`) is validated against a dummy value (`probe_link`).

## Admin

- `/admin/home-content-rows`:
  - one card per scope: Home, Events – global rows, Events – single event rows, Location;
  - each user only sees the cards of their permission (`content.manage_home_sections`, `event.manage`, `location.manage`);
  - Name column (`name` or automatic label);
  - "New row" in the Home and Events – global rows cards.
- Row editor:
  - "Row name" field;
  - for event rows, the "Available placeholders" box;
  - "Go back" to the page of origin: for a global row opened from an event's Pages tab it returns to that tab (origin in the session, key `row_edit_origin`, set by the `admin.home_content_row_edit_from_event` route; the rows list and the global layout reset it).
  - Permissions per scope (`_check_row_permission`).
- Admin Home menu: also visible with only `event.manage` or `location.manage`; each entry follows its route's permission.
- `/admin/event-page-layout` (admin Home menu, permission `event.manage`): one tab per page (`#layout-<page>`) with:
  - drag-and-drop ordering;
  - eye;
  - Remove;
  - Add row;
  - Add existing block or row.
- Event editor › Pages (`/admin/events/<id>/pages`): the same tabs.
  - For each page "Customise this page for the event", then the same editor and "Reset to global layout".
  - Shared editor in `admin/event_page_layout/_layout_editor.html`.

## Reads and placeholders

- Public pages never write: if a page's global layout is missing, `layout_sections` returns unsaved default sections. Global sections are created by the admin editor (GET with commit) and by editing operations.
- `page_layout_context` computes placeholders only if the layout shows at least one active content row (detail page included).
- `{rooms_url}` follows the header Rooms button rule (`user_has_room_access`, in `room_occupancy_service`).

## Tests

- `test/test_event_pages_baseline.py`:
  - characterisation of the pages before the split;
  - detail and Schedule layouts;
  - single Survey block.
- `test_event_pages_layout_service.py`, `test_event_pages_placeholders.py`, `test_event_pages_rows_admin.py`, `test_event_pages_layout_admin.py`.
