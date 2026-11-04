# Menu "Il tuo evento"

Area dell'utente con un biglietto pagato per un evento non ancora concluso. Il biglietto di riferimento è `get_current_ticket_order(user_id)` (`app/services/order_service.py`), cioè l'ordine biglietto (`order_kind == 'standard'`) pagato più imminente. Gli acquisti accessori (`extra_badge_fee`), le camere e i conguagli non contano come biglietti dal 03/10/2026; prima, un acquisto accessorio rimasto a chi aveva ceduto il biglietto teneva attivo il menu. Lo stesso criterio alimenta il context processor `inject_current_ticket_order` (`current_ticket_order` nei template) e le pagine descritte sotto.

## Voci del menu

Le voci sono definite in `app/templates/base.html`. La pagina "I tuoi Biglietti" (`/tickets/`, sezione sotto) le ripete nei riquadri di ogni biglietto e va tenuta allineata a mano. Il clic sulla voce "Il tuo evento" della barra porta a `/tickets/`.

Dalla v1.118.0 la voce è un pulsante a blocco come il menu account (`.wo-nav-account-btn.wo-nav-event-btn`): icona biglietto, nome dell'evento di `current_ticket_order` (il biglietto pagato più imminente) troncato con i puntini e, sotto, "Il tuo evento". La tendina `.wo-nav-event-menu` è allineata a destra (`dropdown-menu-end` + regola per l'apertura al passaggio del mouse) e usa le righe `.wo-mmenu-row` del menu mobile, con le voci affiancate a coppie (`.wo-mmenu-split`) e gli annullamenti in rosso (`.wo-mmenu-row-danger`). Ordine: Riepilogo, Profilo pubblico, Gestisci camera (se `user_has_room_access`), Acquista Gadget, Chi partecipa / Programma / Badge / Sondaggio, "Gestione Biglietto:" con Aggiorna livello / Stampa / Trasferisci, annullamenti. Le tendine della barra hanno larghezza e altezza limitate alla finestra (`max-width: calc(100vw - 24px)`, `max-height: calc(100vh - 130px)`, scorrimento interno), quindi non escono dallo schermo.

Su mobile (sotto lg, dalla v1.108.1) la voce non sta nell'hamburger (`.wo-nav-tickets` nascosta in `style.css`). Al suo posto, con la stessa condizione (`current_ticket_order`), c'è il pulsante fluttuante `#woNavTicketsMobile` (`.wo-nav-tickets-mobile`, dentro `#mainNavbar` sticky): sta subito sotto la barra, a tutta larghezza con 20px per lato, porta a `/tickets/` e mostra il nome dell'evento con "Il tuo evento" sotto. Il menu mobile a tutto schermo lo copre quando è aperto; `.main-content` ha 60px di margine superiore per fargli posto. Da non loggati lo stesso posto ospita il pulsante giallo "Accedi" (`#woNavLoginMobile`, `.wo-nav-login-float`, dal 16/10/2026), mentre nel menu mobile ci sono Accedi e Registrati.

Dalla v1.100.0 la vecchia pagina guida `tickets/event_menu_guide.html` è rimossa: `/it/il-tuo-evento` e `/en/your-event` (`portal_tickets.event_menu_guide`, login richiesto) rimandano a `/tickets/` per i link già salvati.

Le macro `hub_tile`/`hub_label` in `app/templates/_hub_macros.html`, con lo stile `.wo-hub-*` in `static/css/style.css`, sono usate da `user/account_menu_guide.html` (`/it/il-mio-account`). La pagina mostra, con un biglietto attivo, la testata del prossimo evento in cima come le altre pagine; poi l'intestazione con avatar e credito residuo, i gruppi Staff (solo staff), Profilo e tessera, Acquisti, Impostazioni e il pulsante Esci.

| Voce | Destinazione |
|---|---|
| Riepilogo | `portal_tickets.event_summary` |
| Gestisci camera | pagina camere dell'evento (solo se `user_has_room_access`) |
| Chi partecipa / Programma | pagine pubbliche dell'evento; Programma solo se `schedule_visible_for(event)` (context processor, stesse regole del tasto nella pagina evento: visibilità, data `schedule_visible_from`, biglietto/tessera/approvazione) |
| Badge / Sondaggio | pagine del biglietto |
| Acquista Gadget | pagina evento, sezione opzioni |
| Aggiorna livello / Stampa / Trasferisci | gestione del biglietto |

