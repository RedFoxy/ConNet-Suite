# Tech Stack - ConNet Suite

*[Read in English](README-TECH-STACK_EN.md)*

Elenco di linguaggi, framework, librerie, servizi e strumenti usati nel progetto.

> Nota: dal 19/09/2026 `requirements.txt` fissa (`==`) la versione di **tutte** le dipendenze dirette, non solo `rq`/`rq-dashboard`/`pytest` come in precedenza, quindi `pip install` non installa mai una versione diversa da quella verificata. I numeri di versione in questa pagina rispecchiano quei pin; per aggiornarne una consapevolmente, cambiare il numero in `requirements.txt`, ricostruire l'immagine e far girare la suite di test prima di committare.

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

#### Cache per richiesta e per istanza (dal 01/10/2026)

| Livello | Dove | Cosa | Invalidazione |
|---|---|---|---|
| Richiesta HTTP | `request.environ` (`_request_memo` in `settings_service.py`) | Valori di `SettingsService.get`, chiavi assenti incluse | `SettingsService.set`; scadenza 5 s (il worker RQ tiene aperto un request context per tutta la vita) |
| Richiesta HTTP | `request.environ` (`app/__init__.py`, `event_slugs.py`) | Profilo per i filtri data, pagine navbar, mappa slug evento per anno/lingua | Fine richiesta |
| Redis | `setting:<chiave>` | Valori `AppSetting` (3600 s) e marcatore di chiave assente (60 s) | `SettingsService.set` / salvataggio admin |
| Istanza modello | `obj.__dict__['_translations_cache']` (`resolve_translation`, `exact_translation`, `prefetch_translations` in `models/base.py`) | Traduzioni di un oggetto, varianti attive dei gadget | Qualunque flush che tocca una riga `*Translation` o `GadgetVariant` (contatore `_TRANSLATIONS_VERSION`) |

Non usare `g` per memo di questo tipo: nei test e nel worker l'app context resta aperto tra una richiesta e l'altra, quindi `g` non si azzera. L'identity map di SQLAlchemy tiene riferimenti deboli: una cache per istanza vale solo finché l'istanza è referenziata, motivo per cui la route della pagina evento passa al template un dizionario dei gadget già precaricati.

Altre misure: `Order.items` resta `lazy='dynamic'` e le liste admin caricano le righe con una query `IN` per pagina; `build_grouped_notifications` usa `LIMIT` e una `GROUP BY`; la coda rimborsi calcola i saldi con una query aggregata e l'anteprima del netto solo per le righe mostrate; `url_for('static')` aggiunge `?v=<mtime>` agli asset del repository; polling notifiche a 60 s, sospeso con la scheda nascosta; Gunicorn con `max_requests = 1000` (jitter 100).

### Code di lavoro asincrone

| Libreria | Versione | Ruolo |
|---|---|---|
| **rq** | 1.16.2 | Coda job in background su Redis - due code (`high`/`low`), consumate da un processo worker dedicato (`rq_worker.py`) |
| **rq-dashboard** | 0.9.0 | UI di sola lettura per ispezionare le code/job RQ, montata su `/admin/jobs/dashboard` dietro il permesso `system.jobs_monitor` |

Girano su coda invece che sincroni nel processo web: invio email (singolo, ricevuta, conferma biglietto: coda `high`, retry con backoff, alert staff su fallimento definitivo), broadcast email/Telegram ed export bulk (ZIP badge, PDF RUNTS: coda `low`, un solo tentativo, notifica in-app al richiedente al completamento). L'export GDPR (diritto all'oblio) resta sincrono di proposito perché è un'operazione atomica e irreversibile.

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
| **intl-tel-input** (CSS) | 18.2.1 | Self-hosted (`static/vendor/intl-tel-input/`) | Stile input telefono internazionale |

