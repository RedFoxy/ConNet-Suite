# Badge: template, canvas e icona fursuiter

## Template e canvas

Il template del badge è un canvas di elementi posizionati. Tipi di elemento: testo, forma, foto, QR, immagine, grafica vettoriale, icona fursuiter.

| Componente | File |
|---|---|
| Editor (UI) | `app/templates/admin/badge_template_editor.html` + `app/static/js/badge_template_editor.js` |
| Rendering unico (SVG) | `app/services/badge_svg_service.py` |
| Rasterizzazione (resvg) | `app/utils/svg_raster.py` |
| Export (PNG/PDF, livelli) | `app/services/badge_export_service.py` |
| Cache anteprima | `app/badge_renderer.py` |

L'SVG è generato in un solo punto (`badge_svg_service.py`); anteprime, PNG, PDF ed export a livelli ne derivano.

Layer nascosto: l'occhio nel pannello Livelli (o "Nascondi" nel menu contestuale) imposta `hidden: true` sull'elemento. Il valore è salvato nel layout, resta dopo il salvataggio ed è annullabile. Un elemento nascosto non è disegnato in badge, anteprime, PNG/PDF, export a livelli (nessun file), export SVG né nei font incorporati; se il valore è assente o falso l'elemento è visibile. Reimportando un SVG gli elementi nascosti non vengono toccati. Quando viene nascosto, il layer esce dalla selezione (pannello proprietà chiuso, frecce senza effetto) e non è selezionabile, né dal canvas né dai Livelli, finché non viene riattivato (v1.110.8).

Controllo degli SVG caricati (`app/utils/svg_safety.py`, `svg_upload_is_safe`): parsing XML con allowlist (nessuna ricerca di sottostringhe). Vale per l'icona fursuiter caricata nell'evento e per "Importa SVG" dell'editor (`badge_template_import_svg`). Un SVG è rifiutato se:

- contiene `<!DOCTYPE` o `<!ENTITY`, oppure non è XML ben formato;
- contiene istruzioni di elaborazione (`<?xml-stylesheet …?>`, XSLT) oltre alla dichiarazione `<?xml …?>` iniziale, o attributi in namespace diversi da nessuno, `xlink:href`, `xml:space`/`xml:lang` e metadati degli editor (rifiutati `xsl:version`, `xml:base`); `attributeName` delle animazioni solo come nome semplice (niente `{…}`);
- la radice non è `<svg>` nel namespace SVG;
- contiene elementi fuori dal namespace SVG (sono ammessi solo i namespace di metadati di Inkscape/Sodipodi/RDF/Dublin Core/Creative Commons) o elementi `script`, `foreignObject`, `iframe`, `embed`, `object`, `handler`, `listener`, qualunque sia il prefisso;
- contiene `set`/`animate`/`animateTransform`/`animateMotion` con `attributeName` `href`/`xlink:href` o `on*`;
- contiene un attributo `on*` (maiuscole comprese);
- `href`/`xlink:href` puntano a qualcosa di diverso da `#id` o da `data:image/png|jpeg|webp` (le entità carattere sono già risolte dal parser, `&#106;avascript:` è rifiutato); `data:image/svg+xml` è ammesso solo su `<image>`, come negli export dell'editor;
- un attributo o un elemento `<style>` contiene `url()` verso qualcosa di diverso da `#id`, da un'immagine incorporata o da un font incorporato (`data:font/...`), oppure `@import` o escape CSS (`\`).

Gli export SVG dell'editor (font `@font-face` incorporati, grafiche vettoriali incorporate) restano reimportabili.

Sfondo e immagini (asset) del template: oltre all'estensione (`png`, `jpg`, `jpeg`, `webp`) si controlla il contenuto con `is_valid_product_image` (v1.134.0); un SVG o HTML rinominato `.png` è rifiutato (messaggio "Sfondo non valido: formato non supportato o file corrotto."). I font (`ttf`, `otf`) hanno il solo controllo di estensione. La foto badge (admin e portale) è salvata da `save_badge_photo`: JPEG, max 600x800, senza EXIF.

