# Tech Stack - ConNet Suite

*[Leggi in italiano](README-TECH-STACK.md)*

List of languages, frameworks, libraries, services and tools used in the project.

> Note: as of 2026-09-19 `requirements.txt` pins (`==`) **every** direct dependency, not just `rq`/`rq-dashboard`/`pytest` as before, so `pip install` never pulls a version other than the verified one. The version numbers on this page reflect those pins; to bump one deliberately, change the number in `requirements.txt`, rebuild the image and run the test suite before committing.

---

## Languages

| Language | Where |
|---|---|
| **Python 3.11** | Application backend (all server logic) |
| **HTML5 / Jinja2** | Server-side templates |
| **CSS3** | Frontend styling (custom + libraries) |
| **JavaScript ES6+** | Interactive frontend (vanilla JS, no bundler/transpiler) |
| **SQL** | Queries via SQLAlchemy ORM + Alembic migrations |

---

## Backend

### Main framework

| Library | Version | Role |
|---|---|---|
| **Flask** | 3.1.3 | Web framework (app factory + blueprint) |
| **Gunicorn** | 26.0.0 | WSGI server (`gthread`, 4 workers × 2 threads) |

### Flask extensions

| Library | Version | Role |
|---|---|---|
| **Flask-SQLAlchemy** | 3.1.1 | ORM - database access |
| **Flask-Migrate** | 4.1.0 | DB migrations via Alembic |
| **Flask-Login** | 0.6.3 | User session / authentication management |
| **Flask-WTF** | 1.3.0 | Forms + CSRF protection |
| **WTForms** | 3.2.2 | Form validation |
| **Flask-Babel** | 4.0.0 | Internationalization - `it` / `en` languages |
| **Flask-Mail** | 0.10.0 | Email sending via SMTP |
| **Flask-Caching** | 2.4.1 | Redis cache (AppSettings, frequent data) |
| **Flask-Limiter** | 4.1.1 | Rate limiting on public endpoints |

### Database

| Technology | Version | Role |
|---|---|---|
| **MySQL** | ≥ 8.0 | Main relational database |
| **mysql-connector-python** | 26.7.0 | Python driver for MySQL |
| **SQLAlchemy** | 2.0.51 | ORM / query builder |
| **Alembic** (via Flask-Migrate) | - | Schema migrations |

### Cache

| Technology | Version | Role |
|---|---|---|
| **Redis** | 7-alpine | AppSettings cache, rate limiter counters, job queue (RQ) |
| **redis** (Python client) | 8.1.0 | Python client for Redis |

#### Per-request and per-instance caching (since 01/10/2026)

| Level | Where | What | Invalidation |
|---|---|---|---|
| HTTP request | `request.environ` (`_request_memo` in `settings_service.py`) | `SettingsService.get` values, missing keys included | `SettingsService.set`; 5 s expiry (the RQ worker keeps a request context open for its whole life) |
| HTTP request | `request.environ` (`app/__init__.py`, `event_slugs.py`) | Profile for date filters, navbar pages, event slug map per year/language | End of request |
| Redis | `setting:<key>` | `AppSetting` values (3600 s) and missing-key marker (60 s) | `SettingsService.set` / admin save |
| Model instance | `obj.__dict__['_translations_cache']` (`resolve_translation`, `exact_translation`, `prefetch_translations` in `models/base.py`) | An object's translations, active gadget variants | Any flush touching a `*Translation` or `GadgetVariant` row (`_TRANSLATIONS_VERSION` counter) |

Do not use `g` for this kind of memo: in tests and in the worker the app context stays open across requests, so `g` is not reset. SQLAlchemy's identity map holds weak references: a per-instance cache lasts only while the instance is referenced, which is why the event page route passes the template a dictionary of prefetched gadgets.

Other measures: `Order.items` stays `lazy='dynamic'` and admin lists load lines with one `IN` query per page; `build_grouped_notifications` uses `LIMIT` and a `GROUP BY`; the refund queue computes balances with one aggregate query and the net preview only for displayed rows; `url_for('static')` adds `?v=<mtime>` to repository assets; notification polling every 60 s, paused while the tab is hidden; Gunicorn with `max_requests = 1000` (jitter 100).

### Asynchronous work queues

