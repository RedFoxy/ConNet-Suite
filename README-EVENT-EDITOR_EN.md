# Event editor (admin)

Event edit tabs under `/admin/events/<id>/*`, templates in `connet-suite/app/templates/admin/event_detail/`. Permission `event.manage` (the Rooms sub-pages have their own permissions).

## Shell

`_layout.html`, container `.event-editor`:

- **Header**: name, dates, venue, status (registrations open/closed, visible/hidden, manual approval), "View public page" (`event_public_url`, hidden if the event has no start date), "Back to list", ⋯ menu with "Delete event".
- **Sidebar**: entries from `event_editor_nav(event)` (`app/blueprints/admin/events.py`), exposed to templates by an `admin_bp` `context_processor` as a function: the query (ticket count) only runs when the layout calls it. Groups: Configuration (General, Description), Sales (Tickets, Shop & Options, Rooms), Organization (Staff, Schedule), Badge (Configuration, Print). Shop is marked disabled when gadgets and options are both off, Rooms when `room_booking` is off or `booking_mode` is not `internal` (different tooltip for each case).
- **Mobile** (< 992px): the sidebar becomes the `#ee-section-select` dropdown.
- Blocks for child tabs: `ee_title`, `ee_subtitle`, `ee_body_class` (extra classes on the `.ee-body` container, empty by default: the legacy `.ee-legacy` frame has been removed), `event_content`, `event_modals`.

## Component kit

| File | Content |
|------|---------|
| `admin/event_detail/_ui.html` | macros `section_card`, `field`, `switch_row`, `item_list`/`item_row`, `empty_state`, `save_bar`, plus the phases 2-4 macros (below) |
| `static/css/admin/event-editor.css` | tokens (`--ee-*`, palette of the Stitch design system "ConNet Admin": yellow `#ffcd58` (`--ee-primary`) for primary action/active item/focus/selection, same yellow (`--ee-warning`) for warnings, light green `#4ade80`/red `#ff6b6b`, danger buttons solid red with black text) and styles, all under `.event-editor` |
| `static/js/admin/event-editor.js` | save bar, `window.EventEditor.rebaseline(formId)` / `rebaselineField(formId, el)` / `refresh(formId)` |

## Save bar

