# Tracciamento Rimborsi - Documentazione Tecnica

*[Read in English](README-REFUNDS_EN.md)*

## Indice

1. [Cos'è e perché](#cosè-e-perché)
2. [RefundRecord vs CreditLedgerEntry/RefundLock - due sistemi distinti](#refundrecord-vs-creditledgerentryrefundlock---due-sistemi-distinti)
3. [Flusso completo - Ordini (biglietti/gadget/tessere)](#flusso-completo---ordini-bigliettigadgettessere)
4. [Flusso completo - Camere (modifica date/tipologia)](#flusso-completo---camere-modifica-datetipologia)
5. [Fee differita: quanto viene davvero versato al cliente](#fee-differita-quanto-viene-davvero-versato-al-cliente)
6. [Report storico](#report-storico)
7. [Cosa NON fa](#cosa-non-fa)
8. [Modelli del database coinvolti](#modelli-del-database-coinvolti)

---

## Cos'è e perché

Prima di questa funzionalità lo staff annullava un ordine pagato (o riduceva una prenotazione camera con conguaglio negativo) e il sistema si limitava a registrare che l'ordine o la richiesta era stato annullato: **nessun campo diceva SE e COME il denaro fosse poi tornato davvero al cliente** (bonifico manuale, contanti, storno gateway). L'unico precedente erano due campi (`refund_confirmed_at`/`refund_note`), usati solo per le camere.

La prima versione (Fase 7) usava un registro per-evento, `RefundRecord`, con una riga per ogni ordine annullato o richiesta camera. Un **cutover successivo (Task 5)** ha cambiato il cuore del sistema: oggi c'è un **registro di credito a saldo unico per utente** (`CreditLedgerEntry`). Ogni evento che genera o consuma credito residuo - annullamento ordine, riduzione camera, consumo su un nuovo ordine, rimborso in contanti/bonifico/PayPal - è una riga append-only in questa tabella, e il saldo di un utente è semplicemente la somma delle sue righe. Sia la coda "Rimborsi da eseguire" sia il report storico lavorano su questo saldo aggregato, non più sui singoli ordini.

**Punto fermo, mai cambiato**: non esiste nessuna integrazione automatica con Stripe/PayPal per stornare un pagamento. Il rimborso reale resta sempre un'azione manuale fuori dal sistema - bonifico allo IBAN del cliente, contanti in mano, storno a mano dal pannello Stripe/PayPal - e questa funzionalità si limita a **registrarla dopo che è avvenuta**, mai a eseguirla.

---

## RefundRecord vs CreditLedgerEntry/RefundLock - due sistemi distinti

Nel modello dati c'erano tre tabelle facili da confondere:

- **`RefundRecord`** - registro **storico, pre-cutover**, ormai **rimosso**. Ogni riga era legata a un ordine o una richiesta camera specifica (`source_type`/`source_id`) ed era scritta dalla vecchia coda rimborsi. Modello ORM e tabella `refund_records` non esistono più, rimossi nel deploy "fee differita" del 2026-08-09 (migrazione `eb648ecf12df_auto_update_2026_08_09_16_40.py`, `drop_table('refund_records')`). `refunds_report()` (`app/blueprints/admin/finance.py`) legge oggi **solo** `CreditLedgerEntry.query.filter_by(entry_type='cash_refund')`, senza unione con dati storici: in sviluppo lo storico pre-cutover era comunque solo dati di prova, quindi non c'è stata perdita di continuità reale. Vedi `README-DATABASE.md` per il dettaglio.
- **`CreditLedgerEntry`** - il sistema **attuale**, quello vivo: registro append-only del credito residuo di un utente. Non si modificano né si cancellano righe esistenti, ogni storno è semplicemente una nuova riga di segno opposto. `available_credit(user)` (`app/services/credit_service.py`) somma tutte le righe dell'utente e alimenta sia il consumo di credito su nuovi ordini sia i rimborsi in denaro (`entry_type='cash_refund'`). È il sistema dietro la pagina utente **`/orders/credit`** (`app/blueprints/portal/portal_orders.py`), dove l'utente imposta la propria preferenza di rimborso (`User.refund_method` = `'iban'`/`'paypal'`, con `refund_iban`/`refund_iban_holder`/`refund_paypal_email`) e consulta lo storico dei propri movimenti.
- **`RefundLock`** - **non è una entry del ledger**, è uno stato di workflow a parte: dice se il credito di un utente è momentaneamente bloccato in vista di un rimborso, e chi tiene il blocco. Serve a evitare che due operatori confermino lo stesso rimborso in parallelo, o che il saldo venga consumato da un nuovo ordine mentre il rimborso è in preparazione. Il ledger resta l'unica fonte di verità su quanto è *dovuto*; il lock risponde solo alla domanda operativa: *chi sta seguendo questo rimborso in questo momento*.

Questo documento (`README-RIMBORSI.md`) copre **come lo staff trasforma credito residuo aggregato in denaro reale versato**. Per il funzionamento del credito lato utente - consumo su nuovi ordini, preferenza IBAN/PayPal, storico movimenti - vedi la pagina `/orders/credit` e i modelli `CreditLedgerEntry`/`RefundLock` in `app/models/finance.py`.

**Interazione con l'anonimizzazione GDPR**: quando un utente viene anonimizzato (`README-GDPR.md`), la preferenza di rimborso viene azzerata sia su `User` (`refund_method`, `refund_iban`, `refund_iban_holder`, `refund_paypal_email`) sia sui singoli `Order` dell'utente (stesso set di campi, snapshot non fiscale legato al singolo ordine). `CreditLedgerEntry` e `RefundLock` - il cuore di questo documento - **restano intatti**: sono record contabili e di workflow, non dati anagrafici.

---

## Flusso completo - Ordini (biglietti/gadget/tessere)

```
Cliente chiede rimborso → Staff accetta (invariato, come prima)
                        → Ordine annullato immediatamente, ricevuta stornata
                        → L'importo pagato (netto del credito eventualmente già usato)
                          diventa una CreditLedgerEntry positiva sul saldo dell'utente
                        → Se l'utente non lo riconsuma su un nuovo ordine, il saldo
                          residuo compare nella coda "Rimborsi da eseguire" (per utente,
                          non più per singolo ordine)
                        → Staff blocca il credito (RefundLock) ed esegue il bonifico/
                          rimborso fuori sistema
                        → Staff conferma nella coda (metodo, importo, codice transazione)
                          → CreditLedgerEntry negativa + lock completato
                        → Cliente riceve email + notifica in-app "Rimborso eseguito"
```

### Step 1 - Annullamento (invariato)

Da `/admin/queue/cancellations` lo staff clicca "Accetta e Rimborsa" come ha sempre fatto (`process_refund(order_id)`, azione `accept`, in `app/blueprints/admin/finance.py`): l'ordine passa a `cancelled` via `cancel_order_cascade(order, force=True)`, la ricevuta viene stornata, i coupon ripristinati. Se esisteva già una ricevuta stornata - quindi un incasso reale - `cancel_order_cascade` accredita l'importo netto (meno il credito eventualmente già usato per pagare quell'ordine) come nuova `CreditLedgerEntry` sul saldo dell'utente. Questo step non è cambiato: la cancellazione ordine resta un'azione a sé, indipendente da quando e come il credito verrà poi rimborsato in denaro.

### Step 2 - Coda "Rimborsi da eseguire" (per utente, saldo aggregato)

Pagina: **`/admin/queue/refunds`** (permesso `finance.refund`, stessa card visibile anche nella dashboard admin principale). Handler: `queue_refunds()` → `_users_with_pending_credit()` in `app/blueprints/admin/dashboard.py`.

Mostra ogni **utente** con saldo credito residuo (`available_credit(user)`) maggiore di zero, indipendentemente dalla fonte: annullamento ordine, riduzione camera, o qualsiasi altro `entry_type` che accredita. Non è più una lista di ordini - un utente con più ordini annullati compare in **una sola riga**, con il totale aggregato. Per ogni riga la pagina stima anche il netto che l'utente incasserebbe con il suo metodo preferito (`preview_cash_out_fee(user, total, method)` in `app/services/credit_service.py`, stesso calcolo di `_draw_from_wallet`, comprensivo di fee IN e OUT - vedi "Fee differita" sotto) e segnala se su quell'utente è già attivo un `RefundLock`.

Un utente il cui saldo è tornato a zero - perché ha riconsumato il credito su un nuovo ordine, via `consume_credit` - **sparisce** da questa coda: non c'è più nulla da restituire in denaro.

### Step 3 - Blocco del credito

Prima di confermare un rimborso lo staff deve bloccare il credito da `/admin/queue/refunds/<user_id>` (`refund_detail()`). `POST /admin/queue/refunds/<user_id>/lock` (`refund_lock_create()`) crea un `RefundLock` per un importo ≤ saldo disponibile, dopo aver rilockato la riga `User` e riletto il saldo con `FOR UPDATE` - mai con `available_credit()`, che è una `SELECT` semplice, non lockante (vedi i commenti in `dashboard.py` sul perché). Un utente ha al massimo un lock attivo per volta; solo chi lo ha creato, o un admin, può rilasciarlo (`refund_lock_release()` → `release_refund_lock()`) o completarlo.

### Step 4 - Conferma del rimborso

`POST /admin/queue/refunds/confirm-user` (`queue_refunds_confirm_user()` in `dashboard.py`). Lo staff compila:

| Campo | Note |
|---|---|
| Metodo | Menu a tendina: Bonifico / Contanti / Storno Stripe / Storno PayPal - cambiarlo aggiorna via JS sia il netto mostrato sia il testo "Quanto resta da rimborsare" (il netto dipende dal metodo per via della fee OUT, che è specifica per gateway) |
| Importo (visibile) | **Readonly**, mostra il netto stimato da versare fisicamente al cliente per il metodo selezionato (`preview_cash_out_fee`) - non è il valore che arriva al backend |
| `amount` (hidden) | L'importo LORDO effettivamente prelevato dal ledger (l'intero saldo bloccato) - è questo il valore che `queue_refunds_confirm_user()`/`_draw_from_wallet` ricevono e da cui calcolano la fee reale |
| Codice transazione | Testo libero (es. numero di bonifico, ID transazione gateway) |
| Nota | Testo libero, opzionale |

La conferma richiede un `RefundLock` attivo e gestibile da chi la esegue - altrimenti l'operazione viene rifiutata prima di scrivere qualunque riga - e ricontrolla il saldo con lock a riga (`FOR UPDATE`) per evitare doppie conferme concorrenti sullo stesso utente. **Dal 2026-08-09 (fee differita) la fee non è più solo informativa**: `queue_refunds_confirm_user()` passa l'importo lordo a `_draw_from_wallet(charge_fee=True, method=...)`, che sottrae davvero sia la fee di incasso (IN, recuperata dalle origini tracciate, vedi sotto) sia, se configurata, la fee di erogazione (OUT) del metodo scelto. Il campo importo mostrato allo staff è già readonly e riporta il netto risultante da questo calcolo, non una stima da riconciliare a mano in un secondo momento. Viene creata una `CreditLedgerEntry` negativa (`entry_type='cash_refund'`, con `method`/`reference`/`note`/`confirmed_by_user_id`) e il lock viene completato (`complete_refund_lock`).

### Step 5 - Notifica al cliente

Il cliente riceve un'email ("Rimborso eseguito") e una notifica in-app con lo stesso contenuto, breve. `send_refund_processed_email(user, order, refund_record)` in `app/email_service.py` accetta `order=None` in questo flusso - dal cutover Task 5 il rimborso non è più legato a un ordine specifico ma al saldo credito dell'utente - e in quel caso il testo resta generico, senza riferimento né link a un ordine.

---

## Flusso completo - Camere (modifica date/tipologia)

Le richieste di modifica date o tipologia camera che comportano una **riduzione** (meno notti, tipo più economico) generano un conguaglio negativo. **A differenza della prima versione, la riduzione oggi non blocca più nulla**: lo stato `pending_refund`, che teneva ferma la richiesta finché lo staff non confermava un rimborso manuale, **è stato eliminato**. La modifica viene applicata subito e il conguaglio dovuto viene accreditato immediatamente come credito residuo dell'utente.

```
Richiesta riduzione notti/tipo → Conguaglio negativo calcolato
                               → La camera cambia SUBITO (date/tipo applicati, richiesta 'executed')
                               → L'importo LORDO del conguaglio diventa una CreditLedgerEntry
                                 positiva (entry_type='room_reduction') sul saldo dell'utente,
                                 con fee_pct_pending/gross_remaining congelati per il netting
                                 differito al momento dell'effettivo prelievo (vedi Fee differita)
                               → Lo staff viene avvisato via coda staff Telegram che resta
                                 da confermare un rimborso in denaro
                               → Il rimborso in denaro reale segue lo STESSO percorso aggregato
                                 delle coda ordini: /admin/queue/refunds (per utente, non
                                 per singola richiesta camera)
```

Le funzioni che applicano materialmente la modifica sono `_apply_date_change(request_row)` e `_apply_type_change(request_row)` in `app/room_occupancy_service.py`. Per il ramo di riduzione (`change_type in ('reduce', 'decrease')` con `amount_difference != 0`) creano direttamente una `CreditLedgerEntry`, passando da `_compute_room_reduction_net_credit()` in `app/services.py` per il netting delle commissioni - non più da un `RefundRecord` dedicato. Le funzioni `confirm_date_change_refund`/`confirm_type_change_refund`, citate in versioni precedenti di questo documento, **non esistono più**: sono state rimosse insieme al vecchio gate `pending_refund` durante il cutover.

La coda camere (`/admin/queue/room-requests`, permesso `event.rooms.manage`, `queue_room_requests()` in `dashboard.py`) resta invariata per il resto del workflow - trasferimenti, cancellazioni, approvazioni staff - solo non contiene più righe in attesa di conferma rimborso: quel passaggio si è spostato sulla coda credito aggregata.

---

## Fee differita: quanto viene davvero versato al cliente

Introdotta il 2026-08-09, rifinita il giorno dopo. Prima di questa spec la fee gateway era solo una stima informativa riportata in nota: il ledger versava comunque l'importo lordo. Oggi il netto effettivamente accreditato o stornato viene calcolato e sottratto per davvero, con due componenti distinte:

### Fee di incasso (IN) - sempre potenzialmente presente, indipendente dal metodo di erogazione

Quando un ordine viene pagato con Stripe o PayPal, il gateway trattiene la propria commissione **prima** che i soldi arrivino a La Tua Associazione APS: quella quota non è mai stata incassata davvero, e va sottratta da qualunque rimborso di quel credito, indipendentemente da come lo si restituisce poi al cliente. Il bonifico bancario in entrata, invece, non ha questo costo.

Ogni `CreditLedgerEntry` di origine (`entry_type='order_cancelled'`/`'room_reduction'`) congela al momento della creazione `fee_pct_pending` (la percentuale, presa dal gateway dell'ordine collegato) e `gross_remaining` (la quota lorda di quell'origine non ancora prelevata). `_draw_from_wallet(user, amount, charge_fee, method)` (`app/services/credit_service.py`) è il motore unico che consuma queste origini, dalla `fee_pct_pending` più bassa alla più alta, per qualunque prelievo di credito - un nuovo acquisto pagato in credito, o un rimborso in denaro. Calcola la quota variabile (`portion * fee_pct_pending`) e, una sola volta per l'intera vita della transazione, la quota fissa (`Order.gateway_fee_fixed_amount`, marcata "charged" su `gateway_fee_fixed_charged_at` in modo da non sottrarla due volte). La porzione di credito non coperta da nessuna origine tracciata - credito "grandfathered" da prima del deploy, o generato da un percorso più vecchio - viene prelevata **senza fee**.

**Caso camera pagata insieme a un altro ordine**: se una camera (`order_kind='room_stay'`) è pagata nello stesso movimento gateway di un ordine padre (biglietto/tessera), la sua quota fissa (`gateway_fee_fixed_amount`) è **sempre 0.0, di proposito** (`compute_gateway_fee_fixed_component(..., is_unified_child=True)`). La quota fissa vera resta congelata solo sul padre, per non contarla più volte se il padre ha più figli pagati insieme. Se quella camera viene poi cancellata e rimborsata **da sola**, `_draw_from_wallet` risale al padre via `Order.linked_order_id` per recuperare comunque la quota fissa reale, marcando `gateway_fee_fixed_charged_at` **sul padre** - bug reale trovato e corretto il 2026-08-10: prima la quota fissa spariva silenziosamente in questo caso.

### Fee di erogazione (OUT) - dipende dal metodo scelto dallo staff, e dal gateway

Si applica solo se lo staff sceglie un metodo di erogazione con un costo reale di uscita. Qui la realtà di business è **asimmetrica per gateway**, non simmetrica:

| Gateway | Costo IN (incasso) | Costo OUT (erogazione) |
|---|---|---|
| Stripe | Sì - il gateway trattiene la sua commissione sui soldi ricevuti | **No** - è il destinatario ad assorbire l'eventuale costo quando La Tua Associazione APS invia uno storno, non un costo reale per l'associazione |
| PayPal | Sì, stessa logica di Stripe | **No**, stessa logica di Stripe |
| Bonifico | No - ricevere un bonifico non costa nulla | **Sì** - inviarne uno ha un costo bancario reale addebitato a La Tua Associazione APS |

Di conseguenza `FEE_STRIPE_OUT_ENABLED`/`FEE_PAYPAL_OUT_ENABLED` vanno tenuti `False` in condizioni normali (esistono come toggle generici, seedati a `'true'` in `init-setup.py` solo per uniformità di codice - **disattivati non è un bug**, è la configurazione corretta), mentre `FEE_WIRE_OUT_ENABLED` va tenuto `True`, con percentuale e fisso configurati sul costo bancario reale. `compute_outgoing_wire_fee`/`compute_outgoing_paypal_fee`/`compute_outgoing_stripe_fee` (`app/services/credit_service.py`) calcolano l'importo a partire da `AppSetting`; `_draw_from_wallet` li applica solo se il relativo `FEE_<GW>_OUT_ENABLED` è attivo.

### Dove lo staff vede il netto

`refund_detail.html` mostra il netto stimato (`preview_cash_out_fee`, lo stesso calcolo di `_draw_from_wallet`) in due punti: nel testo "Quanto resta da rimborsare" (sia a credito bloccato che sbloccato) e nel campo importo, readonly, del form di conferma, che si aggiorna quando cambia il metodo di erogazione selezionato. Vedi Step 3-4 sopra.

### Attenzione operativa: dev e test condividono DB e cache Redis

`test/conftest.py` ripristina l'intero DB alla fine della sessione pytest, ma un test che modifica una `AppSetting` di fee (es. `FEE_WIRE_OUT_PERCENT`) lascia comunque la cache Redis di `SettingsService` con l'ultimo valore scritto durante il run, a meno di invalidarla esplicitamente dopo il ripristino - e su questo ambiente sviluppo e DB di test **sono lo stesso database e lo stesso Redis** (vedi `README.md`, sezione "Test automatici"). Se un calcolo di fee sembra usare valori diversi da quelli visibili in `/admin/settings` (che legge sempre il DB diretto, mai la cache), il sospetto numero uno è questo, non la logica di `_draw_from_wallet`.

---

## Report storico

Pagina: **`/admin/reports/refunds`** (permesso `finance.refund`, `refunds_report()` in `app/blueprints/admin/finance.py`).

Legge **una sola fonte**: `CreditLedgerEntry` con `entry_type='cash_refund'`, cioè ogni conferma fatta dalla coda `/admin/queue/refunds`. Il "riferimento" non è più un ordine o una richiesta camera ma il profilo dell'utente (`source_label`/`source_url` puntano a `admin.user_detail_profile`). La vecchia tabella `RefundRecord`, fonte storica pre-cutover, è stata rimossa il 2026-08-09: non c'è più nessuna unione con dati storici, e in sviluppo quello storico era comunque solo dati di prova.

Il report mostra, sulle righe unite e ordinate per data:
- Filtro per metodo (bonifico/contanti/storno Stripe/storno PayPal)
- Filtro per periodo (data da / data a)
- Totale rimborsato nel periodo filtrato
- Totale per singolo metodo (importo + conteggio)
- Tabella dettagliata: data conferma, riferimento, metodo, importo, codice transazione, nota, staff che ha confermato

Niente grafici in questa pagina, solo tabella e totali aggregati: scelta deliberatamente semplice, ampliabile in futuro se emerge un bisogno reale.

---

## Cosa NON fa

- **Non automatizza** nessuno storno reale su Stripe/PayPal: è sempre lo staff a eseguire il rimborso fuori sistema, il sistema si limita a *registrarlo* qui.
- **Non lavora più a livello di singolo ordine o richiesta camera** - dal cutover Task 5 il rimborso in denaro lavora sul saldo credito aggregato dell'utente, sommando tutte le fonti (annullamenti ordine, riduzioni camera, ecc.). Supporta comunque il prelievo parziale del saldo aggregato: non è tutto-o-niente.
- **Non blocca più le modifiche camera** - a differenza della prima versione, una riduzione di notti o tipologia si applica sempre subito; il rimborso del conguaglio è disaccoppiato e segue i suoi tempi nella coda credito.
- **Non applica mai una fee di erogazione (OUT) a Stripe/PayPal per default** - solo il bonifico ne ha una configurata di default, perché è l'unico gateway con un costo di erogazione reale per l'associazione (vedi "Fee differita" sopra). Dal 2026-08-09 la fee di incasso (IN) e, se configurata, quella di erogazione (OUT) **sono davvero sottratte** dall'importo versato, non più solo una stima in nota come nelle versioni precedenti di questo documento.

---

## Modelli del database coinvolti

```
RefundRecord   - RIMOSSO (tabella droppata il 2026-08-09, migrazione
                 eb648ecf12df_auto_update_2026_08_09_16_40.py). Schema
                 riportato qui solo come nota storica per capire eventuali
                 riferimenti residui nei commenti del codice:
                 source_type ('order'|'room_date_change'|'room_type_change'),
                 source_id, method, amount, reference, note,
                 confirmed_by_user_id, confirmed_at, created_at.

CreditLedgerEntry   (ATTUALE - registro append-only del credito residuo, unico e per utente)
├── user_id → User
├── amount                   - positivo = accredito, negativo = addebito
├── entry_type               - 'order_cancelled' | 'order_reverted' | 'order_cancelled_reverted' |
│                               'order_reverted_reconsumed' | 'room_reduction' | 'consumption' |
│                               'revalidation_adjustment' | 'cash_refund' | 'migration_opening_balance'
├── related_order_id → Order (nullable)
├── related_request_type / related_request_id   - per riduzioni camera (nullable)
├── gross_remaining          - solo su entry "origine": quota lorda non ancora prelevata da _draw_from_wallet
├── fee_pct_pending          - solo su entry "origine": % fee IN del gateway, congelata alla creazione
├── origin_entry_id → CreditLedgerEntry (nullable, self-join)   - solo su righe di prelievo (consumption/cash_refund)
├── note
├── method / reference / confirmed_by_user_id    - popolati solo per entry_type='cash_refund'
└── created_at

RefundLock   (stato di workflow, NON una entry del ledger)
├── user_id → User
├── locked_amount
├── locked_by_user_id → User
├── locked_at
├── status                   - 'active' | 'released' | 'completed'
├── released_by_user_id → User (nullable)
└── released_at (nullable)

Order
├── status                   - 'cancelled' quando annullato (invariato)
└── receipt → Receipt (is_void=True quando l'ordine viene annullato dopo essere stato pagato)

RoomDateChangeRequest / RoomTypeChangeRequest
├── status                   - 'executed' non appena la riduzione viene applicata (NON più bloccata
│                               su 'pending_refund': quello stato/gate è stato rimosso col cutover)
├── amount_difference        - negativo per le riduzioni, importo del conguaglio
└── refund_confirmed_at / refund_confirmed_by_user_id / refund_note
    - campi storici, mantenuti SOLO per compatibilità con conferme fatte
      prima dell'introduzione del tracciamento rimborsi; non più scritti
      da nessun flusso corrente
```

Il vecchio `RefundRecord.source_type`/`source_id` (rimosso, vedi sopra) usava una coppia tipo/id invece di foreign key dirette separate, per restare una tabella unica riusabile sia per gli ordini generici sia per le due richieste camere. Lo stesso principio di unificazione oggi è portato più all'estremo da `CreditLedgerEntry`, che non distingue nemmeno per fonte a livello di schema (solo per `entry_type`): la fonte di verità è il saldo per utente, non il singolo evento che lo ha generato.

### Funzioni chiave

| Funzione | File | Cosa fa |
|---|---|---|
| `available_credit(user)` / `locked_credit_amount(user)` | `app/services/credit_service.py` | Saldo credito disponibile / porzione attualmente bloccata da un `RefundLock` attivo |
| `create_refund_lock(user, locked_by, amount)` / `release_refund_lock(lock, released_by)` / `complete_refund_lock(lock, completed_by)` / `can_manage_refund_lock(lock, acting_user)` | `app/services/credit_service.py` | Ciclo di vita del blocco credito in preparazione di un rimborso |
| `_draw_from_wallet(user, amount, charge_fee, method, lock)` | `app/services/credit_service.py` | Motore unico di prelievo dal ledger: attinge dalle origini tracciate (`fee_pct_pending` crescente), calcola fee IN (sempre) e OUT (se `method` passato e abilitata), risale al padre via `linked_order_id` per la quota fissa di un ordine unified-child. Usato sia da `consume_credit` (`charge_fee=False`) sia da `queue_refunds_confirm_user` (`charge_fee=True`) |
| `preview_cash_out_fee(user, amount, method)` | `app/services/credit_service.py` | Anteprima di sola lettura di `_draw_from_wallet` (savepoint sempre annullata) - usata dalla coda rimborsi e da `refund_detail` per mostrare il netto senza scrivere nulla |
| `compute_outgoing_wire_fee(amount)` / `compute_outgoing_paypal_fee(amount)` / `compute_outgoing_stripe_fee(amount)` | `app/services/credit_service.py` | Commissione di erogazione (OUT) per metodo, da `AppSetting` - applicata da `_draw_from_wallet` solo se il rispettivo `FEE_<GW>_OUT_ENABLED` è attivo (normalmente solo Bonifico, vedi "Fee differita") |
| `compute_gateway_fee(order)` / `compute_gateway_fee_fixed_component(order, is_unified_child)` | `app/services/credit_service.py` | Commissione di incasso (IN) totale / sola quota fissa, congelate su `Order` al momento del pagamento - `is_unified_child=True` azzera la quota fissa per un figlio pagato nello stesso movimento gateway del padre |
| `_compute_room_reduction_net_credit(order, gross_amount)` | `app/services.py` | Netta le commissioni (fissa + variabile) su una riduzione camera, usato da `_apply_date_change`/`_apply_type_change` |
| `_users_with_pending_credit()` / `queue_refunds()` / `refund_detail(user_id)` | `app/blueprints/admin/dashboard.py` | Coda per-utente dei saldi da rimborsare + pagina di dettaglio/movimenti |
| `refund_lock_create(user_id)` / `refund_lock_release(user_id)` / `queue_refunds_confirm_user()` | `app/blueprints/admin/dashboard.py` | Blocco, rilascio e conferma effettiva del rimborso (scrive la `CreditLedgerEntry` negativa) |
| `_apply_date_change(request_row)` / `_apply_type_change(request_row)` | `app/room_occupancy_service.py` | Applicano subito la modifica camera; per le riduzioni creano direttamente la `CreditLedgerEntry` di accredito |
| `refunds_report()` | `app/blueprints/admin/finance.py` | Report storico: legge `CreditLedgerEntry` con `entry_type='cash_refund'` (unica fonte, dal cutover 2026-08-09), con filtri e totali |
| `send_refund_processed_email(user, order, refund_record)` | `app/email_service.py` | Email + notifica in-app al cliente dopo la conferma; `order` è opzionale (None nel flusso credito aggregato corrente) |

Vedi anche [`README-NOTIFICHE.md`](README-NOTIFICHE.md) per il funzionamento generale delle notifiche in-app, e [`README-STANZE.md`](README-STANZE.md) per il contesto completo del workflow camere. Per il credito residuo lato utente - pagina `/orders/credit`, preferenza IBAN/PayPal, consumo su nuovi ordini - vedi i modelli `CreditLedgerEntry`/`RefundLock` e `app/blueprints/portal/portal_orders.py`: non esiste ancora un README dedicato al sistema credito, questo documento copre solo il lato "prelievo in denaro" gestito dallo staff.
