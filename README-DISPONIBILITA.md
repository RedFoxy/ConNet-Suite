# Disponibilità, riserve e lista d'attesa

Regola di occupazione di biglietti, opzioni, gadget, camere e capienza evento (v1.71.0). Per le camere vedi anche [`README-STANZE.md`](README-STANZE.md). Per i gadget (giacenza di magazzino) vedi [`README-GADGET.md`](README-GADGET.md).

## Regola di occupazione

Un ordine occupa disponibilità solo se:

- è `paid`, oppure
- `status IN ('pending_payment', 'pending_membership')` **e** `hold_until > now` (riserva attiva).

Nessun altro ordine non pagato occupa nulla: `pending_approval`, `waiting_list`, Stripe/PayPal abbandonati, riserve scadute. `pending_membership` con riserva attiva occupa perché fa parte dell'albero di pagamento della tessera: conta soprattutto nel flusso `unified`, dove il figlio evento resta `pending_membership` mentre si paga la radice tessera e la riserva si prende sull'intero albero (radice + `get_payable_descendants`). Per le camere `pending_cancellation` resta incluso come prima.

Implementazione (`app/services/inventory_service.py`):

- `occupying_order_filter(now=None)`: predicato SQL unico, usato da capienza evento, biglietti (`get_tickets_availability_bulk`, `get_tickets_sold_count_bulk`), opzioni, gadget, catalogo POS, `recount_event_room_availability` e residuo di "Andamento vendite".
- `order_holds_inventory(order, now=None)`: stessa condizione in Python per il singolo ordine.
- `place_order_hold(orders, until)` (`app/services/order_hold_service.py`): imposta/estende la riserva su ordine e figli dell'albero (stessa scadenza); non accorcia mai una riserva più lunga.

Colonne `Order`: `hold_until` (ex `room_locked_until`), `approved_at`, `waitlist_promoted_at`. `created_at` non viene più sovrascritto alla promozione.

## Riserve per caso

| Caso | Riserva | Quando parte |
|------|---------|--------------|
| Bonifico | `TIMEOUT_WIRE` giorni di calendario | Alla creazione dell'ordine (`process_payment`): subito dopo il commit di creazione, con lock di riga ripreso e ricontrollo (`_hold_new_wire_order`), prima dell'email con le istruzioni; non nella stessa transazione. Da `choose_payment_method` passa da `pay_order_retry` |
| Stripe / PayPal | `PAYMENT_HOLD_MINUTES` minuti | A "Paga ora" (`pay_order_retry`, anche il primo redirect dopo il checkout) |
| Promosso dalla lista d'attesa | `WAITING_LIST_HOLD_HOURS` ore | Alla promozione; figli camera inclusi |
| Vendita POS in attesa | Scadenza della vendita (31 minuti) | Alla creazione della vendita |
| Ordine gratuito / coperto da credito | `PAYMENT_HOLD_MINUTES` minuti | Prima del commit di creazione, nella transazione con i lock di riga; la finalizzazione segue subito. Camere interne escluse: lock (contatori + `hold_until`) con `try_lock_order_rooms` prima della finalizzazione, anche per la camera "a posteriori" (`buy_room_confirm`) |
| `pending_approval` | Nessuna | - |

Se un promosso va poi su "Paga ora", la riserva non viene accorciata. Un promosso che sceglie Bonifico mantiene la riserva da promozione (`WAITING_LIST_HOLD_HOURS`): nessuna estensione a `created_at + TIMEOUT_WIRE`.

## Lock anti-overselling e lettura dell'occupazione (v1.135.0)

Il lock di riga sugli articoli (`lock_inventory_items` / `lock_inventory_keys`, `order_hold_service.py`) serializza i checkout sullo stesso tier, opzione, gadget o capienza evento. L'occupazione però è un aggregato sulle righe d'ordine letto con letture normali: in REPEATABLE READ è aggiornata solo se la transazione è partita **dopo** il lock (InnoDB fissa la fotografia alla prima lettura normale, non alla `SELECT ... FOR UPDATE`). Dal 02/10/2026 al 23/10/2026 la fotografia nasceva al caricamento di `current_user`, prima dell'attesa: due utenti diversi potevano ottenere entrambi l'ultimo posto. In più `Cart.clear()` faceva commit dentro `process_payment`, rilasciando i lock prima della riserva dell'ordine gratuito.

