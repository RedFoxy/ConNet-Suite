# ConNet Suite

*[Leggi in italiano](README.md)*

Management portal for non-profit associations (APS) that organize conventions and events. It covers member registration, check-in, ticket sales, fiscal receipts and volunteer applications.

<a href="https://paypal.me/redfoxydarrest" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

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

ConNet Suite (Convention Network Suite) is a Flask 3 web application written for an Italian APS that organizes conventions and events. It manages:

- Members: membership, approval, version history, receipts
- Ticketing: online sales with Stripe, PayPal and Bank Transfer
- Hotel: room booking integrated into the cart with temporary lock
- Staff: roles, permissions, QR code check-in, operational notes
- Communications: transactional email, Telegram bot, automatic notifications
- Volunteers: public applications, department management, staff selection

---

## Features

### Member management
- Registration with email verification and 2FA (TOTP app + code via email)
- Versioned membership record: every approved change creates an immutable historical snapshot
- Staff approval flow with resolution, history and justifications
- Memberships with calendar expiry (12/31) or rolling expiry (365 days)
- Public profile with social links, bio and profile photo
- Past events' participants page served from a saved copy (`static/snapshots/events/<year>/<id>/<lang>.html`). The photos it shows (avatar, fursuit, badge photo) are copied into `img/` next to it and the page points to the copies, so it stays as it was even if the user changes or removes the photo. Regenerating the copy deletes images no longer shown; GDPR anonymisation deletes the copies of that person's photos (`remove_user_snapshot_images`)

### Ticketing and payments
- Multiple ticket types per event (Standard, VIP, Early Access, etc.)
- Per-event custom buttons (General tab, tables `event_link_buttons`/`event_link_button_translations`): IT/EN text, link (`safe_link_url`), open in new tab, Bootstrap Icons icon, optional background/border/text/icon colors (empty = standard style), sortable and can be disabled; shown in the header of the event page and its subpages after Who's Attending / Rooms / Schedule
- Per-event registration opening (`Event.registration_opens_at`, General tab; empty = already open): before that date the event cart (`event_save_cart`) and checkout (`process_payment`) are blocked with a message showing the opening date in the user's timezone; bypass for staff and the `system.bypass_lock` permission (same as the global lock). POS and add-on purchases by existing paid ticket holders are not affected; per-ticket `available_from` still applies. Event page shows a dd:hh:mm:ss countdown instead of the purchase button (reloads at zero); home and events list show the opening countdown instead of the check-in one
- Gadgets with variants (size, color) and extra options (packages, services)
- Hotel room booking integrated into the cart with automatic lock
- Discount coupons (percentage or fixed value, nominal or generic, with validity window); "Ticket Upgrade" coupons that move the ticket to a higher tier at the original price: the included gadgets follow the new tier both in the cart (`sync_cart_ticket_bundle`, required variant chosen in the summary before payment) and on a pending order (variant assigned by staff, who are alerted)
- Membership fee payment flow: sequential (membership first, then event) or unified (all together)
- Stripe and PayPal webhooks with cryptographic signature verification
- Cancellations with automatic waiting list and real-time promotion
- Transfer of an already-paid ticket to another registered user (recipient confirmation, optional per-event staff queue, automatic expiry of undecided requests); see **README-TICKET-TRANSFER_EN.md**
- Infopoint TV: event information screens (rotating screens, schedule, urgent alerts and automatic ones from delays, greetings at check-in and badge scan, offline operation) for Raspberry Pi/Mac mini in kiosk mode; see **README-INFOPOINT_EN.md**

### Fiscal receipts
- Automatic PDF generation upon payment (WeasyPrint)
- Issuer data frozen at the moment of issuance (immutable)
- Yearly progressive numbering, cancellation with reason tracking
- Automatically attached to the payment confirmation email
- Receipt register (`/admin/finance/receipts`) with combinable filters: status, transaction, number (`200/26`, `200/2026` or just `200`), payment date from/to (issue date when there is no payment date), holder first and last name, user username and email; the CSV export applies the same filters

### Admin and staff area
- Dashboard with real-time statistics
- Dashboard quick search: order ID (check-in), membership number (security), receipt code (`200/26` or `200/2026`) or transaction code (Stripe `pi_...`, PayPal order or capture ID, `WIRE-OK-...`; requires `finance.view`), then first/last name, username, email. A receipt or transaction opens the preview of the live receipt of the root order (parent of a single payment), the order detail when the receipt is void or missing, the transaction list when the code matches several payments
- Transaction search (`/admin/finance/transactions`): "Transaction or receipt" field (exact code, partial from 6 characters, PayPal capture from gateway events, receipt code) and transaction code column
- User list (`/admin/users`): Status filter with every profile status (draft, pending, approved, rejected, expelled, resigned), disabled account, GDPR anonymized and no membership number (No ID); also applies to the CSV export
- QR check-in scanner reading profile data, badge and staff notes
- Coupon management, manual transactions, on-site POS
- Sales reports, revenue statistics per gateway
- Mass communications via Telegram and email
- Inline HTML editor for email templates (admin)

### Attendee badges
- Configurable badge templates with a visual drag & drop editor (live canvas + Pillow preview at 600 DPI)
- Editor with a layers panel (select/reorder/lock/hide each element even when covered on canvas), zoom with rulers, configurable grid and persistent draggable guides Photoshop-style, independent snap for grid/guides/objects, rectangle selection, context menu, alignment and uniform distribution between elements
- Supported elements: photo, dynamic/static text, QR code, shapes, layer images, dynamic "Ticket Tier" field (configurable code per ticket, e.g. T/S/SS/EX, auto-filled only at ticket creation from the sequence in Global Settings, always manually editable)
- Custom fonts for printing: TTF/OTF upload, applied in the Pillow render at 600 DPI
- Final render at 600 DPI, CR80 landscape format (85.6 × 54 mm, compatible with card printers)
- Assignment of different templates for each ticket type
- Badge purchase and customization by the user (photo, free text fields)
- Post-sale purchase of an extra fursuit badge directly from the ticket/badge page (`/tickets/badges/<order_uid>`), free or paid depending on the event's configured surcharge (`Event.badge_extra_cost`), tracked as a dedicated order item (`order_kind='extra_badge_fee'`)
- Badge QR scanner with identity verification and data display at check-in
- Export for print shops: ZIP of already-composed badges (background embedded in each PNG) or Excel Data in ZIP (CSV + user photos + backgrounds + QR codes, for those who compose badges externally)

### In-app notifications
- Bell in the navbar (desktop and mobile) with counter, dropdown of the last 10 notifications and automatic polling every 45s
- Personal notifications (orders, membership) and staff broadcasts by permission (new revenue, queued requests, security alerts)
- Added on top of the existing email/Telegram channels without replacing them. Generic model: new events are added without migrations

### Room management (self-service)
- Room booking in the cart with temporary lock, three external management modes (internal, hotel email, external booking engine link) and waiting list with automatic promotion
- After booking, occupants can self-manage the room via the Telegram bot: invitations, ownership transfer, date/type change requests, guest removal; staff lock (`self_service_locked`) and per-event activation flag
- Transfer, cancellation, date change and type change may require staff approval before execution, configurable per event (`EventRoomSettings.*_requires_staff`), with a day-threshold from the event that forces staff queuing regardless; reductions (fewer nights/cheaper type) apply immediately and the resulting adjustment goes to the user's residual credit

