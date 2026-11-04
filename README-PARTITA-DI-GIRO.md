# Partita di giro: opzioni, gadget e camere

Denaro incassato dall'associazione per conto di terzi (hotel, strutture, fornitori) e da girare a loro: non è ricavo dell'associazione. Dalla v1.112.0 la regola vale anche per opzioni e gadget marcati "Escluso (partita di giro)", non solo per le camere.

English version: [`README-PASS-THROUGH_EN.md`](README-PASS-THROUGH_EN.md). Spec: `docs/superpowers/specs/2026-10-17-partita-di-giro-opzioni-gadget-design.md`.

## Regola unica

Modulo `app/services/pass_through.py`, importato da RUNTS, ricevute e income-stats. Una riga d'ordine (`OrderItem`) è partita di giro se vale una di:

1. l'ordine ha `order_kind` in `Order.NON_REVENUE_ORDER_KINDS` (soggiorni e conguagli camera);
2. ha un `RuntsIncomeOverride` senza voce ("Escludi (partita di giro)" nel rendiconto). Con un override verso una voce di entrata la riga non è mai partita di giro, qualunque cosa dica il catalogo. Dalla v1.148.0 l'override vale per RUNTS, ricevute e income-stats; senza override si passa ai punti 3 e 4;
3. ha `option_id` e l'`EventOption` collegata ha `runts_line_id` NULL;
4. ha `gadget_id` e il `Gadget` collegato ha `runts_line_id` NULL (varianti e gadget inclusi nel biglietto ereditano dal gadget).

Riconoscimento solo tramite il collegamento `option_id`/`gadget_id`, mai dal testo della descrizione: le righe storiche con sola descrizione (Back2Fun, evento 1) restano incasso dell'associazione.

| Funzione | Ritorna |
| --- | --- |
| `is_pass_through_item(item)` | True se la riga è partita di giro (non controlla `is_void`) |
| `pass_through_items(order)` | Righe vive (`is_void` False) di partita di giro |
| `pass_through_total(order)` | Somma delle righe di partita di giro; per gli ordini camera l'intero `total_amount` |
| `is_pass_through_only(order)` | True per gli ordini camera, oppure se esiste almeno una riga viva non-bundle e tutte le righe vive non-bundle sono partita di giro (un ordine di soli bundle non lo è) |
| `receipt_amount(order)` | `total_amount` meno `pass_through_total`, mai negativo; 0 per gli ordini camera |

Impostazione: menu "Classificazione RUNTS" di opzioni (`admin/event_detail/shop.html`) e gadget (`admin/gadgets/list.html`), voce vuota "Escluso (partita di giro)". Una nuova opzione parte preselezionata sulla voce della regola generale (`RuntsCategoryMapping` per `item_type='option'`, `_default_option_runts_line_id` in `admin/events.py`); "Escluso" va scelto esplicitamente. Le opzioni esistenti non vengono modificate.

## RUNTS (Modello D)

`get_effective_line` (`app/runts_report_service.py`): opzione o gadget collegato con `runts_line_id` NULL → `None` (escluso), senza ripiego sulla regola generale per `item_type`. Il ripiego resta solo per le righe senza collegamento al catalogo. `RuntsIncomeOverride` (eccezione per singola riga) resta prioritaria. Anni fiscali chiusi invariati (`frozen_income_snapshot`).

