# Pagine evento a blocchi

Dalla v1.104.0 (spec `docs/superpowers/specs/2026-10-13-layout-pagina-evento-design.md`) le pagine dell'evento sono sequenze ordinabili di blocchi e righe di contenuto, con un layout globale personalizzabile per evento e per pagina.

English version: [README-EVENT-PAGES_EN.md](README-EVENT-PAGES_EN.md).

## Pagine e blocchi

| Pagina (`page`) | Template | Blocchi ammessi |
| --- | --- | --- |
| `detail` (dettaglio evento) | `events/event_detail.html` | `location`, `description`, `about_you` (Sondaggio), `tickets`, `options`, `gadgets` |
| `schedule` (Programma) | `events/event_schedule.html` | `page_content`, `location`, `description` |
| `rooms` (Camere) | `rooms/event_rooms.html` | idem |
| `participants` (Chi partecipa) | `events/event_participants.html` | idem |
| `badges` (Badge) | `tickets/badges.html` | idem |
| `survey` (Sondaggio) | `tickets/survey.html` | idem |

In tutte le pagine si possono inserire righe di contenuto `event_global` e `event` (di quell'evento).

- Default (migrazione `b7d2f4a8c615`): il dettaglio ha i sei blocchi nell'ordine storico; le altre pagine hanno solo `page_content`. Ogni pagina resta identica a prima finché lo staff non cambia qualcosa.
- Blocchi nascosti: Biglietti non si nasconde (porta acquisto e avvisi di evento concluso/esaurito). Opzioni nascoste: manca anche il marcatore `reuse_options_form`, quindi il salvataggio del carrello non tratta le opzioni come rimosse. Sondaggio nascosto: ruoli e "prima volta" già scelti restano nel form come campi nascosti.
- Segnaposto nei link: con `url_attr` il link completo passa da `safe_link_url` (vuoto se non valido, e il box si nasconde); nel body, dopo una sostituzione, il testo viene risanificato con `sanitize_content_with_embeds`.
- Righe nelle pagine evento: wrapper `.row g-4 mb-4 justify-content-center`, così i box mostrati restano centrati anche quando altri sono nascosti (segnaposto vuoto, requisiti).
- Box cliccabile: link del pulsante senza testo → tutto il box porta al link (`stretched-link`, classe `wo-card--link` con effetto al passaggio del mouse), nessun pulsante; `aria-label` dal titolo o dal testo del box. Se il link usa un segnaposto vuoto il box non si mostra. Esempio: riga "Bottoni evento" con `{location_url}`, `{tickets_url}`, `{schedule_url}`, `{participants_url}`.
- Icone nei box: `<i class="bi …"></i>` nel body. L'editor delle righe usa `tinymce_savebar_hooks(..., keep_icons=true)`, che aggiunge `i` agli elementi non vuoti dello schema TinyMCE (altrimenti gli `<i>` vuoti vengono eliminati).
- Testata: titolo, date e pulsanti dell'evento restano fuori dai blocchi. Nel dettaglio la testata è inclusa con `hide_location`/`hide_description` e location e descrizione diventano i blocchi `events/_block_location.html` e `_block_description.html` (stesso markup).
- Pagina dettaglio (`events/_event_layout.html`, variabile `mode`):
  - `cart`: utente loggato, acquisto aperto. Tutta la sequenza è dentro il form `event_save_cart`, quindi i blocchi d'acquisto restano nel form anche riordinati.
  - `public`: non loggato, oppure loggato con iscrizioni non ancora aperte per lui (niente biglietto pagato, niente accesso anticipato/staff; countdown sopra i blocchi), solo il blocco Biglietti nella versione pubblica (`_block_tickets_public.html`): stessa card di `_block_tickets.html` (colore del livello, spunte, niente immagini dei gadget), senza selezione, pulsante "Accedi per acquistare" verso il login (da loggati solo gli avvisi di disponibilità, senza invito al login).
  - `closed`: evento passato o esaurito; l'avviso (`_block_closed_notice.html`) prende il posto del blocco Biglietti; Sondaggio, Opzioni e Gadget non compaiono.
  - Blocchi in partial `_block_tickets.html`, `_block_options.html`, `_block_gadgets.html`, `_block_survey.html`; macro `low_tickets_label` in `events/_event_macros.html` (importata `with context`).
  - Biglietto preselezionato (v1.140.1): per chi non ha ancora un biglietto, quello scelto in Biglietti › Impostazioni › "Biglietto preselezionato" (`EventTicketSettings.default_ticket_id`, migrazione `c9e5a3b7d1f2`); se non è impostato, è esaurito o non è in vendita, il primo dell'elenco se non esaurito. Se l'utente torna alla pagina con una scelta già fatta (`selected_data.ticket_id`), resta quella. Chi ha già un biglietto vede il proprio livello come prima.
  - Nastro "Best choice" (v1.140.1): con l'interruttore nello stesso riquadro (`EventTicketSettings.best_choice_ribbon`, migrazione `d2f6b4c8e3a1`), la card del biglietto preselezionato porta una fascia in diagonale nell'angolo in alto a destra, nel colore del livello, sia nella versione per chi acquista sia in quella pubblica. Posizione assoluta dentro la card, che ha già `overflow: hidden`: il resto della card non si sposta. Non compare se il biglietto è esaurito. Macro `best_choice_ribbon` in `events/_event_macros.html`, stile `.wo-ticket-ribbon` in `events/event_detail.html`.
- Altre pagine: il contenuto sotto la testata è la macro `page_content()` del template, resa dal blocco `page_content` (non si nasconde). Le pagine non accessibili (programma non pubblicato, camere senza requisiti, badge e sondaggio senza biglietto) usano i loro template o redirect di sempre, senza layout.
- Blocco Sondaggio unico: `events/_block_survey.html` (variabili `survey_mode` `cart`/`standalone`, `selected_first_con`, `selected_roles`, `survey_locked`, `id_prefix`) è lo stesso nel dettaglio (dentro il form d'acquisto) e nella pagina Sondaggio (salvataggio AJAX `updateRolesForm`, `id_prefix='modal_'`). Nomi dei campi invariati. Stili in `events/_survey_styles.html`.

## Modello

- `event_page_sections` (`EventPageSection`): `page`, `event_id` (NULL = layout globale della pagina), `kind`, `ref_id` (riga), `display_order`, `is_visible`.
- Layout personalizzato: esiste per (evento, pagina) quando ci sono sezioni con quell'`event_id` e quella `page`.
- `home_content_rows`:
  - `scope`: `home`, `location`, `event_global`, `event`;
  - `event_id`: per `scope='event'`;
  - `name`: nome interno, solo nel pannello.

Servizio `app/services/event_page_layout_service.py`:
- `layout_sections(event, page)`;
- `page_layout_context(event, page)`: `layout` + `placeholder_ctx` per le view;
- `enable_custom_layout`: copia del globale, righe globali condivise;
- `reset_to_global_layout`: elimina le righe `event` non più usate in altre pagine;
- `add_row`, `add_existing`: blocchi ammessi o righe esistenti;
- `remove_section`: i blocchi fissi non si tolgono;
- `reorder`, `toggle_visible`;
- `delete_row_everywhere`: una riga globale eliminata sparisce da tutti i layout;
- `row_label`.

Una riga globale aggiunta dopo la personalizzazione non compare nei layout già personalizzati: si aggiunge con "Aggiungi esistente".

## Segnaposto

`app/utils/content_placeholders.py`. Valgono in titolo, testo (link compresi), testo e link del pulsante dei box (`partials/_content_row.html`, variabile `placeholder_ctx`).

| Segnaposto | Valore |
| --- | --- |
| `{location_url}` | pagina pubblica della location (vuoto se `page_active` è falso) |
| `{location_name}`, `{location_city}` | nome e città della location |
| `{location_maps_url}` | Google Maps (`map_query` o indirizzo) |
| `{location_website}` | sito della location (validato con `safe_link_url`) |
| `{event_name}`, `{event_url}` | nome e pagina dell'evento |
| `{schedule_url}` | programma (vuoto se non visibile a chi guarda) |
| `{participants_url}` | Chi partecipa |
| `{rooms_url}` | camere (vuoto se non accessibili a chi guarda) |
| `{tickets_url}`, `{options_url}`, `{gadgets_url}` | ancore `#ticketListGroup`, `#optionsSection`, `#gadgetsSection` della pagina evento |
| `{booking_url}` | ancora `#prenota` della pagina evento: inizio dell'area di prenotazione (blocco "Prenota il tuo posto" da loggati, elenco biglietti per gli altri, avviso di evento concluso) |

Regole di sicurezza:
- i valori sono escapati, e titolo e testo del pulsante sono escapati anche nel testo attorno;
- gli URL passano da `safe_link_url`, quindi un `javascript:` diventa vuoto;
- le graffe sconosciute restano intatte;
- un box il cui link del pulsante usa un segnaposto vuoto non viene mostrato (`button_link_is_broken`);
- fuori dalla pagina evento (home, location) i segnaposto valgono vuoto;
- al salvataggio un link fatto di segnaposto (es. `{location_url}`) si valida con un valore fittizio (`probe_link`).

## Pannello

- `/admin/home-content-rows`:
  - card per destinazione: Home, Eventi – righe globali, Eventi – righe del singolo evento, Location;
  - ognuno vede solo le card del suo permesso (`content.manage_home_sections`, `event.manage`, `location.manage`);
  - colonna Nome (`name` o etichetta automatica);
  - "Nuova riga" nelle card Home e Eventi – righe globali.
- Editor della riga:
  - campo "Nome della riga";
  - per le righe degli eventi, il riquadro "Segnaposto disponibili";
  - "Torna indietro" verso la pagina d'origine: per una riga globale aperta dalla scheda Pagine di un evento torna a quella scheda (origine in sessione, chiave `row_edit_origin`, impostata dalla rotta `admin.home_content_row_edit_from_event`; la lista righe e il layout globale la azzerano).
  - Permessi per destinazione (`_check_row_permission`).
- Menu Home del pannello: visibile anche con il solo `event.manage` o `location.manage`; ogni voce segue il permesso della sua rotta.
- `/admin/event-page-layout` (menu Home del pannello, permesso `event.manage`): una scheda per pagina (`#layout-<pagina>`) con:
  - riordino trascinando;
  - occhio;
  - Togli;
  - Aggiungi riga;
  - Aggiungi blocco o riga esistente.
- Editor evento › Pagine (`/admin/events/<id>/pages`): stesse schede.
  - Per ogni pagina "Personalizza questa pagina per l'evento", poi lo stesso editor e "Ripristina layout globale".
  - Editor condiviso in `admin/event_page_layout/_layout_editor.html`.

## Letture e segnaposto

- Le pagine pubbliche non scrivono: se manca il layout globale di una pagina, `layout_sections` restituisce le sezioni di default non salvate. Le sezioni globali vengono create dall'editor admin (GET con commit) e dalle operazioni di modifica.
- `page_layout_context` calcola i segnaposto solo se il layout mostra almeno una riga di contenuto attiva (dettaglio compreso).
- `{rooms_url}` segue la regola del pulsante Camere della testata (`user_has_room_access`, in `room_occupancy_service`).

## Test

- `test/test_event_pages_baseline.py`:
  - caratterizzazione delle pagine prima della scomposizione;
  - layout del dettaglio e del Programma;
  - Sondaggio unico.
- `test_event_pages_layout_service.py`, `test_event_pages_placeholders.py`, `test_event_pages_rows_admin.py`, `test_event_pages_layout_admin.py`.
