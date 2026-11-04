# Gestione camere: documentazione tecnica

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

La modalità si imposta per evento nel campo `Event.booking_mode`. Valori ammessi:

| Valore DB | Nome UI | Inventario gestito | Email automatica | Lock stanza |
|---|---|---|---|---|
| `internal` | Gestione interna (carrello) | Sì, dal portale | No | Sì, riserva durante il pagamento (`PAYMENT_HOLD_MINUTES`, default 30 min) |
| `external_email` | Email alla struttura | Sì, conteggio statistico | Sì, alla struttura al pagamento | No |
| `external_link` | Link motore di prenotazione | Sì, conteggio statistico | Sì, link all'utente al pagamento | No |
| `disabled` / non impostato | Disabilitata | No | No | No |

In `external_link` l'email col link (con `{EVENT_COUPON}` e `{ORDER_ID}` sostituiti) parte da `_finalize_successful_payment`, una per ordine. Se né `booking_engine_url` né il sito della location sono valorizzati, l'email non parte: viene loggato un warning e inviato un `send_staff_alert` con l'ordine.

La prenotazione stanze si attiva per un evento solo se `Event.room_booking = True` (checkbox separata) e `booking_mode` è diverso da `disabled`.

---

## 1. Gestione Interna (carrello)

### Cos'è
L'inventario delle stanze è gestito interamente dal portale: l'utente sceglie la stanza in checkout, il sistema verifica la disponibilità in tempo reale e la blocca temporaneamente durante il pagamento.

### Flusso completo

```
Utente → Checkout → Selezione stanza → Riepilogo carrello
       → Avvio pagamento → LOCK stanza (PAYMENT_HOLD_MINUTES, default 30 min) → Gateway (Stripe/PayPal/Bonifico)
       → Pagamento OK → Prenotazione confermata, lock rimosso
       → Pagamento KO / annullato → UNLOCK stanza, disponibilità ripristinata
```

### Step-by-step

**1. Visualizzazione stanze** (`GET /checkout/room/<cart_id>`)
- Mostra tutte le `EventRoomAvailability` per l'evento
- Disponibilità calcolata come: `quantity_total − quantity_booked`
- Camere con `available ≤ 0` appaiono come "Sold Out" (radio disabilitato)
- Se rimangono ≤ 5 posti mostra il badge "Ultimi N posti!"
- Date di check-in/out consentite: ±2 giorni rispetto all'inizio/fine evento

**2. Salvataggio nel carrello** (`POST /checkout/room/save`)
- I dati vengono salvati come `CartItem` con `item_type='room'`
- Prezzo calcolato: `prezzo_per_notte × numero_notti`
- La disponibilità non viene ancora scalata: nessun lock a questo punto
- L'utente può saltare la prenotazione (opzione "Non prenotare")

**3. Conferma ordine** (`process_payment`)
- Il `CartItem` viene convertito in `OrderRoom` + `OrderItem`
- L'ordine viene creato con status `pending_payment`
- Il carrello viene svuotato

**4. Riserva e avvio pagamento** (`GET /pay/<order_uid>` → `pay_order_retry`; Bonifico: già in `process_payment`/`choose_payment_method`) ← qui scatta il lock
- Viene chiamata `place_order_hold(tree, until)` (`app/services/order_hold_service.py`), che prende il lock di riga sugli articoli, poi chiama `try_lock_order_rooms(order, until, commit=False)` (nessun commit intermedio) e ricontrolla la disponibilità:
  - `until` = `now + PAYMENT_HOLD_MINUTES` (Stripe/PayPal, default 30 minuti) oppure `TIMEOUT_WIRE` giorni (Bonifico); POS: scadenza della vendita
  - `try_lock_order_rooms` usa `SELECT ... FOR UPDATE` (lock atomico a DB, anti race-condition); se `available > 0` incrementa `quantity_booked` e imposta `order.hold_until`; con riserva già attiva la estende senza toccare i contatori
  - Se la camera o un articolo è esaurito nel frattempo: riserva ripristinata, pagamento non avviato (flusso "articoli non disponibili" / "Sold Out")
- `ROOM_LOCK_TIMEOUT` non esiste più. Dettagli: [`README-DISPONIBILITA.md`](README-DISPONIBILITA.md).

**5a. Pagamento riuscito**
- `_finalize_successful_payment()` azzera `hold_until`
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
Il portale tiene solo un conteggio statistico delle stanze prenotate; la prenotazione la gestisce la struttura alberghiera. Alla conferma del pagamento parte un'email automatica alla struttura con i dati dell'utente e della prenotazione.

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
Rispetto alla modalità interna non c'è lock durante il pagamento e `quantity_booked` si incrementa solo dopo il pagamento, non in checkout. Al posto del blocco stanza parte l'email alla struttura, che gestisce la prenotazione.

---

## 3. Gestione Esterna - Link motore di prenotazione

### Cos'è
Il portale non tocca l'inventario reale e non comunica con la struttura. Dopo il pagamento l'utente riceve un'email con il link al motore di prenotazione esterno (es. Booking.com, sito della struttura) ed eventuale codice coupon.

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
  - Fallback: `event.location.website` se `booking_engine_url` è vuoto. Niente fallback `#`: senza un URL utilizzabile (`booking_engine_url` vuoto, location assente o senza sito) l'email non parte, viene scritto un warning nel log e allo staff arriva `send_staff_alert` con l'ordine
