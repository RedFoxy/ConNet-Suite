# Eventi dei gateway di pagamento (Stripe e PayPal)

*[Read in English](README-GATEWAY-EVENTS_EN.md)*

Gestione automatica di quanto succede su Stripe e PayPal **dopo** l'incasso: rimborsi, storni, contestazioni, segnalazioni di frode, rimborsi non riusciti. Dalla v1.53.0.

Codice: `app/services/gateway_events_service.py` (logica), `app/blueprints/portal/portal_webhooks.py` (`process_stripe_event`, `process_paypal_event`), `app/cron.py` (Task 11).

## Indice

1. [Regole](#regole)
2. [Eventi gestiti](#eventi-gestiti)
3. [Sospensione dell'ordine](#sospensione-dellordine)
4. [Annullamento automatico](#annullamento-automatico)
5. [Idempotenza](#idempotenza)
6. [Controllo giornaliero](#controllo-giornaliero)
7. [Token di accesso PayPal e verifica della firma (v1.135.0)](#token-di-accesso-paypal-e-verifica-della-firma-v11350)
8. [Configurazione dei webhook](#configurazione-dei-webhook)
9. [Modelli del database](#modelli-del-database)

## Regole

| Situazione | Soldi | Azione |
|---|---|---|
| Contestazione aperta, segnalazione di frode | Bloccati o a rischio | Ordine e collegati **sospesi**, avviso urgente allo staff, notifica all'utente |
| Contestazione chiusa a favore dell'associazione | Trattenuti | Sospensione rimossa, avviso allo staff, notifica all'utente |
| Rimborso totale, storno, contestazione persa | Restituiti | Ordine e collegati **annullati**, senza credito per la parte rimborsata dal gateway |
| Rimborso parziale | Restituiti in parte | Solo avviso e nota: decide lo staff |
| Rimborso non riuscito (Stripe) | Non restituiti | Avviso: il pagante va rimborsato con un altro metodo |
| Pagamento rifiutato (PayPal, ordine ancora da pagare) | Mai incassati | Camere sbloccate, utente avvisato per riprovare |
| Incasso su un ordine non attivo (es. annullato dal cron per timeout mentre l'utente pagava) | Incassati | Avviso: riattivare l'ordine o rimborsare |
| Incasso su un ordine **già pagato** con un'altra transazione (due schede, capture PayPal in sospeso chiusa dopo un pagamento con carta) | Incassati due volte | Nota sull'ordine + avviso allo staff: rimborsare il secondo incasso dal gateway (dal 02/10/2026, `alert_possible_double_charge`) |

Ogni evento aggiunge una riga con data in `Order.admin_notes` e invia `send_staff_alert` (email e Telegram) e la notifica in-app `staff_gateway_payment_event` a chi ha `finance.refund`.

## Eventi gestiti

| Stripe | PayPal | Effetto |
|---|---|---|
| `checkout.session.completed` | `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED` | Conferma del pagamento (vedi README-SICUREZZA.md) |
| `charge.refunded` (`refunded: true`) | `PAYMENT.CAPTURE.REFUNDED` (capture `REFUNDED`) | Annullamento |
| `charge.refunded` (`refunded: false`) | `PAYMENT.CAPTURE.REFUNDED` (capture `PARTIALLY_REFUNDED`) | Avviso |
| — | `PAYMENT.CAPTURE.REVERSED` | Annullamento |
| — | `PAYMENT.CAPTURE.DENIED` | Avviso; se `pending_payment` sblocco camere e notifica `payment_denied` |
| `charge.dispute.created` | `CUSTOMER.DISPUTE.CREATED` | Sospensione (`dispute`) |
| — | `CUSTOMER.DISPUTE.UPDATED` | Avviso con il nuovo stato |
| `charge.dispute.closed` `won`/`warning_closed` | `CUSTOMER.DISPUTE.RESOLVED` (altri esiti) | Sospensione rimossa |
| `charge.dispute.closed` `lost` | `CUSTOMER.DISPUTE.RESOLVED` `RESOLVED_BUYER_FAVOUR`/`ACCEPTED` | Annullamento |
| `radar.early_fraud_warning.created` | — | Sospensione (`fraud_warning`) |
| `charge.refund.updated` / `refund.updated` / `refund.failed` con `status: failed` | — | Avviso |

Risalita all'ordine del portale:
- Stripe: `payment_intent` → `Receipt.transaction_code`, oppure `Order.transaction_code` per gli ordini senza ricevuta di sola partita di giro (dalla v1.112.0, vedi README-PARTITA-DI-GIRO.md); per le camere, Checkout Session con quel `payment_intent` → `client_reference_id`. Per la segnalazione di frode senza `payment_intent`, dalla `charge`.
- PayPal: capture (`get_capture`) → `supplementary_data.related_ids.order_id` → ordine PayPal (`get_order`) → `purchase_units[0].reference_id`. Contestazioni: `disputed_transactions[0].seller_transaction_id` è la capture.

Errore dell'API del gateway durante l'elaborazione: HTTP 500, il gateway ritenta.

## Sospensione dell'ordine

Campi `Order.payment_hold_reason` (`dispute`, `fraud_warning`, `refund_unresolved`), `payment_hold_ref`, `payment_hold_at`, impostati sull'ordine e su tutti i discendenti non annullati.

`Order.payment_hold_user_id` è **chi ha pagato** (`get_receipt_owner_user_id`): dopo una cessione del biglietto non è l'intestatario attuale. `User.has_payment_hold` è vero se l'utente è il pagante di un ordine `paid`/`pending_cancellation` sospeso. Effetti per il pagante:
- acquisti e pagamenti: `process_payment`, `choose_payment_method`, `pay_order_retry` rimandano all'elenco ordini; il decoratore `no_payment_hold` copre le rotte che chiudono l'operazione anche col solo credito (`buy_room_confirm`, `buy_membership_only`, badge post-vendita `api_add_post_sale_badge`/`api_add_paid_fursuit_badge`, annullamento camera `create_cancellation_route`);
- modifiche: `request_tier_change`, `request_option_removal`, `request_gadget_quantity_reduction` (non da staff), `create_date_change_request`, `create_type_change_request` rifiutano la richiesta (vale anche per il bot Telegram); annullamento camera da Telegram rifiutato;
- cessione del biglietto: `can_transfer_order` la rifiuta (anche al momento dell'esecuzione di una cessione già richiesta);
- annullamento con credito o rimborso: `Order.can_be_cancelled` è falso sugli ordini sospesi; lo staff non può accettare la richiesta di rimborso (`process_refund`) né annullare dal dettaglio ordine (`cancel_order`, `change_status` ad annullato, `resolve_tier_and_cancel`) finché la sospensione è attiva: il credito si sommerebbe al rimborso della contestazione persa.

Check-in: `checkin_perform` rifiuta il check-in se l'ordine stesso è sospeso (anche se ceduto: il biglietto non è più valido) o se l'intestatario ha un pagamento contestato; la schermata di check-in mostra "PAGAMENTO CONTESTATO". Avviso anche nel dettaglio ordine dell'utente e in quello admin.

Il nuovo intestatario di un biglietto ceduto non viene bloccato negli acquisti; la notifica di sospensione va al pagante. L'utente può ancora accedere al portale e vedere i suoi ordini.

Rimozione: automatica alla chiusura della contestazione a favore dell'associazione; manuale con il pulsante "Rimuovi sospensione" nel dettaglio ordine admin (permesso `finance.refund`, azione `release_payment_hold`, audit `order.payment_hold_released`). Lo sblocco parte sempre dalla radice dell'albero (`order_path`), anche se avviato da un ordine figlio. Una segnalazione di frode Stripe non ha un evento di chiusura: si rimuove a mano, oppure con l'esito della contestazione che segue (una segnalazione di frode successiva non sostituisce il riferimento di una contestazione già aperta; la chiusura di una contestazione rimuove anche le sospensioni per frode).

I webhook possono arrivare fuori ordine: all'apertura di una contestazione si rilegge lo stato attuale (`stripe.Dispute.retrieve`, `GET /v1/customer/disputes/{id}`): se è già chiusa non si sospende (solo avviso).

Contestazione su un ordine **già annullato**: se l'ordine era stato davvero pagato (`was_genuinely_paid`: con l'annullamento è stato emesso credito), la sospensione viene scritta comunque sull'ordine annullato e `User.has_payment_hold` (che dal 02/10/2026 non guarda lo stato dell'ordine) blocca acquisti, credito e rimborsi finché la contestazione non è chiusa; l'utente riceve la notifica "Credito sospeso". Se la contestazione è vinta la sospensione si toglie da sola; se è persa (soldi tornati al pagante) resta finché lo staff non registra il rimborso del credito e la toglie a mano dal dettaglio ordine. Un ordine annullato **mai pagato** produce solo un avviso.

## Annullamento automatico

`cancel_for_returned_funds` chiama `cancel_order_cascade(order, force=True, externally_refunded_order_ids=...)`:
- annulla l'ordine e tutti i discendenti (camere, figli unificati, gadget, badge...), con rilascio camere/coupon, ricevute annullate, ricalcolo tessera, promozione lista d'attesa, come un annullamento admin;
- **non genera credito** per gli ordini pagati con la transazione rimborsata (`orders_paid_by_transaction`): l'ordine stesso, i figli con ricevuta `<txn>-CHILD` e le camere pagate insieme (incluse finché la somma resta entro l'importo incassato);
- genera il credito normale per i discendenti pagati a parte con un'altra transazione;
- restituisce sempre il credito residuo eventualmente usato per pagare (il gateway rimborsa solo la sua parte).

Se l'annullamento automatico non è possibile (`TicketTierChangeAlreadyExecutedError`), l'ordine viene sospeso con motivo `refund_unresolved` e lo staff lo annulla a mano; l'evento resta registrato (`_restore_pending_gateway_events`), quindi il controllo giornaliero non lo ripropone.

Credito già emesso in passato per riduzioni sugli ordini rimborsati (cambio tier, opzioni, gadget, notti camera): non viene stornato in automatico; l'avviso allo staff riporta l'importo da verificare e stornare a mano se non ancora speso o rimborsato.

PayPal `CUSTOMER.DISPUTE.RESOLVED` a favore del pagante annulla solo se la capture risulta `REFUNDED`/`REVERSED`; con rimborso parziale o non ancora registrato si limita ad avvisare e la sospensione resta. Biglietto ceduto: viene annullato comunque (l'incasso non c'è più) e l'avviso lo segnala. Ordine già annullato: solo avviso (se il rimborso sul gateway corrisponde a un credito già emesso, va registrato come rimborso erogato, vedi README-RIMBORSI.md); se sull'ordine c'è una sospensione (contestazione aperta dopo l'annullamento) viene mantenuta e l'avviso chiede di stornare il credito prima di toglierla.

L'utente riceve la notifica `order_cancelled_gateway_refund` (non l'email standard di annullamento, che parlerebbe di credito).

## Idempotenza

Tabella `payment_gateway_events` (`PaymentGatewayEvent`), vincolo unico su `(gateway, event_ref)`. `record_gateway_event` registra l'evento nella stessa transazione dell'azione: un webhook ripetuto, o lo stesso evento ritrovato dal controllo giornaliero, non viene applicato due volte; se l'azione fallisce l'evento resta da elaborare. Riferimenti usati: id della charge/dispute/refund/capture con un suffisso per tipo (es. `dp_123:created`, `dp_123:closed`, `ch_1:refunded:5000`).

## Controllo giornaliero

Cron Task 11, una volta al giorno (`cache.add('cron:reconcile_gateways', …, 23h)`), `reconcile_gateways(days=3)`:
- Stripe: `stripe.Event.list` degli ultimi 3 giorni per i tipi gestiti (gli eventi esistono su Stripe a prescindere dal webhook, per 30 giorni), elaborati in ordine cronologico con `process_stripe_event`. Recupera anche i pagamenti con carta confermati solo dal webhook mancante (`checkout.session.completed`).
- PayPal: `GET /v1/notifications/webhooks-events` degli ultimi 3 giorni, elaborati con `process_paypal_event` (un `CHECKOUT.ORDER.APPROVED` ritrovato viene incassato solo se l'ordine ha ancora `payment_method == 'PayPal'`); in più, per gli ordini PayPal attivi con ricevuta degli ultimi 60 giorni e, dalla v1.112.0, per quelli senza ricevuta di sola partita di giro (dal `transaction_code` dell'ordine, `_paypal_scan_targets`; mai figli `-CHILD` né camere), lettura della capture: `REFUNDED`/`REVERSED` → annullamento (rete di sicurezza indipendente dai webhook). Tetto `PAYPAL_SCAN_MAX` (300) per ciascuna delle due fonti, sui più recenti (ricevute per `created_at`, ordini senza ricevuta per `updated_at`); per gli ordini senza ricevuta il tetto si applica dopo il filtro "solo partita di giro" (v1.116.2).
- Errori: tra gli avvisi non bloccanti del cron.

Gli eventi letti dalle API non passano dalla verifica della firma: arrivano da una chiamata autenticata del portale al gateway.

## Token di accesso PayPal e verifica della firma (v1.135.0)

`PayPalService` (`app/payments.py`) tiene l'access token sull'istanza: `get_access_token` (alias `_access_token`) lo richiede una volta e lo riusa fino a `expires_in - 60 s`; se è scaduto, o se una chiamata risponde 401, lo richiede di nuovo e ripete la chiamata una sola volta (`_authed`). Nessuna cache tra processi né a livello di modulo. Token non ottenuto: `None` e avviso staff. La richiesta del token ha timeout di 8 s.

La verifica della firma del webhook è `PayPalService.verify_webhook_signature(headers, body, webhook_id)` (chiamata `/v1/notifications/verify-webhook-signature`): firma non valida risponde 400, errore di verifica o token non ottenibile risponde 500, in entrambi i casi senza elaborazione. `process_paypal_event(..., service=None)` riceve l'istanza del webhook; `_reconcile_paypal` ne usa una sola per tutto il ciclo.

## Configurazione dei webhook

**Stripe** (Sviluppatori → Webhook, separato per modalità test e live), endpoint `https://<dominio>/_stripe/webhook/`, segreto `whsec_…` in `STRIPE_WEBHOOK_SECRET`:
- `checkout.session.completed`
- `charge.refunded`
- `charge.dispute.created`, `charge.dispute.closed`
- `radar.early_fraud_warning.created`
- `charge.refund.updated`

**PayPal** (app REST, separata per sandbox e live), endpoint `https://<dominio>/_paypal/webhook/`, Webhook ID in `PAYPAL_WEBHOOK_ID`:
- `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED`
- `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.CAPTURE.REVERSED`, `PAYMENT.CAPTURE.DENIED`
- `CUSTOMER.DISPUTE.CREATED`, `CUSTOMER.DISPUTE.UPDATED`, `CUSTOMER.DISPUTE.RESOLVED`

Altri eventi sottoscritti vengono ignorati (risposta 200).

## Modelli del database

- `orders.payment_hold_reason` / `payment_hold_ref` / `payment_hold_at` / `payment_hold_user_id` (FK `users`) (migrazione `e1a3c707b054`).
- `payment_gateway_events`: `gateway`, `event_ref`, `kind`, `order_id` (FK `ON DELETE SET NULL`), `created_at`.
