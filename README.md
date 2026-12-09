# ConNet Suite

*[Read in English](README_EN.md)*

Portale di gestione per associazioni di promozione sociale (APS) che organizzano convention ed eventi. Copre registrazione dei soci, check-in, vendita biglietti, ricevute fiscali e candidature dei volontari.

<a href="https://paypal.me/redfoxydarrest" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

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

ConNet Suite (Convention Network Suite) è un'applicazione web Flask 3 scritta per un'APS italiana che organizza convention ed eventi. Gestisce:

- Soci: tesseramento, approvazione, storico versioni, ricevute
- Biglietteria: vendita online con Stripe, PayPal e Bonifico Bancario
- Hotel: prenotazione camere integrata nel carrello con lock temporaneo
- Staff: ruoli, permessi, check-in con QR code, note operative
- Comunicazioni: email transazionali, Telegram bot, notifiche automatiche
- Volontari: candidature pubbliche, gestione dipartimenti, selezione staff

---

## Funzionalità

### Gestione soci
- Registrazione con verifica email e 2FA (TOTP app + codice via mail)
- Scheda associativa versionata: ogni modifica approvata crea uno snapshot storico immutabile
- Flusso di approvazione staff con delibera, storico e motivazioni
- Tessere con scadenza calendar (31/12) o rolling (365 gg)
- Profilo pubblico con link social, bio e foto profilo
- Pagina partecipanti degli eventi passati servita da una copia salvata (`static/snapshots/events/<anno>/<id>/<lingua>.html`). Le foto citate (avatar, fursuit, foto badge) si copiano in `img/` accanto e la pagina punta alle copie, quindi resta com'era anche se l'utente cambia o toglie la foto. Rigenerando la copia, le immagini non più citate si cancellano; con l'anonimizzazione GDPR si cancellano le copie delle foto della persona (`remove_user_snapshot_images`)

### Biglietteria e pagamenti
- Tipi biglietto multipli per evento (Standard, VIP, Early Access, ecc.)
- Pulsanti personalizzati per evento (tab Generale, tabelle `event_link_buttons`/`event_link_button_translations`): testo IT/EN, link (`safe_link_url`), apertura in nuova scheda, icona Bootstrap Icons, colori facoltativi di sfondo/bordo/testo/icona (vuoto = stile standard), ordinabili e disattivabili; mostrati nell'header della pagina evento e delle sottopagine dopo Chi partecipa / Camere / Programma
- Apertura iscrizioni per evento (`Event.registration_opens_at`, tab Generale; vuoto = già aperte): prima della data carrello evento (`event_save_cart`) e checkout (`process_payment`) sono bloccati con messaggio della data di apertura nel fuso dell'utente; bypass per staff e permesso `system.bypass_lock` (come il blocco globale). Esclusi POS e acquisti aggiuntivi di chi ha già il biglietto pagato; resta valido `available_from` del singolo biglietto. Pagina evento con countdown gg:hh:mm:ss al posto del pulsante di acquisto (ricarica allo zero); home ed elenco eventi mostrano il countdown di apertura al posto di quello del check-in
- Gadget con varianti (taglia, colore) e opzioni extra (pacchetti, servizi)
- Prenotazione camera hotel integrata nel carrello con lock automatico
- Coupon sconto (percentuale o valore fisso, nominali o generici, con finestra di validità); coupon "Upgrade Biglietto" che porta il biglietto a un tier superiore al prezzo originale: i gadget inclusi seguono il nuovo tier sia nel carrello (`sync_cart_ticket_bundle`, variante obbligatoria scelta nel riepilogo prima del pagamento) sia su un ordine in attesa (variante assegnata dallo staff, avvisato)
- Flusso pagamento quota associativa: sequential (prima tessera poi evento) o unified (tutto insieme)
- Webhook Stripe e PayPal con verifica firma crittografica
- Annullamenti con lista d'attesa automatica e promozione in tempo reale
- Cessione di un biglietto già pagato a un altro utente registrato (conferma del destinatario, coda staff opzionale per evento, scadenza automatica delle richieste non decise); vedi **README-CESSIONE-BIGLIETTO.md**
- Infopoint TV: schermi informativi dell'evento (schermate a rotazione, programma, avvisi urgenti e automatici dai ritardi, saluti al check-in e alla scansione del badge, funzionamento senza rete) per Raspberry Pi/Mac mini in kiosk; vedi **README-INFOPOINT.md**

### Ricevute fiscali
- Generazione PDF automatica al pagamento (WeasyPrint)
- Dati emittente congelati al momento dell'emissione (immutabili)
- Numerazione progressiva annuale, annullamento con tracciatura motivazione
- Allegata automaticamente all'email di conferma pagamento
- Registro ricevute (`/admin/finance/receipts`) con filtri combinabili: stato, transazione, numero (`200/26`, `200/2026` o solo `200`), data pagamento da/a (senza data di pagamento vale la data di emissione), nome e cognome dell'intestatario, username ed email dell'utente; l'export CSV applica gli stessi filtri

### Area admin e staff
- Dashboard con statistiche in tempo reale
- Ricerca rapida della dashboard: ID ordine (check-in), numero tessera (security), codice ricevuta (`200/26` o `200/2026`) o codice transazione (Stripe `pi_...`, ID ordine o capture PayPal, `WIRE-OK-...`; con `finance.view`) e infine nome/cognome/username/email. Ricevuta o transazione aprono l'anteprima della ricevuta viva dell'ordine radice (padre del pagamento unico), il dettaglio ordine se la ricevuta è annullata o manca, la lista movimenti se il codice porta a più pagamenti
- Ricerca movimenti (`/admin/finance/transactions`): campo "Transazione o ricevuta" (codice esatto, parziale da 6 caratteri, capture PayPal dagli eventi gateway, codice ricevuta) e colonna del codice transazione
- Lista utenti (`/admin/users`): filtro Stato con tutti gli stati del profilo (bozza, in valutazione, approvato, respinto, espulso, dimesso), account disattivato, anonimizzato GDPR e senza numero tessera (No ID); vale anche per l'export CSV
- Scanner QR check-in con lettura dati profilo, badge e note staff
- Gestione coupon, transazioni manuali, POS on-site
- Report vendite, statistiche introiti per gateway
- Comunicazioni di massa via Telegram e email
- Editor HTML dei template email inline (admin)

### Badge partecipanti
- Template badge configurabili con editor visuale drag & drop (canvas live + anteprima Pillow 600 DPI)
- Editor con pannello livelli (seleziona/riordina/blocca/nascondi ogni elemento anche se coperto in canvas), zoom con righelli, griglia configurabile e guide persistenti trascinabili tipo Photoshop, snap indipendente per griglia/guide/oggetti, selezione a rettangolo, menu contestuale, allineamento e distribuzione uniforme tra elementi
- Elementi supportati: foto, testo dinamico/statico, QR code, forme, immagini layer, campo dinamico "Tier Biglietto" (sigla configurabile per biglietto, es. T/S/SS/EX, auto-compilata solo alla creazione del biglietto dalla sequenza in Impostazioni Globali, sempre modificabile a mano)
- Font personalizzati per la stampa: upload TTF/OTF, applicati nel render Pillow a 600 DPI
- Render finale a 600 DPI formato CR80 landscape (85.6 × 54 mm, compatibile stampanti tessere)
- Assegnazione di template diversi per ogni tipologia di biglietto
- Acquisto e personalizzazione badge da parte dell'utente (foto, campi testo liberi)
- Acquisto badge fursuit extra post-vendita direttamente dalla pagina biglietto/badge (`/tickets/badges/<order_uid>`), gratuito o a pagamento in base al sovrapprezzo configurato sull'evento (`Event.badge_extra_cost`), tracciato come voce d'ordine dedicata (`order_kind='extra_badge_fee'`)
- Scanner QR badge con verifica identità e visualizzazione dati al check-in
- Export per tipografia: ZIP badge già composti (sfondo incorporato in ogni PNG) oppure Excel Dati in ZIP (CSV + foto utenti + sfondi + QR code, per chi compone i badge esternamente)

### Notifiche in-app
- Campanella in navbar (desktop e mobile) con contatore, dropdown ultime 10 notifiche e polling automatico ogni 45s
- Notifiche personali (ordini, tessera) e broadcast staff per permesso (nuovo incasso, richieste in coda, allarmi sicurezza)
- Si aggiungono ai canali email/Telegram esistenti senza sostituirli. Modello generico: nuovi eventi si aggiungono senza migrazioni

### Gestione camere (self-service)
- Prenotazione camera nel carrello con lock temporaneo, tre modalità di gestione esterna (interna, email struttura, link motore prenotazione esterno) e lista d'attesa con promozione automatica
- Dopo la prenotazione, gli occupanti possono autogestirsi la camera dal bot Telegram: inviti, trasferimento di proprietà, richieste di cambio data/tipologia, espulsione ospiti; blocco staff (`self_service_locked`) e flag di attivazione per singolo evento
- Trasferimento, cancellazione, cambio data e cambio tipologia possono richiedere approvazione staff prima di essere eseguiti, configurabile per singolo evento (`EventRoomSettings.*_requires_staff`), con soglia di giorni dall'evento che forza comunque l'invio in coda staff; le riduzioni (meno notti/tipo più economico) si applicano subito e il conguaglio dovuto va nel credito residuo dell'utente

