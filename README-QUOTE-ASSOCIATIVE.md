# Quote associative a periodi

Dalla v1.101.0 (spec `docs/superpowers/specs/2026-10-12-quote-associative-periodi-design.md`) ogni quota associativa è un periodo con data di inizio e di fine. Il biglietto di un evento richiede che i periodi dell'utente coprano ogni giorno dell'evento.

English version: [README-MEMBERSHIP-PERIODS_EN.md](README-MEMBERSHIP-PERIODS_EN.md).

## Modello

Tabella `membership_periods` (modello `MembershipPeriod`, `app/models/user.py`):

| Colonna | Note |
| --- | --- |
| `user_id` | il periodo è dell'utente, non della versione del profilo |
| `valid_from`, `valid_until` | date locali, estremi inclusi |
| `order_item_id` | riga d'ordine che l'ha pagato (NULL per forzature staff) |
| `source` | `purchase` (acquisto), `admin` (forzatura staff), `legacy` (ricostruito dallo storico) |
| `revoked_at` | revoca dello staff, espulsione/dimissioni o annullamento dell'ordine |

`UserProfile.membership_paid` è un valore derivato, aggiornato solo da `sync_profile_membership`. Vale l'inizio del periodo che copre oggi; altrimenti l'inizio dell'ultimo periodo già iniziato; altrimenti NULL.

Ripiego per i profili senza alcun periodo (dati non migrati, test storici): `membership_paid` vale come un periodo senza inizio che termina alla scadenza calcolata, cioè la regola precedente. Il primo periodo vero (acquisto, forzatura, revoca) trasforma prima quel valore in un periodo `legacy` (`ensure_legacy_period`). Con almeno un periodo, anche revocato, il ripiego non si usa più.

## Regole

Tutta la logica è in `app/services/membership_service.py`. Le date sono locali: `local_today()`, `event_range(event)`.

- `MEMBERSHIP_EXPIRY_MODE=calendar`: per ogni anno solare toccato dall'evento e non coperto si aggiunge la quota di quell'anno, valida dall'1/1 al 31/12. Gli anni non toccati dall'evento non si comprano.
  - Evento a luglio 2027, tessera 2026: quota 2027.
  - Evento 31/12/2029–2/1/2030 senza tessera: quote 2029 e 2030.
- `MEMBERSHIP_EXPIRY_MODE=rolling`:
  - la catena parte dal primo giorno, da oggi in avanti, non coperto: oggi se l'utente non è socio, altrimenti il giorno dopo la scadenza (estensione);
  - si aggiungono periodi di 365 giorni finché l'ultimo arriva oltre la fine dell'evento;
  - un buco tra due periodi viene riempito.
- Evento già iniziato: conta la copertura da oggi alla fine; i giorni passati non si comprano.
- Etichette (`period_label`): "Quota Associativa 2027" (calendar), "Quota Associativa dal 12/10/2026 al 11/10/2027" (rolling). Sono la descrizione della riga d'ordine e della ricevuta.

