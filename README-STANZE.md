# Gestione Camere - Documentazione Tecnica

*[Read in English](README-ROOMS_EN.md)*

Documenta sia la prenotazione camera nel carrello (sezioni 1-8) sia l'auto-gestione self-service post-acquisto (sezioni 9-18: occupanti multipli, inviti, trasferimento, cancellazione, modifica date/tipologia, blocchi staff).

## Indice

1. [Modalità di gestione disponibili](#modalità-di-gestione-disponibili)
2. [Gestione Interna (carrello)](#1-gestione-interna-carrello)
3. [Gestione Esterna - Email alla struttura](#2-gestione-esterna---email-alla-struttura)
4. [Gestione Esterna - Link motore di prenotazione](#3-gestione-esterna---link-motore-di-prenotazione)
5. [Disabilitata](#4-disabilitata)
6. [Waiting list](#waiting-list)
7. [Configurazione admin](#configurazione-admin)
8. [Modelli del database coinvolti](#modelli-del-database-coinvolti)
9. [Auto-gestione camere self-service (post-acquisto)](#auto-gestione-camere-self-service-post-acquisto)
10. [Occupanti multipli e inviti](#occupanti-multipli-e-inviti)
11. [Trasferimento di proprietà](#trasferimento-di-proprietà)
12. [Cancellazione camera](#cancellazione-camera)
13. [Modifica date e cambio tipologia](#modifica-date-e-cambio-tipologia)
14. [Blocchi e interruttori (self_service_locked, *_enabled_for_users)](#blocchi-e-interruttori-self_service_locked-_enabled_for_users)
15. [Invio alla struttura e partita di giro (RoomPayment)](#invio-alla-struttura-e-partita-di-giro-roompayment)
16. [Interfaccia admin gestione camere](#interfaccia-admin-gestione-camere)
17. [Modelli del database - self-service](#modelli-del-database---self-service)
18. [Funzioni chiave in `room_occupancy_service.py`](#funzioni-chiave-in-room_occupancy_servicepy)

---

## Modalità di gestione disponibili

La modalità è configurata per evento nel campo `Event.booking_mode` e può assumere i seguenti valori:

| Valore DB | Nome UI | Inventario gestito | Email automatica | Lock stanza |
|---|---|---|---|---|
| `internal` | Gestione interna (carrello) | Sì, dal portale | No | Sì, 15 min durante il pagamento |
| `external_email` | Email alla struttura | Sì, conteggio statistico | Sì, alla struttura al pagamento | No |
| `external_link` | Link motore di prenotazione | Sì, conteggio statistico | Sì, link all'utente al pagamento | No |
| `disabled` / non impostato | Disabilitata | No | No | No |

La prenotazione stanze si attiva per un evento solo se `Event.room_booking = True` (checkbox separata) e `booking_mode` è diverso da `disabled`.

---

## 1. Gestione Interna (carrello)

### Cos'è
L'inventario delle stanze è gestito interamente dal portale: l'utente sceglie la stanza in checkout, il sistema verifica la disponibilità in tempo reale e la blocca temporaneamente durante il pagamento.

### Flusso completo

```
Utente → Checkout → Selezione stanza → Riepilogo carrello
       → Avvio pagamento → LOCK stanza (15 min) → Gateway (Stripe/PayPal/Bonifico)
       → Pagamento OK → Prenotazione confermata, lock rimosso
       → Pagamento KO / annullato → UNLOCK stanza, disponibilità ripristinata
```

### Step-by-step

**1. Visualizzazione stanze** (`GET /checkout/room/<cart_id>`)
- Mostra tutte le `EventRoomAvailability` per l'evento
- Disponibilità calcolata come: `quantity_total − quantity_booked`
- Camere con `available ≤ 0` appaiono come **Sold Out** (radio disabilitato)
- Se rimangono ≤ 5 posti mostra il badge "Ultimi N posti!"
- Date di check-in/out consentite: ±2 giorni rispetto all'inizio/fine evento

**2. Salvataggio nel carrello** (`POST /checkout/room/save`)
- I dati vengono salvati come `CartItem` con `item_type='room'`
- Prezzo calcolato: `prezzo_per_notte × numero_notti`
- La disponibilità **non viene ancora scalata** - nessun lock a questo punto
- L'utente può saltare la prenotazione (opzione "Non prenotare")

**3. Conferma ordine** (`process_payment`)
- Il `CartItem` viene convertito in `OrderRoom` + `OrderItem`
- L'ordine viene creato con status `pending_payment`
- Il carrello viene svuotato

**4. Avvio pagamento** (`GET /pay/<order_uid>`) ← qui scatta il lock
- Viene chiamata `try_lock_order_rooms(order)`:
  - Query con `SELECT ... FOR UPDATE` (lock atomico a DB, anti race-condition)
  - Se `available > 0`: incrementa `quantity_booked`, imposta `order.room_locked_until = ora + ROOM_LOCK_TIMEOUT`
  - Se esaurita nel frattempo: flash errore "Sold Out", pagamento non avviato
- Timeout di default: **15 minuti** (configurabile con `ROOM_LOCK_TIMEOUT` in `.env`)

**5a. Pagamento riuscito**
- `_finalize_successful_payment()` azzera `room_locked_until`
- `quantity_booked` rimane incrementato → la stanza è confermata come prenotata

**5b. Pagamento annullato / fallito**
- `unlock_order_rooms(order)` decrementa `quantity_booked` e azzera il lock
- La stanza torna disponibile per altri utenti

**5c. Timeout pagamento (cron)**
- Il cron (`task 5`) chiama `release_order_rooms(order)` che decrementa `quantity_booked`
- Se esiste un ordine in waiting list per lo stesso evento, viene promosso (vedi sezione Waiting List)

### Anti race-condition
La query `with_for_update()` in `try_lock_order_rooms` previene il doppio acquisto: se due utenti avviano il pagamento nello stesso istante per l'ultima stanza disponibile, il secondo trova `available = 0` perché il primo ha già incrementato `quantity_booked`.

---

## 2. Gestione Esterna - Email alla struttura

### Cos'è
Qui il portale si limita a un conteggio statistico delle stanze prenotate: la prenotazione vera e propria resta in mano alla struttura alberghiera. Alla conferma del pagamento parte automaticamente un'email alla struttura con i dati dell'utente e della prenotazione.

### Flusso completo

```
Utente → Checkout → Selezione stanza (informativa, no lock)
       → Pagamento OK → Email automatica alla struttura (+ utente in CC)
                      → quantity_booked incrementato (solo statistico)
       → Cancellazione ordine → quantity_booked decrementato
```

### Email inviata al pagamento

- **Funzione**: `send_location_booking_request(order, user)` in `app/email_service.py`
- **Destinatario**: `location.booking_email` oppure, se non configurato, `location.email`
- **CC**: indirizzo email dell'utente
- **Reply-To**: indirizzo email dell'utente (la struttura risponde direttamente all'utente)
- **Oggetto**: `[ConNet] Prenotazione stanza {Nome} {Cognome} - {order_uid}`
- **Contenuto**: dati ordine, dati utente/profilo, dettagli stanza (check-in, check-out, notti, ospiti)
- **Template**: `email/room_booking_request.html`

### Quando viene inviata
- Pagamento Stripe/PayPal: callback di successo in `portal_checkout.py`
- Pagamento Bonifico: quando l'admin approva il pagamento in `admin/finance.py`
- Conferma manuale admin: da `admin/orders.py`

### Differenza da "interna"
Rispetto alla modalità interna non c'è alcun lock durante il pagamento, e `quantity_booked` si incrementa solo dopo il pagamento (non già in checkout): al posto del blocco stanza, parte l'email alla struttura che gestirà la prenotazione.

---

## 3. Gestione Esterna - Link motore di prenotazione

### Cos'è
Qui il portale esce completamente dal giro: non tocca l'inventario reale né comunica con la struttura. Dopo il pagamento l'utente riceve semplicemente un'email con il link al motore di prenotazione esterno (es. Booking.com, sito della struttura) ed eventuale codice coupon.

### Flusso completo

```
Utente → Checkout → Selezione stanza (solo dichiarativa)
       → Pagamento OK → Email all'utente con link + coupon
                      → quantity_booked incrementato (solo statistico)
```

### Email inviata al pagamento

- **Funzione**: `send_booking_engine_info(order, user)` in `app/email_service.py`
- **Destinatario**: l'utente
- **Template**: `email/room_booking_engine.html`
- **URL**: costruito da `Event.booking_engine_url` con sostituzione variabili:
  - `{EVENT_COUPON}` → sostituito con `Event.booking_coupon`
  - `{ORDER_ID}` → sostituito con `order.order_uid`
  - Fallback: `event.location.website` o `"#"`
- **Coupon**: `Event.booking_coupon` (se configurato)

### Configurazione evento
- `Event.booking_engine_url`: URL del motore di prenotazione (es. `https://hotel.example.com/book?coupon={EVENT_COUPON}&ref={ORDER_ID}`)
- `Event.booking_coupon`: codice sconto da passare al motore

---

## 4. Disabilitata

Quando `Event.room_booking = False` oppure `booking_mode = 'disabled'`, la selezione stanza viene saltata del tutto in checkout, non si creano righe `OrderRoom` e il flusso passa direttamente al riepilogo.

---

## Waiting List

### Come funziona (solo modalità Interna)

La waiting list scatta solo se `AppSetting.SOLD_OUT_BEHAVIOR = '2'`: quando l'evento è sold out e un utente completa il checkout, il suo ordine nasce con `status = 'waiting_list'` invece di `pending_payment`.

### Promozione dalla waiting list

Un utente in waiting list viene promosso a `pending_payment` (e può quindi pagare) in due casi:

#### A - Timeout automatico (cron)
Il cron job (`task 5` in `app/cron.py`) gira periodicamente e:
1. Trova gli ordini `pending_payment` scaduti (Stripe/PayPal: 3 giorni, Bonifico: 7 giorni)
2. Per ciascuno:
   - Chiama `release_order_rooms(order)` → decrementa `quantity_booked`
   - Cancella l'ordine (`status = 'cancelled'`)
   - Cerca il **primo** ordine in `waiting_list` per lo stesso evento (ordinato per `created_at` crescente)
   - Se trovato: lo promuove a `pending_payment` e invia email di notifica all'utente
3. Invia email di cancellazione all'utente che aveva il posto

#### B - Cancellazione manuale da parte dell'utente
Se un utente con ordine `paid` annulla il proprio ordine da `/orders`:
1. `release_order_rooms(order)` → decrementa `quantity_booked`
2. Il primo ordine in `waiting_list` per lo stesso evento viene promosso a `pending_payment`
3. Email di notifica inviata all'utente promosso

#### C - Cancellazione admin
Quando un admin cancella un ordine `paid` da `/admin/orders`:
1. `release_order_rooms(order)` → decrementa `quantity_booked`
2. Stessa logica di promozione della waiting list

### Ordine di promozione
**FIFO**: il primo ad essersi messo in lista (il più vecchio `created_at`) viene promosso per primo.

### Nota importante
Attenzione: la waiting list è legata alla disponibilità dell'**evento** (posti totali), non delle singole stanze. Un utente in lista può aver già selezionato una stanza, ma il lock su quella stanza scatta solo quando avvia davvero il pagamento dopo la promozione - se nel frattempo è esaurita, riceve un "Sold Out" e deve sceglierne un'altra.

---

## Configurazione Admin

### Abilitare le stanze per un evento

Da `/admin/events/<id>/edit` → sezione "Stanze":

| Campo | Tipo | Descrizione |
|---|---|---|
| Prenotazione stanze | Checkbox | Abilita/disabilita il modulo stanze |
| Pre-selezionata | Checkbox | Nel checkout, la stanza è pre-selezionata (default: sì) |
| Modalità | Select | `internal` / `external_email` / `external_link` / `disabled` |
| URL motore prenotazione | Testo | Solo per `external_link` - URL con placeholder `{EVENT_COUPON}`, `{ORDER_ID}` |
| Coupon | Testo | Solo per `external_link` - codice da iniettare nell'URL |

### Gestire l'inventario stanze

Da `/admin/events/<id>/rooms`:

1. **Inizializza stanze** - crea record `EventRoomAvailability` per tutte le stanze della location dell'evento (default: 10 posti per stanza)
2. **Modifica disponibilità** - cambia `quantity_total` per ciascuna stanza

Il `quantity_booked` non è modificabile manualmente dall'admin (è gestito automaticamente dai flussi di pagamento/cancellazione).

### Configurazione location

Ogni `Location` ha:
- `booking_email`: email a cui inviare le richieste di prenotazione (per `external_email`)
- `email`: email generica della struttura (fallback se `booking_email` è vuoto)
- `website`: sito della struttura (fallback per `external_link` se `booking_engine_url` è vuoto)

---

## Modelli del database coinvolti

```
Event
├── room_booking (bool)         - abilita il modulo stanze
├── room_booking_default_yes    - pre-seleziona nel checkout
├── booking_mode                - 'internal' | 'external_email' | 'external_link' | 'disabled'
├── booking_engine_url          - URL motore prenotazione
├── booking_coupon              - codice coupon
└── room_availabilities → EventRoomAvailability[]

EventRoomAvailability
├── event_id → Event
├── room_id → LocationRoom
├── quantity_total              - posti totali configurati dall'admin
├── quantity_booked             - posti occupati (lock + pagati per internal; pagati per external)
└── available (property)        - max(0, total - booked)

LocationRoom
├── location_id → Location
├── price_per_night
├── max_guests
└── translations → LocationRoomTranslation[]

Order
├── status                      - 'waiting_list' | 'pending_payment' | 'paid' | 'cancelled' | ...
├── room_locked_until           - DateTime: scadenza del lock temporaneo (solo internal)
└── room_booking → OrderRoom (uselist=False)

OrderRoom
├── order_id → Order
├── room_id → LocationRoom
├── room_name_snapshot          - snapshot nome stanza al momento della prenotazione
├── check_in, check_out (Date)
├── nights, guests
└── total_price
```

### Funzioni chiave in `app/services/inventory_service.py`

| Funzione | Quando chiamata | Cosa fa |
|---|---|---|
| `try_lock_order_rooms(order)` | Avvio pagamento | Blocca stanza con FOR UPDATE, incrementa `quantity_booked`, imposta lock timeout |
| `unlock_order_rooms(order)` | Annullamento / fallimento pagamento | Decrementa `quantity_booked`, azzera lock |
| `release_order_rooms(order)` | Cancellazione ordine (cron/admin/utente) | Decrementa `quantity_booked` per ordine e figli collegati |
| `increment_external_room_stats(order)` | Pagamento confermato (solo `external_email`) | Incrementa conteggio statistico |
| `decrement_external_room_stats(order)` | Cancellazione ordine (solo `external_email`) | Decrementa conteggio statistico |

---

## Auto-gestione camere self-service (post-acquisto)

### Cos'è

Per gli eventi in `booking_mode = 'internal'`, al pagamento dell'ordine (`order_kind = 'room_stay'`) nasce una riga **`EventRoom`**: un'entità che sopravvive al singolo `Order` che l'ha generata e diventa la fonte di verità per questa modalità, al posto di `OrderRoom` (che resta comunque l'unica fonte per `external_email`/`external_link`, dove `EventRoom` non esiste).

A differenza della semplice prenotazione descritta nelle sezioni precedenti, una `EventRoom`:
- può avere **più occupanti** (proprietario + ospiti), non solo l'acquirente;
- può essere **trasferita** a un altro utente;
- può subire **modifiche post-acquisto** (cambio date, cambio tipologia camera, cancellazione totale) con eventuale conguaglio economico;
- può essere **bloccata** dallo staff (`self_service_locked`) o avere intere categorie di operazioni disattivate per gli utenti a livello di evento (`EventRoomSettings.*_enabled_for_users`).

`finalize_room_stay_order(order)` (`app/services/inventory_service.py`) crea la `EventRoom`: viene chiamata dal finalizzatore centrale dei pagamenti quando l'ordine `room_stay` passa a `paid`, e in un colpo solo genera `EventRoom` + `EventRoomOccupant` (ruolo `owner`) + `RoomPayment` (kind `purchase`, status `da_girare`), invia l'email di riepilogo con `.ics` (per questo `order_kind` non viene mai emessa una ricevuta fiscale) e, se `EventRoomSettings.location_send_mode == 'immediate'`, inoltra subito il riepilogo alla struttura.

Se al momento del pagamento l'utente ha già una `EventRoom` attiva per lo stesso evento - caso limite: una cancellazione precedente ancora in corso o rifiutata proprio mentre questo secondo ordine veniva pagato - la nuova camera **non** viene assegnata e parte un alert Telegram allo staff per l'intervento manuale.

### Chi può fare cosa

Ogni azione self-service (trasferimento, cancellazione, cambio data, cambio tipo) è disponibile:
- lato utente, via `/user/rooms/*` (`portal_rooms.py`) e via bot Telegram (comandi `/trasferimento`, `/cancellazione`, `/date_disponibili`, `/elenco_camere`, ecc. - vedi [`README-TELEGRAM.md` § 6bis](README-TELEGRAM.md#6bis-comandi-di-autogestione-camere-self-service) per l'elenco completo dei comandi bot, non duplicato qui);
- lato staff, via `/admin/events/<id>/rooms/manage` (`admin/events.py`), senza i vincoli che si applicano al self-service (cutoff temporale, flag `*_enabled_for_users`, blocco `self_service_locked`).

Le funzioni `admin_execute_transfer`, `admin_execute_cancellation`, `admin_execute_type_change`, `admin_execute_date_change`, `admin_move_occupant`, `admin_set_room_lock`, `admin_create_room_order` (tutte in `room_occupancy_service.py`) sono le controparti staff delle stesse funzioni self-service: stessa logica di dominio, ma senza il passaggio di approvazione/conferma che nel flusso utente spetta a qualcun altro (il destinatario del trasferimento, o lo staff stesso).

---

## Occupanti multipli e inviti

### Modello

Ogni occupante, attivo o storico, di una `EventRoom` è una riga **`EventRoomOccupant`** (`role`: `owner` / `guest`; `status`: `active` / `pending_confirmation` / `removed`), con vincolo unico su `(event_room_id, user_id)`: un utente rimosso e poi re-invitato nella stessa camera **riattiva** la riga esistente invece di generarne una seconda. Per questo `respond_to_invitation`/`execute_ownership_transfer` cercano sempre prima un occupant già presente prima di crearne uno nuovo.

### Come si entra in una camera

Due percorsi, modellati entrambi con **`RoomInvitation`** (campo `kind` distingue il verso):
- **`invite`** - il proprietario invita un utente specifico (cerca tra "utenti senza camera per l'evento" via `search_invitable_users`/`get_users_without_room`); approva il **candidato**.
- **`request`** - un utente chiede di unirsi a una camera pubblica (`EventRoom.join_mode = 'public'`, visibile via `get_rooms_with_free_slots`); approva il **proprietario**.

`respond_to_invitation(invitation, accept)` gestisce entrambi i casi: se accettato, verifica che il candidato non abbia già un'altra camera per l'evento (`get_user_room_for_event`) e che ci sia posto (`capacity` vs occupanti attivi), poi crea/riattiva l'`EventRoomOccupant` come `guest`. Accettare automaticamente **annulla** ogni altro invito/richiesta pending dello stesso utente per altre camere dello stesso evento (avere due camere per lo stesso evento non avrebbe senso).

Un ospite può uscire volontariamente con `leave_room` (il proprietario no: deve prima trasferire la proprietà); il proprietario può rimuovere un ospite con `remove_occupant`. Entrambe le azioni portano l'occupant a `status = 'removed'`, mai cancellato: resta storicizzato.

### Visibilità e impostazioni della camera

Il proprietario controlla, via `update_room_settings`: `custom_name` (nome personalizzato, altrimenti il nome mostrato è "Camera di {nickname pubblico}" - vedi `EventRoom.display_name`), `join_mode` (`private`/`public`), `hide_from_list` (nasconde la camera dall'elenco pubblico delle camere con posti liberi), `hide_dates` (nasconde le date agli altri utenti).

---

## Trasferimento di proprietà

Modellato con **`RoomOwnershipTransfer`**, ciclo di vita: `pending_target_confirmation` → (`pending_staff_approval` se serve) → `approved` / `rejected` / `rejected_by_staff` / `cancelled`.

```
Proprietario propone trasferimento (create_ownership_transfer)
    → Notifica al destinatario (email + Telegram)
    → Destinatario accetta/rifiuta (respond_to_ownership_transfer)
        → Rifiuta: status = 'rejected'
        → Accetta, entro soglia_giorni O transfer_requires_staff=True:
              status = 'pending_staff_approval' → coda /admin/queue/room-requests
              → Staff decide (staff_decide_ownership_transfer)
        → Accetta, altrimenti: esecuzione immediata (execute_ownership_transfer)
```

**Nota GDPR**: `check_gdpr_guard_rails()` (`app/services_gdpr.py`) usa gli stati non-terminali di `RoomOwnershipTransfer` (e allo stesso modo `RoomInvitation` in `pending`, `RoomCancellationRequest`/`RoomDateChangeRequest`/`RoomTypeChangeRequest` non conclusi, o una `EventRoom` di cui l'utente è owner con altri occupanti attivi) come **guard rail**: bloccano l'anonimizzazione GDPR finché restano situazioni camere ancora aperte - vedi `README-GDPR.md`.

`_needs_staff_for_transfer(room)` decide se serve l'approvazione staff: `EventRoomSettings.transfer_requires_staff` esplicito, oppure se si è entro `modification_threshold_days` dall'evento (stessa soglia usata da cron Task 6 per l'invio obbligatorio - vedi "Vedi codice per dettagli" più sotto).

`execute_ownership_transfer` applica il cambio: controlla che il destinatario non abbia già un'altra camera per l'evento (altrimenti il trasferimento fallisce e passa a `rejected`), sposta `owner_user_id`, lascia il vecchio proprietario come `guest` se c'è capienza altrimenti lo rimuove, e se la camera era già stata inviata alla struttura (`location_send_status == 'sent'`) invia automaticamente un'email di **rettifica**.

---

## Cancellazione camera

Modellata con **`RoomCancellationRequest`**, ciclo di vita: `pending_staff_approval` → `approved` / `rejected` / `cancelled` (ritirata dal richiedente).

```
Proprietario richiede cancellazione (create_cancellation_request)
    → Se non serve staff (_needs_staff_for_cancellation=False): eseguita subito
    → Se serve staff: coda /admin/queue/room-requests → staff_decide_cancellation_request
```

`execute_cancellation` chiude tutti gli occupanti attivi (`status = 'removed'`), marca la camera `status = 'cancelled'` e annulla in cascata, tramite `cancel_pending_room_change_requests`, ogni richiesta di modifica data/tipo ancora in corso su quella camera: serve a evitare che un conguaglio pagato dopo la cancellazione finisca applicato a una camera che non esiste più (genera invece credito/coda rimborsi). Se l'ordine d'acquisto era `paid`/`pending_cancellation` viene finalizzato con `cancel_order_cascade(force=True)`, e se la camera era già stata inviata alla struttura parte automaticamente l'email di rettifica.

`cancel_pending_room_change_requests` deve essere richiamata da **ogni** punto che chiude una camera, non solo da `execute_cancellation`: la richiama anche `cancel_order_cascade` quando chiude le `EventRoom` discendenti (via `order_path`) di un biglietto/tessera annullato - percorso diverso dalla `RoomCancellationRequest` self-service, ma stesso problema da risolvere.

Finché una richiesta di cancellazione è `pending_staff_approval`, l'utente non può acquistare una seconda camera per lo stesso evento (`has_pending_room_cancellation`): altrimenti, in caso di rifiuto, si ritroverebbe con due camere.

---

## Modifica date e cambio tipologia

Due modelli paralleli e quasi identici nella forma - **`RoomDateChangeRequest`** (check-in/check-out) e **`RoomTypeChangeRequest`** (tipologia/posti letto) - con lo stesso ciclo di vita: `pending_staff_approval` → (`pending_payment` solo per un aumento) → `executed` / `rejected` / `cancelled`.

```
Proprietario richiede modifica (create_date_change_request / create_type_change_request)
    → Validazioni: cutoff, richieste concorrenti sulla stessa camera, limiti data/capienza
    → Calcolo conguaglio (compute_date_change_amount / compute_type_change_amount)
    → Se serve staff: coda /admin/queue/room-requests → staff_decide_*_request
    → Altrimenti: _advance_*_request esegue subito
        → Aumento (extend/increase): crea Order figlio (order_kind='room_date_change'/'room_type_change'),
          applica credito residuo se disponibile, se copre tutto FINALIZZA SUBITO (CREDIT-OFFSET);
          altrimenti resta 'pending_payment' in attesa del normale flusso di pagamento ordini
        → Riduzione (reduce/decrease): applicata SUBITO (le date/il tipo cambiano immediatamente),
          genera credito netto via CreditLedgerEntry (entry_type='room_reduction') - vedi
          README-RIMBORSI.md per il dettaglio del netting fee e della coda rimborsi
```

Punti da notare (Vedi codice per dettagli su formule esatte):
- Il conguaglio include sempre la tassa di soggiorno per persona/notte della location, moltiplicata per la capienza della camera.
- Per una **riduzione** il rimborso non blocca più nulla, a differenza del vecchio comportamento pre-Fase 7 (tracciato in `README-RIMBORSI.md`): una volta eseguita, la modifica è già effettiva e il credito netto risultante finisce in coda rimborsi come qualsiasi altro credito.
- Per un **aumento**, se l'importo residuo dopo il credito è zero, l'ordine viene finalizzato direttamente con transazione `"CREDIT-OFFSET"` (stesso pattern usato altrove nel gestionale per un ordine interamente pagato con credito residuo).
- Il cutoff (`modification_threshold_days`) per modifica date/tipo è un **blocco totale** sulla richiesta (`_date_change_blocked_by_cutoff`/`_type_change_blocked_by_cutoff`) - diverso dal gate "solo approvazione staff" usato per trasferimento/cancellazione con la stessa soglia. Esiste un **secondo cutoff indipendente**, `EventRoomSettings.post_purchase_modification_window_days` (default 15, stesso pattern di `EventTicketSettings.post_purchase_modification_window_days` lato biglietti): conta i giorni dall'acquisto (non dall'evento) e, se scaduto, blocca specificamente l'esecuzione di una **riduzione** di data/tipo con l'errore "Sono trascorsi troppi giorni dall'acquisto: la riduzione non è più disponibile" - indipendentemente da `modification_threshold_days`.
- Il ritiro di una richiesta ancora pending (`cancel_date_change_request`/`cancel_type_change_request`) annulla anche l'eventuale ordine di conguaglio `pending_payment` collegato e, se l'utente aveva già confermato l'uso del credito residuo su `choose_payment_method`, lo ripristina (`revert_credit_consumption`) - il credito non viene più consumato automaticamente alla sola creazione della richiesta, solo alla conferma esplicita dell'utente.
- Un cambio tipologia aggiorna anche i contatori di disponibilità stanze (`swap_room_type_availability`, solo per `booking_mode='internal'`).

`finalize_date_change_payment(order)` / `finalize_type_change_payment(order)` sono i punti richiamati dal finalizzatore centrale dei pagamenti (`_finalize_successful_payment` in `app/blueprints/portal/portal_checkout.py` - vedi sezione Pagamenti in `CLAUDE.md`) quando l'ordine di conguaglio (`order_kind='room_date_change'`/`'room_type_change'`) viene marcato `paid`: applicano materialmente la modifica già validata.

---

## Blocchi e interruttori (self_service_locked, *_enabled_for_users)

Due livelli di blocco indipendenti:

| Livello | Campo | Effetto |
|---|---|---|
| Singola camera | `EventRoom.self_service_locked` | Lo staff blocca/sblocca (`admin_set_room_lock`) tutte le azioni self-service su QUELLA camera specifica |
| Intero evento, per tipo di azione | `EventRoomSettings.transfer_enabled_for_users` / `cancellation_enabled_for_users` / `date_change_enabled_for_users` / `type_change_enabled_for_users` | Se `False`, quell'azione è disattivata per gli utenti su TUTTO l'evento; lo staff può comunque eseguirla dagli strumenti admin (`feature_enabled_for_users` valuta solo il flag, il bypass staff è a carico del chiamante) |

Da non confondere con `*_requires_staff` (`transfer_requires_staff`, `cancellation_requires_staff`, `date_change_requires_staff`, `type_change_requires_staff`): questi non disattivano l'azione, la mettono solo in coda per l'approvazione dello staff invece di eseguirla subito.

---

## Invio alla struttura e partita di giro (RoomPayment)

Ogni `EventRoom` ha `location_send_status` (`pending`/`sent`) e `location_sent_at`. L'invio effettivo avviene tramite `send_rooms_to_location(event_rooms)` (`app/services/inventory_service.py`): email + Excel di riepilogo alla struttura, poi marca le camere `sent` e aggiorna `EventRoomSettings.last_batch_sent_at` (qualunque invio, anche manuale, resetta il timer di `interval_days`). Se l'invio fallisce l'eccezione si propaga e nessuna camera resta marcata `sent` - restano `pending` per un tentativo successivo.

`EventRoomSettings.location_send_mode` governa quando scatta l'invio automatico: `None` (solo manuale), `immediate` (a ogni nuovo acquisto), `batch_count` (ogni N camere accumulate), `interval_days` (ogni N giorni da `location_send_interval_start_date`). A prescindere da questa impostazione c'è una rete di sicurezza legata a `modification_threshold_days`: a N giorni dall'evento, tutto ciò che è ancora `pending` viene inviato comunque (logica cron - vedi codice per i dettagli esatti del task).

Qualunque modifica **dopo** l'invio (trasferimento, cancellazione, cambio data/tipo) su una camera già `sent` genera automaticamente un'email di **rettifica** alla struttura (`send_room_transfer_rectification_email`, `send_room_cancellation_rectification_email`, `send_room_date_change_rectification_email`, `send_room_type_change_rectification_email`); se l'invio della rettifica fallisce l'operazione non si blocca, ma parte un alert Telegram allo staff.

Il denaro incassato per ogni camera (acquisto + eventuali conguagli) è tracciato riga per riga in **`RoomPayment`** (`kind`, `amount`, `status`: `da_girare`/`girato`): è il ledger di partita di giro verso la struttura, base per il "girato alla struttura" e per il report RUNTS (vedi `README-DATABASE.md`/i piani RUNTS per il resto). `mark_room_payments_as_girato(payment_ids, reference, admin_user)` marca in batch i pagamenti come girati.

---

## Interfaccia admin gestione camere

Oltre alle pagine di configurazione/inventario già descritte in "Configurazione Admin", lo staff con permesso `event.rooms.manage` trova, sotto `/admin/events/<id>/rooms/*`:

| Route | Cosa fa |
|---|---|
| `/rooms/manage` | Elenco camere attive dell'evento, con ricerca per proprietario/nome/tipologia |
| `/rooms/calendar` | Vista calendario (`compute_room_calendar_grid`): una riga per camera, evidenzia le richieste pending |
| `/rooms/stats` | Statistiche evento (`compute_room_event_stats`): occupazione per tipo, andamento vendite/cancellazioni, incassi, tempi di risposta staff |
| `/stats/rooms/compare` | Confronto multi-evento (`compute_room_events_comparison`) |
| `/rooms/<room_id>/manage-modal` | Modale di dettaglio/gestione di una singola camera |
| `/rooms/<room_id>/move-occupant` | Sposta un occupante in un'altra camera (`admin_move_occupant`) |
| `/rooms/<room_id>/remove-occupant` | Rimuove un occupante |
| `/rooms/<room_id>/settings` | Aggiorna le impostazioni della camera |
| `/rooms/<room_id>/transfer` | Trasferimento diretto senza conferma del destinatario (`admin_execute_transfer`) |
| `/rooms/<room_id>/cancel` | Cancellazione diretta (`admin_execute_cancellation`) |
| `/rooms/<room_id>/type-change` | Cambio tipo diretto (`admin_execute_type_change`) |
| `/rooms/<room_id>/date-change` | Cambio date diretto (`admin_execute_date_change`) |
| `/rooms/add` | Assegna una camera nuova a un utente (`admin_create_room_order` - crea solo l'ordine, la `EventRoom` nasce al pagamento) |
| `/rooms/settings` | Pagina impostazioni `EventRoomSettings` per l'evento |
| `/room-bookings`, `/room-bookings/settings`, `/room-bookings/send` | Configurazione e invio manuale/batch alla struttura |

La coda cross-evento delle richieste in attesa di decisione staff (trasferimenti, cancellazioni, modifiche data/tipo) è **`/admin/queue/room-requests`** (stesso permesso `event.rooms.manage`), con le relative route di decisione `/queue/room-requests/<tipo>/<id>/decide`.

---

## Modelli del database - self-service

```
EventRoomSettings
├── event_id → Event (unique)                        - una riga per evento
├── location_send_mode                                - None | 'immediate' | 'batch_count' | 'interval_days'
├── location_send_batch_count / location_send_interval_days / location_send_interval_start_date
├── last_batch_sent_at
├── modification_threshold_days (default 15)          - soglia giorni-evento: blocco totale (date/type) o gate staff (transfer/cancel)
├── post_purchase_modification_window_days (default 15) - soglia giorni-dall'acquisto: blocca specificamente l'esecuzione di una riduzione data/tipo (indipendente dalla soglia sopra, stesso pattern di EventTicketSettings)
├── room_reminder_days_1/2/3 (default 7/2/1)           - Vedi codice per dettagli sui promemoria
├── transfer_requires_staff / cancellation_requires_staff / date_change_requires_staff / type_change_requires_staff (default True)
└── transfer_enabled_for_users / cancellation_enabled_for_users / date_change_enabled_for_users / type_change_enabled_for_users (default True)

EventRoom
├── event_id → Event
├── location_room_id → LocationRoom
├── room_type_name_snapshot                            - SEMPRE questo per contenuti diretti alla struttura, mai display_name
├── custom_name                                        - nome personalizzato dal proprietario
├── owner_user_id → User
├── check_in, check_out (Date), capacity
├── join_mode                                          - 'private' | 'public'
├── location_send_status ('pending'/'sent'), location_sent_at
├── hide_from_list, hide_dates                         - visibilità impostata dal proprietario
├── self_service_locked                                - blocco staff su questa singola camera
├── status                                              - 'active' | 'cancelled'
├── purchase_order_id → Order (unique, nullable)        - l'ordine room_stay che l'ha originata
├── occupants → EventRoomOccupant[]
├── invitations → RoomInvitation[]
├── ownership_transfers → RoomOwnershipTransfer[]
├── cancellation_requests → RoomCancellationRequest[]
├── date_change_requests → RoomDateChangeRequest[]
├── type_change_requests → RoomTypeChangeRequest[]
├── payments → RoomPayment[]
├── display_name (property)                             - custom_name, altrimenti "Camera di {nickname pubblico}"
└── active_occupants_sorted (property)                  - proprietario primo, poi alfabetico

EventRoomOccupant  (unique: event_room_id + user_id)
├── event_room_id → EventRoom
├── user_id → User
├── role                                                 - 'owner' | 'guest'
└── status                                               - 'active' | 'pending_confirmation' | 'removed'

RoomInvitation
├── event_room_id → EventRoom
├── kind                                                 - 'invite' (proprietario→utente) | 'request' (utente→proprietario)
├── candidate_user_id → User
└── status                                               - 'pending' | 'accepted' | 'rejected' | 'cancelled'

RoomOwnershipTransfer
├── event_room_id → EventRoom
├── from_user_id / to_user_id → User
├── status          - 'pending_target_confirmation' | 'pending_staff_approval' | 'approved' | 'rejected' | 'rejected_by_staff' | 'cancelled'
├── target_confirmed_at
└── staff_decision_by_user_id / staff_decision_at / staff_decision_reason

RoomCancellationRequest
├── event_room_id → EventRoom
├── requester_user_id → User
├── status          - 'pending_staff_approval' | 'approved' | 'rejected' | 'cancelled'
└── staff_decision_by_user_id / staff_decision_at / staff_decision_reason

RoomDateChangeRequest / RoomTypeChangeRequest
├── event_room_id → EventRoom
├── requester_user_id → User
├── change_type                - date: 'extend'/'reduce' - type: 'increase'/'decrease'
├── (date) requested_check_in, requested_check_out  |  (type) new_location_room_id, new_room_name_snapshot, new_capacity
├── amount_difference           - positivo = dovuto, negativo = da rimborsare
├── requested_payment_method    - 'Stripe' | 'PayPal' | 'Bonifico', solo se dovuto un pagamento
├── status                      - 'pending_staff_approval' | 'pending_payment' | 'executed' | 'rejected' | 'cancelled'
├── related_order_id → Order    - l'ordine di conguaglio, solo per un aumento
├── staff_decision_by_user_id / staff_decision_at / staff_decision_reason
└── refund_confirmed_at / refund_confirmed_by_user_id / refund_note
    - campi storici pre-RefundRecord, non più scritti dalle nuove riduzioni
      (vedi `README-RIMBORSI.md`)

RoomPayment
├── event_room_id → EventRoom
├── order_id → Order
├── location_id → EventLocation
├── amount
├── kind                         - Vedi codice per i valori esatti (es. 'purchase')
├── status                       - 'da_girare' | 'girato'
└── girato_at / girato_reference / girato_by_user_id
```

---

## Funzioni chiave in `room_occupancy_service.py`

| Funzione | Cosa fa |
|---|---|
| `get_user_room_for_event(user, event_id)` | La `EventRoom` attiva (proprietario o occupante) dell'utente per l'evento, o None |
| `get_visible_rooms_for_event` / `get_rooms_with_free_slots` / `get_available_room_types` | Elenchi per le UI di ricerca camere/adesione/cambio tipo |
| `search_invitable_users` / `get_users_without_room` / `find_user_by_id_member` | Ricerca utenti invitabili (esclude chi ha già una camera per l'evento) |
| `feature_enabled_for_users(room, feature)` | Legge il flag `EventRoomSettings.*_enabled_for_users` per una feature |
| `create_invitation` / `cancel_invitation` / `respond_to_invitation` | Ciclo di vita invito/richiesta di adesione |
| `leave_room` / `remove_occupant` | Uscita volontaria / rimozione di un ospite |
| `update_room_settings` | Aggiorna nome, join mode, visibilità della camera |
| `create_ownership_transfer` / `respond_to_ownership_transfer` / `execute_ownership_transfer` / `staff_decide_ownership_transfer` / `cancel_ownership_transfer` | Ciclo di vita completo del trasferimento proprietà |
| `create_cancellation_request` / `execute_cancellation` / `staff_decide_cancellation_request` / `cancel_cancellation_request` | Ciclo di vita completo della cancellazione camera |
| `cancel_pending_room_change_requests(room)` | Annulla/chiude in coda-rimborsi le richieste di modifica pendenti/eseguite quando una camera viene chiusa - va richiamata da ogni punto che chiude una camera |
| `create_date_change_request` / `_advance_date_change_request` / `_apply_date_change` / `staff_decide_date_change_request` / `cancel_date_change_request` / `finalize_date_change_payment` | Ciclo di vita completo della modifica date |
| `create_type_change_request` / `_advance_type_change_request` / `_apply_type_change` / `staff_decide_type_change_request` / `cancel_type_change_request` / `finalize_type_change_payment` | Ciclo di vita completo del cambio tipologia |
| `compute_date_change_amount` / `compute_type_change_amount` | Anteprima del conguaglio senza creare alcuna richiesta (usate anche dal bot Telegram) |
| `admin_move_occupant` / `admin_set_room_lock` / `admin_execute_transfer` / `admin_execute_cancellation` / `admin_execute_type_change` / `admin_execute_date_change` / `admin_create_room_order` | Controparti staff delle azioni self-service, senza i vincoli lato utente |
| `compute_room_calendar_grid` / `compute_room_event_stats` / `compute_room_events_comparison` | Dati per le viste admin Calendario/Statistiche/Confronto |
| `get_current_active_rooms_for_user` | Prenotazioni camera correnti dell'utente su tutti i booking mode, usata da bot Telegram e dashboard |

### Funzioni chiave in `app/services/inventory_service.py` (self-service)

| Funzione | Quando chiamata | Cosa fa |
|---|---|---|
| `finalize_room_stay_order(order)` | Ordine `room_stay` marcato `paid` | Crea `EventRoom` + `EventRoomOccupant` (owner) + `RoomPayment`, invia email riepilogo con `.ics`, invio immediato alla struttura se configurato |
| `send_rooms_to_location(event_rooms)` | Batch/immediate/manuale | Invia email+Excel alla struttura, marca le camere `sent`, aggiorna `last_batch_sent_at` |
| `mark_room_payments_as_girato(payment_ids, reference, admin_user)` | Azione admin (partita di giro) | Marca in batch i `RoomPayment` come `girato` con riferimento bonifico |