| Library | Version | Role |
|---|---|---|
| **rq** | 1.16.2 | Background job queue on Redis - two queues (`high`/`low`), consumed by a dedicated worker process (`rq_worker.py`) |
| **rq-dashboard** | 0.9.0 | Read-only UI to inspect RQ queues/jobs, mounted at `/admin/jobs/dashboard` behind the `system.jobs_monitor` permission |

Runs on a queue instead of synchronously in the web process: email sending (single, receipt, ticket confirmation: `high` queue, retry with backoff, staff alert on definitive failure), email/Telegram broadcasts and bulk exports (badge ZIP, RUNTS PDF: `low` queue, single attempt, in-app notification to the requester on completion). The GDPR export (right to erasure) stays synchronous on purpose because it is an atomic, irreversible operation.

### Payments

| Library / Service | Version | Role |
|---|---|---|
| **stripe** (Python SDK) | 15.4.0 | Stripe Checkout + Stripe Terminal POS (server-side) |
| **PayPal REST API v2** | (direct HTTP via `requests`) | PayPal payments - create/capture order + webhook |
| Bank transfer (Bonifico) | - | Manual payment with staff verification |

> Stripe and PayPal are handled entirely server-side with redirects: the frontend loads neither Stripe.js nor the PayPal JS SDK.

### Document and image generation

| Library | Version | Role |
|---|---|---|
| **Pillow** | 12.3.0 | Fursuit badge rendering at 300 DPI (CR80 landscape) |
| **WeasyPrint** | 69.0 | PDF generation (fiscal receipts) - requires Cairo, Pango, HarfBuzz |
| **qrcode** | 8.2 | QR code generation for check-in and badges (server-side) |
| **openpyxl** | 3.1.5 | Excel file generation (room/RUNTS Modello D export) |

### Authentication and security

| Library | Role |
|---|---|
| **pyotp** 2.10.0 | TOTP / 2FA for staff accounts |
| **bleach** 6.4.0 | HTML sanitization on user input |
| **python-dotenv** 1.2.2 | Loading environment variables from `.env` |
| **secrets** (stdlib) | Generation of secure cryptographic tokens |

### External integrations

| Library / Service | Version | Role |
|---|---|---|
| **google-api-python-client** | 2.198.0 | Gmail API - email sending with OAuth2 |
| **google-auth-oauthlib** | 1.4.0 | OAuth2 for Google API |
| **requests** | 2.34.2 | HTTP client (PayPal API, Telegram Bot API) |
| **Telegram Bot API** | (direct HTTP) | Staff notifications, group invites, bot commands, webhook |

### Python utilities

| Library | Version | Role |
|---|---|---|
| **pytz** | 2026.3.post1 | Timezone handling (default `Europe/Rome`) |
| **pycountry** | 26.2.16 | ISO 3166 country list |

---

## Frontend

### CSS Framework

| Library | Version | CDN | Role |
|---|---|---|---|
| **Bootstrap** | 5.3.0 | Self-hosted (`static/vendor/`) | Layout, UI components, utility classes |
| **Bootstrap Icons** | 1.11.0 | Self-hosted (`static/vendor/`) | Inline SVG icons |
| **Flag Icons** | 6.6.6 | Self-hosted (`static/vendor/` + `static/css/flags.css`) | National flags (language selector, countries) |
| **intl-tel-input** (CSS) | 18.2.1 | Self-hosted (`static/vendor/intl-tel-input/`) | International phone input styling |

As of 2026-09-19 **every** frontend library is self-hosted from `static/vendor/`, none from an external CDN (except Google Analytics 4 and Microsoft Clarity, which have to call Google/Microsoft servers in real time: vendoring them makes no sense, and they stay behind cookie consent). This takes cdnjs.cloudflare.com, unpkg.com and cdn.jsdelivr.net out of the critical rendering chain, keeps staff scanner/check-in stations working on a shaky connection during an event, and cuts the number of third parties involved in loading a page. The repo has no build pipeline (npm/webpack/vite): every vendored library is downloaded and updated by hand, with per-version notes below.

Only two Bootstrap files are loaded: `bootstrap.subset.min.css` (a static subset of the classes used in the project, plus a safelist for the state classes added by JS) and `bootstrap.bundle.min.js`. The full `bootstrap.min.css`, kept as a fallback but never linked, was removed on 24/10/2026 (v1.136.0).

### Custom CSS (local)