- Chiavi: `inventory_lock_keys(articoli)` → (eventi con `max_participants > 0`, tier, opzioni, gadget), id ordinati; si calcolano prima del rinnovo.
- Rinnovo: `lock_user_in_new_transaction(user_id, inventory_keys=...)` (`credit_service`): rollback, lock utente, poi i lock d'inventario come prime istruzioni; ogni lettura successiva vede i commit degli altri checkout. Se il carrello cambia tra la lettura delle chiavi e il lock, il token del carrello non coincide e si torna al riepilogo.
- Punti d'ingresso: `process_payment` (articoli del carrello), `_hold_new_wire_order` (dopo il commit di creazione Bonifico), `pay_order_retry` (sempre, articoli dell'albero), cassa POS (`_lock_and_check_availability`, cliente + articoli).
- `Cart.clear(commit=False)` nel checkout e in `buy_room_confirm`: ordine, carrello vuoto e riserva nella stessa transazione che tiene i lock.
- Ordine globale dei lock: utente → evento (capienza) → tier → opzioni → gadget → ordine radice → figli → pool/tipo camera. La promozione dalla lista d'attesa usa lo stesso ordine (evento, tutti i tier, ordine, camere) dopo un commit; cron e annullamenti staff non prendono lock d'inventario. Più contatori camera nella stessa transazione (cambio tipo): `lock_type_change_counters` li legge con `FOR UPDATE` in ordine fisso, pool per id crescente e poi tipi per id crescente, prima di modificarne qualcuno.
- Camere: la disponibilità è il contatore sulla riga bloccata (`EventRoomAvailability` / `EventRoomPoolAvailability` con `FOR UPDATE` e `populate_existing`), quindi già aggiornata a prescindere dalla fotografia.
- Webhook e ritorno PayPal con riserva scaduta prima della capture (`relock_for_expired_hold`, `order_hold_service`): commit (rilascia il lock sull'ordine), rinnovo con utente e articoli dell'albero, di nuovo l'ordine con `populate_existing` e ricontrollo dello stato, poi `ensure_payment_hold`. Stesso ordine dei lock di `pay_order_retry`.
- `pay_order_retry`, dopo il rinnovo: lock dell'ordine da pagare e ricontrollo `status == 'pending_payment'` (un webhook può averlo pagato durante l'attesa: nessuna sessione gateway); se l'albero è cambiato (chiavi diverse) si riparte con un redirect. L'alert "ALLARME SICUREZZA EXPLOIT" parte dopo il rollback, senza lock.
- Deadlock (1213) e attesa del lock scaduta (1205) in `pay_order_retry` e `choose_payment_method`: rollback, avviso "Operazione concorrente sullo stesso ordine, riprova tra qualche secondo." e ritorno al dettaglio ordine, senza 500 (`credit_service.is_lock_conflict`, stessa regola delle conferme staff). Conflitto dopo un commit intermedio della finalizzazione ("CREDIT-OFFSET"): alert allo staff e avviso "Il pagamento è stato registrato ma la finalizzazione non è stata completata…".
- Cassa POS: le regole della vendita (`_check_rules`: biglietto già posseduto, tessera, upgrade disponibile) si rivalutano dopo il rinnovo con cliente e articoli bloccati.
- Resta senza lock d'inventario l'approvazione staff (`order_fits_availability`, che decide solo `pending_payment` senza riserva o `waiting_list`: il posto si prende al pagamento).

## Conguagli di cambio livello e di tipo camera (v1.135.0)

Il conguaglio di un upgrade (`order_kind='ticket_tier_change'`, riga `tier_change_fee`) e di un cambio tipo camera (`order_kind='room_type_change'`, riga `room`) occupa la destinazione con la regola di occupazione: solo con riserva attiva (o pagato). La sorgente (biglietto o camera attuali) resta occupata fino al pagamento del conguaglio: durante la riserva risultano occupate entrambe. Prima la destinazione non era mai contata: due utenti potevano passare entrambi all'ultimo posto, e un conguaglio coperto dal credito veniva applicato senza alcun controllo.

Livello biglietto:

