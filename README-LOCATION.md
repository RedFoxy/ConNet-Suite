# Pagina pubblica delle location

Dalla v1.103.0 (spec `docs/superpowers/specs/2026-10-13-pagina-location-design.md`) ogni location può avere una pagina pubblica di presentazione.

English version: [README-LOCATION_EN.md](README-LOCATION_EN.md).

## Modello

| Elemento | Note |
| --- | --- |
| `locations.page_active` | pagina attiva (default spenta, anche per le location esistenti) |
| `locations.slug` | `slugify(name)`, `-2`/`-3` per gli omonimi; ricalcolato a ogni salvataggio, quindi cambia con il nome sede (nessun redirect dai vecchi slug) |
| `location_translations` (`LocationTranslation`) | testo di presentazione per lingua (`location_id`, `lang`, `content`), HTML pulito con `sanitize_content_with_embeds` |
| `location_page_sections` (`LocationPageSection`) | ordine delle sezioni: `presentation` (una sola) e `content_row` (`ref_id` = `HomeContentRow`) |
| `home_content_rows.location_id` | NULL = riga della home; valorizzato = riga della pagina di quella location (con `scope='location'`, v1.104.0) |

Eliminando la location si eliminano a cascata testi, sezioni e righe.

Logica in `app/services/location_page_service.py`:
- `assign_location_slug`, `location_content` (ripiego sull'italiano), `set_location_content`;
- `ensure_presentation_section`, `ordered_sections`;
- `location_events`: eventi pubblicati e visibili; in corso e futuri per inizio crescente, poi passati dal più recente;
- `navbar_locations`: pagine attive in ordine alfabetico;
- `location_page_images`.

## Pannello (`/admin/locations/edit/<id>`)

- "Tassa di Soggiorno" è in cima alla colonna destra, sopra "Pool Plafond", e resta nel form principale (`form="locationForm"`).
- Scheda "Pagina pubblica" (solo location salvate):
  - casella "Pagina attiva" e link "Apri pagina";
  - sezioni ordinabili trascinandole (SortableJS, `POST /admin/locations/<id>/page/sections/reorder`, JSON `{order}`; le sezioni di altre location sono ignorate);
  - "Aggiungi riga di contenuto" (`POST /admin/locations/<id>/page/rows/new`), che apre l'editor delle righe della home;
  - TinyMCE con una scheda per lingua (`content_<lang>`), stessa configurazione di `admin/page_edit.html`.
- Immagini:
  - caricamento dall'editor (pulsante, trascinamento, Ctrl+V) con `images_upload_handler` verso `POST /admin/locations/<id>/page/upload-image`;
  - validazione con `is_valid_product_image` e salvataggio con `save_product_image` (lato lungo massimo 1920 px, EXIF rimosso, gemella `.webp`) in `static/uploads/location/<id>/` con nome casuale;
  - risposta `{location: url}`; un file non valido riceve 400;
  - sotto l'editor, le immagini già caricate si inseriscono con un clic.
- Righe di contenuto della location: stesso editor delle righe della home (`admin/home_content.py`).
  - Per una riga con `location_id` serve `location.manage`; per le righe della home resta `content.manage_home_sections` (`_check_row_permission`, altrimenti 403).
  - "Torna indietro" ed eliminazione riportano alla location (`_row_back_url`).
  - Le righe delle location non compaiono nell'elenco righe della home.

## Pagina pubblica

- Indirizzi: `/it/location/<slug>` (`shop.location_page`) e `/en/location/<slug>` (`shop.location_page_en`). Il parametro si chiama `location_slug`, così la coppia hreflang it/en è automatica (`_twin_endpoint_alternates`). `location` è riservato negli slug IT/EN.
- Pagina disattivata o slug inesistente: 404.
- Contenuto, nell'ordine:
  - H1 con il nome sede;
  - le sezioni nell'ordine scelto (testo nella lingua corrente; righe con `partials/_content_row.html`, lo stesso markup della home, con il filtro pubblico soci/biglietto);
  - in fondo "Eventi in questa location" (`events/_event_mini_card.html`).
- SEO: chiave `location_page:<id>` (categoria variabili `custom_page`), modificabile nella scheda "Pagine Location" dell'editor SEO. Sitemap: coppia it/en per ogni pagina attiva in `/sitemap_pages.xml`.

## Immagine principale (v1.114.0)

La prima immagine del testo della location (`first_content_image` in `location_page_service.py`, le `data:` URI si saltano) è l'immagine principale: `og:image` / `twitter:image` della pagina pubblica (resa assoluta con `BASE_URL`; senza immagini resta quella predefinita del sito) e copertina nell'elenco `/locations`.

## Pagina della location: striscia ed eventi (v1.114.2)

In cima, sotto il titolo, la stessa striscia del dettaglio evento (`events/_block_location.html` con `on_location_page`: nome senza link a se stessa) con dati e mappa Google (consenso "Esperienza", `partials/_map_consent_script.html`). "Eventi in questa location": card con locandina piccola (`cover_image`, icona se manca), `events/_event_mini_card.html`. La striscia non mostra più "None" quando mancano CAP, provincia o stato.

## Elenco delle location (v1.116.0)

`/it/locations`, `/en/locations` (`shop.locations_list`, template `locations/locations_list.html`, dati da `locations_overview(lang)`): solo location con pagina attiva, a blocchi come la pagina eventi, con copertina = prima immagine del testo (altrimenti icona), nome e città. Ordine: prima le location con un evento in corso o futuro, dal più vicino; poi quelle con soli eventi passati, dal più recente; in fondo quelle senza eventi (alfabetico); contano solo gli eventi pubblicati e visibili. Gli eventi non si mostrano qui ma nella pagina della singola location. Pagina bilingue in `FIXED_LOCALIZED_PAGES` (hreflang, cambio lingua) e in sitemap (priorità 0.6, escludibile da Admin › SEO con la chiave `locations_list`, che regola anche i meta).

Storia: dal 17/10/2026 c'erano due varianti di prova, `/locations` a righe con mappa e `/locations2` a blocchi; è rimasta quella a blocchi, servita su `/locations`; `/locations2` non esiste più.

## Menu, footer e testata evento

- `get_navbar_locations()` (context processor, memorizzato per richiesta) restituisce le location con pagina attiva in ordine alfabetico.
- Navbar: pulsante "Location" subito dopo "Eventi" (`wo-nav-locations`) verso l'elenco `/locations` (fino a v1.115.0 era un menu a tendina con le singole location); non c'è se nessuna location ha la pagina attiva.
- Footer: un link per location dopo "Eventi".
- Testata evento (`events/_event_header.html`): se la location ha la pagina attiva, il nome della struttura è un pulsante verso la pagina della location; altrimenti resta testo.

## Test

`test/test_location_page_model.py`, `_admin.py`, `_upload.py`, `_rows.py`, `_public.py`, `_menu.py`.
