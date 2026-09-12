# Notifiche In-App - Documentazione Tecnica

*[Read in English](README-NOTIFICATIONS_EN.md)*

## Indice

1. [Cos'è e come si usa (UI)](#cosè-e-come-si-usa-ui)
2. [Meccanica client-side (campanella, popup, polling)](#meccanica-client-side-campanella-popup-polling)
3. [Architettura lato server](#architettura-lato-server)
4. [Elenco completo eventi per area](#elenco-completo-eventi-per-area)
5. [Come aggiungere un nuovo evento](#come-aggiungere-un-nuovo-evento)
6. [Modelli del database coinvolti](#modelli-del-database-coinvolti)

---

## Cos'è e come si usa (UI)

Ogni pagina del portale, lato utente e lato admin, mostra un'icona a campanella 🔔 in alto nella barra di navigazione, sia in desktop che in mobile. È lo stesso elemento in entrambe le viste - il markup vive in `app/templates/_notifications_bell.html`, incluso sia da `base.html` che da `base_admin.html` - e cliccandola si apre un menu a tendina con le notifiche più recenti dell'utente collegato.

**Cosa vede l'utente:**
- Un **pallino rosso** sopra la campanella indica quante notifiche sono ancora non chiuse ("dismissed"); sparisce quando arriva a 0.
- Cliccando la campanella si apre un **menu a tendina** con le ultime 10 notifiche attive: titolo, breve messaggio, e "quanto tempo fa" (es. "3 minuti fa").
- **Raggruppamento automatico**: da 2 notifiche attive in su dello stesso stato ordine (`order_created`/`order_paid`/`order_cancelled`) il dropdown le collassa in un'unica riga con contatore (es. "3 ordini pagati") e un link all'elenco ordini filtrato per quello stato, invece di elencarle una per una. Notifiche di altri tipi, o uniche nel loro tipo, restano individuali, e chiudere una riga di gruppo chiude **tutte** le notifiche di quel tipo in un colpo.
- Cliccando su una notifica (non di gruppo) si atterra direttamente sulla pagina rilevante - il dettaglio di un ordine, la propria scheda associativa - e la notifica viene marcata letta in automatico.
- C'è una **X** su ogni riga per chiuderla singolarmente senza aprirla, e il link "Cancella tutte" in cima al menu per chiuderle tutte insieme.
- **Auto-dismiss**: alcune notifiche scompaiono da sole quando un evento successivo le rende obsolete, senza che l'utente debba chiuderle a mano. La notifica "ordine in attesa di pagamento" sparisce appena arriva "pagamento confermato" per lo stesso ordine; una richiesta di trasferimento/cancellazione/cambio camera, sia quella del richiedente sia quella allo staff, sparisce appena arriva l'esito. Dettagli in [Architettura lato server](#architettura-lato-server).
- Se arriva una notifica nuova mentre si naviga il portale (rilevata da un controllo periodico, vedi sotto), per 5 secondi compare vicino alla campanella un **piccolo avviso giallo** ("Ci sono nuove notifiche da leggere") e il pallino rosso si aggiorna da solo, senza ricaricare la pagina.

**Nessuna configurazione richiesta**: ogni utente vede automaticamente ciò che gli spetta - un cliente vede i propri ordini/tessera/camere, lo staff vede gli eventi che riguardano il proprio ruolo (es. le richieste di rimborso arrivano a chi ha il permesso finanza). Non c'è una pagina di storico completo: nel menu compaiono solo le notifiche non ancora chiuse, e una volta chiusa - o aperta, o superata da un evento successivo via auto-dismiss - una notifica sparisce dalla campanella per sempre. Resta comunque nel database per log/debug, semplicemente non viene più mostrata.

---

## Meccanica client-side (campanella, popup, polling)

Il markup della campanella vive in `app/templates/_notifications_bell.html` (incluso da `base.html` e `base_admin.html`); la logica JS sta invece tutta in `app/templates/base.html` (righe ~376-571).

| Comportamento | Come funziona |
|---|---|
| Badge conteggio | Renderizzato al caricamento pagina da un context processor (`inject_notifications`, `app/__init__.py`), poi aggiornato via polling |
| Raggruppamento | Sia il context processor sia la route di polling richiamano `build_grouped_notifications()` (`app/notification_service.py`), che collassa le notifiche di stato ordine (2+ dello stesso tipo) in una riga sintetica con `is_group=True`, `id` sintetico (`group-<type>`) e link all'elenco ordini filtrato |
| Popup "nuove notifiche" | Al caricamento pagina, confronta l'id numerico dell'ultima notifica (`latest_numeric_id`, sempre il MAX id reale anche quando la più recente in lista è un gruppo) con quello salvato in `localStorage` (chiave `connet_last_notification_toasted_id`) - se è più recente, mostra il popup giallo per 5 secondi. Così il popup appare una sola volta per notifica, anche navigando tra più pagine |
| Polling | Ogni **45 secondi** (`POLL_INTERVAL_MS`), se la scheda del browser è visibile (`document.visibilityState === 'visible'`), interroga `GET /notifications/poll` e aggiorna badge + lista + eventuale popup senza ricaricare la pagina |
| Chiusura singola | Click sulla X di una riga individuale → `POST /notifications/<id>/dismiss` via `fetch`, rimuove la riga dal DOM e aggiorna il badge |
| Chiusura di un gruppo | Click sulla X di una riga di gruppo → `POST /notifications/dismiss-type/<notif_type>`, chiude tutte le notifiche attive di quel tipo per l'utente e rimuove la riga dal DOM |
| Chiudi tutte | Click su "Cancella tutte" → `POST /notifications/dismiss-all`, svuota la lista |
| Apertura | Click sul titolo/messaggio (notifica individuale) → naviga a `GET /notifications/<id>/open`, che marca la notifica come letta e reindirizza a `notification.url` (o alla home se non impostato) |

Tutte le route sopra vivono in `app/blueprints/notifications.py`, dietro `@login_required` e con un controllo esplicito che chi chiama sia davvero il proprietario della notifica (`notification.user_id != current_user.id` → 404). La route `poll` è anche rate-limitata (`@limiter.limit("20 per minute")`).

---

## Architettura lato server

### Le funzioni da cui parte sempre tutto

Ogni nuova notifica nel progetto passa da una di queste due funzioni, senza eccezioni, e mai da `create_notification()` direttamente:

```python
notify_user(user, notif_type, title_fn, message_fn, *, email_fn=None, telegram_text_fn=None,
            telegram=True, force=False, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/notification_service.py`. Questo è il **vero punto d'ingresso per qualunque notifica a un singolo utente**: 49 punti di chiamata nel progetto tra `email_service.py`, `cron.py` e i blueprint utente/admin. Gestisce in un colpo solo i 3 canali (web sempre creata, email/Telegram opzionali passando `email_fn`/`telegram_text_fn`) e applica il gating sulle preferenze utente `UserProfile.preferences_email_notifications`/`preferences_telegram_notifications`, a meno che non si passi `force=True`. `title_fn`/`message_fn` sono funzioni senza argomenti (tipicamente `lambda: _("...")`) valutate **dentro** `force_locale(_user_locale(user))`: sempre nella lingua preferita del destinatario, mai in quella di chi ha scatenato l'evento. `url` è sempre un path relativo con prefisso di lingua (es. `/it/ordini/dettagli/abc123`), mai `url_for(...)`, così resta valido anche fuori da un contesto di richiesta HTTP, come nel cron. `related_order_id`/`related_request_type`/`related_request_id` sono opzionali e alimentano l'auto-dismiss (vedi sotto).

```python
_notify_web(user, notif_type, title_fn, message_fn, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Helper interno di basso livello: crea **solo** la notifica web per un singolo utente. Non va chiamato dal codice applicativo, è pensato per uso interno di `notify_user()` e `_notify_staff()`, e infatti in tutto il progetto non c'è nessun punto di chiamata diretto a `_notify_web`.

```python
_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None,
              related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Crea la notifica per **ogni membro dello staff** che possiede il permesso indicato, bypassato da chi ha `admin.all`. Itera tutti gli utenti, filtra per `has_permission(permission_slug)`, e richiama `_notify_web` per ciascuno, quindi ogni destinatario riceve comunque il testo nella propria lingua. Serve per eventi che riguardano lo staff nel suo complesso - nuovo incasso, richieste in coda, allarmi di sicurezza - non un singolo cliente, ed è la funzione da chiamare direttamente dal codice applicativo quando serve un broadcast staff.

### Auto-dismiss: notifiche superate da un evento successivo

Due meccanismi indipendenti, entrambi in `app/notification_service.py`, tolgono dalla campanella le notifiche non più valide senza che l'utente debba fare nulla:

- **Stato ordine** (`create_notification`): se `related_order_id` è valorizzato e `type` è uno dei tre stati-ordine (`ORDER_STATUS_NOTIF_TYPES = ('order_created', 'order_paid', 'order_cancelled')`), prima di creare la nuova riga vengono dismesse tutte le notifiche ancora attive dello stesso utente, stesso ordine, con `type` in quel gruppo di 3. Una sola regola copre sia il caso "il pagamento supera l'attesa" sia "l'annullamento supera qualunque stato precedente".
- **Richieste generiche** (`dismiss_notifications_for_request(request_type, request_id)`): copre qualunque richiesta soggetta a decisione - cambio data/tipo camera, trasferimento, cancellazione, invito camera, rimborso e così via. Il codice applicativo la chiama **subito prima** di creare la notifica di esito, esattamente nel punto in cui la richiesta cambia stato, e in un solo colpo dismette tutte le notifiche attive collegate a quella `related_request_type`/`related_request_id`, di qualunque destinatario, cliente o staff.

### Raggruppamento: `build_grouped_notifications(user, limit=10)`

Anche questa in `app/notification_service.py`. Recupera tutte le notifiche attive dell'utente e separa quelle di tipo `order_created`/`order_paid`/`order_cancelled` (`GROUP_STATUS_LABELS`) dal resto: se per uno di questi tipi ci sono 2+ righe le collassa in un dict sintetico (`is_group=True`, contatore, link all'elenco ordini filtrato per stato), mentre il resto passa individualmente. È usata sia dal context processor `inject_notifications` sia dalla route `poll`, proprio per evitare due implementazioni che rischierebbero di divergere.

### Il modello dati

`Notification` (`app/models/system.py`) ha `user_id`, `type`, `title`, `message`, `url`, `created_at`, `dismissed_at`, più due collegamenti opzionali usati solo per l'auto-dismiss. Non sono vere relazioni di dominio: la notifica resta generica e mostrabile senza doverle risolvere.
- `related_order_id` (FK verso `orders.id`, nullable), popolato solo per `order_created`/`order_paid`/`order_cancelled`.
- `related_request_type`/`related_request_id` (stringa + intero, nullable): collegamento **polimorfico** non-FK, lo stesso pattern usato altrove nello schema (es. `credit_ledger_entries.related_request_type`/`related_request_id`), perché la tabella referenziata cambia in base al tipo - cambio data/tipo camera, trasferimento, cancellazione, invito camera, rimborso, tesseramento...

A distinguere un evento dall'altro ai fini di UI/routing resta comunque il campo `type` (es. `order_paid`, `staff_new_payment`), mai mostrato all'utente.

---

## Elenco completo eventi per area

Il sistema copre **6 aree**: Ordini/Pagamenti, Tessere, Camere, Modifiche Ordine (cambio tier biglietto/riduzione gadget-opzioni), Admin/staff, Cron. L'area Camere, insieme al meccanismo di auto-dismiss, collega alle notifiche in-app tutti i flussi camere che già inviano email/Telegram. Nel complesso è coperto ogni punto del progetto che invia già email/Telegram: la notifica in-app viene sempre **aggiunta accanto**, mai in sostituzione dei canali esistenti.

**Eccezione deliberata: anonimizzazione GDPR.** L'anonimizzazione account (`app/services_gdpr.py`, vedi `README-GDPR.md`) non crea nessun `notif_type` in-app: notifica solo via Telegram DM ai soli `admin.all` (`notify_admins_telegram_alert`, non il canale Staff generico), e anzi **cancella** tutte le `Notification` esistenti dell'utente anonimizzato per non lasciare traccia nel suo pannello dopo la cancellazione dei dati. È l'unico flusso del progetto, tra quelli con email/Telegram, che intenzionalmente non ha un corrispettivo in-app.

### Ordini e Pagamenti (destinatario: il cliente)

| `notif_type` | Evento |
|---|---|
| `order_created` | Ordine creato (in attesa di approvazione o pagamento) |
| `order_paid` | Pagamento confermato |
| `order_cancelled` | Ordine annullato (sia su richiesta, sia per timeout automatico) |
| `membership_approved` | Iscrizione all'evento approvata dallo staff |
| `payment_reminder` | Sollecito pagamento in sospeso |
| `waiting_list_promoted` | Si è liberato un posto, promosso dalla lista d'attesa |
| `refund_rejected` | Richiesta di rimborso rifiutata |
| `refund_processed` | Rimborso eseguito con successo (collegato con `related_request_type='order_refund'` quando l'ordine è noto) |

### Tessere / Soci (destinatario: il socio)

| `notif_type` | Evento |
|---|---|
| `membership_application_received` | Domanda di ammissione (o richiesta modifica dati) ricevuta |
| `membership_profile_approved` | Ammissione a socio approvata |
| `membership_profile_rejected` | Domanda di ammissione respinta |
| `membership_profile_unlocked` | Profilo sbloccato per ricompilazione |
| `membership_onboarding_reminder` | Reminder: scheda associativa non ancora completata |
| `membership_profile_expelled` | Stato socio aggiornato (espulsione o dimissioni) |

### Camere (destinatario: il cliente/ospite)

| `notif_type` | Evento |
|---|---|
| `room_order_created_by_staff` | Lo staff ha assegnato una camera, in attesa di pagamento |
| `room_invitation` | Invito a entrare in una camera, o richiesta di adesione ricevuta dal proprietario |
| `room_invitation_decided` | Esito di un invito/richiesta di adesione camera (accettato o rifiutato) |
| `room_occupant_left` | Un ospite ha lasciato la camera (al proprietario) |
| `room_occupant_removed` | Rimosso dalla camera da staff/proprietario |
| `room_occupant_moved` | Spostato in un'altra camera |
| `room_transfer_request` | Proposta di trasferimento camera ricevuta |
| `room_transfer_decided` | Trasferimento camera non accettato dal destinatario |
| `room_transfer_executed` | Trasferimento camera completato (inviata sia al vecchio che al nuovo proprietario) |
| `room_cancellation_decided` | Camera cancellata dallo staff |
| `room_cancellation_rejected` | Richiesta di cancellazione camera rifiutata dallo staff |
| `room_date_change_awaiting_staff` | Richiesta di modifica date in attesa di approvazione staff |
| `room_date_change_pending` | Modifica date camera accettata |
| `room_date_change_rejected` | Richiesta di modifica date camera rifiutata dallo staff |
| `room_date_change_executed` | Date camera modificate con successo |
| `room_type_change_awaiting_staff` | Richiesta di cambio tipologia camera in attesa di approvazione staff |
| `room_type_change_pending` | Cambio tipologia camera accettato |
| `room_type_change_rejected` | Richiesta di cambio tipologia camera rifiutata dallo staff |
| `room_type_change_executed` | Tipologia camera modificata con successo |

Le richieste soggette a decisione (invito, trasferimento, cancellazione, cambio data/tipo) usano `related_request_type`/`related_request_id` per l'auto-dismiss: la notifica "in attesa", sia quella del richiedente sia l'omologa allo staff nella tabella sotto, sparisce da sola non appena arriva l'esito.

### Modifiche Ordine - cambio tier biglietto / riduzione gadget-opzioni (destinatario: il cliente)

Gestite da `app/ticket_modification_service.py`, con la coda in `/admin/queue/order-modification-requests`.

| `notif_type` | Evento |
|---|---|
| `ticket_tier_change_awaiting_staff` | Richiesta cambio tier biglietto in attesa di approvazione staff |
| `ticket_tier_change_pending` | Cambio tier accettato, in attesa di pagamento del conguaglio (upgrade) |
| `ticket_tier_change_rejected` | Cambio tier rifiutato dallo staff |
| `ticket_tier_change_executed` | Cambio tier applicato - l'email allega il PDF del biglietto aggiornato (nuovo tier, gadget inclusi, data/location) con nota che il vecchio biglietto non è più valido |
| `addon_reduction_awaiting_staff` | Riduzione gadget/opzione in attesa di approvazione staff |
| `addon_reduction_rejected` | Riduzione gadget/opzione rifiutata |
| `addon_reduction_executed` | Riduzione gadget/opzione applicata |

### Modifiche Ordine (destinatario: lo staff)

| `notif_type` | Permesso | Evento |
|---|---|---|
| `staff_ticket_tier_change_request` | `event.manage` | Richiesta cambio tier biglietto in coda |
| `staff_addon_reduction_request` | `event.manage` | Richiesta riduzione gadget/opzione in coda |

### Admin/Staff (destinatario: broadcast a chi ha il permesso indicato, via `_notify_staff`)

| `notif_type` | Evento | Permesso |
|---|---|---|
| `staff_new_payment` | Nuovo incasso | `finance.view` |
| `staff_order_cancelled` | Ordine annullato | `finance.refund` |
| `staff_refund_requested` | Richiesta di rimborso ricevuta | `finance.refund` |
| `staff_refund_request_revoked` | Richiesta di rimborso ritirata dal cliente | `finance.refund` |
| `staff_membership_application` | Nuova domanda socio / modifica dati | `user.manage` |
| `staff_room_transfer_request` | Richiesta trasferimento camera in coda | `event.rooms.manage` |
| `staff_room_cancellation_request` | Richiesta cancellazione camera in coda | `event.rooms.manage` |
| `staff_room_date_change_request` | Richiesta modifica date camera in coda | `event.rooms.manage` |
| `staff_room_type_change_request` | Richiesta modifica tipologia camera in coda | `event.rooms.manage` |
| `staff_login_bruteforce` | Blocco per tentativi di accesso sospetti | `system.audit` |
| `staff_privilege_escalation_attempt` | Tentativo di auto-assegnazione ruolo Admin | `admin.all` |
| `staff_payment_amount_anomaly` | Importo anomalo su webhook PayPal | `finance.refund` |

### Cron (automatismi periodici)

| `notif_type` | Evento | Destinatario |
|---|---|---|
| `telegram_invite_reminder` | Invito a collegare il bot Telegram | Cliente |
| `abandoned_cart_reminder` | Carrello abbandonato da 24h | Cliente |
| `payment_reminder` | Sollecito pagamento in sospeso (bande orarie/giorni per Stripe/PayPal/Bonifico) | Cliente |
| `waiting_list_promoted` | Promozione automatica dalla lista d'attesa per timeout di un altro ordine | Cliente |
| `room_reminder_missing` | Promemoria: non hai ancora prenotato una camera per l'evento | Cliente |
| `room_reminder_free_slots` | Promemoria: la tua camera ha ancora posti liberi da riempire | Proprietario camera |
| `staff_rooms_sent_to_location` | Struttura camere inviata con successo alla location | Staff (`event.rooms.manage`) |

**Fuori scope, in tutte le aree**: gli alert tecnici/di crash restano solo su Telegram/log file, così come l'errorhandler 500 globale e i riepiloghi di broadcast email/Telegram completati.

---

## Come aggiungere un nuovo evento

1. Individua il punto nel codice dove viene già inviata un'email o un messaggio Telegram per l'evento che vuoi coprire.
2. Subito dopo quella chiamata, mai in sostituzione, aggiungi una delle due:
   - `notify_user(user, 'nome_evento', lambda: _("Titolo breve"), lambda: _("Messaggio breve per il dropdown."), email_fn=..., telegram_text_fn=..., url="/it/path/relativo")` per un singolo destinatario. Non chiamare `_notify_web` direttamente: è solo l'helper interno usato da `notify_user`/`_notify_staff`.
   - `_notify_staff('permesso.slug', 'nome_evento', ...)` per un broadcast staff.

   Se l'evento riguarda un ordine e deve superare automaticamente uno stato precedente dello stesso ordine, passa `related_order_id=order.id` e usa uno dei tre `notif_type` già presenti in `ORDER_STATUS_NOTIF_TYPES` (`order_created`/`order_paid`/`order_cancelled`); non estendere quella tupla per nuovi tipi senza una vera necessità. Se invece l'evento è l'esito di una richiesta soggetta a decisione (un nuovo tipo di richiesta gestito con approvazione/rifiuto), passa `related_request_type='tuo_tipo'` e `related_request_id=richiesta.id` sia sulla notifica "in attesa" sia su quella di esito, e richiama `dismiss_notifications_for_request('tuo_tipo', richiesta.id)` subito prima di creare la notifica di esito.
3. Il testo deve essere breve e pensato per il dropdown, una riga, non il testo più lungo e formale della mail - e va sempre passato tramite `_()` per la traduzione.
4. Esegui il ciclo traduzioni standard del progetto: `pybabel extract` → `update` → traduci in EN → rimuovi `fuzzy` → `compile`.
5. Non serve nessuna migrazione di schema per un nuovo `type`, il modello `Notification` è già generico e riusabile. Una migrazione serve solo se introduci un nuovo meccanismo di collegamento oltre a `related_order_id`/`related_request_type`/`related_request_id`.

---

## Modelli del database coinvolti

```
Notification
├── user_id → User                - destinatario (sempre un singolo utente, mai una FK a un gruppo)
├── type                          - stringa libera, es. 'order_paid', 'staff_new_payment' (mai mostrata all'utente)
├── title                         - titolo breve, già tradotto nella lingua del destinatario
├── message                       - messaggio breve, già tradotto
├── url                           - path relativo dove portare l'utente al click (nullable)
├── related_order_id → Order      - nullable, popolato solo per order_created/order_paid/order_cancelled; abilita l'auto-dismiss di stato ordine
├── related_request_type          - stringa libera, nullable; collegamento polimorfico (non FK) a qualunque richiesta soggetta a decisione
├── related_request_id            - intero, nullable; id della richiesta nella tabella indicata da related_request_type
├── created_at
└── dismissed_at                  - NULL finché non chiusa/aperta/auto-superata; una volta valorizzata, sparisce dalla campanella
```

Indici: `(user_id, dismissed_at)` tiene economica la query "notifiche attive dell'utente corrente", eseguita a ogni caricamento pagina (context processor) e a ogni polling; `(related_request_type, related_request_id)` fa lo stesso per `dismiss_notifications_for_request`.

### Funzioni chiave

| Funzione | File | Cosa fa |
|---|---|---|
| `create_notification(user, type, title, message, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/notification_service.py` | Crea la riga `Notification` e fa il commit. Se `related_order_id` + `type` è uno stato-ordine, dismette prima le notifiche di stato precedenti dello stesso ordine. Livello più basso, non gestisce la localizzazione - non chiamarla direttamente |
| `dismiss_notifications_for_request(request_type, request_id)` | `app/notification_service.py` | Dismette tutte le notifiche attive (di qualunque destinatario) collegate a una richiesta - va chiamata subito prima di creare la notifica di esito |
| `build_grouped_notifications(user, limit=10)` | `app/notification_service.py` | Raggruppa in una riga sintetica le notifiche di stato ordine quando ce ne sono 2+ dello stesso tipo; usata sia dal context processor sia dal polling |
| `_notify_web(user, notif_type, title_fn, message_fn, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Valuta `title_fn`/`message_fn` dentro `force_locale` del destinatario, poi chiama `create_notification` |
| `_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Itera lo staff filtrando per permesso, richiama `_notify_web` per ciascuno |
| `inject_notifications()` | `app/__init__.py` | Context processor: rende disponibili `active_notifications_count`/`recent_notifications` (già raggruppate) in ogni template |
