# Infopoint TV

Schermi informativi di un evento (TV con Raspberry Pi o Mac mini): schermate a rotazione, programma che si aggiorna, avvisi urgenti con suono, musica di sottofondo, saluti al check-in e alla scansione del badge con webcam, foto Live mandate dal bot Telegram, transizioni configurabili. Funziona anche con la rete instabile o assente. Spec: `docs/superpowers/specs/2026-10-20-infopoint-tv-design.md`, `docs/superpowers/specs/2026-10-21-infopoint-live-transizioni-design.md`, `docs/superpowers/specs/2026-10-21-infopoint-abbinamento-tv-design.md`.

## Permessi e ruoli

| Permesso | Nome | Ruoli |
|---|---|---|
| `infopoint.manage` | Eventi - Infopoint: schermate, flussi e TV | Direttivo, ConOps (Admin via `admin.all`) |
| `infopoint.alert` | Eventi - Infopoint: avvisi urgenti | Direttivo, ConOps, Security, Check-in (Admin via `admin.all`) |
| `infopoint.photo` | Infopoint - Invio foto Live (staff) | Media Crew, Direttivo (Admin via `admin.all`) |
| `infopoint.moderate` | Infopoint - Moderazione foto Live | Direttivo, ConOps (Admin via `admin.all`) |

Ruolo **ConOps** ("Operazioni convention"): `event.checkin`, `user.data.view`, `telegram.send_msg`, `infopoint.manage`, `infopoint.alert`, `infopoint.moderate`.

`infopoint.photo` **non rende staff**: è in `NON_STAFF_PERMISSIONS` (`models/user.py`), escluso da `User.is_admin_or_staff()`. Chi ha solo quel permesso (es. Media Crew) usa il bot, non entra in `/admin` (redirect a `shop.index`) e ha il timeout di sessione degli utenti.

Dove si vede:
- menu Eventi, voce **Infopoint** (`/admin/infopoint`): con `infopoint.manage` o `infopoint.alert`; elenca gli eventi in corso e prossimi con i link alla tab Infopoint (se `manage`) e agli avvisi (se `alert`). È l'ingresso per ConOps, che non ha `event.manage`;
- menu Eventi, voce **Avvisi infopoint** (`/admin/infopoint/alerts`): richiede `infopoint.alert`. Ci porta anche il pulsante "Avvisi urgenti" della card "Avvisi automatici dal programma" nella tab Infopoint, con l'evento già scelto;
- editor evento, tab **Infopoint**: richiede `infopoint.manage`. Chi ha solo `infopoint.manage` vede solo questa tab;
- pagina **Foto Live** dell'evento (`/admin/events/<id>/infopoint/live`): richiede `infopoint.moderate`; raggiungibile dalla voce Infopoint (pulsante "Foto Live" per evento, la voce di menu compare anche a chi ha solo `infopoint.moderate`) e dalla card "Foto Live" della tab Infopoint.

## Modello dati (`models/infopoint.py`)

Tutto per evento. Il programma è `EventScheduleEntry`: nessun dato duplicato. Orari in UTC naive nel DB, sulla TV nel fuso di sistema `APP_TIMEZONE` (mai quello del profilo).