| Funzione | Uso |
| --- | --- |
| `needed_periods(user, event)` | quote da comprare per l'evento |
| `covers_event(user, event)` | acquisti (carrello, POS, cessione): copertura da oggi/inizio alla fine |
| `member_for_event(user, event)` | accessi legati a un evento (camere, programma "solo soci", condizione `valid_membership` del menu bot sull'evento attivo): socio oggi **oppure** evento coperto |
| `is_member_on(user, day)` | validità in un giorno; `UserProfile.is_membership_valid` = oggi |
| `coverage_bulk(user_ids)` | precaricamento per elenchi (utenti, export, dashboard, libro soci, assemblee) |
| `member_on_filter(User.id)` | condizione SQL "socio oggi" per filtri elenco utenti e comunicazioni |

## Acquisto e pagamento

- Carrello (`shop.event_save_cart`, `shop.buy_membership_only`): `add_membership_cart_items` sostituisce le righe quota con una riga per periodo, con `details = {label, valid_from, valid_until}`.
- Checkout: `portal_checkout.build_membership_order` crea l'ordine quota (root, `event_id=None`) con una `OrderItem` per periodo; il totale è la somma.
- Cassa POS (`pos_service`): la quota resta una sola casella; la vendita crea le righe di `membership_periods_for_sale`. Senza evento: l'anno corrente (calendar) o 365 giorni da oggi (rolling).
- Pagamento (`_finalize_successful_payment` → `grant_membership_for_order`): crea i periodi ricalcolando le date al momento del pagamento, prima di emettere la ricevuta.
  - Rolling: la catena parte dal primo giorno non coperto alla data del pagamento (bonifico in ritardo incluso).
  - Calendar: resta l'anno scelto. Se è già coperto da un altro periodo, non si crea un doppione e parte `send_staff_alert` (rimborso manuale).
  - Idempotente per `order_item_id`.
- Checkout forzato dallo staff (`admin.user_cart_checkout`): stessa assegnazione, prima della ricevuta. Un ordine quota figlio pagato insieme al padre (flusso unified o POS) riceve i periodi nel ciclo dei figli di `_finalize_successful_payment`.
- Ricalcolo al pagamento (`process_payment`): se il carrello ha righe quota, si ricalcolano prima di creare gli ordini; se le date cambiano (quota pagata altrove) si torna al riepilogo, e un carrello che resta vuoto riporta alla pagina evento.
- Righe considerate quote: `item_type='membership'`, oppure descrizione "Quota Associativa"/"Membership" solo per righe storiche senza `item_type`. Gli ordini senza evento che non sono quote (donazioni del checkout staff) non creano periodi.
- Etichetta in ricevuta: resta quella del checkout, nella lingua di chi ha comprato, se le date non cambiano.
- Annullamento (`cancel_order_cascade`): `revoke_membership_for_order` revoca i periodi solo degli ordini annullati in modo definitivo; una richiesta in attesa dello staff (`pending_cancellation`) non tocca la tessera.
- Cascata dopo l'annullamento di una quota: le altre quote non si annullano mai (`is_membership_order`). Gli altri ordini attivi si annullano solo se le quote rimaste (`coverage_without_orders`) non li coprono più: un ordine con evento non concluso se l'evento resta scoperto, un ordine senza evento se l'utente non è più socio oggi. Le donazioni pure restano sempre. Prima ogni annullamento di una quota annullava tutti gli altri ordini, comprese le altre quote.

### Acquisti dopo il biglietto (dalla v1.149.0)

Ogni cosa da pagare per un evento richiede la quota che ne copre il periodo, anche per chi ha già il biglietto. La quota funziona come un abbonamento per anno: si chiedono solo i periodi mancanti tra le date dell'evento (`needed_periods`). I biglietti non hanno giorni propri, quindi conta sempre il periodo dell'evento.

- Controllo unico: `renewal_needed_message(user, event)` in `membership_service`, None se `covers_event`, altrimenti il messaggio con le quote mancanti.
- Punti d'ingresso (utente, non staff né cassa):
  - `shop.event_save_cart`: accessori nuovi (`_has_real_accessory_selection`), prima di qualsiasi modifica. Rimozioni e riduzioni di opzioni e gadget restano libere, perché danno credito.
  - `request_tier_change`: solo upgrade con conguaglio positivo.
  - `process_payment`, ramo carrello accessori: ultima difesa per carrelli preparati prima.
  - `user_rooms.buy_room_start` e `buy_room_confirm`: camera comprata dopo il biglietto. Nel secondo il carrello resta, così dopo il rinnovo si riprende.
  - `api_add_paid_fursuit_badge`: JSON 403 con `membership_needed: true`, prima di creare il badge.
  - `create_date_change_request` (solo estensione con conguaglio) e `create_type_change_request` (solo aumento): valgono per sito e bot.
- Pagina evento: chi ha il biglietto pagato e non è coperto vede un avviso con il pulsante "Rinnova la quota associativa" (`shop.buy_membership_only` con `return_to=event`, che in caso di evento concluso o quota già valida torna alla pagina evento invece che alle cessioni).

## Staff

- Forza (`admin.user_force_membership`): `grant_admin_period(user, anno)`, periodo `admin` dall'1/1; per l'anzianità vale come pagato l'1/1 di quell'anno (o oggi, se l'anno è futuro).
- Revoca, espulsione e dimissioni: `revoke_current_and_future(user)`, revoca dei periodi che finiscono da oggi in poi.
- Scheda Membership: stato di oggi, date del periodo in corso ed elenco di tutti i periodi (origine, ordine, revoca).

## Assemblee e libro soci

- Anzianità (`continuous_membership_since`, statuto art. 7, 3 mesi): parte dal **giorno del pagamento** (`created_at` del periodo), oppure dall'inizio della quota se è per un periodo futuro. Una quota calendar vale dall'1/1 per biglietti e camere, ma chi paga a novembre è iscritto da novembre; una quota 2027 pagata a ottobre 2026 conta dal 2027. L'uscita (espulsione/dimissioni) taglia sulla data di creazione del periodo; resta la tolleranza di 30 giorni tra un periodo e il successivo.
- Elettorato: serve un periodo che copra la data della prima convocazione.
- Libro soci: stato `attivo` se un periodo copre oggi.

## Migrazione dei dati

`upgrade-db.py` chiama `backfill_membership_periods()` dopo l'upgrade. È idempotente: salta gli utenti che hanno già un periodo.

- Ordini quota pagati: periodo `legacy` con `order_item_id` e `created_at` uguale al pagamento.
- `membership_paid` non coperto: periodo `admin`.
- Tessere revocate (`membership_paid` NULL con ordini): periodi correnti/futuri revocati.

Il riepilogo viene scritto nel log (`🪪 Quote a periodi: {...}`).

Prima e dopo il deploy va confrontato il numero di soci validi oggi: con la modalità calendar e nessun ordine per l'anno successivo i due numeri coincidono.
