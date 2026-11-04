# Badge service

Staff page `/admin/badge-service` to compose and download a badge on request (reprint of a lost badge or additional badge) for a portal user. It writes nothing to the DB: no `EventBadge`, order or profile change.

## Who can use it

- Permission `badge.service` ("Eventi - Servizio badge"), defined in `init-setup.py:PERMISSIONS`.
- Roles: Direttivo, Segreteria, Cassa, Check-in; Admin through `admin.all`.
- "Servizio badge" entry in the Events menu. Every route has `@permission_required('badge.service')`.
- On deploy re-run `init-setup.py` (the seeder adds missing permissions to existing roles too).

## Page flow

1. User search (username, email, membership number, first/last name; minimum 2 characters, at most 10 results). GDPR-anonymized users (`deleted_user_*`) are not listed.
2. Event choice (default: first event not yet ended, otherwise the last one): it decides export DPI, fursuit icon, event name and tiers.
3. Fields prefilled from the profile/public profile: `field_1..field_4`, photo, type (personal/fursuit), fursuit icon, tier. All editable except membership number and QR.
4. Optional: "Reload" an existing badge of the user (same template, texts, photo, type, tier). The original is not modified.
5. Template: every active `BadgeTemplate` with a layout.
6. JPEG preview refreshed on each change (`POST /admin/badge-service/preview`, `Cache-Control: no-store`).
7. ZIP content (v1.138.0): Content select (Data + badges, Data only (CSV + files), Badges only) and Separate elements checkbox above Save, the same as the Export bar of Badge › Print (macro `admin/_badge_export_content.html`). Default: Data + badges with Separate elements ticked, which is the ZIP of earlier versions. With Data only the checkbox is disabled. Changing these choices does not refresh the preview.
8. Save (`POST /admin/badge-service/export`): downloads the ZIP via fetch. The button stays disabled with a spinner until the response arrives, to prevent double exports; an error is shown below the button (JSON 400 for XHR requests). Delete (`POST /admin/badge-service/clear`): empties the operator's temporary folder.

Other routes: `GET /users?q=`, `GET /user/<id>?event_id=`, `POST /photo`.

Photo sources (`photo` field): `badge:<id>` (a badge of the user, falling back to the public profile photo if the file is missing), `profile` (only if the profile is in the public list), `temp:<name>` (temporary file uploaded by the operator), empty for no photo.

## ZIP contents

Name: `ServizioBadge_<event>_<badge>_<YYYYMMDD-HHMM>.zip`. It is built by `write_single_badge_zip` (`badge_export_service.py`), the same function as the single badge of Badge › Print, with the template chosen in the form: same formats, DPI and names.

- `badge_<name>.png`: composed badge (Data + badges, Badges only).
- `elementi/<name>/element_*`: images of the single elements, with Separate elements ticked. Up to v1.137 they were `elementi/<name>_element_*`.
- `data/`: `Badge_<name>.csv`, QR, static background `background_<template id>.png`, photo (Data + badges, Data only).
- If the template has no layout and the content includes badges: `nessun_layout.txt` instead of the composed badge.

A request without the `content` field (a page left open since before the deploy, direct calls) gets the default ZIP.

The ZIP is built inside the request and returned to the browser: no copy stays on the server.

## Temporary files and cleanup

- Per-operator folder: `storage_path('private_storage', 'badge_service_tmp', <operator id>)`, never under `static/`.
- Uploads (click, drag, Ctrl+V): raster images only, SVG not accepted (PIL rejects them); re-encoded as JPEG (600x800 thumbnail, quality 85), generated name (32 hex digits + `.jpg`).
- An operator cannot see or delete another operator's files.
- Delete button: empties one's own folder.
- Super cron, Task 12: `cleanup_stale_temp()` removes files older than 24 hours (`TEMP_MAX_AGE_SECONDS = 86400`) and empty folders; errors go to `minor_errors`.

## Activity log

- `badge.service.export`: operator, user, template, event, type, photo, `source_badge_id` if reloaded, content (`content`) and separate elements (`separate_elements`). No row for failed exports.
- `badge.service.clear`: folder emptied.
- Preview and photo upload are excluded from the log (`_AUDIT_SKIP`).

## Limits

- User without a profile (`UserProfile` with `is_latest=True`), since v1.139.0: blank badge, meaning empty fields, no photo, no membership number and no QR. Preview and export work. Before v1.139.0 the user was refused. The service does not create draft profiles: render and export read the profile with `badge_svg_service._latest_profile`, which does not call `User.get_profile()`.
- Membership number and QR depend only on `id_member`, assigned when the member is admitted (v1.125.0): an approved member who has not paid the fee still has both.
- GDPR-anonymized users are excluded from search and data.
- Without a membership number (`id_member`) the badge has no QR; the fursuit badge never has a QR.
- If the ZIP render fails, a flash message is shown and the user returns to the page.

## Files involved

- `connet-suite/app/blueprints/admin/badge_service.py`
- `connet-suite/app/services/badge_service_desk.py`
- `connet-suite/app/templates/admin/badge_service.html`
- `connet-suite/app/static/js/admin-badge-service.js`
- `connet-suite/app/services/badge_export_service.py` (`write_single_badge_zip`, `parse_export_options`), `badge_svg_service.py` (hooks `_photo_override_path`, `_fursuit_icon_override`)
- `connet-suite/app/templates/admin/_badge_export_content.html` (Content select and Separate elements checkbox)
- `connet-suite/app/cron.py` (Task 12), `connet-suite/init-setup.py`

## Tests

- `test/test_badge_service_render_hooks.py`
- `test/test_badge_service_desk.py`
- `test/test_badge_service_routes.py`
- `test/test_badge_export_single.py` (ZIP content)

```bash
docker exec connet_web pytest -q test/test_badge_service_render_hooks.py test/test_badge_service_desk.py test/test_badge_service_routes.py
```