| File | Role |
|---|---|
| `static/css/style.css` | Main application stylesheet |
| `static/css/cabinet-grotesk.css` | A single `@font-face` for variable Cabinet Grotesk (weights 100-900, `woff2` with `woff` fallback) |
| `static/css/inter-font.css` | Self-hosted `@font-face` for the Inter font (body font of the whole site) |
| `static/css/flags.css` | Minimal local replacement for flag-icons (IT/GB/FR/DE/ES flags from `static/vendor/flags/`) |

### Fonts

| Font | Format | Role |
|---|---|---|
| **Inter** | WOFF2, self-hosted (formerly Google Fonts) | Body font of the whole site (`--wo-font-body`) |
| **Cabinet Grotesk** | WOFF2 + WOFF, variable only | Heading font (`--wo-font-display`) for the site, admin and infopoint (browser only) |
| Custom user fonts | TTF / OTF | Custom fonts for fursuit badges (uploaded by the user, applied in Pillow rendering) |

Cabinet Grotesk: since 24/10/2026 (v1.136.0) only `CabinetGrotesk-Variable.woff2` and `CabinetGrotesk-Variable.woff` are left; the per-weight static files and every `.eot`/`.ttf` are gone. `infopoint.css` and `infopoint-editor.css` declare the same family on the variable `woff2` only. The PDF receipt (WeasyPrint) does not use Cabinet Grotesk: it comes out in DejaVu Sans, the container's system font.

### JavaScript - self-hosted libraries (`static/vendor/`)

| Library | Version | Role |
|---|---|---|
| **Bootstrap JS Bundle** | 5.3.0 | Interactive components (modal, dropdown, tooltip…) |
| **Cropper.js** | 1.5.13 | Profile photo and badge photo cropping |
| **TinyMCE** | 6.8.3 | Rich WYSIWYG editor (event descriptions, CMS pages) - full package vendored (icons/models/plugins/skins/themes), not just `tinymce.min.js`: the library loads those files dynamically based on which plugins/skin are chosen at runtime |
| **Monaco Editor** | 0.45.0 | In-browser file editor (admin `file_editor`) - syntax highlight, undo/redo, find/replace, Ctrl+S. The full `min/vs` folder is vendored (~13 MB, source maps excluded): language workers load lazily via the AMD loader and can't be safely trimmed without a dedicated build |
| **Chart.js** | 4.4.4 (now pinned everywhere, was unversioned in one spot) | Charts and statistics in the admin dashboard |
| **QRCode.js** | 1.0.0 | Client-side QR code generation (preview) |
| **html5-qrcode** | 2.3.8 (previously unpinned, `unpkg.com/html5-qrcode` always resolved to the latest release) | Webcam QR scanner (check-in/staff scanner station) |
| **intl-tel-input** | 18.2.1 | Phone number input with international prefix |

None of these need extra configuration for self-hosting: TinyMCE 6.x and Monaco resolve their own assets (plugins/skin/theme, language workers) relative to their own script/loader path, so there is no need to set `base_url`/`suffix` by hand.

### JavaScript - local files

