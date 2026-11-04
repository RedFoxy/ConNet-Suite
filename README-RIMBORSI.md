# Tracciamento rimborsi: documentazione tecnica

*[Read in English](README-REFUNDS_EN.md)*

## Indice

1. [Cos'è e perché](#cosè-e-perché)
2. [RefundRecord vs CreditLedgerEntry/RefundLock - due sistemi distinti](#refundrecord-vs-creditledgerentryrefundlock---due-sistemi-distinti)
3. [Flusso completo - Ordini (biglietti/gadget/tessere)](#flusso-completo---ordini-bigliettigadgettessere)
4. [Flusso completo - Camere (modifica date/tipologia)](#flusso-completo---camere-modifica-datetipologia)
5. [Fee differita: quanto viene davvero versato al cliente](#fee-differita-quanto-viene-davvero-versato-al-cliente)
6. [Report storico](#report-storico)
7. [Scheda Rimborsi nel dettaglio utente](#scheda-rimborsi-nel-dettaglio-utente-v11273)
8. [Cosa NON fa](#cosa-non-fa)
9. [Modelli del database coinvolti](#modelli-del-database-coinvolti)

---

## Cos'è e perché

Prima di questa funzionalità lo staff annullava un ordine pagato (o riduceva una prenotazione camera con conguaglio negativo) e il sistema registrava solo che l'ordine o la richiesta era stato annullato. Nessun campo diceva se e come il denaro fosse tornato al cliente (bonifico manuale, contanti, storno gateway). L'unico precedente erano due campi (`refund_confirmed_at`/`refund_note`), usati solo per le camere.

La prima versione (Fase 7) usava un registro per evento, `RefundRecord`, con una riga per ogni ordine annullato o richiesta camera. Un cutover successivo (Task 5) l'ha sostituito con un registro di credito a saldo unico per utente (`CreditLedgerEntry`). Ogni evento che genera o consuma credito residuo (annullamento ordine, riduzione camera, consumo su un nuovo ordine, rimborso in contanti/bonifico/PayPal) è una riga append-only in questa tabella, e il saldo di un utente è la somma delle sue righe. La coda "Rimborsi da eseguire" e il report storico lavorano su questo saldo aggregato e non più sui singoli ordini.

Non esiste un'integrazione automatica con Stripe/PayPal per stornare un pagamento, e non è mai esistita. Il rimborso reale è sempre un'azione manuale fuori dal sistema (bonifico all'IBAN del cliente, contanti, storno a mano dal pannello Stripe/PayPal): questa funzionalità la registra dopo che è avvenuta e non la esegue.

---

## RefundRecord vs CreditLedgerEntry/RefundLock - due sistemi distinti

Nel modello dati c'erano tre tabelle facili da confondere:

- **`RefundRecord`**: registro storico pre-cutover, ora rimosso. Ogni riga era legata a un ordine o una richiesta camera specifica (`source_type`/`source_id`) ed era scritta dalla vecchia coda rimborsi. Modello ORM e tabella `refund_records` non esistono più, rimossi nel deploy "fee differita" del 2026-08-09 (migrazione `eb648ecf12df_auto_update_2026_08_09_16_40.py`, `drop_table('refund_records')`). `refunds_report()` (`app/blueprints/admin/finance.py`) legge solo `CreditLedgerEntry.query.filter_by(entry_type='cash_refund')`, senza unione con dati storici: in sviluppo lo storico pre-cutover conteneva solo dati di prova, quindi non si è persa continuità reale. Vedi `README-DATABASE.md` per il dettaglio.
- **`CreditLedgerEntry`**: il sistema attuale, registro append-only del credito residuo di un utente. Le righe esistenti non si modificano né si cancellano; ogni storno è una nuova riga di segno opposto. `available_credit(user)` (`app/services/credit_service.py`) somma tutte le righe dell'utente e alimenta sia il consumo di credito su nuovi ordini sia i rimborsi in denaro (`entry_type='cash_refund'`). È il sistema dietro la pagina utente `/orders/credit` (`app/blueprints/portal/portal_orders.py`), dove l'utente imposta la propria preferenza di rimborso (`User.refund_method` = `'iban'`/`'paypal'`, con `refund_iban`/`refund_iban_holder`/`refund_paypal_email`) e consulta lo storico dei propri movimenti.
- **`RefundLock`**: non è una entry del ledger ma uno stato di workflow separato. Indica se il credito di un utente è bloccato in vista di un rimborso e chi tiene il blocco. Impedisce che due operatori confermino lo stesso rimborso in parallelo, o che un nuovo ordine consumi il saldo mentre il rimborso è in preparazione. Il ledger resta l'unica fonte di verità su quanto è dovuto; il lock indica solo chi sta seguendo il rimborso in quel momento.

Questo documento (`README-RIMBORSI.md`) copre il passaggio con cui lo staff trasforma il credito residuo aggregato in denaro versato. Per il credito lato utente (consumo su nuovi ordini, preferenza IBAN/PayPal, storico movimenti) vedi la pagina `/orders/credit` e i modelli `CreditLedgerEntry`/`RefundLock` in `app/models/finance.py`.

Anonimizzazione GDPR: quando un utente viene anonimizzato (`README-GDPR.md`), la preferenza di rimborso viene azzerata sia su `User` (`refund_method`, `refund_iban`, `refund_iban_holder`, `refund_paypal_email`) sia sui singoli `Order` dell'utente (stesso set di campi, snapshot non fiscale legato al singolo ordine). `CreditLedgerEntry` e `RefundLock` restano intatti: sono record contabili e di workflow, non dati anagrafici.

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

### Step 0: quando l'utente può chiedere l'annullamento (v1.73.0)

`Order.can_be_cancelled` (`app/models/order.py`) decide se l'utente vede il pulsante di annullamento; oltre ai guard di stato (ordine già annullato, biglietto o camera ceduti, pagamento contestato, conguaglio tier attivo, check-in, donazioni, quota associativa) applica le regole temporali di `_user_cancellation_time_window()`:

| Caso | Regola |
|---|---|
| Evento iniziato (`now >= Event.start_date`) | Nessun ordine collegato all'evento è annullabile, con o senza righe biglietto (anche ordini solo gadget/opzioni) |
| Ordine da pagare (`pending_payment`, `pending_approval`) | Annullabile fino all'inizio dell'evento; la scadenza `cancellation_deadline_days` non si applica |
| Ordine pagato | Annullabile se valgono entrambe: entro `EventTicketSettings.cancellation_window_days` giorni dal pagamento (data della ricevuta, `.days <=`) e prima di `start_date - cancellation_deadline_days` giorni (se impostato) |
| Ordine senza evento o evento senza `EventTicketSettings` | Finestra fissa `DEFAULT_CANCELLATION_WINDOW_DAYS` (15 giorni), nessuna scadenza |

I due campi si impostano nella tab Biglietti dell'evento (riquadro "Cambio biglietto", sezione "Annullamento ordini"). Finestra vuota = 15 giorni; scadenza vuota = fino all'inizio dell'evento. `Order.user_cancellation_deadline` restituisce l'istante limite (il minimo dei limiti applicabili), mostrato nel dettaglio ordine come "Annullabile fino al ...", oppure `None` se l'ordine non è annullabile o non ha limite temporale. Oltre i limiti l'annullamento lo esegue solo lo staff dai percorsi admin, che non usano `can_be_cancelled`.

### Step 1: annullamento (invariato)

Da `/admin/queue/cancellations` lo staff clicca "Accetta e Rimborsa" (`process_refund(order_id)`, azione `accept`, in `app/blueprints/admin/finance.py`): l'ordine passa a `cancelled` via `cancel_order_cascade(order, force=True)`, la ricevuta viene stornata e i coupon ripristinati. Se esisteva già una ricevuta stornata, quindi un incasso reale, `cancel_order_cascade` accredita l'importo netto (meno il credito eventualmente già usato per pagare quell'ordine) come nuova `CreditLedgerEntry` sul saldo dell'utente. Lo step è invariato: l'annullamento dell'ordine resta un'azione separata, indipendente da quando e come il credito verrà rimborsato in denaro.

### Step 2: coda "Rimborsi da eseguire" (per utente, saldo aggregato)

Pagina: `/admin/queue/refunds` (permesso `finance.refund`; la stessa card è visibile nella dashboard admin principale). Handler: `queue_refunds()` → `_users_with_pending_credit()` in `app/blueprints/admin/dashboard.py`.

Mostra ogni utente con saldo credito residuo (`available_credit(user)`) maggiore di zero, qualunque sia la fonte: annullamento ordine, riduzione camera o qualsiasi altro `entry_type` che accredita. La coda è per utente e non per ordine: un utente con più ordini annullati compare in una sola riga con il totale aggregato. Per ogni riga la pagina stima il netto che l'utente incasserebbe con il metodo preferito (`preview_cash_out_fee(user, total, method)` in `app/services/credit_service.py`, stesso calcolo di `_draw_from_wallet`, con fee IN e OUT; vedi "Fee differita" sotto) e segnala se sull'utente è già attivo un `RefundLock`.

Un utente il cui saldo è tornato a zero, perché ha riconsumato il credito su un nuovo ordine via `consume_credit`, esce dalla coda: non c'è più nulla da restituire in denaro.

### Step 3: blocco del credito

Prima di confermare un rimborso lo staff deve bloccare il credito da `/admin/queue/refunds/<user_id>` (`refund_detail()`). `POST /admin/queue/refunds/<user_id>/lock` (`refund_lock_create()`) crea un `RefundLock` per un importo ≤ saldo disponibile, dopo aver bloccato di nuovo la riga `User` e riletto il saldo con `FOR UPDATE`, mai con `available_credit()`, che è una `SELECT` semplice senza lock (il motivo è nei commenti in `dashboard.py`). Un utente ha al massimo un lock attivo per volta; solo chi lo ha creato, o un admin, può rilasciarlo (`refund_lock_release()` → `release_refund_lock()`) o completarlo.

### Step 4: conferma del rimborso

`POST /admin/queue/refunds/confirm-user` (`queue_refunds_confirm_user()` in `dashboard.py`). Lo staff compila:

| Campo | Note |
|---|---|
| Metodo | Menu a tendina: Bonifico / Contanti / Storno Stripe / Storno PayPal - cambiarlo aggiorna via JS sia il netto mostrato sia il testo "Quanto resta da rimborsare" (il netto dipende dal metodo per via della fee OUT, che è specifica per gateway) |
| Importo (visibile) | **Readonly**, mostra il netto stimato da versare fisicamente al cliente per il metodo selezionato (`preview_cash_out_fee`) - non è il valore che arriva al backend |
| `amount` (hidden) | L'importo LORDO effettivamente prelevato dal ledger (l'intero saldo bloccato) - è questo il valore che `queue_refunds_confirm_user()`/`_draw_from_wallet` ricevono e da cui calcolano la fee reale |
| Codice transazione | Testo libero (es. numero di bonifico, ID transazione gateway) |
| Nota | Testo libero, opzionale |

La conferma richiede un `RefundLock` attivo e gestibile da chi la esegue (altrimenti viene rifiutata prima di scrivere qualunque riga) e ricontrolla il saldo con lock di riga (`FOR UPDATE`) per evitare doppie conferme concorrenti sullo stesso utente. **Dal 2026-08-09 (fee differita) la fee viene sottratta davvero**: `queue_refunds_confirm_user()` passa l'importo lordo a `_draw_from_wallet(charge_fee=True, method=...)`, che sottrae la fee di incasso (IN, recuperata dalle origini tracciate, vedi sotto) e, se configurata, la fee di erogazione (OUT) del metodo scelto. Il campo importo mostrato allo staff è readonly e riporta il netto risultante da questo calcolo, quindi non c'è una stima da riconciliare a mano in seguito. Viene creata una `CreditLedgerEntry` negativa (`entry_type='cash_refund'`, con `method`/`reference`/`note`/`confirmed_by_user_id`) e il lock viene completato (`complete_refund_lock`).

### Step 5: notifica al cliente

Il cliente riceve un'email ("Rimborso eseguito") e una notifica in-app breve con lo stesso contenuto. In questo flusso `send_refund_processed_email(user, order, refund_record)` in `app/email_service.py` accetta `order=None`, perché dal cutover Task 5 il rimborso è legato al saldo credito dell'utente e non a un ordine specifico; in quel caso il testo è generico, senza riferimento né link a un ordine.

Dalla v1.127.4 `queue_refunds_confirm_user()` passa a `send_refund_processed_email` un oggetto con i dati della conferma, mostrati nell'email (HTML e testo) solo se valorizzati:

| Campo | Contenuto |
|---|---|
| `amount` | Netto versato (negativo), come prima |
| `method` | Metodo scelto dall'operatore, etichetta tradotta nella lingua del destinatario |
| `iban_holder`, `iban_masked` | Solo con metodo `bonifico`: intestatario e IBAN da `User.refund_iban*`, mascherato con `mask_iban()` (`app/utils/formatting.py`): prefisso paese + ultime 4 cifre, forma fissa che non rivela la lunghezza (`IT•• •••• •••• 1234`). L'IBAN completo non compare mai |
| `paypal_email` | Solo con metodo `paypal`: `User.refund_paypal_email` |
| `reference` | Codice transazione inserito dall'operatore |
| `note` | Solo la nota scritta dall'operatore. Il dettaglio fee generato automaticamente resta nella `note` della `CreditLedgerEntry` ma non entra nell'email |
| `fees_withheld` | Fee IN + OUT trattenute, riga "Commissioni trattenute" mostrata solo se > 0 |
| `executed_at` | `created_at` della riga `cash_refund` (naive-UTC), formattato da `format_datetime_for_user()` (`app/utils/timezone.py`) con fuso e formato data del profilo del destinatario, altrimenti `APP_TIMEZONE`/`APP_DATETIME_FORMAT`. Il filtro `datetime_format` non va usato qui: legge il profilo di `current_user`, cioè dell'operatore |

Nota e codice transazione sono testo libero: li escapa l'autoescape, e gli a capo della nota sono resi con `nl2br`. La notifica in-app (e il Telegram composto da `notify_user`, con escape HTML) aggiunge codice transazione, data e ora e la nota troncata a 200 caratteri (`REFUND_NOTE_NOTIFICATION_MAX`). Gli attributi sono opzionali: un chiamante che passa solo `amount` ottiene l'email di prima. Test in `test/test_refund_processed_email_details.py`.

---

## Flusso completo - Camere (modifica date/tipologia)

Le richieste di modifica date o tipologia camera che comportano una riduzione (meno notti, tipo più economico) generano un conguaglio negativo. Nella prima versione lo stato `pending_refund` teneva ferma la richiesta finché lo staff non confermava un rimborso manuale; quello stato è stato eliminato. Ora la modifica viene applicata subito e il conguaglio dovuto viene accreditato immediatamente come credito residuo dell'utente.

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
                                 della coda ordini: /admin/queue/refunds (per utente, non
                                 per singola richiesta camera)
```

Le funzioni che applicano materialmente la modifica sono `_apply_date_change(request_row)` e `_apply_type_change(request_row)` in `app/room_occupancy_service.py`. Per il ramo di riduzione (`change_type in ('reduce', 'decrease')` con `amount_difference != 0`) creano direttamente una `CreditLedgerEntry`, passando da `_compute_room_reduction_net_credit()` in `app/services.py` per il netting delle commissioni, senza più un `RefundRecord` dedicato. Le funzioni `confirm_date_change_refund`/`confirm_type_change_refund`, citate in versioni precedenti di questo documento, non esistono più: sono state rimosse insieme al vecchio gate `pending_refund` durante il cutover.

**Tetto al credito (dal 01/10/2026):** `_cap_room_reduction_to_paid()` limita il credito di ogni riduzione a quanto pagato davvero per la camera: `total_amount` dell'ordine camera (se `paid`) + `total_amount` dei conguagli di estensione/upgrade pagati - riduzioni già eseguite (`_room_reduction_gross_already_reduced`). `amount_difference` è calcolato sul listino attuale: senza tetto un aumento di listino dopo l'acquisto, o un conguaglio pagato meno del listino (coupon), restituiva più dell'incassato. Se il tetto interviene, `request_row.amount_difference` viene allineato al valore accreditato (serve al netting di un successivo annullamento camera); con tetto a zero non viene scritta nessuna riga di credito.

**Camera trasferita (dal 02/10/2026):** come per i biglietti ceduti, quanto pagato prima di un trasferimento di proprietà non è più rimborsabile a nessuno, né con una riduzione né con la cancellazione. Il tetto diventa `room_refundable_headroom(room)`: solo i conguagli di estensione/upgrade pagati dal proprietario attuale dopo l'ultimo trasferimento, meno le riduzioni che lui ha già ottenuto (`EventRoom.payment_is_refundable`). Con tetto zero la modifica viene applicata senza riga di credito e senza avviso in coda rimborsi. La fee trattenuta sul credito è quella dell'ultimo conguaglio pagato dal proprietario attuale (`_room_reduction_fee_pct`). Dettagli in `README-STANZE.md`, "Trasferimento di proprietà".

La coda camere (`/admin/queue/room-requests`, permesso `event.rooms.manage`, `queue_room_requests()` in `dashboard.py`) resta invariata per il resto del workflow (trasferimenti, cancellazioni, approvazioni staff), ma non contiene più righe in attesa di conferma rimborso: quel passaggio è nella coda credito aggregata.

---

## Fee differita: quanto viene davvero versato al cliente

Introdotta il 2026-08-09, rifinita il giorno dopo. Prima la fee gateway era solo una stima riportata in nota e il ledger versava l'importo lordo. Ora il netto accreditato o stornato viene calcolato e la fee sottratta, con due componenti:

### Fee di incasso (IN): può esserci sempre, indipendente dal metodo di erogazione

Quando un ordine viene pagato con Stripe o PayPal, il gateway trattiene la propria commissione prima che i soldi arrivino all'associazione. Quella quota non è mai stata incassata e va sottratta da qualunque rimborso di quel credito, comunque venga restituito al cliente. Il bonifico bancario in entrata non ha questo costo.

Ogni `CreditLedgerEntry` di origine (`entry_type='order_cancelled'`/`'room_reduction'`) congela al momento della creazione `fee_pct_pending` (la percentuale, presa dal gateway dell'ordine collegato) e `gross_remaining` (la quota lorda di quell'origine non ancora prelevata). `_draw_from_wallet(user, amount, charge_fee, method)` (`app/services/credit_service.py`) è il motore unico che consuma queste origini, dalla `fee_pct_pending` più bassa alla più alta, per qualunque prelievo di credito: un nuovo acquisto pagato in credito o un rimborso in denaro. Calcola la quota variabile (`portion * fee_pct_pending`) e, una sola volta per l'intera vita della transazione, la quota fissa (`Order.gateway_fee_fixed_amount`, marcata "charged" su `gateway_fee_fixed_charged_at` in modo da non sottrarla due volte). La porzione di credito non coperta da nessuna origine tracciata (credito "grandfathered" da prima del deploy, o generato da un percorso più vecchio) viene prelevata senza fee.

Camera pagata insieme a un altro ordine: se una camera (`order_kind='room_stay'`) è pagata nello stesso movimento gateway di un ordine padre (biglietto/tessera), la sua quota fissa (`gateway_fee_fixed_amount`) è sempre 0.0, di proposito (`compute_gateway_fee_fixed_component(..., is_unified_child=True)`). La quota fissa reale resta congelata solo sul padre, così non viene contata più volte se il padre ha più figli pagati insieme. Se quella camera viene poi cancellata e rimborsata da sola, `_draw_from_wallet` risale al padre via `Order.linked_order_id` per recuperare la quota fissa reale e marca `gateway_fee_fixed_charged_at` **sul padre**. Bug corretto il 2026-08-10: prima, in questo caso, la quota fissa spariva senza segnalazioni.

### Fee di erogazione (OUT): dipende dal metodo scelto dallo staff e dal gateway

Si applica solo se lo staff sceglie un metodo di erogazione con un costo reale di uscita. I costi sono asimmetrici per gateway:

| Gateway | Costo IN (incasso) | Costo OUT (erogazione) |
|---|---|---|
| Stripe | Sì - il gateway trattiene la sua commissione sui soldi ricevuti | **No** - è il destinatario ad assorbire l'eventuale costo quando l'associazione invia uno storno, non un costo reale per l'associazione |
| PayPal | Sì, stessa logica di Stripe | **No**, stessa logica di Stripe |
| Bonifico | No - ricevere un bonifico non costa nulla | **Sì** - inviarne uno ha un costo bancario reale addebitato all'associazione |

Di conseguenza `FEE_STRIPE_OUT_ENABLED`/`FEE_PAYPAL_OUT_ENABLED` vanno tenuti `False` in condizioni normali (esistono come toggle generici, seedati a `'true'` in `init-setup.py` solo per uniformità di codice; **disattivati sono la configurazione corretta, non un bug**), mentre `FEE_WIRE_OUT_ENABLED` va tenuto `True`, con percentuale e fisso configurati sul costo bancario reale. `compute_outgoing_wire_fee`/`compute_outgoing_paypal_fee`/`compute_outgoing_stripe_fee` (`app/services/credit_service.py`) calcolano l'importo a partire da `AppSetting`; `_draw_from_wallet` li applica solo se il relativo `FEE_<GW>_OUT_ENABLED` è attivo.

### Dove lo staff vede il netto

`refund_detail.html` mostra il netto stimato (`preview_cash_out_fee`, lo stesso calcolo di `_draw_from_wallet`) in due punti: nel testo "Quanto resta da rimborsare" (con credito bloccato o sbloccato) e nel campo importo readonly del form di conferma, che si aggiorna quando cambia il metodo di erogazione. Vedi Step 3-4 sopra.

### Attenzione operativa: test e cache delle fee

I test girano su `connet_svil_test`, un database distinto da `connet_svil` (la guardia in `test/conftest.py` rifiuta qualsiasi altro nome), e su DB Redis dedicati (13 cache, 14 rate limiter, 15 coda RQ). `test/conftest.py` ripristina l'intero DB a fine sessione e poi cancella dalla cache le chiavi `setting:<chiave>` delle `AppSetting`, così un test che modifica una fee (es. `FEE_WIRE_OUT_PERCENT`) non lascia valori vecchi in cache (vedi `README.md`, sezione "Test automatici"). Se un calcolo di fee sembra usare valori diversi da quelli visibili in `/admin/settings` (che legge sempre il DB, mai la cache), controllare prima la cache `setting:<chiave>` e solo dopo la logica di `_draw_from_wallet`.

---

## Report storico

Pagina: `/admin/reports/refunds` (permesso `finance.refund`, `refunds_report()` in `app/blueprints/admin/finance.py`).

Legge una sola fonte: `CreditLedgerEntry` con `entry_type='cash_refund'`, cioè ogni conferma fatta dalla coda `/admin/queue/refunds`. Il "riferimento" è il profilo dell'utente (`source_label`/`source_url` puntano a `admin.user_detail_profile`), non più un ordine o una richiesta camera. La vecchia tabella `RefundRecord`, fonte storica pre-cutover, è stata rimossa il 2026-08-09: non c'è più unione con dati storici, e in sviluppo quello storico conteneva solo dati di prova.

Il report mostra, sulle righe unite e ordinate per data:
- Filtro per metodo (bonifico/contanti/storno Stripe/storno PayPal)
- Filtro per periodo (data da / data a)
- Totale rimborsato nel periodo filtrato
- Totale per singolo metodo (importo + conteggio)
- Tabella dettagliata: data conferma, riferimento, metodo, importo, codice transazione, nota, staff che ha confermato

La pagina non ha grafici, solo tabella e totali aggregati. È una scelta voluta, da ampliare se emerge un bisogno reale.

---

## Scheda Rimborsi nel dettaglio utente (v1.127.3)

Pagina: `/admin/users/<id>/refunds` (`user_detail_refunds()` in `app/blueprints/admin/users.py`, template `admin/user_detail/refunds.html`), voce "Rimborsi" nel gruppo "Operatività & iscrizioni" della barra laterale utente.

- Permesso: `finance.refund`, lo stesso della coda. Senza permesso la voce non compare e la route rimanda alla dashboard.
- Sola lettura: blocco, conferma e annullamento del rimborso restano nella coda `/admin/queue/refunds/<id>`, raggiungibile dal pulsante "Gestisci rimborso nella coda".
- Contenuto:
  - riquadri con credito residuo (`available_credit()`), metodo preferito e importo bloccato;
  - preferenza di rimborso: Bonifico con intestatario e IBAN a gruppi di 4 caratteri, oppure email PayPal. Senza preferenza compare il messaggio "L'utente non ha ancora indicato come ricevere i rimborsi". Il modello non registra la data dell'ultima modifica della preferenza, quindi la pagina non la mostra;
  - movimenti `CreditLedgerEntry` dell'utente dal più recente, 50 per pagina: data e ora, tipo (etichette di `credit_entry_type_choices()`), importo con segno, link a `admin.order_detail`, descrizione (`describe_credit_entry()`), riferimento e operatore (`confirmed_by`). Le righe `cash_refund` hanno un'etichetta evidenziata con il metodo (bonifico, PayPal, Stripe, contanti).
- Registro attività: ogni apertura scrive `user.refund_data.access` (`target_type='user'`, dettagli `{'tipo': 'visualizzazione', 'scheda': 'rimborsi'}`). La scheda non è in `_DATA_ACCESS_ENDPOINTS`: quel meccanismo si basa su `user.manage`/`user.data.view` e non copre chi ha solo `finance.refund`.

---

## Cosa NON fa

- Non esegue storni reali su Stripe/PayPal: il rimborso lo fa sempre lo staff fuori dal sistema, che qui lo registra soltanto.
- Rimborsi fatti direttamente sul pannello del gateway (dalla v1.53.0): un rimborso totale eseguito su Stripe/PayPal sull'incasso originale annulla l'ordine **senza** generare credito, perché i soldi sono già tornati al pagante; un rimborso parziale produce solo un avviso. Dettagli in [README-EVENTI-GATEWAY.md](README-EVENTI-GATEWAY.md).
- Non lavora più sul singolo ordine o sulla singola richiesta camera: dal cutover Task 5 il rimborso in denaro lavora sul saldo credito aggregato dell'utente, che somma tutte le fonti (annullamenti ordine, riduzioni camera, ecc.). Il prelievo parziale del saldo aggregato è supportato.
- Non blocca più le modifiche camera: a differenza della prima versione, una riduzione di notti o tipologia si applica sempre subito, e il rimborso del conguaglio segue i suoi tempi nella coda credito.
- Per default non applica una fee di erogazione (OUT) a Stripe/PayPal: solo il bonifico ne ha una configurata di default, perché è l'unico gateway con un costo di erogazione reale per l'associazione (vedi "Fee differita" sopra). Dal 2026-08-09 la fee di incasso (IN) e, se configurata, quella di erogazione (OUT) vengono sottratte dall'importo versato; nelle versioni precedenti di questo documento erano solo una stima in nota.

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

Il vecchio `RefundRecord.source_type`/`source_id` (rimosso, vedi sopra) usava una coppia tipo/id invece di foreign key dirette separate, così una sola tabella serviva sia per gli ordini generici sia per le due richieste camere. `CreditLedgerEntry` va oltre: a livello di schema non distingue nemmeno la fonte (solo `entry_type`), e la fonte di verità è il saldo per utente, non il singolo evento che lo ha generato.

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

Vedi anche [`README-NOTIFICHE.md`](README-NOTIFICHE.md) per le notifiche in-app e [`README-STANZE.md`](README-STANZE.md) per il workflow camere. Per il credito residuo lato utente (pagina `/orders/credit`, preferenza IBAN/PayPal, consumo su nuovi ordini) vedi i modelli `CreditLedgerEntry`/`RefundLock` e `app/blueprints/portal/portal_orders.py`. Non esiste ancora un README dedicato al sistema credito: questo documento copre solo il prelievo in denaro gestito dallo staff.

## Credito spendibile: lock e rivalidazione (v1.135.0)

Il credito residuo di un utente è letto e consumato sotto lock di riga sull'utente, per evitare che due richieste parallele (due ordini creati insieme, due conferme staff) spendano lo stesso saldo.

- Punti d'ingresso: il lock sull'utente si prende con `lock_user_in_new_transaction(user_id)` (`credit_service`): rollback della transazione in corso, poi `SELECT ... FOR UPDATE` sulla riga `users` come prima istruzione della nuova. In REPEATABLE READ InnoDB fissa la fotografia alla prima lettura normale della transazione (non alla `SELECT ... FOR UPDATE`): senza rinnovo la fotografia nasceva al caricamento di `current_user`, prima dell'attesa del lock, e le letture successive non vedevano il commit della richiesta che il lock aveva fatto aspettare. Con il rinnovo ogni lettura normale dopo il lock (saldo, blocco rimborso, ordine dal token del carrello, carrello, coupon) vede i dati committati. Il valore di `user_id` va letto prima della chiamata: dopo il rollback gli oggetti della sessione sono scaduti. La funzione solleva `RuntimeError` se la transazione ha modifiche non committate (oggetti in sessione, flush, UPDATE/DELETE diretti), così il rollback non scarta mai scritture; flash e dati della sessione Flask non sono toccati.
- Punti che la usano: `process_payment` (in testa e, dopo il commit, prima di rivalidare un ordine coperto dal credito), `choose_payment_method` (ogni POST, con gli articoli dell'albero, e credito prenotato legacy), `pay_order_retry` (sempre, con gli articoli dell'albero), `payment_confirm_unavailable_removal`, `buy_room_confirm` (POST e rivalidazione dopo il commit), `revert_cancel_order`, `process_refund`, `_admin_confirm_payment` (conferma bonifico dalla dashboard, conferma e Forza Stato dal dettaglio ordine), cambio stato generico del dettaglio ordine (`change_status` verso uno stato diverso da `paid`, `cancelled`, `rejected`).
- `consume_credit` riprende il lock sull'utente (`_lock_user_credit`, rientrante, tenuto fino al commit del chiamante) e legge saldo e blocco rimborso con letture normali. Il tetto è il credito spendibile, cioè saldo del ledger meno `RefundLock` attivo: lo stesso valore che i chiamanti leggono prima con `spendable_credit`.
- Niente `FOR UPDATE` sul ledger né su `refund_locks` per leggere il saldo (`available_credit`, `locked_credit_amount`, `spendable_credit`, `revalidate_order_credit` non hanno parametro `lock`): `WHERE user_id = ? FOR UPDATE` sull'indice di `user_id` prende gap lock che bloccano gli INSERT del ledger degli utenti con id vicino e, in `pay_order_retry`, potevano andare in deadlock con l'annullamento di un ordine di un altro utente (lock del pool camere, poi INSERT del credito). Restano i lock di riga per id sulle entry di origine (`_draw_from_wallet`, rivalidazione) e le letture `FOR UPDATE` già presenti in `refund_lock_create` e `queue_refunds_confirm_user`. `_draw_from_wallet` trova le entry di origine con una lettura normale (aggiornata, dopo il rinnovo) e poi le blocca per chiave primaria (`WHERE id IN (...) FOR UPDATE`, in ordine di id, `populate_existing`, ricontrollo di `gross_remaining > 0`): niente più gap lock sull'indice `user_id` che facevano attendere l'INSERT nel ledger di un altro utente (minore m5 della revisione finale).
- `revalidate_order_credit(order)` ricontrolla che il credito prenotato su un ordine sia ancora disponibile e, se non lo è, riduce `credit_applied`, scrive la riga `revalidation_adjustment` e riporta il dovuto. Tutti i chiamanti aprono la transazione con `lock_user_in_new_transaction` prima di chiamarla. Un ordine annullato o rifiutato riportato a pagato non viene rivalidato (il credito è già stato restituito all'annullamento).
- Se la rivalidazione riduce il credito, l'ordine non viene finalizzato: si torna al dettaglio con l'avviso "Il credito dell'utente è cambiato nel frattempo…" e lo staff conferma di nuovo.
- Ripristino di un ordine annullato o rifiutato (decisione del 24/10/2026): `reverse_order_cancellation_credit(order)` riaddebita all'utente il credito che l'annullamento gli aveva dato (quota cash `order_cancelled` più credito usato `order_reverted`). Prima di scrivere calcola l'importo per ciascun utente, riprende il lock sull'utente e lo confronta con `spendable_credit` (saldo meno `RefundLock` attivo). Se non basta solleva `CancellationCreditNotCoveredError` senza aver scritto nulla: il chiamante fa rollback e lo staff vede "Impossibile ripristinare l'ordine: il credito residuo dell'utente (X €) non copre i Y € che l'annullamento gli aveva restituito." Ordine, ledger, ricevute, camere ed email restano come prima; nessuna riga di audit. Il saldo non va più in negativo per un ripristino. Percorsi: Forza Stato verso `paid` e conferma pagamento (`_admin_confirm_payment`), cambio stato generico verso uno stato attivo (`change_status`, ora con `lock_user_in_new_transaction` e ordine riletto sotto lock; deadlock e attesa scaduta 1213/1205 danno rollback e l'avviso "Questo ordine è in fase di aggiornamento: riprova tra qualche secondo.", senza errore 500). Ordini senza credito generato dall'annullamento e credito sufficiente: comportamento invariato. La conferma dalla dashboard (`finance.approve_payment`) non chiama il ripristino. Test in `test/test_admin_restore_credit_guard.py`.
- Ordine dei lock: utente, ordine radice, figli per id crescente, disponibilità/pool. `process_refund` prende l'utente prima dell'ordine. Webhook, ritorni dal browser e cron bloccano ancora prima l'ordine: se una conferma staff, `pay_order_retry` o `choose_payment_method` vanno in deadlock (1213) o timeout del lock (1205) contro di loro, rollback e avviso "Operazione concorrente sullo stesso ordine, riprova tra qualche secondo." (`credit_service.is_lock_conflict`).
- Rifiuto staff del rimborso e revoca utente: `restore_pending_cancellation_group` (`order_cancellation_service`) ripristina a `paid` solo il gruppo dell'ordine (`refund_group_for`), con lock su utente e membri.

## Pagina del credito residuo (dal 04/10/2026, v1.67.0)

In cima, riepilogo del saldo (`credit_balance_summary` in `credit_service`): crediti ricevuti (`NEW_CREDIT_ENTRY_TYPES`), rimborsi in denaro (`cash_refund`), credito in uso su ordini non annullati (`CREDIT_USAGE_ENTRY_TYPES`), altre correzioni; la somma coincide con `available_credit`. Ogni movimento è descritto da `describe_credit_entry` in forma breve "cosa è successo: a cosa si riferisce" (`_credit_order_subject`: Biglietto «tier», Aggiornamento biglietto, Camera, Modifica camera, oppure le categorie Opzioni/Gadget/Badge aggiuntivi/Tessera/Donazione) e, per le riduzioni, l'oggetto rimosso e la quantità; dalla v1.84.6 senza codice ordine (colonna dedicata) né nome dell'evento.

Dalla v1.84.3 (layout proposto con Stitch, `orders/credit_history.html`, stile `.wo-credit-*`/`.wo-pay-option`/`.wo-amount-pill` in `static/css/style.css`): con un biglietto attivo in cima c'è la testata dell'evento come nelle pagine del menu "Il tuo evento", con i pulsanti dell'evento compreso Camere se l'utente ha accesso alle camere (`_current_event_header_ctx` in `portal_orders.py`); poi il saldo grande con il riepilogo accanto, la preferenza di rimborso a riquadri selezionabili (radio `refund_method` invariati, nascosti visivamente) e i movimenti con l'importo a pillola verde/rossa. Test in `test/test_credit_public.py`.

**Movimenti raggruppati (dalla v1.84.5).** `_draw_from_wallet` scrive una riga per ogni credito d'origine da cui attinge (`origin_entry_id`, fee per origine), e lo storno all'annullamento fa lo stesso: un'operazione può quindi produrre più righe. La pagina utente le raggruppa per stesso secondo, `entry_type` e `related_order_id` (`credit_history` in `portal_orders.py`, query aggregata con somma degli importi); il registro resta riga per riga e le pagine admin mostrano il dettaglio.

**Metodi di restituzione attivabili (dalla v1.84.4).** In Impostazioni > Pagamenti, card "Rimborsi agli utenti e commissioni in uscita" di Bonifico bancario e di PayPal, gli interruttori `REFUND_WIRE_ENABLED` e `REFUND_PAYPAL_ENABLED` (default attivi, seedati da `init-setup.py:seed_settings` anche tramite `upgrade-db.py`) decidono quali metodi l'utente può scegliere nella pagina del credito residuo e nel modale di annullamento ordine. Il salvataggio delle impostazioni rifiuta la combinazione con entrambi spenti; `enabled_refund_methods()` (`credit_service`) ricade comunque sul bonifico se il DB fosse modificato a mano. Quando un metodo viene disattivato, nello stesso salvataggio tutti gli utenti che l'avevano scelto passano al metodo rimasto e il dato del metodo spento viene cancellato (IBAN e intestatario, oppure email PayPal) con `migrate_refund_preferences_off`; il dato del metodo rimasto, se già presente, resta. Il numero di utenti spostati compare nel messaggio di conferma e nel Registro Attività (`setting.refund_method_migration`). Una preferenza vale solo con un metodo attivo e i suoi dati compilati (`has_valid_refund_preference`); altrimenti conta come assente: la pagina del credito avvisa e preseleziona un metodo attivo, il modale di annullamento e il controllo delle camere chiedono di nuovo il metodo, e `parse_refund_preference_from_form` rifiuta un metodo disattivato. Lo staff vede comunque il metodo salvato nella coda rimborsi e può rimborsare con qualsiasi mezzo. Test in `test/test_refund_methods_enabled.py`.
