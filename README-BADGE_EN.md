# Badge: templates, canvas and fursuiter icon

## Templates and canvas

A badge template is a canvas of positioned elements. Element types: text, shape, photo, QR, image, vector graphic, fursuiter icon.

| Component | File |
|---|---|
| Editor (UI) | `app/templates/admin/badge_template_editor.html` + `app/static/js/badge_template_editor.js` |
| Single renderer (SVG) | `app/services/badge_svg_service.py` |
| Rasterisation (resvg) | `app/utils/svg_raster.py` |
| Export (PNG/PDF, layers) | `app/services/badge_export_service.py` |
| Preview cache | `app/badge_renderer.py` |

The SVG is generated in one place (`badge_svg_service.py`); previews, PNG, PDF and layered exports derive from it.

Hidden layer: the eye in the Layers panel (or "Hide" in the context menu) sets `hidden: true` on the element. The value is saved in the layout, survives saving and can be undone. A hidden element is not drawn in badges, previews, PNG/PDF, layered export (no file), SVG export or embedded fonts; when the value is missing or false the element is visible. Re-importing an SVG leaves hidden elements untouched. Hiding a layer removes it from the selection (properties panel closed, arrow keys have no effect) and it cannot be selected, from the canvas or the Layers panel, until it is shown again (v1.110.8).

Uploaded SVG check (`app/utils/svg_safety.py`, `svg_upload_is_safe`): XML parsing with an allowlist (no substring matching). Applies to the fursuiter icon uploaded in the event and to the editor's "Import SVG" (`badge_template_import_svg`). An SVG is rejected if:

