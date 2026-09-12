# ConNet Suite

*[Leggi in italiano](README.md)*

Management portal for non-profit associations (APS) that organize conventions and events, built to cover the whole event lifecycle: member registration, check-in, ticket sales, fiscal receipts and volunteer application management.

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Via Docker (production)](#via-docker-production)
  - [Via venv (local development)](#via-venv-local-development)
- [`.env` configuration](#env-configuration)
- [Initial setup](#initial-setup)
- [DB migrations](#db-migrations)
- [Translations (i18n)](#translations-i18n)
- [Architecture](#architecture)
- [Permission system](#permission-system)
- [Email](#email)
- [Asynchronous job queues (RQ)](#asynchronous-job-queues-rq)
- [Periodic jobs (Cron)](#periodic-jobs-cron)
- [Related guides](#related-guides)
- [Strengths](#strengths)
- [Future developments](#future-developments)
- [Development notes](#development-notes)

---

## Overview

ConNet Suite (Convention Network Suite) is a Flask 3 web application built specifically for the needs of an Italian APS that organizes conventions and events. It manages, in an integrated way:

- **Members** - membership, approval, version history, receipts
- **Ticketing** - online sales with Stripe, PayPal and Bank Transfer
- **Hotel** - room booking integrated into the cart with temporary lock
- **Staff** - roles, permissions, QR code check-in, operational notes
- **Communications** - transactional email, Telegram bot, automatic notifications
- **Volunteers** - public applications, department management, staff selection

---

## Features

### Member Management
- Registration with email verification and 2FA (TOTP app + code via email)
- Versioned membership record - every approved change creates an immutable historical snapshot
- Staff approval flow with resolution, history and justifications
- Memberships with calendar expiry (12/31) or rolling expiry (365 days)
- Public profile with social links, bio and profile photo

### Ticketing and Payments
- Multiple ticket types per event (Standard, VIP, Early Access, etc.)
- Gadgets with variants (size, color) and extra options (packages, services)
- Hotel room booking integrated into the cart with automatic lock
- Discount coupons (percentage or fixed value, nominal or generic, with validity window)
- Membership fee payment flow: **sequential** (membership first, then event) or **unified** (all together)
- Stripe and PayPal webhooks with cryptographic signature verification
- Cancellations with automatic waiting list and real-time promotion

### Fiscal Receipts
- Automatic PDF generation upon payment (WeasyPrint)
- Issuer data frozen at the moment of issuance (immutable)
- Yearly progressive numbering, cancellation with reason tracking
- Automatically attached to the payment confirmation email

### Admin and Staff Area
- Dashboard with real-time statistics
- QR check-in scanner reading profile data, badge and staff notes
- Coupon management, manual transactions, on-site POS
- Sales reports, revenue statistics per gateway
- Mass communications via Telegram and email
- Inline HTML editor for email templates (admin)

### Attendee Badges
- Configurable badge templates with a visual drag & drop editor (live canvas + Pillow preview at 600 DPI)
- Editor with a layers panel (select/reorder/lock/hide each element even when covered on canvas), zoom with rulers, configurable grid and persistent draggable guides Photoshop-style, independent snap for grid/guides/objects, rectangle selection, context menu, alignment and uniform distribution between elements
- Supported elements: photo, dynamic/static text, QR code, shapes, layer images, dynamic "Ticket Tier" field (configurable code per ticket - e.g. T/S/SS/EX - auto-filled only at ticket creation from the sequence in Global Settings, always manually editable)
- Custom fonts for printing: TTF/OTF upload, applied in the Pillow render at 600 DPI
- Final render at 600 DPI, CR80 landscape format (85.6 × 54 mm, compatible with card printers)
- Assignment of different templates for each ticket type
- Badge purchase and customization by the user (photo, free text fields)
- Badge QR scanner with identity verification and data display at check-in
- Export for print shops: ZIP of already-composed badges (background embedded in each PNG) or Excel Data in ZIP (CSV + user photos + backgrounds + QR codes, for those who compose badges externally)

### In-app notifications
- Bell in the navbar (desktop and mobile) with counter, dropdown of the last 10 notifications and automatic polling every 45s
- Personal notifications (orders, membership) and staff broadcasts by permission (new revenue, queued requests, security alerts)
- Always in addition to the existing email/Telegram channels, never a replacement - generic, reusable model requiring no migrations for new events

### Advanced room management (self-service)
- Room booking in the cart with temporary lock, three external management modes (internal, hotel email, external booking engine link) and waiting list with automatic promotion
- After booking, occupants can self-manage the room via the Telegram bot: invitations, ownership transfer, date/type change requests, guest removal - with staff lock (`self_service_locked`) and per-event activation flag
- Transfer, cancellation, date change and type change may require staff approval before execution, configurable per event (`EventRoomSettings.*_requires_staff`), with a day-threshold from the event that forces staff queuing regardless; reductions (fewer nights/cheaper type), on the other hand, apply immediately and the resulting adjustment is credited immediately as residual user credit

### Credit and refunds
- Single append-only ledger (`CreditLedgerEntry`) of every credit movement for the user, regardless of its origin (order cancellation, room reduction, gateway chargeback, adjustments, etc.) - not distinguished by order type; the actual cash refund (bank transfer/cash/chargeback) is a `cash_refund` entry of the same ledger, aggregated per user in the refund queue with a filterable historical report
- User residual credit system (append-only ledger) with IBAN/PayPal refund preference saved on the profile, netting of inbound/outbound gateway fees
- Using residual credit to cover an adjustment (ticket tier change, room change) is always an optional user choice ("Use credit" checkbox, live preview of the total due) explicitly confirmed on a summary page (`choose_payment_method`, same layout as the cart's `checkout_payment`) before finalizing - never an automatic, silent charge; the credit is applied only upon confirmation, not when the adjustment request is created

### RUNTS reporting
- Dedicated module for the annual fiscal reporting required by the Registro Unico Nazionale del Terzo Settore (Modello D lines, category mapping, revenue overrides, expenses, fiscal years with related supplements)

### Tree-structured Telegram bot
- Dynamic navigation menu configurable from the admin panel (commands that appear/disappear at runtime based on user state), in addition to static commands (profile, orders, ticket, room)

### Volunteer Applications
- Public page `/join-us` with a clickable department grid and descriptive modal
- Application form with email/Telegram validation, anti-spam (honeypot + rate limit)
- 19 predefined departments, editable and drag-and-drop reorderable
- Admin management: staff notes, attachments, application statuses, data editing
- Confirmation email to the applicant and staff notification

### Professional Applications (Dealer's Den)
- Public application form for exhibitors and dealers
- Admin management with staff notes, statuses and communication

### Panel / Entertainment Applications
- Public form to propose panels, workshops and internal events
- Admin management with staff notes, statuses and communication

### Internationalization
- Bilingual IT/EN interface via Flask-Babel
- Per-user, per-session, per-browser language preference
- All emails sent in the recipient's preferred language

### SEO
- Meta title/description/OG-Twitter/keywords customizable per page (fixed pages, Custom Pages, event sub-pages, user profile template), with variables such as `{Nome sito}`/`{Titolo pagina}` and multilingual support - dedicated editor in Admin
- XML sitemaps generated from the DB (pages, events, public profiles), with automatic exclusion of pages set to `noindex`/manual canonical
- robots.txt, automatic hreflang/canonical, JSON-LD structured data (Organization + Event), `llms.txt` for citability by AI assistants

---

## Tech stack

| Component | Technology |
|-----------|-----------|
| Backend | Python 3.11, Flask 3, Gunicorn (gthread) |
| ORM / DB | SQLAlchemy 2, Flask-Migrate (Alembic), MySQL 8+ |
| Cache | Redis 7, Flask-Caching |
| Asynchronous job queues | RQ (dedicated Docker worker, `high`/`low` queues), rq-dashboard |
| Auth | Flask-Login, TOTP 2FA (pyotp), CSRF (Flask-WTF) |
| Payments | Stripe SDK 15, PayPal REST API v2 |
| Email | Flask-Mail (SMTP) / Gmail API OAuth2 |
| PDF | WeasyPrint 69 (Cairo, Pango, HarfBuzz) |
| Images / Badges | Pillow 12 - render at 600 DPI, CR80 format |
| QR code | qrcode (server-side), QRCode.js + html5-qrcode (client) |
| Internationalization | Flask-Babel (it/en) |
| CSS Framework | Bootstrap 5.3, Bootstrap Icons 1.11, Flag Icons 6.6 |
| JS - editor | Monaco Editor 0.45 (admin file editor), TinyMCE 6.8 (WYSIWYG) |
| JS - UI | Cropper.js 1.5 (photo), Chart.js (charts), SortableJS (drag & drop) |
| JS - phone | intl-tel-input 18 |
| Messaging | Telegram Bot API (direct HTTP) |
| Rate limiting | Flask-Limiter |
| Container | Docker, Docker Compose, willfarrell/autoheal |

> Full frontend stack: [`README-TECH-STACK_EN.md`](README-TECH-STACK_EN.md)

---

## Prerequisites

### Production (Docker)
- Docker Engine 24+
- Docker Compose v2
- MySQL/MariaDB 10.6+ reachable from the container

### Local development (venv)
- Python 3.11+
- System libraries: `cairo pango gdk-pixbuf2 libffi`

```bash
# Fedora/RHEL
dnf install cairo pango gdk-pixbuf2 libffi gcc python3-devel cairo-devel pango-devel gdk-pixbuf2-devel libffi-devel

# Debian/Ubuntu
apt install libcairo2 libpango-1.0-0 libpangoft2-1.0-0 libharfbuzz0b libffi-dev libjpeg-dev libopenjp2-7-dev zlib1g-dev
```

---

## Installation

### Via Docker (production)

```bash
# Clone the repository
git clone <repository-url>
cd <repository-folder>

# Create the .env file from the template
cp .env.example .env
# → Edit .env with your real values

# Start (web + RQ worker + redis + autoheal)
docker compose up -d --build

# Initial setup (first time only)
docker exec connet_web python init-setup.py
docker exec connet_web python upgrade-db.py
```

### Via venv (local development)

```bash
cd connet-suite
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt

# Create .env in the project root (one folder up)
cp ../.env.example ../.env
# → Edit ../.env

python run.py   # debug=True, port 5000
```

For the Docker development workflow:

```bash
# Use the dedicated development compose (exposes port 5000)
docker compose -f docker-compose.svil.yml up -d --build
```

---

## `.env` configuration

Copy `.env.example` to `.env` and fill in the values. The required variables are:

| Variable | Notes |
|-----------|------|
| `SECRET_KEY` | Session cryptographic key - generate with `secrets.token_hex(32)` |
| `BASE_URL` | Public app URL (e.g. `https://reg.tuodominio.it`) |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | MySQL connection |
| `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP (ignored if Gmail API is active) |
| `MAIL_SALES` | Email that receives critical alerts (cancellations, refunds) |
| `MAIL_LOGS` | Email dedicated to error/crash/log reports (e.g. cron Task 9 - failed GDPR cleanup); if not configured at runtime (AppSetting) falls back to `MAIL_SALES` |

Relevant optional variables:

| Variable | Default | Notes |
|-----------|---------|------|
| `DEBUG` | `False` | `True` enables Flask debug mode (the cache is always Redis regardless of `DEBUG`) |
| `SAVE_FILE_LOGS` | `False` | Writes logs to file (required for fail2ban) |
| `LOG_EMAILS` | `False` | Logs every email sent (SMTP debug) |
| `MAIL_USE_GMAIL_API` | `False` | Enables Gmail API OAuth2 (see README-GMAIL_EN.md) |
| `MEMBERSHIP_EXPIRY_MODE` | `calendar` | `calendar` or `rolling` |
| `MEMBERSHIP_PAYMENT_FLOW` | `sequential` | `sequential` or `unified` |
| `ROOM_LOCK_TIMEOUT` | `15` | Minutes the room stays locked in the cart |

See `.env.example` for the complete documentation of all variables.

---

## Initial setup

To be run **only once** on a new database:

```bash
# 1. Create the tables and apply migrations
python upgrade-db.py

# 2. Seed: roles, permissions, default settings and Join Us departments
python init-setup.py
```

`init-setup.py` is idempotent (uses the `safe_seed` pattern - it never overwrites existing values), so it can be re-run safely after updates that add new permissions or settings.

### Create the first Admin account

Register normally on the portal (`/auth/register`), then from MySQL:

```sql
-- Get your user ID
SELECT id, username FROM users;

-- Assign the Admin role
INSERT INTO users_roles (user_id, role_id)
SELECT <tuo_id>, id FROM roles WHERE name = 'Admin';
```

---

## DB migrations

**Always use `upgrade-db.py`**, never `flask db upgrade` directly.

```bash
python upgrade-db.py
# or inside Docker:
docker exec connet_web python upgrade-db.py
```

The script automatically handles:
- Multiple Alembic heads (automatic merge)
- Missing `alembic_version` row
- Drift between on-disk migrations and DB state
- Seeding of missing `AppSetting`s after the migration

### Common issues

```bash
# Diagnose multiple heads
flask db heads

# Manual merge (only if upgrade-db.py fails)
flask db merge -m "merge heads" HEAD1 HEAD2
python upgrade-db.py
```

---

## Translations (i18n)

The **mandatory** flow after every change to `_()` strings:

```bash
# 1. Extract new strings
pybabel extract -F babel.cfg -k _ -o messages.pot .

# 2. Update .po files (does not overwrite existing translations)
pybabel update -i messages.pot -d app/translations

# 3. Add the missing English translations in:
#    app/translations/en/LC_MESSAGES/messages.po

# 4. Remove any "#, fuzzy" flags from entries with a valid translation
#    (fuzzy entries are excluded from compilation!)

# 5. Compile - MANDATORY before deploy
pybabel compile -d app/translations
```

Inside Docker:

```bash
docker exec connet_web bash -c "
  pybabel extract -F babel.cfg -k _ -o messages.pot . &&
  pybabel update -i messages.pot -d app/translations &&
  pybabel compile -d app/translations
"
```

> ⚠️ The compiled `.mo` file is **not tracked in git** (`.gitignore`). It must be recompiled on every deploy or after every pull that modifies `.po`.

---

## Architecture

### Directory structure

```
<repository-folder>/
├── connet-suite/                # Flask source
│   ├── app/
│   │   ├── __init__.py          # App factory, middleware, context processors
│   │   ├── models/              # SQLAlchemy models, one file per domain (user, event,
│   │   │                        #   order, room, finance, runts, applications, cms, etc.)
│   │   ├── services/            # Business logic, one file per domain (settings, credit,
│   │   │                        #   inventory, receipt, coupon, membership, order, etc.);
│   │   │                        #   bulk_jobs_service.py = secure bulk jobs (badge/RUNTS ZIP export)
│   │   ├── email_service.py     # Email sending (SMTP + Gmail API), enqueued on the RQ queue
│   │   ├── telegram_service.py  # Telegram bot
│   │   ├── payments.py          # StripeService, PayPalService
│   │   ├── cron.py              # Periodic jobs
│   │   ├── jobs.py              # RQ queues (high/low), job_context decorator
│   │   ├── badge_renderer.py    # Badge rendering with Pillow at 600 DPI
│   │   ├── blueprints/
│   │   │   ├── auth.py          # /auth - login, registration, 2FA
│   │   │   ├── user.py          # /user - profile, preferences, security
│   │   │   ├── shop.py          # / - public storefront
│   │   │   ├── volunteer.py     # /join-us - volunteer applications
│   │   │   ├── dealer.py        # /dealer-den - Dealer's Den applications
│   │   │   ├── panel.py         # /panel - Panel/Entertainment applications
│   │   │   ├── geo.py           # /api/geo - address autocomplete
│   │   │   ├── notifications.py # /notifications - in-app notifications
│   │   │   ├── telegram.py      # /telegram - bot webhook, account linking
│   │   │   ├── portal/
│   │   │   │   ├── portal_checkout.py   # /orders - checkout and payment
│   │   │   │   ├── portal_orders.py     # /orders - history and cancellations
│   │   │   │   ├── portal_tickets.py    # /tickets - tickets and badges
│   │   │   │   ├── portal_rooms.py      # /rooms - self-service room bookings
│   │   │   │   └── portal_webhooks.py   # Stripe and PayPal webhooks
│   │   │   └── admin/
│   │   │       ├── __init__.py   # ACL before_request, audit log, submodule imports
│   │   │       ├── dashboard.py  # statistics, QR scanner
│   │   │       ├── events.py     # events, badge template editor
│   │   │       ├── users.py      # member management
│   │   │       ├── orders.py     # orders and receipts
│   │   │       ├── finance.py    # finance, POS, coupons
│   │   │       ├── settings.py   # settings, file editor
│   │   │       ├── communications.py  # email/Telegram broadcast ('low' RQ queue)
│   │   │       ├── jobs.py       # bulk job status/download (permission + ownership)
│   │   │       ├── volunteers.py # volunteer applications
│   │   │       ├── dealers.py    # Dealer's Den applications
│   │   │       ├── panels.py     # Panel/Entertainment applications
│   │   │       ├── gadgets.py    # gadget catalog
│   │   │       ├── hero_carousel.py  # homepage carousel
│   │   │       ├── home_content.py   # homepage CMS content blocks
│   │   │       ├── locations.py  # event locations/venues
│   │   │       ├── runts.py      # RUNTS reporting
│   │   │       ├── seo.py        # per-page SEO meta tags
│   │   │       ├── telegram_menu.py  # Telegram bot command tree editor
│   │   │       └── audit.py      # staff operation log
│   │   ├── templates/           # Jinja2 - base.html + subfolders
│   │   ├── static/              # CSS, JS, images
│   │   └── translations/        # Flask-Babel (.po + .mo)
│   ├── migrations/              # Alembic
│   ├── run.py                   # Dev entry point
│   ├── rq_worker.py             # RQ worker process entry point (high/low queues)
│   ├── config.py                # Reads .env
│   ├── upgrade-db.py            # Safe migration
│   └── init-setup.py            # Seed roles, permissions, settings
├── credentials/                 # Gmail credentials.json + token.json (gitignored)
├── logs/                        # Application logs (gitignored)
├── .env                         # Local configuration (gitignored)
├── .env.example                 # Configuration template
├── docker-compose.yml           # Production
├── docker-compose.svil.yml      # Development
├── README_EN.md                    # This file (Italian)
├── README-DATABASE_EN.md           # Full database schema
├── README-TELEGRAM_EN.md           # Telegram bot configuration
├── README-GMAIL_EN.md              # Gmail API OAuth2
├── README-NOTIFICATIONS_EN.md          # In-app notification system
├── README-ROOMS_EN.md             # Room booking and self-service
├── README-REFUNDS_EN.md           # Refund tracking
├── README-TECH-STACK_EN.md         # Frontend/backend tech stack
├── README-GDPR_EN.md               # GDPR anonymization (right to erasure)
├── README-COOKIES_EN.md            # Granular per-category cookie consent
└── README-SEO_EN.md                # Per-page meta tags, sitemap, robots.txt, structured data, llms.txt
```

### Three-tier configuration

| Layer | Where | Purpose |
|---------|------|-------|
| **`.env`** | File on disk | Infrastructure credentials, secrets, base URL |
| **`AppSetting` (DB)** | MySQL table | Runtime settings editable by admins (email sender, timeouts, IBAN, etc.) |
| **`UserProfile.preferences_*`** | User profile | Per-user overrides (language, timezone, date format) |

Cascading lookup priority: `UserProfile.preferences` → `AppSetting` (Redis cache, 300s) → `Config` defaults → hardcoded fallback.

### MySQL connection pool

The pool is configured with `pool_pre_ping=True` and `pool_recycle=120s` to tolerate MySQL servers with a low `wait_timeout` (e.g. 180s). Parameters in `config.py → SQLALCHEMY_ENGINE_OPTIONS`.

---

## Permission system

Two distinct levels:

1. **Permissions** - atomic slugs (e.g. `admin.all`, `event.checkin`, `finance.refund`, `volunteer.manage`)
2. **Roles** - bundles of permissions assignable to users (Admin, Direttivo, Cassa, Check-in, Security, etc.)

The `admin.all` permission is a **global bypass** - `User.has_permission()` always returns `True`.

In blueprints, use the decorators:

```python
from app.utils.decorators import permission_required, staff_required

@permission_required('event.checkin')   # Specific permission
@staff_required                         # Any staff role
```

The `/admin` area has a global `before_request` that requires `is_admin_or_staff()`. Exception: `admin.badge_security_scan` is public by design.

To add a new permission:
1. Add it to `PERMISSIONS` in `init-setup.py`
2. Assign it to roles in `ROLES` in `init-setup.py`
3. Re-run `python init-setup.py` (idempotent)

---

## Email

### SMTP mode (default)

Configured via `.env` (`MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`).
Supports STARTTLS (port 587) and SSL (port 465) - auto-detected if not specified.

### Gmail API mode (Google Workspace)

For Gmail/Workspace accounts that do not support SMTP with a standard password.

Activation: admin panel → Settings → `MAIL_USE_GMAIL_API = True`

Requires `credentials.json` and `token.json` in `credentials/`.
→ See **README-GMAIL_EN.md** for the complete guide.

### Email language

All emails are sent in the **recipient's preferred language** via `force_locale()`. The system uses `send_email_to_user(user, subject_fn, ...)` with a lambda to ensure `_()` strings are evaluated in the correct locale, not the locale of whoever triggered the action.

---

## Asynchronous job queues (RQ)

CPU-intensive operations (email sending, bulk exports) no longer run synchronously in the Gunicorn web process: they go through a [Python-RQ](https://python-rq.org/) queue on Redis, consumed by a dedicated Docker worker process (`rq_worker.py`), separate from `web`.

| Queue | Task | Retry | Notes |
|---|---|---|---|
| `high` | Single email sending (`send_email`), post-payment receipt, ticket confirmation | 3 attempts, backoff (10s/30s/60s) | Staff alert via Telegram on final failure (never on an intermediate attempt) |
| `low` | Email/Telegram broadcast, badge ZIP export, RUNTS PDF export | 1 attempt (bulk export), none (broadcast) | Bulk export: in-app notification to the requester upon completion |

**Bulk export security** (badge ZIP, RUNTS): the routes `/admin/jobs/<id>/status` and `/admin/jobs/<id>/download` verify BOTH the original route's permission AND that the job belongs to whoever requested it (`job.meta['requested_by_user_id'] == current_user.id`) - another admin with the same permission cannot download a colleague's export. Output files are outside `static/` (never reachable via direct URL), automatically cleaned up after 2h by a cron task.

**Deliberately out of scope**: user receipt/ticket download (already cached on disk, remain synchronous), single badge previews in the template editor (must remain instant), GDPR export/anonymization (irreversible atomic transaction, not a bulk export).

Useful commands:

```bash
docker logs -f connet_worker              # RQ worker log
docker exec connet_web python -c "from app.jobs import job_queues; print(job_queues.high.count, job_queues.low.count)"  # queued jobs
```

The read-only `rq-dashboard` is mounted at `/admin/jobs/dashboard`, behind the `system.jobs_monitor` permission (Admin/Direttivo).

Full design (rationale, invariants, security): [`docs/superpowers/specs/2026-09-07-async-job-queue-rq-design.md`](docs/superpowers/specs/2026-09-07-async-job-queue-rq-design.md).

---

## Periodic jobs (Cron)

The `cron.py` file contains `run_super_cron()` with 9 tasks:

| Task | Function |
|------|----------|
| 1 | Telegram invitation to approved members (48h after registration) |
| 2 | Onboarding reminders for profiles in `draft` state (1 day and 7 days) |
| 3 | Abandoned cart reminders (after 24h) |
| 4 | Payment reminders for pending orders (thresholds per method: Stripe 24h/48h, Bank Transfer 3 days/deadline-2 days) |
| 5 | Automatic cancellation of expired orders + promotion from the waiting list |
| 6 | Sending room structure to external locations (configurable batch/interval, safety net) |
| 7 | Room cutoff reminders (free/missing slots) |
| 8 | Cleanup of `instance/job_outputs/` (RQ bulk export files older than the TTL, 2h - they contain personal data, nothing deletes them except this task) |
| 9 | Retry of pending GDPR physical deletion (`GdprErasureRequest.pending_physical_cleanup`, see GDPR section below) - if the failure persists even after the retry, alerts staff (`send_staff_alert`, email+Telegram) |

All thresholds are in hours or days (min 24h), so **an hourly run is more than sufficient**.

**Execution**: does not depend on a cron external to the container (host crontab, unversioned, invisible to `docker ps`). `run_super_cron()` runs as a self-rescheduling RQ job: `app.cron.scheduled_cron_job` (fixed job `super_cron_recurring`) runs the cron and, in a `finally` block, enqueues its own next occurrence one hour later - so an unexpected crash does not break the chain. Triggered only once at worker startup (`rq_worker.py::_seed_recurring_cron_if_missing`, idempotent across restarts via `Job.exists()`) and moved from the `low` queue at the scheduled time by RQ's native scheduler thread (`Worker.work(with_scheduler=True)`, no additional dependency - no `rq-scheduler`, which requires `rq>=2`, incompatible with the version pinned in this project).

### One-off backfill script (event assignment to historical manual transactions)

`app/backfill_event_transactions.py` assigns an `event_id` to historical manual POS transactions (created with `create_manual_transaction` / `stripe_pos_check_status`, recognizable by the marker in `admin_notes`) whose creation date falls within the time window of a SINGLE event. It never touches orders without that marker (e.g. membership fee purchases from the regular checkout, even with `event_id=None` in the same window).

By default it runs in **dry-run** mode (no writes, only an on-screen report); the `--apply` flag is required to actually write to the database:

```bash
docker exec connet_web python -m app.backfill_event_transactions            # dry-run, report only
docker exec connet_web python -m app.backfill_event_transactions --apply    # applies the assignments
```

It must be run **ONLY ONCE** in the lifetime of the project, and **never re-run** after a staff member has manually reassigned an order's event via the "Reassign Event" action in the admin order detail page. After a manual reassignment, `event_id IS NULL` no longer uniquely means "never assigned": it can also mean "a staff member deliberately set the order back to Generic". Re-running the script would silently overwrite that choice.

---

## Related guides

| File | Content |
|------|---------|
| [`README-DATABASE_EN.md`](README-DATABASE_EN.md) | Complete schema of all tables with fields, types and relations |
| [`README-TELEGRAM_EN.md`](README-TELEGRAM_EN.md) | Telegram bot configuration (webhook, commands, notifications, room self-service tree) |
| [`README-GMAIL_EN.md`](README-GMAIL_EN.md) | Step-by-step guide for Gmail API OAuth2 (Google Workspace) |
| [`README-NOTIFICATIONS_EN.md`](README-NOTIFICATIONS_EN.md) | In-app notification system architecture (bell, polling, covered events) |
| [`README-ROOMS_EN.md`](README-ROOMS_EN.md) | Hotel room booking: management modes, waiting list, post-booking self-service |
| [`README-REFUNDS_EN.md`](README-REFUNDS_EN.md) | Tracking of refunds executed outside the system (orders and rooms), historical report |
| [`README-TECH-STACK_EN.md`](README-TECH-STACK_EN.md) | Complete frontend/backend stack with library versions |
| [`README-GDPR_EN.md`](README-GDPR_EN.md) | GDPR anonymization (right to erasure): purpose, usage, what is deleted/anonymized/kept, log and verification |
| [`README-COOKIES_EN.md`](README-COOKIES_EN.md) | Granular per-category cookie consent: schema, banner/preferences panel, how to add a new tool |
| [`README-SEO_EN.md`](README-SEO_EN.md) | Customizable per-page meta tags, XML sitemap, robots.txt, hreflang/canonical, JSON-LD structured data, `llms.txt`, analytics |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history (SemVer) - current version in [`VERSION`](VERSION) |

---

## Strengths

### Design oriented towards historical correctness
Fiscal receipts freeze issuer data at the moment of issuance (immutable `issuer_data` JSON), and the same principle applies to user profiles: they are versioned, every approved change creates a new snapshot while the historical one remains for audit. `order_items` also freeze prices and descriptions at the moment of purchase.

### Flexible two-level ACL
Atomic permissions + role bundles allow precise configurations: a "Cassa" operator can create transactions but not approve bank transfers; a "Check-in" operator can read data at the gate but not access finances. The `admin.all` permission is the only total bypass.

### Robust MySQL pool
`pool_pre_ping=True` and `pool_recycle=120s` eliminate the `MySQL Connection not available` crash caused by servers with aggressive `wait_timeout` (e.g. 180s), without a perceptible latency increase.

### Smart caching
`SettingsService` reads from Redis (TTL 300s) avoiding a DB query on every request. `set()` updates the cache immediately after the commit, eliminating the race condition.

### Multilingual email by design
`send_email_to_user()` applies `force_locale()` with the recipient user's language - not the language of whoever triggered the action (admin, cron, webhook). Works even without a request context (cron).

### Secure payments
- Stripe webhooks verified with `stripe.Webhook.construct_event` and endpoint signature
- PayPal webhooks verified with `/v1/notifications/verify-webhook-signature` + amount cross-check
- Total recomputed server-side - the client price is never trusted
- Unique transaction ID to prevent replay attacks

### Integrated volunteer applications
Public `/join-us` section with 19 departments, form with anti-spam (honeypot + rate limit), complete admin management (notes, attachments, statuses, department CRUD with images), hero text editable without a deploy.

### End-to-end GDPR compliance
Access to a user's personal data by a staff member without `user.manage` requires a recorded justification (`gdpr_access_reason`, logged in `SystemLog`). The right to erasure (art. 17) is handled with selective anonymization - not a plain `DELETE` - that preserves orders/receipts/credit for legal obligation, regenerates public event snapshots where the person appeared, and maintains a separate, restricted-access registry to retrieve the fiscal records of anonymized individuals. See **`README-GDPR_EN.md`**.

---

## Future developments

The following developments are planned or under evaluation:

### Event features
- **Early Arrive / Late Leave** - booking option for early arrival or late departure
- **Membership expiry notification during the event** - alert if the user's membership expires before the end of the purchased event
- **Ticket exchange between accounts** - ticket transfer from one user to another with tracking
- **Say which room you're in and with whom** - room booking integration with the public profile

### Finance
- **Receipts with separate VAT** - distinguish VAT-liable items (gadgets/merchandise) from exempt ones (tickets, membership fee) on PDF receipts
- **Advanced nosecount** - attendee count by type with export

### Badge Management
- **Purchase additional badges from the ticket page** - free or paid additional badge directly from `/tickets/badges/`

### System
- **Dashboard access for all staff roles** - some roles cannot see dashboard statistics
- **Profile not translated** - check and fix non-internationalized profile sections

---

## Development notes

### Payment testing (Sandbox)

**Stripe:** use one of the test cards listed in the [official Stripe documentation](https://docs.stripe.com/testing) (e.g. `4242 4242 4242 4242`, any future expiry, any CVC and ZIP).

**PayPal Sandbox:** create a personal sandbox account from the [PayPal Developer Dashboard](https://developer.paypal.com/dashboard/accounts) and use its credentials to log in during testing.

### Automated tests (pytest) - development and test DB coincide

In this environment `connet_svil_test` **is the same database (and the same Redis) used by the app in development**, not a separate instance. `test/conftest.py` takes a complete DB snapshot at the start of the pytest session and restores it exactly at the end (even if a test fails) - so rows created during tests do not survive, but the **`AppSetting` Redis cache** is explicitly invalidated after the restore for exactly this reason: without that invalidation, a value written by a test during the run (e.g. a gateway fee) would remain cached for up to an hour after the suite finished, out of sync with the just-restored DB, without showing up anywhere in the admin UI (which always reads directly from the DB). If other in-process/Redis caches read by `SettingsService` or similar are added in the future, they must be invalidated at the same point (`_db_snapshot_and_restore` in `conftest.py`) - otherwise running the suite while someone is using the development app can temporarily show calculations (e.g. refund fees) based on values different from those actually set.

The test app is created with `create_app(config_class=TestConfig)` (`TestConfig(Config)` defined in `conftest.py`, with `TESTING = True` and `MAIL_SUPPRESS_SEND = True` as class attributes) - **not** by setting `application.config['TESTING'] = True` after `create_app()`: Flask-Mail decides whether to suppress actual sending (`MAIL_SUPPRESS_SEND`, defaulting to `app.testing`) at the moment `mail.init_app(app)` runs, inside `create_app()` itself - setting it afterwards is too late and the suite ends up attempting a real SMTP send with the `.env` credentials, failing with `535 5.7.8 Error: authentication failed` (real bug, fixed 2026-08-30). Any new Flask extension that reads `app.testing`/`app.config['TESTING']` in its own `init_app()` must be checked against the same criterion.

### Automated tests (pytest) - filesystem storage isolation

In addition to the DB (see above), mutable files written at runtime (uploads, generated receipts/tickets, GDPR attachments, exports) are also isolated between the pytest suite and the development environment. All application code that writes/reads this kind of content goes through `storage_path()` (`app/utils/storage.py`) instead of composing paths directly on `current_app.root_path`. `storage_path()` resolves under `current_app.config['STORAGE_ROOT']` when set, otherwise falls back to `current_app.root_path` (identical behavior to before the helper was introduced). `Config.STORAGE_ROOT` reads from the `STORAGE_ROOT` environment variable at class-definition time (default `None`); `TestConfig`, defined in `test/conftest.py`, sets it explicitly to `app/private_test_storage/` (gitignored folder, recreated from scratch at every pytest session by a session-scoped fixture) - the suite never touches real files from the development environment, and vice versa.

Caution: only the destination of `storage_path()` changes, not Flask's `static_folder`, so files written by application code under the isolated `STORAGE_ROOT` during tests are **not** reachable via the `/static/...` route, which always serves from the real tree (`root_path`) - a test doing `GET /static/uploads/...` on a file just written by the app would fail not due to a bug, but due to this architectural boundary.

`test/conftest.py` sets `os.environ['STORAGE_ROOT']` at the top of the file, **before** importing `app` - same reason and same caution already documented above for `DB_NAME`: `Config.STORAGE_ROOT` reads from `os.environ` at class-definition time, so any secondary app created with the default `Config` instead of `TestConfig` (`run_super_cron()`, `init-setup.py::setup_database()`, the `csrf_app` fixture in `test_security_boundaries.py`, …) must find the environment variable already set, or it falls back to `current_app.root_path` even though it still points to the test DB - real bug found during final verification, along with a state leak between tests in `test_storage_path.py` (a test that dirtied `STORAGE_ROOT` without restoring it at the end). `TestConfig.STORAGE_ROOT` further down in the same file reads that same `os.environ['STORAGE_ROOT']` instead of recomputing the path from scratch, so identity between the two is guaranteed by construction. `app/services/bulk_jobs_service.py` (`instance/job_outputs/`, used by the badge ZIP and RUNTS export) resolves the same way onto `STORAGE_ROOT` when set: it is a tree distinct from `root_path` (`current_app.instance_path` is a sibling, not nested), so it was not already covered by `storage_path()` and must be checked inline with the same one-liner pattern. Details: `docs/superpowers/specs/2026-09-07-test-storage-isolation-design.md`.

### MySQL credentials for development

The dev container mounts the DB via `host.docker.internal`. The `mysql-test.py` file in the project root (not committed) contains the local development credentials - never commit it.

### Useful Docker commands

```bash
# Enter the container
docker exec -it connet_web bash

# Real-time application log
docker logs -f connet_web

# Restart without rebuild (loads new Python files)
docker compose -f docker-compose.svil.yml up -d

# Full rebuild (updates Python dependencies)
docker compose -f docker-compose.svil.yml up -d --build

# Run the cron manually
docker exec connet_web python3 -c "from app.cron import run_super_cron; run_super_cron()"

# Compile translations
docker exec connet_web pybabel compile -d app/translations
```

### Rename legacy namespace → `connect-suite`/`connect_*` (08/09/2026)

Applied **only on this development environment** following the rename of the GitHub repository. Production remains on the old legacy names (container, folder and Docker network with the previous prefix) until the same change is applied there as well.

To replicate in production:

1. `git pull` on the branch that includes the rename commit (see CHANGELOG 1.4.1).
2. `docker compose down` (container/network names change: a simple restart is not enough).
3. Verify there is no orphaned Docker network with the same subnet (`docker network ls` - in development the legacy network (172.31.0.0/24) had to be removed manually with `docker network rm` before Compose could recreate `portale_connect_net` on the same subnet).
4. `docker compose up -d --build`.
5. Verify `docker ps` (new `connect_*` names, all `healthy`) and re-run the pytest suite.

Notes:
- The Redis volume (`<project>_redis_data`) **is not affected**: its name derives from the repository root folder (`portale`/whichever one was chosen on the server), not from the application namespace.
- The database name (`connect_suite_dev_test` for tests, `connect_suite_db` in production) **was not touched** in this rename - it's a separate decision, to be evaluated on its own if aligning that too is desired.

### Rename namespace → `comnet-suite`/`comnet_*` (12/09/2026)

The product name changed from "Connect Suite" to "ComNet Suite" (Community Network Suite), and the technical namespace was aligned accordingly. Applied the same day both in development and in **production** (09/12/2026): unlike the previous rename, production here had been stuck 3 weeks behind (never updated since the WildOut→Connect Suite rename), so applying this one also meant catching up the entire development backlog in one pass - a full DB backup before any change, and manual migration of real data not tracked by git (uploads, GDPR archives, Gmail credentials) from the old `wildout-portal/` folder (never renamed before) into the new `comnet-suite/`, verified byte-for-byte before removing the source.

To replicate in production:

1. `git pull` on the branch that includes the rename commit.
2. `docker compose down` (container/network names change: a plain restart is not enough).
3. Check for no orphaned Docker network on the same subnet (`docker network ls` - `docker network rm` may be needed on the old `portale_connect_net` before Compose can recreate `portale_comnet_net` on the same subnet).
4. `docker compose up -d --build`.
5. Check `docker ps` (new `comnet_*` names, all `healthy`) and re-run the pytest suite.

Notes:
- The Redis volume (`<project>_redis_data`) **is not affected**, same reason as the previous rename.
- The database name (`connect_suite_dev_test`/`connect_suite_db`/`connect_suite_user`) **was not touched** in this rename - same decision to defer it, already made in the previous rename.

### Rename namespace → `connet-suite`/`connet_*` (12/09/2026, correction)

The previous rename to "ComNet Suite" (Community Network Suite) was corrected the same day: the right name is **ConNet Suite**, standing for "Convention Network Suite" (a better fit for what the project actually does - managing conventions and events). Applied the same day both in development and in production, same procedure as the previous rename.

To replicate in production:

1. `git pull` on the branch that includes the correction commit.
2. `docker compose down`.
3. Check for no orphaned Docker network on the same subnet (`docker network rm` on the old `portale_comnet_net` before Compose can recreate `portale_connet_net`).
4. `docker compose up -d --build`.
5. Check `docker ps` (new `connet_*` names, all `healthy`).
6. **Warning**: as already happened in the wildout-portal→comnet-suite step, a `git pull`/`reset` only moves files TRACKED by git - real data not tracked by git (`static/uploads`, `static/snapshots`, `private_gdpr_archives`, `credentials/`) stays in the old `comnet-suite/` folder and must be migrated manually (`rsync` + `diff -rq` verification before removing the source) before the rebuild.

Notes:
- The Redis volume **is not affected**.
- The database name was initially not touched in this rename - aligned right after, see next section.
- GitHub repository renamed again `ComNet-Suite_repo` → `ConNet-Suite_repo` (back to the original name).

### Database rename (09/12/2026)

Unlike the previous renames (where the database name was deliberately left unchanged), it was aligned too this time, on explicit request: MySQL schema/user `wildout_svil`/`wildout_svil_test` (dev/test) → `connet_svil`/`connet_svil_test`, `wildout_reg` (production) → `connet_reg`. Procedure followed in both environments: full backup, creation of the new schema and new user (freshly generated password, never reusing the old one), data copy with `mysqldump | mysql` (verified with table count and row counts on the main tables), `DB_NAME`/`DB_USER`/`DB_PASSWORD` updated in `.env`, containers recreated. In production the app was stopped (`docker compose stop web worker`) before the copy to avoid losing writes during the cutover. The old schemas/user (`wildout_svil`/`wildout_svil_test`/`wildout_reg`) were kept as a safety net for a few hours, then dropped (`DROP DATABASE`/`DROP USER`) once both environments were verified working correctly on the new schemas (full pytest suite green in development, health check + unchanged order/user counts in production).

### Minimum DB permissions

```sql
CREATE USER 'connet_reg'@'172.%' IDENTIFIED BY 'PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP,
      INDEX, REFERENCES, CREATE VIEW, SHOW VIEW, TRIGGER,
      LOCK TABLES, DELETE HISTORY ON connet_reg.* TO 'connet_reg'@'172.%';
FLUSH PRIVILEGES;
```