## Icona fursuiter

Elemento `fursuit_icon` del template, disegnato da `app/services/badge_fursuit_icon.py`.

- Regola: viene disegnato solo se il titolare ha il ruolo di partecipazione `fursuiter` nel profilo `is_latest`; altrimenti l'elemento non disegna nulla. Un utente anonimizzato GDPR (`User.is_gdpr_anonymized`) non riceve l'icona: la routine GDPR non rimuove i ruoli di partecipazione, il controllo è esplicito in `is_fursuiter`.
- Configurazione per evento: Eventi › Badge › "Icona fursuiter sul badge". Tre modalità, salvate nelle colonne `events.fursuit_icon_mode`, `events.fursuit_icon_image`, `events.fursuit_icon_bootstrap` (migrazione `f3a9c2e7b154`):
  - `paw`: zampina (predefinita), tracciato `static/images/badge_paw.svg`;
  - `image`: immagine caricata (PNG, JPG, WEBP, SVG; clic, trascinamento o Ctrl+V), salvata con il pulsante Salva in `static/uploads/events/<id>/fursuit_icon/`. Le immagini raster sono aperte con Pillow e salvate con l'estensione del formato reale (`PNG`→png, `JPEG`→jpg, `WEBP`→webp): un JPEG chiamato `.png` diventa `.jpg` (il resolver sceglie il MIME dall'estensione e resvg non disegna un'immagine con MIME diverso dal contenuto). File illeggibili o di altro formato sono rifiutati;
  - `bootstrap`: icona Bootstrap Icons indicata per nome (es. `bi-star-fill`). Il nome è normalizzato: minuscolo, accettata la stringa di classi copiata dal sito (`bi bi-star-fill`) e il nome senza prefisso (`star-fill`), entrambi salvati come `bi-star-fill`.
- Icona Bootstrap: convertita in tracciato vettoriale con fontTools a partire da `bootstrap-icons.woff` (resvg non legge i font woff). `fonttools==4.66.1` è in `requirements.txt`.
- Sostituzione dell'immagine: caricando una nuova immagine il file precedente viene cancellato dopo il commit, solo se (realpath) dentro `static/uploads/events/<id>/fursuit_icon/`; errori di filesystem ignorati. Passando a `paw` o `bootstrap` il file resta, per poter tornare a `image` senza ricaricarlo.
- Ripiego: se l'immagine manca o il nome Bootstrap non esiste viene usata la zampina. In modalità `image` senza percorso si usa la zampina senza warning. Se il file manca su disco viene scritto nel log un solo warning per processo e per percorso (`_WARNED_MISSING`) invece di uno per badge, e in Configurazione badge compare l'avviso "Il file dell'icona fursuiter non è più presente: sui badge viene usata la zampina. Ricarica l'immagine." (`event_icon_file_missing`).
- Export massivo (`select_badges`, usato da `export_badges_job`): `selectinload` di `user` → `profiles` → `participation_roles`, una query per livello invece di ~3 per badge.
- Editor: l'anteprima mostra sempre la zampina, indipendentemente dalla configurazione dell'evento e dal ruolo.
- Colore: proprietà dell'elemento; vale per zampina e icone Bootstrap; l'immagine caricata mantiene i propri colori.
- Cache anteprima: si rigenera quando cambia il ruolo del titolare o la configurazione dell'icona dell'evento.

## Stampa ed export

Pagina Eventi › Badge › Stampa (`/admin/events/<id>/badges_export`, permesso `event.manage`). Dalla v1.138.0 c'è un solo export massivo; la logica sta in `app/services/badge_export_service.py` (`parse_export_options`, `select_badges`, `write_badges_zip`, `write_single_badge_zip`).

### Perimetro