| File | Role |
|---|---|
| `static/js/sortable.min.js` (SortableJS 1.15.2) | Drag & drop reordering (FAQ, departments, editor elements; since v1.136.0 also SEO social profiles, home sections, schedule rooms and legend, hero slides, touch included) |
| `static/js/main.js` | Global utilities - "dirty form" check (unsaved changes warning) |
| `static/js/auth.js` | Authentication logic (2FA, password change) |
| `static/js/auth_login.js` | Login page animations and UX |
| `static/js/geo-address.js` | Geographic address autocomplete/validation. On load it does not overwrite a saved postcode missing from the municipality's list (postcode list not always up to date) |
| `static/js/image-upload-dnd.js` | Drag & drop image upload |
| `static/js/wo-utils.js` | Shared `window.WO` helpers (since 2026-10-24, v1.136.0), loaded in the `<head>` of `base.html` and `base_admin.html` (after the `csrf-token` meta, before any other script, not deferred: usable at top level in page scripts; it depends neither on Bootstrap nor on the DOM at load time): `WO.esc` (HTML escape of `& < > " '`), `WO.showInlineAlert(container, message, type, {html, scroll})` (message as text, HTML only with `html:true`), `WO.csrfToken()`, `WO.fetchJson(url, {method, body, json, headers, withResponse, background})`, `WO.handleSessionLost(err)`, `WO.postForm(url, data)`, `WO.jsonData(id)` (object from a `<script type="application/json" id="...">`, `{}` if missing or invalid) |
| `static/js/base/*.js` | JS of the public `base.html` layout (since lotto 6 Task 12, v1.136.0), at the end of `<body>`: `nav.js` (mobile menu, shrinking navbar), `notifications.js` (bell: toast, dismiss, poll; logged-in users only), `cookie-banner.js` (cookie banner and preferences), `embed-consent.js` (consent gate for YouTube/Vimeo iframes, `defer`), `onboarding.js` (public profile/Telegram popups, `defer`, logged-in users with one of the two modals on the page only), `your-event.js` ("Your event" arrow, only with an active ticket), `layout.js` (`window.WO_DND_LABELS`, modal backdrop fix, `scroll-padding-top`) |
| `static/js/wo-tinymce.js` | Shared TinyMCE presets (v1.136.0): `WOTinymce.init(selector, preset, overrides)` and `WOTinymce.config(preset, overrides)`. Common base `skin: 'oxide-dark'`, `content_css: 'dark'`, `promotion: false`, `branding: false`; presets `page`, `page_embed`, `email`, `compact`, `gadget`, `profile`, `kit`, `kit_small`, `department`, `minutes`. Loaded after `vendor/tinymce/tinymce.min.js` on editor pages only; functions and values that differ from the preset are passed as overrides |
| `static/js/crop-upload.js` | Photo crop and upload with Cropper.js (v1.136.0): `WOCrop.open(file, {aspectRatio, width, height, filename, quality, uploadUrl, fields, onSuccess})`, used by the public profile (400x400 avatar) and badge photos (600x800), JPEG 0.9. Works with the `crop_modal` macro in `partials/_crop_modal.html`, which carries the translated error messages in `data-msg-*` attributes |
| `static/js/credit-payment-ui.js` | Residual credit preview and payment method choice (v1.136.0): `WOCreditPaymentUI.init(form, options)`, used by `events/checkout_payment.html`, `rooms/buy_room_confirm.html` and `orders/choose_payment_method.html`. UI only: the server recomputes the amounts |
| `static/js/profile-form.js` | Per-country personal data fields and age check (v1.136.0): `WOProfileForm.bindCountryFields`, `bindAgeCheck`, used by `admin/user_new.html` and the membership record |
| `static/js/pages/*.js` | JS of the most visited public pages: `event-detail.js` (event page), `event-rooms.js` (event rooms), `membership-record.js` (membership record), `hero-carousel.js` (hero carousel, one instance per `section.hero-carousel[data-carousel-id]`, `defer`) |

### Shared macros and partials

| File | Role |
|---|---|
| `templates/_ui_macros.html` | `sortable_header` (sortable column header, icons and `admin`/`dark` theme) and `pager` (`<ul class="pagination">` pagination) for admin and user lists (v1.136.0); each page builds its URLs with its own `href` macro |
| `templates/partials/_crop_modal.html` | `crop_modal` macro: crop dialog used by `crop-upload.js` |
| `templates/admin/_target_audience_selector.html` | Recipient selector for Telegram, Email and Notification communications |

### Maps

| Service | Mode | Role |
|---|---|---|
| **Google Maps** | Embed iframe (no API key) | Event location display |

### JavaScript - patterns and architecture

