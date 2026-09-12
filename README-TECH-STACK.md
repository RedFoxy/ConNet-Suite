# Tech Stack - ConNet Suite

*[Read in English](README-TECH-STACK_EN.md)*

Elenco di linguaggi, framework, librerie, servizi e strumenti usati nel progetto.

> Nota: `requirements.txt` fissa la versione solo di `pytest==8.3.3`, `rq==1.16.2` e `rq-dashboard==0.9.0`. Tutti gli altri numeri di versione in questa pagina sono quelli rilevati al momento della stesura del documento, non un pin: a ogni build `pip` può installarne una più recente.

---

## Linguaggi

| Linguaggio | Dove |
|---|---|
| **Python 3.11** | Backend applicativo (tutta la logica server) |
| **HTML5 / Jinja2** | Template server-side |
| **CSS3** | Stile frontend (custom + librerie) |
| **JavaScript ES6+** | Frontend interattivo (vanilla JS, nessun bundler/transpiler) |
| **SQL** | Query tramite ORM SQLAlchemy + migrazioni Alembic |

---

## Backend

### Framework principale

| Libreria | Versione | Ruolo |
|---|---|---|
| **Flask** | 3.1.3 | Web framework (app factory + blueprint) |
| **Gunicorn** | 26.0.0 | WSGI server (`gthread`, 4 workers × 2 thread) |

### Estensioni Flask

| Libreria | Versione | Ruolo |
|---|---|---|
| **Flask-SQLAlchemy** | 3.1.1 | ORM - accesso al database |
| **Flask-Migrate** | 4.1.0 | Migrazioni DB via Alembic |
| **Flask-Login** | 0.6.3 | Gestione sessioni utente / autenticazione |
| **Flask-WTF** | 1.3.0 | Form + protezione CSRF |
| **WTForms** | 3.2.2 | Validazione form |
| **Flask-Babel** | 4.0.0 | Internazionalizzazione - lingue `it` / `en` |
| **Flask-Mail** | 0.10.0 | Invio email via SMTP |
| **Flask-Caching** | 2.4.1 | Cache Redis (AppSettings, dati frequenti) |
| **Flask-Limiter** | 4.1.1 | Rate limiting su endpoint pubblici |

### Database

| Tecnologia | Versione | Ruolo |
|---|---|---|
| **MySQL** | ≥ 8.0 | Database relazionale principale |
| **mysql-connector-python** | 26.7.0 | Driver Python per MySQL |
| **SQLAlchemy** | 2.0.51 | ORM / query builder |
| **Alembic** (via Flask-Migrate) | - | Migrazioni schema |

### Cache

| Tecnologia | Versione | Ruolo |
|---|---|---|
| **Redis** | 7-alpine | Cache AppSettings, contatori rate limiter, coda job (RQ) |
| **redis** (client Python) | 8.1.0 | Client Python per Redis |

### Code di lavoro asincrone

| Libreria | Versione | Ruolo |
|---|---|---|
| **rq** | 1.16.2 | Coda job in background su Redis - due code (`high`/`low`), consumate da un processo worker dedicato (`rq_worker.py`) |
| **rq-dashboard** | 0.9.0 | UI di sola lettura per ispezionare le code/job RQ, montata su `/admin/jobs/dashboard` dietro il permesso `system.jobs_monitor` |

Girano su coda invece che sincroni nel processo web: invio email (singolo, ricevuta, conferma biglietto - coda `high`, retry con backoff, alert staff su fallimento definitivo), broadcast email/Telegram ed export bulk (ZIP badge, PDF RUNTS - coda `low`, un solo tentativo, notifica in-app al richiedente al completamento). L'export GDPR (diritto all'oblio) resta sincrono di proposito: è un'operazione atomica e irreversibile, non un export come gli altri.

### Pagamenti

| Libreria / Servizio | Versione | Ruolo |
|---|---|---|
| **stripe** (SDK Python) | 15.4.0 | Stripe Checkout + Stripe Terminal POS (server-side) |
| **PayPal REST API v2** | (HTTP diretto via `requests`) | Pagamenti PayPal - create/capture order + webhook |
| Bonifico bancario | - | Pagamento manuale con verifica staff |

> Stripe e PayPal sono gestiti interamente server-side con redirect: il frontend non carica né Stripe.js né il PayPal JS SDK.

### Generazione documenti e immagini

| Libreria | Versione | Ruolo |
|---|---|---|
| **Pillow** | 12.3.0 | Rendering badge fursuit a 300 DPI (CR80 landscape) |
| **WeasyPrint** | 69.0 | Generazione PDF (ricevute fiscali) - richiede Cairo, Pango, HarfBuzz |
| **qrcode** | 8.2 | Generazione QR code per check-in e badge (lato server) |
| **openpyxl** | 3.1.5 | Generazione file Excel (export camere/RUNTS Modello D) |