Entrano solo i badge degli utenti con un biglietto pagato per l'evento (`_badge_print_user_ids`, costruito su `_badge_ticket_orders`, che restituisce le coppie utente/ordine e serve anche ai promemoria del badge vuoto); i badge fursuit extra non ancora pagati restano fuori (`unpaid_extra_badge_ids`). Lo stesso controllo vale per l'export massivo e per ogni export del singolo badge (`badge_in_print_scope`); fuori perimetro le route del singolo rispondono 404.

### Scelte della barra Esporta

| Campo | Valori | Note |
|---|---|---|
| Filtro (`filter_type`) | Tutto (`all`), Tutte le fasce (`personal`), Singola fascia (`tier_<id biglietto>`), Solo fursuit (`fursuit`) | Le fasce prendono solo i badge personali, mai i fursuit. La select della fascia compare solo con Singola fascia |
| Stato di stampa (`print_state`) | Da stampare (`to_print`, predefinito), Già stampati (`printed`), Tutti (`all`) | Solo l'export dei badge da stampare li segna stampati (`is_printed`, `printed_at`) |
| Contenuto (`content`) | Dati + badge (`data_and_badges`), Solo dati (CSV + file) (`data_only`), Solo badge (`badges_only`) | Scelto a ogni export |
| Elementi separati (`separate_elements`) | casella | Con i badge aggiunge gli elementi di ogni badge; con Solo dati è disattivata e ignorata |

Valori non validi tornano ai predefiniti (`all`, `to_print`, `data_and_badges`, nessun elemento). L'ultima scelta resta nel browser (`localStorage`, chiave `wo.badgeExport.prefs`). Con badge spuntati nella coda il form manda `badge_ids`: si esportano solo quelli e il filtro non conta; lo stato di stampa decide ancora se passano nello storico. Una selezione senza id validi risponde 400 e non esporta la coda intera.

### Avvio e stato di stampa

`POST /admin/events/<id>/badges_export/run` (`admin.export_badges`, CSRF) accoda il job RQ `export_badges_job` sulla coda `low` e risponde `{job_id, status_url}` alle richieste fetch. Se nessun badge corrisponde risponde 400 (o flash) senza accodare nulla. Avanzamento e download passano da `/admin/jobs/<id>/status` e `/admin/jobs/<id>/download`, che controllano il permesso e che il job sia di chi l'ha avviato.

Con "Da stampare" il job segna stampati i badge che hanno almeno un file nello ZIP, sotto lock di riga e ricontrollando `is_printed`: un badge segnato nel frattempo da un altro export tiene la sua data. Con "Già stampati" e "Tutti" lo stato non cambia.

Nome dello ZIP: `Badge_<filtro>_<contenuto>_<evento>_<AAAAMMGG>.zip`, con `selezione` al posto del filtro quando ci sono badge spuntati.

### Cartelle e nomi dei file

Al primo livello una cartella per fascia (nome del biglietto; omonimi e nomi riservati diventano `_1`, `_2`... tramite `_TierFolderAllocator`) e `fursuit/`. In ogni cartella:

| Contenuto | File |
|---|---|
| Dati | `Badge_<cartella>.csv`, QR `qrcode_<numero tessera>.png`, foto col nome di upload (`_1`, `_2`... se due foto diverse hanno lo stesso nome), `background_<cartella>.png` con gli elementi fissi del modello già disegnati (un file per modello; un secondo modello nella stessa cartella dà `background_<cartella>_2.png`). Senza layout c'è il file grezzo `background_<id modello>.<ext>` |
| Badge | `badge_<numero tessera>.png` per il personale, `badge_fursuit_<id badge>.png` per il fursuit e per il personale senza numero tessera. Due badge personali dello stesso utente nella stessa cartella: il secondo prende `_<id badge>`. Se il modello non ha layout, foto e QR finiscono in `foto/` e `qrcode/` al primo livello |
| Elementi separati | `<cartella>/elementi/<nome>/element_*` (testi SVG, immagini PNG) e `background.png` se il modello ha uno sfondo |

