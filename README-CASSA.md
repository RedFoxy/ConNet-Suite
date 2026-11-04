# Cassa POS touch

## Scopo

Interfaccia touch per la vendita in cassa durante gli eventi: l'operatore seleziona il cliente (ricerca o scansione del QR del badge personale) e l'evento, compone un carrello con pulsanti (tessera, biglietti, opzioni, gadget, upgrade, donazioni) e incassa in contanti, bonifico o carta (QR Stripe). Sostituisce la vecchia transazione manuale a riga singola (`/admin/finance/create_transaction` ora mostra la nuova cassa; le route `stripe_pos_*` sono rimosse).

## Accesso e permesso

- Pagina: `/admin/finance/create_transaction` (template `admin/pos_transaction.html`, JS `static/js/admin/pos.js`, CSS `static/css/admin/pos.css`).
- Tutte le route richiedono `@permission_required('finance.create')`. Nessun nuovo slug di permesso.

## Flusso operatore

1. Cliente: ricerca per nome, username, email, n° tessera o codice ordine, oppure "Scansiona badge" (QR del badge personale, risolto tramite `UserProfile.id_member`).
2. Evento (oppure "Nessun evento" per tessera, gadget globali, donazioni). Durante le date di un evento (finestra di `get_event_for_date`: da `EVENT_TRANSACTION_DAYS_BEFORE` giorni prima a `EVENT_TRANSACTION_DAYS_AFTER` dopo) il selettore parte già sull'evento in corso; negli altri giorni parte vuoto e la scelta è obbligatoria. L'elenco contiene solo eventi attivi e non conclusi (più l'evento in corso preselezionato, anche nei giorni dopo la fine).
3. Pulsanti: il catalogo è generato dal server (`pos_catalog`); i prezzi non arrivano mai dal client. Unico importo libero: la donazione (> 0, max 2 decimali, max 10000). Pulsanti compatti a colore pieno: biglietti e upgrade con il colore del tier (`tier_color_for_name`, stessa tabella del portale: Super Sponsor giallo, Sponsor arancio, Exclusive viola, altrimenti verde), tessera blu, opzioni ciano, gadget verde acqua, donazione rosa. Sotto la soglia `LOW_STOCK_WARNING_THRESHOLD` il pulsante diventa rosso con testo bianco e nota "ultimi N" ("ultimo" se ne resta uno); un articolo esaurito è grigio e non cliccabile, senza scritte.
4. Carrello, scelta del metodo di pagamento, INCASSA (sotto il carrello, stessa larghezza; su schermo largo carrello e INCASSA restano fissi sotto la navbar, su telefono INCASSA è fisso in fondo allo schermo).
5. Esito: ricevute inviate via email (e Telegram se collegato), avviso "Badge da ristampare" quando serve.

Cambiando cliente/evento con un carrello pieno, il carrello viene svuotato dopo conferma. Mentre il catalogo si carica griglia e INCASSA sono disabilitati; una risposta arrivata dopo un nuovo cambio di cliente/evento viene scartata. Errori di rete su ricerca, catalogo e incasso mostrano "Errore di comunicazione, riprova.".

## Regole

- Per i biglietti la tessera è obbligatoria: se non attiva viene aggiunta automaticamente la quota (`MEMBERSHIP_FEE`). Se la quota pagata oggi non coprirebbe la durata dell'evento (modalità `calendar`) il rinnovo è possibile solo dal nuovo anno e la vendita è rifiutata.
- La quota a un socio con tessera già valida (per l'evento scelto, o oggi senza evento) è rifiutata ("La tessera è già valida: quota non necessaria."); il pulsante quota è disabilitato.
- Massimo 1 biglietto per cliente ed evento (anche se già presente un ordine attivo).
- Un tier fuori periodo di vendita online è vendibile solo dopo conferma esplicita dell'operatore (`confirm_out_of_window`).
- L'upgrade in cassa richiede un biglietto già pagato; consentito anche a evento iniziato e dopo il check-in (`pos_mode=True` toglie i blocchi "evento iniziato" e "già checked-in"; blocca solo "evento concluso"). In quei casi l'esito mostra l'avviso "Badge da ristampare". Ordine di tipo `ticket_tier_change`, senza mail di conguaglio.
- Opzioni e gadget dell'evento richiedono un biglietto nello stesso carrello oppure già pagato. Con biglietto già pagato finiscono in un ordine accessorio (`extra_badge_fee`, agganciato al biglietto via `attach_order_to_active_ticket`); con biglietto nuovo nell'ordine del biglietto. I gadget inclusi in un tier con varianti chiedono la variante.
- Donazioni: ordine proprio con ricevuta propria, mai collegato ad altri ordini. Con evento: `order_kind='extra_badge_fee'` + `event_id` (conta nelle statistiche evento, non blocca l'acquisto del biglietto). Senza evento: `standard`, `event_id` NULL.
- `requires_approval` dell'evento è ignorato: gli ordini nascono `pending_payment`.
- **Il credito residuo non è mai usato** (`credit_applied = 0.0`).
- Idempotenza: ogni checkout porta un token monouso (`_new_pos_token`); un doppio invio restituisce "Operazione già inviata o scaduta". Il pulsante "Aggiungi" della donazione si disabilita al primo tocco.
- Ordini della cassa lato utente: un ordine con `pos_sale_uid` non si paga, non cambia metodo e (finché non è pagato) non si annulla dal portale utente (`pay_order_retry`, `choose_payment_method`, `change_payment_method`, `update_payment_method`, `cancel_order`): flash "Questo ordine è stato creato in cassa…" e redirect al dettaglio ordine. Gli ordini della cassa già pagati seguono le regole di annullamento normali. Coupon: `order_apply_coupon` rifiuta applicazione e rimozione su qualunque ordine con `pos_sale_uid` (il totale è quello battuto in cassa e del QR Stripe già emesso) e la pagina ordine non mostra il form "Hai un Codice Sconto?".

## Struttura ordini di una vendita

Tutti gli ordini di una vendita nascono `pending_payment` con lo stesso `Order.pos_sale_uid`, lo stesso `Order.pos_operator_id` (operatore loggato, mai azzerato, anche per ordini poi annullati) e lo stesso `payment_method`. Creati in quest'ordine, così la radice è sempre l'id più basso:

| # | Ordine | `order_kind` | `event_id` | Note |
|---|--------|--------------|------------|------|
| 1 | Tessera | `standard` | NULL | radice se presente |
| 2 | Biglietto nuovo (+ opzioni/gadget evento) | `standard` | evento | figlio della tessera (`linked_order_id`/`order_path`), altrimenti radice |
| 3 | Accessori evento su biglietto già pagato | `extra_badge_fee` | evento | agganciato al biglietto |
| 4 | Upgrade tier | `ticket_tier_change` | evento | creato da `request_tier_change`, agganciato al biglietto |
| 5 | Gadget senza evento | `standard` | NULL | standalone |
| 6 | Donazione | `extra_badge_fee` (con evento) / `standard` (senza) | evento / NULL | standalone, ricevuta propria |

`finalize_pos_sale(root, txn)` finalizza la radice (che paga i discendenti) e poi ogni altro ordine ancora pending della vendita, ciascuno con la propria ricevuta tramite `_finalize_successful_payment(..., notify_telegram=False, fixed_fee_already_charged=True)`; invia un solo messaggio Telegram riepilogativo, solo se la chiamata ha pagato almeno un ordine. Le ricevute restano emesse solo da `_finalize_successful_payment`.

Commissione gateway: un solo movimento per tutta la vendita, quindi la quota fissa (es. `FEE_STRIPE_IN_FIXED`) è registrata solo sulla radice; gli altri ordini registrano solo la parte percentuale (`fixed_fee_already_charged=True` → `compute_gateway_fee*(…, is_unified_child=True)`).

Chiusura interrotta a metà (radice `paid`, altri ordini ancora `pending_payment`): `complete_pos_sale_leftovers(root)` li completa con la transazione della ricevuta della radice (o `POS-<pos_sale_uid>`), mai annullandoli. È chiamata da polling Stripe, webhook Stripe e cron (Task 5b). Se in contanti/bonifico la chiusura solleva un errore, la route fa rollback, manda un alert staff con l'uid della vendita e risponde JSON 500 `{error, new_token, pos_sale_uid}`.

Lock di riga: ogni rilettura sotto lock (`_pos_locked_root`, chiusura contanti/bonifico, ciclo di `finalize_pos_sale`, `expire_stale_pos_sales`) usa `with_for_update().populate_existing()`, altrimenti l'identity map di SQLAlchemy restituirebbe lo stato letto prima del lock.

Codici transazione: radice `POS-CONTANTI-<uid>` / `POS-BONIFICO-<uid>` / `payment_intent` Stripe; ogni altro ordine `<txn>-<order_uid>`.

Ogni vendita e ogni annullamento sono scritti nel log azioni staff (`pos.sale` / `pos.cancel`).

## Pagamenti

- Contanti / Bonifico: finalizzati subito dopo la creazione (`finalize_pos_sale`).
- Carta (QR Stripe): `create_pos_stripe_checkout(root)` crea una Checkout Session con `client_reference_id` = `order_uid` della radice e importo = somma degli ordini della vendita (server-side), scadenza 31 minuti (Stripe rifiuta < 30). Il QR contiene l'URL della sessione.
  - Polling: la cassa interroga `GET /admin/finance/pos/stripe_status/<uid>` (`check_pos_stripe_payment`); errori transitori non generano alert staff. Sessione `paid` → finalizzazione; `expired` → annullamento.
  - Webhook: `portal_webhooks.py` riconosce `order.pos_sale_uid`, ricalcola l'importo atteso con `pos_sale_total` e chiude con `finalize_pos_sale` (con `with_for_update()` sulla radice e ricontrollo di `pending_payment`).
  - Riconciliazione: polling, webhook e cron convergono sullo stesso finalizzatore; una vendita già pagata su Stripe viene finalizzata, mai annullata.
- `cancel_pos_sale` non annulla mai una vendita con carta il cui stato Stripe non è verificabile (`PosGatewayError`): la cassa mostra un errore, la vendita resta pending e il cron riprova.
- `cancel_pos_sale` su una radice non più `pending_payment` non tocca nulla, per qualunque metodo: ritorna `paid` se pagata, `cancelled` altrimenti.
- "Riprendi QR" riapre il QR di una vendita in sospeso con url e importo corretti.

## Vendite in sospeso e scadenza

- Elenco "Vendite in sospeso" dell'operatore (`pending_pos_sales`).
- Annullamento manuale: `POST /admin/finance/pos/cancel/<uid>`.
- Cron Task 5b (`expire_stale_pos_sales`): annulla le vendite pending più vecchie di `POS_STALE_MINUTES = 40`, dopo aver verificato lo stato Stripe; se la radice risulta già pagata completa gli ordini rimasti in attesa. Il cron è orario: limite pratico <= 100 minuti.
- L'orario mostrato nell'elenco "Vendite in sospeso" è nel fuso `APP_TIMEZONE` (`utc_naive_to_local_naive`).
- Le vendite in cassa sono escluse dai solleciti di pagamento (Task 4) e dal timeout automatico ordini (Task 5).

## Impostazione `MEMBERSHIP_FEE`

`AppSetting` (default `10.00`), seedata da `init-setup.py`/`upgrade-db.py`. Usata dallo shop, dalla cassa e dalla card quota della pagina evento (`event_detail.html`, variabile `membership_fee`) per la quota associativa (prima 10 euro fissi).

## Migrazione

`c4f1a9d2e7b3`: `orders.pos_sale_uid` e `orders.pos_operator_id`. Applicare con `python upgrade-db.py`; riavviare sia `connet_web` sia `connet_worker`; ricompilare i `.mo`.

## Route e file

| Route (`/admin/finance/pos/...`) | Metodo | Funzione |
|---|---|---|
| `users` | GET | ricerca clienti |
| `user/<id_member>` | GET | cliente da QR badge |
| `catalog` | GET | catalogo pulsanti per cliente+evento |
| `checkout` | POST | crea e (contanti/bonifico) chiude la vendita, o crea il QR carta |
| `stripe_status/<uid>` | GET | polling Stripe |
| `cancel/<uid>` | POST | annulla vendita in sospeso |

- Servizio: `app/services/pos_service.py` (catalogo, validazione, creazione vendita, finalizzazione, Stripe, annullamento, scadenza).
- Route: `app/blueprints/admin/finance.py`.
- Cambio tier in modalità cassa: `request_tier_change(..., pos_mode=True)` (durante l'evento, tier fuori periodo, senza mail di conguaglio).
- Cron: `app/cron.py` Task 5b.

## Test

`test/test_pos_catalog.py`, `test_pos_sale.py`, `test_pos_upgrade.py`, `test_pos_finalizer.py`, `test_pos_stripe.py`, `test_pos_routes.py`, `test_pos_cron.py`, `test_pos_order_columns.py`, `test_tier_change_pos_mode.py`, `test_membership_fee_setting.py`.