### Credito e rimborsi
- Ledger unico e append-only (`CreditLedgerEntry`) di ogni movimento di credito dell'utente, qualunque ne sia l'origine (annullamento ordine, riduzione camera, storno gateway, adeguamenti, ecc.), senza distinzione per tipologia di ordine; il rimborso in denaro effettivo (bonifico/contanti/storno) è una voce `cash_refund` dello stesso ledger, aggregata per utente nella coda rimborsi con report storico filtrabile
- Sistema di credito residuo dell'utente (ledger append-only) con preferenza di rimborso IBAN/PayPal salvata sul profilo, netting delle commissioni gateway in entrata/uscita
- L'uso del credito residuo per coprire un conguaglio (cambio tier biglietto, cambio camera) lo sceglie l'utente (checkbox "Usa credito", anteprima live del totale da pagare) e lo conferma in una pagina di riepilogo (`choose_payment_method`, stessa grafica di `checkout_payment` del carrello) prima di finalizzare; il sistema non lo addebita mai in automatico. Il credito si applica alla conferma, non alla creazione della richiesta di conguaglio
- Ordine coperto per intero dal credito in `choose_payment_method` (conguagli, cambi camera, extra creati da staff/bot): `payment_method = 'Credito'` (`'Free'` se a totale zero senza credito), come in `process_payment`; dalla v1.109.1, prima restava `NULL` ("Altro" in statistiche e ricerca transazioni, "None" nelle email di annullamento). Migrazione dati `a6d4e1c9b372` per gli ordini storici (`status='paid'`, `transaction_code LIKE 'CREDIT-OFFSET%'`, `credit_applied > 0`). 'Credito' e 'Free' sono anche tra le opzioni del metodo nel dettaglio ordine admin