Fino alla v1.137 lo sfondo statico si chiamava `badge_<cartella>.png` e poteva coincidere col badge composto `badge_<nome>.png`. Chi apre il file per nome deve usare il nome nuovo; i modelli di stampa unione che leggono la colonna `background` del CSV non cambiano.

### CSV

Uno per cartella, separatore `;`, codifica UTF-8 con BOM (`utf-8-sig`), intestazione `BADGE_CSV_HEADER`: `id_member`, `field_1`…`field_4`, `picture`, `background`, `qrcode`, `qrcode_url`. `picture`, `background` e `qrcode` riportano i nomi dei file nella stessa cartella; restano vuoti quando il file non c'è (per esempio il fursuit non ha QR).

### Singolo badge

Contenuto ed Elementi separati valgono anche per il singolo badge:

- riga di Badge › Stampa, pulsante Stampa (`POST /admin/events/<id>/badges_export/<badge_id>/zip`): usa le scelte della barra Esporta. Un badge in coda passa nello storico; la ristampa di un badge già stampato lascia la data com'è;
- Servizio badge: select Contenuto e casella Elementi separati nel modulo (vedi [`README-SERVIZIO-BADGE.md`](README-SERVIZIO-BADGE.md));
- scheda Badge dell'utente in admin, pulsante Scarica (`POST /admin/users/<id>/badges/<badge_id>/export`, `admin.user_detail_badge_export`): menu con contenuto ed elementi; non cambia lo stato di stampa. Fuori perimetro il pulsante è disattivato; senza `event.manage` non compare. La pagina controlla il perimetro con una query per evento (`badge_ids_in_print_scope`).

ZIP del singolo: `{username}_{id utente}_Badge_{evento}.zip` con `badge_<nome>.png`, `elementi/<nome>/` e `data/` (CSV, QR, foto, `background_<id modello>.png`). Il file singolo PDF/TIFF/PNG/SVG (`/admin/event-badges/<id>/export`) applica lo stesso perimetro.

### Permessi e registro

| Azione | Permesso | Registro |
|---|---|---|
| Export massivo | `event.manage` | `badge.export` (filtro, stato, contenuto, elementi separati, badge selezionati, numero di badge, badge segnati, nome del file); la route è in `_AUDIT_SKIP` e il job scrive la riga |
| Pulsante Stampa della riga | `event.manage` | riga automatica dell'hook di audit (POST) |
| File singolo PDF/TIFF/PNG/SVG | `event.manage` | nessuna riga (GET) |
| Scarica dalla scheda utente | `event.manage` | `badge.export.single` (badge, evento, contenuto, elementi separati, nome del file) |
| Servizio badge | `badge.service` | `badge.service.export`, con `content` e `separate_elements` |

## Anteprima nelle pagine pubbliche

- Finestra a schermo intero condivisa da `tickets/badges.html` e `events/checkout_badges.html`: partial `events/_badge_full_modal.html`.
- Didascalia: misure del badge calcolate dall'immagine (generata al DPI di anteprima: `px / DPI × 25,4` mm), DPI di anteprima e di stampa da `badge_renderer.badge_dpi_values(event)` (override `Event.badge_preview_dpi` / `badge_export_dpi`, altrimenti `BADGE_PREVIEW_DPI` / `BADGE_EXPORT_DPI`). Test: `test_badge_preview_modal_dpi.py`.

## Test

- `test/test_badge_fursuit_icon_model.py`
- `test/test_badge_fursuit_icon_render.py`
- `test/test_badge_fursuit_icon_config.py`
- `test/test_badge_template_editor_fursuit_icon.py`
- `test/test_svg_safety.py`
- `test/test_badge_export_unified.py`, `test/test_badge_export_routes.py`, `test/test_badge_export_single.py` (export)

