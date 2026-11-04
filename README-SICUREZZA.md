# Invalidazione delle sessioni e disattivazione degli account

*[Read in English](README-SECURITY_EN.md)*

## Indice

1. [Cos'è e perché](#cosè-e-perché)
2. [security_stamp: invalidazione immediata delle sessioni](#security_stamp-invalidazione-immediata-delle-sessioni)
3. [account_disabled: disattivazione manuale di un account](#account_disabled-disattivazione-manuale-di-un-account)
4. [Cosa succede in pratica, per canale](#cosa-succede-in-pratica-per-canale)
5. [Errori operativi da evitare](#errori-operativi-da-evitare)
6. [Modelli e file coinvolti](#modelli-e-file-coinvolti)
7. [Controlli anti-escalation e verifiche introdotte dall'audit del 01/10/2026](#controlli-anti-escalation-e-verifiche-introdotte-dallaudit-del-01102026)
8. [Menu admin allineato ai permessi delle pagine (v1.90.0)](#menu-admin-allineato-ai-permessi-delle-pagine-v1900)
9. [Captcha e anti-spam dei moduli pubblici](#captcha-e-anti-spam-dei-moduli-pubblici)

---

## Cos'è e perché

Prima di questa modifica (19/09/2026, revisione di sicurezza esterna), `load_user()` caricava l'utente da Flask-Login solo per ID, senza mai verificare che la sessione fosse ancora valida. Un cambio password, un reset via email, un'anonimizzazione GDPR o la decisione dello staff di bloccare un account non chiudevano le sessioni già aperte su altri browser o dispositivi: restavano autenticate fino allo scadere del timeout di inattività (`SESSION_TIMEOUT_USER`/`SESSION_TIMEOUT_STAFF`). Non esisteva nemmeno un modo per bannare un account: si potevano al massimo rimuovere i ruoli, ma l'utente poteva ancora fare login e usare le funzioni base.

I meccanismi introdotti sono due: la revoca immediata delle sessioni tramite `security_stamp`, e la disattivazione manuale di un account tramite `account_disabled`.

---

## security_stamp: invalidazione immediata delle sessioni

`User.security_stamp` esisteva già (colonna UUID rigenerata da `update_security_stamp()`) ed era già usata per invalidare i link firmati one-time (conferma email, reset password, trust 2FA): un link vecchio smette di funzionare non appena lo stamp cambia. Non veniva però mai confrontata con la sessione Flask-Login già aperta.

Ora:

- **Al login** (`_login_user_and_bind_session()` in `app/blueprints/auth.py`, unico punto da usare al posto di `login_user()` nudo in quel blueprint) lo stamp corrente viene salvato in `session['security_stamp']`.
- **Ad ogni richiesta successiva**, `check_session_timeout` (`app/__init__.py`, lo stesso `before_request` che gestisce il timeout di inattività) confronta `session['security_stamp']` con `current_user.security_stamp`. Se non combaciano, la sessione viene chiusa immediatamente (`logout_user()` + `session.clear()`, preservando solo la lingua) e la richiesta risponde con `401 SESSION_INVALIDATED` (JSON, per chiamate XHR) o un redirect al login con flash message (richieste browser normali), come per il timeout di inattività.

Qualunque azione chiami `update_security_stamp()` su un utente **diverso** dal chiamante corrente (reset password da staff, anonimizzazione GDPR, disattivazione account) chiude quindi tutte le sue sessioni aperte entro la richiesta successiva, ovunque si trovino.

**Eccezione voluta:** due azioni self-service ruotano lo stamp del proprio stesso account restando comunque loggati nella sessione corrente (`enable_2fa`, `request_disable_2fa_email` in `app/blueprints/user.py`). In questi due casi la route aggiorna subito dopo anche `session['security_stamp']`, altrimenti l'utente verrebbe disconnesso dalla propria azione legittima alla richiesta successiva. Il cambio password self-service (`change_password`) chiama invece `logout_user()` subito dopo e forza sempre un nuovo login, come l'utente si aspetta in quel flusso.

---

## account_disabled: disattivazione manuale di un account

Nuova colonna booleana su `users` (default `False`), **non chiamata `is_active`** per non confonderla con il concetto, già esistente e diverso, di "account inattivo da 12 mesi" (`ACCOUNT_INACTIVE_MONTHS`, calcolato al volo su `last_login`, nessuna colonna dedicata, flusso di riattivazione via email).

`User.is_active` (property, non colonna) è stata definita come `not self.account_disabled` per riflettere il ban sulla property che Flask-Login usa in due punti:

- `login_user(user)` rifiuta silenziosamente il login se `is_active` è `False`; le route `login()`/`validate_2fa_login()` controllano `user.account_disabled` **prima** di provarci, per mostrare un messaggio chiaro al posto del fallimento silenzioso.
- `UserMixin.is_authenticated` (Flask-Login) è implementato come `return self.is_active`: un account disattivato **mentre la sessione è già aperta** risulta quindi "non autenticato" alla richiesta successiva, ancora prima che `check_session_timeout` possa intercettarlo. Senza gestione esplicita produrrebbe un redirect silenzioso al login (comportamento di default di `login_required`/`permission_required`, nessun messaggio). `check_session_timeout` intercetta questo caso specifico controllando `session['_user_id']` (ancora presente) contro il DB **prima** del blocco che dipende da `current_user.is_authenticated`, per restituire lo stesso `401`/redirect-con-flash già visto sopra, con codice `ACCOUNT_DISABLED`.

### Come si usa

In **Admin > Utenti > [utente] > Accessi & Ruoli**, sezione "Accesso Account": pulsante Disattiva/Riattiva, POST `toggle_account_disabled` su `admin.user_detail_profile` (stesso gate `user.manage`/`admin.all` già in vigore su quella route). Guard rail:

- Nessuno può disattivare **il proprio stesso account** (rischio di lock-out).
- Disattivare un account con permessi non posseduti dall'operatore (es. un Admin) è bloccato: vedi [Controlli anti-escalation](#controlli-anti-escalation-e-verifiche-introdotte-dallaudit-del-01102026).
- La disattivazione ruota anche `update_security_stamp()`, chiudendo ogni sessione già aperta dell'utente entro la richiesta successiva. È ridondante rispetto al meccanismo `is_active`/`is_authenticated` sopra e resta come difesa in profondità se quel meccanismo cambiasse.
- Ogni toggle è loggato in `SystemLog` (`user.disable`/`user.enable`, visibile in Admin > Audit).

---

## Cosa succede in pratica, per canale

| Scenario | Comportamento |
|---|---|
| Login con account disattivato | `403`, messaggio esplicito, nessuna sessione creata |
| Account disattivato mentre l'utente è già loggato | Prossima richiesta: `401 ACCOUNT_DISABLED` (XHR) o redirect+flash (browser) |
| Password cambiata da staff mentre l'utente è loggato altrove | Prossima richiesta di quella sessione: `401 SESSION_INVALIDATED` (XHR) o redirect+flash |
| Anonimizzazione GDPR di un utente con sessione attiva | Stesso di sopra (`set_password()` con password casuale rigenera comunque lo stamp) |
| Utente attiva/disattiva il proprio 2FA nella sessione corrente | Nessuna interruzione: lo stamp in sessione viene risincronizzato dalla route stessa |

---

## Errori operativi da evitare

- **Non chiamare `login_user()` nudo** in `app/blueprints/auth.py`: usare sempre `_login_user_and_bind_session()`, altrimenti la sessione appena creata non avrà `security_stamp` e verrà invalidata alla richiesta successiva.
- **Non aggiungere una nuova azione self-service che ruota `update_security_stamp()` sul proprio stesso `current_user`** senza anche aggiornare `session['security_stamp']` subito dopo, a meno che l'obiettivo esplicito sia forzare un nuovo login (come già fa `change_password`).
- **Non riusare il nome `is_active` come colonna**: è già una property Python che legge `account_disabled`. Una colonna con lo stesso nome romperebbe silenziosamente l'override (SQLAlchemy la registrerebbe come discendente diretto della classe `User`, con precedenza sulla property).
- Nei test che manipolano la sessione a mano (`session_transaction()`) invece di passare dal login reale, va sempre allineato anche `security_stamp` (vedi `_login_as` in `test/conftest.py`), altrimenti ogni richiesta di quel test verrebbe respinta come sessione invalidata.

---

## Modelli e file coinvolti

| File | Ruolo |
|---|---|
| `app/models/user.py` | Colonna `account_disabled`, property `is_active`, `security_stamp`/`update_security_stamp()` (preesistenti) |
| `app/__init__.py` | `check_session_timeout` (`before_request`): controllo `account_disabled` pre-autenticazione, controllo `security_stamp`, timeout di inattività (invariato) |
| `app/blueprints/auth.py` | `_login_user_and_bind_session()`, guard `account_disabled` su `login()`/`validate_2fa_login()` |
| `app/blueprints/user.py` | Refresh di `session['security_stamp']` sulle due azioni self-service che altrimenti si autodisconnetterebbero |
| `app/blueprints/admin/users.py` | Azione `toggle_account_disabled` in `user_detail_profile` |
| `app/templates/admin/user_detail/profile.html` | Sezione "Accesso Account" |
| `migrations/versions/5e17ac2036bf_*.py` | Migrazione che aggiunge `users.account_disabled` |

---

## Controlli anti-escalation e verifiche introdotte dall'audit del 01/10/2026

### Account e ruoli (`app/blueprints/admin/users.py`)

Il confronto è sui **permessi effettivi**, non sul nome del ruolo:

- `_can_act_on_privileged_account(target)`: l'operatore può modificare username/email/password, ruoli, `is_verified` e stato (ban) di un account solo se i permessi del target sono un sottoinsieme dei propri. `admin.all` copre tutto ed è coperto solo da `admin.all`.
- `update_roles`: ogni ruolo aggiunto o rimosso deve contenere solo permessi già posseduti dall'operatore. Un ruolo custom con `admin.all` resta riservato agli `admin.all` indipendentemente dal nome.
- Ogni tentativo bloccato invia `send_staff_alert` e una notifica `staff_privilege_escalation_attempt` agli `admin.all`.
- `activate_new_account` (`app/blueprints/auth.py`) rifiuta gli account disattivati e non esegue il login automatico se l'account ha la TOTP attiva.

### Azioni su `admin.order_detail` (`app/blueprints/admin/orders.py`)

GET: `finance.view`, `finance.approve`, `finance.refund`, `user.manage` o `event.orders.manage_items`. POST: permesso per azione in `_ORDER_DETAIL_ACTION_PERMS` (azioni non elencate: solo `admin.all`).

| Azione | Permesso |
|---|---|
| `approve_membership` | `user.manage` |
| `confirm_payment`, `update_payment_method`, `recalculate_total`, `regenerate_receipt` | `finance.approve` |
| `cancel_order`, `resolve_tier_and_cancel` | `finance.refund` |
| `change_status` → `paid` | `finance.approve` |
| `change_status` → `cancelled`/`rejected`, o da uno stato annullato | `finance.refund` |
| `regenerate_ticket`, `reassign_event` | `finance.approve` o `event.orders.manage_items` |
| `resend_ticket` | `finance.approve`, `event.orders.manage_items` o `user.manage` |

### Check-in

`checkin_perform` rifiuta la POST se `order.status != 'paid'`; il template mostra lo stato e disabilita il pulsante.

### PayPal (`app/payments.py`, `portal_checkout.py`, `portal_webhooks.py`)

- `validate_paypal_capture(paypal_json, order, expected_amount)` è l'unica verifica dell'incasso: `reference_id == order.id`, capture `COMPLETED`, valuta `EUR`, importo uguale al dovuto (figli unificati inclusi). Struttura inattesa = non valido.
- Return URL e webhook usano `PayPalService.capture_or_fetch()`: esegue la capture e, se PayPal risponde `ORDER_ALREADY_CAPTURED`, rilegge l'ordine con `get_order()`.
- Webhook `CHECKOUT.ORDER.APPROVED`: il webhook esegue la capture e finalizza solo su capture verificata. Capture `PENDING`: nessuna finalizzazione, si attende `PAYMENT.CAPTURE.COMPLETED` (ora gestito). PayPal non raggiungibile: HTTP 500 (PayPal ritenta).
- Verifica prima dell'incasso (v1.52.0): return URL e webhook passano da `PayPalService.secure_capture(paypal_order_id, order, expected_amount)`. Legge l'ordine PayPal (`get_order`) e lo controlla con `validate_paypal_order_before_capture`: `reference_id == order.id`, valuta `EUR`, importo uguale al dovuto (tolleranza 0,01). La capture parte solo se il controllo passa. Ordine non `APPROVED`: nessuna capture, nessun avviso. Ordine `APPROVED` ma incoerente: nessuna capture e `send_staff_alert` ("nessun incasso effettuato"), quindi nessun rimborso manuale da fare. Ordine già `COMPLETED`: si passa direttamente a `validate_paypal_capture`.
- Eventi successivi al pagamento (v1.53.0): rimborsi, storni, contestazioni e rifiuti fatti sul gateway sono gestiti da `app/services/gateway_events_service.py`: sospensione dell'ordine a soldi bloccati, annullamento senza credito a soldi restituiti per intero, solo avviso sui rimborsi parziali. Dettagli in [README-EVENTI-GATEWAY.md](README-EVENTI-GATEWAY.md).
- Webhook configurato male (v1.52.0): `PAYPAL_WEBHOOK_ID` mancante, firma non valida, o errore nella verifica della firma: `send_staff_alert` limitato a uno all'ora per tipo di problema (`cache.add` su `alert:webhook:<gateway>:<problema>`). Stesso comportamento per Stripe con `STRIPE_WEBHOOK_SECRET` mancante o firma non valida.
- Configurazione richiesta nel dashboard PayPal: eventi elencati in [README-EVENTI-GATEWAY.md](README-EVENTI-GATEWAY.md#configurazione-dei-webhook). `PAYPAL_WEBHOOK_ID` (Admin → Impostazioni) deve contenere il Webhook ID dell'app: sandbox in sviluppo, live in produzione.

### Pagamenti Stripe (`app/payments.py`, `portal_checkout.py`, `portal_webhooks.py`)

- `create_checkout_session(..., amount_due=...)` addebita esattamente il dovuto ricalcolato da `pay_order_retry`: righe non annullate (`is_void`) a centesimi arrotondati, più un unico coupon Stripe per sconti coupon e credito (differenza tra righe e dovuto). Righe che sommano meno del dovuto: una riga unica con il dovuto. Prima lo sconto `discount_amount` e le righe annullate non erano considerati e i centesimi venivano troncati.
- `validate_stripe_session(session, order, expected_amount)`: `payment_status == 'paid'`, `client_reference_id == order.id`, valuta EUR, `amount_total` uguale al dovuto in centesimi. Usata da success URL e webhook. Sessione non coerente (es. aperta prima di una modifica del totale): nessuna finalizzazione e `send_staff_alert`; l'incasso va verificato e rimborsato a mano dal pannello Stripe.
- Rimborsi, contestazioni e segnalazioni di frode su Stripe (v1.53.0): stessa logica di PayPal, vedi [README-EVENTI-GATEWAY.md](README-EVENTI-GATEWAY.md). Il webhook Stripe deve essere iscritto a `checkout.session.completed`: senza, un pagamento viene confermato solo dal ritorno del browser.

### Discendenti pagabili (`get_payable_descendants`, `app/services/order_service.py`)

Tutti i punti di pagamento (finalizzatore, `pay_order_retry`, return/webhook PayPal e Stripe, approvazione bonifico, `_admin_confirm_payment` admin) incassano insieme al padre solo i discendenti non pagati e fuori da `pending_approval`, `waiting_list`, `pending_cancellation`, escludendo anche l'intero sottoalbero di questi nodi. Prima pagando la tessera (padre) l'ordine evento figlio in `pending_approval` veniva pagato o sbloccato, saltando l'approvazione staff.

### Coupon

- Carrello: `strip_cart_coupon(cart)` toglie coupon, righe omaggio e upgrade biglietto; chiamata alla rimozione esplicita, prima di applicare un nuovo coupon e alla rimozione di qualunque articolo. `process_payment` rifiuta i carrelli in cui `cart_coupon_items_consistent(cart)` è falso (più di un omaggio, omaggio senza coupon o di un altro target) e rimuove il coupon.
- Ordine (`order_apply_coupon`): lock di riga sull'ordine, match della riga per `gadget_id`/`option_id` (non per sottostringa del nome), sconto su una sola unità (riga divisa se quantità > 1), incremento di `current_uses` atomico con tetto `max_uses`. I coupon restano applicabili ai conguagli di cambio tier: il credito da downgrade conta già solo la cassa realmente pagata sul conguaglio.
- Downgrade tier: credito = min(differenza di listino, residuo pagato sulla riga − listino del tier di destinazione, headroom ordine). Con un coupon "Upgrade Biglietto" il downgrade al tier originale dà credito zero.

### Credito e rimborsi

- `choose_payment_method` e `process_payment` con uso del credito prendono un lock sulla riga utente in una transazione nuova (`lock_user_in_new_transaction`, vedi README-RIMBORSI.md) prima di leggere `spendable_credit`: due richieste concorrenti non possono spendere lo stesso saldo.
- `process_refund` (admin): lock di riga e azione consentita solo su ordini `pending_cancellation`; "rifiuta" riporta a `paid` solo i membri del gruppo ancora in `pending_cancellation`.
- Riduzioni camera: tetto sul pagato, vedi `README-RIMBORSI.md`.

### Audit del 02/10/2026, residui (v1.58.0)

- Badge extra a pagamento (`badge_export_service.unpaid_extra_badge_ids`): esclusi da elenco/CSV/ZIP di stampa finché la riga `extra_badge_fee` è in un carrello.
- QR di check-in (`portal_tickets.generate_qr_base64`): file `qrcode_<sha1(url)>.png`, quindi un file per ordine; i vecchi `qrcode.png` restano su disco ma non vengono più letti.
- Codice fiscale (`user.membership_record`): controllo duplicati solo con `is_final_submit`, messaggio generico, notifica `staff_duplicate_fiscal_code` a `user.manage`.
- Camera bloccata: `remove_occupant` e `update_room_settings` rifiutano con `self_service_locked`.

### Audit del 02/10/2026, blocco "pagamenti medi" (v1.56.0)

- Un solo finalizzatore: `finance.approve_payment` e le azioni `confirm_payment` e `change_status` → `paid` del dettaglio ordine passano da `admin/orders._admin_confirm_payment`: lock di riga sull'utente e poi `with_for_update()` sull'ordine (ordine dei lock utente → ordine), ricontrollo di `status == 'pending_payment'` (per `change_status` rifiuta `paid`/`pending_cancellation`), rivalidazione del credito usato (`revalidate_order_credit`, tranne su un ordine annullato/rifiutato riportato a pagato; con letture aggiornate perché la transazione è rinnovata prima del lock utente, `lock_user_in_new_transaction`; se il credito è cambiato non finalizza e avvisa lo staff) e `_finalize_successful_payment`. Un deadlock o un timeout del lock contro webhook, ritorni o cron (che bloccano prima l'ordine) diventa un avviso "riprova", non un 500. Nessun'altra copia della logica di finalizzazione deve esistere.
- Lock di riga e MariaDB 11.8: `app.disable_snapshot_isolation` esegue `SET SESSION innodb_snapshot_isolation=OFF` su ogni connessione (evento `connect` dell'engine). Con la variabile attiva (default dalla 11.8) un `SELECT ... FOR UPDATE` su una riga cambiata dopo l'inizio della transazione dà errore 1020 invece di aspettare e leggere il dato aggiornato; i lock di riga dei pagamenti presuppongono il comportamento classico. Ignorato sui server senza la variabile (v1.107.2).
- Cron Task 5 (`cron.py`): rilettura con lock e ricontrollo dello stato prima di `cancel_order_cascade`; un ordine pagato nel frattempo viene saltato.
- Lista d'attesa (`order_cancellation_service`): alla promozione `created_at` = ora (nota in `admin_notes` con la data di ingresso); Task 4/5 contano da lì.
- Doppio incasso (`gateway_events_service.alert_possible_double_charge`): nei webhook, per un ordine già `paid`/`pending_cancellation`, confronto tra riferimento dell'evento (Stripe `payment_intent`, PayPal id ordine) e `transaction_code` della ricevuta; se diversi, nota + avviso, una volta sola per riferimento.
- POS Stripe (`finance.stripe_pos_check_status`): `record_gateway_event('stripe', 'pos:<session_id>')` prima di creare l'ordine (vincolo unico), `metadata.pos_manual == 'true'` obbligatorio. Resta un GET perché è il polling del JS.
- Checkout (`portal_checkout.process_payment`): `_lock_user_credit` sempre (serializza i submit dello stesso utente), `_payment_method_allowed`, `is_system_locked` + `system.bypass_lock`, evento concluso, `_check_existing_order_for_event` per ogni carrello con biglietto, `_lock_inventory_rows` (`FOR UPDATE` su `EventTicket`/`EventOption`/`Gadget` con id ordinati) prima del conteggio della disponibilità.
- Trasferimento camera (`room_occupancy_service.transfer_block_reason`): unica funzione per `portal_rooms.create_transfer_route` e i due comandi del bot.
- save-cart (`shop._event_purchasable`): `is_active`, `publication_date`, `end_date` (chi ha `event.manage` può provare un evento non pubblicato), finestra `available_from`/`available_to` del tier, `is_system_locked`; `event_detail` risponde 404 su evento non pubblicato a chi non ha `event.manage`. `is_visible=False` resta "non in elenco ma raggiungibile dal link".

### Audit del 02/10/2026, blocco "XSS e segreti" (v1.55.0)

- Registro Attività (`admin/settings.py:_apply_settings_post`): per le chiavi che `AppSetting.is_sensitive_key` riconosce (SECRET, TOKEN, PASSWORD, `_KEY`, IBAN, CLIENT_ID, WEBHOOK_ID) il log `setting.change` contiene solo "valore nascosto". Il registro è leggibile da `system.audit`, permesso più largo di `admin.settings`. Migrazione `a7c2d9e41b03`: bonifica delle righe già scritte.
- Pannello impostazioni (`_settings_macros.html`): le chiavi `AppSetting.is_secret` sono `<input type="password" value="">` con autocomplete disattivato; nel salvataggio un valore vuoto su un segreto già impostato significa "non modificare". Per azzerare un segreto va scritto un valore fittizio.
- Nessun dato utente dentro stringhe JS inline: `admin/user_detail/rooms.html` e `admin/event_detail/badges_export.html` passano i valori via attributi `data-*` letti da `dataset`. Regola generale: l'autoescape protegge l'HTML, non il contesto JS dentro un attributo `on*`, perché le entità vengono decodificate prima dell'esecuzione.
- `?lang=` (`app/__init__.py:get_locale`, `shop/participants.py:event_participants_page`): accettato solo se in `Config.LANGUAGES`; nello snapshot partecipanti il valore diventa il nome del file su disco.
- Link editoriali (`app/utils/content.py:safe_link_url`): slide hero (`link_url`), pulsanti homepage (`button_link`), URL prenotazione esterna evento. Ammessi `/...` (non `//`), `#...`, http(s), mailto, tel.
- Renderer badge (`badge_svg_service.py`): `_hex_or_default` con regex `^#([0-9a-f]{3,4}|[0-9a-f]{6}|[0-9a-f]{8})$`, `_num`/`_opacity` su ogni attributo numerico (opacità in [0,1], misure finite), `position` in whitelist. Il layout è scritto da staff con `event.manage` e il frammento SVG viene mostrato all'editor via `innerHTML`.
- Login fallito (`auth.py`): `attempt_user` normalizzato (niente `\r\n`, max 64 caratteri) prima del log `fail2ban_auth` e passato da `escape()` nell'alert.
- Spazi nei campi utente (dal 05/10/2026): `static/js/trim_inputs.js`, incluso in `base.html` e `base_admin.html`, toglie gli spazi a inizio e fine di ogni `<input>` di testo (email, username, password, codici…) all'uscita dal campo e all'invio del modulo, in fase di cattura, quindi prima dei controlli JS delle pagine. Esclusi textarea, campi nascosti/file/scelte, readonly/disabilitati e `data-no-trim`. Le password non possono contenere spazi: `validate_password` le rifiuta (registrazione, cambio e reset) con il messaggio unico `weak_password_message()`.

### Audit del 02/10/2026, blocco "pagamenti e credito" (v1.54.0)

- Coupon e ordini accessori (`portal_checkout.py`): ogni ramo di `process_payment` che crea un `Order` passa da `_consume_cart_coupon(cart)` (rivalidazione con `validate_coupon` + `UPDATE coupons SET current_uses = current_uses + 1 WHERE ...` atomico) e scrive `coupon_id`/`discount_amount` sull'ordine. Il controllo riuso di `validate_coupon` guarda solo `Order.coupon_id`: un ordine creato senza passarci lascia il coupon riutilizzabile all'infinito. Il ramo accessorio (`order_kind='extra_badge_fee'`) richiede inoltre un ordine biglietto `paid` per l'evento, come `shop.event_save_cart`.
- Metodo di pagamento (`portal_orders.py`): `change_payment_method`/`update_payment_method` rifiutano ordini `paid`, `pending_cancellation`, `cancelled`, `rejected` (`_payment_method_changeable`) e metodi fuori da `Stripe`/`PayPal`/`Bonifico`. Su un ordine pagato `payment_method` è il dato da cui annullamenti e riduzioni ricavano la fee da trattenere (`_gateway_in_fee_pct`).
- Camera trasferita (`EventRoom.was_transferred` / `payment_is_refundable`, `room_refundable_headroom`, `_room_order_transferred`): come per i biglietti ceduti, quanto pagato prima del trasferimento non è rimborsabile né con riduzioni né con la cancellazione; al proprietario attuale tornano solo i conguagli pagati da lui. Prima il nuovo proprietario incassava come credito soldi pagati dal precedente. Vedi `README-STANZE.md` e `README-RIMBORSI.md`.
- Contestazione su ordine annullato (`gateway_events_service.apply_payment_hold`): se `was_genuinely_paid(order)` la sospensione viene scritta anche su un ordine `cancelled` e `User.has_payment_hold` non filtra più per stato. Dettagli in `README-EVENTI-GATEWAY.md`.
- Checkout admin (`admin/users.py:user_cart_checkout`, `user_cart_add`; `admin/orders.py:order_add_item`): `order_status` in whitelist (`paid`/`pending_payment`), prezzo finito e `>= 0`, quantità `> 0`.

### Contenuti CMS e campi liberi

- Iframe già "gated" (`data-consent-src`) sempre rivalidati da `_gate_embed_iframes`: solo `https` verso `_EMBED_ALLOWED_HOSTS`, `src` diretto rimosso, `data-consent-thumb`/`data-consent-open-url` sempre ricalcolati e mai presi dall'input. Lo script del gate in `base.html` accetta comunque solo URL `https` (`httpsOnly`).
- Descrizione gadget (`admin/gadgets.py`) sanitizzata con `sanitize_content_with_embeds`, come biglietti e opzioni.
- Le `<textarea>` degli editor admin (descrizione evento, blocchi home) usano l'escape automatico invece di `|safe`.
- `safe_display_text` (`app/utils/content.py`) su nickname pubblico e nome camera.

### Accessi staff

| Risorsa | Permesso richiesto |
|---|---|
| Ricevute e PDF biglietto di altri utenti, anteprime HTML (`portal_tickets.py`) | `finance.view`, `finance.approve`, `finance.refund`, `user.manage` o `event.orders.manage_items` |
| `/admin/queue/wires` | `finance.approve` |
| `/admin/queue/cancellations` | `finance.refund` |
| `/admin/queue/profiles` | `user.manage` |
| Sollecito pagamento (`order_payment_reminder`) | `finance.approve`, `finance.create` o `user.manage` |
| RUNTS: consultazione | `finance.view` |
| RUNTS: classificazioni, uscite, supplemento, chiusura anno | `finance.runts.manage` (nuovo, assegnato a Direttivo; va sincronizzato con `init-setup.py` al deploy) |

### Altro

- `_safe_next_url` (`auth.py`): dopo login e 2FA si accettano solo percorsi relativi (niente `//`, backslash, caratteri di controllo).
- Gestore 500: utente, percorso ed errore escapati nell'HTML dell'alert; querystring rimossa e segmenti di percorso oltre 32 caratteri (token) oscurati; un alert per endpoint + tipo d'errore ogni 10 minuti (`cache.add`), il dettaglio resta nei log.
- `safe_sort_column` e `clamp_per_page` (`app/utils/query.py`): ordinamento solo su colonne reali, `per_page` tra 1 e 100; filtro anno degli ordini solo numerico.
- GDPR: l'anonimizzazione cancella l'intera cartella `uploads/users/<id>/images/` (avatar, foto fursuit, file di versioni precedenti).
- Editor template admin: controllo del percorso con `os.path.commonpath`.

### Voci a bassa priorità (v1.44.0)

- Niente GET che modificano dati: rimozione articolo dal carrello, scollegamento Telegram, creazione evento, creazione riga home e (dalla v1.50.0) logout sono `POST` con token CSRF. Prima un link o un'immagine su un sito esterno bastava a eseguirle; `/admin/events/new` creava un evento con pubblicazione immediata. Il GET di `/it/logout` mostra una pagina di conferma (`auth/logout_confirm.html`). Dalla v1.84.9 il POST di logout è esente da CSRF (`csrf.exempt` su `auth.logout`/`auth.logout_en` in `app/__init__.py`, scelta del maintainer): con un token scaduto l'utente restava bloccato, e da un sito esterno il POST non porta il cookie di sessione (`SESSION_COOKIE_SAMESITE='Lax'`).
- Token CSRF scaduto o mancante (v1.84.9): `errorhandler(CSRFError)` in `app/__init__.py`. Browser: redirect in GET alla pagina del form (referrer dello stesso host, altrimenti l'URL richiesto se raggiungibile in GET, altrimenti la home), senza i dati inviati, con un avviso flash; prima pagina bianca "400 Bad Request". XHR/JSON: `400 {"error": "CSRF_EXPIRED"}`. L'azione non viene eseguita.
- Account: `resend-verification` risponde sempre 200 e agisce solo sugli account non verificati; `reset_request` non ruota più `security_stamp` (il link resta monouso grazie a `set_password` e scade in 15 minuti); entrambi permettevano un logout forzato conoscendo solo l'email. Il login calcola un hash fittizio quando l'utente non esiste (tempi uniformi). Il logout svuota la sessione tranne la lingua. Ogni codice TOTP vale una sola volta (`totp_used:<utente>:<codice>` in cache per 120 s). La registrazione non restituisce più il testo dell'eccezione al client.
- Export: `SafeCsvWriter` e `safe_row`/`spreadsheet_safe` (`app/utils/formatting.py`) antepongono un apostrofo alle celle di testo che iniziano con `=`, `+`, `-`, `@`, tab o CR (numeri esclusi), in tutti gli export CSV/Excel con dati inseriti dagli utenti.
- Flash: `base.html` non usa più `|safe`; l'unico messaggio con un link (pagamento completato) è un `Markup`.
- Scanner badge pubblico: limite di 120 richieste al minuto per IP.
- Immagini: `PIL.Image.MAX_IMAGE_PIXELS = 50_000_000`.
- Redirect legacy 301 (vecchi URL non localizzati): `with_current_query` conserva la querystring (filtri, `next`).

Decisioni prese con il maintainer (01-02/10/2026): password su Redis (v1.45.0), container `web`/`worker` come `www-data` (v1.46.0, codice non in sola lettura), un salt per ogni tipo di link firmato (v1.47.0), registro sessioni lato server + Redis con AOF (v1.48.0), recupero 2FA con codici, Telegram e azzeramento da admin (v1.49.0), senza recupero via email per lo staff (v1.51.0), logout solo via POST (v1.50.0).

### Password Redis (dal 01/10/2026)

`REDIS_PASSWORD` nel `.env` della root è usata sia dall'app (URL di cache, rate limiter e coda RQ in `config.py`) sia dal servizio `redis_cache` del compose (`--requirepass` e healthcheck autenticato). Vuota = Redis senza password. In produzione e sviluppo è impostata. Redis non è pubblicato su porte dell'host, ma senza password era raggiungibile da qualsiasi processo sull'host all'IP della rete Docker, e la coda RQ deserializza i job con pickle (scrivere un job falso = esecuzione di codice nel worker). Per cambiarla: aggiornare `.env` e ricreare `redis_cache`, `web` e `worker` (`docker compose up -d --force-recreate redis_cache web worker`). Generarla solo esadecimale (finisce negli URL `redis://`).

### Link firmati per uso (v1.47.0)

`app/utils/__init__.py`: ogni tipo di link ha il proprio salt (`_TOKEN_SALTS`): `email_verify`, `account_activate`, `account_reactivate`, `password_reset`, `totp_disable`. Prima verifica email, attivazione e riattivazione condividevano `email-confirm-salt`, reset password e disattivazione 2FA condividevano `recover-key`: un link era accettato anche dalle pagine dell'altro uso della stessa famiglia. `generate_*_token(user, purpose=...)` / `verify_*_token(token, purpose=...)`. Transizione: fino al 9/10/2026 ogni verifica accettava anche il salt vecchio della propria famiglia; i salt vecchi e `_LEGACY_SALT_UNTIL` sono stati rimossi dal codice il 18/10/2026 (v1.116.1), un link firmato con un salt vecchio è sempre rifiutato.

### Registro sessioni lato server (v1.48.0)

`app/utils/sessions.py`: al login (`_login_user_and_bind_session`) si genera `session['sid']`, registrato in Redis come `connet:session:<user_id>:<sid>` (scadenza 14 giorni, rinnovata a ogni richiesta con `EXPIRE`). `check_session_timeout` rifiuta una sessione autenticata il cui sid non è registrato, e il logout lo cancella: una copia del cookie fatta prima del logout smette di funzionare, solo per quel dispositivo. Una sessione senza sid (creata prima della v1.48.0) non è valida: al deploy tutti gli utenti collegati devono rifare il login una volta. Se Redis non risponde si lascia passare (fail-open), restano attivi `security_stamp` e timeout di inattività. Nei test `_login_as` registra il sid. Persistenza: i riavvii normali di Redis conservano le sessioni (snapshot RDB salvato alla chiusura); per i crash Redis usa l'AOF con fsync ogni secondo (`docker-compose.yml`), quindi si perde al massimo l'ultimo secondo. Nessun `maxmemory`: le chiavi di sessione non vengono mai scartate per fare spazio (se in futuro si imposta un limite, usare una politica `volatile-*` o tenerne conto).

### Recupero della 2FA (v1.49.0)

| Percorso | Requisiti | Note |
|---|---|---|
| Codici di recupero | uno dei 10 codici monouso | Generati all'attivazione e mostrati una sola volta (`auth/_recovery_codes_box.html`, copia/scarica .txt); rigenerabili dalla pagina Sicurezza con un codice dell'app (`/user/regenerate-recovery-codes`, i vecchi decadono). Sul DB solo hash SHA-256 (`users.totp_recovery_codes`, JSON); codici `XXXX-XXXX-XXXX`, alfabeto senza 0/O/1/I (~60 bit). Accettati al login (`validate_2fa_login`) e in `disable_2fa` al posto del codice dell'app; a ogni uso avviso via email e Telegram con il numero di codici rimasti (`notify_two_factor_event`). |
| Codice su Telegram | password + bot collegato | Pulsante nella pagina di verifica se l'utente ha `telegram_chat_id` (`/auth/send-totp-telegram`, 2/minuto): canale diverso dalla casella email. |
| Codice via email | password + casella email | Solo utenti non staff (dalla v1.51.0). |
| Reset password con rimozione 2FA | casella email | Solo utenti non staff (dalla v1.51.0): per lo staff il reset cambia la password ma la 2FA resta. |
| Disattivazione via link email | sessione + casella email | Solo utenti non staff (dalla v1.51.0); i link già inviati a uno staff vengono rifiutati. |
| Azzeramento da amministratore | un altro utente con `admin.all` | Profilo utente in admin, sezione "Autenticazione a due fattori": motivazione obbligatoria, non sul proprio account. Azzera segreto e codici, ruota `security_stamp` (logout ovunque), `log_system_action('user.2fa_reset')`, `send_staff_alert`, avviso all'utente. |

Regola unica: `User.email_2fa_recovery_allowed` (falsa per chi è `is_admin_or_staff()`), usata da route e template. Lo staff recupera con i codici di recupero, il codice su Telegram o l'azzeramento da admin. Ogni percorso che disattiva la 2FA usa `User.clear_two_factor()` (segreto + codici di recupero), inclusa l'anonimizzazione GDPR.

### File privati sotto `/static`

Ricevute (`uploads/users/<id>/receipts/`), biglietti PDF (`uploads/events/<eid>/user/<uid>/ticket/`) e `qrcode.png` restano su disco sotto `static/` ma non sono serviti direttamente: `PRIVATE_STATIC_RE` + `_block_private_static_files` (`app/__init__.py`) rispondono 404 quando è Flask a servire gli statici. In produzione nginx serve `/static` da sé: il vhost deve contenere la regola equivalente, **dentro** `location ^~ /static/` (un `^~` disattiva le location regex esterne):

```nginx
location ^~ /static/ {
    location ~ ^/static/uploads/(users/[^/]+/receipts/|events/[^/]+/user/[^/]+/(ticket/|qrcode\.png$)) {
        return 404;
    }
    # ... alias e header esistenti
}
```

L'accesso legittimo passa dalle route che verificano la proprietà (`portal_tickets.py`). Le foto badge sotto `uploads/events/<eid>/user/<uid>/` restano pubbliche per scelta (pagina partecipanti).

## Menu admin allineato ai permessi delle pagine (v1.90.0)

Regola: una voce di menu, una carta della dashboard o una scheda compare a chi può aprire la pagina collegata e a nessun altro. Le condizioni usano solo permessi, mai il nome o la posizione di un ruolo.

| Voce | Condizione |
|---|---|
| Gruppo Utenti | `user.manage` oppure `volunteer.manage` / `dealer.manage` / `panel.manage`; Lista e Nuovo utente solo con `user.manage`, ogni candidatura col suo permesso |
| Gruppo Sistema | visibile se almeno una voce lo è: Impostazioni ed Editor HTML con `admin.settings`, Menu Bot Telegram con `telegram.manage_menu`, Registro Attività con `system.audit`, Registro GDPR con `admin.all` |
| Pagine personalizzate, Contatti, Regolamenti | `admin.settings` (tolto il controllo sul nome del primo ruolo "Admin") |
| Gestione Coupon | `finance.view` (sola lettura); Nuovo coupon, Salva ed Elimina solo con `finance.create` |
| Dashboard: POS / Annullamenti / Bonifici attesi | `finance.create` / `finance.refund` / `finance.approve` |
| Scheda utente: Vetrina e Badge | `user.manage` |
| Editor evento, Camere | senza `event.rooms.manage` resta solo Disponibilità e la voce porta lì |
| Editor evento, Camere → Pagamenti alla struttura | `event.rooms.hotel_payments` (Admin, Direttivo), solo eventi con camere in gestione interna; "Annulla girato" solo con `admin.all` (v1.146.0) |
| Ricerca utenti (`/admin/api/search_users`) | `user.manage` o un permesso di Comunicazioni (`mail.send`, `mail.send_global`, `notifications.send`, `notifications.send_global`, `telegram.send_global_msg`); senza `user.manage` niente data di nascita e città |
| Statistiche (Generale, Andamento vendite, Camere) | `stats.view` (v1.93.0): Direttivo, Admin tramite `admin.all`; prima `@staff_required`, cioè tutto lo staff |

Test in `test/test_admin_menu_permissions.py`.

### Incongruenze residue della mappa permessi (v1.94.0)

- Ricerca rapida per nome (dashboard, `action=quick_scan`): richiede `user.manage` o `user.data.view`; prima qualunque staff poteva sapere se una persona esiste. Con il solo `user.data.view` e più risultati il sito chiede di affinare la ricerca invece di aprire la lista utenti (che chiede `user.manage`). Le ricerche per codice ordine (check-in) e numero tessera (security) restano col loro permesso; quelle per codice ricevuta o transazione (v1.126.0) richiedono `finance.view` e portano all'anteprima ricevuta, aperta agli stessi permessi (`_staff_can_view_order_documents`).
- Comunicazioni: le tre pagine hanno `@permission_required` esplicito (Telegram: `telegram.send_global_msg`, `telegram.send_msg` o `admin.settings`; Email: `mail.send`/`mail.send_global`; Notifiche: `notifications.send`/`notifications.send_global`); i controlli per singola azione restano nella view.
- Tolto `admin.all` ridondante dai decoratori dei template badge (`has_permission` lo considera già).
- Pagine senza link: lo storico rimborsi (`refunds_report`) è raggiungibile dalla coda Rimborsi; l'export del singolo badge in PDF/TIFF/PNG (`event_badge_export_single`) ha i tasti nella riga di Badge › Stampa; rimossa l'API `gadgets_api_available`, mai usata.
- Code dei job (rq-dashboard, `system.jobs_monitor`) nel menu Sistema.
- `_AUDIT_SKIP`: nomi degli endpoint allineati (`pos_stripe_status_api`; ricerca rapida = `dashboard`).

Lasciate com'erano, per scelta:
- Revoca del check-in con `event.manage` (il check-in con `event.checkin`): revocare rende di nuovo valido il biglietto all'ingresso, quindi resta a chi gestisce l'evento.
- Righe dell'ordine: aggiungere o togliere una riga (`order_add_item`/`order_remove_item`) è un'operazione di cassa con `finance.create`; cambio tier e riduzione (`order_item_tier_change`/`order_item_reduce`) sono gestione dell'ordine con conguaglio, con `event.orders.manage_items`.


## Captcha e anti-spam dei moduli pubblici

Introdotto nella v1.127.1 (20/10/2026) contro un attacco continuo di spam sui moduli di candidatura. Codice: `app/services/captcha_service.py`, macro `app/templates/_antispam.html`.

### Moduli protetti

| Modulo | Route | Invio |
| --- | --- | --- |
| Candidatura volontari | `volunteer.join_us` (`/it/volontari`, `/en/volunteers`) | form POST |
| Candidatura dealer/espositori | `dealer.join_dealers` (`/it/espositori`, `/en/dealer`) | form POST |
| Candidatura panel/intrattenimento | `panel.join_panel` (`/it/intrattenimento`, `/en/panel`) | form POST |
| Registrazione account | `auth.register` (`/it/registrati`, `/en/register`) | fetch JSON (`static/js/auth.js`) |
| Richiesta reset password | `auth.reset_request` (`/it/reset-password`) | fetch JSON (script inline del template) |

Esclusi: login (già coperto da rate limit e fail2ban) e reset con token (richiede il link ricevuto per email). Il reinvio della mail di verifica (`auth.resend_verification`) non ha il captcha ma parte solo se la stessa sessione ha appena fatto un login con password corretta su quell'account non verificato (`session['resend_verification_uid']`, impostato da `login()`); prima bastava conoscere l'email.

### Difese, in quest'ordine (3 e 4 sono i due fornitori captcha)

1. **Honeypot**: campo di testo `hp_extra_note` (nome che l'autofill dei browser non riconosce, a differenza di `website`/`email`/`name`) dentro un contenitore spostato fuori schermo via CSS (non `type=hidden`), con `autocomplete="off"`, `tabindex=-1` e `aria-hidden`. Se compilato: risposta di successo finta, nessuna riga salvata, nessuna email.
2. **Tempo minimo di compilazione**: campo `form_ts` con un timestamp firmato (itsdangerous, `SECRET_KEY`, salt `antispam-form-ts`) legato al nome del modulo. Rifiutato se assente, manomesso, di un altro modulo o più recente di `ANTISPAM_MIN_FILL_SECONDS` (config Flask, default 3 s). Oltre `ANTISPAM_MAX_FORM_AGE_SECONDS` (default 6 h) il modulo è ripresentato con i dati e il messaggio "La pagina è scaduta": un valore raccolto non è riutilizzabile per sempre.
3. **Cloudflare Turnstile**: widget `cf-turnstile` (tema scuro, lingua della pagina) e verifica server su `https://challenges.cloudflare.com/turnstile/v0/siteverify` (secret, token, IP reale dietro ProxyFix; timeout 5 s; richiesto `success: true`). Se la risposta contiene `hostname`, deve coincidere (a meno di `www.`) con l'host di `BASE_URL`: wildout.eu in produzione, sviluppo.wildout.eu in sviluppo, mai scritto nel codice.

4. **Google reCAPTCHA v2** (dalla v1.127.2, casella "Non sono un robot"): widget renderizzato in modo esplicito (`api.js?onload=antispamRecaptchaInit&render=explicit&hl=it|en`, tema scuro, versione compatta se lo spazio disponibile è sotto i 304 px) che inserisce `g-recaptcha-response` nel modulo; verifica server su `https://www.google.com/recaptcha/api/siteverify` (secret, token, IP reale; timeout 5 s; richiesto `success: true`) con lo stesso controllo dell'`hostname` contro `BASE_URL` di Turnstile.

Honeypot e tempo minimo sono sempre attivi, anche senza chiavi captcha.

### Scelta del fornitore

`CAPTCHA_PROVIDER` decide quale captcha usare: `turnstile` (default, comportamento della v1.127.1), `recaptcha` oppure `both`. Un fornitore è attivo solo con `CAPTCHA_ENABLED` acceso, se scelto in `CAPTCHA_PROVIDER` **e** con entrambe le sue chiavi valorizzate. Un valore non riconosciuto vale `turnstile`; il pannello offre solo i tre valori e rifiuta gli altri.

- `both`: il modulo mostra i due widget e l'invio passa solo se **entrambe** le verifiche passano (un solo token valido = rifiuto). Se a uno dei due mancano le chiavi resta attivo solo quello configurato, con una riga di warning `[ANTISPAM] CAPTCHA_PROVIDER=both ma <fornitore> non ha le chiavi` una volta per processo.
- Punto d'ingresso unico: `captcha_service.active_providers()` (lista dei fornitori attivi), `verify_captcha()` (verifica tutti gli attivi, si ferma al primo rifiuto), `captcha_site_keys()` (globale Jinja `antispam_captcha_keys`, usata dalla macro `_antispam.html`). Nessun modulo ha codice specifico per fornitore.

### Impostazioni (Impostazioni Globali → Sistema → Anti-spam moduli)

| Chiave | Tipo | Default | Note |
| --- | --- | --- | --- |
| `CAPTCHA_ENABLED` | bool | `false` | Interruttore generale del captcha |
| `TURNSTILE_SITE_KEY` | string | vuoto | Pubblica (finisce nell'HTML), mostrata in chiaro (`AppSetting.PUBLIC_KEY_EXCEPTIONS`) |
| `TURNSTILE_SECRET_KEY` | string | vuoto | Segreta: campo password, valore mai rimandato al browser, nascosta nel Registro Attività |
| `CAPTCHA_PROVIDER` | string | `turnstile` | `turnstile`, `recaptcha` o `both` (menu a tendina nel pannello) |
| `RECAPTCHA_SITE_KEY` | string | vuoto | Pubblica, mostrata in chiaro (`AppSetting.PUBLIC_KEY_EXCEPTIONS`) |
| `RECAPTCHA_SECRET_KEY` | string | vuoto | Segreta: come `TURNSTILE_SECRET_KEY`; salvare il pannello con il campo vuoto non la cancella |

Seed: `init-setup.py:seed_settings` (richiamato anche da `cron.py:seed_app_settings` e `upgrade-db.py`).

Chiavi: dash.cloudflare.com → Turnstile → Add widget; dominio del portale (e di sviluppo, se serve), modalità "Managed"; copiare Site Key e Secret Key nelle due impostazioni, poi accendere `CAPTCHA_ENABLED`.

Chiavi reCAPTCHA: https://www.google.com/recaptcha/admin/create → tipo "reCAPTCHA v2", casella "Non sono un robot", domini wildout.eu e sviluppo.wildout.eu; copiare Chiave del sito e Chiave segreta in `RECAPTCHA_SITE_KEY`/`RECAPTCHA_SECRET_KEY` e scegliere `recaptcha` o `both` in `CAPTCHA_PROVIDER`.

### Comportamento

- Fail-closed (vale per entrambi i fornitori): se Cloudflare o Google non rispondono (timeout, errore di rete, HTTP 5xx, risposta non JSON) l'invio è rifiutato con il messaggio "Servizio di verifica non disponibile, riprova tra poco" (distinto da "verifica non superata") e una riga di warning nel log.
- Turnstile richiede JavaScript: con il captcha attivo i moduli dealer/panel (form HTML classici) non sono inviabili senza JS; il modulo volontari lo richiedeva già.
- Registrazione inviata come form classico (senza JS): gli errori ripresentano la pagina con username ed email già inseriti (mai le password).
- Token mancante o non valido, invio troppo rapido: nessuna riga creata, nessuna email, modulo ripresentato con i dati già inseriti (candidature) o errore JSON 400 (registrazione, reset). Ogni rifiuto anti-spam JSON include un `form_ts` nuovo, che il JS rimette nel campo nascosto (altrimenti il nuovo tentativo ripartirebbe dal valore scaduto); dopo ogni invio fallito il JS chiama `turnstile.reset()` e `grecaptcha.reset()`, i token sono monouso. Il JS di registrazione e reset invia anche `g-recaptcha-response`. Le pagine ripresentate lato server hanno già timestamp e widget nuovi.
- Nella registrazione il controllo precede ogni validazione: "Username in uso"/"Email registrata" non sono interrogabili senza captcha.
- Log: una riga `[ANTISPAM] modulo=<nome> ip=<ip> motivo=<honeypot|too_fast|expired|captcha_failed|captcha_unavailable>` per ogni rifiuto, senza dati personali.
- CSP (`app/__init__.py`): `https://challenges.cloudflare.com` in `script-src`, `connect-src`, `frame-src`; per reCAPTCHA `https://www.google.com` e `https://www.gstatic.com` in `script-src` e `frame-src` (`www.google.com` era già in `connect-src` e `frame-src`).
- Cookie: Turnstile non usa cookie di profilazione; riga nella tabella "Necessari" della cookie policy.
- Cookie reCAPTCHA: il widget Google imposta il cookie tecnico `_GRECAPTCHA` (6 mesi) e invia a Google LLC i dati di interazione con il widget. È un cookie di sicurezza strettamente necessario al modulo: nessun banner di consenso nuovo. La cookie policy lo elenca tra i "Necessari" solo quando reCAPTCHA è attivo (`recaptcha_settings()` nella view `shop.cookie_policy`).

### Test

`test/test_captcha_antispam.py` (Turnstile sempre mockato) e `test/test_captcha_recaptcha.py` (scelta del fornitore, `both`, hostname, fail-closed, impostazioni, CSP, cookie policy; siteverify sempre mockato); helper `test/antispam_helpers.py:antispam_ok(form_name)` per i test che inviano questi moduli (timestamp retrodatato + honeypot vuoto).