Override per singola riga (dalla v1.148.0): `runts_override`, `runts_override_bulk` e `runts_override_remove` (`admin/runts.py`) fotografano prima della modifica quali righe sono partita di giro e, dopo il commit, riemettono con `reissue_receipt_snapshot` la ricevuta viva degli ordini `paid` in cui una riga è entrata o uscita dalla partita di giro (stessa data d'incasso). Se l'ordine resta di sola partita di giro la ricevuta si annulla senza sostituta. Gli ordini di eventi già conclusi (`end_date` passata) non si riemettono: la ricevuta consegnata resta quella e l'override cambia solo il RUNTS (avviso con il conteggio). Non riemesse e segnalate allo staff come "da controllare": utenti anonimizzati GDPR e ricevute senza `payment_date`, come nello script di riemissione. Gli anni fiscali chiusi restano bloccati come prima. L'anno di appartenenza si legge dalla ricevuta viva, o dall'ultima se l'ordine non ne ha più.

## Ricevute

- `Receipt.set_items_snapshot` salta le righe di partita di giro; `Receipt.total_amount = receipt_amount(order)`.
- Coupon su ordine con righe di partita di giro: lo sconto si applica prima alla parte dell'associazione e mai oltre (riga coupon limitata al totale delle righe in ricevuta, ricevuta mai negativa).
- `generate_receipt_for_order` ritorna `None` per gli ordini `is_pass_through_only` (nessuna ricevuta, come le camere).
- `receipt_payment_label`: il credito residuo si considera speso prima sulla parte dell'associazione ("Credito Residuo" se `credit_applied >= receipt_amount`).
- Correzione del metodo/totale dal dettaglio ordine admin: `order.receipt.total_amount = receipt_amount(order)`.

### Prova di pagamento senza ricevuta

`was_genuinely_paid` (`credit_service.py`): per gli ordini non camera (e non conguaglio tier) la prova è la ricevuta (anche annullata) oppure `order.transaction_code`, scritto da `_finalize_successful_payment` su ogni ordine finalizzato. Il `transaction_code` vale per qualunque ordine, non solo per quelli `is_pass_through_only`: quella regola si ricalcola dal `runts_line_id` attuale, e una riclassificazione successiva dell'opzione farebbe perdere la prova di pagamento di un ordine di sola cena senza ricevuta. Annullamenti, credito e rimborsi riconoscono quindi come pagato un ordine di sola cena. Gli importi di rimborso/credito restano calcolati su `order.total_amount` (quanto pagato dall'utente, partita di giro compresa).