### Autenticazione e sicurezza

| Libreria | Ruolo |
|---|---|
| **pyotp** 2.10.0 | TOTP / 2FA per account staff |
| **bleach** 6.4.0 | Sanitizzazione HTML su input utente |
| **email-validator** 2.3.0 | Validazione indirizzi email |
| **python-dotenv** 1.2.2 | Caricamento variabili d'ambiente da `.env` |
| **secrets** (stdlib) | Generazione token crittografici sicuri |

### Integrazioni esterne

| Libreria / Servizio | Versione | Ruolo |
|---|---|---|
| **google-api-python-client** | 2.198.0 | Gmail API - invio email con OAuth2 |
| **google-auth-oauthlib** | 1.4.0 | OAuth2 per Google API |
| **requests** | 2.34.2 | HTTP client (PayPal API, Telegram Bot API) |
| **Telegram Bot API** | (HTTP diretto) | Notifiche staff, inviti gruppi, comandi bot, webhook |

### Utilità Python

| Libreria | Versione | Ruolo |
|---|---|---|
| **python-dateutil** | 2.9.0 | Parsing e calcolo date |
| **pytz** | 2026.3.post1 | Gestione timezone (default `Europe/Rome`) |
| **pycountry** | 26.2.16 | Elenco paesi ISO 3166 |

---

## Frontend

### CSS Framework

| Libreria | Versione | CDN | Ruolo |
|---|---|---|---|
| **Bootstrap** | 5.3.0 | Self-hosted (`static/vendor/`) | Layout, componenti UI, utility classes |
| **Bootstrap Icons** | 1.11.0 | Self-hosted (`static/vendor/`) | Icone SVG inline |
| **Flag Icons** | 6.6.6 | Self-hosted (`static/vendor/` + `static/css/flags.css`) | Bandiere nazionali (selettore lingua, paesi) |
| **intl-tel-input** (CSS) | 18.2.1 | jsdelivr | Stile input telefono internazionale |

Bootstrap, Bootstrap Icons e le bandiere IT/GB vengono da `static/vendor/`, non da jsdelivr/cdnjs: tolgono due domini esterni dalla catena di rendering critica (dettagli nel commento in `app/templates/base.html`).

### CSS custom (locali)

