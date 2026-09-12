# SEO - Documentazione Tecnica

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
6. [llms.txt (GEO - citabilità per assistenti AI)](#llmstxt-geo--citabilità-per-assistenti-ai)
7. [Dati strutturati JSON-LD](#dati-strutturati-json-ld)
8. [Open Graph e Twitter Card](#open-graph-e-twitter-card)
9. [Analytics (Google Analytics 4 / Microsoft Clarity)](#analytics-google-analytics-4--microsoft-clarity)
10. [File coinvolti](#file-coinvolti)
11. [Come estendere il perimetro SEO](#come-estendere-il-perimetro-seo)
12. [Errori da evitare](#errori-da-evitare)

---

## Panoramica

Il portale espone un insieme di strumenti SEO che agiscono a tre livelli distinti:

| Livello | Cosa copre | Editabile da |
|---|---|---|
| **Per pagina** | Meta title/description, OG/Twitter, keywords, noindex, canonical override | Admin → **SEO** (permesso `content.manage_seo`) |
| **Globale** | robots.txt, sitemap extra URL, profili social (JSON-LD `sameAs`), intro/pagine extra di `llms.txt` | Admin → Impostazioni → tab **SEO** |
| **Automatico (non editabile)** | Sitemap generate dal DB, hreflang, canonical self-referencing, JSON-LD Organization/Event, exclusione noindex dalla sitemap | Nessuno - calcolato ad ogni request |

Tutti e tre condividono lo stesso principio, il **fallback sicuro**: se un valore non è stato personalizzato, la pagina mostra comunque un meta tag calcolato dal contenuto reale. Non esiste una pagina pubblica senza title/description.

---

## Meta tag personalizzabili per pagina

### Convenzione `page_key`

Ogni pagina in scope è identificata da una stringa `page_key`, definita in `app/utils/seo_meta.py`:

| Categoria | Formato `page_key` | Esempio |
|---|---|---|
| Pagina fissa | valore letterale (9 pagine, vedi `FIXED_PAGES`) | `home`, `contacts`, `public_rules`, `join_us` |
| Pagina Custom (CMS) | `custom_page:<id>` | `custom_page:7` |
| Evento - dettaglio | `event:<id>` | `event:42` |
| Evento - sotto-pagina Partecipanti | `event:<id>:participants` | `event:42:participants` |
| Evento - sotto-pagina Programma | `event:<id>:schedule` | `event:42:schedule` |
| Profilo pubblico utente | `user_profile_template` (**un'unica riga condivisa da TUTTI gli utenti**) | `user_profile_template` |

Le 9 pagine fisse (`FIXED_PAGES` in `app/utils/seo_meta.py`):

| `page_key` | Pagina |
|---|---|
| `home` | Home |
| `contacts` | Contatti |
| `events_list` | Lista Eventi |
| `past_events_list` | Storico Eventi |
| `cookie_policy` | Cookie Policy |
| `public_rules` | Regolamenti |
| `join_us` | Unisciti a noi |
| `join_dealers` | Dealer's Den |
| `join_panel` | Panel e intrattenimento |

Il profilo pubblico utente usa un **template condiviso**: non esiste un editor per-utente, quindi la personalizzazione si applica identica a tutte le vetrine pubbliche. Cambia solo `{Nome utente}`, sostituito riga per riga (vedi [Variabili disponibili](#variabili-disponibili)).

### Modello dati

Due tabelle in `app/models/cms.py`, documentate in dettaglio in [`README-DATABASE.md`](README-DATABASE.md#page_seo_meta):

- **`page_seo_meta`** - per `page_key` + `lang`: `title_template`, `description_template`, `social_title_template`, `social_description_template`, `keywords_template`. Nessuna riga pre-creata: assenza di riga, o campo vuoto, significa "usa il comportamento automatico".
- **`page_seo_settings`** - per `page_key` (non per lingua, `noindex`/`canonical_override` non sono concetti divisibili per lingua sulla stessa pagina): `noindex` (bool), `canonical_override` (URL manuale).

### Motore di risoluzione (`resolve_meta`)

`app/utils/seo_meta.py` esporta `resolve_meta(page_key, lang, default_title, default_description, **context)`, punto di ingresso unico usato da ogni vista in scope. Ritorna un `SeoMetaResult` (namedtuple) con: `title`, `description`, `social_title`, `social_description`, `keywords`, `noindex`, `canonical_override`.

Logica di risoluzione, per ciascun campo testuale:

1. Esiste una riga `page_seo_meta` per quella `page_key` + `lang` con il campo compilato? → sostituzione variabili sul template salvato.
2. Altrimenti → il valore di default calcolato dalla vista (`default_title`/`default_description`, già presenti oggi in ogni pagina).

`social_title`/`social_description` ricadono, se non compilati, sul `title`/`description` già risolto al punto precedente - non sul default grezzo.

Le pagine **fuori scope** (non ancora collegate a `resolve_meta`) ricevono comunque un `meta_seo` neutro (`DEFAULT_META_SEO`), passato dal context processor `inject_meta_seo()` in `app/__init__.py`. Così `base.html` può referenziare `meta_seo.*` senza controlli su ogni pagina del sito, anche quelle non ancora agganciate al motore.

### Variabili disponibili

`AVAILABLE_VARIABLES` in `app/utils/seo_meta.py` definisce, per categoria di `page_key`, quali placeholder sono validi:

| Categoria | Variabili |
|---|---|
| `fixed` | `{Nome sito}`, `{Titolo pagina}` |
| `custom_page` | `{Nome sito}`, `{Titolo pagina}` |
| `event` | `{Nome sito}`, `{Titolo pagina}`, `{Anno evento}`, `{Città evento}`, `{Data evento}` |
| `user_profile` | `{Nome sito}`, `{Titolo pagina}`, `{Nome utente}` |

Regola di sostituzione (`_substitute()`):

- Un placeholder **applicabile alla pagina ma senza dato disponibile** (es. `{Città evento}` su un evento senza location) viene sostituito con stringa vuota.
- Un placeholder **non applicabile alla categoria di pagina** (es. `{Nome utente}` scritto per errore in una pagina fissa) resta **testo letterale**, non viene silenziosamente rimosso - così un errore di digitazione nell'editor admin è visibile a colpo d'occhio nell'anteprima.

### Editor admin

Sezione **Admin → Home & Page → SEO**, permesso dedicato `content.manage_seo` (in `init-setup.py:PERMISSIONS`, assegnato al ruolo `Direttivo`).

- `admin.seo_list` (`GET /admin/seo`) - elenco raggruppato per categoria (pagine fisse, Pagine Custom, Eventi con le 3 sotto-voci ciascuno, template profilo utente).
- `admin.seo_edit` (`GET/POST /admin/seo/edit/<page_key>`) - editor con tab IT/EN, un campo per ciascuno dei 5 override testuali per lingua, badge cliccabili con le variabili disponibili per quella categoria, contatore caratteri indicativo, campo `noindex` (checkbox) e `canonical_override` (URL libero).
- `_page_key_exists(page_key)` valida la `page_key` in ingresso contro le entità realmente esistenti (whitelist, mai una query diretta non validata) - una `page_key` malformata o riferita a un id inesistente ritorna `404`, non un errore server.

### Integrazione in `base.html`

Ogni vista in scope chiama `resolve_meta(...)` e passa il risultato al template come variabile `meta_seo`. `base.html` la consuma per:

- `<title>` e `<meta name="description">` (nei rispettivi `{% block %}` di ogni pagina, quando la vista sceglie di usare `meta_seo.title`/`meta_seo.description` invece del default statico).
- `<meta name="robots" content="noindex">` se `meta_seo.noindex` è vero.
- `<meta name="keywords">` se `meta_seo.keywords` è compilato.
- `og:title`/`twitter:title` → `meta_seo.social_title` con fallback a `self.title()`.
- `og:description`/`twitter:description` → `meta_seo.social_description` con fallback a `self.meta_description()`.
- Il blocco canonical/hreflang (vedi sezione successiva).

---

## Canonical e hreflang

`base.html` decide con un unico blocco `{% if / elif / else %}` quale canonical e quali `hreflang` emettere, in questo ordine di priorità:

1. **`meta_seo.canonical_override` impostato** → un solo `<link rel="canonical">` verso l'URL manuale, **nessun** `<link rel="alternate" hreflang="...">` viene emesso. Impostare un canonical manuale disattiva deliberatamente l'hreflang automatico su quella pagina: le due dichiarazioni sarebbero altrimenti in contraddizione (Google leggerebbe "questa è una lingua alternativa di quella pagina" e "il contenuto canonico è altrove" sulla stessa pagina).
2. **Pagina bilingue con URL distinto per lingua** (es. Contatti, Regolamenti, Dealer's Den - vedi `get_localized_alternates()`) → canonical verso la variante nella lingua attiva, più `hreflang="it"`/`hreflang="en"`/`hreflang="x-default"` (quest'ultimo verso la versione IT) verso le due coppie di URL - le stesse coppie emesse in `sitemap_pages.xml`.
3. **Pagina non bilingue** (es. Home, Lista Eventi - cambio lingua solo via sessione/query string) → canonical self-referencing sull'URL corrente, con hreflang storico via `?lang=it`/`?lang=en`.

---

## Sitemap XML

Indice a due livelli, tutte le route in `app/blueprints/shop.py`:

| Route | Contenuto |
|---|---|
| `GET /sitemap.xml` (`shop.sitemap_index`) | `<sitemapindex>` che elenca le tre sitemap sotto - unico URL da registrare in Google Search Console |
| `GET /sitemap_pages.xml` (`shop.sitemap_pages_xml`) | Home, Lista Eventi, le 6 pagine fisse bilingui con priorità SEO, tutte le Pagine Custom attive con traduzione IT **e** EN, più gli URL extra da `SEO_SITEMAP_EXTRA_URLS` |
| `GET /sitemap_events.xml` (`shop.sitemap_events_xml`) | Ogni evento attivo/visibile con le sue 3 sotto-pagine pubbliche (dettaglio, Partecipanti, Programma), coppia hreflang it/en per ciascuna |
| `GET /sitemap_users.xml` (`shop.sitemap_users_xml`) | Vetrine pubbliche utente (`show_in_public_list=True`, profilo approvato, nome pubblico compilato) |

Regole comuni a `sitemap_pages_xml`/`sitemap_events_xml`:

- **Match esatto per lingua**: una pagina/evento con traduzione IT ma non EN non genera una coppia hreflang (niente riga verso uno slug che risolverebbe con `404`) - compare solo la variante IT, se presente, o nessuna voce.
- **Esclusione SEO**: `excluded_from_sitemap_page_keys()` (`app/utils/seo_meta.py`) raccoglie l'insieme delle `page_key` con `noindex=True` o `canonical_override` impostato in `page_seo_settings`, e sia `sitemap_pages_xml` sia `sitemap_events_xml` saltano l'intera coppia it/en di quella `page_key` prima di inserirla nell'XML. Per gli eventi l'esclusione è granulare per sotto-pagina: si può escludere solo `event:<id>:participants` lasciando dettaglio e Programma indicizzati.
- Formato conforme a `sitemaps.org/schemas/sitemap/0.9` con namespace `xhtml` per gli `<xhtml:link rel="alternate" hreflang="...">`.

---

## robots.txt

Route `GET /robots.txt` (`shop.robots_txt`). Contenuto composto in tre livelli:

1. **Kill-switch `SEO_ROBOTS_NOINDEX_SITE`** (`AppSetting`, bool, default `False`): se attivo, il contenuto diventa incondizionatamente `User-agent: * / Disallow: /`, ignorando qualunque altra configurazione. Serve a tenere ambienti di sviluppo/staging fuori dai motori di ricerca. Lo stesso settaggio aggiunge l'header `X-Robots-Tag: noindex, nofollow, noarchive` su **ogni risposta** dell'app (`app/__init__.py`, `after_request`): `robots.txt` da solo non basta, perché non impedisce l'indicizzazione di URL già linkati altrove.
2. **Contenuto libero `SEO_ROBOTS_CONTENT`** (`AppSetting`, editabile da Admin → Impostazioni → tab SEO): l'admin scrive/modifica/rimuove liberamente qualunque direttiva (`User-agent`, `Allow`, `Disallow`, ecc.), senza restrizioni sulle righe preesistenti.
3. **Riga `Sitemap:`**: sempre gestita in automatico con l'URL assoluto generato da `url_for`, aggiunta in coda dopo aver rimosso eventuali righe `Sitemap:` già presenti nel contenuto admin (per non duplicarla).

---

## llms.txt (GEO - citabilità per assistenti AI)

Route `GET /llms.txt` (`shop.llms_txt`), formato Markdown pensato per essere letto da assistenti AI (Generative Engine Optimization) piuttosto che da motori di ricerca tradizionali. Contenuto generato automaticamente:

- Nome associazione (`ISSUER_NAME`) e paragrafo introduttivo - personalizzabile con `SEO_LLMS_INTRO` (`AppSetting`), altrimenti un claim generico di default.
- Estratto della pagina "Chi siamo" (se presente), pulito dall'HTML e troncato a 500 caratteri su un limite di parola intera.
- Elenco "Pagine principali": Home, Eventi, Regolamenti, Contatti, Unisciti a noi, Dealer's Den, Panel e Intrattenimento, Cookie Policy.
- Pagine extra configurabili con `SEO_LLMS_EXTRA_PAGES` (`AppSetting`, una riga per pagina, formato `Titolo | percorso-o-URL | descrizione (opzionale)`) - per aggiungere qualunque pagina che il generatore automatico non conosce, senza toccare il codice.
- Tutte le Pagine Custom attive (tranne "Chi siamo", già riassunta sopra).
- Tutti gli eventi attivi/visibili con le relative date.

---

## Dati strutturati JSON-LD

Due markup distinti, iniettati come `<script type="application/ld+json">`:

- **`schema.org/NGO`** (globale, `app/__init__.py:inject_organization_jsonld`, iniettato in ogni pagina via `base.html`): nome, URL, logo, indirizzo (dai campi `ISSUER_*`) e `sameAs` (profili social) da `SEO_ORGANIZATION_SAME_AS` (`AppSetting`, un URL per riga, con etichetta custom opzionale nel formato `URL | Testo`).
- **`schema.org/Event`** (solo pagina dettaglio evento, `_build_event_jsonld()` in `app/blueprints/shop.py`): nome, descrizione, date inizio/fine, luogo (con indirizzo strutturato), organizzatore, immagine di copertina e un `Offer` per ogni tipo di biglietto attivo (prezzo, valuta EUR, disponibilità `InStock`/`SoldOut`).

---

## Open Graph e Twitter Card

Emessi in `base.html` per ogni pagina: `og:site_name`, `og:type`, `og:locale` (dalla lingua attiva), `og:url`, `og:title`, `og:description`, `og:image` (di default il logo del sito, sovrascrivibile per singola pagina con `{% block og_image %}`); `twitter:card` (`summary_large_image`), `twitter:url`, `twitter:title`, `twitter:description`, `twitter:image`.

`og:title`/`twitter:title` e `og:description`/`twitter:description` condividono lo stesso valore (`meta_seo.social_title`/`meta_seo.social_description`). Non esistono varianti separate per Facebook/X: raddoppiare i campi nell'editor admin non porterebbe alcun beneficio pratico reale, quindi si è scelto di non farlo.

---

## Analytics (Google Analytics 4 / Microsoft Clarity)

Entrambi condizionati a **due controlli indipendenti, entrambi obbligatori**:

1. Un `AppSetting` che fornisce l'identificativo (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) - se vuoto lo script non viene nemmeno emesso nel markup, indipendentemente dal consenso.
2. Il consenso cookie categoria "Misurazione" (`window.WOConsent.has('measurement')`) - vedi [`README-COOKIES.md`](README-COOKIES.md) per il meccanismo di consenso granulare completo.

Il dettaglio del sistema di consenso non è ripetuto qui: per aggiungere un nuovo strumento di misurazione, o per capire come e quando partono gli script, vedi `README-COOKIES.md`.

---

## File coinvolti

| File | Ruolo |
|---|---|
| `app/utils/seo_meta.py` | Motore di risoluzione (`resolve_meta`), convenzione `page_key`, variabili disponibili, esclusione sitemap |
| `app/models/cms.py` | Modelli `PageSeoMeta`, `PageSeoSettings` |
| `app/blueprints/admin/seo.py` | Routes `admin.seo_list`/`admin.seo_edit` |
| `app/templates/admin/seo_list.html`, `admin/seo_edit.html` | UI editor admin |
| `app/templates/base.html` | Canonical/hreflang, robots/keywords, OG/Twitter, JSON-LD Organization, GA4/Clarity |
| `app/blueprints/shop.py` | Route pubbliche: `robots_txt`, `sitemap_index`, `sitemap_pages_xml`, `sitemap_events_xml`, `sitemap_users_xml`, `llms_txt`, `_build_event_jsonld`, wiring `resolve_meta` sulle pagine fisse/custom/evento |
| `app/blueprints/volunteer.py`, `dealer.py`, `panel.py` | Wiring `resolve_meta` sulle rispettive pagine pubbliche di candidatura |
| `app/__init__.py` | `inject_meta_seo()` (default neutro fuori scope), `inject_organization_jsonld()` |
| `init-setup.py` | Permesso `content.manage_seo`, `AppSetting` SEO (`SEO_ROBOTS_*`, `SEO_SITEMAP_EXTRA_URLS`, `SEO_ORGANIZATION_SAME_AS`, `SEO_LLMS_*`, `GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) |
| `test/test_seo_meta_*.py`, `test/test_sitemap_seo_exclusion.py`, `test/test_admin_seo.py` | Suite di test dedicata |

---

## Come estendere il perimetro SEO

Per collegare una pagina non ancora in scope al sistema di meta personalizzabili:

1. Scegli una `page_key` che segua la convenzione esistente (vedi [Convenzione `page_key`](#convenzione-page_key)); se introduce una nuova categoria di pagina, aggiungi il ramo corrispondente in `page_key_category()` e la relativa voce in `AVAILABLE_VARIABLES` (`app/utils/seo_meta.py`).
2. Nella vista, importa e chiama `resolve_meta(page_key, current_meta_lang(), default_title, default_description, **context)`, passando nel `context` solo i valori che `_build_variables()` si aspetta per quella categoria (`event=`, `profile=`, `page_title=`).
3. Passa il risultato al template come `meta_seo=meta_seo` - `base.html` lo consuma automaticamente per canonical/hreflang/robots/OG/Twitter senza altre modifiche.
4. Se la pagina va anche indicizzata in sitemap, aggiungi la sua voce in `sitemap_pages_xml()`/`sitemap_events_xml()` **rispettando il check `excluded_from_sitemap_page_keys()`** già presente in quei loop.
5. Se la pagina appartiene a una nuova categoria "elenco" (non un singolo record), valuta se serve un editor dedicato in `admin/seo_list.html` per elencarne le istanze, sul modello delle Pagine Custom/Eventi.

---

## Errori da evitare

- **Non** ricalcolare `title`/`description` ignorando `resolve_meta()` in una vista già in scope. Il fallback automatico va sempre passato come `default_title`/`default_description` a `resolve_meta`, mai bypassato con un `render_template(title=...)` diretto, altrimenti l'override admin per quella pagina non ha alcun effetto.
- **Non** impostare `canonical_override` senza considerare che disattiva l'hreflang automatico sulla stessa pagina. È un compromesso deliberato (le due dichiarazioni sarebbero contraddittorie), non un bug da "correggere" riattivando entrambe.
- **Non** aggiungere una nuova pagina alle sitemap senza il controllo `excluded_from_sitemap_page_keys()`. Impostare `noindex`/`canonical_override` dall'editor admin su una pagina che lo bypassa la farebbe comunque comparire in sitemap, in contraddizione con il proprio `<head>`.
- **Non** interpretare un placeholder non sostituito nell'editor admin come un bug del motore. Se non è applicabile alla categoria della pagina resta letterale di proposito (vedi [Variabili disponibili](#variabili-disponibili)): è un segnale visibile per lo staff, non un errore silenzioso.
- **Non** duplicare la logica di consenso cookie per un nuovo strumento di analytics. Segui il pattern a due controlli indipendenti (`AppSetting` + `WOConsent.has('measurement')`) descritto in `README-COOKIES.md`, mai uno dei due da solo.
- **Non** validare una `page_key` proveniente dall'URL admin con una query diretta non protetta. Usa/estendi `_page_key_exists()` (whitelist): una `page_key` malformata deve risultare in `404`, non in un errore server.