- `_occupied_qty_by_ticket` (stessa istruzione SQL, `UNION ALL`) conta +1 sul livello di destinazione (`OrderModificationRequest.to_ticket_id`) per ogni richiesta `pending_payment` il cui ordine di conguaglio occupa (`occupying_order_filter`: riserva attiva, o pagato con il cambio non ancora applicato). Applicato il cambio (`_apply_tier_change`) la richiesta è `executed` e il biglietto stesso è sulla destinazione: un solo conteggio, sorgente liberata nello stesso commit. Vale per disponibilità, "venduti" del tab biglietti e anteprime del cambio livello.
- Capienza evento invariata (il cambio avviene nello stesso evento).
- `inventory_lock_keys`: per le righe `tier_change_fee` blocca il livello di destinazione (e l'evento, se ha capienza).
- `find_unavailable_items`: con riserva attiva il conguaglio è già contato (`remaining < 0` = "anche contando me si sfora"), senza riserva si sottrae il suo posto.

Tipo camera (camere interne; la disponibilità è il contatore):

- `type_change_destination(order)` (`inventory_service`): alla presa la riserva occupa il "lato nuovo" dello spostamento dei contatori, cioè contatore del nuovo tipo +1 e, se il nuovo tipo è in un pool diverso da quello del vecchio, pool +1. Vecchio e nuovo tipo nello stesso pool: nessuna riserva (il totale condiviso non cambia al pagamento).
- Righe incrementate registrate sulla richiesta (`RoomTypeChangeRequest.hold_counter_key`: `room:<id>`, più `;pool:<id>` se è stato incrementato anche il pool, `none` se stesso pool). `type_change_reserved_rows(order)` le restituisce per la riserva in corso (anche scaduta); rilascio e pagamento usano quelle e non ricalcolano tipo e pool dallo stato corrente, che può essere cambiato nel frattempo (tipo della camera, pool delle tipologie, `booking_mode`). Righe senza valore (riserve prese prima della colonna): calcolo dallo stato corrente come prima.
- `try_lock_order_rooms` incrementa e registra, `unlock_order_rooms` / `release_order_rooms` / `release_type_change_reservation` decrementano le righe registrate e azzerano `hold_until` e `hold_counter_key` (stessa invariante delle camere: `hold_until` valorizzato ⇔ contatori incrementati). Rilascio anche in `cancel_type_change_request` e `cancel_pending_room_change_requests`.
- Riserva scaduta: il cron annulla conguaglio e richiesta (vedi sotto). Fino ad allora resta contata.
- Pagamento: `_finalize_successful_payment` legge le righe riservate prima di azzerare `hold_until`; `_apply_type_change` rilascia quelle righe e poi `swap_room_type_availability` sposta vecchio → nuovo dallo stato corrente, tutto in un solo commit. Stato invariato: stesso risultato di prima (vecchio −1, nuovo contato una volta).
- `find_unavailable_items`: con riserva presa (anche scaduta, contatori ancora incrementati) il controllo è sul residuo non arrotondato a zero (`room_type_remaining_raw`); senza riserva o nello stesso pool, residuo − 1 come prima. Esaurito → flusso "articoli non disponibili", come prima. Di conseguenza `tree_needs_overbooking_confirm` non chiede più "Conferma comunque" per un bonifico di cambio tipo a riserva scaduta quando il nuovo tipo è pieno solo per merito della sua riserva.
- `recount_event_room_availability`: prima rilascia le riserve scadute (conguagli di cambio tipo annullati come dal cron; camere `room_stay` in attesa con riserva azzerata, ordine bloccato e ricontrollato), poi conta con l'invariante (`hold_until` valorizzato) e riallinea `hold_counter_key` delle riserve contate.
- Migrazione dati `d5f9b3c7e1a4`: i conguagli già in attesa con `hold_until` valorizzato al deploy vengono contati sul nuovo tipo (il codice precedente non incrementava). Migrazione `e8b2d4f6a1c3`: colonna `hold_counter_key`, valorizzata per le riserve già prese con lo stesso filtro.

### Riserva scaduta del cambio tipo camera

Decisione del maintainer (23/10/2026): un conguaglio `room_type_change` con la riserva presa e scaduta (`hold_until` passato) viene annullato dal cron, Task 5, prima del giro generale (`cancel_expired_type_change_holds`, `order_cancellation_service`). Ogni ordine in una transazione propria: lock di riga e ricontrollo di stato e scadenza, `cancel_order_cascade` (riserva rilasciata sulle righe registrate, richiesta `cancelled`, credito applicato restituito), poi l'avviso all'utente (email, notifica in-app, Telegram) con un testo dedicato: richiesta di cambio tipo annullata perché il pagamento non è stato completato entro il tempo di riserva, camera attuale invariata, credito eventualmente usato tornato disponibile (`send_order_cancelled_user_email(..., detail_text=...)`; gli avvisi degli altri annullamenti non cambiano). L'utente tiene la camera originale. Motivo salvato: "Annullato automaticamente: riserva del cambio tipo camera scaduta senza pagamento."

- Stripe/PayPal: la riserva dura `PAYMENT_HOLD_MINUTES` da "Paga ora"; un pagamento abbandonato non tiene più il nuovo tipo fino al `TIMEOUT_STRIPE/PAYPAL`. L'annullamento parte solo 15 minuti dopo la scadenza della riserva (`TYPE_CHANGE_HOLD_GATEWAY_GRACE`, `type_change_hold_cancel_deadline`): la sessione Stripe scade con la riserva, e il webhook di un pagamento completato all'ultimo secondo può arrivare dopo. Nel margine la riserva resta contata e un nuovo "Paga ora" la riprende.
- Bonifico: la riserva scade a `created_at + TIMEOUT_WIRE` (`wire_hold_until`), cioè al timeout del metodo: stesso momento di prima, senza margine.
- Conguaglio senza riserva ("Paga ora" mai premuto): non occupa, vale il `TIMEOUT_*` del metodo come per gli altri ordini.
- Un ordine annullato qui non è più `pending_payment`: il giro generale del Task 5 non lo rivede (nessun doppio annullamento né doppio avviso). Vendite in cassa escluse (Task 5b).
- Lo stesso annullamento, con lo stesso margine, parte dal riconteggio camere dell'evento.
- GDPR: l'anonimizzazione è bloccata con ordini non finalizzati o richieste di cambio tipo in corso, quindi non incontra riserve da rilasciare.

Punti d'ingresso (rinnovo con utente + articoli dell'albero, poi riserva con ricontrollo):