Dal 19/09/2026 **tutte** le librerie frontend sono self-hosted da `static/vendor/`, nessuna da CDN esterna (eccetto Google Analytics 4 e Microsoft Clarity, che devono chiamare in tempo reale i server Google/Microsoft: non ha senso vendorizzarli e restano subordinati al consenso cookie). Così cdnjs.cloudflare.com, unpkg.com e cdn.jsdelivr.net escono dalla catena di rendering critica, le postazioni scanner/check-in dello staff funzionano anche con una connessione instabile durante un evento e ci sono meno terze parti coinvolte nel caricamento della pagina. Il repo non ha una pipeline di build (npm/webpack/vite): ogni libreria vendorizzata si scarica e si aggiorna a mano, con le note per versione qui sotto.

Di Bootstrap si caricano solo `bootstrap.subset.min.css` (subset statico delle classi usate nel progetto, più una safelist per le classi di stato aggiunte dal JS) e `bootstrap.bundle.min.js`. Il `bootstrap.min.css` completo, tenuto come ripiego ma mai collegato, è stato tolto il 24/10/2026 (v1.136.0).

### CSS custom (locali)

| File | Ruolo |
|---|---|
| `static/css/style.css` | Stile principale dell'applicazione |
| `static/css/cabinet-grotesk.css` | Una sola `@font-face` per Cabinet Grotesk variabile (pesi 100-900, `woff2` con ripiego `woff`) |
| `static/css/inter-font.css` | `@font-face` self-hosted per il font Inter (font body dell'intero sito) |
| `static/css/flags.css` | Sostituto locale minimale di flag-icons (bandiere IT/GB/FR/DE/ES da `static/vendor/flags/`) |

### Font

| Font | Formato | Ruolo |
|---|---|---|
| **Inter** | WOFF2, self-hosted (ex Google Fonts) | Font body dell'intero sito (`--wo-font-body`) |
| **Cabinet Grotesk** | WOFF2 + WOFF, solo variabile | Font dei titoli (`--wo-font-display`) di sito, admin e infopoint (solo browser) |
| Font custom utente | TTF / OTF | Font personalizzati per badge fursuit (caricati via upload, applicati in stampa Pillow) |

Cabinet Grotesk: dal 24/10/2026 (v1.136.0) restano solo `CabinetGrotesk-Variable.woff2` e `CabinetGrotesk-Variable.woff`; tolti i file statici per peso e tutti i `.eot`/`.ttf`. `infopoint.css` e `infopoint-editor.css` dichiarano la stessa famiglia sul solo `woff2` variabile. La ricevuta PDF (WeasyPrint) non usa Cabinet Grotesk: esce in DejaVu Sans, il font di sistema del container.

### JavaScript - librerie self-hosted (`static/vendor/`)

| Libreria | Versione | Ruolo |
|---|---|---|
| **Bootstrap JS Bundle** | 5.3.0 | Componenti interattivi (modal, dropdown, tooltip…) |
| **Cropper.js** | 1.5.13 | Ritaglio foto profilo e foto badge |
| **TinyMCE** | 6.8.3 | Editor WYSIWYG ricco (descrizioni eventi, pagine CMS) - pacchetto completo vendorizzato (icons/models/plugins/skins/themes), non solo `tinymce.min.js`: la libreria carica quei file dinamicamente in base a plugin/skin scelti a runtime |
| **Monaco Editor** | 0.45.0 | Editor file in-browser (admin `file_editor`) - syntax highlight, undo/redo, trova/sostituisce, Ctrl+S. Vendorizzata la cartella `min/vs` completa (~13 MB, source map esclusi): i language worker si caricano pigramente via AMD loader, non isolabili in modo sicuro senza una build dedicata |
| **Chart.js** | 4.4.4 (fissata ovunque, prima non versionata in un punto) | Grafici e statistiche nella dashboard admin |
| **QRCode.js** | 1.0.0 | Generazione QR code lato client (anteprima) |
| **html5-qrcode** | 2.3.8 (prima non fissata, `unpkg.com/html5-qrcode` risolveva sempre all'ultima release) | Scanner QR da webcam (check-in/postazione scanner staff) |
| **intl-tel-input** | 18.2.1 | Input numero di telefono con prefisso internazionale |

Nessuna versione richiede configurazione aggiuntiva per il self-hosting: TinyMCE 6.x e Monaco risolvono i propri asset (plugin/skin/tema, language worker) relativamente al path del proprio script/loader, non serve impostare `base_url`/`suffix` a mano.

### JavaScript - file locali

| File | Ruolo |
|---|---|
| `static/js/sortable.min.js` (SortableJS 1.15.2) | Drag & drop riordinamento (FAQ, reparti, elementi editor; dalla v1.136.0 anche profili social SEO, sezioni home, sale e legenda del programma, slide hero, anche al tocco) |
| `static/js/main.js` | Utility globali - "dirty form" check (avviso modifiche non salvate) |
| `static/js/auth.js` | Logica autenticazione (2FA, cambio password) |
| `static/js/auth_login.js` | Animazioni e UX pagina login |
| `static/js/geo-address.js` | Autocomplete/validazione indirizzi geografici. Al caricamento non sovrascrive un CAP già salvato che non compare nell'elenco del comune (elenco CAP non sempre aggiornato) |
| `static/js/image-upload-dnd.js` | Drag & drop upload immagini |
| `static/js/wo-utils.js` | Helper comuni `window.WO` (dal 24/10/2026, v1.136.0), caricato nell'`<head>` di `base.html` e `base_admin.html` (dopo il meta `csrf-token`, prima di ogni altro script, senza defer: usabile anche a livello top-level negli script di pagina; non dipende da Bootstrap né dal DOM al caricamento): `WO.esc` (escape HTML di `& < > " '`), `WO.showInlineAlert(container, messaggio, tipo, {html, scroll})` (messaggio come testo, HTML solo con `html:true`), `WO.csrfToken()`, `WO.fetchJson(url, {method, body, json, headers, withResponse, background})`, `WO.handleSessionLost(err)`, `WO.postForm(url, dati)`, `WO.jsonData(id)` (oggetto da un `<script type="application/json" id="...">`, `{}` se manca o non valido) |
| `static/js/base/*.js` | JS del layout pubblico `base.html` (dal Task 12 del lotto 6, v1.136.0), a fine `<body>`: `nav.js` (menu mobile, navbar che si restringe), `notifications.js` (campanella: toast, chiusura, poll; solo utenti loggati), `cookie-banner.js` (banner e preferenze cookie), `embed-consent.js` (gate consenso per gli iframe YouTube/Vimeo, `defer`), `onboarding.js` (popup profilo pubblico/Telegram, `defer`, solo loggati con uno dei due modali in pagina), `your-event.js` (freccia "Il tuo evento", solo con un biglietto attivo), `layout.js` (`window.WO_DND_LABELS`, fix backdrop modali, `scroll-padding-top`) |
| `static/js/wo-tinymce.js` | Preset TinyMCE condivisi (v1.136.0): `WOTinymce.init(selector, preset, overrides)` e `WOTinymce.config(preset, overrides)`. Base comune `skin: 'oxide-dark'`, `content_css: 'dark'`, `promotion: false`, `branding: false`; preset `page`, `page_embed`, `email`, `compact`, `gadget`, `profile`, `kit`, `kit_small`, `department`, `minutes`. Caricato dopo `vendor/tinymce/tinymce.min.js` nelle sole pagine con editor; funzioni e valori diversi dal preset si passano come override |
| `static/js/crop-upload.js` | Ritaglio e upload foto con Cropper.js (v1.136.0): `WOCrop.open(file, {aspectRatio, width, height, filename, quality, uploadUrl, fields, onSuccess})`, usato da profilo pubblico (avatar 400x400) e foto badge (600x800), JPEG 0.9. Lavora col macro `crop_modal` di `partials/_crop_modal.html`, che porta i messaggi d'errore tradotti negli attributi `data-msg-*` |
| `static/js/credit-payment-ui.js` | Anteprima del credito residuo e scelta del metodo di pagamento (v1.136.0): `WOCreditPaymentUI.init(form, opzioni)`, usato da `events/checkout_payment.html`, `rooms/buy_room_confirm.html` e `orders/choose_payment_method.html`. Solo interfaccia: gli importi li ricalcola il server |
| `static/js/profile-form.js` | Campi anagrafici per paese e controllo età (v1.136.0): `WOProfileForm.bindCountryFields`, `bindAgeCheck`, usato da `admin/user_new.html` e dalla scheda associativa |
| `static/js/pages/*.js` | JS delle pagine pubbliche più visitate: `event-detail.js` (pagina evento), `event-rooms.js` (camere evento), `membership-record.js` (scheda associativa), `hero-carousel.js` (carosello hero, una istanza per ogni `section.hero-carousel[data-carousel-id]`, `defer`) |

### Macro e partial condivisi

| File | Ruolo |
|---|---|
| `templates/_ui_macros.html` | `sortable_header` (intestazione di colonna ordinabile, icone e tema `admin`/`dark`) e `pager` (paginazione `<ul class="pagination">`) per le liste admin e utente (v1.136.0); ogni pagina costruisce gli URL con una sua macro `href` |
| `templates/partials/_crop_modal.html` | Macro `crop_modal`: finestra di ritaglio usata da `crop-upload.js` |
| `templates/admin/_target_audience_selector.html` | Selettore dei destinatari delle comunicazioni Telegram, Email e Notifiche |

### Mappe

| Servizio | Modalità | Ruolo |
|---|---|---|
| **Google Maps** | Embed iframe (nessuna API key) | Visualizzazione posizione location eventi |

### JavaScript - pattern e architettura

- Nessun bundler (Webpack, Vite, ecc.): vanilla JS ES6+, nei template o in file sotto `static/js/`
- AJAX via `fetch()` nativo per preview badge, upload font, check-in, POS polling
- CSRF protetto via header `X-CSRFToken` su tutte le chiamate AJAX mutanti
- `WO.fetchJson` manda sempre `X-Requested-With: XMLHttpRequest` (il server risponde JSON invece di un redirect) e `X-CSRFToken` sui metodi non GET. Sessione persa, cioè `SESSION_EXPIRED` oppure qualunque risposta 401 JSON con `redirect` (`SESSION_INVALIDATED` per password cambiata altrove o sessione revocata, `ACCOUNT_DISABLED` per account disattivato): avviso col messaggio del server e redirect al login; `CSRF_EXPIRED` (400): avviso e ricarica della pagina; pagina HTML al posto del JSON (redirect al login): apertura di quella pagina, col parametro `next` (se presente) riportato alla pagina corrente invece che all'URL dell'API. In questi tre casi la promise resta pendente. Con `background: true` (richieste non avviate dall'utente, es. il poll delle notifiche di `base.html`) nei tre casi non c'è né avviso né navigazione: la promise rifiuta con `err.sessionLost = true`, `err.code` (`SESSION_EXPIRED`, `SESSION_INVALIDATED`, `ACCOUNT_DISABLED`, `CSRF_EXPIRED`, `LOGIN_PAGE`) e `err.data` (il JSON del server, se c'era). Il chiamante sceglie cosa fare. Il poll delle notifiche, presente su ogni pagina, smette di interrogare in silenzio fino al ricaricamento. Il salvataggio automatico della scheda associativa (`static/js/pages/membership-record.js`) si ferma e mostra un avviso in cima al modulo senza lasciare la pagina, così i dati inseriti restano nel form. I poller di pagine che senza sessione non servono più (convocazione assemblea, quorum in `admin/assembly/detail.html`, stato job in `admin/job_status.html` e nell'export badge) fermano il ciclo e chiamano `WO.handleSessionLost(err)`, che fa una volta sola quello che avrebbe fatto una richiesta normale (avviso e login, ricarica per `CSRF_EXPIRED`) e restituisce `true`; per ogni altro errore restituisce `false` e non fa nulla. Le altre risposte JSON (anche 4xx) risolvono col JSON (con `withResponse: true` con `{data, response}`, per leggere lo stato HTTP); le risposte non JSON rifiutano con `err.response` (corpo non letto: PNG, ZIP). Tutte le chiamate JSON dell'area admin (dal Task 3 del lotto 6) e dell'area pubblica (dal Task 4: notifiche di `base.html`, badge, camere, profilo, sicurezza/2FA, login, registrazione, reset password, sondaggio, cessione) lo usano; i `fetch` diretti rimasti (partial HTML, compresi i tre modali della pagina camere, download di file, anteprima HTML infopoint) mandano comunque `X-Requested-With` e, se POST, `X-CSRFToken: WO.csrfToken()`
- Interattività complessa (badge editor) implementata con JS modulare inline nei template Jinja2
- Editor TinyMCE: sempre `WOTinymce.init` con un preset di `wo-tinymce.js`, mai `tinymce.init` con una configurazione scritta a mano (eccezione: `admin/infopoint.js`)
- Avvisi in pagina con `WO.showInlineAlert`: il messaggio va come testo (decisione 24/10/2026); HTML solo con `{html: true}` dove serve davvero, oggi solo per il messaggio di registrazione riuscita in `auth.js`
- Layout pubblico e pagine più visitate (dal Task 12 del lotto 6): JS in file statici cacheabili (`static/js/base/`, `static/js/pages/`), valori del template (URL, testi `_()`, flag) in un JSON `<script type="application/json" id="wo-base-data">` (layout) o `id="wo-page-data"` (pagina), prodotto con `|tojson` e letto con `WO.jsonData(id)`. Testi messi in `innerHTML` passano da `WO.esc`. In `base.html` restano inline solo `window.WOConsent` (serve prima di GA4/Clarity), GA4, Clarity, JSON-LD e il JSON dei dati. Gli script restano script classici (non moduli): le funzioni chiamate dagli `onclick` del markup restano globali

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
| `init-setup.py` | Seed/sync ruoli, permessi, AppSettings (idempotente, rieseguire ad ogni deploy che ne aggiunge) |
| `seed-content.py` | Seed contenuti editoriali di partenza (una tantum, separato da init-setup.py dal 21/09/2026) |
| **pybabel** | Estrazione, aggiornamento e compilazione traduzioni `.po` / `.mo` |
| **git** | Version control |
| `docker-compose.svil.yml` | Variante Docker per sviluppo locale (porta 5000 pubblica, autoheal disabilitato) |
| **pytest** 8.3.3 | Suite di test automatici (gira solo contro il DB dedicato `connet_svil_test`) |
| **ruff** | Linter (regole E/F/W/I in `pyproject.toml`) - nessun formattatore tipo `black` |
| `node --test` (Node 22, senza npm) | Test del JS puro in `test/js/*.test.mjs` (fetch e DOM finti scritti nel test). Da `portale/`: `node --test connet-suite/test/js/*.test.mjs` (Node 22 non accetta una cartella come argomento) |
| `scripts/frontend_smoke.py` (Playwright 1.62.0, sull'host) | Smoke nel browser: `--pages /,/it/ --out <dir> [--login staff\|user] [--viewports 390x844,1440x900]`. Chromium headless su `https://sviluppo.wildout.eu`, screenshot per pagina e viewport, conteggio errori console/pageerror e HTTP >= 400, codice d'uscita 1 se ce ne sono. `--login` crea in `connet_svil` un utente usa e getta `qa_smoke_*` (staff = ruolo Admin), fa il login dal form reale e lo elimina a fine esecuzione; si rifiuta se il DB del container non è `connet_svil`. Installazione: `python3 -m pip install --target <dir> playwright==1.62.0` e `PYTHONPATH=<dir>`. Il login è limitato a 5 tentativi al minuto: lo script fa un solo login per esecuzione, quindi conviene una esecuzione per ruolo con tutte le pagine |

### Pipeline CI (GitHub Actions)

Workflow `.github/workflows/tests.yml`, eseguito su ogni Pull Request e push su `main`, 6 job indipendenti:

| Job | Verifica |
|---|---|
| `pytest` | Suite completa contro MySQL 8 + Redis effimeri (servizi del runner), guardia di sicurezza `DB_NAME=connet_svil_test` |
| `alembic-heads` | Una sola revisione Alembic "head" - blocca il merge se restano teste multiple non unite |
| `i18n-check` | Sincronizzazione stringhe `_()` / traduzioni EN (`scripts/ci_check_i18n.py`) |
| `ruff` | Lint (`ruff check .`, regole di `pyproject.toml`) |
| `docker-build` | Build di verifica dell'immagine Docker di produzione (`Dockerfile`), nessun push |
| `secret-scan` | `gitleaks` su tutta la history del repository (`.gitleaks.toml`/`.gitleaksignore` per le eccezioni note) |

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