### Credit and refunds
- Single append-only ledger (`CreditLedgerEntry`) of every credit movement for the user, regardless of its origin (order cancellation, room reduction, gateway chargeback, adjustments, etc.), with no distinction by order type; the actual cash refund (bank transfer/cash/chargeback) is a `cash_refund` entry of the same ledger, aggregated per user in the refund queue with a filterable historical report
- User residual credit system (append-only ledger) with IBAN/PayPal refund preference saved on the profile, netting of inbound/outbound gateway fees
- The user chooses whether to use residual credit to cover an adjustment (ticket tier change, room change) ("Use credit" checkbox, live preview of the total due) and confirms it on a summary page (`choose_payment_method`, same layout as the cart's `checkout_payment`) before finalizing; the system never charges it automatically. The credit is applied on confirmation, not when the adjustment request is created
- Order fully covered by credit in `choose_payment_method` (adjustments, room changes, extras created by staff/bot): `payment_method = 'Credito'` (`'Free'` for a zero total without credit), as in `process_payment`; since v1.109.1, before it stayed `NULL` ("Other" in statistics and transaction search, "None" in cancellation emails). Data migration `a6d4e1c9b372` for historical orders (`status='paid'`, `transaction_code LIKE 'CREDIT-OFFSET%'`, `credit_applied > 0`). 'Credito' and 'Free' are also among the method options in the admin order detail

### Single payment: tier upgrade + gadgets/options
- Choosing a more expensive tier together with gadgets/options in the same submit (event page, `shop.event_save_cart`) no longer discards the accessories: one charge, two receipts. Spec: `docs/superpowers/specs/2026-10-14-conguaglio-accessori-pagamento-unico-design.md`
- Order tree before payment: `ticket (paid)` > `adjustment (ticket_tier_change, pending_payment, payment root)` > `accessories (extra_badge_fee, pending_payment, child of the adjustment)`. After payment the accessories are re-attached to the ticket (`attach_order_to_active_ticket`): `ticket (paid)` > `adjustment (paid)` and `ticket (paid)` > `accessories (paid)`, same structure as the two-payment flow
- Flow: save (adjustment created by `request_tier_change`) > summary `shop.checkout_summary` with a "Ticket upgrade" row (current tier to new tier, adjustment amount) and overall total (coupon applies to accessories only; "use credit" applies to the overall total) > confirmation in `process_payment` (accessories order with `linked_order_id` = adjustment, credit consumed first on the adjustment then on the accessories, each on its own order) > one charge on the root (`pay_order_retry` for Stripe/PayPal, `_hold_new_wire_order` for bank transfer with the hold on the whole tree, `CREDIT-OFFSET` if credit covers everything) > `_finalize_successful_payment`: adjustment receipt + new tier, for each accessories child status `paid`, `transaction_code = <txn>-CHILD`, gateway fee, own receipt, re-attachment to the ticket
- If the adjustment is no longer pending at confirmation (expired/cancelled/paid) the accessories order is attached to the ticket and paid on its own
- Accessories are attached to the adjustment only if it has not entered payment yet (`tier_change_accepts_accessories`: no payment method chosen, no payable descendants). Otherwise (e.g. a second accessories cart after an abandoned Stripe confirmation or a bank transfer confirmation) the accessories order is attached to the ticket and paid on its own; same rule for the "Ticket upgrade" row on the summary and payment pages
- Payment clock of the tree (`tree_payment_clock`): reminders (cron task 4), expiry (task 5) and the bank transfer hold (`wire_hold_until`) run from the most recent `created_at` among the root and its payable descendants; attaching accessories restarts the adjustment reminders from the first one. Task 5 never cancels on its own a child whose parent is still pending: it expires with the parent's cascade
- The adjustment payment reminder also lists the attached accessories and shows the tree total
- Upgrade requiring staff approval (`pending_staff_approval`): no adjustment to attach to, gadgets/options proceed as a normal separate purchase
- Expiry/cancellation: `cancel_order_cascade` on the adjustment (cron task 5 included) also cancels the child accessories, returns the credit of both, the tier change request goes to `cancelled`; stock exhausted at payment time cancels the whole tree, no partial charge
- The adjustment confirmation email (bank transfer/pending) shows the total due including the accessories; the bank transfer hold is never computed in the past for an old adjustment
- Target tier sold out at payment: when it is removed, the accessory orders still pending are re-attached to the ticket before the emptied conguaglio is cancelled, and stay payable on their own (each order's credit unchanged, the conguaglio's credit returned)
- An accessory order that is a child of a pending conguaglio cannot be cancelled alone (`Order.can_be_cancelled` False, `awaiting_tier_change_payment`): it is cancelled by cancelling the ticket upgrade; note on the order page and in the conguaglio's child list
- Removal of owned options and reduction of owned gadgets in the same submit as an upgrade (to be paid or awaiting staff approval): always applied, with the usual rules, even without new accessories

### RUNTS reporting
- Dedicated module for the annual fiscal reporting required by the Registro Unico Nazionale del Terzo Settore (Modello D lines, category mapping, revenue overrides, expenses, fiscal years with related supplements)

### Tree-structured Telegram bot
- Dynamic navigation menu configurable from the admin panel (commands that appear/disappear at runtime based on user state), in addition to static commands (profile, orders, ticket, room)

### Volunteer applications
- Public "Join Us" page (`/it/unisciti-a-noi`, `/en/join-us`): short introduction and three blocks (Volunteers, Panels and entertainers, Professionals and exhibitors/Dealer's Den), each with icon, text and a button to its form, no department list; IT/EN texts from Admin > Join Us settings (`PageWelcomeTranslation` `join_hub`, `join_hub_volunteer`, `join_hub_panel`, `join_hub_dealer`); each block follows the visibility of its target page, 404 when none is visible; legacy `/join-us` lands here
- Volunteer form at `/it/volontari` and `/en/volunteers` (endpoint `volunteer.join_us`) with a clickable department grid and descriptive modal
- Application form with email/Telegram validation, anti-spam (honeypot + rate limit)
- 19 predefined departments, editable and drag-and-drop reorderable
- Admin management: staff notes, attachments, application statuses, data editing
- Confirmation email to the applicant and staff notification

### Professional applications (Dealer's Den)
- Public application form for exhibitors and dealers
- Admin management with staff notes, statuses and communication

### Panel / entertainment applications
- Public form to propose panels, workshops and internal events
- Admin management with staff notes, statuses and communication

### Public site header
- From 992px (lg) two rows inside the fixed `#mainNavbar`: gray `.wo-topbar` row (`--wo-gray-soft` background, 34px, 14px links on the right) with Rules, Join Us (when at least one application page is visible, `join_hub_visible()`) and Support (`support_page_visible()`); below it the menu bar (About us, Events, Location, custom pages, bell, cart, account/Log in, language)
- Below 992px no gray row. The hamburger button opens the full-screen mobile menu `#woMobileMenu` (`app/templates/_mobile_menu.html`, `.wo-mmenu-*` styles in `style.css`, open/close/Esc at the bottom of `base.html`; the `#navbarNav` dropdown is desktop only). Content, entries at least 52px tall and never repeated:
  - top: when logged in, account card (avatar, name, membership number) linking to `/my-account`; when logged out, Log in / Sign up buttons
  - Explore: tiles Events, Location (when present), custom pages (About us), Join Us (`join_hub_visible()`); with an odd count the last one spans the full row
  - My account (logged in only): Proposed tickets (only with pending transfers), Purchases, Credit and refunds (showing the remaining credit when > 0, single entry replacing "Remaining credit" + "Refunds"), Membership record, Public profile, Preferences | Security on the same row, Admin (staff only)
  - "Need help?" (Support page, question-mark icon) as the last Explore tile, only when `support_page_visible()`; Contacts / Rules as pill buttons, then Log out
  - no "Your Tickets" (with an active ticket there is the floating "Your event" button) and no cart/bell (they stay in the bar)
- Desktop account menu (`.wo-nav-account`): block button with avatar, username and membership number (`.wo-nav-account-btn`, click goes to `/my-account`, dropdown on hover); `.wo-nav-account-menu` dropdown with the mobile menu `.wo-mmenu-row` rows and account entries only: Admin (staff), Membership record, Public profile, Purchase history, Your Tickets, Credit and refunds (with remaining credit when > 0), Preferences | Security, Log out
- Language on mobile: no selector in the menu. Logged-in users get "Change language" (`#woChangeLanguageMobile`) below Preferences/Security, opening the language list (v1.123.0); logged-out users get the `#woLangMobile` flag in the bar, left of the hamburger button (where the bell would be), switching to the other language with one tap. On desktop the `#woLangDesktop` flag only for logged-out users, before Log in; logged-in users get "Change language" (`#woChangeLanguage`, always in English, `bi-translate` icon) at the bottom of the account menu, before Log out. The mobile flag, the desktop flag and "Change language" open the list of available languages (`_lang_menu.html`, `lang_items`/`lang_flag` macros over `config['LANGUAGES']`, names in their own language, current one ticked): a Bootstrap dropdown for the flags, a `<details>` inside the account menu; clicking a language goes through `set_language` (for logged-in users it also updates `preferences_language`) (v1.122.0)
- Content offset: `body.wo-site` 144px from lg (110 + 34), 90px below; `scroll-padding-top` follows the real navbar height (`static/js/base/layout.js`, last script of `base.html`); admin panel unchanged
- Admin area mobile menu (below 1200px, v1.124.0): CSS only in `base_admin.html` over the desktop markup (permissions and active item from `nav.py` unchanged). The hamburger opens `#adminNavbar` as a full-screen panel below the header (57px); each section (Home & Page, Statistics, Events, Users, Administration, System, profile) is a 56px block with icon and chevron that opens on tap, entries as 48px rows; active item in yellow. It overrides the old public mobile menu rules of `style.css` (`.navbar-nav .dropdown-menu` always open, non-clickable titles, `max-height: 80vh`) that also applied to the admin. No `backdrop-filter` on the header below 1200px (otherwise the `position: fixed` panel would stay confined to the header).

### Internationalization
- Bilingual IT/EN interface via Flask-Babel
- Per-user, per-session, per-browser language preference
- All emails sent in the recipient's preferred language
- Contacts page legal note in two languages: `ISSUER_LEGAL_NOTE` (IT) and `ISSUER_LEGAL_NOTE_EN` (EN, empty = the Italian one is used), Settings → Entity

### SEO
- Meta title/description/OG-Twitter/keywords customizable per page (fixed pages, Custom Pages, event sub-pages, user profile template), with variables such as `{Nome sito}`/`{Titolo pagina}` and multilingual support; dedicated editor in Admin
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
docker exec connet_web python seed-content.py    # new environment only, never on one already in use (see below)
```

> The `web` and `worker` containers run as `www-data` (uid 33, `USER` in the `Dockerfile`), the same host owner of the mounted folders (`chown -R www-data:www-data .` on every deploy). `docker exec` commands also run as `www-data`; for a command needing root use `docker exec -u root ...`. `REDIS_PASSWORD` in `.env` is used both by the app and by the Redis service (see `README-SECURITY_EN.md`).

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
| `MEMBERSHIP_EXPIRY_MODE` | `calendar` | `calendar` or `rolling` (membership periods: see README-MEMBERSHIP-PERIODS_EN.md) |
| `MEMBERSHIP_PAYMENT_FLOW` | `sequential` | `sequential` or `unified` |

See `.env.example` for the complete documentation of all variables.

---

## Initial setup

To be run **only once** on a new database:

```bash
# 1. Create the tables and apply migrations
python upgrade-db.py

# 2. Seed: roles, permissions, default settings
python init-setup.py

# 3. New environment ONLY: starter editorial content (Join Us copy, Dealer's
#    Den FAQs, volunteer department descriptions) - see note below
python seed-content.py
```

`init-setup.py` is idempotent (the `safe_seed` pattern never overwrites existing values) and can be re-run safely after updates that add permissions or settings. Re-run it every time a deploy adds a permission or a role to `PERMISSIONS`/`ROLES`: `upgrade-db.py` only handles schema migrations, not permission/role syncing.

`seed-content.py` has been a separate script since 2026-09-21 and must not be re-run on an environment already in use: it contains starter editorial HTML text that staff then customize from the admin panel. Because the script is separate, re-running `init-setup.py` for other reasons (e.g. a new permission) does not touch content staff have already edited.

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

Mandatory flow after every change to `_()` strings:

```bash
# 1. Extract new strings
pybabel extract -F babel.cfg -k _ -k _l -o messages.pot .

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
  pybabel extract -F babel.cfg -k _ -k _l -o messages.pot . &&
  pybabel update -i messages.pot -d app/translations &&
  pybabel compile -d app/translations
"
```

> Warning: the compiled `.mo` file is not tracked in git (`.gitignore`). It must be recompiled on every deploy or after every pull that modifies `.po`.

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
│   │   ├── bot/                 # Telegram bot command logic: dispatch.py (routing),
│   │   │                        #   tree.py (menu tree), strings.py (texts), general.py, rooms.py, staff.py, registry.py
│   │   ├── payments.py          # StripeService, PayPalService
│   │   ├── cron.py              # Periodic jobs
│   │   ├── jobs.py              # RQ queues (high/low), job_context decorator
│   │   ├── badge_renderer.py    # Badge rendering with Pillow at 600 DPI
│   │   ├── blueprints/
│   │   │   ├── auth.py          # /auth - login, registration, 2FA
│   │   │   ├── user.py          # /user - profile, preferences, security
│   │   │   ├── shop/            # / - public storefront (package, only shop_bp in __init__.py)
│   │   │   │   ├── helpers.py   # shared functions (event JSON-LD, cart)
│   │   │   │   ├── seo.py       # robots, sitemaps, llms.txt
│   │   │   │   ├── pages.py     # home, fixed and custom pages, cookie policy, support
│   │   │   │   ├── schedule.py  # event schedule
│   │   │   │   ├── cart.py      # cart
│   │   │   │   ├── checkout.py  # checkout (badges, room, summary, payment)
│   │   │   │   └── participants.py  # participants list
│   │   │   ├── volunteer.py     # /en/join-us (hub page), /en/volunteers - volunteer applications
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
│   │   │   │   ├── portal_assembly.py   # /assembly - convocation, delegation, check-in, member vote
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
│   │   │       ├── audit.py      # staff operation log
│   │   │       └── assembly.py   # members' assemblies: convocation, session, check-in, vote, minutes
│   │   ├── templates/           # Jinja2 - base.html + subfolders
│   │   ├── static/              # CSS, JS, images
│   │   └── translations/        # Flask-Babel (.po + .mo)
│   ├── migrations/              # Alembic
│   ├── run.py                   # Dev entry point
│   ├── rq_worker.py             # RQ worker process entry point (high/low queues)
│   ├── config.py                # Reads .env
│   ├── upgrade-db.py            # Safe migration
│   ├── init-setup.py            # Seed/sync roles, permissions, settings (idempotent, re-run on every deploy that adds one)
│   └── seed-content.py          # Seed starter editorial content (one-off, NEVER on an environment already in use)
├── credentials/                 # Gmail credentials.json + token.json (gitignored)
├── logs/                        # Application logs (gitignored)
├── .env                         # Local configuration (gitignored)
├── .env.example                 # Configuration template
├── docker-compose.yml           # Production
├── docker-compose.svil.yml      # Development
├── README_EN.md                 # This file
├── README-DATABASE_EN.md           # Full database schema
├── README-TELEGRAM_EN.md           # Telegram bot configuration
├── README-GMAIL_EN.md              # Gmail API OAuth2
├── README-NOTIFICATIONS_EN.md          # In-app notification system
├── README-ROOMS_EN.md             # Room booking and self-service
├── README-AVAILABILITY_EN.md      # Occupancy, holds and waiting list
├── README-GADGET_EN.md            # Gadgets: stock, photo gallery
├── README-REFUNDS_EN.md           # Refund tracking
├── README-PASS-THROUGH_EN.md      # Pass-through: single rule, RUNTS, receipts, income-stats, reissue
├── README-TICKET-TRANSFER_EN.md    # Ticket transfer between users
├── README-TECH-STACK_EN.md         # Frontend/backend tech stack
├── README-GDPR_EN.md               # GDPR anonymization (right to erasure)
├── README-COOKIES_EN.md            # Granular per-category cookie consent
├── README-SEO_EN.md                # Per-page meta tags, sitemap, robots.txt, structured data, llms.txt
├── README-SECURITY_EN.md           # Session invalidation and account disabling
├── README-EVENT-EDITOR_EN.md       # Admin event editor: shell, component kit, save bar
├── README-ASSEMBLEE_EN.md          # Members' assemblies: convocation, quorum, delegations, vote, minutes
├── README-MEMBERSHIP-PERIODS_EN.md # Membership fees as periods (event coverage, calendar/rolling)
├── README-LOCATION_EN.md        # Public location pages (text, rows, events, menu)
├── README-EVENT-PAGES_EN.md     # Event pages built from blocks, rows and placeholders
├── README-SUPPORT_EN.md         # Support page: per-language videos, thumbnails, consent-gated modal
├── README-CASSA_EN.md              # Touch POS cash register: till sales, sale orders, Stripe QR
├── README-BADGE_EN.md              # Badge: templates, canvas, per-event fursuiter icon
└── README-BADGE-SERVICE_EN.md      # Badge service: on-demand badges for staff, temporary photos
```

### Three-tier configuration

| Layer | Where | Purpose |
|---------|------|-------|
| **`.env`** | File on disk | Infrastructure credentials, secrets, base URL |
| **`AppSetting` (DB)** | MySQL table | Runtime settings editable by admins (email sender, timeouts, IBAN, etc.) |
| **`UserProfile.preferences_*`** | User profile | Per-user overrides (language, timezone, date format) |

Cascading lookup priority: `UserProfile.preferences` → `AppSetting` (Redis cache, 300s) → `Config` defaults → hardcoded fallback.

### Upload limit (`UPLOAD_MAX_MB`)

- `AppSetting` `UPLOAD_MAX_MB` (Admin > Settings > Logs and system): maximum request body size in MB. Default 10, cap 50; empty, non-numeric or <= 0 fall back to 10, values above 50 are clamped to 50.
- Applied to every request by a `before_request` registered before `csrf.init_app` (`request.max_content_length`, Flask 3.1), so it takes effect from the next request after the change, without a restart. `MAX_CONTENT_LENGTH` in `config.py` (10 MB) remains only as a fallback if reading the setting fails. Read via `SettingsService.upload_max_bytes()`; the 413 page and the gadget form warning show the effective value.
- Deploy: the nginx limit must be >= the chosen value, otherwise nginx answers 413 before the app does. On wild1 (read-only check with `nginx -T | grep client_max_body_size`) the `wildout.eu` vhost (`/var/www/wildout.eu/_conf/connect-suite.conf`) has `client_max_body_size 20M`: `UPLOAD_MAX_MB` values above 20 require raising it.


### MySQL connection pool

The pool is configured with `pool_pre_ping=True` and `pool_recycle=120s` to tolerate MySQL servers with a low `wait_timeout` (e.g. 180s). Parameters in `config.py → SQLALCHEMY_ENGINE_OPTIONS`.

---

## Permission system

Two distinct levels:

1. Permissions: atomic slugs (e.g. `admin.all`, `event.checkin`, `finance.refund`, `volunteer.manage`)
2. Roles: bundles of permissions assignable to users (Admin, Direttivo, Cassa, Check-in, Security, etc.)

The `admin.all` permission is a global bypass: `User.has_permission()` always returns `True`.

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
3. Re-run `python init-setup.py` (idempotent) in every environment, production included, after the deploy: `upgrade-db.py` only handles the DB schema. If you forget, roles stay without the new permission until someone re-runs `init-setup.py` for another reason (it happened on 2026-09-20).

---

## Email

### SMTP mode (default)

Configured via `.env` (`MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`).
Supports STARTTLS (port 587) and SSL (port 465), auto-detected if not specified.

### Gmail API mode (Google Workspace)

For Gmail/Workspace accounts that do not support SMTP with a standard password.

Activation: admin panel → Settings → `MAIL_USE_GMAIL_API = True`

Requires `credentials.json` and `token.json` in `credentials/`.
Complete guide in **README-GMAIL_EN.md**.

### Interface language: profile vs URL

Bilingual pages have one URL per language (`/it/...`, `/en/...`). Rule:

- **Anonymous user**: the URL wins (the route writes `session['language']`).
- **Home**: `/it/` and `/en/` show the home in that language (`shop.index_localized`/`_en`); any other two lowercase letters code (`/de/`, `/fr/`…) redirects (302) to `/`. `/` stays `/` (no redirect) and shows the language already chosen (session or profile); otherwise the browser language if supported (`it`/`en`), English for a browser in another language, Italian (`DEFAULT_URL_LANG`) when the client declares no language (crawlers); logic in `shop._root_language`. No `?lang=` in URLs; the hreflang of `/`, `/it/` and `/en/` point to `/it/` and `/en/`.
- **Logged-in user** (since v1.109.2): the main language is the profile one (`UserProfile.preferences_language`). A localized page in another language (old link, bookmark, search engine, an already-stored notification) opens without a redirect and is rendered entirely in the URL language (texts, menus, translated names, links generated by `page_url`), but `session['language']` does not change: the home `/` and pages without a language in the URL (`/tickets/`, `/notifications/`…) stay in the profile language. This also applies to `/supporto` and `/support`. Up to v1.109.1 there was a 302 redirect to the profile language instead (`redirect_to_profile_language`, removed).
- Mechanism: routes with the language in the URL call `app.utils.routing.apply_url_language(lang)`, which writes the language to the session (so existing reads of `session['language']` see it) and, for a logged-in user, stores the previous language in `request.environ['connet.session_language_restore']`. `restore_session_language` puts it back right before the session is saved, in the `LanguageRestoringSessionInterface` session interface (`app/__init__.py`): it runs on every response that saves the session, redirects, 404 and 500 included. Restore target: the profile language read at that moment (a language change from the preferences form is kept even when it matches the URL), otherwise the stored one (also after a logout in the same request).
- Communications (emails, in-app notifications, Telegram messages, ticket PDF, confirmations): always in the recipient's profile language, never in the language of the page they start from nor in that of whoever triggers them (staff, cron, webhook). They are generated inside `app.utils.i18n.recipient_locale(lang)`, which besides `force_locale` sets `session['language']` for the duration of the block (translated model properties, `Event.name`, `EventTicket.name`, read the session) and on exit restores it exactly (original value or missing key, session not marked modified: the browsing user's cookie does not change; the `apply_url_language` note stays intact). Model names read before the block (`event_name = ...`, `room_name = ...`) go through `recipient_text(lambda ...)`, evaluated only when the text is formatted. Unconfigured language: `_()` in Italian, session unchanged.
- The language switcher (`/set-language/<lang>`) also updates `preferences_language` for a logged-in user, otherwise they would be immediately sent back to the previous language.
- On registration `preferences_language` is set to the language of the sign-up page (`auth.register`): the verification email and every later email go out in that language (previously a profile with no language fell back to `it`). If the profile still has no language (older or staff-created accounts), resending the verification email sets it to the language of the login page.

- User language rule (v1.134.0, `user_language` and `request_language` in `app/utils/i18n.py`): supported profile language → that one; defined but unsupported (e.g. `de`) → `en` if supported, otherwise `it`; undefined → `it`. Reads never create draft profiles. Only supported languages are saved.
- No hard-coded language list: `Config.LANGUAGES` and the endpoint convention are used (`<endpoint>` for the default language `it`, `<endpoint>_<lc>` for the others). The language switcher uses the same convention to resolve the twin page (`set_language`); event and custom-page slugs are translated into the target language.

### Custom page content (sanitization)

Content saved from `/admin/pages/edit/<id>` goes through `app.utils.content.sanitize_page_content` (`bleach` allowlist): besides the basic tags it allows `img`, `figure`/`figcaption`, `section`/`article`/`header`/`footer`, the full table structure (`caption`, `colgroup`, `col`, `tfoot`) with sizing attributes (`width`, `height`, `border`, `cellpadding`, `align`, `colspan`...), `class` and `style` (layout/text CSS properties only, see `_PAGE_CSS_SANITIZER`) and YouTube/Vimeo videos behind the consent gate. Scripts, `on*` attributes, `javascript:`, `data:` and CSS with `url()`/`position` stay excluded. Relative paths to `static/` (`../../../static/x.jpg`) are rewritten to `/static/x.jpg`. This applies to every admin editor using `sanitize_welcome` / `sanitize_content_with_embeds` (hero, FAQ, departments, descriptions, minutes, home blocks). `/static` lives in the site root: always write `/static/x.jpg`; relative paths (`../../../static/x.jpg`, which TinyMCE generates by default relative to the admin page) are rewritten by the sanitizer and every admin editor sets `relative_urls: false`. Note: with bleach 6 the `style` attribute is dropped unless a `css_sanitizer` is passed. The TinyMCE editor (`page_edit.html`) uses `verify_html: false` and `convert_urls: false` so external HTML is not rewritten; security is enforced server-side only.

### Email language

All emails go out in the recipient's preferred language via `recipient_locale()` (`app/utils/i18n.py`: `force_locale` + `session['language']` for translated model names). `send_email_to_user(user, subject_fn, ...)` takes lambdas, so `_()` strings are evaluated in the recipient's locale and not in that of whoever triggered the action.

---

## Asynchronous job queues (RQ)

CPU-intensive operations (email sending, bulk exports) go through a [Python-RQ](https://python-rq.org/) queue on Redis instead of running synchronously in the Gunicorn web process. The queue is consumed by a dedicated Docker worker process (`rq_worker.py`), separate from `web`.

| Queue | Task | Retry | Notes |
|---|---|---|---|
| `high` | Single email sending (`send_email`), single payment confirmation (receipts, tickets, room), order summary | 3 attempts, backoff (10s/30s/60s) | Staff alert via Telegram on final failure (never on an intermediate attempt) |
| `low` | Email/Telegram broadcast, badge ZIP export, RUNTS PDF export | 1 attempt (bulk export), none (broadcast) | Bulk export: in-app notification to the requester upon completion |

Bulk export security (badge ZIP, RUNTS): the routes `/admin/jobs/<id>/status` and `/admin/jobs/<id>/download` verify both the original route's permission and that the job belongs to whoever requested it (`job.meta['requested_by_user_id'] == current_user.id`), so another admin with the same permission cannot download a colleague's export. Output files live outside `static/` (not reachable via direct URL) and a cron task deletes them after 2h.

Kept out of the queue on purpose: user receipt/ticket download (already cached on disk, remain synchronous), single badge previews in the template editor (must remain instant), GDPR export/anonymization (irreversible atomic transaction, not a bulk export).

Useful commands:

```bash
docker logs -f connet_worker              # RQ worker log (high + low queues, recurring cron)
docker logs -f connet_worker_high         # worker dedicated to the high queue (receipts/tickets)
# WebP variants / small avatars for files already uploaded (once after upgrading to 1.59.0, idempotent)
docker exec -w /app connet_web python -c "from app import create_app; from app.utils.images import backfill_webp; app=create_app(); app.app_context().push(); print(backfill_webp())"
docker exec connet_web python -c "from app.jobs import job_queues; print(job_queues.high.count, job_queues.low.count)"  # queued jobs
```

RAM on small hosts (e.g. development): `gunicorn.conf.py` reads the number of workers from `GUNICORN_WORKERS` (default 4, production). In development `docker-compose.override.yml` (not versioned) sets `GUNICORN_WORKERS=2` and disables `worker_high` with a profile that is never activated (`profiles: ["disabled-in-dev"]`): the `high` queue is still served by the generic worker.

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
| 3b | Proactive low-stock/sold-out availability warning for carts and `pending_payment` orders (tickets, rooms, gadgets, options) |
| 4 | Payment reminders for pending orders (thresholds per method: Stripe 24h/48h, Bank Transfer 3 days/deadline-2 days) |
| 5 | Automatic cancellation of expired orders + promotion from the waiting list |
| 6 | Sending room structure to external locations (configurable batch/interval, safety net) |
| 7 | Room cutoff reminders (free/missing slots) |
| 8 | Cleanup of `instance/job_outputs/` (RQ bulk export files older than the TTL, 2h - they contain personal data, nothing deletes them except this task) |
| 9 | Retry of pending GDPR physical deletion (`GdprErasureRequest.pending_physical_cleanup`, see GDPR section below) - if the failure persists even after the retry, alerts staff (`send_staff_alert`, email+Telegram) |
| 10 | Automatic expiry of ticket ownership transfer requests left unconfirmed/undecided by staff (`expire_pending_ticket_transfers`, see **README-TICKET-TRANSFER_EN.md**) |
| 15 | Ticket PDFs of ended events (`purge_ended_event_ticket_pdfs`): deleted once the event is over; if someone asks for one later, it is regenerated and deleted again after 30 days. Only one copy per ticket stays on disk, in the owner's current language (`store_ticket_pdf`) |

All thresholds are in hours or days (min 24h), so an hourly run is enough.

Execution: it does not depend on a cron external to the container (host crontab, unversioned, invisible to `docker ps`). `run_super_cron()` runs as a self-rescheduling RQ job: `app.cron.scheduled_cron_job` runs the cron and, in a `finally` block, enqueues its own next occurrence one hour later, so an unexpected crash does not break the chain. Each occurrence uses a new `job_id` (prefix `super_cron_recurring:`, never fixed). With a fixed id reused every run, writing the future job and RQ's post-execution cleanup (which applies `EXPIRE result_ttl` on the just-finished job's key) hit the same Redis key: the future job expired ~8 minutes later, well before its scheduled time, and the chain broke with no visible error (real bug in both production and development, 2026-09-22, ~16h of skipped tasks). The chain is started only once at worker startup: `rq_worker.py` calls `app.cron.seed_recurring_cron_if_missing()`, idempotent across restarts, which scans the `low` queue's `ScheduledJobRegistry` for an entry with the `super_cron_recurring:` prefix whose data still exists via `Job.exists()`. The check also discards orphaned entries left by the bug above, so the chain repairs itself on the next restart. The job moves from the `low` queue to execution at the scheduled time through RQ's native scheduler thread (`Worker.work(with_scheduler=True)`), with no additional dependency: no `rq-scheduler`, which requires `rq>=2`, incompatible with the version pinned in this project.

### One-off backfill script (event assignment to historical manual transactions)

`app/backfill_event_transactions.py` assigns an `event_id` to historical manual POS transactions (created with `create_manual_transaction` / `stripe_pos_check_status`, recognizable by the marker in `admin_notes`) whose creation date falls within the time window of a single event. It never touches orders without that marker (e.g. membership fee purchases from the regular checkout, even with `event_id=None` in the same window).

By default it runs in dry-run mode (no writes, only an on-screen report); with the `--apply` flag it writes to the database:

```bash
docker exec connet_web python -m app.backfill_event_transactions            # dry-run, report only
docker exec connet_web python -m app.backfill_event_transactions --apply    # applies the assignments
```

**It must be run only once** in the lifetime of the project and must not be run again after a staff member has reassigned an order's event by hand with the "Reassign Event" action in the admin order detail page. After a manual reassignment, `event_id IS NULL` can mean "never assigned" or "a staff member set the order back to Generic on purpose", and re-running the script would overwrite that choice without warning.

### One-off backfill scripts (order_path and item_type of historical orders)

Orders created before `orders.order_path` and `order_items.item_type` were introduced have these fields set to NULL (in production, as of 24/10/2026: 215 orders and 313 items, from 05/03 to 13/07/2026). Without `item_type` the items end up among the unmapped income of the RUNTS Modello D; without `order_path` cascading cancellations cannot see the order tree.

- `connet-suite/backfill_order_path.py` builds the path by walking up `linked_order_id` (root `/id/`, child = parent path + `id/`; if the parent already has a path, the child uses it). It writes with a Core UPDATE that assigns `updated_at` to itself, so the orders' last-modified date does not change. Before committing it checks every order: path present, ending with `/id/`, child equal to parent path + `id/`, no orphan FK, `MAX(updated_at)` and the `updated_at` checksum unchanged. If a check fails it rolls back and exits with code 2.
- `connet-suite/backfill_order_item_type.py` classifies with `resolve_order_item_type` (FK set, text "donazion", "quota associativa"/"membership") and, for historical rows only, with rules on the normalised text (whitespace collapsed, case ignored): exact match for "Supplemento Badge" → `extra_badge_fee`, "Cena sociale" → `donation`, "Eco-Tumbler WildOut Personalizzato" → `gadget`; prefix for "Soggiorno:" → `room` and "Contributo per raccolta fondi finalizzata a WildOut" → `donation`. The historical rules are not in `resolve_order_item_type` and do not apply to new orders. It prints the rows that stay NULL.

Both print the connected database and the before/after counts. `--dry-run` runs everything and then rolls back. Without `--dry-run` they ask you to type the database name; `--yes` skips the question. A second run finds nothing to do.

Production procedure (wild1, after deploying the version that contains the scripts):

```bash
cd /var/www/wildout.eu/portale
set -o pipefail
DBN=$(grep -E "^DB_NAME=" .env | cut -d= -f2- | tr -d "\047\042\r")
TS=$(date +%Y%m%d_%H%M%S)
sudo mysqldump --protocol=socket -u root --single-transaction --quick "$DBN" | gzip > backup/pre_backfill_storico_$TS.sql.gz
ls -l backup/pre_backfill_storico_$TS.sql.gz
zcat backup/pre_backfill_storico_$TS.sql.gz | grep -c "CREATE TABLE"

docker exec connet_web python backfill_order_path.py --dry-run
docker exec connet_web python backfill_order_item_type.py --dry-run
docker exec -it connet_web python backfill_order_path.py
docker exec -it connet_web python backfill_order_item_type.py
docker exec connet_web python backfill_order_path.py --dry-run         # expected: "Niente da fare"
docker exec connet_web python backfill_order_item_type.py --dry-run    # expected: 0 NULL items
```

Checks: in the dry run the printed database is `connet_reg`, the expected NULLs afterwards are 0 for both fields, and the `updated_at DOPO` line matches `updated_at PRIMA`. After the run, the RUNTS page for 2026 shows unmapped income at 0 and the same income total. To roll back, restore the dump.

Trial on a copy of production data (24/10/2026, temporary database in development, deleted afterwards): 215 paths written (125 roots, 90 children), `updated_at` unchanged, 313 items classified and none left NULL. Modello D 2026: unmapped from €7,978.68 to 0, total unchanged at €11,732.22.

---

## Related guides

| File | Content |
|------|---------|
| [`README-DATABASE_EN.md`](README-DATABASE_EN.md) | Complete schema of all tables with fields, types and relations |
| [`README-TELEGRAM_EN.md`](README-TELEGRAM_EN.md) | Telegram bot configuration (webhook, commands, notifications, room self-service tree) |
| [`README-GMAIL_EN.md`](README-GMAIL_EN.md) | Step-by-step guide for Gmail API OAuth2 (Google Workspace) |
| [`README-NOTIFICATIONS_EN.md`](README-NOTIFICATIONS_EN.md) | In-app notification system architecture (bell, polling, covered events) |
| [`README-ROOMS_EN.md`](README-ROOMS_EN.md) | Hotel room booking: management modes, waiting list, post-booking self-service |
| [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md) | Occupancy rule (paid orders and active holds), holds per payment method, approval and waiting list |
| [`README-GADGET_EN.md`](README-GADGET_EN.md) | Gadget catalog, warehouse stock (physical/available), photo gallery with lightbox, paste/drag upload |
| [`README-REFUNDS_EN.md`](README-REFUNDS_EN.md) | Tracking of refunds executed outside the system (orders and rooms), historical report |
| [`README-PASS-THROUGH_EN.md`](README-PASS-THROUGH_EN.md) / [`README-PARTITA-DI-GIRO.md`](README-PARTITA-DI-GIRO.md) | Pass-through on rooms, options and gadgets: single rule, exclusion from RUNTS and receipts, income-stats tiles, receipt reissue script |
| [`README-TICKET-TRANSFER_EN.md`](README-TICKET-TRANSFER_EN.md) / [`README-CESSIONE-BIGLIETTO.md`](README-CESSIONE-BIGLIETTO.md) | Transfer of a paid ticket between registered users: prerequisites, confirmation/staff flow, automatic expiry, transfer from the Telegram bot |
| [`README-YOUR-EVENT_EN.md`](README-YOUR-EVENT_EN.md) | "Your event" menu: entries, guide page, summary (ticket, options, merchandise, room), cancelling options and gadgets |
| [`README-CASSA_EN.md`](README-CASSA_EN.md) / [`README-CASSA.md`](README-CASSA.md) | Touch POS cash register: operator flow, rules, sale order structure, Stripe QR payment, pending sale expiry |
| [`README-TECH-STACK_EN.md`](README-TECH-STACK_EN.md) | Complete frontend/backend stack with library versions |
| [`README-GDPR_EN.md`](README-GDPR_EN.md) | GDPR anonymization (right to erasure): purpose, usage, what is deleted/anonymized/kept, log and verification |
| [`README-COOKIES_EN.md`](README-COOKIES_EN.md) | Granular per-category cookie consent: schema, banner/preferences panel, how to add a new tool |
| [`README-SEO_EN.md`](README-SEO_EN.md) | Customizable per-page meta tags, XML sitemap, robots.txt, hreflang/canonical, JSON-LD structured data, `llms.txt`, analytics |
| [`README-SECURITY_EN.md`](README-SECURITY_EN.md) | Immediate session revocation (`security_stamp`) and manually disabling an account (`account_disabled`) |
| [`README-ASSEMBLEE_EN.md`](README-ASSEMBLEE_EN.md) | Members' assemblies: bylaws rules (quorum, delegations, majorities), data model, convocation→opening→check-in→vote→minutes flow, known limits |
| [`README-MEMBERSHIP-PERIODS_EN.md`](README-MEMBERSHIP-PERIODS_EN.md) | Membership fees as periods: event coverage, calendar/rolling rules, several fees per order, payment, staff, assemblies, data migration |
| [`README-LOCATION_EN.md`](README-LOCATION_EN.md) | Public location pages: multilingual text with images, content rows, sortable sections, events, Location menu, SEO |
| [`README-EVENT-PAGES_EN.md`](README-EVENT-PAGES_EN.md) | Event pages built from blocks: global and per event/page layout, content rows, placeholders, single Survey block, rows list by scope |
| [`README-SUPPORT_EN.md`](README-SUPPORT_EN.md) / [`README-SUPPORTO.md`](README-SUPPORTO.md) | Support page (`/supporto`, `/support`): per-language videos, automatic thumbnails and security limits, consent-gated modal, menu, SEO, `content.manage_support` permission |
| [`README-BADGE_EN.md`](README-BADGE_EN.md) / [`README-BADGE.md`](README-BADGE.md) | Badge: canvas elements, rendering/export/cache, per-event fursuiter icon (paw, image, Bootstrap icon), SVG check |
| [`README-BADGE-SERVICE_EN.md`](README-BADGE-SERVICE_EN.md) / [`README-SERVIZIO-BADGE.md`](README-SERVIZIO-BADGE.md) | Badge service (`/admin/badge-service`): on-demand composed badge without DB writes, print ZIP, temporary photos with 24-hour cleanup, `badge.service` permission |
| [`README-EVENT-EDITOR_EN.md`](README-EVENT-EDITOR_EN.md) / [`README-EDITOR-EVENTO.md`](README-EDITOR-EVENTO.md) | Admin event editor: shell (header, grouped sidebar), component kit, save bar, redesign status |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history (SemVer) - current version in [`VERSION`](VERSION) |

---

## Strengths

### Frozen historical data
Fiscal receipts freeze issuer data at the moment of issuance (immutable `issuer_data` JSON), and the same principle applies to user profiles: they are versioned, every approved change creates a new snapshot while the historical one remains for audit. `order_items` also freeze prices and descriptions at the moment of purchase.

### Two-level ACL
With atomic permissions grouped into roles, a "Cassa" operator can create transactions but not approve bank transfers, and a "Check-in" operator can read data at the gate but not access finances. The `admin.all` permission is the only total bypass.

### MySQL pool
`pool_pre_ping=True` and `pool_recycle=120s` prevent the `MySQL Connection not available` error with servers that have a low `wait_timeout` (e.g. 180s), without a perceptible latency increase.

### Settings cache
`SettingsService` reads from Redis (TTL 300s), without a DB query on every request. `set()` updates the cache right after the commit, avoiding the race condition.

### Email in the recipient's language
`send_email_to_user()` applies `recipient_locale()` with the recipient user's language, also when the action starts from admin, cron or webhook. Works even without a request context (cron).

### Payments
- Stripe webhooks verified with `stripe.Webhook.construct_event` and endpoint signature
- PayPal webhooks verified with `/v1/notifications/verify-webhook-signature` + amount cross-check
- Total recomputed server-side, without trusting the price sent by the client
- Till sales use `client_reference_id` = sale root order; the webhook closes them with `finalize_pos_sale` (see **README-CASSA_EN.md**)
- Unique transaction ID to prevent replay attacks

### Integrated volunteer applications
"Join Us" page and `/en/volunteers` form with 19 departments, form with anti-spam (honeypot + rate limit), admin management (notes, attachments, statuses, department CRUD with images), hero text editable without a deploy.

### GDPR
Access to a user's personal data by a staff member without `user.manage` requires a recorded justification (`gdpr_access_reason`, logged in `SystemLog`). The right to erasure (art. 17) uses selective anonymization instead of a plain `DELETE`: it preserves orders/receipts/credit for legal obligation, regenerates public event snapshots where the person appeared, and maintains a separate, restricted-access registry to retrieve the fiscal records of anonymized individuals. See **`README-GDPR_EN.md`**.

---

## Future developments

Developments planned or under evaluation:

### Event features
- Early Arrive / Late Leave: booking option for early arrival or late departure
- Membership expiry notification during the event: alert if the user's membership expires before the end of the purchased event
- Say which room you're in and with whom: room booking integration with the public profile

### Finance
- Receipts with separate VAT: distinguish VAT-liable items (gadgets/merchandise) from exempt ones (tickets, membership fee) on PDF receipts
- Advanced nosecount: attendee count by type with export

### System
- Dashboard access for all staff roles: some roles cannot see dashboard statistics
- Profile not translated: check and fix non-internationalized profile sections

---

## Development notes

### Payment testing (Sandbox)

**Stripe:** use one of the test cards listed in the [official Stripe documentation](https://docs.stripe.com/testing) (e.g. `4242 4242 4242 4242`, any future expiry, any CVC and ZIP).

**PayPal Sandbox:** create a personal sandbox account from the [PayPal Developer Dashboard](https://developer.paypal.com/dashboard/accounts) and use its credentials to log in during testing.

### Automated tests (pytest) - test DB and end-of-session restore

`connet_svil_test` is a database separate from `connet_svil` (development app), on the same MariaDB server (verified on 19/10/2026; the guard in `test/conftest.py` refuses any other name). `test/conftest.py` takes a complete DB snapshot at the start of the pytest session and restores it exactly at the end, even if a test fails, so rows created during tests do not survive. After the restore it also invalidates the `AppSetting` Redis cache: without this step a value written by a test (e.g. a gateway fee) stayed cached for up to an hour after the suite finished, out of sync with the just-restored DB and invisible in the admin UI, which always reads from the DB. Other in-process/Redis caches read by `SettingsService` or similar, if added in the future, must be invalidated at the same point (`_db_snapshot_and_restore` in `conftest.py`); otherwise running the suite while someone uses the development app can show for a while calculations (e.g. refund fees) based on values different from those set.

The test app is created with `create_app(config_class=TestConfig)` (`TestConfig(Config)` defined in `conftest.py`, with `TESTING = True` and `MAIL_SUPPRESS_SEND = True` as class attributes), not by setting `application.config['TESTING'] = True` after `create_app()`. Flask-Mail decides whether to suppress actual sending (`MAIL_SUPPRESS_SEND`, defaulting to `app.testing`) when `mail.init_app(app)` runs, inside `create_app()`: setting it afterwards is too late, and the suite attempts a real SMTP send with the `.env` credentials, failing with `535 5.7.8 Error: authentication failed` (real bug, fixed 2026-08-30). Any new Flask extension that reads `app.testing`/`app.config['TESTING']` in its own `init_app()` must be checked the same way.

### Automated tests (pytest) - filesystem storage isolation

In addition to the DB (see above), mutable files written at runtime (uploads, generated receipts/tickets, GDPR attachments, exports) are also isolated between the pytest suite and the development environment. All application code that writes/reads this kind of content goes through `storage_path()` (`app/utils/storage.py`) instead of composing paths directly on `current_app.root_path`. `storage_path()` resolves under `current_app.config['STORAGE_ROOT']` when set, otherwise falls back to `current_app.root_path` (identical behavior to before the helper was introduced). `Config.STORAGE_ROOT` reads from the `STORAGE_ROOT` environment variable at class-definition time (default `None`); `TestConfig`, defined in `test/conftest.py`, sets it explicitly to `app/private_test_storage/` (gitignored folder, recreated from scratch at every pytest session by a session-scoped fixture): the suite does not touch the real files from the development environment, and vice versa.

### Automated tests (pytest) - reduced fixed costs

- `TestDataFactory.make_user` assigns a hash of the password `Test1234!` computed once per session (`_test_password_hash()` in `conftest.py`) instead of `set_password` (scrypt, ~0.15 s per user); logging in with the password works the same.
- Autouse fixture `_skip_pdf_rendering`: `weasyprint.HTML.write_pdf` returns a valid blank PDF generated once per session (~1.4 s saved per PDF); HTML templates are still rendered. It uses its own `pytest.MonkeyPatch`, not the `monkeypatch` fixture, so that fixture is not instantiated before `factory` (test patches would otherwise stay active during `factory.cleanup()`).
- `real_pdf` marker (registered in `pytest.ini`) for tests that must render the real PDF: one test per type (ticket, receipt in the GDPR archive, assembly minutes, members registry, RUNTS export, tier change attachment). Only those: `pytest -m real_pdf test/`.
- Generic cleanup of scenario data (`_LEAK_ROOT_TABLES`, `TestDataFactory._cleanup_new_rows`): `TestDataFactory` records the last id of the root tables (events, gadgets, locations, badge templates, roles, departments, RUNTS years, home blocks, carousel, assemblies, coupons, users...) at test start; `cleanup()` deletes the newer rows and, following FKs, every row referencing them, in one pass with `FOREIGN_KEY_CHECKS` suspended. It also covers data created without the factory (previously ~3,450 rows piled up by the end of the suite: 319 events, 317 gadgets, 172 locations). Excluded: `app_settings` (Redis cache), welcome texts and logs. A test calling `factory.cleanup()` midway must no longer delete that data by hand afterwards.
- `test_aa_link_crawl_audit.py` (formerly `test_zz_`): the link crawl runs first, ~18 s instead of ~5 minutes at the end.
- Development MariaDB with `innodb_flush_log_at_trx_commit = 2` (`/etc/mysql/mariadb.conf.d/99-connet.cnf`, development only, never in production).
- Measured on 18-19/10/2026: full suite from 42 to 12 minutes, no test removed.
- Emails in tests: `send_async_email` sends nothing (neither SMTP nor Gmail API) when `MAIL_SUPPRESS_SEND` is on (default = `app.testing`) and logs "SUPPRESSED"; the tests' `email_debug_*.log` goes to `STORAGE_ROOT/logs`, not to the development email log (v1.124.2).

Caution: only the destination of `storage_path()` changes, not Flask's `static_folder`, so files written by application code under the isolated `STORAGE_ROOT` during tests are not reachable via the `/static/...` route, which always serves from the real tree (`root_path`). A test doing `GET /static/uploads/...` on a file just written by the app would fail for this reason, without any bug.

`test/conftest.py` sets `os.environ['STORAGE_ROOT']` at the top of the file, before importing `app`, for the same reason and with the same caution already documented above for `DB_NAME`. `Config.STORAGE_ROOT` reads from `os.environ` at class-definition time, so any secondary app created with the default `Config` instead of `TestConfig` (`run_super_cron()`, `init-setup.py::setup_database()`, the `csrf_app` fixture in `test_security_boundaries.py`, …) must find the environment variable already set; otherwise it falls back to `current_app.root_path` while still pointing to the test DB. This was a real bug found during final verification, along with a state leak between tests in `test_storage_path.py` (a test that dirtied `STORAGE_ROOT` without restoring it at the end). `TestConfig.STORAGE_ROOT`, further down in the same file, reads the same `os.environ['STORAGE_ROOT']` instead of recomputing the path from scratch, so the two values match by construction. `app/services/bulk_jobs_service.py` (`instance/job_outputs/`, used by the badge ZIP and RUNTS export) resolves the same way onto `STORAGE_ROOT` when set: it is a tree distinct from `root_path` (`current_app.instance_path` is a sibling, not nested), so it is not covered by `storage_path()` and must be checked inline with the same one-line pattern. Details: `docs/superpowers/specs/2026-09-07-test-storage-isolation-design.md`.

### MySQL credentials for development

The dev container mounts the DB via `host.docker.internal`. The `mysql-test.py` file in the project root (not committed) contains the local development credentials and must never be committed.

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

Applied only on this development environment after the rename of the GitHub repository. Production remains on the old legacy names (container, folder and Docker network with the previous prefix) until the same change is applied there as well.

To replicate in production:

1. `git pull` on the branch that includes the rename commit (see CHANGELOG 1.4.1).
2. `docker compose down` (container/network names change: a simple restart is not enough).
3. Verify there is no orphaned Docker network with the same subnet (`docker network ls`; in development the legacy network (172.31.0.0/24) had to be removed manually with `docker network rm` before Compose could recreate `portale_connect_net` on the same subnet).
4. `docker compose up -d --build`.
5. Verify `docker ps` (new `connect_*` names, all `healthy`) and re-run the pytest suite.

Notes:
- The Redis volume (`<project>_redis_data`) is not affected: its name derives from the repository root folder (`portale`/whichever one was chosen on the server), not from the application namespace.
- The database name (`connect_suite_dev_test` for tests, `connect_suite_db` in production) was not touched in this rename: it is a separate decision, to be evaluated on its own if aligning that too is desired.

### Rename namespace → `comnet-suite`/`comnet_*` (12/09/2026)

The product name changed from "Connect Suite" to "ComNet Suite" (Community Network Suite), and the technical namespace was aligned accordingly. Applied the same day both in development and in production (12/09/2026): unlike the previous rename, production here had been stuck 3 weeks behind (never updated since the WildOut→Connect Suite rename), so applying this one also meant catching up the entire development backlog in one pass: a full DB backup before any change and manual migration of real data not tracked by git (uploads, GDPR archives, Gmail credentials) from the old `wildout-portal/` folder (never renamed before) into the new `comnet-suite/`, verified byte-for-byte before removing the source.

To replicate in production:

1. `git pull` on the branch that includes the rename commit.
2. `docker compose down` (container/network names change: a plain restart is not enough).
3. Check for no orphaned Docker network on the same subnet (`docker network ls`; `docker network rm` may be needed on the old `portale_connect_net` before Compose can recreate `portale_comnet_net` on the same subnet).
4. `docker compose up -d --build`.
5. Check `docker ps` (new `comnet_*` names, all `healthy`) and re-run the pytest suite.

Notes:
- The Redis volume (`<project>_redis_data`) is not affected, for the same reason as the previous rename.
- The database name (`connect_suite_dev_test`/`connect_suite_db`/`connect_suite_user`) was not touched in this rename: as in the previous rename, the decision is deferred.

### Rename namespace → `connet-suite`/`connet_*` (12/09/2026, correction)

The previous rename to "ComNet Suite" (Community Network Suite) was corrected the same day: the right name is ConNet Suite, standing for "Convention Network Suite" (a better fit for the project's scope: managing conventions and events). Applied the same day both in development and in production, same procedure as the previous rename.

To replicate in production:

1. `git pull` on the branch that includes the correction commit.
2. `docker compose down`.
3. Check for no orphaned Docker network on the same subnet (`docker network rm` on the old `portale_comnet_net` before Compose can recreate `portale_connet_net`).
4. `docker compose up -d --build`.
5. Check `docker ps` (new `connet_*` names, all `healthy`).
6. **Warning**: as already happened in the wildout-portal→comnet-suite step, a `git pull`/`reset` only moves files tracked by git. Real data not tracked by git (`static/uploads`, `static/snapshots`, `private_gdpr_archives`, `credentials/`) stays in the old `comnet-suite/` folder and must be migrated manually (`rsync` + `diff -rq` verification before removing the source) before the rebuild.

Notes:
- The Redis volume is not affected.
- The database name was initially not touched in this rename; it was aligned right after (see next section).
- GitHub repository renamed again `ComNet-Suite_repo` → `ConNet-Suite_repo` (back to the original name).

### Database rename (12/09/2026)

In the previous renames the database name was left unchanged on purpose; this time, on explicit request, it was aligned too: MySQL schema/user `wildout_svil`/`wildout_svil_test` (dev/test) → `connet_svil`/`connet_svil_test`, `wildout_reg` (production) → `connet_reg`. Procedure followed in both environments: full backup, creation of the new schema and new user (freshly generated password, never reusing the old one), data copy with `mysqldump | mysql` (verified with table count and row counts on the main tables), `DB_NAME`/`DB_USER`/`DB_PASSWORD` updated in `.env`, containers recreated. In production the app was stopped (`docker compose stop web worker`) before the copy to avoid losing writes during the cutover. The old schemas/user (`wildout_svil`/`wildout_svil_test`/`wildout_reg`) were kept as a safety net for a few hours, then dropped (`DROP DATABASE`/`DROP USER`) once both environments were verified working correctly on the new schemas (full pytest suite green in development, health check + unchanged order/user counts in production).

### Minimum DB permissions

```sql
CREATE USER 'connet_reg'@'172.%' IDENTIFIED BY 'PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP,
      INDEX, REFERENCES, CREATE VIEW, SHOW VIEW, TRIGGER,
      LOCK TABLES, DELETE HISTORY ON connet_reg.* TO 'connet_reg'@'172.%';
FLUSH PRIVILEGES;
```
