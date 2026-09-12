# Tech Stack - ConNet Suite

*[Leggi in italiano](README-TECH-STACK.md)*

List of languages, frameworks, libraries, services and tools used in the project.

> Note: `requirements.txt` only pins `pytest==8.3.3`, `rq==1.16.2` and `rq-dashboard==0.9.0`. Every other version number in this page is what was detected when the document was written, not a pin: `pip` may install a newer one on the next build.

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

### Asynchronous work queues

| Library | Version | Role |
|---|---|---|
| **rq** | 1.16.2 | Background job queue on Redis - two queues (`high`/`low`), consumed by a dedicated worker process (`rq_worker.py`) |
| **rq-dashboard** | 0.9.0 | Read-only UI to inspect RQ queues/jobs, mounted at `/admin/jobs/dashboard` behind the `system.jobs_monitor` permission |

Runs on a queue instead of synchronously in the web process: email sending (single, receipt, ticket confirmation - `high` queue, retry with backoff, staff alert on definitive failure), email/Telegram broadcasts and bulk exports (badge ZIP, RUNTS PDF - `low` queue, single attempt, in-app notification to the requester on completion). The GDPR export (right to erasure) stays synchronous on purpose: it's an atomic, irreversible operation, not an export like the others.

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
| **email-validator** 2.3.0 | Email address validation |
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
| **python-dateutil** | 2.9.0 | Date parsing and calculation |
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
| **intl-tel-input** (CSS) | 18.2.1 | jsdelivr | International phone input styling |

Bootstrap, Bootstrap Icons and the IT/GB flags come from `static/vendor/`, not jsdelivr/cdnjs: that removes two external domains from the critical rendering chain (details in the comment in `app/templates/base.html`).

### Custom CSS (local)

| File | Role |
|---|---|
| `static/css/style.css` | Main application stylesheet |
| `static/css/style-legacy.css` | Legacy style for older sections |
| `static/css/cabinet-grotesk.css` | `@font-face` for the Cabinet Grotesk admin UI font |
| `static/css/inter-font.css` | Self-hosted `@font-face` for the Inter font (body font of the whole site) |
| `static/css/flags.css` | Minimal local replacement for flag-icons (IT/GB flags from `static/vendor/flags/`) |

### Fonts

| Font | Format | Role |
|---|---|---|
| **Inter** | WOFF2, self-hosted (formerly Google Fonts) | Body font of the whole site (`--wo-font-body`) |
| **Cabinet Grotesk** | TTF + WOFF2 + variable | Admin area UI font (browser only) |
| Custom user fonts | TTF / OTF | Custom fonts for fursuit badges (uploaded by the user, applied in Pillow rendering) |

### JavaScript - CDN libraries

| Library | Version | CDN | Role |
|---|---|---|---|
| **Bootstrap JS Bundle** | 5.3.0 | jsdelivr | Interactive components (modal, dropdown, tooltip…) |
| **Cropper.js** | 1.5.13 | cdnjs | Profile photo and badge photo cropping |
| **TinyMCE** | 6.8.3 | cdnjs | Rich WYSIWYG editor (event descriptions, CMS pages) |
| **Monaco Editor** | 0.45.0 | cdnjs | In-browser file editor (admin `file_editor`) - syntax highlight, undo/redo, find/replace, Ctrl+S |
| **Chart.js** | 4.4.4 (room statistics), unversioned elsewhere | jsdelivr | Charts and statistics in the admin dashboard |
| **QRCode.js** | 1.0.0 | cdnjs | Client-side QR code generation (preview) |
| **html5-qrcode** | latest | unpkg | Webcam QR scanner (check-in in the staff dashboard) |
| **intl-tel-input** | 18.2.1 | jsdelivr | Phone number input with international prefix |

### JavaScript - local files

| File | Role |
|---|---|
| `static/js/sortable.min.js` (SortableJS 1.15.2) | Drag & drop reordering (FAQ, departments, editor elements) |
| `static/js/main.js` | Global utilities - "dirty form" check (unsaved changes warning) |
| `static/js/auth.js` | Authentication logic (2FA, password change) |
| `static/js/auth_login.js` | Login page animations and UX |
| `static/js/geo-address.js` | Geographic address autocomplete/validation |
| `static/js/image-upload-dnd.js` | Drag & drop image upload |

### Maps

| Service | Mode | Role |
|---|---|---|
| **Google Maps** | Embed iframe (no API key) | Event location display |

### JavaScript - patterns and architecture

- No bundler (Webpack, Vite, etc.) - everything is vanilla ES6+ JS directly in the templates
- AJAX via native `fetch()` for badge preview, font upload, check-in, POS polling
- CSRF protected via `X-CSRFToken` header on all mutating AJAX calls
- Complex interactivity (badge editor) implemented with modular inline JS in Jinja2 templates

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
| `init-setup.py` | Initial seed for roles, permissions, AppSettings (idempotent) |
| **pybabel** | Extraction, update and compilation of `.po` / `.mo` translations |
| **git** | Version control |
| `docker-compose.svil.yml` | Docker variant for local development (public port 5000, autoheal disabled) |
| **pytest** 8.3.3 | Automated test suite (only runs against the dedicated `connet_svil_test` DB) |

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