| Punto | Comportamento |
|-------|---------------|
| `pay_order_retry` (Stripe/PayPal/Bonifico) | Chiavi con la destinazione; `place_order_hold` la riserva |
| `choose_payment_method`, ramo coperto dal credito (anche il credito prenotato legacy) | Rinnovo sempre nel POST; `place_order_hold` prima del consumo del credito; esaurito → "articoli non disponibili", nessun credito consumato |
| `process_payment`, accessori agganciati a un conguaglio in attesa, coperti | Chiavi del carrello + destinazione del conguaglio; riserva con `place_order_hold`; esaurito → "articoli non disponibili" (ordini creati, carrello svuotato) |
| Bonifico (`_hold_new_wire_order`) | Chiavi con la destinazione |
| Webhook / ritorno PayPal a riserva scaduta | `relock_for_expired_hold` |
| Cassa POS, upgrade | Livello di destinazione bloccato nel rinnovo, regole rivalutate dopo; richiesta, conguaglio e riserva della vendita (`POS_STALE_MINUTES`) nel commit unico della vendita (`request_tier_change` / `_advance_tier_change_request` senza commit interni in `pos_mode`): i lock del rinnovo restano fino a quel commit |
| Conferma staff di un bonifico a riserva scaduta | `tree_needs_overbooking_confirm` considera anche le righe `tier_change_fee` e `room` dei conguagli: con destinazione esaurita serve "Conferma comunque" |

La creazione della richiesta e l'approvazione staff dell'upgrade non occupano (il conguaglio nasce `pending_payment` senza riserva, come un ordine prima di "Paga ora"): il controllo `get_available_tier_targets` / `_room_type_qty_available` vede però le riserve degli altri.

### Downgrade di livello e riduzione di tipo camera

Si applicano senza conguaglio, nel momento dell'accettazione dello staff (se l'evento la richiede) o della richiesta (se applicati subito). La destinazione si blocca in quel momento:

