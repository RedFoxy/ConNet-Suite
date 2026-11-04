# ConNet Suite database structure

*[Leggi in italiano](README-DATABASE.md)*

The database is managed by **Flask-SQLAlchemy** with **Alembic** for migrations. The reference DBMS is **MySQL/MariaDB** in production. To apply migrations always use `python upgrade-db.py` (never `flask db upgrade` directly).

### Timezone convention for datetime fields

Every naive `datetime` (no `tzinfo`) stored in the DB represents UTC. Display converts to the target timezone (default `Europe/Rome`, overridable by `AppSetting APP_TIMEZONE` and the user's own preference) via the `datetime_format` Jinja filter (`app/__init__.py`). **Careful**: the `date_format` filter (same file, for date-only fields) does not apply this timezone conversion: it formats the naive value as-is. For fields where the timezone matters (e.g. `Event.start_date`/`end_date`, which carry a real time-of-day), convert the value explicitly before passing it to `date_format`, or use the new `to_local_dt` filter instead, which converts without formatting and is also handy for `.date()`/`.year`/`.month` comparisons in templates before picking a format.

For this reason every write path that receives a value from a staff-facing `<input type="datetime-local">` (which the browser shows and returns as local time, with no timezone info) must convert it to naive-UTC **before** assigning it to a model field, using `app/utils/timezone.py::local_naive_to_utc_naive`. The reverse conversion (`utc_naive_to_local_naive`, also exposed as the `datetime_local_input` Jinja filter) is used to correctly prefill the same kind of input when reopening an edit form, or to convert a value before formatting it in a plain-Python (non-Jinja) context, e.g. PEC text/subject generation.

Up to v1.20.7 some write paths (event create/edit, event schedule, member assemblies) skipped this conversion and stored the local time as-is. v1.20.8 fixed this both in code and with a one-off data migration (`migrations/versions/0933cf48108a_*.py`) that converted the historical `events`/`event_schedule_entries`/`assemblies` rows from naive-local to naive-UTC. The same release fixed every read path that bypassed `datetime_format`/`date_format` with a direct `.strftime()` call on the same fields (ticket PDF, public event pages, assembly convocation text/PEC subject, Telegram bot, `llms.txt`, event pickers in admin broadcast tools). A later pass (Part 4, same v1.20.8) fixed the remaining direct `| date_format` occurrences on `Event.start_date`/`end_date` (ticket confirmation email, tickets list, order detail, transfer receipt), the check-in/check-out input prefill on manual event-room creation, the membership-validity logic on ticket transfer (`ticket_transfer_service.py`, not just display), and the schema.org/Event JSON-LD markup (new `utc_naive_to_aware_local` helper, ISO 8601 with an explicit offset). See `CHANGELOG.md`.

v1.20.9 regression and v1.20.11 completion: the v1.20.9 fix (which made `Event.start_date`/`end_date`/`schedule_visible_from` naive-UTC) introduced a regression. Several places computed a "now" with `SettingsService.get_system_now().replace(tzinfo=None)` (LOCAL) and compared it directly against these now-UTC fields, so they were off by 1-2 hours (CET/CEST) on which events count as "ongoing"/"past". v1.20.11 fixed this with `datetime.utcnow()` everywhere that compares `Event.start_date`/`end_date`/`publication_date` (homepage, events list, past events, `/tickets/`, the global "current ticket order" context processor, active-events list in finance admin, POS event preselection in `order_service.get_events_for_date`), without touching the genuinely-local comparisons left in the same scope (e.g. current year for the dropdown, membership validity). The same release completed the timezone conversion that was explicitly out of scope in v1.20.8/0933cf48108a, for `EventTicket.available_from`/`available_to` and `Event.badge_lock_date`: writes now go through `local_naive_to_utc_naive` (`app/blueprints/admin/events.py`), reads/form prefill use `to_local_dt`, and a historical data migration `migrations/versions/f9d5502997c8_*.py` (same DST-aware pytz pattern as `0933cf48108a`) converts the existing rows.

---

## Table map

```
app_settings
permissions ──────────────────────────────────────────┐
roles ────────────────────────────────────────────┐    │
  └── roles_permissions (M:N) ────────────────────┘────┘
users ───────────────────────────────────────────────┐
  └── users_roles (M:N) ──────────────────── roles  │
  └── user_profiles (versioned, 1:N) ───────────   │
        └── profile_participation_roles (M:N)        │
  └── user_socials (1:N)                             │
  └── user_notes (1:N, author + subject)             │
  └── event_badges (1:N)                             │
  └── badge_scan_logs (1:N, staff + scanned)         │
  └── system_logs (1:N, author)                      │
  └── orders (1:N) ───────────────────────────────┐  │
        └── order_items (1:N)                       │  │
        └── order_rooms (1:1)                       │  │
        └── receipts (1:1)                          │  │
        └── linked_order (self-ref FK)              │  │
        └── cascade_parent (self-ref FK)             │  │
        └── ticket_ownership_transfers (1:N)          │  │
carts ──────────────────────────────────── users   │  │
  └── cart_items (1:N)                              │  │
events ──────────────────────────────────────────  │  │
  └── event_translations (1:N)                      │  │
  └── event_tickets ─────────────────── orders ────┘  │
        └── event_tickets_translations (1:N)            │
        └── ticket_included_gadgets ─────── gadgets      │
  └── event_options                                     │
        └── event_options_translations (1:N)            │
  └── event_room_availability ──── location_rooms       │
  └── event_room_pool_availability ── location_room_pools│
  └── event_room_settings (1:1)                          │
  └── event_rooms (advanced room management) ── orders   │
        └── event_room_occupants (1:N)                   │
        └── room_invitations (1:N)                       │
        └── room_ownership_transfers (1:N)                │
        └── room_cancellation_requests (1:N)              │
        └── room_date_change_requests (1:N)               │
        └── room_type_change_requests (1:N)               │
        └── room_payments (1:N)                           │
  └── room_hotel_transfers (1:N)                          │
  └── event_link_buttons (1:N)                            │
        └── event_link_button_translations (1:N)          │
  └── event_staff_groups (1:N)                            │
        └── event_staff_group_translations (1:N)          │
        └── event_staff_members (1:N)                     │
              └── event_staff_member_translations (1:N)   │
  └── event_schedule_entries (1:N)                        │
        └── event_schedule_entry_translations (1:N)        │
  └── event_schedule_legend_items (1:N)                    │
        └── event_schedule_legend_item_translations (1:N)  │
  └── event_schedule_stages (1:N)                          │
        └── event_schedule_stage_translations (1:N)        │
badge_templates ──────────────────────── events, event_tickets, event_badges
locations                                               │
  └── location_rooms                                    │
        └── location_rooms_translations (1:N)           │
  └── location_room_pools                                │
gadgets (global catalog, decoupled from events)           │
  └── gadget_translations (1:N)                           │
  └── gadget_images (1:N)                                  │
  └── gadget_variants (1:N)                                │
  └── event_shop_gadgets (M:N with events)                  │
  └── ticket_included_gadgets (M:N with event_tickets)       │
  └── order_gadget_distributions (1:N, delivery tracking)│
refund_records / credit_ledger_entries / refund_locks (refunds and residual credit, tied to users/orders)
participation_roles                                     │
  └── participation_roles_translations (1:N)            │
coupons                                                 │
documents                                               │
custom_pages                                            │
  └── custom_pages_translations (1:N)                   │
page_seo_meta (per page_key + lang, editorial override)
page_seo_settings (per page_key, noindex/canonical_override)
volunteer_departments                                   │
  └── volunteer_departments_translations (1:N)           │
  └── volunteer_application_departments (M:N) ── volunteer_applications
volunteer_applications                                   │
  └── volunteer_application_notes (1:N)                   │
  └── volunteer_application_attachments (1:N)              │
dealer_applications                                       │
  └── dealer_application_notes (1:N)                        │
panel_applications                                         │
  └── panel_application_notes (1:N)                          │
page_welcome_translations                                    │
page_faqs                                                     │
  └── page_faq_translations (1:N)                              │
notifications ──────────────────────────────────── users, orders
bot_menu_nodes (self-referential tree, Telegram bot)
infopoint_live_photos ── events, users (Live photos, sending evidence)
  └── infopoint_live_mod_messages (1:N, moderators' Telegram messages)
infopoint_live_settings (1:1 with events) / infopoint_live_acceptances ── users, events
infopoint_devices ── infopoint_displays, users (devices paired with the TVs)
infopoint_pairing_requests ── infopoint_displays, infopoint_devices (pairing requests)
runts_fiscal_years                                             │
  └── runts_fiscal_year_supplements (1:1)                       │
  └── runts_expenses (1:N)                                       │
runts_model_d_lines                                               │
  └── runts_category_mappings (1:N)                                │
  └── runts_income_overrides (1:N) ── order_items                   │
```

---

## Configuration tables

### `app_settings`
Runtime settings the admin can change without restarting the app. Read/written via `SettingsService` with Redis cache (TTL 3600s).

| Column | Type | Notes |
|---------|------|------|
| `key` | PK `String(50)` | Identifier slug (e.g. `STRIPE_SECRET_KEY`) |
| `value` | `Text` | Value serialized as a string |
| `value_type` | `String(20)` | `string`, `int`, `bool`, `float`, `json` |
| `description` | `String(200)` | Human-readable description for the admin panel |
| `is_public` | `Boolean` | If `True` the value is accessible without auth |
| `updated_at` | `DateTime` | Auto-updated on every write |

---

## ACL tables (permissions and roles)

### `permissions`
Atomic system capabilities.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `slug` | `String(64)` unique | E.g. `event.checkin`, `admin.all`, `finance.refund` |
| `name` | `String(128)` | Human-readable name |
| `description` | `String(255)` | |

### `roles`
Sets of permissions assignable to users.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `name` | `String(64)` unique | E.g. `Admin`, `Cassa`, `Check-in` |
| `description` | `String(255)` | |

### `roles_permissions` *(M:N table)*
| Column | Notes |
|---------|------|
| `role_id` | FK → `roles.id` |
| `permission_id` | FK → `permissions.id` |

### `users_roles` *(M:N table)*
| Column | Notes |
|---------|------|
| `user_id` | FK → `users.id` |
| `role_id` | FK → `roles.id` |

> **Note:** the `admin.all` permission is a global bypass: whoever holds it passes any `has_permission()` check.

---

## User tables

### `users`
Login credentials and technical authentication data.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `username` | `String(64)` unique | |
| `email` | `String(120)` unique | |
| `password_hash` | `String(256)` | Werkzeug `generate_password_hash` |
| `is_verified` | `Boolean` | Email verification completed |
| `telegram_chat_id` | `String(50)` unique | Linked Telegram chat ID |
| `telegram_invite_sent` | `Boolean` | Cron: invite already sent |
| `onboarding_reminder_count` | `Integer` | Cron: number of onboarding reminders sent |
| `totp_secret` | `String(32)` | 2FA secret (TOTP) |
| `account_disabled` | `Boolean` | Account disabled by staff (login blocked) |
| `account_disabled_reason` | `Text` nullable | Optional reason for the last deactivation (Actions tab of the user detail); cleared on reactivation. Migration `b8d4f2a6c1e3` (v1.83.0) |
| `account_disabled_at` | `DateTime` nullable | Date of the last deactivation; cleared on reactivation |
| `security_stamp` | `String(36)` | UUID regenerated on every password/email change - invalidates old sessions |
| `last_login` | `DateTime` | |
| `created_at` | `DateTime` | |
| `refund_iban` | `String(34)` nullable | Preferred IBAN for outgoing refunds |
| `refund_iban_holder` | `String(120)` nullable | Account holder, if different from the member |
| `refund_method` | `String(10)` nullable | `iban` / `paypal` - refund preference saved by the user |
| `refund_paypal_email` | `String(120)` nullable | Preferred PayPal email for outgoing refunds |
| `live_photo_blocked` | `Boolean` | Sending Live photos to the infopoints blocked (all events). Migration `b4e8f2a6d1c3` (v1.128.0) |
| `live_photo_blocked_reason` | `Text` nullable | Optional block reason (never shown to the user); cleared on unblock |
| `live_photo_blocked_at` | `DateTime` nullable | Block date |
| `live_photo_blocked_by_id` | FK → `users.id` nullable, `ON DELETE SET NULL` | Moderator who blocked (`fk_users_live_photo_blocked_by`) |

### `user_profiles`
Member's personal record. **Versioned**: every change requiring approval creates a new row; only the one with `is_latest=True` is current. Historical versions remain for audit.

A change submitted by an already admitted member creates a `pending` version that becomes current. Until staff decide, the status of the last decided version (`approved`, `expelled`, `resigned`) applies, the same one that rejecting the change makes current again: `UserProfile.effective_status`, with `is_approved` (admitted member) and `is_public` (admitted member, `show_in_public_list` and `public_name`). Queries use `UserProfile.approved_clause()`. Member-side checks (payment, cart, restricted events, assemblies, communications, public profile, bot, rooms, Infopoint) use these rules, never `status == 'approved'`. The admin panel still shows the real status of the current version.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `is_latest` | `Boolean` | `True` only on the current version |
| `status` | `String(20)` | `draft`, `pending_approval`, `approved`, `rejected`, `expelled` |
| `version_reason` | `String(255)` | Reason for the revision |
| `admin_delibera` | `String(255)` | Board resolution number |
| `admin_rejection_reason` | `Text` | Rejection reason |
| `admin_decision_at` | `DateTime` | Date of admin decision |
| `updated_by_id` | FK → `users.id` | Staff who edited the profile |
| `id_member` | `String(8)` index | **Public** - 8 random numeric digits, printed on badge and QR. Not a credential. Assigned (with `card_token`, via `generate_identifiers()`, only when missing) on admission as a member in `admin/users.py` and on manual admin creation; null for profiles never admitted (since v1.125.0, previously already at registration) |
| `card_token` | `String(16)` index | **Secret** - 16 alphanumeric characters, used to authenticate sensitive operations |
| `membership_paid` | `Date` | Value derived from membership periods (`membership_periods`): start of the fee covering today, otherwise of the latest already started; updated only by `sync_profile_membership` (v1.101.0) |
| `first_name`, `last_name` | `String(64)` | |
| `birth_date` | `Date` | |
| `gender` | `String(20)` | |
| `birth_country`, `birth_province`, `birth_city` | `String` | |
| `fiscal_code` | `String(50)` | Required for residents/those born in Italy |
| `address`, `address_zipcode`, `address_province`, `address_city`, `address_country` | `String` | Residence |
| `phone_number`, `phone_country_code` | `String` | |
| `telegram_handle` | `String(64)` | Telegram username (without @) |
| `allergies` | `Text` | |
| `special_support` | `Boolean` | Requires special support at the event |
| `terms_accepted`, `privacy_policy_accepted`, `media_release_accepted`, `membership_fee_acknowledged`, `data_accuracy_confirmed` | `Boolean` + `DateTime` | Consents with acceptance timestamp (`*_accepted_at` / `*_confirmed_at`) |
| `guardian_first_name`, `guardian_last_name` | `String(64)` | Guardian for minors |
| `preferences_language` | `String(5)` | `it` / `en` - overrides system language |
| `preferences_timezone` | `String(50)` | Overrides system timezone |
| `preferences_date_format` | `String(20)` | Overrides system date format |
| `show_in_public_list` | `Boolean` | Visible in the public member list |
| `receive_marketing` | `Boolean` | Consent for promotional communications |
| `public_name`, `public_bio`, `public_avatar`, `public_fursuit` | `String`/`Text` | Public profile data |
| `public_country`, `show_public_country` | `String(2)`/`Boolean` | Public profile country (ISO 3166-1 alpha-2) and whether to show it on the public profile and in "Who's attending" (v1.115.0, copied by `clone_for_update`, cleared by GDPR anonymization) |

### `profile_participation_roles` *(M:N table)*
| Column | Notes |
|---------|------|
| `profile_id` | FK → `user_profiles.id` |
| `participation_role_id` | FK → `participation_roles.id` |

### `participation_roles`
Event participation roles (fursuiter, artist, vendor, etc.). Unlike ACL roles, they describe *how* the user participates, not what they can do in the system.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `slug` | `String(64)` unique | |
| `icon` | `String(64)` | Bootstrap Icons class |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |

### `participation_roles_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `role_id` | FK → `participation_roles.id` | |
| `lang` | `String(5)` | `it`, `en` |
| `name` | `String(128)` | |
*(unique on `role_id` + `lang`)*

### `user_socials`
Links to the user's social profiles (Instagram, Twitter, etc.).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `platform` | `String(32)` | E.g. `instagram`, `twitter` |
| `handle` | `String(128)` | |
| `is_visible` | `Boolean` | Visible on the public profile |

### `user_notes`
Operational and disciplinary notes on users. Immutable chronological stack (append and edit only, never a soft delete).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | Note subject |
| `author_id` | FK → `users.id` | Staff who wrote the note |
| `note_type` | `String(20)` | `admin` (managers only) or `staff` (visible to check-in and security) |
| `content` | `Text` | |
| `is_edited` | `Boolean` | Audit flag for after-the-fact edits |
| `created_at`, `updated_at` | `DateTime` | |

---

## GDPR tables

### `gdpr_erasure_requests`
Permanent record of GDPR anonymization (right to erasure) requests executed on a user. See `README-GDPR_EN.md` for the full logic.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | Indexed (`ix_gdpr_erasure_requests_user_id`) |
| `original_username` | `String(64)` | Username before anonymization, frozen for audit |
| `original_email` | `String(120)` | Email before anonymization, frozen for audit |
| `original_id_member` | `String(8)`, nullable | Profile's `id_member` at the time of anonymization (column added later: `NULL` on rows created before it was introduced) |
| `request_date` | `DateTime` | Date of the original request (may precede `executed_at`) |
| `request_channel` | `String(255)` | Channel through which the request arrived (email, ticket, etc.) |
| `request_reason` | `Text`, nullable | Free-text reason |
| `requested_logged_by_id` | FK → `users.id` | Staff who logged the request |
| `executed_by_id` | FK → `users.id` | Staff who executed the anonymization |
| `executed_at` | `DateTime` | |
| `guard_rail_snapshot` | `Text`, nullable | JSON with the outcome of the checks at execution time |
| `archive_path` | `String(255)`, nullable | Filename only (not an absolute path) of the private archive with the data exported before anonymization, outside `/static` |

**Note**: `user_id` has no `ondelete='CASCADE'` nor any other cascade: the row is meant to remain even if the management of the linked `User` changes in the future. It is the only place where the original username/email/member ID survive after an anonymization, visible only with `admin.all`.

### `gdpr_erasure_attachments`
Attachments supporting an anonymization request (written user request, board resolution).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `gdpr_erasure_request_id` | FK → `gdpr_erasure_requests.id` | No `ondelete='CASCADE'` (deliberately removed: an automatic cascade would leave orphaned physical files on disk) |
| `uploaded_by_id` | FK → `users.id` | |
| `original_filename` | `String(255)` | |
| `stored_filename` | `String(255)` | Filename on disk, with a timestamp prefix + anti-collision suffix |
| `mime_type` | `String(100)`, nullable | |
| `file_size` | `Integer`, nullable | |
| `created_at` | `DateTime` | |

---

## Log and security tables

### `badge_scan_logs`
Log of badge QR scans by staff (e.g. for identity verification or check-in). See code for detailed usage.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `staff_user_id` | FK → `users.id` | Who performed the scan |
| `scanned_user_id` | FK → `users.id` | User scanned |
| `id_member` | `String(20)` | Snapshot of the `id_member` at scan time |
| `scanned_at` | `DateTime` | |
| `ip_address` | `String(45)` | |

### `system_logs`
Generic log of admin/staff actions on the system, with a polymorphic reference to a target entity.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `staff_id` | FK → `users.id` nullable | Author of the action |
| `action` | `String(64)` | Action slug |
| `target_type` | `String(32)` | Type of the involved entity (non-FK reference, the type varies) |
| `target_id` | `Integer` | ID of the involved entity |
| `target_label` | `String(255)` | Readable snapshot label |
| `details` | `Text` | |
| `ip_address` | `String(45)` | |
| `created_at` | `DateTime` | |

---

## Location and room tables

### `locations`
Venues where events take place.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `name` | `String(128)` | |
| `address`, `city`, `province`, `zipcode`, `country` | `String` | |
| `website`, `phone`, `email`, `booking_email` | `String` | |
| `map_query` | `String(255)` | Google Maps query (overrides address if present) |
| `tourist_tax_per_person_per_night` | `Float` nullable | Tourist tax, used in room calculations/summaries |
| `page_active` | `Boolean` default False | Public location page active (v1.103.0, README-LOCATION_EN.md) |
| `slug` | `String(140)` unique | Public page slug, from `slugify(name)` with `-2`/`-3` for duplicates |

Related tables (v1.103.0): `location_translations` (`location_id`, `lang`, `content`: presentation text per language, unique per location+language), `location_page_sections` (`location_id`, `kind` `presentation`/`content_row`, `ref_id`, `display_order`), `home_content_rows.location_id` (NULL = home row). All cascade with the location.

Event pages built from blocks (v1.104.0, README-EVENT-PAGES_EN.md): `home_content_rows.scope` (`home`/`location`/`event_global`/`event`), `home_content_rows.event_id`, `home_content_rows.name` (internal name); table `event_page_sections` (`page`, `event_id` NULL = global layout, `kind`, `ref_id`, `display_order`, `is_visible`).

### `location_room_pools`
Pool of shared allotment across multiple room types of the same location (e.g. physically interchangeable rooms managed as a single stock).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `location_id` | FK → `locations.id` | |
| `name` | `String(128)` | |

### `location_rooms`
Room types available at the venue.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `location_id` | FK → `locations.id` | |
| `price_per_night` | `Float` | |
| `max_guests` | `Integer` | |
| `display_order` | `Integer` | |
| `pool_id` | FK → `location_room_pools.id` nullable | If set, the room shares the pool's allotment instead of its own stock |

### `location_rooms_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `room_id` | FK → `location_rooms.id` | |
| `lang` | `String(5)` | |
| `name` | `String(128)` | |
| `description` | `Text` | |
*(unique on `room_id` + `lang`)*

---

## Event tables

### `badge_templates`
Visual template assignable to badges (personal, fursuit, extra fursuit) for an event or a specific ticket.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `name` | `String(100)` | |
| `description` | `Text` | |
| `is_active` | `Boolean` | |
| `user_selectable` | `Boolean` | Whether the user can pick this template when the event allows it |
| `layout_json` | `Text` | Serialized layout of the badge's graphic elements |
| `background_image`, `overlay_image` | `String(256)` | Template image files |
| `created_at` | `DateTime` | |

### `events`

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `cover_image` | `String(128)` | Filename in `static/uploads/events/<id>/` (`cover_<timestamp>_<name>`; since v1.134.0 a new cover goes through `save_product_image`: long side max 1920 px, EXIF applied then stripped, `.webp` variant) |
| `start_date`, `end_date` | `DateTime` | |
| `publication_date` | `DateTime` | Public visibility date |
| `is_active` | `Boolean` | Enables sales |
| `is_visible` | `Boolean` | Visible in the catalog |
| `requires_approval` | `Boolean` | Registration requires admin approval |
| `enable_stripe`, `enable_paypal`, `enable_wire` | `Boolean` | Enabled payment methods |
| `room_booking` | `Boolean` | Room booking available |
| `room_booking_default_yes` | `Boolean` | Room pre-selected in the cart |
| `booking_mode` | `String(20)` | `disabled`, `internal`, `external_email`, `external_link` |
| `booking_engine_url` | `String(255)` | External engine URL (if `external_link`) |
| `booking_coupon` | `String(50)` | Hotel coupon code shown to the user |
| `badge_lock_date` | `DateTime` | Date beyond which badges can no longer be edited (default: `start_date`) |
| `badge_template_personal_id` | FK → `badge_templates.id` nullable | Default personal badge template |
| `badge_template_fursuit_id` | FK → `badge_templates.id` nullable | Default fursuit badge template |
| `badge_template_fursuit_extra_id` | FK → `badge_templates.id` nullable | Default "extra" fursuit badge template |
| `badge_extra_cost` | `Float` | Surcharge for extra fursuit badge |
| `badge_user_can_choose_template` | `Boolean` | Whether the user can choose the badge template among available ones |
| `max_participants` | `Integer` | 0 = unlimited |
| `low_availability_threshold` | `Integer` | "Low availability" threshold for UI warnings |
| `location_id` | FK → `locations.id` | |
| `enable_gadgets`, `enable_options` | `Boolean` | |
| `schedule_visibility` | `String(20)` | Event schedule visibility: `hidden` / see code for other values |
| `schedule_visible_from` | `DateTime` nullable | Date from which the schedule becomes visible, if not `hidden` |

### `event_translations`
*(unique on `event_id` + `lang`)*

| Column | Type |
|---------|------|
| `event_id` | FK → `events.id` |
| `lang` | `String(5)` |
| `name` | `String(128)` |
| `description` | `Text` |

### `event_tickets`
Ticket types for the event (General, VIP, Early Access, etc.).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `max_quantity` | `Integer` | 0 = unlimited |
| `low_availability_threshold` | `Integer` | |
| `price` | `Float` | |
| `available_from`, `available_to` | `DateTime` | Sales window |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |
| `badge_template_id` | FK → `badge_templates.id` nullable | Overrides the event's default badge template for this ticket |

### `event_tickets_translations`
*(unique on `ticket_id` + `lang`)*

### `event_options`
Purchasable add-ons (photo package, lounge access, etc.).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `price` | `Float` | |
| `add_by_default` | `Boolean` | Pre-selected in the cart |
| `is_forced` | `Boolean` | Cannot be removed by the user |
| `is_active`, `is_visible` | `Boolean` | |
| `display_order` | `Integer` | |
| `runts_line_id` | FK → `runts_model_d_lines.id` nullable | Income-side classification for RUNTS reporting (Model D) |

### `event_options_translations`
*(unique on `option_id` + `lang`)*. Also includes `removal_warning` (warning text shown if the user tries to remove the option).

### `event_room_availability`
Availability of each room type for each event.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `room_id` | FK → `location_rooms.id` | |
| `quantity_total` | `Integer` | Rooms made available for the event |
| `quantity_booked` | `Integer` | Rooms booked (includes temporary locks) |

### `event_room_pool_availability`
Shared allotment per event of a `location_room_pool`: `quantity_booked` is the sum of bookings of all room types belonging to the pool.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `pool_id` | FK → `location_room_pools.id` | |
| `quantity_total` | `Integer` | |
| `quantity_booked` | `Integer` | |

### `event_badges`
Member's physical/digital badge for the event.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `user_id` | FK → `users.id` | |
| `is_fursuit` | `Boolean` | Fursuit or personal badge |
| `field_1` | `String(64)` | Fursona / fursuit name |
| `field_2` | `String(64)` | Real name / species |
| `field_3` | `String(64)` | Wearer (fursuit owner) |
| `field_4` | `String(64)` | Extra |
| `image` | `String(128)` | Generated badge file |
| `snapshot_image` | `String(256)` nullable | PNG rendered after the event, path relative to `/static/` |
| `template_id` | FK → `badge_templates.id` nullable | Template used to generate the badge |
| `is_printed` | `Boolean` | Flagged as printed by staff |
| `created_at` | `DateTime` | |

---

## Event custom buttons

### `event_link_buttons`
Extra buttons in the header of the event page and its subpages, after Who's Attending / Rooms / Schedule (admin > event > General). Migration `d9f2a4b6c8e1`.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | `ON DELETE CASCADE` |
| `position` | `Integer` | Display order |
| `url` | `String(500)` | Validated with `safe_link_url` (relative path, http(s), mailto, tel) |
| `icon` | `String(60)` | Bootstrap Icons class `bi-…`, nullable |
| `open_new_tab` | `Boolean` | `target="_blank" rel="noopener"` |
| `is_active` | `Boolean` | Inactive buttons are not shown |
| `bg_color` / `border_color` / `text_color` / `icon_color` | `String(6)` | Hex without `#`, nullable = standard style; without `border_color` the border uses `bg_color` (`border_color` column: migration `e1a3b5c7d9f2`) |

### `event_link_button_translations`

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `button_id` | FK → `event_link_buttons.id` | `ON DELETE CASCADE` |
| `lang` | `String(5)` | Unique with `button_id` |
| `label` | `String(80)` | Button text; falls back to `it` |

---

## Event staff tables

### `event_staff_groups`
Event staff groups, used for the public Hall of Fame (replaces the display based on the user's ACL roles).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `name` | `String(100)` | |
| `position` | `Integer` | Display order |

### `event_staff_group_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `group_id` | FK → `event_staff_groups.id` | |
| `lang` | `String(5)` | |
| `name` | `String(100)` | |
*(unique on `group_id` + `lang`)*

### `event_staff_members`
Member of a staff group, with an optional leader title.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `group_id` | FK → `event_staff_groups.id` | |
| `user_id` | FK → `users.id` | |
| `is_leader` | `Boolean` | |
| `leader_title` | `String(100)` nullable | Title shown if `is_leader` |
*(unique on `group_id` + `user_id`)*

### `event_staff_member_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `member_id` | FK → `event_staff_members.id` | |
| `lang` | `String(5)` | |
| `leader_title` | `String(100)` nullable | |
*(unique on `member_id` + `lang`)*

---

## Gadget catalog tables

Global gadget catalog, decoupled from individual events (the old per-event system `event_gadgets*` was retired by migration `b3d8f1a6c5e2`). `gadget_type` distinguishes `ticket_only` (ticket bundle only), `shop_only` (shop only), `both`. `shop_visibility`/`ticket_availability` determine whether the gadget is available for all events/tickets or only for some via the link tables below.

### `gadgets`

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `gadget_type` | `String(20)` | `ticket_only` / `shop_only` / `both` |
| `shop_visibility` | `String(20)` | `all_events` / `specific_events` |
| `ticket_availability` | `String(20)` | `all_tickets` / `specific_tickets` |
| `price` | `Float` | Base price (override possible per variant/event) |
| `image` | `String(128)` | Cover, synced with the first photo in `gadget_images` |
| `stock_quantity` | `Integer` nullable | Declared physical stock (NULL = not managed, 0 = sold out) |
| `stock_paid_baseline` | `Integer` | Paid pieces already counted at the time of the last count |
| `is_active`, `is_visible` | `Boolean` | |
| `add_to_all_tickets` | `Boolean` | Automatic bundle on all tickets |
| `display_order` | `Integer` | |
| `runts_line_id` | FK → `runts_model_d_lines.id` nullable | Income-side classification for RUNTS reporting |

### `gadget_images`
Gadget photo gallery (max 12; the first by `display_order` is the cover).

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`), indexed | |
| `image` | `String(128)` | File in `static/uploads/gadgets/<id>/` |
| `display_order` | `Integer` | |

### `gadget_translations`
*(unique on `gadget_id` + `lang`)*

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `name` | `String(128)` | |
| `description` | `Text` | |
| `variant_label` | `String(100)` | Label for the variant type (e.g. "Size") |

### `gadget_variants`
Variants of the global gadget (size, color, etc.).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `name` | `String(64)` | |
| `price_override` | `Float` nullable | If NULL uses the parent gadget's price |
| `stock_quantity` | `Integer` nullable | Declared physical stock (NULL = not managed, 0 = sold out) |
| `stock_paid_baseline` | `Integer` | Paid pieces already counted at the time of the last count |
| `image` | `String(128)` | |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | Display order, set by dragging the rows in the catalog modal (v1.98.0) |

### `gadget_variant_translations`
Variant name in the alternative languages (v1.98.0); `gadget_variants.name` stays the name in the main language. Read via `GadgetVariant.name_in(lang)` / `localized_name` (session language), falling back to the main name.

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `variant_id` | FK → `gadget_variants.id` (`ondelete='CASCADE'`), index | |
| `lang` | `String(5)` | Unique with `variant_id` (`uq_gadget_variant_lang`) |
| `name` | `String(64)` | |

### `event_shop_gadgets`
Link between a global gadget and a specific event for sale in that event's shop.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` (`ondelete='CASCADE'`) | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `price_override` | `Float` nullable | Overrides the gadget's price for this event |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |
*(unique on `event_id` + `gadget_id`)*

### `ticket_included_gadgets`
Global gadget included in a bundle with a ticket (not billed separately on the receipt).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `ticket_id` | FK → `event_tickets.id` (`ondelete='CASCADE'`) | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `quantity` | `Integer` | |
| `display_order` | `Integer` | |
*(unique on `ticket_id` + `gadget_id`)*

### `order_gadget_distributions`
Tracking of the physical delivery of the gadget at check-in/the event.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` (`ondelete='CASCADE'`) | |
| `gadget_id` | FK → `gadgets.id` | |
| `variant_id` | FK → `gadget_variants.id` nullable | |
| `quantity_distributed` | `Integer` | |
| `distributed_at` | `DateTime` | |
| `distributed_by_id` | FK → `users.id` nullable | Staff who performed the delivery |

---

## Cart tables

### `carts`
Temporary cart during purchase. One per user per event (application-level: blueprints always do a lookup-or-create on `user_id`+`event_id`, there is no DB `UniqueConstraint` on this pair).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `event_id` | FK → `events.id` | |
| `coupon_id` | FK → `coupons.id` nullable | Applied coupon |
| `checkout_token` | `String(36)` nullable, index `ix_carts_checkout_token` | Random UUID of the current content (v1.135.0). Generated on creation, regenerated on every insert/update/delete of a `cart_items` row (bulk DELETEs included) and on every coupon change, by `before_flush`/`do_orm_execute` listeners in `app/models/order.py`. The payment form submits it; `process_payment`/`buy_room_confirm` reject a token different from the current one |
| `abandoned_reminder_sent` | `Boolean` | Cron: abandoned cart reminder already sent |
| `low_stock_warned` | `Boolean` | Cron: "low availability" warning already sent |
| `sold_out_warned` | `Boolean` | Cron: "sold out" warning already sent |
| `created_at`, `updated_at` | `DateTime` | |

### `cart_items`
Cart line items. `item_type` determines which FK is populated.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `cart_id` | FK → `carts.id` | |
| `item_type` | `String(20)` | `ticket`, `gadget`, `variant`, `option`, `membership`, `room`, `extra_badge_fee` |
| `ticket_id` | FK → `event_tickets.id` nullable | |
| `gadget_id` | FK → `gadgets.id` nullable | |
| `variant_id` | FK → `gadget_variants.id` nullable | |
| `option_id` | FK → `event_options.id` nullable | |
| `is_ticket_bundle` | `Boolean` | `True` when the gadget is auto-added as a ticket bundle: cannot be manually removed, excluded from the receipt |
| `quantity` | `Integer` | |
| `unit_price` | `Float` | Price at the moment it was added (snapshot) |
| `details` | `Text` | JSON with additional data (e.g. ticket size, room data) |

---

## Order and payment tables

### `orders`
Finalized order. Can form a parent/child pair in the `MEMBERSHIP_PAYMENT_FLOW=sequential` flow.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_uid` | `String(36)` unique | 8 uppercase letters+digits - used on printouts and wire transfers |
| `user_id` | FK → `users.id` | |
| `event_id` | FK → `events.id` nullable | NULL for membership-fee-only orders |
| `linked_order_id` | FK → `orders.id` nullable | Self-referential: links the membership (child) order to the event (parent), purchased together in the same checkout |
| `cascade_parent_id` | FK → `orders.id` nullable | Self-referential: tracks "this order was auto-cancelled because this other order was cancelled" even when the two did not share an `order_path` (e.g. an independent room cancelled together with a ticket). Never populated for backfill, only for new auto-cancellations |
| `source_cart_token` | `String(36)` nullable, UNIQUE index `uq_orders_source_cart_token` | `carts.checkout_token` of the cart the order was created from (v1.135.0). Only on the first order created from the cart: the membership order (parent of the event order), the standard event order (parent of the room), the room order from `buy_room_confirm`, or the `extra_badge_fee` accessory order, which stays the first created order even when it becomes a child of an existing tier-change top-up order. Never on children created in the same checkout (event under the membership, room); NULL for earlier orders and for orders not created from a cart. A second submission of the same cart redirects to the existing order instead of creating another one |
| `order_path` | `String(255)` index nullable | See code for details |
| `status` | `String(20)` | See below |
| `order_kind` | `String(20)` | `standard` by default; `room_stay`/`room_date_change`/`room_type_change` for "pass-through"/settlement room orders that do not represent a ticket/association revenue and must always be excluded from "has a paid ticket" checks and from financial reports; `ticket_tier_change` for the settlement of a ticket tier upgrade (see `order_modification_requests`), linked to the ticket via `linked_order_id`, which IS actual association revenue (it has its own Receipt); `extra_badge_fee` for a post-sale purchase of extra badges |
| `payment_method` | `String(50)` | `Stripe`, `PayPal`, `Bonifico` |
| `total_amount` | `Float` | Total at finalization time (snapshot) |
| `coupon_id` | FK → `coupons.id` nullable | |
| `discount_amount` | `Float` | Discount applied |
| `credit_applied` | `Float` | Amount of residual credit (`CreditLedgerEntry`) used to pay this order |
| `gateway_fee_amount` | `Float` nullable | Total gateway fee (Stripe/PayPal), frozen at payment time - 0.0 if paid without a gateway or not yet paid. Never recalculated with current settings afterwards |
| `gateway_fee_fixed_amount` | `Float` nullable | Fixed portion of the gateway fee, frozen separately from the variable one (`gateway_fee_amount - gateway_fee_fixed_amount` = variable) for the "fixed one-off + proportional variable" model applied to reductions/refunds. Populated only for orders paid from a certain deploy onward, not retroactive. Always 0.0 on a child order paid in the same gateway transaction as the parent (`is_unified_child=True` in `compute_gateway_fee_fixed_component`) - the real portion remains only on the parent (see `orders.linked_order_id` above and the note in "Refund/residual-credit patterns") |
| `gateway_fee_fixed_charged_at` | `DateTime` nullable | Set by `_draw_from_wallet` the first time this order's fixed portion is actually recovered on a refund - prevents the same fixed portion (one per gateway transaction, not per order) from being deducted twice if multiple withdrawals/refunds touch origins linked to the same order (or its parent, see above) |
| `refund_iban`, `refund_iban_holder` | `String` nullable | Snapshot of the IBAN chosen for the refund, taken at cancellation request time |
| `refund_method` | `String(10)` nullable | `iban` / `paypal`, snapshot at cancellation request time |
| `refund_paypal_email` | `String(120)` nullable | Snapshot of the PayPal email for the refund |
| `checked_in_by` | FK → `users.id` nullable | Staff who performed check-in |
| `checked_in_at` | `DateTime` nullable | |
| `checkin_notes` | `Text` | |
| `identity_verified_at_event` | `Boolean` | Identity verified in person at the event |
| `identity_verified_at_event_date` | `DateTime` nullable | |
| `identity_verified_by_id` | FK → `users.id` nullable | Staff who verified identity |
| `admin_notes` | `Text` | Internal staff notes |
| `cancellation_reason` | `Text` | |
| `hold_until` | `DateTime` nullable | Expiry of the availability hold (ex `room_locked_until`) |
| `approved_at` | `DateTime` nullable | Staff approval date (orders the waiting list) |
| `waitlist_promoted_at` | `DateTime` nullable | Waiting-list promotion date |
| `payment_reminder_count` | `Integer` | Cron: number of payment reminders sent |
| `room_reminder_count` | `Integer` | Cron: number of room reminders sent |
| `transaction_code` | `String(255)` | Payment transaction ID (Stripe `payment_intent`, PayPal order id, `WIRE-OK-…`, `CREDIT-OFFSET`, …), written by `_finalize_successful_payment` for every `order_kind`, rooms included; children paid with the parent get `<ID>-CHILD`. Since v1.82.0; history copied from the receipt, NULL for earlier rooms and room adjustment orders |
| `created_at`, `updated_at` | `DateTime` | |

**`status` values:**

| Value | Meaning |
|--------|-------------|
| `pending_membership` | Awaiting membership fee validation (sequential flow) |
| `pending_approval` | Awaiting admin approval (event with `requires_approval=True`) |
| `pending_payment` | Awaiting payment |
| `paid` | Confirmed and paid |
| `pending_cancellation` | Cancellation request in progress (self-service, within the allowed window) |
| `waiting_list` | On the waiting list (event sold out) |
| `cancelled` | Cancelled |
| `rejected` | Rejected by admin |

### `order_items`
Order line-item snapshots. Immutable after creation.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | |
| `ticket_id` | FK → `event_tickets.id` nullable | For check-in lookup |
| `gadget_id` | FK → `gadgets.id` nullable | |
| `variant_id` | FK → `gadget_variants.id` nullable | |
| `option_id` | FK → `event_options.id` nullable | |
| `item_type` | `String(20)` nullable | `ticket`/`gadget`/`bundle_gadget`/`variant`/`option`/`membership`/`donation`/`room`/`extra_badge_fee`/`bartoken`/`tier_change_fee`, used for RUNTS reporting. Nullable for compatibility with historical pre-migration orders |
| `is_ticket_bundle` | `Boolean` | `True` for gadgets auto-added as a ticket bundle: excluded from the fiscal receipt |
| `description` | `String(255)` | Free-text snapshot (product name at purchase time) |
| `quantity` | `Integer` | |
| `unit_price` | `Float` | |
| `details` | `Text` | JSON with additional data |

### `order_modification_requests`
Post-purchase modification request on an already-paid ticket: tier change (`change_kind='ticket_tier'`), option deactivation (`'option_toggle'`), or gadget quantity reduction (`'gadget_quantity'`). Initiated by the user (queued for staff, if required by event settings) or directly by staff (`executed_by_staff=True` in `request_tier_change`/`request_option_removal`/`request_gadget_quantity_reduction`, which skips the queue but never domain constraints such as a past event or a check-in that has already happened). See `app/ticket_modification_service.py`.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | The original TICKET order (never the settlement) |
| `change_kind` | `String(20)` | `ticket_tier` / `option_toggle` / `gadget_quantity` |
| `order_item_id` | FK → `order_items.id` nullable | The ticket/option/gadget row being modified |
| `from_ticket_id`, `to_ticket_id` | FK → `event_tickets.id` nullable | Only for `ticket_tier` |
| `option_id` | FK → `event_options.id` nullable | Only for `option_toggle` |
| `gadget_id`, `variant_id` | FK nullable | Only for `gadget_quantity` |
| `quantity_from`, `quantity_to` | `Integer` nullable | Only for `gadget_quantity` |
| `change_type` | `String(10)` nullable | `upgrade`/`downgrade`, only for `ticket_tier` |
| `amount_difference` | `Float` | Positive = to be paid (upgrade), negative = credit (downgrade/reduction) |
| `status` | `String(30)` | `pending_staff_approval` → (`pending_payment` only if an upgrade is not fully covered by credit) → `executed`/`rejected`/`cancelled` |
| `related_order_id` | FK → `orders.id` nullable | Settlement order (`order_kind='ticket_tier_change'`), created only for an upgrade not fully covered by residual credit |
| `requested_at`, `decided_at` | `DateTime` | |
| `decided_by_id` | FK → `users.id` nullable | Also populated for `executed_by_staff=True` (direct staff action) |
| `staff_note` | `Text` nullable | |

A **downgrade** (`change_type='downgrade'`) immediately mutates `order_item.ticket_id`/`description` (never `order_item.unit_price`, the historical fiscal value) via `_apply_tier_change` and generates residual credit (`CreditLedgerEntry`, `entry_type='ticket_downgrade'`). **Exception**: when the starting tier had been reached via a paid upgrade that is still active, the superseded settlement is cancelled automatically (`cancel_order_cascade`) instead of generating a separate credit. This avoids double-crediting regardless of how the original payment was composed (cash, pre-existing residual credit, or a mix; fix 2026-08-30). The ticket order's live receipt is never reissued for a downgrade.

### `event_ticket_settings`
Event settings (1:1 with `events`) governing the post-purchase ticket modification flows described above, managed by `app/ticket_modification_service.py`. Same 1:1 pattern as `EventRoomSettings` on the room side (see `README-ROOMS_EN.md`).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` unique | |
| `ticket_upgrade_enabled` | `Boolean` default `True` | |
| `ticket_downgrade_enabled` | `Boolean` default `False` | |
| `ticket_upgrade_requires_approval` | `Boolean` default `False` | |
| `ticket_downgrade_requires_approval` | `Boolean` default `True` | |
| `option_reduction_enabled` | `Boolean` default `True` | Phase 2 (spec 2026-08-26) |
| `option_reduction_requires_approval` | `Boolean` default `True` | |
| `gadget_reduction_enabled` | `Boolean` default `True` | |
| `gadget_reduction_requires_approval` | `Boolean` default `True` | |
| `gadget_addon_warning_days` | `Integer` nullable | |
| `post_purchase_modification_window_days` | `Integer` default `15` | Days from payment (or the last modification) beyond which a downgrade/reduction can no longer be requested - same default threshold used for the analogous room concept (`EventRoomSettings.post_purchase_modification_window_days`) |
| `ticket_transfer_enabled` | `Boolean` default `True` | Enables transferring the ticket to another registered user for this event (spec 2026-09-17 - previously a pair of global `AppSetting`s, now per-event like the rest of this table) |
| `ticket_transfer_requires_approval` | `Boolean` default `True` | If `True`, the transfer, after recipient confirmation, goes into the staff queue instead of executing immediately |
| `cancellation_window_days` | `Integer` default `15` | Days from payment (receipt date) within which the user can cancel a paid order of the event (v1.73.0) |
| `cancellation_deadline_days` | `Integer` nullable | User cancellation of paid orders allowed until N days before the event start; `NULL` = until the start (v1.73.0) |
| `low_availability_show_count` | `Boolean` default True | Low-availability notice on the event page: True = "Only N tickets left!", False = "Last few tickets!"; with a single ticket left always "Last ticket!" (v1.96.0) |
| `created_at`, `updated_at` | `DateTime` | |

### `ticket_ownership_transfers`
Request to transfer an already-paid "pure ticket" order from one user to another already-registered user. No money changes hands through the platform. Same pattern as `room_ownership_transfers`, with the addition of the `expired` state (automatic expiry via cron Task 10) and `completed` in place of `approved` as the final positive outcome. See **README-CESSIONE-BIGLIETTO.md** (Italian only) for prerequisites and the full flow.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | The transferred ticket order |
| `from_user_id` | FK → `users.id` | Holder at the time of the request |
| `to_user_id` | FK → `users.id` | Proposed recipient |
| `status` | `String(30)` default `pending_target_confirmation` | `pending_target_confirmation` → `pending_staff_approval` (only if `ticket_transfer_requires_approval=True`) → `completed` / `rejected` / `rejected_by_staff` / `cancelled` / `expired` |
| `target_confirmed_at` | `DateTime` nullable | Recipient confirmation date |
| `staff_decision_by_user_id` | FK → `users.id` nullable | Staff who approved/rejected - stays `NULL` when the transfer executes self-service with no staff queue |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `created_at` | `DateTime` | |

### `order_rooms`
Details of the room booking attached to the order (1:1 with `orders`). Used for `external_email`/`external_link` booking modes; for `internal` the advanced management uses `event_rooms` instead.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | |
| `room_id` | FK → `location_rooms.id` | |
| `room_name_snapshot` | `String(128)` | Room name at booking time |
| `check_in`, `check_out` | `Date` | |
| `nights` | `Integer` | |
| `guests` | `Integer` | |
| `total_price` | `Float` | |

### `receipts`
Fiscal receipt. Generated only once by `_finalize_successful_payment()` and never recalculated. Issuer data is frozen in the `issuer_data` JSON to preserve historical accuracy.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` unique | |
| `number` | `Integer` | Progressive number within the year |
| `year` | `Integer` | |
| `full_number` | `String(20)` unique | E.g. `2026/0042` |
| `issuer_data` | `Text` | JSON with issuer data (name, tax code, address, etc.) frozen at issuance |
| `user_name`, `user_surname`, `user_address`, `user_city`, `user_province`, `user_zip`, `user_country`, `user_fiscal_code` | `String` | Recipient data frozen at issuance |
| `payment_method` | `String(50)` | |
| `transaction_code` | `String(255)` | Gateway transaction ID |
| `payment_date` | `DateTime` | |
| `items_snapshot` | `Text` | JSON array of line items (description, qty, price) |
| `total_amount` | `Float` | |
| `is_void` | `Boolean` | Receipt voided |
| `void_reason` | `Text` | |
| `void_date` | `DateTime` | |

### `coupons`

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `code` | `String(20)` unique index | Code entered by the user |
| `event_id` | FK → `events.id` nullable | If NULL applies to all events |
| `coupon_type` | `String(20)` | `generic`, `ticket`, `gadget`, `option` |
| `discount_type` | `String(10)` | `percent` or `fixed` |
| `discount_value` | `Float` | |
| `target_ticket_id` | FK → `event_tickets.id` nullable | Target for `ticket` type |
| `target_gadget_id` | FK → `gadgets.id` nullable | Target for `gadget` type (global catalog) |
| `target_option_id` | FK → `event_options.id` nullable | Target for `option` type |
| `target_price_override` | `Float` nullable | Fixed price to apply to the target item |
| `valid_from`, `valid_to` | `DateTime` nullable | Validity window |
| `max_uses` | `Integer` | 0 = unlimited |
| `current_uses` | `Integer` | Usage counter |
| `target_user_id` | FK → `users.id` nullable | Personal coupon (for that user only) |
| `is_active` | `Boolean` | |

---

## Advanced room management tables

Room management system for events with `booking_mode = 'internal'`, an alternative/complement to `order_rooms`: the room (`EventRoom`) outlives the single `Order` that originated it and supports multiple occupants, owner transfer, renaming, and date/type changes with possible economic settlement.

### `event_room_settings`
Room management settings per event (venue notification, modification thresholds). Created only for events with `internal` booking mode that enable this module.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` unique | |
| `location_send_mode` | `String(20)` nullable | `None` (manual sending only) / `immediate` / `batch_count` / `interval_days` |
| `location_send_batch_count` | `Integer` nullable | |
| `location_send_interval_days` | `Integer` nullable | |
| `location_send_interval_start_date` | `Date` nullable | |
| `last_batch_sent_at` | `DateTime` nullable | |
| `modification_threshold_days` | `Integer` | When fewer than N days remain until the event, all pending items are sent regardless (safety net independent of `location_send_mode`) |
| `room_reminder_days_1`, `room_reminder_days_2`, `room_reminder_days_3` | `Integer` | Days before the event for room reminders |
| `early_arrival_days`, `late_departure_days` | `Integer` default `2` | Early and late arrival: days before the start when guests can arrive at the location and days after the end when they can leave (`get_room_date_bounds`, migration `a7d2e9c4b1f6`) |
| `transfer_requires_staff`, `cancellation_requires_staff`, `date_change_requires_staff`, `type_change_requires_staff` | `Boolean` | Whether the operation requires staff approval |
| `transfer_enabled_for_users`, `cancellation_enabled_for_users`, `date_change_enabled_for_users`, `type_change_enabled_for_users` | `Boolean` | If `False`, the self-service operation is disabled for users (staff can still manage it via admin tools) |
| `created_at`, `updated_at` | `DateTime` | |

### `event_rooms`
Room managed for an event in `internal` mode. Replaces `order_rooms` as the management entity for this mode.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `location_room_id` | FK → `location_rooms.id` | |
| `room_type_name_snapshot` | `String(128)` | Room type name snapshot |
| `custom_name` | `String(128)` nullable | Custom name given by the owner |
| `owner_user_id` | FK → `users.id` | Current owner |
| `check_in`, `check_out` | `Date` | |
| `capacity` | `Integer` | |
| `join_mode` | `String(10)` | `private` by default - controls how other users can join |
| `location_send_status` | `String(10)` | `pending` by default - status of data sent to the venue |
| `location_sent_at` | `DateTime` nullable | |
| `hide_from_list` | `Boolean` | |
| `hide_dates` | `Boolean` | |
| `self_service_locked` | `Boolean` | Temporarily blocks self-service operations on the room |
| `owner_note` | `Text` nullable | Owner's private note (v1.83.0, max 2000 characters): visible only to the owner and active occupants; cleared on ownership transfer and by the owner's GDPR anonymization |
| `reminder_count` | `Integer` | |
| `status` | `String(10)` | `active` by default |
| `purchase_order_id` | FK → `orders.id` unique nullable | Order that originated the room |
| `created_at`, `updated_at` | `DateTime` | |

### `event_room_occupants`
Occupant of a managed room (owner or guest). `status='removed'` always keeps the row in history (voluntary departure or removal by the owner), never deleted. A user removed and re-invited into the same room reactivates the existing row.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `user_id` | FK → `users.id` | |
| `role` | `String(10)` | `owner` / other (see code) |
| `status` | `String(20)` | `active` / `pending_confirmation` / `removed` |
| `joined_at` | `DateTime` nullable | |
| `created_at` | `DateTime` | |
*(unique on `event_room_id` + `user_id`)*

### `room_invitations`
Private invitation (owner → user) or public request (user → owner) to join a room. Who must approve is inferred from `kind`: for `invite` the candidate approves, for `request` the owner approves.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `kind` | `String(10)` | `invite` / `request` |
| `candidate_user_id` | FK → `users.id` | |
| `status` | `String(10)` | `pending` by default |
| `decided_at` | `DateTime` nullable | |
| `created_at` | `DateTime` | |

### `room_ownership_transfers`
Request to transfer ownership of a managed room to another user.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `from_user_id`, `to_user_id` | FK → `users.id` | |
| `status` | `String(30)` | `pending_target_confirmation` by default |
| `target_confirmed_at` | `DateTime` nullable | |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `created_at` | `DateTime` | |

### `room_cancellation_requests`
Cancellation/refund request for a managed room. The actual execution of the monetary refund remains a separate administrative action, not modeled here.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `requester_user_id` | FK → `users.id` | |
| `status` | `String(30)` | `pending_staff_approval` by default |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `created_at` | `DateTime` | |

### `room_date_change_requests`
Date-change request (extension or reduction) for a managed room, with possible economic settlement. An applied reduction generates residual credit (`CreditLedgerEntry`, `entry_type='room_reduction'`).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `requester_user_id` | FK → `users.id` | |
| `change_type` | `String(10)` | See code |
| `requested_check_in`, `requested_check_out` | `Date` | |
| `amount_difference` | `Float` | Economic settlement (positive = to be paid, negative = to be refunded) |
| `requested_payment_method` | `String(20)` nullable | |
| `status` | `String(30)` | `pending_staff_approval` → (`pending_payment` only if an increase) → `executed`/`rejected`/`cancelled` |
| `related_order_id` | FK → `orders.id` nullable | Settlement order, if the change requires an additional payment |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `refund_confirmed_at` | `DateTime` nullable | Historical only, pre-cutover to the single-balance credit ledger - no longer written by new confirmations |
| `refund_confirmed_by_user_id` | FK → `users.id` nullable | Same |
| `refund_note` | `Text` nullable | Same |
| `created_at`, `decided_at` | `DateTime` | |

### `room_type_change_requests`
Room type (bed count) change request for a managed room, with possible economic settlement. Same lifecycle as `room_date_change_requests`: a reduction goes directly to `executed` and generates residual credit (`entry_type='room_reduction'`).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `requester_user_id` | FK → `users.id` | |
| `change_type` | `String(10)` | See code |
| `new_location_room_id` | FK → `location_rooms.id` | |
| `new_room_name_snapshot` | `String(128)` | |
| `new_capacity` | `Integer` | |
| `amount_difference` | `Float` | |
| `requested_payment_method` | `String(20)` nullable | |
| `status` | `String(30)` | `pending_staff_approval` → (`pending_payment` only if an increase) → `executed`/`rejected`/`cancelled` |
| `related_order_id` | FK → `orders.id` nullable | |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `refund_confirmed_at`, `refund_confirmed_by_user_id`, `refund_note` | | Historical only, pre-cutover, see above |
| `created_at`, `decided_at` | `DateTime` | |
| `hold_counter_key` | `String(64)` nullable | Counter rows incremented by the adjustment's hold in progress (v1.135.0, migration `e8b2d4f6a1c3`): `room:<id>` (per-type counter) plus `;pool:<id>` if the pool was incremented too, `none` if the hold touches no counters (same pool). Written when the hold is taken, cleared on release and payment; NULL without a recorded hold (computed from the current state) |

### `room_payments`
Ledger of "pass-through" movements for rooms in `internal` mode, signed: the sum of a room's rows is what is owed to the hotel. Basis for the bank transfers to the venue (`room_hotel_transfers`, v1.146.0) and for the RUNTS report. Details in `README-ROOMS_EN.md`.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `order_id` | FK → `orders.id` | |
| `location_id` | FK → `locations.id` | |
| `amount` | `Float` | |
| `kind` | `String(20)` | `purchase`, `date_change`, `type_change`, `cancellation` (`ROOM_PAYMENT_KINDS`) |
| `status` | `String(20)` | `da_girare` by default |
| `girato_at` | `DateTime` nullable | |
| `girato_reference` | `String(128)` nullable | |
| `girato_by_user_id` | FK → `users.id` nullable | |
| `hotel_transfer_id` | FK → `room_hotel_transfers.id` nullable, index | Transfer that paid the row; NULL while `da_girare` (v1.146.0, migration `e8a4c1f6b2d7`) |
| `created_at` | `DateTime` | |

### `room_hotel_transfers`
Bank transfers made by the association to the venue for an event's rooms (v1.146.0, migration `e8a4c1f6b2d7`). Cancelling the venue payment of the whole transfer sets `cancelled_at`: the row stays for the history and the `room_payments` rows go back to `da_girare`.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id`, index | |
| `location_id` | FK → `locations.id` | One venue per transfer |
| `transferred_on` | `Date` | Transfer date |
| `reference` | `String(128)` | Reference (CRO) |
| `amount` | `Float` | Sum of the room balances; recalculated when the venue payment of a single room is cancelled |
| `original_amount` | `Float` nullable | Amount recorded with the transfer, never changes afterwards (v1.147.2, migration `f3c9a1d5e7b2`, rebuilt from the `hotel_transfer_create` log) |
| `created_by_user_id` | FK → `users.id` nullable | |
| `created_at` | `DateTime` | |
| `cancelled_at` | `DateTime` nullable | |
| `cancelled_by_user_id` | FK → `users.id` nullable | |

---

## Refund and credit tables

### `refund_records` (REMOVED)
The old log of physical refunds staff performed **before** the switch to the single-balance credit ledger (`credit_ledger_entries`). The `RefundRecord` ORM model **no longer exists**: it was removed in the "deferred fee" deploy on 2026-08-09 (migration `eb648ecf12df_auto_update_2026_08_09_16_40.py`, `drop_table('refund_records')`). The refund report in `admin/finance.py` no longer merges rows from this table: it only reads `CreditLedgerEntry.query.filter_by(entry_type='cash_refund')`. In development the pre-cutover history was only test data (spec 2026-08-09), so no real continuity was lost. This section stays as a historical note to explain residual references in code comments; don't rely on this table for anything else.

### `credit_ledger_entries`
**Append-only** log of a user's residual credit: every event that credits or debits credit is a row (existing rows are never modified or deleted; every reversal is a new row with the opposite sign). A user's available credit is the sum of `amount` for that user.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `amount` | `Float` | Positive = credit, negative = debit |
| `entry_type` | `String(30)` | `order_cancelled`, `order_reverted`, `order_cancelled_reverted`, `order_reverted_reconsumed`, `room_reduction`, `consumption`, `revalidation_adjustment`, `cash_refund`, `migration_opening_balance`, `ticket_downgrade` (ticket tier reduction), `option_removed` (option deactivated), `gadget_quantity_reduced` (gadget quantity reduced), `excess_credit_released` (reserved credit no longer owed, `release_excess_credit_applied`), `reduction_credit_reclaim` (portion of consumed residual credit returned by a partial reduction - `RECLAIM_ENTRY_TYPE`) |
| `related_order_id` | FK → `orders.id` nullable | |
| `related_request_type` | `String(20)` nullable | Polymorphic reference to a request (e.g. room), like `related_request_id` |
| `related_request_id` | `Integer` nullable | |
| `gross_remaining` | `Float` nullable | Only on "origin" entries (`entry_type` `order_cancelled`/`room_reduction`): gross portion of this entry not yet drawn by `_draw_from_wallet`. Decreases with each withdrawal (consumption or refund), never negative |
| `fee_pct_pending` | `Float` nullable | Only on "origin" entries: incoming (IN) gateway fee percentage of the linked order's payment method, frozen at creation time - used by `_draw_from_wallet` to net the variable portion on each withdrawal from this origin |
| `origin_entry_id` | FK → `credit_ledger_entries.id` nullable (self-join) | Only on *withdrawal* rows generated by `_draw_from_wallet` (`consumption`/`cash_refund`): points to the "origin" entry this portion was drawn from. Untracked credit rows (grandfathered pre-deploy) have this field NULL |
| `note` | `Text` nullable | |
| `method` | `String(20)` nullable | Populated only for `entry_type='cash_refund'` |
| `reference` | `String(128)` nullable | Populated only for `entry_type='cash_refund'` |
| `confirmed_by_user_id` | FK → `users.id` nullable | Populated only for `entry_type='cash_refund'` |
| `created_at` | `DateTime` | |
*(index on `user_id` + `created_at`)*

### `refund_locks`
Dedicated state, separate from the ledger, that protects a user's residual credit while staff prepares/executes an actual refund. Not an entry in `credit_ledger_entries`: that log remains the sole source of truth for what is owed; this model only answers "is a lock in progress for this user, and who holds it?".

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `locked_amount` | `Float` | |
| `locked_by_user_id` | FK → `users.id` | |
| `locked_at` | `DateTime` | |
| `status` | `String(20)` | `active` / `released` / `completed` |
| `released_by_user_id` | FK → `users.id` nullable | |
| `released_at` | `DateTime` nullable | |

---

## Volunteer / dealer's den / panel application tables

Three public forms (volunteers, professionals/dealer's den, panel & entertainment) with a similar structure: application + internal staff notes, plus attachments for volunteers. `honeypot_value`/`ip_address` are anti-spam fields.

### `volunteer_departments`
Departments/areas a volunteer can apply for.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `icon` | `String(10)` | Emoji |
| `slug` | `String(100)` unique | |
| `image_filename` | `String(255)` | |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |

### `volunteer_departments_translations`
*(unique on `department_id` + `lang`)*

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `department_id` | FK → `volunteer_departments.id` | |
| `lang` | `String(5)` | |
| `name` | `String(100)` | |
| `description` | `Text` | |

### `volunteer_applications`
Volunteer application.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `first_name`, `last_name`, `nickname` | `String(100)` | |
| `email` | `String(255)` | |
| `telegram` | `String(100)` | |
| `languages` | `JSON` (default empty list) | |
| `has_experience` | `Boolean` | |
| `experience_description`, `about_me` | `Text` | |
| `status` | `String(30)` | `new` by default |
| `ip_address` | `String(45)` | |
| `honeypot_value` | `String(255)` | |
| `created_at`, `updated_at` | `DateTime` | |

### `volunteer_application_departments` *(M:N table)*
| Column | Notes |
|---------|------|
| `application_id` | FK → `volunteer_applications.id` (`ondelete='CASCADE'`) |
| `department_id` | FK → `volunteer_departments.id` (`ondelete='CASCADE'`) |

### `volunteer_application_notes`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `volunteer_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `content` | `Text` | |
| `created_at` | `DateTime` | |

### `volunteer_application_attachments`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `volunteer_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `original_filename`, `stored_filename` | `String(255)` | |
| `mime_type` | `String(100)` | |
| `file_size` | `Integer` | |
| `created_at` | `DateTime` | |

### `dealer_applications`
Professional/vendor application for the Dealer's Den.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `first_name`, `last_name`, `nickname` | `String(100)` | |
| `email` | `String(255)` | |
| `phone` | `String(50)` | |
| `telegram` | `String(100)` | |
| `nationality` | `String(100)` | |
| `brand_name` | `String(200)` | |
| `activity_description` | `Text` | |
| `product_types` | `String(255)` | |
| `portfolio_url` | `Text` | |
| `second_person_name` | `String(200)` | |
| `attended_before` | `Boolean` | |
| `needs_power`, `needs_back_wall`, `needs_extra_space`, `needs_wifi` | `Boolean` | Logistics requirements |
| `logistics_notes` | `Text` | |
| `status` | `String(30)` | `new` by default |
| `ip_address` | `String(45)` | |
| `honeypot_value` | `String(255)` | |
| `created_at`, `updated_at` | `DateTime` | |

### `dealer_application_notes`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `dealer_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `content` | `Text` | |
| `created_at` | `DateTime` | |

### `panel_applications`
Panel/entertainment application.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `first_name`, `last_name`, `nickname` | `String(100)` | |
| `email` | `String(255)` | |
| `phone` | `String(50)` | |
| `panel_title` | `String(300)` | |
| `description` | `Text` | |
| `category` | `String(100)` | |
| `language` | `String(20)` | |
| `estimated_duration` | `String(50)` | |
| `max_participants` | `String(50)` | |
| `panel_hosts`, `equipment_needed`, `additional_notes` | `Text` | |
| `has_prior_experience` | `Boolean` | |
| `prior_experience_description` | `Text` | |
| `status` | `String(30)` | `new` by default |
| `ip_address` | `String(45)` | |
| `honeypot_value` | `String(255)` | |
| `created_at`, `updated_at` | `DateTime` | |

### `panel_application_notes`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `panel_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `content` | `Text` | |
| `created_at` | `DateTime` | |

### `page_welcome_translations`
Per-language welcome text for the three public forms above.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(50)` | `volunteer` / `dealer` / `panel` |
| `lang` | `String(5)` | |
| `content` | `Text` | |
| `updated_at` | `DateTime` | |
*(unique on `page_key` + `lang`)*

### `page_faqs`
FAQs linked to one of the public pages above.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(50)` index | `dealer` / `panel` / `volunteer` |
| `question` | `Text` | |
| `answer` | `Text` | |
| `position` | `Integer` | |
| `is_active` | `Boolean` | |
| `created_at` | `DateTime` | |

### `page_faq_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `faq_id` | FK → `page_faqs.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `question` | `Text` | |
| `answer` | `Text` | |
*(unique on `faq_id` + `lang`)*

---

## Event schedule tables

### `event_schedule_entries`
Entry in an event's schedule (e.g. a panel, an activity, an opening time).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `start_time`, `end_time` | `DateTime` (`end_time` nullable) | |
| `stage` | `String(100)` nullable | |
| `color` | `String(20)` | Display color |
| `display_order` | `Integer` | |

### `event_schedule_entry_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `entry_id` | FK → `event_schedule_entries.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `title` | `String(200)` | |
| `description` | `Text` nullable | |
*(unique on `entry_id` + `lang`)*

### `event_schedule_legend_items`
Schedule color legend entry.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `color` | `String(20)` | |
| `label` | `String(100)` | |
| `display_order` | `Integer` | |

### `event_schedule_legend_item_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `item_id` | FK → `event_schedule_legend_items.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `label` | `String(100)` | |
*(unique on `item_id` + `lang`)*

### `event_schedule_stages`
Event schedule stage/room.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `name` | `String(100)` | |
| `display_order` | `Integer` | |

### `event_schedule_stage_translations`
| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `stage_id` | FK → `event_schedule_stages.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `name` | `String(100)` | |
*(unique on `stage_id` + `lang`)*

---

## Notification and Telegram bot tables

### `notifications`
Generic, reusable in-app notifications. `type` is a free string (e.g. `room_transfer_executed`) used only for reference/filtering, not a binding enum. `dismissed_at IS NULL` = active notification; no read/unread distinction.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `type` | `String(50)` | |
| `title` | `String(255)` | |
| `message` | `Text` | |
| `url` | `String(255)` nullable | |
| `related_order_id` | FK → `orders.id` nullable | Links the notification to an order, to auto-dismiss previous notifications superseded by the same order (e.g. "awaiting payment" when "paid" arrives). Nullable, populated only for `notif_type` `order_created`/`order_paid`/`order_cancelled` |
| `related_request_type` | `String(30)` nullable | Polymorphic link (not a real FK, the table varies by type) to any request subject to a staff decision, used to make "pending" notifications disappear once superseded by an outcome |
| `related_request_id` | `Integer` nullable | |
| `created_at` | `DateTime` | |
| `dismissed_at` | `DateTime` nullable | |
*(indexes on `user_id`+`dismissed_at` and on `related_request_type`+`related_request_id`)*

### `bot_menu_nodes`
Telegram bot navigation tree (directories/actions/separators), self-referential.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `parent_id` | FK → `bot_menu_nodes.id` nullable | |
| `node_type` | `String(20)` | `directory` / `action` / `separator` |
| `name_it`, `name_en` | `String(50)` | |
| `description_it`, `description_en` | `String(255)` | |
| `icon` | `String(10)` | |
| `sort_order` | `Integer` | |
| `permission` | `String(100)` nullable | ACL permission required to see the node |
| `hide_if_has_permission` | `String(100)` nullable | Hides the node if the user has this permission |
| `action_group`, `action_key` | `String(50)` nullable | Reference to the concrete action performed by the bot |
| `custom_text_it`, `custom_text_en` | `Text` nullable | |
| `visibility_condition` | `String(30)` nullable | Visibility condition based on user state, independent of `permission`: `room_owner` / `has_room` / `valid_ticket` / `valid_membership` |
*(unique on `parent_id`+`name_it` and on `parent_id`+`name_en`)*

---

## RUNTS tables (fiscal reporting)

Cash-basis reporting module per the ministerial RUNTS Model D (sections A-E, income/expense side). Income is derived from existing `OrderItem` rows via classification (catalog → general mapping → specific override); expenses are entered manually because the system does not otherwise track them today.

### `runts_model_d_lines`
One row for each official Model D line item (sections A-E, income/expense side). Preloaded once via seed, not editable by the user: these are the fixed line items of the model, not an internal taxonomy.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `section` | `String(1)` | `A`..`E` |
| `side` | `String(10)` | `entrata` (income) / `uscita` (expense) |
| `number` | `Integer` | Order within section+side |
| `label` | `String(255)` | |
*(unique on `section`+`side`+`number`)*

### `runts_category_mappings`
General rule: for each `OrderItem.item_type`, which Model D line (or NULL if excluded from the report, e.g. `room`, which is pass-through). Income side only: expenses have no general mapping, the category is chosen per row directly on `runts_expenses`.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `item_type` | `String(20)` unique | |
| `line_id` | FK → `runts_model_d_lines.id` nullable | |
| `updated_at` | `DateTime` | |

### `runts_income_overrides`
Specific exception for a single order item: always takes precedence over both catalog classification (`Gadget`/`EventOption`) and the general rule in `runts_category_mappings` for that specific item.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `order_item_id` | FK → `order_items.id` unique | |
| `line_id` | FK → `runts_model_d_lines.id` nullable | |
| `note` | `Text` nullable | |
| `created_by_user_id` | FK → `users.id` | |
| `created_at` | `DateTime` | |

### `runts_expenses`
Manually entered expense (the system only tracks income via `Order`).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `fiscal_year_id` | FK → `runts_fiscal_years.id` | |
| `date` | `Date` | |
| `amount` | `Float` | |
| `line_id` | FK → `runts_model_d_lines.id` | |
| `description` | `String(255)` | Reason |
| `event_id` | FK → `events.id` nullable | |
| `attachment_path` | `String(255)` nullable | |
| `created_by_user_id` | FK → `users.id` | |
| `created_at` | `DateTime` | |

### `runts_fiscal_years`
A reporting year. When `status='closed'`, the income/expense totals remain frozen (snapshot): they are no longer recalculated even if `runts_category_mappings` later changes or orders are corrected.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `start_date`, `end_date` | `Date` | |
| `status` | `String(20)` | `open` / `closed` |
| `opening_balance` | `Float` nullable | Manual, only for the system's first year |
| `closing_balance` | `Float` nullable | Calculated and frozen at closing |
| `frozen_income_snapshot` | `Text` nullable | JSON `{category: {'total': float, 'order_item_ids': [...]}}`, populated only at closing - freezes the income/category breakdown against future changes to `runts_category_mappings` |
| `closed_at` | `DateTime` nullable | |
| `closed_by_user_id` | FK → `users.id` nullable | |

### `runts_fiscal_year_supplements`
Supplementary data for a fiscal year that the system does not track via `Order`/`runts_expenses` (balance sheet balances, taxes, investments, imputed costs/revenues). Entered manually by the treasurer and used only to compile the Model D export. All fields nullable: an unfilled cell stays empty in the export, never zero.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `fiscal_year_id` | FK → `runts_fiscal_years.id` unique | |
| `cash_balance`, `bank_balance` | `Float` nullable | |
| `taxes_operating`, `taxes_investment` | `Float` nullable | |
| `figurative_cost_ig`, `figurative_cost_diverse` | `Float` nullable | |
| `figurative_income_ig`, `figurative_income_diverse` | `Float` nullable | |
| `investment_ig`, `investment_diverse`, `investment_financial`, `investment_loan_repayment` | `Float` nullable | |
| `divestment_ig`, `divestment_diverse`, `divestment_financial` | `Float` nullable | |
| `financing_received` | `Float` nullable | |

---

## Infopoint TV tables (Live photos, transitions, pairing)

Managed by `app/models/infopoint.py`. Only the tables and columns added in v1.128.0 and v1.129.0 are listed here; the other infopoint tables (`infopoint_screens`, `infopoint_flows`, `infopoint_flow_items`, `infopoint_displays`, `infopoint_alerts`, …) are described in `README-INFOPOINT_EN.md`.

### `infopoint_flows` (added column)

| Column | Type | Notes |
|--------|------|-------|
| `transition_json` | `Text` nullable | Default transition between the flow's screens (JSON `effect`, `direction`, `duration`, `easing`); empty = smooth 0.8 s fade. Migration `a3d7e1f9c4b2` |

### `infopoint_live_photos`
Live photos sent from the Telegram bot, with the sending evidence and moderation. Index `ix_infopoint_live_photos_event_status_created` (`event_id`, `status`, `created_at`). Migration `b4e8f2a6d1c3`.

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `event_id` | FK → `events.id`, `ON DELETE CASCADE` | |
| `user_id` | FK → `users.id` nullable, `ON DELETE SET NULL` | Sender |
| `source` | `String(10)` | `staff` / `public` |
| `file_public` | `String(255)` nullable | Path relative to `static/` of the re-encoded copy (in `static/` only while on air, otherwise in the private staging) |
| `file_original` | `String(255)` nullable | Path relative to `private_storage/` of the original |
| `caption` | `Text` nullable | Caption (max 1024) |
| `display_name` | `String(150)` nullable | Name displayed at sending time (evidence, never recomputed) |
| `created_at` | `DateTime` | |
| `telegram_chat_id` | `String(50)` nullable | Sending evidence |
| `telegram_message_id` | `BigInteger` nullable | Sending evidence |
| `telegram_media_group_id` | `String(64)` nullable | Album |
| `status` | `String(10)` | `pending` / `published` / `rejected` |
| `moderated_by_id` | FK → `users.id` nullable, `ON DELETE SET NULL` | |
| `moderated_at` | `DateTime` nullable | |
| `moderated_via` | `String(10)` nullable | `auto` / `web` / `telegram`; `gdpr` only on rows hidden before `gdpr_hidden_at` |
| `gdpr_hidden_at` | `DateTime` nullable | Photo hidden by GDPR anonymization (out of TVs, gallery, routes and moderation); status and moderation keep their original values. Migration `d8b3f6a2c9e5` |

### `infopoint_live_settings`
Per-event Live switches (one row per event; without a row the defaults apply).

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `event_id` | FK → `events.id` unique, `ON DELETE CASCADE` | |
| `staff_enabled` | `Boolean` | Staff sending on (default yes) |
| `public_enabled` | `Boolean` | Public sending on (default no) |
| `staff_moderated` | `Boolean` | Staff photos moderated (default no) |
| `public_moderated` | `Boolean` | Public photos moderated (default yes) |

### `infopoint_live_acceptances`
Acceptance of the Live rules (one per user and event, `uq_infopoint_live_acceptance`).

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `user_id` | FK → `users.id`, `ON DELETE CASCADE` | |
| `event_id` | FK → `events.id`, `ON DELETE CASCADE`, indexed | |
| `accepted_at` | `DateTime` | |

### `infopoint_live_mod_messages`
Telegram messages through which a pending photo was sent to the moderators, used to rewrite the outcome. Migration `c5f1a9d3e7b4`.

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `photo_id` | FK → `infopoint_live_photos.id`, `ON DELETE CASCADE`, indexed | |
| `user_id` | FK → `users.id` nullable, `ON DELETE SET NULL` | Recipient moderator |
| `chat_id` | `String(50)` | |
| `message_id` | `BigInteger` | |
| `created_at` | `DateTime` | |

Rows are deleted with the photo and after a GDPR anonymization (messages made neutral).

### `infopoint_devices`
Devices (browsers) paired with a TV: only they receive content, state and scan. Several active devices per TV. Migration `f157b3dc8c67` (v1.129.0).

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `display_id` | FK → `infopoint_displays.id`, `ON DELETE CASCADE`, indexed | |
| `token_hash` | `String(64)` unique | SHA-256 of the device token (`secrets.token_urlsafe(32)`, sent by the TV in the `X-Infopoint-Device` header); the plain token is never stored |
| `label` | `String(120)` | Label editable by the admin; default `Dispositivo <n>` (stored in Italian, n = the TV's devices + 1, revoked included) |
| `paired_at` | `DateTime` | |
| `paired_by_user_id` | FK → `users.id` nullable, `ON DELETE SET NULL` | Who entered the code |
| `last_seen_at` | `DateTime` nullable | Last `/state`, updated at most every 30 s |
| `last_ip` | `String(64)` nullable | |
| `revoked_at` | `DateTime` nullable | Revoked: no longer authorizes anything; the row stays as a record |
| `revoked_by_user_id` | FK → `users.id` nullable, `ON DELETE SET NULL` | |

### `infopoint_pairing_requests`
Pairing requests opened by a TV showing the code. They expire after 15 minutes, at most 20 open per TV (beyond that the oldest are dropped); deleted by cron (Task 13, `purge_pairing`). Migration `f157b3dc8c67` (v1.129.0).

| Column | Type | Notes |
|--------|------|-------|
| `id` | PK | |
| `display_id` | FK → `infopoint_displays.id`, `ON DELETE CASCADE`, indexed | |
| `code_secret` | `String(64)` | Secret from which the 6-digit code of each 30 s window is derived (HMAC-SHA256 of the window number) |
| `poll_secret_hash` | `String(64)` unique | SHA-256 of the polling secret (`X-Infopoint-Pairing` header) |
| `created_at` | `DateTime` | |
| `expires_at` | `DateTime` | `created_at` + 15 min |
| `ip` | `String(64)` nullable | TV IP, shown in the pending requests |
| `user_agent` | `String(255)` nullable | Shown in short form ("Chrome 155 · Linux") |
| `device_id` | FK → `infopoint_devices.id` nullable, `ON DELETE SET NULL`, indexed | Set on approval |
| `delivery_token` | `String(64)` nullable | Plain token waiting to be collected by the TV; cleared on the device's first authenticated call, on revocation or, once delivery has expired, by the first `pair/start`/`pair/status`/approval call (last resort: cron Task 13) |
| `delivery_expires_at` | `DateTime` nullable | Approval + 2 min: until then `/pair/status` redelivers the same token |

---

## Other tables

### `documents`
Downloadable public regulations and documents.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `title` | `String(255)` | |
| `filename` | `String(255)` | File in `static/uploads/documents/` |
| `language` | `String(5)` | `it`, `en` |
| `redaction_date` | `Date` | Document drafting date |
| `display_order` | `Integer` | |

### `custom_pages`
CMS pages managed by the admin (e.g. FAQ, event info, etc.).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `slug` | `String(128)` unique | Used as the URL segment |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | Order in the navigation menu |

### `custom_pages_translations`
*(unique on `page_id` + `lang`)*

| Column | Type |
|---------|------|
| `page_id` | FK → `custom_pages.id` |
| `lang` | `String(5)` |
| `title` | `String(255)` |
| `content` | `Text` |

### `page_seo_meta`
Editorial override (title/description/social/keywords) per page and language. See **`README-SEO_EN.md`** for the full list of supported `page_key` values and the resolution engine (`resolve_meta`).

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(64)` | Page identifier - see convention in `README-SEO_EN.md` |
| `lang` | `String(5)` | `it`, `en` |
| `title_template` | `String(255)`, nullable | Meta title (with variable placeholders) - empty = automatic |
| `description_template` | `String(500)`, nullable | Meta description (with variable placeholders) |
| `social_title_template` | `String(255)`, nullable | Open Graph / Twitter Card title - shared between the two platforms |
| `social_description_template` | `String(500)`, nullable | Open Graph / Twitter Card description |
| `keywords_template` | `String(255)`, nullable | Meta keywords (free value, comma-separated) |
| `updated_at` | `DateTime` | |

*(unique on `page_key` + `lang`)*

### Advanced homepage/CMS tables

Managed by `app/models/cms.py` and the admin blueprint `hero_carousel.py`/`home_content.py`, the visual editor for the public homepage.

| Table | Notes |
|---------|------|
| `hero_carousels` | A carousel (unique slug), with interval/aspect-ratio and transition (`transition_effect`, `transition_direction`, `transition_duration_ms`, `transition_easing`: shared engine registry, see `README-INFOPOINT_EN.md` "Transitions") |
| `hero_slides` | Slide of a carousel: image, focal point (`focal_x`/`focal_y`), link, photo author (`author_name`, optional `author_url`, `author_icon` camera/copyright), order |
| `hero_slide_translations` | Title/text/link label/alt-text per language of a slide |
| `home_content_blocks` | Homepage content block (`block_type`: `full`/`half`/`third`/`quarter`), button style shared across languages |
| `home_content_block_translations` | Translated text/button of a block |
| `home_content_rows` | Row grouping multiple `home_content_blocks` in the homepage layout |
| `home_content_columns` | Column of a row, associated with a block; `show_on_mobile` / `show_on_desktop` (default `True`): per-device visibility, 768px threshold (Everywhere / Desktop only / Mobile only, `HomeContentColumn.device_visibility`, v1.84.0); body images shrink with the box (`.wo-content-block-body img { max-width: 100%; height: auto }`, v1.84.1); `require_membership` / `require_ticket` (default `False`): box visible only to members with a membership valid today and/or to users with a paid ticket for an event not yet over (`get_current_ticket_order`); both = both required, logged-out visitors excluded; boxes hidden from the viewer take no space in the row (`HomeContentRow.active_columns(user)`, v1.102.0) |
| `home_content_column_translations` | Column-level translation (where not shared with the block) |
| `home_sections` | Homepage section (`display_order`, `is_active` for built-in sections; kind `welcome_hero` = Welcome box, v1.84.0) |

### `page_seo_settings`
SEO settings per page, not per language: `noindex` and `canonical_override` cannot differ by language on the same page.

| Column | Type | Notes |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(64)` unique | Same convention as `page_seo_meta.page_key` |
| `noindex` | `Boolean` default `False` | If `True`: `<meta name="robots" content="noindex">` and the page is excluded from `sitemap_pages.xml`/`sitemap_events.xml` |
| `canonical_override` | `String(500)`, nullable | Manual canonical URL - if set, disables automatic hreflang on that page and excludes the page from the sitemap |
| `updated_at` | `DateTime` | |

---

## Architectural notes

**Translations:** every user-facing object (events, tickets, gadgets, options, rooms, pages, participation roles, event staff, event schedule, FAQs) has an `entity_translations` table (or `entity_translation`, depending on the module) alongside the main one. The runtime lookup picks the language from the session context, falling back to `it` → first available.

**Profile versioning:** `user_profiles` doesn't hold one row per user but a historical chain of versions; only the one with `is_latest=True` is current. Always use `User.get_profile()`, or filter explicitly by `is_latest=True`; a plain `UserProfile.query.filter_by(user_id=x).first()` can return a stale version.

**Receipt and order snapshots:** `receipts.issuer_data`, `receipts.items_snapshot`, `order_items.description`, `order_rooms.room_name_snapshot`, `order_items.unit_price`, `orders.gateway_fee_amount`/`gateway_fee_fixed_amount`, and `event_rooms.room_type_name_snapshot` are all frozen at transaction time: never recalculate them from current tables, or fiscal history gets rewritten.

**Order self-join:** `orders.linked_order_id` links the membership-fee order (child) to the event order (parent) when the two are purchased together in the same checkout, under the `MEMBERSHIP_PAYMENT_FLOW=sequential` flow. `orders.cascade_parent_id` is another self-join with a different meaning: it records a cross-tree auto-cancellation cascade (e.g. an independent room cancelled together with a ticket), even when the two orders never shared an `order_path`. The cron job and the admin flows both handle parent → cascade-children cancellation.

**Single gadget catalog:** only the global catalog decoupled from events exists (`gadgets`/`gadget_variants`/`gadget_translations`, linked to events/tickets via `event_shop_gadgets`/`ticket_included_gadgets`). The old per-event system (`event_gadgets`/`event_gadget_variants`/`event_gadgets_translations`) was removed (migration `b3d8f1a6c5e2`).

**Refund/residual-credit pattern:** `credit_ledger_entries` remains the only append-only ledger that says how much credit a user actually has (sum of `amount`). Rows are never modified or deleted; an undo is an opposite-sign reversal. `refund_locks` is a separate, transient state: it temporarily locks a user's credit while staff prepares or executes an actual refund, so the same credit doesn't get consumed twice mid-operation. `refund_records`, the old model removed on 2026-08-09, no longer exists: the refund report reads only `CreditLedgerEntry(entry_type='cash_refund')`, with nothing merged in from external history. Since 2026-08-09 (the "deferred fee" spec) every origin entry (`order_cancelled`/`room_reduction`) also carries `gross_remaining` and `fee_pct_pending`: `_draw_from_wallet` (`app/services/credit_service.py`) draws from these origins, cheapest by `fee_pct_pending` first, to work out how much incoming (IN) fee actually needs subtracting on each consumption or refund, rather than just an informational estimate in a note. When a child order is paid in the same gateway transaction as its parent (`gateway_fee_fixed_amount=0.0` on purpose), `_draw_from_wallet` climbs up to the parent via `linked_order_id` to recover the real fixed portion, and marks `gateway_fee_fixed_charged_at` **on the parent** so it can't be claimed twice by a sibling refunded later. Full staff-side flow in `README-REFUNDS_EN.md`.

**Asymmetric IN/OUT gateway fees per gateway:** the 18 `FEE_{STRIPE,PAYPAL,WIRE}_{IN,OUT}_{PERCENT,FIXED,ENABLED}` `AppSetting`s don't cost the same across the three gateways. This is a business fact that the code does not show. Stripe and PayPal withhold their own fee on the money the association receives (a real IN cost, always present), but they have **no real OUT cost for the association** when sending a refund (the recipient absorbs it), so `FEE_STRIPE_OUT_ENABLED`/`FEE_PAYPAL_OUT_ENABLED` are normally kept `False`. Wire transfer works the other way around: no cost to receive (`FEE_WIRE_IN_*` at 0), but a real bank cost to send one (`FEE_WIRE_OUT_ENABLED=True`, with percentage and fixed amount configured). If one of these flags diverges from the others or from the seed default (`init-setup.py`, which sets them all to `'true'` purely for code uniformity), that isn't necessarily a bug to fix: check first whether it's a deliberate business choice.

**Advanced room management pattern (`EventRoom`):** with `booking_mode='internal'` and the advanced module enabled, `event_rooms` takes over from `order_rooms` as the room's "live" entity: it outlives the single order that created it and handles multiple occupants (`event_room_occupants`), invitations/requests (`room_invitations`), ownership transfer (`room_ownership_transfers`), and post-sale changes with economic settlement (`room_date_change_requests`, `room_type_change_requests`, both of which can generate residual credit on a reduction). `order_rooms` is unchanged and stays in use for the `external_email`/`external_link` booking modes.

**RUNTS pattern as an annual fiscal snapshot:** `runts_fiscal_years` acts as the container for the reporting year. While it stays `open`, totals are calculated at runtime from classified `order_items` (via `runts_category_mappings`, with exceptions in `runts_income_overrides`) plus manually entered `runts_expenses`. At closing (`status='closed'`) the totals freeze into `frozen_income_snapshot` and from then on ignore any later corrections to classification or orders, the same principle used for fiscal receipts.

**Polymorphic (non-FK) references:** several tables use a `*_type`/`*_id` pair instead of a direct FK to point at entities of variable type: `credit_ledger_entries.related_request_type`/`related_request_id`, `notifications.related_request_type`/`related_request_id`, `system_logs.target_type`/`target_id` (and, historically, `refund_records.source_type`/`source_id`, before that table was removed on 2026-08-09; see above). There's no DB-level referential constraint on these fields: integrity is enforced only by the application.