- it contains `<!DOCTYPE` or `<!ENTITY`, or is not well-formed XML;
- it contains processing instructions (`<?xml-stylesheet …?>`, XSLT) other than the leading `<?xml …?>` declaration, or attributes in namespaces other than none, `xlink:href`, `xml:space`/`xml:lang` and editor metadata (`xsl:version`, `xml:base` are rejected); animation `attributeName` only as a plain name (no `{…}`);
- the root is not `<svg>` in the SVG namespace;
- it contains elements outside the SVG namespace (only the Inkscape/Sodipodi/RDF/Dublin Core/Creative Commons metadata namespaces are allowed) or `script`, `foreignObject`, `iframe`, `embed`, `object`, `handler`, `listener` elements, whatever the prefix;
- it contains `set`/`animate`/`animateTransform`/`animateMotion` with `attributeName` `href`/`xlink:href` or `on*`;
- it contains an `on*` attribute (any case);
- `href`/`xlink:href` point to anything other than `#id` or `data:image/png|jpeg|webp` (character entities are resolved by the parser, so `&#106;avascript:` is rejected); `data:image/svg+xml` is allowed only on `<image>`, as in the editor exports;
- an attribute or a `<style>` element contains `url()` pointing to anything other than `#id`, an embedded image or an embedded font (`data:font/...`), or `@import` or CSS escapes (`\`).

The editor's own SVG exports (embedded `@font-face` fonts, embedded vector graphics) can still be re-imported.

Template background and images (assets): besides the extension (`png`, `jpg`, `jpeg`, `webp`) the content is checked with `is_valid_product_image` (v1.134.0); an SVG or HTML file renamed `.png` is rejected (message "Invalid background: unsupported format or corrupted file."). Fonts (`ttf`, `otf`) only get the extension check. The badge photo (admin and portal) is saved by `save_badge_photo`: JPEG, max 600x800, no EXIF.

## Fursuiter icon

`fursuit_icon` template element, drawn by `app/services/badge_fursuit_icon.py`.

- Rule: drawn only if the holder has the `fursuiter` participation role in the `is_latest` profile; otherwise the element draws nothing. A GDPR-anonymised user (`User.is_gdpr_anonymized`) gets no icon: the GDPR routine does not remove participation roles, so the check is explicit in `is_fursuiter`.
- Per-event configuration: Events › Badge › "Fursuiter icon on the badge". Three modes, stored in `events.fursuit_icon_mode`, `events.fursuit_icon_image`, `events.fursuit_icon_bootstrap` (migration `f3a9c2e7b154`):
  - `paw`: paw (default), path `static/images/badge_paw.svg`;
  - `image`: uploaded image (PNG, JPG, WEBP, SVG; click, drag or Ctrl+V), saved with the Save button in `static/uploads/events/<id>/fursuit_icon/`. Raster images are opened with Pillow and saved with the extension of their real format (`PNG`→png, `JPEG`→jpg, `WEBP`→webp): a JPEG named `.png` becomes `.jpg` (the resolver picks the MIME type from the extension and resvg draws nothing when MIME and content differ). Unreadable files or other formats are rejected;
  - `bootstrap`: Bootstrap Icons icon given by name (e.g. `bi-star-fill`). The name is normalised: lowercase, the class string copied from the site (`bi bi-star-fill`) and the bare name (`star-fill`) are accepted, both stored as `bi-star-fill`.
- Bootstrap icon: converted to a vector path with fontTools from `bootstrap-icons.woff` (resvg does not read woff fonts). `fonttools==4.66.1` is in `requirements.txt`.
- Replacing the image: uploading a new image deletes the previous file after the commit, only if (realpath) inside `static/uploads/events/<id>/fursuit_icon/`; filesystem errors are ignored. Switching to `paw` or `bootstrap` keeps the file, so `image` can be selected again without re-uploading.
- Fallback: if the image is missing or the Bootstrap name does not exist, the paw is used. In `image` mode without a path the paw is used with no warning. When the file is missing on disk the log gets one warning per process and per path (`_WARNED_MISSING`) instead of one per badge, and Badge configuration shows the warning "The fursuiter icon file is no longer available: badges use the paw. Upload the image again." (`event_icon_file_missing`).
- Bulk export (`select_badges`, used by `export_badges_job`): `selectinload` of `user` → `profiles` → `participation_roles`, one query per level instead of ~3 per badge.
- Editor: the preview always shows the paw, regardless of the event configuration and role.
- Colour: element property, applies to the paw and Bootstrap icons; the uploaded image keeps its own colours.
- Preview cache: regenerated when the holder's role or the event's icon configuration changes.

## Printing and export

Events › Badge › Print page (`/admin/events/<id>/badges_export`, permission `event.manage`). Since v1.138.0 there is a single bulk export; the logic lives in `app/services/badge_export_service.py` (`parse_export_options`, `select_badges`, `write_badges_zip`, `write_single_badge_zip`).

### Scope

Only badges of users holding a paid ticket for the event are included (`_badge_print_user_ids`, built on `_badge_ticket_orders`, which returns the user/order pairs and also feeds the blank badge reminders); extra fursuit badges that are not paid yet are left out (`unpaid_extra_badge_ids`). The same check applies to the bulk export and to every single-badge export (`badge_in_print_scope`); outside the scope the single-badge routes return 404.

### Export bar choices

| Field | Values | Notes |
|---|---|---|
| Filter (`filter_type`) | Everything (`all`), All tiers (`personal`), Single tier (`tier_<ticket id>`), Fursuits only (`fursuit`) | Tiers only take personal badges, never fursuits. The tier select appears only with Single tier |
| Print status (`print_state`) | To print (`to_print`, default), Already printed (`printed`), All (`all`) | Only exporting the badges still to print marks them printed (`is_printed`, `printed_at`) |
| Content (`content`) | Data + badges (`data_and_badges`), Data only (CSV + files) (`data_only`), Badges only (`badges_only`) | Chosen on every export |
| Separate elements (`separate_elements`) | checkbox | With badges it adds each badge's elements; with Data only it is disabled and ignored |

Invalid values fall back to the defaults (`all`, `to_print`, `data_and_badges`, no elements). The last choice is kept in the browser (`localStorage`, key `wo.badgeExport.prefs`). With badges ticked in the queue the form sends `badge_ids`: only those are exported and the filter is ignored; the print status still decides whether they move to the history. A selection with no valid ids returns 400 and never exports the whole queue.

### Start and print status

`POST /admin/events/<id>/badges_export/run` (`admin.export_badges`, CSRF) enqueues the RQ job `export_badges_job` on the `low` queue and answers fetch requests with `{job_id, status_url}`. If no badge matches it returns 400 (or a flash) and enqueues nothing. Progress and download go through `/admin/jobs/<id>/status` and `/admin/jobs/<id>/download`, which check the permission and that the job belongs to whoever started it.

With "To print" the job marks as printed the badges with at least one file in the ZIP, under a row lock and re-checking `is_printed`: a badge marked meanwhile by another export keeps its date. With "Already printed" and "All" the status does not change.

ZIP name: `Badge_<filter>_<content>_<event>_<YYYYMMDD>.zip`, with `selezione` in place of the filter when badges are ticked.

### Folders and file names

At the top level, one folder per tier (ticket name; duplicates and reserved names get `_1`, `_2`... through `_TierFolderAllocator`) and `fursuit/`. In each folder:

| Content | Files |
|---|---|
| Data | `Badge_<folder>.csv`, QR `qrcode_<membership number>.png`, photos with their upload name (`_1`, `_2`... when two different photos share a name), `background_<folder>.png` with the template's fixed elements already drawn (one file per template; a second template in the same folder gives `background_<folder>_2.png`). Without a layout there is the raw file `background_<template id>.<ext>` |
| Badges | `badge_<membership number>.png` for personal badges, `badge_fursuit_<badge id>.png` for fursuits and for personal badges without a membership number. Two personal badges of the same user in the same folder: the second gets `_<badge id>`. If the template has no layout, photos and QR codes go to `foto/` and `qrcode/` at the top level |
| Separate elements | `<folder>/elementi/<name>/element_*` (SVG texts, PNG images) and `background.png` if the template has a background |

Up to v1.137 the static background was called `badge_<folder>.png` and could clash with the composed badge `badge_<name>.png`. Anyone opening the file by name must use the new name; mail-merge templates that read the CSV `background` column need no change.

### CSV

One per folder, `;` separator, UTF-8 with BOM (`utf-8-sig`), header `BADGE_CSV_HEADER`: `id_member`, `field_1`…`field_4`, `picture`, `background`, `qrcode`, `qrcode_url`. `picture`, `background` and `qrcode` hold the names of files in the same folder and stay empty when the file is missing (a fursuit, for example, has no QR).

### Single badge

Content and Separate elements also apply to a single badge:

- Badge › Print row, Print button (`POST /admin/events/<id>/badges_export/<badge_id>/zip`): uses the Export bar choices. A queued badge moves to the history; reprinting a badge that was already printed keeps its date;
- Badge service: Content select and Separate elements checkbox in the form (see [`README-BADGE-SERVICE_EN.md`](README-BADGE-SERVICE_EN.md));
- the user's Badges tab in admin, Download button (`POST /admin/users/<id>/badges/<badge_id>/export`, `admin.user_detail_badge_export`): a menu with content and elements; it does not change the print status. Outside the scope the button is disabled; without `event.manage` it is not shown. The page checks the scope with one query per event (`badge_ids_in_print_scope`).

Single-badge ZIP: `{username}_{user id}_Badge_{event}.zip` with `badge_<name>.png`, `elementi/<name>/` and `data/` (CSV, QR, photo, `background_<template id>.png`). The single PDF/TIFF/PNG/SVG file (`/admin/event-badges/<id>/export`) applies the same scope.

### Permissions and audit log

| Action | Permission | Log |
|---|---|---|
| Bulk export | `event.manage` | `badge.export` (filter, status, content, separate elements, selected badges, number of badges, badges marked, file name); the route is in `_AUDIT_SKIP` and the job writes the row |
| Row Print button | `event.manage` | automatic row from the audit hook (POST) |
| Single PDF/TIFF/PNG/SVG file | `event.manage` | no row (GET) |
| Download from the user tab | `event.manage` | `badge.export.single` (badge, event, content, separate elements, file name) |
| Badge service | `badge.service` | `badge.service.export`, with `content` and `separate_elements` |

## Preview on public pages

- Full-screen dialog shared by `tickets/badges.html` and `events/checkout_badges.html`: partial `events/_badge_full_modal.html`.
- Caption: badge size computed from the image (rendered at the preview DPI: `px / DPI × 25.4` mm), preview and print DPI from `badge_renderer.badge_dpi_values(event)` (`Event.badge_preview_dpi` / `badge_export_dpi` override, otherwise `BADGE_PREVIEW_DPI` / `BADGE_EXPORT_DPI`). Test: `test_badge_preview_modal_dpi.py`.

## Tests

- `test/test_badge_fursuit_icon_model.py`
- `test/test_badge_fursuit_icon_render.py`
- `test/test_badge_fursuit_icon_config.py`
- `test/test_badge_template_editor_fursuit_icon.py`
- `test/test_svg_safety.py`
- `test/test_badge_export_unified.py`, `test/test_badge_export_routes.py`, `test/test_badge_export_single.py` (export)

```bash
docker exec connet_web pytest -q test/test_badge_fursuit_icon_model.py test/test_badge_fursuit_icon_render.py test/test_badge_fursuit_icon_config.py test/test_badge_template_editor_fursuit_icon.py
docker exec connet_web pytest -q test/test_badge_export_unified.py test/test_badge_export_routes.py test/test_badge_export_single.py
```

## Blank badge reminders

Since v1.139.0 the super cron (Task 14, `app/services/badge_reminder_service.py`) reminds people to fill in their badge when it would otherwise be printed blank.

Recipients, per event:
- active (`is_active`) future event (`start_date` after now) with a personal badge template (`badge_template_personal_id`) and badges not locked yet (`badge_lock_date` empty or in the future);
- user in the print scope (`_badge_ticket_orders`: paid ticket for the event, or a paid parent order with a ticket for an order of the event);
- no personal badge, or a personal badge with `field_1..field_4` all empty (whitespace counts as empty). The fursuit badge does not count.

If the profile is public (`show_in_public_list`) and has a name or avatar, with empty fields the print uses those details (`_field_data_for`, `badge_photo_candidates`). The reminder still goes out, with a different text: it says the badge will carry the public profile details (name and photo) and gives two links, to the Badge page to personalise it and to the public profile (`user.public_profile`). Everyone else gets the "your badge is still blank" text.

Reminder types (`BadgeReminderLog.kind`):

| Type | When it is sent |
|---|---|
| `after_purchase` | between 24 and 72 hours after payment of the first order with a ticket (oldest receipt), or after the last completed transfer that gave the user the ticket, if more recent. Without a receipt it is not sent: `Order.updated_at` changes on every order edit. The 48-hour margin covers a stopped cron; older purchases do not get it, not even on the first run after the deploy. |
| `month_before` | in the last 30 days before the start, if the `after_purchase` window (payment + 72 hours) closes before the 30-day point, or if there is no payment date. People who buy inside the 30 days, or just before, only get `after_purchase`: the two reminders never go out in the same run. |

Duplicate guard: table `badge_reminder_logs` (migration `f3a9c1d7b2e5`), unique constraint on `user_id`, `event_id`, `kind`. The row is written before the send: if another run has already written it, the constraint stops the second send. `notify_user` handles email and Telegram errors itself, so each reminder goes out at most once. Only an error before the send rolls the row back, and the reminder goes out on the next run if still due. Per-user errors end up in the cron non-blocking warnings (`send_staff_alert` at the end of the run), and the other users still get their reminder.

Sent with `notify_user`, `notif_type` `badge_empty_reminder` (in-app, email `email/badge_empty_reminder.html`, Telegram according to preferences), in the recipient's language (`user_language`). `notify_user` reads preferences without `get_profile()`, so it never creates draft profiles for users without one. The link opens the Badge page of the order (`portal_tickets.ticket_badges`, slug and prefix in the recipient's language).

Tests: `test/test_badge_reminders.py`.

## Badge service

On-demand badges for staff (reprint or additional badge) without DB writes: see [`README-BADGE-SERVICE_EN.md`](README-BADGE-SERVICE_EN.md).