- No bundler (Webpack, Vite, etc.): vanilla ES6+ JS, in the templates or in files under `static/js/`
- AJAX via native `fetch()` for badge preview, font upload, check-in, POS polling
- CSRF protected via `X-CSRFToken` header on all mutating AJAX calls
- `WO.fetchJson` always sends `X-Requested-With: XMLHttpRequest` (the server answers JSON instead of a redirect) and `X-CSRFToken` on non-GET methods. Lost session, meaning `SESSION_EXPIRED` or any 401 JSON response with a `redirect` (`SESSION_INVALIDATED` when the password was changed elsewhere or the session was revoked, `ACCOUNT_DISABLED` when the account was disabled): alert with the server message and redirect to login; `CSRF_EXPIRED` (400): alert and page reload; HTML page instead of JSON (redirect to login): that page is opened, with the `next` parameter (if any) pointing back to the current page instead of the API URL. In these three cases the promise stays pending. With `background: true` (requests not started by the user, e.g. the `base.html` notification poll) there is no alert and no navigation in those three cases: the promise rejects with `err.sessionLost = true`, `err.code` (`SESSION_EXPIRED`, `SESSION_INVALIDATED`, `ACCOUNT_DISABLED`, `CSRF_EXPIRED`, `LOGIN_PAGE`) and `err.data` (the server JSON, if any). The caller decides what to do. The notification poll, present on every page, silently stops polling until the page is reloaded. The membership record autosave (`static/js/pages/membership-record.js`) stops and shows a warning at the top of the form without leaving the page, so the data already typed stays in the form. Pollers on pages that are useless without a session (assembly convocation, quorum in `admin/assembly/detail.html`, job status in `admin/job_status.html` and in the badge export) stop their loop and call `WO.handleSessionLost(err)`, which does once what a normal request would have done (alert and login, reload for `CSRF_EXPIRED`) and returns `true`; for any other error it returns `false` and does nothing. Other JSON responses (4xx included) resolve with the JSON (with `withResponse: true` with `{data, response}`, to read the HTTP status); non-JSON responses reject with `err.response` (body unread: PNG, ZIP). Every JSON call of the admin area (since lotto 6 Task 3) and of the public area (since Task 4: `base.html` notifications, badges, rooms, profile, security/2FA, login, registration, password reset, survey, ticket transfer) uses it; the remaining direct `fetch` calls (HTML partials, including the three modals of the rooms page, file downloads, infopoint HTML preview) still send `X-Requested-With` and, on POST, `X-CSRFToken: WO.csrfToken()`
- Complex interactivity (badge editor) implemented with modular inline JS in Jinja2 templates
- TinyMCE editors: always `WOTinymce.init` with a preset from `wo-tinymce.js`, never `tinymce.init` with a hand-written config (exception: `admin/infopoint.js`)
- In-page alerts with `WO.showInlineAlert`: the message goes in as text (decision of 24/10/2026); HTML only with `{html: true}` where it is really needed, currently only the successful registration message in `auth.js`
- Public layout and most visited pages (since lotto 6 Task 12): JS in cacheable static files (`static/js/base/`, `static/js/pages/`), template values (URLs, `_()` strings, flags) in a JSON `<script type="application/json" id="wo-base-data">` (layout) or `id="wo-page-data"` (page), rendered with `|tojson` and read with `WO.jsonData(id)`. Strings put into `innerHTML` go through `WO.esc`. Only `window.WOConsent` (needed before GA4/Clarity), GA4, Clarity, JSON-LD and the data JSON stay inline in `base.html`. Scripts stay classic scripts (not modules): functions called by markup `onclick` handlers stay global

---

## Infrastructure & DevOps

### Containers

| Technology | Version | Role |
|---|---|---|
| **Docker** | - | Containerization |
| **Docker Compose** | - | Multi-container orchestration |
| **willfarrell/autoheal** | latest | Automatic container restart on failed healthcheck |

### Production containers

| Container | Base image | Role |
|---|---|---|
| `connet_web` | `python:3.11-slim` | Flask app + Gunicorn |
| `connet_worker` | `python:3.11-slim` (same image as `web`) | RQ worker (`rq_worker.py`) - consumes the `high`/`low` queues |
| `connet_redis` | `redis:7-alpine` | In-memory cache + RQ queue broker |
| `connet_autoheal` | `willfarrell/autoheal` | Healthcheck monitor |

### Docker network

| Component | Detail |
|---|---|
| Bridge network | `connet_net` - subnet `172.31.0.0/24` |
| Fixed web IP | `172.31.0.4` |
| Fixed redis IP | `172.31.0.5` |
| Worker IP | dynamic (no fixed IP - never receives inbound connections) |
| Exposed port | `127.0.0.1:5000` (reverse proxy in front) |

### Operating system and system dependencies

| Component | Detail |
|---|---|
| Host OS | Ubuntu (kernel 6.8) |
| Python runtime | 3.11 (Debian slim in the container) |
| **libpango / libpangoft2** | Text rendering for WeasyPrint (PDF) |
| **libcairo2** | Vector graphics for WeasyPrint |
| **libharfbuzz** | Font shaping for WeasyPrint |
| **libjpeg / libopenjp2** | Image codecs for Pillow |
| **libffi** | FFI for cryptographic dependencies |