| File | Ruolo |
|---|---|
| `static/css/style.css` | Stile principale dell'applicazione |
| `static/css/style-legacy.css` | Stile legacy per sezioni più datate |
| `static/css/cabinet-grotesk.css` | `@font-face` per il font UI admin Cabinet Grotesk |
| `static/css/inter-font.css` | `@font-face` self-hosted per il font Inter (font body dell'intero sito) |
| `static/css/flags.css` | Sostituto locale minimale di flag-icons (bandiere IT/GB da `static/vendor/flags/`) |

### Font

| Font | Formato | Ruolo |
|---|---|---|
| **Inter** | WOFF2, self-hosted (ex Google Fonts) | Font body dell'intero sito (`--wo-font-body`) |
| **Cabinet Grotesk** | TTF + WOFF2 + variabile | Font UI area admin (solo browser) |
| Font custom utente | TTF / OTF | Font personalizzati per badge fursuit (caricati via upload, applicati in stampa Pillow) |

### JavaScript - librerie CDN

| Libreria | Versione | CDN | Ruolo |
|---|---|---|---|
| **Bootstrap JS Bundle** | 5.3.0 | jsdelivr | Componenti interattivi (modal, dropdown, tooltip…) |
| **Cropper.js** | 1.5.13 | cdnjs | Ritaglio foto profilo e foto badge |
| **TinyMCE** | 6.8.3 | cdnjs | Editor WYSIWYG ricco (descrizioni eventi, pagine CMS) |
| **Monaco Editor** | 0.45.0 | cdnjs | Editor file in-browser (admin `file_editor`) - syntax highlight, undo/redo, trova/sostituisce, Ctrl+S |
| **Chart.js** | 4.4.4 (statistiche camere), non versionato altrove | jsdelivr | Grafici e statistiche nella dashboard admin |
| **QRCode.js** | 1.0.0 | cdnjs | Generazione QR code lato client (anteprima) |
| **html5-qrcode** | latest | unpkg | Scanner QR da webcam (check-in nella dashboard staff) |
| **intl-tel-input** | 18.2.1 | jsdelivr | Input numero di telefono con prefisso internazionale |

### JavaScript - file locali

| File | Ruolo |
|---|---|
| `static/js/sortable.min.js` (SortableJS 1.15.2) | Drag & drop riordinamento (FAQ, reparti, elementi editor) |
| `static/js/main.js` | Utility globali - "dirty form" check (avviso modifiche non salvate) |
| `static/js/auth.js` | Logica autenticazione (2FA, cambio password) |
| `static/js/auth_login.js` | Animazioni e UX pagina login |
| `static/js/geo-address.js` | Autocomplete/validazione indirizzi geografici |
| `static/js/image-upload-dnd.js` | Drag & drop upload immagini |

### Mappe

| Servizio | Modalità | Ruolo |
|---|---|---|
| **Google Maps** | Embed iframe (nessuna API key) | Visualizzazione posizione location eventi |

### JavaScript - pattern e architettura

- Nessun bundler (Webpack, Vite, ecc.) - tutto vanilla JS ES6+ direttamente nei template
- AJAX via `fetch()` nativo per preview badge, upload font, check-in, POS polling
- CSRF protetto via header `X-CSRFToken` su tutte le chiamate AJAX mutanti
- Interattività complessa (badge editor) implementata con JS modulare inline nei template Jinja2

---

## Infrastruttura & DevOps

### Container

| Tecnologia | Versione | Ruolo |
|---|---|---|
| **Docker** | - | Containerizzazione |
| **Docker Compose** | - | Orchestrazione multi-container |
| **willfarrell/autoheal** | latest | Restart automatico container con healthcheck fallito |

### Container in produzione

| Container | Immagine base | Ruolo |
|---|---|---|
| `connet_web` | `python:3.11-slim` | App Flask + Gunicorn |
| `connet_worker` | `python:3.11-slim` (stessa immagine di `web`) | Worker RQ (`rq_worker.py`) - consuma le code `high`/`low` |
| `connet_redis` | `redis:7-alpine` | Cache in-memory + broker code RQ |
| `connet_autoheal` | `willfarrell/autoheal` | Monitor healthcheck |

### Rete Docker

| Componente | Dettaglio |
|---|---|
| Bridge network | `connet_net` - subnet `172.31.0.0/24` |
| IP fisso web | `172.31.0.4` |
| IP fisso redis | `172.31.0.5` |
| IP worker | dinamico (nessun IP fisso - non riceve mai connessioni in ingresso) |
| Porta esposta | `127.0.0.1:5000` (reverse proxy davanti) |

### Sistema operativo e dipendenze di sistema

| Componente | Dettaglio |
|---|---|
| OS host | Ubuntu (kernel 6.8) |
| Python runtime | 3.11 (Debian slim nel container) |
| **libpango / libpangoft2** | Rendering testo per WeasyPrint (PDF) |
| **libcairo2** | Grafica vettoriale per WeasyPrint |
| **libharfbuzz** | Shaping font per WeasyPrint |
| **libjpeg / libopenjp2** | Codec immagini per Pillow |
| **libffi** | FFI per dipendenze crittografiche |

### Sicurezza infrastrutturale

| Strumento | Ruolo |
|---|---|
| **fail2ban** | Ban automatico IP su login falliti (parsing `error_login.log`) |
| **Certbot** | Certificati TLS - Let's Encrypt |
| **certbot-dns-cloudflare** | Plugin DNS challenge per Let's Encrypt |
| Reverse proxy (nginx) | Termina TLS, passa header a Flask (`ProxyFix x_for=1`) |

---

## Strumenti di sviluppo

| Strumento | Ruolo |
|---|---|
| **Flask-Migrate / Alembic** | Migrazioni database |
| `upgrade-db.py` | Script auto-healing per migrazioni (gestisce multi-head, missing version) |
| `init-setup.py` | Seed iniziale ruoli, permessi, AppSettings (idempotente) |
| **pybabel** | Estrazione, aggiornamento e compilazione traduzioni `.po` / `.mo` |
| **git** | Version control |
| `docker-compose.svil.yml` | Variante Docker per sviluppo locale (porta 5000 pubblica, autoheal disabilitato) |
| **pytest** 8.3.3 | Suite di test automatici (gira solo contro il DB dedicato `connet_svil_test`) |

---

## Servizi esterni

| Servizio | Ruolo |
|---|---|
| **Stripe** | Pagamenti carta + POS (Stripe Terminal) |
| **PayPal** | Pagamenti PayPal (REST API v2) |
| **Telegram Bot API** | Notifiche staff real-time, inviti gruppi, comandi bot |
| **Gmail API** (OAuth2) | Invio email tramite account Gmail |
| **SMTP** (generico) | Invio email alternativo a Gmail API |
| **Let's Encrypt** | Certificati TLS gratuiti |
| **Cloudflare** | DNS |
| **Google Maps** | Embed mappe per location eventi |
| **Google Analytics 4** | Misurazione traffico - opzionale, richiede consenso cookie categoria "Misurazione" |
| **Microsoft Clarity** | Heatmap/session recording - opzionale, richiede consenso cookie categoria "Misurazione" |

> Meta tag per pagina, sitemap, robots.txt, dati strutturati JSON-LD e `llms.txt` sono in [`README-SEO.md`](README-SEO.md). Il consenso cookie che sblocca GA4/Clarity è documentato in [`README-COOKIES.md`](README-COOKIES.md).