Senza biglietto attivo il riepilogo rimanda all'elenco eventi e, dal 04/10/2026 (v1.69.0), il menu non compare nella barra di navigazione. Dopo un acquisto recente (`Order.is_recent_purchase`, 7 giorni) una freccia rimbalzante segnala il menu per 3 caricamenti di pagina. Su mobile punta al pulsante sotto la barra. Il contatore `woEventMenuHint` sta nel localStorage ed è legato al codice del biglietto, quindi un nuovo biglietto la riattiva.

Tutte le pagine del menu (riepilogo, badge, sondaggio, cessione, annullamento opzioni/gadget; camere, partecipanti e programma già prima) mostrano in cima la testata grafica dell'evento: partial `tickets/_your_event_header.html` (include `events/_event_header.html` con `hide_event_details` e `show_back_to_event_btn`), con le variabili `event`, `is_past_event`, `show_schedule_btn` passate dalla vista tramite `_event_header_ctx(event)`. Anche la pagina delle proposte di cessione ricevute (`transfers_received`) ha la testata, una per evento, con le proposte raggruppate per evento.

## Ritorno dal pagamento

Dopo un pagamento riuscito, `_after_payment_redirect(order)` in `portal_checkout.py` porta l'utente a "I tuoi Biglietti" (`/tickets/`, dalla v1.100.0; dalla v1.84.2 alla v1.99 era la guida `/it/il-tuo-evento`) se ha un biglietto attivo (`get_current_ticket_order`), altrimenti al dettaglio dell'ordine appena pagato con la ricevuta. Vale per il ritorno da Stripe/PayPal, anche quando il webhook ha già finalizzato l'ordine, per l'ordine interamente coperto dal credito residuo, per l'ordine gratuito con coupon e per la camera pagata con il credito. Errori di verifica, annullamenti e ordini non pagati restano sul dettaglio ordine.

## Riepilogo

`portal_tickets.event_summary` (`/it/il-tuo-evento/riepilogo`, `/en/your-event/summary`), template `tickets/event_summary.html`. Sezioni:

- Biglietto: nome del tier con il suo colore (`ticket_tier_accent`, `app/utils/tiers.py`, lo stesso delle card della pagina evento: Super Sponsor viola, Exclusive/Platino grigio-ardesia, Sponsor ambra, altrimenti verde) e gadget inclusi nel tier (`TicketIncludedGadget`). Pulsante "Aggiorna il biglietto" (pagina evento, `#ticketListGroup`).
- Opzioni acquistate e Merchandise acquistato: righe non annullate e non incluse nel tier, dell'ordine biglietto e degli acquisti successivi pagati (figli `extra_badge_fee` dello stesso utente, `get_owned_descendants`). Pulsante "Acquista altro merchandise e opzioni" (pagina evento, `#optionsSection` / `#gadgetsSection`).
- Badge aggiuntivi (solo se acquistati): badge collegati alle righe di supplemento attive (`extra_badges_for_order`), pulsante "Gestisci i badge". Eliminare dalla pagina Badge un badge aggiuntivo già acquistato lo rimborsa come un'opzione (`release_extra_badge_fee`).
- Camera (solo se `user_has_room_access`): camera propria o da ospite (`get_user_room_for_event`) con tipo, date, ruolo e occupanti. Pulsante "Gestisci la camera", oppure "Trova una stanza o prenotane una" se l'utente non ha una camera.

## Annulla opzioni e gadget

`portal_tickets.manage_addons` (`/tickets/addons/<uid>`), template `tickets/manage_addons.html`. Mostra solo opzioni e gadget acquistati con il biglietto e con gli acquisti successivi pagati (`addon_source_orders`/`addon_items`, figli `extra_badge_fee`; `addon_items_for_management`). Le opzioni sono card come quelle dei gadget, con il solo pulsante "Rimuovi" ("Ripristina" annulla la scelta); i gadget hanno quantità 0..acquistata e "Rimuovi".

Prima dell'invio, se ci sono opzioni da annullare o gadget ridotti, la modale `confirmAddonsModal` elenca le voci (quantità da X a Y, "rimosso del tutto", "richiesta allo staff" per le voci in coda staff) con "Torna indietro" (nessuna modifica) e "Conferma rimozione". Senza modifiche il modulo parte direttamente (v1.111.0). La conferma (`submit_addon_changes`) passa da `request_option_removal` / `request_gadget_quantity_reduction` (approvazione, credito, ricevuta).

