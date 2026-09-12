# ConNet Suite

*[Read in English](README_EN.md)*

Portale di gestione per associazioni di promozione sociale (APS) che organizzano convention ed eventi, pensato per coprire l'intero ciclo di vita della manifestazione: registrazione dei soci, check-in, vendita biglietti, ricevute fiscali e gestione delle candidature volontari.

---

## Indice

- [Panoramica](#panoramica)
- [Funzionalità](#funzionalità)
- [Stack tecnologico](#stack-tecnologico)
- [Prerequisiti](#prerequisiti)
- [Installazione](#installazione)
  - [Via Docker (produzione)](#via-docker-produzione)
  - [Via venv (sviluppo locale)](#via-venv-sviluppo-locale)
- [Configurazione `.env`](#configurazione-env)
- [Setup iniziale](#setup-iniziale)
- [Migrazioni DB](#migrazioni-db)
- [Traduzioni (i18n)](#traduzioni-i18n)
- [Architettura](#architettura)
- [Sistema permessi](#sistema-permessi)
- [Email](#email)
- [Code job asincrone (RQ)](#code-job-asincrone-rq)
- [Job periodici (Cron)](#job-periodici-cron)
- [Guide collegate](#guide-collegate)
- [Punti di forza](#punti-di-forza)
- [Sviluppi futuri](#sviluppi-futuri)
- [Note di sviluppo](#note-di-sviluppo)

---

## Panoramica

ConNet Suite (Convention Network Suite) è un'applicazione web Flask 3 costruita su misura per le esigenze di un'APS italiana che organizza convention ed eventi. Gestisce in modo integrato:

- **Soci** - tesseramento, approvazione, storico versioni, ricevute
- **Biglietteria** - vendita online con Stripe, PayPal e Bonifico Bancario
- **Hotel** - prenotazione camere integrata nel carrello con lock temporaneo
- **Staff** - ruoli, permessi, check-in con QR code, note operative
- **Comunicazioni** - email transazionali, Telegram bot, notifiche automatiche
- **Volontari** - candidature pubbliche, gestione dipartimenti, selezione staff

---

## Funzionalità

### Gestione Soci
- Registrazione con verifica email e 2FA (TOTP app + codice via mail)
- Scheda associativa versionata - ogni modifica approvata crea uno snapshot storico immutabile
- Flusso di approvazione staff con delibera, storico e motivazioni
- Tessere con scadenza calendar (31/12) o rolling (365 gg)
- Profilo pubblico con link social, bio e foto profilo

### Biglietteria e Pagamenti
- Tipi biglietto multipli per evento (Standard, VIP, Early Access, ecc.)
- Gadget con varianti (taglia, colore) e opzioni extra (pacchetti, servizi)
- Prenotazione camera hotel integrata nel carrello con lock automatico
- Coupon sconto (percentuale o valore fisso, nominali o generici, con finestra di validità)
- Flusso pagamento quota associativa: **sequential** (prima tessera poi evento) o **unified** (tutto insieme)
- Webhook Stripe e PayPal con verifica firma crittografica
- Annullamenti con lista d'attesa automatica e promozione in tempo reale

### Ricevute Fiscali
- Generazione PDF automatica al pagamento (WeasyPrint)
- Dati emittente congelati al momento dell'emissione (immutabili)
- Numerazione progressiva annuale, annullamento con tracciatura motivazione
- Allegata automaticamente all'email di conferma pagamento

### Area Admin e Staff
- Dashboard con statistiche in tempo reale
- Scanner QR check-in con lettura dati profilo, badge e note staff
- Gestione coupon, transazioni manuali, POS on-site
- Report vendite, statistiche introiti per gateway
- Comunicazioni di massa via Telegram e email
- Editor HTML dei template email inline (admin)

### Badge Partecipanti
- Template badge configurabili con editor visuale drag & drop (canvas live + anteprima Pillow 600 DPI)
- Editor con pannello livelli (seleziona/riordina/blocca/nascondi ogni elemento anche se coperto in canvas), zoom con righelli, griglia configurabile e guide persistenti trascinabili tipo Photoshop, snap indipendente per griglia/guide/oggetti, selezione a rettangolo, menu contestuale, allineamento e distribuzione uniforme tra elementi
- Elementi supportati: foto, testo dinamico/statico, QR code, forme, immagini layer, campo dinamico "Tier Biglietto" (sigla configurabile per biglietto - es. T/S/SS/EX - auto-compilata solo alla creazione del biglietto dalla sequenza in Impostazioni Globali, sempre modificabile a mano)
- Font personalizzati per la stampa: upload TTF/OTF, applicati nel render Pillow a 600 DPI
- Render finale a 600 DPI formato CR80 landscape (85.6 × 54 mm, compatibile stampanti tessere)
- Assegnazione di template diversi per ogni tipologia di biglietto
- Acquisto e personalizzazione badge da parte dell'utente (foto, campi testo liberi)
- Scanner QR badge con verifica identità e visualizzazione dati al check-in
- Export per tipografia: ZIP badge già composti (sfondo incorporato in ogni PNG) oppure Excel Dati in ZIP (CSV + foto utenti + sfondi + QR code, per chi compone i badge esternamente)

### Notifiche in-app
- Campanella in navbar (desktop e mobile) con contatore, dropdown ultime 10 notifiche e polling automatico ogni 45s
- Notifiche personali (ordini, tessera) e broadcast staff per permesso (nuovo incasso, richieste in coda, allarmi sicurezza)
- Sempre in aggiunta ai canali email/Telegram esistenti, mai in sostituzione - modello generico riutilizzabile senza migrazioni per nuovi eventi

### Gestione camere avanzata (self-service)
- Prenotazione camera nel carrello con lock temporaneo, tre modalità di gestione esterna (interna, email struttura, link motore prenotazione esterno) e lista d'attesa con promozione automatica
- Dopo la prenotazione, gli occupanti possono autogestirsi la camera dal bot Telegram: inviti, trasferimento di proprietà, richieste di cambio data/tipologia, espulsione ospiti - con blocco staff (`self_service_locked`) e flag di attivazione per singolo evento
- Trasferimento, cancellazione, cambio data e cambio tipologia possono richiedere approvazione staff prima di essere eseguiti, configurabile per singolo evento (`EventRoomSettings.*_requires_staff`), con soglia di giorni dall'evento che forza comunque l'invio in coda staff; le riduzioni (meno notti/tipo più economico) invece si applicano subito e il conguaglio dovuto viene accreditato immediatamente come credito residuo dell'utente

### Credito e rimborsi
- Ledger unico e append-only (`CreditLedgerEntry`) di ogni movimento di credito dell'utente, qualunque ne sia l'origine (annullamento ordine, riduzione camera, storno gateway, adeguamenti, ecc.) - non distinto per tipologia di ordine; il rimborso in denaro effettivo (bonifico/contanti/storno) è una voce `cash_refund` dello stesso ledger, aggregata per utente nella coda rimborsi con report storico filtrabile
- Sistema di credito residuo dell'utente (ledger append-only) con preferenza di rimborso IBAN/PayPal salvata sul profilo, netting delle commissioni gateway in entrata/uscita
- Consumo del credito residuo per coprire un conguaglio (cambio tier biglietto, cambio camera) è sempre una scelta opzionale dell'utente (checkbox "Usa credito", anteprima live del totale da pagare) confermata esplicitamente in una pagina di riepilogo (`choose_payment_method`, stessa grafica di `checkout_payment` del carrello) prima di finalizzare - mai un addebito automatico e silenzioso; il credito viene applicato solo alla conferma, non alla creazione della richiesta di conguaglio

### Rendicontazione RUNTS
- Modulo dedicato alla rendicontazione fiscale annuale richiesta dal Registro Unico Nazionale del Terzo Settore (righe Modello D, mappatura categorie, override incassi, spese, anni fiscali con relativi supplementi)

### Bot Telegram ad albero
- Menu di navigazione dinamico configurabile da pannello admin (comandi che appaiono/scompaiono a runtime in base allo stato dell'utente), oltre ai comandi statici (profilo, ordini, biglietto, stanza)

### Candidature Volontari
- Pagina pubblica `/join-us` con griglia dipartimenti cliccabili e modale descrittivo
- Form candidatura con validazione email/Telegram, anti-spam (honeypot + rate limit)
- 19 dipartimenti predefiniti, modificabili e riordinabili drag-and-drop
- Gestione admin: note staff, allegati, stati candidatura, modifica dati
- Email di conferma al candidato e notifica staff

### Candidature Professionisti (Dealer's Den)
- Form pubblico di candidatura per espositori e dealer
- Gestione admin con note staff, stati e comunicazione

### Candidature Panel / Intrattenimento
- Form pubblico per proporre panel, laboratori e eventi interni
- Gestione admin con note staff, stati e comunicazione

### Internazionalizzazione
- Interfaccia bilingue IT/EN via Flask-Babel
- Preferenza lingua per-utente, per-sessione, per-browser
- Tutte le email inviate nella lingua preferita del destinatario

### SEO
- Meta title/description/OG-Twitter/keywords personalizzabili per pagina (fisse, Pagine Custom, sotto-pagine evento, template profilo utente), con variabili tipo `{Nome sito}`/`{Titolo pagina}` e supporto multilingua - editor dedicato in Admin
- Sitemap XML generate dal DB (pagine, eventi, profili pubblici), con esclusione automatica delle pagine impostate `noindex`/canonical manuale
- robots.txt, hreflang/canonical automatici, dati strutturati JSON-LD (Organization + Event), `llms.txt` per la citabilità da parte degli assistenti AI

---

## Stack tecnologico

| Componente | Tecnologia |
|-----------|-----------|
| Backend | Python 3.11, Flask 3, Gunicorn (gthread) |
| ORM / DB | SQLAlchemy 2, Flask-Migrate (Alembic), MySQL 8+ |
| Cache | Redis 7, Flask-Caching |
| Code job asincrone | RQ (worker Docker dedicato, code `high`/`low`), rq-dashboard |
| Auth | Flask-Login, TOTP 2FA (pyotp), CSRF (Flask-WTF) |
| Pagamenti | Stripe SDK 15, PayPal REST API v2 |
| Email | Flask-Mail (SMTP) / Gmail API OAuth2 |
| PDF | WeasyPrint 69 (Cairo, Pango, HarfBuzz) |
| Immagini / Badge | Pillow 12 - render a 600 DPI formato CR80 |
| QR code | qrcode (server-side), QRCode.js + html5-qrcode (client) |
| Internazionalizzazione | Flask-Babel (it/en) |
| CSS Framework | Bootstrap 5.3, Bootstrap Icons 1.11, Flag Icons 6.6 |
| JS - editor | Monaco Editor 0.45 (file editor admin), TinyMCE 6.8 (WYSIWYG) |
| JS - UI | Cropper.js 1.5 (foto), Chart.js (grafici), SortableJS (drag & drop) |
| JS - telefono | intl-tel-input 18 |
| Messaggistica | Telegram Bot API (HTTP diretto) |
| Rate limiting | Flask-Limiter |
| Container | Docker, Docker Compose, willfarrell/autoheal |

> Stack frontend completo: [`README-TECH-STACK.md`](README-TECH-STACK.md)

---

## Prerequisiti

### Produzione (Docker)
- Docker Engine 24+
- Docker Compose v2
- MySQL/MariaDB 10.6+ raggiungibile dal container

### Sviluppo locale (venv)
- Python 3.11+
- Librerie sistema: `cairo pango gdk-pixbuf2 libffi`

```bash
# Fedora/RHEL
dnf install cairo pango gdk-pixbuf2 libffi gcc python3-devel cairo-devel pango-devel gdk-pixbuf2-devel libffi-devel

# Debian/Ubuntu
apt install libcairo2 libpango-1.0-0 libpangoft2-1.0-0 libharfbuzz0b libffi-dev libjpeg-dev libopenjp2-7-dev zlib1g-dev
```

---

## Installazione

### Via Docker (produzione)

```bash
# Clona il repository
git clone <url-del-repository>
cd <cartella-del-repository>

# Crea il file .env dalla template
cp .env.example .env
# → Modifica .env con i tuoi valori reali

# Avvia (web + worker RQ + redis + autoheal)
docker compose up -d --build

# Setup iniziale (solo la prima volta)
docker exec connet_web python init-setup.py
docker exec connet_web python upgrade-db.py
```

### Via venv (sviluppo locale)

```bash
cd connet-suite
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt

# Crea .env nella root del progetto (una cartella sopra)
cp ../.env.example ../.env
# → Modifica ../.env

python run.py   # debug=True, porta 5000
```

Per il workflow di sviluppo con Docker:

```bash
# Usa il compose dedicato allo sviluppo (espone la porta 5000)
docker compose -f docker-compose.svil.yml up -d --build
```

---

## Configurazione `.env`

Copia `.env.example` in `.env` e compila i valori. Le variabili obbligatorie sono:

| Variabile | Note |
|-----------|------|
| `SECRET_KEY` | Chiave crittografica sessioni - generare con `secrets.token_hex(32)` |
| `BASE_URL` | URL pubblico dell'app (es. `https://reg.tuodominio.it`) |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Connessione MySQL |
| `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP (ignorati se Gmail API attiva) |
| `MAIL_SALES` | Email che riceve gli alert critici (annullamenti, rimborsi) |
| `MAIL_LOGS` | Email dedicata a segnalazioni di errore/crash/log (es. Task 9 del cron - pulizia GDPR fallita); se non configurata a runtime (AppSetting) ricade su `MAIL_SALES` |

Variabili opzionali rilevanti:

| Variabile | Default | Note |
|-----------|---------|------|
| `DEBUG` | `False` | `True` abilita la modalità debug di Flask (la cache resta sempre Redis, indipendentemente da `DEBUG`) |
| `SAVE_FILE_LOGS` | `False` | Scrive log su file (richiesto per fail2ban) |
| `LOG_EMAILS` | `False` | Logga ogni email inviata (debug SMTP) |
| `MAIL_USE_GMAIL_API` | `False` | Abilita Gmail API OAuth2 (vedi README-GMAIL.md) |
| `MEMBERSHIP_EXPIRY_MODE` | `calendar` | `calendar` o `rolling` |
| `MEMBERSHIP_PAYMENT_FLOW` | `sequential` | `sequential` o `unified` |
| `ROOM_LOCK_TIMEOUT` | `15` | Minuti blocco camera nel carrello |

Vedi `.env.example` per la documentazione completa di tutte le variabili.

---

## Setup iniziale

Da eseguire **una sola volta** su un database nuovo:

```bash
# 1. Crea le tabelle e applica le migrazioni
python upgrade-db.py

# 2. Seed: ruoli, permessi, impostazioni default e dipartimenti Join Us
python init-setup.py
```

`init-setup.py` è idempotente (usa il pattern `safe_seed` - non sovrascrive valori esistenti), quindi può essere rieseguito senza rischi dopo aggiornamenti che aggiungono nuovi permessi o impostazioni.

### Crea il primo account Admin

Registrati normalmente sul portale (`/auth/register`), poi da MySQL:

```sql
-- Ottieni l'ID del tuo utente
SELECT id, username FROM users;

-- Assegna il ruolo Admin
INSERT INTO users_roles (user_id, role_id)
SELECT <tuo_id>, id FROM roles WHERE name = 'Admin';
```

---

## Migrazioni DB

**Usa sempre `upgrade-db.py`**, mai `flask db upgrade` direttamente.

```bash
python upgrade-db.py
# oppure dentro Docker:
docker exec connet_web python upgrade-db.py
```

Lo script gestisce automaticamente:
- Multi-head Alembic (merge automatico)
- Riga `alembic_version` mancante
- Drift tra migrazioni su disco e stato DB
- Seed degli `AppSetting` mancanti dopo la migrazione

### Problemi comuni

```bash
# Diagnosi testa multiple
flask db heads

# Merge manuale (solo se upgrade-db.py fallisce)
flask db merge -m "merge heads" HEAD1 HEAD2
python upgrade-db.py
```

---

## Traduzioni (i18n)

Il flusso **obbligatorio** dopo ogni modifica a stringhe `_()`:

```bash
# 1. Estrai le nuove stringhe
pybabel extract -F babel.cfg -k _ -o messages.pot .

# 2. Aggiorna i file .po (non sovrascrive le traduzioni esistenti)
pybabel update -i messages.pot -d app/translations

# 3. Aggiungi le traduzioni inglesi mancanti in:
#    app/translations/en/LC_MESSAGES/messages.po

# 4. Rimuovi eventuali flag "#, fuzzy" dalle entry con traduzione valida
#    (le entry fuzzy vengono escluse dalla compilazione!)

# 5. Compila - OBBLIGATORIO prima del deploy
pybabel compile -d app/translations
```

Dentro Docker:

```bash
docker exec connet_web bash -c "
  pybabel extract -F babel.cfg -k _ -o messages.pot . &&
  pybabel update -i messages.pot -d app/translations &&
  pybabel compile -d app/translations
"
```

> ⚠️ Il file `.mo` compilato **non è tracciato in git** (`.gitignore`). Va ricompilato ad ogni deploy o dopo ogni pull che modifica `.po`.

---

## Architettura

### Struttura directory

```
<cartella-del-repository>/
├── connet-suite/                # Sorgente Flask
│   ├── app/
│   │   ├── __init__.py          # App factory, middleware, context processor
│   │   ├── models/              # Modelli SQLAlchemy, un file per dominio (user, event,
│   │   │                        #   order, room, finance, runts, applications, cms, ecc.)
│   │   ├── services/            # Business logic, un file per dominio (settings, credit,
│   │   │                        #   inventory, receipt, coupon, membership, order, ecc.);
│   │   │                        #   bulk_jobs_service.py = job bulk sicuri (export ZIP badge/RUNTS)
│   │   ├── email_service.py     # Invio email (SMTP + Gmail API), enqueued su coda RQ
│   │   ├── telegram_service.py  # Bot Telegram
│   │   ├── payments.py          # StripeService, PayPalService
│   │   ├── cron.py              # Job periodici
│   │   ├── jobs.py              # Code RQ (high/low), decoratore job_context
│   │   ├── badge_renderer.py    # Render badge Pillow 600 DPI
│   │   ├── blueprints/
│   │   │   ├── auth.py          # /auth - login, registrazione, 2FA
│   │   │   ├── user.py          # /user - profilo, preferenze, sicurezza
│   │   │   ├── shop.py          # / - vetrina pubblica
│   │   │   ├── volunteer.py     # /join-us - candidature volontari
│   │   │   ├── dealer.py        # /dealer-den - candidature Dealer's Den
│   │   │   ├── panel.py         # /panel - candidature Panel/Intrattenimento
│   │   │   ├── geo.py           # /api/geo - autocomplete indirizzi
│   │   │   ├── notifications.py # /notifications - notifiche in-app
│   │   │   ├── telegram.py      # /telegram - webhook bot, connessione account
│   │   │   ├── portal/
│   │   │   │   ├── portal_checkout.py   # /orders - checkout e pagamento
│   │   │   │   ├── portal_orders.py     # /orders - storico e annullamenti
│   │   │   │   ├── portal_tickets.py    # /tickets - biglietti e badge
│   │   │   │   ├── portal_rooms.py      # /rooms - self-service prenotazioni camere
│   │   │   │   └── portal_webhooks.py   # webhook Stripe e PayPal
│   │   │   └── admin/
│   │   │       ├── __init__.py   # before_request ACL, audit log, import sottomoduli
│   │   │       ├── dashboard.py  # statistiche, scanner QR
│   │   │       ├── events.py     # eventi, badge template editor
│   │   │       ├── users.py      # gestione soci
│   │   │       ├── orders.py     # ordini e ricevute
│   │   │       ├── finance.py    # finanza, POS, coupon
│   │   │       ├── settings.py   # impostazioni, file editor
│   │   │       ├── communications.py  # email/Telegram broadcast (coda RQ 'low')
│   │   │       ├── jobs.py       # stato/download job bulk (permesso + proprietà)
│   │   │       ├── volunteers.py # candidature volontari
│   │   │       ├── dealers.py    # candidature Dealer's Den
│   │   │       ├── panels.py     # candidature Panel/Intrattenimento
│   │   │       ├── gadgets.py    # catalogo gadget
│   │   │       ├── hero_carousel.py  # carosello homepage
│   │   │       ├── home_content.py   # blocchi contenuto homepage CMS
│   │   │       ├── locations.py  # location/sedi eventi
│   │   │       ├── runts.py      # rendicontazione RUNTS
│   │   │       ├── seo.py        # meta tag SEO per pagina
│   │   │       ├── telegram_menu.py  # editor albero comandi bot Telegram
│   │   │       └── audit.py      # log operazioni staff
│   │   ├── templates/           # Jinja2 - base.html + sottocartelle
│   │   ├── static/              # CSS, JS, immagini
│   │   └── translations/        # Flask-Babel (.po + .mo)
│   ├── migrations/              # Alembic
│   ├── run.py                   # Entry point dev
│   ├── rq_worker.py             # Entry point processo worker RQ (code high/low)
│   ├── config.py                # Legge .env
│   ├── upgrade-db.py            # Migrazione sicura
│   └── init-setup.py            # Seed ruoli, permessi, impostazioni
├── credentials/                 # credentials.json + token.json Gmail (gitignored)
├── logs/                        # Log applicazione (gitignored)
├── .env                         # Configurazione locale (gitignored)
├── .env.example                 # Template configurazione
├── docker-compose.yml           # Produzione
├── docker-compose.svil.yml      # Sviluppo
├── README.md                    # Questo file
├── README-DATABASE.md           # Schema database completo
├── README-TELEGRAM.md           # Configurazione bot Telegram
├── README-GMAIL.md              # Gmail API OAuth2
├── README-NOTIFICHE.md          # Sistema notifiche in-app
├── README-STANZE.md             # Prenotazione camere e self-service
├── README-RIMBORSI.md           # Tracciamento rimborsi
├── README-TECH-STACK.md         # Stack tecnologico frontend/backend
├── README-GDPR.md               # Anonimizzazione GDPR (diritto all'oblio)
├── README-COOKIES.md            # Consenso cookie granulare per categoria
└── README-SEO.md                # Meta tag per pagina, sitemap, robots.txt, dati strutturati, llms.txt
```

### Configurazione a tre livelli

| Livello | Dove | Scopo |
|---------|------|-------|
| **`.env`** | File su disco | Credenziali infrastrutturali, segreti, URL base |
| **`AppSetting` (DB)** | Tabella MySQL | Impostazioni runtime modificabili da admin (mittente email, timeout, IBAN, ecc.) |
| **`UserProfile.preferences_*`** | Profilo utente | Overrride per-utente (lingua, timezone, formato date) |

Priorità di lookup in cascade: `UserProfile.preferences` → `AppSetting` (cache Redis 300s) → `Config` defaults → hardcoded fallback.

### Pool connessioni MySQL

Il pool è configurato con `pool_pre_ping=True` e `pool_recycle=120s` per tollerare server MySQL con `wait_timeout` basso (es. 180s). Parametri in `config.py → SQLALCHEMY_ENGINE_OPTIONS`.

---

## Sistema permessi

Due livelli distinti:

1. **Permessi** - slug atomici (es. `admin.all`, `event.checkin`, `finance.refund`, `volunteer.manage`)
2. **Ruoli** - bundle di permessi assegnabili agli utenti (Admin, Direttivo, Cassa, Check-in, Security, ecc.)

Il permesso `admin.all` è un **bypass globale** - `User.has_permission()` ritorna sempre `True`.

Nei blueprint usa i decorator:

```python
from app.utils.decorators import permission_required, staff_required

@permission_required('event.checkin')   # Permesso specifico
@staff_required                         # Qualsiasi ruolo staff
```

L'area `/admin` ha un `before_request` globale che richiede `is_admin_or_staff()`. Eccezione: `admin.badge_security_scan` è pubblico by design.

Per aggiungere un nuovo permesso:
1. Aggiungilo a `PERMISSIONS` in `init-setup.py`
2. Assegnalo ai ruoli in `ROLES` in `init-setup.py`
3. Riesegui `python init-setup.py` (idempotente)

---

## Email

### Modalità SMTP (default)

Configurata via `.env` (`MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`).  
Supporta STARTTLS (porta 587) e SSL (porta 465) - autodetect se non specificato.

### Modalità Gmail API (Google Workspace)

Per account Gmail/Workspace che non supportano SMTP con password standard.

Attivazione: pannello admin → Impostazioni → `MAIL_USE_GMAIL_API = True`

Richiede `credentials.json` e `token.json` in `credentials/`.  
→ Vedere **README-GMAIL.md** per la guida completa.

### Lingua delle email

Tutte le email vengono inviate nella **lingua preferita del destinatario** tramite `force_locale()`. Il sistema usa `send_email_to_user(user, subject_fn, ...)` con lambda per garantire che le stringhe `_()` vengano valutate nel locale corretto, non in quello del richiedente.

---

## Code job asincrone (RQ)

Le operazioni CPU-intensive (invio email, export bulk) non girano più in modo sincrono nel processo web Gunicorn: passano da una coda [Python-RQ](https://python-rq.org/) su Redis, consumata da un processo worker Docker dedicato (`rq_worker.py`), separato da `web`.

| Coda | Task | Retry | Note |
|---|---|---|---|
| `high` | Invio email singolo (`send_email`), ricevuta post-pagamento, conferma biglietto | 3 tentativi, backoff (10s/30s/60s) | Alert staff via Telegram sul fallimento definitivo (mai su un tentativo intermedio) |
| `low` | Broadcast email/Telegram, export ZIP badge, export PDF RUNTS | 1 tentativo (export bulk), nessuno (broadcast) | Export bulk: notifica in-app al richiedente al completamento |

**Sicurezza export bulk** (ZIP badge, RUNTS): le route `/admin/jobs/<id>/status` e `/admin/jobs/<id>/download` verificano SIA il permesso della route originale SIA che il job appartenga a chi l'ha richiesto (`job.meta['requested_by_user_id'] == current_user.id`) - un altro admin con lo stesso permesso non può scaricare l'export di un collega. File di output fuori da `static/` (mai raggiungibili da URL diretto), puliti automaticamente dopo 2h da un task del cron.

**Fuori scope deliberatamente**: download ricevuta/biglietto utente (già cachati su disco, restano sincroni), anteprime badge singole nell'editor template (devono restare immediate), export GDPR/anonimizzazione (transazione atomica irreversibile, non un export bulk).

Comandi utili:

```bash
docker logs -f connet_worker              # log del worker RQ
docker exec connet_web python -c "from app.jobs import job_queues; print(job_queues.high.count, job_queues.low.count)"  # job in coda
```

La dashboard di sola lettura `rq-dashboard` è montata su `/admin/jobs/dashboard`, dietro il permesso `system.jobs_monitor` (Admin/Direttivo).

Design completo (motivazioni, invarianti, sicurezza): [`docs/superpowers/specs/2026-09-07-async-job-queue-rq-design.md`](docs/superpowers/specs/2026-09-07-async-job-queue-rq-design.md).

---

## Job periodici (Cron)

Il file `cron.py` contiene `run_super_cron()` con 9 task:

| Task | Funzione |
|------|----------|
| 1 | Invito Telegram a soci approvati (dopo 48h dalla registrazione) |
| 2 | Reminder onboarding per profili in stato `draft` (1gg e 7gg) |
| 3 | Reminder carrelli abbandonati (dopo 24h) |
| 4 | Solleciti pagamento ordini in sospeso (soglie per metodo: Stripe 24h/48h, Bonifico 3gg/deadline-2gg) |
| 5 | Annullamento automatico ordini scaduti + promozione dalla waiting list |
| 6 | Invio struttura camere a location esterne (batch/intervallo configurabili, rete di sicurezza) |
| 7 | Promemoria cutoff camere (slot liberi/mancanti) |
| 8 | Pulizia `instance/job_outputs/` (file degli export bulk RQ più vecchi del TTL, 2h - contengono dati personali, nulla li cancella se non questo task) |
| 9 | Retry cancellazione fisica GDPR pendente (`GdprErasureRequest.pending_physical_cleanup`, vedi sezione GDPR sotto) - se il fallimento persiste anche dopo il retry, avvisa lo staff (`send_staff_alert`, email+Telegram) |

Tutti i threshold sono in ore o giorni (min 24h), quindi **ogni ora è più che sufficiente**.

**Esecuzione**: non dipende da un cron esterno al container (crontab dell'host, non versionato, invisibile a `docker ps`). `run_super_cron()` gira come job RQ auto-rischedulante: `app.cron.scheduled_cron_job` (job fisso `super_cron_recurring`) esegue il cron e, in un blocco `finally`, mette in coda la propria prossima occorrenza un'ora dopo - così un crash imprevisto non interrompe la catena. Innescato una sola volta all'avvio del worker (`rq_worker.py::_seed_recurring_cron_if_missing`, idempotente tra riavvii tramite `Job.exists()`) e mosso dalla coda `low` alla schedulazione dal thread scheduler nativo di RQ (`Worker.work(with_scheduler=True)`, nessuna dipendenza aggiuntiva - niente `rq-scheduler`, che richiede `rq>=2`, incompatibile con la versione pinnata in questo progetto).

### Script di backfill una tantum (assegnazione evento a transazioni manuali storiche)

`app/backfill_event_transactions.py` assegna un `event_id` alle transazioni POS manuali storiche (create con `create_manual_transaction` / `stripe_pos_check_status`, riconoscibili dal marker in `admin_notes`) la cui data di creazione cade nella finestra temporale di UN SOLO evento. Non tocca mai ordini senza quel marker (es. acquisti di quota associativa dal checkout normale, anche con `event_id=None` nella stessa finestra).

Di default gira in **dry-run** (nessuna scrittura, solo report a schermo); serve il flag `--apply` per scrivere davvero sul database:

```bash
docker exec connet_web python -m app.backfill_event_transactions            # dry-run, solo report
docker exec connet_web python -m app.backfill_event_transactions --apply    # applica le assegnazioni
```

**Va eseguito UNA SOLA VOLTA** nella vita del progetto, e **mai più ri-eseguito** dopo che uno staff member ha riassegnato manualmente l'evento di un ordine tramite l'azione "Riassegna Evento" nel dettaglio ordine admin. Dopo una riassegnazione manuale, `event_id IS NULL` non significa più univocamente "mai assegnato": può anche voler dire "uno staff member ha deliberatamente riportato l'ordine a Generico". Ri-lanciare lo script sovrascriverebbe silenziosamente quella scelta.

---

## Guide collegate

| File | Contenuto |
|------|-----------|
| [`README-DATABASE.md`](README-DATABASE.md) | Schema completo di tutte le tabelle con campi, tipi e relazioni |
| [`README-TELEGRAM.md`](README-TELEGRAM.md) | Configurazione del bot Telegram (webhook, comandi, notifiche, albero self-service camere) |
| [`README-GMAIL.md`](README-GMAIL.md) | Guida passo-per-passo per Gmail API OAuth2 (Google Workspace) |
| [`README-NOTIFICHE.md`](README-NOTIFICHE.md) | Architettura del sistema di notifiche in-app (campanella, polling, eventi coperti) |
| [`README-STANZE.md`](README-STANZE.md) | Prenotazione camere hotel: modalità di gestione, waiting list, self-service post-prenotazione |
| [`README-RIMBORSI.md`](README-RIMBORSI.md) | Tracciamento rimborsi eseguiti fuori sistema (ordini e camere), report storico |
| [`README-TECH-STACK.md`](README-TECH-STACK.md) | Stack frontend/backend completo con versioni delle librerie |
| [`README-GDPR.md`](README-GDPR.md) | Anonimizzazione GDPR (diritto all'oblio): a cosa serve, come si usa, cosa cancella/anonimizza/mantiene, registro e verifica |
| [`README-COOKIES.md`](README-COOKIES.md) | Consenso cookie granulare per categoria: schema, banner/pannello preferenze, come aggiungere un nuovo strumento |
| [`README-SEO.md`](README-SEO.md) | Meta tag personalizzabili per pagina, sitemap XML, robots.txt, hreflang/canonical, dati strutturati JSON-LD, `llms.txt`, analytics |
| [`CHANGELOG.md`](CHANGELOG.md) | Storico versioni (SemVer) - versione corrente in [`VERSION`](VERSION) |

---

## Punti di forza

### Progettazione orientata alla correttezza storica
Le ricevute fiscali congelano i dati dell'emittente al momento dell'emissione (`issuer_data` JSON immutabile), e lo stesso principio vale per i profili utente: sono versionati, ogni modifica approvata crea un nuovo snapshot mentre quello storico resta per audit. Anche gli `order_items` congelano prezzi e descrizioni al momento dell'acquisto.

### ACL flessibile a due livelli
Permessi atomici + ruoli bundle permettono configurazioni precise: un operatore "Cassa" può creare transazioni ma non approvare bonifici; un operatore "Check-in" può leggere i dati al varco ma non accedere alle finanze. Il permesso `admin.all` è l'unico bypass totale.

### Pool MySQL robusto
`pool_pre_ping=True` e `pool_recycle=120s` eliminano il crash `MySQL Connection not available` causato da server con `wait_timeout` aggressivi (es. 180s), senza aumentare la latenza in modo percettibile.

### Caching intelligente
`SettingsService` legge da Redis (TTL 300s) evitando una query DB ad ogni request. Il `set()` aggiorna la cache immediatamente dopo il commit, eliminando la race condition.

### Email multilingua by design
`send_email_to_user()` applica `force_locale()` con la lingua dell'utente destinatario - non quella di chi ha scatenato l'azione (admin, cron, webhook). Funziona anche senza request context (cron).

### Pagamenti sicuri
- Webhook Stripe verificati con `stripe.Webhook.construct_event` e firma endpoint
- Webhook PayPal verificati con `/v1/notifications/verify-webhook-signature` + cross-check importo
- Totale ricalcolato server-side - il prezzo client non viene mai fidato
- Transaction ID univoco per prevenire replay attack

### Candidature volontari integrate
Sezione pubblica `/join-us` con 19 dipartimenti, form con anti-spam (honeypot + rate limit), gestione admin completa (note, allegati, stati, CRUD dipartimenti con immagini), testo hero modificabile senza deploy.

### Compliance GDPR end-to-end
Accesso ai dati personali di un utente da parte di uno staff senza `user.manage` richiede una motivazione registrata (`gdpr_access_reason`, log in `SystemLog`). Il diritto all'oblio (art. 17) è gestito con anonimizzazione selettiva - non un semplice `DELETE` - che preserva ordini/ricevute/credito per obbligo di legge, rigenera gli snapshot pubblici degli eventi dove la persona compariva, e mantiene un registro separato ad accesso ristretto per ritrovare i record fiscali di chi è stato anonimizzato. Vedi **`README-GDPR.md`**.

---

## Sviluppi futuri

I seguenti sviluppi sono pianificati o in valutazione:

### Funzionalità Evento
- **Early Arrive / Late Leave** - opzione prenotazione arrivo anticipato o partenza posticipata
- **Notifica scadenza tessera durante evento** - alert se la tessera dell'utente scade prima della fine dell'evento acquistato
- **Scambio biglietti tra account** - trasferimento biglietto da un utente a un altro con tracciatura
- **Dire in che stanza sei e con chi** - integrazione prenotazioni stanza con profilo pubblico

### Finanza
- **Ricevute con IVA separate** - distinguere articoli con IVA (gadget/merchandise) da quelli esenti (biglietti, quota associativa) nelle ricevute PDF
- **Nosecount avanzato** - conteggio partecipanti per tipo con esportazione

### Gestione Badge
- **Acquisto badge aggiuntivi dalla pagina ticket** - badge gratuito aggiuntivo o a pagamento direttamente da `/tickets/badges/`

### Sistema
- **Accesso dashboard per tutti i ruoli staff** - alcuni ruoli non vedono le statistiche della dashboard
- **Profilo non si traduce** - verificare e correggere sezioni del profilo non internazionalizzate

---

## Note di sviluppo

### Test pagamenti (Sandbox)

**Stripe:** usa una delle carte di test elencate nella [documentazione ufficiale Stripe](https://docs.stripe.com/testing) (es. `4242 4242 4242 4242`, scadenza futura, CVC e CAP qualsiasi).

**PayPal Sandbox:** crea un account sandbox personale dal [Developer Dashboard di PayPal](https://developer.paypal.com/dashboard/accounts) e usane le credenziali per il login in fase di test.

### Test automatici (pytest) - DB di sviluppo e di test coincidono

In questo ambiente `connet_svil_test` **è lo stesso database (e lo stesso Redis) usato dall'app in sviluppo**, non un'istanza separata. `test/conftest.py` fa uno snapshot completo del DB all'avvio della sessione pytest e lo ripristina esattamente alla fine (anche se un test fallisce) - quindi le righe create durante i test non sopravvivono, ma la **cache Redis delle `AppSetting`** viene invalidata esplicitamente dopo il ripristino proprio per questo motivo: senza quell'invalidazione, un valore scritto da un test durante il run (es. una fee gateway) restava in cache fino a un'ora dopo la fine della suite, disallineato dal DB appena ripristinato, pur non comparendo da nessuna parte nell'admin UI (che legge sempre il DB diretto). Se in futuro si aggiungono altre cache in-process/Redis lette da `SettingsService` o simili, vanno invalidate nello stesso punto (`_db_snapshot_and_restore` in `conftest.py`) - altrimenti eseguire la suite mentre qualcuno sta usando l'app in sviluppo può temporaneamente mostrare calcoli (es. fee di rimborso) basati su valori diversi da quelli realmente impostati.

L'app di test viene creata con `create_app(config_class=TestConfig)` (`TestConfig(Config)` definita in `conftest.py`, con `TESTING = True` e `MAIL_SUPPRESS_SEND = True` come attributi di classe) - **non** con `application.config['TESTING'] = True` impostato dopo `create_app()`: Flask-Mail decide se sopprimere l'invio reale (`MAIL_SUPPRESS_SEND`, di default = `app.testing`) al momento di `mail.init_app(app)`, dentro `create_app()` stesso - impostarlo dopo è troppo tardi e la suite finisce per tentare l'invio SMTP reale con le credenziali di `.env`, fallendo con `535 5.7.8 Error: authentication failed` (bug reale, fix 2026-08-30). Qualunque nuova estensione Flask che legga `app.testing`/`app.config['TESTING']` al proprio `init_app()` va verificata con lo stesso criterio.

### Test automatici (pytest) - isolamento dello storage filesystem

Oltre al DB (vedi sopra), anche i file mutabili scritti a runtime (upload, ricevute/biglietti generati, allegati GDPR, export) sono isolati tra suite pytest e ambiente di sviluppo. Tutto il codice applicativo che scrive/legge questo tipo di contenuto passa da `storage_path()` (`app/utils/storage.py`) invece di comporre percorsi direttamente su `current_app.root_path`. `storage_path()` risolve sotto `current_app.config['STORAGE_ROOT']` quando valorizzato, altrimenti ricade su `current_app.root_path` (comportamento identico a prima dell'introduzione dell'helper). `Config.STORAGE_ROOT` legge dalla env var `STORAGE_ROOT` al momento della definizione della classe (default `None`); `TestConfig`, definita in `test/conftest.py`, la valorizza esplicitamente su `app/private_test_storage/` (cartella gitignorata, ricreata da zero a ogni sessione pytest da una fixture session-scoped) - la suite non tocca mai file reali dell'ambiente di sviluppo, e viceversa.

Attenzione: solo la destinazione di `storage_path()` cambia, non `static_folder` di Flask, quindi i file scritti dal codice applicativo sotto lo `STORAGE_ROOT` isolato durante i test **non** sono raggiungibili tramite la route `/static/...`, che serve sempre dall'albero reale (`root_path`) - un test che facesse `GET /static/uploads/...` su un file appena scritto dall'app fallirebbe non per un bug, ma per questo confine architetturale.

`test/conftest.py` imposta `os.environ['STORAGE_ROOT']` in testa al file, **prima** di importare `app` - stesso motivo e stessa cautela già documentati sopra per `DB_NAME`: `Config.STORAGE_ROOT` legge da `os.environ` al momento della definizione della classe, quindi qualunque app secondaria creata con `Config` di default invece di `TestConfig` (`run_super_cron()`, `init-setup.py::setup_database()`, la fixture `csrf_app` di `test_security_boundaries.py`, …) deve trovare la env var già valorizzata per non ricadere su `current_app.root_path` nonostante punti comunque al DB di test - bug reale trovato in verifica finale, insieme a una fuga di stato tra test in `test_storage_path.py` (un test che sporcava `STORAGE_ROOT` senza ripristinarlo a fine test). `TestConfig.STORAGE_ROOT` più sotto nello stesso file legge quella stessa `os.environ['STORAGE_ROOT']` invece di ricalcolare il path da zero, così l'identità tra i due è garantita per costruzione. `app/services/bulk_jobs_service.py` (`instance/job_outputs/`, usato dall'export ZIP badge e RUNTS) risolve allo stesso modo su `STORAGE_ROOT` quando valorizzato: è un albero distinto da `root_path` (`current_app.instance_path` è sibling, non annidato), quindi non rientrava già nella copertura di `storage_path()` e va controllato inline con lo stesso pattern un-liner. Dettagli: `docs/superpowers/specs/2026-09-07-test-storage-isolation-design.md`.

### Credenziali MySQL per sviluppo

Il container dev monta il DB tramite `host.docker.internal`. Il file `mysql-test.py` nella root del progetto (non committato) contiene le credenziali di sviluppo locale - non committarlo mai.

### Comandi utili Docker

```bash
# Entra nel container
docker exec -it connet_web bash

# Log applicazione in tempo reale
docker logs -f connet_web

# Restart senza rebuild (carica nuovi file Python)
docker compose -f docker-compose.svil.yml up -d

# Rebuild completo (aggiorna dipendenze Python)
docker compose -f docker-compose.svil.yml up -d --build

# Esegui il cron manualmente
docker exec connet_web python3 -c "from app.cron import run_super_cron; run_super_cron()"

# Compila le traduzioni
docker exec connet_web pybabel compile -d app/translations
```

### Rename namespace legacy → `connect-suite`/`connect_*` (08/09/2026)

Applicato **solo su questo ambiente di sviluppo** in seguito al rename del repository GitHub. La produzione resta sui vecchi nomi legacy (container, cartella e rete Docker con il prefisso precedente) finché non si applica lo stesso passaggio anche lì.

Per replicare in produzione:

1. `git pull` sul branch che include il commit di rename (vedi CHANGELOG 1.4.1).
2. `docker compose down` (i nomi container/rete cambiano: un semplice restart non basta).
3. Verificare che non resti una rete Docker orfana con lo stesso subnet (`docker network ls` - in sviluppo la rete legacy (172.31.0.0/24) è dovuta essere rimossa manualmente con `docker network rm` prima che Compose potesse ricreare `portale_connect_net` sullo stesso subnet).
4. `docker compose up -d --build`.
5. Verificare `docker ps` (nuovi nomi `connect_*`, tutti `healthy`) e rilanciare la suite pytest.

Note:
- Il volume Redis (`<progetto>_redis_data`) **non è interessato**: il suo nome deriva dalla cartella radice del repository (`portale`/quella scelta sul server), non dal namespace dell'applicazione.
- Il nome del database (`connect_suite_dev_test` per i test, `connect_suite_db` in produzione) **non è stato toccato** in questo rename - è una scelta separata, da valutare a parte se si vuole allineare anche quello.

### Rename namespace → `comnet-suite`/`comnet_*` (12/09/2026)

Il nome del prodotto è cambiato da "Connect Suite" a "ComNet Suite" (Community Network Suite), e il namespace tecnico è stato allineato di conseguenza. Applicato lo stesso giorno sia in sviluppo sia in **produzione** (12/09/2026): a differenza del rename precedente, qui la produzione era rimasta ferma a un commit di 3 settimane prima (mai aggiornata dal rename WildOut→Connect Suite), quindi l'applicazione ha comportato anche il recupero dell'intero arretrato di sviluppo in un solo passaggio - backup completo del DB prima di qualunque modifica, e migrazione manuale dei dati reali non tracciati da git (upload, archivi GDPR, credenziali Gmail) dalla vecchia cartella `wildout-portal/` (mai rinominata in precedenza) alla nuova `comnet-suite/`, verificata byte per byte prima di rimuovere l'origine.

Per replicare in produzione:

1. `git pull` sul branch che include il commit di rename.
2. `docker compose down` (i nomi container/rete cambiano: un semplice restart non basta).
3. Verificare che non resti una rete Docker orfana con lo stesso subnet (`docker network ls` - potrebbe servire `docker network rm` sulla vecchia `portale_connect_net` prima che Compose possa ricreare `portale_comnet_net` sullo stesso subnet).
4. `docker compose up -d --build`.
5. Verificare `docker ps` (nuovi nomi `comnet_*`, tutti `healthy`) e rilanciare la suite pytest.

Note:
- Il volume Redis (`<progetto>_redis_data`) **non è interessato**, stesso motivo del rename precedente.
- Il nome del database (`connect_suite_dev_test`/`connect_suite_db`/`connect_suite_user`) **non è stato toccato** in questo rename - stessa scelta di rimandarlo a parte già fatta nel rename precedente.

### Rename namespace → `connet-suite`/`connet_*` (12/09/2026, correzione)

Il rename precedente a "ComNet Suite" (Community Network Suite) è stato corretto in giornata: il nome giusto è **ConNet Suite**, che sta per "Convention Network Suite" (più coerente con l'ambito reale del progetto - gestione di convention ed eventi). Applicato lo stesso giorno sia in sviluppo sia in produzione, stessa procedura del rename precedente.

Per replicare in produzione:

1. `git pull` sul branch che include il commit di correzione.
2. `docker compose down`.
3. Verificare che non resti una rete Docker orfana con lo stesso subnet (`docker network rm` sulla vecchia `portale_comnet_net` prima che Compose possa ricreare `portale_connet_net`).
4. `docker compose up -d --build`.
5. Verificare `docker ps` (nuovi nomi `connet_*`, tutti `healthy`).
6. **Attenzione**: come già avvenuto nel passaggio wildout-portal→comnet-suite, un `git pull`/`reset` sposta solo i file TRACCIATI da git - i dati reali non tracciati (`static/uploads`, `static/snapshots`, `private_gdpr_archives`, `credentials/`) restano nella vecchia cartella `comnet-suite/` e vanno migrati manualmente (`rsync` + verifica `diff -rq` prima di rimuovere l'origine) prima del rebuild.

Note:
- Il volume Redis **non è interessato**.
- Il nome del database inizialmente non era stato toccato in questo rename - allineato subito dopo, vedi sezione successiva.
- Repository GitHub rinominato nuovamente `ComNet-Suite_repo` → `ConNet-Suite_repo` (torna al nome originale).

### Rename del database (12/09/2026)

A differenza dei rename precedenti (dove il nome del database era stato deliberatamente lasciato invariato), qui è stato allineato anche quello, su richiesta esplicita: schema/utente MySQL `wildout_svil`/`wildout_svil_test` (sviluppo/test) → `connet_svil`/`connet_svil_test`, `wildout_reg` (produzione) → `connet_reg`. Procedura seguita in entrambi gli ambienti: backup completo, creazione del nuovo schema e del nuovo utente (password rigenerata, mai riusata quella vecchia), copia dati con `mysqldump | mysql` (verificata con conteggio tabelle e righe delle tabelle principali), aggiornamento di `DB_NAME`/`DB_USER`/`DB_PASSWORD` in `.env`, ricreazione dei container. In produzione l'app è stata fermata (`docker compose stop web worker`) prima della copia per evitare scritture perse durante il cutover. I vecchi schema/utente (`wildout_svil`/`wildout_svil_test`/`wildout_reg`) sono stati tenuti come rete di sicurezza per qualche ora, poi eliminati (`DROP DATABASE`/`DROP USER`) una volta verificato che entrambi gli ambienti funzionassero correttamente sui nuovi schema (suite pytest completa verde in sviluppo, health check + conteggio ordini/utenti invariato in produzione).

### Permessi DB minimi

```sql
CREATE USER 'connet_reg'@'172.%' IDENTIFIED BY 'PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP,
      INDEX, REFERENCES, CREATE VIEW, SHOW VIEW, TRIGGER,
      LOCK TABLES, DELETE HISTORY ON connet_reg.* TO 'connet_reg'@'172.%';
FLUSH PRIVILEGES;
```