- **Ritorno**: `bool` (`True` se l'email è stata inviata, `False` altrimenti)
- **Coupon**: `Event.booking_coupon` (se configurato)

### Configurazione evento
- `Event.booking_engine_url`: URL del motore di prenotazione (es. `https://hotel.example.com/book?coupon={EVENT_COUPON}&ref={ORDER_ID}`)
- `Event.booking_coupon`: codice sconto da passare al motore

---

## 4. Disabilitata

Quando `Event.room_booking = False` oppure `booking_mode = 'disabled'`, la selezione stanza viene saltata del tutto in checkout, non si creano righe `OrderRoom` e il flusso passa direttamente al riepilogo.

---

## Waiting List

Regole complete in [`README-DISPONIBILITA.md`](README-DISPONIBILITA.md). Riepilogo (solo modalità Interna):

### Ingresso in lista
- Eventi **con approvazione staff**: l'ordine passa sempre da `pending_approval`, anche a evento pieno; all'approvazione, se l'evento è pieno, diventa `waiting_list` (notifica in-app `membership_approved_waitlist`).
- Eventi **senza approvazione**: con `AppSetting.SOLD_OUT_BEHAVIOR = '2'` e evento sold out, l'ordine nasce `waiting_list` invece di `pending_payment`.

### Promozione
`promote_waiting_list(event_id)` (`order_hold_service.py`) promuove in coda solo se c'è posto reale (righe biglietto: tier + capienza evento, controllo sotto lock di riga su `Event`/`EventTicket`, una transazione per ordine). È chiamata da:
- `cancel_order_cascade` (annullamento utente, admin o timeout di un ordine che occupava);
- cron Task 5c, per ogni evento futuro con ordini `waiting_list` (copre i posti liberati da riserve scadute).

Il cron Task 5 non promuove più direttamente: annulla gli ordini scaduti (per i promossi alla fine della riserva, `release_order_rooms` incluso) e la promozione passa dalle funzioni sopra.

Il promosso diventa `pending_payment` con `waitlist_promoted_at = now` e una riserva di `WAITING_LIST_HOLD_HOURS` ore (default 24) su ordine e figli camera, applicata insieme tramite `place_order_hold`; riceve `notify_waiting_list_promoted` (in-app + email + Telegram). Se non paga entro la riserva l'ordine viene annullato e il posto scorre al successivo.

### Ordine di promozione
`ORDER BY COALESCE(approved_at, created_at), id`: data di approvazione negli eventi con approvazione, ordine di arrivo (`created_at`) negli altri. `created_at` non viene modificato dalla promozione.

### Nota
La promozione dipende dai soli biglietti (posti dell'evento), non dalla singola stanza: la camera del promosso viene bloccata insieme alla riserva se disponibile; se nel frattempo è esaurita, l'utente la scopre al pagamento (flusso "Sold Out"/articoli non disponibili) e deve sceglierne un'altra.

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

1. **Inizializza stanze**: crea record `EventRoomAvailability` per tutte le stanze della location dell'evento (default: 10 posti per stanza)
2. **Modifica disponibilità**: cambia `quantity_total` per ciascuna stanza
3. **Forza Riconteggio**: ricalcola `quantity_booked` (per-tipo e plafond pool) dai dati reali (`Order`+`OrderRoom`), invece del contatore incrementale

Il `quantity_booked` non è modificabile a mano dall'admin: viene incrementato/decrementato automaticamente dai flussi di pagamento/cancellazione (`try_lock_order_rooms`/`unlock_order_rooms`/`release_order_rooms`, vedi sotto). Essendo un contatore mantenuto per somma progressiva e non ricalcolato dallo stato reale degli ordini, può disallinearsi nel tempo. **Bug reale segnalato 2026-09-18**: una camera risultava "prenotata" senza alcun ordine attivo collegato (tutti gli `Order` `room_stay` per quella camera/evento erano già `cancelled`), causa esatta non identificabile a posteriori sui dati storici (nessun log applicativo per singolo lock/rilascio). Il pulsante "Forza Riconteggio" (`admin.event_rooms_recount`, `recount_event_room_availability` in `app/services/inventory_service.py`) ricalcola ogni `EventRoomAvailability.quantity_booked` e l'eventuale `EventRoomPoolAvailability.quantity_booked` collegato contando gli `Order` `room_stay` realmente attivi per quella camera/evento, con la stessa definizione di "occupata" di `try_lock_order_rooms`/`_release_single_room`: `status` in (`paid`, `pending_cancellation`), oppure `pending_payment`/`pending_membership` con `hold_until` ancora nel futuro (predicato unico `occupying_order_filter`, vedi [`README-DISPONIBILITA.md`](README-DISPONIBILITA.md)). Mostra un flash col dettaglio di ogni valore corretto (o conferma "nessuna discrepanza" se già allineato). Da usare quando un conteggio sembra sospetto, non come manutenzione di routine.

Ogni numero "Prenotate" per tipologia è anche un link diretto a `/admin/users?bought_event_id=<event_id>&bought_room_id=<room_id>`, che riusa il filtro esistente della pagina utenti (`bought_room_id`, join su `OrderRoom.room_id`, stesso pattern del filtro `bought_ticket_id` per i biglietti) per elencare chi ha effettivamente quel tipo di camera. Il totale aggregato per pool resta senza link, non essendo un singolo tipo di camera.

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
├── hold_until                  - DateTime: scadenza della riserva di disponibilità (ex room_locked_until)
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
| `unlock_order_rooms(order)` | Annullamento ordine, riserva scaduta ripresa, sessione gateway non creata (`release_order_hold`); non su annullamento/rifiuto Stripe-PayPal (la riserva scade da sola) | Decrementa `quantity_booked`, azzera lock |
| `release_order_rooms(order)` | Cancellazione ordine (cron/admin/utente) | Decrementa `quantity_booked` per ordine e figli collegati |
| `increment_external_room_stats(order)` | Pagamento confermato (solo `external_email`) | Incrementa conteggio statistico |
| `decrement_external_room_stats(order)` | Cancellazione ordine (solo `external_email`) | Decrementa conteggio statistico |
| `recount_event_room_availability(event)` | Pulsante "Forza Riconteggio" (admin) | Ricalcola `quantity_booked` (per-tipo + pool) dai dati reali `Order`/`OrderRoom`, correggendo il drift del contatore incrementale |

---

## Auto-gestione camere self-service (post-acquisto)

### Cos'è

Per gli eventi in `booking_mode = 'internal'`, al pagamento dell'ordine (`order_kind = 'room_stay'`) nasce una riga `EventRoom`: un'entità che sopravvive al singolo `Order` che l'ha generata e diventa la fonte di verità per questa modalità, al posto di `OrderRoom` (che resta comunque l'unica fonte per `external_email`/`external_link`, dove `EventRoom` non esiste).

A differenza della semplice prenotazione descritta nelle sezioni precedenti, una `EventRoom`:
- può avere più occupanti (proprietario + ospiti), non solo l'acquirente;
- può essere trasferita a un altro utente;
- può subire modifiche post-acquisto (cambio date, cambio tipologia camera, cancellazione totale) con eventuale conguaglio economico;
- può essere bloccata dallo staff (`self_service_locked`) o avere intere categorie di operazioni disattivate per gli utenti a livello di evento (`EventRoomSettings.*_enabled_for_users`).

`finalize_room_stay_order(order)` (`app/services/inventory_service.py`) crea la `EventRoom`: viene chiamata dal finalizzatore centrale dei pagamenti quando l'ordine `room_stay` passa a `paid`, e in un colpo solo genera `EventRoom` + `EventRoomOccupant` (ruolo `owner`) + `RoomPayment` (kind `purchase`, status `da_girare`), invia l'email di riepilogo con `.ics` (per questo `order_kind` non viene mai emessa una ricevuta fiscale) e, se `EventRoomSettings.location_send_mode == 'immediate'`, inoltra subito il riepilogo alla struttura.

Se al momento del pagamento l'utente ha già una `EventRoom` attiva per lo stesso evento (caso limite: una cancellazione precedente ancora in corso o rifiutata proprio mentre questo secondo ordine veniva pagato), la nuova camera non viene assegnata e parte un alert Telegram allo staff per l'intervento manuale.

### Chi può fare cosa

Ogni azione self-service (trasferimento, cancellazione, cambio data, cambio tipo) è disponibile:
- lato utente, via `/user/rooms/*` (`portal_rooms.py`) e via bot Telegram (comandi `/trasferimento`, `/cancellazione`, `/date_disponibili`, `/elenco_camere`, ecc.; elenco completo dei comandi bot in [`README-TELEGRAM.md` § 6bis](README-TELEGRAM.md#6bis-comandi-di-autogestione-camere-self-service));
- lato staff, via `/admin/events/<id>/rooms/manage` (`admin/events.py`), senza i vincoli che si applicano al self-service (cutoff temporale, flag `*_enabled_for_users`, blocco `self_service_locked`).

Le funzioni `admin_execute_transfer`, `admin_execute_cancellation`, `admin_execute_type_change`, `admin_execute_date_change`, `admin_move_occupant`, `admin_set_room_lock`, `admin_create_room_order` (tutte in `app/services/room_admin_service.py`) sono le controparti staff delle stesse funzioni self-service: stessa logica di dominio, ma senza il passaggio di approvazione/conferma che nel flusso utente spetta a qualcun altro (il destinatario del trasferimento, o lo staff stesso).

---

## Occupanti multipli e inviti

### Modello

Ogni occupante, attivo o storico, di una `EventRoom` è una riga `EventRoomOccupant` (`role`: `owner` / `guest`; `status`: `active` / `pending_confirmation` / `removed`), con vincolo unico su `(event_room_id, user_id)`: un utente rimosso e poi re-invitato nella stessa camera riattiva la riga esistente invece di generarne una seconda. Per questo `respond_to_invitation`/`execute_ownership_transfer` cercano sempre un occupant già presente prima di crearne uno nuovo.

### Come si entra in una camera

Due percorsi, modellati entrambi con `RoomInvitation` (campo `kind` distingue il verso):
- `invite`: il proprietario invita un utente specifico (cerca tra "utenti senza camera per l'evento" via `search_invitable_users`/`get_users_without_room`); approva il candidato.
- `request`: un utente chiede di unirsi a una camera pubblica (`EventRoom.join_mode = 'public'`, visibile via `get_rooms_with_free_slots`); approva il proprietario.

`respond_to_invitation(invitation, accept)` gestisce entrambi i casi: se accettato, verifica che il candidato non abbia già un'altra camera per l'evento (`get_user_room_for_event`) e che ci sia posto (`capacity` vs occupanti attivi), poi crea/riattiva l'`EventRoomOccupant` come `guest`. Accettare annulla automaticamente ogni altro invito/richiesta pending dello stesso utente per altre camere dello stesso evento (avere due camere per lo stesso evento non avrebbe senso).

Un ospite può uscire volontariamente con `leave_room` (il proprietario no: deve prima trasferire la proprietà); il proprietario può rimuovere un ospite con `remove_occupant`. Entrambe le azioni portano l'occupant a `status = 'removed'`, mai cancellato: resta storicizzato.

### Visibilità e impostazioni della camera

Il proprietario controlla, via `update_room_settings`: `custom_name` (nome personalizzato, altrimenti il nome mostrato è "Camera di {nickname pubblico}", vedi `EventRoom.display_name`), `join_mode` (`private`/`public`), `hide_from_list` (nasconde la camera dall'elenco pubblico delle camere con posti liberi), `hide_dates` (nasconde le date agli altri utenti).

**Profilo non pubblico.** Una camera compare nella lista (`room_listed`) solo se `hide_from_list` è spento e il proprietario ha il profilo pubblico (`owner_profile_public`: profilo approvato, `show_in_public_list` e nome pubblico). `hide_if_owner_private` attiva `hide_from_list` quando nasce la camera e quando cambia proprietario; `hide_rooms_if_profile_private` lo fa sulle camere attive quando il proprietario rende privato il profilo (pagina profilo pubblico o scheda admin). La migrazione `d7f3b9e2a5c4` l'ha applicato alle camere già esistenti. Finché il profilo non è pubblico il proprietario non può togliere la spunta: `update_room_settings` la rimette, sul sito la casella è disattivata con un avviso e nel bot il comando risponde con il tasto del profilo pubblico. Quando il profilo torna pubblico la camera resta nascosta finché il proprietario non toglie la spunta. Lo staff passa `by_staff=True` dal pannello admin e la può mostrare comunque.

Negli elenchi pubblici (riquadri delle altre camere, modale informazioni di chi non è nella camera) chi ha il profilo non pubblico appare come "Profilo non pubblico", senza nome, avatar né link (`person_visible_to`, nei template `person_visible`). Lo vedono per nome i compagni di camera, chi ha un invito pendente per quella camera e lo staff.

### Pagina Camere: modali per camera e gestione a menu (v1.83.0)

**Riquadri cliccabili.** Ogni riquadro camera (`rooms/_room_card.html`) e il riquadro "La tua camera" (`rooms/event_rooms.html`) hanno classe `wo-room-clickable`, `role="button"`, `tabindex="0"` e si aprono con clic, Invio o Spazio; link, pulsanti e form interni mantengono la loro azione (il gestore delegato ignora i clic su `a, button, input, select, textarea, label, form`). Cosa si apre:

| Chi clicca | Cosa vede |
|---|---|
| Non nella camera | `#roomInfoModal` con `rooms/_room_info_public.html`: nome, tipo, date (solo se `hide_dates` è falso), posti occupati/liberi, partecipanti (avatar, nome pubblico, proprietario evidenziato, link al profilo), stato di adesione con una frase (Accetta richieste / Solo su invito / Al completo), "Chiedi di entrare" (stesso endpoint `request_join_route`) se la camera è unibile |
| Ospite attivo | `#roomInfoModal` con `rooms/_room_info_member.html`: nota del proprietario in alto (se presente), tipo e posti letto, check-in/out e notti, struttura con indirizzo (`EventLocation`), compagni di camera, "Lascia camera" con conferma in linea |
| Proprietario | `#manageRoomModal` ("Gestisci la tua camera") |

Il contenuto di `#roomInfoModal` arriva da `user_rooms.room_info_partial` (`/rooms/event/<event_id>/room/<room_id>/info-partial`), che decide lato server: occupante attivo o proprietario → riepilogo; altrimenti servono biglietto e tessera validi (403) e la camera deve essere nella lista (`room_listed`, altrimenti 404, salvo per chi ha un invito pendente a quella camera). Come la pagina, risponde 404 se l'evento non ha la prenotazione camere interna (`room_booking` e `booking_mode == 'internal'`). La nota privata non entra mai nell'HTML di chi non è nella camera. Quota/pagamento del singolo ospite non sono nel modello (`RoomPayment` riguarda la camera), quindi il riepilogo non li mostra.

**Gestisci la tua camera.** `rooms/_manage_modal_body.html` è un menu (`data-rm-nav`) con un pannello per voce (`data-rm-panel`): `config`, `stay`, `type`, `guests`, `requests`, `transfer`, `cancel`, `note`. Ogni pannello inizia con un testo esplicativo (`.wo-rm-intro`) costruito dalle regole effettive della camera, `room_self_service_rules(room)` (`room_occupancy_service.py`), che riusa le stesse funzioni delle azioni (`_needs_staff_for_*`, `_date_change_blocked_by_cutoff`, `_type_change_blocked_by_cutoff`, `modification_threshold_days`, `post_purchase_modification_window_days`). Le voci non disponibili restano nel menu con lo stato sotto l'etichetta (Richiesta in corso, Altra richiesta in corso, Disattivata, Chiusa per vicinanza all'evento). Modale `modal-xl`; sotto `md` il menu è una barra orizzontale scorrevole.

JS della pagina camere (`static/js/pages/event-rooms.js`, caricato da `event_rooms.html`): `woRmShowSection(key)` mostra una voce e la memorizza in `woRmActiveSection`; `refreshManageModal()` la ripristina dopo lo swap AJAX del contenuto, e le riaperture del modale (conferme, "Le tue richieste") tornano sulla stessa voce. Un pulsante che apre il modale con `data-rm-section="<voce>"` lo apre su quella voce (letto da `show.bs.modal` tramite `relatedTarget`): il "+" del riquadro "La tua camera" (`.wo-room-add-guest-cell`) usa `data-rm-section="guests"`. Le altre aperture (ingranaggio, clic sul riquadro) tornano sull'ultima voce usata o sulla prima. Lo script del modale di gestione è caricato solo per il proprietario. Rimozione ospite: `data-confirm` mostrato in `#roomGenericConfirmModal` tramite `confirmViaModal` (nessun `confirm()` del browser).

### Nota privata della camera (`owner_note`, v1.83.0)

`EventRoom.owner_note` (`Text`, nullable, migrazione `c3e7a1d9f5b2`): messaggio del proprietario per chi è nella camera (telefono, dove mandare la quota, codici, orari). Scritta dalla voce "Note private" del modale di gestione (`POST /rooms/event/<event_id>/owner-note`, `update_owner_note_route`, solo proprietario; `update_room_owner_note`: massimo `OWNER_NOTE_MAX_LEN` = 2000 caratteri, a capo normalizzati, vuota = `NULL`, rifiutata con camera bloccata dallo staff come le impostazioni).

Visibile solo a proprietario e occupanti attivi:
- riquadro "La tua camera" della pagina Camere (è così che la vede chi è appena entrato, dopo l'accettazione di un invito o di una richiesta: all'apertura della pagina);
- riepilogo ospite (`_room_info_member.html`), in alto;
- schermata camera del bot Telegram (azione `stanza/myroom`, `html.escape`).

Sempre escapata (autoescape Jinja), a capo preservati via CSS (`white-space: pre-wrap`). Per il proprietario il riquadro della nota in "La tua camera" è sempre presente (`data-room-owner-note`, nascosto se vuota): dopo il salvataggio AJAX `woUpdateOwnerNoteBox` ne aggiorna il testo (`textContent`) senza ricaricare la pagina. Azzerata da `execute_ownership_transfer` (con il passaggio di proprietà la nota del vecchio proprietario non vale più), da `admin_move_occupant` quando lo spostamento staff del proprietario passa la camera al primo ospite rimasto, e da `gdpr_anonymize_user` per le camere di cui l'utente è proprietario (vedi `README-GDPR.md`).

Test: `test/test_rooms_public_modals.py`.

---

## Trasferimento di proprietà

Modellato con `RoomOwnershipTransfer`, ciclo di vita: `pending_target_confirmation` → (`pending_staff_approval` se serve) → `approved` / `rejected` / `rejected_by_staff` / `cancelled`.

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

**Nota GDPR**: `check_gdpr_guard_rails()` (`app/services_gdpr.py`) usa gli stati non-terminali di `RoomOwnershipTransfer` (e allo stesso modo `RoomInvitation` in `pending`, `RoomCancellationRequest`/`RoomDateChangeRequest`/`RoomTypeChangeRequest` non conclusi, o una `EventRoom` di cui l'utente è owner con altri occupanti attivi) come guard rail: bloccano l'anonimizzazione GDPR finché restano situazioni camere ancora aperte (vedi `README-GDPR.md`).

`self_service_locked` (blocco staff per singola camera) ferma dal 02/10/2026 anche rimozione ospite e impostazioni camera (`remove_occupant`, `update_room_settings`, che ora ritorna `(ok, errore)`), oltre a inviti, trasferimento, cancellazione e modifiche date/tipo; l'uscita volontaria di un ospite resta possibile.

`transfer_block_reason(room, candidate)` (dal 02/10/2026) è l'unico punto delle guardie alla proposta, condiviso da `portal_rooms.create_transfer_route` e dai due comandi del bot: camera bloccata dallo staff, richieste (trasferimento, cancellazione, date, tipo) già in corso, destinatario mancante o uguale al proprietario, destinatario senza biglietto pagato o tessera valida, destinatario con un'altra camera. Prima il bot verificava solo proprietario e flag staff.

"Biglietto pagato" nei requisiti camere significa ordine `standard` con una riga biglietto (`Order.ticket_item_exists` / `Order.has_event_ticket`, v1.83.0). Una donazione storica (`standard` con evento, senza riga biglietto) non conta per: pulsante Camere (`user_has_room_access`), `user_meets_room_requirements` (inviti, trasferimento), `get_users_without_room` e `search_invitable_users` (anche invito dal bot), evento predefinito del bot (`get_default_room_event_for_user`), promemoria camera mancante del cron (Task 7). Annullare una donazione non fa uscire l'utente dalle camere e non tocca la sua camera; con un biglietto annullato, una donazione ancora attiva non lo tiene in camera (`release_rooms_after_ticket_cancelled`).

`_needs_staff_for_transfer(room)` decide se serve l'approvazione staff: `EventRoomSettings.transfer_requires_staff` esplicito, oppure se si è entro `modification_threshold_days` dall'evento (stessa soglia usata dal Task 6 del cron per l'invio obbligatorio alla struttura, vedi [Invio alla struttura e partita di giro](#invio-alla-struttura-e-partita-di-giro-roompayment)).

`execute_ownership_transfer` applica il cambio: controlla che il destinatario non abbia già un'altra camera per l'evento (altrimenti il trasferimento fallisce e passa a `rejected`), sposta `owner_user_id`, lascia il vecchio proprietario come `guest` se c'è capienza altrimenti lo rimuove, e se la camera era già stata inviata alla struttura (`location_send_status == 'sent'`) invia automaticamente un'email di rettifica.

**Niente rimborso di quanto pagato prima del trasferimento (dal 02/10/2026, v1.54.0).** Come per i biglietti ceduti: la camera arriva al nuovo proprietario configurata e pagata com'era (ordine camera + conguagli di chi l'aveva prima), e gli eventuali accordi economici tra i due restano fuori dal portale. `EventRoom.was_transferred` (esiste un `RoomOwnershipTransfer` in `approved`) e `EventRoom.payment_is_refundable(request_row)` sono il punto unico della regola: dopo un trasferimento è rimborsabile solo un conguaglio di estensione/upgrade pagato dal proprietario attuale e creato dopo l'ultimo trasferimento. Effetti: una riduzione (notti o tipo) ha come tetto `room_refundable_headroom(room)` = conguagli propri pagati - riduzioni proprie già accreditate (zero se il nuovo proprietario non ha pagato nulla: la modifica si applica, nessuna riga di credito); la cancellazione non genera credito per l'ordine camera (`_room_order_transferred` in `cancel_order_cascade`) né per i conguagli precedenti al trasferimento (`cancel_pending_room_change_requests`), solo per quelli del proprietario attuale. Il destinatario è avvisato nella proposta (pagina Camere ed email) e, nel modale di gestione, riduzione notti e passaggio a un tipo più economico aprono un modale di conferma ("Camera ricevuta per trasferimento": operazione possibile, nessun rimborso; indica l'eventuale tetto `room_refundable_headroom` se il proprietario attuale ha pagato aggiunte dopo il trasferimento). Nessun avviso fisso nel modale (dal 03/10/2026, v1.60.0). Catena A → B → C: vale sempre l'ultimo trasferimento, quindi anche i conguagli pagati da B prima di cedere a C diventano non rimborsabili; solo il proprietario attuale può chiedere la cancellazione (chi ha ceduto non ha più alcun diritto sulla camera). Test: `test_room_transfer_chain_a_b_c`.

**Ordine camera di chi ha ceduto la camera (dal 03/10/2026, v1.59.2).** Dopo la cessione l'ordine `room_stay` (e gli eventuali conguagli precedenti) resta intestato a chi l'ha pagato e figlio del suo ordine biglietto, ma la camera è del nuovo proprietario. `room_order_detached_from(order, user_id)` (`order_cancellation_service`) riconosce questi ordini (camera con `owner_user_id` diverso da `user_id`) ed è il punto unico della regola:
- cessione del biglietto (`can_transfer_order`): una camera ceduta non blocca più con "annulla o trasferisci la camera"; blocca solo una camera di cui chi cede il biglietto è ancora proprietario;
- annullamento self-service (`cancel_order_cascade` con `force=False`): chi ha ceduto la camera non può annullarne l'ordine (`RoomTransferredCannotCancelError`, sottoclasse di `TicketTransferredCannotCancelError`; `Order.can_be_cancelled` è `False`, nessun pulsante nella cronologia acquisti);
- cascata dal biglietto: annullando il biglietto di chi ha ceduto la camera (anche dallo staff, o dopo una cessione del biglietto) l'ordine della camera ceduta non viene trascinato nella cascata. La cancellazione della camera passa sempre dal suo flusso (proprietario attuale o staff), che parte dall'ordine camera stesso e non è filtrato.

Test: `test/test_room_transfer_detached_order.py`.

**Biglietto annullato da un ospite (dal 04/10/2026, v1.67.5).** Quando il biglietto di un utente viene annullato davvero (non la sola richiesta) e non ne ha altri attivi per l'evento, `release_rooms_after_ticket_cancelled` (chiamata da `cancel_order_cascade`) lo fa uscire dalle camere di altri in cui è ospite (`leave_room`, con avviso al proprietario) e chiude i suoi inviti pendenti per l'evento. La camera di cui è proprietario segue il flusso di annullamento già esistente.

**Conferme con modale (dal 03/10/2026, v1.60.0).** Nel modale "Gestisci la tua camera" le operazioni definitive non usano più il `confirm()` del browser ma modali Bootstrap (`_manage_modal.html`, logica in `event_rooms.html`, funzione `confirmViaModal`):
- cessione della camera (`#roomTransferConfirmModal`): stessa avvertenza della cessione biglietto ("Attenzione: operazione definitiva", nome del destinatario, definitiva una volta accettata, contatti staff);
- cancellazione della camera (`#roomCancelConfirmModal`): sempre "operazione definitiva e non annullabile"; se la camera è stata ricevuta per trasferimento aggiunge che l'importo della camera non viene restituito, solo le aggiunte pagate dal proprietario attuale dopo il trasferimento (`room_refundable_headroom`, con l'importo, o "nessun rimborso" se zero);
- riduzione notti / tipo più economico su camera ricevuta per trasferimento (`#roomTransferNoRefundModal`): operazione possibile, nessun rimborso. Il marcatore `#woRoomTransferInfo` (con `data-headroom`) nel contenuto del modale segue i refresh AJAX. Con nulla di rimborsabile il gate sulla preferenza di rimborso (`#roomRefundGateModal`) non viene mostrato. Dal 04/10/2026 (v1.67.4) la cancellazione di una camera pagata e non ceduta dice che l'importo verrà riaccreditato come credito residuo (`#roomCancelRefundBox`, da `data-room-refund-risk`); per una camera ceduta i modali dicono "Il costo della camera trasferita da un altro utente non verrà rimborsato". Ogni operazione riuscita nel modale mostra un avviso di conferma (`woShowRoomToast`, messaggio dal campo `message` della risposta JSON); cessione, cambio date e cambio tipo chiudono il modale.

---

## Cancellazione camera

Modellata con `RoomCancellationRequest`, ciclo di vita: `pending_staff_approval` → `approved` / `rejected` / `cancelled` (ritirata dal richiedente).

`_needs_staff_for_cancellation(room)` vale True con `cancellation_requires_staff`, con la soglia `modification_threshold_days` prima dell'evento, oppure (dalla v1.100.0, allineamento con biglietti, opzioni e gadget) quando è scaduta la finestra post-acquisto `post_purchase_modification_window_days` (default 15) misurata dal pagamento dell'ordine d'acquisto della camera (`_room_cancellation_window_expired`; camere senza ordine d'acquisto: nessuna finestra). Vale per sito e bot. Le guardie della richiesta sono in `room_cancellation_block_reason(room, user)` (route web); `owned_cancellable_room(user, event_id)` aggiunge pagamento in sospeso e finestra scaduta e decide le voci "Annulla camera" di "I tuoi Biglietti" e del menu "Il tuo evento" (vedi `README-IL-TUO-EVENTO.md`): dopo la finestra la voce sparisce e dal modale della camera resta la richiesta allo staff.

```
Proprietario richiede cancellazione (create_cancellation_request)
    → Se non serve staff (_needs_staff_for_cancellation=False): eseguita subito
    → Se serve staff: coda /admin/queue/room-requests → staff_decide_cancellation_request
```

`execute_cancellation` chiude tutti gli occupanti attivi (`status = 'removed'`), marca la camera `status = 'cancelled'` e annulla in cascata, tramite `cancel_pending_room_change_requests`, ogni richiesta di modifica data/tipo ancora in corso su quella camera: serve a evitare che un conguaglio pagato dopo la cancellazione finisca applicato a una camera che non esiste più (genera invece credito/coda rimborsi). Se l'ordine d'acquisto era `paid`/`pending_cancellation` viene finalizzato con `cancel_order_cascade(force=True)`, e se la camera era già stata inviata alla struttura parte automaticamente l'email di rettifica.

`cancel_pending_room_change_requests` deve essere richiamata da ogni punto che chiude una camera, non solo da `execute_cancellation`: la richiama anche `cancel_order_cascade` quando chiude le `EventRoom` discendenti (via `order_path`) di un biglietto/tessera annullato. È un percorso diverso dalla `RoomCancellationRequest` self-service, con lo stesso problema.

Finché una richiesta di cancellazione è `pending_staff_approval`, l'utente non può acquistare una seconda camera per lo stesso evento (`has_pending_room_cancellation`): altrimenti, in caso di rifiuto, si ritroverebbe con due camere.

---

## Modifica date e cambio tipologia

Due modelli paralleli, quasi identici nella forma, `RoomDateChangeRequest` (check-in/check-out) e `RoomTypeChangeRequest` (tipologia/posti letto), con lo stesso ciclo di vita: `pending_staff_approval` → (`pending_payment` solo per un aumento) → `executed` / `rejected` / `cancelled`.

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
- Per una riduzione il rimborso non blocca più nulla, a differenza del vecchio comportamento pre-Fase 7 (tracciato in `README-RIMBORSI.md`): una volta eseguita, la modifica è già effettiva e il credito netto risultante finisce in coda rimborsi come qualsiasi altro credito.
- Per un aumento, se l'importo residuo dopo il credito è zero, l'ordine viene finalizzato direttamente con transazione `"CREDIT-OFFSET"` (stesso pattern usato altrove nel gestionale per un ordine interamente pagato con credito residuo).
- Il cutoff (`modification_threshold_days`) per modifica date/tipo è un blocco totale sulla richiesta (`_date_change_blocked_by_cutoff`/`_type_change_blocked_by_cutoff`), diverso dal gate "solo approvazione staff" usato per trasferimento/cancellazione con la stessa soglia. Esiste un secondo cutoff indipendente, `EventRoomSettings.post_purchase_modification_window_days` (default 15, stesso pattern di `EventTicketSettings.post_purchase_modification_window_days` lato biglietti): conta i giorni dall'acquisto (non dall'evento) e, se scaduto, blocca specificamente l'esecuzione di una riduzione di data/tipo con l'errore "Sono trascorsi troppi giorni dall'acquisto: la riduzione non è più disponibile", indipendentemente da `modification_threshold_days`.
- Il ritiro di una richiesta ancora pending (`cancel_date_change_request`/`cancel_type_change_request`) annulla anche l'eventuale ordine di conguaglio `pending_payment` collegato e, se l'utente aveva già confermato l'uso del credito residuo su `choose_payment_method`, lo ripristina (`revert_credit_consumption`). Il credito non viene più consumato automaticamente alla sola creazione della richiesta, solo alla conferma esplicita dell'utente.
- Un cambio tipologia aggiorna anche i contatori di disponibilità stanze (`swap_room_type_availability`, solo per `booking_mode='internal'`): i contatori di vecchio e nuovo tipo si leggono con `FOR UPDATE` in ordine fisso (pool per id, poi tipi per id: `lock_type_change_counters`) e lo spostamento non verifica la capienza; la verifica, dove serve, la fa il chiamante sotto lo stesso lock (riduzioni, vedi sotto). Modifica della camera, credito della riduzione e contatori in un solo commit (v1.135.0).
- **Riduzione o differenza zero applicate senza conguaglio (v1.135.0, minore m7)**: alla richiesta (senza coda staff) o all'accettazione dello staff, `_advance_type_change_request(..., check_destination=True)` ricontrolla il nuovo tipo sul contatore letto con `FOR UPDATE` (`type_change_destination_available`, stessa regola pool-aware di `_room_type_qty_available`). Pieno: rollback, "Il tipo di camera richiesto non ha più posti disponibili.", nessuna richiesta creata (utente) o richiesta ancora in attesa (staff, avviso nella pagina di decisione, anche dal bot). `admin_execute_type_change` resta senza ricontrollo (overbooking consapevole).
- **Riserva del conguaglio di aumento (v1.135.0)**: la riserva di pagamento del conguaglio (`room_type_change`, "Paga ora", bonifico, ramo coperto dal credito) occupa il nuovo tipo: contatore del nuovo tipo +1 e, se il nuovo tipo è in un pool diverso, pool +1 (`type_change_destination` / `try_lock_order_rooms`); esaurito → "articoli non disponibili". Le righe incrementate restano registrate sulla richiesta (`RoomTypeChangeRequest.hold_counter_key`): il rilascio (annullamento, ritiro della richiesta, annullamento della camera, gateway non partito) decrementa quelle righe, e il pagamento le rilascia prima di spostare vecchio → nuovo dallo stato corrente, anche se nel frattempo è cambiato il pool di una tipologia o il tipo della camera. Vecchio e nuovo tipo nello stesso pool: nessuna riserva (`none`). Riserva scaduta: il cron annulla conguaglio e richiesta (Stripe/PayPal 15 minuti dopo la scadenza, Bonifico alla scadenza), l'utente tiene la camera originale e riceve un avviso dedicato. Il riconteggio annulla prima i conguagli a riserva scaduta e azzera le riserve scadute delle camere in attesa, poi conta. Dettagli in [`README-DISPONIBILITA.md`](README-DISPONIBILITA.md#conguagli-di-cambio-livello-e-di-tipo-camera-v11350).
- **Gate di capienza sul tipo di destinazione, self-service (bug reale corretto 2026-09-18)**: né `create_type_change_request` né `_apply_type_change`/`swap_room_type_availability` controllavano mai se il nuovo tipo avesse ancora posti liberi prima di applicare il cambio: un upgrade o un downgrade verso un tipo già sold-out veniva accettato, portando `quantity_booked` sopra `quantity_total` (overbooking reale osservato in produzione, "Doppia 11/10"). `create_type_change_request` ora rifiuta la richiesta (`_room_type_qty_available(event_id, new_room) <= 0`, pool-aware, stessa logica di `get_available_room_types`) con "Il tipo di camera richiesto non ha più posti disponibili."; il selettore self-service (`rooms/_manage_modal_body.html`) non mostra più affatto i tipi esauriti come opzione (prima erano visibili ma `disabled`). **Lo staff (`admin_execute_type_change`) resta senza blocco server-side**, per scelta esplicita del maintainer: l'overbooking deliberato (es. accordo diretto con la struttura per un posto extra) resta possibile, ma il selettore admin (`_admin_manage_modal_body.html`) mostra i tipi esauriti con l'etichetta "(esaurita)" e, alla selezione, imposta dinamicamente `data-confirm` sul form (`manage.html`, `initAdminModalDynamicHandlers`) così l'handler generico di submit mostra un avviso esplicito di overbooking prima di procedere (riusa il meccanismo `data-confirm`/`confirm()` già esistente per le azioni pericolose).
- **Stesso gate anche al momento del pagamento del conguaglio (bug reale corretto 2026-09-18)**: il controllo sopra vale solo al momento della richiesta. Per un upgrade, il cambio non è applicato subito: resta un ordine `pending_payment` (`order_kind='room_type_change'`) finché non viene pagato, e nel frattempo il tipo di destinazione può esaurirsi. `pay_order_retry` (`app/blueprints/portal/portal_checkout.py`, stesso punto che già rivalida biglietti/gadget/opzioni prima di contattare il gateway) ora rivalida anche questo caso via `_room_type_qty_available` e, se il tipo non ha più posti, instrada l'utente sulla stessa pagina "articoli non disponibili" già esistente (che rimuove la riga di conguaglio e annulla l'intero ordine di conguaglio via `cancel_order_cascade`, lasciando la camera al tipo attuale) invece di completare il pagamento. Il downgrade non ha questo problema: si applica sempre subito alla richiesta (`_apply_type_change`), nessuna finestra di attesa.

`finalize_date_change_payment(order)` / `finalize_type_change_payment(order)` sono i punti richiamati dal finalizzatore centrale dei pagamenti (`_finalize_successful_payment` in `app/blueprints/portal/portal_checkout.py`, vedi sezione Pagamenti in `CLAUDE.md`) quando l'ordine di conguaglio (`order_kind='room_date_change'`/`'room_type_change'`) viene marcato `paid`: applicano materialmente la modifica già validata.

---

## Azioni concorrenti sulla stessa camera

Doppio click, web e bot Telegram insieme o due membri dello staff possono agire sulla stessa camera nello stesso istante. Le azioni self-service e le decisioni staff in `room_occupancy_service.py` prendono un lock di riga sulla camera (`_lock_room`) e poi sulla richiesta (`_lock_row`), sempre in quest'ordine, e ricontrollano lo stato sotto lock:

- `create_invitation`, `create_ownership_transfer`: se esiste già un invito/trasferimento in corso equivalente lo restituiscono senza crearne un altro né notificare di nuovo.
- `create_cancellation_request`: se la camera è già stata cancellata o una richiesta è già in coda staff restituisce quella; la cancellazione (e il credito che genera) non viene eseguita due volte.
- `create_date_change_request`, `create_type_change_request`: i controlli sulle richieste concorrenti avvengono sotto lock.
- `respond_to_invitation`, `respond_to_ownership_transfer`, `staff_decide_*`, `leave_room`, `remove_occupant`: lo stato viene riletto sotto lock, la seconda richiesta trova l'azione già fatta.

`_lock_room` esegue un commit prima del `SELECT ... FOR UPDATE`: con MySQL in REPEATABLE READ le letture successive vedono così quanto salvato dalla richiesta concorrente, invece di uno snapshot precedente al lock.

## Blocchi e interruttori (self_service_locked, *_enabled_for_users)

Due livelli di blocco indipendenti:

| Livello | Campo | Effetto |
|---|---|---|
| Singola camera | `EventRoom.self_service_locked` | Lo staff blocca/sblocca (`admin_set_room_lock`) tutte le azioni self-service su QUELLA camera specifica |
| Intero evento, per tipo di azione | `EventRoomSettings.transfer_enabled_for_users` / `cancellation_enabled_for_users` / `date_change_enabled_for_users` / `type_change_enabled_for_users` | Se `False`, quell'azione è disattivata per gli utenti su TUTTO l'evento; lo staff può comunque eseguirla dagli strumenti admin (`feature_enabled_for_users` valuta solo il flag, il bypass staff è a carico del chiamante) |

Da non confondere con `*_requires_staff` (`transfer_requires_staff`, `cancellation_requires_staff`, `date_change_requires_staff`, `type_change_requires_staff`): questi non disattivano l'azione, la mettono solo in coda per l'approvazione dello staff invece di eseguirla subito.

**Stessi controlli su web e bot (dal 01/10/2026).** Il bot Telegram applica `self_service_locked` e i flag `*_enabled_for_users` anche a cambio date (`/data_in_`, `/data_out_`) e cambio tipo (`/tipo_`), oltre che a trasferimento, cancellazione ed espulsione. Inviti e richieste di adesione passano da due helper condivisi in `room_occupancy_service.py`:

| Helper | Controlli |
|---|---|
| `invite_block_reason(room, candidate)` | camera non bloccata, invitato diverso dal proprietario, biglietto pagato + tessera valida (`user_meets_room_requirements`), nessuna altra camera per l'evento, nessun invito/richiesta già pendente |
| `join_request_block_reason(room, user)` | camera attiva e non bloccata, `join_mode == 'public'`, posti liberi, biglietto + tessera, nessuna altra camera, nessuna richiesta già pendente |

`respond_to_invitation` ricontrolla all'accettazione blocco camera, biglietto e tessera (possono essere decaduti dopo l'invito). Se la camera non è più attiva (annullata dopo l'invito) rifiuta e chiude l'invito, senza toccare gli altri inviti dell'utente (dal 12/10/2026, v1.101.0: prima l'accettazione metteva l'ospite nella camera annullata e annullava l'invito valido di un'altra camera).

**Privacy.** `get_users_without_room(..., public_only=True)` è usato per gli elenchi mostrati ad altri partecipanti (pagina camere, bot `/trasferimento`): chi ha il profilo privato non compare, ma resta invitabile col numero tessera esatto. `search_invitable_users` confronta l'email solo per corrispondenza esatta, escapa i caratteri jolly LIKE e trova i profili privati solo per username esatto (etichetta = username, nessun avatar). Il numero tessera non si cerca, né intero né a pezzi, e non compare nei risultati (v1.141.1): provando una cifra alla volta si risaliva ai numeri degli altri utenti. Il nome camera (`custom_name`) passa da `safe_display_text`: `<`, `>`, `&` diventano ‹ › ＆, perché il nome finisce in messaggi Telegram HTML.

---

## Invio alla struttura e partita di giro (RoomPayment)

Ogni `EventRoom` ha `location_send_status` (`pending`/`sent`) e `location_sent_at`. L'invio effettivo avviene tramite `send_rooms_to_location(event_rooms)` (`app/services/inventory_service.py`): email + Excel di riepilogo alla struttura, poi marca le camere `sent` e aggiorna `EventRoomSettings.last_batch_sent_at` (qualunque invio, anche manuale, resetta il timer di `interval_days`). Se l'invio fallisce l'eccezione si propaga e nessuna camera resta marcata `sent`: restano `pending` per un tentativo successivo.

`EventRoomSettings.location_send_mode` governa quando scatta l'invio automatico: `None` (solo manuale), `immediate` (a ogni nuovo acquisto), `batch_count` (ogni N camere accumulate), `interval_days` (ogni N giorni da `location_send_interval_start_date`). A prescindere da questa impostazione c'è una rete di sicurezza legata a `modification_threshold_days`: quando mancano N giorni o meno all'evento, le camere attive ancora `pending` vengono inviate comunque, prima di guardare `batch_count`/`interval_days` (Task 6 di `run_super_cron` in `app/cron.py`).

Qualunque modifica dopo l'invio (trasferimento, cancellazione, cambio data/tipo) su una camera già `sent` genera automaticamente un'email di rettifica alla struttura (`send_room_transfer_rectification_email`, `send_room_cancellation_rectification_email`, `send_room_date_change_rectification_email`, `send_room_type_change_rectification_email`); se l'invio della rettifica fallisce l'operazione non si blocca, ma parte un alert Telegram allo staff.

### Registro dei pagamenti alla struttura (v1.146.0)

Il denaro di ogni camera è tracciato riga per riga in `RoomPayment` (`app/services/hotel_payment_service.py`). È il registro della partita di giro verso la struttura: la somma con segno delle righe di una camera (`room_balance(room)`) è quanto l'associazione deve all'hotel per quella camera.

| `kind` | Segno | Quando |
|---|---|---|
| `purchase` | + | Acquisto (`finalize_room_stay_order`), importo `order.total_amount` (camera + tassa di soggiorno) |
| `date_change` | + / − | Conguaglio pagato per notti in più; riduzione applicata per notti in meno |
| `type_change` | + / − | Conguaglio pagato per una camera più cara; riduzione applicata per una più economica |
| `cancellation` | − | Camera cancellata (`execute_cancellation` o cascata di `cancel_order_cascade`): porta a zero il saldo della camera |

- `record_room_payment(room, order, amount, kind)` aggiunge una riga `da_girare` senza commit. Importi arrotondati a zero non creano righe. La struttura è quella dell'evento o, se l'evento non ce l'ha, quella del tipo camera.
- Le righe negative registrano la differenza lorda di prezzo (limitata da `_cap_room_reduction_to_paid`), non il credito netto restituito all'utente: le commissioni trattenute restano all'associazione e l'hotel non ne è coinvolto.
- Un aumento applicato dallo staff senza ordine di conguaglio pagato non crea righe.
- Il totale "Incassi" delle statistiche camere (`compute_room_event_stats`) è la somma con segno delle righe: le camere cancellate non lo gonfiano più.
- La migrazione `e8a4c1f6b2d7` ricostruisce lo storico: righe per i cambi di date e tipo già eseguiti e riga `cancellation` per le camere cancellate con saldo aperto.

### Bonifici alla struttura (`room_hotel_transfers`)

Ogni bonifico all'hotel è una riga `RoomHotelTransfer` (evento, struttura, data, riferimento CRO, importo, autore). Le righe `RoomPayment` girate puntano al bonifico con `hotel_transfer_id` e passano a `status='girato'` con `girato_at`, `girato_reference` e `girato_by_user_id`. Una camera è "girata" se ha righe legate a un bonifico non annullato (`room_hotel_transfer(room)`, `is_room_paid_to_hotel(room)`).

- `mark_rooms_as_transferred(event, room_ids, transferred_on, reference, staff_user)` registra il bonifico. Tutto o niente. Blocca prima gli utenti degli ordini che può riportare a `paid` e poi le camere per id crescente, nello stesso ordine del rimborso dalla coda (utente → ordini → camera). Alza `HotelTransferError` per selezione vuota, data o riferimento mancanti, camere di un altro evento, non attive, già girate, con saldo zero o negativo, o di strutture diverse (un bonifico per struttura). Importo: somma dei saldi. Log `hotel_transfer_create` in `SystemLog`.
- Nella stessa transazione `_close_open_requests` chiude le richieste aperte della camera: cambi di date e tipo con i conguagli non pagati, richieste di cancellazione, passaggi di proprietà in attesa, annullamenti dell'ordine camera o del biglietto in attesa di rimborso (tornano `paid`). Dopo il commit nasconde le notifiche delle richieste chiuse e avvisa il proprietario (`room_paid_to_hotel_requests_closed`) e il destinatario di un passaggio di proprietà chiuso (`room_paid_to_hotel_transfer_closed`). `close_requests_for_paid_room(room, staff_user)` fa la stessa chiusura su una camera già girata.
- `cancel_hotel_transfer(transfer, admin_user, room_id=None)` è "Annulla girato", sull'intero bonifico o su una sola camera. Riporta le righe a `da_girare` e ricalcola l'importo; un bonifico rimasto senza righe girate prende `cancelled_at` e resta nello storico. Log `hotel_transfer_cancel` in `SystemLog`. Solo per chi ha `admin.all` (controllo nella route: `has_permission()` non basta, darebbe True a ogni slug).

### Pagina "Pagamenti alla struttura"

Route `/admin/events/<id>/rooms/hotel-payments` (`app/blueprints/admin/hotel_payments.py`), permesso `event.rooms.hotel_payments` (Admin e Direttivo), indipendente da `event.rooms.manage`. La voce compare nel menu Camere dell'editor evento solo per gli eventi con camere in gestione interna.

- Riepilogo (`event_hotel_summary(event)`): pagato dagli utenti, già girato, ancora da girare, costo aggiornato, differenza da integrare.
- Costo aggiornato (`updated_room_cost(room)`): prezzo per notte attuale del tipo camera × notti + posti della camera (`capacity`, non gli occupanti) × notti × tassa di soggiorno attuale della struttura. La differenza (costo aggiornato − pagato) è solo informativa: la integra l'associazione, agli utenti non si chiede nulla.
- Elenco delle camere attive: intestatario, tipo, date, notti, incassato, costo aggiornato, differenza, stato ("Da girare" o "Girata il … rif. …"). Caselle di selezione e "Segna come girate" (data del bonifico e riferimento obbligatori) → `POST .../hotel-payments/mark` → `mark_rooms_as_transferred`.
- Storico dei bonifici con importo bonificato (`original_amount`), camere comprese, autore e stato. Dopo "Annulla girato" su una camera, sotto l'importo compaiono la parte annullata e quella che resta girata. Il numero di camere è quello del bonifico registrato (log `hotel_transfer_create`), anche dopo un annullamento. "Annulla girato" sul bonifico o sulla singola camera (`POST /admin/hotel-transfers/<id>/cancel`, `room_id` opzionale), con conferma, visibile solo agli admin.

Scheda admin dell'utente: `hotel_paid_rooms_for_user(user)` (una query) restituisce le camere girate di cui l'utente è proprietario o il cui ordine d'acquisto è suo, anche dopo un passaggio di proprietà. Avviso "Camera pagata alla struttura il … (rif. …)" nell'intestazione della scheda e nella tab Camere.

### Blocchi dopo il girato

Una camera girata non si annulla e non cambia date né tipo, per nessuno. Il blocco sta nei servizi e vale per sito, bot, pannello admin e cron.

| Azione | Utente (sito, bot) | Staff |
|---|---|---|
| Annullamento camera | bloccato | bloccato |
| Annullamento del biglietto del proprietario (cascata sulla camera) | bloccato | bloccato |
| Cambio date, cambio tipo | bloccato | bloccato |
| Passaggio di proprietà | bloccato | permesso (`admin_execute_transfer`) |
| Inviti, rimozione ospiti, uscita di un ospite, impostazioni della camera | permesso | permesso |
| Annullamento del biglietto di un ospite | permesso | permesso |

- Testi: `hotel_paid_block_reason(room)` per l'utente (rimanda alla struttura, con telefono ed email da `hotel_contacts(room)` se presenti) e `hotel_paid_block_reason(room, staff=True)` per lo staff (data e riferimento del bonifico). I modali camera, utente e admin, mostrano il testo al posto dei moduli. Nel bot: stringhe `room_paid_to_hotel` e `room_paid_to_hotel_contacts`.
- `create_cancellation_request`, `create_ownership_transfer`, `create_date_change_request` e `create_type_change_request` controllano il girato sotto `_lock_room`. `execute_cancellation`, `_apply_date_change` e `_apply_type_change` alzano `RoomPaidToHotelCannotCancelError`. Rifiutano anche `admin_execute_cancellation`, `admin_execute_type_change`, `admin_execute_date_change`, l'approvazione staff di richieste aperte prima del girato e `admin_move_occupant` sull'ultimo occupante.
- Girato registrato dopo il commit di una richiesta ma prima della sua esecuzione (approvazione staff, esecuzione diretta dello staff, cancellazione o riduzione applicata subito alla richiesta dell'utente): `_reject_request_paid_to_hotel` chiude la richiesta come farebbe il girato (cancellazione respinta, cambio date o tipo annullato, motivo `PAID_TO_HOTEL_REASON`, avviso `room_paid_to_hotel_requests_closed` al proprietario) e chi ha agito riceve il messaggio del girato invece di un errore 500. `execute_cancellation` controlla il girato sotto `_lock_room`.
- `cancel_order_cascade`, con qualunque `force`: ordine camera pagato e biglietto del proprietario bloccati prima di qualsiasi modifica, con `RoomPaidToHotelCannotCancelError`. Il controllo segue anche le cascate annidate dell'annullamento della tessera (`_membership_dependent_orders`): annullare l'unica tessera del proprietario non cambia nulla.
- Cron Task 5: l'ordine scaduto del proprietario che annullerebbe la camera resta in attesa. Avviso allo staff una sola volta (chiave `cron:paid_to_hotel_skip:<order_id>` in cache per 30 giorni), poi solo log; se la cache non risponde l'avviso parte comunque.
- Storni e contestazioni dal gateway (`cancel_for_returned_funds`): ordini sospesi con `payment_hold_reason='refund_unresolved'`, nessun annullamento, avviso allo staff.
- Conguaglio pagato dopo il girato (ordine annullato alla chiusura della richiesta): la modifica non si applica, la riserva viene rilasciata, l'ordine risulta pagato, la richiesta si chiude e lo staff riceve un avviso.

Per annullare o modificare una camera girata un admin deve prima annullarne il girato.

---

## Testo "posti letto"

- `beds_label(n)` (`app/utils/formatting.py`, globale Jinja): `ngettext('un posto letto', '%(num)s posti letto', n)`, EN "one bed" / "N beds". Singolare in lettere, plurale con il numero.
- `beds_label_for(n, lang)`: stessa regola per i testi a lingua fissa (email alla struttura, notifiche staff it/en, bot Telegram).
- Frasi con il numero di posti: segnaposto `%(beds)s` riempito con `beds_label`. JS della pagina camere (`static/js/pages/event-rooms.js`): `woBedOne`/`woBedsMany`, valori dal JSON `wo-page-data` di `event_rooms.html`.
- `test/test_beds_label.py` segnala ogni "posti letto" con numero scritto a mano.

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
| `/rooms/hotel-payments`, `/rooms/hotel-payments/mark` | Pagamenti alla struttura e registrazione dei bonifici (permesso `event.rooms.hotel_payments`, vedi [Registro dei pagamenti alla struttura](#registro-dei-pagamenti-alla-struttura-v11460)) |

La coda cross-evento delle richieste in attesa di decisione staff (trasferimenti, cancellazioni, modifiche data/tipo) è `/admin/queue/room-requests` (stesso permesso `event.rooms.manage`), con le relative route di decisione `/queue/room-requests/<tipo>/<id>/decide`.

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
├── early_arrival_days / late_departure_days (default 2/2) - early e late arrival: giorni prima dell'inizio in cui si può arrivare e dopo la fine in cui si può ripartire (get_room_date_bounds; dalla v1.150.0, prima fissi a 2)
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
├── kind                         - 'purchase' | 'date_change' | 'type_change' | 'cancellation'
├── status                       - 'da_girare' | 'girato'
├── girato_at / girato_reference / girato_by_user_id
└── hotel_transfer_id → RoomHotelTransfer   - bonifico che l'ha girata (null se 'da_girare')

RoomHotelTransfer (room_hotel_transfers)
├── event_id → Event, location_id → EventLocation
├── transferred_on / reference / amount
├── original_amount                      - importo del bonifico, non cambia con "Annulla girato"
├── created_by_user_id → User, created_at
├── cancelled_at / cancelled_by_user_id   - "Annulla girato" dell'intero bonifico
└── payments → RoomPayment[]
```

---

## Funzioni chiave in `room_occupancy_service.py`

| Funzione | Cosa fa |
|---|---|
| `get_user_room_for_event(user, event_id)` | La `EventRoom` attiva (proprietario o occupante) dell'utente per l'evento, o None |
| `get_visible_rooms_for_event` / `get_rooms_with_free_slots` / `get_available_room_types` | Elenchi per le UI di ricerca camere/adesione/cambio tipo |
| `_room_type_qty_available(event_id, location_room)` | Posti residui di un singolo tipo (pool-aware) - gate di capienza in `create_type_change_request` |
| `search_invitable_users` / `get_users_without_room` / `find_user_by_id_member` | Ricerca utenti invitabili (esclude chi ha già una camera per l'evento) |
| `feature_enabled_for_users(room, feature)` | Legge il flag `EventRoomSettings.*_enabled_for_users` per una feature |
| `create_invitation` / `cancel_invitation` / `respond_to_invitation` | Ciclo di vita invito/richiesta di adesione |
| `leave_room` / `remove_occupant` | Uscita volontaria / rimozione di un ospite |
| `update_room_settings` | Aggiorna nome, join mode, visibilità della camera |
| `create_ownership_transfer` / `respond_to_ownership_transfer` / `execute_ownership_transfer` / `staff_decide_ownership_transfer` / `cancel_ownership_transfer` | Ciclo di vita completo del trasferimento proprietà |
| `create_cancellation_request` / `execute_cancellation` / `staff_decide_cancellation_request` / `cancel_cancellation_request` | Ciclo di vita completo della cancellazione camera |
| `cancel_pending_room_change_requests(room)` | Annulla/chiude in coda-rimborsi le richieste di modifica pendenti/eseguite quando una camera viene chiusa e chiude gli inviti/richieste di ingresso pending con le loro notifiche (`close_pending_invitations`, v1.101.0) - va richiamata da ogni punto che chiude una camera |
| `create_date_change_request` / `_advance_date_change_request` / `_apply_date_change` / `staff_decide_date_change_request` / `cancel_date_change_request` / `finalize_date_change_payment` | Ciclo di vita completo della modifica date |
| `create_type_change_request` / `_advance_type_change_request` / `_apply_type_change` / `staff_decide_type_change_request` / `cancel_type_change_request` / `finalize_type_change_payment` | Ciclo di vita completo del cambio tipologia |
| `compute_date_change_amount` / `compute_type_change_amount` | Anteprima del conguaglio senza creare alcuna richiesta (usate anche dal bot Telegram) |
| `admin_move_occupant` / `admin_set_room_lock` / `admin_execute_transfer` / `admin_execute_cancellation` / `admin_execute_type_change` / `admin_execute_date_change` / `admin_create_room_order` | Controparti staff delle azioni self-service, senza i vincoli lato utente (in `app/services/room_admin_service.py`) |
| `compute_room_calendar_grid` / `compute_room_event_stats` / `compute_room_events_comparison` | Dati per le viste admin Calendario/Statistiche/Confronto (in `app/services/room_stats_service.py`) |
| `get_current_active_rooms_for_user` | Prenotazioni camera correnti dell'utente su tutti i booking mode, usata da bot Telegram e dashboard |

### Funzioni chiave in `app/services/inventory_service.py` (self-service)

| Funzione | Quando chiamata | Cosa fa |
|---|---|---|
| `finalize_room_stay_order(order)` | Ordine `room_stay` marcato `paid` | Crea `EventRoom` + `EventRoomOccupant` (owner) + `RoomPayment`, invia email riepilogo con `.ics`, invio immediato alla struttura se configurato |
| `send_rooms_to_location(event_rooms)` | Batch/immediate/manuale | Invia email+Excel alla struttura, marca le camere `sent`, aggiorna `last_batch_sent_at` |