Le voci che l'utente non può rimuovere da solo (riduzione disattivata per l'evento o finestra post-acquisto scaduta) diventano richieste allo staff solo con `?transfer=1` (dalla cessione biglietto); altrimenti sono in sola lettura. Dettagli sulla cessione in `README-CESSIONE-BIGLIETTO.md`.

## Pagina "I tuoi Biglietti" (/tickets/)

`portal_tickets.tickets_list`, template `tickets/tickets_list.html` (v1.100.0, anteprima Stitch "WildOut - I tuoi Biglietti"). Per ogni ordine attivo (evento non concluso, con riga biglietto) l'helper `_ticket_card(order, current_order_id)` restituisce: `room_cancellable`, `tier_name`/`tier_color` (`ticket_tier_accent`), `location_label` (nome e città della location), `days_to_start`, `is_running`, `qr_base64` (QR di check-in `admin.checkin_perform`, solo se pagato), `is_current`, `transfer_enabled`, `can_cancel`, `cancel_deadline` (`user_cancellation_deadline`), `receipt_available` (ricevuta del proprietario, `receipt_owner_user_id`).

- Pass: copertina, stato, fascia, codice ordine, giorni all'inizio / "In corso", date, luogo, QR. Il clic sul QR apre la modale `qrZoomModal` con il QR ingrandito su fondo bianco e sfondo oscurato (backdrop 0.9); si chiude toccando ovunque (v1.100.1).
- Ordine pagato: "Riepilogo evento" solo se `is_current` (ordine di `get_current_ticket_order`, lo stesso del menu e di `event_summary`), altrimenti "Pagina evento"; "Scarica biglietto". Seguono tre riquadri con le voci del menu, con le stesse condizioni:
  - *Il tuo evento*: Profilo pubblico (dalla v1.118.0), Gestisci camera se `user_has_room_access`, Chi partecipa, Programma se `schedule_visible_for`, Badge, Sondaggio.
  - *Gestione biglietto*: Aggiorna livello `#ticketListGroup`, Stampa biglietto, Trasferisci / Cedi se `transfer_enabled`. In fondo "Annulla biglietto" se `can_cancel`, che porta al dettaglio ordine `#cancel` (resta l'unico flusso di annullamento con scelta del rimborso), e "Annullabile fino al" se `cancel_deadline`.
  - *Acquisti e ordine*: Acquista gadget `#optionsSection`, Dettagli ordine, Ricevuta se `receipt_available`, "Annulla camera" se `room_cancellable` e `user_has_room_access`, verso la pagina camere con ancora `#gestisci-camera-cancel`. `room_cancellable` viene da `owned_cancellable_room(user, event_id)` in `room_occupancy_service.py`: camera attiva di cui l'utente è proprietario e che può cancellare adesso secondo `room_cancellation_block_reason` (stessi controlli della route `create_cancellation_route`: funzione attiva per l'evento, camera non bloccata dallo staff, nessuna richiesta in corso, nessun pagamento in sospeso).
- Menu "Il tuo evento": in fondo a "Gestione Biglietto" ci sono le stesse due voci, "Annulla biglietto" (`current_ticket_order.can_be_cancelled`) e "Annulla camera" (`room_cancellable_for(event)`, context processor accanto a `user_has_room_access`), solo finché l'annullamento è possibile.
- Ancora `#cancel` nel dettaglio ordine: apre subito il modale di annullamento (click sul tasto `id="cancel"`) e viene tolta dall'URL.
- Link diretto al modale camera: `rooms/event_rooms.html` apre "Gestisci la tua camera" se l'URL ha l'ancora `#gestisci-camera`, su una sezione con `#gestisci-camera-<data-rm-panel>` (es. `cancel`); l'ancora viene tolta dall'URL con `history.replaceState`.
- Ordine non pagato: Paga e Annulla (`pending_payment`, modale `cancelTicketModal`), Paga Iscrizione (`pending_membership` con `linked_order`), Chi partecipa, Camere, Dettagli; niente QR né riquadri.
- Eventi passati: collapse con Dettagli, Badge, Biglietto, Ricevuta.

Modificando le voci del menu "Il tuo evento" in `base.html` va aggiornata anche questa pagina.

## Test

`test/test_tickets_list_page.py`, `test/test_event_menu_visibility.py`, `test/test_payment_return_redirect.py`, `test/test_event_summary.py`, `test/test_event_account_menu_guide.py`, `test/test_transfer_addon_removal_request.py`.