### Pagamento unico: cambio livello + gadget/opzioni
- Scegliendo nello stesso invio (pagina evento, `shop.event_save_cart`) un livello più caro e gadget/opzioni, gli accessori non vengono scartati: un solo addebito, due ricevute. Spec: `docs/superpowers/specs/2026-10-14-conguaglio-accessori-pagamento-unico-design.md`
- Albero ordini prima del pagamento: `biglietto (paid)` > `conguaglio (ticket_tier_change, pending_payment, radice del pagamento)` > `accessori (extra_badge_fee, pending_payment, figlio del conguaglio)`. Dopo il pagamento gli accessori sono riagganciati al biglietto (`attach_order_to_active_ticket`): `biglietto (paid)` > `conguaglio (paid)` e `biglietto (paid)` > `accessori (paid)`, struttura identica al flusso a due pagamenti
- Flusso: salvataggio (conguaglio creato da `request_tier_change`) > riepilogo `shop.checkout_summary` con riga "Aggiornamento biglietto" (da livello attuale a nuovo, importo del conguaglio) e totale complessivo (coupon solo sugli accessori; "usa credito" sul totale complessivo) > conferma in `process_payment` (ordine accessori con `linked_order_id` = conguaglio, credito consumato prima sul conguaglio poi sugli accessori, ciascuno sul proprio ordine) > un solo addebito sulla radice (`pay_order_retry` per Stripe/PayPal, `_hold_new_wire_order` per Bonifico con riserva sull'albero, `CREDIT-OFFSET` se il credito copre tutto) > `_finalize_successful_payment`: ricevuta del conguaglio + nuovo livello, per ogni figlio accessori stato `paid`, `transaction_code = <txn>-CHILD`, commissione gateway, ricevuta propria, riaggancio al biglietto
- Se il conguaglio non è più pendente alla conferma (scaduto/annullato/pagato) l'ordine accessori si aggancia al biglietto e si paga da solo
- Gli accessori si agganciano al conguaglio solo se non è ancora entrato in pagamento (`tier_change_accepts_accessories`: nessun metodo di pagamento scelto, nessun discendente da incassare). Altrimenti (es. secondo carrello accessori dopo una conferma con Stripe abbandonata o con Bonifico) l'ordine accessori si aggancia al biglietto e si paga da solo; stessa regola per la riga "Aggiornamento biglietto" di riepilogo e pagamento
- Orologio di pagamento dell'albero (`tree_payment_clock`): solleciti (cron task 4), scadenza (task 5) e riserva del bonifico (`wire_hold_until`) decorrono dal `created_at` più recente fra la radice e i discendenti da incassare; agganciando gli accessori i solleciti del conguaglio ripartono dal primo. Il task 5 non annulla da solo un figlio il cui padre è ancora in attesa: scade con la cascata del padre
- Il sollecito di pagamento del conguaglio elenca anche gli accessori agganciati e mostra il totale dell'albero
- Upgrade con approvazione staff (`pending_staff_approval`): nessun conguaglio da agganciare, gadget/opzioni proseguono come acquisto separato normale
- Scadenza/annullamento: `cancel_order_cascade` sul conguaglio (cron task 5 incluso) annulla anche gli accessori figli, restituisce il credito di entrambi, la richiesta di cambio livello va in `cancelled`; disponibilità esaurita al pagamento annulla l'albero intero, nessun incasso parziale
- La mail di conferma del conguaglio (Bonifico/in attesa) mostra il totale dovuto comprensivo degli accessori; la riserva del bonifico non è mai calcolata nel passato per un conguaglio vecchio
- Livello di destinazione esaurito al pagamento: rimuovendolo, gli ordini accessori ancora in attesa vengono riagganciati al biglietto prima di annullare il conguaglio svuotato e restano pagabili da soli (credito di ciascun ordine invariato, quello del conguaglio restituito)
- Un ordine accessori figlio di un conguaglio in attesa non si annulla da solo (`Order.can_be_cancelled` False, `awaiting_tier_change_payment`): si annulla annullando l'aggiornamento del biglietto; nota sulla pagina dell'ordine e nell'elenco dei figli del conguaglio
- Rimozione di opzioni possedute e riduzione di gadget posseduti nello stesso invio di un upgrade (da pagare o in attesa di approvazione staff): applicate sempre, con le regole consuete, anche senza nuovi accessori

### Rendicontazione RUNTS
- Modulo dedicato alla rendicontazione fiscale annuale richiesta dal Registro Unico Nazionale del Terzo Settore (righe Modello D, mappatura categorie, override incassi, spese, anni fiscali con relativi supplementi)

### Bot Telegram ad albero
- Menu di navigazione dinamico configurabile da pannello admin (comandi che appaiono/scompaiono a runtime in base allo stato dell'utente), oltre ai comandi statici (profilo, ordini, biglietto, stanza)

### Candidature volontari
- Pagina pubblica "Unisciti a noi" (`/it/unisciti-a-noi`, `/en/join-us`): testo introduttivo breve e tre blocchi (Volontari, Panel e intrattenitori, Professionisti e standisti/Dealer's Den), ciascuno con icona, testo e pulsante verso il suo modulo, niente elenco dipartimenti; testi IT/EN da Admin > Impostazioni Join Us (`PageWelcomeTranslation` `join_hub`, `join_hub_volunteer`, `join_hub_panel`, `join_hub_dealer`); ogni blocco segue la visibilità della pagina di destinazione, 404 se nessuna è visibile; `/join-us` (legacy) porta qui
- Modulo volontari su `/it/volontari` e `/en/volunteers` (endpoint `volunteer.join_us`) con griglia dipartimenti cliccabili e modale descrittivo
- Form candidatura con validazione email/Telegram, anti-spam (honeypot + rate limit)
- 19 dipartimenti predefiniti, modificabili e riordinabili drag-and-drop
- Gestione admin: note staff, allegati, stati candidatura, modifica dati
- Email di conferma al candidato e notifica staff

### Candidature professionisti (Dealer's Den)
- Form pubblico di candidatura per espositori e dealer
- Gestione admin con note staff, stati e comunicazione

### Candidature panel / intrattenimento
- Form pubblico per proporre panel, laboratori e eventi interni
- Gestione admin con note staff, stati e comunicazione

### Header del sito pubblico
- Da 992px (lg) due righe dentro `#mainNavbar` fissa: riga grigia `.wo-topbar` (sfondo `--wo-gray-soft`, 34px, link 14px a destra) con Regolamenti, Unisciti a noi (se almeno una candidatura è visibile, `join_hub_visible()`) e Supporto (`support_page_visible()`); sotto la barra dei menu (Chi siamo, Eventi, Location, pagine custom, campanella, carrello, account/Accedi, lingua)
- Sotto 992px niente riga grigia. Il pulsante a panino apre il menu mobile a tutto schermo `#woMobileMenu` (`app/templates/_mobile_menu.html`, stile `.wo-mmenu-*` in `style.css`, apertura/chiusura/Esc in fondo a `base.html`; la tendina `#navbarNav` resta solo desktop). Contenuto, voci da almeno 52px e mai ripetute:
  - in cima: da loggati scheda account (avatar, nome, numero tessera) verso `/il-mio-account`; da non loggati pulsanti Accedi / Registrati
  - Esplora: riquadri Eventi, Location (se presenti), pagine custom (Chi siamo), Unisciti a noi (`join_hub_visible()`); con un numero dispari l'ultimo occupa tutta la riga
  - Il mio account (solo loggati): Biglietti proposti (solo con cessioni in attesa), Acquisti, Credito e rimborsi (con il credito residuo se > 0, unica voce al posto di "Credito residuo" + "Rimborsi"), Scheda associativa, Profilo pubblico, Preferenze | Sicurezza sulla stessa riga, Gestione Admin (solo staff)
  - "Serve aiuto?" (pagina Supporto, icona punto interrogativo) come ultimo riquadro di Esplora, solo se `support_page_visible()`; Contatti / Regolamenti come pulsanti a pillola, poi Esci
  - niente "I tuoi Biglietti" (con un biglietto attivo c'è il pulsante fluttuante "Il tuo evento") né carrello/campanella (restano nella barra)
- Menu account desktop (`.wo-nav-account`): pulsante a blocco con avatar, nome utente e numero tessera (`.wo-nav-account-btn`, clic verso `/il-mio-account`, tendina al passaggio del mouse); tendina `.wo-nav-account-menu` con le righe `.wo-mmenu-row` del menu mobile e le sole voci account: Gestione Admin (staff), Scheda associativa, Profilo pubblico, Cronologia Acquisti, I tuoi Biglietti, Credito e rimborsi (con il credito residuo se > 0), Preferenze | Sicurezza, Esci
- Lingua su mobile: nessun selettore nel menu. Da loggati "Change language" (`#woChangeLanguageMobile`) sotto Preferenze/Sicurezza apre l'elenco delle lingue (v1.123.0); da non loggati c'è la bandiera `#woLangMobile` nella barra, a sinistra del pulsante a panino (al posto della campanella), che passa all'altra lingua con un tocco. Su desktop la bandiera `#woLangDesktop` solo da non loggati, prima di Accedi; da loggati "Change language" (`#woChangeLanguage`, testo sempre in inglese, icona `bi-translate`) in fondo al menu account, prima di Esci. Bandiera mobile, bandiera desktop e "Change language" aprono l'elenco delle lingue disponibili (`_lang_menu.html`, macro `lang_items`/`lang_flag` su `config['LANGUAGES']`, nome nella propria lingua, voce corrente con spunta): tendina Bootstrap per le bandiere, `<details>` dentro il menu account; il clic su una lingua passa da `set_language` (da loggati aggiorna anche `preferences_language`) (v1.122.0)
- Offset del contenuto: `body.wo-site` 144px da lg (110 + 34), 90px sotto; `scroll-padding-top` segue l'altezza reale della navbar (`static/js/base/layout.js`, ultimo script di `base.html`); pannello admin invariato
- Menu mobile dell'area admin (sotto 1200px, v1.124.0): solo CSS in `base_admin.html` sul markup desktop (permessi e voce attiva da `nav.py` invariati). Il pulsante a panino apre `#adminNavbar` come pannello a tutto schermo sotto l'intestazione (57px); ogni sezione (Home & Page, Statistiche, Eventi, Utenti, Amministrazione, Sistema, profilo) è un blocco 56px con icona e chevron che si apre al tocco, voci a righe da 48px; voce attiva in giallo. Annulla le regole del vecchio menu pubblico di `style.css` (`.navbar-nav .dropdown-menu` sempre aperto, titoli non cliccabili, `max-height: 80vh`) che valevano anche nell'admin. Intestazione senza `backdrop-filter` sotto 1200px (altrimenti il pannello `position: fixed` resterebbe confinato nell'intestazione).

### Internazionalizzazione
- Interfaccia bilingue IT/EN via Flask-Babel
- Preferenza lingua per-utente, per-sessione, per-browser
- Tutte le email inviate nella lingua preferita del destinatario
- Nota legale della pagina Contatti in due lingue: `ISSUER_LEGAL_NOTE` (IT) e `ISSUER_LEGAL_NOTE_EN` (EN, vuota = si usa quella italiana), Impostazioni → Ente

### SEO
- Meta title/description/OG-Twitter/keywords personalizzabili per pagina (fisse, Pagine Custom, sotto-pagine evento, template profilo utente), con variabili tipo `{Nome sito}`/`{Titolo pagina}` e supporto multilingua; editor dedicato in Admin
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
docker exec connet_web python seed-content.py    # solo su un ambiente nuovo, mai su uno già in uso (vedi sotto)
```

> I container `web` e `worker` girano come utente `www-data` (uid 33, `USER` nel `Dockerfile`), lo stesso proprietario sull'host delle cartelle montate (`chown -R www-data:www-data .` a ogni deploy). Anche i `docker exec` girano come `www-data`; per un comando che richiede root usare `docker exec -u root ...`. `REDIS_PASSWORD` nel `.env` è usata sia dall'app sia dal servizio Redis (vedi `README-SICUREZZA.md`).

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
| `MEMBERSHIP_EXPIRY_MODE` | `calendar` | `calendar` o `rolling` (quote a periodi: vedi README-QUOTE-ASSOCIATIVE.md) |
| `MEMBERSHIP_PAYMENT_FLOW` | `sequential` | `sequential` o `unified` |

Vedi `.env.example` per la documentazione completa di tutte le variabili.

---

## Setup iniziale

Da eseguire **una sola volta** su un database nuovo:

```bash
# 1. Crea le tabelle e applica le migrazioni
python upgrade-db.py

# 2. Seed: ruoli, permessi, impostazioni default
python init-setup.py

# 3. Solo su un ambiente NUOVO: contenuti editoriali di partenza (testi Join
#    Us, FAQ Dealer's Den, descrizioni dipartimenti volontari) - vedi nota sotto
python seed-content.py
```

`init-setup.py` è idempotente (il pattern `safe_seed` non sovrascrive valori esistenti) e si può rieseguire senza rischi dopo aggiornamenti che aggiungono permessi o impostazioni. Va rieseguito ogni volta che un deploy aggiunge un permesso o un ruolo a `PERMISSIONS`/`ROLES`: `upgrade-db.py` gestisce solo le migrazioni di schema, non la sincronizzazione di permessi e ruoli.

`seed-content.py` è uno script a parte dal 21/09/2026 e non va rieseguito su un ambiente già in uso: contiene testi editoriali (HTML) di partenza, che lo staff poi personalizza dal pannello admin. Con lo script separato, una riesecuzione di `init-setup.py` fatta per altri motivi (es. un nuovo permesso) non tocca i contenuti già modificati dallo staff.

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

Flusso obbligatorio dopo ogni modifica a stringhe `_()`:

```bash
# 1. Estrai le nuove stringhe
pybabel extract -F babel.cfg -k _ -k _l -o messages.pot .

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
  pybabel extract -F babel.cfg -k _ -k _l -o messages.pot . &&
  pybabel update -i messages.pot -d app/translations &&
  pybabel compile -d app/translations
"
```

> Attenzione: il file `.mo` compilato non è tracciato in git (`.gitignore`). Va ricompilato a ogni deploy o dopo ogni pull che modifica `.po`.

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
│   │   ├── bot/                 # Logica dei comandi del bot Telegram: dispatch.py (smistamento),
│   │   │                        #   tree.py (albero dei menu), strings.py (testi), general.py, rooms.py, staff.py, registry.py
│   │   ├── payments.py          # StripeService, PayPalService
│   │   ├── cron.py              # Job periodici
│   │   ├── jobs.py              # Code RQ (high/low), decoratore job_context
│   │   ├── badge_renderer.py    # Render badge Pillow 600 DPI
│   │   ├── blueprints/
│   │   │   ├── auth.py          # /auth - login, registrazione, 2FA
│   │   │   ├── user.py          # /user - profilo, preferenze, sicurezza
│   │   │   ├── shop/            # / - vetrina pubblica (pacchetto, solo shop_bp in __init__.py)
│   │   │   │   ├── helpers.py   # funzioni condivise (JSON-LD evento, carrello)
│   │   │   │   ├── seo.py       # robots, sitemap, llms.txt
│   │   │   │   ├── pages.py     # home, pagine fisse e custom, cookie policy, supporto
│   │   │   │   ├── schedule.py  # programma evento
│   │   │   │   ├── cart.py      # carrello
│   │   │   │   ├── checkout.py  # checkout (badge, camera, riepilogo, pagamento)
│   │   │   │   └── participants.py  # elenco partecipanti
│   │   │   ├── volunteer.py     # /it/unisciti-a-noi (pagina hub), /it/volontari - candidature volontari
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
│   │   │   │   ├── portal_assembly.py   # /assembly - convocazione, delega, check-in, voto socio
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
│   │   │       ├── audit.py      # log operazioni staff
│   │   │       └── assembly.py   # assemblee dei soci: convocazione, seduta, check-in, voto, verbale
│   │   ├── templates/           # Jinja2 - base.html + sottocartelle
│   │   ├── static/              # CSS, JS, immagini
│   │   └── translations/        # Flask-Babel (.po + .mo)
│   ├── migrations/              # Alembic
│   ├── run.py                   # Entry point dev
│   ├── rq_worker.py             # Entry point processo worker RQ (code high/low)
│   ├── config.py                # Legge .env
│   ├── upgrade-db.py            # Migrazione sicura
│   ├── init-setup.py            # Seed/sync ruoli, permessi, impostazioni (idempotente, rieseguire ad ogni deploy che ne aggiunge)
│   └── seed-content.py          # Seed contenuti editoriali di partenza (una tantum, MAI su un ambiente già in uso)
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
├── README-DISPONIBILITA.md      # Occupazione, riserve e lista d'attesa
├── README-GADGET.md             # Gadget: giacenza, galleria foto
├── README-RIMBORSI.md           # Tracciamento rimborsi
├── README-PARTITA-DI-GIRO.md     # Partita di giro: regola unica, RUNTS, ricevute, income-stats, riemissione
├── README-EVENTI-GATEWAY.md     # Rimborsi/contestazioni fatti su Stripe e PayPal
├── README-CESSIONE-BIGLIETTO.md # Cessione biglietto tra utenti
├── README-TECH-STACK.md         # Stack tecnologico frontend/backend
├── README-GDPR.md               # Anonimizzazione GDPR (diritto all'oblio)
├── README-COOKIES.md            # Consenso cookie granulare per categoria
├── README-SEO.md                # Meta tag per pagina, sitemap, robots.txt, dati strutturati, llms.txt
├── README-SICUREZZA.md          # Invalidazione sessioni e disattivazione account
├── README-EDITOR-EVENTO.md      # Editor evento admin: guscio, kit componenti, barra Salva
├── README-ASSEMBLEE.md          # Assemblee dei soci: convocazione, quorum, deleghe, voto, verbale
├── README-QUOTE-ASSOCIATIVE.md  # Quote associative a periodi (copertura eventi, calendar/rolling)
├── README-LOCATION.md           # Pagina pubblica delle location (testo, righe, eventi, menu)
├── README-PAGINE-EVENTO.md      # Pagine evento a blocchi, righe e segnaposto
├── README-SUPPORTO.md           # Pagina Supporto: video di aiuto per lingua, anteprime, modale con consenso
├── README-CASSA.md              # Cassa POS touch: vendita in cassa, ordini della vendita, QR Stripe
├── README-BADGE.md              # Badge: template, canvas, icona fursuiter per evento
└── README-SERVIZIO-BADGE.md     # Servizio badge: badge su richiesta per lo staff, foto temporanee
```

### Configurazione a tre livelli

| Livello | Dove | Scopo |
|---------|------|-------|
| **`.env`** | File su disco | Credenziali infrastrutturali, segreti, URL base |
| **`AppSetting` (DB)** | Tabella MySQL | Impostazioni runtime modificabili da admin (mittente email, timeout, IBAN, ecc.) |
| **`UserProfile.preferences_*`** | Profilo utente | Override per-utente (lingua, timezone, formato date) |

Priorità di lookup in cascade: `UserProfile.preferences` → `AppSetting` (cache Redis 300s) → `Config` defaults → hardcoded fallback.

### Limite di upload (`UPLOAD_MAX_MB`)

- `AppSetting` `UPLOAD_MAX_MB` (Admin > Impostazioni > Log e sistema): dimensione massima del corpo di una richiesta, in MB. Default 10, tetto 50; vuoto, non numerico o <= 0 valgono 10, oltre 50 valgono 50.
- Applicato a ogni richiesta da un `before_request` registrato prima di `csrf.init_app` (`request.max_content_length`, Flask 3.1), quindi vale dalla richiesta successiva alla modifica, senza riavvio. `MAX_CONTENT_LENGTH` di `config.py` (10 MB) resta solo come riserva se la lettura dell'impostazione fallisce. Lettura centralizzata in `SettingsService.upload_max_bytes()`; pagina 413 e avviso del form gadget mostrano il valore effettivo.
- Deploy: il limite di nginx deve essere >= al valore scelto, altrimenti nginx risponde 413 prima dell'app. Su wild1 (controllo in sola lettura con `nginx -T | grep client_max_body_size`) il vhost `wildout.eu` (`/var/www/wildout.eu/_conf/connect-suite.conf`) ha `client_max_body_size 20M`: valori di `UPLOAD_MAX_MB` oltre 20 richiedono di alzarlo.

### Pool connessioni MySQL

Il pool è configurato con `pool_pre_ping=True` e `pool_recycle=120s` per tollerare server MySQL con `wait_timeout` basso (es. 180s). Parametri in `config.py → SQLALCHEMY_ENGINE_OPTIONS`.

---

## Sistema permessi

Due livelli distinti:

1. Permessi: slug atomici (es. `admin.all`, `event.checkin`, `finance.refund`, `volunteer.manage`)
2. Ruoli: bundle di permessi assegnabili agli utenti (Admin, Direttivo, Cassa, Check-in, Security, ecc.)

Il permesso `admin.all` è un bypass globale: `User.has_permission()` ritorna sempre `True`.

Nei blueprint usa i decorator:

```python
from app.utils.decorators import permission_required, staff_required

@permission_required('event.checkin')   # Permesso specifico
@staff_required                         # Qualsiasi ruolo staff
```

L'area `/admin` ha un `before_request` globale che richiede `is_admin_or_staff()`. Eccezione: `admin.badge_security_scan` è pubblico per scelta progettuale.

Per aggiungere un nuovo permesso:
1. Aggiungilo a `PERMISSIONS` in `init-setup.py`
2. Assegnalo ai ruoli in `ROLES` in `init-setup.py`
3. Riesegui `python init-setup.py` (idempotente) in ogni ambiente, produzione inclusa dopo il deploy: `upgrade-db.py` gestisce solo lo schema DB. Se lo si dimentica, i ruoli restano senza il nuovo permesso finché qualcuno non rilancia `init-setup.py` per un altro motivo (è successo il 20/09/2026).

---

## Email

### Modalità SMTP (default)

Configurata via `.env` (`MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`).  
Supporta STARTTLS (porta 587) e SSL (porta 465), con rilevamento automatico se non specificato.

### Modalità Gmail API (Google Workspace)

Per account Gmail/Workspace che non supportano SMTP con password standard.

Attivazione: pannello admin → Impostazioni → `MAIL_USE_GMAIL_API = True`

Richiede `credentials.json` e `token.json` in `credentials/`.  
Guida completa in **README-GMAIL.md**.

### Lingua dell'interfaccia: profilo vs URL

Le pagine bilingue hanno un URL per lingua (`/it/...`, `/en/...`). Regola:

- **Home**: `/it/` e `/en/` mostrano la home in quella lingua (`shop.index_localized`/`_en`); un altro codice di due lettere minuscole (`/de/`, `/fr/`…) porta con 302 a `/`. `/` resta `/` (nessun redirect) e mostra la lingua già scelta (sessione o profilo); altrimenti quella del browser se supportata (`it`/`en`), l'inglese per un browser in un'altra lingua, l'italiano (`DEFAULT_URL_LANG`) se il client non dichiara lingue (crawler); logica in `shop._root_language`. Nessun `?lang=` negli URL; gli hreflang di `/`, `/it/` e `/en/` puntano a `/it/` e `/en/`.

- **Utente non loggato**: comanda l'URL (la route scrive `session['language']`).
- **Utente loggato** (dalla v1.109.2): la lingua principale è quella del profilo (`UserProfile.preferences_language`). Una pagina localizzata in un'altra lingua (link vecchio, segnalibro, motore di ricerca, notifica già salvata) si apre senza redirect ed è resa interamente nella lingua dell'URL (testi, menu, nomi tradotti, link generati da `page_url`), ma `session['language']` non cambia: la home `/` e le pagine senza lingua nell'URL (`/tickets/`, `/notifications/`…) restano nella lingua del profilo. Vale anche per `/supporto` e `/support`. Fino alla v1.109.1 c'era invece un redirect 302 alla lingua del profilo (`redirect_to_profile_language`, rimosso).
- Meccanismo: le route con la lingua nell'URL chiamano `app.utils.routing.apply_url_language(lang)`, che scrive la lingua in sessione (così le letture esistenti di `session['language']` la vedono) e, per il loggato, annota in `request.environ['connet.session_language_restore']` la lingua precedente. `restore_session_language` la rimette appena prima del salvataggio della sessione, nell'interfaccia di sessione `LanguageRestoringSessionInterface` (`app/__init__.py`): gira su ogni risposta che salva la sessione, compresi redirect, 404 e 500. Destinazione del ripristino: la lingua del profilo letta in quel momento (un cambio lingua dal form preferenze resta anche se coincide con quella dell'URL), altrimenti quella annotata (anche dopo un logout nella stessa richiesta).
- Comunicazioni (email, notifiche in-app, messaggi Telegram, PDF del biglietto, conferme): sempre nella lingua del profilo del destinatario, mai in quella della pagina da cui partono né in quella di chi le innesca (staff, cron, webhook). Si generano dentro `app.utils.i18n.recipient_locale(lang)`, che oltre a `force_locale` imposta `session['language']` per la durata del blocco (le property tradotte dei modelli, `Event.name`, `EventTicket.name`, leggono la sessione) e all'uscita la rimette esattamente com'era (valore originale o chiave assente, sessione non marcata modificata: il cookie di chi naviga non cambia; la nota di `apply_url_language` resta intatta). I nomi di modello letti prima del blocco (`event_name = ...`, `room_name = ...`) passano da `recipient_text(lambda ...)`, valutato solo quando il testo viene formattato. Lingua non configurata: `_()` in italiano, sessione invariata.
- Il selettore lingua (`/set-language/<lang>`) per un utente loggato aggiorna anche `preferences_language`, altrimenti verrebbe subito riportato alla lingua precedente.
- Alla registrazione `preferences_language` prende la lingua della pagina da cui l'utente si iscrive (`auth.register`): la mail di verifica e le successive partono in quella lingua (prima un profilo senza lingua ripiegava su `it`). Se il profilo non ha ancora una lingua (account precedenti o creati dallo staff), la imposta il reinvio della mail di verifica con la lingua della pagina di login.

- Regola della lingua utente (v1.134.0, `user_language` e `request_language` in `app/utils/i18n.py`): lingua del profilo supportata → quella; definita ma non supportata (es. `de`) → `en` se supportata, altrimenti `it`; non definita → `it`. Le letture non creano profili bozza. Si salvano solo lingue supportate.
- Nessuna lista di lingue nel codice: si usa `Config.LANGUAGES` e la convenzione degli endpoint (`<endpoint>` per la lingua di default `it`, `<endpoint>_<lc>` per le altre). Il selettore lingua usa la stessa convenzione per risolvere la pagina gemella (`set_language`); gli slug di eventi e pagine custom sono tradotti nella lingua di destinazione.

### Contenuto delle pagine custom (sanitizzazione)

Il contenuto salvato da `/admin/pages/edit/<id>` passa da `app.utils.content.sanitize_page_content` (allowlist `bleach`): oltre ai tag base ammette `img`, `figure`/`figcaption`, `section`/`article`/`header`/`footer`, la struttura completa delle tabelle (`caption`, `colgroup`, `col`, `tfoot`) con gli attributi di dimensionamento (`width`, `height`, `border`, `cellpadding`, `align`, `colspan`...), `class` e `style` (solo proprietà CSS di impaginazione/testo, vedi `_PAGE_CSS_SANITIZER`) e i video YouTube/Vimeo con il gate consenso. Restano esclusi script, attributi `on*`, `javascript:`, `data:` e CSS con `url()`/`position`. I percorsi relativi verso `static/` (`../../../static/x.jpg`) sono riscritti in `/static/x.jpg`. Vale per tutti gli editor admin che usano `sanitize_welcome` / `sanitize_content_with_embeds` (hero, FAQ, dipartimenti, descrizioni, verbali, blocchi home). `/static` è nella radice del sito: va sempre scritto `/static/x.jpg`; i percorsi relativi (`../../../static/x.jpg`, che TinyMCE genera di default relativi alla pagina di admin) sono riscritti dal sanitizer e ogni editor admin imposta `relative_urls: false`. Nota: con bleach 6 l'attributo `style` viene scartato se non si passa un `css_sanitizer`. L'editor TinyMCE (`page_edit.html`) ha `verify_html: false` e `convert_urls: false` per non riscrivere HTML esterno; la sicurezza è solo lato server.

### Lingua delle email

Tutte le email partono nella lingua preferita del destinatario tramite `recipient_locale()` (`app/utils/i18n.py`: `force_locale` + `session['language']` per i nomi tradotti dei modelli). `send_email_to_user(user, subject_fn, ...)` riceve delle lambda, così le stringhe `_()` vengono valutate nel locale del destinatario e non in quello del richiedente.

---

## Code job asincrone (RQ)

Le operazioni CPU-intensive (invio email, export bulk) passano da una coda [Python-RQ](https://python-rq.org/) su Redis invece di girare in modo sincrono nel processo web Gunicorn. La coda è consumata da un processo worker Docker dedicato (`rq_worker.py`), separato da `web`.

| Coda | Task | Retry | Note |
|---|---|---|---|
| `high` | Invio email singolo (`send_email`), conferma pagamento unica (ricevute, biglietti, camera), riepilogo ordine | 3 tentativi, backoff (10s/30s/60s) | Alert staff via Telegram sul fallimento definitivo (mai su un tentativo intermedio) |
| `low` | Broadcast email/Telegram, export ZIP badge, export PDF RUNTS | 1 tentativo (export bulk), nessuno (broadcast) | Export bulk: notifica in-app al richiedente al completamento |

Sicurezza export bulk (ZIP badge, RUNTS): le route `/admin/jobs/<id>/status` e `/admin/jobs/<id>/download` verificano sia il permesso della route originale sia che il job appartenga a chi l'ha richiesto (`job.meta['requested_by_user_id'] == current_user.id`), quindi un altro admin con lo stesso permesso non può scaricare l'export di un collega. I file di output stanno fuori da `static/` (non raggiungibili da URL diretto) e un task del cron li cancella dopo 2h.

Restano fuori dalla coda per scelta: download ricevuta/biglietto utente (già cachati su disco, restano sincroni), anteprime badge singole nell'editor template (devono restare immediate), export GDPR/anonimizzazione (transazione atomica irreversibile, non un export bulk).

Comandi utili:

```bash
docker logs -f connet_worker              # log del worker RQ (code high + low, cron ricorrente)
docker logs -f connet_worker_high         # log del worker dedicato alla coda high (ricevute/biglietti)
# Varianti WebP/avatar piccoli dei file già caricati (una tantum dopo l'aggiornamento a 1.59.0, idempotente)
docker exec -w /app connet_web python -c "from app import create_app; from app.utils.images import backfill_webp; app=create_app(); app.app_context().push(); print(backfill_webp())"
docker exec connet_web python -c "from app.jobs import job_queues; print(job_queues.high.count, job_queues.low.count)"  # job in coda
```

RAM su host piccoli (es. sviluppo): `gunicorn.conf.py` legge il numero di worker da `GUNICORN_WORKERS` (predefinito 4, produzione). In sviluppo `docker-compose.override.yml` (non versionato) imposta `GUNICORN_WORKERS=2` e disattiva `worker_high` con un profilo mai attivato (`profiles: ["disabled-in-dev"]`): la coda `high` resta servita dal worker generico.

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
| 3b | Avviso proattivo disponibilità in esaurimento/esaurita per carrelli e ordini `pending_payment` (biglietti, camere, gadget, opzioni) |
| 4 | Solleciti pagamento ordini in sospeso (soglie per metodo: Stripe 24h/48h, Bonifico 3gg/deadline-2gg) |
| 5 | Annullamento automatico ordini scaduti + promozione dalla waiting list |
| 6 | Invio struttura camere a location esterne (batch/intervallo configurabili, rete di sicurezza) |
| 7 | Promemoria cutoff camere (slot liberi/mancanti) |
| 8 | Pulizia `instance/job_outputs/` (file degli export bulk RQ più vecchi del TTL, 2h - contengono dati personali, nulla li cancella se non questo task) |
| 9 | Retry cancellazione fisica GDPR pendente (`GdprErasureRequest.pending_physical_cleanup`, vedi sezione GDPR sotto) - se il fallimento persiste anche dopo il retry, avvisa lo staff (`send_staff_alert`, email+Telegram) |
| 10 | Scadenza automatica delle richieste di cessione biglietto non confermate/non decise dallo staff (`expire_pending_ticket_transfers`, vedi **README-CESSIONE-BIGLIETTO.md**) |
| 15 | PDF dei biglietti di eventi finiti (`purge_ended_event_ticket_pdfs`): si cancellano dopo la fine dell'evento; se qualcuno lo richiede, il PDF si rigenera e si cancella di nuovo dopo 30 giorni. Su disco resta una sola copia per biglietto, nella lingua attuale del proprietario (`store_ticket_pdf`) |

Tutte le soglie sono in ore o giorni (min 24h), quindi basta un'esecuzione ogni ora.

Esecuzione: non dipende da un cron esterno al container (crontab dell'host, non versionato, invisibile a `docker ps`). `run_super_cron()` gira come job RQ auto-rischedulante: `app.cron.scheduled_cron_job` esegue il cron e, in un blocco `finally`, mette in coda la propria prossima occorrenza un'ora dopo, così un crash imprevisto non interrompe la catena. Ogni occorrenza usa un `job_id` nuovo (prefisso `super_cron_recurring:`, mai fisso). Con un id fisso riusato a ogni giro, la scrittura del job futuro e la pulizia post-esecuzione di RQ (che applica `EXPIRE result_ttl` sulla chiave del job appena terminato) colpivano la stessa chiave Redis: il job futuro scadeva ~8 minuti dopo, ben prima della sua ora, e la catena si interrompeva senza errori visibili (bug reale in produzione e sviluppo, 22/09/2026, ~16h di task saltati). La catena si innesca una sola volta all'avvio del worker: `rq_worker.py` chiama `app.cron.seed_recurring_cron_if_missing()`, idempotente tra riavvii, che scandisce lo `ScheduledJobRegistry` della coda `low` cercando una voce con prefisso `super_cron_recurring:` i cui dati esistano ancora via `Job.exists()`. Il controllo scarta anche le voci orfane rimaste dal bug sopra, quindi la catena si ripara da sola al restart successivo. Il job passa dalla coda `low` alla schedulazione tramite il thread scheduler nativo di RQ (`Worker.work(with_scheduler=True)`), senza dipendenze aggiuntive: niente `rq-scheduler`, che richiede `rq>=2`, incompatibile con la versione pinnata in questo progetto.

### Script di backfill una tantum (assegnazione evento a transazioni manuali storiche)

`app/backfill_event_transactions.py` assegna un `event_id` alle transazioni POS manuali storiche (create con `create_manual_transaction` / `stripe_pos_check_status`, riconoscibili dal marker in `admin_notes`) la cui data di creazione cade nella finestra temporale di un solo evento. Non tocca mai ordini senza quel marker (es. acquisti di quota associativa dal checkout normale, anche con `event_id=None` nella stessa finestra).

Di default gira in dry-run (nessuna scrittura, solo report a schermo); con il flag `--apply` scrive sul database:

```bash
docker exec connet_web python -m app.backfill_event_transactions            # dry-run, solo report
docker exec connet_web python -m app.backfill_event_transactions --apply    # applica le assegnazioni
```

**Va eseguito una sola volta** nella vita del progetto e non va più rilanciato dopo che uno staff member ha riassegnato a mano l'evento di un ordine con l'azione "Riassegna Evento" nel dettaglio ordine admin. Dopo una riassegnazione manuale, `event_id IS NULL` può significare "mai assegnato" oppure "uno staff member ha riportato di proposito l'ordine a Generico", e rilanciare lo script sovrascriverebbe quella scelta senza avvisi.

### Script di backfill una tantum (order_path e item_type degli ordini storici)

Gli ordini creati prima dell'introduzione di `orders.order_path` e di `order_items.item_type` hanno questi campi a NULL (in produzione, al 24/10/2026: 215 ordini e 313 voci, dal 05/03 al 13/07/2026). Senza `item_type` le voci finiscono tra le entrate non mappate del Modello D RUNTS; senza `order_path` gli annullamenti a cascata non vedono l'albero dell'ordine.

- `connet-suite/backfill_order_path.py` calcola il path risalendo `linked_order_id` (radice `/id/`, figlio path del padre + `id/`; se il padre ha già un path, il figlio lo usa). Scrive con un UPDATE Core che riassegna `updated_at` a se stesso, quindi la data di ultima modifica degli ordini non cambia. Prima del commit verifica tutti gli ordini: path presente, che finisce con `/id/`, figlio uguale al path del padre + `id/`, nessuna FK orfana, `MAX(updated_at)` e checksum degli `updated_at` invariati. Se un controllo fallisce fa rollback ed esce con codice 2.
- `connet-suite/backfill_order_item_type.py` classifica con `resolve_order_item_type` (FK valorizzata, testo "donazion", "quota associativa"/"membership") e, solo per lo storico, con regole sul testo normalizzato (spazi compressi, maiuscole ignorate): uguaglianza per "Supplemento Badge" → `extra_badge_fee`, "Cena sociale" → `donation`, "Eco-Tumbler WildOut Personalizzato" → `gadget`; prefisso per "Soggiorno:" → `room` e "Contributo per raccolta fondi finalizzata a WildOut" → `donation`. Le regole storiche non sono in `resolve_order_item_type` e non valgono per gli ordini nuovi. Stampa le righe che restano NULL.

Entrambi stampano il database collegato e i conteggi prima/dopo. `--dry-run` esegue tutto e poi fa rollback. Senza `--dry-run` chiedono di digitare il nome del database; `--yes` salta la domanda. Un secondo lancio non trova niente da fare.

Procedura in produzione (wild1, dopo il deploy della versione che contiene gli script):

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
docker exec connet_web python backfill_order_path.py --dry-run         # atteso: "Niente da fare"
docker exec connet_web python backfill_order_item_type.py --dry-run    # atteso: 0 voci NULL
```

Verifiche: nel dry-run il database stampato è `connet_reg`, i NULL attesi dopo sono 0 per entrambi i campi, la riga `updated_at DOPO` coincide con `updated_at PRIMA`. Dopo l'esecuzione, nella pagina RUNTS dell'anno 2026 le entrate non mappate scendono a 0 e il totale delle entrate resta lo stesso. Per tornare indietro si ripristina il dump.

Prova su copia dei dati di produzione (24/10/2026, database temporaneo in sviluppo, poi eliminato): 215 path scritti (125 radici, 90 figli), `updated_at` invariati, 313 voci classificate e nessuna rimasta NULL. Modello D 2026: non mappate da 7.978,68 € a 0, totale invariato 11.732,22 €.

---

## Guide collegate

| File | Contenuto |
|------|-----------|
| [`README-DATABASE.md`](README-DATABASE.md) | Schema completo di tutte le tabelle con campi, tipi e relazioni |
| [`README-TELEGRAM.md`](README-TELEGRAM.md) | Configurazione del bot Telegram (webhook, comandi, notifiche, albero self-service camere) |
| [`README-GMAIL.md`](README-GMAIL.md) | Guida passo-per-passo per Gmail API OAuth2 (Google Workspace) |
| [`README-NOTIFICHE.md`](README-NOTIFICHE.md) | Architettura del sistema di notifiche in-app (campanella, polling, eventi coperti) |
| [`README-STANZE.md`](README-STANZE.md) | Prenotazione camere hotel: modalità di gestione, waiting list, self-service post-prenotazione |
| [`README-DISPONIBILITA.md`](README-DISPONIBILITA.md) / [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md) | Regola di occupazione (pagati e riserve attive), riserve per metodo di pagamento, approvazione e lista d'attesa |
| [`README-GADGET.md`](README-GADGET.md) / [`README-GADGET_EN.md`](README-GADGET_EN.md) | Catalogo gadget, giacenza di magazzino (fisica/disponibile), galleria foto con lightbox, upload incolla/trascina |
| [`README-RIMBORSI.md`](README-RIMBORSI.md) | Tracciamento rimborsi eseguiti fuori sistema (ordini e camere), report storico |
| [`README-PARTITA-DI-GIRO.md`](README-PARTITA-DI-GIRO.md) / [`README-PASS-THROUGH_EN.md`](README-PASS-THROUGH_EN.md) | Partita di giro su camere, opzioni e gadget: regola unica, esclusione da RUNTS e ricevute, riquadri income-stats, script di riemissione delle ricevute |
| [`README-EVENTI-GATEWAY.md`](README-EVENTI-GATEWAY.md) / [`README-GATEWAY-EVENTS_EN.md`](README-GATEWAY-EVENTS_EN.md) | Rimborsi, storni, contestazioni e frodi segnalati da Stripe/PayPal: sospensione, annullamento automatico, controllo giornaliero |
| [`README-CESSIONE-BIGLIETTO.md`](README-CESSIONE-BIGLIETTO.md) / [`README-TICKET-TRANSFER_EN.md`](README-TICKET-TRANSFER_EN.md) | Cessione di un biglietto pagato tra utenti registrati: prerequisiti, flusso conferma/staff, scadenza automatica, cessione dal bot Telegram |
| [`README-IL-TUO-EVENTO.md`](README-IL-TUO-EVENTO.md) | Menu "Il tuo evento": voci, pagina guida, riepilogo (biglietto, opzioni, merchandise, camera), annullamento di opzioni e gadget |
| [`README-CASSA.md`](README-CASSA.md) / [`README-CASSA_EN.md`](README-CASSA_EN.md) | Cassa POS touch: flusso operatore, regole, ordini di una vendita, pagamento con QR Stripe, scadenza vendite in sospeso |
| [`README-TECH-STACK.md`](README-TECH-STACK.md) | Stack frontend/backend completo con versioni delle librerie |
| [`README-GDPR.md`](README-GDPR.md) | Anonimizzazione GDPR (diritto all'oblio): a cosa serve, come si usa, cosa cancella/anonimizza/mantiene, registro e verifica |
| [`README-COOKIES.md`](README-COOKIES.md) | Consenso cookie granulare per categoria: schema, banner/pannello preferenze, come aggiungere un nuovo strumento |
| [`README-SEO.md`](README-SEO.md) | Meta tag personalizzabili per pagina, sitemap XML, robots.txt, hreflang/canonical, dati strutturati JSON-LD, `llms.txt`, analytics |
| [`README-SICUREZZA.md`](README-SICUREZZA.md) | Invalidazione immediata delle sessioni (`security_stamp`) e disattivazione manuale di un account (`account_disabled`) |
| [`README-ASSEMBLEE.md`](README-ASSEMBLEE.md) | Assemblee dei soci: regole statutarie (quorum, deleghe, maggioranze), modello dati, flusso convocazione→apertura→check-in→voto→verbale, limiti noti |
| [`README-QUOTE-ASSOCIATIVE.md`](README-QUOTE-ASSOCIATIVE.md) | Quote associative a periodi: copertura degli eventi, regole calendar/rolling, più quote per ordine, pagamento, staff, assemblee, migrazione dei dati |
| [`README-LOCATION.md`](README-LOCATION.md) | Pagina pubblica delle location: testo multilingua con immagini, righe di contenuto, sezioni ordinabili, eventi, menu Location, SEO |
| [`README-PAGINE-EVENTO.md`](README-PAGINE-EVENTO.md) | Pagine evento a blocchi: layout globale e per evento/pagina, righe di contenuto, segnaposto, blocco Sondaggio unico, elenco righe per destinazione |
| [`README-SUPPORTO.md`](README-SUPPORTO.md) / [`README-SUPPORT_EN.md`](README-SUPPORT_EN.md) | Pagina Supporto (`/supporto`, `/support`): video per lingua, anteprime automatiche e limiti di sicurezza, modale con consenso, menu, SEO, permesso `content.manage_support` |
| [`README-BADGE.md`](README-BADGE.md) / [`README-BADGE_EN.md`](README-BADGE_EN.md) | Badge: elementi del canvas, rendering/export/cache, icona fursuiter per evento (zampina, immagine, icona Bootstrap), controllo SVG |
| [`README-SERVIZIO-BADGE.md`](README-SERVIZIO-BADGE.md) / [`README-BADGE-SERVICE_EN.md`](README-BADGE-SERVICE_EN.md) | Servizio badge (`/admin/badge-service`): badge composto su richiesta senza scrivere nel DB, ZIP per la stampa, foto temporanee con pulizia a 24 ore, permesso `badge.service` |
| [`README-EDITOR-EVENTO.md`](README-EDITOR-EVENTO.md) / [`README-EVENT-EDITOR_EN.md`](README-EVENT-EDITOR_EN.md) | Editor evento admin: guscio (header, sidebar a gruppi), kit componenti, barra Salva, stato del redesign |
| [`CHANGELOG.md`](CHANGELOG.md) | Storico versioni (SemVer) - versione corrente in [`VERSION`](VERSION) |

---

## Punti di forza

### Dati storici congelati
Le ricevute fiscali congelano i dati dell'emittente al momento dell'emissione (`issuer_data` JSON immutabile), e lo stesso principio vale per i profili utente: sono versionati, ogni modifica approvata crea un nuovo snapshot mentre quello storico resta per audit. Anche gli `order_items` congelano prezzi e descrizioni al momento dell'acquisto.

### ACL a due livelli
Con permessi atomici raggruppati in ruoli, un operatore "Cassa" può creare transazioni ma non approvare bonifici, e un operatore "Check-in" può leggere i dati al varco ma non accedere alle finanze. Il permesso `admin.all` è l'unico bypass totale.

### Pool MySQL
`pool_pre_ping=True` e `pool_recycle=120s` evitano l'errore `MySQL Connection not available` con server che hanno `wait_timeout` basso (es. 180s), senza aumento percettibile della latenza.

### Cache delle impostazioni
`SettingsService` legge da Redis (TTL 300s), senza una query DB a ogni request. `set()` aggiorna la cache subito dopo il commit, evitando la race condition.

### Email nella lingua del destinatario
`send_email_to_user()` applica `recipient_locale()` con la lingua dell'utente destinatario, anche quando l'azione parte da admin, cron o webhook. Funziona anche senza request context (cron).

### Pagamenti
- Webhook Stripe verificati con `stripe.Webhook.construct_event` e firma endpoint
- Webhook PayPal verificati con `/v1/notifications/verify-webhook-signature` + cross-check importo
- Totale ricalcolato server-side, senza fidarsi del prezzo inviato dal client
- Le vendite in cassa usano `client_reference_id` = radice della vendita; il webhook le chiude con `finalize_pos_sale` (vedi **README-CASSA.md**)
- Transaction ID univoco per prevenire replay attack

### Candidature volontari integrate
Pagina "Unisciti a noi" e modulo `/it/volontari` con 19 dipartimenti, form con anti-spam (honeypot + rate limit), gestione admin (note, allegati, stati, CRUD dipartimenti con immagini), testo hero modificabile senza deploy.

### GDPR
Accesso ai dati personali di un utente da parte di uno staff senza `user.manage` richiede una motivazione registrata (`gdpr_access_reason`, log in `SystemLog`). Il diritto all'oblio (art. 17) usa un'anonimizzazione selettiva invece di un semplice `DELETE`: preserva ordini/ricevute/credito per obbligo di legge, rigenera gli snapshot pubblici degli eventi dove la persona compariva, e mantiene un registro separato ad accesso ristretto per ritrovare i record fiscali di chi è stato anonimizzato. Vedi **`README-GDPR.md`**.

---

## Sviluppi futuri

Sviluppi pianificati o in valutazione:

### Funzionalità evento
- Early Arrive / Late Leave: opzione prenotazione arrivo anticipato o partenza posticipata
- Notifica scadenza tessera durante evento: alert se la tessera dell'utente scade prima della fine dell'evento acquistato
- Dire in che stanza sei e con chi: integrazione prenotazioni stanza con profilo pubblico

### Finanza
- Ricevute con IVA separate: distinguere articoli con IVA (gadget/merchandise) da quelli esenti (biglietti, quota associativa) nelle ricevute PDF
- Nosecount avanzato: conteggio partecipanti per tipo con esportazione

### Sistema
- Accesso dashboard per tutti i ruoli staff: alcuni ruoli non vedono le statistiche della dashboard
- Profilo non si traduce: verificare e correggere sezioni del profilo non internazionalizzate

---

## Note di sviluppo

### Test pagamenti (Sandbox)

**Stripe:** usa una delle carte di test elencate nella [documentazione ufficiale Stripe](https://docs.stripe.com/testing) (es. `4242 4242 4242 4242`, scadenza futura, CVC e CAP qualsiasi).

**PayPal Sandbox:** crea un account sandbox personale dal [Developer Dashboard di PayPal](https://developer.paypal.com/dashboard/accounts) e usane le credenziali per il login in fase di test.

### Test automatici (pytest) - DB di test e ripristino a fine sessione

`connet_svil_test` è un database distinto da `connet_svil` (app di sviluppo), sullo stesso server MariaDB (verificato il 19/10/2026; la guardia in `test/conftest.py` rifiuta qualsiasi altro nome). `test/conftest.py` fa uno snapshot completo del DB all'avvio della sessione pytest e lo ripristina esattamente alla fine, anche se un test fallisce, quindi le righe create durante i test non sopravvivono. Dopo il ripristino invalida anche la cache Redis delle `AppSetting`: senza questo passaggio un valore scritto da un test (es. una fee gateway) restava in cache fino a un'ora dopo la fine della suite, disallineato dal DB appena ripristinato e invisibile nell'admin UI, che legge sempre dal DB. Altre cache in-process/Redis lette da `SettingsService` o simili, se aggiunte in futuro, vanno invalidate nello stesso punto (`_db_snapshot_and_restore` in `conftest.py`); altrimenti eseguire la suite mentre qualcuno usa l'app in sviluppo può mostrare per un po' calcoli (es. fee di rimborso) basati su valori diversi da quelli impostati.

L'app di test viene creata con `create_app(config_class=TestConfig)` (`TestConfig(Config)` definita in `conftest.py`, con `TESTING = True` e `MAIL_SUPPRESS_SEND = True` come attributi di classe), non impostando `application.config['TESTING'] = True` dopo `create_app()`. Flask-Mail decide se sopprimere l'invio reale (`MAIL_SUPPRESS_SEND`, di default = `app.testing`) al momento di `mail.init_app(app)`, dentro `create_app()`: impostarlo dopo è troppo tardi, e la suite tenta l'invio SMTP reale con le credenziali di `.env`, fallendo con `535 5.7.8 Error: authentication failed` (bug reale, fix 2026-08-30). Ogni nuova estensione Flask che legga `app.testing`/`app.config['TESTING']` nel proprio `init_app()` va verificata allo stesso modo.

### Test automatici (pytest) - isolamento dello storage filesystem

Oltre al DB (vedi sopra), anche i file mutabili scritti a runtime (upload, ricevute/biglietti generati, allegati GDPR, export) sono isolati tra suite pytest e ambiente di sviluppo. Tutto il codice applicativo che scrive/legge questo tipo di contenuto passa da `storage_path()` (`app/utils/storage.py`) invece di comporre percorsi direttamente su `current_app.root_path`. `storage_path()` risolve sotto `current_app.config['STORAGE_ROOT']` quando valorizzato, altrimenti ricade su `current_app.root_path` (comportamento identico a prima dell'introduzione dell'helper). `Config.STORAGE_ROOT` legge dalla env var `STORAGE_ROOT` al momento della definizione della classe (default `None`); `TestConfig`, definita in `test/conftest.py`, la valorizza esplicitamente su `app/private_test_storage/` (cartella gitignorata, ricreata da zero a ogni sessione pytest da una fixture session-scoped): la suite non tocca i file reali dell'ambiente di sviluppo, e viceversa.

### Test automatici (pytest) - costi fissi ridotti

- `TestDataFactory.make_user` assegna un hash della password `Test1234!` calcolato una volta per sessione (`_test_password_hash()` in `conftest.py`) invece di `set_password` (scrypt, ~0,15 s a utente); il login con la password funziona uguale.
- Fixture autouse `_skip_pdf_rendering`: `weasyprint.HTML.write_pdf` restituisce un PDF vuoto valido generato una volta per sessione (~1,4 s risparmiati per PDF); i template HTML vengono comunque compilati. Usa un `pytest.MonkeyPatch` proprio, non la fixture `monkeypatch`, per non anticiparne l'istanza rispetto a `factory` (le patch dei test resterebbero attive durante `factory.cleanup()`).
- Marker `real_pdf` (registrato in `pytest.ini`) per i test che devono generare il PDF vero: un test per tipo (biglietto, ricevuta nell'archivio GDPR, verbale assemblea, libro soci, export RUNTS, allegato cambio livello). Solo quelli: `pytest -m real_pdf test/`.
- Pulizia generica dei dati di scenario (`_LEAK_ROOT_TABLES`, `TestDataFactory._cleanup_new_rows`): `TestDataFactory` segna l'ultimo id delle tabelle radice (eventi, gadget, location, template badge, ruoli, dipartimenti, anni RUNTS, blocchi home, carosello, assemblee, coupon, utenti...) all'inizio del test; `cleanup()` cancella le righe più recenti e, seguendo le FK, tutte quelle che le referenziano, in un colpo solo con `FOREIGN_KEY_CHECKS` sospesi. Copre anche i dati creati senza factory (prima ~3.450 righe accumulate a fine suite: 319 eventi, 317 gadget, 172 location). Escluse `app_settings` (cache Redis), testi di benvenuto e log. Un test che chiama `factory.cleanup()` a metà non deve più cancellare a mano quei dati dopo.
- `test_aa_link_crawl_audit.py` (prima `test_zz_`): il crawl dei link gira per primo, ~18 s invece di ~5 minuti in coda.
- MariaDB di sviluppo con `innodb_flush_log_at_trx_commit = 2` (`/etc/mysql/mariadb.conf.d/99-connet.cnf`, solo sviluppo, mai in produzione).
- Effetto misurato il 18-19/10/2026: suite completa da 42 a 12 minuti, nessun test tolto.
- Email nei test: `send_async_email` non invia (né SMTP né API Gmail) con `MAIL_SUPPRESS_SEND` attivo (di default = `app.testing`) e scrive esito "SUPPRESSED"; il log `email_debug_*.log` dei test va in `STORAGE_ROOT/logs`, non nel log email dello sviluppo (v1.124.2).

Attenzione: solo la destinazione di `storage_path()` cambia, non `static_folder` di Flask, quindi i file scritti dal codice applicativo sotto lo `STORAGE_ROOT` isolato durante i test non sono raggiungibili tramite la route `/static/...`, che serve sempre dall'albero reale (`root_path`). Un test che facesse `GET /static/uploads/...` su un file appena scritto dall'app fallirebbe per questo motivo, senza che ci sia un bug.

`test/conftest.py` imposta `os.environ['STORAGE_ROOT']` in testa al file, prima di importare `app`, per lo stesso motivo e con la stessa cautela già documentati sopra per `DB_NAME`. `Config.STORAGE_ROOT` legge da `os.environ` al momento della definizione della classe, quindi qualunque app secondaria creata con `Config` di default invece di `TestConfig` (`run_super_cron()`, `init-setup.py::setup_database()`, la fixture `csrf_app` di `test_security_boundaries.py`, …) deve trovare la env var già valorizzata; altrimenti ricade su `current_app.root_path` pur puntando al DB di test. È un bug reale trovato in verifica finale, insieme a una fuga di stato tra test in `test_storage_path.py` (un test che sporcava `STORAGE_ROOT` senza ripristinarlo a fine test). `TestConfig.STORAGE_ROOT`, più sotto nello stesso file, legge la stessa `os.environ['STORAGE_ROOT']` invece di ricalcolare il path da zero, così i due valori coincidono per costruzione. `app/services/bulk_jobs_service.py` (`instance/job_outputs/`, usato dall'export ZIP badge e RUNTS) risolve allo stesso modo su `STORAGE_ROOT` quando valorizzato: è un albero distinto da `root_path` (`current_app.instance_path` è sibling, non annidato), quindi non rientra nella copertura di `storage_path()` e va controllato inline con lo stesso pattern di una riga. Dettagli: `docs/superpowers/specs/2026-09-07-test-storage-isolation-design.md`.

### Credenziali MySQL per sviluppo

Il container dev monta il DB tramite `host.docker.internal`. Il file `mysql-test.py` nella root del progetto (non committato) contiene le credenziali di sviluppo locale e non va mai committato.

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

Applicato solo su questo ambiente di sviluppo, dopo il rename del repository GitHub. La produzione resta sui vecchi nomi legacy (container, cartella e rete Docker con il prefisso precedente) finché non si applica lo stesso passaggio anche lì.

Per replicare in produzione:

1. `git pull` sul branch che include il commit di rename (vedi CHANGELOG 1.4.1).
2. `docker compose down` (i nomi container/rete cambiano: un semplice restart non basta).
3. Verificare che non resti una rete Docker orfana con lo stesso subnet (`docker network ls`; in sviluppo la rete legacy (172.31.0.0/24) è dovuta essere rimossa manualmente con `docker network rm` prima che Compose potesse ricreare `portale_connect_net` sullo stesso subnet).
4. `docker compose up -d --build`.
5. Verificare `docker ps` (nuovi nomi `connect_*`, tutti `healthy`) e rilanciare la suite pytest.

Note:
- Il volume Redis (`<progetto>_redis_data`) non è interessato: il suo nome deriva dalla cartella radice del repository (`portale`/quella scelta sul server), non dal namespace dell'applicazione.
- Il nome del database (`connect_suite_dev_test` per i test, `connect_suite_db` in produzione) non è stato toccato in questo rename: è una scelta separata, da valutare a parte se si vuole allineare anche quello.

### Rename namespace → `comnet-suite`/`comnet_*` (12/09/2026)

Il nome del prodotto è cambiato da "Connect Suite" a "ComNet Suite" (Community Network Suite), e il namespace tecnico è stato allineato di conseguenza. Applicato lo stesso giorno sia in sviluppo sia in produzione (12/09/2026): a differenza del rename precedente, qui la produzione era rimasta ferma a un commit di 3 settimane prima (mai aggiornata dal rename WildOut→Connect Suite), quindi l'applicazione ha comportato anche il recupero dell'intero arretrato di sviluppo in un solo passaggio: backup completo del DB prima di qualunque modifica e migrazione manuale dei dati reali non tracciati da git (upload, archivi GDPR, credenziali Gmail) dalla vecchia cartella `wildout-portal/` (mai rinominata in precedenza) alla nuova `comnet-suite/`, verificata byte per byte prima di rimuovere l'origine.

Per replicare in produzione:

1. `git pull` sul branch che include il commit di rename.
2. `docker compose down` (i nomi container/rete cambiano: un semplice restart non basta).
3. Verificare che non resti una rete Docker orfana con lo stesso subnet (`docker network ls`; potrebbe servire `docker network rm` sulla vecchia `portale_connect_net` prima che Compose possa ricreare `portale_comnet_net` sullo stesso subnet).
4. `docker compose up -d --build`.
5. Verificare `docker ps` (nuovi nomi `comnet_*`, tutti `healthy`) e rilanciare la suite pytest.

Note:
- Il volume Redis (`<progetto>_redis_data`) non è interessato, per lo stesso motivo del rename precedente.
- Il nome del database (`connect_suite_dev_test`/`connect_suite_db`/`connect_suite_user`) non è stato toccato in questo rename: come nel rename precedente, la scelta è rimandata a parte.

### Rename namespace → `connet-suite`/`connet_*` (12/09/2026, correzione)

Il rename precedente a "ComNet Suite" (Community Network Suite) è stato corretto in giornata: il nome giusto è ConNet Suite, che sta per "Convention Network Suite" (più coerente con l'ambito del progetto: gestione di convention ed eventi). Applicato lo stesso giorno sia in sviluppo sia in produzione, stessa procedura del rename precedente.

Per replicare in produzione:

1. `git pull` sul branch che include il commit di correzione.
2. `docker compose down`.
3. Verificare che non resti una rete Docker orfana con lo stesso subnet (`docker network rm` sulla vecchia `portale_comnet_net` prima che Compose possa ricreare `portale_connet_net`).
4. `docker compose up -d --build`.
5. Verificare `docker ps` (nuovi nomi `connet_*`, tutti `healthy`).
6. **Attenzione**: come già avvenuto nel passaggio wildout-portal→comnet-suite, un `git pull`/`reset` sposta solo i file tracciati da git. I dati reali non tracciati (`static/uploads`, `static/snapshots`, `private_gdpr_archives`, `credentials/`) restano nella vecchia cartella `comnet-suite/` e vanno migrati manualmente (`rsync` + verifica `diff -rq` prima di rimuovere l'origine) prima del rebuild.

Note:
- Il volume Redis non è interessato.
- Il nome del database inizialmente non era stato toccato in questo rename; è stato allineato subito dopo (vedi sezione successiva).
- Repository GitHub rinominato nuovamente `ComNet-Suite_repo` → `ConNet-Suite_repo` (torna al nome originale).

### Rename del database (12/09/2026)

Nei rename precedenti il nome del database era rimasto invariato per scelta; qui, su richiesta esplicita, è stato allineato anche quello: schema/utente MySQL `wildout_svil`/`wildout_svil_test` (sviluppo/test) → `connet_svil`/`connet_svil_test`, `wildout_reg` (produzione) → `connet_reg`. Procedura seguita in entrambi gli ambienti: backup completo, creazione del nuovo schema e del nuovo utente (password rigenerata, mai riusata quella vecchia), copia dati con `mysqldump | mysql` (verificata con conteggio tabelle e righe delle tabelle principali), aggiornamento di `DB_NAME`/`DB_USER`/`DB_PASSWORD` in `.env`, ricreazione dei container. In produzione l'app è stata fermata (`docker compose stop web worker`) prima della copia per evitare scritture perse durante il cutover. I vecchi schema/utente (`wildout_svil`/`wildout_svil_test`/`wildout_reg`) sono stati tenuti come rete di sicurezza per qualche ora, poi eliminati (`DROP DATABASE`/`DROP USER`) una volta verificato che entrambi gli ambienti funzionassero correttamente sui nuovi schema (suite pytest completa verde in sviluppo, health check + conteggio ordini/utenti invariato in produzione).

### Permessi DB minimi

```sql
CREATE USER 'connet_reg'@'172.%' IDENTIFIED BY 'PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP,
      INDEX, REFERENCES, CREATE VIEW, SHOW VIEW, TRIGGER,
      LOCK TABLES, DELETE HISTORY ON connet_reg.* TO 'connet_reg'@'172.%';
FLUSH PRIVILEGES;
```
