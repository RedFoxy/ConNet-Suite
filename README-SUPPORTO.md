# Pagina Supporto

Pagina pubblica con video di aiuto (YouTube, Vimeo o altri link) gestiti dal pannello admin, con elenco separato per lingua. Introdotta nella v1.108.0.

## Indice

- [Modelli](#modelli)
- [Rotte](#rotte)
- [Visibilità](#visibilità)
- [Anteprime e limiti di sicurezza](#anteprime-e-limiti-di-sicurezza)
- [Pannello admin](#pannello-admin)
- [Permesso](#permesso)
- [Consenso cookie e modale](#consenso-cookie-e-modale)
- [Capitoli](#capitoli)
- [SEO e sitemap](#seo-e-sitemap)
- [Test](#test)
- [Migrazione e deploy](#migrazione-e-deploy)

## Modelli

Definiti in `app/models/cms.py`.

- `SupportPageSettings`: riga unica, `is_active` (default `True`). Se spenta la pagina non è raggiungibile in nessuna lingua.
- `SupportPageTranslation`: `lang` (unico) e `title` (H1 della pagina). Una riga per lingua di `Config.LANGUAGES`; default "Supporto" / "Support" (`DEFAULT_TITLES` nel servizio).
- `SupportVideo`: `lang`, `title` (H2 del box), `url` (validato con `safe_link_url`), `thumbnail` (percorso relativo, facoltativo), `thumbnail_auto` (anteprima recuperata dal link), `display_order`, `is_active`, `chapters` (testo dei capitoli incollato, facoltativo), `created_at`, `updated_at`.

Logica in `app/services/support_page_service.py`: `page_visible(lang)`, `page_title(lang)`, `visible_videos(lang)`, `video_embed(url)`, `parse_chapters(text)`, recupero e salvataggio delle anteprime.

## Rotte

Pubbliche (`app/blueprints/shop/pages.py`, vista `support_page`):

| Indirizzo | Lingua | Note |
|-----------|--------|------|
| `/it/supporto` | it | versione canonica italiana |
| `/en/support` | en | versione canonica inglese |
| `/supporto` | it (fissa) | servita direttamente, **senza redirect** |
| `/support` | en (fissa) | servita direttamente, **senza redirect** |

Per un utente loggato le quattro pagine sono rese nella lingua dell'URL ma la lingua di sessione resta quella del profilo (v1.109.2, vedi README.md, "Lingua dell'interfaccia: profilo vs URL").

Le versioni senza prefisso dichiarano come `canonical` quella con il prefisso. Il `canonical` punta al prefisso anche quando l'altra lingua non ha video (nessun `hreflang` verso una pagina 404).

Selettore lingua (`set_language`): da `/supporto` porta a `/en/support`, da `/support` a `/it/supporto` (le rotte senza prefisso sono mappate in `localized_alternates` sulla coppia con prefisso; l'`hreflang` resta saltato perché dichiarano sempre il `canonical`). Se la lingua scelta non ha video attivi porta alla home di quella lingua (`/it/` o `/en/`) invece che a un 404.

Admin (`app/blueprints/admin/support.py`): `/admin/support`, `/admin/support/settings` (POST), `/admin/support/videos/new/<lang>`, `/admin/support/videos/<id>` (modifica), `.../toggle`, `.../delete`, `.../thumbnail` (recupera di nuovo l'anteprima), `/admin/support/videos/reorder/<lang>`.

## Visibilità

La pagina risponde 200 solo se `SupportPageSettings.is_active` è vera **e** la lingua della richiesta ha almeno un video attivo; altrimenti 404. Il link "Supporto"/"Support" nella riga grigia sopra la barra (ultima voce, dopo "Regolamenti" e "Unisciti a noi"; da 992px), nel menu mobile e nel footer segue la stessa regola, valutata sulla lingua corrente (context processor con memo per richiesta: due query, impostazioni della pagina e primo video attivo della lingua). Il context processor è tollerante: se le tabelle non esistono ancora (`ProgrammingError`/`OperationalError`, web nuovo avviato prima della migrazione) fa `rollback`, nasconde il link e scrive un warning nel log, senza 500 sulle pagine pubbliche; la sola `/supporto` può dare errore finché la migrazione non è applicata. La visibilità del menu usa la lingua di `page_url`, non solo quella della richiesta.

Link "Serve aiuto?" (dal 16/10/2026, v1.110.5), stessa regola di visibilità: partial `_support_help_link.html` (stile di "Password dimenticata?") nella riga dell'username di login e registrazione e nell'intestazione della scheda associativa; nella pagina Camere il link `.wo-room-help-link` in cima al contenuto è visibile a ogni larghezza (prima solo su mobile).

## Anteprime e limiti di sicurezza

Ordine di scelta dell'anteprima:

1. immagine caricata a mano (clic, trascinamento, Ctrl+V): non viene mai sostituita automaticamente;
2. senza immagine, al salvataggio il portale la recupera dal link e la salva in locale sotto `static/uploads/support/` (formato originale ricodificato più variante `.webp` accanto; la pagina pubblica usa `<picture>` e serve il WebP ai browser che lo supportano):
   - YouTube (`watch?v=`, `youtu.be/`, `shorts/`, `embed/`): `i.ytimg.com/vi/<id>/maxresdefault.jpg` con ripiego su `hqdefault.jpg`;
   - Vimeo (`vimeo.com/<id>`, `player.vimeo.com/video/<id>`): `thumbnail_url` dell'oEmbed ufficiale (`https://vimeo.com/api/oembed.json?url=…`), accettato solo se servito da `vimeocdn.com`;
   - altri link: nessun recupero automatico e nessuna richiesta di rete (dalla v1.109.1 non si scaricano più pagine generiche né il loro `og:image`); l'anteprima si carica a mano e l'admin mostra l'avviso "Anteprima automatica disponibile solo per YouTube e Vimeo".

Cambiando link a un video con anteprima automatica, l'anteprima viene recuperata di nuovo; se il nuovo link non ne ha una, quella vecchia viene eliminata. "Rimuovi anteprima" elimina il file senza riscaricarlo.

Limiti del download (`support_page_service.py`):

- solo `https`, porta 443;
- solo host YouTube/Vimeo noti (`_thumb_host_allowed`: `i.ytimg.com`, `img.youtube.com`, `vimeo.com`, `*.vimeocdn.com`), con URL costruiti dal server;
- host che deve risolvere a indirizzi pubblici (`_host_is_public`: niente loopback, reti private, link-local);
- redirect non seguiti (valgono come "non trovato");
- timeout 5 s per operazione e scadenza totale di 10 s (`_FETCH_DEADLINE`);
- immagine fino a 5 MiB, solo contenuti immagine (oEmbed Vimeo: solo JSON);
- immagine fino a 25 megapixel (`_MAX_THUMB_PIXELS`) per non allocare centinaia di MB in decodifica.

Se il recupero fallisce il video viene comunque salvato, con avviso nell'admin e riquadro con icona play sulla pagina. Eliminando il video o sostituendo l'anteprima, il file precedente viene rimosso.

## Pannello admin

`/admin/support`, voce "Pagina Supporto" nel menu Home.

- In alto: titolo H1 per ogni lingua e interruttore "Pagina attiva".
- Una scheda per lingua (ancora `#lingua-<lc>`, nessun query param), con anteprima piccola, titolo, link, stato; riordino trascinando (SortableJS), attiva/disattiva, elimina con conferma.
- "Vedi la pagina (IT/EN)" dentro ogni scheda, con l'URL della lingua della scheda (`url_for` delle rotte localizzate `/it/supporto`, `/en/support`; non la lingua di sessione dello staff). Se la pagina non è visibile in quella lingua (`page_visible` falso) il pulsante è disattivato con la spiegazione "Nessun video attivo in questa lingua: la pagina pubblica non è visibile." (o "Spenta, …" con la pagina disattivata).
- Form del video: titolo, lingua (select con `Config.LANGUAGES`, validata), link, capitoli (facoltativi, con anteprima live dei capitoli riconosciuti), anteprima (upload con clic/trascinamento/Ctrl+V), "Recupera di nuovo l'anteprima" (solo link YouTube/Vimeo), "Rimuovi anteprima".
- Cambio lingua: il video va in fondo alla lista della nuova lingua (`display_order` = massimo + 1) e il ritorno porta a `#lingua-<nuova>`. Anche in creazione vale la lingua del form.
- Validazione fallita (creazione o modifica): il form ripresenta i valori inviati (titolo, link, lingua, capitoli) e il video salvato resta invariato; il file immagine scelto va riselezionato (limite del browser).
- Link vuoto o non sicuro (`javascript:` e simili): rifiutato con messaggio.

## Permesso

`content.manage_support`, in `init-setup.py:PERMISSIONS`, assegnato a `Direttivo` (più il bypass `admin.all`). Tutte le rotte admin della pagina lo richiedono.

## Consenso cookie e modale

Griglia `row-cols-1 row-cols-md-2 row-cols-lg-3`; ogni box ha `<h2>` e anteprima cliccabile con icona play.

- YouTube/Vimeo: modale con iframe (`youtube-nocookie.com`, `player.vimeo.com`, autoplay) dietro il consenso `WOConsent` categoria `experience`. Senza consenso: avviso, pulsante "Accetta e guarda" e link diretto ("Apri su YouTube" / "Apri su Vimeo").
- Altri link: nuova scheda (`target="_blank" rel="noopener"`).
- Chiudere la modale svuota l'iframe e ferma il video. Modale con `bootstrap.Modal.getOrCreateInstance`. Nessun cookie nuovo.

## Capitoli

Solo per i video YouTube e Vimeo (`video_embed` non `None`); per gli altri link il testo dei capitoli resta salvato ma non viene mostrato.

- Admin: textarea "Capitoli" nel form del video; si incollano le righe della descrizione YouTube (es. `00:00 Introduzione`). Testo salvato così com'è (`strip`, massimo 10000 caratteri, vuoto = `NULL`). Accanto, anteprima live dei capitoli riconosciuti (JS che replica il parser; la fonte di verità resta il server). Regole comuni a server e JS (v1.109.1): U+FEFF eliminato ovunque; righe divise come `str.splitlines()` (`\n`, `\r`, `\r\n`, `\v`, `\f`, `\x1c`-`\x1e`, `\x85`, U+2028, U+2029); trim come `str.strip()`; taglio a 200 code point (non unità UTF-16).
- Parser `parse_chapters(text)` → lista di `{seconds, label, time}`:
  - riga valida = tempo a inizio riga (`m:ss`, `mm:ss`, `h:mm:ss`, solo cifre ASCII, spazi iniziali ammessi), separatore (spazio, `-`, `–`, `—`, `:` o `|`) e titolo;
  - secondi < 60, minuti < 60 quando ci sono le ore; righe senza tempo iniziale, con tempo non valido o senza titolo ignorate;
  - ordinati per secondi, per lo stesso secondo vale la prima riga; titolo massimo 200 caratteri;
  - `time` normalizzato per la visualizzazione (`1:25`, `1:02:10`).
- Pagina pubblica: sotto l'anteprima del box elenco compatto tempo + titolo, sempre completo (dal 15/10/2026, senza "Mostra tutti" / "Mostra meno"); ogni capitolo apre la modale e fa partire il video da quel tempo. Nella modale, sotto il video, l'elenco completo con il capitolo scelto evidenziato; con i capitoli la modale si restringe (classe `has-chapters`) per far stare video ed elenco nello schermo.
- Salto: l'iframe viene ricreato con l'URL di embed più il tempo di partenza, YouTube `&start=<s>`, Vimeo `#t=<s>s` (nessuna IFrame API).
- Banner dei cookie: mentre la finestra del video è aperta il `body` riceve la classe `wo-support-video-open`, che nasconde `#gdpr-cookie-banner` (altrimenti coprirebbe il fondo della finestra e l'elenco dei capitoli); alla chiusura la classe viene tolta e il banner riappare se il visitatore non ha ancora scelto.
- Consenso: senza consenso il clic su un capitolo mostra il riquadro "Accetta e guarda", che poi fa partire il video dal capitolo scelto.
- Dati al JS: attributo `data-chapters` (JSON con `|tojson`, attributo tra apici singoli) sul pulsante del video; titoli sempre inseriti come testo (`textContent`).

## SEO e sitemap

Chiave SEO `support_page`, gestibile dal modulo SEO (vedi `README-SEO.md`). La sitemap include la pagina solo per le lingue con video attivi e pagina attiva (coppia hreflang se entrambe, altrimenti solo la lingua disponibile).

## Test

`connet-suite/test/test_support_page.py`: modelli e seed, i quattro indirizzi (200 senza redirect, solo i video della lingua, canonical), 404 e menu nascosto, anteprime (YouTube con ripiego, Vimeo via oEmbed, link generici senza richieste di rete, host fuori allowlist, errori di rete, limiti), "Vedi la pagina" per scheda, valori ripresentati in modifica, cambio lingua, casi limite dei capitoli, `javascript:` rifiutato, riordino, toggle, permesso sulle rotte admin, markup della modale, sitemap, selettore lingua dalle rotte senza prefisso e verso lingue senza video, menu con tabelle mancanti, `<picture>` WebP, riordino con cifre non ASCII, id YouTube/Vimeo malformati, capitoli (parser, salvataggio admin, elenco completo nel box senza pulsante, dati JSON, titoli escapati, nessun capitolo per link non YouTube/Vimeo).

```bash
docker exec connet_web pytest -q test/test_support_page.py
```

## Migrazione e deploy

- Migrazione Alembic `d5f2a8c3b917` (`migrations/versions/d5f2a8c3b917_pagina_supporto.py`): tre tabelle nuove, nessun dato esistente toccato.
- Migrazione Alembic `e7b3c9d1f428` (`migrations/versions/e7b3c9d1f428_capitoli_video_supporto.py`): colonna `support_videos.chapters` (`TEXT`, nullable).
- Ordine di deploy: deploy standard (pull, build, `python upgrade-db.py` per creare le tabelle, riavvio **web e worker**), poi in produzione:

```bash
docker exec connet_web python init-setup.py
```

per creare il permesso `content.manage_support` e i titoli iniziali (idempotente, non sovrascrive righe esistenti). Se i testi `_()` cambiano, ricompilare i `.mo`.
