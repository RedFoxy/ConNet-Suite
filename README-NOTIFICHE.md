# Notifiche in-app: documentazione tecnica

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

Ogni pagina del portale, lato utente e lato admin, mostra un'icona a campanella nella barra di navigazione, in desktop e in mobile. Il markup è lo stesso nelle due viste (`app/templates/_notifications_bell.html`, incluso da `base.html` e da `base_admin.html`). Al click si apre un menu a tendina con le notifiche più recenti dell'utente collegato.

Cosa vede l'utente:
- Un pallino rosso sopra la campanella indica quante notifiche non sono ancora chiuse ("dismissed"); sparisce quando il conteggio arriva a 0.
- Il menu a tendina mostra le ultime 10 notifiche attive con titolo, breve messaggio e tempo trascorso (es. "3 minuti fa").
- Raggruppamento automatico: con 2 o più notifiche attive dello stesso stato ordine (`order_created`/`order_paid`/`order_cancelled`) il dropdown le mostra in un'unica riga con contatore (es. "3 ordini pagati") e un link all'elenco ordini filtrato per quello stato. Le notifiche di altri tipi, o uniche nel loro tipo, restano individuali. Chiudere una riga di gruppo chiude tutte le notifiche di quel tipo.
- Il click su una notifica individuale porta alla pagina relativa (il dettaglio di un ordine, la propria scheda associativa) e marca la notifica come letta.
- Ogni riga ha una X per chiuderla senza aprirla; il link "Cancella tutte" in cima al menu le chiude tutte insieme.
- Aprire la campanella marca tutto come letto. Molti utenti aprivano il pannello, leggevano e non chiudevano mai le notifiche, che restavano attive per sempre. Ora l'apertura del menu (evento Bootstrap `shown.bs.dropdown`) chiama lo stesso `POST /notifications/dismiss-all` del link "Cancella tutte". La lista già visibile resta sullo schermo per la lettura e sparisce alla prossima apertura o al prossimo poll.
- Auto-dismiss: alcune notifiche spariscono da sole quando un evento successivo le rende obsolete. La notifica "ordine in attesa di pagamento" sparisce quando arriva "pagamento confermato" per lo stesso ordine; una richiesta di trasferimento/cancellazione/cambio camera, sia quella del richiedente sia quella allo staff, sparisce quando arriva l'esito. Dettagli in [Architettura lato server](#architettura-lato-server).
- Se arriva una notifica nuova durante la navigazione (rilevata da un controllo periodico, vedi sotto), per 5 secondi compare vicino alla campanella un piccolo avviso giallo ("Ci sono nuove notifiche da leggere") e il pallino rosso si aggiorna senza ricaricare la pagina.

Non serve configurazione: ogni utente vede ciò che lo riguarda. Un cliente vede i propri ordini, la tessera e le camere; lo staff vede gli eventi legati al proprio ruolo (es. le richieste di rimborso arrivano a chi ha il permesso finanza). Non esiste una pagina di storico: il menu mostra solo le notifiche non ancora chiuse. Una notifica chiusa, aperta o superata da un evento successivo (auto-dismiss) sparisce dalla campanella per sempre, ma resta nel database per log e debug.

---

## Meccanica client-side (campanella, popup, polling)

Il markup della campanella è in `app/templates/_notifications_bell.html` (incluso da `base.html` e `base_admin.html`). La logica JS è tutta in `app/static/js/base/notifications.js` (dal Task 12 del lotto 6), che `base.html` carica solo per gli utenti loggati. URL e testi arrivano dal JSON `wo-base-data` di `base.html` (`notifications`).