- Livello: `request_tier_change` (downgrade senza coda staff, anche azione diretta dello staff) e `staff_decide_order_modification_request` (accettazione di un downgrade) aprono una transazione nuova con il titolare del biglietto e il livello di destinazione bloccati (`lock_user_in_new_transaction(owner_id, inventory_keys=...)`) prima della validazione; richiesta e cambio si salvano nel commit di `_apply_tier_change`, con i lock ancora tenuti. Un checkout concorrente sull'ultimo posto del livello attende e trova il livello esaurito. Livello esaurito: messaggi esistenti ("Il tier selezionato non è disponibile." all'utente, "Il tier richiesto non è più selezionabile…" allo staff), richiesta invariata.
- Tipo camera: riduzione o differenza zero, richiesta dall'utente o accettata dallo staff (`_advance_type_change_request(..., check_destination=True)`): dopo le modifiche (flush) i contatori di vecchio e nuovo tipo si leggono con `FOR UPDATE` (`type_change_destination_available`) e, con nuovo tipo pieno, rollback di tutto e messaggio esistente "Il tipo di camera richiesto non ha più posti disponibili." (all'utente nessuna richiesta creata; allo staff avviso nella pagina di decisione, richiesta ancora in attesa). Modifiche, credito della riduzione e spostamento dei contatori in un solo commit.
- L'esecuzione diretta del cambio tipo da admin (`admin_execute_type_change`) resta un overbooking consapevole: nessun ricontrollo.

## Conferma "articoli non disponibili" a dovuto zero (v1.135.0)

`payment_confirm_unavailable_removal`: tolte le righe esaurite, se l'albero residuo non deve nulla (credito/sconto), prima della finalizzazione "FREE-ORDER" (`_close_covered_tree`): rinnovo con utente e articoli dell'albero residuo, ordine ribloccato e ricontrollato, rivalidazione del credito, poi `place_order_hold` (articoli e camere). Articoli rimasti esauriti nel frattempo → di nuovo "articoli non disponibili"; camera esaurita → annullamento come prima. Prima si riprendevano solo le camere: un biglietto preso da altri mentre l'utente leggeva la pagina veniva venduto due volte.

Livello di un upgrade esaurito con accessori agganciati: il conguaglio svuotato si annulla e gli accessori tornano figli del biglietto. Se restano a dovuto zero (coperti dal credito) si chiudono subito con lo stesso percorso e l'utente arriva sul dettaglio dell'ordine pagato, con l'avviso "…Gli accessori scelti erano già coperti dal credito residuo e sono stati confermati." Prima il redirect al loro "Paga ora" finiva nel ramo "ALLARME SICUREZZA EXPLOIT" (alert falso allo staff, errore all'utente, accessori annullati dal cron). Con un dovuto residuo: "Paga ora" degli accessori come prima.

## "Paga ora" e ricontrollo

`pay_order_retry` è l'unico ingresso verso il gateway:

1. `place_order_hold(albero, scadenza)` su radice + figli pagabili: prende il lock di riga sugli articoli, blocca le camere interne (`try_lock_order_rooms(..., commit=False)`, senza commit intermedi), scrive la riserva (scadenza: `now + PAYMENT_HOLD_MINUTES`; Bonifico non promosso: `created_at + TIMEOUT_WIRE`);
2. ricontrollo disponibilità **contando la riserva appena messa** (`find_unavailable_items`: `remaining < 0` = "anche contando me, si sfora"); se manca qualcosa la riserva viene ripristinata e si va al flusso `payment_unavailable_items`; camera esaurita: annullamento;
3. creazione sessione Stripe / ordine PayPal; se il gateway non parte, `release_order_hold` ripristina le riserve precedenti.

### Stripe

La sessione Checkout è creata con `expires_at = hold_until` (minimo 30 minuti, vincolo Stripe). Un pagamento completato è quindi sempre avvenuto a riserva attiva. Webhook o redirect in ritardo, per una sessione pagata prima della scadenza, finalizzano normalmente: nessun ricontrollo in finalizzazione. L'annullamento dal form Stripe (`payment_stripe_cancel`) **non** libera la riserva: scade con la sessione.

### PayPal

Prima della capture, se `order_holds_inventory(order)` è False, la disponibilità viene ricontrollata sotto lock. Se manca qualcosa la capture non parte, l'utente va a `payment_unavailable_items` e non viene addebitato (camera esaurita: annullamento come in `pay_order_retry`). Se disponibile la riserva viene rinnovata e si procede. Il ricontrollo è presente sia nel ritorno browser (`payment_paypal_return`) sia nel webhook `CHECKOUT.ORDER.APPROVED`.

Annullamento dal form PayPal (`payment_paypal_cancel`), ritorno con pagamento non riuscito e webhook `PAYMENT.CAPTURE.DENIED` **non** liberano la riserva (come per Stripe): sbloccare le camere spezzava gli alberi promossi dalla lista d'attesa (figlio camera senza riserva, annullato da solo dal cron) e le riserve Bonifico. La riserva scade da sola; una capture successiva a riserva scaduta ricontrolla la disponibilità.