```bash
docker exec connet_web pytest -q test/test_badge_fursuit_icon_model.py test/test_badge_fursuit_icon_render.py test/test_badge_fursuit_icon_config.py test/test_badge_template_editor_fursuit_icon.py
docker exec connet_web pytest -q test/test_badge_export_unified.py test/test_badge_export_routes.py test/test_badge_export_single.py
```

## Promemoria del badge vuoto

Dalla v1.139.0 il super cron (Task 14, `app/services/badge_reminder_service.py`) ricorda di compilare il badge a chi altrimenti lo riceverebbe stampato vuoto.

Destinatari, per ogni evento:
- evento attivo (`is_active`) e futuro (`start_date` dopo adesso) con modello di badge personale (`badge_template_personal_id`) e badge non ancora bloccati (`badge_lock_date` assente o futura);
- utente nel perimetro di stampa (`_badge_ticket_orders`: biglietto pagato per l'evento, o padre pagato con biglietto di un ordine dell'evento);
- badge personale assente, oppure presente con `field_1..field_4` tutti vuoti (gli spazi contano come vuoto). Il badge fursuit non conta.

Se il profilo è pubblico (`show_in_public_list`) e ha nome o avatar, a campi vuoti la stampa usa quei dati (`_field_data_for`, `badge_photo_candidates`). Il promemoria parte lo stesso, con un altro testo: dice che sul badge finiranno i dati del profilo pubblico (nome e foto) e dà due link, alla pagina Badge per personalizzarlo e al profilo pubblico (`user.public_profile`). Gli altri ricevono il testo "il tuo badge è ancora vuoto".

Tipi di promemoria (`BadgeReminderLog.kind`):

| Tipo | Quando parte |
|---|---|
| `after_purchase` | tra 24 e 72 ore dopo il pagamento del primo ordine con biglietto (ricevuta più vecchia) o dopo l'ultima cessione completata con cui l'utente ha ricevuto il biglietto, se è più recente. Senza ricevuta non parte: `Order.updated_at` cambia a ogni modifica dell'ordine. Il margine di 48 ore copre un cron fermo; gli acquisti più vecchi non lo ricevono, nemmeno al primo giro dopo il deploy. |
| `month_before` | negli ultimi 30 giorni prima dell'inizio, se la finestra di `after_purchase` (pagamento + 72 ore) si chiude prima della soglia dei 30 giorni, o se non c'è una data di pagamento. Chi compra dentro i 30 giorni o a ridosso riceve solo `after_purchase`: i due promemoria non partono mai nello stesso giro. |

Registro anti-duplicato: tabella `badge_reminder_logs` (migrazione `f3a9c1d7b2e5`), vincolo unico su `user_id`, `event_id`, `kind`. La riga si scrive prima dell'invio: se un altro giro l'ha già scritta, il vincolo blocca il secondo invio. `notify_user` gestisce da sé gli errori di email e Telegram, quindi ogni promemoria parte al massimo una volta. Solo un errore prima dell'invio annulla la riga, e il promemoria riparte al giro dopo se è ancora dovuto. Gli errori dei singoli utenti finiscono negli avvisi non bloccanti del cron (`send_staff_alert` a fine giro), gli altri utenti ricevono comunque il promemoria.

Invio con `notify_user`, `notif_type` `badge_empty_reminder` (in-app, email `email/badge_empty_reminder.html`, Telegram secondo le preferenze), nella lingua del destinatario (`user_language`). `notify_user` legge le preferenze senza `get_profile()`, quindi non crea profili bozza a chi non ha un profilo. Il link porta alla pagina Badge dell'ordine (`portal_tickets.ticket_badges`, slug e prefisso nella lingua del destinatario).

Test: `test/test_badge_reminders.py`.

## Servizio badge

Badge su richiesta per lo staff (ristampa o badge aggiuntivo) senza scrivere nel DB: vedi [`README-SERVIZIO-BADGE.md`](README-SERVIZIO-BADGE.md).