- `InfopointScreen`: tipo (`static`, `schedule`, `schedule_day`, `clock`, `spotlight`, `live`; la scheda "Sta iniziando" è generata dalla TV), durata, opzioni JSON (per i tipi del programma anche le esclusioni: vedi "Esclusioni per schermata"; per la statica `image_side`: vedi "Immagine a sinistra o a destra"; per `spotlight` vedi "Evento in evidenza"; per `live` vedi "Schermata Live sulla TV"; per tutti `transition`, la transizione d'ingresso: vedi "Transizioni"), immagine, attiva; traduzioni in `InfopointScreenTranslation`.
- `InfopointFlow` + `InfopointFlowItem`: sequenza ordinata di schermate, musica di sottofondo (`music_file`: file dell'evento o `library/<nome>` della libreria comune) e volume, tema del saluto (casuale o fisso: foresta, festa, notte stellata), lingua dei testi generati (IT, EN, alternata), suono e durata dei saluti (`scan_greeting_sound`/`scan_greeting_seconds`, `checkin_greeting_sound`/`checkin_greeting_seconds`: vedi "Saluti"), transizione predefinita tra le schermate (`transition_json`, proprietà `transition`).
- Foto Live (vedi "Foto Live"): `InfopointLivePhoto` (`infopoint_live_photos`), `InfopointLiveSettings` (`infopoint_live_settings`, interruttori per evento), `InfopointLiveAcceptance` (`infopoint_live_acceptances`, accettazione del regolamento), `InfopointLiveModMessage` (`infopoint_live_mod_messages`, messaggi Telegram dei moderatori); sul modello `User` i campi `live_photo_blocked`, `live_photo_blocked_reason`, `live_photo_blocked_at`, `live_photo_blocked_by_id`.
- `InfopointDisplay`: la TV. Token segreto (`secrets.token_urlsafe(24)`), flusso, ultimo contatto, calibrazione (`rows`, `safe_margin_pct`, `text_scale`, `light_mode`), `has_camera`.
- `InfopointDevice` (`infopoint_devices`) e `InfopointPairingRequest` (`infopoint_pairing_requests`): browser abbinati alla TV e richieste di abbinamento (vedi "Abbinamento delle TV"); relazioni `InfopointDisplay.devices` e `InfopointDisplay.pairing_requests` con cascade.
- `InfopointAlert`: origine (`delay`, `cancel`, `move`, `reschedule`, `manual`, `checkin`), tipo (`kind`: grafica, vedi "Tipi di avviso"), titolo facoltativo (`title`, `title_en`, max 40 caratteri), testo, suono, durata, flussi destinatari (vuoto = tutti), `expires_at`, `closed_at`.
- `Event.infopoint_auto_alerts`: interruttore per evento degli avvisi automatici (default attivo).
- Migrazioni `e5a9c1d7b3f2_infopoint_tv.py`, `b4d6f8a2c1e9` (revisione degli avvisi), `c7e2a9f4d1b6` (esclusioni per flusso, colonne poi tolte), `d8f3b1c5e2a7` (esclusioni spostate nella schermata), `e5a9c3f7b2d4` (suono e durata dei saluti per flusso), `f2c8a4e6b1d3` (tipo e titolo degli avvisi), `a3d7e1f9c4b2` (transizione del flusso), `b4e8f2a6d1c3` (foto Live, impostazioni, accettazioni, blocco utente), `c5f1a9d3e7b4` (messaggi dei moderatori), `e7a2c9f4b1d6` (transizioni del carosello hero), `d8b3f6a2c9e5` (marcatore `gdpr_hidden_at` delle foto Live), `f157b3dc8c67` (dispositivi e richieste di abbinamento).

### Tipi di schermata

| Tipo | Etichetta admin | Contenuto | Opzioni |
|---|---|---|---|
| `static` | Statica | Titolo, testo HTML, immagine 16:9 | nessuna |
| `schedule` | Programma: adesso e a seguire | Voci non ancora finite (quante `rows` della TV), pillole "Adesso" / "tra N min" | `show_stages`: colonna "Prossimamente nelle sale"; esclusioni di categorie e sale |
| `schedule_day` | Programma della giornata | Tutte le voci del giorno da mostrare, in ordine di orario e `display_order`, su 2 colonne (1 se l’area della schermata non è larga almeno 1,2 volte l’altezza, es. TV in verticale) | `hide_past`: nasconde le voci già finite (default no); esclusioni di categorie e sale |
| `clock` | Orologio | Ora e data grandi, titolo facoltativo | nessuna |
| `spotlight` | Evento in evidenza | Una voce del programma scelta, o le voci di categorie/sale in corso o di prossimo inizio: locandina, titolo, descrizione, orario e sala (tutte le programmazioni se ripetuta) | `mode`, `entry_id`, `categories`, `stages`, `when`, `max_items`, `image_side`: vedi "Evento in evidenza" |
| `live` | Foto Live | Foto pubblicate dal bot Telegram per l'evento, una dopo l'altra, con didascalia e nome di chi l'ha mandata | `photo_transition`, `hold_s`, `max_photos`, `show_caption`, `show_sender`: vedi "Schermata Live sulla TV" |

Programma della giornata (`schedule_day`, calcolato dalla TV):
- Giorno da mostrare, nel fuso di sistema (`tz` del contenuto): il giorno prima finché una sua voce è ancora in corso (es. festa 23:00-02:00, ora affidabile); poi oggi se ha voci; finita l'ultima voce non annullata di oggi, il giorno successivo con voci se esiste; senza voci oggi, il primo giorno successivo con voci (prima dell'evento: il primo giorno), altrimenti l'ultimo. Senza ora affidabile: il primo giorno con voci a partire dalla data del dispositivo, solo orari (nessuna evidenza in corso/finite, `hide_past` ignorato).
- Titolo: quello IT/EN della schermata se compilato, altrimenti "Programma di oggi" / "Programma di sabato 13 giugno" (data nella lingua del giro; "oggi" solo con ora affidabile; senza ora affidabile la data viene dalle voci del giorno mostrato, mai dall'orologio).
- Riga: fascia oraria (fascia originale barrata se ritardata o rinviata), titolo troncato con ellissi, pallino del colore della voce, sala, pillola di stato. Voce in corso evidenziata con "Adesso", voci finite attenuate, annullate barrate con "Annullato".
- Densità: carattere della riga `--t × (1,4 + 6 / righe)` (righe e scala del testo della calibrazione); le righe per colonna si misurano sul viewport reale dopo l'inserimento nel DOM (`Day.mount` in `runtime.js`), mai un numero fisso.
- Pagine: se le voci non stanno, pagine che si alternano dentro la durata (durata ÷ pagine, minimo 6 s per pagina); se servono più di `duration_s` secondi la schermata dura pagine × 6 s, al massimo 3 × `duration_s`: al tetto una pagina può durare meno di 6 s (es. 4 s, 3 pagine: 12 s, 4 s a pagina). Il giro parte dalla pagina con la prima voce in corso o da iniziare e passa comunque da tutte le pagine (senza ora affidabile, o con tutte le voci finite, dalla prima). Indicatore "1/3" a destra del titolo. Mai scroll né overflow. In modalità leggera cambio pagina secco (nessuna transizione).
- Nessuna migrazione: `kind` è `String(20)`; le schermate esistenti `schedule` restano invariate. Una TV con un runtime più vecchio salta i tipi che non conosce.

### Fascia oraria

In tutte le viste del programma (adesso e a seguire, "Prossimamente nelle sale", programma della giornata, scheda "Sta iniziando") l'orario è la fascia `HH:MM – HH:MM` (trattino medio con spazi), nel fuso `tz` del contenuto:
- voce senza fine (`end` null nel contenuto): solo l'inizio;
- voce ritardata o rinviata: fascia originale barrata (`orig_start`–`orig_end`; solo `orig_start` se manca `orig_end`) accanto alla nuova;
- righe della lista e della giornata: la fine in carattere più piccolo sulla stessa riga, colonna dell'orario a larghezza fissa (titoli allineati); il titolo si tronca con ellissi, l'orario non lo copre mai (verificato anche a 12 righe e 1280×720);
- senza ora affidabile valgono le regole già descritte (solo orari, nessun giorno della settimana).

### Esclusioni per schermata

Nel modale di una schermata del programma (`schedule`, `schedule_day`): "Non mostrare queste categorie" (voci della legenda del programma, etichetta e pallino del colore) e "Non mostrare queste sale" (sale dell'evento). Le caselle compaiono solo per i tipi del programma (si mostrano e nascondono al cambio di tipo) e solo se l'evento ha categorie o sale. Esempio: nello stesso flusso una schermata "Camere" che esclude le sale e una "Sale" che esclude le camere.
- Dati: nelle opzioni JSON della schermata (`options.excluded_categories`: id delle voci di legenda; `options.excluded_stages`: nomi canonici `EventScheduleStage.name`); chiavi presenti solo se non vuote. Nessuna colonna: la migrazione `d8f3b1c5e2a7` toglie le colonne del flusso aggiunte da `c7e2a9f4d1b6` (mai andate in produzione, nessuna migrazione dati).
- Getter `InfopointScreen.excluded_categories` / `excluded_stages`: un valore che non è una lista dà lista vuota; si tengono solo interi (anche stringhe di cifre) e stringhe non vuote. Opzioni che non sono un oggetto JSON valgono `{}`.
- Salvataggio: solo id di voci di legenda e nomi di sala dell'evento, nell'ordine dell'evento, senza doppioni; il resto viene scartato. Gli altri tipi di schermata non hanno esclusioni. Poi `invalidate_display_cache(event_id)`.
- Categoria di una voce: come nel programma pubblico, la prima voce di legenda dell'evento con lo stesso colore (`entry.color`, senza distinzione maiuscole/minuscole). Una voce senza categoria corrispondente non è mai esclusa dal filtro categorie. Con due voci di legenda dello stesso colore vale la prima.
- Contenuto della TV (calcolo lato server, `_visible_entry_ids` in `infopoint_service.py`): il programma resta uno solo (`schedule`); ogni schermata del programma ha nel suo payload `entry_ids`, gli id delle voci visibili in quella schermata nell'ordine del programma, oppure `null` se non esclude nulla. Il runtime (`Sched.entries(sc)`) filtra `schedule` con `entry_ids` per "adesso e a seguire", "Prossimamente nelle sale" e programma della giornata.
- Voci nel contenuto: se il flusso ha schermate del programma attive e tutte hanno esclusioni, `schedule` contiene solo le voci visibili in almeno una di esse (l'unione); le voci escluse da tutte non arrivano alla TV. Se una schermata del programma non esclude nulla, o il flusso non ha schermate del programma attive, restano tutte le voci.
- "Sta iniziando": il runtime la calcola da tutto `schedule` (voci non annullate), quindi compare una voce visibile in almeno una schermata del programma attiva del flusso; senza schermate del programma tutte le voci sono candidate.
- `version`: le opzioni (con le esclusioni) ed `entry_ids` sono nel payload delle schermate, quindi la versione cambia quando cambiano le esclusioni di una schermata.
- Gli avvisi urgenti (ritardo, annullamento, cambio sala, manuali) non sono filtrati: restano visibili su tutte le TV dell'evento (secondo i flussi destinatari dell'avviso).
- Anteprima admin di una schermata del programma: applica le esclusioni di quella schermata (anche se disattivata).

### Editor delle schermate statiche

TinyMCE del modale della schermata (`initRich` in `static/js/admin/infopoint.js`), toolbar su due righe (a capo sugli schermi stretti):
- formati blocco: Paragrafo, Titolo grande (`h2`), Titolo (`h3`), Sottotitolo (`h4`);
- dimensione del testo solo in unità relative (`font_size_formats`): Piccolo 0,8em, Normale 1em, Grande 1,3em, Molto grande 1,7em, Enorme 2,4em. Mai px: la TV scala il testo con lo schermo e con la scala della TV, e le misure em scalano insieme;
- colore del testo ed evidenziazione con la tavolozza della TV (bianco, grigio, ambra `#f5b301`, verde, rosso, azzurro), niente colori personalizzati;
- allineamento sinistra/centro/destra/giustificato, elenchi, rientri, link, immagini, video, tabelle (larghezze in %, `table_sizing_mode: 'relative'`), linea orizzontale, caratteri speciali, emoji, codice, schermo intero;
- etichette di formati, dimensioni, colori e misure delle immagini tradotte (`_()`); il resto dell'interfaccia di TinyMCE resta in inglese (nel vendor non c'è il pacchetto della lingua italiana);
- stile del contenuto (`content_css`: `css/inter-font.css` + `css/infopoint-editor.css`): sfondo scuro della TV, testo chiaro, Inter per il testo e Cabinet Grotesk per i titoli, link ambra, stesse regole di immagini e tabelle. L'impaginazione esatta si vede nell'anteprima dal vivo.

Immagini dentro il testo:
- pulsante **Carica immagine** nella toolbar, subito dopo il pulsante immagine: apre il selettore di file del sistema e inserisce l'immagine al cursore con la misura predefinita (Metà larghezza);
- nel dialogo Immagine il campo sorgente ha il pulsante sfoglia (`file_picker_callback`, stesso caricamento) e la scheda **Upload** (`image_uploadtab`);
- un caricamento non riuscito (file non immagine, troppo grande) compare come notifica di errore di TinyMCE, mai in silenzio;
- incolla (Ctrl+V), trascina o pulsante immagine: TinyMCE le carica subito (`automatic_uploads`, `paste_data_images`) con `POST /admin/events/<id>/infopoint/media/image` (`infopoint.manage`, CSRF con l'header `X-CSRFToken`, campo `file`), che usa `save_infopoint_image` e risponde `{location: "/static/uploads/events/<id>/infopoint/img_<uuid>.<ext>"}`; file non immagine: 400 con `error`;
- nel testo resta solo l'indirizzo `/static/uploads/...`: le `data:` URI non vengono mai salvate (il sanitizer toglie `src` con schemi diversi da http/https/percorso); prima del salvataggio il modulo attende i caricamenti in corso;
- misura dalle classi dell'immagine (dialogo "Class"): Metà larghezza (`ip-img-m`, predefinita), Un quarto (`ip-img-s`), Tutta la larghezza (`ip-img-l`). Nessuna misura in px (`image_dimensions: false`, ridimensionamento col mouse solo sulle tabelle): sulla TV un'immagine occupa la stessa frazione della colonna a 1080p e a 4K, altezza massima 60 % dell'area delle schermate. Immagini a blocco come nell'editor; centrate o affiancate con gli allineamenti dell'immagine;
- le immagini dentro il testo finiscono nella cache offline della TV (service worker) come quella della schermata;
- non vengono cancellate dal disco quando si toglie l'immagine dal testo o si elimina la schermata (possono essere condivise tra lingue e schermate).

Sanitizzazione (`sanitize_infopoint_html` in `app/utils/content.py`, al salvataggio e nel contenuto della TV): stessa allowlist di `sanitize_content_with_embeds` (`color`, `background-color`, `font-size`, `text-align`, `width`/`height`, `border` restano), più due regole solo per l'infopoint: via ogni dichiarazione con `url(`/`expression(` e `font-size` solo in `em` o `%` (px, pt e rem da testo incollato non scalerebbero). `position`, `background-image`, script e attributi `on*` sono già esclusi dall'allowlist.

Resa sulla TV (`infopoint.css`, `.ip-rich`): colori, evidenziazioni e allineamenti inline vincono sulle regole del foglio di stile (nessun `!important` su colori o allineamenti); le misure in % e il blocco delle immagini valgono solo nel testo della schermata statica (`.ip-static-text .ip-rich img`, a blocco come nell'editor): le immagini nelle descrizioni del programma ("Sta iniziando") restano nella loro misura, contenute nella colonna; `h2` 1,5em, `h3` 1,25em, `h4` 1,1em; tabelle a larghezza della colonna con layout fisso (il testo va a capo, mai overflow); `hr` sottile. Se il testo non sta, si riduce (`U.fit` sul testo della statica, fino al 55 %) e resta la sfumatura in fondo; mai scroll.

### Evento in evidenza

Tipo `spotlight` (EN "Featured event"). Opzioni nel modale (solo per questo tipo), salvate in `options` e lette normalizzate da `InfopointScreen.spotlight` (valori mancanti o non validi = predefiniti):
- `mode`: `entry` (una voce scelta, `entry_id`; tendina con le voci dell'evento per data e ora, con giorno, ora e sala) oppure `group` (voci filtrate). Predefinito `entry`.
- Per `group`: `categories` (id delle voci di legenda) e `stages` (nomi canonici delle sale) sono filtri di inclusione (mostra solo queste; vuoti = tutte; chiavi presenti solo se non vuote), al contrario delle esclusioni dei tipi del programma. Categoria di una voce: come nelle esclusioni (prima voce di legenda con lo stesso colore). `when`: `now` (in corso), `next` (di prossimo inizio: le voci non ancora iniziate che iniziano prima della fine del giorno corrente nel fuso `tz` o, se è più tardi, entro 12 ore: alle 23:00 fino alle 11:00 del giorno dopo; oltre nulla, e senza voci la schermata si salta), `both` (in corso, poi le prossime con lo stesso limite; predefinito). Il limite lo calcola la TV (`Spot.horizon` in `runtime.js`); nei giorni del cambio d'ora la fine del giorno può spostarsi di un'ora. `max_items` da 1 a 6 (predefinito 3).
- `image_side`: lato della locandina, `left` (predefinito) o `right`; si salva sempre. Nel modale è lo stesso selettore "Immagine: Sinistra | Destra" della statica (con la statica il predefinito resta `right`); per una schermata nuova il predefinito segue il tipo finché non lo si sceglie a mano.
- Validazione: `entry` senza una voce di questo evento (voce di un altro evento, id non valido, nessuna scelta) dà l'errore "Scegli una voce del programma di questo evento." e nulla si salva; categorie e sale di altri eventi o inesistenti si scartano (ordine dell'evento, senza doppioni); `when` non valido = `both`, `max_items` non valido = 3 (oltre 6 = 6). Gli altri tipi salvano le loro opzioni, mai quelle della spotlight. L'anteprima dal vivo usa la stessa normalizzazione senza errori (voce non valida: nessuna voce).
- Contenuto della TV (`_spotlight_entries` in `infopoint_service.py`): nel payload della schermata `entry_ids` (candidate, in ordine di programma, mai annullate: per `entry` la voce scelta se esiste e non è annullata, altrimenti `[]`; per `group` le voci che passano i filtri, di qualunque ora), `occurrences` (`{id: [id]}`) e `spotlight` (opzioni normalizzate). La scelta tra in corso e prossime la fa la TV con l'ora corrente (`Spot.items` in `runtime.js`), perché il contenuto resta in cache e la TV funziona anche senza rete.
- Più giorni: le occorrenze di una voce sono le voci dello stesso evento con lo stesso titolo IT (confronto senza maiuscole e spazi superflui), annullate escluse, in ordine cronologico; presenti solo se più di una. Una voce senza titolo IT (vuoto o solo spazi) non si raggruppa mai: mostra solo la sua programmazione.
- Voci nel contenuto: le voci delle spotlight attive e le loro occorrenze arrivano sempre alla TV, anche se le esclusioni delle schermate del programma le toglierebbero (unione). Quelle arrivate solo per una spotlight hanno `spotlight_only: true` e non sono candidate a "Sta iniziando"; le schermate del programma con esclusioni non le vedono (hanno `entry_ids`). Senza esclusioni (tutte le voci nel contenuto) nessuna voce ha `spotlight_only`. Avvisi invariati.
- Layout di una voce: da un lato la locandina della voce (`poster_url`), in un riquadro trasparente (nessuno sfondo, bordo o ombra, `object-fit: contain`) come l'immagine della statica; dall'altro il titolo della schermata se compilato (pillola), il titolo della voce (lingua del giro, ridotto se non sta, al più 3 righe) e la descrizione (HTML già ripulito, ridotta finché sta, poi sfumata). Senza locandina il testo occupa tutta la larghezza. In basso: una sola programmazione = riquadri "giorno abbreviato e data" + fascia `HH:MM – HH:MM` (fascia originale barrata se ritardata o rinviata, pillola "In ritardo di N min") e sala tradotta col pallino del colore; più programmazioni = una riga per occorrenza "Ven 23/04 · 16:10 – 17:00 · Sala A" (giorno e data nella lingua del giro, fuso `tz`), evidenziata quella mostrata, in chiaro quella in corso; al massimo 6 righe (finestra attorno a quella mostrata), poi "+N". Con `mode='group'` e `when` che include `now`: pillola "In corso" o "tra N min" (solo con ora affidabile).
- Più voci (`group`): una dopo l'altra dentro la durata della schermata, come le pagine del programma della giornata (durata ÷ voci, minimo 6 s per voce, al massimo 3 × `duration_s`); in modalità leggera cambio secco.
- Senza ora affidabile: `entry` mostra la voce con gli orari; `group` mostra le voci del giorno (primo giorno con voci a partire dalla data del dispositivo, come la regola "solo orari") senza "In corso"/"tra N min". Effetto voluto all'avvio a freddo (prima risposta del server non ancora arrivata): una spotlight `when=now` senza nulla in corso può comparire per un giro con le voci del giorno, non in corso; dalla risposta del server in poi vale la regola normale e si salta. Saltarla senza ora affidabile la farebbe sparire per sempre su un Raspberry senza RTC e senza rete.
- Nessuna voce da mostrare (`group` senza voci in corso o prossime, voce di `entry` annullata o eliminata): dal vivo la TV salta la schermata nel giro (`Rotation.showIndex`), come se non ci fosse; se tutte le schermate del giro sono vuote compare l'orologio. In anteprima admin il messaggio "Nessuna voce da mostrare adesso".
- Nessuna migrazione: `kind` è `String(20)` e le opzioni sono JSON. Una TV con un runtime più vecchio salta il tipo che non conosce.

### Immagine a sinistra o a destra

Schermata statica con immagine: nel modale "Immagine: Sinistra | Destra" (solo per il tipo statica). Opzione `image_side` nelle opzioni JSON della schermata: `left` si salva, `right` (predefinito, il layout di sempre) non si salva; qualunque altro valore vale `right`. Sulla TV e nell'anteprima dal vivo le due colonne si specchiano (`.ip-static.is-img-left`); senza testo l'immagine resta a tutta larghezza. L'opzione è nel contenuto, quindi cambiarla cambia `version` e le TV si aggiornano.

### Pulsanti di salvataggio

Salva dei modali schermata, flusso e TV e Invia avviso della pagina avvisi (`data-ip-submit-guard`, `static/js/admin/infopoint-forms.js`): al primo clic il pulsante si disattiva con una rotellina per almeno 2 s, così un doppio clic non crea due righe. Se il modulo parte resta disattivato fino al cambio pagina; se l'invio non parte (campi obbligatori vuoti, conferma annullata) torna attivo dopo i 2 s. Il salvataggio della schermata, che prima attende i caricamenti delle immagini di TinyMCE, segna `data-ip-deferred` e resta disattivato per tutta l'attesa.

### Anteprima dal vivo

Nel modale di ogni schermata (tutti i tipi), accanto all'editor da `lg` in su (modale largo fino a 1680 px, anteprima ferma in alto mentre si scorre) e sotto di esso sugli schermi stretti:
- riquadro 16:9 con la schermata come la mostra una TV Full HD: iframe 1920×1080 ridotto in scala (`Preview.fit`), calibrazione predefinita (`PREVIEW_CALIBRATION`);
- si aggiorna dopo 600 ms dall'ultima modifica (campi del modale, TinyMCE, tipo, opzioni, esclusioni, immagine) con i dati non salvati: `POST /admin/events/<id>/infopoint/preview-draft` (`infopoint.manage`, CSRF) costruisce una schermata in memoria (`InfopointScreen` mai aggiunta alla sessione del DB, nessun file scritto) e risponde con il guscio della TV in `data-mode="preview"`; l'iframe lo mostra con `srcdoc` (stessa origine; `frame-src` della CSP non ammette `'self'`). Richieste superate annullate, risposta in `Cache-Control: no-store`; nessuna riga nel registro staff (`_AUDIT_SKIP` in `admin/__init__.py`, come l'anteprima del servizio badge), mentre l'upload delle immagini resta registrato;
- lingua IT/EN commutabile; si allinea anche alla scheda della lingua dei testi;
- immagine della statica: quella salvata (se non spuntato "Rimuovi"); un'immagine scelta e non ancora salvata passa come URL `blob:` della stessa origine (`draft_image_url`, validato sul server, accettato dal runtime solo in anteprima);
- "Apri a schermo intero": la stessa anteprima in una nuova scheda (modulo temporaneo in POST con `target="_blank"`, senza file);
- in anteprima le schermate entrano senza transizione (effetto `none`);
- l'anteprima della schermata salvata (icona occhio nell'elenco, `admin.event_infopoint_preview`) resta.

## Transizioni

Spec: `docs/superpowers/specs/2026-10-21-infopoint-live-transizioni-design.md`. Un solo motore per TV (schermate e foto Live) e carosello hero della home.

### Motore (`static/js/transitions.js`)

- Web Animations API, nessuna dipendenza, unica globale `window.WoTransitions` (guardia contro il doppio caricamento: un secondo `<script>` lascia l'oggetto invariato).
- `run(oldEl, newEl, opts) -> Promise`: `oldEl` può essere `null` (primo ingresso); `newEl` già nel DOM, sovrapposto (`position:absolute; inset:0`) in un contenitore con `overflow:hidden`. A fine corsa il nuovo non ha stili inline né animazioni residue; il vecchio resta nel DOM nascosto (`visibility:hidden`, `pointer-events:none`, `aria-hidden`) finché il chiamante non lo rimuove o lo riusa (`reset(el)` o un `run` che lo usa come nuovo ripristina i valori inline originali). Run ravvicinati: la Promise interrotta si risolve comunque e non tocca gli elementi presi da una transizione più recente. Senza WAAPI lo scambio è istantaneo.
- `resolve(opts, env) -> {effect, direction, duration, easing, easing_css}`: `random` risolto a ogni chiamata; `env.light` (modalità leggera) e `env.reduced` (`prefersReducedMotion()`) hanno la precedenza su `opts`.
- `frames(effect, direction, isIn)`: fotogrammi grezzi (anteprime, rilevamento degli effetti direzionali nel selettore).

### Registro (stesse liste in JS e in Python, `app/models/infopoint.py`; un test le confronta)

| Campo | Valori |
|---|---|
| Effetto | `fade` (Dissolvenza), `slide` (Scorrimento: la nuova entra sopra la vecchia ferma), `push` (Spinta: la vecchia esce, la nuova entra), `zoom`, `kenburns` (zoom lento + dissolvenza), `flip` (ribaltamento 3D), `cube` (cubo 3D), `wipe` (tendina), `blur` (sfocatura), `none` (taglio netto), più `random` |
| Direzione | `left`, `right`, `up`, `down`, più `random`; usata solo da slide, push, flip, cube, wipe |
| Durata | 200–3000 ms (`TRANSITION_DURATION_MIN/MAX`), valori fuori intervallo limitati |
| Andamento | `smooth` `cubic-bezier(.22,.61,.36,1)` (Morbido), `linear` (Costante), `inout` `cubic-bezier(.65,0,.35,1)` (Accelera e rallenta), `bounce` `cubic-bezier(.34,1.56,.64,1)` (Rimbalzo leggero), `accel` `cubic-bezier(.55,.06,.68,.19)` (Accelera, parte piano: l'andamento del vecchio scorrimento del carosello hero); `random` non ammesso |

- `normalize_transition(raw, allow_inherit)`: valori non validi → predefinito campo per campo (`TRANSITION_DEFAULT` = `fade`/`left`/800/`smooth`); con `allow_inherit=True` `None`, `{}`, un dict senza chiavi note o `inherit` vero danno `{'inherit': True}`. Non restituisce mai `None`.
- Effetti leggeri (`LIGHT_EFFECTS`): `fade`, `slide`, `push`, `wipe`, `none`. In modalità leggera della TV `random` pesca solo tra questi; un effetto pesante scelto esplicitamente diventa `fade`.
- `prefers-reduced-motion` (carosello hero): ogni effetto tranne `none` diventa `fade` con durata ≤300 ms.
- Ken Burns: dissolvenza + zoom lento `scale(1)→scale(1.12)` per tutta la permanenza (`hold_ms`); lo zoom resta finché l'elemento non esce. Sulle schermate di testo i bordi (circa 6 % per lato) restano tagliati.
- Aggiungere un effetto: fotogrammi nel registro di `transitions.js`, nome in `TRANSITION_EFFECTS` (ed eventualmente `LIGHT_EFFECTS`) e in `EFFECTS`/`LIGHT` del JS nello stesso ordine, etichetta `_()` in `transition_registry()` (`admin/infopoint.py`).

### Transizioni delle TV

- Flusso: "Transizione tra le schermate" nel modale del flusso (`InfopointFlow.transition`, vuota = `fade` 800 ms `smooth`). Un modulo senza i campi lascia la transizione salvata.
- Schermata: "Transizione d'ingresso" nel modale, "Come il flusso" (predefinito: la chiave `transition` non si salva nelle opzioni) o "Personalizzata" (`options['transition']`).
- Contenuto della TV: ogni schermata ha `transition` già risolta (la sua o quella del flusso); fa parte di `version`, quindi un cambio raggiunge le TV entro due aggiornamenti (il service worker serve `content` stale-while-revalidate).
- Runtime (`Rotation.enter` in `runtime.js`): `WoTransitions.run(old, new, {…, light: U.light(), hold_ms: durata della schermata})`; la vecchia esce dal DOM a Promise risolta o rifiutata. La scheda "Sta iniziando" usa la transizione del flusso. Avvisi urgenti e saluti mantengono le loro animazioni.
- Selettore riutilizzabile: macro `admin/_transition_picker.html` (`transition_picker(registry, id, prefix, …)`), `static/js/admin/transition-picker.js` (`window.WoTrPicker`), `static/css/admin/transition-picker.css` (caricato nel `<head>` con il nuovo `{% block extra_head %}` di `base_admin.html`). Direzione mostrata solo per gli effetti che la usano (ricavati da `WoTransitions.frames`), durata in secondi nel formato della lingua, avvisi sulla modalità leggera, anteprima dal vivo A↔B ferma quando il riquadro non è visibile (IntersectionObserver).

### Carosello hero della home

Stesso motore e stesso selettore (`admin/hero_carousel/edit.html`, prefisso `transition`, senza gli avvisi della modalità leggera).
- `HeroCarousel`: `transition_effect`, `transition_duration_ms`, nuove `transition_direction` (String(10), default `left`) e `transition_easing` (String(10), default `accel`); proprietà `transition`. Effetti del registro + `random`, direzioni + `random`, durata 200-3000 ms.
- Predefiniti di un carosello nuovo (`HERO_TRANSITION_DEFAULT`): `push`/`left`/1100 ms/`accel`, il vecchio "slide".
- Migrazione `e7a2c9f4b1d6` (`migrate_legacy_values`, comportamento conservato):
  - `slide` (e ogni valore sconosciuto o NULL) → `push` + `left` + `accel`: il vecchio scorrimento muoveva entrambe le slide con un ease-in, cioè una spinta che accelera;
  - `fade` → `fade` + `left` + `smooth` (il vecchio usava l'`ease` CSS, `smooth` è l'andamento più vicino);
  - durate oltre 3000 ms (il vecchio modulo arrivava a 5000) → 3000; sotto 200 o NULL → 200;
  - downgrade: `push` → `slide`, ogni altro effetto diverso da `slide`/`fade` → `fade`, poi le due colonne si tolgono.
- Runtime (`partials/_hero_carousel.html`): pila di slide riusate (nascoste non cliccabili né focalizzabili); autoplay con la direzione configurata; frecce, pallini e swipe usano sempre la direzione del gesto (avanti `left`, indietro `right`). Con `slide` e `push` la slide vicina segue il dito, gli altri effetti partono a fine gesto oltre la soglia `max(40px, 15%)`. `prefers-reduced-motion`: dissolvenza breve, nessun inseguimento del dito. Pausa con il mouse sopra e con il focus da tastiera (`:focus-visible`, non un tocco); con le frecce da tastiera il focus passa al primo link della nuova slide (o alla `<section>`, `tabindex="-1"`).

## Foto Live

Foto mandate dal bot Telegram (staff e pubblico) che vanno sulle TV dell'evento nella schermata `live`. Servizio `app/services/live_photo_service.py`, flussi del bot in `app/services/live_photo_bot.py`.

### Impostazioni per evento

Tab Infopoint dell'evento, card **Foto Live** (`#ip-live`, `infopoint.manage`): quattro interruttori (`InfopointLiveSettings`, riga creata al primo salvataggio; senza riga valgono i predefiniti), registro `infopoint.live.settings`.

| Interruttore | Predefinito |
|---|---|
| Invio dello staff attivo (`staff_enabled`) | sì |
| Modera le foto dello staff (`staff_moderated`) | no |
| Invio del pubblico attivo (`public_enabled`) | no |
| Modera le foto del pubblico (`public_moderated`) | sì |

La card mostra anche il pulsante alla galleria con il numero di foto in attesa (solo con `infopoint.moderate`).

### Chi può inviare (`can_send`, controllato a ogni foto)

Controlli in ordine; il primo che fallisce dà il motivo mostrato dal bot (`reason_message`, testi `_()`):
- tutti: utente bloccato (`live_photo_blocked`) o account disattivato → "L'invio di foto è disattivato per il tuo account." (mai il motivo del blocco);
- staff (`source='staff'`): permesso `infopoint.photo` (o `admin.all`), invio staff attivo per l'evento. Nessuna finestra temporale e nessun obbligo di accettazione; l'evento lo sceglie `current_event_for` (in corso, oppure fino a 10 eventi attivi non ancora finiti da scegliere);
- pubblico (`source='public'`): invio pubblico attivo; `event.start_date <= adesso <= event.end_date`; check-in fatto (ordine `paid`, `order_kind='standard'`, con biglietto, `checked_in_at` valorizzato, per quell'evento); profilo con `show_in_public_list` vero (altrimenti "Con il profilo pubblico privato non puoi mandare foto."; un utente senza profilo passa); regolamento accettato per l'evento.

Nome mostrato (`display_name`, salvato al momento dell'invio): pubblico = `public_name` se compilato, altrimenti `username`; staff = `public_name` solo se il profilo pubblico è approvato e visibile, altrimenti `username`. Mai il nome reale.

### Invio dal bot

- Voci del menu (seminate da `init-setup.py:seed_infopoint_live_menu()`): **Staff › 📸 foto_infopoint** (`permission='infopoint.photo'`) e **📸 manda_foto** nella radice per il pubblico (`visibility_condition='can_send_live_photo'`: visibile solo a chi in quel momento può inviare per un evento). Dettagli e callback `lp:` in `README-TELEGRAM.md`.
- La voce apre la modalità foto (cache `tg_photo_mode_<chat_id>`, 30 minuti rinnovati a ogni foto): ogni foto, o immagine inviata come file per la qualità originale, va all'evento scelto. Un comando qualsiasi o "Esci dalla modalità foto" la chiude.
- Regolamento: il pubblico, prima della prima foto dell'evento, deve toccare "✅ Ho letto e accetto" sotto l'avviso con il link assoluto alla pagina regolamenti nella lingua dell'utente (`shop.public_rules`/`public_rules_en` + `BASE_URL`); l'accettazione si registra (`InfopointLiveAcceptance`: utente, evento, data e ora; una per utente ed evento). Lo staff vede l'avviso senza blocco.
- Didascalia: quella della foto su Telegram (max 1024 caratteri). In un album la didascalia, che Telegram mette su un solo elemento, vale per tutte le foto dell'album, anche se l'elemento con la didascalia arriva per ultimo (riempimento a posteriori, messaggi dei moderatori aggiornati).
- Descrizione chiesta dal bot (v1.140.1): se la foto arriva senza didascalia, il webhook manda subito "Vuoi aggiungere una descrizione?" con il tasto "➖ Nessuna descrizione" (`lp:nocap`), senza aspettare il salvataggio; la foto si salva e si pubblica come prima. Il testo scritto dopo (slot unico `tg_expect_<chat_id>` in Redis, tipo `photo_caption`) diventa la didascalia se arriva entro il tempo impostato per l'evento: campo "Tempo per la descrizione (secondi)" nel riquadro Foto Live (`caption_window_s`, predefinito 60, da 10 a 600). Il tempo parte dall'arrivo della foto nel webhook, o dell'ultimo elemento di un album (`tg_lp_sent_<chat_id>`); un testo in ritardo viene rifiutato con "⏱ Troppo tardi" e la foto resta senza descrizione. Le foto già salvate ricevono la descrizione subito; per quelle ancora in coda resta in cache (`tg_lp_late_caption_<chat_id>_<message_id>`, per un album la chiave della didascalia dell'album) e il job la applica dopo il salvataggio, prima di avvisare i moderatori. Un'altra foto (non dello stesso album) chiude l'attesa della precedente. In un album la domanda arriva una volta sola e la descrizione va su tutte le foto ancora senza. La descrizione si aggiunge solo a una foto in attesa o pubblicata senza moderazione: se un moderatore l'ha già approvata, il bot risponde che è tardi, così nessun testo va in onda senza controllo. Con la foto in attesa i messaggi dei moderatori si aggiornano con la descrizione. Un comando, il tasto o l'uscita dalla modalità foto annullano l'attesa.
- Elaborazione in coda RQ: il webhook non scarica né ricodifica nulla. Controlla modalità e idoneità (chi non può inviare riceve subito il motivo), non conferma nulla e accoda `live_photo_bot.process_live_photo_job` sulla coda `high` (download, ricodifica, salvataggio, esito al mittente). Le anteprime ai moderatori (`notify_moderators_job`) e ogni riscrittura dei loro messaggi (`edit_mod_messages_job`, da `close_mod_messages`) vanno sulla coda `low`. La didascalia dell'album resta in cache dal webhook: i job possono girare in qualsiasi ordine (riempimento a posteriori dall'elemento con la didascalia, rilettura della cache dopo il salvataggio degli altri, anteprime riallineate se la didascalia arriva mentre partono).
- Esito di ogni foto (dal job, solo a salvataggio avvenuto): "✅ Foto ricevuta e pubblicata sugli infopoint." (invio diretto) o "⏳ Foto ricevuta: andrà in onda dopo il controllo dello staff." (moderata); un rifiuto riporta il motivo.
- Errori di sistema (v1.128.1): job non accodato (Redis non raggiungibile), download da Telegram fallito, eccezione o timeout nel salvataggio, utente o evento spariti → il mittente riceve "❌ Non è stato possibile salvare la foto, riprova. Lo staff è stato avvisato del problema." e lo staff un `send_staff_alert` (Telegram + email) "INFOPOINT LIVE: FOTO NON SALVATA", al massimo uno ogni 5 minuti per tipo di errore (`ALERT_THROTTLE`, chiave cache `lp_alert_<tipo>`). Nessun worker in ascolto sulla coda `high` (`rq.Worker.count`, saltato con `RQ_ASYNC=False`) → la foto resta in coda, il mittente riceve "⏳ Foto in coda: il salvataggio è momentaneamente in ritardo…" (una volta per album) e lo staff la segnalazione; alla ripartenza del worker la foto viene salvata e confermata. I rifiuti dovuti alla foto o all'utente (formato, dimensione, idoneità) non producono segnalazioni. Lo staff riceve sotto la conferma "🗑 Elimina questa foto" (con conferma) e ha "🖼 Le mie ultime foto" (ultime 10 con stato ed eliminazione). Il pubblico non può cancellare le proprie foto: sono la prova dell'invio, le cancella solo un moderatore.

### File e cartelle

- File scelto: il `document` se la foto è inviata come file, altrimenti la `PhotoSize` più grande; scaricato con `getFile` (limite 20 MB di Telegram, 60 s in tutto; il token del bot non compare mai in errori e log).
- Formati: JPEG/MPO, PNG, WebP, GIF non animate, riconosciuti da Pillow; HEIC e altri formati → "Formato non supportato"; oltre 50 megapixel (`LIVE_MAX_PIXELS`) rifiutata prima della decodifica.
- Originale (byte così come arrivano da Telegram): `storage_path('private_storage', 'infopoint_live', <event_id>, 'staff'|'public')/<uuid>.<ext>`, mai raggiungibile dal web; si scarica dalla galleria solo con `infopoint.moderate`.
- Copia pubblica ricodificata (EXIF e metadati tolti, `exif_transpose`, lato lungo 3840 px, + `.webp`): percorso `static/uploads/events/<event_id>/infopoint/live/staff|public/<uuid>.jpg|png`. Il file è in `static/` **solo mentre la foto è pubblicata**; in attesa o rifiutata sta in `storage_path('private_storage', 'infopoint_live_staging', <stesso percorso>)` (`sync_public_copy` lo sposta a ogni cambio di stato), quindi una foto non pubblicata non ha mai un URL.
- Nomi generati (uuid), cartelle separate per staff e pubblico. Nessuna scadenza automatica: le foto restano finché qualcuno non le cancella.

### Moderazione

Stati: `pending` (mai sulle TV), `published`, `rejected` (mai in onda, resta come prova). Senza moderazione la foto è `published` subito con `moderated_via='auto'`.
- Dal bot: con la moderazione attiva ogni utente con `infopoint.moderate` (o `admin.all`), Telegram collegato e account attivo riceve l'anteprima ricodificata con evento, origine, nome mostrato, username, didascalia (max 400 caratteri), data e ora, e i tasti "✅ Pubblica" / "❌ Rifiuta". Il primo che decide vince (`with_for_update`): i messaggi di tutti i moderatori si riscrivono (job sulla coda `low`) con l'esito ("✅ Pubblicata da X il … (Telegram)") nella lingua di ciascuno e senza tasti; un secondo tocco riceve "Foto già moderata da X". Il mittente riceve "✅ La tua foto è stata pubblicata sugli infopoint." o "❌ La tua foto non è stata pubblicata sugli infopoint.". Mappa dei messaggi in `infopoint_live_mod_messages` (cancellata a cascata con la foto).
- Dal sito: pagina **Foto Live** (`/admin/events/<id>/infopoint/live`, `infopoint.moderate`): galleria dalla più recente, filtri stato (in attesa, pubblicate, rifiutate, con i conteggi) e origine, 24 per pagina; per ogni foto anteprima (miniatura 640 px, `?full=1` la copia intera, `Cache-Control: private, no-store`), stato, origine, didascalia, nome mostrato e username (link all'utente solo con `user.manage`/`user.data.view`), chip "Utente bloccato", data, esito con chi/quando/tramite; pulsanti Pubblica/Rifiuta (in attesa), Originale, Elimina. Dopo una decisione dal sito i messaggi dei moderatori su Telegram si aggiornano e il mittente viene avvisato come dal bot. Una foto di un altro evento dà 404.
- Storico per foto: `status`, `moderated_by_id`, `moderated_at`, `moderated_via` (`auto`, `web`, `telegram`; `gdpr` solo sulle righe nascoste prima della colonna `gdpr_hidden_at`); registro `infopoint.live.moderate`. L'anonimizzazione GDPR non li tocca.
- Una foto pubblicata non si può più rifiutare: si può solo cancellare.

### Cancellazione

`delete_photo(photo, actor, via)`: moderatori qualunque foto (dal sito o dal bot), lo staff le proprie foto `source='staff'` dal bot. Si cancellano copia pubblica (o in staging), webp, originale e riga; il registro attività `infopoint.live.delete` conserva tutti i campi della prova (utente, origine, didascalia, data, chat e messaggio Telegram, `media_group_id`, nome mostrato, stato, moderazione) più `via` e `deleted_by_id`. Sito e bot passano da `live_photo_bot.delete_with_notices`: qualunque sia lo stato (anche una foto già pubblicata o rifiutata), i messaggi dei moderatori si riscrivono con "🗑 Eliminata da X il … (sito|Telegram)" e perdono i tasti. Le TV la tolgono entro due aggiornamenti (`invalidate_display_cache` cambia la versione; il service worker serve `content` stale-while-revalidate, quindi il contenuto nuovo arriva all'aggiornamento dopo quello che rileva il cambio).

Cancellazione dell'evento (`admin.event_delete`, possibile solo senza ordini, carrelli e badge, quindi in pratica solo con foto dello staff): prima del commit una voce `infopoint.live.delete` per ogni foto con tutta la prova e `via='event_delete'` (`log_event_photos_deletion`); le righe spariscono in cascata con l'evento; dopo il commit si cancellano `private_storage/infopoint_live/<id>/` e `private_storage/infopoint_live_staging/uploads/events/<id>/` (`remove_event_files`, oltre a `static/uploads/events/<id>/` già tolta dalla route) e i messaggi dei moderatori diventano "Eliminata da X".

### Prova dell'invio

Ogni riga `InfopointLivePhoto` conserva: `user_id`, `source`, `caption`, `created_at`, `telegram_chat_id`, `telegram_message_id`, `telegram_media_group_id`, `display_name` al momento dell'invio, `status`, `moderated_by_id`, `moderated_at`, `moderated_via`, `file_public`, `file_original`, `gdpr_hidden_at`. Servono a risalire a chi ha mandato materiale non consentito (§29).

### Blocco dell'utente

Card **Invio foto Live** nella tab Azioni della pagina utente (visibile solo con `infopoint.moderate`): blocco con motivo facoltativo, oppure il blocco attuale (motivo, data, da chi) con "Sblocca invio foto". Rotta `POST /admin/users/<id>/live-photo-block` (`action=block|unblock`, `infopoint.moderate`), registro `infopoint.live.block`/`infopoint.live.unblock`. Il blocco vale per tutti gli eventi; il bot risponde solo che l'invio è disattivato, senza motivo. La galleria mostra il chip "Utente bloccato".

### GDPR

- `gdpr_anonymize_user`, nella stessa transazione: tutte le foto dell'utente (in attesa, pubblicate e anche già rifiutate) ricevono `gdpr_hidden_at`; `status` e `moderated_by_id`/`moderated_at`/`moderated_via` restano quelli originali come prova di chi ha deciso e quando. Dopo il commit (`gdpr_after_commit`) le copie lasciano `static/`, le TV si aggiornano e i messaggi di moderazione su Telegram diventano "🔒 Foto rimossa (richiesta privacy)" senza tasti né dati personali (nome, username, didascalia); la mappa dei messaggi si cancella. Resta l'immagine nella chat del moderatore (l'API non ha un modo semplice per toglierla dopo 48 ore). Righe e originali restano come prova (§34): `display_name`, didascalia e chat restano sulle righe.
- Le righe con `gdpr_hidden_at` (`is_gdpr_hidden`, filtro SQL `not_gdpr_hidden()`) sono escluse dalle TV, dalla galleria admin (filtri e conteggi compresi), dalle rotte anteprima/originale/moderazione/cancellazione (404), dalla moderazione da Telegram (un tasto rimasto risponde "Foto rimossa (richiesta privacy)" e rende neutro il messaggio) e da "Le mie ultime foto". Le righe nascoste prima della colonna (`moderated_via='gdpr'`) hanno ricevuto il marcatore dalla migrazione `d8b3f6a2c9e5`.
- L'archivio ZIP GDPR contiene `live_photos.json` (tutti i campi della prova) e gli originali in `live_photos/<id>_<nome>`. I file Live non sono tra le cartelle che l'anonimizzazione cancella.

### Schermata Live sulla TV

Tipo `live` ("Foto Live", icona fotocamera). Opzioni nel modale (`normalize_live_options`, valori non validi = predefiniti):

| Opzione | Valori |
|---|---|
| `photo_transition` | transizione tra le foto (selettore con prefisso `lp`, senza "come il flusso"); predefinita `fade` 800 ms `smooth` |
| `hold_s` | permanenza di ogni foto, 2–30 s, predefinita 6 |
| `max_photos` | foto per giro, le più recenti, 1–50, predefinite 20 |
| `show_caption`, `show_sender` | didascalia e nome di chi l'ha mandata, predefiniti sì |

- Contenuto (`_live_photos` in `infopoint_service.py`): solo foto in onda (`is_on_air`: `published` e senza `gdpr_hidden_at`), solo se la copia pubblica è su disco, dalla più recente, al massimo `max_photos`; `{id, url, url_webp, caption, sender, created_at}`, con `caption`/`sender` `null` se l'opzione è spenta. Le foto sono in `version`: pubblicare, rifiutare o cancellare cambia la versione.
- Giro: la prima foto entra con la transizione della schermata, le altre con `photo_transition` dopo `hold_s` secondi dalla fine della transizione precedente; ogni foto è caricata e decodificata prima (timeout 6 s), una che non si carica si salta; se nessuna si carica la schermata passa (con una foto già in onda si riprova al ciclo successivo).
- Ripresa (§21, solo in memoria della pagina): a ogni ingresso prima le foto mai mostrate (dalla più recente), poi le altre dalla meno recente in onda; le foto nuove arrivate mentre la schermata è in onda aspettano l'ingresso successivo. Un ricarico della pagina riparte dalla più recente.
- Una foto tolta dal server esce dalla coda; se è quella in onda entra subito la successiva, senza foto la rotazione avanza. Senza foto la schermata si salta (tutte vuote: orologio); in anteprima admin "Ancora nessuna foto Live pubblicata".
- Layout: foto intera (`object-fit:contain`) su uno sfondo sfocato della stessa foto; in basso didascalia (2 righe al massimo) e nome con l'icona della fotocamera (ellissi), sempre come testo (`textContent`). Modalità leggera: sfondo nero senza sfocatura, effetti solo leggeri. Nessuno scroll né overflow da 1280×720 a 3840×2160.
- Service worker: le foto usate entrano nella cache media; una foto cancellata o rifiutata sparisce dalle TV entro due aggiornamenti (`content` è servito stale-while-revalidate: il primo aggiornamento dopo il cambio di versione riceve ancora la copia in cache e scarica quella nuova, il secondo la usa) ed esce dalla cache media allora. Offline una foto cancellata nel frattempo può restare in onda finché la TV non torna in rete.

### Limiti noti

- La coda `low` è condivisa con broadcast ed export: un broadcast lungo può ritardare le anteprime ai moderatori e la riscrittura dei loro messaggi (il salvataggio della foto è sulla `high`, servita anche da `worker_high`).
- Lo spostamento della copia pubblica dopo il commit (pubblicazione, rifiuto, GDPR) non viene riprovato se fallisce: nessun cron la riconcilia. Una pubblicata senza copia non va sulle TV (filtrata), una rifiutata può restare in `static/` finché non la si sposta a mano; l'errore è nel log.
- La trasparenza di PNG e GIF si perde nella ricodifica.
- Una foto pubblicata non si può ritirare dalle TV conservandola: si può solo cancellare.
- Le miniature della galleria admin si generano in memoria a ogni richiesta, senza cache su disco.
- Il motivo del blocco è facoltativo; dalla galleria non c'è una scorciatoia alla card del blocco.
- Dopo il GDPR `display_name`, didascalia e chat restano sulle righe delle foto e nei dettagli dei registri `infopoint.live.delete`/`infopoint.live.block`.
- Lo staff non ha finestra temporale in `can_send`: il limite agli eventi in corso o non ancora finiti lo applica solo `current_event_for`.
- Un album produce un esito per ogni foto. Un worker che muore a metà job (es. OOM) non esegue il ramo di errore: la foto non viene salvata e né il mittente né lo staff vengono avvisati.
- Tempo effettivo tra due foto = `hold_s` + durata della transizione; con schermate brevi l'ultima foto del giro può restare meno di `hold_s`.
- Sfondo sfocato fino a 3840 px: costoso su un Pi 4 in modalità normale; la modalità leggera lo toglie.

## Pagina della TV

`https://<host>/infopoint/<token>/`

**Lo slash finale è obbligatorio**: lo scope del service worker dipende da esso (senza slash la route risponde 308 verso la forma corretta). Nessun cookie, nessuna sessione utente, nessun login: il token nel percorso identifica la TV e si revoca con "Rigenera indirizzo" nella pagina admin. Dalla v1.129.0 contenuto, stato e scansione richiedono anche un dispositivo abbinato (header `X-Infopoint-Device`): vedi "Abbinamento delle TV".

Endpoint (tutti sotto `/infopoint/<token>/`): `state` (stato, polling), `content` (contenuto completo), `scan` (POST, saluto badge, `@csrf.exempt`), `calibrate` (pagina di prova), `sw.js` (service worker), `pair/start` (POST, nuova richiesta di abbinamento, `@csrf.exempt`), `pair/status` (codice corrente o token del dispositivo). L'anteprima di una schermata per lo staff è `/admin/events/<id>/infopoint/preview/<screen_id>`.

### Polling e limiti

- Stato ogni 5 s (`INFOPOINT_POLL_SECONDS`); il contenuto completo si scarica solo se cambia `version`. Il contenuto per TV sta in cache 10 s (`INFOPOINT_CONTENT_CACHE_S`); i salvataggi admin e gli agganci del programma la invalidano (`invalidate_display_cache`).
- Limite 60 richieste/minuto per token (non per IP: più TV dietro lo stesso NAT); `scan` 30/minuto per token. Il client non invia lo stesso codice più di una volta ogni 30 s.
- Ultimo contatto della TV aggiornato al più ogni 30 s; nella pagina admin: "meno di 30 s", "meno di 5 min", "oltre 5 min".

### Funzionamento senza rete

- Il giro non si ferma mai: nessuna pagina d'errore, pagina bianca o spinner infinito; solo un segno "Offline" discreto in un angolo. Un errore nel disegno di una schermata fa passare alla successiva; un errore nell'elaborazione dello stato non ferma il polling (errori in console del browser).
- Avvio con il server che risponde con un errore (es. 502/503 del proxy mentre gunicorn riparte durante un deploy, o un 500): il service worker serve il guscio in cache, o se manca una pagina nera che riprova ogni 20 s. Passano solo il 200 (anche "Schermo non configurato", segnale di revoca) e i redirect.
- Service worker: flusso, schermate, programma, immagini, musica e suoni dei saluti in cache, anche i file della libreria comune (`/static/uploads/infopoint/library/`); i media dell'evento e della libreria non più usati si tolgono dalla cache solo dopo che il contenuto è caricato. Avvio a freddo offline servito dalla cache.
- Un avviso con `expires_at` passato non viene mai mostrato. Gli avvisi già mostrati sono ricordati per id e revisione in `sessionStorage`: sopravvivono a un ricarico della stessa scheda, non al riavvio del browser (dopo il quale un avviso con meno di 120 s può ricomparire).
- Senza rete le scansioni si ignorano: il server non può convalidare il codice, quindi nessun saluto e nessun suono.
- Ora non affidabile: finché in questa sessione di pagina non arriva una risposta del server, orologio e orari relativi ("adesso", "tra N min", giorni della settimana) restano nascosti, il programma mostra solo gli orari. Senza modulo RTC, dopo un avvio offline succede finché il server non risponde.

## Abbinamento delle TV

Dalla v1.129.0 l'indirizzo segreto della TV non basta: contenuto, stato e scansione arrivano solo a un browser abbinato dallo staff. Spec: `docs/superpowers/specs/2026-10-21-infopoint-abbinamento-tv-design.md`. Servizio: `app/services/infopoint_pairing_service.py`; tabelle `infopoint_devices` e `infopoint_pairing_requests` (vedi `README-DATABASE.md`).

### Flusso

1. La TV apre `/infopoint/<token>/` senza token del dispositivo: mostra la schermata del codice ("Infopoint · <nome TV>", istruzioni, codice a 6 cifre in due gruppi da 3, barra e "Nuovo codice tra N s").
2. Il runtime chiama `POST pair/start` → `{"pairing_id", "poll_secret", "expires_in": 900}` e salva il segreto di polling in `localStorage` (`ip_pairing_<id TV>`); poi interroga `GET pair/status` ogni 3 s con l'header `X-Infopoint-Pairing`.
3. Lo staff, nella tab Infopoint dell'evento, inserisce il codice nel campo "Abbina dispositivo" della riga della TV (`POST /admin/events/<id>/infopoint/displays/<display_id>/pair`).
4. Al polling successivo `pair/status` risponde `{"device_token"}`: la TV salva il token in `localStorage` (`ip_device_<id TV>`), cancella `ip_pairing_<id TV>` e parte nella stessa pagina, senza ricaricare.
5. Da qui ogni chiamata a `content`, `state` e `scan` porta l'header `X-Infopoint-Device`.

### Codice

- 6 cifre (`000000`–`999999`), ricavato da `code_secret` della richiesta con HMAC-SHA256 del numero della finestra (orologio UTC del server).
- Durata della finestra: AppSetting `INFOPOINT_PAIRING_CODE_SECONDS` (Impostazioni › Sistema › Infopoint TV), predefinita 60 s, limitata a 15-300 s; vuota o non valida → 60. Una modifica vale dalla richiesta successiva: il codice a schermo cambia al prossimo aggiornamento della TV (ogni 3 s). `pair/status` restituisce `window_s` e la TV ne ricava la barra.
- Accettati il codice della finestra corrente e quello della precedente: un codice letto sul cambio di finestra vale ancora per un'altra finestra intera. Due finestre fa: rifiutato.
- Codice di più richieste aperte della stessa TV uguale nella stessa finestra: "Codice ambiguo, attendi il prossimo" (`PairingError('ambiguous')`), nessun abbinamento.
- Codice sbagliato o scaduto: "Codice non valido o scaduto".
- Il codice non finisce mai nei log.

### Richieste di abbinamento

- Una richiesta scade dopo 15 minuti (`pair/status` → 410 `pairing_expired`, la TV ne apre una nuova dopo 1 s).
- Al più 20 richieste aperte (non scadute, non approvate) per TV: oltre si scartano le più vecchie.
- Dopo l'approvazione il token resta ritirabile per 2 minuti con lo stesso segreto di polling: una TV ricaricata tra l'approvazione e il salvataggio del token lo recupera senza un nuovo codice. Passati i 2 minuti, o dopo una revoca, la consegna si chiude (410). Il token in chiaro resta nel DB (`delivery_token`) solo finché serve: lo azzera la prima chiamata autenticata del dispositivo (`content`/`state`/`scan`); se il token non viene mai usato, a consegna scaduta lo azzera la prima chiamata a `pair/start`, `pair/status` o un'approvazione, senza aspettare il cron (che resta come ultima pulizia). Le risposte di `pair/start` e `pair/status` hanno `Cache-Control: no-store`.
- Il cron (Task 13, `purge_pairing`) azzera le consegne scadute e cancella le richieste scadute; il registro resta sul dispositivo.

### Header e token

| Header | Contenuto | Nel DB |
|---|---|---|
| `X-Infopoint-Pairing` | segreto di polling della richiesta (`pair/status`) | solo SHA-256 (`poll_secret_hash`) |
| `X-Infopoint-Device` | token del dispositivo, `secrets.token_urlsafe(32)` (`content`, `state`, `scan`) | solo SHA-256 (`token_hash`) |

Valori oltre 128 caratteri sono trattati come mancanti. Nessun cookie, nessuna sessione sulle rotte `/infopoint/`.

### Risposte e comportamento della TV

| Risposta | Quando | La TV |
|---|---|---|
| 401 `{"error": "pairing_required"}` | header mancante, token sconosciuto, revocato o di un'altra TV | cancella il token, toglie dalla cache del service worker il contenuto di questa TV, ricarica e mostra il codice |
| 404 `{"error": "not_found"}` | TV inesistente (token dell'URL sbagliato o TV eliminata) | come prima del v1.129.0; sulla schermata del codice dopo 3 risposte 404 ricarica |
| 410 `pairing_expired` | (`pair/status`) segreto mancante, ignoto, scaduto, di un'altra TV, consegna chiusa | apre una nuova richiesta dopo 1 s |
| timeout, 5xx, 429, rete assente | qualsiasi | abbinata: continua dalla cache, mai al codice; sul codice: "In attesa di rete…" e stessa operazione dopo 10 s, senza aprire una nuova richiesta |

Solo il 401 con corpo `pairing_required` riporta la TV al codice: una TV abbinata durante l'evento con il server in errore o senza rete continua a girare. Un 401 con un altro corpo non tocca la cache. Il service worker non mette mai in cache `pair/*`; `content` resta stale-while-revalidate e la copia in cache si cancella solo su un 401 `pairing_required`. La cache dei media, comune alle TV dello stesso profilo, non si svuota.

### Revoca, più dispositivi, rigenerazione

- Più dispositivi attivi per TV (es. TV di riserva o browser di prova): ognuno si abbina con un proprio codice; nessuna revoca automatica.
- Riga della TV nell'admin: avviso "Nessun dispositivo abbinato: la TV mostra il codice" se non ci sono dispositivi attivi; "Richieste in attesa" (ora, IP, browser breve); "Dispositivi abbinati" con etichetta modificabile (max 120 caratteri, predefinita "Dispositivo N"), chi e quando ha abbinato, ultimo contatto, ultimo IP e "Revoca" con conferma.
- Revoca (`POST .../devices/<device_id>/revoke`): il dispositivo resta nel DB con `revoked_at`; la TV torna al codice entro un polling di `state` (5 s) e il suo contenuto in cache viene cancellato.
- "Rigenera indirizzo" revoca tutti i dispositivi della TV (`revoke_all`, `revoked_devices` nel registro): la TV va riaperta col nuovo indirizzo e riabbinata.
- Eliminare la TV elimina dispositivi e richieste (`ON DELETE CASCADE`).
- L'abbinamento vale per la TV di un evento: le TV di un nuovo evento hanno indirizzi nuovi e vanno abbinate di nuovo.
- Permesso `infopoint.manage`, CSRF su tutti i form. Registro (`log_system_action`): `infopoint.device_pair`, `infopoint.device_pair_failed` (con `reason` `not_found`/`ambiguous`), `infopoint.device_pair_limited`, `infopoint.device_revoke`, `infopoint.device_label`.

### Calibrazione

`/infopoint/<token>/calibrate` non richiede abbinamento: griglia e righello si vedono anche su una TV non abbinata. La riga "Abbinamento: Sì / No" legge solo il token in `localStorage`, senza chiamate a `pair/*`, `state` o `scan`.

### Limiti di frequenza

| Rotta | Limite |
|---|---|
| `POST pair/start` | 60/minuto per IP (più TV dietro lo stesso NAT della location chiedono il codice insieme dopo il deploy) e 30/minuto per token della TV |
| `GET pair/status` | 40/minuto per token della TV |
| `POST .../displays/<id>/pair` (admin) | 10/minuto per utente, contati tutti i tentativi; oltre: flash "Troppi tentativi di abbinamento…", nessuna pagina 429 |

Contatori su Redis (`RATELIMIT_STORAGE_URI`), condivisi tra i worker gunicorn.

### Limiti noti

- Chi conosce l'indirizzo della TV può esaurire i limiti per token (`pair/start`, `pair/status`, `state`) e, aprendo richieste in serie, scalzare quella della TV vera dal tetto di 20: la TV non riesce ad abbinarsi (o, già abbinata, riceve 429 e resta sulla cache). Rimedio: "Rigenera indirizzo".
- Due approvazioni concorrenti sulla stessa TV possono produrre due etichette "Dispositivo N" uguali (solo estetico).
- Il tetto di 20 richieste in `start_pairing` non è atomico: con richieste simultanee può essere superato di 1-2 righe, e in rari casi la pulizia cancella una richiesta appena approvata (la TV riceve 410 e mostra un codice nuovo).
- L'etichetta predefinita "Dispositivo N" è salvata in italiano come dato e non si traduce.
- "Rigenera indirizzo": token e revoche sono salvati prima del registro; se il registro fallisse resterebbero senza riga di log. Lo stesso per l'abbinamento riuscito.
- Due dispositivi che si abbinano insieme alla stessa TV fanno fino a 40 chiamate/minuto a `pair/status`, al limite: qualche 429 diventa "In attesa di rete…" e un nuovo tentativo dopo 10 s.
- Il contatore dei secondi arriva a 0 e resta fermo fino al polling successivo (al massimo 3 s); il codice mostrato vale ancora (finestra precedente accettata).
- Le scritture in `localStorage` che falliscono non danno errore; se `removeItem` fallisse mentre `getItem` funziona, un 401 farebbe ricaricare la TV a ogni polling.
- Il comportamento del runtime e del service worker è verificato con Playwright fuori dal repo: nessun test di regressione del JavaScript nella suite.
- Revocare un dispositivo già revocato (pagina vecchia, doppio invio) scrive un'altra riga `infopoint.device_revoke` e mostra il messaggio di successo; l'etichetta di un dispositivo revocato resta modificabile via POST.
- Ogni richiesta oltre il limite admin scrive una riga `infopoint.device_pair_limited`, senza deduplica; il limite si applica prima del controllo del permesso (uno staff senza `infopoint.manage` dopo 10 tentativi vede "Troppi tentativi").
- Il campo del codice accetta lato client anche sei spazi (il server li rifiuta).
- Test: il contatore del limiter admin non si azzera tra i test (funziona perché gli id utente non si riusano); non c'è un test che verifichi l'assenza del codice nel registro o l'escape di un'etichetta con `<script>`.

## Avvisi

Due tempi per ogni avviso: `duration_s` (tempo a schermo dal momento in cui la TV lo mostra) ed `expires_at` (entro quando una TV può ancora iniziare a mostrarlo) = creazione + max(`duration_s`, 120 s). L'avviso urgente passa sempre prima dei saluti; la musica si abbassa mentre suona il suono.

### Manuali

Pagina Avvisi infopoint (`infopoint.alert`): tipo (tessere con la miniatura della grafica), titolo facoltativo IT/EN, testo (max 500 caratteri, lo stesso sulle TV in inglese), suono, destinatari (tutte le TV o i flussi scelti), durata a schermo 5-120 s. Elenco avvisi attivi con "Chiudi ora" (spariscono dalle TV in pochi secondi). Suono: tendina con i file di questo evento e della libreria comune (stesso elenco del flusso, vedi "Musiche e suoni") con ascolto, oppure un file nuovo (cartella dell'evento) che prende il posto della scelta. Un suono che non c'è più sul server (o troppo grande per le TV, oltre 40 MB) non blocca l'invio: l'avviso parte senza suono e l'operatore vede "Suono non trovato sul server (o troppo grande per le TV): avviso inviato senza suono." (nel registro staff `sound_dropped`). Prima di "Invia avviso" c'è l'anteprima grande dell'avviso composto, con i dati non ancora inviati, in italiano o in inglese. Nell'elenco degli avvisi attivi compaiono il tipo (pallino del colore ed etichetta) e il titolo personalizzato. I percorsi delle cartelle sul server li vede solo chi ha `infopoint.manage`. Audio: `.mp3 .ogg .m4a .wav`, controllo dei magic bytes, max 10 MB.

Suono predefinito: se nell'elenco c'è un file `annuncio.mp3` (nome senza distinzione di maiuscole, non oltre 40 MB) la tendina lo preseleziona, quello della cartella dell'evento prima di quello della libreria comune; altrimenti "Nessun suono". Lo staff può sempre sceglierne un altro o "Nessun suono". Basta caricarlo una volta nella libreria comune (percorso nel riquadro "Dove mettere i file sul server", vedi "Musiche e suoni") per averlo su tutti gli eventi.

### Tipi di avviso

Cinque tipi (`ALERT_KINDS` in `models/infopoint.py`), ognuno con la sua grafica sulla TV: stesso layout di sempre (icona, titolo, testo, ora, barra del tempo), colori di bordo, bagliore, fascia del titolo e icona per tipo.

| `kind` | Colore | Icona | Titolo predefinito (IT / EN) |
|---|---|---|---|
| `urgent` (predefinito) | rosso | triangolo | ATTENZIONE! / WARNING! |
| `announcement` | ambra `#f5b301`, testo scuro | megafono | ANNUNCIO / ANNOUNCEMENT |
| `communication` | azzurro | fumetto | COMUNICAZIONE / NOTICE |
| `reminder` | viola | campanella | PROMEMORIA / REMINDER |
| `info` | verde | "i" | INFO / INFO |

- Titolo: sul giro in inglese `title_en`, se vuoto il titolo del tipo in inglese (mai il titolo italiano scritto). Sul giro in italiano `title`, se vuoto il titolo del tipo in italiano. Massimo 40 caratteri ciascuno: oltre, errore e nessun invio; tipo sconosciuto, errore. Senza il campo `kind` (moduli vecchi) l'avviso è `urgent`.
- Colori: `ALERT_KIND_COLORS` (stessi valori in `static/css/infopoint.css`, `.ip-alert-card[data-kind=...]`, variabili `--ak-*`; un test li confronta; la pagina admin li legge dalla costante). Il titolo è su una fascia del colore del tipo con il testo nel colore di contrasto (`ink`): bianco sul rosso, scuro su ambra, azzurro, viola e verde, sempre almeno AA; il testo del messaggio è chiaro sul pannello scuro.
- Icone: SVG in `ALERT_ICONS` (`runtime.js`) e nel macro `kind_icon` di `admin/infopoint_alerts.html` (stesse forme).
- Titolo e testo si riducono se non ci stanno (titolo su una riga, poi ellissi); in modalità leggera niente animazioni né bagliore.
- Stato della TV: ogni avviso ha in più `kind`, `title`, `title_en` e `titles` (`{it, en}`: il titolo da mostrare già risolto dal server con la regola qui sopra; la TV lo usa così com'è, `title`/`title_en` restano per i runtime vecchi). Una TV con il runtime vecchio ignora le chiavi e mostra la grafica rossa; il contenuto ha in più `strings.<lang>.alert_titles` (resta `alert_title` per i runtime vecchi).
- Le righe già presenti prima della migrazione `f2c8a4e6b1d3` sono `urgent`.

### Automatici dal programma

Agganciati sia all'editor del programma nell'admin (`blueprints/admin/events.py`, variazioni dalla pagina dell'evento) sia al bot (`services/schedule_bot.py`), entrambi con `safe_after_schedule_change` dopo il commit; partono da soli, senza conferma. Durata a schermo 20 s (`INFOPOINT_AUTO_ALERT_DURATION_S`).

La finestra vale per tutte le variazioni: l'avviso parte solo se la voce, com'era prima della variazione, è in corso o inizia entro la finestra. Per il rinvio è quindi richiesto che la voce iniziasse entro la finestra (non conta il nuovo orario).

| Variazione | Avviso |
|---|---|
| `delay` (ritardo) | «titolo» è stato ritardato di N minuti: nuovo inizio HH:MM in sala. |
| `cancel` (annullamento) | «titolo» delle HH:MM è stato annullato. |
| `move` (cambio sala) | «titolo» delle HH:MM si sposta in sala. |
| `reschedule` (rinvio) | «titolo» è stato rinviato a giorno HH:MM. |

- Finestra: voce in corso o che inizia entro 180 minuti (`INFOPOINT_AUTO_ALERT_WINDOW_MIN`); per una voce senza fine, "in corso" per 60 minuti dall'inizio.
- Fusione: più variazioni della stessa voce entro 30 s (`INFOPOINT_ALERT_MERGE_SECONDS`) aggiornano lo stesso avviso e ne incrementano la revisione (`InfopointAlert.revision`, `rev` nello stato): le TV che avevano già mostrato il testo precedente mostrano quello corretto; se il vecchio testo è a schermo viene sostituito subito.
- Tipo: ritardo, annullamento e rinvio sono `urgent`; il cambio sala è `communication` (anche quando una variazione fusa lo cambia). Il testo resta quello generato, il titolo quello del tipo.
- Interruttore per evento: tab Infopoint dell'evento, "Avvisi automatici dal programma" (`Event.infopoint_auto_alerts`). Spento: nessun avviso dalle modifiche al programma.

## Saluti

Con più di 3 in coda i saluti si raggruppano ("Benvenuti A, B e altri N!"). Uno interrotto da un avviso torna in onda dopo (senza ripetere il suono). Tema dalla scelta del flusso, sfondo animato (statico in modalità leggera).

Suono e durata per flusso, nel modale del flusso, due sezioni separate:

| | Saluto alla scansione del badge | Saluto al check-in |
|---|---|---|
| Suono | `scan_greeting_sound`: `beep` (predefinito), `none` o un file dell'elenco | `checkin_greeting_sound`: `none` (predefinito), `beep` o un file dell'elenco |
| Durata | `scan_greeting_seconds` 3-20 s, predefinito 5 | `checkin_greeting_seconds` 3-20 s, predefinito 5 |
| Quando suona | quando il saluto compare (non quando è solo in coda dietro un avviso) | quando il saluto compare |

- Valgono su tutte le TV del flusso; senza flusso: beep alla scansione, nessun suono al check-in, 5 s.
- Il saluto di gruppo da check-in usa la durata del check-in; un gruppo con almeno una scansione quella della scansione.
- Suono da file: un solo elemento `<audio>` riusato e rilasciato a fine suono (`GreetSound` in `runtime.js`), la musica si abbassa al 20 % mentre suona e poi torna. File non raggiungibile (offline e non in cache): beep alla scansione, nessun suono al check-in. Un file che non c'è più sul server (o oltre 40 MB) arriva alla TV già come suono predefinito del saluto (beep alla scansione, nessun suono al check-in), senza errori. Mai un suono del saluto mentre è a schermo un avviso: l'avviso ha la precedenza e ferma il suono del saluto.
- Validazione al salvataggio: `beep`, `none`, un riferimento di `list_audio` o il valore già salvato; durata intera 3-20. Altrimenti errore e nessun salvataggio.
- Tendine con il pulsante ▶ per ascoltare (anche il beep).

- Check-in: solo da `checkin_perform` (biglietto dell'evento dell'infopoint), dopo il commit; non assemblee, cassa o servizio badge. Compare su tutte le TV dell'evento.
- Scansione (QR con la webcam, in futuro NFC con lo stesso punto d'ingresso), solo sulla TV che ha scansionato. La webcam non registra né invia immagini: il QR si decodifica nel browser e si invia solo il testo. La TV reagisce (saluto e suono) solo ai codici validi:
  - badge: `id_member` (da solo o dentro un URL, come lo scanner della dashboard) di un utente esistente e non anonimizzato GDPR;
  - biglietto: URL di `admin.checkin_perform` (`.../checkin/<order_uid>`, `order_uid` confrontato esattamente com'è salvato, maiuscole comprese) di un ordine pagato di questo evento con un biglietto d'accesso (`has_event_ticket`). Solo identificazione: la scansione all'infopoint non fa mai un check-in e non scrive nulla sull'ordine; sulla TV niente stato né tipo di biglietto;
  - tutto il resto (tessera inesistente, biglietto non pagato, di un altro evento o sconosciuto, QR qualsiasi) risponde `{"ignore": true}`: nessun saluto, nessun suono. Conta comunque per il filtro dei 30 s, quindi non si rimanda a ogni fotogramma.
  - Risposta di `scan`: `{name, photo_url, duplicate}` per un codice valido (`name` nullo = "Benvenuto!" generico, la persona non ha dati mostrabili), `{duplicate: true}` per lo stesso codice entro 30 s, `{ignore: true}` per un codice non valido. Senza rete o con un errore del server: nulla.
- Beep: onda quadra 1100 Hz per 120 ms, volume moderato, generata con Web Audio (`Beep` in `runtime.js`, nessun file audio), un solo `AudioContext` per tutta la vita della pagina. Se è sospeso dall'autoplay si prova `resume()`: il beep suona solo se il contesto riparte entro 300 ms, altrimenti si scarta, così i beep non si accumulano per suonare tutti insieme al primo gesto. Sul kiosk serve `--autoplay-policy=no-user-gesture-required` (già nello script d'avvio). Non abbassa la musica.

Cosa mostra (regola §33, in ordine):

1. `show_in_public_list` falso: nessun nome né foto. Check-in: nessun saluto; scansione valida: "Benvenuto!" generico.
2. Profilo pubblico approvato con `public_name`: nickname pubblico e foto pubblica (`public_avatar`, se vuota `public_fursuit`).
3. Senza profilo pubblico (o non approvato): `field_1` del badge personale (non fursuit) dell'evento e **solo la foto caricata sul badge**; mai la foto del profilo, perché non ancora moderata.
4. Nemmeno quelli: nessun saluto (check-in) o generico (scansione valida).

Utenti anonimizzati GDPR: come "nessun dato". Mai nome reale, email o stato dei pagamenti.

### Conservazione

- Saluti del check-in (`InfopointAlert` con `origin='checkin'`: nickname o nome del badge e URL della foto): validi 120 s (`CHECKIN_GREETING_TTL_S`), cancellati appena scaduti, sia a ogni nuovo check-in (`purge_expired_greetings`) sia dal super cron (Task 13). Non hanno `user_id`, quindi la cancellazione GDPR non li trova e li copre solo la conservazione breve.
- Avvisi (manuali e automatici) chiusi o scaduti: cancellati dal super cron (Task 13, `purge_infopoint_alerts`) dopo 7 giorni (`INFOPOINT_ALERT_RETENTION_DAYS`), anche quelli con un suono: l'elenco dei suoni riutilizzabili si legge dal disco (`list_audio`), quindi nessun avviso resta solo per ricordare il suono e il testo degli avvisi manuali non si conserva oltre il periodo. I file audio restano sul disco.

## Musiche e suoni: dove metterli sul server

Due cartelle sorgente per musica dei flussi, suoni dei saluti e suoni degli avvisi:

| Cartella | Riferimento salvato | Uso |
|---|---|---|
| `static/uploads/events/<event_id>/infopoint/` | nome del file | file di questo evento (upload dalla pagina, nomi generati `audio_<uuid>.<ext>`) |
| `static/uploads/infopoint/library/` | `library/<nome>` | libreria comune a tutti gli eventi, per musiche e suoni riusati ogni anno |

Percorsi sul server (l'applicazione gira in Docker: `/app` nel container è la cartella `connet-suite`):

```bash
# produzione (wild1)
/var/www/wildout.eu/portale/connet-suite/app/static/uploads/infopoint/library/
/var/www/wildout.eu/portale/connet-suite/app/static/uploads/events/<event_id>/infopoint/
# sviluppo
/var/www/sviluppo.wildout.eu/portale/connet-suite/app/static/uploads/infopoint/library/
/var/www/sviluppo.wildout.eu/portale/connet-suite/app/static/uploads/events/<event_id>/infopoint/

# dopo aver copiato i file a mano (www-data deve leggerli; per gli upload dalla pagina anche scriverci)
chown -R www-data:www-data /var/www/wildout.eu/portale/connet-suite/app/static/uploads/infopoint
```

- Il modale del flusso e la pagina avvisi mostrano i percorsi reali delle due cartelle calcolati a runtime (`audio_folders`, `os.path.abspath(storage_path(...))`) con il pulsante copia, solo a chi ha `infopoint.manage`. La libreria si crea se manca.
  - Con l'impostazione `INFOPOINT_HOST_APP_ROOT` (Impostazioni › Sistema › Infopoint TV, testo, predefinita vuota) valorizzata con la cartella `app` del portale sull'host, la radice dei file dell'app nel container (`current_app.root_path`, o `STORAGE_ROOT` se impostata) diventa quel valore (`host_path`): i percorsi mostrati sono quelli da usare sul server. Valori: produzione `/var/www/wildout.eu/portale/connet-suite/app`, sviluppo `/var/www/sviluppo.wildout.eu/portale/connet-suite/app`.
  - Vuota: percorsi del container (`/app/app/static/...`) con la nota su Docker e su questa impostazione.
- Formati `.mp3 .ogg .m4a .wav`; dalla pagina al massimo 10 MB per file. I file copiati a mano oltre 40 MB (`AUDIO_TV_MAX_BYTES`) compaiono nell'elenco con la dimensione ma disattivati, con "troppo grande per le TV (max 40 MB)": non si possono scegliere come musica, suono di un saluto o suono di un avviso, per non riempire la cache delle TV. Anche il server li rifiuta (flusso: errore "Il file audio scelto è troppo grande per le TV"; avviso: inviato senza suono); un valore già salvato resta selezionato. Una musica già salvata in un flusso che supera il limite (salvata prima o ingrandita dopo) non va alle TV: il contenuto ha `music_url` vuoto (nessuna musica) e il log del server ha un avviso, una volta sola per file.
- Service worker: non salva media oltre 40 MB (`MAX_MEDIA_BYTES`, controllo su `Content-Length`, download chiuso subito): si riproducono dalla rete. Il runtime manda l'elenco con prima i suoni brevi (avvisi e saluti), poi le immagini, la musica per ultima, e il service worker li scarica uno dopo l'altro in quest'ordine, così un file lungo non fa aspettare i suoni. Se `cache.put` va oltre la quota del dispositivo il file non si riprova più (fino al riavvio del service worker), si scrive un `console.warn` e resta dalla rete.
- Elenco (`list_audio(event_id)`: `{ref, name, source: 'event'|'library', size_bytes, too_big, url}`), letto dal disco a ogni apertura della pagina: prima la cartella dell'evento poi la libreria, in ordine di nome. Entrano solo nomi semplici (lettere, cifre, spazi, `. _ - ( ) +`, niente file nascosti né sottocartelle), file regolari con estensione ammessa e magic bytes giusti; un symlink vale solo se punta a un file della stessa cartella. I file scartati si scrivono una volta nel log.
- Modale del flusso: "Scegli una musica già caricata" (Questo evento / Libreria comune, nome e dimensione, "Nessuna musica") con ascolto ▶, oppure un file nuovo con "Salva nella libreria comune" (predefinito no: cartella dell'evento; in libreria il nome originale ripulito, con un suffisso se esiste già). Scegliere un file della libreria non lo copia. Un riferimento non nell'elenco dà errore e il flusso non si salva; quello già salvato resta valido anche se il file è sparito (nella tendina con "file non trovato sul server").
- Cancellazione: un file della libreria non si cancella mai (né eliminando il flusso né cambiando musica). Un file della cartella dell'evento si cancella quando il flusso lo lascia solo se nessun altro flusso (musica o suoni dei saluti) né avviso dell'evento lo usa ancora (`delete_audio_if_unused`).
- Upload in libreria con la cartella non scrivibile (per esempio creata da root): messaggio d'errore, nessun file salvato.

## Calibrazione

Per TV, dalla pagina admin: righe del programma 3-12 (default 5), margine di sicurezza 0-8 % (default 2, per TV con overscan), scala del testo 0,8-1,4 (default 1), modalità leggera (senza sfondi animati, particelle e transizioni pesanti; webcam a 2 fps invece di 3), webcam per i badge. Pagina di prova con griglia e righello: `/infopoint/<token>/calibrate`. Tutto in unità vw/vh, `overflow: hidden`, cursore nascosto, nessun testo fuori schermo. Due TV con lo stesso flusso partono da posizioni diverse (`id TV % numero di schermate`). La modalità leggera si applica alla webcam già avviata solo dopo un ricarico della pagina.

### Provare la webcam da PC

1. Nella pagina admin attivare "Webcam per i badge" sulla TV.
2. Aprire `/infopoint/<token>/calibrate` (HTTPS: la webcam non funziona su http) e consentire la fotocamera quando il browser lo chiede. Solo con la webcam attiva la pagina di calibrazione mostra lo stato nella riga "Webcam": attiva, permesso negato, non trovata, occupata da un altro programma, non disponibile (serve HTTPS / browser senza supporto). Si ricontrolla quando si collega o scollega una videocamera. La TV dal vivo invece non mostra mai lo stato (kiosk).
3. Aprire l'indirizzo della TV e mostrare alla webcam il QR del badge abbastanza grande e a fuoco (la lettura è a 3 fotogrammi al secondo, 2 in modalità leggera): a ogni badge nuovo un beep e il saluto; lo stesso badge entro 30 s viene ignorato.

## Installazione sul Raspberry Pi

Hardware indicato: Raspberry Pi 4 (8 GB) o Pi 3, Mac mini in alternativa. Uscita FullHD sui Raspberry anche con TV 4K (la TV scala); 4K nativo solo sul Mac mini. Modalità leggera sul Pi 3. Consigliato un modulo RTC: il Raspberry non ha un orologio interno, e senza RTC dopo un avvio offline orologio e orari relativi restano nascosti finché il server non risponde.

1. Raspberry Pi OS (con desktop), utente automatico al login, schermo senza blanking: in `raspi-config` disattivare "Screen Blanking"; con X11 aggiungere in `~/.config/lxsession/LXDE-pi/autostart` `@xset s off`, `@xset -dpms`, `@xset s noblank`.
2. Installare Chromium e `unclutter` (cursore nascosto): `sudo apt install chromium-browser unclutter` (su versioni recenti il pacchetto si chiama `chromium`).
3. Avvio automatico (`~/.config/autostart/infopoint.desktop` o lo script d'avvio della sessione) con un ciclo che riapre il browser se si chiude:

```bash
#!/bin/bash
unclutter -idle 0 &
while true; do
  chromium-browser --kiosk --noerrdialogs --disable-infobars \
    --autoplay-policy=no-user-gesture-required \
    --check-for-update-interval=31536000 \
    "https://<host>/infopoint/<token>/"
  sleep 5
done
```

4. Permesso webcam: la richiesta non deve mai comparire a schermo. Concederlo in anticipo per l'origine del portale (una volta, aprendo l'URL con tastiera e mouse e premendo "Consenti"; Chromium lo ricorda nel profilo) oppure con la policy aziendale `VideoCaptureAllowedUrls` (`/etc/chromium/policies/managed/infopoint.json`: `{"VideoCaptureAllowedUrls": ["https://<host>"]}`). `--use-fake-ui-for-media-stream` accetta la richiesta senza chiedere, ma serve solo per i test: nel kiosk preferire il permesso pre-concesso.
5. Webcam USB e anteprima nascosta (opacità 0, dentro la finestra): **da verificare una volta sul Raspberry vero** con la webcam collegata (la decodifica con video a opacità 0 è provata solo su Chromium headless). Attivare "Webcam per i badge" sulla TV nella pagina admin.
6. Rete: l'URL deve restare con lo slash finale. Dopo un riavvio la TV riparte anche offline se l'URL è già stato aperto almeno una volta online con quel profilo di Chromium (cache del service worker).
7. Profilo di Chromium persistente: il token del dispositivo sta nel `localStorage` del profilo. Niente `--incognito`, niente modalità ospite, niente `--user-data-dir` temporanea: a ogni avvio la TV perderebbe l'abbinamento e mostrerebbe un nuovo codice (e la cache offline).
8. Abbinamento: aperto l'URL, la TV mostra il codice a 6 cifre; inserirlo nella tab Infopoint dell'evento, riga della TV, "Abbina dispositivo" (vedi "Abbinamento delle TV"). Da rifare solo dopo una revoca, "Rigenera indirizzo", un profilo nuovo o una TV di un altro evento.

### macOS (Mac mini)

Safari o Chrome a schermo intero all'avvio: Impostazioni di sistema, Utenti e gruppi, Elementi login, aggiungere uno script/app che apre l'URL (Chrome: `open -a "Google Chrome" --args --kiosk --autoplay-policy=no-user-gesture-required "https://<host>/infopoint/<token>/"`). Disattivare sospensione schermo e salvaschermo (Impostazioni, Batteria/Risparmio energia; Salvaschermo: mai), nascondere il cursore (si nasconde da solo dopo pochi secondi di inattività in kiosk), consentire la fotocamera per il sito. Profilo persistente (niente navigazione privata o `--incognito`) e abbinamento col codice come sul Raspberry. Il Mac mini ha un orologio proprio: nessun RTC necessario.

## Deploy

Dopo pull e build (procedura generale in `README.md`):

```bash
docker exec connet_web python upgrade-db.py                       # migrazioni e5a9c1d7b3f2, b4d6f8a2c1e9, c7e2a9f4d1b6, d8f3b1c5e2a7, e5a9c3f7b2d4, f2c8a4e6b1d3, a3d7e1f9c4b2, b4e8f2a6d1c3, c5f1a9d3e7b4, e7a2c9f4b1d6, d8b3f6a2c9e5 (e AppSetting INFOPOINT_HOST_APP_ROOT)
printf '3\n' | docker exec -i connet_web python init-setup.py   # permessi (infopoint.*, anche photo e moderate), ruolo ConOps, voci del bot Staff › foto infopoint e manda_foto (seed_infopoint_live_menu)
docker exec connet_web pybabel compile -d app/translations        # obbligatorio: nuove stringhe, .mo non versionati
docker restart connet_web connet_worker connet_worker_high
```

### v1.129.0: abbinamento delle TV

```bash
docker exec connet_web python upgrade-db.py                       # migrazione f157b3dc8c67 (infopoint_devices, infopoint_pairing_requests)
docker exec connet_web pybabel compile -d app/translations
docker restart connet_web connet_worker connet_worker_high
```

Nessun `init-setup.py` (permessi esistenti). Dopo il deploy **tutte le TV mostrano il codice** e vanno abbinate una per una prima dell'evento. Le TV già accese col runtime vecchio ricevono 401 e restano sul contenuto in cache (vecchio) finché la pagina non si ricarica: riavviarle o ricaricarle, poi abbinarle.

`seed_infopoint_live_menu()` è idempotente: rende esplicito sui figli il filtro della directory Staff (permesso o `is_staff`) e lo toglie dalla directory, poi aggiunge le due voci se mancano. Il carosello hero esistente viene migrato da `e7a2c9f4b1d6` senza cambiare comportamento.

## File coinvolti

- `app/models/infopoint.py`, `app/models/event.py` (`infopoint_auto_alerts`), migrazioni `e5a9c1d7b3f2`, `b4d6f8a2c1e9` (revisione degli avvisi), `c7e2a9f4d1b6` (esclusioni per flusso), `d8f3b1c5e2a7` (esclusioni spostate nella schermata), `e5a9c3f7b2d4` (suono e durata dei saluti) e `f2c8a4e6b1d3` (tipo e titolo degli avvisi).
- `app/services/infopoint_service.py`: contenuto e stato per TV, avvisi, saluti (anche QR del biglietto), musiche e suoni (`list_audio`, `audio_folders`, `delete_audio_if_unused`), cache, pulizia; `app/blueprints/admin/events.py` e `app/services/schedule_bot.py` (agganci avvisi), `app/blueprints/admin/orders.py` (aggancio check-in), `app/cron.py` (Task 13, pulizia).
- Abbinamento: `app/services/infopoint_pairing_service.py`, migrazione `f157b3dc8c67`; test `test/test_infopoint_pairing_service.py`, `test/test_infopoint_pairing_routes.py`, `test/test_infopoint_pairing_tv.py`, `test/test_infopoint_pairing_admin.py`, helper `test/infopoint_helpers.py`.
- `app/blueprints/infopoint.py` (pagine pubbliche della TV, `pair/start`, `pair/status`), `app/blueprints/admin/infopoint.py` (admin, avvisi, anteprima, anteprima dal vivo `preview-draft`, upload delle immagini nel testo `media/image`).
- `app/utils/content.py` (`sanitize_infopoint_html`).
- `app/templates/infopoint/`, `app/templates/admin/event_detail/infopoint.html`, `admin/infopoint_home.html`, `admin/infopoint_alerts.html`, `admin/_infopoint_audio.html` (tendine audio, ascolto, percorsi).
- `app/static/js/infopoint/runtime.js` e `sw.js`, `app/static/css/infopoint.css`, `app/static/js/admin/infopoint.js` (TinyMCE, anteprima dal vivo), `app/static/js/admin/infopoint-forms.js` (pulsanti anti-doppio clic, copia dei percorsi, ascolto), `app/static/js/admin/infopoint-alert-preview.js` (anteprima dell'avviso), `app/static/css/admin/event-editor.css` (modali), `app/static/css/infopoint-editor.css` (stile del contenuto di TinyMCE).
- File caricati (immagini delle schermate e del testo, suoni): `static/uploads/events/<event_id>/infopoint/`, nomi generati; libreria audio comune `static/uploads/infopoint/library/`.
- Test: `test/test_infopoint_editor.py` (editor, upload, anteprima dal vivo, sanitizzazione, stato webcam in calibrazione), `test/test_infopoint_audio.py` (elenco audio, libreria, percorsi, saluti, lato dell'immagine, pulsanti), `test/test_infopoint_ticket_scan.py` (QR del biglietto, codici non validi), `test/test_infopoint_alert_kinds.py` (tipi e titoli degli avvisi, suono predefinito, suoni mancanti o troppo grandi, musica oltre 40 MB, percorsi sull'host), `test/test_infopoint_spotlight.py` (Evento in evidenza: opzioni, validazione, voci servite alla TV, occorrenze).
- `init-setup.py` (permessi e ruolo ConOps, AppSetting `INFOPOINT_HOST_APP_ROOT`, `seed_infopoint_live_menu`), `app/blueprints/admin/settings.py` (sezione Sistema › Infopoint TV).
- Transizioni: `app/static/js/transitions.js`, `app/templates/admin/_transition_picker.html`, `app/static/js/admin/transition-picker.js`, `app/static/css/admin/transition-picker.css`; carosello hero `app/models/cms.py`, `app/blueprints/admin/hero_carousel.py`, `app/templates/admin/hero_carousel/edit.html`, `app/templates/partials/_hero_carousel.html`, migrazione `e7a2c9f4b1d6`.
- Foto Live: `app/services/live_photo_service.py`, `app/services/live_photo_bot.py`, `app/blueprints/telegram.py` (callback `lp:`), `app/bot/` (voci; regola delle directory in `tree.py`), `app/telegram_service.py` (`telegram_get_file`, `send_telegram_photo_file`, `edit_telegram_caption`, `edit_telegram_reply_markup`), `app/services_gdpr.py`, `app/blueprints/admin/infopoint.py` (impostazioni e galleria), `app/blueprints/admin/users.py` (blocco), `app/templates/admin/infopoint_live.html`, `admin/user_detail/actions.html`, `app/blueprints/admin/events.py` (cancellazione evento), migrazioni `b4e8f2a6d1c3`, `c5f1a9d3e7b4` e `d8b3f6a2c9e5`.
- Test: `test/test_transitions_normalize.py`, `test/test_infopoint_transitions.py`, `test/test_infopoint_live_models.py`, `test/test_live_photo_service.py`, `test/test_bot_live_photos.py`, `test/test_infopoint_live_admin.py`, `test/test_infopoint_live_screen.py`, `test/test_hero_migration_preserves_behaviour.py`.