| Comportamento | Come funziona |
|---|---|
| Badge conteggio | Renderizzato al caricamento pagina da un context processor (`inject_notifications`, `app/__init__.py`), poi aggiornato via polling |
| Raggruppamento | Sia il context processor sia la route di polling richiamano `build_grouped_notifications()` (`app/notification_service.py`), che collassa le notifiche di stato ordine (2+ dello stesso tipo) in una riga sintetica con `is_group=True`, `id` sintetico (`group-<type>`) e link all'elenco ordini filtrato |
| Popup "nuove notifiche" | Al caricamento pagina, confronta l'id numerico dell'ultima notifica (`latest_numeric_id`, sempre il MAX id reale anche quando la più recente in lista è un gruppo) con quello salvato in `localStorage` (chiave `connet_last_notification_toasted_id`) - se è più recente, mostra il popup giallo per 5 secondi. Così il popup appare una sola volta per notifica, anche navigando tra più pagine |
| Polling | Ogni **60 secondi** (`POLL_INTERVAL_MS`, prima 20), se la scheda del browser è visibile (`document.visibilityState === 'visible'`), più un controllo immediato quando la scheda torna visibile (`visibilitychange`), interroga `GET /notifications/poll?since=<ultimo watermark noto>` e aggiorna badge + lista + eventuale popup senza ricaricare la pagina. Il server calcola sempre `active_count`/`latest_numeric_id` (badge sempre aggiornato) ma salta il raggruppamento e la serializzazione della lista se il watermark non è avanzato rispetto a `since` - questo mantiene economico un intervallo breve |
| Apertura campanella | Evento `shown.bs.dropdown` sul toggle → `POST /notifications/dismiss-all` in automatico (vedi sopra), senza rimuovere le righe già visibili dal DOM |
| Chiusura singola | Click sulla X di una riga individuale → `POST /notifications/<id>/dismiss` via `fetch`, rimuove la riga dal DOM e aggiorna il badge |
| Chiusura di un gruppo | Click sulla X di una riga di gruppo → `POST /notifications/dismiss-type/<notif_type>`, chiude tutte le notifiche attive di quel tipo per l'utente e rimuove la riga dal DOM |
| Chiudi tutte | Click su "Cancella tutte" → `POST /notifications/dismiss-all`, svuota la lista |
| Apertura | Click sul titolo/messaggio (notifica individuale) → naviga a `GET /notifications/<id>/open`, che marca la notifica come letta e reindirizza a `notification.url` (o alla home se non impostato) |

Tutte le route sopra sono in `app/blueprints/notifications.py`, dietro `@login_required`, con un controllo esplicito che chi chiama sia il proprietario della notifica (`notification.user_id != current_user.id` → 404). La route `poll` è anche rate-limitata (`@limiter.limit("20 per minute")`).

---

## Architettura lato server

### Le funzioni di ingresso

Ogni nuova notifica del progetto passa da una di queste due funzioni, mai direttamente da `create_notification()`:

```python
notify_user(user, notif_type, title_fn, message_fn, *, email_fn=None, telegram_text_fn=None,
            telegram=True, force=False, force_email=False, force_telegram=False, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/notification_service.py`. È il punto d'ingresso per qualunque notifica a un singolo utente: 54 punti di chiamata tra `email_service.py`, `cron.py` e i blueprint utente/admin. Gestisce i 3 canali insieme (la notifica web viene sempre creata; email e Telegram sono opzionali e si attivano passando `email_fn`/`telegram_text_fn`) e rispetta le preferenze utente `UserProfile.preferences_email_notifications`/`preferences_telegram_notifications`, salvo `force=True`. `title_fn`/`message_fn` sono funzioni senza argomenti (tipicamente `lambda: _("...")`) valutate **dentro** `recipient_locale(_user_locale(user))`, compresi i nomi tradotti dei modelli (vedi README.md "Lingua dell'interfaccia: profilo vs URL"): il testo è nella lingua preferita del destinatario, mai in quella di chi ha causato l'evento. `url` è sempre un path relativo con prefisso di lingua (es. `/it/ordini/dettagli/abc123`), mai `url_for(...)`, così resta valido anche fuori da una richiesta HTTP, come nel cron. Si scrive sempre nella forma `/it/...`: `_notify_web` lo converte nella lingua del destinatario con `app.utils.routing.localize_path` (tabella `_IT_TO_EN_PATHS`; una nuova pagina linkabile da notifiche o email va aggiunta lì). Vale lo stesso per i link assoluti nelle email (`{{ localize_path(base_url ~ '/it/...', active_locale) }}`): un link `/it/...` aperto da un utente con preferenza inglese imposta `session['language']='it'` e mostra l'interfaccia in italiano per tutta la sessione. `related_order_id`/`related_request_type`/`related_request_id` sono opzionali e servono all'auto-dismiss (vedi sotto).

