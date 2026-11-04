# SEO: documentazione tecnica

*[Read in English](README-SEO_EN.md)*

## Indice

1. [Panoramica](#panoramica)
2. [Meta tag personalizzabili per pagina](#meta-tag-personalizzabili-per-pagina)
   - [Convenzione `page_key`](#convenzione-page_key)
   - [Modello dati](#modello-dati)
   - [Motore di risoluzione (`resolve_meta`)](#motore-di-risoluzione-resolve_meta)
   - [Variabili disponibili](#variabili-disponibili)
   - [Editor admin](#editor-admin)
   - [Integrazione in `base.html`](#integrazione-in-basehtml)
3. [Canonical e hreflang](#canonical-e-hreflang)
4. [Sitemap XML](#sitemap-xml)
5. [robots.txt](#robotstxt)
6. [llms.txt (GEO - citabilità per assistenti AI)](#llmstxt-geo---citabilità-per-assistenti-ai)
7. [Dati strutturati JSON-LD](#dati-strutturati-json-ld)
8. [Open Graph e Twitter Card](#open-graph-e-twitter-card)
9. [Analytics (Google Analytics 4 / Microsoft Clarity)](#analytics-google-analytics-4--microsoft-clarity)
10. [File coinvolti](#file-coinvolti)
11. [Come estendere il perimetro SEO](#come-estendere-il-perimetro-seo)
12. [Errori da evitare](#errori-da-evitare)

---

## Panoramica

Gli strumenti SEO del portale agiscono su tre livelli:

| Livello | Cosa copre | Editabile da |
|---|---|---|
| **Per pagina** | Meta title/description, OG/Twitter, keywords, noindex, canonical override | Admin → **SEO** (permesso `content.manage_seo`) |
| **Globale** | robots.txt, sitemap extra URL, profili social (JSON-LD `sameAs`), intro/pagine extra di `llms.txt` | Admin → Impostazioni → tab **SEO** |
| **Automatico (non editabile)** | Sitemap generate dal DB, hreflang, canonical self-referencing, JSON-LD Organization/Event, exclusione noindex dalla sitemap | Nessuno - calcolato ad ogni request |

In tutti e tre i casi vale un fallback: se un valore non è personalizzato, la pagina mostra un meta tag calcolato dal contenuto reale. Nessuna pagina pubblica resta senza title/description.

---

## Meta tag personalizzabili per pagina

### Convenzione `page_key`

Ogni pagina in scope è identificata da una stringa `page_key`, definita in `app/utils/seo_meta.py`:

| Categoria | Formato `page_key` | Esempio |
|---|---|---|
| Pagina fissa | valore letterale (15 pagine, vedi `FIXED_PAGES`) | `home`, `contacts`, `public_rules`, `join_us` |
| Pagina Custom (CMS) | `custom_page:<id>` | `custom_page:7` |
| Evento - dettaglio | `event:<id>` | `event:42` |
| Evento - sotto-pagina Partecipanti | `event:<id>:participants` | `event:42:participants` |
| Evento - sotto-pagina Programma | `event:<id>:schedule` | `event:42:schedule` |
| Profilo pubblico utente | `user_profile_template` (**un'unica riga condivisa da TUTTI gli utenti**) | `user_profile_template` |

Le 15 pagine fisse (`FIXED_PAGES` in `app/utils/seo_meta.py`):

| `page_key` | Pagina |
|---|---|
| `home` | Home |
| `contacts` | Contatti |
| `events_list` | Lista Eventi |
| `past_events_list` | Storico Eventi |
| `locations_list` | Elenco Location |
| `cookie_policy` | Cookie Policy |
| `public_rules` | Regolamenti |
| `support_page` | Supporto |
| `join_hub` | Unisciti a noi (pagina hub, `/it/unisciti-a-noi`) |
| `join_us` | Volontari (modulo, `/it/volontari`) |
| `join_dealers` | Dealer's Den |
| `join_panel` | Panel e intrattenimento |
| `login` | Accedi |
| `register` | Registrati |
| `reset_request` | Recupero password |

Il profilo pubblico utente usa un template condiviso: non c'è un editor per singolo utente, quindi la personalizzazione vale per tutte le vetrine pubbliche. Cambia solo `{Nome utente}`, sostituito riga per riga (vedi [Variabili disponibili](#variabili-disponibili)).

### Modello dati

Due tabelle in `app/models/cms.py`, descritte in dettaglio in [`README-DATABASE.md`](README-DATABASE.md#page_seo_meta):

- `page_seo_meta`, per `page_key` + `lang`: `title_template`, `description_template`, `social_title_template`, `social_description_template`, `keywords_template`. Non ci sono righe pre-create: se la riga manca o il campo è vuoto si usa il comportamento automatico.
- `page_seo_settings`, per `page_key` e non per lingua, perché `noindex`/`canonical_override` non si possono dividere per lingua sulla stessa pagina: `noindex` (bool), `canonical_override` (URL manuale).

### Motore di risoluzione (`resolve_meta`)

`app/utils/seo_meta.py` esporta `resolve_meta(page_key, lang, default_title, default_description, **context)`, l'unico punto di ingresso usato dalle viste in scope. Ritorna un `SeoMetaResult` (namedtuple) con: `title`, `description`, `social_title`, `social_description`, `keywords`, `noindex`, `canonical_override`.

Per ciascun campo testuale:

1. Esiste una riga `page_seo_meta` per quella `page_key` + `lang` con il campo compilato? → sostituzione delle variabili sul template salvato.
2. Altrimenti → il default calcolato dalla vista (`default_title`/`default_description`, già presenti in ogni pagina).

Se non compilati, `social_title`/`social_description` ricadono sul `title`/`description` già risolto al punto precedente, non sul default grezzo.

Le pagine fuori scope (non ancora collegate a `resolve_meta`) ricevono comunque un `meta_seo` neutro (`DEFAULT_META_SEO`) dal context processor `inject_meta_seo()` in `app/__init__.py`. In questo modo `base.html` può usare `meta_seo.*` su ogni pagina del sito senza controlli, anche dove il motore non è ancora agganciato.

### Variabili disponibili

`AVAILABLE_VARIABLES` in `app/utils/seo_meta.py` definisce, per categoria di `page_key`, quali placeholder sono validi:

| Categoria | Variabili |
|---|---|
| `fixed` | `{Nome sito}`, `{Titolo pagina}` |
| `custom_page` | `{Nome sito}`, `{Titolo pagina}` |
| `event` | `{Nome sito}`, `{Titolo pagina}`, `{Anno evento}`, `{Città evento}`, `{Data evento}` |
| `user_profile` | `{Nome sito}`, `{Titolo pagina}`, `{Nome utente}` |

Regola di sostituzione (`_substitute()`):

- Un placeholder applicabile alla pagina ma senza dato disponibile (es. `{Città evento}` su un evento senza location) diventa stringa vuota.
- Un placeholder non applicabile alla categoria di pagina (es. `{Nome utente}` scritto per errore in una pagina fissa) resta testo letterale e non viene rimosso, così un errore di digitazione nell'editor admin si vede subito nell'anteprima.

### Editor admin

Sezione **Admin → Home & Page → SEO**, permesso dedicato `content.manage_seo` (in `init-setup.py:PERMISSIONS`, assegnato al ruolo `Direttivo`).

- `admin.seo_list` (`GET /admin/seo`): elenco raggruppato per categoria (pagine fisse, Pagine Custom, Eventi con le 3 sotto-voci ciascuno, template profilo utente).
- `admin.seo_edit` (`GET/POST /admin/seo/edit/<page_key>`): editor con tab IT/EN, un campo per ciascuno dei 5 override testuali per lingua, badge cliccabili con le variabili disponibili per quella categoria, contatore caratteri indicativo, campo `noindex` (checkbox) e `canonical_override` (URL libero).
- `_page_key_exists(page_key)` controlla la `page_key` in ingresso contro le entità esistenti (whitelist, mai una query diretta non validata). Una `page_key` malformata o riferita a un id inesistente ritorna `404`, non un errore server.

### Integrazione in `base.html`

Ogni vista in scope chiama `resolve_meta(...)` e passa il risultato al template come variabile `meta_seo`. `base.html` la usa per:

- `<title>` e `<meta name="description">` (nei rispettivi `{% block %}` di ogni pagina, quando la vista usa `meta_seo.title`/`meta_seo.description` al posto del default statico).
- `<meta name="robots" content="noindex">` se `meta_seo.noindex` è vero.
- `<meta name="keywords">` se `meta_seo.keywords` è compilato.
- `og:title`/`twitter:title` → `meta_seo.social_title` con fallback a `self.title()`.
- `og:description`/`twitter:description` → `meta_seo.social_description` con fallback a `self.meta_description()`.
- Il blocco canonical/hreflang (vedi sezione successiva).

---

## Canonical e hreflang

`base.html` sceglie con un unico blocco `{% if / elif / else %}` quale canonical e quali `hreflang` emettere, in questo ordine di priorità:

1. **`meta_seo.canonical_override` impostato** → un solo `<link rel="canonical">` verso l'URL manuale e **nessun** `<link rel="alternate" hreflang="...">`. Un canonical manuale disattiva di proposito l'hreflang automatico su quella pagina, perché le due dichiarazioni si contraddirebbero: Google leggerebbe sulla stessa pagina "questa è una lingua alternativa di quella pagina" e "il contenuto canonico è altrove".
2. **Pagina bilingue con URL distinto per lingua** (es. Contatti, Regolamenti, Dealer's Den; vedi `get_localized_alternates()`) → canonical verso la variante nella lingua attiva, più `hreflang="it"`/`hreflang="en"`/`hreflang="x-default"` verso le due coppie di URL, le stesse emesse in `sitemap_pages.xml`. Dal 06/10/2026 `x-default` punta alla versione EN; sulle pagine a URL unico `x-default` è `?lang=en`.
Coppie bilingue (`localized_alternates`): registro `FIXED_LOCALIZED_PAGES`, pagine evento con slug tradotto (`_EVENT_PAGE_ENDPOINTS`, comprese le pagine dell'area utente: carrello, camere, badge, sondaggio, che conservano codice ordine e id carrello), pagine personalizzate, e per tutte le altre route gemelle `<endpoint>`/`<endpoint>_en` gli stessi parametri (`_twin_endpoint_alternates`: elenco eventi con anno, recupero password, dettaglio ordine). `test/test_localized_alternates_audit.py` verifica che ogni route `/it/` e `/en/` abbia la coppia.

3. **Pagina non bilingue** → canonical self-referencing sull'URL corrente, hreflang `it`, `en` e `x-default` tutti verso lo stesso URL della pagina. Oggi nessuna pagina pubblica principale è in questo caso: Home, Lista Eventi e le pagine fisse sono bilingui; la home lo è dal 05/10/2026 con `/it/` e `/en/`, e anche `/` dichiara quegli alternate. Dal 07/10/2026 non si usano più `?lang=it`/`?lang=en`, che gli scanner segnalavano come URL con parametri. Il caso riguarda per esempio i profili pubblici `/user/<nome>`.
   - Slug dei profili pubblici (`username_url_slug`, `user_for_profile_slug` in `app/utils/validators.py`): minuscolo, `-` al posto di spazi e `_`; se più username hanno lo stesso slug il primo registrato tiene lo slug, i successivi `_1`, `_2`… (v1.107.1). L'username esatto resta accettato per i link storici.

---

### Lingua dei link per il visitatore

La lingua dei link generati (`page_url()`, `CustomPage.public_url()`, nomi tradotti dei modelli) è `session['language']`. Viene fissata alla prima richiesta di una sessione anonima dal `before_request` `ensure_session_language` (`app/__init__.py`) con `browser_language()` (`app/utils/routing.py`):

| Accept-Language | Lingua |
| --- | --- |
| lingua supportata (`it`, `en`) | quella del browser |
| altra lingua (es. `de`, `fr`) | `en` |
| assente (crawler) | `it` (`DEFAULT_URL_LANG`) |

- Utente loggato: lingua del profilo (scritta in sessione da `get_locale()`); se la sessione è vuota `page_url()` ripiega su `initial_session_language()` (profilo, poi browser).
- Un URL `/it/...` o `/en/...` aperto esplicitamente fissa la lingua dell'URL (utente anonimo).
- `get_locale()` usa lo stesso `browser_language()` come ultimo ripiego.
- Login richiesto (`@login_required`): `unauthorized_handler` rimanda al login nella lingua della sessione (`/en/login`), non al `login_view` fisso `/it/accedi`.
- L'elenco eventi si linka con `page_url('shop.events_list')`, mai con `url_for('shop.events_list')` (che dà sempre `/it/eventi`).
- Vecchi percorsi senza lingua (`/auth/login`, `/events`, `/contatti`, `/orders/detail/<uid>`...) e vecchi slug con la lingua nell'indirizzo (`/en/chi-siamo`, `/it/professionisti`): le view `*_legacy_redirect` restano scritte con la destinazione IT e l'`after_request` `localize_legacy_redirects` (→ `localize_legacy_redirect()` / `path_in_language()` in `app/utils/routing.py`) la traduce nella lingua scelta da `legacy_redirect_language()`. Ordine: `?lang=` (una lingua non supportata vale `en`, o `it` se l'inglese non c'è), lingua del vecchio indirizzo se ne ha una, sessione, preferenza del profilo dell'utente loggato, Accept-Language, `it`. Gli altri parametri di query restano; `lang` si toglie quando la lingua finisce nel prefisso della destinazione. Codice: 302 + `Cache-Control: private, no-store` per i browser (la destinazione dipende dalla lingua e un 301 resterebbe in cache), 301 per i client senza Accept-Language (crawler), verso IT salvo `?lang=`; `Vary: Accept-Language, Cookie`. Test in `test/test_legacy_redirect_language.py` (v1.138.1).
- Nessun cookie dedicato alla lingua (scelta del maintainer, 09/10/2026: niente cookie nuovi senza consenso). La lingua vive solo in `session['language']`; a sessione chiusa si riparte dal browser.
- Un URL `/it/...` o `/en/...` aperto da un anonimo cambia la lingua di sessione ("l'indirizzo comanda", regola del 01/10/2026).

## Sitemap XML

Indice a due livelli, tutte le route in `app/blueprints/shop/seo.py`:

| Route | Contenuto |
|---|---|
| `GET /sitemap_index.xml` (`shop.sitemap_index`) | `<sitemapindex>` che elenca le tre sitemap sotto - unico URL da registrare in Google Search Console (dal 16/10/2026, v1.109.0; prima `/sitemap.xml`) |
| `GET /sitemap.xml` (`shop.sitemap_legacy`) | Redirect 301 verso `/sitemap_index.xml` per gli indirizzi già registrati |
| `GET /sitemap_pages.xml` (`shop.sitemap_pages_xml`) | Home, Lista Eventi, le 7 pagine fisse bilingui con priorità SEO ("Unisciti a noi" solo se almeno una pagina di candidatura è abilitata), tutte le Pagine Custom attive con traduzione IT **e** EN, più gli URL extra da `SEO_SITEMAP_EXTRA_URLS` |
| `GET /sitemap_events.xml` (`shop.sitemap_events_xml`) | Ogni evento attivo/visibile con le sue 3 sotto-pagine pubbliche (dettaglio, Partecipanti, Programma), coppia hreflang it/en per ciascuna |
| `GET /sitemap_users.xml` (`shop.sitemap_users_xml`) | Vetrine pubbliche utente (`show_in_public_list=True`, profilo approvato, nome pubblico compilato) |

Regole comuni a `sitemap_pages_xml`/`sitemap_events_xml`:

- Match esatto per lingua: una pagina o un evento con traduzione IT ma senza EN non genera una coppia hreflang (niente riga verso uno slug che risponderebbe `404`). Compare solo la variante IT, se presente, altrimenti nessuna voce.
- Esclusione SEO: `excluded_from_sitemap_page_keys()` (`app/utils/seo_meta.py`) raccoglie le `page_key` con `noindex=True` o `canonical_override` impostato in `page_seo_settings`; sia `sitemap_pages_xml` sia `sitemap_events_xml` saltano l'intera coppia it/en di quella `page_key` prima di inserirla nell'XML. Per gli eventi l'esclusione vale per singola sotto-pagina: si può escludere solo `event:<id>:participants` lasciando indicizzati dettaglio e Programma.
- Formato conforme a `sitemaps.org/schemas/sitemap/0.9` con namespace `xhtml` per gli `<xhtml:link rel="alternate" hreflang="...">`.
- Le alternative di ogni voce sono quelle dell'`<head>` della pagina: `it`, `en` e `x-default` sulla versione EN (dal 27/10/2026, v1.139.1). Lista Eventi è una coppia `/it/eventi` e `/en/events`. La home compare una sola volta come `/`, perché `/it/` e `/en/` dichiarano canonical `/`, con le alternative `/it/`, `/en/` e `x-default` `/en/`.

---

## robots.txt

Route `GET /robots.txt` (`shop.robots_txt`). Il contenuto si compone in tre livelli:

1. **Kill-switch `SEO_ROBOTS_NOINDEX_SITE`** (`AppSetting`, bool, default `False`): se attivo, il contenuto diventa sempre `User-agent: * / Disallow: /` e ogni altra configurazione viene ignorata. Serve a tenere gli ambienti di sviluppo/staging fuori dai motori di ricerca. Lo stesso settaggio aggiunge l'header `X-Robots-Tag: noindex, nofollow, noarchive` su ogni risposta dell'app (`app/__init__.py`, `after_request`), perché `robots.txt` da solo non impedisce l'indicizzazione di URL già linkati altrove.
2. **Contenuto libero `SEO_ROBOTS_CONTENT`** (`AppSetting`, editabile da Admin → Impostazioni → tab SEO): l'admin scrive, modifica o rimuove qualunque direttiva (`User-agent`, `Allow`, `Disallow`, ecc.), senza restrizioni sulle righe preesistenti.
3. **Riga `Sitemap:`**: gestita sempre in automatico con l'URL assoluto generato da `url_for` e aggiunta in coda, dopo aver rimosso eventuali righe `Sitemap:` già presenti nel contenuto admin per non duplicarla.

---

## Manifest dell'app (`/manifest.webmanifest`)

Route `GET /manifest.webmanifest` (`shop.web_manifest`), pubblica, JSON `application/manifest+json` con `Cache-Control: public, max-age=3600`. Sostituisce il vecchio file statico (con `name` vuoto). Le icone puntano a `/static/favicons/android-chrome-*.png`. Il path `/site.webmanifest` non è usato: nginx lo serve come file statico di root e la richiesta non arriva a Flask. Linkata da `base.html` e `base_admin.html` tramite `url_for('shop.web_manifest')`.

- `name`: `PWA_APP_NAME`; se vuoto, `ISSUER_NAME`; se vuoto anche questo, `ConNet Suite`.
- `short_name`: `PWA_SHORT_NAME`; se vuoto, il nome dell'app troncato ai primi 12 caratteri (senza spazi finali).
- Fissi: icone `/android-chrome-192x192.png` e `/android-chrome-512x512.png`, `theme_color`/`background_color` `#121212`, `display` `standalone`, `start_url` `/`.
- Le impostazioni `PWA_APP_NAME` e `PWA_SHORT_NAME` (`AppSetting`, seed in `init-setup.py`) si modificano da Admin → SEO → Impostazioni SEO, sezione **App (manifest)**. Dopo il deploy che le introduce va eseguito `init-setup.py` per far comparire le voci.

---

## llms.txt (GEO - citabilità per assistenti AI)

Route `GET /llms.txt` (`shop.llms_txt`), in formato Markdown, pensata per gli assistenti AI (Generative Engine Optimization) più che per i motori di ricerca tradizionali. Il contenuto è generato in automatico:

- Nome dell'associazione (`ISSUER_NAME`) e paragrafo introduttivo, personalizzabile con `SEO_LLMS_INTRO` (`AppSetting`); senza personalizzazione si usa un testo generico di default.
- Estratto della pagina "Chi siamo" (se presente), ripulito dall'HTML e troncato a 500 caratteri su un limite di parola intera.
- Elenco "Pagine principali": Home, Eventi, Regolamenti, Contatti, Unisciti a noi, Diventa volontario, Dealer's Den, Panel e Intrattenimento, Cookie Policy.
- Pagine extra configurabili con `SEO_LLMS_EXTRA_PAGES` (`AppSetting`, una riga per pagina, formato `Titolo | percorso-o-URL | descrizione (opzionale)`), per aggiungere senza toccare il codice pagine che il generatore automatico non conosce.
- Tutte le Pagine Custom attive (tranne "Chi siamo", già riassunta sopra).
- Tutti gli eventi attivi/visibili con le relative date.

---

## Dati strutturati JSON-LD

Due markup, iniettati come `<script type="application/ld+json">`:

- **`schema.org/NGO`** (globale, `app/__init__.py:inject_organization_jsonld`, in ogni pagina via `base.html`): nome, URL, logo, indirizzo (dai campi `ISSUER_*`) e `sameAs` da `SEO_ORGANIZATION_SAME_AS`. `sameAs` contiene tutti i profili social configurati, a prescindere dai flag del footer. `SEO_ORGANIZATION_SAME_AS` è un `AppSetting` con editor strutturato in `Admin > SEO > Social`: una riga per link, con URL, etichetta bilingue e icona opzionali, riordinabile via drag&drop (vedi sotto). La lettura passa da `get_social_link_entries()` (`app/utils/social_icons.py`), usata anche dalla pagina pubblica `/contatti` e dal footer di tutto il sito, quindi i tre consumatori condividono la stessa logica di parsing.
- **`schema.org/Event`** (solo pagina dettaglio evento, `_build_event_jsonld()` in `app/blueprints/shop/helpers.py`): nome, descrizione, date inizio/fine, luogo (con indirizzo strutturato), organizzatore, immagine di copertina e un `Offer` per ogni tipo di biglietto attivo (prezzo, valuta EUR, disponibilità `InStock`/`SoldOut`).

### Formato di `SEO_ORGANIZATION_SAME_AS`

Dal 21/09/2026 il valore è JSON (`value_type='json'`, `SettingsService`): una lista di `{url, label_it, label_en, icon_class, icon_image_url, icon_color, show_in_footer, hide_footer_label, hide_contact_label}`, uno per riga. `icon_class`/`icon_image_url` sono opzionali: se assenti, l'icona resta quella rilevata dal dominio (`detect_social_platform`, `app/utils/social_icons.py`); se presenti sostituiscono solo l'icona. Quando ci sono entrambi prevale `icon_image_url` (il renderer mostra un `<img>` invece di un'icona CSS).

Colore icona (`icon_color`, 22/09/2026): sostituisce il colore del brand rilevato dal dominio, o il grigio di fallback se il dominio non è riconosciuto. Nell'editor admin il selettore colore parte dal colore attualmente in uso (rilevato o di fallback), così lo staff vede subito quello che compare sul sito. Vale ovunque compaia l'icona (`/contatti`, footer del sito).

Etichetta bilingue (`label_it`/`label_en`, 22/09/2026): scelta in base alla lingua attiva da `resolve_social_label()`. Se una delle due è vuota si usa l'altra; se mancano entrambe compare il nome della piattaforma rilevato dal dominio. Usata sia da `/contatti` sia dal footer.

Social nel footer (`show_in_footer`/`hide_footer_label`, 22/09/2026): `show_in_footer` (default `False`) controlla solo la visibilità nel footer comune a tutte le pagine (`base.html`, context processor `inject_footer_social_links` in `app/__init__.py`). `/contatti` e il JSON-LD `sameAs` mostrano/usano sempre tutti i social configurati, qualunque sia il valore del flag. `hide_footer_label` (default `False`) nasconde l'etichetta visibile solo nel footer (resta la sola icona), mantenendola come `title` per gli screen reader.

Etichetta in /contatti (`hide_contact_label`, 22/09/2026): come `hide_footer_label`, ma per la pagina `/contatti`. I due flag sono indipendenti: una riga può nascondere l'etichetta in un posto e mostrarla nell'altro. Nessuno dei due tocca il JSON-LD `sameAs`, che non mostra etichette.

**Limite noto**: la CSP globale (`img-src 'self' data: blob: ...`, `app/__init__.py:_CSP_POLICY`) blocca il caricamento di immagini da domini esterni. Il blocco avviene solo nel browser, senza errori lato server, quindi `icon_image_url` funziona solo per immagini ospitate sul dominio del portale. Il maintainer ha deciso di non allargare la CSP (21/09/2026); il campo resta nell'editor con una nota nell'interfaccia. Per questo `icon_image_url` accetta anche un percorso relativo (es. `/static/images/icons/tumblr.png`, 22/09/2026) oltre a un URL assoluto, comodo per un'immagine caricata tra i file statici del sito. Il valore non viene normalizzato né validato: finisce così com'è nell'attributo `src` e il browser lo risolve rispetto al dominio corrente.

Retrocompatibilità: il vecchio formato testuale (un URL per riga, sintassi opzionale `URL | Etichetta`) resta leggibile dallo stesso helper (`get_social_link_entries()`) finché lo staff non salva almeno una volta dal nuovo editor, quindi non serve una migrazione dati manuale. Una riga nel vecchio formato non distingue la lingua: lo stesso `custom_label` finisce sia in `label_it` sia in `label_en`, `icon_color` resta `None` (colore rilevato) e `show_in_footer`/`hide_footer_label`/`hide_contact_label` restano `False` (comportamento invariato).

---

## Open Graph e Twitter Card

Emessi in `base.html` per ogni pagina: `og:site_name`, `og:type`, `og:locale` (dalla lingua attiva), `og:url`, `og:title`, `og:description`, `og:image` (di default il logo del sito, sovrascrivibile per singola pagina con `{% block og_image %}`); `twitter:card` (`summary_large_image`), `twitter:url`, `twitter:title`, `twitter:description`, `twitter:image`.

`og:title`/`twitter:title` e `og:description`/`twitter:description` hanno lo stesso valore (`meta_seo.social_title`/`meta_seo.social_description`). Non ci sono varianti separate per Facebook/X: raddoppiare i campi nell'editor admin non avrebbe portato vantaggi pratici.

---

## Analytics (Google Analytics 4 / Microsoft Clarity)

Entrambi partono solo se passano due controlli indipendenti:

1. Un `AppSetting` con l'identificativo (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`). Se è vuoto lo script non viene emesso nel markup, qualunque sia il consenso.
2. Il consenso cookie per la categoria "Misurazione" (`window.WOConsent.has('measurement')`). Il meccanismo di consenso granulare è descritto in [`README-COOKIES.md`](README-COOKIES.md).

Il sistema di consenso non è ripetuto qui: per aggiungere un nuovo strumento di misurazione, o per capire come e quando partono gli script, vedi `README-COOKIES.md`.

---

## File coinvolti

| File | Ruolo |
|---|---|
| `app/utils/seo_meta.py` | Motore di risoluzione (`resolve_meta`), convenzione `page_key`, variabili disponibili, esclusione sitemap |
| `app/models/cms.py` | Modelli `PageSeoMeta`, `PageSeoSettings` |
| `app/blueprints/admin/seo.py` | Routes `admin.seo_list`/`admin.seo_edit` |
| `app/templates/admin/seo_list.html`, `admin/seo_edit.html` | UI editor admin |
| `app/templates/base.html` | Canonical/hreflang, robots/keywords, OG/Twitter, JSON-LD Organization, GA4/Clarity |
| `app/blueprints/shop/seo.py` | Route pubbliche: `robots_txt`, `sitemap_index`, `sitemap_pages_xml`, `sitemap_events_xml`, `sitemap_users_xml`, `llms_txt` |
| `app/blueprints/shop/helpers.py`, `app/blueprints/shop/pages.py` | `_build_event_jsonld` (helpers), wiring `resolve_meta` sulle pagine fisse/custom/evento |
| `app/blueprints/volunteer.py`, `dealer.py`, `panel.py` | Wiring `resolve_meta` sulle rispettive pagine pubbliche di candidatura |
| `app/__init__.py` | `inject_meta_seo()` (default neutro fuori scope), `inject_organization_jsonld()` |
| `init-setup.py` | Permesso `content.manage_seo`, `AppSetting` SEO (`SEO_ROBOTS_*`, `SEO_SITEMAP_EXTRA_URLS`, `SEO_ORGANIZATION_SAME_AS`, `SEO_LLMS_*`, `GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) |
| `test/test_seo_meta_*.py`, `test/test_sitemap_seo_exclusion.py`, `test/test_admin_seo.py` | Suite di test dedicata |

---

## Come estendere il perimetro SEO

Per collegare al sistema di meta personalizzabili una pagina non ancora in scope:

1. Scegli una `page_key` che segua la convenzione esistente (vedi [Convenzione `page_key`](#convenzione-page_key)). Se introduce una nuova categoria di pagina, aggiungi il ramo in `page_key_category()` e la voce in `AVAILABLE_VARIABLES` (`app/utils/seo_meta.py`).
2. Nella vista, importa e chiama `resolve_meta(page_key, current_meta_lang(), default_title, default_description, **context)`, passando nel `context` solo i valori che `_build_variables()` si aspetta per quella categoria (`event=`, `profile=`, `page_title=`).
3. Passa il risultato al template come `meta_seo=meta_seo`. `base.html` lo usa da solo per canonical/hreflang/robots/OG/Twitter, senza altre modifiche.
4. Se la pagina va anche in sitemap, aggiungi la sua voce in `sitemap_pages_xml()`/`sitemap_events_xml()` rispettando il controllo `excluded_from_sitemap_page_keys()` già presente in quei cicli.
5. Se la pagina appartiene a una nuova categoria "elenco" (non un singolo record), valuta se serve un editor dedicato in `admin/seo_list.html` per elencarne le istanze, sul modello di Pagine Custom/Eventi.

---

## Errori da evitare

- Non ricalcolare `title`/`description` scavalcando `resolve_meta()` in una vista già in scope. Il fallback automatico va passato come `default_title`/`default_description` a `resolve_meta`, mai sostituito con un `render_template(title=...)` diretto: in quel caso l'override admin per quella pagina non avrebbe effetto.
- Non impostare `canonical_override` senza tener conto che disattiva l'hreflang automatico sulla stessa pagina. È un compromesso voluto (le due dichiarazioni si contraddirebbero) e non va "corretto" riattivando entrambe.
- Non aggiungere una nuova pagina alle sitemap senza il controllo `excluded_from_sitemap_page_keys()`. Una pagina che lo salta comparirebbe in sitemap anche con `noindex`/`canonical_override` impostati dall'editor admin, in contraddizione con il proprio `<head>`.
- Non trattare come bug del motore un placeholder non sostituito nell'editor admin. Se non è applicabile alla categoria della pagina resta letterale apposta (vedi [Variabili disponibili](#variabili-disponibili)), come segnale visibile per lo staff.
- Non duplicare la logica di consenso cookie per un nuovo strumento di analytics. Segui lo schema a due controlli indipendenti (`AppSetting` + `WOConsent.has('measurement')`) descritto in `README-COOKIES.md`, sempre con entrambi.
- Non validare una `page_key` presa dall'URL admin con una query diretta non protetta. Usa o estendi `_page_key_exists()` (whitelist): una `page_key` malformata deve dare `404`, non un errore server.

- **Canonical della home (06/10/2026)**: `/`, `/it/` e `/en/` hanno sempre canonical `https://wildout.eu/` (scelta del maintainer). Effetto noto: Google considera `/it/` e `/en/` copie di `/` e indicizza solo `/`, che ai crawler senza lingua viene servita in italiano.