Download della ricevuta (dettaglio ordine, biglietti, dettaglio utente admin, allegato email d'ordine): solo con una ricevuta viva (`order.live_receipt`). Un ordine di sola cena la cui ricevuta è stata annullata dallo script resta pagato ma senza pulsante "Scarica Ricevuta".

Annullamento di una riga (`void_order_item_and_reissue_receipt`): per una riga di partita di giro di un ordine con ricevuta si abbassa solo `order.total_amount`, senza annullare e riemettere la ricevuta (che non contiene la riga), purché il totale della ricevuta coincida con `receipt_amount(order)`; altrimenti (ricevuta storica che includeva la riga) si riemette come per le altre righe.

Dettaglio ordine admin (`update_payment_method`): l'ID transazione si inserisce o modifica solo su ordini `paid` o `pending_cancellation`. Su un ordine non pagato verrebbe preso come prova di pagamento e genererebbe credito all'annullamento.

Checkout del carrello dallo staff (`user_cart_checkout`, `admin/users.py`): le righe d'ordine copiano `option_id`, `gadget_id`, `variant_id` e `is_ticket_bundle` come il checkout utente, quindi la regola vale anche per gli ordini creati dallo staff.

### Eventi dei gateway

- Lookup Stripe/PayPal dell'ordine: `Order.transaction_code` anche per gli ordini senza ricevuta, ricevuta come ripiego per lo storico.
- Controllo giornaliero PayPal (`_paypal_scan_targets`): oltre agli ordini PayPal attivi con ricevuta degli ultimi 60 giorni (filtro su `Receipt.created_at`), anche gli ordini PayPal attivi senza ricevuta che sono `is_pass_through_only` (dal `transaction_code` dell'ordine). Per questi la finestra si misura su `Order.updated_at`, aggiornato dalla finalizzazione del pagamento (con `created_at` come ripiego): un ordine vecchio pagato di recente resta controllato. Mai i figli `-CHILD` né le camere. Vedi [`README-EVENTI-GATEWAY.md`](README-EVENTI-GATEWAY.md).
- `orders_paid_by_transaction`: un figlio unified senza ricevuta si seleziona dal suo `transaction_code`.

## Statistiche introiti (`/admin/finance/income-stats`)

- Lordo, netto (meno commissioni), "Di cui pagato con credito" e flussi per gateway comprendono tutto il denaro transitato, ordini camera inclusi (prima esclusi). Le commissioni sono quelle congelate su `Order.gateway_fee_amount`; i figli unified (`-CHILD`, letto da `Order.transaction_code` con ripiego sulla ricevuta) non contano come transazione.
- Riepilogo su due righe flex (`.ee-fin-tiles-row`, i riquadri occupano tutta la riga): 1) Incasso lordo, Netto, Credito residuo speso (credito degli utenti usato per pagare, già compreso nel lordo), Quote associative; 2) Netto senza partita di giro (netto − partita di giro), Partita di giro (quota del lordo da girare a strutture e fornitori, `stats['pass_through_total']`), Totale commissioni (lordo − netto, con l'elenco dei metodi che hanno commissioni).
- Flussi di cassa in flex (`.ee-fin-gateways`): i riquadri dei metodi di pagamento occupano tutta la riga. Il lordo di ogni metodo è la sola parte passata da quel metodo (totale − `credit_applied`); la parte pagata col credito residuo va nel riquadro "Credito" (senza commissioni). Le commissioni restano quelle registrate sull'ordine.
- "Credito da restituire" (seconda riga, prima di Totale commissioni): somma dei saldi positivi di `CreditLedgerEntry` per utente, globale (non filtrata per evento/periodo).
- Ogni riquadro del riepilogo ha un tooltip esplicativo (`stat_tile(..., tooltip=...)`, attributo `title`).
- Ricerca movimenti (`admin.search_transactions`): riepilogo sempre visibile su tutti i risultati del filtro (`summary`: movimenti trovati, importo totale, pagati con numero e importo).
- Badge aggiuntivi: riga nella tabella "Merchandising & Gadget" (ricerca movimenti su "Supplemento Badge"), non più riquadro a sé.
- Box "Partita di giro" nei dettagli: Camere (soggiorni e conguagli, riga senza link alla ricerca movimenti), Opzioni (per opzione), Altro (gadget), con quantità, importo e totale. Le stesse righe non compaiono in "Opzioni Extra" / "Merchandising & Gadget". Righe annullate escluse.
- Il Rapporto spese/ingressi (`_compute_event_net_income`) continua a escludere gli ordini camera: invariato.

## Riemissione delle ricevute già emesse

Script una tantum `connet-suite/reissue_pass_through_receipts.py`.

| Comando | Effetto |
| --- | --- |
| `docker exec connet_web python reissue_pass_through_receipts.py` | Prova: elenco, nessuna modifica |
| `docker exec connet_web python reissue_pass_through_receipts.py --apply` | Annulla e riemette |

- Criterio: ricevuta viva il cui ordine ha almeno una riga viva legata a opzione/gadget con `runts_line_id` NULL ancora presente nello `items_snapshot` (confronto descrizione + totale riga, con conteggio delle righe ordinarie con la stessa chiave). Dopo la riemissione la riga non è più nello snapshot: la seconda esecuzione non trova nulla (idempotente).
- Riemissione con `reissue_receipt_snapshot`: vecchia ricevuta `is_void` (motivo "Ricevuta riemessa senza le voci di partita di giro"), nuova ricevuta con numero progressivo dell'anno corrente e stessa `payment_date`.
- Ordine composto solo da partita di giro: ricevuta annullata, nessuna nuova ricevuta ("annullata, nessuna nuova ricevuta (solo partita di giro)").
- Saltate ed elencate: ordini non `paid`, utenti anonimizzati GDPR (`User.is_gdpr_anonymized`: la ricevuta originale resta il documento legale), ricevute senza `payment_date`, ricevute con data d'incasso in un anno RUNTS chiuso.
- Elencate come `VERIFICARE`, mai riemesse: ricevute vive di ordini pagati con righe di partita di giro non riconosciute nello snapshot ma con `total_amount` diverso da `receipt_amount(order)`.
- La nuova ricevuta prende l'intestatario dal profilo attuale dell'utente (come `reissue_receipt_snapshot` nel cambio tier).
- Output per riga: numero ricevuta, ordine, utente, importo vecchio → nuovo. Nessuna email all'utente: la nuova ricevuta si scarica dai suoi ordini.
- Righe con sola descrizione (senza `option_id`/`gadget_id`) mai considerate.

Deploy: backup del DB → deploy → `pybabel compile` e riavvio di web, worker e worker_high (`docker compose up -d --force-recreate web worker worker_high`) → prova → controllo dell'elenco → `--apply`.

Test: `test/test_pass_through_rule.py`, `test/test_runts_pass_through_options.py`, `test/test_receipt_pass_through.py`, `test/test_option_default_runts_line.py`, `test/test_income_stats_pass_through.py`, `test/test_reissue_pass_through_receipts.py`, `test/test_pass_through_final_review_fixes.py`.