`_finalize_successful_payment` azzera `hold_until` (l'ordine `paid` occupa per stato).

## Approvazione staff e lista d'attesa

- Eventi con `requires_approval`: l'ordine va sempre in `pending_approval`, anche a evento pieno. Gli eventi senza approvazione mantengono "pieno → `waiting_list`" (`SOLD_OUT_BEHAVIOR = 2`).
- Approvazione (`approve_membership` e gli altri punti che portano `pending_approval` → `pending_payment`): `approved_at = now`; i figli `pending_approval` seguono il padre. Con posto disponibile: `pending_payment` senza riserva + notifica `membership_approved`. A evento pieno: `waiting_list` + notifica `membership_approved_waitlist` (solo in-app). Con posto disponibile ma ordini già in `waiting_list` per l'evento: l'approvato va in `waiting_list` (in coda per `approved_at`) e si chiama `promote_waiting_list`; i promossi ricevono `notify_waiting_list_promoted`, l'approvato riceve `membership_approved` se promosso, altrimenti `membership_approved_waitlist`.
- Coda: `ORDER BY COALESCE(approved_at, created_at), id` (data di approvazione negli eventi con approvazione, ordine di arrivo negli altri).
- `promote_waiting_list(event_id)` (`order_hold_service.py`): promuove in coda finché ci sono posti, secondo il solo controllo delle righe biglietto (tier + capienza evento); ogni ordine in una transazione propria con lock di riga su `Event` ed `EventTicket`, disponibilità ricalcolata sotto lock. Il promosso: `pending_payment`, `waitlist_promoted_at = now`, riserva `WAITING_LIST_HOLD_HOURS` su ordine e figli camera (via `place_order_hold`), nota admin, `notify_waiting_list_promoted`. La riserva conta subito, quindi la promozione successiva la vede. Evento con `max_participants` senza posti residui: uscita immediata, prima di valutare la coda (anche a ogni giro).
- Chiamata da `cancel_order_cascade`, dal cron (Task 5c) e dall'approvazione con coda non vuota. `cancel_order_cascade` la chiama solo per gli ordini con biglietto (`Order.has_event_ticket`, v1.83.0): annullare una donazione storica (`standard` con evento, senza riga biglietto), un conguaglio o un ordine solo accessori non promuove nessuno.

### Cron (`run_super_cron`)

- Task 5: annulla gli ordini scaduti. Prima i conguagli di cambio tipo camera con riserva scaduta (`cancel_expired_type_change_holds`, v1.135.0). Per gli ordini con `waitlist_promoted_at` la scadenza è `hold_until` (motivo "Riserva da lista d'attesa scaduta"); Bonifico `created_at + TIMEOUT_WIRE`; Stripe/PayPal `created_at + TIMEOUT_STRIPE/PAYPAL` (solo pulizia, non bloccano più nulla).
- Task 5c: per ogni evento futuro con ordini `waiting_list`, `promote_waiting_list`. Copre i posti liberati da riserve scadute che non passano da `cancel_order_cascade`.
- Solleciti: per i promossi partono da `waitlist_promoted_at`; un solo sollecito entro 6 ore dalla fine della riserva, con testo dedicato (scadenza della riserva invece dei giorni).

## Staff: conferma pagamento

Guardia anti-overbooking `tree_needs_overbooking_confirm(order)` (`order_hold_service.py`) sull'albero che `_finalize_successful_payment` segna pagato (radice + `get_payable_descendants`): vera se almeno un nodo non ha riserva attiva e, contandolo, una riga biglietto sfora tier o capienza, o la destinazione di un conguaglio di cambio livello/tipo camera è esaurita (v1.135.0). Il controllo sulla sola radice non basta: nel flusso `unified` la radice è l'ordine tessera, senza biglietti.

- `confirm_payment` (dettaglio ordine): con guardia attiva richiede la conferma esplicita "Conferma comunque" (`confirm_overbooking=1`: overbooking consapevole); la spunta compare solo in quel caso.
- `finance.approve_payment` ("Conferma bonifico" in coda bonifici e dashboard): con guardia attiva non finalizza, mostra l'avviso e rimanda al dettaglio ordine, dove c'è la spunta (lock di riga rilasciato con commit).

Il pannello mostra l'avviso "riserva scaduta". Il dettaglio ordine mostra `approved_at`, `waitlist_promoted_at`, `hold_until`.

## Impostazioni

| Chiave | Default | Vincoli | Significato |
|--------|---------|---------|-------------|
| `PAYMENT_HOLD_MINUTES` | 30 | 30..1440 | Minuti di riserva a "Paga ora" (Stripe/PayPal); 1440 = limite Stripe |
| `WAITING_LIST_HOLD_HOURS` | 24 | ≥ 1 | Ore di riserva al promosso |
| `TIMEOUT_WIRE` | 7 | - | Giorni di riserva e di timeout del Bonifico |
| `TIMEOUT_STRIPE` / `TIMEOUT_PAYPAL` | 3 | - | Solo solleciti e pulizia ordini abbandonati |

Seed in `init-setup.py:seed_settings` (riusata da `upgrade-db.py`); validazione in `admin/settings.py`. `ROOM_LOCK_TIMEOUT` è rimossa da `config.py` e `.env.example` (innocuo se resta nel `.env`).

## Concorrenza

| Caso | Comportamento |
|------|---------------|
| Due "Paga ora" sull'ultimo posto (anche di utenti diversi) | Il lock di riga, preso nel rinnovo della transazione, serializza: uno ottiene la riserva, l'altro "articoli non disponibili" (v1.135.0; prima entrambi) |
| Due checkout di utenti diversi sull'ultimo posto | Il secondo attende il lock e vede l'ordine del primo: messaggio di esaurito (o lista d'attesa con `SOLD_OUT_BEHAVIOR = 2`) |
| Riserva Stripe scade mentre l'utente è sul form | La sessione scade insieme: Stripe rifiuta; l'utente torna a "Paga ora" e la disponibilità è ricontrollata |
| Webhook Stripe in ritardo dopo `hold_until` | Finalizza (pagamento avvenuto entro la sessione) |
| PayPal approvato dopo la scadenza della riserva | Ricontrollo prima della capture; nessun addebito se esaurito |
| Task 5c e annullamento promuovono insieme | Lock di riga su `Event`/`EventTicket` e ricalcolo sotto lock |
| Bonifico confermato dallo staff dopo la scadenza | Avviso "riserva scaduta"; se esaurito serve la conferma esplicita (dettaglio ordine; "Conferma bonifico" rimanda lì) |

## Migrazione `f1b4c8e2a6d0`

1. Aggiunge `hold_until`, `approved_at`, `waitlist_promoted_at`.
2. Copia `room_locked_until` in `hold_until`.
3. Bonifici `pending_payment` già in corso: `hold_until = created_at + TIMEOUT_WIRE` giorni (letto da `app_settings`, default 7), esclusi gli ordini con camera interna mai bloccata (contatori non incrementati).
4. Discendenti dei Bonifico riservati al punto 3 (`status IN ('pending_payment', 'pending_membership')`: figlio evento `unified` con `payment_method` NULL, camere `room_stay`, conguagli): stessa `hold_until` della radice, con la stessa esclusione delle camere interne mai bloccate. Discendenti trovati per prefisso di `order_path`, quindi a qualsiasi profondità (radice → figli → nipoti) con un solo `UPDATE` multi-tabella (self-join, compatibile MySQL/MariaDB).
5. Rimuove `room_locked_until`.

Gli ordini Stripe/PayPal già in attesa al deploy smettono di occupare (voluto).

## Deploy

`python upgrade-db.py` (migrazione + seed delle due impostazioni), poi ricreare `connet_web` **e** `connet_worker` (il cron gira nel worker).

v1.135.0: migrazione dati `d5f9b3c7e1a4` (riserve dei cambi tipo camera già prese) e migrazione `e8b2d4f6a1c3` (colonna `room_type_change_requests.hold_counter_key`, valorizzata per le stesse riserve), applicate da `upgrade-db.py` prima del riavvio dei container. Prima del deploy, in sola lettura: `SELECT COUNT(*) FROM orders WHERE order_kind='room_type_change' AND status IN ('pending_payment','pending_membership') AND hold_until IS NOT NULL` per sapere quanti conguagli allineano. Al primo giro del cron dopo il deploy i conguagli di cambio tipo con riserva già scaduta vengono annullati (con avviso all'utente).
