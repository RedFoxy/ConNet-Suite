# Cessione biglietto tra utenti

*[Read in English](README-TICKET-TRANSFER_EN.md)*

Trasferimento dell'intestatario di un ordine "biglietto puro" già pagato da un utente A a un
altro utente B già registrato sul portale. Nessuno scambio di denaro passa dalla piattaforma.

Codice: `app/ticket_transfer_service.py`, `app/blueprints/portal/portal_tickets.py` (7 route, incluso
`transfer_ticket_search_live` per l'autocomplete del destinatario),
`app/blueprints/admin/dashboard.py` (2 route + card dashboard, `admin/queues/ticket_transfers.html`
con link diretti a ordine/profili), modello `TicketOwnershipTransfer` (`app/models/order.py`,
insieme a `Order.was_ticket_transferred`/`Order.completed_ticket_transfer`), task cron 10
(`app/cron.py`). L'interazione con l'annullamento ordine sta in
`app/services/order_cancellation_service.py` (`TicketTransferredCannotCancelError`) e
`app/services/credit_service.py` (`revert_credit_consumption`/`reverse_order_cancellation_credit`).

## Prerequisiti lato mittente (`can_transfer_order`)

Tutti obbligatori, rivalutati sia alla creazione della richiesta sia all'esecuzione:

- cessione attiva per quell'evento (`EventTicketSettings.ticket_transfer_enabled`, default
  `True` quando l'evento non ha ancora una riga di impostazioni);
- l'ordine appartiene al richiedente;
- `order.status == 'paid'`;
- `order.checked_in_at` nullo (check-in non ancora effettuato);
- evento esistente e non ancora iniziato (`datetime.utcnow() < event.start_date`);
- nessuna riga non annullata con `item_type` in `BLOCKING_ITEM_TYPES`
  (`room`, `membership`, `extra_badge_fee`, `donation`, `gadget`, `bundle_gadget`, `variant`,
  `bartoken`, `option`; le opzioni dal 03/10/2026, v1.60.0). Le righe `is_ticket_bundle=True`
  (gadget incluso nel tier, non scelto dall'utente) non bloccano;
- nessun `Order` figlio attivo con `order_kind` in `ROOM_BLOCKING_ORDER_KINDS`
  (`room_stay`, `room_type_change`, `room_date_change`) o in `ACCESSORY_BLOCKING_ORDER_KINDS`
  (`extra_badge_fee`), verificato su `get_order_descendants(order)`. Bug reale corretto il
  2026-09-18: la camera non è mai un `OrderItem` sull'ordine biglietto, nemmeno se acquistata
  nello stesso checkout (`_create_room_stay_child_order` crea sempre un `Order` figlio separato).
  Il solo controllo su `BLOCKING_ITEM_TYPES` non poteva quindi intercettarla, e si potevano
  trasferire biglietti con camera o gadget post-acquisto ancora attivi collegati;
- chi cede non è in una camera dell'evento (dal 03/10/2026, v1.60.0), né come proprietario
  né come ospite attivo (`get_user_room_for_event`): se è ospite deve prima lasciarla. Bug reale:
  dopo la cessione il vecchio intestatario restava ospite nella camera di un altro senza
  biglietto. Una camera ceduta a un altro utente non blocca più
  (`room_order_detached_from`, v1.59.2, vedi README-STANZE.md);
- nessun'altra richiesta di cessione non terminale già aperta sullo stesso ordine.

Email di conferma della cessione eseguita (`send_ticket_transfer_executed_email`, template `email/ticket_transfer_executed.html`, dal 04/10/2026 v1.67.1): va a chi riceve e a chi cede, con evento, date, luogo, tier, gadget inclusi nel tier (`_ticket_transfer_details`), numero d'ordine e da/a. A chi riceve arrivano anche i link al riepilogo e al download del biglietto.

Quando la cessione è bloccata, `transfer_block_actions(order, user)` (dal 03/10/2026, v1.61.0) aggiunge sotto il messaggio un pulsante per ogni elemento da annullare: camera (pagina camere dell'evento), opzioni/gadget sull'ordine biglietto (pagina evento, `SELF_REMOVABLE_ITEM_TYPES`), acquisti accessori successivi (`extra_badge_fee`, pagina dell'ordine specifico), contatti staff solo per tessera/donazione sull'ordine biglietto (il supplemento badge ha "Gestisci i badge").

Richieste concorrenti (v1.144.0): `transfer_ticket_create` prende il lock sull'ordine
(`lock_order`) prima dei controlli, come il bot, così due richieste insieme non aprono due
proposte. `cancel_ticket_transfer(transfer)` ritorna `(ok, errore)`: rilegge la proposta con
lock e la annulla solo se è ancora in attesa. Se chi riceve ha appena accettato, la cessione
resta eseguita e `transfer_ticket_cancel` mostra l'errore.

Altri rimandi:

- inviata la richiesta di cessione (`transfer_ticket_create`), chi cede torna alla home;
- la pagina "Il tuo evento" senza un biglietto attivo rimanda all'elenco eventi (`get_current_ticket_order`);
- la pagina delle proposte ricevute (`transfers_received`) senza proposte in attesa rimanda alla home;
- la pagina di cessione, come download biglietto, badge e sondaggio, su un ordine annullato o non pagato rimanda alla home;
- la pagina camere senza biglietto o tessera valida rimanda alla home invece di dare 404.

Il messaggio per camera posseduta od occupata è unico (`room_block_message`) e viene controllato prima di opzioni/gadget.

Badge aggiuntivi a pagamento (dal 03/10/2026, v1.66.0): messaggio dedicato e pulsante "Gestisci i badge" verso la pagina Badge, dove eliminarli li rimborsa come le opzioni (`release_extra_badge_fee`).

Opzioni e gadget (dal 03/10/2026, v1.62.0): il pulsante "Annulla opzioni e gadget" apre la pagina `portal_tickets.manage_addons` con `?transfer=1`, che mostra solo opzioni e gadget acquistati col biglietto (opzioni da deselezionare, gadget con quantità 0..acquistata e "Rimuovi"). Le voci rimovibili in autonomia (`addon_self_removable`: riduzione attiva per l'evento e finestra aperta) seguono le regole normali. Le altre, solo in modalità cessione, diventano richieste in coda staff (`for_transfer=True`: ignora impostazione e finestra, sempre con approvazione); fuori dalla cessione sono in sola lettura. Se tutte le richieste sono in coda, la pagina di cessione mostra "in attesa dello staff". La stessa pagina si raggiunge anche dal dettaglio ordine.

**Nessun rimborso su quanto pagato prima della cessione (dal 03/10/2026, v1.60.1).** Vale come per le camere cedute: annullare o ridurre qualcosa di un biglietto ceduto (opzioni, gadget, downgrade di tier, conguagli e accessori creati prima della cessione) non genera credito per nessuno, anche se a farlo è lo staff. `order_reduction_headroom` su un ordine con `completed_ticket_transfer` conta solo gli upgrade di tier pagati dall'intestatario attuale dopo la cessione, meno le riduzioni già ottenute da allora (`_transferred_order_reduction_headroom`). `issue_order_reduction_credit` non libera mai il `credit_applied` di chi ha ceduto, e `cancel_order_cascade` salta il credito per i figli creati prima della cessione (`_paid_before_ticket_transfer`). Dal 04/10/2026 (v1.67.1) in caso di annullamento non viene restituito nemmeno il credito residuo usato per pagare un biglietto o una camera ceduti: `cancel_order_cascade` salta `revert_credit_consumption` per gli ordini ceduti (regola: ciò che è ceduto non si rimborsa mai, in nessuna forma). Il nuovo intestatario vede solo i propri ordini figli (`get_owned_descendants`: dettaglio ordine, causale, cambio metodo di pagamento). Test: `test/test_transferred_ticket_no_refund.py`.

## Prerequisiti lato destinatario (`can_receive_transfer`)

- non coincide con l'intestatario attuale;
- non possiede già un ordine `paid` con una riga `ticket` non annullata per lo stesso evento
  (helper condiviso `_has_active_ticket_for_event`);
- ha una tessera associativa valida almeno fino a `event.end_date`, non solo alla data
  della cessione (`_membership_valid_through`, stessa regola di scadenza di
  `SettingsService.calculate_membership_expiry`). `event.end_date` è naive-UTC: `.date()` va
  sempre ricavato dopo la conversione in ora locale con `utc_naive_to_local_naive`
  (`app/utils/timezone.py`). Altrimenti un evento che finisce a mezzanotte locale (es. la sera
  del 31/12 in UTC = 1° gennaio locale) userebbe la data del giorno prima, e una tessera che
  scade prima della vera fine dell'evento risulterebbe valida. Bug di fuso orario corretto in
  v1.20.8 (Parte 4), con effetti sulla validità e non solo sulla visualizzazione.

`evaluate_transfer_recipient(order, to_user)` ritorna, oltre al messaggio, un codice (`'self'`,
`'has_ticket'`, `'membership'`, o `None` se idoneo). La route di risposta lo usa per
riconoscere senza parsing di stringhe tradotte il caso "tessera insufficiente", l'unico che
porta all'acquisto della quota. `can_receive_transfer` vi delega e mantiene la firma
`(ok, error_message)`.

La tessera mancante non blocca la creazione della richiesta (decisione esplicita del
maintainer, 2026-09-18). `transfer_ticket_create` chiama direttamente
`evaluate_transfer_recipient` e ignora il motivo `'membership'` (restano bloccanti solo `'self'`
e `'has_ticket'`), così A può proporre il biglietto anche a B senza tessera valida. B viene
indirizzato all'acquisto della quota solo quando accetta (`transfer_respond`), mai prima.
`can_receive_transfer` (tutto-o-niente, tessera inclusa) resta la guardia completa in
`execute_ticket_transfer`, eseguita solo dopo che l'accettazione ha già verificato la tessera.

L'ordine dei controlli in `transfer_respond` è vincolante: prima lo stato della richiesta
(`pending_target_confirmation`), poi gli altri requisiti del destinatario, per ultima la
tessera. Con un ordine diverso, un utente con una proposta scaduta, o che nel frattempo ha già
comprato un biglietto per quell'evento, pagherebbe 10 € di quota per scoprire solo dopo che la
cessione non era accettabile.

La ricerca del destinatario (`find_transfer_candidate(query, exclude_user, event_id)`) ritorna
una lista di candidati (max `MAX_TRANSFER_CANDIDATES` = 10):

| Query | Criterio |
| --- | --- |
| contiene `@` | match esatto su `User.email` |
| 8 cifre | match esatto su `UserProfile.id_member` (`is_latest=True`) |
| altro | match parziale case-insensitive su `User.username` o `UserProfile.public_name` |

Sono sempre esclusi il richiedente e chi ha già un biglietto attivo per quell'evento. Non si
cerca mai per `card_token`, che è un segreto. La pagina mostra solo nome pubblico e username:
l'email non torna mai al browser e la scelta viaggia come `candidate_id`.

## Macchina a stati (`TicketOwnershipTransfer.status`)

| Stato | Significato |
| --- | --- |
| `pending_target_confirmation` | Creata da A, in attesa della risposta di B. Stato iniziale. |
| `pending_staff_approval` | B ha accettato, `ticket_transfer_requires_approval` attivo per l'evento. |
| `completed` | Eseguita: `order.user_id` è ora B. |
| `rejected` | Rifiutata da B, oppure esecuzione bloccata da una guardia di rivalidazione. |
| `rejected_by_staff` | Respinta dallo staff, con motivazione in `staff_decision_reason`. |
| `cancelled` | Ritirata da A (possibile in qualunque stato non terminale, anche in coda staff). Se B aveva già accettato (`pending_staff_approval`), riceve l'avviso `ticket_transfer_withdrawn` (v1.145.0). |
| `expired` | Nessuna risposta di B entro `TICKET_TRANSFER_CONFIRMATION_DAYS` (7 giorni). |

Transizioni:

```
pending_target_confirmation --B rifiuta--------------------> rejected
pending_target_confirmation --A ritira---------------------> cancelled
pending_target_confirmation --cron, 7 giorni---------------> expired
pending_target_confirmation --B accetta, approvazione ON---> pending_staff_approval
pending_target_confirmation --B accetta, approvazione OFF--> completed | rejected
pending_staff_approval      --A ritira---------------------> cancelled
pending_staff_approval      --staff respinge---------------> rejected_by_staff
pending_staff_approval      --staff approva----------------> completed | rejected
```

L'approvazione può finire sia in `completed` sia in `rejected` perché `execute_ticket_transfer`
rivaluta le condizioni prima di modificare l'ordine: tra creazione ed esecuzione della richiesta
possono passare giorni (7 di finestra di conferma più una coda staff senza scadenza). Vengono
rieseguiti sia `can_transfer_order` (lato ordine: evento iniziato, check-in effettuato, ordine
non più `paid`, funzione disattivata) sia `can_receive_transfer` (lato destinatario: biglietto
duplicato, tessera scaduta). Se uno dei due fallisce, lo stato passa a `rejected` con
motivazione notificata ad A e l'ordine resta invariato. La richiesta in esecuzione è esclusa dal
controllo "esiste già una cessione in corso" (parametro `ignore_transfer_id`), altrimenti si
bloccherebbe da sola.

## Impostazioni (per-evento, `EventTicketSettings`)

Dal 2026-09-17 le due impostazioni non sono più `AppSetting` globali ma colonne di
`EventTicketSettings` (1:1 con `Event`), modificabili da Admin > Evento > Biglietti > sezione
"Cessione biglietto":

| Colonna | Default | Effetto |
| --- | --- | --- |
| `ticket_transfer_enabled` | `True` | A `False` la voce di menu sparisce per quell'evento e tutte le route/guardie rifiutano. |
| `ticket_transfer_requires_approval` | `True` | A `True` l'accettazione di B mette la richiesta in coda staff invece di eseguirla subito. |

Se l'evento non ha ancora una riga `EventTicketSettings` valgono i default di colonna
(`True`/`True`). La lettura passa sempre da `transfer_enabled_for_event(event)` /
`transfer_requires_staff_approval(event)`, mai dall'attributo grezzo.

Il conteggio delle proposte ricevute nel menu utente non dipende dall'interruttore: una
proposta già ricevuta resta visibile anche se nel frattempo lo staff chiude le cessioni per
quell'evento.

## Acquisto della sola quota associativa

`shop.buy_membership_only` (`POST /events/<event_id>/membership/buy`, login richiesto) crea o
riusa il `Cart` dell'utente per quell'evento, vi aggiunge una riga `membership` da 10,00 € (mai
duplicata) e reindirizza a `shop.checkout_summary` via `cart_checkout_url`. È una POST con token
CSRF perché crea record: l'invito parte da un form nella pagina delle proposte ricevute, mai
da un link. Rifiuta (flash + redirect, nessun carrello creato) quando la tessera copre già
l'evento e quando l'evento è già concluso.

**Eventi dell'anno prossimo.** Dalla v1.101.0 (quote a periodi, README-QUOTE-ASSOCIATIVE.md)
`buy_membership_only` mette nel carrello le quote mancanti per l'evento (`add_membership_cart_items`).
Per un evento dell'anno prossimo è la quota di quell'anno, valida dall'1/1, quindi l'acquisto
sblocca sempre la cessione. Il vecchio blocco "rinnovo possibile solo dal nuovo anno"
(`membership_purchase_now_covers_event`) è stato rimosso.

**Il carrello "sola quota" e il resto del checkout.** È l'unico carrello composto da una sola
riga `membership` e `_is_membership_only_cart(cart)` (in `app/blueprints/shop/helpers.py`) lo riconosce.
Nel checkout ha due effetti:

- `_check_existing_order_for_event` non si applica a questo carrello (`checkout_summary`,
  `checkout_payment`): un rinnovo tessera non è un secondo acquisto del biglietto e va permesso
  anche a chi per quell'evento ha già un ordine, `waiting_list` compreso. È proprio il caso di
  chi riceve una cessione su un evento sold-out;
- `process_payment` forza `use_credit = False`: la quota associativa non riceve mai credito
  residuo e va pagata per intero con un pagamento vero. La regola vale già per il carrello
  biglietto+quota, e questo carrello altrimenti l'avrebbe aggirata.

L'acquisto separato serve perché il flusso normale vende la quota solo insieme a un biglietto:
chi deve accettare una cessione con la tessera scaduta, o in scadenza prima della fine
dell'evento, non avrebbe altro modo di metterla in regola. Dopo il pagamento non c'è
automazione: l'utente torna su `/tickets/transfers/received` e riclicca "Accetta" (scelta
esplicita, per non toccare il codice di finalizzazione pagamento).

## Permesso

`event.approve_ticket_transfer`: decidere le richieste in `pending_staff_approval`
(`/admin/queue/ticket-transfers`), vedere la card omonima sulla dashboard admin e ricevere le
notifiche di coda (email + Telegram). `admin.all` resta un bypass. Definito in
`init-setup.py:PERMISSIONS` e assegnato in `ROLES`.

## Cron

Task 10 di `run_super_cron()` (`app/cron.py`) chiama
`ticket_transfer_service.expire_pending_ticket_transfers()`: ogni richiesta in
`pending_target_confirmation` più vecchia di `TICKET_TRANSFER_CONFIRMATION_DAYS` (7) passa a
`expired`, con notifica ad A e dismissione delle notifiche in-app collegate.

## Annullamento di un ordine già trasferito

`Order.was_ticket_transferred` (property) è `True` se esiste almeno una `TicketOwnershipTransfer`
`completed` per quell'ordine. `Order.completed_ticket_transfer` ritorna l'ultima riga completata
(o `None`) ed è usata anche dal banner sempre visibile in `admin/order_detail.html` ("Biglietto
trasferito — da X a Y il DATA").

- **L'utente non può mai chiederne l'annullamento da solo**: `can_be_cancelled` ritorna
  `False` quando `was_ticket_transferred`, e `cancel_order_cascade(force=False)` solleva
  `TicketTransferredCannotCancelError` come rete di sicurezza (la richiesta self-service non
  dovrebbe arrivarci, perché il pulsante è già nascosto).
- **Lo staff può sempre annullarlo** (`cancel_order_cascade(force=True)`, nessuna eccezione),
  **ma senza generare credito di rimborso**: il blocco `was_genuinely_paid(o)` in
  `cancel_order_cascade` aggiunge la condizione `and not o.was_ticket_transferred` prima di
  scrivere la `CreditLedgerEntry` `entry_type='order_cancelled'`. La ricevuta fiscale resta
  intestata all'acquirente originale (vedi sezione sotto) e il destinatario attuale non ha mai
  pagato nulla, quindi non c'è un beneficiario coerente a cui accreditare la cifra. Lo staff
  riceve un flash esplicativo nei call site coinvolti (`admin/orders.py` `cancel_order`/
  `change_status`, `admin/finance.py` approvazione rimborso).

**Bug reale corretto 2026-09-18: credito restituito al destinatario invece che al pagante.**
`revert_credit_consumption`/`reverse_order_cancellation_credit` (`app/services/credit_service.py`)
scrivevano le righe di storno con `user_id=order.user_id`. Finché `order.user_id` non cambiava
dopo la creazione dell'ordine (sempre vero prima della cessione biglietto) non c'erano effetti,
ma dopo un trasferimento completato `order.user_id` è il destinatario attuale e non chi aveva
consumato il credito al momento del pagamento. Entrambe le funzioni ora riprendono lo `user_id`
già registrato sulla riga `consumption` originale (o sulla riga `order_cancelled`/`order_reverted`
stessa, per `reverse_order_cancellation_credit`) e non lo ricalcolano mai da `order.user_id`.

## Controllo di accesso alla ricevuta (rilevante per la sicurezza)

`Receipt` congela i dati anagrafici del pagante al momento del pagamento (nome, cognome,
indirizzo, città, provincia, CAP, codice fiscale) e non viene mai riemessa in caso di
cessione: chi paga resta l'emittente fiscale del documento. Dopo una cessione completata
`order.user_id` è però B, quindi un controllo basato su `order.user_id == current_user.id`
permetterebbe a B di scaricare un PDF con residenza e codice fiscale di A.

Il proprietario della ricevuta si ricava con
`ticket_transfer_service.get_receipt_owner_user_id(order)`: se esiste una
`TicketOwnershipTransfer` in stato `completed` per quell'ordine ritorna il suo `from_user_id`,
altrimenti `order.user_id`. Il controllo che fa fede è nella route
`portal_tickets.download_order_receipt`; la property `Order.receipt_owner_user_id` espone la
stessa logica ai template per nascondere a B il pulsante "Scarica Ricevuta"
(`orders/orders_detail.html`, `tickets/tickets_list.html`). Ogni nuovo punto che espone una
ricevuta deve usare l'helper, non `order.user_id`.

## Bot Telegram (v1.144.0)

Codice in `app/bot/ticket_transfer.py`. Il bot richiama le funzioni di `ticket_transfer_service`
e non ha regole proprie. Dettagli tecnici del bot in README-TELEGRAM.md, "Revisione lotto 5".

Chi cede:

- voce "🔁 Cedi il biglietto" (`/cedi`), visibile con un biglietto cedibile o con una proposta
  classica aperta; tasto "🔁 Cedi il biglietto" sotto la foto del QR di `/biglietto`;
- "📨 Scegli la chat": manda in una chat privata un messaggio con il tasto Accetta, legato a un
  gettone (7 giorni, mai oltre l'inizio dell'evento). Il gettone si consuma quando l'Accetta
  crea la cessione; un tentativo rifiutato (es. chi tocca ha già un biglietto) lo lascia valido;
- "🔎 Cerca per email o username": `find_transfer_candidate`, almeno 3 caratteri o un'email
  completa (il numero tessera non si cerca), un tasto per persona col solo nome, conferma, poi `create_ticket_transfer` come
  `transfer_ticket_create` (stessi controlli; `'membership'` non blocca, `'self'` e
  `'has_ticket'` sì). Email e numero tessera non compaiono mai;
- "↩️ Ritira la cessione": prende il lock sull'ordine, invalida i messaggi mandati e chiama
  `cancel_ticket_transfer` sulla proposta aperta, anche in `pending_staff_approval`, come
  `transfer_ticket_cancel`. Se chi riceve ha appena accettato, risponde che è troppo tardi.

Chi riceve:

- Accetta nel messaggio in chat: `create_ticket_transfer(order, user, notify=False)` e subito
  `respond_to_ticket_transfer(transfer, True)`, con il lock sull'ordine. Senza quota la
  proposta resta in `pending_target_confirmation` e il tasto porta a `/tickets/transfers/received`;
  un nuovo tocco su Accetta (il messaggio lo tiene se l'accettazione è partita dal deep link)
  rimanda di nuovo lì.
  Se il controllo lato mittente fallisce, chi riceve legge un messaggio neutro. Un'eccezione
  dopo la creazione porta la proposta, ancora in attesa e mai notificata, a `cancelled`;
- proposta classica (dal sito o dalla ricerca del bot): l'avviso Telegram di
  `send_ticket_transfer_request_email` ha i tasti Accetta, Rifiuta (con conferma) e "🌐 Apri sul
  sito". `/accetta_cessione_<id>` e `/rifiuta_cessione_<id>` seguono l'ordine dei controlli di
  `transfer_respond`. `/biglietto` elenca le proposte in attesa con gli stessi tasti.

Avvisi: il bot non manda un suo messaggio a chi riceve già su Telegram l'avviso del servizio per
lo stesso esito. La decisione dello staff resta sul sito (`/admin/queue/ticket-transfers`).

## Fuori dal perimetro

- Nessun pagamento sulla piattaforma: l'eventuale accordo economico tra A e B avviene fuori dal
  portale. Non vengono generati ordini, crediti o rimborsi.
- Nessuna riemissione della ricevuta (vedi sopra): resta intestata ad A, con i dati congelati
  all'incasso.
- Nessun trasferimento automatico del badge: `EventBadge` ha chiave logica
  `(user_id, event_id)` e contiene dati e foto personali del titolare. All'esecuzione della
  cessione B riceve un badge personale vuoto se non ne ha già uno (`_sync_badges_after_transfer`,
  dal 04/10/2026; prima la pagina badge di B restava vuota) e lo configura dalla pagina badge
  dell'evento, che crea comunque il badge personale vuoto ogni volta che manca (evento non
  concluso). Il badge di A per quell'evento non viene toccato.
- Nessuna cessione di camere, tessere, gadget o donazioni: gli ordini che contengono queste
  righe sono esclusi a monte da `BLOCKING_ITEM_TYPES`.
- Nessuna decisione dello staff dal bot Telegram: la notifica di coda raggiunge lo staff via DM
  e la decisione si prende dalla coda admin. Cessione, ricerca e risposta dal bot: vedi la
  sezione "Bot Telegram".
