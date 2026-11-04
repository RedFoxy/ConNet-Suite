# Members Registry (Libro Soci)

Complete historical list of members required by the Statute (Art. 14): a register of associates with computed membership status, continuous seniority, search/filters, a per-member chronological detail view, and PDF/Excel export with mandatory audit logging.

## Table of contents

- [Purpose](#purpose)
- [Routes](#routes)
- [Computed member status](#computed-member-status)
- [Seniority (`since`)](#seniority-since)
- [Per-member timeline](#per-member-timeline)
- [Audit](#audit)
- [Permissions](#permissions)
- [Export](#export)
- [Known limitations](#known-limitations)

## Purpose

Art. 14 of the Statute requires keeping a register of associates, viewable by the association's governing bodies. The module gives admin/staff a single, always up-to-date list of all users who have been `approved` at least once (full history, including members who are no longer active), with the current membership status, filters by status/role/name and an event history (admission, renewals, resignation/expulsion, readmission) for each member.

No new table: everything is computed at runtime from the existing `User`/`UserProfile`/`Order` models (`app/services/members_registry_service.py`).

## Routes

All under `admin_bp`, prefix `/admin`:

| Route | Method | Purpose |
|---|---|---|
| `/admin/libro-soci` | GET | Member list with filters (`status`, `role`, `search` query params) |
| `/admin/libro-soci/<user_id>` | GET | Single member detail/timeline |
| `/admin/libro-soci/export` | POST | PDF or Excel export of the filtered list (`formato=pdf|xlsx`, `motivo` mandatory) |

Blueprint file: `app/blueprints/admin/members_registry.py`. Templates: `app/templates/admin/members_registry.html` (list), `members_registry_detail.html` (timeline), `members_registry_pdf.html` (PDF export layout).

## Computed member status

`compute_member_status(profile)` (`app/services/members_registry_service.py`) does not read the raw `UserProfile.status` field directly: an `approved` profile stays that way forever in the database even if the membership fee has been expired for years (the system has no automatic status-rewriting decay job). The module therefore distinguishes 4 computed statuses:

| Status | Condition |
|---|---|
| `attivo` (Active) | `status='approved'` and a fee (`membership_periods`) covers today (v1.101.0; for profiles without periods `calculate_membership_expiry(membership_paid)` >= today) |
| `quota_scaduta` (Fee expired) | `status='approved'` but the membership fee has expired, or no `membership_paid` recorded |
| `dimesso` (Resigned) | `status='resigned'` |
| `espulso` (Expelled) | `status='expelled'` |

For `dimesso`/`espulso`, the exit date shown is `profile.created_at.date()` of the `UserProfile` row that recorded the resignation/expulsion (the version that caused the transition, not the current date).

The distinction between raw and computed status is the same one used by `eligible_voters()` and described in `README-ASSEMBLEE.md`, together with the reasons why `membership_paid` alone is not a reliable membership indicator and why `SettingsService.calculate_membership_expiry` is reused. The Members Registry calls that logic without duplicating it.

## Seniority (`since`)

Each row's `since` field (`registry_entries`) is `continuous_membership_since(user)`, the same function from `app/services/assembly_service.py` used to compute assembly voting eligibility: it reconstructs uninterrupted seniority from the paid membership-fee `Order` history, reset by automatic decay or by expulsion/resignation followed by readmission. The function is reused as is; the full logic is in `README-ASSEMBLEE.md` ("Elettorato" section).

## Per-member timeline

`member_timeline(user_id)` produces a readable sequence of events for the detail view, reusing the same `UserProfile` snapshots and `Order` history as `continuous_membership_since`, presented as events rather than a field-by-field diff:

- `ammissione` (admission): first `UserProfile` with `status='approved'`;
- `rinnovo` (renewal): every membership-fee payment after the first one (the first payment is part of admission, not a separate renewal);
- `dimesso` / `espulso` (resigned / expelled): transition to `status` `resigned`/`expelled`, with the reason (`admin_rejection_reason`) when present;
- `riammissione` (readmission): a new `status='approved'` that chronologically follows a `dimesso`/`espulso` event.

The view is descriptive only: biographical/registration data errors (name, fiscal data, etc.) are corrected from the existing field-by-field history in `admin/users.py` (`user_detail_history`), which this module does not touch.

## Audit

Two distinct log entries, both via `log_system_action` (`app/services/__init__.py`), no new table:

- List view (`members_registry.view`): logged silently, once per browser session (`session['members_registry_logged']`), to avoid an audit row on every refresh/pagination/filter change within the same working session. Records the filters applied on first access.
- Export (`members_registry.export`): logged on every single export request, without the "once per session" limit of the list view, because an export takes data out of the system and must be tracked individually. If the `motivo` (reason) field is empty the route rejects the export with a `warning` flash: the reason is **mandatory** and is stored in the log together with the chosen format and applied filters.

## Permissions

Dedicated `members_registry.view` permission (`@permission_required('members_registry.view')` on all three routes), introduced 2026-09-21 to replace the initial reuse of `user.manage`/`user.data.view`. This is an explicit maintainer choice: `user.data.view` is shared by too many operational roles (Cassa, Check-in, First Aid, Security, HR Coordination), which only hold it to read a single member's profile with a GDPR reason (e.g. at the QR scanner), not to browse the entire members registry; reusing it would have opened the Members Registry to staff who must not access it. The permission is assigned by default to `Direttivo` and `Segreteria` (Admin sees it anyway via `admin.all`). The other roles that hold `user.data.view` (Cassa, Check-in, First Aid, Security, HR Coordination) do not get it: if needed, it must be granted explicitly from Admin > Users > Roles.

The generic GDPR gate in `admin/__init__.py::restrict_admin_access` (`_DATA_ACCESS_ENDPOINTS`) treats `members_registry_detail` differently from the other private-data endpoints: whoever has `members_registry.view` sees the detail page freely (logged silently, once per session per member, same as `user.manage`), never with the reason prompt meant for `user.data.view`. Whoever has only `user.data.view` (without `members_registry.view`/`user.manage`/`admin.all`) has no access to the Members Registry, not even with a reason: the route rejects them outright.

## Export

- PDF: `HTML(string=...).write_pdf()` (WeasyPrint, the library already used for receipts/minutes/badges; no new dependency). Dedicated template `members_registry_pdf.html`, simple tabular layout (member number, name, member since, status, exit date).
- Excel: `build_members_registry_excel(entries)` (`app/excel_service.py`, openpyxl, already a dependency). Same columns as the PDF.

Both formats export the filtered list with the same parameters (`status`/`role`/`search`) submitted from the list page form, not the entire registry.

## Known limitations

- The system has no real automatic decay: the `attivo`/`quota_scaduta` status is recomputed on every request and never stored. A member with an expired fee stays `approved` in the database forever; the actual Members Registry status exists only as a computed view.
- The timeline is read-only: `member_timeline` allows no corrections; for historical biographical data errors, use `admin/users.py` instead.
- Export is still synchronous: `registry_entries` is no longer N+1 (see below), but the PDF/Excel is generated inside the HTTP request, not on the RQ `low` queue. To be moved to `enqueue_bulk_job` (same pattern as the PDF export in `admin/runts.py`) if the registry grows large enough to make export slow.

### Query optimization and pagination (2026-09-21)

`registry_entries` (`app/services/members_registry_service.py`) was O(n) in the number of members: a separate query for participation roles and one for order history (seniority) per profile inside the loop. Changes:

- `profiles` now loaded with `joinedload(UserProfile.user)` + `joinedload(UserProfile.participation_roles)`: no more one query per profile to read `user`/roles.
- Seniority (`since`) is now computed in bulk via `bulk_continuous_membership_since(user_ids)` (`app/services/assembly_service.py`), instead of calling `continuous_membership_since(user)` once per member inside the loop.
- The pure calculation logic (no queries) was extracted into `_continuous_membership_since_core(payment_dates, exit_cutoff, fallback)`, shared by the single (`continuous_membership_since`) and bulk versions: same behavior, one implementation.
- The paid membership-order history shared between `continuous_membership_since`/`bulk_continuous_membership_since` and `member_timeline` is now a single function (`paid_membership_orders(user_id)` / `_paid_membership_orders_bulk(user_ids)`), no longer duplicated across the two files.

Result: few queries in total, regardless of member count (no longer O(n)).

Pagination of the list view (`/admin/libro-soci`, `page` query param, 50 rows per page, as in `admin/audit.py`): applied in memory over the already-filtered list, because `registry_entries` returns dicts computed from status/name rather than a SQLAlchemy `Query`, and a direct `.paginate()` would require duplicating that logic in the WHERE clause. PDF/Excel export is not paginated: it always covers the full filtered list, because it is meant to extract all the data and not just the visible page.