**Broadcast admin e flag di preferenza** (`app/blueprints/admin/communications.py::_filter_by_preferences`). Le tre pagine `/admin/communications/{notify,email,telegram}` escludono dai destinatari chi ha disattivato i flag di `/it/utenti/preferenze`, salvo forzatura esplicita per singolo flag (checkbox `force_marketing`/`force_email`/`force_telegram`, valide solo per quell'invio):

| Pagina | Flag controllati | Forzature |
|---|---|---|
| `notify` | `receive_marketing` (esclude l'utente), `preferences_email_notifications`, `preferences_telegram_notifications` (per canale, via `force_email`/`force_telegram` di `notify_user`; la notifica web resta sempre creata) | tutte e 3 |
| `email` | `receive_marketing`, `preferences_email_notifications` | marketing, email |
| `telegram` | `preferences_telegram_notifications` | telegram |

I 3 flag partono attivi per ogni nuovo profilo (`receive_marketing` ha `default=True` dal 01/10/2026; la migrazione `b7e41c0d92aa` li ha attivati su tutti i profili esistenti, esclusi gli anonimizzati GDPR). Nel filtro il marketing resta trattato come opt-in (escluso chi non ha un `True` esplicito, NULL incluso); email/Telegram sono opt-out (escluso solo un `False` esplicito). Il messaggio di conferma riporta quanti utenti sono stati esclusi. Nuovo filtro destinatari `not_approved` (solo pagina `notify`/`email`/`telegram`): iscritti il cui profilo corrente non è `approved` (bozza, in attesa, rifiutato, senza profilo).

```python
_notify_web(user, notif_type, title_fn, message_fn, url=None,
            related_order_id=None, related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Helper interno di basso livello: crea solo la notifica web per un singolo utente. È riservato a `notify_user()` e `_notify_staff()` e il codice applicativo non lo chiama: nel progetto non c'è nessuna chiamata diretta a `_notify_web`.

```python
_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None,
              related_request_type=None, related_request_id=None)
```
`app/email_service.py`. Crea la notifica per ogni membro dello staff che ha il permesso indicato (chi ha `admin.all` è sempre incluso). Itera tutti gli utenti, filtra con `has_permission(permission_slug)` e chiama `_notify_web` per ciascuno, quindi ogni destinatario riceve il testo nella propria lingua. Serve per eventi che riguardano lo staff nel suo insieme (nuovo incasso, richieste in coda, allarmi di sicurezza) e non un singolo cliente. È la funzione da chiamare dal codice applicativo per un broadcast staff.

### Auto-dismiss: notifiche superate da un evento successivo

Due meccanismi indipendenti, entrambi in `app/notification_service.py`, tolgono dalla campanella le notifiche non più valide senza intervento dell'utente:

- Stato ordine (`create_notification`): se `related_order_id` è valorizzato e `type` è uno dei tre stati-ordine (`ORDER_STATUS_NOTIF_TYPES = ('order_created', 'order_paid', 'order_cancelled')`), prima di creare la nuova riga vengono dismesse tutte le notifiche ancora attive dello stesso utente, stesso ordine, con `type` in quel gruppo di 3. Una sola regola copre sia il caso "il pagamento supera l'attesa" sia "l'annullamento supera qualunque stato precedente".
- Richieste generiche (`dismiss_notifications_for_request(request_type, request_id)`): vale per qualunque richiesta soggetta a decisione (cambio data/tipo camera, trasferimento, cancellazione, invito camera, rimborso e così via). Il codice applicativo la chiama subito prima di creare la notifica di esito, nel punto in cui la richiesta cambia stato. Dismette tutte le notifiche attive collegate a quella `related_request_type`/`related_request_id`, di qualunque destinatario, cliente o staff.

### Raggruppamento: `build_grouped_notifications(user, limit=10)`

Anche questa in `app/notification_service.py`. Recupera tutte le notifiche attive dell'utente e separa quelle di tipo `order_created`/`order_paid`/`order_cancelled` (`GROUP_STATUS_LABELS`) dal resto: se per uno di questi tipi ci sono 2+ righe le collassa in un dict sintetico (`is_group=True`, contatore, link all'elenco ordini filtrato per stato), mentre il resto passa individualmente. La usano sia il context processor `inject_notifications` sia la route `poll`, così non esistono due implementazioni che possono divergere.

### Il modello dati

`Notification` (`app/models/system.py`) ha `user_id`, `type`, `title`, `message`, `url`, `created_at`, `dismissed_at`, più due collegamenti opzionali usati solo per l'auto-dismiss. Non sono vere relazioni di dominio: la notifica resta generica e mostrabile senza doverle risolvere.
- `related_order_id` (FK verso `orders.id`, nullable), popolato solo per `order_created`/`order_paid`/`order_cancelled`.
- `related_request_type`/`related_request_id` (stringa + intero, nullable): collegamento polimorfico non-FK, lo stesso pattern usato altrove nello schema (es. `credit_ledger_entries.related_request_type`/`related_request_id`), perché la tabella referenziata cambia in base al tipo (cambio data/tipo camera, trasferimento, cancellazione, invito camera, rimborso, tesseramento...).

Per UI e routing un evento si distingue dall'altro tramite il campo `type` (es. `order_paid`, `staff_order_cancelled`), che non viene mai mostrato all'utente.

---

## Elenco completo eventi per area

Il sistema copre 8 aree: Ordini/Pagamenti, Tessere, Camere, Modifiche Ordine (cambio tier biglietto/riduzione gadget-opzioni), Cessione Biglietto, Comunicazioni ed Export, Admin/staff, Cron. L'area Camere, con il meccanismo di auto-dismiss, collega alle notifiche in-app tutti i flussi camere che inviano email/Telegram. In generale ogni punto del progetto che invia email/Telegram ha anche la notifica in-app, che si aggiunge ai canali esistenti senza sostituirli.

**Conferma pagamento via Telegram.** In `email_service.py` la `notify_user('order_paid', ...)` passa `telegram=False`, perché il messaggio Telegram equivalente è inviato in `portal_checkout.py` (`_finalize_successful_payment`) tramite `notify_user_telegram()`, che rispetta `UserProfile.preferences_telegram_notifications` (corretto il 21/09/2026). Le finalizzazioni lato admin (`admin/finance.py`, `admin/orders.py`) non inviano un Telegram diretto all'utente.

**Email di acquisto raggruppate (v1.120.0).** Le email di acquisto sono passate da una per ricevuta/biglietto/camera a due, entrambe sulla coda `high`, in `app/email_service.py`.

| Scenario | Prima | Ora |
|---|---|---|
| Creazione, approvazione richiesta | email "in approvazione" | invariata, subito (`send_receipt_email_job`) |
| Creazione, Bonifico | un riepilogo per ordine | un solo riepilogo con IBAN per tutto l'albero ordini, subito (`send_order_summary_email_job`) |
| Creazione, Stripe/PayPal | riepilogo immediato | riepilogo in `enqueue_in` dopo `ORDER_SUMMARY_DELAY_MINUTES` = 30 minuti, inviato solo se la radice è ancora `pending_payment` |
| Creazione, gratuito o coperto dal credito | riepilogo | nessun riepilogo |
| Credito cambiato durante il pagamento | - | notifica + riepilogo differito per carta/PayPal; nulla per Bonifico |
| Pagamento | ricevute, biglietti e camera in email separate | una sola email `send_payment_confirmation_email_job(order_ids, room_order_ids)` con tutti i PDF delle ricevute, i PDF dei biglietti, i dati camera e l'`.ics`, totale pagato (credito escluso, camere incluse) e metodo di pagamento |
| Pagamento camera isolato | riepilogo camera | invariato |
| Cassa POS | una email per ricevuta | una email per chiamata a `finalize_pos_sale` |
- L'email unica contiene in fondo il link a "I tuoi biglietti" (`/tickets/`, solo se il pagamento riguarda un evento: gestione di biglietto, camera e ogni aspetto dell'evento) e alla Cronologia acquisti (ricevute di tutti gli acquisti, sempre scaricabili) (v1.122.0).

- La notifica in-app `order_created` resta sempre immediata, a prescindere dal ritardo dell'email. Una per ordine radice: la camera del checkout standard entra nel riepilogo senza una propria notifica; nel ramo tessera restano due notifiche (tessera ed evento).
- Se alla conferma manca un pezzo (ricevuta, biglietto, camera): `send_staff_alert` e nota in "Cronologia acquisti". Camera non assegnata perché l'utente ne ha già una attiva: nessuna nota (non c'è nulla da scaricare) e un solo alert, quello di `finalize_room_stay_order`.
- Deduplica: chiave Redis `mail:payment:<ids>` scritta dopo che l'email è stata accodata a `send_email_job`, che gestisce i retry SMTP (3 tentativi + alert staff); il riepilogo ha la propria chiave per albero.
- Retry: `send_payment_confirmation_email_job` e `send_order_summary_email_job` hanno 3 retry (10/30/60 s) e, al fallimento definitivo, l'alert staff `_alert_purchase_email_job_failure` con gli UID degli ordini. Le notifiche `order_paid` dopo l'invio sono ognuna in un proprio try. Un accodamento fallito (checkout, conguaglio di livello, cassa) manda `send_staff_alert`.
- `send_receipt_email` (via `send_receipt_email_job`) è solo l'avviso "richiesta in approvazione".
- Invariati: email di cambio livello eseguito, solleciti e annullamenti del cron.

**Una comunicazione per evento (audit 04/10/2026, v1.69.1-1.69.2).**

- Avviso "richiesta in approvazione" (dalla v1.120.0 conferma di pagamento e riepilogo hanno i propri marcatori, vedi sopra): uno per ordine e stato (`_first_automatic_send`, chiave Redis `mail:receipt:{ordine}:{stato}`).
- Azioni sulle camere (invito, richiesta di adesione, decisione, uscita, rimozione, proposta e rifiuto di trasferimento): un solo Telegram, quello di `notify_user` nelle funzioni `send_room_*_email`. Il comando di risposta (`/accetta_invito_<id>`, `/accetta_<n. tessera>`, `/accetta_trasferimento_<id>`) è nel testo di quel messaggio; `room_occupancy_service` non manda più un secondo DM con `notify_user_telegram`.
- Promozione dalla lista d'attesa: avviso unico (in-app + email con "Paga Ora" + Telegram) da `notify_waiting_list_promoted`, chiamata da `cancel_order_cascade`; il cron Task 5 non invia più una propria email.
- Solleciti di pagamento (cron Task 4): un ordine figlio con il padre ancora in attesa di pagamento non riceve un sollecito proprio, è già elencato in quello del padre.
- Allarmi staff "verifica pagamento fallita" dalla pagina di ritorno Stripe/PayPal: uno per sessione/token (`_first_return_alert`, Redis 7 giorni); i webhook deduplicano già con `record_gateway_event`.
- Conferma con credito in `choose_payment_method`: lock di riga sull'ordine fino alla finalizzazione, un doppio click non genera due ricevute/email.

**Eccezione deliberata: anonimizzazione GDPR.** L'anonimizzazione account (`app/services_gdpr.py`, vedi `README-GDPR.md`) non crea nessun `notif_type` in-app: avvisa solo con un DM Telegram agli utenti `admin.all` (`notify_admins_telegram_alert`, non il canale Staff generico) e cancella tutte le `Notification` esistenti dell'utente anonimizzato, così nel suo pannello non resta traccia dopo la cancellazione dei dati. Tra i flussi con email/Telegram è l'unico che volutamente non ha un corrispettivo in-app.

### Ordini e pagamenti (destinatario: il cliente)

| `notif_type` | Evento |
|---|---|
| `order_created` | Ordine creato (in attesa di approvazione o pagamento) |
| `order_paid` | Pagamento confermato |
| `order_cancelled` | Ordine annullato (sia su richiesta, sia per timeout automatico) |
| `membership_approved` | Iscrizione all'evento approvata dallo staff |
| `payment_reminder` | Sollecito pagamento in sospeso |
| `membership_approved_waitlist` | Iscrizione approvata a evento pieno: l'ordine passa in lista d'attesa (solo in-app) |
| `waiting_list_promoted` | Si è liberato un posto, promosso dalla lista d'attesa |
| `refund_rejected` | Richiesta di rimborso rifiutata |
| `refund_processed` | Rimborso eseguito con successo (collegato con `related_request_type='order_refund'` quando l'ordine è noto); dalla v1.127.4 il testo riporta codice transazione, data e ora e nota dell'operatore troncata a 200 caratteri |

### Tessere e soci (destinatario: il socio)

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
| `room_paid_to_hotel_requests_closed` | Camera pagata alla struttura: le richieste aperte della camera sono state chiuse (al proprietario, v1.146.0) |
| `room_paid_to_hotel_transfer_closed` | Camera pagata alla struttura: il passaggio di proprietà proposto è stato chiuso (al destinatario, v1.146.0) |

Le richieste soggette a decisione (invito, trasferimento, cancellazione, cambio data/tipo) usano `related_request_type`/`related_request_id` per l'auto-dismiss: la notifica "in attesa", sia quella del richiedente sia l'omologa allo staff nella tabella sotto, sparisce da sola non appena arriva l'esito.

### Modifiche ordine: cambio tier biglietto / riduzione gadget-opzioni (destinatario: il cliente)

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

### Modifiche ordine (destinatario: lo staff)

| `notif_type` | Permesso | Evento |
|---|---|---|
| `staff_ticket_tier_change_request` | `event.manage` | Richiesta cambio tier biglietto in coda |
| `staff_addon_reduction_request` | `event.manage` | Richiesta riduzione gadget/opzione in coda |

### Cessione biglietto (destinatario: mittente/destinatario del trasferimento)

Gestita da `app/ticket_transfer_service.py`, con la coda in `/admin/queue/ticket-transfers`. Macchina a stati completa, prerequisiti e gestione ricevuta in `README-CESSIONE-BIGLIETTO.md`.

| `notif_type` | Evento |
|---|---|
| `ticket_transfer_offer` | Proposta di cessione ricevuta (al destinatario B) |
| `ticket_transfer_rejected` | Proposta non accettata - rifiuto di B, rifiuto dello staff, o scadenza dopo `TICKET_TRANSFER_CONFIRMATION_DAYS` giorni senza risposta (al richiedente A) |
| `ticket_transfer_withdrawn` | A ritira una cessione che B aveva già accettato, in coda staff (a B) |
| `ticket_transfer_completed` | Cessione eseguita: inviata sia al vecchio che al nuovo intestatario dell'ordine |

### Cessione biglietto (destinatario: lo staff)

| `notif_type` | Permesso | Evento |
|---|---|---|
| `staff_ticket_transfer_request` | `event.approve_ticket_transfer` | Richiesta di cessione in coda per approvazione staff (`ticket_transfer_requires_approval` attivo per l'evento) |

### Comunicazioni ed export (destinatario: singolo utente)

| `notif_type` | Evento |
|---|---|
| `admin_broadcast` | Messaggio broadcast personalizzato inviato dallo staff a un singolo utente (Admin > Comunicazioni) |
| `bulk_export_ready` | Export bulk richiesto dallo staff (es. ZIP badge, export RUNTS, coda RQ) è pronto per il download - solo a chi lo ha richiesto (`requested_by_user_id`) |

### Admin/staff (destinatario: broadcast a chi ha il permesso indicato, via `_notify_staff`)

| `notif_type` | Evento | Permesso |
|---|---|---|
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
| `waiting_list_promoted` | Promozione dalla lista d'attesa quando un altro ordine viene annullato (timeout o annullamento), inviata da `cancel_order_cascade` | Cliente |
| `room_reminder_missing` | Promemoria: non hai ancora prenotato una camera per l'evento | Cliente |
| `room_reminder_free_slots` | Promemoria: la tua camera ha ancora posti liberi da riempire | Proprietario camera |
| `badge_empty_reminder` | Promemoria: il badge personale per l'evento è ancora vuoto e verrà stampato così (24 ore dopo il pagamento e 30 giorni prima dell'evento, Task 14) | Cliente |
| `staff_rooms_sent_to_location` | Struttura camere inviata con successo alla location | Staff (`event.rooms.manage`) |
| `low_stock_warning` | Uno o più articoli in carrello/ordine `pending_payment` stanno per esaurirsi (Task 3b, protezione disponibilità in tempo reale) | Cliente |
| `sold_out_warning` | Uno o più articoli in carrello/ordine sono esauriti mentre il pagamento era in sospeso (Task 3b) | Cliente |

Fuori scope in tutte le aree: gli alert tecnici e di crash restano solo su Telegram e nei log file, come l'errorhandler 500 globale e i riepiloghi dei broadcast email/Telegram completati.

---

## Come aggiungere un nuovo evento

1. Individua il punto nel codice dove viene già inviata un'email o un messaggio Telegram per l'evento che vuoi coprire.
2. Subito dopo quella chiamata, senza sostituirla, aggiungi una delle due:
   - `notify_user(user, 'nome_evento', lambda: _("Titolo breve"), lambda: _("Messaggio breve per il dropdown."), email_fn=..., telegram_text_fn=..., url="/it/path/relativo")` per un singolo destinatario. Non chiamare `_notify_web` direttamente: è solo l'helper interno usato da `notify_user`/`_notify_staff`.
   - `_notify_staff('permesso.slug', 'nome_evento', ...)` per un broadcast staff.

   Se l'evento riguarda un ordine e deve superare automaticamente uno stato precedente dello stesso ordine, passa `related_order_id=order.id` e usa uno dei tre `notif_type` già presenti in `ORDER_STATUS_NOTIF_TYPES` (`order_created`/`order_paid`/`order_cancelled`); non estendere quella tupla per nuovi tipi senza una vera necessità. Se invece l'evento è l'esito di una richiesta soggetta a decisione (un nuovo tipo di richiesta gestito con approvazione/rifiuto), passa `related_request_type='tuo_tipo'` e `related_request_id=richiesta.id` sia sulla notifica "in attesa" sia su quella di esito, e richiama `dismiss_notifications_for_request('tuo_tipo', richiesta.id)` subito prima di creare la notifica di esito.
3. Il testo è una riga breve pensata per il dropdown, più corta e meno formale del testo della mail, e passa sempre da `_()` per la traduzione.
4. Esegui il ciclo traduzioni standard del progetto: `pybabel extract` → `update` → traduci in EN → rimuovi `fuzzy` → `compile`.
5. Un nuovo `type` non richiede migrazioni di schema: il modello `Notification` è già generico. Una migrazione serve solo se introduci un nuovo meccanismo di collegamento oltre a `related_order_id`/`related_request_type`/`related_request_id`.

---

## Modelli del database coinvolti

```
Notification
├── user_id → User                - destinatario (sempre un singolo utente, mai una FK a un gruppo)
├── type                          - stringa libera, es. 'order_paid', 'staff_order_cancelled' (mai mostrata all'utente)
├── title                         - titolo breve, già tradotto nella lingua del destinatario
├── message                       - messaggio breve, già tradotto
├── url                           - path relativo dove portare l'utente al click (nullable)
├── related_order_id → Order      - nullable, popolato solo per order_created/order_paid/order_cancelled; abilita l'auto-dismiss di stato ordine
├── related_request_type          - stringa libera, nullable; collegamento polimorfico (non FK) a qualunque richiesta soggetta a decisione
├── related_request_id            - intero, nullable; id della richiesta nella tabella indicata da related_request_type
├── created_at
└── dismissed_at                  - NULL finché non chiusa/aperta/auto-superata; una volta valorizzata, sparisce dalla campanella
```

Indici: `(user_id, dismissed_at)` rende economica la query "notifiche attive dell'utente corrente", eseguita a ogni caricamento pagina (context processor) e a ogni polling; `(related_request_type, related_request_id)` fa lo stesso per `dismiss_notifications_for_request`.

### Funzioni chiave

| Funzione | File | Cosa fa |
|---|---|---|
| `create_notification(user, type, title, message, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/notification_service.py` | Crea la riga `Notification` e fa il commit. Se `related_order_id` + `type` è uno stato-ordine, dismette prima le notifiche di stato precedenti dello stesso ordine. Livello più basso, non gestisce la localizzazione - non chiamarla direttamente |
| `dismiss_notifications_for_request(request_type, request_id)` | `app/notification_service.py` | Dismette tutte le notifiche attive (di qualunque destinatario) collegate a una richiesta - va chiamata subito prima di creare la notifica di esito |
| `build_grouped_notifications(user, limit=10)` | `app/notification_service.py` | Raggruppa in una riga sintetica le notifiche di stato ordine quando ce ne sono 2+ dello stesso tipo; usata sia dal context processor sia dal polling |
| `_notify_web(user, notif_type, title_fn, message_fn, url=None, related_order_id=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Valuta `title_fn`/`message_fn` dentro `recipient_locale` del destinatario, poi chiama `create_notification` |
| `_notify_staff(permission_slug, notif_type, title_fn, message_fn, url=None, related_request_type=None, related_request_id=None)` | `app/email_service.py` | Itera lo staff filtrando per permesso, richiama `_notify_web` per ciascuno |
| `inject_notifications()` | `app/__init__.py` | Context processor: rende disponibili `active_notifications_count`/`recent_notifications` (già raggruppate) in ogni template |


## Link utili nelle email

Dalla v1.123.0 le email all'utente terminano con uno o più link alle pagine del portale pertinenti, ciascuno con una didascalia di una frase su cosa ci si fa.

- Macro `useful_link(url, label, caption, primary=False)` in `app/templates/email/_useful_links.html` (`{% from 'email/_useful_links.html' import useful_link %}`): blocco centrato, didascalia sopra e pulsante sotto. `primary=True`: pulsante verde `#198754` in un riquadro grigio chiaro; altrimenti pulsante grigio `#6c757d`. Più link = più blocchi, il principale per primo.
- URL: helper in `app/utils/email_links.py`, registrati come globali Jinja in `create_app`:
  - `email_url(endpoint, lang=None, **values)`: `BASE_URL` + percorso di `url_for`. Lingua: quella passata, altrimenti `flask_babel.get_locale()` (dentro `recipient_locale` è la lingua del destinatario), altrimenti `it`. Per le pagine bilingui usa l'endpoint `<endpoint>_<lc>` (convenzione di `register_localized_route`); gli endpoint non localizzati (es. `portal_tickets.tickets_list`, `/tickets/`) restano invariati. Funziona anche senza richiesta attiva (contesto fittizio solo per `url_for`).
  - `email_order_url(order)`: dettaglio ordine (`portal_orders.order_detail`, codice minuscolo).
  - `email_event_url(event, endpoint)`: pagine evento con slug nella lingua del destinatario (es. `user_rooms.event_rooms_page`).
- Pagamento da completare nelle email `room_occupant_change.html` e `order_modification_change.html`: variabile `pay_path` (percorso `/orders/pay/...` o `/orders/choose-method/...`), sempre primo link; sostituisce il vecchio `link_path`. `room_occupant_change.html` prende l'evento da `room.event` o, con `room=None` (camera assegnata dallo staff), da `event`.

| Email (template) | Link (il primo è il principale) |
|---|---|
| `payment_confirmation` | I tuoi biglietti (se il pagamento riguarda un evento), Cronologia acquisti |
| `refund_processed` | Credito residuo, Dettaglio ordine (se c'è un ordine) |
| `refund_rejected` | Dettaglio ordine, I tuoi biglietti (ordine di un evento) |
| `order_cancelled_user` | Dettaglio ordine, Credito residuo (se `credit_involved`), Cronologia acquisti |
| `room_invitation_notification`, `room_invitation_decided`, `room_transfer_request`, `room_reminder_free_slots`, `room_stay_summary` | Gestisci la tua camera, I tuoi biglietti |
| `room_reminder_missing` | Prenota la tua camera, I tuoi biglietti |
| `badge_empty_reminder` | Compila il tuo badge (pagina Badge dell'ordine), I tuoi biglietti |
| `room_occupant_change` | Completa il pagamento (se `pay_path`), Gestisci la tua camera, Credito residuo (se `credit_involved`), I tuoi biglietti |
| `room_booking_engine` | prenotazione esterna invariata, I tuoi biglietti |
| `ticket_transfer_request` | Rispondi alla proposta (`/tickets/transfers/received`), I tuoi biglietti |
| `ticket_transfer_decided` | I tuoi biglietti, Dettaglio ordine |
| `ticket_transfer_executed` | chi riceve: I tuoi biglietti; chi cede: Cronologia acquisti |
| `order_modification_change` | Completa il pagamento (se `pay_path`), I tuoi biglietti, Credito residuo (se `credit_involved`), Cronologia acquisti |
| `order_summary` | Completa il pagamento (se `pay_url`), Dettaglio ordine, Cronologia acquisti |
| `order_pending_approval` | Dettaglio ordine, Cronologia acquisti |
| `payment_reminder` | Dati bancari (Bonifico) o Completa l'ordine, Cronologia acquisti |
| `membership_approved` | Paga ora (se c'è la quota da pagare), Scheda associativa, Preferenze |
| `membership_received`, `membership_rejected`, `membership_unlocked`, `membership_profile_status_changed` | Scheda associativa |
| `two_factor_security_notice` | Sicurezza |

Senza link aggiunti, per scelta: email di accesso/sicurezza (`reset_password`, `reset_2fa`, `verify_email`, `totp_code`, `admin_user_created`, `bot_user_created`, `reactivate`: un'unica azione da non distrarre); `onboarding_reminder`, `telegram_invite`, `abandoned_cart` (hanno già il link pertinente; il carrello non ha ancora un ordine); conferme candidatura volontari/dealer/panel (nessuna pagina utente della propria candidatura, anche senza account); email allo staff e alla struttura ricettiva (`admin_*`, `*_notification`, `order_cancelled_admin`, `order_cancellation_revoked`, `room_staff_queue_alert`, `room_location_rectification`, `room_stay_location_summary`, `room_booking_request`, `admin_broadcast`).

Test: `test/test_email_useful_links.py`.

## Footer delle email e consensi

Il footer di `app/templates/email/email_template.html` (base di tutte le email) riporta il link alla pagina preferenze dell'utente (`/it/utenti/preferenze` o `/en/user/preferences` in base a `active_locale`, con prefisso `base_url`), indicando che da lì si gestiscono i consensi alle comunicazioni email e ci si disiscrive.

## Disiscrizione dai broadcast (List-Unsubscribe)

I broadcast admin (`/admin/communications/email` e la parte email di `/notify`) partono con le intestazioni `List-Unsubscribe: <https://…/unsubscribe/<token>>` e `List-Unsubscribe-Post: List-Unsubscribe=One-Click` (RFC 2369 / 8058, richieste da Gmail e Yahoo ai mittenti bulk; abilitano il pulsante "Annulla iscrizione" del client). Le email transazionali (ricevute, reset password, ecc.) non le hanno.

- `app/services/unsubscribe_service.py`: token firmato (`URLSafeSerializer`, `SECRET_KEY`, salt dedicato) con il solo id utente, **senza scadenza** (deve funzionare su email vecchie).
- `app/blueprints/unsubscribe.py`, `/unsubscribe/<token>` (pubblico, `csrf.exempt`, limite 120/min): `GET` mostra una pagina di conferma **senza modificare nulla** (i link nelle email vengono aperti dagli scanner antispam); `POST` imposta `UserProfile.receive_marketing = False` (sia il pulsante della pagina sia il one-click del client). La pagina è nella lingua del profilo del destinatario. Token non valido: 404.
- Azione: stesso flag "Ricevi comunicazioni su nuovi eventi" che esclude l'utente da `email` e `notify`; si riattiva da `/it/utenti/preferenze`.
- Il footer delle email di broadcast linka direttamente alla pagina di disiscrizione (`unsubscribe_url` nel template `email_template.html`); nelle altre email resta il link alle preferenze.
- Trasporto: `send_email(..., headers={...})` → `send_email_job` → `msg.extra_headers` (SMTP) / header MIME (Gmail API).