`save_bar(form_id)` tracks a single form (the tab's main form). It counts controls whose value differs from the value at load time, shows "N unsaved changes · Cancel · Save", and asks for confirmation when leaving with open changes. A submit cancelled by another handler (e.g. validation, declined confirmation) does not disable the `beforeunload` warning. The bar is not triggered by immediate-action forms (custom buttons, participant snapshots). TinyMCE editors: `editor.save()` + `EventEditor.refresh()` on every change, `EventEditor.rebaselineField(formId, editor.getElement())` in `init_instance_callback` (editor field only, since v1.81.0).

## Description tab

Name and text per language in language tabs. If a required name is empty in a non-active language, on save the language tab opens on the first invalid field so the validation message is visible.

## Technical note: global rules in base_admin.html

`base_admin.html` defines global `!important` rules on `.nav-link` and `.dropdown-*` (colours, padding, line-height; below 1200px also transparent menu background/border). Kit components must not rely on them: avoid those classes or override them with `!important` under `.event-editor` (see `.ee-lang-tabs` and the header ⋯ menu). Applies to phases 2-4.

## Kit macros (phases 2-4)

Defined in `_ui.html`:

- `chapter(title, subtitle)`: chapter heading grouping several cards in a tab.
- `stat_tile(value, label)`: numeric tile (room statistics, badges).
- `seg_control(...)`: segmented control (filters/views).
- `modal_shell(id, title, ...)`: shell for the editor's Bootstrap modals; `modal_group(title)`: field group inside a modal (e.g. the Schedule modal).
- `section_card(..., actions=)`: the card accepts actions in its header.

## Modals outside `.event-editor`

The `event_modals` block is rendered outside the `.event-editor` container, so kit rules do not apply there. For modals, `.ee-modal` redefines the `--ee-*` tokens and shared rules are duplicated as `.event-editor X, .ee-modal X` selector lists. Any new kit rule also used in modals must be added to both lists. Modals are always opened with `bootstrap.Modal.getOrCreateInstance(...)`.

## Sidebar: sub-entries (`children`)

Entries of `event_editor_nav(event)` can have `children` (sub-tree). Rooms is the use case: the six rooms pages (`rooms/*.html`) are sidebar sub-entries, `rooms/_subnav.html` no longer exists. In the mobile select, children are rendered as `<optgroup>`. Without internal booking (`room_booking` off or external `booking_mode`) the rooms sub-pages answer 404, except Availability: the Rooms entry is flagged as disabled, has no sub-entries and links to Availability (`admin.event_edit_rooms`), which explains the state. In the mobile select a group is closed before an entry with children and reopened only if more entries follow (no empty `optgroup`).

## Shop: reduction settings

The four option/gadget reduction flags (formerly in the Tickets tab) are in the Shop & Options tab, Settings chapter. Route `POST /admin/events/<id>/shop/settings` (`admin.event_shop_settings_save`, permission `event.manage`), which saves only those four flags. `event_ticket_settings_save` no longer reads them: each form saves only its own checkboxes (a checkbox missing from the form is saved as `False`, so the two forms must not share fields).

## Shared room statistics

`rooms/_stats_body.html` is also included by `admin/rooms_stats.html` (global page, outside the editor). It renders the kit (`stat_tile` etc.) only with `ee_kit=true`; without the flag it keeps the original markup.

## Form contract (test)

The restyle must not change what the browser submits nor the `id`s used by JS (modals are populated by `id`: a removed `id` silences the modal with no server error).

| File | Role |
|------|------|
| `connet-suite/test/event_editor_contract.py` | `form_contract(html, event_id)`: extracts forms (normalized action, method, field names) and `id`s of a page |
| `connet-suite/test/test_event_editor_contract.py` | for each page checks current contract ⊇ snapshot, except `CONTRACT_EXCEPTIONS` |
| `connet-suite/test/fixtures/event_editor_contract.json` | contract snapshot |
| `connet-suite/test/tools/capture_event_editor_contract.py` | regenerates the snapshot |

`CONTRACT_EXCEPTIONS` declares intended per-page differences with the keys `removed_fields`, `removed_ids`, `removed_forms` (e.g. the four reduction flags removed from Tickets).

**Regenerating the snapshot** (`capture_event_editor_contract.py`) is legitimate only for an intentional, declared change of fields/`id`s/forms (new fields or routes). If a restyle breaks a test, fix the template instead of regenerating the snapshot.

## Kit layout for other admin pages (v1.79.0)

The kit is also used outside the event editor through the layout `admin/_kit_page.html` (extends `base_admin.html`, wraps content in `.event-editor` and loads `event-editor.js`, needed by the save bar).

| Block | Content |
|-------|---------|
| `kit_title` / `kit_subtitle` | title and subtitle, rendered by the `page_head` macro |
| `kit_actions` | header buttons (right of the title) |
| `kit_content` | body, inside `.event-editor` |
| `kit_modals` | modals: stay outside `.event-editor` (use `.ee-modal`) |

The `page_head(title, subtitle, icon)` macro (in `admin/event_detail/_ui.html`) renders the page header. None of these pages needs an event: permissions remain those of the routes (`event.manage`, `location.manage`).

Converted pages: `/admin/events`, `/admin/events/participation-roles`, `/admin/badge-templates`, `/admin/gadgets`, `/admin/locations`, `/admin/locations/edit/<id>` and `/new`. Badge > Print was also aligned to the mockup (bars in tiles, filters in the export header, queue with count and client-side text filter, side-panel preview, eager loading of badge users/profiles).

**Badge > Print, rows**: real name links to the user profile, badge name in yellow, tier chip in the `ticket_tier_accent` colour, no Species column (shown in the preview). Each row has the preview (icon) and **Print**: `POST /admin/events/<id>/badges_export/<badge_id>/zip` (CSRF; button bound to a form outside `bulkActionsForm`) (`event.manage`; 404 for a badge of another event, for unpaid extra badges and for users without a paid ticket for the event: `badge_in_print_scope`, same scope as the page and the bulk export; up to v1.137 any paid order was enough) synchronously returns a ZIP with `badge_<id_member>.png` (`badge_fursuit_<badge_id>.png` for fursuits) (composed image, as in the full ZIP export), and `data/` (since 16/10/2026, v1.109.2: previously `dati/` plus an `elementi/` folder with the separate pieces, now removed): Data CSV with QR and photo, same columns as the Excel Data export, and as `background_<template id>.png` the background with all fixed elements already drawn (`badge_export_service.render_static_layer_png`, at print DPI): only the dynamic ones are left out (`is_dynamic_element`: texts 1-4, member ID, ticket tier, photo, QR, fursuiter icon), which the supplier composes from the CSV. Since v1.138.0 the ZIP follows the Content and Separate elements choices of the Export bar: the POST adds `content` and `separate_elements` (without them it stays Data + badges without elements, the content described above), and with Separate elements it also holds `elementi/<name>/element_*`. A queued badge moves to the history (`is_printed`, `printed_at`) whatever the content; reprinting a badge that was already printed keeps its date (up to v1.137 it was updated). The button sends the POST via `fetch` (CSRF from `singlePrintForm`), shows a spinner, downloads the ZIP (name from `Content-Disposition`: `{USERNAME}_{ID}_Badge_{EVENT}.zip`, v1.82.0) and only then reloads the page; if the response is not a ZIP it shows an `alert` and does not reload.

**Bulk export** (a single one since v1.138.0, replacing "Export Excel Data (ZIP)" and "Export Full Badge ZIP"): an Export bar at the top of the page, before the tiles, with filter (Everything, All tiers, Single tier with the tier select, Fursuits only), print status (To print, Already printed, All), content (Data + badges, Data only, Badges only) and a Separate elements box (off with Data only). The last choice is kept in `localStorage` (`wo.badgeExport.prefs`). The filter also hides queue and history rows (`hidden` attribute, `data-ee-fursuit`/`data-ee-tier` data attributes) and updates the tiles and the queue count; tiers never include fursuits, as in `select_badges`. With badges ticked in the queue the form sends `badge_ids` and the server exports only those, ignoring filter and status, always within the event/paid ticket/paid extras scope. Started with `POST /admin/events/<id>/badges_export/run` (`admin.export_badges`, CSRF via `WO.fetchJson`), RQ job `export_badges_job`; confirmation only with "To print", the only status that moves exported badges to the history (row lock and `is_printed` re-check). ZIP layout (`write_badges_zip` in `badge_export_service`): top-level `<Tier>/` and `fursuit/`; with data `Badge_<folder>.csv`, raw files (`qrcode_<n>.png`, photo with its upload name) and `background_<folder>.png` (background with the template's fixed elements already drawn; without a layout the raw file `background_<template id>.<ext>`); with badges `badge_<n>.png` / `badge_fursuit_<id>.png`, without a layout `foto/` and `qrcode/` at the top level; with Separate elements `<folder>/elementi/<name>/element_*`. Folder names come from `_badge_tier_folder` and are made unique by `_TierFolderAllocator` (by `ticket_id`, `N-D` last, `_1`, `_2`... on reserved or duplicate names). **Photos in the data exports**: same photo as the render (`_badge_export_photo`: badge photo if the file exists, otherwise the public profile photo only if visible); `picture` column = name of the file in the ZIP, empty if none; different photos with the same name become `<name>_1.<ext>`, ... (`_zip_write_unique`).

**Previews**: thumbnail and side panel use `badge_photo_url(badge)` (`app/services/badge_svg_service.py`), same logic as the render (`badge_photo_candidates`): the badge photo if the file exists, otherwise the public profile photo (`public_avatar` for personal, `public_fursuit` for fursuit) only with `show_in_public_list`; `''` if none. The panel shows the rendered badge on top (`portal_tickets.api_badge_preview`, URL in `data-preview`, spinner) and the photo below; on 404 (no template/layout) only the photo or "No Photo".

**History**: sorted by latest print (`printed_at` descending, undated badges last); client-side "Search history..." filter (like "Filter queue...", it only matches name, nick, email, username and tier, `data-ee-search` cells), print date/time and status columns, per-row "Restore" (submit `reset_badge_id=<id>` in the same bulk-actions form, equivalent to `reset_selected` on that id). The date comes from `EventBadge.printed_at` (migration `f3b7d1a9c5e2`, applied with `upgrade-db.py`): set by "Mark as printed", by the bulk export with status "To print" and by the "Sent to print shop" checkbox in the user detail page, cleared by restore and "Reset All". Badges printed before the migration have a NULL date and the page shows "—".

**Compact buttons**: inside `.event-editor` and `.ee-modal`, `.btn` overrides the pill shape from `style.css` (smaller padding and radius). New kit buttons must not redefine sizes inline.

**Events list and inactive events**: `/admin/events` shows only active events by default (`is_active` true or NULL); the `#toggleInactiveEvents` switch (`ee-header-switch` class, yellow when on) in the header navigates to `?show_inactive=1` and shows the inactive count in parentheses. State lives only in the query string.

**Striped lists**: the `ee-table-striped` class on the `<table>` (events list, participation roles, badge templates, gadget catalog, locations) gives even rows an `rgba(255,255,255,.04)` background via `--bs-table-bg-type` (Bootstrap paints the cell background as an inset `box-shadow`); gadget row hover sets `--bs-table-bg-state: transparent` and wins. Not used in modal tables or in the event editor tables. Gadget catalog "Type" column: `ee-chip-success` + `bi-layers` (Both), `ee-chip-sky` `#7dd3fc` + `bi-shop` (Shop only), `ee-chip-lilac` `#c4b5fd` + `bi-ticket-perforated` (Ticket only).

**Column modals** (ticket, extra option, gadget): per-language name on top, fields in `col-lg-*` columns (stacked on mobile). Language tabs are linked: the button (`data-bs-target` on the name pane) and every pane of the same language carry `data-ee-lang-group="<group>"` and `data-ee-lang="<lang>"`; on `shown.bs.tab`, `event-editor.js` activates (`show active`) the other panes of the group (description, warning). `EventEditor.resetLangTabs(group)` resets the group to the first language and must be called when the modal opens (groups `ticket`, `opt`, `gadget`). Helper classes: `ee-switch-boxed` (switch in an input-height box, to sit next to a field), `ee-switch-boxes` (side-by-side switches), `ee-field-stack` (stacked fields in a column), `ee-modal-divider` (separator). TinyMCE in 1/3 columns uses `toolbar_mode: 'wrap'`. Field names and `id`s unchanged.

**Global contract** (`test/test_admin_kit_contract.py`, snapshot `test/fixtures/admin_kit_contract.json`, shared helper `assert_contract_kept`, regenerate with `test/tools/capture_admin_kit_contract.py`): for each converted page the current forms, fields and `id`s must include those of the snapshot. Regenerating it is legitimate only for an intentional change of fields/`id`s/forms (new fields or routes); a test broken by a restyle is fixed in the template.

## List pages and clickable rows (v1.80.0)

Converted to the `admin/_kit_page.html` layout: `/admin/hero-carousel`, home rows (`home_content/rows_list`), pages (`pages_list`), rules (`rules_manage`), volunteer departments, users, volunteer/dealer/panel applications, members registry (`members_registry`), coupons, receipts registry, transaction search, expenses/income report (read-only) and assemblies. Lists already in the kit (events, locations, participation roles, badge templates, gadgets) use the same clickable row. Routes, field names, GET parameters, pagination, exports and validation do not change (snapshot in `test/fixtures/admin_kit_contract.json`).

**Clickable row** (`event-editor.js`, listeners delegated on `document`, also valid for JS-generated rows):

| Attribute on the `<tr>` | Effect |
|-------------------------|--------|
| `data-ee-row-href="<url>"` | click: `location.href`; Ctrl/Cmd+click or middle click (`auxclick`): new tab. Same-site URLs only |
| `data-ee-row-click="<selector>"` | click: `.click()` on the control found in the row (e.g. `[data-ee-row-edit]` on the pencil opening a modal). Empty or invalid selector ignored |

The click does not fire when it starts from `a, button, input, select, textarea, label, summary, [contenteditable], [data-ee-no-row]`, with selected text, or on rows without the attribute. The explicit edit link/button stays in the row (keyboard access). Read-only rows (expenses/income report) carry no attributes. Style: `tr[data-ee-row-href], tr[data-ee-row-click]` with `cursor: pointer` and a light hover that does not cancel the striped rows.

**Filter bar** `.ee-filter-bar` (`<form method="GET">` with the same `name`s as before; `.ee-filter-grow` for the wide field; `.ee-filterbar` remains only for the gadget catalog). **Pagination**: `.pagination` in kit style (dark pages, active `--ee-primary`); links keep all filters. **Sortable headers**: `.ee-sort-link` (active in yellow). **Status chips**: partial `admin/_kit_status_chips.html` (`application_status_chip`, `member_status_chip`). **Tables**: `table ee-table ee-table-striped align-middle mb-0` in `.table-responsive`. **Inputs**: `.form-control`/`.form-select` under `.event-editor` and `.ee-modal` use the `--ee-bg` background (beating the global `style.css` rule), yellow focus, dashed disabled state.

**Modals**: rules, coupons and assembly creation use `modal_shell` (`kit_modals` block, `bootstrap.Modal.getOrCreateInstance`). Departments: dragging only from the `td.ee-drag-handle` handle (`data-ee-no-row`). Confirmations: `confirm({{ _("…")|tojson }})` in single-quoted attributes.

**Notes**: the users CSV export ignores `checkin_status`, `q`, `sort` and `bought_event_id` when it is the only `bought_*` filter (pre-existing, not fixed); `admin/panels/detail.html` showed `application.title` (fixed in v1.81.0).

## Kit extended to the whole admin (v1.81.0)

All admin pages, except the excluded ones below, use the kit: `admin/_kit_page.html` (or a dedicated layout), `section_card`, `ee-table ee-table-striped` tables, status chips, `.ee-filter-bar`, clickable rows, `modal_shell` modals in the `kit_modals` block, `confirm({{ _("…")|tojson }})` confirmations. Routes, field names/values, GET parameters, pagination, exports, validation, flashes and redirects are unchanged; form contract over 97 pages (`test/fixtures/admin_kit_contract.json`, `kit_pages` fixture).

**Converted areas**

| Area | Pages |
|------|-------|
| Dashboard | work queues as cards (`.ee-queue*`), operational tools, centered QR scanner modal |
| User detail | `admin/user_detail/_layout.html` layout (identity header, grouped sidebar, `#ee-section-select` below 992px, `user_modals` block); Profile, Roles & Groups, Actions, Communications (v1.82.0), Showcase, Notes & Log, Audit, Orders, Badges, Rooms, Membership, Cart tabs; new user, roles, GDPR (registry, detail, access reason) |
| Orders and finance | order detail (own layout with header), coupon, finance stats, refunds report, sales overview, participant stats, room stats and comparison (`_stats_body.html` kit only), sales and pickup report |
| Queues and RUNTS | cancellations, wire transfers, refunds + refund detail, member admissions, order modifications, ticket transfers, rooms; RUNTS years, categories, statement, category detail, supplement, expenses |
| Content and SEO | hero carousel, home row and sections, custom page, SEO list/edit/social/settings (`_settings_macros.html`) |
| Volunteers, dealers, panels | application detail, public page settings, FAQ, department |
| System and communications | global settings (left menu since v1.83.0), activity log (`aside#audit-detail` panel), job status, Telegram/notification/email communications (`_target_audience_selector.html`, `_force_preferences.html`), Telegram bot menu (tree list, form) |
| Assemblies and members | assembly detail (centered scanner), minutes, members registry history |

**New shared macros and helpers**

- `admin/_kit_forms.html`: `tinymce_savebar_hooks(form_id)` (last keys of `tinymce.init`: `editor.save()` + `EventEditor.refresh` on change, `EventEditor.rebaselineField` in `init_instance_callback`) and `lang_tab_invalid_handler(form_id)` (opens the language tab of the first invalid required field). TinyMCE textareas must have an `id`.
- `admin/_kit_application.html`: shared rendering of application detail, FAQ and public page settings for volunteers, dealers and panels.
- `admin/queues/_kit_queue.html`: `queue_pager` (Prev/Next + "Page N of M"), `room_kind_chip`, `queue_date` (local date and time).
- `admin/_message_preview.html`: live preview of Telegram messages and notifications (DOMParser with a tag whitelist, no `innerHTML` of the text; `allow_br` for notifications).
- `modal_shell` (`event_detail/_ui.html`): optional `footer` (own buttons instead of the submit), `static` (static backdrop, no Esc) and `centered` (`modal-dialog-centered`) parameters. Without them the output does not change.
- `EventEditor.rebaselineField(formId, el)`: realigns the baseline of a single field; used after TinyMCE init (including the event editor Description) so changes already made to other fields are not reset.
- Save bar: baseline keys by field name+occurrence; fields gone from the DOM count as changes (dynamic rows added/removed, e.g. badge prefixes in settings). Cancel also restores the rows (snapshot where needed).

**Forms without the save bar** (explicit button): user profile (saving goes through the GDPR reason modal; the unlock bar `#saveAdminBtnDiv` is sticky), communications and convocation (sends), application details (several independent forms), SEO social (rows reordered via DOM).

**Excluded pages** (own UI, maintainer's decision)

| Page | Reason |
|------|--------|
| `pos_transaction.html` | full-screen touch POS |
| `badge_template_editor.html` | canvas badge graphic editor |
| `file_editor.html` | full-screen file editor |
| `checkin.html` | tablet operational page, extends `base.html` |
| `badge_security_scan.html` | reachable without login (the only exemption from the `admin_bp` `before_request`) |
| `*_pdf.html`, `email/*` | printables and emails, not admin pages |

**Notes**: order detail and statistics laid out without a mockup; at 390px the order items table and the queues scroll inside `.table-responsive`; the users CSV export still ignores some filters (pre-existing).

## Maintainer fixes (v1.82.0)

| Area | Behaviour |
|------|-----------|
| Badge > Print, Export bar | The `exportForm` form starts via `WO.fetchJson` (POST with CSRF, `Accept: application/json`): `export_badges` returns `{job_id, status_url}`, or 400 `{error}` when no badge matches; plain requests go to `job_status_page` or back to the page with a flash. When the filter shows no rows in the chosen status the warning appears in the modal without calling the server. Modal `zipJobModal` (`modal_shell`, centered, static, Close disabled while processing) with the `.ee-job-progress` bar; polls `/admin/jobs/<id>/status` every 2 seconds (same permission + job ownership checks). When the job is done: download via `fetch` + blob (`downloadZipResponse`), modal closed and page reloaded after 1 second. Failed job, status not verifiable or failed download: message in the modal, which becomes closable and reloads the page on close. The Export button stays disabled for 2 seconds after starting. The `.ee-job-progress` and `.ee-banner-success` rules also apply under `.ee-modal` |
| Badge > Print, single "Print" | ZIP name `{USERNAME}_{ID}_Badge_{EVENT}.zip` (`_single_badge_zip_filename`): username and id of the badge's user, event name; each part goes through `secure_filename`, fallback `utente` / `evento_<id>`. `Content-Disposition` set with `headers.set(..., filename=...)`; the JS uses the header name. Personal and fursuit badges of the same user get the same file name (the files inside stay distinct) |
| Showcase (`/admin/users/<id>/public`, `user.manage`) | Avatar and fursuit photo: upload by clicking the frame, drag or Ctrl+V (`data-wo-dnd` / `data-wo-dnd-zone`, auto submit), removal and zoom. Socials: add and edit from a modal (`socialModal`, `action` `add_social` / `edit_social`), delete per row. Logic shared with the user side in `app/services/public_profile_service.py`: `validate_social` (`PUBLIC_PROFILE_SOCIAL_PLATFORMS` whitelist, lengths), `save_public_image` (JPEG re-encode without EXIF, max 1200 px, WebP and `sm_` variants, previous one deleted), `delete_public_image` (all variants), `sorted_socials`. Activity log: `user.public.edit`, `user.public.image`, `user.public.social`. Another user's social returns 404. Staff has no square crop like the user: the image is only resized |
| User detail, "Member record" group | Tabs **Profile** (personal data, application review, unlock), **Roles & Groups** (`/admin/users/<id>/roles`, Access & Roles card), **Actions** (`/actions`: member actions, email verification, account access, 2FA, document regeneration), **Communications** (`/communications`: emails to the user, direct bot message). Tab permissions as Profile (`user.manage` or `user.data.view`, with the GDPR access check of `_DATA_ACCESS_ENDPOINTS`); POSTs still go to `user_detail_profile` (same `name`s) and require `user.manage`. Hidden `return_tab` field (`profile`, `roles`, `actions`, `communications`, mapped by `USER_PROFILE_RETURN_TABS`; any other value → Profile): after the action the user returns to the originating tab. `update_roles` saves roles and email verification together: the Roles tab sends `is_verified` hidden with the current value, the email verification card sends the current roles hidden. Member actions in two columns: reason (`action_reason`) on the left, on the right Record resignation, Expel member (approved member only) and Anonymize account (GDPR, `admin.all` only), all solid danger; the GDPR button opens the usual confirmation and prefills "Reason/notes" with the reason when empty. Anonymization errors → Actions tab |
| Order detail | "Force status" card right below "Order items" |
| Home rows (`/admin/home-content-rows/<id>`) | Each block's language tabs carry `data-row-lang`: on `shown.bs.tab` the same language is activated on the other blocks (`bootstrap.Tab`). No field changes |
| Dashboard | Right column `col-lg-3` (`.ee-dash-side`, Quick search and Camera scanner stacked), queues on the left `col-lg-9` (`.ee-dash-main`). Below 992px a single column with the tools on top (DOM order); from 992px the order comes from `order` in `event-editor.css` (the Bootstrap subset has no `order-lg-*`). Scanner ids and JS unchanged |

## Maintainer fixes (v1.83.0)

| Area | Behaviour |
|------|-----------|
| User detail › Actions | "Member actions" uses `.ee-reason-grid`: label on its own row, reason field and button column top-aligned (from 992px). Order: Disable/Re-enable account (`.ee-btn-danger-line` / `.ee-btn-ok`, separate `accountToggleForm` linked through `form=`; on submit the JS copies the reason into the hidden `action_reason` field), Record resignation (`.ee-btn-resign`, yellow), Expel member (`.ee-btn-expel`, dark orange), Anonymize (GDPR) (`btn-danger`). Optional deactivation reason: `users.account_disabled_reason`/`_at`, cleared on reactivation, shown in "Account access" and on the Profile, logged in the activity log under the `motivazione` key. Row `.ee-user-grid.ee-user-grid-3` (one column per card from 992px): Regenerate documents (`.ee-btn-stack-full`, Receipts `ee-btn-primary`, Tickets `ee-btn-ok`, last Destroy all cache `btn-danger`, `regen_type=all`), 2FA (`admin.all` only), Email verification (switch `data-ud-autosubmit` submitting the form on change, hidden `update_roles=1`, `update_scope=verify`, spinner `ud_is_verified_spinner`, Save button inside `<noscript>`). "Account access" below: deactivation status and reason |
| User detail › Communications | Direct message (bot) on the left, User communications on the right |
| Image upload zone | Macro `admin/_image_upload.html`: `image_upload_zone(input_id, fields, image_url, label, delete_fields, delete_confirm, shape='round'|'portrait', placeholder_icon, extra_class, delete_form_id)` (form with `data-wo-dnd-zone`, auto-submitting `data-wo-dnd` input, clickable frame, zoom button, Remove through a separate confirmed form) and `image_preview_modal()` (`imgPreviewModal` + `openImagePreview`). Used by Showcase (`ud_upload_<type>`, removal form `ud_delete_<type>`) and Badges (`badge_upload_<id>`, 3:4 frame `.ee-ud-portrait-frame`). Badge photo upload/removal only for badges of the page's user |
| Top admin menu | `app/blueprints/admin/nav.py`: `ADMIN_NAV` = section → item → exact endpoints (`_…` keys for pages without their own item: event editor, user tabs). `admin_nav_section()` and `admin_nav_item_active(section, item)` exposed by an `app_context_processor`; `base_admin.html` uses them for the top-level item (`nav_section`) and every dropdown item; the active dropdown item uses the same accent as the top-level one (`.navbar .dropdown-item.active`, with `!important` to beat the dropdown rules below 1200px). An endpoint belongs to one section only (checked at import) and to one dropdown item only (Contacts and SEO › Social point to the same page: only SEO › Social is active; checked by `test_admin_nav_active.py`); unlisted endpoints (dashboard, queues, order detail) activate nothing. New menu pages go there |
| Statistics | Inline Chart.js plugin `eePercentLabels` (percentage on slices above 4% and at the end of bars) and `tooltip(names)` (value and percentage; `names` maps province code → name, from `province_names()` on the `/api/geo` table). Overnight stays `col-lg-6 col-xl-4`; Orders column "sold / total" via `room_stats_add_totals()` (`EventRoomAvailability.quantity_total`, `None` when missing or 0); Gender chart (v1.85.0): attendees with a paid order and a membership valid during the event (`membership_valid_on_event()` in `statistics()`: `calendar` = calendar year of payment, `rolling` = one year from payment), `GENDER_CODES` codes |
| Schedule › Description and poster | Modal with `enctype=multipart/form-data`: description `.ee-sched-rich` with TinyMCE (content set by `setRich()`, `tinymce.triggerSave()` before submit, popups unlocked by the `focusin` on the modal), poster with `data-wo-dnd` (click/drag/Ctrl+V), `poster_remove`, `poster_copy_from` (Duplicate). Server: `_save_schedule_poster` / `_copy_schedule_poster` / `_delete_schedule_poster` in `admin/events.py`, `EventScheduleEntry.description_html()` and `poster_rel_path()` for the public pages |
| Public schedule | `shop.event_schedule` (times in the viewer's profile timezone via `user_tz_name()`, `start_of`/`end_of`; per-day layout in `_schedule_days_layout()`: the timeline starts at the first entry's hour and ends with the last one, gaps of at least `SCHED_MIN_GAP` (3 h) collapsed into a band, rooms with no entries that day hidden, scale `SCHED_PX_PER_MIN` 1.2 px/min, lanes `_assign_lanes`, current-time line; **Grid/List** view remembered in `localStorage` (`wo-sched-view`, no URL parameter), list by default below 768 px when nothing is stored; entry in progress highlighted, bell on entries with a Telegram alert, change labels) and `shop.event_schedule_entry` (entry detail, `_speaker_cards_public`, own meta, change box with the original time/room struck through, **Alert me on Telegram** button); shared visibility in `_schedule_locked_response` (the `schedule_visible_from` publication date only applies to user-facing visibilities: staff, and therefore "Staff only", always see the schedule; with "Staff only" the editor does not mark entries as not yet published and explains it next to the date); CSS `static/css/event-schedule.css`; `back_to_schedule_url` in `events/_event_header.html` shows "Back to schedule" |
| Schedule › Allowed dates | `_schedule_date_range(event)`: local days from `start_date - SCHEDULE_DAYS_MARGIN` (2) to `end_date + SCHEDULE_DAYS_MARGIN`; `min`/`max` on the modal inputs, check in `event_schedule_save` (start and end), `bi-calendar-x` icon on out-of-range entries in the grid |
| Schedule › Speakers | `EventScheduleEntrySpeaker` (`event_schedule_entry_speakers`: `entry_id`, `user_id`, `position`, unique per entry-user pair, cascade on entry and user). Modal: search via `admin.event_staff_user_search` (username, email, public name; returns `public`), rows ordered with arrows, repeated `speaker_ids` fields in order; `event_schedule_save` replaces the list dropping duplicates and unknown ids. `EventScheduleEntrySpeaker.card()` gives public name, avatar and link; public schedule (`shop.event_schedule`): with a public profile (same rule as `public_user_profile`) public name, photo and link; without, person icon and username with no link |
| Schedule › Duplicate entry | `.ee-sched-dup` button (copy icon, below the trash can) on every grid entry: `openEntryModal(id, true)` opens the modal with texts in all languages, room, colour, times and order but an empty `entry_id`, so saving (`event_schedule_save`) creates a new entry; only the day/time needs changing. No dedicated route (v1.85.0). Open day kept: the JS adds `sched_day` (day of the active tab) to every POST form on the page and all schedule routes redirect through `_schedule_redirect()`, which stores the day in the session (`session['sched_day'][str(event_id)]`, no URL parameter) and redirects to the clean page; saving an entry opens the saved entry's day; a new entry starts on the visible day at the event start time |
| Schedule › Timezone | In admin, times are entered and shown in the system timezone (`APP_TIMEZONE`): fields with `datetime_local_input`, save with `local_naive_to_utc_naive`, admin grid with `datetime_format(..., system_tz=True)` (new filter parameter that ignores the profile timezone). Public pages use the viewer's profile timezone (`user_tz_name()` in `app/utils/timezone.py`), system timezone for users who did not choose one. Assemblies, deadlines and business rules stay on the system timezone |
| Schedule › Changes | `.ee-sched-var` button (hourglass) on every entry, or the `#entryChangeBar` button at the top of the entry modal (saved entries only; `openChangeFromEntry()` closes that modal and opens the other, meant for phones) → `#changeModal` → `admin.event_schedule_change` (POST `kind`): `delay` (start and end + N minutes, 1-1440), `reschedule` (new start, same duration), `move` (new room), `cancel` (entry cancelled: `is_cancelled`, struck through with the "Cancelled" label on the public pages and in the grid, no 15/5/0 reminders), `clear` (removes the labels, cancellation included; notifies only if the entry was cancelled). Logic in `app/services/schedule_changes.py:apply_change()`, shared with the Telegram bot (Staff › Schedule, see README-TELEGRAM_EN.md). On the first change the original time and room go to `orig_start_time`/`orig_end_time`/`orig_stage`; `change_status` = `delayed`/`rescheduled`; properties `time_changed`, `stage_changed`, `delay_minutes`, `has_changes` on `EventScheduleEntry`. Delay and reschedule respect `_schedule_date_range` and reset the flags of alerts already sent. With `notify=1` it enqueues `notify_schedule_change` (`low` queue): IT+EN message to the Telegram channels with `schedule_alerts`, message in the user's language to whoever asked for alerts on the entry |
| Schedule › List view | `.ee-sched-views` toggle (Grid / List) next to the days: the `is-list` class on `.ee-sched` hides the grid and shows `.ee-sched-list`, the day's entries ordered by start (then `display_order`) with the room spelled out, from `sched.by_day` in `_schedule_grid()`. The entry box is the `sched_block` macro shared with the grid (same actions: edit, duplicate, change, delete). The choice is stored only in `localStorage` (key `ee-sched-view`, no URL parameter) and applied by an inline script at the top of `.ee-sched` before painting: it survives saves and logins on the same browser |
| Schedule › Telegram alerts | `EventScheduleReminder` (`event_schedule_reminders`: `entry_id`, `user_id`, `sent_15`/`sent_5`/`sent_start`, unique per pair). Route `shop.event_schedule_entry_remind` (POST `/programma/voce/<id>/avvisami`, login, linked Telegram, same visibility as the schedule, only entries not started yet) toggles and sends a confirmation. Sending in `app/services/schedule_alerts.py`: `send_due_reminders()` (15 min, 5 min, start; missed window = only the current alert; nothing after 10 min from the start) called every minute by `scheduled_reminders_job` (self-rescheduling RQ job, seeded by `rq_worker.py` with `seed_reminders_job_if_missing`). Bot command `/smetti_<id>` (one entry) and `/smetti` (all entries not started yet) |
| Orders without a ticket | `Order.has_event_ticket` / `Order.ticket_item_exists()`: admission status, check-in, ticket download/preview only for `standard` orders with an event and a ticket line. User Orders tab (`ticket_order_ids` computed in one query), order detail, `checkin_perform`, `download_ticket`, `preview_order_ticket`, `tickets_list`, `get_current_ticket_order`, user-side order detail. Same criterion for entered/waiting in the Sales report (ticket ids in one query), the user list check-in filter (separate subquery on ticket orders: a room child no longer makes an entered user "Not entered"), the parent picked by `attach_order_to_active_ticket`, the shop block `_check_existing_order_for_event`, the paid ticket of the event page/`event_save_cart`, later room purchase (`_room_topup_eligible`, `_user_has_paid_ticket`) and accessory carts/registration opening in checkout. A voided ticket line (`is_void`) does not count. Same criterion for the badge page and APIs, survey, ticket transfer (`can_transfer_order`), "Cancel options and gadgets", badge print export (`_badge_print_user_ids`) and "Who's attending" (`get_event_participants`). Check-in revocation: `POST /admin/checkin/<uid>/revoke` (`admin.checkin_revoke`, permission `event.manage`, `event.checkin` is not enough; button shown only with `event.manage`; ticket orders only), clears `checked_in_at`/`checked_in_by`/`checkin_notes`, identity verification is kept; log `event.checkin.revoke` with the previous values; `return_to=user_orders` goes back to the user Orders tab |
| Sales report: gadgets and options | `admin.event_sales_report` groups gadgets and options by id (`sales_item_key` in `event_stats_service.py`: `g<gadget>[v<variant>][b]`, `b` = included in the ticket, or `o<option>`), not by `OrderItem.description`, which is stored in the language and with the name in use at purchase time; label with the current name in the current language (`sales_item_label`). Historical rows without ids stay grouped by description. Membership fee and rooms are also excluded by `item_type`. "List" opens the user list with `bought_item=<key>` (`sales_item_condition`, also in the CSV export and the check-in filter) (v1.111.1) |
| User list CSV export | `admin.export_users_csv` uses the same query as the list (`_users_filter_args` + `_filtered_users_query` in `admin/users.py`): roles, purchase filters (`bought_*`, including `bought_event_id` alone), check-in (`checkin_status`), search (`q`), status and sorting (`sort`); the "Export register" button also passes `q` and `sort`. From the sales report "Entered"/"Waiting" views the CSV contains only those attendees (v1.111.2) |
| Global Settings (`/admin/settings`) | Kit left menu (`ee-shell`, `ee-sidebar`, `ee-nav-group`, `ee-nav-link`; below 992px `#settingsSectionSelect` + search) instead of tabs. Groups General (Localization, Sales & availability, Membership card, Badge + badge prefix sequence), System (Access & maintenance, Sessions & security, Logs & uploads), Organization (Company data & receipts, Fiscal year & RUNTS), Payments (Bank transfer, Stripe, PayPal: cards Credentials / Account details, Incoming fees, Outgoing fees, Timing), Communications (Email, PEC, Telegram bot), Applications (Volunteers, Dealer's Den, Panel), Other. Explicit map `SETTINGS_SECTION_MAP` (key → section, card) in `admin/settings.py`, unmapped keys go to Other (item hidden when empty); `build_settings_nav()` builds groups/sections/cards, empty sections omitted. A single `settingsForm` and a single Save bar: `panel-<section>` panels shown/hidden client-side; open section from `#<section>` in the URL, then `localStorage` (`activeSettingsSection`); hidden `active_section` field → redirect to `/admin/settings#<section>` after saving (known section ids only). `data-ee-dirty-dot` dot on items with unsaved changes (compared with the initial values, badge prefix sequence included). "Search settings" filters rows (`data-ee-search`: description + key) across all sections, shows the panels with matches and the match count on the items. `render_setting_item` rows (`_settings_macros.html`): label, monospace key and "Updated on …" on the left, control on the right; booleans via `switch_row`, secrets `type=password` with a show/hide button (the stored value never reaches the DOM; the secret branch comes before the wide-field one, so even a secret longer than 60 characters such as `STRIPE_SECRET_KEY` stays a password field, never a textarea); `name`s unchanged (`setting_<KEY>`, `tier_code[]`). `render_setting_control` shared with `render_setting_row` (SEO/Analytics pages). The POST applies `_apply_settings_post` only to the keys shown (SEO_/GA4_/CLARITY_ and the badge prefix sequence excluded): before, a SEO bool missing from the form, such as `SEO_ROBOTS_NOINDEX_SITE`, was reset on every save |

## Redesign status

| Phase | Tabs | Status |
|-------|------|--------|
| 1 | shell, General, Description | v1.77.0 |
| 2 | Tickets, Shop & Options | v1.78.0 |
| 3 | Schedule, Staff | v1.78.0 |
| 4 | Badge (Configuration, Print), Rooms | v1.78.0 |

All editor tabs are converted to the kit.