### Infrastructure security

| Tool | Role |
|---|---|
| **fail2ban** | Automatic IP ban on failed logins (parsing `error_login.log`) |
| **Certbot** | TLS certificates - Let's Encrypt |
| **certbot-dns-cloudflare** | DNS challenge plugin for Let's Encrypt |
| Reverse proxy (nginx) | Terminates TLS, passes headers to Flask (`ProxyFix x_for=1`) |

---

## Development tools

| Tool | Role |
|---|---|
| **Flask-Migrate / Alembic** | Database migrations |
| `upgrade-db.py` | Auto-healing script for migrations (handles multi-head, missing version) |
| `init-setup.py` | Seed/sync roles, permissions, AppSettings (idempotent, re-run on every deploy that adds one) |
| `seed-content.py` | Seed starter editorial content (one-off, separate from init-setup.py since 2026-09-21) |
| **pybabel** | Extraction, update and compilation of `.po` / `.mo` translations |
| **git** | Version control |
| `docker-compose.svil.yml` | Docker variant for local development (public port 5000, autoheal disabled) |
| **pytest** 8.3.3 | Automated test suite (only runs against the dedicated `connet_svil_test` DB) |
| **ruff** | Linter (E/F/W/I rules in `pyproject.toml`) - no formatter such as `black` |
| `node --test` (Node 22, no npm) | Tests of pure JS in `test/js/*.test.mjs` (fake fetch and DOM written in the test). From `portale/`: `node --test connet-suite/test/js/*.test.mjs` (Node 22 does not accept a directory as argument) |
| `scripts/frontend_smoke.py` (Playwright 1.62.0, on the host) | Browser smoke: `--pages /,/it/ --out <dir> [--login staff\|user] [--viewports 390x844,1440x900]`. Headless Chromium on `https://sviluppo.wildout.eu`, screenshot per page and viewport, count of console/pageerror errors and HTTP >= 400, exit code 1 if any. `--login` creates a throwaway `qa_smoke_*` user in `connet_svil` (staff = Admin role), logs in through the real form and deletes it at the end; refuses to run if the container DB is not `connet_svil`. Install: `python3 -m pip install --target <dir> playwright==1.62.0` and `PYTHONPATH=<dir>`. Login is limited to 5 attempts per minute: the script logs in once per run, so run it once per role with all the pages |

### CI pipeline (GitHub Actions)

Workflow `.github/workflows/tests.yml`, run on every Pull Request and push to `main`, 6 independent jobs:

| Job | Checks |
|---|---|
| `pytest` | Full suite against ephemeral MySQL 8 + Redis (runner services), safety guard `DB_NAME=connet_svil_test` |
| `alembic-heads` | Exactly one Alembic "head" revision - blocks the merge if multiple unmerged heads remain |
| `i18n-check` | Sync between `_()` strings and EN translations (`scripts/ci_check_i18n.py`) |
| `ruff` | Lint (`ruff check .`, rules from `pyproject.toml`) |
| `docker-build` | Verification build of the production Docker image (`Dockerfile`), no push |
| `secret-scan` | `gitleaks` across the entire repository history (`.gitleaks.toml`/`.gitleaksignore` for known exceptions) |

---

## External services

| Service | Role |
|---|---|
| **Stripe** | Card payments + POS (Stripe Terminal) |
| **PayPal** | PayPal payments (REST API v2) |
| **Telegram Bot API** | Real-time staff notifications, group invites, bot commands |
| **Gmail API** (OAuth2) | Email sending via Gmail account |
| **SMTP** (generic) | Alternative email sending to Gmail API |
| **Let's Encrypt** | Free TLS certificates |
| **Cloudflare** | DNS |
| **Google Maps** | Map embeds for event locations |
| **Google Analytics 4** | Traffic measurement - optional, requires cookie consent under the "Measurement" category |
| **Microsoft Clarity** | Heatmap/session recording - optional, requires cookie consent under the "Measurement" category |

> Per-page meta tags, sitemap, robots.txt, JSON-LD structured data and `llms.txt` are covered in [`README-SEO_EN.md`](README-SEO_EN.md). The cookie consent mechanism gating GA4/Clarity is documented in [`README-COOKIES_EN.md`](README-COOKIES_EN.md).
